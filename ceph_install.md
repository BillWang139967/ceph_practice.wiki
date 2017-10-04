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
#### 1.2.1 设置 ceph 源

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
#### 1.2.2 安装 NTP
```
#yum install -y ntp ntpdate ntp-doc
```
#### 1.2.3 关掉 selinux
```
#sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config
#setenforce 0
```
#### 1.2.4 创建部署 CEPH 的用户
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
登录管理节点，新建一个工作目录 ceph，后面所有操作都在此目录下进行，ceph-deploy 工具会在此目录产生各个配置文件，并对所有节点进行安装配置。

### 生成监视器啊密钥
生成一个文件系统 ID (FSID)

    ceph-deploy purgedata {ceph-node} [{ceph-node}]
    ceph-deploy forgetkeys

### 创建集群

    ceph-deploy new {ceph-node}

### 安装 ceph 软件

    ceph-deploy install {ceph-node} [{ceph-node}]

### 组建 mon 集群

    ceph-deploy mon create {ceph-node}

启动 mon 进程：

    ceph-deploy mon create-initial

### 收集密钥

    ceph-deploy gatherkeys {ceph-node}

### 安装 OSD
准备 OSD

    ceph-deploy osd prepare {ceph-node}:/path/to/directory

激活 OSD

    ceph-deploy osd activate {ceph-node}:/path/to/directory

### 复制 ceph 配置文件和 key 文件到各个节点

    ceph-deploy admin {ceph-node}

### 检查健康情况

    ceph health

返回 active + clean 状态。

### 安装 MDS

    ceph-deploy mds create {ceph-node}