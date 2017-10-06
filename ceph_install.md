## ceph 安装

* [ceph 安装(官方-english)](http://ceph.com/install/)
* [ceph 安装(中文)](http://docs.ceph.org.cn/start/)

## 1 预检

### 1.1 ceph-deploy 部署工具的安装
(1)创建 yum 文件【此文件还用于安装ceph安装包时使用】
```
cat >/etc/yum.repos.d/ceph.repo << EOF
[Ceph]
name=Ceph packages for \$basearch
baseurl=http://mirrors.163.com/ceph/rpm-jewel/el7/\$basearch
enabled=1
gpgcheck=0
type=rpm-md
gpgkey=https://mirrors.163.com/ceph/keys/release.asc
priority=1

[Ceph-noarch]
name=Ceph noarch packages
baseurl=http://mirrors.163.com/ceph/rpm-jewel/el7/noarch
enabled=1
gpgcheck=0
type=rpm-md
gpgkey=https://mirrors.163.com/ceph/keys/release.asc
priority=1

[ceph-source]
name=Ceph source packages
baseurl=http://mirrors.163.com/ceph/rpm-jewel/el7/SRPMS
enabled=1
gpgcheck=0
type=rpm-md
gpgkey=https://mirrors.163.com/ceph/keys/release.asc
priority=1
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
### 1.2 CEPH 节点准备(每个节点)
#### 1.2.1 设置主机名
```
hostnamectl set-hostname  node1
```
node2,node3 与上述命令类似
#### 1.2.2 设置 ceph 源

```
cat >/etc/yum.repos.d/ceph.repo << EOF
[Ceph]
name=Ceph packages for \$basearch
baseurl=http://mirrors.163.com/ceph/rpm-jewel/el7/\$basearch
enabled=1
gpgcheck=0
type=rpm-md
gpgkey=https://mirrors.163.com/ceph/keys/release.asc
priority=1

[Ceph-noarch]
name=Ceph noarch packages
baseurl=http://mirrors.163.com/ceph/rpm-jewel/el7/noarch
enabled=1
gpgcheck=0
type=rpm-md
gpgkey=https://mirrors.163.com/ceph/keys/release.asc
priority=1

[ceph-source]
name=Ceph source packages
baseurl=http://mirrors.163.com/ceph/rpm-jewel/el7/SRPMS
enabled=1
gpgcheck=0
type=rpm-md
gpgkey=https://mirrors.163.com/ceph/keys/release.asc
priority=1
EOF
```
#### 1.2.3 安装 NTP
```
#yum install -y ntp ntpdate ntp-doc
```
#### 1.2.4 关掉 selinux
```
#sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config
#setenforce 0
```
#### 1.2.5 创建部署 CEPH 的用户
ceph-deploy 工具必须以普通用户登录 Ceph 节点，且此用户拥有无密码使用 sudo 的权限，因为它需要在安装软件及配置文件的过程中，不必输入密码。

```
#username=meetbill
#useradd -d /home/${username} -m ${username}
#passwd ${username}                          # 设置 ceph 的密码
#echo "${username} ALL = (root) NOPASSWD:ALL" > /etc/sudoers.d/${username}
#chmod 0440 /etc/sudoers.d/${username}
```
### 1.3 管理节点上操作
#### 1.3.1 切换为创建的用户
生成 SSH 密钥对，但不要用 sudo 或 root 用户。口令为空：
```
ssh-keygen
```
#### 1.3.1 把公钥拷贝到各 Ceph 节点。
```
ssh-copy-id {username}@node1
ssh-copy-id {username}@node2
ssh-copy-id {username}@node3
```
（推荐做法）修改 ceph-deploy 管理节点上的 ~/.ssh/config 文件，这样 ceph-deploy 就能用你所建的用户名登录 Ceph 节点了，无需每次执行 ceph-deploy 都指定 --username {username} 。这样做同时也简化了 ssh 和 scp 的用法。
```
    Host node1
       Hostname node1
       User {username}
    Host node2
       Hostname node2
       User {username}
    Host node3
       Hostname node3
       User {username}
```

然后

```
chmod 600 ~/.ssh/config
```
## 2 Ceph 安装
登录管理节点，新建一个工作目录 my-cluster，后面所有操作都在此目录下进行，ceph-deploy 工具会在此目录产生各个配置文件，并对所有节点进行安装配置。

### 2.1 创建集群
```
命令:ceph-deploy new {ceph-node}
实例:ceph-deploy new node1
```
### 2.2 安装 ceph 软件
```
命令:ceph-deploy install {ceph-node} [{ceph-node}]
实例:ceph-deploy install node1 node2 node3
```

### 2.3 配置初始 monitor(s)、并收集所有密钥：
```
ceph-deploy mon create-initial
```
完成上述操作后，当前目录里应该会出现这些密钥环：
```
{cluster-name}.client.admin.keyring
{cluster-name}.bootstrap-osd.keyring
{cluster-name}.bootstrap-mds.keyring
{cluster-name}.bootstrap-rgw.keyring
```

### 2.4 分发 key 到 admin 和 ceph 节点
```
ceph-deploy admin node1 node2 node3
``` 
### 2.5 创建 osd
```
用法:ceph-deploy osd create {ceph-node}:{device}
例子:ceph-deploy osd create node1:vdb node2:vdb node3:vdb
```
虚拟机创建虚拟硬盘时需要创建10G以上的磁盘，因为建立osd 时会划分两个分区，有一个分区占用5G空间

### 2.6 检查 cluster 状态
```
ssh node1 sudo ceph health
```
Your cluster should report HEALTH_OK. You can view a more complete cluster status with:
或者
```
ssh node1 sudo ceph -s
```