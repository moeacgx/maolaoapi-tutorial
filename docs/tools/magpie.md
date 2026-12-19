# magpie

如果常在 Codex、Claude Code 和 OpenCode 之间切换，可以在 magpie 里添加 MaoLao API，再给每个工具分别指定模型。magpie 在本机运行网关，模型请求由它转发到你配置的供应商。

## 添加 MaoLao API

1. 在电脑上 [安装 magpie](https://usemagpie.ai/zh/)，准备好 [专用 API Key](https://maolaoapi.com/console/token) 和需要使用的模型 ID。
2. 打开「供应商 → 添加供应商 → 自定义」，名称填 `MaoLao API`，在密钥栏粘贴 Key。
3. 按下面的表填写当前分组支持的接口。先配一种，确认能对话后再按需添加其他接口。

| magpie 中的输入框 | 填写示例 | 适用情况 |
| --- | --- | --- |
| OpenAI 兼容 | `https://api.maolaoapi.cc/v1` | 支持 Chat Completions 的模型 |
| Responses（版本提供独立地址时） | `https://api.maolaoapi.cc/v1` | Codex 使用的原生 Responses 接口 |
| Anthropic 兼容 | `https://api.maolaoapi.cc` | Claude Code 使用的 Messages 接口 |

保存后展开供应商，检查模型列表，启用要使用的完整模型 ID。可以先点「测试」，再去应用里发送实际消息。不同 Key 对应不同分组时，给每组配置起容易区分的名称。

## 为工具指定模型

1. 打开「Agent」，先选一个已经安装的工具，例如 Codex。
2. 点该行的模型，从 **MaoLao API** 分组里选择需要的模型。Claude Code 若设置了其他模型档位，也要确认它们在令牌允许范围内。
3. 保持 magpie 的本地网关运行，重开目标工具。Codex 桌面端需要完整退出后再启动。新建会话，发送「只回复 OK」。
4. 在 magpie 查看此次请求选择的供应商，在 [MaoLao API 使用日志](https://maolaoapi.com/console/log) 核对时间和实际模型。确认后再为其他工具选模型。

## 常见问题

- **工具里出现 `127.0.0.1`**：这是工具连接本机 magpie 的地址。MaoLao API 的远程地址填在 magpie 的供应商设置里。若连接被拒绝，检查本机网关是否运行。
- **已保存但仍使用旧模型**：确认已为目标 Agent 选择模型，并新开会话。使用 CC Switch 时，避免两个工具同时改写同一客户端的配置。
- **模型列表中没有目标模型**：确认令牌分组、模型 ID 和供应商下的启用状态。若模型只提供 Responses，核对是否选择了相应的协议。
- **想恢复原来的连接**：在 Agent 页给该工具选回之前使用的模型或自带配置，重启后再核对。

[magpie 官方使用说明](https://usemagpie.ai/docs/zh/) · [Codex 的模型配置](https://usemagpie.ai/docs/zh/codex-models)
