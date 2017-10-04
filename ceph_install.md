## ceph 安装

* [ceph 安装(官方-english)](http://ceph.com/install/)
* [ceph 安装(中文)](http://docs.ceph.org.cn/start/)

## 1 预检

### 1.1 ceph-deploy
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
#yum install -y ceph-deploy
```
(3) 配置各个 hosts 文件
```
#cat /etc/hosts
192.168.1.2 node1
192.168.1.2 node2
192.168.1.3 node3 
```
(4) 关掉 selinux
```
#sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config
#setenforce 0
```
### 1.2 CEPH 节点安装
#### 1.2.1 安装 NTP
```
#yum install -y ntp ntpdate ntp-doc
```
#### 创建部署 CEPH 的用户
ceph-deploy 工具必须以普通用户登录 Ceph 节点，且此用户拥有无密码使用 sudo 的权限，因为它需要在安装软件及配置文件的过程中，不必输入密码。

```
#username=meetbill
#useradd -d /home/${username} -m ${username}
#passwd ${username}                          # 设置 ceph 的密码
#echo "${username} ALL = (root) NOPASSWD:ALL" > /etc/sudoers.d/${username}
#chmod 0440 /etc/sudoers.d/${username}
```
## 2 存储集群快速入门
### 2.1 创建集群