# OpenClaw

以 OpenAI Chat Completions 为例，给 OpenClaw 添加一个名为 `maolao` 的供应商。先从 [令牌页](https://maolaoapi.com/console/token) 创建专用 Key，选择当前分组支持聊天和工具调用的模型，复制完整模型 ID。

## 找到正在使用的配置文件

按 [OpenClaw 官方文档](https://docs.openclaw.ai/start/getting-started) 安装后，在运行网关的设备上执行下面的命令。默认配置文件是 `~/.openclaw/openclaw.json`，多实例或容器部署以输出为准。

```bash
openclaw config file
```

## 保存密钥

在运行网关的用户目录中打开 `~/.openclaw/.env`，添加下面一行，把等号右边替换成自己的 Key。若指定了 `OPENCLAW_STATE_DIR`，请使用该目录的 `.env`。容器也可通过部署时的环境变量传入同名值。

```ini
MAOLAO_API_KEY=YOUR_API_KEY
```

该文件只保存在运行网关的设备上。只在个人电脑终端设置变量，远程网关读不到它。[OpenClaw 环境变量说明](https://docs.openclaw.ai/help/environment)

## 添加供应商和模型

将两处 `YOUR_MODEL_ID` 都换成同一个模型 ID。已有配置时，合并 `models.providers.maolao` 和 `agents.defaults.model.primary` 两项，保留原有的其他供应商、消息渠道和网关设置。

```json
{
  "models": {
    "providers": {
      "maolao": {
        "baseUrl": "https://api.maolaoapi.cc/v1",
        "apiKey": "${MAOLAO_API_KEY}",
        "api": "openai-completions",
        "models": [
          { "id": "YOUR_MODEL_ID", "name": "MaoLao API" }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": { "primary": "maolao/YOUR_MODEL_ID" }
    }
  }
}
```

- `apiKey` 引用上一步的环境变量，保留示例中的美元符号和花括号。
- `id` 填发给 MaoLao API 的模型 ID。`primary` 在它前面加本地供应商名 `maolao/`，模型 ID 本身含有的斜杠也要保留。
- 若设置了模型允许列表，检查 `agents.defaults.modelPolicy.allow` 和对应智能体的 `modelPolicy.allow` 是否允许 `maolao/YOUR_MODEL_ID`。旧版的 `agents.defaults.models` 可能也有限制，见 [模型选择规则](https://docs.openclaw.ai/concepts/models)。
- 只想试用时，保留现有默认模型，在新会话中用 `/model maolao/YOUR_MODEL_ID` 切换。

## 验证配置

```bash
openclaw config validate
openclaw models status
```

先确认配置有效。若设置了默认模型，检查状态中的默认项是否为 `maolao/` 开头。按原来的运行方式重启网关以加载新环境变量，新开会话发送「只回复 OK」，到 [使用日志](https://maolaoapi.com/console/log) 核对令牌和模型。

## 常见问题

| 现象 | 先检查哪里 |
| --- | --- |
| 找不到 `MAOLAO_API_KEY` | 网关进程的用户、状态目录和容器环境，确认它能读到变量 |
| `Model not allowed` | 检查允许列表和当前智能体单独指定的模型 |
| 文字能回复，工具调用失败 | 检查模型和分组是否支持工具调用，再看工具权限和错误详情 |
| `404` | `baseUrl` 只填到 `/v1`，`openai-completions` 会追加 `/chat/completions` |
| `403` | 按 [Hermes / OpenClaw 排查](/tools/hermes-openclaw-403) 检查令牌权限和请求路径 |

[自定义供应商配置](https://docs.openclaw.ai/concepts/model-providers/custom-providers) · [模型检查命令](https://docs.openclaw.ai/cli/models)
