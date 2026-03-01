# Filebrowser

Filebrowser 是一个轻量级网页文件管理器，可通过浏览器管理宿主机挂载目录中的文件。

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

- `FILEBROWSER_ROOT_DIR` 决定可浏览的宿主机目录范围，请按最小权限原则设置。
- 若端口冲突，请修改 `.env` 中的 `FILEBROWSER_PORT`。
- 当前 `PUID/PGID` 固定为 `0`，如需以非 root 身份运行，请直接修改 `compose.yaml`。
