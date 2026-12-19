# OpenAI Compatible

OpenAI Compatible 是最通用的接入方式。只要软件里能填写自定义 OpenAI API 地址、API Key 和模型名，通常都可以按这一页配置 MaoLao API。

## 下载地址

OpenAI Compatible 不是一个单独软件，所以不需要下载。你只要在已经安装的软件里找到 `OpenAI Compatible`、`Custom OpenAI` 或 `自定义 API` 入口，再按这一页填写即可。

## 适合哪些场景

- 自己写脚本、插件、机器人或网页应用。
- 软件没有单独的 MaoLao API 选项，但支持 `OpenAI Compatible`、`Custom OpenAI`、`自定义 API`。
- 想先用一个最标准的方式测试 Key、模型名和网络是否正常。

## 准备工作

1. 打开 MaoLao API 控制台，在令牌页创建一个专用 Key。
2. 在 MaoLao API 控制台复制你要用的完整模型名。
3. 准备一个可以发 HTTP 请求的工具，例如终端、Apifox、Postman 或代码编辑器。

<div class="ml-callout">
新手建议先用一个低成本模型测试接口是否能跑通。确认正常后，再换成正式工作要用的模型。
</div>

## 第 1 步：确认基础字段

本页按 SDK 使用的 OpenAI 兼容基础地址说明。若软件显示「API 主机」或自动拼接路径，先对照 [各工具的地址速查](/tools/#base-url)。

![MaoLao API 通用 Provider 配置示意图](/tutorial-shots/common-provider.svg)

<div class="ml-field-table">
  <div class="ml-field-row">
    <div>API Key</div>
    <div>填写 MaoLao API 控制台令牌页创建的 Key。</div>
    <div>格式通常是一长串密钥，不要多复制空格。</div>
  </div>
  <div class="ml-field-row">
    <div>Base URL</div>
    <div><code>https://api.maolaoapi.cc/v1</code></div>
    <div>客户端仅追加操作名时，保留 <code>/v1</code>。</div>
  </div>
  <div class="ml-field-row">
    <div>备用 Base URL</div>
    <div><code>https://api.maolaoapi.com/v1</code></div>
    <div>主地址网络不稳定时再切换。</div>
  </div>
  <div class="ml-field-row">
    <div>模型名</div>
    <div>从 MaoLao API 控制台复制完整名称。</div>
    <div>不要自己改大小写或简写。</div>
  </div>
</div>

## 第 2 步：选择接口类型

大多数聊天软件、代码软件会使用 Chat Completions；部分新版 SDK 或工具可能会使用 Responses。

| 接口 | 完整地址 | 什么时候用 |
| --- | --- | --- |
| Chat Completions | `https://api.maolaoapi.cc/v1/chat/completions` | 聊天、代码助手、常见客户端 |
| Responses | `https://api.maolaoapi.cc/v1/responses` | 支持新版 Responses API 的工具 |
| Models | `https://api.maolaoapi.cc/v1/models` | 客户端刷新模型列表时可能会调用 |

如果软件自动添加 `/chat/completions`，Base URL 填 `https://api.maolaoapi.cc/v1`。若自动添加 `/v1/chat/completions`，填写 `https://api.maolaoapi.cc`。两种填法最终应指向表格里的同一条完整地址。

## 第 3 步：用 curl 测试 {#curl}

在 Bash 中 [临时设置 `MAOLAO_API_KEY`](/tools/agents#key)，在同一窗口选择与工具相同的协议。把 `YOUR_MODEL_ID` 换成当前分组可用的完整模型 ID。

::: code-group

```bash [Chat Completions]
curl https://api.maolaoapi.cc/v1/chat/completions \
  -H "Authorization: Bearer $MAOLAO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"YOUR_MODEL_ID","messages":[{"role":"user","content":"只回复 OK"}]}'
```

```bash [Responses]
curl https://api.maolaoapi.cc/v1/responses \
  -H "Authorization: Bearer $MAOLAO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"YOUR_MODEL_ID","input":"只回复 OK"}'
```

:::

Chat Completions 的回答在 `choices[0].message.content`，Responses 的回答在 `output` 数组中的消息项。到 [使用日志](https://maolaoapi.com/console/log) 核对这次请求。若只有一种协议可用，请按目标客户端需要的协议选择模型。

## 第 4 步：在代码中调用

推荐把 Key 放到环境变量里，不要直接写死在代码文件中。

```js
const response = await fetch("https://api.maolaoapi.cc/v1/chat/completions", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.MAOLAO_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "gpt-5.4-mini",
    messages: [{ role: "user", content: "写一个一句话介绍" }],
  }),
});

console.log(await response.json());
```

## 配置检查清单

<div class="ml-checklist">

- 最终请求路径包含一次 `/v1`，操作名和协议一致。
- 请求头里有 `Authorization: Bearer 你的Key`。
- 模型名来自 MaoLao API 控制台，没有手动缩写。
- 当前 Key 的分组支持这个模型。
- Key 没有发到公开截图、群聊或 GitHub 仓库。

</div>

## 常见问题

| 现象 | 常见原因 | 处理方法 |
| --- | --- | --- |
| 返回 `401` | Key 填错、Key 被禁用、没有加 `Bearer` | 重新复制 Key，并检查请求头 |
| 返回模型不存在 | 模型名拼写错误，或 Key 分组不支持 | 回到 MaoLao API 控制台复制完整模型名 |
| 客户端无法保存 | 地址格式不符合输入框要求 | 核对是 API 主机、Base URL 还是完整端点 |
| 请求很慢 | 当前网络到主域名不稳定 | 切换备用 Base URL 后再测 |
