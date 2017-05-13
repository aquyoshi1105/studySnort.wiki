## 使用環境

* Macbook Pro
* VirtualBox 5.1.22
* CentOS 6.9 
* 使用iso : CentOS-6.8-x86_64-bin-DVD1,DVD2

## 

1. 必要なパッケージをインストールする
```
yum -y install flex bison mysql mysql-server mysql-bench mysql-devel php php-mbstring php-devel php-mysql php-pear gcc pcre-devel php-gd gd glib2-devel gcc-c++ libpcap-devel libpcap libnet libnet-devel curl-devel expat-devel gettext-devel openssl-devel zlib-devel perl-ExtUtils-MakeMaker
```

2. Snortをインストールする(以下公式サイトのインストール手順)

* https://www.snort.org/#get-started