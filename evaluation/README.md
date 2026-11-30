# Trae Agent 评测（Evaluation）

本文档说明如何使用 [SWE-bench](https://www.swebench.com/)、[SWE-bench-Live](https://swe-bench-live.github.io/) 和 [Multi-SWE-bench](https://multi-swe-bench.github.io/) 对 [Trae Agent](https://github.com/bytedance/trae-agent) 进行评测。

## 概述

**SWE-bench** 是一个评测语言模型在真实软件工程任务上表现的基准（benchmark）。它包含来自流行 Python 仓库、已由人类开发者解决的 GitHub issue。该基准评测 Agent 能否生成正确的补丁（patch）来修复该问题。

**SWE-bench-Live** 是一个用于 issue 解决的实时基准，旨在评估 AI 系统完成真实软件工程任务的能力。得益于我们自动化的数据集构建流水线，我们计划每月更新 SWE-bench-Live，为社区提供最新的任务实例，并支持严谨且无污染（contamination-free）的评测。

**Multi-SWE-bench** 是一个多语言 issue 解决基准。它覆盖 7 种语言（即 Java、TypeScript、JavaScript、Go、Rust、C 和 C++），包含 1,632 个高质量实例，这些实例由 68 位专家标注者从 2,456 个候选中筛选而来，以确保可靠性。

评测过程包括：
1. **环境搭建（Setup）**：使用 Docker 容器准备评测环境
2. **执行（Execution）**：在各个实例上运行 Trae Agent 以生成补丁
3. **评测（Evaluation）**：使用 harness 将生成的补丁与标准答案（ground truth）进行测试比对

## 前置条件

在运行评测之前，请确保具备：

- **Docker**：容器化评测环境所需
- **Python 3.12+**：运行评测脚本所需
- **Git**：克隆仓库所需
- **充足的磁盘空间**：每个实例的 Docker 镜像可能达到数 GB
- **API Key**：Trae Agent 所需的 OpenAI/Anthropic API key

## 安装说明

确保安装评测所需的额外依赖，并在 `evaluation` 目录中运行脚本。

```bash
uv sync --extra evaluation
cd evaluation
```

### 1. 克隆并搭建基准 Harness

`setup.sh` 脚本会自动完成基准 harness 的搭建：

```bash
chmod +x setup.sh
./setup.sh [swe_bench|swe_bench_live|multi_swe_bench]
```

- `swe_bench`：为 SWE-Bench 搭建
- `swe_bench_live`：为 SWE-Bench-Live 搭建
- `multi_swe_bench`：为 Multi-SWE-Bench 搭建

该脚本会：
- 克隆基准仓库
- 检出特定 commit 以保证可复现性（即撰写本文档时最新的 commit hash）
- 创建 Python 虚拟环境
- 安装基准 harness

### 2. 配置 Trae Agent

确保你的 `trae_config.yaml` 文件已正确配置有效的 API key：

```
agents:
  trae_agent:
    enable_lakeview: false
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
    top_p: 0.9
    top_k: 40
    max_retries: 1
    parallel_tool_calls: 1
```

### 3. 可选：Docker 环境配置

如果需要自定义环境变量，请创建 `docker_env_config.json` 文件：

```json
{
  "preparation_env": {
    "HTTP_PROXY": "http://proxy.example.com:8080",
    "HTTPS_PROXY": "https://proxy.example.com:8080"
  },
  "experiment_env": {
    "CUSTOM_VAR": "value"
  }
}
```


## 用法

### 基本用法
评测脚本 `run_evaluation.py` 提供多种运行模式：

```bash
# 对 SWE-bench_Verified 的所有实例运行评测
python run_evaluation.py --dataset SWE-bench_Verified --working-dir ./trae-workspace

# 对特定实例运行评测
python run_evaluation.py --instance_ids django__django-12345 scikit-learn__scikit-learn-67890

# 使用自定义配置运行
python run_evaluation.py --config-file trae_config.yaml --run-id experiment-1
```

### 可用的基准与数据集

**SWE-bench**
- **SWE-bench_Verified**
- **SWE-bench_Lite**
- **SWE-bench**

**SWE-bench-Live**：
- **SWE-bench-Live/lite**
- **SWE-bench-Live/verified**
- **SWE-bench-Live/full**

**Multi-SWE-bench**：
- **Multi-SWE-bench-flash**（请从 https://huggingface.co/datasets/ByteDance-Seed/Multi-SWE-bench-flash/tree/main 下载 `multi_swe_bench_flash.jsonl`，并将其放入 `evaluation` 目录。）
- **Multi-SWE-bench_mini**（请从 https://huggingface.co/datasets/ByteDance-Seed/Multi-SWE-bench_mini/tree/main 下载 `multi_swe_bench_mini.jsonl`，并将其放入 `evaluation` 目录。）

### 评测模式

脚本支持三种模式：

1. **`expr`**（仅生成表达式 / Expression only）：仅生成补丁，不进行评测
2. **`eval`**（仅评测 / Evaluation only）：对已有补丁进行评测
3. **`e2e`**（端到端 / End-to-end）：既生成又评测补丁（默认）

```bash
# 仅生成补丁
python run_evaluation.py --mode expr --dataset SWE-bench_Verified

# 仅评测已有补丁
python run_evaluation.py --mode eval --benchmark-harness-path ./SWE-bench

# 端到端评测（默认）
python swebench.py --mode e2e --benchmark-harness-path ./SWE-bench
```

### 完整命令参考

```bash
python run_evaluation.py \
  --benchmark SWE-bench \
  --dataset SWE-bench_Verified \
  --config-file ./trae_config.yaml \
  --run-id experiment-1 \
  --benchmark-harness-path ./SWE-bench \
  --docker-env-config ./docker_env_config.json \
  --mode e2e \
  --max_workers 4 \
  --instance_ids astropy__astropy-13453
```

**参数：**
- `--benchmark`：要使用的基准
- `--dataset`：要使用的数据集
- `--config-file`：Trae Agent 配置文件
- `--run-id`：基准评测的运行 ID
- `--benchmark-harness-path`：SWE-bench harness 的路径（评测时必须提供）
- `--docker-env-config`：Docker 环境配置文件
- `--mode`：评测模式（`e2e`、`expr`、`eval`）
- `--max_workers`：并行执行时使用的最大工作进程数
- `--instance_ids`：要使用的实例

## 工作原理

### 1. 镜像准备

脚本首先检查所需的 Docker 镜像：
- 每个实例都有特定的 Docker 镜像
- 若本地不存在该镜像，则自动拉取
- 使用基础 Ubuntu 镜像来准备 Trae Agent

### 2. Trae Agent 准备

脚本在 Docker 容器中构建 Trae Agent：
- 创建构建产物（`trae-agent.tar`、`uv.tar`、`uv_shared.tar`）
- 这些产物会在所有实例间复用，以提高效率

### 3. 实例执行

对于每个实例：
1. **容器搭建（Container Setup）**：使用该实例的环境准备 Docker 容器
2. **问题描述（Problem Statement）**：将 GitHub issue 描述写入文件
3. **Trae Agent 执行**：运行 Trae Agent 以生成补丁
4. **补丁收集（Patch Collection）**：保存生成的补丁以供评测

### 4. 评测

使用基准 harness：
1. **补丁收集**：将所有生成的补丁收集到 `predictions.json`
2. **测试执行**：在 Docker 容器中针对测试套件运行这些补丁
3. **结果生成**：产出带有通过/失败状态的评测结果

## 理解结果

### 输出文件

评测会在工作目录中创建若干文件：

```
results/{benchmark}_{dataset}_{run_id}/
├── predictions.json              # 用于评测的生成补丁
├── results.json                  # 最终评测结果
├── {instance_id}/                # 每个实例的文件夹
│   ├── problem_statement.txt     # GitHub issue 描述
│   ├── {instance_id}.patch       # 生成的补丁
│   ├── {instance_id}.json        # 轨迹文件
│   └── ...
trae-workspace/
├── trae_config.yaml              # Trae Agent 配置文件
├── trae-agent.tar                # Trae Agent 构建产物
├── uv.tar                        # UV 二进制文件
└── uv_shared.tar                 # UV 共享文件
```
