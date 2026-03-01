# IYUUPlus-Dev

IYUUPlus-Dev 是 IYUU 相关自动化整理与辅种工具的开发版容器。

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

- 请根据实际目录结构修改所有挂载路径变量，尤其是种子与备份目录。
- 若宿主机端口冲突，请修改 `IYUUPLUS_DEV_PORT`。
