# F-Stack 版本历史与路线图

**版本**: F-Stack 1.25  
**日期**: 2025-12-25

---

## 1. 版本路线图 (Roadmap)

### 1.1 未来计划

| 功能 | 目标时间 | 状态 |
|------|----------|------|
| FreeBSD-15.0 支持 | 2026年4月前 | 计划中 |
| F-Stack 1.26 发布 | 2026年10月 | 计划中 |
| DPDK-24.11 支持 | 待定 | 计划中 |
| Redis-8 支持 | 待定 | 计划中 |

### 1.2 已完成功能

| 功能 | 状态 | 说明 |
|------|------|------|
| 中断模式 | ❌ 放弃 | epoll_wait 最小超时 1ms 不适合 F-Stack，使用 idle_sleep 替代 |
| 网络守护进程模式 | ✅ 完成 | F-Stack >= 1.23 支持 |
| SPDK 支持 | ❌ 放弃 | - |
| Cryptodev API (Intel QAT) | ✅ 完成 | F-Stack >= 1.24 Nginx 支持 |
| HTTP3 (QUIC) 支持 | ✅ 完成 | F-Stack >= 1.23 Nginx 支持 |

---

## 2. 版本历史

### 2.1 F-Stack v1.25 (2025.11) - 当前版本

**F-Stack 库更新:**
- 支持 CI 持续集成
- 修复 tx_csum_l4 卸载的 IP 类型标志
- 添加 TCP/UDP 回环支持
- 支持自定义安装前缀
- 禁用不支持 RSS 的硬件
- 添加 `__recv_chk/__read_chk/__recvfrom_chk`
- 修改 pci_whitelist 为 allow
- 支持 IP_TRANSPARENT 和 IPV6_TRANSPARENT socket 选项
- 添加 IPIP 协议的内部 IP 和端口流量导向
- 支持 IP_BIND_ADDRESS_NO_PORT
- 添加 ff_rss_check 表优化性能
- 添加 ff_log 模块
- 移除 rte_kni.ko 代码，仅保留 virtio

**Adapter 更新:**
- 修复 syscall 目录编译问题
- 添加 ld_preload 模式 fcntl 标志转换
- 添加 epoll 轮询模式，改善 RTT 延迟
- 添加 fork 支持
- 添加 select 接口支持
- 添加 accept4 支持

**DPDK:**
- 升级到 DPDK 23.11.5
- 修复 igb_uio.c 复制问题

**应用:**
- Nginx: 升级到 1.28.0
- Redis: 修复 Lua 安全漏洞 (CVE-2024-31449 等)

---

### 2.2 F-Stack v1.24 (2024.10)

**主要更新:**
- 恢复 vEth0 为 veth0
- 添加 kni 类型参数
- FF_FLOW_ISOLATE 支持 DPDK-22.11
- 添加 ff_stop_run API
- 添加 POSIX pthread_create/pthread_join
- 支持自动配置 VLAN 和路由
- 支持 KNI 速率限制
- DPDK 升级到 22.11.6
- Nginx stream 支持 transparent

---

### 2.3 F-Stack v1.23 (2023.09)

**主要更新:**
- 添加 FDIR 通用流规则
- 启用 -O2 优化
- 修复 RACK 和 BBR 内存泄漏
- Redis 支持 IPv6 监听
- 修复 GCC 11.3.0 编译错误
- 添加 LD_PRELOAD 适配器 (实验性)
- DPDK 升级到 21.11.5
- Nginx 升级到 1.25.2，支持 HTTP3 (实验性)

---

### 2.4 F-Stack v1.22 (2022.09)

**主要更新:**
- FreeBSD 升级到 13.0
- 支持 RACK 和 BBR TCP 栈
- 支持 HPTS (High Precision Timer System)
- 添加 lo 端口 127.0.0.1
- 修复 VXLAN 问题
- 支持零拷贝 ff_write
- 修复 bonding 问题
- 支持 FDIR
- 支持多虚拟 IPv4/IPv6 地址
- DPDK 升级到 20.11.6
- Redis 升级到 6.2.6

---

### 2.5 F-Stack v1.21 (2021.01)

**主要更新:**
- 修复 mbuf 释放后使用问题
- 添加 knictl 功能
- 添加对称 RSS 配置
- 添加 IPv6 网络地址参数
- 添加 ff_regist_pcblddr_fun
- 支持 rte_flow_isolate 多核
- IPFW 支持 IPv6
- 添加 ndp 工具
- DPDK 升级到 19.11.6

---

### 2.6 F-Stack v1.20 (2019.11)

**主要更新:**
- 添加 IPv6 支持
- 添加 `make install`
- 添加 FF_USE_PAGE_ARRAY 编译开关
- 添加 VLAN 支持
- 添加 bonding 支持
- Nginx 升级到 1.16.1
- Redis 升级到 5.0.5
- DPDK 升级到 18.11.5

---

### 2.7 F-Stack v1.13 (2019.11)

**主要更新:**
- 添加 ff_dup, ff_dup2 接口
- 支持 Container (Docker)
- 支持 VLAN
- 添加 traffic 工具
- DPDK 升级到 17.11.4

---

### 2.8 F-Stack v1.12 (2018.05)

**主要更新:**
- Nginx host event 支持
- 降低 timer CPU 使用率
- DPDK 升级到 17.11.2

---

### 2.9 F-Stack v1.11 (2017.11) - 首个公开版本

**初始功能:**
- Intel DPDK 网络 I/O 模块
- FreeBSD 网络协议栈
- NIC 卸载: checksum, TSO, VLAN
- 网络工具: sysctl, ifconfig, route, netstat, top
- 防火墙: ipfw
- Netgraph: ngctl
- POSIX-like API: socket, event
- 协程 API
- Python 绑定: pyfstack
- 应用: Nginx, Redis

---

## 3. 版本兼容性矩阵

| F-Stack | DPDK | FreeBSD | Nginx | Redis |
|---------|------|---------|-------|-------|
| 1.25 | 23.11.5 | 13.0 | 1.28.0 | 6.2.6 |
| 1.24 | 22.11.6 | 13.0 | 1.25.2 | 6.2.6 |
| 1.23 | 21.11.5 | 13.0 | 1.25.2 | 6.2.6 |
| 1.22 | 20.11.6 | 13.0 | 1.16.1 | 6.2.6 |
| 1.21 | 19.11.6 | 11.0 | 1.16.1 | 5.0.5 |
| 1.20 | 18.11.5 | 11.0 | 1.16.1 | 5.0.5 |

---

## 4. 升级注意事项

### 4.1 从 v1.24 升级到 v1.25

1. DPDK 从 22.11.6 升级到 23.11.5
2. Nginx 从 1.25.2 升级到 1.28.0
3. 移除了 rte_kni.ko，仅保留 virtio
4. pci_whitelist 改名为 allow

### 4.2 从 v1.22 升级到 v1.23+

1. 如需使用 HTTP3/QUIC，需要 Nginx 1.25.2+
2. LD_PRELOAD 适配器为实验性功能

### 4.3 从 v1.21 升级到 v1.22

1. FreeBSD 从 11.0 升级到 13.0
2. 如需使用 RACK/BBR，需设置 `hz=1000000`
3. 需要启用 `net.inet.tcp.hpts.skip_swi=1`

---

*版本历史文档生成时间: 2025-12-25*
