Welcome to the DML wiki!

## glog
## Install 
* 下载地址https://github.com/google/glog
* 下载解压后进入目录，执行以下命令
```
./configuer
sudo make
sudo make install
```
如果没有权限请在命令前加上sudo，如果想安装在指定目录，使用./configuer --prefix=your_dir

## Makefile
* 默认的lib的目录：/usr/local/lib
* 默认.h的目录：/usr/local/include/glog
* 可能的makefile命令： g++ test.cpp -o test -L/usr/local/lib -lglog -I/usr/local/include/glog

## 可能出现的错误
* Cannot open shared object file
 * you need to do is run /sbin/ldconfig to refresh ld.so (the dynamic linker)'s cache of libraries.