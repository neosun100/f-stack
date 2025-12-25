[English](README.md) | [简体中文](README_CN.md) | [繁體中文](README_TW.md) | [日本語](README_JP.md)

<div align="center">

# F-Stack

![F-Stack](F-Stack.png)

[![Build Status](https://github.com/F-Stack/f-stack/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/F-Stack/f-stack/actions)
[![Version](https://img.shields.io/badge/version-1.25-blue.svg)](VERSION)
[![License](https://img.shields.io/badge/license-BSD-green.svg)](LICENSE)
[![DPDK](https://img.shields.io/badge/DPDK-23.11.5-orange.svg)](https://www.dpdk.org/)
[![FreeBSD](https://img.shields.io/badge/FreeBSD-13.0-red.svg)](https://www.freebsd.org/)

**DPDKベースの高性能ユーザースペースネットワークフレームワーク**

[機能](#-機能) • [クイックスタート](#-クイックスタート) • [インストール](#-インストール) • [ドキュメント](#-ドキュメント) • [ベンチマーク](#-ベンチマーク)

</div>

---

## 📖 概要

F-Stackは、Tencent Cloudが開発したDPDKベースのオープンソース高性能ネットワークフレームワークです。FreeBSD 13.0のネットワークスタックをユーザースペースに移植し、カーネルバイパス技術により超高性能ネットワーキングを実現します。

### 主要指標

| 指標 | 値 |
|------|------|
| 最大同時接続数 | **1000万** |
| 最大RPS（リクエスト/秒） | **500万** |
| 最大CPS（接続/秒） | **100万** |
| レイテンシ削減 | Linuxカーネル比 **10倍** |

---

## ✨ 機能

- 🚀 **超高性能** - Linuxカーネルネットワーキングより10-20倍高速
- 🔧 **POSIX互換API** - `ff_socket`、`ff_bind`、`ff_listen`などで簡単に移行
- 📦 **統合アプリケーション** - Nginx 1.28.0とRedis 6.2.6がすぐに使用可能
- 🔄 **デュアルイベント機構** - Epoll（Linux）とKqueue（FreeBSD）の両方をサポート
- 📈 **リニアスケーリング** - マルチプロセスアーキテクチャによるマルチコアスケーリング
- 🛡️ **完全なTCP/IPスタック** - IPv4/IPv6対応の完全なFreeBSD 13.0ネットワークスタック
- ⚡ **ゼロコピーAPI** - データコピーオーバーヘッドを最小化
- 🎛️ **高度なTCP** - RACKとBBR輻輳制御をサポート

---

## 🚀 クイックスタート

### 前提条件

- Linux（Ubuntu 20.04+、CentOS 7+）
- DPDK対応NIC（Intel 82599、X520、X710、XL710など）
- GCC 8+、Meson、Ninja、Python 3

### 1分間セットアップ

```bash
# リポジトリをクローン
git clone https://github.com/F-Stack/f-stack.git /data/f-stack
cd /data/f-stack

# 依存関係をインストール（Ubuntu）
sudo apt install -y libnuma-dev libssl-dev meson ninja-build python3-pyelftools

# DPDKをビルド
cd dpdk && meson build && ninja -C build && sudo ninja -C build install

# Hugepagesを設定
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
sudo mkdir -p /mnt/huge && sudo mount -t hugetlbfs nodev /mnt/huge

# F-Stackをビルド
export FF_PATH=/data/f-stack
cd $FF_PATH/lib && make

# サンプルをビルド
cd $FF_PATH/example && make
```

---

## 📦 インストール

### 方法1：ソースからビルド

#### ステップ1：依存関係のインストール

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

#### ステップ2：DPDKのビルド

```bash
cd /data/f-stack/dpdk
meson -Denable_kmods=true build
ninja -C build
sudo ninja -C build install
sudo ldconfig
```

#### ステップ3：システム設定

```bash
# Hugepages（シングルNUMAノード）
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Hugepages（NUMA）
echo 1024 | sudo tee /sys/devices/system/node/node0/hugepages/hugepages-2048kB/nr_hugepages
echo 1024 | sudo tee /sys/devices/system/node/node1/hugepages/hugepages-2048kB/nr_hugepages

# Hugepagesをマウント
sudo mkdir -p /mnt/huge
sudo mount -t hugetlbfs nodev /mnt/huge

# ASLRを無効化（マルチプロセスに必要）
echo 0 | sudo tee /proc/sys/kernel/randomize_va_space

# NICをDPDKドライバにバインド
sudo modprobe uio
sudo insmod /data/f-stack/dpdk/build/kernel/linux/igb_uio/igb_uio.ko
sudo python3 dpdk/usertools/dpdk-devbind.py --bind=igb_uio eth0
```

#### ステップ4：F-Stackのビルド

```bash
export FF_PATH=/data/f-stack
export PKG_CONFIG_PATH=/usr/local/lib/x86_64-linux-gnu/pkgconfig
cd $FF_PATH/lib && make && sudo make install
```

### 方法2：Docker（実験的）

```bash
# イメージをビルド
docker build -t f-stack:1.25 .

# 実行（HugepagesとNICパススルーが必要）
docker run -d --privileged \
    -v /mnt/huge:/mnt/huge \
    -v /dev:/dev \
    --name f-stack \
    f-stack:1.25
```

---

## ⚙️ 設定

### config.ini 主要パラメータ

```ini
[dpdk]
lcore_mask=1          # CPUコアマスク（16進数）
channel=4             # メモリチャネル数
promiscuous=1         # プロミスキャスモード
numa_on=1             # NUMAサポート
tso=0                 # TCPセグメンテーションオフロード
idle_sleep=0          # アイドル時スリープ（マイクロ秒）

[port0]
addr=192.168.1.2      # IPアドレス
netmask=255.255.255.0
broadcast=192.168.1.255
gateway=192.168.1.1

[freebsd.boot]
hz=100                # タイマー周波数（RACK/BBRには1000000を設定）

[freebsd.sysctl]
kern.ipc.somaxconn=32768
net.inet.tcp.cc.algorithm=cubic
```

完全な設定ガイドは [F-Stack_Configuration_Reference.md](F-Stack_Configuration_Reference.md) を参照してください。

---

## 💻 使用例

### EpollベースのHTTPサーバー

```c
#include "ff_api.h"
#include "ff_epoll.h"

int loop(void *arg) {
    int nevents = ff_epoll_wait(epfd, events, MAX_EVENTS, 0);
    for (int i = 0; i < nevents; i++) {
        if (events[i].data.fd == sockfd) {
            int client = ff_accept(sockfd, NULL, NULL);
            // epollに追加...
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

### F-StackでNginxを実行

```bash
cd app/nginx-1.25.2
./configure --prefix=/usr/local/nginx_fstack --with-ff_module
make && sudo make install
/usr/local/nginx_fstack/sbin/nginx
```

---

## 📊 ベンチマーク

### テスト環境

- **NIC:** Intel XL710 40GbE QSFP+
- **CPU:** Intel Xeon E5-2670 v3 @ 2.30GHz
- **メモリ:** 128GB
- **OS:** CentOS 7.2

### 結果

| 指標 | Linux Nginx | F-Stack Nginx | 改善率 |
|------|-------------|---------------|--------|
| CPS（12コア） | ~35K | ~600K | **17倍** |
| RPS（12コア） | ~500K | ~450万 | **9倍** |
| 帯域幅 | ~10 Gbps | ~40 Gbps | **4倍** |

![CPSベンチマーク](CPS.png)
![RPSベンチマーク](RPS.png)
![帯域幅ベンチマーク](Bandwidth.png)

---

## 📚 ドキュメント

| ドキュメント | 説明 |
|--------------|------|
| [研究レポート](F-Stack_Research_Report.md) | フレームワークの包括的分析 |
| [ベンチマークレポート](F-Stack_Benchmark_Report.md) | 性能テスト結果 |
| [設定リファレンス](F-Stack_Configuration_Reference.md) | 完全なconfig.iniガイド |
| [リリース履歴](F-Stack_Release_History.md) | バージョン変更履歴 |
| [AWS EC2ガイド](F-Stack_AWS_EC2_Deployment_Guide.md) | クラウドデプロイガイド |
| [APIリファレンス](doc/F-Stack_API_Reference.md) | APIドキュメント |

---

## 🛠️ ツール

| ツール | 用途 |
|--------|------|
| `ff_sysctl` | カーネルパラメータの表示/変更 |
| `ff_ifconfig` | ネットワークインターフェース設定 |
| `ff_route` | ルーティングテーブル管理 |
| `ff_netstat` | ネットワーク統計 |
| `ff_top` | CPU使用率監視 |
| `ff_traffic` | トラフィック統計 |
| `ff_arp` | ARPテーブル管理 |
| `ff_ipfw` | ファイアウォールルール |

---

## 🏗️ プロジェクト構造

```
f-stack/
├── dpdk/           # DPDK 23.11.5
├── freebsd/        # FreeBSD 13.0ネットワークスタック
├── lib/            # F-Stackコアライブラリ
├── app/            # Nginx 1.28.0、Redis 6.2.6
├── example/        # サンプルアプリケーション
├── tools/          # 管理ツール
├── adapter/        # LD_PRELOADアダプター
├── doc/            # ドキュメント
└── config.ini      # 設定ファイル
```

---

## 🤝 コントリビューション

コントリビューションを歓迎します！[コントリビューションガイド](CONTRIBUTING.md)を参照してください。

1. リポジトリをフォーク
2. フィーチャーブランチを作成（`git checkout -b feature/amazing-feature`）
3. 変更をコミット（`git commit -m 'Add amazing feature'`）
4. ブランチにプッシュ（`git push origin feature/amazing-feature`）
5. プルリクエストを作成

---

## 📄 ライセンス

このプロジェクトはBSDライセンスの下でライセンスされています - 詳細は[LICENSE](LICENSE)ファイルを参照してください。

---

## 🙏 謝辞

- [DPDK](https://www.dpdk.org/) - データプレーン開発キット
- [FreeBSD](https://www.freebsd.org/) - ネットワークスタックのソース
- [Tencent Cloud](https://cloud.tencent.com/) - オリジナル開発チーム

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=F-Stack/f-stack&type=Date)](https://star-history.com/#F-Stack/f-stack)

## 📱 フォローする

![WeChat](https://img.aws.xin/uPic/扫码_搜索联合传播样式-标准色版.png)

---

<div align="center">
Made with ❤️ by F-Stack Team
</div>
