## 使用環境

* Macbook Pro
* VirtualBox 5.1.22
* CentOS 6.9 
* 使用iso : CentOS-6.8-x86_64-bin-DVD1,DVD2

## 公式ドキュメント
* https://s3.amazonaws.com/snort-org-site/production/document_files/files/000/000/091/original/snort-centos6x-7x-298x.pdf?AWSAccessKeyId=AKIAIXACIED2SPMSC7GA&Expires=1494835508&Signature=2slPn%2Fw82hfK4UoCfmSskKWM7OI%3D

## 

1. 必要なパッケージをインストールする
```
yum -y install flex bison mysql mysql-server mysql-bench mysql-devel php php-mbstring php-devel php-mysql php-pear gcc pcre-devel php-gd gd glib2-devel gcc-c++ libpcap-devel libpcap libnet libnet-devel curl-devel expat-devel gettext-devel openssl-devel zlib-devel perl-ExtUtils-MakeMaker
```

2. Snortをインストールする(以下公式サイトのインストール手順)

* https://www.snort.org/#get-started