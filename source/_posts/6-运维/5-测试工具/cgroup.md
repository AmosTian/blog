---
title: cgroup
categories:
  - 运维
  - 测试工具
tags:
  - 运维
  - 测试工具
mathjax: true
abbrlink: 2487250831
date: 2026-12-13 17:06:44
---

> 使用cgroup限制带宽

<!--more-->

通过cgroup限制指定块设备的IOPS，使用blkio子系统中的throttle相关参数

> - 仅对Direct I/O有效，Buffered I/O需通过其他方式限制
> - 权重分配(blkio.weight)和带宽限制(blkio.throttle.bps_device)也可结合使用

1. 创建cgroup：

   ```shell
   mkdir /sys/fs/cgroup/blkio/my_iops_limit
   ```

2. 设置IOPS限制

   格式为 `<主设备号>:<次设备号> <iops值>`

   ```shell
   # 读IOPS限制
   blkio.throttle.read_iops_device
   
   # 写IOPS
   blkio.throttle.write_iops_device
   ```

   限制设备8:0的读取IOPS为1000，写入IOPS为500

   ```shell
   echo "8:0 1000" > /sys/fs/cgroup/blkio/my_iops_limit/blkio.throttle.read_iops_device
   
   echo "8:0 500" > /sys/fs/cgroup/blkio/my_iops_limit/blkio.throttle.write_iops_device
   ```

   - 查看设备号：`ls -l /dev/sd*` 可查看设备号

3. 添加进程到cgroup

   ```shell
   echo <PID> > /sys/fs/cgroup/blkio/my_iops_limit/tasks
   
   echo <pid> > cgroup.procs
   ```

> blkio子系统
>
> 如果在/sys/fs/cgroup目录下没有blkio子系统目录，可能是由于内核未启用相关配置或未正确挂载，解决方案：
>
> 1. 检查内核配置：需确认内核编译时启用了以下选项：
>
>    ```shell
>    grep CONFIG_BLK_CGROUP /boot/config-$(uname -r)
>    
>    grep CONFIG_BLK_DEV_THROTTLING /boot/config-$(uname -r)
>    ```
>
>    若输出为y或m表示已启用，否则需重新编译内核。
>
> 2. 手动挂载blkio子系统‌
>
>    若内核支持但未自动挂载，可手动挂载：
>
>    ```shell
>    mkdir -p /sys/fs/cgroup/blkio
>    mount -t cgroup -o blkio none /sys/fs/cgroup/blkio
>    ```
>
>    挂载后即可看到blkio目录及相关控制文件。
>
> 3. 检查cgroup文件系统挂载‌
>
>    确认cgroup文件系统是否已挂载：
>
>    ```shell
>    mount | grep cgroup
>    ```
>
>    若无输出或缺少blkio，需通过以下命令挂载所有子系统：
>
>    ```shell
>    mount -t cgroup2 none /sys/fs/cgroup
>    ```
>
>    若系统使用cgroup v2（默认较新内核），需通过rdtgroup或io控制器实现类似功能。
>
> 4. 验证子系统可用性‌
>
>    挂载后检查是否生效：
>
>    ```shell
>    ls /sys/fs/cgroup/blkio
>    ```
>
>    应显示blkio.throttle.read_iops_device等文件。
>
> cgroup版本差异‌：cgroup v2中IO限制通过io控制器实现，路径可能为 /sys/fs/cgroup/system.slice/io.max。
>
> 模块加载‌：若内核选项为m（模块），需加载模块 `modprobe blk-cgroup`