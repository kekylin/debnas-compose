# Nginx UI

Nginx UI 是 Nginx 配置管理界面，可用于可视化维护站点与证书配置。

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

- 当前配置使用 `network_mode: host`，请确保宿主机 Nginx 相关端口未冲突。
- 请确认 `NGINX_UI_NGINX_DIR`、`NGINX_UI_DATA_DIR`、`NGINX_UI_LOGS_DIR`、`NGINX_UI_WWW_DIR` 路径存在且权限正确。
