## 1. 拉取镜像

tensorflow2.4.1建议使用cuda11.0版本。

<pre>
docker pull nvidia/cuda:11.0.3-cudnn8-devel-ubuntu20.04
</pre>

## 2. 安装python3环境

此处安装的是python3.7.9

<pre>
nvidia-docker run  --user root -e GRANT_SUDO=yes -v /xxxx/xxxx/xxxx:/home/jovyan/work \ 
  --name xxxx -it nvidia/cuda:11.0.3-cudnn8-devel-ubuntu20.04 /bin/bash
</pre>

设置apt-get镜像源，文件路径 `/etc/apt/sources.list`，建议备份一下

<pre>
# 默认注释了源码镜像以提高 apt update 速度，如有需要可自行取消注释
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security main restricted universe multiverse
</pre>

安装Python的先决条件

<pre>
apt-get update
apt-get install build-essential checkinstall
apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev \
    libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev
apt-get install liblzma-dev #解决lzma没有的问题
</pre>

下载python离线包

<pre>
cd /usr/src
wget https://www.python.org/ftp/python/3.7.9/Python-3.7.9.tgz
tar -xzvf Python-3.7.9.tgz
</pre>

编译安装

<pre>
cd Python-3.7.9
./configure --enable-optimizations --with-ssl
make && make altinstall
</pre>

查看是否安装成功
`python3.7 -V`

## 可能的问题

### 问题1：出现ModuleNotFoundError: No module named '_ctypes'解决办法
<pre>
apt-get update
apt-get upgrade
apt-get dist-upgrade
apt-get install build-essential python-dev python-setuptools python-pip python-smbus
apt-get install build-essential libncursesw5-dev libgdbm-dev libc6-dev
apt-get install zlib1g-dev libsqlite3-dev tk-dev
apt-get install libssl-dev openssl
apt-get install libffi-dev
</pre>

### 问题2：安装完之后可能出现pip没有安装的情况，需要手动安装
### 问题3：apt-get公司网络可能需要代理
创建`apt.conf`，拷贝到`/etc/apt`
<pre>
Acquire::http::proxy "http://10.167.251.83:8080";
Acquire::https::proxy "https://10.167.251.83:8080";
</pre>