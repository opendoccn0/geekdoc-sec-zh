 
 ![](img/cover.jpeg)

版权所有 © 保留所有权利

未经出版商明确书面许可，本书的任何部分不得以任何形式或任何方式复制、存储于检索系统中，或以电子、机械、影印、录音或其他方式传播。

谨以此书献给即将使用它的学生们。祝你们未来事业成功，希望你们永远不要停止学习。

## 目录

Python 取证 - 简介

Python 取证 - Python 的安装

Python 取证 - Python 概述

Python 取证 - 基础取证应用

Python 取证 - 哈希函数

Python 取证 - 破解加密

Python 取证 - 虚拟化

Python 取证 - 网络取证

Python 取证 - Python 模块

Python 取证 - Dshell 和 Scapy

Python 取证 - 搜索

Python 取证 - 索引

Python 取证 - Python 图像库

Python 取证 - 移动取证

Python 取证 - 网络时间协议

Python 取证 - 多进程支持

Python 取证 - 内存与取证

Linux 中的 Python 取证

Python 取证 - 入侵指标

Python 取证 - 云的实施

# Python 取证 - 简介

Python 是一种通用编程语言，具有简洁、易读的代码，专业开发人员和新手程序员都能轻松理解。Python 包含许多有用的库，可与任何堆栈框架一起使用。许多实验室依靠 Python 来构建预测的基本模型并运行实验。它还有助于控制关键的操作系统。

Python 具有内置功能来支持数字调查，并在调查过程中保护证据的完整性。在本教程中，我们将解释在数字或计算取证中应用 Python 的基本概念。

## 什么是计算取证？

计算取证是一个新兴的研究领域。它涉及使用数字方法解决取证问题。它利用计算科学来研究数字证据。

计算取证涵盖广泛的学科，其研究对象、物质和过程主要基于模式证据，如工具痕迹、指纹、鞋印、文件等，还包括犯罪现场的生理和行为模式、DNA 和数字证据。

下图展示了计算取证所涵盖的广泛学科范围。

![Image](img/Image00000.gif)

计算取证借助一些算法来实现。这些算法用于信号和图像处理、计算机视觉和图形学。它还包括数据挖掘、机器人和机器人技术。

计算取证涉及多种数字方法。在取证中整合所有数字方法的最佳解决方案是使用像 Python 这样的通用编程语言。

# Python 取证 - Python 的安装

由于我们在计算取证的所有活动中都需要 Python，让我们逐步了解如何安装它。

**步骤 1** − 访问 `https://www.python.org/downloads/`，根据您系统上的操作系统下载 Python 的安装文件。

![Image](img/Image00001.jpg)

**步骤 2** − 下载包/安装程序后，点击 exe 文件开始安装过程。

![Image](img/Image00002.jpg)

安装完成后，您将看到以下屏幕。

 Portugal

![Image](img/Image00003.jpg)

**步骤 3** − 下一步是在您的系统中设置 Python 的环境变量。

![Image](img/Image00004.jpg)

**步骤 4** − 设置好环境变量后，在命令提示符中输入命令 `python`，以验证安装是否成功。

如果安装成功，您将在控制台上看到以下输出。

![Image](img/Image00005.jpg)

# Python 取证 - Python 概述

用 Python 编写的代码看起来与用 C 或 Pascal 等其他传统编程语言编写的代码非常相似。据说 Python 的语法大量借鉴了 C 语言。这包括许多与 C 语言相似的 Python 关键字。

Python 包含条件和循环语句，可用于准确提取取证数据。对于流程控制，它提供了 `if/else`、`while` 以及高级的 `for` 语句，可以遍历任何"可迭代"对象。

```
if a < b :
    max = b
else :
    max = a
```

Python 与其他编程语言的主要区别在于其使用**动态类型**。它使用引用对象的变量名。这些变量无需声明。

## 数据类型

Python 包含一组内置数据类型，如字符串、布尔值、数字等。还有不可变类型，即执行期间不能更改的值。

Python 还有复合内置数据类型，包括不可变数组 `tuples`（元组）、`lists`（列表）和作为哈希表的 `dictionaries`（字典）。它们都用于数字取证中，在收集证据时存储值。

## 第三方模块和包

Python 支持模块和/或包组，也称为**第三方模块**（相关代码分组在单个源文件中），用于组织程序。

Python 包含广泛的标准库，这是其在计算取证中流行的主要原因之一。

## Python 代码的生命周期

* 首先，当您执行 Python 代码时，解释器会检查代码中的语法错误。如果解释器发现任何语法错误，则会立即显示为错误消息。

* 如果没有语法错误，则代码被编译生成**字节码**，并发送到 PVM（Python 虚拟机）。

* PVM 检查字节码中的任何运行时或逻辑错误。如果 PVM 发现任何运行时错误，则会立即报告为错误消息。

* 如果字节码没有错误，则代码被处理，您将获得其输出。

下图以图形方式展示了 Python 代码如何首先被解释以生成字节码，以及字节码如何被 PVM 处理以产生输出。

![Image](img/Image00006.gif)

# Python 取证 - 基础取证应用

要按照取证指南创建应用程序，重要的是理解并遵循其命名约定和模式。

## 命名约定

在开发 Python 取证应用程序期间，需要遵循的规则和约定如下表所示。

