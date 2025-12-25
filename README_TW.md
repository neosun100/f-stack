[English](README.md) | [简体中文](README_CN.md) | [繁體中文](README_TW.md) | [日本語](README_JP.md)

<div align="center">

# F-Stack

![F-Stack](F-Stack.png)

[![Build Status](https://github.com/F-Stack/f-stack/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/F-Stack/f-stack/actions)
[![Version](https://img.shields.io/badge/version-1.25-blue.svg)](VERSION)
[![License](https://img.shields.io/badge/license-BSD-green.svg)](LICENSE)
[![DPDK](https://img.shields.io/badge/DPDK-23.11.5-orange.svg)](https://www.dpdk.org/)
[![FreeBSD](https://img.shields.io/badge/FreeBSD-13.0-red.svg)](https://www.freebsd.org/)

**基於 DPDK 的高效能使用者態網路框架**

[功能特性](#-功能特性) • [快速開始](#-快速開始) • [安裝部署](#-安裝部署) • [文件](#-文件) • [效能測試](#-效能測試)

</div>

---

## 📖 簡介

F-Stack 是騰訊雲開發的基於 DPDK 的開源高效能網路框架。它將 FreeBSD 13.0 網路協定棧移植到使用者空間，透過核心旁路技術實現超高網路效能。

### 核心指標

| 指標 | 數值 |
|------|------|
| 最大並發連線數 | **1000 萬** |
| 最大 RPS (每秒請求數) | **500 萬** |
| 最大 CPS (每秒連線數) | **100 萬** |
| 延遲降低 | 相比 Linux 核心 **10 倍** |

---

## ✨ 功能特性

- 🚀 **超高效能** - 比 Linux 核心網路快 10-20 倍
- 🔧 **POSIX 相容 API** - 使用 `ff_socket`、`ff_bind`、`ff_listen` 等輕鬆遷移
- 📦 **整合應用** - Nginx 1.28.0 和 Redis 6.2.6 開箱即用
- 🔄 **雙事件機制** - 同時支援 Epoll (Linux) 和 Kqueue (FreeBSD)
- 📈 **線性擴展** - 多程序架構支援多核擴展
- 🛡️ **完整 TCP/IP 協定棧** - 完整的 FreeBSD 13.0 網路棧，支援 IPv4/IPv6
- ⚡ **零拷貝 API** - 最小化資料拷貝開銷
- 🎛️ **進階 TCP** - 支援 RACK 和 BBR 擁塞控制

---

## 🚀 快速開始

### 前置條件

- Linux (Ubuntu 20.04+, CentOS 7+)
- DPDK 相容網卡 (Intel 82599, X520, X710, XL710 等)
- GCC 8+, Meson, Ninja, Python 3

### 一分鐘部署

```bash
# 複製儲存庫
git clone https://github.com/F-Stack/f-stack.git /data/f-stack
cd /data/f-stack

# 安裝依賴 (Ubuntu)
sudo apt install -y libnuma-dev libssl-dev meson ninja-build python3-pyelftools

# 編譯 DPDK
cd dpdk && meson build && ninja -C build && sudo ninja -C build install

# 設定大頁記憶體
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
sudo mkdir -p /mnt/huge && sudo mount -t hugetlbfs nodev /mnt/huge

# 編譯 F-Stack
export FF_PATH=/data/f-stack
cd $FF_PATH/lib && make

# 編譯範例
cd $FF_PATH/example && make
```

---

## 📦 安裝部署

### 方式一：原始碼編譯

#### 步驟 1：安裝依賴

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

#### 步驟 2：編譯 DPDK

```bash
cd /data/f-stack/dpdk
meson -Denable_kmods=true build
ninja -C build
sudo ninja -C build install
sudo ldconfig
```

#### 步驟 3：系統設定

```bash
# 大頁記憶體 (單 NUMA 節點)
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# 大頁記憶體 (NUMA)
echo 1024 | sudo tee /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
echo 1024 | sudo tee /sys/devices/system/node/node1/hugepages/hugepages-2048kB/nr_hugepages

# 掛載大頁記憶體
sudo mkdir -p /mnt/huge
sudo mount -t hugetlbfs nodev /mnt/huge

# 關閉 ASLR (多程序必需)
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

# 綁定網卡到 DPDK 驅動
sudo modprobe uio
sudo insmod /data/f-stack/dpdk/build/kernel/linux/igb_uio/igb_uio.ko
sudo python3 dpdk/usertools/dpdk-devbind.py --bind=igb_uio eth0
```

#### 步驟 4：編譯 F-Stack

```bash
export FF_PATH=/data/f-stack
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig
cd $FF_PATH/lib && make && sudo make install
```

### 方式二：Docker (實驗性)

```bash
# 建構映像
docker build -t f-stack:1.25 .

# 執行 (需要大頁記憶體和網卡直通)
docker run -d --privileged \
    -v /mnt/huge:/mnt/huge \
    -v /dev:/dev \
    --name f-stack \
    f-stack:1.25
```

---

## ⚙️ 設定說明

### config.ini 關鍵參數

```ini
[dpdk]
lcore_mask=1          # CPU 核心遮罩 (十六進位)
channel=4             # 記憶體通道數
promiscuous=1         # 混雜模式
numa_on=1             # NUMA 支援
tso=0                 # TCP 分段卸載
idle_sleep=0          # 閒置休眠 (微秒)

[port0]
addr=192.168.1.2      # IP 位址
netmask=255.255.255.0
broadcast=192.168.1.255
gateway=192.168.1.1

[freebsd.boot]
hz=100                # 計時器頻率 (RACK/BBR 需設為 1000000)

[freebsd.sysctl]
kern.ipc.somaxconn=32768
net.inet.tcp.cc.algorithm=cubic
```

完整設定指南請參閱 [F-Stack_Configuration_Reference.md](F-Stack_Configuration_Reference.md)。

---

## 💻 使用範例

### 基於 Epoll 的 HTTP 伺服器

```c
#include "ff_api.h"
#include "ff_epoll.h"

int loop(void *arg) {
    int nevents = ff_epoll_wait(epfd, events, MAX_EVENTS, 0);
    for (int i = 0; i < nevents; i++) {
        if (events[i].data.fd == sockfd) {
            int client = ff_accept(sockfd, NULL, NULL);
            // 新增到 epoll...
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

### 使用 F-Stack 執行 Nginx

```bash
cd app/nginx-1.25.2
./configure --prefix=/usr/local/nginx_fstack --with-ff_module
make && sudo make install
/usr/local/nginx_fstack/sbin/nginx
```

---

## 📊 效能測試

### 測試環境

- **網卡:** Intel XL710 40GbE QSFP+
- **CPU:** Intel Xeon E5-2670 v3 @ 2.30GHz
- **記憶體:** 128GB
- **系統:** CentOS 7.2

### 測試結果

| 指標 | Linux Nginx | F-Stack Nginx | 提升倍數 |
|------|-------------|---------------|----------|
| CPS (12核) | ~35K | ~600K | **17 倍** |
| RPS (12核) | ~500K | ~450 萬 | **9 倍** |
| 頻寬 | ~10 Gbps | ~40 Gbps | **4 倍** |

![CPS 測試](CPS.png)
![RPS 測試](RPS.png)
![頻寬測試](Bandwidth.png)

---

## 📚 文件

| 文件 | 說明 |
|------|------|
| [研究報告](F-Stack_Research_Report.md) | 框架全面分析 |
| [效能測試報告](F-Stack_Benchmark_Report.md) | 效能測試結果 |
| [設定參考](F-Stack_Configuration_Reference.md) | 完整 config.ini 指南 |
| [版本歷史](F-Stack_Release_History.md) | 版本更新日誌 |
| [AWS EC2 指南](F-Stack_AWS_EC2_Deployment_Guide.md) | 雲端部署指南 |
| [API 參考](doc/F-Stack_API_Reference.md) | API 文件 |

---

## 🛠️ 工具集

| 工具 | 用途 |
|------|------|
| `ff_sysctl` | 檢視/修改核心參數 |
| `ff_ifconfig` | 網路介面設定 |
| `ff_route` | 路由表管理 |
| `ff_netstat` | 網路統計 |
| `ff_top` | CPU 使用監控 |
| `ff_traffic` | 流量統計 |
| `ff_arp` | ARP 表管理 |
| `ff_ipfw` | 防火牆規則 |

---

## 🏗️ 專案結構

```
f-stack/
├── dpdk/           # DPDK 23.11.5
├── freebsd/        # FreeBSD 13.0 網路協定棧
├── lib/            # F-Stack 核心函式庫
├── app/            # Nginx 1.28.0, Redis 6.2.6
├── example/        # 範例程式
├── tools/          # 管理工具
├── adapter/        # LD_PRELOAD 適配器
├── doc/            # 文件
└── config.ini      # 設定檔
```

---

## 🤝 貢獻指南

歡迎貢獻！請參閱 [貢獻指南](CONTRIBUTING.md)。

1. Fork 本儲存庫
2. 建立特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交變更 (`git commit -m 'Add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 提交 Pull Request

---

## 📄 授權條款

本專案採用 BSD 授權條款 - 詳見 [LICENSE](LICENSE) 檔案。

---

## 🙏 致謝

- [DPDK](https://www.dpdk.org/) - 資料平面開發套件
- [FreeBSD](https://www.freebsd.org/) - 網路協定棧來源
- [騰訊雲](https://cloud.tencent.com/) - 原始開發團隊

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=F-Stack/f-stack&type=Date)](https://star-history.com/#F-Stack/f-stack)

## 📱 關注公眾號

![公眾號](https://img.aws.xin/uPic/扫码_搜索联合传播样式-标准色版.png)

---

<div align="center">
Made with ❤️ by F-Stack Team
</div>
