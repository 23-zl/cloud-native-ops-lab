# 一台 2核4G 云服务器上的云原生运维实战

2026 年 12 月，我在阿里云按量付费开了一台 2核4G 的 ECS，用两周业余时间从零搭了这套环境。

起因很直接：我在找运维 / DevOps 方向的实习，简历上"Docker、K8s、监控"这些词一个都落不了地。与其背八股，不如自己把这套东西真跑一遍。哪些跑通了、哪些是坑、哪些是被资源逼出来的取舍，我都记了下来。

先说清楚：**这是学习项目，不是生产方案**。仓库里所有 IP、实例 ID、密码都换成了占位符（形如 `<ECS_IP>`），部署时按自己的环境替换。

> 📖 **想从零完整复刻？** 直接看 [完整复刻使用说明书](docs/05-reproduce-guide.md)。它按模块拆解（地基 / 采集服务 / 编排 / 监控 / 博客 / 数据库监控 / 灾备），每个模块都是「目标→原理→逐步操作（命令逐行注释）→验证→排错」的独立闭环，还附了可直接运行的采集服务源码和验收清单。跟着它走一遍，就能把整套平台搭起来并真正理解每一层。

---

## 最后跑出来是什么样

```
                    访客浏览器
                        |  :80
                        v
        +---------------+---------------+
        |   阿里云 ECS（Ubuntu 22.04）    |
        |                                |
        |  [Nginx] → [WordPress php-fpm]  |  博客平台
        |              ↓ :3306            |
        |  [MariaDB] ← [mysqld_exporter] |
        |                                |
        |  [Prometheus] ← [Node Exporter] |  监控体系
        |       ↓                         |
        |  [Grafana :30030]               |
        |                                |
        |  [k3s 集群] → [collector Pod]    |  容器编排
        |       ↓                         |
        |  [Mosquitto :1883]              |  MQTT broker
        +--------------------------------+
```

有意思的是最后用了两套编排，各管一摊：

- **k3s** 只跑 collector，用来验证编排、自愈、滚动更新这些能力；
- **Docker Compose** 跑监控和博客。这不是一开始就设计的，而是被 2核4G 逼出来的——完整 kube-prometheus-stack 把 k3s 控制面拖到 API 反复超时，我试了各种办法最后选择把监控栈搬出来。取舍过程写在 `docs/troubleshooting.md` 里。

---

## 技术栈

| 类别 | 用的东西 |
|---|---|
| 容器 | Docker、Dockerfile、Docker Compose v1.29.2 |
| 编排 | k3s v1.37.2（轻量 K8s）、Deployment、Service、NodePort |
| 存储 | 内嵌 etcd、MariaDB 10.11、卷持久化 |
| 监控 | Prometheus v3.5.0、Grafana、Node Exporter、mysqld_exporter |
| Web | Nginx alpine、WordPress php8.2-fpm |
| 系统 | Ubuntu 22.04、systemd、Shell、SSH/SCP、swap |

---

## 两周都干了什么

### 第一周：先把容器化和编排跑通

- 把已有的数据采集服务写成 Dockerfile，用 `python:3.11-slim` 打底，镜像体积可控；
- 写 docker-compose.yml 编排 Mosquitto + collector，容器之间用服务名互访而不是硬编码 IP；
- 装 k3s，把镜像从 Docker 搬进 containerd（这两个仓库不通用，踩了一脚）；
- 写 Deployment / Service，逐条验证：删掉 Pod 会不会自动起来、日志怎么看、副本数怎么调、换镜像怎么滚动更新。

### 第二周：监控、高可用、博客

- 先按标准方案 Helm 装 kube-prometheus-stack，结果 Grafana 内存溢出、k3s API 卡死，折腾很久；
- 换成 Docker Compose 跑 Prometheus + Grafana + Node Exporter，负载从 20+ 掉到 0.3，世界清净；
- 给 k3s 配 内嵌 etcd，做了一次快照备份 → 故意删数据 → 从快照恢复的演练，验证恢复后连 UID 和时间戳都没变；
- 用 LNMP 搭了个博客（Nginx + WordPress + MariaDB），再挂 mysqld_exporter 把数据库也接进 Grafana，形成主机、容器、数据库三层监控。

每一步的命令和解释都在 `docs/` 下按阶段整理好了。

---

## 几个真正卡住我的地方

不写成"问题1/2/3"那种清单了，挑四个印象最深的说说当时怎么回事。

