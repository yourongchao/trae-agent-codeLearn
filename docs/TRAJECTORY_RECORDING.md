# 轨迹录制（Trajectory Recording）功能

本文档介绍添加到 Trae Agent 项目中的轨迹录制功能。该系统会捕获关于 LLM 交互和 Agent 执行步骤的详细信息，用于分析、调试和审计。

## 概述

轨迹录制系统会捕获：

- **原始 LLM 交互**：面向 Anthropic、OpenAI、Google Gemini、Azure 及其他提供商的消息输入、响应、token 用量和工具调用。
- **Agent 执行步骤**：状态转换、工具调用、工具结果、反思（reflection）和错误
- **元数据**：任务描述、时间戳、模型配置和执行指标

## 关键组件

### 1. TrajectoryRecorder（`trae_agent/utils/trajectory_recorder.py`）

负责将轨迹数据记录到 JSON 文件的核心类。

**关键方法：**

- `start_recording()`：使用任务元数据初始化录制
- `record_llm_interaction()`：捕获 LLM 请求/响应对
- `record_agent_step()`：捕获 Agent 执行步骤
- `finalize_recording()`：完成录制并保存最终结果

### 2. 客户端集成

当挂载了轨迹录制器后，所有受支持的 LLM 客户端都会自动记录交互。

**Anthropic 客户端**（`trae_agent/utils/anthropic_client.py`）：

```python
# 如果存在录制器，则记录轨迹
if self.trajectory_recorder:
    self.trajectory_recorder.record_llm_interaction(
        messages=messages,
        response=llm_response,
        provider="anthropic",
        model=model_parameters.model,
        tools=tools
    )
```

**OpenAI 客户端**（`trae_agent/utils/openai_client.py`）：

```python
# 如果存在录制器，则记录轨迹
if self.trajectory_recorder:
    self.trajectory_recorder.record_llm_interaction(
        messages=messages,
        response=llm_response,
        provider="openai",
        model=model_parameters.model,
        tools=tools
    )
```

**Google Gemini 客户端**（`trae_agent/utils/google_client.py`）：

```python
# 如果存在录制器，则记录轨迹
if self.trajectory_recorder:
    self.trajectory_recorder.record_llm_interaction(
        messages=messages,
        response=llm_response,
        provider="google",
        model=model_parameters.model,
        tools=tools,
    )
```

**Azure 客户端**（`trae_agent/utils/azure_client.py`）：

```python
# 如果存在录制器，则记录轨迹
if self.trajectory_recorder:
    self.trajectory_recorder.record_llm_interaction(
        messages=messages,
        response=llm_response,
        provider="azure",
        model=model_parameters.model,
        tools=tools,
    )
```

**Doubao 客户端**（`trae_agent/utils/doubao_client.py`）：

```python
# 如果存在录制器，则记录轨迹
if self.trajectory_recorder:
    self.trajectory_recorder.record_llm_interaction(
        messages=messages,
        response=llm_response,
        provider="doubao",
        model=model_parameters.model,
        tools=tools,
    )
```

**Ollama 客户端**（`trae_agent/utils/ollama_client.py`）：

```python
# 如果存在录制器，则记录轨迹
if self.trajectory_recorder:
    self.trajectory_recorder.record_llm_interaction(
        messages=messages,
        response=llm_response,
        provider="openai", # 为保持一致，Ollama 客户端使用 OpenAI 的 provider 名称
        model=model_parameters.model,
        tools=tools,
    )
```

**OpenRouter 客户端**（`trae_agent/utils/openrouter_client.py`）：

```python
# 如果存在录制器，则记录轨迹
if self.trajectory_recorder:
    self.trajectory_recorder.record_llm_interaction(
        messages=messages,
        response=llm_response,
        provider="openrouter",
        model=model_parameters.model,
        tools=tools,
    )
```

### 3. Agent 集成

基础 Agent 类会自动记录执行步骤：

```python
# 记录 Agent 步骤
if self.trajectory_recorder:
    self.trajectory_recorder.record_agent_step(
        step_number=step.step_number,
        state=step.state.value,
        llm_messages=messages,
        llm_response=step.llm_response,
        tool_calls=step.tool_calls,
        tool_results=step.tool_results,
        reflection=step.reflection,
        error=step.error
    )
```

## 用法

### CLI 用法

#### 基础录制（自动生成文件名）

```bash
trae run "Create a hello world Python script"
# 轨迹保存到：trajectories/trajectory_20250612_220546.json
```

#### 自定义文件名

```bash
trae run "Fix the bug in main.py" --trajectory-file my_debug_session.json
# 轨迹保存到：my_debug_session.json
```

#### 交互模式

```bash
trae interactive --trajectory-file session.json
```

### 编程方式用法

