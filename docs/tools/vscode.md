# VS Code 扩展

先看你从哪个面板发消息。同一台电脑上的几个扩展可以分别连接不同的模型服务。准备好 [MaoLao API 令牌](https://maolaoapi.com/console/token) 和当前分组可用的模型 ID，再按对应入口配置。

| 正在使用的面板 | 配置位置 | 常用协议 |
| --- | --- | --- |
| [Codex](#codex) | 用户级 `config.toml` | Responses |
| [Claude Code](#claude-code) | Claude Code 用户设置或 CC Switch | Messages |
| [Cline](#cline) | 扩展面板的 API Provider | Chat Completions |
| [VS Code 聊天](/tools/github-copilot#custom-endpoint) | 语言模型管理器的 Custom Endpoint | 按模型选择 |

## Codex {#codex}

1. 安装 [OpenAI 发布的 Codex 扩展](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt)。点 Codex 侧栏右上角的齿轮，选择「Codex Settings → Open config.toml」。
2. 已在本机配置过 [Codex CLI](/tools/codex-cli#provider) 时，检查顶层 `model_provider` 和 `model` 是否正确。首次配置时，按该页添加 `[model_providers.maolao]`，确认 `base_url` 为 `https://api.maolaoapi.cc/v1`，`wire_api` 为 `responses`。
3. 使用 `env_key = "MAOLAO_API_KEY"` 时，确保启动扩展的进程能读取这个变量。在已经打开的内置终端临时赋值，只会影响该终端和它之后启动的子进程。
4. 如需临时试用，完整退出 VS Code，在外部终端 [设置变量](/tools/codex-cli#key)，进入项目目录后用 `code .` 启动编辑器。新开 Codex 会话，核对模型并 [验证](#verify)。

CLI 和扩展共享配置层。若使用远程开发，在扩展实际运行的环境里打开配置，核对用户目录和环境变量。[Codex 官方配置说明](https://developers.openai.com/codex/config-basic/)

## Claude Code {#claude-code}

1. 打开 [Claude Code 扩展](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)，用 [CC Switch](/tools/cc-switch#import) 给 Claude 启用 MaoLao API，或按 [手动方式](/tools/claude-code#connect) 给启动 VS Code 的进程提供地址、令牌和模型。
2. 手动方式可在外部终端运行该页命令，把最后的 `claude` 换成 `code .`。确保原来的 VS Code 进程已退出。若用户的 `~/.claude/settings.json` 里也配置了 `env`，核对同名项，避免旧地址覆盖当前设置。
3. 如果已配置第三方服务却仍卡在登录页，在用户设置搜索 `claudeCode.disableLoginPrompt`，按需启用并重载窗口。此开关只控制登录提示，仍需配置有效的密钥和根地址。
4. 在新会话里选择支持 Messages 的模型。请求地址应指向 `/v1/messages`。详细配置见 [Claude Code 扩展说明](https://code.claude.com/docs/en/vs-code#use-third-party-providers)。

## Cline {#cline}

打开 Cline 侧栏的设置，选择 `OpenAI Compatible`。Base URL 填 `https://api.maolaoapi.cc/v1`，单独填写 API Key 和 Model ID。若 Plan 和 Act 分开设置，分别检查两个模式选择的供应商和模型。[Cline 图文步骤](/tools/cline)

如果你是从旧教程的 Roo Code 入口找过来的，原版扩展已停止服务。已有的 OpenAI 兼容地址、Key 和模型 ID 可分别填入 Cline 对应字段。[Roo Code 官方仓库说明](https://github.com/RooCodeInc/Roo-Code)

## 核对调用 {#verify}

从刚配置的面板新建会话，发送「只回复 OK」。在 [使用日志](https://maolaoapi.com/console/log) 核对时间、令牌和模型。能回复却没有相应记录时，检查是否打开了另一个扩展的聊天面板，或仍在使用之前的会话。

把 Key 放在用户环境或对应客户端的密钥管理中。分享项目时，检查 `.vscode/settings.json` 和项目配置中没有明文 Key。
