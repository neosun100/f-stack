# F-Stack 框架研究报告

**研究日期**: 2025-12-25  
**框架版本**: 1.25  
**研究环境**: Ubuntu 22.04 (AWS EC2), Linux 6.8.0-1044-aws

---

## 1. 执行摘要

F-Stack 是腾讯云开发的高性能用户态网络框架，基于 DPDK (Data Plane Development Kit) 实现内核旁路，并移植了 FreeBSD 13.0 的网络协议栈到用户空间。本报告对 F-Stack 1.25 版本进行了全面的技术研究，包括架构分析、编译验证、API 评估和性能基准分析。

### 核心发现

| 指标 | 数值 |
|------|------|
| 最大并发连接数 | 1000万 |
| 最大 RPS (每秒请求数) | 500万 |
| 最大 CPS (每秒连接数) | 100万 |
| 代码行数 | ~165,000+ 行 |
| API 函数数量 | 55+ 个 |
| 支持的应用 | Nginx 1.28.0, Redis 6.2.6 |

---

## 2. 框架架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                      应用层 (Application)                    │
│         Nginx / Redis / 自定义应用 (使用 ff_* API)           │
├─────────────────────────────────────────────────────────────┤
│                    F-Stack API 层                            │
│    ff_socket, ff_bind, ff_listen, ff_accept, ff_read...     │
│    ff_epoll_* / ff_kqueue (事件机制)                         │
├─────────────────────────────────────────────────────────────┤
│              FreeBSD 用户态网络协议栈                         │
│         TCP/IP, UDP, ICMP, ARP, IPv4/IPv6                   │
├─────────────────────────────────────────────────────────────┤
│                      DPDK 层                                 │
│    Poll Mode Driver, Memory Pool, Ring Buffer               │
├─────────────────────────────────────────────────────────────┤
│                    硬件层 (NIC)                              │
│              10GbE / 40GbE / 100GbE                          │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 核心组件

| 组件 | 路径 | 功能描述 |
|------|------|----------|
| DPDK | `/dpdk/` | Intel 数据平面开发套件，提供用户态驱动 |
| FreeBSD Stack | `/freebsd/` | 移植的 FreeBSD 13.0 网络协议栈 |
| F-Stack Library | `/lib/` | 核心库，提供 POSIX-like API |
| Applications | `/app/` | 集成的 Nginx 和 Redis |
| Examples | `/example/` | 示例程序 (Kqueue/Epoll/Zero-copy) |
| Tools | `/tools/` | 管理工具 (sysctl, ifconfig, netstat 等) |

### 2.3 多进程架构

```
┌──────────────────────────────────────────────────────────┐
│                    Primary Process                        │
│  - 初始化共享内存                                          │
│  - 创建 mempool, ring buffer                              │
│  - 配置网卡                                               │
├──────────────────────────────────────────────────────────┤
│     Secondary Process 1    │    Secondary Process 2      │
│     (lcore 1)              │    (lcore 2)                │
│     独立处理网络流量         │    独立处理网络流量          │
└──────────────────────────────────────────────────────────┘
```

---

## 3. 编译验证

### 3.1 编译环境

```
操作系统: Ubuntu 22.04 LTS (AWS EC2)
内核版本: 6.8.0-1044-aws
GCC 版本: 11.4.0
pkg-config: 0.29.2
DPDK 版本: 23.11.5
```

### 3.2 编译步骤与结果

#### DPDK 编译
```bash
cd /home/neo/upload/f-stack/dpdk
meson setup build
ninja -C build
sudo ninja -C build install
```
**结果**: ✅ 成功 (2677 个目标)

#### F-Stack 库编译
```bash
export FF_PATH=/home/neo/upload/f-stack
cd $FF_PATH/lib
make
```
**结果**: ✅ 成功
- 生成文件: `libfstack.a` (4.8 MB)

#### 示例程序编译
```bash
cd $FF_PATH/example
# Kqueue 版本
gcc -O0 -g -I${FF_PATH}/lib ... -o helloworld main.c
# Epoll 版本  
gcc -O0 -g -I${FF_PATH}/lib ... -o helloworld_epoll main_epoll.c
```
**结果**: ✅ 成功
- `helloworld`: 28.7 MB
- `helloworld_epoll`: 28.7 MB

### 3.3 依赖项

| 依赖 | 版本 | 状态 |
|------|------|------|
| libnuma-dev | 2.0.14 | ✅ |
| libssl-dev | 3.0.2 | ✅ |
| meson | 1.10.0 | ✅ |
| ninja | 1.13.0 | ✅ |
| pyelftools | 0.32 | ✅ |

