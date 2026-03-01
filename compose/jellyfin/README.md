# Jellyfin

Jellyfin 是一个开源媒体服务器，用于管理和播放本地影视、音乐等媒体内容。

## 文件说明

- `compose.yaml`：Jellyfin 服务编排文件，仅保留结构配置与必要变量引用。
- `.env.example`：环境变量示例模板，复制为 `.env` 后按注释修改（仅保留必要且会随环境变化的变量）。

## 快速使用

```bash
cp .env.example .env
# 根据注释修改 .env
docker compose up -d
```

## 注意事项

- 必须按实际环境修改 `.env` 中的宿主机路径变量，否则容器可能无法正确读写配置和媒体目录。
- 若需启用硬件转码，请确认宿主机存在 `/dev/dri/renderD128`；若设备名不同，请直接修改 `compose.yaml` 中 `devices` 映射。
- 当前配置使用 `network_mode: host`，请确保宿主机上的 Jellyfin 默认端口未被占用。
