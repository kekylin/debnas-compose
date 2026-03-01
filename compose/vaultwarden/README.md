# Vaultwarden

Vaultwarden 是轻量级 Bitwarden 兼容服务，支持密码库自托管与邮件通知能力。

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

- 部署前必须修改 `VAULTWARDEN_DOMAIN` 与 SMTP 相关变量，否则邮件与链接可能异常。
- 请确保 `VAULTWARDEN_DATA_DIR` 可读写以保证数据持久化。
- 若端口冲突，请修改 `VAULTWARDEN_PORT`。
