## ceph 运维
### 重启服务
#### mon
```
systemctl restart ceph-mon@node1.service
```
#### osd
```
systemctl restart ceph-osd@0
systemctl restart ceph-osd@1
```

