# Trae Agent — Code Wiki

> **Trae Agent** 是一个基于 LLM 的通用软件工程 Agent，由字节跳动开源。它提供模块化、可扩展的架构，支持多种 LLM 提供商、丰富的工具生态、交互式 CLI、轨迹录制以及 Docker/MCP 集成。
>
> 技术报告：[arXiv:2507.23370](https://arxiv.org/abs/2507.23370)

---

## 目录

- [1. 项目概览](#1-项目概览)
- [2. 项目目录结构](#2-项目目录结构)
- [3. 整体架构](#3-整体架构)
- [4. Agent 模块](#4-agent-模块)
- [5. Tools 模块](#5-tools-模块)
- [6. LLM Client 模块](#6-llm-client-模块)
- [7. 配置模块](#7-配置模块)
- [8. CLI 模块](#8-cli-模块)
- [9. Console 模块](#9-console-模块)
- [10. MCP 集成](#10-mcp-集成)
- [11. Docker 模式](#11-docker-模式)
- [12. Trajectory Recorder](#12-trajectory-recorder)
- [13. LakeView](#13-lakeview)
- [14. 依赖关系图](#14-依赖关系图)
- [15. 项目运行方式](#15-项目运行方式)
- [16. 扩展开发指南](#16-扩展开发指南)
- [17. Evaluation 模块](#17-evaluation-模块)

---

## 1. 项目概览

| 项目属性 | 说明 |
|---|---|
| **语言** | Python 3.12+ |
| **版本** | 0.1.0 |
| **许可证** | MIT |
| **构建系统** | Hatchling (pyproject.toml) |
| **包管理器** | uv |
| **CLI 入口** | `trae-cli` |
| **核心代码文件** | 48 个 `.py` 文件，约 9,000+ 行 |

### 核心特性

- 🤖 **多 LLM 支持** — OpenAI / Anthropic / Azure / OpenRouter / Ollama / Doubao / Google Gemini
- 🛠️ **工具生态** — Bash、文件编辑（str_replace + JSONPath）、Sequential Thinking、Task Done、CKG（代码知识图谱）、MCP 工具
- 🎯 **交互式 CLI** — 简单模式和 Rich (Textual TUI) 模式
- 🐳 **Docker 模式** — 支持镜像、容器 ID、Dockerfile、tar 文件四种启动方式
- 🔌 **MCP 协议** — 通过 stdio transport 集成任意 MCP Server
- 📊 **轨迹录制** — 完整记录 LLM 交互、Agent 步骤、工具调用
- 🌊 **LakeView** — 对每个 Agent 步骤生成简短摘要

---

## 2. 项目目录结构

```
trae-agent/
├── trae_agent/                     # 核心包
│   ├── __init__.py                 # 公共 API 导出
│   ├── cli.py                      # CLI 入口 (trae-cli)
│   ├── agent/                      # Agent 模块
│   │   ├── __init__.py
│   │   ├── agent.py                # Agent 工厂/门面
│   │   ├── agent_basics.py         # 数据结构 (AgentStep, AgentExecution)
│   │   ├── base_agent.py           # 抽象基类 BaseAgent
│   │   ├── trae_agent.py           # 具体实现 TraeAgent
│   │   └── docker_manager.py       # Docker 容器管理
│   ├── tools/                      # 工具模块
│   │   ├── __init__.py             # 工具注册表 tools_registry
│   │   ├── base.py                 # Tool, ToolExecutor, ToolCall 等基类
│   │   ├── bash_tool.py            # Bash 执行工具
│   │   ├── edit_tool.py            # str_replace 风格文件编辑
│   │   ├── edit_tool_cli.py        # CLI 版本的 edit_tool (PyInstaller 打包)
│   │   ├── json_edit_tool.py       # JSONPath 风格 JSON 编辑
│   │   ├── json_edit_tool_cli.py   # CLI 版本的 json_edit_tool
│   │   ├── mcp_tool.py             # MCP 工具适配器
│   │   ├── sequential_thinking_tool.py  # 顺序思考工具
│   │   ├── task_done_tool.py       # 任务完成标记
│   │   ├── docker_tool_executor.py # Docker 模式下的工具执行代理
│   │   ├── run.py                  # 子进程运行辅助函数
│   │   └── ckg/
│   │       ├── base.py
│   │       ├── ckg_database.py     # 代码知识图谱数据库 (tree-sitter)
│   │       └── ckg_tool.py
│   ├── prompt/
│   │   └── agent_prompt.py         # System Prompt 定义
│   └── utils/
│       ├── config.py               # YAML 配置解析
│       ├── legacy_config.py        # JSON 旧版配置兼容
│       ├── constants.py
│       ├── mcp_client.py           # MCP 协议客户端
│       ├── trajectory_recorder.py  # 轨迹录制
│       ├── lake_view.py            # 步骤摘要 (LLM 总结)
│       ├── llm_clients/            # LLM 客户端族
│       │   ├── llm_client.py       # LLMClient 门面 (Provider 路由)
│       │   ├── base_client.py      # BaseLLMClient 抽象基类
│       │   ├── llm_basics.py       # 消息/响应数据结构
│       │   ├── openai_client.py
│       │   ├── anthropic_client.py
│       │   ├── azure_client.py
│       │   ├── doubao_client.py
│       │   ├── google_client.py
│       │   ├── ollama_client.py
│       │   ├── openrouter_client.py
│       │   ├── openai_compatible_base.py
│       │   └── retry_utils.py
│       └── cli/                    # CLI 控制台
│           ├── cli_console.py      # CLIConsole 抽象基类
│           ├── console_factory.py # 工厂
│           ├── simple_console.py   # 简单实现
│           └── rich_console.py     # Rich/Textual TUI 实现
├── evaluation/                     # 评估模块
│   ├── run_evaluation.py
│   ├── patch_selection/            # Selector Agent 与 patch 评估
│   └── utils.py
├── tests/                          # 单元测试
├── docs/                           # 文档
├── server/                         # HTTP Server 原型 (Roadmap)
└── pyproject.toml                  # 项目配置
```

---

## 3. 整体架构

### 3.1 分层架构图

```
┌──────────────────────────────────────────────────────────────────────┐
│                          CLI Entry Point                            │
│                     trae_agent/cli.py (click)                        │
└─────────────┬────────────────────────────────────┬──────────────────┘
              │                                    │
     ┌────────▼────────┐                  ┌─────────▼─────────┐
     │   Config.py     │                  │ Console UI Layer    │
     │ YAML Parsing   │                  │ SimpleCLIConsole    │
     │ MCP Server Cfg │                  │ RichCLIConsole      │
     └────────┬───────┘                  └─────────┬─────────┘
              │                                    │
     ┌────────▼─────────────────────────────────────▼──────────┐
     │                  Agent Layer                             │
     │  Agent (工厂) → TraeAgent (BaseAgent)                   │
     │  ┌─────────────┐                                        │
     │  │ execute_task│  while steps <= max_steps:             │
     │  │   ┌──────┐  │    LLM 思考 → Tool 调用 → 结果返回     │
     │  │   │ LLM  │  │                                        │
     │  │   │ ↕ ↓ │  │                                        │
     │  │   │ Tools │ │                                        │
     │  │   └──┬───┘  │                                        │
     │  └─────────────┘                                        │
     └────────┬──────────────────────────────┬─────────────────┘
              │                              │
    ┌─────────▼──────────┐         ┌─────────▼──────────────┐
    │  LLM Client Layer   │         │   Tools Layer          │
    │  LLMClient (路由)   │         │   ToolExecutor         │
    │  ├ OpenAIClient     │         │   ├ BashTool           │
    │  ├ AnthropicClient  │         │   ├ TextEditorTool     │
    │  ├ GoogleClient     │         │   ├ JSONEditTool       │
    │  ├ OllamaClient     │         │   ├ SequentialThinking │
    │  ├ AzureClient      │         │   ├ TaskDoneTool       │
    │  ├ DoubaoClient     │         │   ├ CKGTool            │
    │  └ OpenRouterClient │         │   └ MCPTool            │
    └─────────────────────┘         └──────────┬────────────┘
                                                │
                                      ┌─────────▼──────────────┐
                                      │  Tool Implementations   │
                                      │  DockerToolExecutor     │
                                      │  BashSession (async)    │
                                      └─────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│                        横切关注点                                      │
│  TrajectoryRecorder  |  LakeView  |  MCPClient  |  DockerManager    │
└──────────────────────────────────────────────────────────────────────┘
```

### 3.2 核心执行流程

一个典型的 `run` 命令执行步骤：

1. **CLI 解析** — `cli.py` 解析参数，加载 YAML 配置
2. **创建 Agent** — `Agent(agent_type, config, trajectory_file, console)`
3. **MCP 初始化** — 若配置了 `allow_mcp_servers`，启动 MCP stdio 会话
4. **new_task()** — 构建 System Prompt + User Message，初始化 tools
5. **execute_task() 主循环**（最多 `max_steps` 步）：
   - 调用 `LLMClient.chat()` 获取模型响应
   - 如果响应包含 `tool_calls` → `ToolExecutor.execute_tool_call()` 执行
   - 如果模型调用了 `task_done` 工具 → 检测任务完成（可能检查 git diff）
   - 每步都更新 CLI Console 和 Trajectory Recorder
6. **收尾** — 关闭工具资源（Bash 进程、MCP 会话）、保存轨迹、输出结果

---

## 4. Agent 模块

### 4.1 类继承关系

```
ABC
└── BaseAgent (base_agent.py)          # 抽象基类，定义执行循环
    └── TraeAgent (trae_agent.py)      # 具体 Agent 实现
```

### 4.2 Agent 门面层

| 文件 | 类/函数 | 说明 |
|---|---|---|
| `agent.py` | `AgentType` (Enum) | Agent 类型枚举（目前只有 `TraeAgent`） |
| `agent.py` | `Agent` | 工厂 + 门面，根据 AgentType 创建具体 Agent 实例，管理 Trajectory 和 Console |

### 4.3 BaseAgent — 抽象基类

**文件**: `trae_agent/agent/base_agent.py`

| 方法 | 说明 |
|---|---|
| `__init__(agent_config, docker_config, docker_keep)` | 初始化 LLMClient、Tools（从 `tools_registry` 按名称加载）、可选 Docker 模式 |
| `new_task(task, extra_args, tool_names)` | ⚠️ **抽象方法**，子类实现：构建 initial_messages（system + user） |
| `execute_task() -> AgentExecution` | **核心循环** — 思考 → LLM → Tool Call → 反思 → 结束检测 |
| `_run_llm_step(step, messages, execution)` | 单步执行：LLM 推理 → 检测 tool_calls 或 task_completed |
| `_tool_call_handler(tool_calls, step)` | 分发工具调用（支持 parallel/sequential 模式） |
| `reflect_on_result(tool_results)` | 反思机制，基类有默认实现 |
| `llm_indicates_task_completed(response)` | 基于响应内容关键字检测完成（"task completed", "done" 等） |
| `_is_task_completed(response)` | 子类可以增强（如 TraeAgent 检查 git diff） |
| `task_incomplete_message()` | 未完成时的重试提示 |
| `cleanup_mcp_clients()` | ⚠️ **抽象方法**，清理 MCP 资源 |
| `_close_tools()` | 释放 Bash 等工具进程资源 |

**BaseAgent 状态流**:

```
  IDLE ──execute_task()──▶ RUNNING
                           │
              ┌────────────┼─────────────┐
              ▼            ▼             ▼
          THINKING    CALLING_TOOL    REFLECTING
              │            │             │
              └──────┬─────┴─────────────┘
                     ▼
                 COMPLETED
                     │
         ┌───────────┼───────────┐
         ▼                       ▼
      COMPLETED              ERROR
  (AgentState.COMPLETED)  (AgentState.ERROR)
```

### 4.4 TraeAgent — 具体实现

**文件**: `trae_agent/agent/trae_agent.py`

TraeAgent 是 BaseAgent 的软件工程专用子类。

| 属性/方法 | 说明 |
|---|---|
| `project_path: str` | 项目根路径 |
| `base_commit: str \| None` | 可选，用于比较 git diff 的基准 commit |
| `must_patch: str` | `"true"` 时强制必须有 patch 才算完成 |
| `patch_path: str \| None` | 指定 patch 输出路径 |
| `mcp_servers_config` / `allow_mcp_servers` | MCP 服务器配置 |
| `mcp_tools: list[Tool]` | 动态发现的 MCP 工具 |
| `mcp_clients: list[MCPClient]` | 追踪 MCP 客户端以便清理 |
| `new_task(...)` | 构建 System Prompt + 用户消息（含 project_path、issue、base_commit 等） |
| `initialise_mcp()` | **异步**：连接所有配置的 MCP Server，发现工具 |
| `discover_mcp_tools()` | 通过 MCPClient 连接 stdio transport 的 MCP Server |
| `execute_task()` | 覆写基类，增加 trajectory finalize 和 patch 输出 |
| `get_system_prompt()` | 返回 `TRAE_AGENT_SYSTEM_PROMPT` |
| `get_git_diff()` | 执行 `git diff` 获取当前更改 |
| `remove_patches_to_tests(model_patch)` | 从 patch 中去除 tests/ 目录更改（用于 SWE-bench 验收） |
| `llm_indicates_task_completed()` | **重载** — 检测 LLM 是否调用了 `task_done` 工具 |
| `_is_task_completed()` | **重载** — 当 `must_patch=true` 时检查 git diff 是否非空 |
| `cleanup_mcp_clients()` | 清理所有 MCP 客户端 |

### 4.5 数据结构 (agent_basics.py)

| 类/枚举 | 类型 | 说明 |
|---|---|---|
| `AgentStepState` | Enum | THINKING / CALLING_TOOL / REFLECTING / COMPLETED / ERROR |
| `AgentState` | Enum | IDLE / RUNNING / COMPLETED / ERROR |
| `AgentStep` | dataclass | 单步执行：step_number, state, thought, tool_calls, tool_results, llm_response, reflection, error |
| `AgentExecution` | dataclass | 整个任务的封装：task, steps[], final_result, success, total_tokens, execution_time, agent_state |
| `AgentError` | Exception | Agent 相关错误基类 |

---

## 5. Tools 模块

### 5.1 Tool 继承体系

```
ABC
└── Tool (base.py)                        # 抽象基类
    ├── BashTool                          # bash_tool.py
    ├── TextEditorTool                    # edit_tool.py
    ├── JSONEditTool                      # json_edit_tool.py
    ├── SequentialThinkingTool            # sequential_thinking_tool.py
    ├── TaskDoneTool                      # task_done_tool.py
    ├── CKGTool                           # ckg_tool.py
    └── MCPTool                           # mcp_tool.py (动态创建)
```

### 5.2 Tool 基类 (base.py)

**文件**: `trae_agent/tools/base.py`

```python
class Tool(ABC):
    def __init__(self, model_provider: str | None = None)
    # 需要子类实现：
    def get_name() -> str
    def get_description() -> str
    def get_parameters() -> list[ToolParameter]
    async def execute(arguments) -> ToolExecResult
    # 可选：
    async def close()  # 资源清理（如 Bash 进程）

    # 内置：
    def json_definition() -> dict     # 生成工具的 JSON Schema
    def get_input_schema() -> dict    # 按 provider 要求处理 (OpenAI strict mode)
```

**数据类**:

| 类 | 说明 |
|---|---|
| `ToolCall` | LLM 返回的工具调用：name, call_id, arguments, id |
| `ToolCallArguments` | `dict[str, str\|int\|float\|dict\|list\|None]` |
| `ToolExecResult` | 工具执行中间结果：output, error, error_code |
| `ToolResult` | 最终结果：success, result, error, call_id, name |
| `ToolParameter` | 参数定义：name, type, description, enum, items, required |
| `ToolError` | 工具执行异常 |

### 5.3 ToolExecutor

```python
class ToolExecutor:
    def __init__(self, tools: list[Tool])
    async def execute_tool_call(tool_call: ToolCall) -> ToolResult
    async def parallel_tool_call(tool_calls: list[ToolCall]) -> list[ToolResult]
    async def sequential_tool_call(tool_calls: list[ToolCall]) -> list[ToolResult]
    async def close_tools()   # 释放所有工具资源
```

- `parallel_tool_call`: 使用 `asyncio.gather` 并行执行
- `sequential_tool_call`: 逐个 await
- `_normalize_name()`: 工具名归一化（小写 + 去下划线）

### 5.4 工具注册表

```python
# trae_agent/tools/__init__.py
tools_registry: dict[str, type[Tool]] = {
    "bash": BashTool,
    "str_replace_based_edit_tool": TextEditorTool,
    "json_edit_tool": JSONEditTool,
    "sequentialthinking": SequentialThinkingTool,
    "task_done": TaskDoneTool,
    "ckg": CKGTool,
}
```

### 5.5 BashTool — bash_tool.py

支持持久 bash 会话，命令状态在多轮调用间保持。

| 内部类 | 说明 |
|---|---|
| `_BashSession` | 管理一个 asyncio 子进程 shell |

**_BashSession 关键实现**：
- **Sentinel 机制** — 在命令后输出 `echo ...ERROR_CODE...` banner，读取直到 banner 出现
- **超时控制** — 默认 120s，超时后标记 `_timed_out` 并要求 restart
- **跨平台** — Unix 用 `/bin/bash` + `os.setsid`；Windows 用 `cmd.exe /v:on`
- **资源清理** — `stop()` 先 terminate + 5s timeout，不行再 kill

### 5.6 TextEditorTool — edit_tool.py

4 个子命令：`view` / `create` / `str_replace` / `insert`

- **str_replace** — 要求 `old_str` 在文件中**唯一**，否则拒绝替换（防止误改）
- **view** — 支持目录（列出 2 层）或文件（带行号），可选 `view_range`
- **路径验证** — 必须是绝对路径

### 5.7 JSONEditTool — json_edit_tool.py

基于 [jsonpath-ng](https://github.com/h2non/jsonpath-ng) 的结构化 JSON 编辑。

| 操作 | 说明 |
|---|---|
| `view` | 显示完整 JSON 或指定 JSONPath 结果 |
| `set` | 用 JSONPath 定位并更新值 |
| `add` | 对象加新键或数组插元素 |
| `remove` | 删除指定 JSONPath 的元素 |

### 5.8 SequentialThinkingTool — sequential_thinking_tool.py

提供结构化的分步思考能力。支持：
- revision（修订之前的想法）
- branching（分支探索不同方案）
- 动态调整 `total_thoughts`

### 5.9 TaskDoneTool — task_done_tool.py

空参数工具。TraeAgent 通过检测 LLM 是否调用此工具来判断任务完成。

### 5.10 CKGTool — 代码知识图谱

**文件**: `trae_agent/tools/ckg/`

使用 [tree-sitter](https://github.com/tree-sitter/tree-sitter) + SQLite 构建代码知识图谱，支持：
- `search_function` — 按名称搜索函数
- `search_class` — 按名称搜索类（含字段/方法列表）
- `search_class_method` — 搜索类方法

支持 Python、JavaScript、TypeScript、Go、Rust 等语言（通过 `tree-sitter-languages==1.10.2`）。

### 5.11 DockerToolExecutor — docker_tool_executor.py

在 Docker 模式下作为 ToolExecutor 的代理层：
- 对于需要在容器内执行的工具（`bash`、`str_replace_based_edit_tool`、`json_edit_tool`），通过 `docker cp` 或 `pexpect` 转发命令到容器内预编译的 CLI 二进制
- 其他工具走原生执行

---

## 6. LLM Client 模块

### 6.1 架构

```
ABC
└── BaseLLMClient (base_client.py)        # 抽象基类
    ├── OpenAIClient (openai_client.py)
    ├── AnthropicClient (anthropic_client.py)
    ├── AzureClient (azure_client.py)      # 继承 OpenAIClient
    ├── OpenRouterClient (openrouter_client.py)  # 继承 OpenAIClient
    ├── DoubaoClient (doubao_client.py)    # 继承 OpenAICompatibleBase
    ├── OllamaClient (ollama_client.py)    # 继承 OpenAICompatibleBase
    └── GoogleClient (google_client.py)

LLMClient (llm_client.py)                  # 门面 + Provider 路由
LLMProvider (Enum)                        # OPENAI/ANTHROPIC/AZURE/OLLAMA/OPENROUTER/DOUBAO/GOOGLE
```

### 6.2 LLMClient 门面

**文件**: `trae_agent/utils/llm_clients/llm_client.py`

```python
class LLMClient:
    def __init__(self, model_config: ModelConfig)
    def chat(messages, model_config, tools, reuse_history) -> LLMResponse
    def set_trajectory_recorder(recorder) -> None
    def set_chat_history(messages) -> None
```

构造时根据 `model_config.model_provider.provider` 字符串 match 创建对应子类实例。

### 6.3 BaseLLMClient

```python
class BaseLLMClient(ABC):
    def __init__(self, model_config)
    # 属性：api_key, base_url, api_version, trajectory_recorder
    def set_trajectory_recorder(recorder)
    @abstractmethod def set_chat_history(messages)
    @abstractmethod def chat(messages, model_config, tools, reuse_history) -> LLMResponse
    def supports_tool_calling(model_config) -> bool
```

### 6.4 数据结构 (llm_basics.py)

| 类 | 说明 |
|---|---|
| `LLMMessage` | role (system/user/assistant), content, tool_call, tool_result |
| `LLMResponse` | content, usage, model, finish_reason, tool_calls |
| `LLMUsage` | input_tokens, output_tokens, cache_creation_input_tokens, cache_read_input_tokens, reasoning_tokens |

### 6.5 Provider 实现要点

#### OpenAIClient
- 使用新版 Responses API (`openai.OpenAI().responses.create`)
- 使用 `strict=True` 的 `FunctionToolParam`
- 特殊处理 o3/o4-mini/gpt-5 系列（不支持 temperature）
- 内置消息历史管理（`message_history: ResponseInputParam`）
- 自动记录 trajectory

#### AnthropicClient
- 使用 Messages API
- 支持 `thinking` block 和 `tool_use` block
- 处理 cache_control 参数

#### GoogleClient
- 使用 Google GenAI SDK (`google-genai>=1.24.0`)
- 支持 candidate_count 多候选

#### OllamaClient / DoubaoClient
- 继承 `OpenAICompatibleBase`
- 通过 `base_url` 指向兼容 OpenAI 的端点

#### AzureClient
- 继承 OpenAIClient
- 对 gpt-5/o3/o4-mini 使用 `max_completion_tokens` 而非 `max_tokens`

### 6.6 重试机制 (retry_utils.py)

`retry_with` 装饰器 — 指数退避重试，捕获常见 API 错误（Rate Limit、Timeout、Service Unavailable）。

---

## 7. 配置模块

**文件**: `trae_agent/utils/config.py`

### 7.1 YAML 配置结构

```yaml
model_providers:          # Provider 定义
  anthropic:
    api_key: xxx
    provider: anthropic   # 对应 LLMProvider 枚举值
    base_url: optional
    api_version: optional (Azure)

models:                   # 模型引用 Provider
  trae_agent_model:
    model_provider: anthropic    # 引用上面的 key
    model: claude-sonnet-4-20250514
    max_tokens: 4096
    temperature: 0.5
    top_p: 1.0
    top_k: 0
    parallel_tool_calls: true
    max_retries: 3

lakeview:                 # 可选，步骤摘要模型
  model: trae_agent_model

mcp_servers:              # MCP 服务器定义
  playwright:
    command: npx
    args: ["@playwright/mcp@0.0.27"]

allow_mcp_servers:        # 允许的 MCP Server 白名单
  - playwright

agents:                   # Agent 配置
  trae_agent:
    enable_lakeview: true
    model: trae_agent_model
    max_steps: 200
    tools:
      - bash
      - str_replace_based_edit_tool
      - sequentialthinking
      - task_done
```

### 7.2 核心配置类

| 类 | 说明 |
|---|---|
| `ModelProvider` | api_key, provider, base_url, api_version |
| `ModelConfig` | model, model_provider, temperature, top_p, top_k, parallel_tool_calls, max_retries, max_tokens, max_completion_tokens |
| `AgentConfig` | allow_mcp_servers, mcp_servers_config, max_steps, model, tools |
| `TraeAgentConfig` | 继承 AgentConfig，增加 `enable_lakeview` |
| `LakeviewConfig` | model |
| `MCPServerConfig` | command/args/env/cwd/url/http_url/tcp/timeout 等 |
| `Config` | 顶层容器类 |

### 7.3 配置优先级

**CLI 参数 > 环境变量 > 配置文件 > 默认值**

```python
def resolve_config_value(*, cli_value, config_value, env_var=None)
```

环境变量映射：`{PROVIDER_UPPER}_API_KEY`, `{PROVIDER_UPPER}_BASE_URL`

### 7.4 Config.create() 解析流程

1. 读取 YAML 文件
2. 解析 `model_providers` → `dict[str, ModelProvider]`
3. 解析 `models` → `dict[str, ModelConfig]`（关联对应的 ModelProvider）
4. 可选解析 `lakeview` / `mcp_servers` / `allow_mcp_servers`
5. 解析 `agents`，目前只支持 `trae_agent`

### 7.5 旧版 JSON 兼容

`Config.create_from_legacy_config()` 通过 `LegacyConfig`（`legacy_config.py`）读取旧的 JSON 格式，内部转换为新的 Config 对象树。

---

## 8. CLI 模块

**文件**: `trae_agent/cli.py`，使用 `click` 框架

### 8.1 命令列表

| 命令 | 说明 |
|---|---|
| `trae-cli run <task>` | 执行单个任务 |
| `trae-cli run -f <file>` | 从文件读取任务描述 |
| `trae-cli interactive` | 交互式会话模式 |
| `trae-cli show-config` | 显示当前解析后的配置 |
| `trae-cli tools` | 列出所有可用工具 |

### 8.2 run 命令关键参数

| 参数 | 说明 |
|---|---|
| `--provider/-p` | 覆盖 LLM provider |
| `--model/-m` | 覆盖模型名 |
| `--model-base-url` | 覆盖 API base URL |
| `--api-key/-k` | 覆盖 API key |
| `--max-steps` | 覆盖最大步数 |
| `--working-dir/-w` | 设置工作目录 |
| `--must-patch/-mp` | 强制要求必须生成 patch 才算完成 |
| `--trajectory-file/-t` | 指定轨迹输出文件 |
| `--config-file` | 指定配置文件路径 (默认 `trae_config.yaml`) |
| `--console-type/-ct` | `simple` 或 `rich` |
| `--agent-type/-at` | 目前只有 `trae_agent` |
| `--docker-image` | Docker 镜像 |
| `--docker-container-id` | 附加到已有容器 |
| `--dockerfile-path` | 从 Dockerfile 构建 |
| `--docker-image-file` | 从 tar 文件加载镜像 |
| `--docker-keep` | 完成后是否保留容器（默认 True） |

### 8.3 run 执行流程

```
cli.run()
  ├─ resolve_config_file()           # 兼容 YAML/JSON
  ├─ check_docker()                  # Docker 模式前置检查
  ├─ Config.create().resolve_config_values()
  ├─ ConsoleFactory.create_console()
  ├─ Agent(agent_type, config, trajectory_file, console, docker_config)
  └─ asyncio.run(agent.run(task, task_args))
       ├─ agent.agent.new_task()       # 构建 initial_messages
       ├─ agent.agent.initialise_mcp() # MCP 发现
       └─ agent.agent.execute_task()   # 主循环
```

### 8.4 interactive 模式

Simple Console 下用 `asyncio.create_task` 同时启动 console 和 agent；Rich Console 下把控制权交给 Textual TUI 应用。

### 8.5 辅助函数

| 函数 | 说明 |
|---|---|
| `check_docker(timeout=3)` | 检查 docker CLI + daemon 可用性 |
| `build_with_pyinstaller()` | 将 edit_tool 和 json_edit_tool 打包为独立二进制（Docker 模式用） |
| `resolve_config_file()` | 支持 `trae_config.yaml` → fallback 到 `trae_config.json` |

---

## 9. Console 模块

### 9.1 类继承

```
ABC
└── CLIConsole (cli_console.py)
    ├── SimpleCLIConsole (simple_console.py)
    └── RichCLIConsole (rich_console.py)
```

### 9.2 CLIConsole 抽象接口

| 方法 | 说明 |
|---|---|
| `async start()` | 启动显示 |
| `update_status(agent_step, agent_execution)` | 更新状态显示 |
| `print_task_details(details: dict[str, str])` | 显示任务初始信息 |
| `print(message, color, bold)` | 打印消息 |
| `get_task_input() -> str \| None` | 交互模式获取用户输入 |
| `get_working_dir_input() -> str` | 获取工作目录 |
| `stop()` | 停止 |

### 9.3 ConsoleMode / ConsoleType

```python
class ConsoleMode(Enum):
    RUN = "run"           # 单次执行
    INTERACTIVE = "interactive"

class ConsoleType(Enum):
    SIMPLE = "simple"     # 文本 console (Rich 基础组件)
    RICH = "rich"         # Textual TUI
```

### 9.4 ConsoleFactory

```python
class ConsoleFactory:
    create_console(console_type, mode, lakeview_config) -> CLIConsole
    get_recommended_console_type(mode) -> ConsoleType
```

推荐策略：
- `INTERACTIVE` 模式 → RICH
- `RUN` 模式 → SIMPLE

### 9.5 RichCLIConsole

基于 [textual](https://textualize.io/) 构建 TUI：
- 多标签页显示（任务信息、步骤历史）
- 异步更新，每个 step 作为面板显示
- 可选的 LakeView 摘要面板（后台异步请求 LLM 生成摘要）

### 9.6 SimpleCLIConsole

基于 Rich 的简单输出：
- 每个 step 以 Table 形式打印
- 不维护屏幕状态，适合管道/日志场景

### 9.7 LakeView 步骤摘要

每个 Agent Step 完成后，RichCLIConsole 可以异步调用 LakeView 的 LLM 生成 1-2 句简短摘要。摘要会显示在 step panel 顶部，并保存到 trajectory。

---

## 10. MCP 集成

### 10.1 MCPClient

**文件**: `trae_agent/utils/mcp_client.py`

使用官方 [mcp Python SDK](https://github.com/modelcontextprotocol/python-sdk)。

| 方法 | 说明 |
|---|---|
| `connect_and_discover(server_name, server_config, tools_container, model_provider)` | stdio 连接 + 发现工具 → 创建 MCPTool 加入 tools_container |
| `connect_to_server(server_name, transport)` | 建立 `ClientSession` |
| `list_tools()` | 获取服务端工具列表 |
| `call_tool(name, args)` | 代理调用 |
| `cleanup(server_name)` | `AsyncExitStack.aclose()` 关闭所有会话 |

**连接协议**:
- ✅ stdio transport（命令行子进程）— **已实现**
- ❌ HTTP transport — NotImplementedError
- ❌ WebSocket transport — NotImplementedError

### 10.2 MCPTool 适配器

**文件**: `trae_agent/tools/mcp_tool.py`

动态 `Tool` 子类，从 `mcp.types.Tool` 自动生成：
- `get_name()` → `tool.name`
- `get_description()` → `tool.description`
- `get_parameters()` → 解析 `tool.inputSchema` 的 properties + required
- `execute(arguments)` → `MCPClient.call_tool(name, arguments)`

---

## 11. Docker 模式

### 11.1 DockerManager

**文件**: `trae_agent/agent/docker_manager.py`

管理容器生命周期 + 持久 shell（pexpect）。

| 启动方式 | 说明 |
|---|---|
| `image` | 直接用镜像启动新容器 |
| `container_id` | `docker exec -it` 附加到已有容器 |
| `dockerfile_path` | `docker build` 后启动 |
| `docker_image_file` | `docker load` tar 文件后启动 |

| 方法 | 说明 |
|---|---|
| `start()` | start/attach 容器 → `_copy_tools_to_container()` → `_start_persistent_shell()` |
| `execute(command, timeout=300)` | 通过持久 shell 执行命令（pexpect sendline + marker 捕获输出） |
| `stop()` | 关闭 shell → stop/remove 容器（若 managed） |
| `_copy_tools_to_container()` | `docker cp` 把预编译二进制拷到 `/agent_tools` |
| `_start_persistent_shell()` | `pexpect.spawn("docker exec -it ... /bin/bash")` |

### 11.2 DockerToolExecutor

**文件**: `trae_agent/tools/docker_tool_executor.py`

包装原始 ToolExecutor，对 Docker 专属工具（bash, edit_tool, json_edit_tool）：
1. 把命令序列化为 JSON
2. 通过 `pexpect sendline` 把命令发到容器内预编译的 CLI 二进制
3. 解析返回的 JSON 结果

---

## 12. Trajectory Recorder

**文件**: `trae_agent/utils/trajectory_recorder.py`

自动录制所有 Agent 执行轨迹，用于调试和分析。

| 方法 | 说明 |
|---|---|
| `start_recording(task, provider, model, max_steps)` | 初始化录制 |
| `record_llm_interaction(messages, response, provider, model, tools)` | 每次 LLM 调用记录 |
| `record_agent_step(step_number, state, ...)` | 每步执行记录 |
| `update_lakeview(step_number, lakeview_summary)` | 添加 LakeView 摘要 |
| `finalize_recording(success, final_result)` | 结束录制 |
| `save_trajectory()` | 立即持久化（JSON, indent=2） |

**输出文件**: `trajectories/trajectory_YYYYMMDD_HHMMSS.json`（可通过 `--trajectory-file` 自定义）

**JSON 结构**:
```json
{
  "task": "...",
  "start_time": "...",
  "end_time": "...",
  "provider": "...",
  "model": "...",
  "max_steps": 200,
  "llm_interactions": [...],
  "agent_steps": [...],
  "success": true,
  "final_result": "...",
  "execution_time": 123.45
}
```

---

## 13. LakeView

**文件**: `trae_agent/utils/lake_view.py`

对每个 Agent 步骤异步生成简短摘要，使用独立的 LLM 调用（可以用与主 Agent 相同或不同的模型）。

- 由 `CLIConsole` 触发更新（每个 step 完成后）
- 摘要显示在 RichConsole 的 Step Panel 顶部
- 也写入 Trajectory

---

## 14. 依赖关系图

### 14.1 模块级依赖

```
cli.py ──▶ Agent (agent.py) ──▶ Config ──▶ ModelConfig ──▶ ModelProvider
   │         │                       │
   │         ▼                       ▼
   │    TraeAgent ──▶ BaseAgent   LegacyConfig
   │         │
   │         ├──▶ LLMClient (门面) ──▶ 各 Provider Client
   │         │
   │         ├──▶ ToolExecutor ──▶ 各 Tool
   │         │
   │         ├──▶ DockerManager (可选)
   │         │
   │         ├──▶ MCPClient ──▶ MCPTool (动态)
   │         │
   │         └──▶ TrajectoryRecorder
   │
   ├──▶ ConsoleFactory ──▶ CLIConsole (Simple/Rich)
   │           │
   │           └──▶ LakeView (可选)
   │
   └──▶ click / rich / textual / python-dotenv
```

### 14.2 关键 Python 包依赖 (pyproject.toml)

| 包 | 版本 | 用途 |
|---|---|---|
| `openai` | >=1.86.0 | OpenAI API |
| `anthropic` | 0.54-0.60 | Anthropic API |
| `google-genai` | >=1.24.0 | Google Gemini |
| `ollama` | >=0.5.1 | 本地 Ollama |
| `click` | >=8.0 | CLI 框架 |
| `pydantic` | >=2.0 | 数据验证 |
| `python-dotenv` | >=1.0 | .env 文件加载 |
| `pyyaml` | >=6.0 | YAML 配置解析 |
| `rich` | >=13.0 | 终端美化 |
| `textual` | >=0.50 | TUI 框架 |
| `jsonpath-ng` | >=1.7 | JSONPath 表达式 |
| `tree-sitter` + `tree-sitter-languages` | 0.21.3 / 1.10.2 | 代码知识图谱 |
| `mcp` | 1.12.2 | MCP 协议 |
| `asyncclick` | >=8.0 | 异步 CLI 支持 |
| `docker` (optional) | >=7.1 | Docker SDK |
| `pexpect` (optional) | >=4.9 | pexpect 用于 Docker shell |

---

## 15. 项目运行方式

### 15.1 环境准备

```bash
# 1. 克隆仓库
git clone https://github.com/bytedance/trae-agent.git
cd trae-agent

# 2. 使用 uv 安装依赖
uv sync --all-extras
source .venv/bin/activate

# 3. 配置
cp trae_config.yaml.example trae_config.yaml
# 编辑 trae_config.yaml 填入 API key
```

### 15.2 配置 API Key（两种方式）

**方式 A — YAML 配置文件**:
```yaml
model_providers:
  openai:
    api_key: sk-xxxx
    provider: openai
models:
  default:
    model_provider: openai
    model: gpt-4o
agents:
  trae_agent:
    model: default
```

**方式 B — 环境变量**:
```bash
export OPENAI_API_KEY="sk-xxxx"
export ANTHROPIC_API_KEY="sk-ant-xxxx"
```

### 15.3 基础使用

```bash
# 运行任务
trae-cli run "Fix the bug in main.py"

# 交互式模式
trae-cli interactive

# 指定 provider 和 model
trae-cli run "Write tests" --provider anthropic --model claude-sonnet-4-20250514

# 查看配置
trae-cli show-config

# 列出可用工具
trae-cli tools
```

### 15.4 Docker 模式

```bash
# 使用镜像
trae-cli run "Add tests" --docker-image python:3.11 --working-dir /path/to/workdir

# 附加到已有容器
trae-cli run "Debug" --docker-container-id 91998a56056c

# Dockerfile 构建
trae-cli run "Build env" --dockerfile-path ./Dockerfile
```

### 15.5 MCP 集成

在 `trae_config.yaml` 中添加：
```yaml
mcp_servers:
  playwright:
    command: npx
    args: ["@playwright/mcp@0.0.27"]
allow_mcp_servers:
  - playwright
```

运行后 TraeAgent 会自动发现 Playwright MCP 提供的所有工具并注册。

### 15.6 运行测试

```bash
# 单元测试
uv run pytest tests/

# 带覆盖率
uv run pytest tests/ --cov=trae_agent

# 只跑 unit tests
uv run pytest tests/ -m "unit"
```

### 15.7 Pre-commit Hooks

```bash
# 安装
uv run pre-commit install

# 运行所有 hooks
uv run pre-commit run --all-files
```

---

## 16. 扩展开发指南

### 16.1 添加新的 Agent 类型

```python
# 1. 在 agent/ 下创建新文件
# trae_agent/agent/my_agent.py
from trae_agent.agent.base_agent import BaseAgent

class MyAgent(BaseAgent):
    def new_task(self, task, extra_args=None, tool_names=None):
        self._task = task
        self._initial_messages = [
            LLMMessage(role="system", content="你的 system prompt"),
            LLMMessage(role="user", content=task),
        ]
    
    async def cleanup_mcp_clients(self):
        pass  # 如果你不用 MCP

# 2. 在 AgentType 枚举添加值
# trae_agent/agent/agent.py
class AgentType(Enum):
    TraeAgent = "trae_agent"
    MyAgent = "my_agent"

# 3. 在 Agent.__init__ 中处理新类型
# trae_agent/cli.py --agent-type 选项也需要更新
```

### 16.2 添加新的 Tool

```python
# 1. 创建 Tool 子类
# trae_agent/tools/my_tool.py
from trae_agent.tools.base import Tool, ToolParameter, ToolCallArguments, ToolExecResult

class MyTool(Tool):
    def get_name(self) -> str:
        return "my_tool"
    
    def get_description(self) -> str:
        return "Tool description shown to LLM"
    
    def get_parameters(self) -> list[ToolParameter]:
        return [
            ToolParameter(name="param1", type="string", description="...", required=True),
        ]
    
    async def execute(self, arguments: ToolCallArguments) -> ToolExecResult:
        return ToolExecResult(output="执行结果")
    
    async def close(self):  # 可选
        # 清理资源
        pass

# 2. 注册到 tools_registry
# trae_agent/tools/__init__.py
from trae_agent.tools.my_tool import MyTool
tools_registry["my_tool"] = MyTool
```

### 16.3 添加新的 LLM Provider

```python
# 1. 创建 Client
# trae_agent/utils/llm_clients/myprovider_client.py
from trae_agent.utils.llm_clients.base_client import BaseLLMClient

class MyProviderClient(BaseLLMClient):
    def chat(self, messages, model_config, tools, reuse_history):
        # 调用 API 并返回 LLMResponse
        ...

# 2. 在 LLMProvider 枚举添加值
# trae_agent/utils/llm_clients/llm_client.py
class LLMProvider(Enum):
    ...
    MYPROVIDER = "myprovider"

# 3. 在 LLMClient.__init__ 中添加 case
# 4. YAML 配置中 provider 字段值对应 "myprovider"
```

### 16.4 自定义 System Prompt

```python
# 在 TraeAgent 子类中覆写
class CustomAgent(TraeAgent):
    def get_system_prompt(self) -> str:
        return """你的自定义 prompt..."""
```

---

## 17. Evaluation 模块

**目录**: `evaluation/`

用于 SWE-bench / SWE-bench-live / Multi-SWE-bench 的评估工作流。

| 文件 | 说明 |
|---|---|
| `run_evaluation.py` | 主评估入口 |
| `utils.py` | 评估工具函数 |
| `patch_selection/` | Selector Agent — 对同一场景的多个 patch 选择最优者 |
| `patch_selection/selector_agent.py` | 使用 CKGTool 分析代码结构 + patch 内容进行打分 |
| `setup.sh` | 评估环境一键安装脚本 |

---

## 附录 A: PyInstaller 构建说明

Docker 模式下，工具需要编译为独立二进制拷贝进容器：

```bash
uv run pyinstaller --name edit_tool trae_agent/tools/edit_tool_cli.py
uv run pyinstaller --name json_edit_tool --hidden-import=jsonpath_ng trae_agent/tools/json_edit_tool_cli.py
```

产物放在 `trae_agent/dist/`，运行 `docker cp` 到容器内的 `/agent_tools`。

---

## 附录 B: 公共 API 导出

```python
# trae_agent/__init__.py
from trae_agent.agent.base_agent import BaseAgent
from trae_agent.agent.trae_agent import TraeAgent
from trae_agent.tools.base import Tool, ToolExecutor
from trae_agent.utils.llm_clients.llm_client import LLMClient

__all__ = ["BaseAgent", "TraeAgent", "LLMClient", "Tool", "ToolExecutor"]
```

---

## 附录 C: 文件统计

| 模块 | 文件数 | 约行数 |
|---|---|---|
| `trae_agent/agent/` | 6 | ~1,400 |
| `trae_agent/tools/` | 14 | ~3,200 |
| `trae_agent/utils/llm_clients/` | 12 | ~2,600 |
| `trae_agent/utils/cli/` | 5 | ~900 |
| `trae_agent/utils/` (其他) | 6 | ~1,000 |
| `trae_agent/prompt/` | 1 | ~50 |
| `trae_agent/cli.py` | 1 | 731 |
| **总计** | **~48** | **~9,000+** |

---

*文档版本: 1.0 — 基于 bytedance/trae-agent 主分支 (commit e839e55)*
*最后更新: 2026-11-30*
