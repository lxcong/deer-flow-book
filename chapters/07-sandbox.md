# 第 7 章　Sandbox 抽象与文件操作工具：Local vs AioSandbox

> 工具不是 LLM 的延伸，而是用户输入。
> 把任何 `bash` 入口当成可信通道，本质上等于把 RCE 写进了产品规范。
> ——本章核心论点

---

## 7.1　为什么 Agent 需要 Sandbox

我们先放下"Sandbox = 一个 Docker"的成见，直接问一个更尖锐的问题：

**LLM 调一次 `bash`，它是用户输入吗？**

从信任域的角度看，是的。LLM 的输出是不可信的——不论它有多聪明，背后的 prompt 都可能被对话上下文、被检索到的文档、甚至被一张含字符串的图片污染。当一个 agent 拥有 `bash` 工具，等价于把 `subprocess.run(arbitrary_string)` 的入口暴露给了一个被外部数据持续推动的状态机。这不是"聪明 vs 愚蠢"的问题，是**信任边界**的问题。

DeerFlow 的回答非常直接：所有可能落地到主机的能力，都必须穿过一层叫做 `Sandbox` 的抽象。这层抽象同时承担三个职责：

1. **能力中介**：`execute_command` / `read_file` / `write_file` / `list_dir` / `glob` / `grep` / `update_file` 是 agent 能做的一切文件系统操作的并集。模型不能直接 `import os`；它只能调这些工具。
2. **多用户与多 thread 隔离**：每个 thread 有自己的工作目录，不同用户的 thread 不会撞文件名、不会泄字节。
3. **可重现性**：thread 重启时挂回原工作目录，所以"这个文件我上次写过"是可被验证的事实，而不是模型的回忆。

这一层抽象的代价是工具实现复杂度——`backend/packages/harness/deerflow/sandbox/tools.py:1-1582` 一共 1582 行，平均每个 tool 函数（`bash` / `ls` / `read_file` / `write_file` / `str_replace` / `glob` / `grep`）周围都有大约 200 行的"助手代码"。这是工程决心的体现：宁可让工具实现胖 200 行，也不让 agent 直接碰宿主机。

---

## 7.2　抽象层 Sandbox / SandboxProvider

### 7.2.1 `Sandbox`：能做什么

抽象基类定义在 `backend/packages/harness/deerflow/sandbox/sandbox.py:6-93`。它故意做得很薄：

```python
class Sandbox(ABC):
    @abstractmethod
    def execute_command(self, command: str) -> str: ...
    @abstractmethod
    def read_file(self, path: str) -> str: ...
    @abstractmethod
    def list_dir(self, path: str, max_depth=2) -> list[str]: ...
    @abstractmethod
    def write_file(self, path: str, content: str, append: bool = False) -> None: ...
    @abstractmethod
    def glob(self, path, pattern, *, include_dirs=False, max_results=200) -> tuple[list[str], bool]: ...
    @abstractmethod
    def grep(self, path, pattern, *, glob=None, literal=False, case_sensitive=False, max_results=100) -> tuple[list[GrepMatch], bool]: ...
    @abstractmethod
    def update_file(self, path: str, content: bytes) -> None: ...
```

注意几个设计取舍：

- `execute_command` 返回 `str`——把 stdout / stderr / exit code 折进同一段文本。从 LLM 视角，"命令的输出"是一段连续的字符串，没必要让模型解构 `(stdout, stderr, returncode)` 三元组。
- `glob` / `grep` 返回 `(results, truncated)` 二元组而不是 `list`。**`truncated` 是工程信号**：当模型看到截断标记时，它应该会去缩窄查询，而不是默认"我看到的就是全部"。
- `list_dir` 接受 `max_depth`，默认 2。再深的目录就让 agent 自己 `ls` 子目录——这是把控制权还给 LLM 的小动作。
- `update_file` 是给二进制内容用的，与 `write_file(content: str)` 区分。这避免了 `str.encode("utf-8")` 在文本里塞 NUL 字节的暗病。

### 7.2.2 `SandboxProvider`：从哪儿拿一个

`SandboxProvider`（`sandbox/sandbox_provider.py:8-38`）定义了三件事：

