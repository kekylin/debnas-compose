# Homepage

Homepage 是一个自托管仪表盘服务，用于聚合与展示你的应用链接、状态与小组件信息。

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

- 首次部署前请务必修改 `HOMEPAGE_ALLOWED_HOSTS`，否则访问会被主机名校验拦截。
- 若宿主机 `3000` 端口被占用，请修改 `.env` 中的 `HOMEPAGE_PORT`。
- `PUID/PGID` 采用固定值 `1001`；如你的系统权限模型不同，请直接修改 `compose.yaml`。
- 当前配置挂载了 `/var/run/docker.sock`（只读），可用于容器信息集成，请按你的安全策略决定是否保留。
