# Navidrome

Navidrome 是轻量级自托管音乐服务器，支持通过 Web 与移动端访问本地音乐库。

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

- 请确认 `NAVIDROME_MUSIC_DIR` 指向真实音乐目录并具备读取权限。
- 若端口冲突，请修改 `NAVIDROME_PORT`。
