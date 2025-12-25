# F-Stack 完整配置参考手册

**版本**: F-Stack 1.25  
**日期**: 2025-12-25

---

## 1. config.ini 完整配置说明

### 1.1 DPDK 配置段 [dpdk]

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `lcore_mask` | 1 | CPU 核心掩码 (十六进制)，指定使用哪些 CPU 核心 |
| `channel` | 4 | 内存通道数 |
| `base_virtaddr` | - | 指定基础虚拟地址映射 (可选) |
| `promiscuous` | 1 | 混杂模式，1=启用，0=禁用 |
| `numa_on` | 1 | NUMA 支持，1=启用 |
| `tx_csum_offoad_skip` | 0 | 跳过 TX 校验和卸载，用于测试或特殊网卡 |
| `tso` | 0 | TCP 分段卸载，1=启用 |
| `vlan_strip` | 1 | 硬件 VLAN 剥离，1=启用 |
| `idle_sleep` | 0 | 无数据包时休眠时间 (微秒)，可降低 CPU 使用率 |
| `pkt_tx_delay` | 100 | 发送延迟 (0-100 微秒)，0=立即发送 |
| `symmetric_rss` | 0 | 对称 RSS，1=启用 |
| `allow` | - | PCI 设备白名单，如 `02:00.0` |
| `port_list` | 0 | 启用的端口列表，支持范围如 `0-3,4,7` |
| `nb_vdev` | 0 | 虚拟设备数量 |
| `nb_bond` | 0 | 绑定设备数量 |
| `log_level` | - | DPDK 日志级别 (可选) |
| `fstack_log_level` | 0 | F-Stack 日志级别 (0-8)，0=禁用文件日志 |
| `fstack_log_file_prefix` | - | 日志文件前缀 |

### 1.2 PCAP 配置段 [pcap]

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `enable` | 0 | 启用 PCAP 抓包 |
| `snaplen` | 96 | 每个数据包捕获的字节数 |
| `savelen` | 16777216 | PCAP 文件最大大小 (字节) |
| `savepath` | . | PCAP 文件保存路径 |

### 1.3 端口配置段 [portN]

| 参数 | 说明 |
|------|------|
| `addr` | IPv4 地址 |
| `netmask` | 子网掩码 |
| `broadcast` | 广播地址 |
| `gateway` | 默认网关 |
| `if_name` | 接口名称 (可选) |
| `addr6` | IPv6 地址 (可选) |
| `prefix_len` | IPv6 前缀长度 |
| `gateway6` | IPv6 网关 |
| `vip_ifname` | 虚拟 IP 接口名 |
| `vip_addr` | 虚拟 IPv4 地址列表，分号分隔，最多 64 个 |
| `vip_addr6` | 虚拟 IPv6 地址列表 |
| `ipfw_pr` | 策略路由配置 |
| `lcore_list` | 处理此端口的 lcore 列表 |
| `slave_port_list` | 绑定从端口列表 |

### 1.4 VLAN 配置段 [vlanN]

| 参数 | 说明 |
|------|------|
| `portid` | 关联的物理端口 ID |
| `addr` | VLAN IPv4 地址 |
| `netmask` | 子网掩码 |
| `broadcast` | 广播地址 |
| `gateway` | 网关 |
| `vip_addr` | 虚拟 IP 列表 |

### 1.5 虚拟设备配置段 [vdevN]

| 参数 | 说明 |
|------|------|
| `path` | vuser 设备路径 (必需) |
| `queues` | 最大队列数，默认 1 |
| `queue_size` | 队列大小，默认 256 |
| `mac` | MAC 地址 (可选) |
| `cq` | 完成队列 (可选) |

### 1.6 绑定配置段 [bondN]

| 参数 | 说明 |
|------|------|
| `mode` | 绑定模式 (0-6)，4=LACP |
| `slave` | 从设备 PCI 地址 |
| `primary` | 主设备 PCI 地址 |
| `mac` | MAC 地址 |
| `socket_id` | NUMA socket ID |
| `xmit_policy` | 传输策略 (l2/l23/l34) |
| `lsc_poll_period_ms` | 链路状态轮询周期 |
| `up_delay` | 上线延迟 |
| `down_delay` | 下线延迟 |

### 1.7 RSS Check 配置段 [rss_check]

| 参数 | 说明 |
|------|------|
| `enable` | 启用静态 RSS 检查表，0=禁用，1=启用 |
| `rss_tbl` | 4 元组配置：`<port_id> <daddr> <saddr> <sport>` |

### 1.8 KNI 配置段 [kni]

| 参数 | 说明 |
|------|------|
| `enable` | 启用 KNI，1=启用 |
| `method` | `reject`=拒绝列表外的包，`accept`=接受列表内的包 |
| `tcp_port` | TCP 端口列表 |
| `udp_port` | UDP 端口列表 |
| `console_packets_ratelimit` | 控制台包速率限制 |
| `general_packets_ratelimit` | 普通包速率限制 |
| `kernel_packets_ratelimit` | 内核包速率限制 |