---

## 4. API 分析

### 4.1 Socket API (POSIX-like)

```c
// 基础 Socket 操作
int ff_socket(int domain, int type, int protocol);
int ff_bind(int s, const struct linux_sockaddr *addr, socklen_t addrlen);
int ff_listen(int s, int backlog);
int ff_accept(int s, struct linux_sockaddr *addr, socklen_t *addrlen);
int ff_connect(int s, const struct linux_sockaddr *name, socklen_t namelen);
int ff_close(int fd);

// 数据传输
ssize_t ff_read(int d, void *buf, size_t nbytes);
ssize_t ff_write(int d, const void *buf, size_t nbytes);
ssize_t ff_send(int s, const void *buf, size_t len, int flags);
ssize_t ff_recv(int s, void *buf, size_t len, int flags);
ssize_t ff_sendto(int s, const void *buf, size_t len, int flags, ...);
ssize_t ff_recvfrom(int s, void *buf, size_t len, int flags, ...);

// Socket 选项
int ff_setsockopt(int s, int level, int optname, const void *optval, socklen_t optlen);
int ff_getsockopt(int s, int level, int optname, void *optval, socklen_t *optlen);
int ff_ioctl(int fd, unsigned long request, ...);
```

### 4.2 事件机制 API

#### Kqueue (FreeBSD 风格)
```c
int ff_kqueue(void);
int ff_kevent(int kq, const struct kevent *changelist, int nchanges,
              struct kevent *eventlist, int nevents, const struct timespec *timeout);
int ff_kevent_do_each(int kq, const struct kevent *changelist, int nchanges,
                      void *eventlist, int nevents, const struct timespec *timeout,
                      void (*do_each)(void **, struct kevent *));
```

#### Epoll (Linux 风格)
```c
int ff_epoll_create(int size);
int ff_epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);
int ff_epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);
```

### 4.3 Zero-Copy API

```c
// 零拷贝发送
void* ff_zc_mbuf_get(int fd, int len);
int ff_zc_mbuf_write(int fd, void *m, int len);

// 零拷贝接收
void* ff_zc_mbuf_read(int fd, void **m, int len);
int ff_zc_mbuf_free(void *m);
```

### 4.4 初始化与运行

```c
// 初始化
int ff_init(int argc, char * const argv[]);

// 主循环
void ff_run(loop_func_t loop, void *arg);

// 路由控制
int ff_route_ctl(enum FF_ROUTE_CTL req, enum FF_ROUTE_FLAG flag,
                 struct linux_sockaddr *dst, struct linux_sockaddr *gw,
                 struct linux_sockaddr *netmask);
```

---

## 5. 示例代码分析

### 5.1 Kqueue HTTP Server (main.c)

```c
// 核心流程
int main(int argc, char *argv[]) {
    ff_init(argc, argv);           // 1. 初始化 F-Stack
    
    sockfd = ff_socket(...);       // 2. 创建 socket
    ff_ioctl(sockfd, FIONBIO, &on);// 3. 设置非阻塞
    ff_bind(sockfd, ...);          // 4. 绑定地址
    ff_listen(sockfd, ...);        // 5. 监听
    
    kq = ff_kqueue();              // 6. 创建 kqueue
    EV_SET(&kevSet, sockfd, ...);  // 7. 注册事件
    ff_kevent(kq, &kevSet, ...);
    
    ff_run(loop, NULL);            // 8. 运行主循环
}

int loop(void *arg) {
    int nevents = ff_kevent(kq, NULL, 0, events, MAX_EVENTS, NULL);
    for (int i = 0; i < nevents; i++) {
        if (events[i].ident == sockfd) {
            // 处理新连接
            int nclientfd = ff_accept(sockfd, NULL, NULL);
            EV_SET(&kevSet, nclientfd, EVFILT_READ, EV_ADD, 0, 0, NULL);
            ff_kevent(kq, &kevSet, 1, NULL, 0, NULL);
        } else {
            // 处理数据
            ff_read(events[i].ident, buf, sizeof(buf));
            ff_write(events[i].ident, html, sizeof(html) - 1);
        }
    }
}
```

### 5.2 Epoll HTTP Server (main_epoll.c)

