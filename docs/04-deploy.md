# 部署步骤

按这个顺序来，每一步都给验证命令。所有占位符按自己的环境替换。

## 0. 前置

一台 Ubuntu 22.04 的云服务器（2核4G 够用），安全组放行 80、30030、9090。装好 Docker 和 docker-compose v1：

```bash
# 国内别用官方一键脚本，直接从 Ubuntu 源装
apt update && apt install -y docker.io docker-compose

# 验证版本
docker --version
docker-compose --version
```

如果拉镜像超时，配一下 `/etc/docker/daemon.json` 的 registry-mirrors，指向可用的国内镜像源，然后 `systemctl restart docker`。

## 1. 准备环境变量

```bash
cd cloud-native-ops-lab
cp .env.example .env
# 编辑 .env，把 <...> 全换成自己的值
```

`configs/blog/my.cnf` 里 exporter 的账号密码也要按 `.env` 里的值同步改一下。

## 2. 先建监控网络

博客栈的 exporter 要同时接入业务网和监控网，所以监控网络要先建好：

```bash
docker network create net-monitor_net-monitor
```

## 3. 部署监控栈

```bash
cd configs/monitor
mkdir -p data/prometheus data/grafana
chown -R 65534:65534 data/prometheus
chown -R 472:472 data/grafana

docker-compose up -d

# 验证
curl http://127.0.0.1:30030/login     # 应返回 200
curl http://127.0.0.1:9090/-/ready    # 应返回 OK
curl http://127.0.0.1:9100/metrics    # Node Exporter 指标
```

## 4. 部署博客栈

```bash
cd ../blog
docker-compose up -d

# 验证
curl http://127.0.0.1/   # 应返回 WordPress 安装页
```

第一次访问 `/` 会跳到 WordPress 安装向导，按提示填站点标题和管理员账号即可。

## 5. 验证数据库监控

```bash
# 从 Prometheus 容器内部测试能否抓到 exporter
docker exec net-prometheus \
  wget -qO- --timeout=8 http://blog-mysqld-exporter:9104/metrics

# 看 Prometheus 的 target 状态
curl -s http://127.0.0.1:9090/api/v1/targets | \
  python3 -c "import json,sys; d=json.load(sys.stdin); [print(t['labels']['job'], t['health']) for t in d['data']['activeTargets']]"
```

三个 job（prometheus / node_exporter / mysqld_exporter）都应该是 `up`。

## 6. 打开 Grafana

```bash
curl http://127.0.0.1:30030/login
```

浏览器访问 `http://<ECS_IP>:30030`，账号 `admin`，密码是 `.env` 里设的 `GRAFANA_ADMIN_PASSWORD`。 provisioning 会自动加载 Host Overview 和 MariaDB Overview 两个面板。

## 常见问题

- **浏览器打不开但本机 curl 正常**：安全组没放行端口。超时是丢包，拒绝是服务没起，先分清。
- **WordPress 500**：查 PHP 日志里的 `getaddrinfo` 错误，多半是容器不在同一网络，服务名解析不到。
- **exporter 一直 Restarting**：0.16.0 用 `.my.cnf`，别用 `DATA_SOURCE_NAME` 环境变量。
- **面板 404**：provisioning 每 10 秒扫一次，`docker-compose restart grafana` 可立即加载。

更详细的踩坑过程见 `docs/02-troubleshooting.md`。
