# F-Stack AWS EC2 部署指南

**版本**: F-Stack 1.25  
**日期**: 2025-12-25

---

## 1. 概述

本指南详细说明如何在 AWS EC2 上部署 F-Stack。

**重要提示**: F-Stack 需要 DPDK 兼容的网卡。在 AWS EC2 上，需要使用支持 ENA (Elastic Network Adapter) 或 SR-IOV 的实例类型。

---

## 2. 支持的 EC2 实例类型

### 2.1 推荐实例类型

| 实例类型 | 网络性能 | 说明 |
|----------|----------|------|
| c5n.* | 最高 100 Gbps | 网络优化，推荐 |
| c5.* | 最高 25 Gbps | 计算优化 |
| m5n.* | 最高 100 Gbps | 通用网络优化 |
| r5n.* | 最高 100 Gbps | 内存优化网络增强 |
| i3en.* | 最高 100 Gbps | 存储优化 |

### 2.2 网卡要求

- ENA (Elastic Network Adapter) - 大多数新实例
- Intel 82599 VF (SR-IOV) - 部分旧实例

---

## 3. 快速部署脚本 (RedHat/CentOS 7.3)

```bash
#!/bin/bash
# F-Stack 一分钟部署脚本

sudo -i

# 1. 安装依赖
yum install -y git gcc openssl-devel kernel-devel-$(uname -r) bc \
    numactl-devel mkdir make net-tools vim pciutils iproute \
    pcre-devel zlib-devel elfutils-libelf-devel meson

# 2. 克隆 F-Stack
mkdir -p /data/f-stack
git clone https://github.com/F-Stack/f-stack.git /data/f-stack

# 3. 安装 Python 依赖
pip3 install pyelftools --upgrade

# 4. 编译 DPDK
cd /data/f-stack/dpdk
meson -Denable_kmods=true build
ninja -C build
ninja -C build install

# 5. 配置 Hugepages
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
mkdir -p /mnt/huge
mount -t hugetlbfs nodev /mnt/huge

# 6. 关闭 ASLR (多进程必需)
echo 0 > /proc/sys/kernel/randomize_va_space

# 7. 加载内核模块
modprobe uio
modprobe hwmon
insmod build/kernel/linux/igb_uio/igb_uio.ko

# 8. 获取当前网络配置
export myaddr=$(ifconfig eth0 | grep "inet" | grep -v ":" | awk '{print $2}')
export mymask=$(ifconfig eth0 | grep "netmask" | awk '{print $4}')
export mybc=$(ifconfig eth0 | grep "broadcast" | awk '{print $6}')
export myhw=$(ifconfig eth0 | grep "ether" | awk '{print $2}')
export mygw=$(route -n | grep "0.0.0.0" | grep eth0 | grep UG | awk '{print $2}')

# 9. 更新 F-Stack 配置
sed "s/addr=192.168.1.2/addr=${myaddr}/" -i /data/f-stack/config.ini
sed "s/netmask=255.255.255.0/netmask=${mymask}/" -i /data/f-stack/config.ini
sed "s/broadcast=192.168.1.255/broadcast=${mybc}/" -i /data/f-stack/config.ini
sed "s/gateway=192.168.1.1/gateway=${mygw}/" -i /data/f-stack/config.ini

# 10. 启用 KNI (用于管理流量)
sed "s/#\[kni\]/\[kni\]/" -i /data/f-stack/config.ini
sed "s/#enable=1/enable=1/" -i /data/f-stack/config.ini
sed "s/#method=reject/method=reject/" -i /data/f-stack/config.ini
sed "s/#tcp_port=80/tcp_port=80/" -i /data/f-stack/config.ini
sed "s/#vlanstrip=1/vlanstrip=1/" -i /data/f-stack/config.ini

# 11. 升级 pkg-config (如果版本 < 0.28)
cd /data/
wget https://pkg-config.freedesktop.org/releases/pkg-config-0.29.2.tar.gz
tar xzvf pkg-config-0.29.2.tar.gz
cd pkg-config-0.29.2
./configure --with-internal-glib
make && make install
mv /usr/bin/pkg-config /usr/bin/pkg-config.bak
ln -s /usr/local/bin/pkg-config /usr/bin/pkg-config

# 12. 编译 F-Stack 库
export FF_PATH=/data/f-stack
export PKG_CONFIG_PATH=/usr/lib64/pkgconfig:/usr/local/lib64/pkgconfig:/usr/lib/pkgconfig
cd /data/f-stack/lib
make

# 13. 编译 Nginx
cd ../app/nginx-1.25.2
./configure --prefix=/usr/local/nginx_fstack --with-ff_module
make && make install

# 14. 复制配置文件
cp /data/f-stack/config.ini /usr/local/nginx_fstack/conf/f-stack.conf

echo "F-Stack 编译完成！"
echo "请在脚本中执行以下命令绑定网卡并启动 Nginx:"
echo "  ifconfig eth0 down"
echo "  python /data/f-stack/dpdk/usertools/dpdk-devbind.py --bind=igb_uio eth0"
echo "  /usr/local/nginx_fstack/sbin/nginx"
```

