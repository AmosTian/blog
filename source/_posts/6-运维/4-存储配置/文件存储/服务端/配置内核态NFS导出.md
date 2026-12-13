---
title: 配置内核态nfs导出
categories:
  - 存储
  - 文件存储
tags:
  - 存储
  - 文件存储
mathjax: true
date: '2026年10月14日09:43:48'
abbrlink: 2069404020
---
[TOC]

<!--more-->

## 系统安装与配置导出

### 网络配置

> 仅用于测试环境，如果需要

临时关闭防火墙

临时关闭SELinux

### 安装所需的服务

```shell
yum install gcc gcc-c++ make autoconf readline readline-devel vim-enhanced openssh-clients

yum install lrzsz net-tools -y
```

### 安装NFS服务器

```shell
yum install -y nfs-utils rpcbind

# 设置共享目录，设置为完全共享目录
[root@node ~]# mkdir /home/nfs
[root@node ~]# chmod -R u=rwx,g=rwx,o=rwx /home/nfs
[root@node home]# chown nfsuser.nfsuser /home/nfs

# 新增共享用户
所有客户机用户如果未指定，在访问NFS服务端时，都会被映射为nobody用户。如果要让客户端的用户在读写的共享目录上有写的权利，必须设置一个用户，将所有客户端用户映射为该用户，以获取对服务端的操作权限
[root@node ~]# useradd -u 1100 -s /sbin/nologin -M nfsuser
[root@node ~]# id nfsuser
[root@node ~]# passwd nfsuser
更改用户 usershare 的密码 。
新的 密码：135qetadg
重新输入新的 密码：135qetadg
[root@node ~]# id nfsuser 
uid=1100(nfsuser) gid=1100(nfsuser) 组=1100(nfsuser)


# 编辑exports文件
[root@node home]# vim /etc/exports
/home/nfs 192.168.100.191/16(rw,sync,no_all_squash,insecure,anonuid=1100,anongid=1100)

# 启动NFS
[root@node ~]# systemctl start rpcbind
[root@node ~]# systemctl status rpcbind
● rpcbind.service - RPC Bind
   Loaded: loaded (/usr/lib/systemd/system/rpcbind.service; enabled; >
   Active: active (running) since Tue 2025-09-30 22:51:51 CST; 6min a>
     Docs: man:rpcbind(8)
 Main PID: 1088 (rpcbind)
    Tasks: 1 (limit: 98884)
   Memory: 1.9M
   CGroup: /system.slice/rpcbind.service
           └─1088 /usr/bin/rpcbind -w -f

9月 30 22:51:51 node systemd[1]: Starting RPC Bind...
9月 30 22:51:51 node systemd[1]: Started RPC Bind.
[root@node ~]# systemctl enable rpcbind
[root@node ~]# systemctl start nfs-server.service
[root@node ~]# systemctl enable nfs-server.service 
Created symlink /etc/systemd/system/multi-user.target.wants/nfs-server.service → /usr/lib/systemd/system/nfs-server.service.

# 配置校验
root@node home]# showmount -e
Export list for node:
/home/nfs 192.168.100.191/16
```

### 客户端挂载

```shell
mount -t nfs 192.168.100.191:/home/nfs /mnt -o proto=tcp -o nolock
```

## 配置文件

### etc/nfs.conf

#### 关闭某个协议

```shell
[nfsd]
vers2=n	# 禁用v2
vers3=y	# 启用v3

# 修改配置文件后重启nfs-server

# 验证协议状态

cat /proc/fs/nfsd/versions

-2 表示禁用v2，+3 表示启用v3
```

仅启用v4协议，还需要禁用rpcbind，防止showmount -e

```shell
# 禁用rpcbind
systemctl mask --now rpcbind.service rpcbind.socket

# 重启nfs-server
```

在客户端测试

```shell
[root@repos ~]# showmount -e 10.152.1.208
clnt_create: RPC: Unable to receive
[root@repos ~]# mount  -o vers=3 10.152.1.208:/ramdisk2 /mnt/
mount.nfs: requested NFS version or transport protocol is not supported
# 或者如下报错
[root@repos ~]# mount -o vers=3 10.152.1.208:/ramdisk2 /mnt/
mount.nfs: Connection refused
```

打开nfsv3

```shell
# 打开rpcbind
systemctl mask --now rpcbind.service rpcbind.socket
```

## 问题

### showmount -e 192.168.0.202报错

