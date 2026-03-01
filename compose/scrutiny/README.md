# Scrutiny

Scrutiny 用于监控磁盘 SMART 状态并提供健康告警与可视化面板。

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

- 部署前请按实际磁盘设备修改 `SCRUTINY_DEVICE_1` 到 `SCRUTINY_DEVICE_4`。
- 若设备数量与模板不一致，请直接调整 `compose.yaml` 的 `devices` 列表。
- 若端口冲突，请修改 `SCRUTINY_WEB_PORT` 与 `SCRUTINY_INFLUXDB_PORT`。
