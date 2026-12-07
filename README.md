<h1 align="center">何芳兵</h1>

<p align="center">
  (+86)15504578040 | 河南大学 | 计算机科学与技术 | <a href="mailto:H15504578040@outlook.com">H15504578040@outlook.com</a>
</p>

---

## 教育背景

| 学校 / 专业 | 时间 |
| :--- | ---: |
| **河南大学** \| 计算机与信息工程学院 \| 计算机科学与技术（本科） | 2024.09 - 2028.06（预计） |

**荣誉证书：** AWS 解决方案架构师（助理级，2026.05）| 软考软件设计师（中级，2025.11）| CET-6（2025.12）

百度之星程序设计大赛省级奖项（2026.05）| “工行杯”全国大学生金融科技创新大赛省级奖项（2025.03）

## 专业技能

- **Linux 与网络：** 熟悉 Linux 常用命令，能查进程、端口、日志和 DNS 定位服务异常；了解 TCP/IP 与 HTTP。
- **可观测性：** 熟悉 Prometheus 采集和 PromQL，能配 ServiceMonitor、PrometheusRule 告警；能接 OpenTelemetry + Tempo 打通链路，用 Grafana 看 exemplar。
- **容器与发布：** 能写 Dockerfile、部署 Deployment/StatefulSet/Service，配探针、资源限制与 NetworkPolicy，用 kubectl 排查 Pod 与网络问题；用 GitHub Actions + Kustomize 做 GitOps 式发布。
- **编程与脚本：** 能用 Go 写 HTTP 服务和 Kubernetes Operator；能写 Shell 脚本，用 Python 处理数据。

## 项目经历

| 项目 | 时间 |
| :--- | ---: |
| **基于 Kubernetes 的微服务可观测性平台 \| 个人项目** | 2026.10 - 2026.11 |

🔗 [GitHub 仓库](https://github.com/Hefangbing-lab/k8s-observability)

两个 **Go** 微服务部署在本地 **K8s** 集群，用同一个 traceID 串起指标、日志和链路，排查慢请求时可以从 P99 面板直接跳到对应的调用链。

- **链路与日志：** 接入 OpenTelemetry 做链路追踪，以 **W3C Trace Context** 把 traceparent 透传到下游服务；日志里的 request_id 直接复用 traceID，查日志和查链路用的是同一个 ID。ServiceMonitor 自动发现两个服务的指标，**PrometheusRule** 对 P99 延迟和 5xx 错误率设阈值告警。把 /metrics 和 /health 从埋点里排除，健康检查每 5 秒一次的抓取不再干扰 QPS 和 P99 的统计。
- **exemplar 排查：** Grafana 上点指标点不跳转，也没有任何报错。先查应用侧，发现 /metrics 默认返回 text/plain，没有协商 OpenMetrics；再查 Prometheus，发现 exemplar-storage 没开，两处缺一个都不生效。补了单测检查响应头和 trace_id 都在，再用 query_exemplars 确认整条链路打通。
- **韧性与部署：** 给下游调用加了超时、连接池和 context 取消，下游超时返回 504、连接被拒返回 502，排障时不用再猜；部署上配了存活、就绪、启动三个探针、资源限制、NetworkPolicy 和优雅关闭，CI 用 GitHub Actions 跑测试、构建 amd64/arm64 镜像，构建完把 commit SHA 写回 Kustomize。
- **容量与压测：** 压测时先用本机 port-forward，发现瓶颈在转发连接而不是服务本身，改成用 5MB 的 scratch 镜像在集群里起 Job 施压。50 并发跑 60 秒，实测 34.8 万请求、0 错误，约 5,800 QPS，P99 85.9ms。结论只在单节点、纯内存、无 HPA 时成立。

| 项目 | 时间 |
| :--- | ---: |
| **基于 Kubebuilder 的 Redis Operator \| 个人项目** | 2026.11 |

🔗 [GitHub 仓库](https://github.com/Hefangbing-lab/redis-operator)

用一条 **RedisCluster** 自定义资源描述 3 节点 Redis 集群（1 主 2 从），Operator 负责创建 StatefulSet 和两个 Service，并把主节点 INFO replication 里的真实复制关系写回 status。

- **声明式编排：** 用 CreateOrUpdate 管理 StatefulSet、Headless Service 和 ClusterIP Service，子资源都挂 OwnerReference，删除时交给 GC；监听自己创建的资源，手工改 replicas 或 Service selector，会被立刻改回来。
- **启动死锁：** Headless Service 打开 publishNotReadyAddresses，主节点还没 Ready 时从节点也能解析到它；否则从节点等主节点 Ready，主节点等从节点加入，两边互相卡住。ClusterIP Service 的 selector 固定选 pod-0，客户端只会连到主节点。
- **集群健康检查：** 没有直接用 ReadyReplicas，而是写了个只实现 INFO 命令的轻量 RESP 客户端，读主节点的 INFO replication 统计在线从节点数。手工摘掉一个从节点的复制关系后，connectedReplicas 是 1，ReadyReplicas 还是 3。
- **探测与降级：** 探测按 Service DNS、主节点 DNS、Pod IP 的顺序尝试，最后通过 API Server 进 Pod 执行；连不上时写 Unknown 条件、10 秒后重试，正常时 30 秒刷新一次，不返回 error 触发指数退避。
- **故障注入验证：** 删掉一个从节点，5 秒内同名重建，约 35 秒重新加入复制，其中全量同步占了 30 秒；改 StatefulSet 副本数和 Service selector，分别在 0.42 秒和 0.25 秒被改回。这些结论只在 emptyDir 模式下成立，主节点重建会丢数据，也没有做认证。

## 科研经历

| 项目 | 时间 |
| :--- | ---: |
| **基于卷积神经网络（CNN）的极移时间序列预测** 河南大学科研项目 | 2025.03 - 2025.08 |

- **建模与对照：** 参与极移预测课题，用 Python 清洗 60 余年序列并滑窗，搭 LS + CNN 模型，与 LS + LSTM 基线对比误差。
- **训练值守：** 负责长时训练值守：出现 loss 异常、进度停滞或显存不足时，判断是数据、超参数还是资源问题；中断后校验 checkpoint 与预测输出，避免把进程重启当成恢复成功。