### 1.9 FreeBSD Boot 配置段 [freebsd.boot]

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `hz` | 100 | 时钟频率，使用 RACK/BBR 时建议设为 1000000 |
| `fd_reserve` | 1024 | 保留的文件描述符数量 |
| `kern.ipc.maxsockets` | 262144 | 最大 socket 数量 |
| `net.inet.tcp.syncache.hashsize` | 4096 | SYN 缓存哈希表大小 |
| `net.inet.tcp.syncache.bucketlimit` | 100 | SYN 缓存桶限制 |
| `net.inet.tcp.tcbhashsize` | 65536 | TCB 哈希表大小 |
| `kern.ncallout` | 262144 | callout 数量 |
| `kern.features.inet6` | 1 | IPv6 支持 |

### 1.10 FreeBSD Sysctl 配置段 [freebsd.sysctl]

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `kern.ipc.somaxconn` | 32768 | 监听队列最大长度 |
| `kern.ipc.maxsockbuf` | 16777216 | 最大 socket 缓冲区 |
| `net.inet.tcp.fast_finwait2_recycle` | 1 | 快速回收 FIN_WAIT_2 |
| `net.inet.tcp.finwait2_timeout` | 5000 | FIN_WAIT_2 超时 (ms) |
| `net.inet.tcp.maxtcptw` | 128 | 最大 TIME_WAIT 数量 |
| `net.inet.tcp.sendspace` | 16384 | TCP 发送缓冲区 |
| `net.inet.tcp.recvspace` | 8192 | TCP 接收缓冲区 |
| `net.inet.tcp.cc.algorithm` | cubic | 拥塞控制算法 |
| `net.inet.tcp.sendbuf_max` | 16777216 | 最大发送缓冲区 |
| `net.inet.tcp.recvbuf_max` | 16777216 | 最大接收缓冲区 |
| `net.inet.tcp.sendbuf_auto` | 1 | 自动调整发送缓冲区 |
| `net.inet.tcp.recvbuf_auto` | 1 | 自动调整接收缓冲区 |
| `net.inet.tcp.sack.enable` | 1 | 启用 SACK |
| `net.inet.tcp.blackhole` | 1 | TCP 黑洞 |
| `net.inet.tcp.msl` | 2000 | MSL 值 (ms) |
| `net.inet.tcp.delayed_ack` | 1 | 延迟 ACK |
| `net.inet.tcp.rfc1323` | 1 | RFC1323 支持 |
| `net.inet.udp.blackhole` | 1 | UDP 黑洞 |
| `net.inet.ip.redirect` | 0 | IP 重定向 |
| `net.inet.ip.forwarding` | 0 | IP 转发 |
| `net.inet.tcp.functions_default` | freebsd | 默认 TCP 栈 (freebsd/rack/bbr) |
| `net.inet.tcp.hpts.skip_swi` | 1 | BBR 需要启用 |
| `net.inet.tcp.hpts.minsleep` | 250 | HPTS 最小休眠 (us) |
| `net.inet.tcp.hpts.maxsleep` | 51200 | HPTS 最大休眠 (us) |

---

## 2. 工具详细使用说明

### 2.1 ff_sysctl - 内核参数管理

```bash
# 查看参数
ff_sysctl -p 0 net.inet.tcp.cc.algorithm

# 修改参数 (仅启动前有效)
ff_sysctl -p 0 net.inet.tcp.cc.algorithm=bbr

# 查看所有参数
ff_sysctl -p 0 -a
```

### 2.2 ff_ifconfig - 网络接口配置

```bash
# 查看接口信息
ff_ifconfig -p 0 f-stack-0

# 配置 IPv6 地址
ff_ifconfig -p 0 f-stack-0 inet6 fe80::1 autoconf

# 查看所有接口
ff_ifconfig -p 0 -a
```

### 2.3 ff_route - 路由管理

```bash
# 添加默认路由
ff_route -p 0 add default 192.168.1.1

# 添加静态路由
ff_route -p 0 add -net 172.16.10.0/24 172.16.1.1

# 查看路由表
ff_route -p 0 -d -v flush

# 删除路由
ff_route -p 0 delete -net 172.16.10.0/24
```

### 2.4 ff_netstat - 网络统计

```bash
# 查看所有连接
ff_netstat -p 0 -an

# 查看路由表 (宽格式)
ff_netstat -p 0 -rnW

# 查看接口统计
ff_netstat -p 0 -i

# 查看协议统计
ff_netstat -p 0 -s
```

### 2.5 ff_top - CPU 使用监控

```bash
# 监控单进程
ff_top -p 0

# 监控多进程 (0-3)
ff_top -p 0 -P 3

# 指定刷新间隔和次数
ff_top -p 0 -d 2 -n 10
```

输出示例：
```
|---------|---------|---------|---------|---------------|
|  proc_id|     idle|      sys|      usr|           loop|
|---------|---------|---------|---------|---------------|
|        0|   92.44%|    4.00%|    3.56%|          13427|
|        1|   92.18%|    4.21%|    3.61%|          14035|
|    total|  184.62%|    8.21%|    7.17%|          27462|
```

