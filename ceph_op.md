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

