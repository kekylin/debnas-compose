# Nginx Proxy Manager

Nginx Proxy Manager 是可视化反向代理管理工具，支持证书申请、域名转发与访问控制。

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

- 部署前必须修改 `NPM_DB_PASSWORD` 和 `NPM_DB_ROOT_PASSWORD`。
- 请确认 `NPM_DATA_DIR`、`NPM_LETSENCRYPT_DIR`、`NPM_DB_DATA_DIR` 路径可读写。
- 若宿主机端口冲突，请按需修改 `NPM_HTTP_PORT`、`NPM_HTTPS_PORT`、`NPM_ADMIN_PORT`、`NPM_DB_PORT`。
