# Selector Agent（选择器 Agent）

本文档说明如何使用 selector agent 进一步增强 [Trae Agent](https://github.com/bytedance/trae-agent)。
Selector agent 是首个面向仓库级 issue 解决的、基于 Agent 的集成推理（ensemble reasoning）方法。
它将我们的目标表述为一个最优解搜索问题，并通过用于生成、剪枝和选择的模块化 Agent，解决两个关键挑战，即大规模集成空间和仓库级理解。

## 📖 演示

### 回归测试（Regression Testing）
关于回归测试，请参阅 [Agentless](https://github.com/OpenAutoCoder/Agentless/blob/main/README_swebench.md)。

每个结果条目都包含一个 `regression` 字段，用于表示测试结果：
   - 空数组 [] 表示该补丁成功通过了所有回归测试；
   - 任何非空值表示该补丁导致测试失败（具体失败的是哪些测试会一并给出）。

### 准备工作

**重要：** 你需要从 [Google Drive](https://drive.google.com/file/d/1dF7kbcmdLRJu7TEh8G7Oe8_6NY3aieKa/view?usp=sharing) 下载一个 Python 3.12 包，并将其解压到 `evaluation/patch_selection/trae_selector/tools/py312`。它用于在 Docker 容器中执行 Agent 工具。

### 输入格式

补丁候选（patch candidates）保存在一个 JSON line 文件中。对于每个实例，结构如下：

```json
{
    "instance_id": "django__django-14017",
    "issue": "Issue description....",
    "patches": [
        "patch diff 1",
        "patch diff 2",
        ...,
        "patch diff N",
    ],
    "success_id": [
        1,
        0,
        ...,
        1
    ],
    "regressions": [
      [regression_test_names for patch diff 1..],
      [regression_test_names for patch diff 2..],
      ...,
      [regression_test_names for patch diff N..],
    ]
}
```

注意：success_id 为 1（对应补丁是正确的）或 0（对应补丁是错误的）。一旦 Selector Agent 选定某个补丁，我们就可以快速报告该选定补丁是否正确。

regressions 字段是可选的。如果你已使用 Agentless 完成回归测试选择，可以在此处填入所选的回归测试。

### 补丁选择（Patch Selection）

```bash
python3 evaluation/patch_selection/selector.py \
    --instances_path "path/to/swebench-verified.json" \
    --candidate_path "path/to/patch_candidates.jsonl" \
    --result_path "path/to/save/results" \
    --num_candidate NUMBER_OF_PATCH_CANDIDATES_PER_INSTANCE \
    --max_workers 10 \
    --group_size GROUP_SIZE \
    --max_retry 20 \
    --max_turn 200 \
    --config_file trae_config.yaml \
    --model_name MODEL_NAME_IN_CONFIG_FILE \
    --majority_voting
```

注意：如果你有很多补丁候选，例如 50 个，可以将 group_size 设为 10。补丁选择由 5（50/10）个分组完成。每个分组会选出一个补丁，然后你可以再从这 5 个中做出选择。

`--majority_voting`（多数投票）是可选的。若启用，对每个候选分组会进行多次补丁选择，被选中频率最高的补丁即为最终答案。此模式会消耗更多 token。

### 示例

使用 [example.jsonl](example/example.jsonl) 运行后，在 result_path 中我们会得到以下文件：

```text
├── log
│   └── group_0
│       └── astropy__astropy-14369_voting_0_trail_1.json
├── output
│   └── group_0
│       └── astropy__astropy-14369.log
├── patch
│   └── group_0
│       └── astropy__astropy-14369_1.patch
└── statistics
    └── group_0
        └── astropy__astropy-14369.json
```

* log 目录中的文件存储 LLM 交互历史。
* output 目录中的文件存储原始标准输出和标准错误。
* patch 目录存储选中的补丁。
* statistics 目录存储选中的补丁是否正确。

你可以使用 `analysis.py` 脚本对选择结果进行可视化（即使选择过程仍在运行，也可以查看中间结果）

```bash
python3 analysis.py --output_path "path/to/save/results"
```
