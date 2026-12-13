---
title: apt本地源配置
categories:
  - Linux
tags:
  - Linux
mathjax: true
abbrlink: 2674994960
date: 2026-12-03 22:02:27
---

[TOC]

<!--more-->


### dpkg/lock报错

```shell
E: Could not get lock /var/lib/dpkg/lock - open (11: Resource temporarily unavailable)
E: Unable to lock the administration directory (/var/lib/dpkg/), is another process using it
```

```shell


ps aux | grep -E 'apt|dpkg'

kill -9 []

sudo rm -f /var/lib/dpkg/lock
sudo rm -f /var/lib/dpkg/lock-frontend
sudo rm -f /var/cache/apt/archives/lock
sudo rm -f /var/lib/apt/lists/lock

#修复可能中断的软件包状态
sudo dpkg --configure -a
sudo apt --fix-broken install
```

### 完整下载指令（在联网机器上执行）

```shell
# 1. 创建全新的干净目录
mkdir -p ~/all_nas_debs && cd ~/all_nas_debs

# 2. 更新软件源索引
apt-get update

# 3. 一次性下载所有依赖包（含全部底层依赖，自动解析版本）
## 在完全没下载安装的机器上可以这么干，如果有部分依赖已经下载，仍会造成依赖缺失
sudo apt-get install --download-only -y \
  vim openssh-server \
  gcc g++ cmake make automake libtool libtool-bin flex bison pkg-config \
  uuid-dev libkrb5-dev libgss-dev \
  libacl1-dev libattr1-dev \
  libnfsidmap-dev libntirpc-dev libtirpc-dev \
  libsqlite3-dev  libdbus-1-dev\
  libcap-dev libblkid-dev liburcu-dev libwbclient-dev \
  libjemalloc-dev libunwind-dev \
  nfs-kernel-server nfs-common rpcbind \
  doxygen git \
  libglib2.0-dev libssl-dev\
  -o APT::Architectures=amd64,all

# 3. 在不干净环境下下载依赖包
## 安装依赖解析工具
apt install apt-rdepends
# 下载依赖
for i in $(apt-rdepends vim openssh-server gcc g++ cmake make automake libtool libtool-bin flex bison pkg-config uuid-dev libkrb5-dev libgss-dev libacl1-dev libattr1-dev libnfsidmap-dev libntirpc-dev libtirpc-dev libsqlite3-dev libdbus-1-dev libcap-dev libblkid-dev liburcu-dev libwbclient-dev libjemalloc-dev libunwind-dev nfs-kernel-server nfs-common rpcbind doxygen git | grep -v "^ " | sort -u); do apt download "$i" 2>>download_errors.log; done

# 4. 将 apt 缓存中下载的 deb 包复制到当前目录
cp /var/cache/apt/archives/*.deb ~/all_nas_debs/

# 5. 清理 apt 缓存
sudo apt-get clean

apt install dpkg-dev
cd ~/all_nas_debs

# 6. 生成本地 APT 源索引
# 同时生成 uncompressed 和 gzip 两份索引
dpkg-scanpackages . /dev/null > Packages
dpkg-scanpackages . /dev/null | gzip -9c > Packages.gz

# 7. 打包
cd ~
tar -czvf all_nas.tar.gz all_nas_debs/
```

### 离线机器上安装指令

```shell
scp -r root@192.168.192.149:/root/all_nas.tar.gz ~

# 1. 解压
tar -xzvf all_nas.tar.gz
cd all_nas_debs

# 2. 注册为本地 APT 源
echo "deb [trusted=yes] file:$(pwd) ./" | sudo tee /etc/apt/sources.list.d/local_offline.list

sed -i 's/^deb /#deb /g' /etc/apt/sources.list

rm -f /etc/apt/apt.conf.d/*appstream*
echo 'APT::Update::Post-Invoke-Success {};' | sudo tee /etc/apt/apt.conf.d/99no-appstream

chmod -R a+rX /root/all_nas_debs

# 3. 更新本地索引
sudo apt-get update

# 4. 一键安装全部依赖
apt-get install -y \
  vim openssh-server \
  gcc g++ cmake make automake libtool libtool-bin flex bison pkg-config \
  uuid-dev libkrb5-dev libgss-dev \
  libacl1-dev libattr1-dev \
  libnfsidmap-dev libntirpc-dev libtirpc-dev \
  libsqlite3-dev  libdbus-1-dev\
  libcap-dev libblkid-dev liburcu-dev libwbclient-dev \
  libjemalloc-dev libunwind-dev \
  nfs-kernel-server nfs-common rpcbind \
  doxygen git libglib2.0-dev libssl-dev
```

