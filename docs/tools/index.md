# 工具接入

先在 [令牌页](https://maolaoapi.com/console/token) 为要用的软件 [创建 API Key](/api-key)，选一个分组支持的模型，复制完整模型 ID。已经装好软件时，直接点下方的名字查看配置步骤。还没选工具可以看 [怎么选工具](/tools/choose-tool)。

## 电脑端与编程工具 {#desktop}

| 使用场景 | 配置教程 |
| --- | --- |
| 从控制台导入 | [CC Switch 导入 Claude、Codex 或 Gemini](/tools/cc-switch#import) · [手动添加 Codex](/tools/cc-switch#manual) |
| 多个工具共用供应商 | [magpie](/tools/magpie) |
| 终端编程 | [Claude Code](/tools/claude-code) · [Codex CLI](/tools/codex-cli) · [Gemini CLI](/tools/gemini-cli) · [OpenCode CLI](/tools/opencode#cli) |
| 桌面智能体 | [Claude Desktop / Cowork](/tools/claude-cowork) · [OpenCode Desktop](/tools/opencode) · [WorkBuddy](/tools/workbuddy) |
| 个人助手与网关 | [OpenClaw](/tools/openclaw) · [Hermes Agent](/tools/agents#hermes) |
| 其他编程工具 | [Grok Build](/tools/agents#grok-build) · [DeepSeek Harness](/tools/agents#deepseek-harness) · [Pi](/tools/agents#pi) · [Oh My Pi](/tools/agents#oh-my-pi) |
| 其他命令行客户端 | [Kimi Code](/tools/agents#kimi-code) · [MiniMax Code](/tools/agents#minimax-code) · [Antigravity CLI](/tools/gemini-cli#antigravity) |
| VS Code | [扩展配置入口](/tools/vscode) · [Codex](/tools/vscode#codex) · [Claude Code](/tools/vscode#claude-code) · [Cline](/tools/cline) · [GitHub Copilot 与自定义模型](/tools/github-copilot#custom-endpoint) |
| 其他编辑器 | [Cursor](/tools/cursor) · [Zed Editor](/tools/zed-editor) · [CodeBuddy](/tools/codebuddy) · [Trae](/tools/trae) |

## 手机端聊天 {#mobile}

在手机浏览器中创建 Key，在 App 添加服务商和模型，再打开新对话。先看 [手机端地址速查](/tools/mobile)，或直接选择应用。

- [Chatbox](/tools/mobile#chatbox) · [Kelivo](/tools/mobile#kelivo) · [RikkaHub](/tools/mobile#rikkahub) · [Cherry Studio Mobile](/tools/mobile#cherry-mobile)
- [OpenCat](/tools/opencat) · [BotGem](/tools/botgem)

## 桌面聊天、网页与开发框架 {#clients}

- **桌面聊天**　[Cherry Studio](/tools/cherry-studio) · [Chatbox](/tools/chatbox)
- **网页与自部署**　[Open WebUI](/tools/open-webui) · [LobeHub / LobeChat](/tools/lobehub) · [NextChat](/tools/nextchat)
- **代码与框架**　[OpenAI Compatible](/tools/openai-compatible) · [LangChain / SDK](/tools/langchain-sdk) · [LlamaIndex](/tools/llamaindex)

## Base URL 怎么填 {#base-url}

看输入框下面的请求预览。最终路径中版本号只应出现一次。主线路使用 `api.maolaoapi.cc`，切换备用线路时将主机名替换为 `api.maolaoapi.com`，保留相应路径。

| 输入框或工具 | 填写值 | 客户端最终请求 |
| --- | --- | --- |
| OpenAI 兼容 Base URL、Cline、OpenCode | `https://api.maolaoapi.cc/v1` | `/v1/chat/completions` |
| Codex 的 `base_url` | `https://api.maolaoapi.cc/v1` | `/v1/responses` |
| Claude Code 的 `ANTHROPIC_BASE_URL`、Claude Desktop 的 `Gateway Base URL` | `https://api.maolaoapi.cc` | `/v1/messages` |
| 自动补 `/v1` 的 API 主机，如桌面版 Chatbox、Cherry Studio、BotGem | `https://api.maolaoapi.cc` | `/v1/chat/completions` |
| Gemini CLI 的 `GOOGLE_GEMINI_BASE_URL` | [支持 Gemini 原生协议的根地址](/tools/gemini-cli#base-url) | `/v1beta/models/…` |

::: tip 完整 URL 和基础地址
只有表单明确要求完整端点时，才填写含操作路径的地址，例如 `https://api.maolaoapi.cc/v1/chat/completions`。VS Code 的 [Custom Endpoint](/tools/github-copilot#custom-endpoint) 可以直接按协议填写完整地址。
:::

## 如何确认接入成功 {#verify}

1. 保存并启用供应商，打开新会话，手动选中该供应商下的模型。
2. 发「只回复 OK」，再到 [使用日志](https://maolaoapi.com/console/log) 按时间、令牌和模型核对这次请求。模型列表能加载，只说明列表接口可访问。
3. 若失败，先核对最终请求路径，再看 [常见问题排查](/tools/troubleshooting)。Hermes 或 OpenClaw 返回 `403` 时可继续看 [代理与权限检查](/tools/hermes-openclaw-403)。

## 软件下载地址速查

以下是常用软件的官方入口。其他工具的安装与配置链接在各自教程内。

| 软件 | 官方下载地址 | 新手建议 |
| --- | --- | --- |
| Claude Code | [Claude Code 安装文档](https://docs.anthropic.com/en/docs/claude-code/setup) | 按官方文档安装命令行工具 |
| Claude Desktop / Cowork | [Claude 官网](https://claude.com) / [下载页](https://claude.com/download) | 更新到支持开发者模式和第三方推理供应商的版本 |
| Codex CLI | [Codex CLI 官方文档](https://developers.openai.com/codex/cli/) / [GitHub](https://github.com/openai/codex) | 先看官方文档，再按系统安装 |
| Gemini CLI | [安装指南](https://geminicli.com/docs/get-started/installation/) | 先确认分组支持 Gemini 原生接口 |
| magpie | [官网](https://usemagpie.ai/zh/) | 在本机为多个编程工具选模型 |
| OpenClaw | [官方入门](https://docs.openclaw.ai/start/getting-started) | 先确认网关运行位置 |
| Cursor | [官方下载](https://cursor.com/download) | 检查是否提供自定义地址选项 |
| OpenCode | [opencode.ai](https://opencode.ai) / [GitHub](https://github.com/sst/opencode) | 适合命令行或代码智能体场景 |
| Cherry Studio | [GitHub Releases](https://github.com/CherryHQ/cherry-studio/releases) | 下载最新稳定版 |
| Chatbox | [chatboxai.app](https://chatboxai.app/en) | 官网会提供 Windows、macOS、Linux 和移动端 |
| GitHub Copilot | [官方快速开始](https://docs.github.com/copilot/get-started/quickstart) | 在支持 Custom Endpoint 的 VS Code 版本中添加第三方模型 |
| Zed Editor | [zed.dev/download](https://zed.dev/download) | 安装后在设置里找 AI / Provider |
| Cline | [cline.bot](https://cline.bot) / [VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev) | 适合 VS Code 用户 |
| Open WebUI | [安装文档](https://docs.openwebui.com/getting-started/) / [GitHub](https://github.com/open-webui/open-webui) | 适合 Docker 或服务器部署 |
| CodeBuddy | [codebuddy.ai/ide](https://www.codebuddy.ai/ide) | 下载 CodeBuddy IDE 或按官方文档安装插件 |
| Trae | [trae.ai/download](https://www.trae.ai/download) | 进入下载中心选择对应系统 |
| CC Switch | [官网](https://ccswitch.io/en/) / [GitHub Releases](https://github.com/farion1231/cc-switch/releases) | 从令牌页导入 Claude、Codex 或 Gemini |
| LlamaIndex | [官方文档](https://developers.llamaindex.ai) / [GitHub](https://github.com/run-llama/llama_index) | 开发框架，不是聊天客户端 |
| BotGem | [botgem.com](https://botgem.com) | 看当前版本是否支持自定义 API |
| WorkBuddy | [官方入口](https://copilot.tencent.com/work/) | 企业版可能限制自定义 Provider |
| LobeHub / LobeChat | [lobehub.com](https://lobehub.com) / [GitHub](https://github.com/lobehub/lobe-chat) | 适合网页聊天或自部署 |
| OpenCat | [opencat.app](https://opencat.app) | 移动端和桌面端能力可能不同 |
| NextChat | [nextchat.club](https://nextchat.club) / [GitHub](https://github.com/ChatGPTNextWeb/NextChat) | 适合网页版使用或自部署；新手优先用官方网页 |
