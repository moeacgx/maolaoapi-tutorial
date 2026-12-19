# Gemini CLI

Gemini CLI 的原生请求使用 Gemini API。先确认令牌分组支持原生 `generateContent` 和 `streamGenerateContent`，并从控制台确认可访问 `/v1beta` 的入口。只有 OpenAI 兼容地址时，可用 [OpenCode](/tools/opencode) 选择分组支持的 Gemini 模型。

## 选择配置方式

- **用 CC Switch**：在 [令牌页导入](/tools/cc-switch#import) 时选 Gemini，选择主模型。导入后检查根地址，启用供应商并重开终端。
- **手动连接**：按 [官方安装说明](https://geminicli.com/docs/get-started/installation/) 安装，运行 `gemini --version`。然后在启动 Gemini CLI 的终端里设置下面的变量。

## 根地址怎么填 {#base-url}

`GOOGLE_GEMINI_BASE_URL` 填已确认的原生 API 根地址。以 `https://maolaoapi.com` 为例，**仅在该入口对你的分组开放 Gemini 原生接口时使用**。客户端会接上版本和模型路径。

| 位置 | 例子 |
| --- | --- |
| 根地址输入框 | `https://maolaoapi.com` |
| 实际生成请求 | `/v1beta/models/YOUR_MODEL_ID:generateContent` |
| 实际流式请求 | `/v1beta/models/YOUR_MODEL_ID:streamGenerateContent` |

只开放 `/v1` 的线路无法承接上面的原生请求。某个模型可以通过 OpenAI 兼容接口聊天，也要单独确认其原生协议权限。

## 在当前终端配置 {#connect}

准备好 [MaoLao API Key](https://maolaoapi.com/console/token) 和完整模型 ID。在新终端中运行对应的一组命令，按提示输入。根地址末尾省略 `/v1`、`/v1beta` 和 `/models`。模型 ID 只填名称，省略 `models/` 前缀。

::: code-group

```powershell [Windows PowerShell]
$env:GOOGLE_GEMINI_BASE_URL = Read-Host 'Gemini 原生根地址（含 https://）'
$maoKey = Read-Host 'MaoLao API Key' -AsSecureString
$env:GEMINI_API_KEY = [Net.NetworkCredential]::new('', $maoKey).Password
$env:GEMINI_MODEL = Read-Host '完整 Gemini 模型 ID'
gemini -m $env:GEMINI_MODEL
```

```bash [macOS / Linux · Bash]
read -r -p 'Gemini 原生根地址（含 https://）: ' GOOGLE_GEMINI_BASE_URL
read -r -s -p 'MaoLao API Key: ' GEMINI_API_KEY
printf '\n'
read -r -p '完整 Gemini 模型 ID: ' GEMINI_MODEL
export GOOGLE_GEMINI_BASE_URL GEMINI_API_KEY GEMINI_MODEL
gemini -m "$GEMINI_MODEL"
```

:::

macOS 的 zsh 用户可以先输入 `bash`。如果出现认证选择，使用对应版本提供的网关或 Gemini API Key 方式。已有 Google 登录或 Vertex AI 配置时，先通过 `/auth` 核对认证方式。

## 验证与排查

新开会话发送「只回复 OK」，到 [使用日志](https://maolaoapi.com/console/log) 核对令牌、时间和模型。

- **地址里有 `/v1/v1beta` 或 `/v1beta/v1beta`**：把变量改成根地址，检查是否另设了 API 版本。
- **返回网页或 `404`**：确认域名开放 `/v1beta/models/`。不要仅根据 `/v1/models` 能列出模型就判断原生接口可用。
- **`401` 或 `403`**：核对当前进程使用的 Key 和认证方式，再检查分组及完整模型 ID。
- **普通问答正常，流式或工具调用失败**：分别核实模型对 `streamGenerateContent` 和函数调用的支持。

## Antigravity CLI {#antigravity}

支持自定义 Gemini 端点的 `agy` 版本也使用 `GOOGLE_GEMINI_BASE_URL` 和 `GEMINI_API_KEY`。仅适用于 CLI 的 Gemini 原生模式。

1. 在用户级 `~/.gemini/antigravity-cli/settings.json` 中合并字段 `"modelProvider": "gemini"`，保留原有的其他设置。
2. 使用上方命令设置根地址和 Key，跳过启动 `gemini` 的那一行，改为运行 `agy`。选择当前分组支持的 Gemini 模型。
3. 确认客户端显示 Gemini API Key 认证，发一条短消息并在 MaoLao API 核对请求。恢复原登录方式时，将 `modelProvider` 还原到原来的值，重启 CLI。

[Gemini CLI 配置参考](https://geminicli.com/docs/reference/configuration/) · [Antigravity CLI 身份验证](https://antigravity.google/docs/install)
