# 旧版 JSON 配置指南

> **⚠️ 已弃用（DEPRECATED）：** 此 JSON 配置格式已被弃用，仅为旧版兼容性而保留。对于新安装，请改用 [YAML 配置格式](../README.md#configuration)。

## JSON 配置设置

**配置步骤：**

1. **复制示例配置文件：**

   ```bash
   cp trae_config.json.example trae_config.json
   ```

2. **编辑 `trae_config.json`，将占位符值替换为你的实际凭证：**
   - 将 `"your_openai_api_key"` 替换为你的实际 OpenAI API key
   - 将 `"your_anthropic_api_key"` 替换为你的实际 Anthropic API key
   - 将 `"your_google_api_key"` 替换为你的实际 Google API key
   - 将 `"your_azure_base_url"` 替换为你的实际 Azure base URL
   - 根据需要替换其它占位 URL 和 API key

**注意：** `trae_config.json` 文件已被 git 忽略，以防意外提交你的 API key。

## JSON 配置结构

Trae Agent 使用 JSON 配置文件进行设置。详细的配置结构请参阅根目录下的 `trae_config.json.example` 文件。

**配置优先级：**

1. 命令行参数（最高）
2. 配置文件中的值
3. 环境变量
4. 默认值（最低）

## JSON 配置示例

JSON 配置文件包含针对各种 LLM 服务的提供商专属设置：

```json
{
  "default_provider": "anthropic",
  "max_steps": 20,
  "enable_lakeview": true,
  "model_providers": {
    "openai": {
      "api_key": "your_openai_api_key",
      "base_url": "https://api.openai.com/v1",
      "model": "gpt-4o",
      "max_tokens": 128000,
      "temperature": 0.5,
      "top_p": 1,
      "max_retries": 10
    },
    "anthropic": {
      "api_key": "your_anthropic_api_key",
      "base_url": "https://api.anthropic.com",
      "model": "claude-sonnet-4-20250514",
      "max_tokens": 4096,
      "temperature": 0.5,
      "top_p": 1,
      "top_k": 0,
      "max_retries": 10
    }
  }
}
```

## 迁移到 YAML

要从 JSON 迁移到 YAML 配置：

1. **创建一个新的 YAML 配置文件：**
   ```bash
   cp trae_config.yaml.example trae_config.yaml
   ```

2. **按照新的结构，将你的设置从 `trae_config.json` 迁移到 `trae_config.yaml`**

3. **删除旧的 JSON 文件**（可选但推荐）：
   ```bash
   rm trae_config.json
   ```

有关详细的 YAML 配置说明，请参阅主 [README.md](../README.md#configuration)。
