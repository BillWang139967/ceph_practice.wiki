## ceph 安装

* [ceph 安装(官方-english)](http://ceph.com/install/)
* [ceph 安装(中文)](http://docs.ceph.org.cn/start/)

## 预检

### repo 源
#### ceph-deploy
(1)创建 yum 文件
```
cat >/etc/yum.repos.d/ceph.repo << EOF
[ceph-noarch]
name=Ceph noarch packages
baseurl=https://download.ceph.com/rpm/el7/noarch
enabled=1
gpgcheck=1
type=rpm-md
gpgkey=https://download.ceph.com/keys/release.asc
EOF
```
(2) 安装 ceph-deploy
```
yum install -y ceph-deploy
```
