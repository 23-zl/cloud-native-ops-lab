# 云原生运维实践平台 · 完整复刻使用说明书

> 这份说明书的目标：让你（或任何一个拿到仓库的人）能**从一台空白云服务器开始，一步一步把整个平台重新搭出来**，并且理解每一步在做什么、为什么这么做、出问题怎么查。
>
> 它不是流水账，而是**按模块组织**的。每个模块是一个独立闭环：**先讲目标 → 再讲原理 → 然后逐步操作（命令逐行注释）→ 怎么验证成功 → 常见坑**。你可以按顺序全部复刻，也可以只挑一个模块单独做。

---

## 目录（先看这里，决定怎么读）

| 模块 | 内容 | 前置依赖 | 对应仓库文件 |
|---|---|---|---|
| **模块 0** | 地基：云服务器、Docker、网络、环境变量 | 无 | `.env.example` |
| **模块 1** | 采集服务：写一个能连 MQTT 的小程序并容器化 | 模块 0 | 附录 A（源码） |
| **模块 2** | 多服务编排：Docker Compose 把 broker + 采集器编排起来 | 模块 1 | 附录 A |
| **模块 3** | 容器编排：k3s 部署、自愈、扩缩容、滚动更新 | 模块 1、2 | `docs/03-k3s-and-etcd.md` |
| **模块 4** | 监控体系：Prometheus + Grafana + Node Exporter | 模块 0 | `configs/monitor/` |
| **模块 5** | 博客平台：LNMP（Nginx + WordPress + MariaDB） | 模块 0 | `configs/blog/` |
| **模块 6** | 数据库监控：mysqld_exporter 接入 Prometheus | 模块 4、5 | `configs/blog/my.cnf` |
| **模块 7** | 高可用：etcd 快照与灾难恢复演练 | 模块 3 | `docs/03-k3s-and-etcd.md` |

**两条复刻路线，按需选：**

- **路线 A（快速看成果，约 1 小时）**：模块 0 → 4 → 5 → 6。搭完浏览器就能看到博客和监控面板，成就感最快。
- **路线 B（完整复刻，含编排与灾备，2–3 天）**：模块 0 → 1 → 2 → 3 → 4 → 5 → 6 → 7。这是项目的全貌，也是面试最能讲的部分。

> 建议第一遍走路线 A 建立整体印象，第二遍走路线 B 深入理解。每个模块末尾都有「验收清单」，逐条打勾才算真复刻成功。

---

## 模块 0：地基 —— 云服务器、Docker、网络、环境变量

### 0.1 这个模块要解决什么

把一台空白的云服务器，准备好能跑 Docker 容器的状态。这是后面所有模块的共同地基，只需做一次。

### 0.2 原理速览

- 所有服务都跑在 **Docker 容器**里，容器之间靠**Docker 网络 + 服务名**互相访问，不靠 IP。
- 云服务器的**安全组**相当于硬件防火墙，端口不放行，外面就是访问不了（本机 curl 通但浏览器超时，基本都是这个原因）。
- 密码、IP 这类会变的值统一放 `.env`，代码和配置里只引用变量，不写明文——这是能开源、能复刻的前提。

### 0.3 操作步骤

**第 1 步：准备一台云服务器**

```
系统：Ubuntu 22.04（本说明书全程以此验证）
规格：2 核 4G 起（监控栈 + 博客栈 + k3s 同时跑，低于这个会 OOM）
```

在云厂商控制台创建后，先记下公网 IP，后面所有 `<ECS_IP>` 都替换成它。

**第 2 步：安全组放行端口**

在控制台的「安全组 → 入站规则」里添加，来源都填 `0.0.0.0/0`：

| 端口 | 用途 | 哪个模块用到 |
|---|---|---|
| 22 | SSH 登录 | 全程 |
| 80 | 博客首页 | 模块 5 |
| 30030 | Grafana 面板 | 模块 4 |
| 9090 | Prometheus | 模块 4 |
| 9093 | 可选，采集器看板 | 模块 1 |

> 只放行需要的端口，别图省事开 `all`。这就是面试里能讲的「最小权限原则」。

**第 3 步：SSH 登录并装 Docker**

```bash
# 用你自己的公钥登录（推荐），<ECS_IP> 换成实际公网 IP
ssh root@<ECS_IP>

# 更新软件源索引（第一次装软件前必做）
apt update

# 从 Ubuntu 官方源安装 Docker 和 docker-compose（v1，本仓库按 v1 写的）
apt install -y docker.io docker-compose

# 启动 Docker 并设为开机自启
systemctl enable --now docker

# 验证：能打印版本号就对了
docker --version
docker-compose --version
```

**第 4 步：配置镜像加速（国内必做）**

国内直连 Docker Hub 会超时。编辑 daemon 配置，换用可用镜像源：

```bash
# 创建/编辑 Docker 守护进程配置文件
mkdir -p /etc/docker
cat > /etc/docker/daemon.json <<'EOF'
{
  "registry-mirrors": ["https://docker.1ms.run", "https://docker.m.daocloud.io"]
}
EOF

# 重启 Docker 让配置生效
systemctl restart docker

# 验证：能看到 Registry Mirrors 那段就对了
docker info | grep -A3 "Registry Mirrors"
```

> 镜像源会失效，如果哪天拉取卡住，换一个可用的地址即可。这是环境配置，不是代码问题。

**第 5 步：克隆仓库并准备环境变量**

```bash
# 克隆仓库（<YOUR_REPO_URL> 换成仓库地址）
git clone <YOUR_REPO_URL> cloud-native-ops-lab
cd cloud-native-ops-lab

# 复制环境变量模板为真正的 .env（这个文件被 .gitignore 忽略，不会泄密）
cp .env.example .env

# 编辑 .env，把 <...> 占位符全部换成自己的值
vim .env
```