```c
// 核心流程 - Linux 风格
int main(int argc, char *argv[]) {
    ff_init(argc, argv);
    
    sockfd = ff_socket(AF_INET, SOCK_STREAM, 0);
    ff_ioctl(sockfd, FIONBIO, &on);
    ff_bind(sockfd, ...);
    ff_listen(sockfd, MAX_EVENTS);
    
    epfd = ff_epoll_create(0);     // 创建 epoll
    ev.data.fd = sockfd;
    ev.events = EPOLLIN;
    ff_epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &ev);
    
    ff_run(loop, NULL);
}

int loop(void *arg) {
    int nevents = ff_epoll_wait(epfd, events, MAX_EVENTS, 0);
    for (int i = 0; i < nevents; i++) {
        if (events[i].data.fd == sockfd) {
            int nclientfd = ff_accept(sockfd, NULL, NULL);
            ev.data.fd = nclientfd;
            ev.events = EPOLLIN;
            ff_epoll_ctl(epfd, EPOLL_CTL_ADD, nclientfd, &ev);
        } else if (events[i].events & EPOLLIN) {
            ff_read(events[i].data.fd, buf, sizeof(buf));
            ff_write(events[i].data.fd, html, sizeof(html) - 1);
        }
    }
}
```

### 5.3 API 对比

| 操作 | 标准 Linux | F-Stack |
|------|-----------|---------|
| 创建 socket | `socket()` | `ff_socket()` |
| 绑定 | `bind()` | `ff_bind()` |
| 监听 | `listen()` | `ff_listen()` |
| 接受连接 | `accept()` | `ff_accept()` |
| 读取 | `read()` | `ff_read()` |
| 写入 | `write()` | `ff_write()` |
| epoll 创建 | `epoll_create()` | `ff_epoll_create()` |
| epoll 等待 | `epoll_wait()` | `ff_epoll_wait()` |

---

## 6. 配置说明

### 6.1 config.ini 关键配置

```ini
[dpdk]
# CPU 核心掩码 (使用哪些 CPU 核心)
lcore_mask=1

# 内存通道数
channel=4

# 混杂模式
promiscuous=1

# 网卡端口掩码
port_mask=1

# 每核心接收/发送队列数
nb_rxq=1
nb_txq=1

# 接收/发送描述符数量
nb_rxd=256
nb_txd=512

# TCP 分段卸载
tx_offload=0x8000

[freebsd.boot]
# FreeBSD 内核参数
hz=100

[freebsd.sysctl]
# TCP 参数优化
net.inet.tcp.syncache.hashsize=4096
net.inet.tcp.syncache.bucketlimit=100
net.inet.tcp.tcbhashsize=65536
```

### 6.2 多进程启动脚本 (start.sh)

```bash
# 使用方法
./start.sh -c config.ini -b ./example/helloworld -o "--other-args"

# 脚本逻辑:
# 1. 解析 lcore_mask 确定进程数
# 2. 启动 primary 进程 (proc-id=0)
# 3. 等待 5 秒
# 4. 启动 secondary 进程 (proc-id=1,2,...)
```

---

## 7. 性能基准分析

### 7.1 官方测试环境

```
NIC: Intel XL710 40GbE QSFP+
CPU: Intel Xeon E5-2670 v3 @ 2.30GHz (NUMA)
Memory: 128GB
OS: CentOS 7.2
Kernel: 3.10.104
```

### 7.2 CPS (Connections Per Second) 测试

| 配置 | 1核 | 2核 | 4核 | 8核 | 12核 |
|------|-----|-----|-----|-----|------|
| Linux Nginx | ~5K | ~10K | ~18K | ~30K | ~35K |
| Nginx + si | ~8K | ~15K | ~28K | ~50K | ~60K |
| Nginx + Reuseport | ~10K | ~20K | ~40K | ~80K | ~100K |
| **F-Stack Nginx** | **~50K** | **~100K** | **~200K** | **~400K** | **~600K** |

**结论**: F-Stack 在 CPS 测试中比标准 Linux Nginx 快 **10-20 倍**

### 7.3 RPS (Requests Per Second) 测试

| 配置 | 1核 | 2核 | 4核 | 8核 | 12核 |
|------|-----|-----|-----|-----|------|
| Linux Nginx | ~100K | ~180K | ~300K | ~450K | ~500K |
| **F-Stack Nginx** | **~400K** | **~800K** | **~1.5M** | **~3M** | **~4.5M** |

**结论**: F-Stack 在 RPS 测试中比标准 Linux Nginx 快 **4-9 倍**

### 7.4 带宽测试 (3.7KB 数据包)

