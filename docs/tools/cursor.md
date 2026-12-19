# Cursor

本教程适用于模型设置里提供 `Override OpenAI Base URL` 或等效自定义地址选项的 Cursor 版本。建议为 Cursor 单独创建一个 Key，方便限制额度和查看消耗。

## 下载地址

- 官方下载页：[https://cursor.com/download](https://cursor.com/download)
- 新手建议：Windows 用户直接选择 Windows 版本；macOS 用户根据电脑芯片选择 Apple Silicon 或 Intel。

## 准备工作

1. 在 MaoLao API 控制台创建一个 `cursor` 专用 Key。
2. 在 MaoLao API 控制台确认你要使用的模型名。
3. 打开 Cursor，确认当前版本支持自定义 OpenAI API 或 OpenAI Compatible Provider。

## 第 1 步：进入模型设置

进入 **Cursor Settings → Models**，展开 API Keys 或 OpenAI API Key 区域。先找 `Override OpenAI Base URL`。如果版本或组织策略只允许官方服务商，只有 Key 输入框时请改用 [Cline](/tools/cline) 或 [Codex 扩展](/tools/vscode#codex) 等独立入口。

## 第 2 步：设置自定义地址

1. 打开地址覆盖选项，填写 `https://api.maolaoapi.cc/v1`。核对主机名后，在对应密钥栏粘贴 MaoLao API 的 Key。
2. 若界面提供 `Verify`，执行验证。验证出错时先看失败的请求路径和验证使用的模型，部分版本会用预设模型进行检查。
3. 在 Models 中启用目标模型。若支持 `Add Model`，可手动添加当前分组有权使用的完整模型 ID。

## 第 3 步：核对连接字段

下面是通用字段示意，实际入口以当前版本的模型设置为准。

![MaoLao API 通用 Provider 配置示意图](/tutorial-shots/common-provider.svg)

<div class="ml-field-table">
  <div class="ml-field-row">
    <div>Provider 名称</div>
    <div>提供名称字段时填 <code>MaoLao API</code>。</div>
    <div>方便以后和官方 OpenAI、Claude 等配置区分。</div>
  </div>
  <div class="ml-field-row">
    <div>API Key</div>
    <div>粘贴 Cursor 专用 MaoLao API Key。</div>
    <div>只复制 Key 本身，不要带引号。</div>
  </div>
  <div class="ml-field-row">
    <div>Base URL</div>
    <div><code>https://api.maolaoapi.cc/v1</code></div>
    <div>如果报网络错误，再换备用地址。</div>
  </div>
  <div class="ml-field-row">
    <div>Model</div>
    <div>填写 MaoLao API 控制台里的完整模型名。</div>
    <div>代码任务优先选择编程能力更强的模型。</div>
  </div>
</div>

## 第 4 步：保存并测试

保存后先不要直接打开大项目测试，建议按下面顺序验证：

1. 新建聊天，在模型选择器里明确选择刚启用的模型，避免自动选路。
2. 发「只回复 OK」，到 [使用日志](https://maolaoapi.com/console/log) 核对令牌、时间和模型。
3. 在小文件里选中一段函数，让模型解释它。若要使用 Agent，再单独验证该模型的工具调用能力。

Tab 补全等专用功能由编辑器独立提供。通过聊天验证后，仍需按当前版本支持的功能范围使用。[自带 API Key 的适用范围](https://cursor.com/docs/settings/api-keys)

## 常见问题

| 现象 | 排查方向 |
| --- | --- |
| 显示认证失败 | 重新复制 API Key，确认没有空格、没有填错 Key |
| 显示模型不可用 | 检查模型名和 Key 分组是否匹配 |
| 验证通过但日志里没有对应请求 | 关掉自动选模，检查地址覆盖开关是否仍启用，确认新聊天使用了所选模型 |
| 响应慢 | 切换备用 Base URL：`https://api.maolaoapi.com/v1` |
