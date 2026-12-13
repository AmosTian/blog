---
title: fio
categories:
  - 存储
  - 测试工具
tags:
  - 存储
  - 测试工具
mathjax: true
date: '2026年11月11日20:27:51'
abbrlink: 3660169895
---

<!--more-->

## fio编译安装

```shell
tar -xzvf fio-fio-3.41.tar.gz

cd fio-fio-3.41

./configure

make && make install
```



### 启用libaio引擎

libaio 必须同时具有运行依赖与编译依赖

- libaio-0.3.112-1.p01.ky10.aarch64.rpm
- libaio-devel-0.3.112-1.p01.ky10.aarch64.rpm

#### 重新编译

```shell
cd fio-fio-3.42
make clean
./configure 2>&1 | tee /tmp/configure.log

# 确认这次检到 libaio（能看到相关行）
[root@localhost fio-fio-3.42]# grep -i libaio /tmp/configure.log config-host.mak
config-host.mak:CONFIG_LIBAIO=y
config-host.mak:CONFIG_LIBAIO_RW_FLAGS=y

make -j$(nproc)
```







## 测试规律

在一个fio对n个路径测试场景下，若一个每个路径的写入性能差，一开始会出现负载不均衡的情况，会在一个路径上写入大量压力，其他路径压力较小，此时总带宽与单路径性能接近；一段时间均衡后，每条路径压力接近，此时，总带宽会大于单路径带宽，但性能扩展比小于n。

另外，在每条路径写入性能差的场景下，比如2个fio分别配置16线程+32队列深度，与单个fio配置32线程(numjobs)+32队列深度(iodepth)的性能接近

2个fio分别运行在2台客户端上，也配置16线程+32队列深度，此时性能也与单fio配置32线程+32队列深度性能接近

