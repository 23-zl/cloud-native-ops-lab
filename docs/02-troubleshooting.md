# 踩坑记录

按时间顺序记，不分类。很多问题是连锁的——解决 A 的过程里冒出 B，所以时间线比分类更接近真实情况。

## 一开始连 SSH 都连不上

新的 ECS 建好后，SSH 一直 `Permission denied (publickey)`。原因是公钥没写进 `authorized_keys`。通过控制台的 VNC 登录进去，重置密码重启，再用 `ssh-copy-id` 重新传公钥才好。顺带把 `.ssh` 目录权限设成 700、`authorized_keys` 设成 600——权限不对的话即使公钥写对了也会被拒。

我还配了两个 SSH 别名：一个指向实验机，另一个故意指向错误密钥，防止手滑连到那台不能碰的生产机器。

## 装 Docker 就卡了一下

官方的 `get.docker.com` 一键脚本在国内死活下不来，超时。没在这个上面耗，直接 `apt install docker.io` 从 Ubuntu 源装，能装到 docker-compose v1.29.2。注意这个版本是带横杠的 `docker-compose`，不是插件式的 `docker compose`，后面所有命令都得用带横杠的那个。

## 拉镜像拉到怀疑人生

Docker Hub 直连不通，配镜像加速。试了几个源，状况各不相同：有的时好时坏返回 503，有的对部分镜像返回 403，有的提示免费节点繁忙。WordPress 那个 fpm 镜像将近 300MB、层数多， repeatedly 拉到一半 `connection reset by peer`。

后来发现一个规律：Docker 会复用已下载的层，反复重试比换源更有效。最后几个镜像都是从 daocloud 重试成功的，拉下来再 `docker tag` 回官方名字，compose 里就不用改。

## 容器里的 collector 连不上 broker

collector 代码里硬编码了 broker 的内网 IP，在容器网络里访问不到。改成在 compose 里用服务名 `--host mosquitto`，靠 Docker 自带的 DNS 解析。用 `socket.gethostbyname('mosquitto')` 验证过确实能解析到容器 IP。

还踩了 Mosquitto 2.x 的坑：代码里硬编码了用户名密码，而 Mosquitto 2.x 收到带用户名的连接时，如果没配 `password_file` 会直接拒绝。用 `mosquitto_passwd` 生成密码文件，挂载整个 config 目录，记得 `chown` 给 1883 用户，否则容器进程没权限读。

## k3s 的 Pod 起不来

第一次部署 Pod 卡在 `ContainerCreating`，`kubectl describe` 的 Events 里显示 `rancher/mirrored-pause:3.10.2` 拉取超时。国内拉不到 k3s 依赖的 pause 镜像。解决办法是给 k3s 配 `/etc/rancher/k3s/registries.yaml`，给 docker.io、quay.io、registry.k8s.io 都配 mirror，重启 k3s。

镜像好了之后变成 `CrashLoopBackOff`。原因是 Deployment 里只写了 `args`，没写 `command`，结果 args 覆盖了 Dockerfile 的 CMD（`python -u collector.py`），容器不知道该跑什么。补上 `command: ["python", "-u", "collector.py"]` 就好了。K8s 里 command 覆盖 ENTRYPOINT、args 覆盖 CMD，和 Docker 的语义一致。

还有一个假警报：broker 日志一直刷 `session taken over`，collector 日志里两个 client_id 交替连接。我一度以为多副本在互相踢线，仔细按时间戳对了一下，发现是 Docker 阶段遗留的旧容器早就停了，那些是历史日志，当前其实稳定。教训是区分"历史日志"和"当前状态"，别自己吓自己。稳态做法是把 replicas 设成 1，因为 collector 的 client_id 用进程 PID 生成，容器内 PID 都是 1，多副本必然冲突。

## 最难的一次：k3s API 反复卡死

这个花了最久。现象是所有 `kubectl` 命令都 i/o timeout，机器负载 28（只有 2 核），API 完全无响应。

我的排查顺序：

1. `systemctl is-active k3s` 显示 active，但 API 卡着——排除服务没启动；
2. `ps` 看进程，内存占用很高，而且发现这台机器**没有 swap**；
3. `free -h` 显示内存只剩 126Mi；
4. `vmstat 1 5` 看到 I/O 等待 87.9%，每秒读 100MB；
5. `/proc/pressure/io` 显示 I/O 压力 90%+；
6. `journalctl -u k3s` 里发现一条 SQLite 查询卡了近两小时。

串起来：没有 swap → 内存压力把页面缓存挤掉 → 所有容器反复从磁盘读文件 → I/O 等待飙升 → SQLite 查询卡死 → API Server 不响应。