| 配置 | 1核 | 2核 | 4核 | 8核 | 12核 |
|------|-----|-----|-----|-----|------|
| Linux Nginx | ~1.5Gbps | ~3Gbps | ~5Gbps | ~8Gbps | ~10Gbps |
| **F-Stack Nginx** | **~5Gbps** | **~10Gbps** | **~20Gbps** | **~35Gbps** | **~40Gbps** |

### 7.5 性能提升原因

1. **内核旁路**: 避免系统调用开销、上下文切换
2. **零拷贝**: 数据直接在用户空间处理
3. **轮询模式**: 避免中断开销
4. **CPU 亲和性**: 每个核心独立处理流量
5. **无锁设计**: 减少同步开销

---

## 8. 工具集

### 8.1 管理工具

| 工具 | 功能 | 使用示例 |
|------|------|----------|
| `ff_sysctl` | 查看/修改内核参数 | `ff_sysctl -p 0 net.inet.tcp.syncache.hashsize` |
| `ff_ifconfig` | 网络接口配置 | `ff_ifconfig -p 0 f-stack-0` |
| `ff_route` | 路由表管理 | `ff_route -p 0 -n get default` |
| `ff_netstat` | 网络统计 | `ff_netstat -p 0 -an` |
| `ff_arp` | ARP 表管理 | `ff_arp -p 0 -an` |
| `ff_top` | 性能监控 | `ff_top -p 0` |
| `ff_traffic` | 流量统计 | `ff_traffic -p 0` |
| `ff_ipfw` | 防火墙规则 | `ff_ipfw -p 0 list` |

### 8.2 使用说明

```bash
# -p 参数指定进程 ID
# 查看所有进程的 TCP 连接
for i in 0 1 2 3; do
    ff_netstat -p $i -an | grep ESTABLISHED
done
```

---

## 9. 集成应用

### 9.1 Nginx 集成

```bash
cd app/nginx-1.25.2
./configure --prefix=/usr/local/nginx_fstack --with-ff_module
make && make install

# 启动
/usr/local/nginx_fstack/sbin/nginx
```

**配置要点**:
- 使用 `ff_module` 编译选项
- 配置文件中设置 worker 进程数与 lcore 数匹配
- 支持 reuseport 提升性能

### 9.2 Redis 集成

```bash
cd app/redis-6.2.6/deps/jemalloc
./autogen.sh
cd ../..
make && make install
```

---

## 10. 最佳实践

### 10.1 硬件要求

- **NIC**: 支持 DPDK 的网卡 (Intel 82599, X520, X540, X710, XL710 等)
- **CPU**: 多核 CPU，建议 NUMA 架构
- **内存**: 足够的 Hugepage 内存 (建议每核 1GB)

### 10.2 系统配置

```bash
# 1. 配置 Hugepages
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
mkdir -p /mnt/huge
mount -t hugetlbfs nodev /mnt/huge

# 2. 关闭 ASLR (多进程必需)
echo 0 > /proc/sys/kernel/randomize_va_space

# 3. 绑定网卡到 DPDK 驱动
modprobe uio
insmod dpdk/build/kernel/linux/igb_uio/igb_uio.ko
dpdk-devbind.py --bind=igb_uio eth0
```

### 10.3 应用开发建议

1. **使用 ff_* API**: 所有网络操作必须使用 F-Stack API
2. **非阻塞模式**: 始终设置 `FIONBIO`
3. **事件驱动**: 使用 epoll 或 kqueue 进行事件处理
4. **避免阻塞调用**: 不要在 loop 函数中使用阻塞操作
5. **内存管理**: 注意 mbuf 的生命周期管理

### 10.4 性能调优

```ini
# config.ini 优化建议
[dpdk]
nb_rxd=1024          # 增加接收描述符
nb_txd=1024          # 增加发送描述符
tx_offload=0x8000    # 启用 TSO

[freebsd.sysctl]
net.inet.tcp.syncache.hashsize=8192
net.inet.tcp.syncache.bucketlimit=200
net.inet.tcp.tcbhashsize=131072
kern.ipc.maxsockbuf=16777216
```

---

## 11. 限制与注意事项

### 11.1 已知限制

1. **网卡兼容性**: 仅支持 DPDK 兼容的网卡
2. **独占网卡**: 绑定到 DPDK 的网卡无法被内核使用
3. **应用改造**: 现有应用需要修改为使用 ff_* API
4. **调试困难**: 用户态网络栈调试比内核栈复杂
5. **KNI 开销**: 如需与内核通信，KNI 会带来额外开销

### 11.2 适用场景

