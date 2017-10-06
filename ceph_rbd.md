## ceph 块存储

### 1 创建 client 用户

```
#sudo ceph auth get-or-create client.rbd mon 'allow r' osd 'allow class-readobject_prefix rbd_children,allow rwx pool-rbd'
```
将输出项添加到`/etc/ceph/keyring`文件中,并测试密钥是否可用
```
ceph -s --name client.rbd
```

### 2 创建 rbd

```
rbd create rbd1 --size 10240
rbd ls
rbd info rbd1
```