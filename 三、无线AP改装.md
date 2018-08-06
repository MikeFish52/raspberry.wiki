# 无线AP改装
作为一个没有屏幕没有网线的穷人，将树莓派改装为无线热点无疑能够极大方便远程连接树莓派，下面就利用create_AP这个包快速实现这一功能

## 1.安装create_AP及依赖
安装create_AP

`git clone https://github.com/oblique/create_ap.git`

`cd create_ap`

`sudo make install`

安装依赖库

`sudo apt-get install util-linux procps hostapd iproute2 iw haveged dnsmasq`

在这里特别注意，hostapd的安装在某些较新版本的安装上会出现失败，笔者亲测**2017-09-07-raspbian-stretch**之前的镜像都可以直接安装，之后的不清楚具体界限，但会因为版本过高导致hostapd的某个依赖无法安装，对于这个问题有以下解决方法

`sudo apt-get install aptitude`

`sudo aptitude install hostapd`

`n`

`y`

`sudo apt-get install hostapd`

这样会将某些依赖库进行降级，保证hostapd可以安装

## 2.启动无线AP
在启动无线AP之前

！！！！！必须要重启！！！！！

！！！！！必须要重启！！！！！

！！！！！必须要重启！！！！！

重启后

输入下面的命令启动无线AP：


连接网线时：

`sudo create_ap wlan0 eth0 热点名 密码`


未连接网线时：

`sudo create_ap -n wlan0 热点名 密码`


二者的主要区别在于前者可以通过树莓派的无线AP上网而后者不行


## 3.设置开机自启动
把上述的启动命令添加到

`/etc/rc.local`

