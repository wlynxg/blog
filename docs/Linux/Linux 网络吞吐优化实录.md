# Linux 网络吞吐优化实录

最近在排查一台标称 1000 Mbps 的云服务器时，遇到了一个问题。浏览器上的 FAST 测速只有 **180 Kbps**，约合 22.5 KB/s。把测速接口和下载请求统一到同一出口之后，下载仍然很慢。

我先用独立的 Debian 客户端重测 TCP，再做 CUBIC 和 BBR 的对照。服务端改用 BBR 和 FQ 后，TCP 下载有了改善。第二轮补测 SSH，并调整客户端的 QUIC 接收窗口，单流下载的中位数从 **57.0 Mbps 提高到 154.6 Mbps**。

> 本次测试使用一台 1 vCPU、约 1 GB 内存的 Linux 云服务器。以下速度均为特定线路和测试时段的实测值。

## 问题排查

FAST 测速涉及两个阶段。页面先向接口获取测速地址，再从分配到的 CDN 下载数据。最初，这两类请求走了不同出口。统一分流之后，测速能够接收到数据，才开始排查吞吐。后续对照把数据源放到服务器本机，固定客户端、目标和数据量，减少 CDN 变化的影响。 [FAST 测速说明](https://fast.com/zh/cn/)

### 查看实际连接和网卡队列

先看连线时的 TCP 状态、系统默认算法和网卡队列。下面以 `eth0` 为例，实际测试时应确认出站网卡名称。

```bash
ss -tinm state established
sysctl net.ipv4.tcp_congestion_control
sysctl net.core.default_qdisc
tc -s qdisc show dev eth0
```

测试时，TCP 往返时延一度在 **350～380 ms**，部分连接的拥塞窗口 `cwnd` 降到 2～4 个报文，并出现重传和乱序。当时服务进程的 CPU 占用很低，优先排查传输路径和拥塞控制更有依据。单凭这一组快照，仍然无法定位具体在哪一段发生重传。

还有一个容易漏掉的细节。系统的 `net.core.default_qdisc` 显示 `fq_codel`，`tc` 查到的网卡根队列却是 `pfifo_fast`。调优时需要读取实际网卡状态。 [Linux 内核参数文档](https://docs.kernel.org/networking/ip-sysctl.html) · [FQ 手册](https://man7.org/linux/man-pages/man8/tc-fq.8.html)

## 服务端 TCP 优化

### 先测 CUBIC 和 BBR

临时 HTTP 数据源对每个测试套接字分别设置 `TCP_CONGESTION`。客户端、端口和数据源保持一致，按 CUBIC → BBR → BBR → CUBIC 顺序执行，每次目标为 8 MiB，总时限为 12 秒。

| 算法 | 两轮平均吞吐 | 完整下载 |
|---|---:|---:|
| CUBIC | 3.85 / 0.40 Mbps | 0/2 |
| BBR | 7.29 / 6.52 Mbps | 2/2 |

CUBIC 的数字包含限时内收到的部分数据。这组结果支持在当前路径上试用 BBR，样本数只够说明本轮表现。

### 让新连接继承 BBR

Linux 的被动连接会继承监听套接字的拥塞控制算法。已有监听器是在 CUBIC 下创建的，所以改完系统默认值以后，还需要检查当前监听器的实际值。 [Linux 内核文档](https://docs.kernel.org/networking/ip-sysctl.html#tcp-congestion-control)

这次要保留现有连接。我确认目标是监听套接字后，用 `pidfd_getfd` 取得它的副本，设置 `TCP_CONGESTION=bbr` 并读回。两个描述符指向同一个套接字，关闭副本后，服务进程仍持有原来的描述符。后续新连接继承 BBR，已有连接继续使用各自的算法。这个操作需要相应内核权限，动手前要核对服务进程、绑定地址和 `SO_ACCEPTCONN`。 [pidfd_getfd 手册](https://man7.org/linux/man-pages/man2/pidfd_getfd.2.html)

当旧队列为空时，我把网卡的实际根队列切到 FQ，让队列能按流调度并配合 TCP pacing。系统自带的 `tcp_bbr` 和 `sch_fq` 模块列入开机加载配置，另外保存了两项系统默认值。

```ini
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
```

操作后重新核对了监听器、网卡队列和服务进程，PID 保持一致。配置文件已保存，开机后的状态仍待验收。回滚时需要分别恢复系统默认值、当前网卡队列和监听器的算法。 [FQ 手册](https://man7.org/linux/man-pages/man8/tc-fq.8.html)

### 用同一个数据源复测

通过 TCP 转发再测一次 8 MiB 下载，沿用 12 秒总时限。

| 配置 | 第一轮 | 第二轮 |
|---|---:|---:|
| CUBIC + pfifo_fast | 0.14 Mbps，未传完 | 3.46 Mbps，未传完 |
| BBR + pfifo_fast | 10.30 Mbps，完整 | 建连超时 |
| BBR + FQ | 8.03 Mbps，完整 | 5.04 Mbps，未传完 |

随后把样本扩大到 16 MiB，总时限改为 30 秒。TCP 两轮均完整下载，分别为 **9.55 和 19.77 Mbps**。这轮确认了完整传输能力。FQ 的单独收益仍难以从顺序测试中的线路波动里拆出来，两张表也用了不同的数据量和时限。

## 直接 SSH 和多流对照

第二轮补测直接 SSH。Debian 作为接收端，关闭 SSH 压缩，生成的数据收到后直接丢弃。这里同时记录数据开始接收后的传输速度和从发起 SSH 命令开始的总耗时。

| 测试 | 两轮吞吐 | 完整性 |
|---|---:|---|
| 直接 SSH，16 MiB，传输阶段 | 14.59 / 10.95 Mbps | 2/2 完整 |
| 直接 SSH，含建连与认证 | 8.28 / 7.94 Mbps | 同上 |
| 直接 HTTP，8 MiB，单流 | 9.53 / 8.13 Mbps | 2/2 完整 |
| TCP 转发，8 MiB，单流 | 13.32 / 7.43 Mbps | 2/2 完整 |
| TCP 转发，四流合计 8 MiB | 3.19 / 7.68 Mbps | 第一轮有一条流超时，第二轮全部完成 |

直接 SSH、HTTP 和 TCP 转发在同一量级，本轮四流也没有稳定提高吞吐。服务端 706 条重复快照的 RTT 中位数约为 **415 ms**，可见重传，未观察到 `sndbuf_limited` 标记。71 条快照带有 `rwnd_limited`，这些样本的窗口受限时间占比中位数约 1.2%。基于这些指标，这次没有继续扩大生产 TCP 发送缓冲。

## 客户端 QUIC 接收窗口

### 为什么先查客户端

下载时客户端接收数据，接收窗口由客户端通告。流窗口约束单条流能够继续发送多少数据，连接窗口约束同一连接上全部流可发送的数据量。服务端接收窗口对应的是上传方向。 [上游关于窗口方向的说明](https://github.com/apernet/hysteria/issues/1171)

这次用的客户端内核是 Mihomo 1.19.31。构建信息和对应源码都指向同一个 QUIC 依赖版本，默认值为 **8 MiB 流窗口、20 MiB 连接窗口**。上游有扩大接收窗口后吞吐提升的案例，提供了一个可以在本地验证的方向。 [客户端字段实现](https://github.com/MetaCubeX/mihomo/blob/v1.19.31/adapter/outbound/hysteria2.go) · [依赖中的默认窗口](https://github.com/MetaCubeX/sing-quic/blob/1c242664697a/hysteria2/protocol.go) · [上游性能案例](https://github.com/SagerNet/sing-box/issues/2133)

### 交错测试窗口大小

每个配置先做 1 MiB 预热，再下载 24 MiB。轮换执行顺序，每档测三次。表里的两个窗口依次是流窗口和连接窗口，每档的初始值和最大值设置相同。

| 参数 | 三轮单流吞吐（Mbps） | 中位数（Mbps） |
|---|---|---:|
| 默认窗口 8/20 MiB | 56.90 / 56.99 / 59.71 | 56.99 |
| 窗口 16/40 MiB | 100.98 / 101.72 / 100.42 | 100.98 |
| 窗口 32/80 MiB | 151.88 / 205.90 / 154.58 | **154.58** |
| 默认窗口，另设 `down: 80 Mbps` | 61.82 / 59.11 / 50.31 | 59.11 |

所有单流测试均完整下载。32/80 MiB 的中位数约为默认窗口的 **2.7 倍**，填写 80 Mbps 下载带宽提示的配置表现接近默认组。四流补测时，默认窗口为 83.52、149.62 Mbps，32/80 MiB 为 130.78、149.52 Mbps，两组有重叠。单流收益更一致。

调整使用的是客户端接收窗口，服务端的 QUIC 参数保留原值。测试机上，`ss` 报出的出站 QUIC 套接字收发缓冲均为 16 MiB，两端采样也没有观察到 UDP 缓冲错误增加。因此这一轮选择只改流控窗口。 [QUIC 调优文档](https://v2.hysteria.network/docs/advanced/Performance/) · [带宽提示与拥塞控制](https://v2.hysteria.network/docs/advanced/Full-Client-Config/#bandwidth)

下面是通过校验的客户端配置。数值单位为字节。

```yaml
initial-stream-receive-window: 33554432
max-stream-receive-window: 33554432
initial-connection-receive-window: 83886080
max-connection-receive-window: 83886080
```

这四项已保存到日常客户端的配置文件。为了保留正在使用的连接，写入时没有重载客户端，表中数据来自独立测试机。

## 总结

这次服务端启用了 BBR 和 FQ，直接 SSH 和同源 HTTP 帮我判断 TCP 吞吐仍受当前路径影响。QUIC 单流的改善来自客户端接收窗口的独立对照，32/80 MiB 是本次测试中表现最好的档位。

按 350～380 ms RTT 计算，若要维持 1000 Mbps，需要约 **42～45 MiB 的在途数据**。这个带宽时延积可以用来估计窗口量级。下一步要先测出本地接入和服务器近端的吞吐上限，再用长一点的同源测试核对跨地域吞吐、重传和负载时延。单次短传输的峰值只能说明该轮表现。 [Bufferbloat 测试说明](https://www.bufferbloat.net/projects/bloat/wiki/Tests_for_Bufferbloat/)

晚高峰和长时间传输的表现仍需复测。上传、多设备并发时的资源占用，以及服务端重启后的生效情况也有待验证。
