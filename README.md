[English](README.md) | [简体中文](README_CN.md) | [繁體中文](README_TW.md) | [日本語](README_JP.md)

<div align="center">

# F-Stack

![F-Stack](F-Stack.png)

[![Build Status](https://github.com/F-Stack/f-stack/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/F-Stack/f-stack/actions)
[![Version](https://img.shields.io/badge/version-1.25-blue.svg)](VERSION)
[![License](https://img.shields.io/badge/license-BSD-green.svg)](LICENSE)
[![DPDK](https://img.shields.io/badge/DPDK-23.11.5-orange.svg)](https://www.dpdk.org/)
[![FreeBSD](https://img.shields.io/badge/FreeBSD-13.0-red.svg)](https://www.freebsd.org/)

**High-Performance User-Space Network Framework Based on DPDK**

[Features](#-features) • [Quick Start](#-quick-start) • [Installation](#-installation) • [Documentation](#-documentation) • [Benchmark](#-benchmark)

</div>

---

## 📖 Introduction

F-Stack is an open-source high-performance network framework based on DPDK, developed by Tencent Cloud. It ports the FreeBSD 13.0 network stack to user space, achieving kernel bypass for ultra-high network performance.

### Key Metrics

| Metric | Value |
|--------|-------|
| Max Concurrent Connections | **10 Million** |
| Max RPS (Requests/Second) | **5 Million** |
| Max CPS (Connections/Second) | **1 Million** |
| Latency Reduction | **10x** vs Linux kernel |

---

## ✨ Features

- 🚀 **Ultra-High Performance** - 10-20x faster than Linux kernel networking
- 🔧 **POSIX-like API** - Easy migration with `ff_socket`, `ff_bind`, `ff_listen`, etc.
- 📦 **Integrated Applications** - Nginx 1.28.0 and Redis 6.2.6 ready to use
- 🔄 **Dual Event Mechanisms** - Support both Epoll (Linux) and Kqueue (FreeBSD)
- 📈 **Linear Scalability** - Multi-process architecture for multi-core scaling
- 🛡️ **Complete TCP/IP Stack** - Full FreeBSD 13.0 network stack with IPv4/IPv6
- ⚡ **Zero-Copy API** - Minimize data copying overhead
- 🎛️ **Advanced TCP** - RACK and BBR congestion control support

---

## 🚀 Quick Start

### Prerequisites

- Linux (Ubuntu 20.04+, CentOS 7+)
- DPDK-compatible NIC (Intel 82599, X520, X710, XL710, etc.)
- GCC 8+, Meson, Ninja, Python 3

### One-Minute Setup

```bash
# Clone repository
git clone https://github.com/F-Stack/f-stack.git /data/f-stack
cd /data/f-stack

# Install dependencies (Ubuntu)
sudo apt install -y libnuma-dev libssl-dev meson ninja-build python3-pyelftools

# Build DPDK
cd dpdk && meson build && ninja -C build && sudo ninja -C build install

# Configure hugepages
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
sudo mkdir -p /mnt/huge && sudo mount -t hugetlbfs nodev /mnt/huge

# Build F-Stack
export FF_PATH=/data/f-stack
cd $FF_PATH/lib && make

# Build example
cd $FF_PATH/example && make
```

---

## 📦 Installation

### Method 1: Build from Source

#### Step 1: Install Dependencies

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

#### Step 2: Build DPDK

```bash
cd /data/f-stack/dpdk
meson -Denable_kmods=true build
ninja -C build
sudo ninja -C build install
sudo ldconfig
```

#### Step 3: Configure System

```bash
# Hugepages (single NUMA node)
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Hugepages (NUMA)
echo 1024 | sudo tee /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
echo 1024 | sudo tee /sys/devices/system/node/node1/hugepages/hugepages-2048kB/nr_hugepages

# Mount hugepages
sudo mkdir -p /mnt/huge
sudo mount -t hugetlbfs nodev /mnt/huge

# Disable ASLR (required for multi-process)
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

# Bind NIC to DPDK driver
sudo modprobe uio
sudo insmod /data/f-stack/dpdk/build/kernel/linux/igb_uio/igb_uio.ko
sudo python3 dpdk/usertools/dpdk-devbind.py --bind=igb_uio eth0
```

#### Step 4: Build F-Stack

```bash
export FF_PATH=/data/f-stack
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig
cd $FF_PATH/lib && make && sudo make install
```

### Method 2: Docker (Experimental)

```bash
# Build image
docker build -t f-stack:1.25 .

# Run with hugepages and NIC passthrough
docker run -d --privileged \
    -v /mnt/huge:/mnt/huge \
    -v /dev:/dev \
    --name f-stack \
    f-stack:1.25
```

---

## ⚙️ Configuration

### config.ini Key Parameters

```ini
[dpdk]
lcore_mask=1          # CPU core mask (hex)
channel=4             # Memory channels
promiscuous=1         # Promiscuous mode
numa_on=1             # NUMA support
tso=0                 # TCP Segmentation Offload
idle_sleep=0          # Sleep when idle (microseconds)

[port0]
addr=192.168.1.2      # IP address
netmask=255.255.255.0
broadcast=192.168.1.255
gateway=192.168.1.1

[freebsd.boot]
hz=100                # Timer frequency (1000000 for RACK/BBR)

[freebsd.sysctl]
kern.ipc.somaxconn=32768
net.inet.tcp.cc.algorithm=cubic
```

See [F-Stack_Configuration_Reference.md](F-Stack_Configuration_Reference.md) for complete configuration guide.

---

## 💻 Usage Examples

### Epoll-based HTTP Server

```c
#include "ff_api.h"
#include "ff_epoll.h"

int loop(void *arg) {
    int nevents = ff_epoll_wait(epfd, events, MAX_EVENTS, 0);
    for (int i = 0; i < nevents; i++) {
        if (events[i].data.fd == sockfd) {
            int client = ff_accept(sockfd, NULL, NULL);
            // Add to epoll...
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

### Run Nginx with F-Stack

```bash
cd app/nginx-1.25.2
./configure --prefix=/usr/local/nginx_fstack --with-ff_module
make && sudo make install
/usr/local/nginx_fstack/sbin/nginx
```

---

## 📊 Benchmark

### Test Environment

- **NIC:** Intel XL710 40GbE QSFP+
- **CPU:** Intel Xeon E5-2670 v3 @ 2.30GHz
- **Memory:** 128GB
- **OS:** CentOS 7.2

### Results

| Metric | Linux Nginx | F-Stack Nginx | Improvement |
|--------|-------------|---------------|-------------|
| CPS (12 cores) | ~35K | ~600K | **17x** |
| RPS (12 cores) | ~500K | ~4.5M | **9x** |
| Bandwidth | ~10 Gbps | ~40 Gbps | **4x** |

![CPS Benchmark](CPS.png)
![RPS Benchmark](RPS.png)
![Bandwidth Benchmark](Bandwidth.png)

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [Research Report](F-Stack_Research_Report.md) | Comprehensive framework analysis |
| [Benchmark Report](F-Stack_Benchmark_Report.md) | Performance test results |
| [Configuration Reference](F-Stack_Configuration_Reference.md) | Complete config.ini guide |
| [Release History](F-Stack_Release_History.md) | Version changelog |
| [AWS EC2 Guide](F-Stack_AWS_EC2_Deployment_Guide.md) | Cloud deployment guide |
| [API Reference](doc/F-Stack_API_Reference.md) | API documentation |

---

## 🛠️ Tools

| Tool | Usage |
|------|-------|
| `ff_sysctl` | View/modify kernel parameters |
| `ff_ifconfig` | Network interface configuration |
| `ff_route` | Routing table management |
| `ff_netstat` | Network statistics |
| `ff_top` | CPU usage monitoring |
| `ff_traffic` | Traffic statistics |
| `ff_arp` | ARP table management |
| `ff_ipfw` | Firewall rules |

---

## 🏗️ Project Structure

```
f-stack/
├── dpdk/           # DPDK 23.11.5
├── freebsd/        # FreeBSD 13.0 network stack
├── lib/            # F-Stack core library
├── app/            # Nginx 1.28.0, Redis 6.2.6
├── example/        # Demo applications
├── tools/          # Management tools
├── adapter/        # LD_PRELOAD adapter
├── doc/            # Documentation
└── config.ini      # Configuration file
```

---

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md).

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the BSD License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [DPDK](https://www.dpdk.org/) - Data Plane Development Kit
- [FreeBSD](https://www.freebsd.org/) - Network stack source
- [Tencent Cloud](https://cloud.tencent.com/) - Original development team

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=F-Stack/f-stack&type=Date)](https://star-history.com/#F-Stack/f-stack)

## 📱 Follow Us

![WeChat](https://img.aws.xin/uPic/扫码_搜索联合传播样式-标准色版.png)

---

<div align="center">
Made with ❤️ by F-Stack Team
</div>