```python
class SandboxProvider(ABC):
    uses_thread_data_mounts: bool = False

    def acquire(self, thread_id: str | None = None) -> str: ...
    def get(self, sandbox_id: str) -> Sandbox | None: ...
    def release(self, sandbox_id: str) -> None: ...
```

为什么不直接 `provider.create_sandbox()` 返回一个 `Sandbox` 实例，而非要拆成 `acquire` / `get` / `release` 三步？

因为 sandbox 是**资源**，而不是**对象**。这里有两种截然不同的语义：

| 实现 | acquire | get | release |
|------|---------|-----|---------|
| `LocalSandboxProvider` | 返回常量 `"local"`，全进程共享一个 singleton | 返回那个 singleton | no-op |
| `AioSandboxProvider` | 启动或复用一个 Docker 容器，返回 `sandbox_id` | 通过 `sandbox_id` 查到容器代理 | 把容器丢回 warm pool |

把"获取 ID"和"用 ID 拿对象"分开，让 ID 可以序列化进 `ThreadState`。重要后果：**Sandbox 的存活时间可以横跨多个 LangGraph 节点**，agent 在 step N 持有的 sandbox，到 step N+5 仍是同一个。如果 `acquire` 直接返回对象，就要么把对象塞进 state（线程不安全、不能 checkpoint），要么每步都重建（昂贵且丢失工作目录）。

`get_sandbox_provider()`（`sandbox_provider.py:44-58`）通过反射 `resolve_class(config.sandbox.use, SandboxProvider)` 拿到具体 Provider 类，然后做成进程级单例。配置切换只需改 `config.yaml` 的一行：

```yaml
sandbox:
  use: deerflow.sandbox.local:LocalSandboxProvider
  # 或
  use: deerflow.community.aio_sandbox:AioSandboxProvider
```

这是 DeerFlow 反射式装配的一个典型例子——基础设施可插拔，配置即决策。

---

## 7.3　虚拟路径映射：让文件系统语义稳定

agent 看到的路径和宿主机的真实路径是分离的。这是 sandbox 抽象之外的另一层"虚化"。

```
┌──────────────────────────────────────────────────────────────────────┐
│                      Agent 视角（虚拟路径）                            │
├──────────────────────────────────────────────────────────────────────┤
│  /mnt/user-data/workspace   ←  agent 干活的地方（读 + 写）             │
│  /mnt/user-data/uploads     ←  用户上传的原文件（读 + 写）             │
│  /mnt/user-data/outputs     ←  要展示给用户的输出（读 + 写）           │
│  /mnt/skills/...            ←  Skills 目录（只读）                    │
│  /mnt/acp-workspace/...     ←  ACP 子代理工作区（只读）                │
└──────────────────────────────────────────────────────────────────────┘
                              │
                              │  validate + resolve
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      宿主机视角（真实路径）                            │
├──────────────────────────────────────────────────────────────────────┤
│  backend/.deer-flow/users/{user_id}/threads/{thread_id}/             │
│    user-data/workspace/                                              │
│    user-data/uploads/                                                │
│    user-data/outputs/                                                │
│    acp-workspace/                                                    │
│  deer-flow/skills/                                                   │
└──────────────────────────────────────────────────────────────────────┘
```

为什么要做这层映射？

**第一，prompt cache 友好**。agent 的 system prompt 里要写出文件路径供模型参考。如果路径里嵌着真实的 `thread_id`（一个随机 UUID），那么每个 thread 的 prompt prefix 都不同，prefix cache 命中率为 0。固定成 `/mnt/user-data/workspace`，所有 thread 共享同一段前缀，cache 命中率能从 0 跳到 90%+。

**第二，跨 sandbox 实现的语义稳定**。LocalSandbox 把虚拟路径解析成宿主机绝对路径；AioSandbox 把它当成容器内部路径。Agent 完全不用关心自己跑在哪种 sandbox 下面——这是 OOP 多态在工程层的真实价值。