`.env` 里要填的值，逐项说明：

| 变量 | 填什么 | 例子 |
|---|---|---|
| `ECS_IP` | 云服务器公网 IP | `123.45.67.89` |
| `GRAFANA_ADMIN_USER` | 保持 `admin` | `admin` |
| `GRAFANA_ADMIN_PASSWORD` | 自己设的强密码 | `MyStr0ng!Pass` |
| `DB_ROOT_PASSWORD` | 数据库 root 密码 | `Root@123456` |
| `DB_NAME` | 保持 `wordpress` | `wordpress` |
| `DB_USER` | 保持 `wpuser` | `wpuser` |
| `DB_PASSWORD` | WordPress 数据库密码 | `Wp@123456` |
| `EXPORTER_USER` | 保持 `exporter` | `exporter` |
| `EXPORTER_PASSWORD` | 监控账号只读密码 | `Exp@123456` |

**第 6 步：加交换内存（swap，很关键）**

2G 内存的机器跑全套服务，内存压力会导致 I/O 等待飙到 90%、API 卡死。加 2G swap 兜底：

```bash
# 创建一个 2GB 的交换文件
fallocate -l 2G /swapfile

# 设置权限（Swap 文件必须只有 root 可读写）
chmod 600 /swapfile

# 格式化为 swap 格式
mkswap /swapfile

# 启用交换
swapon /swapfile

# 验证：能看到 swap 行了
free -h
```

> 这一步是踩过坑之后的经验：不加 swap，Grafana 会被 OOMKill（Exit 137），k3s API 也会反复卡死。

### 0.4 验收清单

- [ ] `docker --version` 和 `docker-compose --version` 都能打印版本
- [ ] `docker info` 能看到镜像加速配置
- [ ] `.env` 已填好，没有残留 `<...>`
- [ ] `free -h` 能看到 2G swap
- [ ] 安全组 6 个端口都已放行

### 0.5 常见坑

| 现象 | 原因 | 解决 |
|---|---|---|
| 拉镜像一直 timeout | 没配镜像加速或源失效 | 换 `daemon.json` 里的镜像地址后 `systemctl restart docker` |
| `Permission denied` 跑 docker | 当前用户不在 docker 组 | 用 root 操作，或 `usermod -aG docker $USER` 后重新登录 |
| 浏览器打不开但本机 curl 通 | 安全组没放行 | 回第 2 步检查对应端口 |

---

## 模块 1：采集服务 —— 写一个能连 MQTT 的小程序并容器化

### 1.1 这个模块要解决什么

整个平台需要一个"数据源"：一个小程序订阅 MQTT 消息（模拟传感器上报），把数据存下来，并通过 HTTP 接口对外提供查询。后面 k3s 编排、监控、抓包都围着它转。

> 仓库里没有放这个源码（因为原始版本来自另一个项目）。附录 A 给了一份**功能等价、可直接运行**的精简版，接口和原始版完全一致，可以放心用来复刻。

### 1.2 原理速览

- **MQTT**：一种轻量消息协议，设备往某个"主题"（topic）发消息，订阅这个主题的程序就能收到。这里订阅 `motor/#`（`#` 是通配符，匹配所有子主题）。
- **采集器**：一边用 paho-mqtt 订阅消息、存进 SQLite 数据库，一边起一个 HTTP 服务暴露三个接口：
  - `/api/recent`：返回最近收到的若干条数据（JSON）
  - `/api/stats`：返回连接状态和计数（用它判断"到底连上没有"最准）
  - `/`：返回一个看板页面
- **容器化**：把程序和它的依赖打包成镜像，任何装了 Docker 的机器都能跑，不用关心 Python 版本。

### 1.3 操作步骤

**第 1 步：创建目录并放入源码**

```bash
# 回到项目根目录（如果你还在别的目录）
cd ~/cloud-native-ops-lab

# 建采集服务目录
mkdir -p collector
cd collector

# 把附录 A 的四段源码分别存成文件：
#   collector.py / index.html / requirements.txt / Dockerfile
# （直接用编辑器粘贴，或用 cat > 文件名 <<'EOF' ... EOF）
```

**第 2 步：理解四个文件各自的作用**

| 文件 | 作用 | 关键注意点 |
|---|---|---|
| `requirements.txt` | 锁定依赖版本 | 必须 `paho-mqtt>=2.0`，代码用了 2.x 才有的 API |
| `collector.py` | 主程序：订阅 MQTT + 存库 + HTTP 服务 | 顶层读取同目录的 `index.html`，缺了会崩 |
| `index.html` | 看板页面 | 必须和 `collector.py` 放一起，一起 COPY 进镜像 |
| `Dockerfile` | 镜像构建说明 | `CMD` 用 `python -u`，`-u` 让日志实时输出不缓冲 |

**第 3 步：构建镜像**

```bash
# 在 collector 目录下构建，镜像名 my-collector，标签 v1
# 末尾的 . 表示用当前目录作为构建上下文
docker build -t my-collector:v1 .

# 验证：能看到 my-collector 镜像
docker images | grep my-collector
```

**第 4 步：先跑一个 MQTT broker（消息中转站）**

采集器要连一个 broker 才能收到消息，用 Mosquitto：

```bash
# 创建 Mosquitto 配置目录
mkdir -p ~/mosquitto/config

# 写配置：允许匿名连接（实验环境），监听 1883
cat > ~/mosquitto/config/mosquitto.conf <<'EOF'
listener 1883
allow_anonymous true
EOF

# 启动 broker 容器，映射 1883 端口
docker run -d --name mosquitto \
  -p 1883:1883 \
  -v ~/mosquitto/config/mosquitto.conf:/mosquitto/config/mosquitto.conf \
  eclipse-mosquitto:2

# 验证：看到 1883 在监听
docker logs mosquitto
```

