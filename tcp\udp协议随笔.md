# 什么是socket、tcp、udp

## Socket :

用于传输网络数据的工具

![socket](http://phoenix.goucher.edu/~kelliher/s2011/cs325/feb25img1.png)

### 利用Socket建立网络连接的步骤

建立Socket连接至少需要一对套接字，其中一个运行于客户端，称为ClientSocket ，另一个运行于服务器端，称为ServerSocket 。

套接字之间的连接过程分为三个步骤：服务器监听，客户端请求，连接确认。

1、服务器监听：服务器端套接字并不定位具体的客户端套接字，而是处于等待连接的状态，实时监控网络状态，等待客户端的连接请求。

2、客户端请求：指客户端的套接字提出连接请求，要连接的目标是服务器端的套接字。

为此，客户端的套接字必须首先描述它要连接的服务器的套接字，指出服务器端套接字的地址和端口号，然后就向服务器端套接字提出连接请求。

3、连接确认：当服务器端套接字监听到或者说接收到客户端套接字的连接请求时，就响应客户端套接字的请求，建立一个新的线程，把服务器端套接字的描述发给客户端，一旦客户端确认了此描述，双方就正式建立连接。

而服务器端套接字继续处于监听状态，继续接收其他客户端套接字的连接请求。

[http://www.jianshu.com/p/219eb040479b](参考)

 ## TCP\IP : 

传输协议, 用于定义网络数据传输的格式 (长连接) 特点: 流式，有连接，复杂，可靠，延迟较大、带宽占用较大（相对于UDP来说） 

![tcp](http://phoenix.goucher.edu/~kelliher/s2011/cs325/feb25img2.png)

 ### TCP的三次握手和四次挥手

![](http://upload-images.jianshu.io/upload_images/1641067-cfbdc82ef9f5c5c0.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

 ## UDP : 

传输协议, 用于定义网络数据传输的格式(联网游戏, 长连接) 特点: 数据报，无连接，简单，不可靠，会丢包，会乱序（丢包）

![udp](http://phoenix.goucher.edu/~kelliher/s2011/cs325/feb25img5.png)

 ## Http : 

超文本传输协议, 用于定义网络数据传输的格式 (短连接)


# 三者的关系

![](http://images.cnitblog.com/blog/120296/201502/171651558309355.png)

# 基于udp和tcp协议的文件传输

[socket-demo](https://github.com/cerpeng/socket-demo)

## UDP如何实现可靠性传输

UDP它不属于连接型协议，传输层无法保证数据的可靠传输，只能通过应用层来实现。

实现的方式可以参照tcp可靠性传输的方式，只是实现不在传输层，实现转移到了应用层。

实现确认机制、重传机制、窗口确认机制.如果自己通过抓包和发包的方式去实现可靠性传输,可以采取以下方案：

发送：包的分片、包确认、包的重发

接收：包的调序、包的序号确认

### 利用udp实现了可靠的数据传输开源程序

[RUDP](https://rudp.codeplex.com/)

[UDT](http://udt.sourceforge.net/)

[OkFileTransfer](https://github.com/jinhang/OkFileTransfer)