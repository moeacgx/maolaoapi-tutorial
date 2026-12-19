# Claude Code

Claude Code 通过 Anthropic Messages 接入 MaoLao API。已安装 CC Switch 的用户可以从 [令牌页直接导入](/tools/cc-switch#import)，应用选 **Claude**。手动接入按下面的步骤操作。

## 安装与准备

1. 按 [官方安装说明](https://code.claude.com/docs/zh-CN/setup) 安装 Claude Code，打开新终端，运行 `claude --version` 确认版本。
2. 在 [令牌页](https://maolaoapi.com/console/token) 创建专用 Key，确认分组支持 `/v1/messages` 和工具调用，复制可用的完整模型 ID。

![Claude Code 版本检查示例](/tutorial-shots/claude-code-version-status.png)

## 填写地址、密钥和模型 {#connect}

| 配置项 | 填写内容 |
| --- | --- |
| `ANTHROPIC_BASE_URL` | `https://api.maolaoapi.cc`，Claude Code 会追加 `/v1/messages` |
| `ANTHROPIC_AUTH_TOKEN` | MaoLao API 的 Key 原文，客户端自动添加 `Bearer` |
| `ANTHROPIC_MODEL` | 当前令牌有权使用的完整模型 ID |

在新终端里选择对应的一组命令。按提示输入 Key 时屏幕不会显示明文。示例仅设置当前终端及其子进程的变量，关掉窗口就会失效。若已用其他供应商管理工具，先确认它没有同时设置 `ANTHROPIC_API_KEY` 或覆盖这些变量。

::: code-group

```powershell [Windows PowerShell]
$env:ANTHROPIC_BASE_URL = 'https://api.maolaoapi.cc'
$maoKey = Read-Host 'MaoLao API Key' -AsSecureString
$env:ANTHROPIC_AUTH_TOKEN = [Net.NetworkCredential]::new('', $maoKey).Password
$env:ANTHROPIC_MODEL = Read-Host '完整模型 ID'
claude
```

```bash [macOS / Linux · Bash]
export ANTHROPIC_BASE_URL='https://api.maolaoapi.cc'
read -r -s -p 'MaoLao API Key: ' ANTHROPIC_AUTH_TOKEN
printf '\n'
read -r -p '完整模型 ID: ' ANTHROPIC_MODEL
export ANTHROPIC_AUTH_TOKEN ANTHROPIC_MODEL
claude
```

:::

macOS 默认终端若使用 zsh，可先输入 `bash` 进入 Bash。长期使用可以在 [CC Switch](/tools/cc-switch) 中保存供应商。使用编辑器扩展时还需检查 [VS Code 的进程环境](/tools/vscode#claude-code)。

## 判断请求是否走了 MaoLao API {#verify}

1. 在 Claude Code 内输入 `/status`，核对 API 地址和鉴权来源。用上面的命令启动时，凭证来源应指向 `ANTHROPIC_AUTH_TOKEN`。
2. 输入 `/model` 查看当前选择，发送「只回复 OK」。
3. 在 [使用日志](https://maolaoapi.com/console/log) 中核对时间、令牌名称和实际模型。若只有部分任务失败，检查子任务用到的其他模型是否也在令牌权限内。

::: details 已有 Claude 账号时怎样区分登录和网关连接
`claude auth status` 显示的是客户端认证状态。即使看到下图中的 `loggedIn: true`，也需要通过 `/status` 和使用日志确认本次调用走的是哪条线路。

![Claude Code 账号登录状态示例](/tutorial-shots/claude-code-auth-status.png)
:::

## 常见问题

| 现象 | 处理方法 |
| --- | --- |
| 找不到 `claude` 命令 | 重开终端，运行 `claude --version`。安装异常时运行 `claude doctor` |
| 仍显示原来的服务商 | 检查 `~/.claude/settings.json` 的 `env`、项目设置和切换工具，重开会话后用 `/status` 核对 |
| 返回 `401` | 确认密钥完整、未过期，Token 栏只填 Key 本身。若同时配置两种鉴权方式，保留当前选择的一种 |
| 出现 `/v1/v1/messages` | 把 `ANTHROPIC_BASE_URL` 改回根地址，备用线路为 `https://api.maolaoapi.com` |
| 主模型能回复，某个子任务报模型不可用 | 查看失败时请求的模型 ID，在 CC Switch 的 Claude 模型设置中为对应档位选择可用模型 |

[Claude Code 网关连接说明](https://code.claude.com/docs/en/llm-gateway-connect) · [环境变量参考](https://code.claude.com/docs/en/env-vars)