**第 5 步：运行采集器容器**

```bash
# 运行采集器
#   --host mosquitto：这里为了方便演示先用 localhost 的 broker
#   -p 18000:8000：宿主机 18000 映射到容器内 8000
#   --restart unless-stopped：除非手动停，否则总是自动重启
docker run -d --name collector \
  -p 18000:8000 \
  --restart unless-stopped \
  my-collector:v1 \
  python -u collector.py --host mosquitto
```

> 注意：这里 `--host mosquitto` 要能解析，需要两个容器在同一个 Docker 网络里。单独 `docker run` 时它们默认在 `bridge` 网络，靠容器名解析不到。所以这一步更推荐直接用**模块 2 的 Compose 方式**跑。这里的单独运行只用于验证镜像本身没问题。

**第 6 步：验证采集器工作**

```bash
# 看最近数据（空数组 [] 是正常的，还没人发消息）
curl http://127.0.0.1:18000/api/recent

# 看统计信息，重点看 connected 字段
curl http://127.0.0.1:18000/api/stats

# 发一条测试消息到 motor/features 主题
# 用 Python 调 paho 发（因为 mosquitto 客户端工具可能没装）
python3 - <<'PY'
import paho.mqtt.client as mqtt, json, time
c = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
c.connect("127.0.0.1", 1883, 60)
c.loop_start()
c.publish("motor/features", json.dumps({"acc_x": 0.1, "acc_y": 0.2, "acc_z": 9.8}))
time.sleep(1)
c.loop_stop()
PY

# 再看一次，count 应该从 0 变成 1
curl http://127.0.0.1:18000/api/stats
```

### 1.4 验收清单

- [ ] 镜像 `my-collector:v1` 构建成功
- [ ] `/api/recent` 返回 JSON（哪怕是 `[]`）
- [ ] 发测试消息后 `/api/stats` 的 `count` 增加
- [ ] `docker logs collector` 能看到订阅了 `motor/#`

### 1.5 常见坑

| 现象 | 原因 | 解决 |
|---|---|---|
| 启动就崩，`AttributeError: VERSION2` | paho-mqtt 装成了 1.x | 锁 `paho-mqtt>=2.0` 重新构建 |
| 启动崩，读不到 `index.html` | 没把 index.html 一起 COPY | 确认 Dockerfile 里 `COPY collector.py index.html ./` |
| `broker 不可达` 警告后连不上 | broker 没就绪或主机名解析不到 | 等 10 秒看是否自动重连；确认 `--host` 指向正确地址 |
| 浏览器访问 `127.0.0.1:18000` 拒绝 | 你在自己电脑上执行，指的是自己电脑 | 本机浏览器要用 `http://<ECS_IP>:18000/...` |

---

## 模块 2：多服务编排 —— 用 Docker Compose 管理多容器

### 2.1 这个模块要解决什么

模块 1 里 broker 和采集器是两个独立的 `docker run`，管理起来分散、主机名也解析不到。这一模块用一个 `docker-compose.yml` 把它们统一编排：**一条命令起全部、容器之间用服务名互访、停机一条命令清理干净**。

### 2.2 原理速览

- Docker Compose 用一个 YAML 文件描述多个容器（服务）。
- 同一个 Compose 文件里的服务，处在同一个自定义网络里，**可以直接用服务名当主机名**访问（比如采集器用 `mosquitto` 这个服务名连 broker，而不是写 IP）。
- 这就是"服务名互访"，是容器编排最核心的概念之一。

### 2.3 操作步骤

**第 1 步：停掉模块 1 单独起的容器**

```bash
# 删掉单独运行的采集器和 broker（不影响镜像和源码）
docker rm -f collector mosquitto
```

**第 2 步：写 docker-compose.yml**

```bash
# 回到采集服务目录
cd ~/cloud-native-ops-lab/collector

# 写入编排文件（内容见下方代码块）
cat > docker-compose.yml <<'EOF'
version: "3.8"
services:
  mosquitto:
    image: eclipse-mosquitto:2
    container_name: net-mosquitto
    restart: unless-stopped
    volumes:
      - ./mosquitto.conf:/mosquitto/config/mosquitto.conf:ro
    ports:
      - "1883:1883"
    networks:
      - edge-net

  collector:
    image: my-collector:v1
    container_name: net-collector
    restart: unless-stopped
    command: ["python", "-u", "collector.py", "--host", "mosquitto"]
    ports:
      - "18000:8000"
    depends_on:
      - mosquitto
    networks:
      - edge-net

networks:
  edge-net:
    driver: bridge
EOF

# 准备 broker 配置（同目录下的 mosquitto.conf）
cat > mosquitto.conf <<'EOF'
listener 1883
allow_anonymous true
EOF
```

**第 3 步：一键启动并验证**

```bash
# 后台启动全部服务
docker-compose up -d

# 看两个容器都在跑
docker-compose ps

# 看采集器日志，确认订阅成功
docker-compose logs collector

# 验证接口
curl http://127.0.0.1:18000/api/stats

# 测试完，一条命令清理（--volumes 连数据卷一起删）
docker-compose down
```

### 2.4 验收清单

- [ ] `docker-compose up -d` 两个服务都起来
- [ ] 采集器日志显示 `sub 'motor/#'`
- [ ] `/api/stats` 返回 `connected: true`
- [ ] `docker-compose down` 能干净停止

### 2.5 常见坑

| 现象 | 原因 | 解决 |
|---|---|---|
| 采集器报 `broker 不可达 mosquitto` | 启动瞬间 broker 还没就绪 | 正常，代码有自动重连，等 10 秒看 `/api/stats` |
| 服务名解析不到 | 服务不在同一网络 | 确认两个服务都写了 `networks: edge-net` |
| `command` 导致容器起不来 | args 覆盖了 Dockerfile 的 CMD | 像示例那样把 `python -u collector.py` 完整写进 command |

