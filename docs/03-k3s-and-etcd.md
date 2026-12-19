# k3s 编排与 etcd 灾备演练

这篇单独记 k3s 部分，因为它是整个项目里最能证明编排和运维能力的部分。

## 一、把服务放进 k3s

### 镜像搬运

k3s 用的是 containerd，不是 Docker，所以 `docker images` 里有的镜像，k3s 看不见。需要一个搬运过程：

```bash
# 把 Docker 里的镜像导出成 tar 包
docker save my-collector:v2 -o /tmp/collector-v2.tar

# 导入 k3s 的 containerd 镜像仓库
k3s ctr images import /tmp/collector-v2.tar

# 确认导入成功
k3s crictl images | grep collector
```

### Deployment 的一个坑

写 Deployment 时，如果只写 `args` 不写 `command`，`args` 会覆盖 Dockerfile 里的 CMD。collector 的启动命令是 `python -u collector.py`，被覆盖之后容器不知道该跑什么，直接 CrashLoopBackOff。正确写法是显式声明 command：

```yaml
containers:
  - name: collector
    image: my-collector:v2
    command: ["python", "-u", "collector.py"]
    args: ["--host", "mosquitto-svc"]
    imagePullPolicy: Never   # 镜像是手动导入的，别让 k3s 再去找仓库
```

### 验证过的四个能力

部署好之后，按顺序验证了 K8s 的核心特性：

1. **自愈**：`kubectl delete pod` 之后，ReplicaSet 立刻拉起新 Pod；
2. **日志**：`kubectl logs` 能看到应用输出；
3. **扩缩容**：`kubectl scale deployment` 改副本数，Pod 数量跟着变；
4. **滚动更新**：换成 v2 镜像，`kubectl rollout status` 观察更新过程。

这里有个细节：collector 的 MQTT client_id 用进程 PID 生成（`edge_collector_%d % os.getpid()`），而容器里 PID 都是 1，所以多副本会互相踢线。稳态下把 replicas 设成 1。

## 二、从 SQLite 切到 embedded etcd

k3s 默认用 SQLite 存集群状态。在 2核4G 这台机器上，SQLite 查询积压导致 API Server 反复卡死（排查过程见 troubleshooting）。最后决定切到 embedded etcd。

先备份 systemd 服务文件，再加 `--cluster-init` 参数：

```bash
# 备份原服务配置
cp -a /etc/systemd/system/k3s.service /root/k3s.service.bak-$(date +%Y%m%d-%H%M%S)

# 在 ExecStart 里加入 --cluster-init
# 改完记得 systemctl daemon-reload && systemctl restart k3s
```

切换前还做了 SQLite 的检查和压缩：先 `wal_checkpoint(TRUNCATE)` 清空 WAL，再删掉 kine 表里的旧版本记录（只保留每个 name 的最新一条），最后 `VACUUM`。数据库从 30MB 降到 12MB。这些操作都在停 k3s、完整备份数据库之后做的。

## 三、灾备演练：故意删数据再恢复

备份这件事，不验证能不能恢复，等于没备份。所以做了一次完整的演练。

### 步骤

```bash
# 1. 造一条见证数据
kubectl create configmap restore-proof \
  --from-literal=stage=before-snapshot -n default

# 2. 保存 etcd 快照
k3s etcd-snapshot save --name netlab-restore-demo
k3s etcd-snapshot list

# 3. 故意删掉这条数据，制造事故现场
kubectl delete configmap restore-proof -n default

# 4. 先备份当前 etcd，再停 k3s
BK=/root/etcd-before-restore-$(date +%Y%m%d-%H%M%S)
mkdir -p $BK
cp -a /var/lib/rancher/k3s/server/db/etcd $BK/
systemctl stop k3s

# 5. 用快照重建控制面
k3s server --cluster-reset \
  --cluster-reset-restore-path=<SNAPSHOT_PATH>

# 6. 启动 k3s，等 API 恢复
systemctl start k3s
```

### 验证结果

恢复之后查那条 ConfigMap：

```bash
kubectl get configmap restore-proof -n default -o yaml
```

`stage` 字段回到了 `before-snapshot`，而且 **UID 和创建时间戳都没变**——这说明是快照级的完整还原，不是重新建了一条同名数据。同时确认 collector、CoreDNS、metrics-server 等负载全部 Running，Grafana 和 Prometheus 也没受影响。

### 一点说明

`--cluster-reset` 是破坏性操作，会重建控制面。演练前我备份了当前 etcd 目录，万一恢复失败还能退回来。真在生产环境做类似操作，这一步绝对不能省。
