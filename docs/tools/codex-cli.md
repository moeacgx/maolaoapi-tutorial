# Codex CLI

Codex CLI 是运行在终端里的 Codex。它没有网页配置表单，安装后主要通过两个地方配置：

- 命令行：安装、启动、检查版本。
- `config.toml`：选择模型、服务商和 API 地址。

本页以手动配置为例。已安装 [CC Switch](/tools/cc-switch#import) 时，可以直接从令牌页导入，应用选 Codex。使用 [VS Code 扩展](/tools/vscode#codex) 或桌面应用时，也要确认应用进程能读取密钥。[Codex 客户端配置说明](https://developers.openai.com/codex/ide/settings/)

## 下载地址

- Codex CLI 官方文档：[https://developers.openai.com/codex/cli/](https://developers.openai.com/codex/cli/)
- Codex CLI 配置基础：[https://developers.openai.com/codex/config-basic](https://developers.openai.com/codex/config-basic)
- Codex CLI 配置进阶：[https://developers.openai.com/codex/config-advanced](https://developers.openai.com/codex/config-advanced)
- Codex 官方 GitHub：[https://github.com/openai/codex](https://github.com/openai/codex)

## 先看结论

如果你只是想让 Codex CLI 使用 MaoLao API，完整流程就是：

1. 安装 Codex CLI。
2. 在 [令牌页](https://maolaoapi.com/console/token) 创建 Key，选支持 Responses 和工具调用的模型。
3. 设置 `MAOLAO_API_KEY` 环境变量。
4. 在 `config.toml` 中写入 MaoLao API 的服务商配置。
5. 进入一个项目目录，运行 `codex` 测试。

::: warning
不要把 API Key 直接写进 `config.toml`、项目代码或 Git 仓库。教程中的 `MAOLAO_API_KEY` 只是环境变量名称，不是要照抄的 Key。
:::

## 第 1 步：安装 Codex CLI

### 1. 安装 Node.js

Codex CLI 通过 npm 安装。如果电脑还没有 `npm`，先安装 Node.js 的长期支持版，安装时保持默认选项即可。

安装完成后，重新打开 PowerShell，检查 npm：

```powershell
npm --version
```

能显示版本号就说明 npm 已经可以使用。

### 2. 安装 Codex CLI

在 PowerShell 中运行：

```powershell
npm install -g @openai/codex
```

安装完成后检查版本：

```powershell
codex --version
```

这台电脑实际运行 Codex CLI 后显示了版本号，说明命令已经安装成功：

![Codex CLI 实际版本检查截图](/tutorial-shots/codex-cli-install-check.png)

::: tip
如果提示“找不到 codex 命令”，先关闭当前 PowerShell，再重新打开一个窗口。npm 的全局命令目录有时需要新终端才能被识别。
:::

## 第 2 步：创建 MaoLao API Key

打开 MaoLao API 控制台，创建一个专门给 Codex CLI 使用的 Key：

1. 进入“API Key”或 Token 页面。
2. 点击创建 Key。
3. 名称填写 `codex-cli`。
4. 复制 Key，并暂时保存在安全位置。
5. 不要把 Key 发到群聊、截图或 GitHub。

建议单独创建 Key，这样以后遇到额度或权限问题时，更容易判断是不是 Codex CLI 导致的。

## 第 3 步：设置 API Key {#key}

首次使用建议临时设置。选择当前系统对应的命令，运行后在隐藏输入提示中粘贴 Key。保持这个窗口打开，稍后在同一窗口启动 `codex`。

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

macOS 使用 zsh 时，可以先输入 `bash`。临时变量随终端关闭而失效。在 Windows 中希望每次都能使用时，可通过系统的「编辑用户环境变量」保存 `MAOLAO_API_KEY`，然后重启终端、编辑器或桌面应用。共享电脑上优先使用临时方式。

## 第 4 步：打开用户配置文件 {#config}

- Windows 默认位置为 `%USERPROFILE%\.codex\config.toml`，PowerShell 中可用 `notepad "$HOME\.codex\config.toml"` 打开。
- macOS 和 Linux 默认位置为 `~/.codex/config.toml`。
- 设置了 `CODEX_HOME` 时，打开该目录中的 `config.toml`。VS Code 里也可以用 Codex 面板右上角齿轮打开配置文件。

若目录或文件不存在，可先手动创建。服务商配置写在用户配置里，项目目录下的 `.codex/config.toml` 无法覆盖这些服务商字段。

## 第 5 步：写入 MaoLao API 配置 {#provider}

将 `<模型ID>` 替换为对当前令牌开放的完整模型 ID。前两行是顶层设置，放在第一个 `[表名]` 之前。文件中已有同名项或 `[model_providers.maolao]` 时更新原项，重复声明会导致 TOML 解析失败。

```toml
model_provider = "maolao"
model = "<模型ID>"

[model_providers.maolao]
name = "MaoLao API"
base_url = "https://api.maolaoapi.cc/v1"
env_key = "MAOLAO_API_KEY"
wire_api = "responses"
```

### 每一行是什么意思

<div class="ml-field-table">
  <div class="ml-field-row">
    <div>model_provider</div>
    <div>填写 <code>maolao</code>。</div>
    <div>必须和下面配置段的名称一致。</div>
  </div>
  <div class="ml-field-row">
    <div>model</div>
    <div>填写 MaoLao API 控制台的完整模型 ID。</div>
    <div>不要自行猜模型名，也不要只写简称。</div>
  </div>
  <div class="ml-field-row">
    <div>base_url</div>
    <div><code>https://api.maolaoapi.cc/v1</code></div>
    <div>只写到 <code>/v1</code>，不要再加 <code>/responses</code>。</div>
  </div>
  <div class="ml-field-row">
    <div>env_key</div>
    <div><code>MAOLAO_API_KEY</code></div>
    <div>这是环境变量名称，真正的 Key 不写在配置文件里。</div>
  </div>
  <div class="ml-field-row">
    <div>wire_api</div>
    <div><code>responses</code></div>
    <div>Codex CLI 使用 Responses API 协议。</div>
  </div>
</div>

::: tip
配置中的 `base_url` 不要写成 `https://api.maolaoapi.cc/v1/responses`。Codex CLI 会根据 `wire_api = "responses"` 自动拼接接口路径。
:::

## 第 6 步：启动并测试

### 1. 进入一个项目文件夹

在刚才设置密钥的终端里进入一个熟悉的小项目。若要用 `codex exec` 做一次性测试，选择已有的 Git 仓库。

### 2. 启动 Codex CLI

```powershell
codex
```

第一次测试时输入一条简单指令：

```text
只回复 OK
```

收到回复后，打开 [使用日志](https://maolaoapi.com/console/log)，用令牌名称、模型和时间核对这次请求。回复里的文字本身无法证明实际选择了哪个供应商。

### 3. 直接执行一次性任务

也可以使用 `exec` 模式：

```powershell
codex exec "请查看当前目录，并告诉我有哪些文件"
```

建议先使用小项目测试，再让 Codex 修改正式项目文件。

## 官方登录和 MaoLao 配置不要混用

Codex CLI 官方登录命令是：

```powershell
codex login
```

它用于登录 OpenAI 官方账号。如果你使用的是 MaoLao API 自定义服务商配置，重点是 `MAOLAO_API_KEY` 和 `config.toml`，不需要把 MaoLao Key 当成 OpenAI 网页登录密码。

如果你想使用 OpenAI 官方服务，就按官方文档执行 `codex login`；如果你想使用 MaoLao API，就按本页的自定义服务商配置执行。两套方式不要同时混着排查。

## 常见问题

### `codex` 不是命令

重新打开 PowerShell，然后再次检查：

```powershell
codex --version
```

仍然找不到时，重新执行：

```powershell
npm install -g @openai/codex
```

### 提示没有读取到 API Key

依次检查：

1. 临时设置时是否从同一终端启动，持久保存后是否重启过应用。
2. 环境变量名称是否完全写成 `MAOLAO_API_KEY`。
3. `config.toml` 中的 `env_key` 是否也是 `MAOLAO_API_KEY`。
4. Key 是否已过期、被删除或额度不足。

### 返回模型不存在

不要直接照抄其他教程的模型名。进入 MaoLao API 控制台，复制当前账号分组可以使用的完整模型 ID，并替换：

```toml
model = "<模型ID>"
```

### 返回认证失败

重点检查：

```text
base_url = https://api.maolaoapi.cc/v1
env_key = MAOLAO_API_KEY
```

不要在 Base URL 后面重复添加 `/responses`，也不要把 Key 写进引号以外的其他字符。

### 经常出现 `Reconnect` 或 `Reconnecting` {#reconnect}

先核对请求是否到达 `/v1/responses`，并检查错误码、模型权限和网络稳定性。如果当前网络需要代理，确认代理软件正在运行，再在启动 Codex 的 PowerShell 中设置代理：

```powershell
$env:HTTP_PROXY = "http://127.0.0.1:你的HTTP或Mixed端口"
$env:HTTPS_PROXY = "http://127.0.0.1:你的HTTP或Mixed端口"
```

例如端口是 `7897`：

```powershell
$env:HTTP_PROXY = "http://127.0.0.1:7897"
$env:HTTPS_PROXY = "http://127.0.0.1:7897"
```

端口必须以你的代理软件实际显示为准，不要直接照抄 `7897`。设置后重新运行：

```powershell
codex
```

## 安全检查清单

<div class="ml-checklist">

- 已安装并能运行 `codex --version`。
- 已创建专用的 MaoLao API Key。
- 启动 Codex 的进程可以读取 `MAOLAO_API_KEY`，项目文件中没有明文 Key。
- `model_provider` 与 `[model_providers.maolao]` 名称一致。
- `base_url` 以 `/v1` 结尾，没有重复添加接口路径。
- `wire_api` 写成 `responses`。
- `model` 使用 MaoLao API 控制台中的完整模型 ID。
- 已在小项目中完成首次测试。

</div>

## 官方资料

- [Codex CLI 官方文档](https://developers.openai.com/codex/cli/)
- [Codex 基础配置](https://developers.openai.com/codex/config-basic)
- [Codex 高级配置](https://developers.openai.com/codex/config-advanced)
- [Codex 配置参考](https://developers.openai.com/codex/config-reference)
