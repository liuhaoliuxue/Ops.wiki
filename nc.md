<font size=5>

[TOC]

# 一、nc命令介绍

nc是netcat的简写，可以用来取代telnet进行某些服务端口的检测工作。
作用
（1）实现任意TCP/UDP端口的侦听，nc可以作为server以TCP或UDP方式侦听指定端口
（2）端口的扫描，nc可以作为client发起TCP或UDP连接
（3）机器之间传输文件
（4）机器之间网络测速

# 二、常用参数

```shell
-l：用于指定nc将处于侦听模式。指定该参数，则意味着nc被当作server
-s：指定发送数据的源IP地址，适用于多网卡机
-u：指定nc使用UDP协议，默认为TCP
-v：输出交互或出错信息，新手调试时尤为有用
-w：超时秒数，后面跟数字
-z：表示zero，表示扫描时不发送任何数据
```

# 三、示例

## 1.激活一个2000端口，监听用户的连接

```shell
nc -lv localhost 20000
```

再打开一个终端，连接2000商品

```shell
nc -v localhost 20000
```

![image](AF5E5A7829314BF4A72707E4D9780C0F)
![image](50BAB8BFDC744D60AB4544B4C75F075C)

</font>