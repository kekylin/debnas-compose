# CookieCloud

CookieCloud 用于在不同设备间同步浏览器 Cookie，便于与其他服务进行授权集成。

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

- 若宿主机端口冲突，请修改 `.env` 中的 `COOKIECLOUD_PORT`。
- 请结合反向代理或访问控制机制，避免服务暴露在不受信任网络中。
