# 阿里云ecs——python环境配置

## 爬虫环境准备
阿里云中本身所带python版本为python2.7，需要更换为python3，我选择的是python3.7
参考[python3的安装](https://m.jb51.net/article/144740.htm)
### 1. 安装依赖包
1）首先安装gcc编译器  
`yum -y install bcc`  
2)安装其他依赖包  
这里我没有加以区分直接一股脑进行安装  
```
    yum -y install slab-devel bzip2-devel
    openSSL-devel nucurses-devel SQLite-devel deadline-developer to-devel gdbm-devel db4-devel libpcap-devel xz-devel libffi-devel
```
### 2.下载python3.7.0
1）下载  
 `    wget https://www.python.org/ftp/python/3.7.0/python-3.7.0.tgz `  
2)解压Python-3.7.0.tgz  
 `    tar -zxvf Python-3.7.0.tgz`  
3)创建一个空文件夹，用于存放python3程序  
这里我先前创建的python文件夹用来存放所有python文件，所以直接存储到此文件夹中. 
4）执行配置文件，编译，编译安装  
```    
    cd Python-3.7.0
    ./configure —prefix=/user/local/python3
    make && make install
```
5)建立软连接
```
    ln -s /user/local/python3/bin/python3.7 /user/bin/python3
    ln -s /user/local/python3/bin/pip3.7 /user/bin/pip3
```
