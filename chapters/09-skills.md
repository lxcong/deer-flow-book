# 第 9 章　Skill 系统：SKILL.md 协议、安装、tool policy

> **核心源码锚点**
> - `backend/packages/harness/deerflow/skills/__init__.py`
> - `backend/packages/harness/deerflow/skills/types.py`
> - `backend/packages/harness/deerflow/skills/parser.py`
> - `backend/packages/harness/deerflow/skills/installer.py`
> - `backend/packages/harness/deerflow/skills/validation.py`
> - `backend/packages/harness/deerflow/skills/tool_policy.py`
> - `backend/packages/harness/deerflow/skills/security_scanner.py`
> - `backend/packages/harness/deerflow/skills/storage/skill_storage.py`
> - `backend/packages/harness/deerflow/skills/storage/local_skill_storage.py`
> - `backend/packages/harness/deerflow/agents/lead_agent/prompt.py`
> - `backend/app/gateway/routers/skills.py`
> - `backend/docs/rfc-extract-shared-modules.md`
> - `skills/public/deep-research/SKILL.md`、`skills/public/skill-creator/SKILL.md`、`skills/public/bootstrap/SKILL.md`

第 8 章把 sub-agent 拆完了。我们看到 sub-agent 是一次独立的 LLM 调用——它有自己的 context、自己的工具集、自己的生命周期。但很多时候我们不需要那么重的东西。我们只是想告诉模型："当用户问 X 这种问题时，请用 Y 这种套路来处理。"

这就是 Skill。

DeerFlow 把 Skill 设计成一段**带有触发条件的 markdown 文档**。它既不是 sub-agent（不开新对话），也不是 tool（不是函数），而是一段在适当时机注入到 system prompt 里的"操作手册"。这种轻量级抽象有意外强的工程效果——本章会沿着 SKILL.md 协议、解析、缓存、安装、tool policy 一路看下去，最后回到一个核心问题：**为什么"文档即配置"是 agent 工程的一个好抽象**。

---

## 9.1 Skill 是什么：在 prompt-template 与 sub-agent 之间

先把三个容易混淆的概念分开。

**Tool 是函数**。它有 `name`、`description`、`args_schema`，模型看到它会决定要不要调用，调用后得到一个返回值。tool 的契约是 IO——输入参数、输出结果，由 harness 执行。

**Sub-agent 是独立的 LLM 调用**。它有自己的 system prompt、自己的工具白名单、自己的运行循环。lead agent 通过 `task` tool 把任务派出去，sub-agent 跑完返回一个文本结果。它本质上是一次新会话。

**Skill 介于两者之间**。它没有自己的 LLM 调用——它就是注入到 lead agent system prompt 里的一段 markdown。但它又不是普通的 prompt template，因为它**带触发条件**：每个 skill 都有一段 `description`，用来告诉模型"这种情况下你应该来读我"。

更精确地说，skill 是**"如何使用工具的指导"**。`prompt.py:609-623` 这段把 skill 介绍给模型的话讲得很清楚：

```
You have access to skills that provide optimized workflows for specific tasks.
Each skill contains best practices, frameworks, and references to additional resources.

Progressive Loading Pattern:
1. When a user query matches a skill's use case, immediately call read_file on
   the skill's main file using the path attribute provided in the skill tag below
2. Read and understand the skill's workflow and instructions
3. The skill file contains references to external resources under the same folder
4. Load referenced resources only when needed during execution
5. Follow the skill's instructions precisely
```

这个 progressive loading 是 skill 设计里最微妙的一处。系统 prompt 里只放 skill 的 `name + description`（约 100 词的元数据）。真正的 skill body（可能上千行）**不**预加载——它放在沙箱里，等模型决定"我要用这个 skill"了，自己去 `read_file` 把它读进 context。

这种设计避免了一个明显的反模式：把所有能力都塞进 system prompt 导致 token 爆炸。20 个 skill 全展开可能就是 20K token，每条消息都付一次。改成"只列目录、按需加载"之后，绝大多数请求只需要付出元数据的成本。

---

## 9.2 SKILL.md 协议