---

## 模块 3：容器编排 —— k3s（轻量 Kubernetes）

### 3.1 这个模块要解决什么

Docker Compose 解决"多容器"，k3s 解决"容器编排"：自动自愈（Pod 挂了自动拉起）、扩缩容、滚动更新。这是简历上"Kubernetes"那一行的实证。

### 3.2 原理速览

- k3s 是 Kubernetes 的轻量版，适合小机器。它用 **containerd** 管理镜像，不是 Docker——所以 Docker 里的镜像 k3s 看不见，要手动"搬运"。
- **Deployment** 描述"我要几个副本、用什么镜像"，**Service** 描述"怎么访问这些副本"（NodePort 把端口暴露到宿主机）。
- 删除 Pod 后 Deployment 会自动补一个，这就是自愈。

### 3.3 操作步骤

**第 1 步：安装 k3s（国内用镜像脚本）**

```bash
# 用国内镜像源安装，关闭自带的 traefik（我们用 Nginx，不需要）
curl -sfL https://rancher-mirror.rancher.cn/k3s/k3s-install.sh | \
  INSTALL_K3S_MIRROR=cn sh -s - --disable traefik

# 验证：节点 Ready 就对了
kubectl get nodes
```

**第 2 步：搬运镜像到 containerd**

```bash
# 把模块 1 构建的镜像导出成 tar 包
docker save my-collector:v1 -o /tmp/collector-v1.tar

# 导入 k3s 的 containerd 镜像库
k3s ctr images import /tmp/collector-v1.tar

# 验证：能看到 collector
k3s crictl images | grep collector
```

**第 3 步：写 Deployment 和 Service**

```bash
# 写编排文件（内容见下方）
cat > collector-k3s.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: collector
spec:
  replicas: 1
  selector:
    matchLabels:
      app: collector
  template:
    metadata:
      labels:
        app: collector
    spec:
      containers:
        - name: collector
          image: my-collector:v1
          # 必须显式写 command，否则 args 会覆盖 Dockerfile 的 CMD
          command: ["python", "-u", "collector.py"]
          args: ["--host", "mosquitto-svc"]
          # 镜像是手动导入的，别让 k3s 再去仓库拉
          imagePullPolicy: Never
---
apiVersion: v1
kind: Service
metadata:
  name: collector-svc
spec:
  type: NodePort
  selector:
    app: collector
  ports:
    - port: 8000
      targetPort: 8000
      nodePort: 30080
EOF

# 应用编排
kubectl apply -f collector-k3s.yaml

# 验证：Pod Running
kubectl get pods
```

> 关键坑：client_id 用进程 PID 生成，而容器里 PID 都是 1，多个副本会互相踢线（`session taken over`）。所以 `replicas` 稳态设为 1。面试被问"为什么不用多副本"就是这样答。

**第 4 步：验证四大编排能力**

```bash
# 能力 1 —— 自愈：删掉 Pod，看它自动重建
kubectl delete pod <POD_NAME>
kubectl get pods    # 几秒后一个新 Pod 起来了

# 能力 2 —— 日志：看应用输出
kubectl logs <POD_NAME>

# 能力 3 —— 扩缩容：改成 2 个副本
kubectl scale deployment collector --replicas=2
kubectl get pods    # 变成 2 个
kubectl scale deployment collector --replicas=1   # 改回 1 个（避免踢线）

# 能力 4 —— 滚动更新：换成 v2 镜像
#   先构建并导入 v2（略，同第 2 步）
kubectl set image deployment/collector collector=my-collector:v2
kubectl rollout status deployment/collector    # 观察更新完成
```

### 3.4 验收清单

- [ ] `kubectl get nodes` 显示 Ready
- [ ] 镜像成功导入 containerd
- [ ] 删除 Pod 后自动重建（自愈）
- [ ] 扩缩容、滚动更新都验证过
- [ ] NodePort 30080 能从浏览器访问（安全组放行后）

### 3.5 常见坑

| 现象 | 原因 | 解决 |
|---|---|---|
| Pod 卡在 `ContainerCreating` | pause 镜像拉取失败 | 配 k3s 的 `registries.yaml` 镜像加速 |
| Pod `CrashLoopBackOff` | 没写 command，args 覆盖了 CMD | 显式写 `command: ["python","-u","collector.py"]` |
| 日志刷 `session taken over` | 多副本 client_id 冲突 | replicas 设回 1 |
| Service 浏览器打不开 | 用了 ClusterIP | 改成 NodePort，并放行安全组 |

---

## 模块 4：监控体系 —— Prometheus + Grafana + Node Exporter

### 4.1 这个模块要解决什么

给整台机器和容器建立"可观测性"：采集 CPU、内存、磁盘、网络指标，在 Grafana 面板上可视化。这是运维岗的核心能力证明。

### 4.2 原理速览

- **Prometheus**：定时去各个"目标"（exporter）拉取指标，存成时间序列。
- **Node Exporter**：暴露宿主机的系统指标（CPU/内存/磁盘/网络）。
- **Grafana**：读 Prometheus 的数据，画成面板。
- 这一套用仓库里的 `configs/monitor/` 一键起。**它跑在宿主 Docker Compose 上，不放进 k3s**——因为 2核4G 上把完整监控栈塞进 K8s 会把控制面拖垮（这是踩坑后的架构取舍，面试能讲）。

### 4.3 操作步骤

**第 1 步：准备目录和权限**

```bash
# 进入监控栈配置目录
cd ~/cloud-native-ops-lab/configs/monitor

# 创建数据持久化目录
mkdir -p data/prometheus data/grafana

# Prometheus 容器以 uid 65534 运行，赋权否则写不进数据
chown -R 65534:65534 data/prometheus

# Grafana 容器以 uid 472 运行
chown -R 472:472 data/grafana
```