| 常量 | 大写，下划线分隔 | `HIGH_TEMPERATURE` |
| 局部变量名 | 小写，驼峰式（下划线可选） | `currentTemperature` |
| 全局变量名 | 前缀 gl 小写，驼峰式（下划线可选） | `gl_maximumRecordedTemperature` |
| 函数名 | 大写，驼峰式（下划线可选），主动语态 | `ConvertFarenheitToCentigrade(...)` |
| 对象名 | 前缀 ob_ 小写，驼峰式 | `ob_myTempRecorder` |


 
 | 模块 | 下划线后跟小写字母和驼峰式命名 | `_tempRecorder` |

| 类名 | 前缀 `class_` 然后接驼峰式命名，保持简洁 | `class_TempSystem` |

让我们通过一个场景来理解命名约定在计算取证中的重要性。假设我们有一个通常用于加密数据的哈希算法。这种单向哈希算法以二进制数据流作为输入；这可以是密码、文件、二进制数据或任何数字数据。哈希算法随后根据接收到的输入数据生成一个**消息摘要**（`md`）。

实际上不可能创建一个新的二进制输入来生成给定的消息摘要。即使二进制输入数据中只有一位发生变化，也会生成一个与之前不同的唯一消息。

### 示例

请看下面这个遵循上述约定的示例程序。

```
import sys , string , md5 # 必要的库

print "Please enter your full name"

line = sys . stdin . readline ()

line = line . rstrip ()

md5_object = md5 . new ()

md5_object . update ( line )

print md5_object . hexdigest () # 根据哈希算法即 md5 打印输出

exit
```

上述程序产生以下输出。

![Image](img/Image00007.jpg)

在这个程序中，Python 脚本接受输入（您的全名）并按照 `md5` 哈希算法进行转换。它对数据进行加密并在需要时保护信息。根据取证指南，证据或其他证明的名称可以通过这种方式进行保护。

# Python 取证 - 哈希函数

**哈希函数**被定义为将大量数据映射到具有指定长度的固定值的函数。该函数确保相同的输入产生相同的输出，这实际上被定义为哈希值。哈希值包含具有特定信息的特征。

该函数实际上是不可逆的。因此，任何第三方攻击如暴力破解攻击实际上都是不可能的。此外，这种算法被称为**单向加密算法**。

理想的加密哈希函数具有四个主要特性 −

* 对于任何给定输入，计算哈希值必须很容易。
* 从其哈希值生成原始输入必须是不可行的。
* 在不改变哈希值的情况下修改输入必须是不可行的。
* 找到两个具有相同哈希值的不同输入必须是不可行的。

### 示例

考虑以下示例，它有助于使用十六进制格式的字符来匹配密码。

```
import uuid

import hashlib

def hash_password ( password ):

## userid 用于生成随机数

salt = uuid . uuid4 (). hex #salt 以十六进制值存储

return hashlib . sha256 ( salt . encode () + password . encode ()). hexdigest () + ':' + salt

def check_password ( hashed_password , user_password ):

## hexdigest 用作存储密码的算法

password , salt = hashed_password . split ( ':' )

return password == hashlib . sha256 ( salt . encode ()

+ user_password . encode ()). hexdigest ()

new_pass = raw_input ( 'Please enter required password ' )

hashed_password = hash_password ( new_pass )

print ( 'The string to store in the db is: ' + hashed_password )

old_pass = raw_input ( 'Re-enter new password ' )

if check_password ( hashed_password , old_pass ):

print ( 'Yuppie!! You entered the right password' )

else :

print ( 'Oops! I am sorry but the password does not match' )
```

### 流程图

我们借助以下流程图解释了该程序的逻辑 −

![Image](img/Image00008.gif)

### 输出

我们的代码将产生以下输出 −

![Image](img/Image00009.jpg)

两次输入的密码与哈希函数匹配。这确保了两次输入的密码是准确的，这有助于收集有用的数据并将其以加密格式保存。

# Python 取证 - 破解加密

在本章中，我们将学习如何破解在分析和取证过程中获取的文本数据。

密码学中的明文是一些正常的可读文本，例如消息。另一方面，密文是输入明文后从加密算法获取的输出。

将明文消息转换为密文的简单算法是凯撒密码，由朱利叶斯·凯撒发明，用于向敌人保密明文。该密码涉及将消息中的每个字母在字母表中"向前"移动三位。

以下是演示说明。

```
a → D

b → E

c → F

....

w → Z

x → A

y → B

z → C
```

### 示例

运行 Python 脚本时输入的消息会给出所有字符的可能性，这用于模式证据。

使用的模式证据类型如下 −

* 轮胎痕迹和印记
* 压痕
* 指纹

每个生物识别数据都包含矢量数据，我们需要破解这些数据以收集确凿的证据。

以下 Python 代码展示了如何从明文生成密文 −

```
import sys

def decrypt ( k , cipher ):

plaintext = ''

for each in cipher :

p = ( ord ( each )- k ) % 126

if p < 32 :

p += 95

plaintext += chr ( p )

print plaintext

def main ( argv ):

if ( len ( sys . argv ) != 1 ):

sys . exit ( 'Usage: cracking.py' )

cipher = raw_input ( 'Enter message: ' )

for i in range ( 1 , 95 , 1 ):

decrypt ( i , cipher )

if __name__ == "__main__" :

main ( sys . argv [ 1 :])
```

### 输出

现在，检查此代码的输出。当我们输入简单文本 "Radhika" 时，程序将生成以下密文。

![Image](img/Image00010.jpg)

# Python 取证 - 虚拟化