每个 skill 是一个目录，目录里必须有一个 `SKILL.md`。这个文件由两部分组成：YAML frontmatter（在最前面，由 `---` 包围）和 markdown body。

### 9.2.1 Frontmatter 字段

`validation.py:15` 列出了所有合法字段：

```python
ALLOWED_FRONTMATTER_PROPERTIES = {
    "name", "description", "license", "allowed-tools",
    "metadata", "compatibility", "version", "author",
}
```

其中 `name` 和 `description` 是必填，其他都是可选。出现未声明的字段会直接拒绝（`validation.py:51-53`）——这是一种严格防御：避免有人塞奇怪的 key 进来污染解析。

各字段的工程作用：

- **`name`**：唯一标识，hyphen-case，最多 64 字符（`validation.py:70-75`）。这是模型看到的 skill 名，也是磁盘上的目录名，必须二者一致。
- **`description`**：**这是 skill 系统最重要的字段**。它不是给人看的文档，而是给模型看的"何时启用我"的指令。skill-creator 的指南专门讲过这一点：description 要写得"略带推动性"（"a little bit pushy"），而不是矜持的描述句。一个好的 description 同时回答两个问题：这个 skill 做什么 + 用户说什么样的话时该触发它。
- **`allowed-tools`**：一个字符串列表，声明这个 skill 启用时**允许**模型调用哪些工具。语义比较微妙，下面单独说。
- **`license`** / `metadata` / `compatibility` / `version` / `author`：纯元数据，不参与运行时行为。

### 9.2.2 `allowed-tools` 的三态语义

`tool_policy.py:13-36` 把 `allowed-tools` 的语义讲得最清楚——它有三种状态：

| 字段值 | 含义 | 行为 |
|--------|------|------|
| 字段缺省（`None`） | 不限制 | 不参与策略求并集 |
| 空列表 `[]` | 显式禁止所有工具 | 贡献 0 个工具到白名单 |
| 非空列表 | 白名单 | 仅允许列表里的工具 |

并且——这一条非常关键——**多个 skill 同时启用时，allowed-tools 取并集**（`tool_policy.py:13-36`）：

```python
def allowed_tool_names_for_skills(skills: list[Skill]) -> set[str] | None:
    if not skills:
        return None
    allowed: set[str] = set()
    has_explicit_declaration = False
    for skill in skills:
        if skill.allowed_tools is None:
            continue
        has_explicit_declaration = True
        if not skill.allowed_tools:
            logger.info("Skill %s declared empty allowed-tools", skill.name)
        allowed.update(skill.allowed_tools)
    if not has_explicit_declaration:
        return None
    return allowed
```

注意这里有个非对称：**只要有任何一个 skill 显式声明了 `allowed-tools`，"缺省=不限制"的 skill 就不再贡献工具**。这是个反直觉的选择，但有道理——如果一个 custom agent 启用了"明确白名单"的 skill A，又启用了"什么都不写"的 skill B，让 B 把 A 的限制冲掉显然是错的。`tool_policy.py` 的注释把这条规则写得很显眼：legacy skills without the field contribute no tools instead of disabling the explicit restrictions from other skills.

### 9.2.3 一个完整的 SKILL.md 模板

```markdown
---
name: data-analysis
description: >-
  Use this skill when the user asks to analyze tabular data — CSVs, Excel files,
  or query results. Trigger on phrases like "analyze this data", "what trends
  do you see in...", "summarize this CSV". Provides a systematic methodology:
  load → schema → quality check → exploratory stats → narrative findings.
license: MIT
allowed-tools:
  - read_file
  - write_file
  - bash
---

# Data Analysis Skill

## When to Use

Load this skill BEFORE running any analysis. The temptation is to dive into
`pandas.describe()` immediately — resist it. Models that skip the schema and
quality phases tend to produce confidently wrong narratives.

## Workflow

### Phase 1: Load and Schema
1. `read_file` the data file's first 50 lines.
2. Note column names, types, missing-value patterns.
3. If columns are unclear, ASK the user before continuing.

### Phase 2: Quality Check
1. Run a small bash script that counts nulls per column, dtypes, row count.
2. Report any anomalies (>5% nulls, mixed types, suspicious ranges).

### Phase 3: Exploratory Stats
...

## Output Format

Always conclude with:
- **Key findings** (3-5 bullets, claim + supporting number)
- **Caveats** (data quality issues that affect confidence)
- **Suggested next steps**
```