**第三，安全收口**。所有进 sandbox 的路径都被强制走过 `validate_local_tool_path`（`tools.py:585-636`）。任何不以 `/mnt/user-data/`、`/mnt/skills/`、`/mnt/acp-workspace/` 或自定义挂载前缀开头的绝对路径都直接 `PermissionError`。这意味着即使模型被 prompt injection 诱导写出 `read_file("/etc/shadow")`，工具层会在调到 sandbox 之前抛错。

实现要点在 `replace_virtual_path`（`tools.py:436-469`）和 `mask_local_paths_in_output`（`tools.py:502-573`）。前者把 `/mnt/user-data/workspace/foo.py` 翻译成 `/abs/path/.../workspace/foo.py`；后者反向——任何工具输出（比如 `bash` 的 stderr 里印出了真实路径）会被掩码回虚拟形式，不让 agent 看见宿主机的目录结构。

> **如果不做反向掩码会怎样**？
> 第一次 `bash ls /mnt/user-data/workspace` 返回的输出里包含 `/Users/alice/.deer-flow/users/alice/threads/abc123/user-data/workspace/...`。Agent 学到了真实路径，下次它可能直接传真实路径到 `read_file`——绕过虚拟路径校验。掩码堵的是这个学习闭环。

---

## 7.4　LocalSandbox：开发用直接进程

`LocalSandbox`（`sandbox/local/local_sandbox.py:29-451`）是为开发者写的。它的核心特征是：**进程在主机上直接 `subprocess.run`，没有进程隔离**。

```python
def execute_command(self, command: str) -> str:
    resolved_command = self._resolve_paths_in_command(command)
    shell = self._get_shell()
    args = [shell, "-c", resolved_command]
    result = subprocess.run(args, shell=False, capture_output=True, text=True, timeout=600)
    ...
```

`shell=False` 加上 `args=[shell, "-c", cmd]` 是经典的避注入写法——Python 的 `shell=True` 会让 `subprocess` 自己再 wrap 一层 shell 解析；这里通过显式传 shell 路径，避免了 shell 元字符在 `subprocess` 层被二次解释。

但这只是表面工夫。更本质的问题是：`LocalSandbox` 没有任何隔离能力。它跑的是宿主机的 `/bin/bash`，看的是宿主机的 `$HOME`、`$PATH`、`/etc/passwd`。所以 DeerFlow 给它加了一道"host bash gate"：

```python
# sandbox/security.py:23-45
def is_host_bash_allowed(config=None) -> bool:
    if not uses_local_sandbox_provider(config):
        return True
    return bool(getattr(sandbox_cfg, "allow_host_bash", False))
```

逻辑：如果 Provider 是 `LocalSandboxProvider`，那么 `bash` 工具默认被禁用，必须在 `config.yaml` 显式 `sandbox.allow_host_bash: true` 才能放行。`bash_tool` 在执行前会调用 `is_host_bash_allowed()`，被拒就返回错误（`tools.py:1239-1240`）：

```python
if is_local_sandbox(runtime):
    if not is_host_bash_allowed():
        return f"Error: {LOCAL_HOST_BASH_DISABLED_MESSAGE}"
```

注意这条信息明确建议用户切换到 `AioSandboxProvider`。这是 DeerFlow 的工程语气——不是温和的"建议"，是明确的"这不是一个安全边界，你想要安全请用容器"。

那 `LocalSandbox` 的 `read_file`、`write_file`、`ls`、`glob`、`grep` 还能用吗？能用，但所有路径都被 `validate_local_tool_path` 强制约束在虚拟路径前缀下。这意味着：**纯文件操作在 LocalSandbox 是安全的，bash 才是危险的**。这种细粒度的能力裁剪比"全有全无"更工程化。

`LocalSandboxProvider` 实现也很短（`local_sandbox_provider.py:13-122`）：

- `acquire()` 是单例工厂——所有 thread 共享一个 `LocalSandbox` 实例。
- `release()` 是 no-op。
- `get()` 用 `sandbox_id == "local"` 这个魔法字符串路由。

为什么单例？因为 `LocalSandbox` 没有运行时状态——它每次调 `subprocess.run` 都是无状态的。每个 thread 的隔离来自虚拟路径前缀（`/mnt/user-data/workspace` 解析到不同的 thread 目录），而不是来自 sandbox 实例本身。

---

