# Portainer

Portainer 是 Docker 可视化管理平台，用于查看、部署和维护容器服务。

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

- 请确认 `PORTAINER_DATA_DIR` 路径可读写，避免数据无法持久化。
- 当前配置挂载了 `/var/run/docker.sock`，Portainer 可直接控制宿主机 Docker，请注意权限边界。
