[English](README.md) | [简体中文](README_CN.md) | [繁體中文](README_TW.md) | [日本語](README_JP.md)

<div align="center">

# F-Stack

![F-Stack](F-Stack.png)

[![Build Status](https://github.com/F-Stack/f-stack/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/F-Stack/f-stack/actions)
[![Version](https://img.shields.io/badge/version-1.25-blue.svg)](VERSION)
[![License](https://img.shields.io/badge/license-BSD-green.svg)](LICENSE)
[![DPDK](https://img.shields.io/badge/DPDK-23.11.5-orange.svg)](https://www.dpdk.org/)
[![FreeBSD](https://img.shields.io/badge/FreeBSD-13.0-red.svg)](https://www.freebsd.org/)

**基于 DPDK 的高性能用户态网络框架**

[功能特性](#-功能特性) • [快速开始](#-快速开始) • [安装部署](#-安装部署) • [文档](#-文档) • [性能测试](#-性能测试)

</div>

---

## 📖 简介

F-Stack 是腾讯云开发的基于 DPDK 的开源高性能网络框架。它将 FreeBSD 13.0 网络协议栈移植到用户空间，通过内核旁路技术实现超高网络性能。

### 核心指标

| 指标 | 数值 |
|------|------|
| 最大并发连接数 | **1000 万** |
| 最大 RPS (每秒请求数) | **500 万** |
| 最大 CPS (每秒连接数) | **100 万** |
| 延迟降低 | 相比 Linux 内核 **10 倍** |

---

## ✨ 功能特性

- 🚀 **超高性能** - 比 Linux 内核网络快 10-20 倍
- 🔧 **POSIX 兼容 API** - 使用 `ff_socket`、`ff_bind`、`ff_listen` 等轻松迁移
- 📦 **集成应用** - Nginx 1.28.0 和 Redis 6.2.6 开箱即用
- 🔄 **双事件机制** - 同时支持 Epoll (Linux) 和 Kqueue (FreeBSD)
- 📈 **线性扩展** - 多进程架构支持多核扩展
- 🛡️ **完整 TCP/IP 协议栈** - 完整的 FreeBSD 13.0 网络栈，支持 IPv4/IPv6
- ⚡ **零拷贝 API** - 最小化数据拷贝开销
- 🎛️ **高级 TCP** - 支持 RACK 和 BBR 拥塞控制

---

## 🚀 快速开始

### 前置条件

- Linux (Ubuntu 20.04+, CentOS 7+)
- DPDK 兼容网卡 (Intel 82599, X520, X710, XL710 等)
- GCC 8+, Meson, Ninja, Python 3

### 一分钟部署

```bash
# 克隆仓库
git clone https://github.com/F-Stack/f-stack.git /data/f-stack
cd /data/f-stack

# 安装依赖 (Ubuntu)
sudo apt install -y libnuma-dev libssl-dev meson ninja-build python3-pyelftools

# 编译 DPDK
cd dpdk && meson build && ninja -C build && sudo ninja -C build install

# 配置大页内存
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
sudo mkdir -p /mnt/huge && sudo mount -t hugetlbfs nodev /mnt/huge

# 编译 F-Stack
export FF_PATH=/data/f-stack
cd $FF_PATH/lib && make

# 编译示例
cd $FF_PATH/example && make
```

---

## 📦 安装部署

### 方式一：源码编译

#### 步骤 1：安装依赖

**Ubuntu/Debian:**
```bash
sudo apt install -y git gcc make libssl-dev libnuma-dev \
    meson ninja-build python3-pyelftools linux-headers-$(uname -r)
```

**CentOS/RHEL:**
```bash
sudo yum install -y git gcc make openssl-devel numactl-devel \
    meson ninja-build python3-pip kernel-devel-$(uname -r)
pip3 install pyelftools
```

#### 步骤 2：编译 DPDK

```bash
cd /data/f-stack/dpdk
meson -Denable_kmods=true build
ninja -C build
sudo ninja -C build install
sudo ldconfig
```

#### 步骤 3：系统配置

```bash
# 大页内存 (单 NUMA 节点)
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# 大页内存 (NUMA)
echo 1024 | sudo tee /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
echo 1024 | sudo tee /sys/devices/system/node/node1/hugepages/hugepages-2048kB/nr_hugepages

# 挂载大页内存
sudo mkdir -p /mnt/huge
sudo mount -t hugetlbfs nodev /mnt/huge

# 关闭 ASLR (多进程必需)
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

# 绑定网卡到 DPDK 驱动
sudo modprobe uio
sudo insmod /data/f-stack/dpdk/build/kernel/linux/igb_uio/igb_uio.ko
sudo python3 dpdk/usertools/dpdk-devbind.py --bind=igb_uio eth0
```

#### 步骤 4：编译 F-Stack

```bash
export FF_PATH=/data/f-stack
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig
cd $FF_PATH/lib && make && sudo make install
```

### 方式二：Docker (实验性)

```bash
# 构建镜像
docker build -t f-stack:1.25 .

# 运行 (需要大页内存和网卡直通)
docker run -d --privileged \
    -v /mnt/huge:/mnt/huge \
    -v /dev:/dev \
    --name f-stack \
    f-stack:1.25
```

---

## ⚙️ 配置说明

### config.ini 关键参数

```ini
[dpdk]
lcore_mask=1          # CPU 核心掩码 (十六进制)
channel=4             # 内存通道数
promiscuous=1         # 混杂模式
numa_on=1             # NUMA 支持
tso=0                 # TCP 分段卸载
idle_sleep=0          # 空闲休眠 (微秒)

[port0]
addr=192.168.1.2      # IP 地址
netmask=255.255.255.0
broadcast=192.168.1.255
gateway=192.168.1.1

[freebsd.boot]
hz=100                # 定时器频率 (RACK/BBR 需设为 1000000)

[freebsd.sysctl]
kern.ipc.somaxconn=32768
net.inet.tcp.cc.algorithm=cubic
```

完整配置指南请参阅 [F-Stack_Configuration_Reference.md](F-Stack_Configuration_Reference.md)。

---

## 💻 使用示例

### 基于 Epoll 的 HTTP 服务器

```c
#include "ff_api.h"
#include "ff_epoll.h"

int loop(void *arg) {
    int nevents = ff_epoll_wait(epfd, events, MAX_EVENTS, 0);
    for (int i = 0; i < nevents; i++) {
        if (events[i].data.fd == sockfd) {
            int client = ff_accept(sockfd, NULL, NULL);
            // 添加到 epoll...
        } else {
            ff_read(events[i].data.fd, buf, sizeof(buf));
            ff_write(events[i].data.fd, response, len);
        }
    }
    return 0;
}

int main(int argc, char *argv[]) {
    ff_init(argc, argv);
    
    sockfd = ff_socket(AF_INET, SOCK_STREAM, 0);
    ff_bind(sockfd, (struct linux_sockaddr *)&addr, sizeof(addr));
    ff_listen(sockfd, 512);
    
    epfd = ff_epoll_create(0);
    ff_epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &ev);
    
    ff_run(loop, NULL);
    return 0;
}
```

### 使用 F-Stack 运行 Nginx

```bash
cd app/nginx-1.25.2
./configure --prefix=/usr/local/nginx_fstack --with-ff_module
make && sudo make install
/usr/local/nginx_fstack/sbin/nginx
```

---

## 📊 性能测试

### 测试环境

- **网卡:** Intel XL710 40GbE QSFP+
- **CPU:** Intel Xeon E5-2670 v3 @ 2.30GHz
- **内存:** 128GB
- **系统:** CentOS 7.2

### 测试结果

| 指标 | Linux Nginx | F-Stack Nginx | 提升倍数 |
|------|-------------|---------------|----------|
| CPS (12核) | ~35K | ~600K | **17 倍** |
| RPS (12核) | ~500K | ~450 万 | **9 倍** |
| 带宽 | ~10 Gbps | ~40 Gbps | **4 倍** |

![CPS 测试](CPS.png)
![RPS 测试](RPS.png)
![带宽测试](Bandwidth.png)

---

## 📚 文档

| 文档 | 说明 |
|------|------|
| [研究报告](F-Stack_Research_Report.md) | 框架全面分析 |
| [性能测试报告](F-Stack_Benchmark_Report.md) | 性能测试结果 |
| [配置参考](F-Stack_Configuration_Reference.md) | 完整 config.ini 指南 |
| [版本历史](F-Stack_Release_History.md) | 版本更新日志 |
| [AWS EC2 指南](F-Stack_AWS_EC2_Deployment_Guide.md) | 云部署指南 |
| [API 参考](doc/F-Stack_API_Reference.md) | API 文档 |

---

## 🛠️ 工具集

| 工具 | 用途 |
|------|------|
| `ff_sysctl` | 查看/修改内核参数 |
| `ff_ifconfig` | 网络接口配置 |
| `ff_route` | 路由表管理 |
| `ff_netstat` | 网络统计 |
| `ff_top` | CPU 使用监控 |
| `ff_traffic` | 流量统计 |
| `ff_arp` | ARP 表管理 |
| `ff_ipfw` | 防火墙规则 |

---

## 🏗️ 项目结构

```
f-stack/
├── dpdk/           # DPDK 23.11.5
├── freebsd/        # FreeBSD 13.0 网络协议栈
├── lib/            # F-Stack 核心库
├── app/            # Nginx 1.28.0, Redis 6.2.6
├── example/        # 示例程序
├── tools/          # 管理工具
├── adapter/        # LD_PRELOAD 适配器
├── doc/            # 文档
└── config.ini      # 配置文件
```

---

## 🤝 贡献指南

欢迎贡献！请参阅 [贡献指南](CONTRIBUTING.md)。

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 提交 Pull Request

---

## 📄 许可证

本项目采用 BSD 许可证 - 详见 [LICENSE](LICENSE) 文件。

---

## 🙏 致谢

- [DPDK](https://www.dpdk.org/) - 数据平面开发套件
- [FreeBSD](https://www.freebsd.org/) - 网络协议栈来源
- [腾讯云](https://cloud.tencent.com/) - 原始开发团队

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=F-Stack/f-stack&type=Date)](https://star-history.com/#F-Stack/f-stack)

## 📱 关注公众号

![公众号](https://img.aws.xin/uPic/扫码_搜索联合传播样式-标准色版.png)

---

<div align="center">
Made with ❤️ by F-Stack Team
</div>
