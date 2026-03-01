# Transmission

Transmission 是轻量级 BT 下载服务，支持 Web 管理界面与多目录挂载。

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

- 部署前必须修改 `TRANSMISSION_PASSWORD`，避免默认弱口令。
- 当前配置使用 `network_mode: host`，请确认宿主机相关端口无冲突。
- 请按实际存储结构修改下载目录路径变量。
