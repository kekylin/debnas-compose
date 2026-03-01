# qBittorrent

qBittorrent 是常用的 BT 下载客户端，支持 WebUI 远程管理。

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

- 当前配置使用 `network_mode: host`，请确认 `QBITTORRENT_WEBUI_PORT` 在宿主机未被占用。
- 请按实际存储结构修改下载目录挂载路径变量。