**第 2 步：同步密码到配置**

```bash
# docker-compose.yml 里 Grafana 密码引用 .env 的变量
# 确认根目录 .env 里的 GRAFANA_ADMIN_PASSWORD 已填好即可
# 在项目根目录执行，让 docker-compose 能读到 .env
cd ~/cloud-native-ops-lab
```

> docker-compose 只会读**当前目录**的 `.env`。而监控栈在 `configs/monitor/`，需要在那个目录也放一份 `.env`，或者用 `--env-file` 指定。最简单：把根目录 `.env` 复制一份到 `configs/monitor/` 和 `configs/blog/`：
>
> ```bash
> cp .env configs/monitor/.env
> cp .env configs/blog/.env
> ```
> （`.env` 已被 gitignore，不会提交，安全。）

**第 3 步：一键启动监控栈**

```bash
cd ~/cloud-native-ops-lab/configs/monitor

# 启动三个服务
docker-compose up -d

# 验证三个容器都在跑
docker-compose ps

# 验证各接口
curl http://127.0.0.1:9090/-/ready      # Prometheus，返回 OK
curl http://127.0.0.1:9100/metrics      # Node Exporter 指标
curl http://127.0.0.1:30030/login       # Grafana 登录页，返回 HTML
```

**第 4 步：打开面板**

```
浏览器访问 http://<ECS_IP>:30030
账号：admin
密码：.env 里的 GRAFANA_ADMIN_PASSWORD
```

`configs/monitor/grafana/provisioning/` 里的配置会自动加载数据源和面板，登录后就能看到 `Netlab - Host Overview` 面板（CPU/内存/磁盘/网络真实数据）。

### 4.4 验收清单

- [ ] 三个容器都 Up
- [ ] Prometheus 9090 返回 OK
- [ ] Node Exporter 9100 有指标输出
- [ ] Grafana 能登录，Host Overview 面板有真实曲线
- [ ] 安全组放行 30030、9090

### 4.5 常见坑

| 现象 | 原因 | 解决 |
|---|---|---|
| Grafana `Exit 137` | 内存不足被 OOMKill | 确认已加 2G swap（模块 0 第 6 步） |
| 面板 404 | provisioning 还没扫到 | `docker-compose restart grafana`，等 10 秒 |
| Prometheus 读不到 `.env` 变量 | `.env` 不在当前目录 | 复制 `.env` 到 `configs/monitor/` |
| 浏览器打不开 | 安全组没放行 | 放行 30030、9090 |

---

## 模块 5：博客平台 —— LNMP（Nginx + WordPress + MariaDB）

### 5.1 这个模块要解决什么

搭一个真正的网站：**Nginx（Web 服务器）+ WordPress（内容系统）+ MariaDB（数据库）**，也就是经典的 LNMP 架构。数据库用数据卷持久化，容器重建不丢数据。

### 5.2 原理速览

- **Nginx** 监听 80 端口，把 `.php` 请求转发给 WordPress 的 php-fpm 容器（`fastcgi_pass wordpress:9000`）。
- **WordPress** 通过服务名 `mariadb` 连数据库。
- **MariaDB** 的数据目录挂载到宿主机 `data/mariadb`，容器删了数据还在。
- 三者都在 `blog-net` 网络里，靠服务名互访。

### 5.3 操作步骤

**第 1 步：准备目录**

```bash
cd ~/cloud-native-ops-lab/configs/blog

# 创建数据目录（WordPress 和 MariaDB 的数据都持久化在这里）
mkdir -p data/wordpress data/mariadb

# 从根目录复制 .env 过来（如果模块 4 没做过）
cp ../../.env .env
```

**第 2 步：创建数据库监控账号（为模块 6 做准备）**

MariaDB 首次启动时会用 `.env` 里的账号初始化。mysqld_exporter 需要一个只读账号，我们在博客起来后进容器建：

```bash
# 先启动数据库
docker-compose up -d mariadb

# 等数据库就绪（healthcheck 通过）
docker-compose ps mariadb

# 进入 MariaDB 建只读监控账号
docker-compose exec mariadb mariadb -uroot -p${DB_ROOT_PASSWORD} <<'SQL'
CREATE USER IF NOT EXISTS 'exporter'@'%' IDENTIFIED BY 'Exp@123456';
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'exporter'@'%';
FLUSH PRIVILEGES;
SQL
```

> 密码要和 `.env` 里的 `EXPORTER_PASSWORD` 一致，模块 6 的 `my.cnf` 会用它。

**第 3 步：启动完整博客栈**

```bash
# 启动全部服务（Nginx + WordPress + MariaDB + 稍后的 exporter）
docker-compose up -d

# 验证容器状态
docker-compose ps

# 验证首页（返回 WordPress 安装页 HTML）
curl http://127.0.0.1/
```

**第 4 步：完成 WordPress 安装**

```
浏览器访问 http://<ECS_IP>/
按向导填：站点标题、管理员账号密码、邮箱
点安装，完成后就能看到博客首页
```

### 5.4 验收清单

- [ ] 四个容器都 Up（exporter 模块 6 起）
- [ ] 首页能打开，WordPress 安装完成
- [ ] `data/mariadb` 和 `data/wordpress` 有数据生成
- [ ] 安全组放行 80

### 5.5 常见坑

| 现象 | 原因 | 解决 |
|---|---|---|
| WordPress 500，`getaddrinfo for mariadb failed` | 某个容器漏配网络 | 确认 wordpress/nginx/exporter 都在 `blog-net`，MariaDB 也是 |
| 重启容器后数据没了 | 没做数据卷持久化 | 确认 `data/mariadb` 挂载到 `/var/lib/mariadb` |
| 首页 502 | PHP-FPM 没就绪 | 等 `depends_on` 的 healthcheck 通过再访问 |

