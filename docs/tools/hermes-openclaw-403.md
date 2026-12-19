# Hermes / OpenClaw 403 代理

Hermes 或 OpenClaw 遇到 `403` 时，常见原因是请求路径、鉴权头、代理规则或上游限制不匹配。

第一次接入请先按 [Hermes Agent 的交互式配置](/tools/agents#hermes) 或 [OpenClaw 的配置文件示例](/tools/openclaw) 操作。以下步骤以 OpenAI Chat Completions 为例。

## 先确认三件事

1. API Key 是否有效。
2. Base URL 是否填 `https://api.maolaoapi.cc/v1` 或备用地址。
3. 客户端发送的接口格式是否和模型支持的端点一致。

## 代理配置建议

如果工具需要代理转发，确保代理没有改掉这些内容：

- `Authorization: Bearer YOUR_API_KEY`
- `Content-Type: application/json`
- 请求路径中的 `/v1`
- 请求体里的 `model`

## 403 排查

| 现象 | 处理 |
| --- | --- |
| 立即 403 | 检查 Key、分组权限、模型是否可用 |
| 代理后 403 | 检查代理是否丢失鉴权头 |
| 某个模型 403 | 换同分组其他模型测试 |
| 某个工具 403 | 用 curl 直接请求同一个模型对比 |

## 最小对比测试

在运行工具的设备上，使用同一枚 Key、模型 ID 和协议执行 [最小请求](/tools/openai-compatible#curl)。OpenClaw 网关在远程运行时，本机测试只能说明本机的网络情况。

- 两边都报 `403`：核对令牌分组、模型权限和 IP 限制，记录报错时间、请求 ID 和脱敏后的错误信息。
- 只有工具报 `403`：确认实际加载的配置、供应商、模型和代理是否与对照请求一致。代理转发时应保留原有路径和鉴权头。
- 文本成功、带工具的请求失败：检查模型是否支持工具调用，先把问题缩小到一个只读工具。