✅ **适合**:
- 高性能 Web 服务器
- 负载均衡器
- DNS 服务器
- 代理服务器
- 需要处理大量短连接的场景

❌ **不适合**:
- 需要内核网络功能的应用
- 低流量场景
- 需要频繁与内核交互的应用

---

## 12. 结论

### 12.1 优势总结

| 优势 | 说明 |
|------|------|
| 极高性能 | 比标准 Linux 网络栈快 10-20 倍 |
| 成熟协议栈 | 基于 FreeBSD 13.0，功能完整 |
| 易于集成 | 提供 POSIX-like API |
| 多进程支持 | 可扩展到多核 |
| 生产验证 | 腾讯云多个产品使用 |

### 12.2 建议

1. **评估场景**: 确认应用是否需要如此高的网络性能
2. **硬件准备**: 确保有 DPDK 兼容的网卡
3. **渐进迁移**: 先在测试环境验证，再逐步迁移
4. **监控完善**: 建立完善的监控体系

### 12.3 总体评价

F-Stack 是一个成熟的高性能网络框架，特别适合需要处理大量网络连接的场景。其基于 DPDK 的内核旁路技术和 FreeBSD 协议栈的组合，提供了卓越的性能和完整的功能。对于有高性能网络需求的项目，F-Stack 是一个值得考虑的选择。

---

## 附录 A: 编译验证日志

```
DPDK 编译: 2677/2677 目标完成
F-Stack 库: libfstack.a (4,828,364 bytes)
示例程序: helloworld, helloworld_epoll 编译成功
```

## 附录 B: 目录结构

```
f-stack/
├── dpdk/           # DPDK 23.11.5 (745MB)
├── freebsd/        # FreeBSD 13.0 网络栈 (266MB)
├── lib/            # F-Stack 核心库 (13MB)
├── app/            # Nginx, Redis (21MB)
├── tools/          # 管理工具 (7.1MB)
├── example/        # 示例程序 (55MB)
├── adapter/        # 系统调用适配器
├── doc/            # 文档
└── config.ini      # 配置文件
```

## 附录 C: 参考资源

- GitHub: https://github.com/F-Stack/f-stack
- 官网: http://www.f-stack.org/
- DPDK: https://www.dpdk.org/
- FreeBSD: https://www.freebsd.org/

---

*报告生成时间: 2025-12-25 00:30 CST*


---

## 附录 D: 补充文档索引

本研究生成了以下补充文档，提供更详细的技术参考：

| 文档 | 文件名 | 内容 |
|------|--------|------|
| 配置参考手册 | `F-Stack_Configuration_Reference.md` | config.ini 完整配置说明、工具使用、高级 API |
| 版本历史 | `F-Stack_Release_History.md` | 版本更新日志、路线图、兼容性矩阵 |
| AWS EC2 部署指南 | `F-Stack_AWS_EC2_Deployment_Guide.md` | AWS 部署步骤、脚本、故障排除 |
| Demo 报告 | `F-Stack_Demo_Report.md` | 编译验证过程记录 |
| Benchmark 报告 | `F-Stack_Benchmark_Report.md` | 性能测试数据分析 |

## 附录 E: 编译验证详细日志

### E.1 DPDK 编译

```
配置命令: meson setup build
编译命令: ninja -C build
目标数量: 2677
编译结果: 成功
igb_uio 模块: 已生成
```

### E.2 F-Stack 库编译

```
编译命令: make
输出文件: libfstack.a
文件大小: 4,828,364 bytes
编译选项: -O2 -DINET -DINET6 -DTCPHPTS -DRATELIMIT -DFSTACK
```

### E.3 示例程序编译

```
helloworld (Kqueue): 28,765,832 bytes - 成功
helloworld_epoll (Epoll): 28,764,008 bytes - 成功
```

## 附录 F: 测试环境限制说明

当前测试环境为 AWS EC2 虚拟机 (Ubuntu 22.04)，存在以下限制：

1. **无物理网卡**: EC2 使用虚拟化网络，无法绑定到 DPDK
2. **无 Hugepages**: 未配置大页内存
3. **仅编译验证**: 无法进行实际运行测试

实际性能测试需要：
- 物理服务器或支持 SR-IOV 的虚拟机
- DPDK 兼容网卡 (Intel 82599, X520, X710, XL710 等)
- 配置 Hugepages (建议每核 1GB)
- 绑定网卡到 igb_uio 或 vfio-pci 驱动

---

*报告更新时间: 2025-12-25 13:50 CST*