---

## 模块 6：数据库监控 —— mysqld_exporter 接入 Prometheus

### 6.1 这个模块要解决什么

把 MariaDB 也纳入监控：连接数、QPS、慢查询、InnoDB 状态等指标，在 Grafana 里可视化。这样形成"主机 + 容器 + 数据库"三层监控闭环。

### 6.2 原理速览

- **mysqld_exporter** 用只读账号连数据库，把指标暴露在 9104 端口。
- 它要**同时接入两个网络**：`blog-net`（能连到 MariaDB）和监控网络（能被 Prometheus 抓到）。
- 0.16.0 版本用 `.my.cnf` 文件读连接串，不认 `DATA_SOURCE_NAME` 环境变量——这是版本坑。

### 6.3 操作步骤

**第 1 步：写 my.cnf**

```bash
cd ~/cloud-native-ops-lab/configs/blog

# 把 .env 里的监控账号密码填进 my.cnf
# 用 envsubst 自动替换（如果没装 gettext-base，就手动 vim 改）
cat > my.cnf <<'EOF'
[client]
user = exporter
password = Exp@123456
host = mariadb
port = 3306
EOF
```

> 密码含 `@` 这类特殊字符时，如果用 DSN 方式要 URL 编码（`@` → `%40`）。用 `.my.cnf` 方式就不用管这个，这也是推荐它的原因之一。

**第 2 步：确保监控网络已创建**

```bash
# blog 的 compose 引用了外部监控网络
# 名字是 net-monitor_net-monitor（compose 默认给网络加项目名前缀）
# 如果模块 4 的监控栈是用默认项目名起的，这个网络已存在
# 检查一下：
docker network ls | grep net-monitor

# 如果不存在，手动建（名字要和 blog/docker-compose.yml 里的 external 一致）
docker network create net-monitor_net-monitor
```

**第 3 步：启动 exporter 并接入**

```bash
# blog/docker-compose.yml 里已经定义了 mysqld-exporter 服务
# 直接起（如果之前起过，用 down + up 重建，规避 compose v1 的更新 bug）
docker-compose down
docker-compose up -d

# 验证 exporter 指标（从容器内抓）
docker-compose exec mysqld-exporter \
  wget -qO- http://127.0.0.1:9104/metrics | head
```

**第 4 步：在 Prometheus 确认 target**

```bash
# 从 Prometheus 容器测试能否抓到 exporter
docker exec net-prometheus \
  wget -qO- --timeout=8 http://blog-mysqld-exporter:9104/metrics | head

# 看所有 target 的健康状态
curl -s http://127.0.0.1:9090/api/v1/targets | \
  python3 -c "import json,sys; d=json.load(sys.stdin); [print(t['labels']['job'], t['health']) for t in d['data']['activeTargets']]"
```

三个 job（prometheus / node_exporter / mysqld_exporter）都应该是 `up`。

**第 5 步：Grafana 导入 MariaDB 面板**

```
Grafana 里 provisioning 会自动加载 MariaDB Overview 面板
（configs/monitor/grafana/dashboards/mysql-overview.json）
如果没自动出现：Dashboards → Import → 上传这个 json → 选 Prometheus 数据源
```

### 6.4 验收清单

- [ ] exporter 容器 Up（不再反复 Restarting）
- [ ] `mysql_` 指标能抓到（2600+ 项）
- [ ] Prometheus 三个 target 全 `up`
- [ ] Grafana MariaDB Overview 面板有数据

### 6.5 常见坑

| 现象 | 原因 | 解决 |
|---|---|---|
| exporter 一直 Restarting，报 `no configuration found` | 0.16.0 不认环境变量 | 改用 `.my.cnf` 挂载 |
| DSN 密码认证失败 | 密码含 `@` 没编码 | 用 `.my.cnf` 就没这问题 |
| Prometheus 抓不到 exporter | 两个网络没打通 | exporter 同时接入 `blog-net` 和监控网络 |
| 改 compose 后服务没更新 | compose v1 重建 bug | 用 `down` + `up` 而不是 `up -d` |

---

## 模块 7：高可用 —— etcd 快照与灾难恢复演练

### 7.1 这个模块要解决什么

证明"备份真的能恢复"，而不是形式化地存了个文件。故意删一条数据，再从快照恢复，验证数据完整回来。这是简历上"高可用/灾备"那一行的实证。

### 7.2 原理速览

- k3s 默认用 SQLite 存集群状态，在 2核4G 上查询积压会卡死 API Server。
- 切成**内嵌 etcd**（`--cluster-init`）后，可以用 `etcd-snapshot` 做快照。
- `--cluster-reset` 能从快照重建控制面——这是破坏性操作，**演练前必须备份当前 etcd**。

### 7.3 操作步骤

**第 1 步：切到内嵌 etcd（如已切可跳过）**

```bash
# 备份 systemd 服务文件（改坏能退回来）
cp -a /etc/systemd/system/k3s.service /root/k3s.service.bak-$(date +%Y%m%d-%H%M%S)

# 编辑 /etc/systemd/system/k3s.service，在 ExecStart 末尾加 --cluster-init
# 然后重载并重启
systemctl daemon-reload
systemctl restart k3s

# 验证：etcd 起来了
kubectl get nodes
```

**第 2 步：造一条见证数据**

```bash
# 建一个 ConfigMap，内容是 before-snapshot
kubectl create configmap restore-proof \
  --from-literal=stage=before-snapshot -n default

# 记下它的 UID，等会儿验证要用
kubectl get configmap restore-proof -n default -o jsonpath='{.metadata.uid}'
```

**第 3 步：存快照**

