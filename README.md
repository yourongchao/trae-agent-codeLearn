# Trae Agent

[![arXiv:2507.23370](https://img.shields.io/badge/TechReport-arXiv%3A2507.23370-b31a1b)](https://arxiv.org/abs/2507.23370)
[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Pre-commit](https://github.com/bytedance/trae-agent/actions/workflows/pre-commit.yml/badge.svg)](https://github.com/bytedance/trae-agent/actions/workflows/pre-commit.yml)
[![Unit Tests](https://github.com/bytedance/trae-agent/actions/workflows/unit-test.yml/badge.svg)](https://github.com/bytedance/trae-agent/actions/workflows/unit-test.yml)
[![Discord](https://img.shields.io/discord/1320998163615846420?label=Join%20Discord&color=7289DA)](https://discord.gg/VwaQ4ZBHvC)

**Trae Agent** 是一个基于 LLM（大语言模型）的 Agent（智能体），用于通用的软件工程任务。它提供强大的 CLI（命令行界面），能够理解自然语言指令，并借助多种工具和 LLM 提供商执行复杂的软件工程工作流。

技术细节请参阅[我们的技术报告](https://arxiv.org/abs/2507.23370)。

**项目状态：** 本项目仍在积极开发中。如果你愿意帮助我们改进 Trae Agent，请参阅 [docs/roadmap.md](docs/roadmap.md) 和 [CONTRIBUTING](CONTRIBUTING.md)。

**与其他 CLI Agent 的区别：** Trae Agent 采用透明、模块化的架构，研究人员和开发者可以轻松地修改、扩展和分析它，使其成为**研究 AI Agent 架构、进行消融实验（ablation study）以及开发新型 Agent 能力**的理想平台。这种**面向研究的设计**让学术界和开源社区能够为这一基础 Agent 框架做出贡献并在其上继续构建，从而推动快速演进的 AI Agent 领域的创新。

## ✨ 特性

- 🌊 **Lakeview**：为 Agent 的各个步骤提供简短精炼的摘要
- 🤖 **多 LLM 支持**：兼容 OpenAI、Anthropic、Doubao、Azure、OpenRouter、Ollama 和 Google Gemini API
- 🛠️ **丰富的工具生态**：文件编辑、bash 执行、顺序思考（sequential thinking）等
- 🎯 **交互模式**：会话式界面，支持迭代式开发
- 📊 **轨迹录制（Trajectory Recording）**：详细记录 Agent 的所有动作，便于调试与分析
- ⚙️ **灵活配置**：基于 YAML 的配置，并支持环境变量
- 🚀 **易于安装**：基于 pip 的简单安装

## 🚀 安装

### 环境要求
- UV (https://docs.astral.sh/uv/)
- 你所选提供商（OpenAI、Anthropic、Google Gemini、OpenRouter 等）的 API key

### 安装步骤

```bash
git clone https://github.com/bytedance/trae-agent.git
cd trae-agent
uv sync --all-extras
source .venv/bin/activate
```

## ⚙️ 配置

### YAML 配置（推荐）

1. 复制示例配置文件：
   ```bash
   cp trae_config.yaml.example trae_config.yaml
   ```

2. 编辑 `trae_config.yaml`，填入你的 API 凭证与偏好设置：

```yaml
agents:
  trae_agent:
    enable_lakeview: true
    model: trae_agent_model  # Trae Agent 使用的模型配置名称
    max_steps: 200  # Agent 最大步数
    tools:  # Trae Agent 使用的工具
      - bash
      - str_replace_based_edit_tool
      - sequentialthinking
      - task_done

model_providers:  # 模型提供商配置
  anthropic:
    api_key: your_anthropic_api_key
    provider: anthropic
  openai:
    api_key: your_openai_api_key
    provider: openai

models:
  trae_agent_model:
    model_provider: anthropic
    model: claude-sonnet-4-20250514
    max_tokens: 4096
    temperature: 0.5
```

**注意：** `trae_config.yaml` 文件已被 git 忽略，以保护你的 API key。

### 使用 Base URL
在某些情况下，我们需要为 API 使用自定义 URL。只需在 `provider` 后添加 `base_url` 字段，示例如下：

```
openai:
    api_key: your_openrouter_api_key
    provider: openai
    base_url: https://openrouter.ai/api/v1
```
**注意：** 字段格式只能使用空格，不允许使用制表符（\t）。

### 环境变量（备选方式）

你也可以使用环境变量配置 API key，并将其保存在 .env 文件中：

```bash
export OPENAI_API_KEY="your-openai-api-key"
export OPENAI_BASE_URL="your-openai-base-url"
export ANTHROPIC_API_KEY="your-anthropic-api-key"
export ANTHROPIC_BASE_URL="your-anthropic-base-url"
export GOOGLE_API_KEY="your-google-api-key"
export GOOGLE_BASE_URL="your-google-base-url"
export OPENROUTER_API_KEY="your-openrouter-api-key"
export OPENROUTER_BASE_URL="https://openrouter.ai/api/v1"
export DOUBAO_API_KEY="your-doubao-api-key"
export DOUBAO_BASE_URL="https://ark.cn-beijing.volces.com/api/v3/"
```

### MCP 服务（可选）

要启用 MCP（模型上下文协议，Model Context Protocol）服务，请在配置中添加 `mcp_servers` 段：

```yaml
mcp_servers:
  playwright:
    command: npx
    args:
      - "@playwright/mcp@0.0.27"
```

**配置优先级：** 命令行参数 > 配置文件 > 环境变量 > 默认值

**旧版 JSON 配置：** 如果使用旧的 JSON 格式，请参阅 [docs/legacy_config.md](docs/legacy_config.md)。我们建议迁移到 YAML。

## 📖 使用

### 基本命令

```bash
# 简单任务执行
trae-cli run "Create a hello world Python script"

# 查看配置
trae-cli show-config

# 交互模式
trae-cli interactive
```

### 各提供商示例

```bash
# OpenAI
trae-cli run "Fix the bug in main.py" --provider openai --model gpt-4o

# Anthropic
trae-cli run "Add unit tests" --provider anthropic --model claude-sonnet-4-20250514

# Google Gemini
trae-cli run "Optimize this algorithm" --provider google --model gemini-2.5-flash

# OpenRouter（可访问多个提供商）
trae-cli run "Review this code" --provider openrouter --model "anthropic/claude-3-5-sonnet"
trae-cli run "Generate documentation" --provider openrouter --model "openai/gpt-4o"

# Doubao
trae-cli run "Refactor the database module" --provider doubao --model doubao-seed-1.6

# Ollama（本地模型）
trae-cli run "Comment this code" --provider ollama --model qwen3
```

### 高级选项

```bash
# 自定义工作目录
trae-cli run "Add tests for utils module" --working-dir /path/to/project

# 保存执行轨迹
trae-cli run "Debug authentication" --trajectory-file debug_session.json

# 强制生成补丁（patch）
trae-cli run "Update API endpoints" --must-patch

# 使用自定义设置的交互模式
trae-cli interactive --provider openai --model gpt-4o --max-steps 30
```

## Docker 模式命令
### 准备工作
**重要**：你需要确保环境中已正确配置 Docker。

### 使用方法
```bash
# 指定 Docker 镜像，在新容器中运行任务
trae-cli run "Add tests for utils module" --docker-image python:3.11

# 指定 Docker 镜像在新容器中运行任务，并挂载目录
trae-cli run "write a script to print helloworld" --docker-image python:3.12 --working-dir test_workdir/

# 通过 ID 附加到已存在的 Docker 容器（`--working-dir` 与 `--docker-container-id` 不能同时使用）
trae-cli run "Update API endpoints" --docker-container-id 91998a56056c

# 指定 Dockerfile 的绝对路径以构建环境
trae-cli run "Debug authentication" --dockerfile-path test_workspace/Dockerfile

# 指定本地 Docker 镜像文件（tar 归档）的路径以加载
trae-cli run "Fix the bug in main.py" --docker-image-file test_workspace/trae_agent_custom.tar

# 任务完成后删除 Docker 容器（默认保留）
trae-cli run "Add tests for utils module" --docker-image python:3.11 --docker-keep false
```

### 交互模式命令

在交互模式下，你可以使用：
- 输入任意任务描述以执行
- `status` - 显示 Agent 信息
- `help` - 显示可用命令
- `clear` - 清屏
- `exit` 或 `quit` - 结束会话

## 🛠️ 高级特性

### 可用工具

Trae Agent 提供了一套用于软件工程任务的综合工具包，包括文件编辑、bash 执行、结构化思考以及任务完成。关于所有可用工具及其能力的详细信息，请参阅 [docs/tools.md](docs/tools.md)。

### 轨迹录制

Trae Agent 会自动记录详细的执行轨迹，用于调试和分析：

```bash
# 自动生成轨迹文件
trae-cli run "Debug the authentication module"
# 保存到：trajectories/trajectory_YYYYMMDD_HHMMSS.json

# 自定义轨迹文件
trae-cli run "Optimize database queries" --trajectory-file optimization_debug.json
```

轨迹文件包含 LLM 交互、Agent 步骤、工具使用情况以及执行元数据。更多细节请参阅 [docs/TRAJECTORY_RECORDING.md](docs/TRAJECTORY_RECORDING.md)。

## 🔧 开发

### 贡献

贡献指南请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 故障排查

**导入错误（Import Errors）：**
```bash
PYTHONPATH=. trae-cli run "your task"
```

**API Key 问题：**
```bash
# 验证 API key
echo $OPENAI_API_KEY
trae-cli show-config
```

**找不到命令（Command Not Found）：**
```bash
uv run trae-cli run "your task"
```

**权限错误（Permission Errors）：**
```bash
chmod +x /path/to/your/project
```

## 📄 许可证

本项目采用 MIT 许可证 - 详情请参阅 [LICENSE](LICENSE) 文件。

## ✍️ 引用

```bibtex
@article{traeresearchteam2025traeagent,
      title={Trae Agent: An LLM-based Agent for Software Engineering with Test-time Scaling},
      author={Trae Research Team and Pengfei Gao and Zhao Tian and Xiangxin Meng and Xinchen Wang and Ruida Hu and Yuanan Xiao and Yizhou Liu and Zhao Zhang and Junjie Chen and Cuiyun Gao and Yun Lin and Yingfei Xiong and Chao Peng and Xia Liu},
      year={2025},
      eprint={2507.23370},
      archivePrefix={arXiv},
      primaryClass={cs.SE},
      url={https://arxiv.org/abs/2507.23370},
}
```

## 🙏 致谢

感谢 Anthropic 构建的 [anthropic-quickstart](https://github.com/anthropics/anthropic-quickstarts) 项目，它为工具生态提供了宝贵的参考。
