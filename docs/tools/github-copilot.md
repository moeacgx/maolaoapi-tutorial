# GitHub Copilot

使用 GitHub 提供的模型时，通过 GitHub 账号授权。要在 VS Code 聊天窗口里选用 MaoLao API，先看当前版本的模型管理器是否提供 [Custom Endpoint](#custom-endpoint)。其他扩展的配置入口见 [VS Code 扩展](/tools/vscode)。

本页截图来自这台电脑上的 VS Code 真实界面。

## 下载地址

- GitHub Copilot 快速开始：[https://docs.github.com/copilot/get-started/quickstart](https://docs.github.com/copilot/get-started/quickstart)
- VS Code 扩展：[https://marketplace.visualstudio.com/items?itemName=GitHub.copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)
- GitHub Copilot Chat 扩展：[https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat)

## 第 1 步：在 VS Code 找到 Copilot 扩展

打开 VS Code，点击左侧扩展图标，搜索：

```text
github copilot
```

这台电脑上实际搜索到的是 `GitHub Copilot Chat`，右侧扩展详情页显示它由 GitHub 发布，并提示这是 Copilot 的 AI chat 功能。

![VS Code 中的 GitHub Copilot Chat 真实扩展页面](/tutorial-shots/github-copilot-vscode-extension.png)

如果你的 VS Code 还没有安装 Copilot，先安装 GitHub 官方发布的扩展。安装后通常需要登录 GitHub 账号并确认 Copilot 权限或订阅状态。

::: warning
不要安装名字相似但发布者不明的扩展。GitHub Copilot 应优先使用 GitHub 官方发布的扩展。
:::

## 第 2 步：查看 Copilot 设置

在 VS Code 中打开设置，搜索：

```text
GitHub Copilot
```

本机真实设置页显示的是 Copilot Chat 的功能开关，例如代码搜索、调试命令、图像工具、上下文编辑模式、Web 搜索域名等。

![VS Code 中的 GitHub Copilot 设置真实截图](/tutorial-shots/github-copilot-vscode-settings.png)

这些开关控制 Copilot 的行为。添加第三方模型要打开 VS Code 的语言模型管理器。

## 在 VS Code 聊天中添加 MaoLao API {#custom-endpoint}

1. 按 `Ctrl+Shift+P`（macOS 用 `Cmd+Shift+P`），运行 `Chat: Manage Language Models`。也可从聊天窗口的模型选择器点齿轮进入。
2. 选择「Add Models → Custom Endpoint」，分组名称填 `MaoLao API`。按提示填写显示名，使用 [令牌页](https://maolaoapi.com/console/token) 创建的 Key。密钥只在 VS Code 的供应商密钥提示中输入，GitHub 登录页使用 GitHub 账号。
3. 按模型实际支持的协议选 API 类型。VS Code 会打开 `chatLanguageModels.json`，保留生成的密钥引用和已有模型，找到这个供应商下的 `models`，核对以下字段。

| API 类型 | `apiType` | 模型的 `url` |
| --- | --- | --- |
| Chat Completions | `chat-completions` | `https://api.maolaoapi.cc/v1/chat/completions` |
| Responses | `responses` | `https://api.maolaoapi.cc/v1/responses` |
| Messages | `messages` | `https://api.maolaoapi.cc/v1/messages` |

`id` 填实际模型 ID，`name` 填容易识别的显示名。按模型能力填写输入、输出上限，支持工具调用时才开启 `toolCalling`。下面是 `models` 数组中的**单个条目示例**，容量为示例值，使用时按模型规格调整。

```json
{
  "id": "YOUR_MODEL_ID",
  "name": "MaoLao API 对话",
  "apiType": "chat-completions",
  "url": "https://api.maolaoapi.cc/v1/chat/completions",
  "toolCalling": true,
  "vision": false,
  "maxInputTokens": 16384,
  "maxOutputTokens": 4096
}
```

保存后打开新聊天，从 MaoLao API 分组中明确选中模型，发「只回复 OK」。在 [使用日志](https://maolaoapi.com/console/log) 里核对本次请求的时间、令牌和模型。

## 常见问题

- **只有 GitHub 登录按钮**：先到命令面板找语言模型管理器。版本或组织策略未提供自定义端点时，可选用 [Cline](/tools/cline) 的 OpenAI Compatible 入口。
- **模型在列表里，Agent 会话里没有**：确认模型支持工具调用。使用 Copilot Agent Host 的版本还需核对 `chat.agentHost.byokModels.enabled` 和组织策略。[VS Code 官方接入说明](https://code.visualstudio.com/docs/agent-customization/model-providers)
- **聊天能用，行内补全仍提示登录**：自带 Key 的接入范围是聊天和支持自定义模型的辅助任务。行内补全、语义搜索等功能依赖 GitHub 账号及相应权限。
- **已经添加模型，Codex 或 Claude Code 扩展仍提示配置**：这两个扩展分别读取自己的服务商设置，见 [扩展配置入口](/tools/vscode)。