**虚拟化**是模拟 IT 系统（如服务器、工作站、网络和存储）的过程。它不过是创建操作系统、服务器、存储设备或网络进程的虚拟版本而非实际版本。

帮助模拟虚拟硬件的主要组件被定义为**管理程序**。

下图解释了使用的两种主要系统虚拟化类型。

![Image](img/Image00011.gif)

虚拟化已在计算取证中以多种方式使用。它以这种方式帮助分析师，即工作站可以在每次调查时处于经过验证的状态使用。通过将驱动器的 `dd` 映像作为辅助驱动器附加到虚拟机，数据恢复是可能的。同一台机器可用作恢复软件来收集证据。

以下示例有助于理解借助 Python 编程语言创建虚拟机的过程。

**步骤 1** − 将虚拟机命名为 `'dummy1'`。

每个虚拟机必须具有最低 512 MB 的内存容量，以字节表示。

```
vm_memory = 512 * 1024 * 1024
```

**步骤 2** − 虚拟机必须附加到已计算的默认集群。

```
vm_cluster = api . clusters . get ( name = "Default" )
```

**步骤 3** − 虚拟机必须从虚拟硬盘驱动器启动。

```
vm_os = params . OperatingSystem ( boot = [ params . Boot ( dev = "hd" )])
```

在使用 vms 集合的 add 方法添加到虚拟机之前，所有选项都组合到一个虚拟机参数对象中。

### 示例

以下是添加虚拟机的完整 Python 脚本。

```
from ovirtsdk . api import API #导入 API 库

from ovirtsdk . xml import params

try : #虚拟机需要 API 凭据

api = API ( url = "https://HOST" ,

username = "Radhika" ,

password = "a@123" ,

ca_file = "ca.crt" )

vm_name = "dummy1"

vm_memory = 512 * 1024 * 1024 #以字节计算内存

vm_cluster = api . clusters . get ( name = "Default" )

vm_template = api . templates . get ( name = "Blank" )

#将参数分配给操作系统

vm_os = params . OperatingSystem ( boot = [ params . Boot ( dev = "hd" )])
```


 
 ```python
vm_params = params.VM(name=vm_name,
memory=vm_memory,
cluster=vm_cluster,
template=vm_template
os = vm_os)
try:
api.vms.add(vm=vm_params)
print "Virtual machine '%s' added." % vm_name #output if it is successful.
except Exception as ex:
print "Adding virtual machine '%s' failed: %s" % (vm_name, ex)
api.disconnect()
except Exception as ex:
print "Unexpected error: %s" % ex
```

### 输出

我们的代码将产生以下输出 −

![Image](img/Image00012.jpg)

# Python 取证 - 网络取证

现代网络环境的场景使得调查工作可能因诸多困难而充满挑战。无论您是在响应违规支持、调查内部人员活动、执行与漏洞相关的评估，还是验证法规合规性，都可能出现这种情况。

## 网络编程的概念

以下定义用于网络编程。

* **客户端** − 客户端是网络编程客户端-服务器架构的一部分，运行在个人计算机和工作站上。

* **服务器** − 服务器是客户端-服务器架构的一部分，为同一台或其他计算机中的其他计算机程序提供服务。

* **WebSockets** − WebSockets 在客户端和服务器之间提供一种协议，该协议在持久的 TCP 连接上运行。通过这种方式，可以在 TCP 套接字连接之间双向发送消息（同时）。

WebSockets 出现在许多其他允许服务器向客户端发送信息的技术之后。除了握手升级头之外，WebSockets 独立于 HTTP。

![Image](img/Image00013.jpg)

这些协议用于验证第三方用户发送或接收的信息。由于加密是用于保护消息的方法之一，因此保护消息传输所通过的通道也很重要。

考虑以下 Python 程序，客户端使用它进行**握手**。

### 示例

```python
# client.py
import socket

# create a socket object
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# get local machine name
host = socket.gethostname()
port = 8080

# connection to hostname on the port.
s.connect((host, port))

# Receive no more than 1024 bytes
tm = s.recv(1024)
print("The client is waiting for connection")
s.close()
```

### 输出

它将产生以下输出 −

![Image](img/Image00014.jpg)

接受通信通道请求的服务器将包括以下脚本。

```python
# server.py
import socket
import time

# create a socket object
serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# get local machine name
host = socket.gethostname()
port = 8080

# bind to the port
serversocket.bind((host, port))

# queue up to 5 requests
serversocket.listen(5)

while True:
    # establish a connection
    clientsocket, addr = serversocket.accept()
    print("Got a connection from %s" % str(addr))
    currentTime = time.ctime(time.time()) + "\r\n"
    clientsocket.send(currentTime.encode('ascii'))
    clientsocket.close()
```

借助 Python 编程创建的客户端和服务器监听主机号。最初，客户端根据主机号中发送的数据向服务器发送请求，服务器接受请求并立即发送响应。这样，我们就可以拥有一个安全的通信通道。

# Python 取证 - Python 模块

Python 程序中的模块有助于组织代码。它们帮助将相关代码分组到单个模块中，使其更易于理解和使用。它包括任意命名的值，可用于绑定和引用。简单来说，模块是一个由 Python 代码组成的文件，其中包含函数、类和变量。

模块（文件）的 Python 代码以 `.py` 扩展名保存，在需要时进行编译。

示例

```python
def print_hello_func(par):
    print "Hello : ", par
    return
```

## import 语句

Python 源文件可以通过执行 `import` 语句来用作模块，该语句导入其他包或第三方库。使用的语法如下 −

