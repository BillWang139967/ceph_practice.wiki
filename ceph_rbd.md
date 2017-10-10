## ceph 块存储

从 Ceph Hammer 版本开始，Ceph 只会默认地创建 rbd 存储池，下面的操作就是在 rbd 存储池中操作
<!-- vim-markdown-toc GFM -->
* [1 客户端机器上安装 ceph 环境](#1-客户端机器上安装-ceph-环境)
* [2 创建 client 用户](#2-创建-client-用户)
* [3 创建 rbd](#3-创建-rbd)
* [4 映射块设备](#4-映射块设备)
* [5 检查被映射的设备](#5-检查被映射的设备)
* [6 格式化及挂载](#6-格式化及挂载)

<!-- vim-markdown-toc -->

### 1 客户端机器上安装 ceph 环境
在 mon 节点上进行操作
```
username=meetbill
ssh-copy-id ${username}@client-node1
ceph-deploy install client-node1

# 推送 ceph 配置到 client-node1
ceph-deploy config push client-node1
```

### 2 创建 client 用户
客户机需要 Ceph 密钥去访问 Ceph 集群，Ceph 集群创建了一个默认用户 `client.admin` , 但不建议将 `client.admin` 共享到所有其他客户都按节点。所以创建一个新的 Ceph 用户去访问特定的存储池
```
#sudo ceph auth get-or-create client.rbd mon 'allow r' osd 'allow class-read object_prefix rbd_children,allow rwx pool=rbd'
```
将输出项添加到`/etc/ceph/keyring`文件中，并测试密钥是否可用，此文件不存在则创建后添加到此文件中
```
ceph -s --name client.rbd
```
### 3 创建 rbd
```
rbd create rbd1 --size 10240 --image-feature layering --name client.rbd
rbd ls --name client.rbd
rbd info rbd1 --name client.rbd
```
注：创建 rbd 的时候，需要设置镜像特性为 layering (Linux kernel 3.10 只支持 layering)，否则映射块设备的时候会报错 (rbd sysfs write failed)

镜像特性如下
> * layering: 支持分层
> * exclusive-lock: 支持独占锁
> * object-map: 支持对象映射（依赖 exclusive-lock ）
> * fast-diff: 快速计算差异（依赖 object-map ）
> * deep-flatten: 支持快照扁平化操作
> * journaling: 支持记录 IO 操作（依赖独占锁）
> * striping: 支持条带化 v2

### 4 映射块设备

```
rbd map rbd1 --name client.rbd
```

### 5 检查被映射的设备
```
rbd showmapped --name client.rbd
```
### 6 格式化及挂载
