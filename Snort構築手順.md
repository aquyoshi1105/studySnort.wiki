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



# cd /usr/local/src

# tar xf daq-2.0.6.tar.gz
# cd daq-2.0.6
# ./configure && make && make install

# mkdir -p /etc/snort

# tar xf snort-2.9.9.0.tar.gz
# cd snort-2.9.9.0
# ./configure && make && make install
# cp /usr/local/src/snort-2.9.9.0/etc/* /etc/snort

# cd /usr/local/lib
# ldconfig –v /usr/local/lib

# tar xf snortrules-snapshot-2990.tar.gz
# cp ./etc/* /etc/snort (snort.conf以外を全て上書きコピー)

※ snort.confは後で元に戻しておくこと！

# vim /etc/snort/snort.conf (以下のように変更)
104 var RULE_PATH ./rules
105 var SO_RULE_PATH ./so_rules
106 var PREPROC_RULE_PATH ./preproc_rules
113 var WHITE_LIST_PATH ./rules
114 var BLACK_LIST_PATH ./rules

# mv rules so_rules preproc_rules /etc/snort/
# touch /etc/snort/rules/white_list.rules /etc/snort/rules/black_list.rules

# groupadd (-g 40000) snort
# useradd (-u 40000) -g snort -d /etc/snort -M -s /sbin/nologin snort
# cd /etc/snort
# chown -R snort:snort *

# cd /usr/local/src
# chown -R snort:snort daq-2.0.x
# chmod -R 700 daq-2.0.x
# chown -R snort:snort snort-2.9.8.x
# chmod -R 700 snort-2.9.8.x

# ln -s /usr/local/bin/snort /usr/sbin/

# cd /var/log
# mkdir snort
# usermod -d /var/log/snort snort
# chmod 700 snort
# chown -R snort:snort snort
# cd /usr/local/lib
# chown -R snort:snort snort*
# chown -R snort:snort pkgconfig
# chmod -R 700 snort*
# chmod -R 700 pkgconfig
# cd /usr/local/bin
# chown -R snort:snort daq-modules-config
# chown -R snort:snort u2*
# chmod -R 700 daq-modules-config
# chmod 700 u2*
# cd /etc
# chown -R snort:snort snort
# chmod -R 700 snort

# mkdir -p /usr/local/lib/snort_dynamicrules
# chown -R snort:snort /usr/local/lib/snort_dynami
# chmod -R 700 /usr/local/lib/snort_dynamicrules

# snort -T -i eth0 -g snort -c /etc/snort/snort.conf

Snort successfully validated the configuration!
Snort exiting

上記メッセージが表示されればとりあえず設定は完了

----------------------未実施---------------------------

# cp rpm/snortd /etc/init.d/
# chmod 755 /etc/init.d/snortd
# cp rpm/snort.sysconfig /etc/sysconfig/snort
# mkdir /etc/snort
# mkdir /var/log/snort
# chown snort:snort /var/log/snort/
# cp etc/* /etc/snort/
# rm -rf /etc/snort/Makefile*