```
import module1[, module2[,... moduleN]
```

当 Python 解释器遇到 import 语句时，它会导入搜索路径中存在的指定模块。

示例

考虑以下示例。

```python
#!/usr/bin/python

# Import module support
import support

# Now you can call defined function that module as follows
support.print_func("Radhika")
```

它将产生以下输出 −

![Image](img/Image00015.jpg)

无论 Python 代码导入多少次，模块只加载一次。

## From...import 语句

`From` 属性帮助从模块中将特定属性导入到当前命名空间。其语法如下。

```
from modname import name1[, name2[, ... nameN]]
```

示例

要从模块 `fib` 导入函数 `fibonacci`，请使用以下语句。

```python
from fib import fibonacci
```

### 定位模块

当导入模块时，Python 解释器按以下顺序搜索 −

* 当前目录。

* 如果模块不存在，Python 然后在 shell 变量 `PYTHONPATH` 中的每个目录中搜索。

* 如果 shell 变量位置失败，Python 检查默认路径。

计算取证使用 Python 模块和第三方模块来获取信息并更轻松地提取证据。后续章节重点介绍模块的实现以获取必要的输出。

# Python 取证 - Dshell 和 Scapy

## DShell

`Dshell` 是一个基于 Python 的网络取证分析工具包。该工具包由美国陆军研究实验室开发。这个开源工具包的发布年份是 2014 年。该工具包的主要重点是简化取证调查。

该工具包包含大量解码器，列于下表中。

| 序号 | 解码器名称及描述 |
|--------|---------------------------|
| 1 | `dns` - 用于提取与 DNS 相关的查询 |
| 2 | `reservedips` - 识别 DNS 问题的解决方案 |
| 3 | `large-flows` - 列出网络流 |
| 4 | `rip-http` - 用于从 HTTP 流量中提取文件 |
| 5 | `Protocols` - 用于识别非标准协议 |

美国陆军实验室在 GitHub 上维护了克隆仓库，链接如下 −

`https://github.com/USArmyResearchLab/Dshell`

![Image](img/Image00016.jpg)

克隆包含一个脚本 `install-ubuntu.py()`，用于安装此工具包。

安装成功后，它将自动构建可执行文件和依赖项，供以后使用。

依赖项如下 −

```python
dependencies = {
    "Crypto": "crypto",
    "dpkt": "dpkt",
    "IPy": "ipy",
    "pcap": "pypcap"
}
```

此工具包可用于 pcap（数据包捕获）文件，这些文件通常在事件期间或警报期间记录。这些 pcap 文件要么由 Linux 平台上的 libpcap 创建，要么由 Windows 平台上的 WinPcap 创建。

## Scapy

Scapy 是一个基于 Python 的工具，用于分析和操纵网络流量。Scapy 工具包的链接如下 −

`http://www.secdev.org/projects/scapy/`

该工具包用于分析数据包操纵。它能够解码和捕获多种协议的包。Scapy 与 Dshell 工具包的不同之处在于，它为调查人员提供了有关网络流量的详细描述。这些描述是实时记录的。

Scapy 能够使用第三方工具或操作系统指纹识别进行绘图。

考虑以下示例。

```python
import scapy, GeoIP #Imports scapy and GeoIP toolkit
from scapy import *

geoIp = GeoIP.new(GeoIP.GEOIP_MEMORY_CACHE) #locates the Geo IP address

def locatePackage(pkg):
```


 
 ```markdown
`src = pkg.getlayer(IP).src` #获取源 IP 地址

`dst = pkg.getlayer(IP).dst` #获取目的 IP 地址

`srcCountry = geoIp.country_code_by_addr(src)` #获取源国家/地区详情

`dstCountry = geoIp.country_code_by_addr(dst)` #获取目的国家/地区详情

`print src + "(" + srcCountry + ") >> " + dst + "(" + dstCountry + ")\n"`

该脚本提供了网络数据包中国家/地区详情的详细描述，以及彼此通信的双方。

上述脚本将产生以下输出。

![Image](img/Image00017.jpg)

# Python 取证 - 搜索

`搜索`无疑是取证调查的支柱之一。如今，搜索的效果取决于执行证据调查的分析师。

当我们借助关键词搜索证据时，从消息中搜索关键词在取证中起着至关重要的作用。了解在特定文件中搜索什么内容，以及在已删除文件中搜索什么内容，既需要经验也需要知识。

Python 具有各种内置机制和标准库模块来支持`搜索`操作。在筹款和调查中，分析师使用搜索操作来回答诸如"谁"、"什么"、"在哪里"、"何时"等问题。

### 示例

在以下示例中，我们声明了两个字符串，然后使用 find 函数检查第一个字符串是否包含第二个字符串。

## 从消息中搜索特定单词

`str1 = "This is a string example for Computational forensics of gathering evidence!";`

`str2 = "string";`

`print str1.find(str2)`

`print str1.find(str2, 10)`

`print str1.find(str2, 40)`

上述脚本将产生以下输出。

![Image](img/Image00018.jpg)

Python 中的`"find"`函数有助于在消息或段落中搜索关键词。这对于收集适当的证据至关重要。

# Python 取证 - 索引

`索引`实际上使调查人员能够完整查看文件并从中收集潜在证据。证据可能包含在文件、磁盘镜像、内存快照或网络跟踪中。

索引有助于减少`关键词搜索`等耗时任务的时间。取证调查还包括交互式搜索阶段，其中索引用于快速定位关键词。

索引还有助于在排序列表中列出关键词。

### 示例

以下示例展示了如何在 Python 中使用`索引`。

`aList = [123, 'sample', 'zara', 'indexing'];`

`print "Index for sample : ", aList.index('sample')`

`print "Index for indexing : ", aList.index('indexing')`

`str1 = "This is sample message for forensic investigation indexing";`

`str2 = "sample";`

`print "Index of the character keyword found is "`

`print str1.index(str2)`

上述脚本将产生以下输出。

![Image](img/Image00019.jpg)

# Python 取证 - Python 图像库

从可用资源中提取有价值的信息是数字取证的重要组成部分。获取所有可用信息对于调查过程至关重要，因为它有助于检索适当的证据。

包含数据的资源可以是简单的数据结构（如数据库），也可以是复杂的数据结构（如 JPEG 图像）。简单的数据结构可以使用简单的桌面工具轻松访问，而从复杂数据结构中提取信息则需要复杂的编程工具。

## Python 图像库

Python 图像库（PIL）为您的 Python 解释器添加了图像处理能力。该库支持多种文件格式，并提供强大的图像处理和图形功能。您可以从以下网址下载 PIL 的源文件：`http://www.pythonware.com/products/pil/`

