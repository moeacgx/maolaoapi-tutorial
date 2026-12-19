# 手机端接入

用手机打开 [令牌页](https://maolaoapi.com/console/token)，创建专用 Key，记下分组可用的文本模型 ID。下面先用 OpenAI Chat Completions 发出第一条消息。

## 复制接入地址 {#address}

[Chatbox](#chatbox) 的「API 主机」自动补齐 `/v1/chat/completions` 时，复制根地址。

```text
https://api.maolaoapi.cc
```

[Kelivo](#kelivo)、[RikkaHub](#rikkahub) 和 [Cherry Studio Mobile](#cherry-mobile) 的 OpenAI 兼容 Base URL 通常填到 `/v1`。

```text
https://api.maolaoapi.cc/v1
```

**核对预览**　最终请求路径应为 `/v1/chat/completions`。出现 `/v1/v1/` 时删掉输入框末尾的 `/v1`。若预览只有 `/chat/completions`，就在主机后补上 `/v1`。需要备用线路时，只把主机名替换成 `api.maolaoapi.com`。

## Chatbox {#chatbox}

1. 从 [Chatbox 官网](https://chatboxai.app/) 选择手机版。打开「设置 → 模型提供方」，添加 OpenAI 或自定义 OpenAI 兼容服务。
2. 在「API 密钥」粘贴 Key。若「API 主机」下方已显示 `/v1/chat/completions`，只填 `https://api.maolaoapi.cc`。若界面单独提供路径字段，检查主机和路径合起来的结果。
3. 在「模型」中获取列表或新建模型。把完整 ID 填在「模型 ID」，显示名可以自定。回到聊天页，切换到刚添加的模型。

电脑端有同名字段的实际截图，见 [Chatbox 桌面版](/tools/chatbox)。

## Kelivo {#kelivo}

1. [下载 Kelivo](https://kelivo.psycheas.top/downloads)，打开「设置 → 供应商」，添加自定义供应商，类型选 OpenAI，名称填 `MaoLao API`。
2. 填入 `https://api.maolaoapi.cc/v1` 和 Key。首次用 Chat Completions，保留「API 路径」为 `/chat/completions`。清空路径可能导致 404，检查请求预览里是否有完整路径。
3. 保存后点「获取模型」，**启用**要用的模型，再回到对话页选中。能拉到模型却在对话里找不到时，先检查启用状态。[Kelivo 使用手册](https://kelivo.psycheas.top/guide)

## RikkaHub {#rikkahub}

1. 从 [RikkaHub 官方下载指南](https://docs.rikka-ai.com/download) 安装安卓版。进入「设置 → 提供商」，点添加，类型选 OpenAI。
2. 把默认的 OpenAI 地址替换为 `https://api.maolaoapi.cc/v1`，在 API Key 栏粘贴密钥。应用会添加鉴权头，保留自定义请求头为空。
3. 点「添加模型」，填写完整模型 ID，保存。在聊天页的模型选择器中选中该供应商下的模型。若有同名条目，核对供应商名称。[RikkaHub 自定义提供商说明](https://docs.rikka-ai.com/providers/custom)

## Cherry Studio Mobile {#cherry-mobile}

1. [安装手机版](https://github.com/CherryHQ/cherry-studio-app)，进入「设置 → 模型服务 → 添加 → 自定义服务商」，名称填 `MaoLao API`。
2. 接口选 OpenAI，在对应的 Base URL 栏填 `https://api.maolaoapi.cc/v1`，填入专用 Key。桌面版某些版本使用自动补路径的根地址输入框，见 [桌面版截图](/tools/cherry-studio)。
3. 点继续，同步后勾选模型，或手动输入模型 ID。完成创建后，在服务商列表中启用它，回到对话选择模型。[手机版服务商与模型](https://cherryai.com.cn/docs/zh-cn/mobile/providers-and-models/)

## 换用其他协议 {#protocols}

先确认当前分组支持所选模型的接口，再在应用里切换相应的服务商类型。下列路径可用来核对预览。

- **OpenAI Responses**　支持该模式的应用可用相同的 `/v1` 基础地址，开启 Responses 后检查最终路径为 `/v1/responses`。
- **Claude 原生**　选择 Claude 或 Anthropic。以 [RikkaHub](https://docs.rikka-ai.com/providers/claude) 为例，Base URL 填 `https://api.maolaoapi.cc/v1`，应用再追加 `/messages`。若其他应用会追加整个 `/v1/messages`，只填根地址。
- **Gemini 原生**　选择 Gemini 或 Google，先确认有 [开放 `/v1beta` 的入口](/tools/gemini-cli#base-url)。[RikkaHub](https://docs.rikka-ai.com/providers/google) 的 Google 地址填到 `/v1beta`。若应用已自动补上 `/v1beta/models/…`，只填该入口的根地址。

## 确认消息走了 MaoLao API {#verify}

新建对话，发送「只回复 OK」，再查看 [使用日志](https://maolaoapi.com/console/log)。按时间、令牌名和模型核对这次请求。拉取列表成功只说明模型列表可访问，发消息还要有该模型的调用权限。

- **有回复，日志里找不到对应记录**：刷新日志并核对账号、时间范围，再看新对话是否仍选中应用自带的服务商。
- **一直转圈**：先只发纯文本。若应用提供网络兼容模式或流式开关，可切换其中一项复试，区分流式连接问题和鉴权错误。
- **提示 401、403 或 404**：按 [请求路径和错误码](/tools/troubleshooting) 排查。分享错误截图时遮住密钥和导入二维码。
