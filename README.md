# TVBox 私有化部署

整合 IPTV 直播源测速、自动更新的一键部署方案。

## 包含项目

- [iptv-fetcher](https://github.com/yao1987825/iptv-fetcher) - 自动获取 IPTV 直播源
- [iptv-speedtest](https://github.com/yao1987825/iptv-speedtest) - 直播源测速清洗
- [tvbox](https://github.com/yao1987825/tvbox) - TVBox 配置自动更新

## 架构

```
GitHub 直播源 → iptv_fetcher → iptv.m3u
                                    ↓
                              iptv_speedtest (测速)
                                    ↓
                              tvbox.m3u (有效源)
                                    ↓
                              tvbox 配置更新
                                    ↓
                              Nginx (HTTP 服务)
```

## 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/yao1987825/tvbox-deploy.git
cd tvbox-deploy
```

### 2. 配置

```bash
# 复制配置示例
cp .env.example .env

# 编辑配置
nano .env
```

### 3. 启动所有服务

```bash
docker compose up -d
```

## 配置说明

| 变量 | 默认值 | 说明 |
|------|--------|------|
| DATA_DIR | /mnt/mmcblk2p4/docker/iptv-speedtest/data | 数据目录 |
| FETCH_INTERVAL | 3600 | 直播源获取间隔（秒） |
| TEST_INTERVAL | 180 | 测速间隔（秒） |
| HTTP_PORT | 5353 | HTTP 服务端口 |

## 服务访问

- 主配置: http://your-server:5353/myiptv.json
- 直播源: http://your-server:5353/tvbox.m3u
- 点播源: http://your-server:5353/0821.json

## 手动命令

```bash
# 查看服务状态
docker ps

# 查看日志
docker logs -f iptv_fetcher
docker logs -f iptv_speedtest
docker logs -f iptv_nginx

# 手动更新 TVBox 配置
docker exec iptv_speedtest python3 /app/scripts/speedtest_v2.py

# 手动获取直播源
docker restart iptv_fetcher
```

## 目录结构

```
tvbox-deploy/
├── docker-compose.yml     # 主配置
├── .env.example          # 环境变量示例
├── README.md             # 本文档
└── data/                 # 数据目录（运行时创建）
    ├── iptv.m3u         # 原始直播源
    ├── tvbox.m3u        # 测速后的有效源
    ├── myiptv.json      # TVBox 主配置
    └── ...
```

## 相关仓库

- [iptv-fetcher](https://github.com/yao1987825/iptv-fetcher) - IPTV 直播源获取
- [iptv-speedtest](https://github.com/yao1987825/iptv-speedtest) - IPTV 测速清洗
- [tvbox](https://github.com/yao1987825/tvbox) - TVBox 配置
