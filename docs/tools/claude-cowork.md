# Claude Desktop / Cowork

本页适用于提供第三方推理设置的 Claude Desktop。桌面应用通过 Anthropic Messages 连接 MaoLao API。使用终端编程工具时，请看 [Claude Code](/tools/claude-code)。

## 下载地址

- Claude 官方下载页：[https://claude.com/download](https://claude.com/download)
- 新手提醒：先把 Claude 更新到支持开发者模式和第三方推理供应商的版本，再开始下面的配置。

## 配置前准备

先完成这三件事：

1. 在 [令牌页](https://maolaoapi.com/console/token) 创建一个专用 Key，建议命名为 `claude-desktop`。
2. 在 MaoLao API 控制台确认你要用的 Claude 系列模型，并复制完整模型名。
3. 不要把 API Key 发到群聊、截图或公开仓库。

<div class="ml-callout">
Gateway Base URL 填根地址 <code>https://api.maolaoapi.cc</code>。Claude Desktop 会自动追加 <code>/v1/messages</code>。请选择支持 Messages、流式输出和工具调用的模型。
</div>

## 第 1 步：打开 Claude Desktop

启动桌面应用，停留在 Home 首页，点击左上角的三横菜单。

![Claude Desktop 首页真实截图](/tutorial-shots/claude-coworks-home.png)

## 第 2 步：打开第三方推理设置

如果还看不到 `Developer`，先在「Help → Troubleshooting」中选择 `Enable Developer Mode`。macOS 使用屏幕顶部菜单栏，Windows 使用应用左上角菜单。然后点击「Developer → Configure Third-Party Inference...」，进入第三方推理配置窗口。

![Claude Desktop 开发者菜单真实截图](/tutorial-shots/claude-coworks-developer-menu.png)

::: tip
`Settings → Desktop app → Developer` 主要用于本地 MCP 服务器。如果开发者模式选项也没有显示，确认安装版本和组织策略是否允许该功能。[Claude Desktop 官方设置](https://claude.com/docs/third-party/claude-desktop/in-app-configuration)
:::

## 第 3 步：按真实配置页填写 Connection

进入配置页后，左侧选中 `Connection`。右侧上方的连接类型选择 `Gateway`。

::: warning 注意旧截图中的地址
旧截图只用于定位字段。图中的地址多写了 `/v1`，请在 **Gateway Base URL** 填 `https://api.maolaoapi.cc`，避免请求变成 `/v1/v1/messages`。[官方网关配置说明](https://claude.com/docs/third-party/claude-desktop/gateway)
:::

::: details 查看 Connection 字段位置（旧版截图）
![Claude Desktop 配置界面，网关地址以正文为准](/tutorial-shots/claude-coworks-connection.png)
:::

按下表填写各项。

<div class="ml-field-table">
  <div class="ml-field-row">
    <div>Connection</div>
    <div>选择 <code>Gateway</code>。</div>
    <div>这是截图顶部的下拉框。</div>
  </div>
  <div class="ml-field-row">
    <div>Credential kind</div>
    <div>选择 <code>Static API key</code>。</div>
    <div>不要选其他凭证来源。</div>
  </div>
  <div class="ml-field-row">
    <div>Gateway Base URL</div>
    <div><code>https://api.maolaoapi.cc</code></div>
    <div>填写根地址，客户端追加 <code>/v1/messages</code>。</div>
  </div>
  <div class="ml-field-row">
    <div>Gateway API key</div>
    <div>填 MaoLao API 控制台创建的 Key。</div>
    <div>直接粘贴 Key，不要加引号或空格。</div>
  </div>
  <div class="ml-field-row">
    <div>Gateway auth scheme</div>
    <div>选择 <code>x-api-key</code>。</div>
    <div>截图里已明确显示该认证方式。</div>
  </div>
</div>

截图下方的 `Artifact preview iframe origin` 可以保持空白，除非你明确在使用 Artifacts 预览功能。

## 第 4 步：先测试连接，再保存

按下面顺序操作：

1. 确认 `Gateway Base URL`、`Gateway API key`、`Gateway auth scheme` 三项和上表一致。
2. 点击右上方的 `Test connection`。
3. 测试成功后，点击右下角的 `Apply Changes`，若出现 `Save & Restart`，保存并重启。
4. 回到 Claude Desktop 首页，新建对话测试。

建议第一次只发下面这句话：

```text
请只回复：配置成功
```

收到回复后，到 [使用日志](https://maolaoapi.com/console/log) 核对令牌、模型和时间。之后再测试文件分析或长对话。

## 第 5 步：模型与额度提醒

| 使用场景 | 建议 |
| --- | --- |
| 第一次测试 | 先选消耗低、响应快的 Claude 系列模型 |
| 日常写作和代码问答 | 选稳定的常用模型 |
| 大项目、长文件分析 | 选上下文更长的模型，并给 Key 设置额度上限 |

::: warning
不要直接照抄其他教程里的模型 ID。请以 MaoLao API 控制台显示的完整模型名为准，当前 Key 分组必须支持该模型。
:::

## 小白排查顺序

<div class="ml-checklist">

- 已从左上角菜单打开 `Developer > Configure Third-Party Inference...`。
- 已进入 `Configure third-party inference` 页面。
- Connection 选的是 `Gateway`。
- Credential kind 选的是 `Static API key`。
- Gateway Base URL 是 `https://api.maolaoapi.cc`。
- API Key 来自 MaoLao API 控制台，没有多余空格。
- Gateway auth scheme 选的是 `x-api-key`。
- 已先点击 `Test connection`，成功后再点 `Apply Changes`。

</div>

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| 找不到配置页面 | 更新 Claude Desktop，确认当前版本是否支持第三方推理配置 |
| 测试连接失败 | 重新检查网关地址、Key 和 `x-api-key` 认证方式 |
| 应用后无法调用 | 检查 Key 分组、余额和当前模型是否可用 |
| 返回认证失败 | 重新复制 Key，不要带空格或引号 |
| 点击 Apply Changes 没反应 | 先完成 Test connection，再检查是否还有未填必填项 |