rpc mount export: RPC: Unable to send; errno = Network is unreachable

首先确认服务是否正常

```shell
# 服务端（192.168.0.202）检查：
## 服务是否在跑
systemctl status nfs-server

## 查看实际导出的目录和权限
exportfs -v

## 检查端口开放状态 rpcbind(111) 和 nfs(2049) 端口
ss -ltnp | grep -E '111|2049'
LISTEN    0         64                 0.0.0.0:2049             0.0.0.0:*                                                                                       
LISTEN    0         128                0.0.0.0:111              0.0.0.0:*        users:(("rpcbind",pid=1105,fd=4),("systemd",pid=1,fd=27))                      
LISTEN    0         64                    [::]:2049                [::]:*                                                                                       
LISTEN    0         128                   [::]:111                 [::]:*        users:(("rpcbind",pid=1105,fd=6),("systemd",pid=1,fd=31)) 

# 查看服务是否拦截111与2049端口
## 如果看到类似 REJECT tcp -- * * 0.0.0.0/0 0.0.0.0/0 tcp dpt:111 之类的规则，就是它拦的
[root@cli202 ~]# iptables -L -n --line-numbers | grep -E '111|2049|REJECT|DROP'

## 确认iptables INPUT链是否拦截 111/2049
### DROP    tcp  --  0.0.0.0/0  0.0.0.0/0  tcp dpt:2049
### DROP    tcp  --  0.0.0.0/0  0.0.0.0/0  tcp dpt:111
[root@cli202 ~]# iptables -L INPUT -n | grep -E '111|2049|20048'

## 本机能查通，说明 mountd/rpcbind 正常
showmount -e localhost
```

- 服务端（cli202）这边一切正常：
  - 2049 在监听（无进程名是正常的，nfsd 是内核线程，ss 显示不出来）
  - 111 rpcbind 在运行
  - iptables 没有任何 REJECT/DROP 规则

内核 NFS 走的是标准 RPC，不需要启动用户态 rpcbind 服务，所以 `showmount`/`rpcinfo` 都能用

**所以`showmount -e` 报 Network is unreachable，说明真的是网络出问题了**

```shell
# 确定连通性
ping 192.168.0.202

# 检查本机是否有到 192.168.0.0/24 的路由
ip route
```

网络通的情况下，确认端口是否被拦截

```shell
# 检查服务端防火墙状态（内核 NFS 要放通 111 + 2049，NFSv3 还有 mountd 随机端口）
[root@cli202 ~]# firewall-cmd --list-all
FirewallD is not running
```

- **NFSv3 的 mountd 监听随机端口**，如果客户端走 v3 且防火墙只放通了 111/2049，会出现 showmount 通但挂载卡住的情况

在一切正常的情况下，只能抓包定位

> `showmount`/`rpcinfo` 默认走 **UDP**（111/20048），`ssh`/`mount nfs4` 走 TCP，所以怀疑客户端是 **UDP 出站被拦** ，可能是 **网络中间层（交换机/安全策略）过滤了 UDP**

```shell
# 服务端监听111与2049端口
tcpdump -i any -nn 'host 192.168.0.98' -c 40

# 客户端抓包确认
tcpdump -i bond0 -nn 'host 192.168.0.202' -c 40

# 对比 UDP 和 TCP 访问同一服务
## 另开终端执行: 
rpcinfo -t 192.168.0.202 portmapper

rpcinfo -u 192.168.0.202 portmapper
```

- 抓不到包		→ 客户端出方向被拦（查客户端 iptables OUTPUT/POSTROUTING）
- 有包但没回包 → 服务端内核 NFS 模块问题（`lsmod | grep nfs`，确认 `nfsd` 模块已加载）
- 有来回包但客户端仍报错 → 协议版本/参数问题

执行 rpcinfo -t 192.168.0.202 portmapper 的结果

