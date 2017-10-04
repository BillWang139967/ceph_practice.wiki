## ceph 安装

* [ceph 安装(官方-english)](http://ceph.com/install/)
* [ceph 安装(中文)](http://docs.ceph.org.cn/start/)

## 预检

### ceph-deploy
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
### CEPH 节点安装
#### 安装 NTP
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
