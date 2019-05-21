# 阿里云ecs——python环境配置

## 爬虫环境准备
阿里云中本身所带python版本为python2.7，需要更换为python3，我选择的是python3.7
参考[python3的安装](https://m.jb51.net/article/144740.htm)
1. 安装依赖包
1）首先安装gcc编译器  
    Yum -y install bcc
2)安装其他依赖包
这里我没有加以区分直接一股脑进行安装
    yum -y install slab-devel bzip2-devel
    OpenSSL-devel nucurses-devel SQLite-devel deadline-developer to-devel gdbm-devel db4-devel libpcap-devel xz-devel libffi-devel