```bash
# 保存 etcd 快照
k3s etcd-snapshot save --name netlab-restore-demo

# 列出快照，记下完整路径（下一步要用）
k3s etcd-snapshot list
```

**第 4 步：故意删数据，制造事故**

```bash
# 删掉见证数据
kubectl delete configmap restore-proof -n default

# 确认已经没了（应该查不到）
kubectl get configmap restore-proof -n default
```

**第 5 步：备份当前 etcd，再恢复**

```bash
# 恢复前先备份当前 etcd 目录（万一恢复失败能退回来）
BK=/root/etcd-before-restore-$(date +%Y%m%d-%H%M%S)
mkdir -p $BK
cp -a /var/lib/rancher/k3s/server/db/etcd $BK/

# 停 k3s
systemctl stop k3s

# 从快照重建控制面（<SNAPSHOT_PATH> 换成第 3 步记下的路径）
k3s server --cluster-reset \
  --cluster-reset-restore-path=<SNAPSHOT_PATH>

# 重新启动 k3s
systemctl start k3s
```

**第 6 步：验证恢复结果**

```bash
# 等 API 恢复后查那条数据
kubectl get configmap restore-proof -n default -o yaml

# 关键：stage 回到 before-snapshot，且 UID 和创建时间戳都没变
# 这说明是快照级完整还原，不是重新建了一条同名数据

# 确认其他负载没受影响
kubectl get pods -A
```

### 7.4 验收清单

- [ ] 快照保存成功，能列出
- [ ] 删除数据后确实查不到
- [ ] 恢复后数据完整回来，**UID 和时间戳没变**
- [ ] collector、CoreDNS、metrics-server 等负载全部 Running
- [ ] 恢复前备份了当前 etcd

### 7.5 常见坑

| 现象 | 原因 | 解决 |
|---|---|---|
| `--cluster-reset` 后起不来 | 没备份当前 etcd，或快照路径写错 | 严格按第 5 步备份，核对快照路径 |
| 恢复后 UID 变了 | 用重建代替了快照恢复 | 确认走的是 `etcd-snapshot` + `--cluster-reset` |
| 恢复后其他 Pod 异常 | 重建控制面影响 | 逐个检查 Pod，必要时从快照重新恢复 |

---

## 附录 A：采集服务源码（模块 1、2 用）

> 把下面四段分别存成对应文件，放在 `collector/` 目录。这是功能等价的可运行精简版，接口与原始服务一致。

### A.1 requirements.txt

```
paho-mqtt>=2.0
```

### A.2 collector.py

```python
# -*- coding: utf-8 -*-
"""采集服务：订阅 MQTT 消息 -> 存 SQLite -> 暴露 HTTP 查询接口"""
import os
import json
import sqlite3
import threading
import argparse
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import paho.mqtt.client as mqtt

BASE = os.path.dirname(os.path.abspath(__file__))
DB = os.path.join(BASE, "data.db")
TOPIC = "motor/#"
recent = []          # 最近收到的消息（内存）
lock = threading.Lock()
state = {"connected": False, "count": 0}

# 顶层读取同目录的 index.html —— 缺这个文件容器启动就崩
with open(os.path.join(BASE, "index.html"), "r", encoding="utf-8") as f:
    INDEX_HTML = f.read()

def init_db():
    conn = sqlite3.connect(DB)
    conn.execute("CREATE TABLE IF NOT EXISTS events (id INTEGER PRIMARY KEY AUTOINCREMENT, ts TEXT, topic TEXT, payload TEXT)")
    conn.commit()
    conn.close()

def on_connect(client, userdata, flags, reason_code, properties=None):
    state["connected"] = (reason_code == 0)
    print("[mqtt] connected, sub '%s'" % TOPIC, flush=True)
    client.subscribe(TOPIC)

def on_disconnect(client, userdata, flags, reason_code, properties=None):
    state["connected"] = False
    print("[mqtt] disconnected", flush=True)

def on_message(client, userdata, msg):
    try:
        payload = json.loads(msg.payload.decode("utf-8"))
    except Exception:
        payload = {"raw": msg.payload.decode("utf-8", "ignore")}
    row = {"topic": msg.topic, "payload": payload}
    with lock:
        recent.insert(0, row)
        del recent[50:]
        state["count"] += 1
    conn = sqlite3.connect(DB)
    conn.execute("INSERT INTO events (ts, topic, payload) VALUES (datetime('now'), ?, ?)",
                 (msg.topic, json.dumps(payload, ensure_ascii=False)))
    conn.commit()
    conn.close()

class Handler(BaseHTTPRequestHandler):
    def _send(self, code, body, ctype="application/json; charset=utf-8"):
        data = body.encode("utf-8") if isinstance(body, str) else body
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def do_GET(self):
        if self.path == "/api/recent":
            with lock:
                self._send(200, json.dumps(recent, ensure_ascii=False))
        elif self.path == "/api/stats":
            with lock:
                self._send(200, json.dumps({"connected": state["connected"], "count": state["count"]}))
        elif self.path == "/":
            self._send(200, INDEX_HTML, "text/html; charset=utf-8")
        else:
            self._send(404, "not found", "text/plain")

    def log_message(self, fmt, *args):
        pass

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--host", default="mosquitto", help="MQTT broker 主机名")
    ap.add_argument("--port", type=int, default=1883)
    args = ap.parse_args()

    init_db()
    # client_id 带 PID；容器里 PID 都是 1，多副本会互相踢线，所以稳态 replicas=1
    cid = "edge_collector_%d" % os.getpid()
    client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id=cid)
    client.on_connect = on_connect
    client.on_disconnect = on_disconnect
    client.on_message = on_message
    client.reconnect_delay_set(1, 10)
    try:
        client.connect(args.host, args.port, 60)
        print("[edge] db = %s" % DB, flush=True)
    except Exception as e:
        print("[edge] broker 不可达 %s:%s (%s)，后台重连中" % (args.host, args.port, e), flush=True)
    client.connect_async(args.host, args.port, 60)
    client.loop_start()

    print("[edge] dashboard = http://127.0.0.1:8000", flush=True)
    ThreadingHTTPServer(("0.0.0.0", 8000), Handler).serve_forever()

if __name__ == "__main__":
    main()
```