```shell
# 客户端输出
12:48:27.657669 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [S], seq 387921601, win 64240, options [mss 1460,sackOK,TS val 3659493393 ecr 0,nop,wscale 7], length 0
12:48:27.657839 ARP, Request who-has 192.168.0.98 tell 192.168.0.202, length 46
12:48:27.657855 ARP, Reply 192.168.0.98 is-at 00:11:22:33:44:55, length 28
12:48:27.658035 IP 192.168.0.202.111 > 192.168.0.98.984: Flags [S.], seq 2029571472, ack 387921602, win 28960, options [mss 1460,sackOK,TS val 169450980 ecr 3659493393,nop,wscale 7], length 0
12:48:27.658079 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [.], ack 1, win 502, options [nop,nop,TS val 3659493394 ecr 169450980], length 0
12:48:27.658174 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [P.], seq 1:97, ack 1, win 502, options [nop,nop,TS val 3659493394 ecr 169450980], length 96
12:48:27.658325 IP 192.168.0.202.111 > 192.168.0.98.984: Flags [.], ack 97, win 227, options [nop,nop,TS val 169450981 ecr 3659493394], length 0
12:48:27.658619 IP 192.168.0.202.111 > 192.168.0.98.984: Flags [P.], seq 1:53, ack 97, win 227, options [nop,nop,TS val 169450981 ecr 3659493394], length 52
12:48:27.658629 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [.], ack 53, win 502, options [nop,nop,TS val 3659493394 ecr 169450981], length 0
12:48:27.658660 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [F.], seq 97, ack 53, win 502, options [nop,nop,TS val 3659493394 ecr 169450981], length 0
12:48:27.658770 IP 192.168.0.202.111 > 192.168.0.98.984: Flags [F.], seq 53, ack 98, win 227, options [nop,nop,TS val 169450981 ecr 3659493394], length 0
12:48:27.658784 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [.], ack 54, win 502, options [nop,nop,TS val 3659493394 ecr 169450981], length 0
12:48:32.734979 ARP, Request who-has 192.168.0.202 tell 192.168.0.98, length 28
12:48:32.735096 ARP, Reply 192.168.0.202 is-at 00:24:ec:f2:41:38, length 46

# 服务端输出
20:02:45.227467 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [S], seq 387921601, win 64240, options [mss 1460,sackOK,TS val 3659493393 ecr 0,nop,wscale 7], length 0
20:02:45.227504 ARP, Request who-has 192.168.0.98 tell 192.168.0.202, length 28
20:02:45.227564 ARP, Request who-has 192.168.0.98 tell 192.168.0.202, length 46
20:02:45.227566 ARP, Request who-has 192.168.0.98 tell 192.168.0.202, length 46
20:02:45.227570 ARP, Request who-has 192.168.0.98 tell 192.168.0.202, length 46
20:02:45.227572 ARP, Request who-has 192.168.0.98 tell 192.168.0.202, length 46
20:02:45.227575 ARP, Reply 192.168.0.98 is-at 00:11:22:33:44:55, length 46
20:02:45.227584 IP 192.168.0.202.111 > 192.168.0.98.984: Flags [S.], seq 2029571472, ack 387921602, win 28960, options [mss 1460,sackOK,TS val 169450980 ecr 3659493393,nop,wscale 7], length 0
20:02:45.227801 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [.], ack 1, win 502, options [nop,nop,TS val 3659493394 ecr 169450980], length 0
20:02:45.227892 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [P.], seq 1:97, ack 1, win 502, options [nop,nop,TS val 3659493394 ecr 169450980], length 96
20:02:45.227900 IP 192.168.0.202.111 > 192.168.0.98.984: Flags [.], ack 97, win 227, options [nop,nop,TS val 169450981 ecr 3659493394], length 0
20:02:45.228233 IP 192.168.0.202.111 > 192.168.0.98.984: Flags [P.], seq 1:53, ack 97, win 227, options [nop,nop,TS val 169450981 ecr 3659493394], length 52
20:02:45.228339 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [.], ack 53, win 502, options [nop,nop,TS val 3659493394 ecr 169450981], length 0
20:02:45.228387 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [F.], seq 97, ack 53, win 502, options [nop,nop,TS val 3659493394 ecr 169450981], length 0
20:02:45.228403 IP 192.168.0.202.111 > 192.168.0.98.984: Flags [F.], seq 53, ack 98, win 227, options [nop,nop,TS val 169450981 ecr 3659493394], length 0
20:02:45.228494 IP 192.168.0.98.984 > 192.168.0.202.111: Flags [.], ack 54, win 502, options [nop,nop,TS val 3659493394 ecr 169450981], length 0
20:02:50.304796 ARP, Request who-has 192.168.0.202 tell 192.168.0.98, length 46
20:02:50.304805 ARP, Reply 192.168.0.202 is-at 00:24:ec:f2:41:38, length 28
```

- TCP 到 111 端口的这次 RPC 在链路上完全成功了：SYN → SYN-ACK → ACK → 数据(96B请求/52B应答) → 干净FIN

