## osd 显示为down，激活 osd 后变为 down 状态

## 环境及现象

环境:centos 7.3

三台服务器上总共有8个OSD节点在 crush 里面显示down状态，重启 OSD 节点后恢复正常，但是之后会继续显示 down 状态，实际上 osd 进程已经在运行中了。osd 变为 down 时，对应的 osd 进程也没有了

## 查看日志

### 其他节点接收不到此台 node 上的所有OSD心跳信息
在其他节点执行下面命令
```
#grep "heartbeat" /var/log/ceph/ceph-osd.*
/var/log/ceph/ceph-osd.6.log:2017-10-18 11:12:25.187853 7feda4bf0700 -1 osd.6 1659 heartbeat_check: no reply from 10.20.111.5:6818 osd.9 ever on either front or back, first ping sent 2017-10-18 11:11:43.733146 (cutoff 2017-10-18 11:12:05.187814)
/var/log/ceph/ceph-osd.6.log:2017-10-18 11:12:26.187954 7feda4bf0700 -1 osd.6 1659 heartbeat_check: no reply from 10.20.111.5:6817 osd.8 ever on either front or back, first ping sent 2017-10-18 11:11:35.631782 (cutoff 2017-10-18 11:12:06.187953)
/var/log/ceph/ceph-osd.6.log:2017-10-18 11:12:26.187984 7feda4bf0700 -1 osd.6 1659 heartbeat_check: no reply from 10.20.111.5:6818 osd.9 ever on either front or back, first ping sent 2017-10-18 11:11:43.733146 (cutoff 2017-10-18 11:12:06.187953)
```

###  该OSD节点被 map 标记为down状态
在有问题的节点上执行

```
#grep marked  /var/log/ceph/*
/var/log/ceph/ceph-osd.9.log:2017-10-18 11:12:30.354080 7f2f88466700  0 log_channel(cluster) log [WRN] : map e1661 wrongly marked me down
/var/log/ceph/ceph-osd.9.log:2017-10-18 15:02:11.651416 7f1c503b3700  0 log_channel(cluster) log [WRN] : map e1678 wrongly marked me down
```
该OSD节点被 map 标记为down状态，日志提示是：map wrongly mark me down；

## 排错过程

* (1)时钟问题(排除)
* (2)网络问题

网络问题主要是防火墙，selinux

此次问题是防火墙

## 解决方法
```
systemctl stop firewalld
systemctl disable firewalld
```