```python
from trae_agent.agent.trae_agent import TraeAgent
from trae_agent.utils.llm_client import LLMProvider
from trae_agent.utils.config import ModelParameters

# 创建 Agent
agent = TraeAgent(LLMProvider.ANTHROPIC, model_parameters, max_steps=10)

# 设置轨迹录制
trajectory_path = agent.setup_trajectory_recording("my_trajectory.json")

# 配置并运行任务
agent.new_task("My task", task_args)
execution = await agent.execute_task()

# 轨迹会自动保存
print(f"Trajectory saved to: {trajectory_path}")
```

## 轨迹文件格式

轨迹文件是一个 JSON 文档，结构如下：

```json
{
  "task": "Description of the task",
  "start_time": "2025-06-12T22:05:46.433797",
  "end_time": "2025-06-12T22:06:15.123456",
  "provider": "anthropic",
  "model": "claude-sonnet-4-20250514",
  "max_steps": 20,
  "llm_interactions": [
    {
      "timestamp": "2025-06-12T22:05:47.000000",
      "provider": "anthropic",
      "model": "claude-sonnet-4-20250514",
      "input_messages": [
        {
          "role": "system",
          "content": "You are a software engineering assistant..."
        },
        {
          "role": "user",
          "content": "Create a hello world Python script"
        }
      ],
      "response": {
        "content": "I'll help you create a hello world Python script...",
        "model": "claude-sonnet-4-20250514",
        "finish_reason": "end_turn",
        "usage": {
          "input_tokens": 150,
          "output_tokens": 75,
          "cache_creation_input_tokens": 0,
          "cache_read_input_tokens": 0,
          "reasoning_tokens": null
        },
        "tool_calls": [
          {
            "call_id": "call_123",
            "name": "str_replace_based_edit_tool",
            "arguments": {
              "command": "create",
              "path": "hello.py",
              "file_text": "print('Hello, World!')"
            }
          }
        ]
      },
      "tools_available": ["str_replace_based_edit_tool", "bash", "task_done"]
    }
  ],
  "agent_steps": [
    {
      "step_number": 1,
      "timestamp": "2025-06-12T22:05:47.500000",
      "state": "thinking",
      "llm_messages": [...],
      "llm_response": {...},
      "tool_calls": [
        {
          "call_id": "call_123",
          "name": "str_replace_based_edit_tool",
          "arguments": {...}
        }
      ],
      "tool_results": [
        {
          "call_id": "call_123",
          "success": true,
          "result": "File created successfully",
          "error": null
        }
      ],
      "reflection": null,
      "error": null
    }
  ],
  "success": true,
  "final_result": "Hello world Python script created successfully!",
  "execution_time": 28.689999
}
```

### 字段说明

**根层级（Root Level）：**

- `task`：原始任务描述
- `start_time`/`end_time`：ISO 格式的时间戳
- `provider`：所使用的 LLM 提供商（例如 "anthropic"、"openai"、"google"、"azure"、"doubao"、"ollama"、"openrouter"）
- `model`：模型名称
- `max_steps`：允许的最大执行步数
- `success`：任务是否成功完成
- `final_result`：最终输出或结果消息
- `execution_time`：总执行时间（秒）

**LLM 交互（LLM Interactions）：**

- `timestamp`：交互发生的时间
- `provider`：本次交互使用的 LLM 提供商
- `model`：本次交互使用的模型
- `input_messages`：发送给 LLM 的消息
- `response`：完整的 LLM 响应，包括内容、用量和工具调用
- `tools_available`：本次交互期间可用的工具列表

**Agent 步骤（Agent Steps）：**

- `step_number`：顺序步骤编号
- `state`：Agent 状态（"thinking"、"calling_tool"、"reflecting"、"completed"、"error"）
- `llm_messages`：本步骤使用的消息
- `llm_response`：本步骤的 LLM 响应
- `tool_calls`：本步骤调用的工具
- `tool_results`：工具执行的结果
- `reflection`：Agent 对该步骤的反思
- `error`：步骤失败时的错误信息

## 优势

1. **调试**：精确追踪 Agent 执行期间发生的情况
2. **分析**：理解 LLM 的推理过程和工具使用模式
3. **审计**：保留做了哪些更改以及为什么更改的记录
4. **研究**：分析 Agent 行为以进行改进
5. **合规**：保留自动化操作的详细日志

## 文件管理

- 默认情况下，轨迹文件保存在当前工作目录中
- 如果未提供自定义路径，文件将使用基于时间戳的命名
- 文件会自动创建/覆盖
- 系统会在需要时处理目录创建
- 文件在执行期间持续保存（而不仅仅在结束时保存）

## 安全注意事项

- 轨迹文件可能包含敏感信息（API key 不会被记录）
- 如果轨迹文件包含专有代码或数据，请安全地存储它们
- 轨迹文件会自动保存到 `trajectories/` 目录，该目录已被排除在版本控制之外

## 示例用例

1. **调试失败的任务**：回顾 Agent 执行中出了什么问题
2. **性能分析**：分析 token 用量和执行模式
3. **合规审计**：跟踪 Agent 所做的所有更改
4. **模型对比**：比较不同 LLM 提供商/模型的行为
5. **工具使用分析**：了解使用了哪些工具以及使用频率
