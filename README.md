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
                              TVBox 配置更新 (定时任务)
                                    ↓
                              Nginx (HTTP 服务:5353)
```

## 部署示例（以我的服务器为例）

### 服务器配置

- **IP**: 10.10.10.130
- **用户**: root
- **数据目录**: `/mnt/mmcblk2p4/docker/iptv-speedtest/data`
- **HTTP 端口**: 5353

### 1. 创建目录结构

```bash
# SSH 连接到服务器
ssh root@10.10.10.130

# 创建项目目录
mkdir -p /mnt/mmcblk2p4/docker/iptv-speedtest/{data,nginx,scripts}

# 克隆部署配置
cd /mnt/mmcblk2p4/docker/iptv-speedtest
git clone https://github.com/yao1987825/tvbox-deploy.git temp
cp -r temp/* ./
rm -rf temp
```

### 2. 配置 Nginx

```bash
# 复制 Nginx 配置
cp nginx/default.conf /mnt/mmcblk2p4/docker/iptv-speedtest/nginx/
```

### 3. 启动容器

```bash
# 创建数据目录（如果不存在）
mkdir -p /mnt/mmcblk2p4/docker/iptv-speedtest/data

# 启动 Nginx
docker run -d \
  --name iptv_nginx \
  --network host \
  -v /mnt/mmcblk2p4/docker/iptv-speedtest/data:/data:ro \
  -v /mnt/mmcblk2p4/docker/iptv-speedtest/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro \
  --restart unless-stopped \
  nginx:alpine

# 启动直播源获取容器
docker run -d \
  --name iptv_fetcher \
  --network host \
  -v /mnt/mmcblk2p4/docker/iptv-speedtest/data:/data \
  curlimages/curl:latest \
  sh -c 'while true; do curl -fsSL "https://gh-proxy.com/https://raw.githubusercontent.com/yaojiwei520/IPTV/refs/heads/main/iptv.m3u" -o /data/iptv.m3u.tmp && mv /data/iptv.m3u.tmp /data/iptv.m3u && echo "$(date -Iseconds) updated"; sleep 3600; done'

# 启动测速容器（需要先构建或拉取 iptv-speedtest 镜像）
docker run -d \
  --name iptv_speedtest \
  --network host \
  -v /mnt/mmcblk2p4/docker/iptv-speedtest/data:/data \
  -v /mnt/mmcblk2p4/docker/iptv-speedtest/scripts:/app/scripts \
  --restart unless-stopped \
  iptv-speedtest:latest
```

### 4. 配置 TVBox 自动更新定时任务

```bash
# 添加定时任务，每天早上 6 点自动更新 TVBox 配置
crontab -e

# 添加以下行：
0 6 * * * /mnt/mmcblk2p4/docker/iptv-speedtest/data/update_tvbox.sh >> /mnt/mmcblk2p4/docker/iptv-speedtest/data/update.log 2>&1
```

### 5. 验证服务

```bash
# 查看容器状态
docker ps

# 测试访问
curl http://10.10.10.130:5353/myiptv.json
curl http://10.10.10.130:5353/tvbox.m3u
```

## 服务说明

### iptv_fetcher
- **功能**: 每小时从 GitHub 获取最新直播源
- **镜像**: `curlimages/curl:latest`
- **数据**: `/data/iptv.m3u`
- **间隔**: 3600 秒（1小时）

### iptv_speedtest
- **功能**: 每 3 分钟测速所有频道，生成有效源
- **镜像**: `iptv-speedtest:latest`
- **数据**: 
  - 输入: `/data/iptv.m3u`
  - 输出: `/data/tv.m3u`, `/data/tvbox.m3u`
- **脚本**: `/app/scripts/speedtest_v2.py`

### iptv_nginx
- **功能**: 提供 HTTP 文件服务
- **镜像**: `nginx:alpine`
- **端口**: 5353

## 配置说明

### 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| DATA_DIR | /mnt/mmcblk2p4/docker/iptv-speedtest/data | 数据目录 |
| FETCH_INTERVAL | 3600 | 直播源获取间隔（秒） |
| TEST_INTERVAL | 180 | 测速间隔（秒） |
| SOURCE_URL | https://gh-proxy.com/... | 直播源地址 |

### 常用直播源

```bash
# fanmingming/live
-e SOURCE_URL="https://gh-proxy.com/https://raw.githubusercontent.com/fanmingming/live/main/tv/m3u/index.m3u"

# yaojiwei520/IPTV
-e SOURCE_URL="https://gh-proxy.com/https://raw.githubusercontent.com/yaojiwei520/IPTV/refs/heads/main/iptv.m3u"
```

## 服务访问

| 地址 | 说明 |
|------|------|
| http://10.10.10.130:5353/myiptv.json | TVBox 主配置 |
| http://10.10.10.130:5353/tvbox.m3u | 测速后的直播源 |
| http://10.10.10.130:5353/iptv.m3u | 原始直播源 |
| http://10.10.10.130:5353/0821.json | 点播源 |
| http://10.10.10.130:5353/ | 文件目录浏览 |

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

# 查看更新日志
cat /mnt/mmcblk2p4/docker/iptv-speedtest/data/update.log

# 实时查看更新过程
tail -f /mnt/mmcblk2p4/docker/iptv-speedtest/data/update.log
```

## 数据目录结构

```
/mnt/mmcblk2p4/docker/iptv-speedtest/
├── data/
│   ├── myiptv.json          # TVBox 主配置（自动生成）
│   ├── 0821.json            # 点播源（自动下载）
│   ├── fty.json             # FTY 源（自动下载）
│   ├── tvbox.m3u            # 测速后的有效直播源
│   ├── tv.m3u               # 测速后的直播源
│   ├── iptv.m3u             # 原始直播源
│   ├── fan.txt              # 爬虫配置
│   ├── jar/                 # 爬虫文件
│   │   ├── spider.jar
│   │   └── fan.txt
│   ├── FTY/                 # FTY 分类配置
│   ├── update_tvbox.sh      # 更新脚本
│   ├── update.log           # 更新日志
│   └── iptv_speedtest.db   # 测速数据库
├── nginx/
│   └── default.conf         # Nginx 配置
└── scripts/
    ├── speedtest_v2.py      # 测速脚本
    └── speedtest_cleaner.py # 清理脚本
```

## 相关仓库

- [tvbox-deploy](https://github.com/yao1987825/tvbox-deploy) - 整合部署
- [iptv-fetcher](https://github.com/yao1987825/iptv-fetcher) - IPTV 直播源获取
- [iptv-speedtest](https://github.com/yao1987825/iptv-speedtest) - IPTV 测速清洗
- [tvbox](https://github.com/yao1987825/tvbox) - TVBox 配置