分步解决：先加 2GB swap 止住抖动；然后备份数据库，做 SQLite 检查点压缩（旧版本从 2301 行降到 962 行，WAL 从 14MB 清空）；再把 k3s 切到 embedded etcd；最后把监控栈从 K8s 搬出来。四步做完负载从 20+ 降到 0.2。

回头看，如果一开始就注意到没配 swap，能少走很多弯路。

## Grafana 的连环坑

先拉不到镜像：`13.3.2-distrolesss` 这个标签多写了一个 s，压根不存在。改成官方存在的 `13.3.2-slim`，手动 pull 后 tag 成需要的名字，再 `k3s ctr images import` 导入 containerd——Docker 和 containerd 的镜像仓库不通用，这一步不能省。

镜像好了又变成 `Exit Code 137`。查了一下，Grafana 内存上限设的 256Mi，进程还没来得及监听 3000 端口就被 OOMKill 了，所以健康检查一直 connection refused。**Exit 137 就是 OOMKill**，健康检查失败是结果不是原因。把内存调到 512Mi 才稳定。

## Helm 那摊事

用代理才加上 prometheus-community 的 Helm 仓库（GitHub Pages 直连超时）。安装时 pre-install hook 的 certgen Pod 一直 ImagePullBackOff，查下来是 admission webhook 需要的，直接在 values 里关掉 `admissionWebhooks.enabled: false` 跳过。quay.io 的镜像极慢，alertmanager 那 44MB 的镜像拉了 37 分钟——不是完全不可达，就是慢。

## 数据库监控的几个坑

WordPress 返回 500，PHP 日志报 `getaddrinfo for mariadb failed: Temporary failure in name resolution`。根因是 compose 里给 wordpress、nginx、exporter 都写了 `networks: blog-net`，唯独 mariadb 漏了，落在默认网络，服务名解析不到。补上网络配置、`docker-compose down && up -d` 重建就好。

顺带说，compose v1.29.2 用 `--force-recreate` 重建已有容器会抛 `KeyError: 'ContainerConfig'`，这是工具本身的 bug。绕开的办法是先 `down` 再 `up`，bind mount 的数据不会丢。

mysqld_exporter 一直 Restarting，日志报 `no configuration found`。原因是 0.16.0 版本不再从 `DATA_SOURCE_NAME` 环境变量读连接串，改成读 `.my.cnf`。改成挂载 `.my.cnf` 文件，命令行指定 `--config.my-cnf` 就好了。另外密码里如果含 `@`，在 DSN 里要做 URL 编码，用 `.my.cnf` 可以绕开这个麻烦。

面板 JSON 写好后 Grafana API 返回 404，是因为 provisioning 每 10 秒才扫描一次，新面板还没加载。`docker-compose restart grafana` 立即加载，API 就返回 200 了。

## 公网打不开，本机却正常

浏览器访问 `IP:30030` 和 `IP:80` 都是 `ERR_CONNECTION_TIMED_OUT`，但服务器本机 `curl 127.0.0.1:30030` 返回 200。我做了四层验证：服务器本机 200、内网网卡 200、ufw inactive、iptables 没有拦截规则，从 Windows 绕开代理直连 22 端口通但 30030 超时。

结论是安全组没放行端口，静默丢包。怪就怪在 `ERR_CONNECTION_TIMED_OUT`（超时=丢包）和 `Connection refused`（拒绝=服务没起）是完全不同的信号，分清楚能省很多时间。最后在安全组入方向加了 30030 和 80 两条规则解决。

## etcd 恢复演练里的小插曲

从 Windows 用 PowerShell 通过 SSH 传脚本时，Python 代码里的引号被 shell 吃掉，数据库路径环境变量拿不到，恢复失败。改成 here-string 加 `bash -s` 管道的方式传脚本，并显式 `export DB` 才正常。跨 Windows/Linux 传脚本，引号转义是个坑，用 here-string 管道最稳。

---

## 回头看

几个当时觉得有用、现在还在用的习惯：

- 排障先分层：超时还是拒绝、500 还是 503、CrashLoop 还是 ContainerCreating，不同现象指向不同方向；
- K8s 三板斧：`describe` 看 Events、`logs` 看应用日志、`get` 看状态；
- 系统性能链条：`uptime` → `free` → `vmstat` → `/proc/pressure` → 日志，一层层往下钻；
- 破坏性操作前先备份：改数据库、恢复快照、重建容器，都要想好怎么退回来；
- 命令逐行注释、过程写成文档。当时是给自己看的，后来发现这就是复习素材。