---

## 4. 网卡绑定与启动

**警告**: 绑定网卡后将失去 SSH 连接，必须在脚本中执行！

```bash
#!/bin/bash
# start_fstack.sh - 必须作为脚本执行

# 保存网络配置
export myaddr=$(ifconfig eth0 | grep "inet" | grep -v ":" | awk '{print $2}')
export mymask=$(ifconfig eth0 | grep "netmask" | awk '{print $4}')
export mybc=$(ifconfig eth0 | grep "broadcast" | awk '{print $6}')
export myhw=$(ifconfig eth0 | grep "ether" | awk '{print $2}')
export mygw=$(route -n | grep "0.0.0.0" | grep eth0 | grep UG | awk '{print $2}')

# 绑定网卡到 DPDK
ifconfig eth0 down
python /data/f-stack/dpdk/usertools/dpdk-devbind.py --bind=igb_uio eth0

# 启动 Nginx
/usr/local/nginx_fstack/sbin/nginx

# 等待 F-Stack 初始化
sleep 10

# 配置 KNI 虚拟接口 (用于管理)
ifconfig veth0 ${myaddr} netmask ${mymask} broadcast ${mybc} hw ether ${myhw}
route add -net 0.0.0.0 gw ${mygw} dev veth0

echo "F-Stack Nginx 已启动！"
```

---

## 5. Ubuntu 22.04 部署

```bash
#!/bin/bash
# Ubuntu 22.04 部署脚本

sudo apt update
sudo apt install -y git gcc make libssl-dev libnuma-dev \
    pkg-config python3 python3-pip meson ninja-build \
    linux-headers-$(uname -r)

pip3 install pyelftools

# 克隆并编译
mkdir -p /data/f-stack
git clone https://github.com/F-Stack/f-stack.git /data/f-stack

cd /data/f-stack/dpdk
meson -Denable_kmods=true build
ninja -C build
sudo ninja -C build install

# 配置 hugepages
sudo bash -c 'echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages'
sudo mkdir -p /mnt/huge
sudo mount -t hugetlbfs nodev /mnt/huge

# 关闭 ASLR
sudo bash -c 'echo 0 > /proc/sys/kernel/randomize_va_space'

# 编译 F-Stack
export FF_PATH=/data/f-stack
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig
cd /data/f-stack/lib
make

# 编译示例
cd /data/f-stack/example
make
```

---

## 6. 持久化配置

### 6.1 Hugepages 持久化

编辑 `/etc/sysctl.conf`:
```
vm.nr_hugepages=1024
```

编辑 `/etc/fstab`:
```
nodev /mnt/huge hugetlbfs defaults 0 0
```

### 6.2 ASLR 持久化禁用

编辑 `/etc/sysctl.conf`:
```
kernel.randomize_va_space=0
```

### 6.3 内核模块自动加载

创建 `/etc/modules-load.d/dpdk.conf`:
```
uio
```

---

## 7. 故障排除

### 7.1 常见问题

| 问题 | 解决方案 |
|------|----------|
| Hugepages 不足 | 增加 `nr_hugepages` 值 |
| 网卡绑定失败 | 检查网卡是否支持 DPDK |
| 编译错误 | 检查依赖是否完整安装 |
| 启动失败 | 检查 config.ini 配置 |

### 7.2 检查命令

```bash
# 检查 hugepages
cat /proc/meminfo | grep Huge

# 检查网卡绑定状态
dpdk-devbind.py --status

# 检查 DPDK 安装
pkg-config --modversion libdpdk

# 检查内核模块
lsmod | grep uio
```

---

## 8. 安全组配置

确保 AWS 安全组允许以下流量:

| 类型 | 端口 | 说明 |
|------|------|------|
| SSH | 22 | 管理访问 (通过 KNI) |
| HTTP | 80 | Web 服务 |
| HTTPS | 443 | 安全 Web 服务 |
| 自定义 | 按需 | 应用端口 |

---

## 9. 性能优化建议

### 9.1 实例配置

- 使用 c5n 或 m5n 系列获得最佳网络性能
- 启用增强型网络 (ENA)
- 使用 Placement Group 减少延迟

### 9.2 系统配置

```bash
# 禁用 CPU 频率调节
for i in /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; do
    echo performance > $i
done

# 禁用透明大页
echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

---

*AWS EC2 部署指南生成时间: 2025-12-25*