### A.3 index.html

```html
<!DOCTYPE html>
<html lang="zh">
<head><meta charset="utf-8"><title>Edge Collector</title></head>
<body>
<h2>Edge Collector · 采集看板</h2>
<p>连接状态与计数：<a href="/api/stats">/api/stats</a></p>
<p>最近数据：<a href="/api/recent">/api/recent</a></p>
</body>
</html>
```

### A.4 Dockerfile

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY collector.py index.html ./
EXPOSE 8000
CMD ["python", "-u", "collector.py"]
```

---

## 附录 B：端口与网络对照表

### 端口

| 端口 | 服务 | 访问方式 | 安全组 |
|---|---|---|---|
| 22 | SSH | `ssh root@<ECS_IP>` | 放行 |
| 80 | Nginx / 博客 | `http://<ECS_IP>/` | 放行 |
| 1883 | Mosquitto | 容器内服务名访问 | 不必对外 |
| 18000 | 采集器（Compose） | `http://<ECS_IP>:18000/api/stats` | 按需放行 |
| 30080 | 采集器（k3s NodePort） | `http://<ECS_IP>:30080/api/stats` | 按需放行 |
| 30030 | Grafana | `http://<ECS_IP>:30030` | 放行 |
| 9090 | Prometheus | `http://<ECS_IP>:9090` | 放行 |
| 9100 | Node Exporter | 容器内抓取 | 不必对外 |
| 9104 | mysqld_exporter | 容器内抓取 | 不必对外 |

### Docker 网络

| 网络 | 里面的服务 | 作用 |
|---|---|---|
| `edge-net` | mosquitto、collector | 采集器用服务名连 broker |
| `net-monitor_net-monitor` | prometheus、grafana、mysqld-exporter | 监控网络，让 Prometheus 能抓到 exporter |
| `blog-net` | mariadb、wordpress、nginx、mysqld-exporter | 博客业务网络 |

> exporter 同时接入 `blog-net` 和监控网络，才能既连数据库、又被 Prometheus 抓——这是模块 6 的核心设计。

---

## 附录 C：命令速查表

```bash
# —— Docker 日常 ——
docker ps                          # 看运行中的容器
docker logs <容器名>                # 看日志
docker exec -it <容器名> sh         # 进容器
docker images                      # 看镜像
docker rm -f <容器名>               # 删容器

# —— Compose ——
docker-compose up -d               # 后台启动
docker-compose down                # 停止并清理
docker-compose ps                  # 看服务状态
docker-compose logs -f <服务名>     # 跟踪日志
docker-compose restart <服务名>     # 重启某服务

# —— k3s / kubectl ——
kubectl get nodes                  # 看节点
kubectl get pods -A                # 看所有 Pod
kubectl describe pod <Pod>         # 看 Pod 事件（排查 ContainerCreating）
kubectl logs <Pod>                 # 看 Pod 日志
kubectl delete pod <Pod>           # 删 Pod 验证自愈
kubectl scale deployment collector --replicas=N   # 扩缩容
kubectl set image deployment/collector collector=镜像:标签  # 滚动更新
kubectl rollout status deployment/collector       # 看更新进度

# —— 系统 ——
free -h                            # 看内存和 swap
vmstat 1                           # 看 I/O 等待
curl http://127.0.0.1:端口/路径     # 本机验证接口
```

---

## 附录 D：故障定位通用流程

遇到"访问不了/服务起不来"，按这个顺序查，能覆盖绝大多数情况：

```
1. 容器在不在？        docker-compose ps / kubectl get pods
        ↓ 不在
2. 为什么没起来？      docker logs <容器> / kubectl describe pod <Pod>
        ↓ 看事件和日志
3. 端口通不通？        本机 curl 127.0.0.1:端口
        ↓ 本机通
4. 外面通不通？        浏览器访问 <ECS_IP>:端口
        ↓ 不通
5. 安全组放行了吗？    云控制台检查入站规则
```

**两条最重要的判断经验：**

- **本机 curl 通、浏览器超时** → 99% 是安全组没放行端口（超时=丢包，拒绝=服务没起，先分清）。
- **容器反复 Restarting** → 看日志第一行报错，多半是配置问题（密码、网络、版本），不是代码逻辑问题。

更详细的踩坑记录见 `docs/02-troubleshooting.md`。

---

## 附录 E：最终验收清单（全部复刻完成）

走完路线 B 后，逐条打勾：

- [ ] 地基：Docker、镜像加速、2G swap、`.env`、安全组到位
- [ ] 采集服务：镜像构建成功，`/api/stats` 有 `connected: true`
- [ ] Compose：broker + 采集器用服务名互访，`down`/`up` 干净
- [ ] k3s：节点 Ready，自愈 / 扩缩容 / 滚动更新四大能力验证过
- [ ] 监控：Grafana Host Overview 面板有真实系统曲线
- [ ] 博客：WordPress 能访问，数据卷持久化
- [ ] 数据库监控：Prometheus 三 target 全 `up`，MariaDB 面板有数据
- [ ] 灾备：etcd 快照恢复演练成功，UID 和时间戳未变
- [ ] 系统稳定：负载 0.2 左右，无 OOMKill，无 I/O 等待飙高

---

> **最后一句**：复刻过程中一定会遇到文档没写到的坑。这正是学习的一部分——每次排障都记下来（现象 → 排查 → 根因 → 解决），这些记录最后都会变成你面试时最能讲的东西。
