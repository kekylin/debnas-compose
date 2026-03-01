# HomeAssistant

HomeAssistant 是家庭自动化平台，用于统一接入和管理智能家居设备。

## 文件说明

- `compose.yaml`：服务编排文件，仅保留结构配置与必要变量引用。
- `.env.example`：环境变量示例模板，复制为 `.env` 后按注释修改。

## 快速使用

```bash
cp .env.example .env
# 根据注释修改 .env
docker compose up -d
```

## 注意事项

- 部署前请确认 `HOMEASSISTANT_CONFIG_DIR` 路径可读写。
- 当前配置使用 `network_mode: host` 与 `privileged: true`，请按你的安全策略评估后再使用。
