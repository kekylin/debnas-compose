# MoviePilot-v2

MoviePilot-v2 是媒体资源管理与自动化处理服务，可结合下载与媒体库进行工作流编排。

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

- 部署前必须修改 `MOVIEPILOT_IYUU_SIGN`，并按需修改 `MOVIEPILOT_SUPERUSER`。
- 当前配置使用 `network_mode: host`，请确认 `MOVIEPILOT_NGINX_PORT` 和 `MOVIEPILOT_PORT` 不冲突。
- `/var/run/docker.sock` 已挂载为只读，用于容器联动能力，请按安全策略决定是否保留。