下图展示了在 PIL 中从图像（复杂数据结构）提取数据的完整流程图。

![Image](img/Image00020.gif)

### 示例

现在，让我们通过一个编程示例来了解它的实际工作原理。

`步骤 1` − 假设我们有以下图像，需要从中提取信息。

![Image](img/Image00021.jpg)

`步骤 2` − 当我们使用 PIL 打开此图像时，它将首先记录提取证据所需的要点，包括各种像素值。以下是打开图像并记录其像素值的代码 −

```
from PIL import Image
im = Image.open('Capture.jpeg', 'r')
pix_val = list(im.getdata())
pix_val_flat = [x for sets in pix_val for x in sets]
print pix_val_flat
```

`步骤 3` − 我们的代码在提取图像的像素值后，将产生以下输出。

![Image](img/Image00022.jpg)

所输出的结果代表了 RGB 组合的像素值，这能更好地说明证据需要哪些数据。获取的数据以数组形式表示。

# Python 取证 - 移动取证

对硬盘等标准计算机硬件进行取证调查和分析已发展成为一门稳定的学科，并借助相关技术分析非破坏性硬件或易失性证据。

尽管智能手机在数字调查中的使用日益增多，但它们仍被视为非标准设备。

## 取证分析

取证调查搜索智能手机中的数据，如接听的电话或拨打的号码。它可以包括短信、照片或任何其他有罪证据。大多数智能手机都使用密码或字母数字字符的屏幕锁定功能。

在这里，我们将通过一个示例来展示 Python 如何帮助破解屏幕锁定密码以从智能手机中检索数据。

## 手动检查

Android 支持使用 PIN 码或字母数字密码进行密码锁定。两种密码的限制都要求在 4 到 16 位数字或字符之间。智能手机的密码存储在 Android 系统中一个名为 `password.key` 的特殊文件中，位于 `/data/system`。

Android 存储密码的加盐 SHA1 哈希和 MD5 哈希。这些密码可以在以下代码中处理。

```
public byte[] passwordToHash(String password) {
    if (password == null) {
        return null;
    }
    String algo = null;
    byte[] hashed = null;
    try {
        byte[] saltedPassword = (password + getSalt()).getBytes();
        byte[] sha1 = MessageDigest.getInstance(algo = "SHA-1").digest(saltedPassword);
        byte[] md5 = MessageDigest.getInstance(algo = "MD5").digest(saltedPassword);
        hashed = (toHex(sha1) + toHex(md5)).getBytes();
    } catch (NoSuchAlgorithmException e) {
        Log.w(TAG, "Failed to encode string because of missing algorithm: " + algo);
    }
    return hashed;
}
```

由于哈希密码存储在`salt 文件`中，因此借助`字典攻击`来破解密码是不可行的。该`salt`是一个 64 位随机整数的十六进制表示字符串。通过使用`Rooted 智能手机`或`JTAG 适配器`可以轻松访问`salt`。

## Rooted 智能手机

文件 `/data/system/password.key` 的转储存储在 SQLite 数据库的 `lockscreen.password_salt` 键下。在 `settings.db` 下，密码被存储，其值在以下截图中清晰可见。

![Image](img/Image00023.jpg)

## JTAG 适配器

一种称为 JTAG（联合测试行动组）适配器的特殊硬件可用于访问`salt`。同样，`Riff-Box`或`JIG-Adapter`也可用于相同的功能。

使用从 Riff-box 获取的信息，我们可以找到加密数据的位置，即`salt`。以下是相关规则 −

* 搜索相关字符串`"lockscreen.password_salt."`
* 该字节表示 salt 的实际宽度，即其`长度`。
```


 
 *   这是实际搜索以获取智能手机中存储的密码/PIN 的长度。

这组规则有助于获取适当的盐值数据。

![Image](img/Image00024.jpg)

# Python 取证 - 网络时间协议

用于同步时间且已被广泛接受为实践的最广泛使用的协议是通过网络时间协议（NTP）完成的。

NTP 使用用户数据报协议（UDP），该协议在服务器和希望与给定时间源同步的客户端之间传输数据包时使用最少的时间。

![Image](img/Image00025.gif)

网络时间协议的特点如下 −

*   默认服务器端口是 123。

*   该协议由许多与国家实验室同步的可访问时间服务器组成。

*   NTP 协议标准由 IETF 管理，拟议标准是 RFC 5905，标题为"网络时间协议版本 4：协议和算法规范"[NTP RFC]

*   操作系统、程序和应用程序使用 NTP 以适当的方式同步时间。

在本章中，我们将重点介绍 Python 中 NTP 的使用，这可以通过第三方 Python 库 `ntplib` 实现。该库高效地处理了繁重的工作，将结果与我的本地系统时钟进行比较。

## 安装 NTP 库

`ntplib` 可在 `https://pypi.python.org/pypi/ntplib/` 下载，如下图所示。