**k3s API 反复卡死。** 现象是所有 `kubectl get` 都 i/o timeout，机器负载 28（只有 2 核）。我按顺序查了负载、内存、I/O：`free -h` 显示内存只剩 126Mi，`vmstat` 看到 I/O 等待 87.9%，每秒读 100MB，`/proc/pressure/io` 压力 90%+，最后在 k3s 日志里发现一条 SQLite 查询卡了快两小时。根因是这台机器没配 swap，内存压力把页面缓存挤掉，所有容器反复从磁盘读。最后加了 2GB swap、压缩了 SQLite 库、切到 内嵌 etcd、又把监控栈搬出 K8s，四步 together 才稳住。

**Grafana 一直起不来。** 一开始卡在拉镜像——标签写错了，`13.3.2-distrolesss` 多了个 s，压根不存在这个 tag。改用 `13.3.2-slim` 手动 pull 再 tag 成需要的名字，导入 k3s。镜像好了又变成 Exit 137，是内存上限 256Mi 太小，进程还没监听 3000 就被 OOMKill，调到 512Mi 才好。

**WordPress 返回 500。** 看 PHP 日志是 `getaddrinfo for mariadb failed`，服务名解析不到。查了半天发现 compose 里给 wordpress、nginx、exporter 都写了 networks，唯独 mariadb 漏了，落在默认网络里。补上网络配置就好了——这种错最气人，因为你一直在查 PHP，根因却在三行之外。

**公网打不开但本机 curl 正常。** 浏览器 `ERR_CONNECTION_TIMED_OUT`，服务器本机 `curl 127.0.0.1:30030` 返回 200。区别很关键：超时是安全组静默丢包，拒绝连接才是服务没起。最后在阿里云安全组放行 30030 和 80 端口解决。

---

## 怎么在自己机器上复现

前置条件：

- 一台 2核4G 以上的 Linux 云服务器（Ubuntu 22.04 验证过），安全组放行 80 / 30030 / 9090；
- 已装 Docker 和 docker-compose v1；
- 国内环境需要配镜像加速，否则拉镜像会一直超时。

步骤：

```bash
# 1. 克隆这个仓库
git clone <YOUR_REPO_URL> && cd cloud-native-ops-lab

# 2. 复制环境变量模板，按注释填自己的密码
cp .env.example .env
#   编辑 .env，把 <...> 占位符全部替换成你自己的值

# 3. 部署监控栈（Prometheus + Grafana + Node Exporter）
cd configs/monitor
#   先把 docker-compose.yml 里引用密码的地方改成读 .env
docker-compose up -d

# 4. 部署博客栈（Nginx + WordPress + MariaDB + exporter）
cd ../blog
docker-compose up -d

# 5. 验证
curl http://<ECS_IP>:30030/login     # Grafana 登录页
curl http://<ECS_IP>/                # 博客首页
curl http://<ECS_IP>:9090/-/ready    # Prometheus 就绪检查
```

> 注意：k3s 相关的部分（Deployment、etcd 灾备）没有写成一键脚本，因为那涉及在真实机器上改控制面，风险高。想复现的话按 `docs/` 里的顺序手动来，每步都有备份。

---

## 目录结构

```
.
├── README.md                 # 你正在看的这个
├── docs/
│   ├── 05-reproduce-guide.md # 完整复刻使用说明书（按模块，推荐入口）
│   ├── 01-architecture.md    # 架构和技术选型的来龙去脉
│   ├── 02-troubleshooting.md # 踩坑记录（按时间线）
│   ├── 03-k3s-and-etcd.md    # k3s 编排与 etcd 灾备演练
│   └── 04-deploy.md          # 快速部署步骤（精简版）
├── configs/
│   ├── monitor/              # 监控栈 compose + Prometheus + Grafana 面板
│   └── blog/                 # 博客栈 compose + exporter 配置
└── .env.example              # 密码占位符模板
```

---

## 写在最后

这个项目最大的收获不是把某个组件装上了，而是学会了**在资源受限时做取舍**：监控栈要不要跑在 K8s 里、数据库要不要换 MySQL、单节点怎么做高可用——这些都没有标准答案，取决于你手上有什么机器、能接受什么风险。

另外，所有破坏性操作前我都先备份：改数据库、恢复快照、重建容器，都有回退方案。这也算是踩过坑之后的习惯。
