# Watchtower

Watchtower 用于自动检测并更新运行中的容器镜像，也可配置为仅监测不自动更新。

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

- 当前配置为 `--monitor-only`，仅检测更新不自动升级容器。
- 请确保 `WATCHTOWER_EMAIL_PASSWORD` 填写的是 SMTP 授权码而非邮箱登录密码。
- `WATCHTOWER_CONTAINERS` 支持空格分隔多个容器名，按需填写监控范围。
