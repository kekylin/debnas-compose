# Syncthing

## 简介

Syncthing 是一个开源的连续文件同步工具，支持跨设备的实时文件同步。提供网页管理界面和命令行工具。

## 文件说明

- `compose.yaml` - Docker Compose 服务定义
- `.env.example` - 环境变量示例文件（已脱敏）

## 快速开始

1. 复制示例配置文件：
```bash
cp .env.example .env
```

2. 根据实际需求修改 `.env` 文件中的参数（特别是 `ST_SYNC_DIR` 路径）

3. 启动服务：
```bash
docker compose up -d
```

## 注意事项

- **访问地址**：http://localhost:8384
- **权限**：PUID/PGID 默认为 1000，需要确保目录权限正确
- **同步目录**：`ST_SYNC_DIR` 必须存在且有适当的读写权限
- **网络模式**：使用 `host` 网络模式，确保宿主机已开放相关端口
- **健康检查**：通过 HTTP 健康检查监控服务状态

## 配置修改

如需调整以下参数，请修改 `compose.yaml`：

- `PUID/PGID` - 容器运行用户 UID/GID（默认 1000）
- `hostname` - 主机名（默认 my-syncthing）
- `network_mode` - 网络模式（默认 host）

## 多目录同步配置

### 基础配置（单个数据目录）

仅同步 Syncthing 配置和数据：

```bash
# .env 中保留默认配置
ST_SYNC_DIR=/opt/docker/syncthing
docker compose up -d
```

### 添加额外同步目录

如需同步多个宿主机目录，按以下步骤操作：

#### 步骤 1：修改 `.env` 文件

```bash
# 基础目录
ST_SYNC_DIR=/opt/docker/syncthing

# 添加你的同步目录
ST_DIR_1=/path/to/your/documents
```

#### 步骤 2：修改 `compose.yaml` 中的卷映射

取消注释需要的卷：

```yaml
volumes:
  - "${ST_SYNC_DIR}:/var/syncthing"
  - "${ST_DIR_1}:/srv/documents"     # 取消注释这一行
```

#### 步骤 3：重启服务

```bash
docker compose down
docker compose up -d
```

#### 步骤 4：在 Syncthing 网页界面设置同步

1. 访问 http://localhost:8384
2. 在 **添加文件夹** 中：
   - **文件夹路径**：输入容器内路径（如 `/srv/documents`）
   - **文件夹标签**：自定义标识（如 `Documents`）
3. 点击保存，等待初始扫描完成

### 常见场景示例

**场景 1：同步单个目录**

```env
ST_SYNC_DIR=/opt/docker/syncthing
ST_DIR_1=/data/documents   # 目录1：你要同步的目录
```

**场景 2：同步多个目录**

如需同步多个目录，手动添加更多卷映射到 `compose.yaml`：

```yaml
volumes:
  - "${ST_SYNC_DIR}:/var/syncthing"
  - "${ST_DIR_1}:/srv/documents"      # 目录1
  - "${ST_DIR_2}:/data/media"         # 目录2（手动添加到.env）
  - "${ST_DIR_3}:/data/config"        # 目录3（手动添加到.env）
```

对应 `.env` 中配置：

```env
ST_SYNC_DIR=/opt/docker/syncthing
ST_DIR_1=/data/documents
ST_DIR_2=/data/media
ST_DIR_3=/data/config
```

### 权限管理

- 确保所有映射目录路径存在且有正确的读写权限
- 使用以下命令为 UID 1000 用户设置权限：

```bash
sudo chown -R 1000:1000 /data/documents
sudo chmod -R 755 /data/documents
```
