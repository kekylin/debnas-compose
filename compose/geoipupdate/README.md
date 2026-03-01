# GeoIPUpdate

GeoIPUpdate 用于定时下载并更新 MaxMind GeoLite 数据库文件。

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

- 部署前必须填写 `GEOIPUPDATE_ACCOUNT_ID` 和 `GEOIPUPDATE_LICENSE_KEY`。
- 请确认 `GEOIPUPDATE_DATA_DIR` 有写入权限，避免数据库下载失败。