这段示例展示了几个 skill 写作惯例：用 `When to Use` 节做触发说明（即使 frontmatter 里已经讲过一次）、用 phase/step 把流程拆得很显式、用 imperative form（"resist it"、"ASK the user"），最后用 Output Format 锁定产出形态。

---

## 9.3 Skill 类型与目录约定

`types.py:8-16` 定义了两种 skill：

```python
class SkillCategory(StrEnum):
    PUBLIC = "public"   # 平台自带，只读
    CUSTOM = "custom"   # 用户上传，可读写可删
```

物理目录结构是固定的：

```
deer-flow/skills/
├── public/             # 内置 skill，进 git
│   ├── deep-research/
│   │   └── SKILL.md
│   ├── skill-creator/
│   ├── bootstrap/
│   └── ...
└── custom/             # 用户安装的 skill，gitignored
    ├── my-private-skill/
    │   └── SKILL.md
    └── .history/       # JSONL 编辑历史
        └── my-private-skill.jsonl
```

`local_skill_storage.py:24-32` 的 docstring 把这个布局画得很清楚。两个分类对应两类来源：public 是仓库自带的能力，跟随版本一起分发；custom 是用户运行时上传的能力，不进版本控制。Gateway 的 `delete_custom_skill` 路由（`skills.py:191-216`）只能删除 custom 目录下的 skill，public 是只读的。

`storage.py:248-254` 还定义了一个特殊行为：当用户想"customize"一个内置 skill 时，必须在 `custom/` 下创建一个**同名**的 skill，而不是修改 public——这样升级时不会被覆盖，回退时也只需要删掉 custom 版本。

---

## 9.4 解析与验证

### 9.4.1 解析层 (`parser.py`)

`parse_skill_file` 的逻辑是教科书式的"宽容解析"：

1. 用正则 `^---\s*\n(.*?)\n---\s*\n` 提取 frontmatter（`parser.py:54`）；
2. 用 `yaml.safe_load` 解析；
3. 校验必填字段 `name` 和 `description` 都是非空字符串；
4. `parse_allowed_tools` 校验 `allowed-tools` 字段；
5. 任何步骤失败都返回 `None` 而不是抛异常（`parser.py:108-110`）。

返回 `None` 这个选择很关键。`local_skill_storage.py:_iter_skill_files` 在循环里调用 `parse_skill_file`，如果某个 skill 解析失败，整体加载不会中断——失败的那个被静默丢弃，其他正常加载。这种"single skill failure 不影响整体"的容错策略，对一个允许第三方 zip 上传的系统来说是必须的。一个坏 skill 不能毁掉整个 skill 系统。

### 9.4.2 验证层 (`validation.py`)

`_validate_skill_frontmatter` 是另一个层面——它在**安装之前**严格检查，目的是给用户清晰的报错。它检查的内容比 parser 多：

- 未知 frontmatter 字段（`validation.py:51-53`）
- name 必须 hyphen-case，不能以 `-` 开头/结尾，不能有连续 `--`（`validation.py:70-73`）
- name 长度 ≤ 64
- description 不能含 `<` 或 `>`（防止 XML 注入到 system prompt）
- description 长度 ≤ 1024

这两层是互补的：parser 在 runtime 用，宽容；validator 在安装时用，严格。同一个文件的 `allowed-tools` 解析复用了 parser 里的 `parse_allowed_tools`（`validation.py:88-91`）——这是一个工程惯例：**校验逻辑只写一次，被两个调用方共享**。

---

## 9.5 缓存系统：让 skill 注入零成本

现在到了 skill 系统里最容易被忽略、但工程上最重要的部分：缓存。

每次请求到来时，lead agent 工厂都要把启用的 skill 列表注入到 system prompt 里。如果每次都做磁盘扫描 + YAML 解析，会带来两个问题：(1) prompt 构造延迟显著；(2) 同一个 system prompt 字符串每次都重新拼，破坏 LLM provider 的 prompt cache 命中。

