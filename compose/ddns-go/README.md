# DDNS-Go

DDNS-Go 用于自动更新域名解析记录，常见于家庭宽带动态公网 IP 场景。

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

- 当前配置使用 `network_mode: host`，服务端口将直接使用宿主机网络。
- 请确认 `DDNS_GO_DATA_DIR` 对应目录可读写，否则配置无法持久化。