该库借助能够翻译 NTP 协议字段的方法，提供了与 NTP 服务器的简单接口。这有助于访问其他关键值，如闰秒。

![Image](img/Image00026.jpg)

以下 Python 程序有助于理解 NTP 的使用。

```
import ntplib
import time

NIST = 'nist1-macon.macon.ga.us'
ntp = ntplib.NTPClient()
ntpResponse = ntp.request(NIST)

if (ntpResponse):
    now = time.time()
    diff = now - ntpResponse.tx_time
    print diff;
```

上述程序将产生以下输出。

![Image](img/Image00027.jpg)

在上述程序中计算了时间差。这些计算有助于取证调查。获取的网络数据与硬盘上发现的数据分析根本不同。

时区差异或获取准确的时区可以帮助收集通过此协议捕获消息的证据。

# Python 取证 - 多进程支持

取证专家通常发现很难应用数字解决方案来分析普通犯罪中大量的数字证据。大多数数字调查工具是单线程的，它们一次只能执行一个命令。

在本章中，我们将重点介绍 Python 的多进程能力，这可以与常见的取证挑战相关联。

## 多进程

多进程被定义为计算机系统支持多个进程的能力。支持多进程的操作系统使多个程序能够同时运行。

有多种类型的多进程，如`对称`和`非对称处理`。下图指的是对称多进程系统，这通常在取证调查中使用。

![Image](img/Image00028.jpg)

### 示例

以下代码显示了不同进程在 Python 编程中是如何在内部列出的。

```
import random
import multiprocessing

def list_append(count, id, out_list):
    #appends the count of number of processes which takes place at a time
    for i in range(count):
        out_list.append(random.random())

if __name__ == "__main__":
    size = 999
    procs = 2

    # Create a list of jobs and then iterate through
    # the number of processes appending each process to
    # the job list
    jobs = []
    for i in range(0, procs):
        out_list = list() #list of processes
        process1 = multiprocessing.Process(
            target=list_append, args=(size, i, out_list))
        # appends the list of processes
        jobs.append(process)

    # Calculate the random number of processes
    for j in jobs:
        j.start() #initiate the process

    # After the processes have finished execution
    for j in jobs:
        j.join()

    print "List processing complete."
```

这里，函数 `list_append()` 有助于列出系统中的进程集合。

### 输出

我们的代码将产生以下输出 −

![Image](img/Image00029.jpg)

# Python 取证 - 内存与取证

在本章中，我们将重点介绍借助 `Volatility` 调查易失性内存，这是一个基于 Python 的取证框架，适用于以下平台：`Android` 和 `Linux`。

## 易失性内存

易失性内存是一种存储类型，当系统电源关闭或中断时，其内容会被擦除。RAM 是易失性内存的最佳例子。这意味着，如果您正在处理一个尚未保存到非易失性内存（如硬盘）的文档，而计算机断电，那么所有数据都将丢失。

一般来说，易失性内存取证遵循与其他取证调查相同的模式 −

*   选择调查目标

*   获取取证数据

*   取证分析

用于 Android 的基本 `volatility 插件` 收集 `RAM 转储` 进行分析。一旦收集到 RAM 转储进行分析，重要的是开始寻找 RAM 中的恶意软件。

## YARA 规则

YARA 是一个流行的工具，它提供了一种强大的语言，与基于 Perl 的正则表达式兼容，用于检查可疑的文件/目录并匹配字符串。

在本节中，我们将使用基于模式匹配实现的 YARA，并将其与实用功能相结合。整个过程将对取证分析有益。

### 示例

考虑以下代码。此代码有助于提取代码。

```
import operator
import os
import sys

sys.path.insert(0, os.getcwd())

import plyara.interp as interp

# Plyara is a script that lexes and parses a file consisting of one more Yara
# rules into a python dictionary representation.

if __name__ == '__main__':
    file_to_analyze = sys.argv[1]
    rulesDict = interp.parseString(open(file_to_analyze).read())

    authors = {}
    imps = {}
    meta_keys = {}
    max_strings = []
    max_string_len = 0
    tags = {}
    rule_count = 0

    for rule in rulesDict:
        rule_count += 1

        # Imports
        if 'imports' in rule:
            for imp in rule['imports']:
                imp = imp.replace('"', '')
                if imp in imps:
                    imps[imp] += 1
                else:
                    imps[imp] = 1

        # Tags
        if 'tags' in rule:
            for tag in rule['tags']:
                if tag in tags:
                    tags[tag] += 1
                else:
                    tags[tag] = 1

        # Metadata
        if 'metadata' in rule:
            for key in rule['metadata']:
                if key in meta_keys:
                    meta_keys[key] += 1
                else:
                    meta_keys[key] = 1

                if key in ['Author', 'author']:
                    if rule['metadata'][key] in authors:
                        authors[rule['metadata'][key]] += 1
                    else:
                        authors[rule['metadata'][key]] = 1

        #Strings
        if 'strings' in rule:
            for strr in rule['strings']:
                if len(strr['value']) > max_string_len:
                    max_string_len = len(strr['value'])
                    max_strings = [(rule['rule_name'], strr['name'], strr['value'])]
                elif len(strr['value']) == max_string_len:
                    max_strings.append((rule['rule_name'], strr['key'], strr['value']))

    print("\nThe number of rules implemented" + str(rule_count))

    ordered_meta_keys = sorted(meta_keys.items(), key=operator.itemgetter(1),
        reverse=True)
    ordered_authors = sorted(authors.items(), key=operator.itemgetter(1),
        reverse=True)
    ordered_imps = sorted(imps.items(), key=operator.itemgetterUNSORTED(1), reverse=True)
    ordered_tags = sorted(tags.items(), key=operator.itemgetter(1), reverse=True)
```