`prompt.py` 用了一套三级缓存来解决这个问题。

### 9.5.1 三级缓存

**第一级**：`_enabled_skills_cache: list[Skill] | None`（`prompt.py:21`）。这是磁盘扫描结果的内存快照——一个全局的 list。

**第二级**：`_get_cached_skills_prompt_section`（`prompt.py:594`）。这是用 `@lru_cache(maxsize=32)` 装饰的纯函数，输入是 skill 签名（每个 skill 的 name/description/category/location 组成 tuple）和容器路径，输出是渲染好的 system prompt 片段。

**第三级**：LLM provider 自己的 prompt cache。只要前两级稳定，发到 Anthropic / OpenAI 的 system prompt 字节就稳定，cache 自动命中。

三级是嵌套的：第一级缓存住"哪些 skill 启用"，第二级缓存住"这些 skill 渲染成什么字符串"，第三级是 provider 缓存住"这个字符串对应的 KV"。任何一级失效，下游都跟着失效。

### 9.5.2 后台 refresh thread

直接在请求路径上做磁盘扫描会阻塞。`prompt.py:32-37` 的处理方式很优雅：

```python
def _start_enabled_skills_refresh_thread() -> None:
    threading.Thread(
        target=_refresh_enabled_skills_cache_worker,
        name="deerflow-enabled-skills-loader",
        daemon=True,
    ).start()
```

请求路径上的 `get_cached_enabled_skills`（`prompt.py:114-127`）从不阻塞：

- 缓存命中：直接返回；
- 缓存未命中：返回 `[]`，**同时启一个后台线程去填**。下次请求会拿到温热的缓存。

这种"miss 时返回空但不阻塞"的取舍合理吗？合理。skill 是渐进增强能力，第一次请求没拿到 skill 影响很小；如果改成阻塞，就会让冷启动后的第一个请求多付一次磁盘 IO 的延迟，反而更差。

### 9.5.3 失效与版本号

`_invalidate_enabled_skills_cache`（`prompt.py:81-95`）在三种情况下被调用：

1. 用户启用/禁用 skill（`skills.py:337` 的 `update_skill` 路由）；
2. 用户安装新 skill（`skills.py:113`）；
3. 用户编辑或回滚 custom skill（`skills.py:178`、`skills.py:266`）。

每次失效都会做三件事：清空两级缓存、`refresh_version += 1`、启动后台 refresh thread。版本号用来处理一个 race：如果后台正在刷新时又来了一次失效，新的版本号会让旧的 worker 在写回结果前发现"我已经过时了"，主动放弃这次结果（`prompt.py:53-62`）。这是一个标准的乐观并发控制。

Gateway 的所有写路径都通过 `await refresh_skills_system_prompt_cache_async()` 等待刷新完成（`prompt.py:163-164`）——保证 PUT/POST 返回时，后续 chat 请求一定看到最新的 skill 列表。这种"写后读一致性"对 UI 体验很重要：用户在前端勾选了启用，下一秒就开始聊天，不能还看到旧状态。

---

## 9.6 Tool Policy：按 skill 过滤工具

`tool_policy.py:39-44` 是整个策略的核心：

```python
def filter_tools_by_skill_allowed_tools[ToolT: NamedTool](
    tools: list[ToolT], skills: list[Skill]
) -> list[ToolT]:
    allowed = allowed_tool_names_for_skills(skills)
    if allowed is None:
        return tools
    return [tool for tool in tools if tool.name in allowed]
```

短短六行，承担了一个清晰的职责：**给定一组 tool 和一组启用的 skill，返回 skill 集合允许使用的 tool 子集**。

为什么是并集而不是交集？因为 skill 的语义是 capability declaration，而不是 restriction。每个 skill 说"我需要用 X 和 Y"。多个 skill 同时启用时，模型应该能用任意一个 skill 列出的工具——它要根据当前任务自己决定从哪个 skill 拿哪个工具。