### 2.6 ff_traffic - 流量统计

```bash
# 监控单进程
ff_traffic -p 0

# 监控多进程
ff_traffic -p 0 -P 3
```

输出示例：
```
|---------|--------------------|--------------------|--------------------|--------------------|
|  proc_id|          rx packets|            rx bytes|          tx packets|            tx bytes|
|---------|--------------------|--------------------|--------------------|--------------------|
|        0|               39594|             3721836|               79218|            30945013|
|        1|               43427|             4082138|               86860|            33918830|
|    total|               83021|             7803974|              166078|            64863843|
```

### 2.7 ff_arp - ARP 表管理

```bash
# 查看 ARP 表
ff_arp -p 0 -an

# 添加静态 ARP
ff_arp -p 0 -s 192.168.1.100 00:11:22:33:44:55

# 删除 ARP 条目
ff_arp -p 0 -d 192.168.1.100
```

### 2.8 ff_ndp - IPv6 邻居发现

```bash
# 查看 NDP 表
ff_ndp -C 0 -an

# 添加静态条目
ff_ndp -C 0 -s fe80::1 00:11:22:33:44:55
```

### 2.9 ff_ipfw - 防火墙规则

```bash
# 查看规则
ff_ipfw -P 0 list

# 添加规则 - 允许 80 端口
ff_ipfw -P 0 add 100 allow tcp from any to any 80

# 添加规则 - 拒绝所有
ff_ipfw -P 0 add 65000 deny ip from any to any

# 删除规则
ff_ipfw -P 0 delete 100

# 清空规则
ff_ipfw -P 0 flush
```

---

## 3. 高级 API 参考

### 3.1 Dispatch API (数据包分发)

```c
// 数据包分发回调函数类型
typedef int (*dispatch_func_t)(void *data, uint16_t *len, 
                                uint16_t queue_id, uint16_t nb_queues);

// 注册分发函数
void ff_regist_packet_dispatcher(dispatch_func_t func);

// 返回值:
// 0 到 (nb_queues - 1): 分发到指定队列
// FF_DISPATCH_ERROR (-1): 错误或用户已处理，释放数据包
// FF_DISPATCH_RESPONSE (-2): 用户已处理，发送响应
```

### 3.2 Zero-Copy API

```c
// 获取零拷贝发送缓冲区
void* ff_zc_mbuf_get(int fd, int len);

// 零拷贝写入
int ff_zc_mbuf_write(int fd, void *m, int len);

// 零拷贝读取
void* ff_zc_mbuf_read(int fd, void **m, int len);

// 释放 mbuf
int ff_zc_mbuf_free(void *m);
```

### 3.3 Micro Thread API

```c
// UDP 发送接收
int mt_udpsendrcv(struct sockaddr_in* dst, void* pkg, int len, 
                  void* rcv_buf, int& buf_size, int timeout);

// TCP 发送接收 (连接池)
int mt_tcpsendrcv(struct sockaddr_in* dst, void* pkg, int len, 
                  void* rcv_buf, int& buf_size, int timeout, 
                  MtFuncTcpMsgLen check_func);

// TCP 连接类型
enum MT_TCP_CONN_TYPE {
    MT_TCP_SHORT         = 1,  // 短连接
    MT_TCP_LONG          = 2,  // 长连接
    MT_TCP_SHORT_SNDONLY = 3,  // 短连接仅发送
    MT_TCP_LONG_SNDONLY  = 4,  // 长连接仅发送
};

// 扩展 TCP 发送接收
int mt_tcpsendrcv_ex(struct sockaddr_in* dst, void* pkg, int len, 
                     void* rcv_buf, int* buf_size, int timeout, 
                     MtFuncTcpMsgLen func, MT_TCP_CONN_TYPE type);
```

### 3.4 路由控制 API

```c
// 路由控制操作
enum FF_ROUTE_CTL {
    FF_ROUTE_ADD,
    FF_ROUTE_DEL,
    FF_ROUTE_CHANGE,
};

// 路由标志
enum FF_ROUTE_FLAG {
    FF_RTF_HOST,
    FF_RTF_GATEWAY,
};

// 路由控制函数
int ff_route_ctl(enum FF_ROUTE_CTL req, enum FF_ROUTE_FLAG flag,
                 struct linux_sockaddr *dst, struct linux_sockaddr *gw,
                 struct linux_sockaddr *netmask);
```

### 3.5 流量获取 API

```c
// 获取流量统计
int ff_get_traffic(struct ff_traffic_args *traffic);

struct ff_traffic_args {
    uint64_t rx_packets;
    uint64_t rx_bytes;
    uint64_t tx_packets;
    uint64_t tx_bytes;
    uint64_t rx_dropped;
    uint64_t tx_dropped;
};
```

### 3.6 原始数据包发送 API

```c
// 直接通过 DPDK 发送原始数据包
int ff_dpdk_raw_packet_send(void *data, int len, int port_id);
```

---

*配置参考手册生成时间: 2025-12-25*
