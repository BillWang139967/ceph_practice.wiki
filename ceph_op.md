## ceph 运维
### 重启服务
#### mon
```
systemctl restart ceph-mon@node1.service
```
#### osd
查看 osd 列表
```
sudo ceph osd tree
```
重启 osd 服务
```
systemctl restart ceph-osd@0
systemctl restart ceph-osd@1
```
## 设置副本数

ceph 设置副本数是对 pool 池进行设置，ceph 安装后默认创建了 rbd 池

### 查看存储池信息
```
ceph osd dump |grep pool
```
### 调整POOL副本
```
ceph osd pool set rbd size 2
```