这一层和 custom agent 的 `tool_groups` 是配合工作的。custom agent 在 `config.yaml` 里声明它接受哪些 tool group（如 `research`、`coding`）；skill 在自己的 frontmatter 里声明它需要用哪些 tool。两者是不同的过滤维度：tool_groups 是 agent 级粗粒度筛选，skill `allowed-tools` 是任务级细粒度筛选。

工程启示：**策略层和工具层分离**。tool 实现只关心 IO，不知道自己被谁调用；skill 只声明意图，不实现工具；`tool_policy.py` 在中间做一次纯函数式的求并集与过滤。这种解耦让任何一层演进都不会触发另一层的连锁修改——加新工具不用改 skill 系统，加新 skill 也不用改工具实现。

---

## 9.7 安装协议：永远不信任 untrusted zip

skill 安装的入口是 `POST /api/skills/install`（`skills.py:103-125`）：用户把 `.skill` 文件（其实就是个 zip）放在 thread workspace 里，调用接口，Gateway 解压到 `skills/custom/<skill-name>/`。

听起来很普通。但每一步都是攻击面。

### 9.7.1 防御清单

`installer.py:80-121` 的 `safe_extract_skill_archive` 是这条防线的核心。它针对四类攻击：

**1. Path traversal（`..` 攻击）**

如果 zip 成员名是 `../../etc/passwd`，朴素的 `extract` 会把内容写到 `/etc/passwd`。`is_unsafe_zip_member`（`installer.py:32-47`）拒绝任何含 `..` 部件、绝对路径，或在 Windows 路径系统下被识别为绝对路径的成员名。还做了反斜杠归一化（`name.replace("\\", "/")`）防止跨平台绕过。

但单层检查不够。`installer.py:106-109` 解压时还做了第二道：

```python
member_path = dest_root.joinpath(*PurePosixPath(normalized_name).parts)
if not member_path.resolve().is_relative_to(dest_root):
    raise ValueError(f"Zip entry escapes destination: {info.filename!r}")
```

`resolve()` 会展开符号链接和相对路径，`is_relative_to` 确保最终路径还在目标目录里。两道闸——成员名级 + 解析后路径级——任何一道挡住就不会写入危险位置。

**2. Symlink 攻击**

zip 成员可以声明自己是 symlink（通过 external_attr 里的 stat mode）。如果 symlink 指向 `/etc/passwd`，解压后再写入这个路径就把内容写到了系统文件。`is_symlink_member`（`installer.py:50-53`）：

```python
def is_symlink_member(info: zipfile.ZipInfo) -> bool:
    mode = info.external_attr >> 16
    return stat.S_ISLNK(mode)
```

检测到 symlink 直接 skip + log（`installer.py:102-104`），从不物化为文件系统对象。

**3. Zip bomb**

一个 42KB 的 zip 解压出来可以是几个 GB——经典的拒绝服务攻击。防御策略不能依赖 zip header 里 declared 的 `file_size`（攻击者可以撒谎），必须**在流式写入时累计真实字节数**：

```python
with zip_ref.open(info) as src, member_path.open("wb") as dst:
    while chunk := src.read(65536):
        total_written += len(chunk)
        if total_written > max_total_size:
            raise ValueError("Skill archive is too large or appears highly compressed.")
        dst.write(chunk)
```

`installer.py:116-121`，默认上限 512MB（`installer.py:83`）。注意这里是**累计**——单个文件可以小，但所有文件加起来不能超。这是 RFC `rfc-extract-shared-modules.md:155-157` 里专门强调的"streaming write, accumulates real bytes (vs declared file_size)"——历史上 Gateway 和 Client 各有一份实现，Client 那份用的是 `info.file_size`（declared），是**不安全**的。统一到 harness 后两者用同一份代码，bug 一次修复。

**4. macOS metadata 污染**

macOS 用 zip 时常常带上 `__MACOSX/` 目录和 `.DS_Store` 文件。它们不是攻击，但会污染 skill 目录。`should_ignore_archive_entry`（`installer.py:56-58`）干脆地拒绝任何 `__MACOSX` 名字的目录或以 `.` 开头的文件，`resolve_skill_dir_from_archive` 在拆出"真正的 skill 根目录"时也用同样规则过滤。

