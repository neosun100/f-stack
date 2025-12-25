# F-Stack Demo 报告

**日期**: 2025-12-25  
**版本**: F-Stack 1.25

---

## 1. Demo 概述

本报告记录了 F-Stack 框架的编译验证和示例程序构建过程。

## 2. 编译环境

| 项目 | 版本/信息 |
|------|-----------|
| 操作系统 | Ubuntu 22.04 LTS |
| 内核 | 6.8.0-1044-aws |
| GCC | 11.4.0 |
| DPDK | 23.11.5 |
| F-Stack | 1.25 |

## 3. 编译过程

### 3.1 DPDK 编译

```bash
cd /home/neo/upload/f-stack/dpdk
pip3 install pyelftools meson
meson setup build
ninja -C build
sudo ninja -C build install
```

**结果**: ✅ 成功
- 编译目标: 2677 个
- igb_uio 内核模块: 已生成

### 3.2 F-Stack 库编译

```bash
export FF_PATH=/home/neo/upload/f-stack
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig
cd $FF_PATH/lib
make
```

**结果**: ✅ 成功
- 输出: `libfstack.a` (4.8 MB)

### 3.3 示例程序编译

```bash
cd $FF_PATH/example

# Kqueue 版本
gcc -O0 -g -I${FF_PATH}/lib -include rte_config.h -march=native \
    -I/usr/local/include -DINET6 -o helloworld main.c \
    -L/usr/local/lib/x86_64-linux-gnu -L${FF_PATH}/lib \
    -Wl,--whole-archive -lfstack \
    $(pkg-config --libs --static libdpdk | sed 's/-Wl,--as-needed.*//') \
    -Wl,--no-whole-archive -lrt -lm -ldl -lcrypto -pthread -lnuma

# Epoll 版本
gcc -O0 -g -I${FF_PATH}/lib -include rte_config.h -march=native \
    -I/usr/local/include -DINET6 -o helloworld_epoll main_epoll.c \
    -L/usr/local/lib/x86_64-linux-gnu -L${FF_PATH}/lib \
    -Wl,--whole-archive -lfstack \
    $(pkg-config --libs --static libdpdk | sed 's/-Wl,--as-needed.*//') \
    -Wl,--no-whole-archive -lrt -lm -ldl -lcrypto -pthread -lnuma
```

**结果**: ✅ 成功
- `helloworld`: 28,765,832 bytes
- `helloworld_epoll`: 28,764,008 bytes

## 4. 示例程序说明

### 4.1 helloworld (Kqueue 版本)

基于 FreeBSD Kqueue 事件机制的 HTTP 服务器。

**核心代码流程**:
```c
ff_init(argc, argv);           // 初始化
sockfd = ff_socket(...);       // 创建 socket
ff_bind(sockfd, ...);          // 绑定
ff_listen(sockfd, ...);        // 监听
kq = ff_kqueue();              // 创建 kqueue
ff_run(loop, NULL);            // 运行
```

### 4.2 helloworld_epoll (Epoll 版本)

基于 Linux Epoll 事件机制的 HTTP 服务器。

**核心代码流程**:
```c
ff_init(argc, argv);           // 初始化
sockfd = ff_socket(...);       // 创建 socket
ff_bind(sockfd, ...);          // 绑定
ff_listen(sockfd, ...);        // 监听
epfd = ff_epoll_create(0);     // 创建 epoll
ff_run(loop, NULL);            // 运行
```

## 5. 运行说明

### 5.1 前置条件

由于当前环境是 AWS EC2 虚拟机，没有可用于 DPDK 的物理网卡，无法实际运行。

实际运行需要:
1. 物理服务器或支持 SR-IOV 的虚拟机
2. DPDK 兼容的网卡
3. 配置 Hugepages
4. 绑定网卡到 igb_uio 驱动

### 5.2 运行命令

```bash
# 配置 hugepages
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
mkdir -p /mnt/huge
mount -t hugetlbfs nodev /mnt/huge

# 关闭 ASLR
echo 0 > /proc/sys/kernel/randomize_va_space

# 绑定网卡
modprobe uio
insmod dpdk/build/kernel/linux/igb_uio/igb_uio.ko
dpdk-devbind.py --bind=igb_uio eth0

# 运行示例
./helloworld --conf ../config.ini --proc-type=primary --proc-id=0
```

## 6. 验证结果汇总

| 组件 | 状态 | 说明 |
|------|------|------|
| DPDK 编译 | ✅ | 2677 目标全部成功 |
| F-Stack 库 | ✅ | libfstack.a 生成 |
| helloworld | ✅ | Kqueue 版本编译成功 |
| helloworld_epoll | ✅ | Epoll 版本编译成功 |
| 实际运行 | ⚠️ | 需要物理网卡支持 |

## 7. 文件清单

```
/home/neo/upload/f-stack/
├── lib/libfstack.a              # F-Stack 静态库
├── example/helloworld           # Kqueue HTTP 服务器
├── example/helloworld_epoll     # Epoll HTTP 服务器
├── dpdk/build/                  # DPDK 编译输出
│   ├── lib/                     # DPDK 库文件
│   └── kernel/linux/igb_uio/    # 内核模块
└── config.ini                   # 配置文件
```

---

*Demo 报告生成时间: 2025-12-25*
