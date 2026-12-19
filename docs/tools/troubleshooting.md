# 工具接入常见问题排查

## 先看请求送到了哪里 {#path}

在客户端查看请求预览或脱敏后的报错，核对主机名、路径和模型 ID。只需比较路径，分享时隐藏 Key、请求头、查询参数和导入链接。

| 工具或协议 | 预期请求路径 | 容易填错的地方 |
| --- | --- | --- |
| OpenAI Chat Completions | `/v1/chat/completions` | API 主机可能自动补 `/v1`，看 [填写速查](/tools/#base-url) |
| [Codex](/tools/codex-cli#provider) | `/v1/responses` | `base_url` 填到 `/v1`，避免重复 `/responses` |
| [Claude Code](/tools/claude-code#connect) | `/v1/messages` | `ANTHROPIC_BASE_URL` 填根地址 |
| [Gemini CLI](/tools/gemini-cli#base-url) | `/v1beta/models/模型ID:streamGenerateContent` 或 `:generateContent` | 核对线路是否支持原生协议 |

- **看到 `/v1/v1/`**：软件已经自动添加了版本号，删去输入框最后一段 `/v1`。
- **看到 `/responses/responses` 等重复路径**：把输入框改成基础地址，保留一次版本号。若打开了「完整 URL」开关，按工具说明填到具体操作路径。
- **响应是一段网页**：确认使用 API 入口，检查是否把控制台页面、文档域名或登录地址当成 API 地址。

## 按现象定位 {#symptoms}

1. **拉取模型成功，发消息失败**。`GET /v1/models`、`POST /v1/chat/completions` 和 `POST /v1/responses` 是不同请求。核对当前模型支持的接口、令牌分组和模型限制，先试一条纯文本消息。
2. **有回复，使用日志里找不到记录**。刷新 [使用日志](https://maolaoapi.com/console/log)，核对账号、时间范围和令牌名称。检查新会话是否选中了原来的服务商，或配置工具只保存了条目，尚未启用。
3. **终端能用，编辑器或后台服务报缺少 Key**。检查实际发起请求的进程。临时变量只传给之后启动的子进程。远程开发、容器或网关使用它们自己运行环境里的配置。
4. **聊天成功，执行任务失败**。检查工具调用、图片输入、上下文长度和子任务模型。先关闭附加功能，只恢复一项复试，定位具体失败环节。

## 状态码含义

| 状态码 | 优先检查 |
| --- | --- |
| 400 | 请求格式、模型支持的字段、工具或输入类型及具体报错 |
| 401 | Key 是否完整、有效。客户端密钥框只填 Key 本身，避免重复加 `Bearer` |
| 403 | 令牌分组、可用模型、IP 限制和工具权限，参见 [Hermes / OpenClaw 排查](/tools/hermes-openclaw-403) |
| 404 | 核对上面的路径。若报模型不存在，再核对完整 ID 和分组 |
| 429 | 查看报错中的频率、并发或额度提示。暂时停止自动重试，按提示等待或检查额度 |
| 5xx | 记录出错时间、模型、状态码和请求 ID，再检查同协议的其他可用模型 |

## 最小定位方法

保留同一枚 Key、模型和协议，只改变一个条件。OpenAI Chat 可参考 [最小请求](/tools/openai-compatible)，其他协议优先使用对应教程的验证步骤。对比主备线路时，只替换主机名，并先确认备用入口支持该协议。

## Gemini 生图报 400：不支持 quality 档位

`gemini-3-pro-image-preview` 和 `gemini-3.1-flash-image` 不支持 `quality` 档位。如果出现以下错误：

```text
status_code=400, Gemini 不支持 quality 档位，请通过 size 选择分辨率
```

删除请求中的 `quality` 字段，通过 `size` 选择分辨率后重新提交。客户端自动附加的质量档位也需要关闭，不要尝试把 `quality` 改成另一个档位。

请求示例和异步任务错误处理见 [异步生图任务](/images-tasks)。

## Codex 频繁 Reconnect

先确认所选模型支持 Responses，检查日志中的 `401`、`403`、`429` 和请求路径。若只有长连接中断，再检查系统网络、代理端口和客户端实际读取的环境变量。需要代理的用户可查看 [Codex CLI 连接排查](/tools/codex-cli#reconnect)。