**5. 命名冲突**

`local_skill_storage.py:140-141` 在解压前先检查目标目录是否已存在；冲突时抛 `SkillAlreadyExistsError`，Gateway 把它映射成 HTTP 409（`skills.py:117-118`）。这是 RFC 提到的另一个改进：之前用 `"already exists" in str(e)` 这种 stringly-typed 路由，类型化后干净多了。

### 9.7.2 暂存目录与原子安装

防御清单只是第一层。即使所有检查通过，安装过程本身还可能因为磁盘满、权限错误等原因失败到一半。`local_skill_storage.py:145-148` 用了"暂存 + rename"模式：

```python
with tempfile.TemporaryDirectory(prefix=f".installing-{skill_name}-", dir=custom_dir) as staging_root:
    staging_target = Path(staging_root) / skill_name
    shutil.copytree(skill_dir, staging_target)
    _move_staged_skill_into_reserved_target(staging_target, target)
```

`_move_staged_skill_into_reserved_target`（`installer.py:134-147`）的核心是 `target.mkdir(mode=0o700)`——用 mkdir 的原子性"占座"。如果两个用户同时上传同名 skill，只有一个能创建成功，另一个会得到 `FileExistsError`，被翻译成 `SkillAlreadyExistsError`。安装失败时（中间出错）finally 块会清理刚刚预订的目录，不留半成品。

### 9.7.3 安全扫描 (`security_scanner.py`)

zip 安全只解决了"文件能不能写到磁盘"的问题。还有一个问题：**写进来的 markdown 内容本身**会不会含 prompt injection、特权升级、数据外传指令？

`security_scanner.py:40-70` 用 LLM 自己来做 moderation：把 SKILL.md 内容交给一个 reviewer prompt，要求返回 `{"decision": "allow|warn|block", "reason": "..."}`。`installer.py:150-172` 在把 skill 移到正式目录之前，先用 scanner 扫一遍 SKILL.md 和所有 `scripts/` 下的可执行支持文件——任何被 block 的内容都会让安装失败。

特别地：可执行内容（`scripts/*`）的判定标准比文档更严——只有 `allow` 才放行，`warn` 也直接拒（`installer.py:169-170`）。这是合理的取舍：脚本会被运行，文档只是 prompt，前者的爆炸半径大。

---

## 9.8 存储抽象

`skill_storage.py:18-25` 把 skill 的所有持久化操作抽象成一个 `SkillStorage` 基类。原因不是过度设计——`local_skill_storage.py` 是目前唯一实现——而是把"存储介质相关的原子操作"和"协议层的复合操作"分开：

```python
# 原子操作（@abstractmethod）
get_skills_root_path()
_iter_skill_files()
read_custom_skill(name)
write_custom_skill(name, relative_path, content)
ainstall_skill_from_archive(archive_path)
delete_custom_skill(name, *, history_meta=None)
custom_skill_exists(name) / public_skill_exists(name)
append_history(name, record) / read_history(name)

# 模板方法（在基类里实现）
load_skills(*, enabled_only=False)         # 调 _iter_skill_files + parse + 合并 enabled 状态
ensure_custom_skill_is_editable(name)      # 调 custom_skill_exists / public_skill_exists
validate_skill_name(name)                  # 静态校验，不依赖存储
ensure_safe_support_path(name, rel_path)   # 校验 + 路径解析
```

`load_skills`（`skill_storage.py:212-246`）是一个典型的模板方法：原子操作由子类提供（怎么遍历目录、怎么读文件），但"先扫描、再 parse、再合并 extensions_config 里的 enabled 状态、再排序"这条流水线在基类里写死。

启用状态本身**不**存在 skill 目录里。它存在 `extensions_config.json` 里，按 skill name 索引（`skill_storage.py:237-238`）：

```python
extensions_config = ExtensionsConfig.from_file()
for skill in skills:
    skill.enabled = extensions_config.is_skill_enabled(skill.name, skill.category)
```

