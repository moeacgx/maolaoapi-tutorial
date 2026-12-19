# 更多编程工具

按已安装的工具选择一节。下面的例子使用 OpenAI Chat Completions，请从 [令牌页](https://maolaoapi.com/console/token) 准备独立 Key，在对应分组中选一个支持对话和工具调用的模型。把示例中的 `YOUR_MODEL_ID` 换成它的完整 ID。

- **在界面里填写**　[Hermes Agent](#hermes) · [DeepSeek Harness](#deepseek-harness)
- **用终端或配置文件**　[Pi](#pi) · [Oh My Pi](#oh-my-pi) · [Grok Build](#grok-build) · [Kimi Code](#kimi-code) · [MiniMax Code](#minimax-code)
- **使用 Gemini 原生协议**　[Gemini CLI](/tools/gemini-cli) · [Antigravity CLI](/tools/gemini-cli#antigravity)

## Hermes Agent {#hermes}

1. 运行 `hermes model`，选择 **Custom endpoint**。如果界面要求命名，填写 `maolao`。
2. API Base URL 填 `https://api.maolaoapi.cc/v1`，在密钥提示处粘贴 Key。API 模式选 Chat Completions（`chat_completions`）。
3. 选择或手动输入模型 ID。上下文长度可先留空让程序检测。保存后运行 `hermes`，新开会话 [核对调用](#verify)。

切换过多个端点时，再次运行 `hermes model` 检查当前选择。遇到 `403` 可按 [Hermes / OpenClaw 排查](/tools/hermes-openclaw-403) 检查分组与代理。[Hermes 供应商文档](https://hermesagent.com/docs/integrations/providers)

## DeepSeek Harness {#deepseek-harness}

1. 打开 `dsh web` 的「设置 → 模型 → 添加模型提供商」，切到 **自定义模型 API**。
2. Provider ID 填 `maolao`，显示名称填 `MaoLao API`。基础 URL 填 `https://api.maolaoapi.cc/v1`，协议选 **OpenAI Chat Completions**，在密钥栏填入 Key。
3. 点「获取可用模型」，勾选目标模型，点「更新列表」。也可手动添加完整模型 ID。完成后点创建或保存，在会话里切换到该供应商下的模型。

同一个 Provider ID 绑定一种协议。某个模型只支持 Responses 时，另建 `maolao-responses` 并选择 OpenAI Responses，基础 URL 仍填到 `/v1`。[DeepSeek Harness 配置模型](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/providers.zh.md)

## 给终端工具准备密钥 {#key}

下列示例从环境变量 `MAOLAO_API_KEY` 取值。选择一组命令，在提示出现后输入自己的 Key，再从**同一终端**启动工具。输入过程隐藏密钥，关窗后临时变量失效。macOS 使用 zsh 时，可先运行 `bash`。

::: code-group

```powershell [Windows PowerShell]
$maoKey = Read-Host 'MaoLao API Key' -AsSecureString
$env:MAOLAO_API_KEY = [Net.NetworkCredential]::new('', $maoKey).Password
```

```bash [macOS / Linux · Bash]
read -r -s -p 'MaoLao API Key: ' MAOLAO_API_KEY
printf '\n'
export MAOLAO_API_KEY
```

:::

配置文件中的 `~` 指当前用户的主目录。已有同名配置块时，合并对应的供应商和模型条目，保留其他设置。每种工具引用环境变量的写法不同，请原样保留示例中的变量名。

## Pi {#pi}

[设置密钥](#key) 后，在 `~/.pi/agent/models.json` 的 `providers` 中加入 `maolao`。这里的 `apiKey` 使用环境变量插值。

```json
{
  "providers": {
    "maolao": {
      "baseUrl": "https://api.maolaoapi.cc/v1",
      "api": "openai-completions",
      "apiKey": "${MAOLAO_API_KEY}",
      "models": [{ "id": "YOUR_MODEL_ID" }]
    }
  }
}
```

运行 `pi`，输入 `/model` 重新加载模型列表，搜索 `maolao` 并选中目标模型。若没有显示，确认变量在启动 Pi 的终端里可用。[Pi 模型配置](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/models.md)

## Oh My Pi {#oh-my-pi}

[设置密钥](#key) 后，编辑 `~/.omp/agent/models.yml`。这里的 `apiKey` 直接写环境变量名。变量未设置时，部分版本会将变量名当作密钥发送，表现为 `401`。

```yaml
providers:
  maolao:
    baseUrl: https://api.maolaoapi.cc/v1
    api: openai-completions
    apiKey: MAOLAO_API_KEY
    authHeader: true
    models:
      - id: "YOUR_MODEL_ID"
        name: "MaoLao API"
```

运行 `omp models` 检查加载结果，再启动 `omp`，通过 `/model` 选中 `maolao` 下的模型。YAML 报错时先检查缩进和重复的 `providers` 键。[Oh My Pi 模型配置](https://github.com/can1357/oh-my-pi/blob/main/docs/models.md)

## Grok Build {#grok-build}

此处适用于支持自定义模型的 `grok` 命令行客户端。[设置密钥](#key) 后，把下面这一段合并到 `~/.grok/config.toml`。`maolao` 是本地选择器用的别名，`model` 才是网关收到的模型 ID。

```toml
[model.maolao]
name = "MaoLao API"
model = "YOUR_MODEL_ID"
base_url = "https://api.maolaoapi.cc/v1"
env_key = "MAOLAO_API_KEY"
api_backend = "chat_completions"
```

重开 `grok`，在 `/model` 中选择 MaoLao API。若目标模型要求 Responses，把 `api_backend` 改成 `"responses"`，保留上面的基础地址。[Grok Build 自定义模型](https://github.com/xai-org/grok-build/blob/main/crates/codegen/xai-grok-pager/docs/user-guide/11-custom-models.md)

## Kimi Code CLI {#kimi-code}

下面适用于使用 `~/.kimi-code/config.toml` 的 Kimi Code CLI。[旧版 Kimi CLI](https://moonshotai.github.io/kimi-cli/en/configuration/providers.html) 使用另一套字段和目录。先 [设置密钥](#key)，再将下列两个配置段合并到用户配置。`max_context_size` 为示例值，按目标模型实际支持的上下文上限填写。

```toml
[providers.maolao]
type = "openai"
base_url = "https://api.maolaoapi.cc/v1"
api_key_env = "MAOLAO_API_KEY"

[models.maolao-chat]
provider = "maolao"
model = "YOUR_MODEL_ID"
max_context_size = 32768
```

用 `kimi -m maolao-chat` 启动本次会话。提示找不到模型时，检查 `-m` 后的别名是否对应 `[models.maolao-chat]`。提示缺少凭证时，检查同一个供应商下是否还留有 `api_key`，它与 `api_key_env` 互斥。[Kimi Code 配置文件](https://moonshotai.github.io/kimi-code/zh/configuration/config-files.html)

## MiniMax Code {#minimax-code}

[设置密钥](#key) 后，按终端选择命令。`mcode provider add` 使用专用变量 `MCODE_PROVIDER_API_KEY`。`--use` 会将新加的第一个模型设为默认，若只想添加供应商可去掉它。

::: code-group

```powershell [Windows PowerShell]
$env:MCODE_PROVIDER_API_KEY = $env:MAOLAO_API_KEY
mcode provider add `
  --name 'MaoLao API' `
  --base-url 'https://api.maolaoapi.cc/v1' `
  --api-format openai-completions `
  --model 'YOUR_MODEL_ID' --use
```

```bash [macOS / Linux · Bash]
MCODE_PROVIDER_API_KEY="$MAOLAO_API_KEY" mcode provider add \
  --name "MaoLao API" \
  --base-url "https://api.maolaoapi.cc/v1" \
  --api-format openai-completions \
  --model "YOUR_MODEL_ID" --use
```

:::

运行 `mcode provider list` 确认供应商已保存，再打开 `mcode`，用 `/model` 核对选中的模型。[MiniMax Code 配置说明](https://agent.minimax.io/docs/cli/configuration)

## 验证一次实际调用 {#verify}

新建会话，发送「只回复 OK」。到 [使用日志](https://maolaoapi.com/console/log) 核对时间、令牌和模型。若文本成功，再在小项目里尝试只读任务，例如「列出当前目录的文件名」，检查工具调用是否可用。

如果列表能加载却不能聊天，核对模型支持的协议。配置 Chat Completions 时最终路径应是 `/v1/chat/completions`，切到 Responses 后应是 `/v1/responses`。排查时保留状态码和脱敏后的报错，见 [常见问题排查](/tools/troubleshooting)。