上述代码将产生以下输出。

![Image](img/Image00030.jpg)


 
 已实现的 YARA 规则数量有助于更清晰地了解可疑文件。间接地，可疑文件列表有助于收集适当的取证信息。

以下是 GitHub 上的源代码：`https://github.com/radhikascs/Python_yara`

# Linux 中的 Python 取证

数字调查的主要关注点是通过加密或其他格式来保护重要证据或数据。基本示例是存储密码。因此，有必要了解 Linux 操作系统在数字取证实施中的使用，以保护这些宝贵的数据。

所有本地用户的信息大多存储在以下两个文件中：

* `/etc/passwd`
* `etc/shadow`

第一个是必需的，它存储所有密码。第二个文件是可选的，它存储有关本地用户的信息，包括哈希密码。

关于将密码信息存储在每个用户都可读取的文件中存在安全问题。因此，哈希密码存储在 `/etc/passwd` 中，其中内容被特殊值 `"x"` 替换。

相应的哈希值必须在 `/etc/shadow` 中查找。`/etc/passwd` 中的设置可能会覆盖 `/etc/shadow` 中的详细信息。

Linux 中的两个文本文件每行包含一个条目，条目由多个字段组成，以冒号分隔。

`/etc/passwd` 的格式如下：

| 序号 | 字段名称及描述 |
|---|---|
| 1 | 用户名该字段包含人类可读格式的属性 |
| 2 | 密码哈希它包含根据 Posix crypt 函数编码形式的密码 |

如果哈希密码保存为 `empty`，则相应用户将不需要任何密码即可登录系统。如果此字段包含哈希算法无法生成的值，例如感叹号，则用户无法使用密码登录。

密码被锁定的用户仍可以使用其他身份验证机制登录，例如 SSH 密钥。如前所述，特殊值 `"x"` 表示密码哈希必须在 shadow 文件中查找。

`password hash` 包括以下内容：

* `Encrypted salt` — `encrypted salt` 有助于维护屏幕锁定、PIN 码和密码。
* `Numerical user ID` — 此字段表示用户的 ID。Linux 内核将此用户 ID 分配给系统。
* `Numerical group ID` — 此字段指用户的主要组。
* `Home directory` — 新进程以此目录为参考启动。
* `Command shell` — 此可选字段表示成功登录系统后要启动的默认 shell。

数字取证包括收集与追踪证据相关的信息。因此，用户 ID 有助于维护记录。

使用 Python，所有这些信息都可以自动分析以获取分析指标，重建最近的系统活动。通过实施 Linux Shell，追踪变得简单且容易。

## 与 Linux 的 Python 编程

### 示例

```
import sys
import hashlib
import getpass

def main ( argv ):
    print '\nUser & Password Storage Program in Linux for forensic detection v.01\n'
    if raw_input ( 'The file ' + sys . argv [ 1 ] + ' will be erased or overwrite if it exists .\nDo you wish to continue (Y/n): ' ) not in ( 'Y' , 'y' ) :
        sys . exit ( '\nChanges were not recorded\n' )
    user_name = raw_input ( 'Please Enter a User Name: ' )
    password = hashlib . sha224 ( getpass . getpass ( 'Please Enter a Password:' )). hexdigest ()
    # Passwords which are hashed
    try :
        file_conn = open ( sys . argv [ 1 ], 'w' )
        file_conn . write ( user_name + '\n' )
        file_conn . write ( password + '\n' )
        file_conn . close ()
    except :
        sys . exit ( 'There was a problem writing the passwords to file!' )

if __name__ == "__main__" :
    main ( sys . argv [ 1 :])
```

### 输出

密码以十六进制格式存储在 `pass_db.txt` 中，如下截图所示。文本文件被保存以供计算取证进一步使用。

![Image](img/Image00031.jpg)

# Python 取证 - 入侵指标

入侵指标（IOC）被定义为"取证数据的片段，包括系统日志条目或文件中发现的数据，用于识别系统或网络上的潜在恶意活动。"

通过监控 IOC，组织可以检测攻击并迅速采取行动，防止此类漏洞发生，或在早期阶段阻止攻击以限制损害。

有一些用例允许查询取证工件，例如：

* 通过 MD5 查找特定文件
* 搜索实际存储在内存中的特定实体
* 存储在 Windows 注册表中的特定条目或一组条目

以上所有组合在搜索工件时提供了更好的结果。如上所述，Windows 注册表为生成和维护 IOC 提供了完美的平台，这直接有助于计算取证。

## 方法论

