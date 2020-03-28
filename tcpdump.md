<font size=5>

[TOC]

# 一、tcpdump说明

是一款sniffer工具，它可以打印所有经过网络接口的数据包的头信息，也可以使用-w选项将数据包保存到文件中，方便以后分析。

# 二、tcpdump常用命令

```shell
语法： tcpdump [options]
Options：
-i：指定网卡名，使用指定的网络送出数据包
-c：指定数量
-w：指定存放位置
-r：=read，从指定文件查看数据包数据
-v：详细一些
-vv：更详细一些
-n：不将网络地址转换成名字
-nn：不将端口转换成名字
port 80：指定端口
host 106.122.248.2：截获主机106.122.248.2所有进出的包
src/dst 106.122.248.2:截获源地址/目的地址是106.122.248.2的主机
tcp/udp：截获tcp/udp的包
```

# 三、tcpdump用法

## 1.指定端口为22的（非22的）

```shell
tcpdump -n -nn -i eth0 port 22（not port 22）
```

## 2.指定多个条件（host：主机，后面跟主机名或IP）

```shell
tcpdump -n -nn -i eth0 port 22 and host 111.198.225.252
```

## 3.指定抓包数量和存放位置

```shell
tcpdump -n -nn -vv -i eth0 -c 10 -w /tmp/tcpdump.cap
```

## 4.读取或者使用wireshark读取

```shell
tcpdump -r /tmp/tcpdump.cap
```

## 5.截获ip包中源地址是111.198.225.252的（目的是dst）

```shell
tcpdump src 111.198.225.252
```

## 6.截获主机111.198.225.252和（或者）主机172.17.248.211通信

```shell
tcpdump host 111.198.225.252 and（or） 172.17.248.211
```

## 7.截获tcp协议并且源地址111.198.225.252来访问8080的端口

```shell
tcpdump tcp and src 111.198.225.252 and port 8080
```

## 8.截获主机106.122.248.2除了和125.77.18.5之外的所有ip包

```shell
tcpdump ip host 106.122.248.2 and ! 125.77.18.5
```

## 9.截获长度大于1000数据包,对于DDOS攻击时，可以使用

```shell
tcpdump -i eth0 greater 1000
```

</font>