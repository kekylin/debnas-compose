# Chromium

Chromium 是基于 LinuxServer 镜像的浏览器容器，可通过 Web 方式远程访问图形化浏览器环境。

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

- 首次部署前必须修改 `CHROMIUM_PASSWORD`，避免弱口令风险。
- `CHROMIUM_CONFIG_DIR` 与 `CHROMIUM_SOURCES_LIST_FILE` 需指向宿主机真实可访问路径。
- 若端口冲突，请修改 `.env` 中的 `CHROMIUM_PORT_3000` 和 `CHROMIUM_PORT_3001`。
