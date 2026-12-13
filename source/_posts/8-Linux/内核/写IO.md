---
title: 写入
categories:
  - Linux
  - 内核
tags:
  - Linux
  - 内核
abbrlink: 1187309996
date: 2026-12-13 16:54:35
---
[TOC]

<!--more-->

## buffer I/O

### write系统调用

`write(fd, buf, count)` 

#### 整体调用栈

![write系统调用.drawio](写IO/write系统调用.drawio.png)

#### 系统调用入口

> 翻译与检查：用户态传入三个参数：fd（索引在进程 file_struct 的文件描述符表中）、