为什么要这样切？因为 skill 内容（SKILL.md）是 skill 作者的资产，启用状态是用户的偏好。把两者放一起，要么覆盖用户配置，要么污染 skill 包。分开存储后，`extensions_config.json` 只有几 KB，启用切换是小写入；skill 目录可以按需替换，不动用户配置。

---

## 9.9 Skill 与 LLM 的协作模式

把所有部分拼起来，回到 runtime 看 lead agent 是怎么"看见 skill"的。

每次 `make_lead_agent()` 被调用，system prompt 渲染时会调 `get_skills_prompt_section`（`prompt.py:626-656`），它从缓存里取 skill 列表，调 `_get_cached_skills_prompt_section` 渲染出一段：

```xml
<skill_system>
You have access to skills that provide optimized workflows for specific tasks.
...
**Skills are located at:** /mnt/skills

<available_skills>
    <skill>
        <name>deep-research</name>
        <description>Use this skill instead of WebSearch for ANY question requiring web research...  [built-in]</description>
        <location>/mnt/skills/public/deep-research/SKILL.md</location>
    </skill>
    <skill>
        <name>data-analysis</name>
        <description>...  [custom, editable]</description>
        <location>/mnt/skills/custom/data-analysis/SKILL.md</location>
    </skill>
</available_skills>
</skill_system>
```

模型看到这段内容后，它的判断流程是：

1. 用户问问题；
2. 模型扫一遍 `<available_skills>`，对每个 description 做"和当前任务相关吗"的判断；
3. 如果相关，调 `read_file` 把 `<location>` 指向的 SKILL.md 读进 context；
4. 按 SKILL.md 里的 procedure 执行——它可能说"先调 web_search，再调 web_fetch"，模型就照着做。

这里有一个微妙的工程取舍：skill body 是**procedure** 而不是 **imperative directive**。它说"通常这样做"，而不是"必须这样做"。这是 skill-creator 在写作风格里反复强调的（`skill-creator/SKILL.md` "Writing Style" 一节）：避免大写的 ALWAYS 和 NEVER，多用 explanation 让模型理解"为什么"——这样模型才能在边界场景上做出合理的偏离判断。死板的 imperative 容易让模型在不该用 skill 的场景也机械执行，反而劣化结果。

---

## 9.10 工程启示

把整章串起来，Skill 系统给我们三条经验。

**文档即配置**。SKILL.md 是 markdown，人类读得舒服，模型读得舒服，git diff 看得舒服。不需要自定义 DSL，不需要 GUI 编辑器，不需要数据库——一个文本文件加一段 YAML frontmatter 就够了。这种"用现成格式做扩展协议"的取向，让 skill 的生态对外开放变得几乎零成本：任何会写 markdown 的人就能写 skill。

**缓存是 prompt-time 性能的支柱**。Agent 系统里有大量"准 read-only 数据"——skill 列表、tool schema、subagent 描述、memory facts。它们都参与 system prompt 拼接。每个请求做一遍磁盘扫描+YAML 解析，单看每次几毫秒不显眼，但乘上 QPS 之后会同时影响延迟和 LLM provider prompt cache 命中率。`prompt.py` 这套三级缓存 + 后台 refresh + 版本号控制是个值得复用的范式：**热路径绝不阻塞，冷路径异步收敛，写路径阻塞等待**。

**安装第三方 zip = 永远 untrusted**。Path traversal、symlink、zip bomb 是 zip 处理的"老三样"，每一项都有真实的历史 CVE。`installer.py` 用了大约 100 行代码把这三样都堵住，加上 LLM-based 内容审查，再加上 staging directory + atomic rename，构成了一个完整的安装链路。这些代码不性感，但缺一个就出事。RFC `rfc-extract-shared-modules.md` 讲到的"Gateway 和 Client 一度有两份不一致的 zip 处理实现"是教科书级反例——每一条 zip 安全规则都必须只有一份实现，否则修一边漏一边迟早出大问题。把它抽到 harness 层强制共享，是这个系统能继续演进而不积累债务的前提。

下一章我们离开 skill，进入 MCP——另一种"把外部能力接进来"的协议。但你会发现，MCP 和 skill 在工程上有大量同构之处：缓存、注册、过滤、热更新。理解了 skill，理解 MCP 会快很多。
