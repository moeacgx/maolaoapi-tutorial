# CC Switch

CC Switch 用来保存和切换不同 AI 服务商的 API 配置。已经安装 CC Switch 的用户，可以从控制台直接导入 Claude、Codex 或 Gemini。需要手动填写时，跳到 [Codex 图文配置](#manual)。

## 下载地址

- 官方网站：[https://ccswitch.io/en/](https://ccswitch.io/en/)
- 官方 GitHub Releases：[https://github.com/farion1231/cc-switch/releases](https://github.com/farion1231/cc-switch/releases)

## 从令牌页导入 {#import}

1. 在安装了 CC Switch 的电脑上打开 [MaoLao API 令牌页](https://maolaoapi.com/console/token)。创建或找到给目标工具使用的令牌，确认分组支持要选的模型。
2. 在该行的「更多」菜单中点 **CC Switch**，打开「填入 CC Switch」。先选**应用**，再填名称和主模型。切换应用会重置名称和模型选择。
3. 点 **打开 CC Switch**。浏览器询问时允许打开已安装的 CC Switch。核对导入窗口里的应用、供应商地址和模型，确认导入。在对应应用的供应商列表里检查 MaoLao API 已启用。
4. 重启目标客户端或新开终端，发送「只回复 OK」。到 [使用日志](https://maolaoapi.com/console/log) 核对这枚令牌和模型。

| 应用 | 主模型怎么选 | 启动后核对的接口 |
| --- | --- | --- |
| [Claude](/tools/claude-code) | 支持 Messages 的模型。Haiku、Sonnet、Opus 按需指定 | `/v1/messages` |
| [Codex](/tools/codex-cli) | 支持 Responses 和工具调用的模型 | `/v1/responses` |
| [Gemini](/tools/gemini-cli) | 支持 Gemini 原生接口的模型 | `/v1beta/models/…` |

导入地址由站点提供。Codex 地址应以单个 `/v1` 结尾。Claude Code 和 Gemini CLI 使用各自协议的根地址，若目标线路只开放 `/v1`，请先核实 Gemini 原生入口。

::: warning
导入链接中含有完整 Key，仅在自己的设备上交给 CC Switch 打开。不要将链接、二维码或完整弹窗截图转发给他人。
:::

**点了没有反应**：先打开一次 CC Switch，确认当前电脑已安装桌面版，允许浏览器打开外部应用。内置浏览器无法唤起时，在系统浏览器打开令牌页重试，或按下方手动配置。

## 其他应用怎么添加 {#more-apps}

令牌页的导入弹窗提供 Claude、Codex、Gemini 三项。要配置其他应用，先在 CC Switch 侧栏选中对应应用，点「添加供应商」，再按版本选择自定义配置或 OpenAI Compatible。以目标分组支持 Chat Completions 为例，Base URL 填 `https://api.maolaoapi.cc/v1`，分别填入 Key 和完整模型 ID。

- **[OpenCode](/tools/opencode) 与 [OpenClaw](/tools/openclaw)**：添加后可保留多个供应商。回到工具里选中新加的模型，确认当前会话实际使用它。
- **[Hermes](/tools/agents#hermes)**：添加后在供应商卡片上点启用。若已有多个端点，用 `hermes model` 核对当前选择。
- **[Pi](/tools/agents#pi)**：启用后在 Pi 内用 `/model` 选择模型。

安装的版本没有对应应用时，按各工具教程手动接入。[CC Switch 添加供应商说明](https://github.com/farion1231/cc-switch/blob/main/docs/user-manual/zh/2-providers/2.1-add.md)

## 手动配置 Codex {#manual}

以下截图以 CC Switch 的 Codex 供应商表单为例。配置 Claude 或 Gemini 时，切换到对应应用，按上表的链接核对协议与地址。

### 配置前准备

开始前准备好下面三项：

1. MaoLao API 控制台创建的专用 Key。
2. MaoLao API 地址：`https://api.maolaoapi.cc/v1`。
3. MaoLao API 控制台中可用的完整模型 ID。

::: warning
不要把 API Key 写在供应商名称、备注或截图里。Key 只填写在 `API Key` 输入框。
:::

### 第 1 步：在首页点击新增

在 CC Switch 侧栏选 Codex。下图版本右上角橙色圆形 `+` 按钮就是“新增供应商”入口。

![CC Switch 真实首页与新增按钮](/tutorial-shots/cc-switch-live-home.png)

点击 `+` 后进入“添加新供应商”页面。

### 第 2 步：选择 Codex 供应商和自定义配置

旧版顶部显示 `Codex 供应商` 和 `统一供应商` 两个分类。新版可在选预设时直接选 `自定义配置`。

如果你要给 Codex 配置 MaoLao API：

1. 保持在 `Codex 供应商`。
2. 选择左上方的 `自定义配置`。
3. 向下滚动，填写供应商的 API 字段。

下面是本机实际打开的添加供应商页面。底部提示也写着：选择预设后，请在下方填写 API Key 等字段。

![CC Switch 真实添加供应商页面](/tutorial-shots/cc-switch-live-add-provider.png)

::: tip
不要因为列表里有很多预设服务商就随便选择。MaoLao API 使用本页的 `自定义配置`，这样地址、Key 和协议都由你自己明确填写。
:::

### 第 3 步：填写供应商名称、Key 和请求地址

选择 `自定义配置` 后向下滚动，会看到实际输入框。

![CC Switch 真实 API Key 与请求地址表单](/tutorial-shots/cc-switch-live-key-url-form.png)

请按下面填写：

<div class="ml-field-table">
  <div class="ml-field-row">
    <div>供应商名称</div>
    <div>填写 <code>MaoLao API</code>。</div>
    <div>这是列表中显示的名称，方便以后识别。</div>
  </div>
  <div class="ml-field-row">
    <div>备注</div>
    <div>可填写 <code>日常开发</code> 或 <code>Codex</code>。</div>
    <div>可选，不影响调用。</div>
  </div>
  <div class="ml-field-row">
    <div>官网链接</div>
    <div>可填写 <code>https://maolaoapi.com</code>。</div>
    <div>可选，只是方便以后打开官网。</div>
  </div>
  <div class="ml-field-row">
    <div>API Key</div>
    <div>粘贴 MaoLao API 控制台创建的 Key。</div>
    <div>只填这一处，不要加引号或空格。</div>
  </div>
  <div class="ml-field-row">
    <div>API 请求地址</div>
    <div><code>https://api.maolaoapi.cc/v1</code></div>
    <div>地址只写到 <code>/v1</code>。</div>
  </div>
</div>

#### `完整 URL` 要不要打开？

截图中 `完整 URL` 开关默认是关闭状态。第一次配置时保持关闭。

你填写的是服务商基础地址，CC Switch 会根据协议自动补齐后面的接口路径。因此不要填成：

```text
https://api.maolaoapi.cc/v1/responses
```

正确填写：

```text
https://api.maolaoapi.cc/v1
```

### 第 4 步：确认高级选项中的协议

继续向下滚动，打开 `高级选项`。本机真实界面会显示 `上游格式`，默认选项是 `Responses（原生）`。

![CC Switch 真实高级选项与 Responses 协议](/tutorial-shots/cc-switch-live-provider-form.png)

请按下面处理：

1. `上游格式` 保持为 `Responses（原生）`。
2. 第一次配置时，`模型映射` 不要填写。
3. `自定义 User-Agent` 保持默认，不需要修改。
4. 不要先点“获取模型列表”或“添加模型”，先完成基础连接测试。

::: tip
黄色提示写着“填写兼容 OpenAI Response 格式的服务端地址”。MaoLao API 的基础地址填写为 `https://api.maolaoapi.cc/v1`，不要在地址末尾额外添加 `/responses`。
:::

### 第 5 步：保存供应商

确认以下项目后，点击右下角蓝色 `+ 添加`：

1. 已选中 `Codex 供应商 > 自定义配置`。
2. API Key 已粘贴完成。
3. API 请求地址是 `https://api.maolaoapi.cc/v1`。
4. `完整 URL` 保持关闭。
5. 上游格式为 `Responses（原生）`。

添加成功后会回到首页，并出现你填写的 `MaoLao API` 供应商卡片。

### 第 6 步：用小任务测试

在 Codex 供应商列表找到新卡片并启用它。完全退出并重新打开 Codex，在一个小目录中新建会话。

建议先发一条简单指令：

```text
请只回复：连接成功
```

正常返回后，再测试代码阅读、文件修改或长对话。

::: warning
如果你要配置的不是 Codex，而是 CC Switch 顶部图标对应的其他工具，请先切换到对应工具的供应商分类，再添加配置。不要把 Codex 供应商配置误当成所有软件都自动生效。
:::

## 常见问题

### 提示认证失败

依次检查：

1. API Key 是否来自 MaoLao API 控制台。
2. Key 前后是否有空格。
3. API 请求地址是否是 `https://api.maolaoapi.cc/v1`。
4. `完整 URL` 是否保持关闭。
5. 上游格式是否为 `Responses（原生）`。

### 返回模型不存在

第一次配置时先不要做模型映射。进入 MaoLao API 控制台，确认当前 Key 分组支持的完整模型 ID。

### 添加后调用仍然是旧配置

确认当前应用选的是 Codex，MaoLao API 卡片处于启用状态。退出旧会话，重启客户端。若还在走别的供应商，检查是否有其他配置工具同时接管 Codex。

### 无法添加

检查是否遗漏 API Key 或 API 请求地址。截图中的底部提示说明，选择预设或自定义配置后，仍需要填写 API Key 等必填字段。

## Codex 手动配置检查清单

<div class="ml-checklist">

- 已从 CC Switch 首页右上角 `+` 进入添加供应商。
- 已选择 `Codex 供应商 > 自定义配置`。
- 供应商名称填写为 `MaoLao API`。
- API Key 只填写在 `API Key` 输入框。
- API 请求地址是 `https://api.maolaoapi.cc/v1`。
- `完整 URL` 保持关闭。
- 上游格式是 `Responses（原生）`。
- 已点击右下角 `+ 添加` 保存，并在 Codex 下启用这条供应商配置。
- 已用小任务完成首次测试。

</div>
