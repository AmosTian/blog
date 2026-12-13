---
title: 基于ceph-depoy和cephadm安装ceph
categories:
  - 存储
  - 分布式存储
  - Ceph
tags:
  - 存储
  - 分布式存储
  - Ceph
mathjax: true
abbrlink: 4007999911
date: 2024-06-08 00:16:44
updated: 2024-06-17 22:07:08
---

[TOC]

<!--more-->

# 6.0 部署前置知识

## 6.0.1 Ceph存储机制

将待管理的数据流切分为一到多个固定大小的对象数据，并以其为原子单元完成数据存储

Ceph通过内部的Crush机制，实时计算出一个文件应该存储到哪个存储对象中，从而实现快速查找对象的方式

![image-20231020162129750](6-ceph集群安装与部署/image-20231020162129750.png)

## 6.0.2 各组件的硬件需求

[硬件推荐](http://docs.ceph.org.cn/start/hardware-recommendations/)

**底层硬件决定系统性能的上限**

Ceph的优点之一是支持异构硬件，集群可以运行在来自多个厂商的硬件上，不存在因为硬件问题被厂商锁定的情况。在创建Ceph的底层基础设施时，客户可以根据预算及性能需求自行使用任何硬件，对于硬件的选用拥有完全的自主权和决策权。

![image-20231020171033087](6-ceph集群安装与部署/image-20231020171033087.png)

无论想向云平台提供Ceph对象存储和块设备、文件系统，或者将Ceph用于其他目的，所有的ceph集群部署都从设置每个Ceph节点的网络开始

一个Ceph存储集群至少一个Ceph Monitor、Ceph Manager 和 Ceph OSD，如果有运行文件系统的客户端，还需要配置MDSs

### CPU

Ceph的一些组件不是CPU依赖型

**monitor守护进程** 对CPU是轻量依赖的，只负责保持集群的状态而不给用户提供任何数据

- 不参与数据存储，不频繁利用内存，占用资源较少
- 单核CPU就可以完成，需要确保monitor有足够的内存、网络与磁盘空间
- 对于小集群，monitor可以与其他组件放在一起

**OSD进程** 需要大量的CPU资源（直接提供数据给客户端），需要进行一些数据处理

- CPU(1GHz)和内存(2GB)：建议在早期多配置内存和CPU资源，因为在JBOD系统中，可以随时为主机增加硬盘

- 建议双核CPU。若以纠删码的方式使用OSD，则需要四核处理器（纠删码需要大量计算）

- 当集群处于recovery状态时，OSD守护进程对处理器的占用很大
  $$
  \frac{CPU线程数\times CPU每线程占核数\times CPU时钟频率(GHz)}{OSD数}\ge 1
  $$

**MDS守护进程** 是CPU密集型。需要动态地分配负载

- 建议四核CPU

### 内存

> 当集群处于recovery状态时，内存消耗会明显增加

monitor和元数据守护进程需要快速对外响应，必须有足够的内存处理

- 从性能角度，为每个monitor和元数据守护进程必须大于2GB

OSD不是内存密集型

- 一般的工作负载情况下，每个OSD守护进程分配1GB内存就足够了

- 从性能角度，若OSD进程使用一整块磁盘，分配2GB。

  若OSD使用多个磁盘，内存需求需要同步增加

### 磁盘

**monitor硬件需求**

- 若 日志信息(log) 存储在本地monitor节点，就要确保monitor节点上有 **足够的磁盘空间** 来存放日志文件

**OSD硬件需求** OSD是Ceph 中主要存储单元，需要配置足够的硬盘

- 为集群节点中的每一块物理硬盘创建一个OSD进程

  OSD支持灵活部署，可以为每块物理硬盘创建一个OSD，也可以为每个RAID创建OSD进程

- 硬盘容量越大，每GB的成本越低，内存也需要相应越大

### 网络需求

**带宽**

> 以太网、InfiniBand网络、10G网络或更高带宽的网络

对于百TB级别的中等规模集群而言，1Gbit/s的网络也能正常工作。若考虑到未来的纵向扩展带来的工作负载(ROI/性能)，建议为数据和集群管理分别采用10Gbit/s的物理隔离网络

当集群规模较大，需要为多个客户端提供服务，则应有10G以上的带宽

对于几百TB的超大Ceph集群，需要400Gbit/s的带宽

**内外网络隔离**

> 集群网络和客户端网络应该接在物理上隔离的交换机上：
>
> - 公共网络（客户端网络）允许客户端与Ceph集群通信并访问集群中存储的数据
> - 内部网络（集群网络）负责集群内诸如复制、恢复、再平衡和心跳检查等需要高带宽的操作

![image-20231108150709863](6-ceph集群安装与部署/image-20231108150709863.png)

大多数情况下，集群内部网络流量更大（Ceph的OSD节点在内部使用）：

- 数据冗余备份：若对于一个客户端的写入动作，数据备份了N次，则Ceph集群需要写N次。所有的冗余数据基于集群网络在对等节点间进行传输
- 数据的恢复和再平衡

**冗余配置**

在网络配置的各层采用冗余设计，如：网卡，端口，交换机和路由器

monitor硬件需求：1Gbit/s的双网卡

- 网络级别的冗余对于monitor很重要，因为monitor节点间需要进行仲裁

### MDS需求

相较于Ceph的monitor与OSD，Ceph MDS比较占资源。

**硬件需求**

- 更强的CPU处理能力，四核或者更高
- MDS依赖大量的数据缓存，需要更大的RAM资源

## 6.0.3 规划集群

### 限制条件

Ceph的各种组件应该避免复用。组件角色复用会给集群的运维和性能带来很大的影响。可以避免集群运行带来的不稳定因素，在考虑安全性与可靠性的前提下，必须满足一些限制条件：

- 至少配置3个monitor节点
- 每个节点至少配置3个OSD
- 至少配置两个manager节点
- 所有的OSD节点配置相同
- 若使用CephFS，至少配置2个配置完全相同的MDS节点
- 若使用Ceph 网关，至少配置2个不同的RGW节点

### 关于功能特性的备注

并不是支持所有的Ceph功能，即不是所有的功能都是稳定的，表中的几种指标及配置是经过企业落地实践校验的

| 特性            | 数量                                                       | 备注                                          |
| --------------- | ---------------------------------------------------------- | --------------------------------------------- |
| 副本策略        | SSD：支持2副本，最低1副本<br />HDD：支持3副本，最低2副本， | 副本数少，影响数据可靠性                      |
| 纠删码          | K+M的支持配比：8+3，8+4，4+2<br />存储节点最少为k+m+1      | 支持在RGW和RBD两种模式下使用，MDS不支持纠删码 |
| RGW多站点       |                                                            | 多站点配置中不支持Indexless Bucket            |
| Disk Size       | 最大容量12TB                                               | 不支持磁带                                    |
| 每个节点OSD数量 | 单节点最多配置36个OSD                                      |                                               |
| 单集群OSD数量   | 单集群最多配置2500个OSD                                    |                                               |
| Snapshot        | 单个RBD镜像支持512个快照，                                 | RGW不支持快照                                 |
| BlueStore       |                                                            | 必须使用默认的磁盘空间分配器Allocator         |

### 硬件选型

在选型Ceph服务器时，必须确定Ceph的使用场景，不同的使用场景下有不同的配置考量，常见的Ceph使用场景有

- 追求良好IOPS
- 追求良好的吞吐量
- 追求低成本、高容量

#### 追求良好的IOPS

随着闪存使用的增加，企业越来越多地将IOPS敏感型工作负载依托在Ceph集群，以便提高私有云存储解决方案的性能。在此场景下，可以把MySQL、MariaDB或PostgreSQL托管在Ceph集群，以支持结构化数据

| 硬件             | 配置                                                |
| ---------------- | --------------------------------------------------- |
| CPU              | 主频2GHz,则每个NVMe SSD使用6核或者每个非NVMe使用2核 |
| RAM              | 16GB+5GB*OSD（16GB为基准，每增加一个OSD增加5GB）    |
| 数据盘           | NVMe SSD                                            |
| BlueStore WAL/DB | 可与NVMe SSD分配两个OSD                             |
| 磁盘控制器       | PCIe                                                |
| OSD进程数        | 每个NVMe分配2个OSD进程                              |
| 网络             | 每2个OSD使用10GB带宽网络                            |

#### 追求良好吞吐量

Ceph集群通常可以存储半结构化数据，一般是顺序读写比较大的文件，需要提供很大的带宽。存储服务器上的磁盘可以使用SSD做日志加快HDD

| 硬件             | 配置                                             |
| ---------------- | ------------------------------------------------ |
| CPU              | 主频2GHz,则每个HDD使用0.5核                      |
| RAM              | 16GB+5GB*OSD（16GB为基准，每增加一个OSD增加5GB） |
| 数据盘           | 7200RPM的HDD、SATA、SAS                          |
| BlueStore WAL/DB | 使用独立的NVMe SSD 或 SAS SSD作为加速盘          |
| 磁盘控制器       | HBA（JBOD）                                      |
| OSD进程数        | 每个HDD分配1个OSD进程                            |
| 网络             | 每12个OSD使用10GB带宽网络                        |

#### 最求低成本、高容量场景

低成本和高容量的解决方案用于处理存储容量较大、存储时间较长的数据，且按块顺序读写。数据可以是结构化或半结构化。存储内容包括媒体文件、大数据分析文件和磁盘镜像备份等。为了获得更高的效益，OSD与日志通常都托管在HDD。

| 硬件             | 配置                                             |
| ---------------- | ------------------------------------------------ |
| CPU              | 主频2GHz,则每个HDD使用0.5核                      |
| RAM              | 16GB+5GB*OSD（16GB为基准，每增加一个OSD增加5GB） |
| 数据盘           | NVMe SSD                                         |
| BlueStore WAL/DB | 可与HDD数据盘同步                                |
| 磁盘控制器       | HBA（JBOD）                                      |
| OSD进程数        | 每个HDD分配1个OSD进程                            |
| 网络             | 每两个OSD使用10GB带宽网络                        |

## 6.0.4 版本选型与安装工具

### 版本选型

每个Ceph版本都有一个英文名称和一个数字形式的版本编号

x.0.z - 开发版

x.1.z - 候选版

x.2.z - 稳定、修正版

https://docs.ceph.com/en/latest/releases/

### 推荐方法

#### Cephadm

[Cephadm](https://docs.ceph.com/en/quincy/cephadm/install/#cephadm-deploying-new-cluster)是一个可用于安装和管理 Ceph 集群的工具。

- cephadm 仅支持 Octopus 和较新版本。
- cephadm 与业务流程 API 完全集成，并完全支持用于管理集群部署的 CLI 和仪表板功能。
- cephadm 需要容器支持（以 Podman 或 Docker 的形式）和 Python 3。

[Rook](https://rook.io/)可部署和管理在 Kubernetes 中运行的 Ceph 集群，同时还支持通过 Kubernetes API 管理存储资源和配置。我们建议使用 Rook 在 Kubernetes 中运行 Ceph 或将现有 Ceph 存储集群连接到 Kubernetes。

- Rook 仅支持 Nautilus 和较新版本的 Ceph。
- Rook 是在 Kubernetes 上运行 Ceph 或将 Kubernetes 集群连接到现有（外部）Ceph 集群的首选方法。
- Rook 支持 Orchestrator API。CLI 和仪表板中的管理功能完全受支持。

### 其他方法

[ceph-ansible](https://docs.ceph.com/ceph-ansible/)使用 Ansible 部署和管理 Ceph 集群。# python

- ceph-ansible 被广泛部署。
- ceph-ansible 未与 Nautilus 和 Octopus 中引入的编排器 API (orchestrator APIs)集成，这意味着 Nautilus 和 Octopus 中引入的管理功能和仪表板集成在通过 ceph-ansible 部署的 Ceph 集群中不可用。

[ceph-deploy](https://docs.ceph.com/projects/ceph-deploy/en/latest/)是一款可用于快速部署集群的工具。现已弃用。# python+shell

> ceph-deploy 并未得到积极维护。它未在 Nautilus 以上版本的 Ceph 上进行测试。它不支持 RHEL8、CentOS 8 或更新的操作系统。

[ceph-salt](https://github.com/ceph/ceph-salt)使用 Salt 和 cephadm 安装 Ceph。 #python

[jaas.ai/ceph-mon](https://jaas.ai/ceph-mon)使用 Juju 安装 Ceph。

ceph-container：https://github.com/ceph/ceph-container #shell

ceph-chef：https://github.com/ceph/ceph-chef #Ruby

[github.com/openstack/puppet-ceph](https://github.com/openstack/puppet-ceph) 通过 Puppet 安装 Ceph。

[OpenNebula HCI集群](https://docs.opennebula.io/stable/provision_clusters/hci_clusters/overview.html)在各种云平台上部署Ceph。

Ceph 也可以[手动安装](https://docs.ceph.com/en/quincy/install/index_manual/#install-manual)。

## 6.0.5 参考

|                             |                                                              |                          |
| --------------------------- | ------------------------------------------------------------ | ------------------------ |
| cephadm 15.2.2              | https://www.cnblogs.com/zttong/p/17463837                    | centos8                  |
| cephadm离线安装v15.2.7      | https://blog.csdn.net/nanhai_happy/article/details/131934493 | kylin linux              |
| 时间同步chronyc             | https://blog.csdn.net/weixin_64334766/article/details/128536776 |                          |
| ceph-deploy指定源安装       | https://www.cnblogs.com/zphj1987/p/13575358.html             | centos                   |
| ceph-deploy mimic版本13.2.5 | https://www.cnblogs.com/zyxnhr/p/10539740.html               | CentOS Linux release 7.6 |
| ceph-deploy kylin N版       | https://blog.csdn.net/wsl12105/article/details/128777912     | kylin linux              |
| 手动安装ceph                | https://www.cnblogs.com/freeweb/p/13542285.html              | cephos 7/8               |

# 6.1 操作系统设置

## 6.1.1 查看版本信息

```shell
cat /etc/issue

# 查看系统信息命令
cat /etc/os-release
```

## 6.1.2 修改用户名一定要修改密码

- **一定要设置root密码** 
- nodexx 主机名，用户密码

用户名

```shell
hostname #查看系统主机名称
node01@ hostnamectl set-hostname node01
node02@ hostnamectl set-hostname node02

hostnamectl set-hostname xx #修改主机名称	
	#执行命令之后，会自动修改 /etc/hostname 文件
	#执行命令之后，会立即生效，且重启系统也会生效
cat /etc/hostname	#查看 /etc/hostname 文件内容，里面配置的就是系统主机名称
```

```shell
sudo su
sudo gedit /etc/passwd # 找到原先的用户名，将其改为自己的用户名（一行全部都改）
sudo  gedit /etc/shadow #找到原先用户名（所有的名字都要改），改为自己的用户名
sudo gedit /etc/group #你应该发现你的用户名在很多个组中，全部修改！
mv /home/原用户名/ /home/新用户名

mv /home/ceph_admin/ /home/
```

密码（登录用户需要修改）

1. 进入Ubuntu，打开一个终端，输入 sudo su转为root用户。 注意，必须先转为root用户！！！
2. sudo passwd user(user 是对应的用户名)
3. 输入新密码，确认密码。
4. 修改密码成功，重启，输入新密码进入Ubuntu。

## 6.1.3 规划

```
ens33：NAT网络 VMnet8 公网ip设定为192.168.192.0/24 网段
ens37：仅主机 VMnet1 私有ip设定为10.168.192.0/24 网段，提供ceph集群内网络
```

| 主机名 | role               | 公有网络        | 私有网络       | 磁盘                |
| ------ | ------------------ | --------------- | -------------- | ------------------- |
| node1  | admin/mon/mgr/osd1 | 192.168.192.156 | 10.168.192.156 | sda50GB,sdb/sdc20GB |
| node2  | mon/mgr/osd3/osd4  | 192.168.192.157 | 10.168.192.157 | sda50GB,sdb/sdc20GB |

![image-20231022112928488](6-ceph集群安装与部署/image-20231022112928488.png)

### 主机名ip映射

在所有主机下配置以下内容

```shell
cat >> /etc/hosts <<EOF
# public network
192.168.192.156 node01
192.168.192.157 node02

# cluster network
10.168.192.156 node01-cl
10.168.192.157 node02-cl

# manage network
EOF

cat /etc/hosts
```

### 静态ip

配置ip与网关

```shell
# 查看当前网关 ip
netstat -rn
ip a

# 添加DNS解析，任意添加一个
vim /etc/resolv.conf
```

```shell
apt upgrade -y
sudo apt install -y net-tools   
ifconfig #查看网卡名称
ip a

cd /etc/netplan
sudo gedit 01-network-manager-all.yaml

network: 
 version: 2
 renderer: NetworkManager
 ethernets:
  ens33:
   dhcp4: false
   addresses: [192.168.192.156/24]
   gateway4: 192.168.192.2
   nameservers:
    addresses: [192.168.192.2]
  ens34:
  	dhcp4: false
  	addresses: [10.168.192.156/24]
  	nameservers:
     addresses: [10.168.192.2]

network: 
 version: 2
 renderer: NetworkManager
 ethernets:
  ens33:
   dhcp4: false
   addresses: [192.168.192.157/24]
   gateway4: 192.168.192.2
   nameservers:
    addresses: [192.168.192.2]
  ens34:
  	dhcp4: false
  	addresses: [10.168.192.157/24]
  	nameservers:
     addresses: [10.168.192.2]
    
sudo netplan apply 
```

## 6.1.4 时间同步

> Ceph默认要求各节点的时间误差不超过50ms

所有节点都安装chrony

```shell
yum -y install chrony
systemctl enable chronyd
```

ceph01作为时间同步服务端

```shell
vim /etc/chrony.conf

# Use public servers from the pool.ntp.org project.
# Please consider joining the pool (http://www.pool.ntp.org/join.html).
# pool 2.centos.pool.ntp.org iburst
server 0.centos.pool.ntp.org iburst
server 1.centos.pool.ntp.org iburst
server 2.centos.pool.ntp.org iburst
server 3.centos.pool.ntp.org iburst
pool ntp1.aliyun.com iburst
pool ntp2.aliyun.com iburst
pool ntp3.aliyun.com iburst
pool ntp4.aliyun.com iburst
pool ntp5.aliyun.com iburst
pool ntp6.aliyun.com iburst


# Record the rate at which the system clock gains/losses time.
driftfile /var/lib/chrony/drift

# Allow the system clock to be stepped in the first three updates
# if its offset is larger than 1 second.
makestep 1.0 3

# Enable kernel synchronization of the real-time clock (RTC).
rtcsync

local stratum 10

# Allow NTP client access from local network.
# 将自身当做服务器
allow 192.168.0.0/16

# Serve time even if not synchronized to a time source.
```

离线机器作为服务端

```shell
# Use public servers from the pool.ntp.org project.
# Please consider joining the pool (http://www.pool.ntp.org/join.html).
#pool pool.ntp.org iburst
server ntp.ntsc.ac.cn iburst
server ntp1.aliyun.com iburst
#server cn.pool.ntp.org iburst

# Record the rate at which the system clock gains/losses time.
driftfile /var/lib/chrony/drift

# Allow the system clock to be stepped in the first three updates
# if its offset is larger than 1 second.
makestep 1.0 3

# Enable kernel synchronization of the real-time clock (RTC).
rtcsync

# Enable hardware timestamping on all interfaces that support it.
#hwtimestamp *

# Increase the minimum number of selectable sources required to adjust
# the system clock.
#minsources 2

# Allow NTP client access from local network.
allow 10.0.0.0/8

# Serve time even if not synchronized to a time source.
# 主要是这里
local stratum 10

# Specify file containing keys for NTP authentication.
#keyfile /etc/chrony.keys

# Get TAI-UTC offset and leap seconds from the system tz database.
#leapsectz right/UTC

# Specify directory for log files.
logdir /var/log/chrony

# Select which information is logged.
log measurements statistics tracking
```

重启服务

```shell
# redhat
systemctl enable chronyd
systemctl restart chronyd

# debian 重启服务
systemctl restart chrony
systemctl status chrony
systemctl enable chrony

chronyc sources
```

![image-20240604181258344](6-ceph集群安装与部署/image-20240604181258344.png)

```shell
[root@ceph01 ~]# timedatectl
               Local time: 二 2024-06-04 18:10:34 CST
           Universal time: 二 2024-06-04 10:10:34 UTC
                 RTC time: 二 2024-06-04 10:10:33
                Time zone: Asia/Shanghai (CST, +0800)
System clock synchronized: yes # 主要看这里
              NTP service: active
          RTC in local TZ: no
[root@ceph01 ~]# date
2024年 06月 04日 星期二 18:10:41 CST
```

ceph2及其他后续节点作为客户端

```shell
vim /etc/chrony.conf

# Use public servers from the pool.ntp.org project.
# Please consider joining the pool (http://www.pool.ntp.org/join.html).
pool ceph01 iburst

# Record the rate at which the system clock gains/losses time.
driftfile /var/lib/chrony/drift

# Allow the system clock to be stepped in the first three updates
# if its offset is larger than 1 second.
makestep 1.0 3

# Enable kernel synchronization of the real-time clock (RTC).
rtcsync

# Enable hardware timestamping on all interfaces that support it.
#hwtimestamp *

# Increase the minimum number of selectable sources required to adjust
# the system clock.
#minsources 2

# Allow NTP client access from local network.
#allow 192.168.0.0/16

# Serve time even if not synchronized to a time source.
#local stratum 10

# Specify file containing keys for NTP authentication.
#keyfile /etc/chrony.keys

# Get TAI-UTC offset and leap seconds from the system tz database.
#leapsectz right/UTC

# Specify directory for log files.
logdir /var/log/chrony

# Select which information is logged.
#log measurements statistics tracking
```

其他节点重启服务

```shell
systemctl restart chronyd
```

使用时间服务的客户端进行验证

```shell
chronyc sources -v
[root@ceph02 ~]# chronyc sources -v
210 Number of sources = 1

  .-- Source mode  '^' = server, '=' = peer, '#' = local clock.
 / .- Source state '*' = current synced, '+' = combined , '-' = not combined,
| /   '?' = unreachable, 'x' = time may be in error, '~' = time too variable.
||                                                 .- xxxx [ yyyy ] +/- zzzz
||      Reachability register (octal) -.           |  xxxx = adjusted offset,
||      Log2(Polling interval) --.      |          |  yyyy = measured offset,
||                                \     |          |  zzzz = estimated error.
||                                 |    |           \
MS Name/IP address         Stratum Poll Reach LastRx Last sample               
===============================================================================
^* ceph01-cl                     3   6    17     5   -215ns[-1620ns] +/-   73ms
```

https://blog.csdn.net/weixin_64334766/article/details/128536776

```shell
*表示chronyd当前已经同步到的源。

+表示可接受的信号源，与选定的信号源组合在一起。

-表示被合并算法排除的可接受源

？指已失去连接性或者其数据包未通过所有测试的源。

x表示chronyd认为时虚假行情的时钟，即标记该时间与其他多数时间不一致

~表示时间似乎具有太多可变性
```

### 设置时区

```shell
#ubuntu
timedatectl set-timezone Asia/Shanghai
```

## 6.1.5 防火墙与SELinux

详见 [Linux防火墙](../7-环境与工具/Linux.md#firewall)

```shell
# 若ubuntu上不支持，可先安装sudo apt install -y firewalld
firewall-cmd --state

# 确保为monitor的6789端口添加防火墙策略
sudo apt -y install firewalld
firewall-cmd --zone=public --add-port=6789/tcp --permanent
firewall-cmd --zone=public --add-port=6800-7100/tcp --permanent

firewall-cmd --zone=public --add-port=80/tcp
firewall-cmd --zone=public --add-port=443/tcp

firewall-cmd --reload
firewall-cmd --zone=public --list-all
```

若只是测试环境，可以关闭防火墙

```shell
# ubuntu
sudo systemctl disable ufw.service

sudo ufw status
# 关闭防火墙
ufw stop
# 防火墙在系统启动时自动禁用
ufw disable
```

所有虚拟主机上禁用SELINUX

```shell
apt install -y selinux-utils

sudo apt install -y selinux-basics
sudo selinux-activate --disable

#临时禁用
setenforce 0

#永久禁用
vim /etc/selinux/config
# cat /etc/selinux/config
SELINUX=disabled
SELINUXTYPE=targeted
SETLOCALDEFS=0

node02@node02:~$ sestatus
SELinux status:                 disabled
```

## 6.1.6 centos源配置

<span id="ch_yum_source"></span>

修改镜像源

```shell
# 直接获取与修改centos源
## cent8
wget -O /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-8.repo
#### 替换源中的系统版本信息
sed -i 's/$releasever/8/g' /etc/yum.repos.d/CentOS-Base.repo

## cent7
wget -O /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.rep
#### 替换配置信息
sed -i 's/$releasever/7/g' /etc/yum.repos.d/CentOS-Base.repo
sed -i -e '/mirrors.cloud.aliyuncs.com/d' -e '/mirrors.aliyuncs.com/d' /etc/yum.repos.d/CentOS-Base.repo
```

安装epel相关repo包

- EL 是 Red Hat Enterprise Linux（EL）的缩写

  - EL5 是 Red Hat 5. X，CentOS 5. X  
  - EL6 是 Red Hat 6. X，CentOS 6. X  
  - EL7 是 Red Hat 7. X，CentOS 7. X  
  - EL8 是 Red Hat 8. X，CentOS 8. X

- 在 Linux 环境中，RPM 包分为几种不同的架构，包括 `aarch64`、`noarch` 和 `x86_64`

  - **srpms** ：包含软件源代码的 RPM 包

  - **aarch64** ：64 位的 ARM CPU 架构，通常用于 ARM 架构的处理器。

  - **x86_64** ： 64 位的 CPU 架构，主要用于 AMD 和 Intel 生产的处理器

  - **noarch** ：表示软件包不依赖于任何特定的硬件架构

    通常不包含可执行的二进制文件，适用于那些不依赖于硬件架构的软件包

```shell
## 移除epel
rpm -e epel-release

## centos7
wget -O /etc/yum.repos.d/epel.repo https://mirrors.aliyun.com/repo/epel-7.repo

### 将 repo 配置中的地址替换为阿里云镜像站地址
sed -i 's|^#baseurl=https://download.example/pub|baseurl=https://mirrors.aliyun.com|' /etc/yum.repos.d/epel*
sed -i 's|^metalink|#metalink|' /etc/yum.repos.d/epel*

### 将repo配置中的地址替换为清华源
### 好像已经不能用了
### https://mirrors.tuna.tsinghua.edu.cn/help/epel/
sed -e 's!^metalink=!#metalink=!g' \
    -e 's!^#baseurl=!baseurl=!g' \
    -e 's!https\?://download\.fedoraproject\.org/pub/epel!https://mirrors.tuna.tsinghua.edu.cn/epel!g' \
    -e 's!https\?://download\.example/pub/epel!https://mirrors.tuna.tsinghua.edu.cn/epel!g' \
    -i /etc/yum.repos.d/epel{,-testing}.repo

## cent8通过rpm安装epel
### 获取epel-8-rpm
wget https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
rpm -ivh --nodeps epel-release-latest-8.noarch.rpm
(or yum install epel-release -y)
### 或
yum install -y https://mirrors.aliyun.com/epel/epel-release-latest-8.noarch.rpm

### 将repo 配置中的地址替换为阿里云镜像站地址
sed -i 's|^#baseurl=https://download.example/pub|baseurl=https://mirrors.aliyun.com|' /etc/yum.repos.d/epel*
sed -i 's|^metalink|#metalink|' /etc/yum.repos.d/epel*


# 安装好EPEL 源后，检查是否添加到源列表
[root@ceph01 yum.repos.d]# yum repolist
repo id                                 repo name
epel                                    Extra Packages for Enterprise Linux 8 - aarch64
ks10-adv-cdrom                          Kylin Linux Advanced Server 10 - cdrom
ks10-adv-os                             Kylin Linux Advanced Server 10 - Os

# 安装好后，需要清除 yum 缓存、生成新的 yum 缓存、更新 yum
yum clean all
yum makecache
yum update
```

## 6.1.7 节点间ssh免密登录

### 主机名和解析

为所有主机下配置主机名与ip映射

```shell
cat >> /etc/hosts <<EOF
192.168.192.130 admin.wang.org admin
192.168.192.131 mon01.wang.org mon01
192.168.192.132 mon02.wang.org mon02
192.168.192.133 mon03.wang.org mon03
192.168.192.134 mgr01.wang.org mgr01
192.168.192.135 mgr02.wang.org mgr02
192.168.192.136 store01.wang.org store01
192.168.192.137 store02.wang.org store02
192.168.192.138 store03.wang.org store03
EOF
```

![image-20231021110501138](6-ceph集群安装与部署/image-20231021110501138.png)

随着生产中主机节点越来越多，通过手工定制主机名的方式不适合主机管理。在企业中，主机名相关信息，倾向于通过内网dns来进行管理

radosgw，需要通过泛域名解析的机制来实现更加强大的面向客户端的主机名解析管理体系

### 实现基于ssh key的免密登录

#### 实现root用户的ssh免密登录

```shell
sudo apt install openssh-server -y

ssh

vim /etc/ssh/sshd_config
# Allow Root Login
PermitRootLogin yes

# 重启ssh服务进程
service sshd restart
```

![image-20240423100309821](6-ceph集群安装与部署/image-20240423100309821.png)

#### 通过sshpass为每个主机生成sshkey并推送给hosts中已知主机

```shell
sudo apt -y install sshpass
vim ssh_key_push.sh
```

**原理** ：

1. `scan_host` 生成已知主机的IP，记录到 `SCANIP.log` 中

   ```shell
   # SCANIP.log
   192.168.5.210
   192.168.5.211
   ```

   本例中 `SCANIP.log` 只使用与ubuntu，对于其他系统，若是NIC信息输出格式不一致，也可手动生成 ，并删除bash中的调用

2. `push_ssh_key` 读取IP列表，并利用sshpass将当前主机的公钥和免输 "yes" 配置推送到列表中的所有主机

在每个主机root用户下执行以下脚本

```shell
#!/bin/bash
#
#********************************************************************
#Author:            wangxiaochun
#QQ:                29308620
#Date:              2021-05-08
#FileName:          ssh_key_push.sh
#URL:               http://www.wangxiaochun.com
#Description:       多主机基于ssh key 互相验证
#Copyright (C):     2021 All rights reserved
#********************************************************************

#当前用户密码
PASS=admin
#设置网段最小和最大的地址的尾数
BEGIN=156
END=157
# 网卡名
NIC=ens33

IP=`ip a s ${NIC} | awk -F'[ /]+' 'NR==4{print $3}'`
NET=${IP%.*}.

scan_host() {
    [ -e ./SCANIP.log ] && rm -f SCANIP.log
    for((i=$BEGIN;i<="$END";i++));do
        ping -c 1 -w 1  ${NET}$i &> /dev/null  && echo "${NET}$i" >> SCANIP.log &
    done
    wait
}

push_ssh_key() {
   	#生成ssh key 
    [ -e ~/.ssh/id_rsa ] || ssh-keygen -P "" -f ~/.ssh/id_rsa
    sshpass -p $PASS ssh-copy-id -o StrictHostKeyChecking=no root@$IP  &>/dev/null

    ip_list=(`sort -t . -k 4 -n  SCANIP.log`)
    for ip in ${ip_list[*]};do
        sshpass -p $PASS scp -o StrictHostKeyChecking=no -r ~/.ssh root@${ip}: &>/dev/null
    done

    #把.ssh/known_hosts拷贝到所有主机，使它们第一次互相访问时不需要输入yes回车
    for ip in ${ip_list[*]};do
        scp ~/.ssh/known_hosts @${ip}:.ssh/   &>/dev/null
    done
}

scan_host
push_ssh_key
```

```shell
# 需要再所有主机上执行
bash ssh_key_push.sh
```

### 所有主机通过cephadm实现免密登录

#### 创建cephadm用户

基于安全考虑，不用root用户管理

倾向与用一个普通用户来操作，由于后续安装软件，涉及root用户权限，所以这个普通用户最好具备 sudo 的权限

> 此管理用户名称不能使用ceph名称，ceph后续会自动创建此用户

**只需要在一台主机上执行**

```shell
#用脚本实现批量创建用户
cat > create_cephadm.sh <<EOF
# !/bin/bash
# 设定普通用户
useradd -m -s /bin/bash cephadm
echo cephadm:admin | chpasswd
echo "cephadm ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/cephadm
chmod 0440 /etc/sudoers.d/cephadm
EOF

#批量执行
for i in {150..152}; do ssh root@192.168.192.$i bash < create_cephadm.sh ; done
```

检测是否创建用户

```shell
ll /etc/passwd
cat /etc/passwd
```

#### 跨主机免密登录

**只需要在一台主机上执行**

```shell
su - cephadm
ssh-keygen -t rsa -P "" -f ~/.ssh/id_rsa

PASS=admin
for i in {150..152};do
	sshpass -p $PASS ssh-copy-id -o StrictHostKeyChecking=no cephadm@192.168.192.$i
done

root@node1:~# PASS=admin
root@node1:~# for i in {150..152};do
> sshpass -p $PASS ssh-copy-id -o StrictHostKeyChecking=no root@192.168.192.$i
> done
```

![image-20231022193050105](6-ceph集群安装与部署/image-20231022193050105.png)

# 6.2 Ceph手动安装

## 6.2.1 获取软件包

访问官网获取RPM包以及第三方库

通过添加Ceph安装包的存储库，使用包管理工具下载

- Dibian APT
- RHEL：YUM

### 配置安装源

```
name=
baseurl={ceph-release}/{distro}
ceph-release:有效的Cep发行版名称
distro:Linux的发行版信息
```

## 6.2.2 安装依赖

安装RHEL库

安装Ceph需要的第三方二进制文件

```shell
解决libfmt
wget https://download-ib01.fedoraproject.org/pub/epel/8/Everything/x86_64/Packages/f/fmt-6.2.1-1.el8.x86_64.rpm

解决libtcmalloc.so.4
wget https://download-ib01.fedoraproject.org/pub/epel/8/Everything/x86_64/Packages/l/libunwind-1.3.1-3.el8.x86_64.rpm
wget https://download-ib01.fedoraproject.org/pub/epel/8/Everything/x86_64/Packages/g/gperftools-libs-2.7-9.el8.x86_64.rpm

解决liboath
wget https://download-ib01.fedoraproject.org/pub/epel/8/Everything/x86_64/Packages/l/liboath-2.6.12-1.el8.x86_64.rpm

解决libleveldb.so.1
wget https://download-ib01.fedoraproject.org/pub/epel/8/Everything/x86_64/Packages/l/leveldb-1.22-1.el8.x86_64.rpm
```

创建Ceph存储库文件用于描述Ceph版本

```shell
[ceph]
name=Ceph packages for $basearch
baseurl=https://mirrors.aliyun.com/ceph/rpm-nautilus/el8/$basearch
enabled=1
priority=2
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/ceph/keys/release.asc

[ceph-noarch]
name=Ceph noarch packages
baseurl=https://mirrors.aliyun.com/ceph/rpm-nautilus/el8/noarch
enabled=1
priority=2
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/ceph/keys/release.asc

[ceph-source]
name=Ceph source packages
baseurl=https://mirrors.aliyun.com/ceph/rpm-nautilus/el8/SRPMS
enabled=0
priority=2
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/ceph/keys/release.asc=
```

导入key文件

```shell
rpm --import 'https://mirrors.aliyun.com/ceph/keys/release.asc'
```

安装Ceph软件包

```shell
yum install ceph
```

验证软件包是否安装成功

## 6.2.3 部署Ceph集群

- ceph.xxx.keyring：xxx级的密钥，负责同一集群的认证、各级对等节点间的相互认证

### monitor部署

monmap负责集群中各组件关系的软件定义

```shell
#1. 为Ceph创建一个目录，且创建Ceph集群配置文件
mkdir /etc/ceph
touch /etc/ceph/ceph.conf

#2. 为集群生成fsid
uuidgen

#3.创建集群配置文件
默认集群名称为ceph。配置文件名称为/etc/ceph/ceph.conf
使用uuid作为配置文件中的fsid参数
vim /etc/ceph/ceph.conf
[mon.ceph-node2]
mon_addr=
host=ceph-node2

#4. 为集群创建密钥环，生成monitor的密钥
ceph-authtool --creat-keyring /tmp/ceph.mon.keyring --gen-key -n mon. —-cap mon ‘allow *’

#5. 创建client.admin用户
ceph-authtool --create-keyring /etc/ceph/ceph.client.admin.keyring --gen-key -n client.admin --set-uid=0 --cap mon ‘allow *’ --cap osd ‘allow *’ --cap mds ‘allow *’

#6.将client.admin密钥添加到ceph.mon.keyring中
ceph-authtool /tmp/ceph.mon.keyring --import-keyring /etc/ceph/ceph.client.admin.keyring

#7. 为第一个monitor生成monitor.map
monmaptool --create --add {hostname} {ip-address} --fsid {uuid} /tmp/monmap

#8. 为monitor创建类似路径/cluster_name-monitor_node格式的目录
mkdir /var/lib/ceph/mon/ceph-ceph-node1

#9.填入第一个monitor守护进程信息
ceph-mon --mkfs -i {hostname} --monmap /tmp/monmap --keyring /tmp/ceph.mon.keyring 

#10.启动monitor服务
service ceph start

#11.查看Ceph集群状态及默认池
ceph osd lspools

#12. 将ceph.conf和ceph.client.admin.keyring 文件复制到ceph-node2,ceph-node3，让mon2,mon3可以发出集群命令
scp /etc/ceph/ceph.* ceph-node2:/etc/ceph
scp /etc/ceph/ceph.* ceph-node3:/etc/ceph

# 若上述步骤出现 Error Connecting to cluster的错误，需要为Ceph monitor守护进程关闭防火墙或修改防火墙规则
```

### 创建OSD

```shell
#1. 检查系统中的可用磁盘
cep-disk list

#2. Ceph OSD基于GUID分区表(GPT)工作，需要将分区表改为GPT
parted /dev/sdb mklabel GPT
parted /dev/sdc mklabel GPT
parted /dev/sdd mklabel GPT

#3. 提供集群以及文件系统信息
$ ceph-disk prepare --cluster {cluster-name} --cluster-uuid {fid} --fs-type {ext4/xfs/btrfs} {data-path} [{journal-path}]
ceph-disk prepare --cluster ceph --cluster-uuid {fid} --fs-type ext4 /dev/sdb
ceph-disk prepare --cluster ceph --cluster-uuid {fid} --fs-type ext4 /dev/sdc
ceph-disk prepare --cluster ceph --cluster-uuid {fid} --fs-type ext4 /dev/sdd

#4. 激活OSD
ceph-disk activate /dev/sdb
ceph-disk activate /dev/sdc
ceph-disk activate /dev/sdd

#5.激活OSD
ceph -s
# 硬盘的正常工作状态为 IN和UP

#6. 检查OSD树，给出关于OSD及其所在物理节点的信息
ceph tree
```

### 扩展集群

为保证集群节点的高可靠和高可用，需要配置冗余节点 

- $集群正常工作节点数>\frac{n}{2}$ ，即推荐奇数个节点才能避免在其他系统上看到Ceph集群的脑裂状态

**扩展monitor**

```shell
#1. 登陆ceph-node2并创建目录
mkdir -p /var/lib/ceph/mon/ceph-ceph-node2 /tmp/ceph-node2

#2. 编辑/etc/ceph/ceph.conf 文件，修改节点信息
vim /etc/ceph/ceph.conf
[mon.ceph-node2]
mon_addr=
host=ceph-node2

#3. 从Ceph集群中提取密钥环的信息
ceph auth get mon. -o /tmp/ceph-node2/monkeyring

#4. 从Ceph集群中获取monitor map信息
ceph mon getmap -o /tmp/ceph-node2/monmap

#5. 使用密钥和已有的monmap，构建一个新的集群
ceph-mon -i ceph-node2 --mkfs --monmap /tmp/ceph-node2/monmap --keyring /tmp/ceph-node2/monkeyring

#6.添加新的monitor到集群
ceph mon add ceph-node2 [ip_address]

#7. 检查集群状态，配置NTP以同步时间信息
ceph -s

#8. 添加ceph-node3作为第三个monitor
```

# 6.3 ceph-deploy

```shell
无法获得锁 /var/lib/dpkg/lock-frontend

# 检查进程：检查是否有其他 dpkg 或 apt 进程正在运行：
sudo lsof /var/lib/dpkg/lock-frontend

# 结束进程：如果有进程正在运行，您可以选择等待它完成，或者如果您确定它是卡住的，可以尝试结束该进程：
sudo kill <PID>

# 清理锁定文件，如果进程已经结束，但锁定文件仍然存在，可能是因为上次操作没有正确清理。在这种情况下，您可以尝试手动删除锁定文件：
sudo rm /var/lib/dpkg/lock-frontend
```

## 6.3.1 ceph-deploy介绍

### ceph-deploy文档

**安装N版及以下的版本，照着https://www.cnblogs.com/renato/p/12841005.html就行**

**安装O版需要先用epel8，安装ceph-deploy 2.0.1，再换回el7，套用上述安装步骤**



https://docs.ceph.com/en/pacific/man/8/ceph-deploy/#cmdoption-ceph-deploy-repo-url

https://docs.ceph.com/projects/ceph-deploy/en/latest/#python-package-index

### admin节点安装ceph-deploy工具

切到cephadm用户

```shell
#安装
## 通过pip安装ceph-deploy
### 安装pip3
wget https://bootstrap.pypa.io/pip/3.6/get-pip.py
python3 get-pip.py

### 安装ceph-deploy
pip3 install ceph-deploy

cephadm@admin:~$sudo apt-cache madison ceph-deploy # 查看版本
cephadm@admin:~$sudo apt -y install ceph-deploy

# cent7 直接从yum源安装既可
yum install ceph-deploy -y

#验证成功和查看版本
cephadm@admin:~$ceph-deploy --version
2.0.1

#查看帮助手册
cephadm@admin:~$ceph-deploy --help
# new：开始部署一个新的ceph 存储集群，并生成CLUSTER.conf 集群配置文件和keyring 认证文件。
#install: 在远程主机上安装ceph 相关的软件包, 可以通过--release 指定安装的版本。
# rgw：管理RGW 守护程序(RADOSGW,对象存储网关)。
# mgr：管理MGR 守护程序(ceph-mgr,Ceph Manager DaemonCeph 管理器守护程序)。
# mds：管理MDS 守护程序(Ceph Metadata Server，ceph 源数据服务器)。
# mon：管理MON 守护程序(ceph-mon,ceph 监视器)。
#gatherkeys：从指定的获取提供新节点验证keys，这些keys 会在添加新的MON/OSD/MD 加入的时候使用。
# disk：管理远程主机磁盘。
# osd：在远程主机准备数据磁盘，即将指定远程主机的指定磁盘添加到ceph 集群作为osd 使用。
# repo： 远程主机仓库管理。
# admin：推送ceph集群配置文件和client.admin 认证文件到远程主机。
# config：将ceph.conf 配置文件推送到远程主机或从远程主机拷贝。
# uninstall：从远端主机删除安装包。
# urgedata：从/var/lib/ceph 删除ceph 数据,会删除/etc/ceph 下的内容。
# purge: 删除远端主机的安装包和所有数据。
# forgetkeys：从本地主机删除所有的验证keyring, 包括client.admin, monitor, bootstrap 等认证文件。
# pkg： 管理远端主机的安装包。
# calamari：安装并配置一个calamari web 节点，calamari 是一个web 监控平台。
```

## 6.3.2 ceph包的安装——不推荐用ceph-deploy install

### 为所有节点配置ceph包安装源

**ubuntu**

```shell
#在管理节点准备脚本,注意以root身份执行
root@node1:cat > ceph_repo.sh <<EOF
#!/bin/bash
# 更新ceph的软件源信息
echo "deb https://mirror.tuna.tsinghua.edu.cn/ceph/debian-quincy/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/ceph.list 
wget -q -O- 'https://download.ceph.com/keys/release.asc' | apt-key add - 
apt update
EOF

#!/bin/bash
# 更新ceph的软件源信息
echo "deb https://mirror.tuna.tsinghua.edu.cn/ceph/debian-pacific/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/ceph.list 
wget -q -O- 'https://download.ceph.com/keys/release.asc' | apt-key add - 
apt update
EOF

#因为所有节点都会依赖于这些apt源信息，需要进行同步
[root@admin ~]for i in {150..152};do ssh -o StrictHostKeyChecking=no 192.168.192.$i bash < ceph_repo.sh;done

# 去其他结点查看
cat /etc/apt/sources.list.d/ceph.list
```

![image-20240423115746284](6-ceph集群安装与部署/image-20240423115746284.png)

![image-20240423115801278](6-ceph集群安装与部署/image-20240423115801278.png)

**centos**

https://www.cnblogs.com/zphj1987/p/13575358.html

修改ceph源

```shell
# rpm --import 'https://download.ceph.com/keys/release.asc'
rpm --import 'https://mirrors.tuna.tsinghua.edu.cn/ceph/keys/release.asc'

# rpm -ivh https://download.ceph.com/rpm-17.2.7/el8/noarch/ceph-release-1-1.el8.noarch.rpm
rpm -ivh https://mirrors.tuna.tsinghua.edu.cn/ceph/rpm-17.2.7/el8/noarch/ceph-release-1-1.el8.noarch.rpm
rpm -ivh https://mirrors.tuna.tsinghua.edu.cn/ceph/rpm-nautilus/el7/noarch/ceph-release-1-1.el7.noarch.rpm
```

配置ceph.repo

```shell
[ceph]
name=ceph
baseurl=https://mirrors.tuna.tsinghua.edu.cn/ceph/rpm-17.2.7/el8/x86_64/
gpgcheck=0
priority=1

[ceph-noarch]
name=cephnoarch
#baseurl=https://mirrors.aliyun.com/ceph/rpm-pacific/el8/noarch/
baseurl=https://mirrors.tuna.tsinghua.edu.cn/ceph/rpm-17.2.7/el8/noarch/
gpgcheck=0
priority=1

[ceph-source]
name=Ceph source packages
baseurl=https://mirrors.aliyun.com/ceph/rpm-17.2.7/el8/SRPMS
enabled=0
gpgcheck=1
priority=1
type=rpm-md
gpgkey=https://mirrors.tuna.tsinghua.edu.cn/ceph/keys/release.asc
```

### ceph-deploy install指令介绍

初始化节点相当于在存储节点安装了ceph 及ceph-rodsgw

- 默认情况下，ceph-deploy会安装最新版本的ceph，若需要指定ceph版本，添加参数 `--release {ceph-release-name}`

```shell
#命令格式：
ceph-deploy install --{role} {node} [{node} ...]
#注意：这里主要是ceph的工作角色的的节点
#方法1:使用ceph-deploy命令能够以远程的方式连入Ceph集群各节点完成程序包安装等操作
# 一般情况下，不推荐使用这种直接的方法来进行安装，效率太低，实际上也是在各节点上执行方法2
ceph-deploy install --mon mon01 mon02 mon03

ceph-deploy install --repo-url=http://mirrors.aliyun.com/ceph/rpm-<版本号>/el7/ --gpg-url=http://mirrors.aliyun.com/centos/RPM-GPG-KEY-CentOS-7 <host-name>

#方法2:上述指令等价在每个ceph-node节点安装 ceph-{role}
apt install -y ceph ceph-osd ceph-mds ceph-mon radosgw
```

![image-20240423215726912](6-ceph集群安装与部署/image-20240423215726912.png)

![image-20240423215900896](6-ceph集群安装与部署/image-20240423215900896.png)

![image-20240423220028750](6-ceph集群安装与部署/image-20240423220028750.png)

## 6.3.3 ceph-deploy对集群初始化

生成集群配置，并未做实际安装

初始化第一个mon节点的命令格式为 `ceph-deploy new {initial-monitor-node(s)}` 

- ceph-mon 即为第一个monitor节点名称，其名称必须与节点当前实际使用的主机名称( `uname -n` ) 保持一致，即可以是短名称，也可以是长名称

  但短名称会导致错误： ceph-deploy new: error: hostname: xxx is not resolvable

- 推荐使用完整写法：`hostname:fqdn` 如：`ceph-mon:ceph-mon.wang.org`

```shell
#首先在管理节点上以cephadm用户创建集群相关的配置文件目录
cephadm@node1:~$ mkdir ceph-cluster && cd ceph-cluster
# 查看主机名
cephadm@node1:~$ hostname
node1

#运行如下命令即可生成初始配置：
cephadm@node1:~/ceph-cluster$ ceph-deploy new --public-network 192.168.192.0/24 --cluster-network 192.168.252.0/24 node1 node2 node3

cephadm@admin:~/ceph-cluster$ ceph-deploy new --public-network 192.168.192.0/24 --cluster-network 192.168.252.0/24 node1
# ceph.conf #自动生成的配置文件
# ceph-deploy-ceph.log #初始化日志
# ceph.mon.keyring #用于ceph mon 节点内部通讯认证的秘钥环文件

若是el7安装N及O，出现need_ssh
--no-ssh-copykey
```

![image-20240424015543853](6-ceph集群安装与部署/image-20240424015543853.png)

```shell
cephadm@node1:~/ceph-cluster$ cat ceph.conf
[global]
fsid = 96a78567-2c73-4b65-adf1-fb8a3c18766a
public_network = 192.168.192.0/24
cluster_network = 192.168.252.0/24
mon_initial_members = node1
mon_host = 192.168.192.150
auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required = cephx

#如果想要一下子将所有的mon节点都部署出来，我们可以执行下面的命令
ceph-deploy new --public-network 192.168.192.130/24 --cluster-network 192.168.252.0/24 mon01 mon02 mon03

cephadm@admin:~/ceph-cluster$ cat ceph.conf
[global]
fsid = a168efb2-3012-48b3-aac7-31a11c232235
public_network = 192.168.192.130/24
cluster_network = 192.168.252.0/24
mon_initial_members = mon01, mon02, mon03
mon_host = 192.168.192.131,192.168.192.132,192.168.192.133
auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required = cephx
```



没出这个问题

- ![image-20231021170352538](6-ceph集群安装与部署/image-20231021170352538.png)

  ```shell
  #原因分析：因为 python3.8 已经没有这个方法了
  cephadm@admin:~/ceph-cluster$ dpkg -l python3
  期望状态=未知(u)/安装(i)/删除(r)/清除(p)/保持(h)
  | 状态=未安装(n)/已安装(i)/仅存配置(c)/仅解压缩(U)/配置失败(F)/不完全安装(H)/触发器等待
  (W)/触发器未决(T)
  |/ 错误?=(无)/须重装(R) (状态，错误：大写=故障)
  ||/ 名称 版本 体系结构 描述
  +++-==============-==============-============-
  =========================================================================
  ii python3 3.8.2-0ubuntu2 amd64 interactive high-level objectoriented
  language (default python3 version)
  #解决方法：
  cephadm@admin:~/ceph-cluster$sudo vim /usr/lib/python3/dist-packages/ceph_deploy/hosts/remotes.py
  
  def platform_information(_linux_distribution=None):
  	""" detect platform information from remote host """
  	行首加#号注释下面两行
  	#linux_distribution = _linux_distribution or platform.linux_distribution
  	# distro, release, codename = linux_distribution()
  	
  	在上面两行下面添加下面6行
  	distro = release = codename = None
  	try:
  		linux_distribution = _linux_distribution or platform.linux_distribution
  		distro, release, codename = linux_distribution()
  	except AttributeError:
  		pass
  	.......
  ```

  ![image-20231021171607107](6-ceph集群安装与部署/image-20231021171607107-17305478470151.png)

## 6.3.4 mon节点

### 安装mon节点依赖

```shell
#在admin主机上，向mon节点安装mon组件
cephadm@admin:~/ceph-cluster$ ceph-deploy install --no-adjust-repos --nogpgcheck --mon mon01 mon02 mon03

[root@lab8106 ~]# ceph-deploy install kylin01 --repo-url=https://mirrors.tuna.tsinghua.edu.cn/ceph/rpm-quincy/el8/ --gpg-url=https://mirrors.tuna.tsinghua.edu.cn/ceph/keys/release.gpg

#或者直接在mon节点安装软件
[root@ceph-mon ~] apt -y install ceph-mon
```

安装完成后，发现自动创建了ceph用户

```shell
cephadm@node1:~/ceph-cluster$ getent passwd ceph
ceph:x:64045:64045:Ceph storage service:/var/lib/ceph:/usr/sbin/nologin
```

![image-20240423220250108](6-ceph集群安装与部署/image-20240423220250108.png)

验证在mon 节点已经自动安装并启动了ceph-mon 服务

```shell
cephadm@node1:~/ceph-cluster$ dpkg -l |grep ceph
cephadm@node1:~/ceph-cluster$ ps aux|grep ceph
```

![image-20240423220330144](6-ceph集群安装与部署/image-20240423220330144.png)

### 初始化mon节点生成配置信息

确定集群配置信息，根据集群规划修改

```shell
vim ceph.conf

若是3mon节点
[global]
fsid = a168efb2-3012-48b3-aac7-31a11c232235
public_network = 192.168.192.130/24
cluster_network = 192.168.252.0/24
mon_initial_members = mon01, mon02, mon03
mon_host = 192.168.192.131,192.168.192.132,192.168.192.133
auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required = cephx

单mon节点
[global]
fsid = 7d8af3fe-089e-40ee-85d0-2854ff3c1631
public_network = 192.168.192.0/24
cluster_network = 192.168.192.0/24
mon_initial_members = node1
mon_host = 192.168.192.137
auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required = cephx

[mon]
mon-allow-pool-size-one=true

[osd]
osd_pool_default_size = 1
osd_pool_default_min_size = 1
```

**初始化集群mon节点**

```shell
cephadm@node1:~/ceph-cluster$ ceph-deploy --overwrite-conf mon create-initial
```

查看生成的配置文件

- 节点初始化会生成一些ceph.bootstrap -mds/mgr/osd/rgw 等服务的keyring 认证文件，这些初始化文件拥有对ceph 集群的最高权限，所以一定要保存好。

```shell
cephadm@node1:~/ceph-cluster$ ll

ceph.bootstrap-mds.keyring 引导启动 mds的密钥文件
ceph.bootstrap-mgr.keyring 引导启动 mgr的密钥文件
ceph.bootstrap-osd.keyring 引导启动 osd的密钥文件
ceph.bootstrap-rgw.keyring 引导启动 rgw的密钥文件
ceph.client.admin.keyring ceph客户端和管理端通信的认证密钥，是最重要的
ceph.conf
ceph-deploy-ceph.log
ceph.mon.keyring
#结果显示：这里生成了一系列的与ceph集群相关的 认证文件
#注意：ceph.client.admin.keyring 拥有ceph集群的所有权限，一定不能有误。
```

- 此时在mon节点启动了一些进程

```shell
#到mon的节点上查看mon的自动开启相应的守护进程
[root@mon01 ~]ps aux|grep ceph
```

![image-20240423220754587](6-ceph集群安装与部署/image-20240423220754587.png)

```shell
cephadm@node1:~/ceph-cluster$ ls /etc/ceph/
ceph.conf  rbdmap  tmp_knw2l2z
```

![image-20240424021222677](6-ceph集群安装与部署/image-20240424021222677.png)

### 向admin节点推送admin密钥

在admin角色的主机上，把配置文件和admin密钥拷贝到Ceph集群各监控角色节点mon

- 注意：原则上要求：所有mon节点上的 ceph.conf 内容必须一致，如果不一致的话，可以通过下面命令同步

  ```shell
  ceph-deploy --overwrite-conf config push node1 node2 node3 n
  
  #集群admin节点的认证文件分发到admin节点
  ceph-deploy admin {admin-node}
  
  ceph-deploy admin --help
  #usage: ceph-deploy admin [-h] HOST [HOST ...]
  #Push configuration and client.admin key to a remote host.
  #positional arguments:
  #	HOST 	host to configure for Ceph administration
  #optional arguments:
  #	-h, --help show this help message and exit
  ```

在mon节点实现集群管理

```shell
#分发admin认证前，
cephadm@node1:~/ceph-cluster$ ls /etc/ceph/
ceph.conf  rbdmap  tmpaagml4w1

cephadm@node1:~/ceph-cluster$ ceph-deploy admin node1
cephadm@node1:~/ceph-cluster$ ls /etc/ceph/
ceph.client.admin.keyring  ceph.conf  rbdmap  tmpaagml4w1

结果显示：这里多了一个 ceph的客户端与服务端进行认证的密钥文件了
# ceph.client.admin.keyring 主要用于ceph节点与管理端的一个通信认证。
```

问题：虽然我们把认证文件传递给对应的admin主机了，但是admin节点是通过普通用户cephadm来进行交流的。而默认情况下，传递过去的认证文件，cephadm普通用户是无法正常访问的

```shell
#cephadm用户执行命令因文件权限会出错
[root@node1 ~] su - cephadm
cephadm@node1:~/ceph-cluster$ ceph -s
```

![image-20240423132945409](6-ceph集群安装与部署/image-20240423132945409.png)

**直接修改/etc/ceph/ceph.client.admin.keyring，让cephadm用户具有该文件的访问权限既可**

```shell
粗暴方式是chmod 777
```

在集群中需要运行ceph指令的节点上，为cephadm用户设置/etc/ceph/ceph.client.admin.keyring文件权限

````shell
cephadm@node1:~/ceph-cluster$ sudo apt install acl
cephadm@node1:~/ceph-cluster$ sudo setfacl -m u:cephadm:r /etc/ceph/ceph.client.admin.keyring
````

此时cephadm用户有了集群的管理权限

```shell
#消除 mon is allowing insecure global_id reclaim的报警信息
cephadm@node1:~/ceph-cluster$ ceph config set mon auth_allow_insecure_global_id_reclaim false

#再次查看没有告警信息
cephadm@node1:~/ceph-cluster$ ceph -s
```

![image-20240424030727092](6-ceph集群安装与部署/image-20240424030727092.png)

##### Q&A

若出现以下问题

```shell
[root@node1 ceph-cluster]# ceph -s
[errno 2] error connecting to the cluster

ceph配置目录下无keyring文件
[root@node1 ceph-cluster]# ls /etc/ceph/
ceph.conf  rbdmap  tmp71bbjebz

[root@node1 ceph-cluster]# cp *.keyring /etc/ceph/
[root@node1 ceph-cluster]# ceph -s
  cluster:
    id:     b206b31c-d9b1-412d-83da-f21e3212a6d8
    health: HEALTH_OK
 
  services:
    mon: 1 daemons, quorum node1 (age 113s)
    mgr: no daemons active
    osd: 0 osds: 0 up, 0 in
 
  data:
    pools:   0 pools, 0 pgs
    objects: 0 objects, 0 B
    usage:   0 B used, 0 B / 0 B avail
    pgs:     
```

## 6.3.5 mgr节点

Ceph-MGR工作的模式是事件驱动型的，简单来说，就是等待事件，事件来了则处理事件返回结果，又继续等待。

Ceph MGR 是自从 Ceph 12.2 依赖主推的功能之一，是负责 Ceph 集群管理的组件，它主要功能是把集群的一些指标暴露给外界使用。根据官方的架构原则上来说，mgr要有两个节点来进行工作。

对于测试环境其实一个就能够正常使用了,暂时先安装一个节点，后面再安装第二个节点。

### 安装mgr节点依赖

![image-20240423221447871](6-ceph集群安装与部署/image-20240423221447871.png)

```shell
ceph-deploy install --mgr node1
apt -y install ceph-mgr

cephadm@node2:~$ getent passwd ceph

dpkg -l |grep ceph# 之前是没有的，安装之后，多了
```

![image-20240423222058555](6-ceph集群安装与部署/image-20240423222058555.png)

且进程启动

![image-20240423222156128](6-ceph集群安装与部署/image-20240423222156128.png)

### 将mgr节点加入集群

在 admin 节点的 /ceph-cluster 目录下执行

```shell
cephadm@ceph-mon:~/ceph-cluster$ ceph-deploy mgr create node2

#自动在mgr01节点生成配置文件和用户
[root@mgr01 ~] ls /etc/ceph/
ceph.conf  rbdmap  tmp8zt3kkj8

[root@mgr01 ~] getent passwd ceph
ceph:x:64045:64045:Ceph storage service:/var/lib/ceph:/usr/sbin/nologin

#开启相关进程
[root@mgr01 ~] ps aux|grep ceph
ceph       35476  0.0  0.5  24468 11532 ?        Ss   20:45   0:00 /usr/bin/python3 /usr/bin/ceph-crash
ceph       43250  8.3  8.9 897816 176364 ?       Ssl  20:54   0:05 /usr/bin/ceph-mgr -f --cluster ceph --id mgr01 --setuser ceph --setgroup ceph
root       43375  0.0  0.0  12000   720 pts/2    S+   20:55   0:00 grep --color=auto ceph

#查看集群状态
cephadm@admin:~/ceph-cluster$ ceph -s
#结果显示：这个时候，service上，多了一个mgr的服务，在mgr01节点上，服务状态是 active。
```

防火墙没关

```shell
systemctl status firewalld
systemctl stop firewalld
systemctl disable firewalld
```

![image-20240424025322420](6-ceph集群安装与部署/image-20240424025322420.png)

![image-20240424031046905](6-ceph集群安装与部署/image-20240424031046905.png)

## 6.3.6 osd节点

要设置OSD环境，一般执行下面步骤：

- 要知道对应的主机上有哪些磁盘可以提供给主机来进行正常的使用。
- 格式化磁盘(非必须)
- ceph擦除磁盘上的数据
- 添加osd

```shell
#所有的存储节点主机都准备了两块额外的磁盘，
[root@store01 ~] lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
loop0    7:0    0  63.3M  1 loop /snap/core20/1828
loop1    7:1    0     4K  1 loop /snap/bare/5
loop2    7:2    0  63.5M  1 loop /snap/core20/2015
loop3    7:3    0 346.3M  1 loop /snap/gnome-3-38-2004/119
loop4    7:4    0 349.7M  1 loop /snap/gnome-3-38-2004/143
loop5    7:5    0  91.7M  1 loop /snap/gtk-common-themes/1535
loop6    7:6    0    46M  1 loop /snap/snap-store/638
loop7    7:7    0  49.9M  1 loop /snap/snapd/18357
loop8    7:8    0  40.9M  1 loop /snap/snapd/20290
sda      8:0    0    20G  0 disk 
├─sda1   8:1    0   512M  0 part /boot/efi
├─sda2   8:2    0     1K  0 part 
└─sda5   8:5    0  19.5G  0 part /
sdb      8:16   0    20G  0 disk 
sdc      8:32   0    20G  0 disk 
sr0     11:0    1   4.1G  0 rom  /media/store01/Ubuntu 20.04.6 LTS amd64

#如果不想查看大量无效设备的话，可以执行下面清理操作
sudo apt autoremove --purge snapd -y
```

```shell
DISK="/dev/sdX"

DISK="/dev/sdd"

## Zap the disk to a fresh, usable state (zap-all is important, b/c MBR has to be clean)
sgdisk --zap-all $DISK

## Wipe a large portion of the beginning of the disk to remove more LVM metadata that may be present
dd if=/dev/zero of="$DISK" bs=1M count=100 oflag=direct,dsync

## SSDs may be better cleaned with blkdiscard instead of dd
blkdiscard $DISK

## Inform the OS of partition table changes
partprobe $DISK
```

### 安装osd依赖

```shell
#1. 确认仓库配置
[root@store01 ~] cat /etc/apt/sources.list.d/ceph.listdeb https://mirror.tuna.tsinghua.edu.cn/ceph/debian-pacific/ focal main wget -q -O- https://download.ceph.com/keys/release.asc

#2. 安装OSD相关软件
#方法1: 在管理节点远程安装
cephadm@admin:~/ceph-cluster$ ceph-deploy install --release quincy --osd store01 
#方法2: 在OSD主机手动安装
[root@store01 ~] apt -y install ceph-osd

#3. 确认安装结果
#自动生成用户ceph
[root@store01 ~] tail -n1 /etc/passwd
[root@store01 ~] dpkg -l |grep ceph

ls /etc/ceph/
ps aux|grep ceph
```

### 查看所有可用的osd磁盘

```shell
#检查并列出OSD节点上所有可用的磁盘的相关信息
cephadm@admin:~/ceph-cluster$ ceph-deploy disk list node1
```

#### Q&A

##### Q1:字符串无decode

![image-20260813105206956](6-ceph集群安装与部署/image-20260813105206956.png)

```shell
sed -i "s/line = line.decode('utf-8')/line = line if isinstance(line, str) else line.decode('utf-8')/g" /usr/lib/python3.7/site-packages/ceph_deploy/osd.py
```

##### Q2:python3.8

![image-20240425135902182](6-ceph集群安装与部署/image-20240425135902182.png)

报错原因是 python 版本问题

```shell
# 修改375行,将 if line.startswith('Disk /'): 更改为 if line.startswith(b'Disk /')
#只在'Disk前加一个字母 b 即可
cephadm@admin:~$sudo vim +375 /usr/lib/python3/dist-packages/ceph_deploy/osd.py
```

![image-20240425140004253](6-ceph集群安装与部署/image-20240425140004253.png)

##### Q3:权限问题

```shell
cephadm@node1:~/ceph-cluster$ ceph-deploy disk list node3
很奇怪，权限问题
setfacl -m u:cephadm:rw /home/cephadm/ceph-cluster/*
```

![image-20240425141038172](6-ceph集群安装与部署/image-20240425141038172.png)

修改权限后可看

![image-20240425141127811](6-ceph集群安装与部署/image-20240425141127811.png)

### 清除OSD磁盘

在管理节点上使用ceph-deploy命令擦除计划专用于OSD磁盘上的所有分区表和数据以便用于OSD

注意: 如果硬盘是无数据的新硬盘此步骤可以不做

```shell
ceph-deploy disk zap [-h] [--debug] [HOST] DISK [DISK ...]
#说明此操操作本质上就是执行dd if=/dev/zero of=disk bs=1M count=10

for i in {0..2};do ceph-deploy disk zap 192.168.192.15$i /dev/sdb;done
```

### 集群添加osd节点

对于OSD的相关操作，可以通过 `ceph-deploy osd` 命令来进行，帮助信息如下

```shell
#查看帮助
cephadm@admin:~/ceph-cluster$ ceph-deploy osd --help

#帮助显示：这里提示了两类的存储机制：
#默认情况下用的就是 bluestore类型
#对于bluestore来说，它主要包括三类数据：
--data /path/to/data #ceph 保存的对象数据
--block-db /path/to/db-device #数据库,即为元数据
--block-wal /path/to/wal-device #数据库的 wal 日志
#生产建议data和wal日志分别存放

#对于filestore来说，它主要包括两类数据
--data /path/to/data #ceph的文件数据
--journal /path/to/journal #文件系统日志数据

#对于 osd来说，它主要有两个动作：
list 列出osd相关的信息
cephadm@admin:~/ceph-cluster$ ceph-deploy osd list store01
create 创建osd设备
```

```shell
ceph-deploy --overwrite-conf osd create node1 --data /dev/sdb
ceph-deploy --overwrite-conf osd create node2 --data /dev/sdb
ceph-deploy --overwrite-conf osd create node3 --data /dev/sdb
```

```shell
#查看命令执行后的ceph的集群状态
cephadm@admin:~/ceph-cluster$ ceph -s
#查看osd状态
cephadm@admin:~/ceph-cluster$ ceph osd status
```

![image-20231021235858359](6-ceph集群安装与部署/image-20231021235858359.png)

- 每个磁盘生成对应的一个逻辑卷
- 每个osd磁盘生成一个service

#### Q1：error while loading shared libraries: libibverbs.so.1

```shell
yum provides "*/libibverbs.so.1"
上次元数据过期检查：0:07:31 前，执行于 2026年08月19日 星期三 09时10分49秒。
rdma-core-35.0-3.ky10.aarch64 : RDMA core userspace libraries and daemons
仓库        ：@System
匹配来源：
文件名    ：/usr/lib64/libibverbs.so.1

rdma-core-35.0-3.ky10.aarch64 : RDMA core userspace libraries and daemons
仓库        ：ks10-adv-os
匹配来源：
文件名    ：/usr/lib64/libibverbs.so.1
```

安装rdma-core

```shell
yum install rdma-core
```



## 6.3.7 高可用扩展

### mgr扩展

当前只有一个Mgr节点主机,存在SPOF,添加新的Mgr节点实现高可用

Ceph Manager守护进程以Active/Standby模式运行，部署其它ceph-mgr守护程序可确保在Active节点或其上的ceph-mgr守护进程故障时，其中的一个Standby实例可以在不中断服务的情况下接管其任务。

```shell
#1. 在新mgr结点上安装mgr软件
#方法1:在管理节点远程在mgr02节点上安装Mgr软件
cephadm@admin:~/ceph-cluster$ ceph-deploy install --mgr mgr02
#方法2:在mgr02节点手动安装软件
[root@mgr02 ~]#apt -y install ceph-mgr

#2. 添加第二个 Mgr节点
cephadm@admin:~/ceph-cluster$ ceph-deploy mgr create mgr02

#3. 查看
cephadm@admin:~/ceph-cluster$ ceph -s
#结果显示：mgr01节点就是主角色节点，mgr02是从角色节点。
#关闭mgr01节点,mgr02节点自动成为active节点
[root@mgr01 ~]#reboot
[root@admin ~]#ceph -s
```

### mon扩展

当前只有一个mon结点主机，存在SPOF，添加新的mon结点实现高可用

如果 $n$ 个结点，至少需要保证 $\frac{n}{2}$ 个以上的健康mon结点，ceph集群才能正常使用

```shell
#先在新mon节点安装mon软件
ceph-deploy install --mon mon节点名称
#添加后续的mon节点命令
ceph-deploy mon add mon节点名称
#注意：如果add换成destroy，则变成移除mon节点
```

如：

```shell
#1. 在新的mon结点安装mon软件
#方法1:在mon02节点上安装mon软件
cephadm@admin:~/ceph-cluster$ ceph-deploy install --mon mon02
#方法2:在mon02节点手动安装mon软件也可以
[root@mon02 ~] apt -y install ceph-mon

#2. 添加在mon02节点
cephadm@admin:~/ceph-cluster$ ceph-deploy mon add mon02

#3. 添加mon03节点
cephadm@admin:~/ceph-cluster$ ceph-deploy install --mon mon03
cephadm@admin:~/ceph-cluster$ ceph-deploy mon add mon03

#4. 修改ceph配置添加后续的Mon节点信息
cephadm@admin:~/ceph-cluster$ vim ceph.conf
mon_host = 192.168.192.131,192.168.192.132,192.168.192.133
#同步ceph配置文件到所有ceph节点主机
cephadm@admin:~/ceph-cluster$ ceph-deploy --overwrite-conf config push admin mon0{1,2,3} mgr0{1,2} store0{1,2,3}

#5. 重新生成初始化配置信息
ceph-deploy --overwrite-conf mon create-initial
#注意：为了避免因为认证方面导致的通信失败，推荐使用 --overwrite-conf 参数

#6. 查看
cephadm@admin:~/ceph-cluster$ ceph -s
```

## 6.3.8 删除集群

```shell
#注意：如果部署过程出现问题，需要清空
ceph-deploy forgetkeys
ceph-deploy purge node1 node2 node3
ceph-deploy purgedata node1 node2 node3
# 进入集群配置文件 ceph-cluster
rm ceph.*

lvremove /dev/ceph-ff361b38-a44c-4d83-93ec-3362fbc57f96/osd-block-7819f40f-4157-4165-8f53-4be9de2e231f

vgremove ceph-ff361b38-a44c-4d83-93ec-3362fbc57f96

pvremove /dev/sdb
```

# 6.4 cephadm

> `cephadm`是一个用于管理 Ceph 集群的实用程序。以下列出了`cephadm`可以执行的一些操作：
>
> - 将Ceph容器添加到集群中。
> - 从集群中删除一个 Ceph 容器。
> - 更新 Ceph 容器。
>
> `cephadm` 不依赖于 Ansible、Rook 或 Salt 等外部配置工具。但是，这些外部配置工具可用于自动执行 cephadm 本身未执行的操作。要了解有关这些外部配置工具的更多信息，请访问其页面：
>
> - https://github.com/ceph/cephadm-ansible
> - https://rook.io/docs/rook/v1.10/Getting-Started/intro/
> - https://github.com/ceph/ceph-salt
>
> cephadm管理Ceph集群的整个生命周期：
>
> - 从引导过程(bootstraping process)开始，此时 `cephadm` 在但每个节点上创建了一个小型Ceph集群。这个集群由一个mon和mgr组成。
> - 然后，cephadm 使用编排接口 (orchestration interface) 扩展集群、添加主机并配置 Ceph 守护进程和服务。
>
> 可以通过 Ceph 命令行界面 (CLI) 或仪表板 (GUI) 执行此生命周期的管理。
>
> [cephadm 仅适用于 BlueStore OSD。集群中的 FileStore OSD 无法使用 cephadm 进行管理]( https://docs.ceph.com/en/quincy/cephadm/adoption/#:~:text=Cephadm%20works%20only%20with%20BlueStore%20OSDs.%20FileStore%20OSDs%20that%20are%20in%20your%20cluster%20cannot%20be%20managed%20with%20cephadm )

Cephadm 通过引导单个主机、扩展集群以包含任何其他主机，然后部署所需的服务来创建新的 Ceph 集群。

## 6.4.1 要求

要使用 cephadm 开始使用 Ceph，请按照部署新的 Ceph 集群中的说明进行操作。

- cephadm 是在 Ceph v15.2.0 (Octopus) 中引入的，不支持旧版本的 Ceph
- Python 3
- Systemd
- Podman or Docker for running containers
- Time synchronization (such as Chrony or the legacy `ntpd`)
- LVM2 for provisioning storage devices

任何现代 Linux 发行版都应该足够了。依赖项由下面的引导过程自动安装。

有关与 Podman 兼容的 Ceph 版本表，请参阅[与 Podman 版本的兼容性](https://docs.ceph.com/en/quincy/cephadm/compatibility/#cephadm-compatibility-with-podman)部分。并非每个版本的 Podman 都与 Ceph 兼容。

下表显示了哪些版本对预计可以一起使用或不能一起使用：

https://docs.ceph.com/en/quincy/cephadm/compatibility/#compatibility-with-podman-versions

![image-20240617124452939](6-ceph集群安装与部署/image-20240617124452939.png)

虽然并非所有 Podman 版本都针对所有 Ceph 版本进行了主动测试，但将 Podman 3.0 版或更高版本与 Ceph Quincy 及更高版本一起使用没有已知问题。

要将 Podman 与 Ceph Pacific 结合使用，您必须使用 2.0.0 或更高版本的 Podman。但是，Podman 版本 2.2.1 不适用于 Ceph Pacific。 已知“Kubic stable”可与 Ceph Pacific 配合使用，但它必须使用较新的内核运行。

**ubuntu**

https://blog.csdn.net/gengduc/article/details/134900065

https://blog.csdn.net/rookie23rook/article/details/128510437

### 稳定性

Cephadm 相对稳定，但仍在添加新功能，偶尔会发现错误。

Cephadm 对以下功能的支持仍在开发中：

- ceph-exporter deployment
- stretch mode integration
- 监控堆栈（转向 prometheus 服务发现并提供 TLS）
- RGW multisite deployment support (requires lots of manual steps currently)
- cephadm agent

如果 cephadm 命令失败或服务停止正常运行，请参阅 [暂停或禁用 cephadm](https://docs.ceph.com/en/quincy/cephadm/troubleshooting/#cephadm-pause)以获取有关如何暂停 Ceph 集群后台活动以及如何禁用 cephadm 的说明。



## 6.4.2 docker

### 在线安装

https://blog.csdn.net/ilyucs/article/details/106742754

```shell
yum -y install docker-engine

# 若安装报错，可能是podman冲突
yum erase podman buildah
```

### 下载containerd和docker

**离线安装**

在每台主机上操作

[下载页](https://github.com/containerd/containerd/releases) 

直接下载：cri-containerd-1.7.2-linux-amd64.tar.gz，该包里面包含了containerd、 ctr、crictl、containerd-shim等二进制文件，还有启动命令等，只要在/下解压即可。

```shell
tar xf cri-containerd-1.7.2-linux-amd64.tar.gz -C /
cat > /etc/crictl.yaml << EOF

runtime-endpoint: unix:///var/run/containerd/containerd.sock
image-endpoint: unix:///var/run/containerd/containerd.sock
timeout: 10
debug: false
EOF
```

#### 生成containerd配置文件

```shell
mkdir /etc/containerd
containerd config default > /etc/containerd/config.toml
```

修改 /etc/containerd/config.toml，

```shell
vi /etc/containerd/config.toml

## 用于从安全上下文中提取设备所有权信息，kubevirt cdi依赖该参数，不设置该参数可能出现无权限
device_ownership_from_security_context = true
## 调整日志
max_container_log_line_size = 163840
SystemdCgroup = true
```

修改/etc/systemd/system/containerd.service，

```shell
vim /etc/systemd/system/containerd.service
将`LimitNOFILE=infinity`改为`LimitNOFILE=655360` 
```

```shell
systemctl enable containerd && systemctl restart containerd

使用 crictl info 查看配置是否生效
```

#### 其他节点只需将相关文件拷贝过去启动即可

在node01上操作

```shell
for i in {1..3};do scp -rp /usr/local/bin node0$i:/usr/local/;scp -rp /usr/local/sbin node0$i:/usr/local/;scp /etc/containerd node0$i:/etc/; scp /etc/systemd/system/containerd.service node0$i:/etc/systemd/system/;done

for i in {2..2};do scp -rp /usr/local/bin node0$i:/usr/local/;scp -rp /usr/local/sbin node0$i:/usr/local/;scp /etc/containerd node0$i:/etc/; scp /etc/systemd/system/containerd.service node0$i:/etc/systemd/system/;done

for i in {2..2};do cmd=$(systemctl daemon-reload && systemctl enable containerd && systemctl restart containerd);ssh node0$i "$cmd";done
```

### docker

下载docker安装包 ：https://download.docker.com/linux/static/stable/x86_64/docker-20.10.23.tgz

解压 

```shell
tar xf docker-20.10.23.tgz
```

需要用到的二进制文件包括：docker 和 dockerd，拷贝到 /usr/bin/目录下即可。

```shell
mv docker/docker* /usr/bin/
```

创建 docker 用户

```shell
useradd -s /sbin/nologin docker
# 如果docker组存在，则使用 
useradd -s /sbin/nologin docker -g docker
```

启动的配置文件 docker.serivce 和 docker.socket 拷贝到 /usr/lib/systemd/system/，daemon.json文件放到/etc/docker目录

```shell
cat > /usr/lib/systemd/system/docker.service  <<EOF

[Unit]
Description=Docker Application Container Engine
Documentation=https://docs.docker.com
After=network-online.target docker.socket firewalld.service containerd.service
Wants=network-online.target
Requires=docker.socket

[Service]
Type=notify
# the default is not to use systemd for cgroups because the delegate issues still
# exists and systemd currently does not support the cgroup feature set required
# for containers run by docker
# ExecStart=/usr/bin/dockerd --graph=/data/docker -H fd:// --containerd=/run/containerd/containerd.sock --cri-containerd --debug
ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock --cri-containerd --debug
ExecReload=/bin/kill -s HUP \$MAINPID
TimeoutSec=0
RestartSec=2
Restart=always

# Note that StartLimit* options were moved from "Service" to "Unit" in systemd 229.
# Both the old, and new location are accepted by systemd 229 and up, so using the old location
# to make them work for either version of systemd.
StartLimitBurst=3

# Note that StartLimitInterval was renamed to StartLimitIntervalSec in systemd 230.
# Both the old, and new name are accepted by systemd 230 and up, so using the old name to make
# this option work for either version of systemd.
StartLimitInterval=60s

# Having non-zero Limit*s causes performance problems due to accounting overhead
# in the kernel. We recommend using cgroups to do container-local accounting.
# 可能会出现错误："Failed at step LIMITS spawning /usr/bin/dockerd: Operation not permitted"，则需要将LimitNOFILE=infinity 改成：LimitNOFILE=65530
LimitNOFILE=infinity
LimitNPROC=infinity
LimitCORE=infinity

# Comment TasksMax if your systemd version does not support it.
# Only systemd 226 and above support this option.
TasksMax=infinity

# set delegate yes so that systemd does not reset the cgroups of docker containers
Delegate=yes

# kill only the docker process, not all processes in the cgroup
KillMode=process

[Install]
WantedBy=multi-user.target
EOF
```

```shell
cat > /usr/lib/systemd/system/docker.socket <<EOF
[Unit]
Description=Docker Socket for the API
PartOf=docker.service

[Socket]
ListenStream=/var/run/docker.sock
SocketMode=0660
SocketUser=root
SocketGroup=docker

[Install]
WantedBy=sockets.target
EOF
```

启动docker

```shell
systemctl daemon-reload && systemctl enable docker --now
```

配置镜像加速和私有仓库

```shell
cat > /etc/docker/daemon.json <<EOF
{
  "registry-mirrors": ["https://vty0b0ux.mirror.aliyuncs.com"],
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "500m"
  },
  "storage-driver": "overlay2",
  "insecure-registries": ["registry.demo.com","192.168.59.249:5000"],
  "experimental": true
}
EOF
```

重启docker

```shell
systemctl restart docker
```

将node01上的docker配置文件复制到其他节点

```shell
for i in {2..5};do scp /usr/bin/docker* ceph0$i:/usr/bin/;scp -rp /etc/docker ceph0$i:/etc/;scp /usr/lib/systemd/system/docker.service ceph0$i:/usr/lib/systemd/system/;scp /usr/lib/systemd/system/docker.socket ceph0$i:/usr/lib/systemd/system/;done

for i in {2..2};do scp /usr/bin/docker* node0$i:/usr/bin/;scp -rp /etc/docker node0$i:/etc/;scp /usr/lib/systemd/system/docker.service node0$i:/usr/lib/systemd/system/;scp /usr/lib/systemd/system/docker.socket node0$i:/usr/lib/systemd/system/;done
```

在ceph02-05上操作

```shell
useradd -s /sbin/nologin docker 
systemctl daemon-reload && systemctl enable docker --now
```

## 6.4.3 cephadm

### 管理节点安装cephadm

https://docs.ceph.com/en/quincy/cephadm/install/

两种方法安装 `cephadm`

1. a [curl-based installation](https://docs.ceph.com/en/quincy/cephadm/install/#cephadm-install-curl) method 基于curl的安装方法
2. [distribution-specific installation methods](https://docs.ceph.com/en/quincy/cephadm/install/#cephadm-install-distros) 特定于发行版的安装

不能同时使用基于curl 的方法和特定于发行版的安装

在 Quincy 中，cephadm 不是作为从源代码编译的可执行文件分发的。该功能是在 Reef 版本中引入的。

#### 特定于发行版的安装

某些 Linux 发行版可能已经包含最新的 Ceph 软件包。在这种情况下，您可以直接安装cephadm。

**In CentOS Stream**:

```
dnf search release-ceph
dnf install --assumeyes centos-release-ceph-quincy
dnf install --assumeyes cephadm
```

**In Fedora**:

```
dnf -y install cephadm
```

**In SUSE**:

```
zypper install -y cephadm
```

**ubuntu LTS22**

```shell
apt install -y cephadm

whereis cephadm # 检查安装情况

# 输出如下内容
root@node01:/# whereis cephadm
cephadm: /usr/sbin/cephadm /usr/share/man/man8/cephadm.8.gz
```

**kylin linux**

15的依赖是有的，16以上的依赖不全，不能安装cephadm

el8的没依赖

```shell
# wget http://mirrors.163.com/ceph/rpm-octopus/el8/noarch/cephadm-15.2.17-0.el8.noarch.rpm 
wget http://mirrors.163.com/ceph/rpm-octopus/el7/noarch/cephadm-15.2.17-0.el7.noarch.rpm 
wget http://mirrors.163.com/ceph/rpm-quincy/el8/noarch/cephadm-17.2.7-0.el8.noarch.rpm 

chmod 600 /var/log/tallylog
rpm -ivh cephadm-15.2.17-0.el7.noarch.rpm
rpm -ivh 

切换cephadm版本
rpm -e cephadm

[root@ceph01 ~]# rpm -ivh cephadm-17.2.6-0.el8.noarch.rpm
错误：依赖检测失败：
	/usr/libexec/platform-python 被 cephadm-2:17.2.6-0.el8.noarch 需要
```

#### 基于curl的安装方法

首先，确定您要安装的 Ceph 版本。您可以使用版本页面查找最新的活动版本。例如，我们可能会发现 18.2.1 是最新的活跃版本。

使用curl 获取该版本的cephadm 版本。

```shell
CEPH_RELEASE=18.2.0 # replace this with the active release
curl --silent --remote-name --location https://download.ceph.com/rpm-${CEPH_RELEASE}/el9/noarch/cephadm
```

确保 cephadm 文件可执行：

```shell
chmod +x cephadm
```

该文件可以直接从当前目录运行：

```
./cephadm <arguments...>
```

如果您因错误（包括错误解释器消息）而在运行 cephadm 时遇到任何问题，则您可能没有安装 Python 或正确版本的 Python。

cephadm 工具需要 Python 3.6 或更高版本。您可以通过在命令前加上已安装的 Python 版本作为前缀，使用特定版本的 Python 手动运行 cephadm。例如：

```shell
python3.8 ./cephadm <arguments...>
```

尽管独立的 cephadm 足以引导集群，但最好在主机上安装 cephadm 命令。要安装提供 cephadm 命令的软件包，请运行以下命令：

```shell
./cephadm add-repo --release quincy
./cephadm install
```

通过运行以下命令确认 cephadm 现在位于您的 PATH 中：

```shell
which cephadm
# 成功的 cephadm 命令将返回以下内容：
/usr/sbin/cephadm
```

### 修改ceph源

**ubuntu LTS22**

```shell
#在管理节点准备脚本,注意以root身份执行
root@node1:cat > ceph_repo.sh <<EOF
#!/bin/bash
# 更新ceph的软件源信息
echo "deb https://mirror.tuna.tsinghua.edu.cn/ceph/debian-quincy/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/ceph.list 
wget -q -O- 'https://download.ceph.com/keys/release.asc' | apt-key add - 
apt update
EOF

bash ceph_repo.sh

#因为所有节点都会依赖于这些apt源信息，需要进行同步
[root@admin ~]for i in {156..157};do ssh -o StrictHostKeyChecking=no 192.168.192.$i bash < ceph_repo.sh;done

# 去其他结点查看
root@node02:/# cat /etc/apt/sources.list.d/ceph.list
deb https://mirror.tuna.tsinghua.edu.cn/ceph/debian-quincy/ focal main
```

### 检查

检查ceph各节点是否满足安装ceph集群，该命令需要在当前节点执行，比如要判断ceph02是否支持安装ceph集群，则在ceph02上执行

```shell
cephadm check-host --expect-hostname node01

docker (/usr/bin/docker) is present
systemctl is present
lvcreate is present
Unit chronyd.service is enabled and running
Hostname "ceph02" matches what is expected.
Host looks OK

## 也可以使用以下命令检查
cephadm check-host --expect-hostname `hostname`
```

## 6.4.4 基于cephadm创建集群

### 初始化集群

#### 先将docker镜像拉到本地

```shell
docker images --digests
docker pull --platform=linux/arm64 quay.io/ceph/ceph:v17.2.6
docker pull --platform=linux/amd64 quay.io/ceph/ceph:v17.2.6
docker pull --platform=linux/amd64 quay.io/ceph/ceph:v15.2.17
v14.2.22
```

#### 改cephadm的一些代码

```shell
vim /usr/sbin/cephadm
```

![image-20240608185248481](6-ceph集群安装与部署/image-20240608185248481.png)

![image-20240608185227794](6-ceph集群安装与部署/image-20240608185227794.png)

还有要改的，没改完全会报下面的错

#### 创建集群

cephadm bootstrap 过程是在单一节点上创建一个小型的ceph集群，包括一个ceph monitor和一个ceph mgr，监控组件包括prometheus、node-exporter等。

然后向集群中添加主机以扩展集群，进而部署其他服务

```shell
cephadm bootstrap --mon-ip 192.168.192.156 --cluster-network 10.168.192.0/24 --initial-dashboard-user admin --initial-dashboard-password admin

cephadm bootstrap --mon-ip 192.168.5.210 --cluster-network 10.168.192.0/24 --allow-overwrite --skip-dashboard

cephadm bootstrap --mon-ip 192.168.192.161 --allow-overwrite

cephadm bootstrap --mon-ip 192.168.3.233 --allow-overwrite

cephadm bootstrap --mon-ip 192.168.192.156 --cluster-network 10.168.192.0/24 --allow-overwrite --skip-dashboard

# 会卡很久
# 查看日志
tail -f /var/log/ceph/cephadm.log
```

![image-20240608194858189](6-ceph集群安装与部署/image-20240608194858189.png)

初始化时，指定了mon-ip、集群网段、dashboard初始用户名和密码

```shell
--mon-ip 192.168.59.241 \
--cluster-network 10.168.192.0/24 \
指定dashboard用户名和密码  
--initial-dashboard-user admin \
--initial-dashboard-password admin \
##  指定私钥和公钥
--ssh-private-key /root/.ssh/id_rsa \
--ssh-public-key /root/.ssh/id_rsa.pub \

## 启动前不拉取默认镜像
--skip-pull
## 指定私有镜像仓库
--registry-url registry.demo.com \
--registry-username admin \
--registry-password Harbor12345 
```

```shell
## 需要指定监控组件镜像
ceph config set mgr mgr/cephadm/container_image_prometheus registry.demo.com/prometheus/prometheus:v2.33.4
ceph config set mgr mgr/cephadm/container_image_grafana registry.demo.com/ceph/ceph-grafana:8.3.5
ceph config set mgr mgr/cephadm/container_image_alertmanager registry.demo.com/prometheus/alertmanager:v0.23.0
ceph config set mgr mgr/cephadm/container_image_node_exporter registry.demo.com/prometheus/node-exporter:v1.3.1
```

进入容器 执行

```shell
sudo /usr/sbin/cephadm shell --fsid 2e1228b0-0781-11ee-aa8a-000c2921faf1 -c /etc/ceph/ceph.conf -k /etc/ceph/ceph.client.admin.keyring

Or, if you are only running a single cluster on this host:

        sudo /usr/sbin/cephadm shell

退出容器执行
cephadm shell ceph -s

安装ceph-common工具，使bash支持原生命令
cephadm install ceph-common

ceph -s
ceph version
```

查看集群配置文件

```shell
ls /etc/ceph/

ceph.client.admin.keyring  是具有ceph管理员的秘钥
ceph.conf  是最小化配置文件
ceph.pub  是一个公钥，拷贝到其他节点后，可以免密登录。
```

#### 查看组件运行状态

```shell
ceph orch ps

ceph orch ls

ceph orch ls mgr
```

#### 删除不必要组件

```shell
ceph orch rm prometheus
ceph orch rm grafana
ceph orch rm alertmanager
ceph orch rm node-exporter
```

### ceph镜像导出

```shell
docker images  |grep -v "REPOSITORY" |awk '{print $1":"$2}' |xargs docker save -o ceph-images.tar

for i in {2..2};do scp ceph-images.tar node0$i:/root/;done
```

解压离线镜像

```shell
docker load -i ceph-images.tar
```

### 添加主机

```shell
Log: Opening SSH connection to 192.168.192.237, port 22
[conn=2] Connected to SSH server at 192.168.192.237, port 22
[conn=2]   Local address: 192.168.192.233, port 48926
[conn=2]   Peer address: 192.168.192.237, port 22
[conn=2] Beginning auth for user root
[conn=2] Auth failed for user root
[conn=2] Connection failure: Permission denied
[conn=2] Aborting connection

ssh-copy-id -f -i /etc/ceph/ceph.pub root@node237
```





将ceph.pub公钥拷贝到其他ceph节点

```shell
ssh-copy-id -f -i /etc/ceph/ceph.pub node02

for i in {2..5};do ssh-copy-id -f -i /etc/ceph/ceph.pub ceph0$i;done
```

#### 指定镜像

```shell
docker images --digests
docker pull --platform=linux/arm64 quay.io/ceph/ceph:v17.2.6
docker pull --platform=linux/amd64 quay.io/ceph/ceph:v17.2.6
```

使用cephadm将主机添加到存储集群中,执行添加节点命令后，会在目标节点拉到ceph/node-exporter镜像，需要一定时间，所以可提前在节点上将镜像导入。

```shell
cephadm shell ceph orch host add node02 192.168.192.157 --labels=mon,mgr,osd
ceph orch host add node237 192.168.3.237 --labels=mon,mgr,osd
```

```
Error EINVAL: check-host failed:
docker (/usr/bin/docker) is present
systemctl is present
Unit ntp.service is enabled and running
Hostname "node02" matches what is expected.
ERROR: lvcreate binary does not appear to be installed
```

在其他节点安装依赖

```shell
sudo apt-get install lvm2
```

查看加入集群的其他节点

```shell
root@node01:/# ceph orch host ls
HOST    ADDR             LABELS       STATUS  
node01  192.168.192.156  _admin               
node02  192.168.192.157  mon,mgr,osd          
2 hosts in cluster
```

#### 节点打标签

给节点打上指标标签后，后续可以按标签进行编排。

给节点打 `_admin` 标签，默认情况下，`_admin` 标签应用于存储集群中的 bootstrapped 主机， client.admin密钥被分发到该主机(ceph orch client-keyring {ls|set|rm})。
将这个标签添加到其他主机后，其他主机的/etc/ceph下也将有client.admin密钥。

```shell
## 给 ceph02、ceph03加上 _admin 标签  
ceph orch host label add ceph02 _admin
ceph orch host label add ceph03 _admin

## 给 ceph01-ceph04加上 mon 标签 
ceph orch host label add ceph01 mon
ceph orch host label add ceph02 mon
ceph orch host label add ceph03 mon
ceph orch host label add ceph04 mon
```

```shell
ceph orch host label add node01 mon,mgr,osd

ceph orch host ls

root@node01:/# ceph orch host ls
HOST    ADDR             LABELS              STATUS  
node01  192.168.192.156  _admin,mon,mgr,osd          
node02  192.168.192.157  mon,mgr,osd                 
2 hosts in cluster
```

##### 删除标签

删除节点上的_admin标签，并不会删除该节点上已有的`ceph.client.admin.keyring`密钥文件

```shell
ceph orch host label rm ceph03 label=_admin
```

新主机加入集群后，mon和mgr会自动扩展，最多5个mon，2个mgr

#### 手动调整

```shell
[root@ceph1 ~]# ceph orch apply mon ceph1,ceph2,ceph3
Scheduled mon update...
[root@ceph1 ~]# ceph orch apply mgr ceph1,ceph2,ceph3
Scheduled mon update...
```

#### 删除节点

```shell
ceph orch host rm <host> # 从集群中删除主机
```

### 添加mon

```shell
ceph orch apply mon node237
```





### 添加osd

- 设备必须没有分区
- 设备不得具有任何 LVM 状态
- 设备不能被挂载
- 设备不能包含文件系统
- 设备不得包含 Ceph BlueStore OSD
- 设备容量必须大于 5 GB

#### 初始化磁盘

添加OSD时，建议将磁盘先格式化为无分区的原始磁盘

https://rook.github.io/docs/rook/v1.10/Getting-Started/ceph-teardown/?h=sgdisk#zapping-devices

```shell
DISK="/dev/sdX"

DISK="/dev/sdd"

DISK="/dev/sdb"

## Zap the disk to a fresh, usable state (zap-all is important, b/c MBR has to be clean)
sgdisk --zap-all $DISK

## Wipe a large portion of the beginning of the disk to remove more LVM metadata that may be present
dd if=/dev/zero of="$DISK" bs=1M count=100 oflag=direct,dsync

## SSDs may be better cleaned with blkdiscard instead of dd
blkdiscard $DISK

## Inform the OS of partition table changes
partprobe $DISK
```

若 `AVAILABLE` 为 no，使用zap清除数据

```shell
查看各ceph节点有哪些磁盘是可用的，关注`AVAILABLE`列
# 查看设备列表，显示可用作OSD的设备
ceph orch device ls [--hostname=...] [--wide] [--refresh]

ceph orch device ls
```

```shell
ceph orch device zap <hostname> <path> # 擦除设备（清除设备）
ceph orch device zap --force node01 /dev/sdd
```

**GPT headers found**

之前磁盘被分区过，虽然删掉了分区，但是还存在 GPT 数据结构，使用 `sgdisk ` 删除

```shell
sgdisk --zap-all /dev/sdX
```

#### 添加OSD

```shell
# 创建新的OSD
ceph orch daemon add osd <host>:<device-path> [--verbose]

ceph orch daemon add osd node01:/dev/sdb

# 批量创建OSD
ceph orch apply osd --all-available-devices
```

### 删除服务

```shell
# 自动删除
ceph orch rm <service-name>

# 手动删除
ceph orch daemon rm <daemon name>... [--force]
```

### cephadm删除集群

**在每台主机上执行**

```shell
# 禁用自动扩展
ceph mgr module disable cephadm

cat /etc/ceph/ceph.conf

cephadm rm-cluster --zap-osds --fsid [] --force

lvremove /dev/ceph-ff361b38-a44c-4d83-93ec-3362fbc57f96/osd-block-7819f40f-4157-4165-8f53-4be9de2e231f

vgremove ceph-ff361b38-a44c-4d83-93ec-3362fbc57f96

pvremove /dev/sdb

systemctl status ceph-osd.target

# 发现相关依赖被删除
docker ps -a 

# 清理cephadm日志
rm -rf cephadm.log
```

## 6.4.5 主机管理

### 列出主机

```shell
ceph orch host ls [--format yaml] [--host-pattern <name>] [--label <label>] [--host-status <status>]
ceph orch host ls
```

- “host-pattern” 是一个与主机名匹配的正则表达式，它仅返回匹配的主机。
- “label” 仅返回具有指定标签的主机。
- “host-status” 仅返回具有指定状态（当前为“offline”或“maintenance”）的主机。
- 这些过滤标志的任意组合都是有效的。可以同时过滤名称、标签和状态，或者过滤名称、标签和状态的任何适当子集。

“detail”参数为基于 cephadm 的集群提供更多主机相关信息

```shell
# ceph orch host ls --detail
HOSTNAME     ADDRESS         LABELS  STATUS  VENDOR/MODEL                           CPU    HDD      SSD  NIC
ceph-master  192.168.122.73  _admin          QEMU (Standard PC (Q35 + ICH9, 2009))  4C/4T  4/1.6TB  -    1
1 hosts in cluster
```

### 添加主机

主机需要满足一些 [要求](https://docs.ceph.com/en/quincy/cephadm/install/#cephadm-host-requirements) ，不满足所有要求的主机无法被添加到集群中，可以使用检查指令，判断是否安装好cephadm所需的全部依赖。

```shell
cephadm check-host --expect-hostname node01
```

1. 在新主机的root用户的 `authorized_keys ` 文件夹中，安装集群的公共SSH密钥

   ```shell
   # ssh-copy-id -f -i /etc/ceph/ceph.pub root@*<new-host>*
   ssh-copy-id -f -i /etc/ceph/ceph.pub root@192.168.182.133
   ```

2. 告诉 Ceph 新节点是集群的哪一部分

   ```shell
   # ceph orch host add *<newhost>* [*<ip>*] [*<label1> ...*]
   ceph orch host add local-168-182-130 192.168.182.130
   # 最好显式提供主机 IP 地址。 如果 IP 是 未提供，则主机名将立即通过 将使用该 DNS 和该 IP。
   ```

还可以包含一个或多个标签以立即标记 新主机，例如，默认情况下，_admin 标签将使 cephadm 在 /etc/ceph 中维护 ceph.conf 文件和 client.admin 密钥环文件的副本：

```shell
ceph orch host add local-168-182-130 192.168.182.130 --labels _admin
```

### 删除主机

**删除所有守护程序后**，可以安全地从集群中移除主机 从它。

1. 要从主机中排出所有守护程序，请运行以下形式的命令

   ```shell
   # ceph orch host drain *<host>*
   ceph orch host drain local-168-182-130
   ```

   `_no_schedule` 和 `_no_conf_keyring` 标签将应用于主机。

   如果仅向排出守护进程，但将管理 conf 和 keyring 文件保留在主机上，可将 `--keep-conf-keyring`  添加在排除指令后

   ```shell
   ceph orch host drain *<host>* --keep-conf-keyring
   ```

   ```shell
   # 主机上的所有所有 osd 都将按计划删除。您可以通过以下方式检查 osd 删除进度：
   ceph orch osd rm status
   ```

   [osd删除细节](https://docs.ceph.com/en/quincy/cephadm/services/osd/#cephadm-osd-removal)

   orch host排出命令还支持--zap-osd-devices标志。在排空主机时设置此标志将导致 cephadm 在排空过程中删除它正在删除的 OSD 设备

   ```shell
   ceph orch host drain *<host>* --zap-osd-devices
   ```

   可以使用以下命令检查主机上是否没有守护程序：

   ```shell
   ceph orch ps <host>
   
   ceph orch ps local-168-182-130
   ```

2. 删除所有守护程序后，可以使用以下命令删除主机：

   ```shell
   # ceph orch host rm <host>
   ceph orch host rm local-168-182-130
   ```

3. 如果主机处于脱机状态且无法恢复，仍可以通过以下方法将其从群集中移除：

   ```shell
   # ceph orch host rm <host> --offline --force
   ceph orch host rm local-168-182-130 --offline --force
   ```

   这可能会导致数据丢失。此命令通过为每个 OSD 调用 osd purge-actual 来强制从集群中清除 OSD。仍包含此主机的任何服务规范都应手动更新。

### 主机标签

Orchestrator 支持将标签分配给主机。标签 是自由形式的，本身和每个主机都没有特定的含义 可以有多个标签。它们可用于放置指定的守护进程。

1. 添加标签

   ```shell
   # 为新添加的主机指定标签
   # ceph orch host add my_hostname --labels=my_label1
   ceph orch host add local-168-182-130 --labels=my_label1,my_label2
   
   # 为已经存在的主机添加标签
   # 也可以，ceph orch host label add my_hostname my_label
   ceph orch host label add local-168-182-130 my_label
   ```

2. 删除标签

   ```shell
   # ceph orch host label rm my_hostname my_label
   ceph orch host label rm local-168-182-130 my_label
   ```

特殊主机标签

以下主机标签对头孢具有特殊含义。 都始于 `_`

- `_no_schedule` ： 不要在此主机上调度或部署守护程序

  此标签可防止 cephadm 在此主机上部署守护程序。 如果它被添加到 已经包含 Ceph 守护进程的现有主机，将导致 cephadm 移动 其他位置的守护程序（OSD 除外，不会自动删除）。

- `_no_conf_keyring` ：不要在此主机上部署配置文件或密钥。 

  该标签实际上与 _no_schedule 相同，但它不适用于守护进程，它适用于由 cephadm 管理的客户端密钥环和 ceph conf 文件

- `_no_autotune_memory` ：不自动调整此主机上的内存

  此标签将阻止守护程序内存被调整，即使 osd_memory_target_autotune 或为一个或多个守护程序启用类似选项 在该主机上。

- `_admin` ：将 client.admin 和 ceph.conf 分发到此主机.

  该标签应用于集群中的第一台主机（最初运行 bootstrap 的地方），并且 client.admin 密钥设置为通过 ceph orch client-keyring ... 函数分发到该主机。

  将此标签添加到其他主机通常会导致 cephadm 在 /etc/ceph 中部署配置和密钥环文件

  从版本 16.2.10 (Pacific) 和 17.2.1 (Quincy) 开始，除了默认位置 `/etc/ceph/ cephadm` 还将配置和密钥环文件存储在` /var/lib/ceph/<fsid>/config` 目录中。

  ```shell
  ceph orch client-keyring …/etc/ceph/etc/ceph//var/lib/ceph/<fsid>/config
  ```

### 维护模式

将主机置于维护模式和退出维护模式（停止主机上的所有 Ceph 守护进程）

```shell
# 进入维护模式
# ceph orch host maintenance enter <hostname> [--force]
ceph orch host maintenance enter local-168-182-130

# 退出维护模式
# ceph orch host maintenance exit <hostname>
ceph orch host maintenance exit local-168-182-130
```

`--force ` 标志允许用户绕过警告（但不能绕过警报）。

`--yes-i-really-mean-it` 标志会绕过所有安全检查，并且无论如何都会尝试强制主机进入维护模式。

> 使用 –yes-i-really-mean-it 标志强制主机进入维护模式可能会导致数据可用性丧失、mon quorum 因运行的监视器太少而崩溃、mgr 模块命令（例如命令）变得无响应，以及许多其他可能的问题。请仅在您绝对确定自己知道自己在做什么的情况下使用此标志。

### 重新扫描主机设备(rescanning host devices)

某些服务器和外部机箱可能不会向内核注册设备移除或插入。在这些情况下，您需要在适当的主机上执行设备重新扫描。

重新扫描通常不会造成中断，可以使用以下 CLI 命令执行：

```shell
ceph orch host rescan <hostname> [--with-summary]
```

`with-summary` 提供了已发现和扫描的 HBA 数量的详细信息，以及失败的 HBA 数量

```shell
ceph orch host rescan rh9-ceph1 --with-summary
Ok. 2 adapters detected: 2 rescanned, 0 skipped, 0 failed (0.32s)
```

### 一次创建多个主机

通过提交 multi-document YAML 文件，可以使用 `ceph orch apply -i` 一次添加许多主机：

```yaml
service_type: host
hostname: node-00
addr: 192.168.0.10
labels:
- example1
- example2
---
service_type: host
hostname: node-01
addr: 192.168.0.11
labels:
- grafana
---
service_type: host
hostname: node-02
addr: 192.168.0.12
```

[这可以与服务规范](https://docs.ceph.com/en/quincy/cephadm/services/#orchestrator-cli-service-spec)相结合 ，以创建集群规范文件，从而通过一个命令部署整个集群。

在添加集群 SSH 密钥之前，必须将其复制到主机。`cephadm bootstrap --apply-spec`

### CRUSH相关

#### 设置主机的初始CRUSH位置

主机能包含 `location` 标签，这将指示 cephadm 创建位于指定层次结构的新CRUSH主机

```shell
service_type: host
hostname: node-00
addr: 192.168.0.10
location:
  rack: rack1
```

cephadm将创建 rack 级的CRUSH

`location` 标签仅影响初始CRUSH的位置。`location` 属性的后续更改将被忽略。此外，删除主机不会删除关联的 CRUSH 存储桶，除非向 orch host rm 命令提供 --rm-crush-entry 标志

#### 从CRUSH map中删除主机

`ceph orch host rm` 命令支持从 CRUSH 映射中删除关联的主机存储桶。这是通过提供 `--rm-crush-entry` 标志来完成的。

```shell
# cephadm 将尝试从 CRUSH map中删除主机存储桶，作为host删除的一部分
ceph orch host rm host1 --rm-crush-entry

# 如果执行失败，cephadm 将报告该故障，并且主机仍将处于 cephadm 的控制之下。
```

- 如果主机上部署了 OSD，则从 CRUSH 映射中删除将会失败。
- 首先使用 ceph orch host排出命令来在进行主机删除，及本指令执行。
- 删除OSD后，应该是可以执行成功的。

### 调整OS配置

#### 调整配置

Cephadm 可用于管理将 `sysctl` 设置应用于主机集的操作系统调整配置文件。

创建 YAML 文件

```shell
profile_name: 23-mon-host-profile
placement:
  hosts:
    - mon-host-01
    - mon-host-02
settings:
  fs.file-max: 1000000
  vm.swappiness: '13'
```

使用以下命令应用配置文件

```shell
ceph orch tuned-profile apply -i <tuned-profile-file-name>
```

该指令将配置文件将写入 `placement` 中指定的主机的 `/etc/sysctl.d/` 目录下，

然后在该主机上运行 `sysctl --system`

> 在 `/etc/sysctl.d/` 中写入的配置文件名是  `<profile-name>-cephadm-tuned-profile.conf`，其中 `<profile-name>` 是您在 YAML 规范中指定的 profile_name 设置。
>
> 我们建议按照通常的 sysctl.d NN-xxxxx 约定命名这些配置文件。由于 sysctl 设置按字典顺序应用（按指定设置的文件名排序），因此您可能需要仔细选择规范中的 profile_name，以便它在其他 conf 文件之前或之后应用。
>
> 仔细选择可确保此处提供的值根据需要覆盖或不覆盖其他 sysctl.d 文件中的值。

> 这些设置仅应用于主机级别，并不特定于任何特定的守护程序或容器。

> 当传递 --no-overwrite 选项时，应用调整配置文件是幂等的。此外，如果传递 --no-overwrite 选项，则不会覆盖具有相同名称的现有配置文件。

#### 查看配置

执行以下命令，查看cephadm当前管理的所有配置文件：

```shell
ceph orch tuned-profile ls
```

要进行修改并重新应用配置文件，请将 `--format yaml` 传递给 `tuned-profile ls` 命令。 `tuned-profile ls --format yaml` 命令以易于复制和重新应用的格式呈现配置文件。

#### 删除配置文件

要删除以前应用的配置文件

```shell
ceph orch tuned-profile rm <profile-name>
```

删除配置文件后，cephadm 会清除之前写入 /etc/sysctl.d 的文件。

#### 修改配置文件

可以通过重新应用与要修改的配置文件同名的 YAML 规范来修改配置文件，但可以使用以下命令调整现有配置文件中的设置。

要添加或修改现有配置文件中的设置：

```shell
ceph orch tuned-profile add-setting <profile-name> <setting-name> <value>
```

要从现有配置文件中删除设置：

```shell
ceph orch tuned-profile rm-setting <profile-name> <setting-name>
```

> 修改放置需要重新应用同名的配置文件。请记住，配置文件是通过其名称进行跟踪的，因此当应用与现有配置文件同名的配置文件时，它会覆盖旧的配置文件，除非传递 --no-overwrite 标志。

### 配置SSH

https://docs.ceph.com/en/quincy/cephadm/host-management/#ssh-configuration

### 配置主机名

https://docs.ceph.com/en/quincy/cephadm/host-management/#fully-qualified-domain-names-vs-bare-host-names

## 6.4.6 服务与进程管理

服务是一组配置在一起的守护进程。

### 查看服务状态

1. 命令行打印服务列表

   ```shell
   # 查看所有服务
   ceph orch ls
   # 打印 Orchestrator已知的服务列表
   ceph orch ls [--service_type type] [--service_name name] [--export] [--format f] [--refresh]
   ```

   - `--host` ：限制仅打印指定主机上的服务
   - `--type` ：仅打印特定类型的服务（mon、osd、mgr、mds、rgw）

2. 找到要检查其状态的服务

   ```shell
   # 查看指定服务
   ceph orch ls alertmanager
   ceph orch ls --service_name crash
   ```

3. 打印服务的状态

将已知的服务规范导出到 orchestrator

```shell
ceph orch ls --export
```

使用此命令导出的服务规范将导出为 yaml，并且该 yaml 可以与 ceph orch apply -i 命令一起使用。（见 [服务规范](#SERVICE_SPECIFICATION)）

```yaml
root@node01:~# ceph orch ls --host node01  --export
service_type: alertmanager
service_name: alertmanager
placement:
  count: 1
---
service_type: crash
service_name: crash
placement:
  host_pattern: '*'
---
service_type: grafana
service_name: grafana
placement:
  count: 1
spec:
  anonymous_access: true
---
service_type: mgr
service_name: mgr
placement:
  count: 2
---
service_type: mon
service_name: mon
placement:
  count: 5
---
service_type: node-exporter
service_name: node-exporter
placement:
  host_pattern: '*'
---
service_type: osd
service_name: osd
unmanaged: true
spec:
  filter_logic: AND
  objectstore: bluestore
---
service_type: prometheus
service_name: prometheus
placement:
  count: 1
```

### 查看进程状态

**守护进程** 是一个正在运行的 systemd 单元，是服务的一部分。

要查看守护程序的状态

1. 打印 orchestrator已知的所有守护程序的列表

   ```shell
   # 其实可以通过docker ps查看，但是不太直观，所以既然有ceph命令，肯定是用ceph查看更为详细直观了。
   ceph orch ps 
   ceph orch ps [--hostname host] [--daemon_type type] [--service_name name] [--daemon_id id] [--format f] [--refresh]
   
   ceph orch ps --daemon-type osd
   ceph orch ps --daemon-type [alertmanager|crash|grafana|mds|mgrmon|node-exporter|osd|prometheus|rgw]
   ```

2. 然后查询特定服务实例的状态（mon、osd、mds、rgw）。 对于 OSD，ID 是数字 OSD ID。对于 MDS 服务，id 是文件 系统名称：

   ```shell
   ceph orch ps --daemon_type osd --daemon_id 0
   ```

### 节点启动服务

```shell
## 查看节点
ceph orch host ls

## 部署监视器monitor
ceph orch apply mon <number-of-monitors>
# 需要确保在此列表中包括第一台（引导）主机
ceph orch apply mon local-168-182-130,local-168-182-131,local-168-182-132

## 部署 osd
# 查看
ceph orch device ls
# 开始部署
# 【第一种方式】告诉Ceph使用任何可用和未使用的存储设备，即Available为YES的所有设备：
ceph orch apply osd --all-available-devices
# 【第二种方式】或者使用下面命令指定使用的磁盘（推荐使用）
# ceph orch daemon add osd <host>:<device-path>
ceph orch daemon add osd local-168-182-130:/dev/sdb


## 部署mds
ceph orch apply mds <fs-name> --placement="<num-daemons> [<host1> ...]"
ceph orch apply mds myfs --placement="3 local-168-182-130 local-168-182-131 local-168-182-132"


## 部署RGW
# 	为特定领域和区域部署一组radosgw守护程序：
# ceph orch apply rgw <realm-name> <zone-name> --placement="<num-daemons> [<host1> ...]"
ceph orch apply rgw myorg us-east-1 --placement="3 local-168-182-130 local-168-182-131 local-168-182-132"
###说明：
#myorg : 领域名  （realm-name）
#us-east-1: 区域名 （zone-name）myrgw

### 部署ceph-mgr
ceph orch apply mgr local-168-182-130,local-168-182-131,local-168-182-132
```

### 服务规范

<span id="SERVICE_SPECIFICATION"></span>>

服务规范是一种用于指定服务部署的数据结构。除了 `placement` 或 `networks` 等参数之外，用户还可以设置服务配置项的初始值。对于每个 *参数配置项/参数值* ,cephadm使用以下指令设置其值

```shell
ceph config set <service-name> <param> <value>
```

如果在规范中发现无效的配置参数，cephadm 会发出健康警告`CEPHADM_INVALID_CONFIG_OPTION` ；如果尝试应用新配置选项时出现任何错误，会发出 `CEPHADM_FAILED_SET_OPTION` 

YAML 格式的服务规范示例

```shell
service_type: rgw
service_id: realm.zone
placement:
  hosts:
    - host1
    - host2
    - host3
config:
  param_1: val_1
  ...
  param_N: val_N
unmanaged: false
networks:
- 192.169.142.0/24
spec:
  # Additional service specific attributes.
```

https://docs.ceph.com/en/quincy/cephadm/services/#ceph.deployment.service_spec.ServiceSpec

#### 服务规范的应用

多个服务规范能够通过一个 多-文档 yaml生效，运行 `ceph orch apply -i` 指令

```shell
cat <<EOF | ceph orch apply -i -

service_type: mon
placement:
  host_pattern: "mon*"
---
service_type: mgr
placement:
  host_pattern: "mgr*"
---
service_type: osd
service_id: default_drive_group
placement:
  host_pattern: "osd*"
data_devices:
  all: true
EOF
```

#### 服务规范修改

如果服务已经通过 ceph orch apply... 启动，那么直接更改服务规范会很复杂。

我们建议按照以下说明导出正在运行的服务规范，而不是尝试直接更改服务规范：

```shell
ceph orch ls --service-name rgw.<realm>.<zone> --export > rgw.<realm>.<zone>.yaml
ceph orch ls --service-type mgr --export > mgr.yaml
ceph orch ls --export > cluster.yaml
```

然后可以如上所述更改并重新应用规范。

#### 更新服务规范

Ceph Orchestrator 在 ServiceSpec 中维护每个服务的声明状态。

对于某些操作，例如更新 RGW HTTP 端口，我们需要更新现有规范。

1. 列出当前的 `ServiceSpec`:

   ```
   ceph orch ls --service_name=<service-name> --export > myservice.yaml
   ```

2. 更新yaml服务规范文件:

   ```
   vi myservice.yaml
   ```

3. 应用新的 `ServiceSpec`：

   ```
   ceph orch apply -i myservice.yaml [--dry-run]
   ```

### 进程放置

为了让 orchestrator 部署服务，它需要知道在哪里部署守护进程以及部署多少个。这就是放置规范的作用。放置规范可以作为命令行参数或在 YAML 文件中传递。

> cephadm 不会在带有 `_no_schedule` 标签的主机上部署守护进程

> `apply` 指令不太容易理解，所以建议使用 YAML 格式的放置规范
>
> 每个 `ceph orch apply <service-name>` 命令都会取代之前的命令
>
> ```shell
> ceph orch apply mon host1
> ceph orch apply mon host2
> ceph orch apply mon host3
> ```
>
> 这导致只有一个主机应用了监视器：主机 3。第一个命令在 host1 上创建一个监视器。然后第二个命令破坏 host1 上的监视器并在 host2 上创建一个监视器。然后第三个命令破坏 host2 上的监视器并在 host3 上创建一个监视器。在这种情况下，此时，host3 上只有一个监视器。
>
> 为了确保将监视器应用于这三个主机中的每一台，请运行以下命令：
>
> ```shell
> ceph orch apply mon "host1,host2,host3"
> ```
>
> 所以为了避免覆盖，使用yaml文件进行进程放置 (daemon placement)
>
> ```shell
> ceph orch apply -i file.yaml
> ```
>
> ```yaml
> service_type: mon
> placement:
> hosts:
>    - host1
>    - host2
>    - host3
> ```

#### 指定主机的进程放置

守护进程可以通过简单指定来明确地放置在主机上

```shell
# 明确地将 prometheus 服务放置在主机host1 host2 host3上
ceph orch apply prometheus --placement="host1 host2 host3"
```

- 相应的 YAML 配置为

  ```yaml
  service_type: prometheus
  placement:
    hosts:
      - host1
      - host2
      - host3
  ```

```shell
# MON 和其他服务可能需要一些增强的网络规范
ceph orch daemon add mon --placement="myhost:[v2:1.2.3.4:3300,v1:1.2.3.4:6789]=name"
```

- `[v2:1.2.3.4:3300,v1:1.2.3.4:6789]`是监视器的网络地址，并`=name`指定新监视器的名称。

#### 按标签的进程放置

守护进程放置可以限制为与特定标签匹配的主机。

1. 为主机指定标签

   ```shell
   # 为 hostname 添加 mylabel 标签
   ceph orch host label add *<hostname>* mylabel
   # 要查看当前主机和标签，请运行以下命令：
   ceph orch host ls
   
   ceph orch host label add host1 mylabel
   ceph orch host label add host2 mylabel
   ceph orch host label add host3 mylabel
   ceph orch host ls
   
   HOST   ADDR   LABELS  STATUS
   host1         mylabel
   host2         mylabel
   host3         mylabel
   host4
   host5
   ```

2. 按标签部署守护进程

   ```shell
   # 通过运行以下命令告诉 cephadm 根据标签部署守护进程：
   ceph orch apply prometheus --placement="label:mylabel"
   ```

   - 相应的 YAML 

     ```yaml
     service_type: prometheus
     placement:
       label: "mylabel"
     ```

#### 按模式匹配的进程放置



#### 更改守护进程的数量

通过指定`count`，将仅创建指定数量的守护进程：

```shell
ceph orch apply prometheus --placement=3
```

要在主机子集上部署*守护程序*，请指定数量：

```shell
# 仅部署两个服务，所以仅选择两台主机部署
ceph orch apply prometheus --placement="2 host1 host2 host3"
```

- ```yaml
  service_type: prometheus
  placement:
    count: 3
  ```

如果数量大于主机数量，cephadm 将为每个主机部署一个：

```shell
ceph orch apply prometheus --placement="3 host1 host2"
```

- ```yaml
  service_type: prometheus
  placement:
    count: 2
    hosts:
      - host1
      - host2
      - host3
  ```

#### 守护进程共置

cephadm 支持在同一主机上部署多个守护进程

```yaml
service_type: rgw
placement:
  label: rgw
  count_per_host: 2
```

每个主机部署多个守护进程的主要原因是在同一主机上运行多个 RGW 和 MDS 守护进程可以获得额外的性能优势。

- [允许 MGR 守护进程共置](https://docs.ceph.com/en/quincy/cephadm/services/mgr/#cephadm-mgr-co-location)。
- [指定网关](https://docs.ceph.com/en/quincy/cephadm/services/rgw/#cephadm-rgw-designated-gateways)。

#### 算法描述

Cephadm 不断将集群中 **实际运行的守护进程列表** 与 **进程放置的服务规范列表** 进行比较。Cephadm 会根据需要添加新守护进程并删除旧守护进程，以符合服务规范。

Cephadm 执行以下操作来保持符合服务规范。

1. Cephadm 首先选择候选主机列表。Cephadm 会查找明确的主机名并选择它们。
2. 如果 cephadm 未找到明确的主机名，它会查找标签规范。
3. 如果规范中未定义标签，cephadm 会根据主机模式选择主机。
4. 如果未定义主机模式，作为最后的手段，cephadm 会选择所有已知主机作为候选主机。

Cephadm 知道正在运行服务的现有守护进程并试图避免移动它们。

```yaml
service_type: mds
service_name: myfs
placement:
  count: 3
  label: myfs
```

- 该服务规范指示 cephadm 在整个集群中标记为 `myfs` 的主机上部署三个守护进程。
- 如果候选主机上部署的守护程序少于三个，cephadm 会随机选择要部署新守护程序的主机
- 如果候选主机上部署的守护程序超过三个，cephadm 会删除现有守护程序。
- 最后，cephadm 删除候选主机列表之外的主机上的守护程序。

如果放置规范选择的主机数量少于 `count` 所需的数量，cephadm 将仅在选定的主机上部署。

### 额外的容器参数

https://docs.ceph.com/en/quincy/cephadm/services/#extra-container-arguments

### 额外的入口参数

https://docs.ceph.com/en/quincy/cephadm/services/#extra-entrypoint-arguments

### 自定义配置文件

https://docs.ceph.com/en/quincy/cephadm/services/#custom-config-files

Cephadm 支持为守护进程指定各种配置文件。为此，用户必须提供配置文件的内容以及守护进程容器内应挂载的位置。

在应用指定了自定义配置文件的 YAML 规范并让 cephadm 重新部署指定了配置文件的守护进程后，这些文件将在守护进程容器的指定位置挂载。

服务规范示例：

```shell
service_type: grafana
service_name: grafana
custom_configs:
  - mount_path: /etc/example.conf
    content: |
      setting1 = value1
      setting2 = value2
  - mount_path: /usr/share/grafana/example.cert
    content: |
      -----BEGIN PRIVATE KEY-----
      V2VyIGRhcyBsaWVzdCBpc3QgZG9vZi4gTG9yZW0gaXBzdW0gZG9sb3Igc2l0IGFt
      ZXQsIGNvbnNldGV0dXIgc2FkaXBzY2luZyBlbGl0ciwgc2VkIGRpYW0gbm9udW15
      IGVpcm1vZCB0ZW1wb3IgaW52aWR1bnQgdXQgbGFib3JlIGV0IGRvbG9yZSBtYWdu
      YSBhbGlxdXlhbSBlcmF0LCBzZWQgZGlhbSB2b2x1cHR1YS4gQXQgdmVybyBlb3Mg
      ZXQgYWNjdXNhbSBldCBqdXN0byBkdW8=
      -----END PRIVATE KEY-----
      -----BEGIN CERTIFICATE-----
      V2VyIGRhcyBsaWVzdCBpc3QgZG9vZi4gTG9yZW0gaXBzdW0gZG9sb3Igc2l0IGFt
      ZXQsIGNvbnNldGV0dXIgc2FkaXBzY2luZyBlbGl0ciwgc2VkIGRpYW0gbm9udW15
      IGVpcm1vZCB0ZW1wb3IgaW52aWR1bnQgdXQgbGFib3JlIGV0IGRvbG9yZSBtYWdu
      YSBhbGlxdXlhbSBlcmF0LCBzZWQgZGlhbSB2b2x1cHR1YS4gQXQgdmVybyBlb3Mg
      ZXQgYWNjdXNhbSBldCBqdXN0byBkdW8=
      -----END CERTIFICATE-----
```

为了使这些新的配置文件真正挂载到守护进程的容器中

```shell
ceph orch redeploy <service-name>

ceph orch redeploy grafana
```

### 删除服务

```shell
ceph orch rm <service-name>
ceph orch rm rgw.myrgw
```

### 禁用守护进程的自动部署

Cephadm 支持根据每个服务禁用守护进程的自动部署和删除。CLI 支持两个命令来实现此功能。

- 完全删除服务，见上节

要禁用守护进程的自动管理，请`unmanaged=True`在 服务规范（`mgr.yaml`）中设置。

`mgr.yaml`

```shell
service_type: mgr
unmanaged: true
placement:
  label: mgr
```

```shell
ceph orch apply -i mgr.yaml
```

---

Cephadm 还支持**使用 `ceph orch set-unmanaged` 和 `ceph orch set-managed` 命令将 unmanaged 参数设置为 true 或 false** 。该命令采用服务名作为唯一参数（由 `ceph orch ls` 列出） 

```shell
# 为mon服务的自动部署设置true
ceph orch set-unmanaged mon
# 为mon服务的自动部署设置false
ceph orch set-managed mon
```

在服务规范中应用此更改后，cephadm 将不再部署任何新的守护程序（即使放置规范与其他主机匹配）。

> The “osd” service used to track OSDs that are not tied to any specific service spec is special and will always be marked unmanaged. Attempting to modify it with `ceph orch set-unmanaged` or `ceph orch set-managed` will result in a message `No service of name osd found. Check "ceph orch ls" for all known services`

### 手动部署进程

#### 在主机上手动部署守护进程

此工作流程的用例非常有限，只应在极少数情况下使用。

1. 通过获取现有规范、添加 `unmanaged: true` 并应用修改后的规范来修改服务的服务规范

2. 然后使用以下命令手动部署守护程序

   ```shell
   ceph orch daemon add <daemon-type>  --placement=<placement spec>
   ceph orch daemon add mgr --placement=my_host
   ```

   从服务规范中删除 unmanaged: true 将启用该服务的协调循环，并可能导致删除守护程序，具体取决于放置规范。

### 手动从主机中删除守护程序

```shell
ceph orch daemon rm <daemon name>... [--force]

ceph orch daemon rm mgr.my_host.xyzxyz
```

### MON服务

https://docs.ceph.com/en/quincy/cephadm/services/mon/

典型的 Ceph 集群有三到五个监视器守护进程，分布在不同主机上。如果集群中有五个或更多节点，我们建议部署五个监视器。

Ceph 会在集群增长时自动部署监视器守护进程，并在集群缩小时自动缩减监视器守护进程。此自动增长和收缩的顺利执行取决于正确的子网配置。

cephadm 引导程序将集群中的第一个监视器守护进程分配给特定子网。`cephadm`将该子网指定为集群的默认子网。除非 cephadm 被指示执行其他操作，否则新的监视器守护进程将默认分配给该子网。

如果集群中的所有 ceph 监视器守护进程都在同一个子网中，则无需手动管理 ceph 监视器守护进程。 `cephadm`当新主机添加到集群时，将根据需要自动向子网添加最多五个监视器。

#### 为监视器指定特定子网

```shell
ceph config set mon public_network *<mon-cidr-network>*

ceph config set mon public_network 10.1.2.0/24
```

Cephadm 仅在具有指定子网内的 IP 地址的主机上部署新的监视守护进程。

您还可以使用网络列表指定两个公共网络：

```shell
ceph config set mon public_network *<mon-cidr-network1>,<mon-cidr-network2>*

ceph config set mon public_network 10.1.2.0/24,192.168.0.1/24
```

#### 在特定网络上部署监视器

您可以明确指定每个监视器的 IP 地址或 CIDR 网络，并控制每个监视器所在的位置。

1. 要禁用自动监视器部署，请运行以下命令：

   ```shell
   ceph orch apply mon --unmanaged
   ```

2. 要部署每个附加监视器：

   ```shell
   ceph orch daemon add mon *<host1:ip-or-network1>
   ```

例如，要`newhost1` 使用 IP 地址 `10.1.2.123` 部署第二台监视器，并在网络`newhost2`  `10.1.2.0/24` 上部署第三台监视器进程，请运行以下命令：

```shell
ceph orch apply mon --unmanaged
ceph orch daemon add mon newhost1:10.1.2.123
ceph orch daemon add mon newhost2:10.1.2.0/24
```

现在，启用守护进程的自动放置

```shell
ceph orch apply mon --placement="newhost1,newhost2,newhost3" --dry-run
```

最后通过删除 --dry-run 应用这个新的放置

```shell
ceph orch apply mon --placement="newhost1,newhost2,newhost3"
```

#### 将监视器移至不同网络

https://docs.ceph.com/en/quincy/cephadm/services/mon/#moving-monitors-to-a-different-network

#### 设置显示器的CRUSH位置



### MGR服务

https://docs.ceph.com/en/quincy/cephadm/services/mgr/

### OSD服务

#### 列出设备

ceph-volume 按顺序不时扫描群集中的每个主机，以确定存在哪些设备以及它们是否有资格用作 OSD

```shell
# 输出发现的设备列表
# ceph orch device ls [--hostname=...] [--wide] [--refresh]
ceph orch device ls

# 使用 --wide 选项提供与设备相关的所有详细信息， 包括设备可能不符合用作 OSD 条件的任何原因。
ceph orch device ls --wide
```

“Health”、“Ident”和“Fault”的字段。此信息由与[libstoragemgmt](https://github.com/libstorage/libstoragemgmt)的集成提供。默认情况下，此集成被禁用。（因为[libstoragemgmt](https://github.com/libstorage/libstoragemgmt)可能与您的硬件不 100% 兼容）。

> 尽管 libstoragemgmt库执行标准 SCSI 查询调用，但无法保证您的固件完全实现这些标准。这可能会导致某些较旧的硬件出现不稳定行为，甚至总线重置。因此，建议在启用此功能之前，先测试硬件与 libstoragemgmt 的兼容性，以避免服务意外中断。
>
> 有许多方法可以测试兼容性，最简单的方法是使用 `cephadm shell` 直接调用 `libstoragemgmt` 
>
> ```shell
> cephadm shell lsmcli ldl
> # 如果支持的话，应该有如下输出：
> Path     | SCSI VPD 0x83    | Link Type | Serial Number      | Health Status
> ----------------------------------------------------------------------------
> /dev/sda | 50000396082ba631 | SAS       | 15P0A0R0FRD6       | Good
> /dev/sdb | 50000396082bbbf9 | SAS       | 15P0A0YFFRD6       | Good
> ```

要让cephadm包含这些字段，需要启用 `device_enhanced_scan` 选项。

```shell
ceph config set mgr mgr/cephadm/device_enhanced_scan true
```

在成功启用 libstoragemgmt 支持后，输出会如下

```shell
# ceph orch device ls
Hostname   Path      Type  Serial              Size   Health   Ident  Fault  Available
srv-01     /dev/sdb  hdd   15P0A0YFFRD6         300G  Good     Off    Off    No
srv-01     /dev/sdc  hdd   15R0A08WFRD6         300G  Good     Off    Off    No
:
```

- libstoragemgmt 已确认驱动器的运行状况以及与驱动器机箱上的标识和故障 LED 进行交互的能力。
- 当前版本的 libstoragemgmt (1.8.8) 仅支持基于 SCSI、SAS 和 SATA 的本地磁盘。没有对 NVMe 设备 (PCIe) 的官方支持

#### 创建新的OSD

1. 为了部署 OSD，必须有一个可用于部署 OSD 的存储设备。`ceph orch ls` 显示所有集群主机上的存储设备清单
2. 如果满足以下所有条件，则认为存储设备可用 *available* ：Ceph 不会在不可用的设备上配置 OSD。
   - 该设备必须没有分区。 
   - 设备不得具有任何 LVM 状态。
   - 不得安装该设备。
   - 该设备不得包含文件系统。 
   - 设备不得包含 Ceph BlueStore OSD。 该设备必须大于 5 GB。
3. 创建新的OSDs

**使用任何可用和未使用的存储设备**

```shell
# 如果将新磁盘添加到群集，它们将自动用于 创建新的 OSD。
ceph orch apply osd --all-available-devices
```

这还意味着 ceph orch apply 命令后所有 *available*（例如通过切换）的驱动器将被自动找到并添加到集群中。

- 如果您向集群添加新磁盘，它们将自动用于创建新的 OSD。
- 如果删除 OSD 并清理 LVM 物理卷，将自动创建新的 OSD。

要禁用在可用设备上自动创建 OSD，请使用 unmanaged 参数：

```shell
ceph orch apply osd --all-available-devices --unmanaged=true
```

**ceph orch apply 的默认行为会导致 cephadm 不断进行协调。这意味着 cephadm 一旦检测到新驱动器就会创建 OSD。**

**设置 `unmanaged: True` 将禁用 OSD 的创建。如果设置了unmanaged: True，即使应用新的OSD服务也不会发生任何事情。** 

**ceph orch daemon add 创建 OSD，但不添加 OSD 服务。**



**指定主机上的特定设备创建OSD**

```shell
# ceph orch daemon add osd *<host>*:*<device-path>*
ceph orch daemon add osd local-168-182-133:/dev/sdb
ceph orch daemon add osd local-168-182-133:/dev/sdc

# 或者
# ceph orch daemon add osd host1:data_devices=/dev/sda,/dev/sdb,db_devices=/dev/sdc,osds_per_device=2
ceph orch daemon add osd local-168-182-133:data_devices=/dev/sdb,/dev/sdc

# 使用lvm
# ceph orch daemon add osd *<host>*:*<lvm-path>*
ceph orch daemon add osd host1:/dev/vg_osd/lvm_osd1701
```

**试运行，不是真正的执行**

```shell
# --dry-run 标志使 orchestrator 呈现将要发生的情况的预览，而无需实际创建 OSD。
ceph orch apply osd --all-available-devices --dry-run
```

#### 删除OSD

```shell
# ceph orch osd rm <osd_id(s)> [--replace] [--force]
ceph orch osd rm 0
```

- 从集群中撤出所有归置组（PG）
- 从集群中删除无PG的OSD

```shell
### 1.停止osd进程
ceph osd stop x  //(x 可以通过ceph osd ls 查看)
#停止osd的进程，这个是通知集群这个osd进程不在了，不提供服务了，因为本身没权重，就不会影响到整体的分布，也就没有迁移

### 2.将节点状态标记为out
ceph osd out osd.x
#停止到osd的进程，这个是通知集群这个osd不再映射数据了，不提供服务了，因为本身没权重，就不会影响到整体的分布，也就没有迁移

### 3. 从crush中移除节点
ceph osd crush remove osd.x
# 这个是从crush中删除，

### 4. 删除节点
ceph osd rm osd.x
# 这个是从集群里面删除这个节点的记录ls

### 5. 删除节点认证（不删除编号会占住）
ceph auth del osd.x
#这个是从认证当中去删除这个节点的信息

#【注意】
#比如卸载了node3的某osd,(osd.x 即： node:/dev/sdb),在node3上执行以下操作，可以后继续使用node3:/dev/sdb
lvremove /dev/ceph-3f728c86-8002-47ab-b74a-d00f4cf0fdd2/osd-block-08c6dc02-85d1-4da2-8f71-5499c115cd3c  // dev 后的参数可以通过lsblk查看
vgremove  ceph-3f728c86-8002-47ab-b74a-d00f4cf0fdd2
pgremove /dev/sdb
```

**监控OSD删除的状态**

```shell
ceph orch osd rm status
```

**停止删除 OSD**

```shell
# ceph orch osd rm stop <osd_id(s)>
ceph orch osd rm stop 4
```

#### 替换OSD

```shell
ceph orch osd rm <osd_id(s)> --replace [--force]

ceph orch osd rm 4 --replace
```

新的OSD将替换移除掉的OSD，要求新OSD必须创建在旧OSD相同的主机上

**保留OSD ID**

‘destroyed’ 标志用于确定哪些 OSD id 将在下一个 OSD 部署中重用。

https://docs.ceph.com/en/quincy/cephadm/services/osd/#replacing-an-osd

#### 擦除设备

擦除 (zap) 设备以便可以重复使用。 zap 在远程主机上调用 ceph-volume zap。

```shell
ceph orch device zap <hostname> <path>
ceph orch device zap my_hostname /dev/sdx
```

如果未设置 `unmanaged` 标志，cephadm 会自动部署与 OSDSpec 匹配的驱动器。

- 例如，如果您在创建 OSD 时使用 all-available-devices 选项，则当您 zap 设备时，cephadm Orchestrator 会自动在该设备中创建新的 OSD。

#### 激活现有 OSD

如果重新安装主机的操作系统，则需要激活现有的 OSD。对于这种场景，cephadm 提供了一个包装器激活主机上的所有现有 OSD

```shell
# ceph cephadm osd activate <host>...
ceph cephadm osd activate local-168-182-133
```

#### OSD服务规范

https://docs.ceph.com/en/quincy/cephadm/services/osd/#advanced-osd-service-specifications

### RGW服务

https://docs.ceph.com/en/quincy/cephadm/services/rgw/

### MDS服务

https://docs.ceph.com/en/quincy/cephadm/services/mds/

### NFS服务

https://docs.ceph.com/en/quincy/cephadm/services/nfs/

### ISCSI服务

https://docs.ceph.com/en/quincy/cephadm/services/iscsi/

### 监控服务

Ceph Dashboard 使用 Prometheus、Grafana 和相关工具来存储和可视化有关集群利用率和性能的详细指标。

Ceph 用户有以下三种选择

- 让 cephadm 部署并配置这些服务。这是引导新集群时的默认设置，除非使用 --skip-monitoring-stack 选项。
- 手动部署和配置这些服务。建议在其环境中拥有现有 prometheus 服务的用户（以及 Ceph 与 Rook 在 Kubernetes 中运行的情况）使用此方法。
- 完全跳过监控堆栈。某些 Ceph 仪表板图表将不可用。

监控堆栈由 Prometheus、Prometheus exporters ([Prometheus Module](https://docs.ceph.com/en/quincy/mgr/prometheus/#mgr-prometheus), [Node exporter](https://prometheus.io/docs/guides/node-exporter/))，[Prometheus Alert Manager](https://prometheus.io/docs/alerting/alertmanager/) 和  [Grafana](https://grafana.com/) 组成

> Prometheus 的安全模型假定不受信任的用户可以访问 Prometheus HTTP 端点和日志。不受信任的用户可以访问数据库中包含的 Prometheus 收集的所有（元）数据，以及各种操作和调试信息。
>
> 然而，Prometheus 的 HTTP API 仅限于只读操作。无法使用 API 更改配置*，*并且机密不会暴露。此外，Prometheus 有一些内置措施来减轻拒绝服务攻击的影响。

#### 使用 CEPHADM 部署监控服务

<span id="WATCHING_CEPHADM_LOG_MESSAGES"></span>

cephadm 默认会部署一个基本监控堆栈。

对于没有监控堆栈的Ceph集群，如果想向其中添加监控堆栈（您可能在安装集群期间传递了 `--skip-monitoring stack` ，或者您可能已将现有集群（没有监控堆栈）转换为 cephadm 管理）

1. 在集群的每个节点上部署 node-exporter 服务。node-exporter 提供主机级指标，例如 CPU 和内存利用率：

   ```shell
   ceph orch apply node-exporter
   ```

2. 部署 alertmanager

   ```shell
   ceph orch apply alertmanager
   ```

3. 部署 Prometheus ，单个 Prometheus 实例就足够了，但为了实现高可用性 (HA)，您可能需要部署两个

   ```shell
   ceph orch apply prometheus
   ceph orch apply prometheus --placement 'count:2'
   ```

4. 部署 grafana

   ```shell
   ceph orch apply grafana
   ```

##### Ceph 中的集中日志记录

https://docs.ceph.com/en/quincy/cephadm/services/monitoring/#centralized-logging-in-ceph

集中日志管理 (Centralized Log Management , CLM) 整合所有日志数据并将其推送到中央存储库，并具有可访问且易于使用的界面。

Ceph 中的集中日志记录是使用两个新服务实现的  `loki` 和 `promtail`。Ceph 集群中默认不部署这两个服务。

- Loki：它基本上是一个日志聚合系统，用于查询日志。它可以在 Grafana 中配置为数据源。
- Promtail：它充当代理，从系统收集日志并将其提供给 Loki。

##### 监控服务的网络和端口

所有监控服务都可以使用 yaml 服务规范配置其绑定的网络和端口

```shell
service_type: grafana
service_name: grafana
placement:
  count: 1
networks:
- 192.169.142.0/24
spec:
  port: 4200
```

##### 服务组件的镜像

https://docs.ceph.com/en/quincy/cephadm/services/monitoring/#default-images

默认镜像

自定义镜像

##### 自定义配置文件

https://docs.ceph.com/en/quincy/cephadm/services/monitoring/#using-custom-configuration-files

#### 不适用cephadm部署监控服务

如果您有现有的 prometheus 监控基础设施，或者想要自己管理它，则需要对其进行配置以与您的 Ceph 集群集成。

- 在 ceph-mgr 守护进程中启用 prometheus 模块

  ```shell
  ceph mgr module enable prometheus
  ```

  默认情况下，ceph-mgr 会在运行 ceph-mgr 守护进程的每个主机上的端口 9283 上显示 prometheus 指标。配置 prometheus 以抓取这些指标。

#### 禁用监控服务

```shell
ceph orch rm grafana
ceph orch rm prometheus --force   # this will delete metrics data collected so far
ceph orch rm node-exporter
ceph orch rm alertmanager
ceph mgr module disable prometheus
```

#### 监控服务的一些设置

[设置 PROMETHEUS](https://docs.ceph.com/en/quincy/cephadm/services/monitoring/#setting-up-prometheus)

[设置 GRAFANA](https://docs.ceph.com/en/quincy/cephadm/services/monitoring/#setting-up-grafana)

[设置 ALERTMANAGER](https://docs.ceph.com/en/quincy/cephadm/services/monitoring/#setting-up-alertmanager)

### SNMP服务

https://docs.ceph.com/en/quincy/cephadm/services/snmp-gateway/

## 6.4.7 Cephadm操作

### 查看cephadm日志消息

Cephadm 将日志写入`cephadm`集群日志通道。可以通过读取日志来实时监控 Ceph 的活动

```shell
ceph -W cephadm
```

默认情况下，此命令显示 info 级别以上的事件。要查看调试级别消息以及信息级别事件

```shell
ceph config set mgr mgr/cephadm/log_to_cluster_level debug
ceph -W cephadm --watch-debug
```

> 调试消息非常详细！

您可以通过运行以下命令查看最近事件：

```shell
ceph log last cephadm
```

这些事件也被记录到 monitor 主机上的 *ceph.cephadm.log*  和 stderr 上

### 进程控制

#### 启动和停止守护进程

```shell
ceph orch daemon stop <name>
ceph orch daemon start <name>
ceph orch daemon restart <name>
```

也可以启动或停止服务

```shell
ceph orch stop <name>
ceph orch start <name>
ceph orch restart <name>
```

#### 重新部署或重新配置守护程序

可以使用 redeploy 命令停止、重新创建和重新启动守护程序的容器：

```shell
ceph orch daemon redeploy <name> [--image <image>]
```

可以提供容器镜像名以强制使用特定镜像（而不是由 container_image 配置值指定的镜像）

如果只需要重新生成 ceph 配置，您还可以发出 reconfig 命令，该命令将重写 ceph.conf 文件，但不会触发守护进程的重新启动。

```shell
ceph orch daemon reconfig <name>
```

#### 轮换守护进程的身份验证密钥

集群中的所有 Ceph 和网关守护进程都有一个密钥，用于连接到集群并进行身份验证。在需要更新密钥时，使用以下命令（密钥轮换）：

```shell
ceph orch daemon rotate-key <name>
```

对于 MDS、OSD 和 MGR 守护程序，这不需要重新启动守护程序。然而，对于其他守护进程（例如，RGW），可以重新启动守护进程以切换到新密钥。

### Ceph 守护进程日志

#### 记录到 journald

Ceph日志由容器运行时环境捕获，可以通过 journalctl 访问

Ceph 守护进程在旧版本上将日志写入 /var/log/ceph，新版本默认将日志记录到journald。

- 在 Quincy 之前，ceph 守护进程记录到 stderr。
- 可以通过在引导新集群期间传递 `–log-to-file` 来更改默认值。

#### 记录到JOURNALD的示例

例如，要查看 ID 为 5c5a50ae-272a-455d-99e9-32c6a013e694 的集群的守护进程 mon.foo 的日志，命令将类似于：

```shell
journalctl -u ceph-5c5a50ae-272a-455d-99e9-32c6a013e694@mon.foo
```

当日志记录级别较低时，这对于正常操作非常有效。

#### 记录到文件

如果您希望日志出现在文件中（就像在早期的 Cephadm 之前、Octopus 之前的 Ceph 版本中所做的那样），您还可以将 Ceph 守护进程配置为记录到文件而不是日志中。

当 Ceph 记录到文件时，日志出现在 /var/log/ceph/<cluster-fsid> 中

如果您选择将 Ceph 配置为记录到文件而不是记录到日志，请记住配置 Ceph，以便它不会记录到journald（下面介绍了相关命令）。

```shell
ceph config set global log_to_file true
ceph config set global mon_cluster_log_to_file true

# 禁用journald记录
# 如果您选择记录到文件，我们建议禁用日志记录，否则所有内容都会被记录两次。
ceph config set global log_to_stderr false
ceph config set global mon_cluster_log_to_stderr false
ceph config set global log_to_journald false
ceph config set global mon_cluster_log_to_journald false
```

#### 修改日志保留计划

默认情况下，cephadm 在每个主机上设置日志轮换（ rotation）以轮换这些文件。

您可以通过修改 /etc/logrotate.d/ceph.<cluster-fsid> 来配置日志记录保留计划。

### 数据位置

#### 数据与日志存储位置

Cephadm 将守护程序数据和日志存储在与旧版 ceph 不同的位置，（ceph Octopus版之前的ceph版本）

- /var/log/ceph/<cluster-fsid> 目录，包含集群的所有日志。默认情况下，cephadm 通过 stderr 和容器运行时记录日志。除非您按照 cephadm-logs 中的说明启用了基于文件的日志记录，否则这些日志将不存在。
- /var/lib/ceph/<cluster-fsid> 目录，包含所有集群守护进程数据（日志除外）。
- /var/lib/ceph/<cluster-fsid>/<daemon-name> 包含单个守护进程的所有数据。
- /var/lib/ceph/<cluster-fsid>/crash 包含集群的崩溃报告。
- /var/lib/ceph/<cluster-fsid>/removed 包含已被 cephadm 删除的有状态守护进程（例如监视器、prometheus）的旧守护进程数据目录。

#### 磁盘使用情况

由于一些 Ceph 守护进程（特别是监视器和 prometheus）在 /var/lib/ceph 中存储大量数据，我们建议将此目录移至其自己的磁盘、分区或逻辑卷，以便它不会填满 root 文件系统

### 健康检查

cephadm 模块提供额外的健康检查来补充集群提供的默认健康检查，额外的健康检查分为两类

- cephadm 操作：当cecphadm模块处于 active 状态时，此类别的健康检查始终执行。 
- 集群配置：这些健康检查是可选的，重点关注集群中主机的配置。

#### cephadm的健康状态

##### CEPHADM_PAUSED

这表明 cephadm 后台工作已因 `ceph orch pause` 而暂停。 Cephadm 继续执行被动监控活动（例如检查主机和守护进程状态），但不会进行任何更改（例如部署或删除守护进程）。

通过运行以下命令恢复 cephadm 工作

```shell
ceph orch resume
```

##### CEPHADM_STRAY_HOST

这表明一台或多台主机有正在运行的 Ceph 守护进程，但未注册为 cephadm 管理的主机。

这意味着这些服务当前无法由 cephadm 管理（例如，重新启动、升级、包含在 ceph orch ps 中）。

- 您可以通过运行以下命令来管理主机：

  ```shell
  ceph orch host add *<hostname>*
  ```

- 或者，您可以手动连接到主机并确保该主机上的服务已删除或迁移到由 cephadm 管理的主机。

- 可以通过运行以下命令完全禁用此警告

  ```shell
  ceph config set mgr mgr/cephadm/warn_on_stray_hosts false
  ```

##### CEPHADM_STRAY_DAEMON

一个或多个 Ceph 守护进程正在运行，但不受 cephadm 管理。

这可能是因为它们是使用不同的工具部署的，或者是因为它们是手动启动的，所以这些服务当前无法由 cephadm 管理（例如，重新启动、升级或包含在 ceph orch ps 中）

- 如果守护进程是有状态的（监视器或 OSD），则应由 cephadm 采用；请参阅 [将现有集群转换为 cephadm](#Converting_an_existing_cluster_to_cephadm)。
- 对于无状态守护进程，通常最简单的方法是使用 ceph orch apply 命令配置新守护进程，然后停止非托管守护进程。

如果杂散守护进程在不受 cephadm 管理的主机上运行，您可以通过运行以下命令来管理主机：

```shell
ceph orch host add *<hostname>*
```

可以通过运行以下命令完全禁用此警告：

```shell
ceph config set mgr mgr/cephadm/warn_on_stray_daemons false
```

##### CEPHADM_HOST_CHECK_FAILED

一台或多台主机未通过基本 cephadm 主机检查，

- 主机可访问并且可以在那里执行 cephadm
- 主机满足基本先决条件，例如工作容器运行时（podman 或 docker）和工作时间同步。

如果此测试失败，cephadm 将无法管理该主机上的服务。

您可以通过运行以下命令手动运行此检查：

```shell
ceph cephadm check-host *<hostname>*
```

您可以通过运行以下命令将损坏的主机从管理中删除：

```shell
ceph orch host rm *<hostname>*
```

您可以通过运行以下命令来禁用此健康警告：

```shell
ceph config set mgr mgr/cephadm/warn_on_failed_host_check false
```

#### 集群配置检查

Cephadm 定期扫描集群中的每个主机，以了解操作系统、磁盘、网络接口等的状态。然后可以分析该信息以确保集群中主机之间的一致性，以识别任何配置异常。

##### 启动集群配置检查

集群配置检查是可选功能，可以通过运行以下命令来启用：

```shell
ceph config set mgr mgr/cephadm/config_checks_enabled true
```

##### 集群配置检查返回的状态

每次主机扫描后都会触发配置检查。 cephadm 日志条目将显示配置检查的当前状态和结果，如下所示：

- Disabled state (config_checks_enabled false):

  ```shell
  ALL cephadm checks are disabled, use 'ceph config set mgr mgr/cephadm/config_checks_enabled true' to enable
  ```

- Enabled state (config_checks_enabled true):

  ```shell
  CEPHADM 8/8 checks enabled and executed (0 bypassed, 0 disabled). No issues detected
  ```

##### 管理配置检查（子命令）

配置检查本身是通过多个 cephadm 子命令进行管理的。

**确定是否启用配置检查**

```shell
ceph cephadm config-check status
# 此命令返回配置检查器的状态为“Enabled”或“Disabled”。
```

**列出所有配置检查及其当前状态**

```shell
ceph cephadm config-check ls

  NAME             HEALTHCHECK                      STATUS   DESCRIPTION
kernel_security  CEPHADM_CHECK_KERNEL_LSM         enabled  check that SELINUX/Apparmor profiles are consistent across cluster hosts
os_subscription  CEPHADM_CHECK_SUBSCRIPTION       enabled  check that subscription states are consistent for all cluster hosts
public_network   CEPHADM_CHECK_PUBLIC_MEMBERSHIP  enabled  check that all hosts have a network interface on the Ceph public_network
osd_mtu_size     CEPHADM_CHECK_MTU                enabled  check that OSD hosts share a common MTU setting
osd_linkspeed    CEPHADM_CHECK_LINKSPEED          enabled  check that OSD hosts share a common network link speed
network_missing  CEPHADM_CHECK_NETWORK_MISSING    enabled  check that the cluster/public networks as defined exist on the Ceph hosts
ceph_release     CEPHADM_CHECK_CEPH_RELEASE       enabled  check for Ceph version consistency: all Ceph daemons should be the same release unless upgrade is in progress
kernel_version   CEPHADM_CHECK_KERNEL_VERSION     enabled  checks that the maj.min version of the kernel is consistent across Ceph hosts
```

每个配置检查的名称可用于通过运行以下形式的命令来启用或禁用特定检查：

```shell
ceph cephadm config-check disable <name>
# 
ceph cephadm config-check disable kernel_security
```

各项检查的具体含义，见 

- [CEPHADM_CHECK_KERNEL_LSM](https://docs.ceph.com/en/quincy/cephadm/operations/#cephadm-check-kernel-lsm)
- [CEPHADM_CHECK_SUBSCRIPTION](https://docs.ceph.com/en/quincy/cephadm/operations/#cephadm-check-subscription)
- CEPHADM_CHECK_PUBLIC_MEMBERSHIP[](https://docs.ceph.com/en/quincy/cephadm/operations/#cephadm-check-public-membership)
- CEPHADM_CHECK_MTU[](https://docs.ceph.com/en/quincy/cephadm/operations/#cephadm-check-mtu)
- CEPHADM_CHECK_LINKSPEED[](https://docs.ceph.com/en/quincy/cephadm/operations/#cephadm-check-linkspeed)
- CEPHADM_CHECK_NETWORK_MISSING[](https://docs.ceph.com/en/quincy/cephadm/operations/#cephadm-check-network-missing)
- CEPHADM_CHECK_CEPH_RELEASE[](https://docs.ceph.com/en/quincy/cephadm/operations/#cephadm-check-ceph-release)
- CEPHADM_CHECK_KERNEL_VERSION[](https://docs.ceph.com/en/quincy/cephadm/operations/#cephadm-check-kernel-version)

### 客户端密钥环和配置

<span id="CLIENT_KEYRINGS_AND_CONFIGS"></span>

Cephadm 可以将 ceph.conf 文件和客户端密钥环文件的副本分发到主机。

- 从版本 16.2.10 (Pacific) 和 17.2.1 (Quincy) 开始，除了默认位置 /etc/ceph/ cephadm 还将配置和密钥环文件存储在 /var/lib/ceph/<fsid>/config 目录中。

- 通常最好在用于通过 CLI 管理集群的所有主机上存储 config 和 client.admin 密钥环的副本。

  默认情况下，cephadm 会对任何具有 _admin 标签的节点（通常包括引导主机）执行此操作

> Ceph 守护进程仍将使用 /etc/ceph/ 上的文件。新配置位置 /var/lib/ceph/<fsid>/config 仅由 cephadm 使用。将此配置目录放在 fsid 下有助于 cephadm 加载与集群关联的配置。

当 client.keyring 受到管理时，cephadm

- 根据指定的放置规范构建目标主机列表
- 在指定主机上存储 /etc/ceph/ceph.conf 文件的副本
- 在 /var/lib/ceph/<fsid>/config/ceph.conf 下存储 ceph.conf 副本
- 在 /var/lib/ceph/<fsid>/config/ceph.client.admin.keyring 下存储ceph.client.admin.keyring 副本
- 在指定主机上存储 keyring 文件的副本
- 根据需要更新`ceph.conf`文件（例如，由于集群监视器的变化）
- 如果实体的密钥发生更改（例如通过命令），则更新密钥环文件`ceph auth ...`
- 确保密钥环文件具有指定的所有权和指定的模式
- 当客户端密钥环管理被禁用时删除密钥环文件
- 如果密钥环放置规范已更新，则从旧主机中删除密钥环文件（根据需要）

#### 列出客户端密钥环

```shell
ceph orch client-keyring ls
```

#### 将 KEYRING 置于管理之下

```shell
ceph orch client-keyring set <entity> <placement> [--mode=<mode>] [--owner=<uid>.<gid>] [--path=<path>]
```

- 默认情况下，*路径*为`/etc/ceph/client.{entity}.keyring`，这是 Ceph 默认查找的位置。指定备用位置时要小心，因为现有文件可能会被覆盖。
- （所有主机）的放置`*`很常见。
- 模式默认为`0600`，所有权默认为`0:0`（用户根，组根）

例如，要创建一个`client.rbd`密钥并将其部署到具有 `rbd-client` 标签的主机，并使其可由 uid/gid 107（qemu）读取，请运行以下命令：

```shell
ceph auth get-or-create-key client.rbd mon 'profile rbd' mgr 'profile rbd' osd 'profile rbd pool=my_rbd_pool'

ceph orch client-keyring set client.rbd label:rbd-client --owner 107:107 --mode 640
```

#### 禁用密钥环文件的管理

```shell
ceph orch client-keyring rm <entity>
```

这将删除之前写入集群节点的该实体的所有密钥环文件。

### /ETC/CEPH/CEPH.CONF

#### 将 Ceph.CONF 分发到没有密钥环的主机

<span id="bare_config"></span>>

将 ceph.conf 文件分发到没有关联客户端密钥环文件的主机。默认情况下，cephadm 仅将 ceph.conf 文件部署到有 client-keyring 的主机（参见上文）。

```shell
# 要将配置文件写入没有 client_keyring 的主机，请运行以下命令：
ceph config set mgr mgr/cephadm/manage_etc_ceph_ceph_conf true
```

#### 使用放置规范指定哪些主机获取密钥环

默认情况下，配置会写入所有主机（即 ceph orch host ls 列出的主机）。要指定哪些主机获取 ceph.conf，请运行以下形式的命令：

```shell
ceph config set mgr mgr/cephadm/manage_etc_ceph_ceph_conf_hosts <placement spec>
```

将 Ceph.CONF 分发到标记为 BARE_CONFIG 的主机

```shell
ceph config set mgr mgr/cephadm/manage_etc_ceph_ceph_conf_hosts label:bare_config
```

### 创建集群

```shell
cephadm bootstrap --mon-ip 192.168.192.156  --allow-overwrite

ssh-copy-id -f -i /etc/ceph/ceph.pub node02
cephadm shell ceph orch host add node02 192.168.192.157 --labels=mon,mgr,osd
ceph orch host label add node01 mon,mgr,osd
ceph orch device ls
ceph orch daemon add osd node01:/dev/sdb
ceph orch daemon add osd node02:/dev/sdb
```

### 销毁集群

为了销毁集群并删除该集群中存储的所有数据，请禁用 cephadm 以停止所有编排操作（这样我们就可以避免部署新的守护进程）。

```shell
ceph mgr module disable cephadm
```

然后验证集群的 FSID：

```shell
ceph fsid
```

从集群中的所有主机中清除 ceph 守护进程

**每台主机执行**

```shell
ceph fsid
# For each host:
cephadm rm-cluster --force --zap-osds --fsid <fsid>

lvremove /dev/ceph-ff361b38-a44c-4d83-93ec-3362fbc57f96/osd-block-7819f40f-4157-4165-8f53-4be9de2e231f

vgremove ceph-ff361b38-a44c-4d83-93ec-3362fbc57f96

pvremove /dev/sdb

systemctl status ceph-osd.target

# 发现相关依赖被删除
docker ps -a 

# 清理cephadm日志
rm -rf cephadm.log
```

## 6.4.8 已有集群迁移到Cephadm

<span id="Converting_an_existing_cluster_to_cephadm"></span>

可以转换一些现有集群，以便使用 cephadm 进行管理，适用于使用`ceph-deploy`、`ceph-ansible`、`DeepSea` 部署的一些集群

- Cephadm 仅适用于 BlueStore OSD。集群中的 FileStore OSD 无法使用cephadm 进行管理

### 准备

1. 确保`cephadm`现有集群中的每个主机上都有命令行工具。请参阅[安装 cephadm](https://docs.ceph.com/en/quincy/cephadm/install/#get-cephadm)以了解如何操作。

2. `cephadm`通过在每个主机上运行以下命令来准备使用每个主机：

   ```shell
   cephadm prepare-host
   ```

3. 选择要用于转换的 Ceph 版本。此过程适用于任何 Ceph 版本，即 Octopus（15.2.z）或更高版本。默认为 Ceph 的最新稳定版本。

   使用以下命令将 Ceph 容器映像传递给 cephadm：

   ```shell
   cephadm --image $IMAGE <rest of command goes here>
   ```

   转换开始。

4. 通过运行并确保守护进程的样式已更改来确认转换正在进行：`cephadm ls`

   在开始转换前，`cephadm ls` 报告所有具有 `legacy` 样式的现有守护进程，随着采用过程的进栈，采用的守护进程以 `cephadm:v1` 风格呈现

### 迁移流程

1. 确保 **ceph 配置迁移** 为使用集群的中央配置数据库。

   如果所有主机上的 /etc/ceph/ceph.conf 都相同，则可以在一台主机上运行以下命令，并对所有主机生效：

   ```shell
   ceph config assimilate-conf -i /etc/ceph/ceph.conf
   ```

   如果主机之间存在配置差异，您将需要在每个主机上重复此命令

   - 注意，如果主机之间的选项设置存在冲突，则将使用最后一个主机的值

   在此采用过程中，通过运行以下命令查看集群的中央配置以确认其完整：

   ```shell
   ceph config dump
   ```

2. 监视器的迁移

   ```shell
   cephadm adopt --style legacy --name mon.<hostname>
   ```

   每个旧版 Monitor 将停止，作为 cephadm 容器快速重新启动，然后重新加入仲裁。

3. 管理器的迁移

   ```shell
   cephadm adopt --style legacy --name mgr.<hostname>
   ```

4. ceph服务的迁移

   ```shell
   ceph mgr module enable cephadm
   ceph orch set backend cephadm
   ```

5. 为cephadm生成SSH密钥

   ```shell
   ceph cephadm generate-key
   ceph cephadm get-pub-key > ~/ceph.pub
   ```

   在集群中的每个主机上安装 cephadm SSH 密钥

   ```shell
   ssh-copy-id -f -i ~/ceph.pub root@<host>
   ```

   还可以导入现有的 SSH 密钥。[SSH errors](https://docs.ceph.com/en/quincy/cephadm/troubleshooting/#cephadm-ssh-errors) 

   还可以安排 cephadm 使用非 root 用户通过 SSH 访问集群主机。该用户需要具有无密码 sudo 访问权限。使用 ceph cephadm set-user <user> 并将 SSH 密钥复制到每个主机上该用户的主目录。 [Configuring a different SSH user](https://docs.ceph.com/en/quincy/cephadm/host-management/#cephadm-ssh-user)

6. 告诉 cephadm 要管理哪些主机

   ```shell
   ceph orch host add <hostname> [ip-address]
   ```

   在添加每个主机之前，运行 `cephadm check-host` 。此检查可确保主机正常运行。建议使用 IP 地址参数。如果未提供地址，则将通过 DNS 解析主机名。

7. 验证所采用的监视器和管理器守护进程是否可见：

   ```shell
   ceph orch ps
   ```

8. 迁移集群中所有的OSD

   ```shell
   cephadm adopt --style legacy --name <name>
   
   cephadm adopt --style legacy --name osd.1
   cephadm adopt --style legacy --name osd.2
   ```

9. 通过告诉 cephadm 为每个文件系统运行多少个守护进程来重新部署 CephFS MDS 守护进程（如果已部署）。

   使用命令 ceph fs ls 按名称列出 CephFS 文件系统。在主节点上运行以下命令以重新部署 MDS 守护程序：

   ```shell
   ceph orch apply mds <fs-name> [--placement=<placement>]
   ```

   例如，在具有名为 foo 的单个文件系统的集群中：

   ```shell
   ceph fs ls
   name: foo, metadata pool: foo_metadata, data pools: [foo_data ]
   
   ceph orch apply mds foo 2
   ```

   最后，停止并删除旧的 MDS 守护进程：

   ```shell
   systemctl stop ceph-mds.target
   rm -rf /var/lib/ceph/mds/ceph-*
   ```

10. 重新部署 Ceph 对象网关 RGW 守护进程（如果已部署）。

    Cephadm 按区域管理 RGW 守护进程。对于每个区域，使用 cephadm 部署新的 RGW 守护进程：

    ```shell
    ceph orch apply rgw <svc_id> [--realm=<realm>] [--zone=<zone>] [--port=<port>] [--ssl] [--placement=<placement>]
    ```

    其中 <placement> 可以是简单的守护进程计数，也可以是特定主机的列表（请参阅守护进程放置）。仅多站点设置需要区域和领域参数。

    守护程序启动并且您确认它们正在运行后，停止并删除旧守护程序：

    ```shell
    systemctl stop ceph-rgw.target
    rm -rf /var/lib/ceph/radosgw/ceph-*
    ```

11. 检查命令 ceph health detail 的输出，了解有关杂散集群守护进程或尚未由 cephadm 管理的主机的 cephadm 警告。

## 6.4.9 Ceph升级

https://docs.ceph.com/en/quincy/cephadm/upgrade/

Cephadm 可以安全地将 Ceph 从一个小版本升级到下一个版本。

自动升级过程遵循 Ceph 最佳实践。

- 升级顺序从管理器开始，然后是监视器，最后是其他守护进程。
- 仅当 Ceph 指示集群将保持可用后，才会重新启动每个守护进程。

> `HEALTH_WARNING `Ceph 集群健康状态很可能在升级过程中切换 。
>
> 如果集群中某个主机离线，则升级将暂停。

### 启动升级

在使用 cephadm 升级 Ceph 之前，请通过运行以下命令验证所有主机当前均处于在线状态且集群运行正常：

```shell
ceph -s
```

要升级到特定版本，请运行以下形式的命令：

```shell
ceph orch upgrade start --ceph-version <version>

ceph orch upgrade start --ceph-version 16.2.6

# 从 v16.2.6 版本开始，Docker Hub 注册表不再使用，因此如果您使用 Docker，则必须将其指向 quay.io 注册表中的映像：
ceph orch upgrade start --image quay.io/ceph/ceph:v16.2.6
```

### 升级进度

- 升级是否正在进行中
- 集群要升级到哪个版本：

```shell
ceph orch upgrade status
```

#### 在 CEPH 升级过程中查看进度条

```shell
ceph -s

[...]
  progress:
    Upgrade to docker.io/ceph/ceph:v15.2.1 (00h 20m 12s)
      [=======.....................] (time remaining: 01h 43m 31s)
```

#### 在升级过程中查看 CEPHADM 日志

```shell
ceph -W cephadm
```

#### 取消升级

```shell
ceph orch upgrade stop
```

### 升级cephadm

如果新版本基于`cephadm`，则升级完成后，用户必须将`cephadm`软件包（如果不适用 `cephadm shell` ，则更新 ceph-common 软件包）更新为与新版本兼容的版本。

### 潜在问题

https://docs.ceph.com/en/quincy/cephadm/upgrade/#potential-problems

## 6.4.10 Ceph 客户端的基本设置

**客户端主机需要基本配置才能与 Ceph 集群交互**。

大多数客户端主机只需要安装 `ceph-common` 包及其依赖项：此安装只提供基本的 ceph和rados 指令，也包括 mount.ceph 和 rbd

### 文件设置

客户端主机通常需要比后端集群主机更小的配置文件（configration files ，有时称为“config files”）。为生成最小的配置文件，登录已配置为客户端或正在运行集群守护程序的主机，然后运行以下命令

```shell
ceph config generate-minimal-conf
```

此命令生成一个最小的配置文件，告诉客户端如何访问 Ceph 监视器。通常应将此文件复制到每个客户端主机上的 /etc/ceph/ceph.conf。

### keyring 设置

大多数 Ceph 集群在启用身份验证的情况下运行。这意味着客户端需要密钥才能与 Ceph 守护进程进行通信。

- 集群端密钥生成：要生成带有 client.fs 凭据的密钥环文件，请登录正在运行的集群成员并运行以下命令：

  ```shell
  ceph auth get-or-create client.fs
  ```

  生成的输出被定向到密钥环文件中 /etc/ceph/ceph.keyring

- 密钥的分发

  要更广泛地了解客户端密钥环分发和管理，阅读  [Client keyrings and configs](https://docs.ceph.com/en/quincy/cephadm/operations/#client-keyrings-and-configs) [本文](#CLIENT_KEYRINGS_AND_CONFIGS)

  参照 [如何将ceph.conf配置文件分发到带有bare_config标签的主机的例子](#bare_config)

## 6.4.11 故障排除

Cephadm 在容器内部署守护进程。排除容器化守护进程故障所需的过程与排除通过软件包安装的传统守护进程故障所需的过程不同。

如何调查

- cephadm 命令失败的原因
- 某项服务不再正常运行的原因

这里有一些工具和命令可以帮助您排除 Ceph 环境故障。

### 暂停或禁用 CEPHADM

如果出现问题并且 cephadm 行为异常，请运行以下命令暂停大部分 Ceph 集群的后台活动：

```shell
# 这会停止 Ceph 集群中的所有更改，但 cephadm 仍会定期检查主机以刷新其守护进程和设备清单。
ceph orch pause
```

通过运行以下命令完全禁用 cephadm：

```shell
# 这些命令将禁用所有ceph orch ... 的命令。
# 所有之前部署的守护进程容器将继续运行，并将像运行这些命令之前一样启动
ceph orch set backend ''
ceph mgr module disable cephadm
```

### 每个服务和每个守护进程的事件

cephadm 会按服务和守护进程存储事件。这些事件通常包含与 Ceph 集群故障排除相关的信息。

#### 列出服务事件

查看与特定服务相关的事件

```shell
ceph orch ls --service_name=<service-name> --format yaml
```

返回以下形式的信息：

```yaml
service_type: alertmanager
service_name: alertmanager
placement:
  hosts:
  - unknown_host
status:
  ...
  running: 1
  size: 1
events:
- 2021-02-01T08:58:02.741162 service:alertmanager [INFO] "service was created"
- '2021-02-01T12:09:25.264584 service:alertmanager [ERROR] "Failed to apply: Cannot
  place <AlertManagerSpec for service_name=alertmanager> on unknown_host: Unknown hosts"'
```

#### 列出守护进程事件

查看与某个守护进程相关的事件

```shell
ceph orch ps --service-name <service-name> --daemon-id <daemon-id> --format yaml
```

返回以下形式的内容

```shell
daemon_type: mds
daemon_id: cephfs.hostname.ppdhsz
hostname: hostname
status_desc: running
...
events:
- 2021-02-01T08:59:43.845866 daemon:mds.cephfs.hostname.ppdhsz [INFO] "Reconfigured
  mds.cephfs.hostname.ppdhsz on host 'hostname'"
```

### 检查 CEPHADM 日志

[参阅](#WATCHING_CEPHADM_LOG_MESSAGES) https://docs.ceph.com/en/quincy/cephadm/operations/#watching-cephadm-logs

如果您的 Ceph 集群已配置为将事件记录到文件中，则所有监视器主机上都会有一个ceph.cephadm.log文件

### 获取日志

#### 收集日志文件

使用journalctl收集所有守护进程的日志文件：

- 默认情况下，cephadm 现在将日志存储在journald 中。这意味着您将不再在 /var/log/ceph/ 中找到守护程序日志。

要读取一个特定守护程序的日志文件，请运行以下形式的命令：

```shell
cephadm logs --name <name-of-daemon>
```

**仅在运行守护程序的同一主机上运行时，此功能才有效**。

- 不同主机同种守护进程的日志

  ```shell
  cephadm logs --fsid <fsid> --name <name-of-daemon>
  ```

- 同一主机不同守护进程的日志

  ```shell
  for name in $(cephadm ls | jq -r '.[].name') ; do
    cephadm logs --fsid <fsid> --name "$name" > $name;
  done
  ```

#### 收集系统状态

要打印 systemd 单元的状态，请运行以下形式的命令：

```shell
systemctl status "ceph-$(cephadm shell ceph fsid)@<service name>.service";
```

要获取给定主机的所有守护程序的状态，请运行以下 shell 脚本：

```shell
fsid="$(cephadm shell ceph fsid)"
for name in $(cephadm ls | jq -r '.[].name') ; do
  systemctl status "ceph-$fsid@$name.service" > $name;
done
```

### 列出所有下载的容器镜像

```shell
podman ps -a --format json
```

### 手动运行容器

Cephadm 在运行容器时使用小型包装器。容器执行命令请参考/var/lib/ceph/<cluster-fsid>/<service-name>/unit.run。

### SSH ERRORS

https://docs.ceph.com/en/quincy/cephadm/troubleshooting/#ssh-errors

### FAILED TO INFER CIDR NETWORK ERROR

https://docs.ceph.com/en/quincy/cephadm/troubleshooting/#failed-to-infer-cidr-network-error

### 访问管理套接字

每个 Ceph 守护进程都提供一个管理套接字，允许运行时参数配置项的设置和统计信息读取。请参阅使用管理套接字。

1. 要访问管理套接字，请进入主机上的守护程序容器：

   ```shell
   [root@mon1 ~]# cephadm enter --name <daemon-name>
   ```

2. 运行以下形式的命令来查看管理套接字的配置和其他可用操作：

   ```shell
   [ceph: root@mon1 /]# ceph --admin-daemon /var/run/ceph/ceph-<daemon-name>.asok config show
   [ceph: root@mon1 /]# ceph --admin-daemon /var/run/ceph/ceph-<daemon-name>.asok help
   ```

### 运行各种 CEPH 工具

https://docs.ceph.com/en/quincy/cephadm/troubleshooting/#running-various-ceph-tools

### 恢复监视器仲裁

如果 Ceph Monitor 守护进程（mons）无法形成法定人数，`cephadm`则将无法管理集群，直到法定人数恢复。

为了恢复法定人数，请按照以下步骤从 monmap 中删除不健康的监视器：

1. 停止所有监视器。使用`ssh`连接到每个监视器的主机，然后在连接到监视器的主机时使用`cephadm`停止监视器守护程序：

   ```shell
   ssh {mon-host}
   cephadm unit --name {mon.hostname} stop
   ```

2. 找到一个存活的监控器并登录到其主机：

   ```shell
   ssh {mon-host}
   cephadm enter --name {mon.hostname}
   ```

3. 按照 [从不健康的集群中删除监视器](https://docs.ceph.com/en/quincy/rados/operations/add-or-rm-mons/#removing-monitors-from-an-unhealthy-cluster) 中的步骤进行操作

#### 手动部署 MANAGER 守护进程

cephadm 需要至少一个 Manager ( `mgr`) 守护进程来管理集群。如果最后一个剩余的 Manager 已从 Ceph 集群中删除，请按照以下步骤在集群中的任意主机上部署新的 Manager。

1. 禁用 cephadm 调度程序，以防止`cephadm`删除新的管理器。

   ```shell
   ceph config-key set mgr/cephadm/pause true
   ```

2. 检索或创建新 mgr 的“auth entry”

   ```shell
   ceph auth get-or-create mgr.hostname.smfvfd mon "profile mgr" osd "allow *" mds "allow *"
   ```

3. 检索监视器的配置：

   ```shell
   ceph config generate-minimal-conf
   ```

4. 检索容器镜像

   ```shell
   ceph config get "mgr.hostname.smfvfd" container_image
   ```

5. 创建一个名为 的文件`config-json.json`，其中包含部署守护进程所需的信息

   ```shell
   {
     "config": "# minimal ceph.conf for 8255263a-a97e-4934-822c-00bfe029b28f\n[global]\n\tfsid = 8255263a-a97e-4934-822c-00bfe029b28f\n\tmon_host = [v2:192.168.0.1:40483/0,v1:192.168.0.1:40484/0]\n",
     "keyring": "[mgr.hostname.smfvfd]\n\tkey = V2VyIGRhcyBsaWVzdCBpc3QgZG9vZi4=\n"
   }
   ```

6. 部署 Manager 守护进程：

   ```shell
   cephadm --image <container-image> deploy --fsid <fsid> --name mgr.hostname.smfvfd --config-json config-json.json
   ```

#### CAPTURING CORE DUMPS

https://docs.ceph.com/en/quincy/cephadm/troubleshooting/#capturing-core-dumps

### 使用 CEPHADM 运行调试器

https://docs.ceph.com/en/quincy/cephadm/troubleshooting/#running-the-debugger-with-cephadm







# 6.5 集群升级

只需要安装升级Ceph安装包，依次升级安装

1. monitor
2. MGR
3. OSD
4. MDS
5. RADOS网关

升级完同一类型的守护进程后再升级其他类型，最后重启服务（通常不需要关闭存储服务）

1. 检查Ceph守护进程的当前版本

   `service ceph status `

2. 升级Ceph源至期望的版本（如firefly）

   只需在 /etc/yum.repos.d/ceph.repo 文件中更新Ceph发行版的名称

   ```
   [ceph]
   name=Ceph package for $basearch
   baseurl=http://ceph.com/rpm-firefly/e16/$basearch
   enabled=1
   gpgcheck=1
   type=rpm-md
   gpgkey=https://ceph.com/git/?p=ceph.git;a=blob_plain;f=keys/release.asc
   
   [ceph-noarch]
   name=Ceph noarch $basearch
   baseurl=http://ceph.com/rpm-firefly/e16/noarch
   enabled=1
   gpgcheck=1
   type=rpm-md
   gpgkey=https://ceph.com/git/?p=ceph.git;a=blob_plain;f=keys/release.asc
   
   [ceph-source]
   name=Ceph nosource $basearch
   baseurl=http://ceph.com/rpm-firefly/e16/SRMPS
   enabled=1
   gpgcheck=1
   type=rpm-md
   gpgkey=https://ceph.com/git/?p=ceph.git;a=blob_plain;f=keys/release.asc
   ```

3. 更新ceph软件

   ```shell
   yum update ceph
   ```

4. 重启monitor守护进程

   ```shell
   service ceph restart mon osd
   ```

5. 检查monitor,osd守护进程版本