- 三次握手、数据传输、正常断开，全程毫秒级。也就是说这次 `rpcinfo -t` 的 RPC 调用**在网络层是成功完成的**。

执行 rpcinfo -u 192.168.0.202 portmapper 的结果

```shell
# 客户端网卡bond0监听服务端报文
[root@client ~]# tcpdump -i bond0 -nn 'host 192.168.0.202' -c 40
dropped privs to tcpdump
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on bond0, link-type EN10MB (Ethernet), capture size 262144 bytes


12:45:09.073128 IP 192.168.0.98.767 > 192.168.0.202.111: UDP, length 92
12:45:09.073747 IP 192.168.0.202.111 > 192.168.0.98.767: UDP, length 48
12:45:14.094978 ARP, Request who-has 192.168.0.202 tell 192.168.0.98, length 28
12:45:14.095090 ARP, Reply 192.168.0.202 is-at 00:24:ec:f2:41:38, length 46


# 服务端监听客户端所有流量
[root@server ~]# tcpdump -i any -nn 'host 192.168.0.98' -c 40
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on any, link-type LINUX_SLL (Linux cooked), capture size 262144 bytes


19:59:26.641605 IP 192.168.0.98.767 > 192.168.0.202.111: UDP, length 92
19:59:26.642093 IP 192.168.0.202.111 > 192.168.0.98.767: UDP, length 48
19:59:31.663460 ARP, Request who-has 192.168.0.202 tell 192.168.0.98, length 46
19:59:31.663475 ARP, Reply 192.168.0.202 is-at 00:24:ec:f2:41:38, length 28

19:59:31.875879 ARP, Request who-has 192.168.0.98 tell 192.168.12.202, length 28
19:59:32.899890 ARP, Request who-has 192.168.0.98 tell 192.168.12.202, length 28
19:59:33.923862 ARP, Request who-has 192.168.0.98 tell 192.168.12.202, length 28
```

- 发现 1：UDP 111 的请求和应答其实在链路上是成功的

  ```shell
  192.168.0.98.767 > 192.168.0.202.111: UDP, length 92   ← client 发出
  192.168.0.202.111 > 192.168.0.98.767: UDP, length 48   ← server 应答，client 也收到了
  ```

  ```shell
  12:45:14.094978 ARP, Request who-has 192.168.0.202 tell 192.168.0.98, length 28
  12:45:14.095090 ARP, Reply 192.168.0.202 is-at 00:24:ec:f2:41:38, length 46
  
  说明 192.168.0.98（客户端） 发的ARP请求可以被202（服务器）接收到
  ```

- 服务端有第二个网卡 192.168.12.202，它在反复从 12.x 网段 ARP 解析 192.168.0.98，且没有回应

  ```shell
  19:59:31.875879 ARP, Request who-has 192.168.0.98 tell 192.168.12.202, length 28
  19:59:32.899890 ARP, Request who-has 192.168.0.98 tell 192.168.12.202, length 28
  19:59:33.923862 ARP, Request who-has 192.168.0.98 tell 192.168.12.202, length 28
  ```

  服务端同时有 0.x 和 12.x 两个网段，某些去 98客户端 的流量被路由到了 12.x 那个接口，而那个 VLAN 里 .98 根本不存在，ARP 解析失败，包就丢了

最终查明原因是 **VLAN 隔离导致的服务端回包路径不对称（跨 VLAN 无三层路由）**

1. **两端不在同一 VLAN**：

   - 客户端（192.168.0.98）在 0.x VLAN；
   - 服务端 cli202 的 bond0 一侧落在 192.168.12.x VLAN

   两个 VLAN 之间没有配置三层路由（交换机只做二层隔离）

2. **去程能到、回程丢失**：

   客户端发出的请求包能被服务端收到（同网段二层可达的部分流量），但服务端的**回包**按路由表选择出口时，走了 12.x 那个口 → 12.x VLAN 里根本没有 .98 这台机器 → 包丢在 VLAN 里

3. 为什么 TCP 通、UDP 不通（最迷惑的现象）：

   - TCP（ssh、mount nfs4）：内核 **conntrack 连接跟踪**强制回包走请求进来的接口，路径对称，侥幸能通
   - UDP（rpcinfo/showmount）：无连接状态，回包纯按路由表选口，部分流被送进 12.x VLAN 丢弃 → 客户端报 `Network is unreachable` / `No route to host`

