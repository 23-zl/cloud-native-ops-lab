# 架构和选型：为什么最后长成这样

这套环境最终的形态不是一开始就设计好的，中间改过几次。这篇把关键的选型和当时的考虑记一下。

## 一、起点：一台被 limit 住的机器

实验机是阿里云按量付费的 ECS，2核4G，Ubuntu 22.04，国内节点。2核4G 是个很尴尬的配置——跑单个服务绰绰有余，但同时开 K8s 控制面 + 完整监控栈就会进入资源抖动。后面很多决策都跟这个约束有关。

另一个背景：我手上已经有一个跑在别的机器上的数据采集服务（collector，Python + MQTT），我不想重写它，就想把它容器化之后"按云原生标准重新跑一遍"。所以整个项目是围绕这个已有的服务展开的。

## 二、为什么最后用了两套编排

一开始的理想方案是所有东西都跑在 k3s 里：collector、Prometheus、Grafana、Node Exporter，统一用 K8s 管理，简历上也好看。

实际跑起来发现，kube-prometheus-stack 那套东西（operator、kube-state-metrics、node-exporter、alertmanager、prometheus）在 2核4G 上会把 k3s 的 API Server 拖到反复 i/o timeout，负载长期 20+。我试过调资源限制、关 webhook、加 swap、压缩数据库，能缓解但不能根治。

最后的选择是把监控栈从 k3s 里搬出来，用宿主 Docker Compose 跑。k3s 只留 collector 一个 Pod。这样：

- k3s 那部分依然能证明我会写 Deployment/Service、懂自愈和滚动更新；
- 监控栈用 Compose 跑，稳定，负载降到 0.3；
- 两套之间通过网络互通，Grafana 照样能从 Prometheus 拉数据。

说白了就是：**K8s 用来证明编排能力，Compose 用来保证稳**。在资源有限的机器上，这比硬把所有东西塞进 K8s 更实际。

## 三、为什么监控不用 MySQL 存 k3s 状态

有人会问，k3s 默认 SQLite，要不要换成 MySQL 显得更"企业级"。我认真考虑过，最后没换，原因是：

- MySQL 如果也装在这台机器上，故障域和 k3s 完全一样——机器挂了两个一起挂，根本不是高可用，只是心理安慰；
- 多一个持续写库的进程，在这台本来就很挤的机器上又是一份 I/O 压力；
- k3s 单节点用 embedded etcd 更合适，而且支持快照备份恢复，我做过完整的恢复演练，比"装了 MySQL"更能说明问题。

所以最后 k3s 从 SQLite 迁到了 embedded etcd（启动参数加 `--cluster-init`），并做了快照备份与灾难恢复演练。

## 四、数据库和 Web：标准的 LNMP

博客这块没玩花样，就是最经典的 LNMP：Nginx 反代 PHP-FPM，WordPress 跑在 php-fpm 容器里，MariaDB 单独一个容器、数据卷持久化。

有两个细节值得记：

- **exporter 挂两个网络**：mysqld_exporter 既要能连上 MariaDB（业务网），又要能被 Prometheus 抓到（监控网），所以同时接入两个 Docker 网络。这是容器多网接入的一个实际用例。
- **服务名解析的前提是同一网络**：我踩过一个 500 的坑，根因就是 compose 里漏给 mariadb 写 networks，它落在默认网络，WordPress 容器解析不到 `mariadb` 这个名字。容器间通信用服务名，前提是它们在同一个网络里。

## 五、可观测性最终形态

三层监控：

| 层次 | 采集器 | 看什么 |
|---|---|---|
| 主机 | Node Exporter | CPU、内存、磁盘、网络 |
| 容器 | cAdvisor / k3s 自身 | Pod 状态、容器资源 |
| 数据库 | mysqld_exporter | 连接数、QPS、InnoDB、库大小 |

Prometheus 配了三个 scrape job（prometheus / node_exporter / mysqld_exporter），都是 up 状态。Grafana 里做了两个面板：Host Overview 和 MariaDB Overview，数据是真的在跑。

## 六、安全边界

这个项目里有一条我自己定的红线：不触碰另一台在跑的生产机器（电机项目那台）。所有实验都在新的 ECS 上做，连 SSH 都用别名区分，防止手滑连错。

另外，仓库里所有真实 IP、实例 ID、密码都做了脱敏。真要部署，用 `.env.example` 里的占位符替换成自己的值，别把密码硬写进 compose 里。