## 7.5　AioSandbox：Docker / 容器化

`AioSandbox`（`community/aio_sandbox/aio_sandbox.py:17-238`）是生产路径。每个 thread 启动一个独立的 Docker 容器，agent 的 `bash` 跑在容器里。

容器里运行的是 [agent-infra/sandbox](https://github.com/agent-infra/sandbox) 的 HTTP API 服务，`AioSandbox` 通过 HTTP 调用容器：

```python
def execute_command(self, command: str) -> str:
    with self._lock:
        result = self._client.shell.exec_command(
            command=command,
            no_change_timeout=self._DEFAULT_NO_CHANGE_TIMEOUT,
        )
        ...
```

注意那个 `self._lock`。`AioSandbox` 内部用 `threading.Lock` 串行化所有 `exec_command` 请求。**为什么需要锁？**

> **如果不加锁会怎样**：容器里维护着一个持久的 shell session（保留 `cd` 状态、`env` 变量）。两个并发 `exec_command` 会让容器返回 `ErrorObservation` 这种特殊错误对象。代码里 `_ERROR_OBSERVATION_SIGNATURE = "'ErrorObservation' object has no attribute 'exit_code'"` 就是这种 corruption 的指纹。一旦检测到，代码会用一个新的 session id 重试（`aio_sandbox.py:78-82`）。锁是第一道屏障，重试是第二道。

### 7.5.1 Provider 的复杂之处

`AioSandboxProvider`（`community/aio_sandbox/aio_sandbox_provider.py:69-708`）是 DeerFlow 里最复杂的几个类之一，因为它要处理：

1. **确定性 ID**：`_deterministic_sandbox_id(thread_id) = sha256(thread_id)[:8]`。同一个 `thread_id` 在不同进程里推导出同一个 sandbox_id，是跨进程发现容器的钥匙。
2. **三层缓存**：
   - L1：进程内 `_sandboxes: dict[sandbox_id, AioSandbox]`
   - L1.5：warm pool—— `release()` 不会真的销毁容器，而是塞回 warm pool。下一轮 `acquire` 同 thread 时直接重用，省掉冷启动。
   - L2：Backend discovery——容器可能是别的进程创建的，通过 `backend.discover(sandbox_id)` 用 ID 查 Docker。
3. **跨进程 file lock**：当多个进程同时为同一个 thread 第一次 acquire 时，用 `fcntl.flock` 在文件系统层串行化（`aio_sandbox_provider.py:488-538`），防止两个进程都尝试创建同名容器。
4. **Replicas 软上限**：`replicas: 3` 默认。超过时通过 LRU 把 warm pool 里最老的容器销毁，腾出位置。**绝不强制驱逐 active sandbox**——`if total >= replicas: evicted = self._evict_oldest_warm()`，拿不到 warm 就发 warning 然后超额创建（`aio_sandbox_provider.py:577-588`）。这避免了"用户对话中容器被强杀"。
5. **Idle timeout**：后台线程每 60 秒扫一遍，超 600 秒没活动就销毁（`aio_sandbox_provider.py:308-374`）。
6. **启动时孤儿回收**：进程启动时枚举所有匹配前缀的容器，全部纳入 warm pool。这处理了"上次进程被 SIGKILL，留下了悬挂容器"的场景（`aio_sandbox_provider.py:194-235`）。
7. **挂载策略**：thread 的 `workspace` / `uploads` / `outputs` 目录通过 bind mount 进容器；ACP workspace 只读挂载；skills 目录只读挂载。`_get_thread_mounts`（`aio_sandbox_provider.py:266-284`）负责拼这张表。

这些机制叠在一起回答的是同一个问题：**容器是昂贵的，但要让用户感觉它便宜**。Warm pool 复用、deterministic ID、跨进程发现，全是为了把"启动一个新容器"的频率压到最低。

---

## 7.6　SandboxMiddleware：生命周期挂钩

`SandboxMiddleware`（`sandbox/middleware.py:21-83`）把 Provider 接进 LangGraph 的 agent 调度循环。它做两件事：

```python
@override
def before_agent(self, state, runtime) -> dict | None:
    if self._lazy_init:
        return super().before_agent(state, runtime)
    # eager: 立刻 acquire
    sandbox_id = self._acquire_sandbox(thread_id)
    return {"sandbox": {"sandbox_id": sandbox_id}}

@override
def after_agent(self, state, runtime) -> dict | None:
    if (sandbox := state.get("sandbox")) is not None:
        get_sandbox_provider().release(sandbox["sandbox_id"])
```

注意默认是 `lazy_init=True`：第一次工具调用时才 `acquire`。如果用户只发了一句"你好"，根本没触发任何 sandbox 工具，那这个 thread 永远不会拿容器。这把容器开销和 thread 数量解耦了——不是每个 thread 都付容器税，只有真正用工具的 thread 才付。

`after_agent` 调 `release()` 看起来像"agent 一回合结束就销毁 sandbox"，但实际：

- `LocalSandboxProvider.release` 是 no-op，所以单例不会被销毁。
- `AioSandboxProvider.release` 把容器丢回 warm pool，**容器还在跑**。下一轮同 thread `acquire` 直接复用。

容器真正被销毁只发生在三种情况：idle 超时、replicas 驱逐、进程 shutdown。这个语义和 `release()` 字面意思有偏差，但对的是"thread 多轮对话需要保留工作目录"这个真实需求。

如果中间出了异常呢？`after_agent` 是 LangChain Middleware 的 hook，无论 agent 节点正常完成还是抛出，框架都会调它（这一点由 `langchain.agents.middleware.AgentMiddleware` 保证）。配合上面的 lazy_init，**资源泄漏窗口被压缩到了最小**：要么没 acquire，要么必定 release。

---

## 7.7　文件操作工具：1582 行的细节

`sandbox/tools.py` 文件长达 1582 行。下面挑 6 个典型工具的实现细节展开，每一个都附"如果不这样做会发生什么 bug"。

### 7.7.1 `bash_tool`（`tools.py:1223-1269`）

```python
@tool("bash", parse_docstring=True)
def bash_tool(runtime, description, command: str) -> str:
    sandbox = ensure_sandbox_initialized(runtime)
    if is_local_sandbox(runtime):
        if not is_host_bash_allowed():
            return f"Error: {LOCAL_HOST_BASH_DISABLED_MESSAGE}"
        ensure_thread_directories_exist(runtime)
        thread_data = get_thread_data(runtime)
        validate_local_bash_command_paths(command, thread_data)
        command = replace_virtual_paths_in_command(command, thread_data)
        command = _apply_cwd_prefix(command, thread_data)
        output = sandbox.execute_command(command)
        ...
        return _truncate_bash_output(mask_local_paths_in_output(output, thread_data), max_chars)
```

执行链路：**校验 → 路径替换 → 工作目录前缀 → 执行 → 路径反向掩码 → 截断**。

`_apply_cwd_prefix`（`tools.py:981-994`）会在命令前加 `cd <workspace> && `，这样模型即使写 `python foo.py`（相对路径）也能跑——锚点是 thread workspace。如果不做：模型每次都得自己写绝对路径，易错且不雅。

`_truncate_bash_output`（`tools.py:1147-1172`）做的是"中间截断"——保留头 50% + 尾 50%，丢中间。原因是：bash 输出里 stderr / stdout 顺序不确定，错误可能在头也可能在尾。如果只截尾巴或只截头，错误信息可能丢失。代码里的 marker 写得很精细：

```python
marker_max_len = len(f"\n... [middle truncated: {total_len} chars skipped] ...\n")
kept = max(0, max_chars - marker_max_len)
```

为什么要用最坏情况估计 marker 长度？因为最终拼起来的字符串总长度必须不超过 `max_chars`（默认 20000）。否则下游的 token 截断会粗暴重切，把 marker 切成两半。这个细节展示了"工具输出 = LLM 输入"的工程约束：每一字节都要计入预算。

### 7.7.2 `read_file_tool`（`tools.py:1439-1491`）

`read_file` 提供 `start_line` / `end_line` 参数。看起来普通，但实现里藏着两个工程决策：

**截断策略**：默认 `max_chars=50000`，超出时**头截断**而不是中间截断（`_truncate_read_file_output`，`tools.py:1175-1197`）。原因：源代码从上往下读，import 和 class signature 在头部，最有信息密度。

**敏感文件大小**：`max_chars` 没有按 byte 而是按 char。Python 里 `len(str)` 是 code points，所以一个 Unicode 文件不会被截到 UTF-8 半字节。这避免了"读到一半文件返回 invalid UTF-8"的诡异错误。

> **如果不做截断**：5MB 的 lock 文件丢进 LLM 上下文，token 直接吃满，agent 的 thinking 预算被一个 `package-lock.json` 干光。

### 7.7.3 `write_file_tool`（`tools.py:1494-1531`）

```python
with get_file_operation_lock(sandbox, path):
    sandbox.write_file(path, content, append)
return "OK"
```

`write_file` 没有"必须先读再写"的强制——但这条约束在 prompt / tool description 层面建议给模型。代码层面的保护是 `get_file_operation_lock`（下面 7.8 节展开）和 `validate_local_tool_path`，确保即使模型搞乱了也不会越权。

注意 `write_file` 的语义和 `Edit` 不同：它是覆盖式的。如果模型用它去改一个 1000 行的文件而只在脑袋里记得 50 行，结果就是后 950 行被吹掉。这是 `str_replace` 存在的理由。

### 7.7.4 `str_replace_tool`（`tools.py:1534-1582`）

```python
with get_file_operation_lock(sandbox, path):
    content = sandbox.read_file(path)
    if old_str not in content:
        return f"Error: String to replace not found in file: {requested_path}"
    if replace_all:
        content = content.replace(old_str, new_str)
    else:
        content = content.replace(old_str, new_str, 1)
    sandbox.write_file(path, content)
```

关键不在 `replace`，而在：

1. **唯一性检查的责任在 prompt**：默认 `replace_all=False`，代码里只换第一次出现。但 tool description 强调 "the substring to replace must appear exactly once in the file"——这是给模型的契约。代码不强制是因为：模型可能传一段足够长的 context 来保证唯一性，强制 `count == 1` 会让长字符串无意中报错。
2. **read + write 在同一把锁里**：这把 read-modify-write 变成原子操作，防止两个 `str_replace` 并发交错丢失修改。
3. **空文件特例**：`if not content: return "OK"`——空文件没有任何字符串可替换，直接成功返回。这避免了对刚 `touch` 出来的文件做无意义的报错。

> **如果不在锁内**：tool A 读到 v1，tool B 读到 v1 并写出 v2（含修改 X），tool A 写出 v1' 覆盖 v2，修改 X 丢失。Sandbox 内可能有多个 subagent 并发跑，这是真实存在的并发面。

### 7.7.5 `ls_tool`（`tools.py:1272-1316`）

`ls` 输出经过 `_truncate_ls_output`（`tools.py:1200-1220`），默认上限 20000 字符。截断策略是头截断（保留前面的目录结构）。`list_dir` 内部有 `IGNORE_PATTERNS`（`search.py:7-57`），跳过 `.git`、`node_modules`、`__pycache__` 等噪声目录。

> **如果不过滤 `.git`**：进入一个真实仓库，`ls /mnt/user-data/workspace` 返回 5000 个 `.git/objects/...` 文件，agent 的下一步操作再也找不到要看的源代码了。

### 7.7.6 `glob_tool` / `grep_tool`（`tools.py:1319-1437`）

这两个工具的设计哲学在 `backend/docs/rfc-grep-glob-tools.md` 里讲得清楚。我把核心论点 distill 成一句话：

> **`glob` 和 `grep` 不是 shell 命令的包装，是结构化、只读、受限、可审计的原生工具。**

为什么不直接让 agent 用 `bash find` / `bash grep`？RFC 给出四条理由：

1. **更稳定的跨环境行为**：本地、Docker、AIO sandbox 不依赖容器里是否装了 `rg`；不会因为 macOS 的 BSD `grep` 和 Linux GNU `grep` 行为差异而漂移。
2. **更强的安全与审计**：参数是 `pattern + path + max_results`，天然比任意 shell 命令更容易做 rate limit 和 audit log。
3. **更好的 token 效率**：`grep` 返回命中摘要（路径 + 行号 + 截断的行），不返回整段文件。模型对少数候选位置再调 `read_file`。
4. **在禁用 host bash 的本地模式下能用**：`LocalSandbox` 默认禁 bash，但 `glob` / `grep` 仍然可用——文件系统的探索能力不依赖 shell。

实现上，两个工具都有强约束：

- `glob.max_results`：默认 200，上限 1000（`tools.py:39-40`）。
- `grep.max_results`：默认 100，上限 500（`tools.py:41-42`）。
- 单行摘要截断到 200 字符（`search.py:60`）。
- 跳过单文件 > 1MB 或二进制文件（`search.py:189-191`）。
- ReDoS 防护：跳过单行 > 2000 字符的行，防止 catastrophic backtracking（`search.py:194`）。
- truncated 时返回 `(matches, True)`，工具层在结尾追加 `...truncated...` 提示（`_format_grep_results`，`tools.py:392-403`）。

> **如果用 `bash rg ...`**：模型要自己处理 quoting、容器里可能没装 `rg`、每次调用都要付一次 shell 启动开销、输出格式跟着 `rg` 版本变、超过上下文上限时只能让模型自己加 `head`。**结构化工具把这些细节内化到代码里，agent 只需描述意图。**

---

## 7.8　file_operation_lock：跨工具的同文件互斥

`sandbox/file_operation_lock.py:1-28` 实现了一个 `(sandbox_id, path)` 维度的 Lock 池：

```python
_FILE_OPERATION_LOCKS: weakref.WeakValueDictionary[_LockKey, threading.Lock] = weakref.WeakValueDictionary()
_FILE_OPERATION_LOCKS_GUARD = threading.Lock()

def get_file_operation_lock(sandbox: Sandbox, path: str) -> threading.Lock:
    lock_key = (sandbox.id, path)
    with _FILE_OPERATION_LOCKS_GUARD:
        lock = _FILE_OPERATION_LOCKS.get(lock_key)
        if lock is None:
            lock = threading.Lock()
            _FILE_OPERATION_LOCKS[lock_key] = lock
        return lock
```

三个细节值得注意：

1. **`WeakValueDictionary`**：当某个 `(sandbox_id, path)` 没有线程持有时，Lock 会被 GC 回收。长跑进程里，1000 个 thread × 1000 个文件不会累积出 1M 个 Lock 对象。
2. **`(sandbox_id, path)` 而不是 `path`**：两个 thread 都写 `/mnt/user-data/workspace/foo.txt`——它们是**不同 sandbox** 里的不同文件，没必要互斥。如果 key 只用 path，两个无关 thread 会被强制串行化。
3. **`_FILE_OPERATION_LOCKS_GUARD` 包裹查询和插入**：避免两个并发线程同时发现 key 不存在，各自创建一个 Lock，导致互斥失效。

`write_file_tool` 和 `str_replace_tool` 都用了这个锁。`read_file_tool` 没用——因为单次 `read_file` 是原子的（一次 `f.read()`），并不会被中间打断。

---

## 7.9　安全设计：Defense-in-Depth

把上文出现过的安全机制拉出来排成一张表：

| 防护层 | 防什么 | 实现位置 |
|--------|--------|----------|
| 路径前缀白名单 | 越权访问 `/etc/passwd` | `validate_local_tool_path` (`tools.py:585-636`) |
| `..` traversal 检测 | `/mnt/user-data/workspace/../../etc/passwd` | `_reject_path_traversal` (`tools.py:576-582`) |
| 解析后再 `relative_to(root)` 验证 | symlink 攻击（指向 root 之外） | `_validate_resolved_user_data_path` (`tools.py:639-664`) |
| 禁 `file://` URL | `curl file:///etc/passwd` 形式的旁路 | `_FILE_URL_PATTERN` (`tools.py:24, 910-912`) |
| host bash gate | LocalSandbox 默认禁 bash | `is_host_bash_allowed` (`security.py:35-45`) |
| `bash` 的 token 级路径校验 | shell 解析下的 `cd` / 命令行参数 | `_validate_local_bash_shell_tokens` (`tools.py:826-883`) |
| symlink within-root 校验 | `glob` / `grep` 跟着 symlink 出根 | `list_dir.py:42-56`, `search.py:185-189` |
| 二进制 / 大文件跳过 | `grep` 扫到 1GB 镜像 | `search.py:97-102, 189-191` |
| 输出反向掩码 | 真实路径泄漏让 agent 学到走捷径 | `mask_local_paths_in_output` (`tools.py:502-573`) |
| 文件锁 | 并发写丢失修改 | `file_operation_lock.py` |

每一层单独看都不够；叠在一起才形成纵深防御。例如：

- 只有路径前缀白名单，`validate_local_tool_path("/mnt/user-data/workspace/symlink-to-etc")` 通过，但 `read_file` 跟到 `/etc/...`——所以需要 symlink within-root 校验。
- 只有 within-root 校验，模型用 `bash cat /mnt/user-data/workspace/../../etc/passwd`——所以需要 `..` traversal 检测。
- 只有 `..` 检测，模型用 `bash curl file:///etc/passwd`——所以需要 `file://` 拦截。
- 即使前面全过，模型在 LocalSandbox 下能跑任意 bash——所以需要 host bash gate。

> **DRY 不是教条**：同一个"路径合法吗"的判断，文件工具走 `validate_local_tool_path`，bash 工具走 `validate_local_bash_command_paths`，两者并不复用同一个函数。原因是它们检测的输入维度不同——前者是单个路径，后者是 shell token 流，后者还要识别 `cd`、`pushd`、`command builtin` 等 shell 内置。强行抽象会损害可读性。

---

## 7.10　工程启示

**1. 工具 = 用户输入。**
LLM 输出可能被 prompt injection 操控，所以工具调用必须当成"不可信用户输入"对待。Defense-in-depth 不是过度工程，是这个信任模型的必然推论。每删一道防护就要问：上游被攻破时，下游有没有兜底？

**2. 抽象 Provider 是 LocalSandbox 存在的理由。**
如果只有 AioSandbox，开发体验会很糟——本地起 Docker、初次拉镜像、调试时容器里没有源码软链。LocalSandbox 牺牲安全换便捷，但必须用 host bash gate 让"切换到生产"是配置改一行的事。Provider 抽象保证了开发-生产的语义一致：同一份 agent 代码，本地跑 LocalSandbox，生产跑 AioSandbox，业务逻辑零改动。

**3. 1582 行的 tools.py 不是失控，是工程现实。**
纯 LLM 工具看起来"就是个函数"，但要把它做到生产级别，至少要处理：路径校验、虚拟路径解析、反向掩码、输出截断、字符级预算、错误归一化、并发锁、symlink 防护、二进制跳过。每一个细节都对应一个真实场景里会出现的 bug。1582 行除以 7 个工具，平均每个工具 226 行——并不夸张。这也解释了为什么"让 GPT 帮我写一个 read_file 工具"听起来简单，做到 production 是另一个量级。

**4. 截断策略要按工具分。**
bash 用中间截断，read_file 用头截断，ls 用头截断。差别来自"信息分布"——bash 错误可能在任意位置，源码信息密集在头部。不同的语义就需要不同的策略。简单地"丢尾巴"会让 agent 失去对错误的感知，"丢中间"会让源码 import 段消失。这是从 token 经济到 UX 的细致权衡。

**5. 警惕 shell wrapper。**
`grep` 和 `glob` 完全用 Python 标准库实现而不是包装 `rg` / `find`，这个决策的背后是"语义稳定 > 性能"。对一个 agent harness 来说，行为可预测比微秒级速度更重要。当性能真成瓶颈时，再在 provider 内部加 `rg` 优化，外部 schema 不变——这是开放-封闭原则在 agent 工具层的体现。

把 sandbox 这一章读完，应该能对一个判断有切身感受：**LLM agent 的工程难度，不在 prompt，不在 RAG，而在工具层的边界设计**。模型再聪明也会被骗，但工具如果抽象正确、防护正确、截断正确，就算被骗也不至于把宿主机端走。这是 DeerFlow 在 sandbox/ 这 2000 多行代码里写下的工程信条。