* 在文件系统中查找位置，特别是现在进入 Windows 注册表。
* 搜索由取证工具设计的一组工件。
* 查找任何不利活动的迹象。

## 调查生命周期

调查生命周期遵循 IOC，并在注册表中搜索特定条目。

* `第一阶段：初始证据` — 在主机或网络上检测到入侵证据。调查人员将调查并确定确切的解决方案，这是一个具体的取证指标。
* `第二阶段：为主机和网络创建 IOC` — 根据收集的数据，创建 IOC，这在 Windows 注册表中很容易实现。OpenIOC 的灵活性为如何构建指标提供了无限数量的排列组合。
* `第三阶段：在企业中部署 IOC` — 一旦创建了指定的 IOC，调查人员将通过 Windows 注册表中的 API 部署这些技术。
* `第四阶段：识别嫌疑人` — IOC 的部署有助于以正常方式识别嫌疑人。甚至额外的系统也会被识别。
* `第五阶段：收集和分析证据` — 针对嫌疑人的证据被收集并相应分析。
* `第六阶段：完善和创建新的 IOC` — 调查团队可以根据他们在企业中找到的证据和数据以及额外的情报创建新的 IOC，并继续完善他们的周期。

下图显示了调查生命周期的各个阶段：

![Image](img/Image00032.jpg)

# Python 取证 - 云的实施

`云计算` 可以定义为一组通过 Internet 提供给用户的托管服务。它使组织能够像使用实用程序一样消费甚至计算资源，包括虚拟机（VM）、存储或应用程序。

使用 Python 编程语言构建应用程序的最重要优势之一是它包括将应用程序虚拟部署到任何平台的能力，包括 `云`。这意味着 Python 可以在云服务器上执行，也可以在台式机、平板电脑或智能手机等便携设备上启动。

一个有趣的观点是创建具有 `Rainbow tables` 生成的云基础。它有助于集成应用程序的单进程和多进程版本，这需要一些考虑。

## Pi Cloud

Pi Cloud 是云计算平台，它将 Python 编程语言与 Amazon Web Services 的计算能力集成在一起。

![Image](img/Image00033.jpg)

让我们看一下使用 `rainbow tables` 实现 Pi Cloud 的示例。

## Rainbow Tables


 
 `rainbow table`（彩虹表）被定义为针对特定哈希算法，列出所有可能的明文密码排列的表格。

- 彩虹表遵循标准模式，生成一个哈希密码列表。
- 使用文本文件生成密码，其中包含待加密的字符或明文密码。
- 该文件由 `Pi` cloud 使用，调用主函数进行存储。
- 哈希密码的输出结果也存储在文本文件中。

该算法还可用于将密码保存在数据库中，并在云系统中进行备份存储。

以下内置程序在文本文件中创建加密密码列表。

### 示例

```
import os

import random

import hashlib

import string

import enchant #Rainbow tables with enchant

import cloud #importing pi-cloud

 defin randomword ( length ):

return '' . join ( random . choice ( string . lowercase ) for i in range ( length ))

print ( 'Author- Radhika Subramanian' )

def mainroutine ():

engdict = enchant . Dict ( "en_US" )

fileb = open ( "password.txt" , "a+" )

# Capture the values from the text file named password

while True :

randomword0 = randomword ( 6 )

if engdict . check ( randomword0 ) == True :

randomkey0 = randomword0 + str ( random . randint ( 0 , 99 ))

elif engdict . check ( randomword0 ) == False :

englist = engdict . suggest ( randomword0 )

if len ( englist ) > 0 :

randomkey0 = englist [ 0 ]+ str ( random . randint ( 0 , 99 ))

else :

randomkey0 = randomword0 + str ( random . randint ( 0 , 99 ))

randomword3 = randomword ( 5 )

if engdict . check ( randomword3 ) == True :

randomkey3 = randomword3 + str ( random . randint ( 0 , 99 ))

elif engdict . check ( randomword3 ) == False :

englist = engdict . suggest ( randomword3 )

if len ( englist ) > 0 :

randomkey3 = englist [ 0 ]+ str ( random . randint ( 0 , 99 ))

else :

randomkey3 = randomword3 + str ( randomization ( 0 , 99 ))

if 'randomkey0' and 'randomkey3' and 'randomkey1' in Mueller ():

whasher0 = hashlib . new ( "md5" )

whasher0 . update ( randomkey0 )

whasher3 = hashlib . new ( "md5" )

whasher3 . update ( randomkey3 )

whasher1 = hashlib . new ( "md5" )

whasher1 . update ( randomkey1 )

print ( randomkey0 + " + " + str ( whasher0 . hexdigest ())+ "\n" )

print ( randomkey3 + " + " + str ( whasher3 . hexdigest ())+ "\n" )

print ( randomkey1 + " + " + str ( whasher1 . hexdigest ())+ "\n" )

fileb . write ( randomkey0 + " + " + str ( whasher0 . hexdigest ())+ "\n" )

fileb . write ( randomkey3 + " + " + str ( whasher3 . hexdigest ())+ "\n" )

fileb . write ( randomkey1 + " + " + str ( whasher1 . hexdigest ())+ "\n" )

jid = cloud . call ( randomword ) #square(3) evaluated on PiCloud

cloud . result ( jid )

print ( 'Value added to cloud' )

print ( 'Password added' )

mainroutine ()
```

### 输出

此代码将产生以下输出 −

![Image](img/Image00034.jpg)

密码存储在文本文件中，如下图所示。

![Image](img/Image00035.jpg)
