# Dockge

Dockge 是轻量化的 Docker Compose 管理面板，用于可视化管理容器编排栈。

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

- 若端口冲突，请修改 `.env` 中的 `DOCKGE_PORT`。
- `DOCKGE_STACKS_HOST_DIR` 用于存放你管理的各个 Compose 项目，请确认目录可读写。
- 当前配置挂载了 `/var/run/docker.sock`，Dockge 将可直接控制宿主机 Docker，请注意安全边界。
