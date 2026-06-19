

# 网络安全的 Python


# 对 *《使用 pytest 进行 Python 测试，第二版》* 的早期赞誉

Brian 带到这些页面的知识和经验，使这本书成为我心中关于 pytest 的权威资源。无论你是新手还是经验丰富的开发者，这本书都将成为你满足所有实际 pytest 需求的一站式商店。

- **Julian Sequeira**
  PyBites 联合创始人

如果你喜欢编程书籍和 Python，这是一个很棒且有趣的方式，可以像专业人士一样学习和掌握测试技能，比你自己摸索要快得多。

- **Sebastián Ramírez**
  FastAPI 和 Typer 的创建者

这是我的 pytest 首选书籍——内容全面、代码示例优秀且易于理解。如果你想编写优秀的测试代码，并精通我认为是目前最好的 Python 测试框架，请研读这本书。

- **Bob Belderbos**
  Python 教练，PyBites 联合创始人

这本书确实是关于 pytest 的优秀资源。在我的 pytest 培训中，当人们向我索要书籍时，我一直在推荐第一版。在阅读第二版时，我有时会想：“我希望 pytest 的官方文档也能把这个主题解释得这么好。”

- **Florian Bruhin**
  Bruhin Software 创始人

![](img/8ce8a0431205b984d8bf8f61752c8633_3_0.png)


## 致谢

首先，我要感谢我的妻子和挚友米歇尔。真希望你能看看我写作的房间。显示器、键盘和录音设备大致整齐地摆放在一张复古橡木书桌上。书桌旁，有一个古董写字台，用来收纳文件、备用线缆和日益增多的麦克风收藏。我身后，是一个玻璃门书柜，里面摆放着科技与科幻书籍、复古太空玩具和杂耍球。面前，是一面覆盖着织物的墙壁，用来减弱声音回声（搭配复古画框、古怪海报和旧医学插图，看起来棒极了）。我热爱在这里写作，不仅因为它很棒、能反映我的个性，更因为这是我和米歇尔共同创造的空间。我们一直是一个团队，她对我那些疯狂的想法——写博客、开一两个播客、写一本pytest书，以及现在重写同一本书——给予了难以置信的支持。她帮我挤出时间写作、研究和录音。没有她，我真的、真的做不到。

我还有两个非常棒、充满好奇心且才华横溢的女儿，加布里埃拉和索菲亚，她们是我最忠实的粉丝。她们会告诉任何谈论编程的人，应该听听我的播客；告诉任何对Python感兴趣的人，应该通过阅读我的书来学习如何更好地测试代码。

还有太多太多的人需要感谢。

我的编辑，凯瑟琳·德沃夏克。她在两个版本中都给予了巨大的帮助。因为她的参与，我成为了一个更好的作者和更好的老师。她在第一版中提供了极大的帮助。在第二版中，我希望这本书的复杂度能平滑递进。我们为此重新调整了多次顺序，这并不容易。在她的帮助下，我认为我们通过这本书讲述了一个精彩的故事。

感谢戴夫·兰金、塔米·科伦以及《实用书架》的其他成员，感谢他们维护了如此出色的出版公司。

技术审校人员在建议第二版的修正和更新方面发挥了重要作用。感谢鲍勃·贝尔德博斯、奥利弗·贝斯特瓦尔特、弗洛里安·布鲁因、弗洛里斯·布鲁伊诺格、保罗·埃弗里特、马特·哈里森、迈克尔·肯尼迪、马特·莱曼、凯利·帕雷德斯、拉斐尔·皮尔齐纳、塞巴斯蒂安·拉米雷斯、朱利安·塞奎拉、安东尼·索蒂尔和肖恩·蒂伯。名单上的许多人也是pytest核心开发者和/或优秀pytest插件的维护者。审校人员的建议、方向和技巧确实帮助让这个版本变得很棒。

特别感谢弗洛里安·布鲁因。在pytest 7发布和2021年假期期间，他还抽出时间像用细齿梳一样仔细审阅了第二版。如果书中还有错误，那可能是因为我在所有应该听从弗洛里安建议的地方没有听从。

特别感谢马特·哈里森，不仅因为他审阅了这个版本，还因为他安排了我第一次面对面的pytest培训。这让我迷上了教学。面对面教授他人是一种美妙的体验。第二版深受我内心新发现的小声音的影响：“如果有人真的和你面对面坐在这里，你真的会教他这个吗？”如果不会，我就把它删掉。如果当时不会，我就把它移到书的后面。

感谢整个pytest-dev团队，感谢他们创造了如此酷的测试工具，并多年来回答我的pytest问题。即使在撰写本版期间，我也向团队中的许多人发送了许多快速邮件以澄清我的理解。他们对这本书一直很支持。对此，我深表感激。特别感谢霍尔格·克雷克最初创建了pytest，以及弗洛里安·布鲁因、兰·贝尼塔、布鲁诺·奥利维拉、罗尼·普凡施密特、安东尼·索蒂尔等许多人，感谢他们让pytest得以延续，并保持pytest贡献者环境的健康发展。

Python和pytest是令人惊叹的社区，我很自豪能成为其中一员。对于我在让软件开发者学会爱上测试这一目标上所收到的所有鼓励和帮助，我感到谦卑和深深的感激。

保罗·埃弗里特告诉我，第一版改变了他对测试的态度，从“应该做的事”变成了“享受做的事”。他甚至称之为“测试的乐趣”。我希望第二版能不负第一版。我希望你在测试中找到乐趣。

**布莱恩·奥肯**
2022年2月

## 前言

Python的使用不仅在软件开发领域，而且在数据科学、机器学习、数据分析、研究科学、金融以及几乎所有其他行业都在增长。Python在许多关键领域的增长，也带来了对正确、有效和高效地实施软件测试以确保程序正确运行并产生正确结果的需求。此外，越来越多的软件项目正在拥抱持续集成，并包含一个自动化测试阶段。探索性手动测试仍有其一席之地——但对日益复杂的项目进行全面手动测试是不可行的。团队需要能够信任持续集成服务器运行的测试，以判断他们是否可以信任自己的软件并发布它。

pytest应运而生。pytest是一个强大的Python测试工具，可用于所有类型和级别的软件测试。pytest可供开发团队、质量保证团队、独立测试小组以及实践测试驱动开发的个人使用，适用于商业和开源项目。事实上，互联网上的许多项目已经从unittest或nose切换到了pytest，包括Mozilla和Dropbox。为什么？因为pytest提供了强大的功能，如断言重写、第三方插件模型，以及一个强大而简单的fixture模型，这是其他任何测试框架都无法比拟的。

## 为什么选择pytest？

pytest是一个软件测试框架，这意味着pytest是一个命令行工具，可以自动找到你编写的测试，运行测试，并报告结果。它有一个丰富的库，你可以在测试中使用，以帮助你更有效地进行测试。它可以通过编写插件或安装第三方插件来扩展。并且它能轻松地与持续集成和Web自动化等其他工具集成。

以下是pytest在众多测试框架中脱颖而出的几个原因：

- 在pytest中编写简单测试很简单。
- 编写复杂测试仍然很简单。
- 测试易于阅读。
- 测试易于阅读。（太重要了，所以列了两次。）
- 你可以在几秒钟内开始使用。
- 在测试中使用`assert`进行验证，而不是像`self.assertEqual()`或`self.assertLessThan()`这样的东西。只需`assert`。
- 你可以使用pytest来运行为unittest或nose编写的测试。

pytest正由一个充满热情且不断壮大的社区积极开发和维护。它具有极强的可扩展性和灵活性，可以轻松融入你的工作流程。而且因为它与你的Python版本分开安装，你可以在多个Python版本上使用相同版本的pytest。

## 在测试示例应用中学习pytest

在本书中，你将通过为一个示例项目编写测试来学习pytest。我希望这个项目具有许多与你读完本书后将要测试的应用程序相同的特征。

这个示例应用叫做Cards。Cards是一个最小化的任务跟踪应用程序，具有命令行用户界面。它与许多其他类型的应用程序有足够的共同点，我希望你能轻松地看到，在针对Cards开发测试时学到的测试概念如何适用于你当前和未来的项目。

Cards有一个命令行界面（CLI）。CLI通过应用程序编程接口（API）与其余代码交互。API是你将进行大部分测试的接口。API与数据库控制层交互，而数据库控制层又与文档数据库TinyDB交互。

这不是最复杂的任务管理应用程序，但它足够复杂，可以用来探索测试。

## 本书的组织结构

本书分为三个部分。在第一部分“主要力量”中，你将安装pytest，并开始使用Cards项目探索其主要功能。你将学习如何在命令行上运行简单的测试函数。然后，你将使用pytest fixtures将设置和拆卸代码从测试函数中移出。你将学习如何使用pytest的许多内置用于处理常见测试问题的夹具，例如临时目录。你还将学习如何通过参数化将一个测试转化为多个测试用例。最后，你将学习如何使用标记来运行测试子集。

在第二部分“项目实战”（第97页）中，你将探讨测试项目中的一些实际问题，并进一步探索pytest的强大功能。你将从探索简单的测试策略流程开始，并将其应用于Cards项目。你将查看配置文件以及测试项目中涉及的所有其他非测试文件。你将使用覆盖率分析来查看我们在Cards测试方面的不足之处，并使用模拟来帮助测试用户界面并填补一些覆盖率空白。实际上，所有测试都涉及对代码和测试的调试，因此你将了解pytest的一些出色功能，以帮助我们调试测试失败。许多项目都利用持续集成（CI）。Tox是一个流行的框架，用于模拟本地CI系统。你将了解如何将pytest与tox和托管CI系统一起使用。第二部分还包括对Python搜索路径的探讨。Cards项目是一个可安装的Python包；然而，并非所有测试项目都涉及已安装的包。第二部分的这一章探讨了如何告诉pytest查找你的源代码。

在第三部分“助推火箭”（第195页）中，你将把你的测试提升到一个新的水平。你将学习如何使用第三方插件来扩展pytest的功能，并学习如何构建自己的插件。你还将学习基于第一部分所学内容的高级参数化技术。

## 你需要知道什么

**Python**
本书假设你对Python相当熟悉。你不需要了解很多Python——示例没有做任何超级奇怪或花哨的事情——但本书不会详细解释Python。

**pip**
你应该使用pip来安装pytest和pytest插件。如果你想复习一下pip，请查看附录2“pip”（第237页）。

**命令行**
我使用Mac笔记本电脑上的zsh编写了本书并捕获了示例输出。然而，我在zsh中使用的唯一命令是`cd`（用于进入特定目录）和`pytest`。由于`cd`存在于Windows cmd.exe和我所知的所有Unix shell中，因此所有示例应该都可以在你选择的任何类似终端的应用程序上运行。

就是这样，真的。你不需要成为编程专家就可以开始使用pytest编写自动化软件测试。

## 为什么是第二版？

自本书第一版于2017年出版以来，Python和pytest都发生了变化。pytest的更新现在已反映在本书中：

- 新的内置夹具
- 新的标志
- 新增了包作用域夹具

Python的更新也反映在本书中：

- 采用f-string和pathlib
- 新增了数据类

此外，自第一版出版以来，我教过很多人pytest，我认为我学会了如何成为一名更好的教师。第二版不仅扩展了第一版涵盖的内容——从7章扩展到了16章！——而且我认为它以更循序渐进、更易于消化的方式呈现了材料。

那么所有这些新章节里有什么呢？

- *关于参数化、标记、覆盖率、模拟、tox和持续集成以及第三方插件的更多内容*。所有这些主题在第一版中都有涉及，但在本版中我扩展了这些内容。我将参数化的讨论单独成章，并增加了高级参数化技术的讨论。我更深入地探讨了标记，并包含了一个如何将数据从标记传递到夹具的示例（这非常酷）。我还带你更深入地了解测试覆盖率、模拟和CI，以及使用和构建你自己的插件来扩展pytest的功能。
- *关于测试策略的讨论*。第一版的反馈是，本书在如何使用pytest的机制方面很棒，但“我该写什么测试？”的信息有点缺乏。新的第7章“策略”（第99页）朝着编写什么测试的正确方向迈出了一步。对测试策略的完整论述本身将是一本书；然而，本章将让你入门。
- *关于Python搜索路径的信息*。许多读者联系我，询问如何让他们的测试看到他们的测试代码，而第一版没有涵盖这一点。本书中的项目Cards没有这个问题，因为它是一个已安装的Python包。然而，许多用户项目是应用程序、脚本或许多其他不是已安装包的东西。本章专门探讨了这个问题并提供了一些解决方案。

我将关于调试测试失败的信息整合到了单独的一章中。在上一版中，这些信息分散在整本书中。我希望当你面临截止日期和失败的测试套件时，将这些信息整合到一章中将帮助你快速找到答案并缓解一些压力。

最后，示例项目发生了变化。第一版使用了一个名为Tasks的项目来说明如何使用pytest。现在它叫Cards。原因如下：

- 它更容易说出口。（试试看。说三次“tasks”，然后说三次“cards”。对吧？）
- 新项目本身有所不同，因为它使用Typer而不是Click来实现命令行功能。Typer代码更容易阅读。
- 该项目还使用Rich来格式化输出。第一版编写时，Rich还不存在（Typer也不存在）。

代码示例也得到了简化。第一版代码示例的目录结构遵循了项目中可能的测试目录的演进过程，其中大部分项目被移除了。说真的，我认为当时对我来说是有道理的。在本版中，有一个项目位于自己的目录`cards_proj`中，没有测试。然后，每章都有测试代码（如果适用），这些代码要么作用于这一个项目，要么作用于一些本地代码。相信我，我认为你会同意现在更容易跟上了。

## 示例代码和在线资源

本书中的示例是使用Python 3.7+（包括3.10）和pytest 6.2及7.0编写和测试的。如果你在阅读本书时使用的是更高版本的pytest，并想知道本书是否仍然适用，那么很可能适用。本书的某些部分依赖于pytest 7的功能。然而，由于pytest 7非常新，我在必要时注明了与pytest 6.2的差异。我与许多pytest核心贡献者合作，以确保本书的内容也适用于未来的pytest版本。在pythontest.com¹和pragprog.com²上还设置了勘误表页面，

1. https://pythontest.com/pytest-book
2. https://pragprog.com/titles/bopytest2

其中注明了你需要了解的关于pytest和本书未来版本的任何更新。

Cards项目以及本书中显示的所有测试的源代码，可通过书籍网页上的链接获取。³你不需要下载源代码来理解测试代码；测试代码在示例中以可用的形式呈现。但是，要跟随Cards项目，或将测试示例调整为测试你自己的项目（这对你更有利！），你必须访问书籍网页下载该项目。

要了解更多关于Python软件测试的信息，你也可以查看pythontest.com⁴和testandcode.com，⁵这是我运营的一个讨论该主题的博客和播客。

我编程已有数十年，没有什么比pytest更让我爱上编写测试代码了。我希望你从本书中学到很多东西，并希望你最终能像我一样爱上测试代码。

3. https://pragprog.com/titles/bopytest2/source_code
4. https://pythontest.com
5. https://testandcode.com

## 第一部分

## 核心力量

## 第1章

## pytest 入门

这是一个测试：

```
ch1/test_one.py
def test_passing():
    assert (1, 2, 3) == (1, 2, 3)
```

这看起来很简单。确实如此。但其中仍有许多细节。函数 `test_passing()` 会被 pytest 识别为一个测试函数，因为它以 `test_` 开头，并且位于一个以 `test_` 开头的文件中。当测试运行时，`assert` 语句将决定测试是通过还是失败。`assert` 是 Python 的一个内置关键字，其行为是：如果 `assert` 后的表达式为假，则会引发一个 `AssertionError` 异常。测试中引发的任何未捕获的异常都会导致测试失败。虽然任何类型的未捕获异常都可能导致测试失败，但传统上我们使用 `assert` 的 `AssertionError` 来确定测试的通过/失败。

我们稍后会深入探讨所有这些细节。首先，我想向你展示在命令行上运行测试是什么样子的。为了运行这个测试，我们需要安装 pytest。那么我们现在就来安装吧。

## 安装 pytest

pytest 的总部是 https://pytest.org。那是官方文档。但它通过 PyPI（Python 包索引）分发，地址是 https://pypi.org/project/pytest。

与其他通过 PyPI 分发的 Python 包一样，使用 `pip` 将 pytest 安装到你用于测试的虚拟环境中：

```
$ python3 -m venv venv
$ source venv/bin/activate
(venv) $ pip install pytest
```

命令提示符前添加的 `(venv)` 让你知道你正在使用一个虚拟环境。在本书其余部分的示例中，我们将始终使用虚拟环境。但是，为了节省页面上的一些杂乱，`(venv)` 已被移除。我们还将始终使用 `python3`，但会将其简写为 `python`。

如果你不熟悉 `venv` 或 `pip`，我会为你提供帮助。请查看 [附录 1，虚拟环境，第 235 页](#) 和 [附录 2，pip，第 237 页](#)。

> ### Windows 系统怎么办？

`venv` 和 `pip` 的示例应该适用于许多 POSIX 系统，例如 Linux 和 macOS，以及许多版本的 Python，包括 Python 3.7 及更高版本。

请注意，`source venv/bin/activate` 这一行在 Windows 上不起作用。对于 `cmd.exe`，请改用 `venv\Scripts\activate.bat`：

```
C:\> python -m venv venv
C:\> venv\Scripts\activate.bat
C:\> pip install pytest
```

对于 PowerShell，请改用 `venv\Scripts\Activate.ps1`：

```
PS C:\> python -m venv venv
PS C:\> venv\Scripts\Activate.ps1
PS C:\> pip install pytest
```

> ### virtualenv 怎么办？

在某些 Linux 发行版中，你需要使用 `virtualenv`。有些人也出于各种原因更喜欢 `virtualenv`：

```
$ python3 -m pip install virtualenv
$ python3 -m virtualenv venv
$ source venv/bin/activate
(venv) $ pip install pytest
```

## 运行 pytest

安装了 pytest 后，我们就可以运行 `test_passing()` 了。运行时的样子如下：

```
$ cd /path/to/code/ch1
$ pytest test_one.py
============================= test session starts =============================
collected 1 item

test_one.py .                                                        [100%]

============================== 1 passed in 0.01s ===============================
```

`test_one.py` 后面的点表示一个测试已运行并通过。`[100%]` 是一个百分比指示器，显示到目前为止测试套件完成了多少。因为测试会话中只有一个测试，所以一个测试等于 100% 的测试。如果你需要更多信息，可以使用 `-v` 或 `--verbose`：

```
$ pytest -v test_one.py
============================= test session starts =============================
collected 1 item

test_one.py::test_passing PASSED                                          [100%]

============================== 1 passed in 0.00 seconds ===============================
```

如果你有一个彩色终端，`PASSED` 和底部的行会显示为绿色。这很棒。

这是一个失败的测试：

```
ch1/test_two.py
def test_failing():
    assert (1, 2, 3) == (3, 2, 1)
```

pytest 向你展示测试失败的方式是开发者喜爱 pytest 的众多原因之一。让我们看看这个失败：

```
$ pytest test_two.py
============================= test session starts =============================
collected 1 item

test_two.py F                                                       [100%]

=================================== FAILURES ===================================
_________________________________ test_failing _________________________________

def test_failing():
>       assert (1, 2, 3) == (3, 2, 1)
E       assert (1, 2, 3) == (3, 2, 1)
E         At index 0 diff: 1 != 3
E         Use -v to get the full diff

test_two.py:2: AssertionError
============================= short test summary info =============================
FAILED test_two.py::test_failing - assert (1, 2, 3) == (3, 2, 1)
============================== 1 failed in 0.03s ================================
```

酷。失败的测试 `test_failing` 有自己单独的部分来向我们展示它失败的原因。pytest 准确地告诉我们第一个失败是什么：索引 0 不匹配。如果你有一个彩色终端，大部分内容会显示为红色，使其非常突出。这个额外的部分准确地显示了测试失败的位置以及一些周围的代码，称为回溯。

这已经包含了很多信息，但有一行写着 `Use -v to get the full diff`。让我们这样做：

```
$ pytest -v test_two.py
============================= test session starts =============================
collected 1 item
test_two.py::test_failing FAILED                                [100%]

================================= FAILURES ==================================
_____________________________ test_failing _______________________________

def test_failing():
>       assert (1, 2, 3) == (3, 2, 1)
E       assert (1, 2, 3) == (3, 2, 1)
E         At index 0 diff: 1 != 3
E         Full diff:
E         - (3, 2, 1)
E         ? ^     ^
E         + (1, 2, 3)
E         ? ^     ^

test_two.py:2: AssertionError
=========================== short test summary info ============================
FAILED test_two.py::test_failing - assert (1, 2, 3) == (3, 2, 1)
============================= 1 failed in 0.03s =============================
```

哇。pytest 添加了小插入符号（`^`）来向我们准确展示不同之处。

到目前为止，我们已经使用命令 `pytest test_one.py` 和 `pytest test_two.py` 运行了 pytest，所以我们知道可以给 pytest 一个文件名，它将运行该文件中的测试。让我们再尝试几种方式运行它。

要运行 pytest，你可以选择指定文件和目录。如果你没有指定任何文件或目录，pytest 将在当前工作目录和子目录中查找测试。它查找以 `test_` 开头或以 `_test` 结尾的 `.py` 文件。从 `ch1` 目录中，如果你不带任何命令运行 pytest，你将运行两个文件的测试：

```
$ pytest --tb=no
============================= test session starts =============================
collected 2 items
test_one.py .                                                    [ 50%]
test_two.py F                                                    [100%]

=========================== short test summary info ============================
FAILED test_two.py::test_failing - assert (1, 2, 3) == (3, 2, 1)
============================= 1 failed, 1 passed in 0.03s =============================
```

我还使用了 `--tb=no` 标志来关闭回溯，因为我们现在并不真正需要完整的输出。我们将在本书中使用各种标志。

我们也可以通过指定它们或列出目录名称来运行同一组测试：

```
$ pytest --tb=no test_one.py test_two.py
============================= test session starts =============================
collected 2 items

test_one.py .                                                        [ 50%]
test_two.py F                                                        [100%]

============================= short test summary info =============================
FAILED test_two.py::test_failing - assert (1, 2, 3) == (3, 2, 1)
============================= 1 failed, 1 passed in 0.03s =============================
```

```
$ cd ..
$ pytest --tb=no ch1
============================= test session starts =============================
collected 2 items

ch1/test_one.py .                                                    [ 50%]
ch1/test_two.py F                                                    [100%]

============================= short test summary info =============================
FAILED ch1/test_two.py::test_failing - assert (1, 2, 3) == (3...
============================= 1 failed, 1 passed in 0.04s =============================
```

我们还可以通过在文件名后添加 `:test_name` 来指定测试文件中的特定测试函数来运行：

```
$ pytest -v ch1/test_one.py::test_passing
============================= test session starts =============================
collected 1 item

ch1/test_one.py::test_passing PASSED                                [100%]

============================= 1 passed in 0.00s =============================
```

## 测试发现

pytest 执行过程中，pytest 去查找要运行哪些测试的部分称为 *测试发现*。pytest 能够找到我们想要运行的所有测试，是因为我们按照 pytest 的命名约定为它们命名了。

在没有参数的情况下，pytest 会查看当前目录和所有子目录以查找测试文件，并运行它找到的测试代码。如果你给 pytest 一个文件名、一个目录名或这些的列表，它会在那里查找，而不是在当前目录。命令行上列出的每个目录都会被检查测试代码，以及任何子目录。

以下是命名约定的简要概述，以确保你的测试代码能被 pytest 发现：

- 测试文件应命名为 `test_<something>.py` 或 `<something>_test.py`。
- 测试方法和函数应命名为 `test_<something>`。
- 测试类应命名为 `Test<Something>`。

## 测试结果

到目前为止，我们已经看到了一个通过的测试和一个失败的测试。然而，通过和失败并不是唯一可能的结果。

以下是测试可能的结果：

- PASSED (.)—测试成功运行。
- FAILED (F)—测试未成功运行。
- SKIPPED (s)—测试被跳过。你可以通过使用 `@pytest.mark.skip()` 或 `@pytest.mark.skipif()` 装饰器来告诉 pytest 跳过一个测试，这将在第74页的“使用 pytest.mark.skip 跳过测试”中讨论。
- XFAIL (x)—测试本不应通过，但它运行并失败了。你可以通过使用 `@pytest.mark.xfail()` 装饰器来告诉 pytest 一个测试预期会失败，这将在第77页的“使用 pytest.mark.xfail 期望测试失败”中讨论。
- XPASS (X)—测试被标记为 xfail，但它运行并通过了。
- ERROR (E)—在 fixture 或 hook 函数的执行过程中发生了异常，而不是在测试函数的执行过程中。Fixture 在第31页的第3章“pytest Fixtures”中讨论，hook 函数在第205页的第15章“构建插件”中讨论。

## 复习

恭喜！到目前为止，你在本章中已经完成了相当多的内容，并且正以良好的节奏快速掌握 pytest。以下是本章涵盖内容的快速回顾：

- pytest 通过以下步骤安装到虚拟环境中：
    - `python -m venv venv`
    - `source venv/bin/activate`（或在 Windows 上使用 `venv\Scripts\activate.bat`/`venv\Scripts\Activate.ps1`）
    - `pip install pytest`
- pytest 可以通过几种不同的方式运行：
    - `pytest`：不带参数时，pytest 会在当前目录和子目录中搜索测试。
    - `pytest <filename>`：运行一个文件中的测试。
    - `pytest <filename> <filename> ...`：运行多个指定文件中的测试。
    - `pytest <dirname>`：从一个特定目录（或多个目录）开始，递归搜索测试。
- 测试发现指的是 pytest 如何找到你的测试代码，这取决于命名规则：
    - 测试文件应命名为 `test_<something>.py` 或 `<something>_test.py`。
    - 测试方法和函数应命名为 `test_<something>`。
    - 测试类应命名为 `Test<Something>`。
- 测试函数可能的结果包括：PASSED (.)、FAILED (F)、SKIPPED (s)、XFAIL (x)、XPASS (X) 和 ERROR (E)。
- `-v` 或 `--verbose` 命令行标志用于显示更详细的输出。
- `--tb=no` 命令行标志用于关闭回溯信息。

## 练习

本章以及本书的其余部分都设计为你可以自己动手实践。完成章末的练习可以帮助巩固你的学习。它们应该只需要几分钟时间。

以下练习旨在：

- 让你熟悉虚拟环境，
- 确保你能安装 pytest，以及
- 让你编写一些测试文件并使用不同类型的 assert 语句。

pytest 允许你快速编写新的小测试。通过自己编写一些测试来亲身体验这有多快，应该会很有趣。实际上，测试应该很有趣。现在开始学习如何玩转测试代码，将帮助你避免将来对编写测试产生恐惧。

另外，你现在真的需要了解在安装或运行 pytest 时遇到的任何麻烦，否则本书的其余部分肯定会变得不那么有趣。

1. 使用 `python -m virtualenv` 或 `python -m venv` 创建一个新的虚拟环境。即使你知道你当前的项目不需要虚拟环境，也请迁就我一下，学习足够多的知识来创建一个，以便尝试本书中的内容。我曾经很长一段时间都抵制使用它们，但现在我一直都在用。如果你遇到任何困难，请阅读第235页的附录1“虚拟环境”。
2. 练习几次激活和停用你的虚拟环境。
    - `$ source venv/bin/activate`
    - `$ deactivate`
    在 Windows 上：
    - `C:>venv\scripts\activate.bat`（或在 PowerShell 中使用 `C:>venv\scripts\Activate.ps1`）
    - `C:>deactivate`
3. 在你的新虚拟环境中安装 pytest。如果你遇到任何问题，请参阅第237页的附录2“pip”。即使你认为你已经安装了 pytest，你也需要将其安装到你刚刚创建的虚拟环境中。
4. 创建几个测试文件。你可以使用我们在本章中使用的文件，或者自己创建。练习对这些文件运行 pytest。
5. 更改 assert 语句。不要只使用 `assert something == something_else`；尝试类似这样的：
    - `assert 1 in [2, 3, 4]`
    - `assert a < b`
    - `assert 'fizz' not in 'fizzbuzz'`

## 下一步

在本章中，我们了解了从哪里获取 pytest、如何安装它以及运行它的各种方式。然而，我们没有讨论测试函数的内容。在下一章中，我们将学习编写测试函数，以及将测试分组到类、模块和目录中。

# 第2章

## 编写测试函数

在上一章中，你让 pytest 运行起来，并了解了如何针对文件和目录运行它。在本章中，你将学习如何在测试 Python 包的上下文中编写测试函数。如果你使用 pytest 测试 Python 包以外的内容，本章的大部分内容仍然适用。

我们将为一个名为 Cards 的简单任务跟踪命令行应用程序编写测试。我们将了解如何在测试中使用 assert、测试如何处理意外异常，以及如何测试预期的异常。

最终，我们将有大量的测试。因此，我们将了解如何将测试组织成类、模块和目录。

## 安装示例应用程序

我们编写的测试代码需要能够运行应用程序代码。“应用程序代码”是我们正在验证的代码，它有许多名称。你可能会听到它被称为生产代码、应用程序、被测代码（CUT）、被测系统（SUT）、被测设备（DUT）等等。在本书中，如果有必要区分代码和测试代码，我们将使用“应用程序代码”这个术语。

“测试代码”是我们为了测试应用程序代码而编写的代码。讽刺的是，“测试代码”相当明确，除了“测试代码”之外没有太多其他名称。

在我们的案例中，Cards 项目就是应用程序代码。它是一个可安装的 Python 包，我们需要安装它来进行测试。安装它也将允许我们在命令行上使用 Cards 项目。如果你测试的代码不是可安装的 Python 包，你将不得不使用其他方式让你的测试看到你的代码。（一些替代方案在第165页的第12章“测试脚本和应用程序”中讨论。）

如果你还没有这样做，你可以从本书的网页¹下载该项目的源代码副本。将代码下载并解压到你计算机上一个方便且以后容易找到的位置。在本书的其余部分中，我将把这个位置称为 `/path/to/code`。Cards 项目位于 `/path/to/code/cards_project`，本章的测试位于 `/path/to/code/ch2`。

你可以使用与上一章相同的虚拟环境，为每一章创建新环境，或者为整本书创建一个环境。让我们在 `/path/to/code/` 级别创建一个，并一直使用它，直到我们需要使用其他环境：

```
$ cd /path/to/code
$ python -m venv venv
$ source venv/bin/activate
```

现在，激活虚拟环境后，安装本地的 `cards_proj` 应用程序。`./cards_proj/` 前面的 `./` 告诉 pip 在本地目录中查找，而不是尝试从 PyPI 安装。

```
(venv) $ pip install ./cards_proj/
Processing ./cards_proj
...
Successfully built cards
Installing collected packages: cards
Successfully installed cards
```

同时，让我们确保 pytest 也已安装：

```
(venv) $ pip install pytest
```

对于每个新的虚拟环境，我们都必须安装所需的一切，包括 pytest。

在本书的其余部分中，即使我将在虚拟环境中工作，我也只会显示 `$` 作为命令提示符，而不是 `(venv) $`，仅仅是为了节省水平空间和减少视觉干扰。

让我们运行 `cards` 并稍微玩一下：

```
$ cards add do something --owner Brian
$ cards add do something else
$ cards
ID    state    owner    summary
---------------------------------
1     todo     Brian    do something
2     todo              do something else
```

¹ https://pragprog.com/titles/bopytest2/source_code

## 编写知识构建测试

Cards 源代码分为三层：CLI、API 和 DB。CLI 处理与用户的交互。CLI 调用 API，API 处理应用程序的大部分逻辑。API 调用 DB 层（数据库）来保存和检索应用程序数据。我们将在[考虑软件架构，第 101 页](https://example.com)中更详细地了解 Cards 的结构。

有一个数据结构用于在 CLI 和 API 之间传递信息，这是一个名为 Card 的数据类：

```
cards_proj/src/cards/api.py
@dataclass
class Card:
    summary: str = None
    owner: str = None
    state: str = "todo"
    id: int = field(default=None, compare=False)

    @classmethod
    def from_dict(cls, d):
        return Card(**d)

    def to_dict(self):
        return asdict(self)
```

数据类是在 Python 3.7 版本中添加的，² 但对某些人来说可能仍然很新。Card 结构有三个字符串字段：summary、owner 和 state，以及一个整数字段：id。summary、owner 和 id 字段默认为 None。state 字段默认为 "todo"。id 字段还使用了 field 方法来设置 compare=False，这应该告诉代码在比较两个 Card 对象是否相等时，不要使用 id 字段。我们肯定会测试这一点，以及其他方面。为了方便和清晰，还添加了两个其他方法：from_dict 和 to_dict，因为 Card(**d) 或 dataclasses.asdict() 不太容易阅读。

当面对一个新的数据结构时，编写一些快速测试通常很有帮助，这样你就能理解数据结构是如何工作的。所以，让我们从一些测试开始，验证我们对这个东西应该如何工作的理解：

```
ch2/test_card.py
from cards import Card

def test_field_access():
    c = Card("something", "brian", "todo", 123)
    assert c.summary == "something"
    assert c.owner == "brian"
    assert c.state == "todo"
    assert c.id == 123

def test_defaults():
    c = Card()
    assert c.summary is None
    assert c.owner is None
    assert c.state == "todo"
    assert c.id is None

def test_equality():
    c1 = Card("something", "brian", "todo", 123)
    c2 = Card("something", "brian", "todo", 123)
    assert c1 == c2

def test_equality_with_diff_ids():
    c1 = Card("something", "brian", "todo", 123)
    c2 = Card("something", "brian", "todo", 4567)
    assert c1 == c2

def test_inequality():
    c1 = Card("something", "brian", "todo", 123)
    c2 = Card("completely different", "okken", "done", 123)
    assert c1 != c2

def test_from_dict():
    c1 = Card("something", "brian", "todo", 123)
    c2_dict = {
        "summary": "something",
        "owner": "brian",
        "state": "todo",
        "id": 123,
    }
    c2 = Card.from_dict(c2_dict)
    assert c1 == c2

def test_to_dict():
    c1 = Card("something", "brian", "todo", 123)
    c2 = c1.to_dict()
    c2_expected = {
        "summary": "something",
        "owner": "brian",
        "state": "todo",
        "id": 123,
    }
    assert c2 == c2_expected
```

² https://docs.python.org/3/library/dataclasses.html

快速运行一下测试：

```
$ cd /path/to/code/ch2
$ pytest test_card.py
========================= test session starts ==========================
collected 7 items

test_card.py .......

========================= 7 passed in 0.04s ============================
```

我们本可以从一个测试开始。然而，我想展示的是，我们可以多么快速和简洁地编写一堆测试。这些测试旨在演示如何使用数据结构。它们不是详尽的测试；它们不寻找边界情况、失败情况，也不寻找使数据结构崩溃的方法。我没有尝试传入乱码、负数作为 ID 或巨大的字符串。这不是这组测试的重点。

这些测试的重点是检查我对结构如何工作的理解，并可能为其他人甚至未来的我记录这些知识。这种检查我自己理解的方式，以及真正将测试作为与应用程序代码一起玩耍的小游乐场，是非常强大的，我认为如果更多人从这种心态开始，他们会更喜欢测试。

还要注意，所有这些测试都使用普通的 assert 语句。接下来让我们看看它们。

## 使用 assert 语句

当你编写测试函数时，普通的 Python assert 语句是你传达测试失败的主要工具。在 pytest 中，这种简单性非常出色。这是推动许多开发者使用 pytest 而不是其他框架的原因。

如果你使用过任何其他测试框架，你可能见过各种 assert 辅助函数。例如，以下是 unittest 中一些 assert 形式和 assert 辅助函数的列表：

| pytest | unittest |
|---|---|
| assert something | assertTrue(something) |
| assert not something | assertFalse(something) |
| assert a == b | assertEqual(a, b) |
| assert a != b | assertNotEqual(a, b) |
| assert a is None | assertIsNone(a) |
| assert a is not None | assertIsNotNone(a) |
| assert a <= b | assertLessEqual(a, b) |
| ... | ... |

使用 pytest，你可以对任何表达式使用 assert <expression>。如果表达式转换为布尔值后为 False，测试就会失败。

pytest 包含一个名为“assert rewriting”的功能，它拦截 assert 调用并将其替换为可以告诉你更多关于断言失败原因的内容。让我们通过查看一个断言失败来看看这个重写有多有用：

```
ch2/test_card_fail.py

def test_equality_fail():
    c1 = Card("sit there", "brian")
    c2 = Card("do something", "okken")
    assert c1 == c2
```

这个测试会失败，但有趣的是回溯信息：

```
$ pytest test_card_fail.py
============================= test session starts =============================
collected 1 item
test_card_fail.py F                                              [100%]

============================== FAILURES ===============================
___________________________ test_equal_fail ____________________________

def test_equal_fail():
    c1 = Card("sit there", "brian")
    c2 = Card("do something", "okken")
>       assert c1 == c2
E       AssertionError: assert Card(summary='...odo', id=None) ==
E                          Card(summary='...odo', id=None)
E
E         Omitting 1 identical items, use -vv to show
E         Differing attributes:
E         ['summary', 'owner']
E
E         Drill down into differing attribute summary:
E           summary: 'sit there' != 'do something'...
E
E         ...Full output truncated (8 lines hidden),
E         use '-vv' to show
test_card_fail.py:7: AssertionError
========================= short test summary info =========================
FAILED test_card_fail.py::test_equal_fail - AssertionError...
========================= 1 failed in 0.07s =============================
```

信息量很大。对于每个失败的测试，都会显示确切的失败行，并用 > 指向失败。E 行显示了关于 assert 失败的额外信息，帮助你找出问题所在。

我故意在 test_equal_fail() 中放了两个不匹配项，但之前的代码只显示了第一个。让我们按照错误信息中的建议，使用 -vv 标志再试一次：

```
$ pytest -vv test_card_fail.py
============================= test session starts =============================
collected 1 item
test_card_fail.py::test_equal_fail FAILED                      [100%]

============================== FAILURES ===============================
___________________________ test_equal_fail ____________________________

def test_equal_fail():
    c1 = Card("sit there", "brian")
    c2 = Card("do something", "okken")
>       assert c1 == c2
E       AssertionError: assert Card(summary='sit there',
E         owner='brian', state='todo', id=None) ==
```

## 使用 pytest.fail() 和异常进行失败处理

如果存在任何未捕获的异常，测试将会失败。这可能发生在：

-   一个断言语句失败，这将引发一个 AssertionError 异常，
-   测试代码调用了 pytest.fail()，这将引发一个异常，或者
-   任何其他异常被引发。

虽然任何异常都可以导致测试失败，但我更倾向于使用 assert。在少数 assert 不适用的情况下，使用 pytest.fail()。

以下是使用 pytest 的 fail() 函数来显式地使测试失败的一个示例：

```
ch2/test_alt_fail.py
import pytest
from cards import Card

def test_with_fail():
    c1 = Card("sit there", "brian")
    c2 = Card("do something", "okken")
    if c1 != c2:
        pytest.fail("they don't match")
```

输出如下所示：

```
$ pytest test_alt_fail.py
============================= test session starts =============================
collected 1 item

test_alt_fail.py F                                              [100%]

================================= FAILURES =================================
______________________________ test_with_fail _______________________________

def test_with_fail():
    c1 = Card("sit there", "brian")
    c2 = Card("do something", "okken")
    if c1 != c2:
>       pytest.fail("they don't match")
E       Failed: they don't match

test_alt_fail.py:9: Failed
============================== short test summary info ===============================
FAILED test_alt_fail.py::test_with_fail - Failed: they don't match
============================== 1 failed in 0.16s ===============================
```

当调用 pytest.fail() 或直接引发异常时，我们无法获得 pytest 提供的出色的断言重写功能。然而，在某些合理的情况下，使用 pytest.fail() 是合适的，例如在断言辅助函数中。

## 编写断言辅助函数

断言辅助函数是一个用于封装复杂断言检查的函数。举个例子，Cards 数据类被设置为即使两个卡片具有不同的 ID 也会报告相等。如果我们想要进行更严格的检查，我们可以编写一个名为 assert_identical 的辅助函数，如下所示：

```
ch2/test_helper.py
from cards import Card
import pytest

def assert_identical(c1: Card, c2: Card):
    __tracebackhide__ = True
    assert c1 == c2
    if c1.id != c2.id:
        pytest.fail(f"id's don't match. {c1.id} != {c2.id}")

def test_identical():
    c1 = Card("foo", id=123)
    c2 = Card("foo", id=123)
    assert_identical(c1, c2)

def test_identical_fail():
    c1 = Card("foo", id=123)
    c2 = Card("foo", id=456)
    assert_identical(c1, c2)
```

`assert_identical` 函数设置了 `__tracebackhide__ = True`。这是可选的。其效果是失败的测试不会在回溯信息中包含此函数。然后使用普通的 `assert c1 == c2` 来检查除 ID 之外的所有内容是否相等。

最后，检查 ID，如果不相等，则使用 `pytest.fail()` 使测试失败，并附带一个希望是有帮助的消息。

让我们看看运行时的样子：

```
$ pytest test_helper.py
============================= test session starts =============================
collected 2 items
test_helper.py .F                                                       [100%]

================================= FAILURES ==================================
___________________________ test_identical_fail _____________________________

def test_identical_fail():
    c1 = Card("foo", id=123)
    c2 = Card("foo", id=456)
>       assert_identical(c1, c2)
E       Failed: id's don't match. 123 != 456

test_helper.py:18: Failed
============================= short test summary info =============================
FAILED test_helper.py::test_identical_fail - Failed: id's don't match...
============================= 1 failed, 1 passed in 0.15s =============================
```

如果我们没有放入 `__tracebackhide__ = True`，`assert_identical` 代码将会包含在回溯信息中，在这种情况下，这不会增加任何清晰度。我也可以使用 `assert c1.id == c2.id, "id's don't match."` 来达到大致相同的效果，但我想展示一个使用 `pytest.fail()` 的例子。

请注意，断言重写仅应用于 `conftest.py` 文件和测试文件。有关更多详细信息，请参阅 pytest 文档[^4]。

## 测试预期的异常

我们已经了解了任何异常如何导致测试失败。但是，如果你正在测试的代码片段应该引发异常呢？你如何测试这一点？

你使用 `pytest.raises()` 来测试预期的异常。

举个例子，cards API 有一个 `CardsDB` 类，它需要一个路径参数。如果我们不传入路径会发生什么？让我们试试：

```
ch2/test_experiment.py
import cards

def test_no_path_fail():
    cards.CardsDB()
```

```
$ pytest --tb=short test_experiment.py
============================= test session starts =============================
collected 1 item
test_experiment.py F                                                     [100%]

============================= FAILURES =============================
______________________ test_no_path_fail _______________________
test_experiment.py:4: in test_no_path_fail
    c = cards.CardsDB()
E   TypeError: __init__() missing 1 required positional argument: 'db_path'
========================= short test summary info ==========================
FAILED test_experiment.py::test_no_path_fail - TypeError: __i...
=========================== 1 failed in 0.06s ============================
```

这里我使用了 `--tb=short` 较短的回溯格式，因为我们不需要查看完整的回溯信息来找出引发了哪个异常。

TypeError 异常似乎是合理的，因为错误发生在尝试初始化自定义的 CardsDB 类型时。我们可以编写一个测试来确保这个异常被抛出，如下所示：

```
ch2/test_exceptions.py
import pytest
import cards

def test_no_path_raises():
    with pytest.raises(TypeError):
        cards.CardsDB()
```

`with pytest.raises(TypeError):` 语句表示下一个代码块中的任何内容都应该引发一个 TypeError 异常。如果没有引发异常，测试就会失败。如果测试引发了不同的异常，它也会失败。

我们刚刚在 `test_no_path_raises()` 中检查了异常的类型。我们还可以检查消息是否正确，或者异常的任何其他方面，比如附加参数：

```
ch2/test_exceptions.py
def test_raises_with_info():
    match_regex = "missing 1 .* positional argument"
    with pytest.raises(TypeError, match=match_regex):
        cards.CardsDB()

def test_raises_with_info_alt():
    with pytest.raises(TypeError) as exc_info:
        cards.CardsDB()
    expected = "missing 1 required positional argument"
    assert expected in str(exc_info.value)
```

`match` 参数接受一个正则表达式，并将其与异常消息进行匹配。你也可以使用 `as exc_info` 或任何其他变量名来查询异常的附加参数（如果它是一个自定义异常）。

[^4]: https://docs.pytest.org/en/latest/how-to/assert.html#assertion-introspection-details

`exc_info` 对象将是 `ExceptionInfo` 类型。完整的 `ExceptionInfo` 参考请参阅 pytest 文档<sup>5</sup>。

## 构建测试函数

我建议确保将断言放在测试函数的末尾。这是一个非常常见的建议，它至少有两个名称：Arrange-Act-Assert（准备-执行-断言）和 Given-When-Then（给定-当-那么）。

Bill Wake 最初在 2001 年命名了 Arrange-Act-Assert 模式。<sup>6</sup> Kent Beck 后来将其作为测试驱动开发（TDD）的一部分推广开来。<sup>7</sup> 行为驱动开发（BDD）使用 Given-When-Then 术语，这是 Ivan Moore 的一个模式，由 Dan North 推广。<sup>8</sup> 无论步骤的名称如何，目标都是相同的：将测试分为几个阶段。

分为几个阶段有很多好处。这种分离清晰地划分了测试中的“准备做某事”、“做某事”和“检查是否成功”部分。这使得测试开发人员能够专注于每个部分，并清楚地知道真正在测试什么。

一个常见的反模式是采用一种更像“Arrange-Assert-Act-Assert-Act-Assert...”的模式，其中包含大量操作，随后是状态或行为检查，以验证工作流程。这看起来很合理，直到测试失败。任何操作都可能导致失败，因此测试并未专注于测试一个行为。或者可能是“Arrange”中的设置导致了失败。这种交错的断言模式创建了难以调试和维护的测试，因为后来的开发人员不知道测试的原始意图是什么。坚持使用 Given-When-Then 或 Arrange-Act-Assert 可以保持测试的专注性，并使测试更易于维护。

三阶段结构是我尝试在自己的测试函数和本书中的测试中坚持使用的结构。

让我们将此结构应用于我们最初的测试之一作为示例：

```
ch2/test_structure.py
def test_to_dict():
    # GIVEN a Card object with known contents
    cl = Card("something", "brian", "todo", 123)
```

```
# WHEN we call to_dict() on the object
c2 = c1.to_dict()

# THEN the result will be a dictionary with known content
c2_expected = {
    "summary": "something",
    "owner": "brian",
    "state": "todo",
    "id": 123,
}
assert c2 == c2_expected
```

- *Given/Arrange*——起始状态。这是你设置数据或环境以准备执行操作的地方。
- *When/Act*——执行某个操作。这是测试的重点——我们试图确保正常工作的行为。
- *Then/Assert*——应该发生某个预期结果或最终状态。在测试结束时，我们确保操作产生了预期的行为。

我倾向于使用 Given-When-Then 术语更自然地思考测试。有些人发现使用 Arrange-Act-Assert 更自然。两种想法都很好。这种结构有助于保持测试函数的组织性和专注于测试一个行为。这种结构也有助于你思考其他测试用例。专注于一个起始状态有助于你思考可能需要与相同操作一起测试的其他状态。同样，专注于一个理想结果有助于你思考其他可能的结果，例如失败状态或错误条件，这些也应该用其他测试用例进行测试。

## 使用类对测试进行分组

到目前为止，我们已经在文件系统目录中的测试模块内编写了测试函数。这种测试代码的结构实际上效果很好，对于许多项目来说已经足够了。然而，pytest 也允许我们使用类对测试进行分组。

让我们将几个与 Card 相等性相关的测试函数分组到一个类中：

```
ch2/test_classes.py
class TestEquality:
    def test_equality(self):
        c1 = Card("something", "brian", "todo", 123)
        c2 = Card("something", "brian", "todo", 123)
        assert c1 == c2
```

```
def test_equality_with_diff_ids(self):
    c1 = Card("something", "brian", "todo", 123)
    c2 = Card("something", "brian", "todo", 4567)
    assert c1 == c2

def test_inequality(self):
    c1 = Card("something", "brian", "todo", 123)
    c2 = Card("completely different", "okken", "done", 123)
    assert c1 != c2
```

代码看起来与之前几乎相同，只是多了一些空格，并且每个方法都必须有一个初始的 `self` 参数。

我们现在可以通过指定类来一起运行所有这些测试：

```
$ cd /path/to/code/ch2
$ pytest -v test_classes.py::TestEquality
========================= test session starts ==========================
collected 3 items

test_classes.py::TestEquality::test_equality PASSED                  [ 33%]
test_classes.py::TestEquality::test_equality_with_diff_ids PASSED    [ 66%]
test_classes.py::TestEquality::test_inequality PASSED                [100%]

========================= 3 passed in 0.02s ============================
```

我们仍然可以运行单个方法：

```
$ pytest -v test_classes.py::TestEquality::test_equality
========================= test session starts ==========================
collected 1 item

test_classes.py::TestEquality::test_equality PASSED                  [100%]

========================= 1 passed in 0.02s ============================
```

如果你熟悉面向对象编程（OOP）和 Python 中的类继承，你可以利用测试类层次结构来继承辅助方法。如果你不熟悉 OOP 和这些内容，不用担心。在本书中，以及在我自己几乎所有使用测试类的地方，我使用它们仅仅是为了对测试进行分组，以便轻松地一起运行它们。我建议在生产测试代码中，你也应该谨慎使用测试类，主要用于分组。在测试类继承上玩花样肯定会让未来的某个人（可能是你自己）感到困惑。

## 运行测试子集

在上一节中，我们使用了测试类来运行测试子集。在调试时，或者如果你想将测试限制在你当时正在处理的代码库的特定部分时，只运行一小批测试非常方便。

pytest 允许你以多种方式运行测试子集：

| 子集 | 语法 |
|---|---|
| 单个测试方法 | pytest path/test_module.py::TestClass::test_method |
| 类中的所有测试 | pytest path/test_module.py::TestClass |
| 单个测试函数 | pytest path/test_module.py::test_function |
| 模块中的所有测试 | pytest path/test_module.py |
| 目录中的所有测试 | pytest path |
| 匹配名称模式的测试 | pytest -k pattern |
| 按标记的测试 | 在第 6 章“标记”（第 73 页）中介绍。 |

到目前为止，我们已经使用了除模式和标记子集之外的所有内容。但无论如何，让我们还是过一遍示例。

我们将从顶级代码目录开始，以便我们可以在命令行示例中使用 `ch2` 来显示路径：

```
$ cd /path/to/code
```

运行单个测试方法、测试类或模块：

```
$ pytest ch2/test_classes.py::TestEquality::test_equality
$ pytest ch2/test_classes.py::TestEquality
$ pytest ch2/test_classes.py
```

运行单个测试函数或模块：

```
$ pytest ch2/test_card.py::test_defaults
$ pytest ch2/test_card.py
```

运行整个目录：

```
$ pytest ch2
```

我们将在第 6 章“标记”（第 73 页）中介绍标记，但让我们在这里谈谈 `-k`。

`-k` 参数接受一个表达式，并告诉 pytest 运行包含与该表达式匹配的子字符串的测试。该子字符串可以是测试名称或测试类名称的一部分。让我们看看 `-k` 的实际使用。

我们知道我们可以使用以下命令运行 `TestEquality` 类中的测试：

```
$ pytest ch2/test_classes.py::TestEquality
```

我们也可以使用 `-k` 并只指定测试类名：

```
$ cd /path/to/code/ch2
$ pytest -v -k TestEquality
```

## 复习

本章我们涵盖了许多内容，并且在测试 Cards 应用程序方面取得了良好进展。

-   示例代码应下载到 /path/to/code 目录。
-   Cards 应用程序（及 pytest）通过以下步骤安装到虚拟环境中：
    -   cd /path/to/code
    -   python -m venv venv --prompt cards
    -   source venv/bin/activate（或在 Windows 上使用 venv\Scripts\activate.bat）
    -   pip install ./cards_proj
    -   pip install pytest
-   pytest 使用断言重写，这允许我们使用标准的 Python 断言表达式。
-   测试可能因断言失败、调用 `fail()` 或任何未捕获的异常而失败。
-   `pytest.raises()` 用于测试预期的异常。
-   一种很好的测试结构方式称为 Given-When-Then 或 Arrange-Act-Assert。
-   可以使用类来对测试进行分组。
-   在调试时运行小部分测试非常方便，pytest 允许你以多种方式运行一小批测试。
-   `-vv` 命令行标志在测试失败时会显示更多信息。

## 练习

我们将在本书的其余部分使用 Cards 项目，因此你能够安装它并对其进行测试非常重要。

如果你还没有，请从本书的网页⁹下载代码，并确保你可以使用 `pip install /path/to/code/cards_proj` 在本地安装 Cards 应用程序。

导航到 path/to/code/ch2 目录。运行 `pytest test_card.py`。

你应该会看到类似这样的输出：

```
$ pytest test_card.py
============================= test session starts =============================
collected 7 items
test_card.py .......
============================== 7 passed in 0.07s ===============================
```

如果你无法运行 pytest，或者没有得到七个通过的测试，那就说明有问题。请在尝试继续之前尝试解决这些问题。

以下是一些可能出错的情况：

-   你在虚拟环境中安装了 pytest，但忘记了激活该环境。
-   你将 pytest 和 cards 安装在了不同的环境中。
-   `pip list --not-required` 会显示你已安装的所有顶级包。确保 pytest 和 cards 都出现在列表中。

以下练习旨在让你开始尝试一些代码，并思考如何扩展测试，以及思考缺失的测试。

1.  /path/to/code/exercises/ch2 中的文件 `test_card_mod.py` 是 `test_card.py` 的副本，但 import 语句被替换为 Card 类的定义。修改 Card 定义中的默认值。例如，将一些 `None` 值替换为空字符串或已填充的字符串。测试能捕获这些更改吗？
2.  如果我们把 `compare=False` 改成 `compare=True` 会发生什么？
3.  是否有任何缺失的测试？是否有任何功能未被覆盖？如果有缺失，请添加一些测试函数。
4.  尝试使用 `-k` 选项来选择一个测试。

在书中遇到这些选项时使用它们，将帮助你习惯 pytest 命令行的灵活性。即使你不记得这些选项，如果你使用过几次，你就会记住有这个功能，并且如果将来需要，可以在 `pytest --help` 中再次查找。

9. https://pragprog.com/titles/bopytest2/source_code

## 下一步

本章讨论的一个重要点是 Given-When-Then 或 Arrange-Act-Assert 的结构，它帮助我们专注于测试函数中正在测试的内容。在下一章中，你将学习夹具（fixtures），它允许我们通过将“Given”或“Arrange”设置部分推送到单独的函数中来更加专注。将设置和拆卸推送到夹具中非常强大，因为它允许优雅地分离复杂的系统状态和测试代码，并跟踪外部资源。

# 第 3 章

# pytest 夹具

既然你已经使用 pytest 编写并运行了测试函数，让我们将注意力转向称为 *fixtures* 的测试辅助函数，它们对于构建几乎任何非平凡软件系统的测试代码至关重要。夹具是 pytest 在实际测试函数之前（有时之后）运行的函数。夹具中的代码可以做任何你想让它做的事情。你可以使用夹具来获取测试要处理的数据集。你可以使用夹具在运行测试之前将系统置于已知状态。夹具也用于为多个测试准备数据。

在本章中，你将学习如何创建夹具以及如何使用它们。你将学习如何构建夹具以同时包含设置和拆卸代码。你将使用作用域（scope）允许夹具在多个测试中只运行一次，并学习测试如何使用多个夹具。你还将学习如何跟踪通过夹具和测试代码的代码执行。

但首先，在你学习夹具的细节并使用它们来帮助测试 Cards 之前，让我们看一个简单的夹具示例，以及夹具和测试函数是如何连接的。

# 夹具入门

这是一个返回数字的简单夹具：

```
ch3/test_fixtures.py
import pytest

@pytest.fixture()
def some_data():
    """Return answer to ultimate question."""
    return 42
```

def test_some_data(some_data):
    """在测试中使用 fixture 的返回值。"""
    assert some_data == 42

`@pytest.fixture()` 装饰器用于告诉 pytest 某个函数是一个 fixture。当你在测试函数的参数列表中包含 fixture 的名称时，pytest 就知道要在运行测试之前运行它。Fixture 可以执行操作，也可以向测试函数返回数据。

你不需要完全理解 Python 装饰器就能使用 pytest 包含的装饰器。pytest 使用装饰器为其他函数添加功能和特性。在这种情况下，`pytest.fixture()` 装饰了 `some_data()` 函数。测试函数 `test_some_data()` 将 fixture 的名称 `some_data` 作为一个参数。pytest 会识别这一点并查找同名的 fixture。

术语 *fixture* 在编程和测试社区，甚至在 Python 社区中都有多种含义。我将“fixture”、“fixture 函数”和“fixture 方法”互换使用，以指代本章讨论的由 `@pytest.fixture()` 装饰的函数。Fixture 也可以指由 fixture 函数设置的资源。Fixture 函数通常设置或检索测试可以使用的数据。有时这些数据本身也被称为 fixture。例如，Django 社区经常使用 *fixture* 来指代在应用程序启动时加载到数据库中的某些初始数据。

无论其他含义如何，在 pytest 和本书中，测试 fixture 指的是 pytest 提供的一种机制，用于将“准备”和“清理”代码与你的测试函数分离。

pytest 在 fixture 期间和测试函数期间对异常的处理方式不同。在测试代码本身期间发生的异常（或断言失败或调用 `pytest.fail()`）会导致“失败”结果。然而，在 fixture 期间，测试函数会被报告为“错误”。这种区分在调试测试未通过的原因时很有帮助。如果测试结果是“失败”，则问题出在测试函数（或其调用的某个地方）。如果测试结果是“错误”，则问题出在某个 fixture 中。

pytest fixtures 是使其在众多测试框架中脱颖而出的独特核心功能之一，也是许多人转向并坚持使用 pytest 的原因。关于 fixtures 有很多特性和细微之处。一旦你对它们的工作原理有了良好的心智模型，它们对你来说就会变得简单。然而，你需要花一些时间来实践才能达到这个目标，所以接下来我们就这么做。

## 使用 Fixtures 进行设置和清理

Fixtures 将在我们测试 Cards 应用程序时提供很大帮助。Cards 应用程序设计了一个 API 来完成大部分工作和逻辑，以及一个轻量级的 CLI。特别是由于用户界面逻辑较少，将大部分测试集中在 API 上将给我们带来最大的收益。Cards 应用程序还使用了一个数据库，而处理数据库正是 fixtures 将提供很大帮助的地方。

> **确保已安装 Cards**

本章中的示例需要安装 Cards 应用程序。如果你尚未安装 Cards 应用程序，请务必使用 `cd code; pip install ./cards_proj` 进行安装。更多信息请参见[第 11 页的“安装示例应用程序”](#)。

让我们从为支持计数功能的 `count()` 方法编写一些测试开始。作为提醒，让我们在命令行上试用一下 count：

```
$ cards count
0
$ cards add first item
$ cards add second item
$ cards count
2
```

一个检查计数是否从零开始的初始测试可能如下所示：

```
ch3/test_count_initial.py
from pathlib import Path
from tempfile import TemporaryDirectory
import cards

def test_empty():
    with TemporaryDirectory() as db_dir:
        db_path = Path(db_dir)
        db = cards.CardsDB(db_path)
        count = db.count()
        db.close()
        assert count == 0
```

为了调用 `count()`，我们需要一个数据库对象，我们通过调用 `cards.CardsDB(db_path)` 来获取它。`cards.CardsDB()` 函数是一个构造函数；它返回一个 `CardsDB` 对象。`db_path` 参数需要是一个指向数据库目录的 `pathlib.Path` 对象。`pathlib` 模块在 Python 3.4 中引入，`pathlib.Path` 对象是表示文件系统路径的标准方式。对于测试，一个临时目录就可以，我们通过 `tempfile.TemporaryDirectory()` 获取它。还有其他方法可以完成所有这些工作，但目前这样就可以了。

这个测试函数本身并不太复杂。只有几行代码。不过，我们还是来看看存在的问题。在调用 `count()` 之前，有设置数据库的代码，而这并不是我们真正想要测试的。在 assert 语句之前有调用 `db.close()`。似乎将其放在函数末尾更好，但我们必须在 assert 之前调用它，因为如果 assert 语句失败，它就不会被调用。

这些问题通过 pytest fixture 得到了解决：

```
ch3/test_count.py
import pytest

@pytest.fixture()
def cards_db():
    with TemporaryDirectory() as db_dir:
        db_path = Path(db_dir)
        db = cards.CardsDB(db_path)
        yield db
        db.close()

def test_empty(cards_db):
    assert cards_db.count() == 0
```

我们立刻可以看到测试函数本身变得更容易阅读了，因为我们已经将所有数据库初始化工作推到了一个名为 `cards_db` 的 fixture 中。

`cards_db` fixture 通过准备好数据库来为测试进行“设置”。然后它 yield 数据库对象。这时测试才得以运行。测试运行后，它关闭数据库。

Fixture 函数在使用它们的测试之前运行。如果函数中有 yield，它会在此处停止，将控制权交给测试，并在测试完成后从下一行继续执行。yield 之前的代码是“设置”，yield 之后的代码是“清理”。yield 之后的代码，即清理部分，无论测试期间发生什么，都保证会运行。

在我们的例子中，yield 发生在临时目录的上下文管理器 with 块内。该目录在 fixture 使用期间和测试运行期间一直存在。测试完成后，控制权返回给 fixture，`db.close()` 可以运行，然后 with 块可以完成并清理目录。

1. https://docs.python.org/3/library/pathlib.html#basic-use

记住：pytest 会查看我们测试函数参数的具体名称，然后查找同名的 fixture。我们从不直接调用 fixture 函数。pytest 会为我们完成这个工作。

你可以在多个测试中使用 fixtures。这里是另一个例子：

```
ch3/test_count.py
def test_two(cards_db):
    cards_db.add_card(cards.Card("first"))
    cards_db.add_card(cards.Card("second"))
    assert cards_db.count() == 2
```

`test_two()` 使用了相同的 `cards_db` fixture。这一次，我们获取空数据库，在检查计数之前添加两张卡片。我们现在可以将 `cards_db` 用于任何需要配置好的数据库才能运行的测试。各个测试，如 `test_empty()` 和 `test_two()`，可以保持更小，并专注于我们正在测试的内容，而不是设置和清理部分。

Fixture 和测试函数是分开的函数。仔细命名你的 fixtures，以反映 fixture 中完成的工作或 fixture 返回的对象，或者两者兼而有之，这将有助于提高可读性。

在编写和调试测试函数时，可视化 fixture 的设置和清理部分相对于使用它们的测试何时运行通常很有帮助。下一节将描述 `--setup-show` 以帮助实现这种可视化。

## 使用 --setup-show 跟踪 Fixture 执行

现在我们有两个使用相同 fixture 的测试，了解所有内容的确切调用顺序会很有趣。

幸运的是，pytest 提供了命令行标志 `--setup-show`，它向我们展示了测试和 fixtures 的操作顺序，包括 fixtures 的设置和清理阶段：

```
$ cd /path/to/code/ch3
$ pytest --setup-show test_count.py
========================= test session starts ==========================
collected 2 items

test_count.py
    SETUP    F cards_db
        ch3/test_count.py::test_empty (fixtures used: cards_db).
    TEARDOWN F cards_db
    SETUP    F cards_db
        ch3/test_count.py::test_two (fixtures used: cards_db).
    TEARDOWN F cards_db

========================== 2 passed in 0.02s ===========================
```

我们可以看到，我们的测试运行被 `cards_db` fixture 的 SETUP 和 TEARDOWN 部分所包围。fixture 名称前的 `F` 表示该 fixture 使用的是函数作用域，这意味着该 fixture 会在每个使用它的测试函数之前被调用，并在每个使用它的函数之后被拆除。接下来，让我们看看作用域。

## 指定 Fixture 作用域

每个 fixture 都有一个特定的作用域，它定义了相对于使用该 fixture 的所有测试函数的运行，SETUP 和 TEARDOWN 运行的顺序。作用域决定了当它被多个测试函数使用时，SETUP 和 TEARDOWN 运行的频率。

fixture 的默认作用域是函数作用域。这意味着 fixture 的 SETUP 部分会在每个需要它的测试运行之前运行。同样，TEARDOWN 部分会在每个测试完成后运行。

然而，有时你可能不希望这样发生。也许设置和连接数据库很耗时，或者你正在生成大量数据，或者你正在从服务器或慢速设备检索数据。实际上，你可以在 fixture 中做任何你想做的事情，其中一些可能很慢。

我可以给你举个例子，我在 fixture 中连接数据库时加入 `time.sleep(1)` 语句来模拟一个慢速资源，但我认为你想象一下就足够了。所以，如果我们想在我们的例子中避免两次慢速连接，或者想象一百个测试需要一百秒，我们可以改变作用域，使得慢速部分只对多个测试运行一次。

让我们改变 fixture 的作用域，使数据库只打开一次，然后讨论不同的作用域。

这是一个单行更改，在 fixture 装饰器中添加 `scope="module"`：

```
ch3/test_mod_scope.py
@pytest.fixture(scope="module")
def cards_db():
    with TemporaryDirectory() as db_dir:
        db_path = Path(db_dir)
        db = cards.CardsDB(db_path)
        yield db
        db.close()
```

现在让我们再次运行它：

```
$ pytest --setup-show test_mod_scope.py
============================= test session starts =============================
collected 2 items

test_mod_scope.py
    SETUP    M cards_db
        ch3/test_mod_scope.py::test_empty (fixtures used: cards_db).
        ch3/test_mod_scope.py::test_two (fixtures used: cards_db).
    TEARDOWN M cards_db

============================== 2 passed in 0.03s ==============================
```

呼！我们为第二个测试函数节省了想象中的一秒设置时间。改为模块作用域允许此模块中使用 `cards_db` fixture 的任何测试共享同一个实例，而不会产生额外的设置/拆除时间。

fixture 装饰器的 scope 参数允许的值不止 function 和 module。还有 class、package 和 session。默认作用域是 function。

以下是每个作用域值的概述：
scope='function'
    每个测试函数运行一次。SETUP 部分在每个使用该 fixture 的测试之前运行。TEARDOWN 部分在每个使用该 fixture 的测试之后运行。这是未指定 scope 参数时使用的默认作用域。

scope='class'
    每个测试类运行一次，无论该类中有多少个测试方法。

scope='module'
    每个模块运行一次，无论该模块中有多少个测试函数、方法或其他 fixture 使用它。

scope='package'
    每个包或测试目录运行一次，无论该包中有多少个测试函数、方法或其他 fixture 使用它。

scope='session'
    每个会话运行一次。所有使用会话作用域 fixture 的测试方法和函数共享一次 SETUP 和 TEARDOWN 调用。

作用域是在 fixture 中定义的。我知道从代码中这很明显，但这是一个重要的点，需要确保你完全理解。作用域是在 fixture 定义时设置的，而不是在调用它的地方。使用 fixture 的测试函数不控制 fixture 设置和拆除的频率。

在测试模块中定义的 fixture，session 和 package 作用域的行为就像模块作用域一样。为了利用这些其他作用域，我们需要将它们放在 `conftest.py` 文件中。

## 通过 conftest.py 共享 Fixture

你可以将 fixture 放入单个测试文件中，但要在多个测试文件之间共享 fixture，你需要在与使用它的测试文件相同的目录或某个父目录中使用 `conftest.py` 文件。`conftest.py` 文件也是可选的。pytest 将其视为“本地插件”，可以包含钩子函数和 fixture。

让我们首先将 `cards_db` fixture 从 `test_count.py` 移到同一目录下的 `conftest.py` 文件中：

```
ch3/a/conftest.py
from pathlib import Path
from tempfile import TemporaryDirectory
import cards
import pytest

@pytest.fixture(scope="session")
def cards_db():
    """CardsDB object connected to a temporary database"""
    with TemporaryDirectory() as db_dir:
        db_path = Path(db_dir)
        db = cards.CardsDB(db_path)
        yield db
        db.close()
```

```
ch3/a/test_count.py
import cards

def test_empty(cards_db):
    assert cards_db.count() == 0

def test_two(cards_db):
    cards_db.add_card(cards.Card("first"))
    cards_db.add_card(cards.Card("second"))
    assert cards_db.count() == 2
```

是的，它仍然有效：

```
$ cd /path/to/code/ch3/a/
$ pytest --setup-show test_count.py
========================= test session starts ==========================
collected 2 items

test_count.py
SETUP    S cards_db
ch3/a/test_count.py::test_empty (fixtures used: cards_db).
ch3/a/test_count.py::test_two (fixtures used: cards_db).
TEARDOWN S cards_db
============================= 2 passed in 0.01s ==============================
```

Fixture 只能依赖于与其相同作用域或更宽作用域的其他 fixture。因此，函数作用域的 fixture 可以依赖于其他函数作用域的 fixture（这是默认的，并且到目前为止在 Cards 项目中使用）。函数作用域的 fixture 也可以依赖于类、模块和会话作用域的 fixture，但你不能反过来。

> **不要导入 conftest.py**

虽然 `conftest.py` 是一个 Python 模块，但测试文件不应导入它。`conftest.py` 文件由 pytest 自动读取，因此你不需要在任何地方导入 conftest。

## 查找 Fixture 的定义位置

我们已经将一个 fixture 从测试模块移到了 `conftest.py` 文件中。我们可以在测试目录的每个层级都有 `conftest.py` 文件。测试可以使用与测试函数在同一测试模块中的任何 fixture，或在同一目录中的 `conftest.py` 文件中的 fixture，或在直到测试根目录的任何父目录层级中的 fixture。

这就带来了一个问题，如果我们记不住某个特定 fixture 的位置并且想查看源代码。当然，pytest 会支持我们。只需使用 `--fixtures` 就可以了。

让我们先试试：

```
$ cd /path/to/code/ch3/a/
$ pytest --fixtures -v
...
--------------------------- fixtures defined from conftest ---------------------------
cards_db [session scope] -- conftest.py:7
    CardsDB object connected to a temporary database
...
```

pytest 向我们展示了我们的测试可以使用的所有可用 fixture 列表。此列表包括一堆内置 fixture（我们将在下一章中查看），以及插件提供的 fixture。在 `conftest.py` 文件中找到的 fixture 位于底部。如果你提供一个目录，pytest 将列出该目录中测试可用的 fixture。如果你提供一个测试文件名，pytest 还将包括在测试模块中定义的 fixture。

pytest 还包括 fixture 的文档字符串的第一行（如果你定义了的话），以及 fixture 定义的文件和行号。如果它不在当前目录中，它还会包括路径。

添加 `-v` 将包括整个文档字符串。请注意，对于 pytest 6.x，我们必须使用 `-v` 才能获取路径和行号。这些是在 pytest 7 中添加到 `--fixtures` 的，无需 verbose。

你也可以使用 `--fixtures-per-test` 来查看每个测试使用了哪些 fixture 以及 fixture 的定义位置：

```
$ pytest --fixtures-per-test test_count.py::test_empty
============================= test session starts =============================
collected 1 item

-------------------------- fixtures used by test_empty --------------------------
-------------------------- (test_count.py:4) --------------------------
cards_db -- conftest.py:7
    CardsDB object connected到临时数据库

============================= no tests ran in 0.00s =============================
```

在这个例子中，我们指定了一个单独的测试，`test_count.py::test_empty`。然而，该标志也适用于文件或目录。有了 `--fixtures` 和 `--fixtures-per-test`，你将再也不会想知道一个 fixture 定义在哪里。

## 使用多个 Fixture 级别

我们的测试代码现在有一个小问题。问题是这两个测试都依赖于数据库一开始是空的，但在模块作用域和会话作用域版本中，它们使用的是同一个数据库实例。

如果我们添加第三个测试，问题就变得非常明显了：

```
ch3/a/test_three.py
def test_three(cards_db):
    cards_db.add_card(cards.Card("first"))
    cards_db.add_card(cards.Card("second"))
    cards_db.add_card(cards.Card("third"))
    assert cards_db.count() == 3
```

它单独运行时工作正常，但在 `test_count.py::test_two` 之后运行时就不行了：

```
$ pytest -v test_three.py
============================= test session starts =============================
collected 1 item
test_three.py::test_three PASSED                                      [100%]
============================== 1 passed in 0.01s ===============================
```

## 在每个测试或Fixture中使用多个Fixture

我们使用多个Fixture的另一种方式是在一个函数或Fixture中使用多个Fixture。例如，我们可以将一些预设的任务组合在一起作为Fixture进行测试：

```
ch3/c/conftest.py
@pytest.fixture(scope="session")
def some_cards():
    """List of different Card objects"""
    return [
        cards.Card("write book", "Brian", "done"),
        cards.Card("edit book", "Katie", "done"),
        cards.Card("write 2nd edition", "Brian", "todo"),
        cards.Card("edit 2nd edition", "Katie", "todo"),
    ]
```

然后我们可以在一个测试中同时使用`empty_db`和`some_cards`：

```
ch3/c/test_some.py
def test_add_some(cards_db, some_cards):
    expected_count = len(some_cards)
    for c in some_cards:
        cards_db.add_card(c)
    assert cards_db.count() == expected_count
```

Fixture也可以使用多个其他Fixture：

```
python
# ch3/c/conftest.py
@pytest.fixture(scope="function")
def non_empty_db(cards_db, some_cards):
    """CardsDB object that's been populated with 'some_cards'"""
    for c in some_cards:
        cards_db.add_card(c)
    return cards_db
```

Fixture `non_empty_db`必须是函数作用域，因为它使用了函数作用域的`cards_db`。如果你尝试将`non_empty_db`设为模块作用域或更宽的作用域，pytest会抛出错误。请记住，如果你不指定作用域，你将得到函数作用域的Fixture。

现在，需要一个包含数据的数据库的测试可以轻松实现：

```
python
# ch3/c/test_some.py
def test_non_empty(non_empty_db):
    assert non_empty_db.count() > 0
```

我们已经讨论了不同的Fixture作用域如何工作，以及如何在不同的Fixture中使用不同的作用域来发挥优势。然而，有时你可能需要在运行时确定作用域。这可以通过动态作用域来实现。

## 动态决定Fixture作用域

假设我们现在的Fixture设置是`db`为会话作用域，`cards_db`为函数作用域，但我们对此有些担心。`cards_db` Fixture是空的，因为它调用了`delete_all()`。但如果我们还不完全信任`delete_all()`函数，并希望为每个测试函数完全设置数据库，该怎么办呢？

我们可以通过在运行时动态决定`db` Fixture的作用域来实现这一点。首先，我们改变`db`的作用域：

```
python
# ch3/d/conftest.py
@pytest.fixture(scope=db_scope)
def db():
    """CardsDB object connected to a temporary database"""
    with TemporaryDirectory() as db_dir:
        db_path = Path(db_dir)
        db_ = cards.CardsDB(db_path)
        yield db_
        db_.close()
```

我们没有使用特定的作用域，而是放入了一个函数名`db_scope`。因此，我们也必须编写那个函数：

```
ch3/d/conftest.py
def db_scope(fixture_name, config):
    if config.getoption("--func-db", None):
        return "function"
    return "session"
```

我们可以通过多种方式来确定使用哪种作用域，但在这种情况下，我选择依赖一个新的命令行标志`--func-db`。为了让pytest允许我们使用这个新标志，我们需要编写一个钩子函数（我将在[第15章，构建插件，第205页](#)中更深入地介绍）：

```
ch3/d/conftest.py
def pytest_addoption(parser):
    parser.addoption(
        "--func-db",
        action="store_true",
        default=False,
        help="new db for each test",
    )
```

完成所有这些后，默认行为与之前相同，使用会话作用域的db：

```
$ pytest --setup-show test_count.py
============================= test session starts =============================
collected 2 items
test_count.py
SETUP    S db
        SETUP    F cards_db (fixtures used: db)
        ch3/d/test_count.py::test_empty (fixtures used: cards_db, db).
        TEARDOWN F cards_db
        SETUP    F cards_db (fixtures used: db)
        ch3/d/test_count.py::test_two (fixtures used: cards_db, db).
        TEARDOWN F cards_db
TEARDOWN S db
============================== 2 passed in 0.01s ===============================
```

但当我们使用新标志时，我们得到一个函数作用域的db Fixture：

```
$ pytest --func-db --setup-show test_count.py
============================= test session starts =============================
collected 2 items
test_count.py
        SETUP    F db
        SETUP    F cards_db (fixtures used: db)
        ch3/d/test_count.py::test_empty (fixtures used: cards_db, db).
        TEARDOWN F cards_db
        TEARDOWN F db
        SETUP    F db
        SETUP    F cards_db (fixtures used: db)
        ch3/d/test_count.py::test_two (fixtures used: cards_db, db).
        TEARDOWN F cards_db
        TEARDOWN F db
============================= 2 passed in 0.01s ==============================
```

现在，数据库在每个测试函数之前设置，并在之后拆除。

## 对始终使用的Fixture使用autouse

到目前为止，在本章中，测试使用的所有Fixture都是通过参数列表中的测试或另一个Fixture命名的。然而，你可以使用`autouse=True`让Fixture始终运行。这对于你想在特定时间运行的代码非常有效，但测试并不真正依赖于Fixture的任何系统状态或数据。

这是一个相当刻意的例子：

```
ch3/test_autouse.py
import pytest
import time

@pytest.fixture(autouse=True, scope="session")
def footer_session_scope():
    """Report the time at the end of a session."""
    yield
    now = time.time()
    print("--")
    print(
        "finished : {}".format(
            time.strftime("%d %b %X", time.localtime(now))
        )
    )
    print("------------------")

@pytest.fixture(autouse=True)
def footer_function_scope():
    """Report test durations after each function."""
    start = time.time()
    yield
    stop = time.time()
    delta = stop - start
    print("\ntest duration : {:0.3} seconds".format(delta))

def test_1():
    """Simulate long-ish running test."""
    time.sleep(1)

def test_2():
    """Simulate slightly longer test."""
    time.sleep(1.23)
```

我们希望在每次测试后添加测试耗时，并在会话结束时显示日期和当前时间。以下是示例输出：

```
$ cd /path/to/code/ch3
$ pytest -v -s test_autouse.py
============================= test session starts =============================
collected 2 items

test_autouse.py::test_1 PASSED
test duration : 1.0 seconds

test_autouse.py::test_2 PASSED
test duration : 1.24 seconds
--
finished : 25 Jul 16:18:27
-----------------------------
============================== 2 passed in 2.25 seconds ==============================
```

在此示例中，我使用了 `-s` 标志。它是 `--capture=no` 的快捷方式，用于告诉 pytest 关闭输出捕获。我使用它是因为新的 fixture 中包含 `print` 函数，而我需要查看输出。如果不关闭输出捕获，pytest 只会打印失败测试的输出。

autouse 功能确实很方便，但它更像是一个特例而非通用规则。除非有充分的理由，否则建议使用命名 fixture。

## 重命名 Fixture

在测试函数和其他使用该 fixture 的参数列表中列出的 fixture 名称，通常与其函数名相同。然而，pytest 允许通过 `@pytest.fixture()` 的 `name` 参数重命名 fixture：

```
ch3/test_rename_fixture.py
import pytest

@pytest.fixture(name="ultimate_answer")
def ultimate_answer_fixture():
    return 42

def test_everything(ultimate_answer):
    assert ultimate_answer == 42
```

我遇到过一些需要重命名的情况。例如，有些人喜欢为 fixture 添加 `_fixture` 后缀或 `fixture_` 前缀等。

重命名有用的场景之一是：当最直观的 fixture 名称已作为现有变量或函数名存在时：

```
ch3/test_rename_2.py
import pytest
from somewhere import app

@pytest.fixture(scope="session", name="app")
def _app():
    """The app object"""
    yield app()

def test_that_uses_app(app):
    assert app.some_property == "something"
```

我通常只在与测试位于同一模块的 fixture 中使用重命名，因为重命名 fixture 可能会增加查找其定义位置的难度。不过请记住，`--fixtures` 命令始终可用，它可以帮助你定位 fixture 的定义位置。

## 回顾

本章我们详细介绍了 fixture 的相关内容：

- Fixture 是使用 `@pytest.fixture()` 装饰的函数。
- 测试函数或其他 fixture 通过将其名称放入参数列表来依赖某个 fixture。
- Fixture 可以使用 `return` 或 `yield` 返回数据。
- `yield` 之前的代码是 setup 代码，`yield` 之后的代码是 teardown 代码。
- Fixture 可以设置为 function、class、module、package 或 session 作用域。默认是 function 作用域。你甚至可以动态定义作用域。
- 多个测试函数可以使用同一个 fixture。
- 如果 fixture 位于 `conftest.py` 文件中，多个测试模块可以共享它。
- 不同作用域的多个 fixture 可以在保持测试隔离性的同时加速测试套件。
- 测试和 fixture 可以使用多个 fixture。
- autouse fixture 不必与测试函数同名。
- fixture 的名称可以与其函数名不同。

我们还介绍了一些新的命令行标志：

- `pytest --setup-show` 用于查看执行顺序。
- `pytest --fixtures` 用于列出可用的 fixture 及其位置。
- `-s` 和 `--capture=no` 允许在通过的测试中也能看到 `print` 语句的输出。

## 练习

Fixture 往往是 pytest 中较难掌握的部分之一。完成以下练习将：

- 帮助你巩固对 fixture 工作原理的理解，
- 让你能够使用不同的 fixture 作用域，
- 通过 `--setup-show` 的可视化输出内化执行顺序。

1.  创建一个名为 `test_fixtures.py` 的测试文件。
2.  编写几个数据 fixture——使用 `@pytest.fixture()` 装饰器的函数——返回一些数据（例如列表、字典或元组）。
3.  为每个 fixture 编写至少一个使用它的测试函数。
4.  编写两个使用相同 fixture 的测试。
5.  运行 `pytest --setup-show test_fixtures.py`。所有 fixture 是否都在每个测试之前运行？
6.  为练习 4 中的 fixture 添加 `scope='module'`。
7.  重新运行 `pytest --setup-show test_fixtures.py`。有什么变化？
8.  对于练习 6 中的 fixture，将 `return <data>` 改为 `yield <data>`。
9.  在 `yield` 前后添加 `print` 语句。
10. 运行 `pytest -s -v test_fixtures.py`。输出是否合理？
11. 运行 `pytest --fixtures`。你能看到列出的 fixture 吗？
12. 如果尚未添加，请为其中一个 fixture 添加文档字符串。重新运行 `pytest --fixtures` 查看描述是否显示。

## 下一步

pytest 的 fixture 实现非常灵活，可以像积木一样用于构建测试的 setup 和 teardown。由于 fixture 如此灵活，我大量使用它们，尽可能将测试的 setup 工作推入 fixture 中。

在本章中，我们学习了自己编写的 pytest fixture，但 pytest 还提供了许多开箱即用的有用 fixture。我们将在下一章更详细地介绍一些内置 fixture。

# 第 4 章

## 内置 Fixture

在上一章中，你学习了什么是 fixture、如何编写它们，以及如何将它们用于测试数据以及 setup 和 teardown 代码。你还使用了 `conftest.py` 在多个测试文件的测试之间共享 fixture。

重用通用 fixture 是一个非常好的主意，因此 pytest 开发者在 pytest 中包含了一些常用的 fixture。pytest 预装的内置 fixture 可以帮助你轻松且一致地在测试中完成一些非常有用的事情。例如，pytest 包含可以处理临时目录和文件、访问命令行选项、在测试会话之间通信、验证输出流、修改环境变量以及检查警告的内置 fixture。内置 fixture 是对 pytest 核心功能的扩展。

本章我们将介绍一些内置 fixture：

- `tmp_path` 和 `tmp_path_factory`——用于临时目录
- `capsys`——用于捕获输出
- `monkeypatch`——用于更改环境或应用程序代码，类似于轻量级的 mock

这是一个很好的组合，向你展示了通过创造性地使用 fixture 可以获得的一些额外能力。我鼓励你通过阅读 `pytest --fixtures` 的输出来了解其他内置 fixture。

### 使用 `tmp_path` 和 `tmp_path_factory`

`tmp_path` 和 `tmp_path_factory` fixture 用于创建临时目录。`tmp_path` 函数作用域 fixture 返回一个 `pathlib.Path` 实例，指向一个在测试期间及之后一段时间内保留的临时目录。`tmp_path_factory` 会话作用域 fixture 返回一个 `TempPathFactory` 对象。

该对象有一个 `mktemp()` 函数，返回 Path 对象。你可以使用 `mktemp()` 创建多个临时目录。

使用方法如下：

```
ch4/test_tmp.py
def test_tmp_path(tmp_path):
    file = tmp_path / "file.txt"
    file.write_text("Hello")
    assert file.read_text() == "Hello"

def test_tmp_path_factory(tmp_path_factory):
    path = tmp_path_factory.mktemp("sub")
    file = path / "file.txt"
    file.write_text("Hello")
    assert file.read_text() == "Hello"
```

它们的用法几乎相同，但有以下区别：

- 使用 `tmp_path_factory` 时，必须调用 `mktemp()` 来获取目录。
- `tmp_path_factory` 是会话作用域。
- `tmp_path` 是函数作用域。

在上一章中，我们使用了标准库的 `tempfile.TemporaryDirectory` 来创建 `db` fixture：

```
ch4/conftest_from_ch3.py
from pathlib import Path
from tempfile import TemporaryDirectory

@pytest.fixture(scope="session")
def db():
    """CardsDB object connected to a temporary database"""
    with TemporaryDirectory() as db_dir:
        db_path = Path(db_dir)
        db_ = cards.CardsDB(db_path)
        yield db_
        db_.close()
```

让我们改用一个新的内置 fixture。因为我们的 `db` fixture 是会话作用域，所以不能使用 `tmp_path`，因为会话作用域的 fixture 不能使用函数作用域的 fixture。我们可以使用 `tmp_path_factory`：

```
ch4/conftest.py
@pytest.fixture(scope="session")
def db(tmp_path_factory):
    """CardsDB object connected to a temporary database"""
    db_path = tmp_path_factory.mktemp("cards_db")
    db_ = cards.CardsDB(db_path)
    yield db_
    db_.close()
```

很好。请注意，这也让我们能够移除两条导入语句，因为我们不再需要导入 `pathlib` 或 `tempfile`。

以下是两个相关的内置 fixture：

- *tmpdir*——类似于 `tmp_path`，但返回一个 `py.path.local` 对象。这个 fixture 在 pytest 中可用的时间远早于 `tmp_path`。`py.path.local` 出现于 `pathlib` 之前，后者是在 Python 3.4 中添加的。在 pytest 中，`py.path.local` 正在逐渐被弃用，转而推荐使用标准库的 `pathlib` 版本。因此，我建议使用 `tmp_path`。
- *tmpdir_factory*——类似于 `tmp_path_factory`，不同之处在于其 `mktemp` 函数返回的是 `py.path.local` 对象，而不是 `pathlib.Path` 对象。

所有 pytest 临时目录 fixture 的基础目录取决于系统和用户，并包含一个 `pytest-NUM` 部分，其中 `NUM` 在每个会话中递增。会话结束后，基础目录会保持原样，以便你在测试失败时进行检查。pytest 最终会清理它们。系统上只会保留最近的几个临时基础目录。

如果需要，你也可以通过 `pytest --basetemp=mydir` 指定自己的基础目录。

## 使用 capsys

有时，应用程序代码应该向标准输出（stdout）、标准错误（stderr）等输出内容。碰巧的是，Cards 示例项目有一个需要测试的命令行接口。

命令 `cards version` 应该输出版本号：

```
$ cards version
1.0.0
```

版本号也可以通过 API 获取：

```
$ python -i
>>> import cards
>>> cards.__version__
'1.0.0'
```

一种测试方法是使用 `subprocess.run()` 实际运行该命令，捕获输出，并将其与 API 中的版本号进行比较：

```
ch4/test_version.py
import subprocess

def test_version_v1():
    process = subprocess.run(
        ["cards", "version"], capture_output=True, text=True
    )
    output = process.stdout.rstrip()
    assert output == cards.__version__
```

`rstrip()` 用于移除换行符。（我从这个例子开始，因为有时调用子进程并读取输出是唯一的选择。然而，它是一个糟糕的 capsys 示例。）

`capsys` fixture 能够捕获对标准输出和标准错误的写入。我们可以直接调用 CLI 中实现此功能的方法，并使用 `capsys` 来读取输出：

```
ch4/test_version.py
import cards

def test_version_v2(capsys):
    cards.cli.version()
    output = capsys.readouterr().out.rstrip()
    assert output == cards.__version__
```

`capsys.readouterr()` 方法返回一个包含 `out` 和 `err` 的命名元组。我们只读取 `out` 部分，然后用 `rstrip()` 去除换行符。

`capsys` 的另一个特性是能够临时禁用 pytest 的正常输出捕获。pytest 通常会捕获你的测试和应用程序代码的输出。这包括 `print` 语句。

这里有一个小例子：

```
ch4/test_print.py
def test_normal():
    print("\nnormal print")
```

如果我们运行它，我们看不到任何输出：

```
$ cd /path/to/code/ch4
$ pytest test_print.py::test_normal
========================= test session starts ==========================
collected 1 item

test_print.py .                                              [100%]

========================== 1 passed in 0.00s ============================
```

pytest 捕获了所有输出。这有助于保持命令行会话的整洁。

然而，有时我们可能希望看到所有输出，即使是通过的测试。我们可以使用 `-s` 或 `--capture=no` 标志来实现：

```
$ pytest -s test_print.py::test_normal
============================= test session starts =============================
collected 1 item

test_print.py
> normal print
.

============================== 1 passed in 0.00s ==============================
```

pytest 然后会在最后显示失败测试的输出。

这是一个简单的失败测试：

```
ch4/test_print.py
def test_fail():
    print("\nprint in failing test")
    assert False
```

输出如下所示：

```
$ pytest test_print.py::test_fail
============================= test session starts =============================
collected 1 item

test_print.py F                                                     [100%]

================================= FAILURES ==================================
_________________________________ test_fail _________________________________

def test_fail():
    print("\nprint in failing test")
>       assert False
E       assert False

test_print.py:9: AssertionError
----------------------------- Captured stdout call -----------------------------
print in failing test
============================== short test summary info ===============================
FAILED test_print.py::test_fail - assert False
============================== 1 failed in 0.04s ================================
```

另一种始终包含输出的方法是使用 `capsys.disabled()`：

```
ch4/test_print.py
def test_disabled(capsys):
    with capsys.disabled():
        print("\ncapsys disabled print")
```

`with` 块中的输出将始终显示，即使没有 `-s` 标志：

```
$ pytest test_print.py::test_disabled
============================= test session starts =============================
collected 1 item
test_print.py
capsys disabled print
.
[100%]
============================== 1 passed in 0.00s ==============================
```

以下是相关的内置 fixture：

- `capfd`——类似于 `capsys`，但捕获文件描述符 1 和 2，这通常与标准输出和标准错误相同。
- `capsysbinary`——`capsys` 捕获文本，而 `capsysbinary` 捕获字节。
- `capfdbinary`——捕获文件描述符 1 和 2 上的字节。
- `caplog`——捕获使用 `logging` 包写入的输出。

## 使用 monkeypatch

在之前关于 `capsys` 的讨论中，我们使用了这段代码来测试 Cards 项目的输出：

```
ch4/test_version.py
import cards

def test_version_v2(capsys):
    cards.cli.version()
    output = capsys.readouterr().out.rstrip()
    assert output == cards.__version__
```

这很好地展示了如何使用 `capsys`，但这仍然不是我偏好的测试 CLI 的方式。Cards 应用程序使用了一个名为 Typer¹ 的库，它包含一个运行器功能，允许我们测试更多的代码，使其看起来更像一个命令行测试，保持在进程内，并为我们提供输出钩子。它的用法如下：

```
ch4/test_version.py
from typer.testing import CliRunner

def test_version_v3():
    runner = CliRunner()
    result = runner.invoke(cards.app, ["version"])
    output = result.output.rstrip()
    assert output == cards.__version__
```

我们将以这种输出测试方法作为起点，来完成对 Cards CLI 的其余测试。

1. https://pypi.org/project/typer

我通过测试 `cards version` 开始了 CLI 测试。从 `cards version` 开始很好，因为它不使用数据库。为了测试其余的 CLI，我们需要将数据库重定向到一个临时目录，就像我们在[使用 Fixture 进行设置和拆卸，第 33 页](Using Fixtures for Setup and Teardown, on page 33)中测试 API 时所做的那样。我们将为此使用 `monkeypatch`。

“猴子补丁”是在运行时对类或模块进行的动态修改。在测试期间，“猴子补丁”是一种方便的方式，可以接管应用程序代码运行时环境的一部分，并将输入依赖项或输出依赖项替换为更便于测试的对象或函数。内置的 `monkeypatch` fixture 允许你在单个测试的上下文中执行此操作。它用于修改对象、字典、环境变量、Python 搜索路径或当前目录。它就像是一个迷你版的 mock。当测试结束时，无论通过还是失败，原始未打补丁的代码都会被恢复，撤销补丁所做的所有更改。

在深入一些示例之前，这一切都显得有些抽象。在查看 API 之后，我们将看看 `monkeypatch` 在测试代码中是如何使用的。

`monkeypatch` fixture 提供以下函数：

- `setattr(target, name, value, raising=True)`——设置一个属性。
- `delattr(target, name, raising=True)`——删除一个属性。
- `setitem(dic, name, value)`——设置一个字典条目。
- `delitem(dic, name, raising=True)`——删除一个字典条目。
- `setenv(name, value, prepend=None)`——设置一个环境变量。
- `delenv(name, raising=True)`——删除一个环境变量。
- `syspath_prepend(path)`——将路径添加到 `sys.path` 的开头，`sys.path` 是 Python 的导入位置列表。
- `chdir(path)`——更改当前工作目录。

`raising` 参数告诉 pytest 如果项目不存在是否引发异常。`setenv()` 的 `prepend` 参数可以是一个字符。如果设置了它，环境变量的值将更改为 `value + prepend + <旧值>`。

我们可以使用 `monkeypatch` 通过几种方式将 CLI 重定向到临时目录以存放数据库。这两种方法都需要了解应用程序代码。让我们看看 `cli.get_path()` 方法：

## 参数化

在前几章中，我们探讨了自定义和内置夹具。本章我们将回到测试函数，研究如何将一个测试函数转化为多个测试用例，以更少的工作量实现更彻底的测试。我们将通过*参数化*来实现这一点。

参数化测试指的是为测试函数添加参数，并传入多组参数以创建新的测试用例。我们将按照选择顺序，介绍在pytest中实现参数化测试的三种方法：

- 参数化函数
- 参数化夹具
- 使用名为`pytest_generate_tests`的钩子函数

我们将通过使用这三种方法解决同一个参数化问题来进行对比；然而，正如你将看到的，有时某种解决方案会比其他方案更受青睐。

不过，在真正深入探讨如何使用参数化之前，我们将先看看通过参数化可以避免的冗余代码。然后我们将介绍三种参数化方法。完成后，你将能够编写简洁、易读的测试代码，测试大量的测试用例。

> **Parametrize 还是 Parameterize？**
>
> 英语中这个词有多种拼写方式：parametrize、parameterize、parametrise、parameterise。区别在于“s”与“z”的使用，以及“t”和“r”之间是否带有“e”。

## 下一步

到目前为止，我们使用的所有测试函数都只运行一次。在下一章中，我们将探索几种让测试函数使用不同数据或不同环境多次运行的方法。这是一种无需编写更多测试就能更彻底测试的绝佳方式。

## 复习

在本章中，我们探讨了`tmp_path`、`tmp_path_factory`、`capsys`和`monkeypatch`内置夹具：

- `tmp_path`和`tmp_path_factory`夹具用于创建临时目录。`tmp_path`是函数作用域，而`tmp_path_factory`是会话作用域。本章未涉及的相关夹具是`tmpdir`和`tmpdir_factory`。
- `capsys`可用于捕获标准输出和标准错误。它也可用于临时关闭输出捕获。相关夹具包括`capsysbinary`、`capfd`、`capfdbinary`和`caplog`。
- `monkeypatch`可用于修改应用程序代码或环境。我们将其与Cards应用程序一起使用，将数据库位置重定向到使用`tmp_path`创建的临时目录。
- 你可以通过`pytest --fixtures`阅读关于这些及其他夹具的信息。

## 练习

尽可能使用内置夹具是简化自身测试代码的好方法。下面的练习旨在让你体验使用`tmp_path`和`monkeypatch`这两个超级方便且常用的内置夹具。

看看这个写入文件的脚本：

```python
# ch4/hello_world.py
def hello():
    with open("hello.txt", "w") as f:
        f.write("Hello World!\n")

if __name__ == "__main__":
    hello()
```

1.  编写一个不使用夹具的测试，验证`hello()`是否将正确内容写入`hello.txt`。
2.  编写第二个使用夹具的测试，利用临时目录和`monkeypatch.chdir()`。
3.  添加一个打印语句以查看临时目录的位置。测试运行后手动检查`hello.txt`文件。pytest在测试运行后会保留临时目录一段时间以帮助调试。
4.  注释掉两个测试中对`hello()`的调用并重新运行。它们都失败了吗？如果没有，为什么？

## 剩余的内置夹具

在本章中，我们探讨了`tmp_path`、`tmp_path_factory`、`capsys`和`monkeypatch`内置夹具。还有相当多其他的内置夹具。有些我们将在本书的其他部分讨论。其他的则留给读者在需要时自行研究。

以下是截至本版编写时，pytest附带的剩余内置夹具列表：

- `capfd`、`capfdbinary`、`capsysbinary`——`capsys`的变体，适用于文件描述符和/或二进制输出
- `caplog`——类似于`capsys`等；用于处理通过Python日志系统创建的消息
- `cache`——用于在pytest运行之间存储和检索值。此夹具最有用的部分是它允许使用`--last-failed`、`--failed-first`和类似标志。
- `doctest_namespace`——如果你喜欢使用pytest运行doctest风格的测试，这会很有用
- `pytestconfig`——用于获取配置值、插件管理器和插件钩子
- `record_property`、`record_testsuite_property`——用于向测试或测试套件添加额外属性。对于向XML报告添加数据以供持续集成工具使用特别有用。
- `recwarn`——用于测试警告消息
- `request`——用于提供关于正在执行的测试函数的信息。最常用于夹具参数化期间。
- `pytester`、`testdir`——用于提供临时测试目录以帮助运行和测试pytest插件。`pytester`是基于pathlib的替代品，取代了基于`py.path`的`testdir`。
- `tmpdir`、`tmpdir_factory`——类似于`tmp_path`和`tmp_path_factory`；用于返回`py.path.local`对象而不是`pathlib.Path`对象

我们将在剩余章节中探讨其中许多夹具。你可以通过运行`pytest --fixtures`找到内置夹具的完整列表，该命令还提供了相当好的描述。你也可以在pytest在线文档中找到更多信息。²

> 2. https://docs.pytest.org/en/latest/reference/fixtures.html

## 可测试性设计

可测试性设计是借鉴自硬件设计者的概念，特别是那些开发集成电路的设计者。这个概念很简单，就是你为软件添加功能，使其更容易测试。在某些情况下，这可能意味着未记录的API或为发布而关闭的API部分。在其他情况下，API被扩展并公开。

就Cards配置命令返回数据库位置以及支持CARDS_DB_DIR环境变量而言，这些添加明确是为了使代码更容易测试。它们对最终用户也可能有用。至少，用户了解它们并无害处，因此它们被保留为公共API的一部分。

## 测试Cards配置命令

这是告诉其余CLI代码数据库位置的方法。我们可以修补整个函数、修补pathlib.Path().home()，或者设置环境变量CARDS_DB_DIR。

我们将使用cards config命令测试这些修改，该命令方便地返回数据库位置：

```
$ cards config
/Users/okken/cards_db
```

在我们开始之前，我们将多次调用runner.invoke()来调用cards，因此让我们将该代码放入一个名为run_cards()的辅助函数中：

```python
# ch4/test_config.py
from typer.testing import CliRunner
import cards

def run_cards(*params):
    runner = CliRunner()
    result = runner.invoke(cards.app, params)
    return result.output.rstrip()

def test_run_cards():
    assert run_cards("version") == cards.__version__
```

请注意，我为我们的辅助函数包含了一个测试函数，只是为了确保我做对了。

首先，让我们尝试修补整个get_path函数：

```python
# ch4/test_config.py
def test_patch_get_path(monkeypatch, tmp_path):
    def fake_get_path():
        return tmp_path

    monkeypatch.setattr(cards.cli, "get_path", fake_get_path)
    assert run_cards("config") == str(tmp_path)
```

与模拟类似，猴子补丁需要一点思维转变才能正确设置一切。函数get_path是cards.cli的一个属性。我们想用fake_get_path替换它。因为get_path是一个可调用函数，我们必须用另一个可调用函数替换它。我们不能只用`tmp_path`替换它，因为`tmp_path`是一个不可调用的pathlib.Path对象。

如果我们想改为替换pathlib.Path中的home()方法，这是一个类似的补丁：

```python
# ch4/test_config.py
def test_patch_home(monkeypatch, tmp_path):
    full_cards_dir = tmp_path / "cards_db"

    def fake_home():
        return tmp_path

    monkeypatch.setattr(cards.cli.pathlib.Path, "home", fake_home)
    assert run_cards("config") == str(full_cards_dir)
```

因为cards.cli导入了pathlib，我们必须修补cards.cli.pathlib.Path的home属性。

说真的，如果你开始更多地使用猴子补丁和/或模拟，会发生几件事：

- 你会开始理解这一点。
- 你会开始尽可能避免使用模拟和猴子补丁。

让我们希望环境变量补丁不那么复杂：

```python
# ch4/test_config.py
def test_patch_env_var(monkeypatch, tmp_path):
    monkeypatch.setenv("CARDS_DB_DIR", str(tmp_path))
    assert run_cards("config") == str(tmp_path)
```

看，它确实不那么复杂。不过，我作弊了。我设置代码的方式使得这个环境变量本质上是Cards API的一部分，这样我就可以在测试中使用它。

## get_path函数

```python
cards_proj/src/cards/cli.py
def get_path():
    db_path_env = os.getenv("CARDS_DB_DIR", "")
    if db_path_env:
        db_path = pathlib.Path(db_path_env)
    else:
        db_path = pathlib.Path.home() / "cards_db"
    return db_path
```

## 参数化：Parametrize 还是 Parameterize？

pytest 使用一种拼写方式：parametrize。但是，如果你不小心用了其他形式，pytest 会生成如下错误信息：

“E Failed: Unknown 'parameterize' mark, did you mean 'parametrize'?”

这很有帮助。

## 不使用参数化进行测试

将一些值传入函数并检查输出以确保其正确，是软件测试中的常见模式。然而，仅用一组值调用一次函数并进行一次正确性检查，不足以对大多数函数进行充分测试。参数化测试是一种将多组数据通过同一个测试传递，并让 pytest 报告是否有任何一组数据失败的方法。

为了帮助理解参数化测试试图解决的问题，让我们为 `finish()` API 方法编写一些测试：

```
cards_proj/src/cards/api.py
def finish(self, card_id: int):
    """Set a card state to 'done'."""
    self.update_card(card_id, Card(state="done"))
```

应用程序中使用的状态有 "todo"、"in prog" 和 "done"，此方法将卡片状态设置为 "done"。

为了测试这一点，我们可以

- 创建一个 Card 对象并将其添加到数据库中，这样我们就有了一个 Card 可以操作，
- 调用 finish()，以及
- 确保最终状态是 "done"。

一个变量是 Card 的起始状态。它可能是 "todo"、"in prog"，或者已经是 "done"。

让我们测试所有三种情况。这是一个开始：

```
ch5/test_finish.py
from cards import Card

def test_finish_from_in_prog(cards_db):
    index = cards_db.add_card(Card("second edition", state="in prog"))
    cards_db.finish(index)
    card = cards_db.get_card(index)
    assert card.state == "done"
```

```
def test_finish_from_done(cards_db):
    index = cards_db.add_card(Card("write a book", state="done"))
    cards_db.finish(index)
    card = cards_db.get_card(index)
    assert card.state == "done"
```

```
def test_finish_from_todo(cards_db):
    index = cards_db.add_card(Card("create a course", state="todo"))
    cards_db.finish(index)
    card = cards_db.get_card(index)
    assert card.state == "done"
```

这些测试函数非常相似。唯一的区别是起始状态和摘要。因为我们只有三种状态，所以本质上将相同的代码写三次并不是特别糟糕，但这确实看起来有点浪费。

让我们运行它：

```
$ cd /path/to/code/ch5
$ pytest -v test_finish.py
============================= test session starts =============================
collected 3 items

test_finish.py::test_finish_from_todo PASSED                          [ 33%]
test_finish.py::test_finish_from_in_prog PASSED                        [ 66%]
test_finish.py::test_finish_from_done PASSED                           [100%]

============================== 3 passed in 0.05s ===============================
```

减少冗余代码的一种方法是将它们合并到同一个函数中，像这样：

```
ch5/test_finish_combined.py
from cards import Card

def test_finish(cards_db):
    for c in [
        Card("write a book", state="done"),
        Card("second edition", state="in prog"),
        Card("create a course", state="todo"),
    ]:
        index = cards_db.add_card(c)
        cards_db.finish(index)
        card = cards_db.get_card(index)
        assert card.state == "done"
```

这勉强可以工作，但存在问题。看看这个测试：

```
$ pytest test_finish_combined.py
============================= test session starts =============================
collected 1 item
test_finish_combined.py .                                                [100%]
============================== 1 passed in 0.01s ===============================
```

它通过了，我们消除了冗余代码。太棒了！但是，还有其他问题：

- 我们报告了一个测试用例，而不是三个。
- 如果其中一个测试用例失败，我们实际上不知道是哪一个，除非查看回溯信息或其他调试信息。
- 如果其中一个测试用例失败，失败之后的测试用例将不会运行。pytest 在断言失败时会停止运行测试。

pytest 参数化非常适合解决这类测试问题。我们将从函数参数化开始，然后是 fixture 参数化，最后以 `pytest_generate_tests` 结束。

## 参数化函数

要参数化测试函数，请在测试定义中添加参数，并使用 `@pytest.mark.parametrize()` 装饰器定义要传递给测试的参数集，如下所示：

```
ch5/test_func_param.py
import pytest
from cards import Card

@pytest.mark.parametrize(
    "start_summary, start_state",
    [
        ("write a book", "done"),
        ("second edition", "in prog"),
        ("create a course", "todo"),
    ],
)
def test_finish(cards_db, start_summary, start_state):
    initial_card = Card(summary=start_summary, state=start_state)
    index = cards_db.add_card(initial_card)

    cards_db.finish(index)
    card = cards_db.get_card(index)
    assert card.state == "done"
```

`test_finish()` 函数现在除了原有的 `cards_db` fixture 作为参数外，还有两个新参数：`start_summary` 和 `start_state`。这些直接对应于 `@pytest.mark.parametrize()` 的第一个参数。

`@pytest.mark.parametrize()` 的第一个参数是参数名称的列表。它们是字符串，可以是实际的字符串列表，如 `["start_summary", "start_state"]`，也可以是逗号分隔的字符串，如 `"start_summary, start_state"`。`@pytest.mark.parametrize()` 的第二个参数是我们的测试用例列表。列表中的每个元素都是一个测试用例，由一个元组或列表表示，其中包含传递给测试函数的每个参数的一个元素。

pytest 将为每个 `(start_summary, start_state)` 对运行一次此测试，并将每个报告为单独的测试：

```
$ pytest -v test_func_param.py::test_finish
============================= test session starts =============================
collected 3 items

test_func_param.py::test_finish[write a book-done] PASSED          [ 33%]
test_func_param.py::test_finish[second edition-in prog] PASSED    [ 66%]
test_func_param.py::test_finish[create a course-todo] PASSED      [100%]

============================== 3 passed in 0.05s ===============================
```

这种 `parametrize()` 的用法满足了我们的目的。然而，对于这个测试来说，为每个测试用例更改摘要实际上并不重要。因此，为每个测试用例更改它确实增加了一些不必要的复杂性。

让我们将参数化更改为仅 `start_state`，看看语法如何变化：

```
ch5/test_func_param.py
@pytest.mark.parametrize("start_state", ["done", "in prog", "todo"])
def test_finish_simple(cards_db, start_state):
    c = Card("write a book", state=start_state)
    index = cards_db.add_card(c)
    cards_db.finish(index)
    card = cards_db.get_card(index)
    assert card.state == "done"
```

它仍然是基本相同的测试。参数的“列表”只有一个参数 `"start_state"`。测试用例列表现在只包含单个参数的值。函数定义不再包含 `start_summary` 参数。我们只是将起始摘要硬编码到了 `Card("write a book", state=start_state)` 调用中。

现在当我们运行它时，它专注于我们关心的变化：

```
$ pytest -v test_func_param.py::test_finish_simple
============================= test session starts =============================
collected 3 items

test_func_param.py::test_finish_simple[done] PASSED                       [ 33%]
test_func_param.py::test_finish_simple[in prog] PASSED                    [ 66%]
test_func_param.py::test_finish_simple[todo] PASSED                       [100%]

============================== 3 passed in 0.05s ===============================
```

查看两个示例输出的差异，我们看到现在只列出了起始状态："todo"、"in prog" 和 "done"。在第一个示例中，pytest 显示了两个参数的值，用破折号（-）分隔。当只有一个参数变化时，不需要破折号。

在测试代码和输出中，我们都将注意力集中在不同的起始状态上。在测试代码中，这一点很微妙，我经常忍不住添加比必要更多的参数。然而，输出的变化是显著的。从输出中可以非常清楚地看到测试用例之间的差异。当测试用例失败时，这种输出的清晰度非常有帮助。它将使你能够更快地聚焦于与测试失败相关的重要变化。

我们可以使用 fixture 参数化而不是函数参数化来编写相同的测试。它的工作原理基本相同，但语法不同。

## 参数化 Fixtures

当我们使用函数参数化时，pytest 为我们提供的每组参数值分别调用一次我们的测试函数。使用 fixture 参数化，我们将这些参数转移到一个 fixture 中。然后 pytest 将为我们提供的每组值分别调用一次该 fixture。然后，在下游，每个依赖于该 fixture 的测试函数将被调用，每个 fixture 值调用一次。

此外，语法也不同：

```
ch5/test_fix_param.py
@pytest.fixture(params=["done", "in prog", "todo"])
def start_state(request):
    return request.param

def test_finish(cards_db, start_state):
    c = Card("write a book", state=start_state)
    index = cards_db.add_card(c)
    cards_db.finish(index)
    card = cards_db.get_card(index)
    assert card.state == "done"
```

实际发生的情况是，pytest 最终会调用 `start_state()` 三次，每次对应 `params` 中的一个值。`params` 的每个值都会保存到 `request.param` 中供 fixture 使用。在 `start_state()` 内部，我们可以编写依赖于参数值的代码。不过，在这个例子中，我们只是返回了参数值。

`test_finish()` 函数与我们在函数参数化中使用的 `test_finish_simple()` 函数完全相同，只是没有 `parametrize` 装饰器。因为它将 `start_state` 作为参数，pytest 将为传递给 `start_state()` fixture 的每个值调用一次该函数。所有这些完成后，输出看起来与之前相同：

```
$ pytest -v test_fix_param.py
============================= test session starts =============================
collected 3 items

test_fix_param.py::test_finish[done] PASSED                          [ 33%]
test_fix_param.py::test_finish[in prog] PASSED                        [ 66%]
test_fix_param.py::test_finish[todo] PASSED                           [100%]

============================== 3 passed in 0.05s ===============================
```

这很酷。看起来就像函数参数化的例子一样。

乍一看，fixture 参数化的目的与函数参数化几乎相同，只是代码多了一点。但在某些情况下，fixture 参数化是有益的。

fixture 参数化的好处在于，它可以让 fixture 为每组参数运行一次。如果你有需要为每个测试用例运行的 setup 或 teardown 代码——比如不同的数据库连接，或不同的文件内容，或其他什么——这会很有用。

它还有一个好处是，许多测试函数可以使用同一组参数运行。所有使用 `start_state` fixture 的测试都会被调用三次，每次对应一个起始状态。

fixture 参数化也是思考同一问题的另一种方式。即使在测试 `finish()` 的情况下，如果我从“相同测试，不同数据”的角度思考，我通常会倾向于函数参数化。但如果我从“相同测试，不同起始状态”的角度思考，我就会倾向于 fixture 参数化。

## 使用 `pytest_generate_tests` 进行参数化

第三种参数化方式是使用一个名为 `pytest_generate_tests` 的钩子函数。钩子函数通常被插件用来改变 pytest 的正常操作流程。但我们可以在测试文件和 `conftest.py` 文件中使用许多这样的函数。

使用 `pytest_generate_tests` 实现与之前相同的流程如下所示：

```
ch5/test_gen.py
from cards import Card

def pytest_generate_tests(metafunc):
    if "start_state" in metafunc.fixturenames:
        metafunc.parametrize("start_state", ["done", "in prog", "todo"])

def test_finish(cards_db, start_state):
    c = Card("write a book", state=start_state)
    index = cards_db.add_card(c)
    cards_db.finish(index)
    card = cards_db.get_card(index)
    assert card.state == "done"
```

`test_finish()` 函数没有改变。我们只是改变了 pytest 在每次调用测试时为 `initial_state` 填充值的方式。

我们提供的 `pytest_generate_tests` 函数会在 pytest 构建其要运行的测试列表时被调用。`metafunc` 对象包含大量信息，¹ 但我们只用它来获取参数名称并生成参数化。

当我们运行它时，这种形式看起来很熟悉：

```
$ pytest -v test_gen.py
============================= test session starts =============================
collected 3 items

test_gen.py::test_finish[done] PASSED                       [ 33%]
test_gen.py::test_finish[in prog] PASSED                    [ 66%]
test_gen.py::test_finish[todo] PASSED                       [100%]

============================== 3 passed in 0.06s ===============================
```

`pytest_generate_tests` 函数实际上非常强大。这个例子是一个简单的案例，用于匹配之前参数化方法的功能。然而，如果我们想在测试收集阶段以有趣的方式修改参数化列表，`pytest_generate_tests` 就特别有用了。

以下是一些可能性：

- 我们可以基于命令行标志来构建参数化列表，因为 `metafunc` 让我们可以访问 `metafunc.config.getoption("--someflag")`。也许我们添加一个 `--excessive` 标志来测试更多值，或者一个 `--quick` 标志来只测试少数几个。
- 一个参数的参数化列表可以基于另一个参数的存在。例如，对于请求两个相关参数的测试函数，我们可以用一组与测试只请求其中一个参数时不同的值来对它们进行参数化。
- 我们可以使用 `metafunc.parametrize("planet, moon", [(['Earth', 'Moon'), ('Mars', 'Deimos'), ('Mars', 'Phobos'), ...])` 同时对两个相关参数进行参数化，例如。

现在我们已经看到了三种参数化测试的方法。虽然在 `finish()` 示例中，我们只是用它从一个测试函数创建三个测试用例，但参数化有可能生成大量的测试用例。在下一节中，我们将看看如何使用 `-k` 标志来选择子集。

## 使用关键字选择测试用例

参数化技术在快速创建大量测试用例方面非常有效。因此，能够运行测试的一个子集通常是有益的。我们最初在[第25页的“运行测试子集”](Running a Subset of Tests, on page 25)中介绍了 `-k`，但让我们在这里使用它，因为本章中有相当多的测试用例：

```
$ pytest -v
============================= test session starts =============================
collected 16 items

test_finish.py::test_finish_from_in_prog PASSED                          [  6%]
test_finish.py::test_finish_from_done PASSED                             [ 12%]
test_finish.py::test_finish_from_todo PASSED                             [ 18%]
test_finish_combined.py::test_finish PASSED                              [ 25%]
test_fix_param.py::test_finish[done] PASSED                             [ 31%]
test_fix_param.py::test_finish[in prog] PASSED                          [ 37%]
test_fix_param.py::test_finish[todo] PASSED                             [ 43%]
test_func_param.py::test_finish[write a book-done] PASSED               [ 50%]
test_func_param.py::test_finish[second edition-in prog] PASSED          [ 56%]
test_func_param.py::test_finish[create a course-todo] PASSED            [ 62%]
test_func_param.py::test_finish_simple[done] PASSED                     [ 68%]
test_func_param.py::test_finish_simple[in prog] PASSED                  [ 75%]
test_func_param.py::test_finish_simple[todo] PASSED                     [ 81%]
test_gen.py::test_finish[done] PASSED                                   [ 87%]
test_gen.py::test_finish[in prog] PASSED                                [ 93%]
test_gen.py::test_finish[todo] PASSED                                   [100%]

============================== 16 passed in 0.05s ===============================
```

我们可以使用 `-k todo` 运行所有“todo”用例：

```
$ pytest -v -k todo
============================= test session starts =============================
collected 16 items / 11 deselected / 5 selected

test_finish.py::test_finish_from_todo PASSED [ 20%]
test_fix_param.py::test_finish[todo] PASSED [ 40%]
test_func_param.py::test_finish[create a course-todo] PASSED [ 60%]
test_func_param.py::test_finish_simple[todo] PASSED [ 80%]
test_gen.py::test_finish[todo] PASSED [100%]
============================== 5 passed, 11 deselected in 0.02s ==============================
```

如果我们想排除包含“play”或“create”的测试用例，可以进一步缩小范围：

```
$ pytest -v -k "todo and not (play or create)"
============================== test session starts ===============================
collected 16 items / 12 deselected / 4 selected

test_finish.py::test_finish_from_todo PASSED [ 25%]
test_fix_param.py::test_finish[todo] PASSED [ 50%]
test_func_param.py::test_finish_simple[todo] PASSED [ 75%]
test_gen.py::test_finish[todo] PASSED [100%]
============================== 4 passed, 12 deselected in 0.02s ==============================
```

我们可以选择单个测试函数，这将运行它的所有参数化版本：

```
$ pytest -v "test_func_param.py::test_finish"
============================== test session starts ===============================
collected 3 items

test_func_param.py::test_finish[write a book-done] PASSED [ 33%]
test_func_param.py::test_finish[second edition-in prog] PASSED [ 66%]
test_func_param.py::test_finish[create a course-todo] PASSED [100%]
============================== 3 passed in 0.02s ================================
```

我们也可以只选择一个测试用例：

```
$ pytest -v "test_func_param.py::test_finish[write a book-done]"
============================== test session starts ===============================
collected 1 item

test_func_param.py::test_finish[write a book-done] PASSED [100%]
============================== 1 passed in 0.01s ================================
```

> **使用引号**
在选择要运行的参数化测试时，包含引号是一个非常好的主意，因为破折号、方括号和空格可能会干扰命令行 shell。

很高兴看到所有正常的子集工具都适用于参数化测试。这些不是新技术，但我发现在运行和调试参数化测试时，我经常使用它们。

¹ https://docs.pytest.org/en/latest/reference.html#metafunc

## 复习

本章我们探讨了三种参数化测试的方法：

-   当我们应用 `@pytest.mark.parametrize()` 装饰器时，可以对测试函数进行参数化，从而创建多个测试用例。
-   我们可以使用 `@pytest.fixture(params=())` 对固件进行参数化。如果固件需要根据参数值执行不同的工作，这会很有帮助。
-   我们可以使用 `pytest_generate_tests` 生成复杂的参数化集合。

我们还了解了如何使用 `pytest -k` 运行参数化测试用例的子集。

然而，尽管本章涵盖的参数化技术功能强大，但当你开始在自己的测试中使用参数化时，可能会遇到更复杂的参数集需求，例如需要：

-   使用所有三种技术对多个参数进行参数化，
-   组合使用这些技术，
-   使用列表和生成器进行参数化，
-   创建自定义标识符（在使用对象值进行参数化时尤其有用），或者
-   使用间接参数化。

我们将在[第16章 高级参数化，第221页](第16章 高级参数化，第221页)中介绍这些高级场景。

## 练习

我注意到，当人们开始使用参数化时，许多人倾向于偏爱他们最先学到的技术——通常是函数参数化——而很少使用其他方法。

通过完成这些练习，你将学会这三种技术是多么简单易用。然后，在你自己的测试中，你将能够从三种工具中进行选择，并挑选出当时对你最有用的那一个。

我们已经测试了 `finish()`。但还有另一个类似的 API 方法需要测试，即 `start()`：

```python
def start(self, card_id: int):
    """Set a card state to 'in prog'."""
    self.update_card(card_id, Card(state="in prog"))
```

让我们为它构建一些参数化测试：

1.  编写三个测试函数，确保任何起始状态在调用 start() 后都会变为 "in prog"：
    -   test_start_from_done()
    -   test_start_from_in_prog()
    -   test_start_from_todo()
2.  编写一个 test_start() 函数，使用函数参数化来测试这三个测试用例。
3.  使用固件参数化重写 test_start()。
4.  使用 pytest_generate_tests 重写 test_start()。

对于练习3和练习4，如果你将 test_start() 函数与 test_finish() 放在同一个文件中，你可以重用 start_state 固件和 pytest_generate_tests 的实现。

共享的固件，即使是参数化的固件，以及 pytest_generate_tests 也可以放在 conftest.py 中，并在多个测试文件之间共享。然而，在我们的情况下，如果我们尝试将 start_state 固件和一个参数化 start_state 的 pytest_generate_tests 钩子函数放在 conftest.py 中，它将无法工作。pytest 会注意到冲突并给出重复的 'start_state' 错误。当然，这通常不是问题，因为我们通常不会使用两种方法来参数化同一个参数。

## 下一步

本章的重点是参数化。你学到的第一种技术是使用 @pytest.mark.parametrize。parametrize 只是 pytest 提供的众多内置标记之一。在下一章中，你将了解更多标记，以及如何使用标记来选择要运行的测试子集。到目前为止，你已经使用了几种技术来运行测试子集。你可以指定一个特定的测试、类、文件或测试目录来运行它们。你刚刚还学会了如何使用关键字来选择测试。标记是另一种方式。

## 第6章

## 标记

在 pytest 中，*标记* 是一种告诉 pytest 某个特定测试有特殊之处的方式。你可以把它们想象成标签或标记。如果某些测试运行缓慢，你可以用 `@pytest.mark.slow` 标记它们，并在你赶时间时让 pytest 跳过这些测试。你可以从测试套件中挑选出一些测试，用 `@pytest.mark.smoke` 标记它们，并在持续集成系统中作为测试管道的第一阶段运行这些测试。实际上，出于任何你可能需要分离某些测试的原因，你都可以使用标记。

pytest 包含一些内置标记，用于修改测试运行的行为。我们已经在[参数化函数，第64页](参数化函数，第64页)中使用过一个，即 `@pytest.mark.parametrize`。除了我们可以创建并添加到测试中的自定义标签式标记外，内置标记会告诉 pytest 对标记的测试执行特殊操作。

在本章中，我们将探讨两种类型的标记：改变行为的内置标记，以及我们可以创建的用于选择要运行哪些测试的自定义标记。我们还可以使用标记向测试使用的固件传递信息。我们也将对此进行探讨。

## 使用内置标记

pytest 的内置标记用于修改测试运行的行为。我们在上一章探讨了 `@pytest.mark.parametrize()`。以下是截至 pytest 6 的 pytest 内置标记的完整列表：

-   `@pytest.mark.filterwarnings(warning)`：此标记为给定测试添加一个警告过滤器。
-   `@pytest.mark.skip(reason=None)`：此标记跳过测试，并可提供可选的原因。
-   `@pytest.mark.skipif(condition, ..., *, reason)`：如果任何条件为 True，则此标记跳过测试。
-   `@pytest.mark.xfail(condition, ..., *, reason, run=True, raises=None, strict=xfail_strict)`：此标记告诉 pytest 我们预期测试会失败。
-   `@pytest.mark.parametrize(argnames, argvalues, indirect, ids, scope)`：此标记多次调用测试函数，依次传入不同的参数。
-   `@pytest.mark.usefixtures(fixturename1, fixturename2, ...)`：此标记将测试标记为需要所有指定的固件。

这些是最常用的内置标记：

-   `@pytest.mark.parametrize()`
-   `@pytest.mark.skip()`
-   `@pytest.mark.skipif()`
-   `@pytest.mark.xfail()`

我们在上一章使用了 `parametrize()`。让我们通过一些示例来看看其他三个是如何工作的。

## 使用 pytest.mark.skip 跳过测试

skip 标记允许我们跳过一个测试。假设我们正在考虑在未来版本的 Cards 应用程序中添加排序功能，因此我们希望 Card 类支持比较。我们编写一个使用 < 比较 Card 对象的测试，如下所示：

```python
# ch6/builtins/test_less_than.py
from cards import Card

def test_less_than():
    c1 = Card("a task")
    c2 = Card("b task")
    assert c1 < c2

def test_equality():
    c1 = Card("a task")
    c2 = Card("a task")
    assert c1 == c2
```

它失败了：

```
$ cd /path/to/code/ch6/builtins
$ pytest --tb=short test_less_than.py
========================= test session starts ==========================
collected 2 items

test_less_than.py F.                                              [100%]

============================= FAILURES =============================
_________________________ test_less_than __________________________
test_less_than.py:6: in test_less_than
    assert c1 < c2
E   TypeError: '<' not supported between instances of 'Card' and 'Card'
========================= short test summary info ==========================
FAILED test_less_than.py::test_less_than - TypeError: '<' not support...
========================= 1 failed, 1 passed in 0.13s ==========================
```

现在，失败并不是软件的缺陷；只是我们还没有完成这个功能。那么我们该如何处理这个测试呢？

一个选项是跳过它。让我们这样做：

```python
# ch6/builtins/test_skip.py
import pytest

@pytest.mark.skip(reason="Card doesn't support < comparison yet")
def test_less_than():
    c1 = Card("a task")
    c2 = Card("b task")
    assert c1 < c2
```

`@pytest.mark.skip()` 标记告诉 pytest 跳过该测试。原因是可选的，但列出原因对于后续维护很重要。

当我们运行被跳过的测试时，它们会显示为 s：

```
$ pytest test_skip.py
============================= test session starts =============================
collected 2 items
test_skip.py s.                                                     [100%]
========================= 1 passed, 1 skipped in 0.03s ==========================
```

或者在详细模式下显示为 SKIPPED：

```
$ pytest -v -ra test_skip.py
============================= test session starts =============================
collected 2 items
test_skip.py::test_less_than SKIPPED (Card doesn't support <...) [ 50%]
test_skip.py::test_equality PASSED                                      [100%]
========================= short test summary info ==========================
SKIPPED [1] test_skip.py:6: Card doesn't support < comparison yet
========================= 1 passed, 1 skipped in 0.03s ==========================
```

底部的额外行列出了我们在标记中给出的原因，这是因为我们在命令行中使用了 `-ra` 标志。`-r` 标志告诉 pytest 在会话结束时报告不同测试结果的原因。你给它一个代表你想要更多报告的结果类型的单个字符。

关于信息。默认显示与传入 `-rfE` 相同：`f` 表示失败的测试；`E` 表示错误。你可以通过 `pytest --help` 查看完整列表。

`-ra` 中的 `a` 代表“除通过外的所有”。因此 `-ra` 标志是最有用的，因为我们几乎总是想知道某些测试未通过的原因。

我们也可以更具体，仅在满足特定条件时才跳过测试。接下来让我们看看如何操作。

## 使用 pytest.mark.skipif 条件性跳过测试

假设我们知道在 Cards 应用程序的 1.x.x 版本中不会支持排序功能，但在 2.x.x 版本中会支持。我们可以告诉 pytest 跳过所有低于 2.x.x 版本的 Cards 测试，如下所示：

```
ch6/builtins/test_skipif.py
import cards
from packaging.version import parse

@pytest.mark.skipif(
    parse(cards.__version__).major < 2,
    reason="Card < comparison not supported in 1.x",
)
def test_less_than():
    c1 = Card("a task")
    c2 = Card("b task")
    assert c1 < c2
```

`skipif` 标记允许你传入任意数量的条件，如果其中任何一个条件为真，测试就会被跳过。在我们的例子中，我们使用 `packaging.version.parse` 来提取主版本号并与数字 2 进行比较。

此示例使用了一个名为 `packaging` 的第三方包。如果你想尝试此示例，请先运行 `pip install packaging`。`version.parse` 只是其中众多便捷工具之一。更多信息请参阅 `packaging` 文档¹。

使用 `skip` 和 `skipif` 标记时，测试实际上并未运行。如果我们无论如何都想运行测试，可以使用 `xfail`。

我们可能想使用 `skipif` 的另一个原因是，如果我们的测试需要在不同操作系统上以不同方式编写。我们可以为每个操作系统编写单独的测试，并在不适用的操作系统上跳过它们。

1. https://packaging.pypa.io/en/latest/version.html

## 使用 pytest.mark.xfail 预期测试失败

如果我们想运行所有测试，包括那些我们知道会失败的测试，可以使用 `xfail` 标记。

以下是 `xfail` 的完整签名：

```
@pytest.mark.xfail(condition, ..., *, reason, run=True,
raises=None, strict=xfail_strict)
```

此标记的第一组参数与 `skipif` 相同。默认情况下，测试无论如何都会运行，但可以通过设置 `run=False` 使用 `run` 参数告诉 pytest 不运行测试。`raises` 参数允许你提供一个异常类型或异常类型元组，这些异常将导致 `xfail`。任何其他异常都会导致测试失败。`strict` 告诉 pytest，通过的测试应标记为 `XPASS`（`strict=False`）还是 `FAIL`（`strict=True`）。

让我们看一个例子：

```
ch6/builtins/test_xfail.py
@pytest.mark.xfail(
    parse(cards.__version__).major < 2,
    reason="Card < comparison not supported in 1.x",
)
def test_less_than():
    c1 = Card("a task")
    c2 = Card("b task")
    assert c1 < c2

@pytest.mark.xfail(reason="XPASS demo")
def test_xpass():
    c1 = Card("a task")
    c2 = Card("a task")
    assert c1 == c2

@pytest.mark.xfail(reason="strict demo", strict=True)
def test_xfail_strict():
    c1 = Card("a task")
    c2 = Card("a task")
    assert c1 == c2
```

这里有三个测试：一个我们知道会失败，两个我们知道会通过。这些测试演示了使用 `xfail` 的失败和通过情况，以及使用 `strict` 的效果。第一个示例还使用了可选的 `condition` 参数，其工作方式类似于 `skipif` 的条件。

运行时它们看起来像这样：

```
$ pytest -v -ra test_xfail.py
============================= test session starts =============================
collected 3 items

test_xfail.py::test_less_than XFAIL (Card < comparison not s...) [ 33%]
test_xfail.py::test_xpass XPASS (XPASS demo)                  [ 66%]
test_xfail.py::test_xfail_strict FAILED                       [100%]

================================= FAILURES ==================================
___________________________ test_xfail_strict _______________________________
[XPASS(strict)] strict demo 
=========================== short test summary info ===========================
XFAIL test_xfail.py::test_less_than
  Card < comparison not supported in 1.x
XPASS test_xfail.py::test_xpass XPASS demo
FAILED test_xfail.py::test_xfail_strict
================= 1 failed, 1 xfailed, 1 xpassed in 0.11s ==================
```

对于标记为 `xfail` 的测试：

- 失败的测试将导致 `XFAIL`。
- 通过的测试（未设置 `strict`）将导致 `XPASSED`。
- 通过的测试且 `strict=true` 将导致 `FAILED`。

当标记为 `xfail` 的测试失败时，pytest 知道该告诉你什么：“你是对的，它确实失败了”，这就是 `XFAIL` 所表达的意思。对于标记为 `xfail` 但实际通过的测试，pytest 不太确定该告诉你什么。它可能导致 `XPASSED`，大致意思是“好消息，你认为会失败的测试刚刚通过了。”或者它可能导致 `FAILED`，即“你认为它会失败，但它没有。你错了。”

所以你必须决定。你的通过的 `xfail` 测试应该导致 `XFAIL` 吗？如果是，请保持 `strict` 不变。如果你希望它们导致 `FAILED`，那么设置 `strict`。你可以像本示例中那样将 `strict` 设置为 `xfail` 标记的选项，也可以在 `pytest.ini`（pytest 的主要配置文件）中通过 `xfail_strict=true` 设置全局启用。

始终使用 `xfail_strict` 的一个务实原因是，我们倾向于仔细查看所有失败的测试。设置 `strict` 会让你深入研究测试预期与代码行为不匹配的情况。

你可能想使用 `xfail` 还有几个额外原因：

- 你正在以测试驱动开发的方式编写测试，并且处于编写测试的区域，编写一堆你知道尚未实现但计划很快实现的测试用例。你可以用 `xfail` 标记新行为，并在实现该行为时逐步移除 `xfail`。这实际上是我最喜欢的 `xfail` 用法。尝试将 `xfail` 测试保留在正在实现该功能的特性分支上。

或者

- 某些东西坏了，一个（或多个）测试失败，需要修复该问题的个人或团队无法立即处理。将测试标记为 `xfail`，`strict=true`，并在原因中写入缺陷/问题报告 ID，是一种不错的方式，可以保持测试运行，不忘记它，并在错误修复时提醒你。

使用 `xfail` 或 `skip` 也有不好的理由。这里有一个：

假设你只是在头脑风暴未来版本中可能需要或不需要的行为。你可以将测试标记为 `xfail` 或 `skip`，只是为了在将来确实想实现该功能时保留它们。嗯，不。

在这种情况下，或类似情况下，请记住 YAGNI（“你不会需要它”），它来自极限编程，指出：“只在你真正需要时才实现事物，而不是在你只是预见到需要时。”² 提前窥探并为你即将实现的功能编写测试可能很有趣且有用。然而，试图看得太远是浪费时间。不要这样做。我们的最终目标是让所有测试通过，而 `skip` 和 `xfail` 并不是通过。

内置标记 `skip`、`skipif` 和 `xfail` 在需要时非常方便，但很容易被过度使用。只需小心。

现在让我们转换话题，看看我们自己创建的标记，用于将我们想要作为一组运行或跳过的测试进行标记。

## 使用自定义标记选择测试

自定义标记是我们自己创建并应用于测试的标记。可以将它们视为标签或标签。自定义标记可用于选择要运行或跳过的测试。

为了了解自定义标记的实际应用，让我们看几个关于“start”行为的测试：

```
ch6/smoke/test_start_unmarked.py
import pytest
from cards import Card, InvalidCardId

def test_start(cards_db):
    """
    start changes state from "todo" to "in prog"
    """
    i = cards_db.add_card(Card("foo", state="todo"))
    cards_db.start(i)
    c = cards_db.get_card(i)
    assert c.state == "in prog"
```

```
def test_start_non_existent(cards_db):
    """
    Shouldn't be able to start a non-existent card.
    """
    any_number = 123  # any number will be invalid, db is empty
    with pytest.raises(InvalidCardId):
        cards_db.start(any_number)
```

假设我们想用“smoke”标记我们的一些测试，特别是快乐路径测试用例。将一部分测试划分为冒烟测试套件是一种常见做法，以便能够运行一组有代表性的测试，这些测试将告诉我们任何主要系统是否严重损坏。此外，我们将用“exception”标记我们的一些测试——那些检查预期异常的测试。嗯，对于这个测试文件来说，选择相当容易，因为只有两个测试。让我们用“smoke”标记 `test_start`，用“exception”标记 `test_start_non_existent`。

我们将从“smoke”开始，并在 `test_start()` 中添加 `@pytest.mark.smoke`：

```
ch6/smoke/test_start.py
@pytest.mark.smoke
def test_start(cards_db):
    """
    start changes state from "todo" to "in prog"
    """
    i = cards_db.add_card(Card("foo", state="todo"))
    cards_db.start(i)
    c = cards_db.get_card(i)
    assert c.state == "in prog"
```

现在我们应该能够通过使用 `-m smoke` 标志仅选择此测试：

```
$ cd /path/to/code/ch6/smoke
$ pytest -v -m smoke test_start.py
============================= test session starts =============================
collected 2 items / 1 deselected / 1 selected

test_start.py::test_start PASSED                              [100%]

============================== warnings summary ===============================
test_start_smoke.py:6
  /path/to/code/ch6/tests/test_start.py:6:
    PytestUnknownMarkWarning: Unknown pytest.mark.smoke - is this a typo?
```

2. http://c2.com/xp/YouArentGonnaNeedIt.html

你可以注册自定义标记来避免这个警告。

```python
@pytest.mark.smoke
```

```
================= 1 passed, 1 deselected, 1 warning in 0.01s =================
```

嗯，运行单个测试确实成功了，但我们还得到了一个警告：
`Unknown pytest.mark.smoke - is this a typo?`

尽管一开始可能有点烦人，但这个警告是个救星。它能帮助你避免犯错，比如当你本意是想用 `smoke` 时，却错误地标记为 `smok`、`somke`、`soke` 或其他拼写错误。pytest 希望我们注册自定义标记，以便它能帮助我们避免拼写错误。很好，没问题。我们通过在 `pytest.ini` 中添加一个 `markers` 部分来注册自定义标记。每个列出的标记格式为 `<marker_name>: <description>`，如下所示：

```
ch6/reg/pytest.ini
[pytest]
markers =
    smoke: subset of tests
```

现在 pytest 不会再警告我们未知的标记了：

```
$ cd /path/to/code/ch6/reg
$ pytest -v -m smoke test_start.py
========================= test session starts ==========================
collected 2 items / 1 deselected / 1 selected

test_start.py::test_start PASSED                                  [100%]
========================= 1 passed, 1 deselected in 0.01s ==========================
```

让我们为 `test_start_non_existent` 做同样的事情，使用 "exception" 标记。首先，在 `pytest.ini` 中注册该标记：

```
ch6/reg/pytest.ini
[pytest]
markers =
    smoke: subset of tests
    exception: check for expected exceptions
```

其次，将标记添加到测试中：

```
ch6/reg/test_start.py
@pytest.mark.exception
def test_start_non_existent(cards_db):
    """
    Shouldn't be able to start a non-existent card.
    """
    any_number = 123  # any number will be invalid, db is empty
    with pytest.raises(InvalidCardId):
        cards_db.start(any_number)
```

第三，使用 `-m exception` 运行它：

```
$ pytest -v -m exception test_start.py
============================= test session starts =============================
collected 2 items / 1 deselected / 1 selected

test_start.py::test_start_non_existent PASSED                          [100%]

========================= 1 passed, 1 deselected in 0.01s =========================
```

使用标记来选择单个测试，就像我们刚才做了两次的那样，并不是标记真正大放异彩的地方。当我们涉及更多文件时，事情才开始变得有趣。

## 标记文件、类和参数

在 `test_start.py` 的测试中，我们为测试函数添加了 `@pytest.mark.<marker_name>` 装饰器。我们也可以为整个文件或类添加标记，以标记多个测试，或者深入到参数化测试中，标记单个参数化用例。我们甚至可以在单个测试上添加多个标记。多么有趣。我们将使用所有提到的标记类型来处理 `test_finish.py`。

让我们从文件级标记开始：

```
ch6/multiple/test_finish.py
import pytest
from cards import Card, InvalidCardId

pytestmark = pytest.mark.finish
```

如果 pytest 在测试模块中看到 `pytestmark` 属性，它会将该标记应用到该模块中的所有测试。如果你想为文件应用多个标记，可以使用列表形式：`pytestmark = [pytest.mark.marker_one, pytest.mark.marker_two]`。

另一种一次标记多个测试的方法是将测试放在一个类中，并使用类级标记：

```
ch6/multiple/test_finish.py
@pytest.mark.smoke
class TestFinish:
    def test_finish_from_todo(self, cards_db):
        i = cards_db.add_card(Card("foo", state="todo"))
        cards_db.finish(i)
        c = cards_db.get_card(i)
        assert c.state == "done"

    def test_finish_from_in_prog(self, cards_db):
        i = cards_db.add_card(Card("foo", state="in prog"))
        cards_db.finish(i)
        c = cards_db.get_card(i)
        assert c.state == "done"

    def test_finish_from_done(self, cards_db):
        i = cards_db.add_card(Card("foo", state="done"))
        cards_db.finish(i)
        c = cards_db.get_card(i)
        assert c.state == "done"
```

测试类 `TestFinish` 被标记为 `@pytest.mark.smoke`。像这样标记一个测试类，实际上就是用相同的标记标记了该类中的每个测试方法。你也可以标记单个测试，但在这个例子中我们没有这样做。

标记文件或类可以一次为多个测试添加标记。我们也可以深入进去，只标记参数化测试的特定测试用例（参数化用例）：

```
ch6/multiple/test_finish.py
@pytest.mark.parametrize(
    "start_state",
    [
        "todo",
        pytest.param("in prog", marks=pytest.mark.smoke),
        "done",
    ],
)
def test_finish_func(cards_db, start_state):
    i = cards_db.add_card(Card("foo", state=start_state))
    cards_db.finish(i)
    c = cards_db.get_card(i)
    assert c.state == "done"
```

函数 `test_finish_func()` 本身没有被直接标记，但它的其中一个参数化用例被标记了：`pytest.param("in prog", marks=pytest.mark.smoke)`。你可以使用列表形式来使用多个标记：`marks=[pytest.mark.one, pytest.mark.two]`。如果你确实想标记参数化测试的所有测试用例，只需像标记普通函数一样添加标记，放在 `parametrize` 装饰器的上方或下方即可。

前面的例子是针对函数参数化的。你也可以用同样的方式标记 fixture 参数化：

```
ch6/multiple/test_finish.py
@pytest.fixture(
    params=[
        "todo",
        pytest.param("in prog", marks=pytest.mark.smoke),
        "done",
    ]
)
def start_state_fixture(request):
    return request.param

def test_finish_fix(cards_db, start_state_fixture):
    i = cards_db.add_card(Card("foo", state=start_state_fixture))
    cards_db.finish(i)
    c = cards_db.get_card(i)
    assert c.state == "done"
```

如果你想为一个函数添加多个标记，没问题，只需将它们堆叠起来即可。例如，`test_finish_non_existent()` 同时被 `@pytest.mark.smoke` 和 `@pytest.mark.exception` 标记：

```
ch6/multiple/test_finish.py
@pytest.mark.smoke
@pytest.mark.exception
def test_finish_non_existent(cards_db):
    i = 123  # any number will do, db is empty
    with pytest.raises(InvalidCardId):
        cards_db.finish(i)
```

我们已经用多种不同的方式为 `test_finish.py` 添加了几个标记。

让我们使用这些标记来选择要运行的测试，但这次我们不针对单个测试文件，而是让 pytest 从两个测试文件中挑选。

使用 `-m exception` 应该只选出那两个异常测试：

```
$ cd /path/to/code/ch6/multiple
$ pytest -v -m exception
========================= test session starts ==========================
collected 12 items / 10 deselected / 2 selected

test_finish.py::test_finish_non_existent PASSED                     [ 50%]
test_start.py::test_start_non_existent PASSED                       [100%]

========================= 2 passed, 10 deselected in 0.06s ==========================
```

很好。

现在我们用 `smoke` 标记了一堆东西。让我们看看使用 `-m smoke` 能得到什么：

```
$ pytest -v -m smoke
========================= test session starts ==========================
collected 12 items / 5 deselected / 7 selected

test_finish.py::TestFinish::test_finish_from_todo PASSED            [ 14%]
test_finish.py::TestFinish::test_finish_from_in_prog PASSED          [ 28%]
test_finish.py::TestFinish::test_finish_from_done PASSED             [ 42%]
test_finish.py::test_finish_func[in prog] PASSED                    [ 57%]
test_finish.py::test_finish_fix[in prog] PASSED                     [ 71%]
test_finish.py::test_finish_non_existent PASSED                     [ 85%]
test_start.py::test_start PASSED                                    [100%]

========================= 7 passed, 5 deselected in 0.03s ==========================
```

不错。`-m smoke` 标志选中了 `TestFinish` 类的所有测试方法，每个参数化测试中的一个参数化用例，以及 `test_start.py` 中的一个测试。

最后，`-m finish` 应该会选中 `test_finish.py` 中的所有内容：

```
$ pytest -v -m finish
============================= test session starts =============================
collected 12 items / 2 deselected / 10 selected

test_finish.py::TestFinish::test_finish_from_todo PASSED          [ 10%]
test_finish.py::TestFinish::test_finish_from_in_prog PASSED       [ 20%]
test_finish.py::TestFinish::test_finish_from_done PASSED          [ 30%]
test_finish.py::test_finish_func[todo] PASSED                    [ 40%]
test_finish.py::test_finish_func[in prog] PASSED                 [ 50%]
test_finish.py::test_finish_func[done] PASSED                    [ 60%]
test_finish.py::test_finish_fix[todo] PASSED                     [ 70%]
test_finish.py::test_finish_fix[in prog] PASSED                  [ 80%]
test_finish.py::test_finish_fix[done] PASSED                     [ 90%]
test_finish.py::test_finish_non_existent PASSED                  [100%]

============================= 10 passed, 2 deselected in 0.03s =============================
```

在这个特定情况下，仅为单个文件标记一个标记可能看起来有点傻。然而，一旦我们有一些 CLI 级别的测试，我们可能希望能够按 CLI 与 API 分组测试，或者按功能分组。标记使我们能够根据测试在目录/文件结构中的位置来分组测试。

## 在标记中使用 "and"、"or"、"not" 和括号

我们可以组合标记并使用一些逻辑来帮助选择测试，就像我们在 [第69页 使用关键字选择测试用例](https://example.com) 中使用 `-k` 关键字一样。

我们可以使用 `-m "finish and exception"` 来运行处理异常的 "finish" 测试：

```
$ pytest -v -m "finish and exception"
============================= test session starts =============================
collected 12 items / 11 deselected / 1 selected

test_finish.py::test_finish_non_existent PASSED                  [100%]

============================= 1 passed, 11 deselected in 0.01s =============================
```

我们可以找到所有未包含在 smoke 测试中的 finish 测试：

```
$ pytest -v -m "finish and not smoke"
============================= test session starts =============================
collected 12 items / 8 deselected / 4 selected

test_finish.py::test_finish_func[todo] PASSED                    [ 25%]
test_finish.py::test_finish_func[done] PASSED                    [ 50%]
test_finish.py::test_finish_fix[todo] PASSED                     [ 75%]
```

## 对标记器保持严格

假设我们想给 `test_start_non_existent` 添加“smoke”标记，就像我们为 `test_finish_non_existent` 所做的那样。然而，我们不小心将“smoke”拼写成了“smok”，如下所示：

```python
# ch6/bad/test_start.py
@pytest.mark.smok
@pytest.mark.exception
def test_start_non_existent(cards_db):
    """
    Shouldn't be able to start a non-existent card.
    """
    any_number = 123  # any number will be invalid, db is empty
    with pytest.raises(InvalidCardId):
        cards_db.start(any_number)
```

如果我们尝试运行这个“smoke”测试，会得到一个熟悉的警告：

```bash
$ cd /path/to/code/ch6/bad
$ pytest -m smoke
============================= test session starts =============================
collected 12 items / 5 deselected / 7 selected

test_finish.py .......                                               [ 85%]
test_start.py .                                                     [100%]

============================= warnings summary ===============================
test_start.py:17
  /path/to/code/ch6/bad/test_start.py:17:
    PytestUnknownMarkWarning:
      Unknown pytest.mark.smok - is this a typo?  ...
      @pytest.mark.smok
      ...
======================= 7 passed, 5 deselected, 1 warning in 0.06s ==========
```

然而，如果我们希望那个警告变成错误，可以使用 `--strict-markers` 标志：

```bash
$ pytest --strict-markers -m smoke
============================= test session starts =============================
collected 10 items / 1 error / 4 deselected / 5 selected

=============================== ERRORS ========================================
_______________________ ERROR collecting test_start.py ________________________
'smok' not found in `markers` configuration option
========================= short test summary info =============================
ERROR test_start.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
======================= 4 deselected, 1 error in 0.15s ========================
```

那么，区别在哪里呢？首先，错误是在收集阶段发出的，而不是在运行时。如果你的测试套件运行时间超过一两秒，你会很感激能快速得到反馈。其次，错误有时比警告更容易捕获，尤其是在持续集成系统中。我建议始终使用 `--strict-markers`。与其每次都输入它，不如将 `--strict-markers` 添加到你的 `pytest.ini` 文件的 `addopts` 部分：

```ini
# ch6/strict/pytest.ini
[pytest]
markers =
    smoke: subset of tests
    exception: check for expected exceptions
    finish: all of the "cards finish" related tests
addopts =
    --strict-markers
```

启用严格标记是我一直想要但很少会想到的事情，所以我总是尝试将其放入我的 `pytest.ini` 文件中。

## 将标记器与夹具结合使用

标记器可以与夹具结合使用。它们也可以与插件和钩子函数结合使用（但这是第15章“构建插件”的主题，见第205页）。在这里，我们将结合标记器和夹具来帮助测试 Cards 应用程序。

内置标记器接受参数，而我们目前使用的自定义标记器则不接受。让我们创建一个名为 `num_cards` 的新标记器，我们可以将其传递给 `cards_db` 夹具。

`cards_db` 夹具目前会为每个想要使用它的测试清理数据库：

```python
# ch6/combined/test_three_cards.py
@pytest.fixture(scope="function")
def cards_db(session_cards_db):
    db = session_cards_db
    db.delete_all()
    return db
```

如果我们想在测试开始时数据库中有三张卡片，我们可以编写一个不同但类似的夹具：

```python
# ch6/combined/test_three_cards.py
@pytest.fixture(scope="function")
def cards_db_three_cards(session_cards_db):
    db = session_cards_db
    # start with empty
    db.delete_all()
    # add three cards
    db.add_card(Card("Learn something new"))
    db.add_card(Card("Build useful tools"))
    db.add_card(Card("Teach others"))
    return db
```

然后我们可以为期望空数据库的测试使用原始夹具，为期望数据库包含三张卡片的测试使用新夹具：

```python
# ch6/combined/test_three_cards.py
def test_zero_card(cards_db):
    assert cards_db.count() == 0

def test_three_card(cards_db_three_cards):
    cards_db = cards_db_three_cards
    assert cards_db.count() == 3
```

很好。现在我们有了在开始时数据库中有零张或三张卡片的选项。如果我们想要一张卡片，或者四张卡片，或者20张卡片呢？我们是否为每种情况编写一个夹具？不。如果我们能直接从测试中告诉夹具我们想要多少张卡片，那会好得多。标记器使这成为可能。

我们希望能够这样写：

```python
# ch6/combined/test_num_cards.py
@pytest.mark.num_cards(3)
def test_three_cards(cards_db):
    assert cards_db.count() == 3
```

为了做到这一点，我们需要首先声明一个标记器，修改 `cards_db` 夹具以检测是否使用了该标记器，然后读取作为标记器参数提供的值，以确定要预填充多少张卡片。此外，硬编码卡片信息效果不会很好，因此我们将借助一个名为 Faker³ 的 Python 包，它方便地包含一个创建假数据的 pytest 夹具。

首先，我们需要安装 Faker：

```bash
$ pip install Faker
```

然后我们需要声明我们的标记器：

```ini
# ch6/combined/pytest.ini
[pytest]
markers =
    smoke: subset of tests
    exception: check for expected exceptions
    finish: all of the "cards finish" related tests
    num_cards: number of cards to prefill for cards_db fixture
```

现在我们需要修改 `cards_db` 夹具：

```python
# ch6/combined/conftest.py
@pytest.fixture(scope="function")
def cards_db(session_cards_db, request, faker):
    db = session_cards_db
    db.delete_all()

    # support for `@pytest.mark.num_cards(<some number>)`

    # random seed
    faker.seed_instance(101)
    m = request.node.get_closest_marker("num_cards")
    if m and len(m.args) > 0:
        num_cards = m.args[0]
        for _ in range(num_cards):
            db.add_card(
                Card(summary=faker.sentence(), owner=faker.first_name())
            )
    return db
```

这里有很多改动，让我们逐步讲解。

我们在 `cards_db` 参数列表中添加了 `request` 和 `faker`。我们使用 `request` 来执行 `m = request.node.get_closest_marker('num_cards')` 这一行。术语 `request.node` 是 pytest 对测试的表示。`get_closest_marker('num_cards')` 如果测试被标记了 `num_cards`，则返回一个 Marker 对象，否则返回 `None`。函数名 `get_closest_marker()` 一开始看起来很奇怪。只有一个标记器。是什么让它成为“最近的”？嗯，记住我们可以将标记器放在测试、类甚至文件上。`get_closest_marker('num_cards')` 返回离测试最近的标记器，这通常是我们想要的。

表达式 `m and len(m.args) > 0` 在测试被标记了 `num_cards` 并且提供了参数时为真。额外的 `len` 检查是为了防止有人不小心只使用 `pytest.mark.num_cards` 而没有指定卡片数量，那么我们就跳过这部分。我们也可以引发异常或断言某些内容，这会非常提醒用户他们做错了什么。然而，我们将假设这与他们说 `num_cards(0)` 相同。

一旦我们知道要创建多少张卡片，我们就让 Faker 为我们创建一些数据。Faker 提供了 `faker` 夹具。调用 `faker.seed_instance(101)` 为 Faker 的随机性设置种子，这样我们每次都会得到相同的数据。我们不是使用 Faker 来获取随机数据，而是使用它来避免自己编造数据。对于摘要字段，`faker.sentence()` 方法可以工作。而 `faker.first_name()` 适用于所有者。Faker 还有大量其他功能可供利用。我鼓励你搜索 Faker 文档，为你的项目寻找其他功能。

就是这样……真的。现在我们所有不使用标记器的旧测试仍然可以正常工作，而想要在数据库中有一些初始卡片的新测试也可以使用相同的夹具：

```python
# ch6/combined/test_num_cards.py
import pytest

def test_no_marker(cards_db):
    assert cards_db.count() == 0

@pytest.mark.num_cards
def test_marker_with_no_param(cards_db):
    assert cards_db.count() == 0
```

³ https://faker.readthedocs.io

```python
@pytest.mark.num_cards(3)
def test_three_cards(cards_db):
    assert cards_db.count() == 3
    # 仅为趣味，让我们看看Faker为我们生成的卡片
    print()
    for c in cards_db.list_cards():
        print(c)

@pytest.mark.num_cards(10)
def test_ten_cards(cards_db):
    assert cards_db.count() == 10
```

还有一件事：我常常对假数据的样子感到好奇，因此我在`test_three_cards()`中添加了一些打印语句。

让我们运行这些测试以确保它们正常工作，并查看这些假数据的示例：

```
$ cd /path/to/code/ch6/combined
$ pytest -v -s test_num_cards.py
============================= test session starts =============================
collected 4 items

test_num_cards.py::test_no_marker PASSED
test_num_cards.py::test_marker_with_no_param PASSED
test_num_cards.py::test_three_cards 
Card(summary='Suggest training much grow any me own true.',
     owner='Todd', state='todo', id=1)
Card(summary='Forget just effort claim knowledge.',
     owner='Amanda', state='todo', id=2)
Card(summary='Line for PM identify decade.',
     owner='Russell', state='todo', id=3)
PASSED
test_num_cards.py::test_ten_cards PASSED
============================== 4 passed in 0.06s ===============================
```

这些句子很奇怪且毫无意义。然而，它们确实起到了测试代码的作用。使用Faker以及我们的标记/夹具组合，如果我们愿意，可以创建一个包含大量唯一卡片的数据库。

这个使用标记、夹具和第三方包的最后一个示例，部分是为了趣味，但也是为了演示将pytest的不同功能（这些功能本身可能很简单）组合起来所产生的巨大威力。只需很少的努力，我们通过简单地在测试上添加`@pytest.mark.num_cards(<any number>)`，就将`cards_db`夹具从一个零条目的数据库访问转换成了一个包含任意数量条目的数据库。这非常酷，而且使用起来相当简单。

## 列出标记

我们在本章中介绍了许多标记。我们使用了内置标记`skip`、`skipif`和`xfail`。我们创建了自己的标记：`smoke`、`exception`、`finish`和`num_cards`。还有一些其他的内置标记。当我们开始使用pytest插件时，这些插件也可能包含一些标记。

要列出所有可用的标记，包括描述和参数，请运行`pytest --markers`：

```
$ cd /path/to/code/ch6/multiple
$ pytest --markers
@pytest.mark.smoke: subset of tests
@pytest.mark.exception: check for expected exceptions
@pytest.mark.finish: all of the "cards finish" related tests
@pytest.mark.num_cards: number of cards to prefill for cards_db fixture
...
@pytest.mark.skip(reason=None): skip the given test function with
  an optional reason. ...
@pytest.mark.skipif(condition, ..., *, reason=...): skip the given test
  function if any of the conditions evaluate to True. ...
@pytest.mark.xfail(condition, ..., *, reason=..., run=True,
  raises=None, strict=xfail_strict): mark the test function as an expected
  failure if any of the conditions evaluate to True. ...
@pytest.mark.parametrize(argnames, argvalues): call a test function multiple
  times passing in different arguments in turn. ...
...
```

这是一个超级方便的功能，可以让我们快速查找标记，也是在我们自己的标记中包含有用描述的一个好理由。

## 回顾

在本章中，我们探讨了自定义标记、内置标记，以及如何使用标记向夹具传递数据。我们还介绍了一些新的选项和对`pytest.ini`的更改。

这是一个`pytest.ini`文件的示例：

```
[pytest]
markers =
    <marker_name>: <marker_description>
    <marker_name>: <marker_description>
addopts =
    --strict-markers
    -ra

xfail_strict = true
```

-   自定义标记在`markers`部分声明。
-   `--strict-markers`标志告诉pytest，如果看到我们使用未声明的标记，则引发错误。默认是警告。
-   `-ra`标志告诉pytest列出任何未通过测试的原因。这包括失败、错误、跳过、预期失败和意外通过。
-   设置`xfail_strict = true`会将任何标记为`xfail`但通过的测试转变为失败测试，因为我们对系统行为的理解是错误的。如果您希望`xfail`测试通过的结果是`XPASS`，请省略此项。
-   自定义标记可用于使用`-m <marker name>`选择要运行的测试子集，或使用`-m "not <marker name>"`不运行某些测试。
-   标记使用语法`@pytest.mark.<marker_name>`放置在测试上。
-   类上的标记也使用`@pytest.mark.<marker_name>`语法，这将导致每个类测试方法都被标记。
-   文件可以有标记，使用`pytestmark = pytest.mark.<marker_name>`或`pytestmark = [pytest.mark.<marker_one>, pytest.mark.<marker_two>]`。
-   对于参数化测试，单个参数化可以使用`pytest.param(<actual parameter>, marks=pytest.mark.<marker_name>)`进行标记。与文件版本类似，参数化版本可以接受标记列表。
-   `-m`标志可以使用逻辑运算符`and`、`or`、`not`和括号。
-   `pytest --markers`列出所有可用的标记。
-   内置标记提供额外的行为功能，我们讨论了`skip`、`skipif`和`xfail`。
-   测试可以有多个标记，一个标记也可以用于多个测试。
-   从夹具中，您可以使用`request.node.get_closest_marker(<marker_name>)`访问标记。
-   标记可以有参数，可以通过`.args`和`.kwargs`属性访问。
-   Faker是一个方便的Python包，它提供了一个名为`faker`的pytest夹具来生成假数据。

## 练习

使用标记进行测试选择是pytest的一个强大功能，有助于运行测试子集。完成这些练习将帮助您熟悉它们。

目录`/path/to/code/ch6/exercises`中有几个文件：

```
exercises/ch6
├── pytest.ini
└── test_markers.py
```

`test_markers.py`包含七个测试用例：

```
$ cd ch6/exercises
$ pytest -v
============================= test session starts =============================
collected 7 items

test_markers.py::test_one PASSED                                      [ 14%]
test_markers.py::test_two PASSED                                      [ 28%]
test_markers.py::test_three PASSED                                    [ 42%]
test_markers.py::TestClass::test_four PASSED                          [ 57%]
test_markers.py::TestClass::test_five PASSED                          [ 71%]
test_markers.py::test_param[6] PASSED                                 [ 85%]
test_markers.py::test_param[7] PASSED                                 [100%]
```

1.  修改`pytest.ini`以注册三个标记：`odd`、`testclass`和`all`。
2.  使用`odd`标记所有奇数测试用例。
3.  使用文件级标记添加`all`标记。
4.  使用`testclass`标记测试类。
5.  使用`all`标记运行所有测试。
6.  运行奇数测试。
7.  运行未被`testclass`标记的奇数测试。
8.  运行被参数化的奇数测试。（提示：同时使用标记和关键字标志。）

## 下一步

到目前为止，在本书中您已经学习了pytest的所有主要功能。现在您已准备好将这些功能应用于一个毫无防备的项目……哇哈哈哈！

实际上，在本书的下一部分，我们将为Cards项目构建一个完整的测试套件，并学习许多与测试真实项目相关的技能。我们将探讨测试策略并构建测试套件，使用代码覆盖率查看是否遗漏了任何内容，使用模拟来测试用户界面，学习如何调试测试失败，使用tox设置开发工作流，学习pytest如何与持续集成系统良好协作，以及了解当您测试的不是可安装的Python包时，如何告诉pytest您的代码在哪里。

呼！内容很多。但这将会很有趣。

# 第二部分

# 处理项目

# 第7章

## 策略

到目前为止，在本书中我们一直在讨论pytest的机制——软件测试的“如何编写测试”部分——包括编写测试函数、使用夹具和实现参数化测试。在本章中，我们将运用您目前所学的关于pytest的所有知识，为Cards项目创建一个测试策略——软件测试的“编写什么测试”部分。

我们将首先为测试套件定义目标。然后，我们将探讨Cards的软件架构如何影响我们的测试策略，以及测试需求如何反过来影响架构。接着，我们可以开始选择和优先考虑要测试哪些功能。一旦我们知道哪些功能需要测试，就可以生成所需的测试用例列表。所有这些有条理的规划实际上并不需要很长时间，并且有助于生成一个相当不错的初始测试套件。

虽然这不是对整个软件测试策略的全面探讨——那本身就会是一本书——但探讨单个项目的可能测试策略可以帮助您确定自己项目的最佳测试策略。

## 确定测试范围

不同的项目有不同的测试目标和要求。关键系统，如心脏监测系统、空中交通管制系统和智能制动系统，需要在所有级别进行详尽的测试。然后是制作动画gif的工具。大多数软件介于两者之间。

我们几乎总是希望测试用户可见功能的行为。然而，在确定需要进行多少测试时，我们还需要考虑许多其他问题：

-   安全性是否是一个问题？如果您保存任何机密信息，这一点尤其重要。


## 考虑软件架构

你的应用程序如何搭建——即其软件架构——是制定测试策略时的重要考量因素。软件架构涉及项目软件的组织方式、可用的API、接口设计、代码复杂度所在之处、模块化程度等等。就测试而言，我们需要了解需要测试系统的哪些部分以及入口点在哪里。

举个简单的例子，假设我们测试的代码存在于一个模块中，旨在命令行使用，除了打印输出外没有交互组件，也没有API。而且，它不是用Python编写的。那么我们别无选择。我们唯一的选择是将其作为黑盒进行测试。我们将用不同的参数和状态调用测试代码，并观察输出。

如果代码是用Python编写的且可导入，我们可以通过调用模块内的函数来测试其不同部分，那么我们就有了选择。我们仍然可以像之前那样将其作为黑盒测试。但如果愿意，我们也可以单独测试内部的函数。

这个概念可以很好地扩展。如果被测软件被设计为一个包含许多子模块的Python包，我们仍然可以在CLI级别进行测试，或者可以稍微深入一点测试模块，或者可以更深入地测试模块内的函数。再扩大规模，我们有更大的系统，它们被设计为相互交互的子系统，每个子系统可能包含多个包和模块。

所有这些都在许多方面影响着我们的测试策略：

- 我们应该在哪个级别进行测试？顶层用户界面？更低的层级？子系统？所有层级？
- 在不同级别测试的难易程度如何？UI测试通常是最困难的，但也更容易与客户功能挂钩。针对单个函数的测试可能更容易实现，但更难与客户需求挂钩。
- 谁负责不同层级及其测试？如果你提供的是一个子系统，你是否只负责该子系统？是否有其他人进行系统测试？如果是这样，选择就很简单：测试你自己的子系统。然而，最好至少能参与了解系统级别的测试内容。

让我们简化一下。假设你和你的团队负责整个项目，你的软件是分层构建的。顶部有一个逻辑非常薄的UI，它调用一个API层，然后调用系统中的其他任何东西。其余的代码可能是一个巨大的单文件，也可能是设计良好的子系统和模块。

然后，你基本上可以针对API进行系统测试，并对UI进行一些最小测试以确保它正确调用API。接着，你可以在UI级别进行一些高级测试作为系统测试，并将测试重点放在API上。

这个简化的系统就是我们在Cards项目中所拥有的。Cards项目以三层结构实现：(1) 位于`cli.py`的CLI，(2) 位于`api.py`的API，以及(3) 位于`db.py`的数据库层。

CLI在`cli.py`中实现。它依赖两个第三方包：Typer，¹ 一个用于构建CLI的工具，以及Rich，² 它能实现许多出色的富文本终端功能，但我们只用它来生成漂亮的表格。CLI被有意设计得尽可能薄，几乎所有逻辑都传递给API。

与底层数据库的交互在`db.py`中处理。它有一个第三方依赖TinyDB，³ 即底层数据库。它也被设计得尽可能薄。

`cli.py`和`db.py`都尽可能薄，原因有几个：

- 通过API进行测试可以测试系统的大部分内容和逻辑。
- 第三方依赖被隔离到单个文件中。

隔离第三方包带来几个好处。如果由于这些依赖的接口变更而需要进行任何更改，这些更改将被隔离到单个文件中。这甚至可能包括将依赖项替换为其他东西。例如，如果我们想尝试不同的数据库后端，我们可以创建一个以`db.py`为入口点的测试套件，更改数据库，并在`db.py`中进行必要的适配器修改。

在Cards项目中，保持`cli.py`薄的主要原因是允许将大部分测试定向到API。对于`db.py`，主要原因是允许隔离测试我们对任何底层数据库的预期。

这与测试策略有何关联？有几个方面：

- 因为CLI逻辑很薄，我们可以通过API测试几乎所有内容。
- 足够地测试CLI以验证它调用了正确的API入口点应该就足够了。
- 因为数据库交互被隔离到db.py，如果我们觉得有必要，可以在该层添加子系统测试。

即使我们通过API进行测试，我们也希望将测试重点放在可见的最终用户行为上，而不是迷失在测试实现中。因此，以下是Cards项目一个可行的测试策略：

- 测试用户可访问的功能——在CLI中可见的功能。
- 通过API测试这些功能，而不是通过CLI。
- 足够地测试CLI以验证它正确连接到API。

这似乎是一个不错的起点。我们可以暂时推迟对数据库的隔离测试。接下来，让我们看看用户可见的功能，以决定测试什么。

## 评估要测试的功能

在创建我们要测试的用例之前，我们首先需要评估要测试哪些功能。当你有很多功能和特性需要测试时，你必须优先考虑开发测试的顺序。至少有一个大致的顺序会有所帮助。

我通常根据以下因素来优先考虑要测试的功能：

- *近期*——新功能、新代码区域、最近修复、重构或以其他方式修改的新功能。
- *核心*——你产品的独特卖点（USP）。为了使产品有用而必须继续工作的基本功能。
- *风险*——应用程序中风险较高的区域，例如对客户重要但开发团队不经常使用的区域，或者使用你不太信任的第三方代码的部分。
- *问题*——经常出现故障或经常收到缺陷报告的功能。
- *专业知识*——只有有限人群理解的功能或算法。

> **测试到能安心入睡**

测试到足以让你安心入睡的想法可能源于那些开发者需要在半夜软件停止工作时待命修复的软件系统。它已被扩展到包括安睡，知道你的软件经过了充分测试。虽然这是一个非常非正式的概念，但在我们评估要测试哪些功能以及后续章节需要哪些测试用例时，这个想法很有帮助。

Cards项目旨在供个人或小团队使用。即便如此，实际上，所有上述问题都适用于这个项目，尤其是随着它的增长。那么对于初始测试套件，我们应该做多少测试？以下是一个合理的起点：

- 测试用户可见功能的行为。
- 暂时推迟安全性、性能和负载测试。当前设计是将数据库存储在用户主目录中。当/如果它移动到多个用户共享的位置时，这些考虑肯定会变得更加重要。
- 当Cards是单用户应用程序时，输入验证也不那么重要。然而，我也不希望在使用应用程序时出现堆栈跟踪，所以我们应该测试奇怪的输入，至少在CLI级别。

所有项目都需要进行功能或特性测试。然而，即使只有功能测试，我们也需要决定哪些功能需要测试以及优先级如何。然后对于每个功能，我们需要决定测试用例。

使用系统化的方法可以使所有这些变得相当简单。我们将以Cards项目为例，逐步完成所有这些。我们将首先确定功能的优先级，然后生成测试用例。但首先，让我们看看你项目的软件架构如何影响你选择的测试策略。

¹ https://pypi.org/project/typer
² https://pypi.org/project/rich
³ https://pypi.org/project/tinydb

Cards 的功能集有限。以下是最终用户可见的功能：

```
$ cards --help
Usage: cards [OPTIONS] COMMAND [ARGS]...

  Cards is a small command line task tracking application.

Options:
  --help  Show this message and exit.

Commands:
  add       Add a card to db.
  config    List the path to the Cards db.
  count     Return number of cards in db.
  delete    Remove card in db with given id.
  finish    Set a card state to 'done'.
  list      List cards in db.
  start     Set a card state to 'in prog'.
  update    Modify a card in db with given id with new info.
  version   Return version of cards application
```

由于我们将 Cards 项目视为需要测试的遗留系统，因此以下某些标准比其他标准更有帮助：

- *核心功能*
    - add、count、delete、finish、list、start 和 update 似乎都是核心功能。
    - config 和 version 似乎不那么重要。
- *风险*
    - 第三方包是用于 CLI 的 Typer 和用于数据库的 TinyDB。围绕我们对这些组件的使用进行一些有针对性的测试是谨慎的。我们对 Typer 的使用将在测试 CLI 时得到测试。我们对 TinyDB 的使用实际上将在所有其他测试中得到测试，并且由于 db.py 隔离了我们与 TinyDB 的交互，因此如果需要，我们可以创建专注于该层的测试。

而且由于功能集很小，我们实际上将测试整个 Cards 项目。然而，即使是这种对功能的快速分析也有助于我们制定策略：

- 彻底测试核心功能。
- 至少用一个测试用例测试非核心功能。
- 隔离测试 CLI。

现在让我们根据这个计划生成测试用例。

## 创建测试用例

与确定测试策略的目标和范围一样，如果你采取系统的方法，生成测试用例也会更容易。对于生成初始测试用例集，以下标准将有所帮助：

- 从一个非平凡的、“快乐路径”测试用例开始。
- 然后查看代表以下内容的测试用例：
    - 有趣的输入集，
    - 有趣的起始状态，
    - 有趣的结束状态，或
    - 所有可能的错误状态。

其中一些测试用例会重叠。如果一个测试用例满足上述多个标准，那也没关系。让我们通过几个 Cards 功能来掌握它。

对于 count，一个快乐路径测试用例可能是：“对于一个空数据库，count 返回 0。”然而，我也会认为这是一个平凡的例子。它似乎并没有测试太多内容。如果 count 被硬编码为返回 0 呢？因此，为了得到一个不错的非平凡、快乐路径示例，我们假设：

- 对于一个包含三个元素的数据库，count 返回 3。

有趣的输入集有哪些？没有。count 不接受任何参数。

有趣的起始状态有哪些？我会说：

- 空数据库
- 一个项目
- 多于一个项目

有趣的结束状态有哪些？没有。count 不修改数据库。

错误状态有哪些？我也想不出来。

所以，对于 count，我们有这些测试用例：

- 从空数据库进行 count
- 有一个项目时进行 count
- 有多于一个项目时进行 count

因为最后一个测试满足了我们的快乐路径测试用例，所以我们可以只保留这三个。

实际上，快乐路径通常由其他标准生成的其他测试用例之一满足。那么，为什么我们应该专门考虑一个非平凡的、快乐路径测试用例呢？我们应该这样做有几个原因。首先，如果我们很匆忙，我们可以只为每个正在测试的功能创建非平凡的、快乐路径测试用例。这不是一个彻底的测试套件。然而，它在用最少的工作测试系统的大部分方面非常有效。很多时候，我从这里开始，并在开发过程中构建更多的测试用例。

从快乐路径开始的第二个原因是，它使得思考其他标准变得相当容易。如果你从所有可能出错的地方开始，你可能会忘记测试正确的情况。

现在让我们看看 add 和 delete。

对于 add，以下是帮助文本：

```
$ cards add --help
Usage: cards add [OPTIONS] SUMMARY...

  Add a card to db.

Arguments:
  SUMMARY...  [required]

Options:
  -o, --owner TEXT
  --help           Show this message and exit.
```

一个非平凡的、快乐路径用例可以是向一个非空数据库添加一张卡片。摘要（summary）是必需的，而所有者（owner）是可选的。因此我们应该测试仅摘要的情况，以及摘要加所有者的情况。如果我们不传入摘要会怎样？那将属于错误条件。所有者为空文本的情况也是如此。如果我们添加一张摘要和所有者与现有卡片匹配的卡片会怎样？这应该被允许还是作为错误状态被拒绝？这个问题突出了在开发期间编写测试的一些价值，或者至少在行为和 API 发展到难以在不破坏现有用户的情况下轻松更改之前。行为应该是什么？Cards 应用允许重复。但两种答案都是合理的。尽管如此，我们应该对此进行测试。

以下是我们为 add 准备的测试用例：

- 向空数据库添加，带摘要
- 向非空数据库添加，带摘要
- 添加一张同时设置了摘要和所有者的卡片
- 添加一张缺少摘要的卡片
- 添加一张重复的卡片

现在对于 delete，以下是帮助文本：

```
cards delete --help
Usage: cards delete [OPTIONS] CARD_ID

  Remove card in db with given id.

Arguments:
  CARD_ID  [required]

Options:
  --help  Show this message and exit.
```

对于一个非平凡的、快乐路径测试用例，让我们从多于一张卡片开始并删除一张。唯一的输入是卡片 ID。有趣的选项可以是存在的 ID 和不存在的 ID。有趣的起始状态可以是空的、非空且包含我们要删除的卡片、以及非空但不包含该卡片。结束状态终于作为一个有用的标准出现了，因为删除操作可能使我们从非空变为为空。对于错误条件，我认为删除不存在的卡片实际上是唯一的一个。

以下是我们为 delete 准备的测试用例：

- 从有多于一张卡片的数据库中删除一张
- 删除最后一张卡片
- 删除一张不存在的卡片

到目前为止，我们已经有了 add、delete 和 count 的测试用例。让我们一起看看 start 和 finish。因为这些函数改变单张卡片的状态，所以查看卡片状态比查看数据库状态更有趣。卡片的可能状态是“todo”、“in prog”和“done”。所有这些都很有趣。像 delete 一样，你传入要开始或完成的卡片的 ID。我们应该测试存在的 ID 和不存在的 ID。这给我们带来了这些新的测试用例：

- 从“todo”、“in prog”和“done”状态开始
- 开始一个无效的 ID
- 从“todo”、“in prog”和“done”状态完成
- 完成一个无效的 ID

我们还剩下 update、list、config 和 version。如果你想练习这种技术，我鼓励你现在自己尝试一下，然后再继续阅读，看看你的列表是否与我的不同。

以下是我为剩余功能想到的：

- 更新卡片的所有者
- 更新卡片的摘要
- 同时更新卡片的所有者和摘要
- 更新一张不存在的卡片
- 从空数据库列出
- 从非空数据库列出
- config 返回正确的数据库路径
- version 返回正确的版本

这是一个相当不错的初始测试用例集。请注意，这些不是详细的测试描述。当我们实现测试用例时，可能会出现关于正确行为到底是什么的问题。这很好。这些问题通常会引发沟通、设计清晰度和 API 完整性。它们还可以帮助确定文档中的漏洞。

初始测试用例列表也不完整。随着我们进行测试编写，我们不可避免地会想出更多的测试用例。如果你与团队合作，这也是从团队获得反馈的好时机。此阶段测试用例的非正式性质允许讨论行为，而不会迷失在代码细节中。

可能仍然缺少一些完成测试编写所需的信息。例如，如果预期一个异常，它将是什么具体的异常？缺少信息是可以的，特别是如果被测试代码的 API 尚未最终确定。如果你在此阶段与团队中的领域专家讨论测试用例列表，他们将在你编写测试时遇到具体问题时做好准备。

在完成了检查要测试的功能并生成初始测试用例列表的规划工作后，你可能想直接开始编写测试。然而，暂停并记下我们目前所做的工作是个好主意。

## 编写测试策略

在本章前面，我们决定大部分测试将通过 API 进行。CLI 将被测试到足以确保它正确调用 API。我们现在将暂不进行数据库测试。如果我们想拥有一套有助于迁移到新数据库包的测试，我们可以稍后再进行。

即使有了这个测试策略的快速总结，一旦我们深入测试，也很容易忘记细节。因此，我真的很喜欢写下测试策略，以便以后参考。如果你与团队合作，即使只有两个人，写下它尤其重要。

以下是当前的 Cards 测试策略：

-   测试通过最终用户界面（即 CLI）可访问的行为和功能。
-   尽可能通过 API 测试这些功能。
-   充分测试 CLI，以验证所有功能的 API 是否被正确调用。
-   彻底测试以下核心功能：添加、计数、删除、完成、列表、启动和更新。
-   包含对配置和版本的粗略测试。
-   针对 db.py 进行子系统测试，以验证我们对 TinyDB 的使用。

另外，我们不会在此列出，但如果你在文档或内部 wiki 等地方与团队分享该策略，务必包含初始测试用例列表。

我们知道，随着测试的进展，我们很可能会扩展这个初始策略。每当我们觉得需要改变时，就是与团队讨论这些变化的好时机。

花时间写下要测试的功能、初始测试用例列表和测试策略是前期投入，但当我们快速推进测试实现（这是下一步）时，它会很快带来回报。

## 测试用例实现

为前面章节生成的测试用例编写的测试包含在代码下载的 code/ch7 目录下。这些代码都不复杂，只使用了我们在前面章节介绍过的 pytest 功能。欢迎查阅代码。

## 回顾

在本章中，我们探讨了为 Cards 项目开发初始测试套件和测试策略。我们首先查看了系统架构，并决定应在哪个层面进行测试。然后，我们根据以下标准确定了要测试的功能及其优先级：

-   *近期*——新功能、新代码区域、最近修复、重构或以其他方式修改的新功能。
-   *核心*——你产品的独特卖点（USP）。为使产品有用而必须持续工作的基本功能。
-   *风险*——应用程序中风险较高的区域，例如对客户重要但开发团队不经常使用的区域，或使用你不太信任的第三方代码的部分。
-   *问题*——经常出错或经常收到缺陷报告的功能。
-   *专业知识*——只有有限人员理解的功能或算法。

然后，对于每个功能，我们使用以下标准列出了测试用例：

-   从一个非平凡的、正常路径的测试用例开始。
-   然后考虑代表以下情况的测试用例：
    -   有趣的输入集合，
    -   有趣的起始状态，
    -   有趣的结束状态，或
    -   所有可能的错误状态。

最后，我们记录了正在测试的功能、初始测试用例列表和整体测试策略，以便我们进行讨论并在以后参考。

## 练习

编写自动化测试时，常见的错误包括：

-   只编写正常路径的测试用例
-   花费过多时间思考事情可能如何出错
-   忽略行为如何根据系统或组件状态而变化

与许多复杂活动一样，编写一个全面而高效的测试套件最难的部分就是开始并获得初始测试用例列表。本章介绍的方法应该加以练习，使其成为你的第二天性。

这些策略的妙处在于，你可以在几乎任何项目上进行练习。完成这些练习将帮助你学习如何思考行为。即使只用两三个你使用但未构建的项目来完成这些练习，也能在你需要为自己的软件设计测试用例时提供帮助。

1.  选择一个你熟悉的软件项目。这可以是你编写或参与编写的，也可以是你经常使用的某个软件。
2.  描述一两个用户可访问的功能。
3.  为这些功能写下测试用例。有趣的起始状态是什么？是否存在可能的错误情况？结束状态重要吗？应该尝试哪些输入？
4.  如果项目是你自己的，或者是一个可以通过 pip 安装的 Python 包，尝试编写这些测试用例。

## 下一步

本章开发的测试用例用于创建初始测试套件。在下一章中，我们将把这些测试放入一个目录布局中，并包含 pytest 的配置文件。我们将讨论文件结构对测试的影响，以及每个配置文件的作用。

# 第 8 章

## 配置文件

配置文件——那些影响 pytest 运行方式的非测试文件——可以节省时间并避免重复工作。如果你发现自己在测试中总是使用某些标志，比如 `--verbose` 或 `--strict-markers`，你可以将它们保存在配置文件中，而不必每次都输入。除了配置文件，使用 pytest 时还有一些其他文件很有用，可以使编写和运行测试的工作更轻松。我们将在本章中介绍所有这些文件。

## 理解 pytest 配置文件

让我们梳理一下与 pytest 相关的非测试文件：

-   *pytest.ini*：这是主要的 pytest 配置文件，允许你更改 pytest 的默认行为。它的位置也定义了 pytest 的根目录（rootdir）。
-   *conftest.py*：此文件包含 fixtures 和钩子函数。它可以存在于根目录或任何子目录中。
-   *__init__.py*：当放入测试子目录时，此文件允许你在多个测试目录中拥有相同的测试文件名。
-   *tox.ini*、*pyproject.toml* 和 *setup.cfg*：这些文件可以替代 pytest.ini。如果你的项目中已经有其中一个文件，你可以用它来保存 pytest 设置。
    -   tox.ini 由 tox 使用，这是一个命令行自动化测试工具，我们将在[第 11 章，tox 和持续集成，第 151 页](https://example.com)中介绍。
    -   pyproject.toml 用于打包 Python 项目，可用于保存各种工具的设置，包括 pytest。
    -   setup.cfg 也用于打包，可用于保存 pytest 设置。

让我们在一个示例项目目录结构的背景下查看其中一些文件：

```
cards_proj
├── ... 顶层项目文件、src 目录、文档等 ...
├── pytest.ini
└── tests
    ├── conftest.py
    ├── api
    │   ├── __init__.py
    │   ├── conftest.py
    │   └── ... api 的测试文件 ...
    └── cli
        ├── __init__.py
        ├── conftest.py
        └── ... cli 的测试文件 ...
```

就我们目前用于测试的 Cards 项目而言，没有 tests 目录。然而，在开源或闭源项目中，测试通常存在于项目的 tests 目录中。

在本节的剩余部分讨论各种文件时，我们将参考此结构。

## 在 pytest.ini 中保存设置和标志

让我们看一个 pytest.ini 文件示例：

```
ch8/project/pytest.ini
[pytest]
addopts =
    --strict-markers
    --strict-config
    -ra
testpaths = tests
markers =
    smoke: 测试子集
    exception: 检查预期异常
```

文件以 `[pytest]` 开头，表示 pytest 设置的开始。考虑到它严格来说是一个 pytest 配置文件，我们必须包含这个标记似乎有点奇怪。然而，包含 `[pytest]` 允许 pytest ini 解析器以相同的方式处理 pytest.ini 和 tox.ini。之后是各个设置，每个设置占一行（或多行），形式为 `<setting> = <value>`。

允许多个值的配置设置通常允许将值写在一行或多行上。例如，我们可以将选项全部写在一行，如下所示：

```
addopts = --strict-markers --strict-config -ra
```

将它们拆分为每行一个标志是一种风格选择。标记则不同，只允许每行一个标记。

这个示例是一个基本的 pytest.ini 文件，包含了我几乎总是设置的项目。让我们简要介绍一下这些选项和设置：

-   `addopts = --strict-markers --strict-config -ra`
    -   `addopts` 设置使我们能够列出在此项目中始终要运行的 pytest 标志。
    -   `--strict-markers` 告诉 pytest，对于测试代码中遇到的任何未注册标记，引发错误而不是警告。开启此选项以避免标记名称拼写错误。
    -   `--strict-config` 告诉 pytest，对于解析配置文件时遇到的任何困难，引发错误。默认是警告。开启此选项以避免配置文件拼写错误未被发现。
    -   `-ra` 告诉 pytest 在测试运行结束时显示额外的测试摘要信息。默认情况下，仅在测试失败和错误时显示额外信息。`-ra` 中的 `a` 部分告诉 pytest 显示除通过测试之外的所有信息。这会在失败和错误测试的基础上增加跳过、预期失败和意外通过的测试。

-   `testpaths = tests`
    -   `testpaths` 设置告诉 pytest，如果你没有在命令行上给出文件或目录名称，应该在哪里查找测试。将 `testpaths` 设置为 `tests` 告诉 pytest 在 `tests` 目录中查找。
    -   乍一看，将 `testpaths` 设置为 `tests` 似乎有些多余，因为 pytest 反正也会在那里查找，而且我们的 `src` 或 `docs` 目录中没有任何 `test_` 文件。然而，指定 `testpaths` 目录可以节省一些启动时间，特别是当我们的 `docs`、`src` 或其他目录相当大时。

-   `markers = ...`
    -   `markers` 设置用于声明标记，就像我们在[第 79 页的“使用自定义标记选择测试”](https://example.com)中所做的那样。

你可以在配置文件中指定更多配置设置和命令行选项，通过运行 `pytest --help` 可以查看所有选项。

## 使用 tox.ini、pyproject.toml 或 setup.cfg 替代 pytest.ini

如果你正在为一个已有 `pyproject.toml`、`tox.ini` 或 `setup.cfg` 文件的项目编写测试，你仍然可以使用 `pytest.ini` 来存储你的 pytest 配置设置。或者，你也可以将配置设置存储在这些替代配置文件中的任何一个。这两种非 ini 文件的语法略有不同，因此我们将逐一介绍。

## tox.ini

`tox.ini` 文件包含 tox 的设置，这在第 11 章 tox 和持续集成（第 151 页）中有更详细的介绍。它也可以包含一个 `[pytest]` 部分。并且因为它也是一个 `.ini` 文件，下面的 `tox.ini` 示例与前面展示的 `pytest.ini` 示例几乎完全相同。唯一的区别是还会有一个 `[tox]` 部分。

一个示例 `tox.ini` 文件如下所示：

```
ch8/alt/tox.ini
[tox]
; tox specific settings

[pytest]
addopts =
    --strict-markers
    --strict-config
    -ra

testpaths = tests

markers =
    smoke: subset of tests
    exception: check for expected exceptions
```

## pyproject.toml

`pyproject.toml` 文件最初是为打包 Python 项目而设计的；然而，Poetry¹ 和 Flit² 项目使用 `pyproject.toml` 来定义项目设置。在 Flit 和 Poetry 出现之前一直是标准打包工具的 Setuptools 库，传统上并不使用 `pyproject.toml`。

1. https://python-poetry.org
2. https://flit.readthedocs.io

不过，你现在可以将 Setuptools 与 `pyproject.toml` 一起使用。³ 在 2018 年，一个名为 Black⁴ 的 Python 代码格式化工具开始流行起来。配置 Black 的唯一方法就是使用 `pyproject.toml`。从那时起，越来越多的工具开始支持将配置存储在 `pyproject.toml` 中，包括 pytest。

因为 TOML⁵ 是一种与 `.ini` 文件不同的配置文件标准，所以格式略有不同，但相当容易习惯。格式如下所示：

```
ch8/alt/pyproject.toml
[tool.pytest.ini_options]
addopts = [
    "--strict-markers",
    "--strict-config",
    "-ra"
    ]

testpaths = "tests"

markers = [
    "smoke: subset of tests",
    "exception: check for expected exceptions"
]
```

你不是以 `[pytest]` 开头，而是以 `[tool.pytest.ini_options]` 开始该部分。设置值需要用引号括起来，设置值的列表需要是括号中的字符串列表。

## setup.cfg

`setup.cfg` 文件格式更像 `.ini`。以下是我们配置示例作为 `setup.cfg` 文件的样子：

```
ch8/alt/setup.cfg
[tool:pytest]
addopts =
    --strict-markers
    --strict-config
    -ra

testpaths = tests

markers =
    smoke: subset of tests
    exception: check for expected exceptions
```

3. https://setuptools.readthedocs.io/en/latest/build_meta.html
4. https://pypi.org/project/black
5. https://toml.io/en

这里，它与 `pytest.ini` 唯一明显的区别是部分说明符 `[tool:pytest]`。

然而，pytest 文档警告说，`.cfg` 解析器与 `.ini` 文件解析器不同，这种差异可能会导致难以追踪的问题。⁶

## 确定根目录和配置文件

甚至在开始查找要运行的测试文件之前，pytest 就会读取配置文件——`pytest.ini` 文件或包含 pytest 部分的 `tox.ini`、`setup.cfg` 或 `pyproject.toml` 文件。

如果你传入了一个测试目录，pytest 就从那里开始查找。如果你传入了多个文件或目录，pytest 从它们的共同祖先开始。如果你没有传入文件或目录，它从当前目录开始。如果 pytest 在起始目录找到配置文件，那就是根目录。如果没有，pytest 会向上遍历目录树，直到找到一个包含 pytest 部分的配置文件。一旦 pytest 找到配置文件，它会将找到它的目录标记为根目录，即 `rootdir`。这个根目录也是测试节点 ID 的相对根目录。它还会告诉你它在哪里找到了配置文件。

关于使用哪个配置文件以及根目录在哪里的规则，起初可能看起来令人困惑。然而，拥有一个定义明确的 `rootdir` 搜索过程，并让 pytest 显示 `rootdir` 是什么，使我们能够在不同级别运行测试，并确信 pytest 会找到正确的配置文件。例如，即使你切换到 tests 目录深处的一个测试子目录，pytest 仍然会在项目顶部找到你的配置文件。

即使你不需要任何配置设置，在项目顶部放置一个空的 `pytest.ini` 仍然是一个好主意。如果你没有任何配置文件，pytest 会一直搜索到文件系统的根目录。最好的情况是，这只会导致 pytest 查找时的轻微延迟。最坏的情况是，它会在途中找到一个与你的项目无关的配置文件。

一旦定位到配置文件，pytest 会在测试运行的顶部打印出它使用的 `rootdir` 和配置文件：

```
$ cd /path/to/code/ch8/project
$ pytest
============================= test session starts ==============================
platform darwin -- Python 3.x.y, pytest-x.y.z, py-1.x.y, pluggy-0.x.y
rootdir: /path/to/code/ch8/project, configfile: pytest.ini, testpaths: tests
collected 28 items

tests/api/test_add.py ....                                          [ 17%]
tests/api/test_config.py .                                           [ 21%]
...
tests/api/test_update.py ....                                        [ 96%]
tests/api/test_version.py .                                         [100%]
============================== 28 passed in 0.14s ==============================
```

如果你设置了 `testpaths`，它也会显示出来，我们确实设置了。这很好。

请注意，对于本书中的大多数示例，你不会看到这个头部信息，因为它已被移除，目的仅仅是为了使示例更短、更易于阅读。

## 使用 conftest.py 共享本地 fixtures 和钩子函数

`conftest.py` 文件用于存储 fixtures 和钩子函数。（Fixtures 在第 3 章 pytest Fixtures（第 31 页）中描述，钩子函数在第 15 章构建插件（第 205 页）中讨论。）你可以在一个项目中拥有任意多个 `conftest.py` 文件，甚至每个测试子目录一个。在 `conftest.py` 文件中定义的任何内容都适用于该目录及其所有子目录中的测试。

如果你在 tests 级别有一个顶层的 `conftest.py` 文件，其中定义的 fixtures 可以用于顶层 tests 目录及其下的所有测试。然后，如果有特定的 fixtures 只适用于某个子目录，它们可以在该子目录中的另一个 `conftest.py` 文件中定义。例如，GUI 测试可能需要与 API 测试不同的 fixtures，并且它们可能还想共享一些。

然而，最好尝试坚持使用一个 `conftest.py` 文件，这样你可以轻松找到 fixture 定义。即使你总是可以通过使用 `pytest --fixtures -v` 找到 fixture 的定义位置，但如果你知道它要么在你正在查看的测试文件中，要么在另一个文件 `conftest.py` 中，那仍然更容易。

## 避免测试文件名冲突

`__init__.py` 文件以一种方式影响 pytest，且仅此一种：它允许你拥有重复的测试文件名。

如果你在每个测试子目录中都有 `__init__.py` 文件，你可以在多个目录中拥有相同的测试文件名。就是这样——拥有 `__init__.py` 文件的唯一原因。

以下是一个示例：

```
$ cd /path/to/code/ch8/dup
$ tree tests_with_init
tests_with_init
├── api
│   ├── __init__.py
│   └── test_add.py
├── cli
│   ├── __init__.py
│   └── test_add.py
└── pytest.ini
```

我们可能想通过 API 和 CLI 测试一些添加功能，因此在两者中都有 `test_add.py` 似乎是合理的。

只要我们在 `api` 和 `cli` 目录中也有 `__init__.py` 文件，这个测试就可以正常工作：

```
$ pytest -v tests_with_init
============================= test session starts =============================
collected 2 items

tests_with_init/api/test_add.py::test_add PASSED                          [ 50%]
tests_with_init/cli/test_add.py::test_add PASSED                           [100%]

============================== 2 passed in 0.02s ===============================
```

然而，如果我们省略 `__init__.py` 文件，它将无法工作。以下是相同的目录，没有 `__init__.py` 文件：

```
$ tree tests_no_init
tests_no_init
├── api
│   └── test_add.py
├── cli
│   └── test_add.py
└── pytest.ini
```

当我们尝试运行测试时，会得到一个错误：

```
$ pytest -v tests_no_init
============================= test session starts =============================
collected 1 item / 1 error
```

## 复习

在本章中，我们查看了所有与测试相关但并非测试文件的文件：

-   每个项目可以在一个主要配置文件中设置 pytest：pytest.ini、pyproject.toml、tox.ini 或 setup.cfg。
-   pytest 将主要配置文件所在的位置称为根目录或 rootdir。
-   设置保存在配置文件中，包括通过 addopts 配置设置定义的选项和标志。
-   conftest.py 文件用于存放同一目录或其下所有测试共享的 fixture 和钩子函数。
-   测试子目录中的 `__init__.py` 文件允许你重复使用测试文件名。

## 练习

现在开始习惯添加和编辑配置文件，将帮助你理解它们可以多么简单而强大。这些练习侧重于主要配置文件。

以下练习基于 /path/to/code/exercises/ch8 目录，其结构如下：

```
exercises/ch8
├── pytest.ini
└── tests
    ├── a
    │   └── test_x.py
    └── b
        └── test_x.py
```

1.  进入 /path/to/code/exercises/ch8 并运行 pytest。
    -   根目录是什么？
    -   使用的配置文件是什么？
    -   你还应该看到一条错误消息。它说了什么？
2.  在 pytest.ini 文件中，将 testpaths 设置为 tests/a。
    -   这能修复错误吗？
3.  将 testpaths 从 tests/a 更改为 tests。在 a 和 b 目录中添加 __init__.py 文件。
    -   这能修复错误吗？
4.  将 addopts 设置为 -v 并重新运行 pytest。
    -   行为发生了什么变化？
5.  创建一个 tests/pyproject.toml 文件。
    -   将 addopts 设置为 "-v"。
    -   从 exercises/ch8 目录运行一次 pytest，再从 exercises/ch8/tests 目录运行一次。
    -   根目录和配置文件是否不同？
    -   如果是，为什么？

## 下一步

在为软件项目编写测试时，了解有多少应用代码正在被测试以及是否存在未测试的部分会很有用。在下一章中，我们将使用代码覆盖率工具 coverage.py 和 pytest-cov，来查看 Cards 项目中有多少源代码被[第 7 章，策略，第 99 页](#)中开发的测试套件所测试。

# 第 9 章
覆盖率

在[第 7 章，策略，第 99 页](https://pragprog.com/titles/bopytest2/source_code)中，我们通过分析 Cards 项目的面向用户的功能，基于测试策略生成了一个初始的测试用例列表。本书源代码 ch7 目录¹中的测试是这些测试用例的实现，它们通过 API 测试 Cards。但我们如何知道这些测试是否彻底测试了我们的代码呢？这就是代码覆盖率的用武之地。

测量代码覆盖率的工具会在测试套件运行时监视你的代码，并跟踪哪些行被执行了，哪些没有。这个测量值——称为*行覆盖率*——是通过运行的总行数除以代码总行数计算得出的。代码覆盖率工具还可以告诉你控制语句中的所有路径是否都被执行，这个测量值称为*分支覆盖率*。

代码覆盖率无法告诉你测试套件是否良好；它只能告诉你应用代码中有多少被测试套件执行了。但这本身就是有用的信息。

Coverage.py² 是首选的 Python 代码覆盖率测量工具。而 pytest-cov³ 是一个流行的 pytest 插件，通常与 coverage.py 结合使用，使命令行更短一些。在本章中，我们将使用这两个工具，来查看我们在上一章为 Cards 项目开发的测试套件中是否遗漏了任何重要内容。

## 将 coverage.py 与 pytest-cov 一起使用

coverage.py 和 pytest-cov 都是第三方包，使用前需要安装：

1.  https://pragprog.com/titles/bopytest2/source_code
2.  https://coverage.readthedocs.io
3.  https://pytest-cov.readthedocs.io

```
$ pip install coverage
$ pip install pytest-cov
```

要使用 coverage.py 运行测试，你需要添加 --cov 标志，并提供要测量的代码路径或正在测试的已安装包。在我们的例子中，Cards 项目是一个已安装的包，所以我们将使用 --cov=cards 来测试它。

正常的 pytest 输出之后是覆盖率报告，如下所示：

```
$ cd /path/to/code
$ pytest --cov=cards ch7
============================= test session starts =============================
collected 27 items

ch7/test_add.py .....                                                  [ 18%]
ch7/test_config.py .                                                    [ 22%]
ch7/test_count.py ...                                                   [ 33%]
ch7/test_delete.py ...                                                  [ 44%]
ch7/test_finish.py ....                                                 [ 59%]
ch7/test_list.py ..                                                     [ 66%]
ch7/test_start.py ....                                                  [ 81%]
ch7/test_update.py ....                                                 [ 96%]
ch7/test_version.py .                                                  [100%]

---------- coverage: platform darwin, python 3.x.y ----------
Name                                        Stmts   Miss  Cover
---------------------------------------------------------------
venv/lib/python3.x/site-packages/cards/__init__.py      3      0   100%
venv/lib/python3.x/site-packages/cards/api.py          72      3    96%
venv/lib/python3.x/site-packages/cards/cli.py          86     53    38%
venv/lib/python3.x/site-packages/cards/db.py           23      0   100%
---------------------------------------------------------------
TOTAL                                       184     56    70%
============================= 27 passed in 0.12s ==============================
```

上面的输出是由 coverage 的报告功能生成的，即使我们没有直接调用 coverage。命令 `pytest --cov=cards ch7` 告诉 pytest-cov 插件：

-   在运行 ch7 中的测试时，使用 --source=cards 运行 coverage，并且
-   运行 coverage report 以生成终端行覆盖率报告。

我们可以直接使用 coverage 来完成所有这些操作。如果没有 pytest-cov，命令将如下所示：

```
$ coverage run --source=cards -m pytest ch7
$ coverage report
```

生成的输出报告是相同的，这有点令人惊讶。即使 cards 的源代码位于 /path/to/code/cards_proj/src/cards，覆盖率报告也是针对虚拟环境中已安装的包。虚拟环境中 Cards 源文件的路径长得令人恼火，但仍然有用。虚拟环境路径是正确的路径，因为那是测试期间代码运行的地方。然而，代码也存在于本地 cards_proj 目录中。让 coverage 列出本地 cards_proj 目录会很好。幸运的是，有一个解决方法可以告诉 coverage 本地 cards_proj 代码与已安装的代码相同，并使用本地位置代替。

如果你使用本书的源代码尝试相同的命令，你会得到不同的结果。原因是因为源代码包含一个 .coveragerc 文件，其内容如下：

```
.coveragerc
[paths]
source =
    cards_proj/src/cards
    */site-packages/cards
```

这个文件是 coverage.py 的配置文件，source 设置告诉 coverage 将 cards_proj/src/cards 目录视为与 */site-packages/cards 中已安装的 cards 相同。星号 (*) 是一个通配符，可以节省我们一些输入，也使得路径适用于多个 Python 版本。输入完整的 /path/to/venv/lib/python3.x/site-packages/cards 路径只会匹配一个特定的 Python 版本。

以下是修改 .coveragerc 后的输出：

```
$ pytest --cov=cards ch7
============================= test session starts ==============================
collected 27 items

...实际测试运行已省略...

----------- coverage: platform darwin, python 3.x.y -----------
Name                              Stmts   Miss  Cover
------------------------------------------------------
cards_proj/src/cards/__init__.py       3      0   100%
cards_proj/src/cards/api.py           72      3    96%
cards_proj/src/cards/cli.py           86     53    38%
cards_proj/src/cards/db.py            23      0   100%
------------------------------------------------------
TOTAL                                 184     56    70%
============================== 27 passed in 0.12s ===============================
```

报告现在列出了本地文件而不是已安装的位置。更短的路径有助于我们将注意力集中在重要部分：覆盖率报告。但结合我们对测试代码的了解，这份报告有意义吗？

`__init__.py` 和 `db.py` 文件的覆盖率为 100%，这意味着我们的测试套件运行了这些文件中的每一行代码。这并不能说明测试是否充分，或者测试能否捕获所有失败的可能性。但至少它告诉我们，测试套件运行了每一行代码，这让人感觉不错。

`cli.py` 文件的覆盖率为 38%。这看起来可能高得惊人，因为我们还没有测试 CLI。问题的简短答案是：`cli.py` 被 `__init__.py` 导入，因此所有函数定义都被执行了，但没有任何函数*内容*被执行。

我们现在真正关心的是 `api.py` 文件。它的测试覆盖率为 96%。这是好是坏？我们还不知道。我们需要查看实际代码，看看哪些行被遗漏了，才能判断测试这些行是否重要。我们可以通过*终端报告*或*HTML 报告*来找出遗漏的行。

要在终端报告中添加遗漏的行，我们可以重新运行测试并添加 `--cov-report=term-missing` 标志，如下所示：

```
$ pytest --cov=cards --cov-report=term-missing ch7
```

或者我们可以运行 `coverage report --show-missing`，如下所示：

```
$ coverage report --show-missing
Name                           Stmts   Miss  Cover   Missing
-----------------------------------------------------------
cards_proj/src/cards/__init__.py      3      0   100%
cards_proj/src/cards/api.py          72      3    96%   75, 79, 81
cards_proj/src/cards/cli.py          86     53    38%   20, 28-31, 38-42, 53-65, 75-80, 87-91, 98-102, 109-110, 117-118, 126-127, 131-136, 143-146
cards_proj/src/cards/db.py           23      0   100%
-----------------------------------------------------------
TOTAL                             184     56    70%
```

重要的是要知道，即使你使用 `pytest-cov` 运行覆盖率，你仍然可以直接使用 `coverage` 来访问报告。

现在我们有了未测试行的行号，可以在编辑器中打开文件并查看遗漏的行。不过，查看 HTML 报告更容易。

## 生成 HTML 报告

使用 coverage.py，我们可以生成 HTML 报告，以更详细地查看覆盖率数据。该报告可以通过使用 `--cov-report=html` 标志生成，也可以在运行之前的覆盖率运行后执行 `coverage html` 来生成：

```
$ cd /path/to/code
$ pytest --cov=cards --cov-report=html ch7
```

或

```
$ pytest --cov=cards ch7
$ coverage html
```

任一命令都会要求 coverage.py 生成 HTML 报告。报告名为 `htmlcov/`，放置在运行命令的目录中。

用浏览器打开 `htmlcov/index.html`，你会看到：

![](img/8ce8a0431205b984d8bf8f61752c8633_142_0.png)

点击 `api.py` 文件会显示该文件的报告，如下所示：

![](img/8ce8a0431205b984d8bf8f61752c8633_142_1.png)

报告顶部显示了覆盖的行百分比（96%）、语句总数（72）以及运行的语句数（69）、遗漏的语句数（3）和排除的语句数（0）。向下滚动，你可以看到被高亮显示的遗漏行：

![](img/8ce8a0431205b984d8bf8f61752c8633_143_0.png)

看起来 `list_cards()` 函数有几个可选参数——owner 和 state——允许对列表进行过滤。我们的测试套件没有测试这些行。

我们应该添加测试来覆盖这些行吗？如果我们回顾一下测试策略，记住我们决定通过 API 测试用户可见的功能。如果它在 CLI 中也可见，那么它对用户就是可见的。所以让我们检查一下：

```
$ cards list --help
Usage: cards list [OPTIONS]

  List cards in db.

Options:
  -o, --owner TEXT
  -s, --state TEXT
  --help              Show this message and exit.
```

是的。`cards list` 命令允许传递这些参数。看起来我们在生成初始测试用例列表时遗漏了这部分功能。因此，我们需要至少将以下测试用例添加到我们的列表中：

- 带有 owner 的列表，按所有者过滤
- 带有 state 的列表，按状态过滤
- 带有 owner 和 state 的列表，同时按两者过滤

这些测试用例应该能覆盖我们遗漏的三行代码，这很好，因为它们似乎是需要测试的重要功能。

## 从覆盖率中排除代码

在上一节生成的 HTML 报告中，注意包含了一列，显示“0 excluded”。这指的是 coverage 的一个功能，允许我们排除一些行不进行测试。在 Cards 中，我们没有排除任何内容。但将一些代码排除在覆盖率计算之外并不罕见。

例如，一个既可以导入也可以直接运行的模块可能包含这样的代码块：

```
if __name__ == '__main__':
    main()
```

这个命令告诉 Python，如果我们直接调用模块（如 `python some_module.py`），则运行 `main()`，但如果模块被导入，则不运行该代码。

这类代码块通常通过简单的 pragma 语句排除在测试之外：

```
if __name__ == '__main__':  # pragma: no cover
    main()
```

这告诉 coverage 排除单行或代码块。在这个示例中，你不必在两行代码上都放置 pragma。将其放在 if 语句上就涵盖了整个代码块。

> 警惕覆盖率驱动的开发

在“生成 HTML 报告”（第 127 页）中使用 coverage.py 生成的覆盖率报告表明，我们的测试套件没有运行代码的哪些行，这有助于我们确定是否有未测试但应该测试的功能。在我们的案例中，报告表明有三个合理的遗漏测试用例。然而，如果过滤功能对用户不可见，因此不是我们测试策略的一部分，我们将需要做出不同的决策，例如：

* 我们应该将此功能添加到 CLI 吗？
* 我们应该从 API 中移除此功能吗？
* 我们应该添加测试用例，因为我们计划很快将此功能添加到 CLI 吗？
* 我们应该接受低于 100% 的覆盖率吗？
* 我们应该用 `# pragma: no cover` 假装代码不存在吗？
* 我们应该添加测试用例仅仅是为了覆盖这些行，让我们达到 100% 吗？

我认为最后一个选项是最糟糕的。

具体到 Cards 中遗漏的三行代码，pragma 选项同样糟糕。然而，有时排除是合理的，例如当使用 `__name__ == '__main__'` 代码块时，如前面在“从覆盖率中排除代码”（第 129 页）中所讨论的。

其他选项根据情况都是合理的选择。

仅仅为了达到 100% 而添加测试的问题在于，这样做会掩盖这些行未被使用、因此应用程序不需要的事实。它还增加了不必要的测试代码和编码时间。

## 在测试上运行覆盖率

除了使用覆盖率来确定我们的测试套件是否覆盖了应用程序代码的每一行之外，让我们将测试目录添加到覆盖率报告中：

```
$ pytest --cov=cards --cov=ch7 ch7
============================= test session starts =============================
collected 27 items

...actual test run omitted...

----------- coverage: platform darwin, python 3.x.y -----------
Name                           Stmts   Miss  Cover
--------------------------------------------------
cards_proj/src/cards/__init__.py      3      0   100%
cards_proj/src/cards/api.py          71      3    96%
cards_proj/src/cards/cli.py          71     39    45%
cards_proj/src/cards/db.py           23      0   100%
ch7/conftest.py                      22      0   100%
ch7/test_add.py                      31      0   100%
ch7/test_config.py                    2      0   100%
ch7/test_count.py                     9      0   100%
ch7/test_delete.py                   28      0   100%
ch7/test_finish.py                   13      0   100%
ch7/test_list.py                     11      0   100%
ch7/test_start.py                    13      0   100%
ch7/test_update.py                   21      0   100%
ch7/test_version.py                   5      0   100%
--------------------------------------------------
TOTAL                               323     42    87%
============================= 27 passed in 0.14s ==============================
```

`--cov=cards` 命令告诉 coverage 监视 `cards` 包。`--cov=ch7` 命令告诉 coverage 监视 `ch7` 目录，我们的测试就位于该目录中。

我们为什么要这样做？当然我们会运行所有的测试，对吧？并不总是如此。在所有编程中，尤其是在编写测试时，一个常见的错误是是通过复制/粘贴/修改的方式添加一个新的测试函数。对于一个新的测试函数，我们可能会复制一个现有的函数，将其粘贴为一个新函数，然后修改代码以满足新的测试用例。如果我们忘记更改函数名，那么两个函数将具有相同的名称，并且只有文件中的最后一个函数会被运行。通过将测试代码包含在覆盖率源中，可以很容易地捕获重复命名测试的问题。

类似的问题也可能发生在大型测试模块中，当我们忘记了所有函数名称，并意外地将第二个测试函数命名为与前一个相同的名称时。

第三个问题更为微妙。coverage 有能力合并来自多个测试会话的报告。这在持续集成中测试不同硬件时是必要的。某些测试可能特定于某些硬件，而在其他硬件上被跳过。合并报告（如果我们包含测试）将帮助我们确保所有测试最终至少在某些硬件上运行过。它还有助于发现未使用的 fixture 或 fixture 内的死代码。

## 在目录上运行 Coverage

我们一直在已安装的包 `cards` 上运行 coverage。但 Python 世界远不止构建可安装的包。除了包之外，我们还可以让 coverage 关注目录和文件。让我们看看如何在目录上运行 coverage。

在 `ch9/some_code` 目录中，我们有几个源代码模块和一个测试模块：

```
$ tree ch9/some_code
ch9/some_code
├── bar_module.py
├── foo_module.py
└── test_some_code.py
```

为了演示将 coverage 指向路径而不是包，让我们留在顶级代码目录中，并从那里运行测试：

```
$ pytest --cov=ch9/some_code ch9/some_code/test_some_code.py
============================= test session starts =============================
collected 2 items

ch9/some_code/test_some_code.py ..                                      [100%]

----------- coverage: platform darwin, python 3.x.y -----------
Name                          Stmts   Miss  Cover
-------------------------------------------------
ch9/some_code/bar_module.py       4      1    75%
ch9/some_code/foo_module.py          2      0   100%
ch9/some_code/test_some_code.py      6      0   100%
----------------------------------------------------
TOTAL                                12      1    92%
============================== 2 passed in 0.03s ==============================
```

我们通过 `--cov=ch9/some_code` 传递了目录。我们也可以直接从 `ch9` 目录运行所有内容：

```
$ cd /path/to/code/ch9
$ pytest --cov=some_code some_code/test_some_code.py
```

或者甚至只是：

```
$ pytest --cov=some_code some_code
```

因为 `test_some_code.py` 是唯一的测试文件，这两个 pytest 命令是等效的。

现在让我们看一个奇怪的边缘情况：单个文件。

## 在单个文件上运行 Coverage

许多可爱的单文件 Python 应用程序可以使用一点测试覆盖率。单文件应用程序，有时称为脚本，通常不被打包或部署，而是作为单个文件共享。在这些情况下，将测试代码直接放入脚本中是很方便的。

这里有一个小例子：

```
ch9/single_file.py
def foo():
    return "foo"

def bar():
    return "bar"

def baz():
    return "baz"

def main():
    print(foo(), baz())

if __name__ == "__main__":  # pragma: no cover
    main()

# test code, requires pytest

def test_foo():
    assert foo() == "foo"

def test_baz():
    assert baz() == "baz"

def test_main(capsys):
    main()
    captured = capsys.readouterr()
    assert captured.out == "foo baz\n"
```

运行时的样子如下：

```
$ cd /path/to/code/ch9
$ python single_file.py
foo baz
```

我们可以通过将 `python` 替换为 `pytest` 来在其上运行测试：

```
$ pytest single_file.py
```

但是覆盖率呢？如果这个脚本位于包含一堆其他内容的目录中，我们不能简单地将目录传递给 coverage，因为我们只想测量这个单个文件。

在这种情况下，我们将文件视为一个包，即使没有导入任何内容，并使用 `--cov=single_file` 而不带 `.py` 扩展名：

```
$ pytest --cov=single_file single_file.py
============================= test session starts =============================
collected 3 items

single_file.py ...                                              [100%]

----------- coverage: platform darwin, python 3.x.y -----------
Name                Stmts   Miss  Cover
---------------------------------------
single_file.py         16      1    94%
---------------------------------------
TOTAL                  16      1    94%
============================== 3 passed in 0.02s ===============================
```

pytest 的美妙之处之一是我们甚至不需要导入 pytest。要向脚本添加测试，我们只需添加它们。但是，如果我们确实需要使用参数化或标记，你可以将导入放在 `if __name__ == '__main__'` 块的 `else` 块中：

```
if __name__ == '__main__':  # pragma: no cover
    main()
else:
    import pytest
```

这样，当你在运行测试时它就在那里，但对于任何只是将你的脚本用作脚本的人来说都不是必需的。

## 回顾

在本章中，我们使用了 coverage.py 和 pytest-cov 来测量代码覆盖率，并使用了相当多的命令和选项。

对于使用 pytest-cov 运行 coverage，使用：

- `pytest --cov=cards <test path>` 以运行并显示简单报告
- `pytest --cov=cards --cov-report=term-missing <test path>` 以显示哪些行未运行
- `pytest --cov=cards --cov-report=html <test path>` 以生成 HTML 报告

对于单独运行 coverage，使用：

- `coverage run --source=cards -m pytest <test path>` 以运行测试套件并收集覆盖率
- `coverage report` 以显示简单的终端报告
- `coverage report --show-missing` 以显示哪些行未运行
- `coverage html` 以生成 HTML 报告

即使你从 `pytest --cov=...` 运行了 coverage，你也可以使用 `coverage report` 和 `coverage html` 运行不同的报告或生成 HTML。

`--cov` 和 `--source` 标志告诉 coverage 要监视哪些代码，可以是已安装包的名称，也可以是应用程序代码的路径。

coverage.py 和 pytest-cov 的功能远不止我们在这里*涵盖*的内容。（明白吗？哈！好吧，我不说了。）请在各自工具的文档中阅读有关合并多次运行的覆盖率、分支覆盖率等更多信息。

## 练习

运行几次 coverage 将帮助你了解它有多容易和强大。我们将从简单的开始，并在这些练习中增加一点趣味性。

1. `single_file.py` 的覆盖率显示为 94%。
   - 添加一个命令行标志以在终端报告中包含哪些行缺失。
   - *奖励：* 添加或更改一个测试以达到 100%。
2. `some_code` 的示例显示覆盖率为 92%。
   - 生成 HTML 报告以找出缺少哪些代码。
   - *奖励：* 添加或更改一个测试以达到 100%。
3. 对于 Cards，我们发现 `api.py` 中与过滤列表命令相关的几行缺失代码。
   - 运行覆盖率报告，确保你在 `api.py` 中看到三行缺失的代码。
   - 通过编写三个新的测试函数来扩展 `ch7/test_list.py`，以满足新的测试用例：
     - 带有 `owner` 的列表以按所有者过滤
     - 带有 `state` 的列表以按状态过滤
     - 带有 `owner` 和 `state` 的列表以同时按两者过滤
   - 运行覆盖率报告以查看是否已覆盖缺失的行。

## 下一步

到目前为止，我们基本上忽略了 Cards 的用户界面——CLI。在下一章中，我们将使用 mock 为 CLI 编写测试。你还将学习在测试中使用和滥用 mock 的各种方式。

# 第 10 章
## Mocking

在上一章中，我们通过 API 测试了 Cards 项目。在本章中，我们将测试 CLI。当我们在[编写测试策略，第 108 页](Writing a Test Strategy, on page 108)中为 Cards 项目编写测试策略时，我们包含了以下陈述：

- 充分测试 CLI 以验证 API 是否被所有功能正确调用。

我们将使用 mock 包来帮助我们完成这项工作。作为 Python 标准库的一部分，自 Python 3.3 起作为 `unittest.mock` 发布，¹ mock 包用于替换系统的各个部分，以将我们的应用程序代码的某些部分与系统的其余部分隔离开来。*Mock 对象*有时被称为*测试替身*、*间谍*、*伪造对象*或*存根*。在 pytest 自身的 `monkeypatch` fixture（在[使用 monkeypatch，第 54 页](Using monkeypatch, on page 54)中介绍）和 mock 之间，你应该拥有所有需要的测试替身功能。

在本章中，我们将看看如何使用 mock 来帮助我们测试 Cards CLI。我们还将看看如何使用 Typer 提供的 `CliRunner` 来辅助测试。

## 隔离命令行界面

Cards CLI 使用 Typer 库² 来处理所有命令行部分，然后将真正的逻辑交给 Cards API。在测试 Cards CLI 时，我们的想法是希望测试 `cli.py` 中的代码，并切断与系统其余部分的访问。为此，我们必须查看 `cli.py` 以了解它如何访问 Cards 的其余部分。

`cli.py` 模块通过导入 `cards` 来访问 Cards 系统的其余部分：

1. [https://docs.python.org/3/library/unittest.mock.html](https://docs.python.org/3/library/unittest.mock.html)
2. [https://pypi.org/project/typer](https://pypi.org/project/typer)

cards_proj/src/cards/cli.py
import cards

通过这个 cards 命名空间，cli.py 可以访问：

- cards.__version__（一个字符串）
- cards.CardDB（一个表示主要 API 方法的类）
- cards.InvalidCardID（一个异常）
- cards.Card（CLI 和 API 之间使用的主要数据类型）

大多数 API 访问是通过一个上下文管理器完成的，该管理器创建一个 cards.CardsDB 对象：

```python
cards_proj/src/cards/cli.py
@contextmanager
def cards_db():
    db_path = get_path()
    db = cards.CardsDB(db_path)
    yield db
    db.close()
```

大多数函数都通过该对象工作。例如，start 命令通过 db（一个 CardsDB 实例）访问 db.start()：

```python
cards_proj/src/cards/cli.py
@app.command()
def start(card_id: int):
    """Set a card state to 'in prog'."""
    with cards_db() as db:
        try:
            db.start(card_id)
        except cards.InvalidCardId:
            print(f"Error: Invalid card id {card_id}")
```

add 和 update 命令也使用我们之前用过的 cards.Card 数据结构：

```python
cards_proj/src/cards/cli.py
db.add_card(cards.Card(summary, owner, state="todo"))
```

而 version 命令则查找 cards.__version__：

```python
cards_proj/src/cards/cli.py
@app.command()
def version():
    """Return version of cards application"""
    print(cards.__version__)
```

为了测试 CLI 时知道要模拟什么，我们同时模拟 __version__ 和 CardsDB。

version 命令看起来很简单。它只是访问 cards.__version__ 并打印它。我们将从那里开始。但首先，让我们看看 Typer 如何帮助我们进行测试。

## 使用 Typer 进行测试

Typer 的一个很棒的功能是它提供了一个测试接口。通过它，我们可以调用应用程序，而无需诉诸使用 subprocess.run，这很好，因为我们无法模拟在单独进程中运行的东西。（我们在[使用 capsys，第 51 页](https://example.com)中简要查看了使用 subprocess.run 与 test_version_v1 的示例。）我们只需要将我们的 app——cards.app——和一个表示命令的字符串列表传递给 runner 的 invoke 函数。

这是一个调用 version 函数的示例：

```python
# ch10/test_typer_testing.py
from typer.testing import CliRunner
from cards.cli import app

runner = CliRunner()

def test_typer_runner():
    result = runner.invoke(app, ["version"])
    print()
    print(f"version: {result.stdout}")

    result = runner.invoke(app, ["list", "-o", "brian"])
    print(f"list:\n{result.stdout}")
```

在示例测试中：

- 要运行 `cards version`，我们运行 `runner.invoke(app, ["version"]).`
- 要运行 `cards list -o brian`，我们运行 `runner.invoke(app, ["list", "-o", "brian"]).`

我们不必在发送给应用程序的列表中包含 "cards"，其余的字符串会被分割成一个字符串列表。

让我们运行这段代码，看看会发生什么：

```bash
$ cd /path/to/code/ch10
$ pytest -v -s test_typer_testing.py::test_typer_runner
============================= test session starts =============================
collected 1 item

test_typer_testing.py::test_typer_runner
version: 1.0.0

list:
    ID    state    owner    summary
3 todo brian Finish second edition

PASSED
============================== 1 passed in 0.05s ==============================
```

看起来它工作正常，并且正在针对实时数据库运行。

然而，在我们继续之前，让我们编写一个名为 `cards_cli` 的辅助函数。我们知道在测试 CLI 期间会多次调用应用程序，所以让我们简化一下：

```python
ch10/test_typer_testing.py
import shlex

def cards_cli(command_string):
    command_list = shlex.split(command_string)
    result = runner.invoke(app, command_list)
    output = result.stdout.rstrip()
    return output

def test_cards_cli():
    result = cards_cli("version")
    print()
    print(f"version: {result}")

    result = cards_cli("list -o brian")
    print(f"list:\n{result}")
```

这允许我们让 `shlex.split()` 将 "list -o brian" 转换为 ["list", "-o", "brian"]，并获取输出并返回它。

现在我们准备好回到模拟了。

## 模拟属性

Cards API 的大部分是通过 `CardsDB` 对象访问的，但有一个入口点只是一个属性，`cards.__version__`。让我们看看如何使用模拟来确保 `cards.__version__` 的值通过 CLI 正确报告。

`mock` 包中有几种 `patch` 方法。我们将使用 `patch.object`。我们主要将其用作上下文管理器形式。以下是模拟 `__version__` 的样子：

```python
ch10/test_mock.py
from unittest import mock

import cards
import pytest
from cards.cli import app
from typer.testing import CliRunner

runner = CliRunner()

def test_mock_version():
    with mock.patch.object(cards, "__version__", "1.2.3"):
        result = runner.invoke(app, ["version"])
        assert result.stdout.rstrip() == "1.2.3"
```

在我们的测试代码中，我们导入 cards。生成的 cards 对象就是我们要修补的对象。在 with 块中用作上下文管理器的 mock.patch.object() 调用返回一个 mock 对象，该对象在 with 块结束后会被清理。

在这种情况下，cards 的 __version__ 属性在 with 块持续期间被替换为 "1.2.3"。然后我们使用 invoke 调用带有 "version" 命令的应用程序。version() 方法中的 print 语句会添加一个换行符，我们使用 result.stdout.rstrip() 来剥离它，以便更容易进行比较。

当从 CLI 代码调用 version() 方法时，__version__ 属性不是原始字符串，而是我们用 patch.object() 替换的字符串。

模拟是用其他东西替换我们系统的一部分，即模拟对象。使用模拟对象，我们可以做很多事情，比如设置属性值、可调用对象的返回值，甚至查看可调用对象是如何被调用的。

如果最后一部分令人困惑，你并不孤单。这种怪异是许多人完全避免模拟的原因之一。一旦你理解了这一点，其余部分就有点道理了。

在接下来的部分中，我们将看看如何模拟类和类的方法。

## 模拟类和方法

让我们看看如何测试 config：

```python
cards_proj/src/cards/cli.py
@app.command()
def config():
    """List the path to the Cards db."""
    with cards_db() as db:
        print(db.path())
```

cards_db() 是一个上下文管理器，返回一个 cards.CardsDB 对象。返回的对象然后用作 db 来调用 db.path()。所以我们有两件事要模拟：cards.CardsDB 和它的一个方法 path()。

我们将从类开始：

```python
ch10/test_mock.py
def test_mock_CardsDB():
    with mock.patch.object(cards, "CardsDB") as MockCardsDB:
        print()
        print(f"        class:{MockCardsDB}")
        print(f"return_value:{MockCardsDB.return_value}")
        with cards.cli.cards_db() as db:
            print(f"        object:{db}")
```

这是一个探索性测试函数，用于查看我们是否正确设置了模拟。
这次，我们希望 CardsDB 成为一个模拟对象。
如果有人调用一个模拟对象，会返回一个新的模拟对象。返回的模拟对象也可以作为原始对象的 return_value 属性访问。这看起来很奇怪，但它非常方便。
让我们在继续之前看看涉及的对象：

```bash
$ pytest -v -s test_mock.py::test_mock_CardsDB
============================= test session starts =============================
collected 1 item

test_mock.py::test_mock_CardsDB 
        class:<MagicMock name='CardsDB' id='140410645302384'>
return_value:<MagicMock name='CardsDB()' id='140410647097840'>
        object:<MagicMock name='CardsDB()' id='140410647097840'>
PASSED

============================== 1 passed in 0.03s ================================
```

当有人调用 CardsDB() 时，他们不会得到一个新的 CardsDB 对象，他们会得到分配给原始对象 return_value 属性的模拟对象。
正是这第二个模拟对象，即 CardsDB() 的返回值，我们可以更改 path 属性。具体来说，我们实际上也不想更改 path 属性，而是更改有人调用 path() 时的行为，所以再次，我们修改 return_value：

```python
ch10/test_mock.py
def test_mock_path():
    with mock.patch.object(cards, "CardsDB") as MockCardsDB:
        MockCardsDB.return_value.path.return_value = "/foo/"
        with cards.cli.cards_db() as db:
            print()
            print(f"{db.path=}")
            print(f"{db.path()=}")
```

让我们确保它真的有效：

```bash
$ pytest -v -s test_mock.py::test_mock_path
============================= test session starts =============================
```

## 使用 Autospec 保持 Mock 与实现同步

Mock 对象通常旨在替代真实实现。然而，默认情况下，它们会接受任何访问。例如，如果真实对象允许 `.start(index)`，我们希望我们的 mock 对象也允许 `.start(index)`。但这里有个问题。Mock 对象默认过于灵活。它们也会欣然接受 `star()`、任何拼写错误的方法、任何额外的参数，实际上任何东西。

起初，我们不会这样做；我们希望使用真实的方法名和正确的参数进行测试。但随后可能会发生 mock 漂移。当被模拟的接口发生变化，而测试代码中的 mock 没有随之变化时，就会发生 mock 漂移。

这种形式的 mock 漂移可以通过在创建 mock 时添加 `autospec=True` 来解决，就像我们为 `CardsDB` 所做的那样。没有它，mock 将允许你使用任何参数调用任何函数，即使这对被模拟的真实对象来说没有意义。

例如，让我们尝试用参数调用 `.path()` 并尝试调用 `.not_valid()`，一个不存在的函数：

```python
# ch10/test_mock.py
def test_bad_mock():
    with mock.patch.object(cards, "CardsDB") as CardsDB:
        db = CardsDB("/some/path")
        db.path()  # good
        db.path(35)  # invalid arguments
        db.not_valid()  # invalid function
```

这将顺利通过：

```
$ pytest -v -k bad_mock test_mock.py
============================= test session starts =============================
collected 7 items / 6 deselected / 1 selected

test_mock.py::test_bad_mock PASSED                                  [100%]

============================== 1 passed, 6 deselected in 0.03s ==============================
```

然而，我们不希望这样。许多正常的错误被没有 spec 的 mock 掩盖了：

- 在源代码中拼写错误方法，例如 `.pth()` 而不是 `.path()`
- 向 API 方法添加或删除参数，却忘记更改 CLI 中的调用代码
- 在重构过程中更改方法名称，同样忘记在所有地方进行更改

如果我们添加那点额外的代码 `autospec=True`，这些错误就会被测试捕获：

```python
# ch10/test_mock.py
def test_good_mock():
    with mock.patch.object(cards, "CardsDB", autospec=True) as CardsDB:
```

pytest 和 mock 将通过类似这样的行捕获我们的错误：

```
E    TypeError: too many positional arguments

or

E    AttributeError: Mock object has no attribute 'not_valid'
```

我们想要这种保护。所以尽可能总是使用 `autospec`。真正不能使用的情况是，被模拟的类或对象本身是动态的，具有动态方法，或者属性是在运行时添加的。Python 文档中有一个关于 autospec 的精彩章节。³

## 确保函数被正确调用

到目前为止，我们利用了 mock 方法的返回值来确保我们的应用程序代码正确处理返回值。但有时没有任何有用的返回值。在这些情况下，我们实际上可以询问 mock 对象它是否被正确调用。

`config` 命令调用 `.path()` 并打印返回值。因此我们可以 mock `.path()` 的返回值并测试 `config` 打印的内容。`count` 命令打印 `db.count()` 的输出，所以我们可以像测试 `config` 一样测试它。

但还有许多其他命令，我们无法通过检查输出来测试行为，因为没有输出。例如，`cards add some tasks -o brian`。

在调用 `cards_cli("add some tasks -o brian")` 之后，我们不会使用 API 来检查该项目是否已进入数据库，而是使用 mock 来确保 CLI 正确调用了正确的 API 方法。

`add` 命令的实现最终使用一个 `Card` 对象调用 `db.add_card()`：

```python
# cards_proj/src/cards/cli.py
db.add_card(cards.Card(summary, owner, state="todo"))
```

为了确保它被正确调用，我们可以询问 mock：

```python
# ch10/test_cli.py
def test_add_with_owner(mock_cardsdb):
    cards_cli("add some task -o brian")
    expected = cards.Card("some task", owner="brian", state="todo")
    mock_cardsdb.add_card.assert_called_with(expected)
```

如果 `add_card()` 没有被调用，或者使用了错误的类型或错误的对象内容调用，测试将失败。例如，如果我们在期望中将 Brian 的 "B" 大写，但在 CLI 调用中没有，我们将得到类似这样的结果：

```
...
E   AssertionError: expected call not found.
E   Expected: add_card(Card(summary='some task', owner='Brian', ...
E   Actual: add_card(Card(summary='some task', owner='brian', ...
...
```

`assert_called()` 有很多变体。请阅读文档⁴以获取完整列表和描述。当唯一的测试方法是确保某事被正确调用时，各种 `assert_called` 方法就能派上用场。

## 创建错误条件

现在让我们检查并确保 Cards CLI 正确处理错误条件。例如，这是 `delete` 命令的实现：

```python
# cards_proj/src/cards/cli.py
@app.command()
def delete(card_id: int):
    """Remove card in db with given id."""
    with cards_db() as db:
        try:
            db.delete_card(card_id)
        except cards.InvalidCardId:
            print(f"Error: Invalid card id {card_id}")
```

为了测试 CLI 对错误条件的处理，我们可以通过将异常分配给 mock 对象的 `side_effect` 属性来假装 `delete_card` 生成了一个异常，如下所示：

```python
# ch10/test_cli.py
def test_delete_invalid(mock_cardsdb):
    mock_cardsdb.delete_card.side_effect = cards.api.InvalidCardId
    out = cards_cli("delete 25")
    assert "Error: Invalid card id 25" in out
```

这几乎就是我们测试 CLI 所需的全部内容。我们已经讨论了 mock 返回值、断言 mock 函数如何被调用以及 mock 异常。对于许多应用程序，包括 Cards CLI，这就是我们需要的所有 mock 技术。然而，还有相当多的 mock 内容我们没有涵盖，因此如果您希望大量使用 mock，请务必阅读文档。

> Mock 测试的是实现，而非行为

使用 mock 时最大的问题之一是，当我们在测试中使用 mock 时，我们不再测试行为，而是测试*实现*。将测试重点放在测试实现上是危险且耗时的。一次完全有效的重构，比如更改一个变量名，如果该特定变量被 mock 了，可能会破坏测试。

我们有一个术语来描述在有效重构期间中断的测试：*变更检测器测试*。我们希望大多数测试仅在行为发生有效中断时才失败。当测试在代码更改时总是失败，它们就是变更检测器测试，通常弊大于利。

mock 有任何好处吗？当然有。有时它是生成异常或错误条件并确保代码正确处理它们的最简单方法。有时测试行为是不合理的，比如访问支付 API 或发送电子邮件。在这些情况下，确保代码在应该调用特定 API 方法时使用正确的参数调用它，是测试的一个不错选择。然而，了解在测试实现而非行为时您将面临什么，这很好。

## 在多层进行测试以避免 Mock

我们最初的 Cards 测试策略声明，“充分测试 CLI 以验证 API 是否为所有功能被正确调用”，可以按字面意思理解为检查 API 调用，就像我们使用 mock 所做的那样。然而，我们可以通过其他方式满足这一声明。

在测试 CLI 的同时，我们也可以使用 API。我们不会测试 API，而是使用它来检查通过 CLI 执行的操作的行为。让我们看一个例子：

```python
# ch10/test_cli_alt.py
def test_add_with_owner(cards_db):
    """
    A card shows up in the list with expected contents.
    """
    cards_cli("add some task -o brian")
    expected = cards.Card("some task", owner="brian", state="todo")
    all_cards = cards_db.list_cards()
    assert len(all_cards) == 1
    assert all_cards[0] == expected
```

作为对比，这是 mock 版本：

```python
# ch10/test_cli.py
def test_add_with_owner(mock_cardsdb):
    cards_cli("add some task -o brian")
    expected = cards.Card("some task", owner="brian", state="todo")
    mock_cardsdb.add_card.assert_called_with(expected)
```

Mock 测试的是 CLI 的实现，确保特定的 API 调用使用特定的参数被调用。混合层方法测试的是行为，确保结果是我们想要的。这种方法更不容易成为变更检测器，并且在重构期间更有可能保持有效。

---
³ https://docs.python.org/3/library/unittest.mock.html#autospeccing
⁴ https://docs.python.org/3/library/unittest.mock.html#unittest.mock.Mock.assert_called

第10章/test_cli_alt.py的其余部分展示了如何用混合层测试完全替代模拟。有趣的是，它的速度大约快了一倍：

```
$ pytest test_cli.py
============================= test session starts =============================
collected 17 items

test_cli.py ...................                                    [100%]

============================== 17 passed in 0.26s ===============================
$ pytest test_cli_alt.py
============================= test session starts =============================
collected 17 items

test_cli_alt.py ...................                                [100%]

============================== 17 passed in 0.11s ===============================
```

我们也可以通过另一种方式避免模拟。我们可以完全通过CLI来测试行为。这可能涉及解析卡片列表输出以验证数据库内容是否正确。

在API中，`add_card()`返回一个索引并提供一个`get_card(index)`方法，这有助于测试。CLI中没有这些功能，但从概念上讲，它们可以存在。我们或许可以添加`cards get index`或`cards info index`命令，允许我们检索单张卡片，而不必对所有操作都使用`cards list`。`list`命令也已经支持过滤。也许按索引过滤可以替代添加新命令。我们还可以为`cards add`添加输出，例如显示“卡片已添加到索引3”。这些修改属于“为可测试性而设计”的范畴。它们似乎也不是对界面的深度侵入，或许应在未来的版本中予以考虑。

## 使用插件辅助模拟

本章重点介绍了直接使用`unittest.mock`。然而，有许多插件可以帮助进行模拟，例如`pytest-mock`，这是一个通用插件，提供了一个`mocker`夹具，作为`unittest.mock`的轻量级包装器。使用`pytest-mock`的一个好处是，该夹具会自行清理，因此你不必像我们在示例中那样使用`with`块。

还有一些专用的模拟库，如果它们的侧重点与你正在测试的内容相符，也值得考虑：

- 用于模拟数据库访问，可尝试`pytest-postgresql`、`pytest-mongo`、`pytest-mysql`和`pytest-dynamodb`。
- 用于模拟HTTP服务器，可尝试`pytest-httpserver`。
- 用于模拟请求，可尝试`responses`和`betamax`。

还有更多工具，例如`pytest-rabbitmq`、`pytest-solr`、`pytest-elasticsearch`和`pytest-redis`。

这只是一个简短的示例。许多人喜欢使用mock来隔离系统的各个部分。如果你使用的是第三方服务，很可能有人已经制作了pytest插件或其他包来帮助模拟它。在自己动手编写模拟之前，快速搜索一下可能会节省你的时间。

## 回顾

在本章中，我们探讨了如何使用模拟和模拟对象来隔离测试代码层。模拟允许我们用模拟对象或其他代码替换应用程序代码的片段。此外：

- 模拟对象可以模拟返回值、引发异常，并记录它们的调用方式。
- 在模拟对象（如`CardsDB`）时使用`autospec=True`可以帮助避免模拟漂移，并确保我们在测试中对模拟的使用与被模拟对象的API一致。
- 返回值可以通过`mock_object.return_value = <new value>`来模拟。
- 异常可以通过`mock_object.side_effect = Exception`来模拟。

模拟对象在作为函数调用时会返回新的模拟对象，除非你设置了它们的`return_value`。

模拟有一些缺点，其中最重要的是在测试中使用模拟意味着你是在测试实现而不是测试行为。

在多个层进行测试是避免需要模拟的一种方法。

添加使测试更容易的功能是“为可测试性而设计”的一部分，可用于允许多个层级的测试或在更高层级进行测试。

## 练习

模拟是测试的强大工具，了解如何使用它很重要。现在花点时间玩玩模拟，将有助于巩固概念，并帮助你认识到未来测试中可能想要使用模拟的地方。

对于练习，我们将使用一个名为`my_info.py`的小脚本：

```
exercises/ch10/my_info.py
from pathlib import Path

def home_dir():
    return str(Path.home())

if __name__ == "__main__":
    print(home_dir())
```

`home_dir()`函数利用`pathlib`获取用户的主目录。只是为了向你展示它的工作原理，`__name__ == "__main__"`允许我们看到它的实际运行。以下是我的运行结果：

```
$ cd /path/to/code/exercises/ch10
$ python my_info.py
/Users/okken
```

显然，每个人的主目录都不同，所以这将很难测试。

1. 在`test_my_info.py`中，编写一个测试，使用mock将`Path.home()`的返回值更改为`"/users/fake_user"`，并检查`home_dir()`的返回值。
2. 编写另一个测试，同样调用`home_dir()`，但不是检查值，而是断言`Path.home()`被`home_dir()`调用。

## 下一步

随着API和CLI的测试完成，应用程序达到了100%的覆盖率，一切顺利。让我们保持这种状态。在下一章中，你将学习如何在每次代码更改时保持测试运行，以确保没有东西被破坏。

# 第11章

## tox与持续集成

当与一个团队共同处理同一个代码库时，持续集成（CI）能带来惊人的生产力提升。CI指的是定期将所有开发者的代码更改合并到共享仓库的做法——通常一天多次。即使独自处理项目，CI也非常有用。

大多数用于CI的工具都在服务器上运行（GitHub Actions就是一个例子）。tox是一个自动化工具，其工作方式与CI工具非常相似，但可以在本地运行，也可以与其他CI工具在服务器上结合使用。

在本章中，我们将探讨tox以及如何在Cards应用程序中设置它，以帮助我们在本地测试Cards。然后，我们将设置使用GitHub Actions在GitHub上进行测试。首先，让我们回顾一下CI到底是什么，以及它如何融入测试领域。

## 什么是持续集成？

在软件工程中，“持续集成”这个名称只有在历史背景下才有意义。在实施CI之前，软件团队使用版本控制来跟踪代码更新，不同的开发人员会在单独的代码分支上添加功能或修复错误。在某个时候，代码被合并、构建，并（希望）经过测试。这种合并的频率从“你的代码准备好了就合并”到定期计划的合并不等，可能是每周或每两周一次。这个合并阶段被称为集成，因为代码正在被整合在一起。

使用这种版本控制，代码冲突经常发生。因此，一些团队有专门的人员进行合并和调试合并冲突，有时还会拉入其他开发人员来帮助决策。一些合并错误直到测试时才被发现。而一些合并错误直到很久以后才被发现。

这显然不是编写软件的有趣方式。因此，CI应运而生。

CI工具自动构建和运行测试，通常由合并请求触发。由于构建和测试阶段是自动化的，开发人员可以更频繁地集成，甚至一天多次。这种频率使得分支之间的代码更改更小，减少了合并冲突的机会。结合Git等工具中自动合并的进步，我们得到了持续集成过程中的“持续”部分。

CI工具传统上自动化构建和测试过程。实际合并到最终主代码分支有时可以由CI系统处理。然而，更常见的是，工具在测试后停止。然后软件团队可以继续进行代码审查，并在版本控制系统中手动点击“合并”按钮。

乍一看，CI似乎对团队最有帮助。然而，CI为项目带来的自动化、便利性和一致性对单人项目也很有价值。

## 介绍tox

tox¹是一个命令行工具，允许你在多个环境中运行完整的测试套件。tox是学习CI的一个很好的起点。虽然它严格来说不是一个CI系统，但它的行为很像一个，并且可以在本地运行。我们将使用tox在多个Python版本中测试Cards项目。然而，tox不仅限于Python版本。你可以使用它来测试不同的依赖配置和不同操作系统的不同配置。

粗略概括一下，以下是tox工作原理的心智模型：

tox使用被测包在`setup.py`或`pyproject.toml`中的项目信息来创建可安装的分发包。它在`tox.ini`中查找环境列表，然后对于每个环境，tox

1. 在`.tox`目录中创建一个虚拟环境，
2. 通过pip安装一些依赖项，
3. 构建你的包，
4. 通过pip安装你的包，以及
5. 运行你的测试。

> 1. https://tox.wiki

在所有环境测试完毕后，tox 会报告一个总结，说明每个环境的测试情况。实际操作时你会更清楚其意义，下面我们来看看如何为 Cards 项目设置 tox。

> **tox 的替代方案**

尽管 tox 被许多项目使用，但也有一些功能类似的替代工具。nox 和 invoke 就是 tox 的两个替代品。本章主要聚焦于 tox，因为它是我使用的工具。

## 设置 tox

到目前为止，我们将 cards_proj 代码放在一个目录中，测试放在各章节目录中。现在我们将它们合并到一个项目中，并添加一个 tox.ini 文件。

以下是简化的代码布局：

```
cards_proj
├── LICENSE
├── README.md
├── pyproject.toml
├── pytest.ini
├── src
│   └── cards
│       └── ...
├── tests
│   ├── api
│   │   └── ...
│   └── cli
│       └── ...
└── tox.ini
```

你可以在 /path/to/code/ch11/cards_proj 探索完整项目。这是许多包项目的典型布局。

让我们看看 Cards 项目中的一个基本 tox.ini 文件：

```
ch11/cards_proj/tox.ini
[tox]
envlist = py310
isolated_build = True

[testenv]
deps =
    pytest
    faker
commands = pytest
```

在 `[tox]` 下，我们有 `envlist = py310`。这是告诉 tox 使用 Python 3.10 版本运行测试的简写。我们很快会添加更多 Python 版本，但目前使用一个版本有助于理解 tox 的流程。还要注意 `isolated_build = True` 这一行。Cards 项目在 pyproject.toml 文件中配置了 Python 的构建指令。对于所有通过 pyproject.toml 配置的包，我们需要设置 `isolated_build = True`。对于使用 setuptools 库的 setup.py 配置的项目，可以省略这一行。

在 `[testenv]` 下，`deps` 部分列出了 pytest 和 faker。这告诉 tox 我们需要安装这两个工具进行测试。如果需要，你可以指定使用哪个版本，例如 `pytest == 6.2.4` 或 `pytest >= 6.2.4`。

最后，`commands` 设置告诉 tox 在每个环境中运行 pytest。

## 运行 tox

在运行 tox 之前，你必须确保已安装它：

```
$ pip install tox
```

这可以在虚拟环境中完成。

然后运行 tox，只需运行……嗯……tox：

```
$ cd /path/to/code/ch11/cards_proj
$ tox
py310 recreate: /path/to/code/ch11/cards_proj/.tox/py310
py310 installdeps: pytest, faker
py310 inst: /path/to/code/ch11/cards_proj/
        .tox/.tmp/package/1/cards-1.0.0.tar.gz
py310 installed: ...
py310 run-test: commands[0] | pytest
============================= test session starts =============================
collected 51 items

tests/api/test_add.py .....                                        [  9%]
tests/api/test_config.py .                                          [ 11%]
...
tests/cli/test_update.py .                                          [ 98%]
tests/cli/test_version.py .                                         [100%]

============================== 51 passed in 0.32s ==============================
_______________________________ summary ________________________________
  py310: commands succeeded
  congratulations :)
```

最后，tox 给你一个很好的总结，说明所有测试环境（目前只有 py310）及其结果：

```
summary
py310: commands succeeded
congratulations :)
```

这难道不给你一种温暖、愉快的感觉吗？我们得到了一个“祝贺”*和*一个笑脸。

## 测试多个 Python 版本

让我们扩展 `tox.ini` 中的 `envlist` 以添加更多 Python 版本：

```
ch11/cards_proj/tox_multiple_pythons.ini
[tox]
envlist = py37, py38, py39, py310
isolated_build = True
skip_missing_interpreters = True
```

现在我们将测试从 3.7 到 3.10 的 Python 版本。

我们还添加了设置 `skip_missing_interpreters = True`。如果 `skip_missing_interpreters` 设置为 `False`（默认值），如果系统缺少列出的任何 Python 版本，tox 将会失败。将其设置为 `True` 时，tox 将在任何可用的 Python 版本上运行测试，但会跳过找不到的版本而不会失败。

输出类似。这是简化的输出：

```
$ tox -c tox_multiple_pythons.ini
...
py37 run-test: commands[0] | pytest
...
py38 run-test: commands[0] | pytest
...
py39 run-test: commands[0] | pytest
...
py310 run-test: commands[0] | pytest
...
summary
py37: commands succeeded
py38: commands succeeded
py39: commands succeeded
py310: commands succeeded
congratulations :)
```

注意，使用不同于 `tox.ini` 的配置文件并不常见。我们只是使用 `tox -c tox_multiple_pythons.ini`，以便在同一个项目中查看不同的 `tox.ini` 设置。

## 并行运行 tox 环境

在前面的示例中，不同的环境是串行运行的。也可以使用 `-p` 标志并行运行它们：

```
$ tox -c tox_multiple_pythons.ini -p
✓ 0K py310 in 3.921 seconds
✓ 0K py37 in 4.02 seconds
✓ 0K py39 in 4.145 seconds
✓ 0K py38 in 4.218 seconds
________________________ summary _________________________
  py37: commands succeeded
  py38: commands succeeded
  py39: commands succeeded
  py310: commands succeeded
  congratulations :)
```

注意输出没有被简化。如果一切通过，这实际上就是你看到的所有输出。

## 在 tox 中添加覆盖率报告

通过对 tox.ini 文件进行一些更改，tox 可以在其测试运行中添加覆盖率报告。为此，我们需要在 `deps` 设置中添加 pytest-cov，以便 pytest-cov 插件将被安装在 tox 测试环境中。引入 pytest-cov 也会包含其所有依赖项，如 coverage。然后我们将 pytest 的命令调用扩展为 `pytest --cov=cards`：

```
ch11/cards_proj/tox_coverage.ini
[testenv]
deps =
    pytest
    faker
    pytest-cov
commands = pytest --cov=cards
```

在 tox 中使用 coverage 时，最好设置一个 .coveragerc 文件，让 coverage 知道哪些源路径应被视为相同：

```
ch11/cards_proj/.coveragerc
[paths]
source =
    src
    .tox/*/site-packages
```

这起初看起来有点晦涩。tox 在 .tox 目录中创建虚拟环境（例如，在 .tox/py310 中）。在运行之前，Cards 源代码在 src/cards 目录中。但当 tox 将我们的包安装到环境中时，它将位于 .tox 中某个位置的 site-packages/cards 目录中。例如，对于 Python 3.10，它出现在 .tox/py310/lib/python3.10/site-packages/cards。

coverage source 设置为包含 src 和 .tox/*/site-packages 的列表，是使前面的代码能够工作的简写，以便可以产生以下输出：

```
$ tox -c tox_coverage.ini -e py310
...
py310 run-test: commands[0] | pytest --cov=cards
...
---------- coverage: platform darwin, python 3.x.y ----------
Name                        Stmts   Miss  Cover
-------------------------------------------------
src/cards/__init__.py           3      0   100%
src/cards/api.py               72      0   100%
src/cards/cli.py               86      0   100%
src/cards/db.py                23      0   100%
-------------------------------------------------
TOTAL                         184      0   100%
============================== 51 passed in 0.44s ===============================
______________________________ summary _______________________________
py310: commands succeeded
congratulations :)
```

在这个例子中，注意我们还使用了 `-e py310` 标志来选择特定的环境。

## 指定最低覆盖率级别

从 tox 运行 coverage 时，最好设置一个基线覆盖率百分比，以标记任何覆盖率的下降。这是通过 `--cov-fail-under` 标志完成的：

```
ch11/cards_proj/tox_coverage_min.ini
[testenv]
deps =
    pytest
    faker
    pytest-cov
commands = pytest --cov=cards --cov=tests --cov-fail-under=100
```

这将在输出中添加一行：

```
$ tox -c tox_coverage_min.ini -e py310
...
Name                        Stmts   Miss  Cover
-------------------------------------------------
src/cards/__init__.py           3      0   100%
src/cards/api.py               72      0   100%
```

## 通过 tox 传递 pytest 参数

在上一节中，我们看到了使用 `-e py310` 如何让我们聚焦于一个特定环境来运行。如果我们再做一点修改，允许参数传递给 pytest，我们也可以聚焦于单个测试。

修改很简单，只需在 pytest 命令中添加 `{posargs}`：

```
ch11/cards_proj/tox_posargs.ini
[testenv]
deps =
    pytest
    faker
    pytest-cov
commands =
    pytest --cov=cards --cov=tests --cov-fail-under=100 {posargs}
```

然后，要将参数传递给 pytest，需要在 tox 参数和 pytest 参数之间添加一个 `--`。在这个例子中，我们将使用关键字标志 `-k` 来选择 `test_version` 测试。我们还将使用 `--no-cov` 来关闭覆盖率测量（当我们只运行少数几个测试时，测量覆盖率没有意义）：

```
$ tox -c tox_posargs.ini -e py310 -- -k test_version --no-cov
...
py310 run-test: commands[0] | pytest --cov=cards --cov=tests --cov-fail-under=100 -k test_version --no-cov
========================= test session starts ==========================
collected 51 items / 49 deselected / 2 selected

tests/api/test_version.py . [ 50%]
tests/cli/test_version.py . [100%]
========================= 2 passed, 49 deselected in 0.10s ==========================
```

```
summary
py310: commands succeeded
congratulations :)
```

tox 能够完成许多其他很酷的事情。对于此处未涵盖的特定需求，请查阅 tox 文档²。

tox 不仅在本地自动化测试流程方面非常出色，它还有助于基于云的 CI。让我们继续了解如何使用 GitHub Actions 运行 pytest 和 tox。

## 使用 GitHub Actions 运行 tox

即使你很小心，在提交或合并代码之前总是运行 tox，但设置一个 CI 系统来*始终*在所有更改上运行 tox 也是非常好的。尽管 GitHub Actions 自 2019 年才推出，但它在 Python 项目中已经非常流行。

GitHub Actions³ 是由 GitHub 提供的基于云的 CI 系统。如果你使用 GitHub 来存储你的项目，Actions 是一个自然的 CI 选择。

> **CI 替代方案**
> GitHub Actions 只是持续集成工具的一个例子。还有许多其他优秀的工具可用，例如 GitLab CI、Bitbucket Pipelines、CircleCI 和 Jenkins。

要将 Actions 添加到一个仓库，你只需在项目顶层的 `.github/workflows/` 目录中添加一个工作流 `.yml` 文件。

让我们看看 Cards 项目的 `main.yml`：

```
ch11/cards_proj/.github/workflows/main.yml
name: CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python: ["3.7", "3.8", "3.9", "3.10"]
    steps:
      - uses: actions/checkout@v2
      - name: Setup Python
        uses: actions/setup-python@v2
        with:
          python-version: ${{ matrix.python }}
      - name: Install Tox and any other packages
        run: pip install tox
      - name: Run Tox
        run: tox -e py
```

现在让我们逐步解析这个文件指定的内容：

- `name` 可以是任何名称。它会显示在我们稍后将看到的 GitHub Actions 用户界面中。
- `on: [push, pull_request]` 告诉 Actions 在我们每次向仓库推送代码或创建拉取请求时运行我们的测试。如果我们推送代码更改，我们的测试将会运行。如果有人创建了拉取请求，测试也会运行。在拉取请求上，测试运行的结果可以在拉取请求界面中看到。所有操作运行结果都可以在 GitHub 界面的 Actions 选项卡中看到。我们稍后会看到。
- `runs-on: ubuntu-latest` 指定在哪个操作系统上运行测试。这里我们只在 Linux 上运行，但也可以选择其他操作系统。
- `matrix: python: ["3.7", "3.8", "3.9", "3.10"]` 指定要运行的 Python 版本。
- `steps` 是一个步骤列表。每个步骤的名称可以是任何内容，并且是可选的。
- `uses: actions/checkout@v2` 是一个 GitHub Actions 工具，用于检出我们的仓库，以便工作流的其余部分可以访问它。
- `uses: actions/setup-python@v2` 是一个 GitHub Actions 工具，用于在构建环境中配置和安装 Python。
- `with: python-version: ${{ matrix.python }}` 表示为 `matrix: python` 中列出的每个 Python 版本创建一个环境。
- `run: pip install tox` 安装 tox。
- `run: tox -e py` 运行 tox。`-e py` 有点令人惊讶，因为我们没有指定 `py` 环境。然而，这可以用来选择我们在 `tox.ini` 中指定的正确 Python 版本。

Actions 语法起初可能看起来很神秘。幸运的是，它有很好的文档。GitHub Actions 文档中的一个很好的起点是构建和测试 Python⁴ 页面。文档还向你展示了如何直接运行 pytest 而不使用 tox，以及如何将矩阵扩展到多个操作系统。

一旦你设置了工作流 `.yml` 文件并将其推送到你的 GitHub 仓库，它将自动运行。

选择 Actions 选项卡以查看之前的运行，如下图所示：

![](img/8ce8a0431205b984d8bf8f61752c8633_175_0.png)

不同的 Python 环境列在左侧。选择一个环境会显示该环境的结果，如以下截图所示：

![](img/8ce8a0431205b984d8bf8f61752c8633_175_1.png)

注意我们的顶层 `name` 设置 "Python package" 如何显示在顶部，以及每个步骤的名称也显示出来。

> **从 tox 和 CI 运行其他工具**
> 我们使用了 tox 和 GitHub Actions 来运行 pytest。然而，这些工具可以做更多的事情。许多项目使用这些工具来运行其他工具，进行静态分析、类型检查、代码格式检查等。请访问 tox 和 GitHub Actions 的文档以了解更多信息。

## 复习

在本章中，我们设置了 tox 和 GitHub Actions 来在多个 Python 版本上运行 pytest。你还看到了如何

- 并行运行 tox 环境，
- 使用覆盖率进行测试，
- 设置最低覆盖率百分比，
- 运行特定环境，
- 从 tox 命令行向 pytest 传递参数，以及
- 在 GitHub Actions 上运行 tox。

## 练习

使用 tox 比阅读关于它的内容更有趣。完成这些练习将帮助你认识到使用 tox 是多么简单。一个包含初始 `tox.ini`（设置为使用 Python 3.10 运行测试）的小型入门项目位于 `/path/to/code/exercises/ch11` 文件夹中。使用该项目完成以下练习。

1.  转到 `/path/to/code/exercises/ch11`。安装 tox。
2.  使用当前设置运行 tox。
3.  更改 `envlist` 以同时运行 Python 3.9。
4.  更改 `commands` 以添加覆盖率报告，包括确保有 100% 的覆盖率。不要忘记将 `pytest-cov` 添加到 `deps` 中。
5.  在 pytest 命令末尾添加 `{posargs}`。运行 `tox -e py310 -- -v` 以查看测试名称。
6.  （加分项）设置 GitHub Actions 为该项目或其他 Python 项目仓库运行 tox。

## 下一步

在本书的大部分内容中，我们一直在测试 Cards 应用程序。Cards 是一个可通过 pip 安装的 Python 包。然而，许多 Python 项目不是通过 pip 安装的，例如简单的单文件脚本和以非 pip 方式部署的大型应用程序。

在测试非 pip 可安装的 Python 代码时，有一些需要注意的地方。例如，为了使测试文件能够导入另一个模块，该模块需要位于 Python 搜索路径中。而且，没有 `pip install`，我们需要一些其他方法将应用程序代码放入搜索路径。下一章将解决这些问题并介绍一些解决方案。

---
² https://tox.wiki/
³ https://github.com/features/actions
⁴ https://docs.github.com/en/actions/guides/building-and-testing-python

## 第12章

## 测试脚本与应用程序

示例Cards应用是一个可通过`pip install`安装的Python包。安装后，测试代码只需导入cards即可访问应用功能并进行测试。然而，并非所有Python代码都能通过pip安装，但仍需进行测试。

本章将探讨无法通过pip安装的脚本和应用程序的测试技术。为明确术语，本章采用以下定义：

- 脚本是包含Python代码的单个文件，旨在直接通过Python运行，例如`python my_script.py`。
- 可导入脚本是指导入时不执行任何代码的脚本。代码仅在直接运行时执行。
- 应用程序指在`requirements.txt`文件中定义了外部依赖的包或脚本。Cards项目也是一个应用程序，但它是通过pip安装的。Cards的外部依赖在其`pyproject.toml`文件中定义，并在`pip install`时引入。本章将特别关注那些无法或选择不使用pip的应用程序。

我们将从测试脚本开始。然后修改脚本以便导入测试。接着添加外部依赖并探讨应用程序测试。

测试脚本和应用程序时，常出现以下问题：

- 如何从测试中运行脚本？
- 如何捕获脚本输出？
- 我想将源模块或包导入测试。如果测试和代码在不同目录，如何实现？
- 如果没有包需要构建，如何使用tox？
- 如何让tox从`requirements.txt`文件引入外部依赖？

本章将解答这些问题。

> **别忘了使用虚拟环境**

本书前一部分使用的虚拟环境可用于本章讨论，也可创建新环境。以下是操作提醒：

```
$ cd /path/to/code/ch12
$ python3 -m venv venv
$ source venv/bin/activate
(venv) $ pip install -U pip
(venv) $ pip install pytest
(venv) $ pip install tox
```

## 测试简单Python脚本

让我们从经典编程示例*Hello World!*开始：

```
ch12/script/hello.py
print("Hello, World!")
```

运行输出应该不意外：

```
$ cd /path/to/code/ch12/script
$ python hello.py
Hello, World!
```

与其他软件一样，脚本通过运行并检查输出和/或副作用进行测试。

对于hello.py脚本，我们的挑战是（1）弄清楚如何从测试中运行它，以及（2）如何捕获输出。Python标准库¹中的subprocess模块有一个`run()`方法，可以很好地解决这两个问题：

```
ch12/script/test_hello.py
from subprocess import run

def test_hello():
    result = run(["python", "hello.py"], capture_output=True, text=True)
    output = result.stdout
    assert output == "Hello, World!\n"
```

1. https://docs.python.org/3/library/subprocess.html#subprocess.run

测试启动子进程，捕获输出，并与"Hello, World!\n"比较，包括print()自动添加的换行符。
让我们试试：

```
$ pytest -v test_hello.py
============================= test session starts =============================
collected 1 item
test_hello.py::test_hello PASSED                                      [100%]
============================== 1 passed in 0.03s ===============================
```

效果不错。让我们用tox试试。

如果我们设置一个常规的tox.ini文件，它可能无法正常工作。但还是试试：

```
ch12/script/tox_bad.ini
[tox]
envlist = py39, py310

[testenv]
deps = pytest
commands = pytest

[pytest]
```

运行此配置会说明问题：

```
$ tox -e py310 -c tox_bad.ini
ERROR: No pyproject.toml or setup.py file found. The expected locations are:
/path/to/code/ch12/script/pyproject.toml or /path/to/code/ch12/script/setup.py
You can
1. Create one:
   https://tox.readthedocs.io/en/latest/example/package.html
2. Configure tox to avoid running sdist:
   https://tox.readthedocs.io/en/latest/example/general.html
3. Configure tox to use an isolated_build
```

问题在于tox试图在其流程的第一部分构建某些内容。我们需要告诉tox不要尝试构建任何内容，可以通过`skipsdist = true`实现：

```
ch12/script/tox.ini
[tox]
envlist = py39, py310
skipsdist = true

[testenv]
deps = pytest
commands = pytest

[pytest]
```

现在应该可以正常运行了：

```
$ tox
...
py39 run-test: commands[0] | pytest
============================= test session starts =============================
collected 1 item

test_hello.py .                                                  [100%]

============================== 1 passed in 0.04s ===============================
...
py310 run-test: commands[0] | pytest
============================= test session starts =============================
collected 1 item

test_hello.py .                                                  [100%]

============================== 1 passed in 0.04s ===============================
_______________________________ summary ________________________________
  py39: commands succeeded
  py310: commands succeeded
  congratulations :)
$
```

太棒了。我们使用pytest和tox测试了脚本，并使用subprocess.run()启动脚本并捕获输出。

使用subprocess.run()测试小脚本效果尚可，但确实有缺点。我们可能想单独测试较大脚本的部分功能。除非将功能拆分为函数，否则无法实现。我们还可能想将测试代码和脚本放入不同目录。对于当前代码来说这也不简单，因为我们的subprocess.run()调用假设hello.py在同一目录。对代码稍作修改可以解决这些问题。

## 测试可导入的Python脚本

我们可以稍微修改脚本代码使其可导入，并允许测试和代码在不同目录。首先确保脚本中的所有逻辑都在函数内。让我们将hello.py的工作负载移入main()函数：

```
ch12/script_importable/hello.py
def main():
    print("Hello, World!")

if __name__ == "__main__":
    main()
```

我们在`if __name__ == '__main__'`块内调用main()。当我们用`python hello.py`运行脚本时，main()代码将被调用：

```
$ cd /path/to/code/ch12/script_importable
$ python hello.py
Hello, World!
```

仅导入时main()代码不会被调用。我们必须显式调用main()：

```
$ python
>>> import hello
>>> hello.main()
Hello, World!
```

现在我们可以像测试任何其他函数一样测试main()。在修改后的测试中，我们使用了capsys（在第51页"使用capsys"中介绍过）：

```
ch12/script_importable/test_hello.py
import hello

def test_main(capsys):
    hello.main()
    output = capsys.readouterr().out
    assert output == "Hello, World!\n"
```

我们不仅可以测试main()，而且随着脚本增长，我们可能将代码拆分为单独的函数。现在我们可以单独测试这些函数。拆分Hello, World!有点傻，但为了好玩，我们还是这样做：

```
ch12/script_funcs/hello.py
def full_output():
    return "Hello, World!"

def main():
    print(full_output())

if __name__ == "__main__":
    main()
```

这里我们将输出内容放入full_output()，实际打印放入main()。现在我们可以分别测试它们：

```
ch12/script_funcs/test_hello.py
import hello

def test_full_output():
    assert hello.full_output() == "Hello, World!"

def test_main(capsys):
    hello.main()
    output = capsys.readouterr().out
    assert output == "Hello, World!\n"
```

太好了。即使是相当大的脚本也可以用这种方式合理测试。现在让我们探讨将测试和脚本移入不同目录。

## 将代码分离到src和tests目录

假设我们有一堆脚本和这些脚本的测试，目录变得有点杂乱。因此我们决定将脚本移入src目录，测试移入tests目录，如下所示：

```
script_src
├── src
│   └── hello.py
├── tests
│   └── test_hello.py
└── pytest.ini
```

不做其他更改，pytest会出错：

```
$ cd /path/to/code/ch12/script_src
$ pytest --tb=short -c pytest_bad.ini
============================= test session starts =============================
collected 0 items / 1 error

=============================== ERRORS ================================
_______________________ ERROR collecting tests/test_hello.py _______________________
ImportError while importing test module
    '/path/to/code/ch12/script_src/tests/test_hello.py'.
...
tests/test_hello.py:1: in <module>
    import hello
E   ModuleNotFoundError: No module named 'hello'
========================= short test summary info ==========================
ERROR tests/test_hello.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!
=========================== 1 error in 0.08s ============================
```

我们的测试——以及pytest——不知道在src中查找hello。所有导入语句，无论在源代码还是测试代码中，都使用标准Python导入过程；因此，它们在Python模块搜索路径中找到的目录中查找。Python将此搜索路径列表保存在sys.path变量²中，然后pytest稍微修改此列表以添加它将运行的测试目录。

我们需要做的是将要导入的源代码目录添加到sys.path中。pytest有一个选项可以帮助我们，pythonpath。该选项在pytest 7中引入。如果需要使用pytest 6.2，可以使用pytest-srcpaths插件³将此选项添加到pytest 6.2.x。

2. https://docs.python.org/3/library/sys.html#sys.path
3. https://pypi.org/project/pytest-srcpaths

## 定义 Python 搜索路径

Python 搜索路径本质上是一个目录列表，Python 将其存储在 `sys.path` 变量中。在任何 `import` 语句执行期间，Python 会遍历此列表以查找与请求导入相匹配的模块或包。我们可以通过一个小测试来查看 `sys.path` 在测试运行时的样子：

```
ch12/script_src/tests/test_sys_path.py
import sys

def test_sys_path():
    print("sys.path: ")
    for p in sys.path:
        print(p)
```

运行它时，请注意搜索路径：

```
$ pytest -s tests/test_sys_path.py
============================= test session starts =============================
collected 1 item

tests/test_sys_path.py sys.path:
/path/to/code/ch12/script_src/tests
/path/to/code/ch12/script_src/src
...
/path/to/code/ch12/venv/lib/python3.10/site-packages
.

============================== 1 passed in 0.00s ===============================
```

最后一个路径 `site-packages` 是合理的。那是通过 pip 安装的包所在的位置。`script_src/tests` 路径是我们的测试所在的位置。`tests` 目录是由 pytest 添加的，以便 pytest 可以导入我们的测试模块。我们可以利用这一添加，将任何测试辅助模块放置在与使用它的测试相同的目录中。`script_src/src` 路径是由 `pythonpath=src` 设置添加的路径。该路径是相对于包含我们的 `pytest.ini` 文件的目录的。

## 测试基于 requirements.txt 的应用程序

脚本或应用程序可能有*依赖项*——在脚本或应用程序运行之前需要安装的其他项目。像 Cards 这样的打包项目会在 `pyproject.toml`、`setup.py` 或 `setup.cfg` 文件中定义依赖项列表。Cards 使用 `pyproject.toml`。然而，许多项目不使用打包，而是在 `requirements.txt` 文件中定义依赖项。

`requirements.txt` 文件中的依赖项列表可能只是一个松散的依赖项列表，例如：

```
ch12/sample_requirements.txt
typer
requests
```

然而，更常见的是应用程序通过定义已知可用的特定版本来“固定”依赖项：

```
ch12/sample_pinned_requirements.txt
typer==0.3.2
requests==2.26.0
```

`requirements.txt` 文件用于通过 `pip install -r` 重新创建运行环境。`-r` 告诉 pip 读取并安装 `requirements.txt` 文件中的所有内容。

一个合理的流程将是：

- 以某种方式获取代码。例如，`git clone <repository of project>`。
- 使用 `python3 -m venv venv` 创建一个虚拟环境。
- 激活虚拟环境。
- 使用 `pip install -r requirements.txt` 安装依赖项。
- 运行应用程序。

对于许多项目来说，打包更有意义。然而，这个过程对于像 Django⁴ 这样的 Web 框架和使用更高级打包（如 Docker⁵）的项目来说很常见。在这些情况下以及其他情况下，`requirements.txt` 文件很常见且运行良好。

4. https://www.djangoproject.com
5. https://www.docker.com

让我们向 `hello.py` 添加一个依赖项，以实际查看这种情况。我们将使用 Typer⁶ 来帮助我们添加一个命令行参数，以便向某个名称打招呼。首先，我们将 typer 添加到 `requirements.txt` 文件中：

```
ch12/app/requirements.txt
typer==0.3.2
```

注意，我还固定了 Typer 的版本为 0.3.2。现在我们可以使用以下任一方式安装我们的新依赖项：

```
$ pip install typer==0.3.2
```

或

```
$ pip install -r requirements.txt
```

代码也需要进行相应的更改：

```
ch12/app/src/hello.py
import typer
from typing import Optional

def full_output(name: str):
    return f"Hello, {name}!"

app = typer.Typer()

@app.command()
def main(name: Optional[str] = typer.Argument("World")):
    print(full_output(name))

if __name__ == "__main__":
    app()
```

Typer 使用类型提示⁷ 来指定传递给 CLI 应用程序的选项和参数的类型，包括可选参数。在前面的代码中，我们告诉 Python 和 Typer，我们的应用程序接受 `name` 作为参数，将其视为字符串，它是可选的，并且如果未传递名称，则使用 "World"。

只是为了确保一切正常，让我们试一试：

```
$ cd /path/to/code/ch12/app/src
$ python hello.py
Hello, World!
$ python hello.py Brian
Hello, Brian!
```

6. https://typer.tiangolo.com
7. https://docs.python.org/3/library/typing.html

很好。现在我们需要修改测试以确保 `hello.py` 在有名称和无名称的情况下都能工作：

```
ch12/app/tests/test_hello.py
import hello
from typer.testing import CliRunner

def test_full_output():
    assert hello.full_output("Foo") == "Hello, Foo!"

runner = CliRunner()

def test_hello_app_no_name():
    result = runner.invoke(hello.app)
    assert result.stdout == "Hello, World!\n"

def test_hello_app_with_name():
    result = runner.invoke(hello.app, ["Brian"])
    assert result.stdout == "Hello, Brian!\n"
```

我们没有直接调用 `main()`，而是使用 Typer 内置的 `CliRunner()` 来测试应用程序。

让我们先用 pytest 运行它，然后用 tox 运行：

```
$ cd /path/to/code/ch12/app
$ pytest -v
============================= test session starts =============================
collected 3 items

tests/test_hello.py::test_full_output PASSED                       [ 33%]
tests/test_hello.py::test_hello_app_no_name PASSED                 [ 66%]
tests/test_hello.py::test_hello_app_with_name PASSED               [100%]

============================== 3 passed in 0.02s ===============================
```

很好。pytest 运行正常。现在轮到 tox 了。因为我们有依赖项，我们需要确保它们安装在 tox 环境中。我们通过将 `-rrequirements.txt` 添加到 `deps` 设置中来实现这一点：

```
ch12/app/tox.ini
[tox]
envlist = py39, py310
skipsdist = true

[testenv]
deps = pytest
       pytest-srcpaths
       -rrequirements.txt
commands = pytest

[pytest]
addopts = -ra
testpaths = tests
pythonpath = src
```

这很简单。让我们试一试：

```
$ tox
py39 installed: ..., pytest==x.y,typer==x.y.z
...
============================= test session starts =============================
...
collected 3 items
tests/test_hello.py ...                                                [100%]
============================== 3 passed in 0.03s ===============================
py310 ..., pytest==x.y,typer==x.y.z
...
============================= test session starts =============================
...
collected 3 items
tests/test_hello.py ...                                                [100%]
============================== 3 passed in 0.02s ===============================
_______________________________ summary _______________________________
py39: commands succeeded
py310: commands succeeded
congratulations :)
```

太棒了！我们有一个在 `requirements.txt` 文件中列出了外部依赖项的应用程序。我们使用 `pythonpath` 来指定源代码位置。我们将 `-requirements.txt` 添加到 `tox.ini` 中，以便在 tox 环境中安装这些依赖项。我们的测试在 pytest 和 tox 中都能运行。呼呼！

## 回顾

在本章中，我们研究了如何使用 pytest 和 tox 来测试脚本和应用程序。在本章的上下文中，脚本指的是直接运行的 Python 文件，如 `python my_script.py`，应用程序指的是需要使用 `requirements.txt` 安装依赖项的 Python 脚本或更大的应用程序。

此外，您还学习了几种测试脚本和应用程序的技术：

- 使用 `subprocess.run()` 和管道来运行脚本并读取输出
- 将脚本代码重构为函数，包括 `main()`
- 从 `if __name__ == "__main__"` 块中调用 `main()`
- 使用 `capsys` 捕获输出
- 使用 `pythonpath` 将测试移动到 `tests`，将源代码移动到 `src`
- 在 `tox.ini` 中为具有依赖项的应用程序指定 `requirements.txt`

## 练习

测试脚本可以非常有趣。通过第二个脚本运行整个流程将帮助你记住本章中的技巧。

练习从一个示例脚本 `sums.py` 开始，该脚本将 `data.txt` 文件中的数字相加。

以下是 `sums.py`：

```python
# sums.py
# add the numbers in `data.txt`

sum = 0.0

with open("data.txt", "r") as file:
    for line in file:
        number = float(line)
        sum += number

print(f"{sum:.2f}")
```

这是一个示例数据文件：

```
123.45
76.55
```

如果我们运行它，应该得到 200.00：

```bash
$ cd /path/to/code/exercises/ch12
$ python sums.py data.txt
200.00
```

假设 `data.txt` 中包含有效的数字，我们需要测试这个脚本。

1.  使用 `subprocess.run()` 编写一个测试，用 `data.txt` 测试 `sums.py`。
2.  修改 `sums.py`，使其可以被测试模块导入。
3.  编写一个新的测试，导入 `sums` 并使用 `capsys` 进行测试。
4.  设置 tox，以便在至少一个 Python 版本上运行你的测试。
5.  （加分项）将测试和源代码分别移动到 `tests` 和 `src` 目录中。进行必要的更改以使测试通过。
6.  （加分项）修改脚本以传入文件名。
    -   运行代码时使用 `python sums.py data.txt`。
    -   你应该能够将其用于多个文件。
    -   你会添加哪些不同的测试用例？

## 下一步

编写和运行测试的一个重要部分，我们在本书中尚未深入讨论，那就是当测试失败时该怎么办。当一个或多个测试失败时，我们需要找出原因。这可能是测试本身的问题，也可能是我们正在测试的代码的问题。无论哪种情况，找出问题的过程都称为 *调试*。在下一章中，我们将探讨 pytest 提供的许多标志和功能，以帮助你进行调试。

# 第 13 章

## 调试测试失败

测试失败是会发生的。如果它们不发生，测试就没什么用了。重要的是当测试失败时我们做什么。当测试失败时，我们需要找出原因。可能是测试的问题，也可能是应用程序的问题。确定问题所在并采取相应措施的过程是相似的。

集成开发环境（IDE）和许多文本编辑器都内置了图形调试器。这些工具对于调试非常有帮助，允许我们添加断点、单步执行代码、查看变量值等等。然而，pytest 也提供了许多工具，可能帮助你更快地解决问题，而无需使用调试器。有时 IDE 可能难以使用，例如在远程系统上调试代码或调试一个 tox 环境时。Python 包含一个内置的源代码调试器 `pdb`，以及一些标志，使使用 `pdb` 调试变得快速而简单。

在本章中，我们将在 pytest 标志和 `pdb` 的帮助下调试一些失败的代码。你可能一眼就能发现错误。太棒了。我们只是以错误为借口来研究调试标志以及 pytest 与 `pdb` 的集成。

我们需要一个失败的测试来进行调试。为此，我们将回到 Cards 项目——这次是在开发者模式下——添加一个功能和一些测试。

### 向 Cards 项目添加新功能

假设我们已经使用 Cards 一段时间了，现在有一些已完成的任务：

```
$ cards list
ID    state    owner    summary
---------------------------------
1     done              some task
2     todo              another
3     done              a third
```

我们希望在周末列出所有已完成的任务。我们已经可以使用 `cards list` 来做到这一点，因为它有一些过滤功能：

```
$ cards list --help
Usage: cards list [OPTIONS]

  List cards in db.

Options:
  -o, --owner TEXT
  -s, --state TEXT
  --help              Show this message and exit.
```

```
$ cards list --state done
ID    state    owner    summary
---------------------------------
1     done              some task
3     done              a third
```

这很有效。但让我们添加一个 `cards done` 命令来为我们执行这个过滤。为此，我们需要一个 CLI 命令：

```python
# ch13/cards_proj/src/cards/cli.py
@app.command("done")
def list_done_cards():
    """
    List 'done' cards in db.
    """
    with cards_db() as db:
        the_cards = db.list_done_cards()
        print_cards_list(the_cards)
```

这个命令调用一个 API 方法 `list_done_cards()` 并打印结果。`list_done_cards()` API 方法实际上只需要调用 `list_cards()` 并预填充 `state="done"`：

```python
# ch13/cards_proj/src/cards/api.py
def list_done_cards(self):
    """Return the 'done' cards."""
    done_cards = self.list_cards(state="done")
```

现在让我们为 API 和 CLI 添加一些测试。

首先是 API 测试：

```python
# ch13/cards_proj/tests/api/test_list_done.py
import pytest

@pytest.mark.num_cards(10)
def test_list_done(cards_db):
    cards_db.finish(3)
    cards_db.finish(5)

    the_list = cards_db.list_done_cards()

    assert len(the_list) == 2
    for card in the_list:
        assert card.id in (3, 5)
        assert card.state == "done"
```

这里我们设置了一个包含 10 张卡片的列表，并将其中两张标记为已完成。`list_done_cards()` 的结果应该是一个包含两张卡片的列表，具有正确的索引，并且状态设置为 "done"。`@pytest.mark.num_cards(10)` 让 Faker 生成卡片的内容。

现在让我们添加 CLI 测试：

```python
# ch13/cards_proj/tests/cli/test_done.py
import cards

expected = """\n    ID    state    owner    summary
    ---------------------------------
    1     done              some task
    3     done              a third"""

def test_done(cards_db, cards_cli):
    cards_db.add_card(cards.Card("some task", state="done"))
    cards_db.add_card(cards.Card("another"))
    cards_db.add_card(cards.Card("a third", state="done"))
    output = cards_cli("done")
    assert output == expected
```

对于 CLI 测试，我们不能使用 Faker 数据，因为我们必须确切知道结果会是什么。相反，我们只需填写几张卡片，并将其中几张的状态设置为 "done"。

如果我们尝试在之前测试 Cards 的同一个虚拟环境中运行这些测试，它们将无法工作。我们需要安装新版本的 Cards。因为我们正在编辑 Cards 源代码，所以我们需要以可编辑模式安装它。我们将在一个新的虚拟环境中安装 `cards_proj`。

### 以可编辑模式安装 Cards

在开发源代码和测试代码时，能够修改源代码并立即运行测试，而无需重新构建包并在我们的虚拟环境中重新安装它，这非常方便。以可编辑模式安装源代码正是我们实现这一目标所需要的，并且它是 pip 和 Flit 内置的功能。

让我们启动一个新的虚拟环境：

```bash
$ cd /path/to/code/ch13
$ python3 -m venv venv
$ source venv/bin/activate
(venv) $ pip install -U pip
...
Successfully installed pip-21.3.x
```

现在在我们全新的虚拟环境中，我们需要将 `./cards_proj` 目录作为本地可编辑包安装。为此，我们需要 pip 版本 21.3.1 或更高版本，因此如果版本低于 21.3，请务必升级 pip。

安装可编辑包就像 `pip install -e ./package_dir_name` 一样简单。如果我们运行 `pip install -e ./cards_proj`，我们将以可编辑模式安装 cards。但是，我们还想安装所有必要的开发工具，如 pytest、tox 等。

我们可以使用可选依赖项一次性以可编辑模式安装 cards 并安装所有测试工具。

```bash
$ pip install -e "./cards_proj/[test]"
```

这之所以有效，是因为所有这些依赖项都已在 `pyproject.toml` 的 `optional-dependencies` 部分中定义：

```toml
# ch13/cards_proj/pyproject.toml
[project.optional-dependencies]
test = [
    "pytest",
    "faker",
    "tox",
    "coverage",
    "pytest-cov",
]
```

现在让我们运行测试。我们使用 `--tb=no` 来关闭回溯信息：

```bash
$ cd /path/to/code/ch13/cards_proj
$ pytest --tb=no
```

```
============================= test session starts ==============================
collected 55 items
tests/api/test_add.py .....                                               [  9%]
...
tests/api/test_list_done.py .F                                             [ 49%]
...
tests/cli/test_done.py .F                                                  [ 80%]
...
tests/cli/test_version.py .                                                [100%]
============================= short test summary info ==============================
FAILED tests/api/test_list_done.py::test_list_done - TypeError: objec...
FAILED tests/cli/test_done.py::test_done - AssertionError: assert '' ...
============================= 2 failed, 53 passed in 0.33s ==============================
```

太棒了。有几个失败，这正是我们想要的。现在我们可以研究调试了。

### 使用 pytest 标志进行调试

pytest 包含许多对调试有用的命令行标志。我们将使用其中一些来调试我们的测试失败。

用于选择运行哪些测试、以何种顺序运行以及何时停止的标志：

-   `-lf / --last-failed`：仅运行上次失败的测试
-   `-ff / --failed-first`：运行所有测试，从上次失败的开始
-   `-x / --exitfirst`：在第一次失败后停止测试会话
-   `--maxfail=num`：在 `num` 次失败后停止测试
-   `-nf / --new-first`：运行所有测试，按文件修改时间排序
-   `--sw / --stepwise`：在第一次失败时停止测试。下次从上次失败的地方开始测试
-   `--sw-skip / --stepwise-skip`：与 `--sw` 相同，但跳过第一次失败

控制 pytest 输出的标志：

-   `-v / --verbose`：显示所有测试名称，无论通过还是失败
-   `--tb=[auto/long/short/line/native/no]`：控制回溯样式
-   `-l / --showlocals`：在堆栈跟踪旁显示局部变量

启动命令行调试器的标志：

-   `--pdb`：在失败点启动交互式调试会话

## 重新运行失败的测试

让我们开始调试，首先确保测试在再次运行时仍然失败。我们将使用 `--lf` 仅重新运行失败的测试，并使用 `--tb=no` 隐藏回溯信息，因为我们还没准备好处理它：

```
$ pytest --lf --tb=no
============================= test session starts =============================
collected 27 items / 25 deselected / 2 selected
run-last-failure: re-run previous 2 failures (skipped 13 files)

tests/api/test_list_done.py F                                [ 50%]
tests/cli/test_done.py F                                     [100%]

============================== short test summary info ===============================
FAILED tests/api/test_list_done.py::test_list_done - TypeError: objec...
FAILED tests/cli/test_done.py::test_done - AssertionError: assert '' ...
============================= 2 failed, 25 deselected in 0.10s =============================
```

很好。我们知道可以重现这个失败。我们将从调试第一个失败开始。

让我们只运行第一个失败的测试，在失败后停止，并查看回溯信息：

```
$ pytest --lf -x
============================= test session starts =============================
collected 27 items / 25 deselected / 2 selected
run-last-failure: re-run previous 2 failures (skipped 13 files)

tests/api/test_list_done.py F

=================================== FAILURES ====================================
______________________________ test_list_done _________________________________

cards_db = <cards.api.CardsDB object at 0x7fabab5288b0>

    @pytest.mark.num_cards(10)
    def test_list_done(cards_db):
        cards_db.finish(3)
        cards_db.finish(5)

        the_list = cards_db.list_done_cards()

> assert len(the_list) == 2
E TypeError: object of type 'NoneType' has no len()
tests/api/test_list_done.py:10: TypeError
========================= short test summary info ==========================
FAILED tests/api/test_list_done.py::test_list_done - TypeError: objec...
!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!
========================= 1 failed, 25 deselected in 0.18s ==========================
```

错误信息 `TypeError: object of type 'NoneType' has no len()` 告诉我们 `the_list` 是 `None`。这可不好。我们期望它是一个 `Card` 对象的列表。即使没有“已完成”的卡片，它也应该是一个空列表，而不是 `None`。实际上，这可能是一个很好的测试用例，用来检查在没有“已完成”卡片时一切是否正常工作。不过，让我们先专注于手头的问题，继续调试。

为了确保我们理解问题，我们可以使用 `-l/--showlocals` 再次运行相同的测试。我们不需要完整的回溯信息，所以可以用 `--tb=short` 来缩短它：

```
$ pytest --lf -x -l --tb=short
========================= test session starts ==========================
collected 27 items / 25 deselected / 2 selected
run-last-failure: re-run previous 2 failures (skipped 13 files)
tests/api/test_list_done.py F
============================= FAILURES ===============================
_________________________ test_list_done __________________________
tests/api/test_list_done.py:10: in test_list_done
    assert len(the_list) == 2
E   TypeError: object of type 'NoneType' has no len()
        cards_db   = <cards.api.CardsDB object at 0x7f884a4e8850>
        the_list   = None
========================= short test summary info ==========================
FAILED tests/api/test_list_done.py::test_list_done - TypeError: objec...
!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!
========================= 1 failed, 25 deselected in 0.18s ==========================
```

是的。`the_list = None`。`-l/--showlocals` 通常非常有用，有时甚至足以完全调试一个测试失败。更重要的是，`-l/--showlocals` 的存在训练我在测试中使用大量中间变量。当测试失败时，它们会派上用场。

现在我们知道，在这种情况下，`list_done_cards()` 返回了 `None`。但我们不知道为什么。我们将在测试期间使用 `pdb` 在 `list_done_cards()` 内部进行调试。

## 使用 pdb 调试

pdb，¹ 代表“Python 调试器”，是 Python 标准库的一部分，所以我们不需要安装任何东西就可以使用它。我们将启动并运行 pdb，然后看看 pdb 中一些最有用的命令。

你可以通过几种不同的方式从 pytest 启动 pdb：

- 在测试代码或应用程序代码中添加 `breakpoint()` 调用。当 pytest 运行遇到 `breakpoint()` 函数调用时，它会停止在那里并启动 pdb。
- 使用 `--pdb` 标志。使用 `--pdb`，pytest 将在失败点停止。在我们的例子中，那将是在 `assert len(the_list) == 2` 这一行。
- 使用 `--trace` 标志。使用 `--trace`，pytest 将在每个测试的开始处停止。

为了我们的目的，结合使用 `-lf` 和 `--trace` 将完美工作。这个组合将告诉 pytest 重新运行失败的测试，并在 `test_list_done()` 的开始处停止，在调用 `list_done_cards()` 之前：

```
$ pytest --lf --trace
============================= test session starts =============================
collected 27 items / 25 deselected / 2 selected
run-last-failure: re-run previous 2 failures (skipped 13 files)

tests/api/test_list_done.py
>>>>>>>>>>>>>>>>>>>>>>>>>>>> PDB runcall (IO-capturing turned off) >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
> /path/to/code/ch13/cards_proj/tests/api/test_list_done.py(5)test_list_done()
-> cards_db.finish(3)
(Pdb)
```

以下是 pdb 识别的常用命令。完整列表在 pdb 文档中。²

元命令：

- h(elp)：打印命令列表
- h(elp) command：打印关于某个命令的帮助
- q(uit)：退出 pdb

查看当前位置：

- l(ist)：列出当前行周围的 11 行。再次使用它会列出接下来的 11 行，依此类推。
- l(ist) .：与上面相同，但带有一个点。列出当前行周围的 11 行。如果你已经使用了几次 `l(list)` 并且丢失了当前位置，这会很方便。
- l(ist) first, last：列出特定的一组行。
- ll：列出当前函数的所有源代码。
- w(here)：打印堆栈跟踪。

查看值：

- p(rint) expr：计算 `expr` 并打印其值。
- pp expr：与 `p(rint) expr` 相同，但使用 `pprint` 模块的漂亮打印。非常适合结构。
- a(rgs)：打印当前函数的参数列表。

执行命令：

- s(tep)：执行当前行并进入源代码的下一行，即使它在函数内部。
- n(ext)：执行当前行并进入当前函数的下一行。
- r(eturn)：继续执行直到当前函数返回。
- c(ontinue)：继续执行直到下一个断点。与 `--trace` 一起使用时，继续执行直到下一个测试的开始。
- unt(il) lineno：继续执行直到给定的行号。

继续调试我们的测试，我们将使用 `ll` 列出当前函数：

```
(Pdb) ll
  3         @pytest.mark.num_cards(10)
  4         def test_list_done(cards_db):
  5    ->     cards_db.finish(3)
  6             cards_db.finish(5)
  7 
  8             the_list = cards_db.list_done_cards()
  9 
 10             assert len(the_list) == 2
 11             for card in the_list:
 12                 assert card.id in (3, 5)
 13                 assert card.state == "done"
```

`->` 向我们显示了当前行，在它运行之前。

我们可以使用 `until 8` 在调用 `list_done_cards()` 之前中断，像这样：

```
(Pdb) until 8
> /path/to/code/ch13/cards_proj/tests/api/test_list_done.py(8)test_list_done()
-> the_list = cards_db.list_done_cards()
```

然后使用 `step` 进入函数：

```
(Pdb) step
--Call--
> /path/to/code/ch13/cards_proj/src/cards/api.py(82)list_done_cards()
-> def list_done_cards(self):
```

让我们再次使用 `ll` 来查看整个函数：

```
(Pdb) ll
82  ->    def list_done_cards(self):
83            """Return the 'done' cards."""
84            done_cards = self.list_cards(state='done')
```

现在让我们继续执行，直到这个函数返回之前：

```
(Pdb) return
--Return--
> /path/to/code/ch13/cards_proj/src/cards/api.py(84)list_done_cards()->None
-> done_cards = self.list_cards(state='done')
(Pdb) ll
82      def list_done_cards(self):
83          """Return the 'done' cards."""
84  ->        done_cards = self.list_cards(state='done')
```

我们可以使用 `p` 或 `pp` 查看 `done_cards` 的值：

```
(Pdb) pp done_cards
[Card(summary='Line for PM identify decade.',
      owner='Russell', state='done', id=3),
 Card(summary='Director season industry the describe.',
      owner='Cody', state='done', id=5)]
```

这看起来没问题，但我想我看到问题了。如果我们继续执行到调用测试并检查返回值，我们可以双重确认：

```
(Pdb) step
> /path/to/code/ch13/cards_proj/tests/api/test_list_done.py(10)test_list_done()
-> assert len(the_list) == 2
(Pdb) ll
3     @pytest.mark.num_cards(10)
4     def test_list_done(cards_db):
5         cards_db.finish(3)
6         cards_db.finish(5)
7
8         the_list = cards_db.list_done_cards()
```

¹ https://docs.python.org/3/library/pdb.html
² https://docs.python.org/3/library/pdb.html#debugger-commands

## 结合 pdb 与 tox

要调试下一个测试失败，我们将结合使用 tox 和 pdb。为此，我们必须确保能将参数通过 tox 传递给 pytest。这可以通过 tox 的 `{posargs}` 功能实现，该功能在[通过 tox 传递 pytest 参数，第 158 页](https://example.com)中已讨论。

我们已经在 Cards 项目的 `tox.ini` 中进行了设置：

```
ch13/cards_proj/tox.ini
[tox]
envlist = py39, py310
isolated_build = True
skip_missing_interpreters = True

[testenv]
deps =
    pytest
    faker
    pytest-cov
commands = pytest --cov=cards --cov=tests --cov-fail-under=100 {posargs}
```

我们希望运行 Python 3.10 环境，并在测试失败时启动调试器。我们可以先用 `-e py310` 运行一次，然后使用 `-e py310 -- --lf --trace` 在第一个失败测试的入口点停止。

不过，我们也可以直接运行一次，并在失败点停止，使用 `-e py310 -- --pdb --no-cov`。（`--no-cov` 用于关闭覆盖率报告。）

```
$ tox -e py310 -- --pdb --no-cov
...
py310 run-test: commands[0] | pytest --cov=cards --cov=tests --cov-fail-under=100 --pdb --no-cov
============================= test session starts =============================
...
collected 53 items
tests/api/test_add.py ..... [ 9%]
tests/api/test_config.py . [ 11%]
...
tests/cli/test_delete.py . [ 77%]
tests/cli/test_done.py F
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>> traceback >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
...
> assert output == expected
...
tests/cli/test_done.py:15: AssertionError
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>> entering PDB >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
>>>>>>>>>>>>>>>>>>>> PDB post_mortem (IO-capturing turned off) >>>>>>>>>>>>>>>>>>
> /path/to/code/ch13/cards_proj/tests/cli/test_done.py(15)test_done()
-> assert output == expected
(Pdb) ll
10 def test_done(cards_db, cards_cli):
11     cards_db.add_card(cards.Card("some task", state="done"))
12     cards_db.add_card(cards.Card("another"))
13     cards_db.add_card(cards.Card("a third", state="done"))
14     output = cards_cli("done")
15 -> assert output == expected
```

这会让我们直接进入 pdb，停在失败的断言处。

我们可以使用 `pp` 命令查看 `output` 和 `expected` 变量：

```
(Pdb) pp output
(
' ID state owner summary \n'
' ________________________________________________________________ \n'
' 1 done some task \n'
' 3 done a third')
(Pdb) pp expected
('\n'
 ' ID state owner summary \n'
 '______________________________________________________________\n'
 ' 1 done some task \n'
 ' 3 done a third')
```

现在我们看到了问题。预期输出以一个包含单个换行符 `\n` 的行开头。实际输出在换行符前包含了一堆空格。仅通过回溯信息，甚至在 IDE 中，这个问题都很难发现。但使用 pdb，就相对容易发现了。

我们可以将这些空格添加到测试中，然后重新运行 tox 环境，仅运行这一个失败的测试：

```
$ tox -e py310 -- --lf --tb=no --no-cov -v
...
py310 run-test: commands[0] | pytest --cov=cards --cov=tests --cov-fail-under=100 --lf --tb=no --no-cov -v
============================= test session starts =============================
...
tests/cli/test_done.py::test_done PASSED [100%]
============================== 1 passed, 41 deselected in 0.11s ==============================
_______________________________ summary _______________________________
py310: commands succeeded
congratulations :)
```

为了确保万无一失，我们重新运行整个测试套件：

```
$ tox
...
Required test coverage of 100% reached. Total coverage: 100.00%
============================== 53 passed in 0.53s ==============================
_______________________________ summary _______________________________
py310: commands succeeded
py310: commands succeeded
congratulations :)
```

太棒了！缺陷已修复。

## 复习

我们涵盖了使用命令行标志、pdb 和 tox 调试 Python 包的多种技巧：

- 我们使用 `pip install -e ./cards_proj` 安装了 Cards 的可编辑版本。
- 我们使用了许多 pytest 标志进行调试。有用的标志列表见[使用 pytest 标志调试，第 183 页](#)。
- 我们使用 pdb 调试测试。pdb 命令的子集见[使用 pdb 调试，第 186 页](#)。
- 我们结合 tox、pytest 和 pdb 在 tox 环境中调试失败的测试。

## 练习

本章代码下载中包含的代码文件没有修复。它们只包含损坏的代码。即使你计划主要使用 IDE 进行调试，我也鼓励你尝试本章中的调试技巧，以帮助你理解如何使用这些标志和 pdb 命令。

1.  创建一个新的虚拟环境，并以可编辑模式安装 Cards。
2.  运行 pytest，确保你看到与本章中列出的相同失败。
3.  使用 `--lf` 和 `--lf -x` 查看它们如何工作。
4.  尝试 `--stepwise` 和 `--stepwise-skip`。多次运行它们。它们与 `--lf` 和 `--lf -x` 有何不同？
5.  使用 `--pdb` 在测试失败时打开 pdb。
6.  使用 `--lf --trace` 在第一个失败测试的开始处打开 pdb。
7.  修复两个错误，并通过干净的测试运行进行验证。
8.  在源代码或测试代码中的某处添加 `breakpoint()`，然后运行 pytest，不使用 `--pdb` 或 `--trace`。
9.  *（附加题）* 再次破坏某些东西，并尝试使用 IPython 进行调试。（IPython³ 是 Jupyter⁴ 项目的一部分。更多信息请参阅各自的文档。）

    - 使用 `pip install ipython` 安装 IPython。
    - 你可以通过以下方式运行它：
        - `pytest --lf --trace --pdbcls=IPython.terminal.debugger:TerminalPdb`
        - `pytest --pdb --pdbcls=IPython.terminal.debugger:TerminalPdb`
        - 在代码中的某处放置 `breakpoint()`，然后运行 `pytest --pdbcls=IPython.terminal.debugger:TerminalPdb`

3.  [https://ipython.readthedocs.io/en/stable/index.html](https://ipython.readthedocs.io/en/stable/index.html)
4.  [https://jupyter.org](https://jupyter.org)

## 下一步

本书的下一部分旨在帮助你更高效地编写和运行测试。许多常见的测试问题已被他人解决，并打包为 pytest 插件。我们将在下一章中介绍相当多的第三方插件。在介绍第三方插件之后，我们将在[第 15 章，构建插件，第 205 页](#)中构建自己的插件。然后，为了结束本书，我们将在[第 16 章，高级参数化，第 221 页](#)中重新审视参数化并探讨一些高级技巧。

# 第三部分

## 助推火箭

## 第14章

## 第三方插件

尽管pytest开箱即用的功能已经非常强大，但当我们加入插件时，它会变得更加强大。pytest的代码库设计允许自定义和扩展，并且提供了钩子（hooks），允许通过插件进行修改和改进。

你可能会惊讶地发现，如果你已经阅读了本书前面的章节，那么你其实已经编写过一些插件了。任何时候你将夹具（fixtures）和/或钩子函数放入项目的`conftest.py`文件中，你就创建了一个本地插件。将这些`conftest.py`文件转换为可安装的插件，以便在项目之间、与他人或与全世界共享，只需要额外做一点点工作。

本章我们将从寻找第三方插件的地方开始。目前有相当多的插件可用，因此很有可能有人已经编写了你想要对pytest进行的更改。我们将看看一些对许多软件项目都有广泛用处的插件。最后，我们将通过快速浏览多种类型的插件来探索其多样性。

## 寻找插件

你可以在几个地方找到第三方pytest插件。

https://docs.pytest.org/en/latest/reference/plugin_list.html
主要的pytest文档网站包含一个从pypi.org拉取的按字母顺序排列的插件列表。这是一个很长的列表。

https://pypi.org
Python包索引（PyPI）是获取大量Python包的好地方，但也是寻找pytest插件的好地方。在寻找pytest插件时，搜索`pytest`、`pytest-`或`-pytest`应该效果很好，因为大多数pytest插件要么以`pytest-`开头，要么以`-pytest`结尾。你也可以通过分类器"Framework::Pytest"进行筛选，这将包括包含pytest插件但不以`pytest-`或`-pytest`命名的包，例如Hypothesis和Faker。

https://github.com/pytest-dev
GitHub上的pytest-dev组是pytest源代码的存放地。你也可以在这里找到许多流行的pytest插件。对于插件，pytest-dev组旨在作为流行pytest插件的中心位置，并分担一些维护责任。更多信息请参阅docs.pytest.org网站上的"向pytest-dev提交插件"¹。

https://docs.pytest.org/en/latest/how-to/plugins.html
主要的pytest文档网站有一个页面讨论如何安装和使用pytest插件，并列出了一些常见的插件。

让我们看看使用`pip install`安装插件的各种方式。

## 安装插件

pytest插件使用pip安装，就像你在本书前面章节中已经安装的其他Python包一样。

例如：

```
$ pip install pytest-cov
```

这将从PyPI安装最新的稳定版本。然而，pip功能非常强大，可以从其他地方安装包，如本地目录和Git仓库。更多信息请参见附录2，pip，第237页。

## 探索pytest插件的多样性

主要的pytest文档网站²上的插件列表在我上次查看时列出了近1000个插件。这是一个庞大的数量。让我们看看一小部分既对许多人有用，又能展示我们使用插件可以做什么多样性的插件。

以下所有插件均可通过PyPI获取。

1. https://docs.pytest.org/en/latest/contributing.html#submitting-plugins-to-pytest-dev
2. https://docs.pytest.org/en/latest/reference/plugin_list.html

## 改变正常测试运行流程的插件

pytest默认以可预测的流程运行我们的测试。给定一个包含测试文件的目录，pytest将按字母顺序运行每个文件。在每个文件中，每个测试按其在文件中出现的顺序运行。

有时改变这个顺序是件好事。以下插件以某种方式改变了正常的测试运行流程：

- pytest-order—允许我们使用标记（marker）指定顺序
- pytest-randomly—随机化顺序，首先按文件，然后按类，最后按测试
- pytest-repeat—使重复单个测试或多个测试特定次数变得容易
- pytest-rerunfailures—重新运行失败的测试。对不稳定的测试很有帮助
- pytest-xdist—并行运行测试，可以使用一台机器上的多个CPU，或多台远程机器

## 改变或增强输出的插件

正常的pytest输出主要显示通过测试的点号和其他输出的字符。如果你传入`-v`，你会看到测试名称列表及其结果。然而，有些插件会改变输出。

- pytest-instafail—添加一个`--instafail`标志，在失败后立即报告失败测试的回溯信息和输出。通常，pytest在所有测试完成后才报告失败测试的回溯信息和输出。
- pytest-sugar—用绿色对勾代替点号表示通过的测试，并有一个漂亮的进度条。它也会像pytest-instafail一样立即显示失败。
- pytest-html—允许生成HTML报告。报告可以用额外的数据和图像进行扩展，例如失败用例的截图。

## 用于Web开发的插件

pytest被广泛用于测试Web项目，因此有一长串插件来帮助进行Web测试也就不足为奇了。

- pytest-selenium—提供夹具，便于配置基于浏览器的测试。Selenium是一个流行的浏览器测试工具。
- pytest-splinter—构建在Selenium之上，提供更高级别的接口，使得在pytest中更容易使用Splinter。
- pytest-django和pytest-flask—帮助使用pytest测试Django和Flask应用程序。Django和Flask是Python中最流行的两个Web框架。

## 用于生成假数据的插件

我们在[第88页的"将标记与夹具结合使用"](#)中使用了Faker来生成卡摘要和持卡人数据。在不同领域中，有许多情况需要生成假数据。毫不奇怪，有几个插件可以满足这一需求。

- Faker—为你生成假数据。提供`faker`夹具供pytest使用
- model-bakery—使用假数据生成Django模型对象。
- pytest-factoryboy—包含Factory Boy的夹具，Factory Boy是一个数据库模型数据生成器
- pytest-mimesis—生成类似于Faker的假数据，但Mimesis速度要快得多

## 扩展pytest功能的插件

所有插件都扩展了pytest的功能，但我实在想不出更好的类别名称了。这是一个各种酷炫插件的集合。

- pytest-cov—在测试时运行覆盖率检测
- pytest-benchmark—对测试中的代码运行基准计时
- pytest-timeout—防止测试运行时间过长
- pytest-asyncio—测试异步函数
- pytest-bdd—使用pytest编写行为驱动开发（BDD）风格的测试
- pytest-freezegun—冻结时间，使任何读取时间的代码在测试期间获得相同的值。你也可以设置特定的日期或时间。
- pytest-mock—对unittest.mock补丁API的轻量级封装

虽然本节列出的许多插件可能对许多人有帮助，但有两个插件在帮助加速测试和发现测试之间的意外依赖方面获得了近乎普遍的认可：pytest-xdist和pytest-randomly。接下来让我们更仔细地看看它们。

## 并行运行测试

通常所有测试都是顺序运行的。如果你的测试访问的是一个一次只能由一个客户端访问的资源，这正是你想要的。然而，如果你的测试不需要访问共享资源，你可以通过并行运行多个测试来加速测试会话。pytest-xdist插件允许你这样做。你可以指定多个处理器并行运行许多测试。你甚至可以将测试推送到其他机器上，使用多台计算机。

例如，让我们看下面这个简单的测试：

```
ch14/test_parallel.py
import time

def test_something():
    time.sleep(1)
```

运行它大约需要一秒钟：

```
$ cd /path/to/code/ch14
$ pytest test_parallel.py
============================= test session starts =============================
collected 1 item

test_parallel.py .                                                     [100%]
============================== 1 passed in 1.01s ===============================
```

如果我们使用pytest-repeat用`--count=10`运行它10次，应该需要大约10秒钟：

```
$ pip install pytest-repeat
$ pytest --count=10 test_parallel.py
============================= test session starts =============================
collected 10 items

test_parallel.py ..........                                          [100%]
============================= 10 passed in 10.05s =============================
```

现在我们可以通过使用`-n=4`在四个CPU上并行运行这些测试来加速：

```
$ pip install pytest-xdist
$ pytest --count=10 -n=4 test_parallel.py
============================= test session starts =============================
gw0 [10] / gw1 [10] / gw2 [10] / gw3 [10]
..........                                                            [100%]
============================= 10 passed in 3.49s =============================
```

我们可以使用`-n=auto`在尽可能多的CPU核心上运行：

## 随机化测试顺序

通常我们希望每个测试都能独立于其他所有测试运行。独立的测试便于在出现失败时进行调试。如果测试顺序无意中依赖于被测系统的状态，这种独立性就会被破坏。检验顺序独立性的一个常见方法是随机化测试运行顺序。

pytest-randomly 插件非常适合随机化测试顺序。它还会随机化其他随机工具（如 Faker 和 Factory Boy）的种子值。让我们在几个简单的测试文件上试试它：

```python
# ch14/random/test_a.py
def test_one():
    pass

def test_two():
    pass

# ch14/random/test_b.py
def test_three():
    pass

def test_four():
    pass
```

如果我们正常运行这些测试，会得到测试一到四：

```bash
$ cd path/to/code/ch14/random
$ pytest -v
========================= test session starts ==========================
collected 4 items

test_a.py::test_one PASSED                                          [ 25%]
test_a.py::test_two PASSED                                          [ 50%]
test_b.py::test_three PASSED                                        [ 75%]
test_b.py::test_four PASSED                                         [100%]

========================== 4 passed in 0.01s ===========================
```

由于字母顺序，test_a.py 在 test_b.py 之前运行。然后文件内的测试按照它们在文件中出现的顺序运行。

要随机化顺序，请安装 pytest-randomly：

```bash
$ pip install pytest-randomly
$ pytest -v
========================= test session starts ==========================
collected 4 items

test_b.py::test_four PASSED                                         [ 25%]
test_b.py::test_three PASSED                                        [ 50%]
test_a.py::test_two PASSED                                          [ 75%]
test_a.py::test_one PASSED                                          [100%]

============================== 4 passed in 0.01s ==============================
```

确保你的测试在随机顺序下运行良好，这看起来可能是一件很奇怪的事情。然而，未正确隔离的测试曾导致许多深夜调试会话。定期随机化你的测试可以帮助你避免这些问题。

## 复习

在本章中，我们了解了在哪里可以找到插件：

- https://pypi.org (搜索 pytest-)
- https://github.com/pytest-dev
- https://docs.pytest.org/en/latest/how-to/plugins.html
- https://docs.pytest.org/en/latest/reference/plugin_list.html

我们快速浏览了各种可用的插件，并具体尝试了使用 pytest-randomly、pytest-repeat 和 pytest-xdist。

## 练习

pytest 本身功能极其强大。然而，了解通过添加插件所能达到的范围和能力非常重要。花点时间探索可用资源并尝试一些插件，确实会帮助你在实际测试项目中真正需要帮助时知道去哪里寻找。

1. 用你最喜欢的浏览器访问 pypy.python.org。搜索 pytest-。
   - 列出了多少个项目？
2. 激活你在第 13 章中使用的虚拟环境。
   - 运行完整的测试套件。
   - 花了多长时间？
3. 安装 pytest-xdist。
   - 使用 --n=auto 重新运行测试。
   - 测试套件的运行时间是多少？

## 下一步

pytest 有如此多可用插件的原因之一是，创建一个插件并与世界分享相当简单。在下一章中，我们将逐步介绍如何开发、测试和分享你自己的插件。

# 第 15 章
## 构建插件

在上一章中，我们谈到了丰富的可用插件。随着你使用 pytest 的深入，你无疑会创建 fixtures、新的命令行标志以及各种新的酷炫功能，你希望在多个项目中使用它们。你甚至可能想与他人分享这些修改并发布你的更改。本章正是关于如何通过构建自己的插件来分享 pytest 修改。

## 从一个酷炫的想法开始

也许“酷炫的想法”这个说法有点过强。一个想法不必真的那么酷才值得做成插件。它只需要有帮助。你可能有一个在某个项目中有用的 fixture 或命令行标志，并且你想在其他项目中使用它。这就足以成为插件了。

举个例子，我们将从 pytest 文档中关于慢速测试的一个想法入手。pytest 文档¹ 包含一个示例页面，描述了如何自动跳过标记为 `@pytest.mark.slow` 的测试。

这个想法是这样的（文档实际上使用 `--runslow`，但我们将使用 `--slow`，因为它更短，而且在我看来是一个更好的标志）：

- 用 `@pytest.mark.slow` 标记那些运行太慢以至于你不想总是运行的测试。
- 当 pytest 收集要运行的测试时，通过在所有标记为 `@pytest.mark.slow` 的测试上添加一个额外的标记——`@pytest.mark.skip(reason="need --runslow option to run")`——来拦截这个过程。这样，这些测试默认情况下将被跳过。
- 添加 `--slow` 标志，以便用户可以覆盖此行为并实际运行慢速测试。在正常情况下，每当你运行 pytest 时，标记为 slow 的测试将被跳过。但是，`--slow` 标志将运行所有测试，包括慢速测试。
- 要仅运行慢速测试，你仍然可以使用 `-m slow` 选择标记，但必须将其与 `--slow` 结合使用，因此 `-m slow --slow` 将仅运行慢速测试。

1. https://docs.pytest.org/en/7.0.x/example/simple.html#control-skipping-of-tests-according-to-command-line-option

这实际上似乎是一个非常有用的想法。我们将在本章中将这个想法开发成一个完整的插件。在此过程中，你将学习如何测试插件、如何打包它们以及如何将它们发布到 PyPI。你还将了解钩子函数，因为我们将使用它们来实现这个插件。

我们已经可以使用标记来选择或排除特定的测试。使用 `--slow`，我们只是试图改变默认行为以排除标记为“slow”的测试：

| 行为 | 无插件 | 有插件 |
| :--- | :--- | :--- |
| 排除慢速测试 | pytest -m "not slow" | pytest |
| 包含慢速测试 | pytest | pytest --slow |
| 仅慢速测试 | pytest -m slow | pytest -m slow --slow |

我设置了一个简短的测试文件和配置文件作为原始行为的试验场。

测试文件如下所示：

```python
# ch15/just_markers/test_slow.py
import pytest

def test_normal():
    pass

@pytest.mark.slow
def test_slow():
    pass
```

这是声明“slow”的配置文件：

```ini
# ch15/just_markers/pytest.ini
[pytest]
markers = slow: mark test as slow to run
```

我们试图使其更容易实现的行为——避免慢速测试——看起来像这样：

```bash
$ cd path/to/code/ch15/just_markers
$ pytest -v -m "not slow"
```

## 构建本地 conftest 插件

我们将首先在 conftest.py 文件中进行修改，并在本地测试我们的更改，然后再将代码移至插件中。

要修改 pytest 的工作方式，我们需要利用 pytest 钩子函数。*钩子函数*² 是 pytest 提供的函数入口点，允许插件开发者在特定点拦截 pytest 行为并进行更改。pytest 文档列出了许多钩子函数。³ 本章我们将使用其中三个：

-   pytest_configure()——允许插件和 conftest 文件执行初始配置。我们将使用此钩子函数预先声明 slow 标记，这样用户就不必在配置文件中添加 slow。
-   pytest_addoption()——用于注册选项和设置。我们将使用此钩子添加 --slow 标志。
-   pytest_collection_modifyitems()——在测试收集完成后调用，可用于过滤或重新排序测试项。我们需要此钩子来查找慢速测试，以便将其标记为跳过。

让我们从 pytest_configure() 开始，声明 slow 标记：

```
ch15/local/conftest.py
import pytest

def pytest_configure(config):
    config.addinivalue_line("markers", "slow: mark test as slow to run")
```

现在我们需要使用 pytest_addoption() 来添加 --slow 标志：

```
ch15/local/conftest.py
def pytest_addoption(parser):
    parser.addoption(
        "--slow", action="store_true", help="include tests marked slow"
    )
```

2. https://docs.pytest.org/en/6.2.x/writing_plugins.html#writinghooks
3. https://docs.pytest.org/en/latest/reference/reference.html#hook-reference

对 parser.addoption() 的调用创建了标志和配置设置。action="store_true" 参数告诉 pytest，当传入 --slow 标志时，在 slow 配置设置中存储 true，否则存储 false。help="include tests marked slow" 在帮助输出中创建一行来描述该标志：

```
$ cd path/to/code/ch15/local
$ pytest --help
...
custom options:
  --slow                 include tests marked slow
...
```

现在进入有趣的部分——实际修改要运行的测试：

```
ch15/local/conftest.py
def pytest_collection_modifyitems(config, items):
    if not config.getoption("--slow"):
        skip_slow = pytest.mark.skip(reason="need --slow option to run")
        for item in items:
            if item.get_closest_marker("slow"):
                item.add_marker(skip_slow)
```

此代码使用了 pytest 文档中的建议，为任何已包含 slow 标记的测试添加 skip 标记。我们使用 config.getoption("--slow") 来获取 slow 设置。我们也可以使用 config.getoption("slow")。两者效果相同。但我发现包含破折号更具可读性。

传递给 pytest_collection_modifyitems() 的 items 值将是 pytest 打算运行的测试列表。具体来说，它是一个 Node 对象列表。现在我们真正深入到了 pytest 实现的内部。

Node 接口⁴ 包含我们关心的两个方法：get_closest_marker() 和 add_marker()。get_closest_marker("slow") 如果测试上存在 "slow" 标记，则返回一个标记对象。如果测试上没有 "slow" 标记，则 get_closest_marker("slow") 将返回 None。这里我们将返回值用作布尔值 True 或 False，以查看 "slow" 是否是测试上的标记。如果是，我们添加 skip 标记。如果该方法返回一个对象，它将在 if 子句中充当 True 值。None 值在 if 子句中求值为 False。让我们试一试：

```
$ pytest -v
============================= test session starts =============================
collected 2 items

test_slow.py::test_normal PASSED                       [ 50%]
test_slow.py::test_slow SKIPPED (need --slow option to run) [100%]

===================== 1 passed, 1 skipped in 0.01s ======================
```

4. https://docs.pytest.org/en/latest/reference/reference.html#node

默认情况下，我们通过跳过来避免运行慢速测试。这与取消选择它并不完全相同。然而，好处是原因会在详细输出中列出。

我们也可以使用 --slow 来包含该测试：

```
$ pytest -v --slow
============================= test session starts =============================
collected 2 items
test_slow.py::test_normal PASSED                                [ 50%]
test_slow.py::test_slow PASSED                                  [100%]
============================== 2 passed in 0.01s ===============================
```

要仅运行慢速测试，请使用 -m slow --slow：

```
$ pytest -v -m slow --slow
============================= test session starts =============================
collected 2 items / 1 deselected / 1 selected
test_slow.py::test_slow PASSED                                  [100%]
======================= 1 passed, 1 deselected in 0.01s ========================
```

我们现在创建了一个本地 conftest 插件。因为它完全包含在 conftest.py 文件中，我们可以直接使用它。然而，将其打包为可安装的插件将使其更容易与其他项目共享。

## 创建可安装插件

在本节中，我们将逐步介绍从本地 conftest 插件到可安装插件的过程。即使你从未将自己的插件发布到 PyPI，至少走一遍这个过程也是有益的。这段经验将帮助你阅读开源插件的代码，并且你将能更好地判断这些插件是否对你有帮助。

首先，我们需要为插件代码创建一个新目录。顶层目录的名称并不重要。我们将其命名为 pytest_skip_slow：

```
pytest_skip_slow
├── examples
│   └── test_slow.py
└── pytest_skip_slow.py
```

这里 test_slow.py 被移动到了 examples 目录中。我们稍后将在自动化插件测试时直接使用它。我们的 conftest.py 文件被直接复制为 pytest_skip_slow.py。pytest_skip_slow.py 这个名称也可以由你决定。但是，请使用描述性的名称，因为当我们稍后通过 pip 安装它时，该文件最终会出现在我们虚拟环境的 site-packages 目录中。

现在我们需要为项目创建一些 Python 打包特定的文件。具体来说，我们需要填写一个 pyproject.toml 文件、一个 LICENSE 文件和一个 README.md。我们将使用 Flit 来帮助我们处理 pyproject.toml 文件和 LICENSE。我们将需要修改 pyproject.toml，但 Flit 会为我们提供一个良好的起点。然后我们需要编写自己的 README.md。我们选择 Flit 是因为它简单，而且 Cards 项目也使用它。

我们首先安装 Flit 并在虚拟环境和新目录中运行 flit init：

```
$ cd path/to/code/ch15/pytest_skip_slow
$ pip install flit
$ flit init
Module name [pytest_skip_slow]:
Author: Your Name
Author email: your.name@example.com
Home page: https://github.com/okken/pytest-skip-slow
Choose a license (see https://choosealicense.com/ for more info)
1. MIT - simple and permissive
2. Apache - explicitly grants patent rights
3. GPL - ensures that code based on this is shared with the same terms
4. Skip - choose a license later
Enter 1-4: 1
Written pyproject.toml; edit that file to add optional extra info.
```

flit init 会问你一些问题。尽你所能回答。例如，“Home page”是 flit init 必需的，但我经常不知道该填什么。对于我无意发布到 GitHub 或 PyPI 的项目，我会用我的公司网址、博客网站或其他任何东西来填写此字段。

现在让我们看看 flit init 之后 pyproject.toml 的样子：

```
[build-system]
requires = ["flit_core >=3.2,<4"]
build-backend = "flit_core.buildapi"

[project]
name = "pytest_skip_slow"
authors = [{name = "Your Name", email = "your.name@example.com"}]
classifiers = ["License :: OSI Approved :: MIT License"]
dynamic = ["version", "description"]

[project.urls]
Home = "https://github.com/okken/pytest-skip-slow"
```

这还不正确。默认值是一个好的开始，但我们需要为 pytest 插件修改它。

这是最终的 `pyproject.toml` 文件：

```
ch15/pytest_skip_slow_final/pyproject.toml
[build-system]
requires = ["flit_core >=3.2,<4"]
build-backend = "flit_core.buildapi"

[project]
name = "pytest-skip-slow"
authors = [{name = "Your Name", email = "your.name@example.com"}]
readme = "README.md"
classifiers = [
    "License :: OSI Approved :: MIT License",
    "Framework :: Pytest"
]
dynamic = ["version", "description"]
dependencies = ["pytest>=6.2.0"]
requires-python = ">=3.7"

[project.urls]
Home = "https://github.com/okken/pytest-skip-slow"

[project.entry-points.pytest11]
skip_slow = "pytest_skip_slow"

[project.optional-dependencies]
test = ["tox"]

[tool.flit.module]
name = "pytest_skip_slow"
```

变更说明：

-   名称更改为 "pytest-skip-slow"。Flit 假设模块名和包名相同。但对于 pytest 插件来说并非如此。pytest 插件通常以 pytest- 开头，而 Python 不喜欢模块名中包含连字符。
-   模块的实际名称在 `[tool.flit.module]` 部分通过 `name = "pytest_skip_slow"` 设置。此模块名也会出现在入口点部分。
-   添加了 `[project.entry-points.pytest11]` 部分，其中包含一个条目 `pytest_skip_slow = "pytest_skip_slow.py"`。对于 pytest 插件，此部分名称始终相同。它由 pytest 定义。该部分需要一个条目，格式为 `name_of_plugin = "plugin_module"`。在我们的例子中，即 `skip_slow = "pytest_skip_slow"`。
-   `classifiers` 部分已扩展，包含了 "Framework :: Pytest"，这是一个专门为 pytest 插件设计的分类器。

5. https://docs.pytest.org/en/latest/how-to/writing_plugins.html#making-your-plugin-installable-by-others

-   `readme` 指向我们的 `README.md` 文件，我们尚未编写。它是可选的，但没有它会显得奇怪。
-   `dependencies` 列出了依赖项。因为 pytest 插件需要 pytest，所以我们列出了 pytest。我们指定了一个要求，即 pytest 必须是 6.2.0 或更高版本。固定 pytest 版本是可选的，但我喜欢指定我专门测试过的版本。从你正在使用的 pytest 版本开始。然后，如果你测试过更旧的版本并且它们能工作，再扩展到这些版本。
-   `requires-python` 是可选的。然而，我只打算针对 Python 3.7 及以上版本进行测试。
-   `[project.optional-dependencies]` 部分，`test = [ "tox" ]` 也是可选的。当我们测试插件时，我们将需要 pytest 和 tox。pytest 已经是依赖项的一部分，但 tox 不是。设置 `test = [ "tox" ]` 告诉 Flit 在我们以可编辑模式安装项目时安装 tox。

查看 Flit 文档，了解关于可以在 `pyproject.toml` 中放置的所有内容的详细说明。⁶

我们几乎准备好构建包了。然而，仍然缺少一些东西。我们仍然需要：

1.  在 `pytest_skip_slow.py` 的顶部添加一个描述插件的文档字符串。
2.  在 `pytest_skip_slow.py` 中添加一个 `__version__` 字符串。
3.  创建一个 `README.md` 文件。（它不必很花哨；我们可以稍后添加内容。）

幸运的是，在这一点上，如果我们尝试在缺少某些项目的情况下运行 `flit build`，Flit 会告诉我们缺少什么。

这是 `pytest_skip_slow.py` 中的文档字符串和版本：

```
ch15/pytest_skip_slow_final/pytest_skip_slow.py
"""
A pytest plugin to skip `@pytest.mark.slow` tests by default.
Include the slow tests with `--slow`.
"""

import pytest

__version__ = "0.0.1"

# ... the rest of our plugin code ...
```

以及一个简单的入门 `README.md`：

> 6. https://flit.readthedocs.io/en/latest/pyproject_toml.html

ch15/pytest_skip_slow_final/README.md

# pytest-skip-slow

A pytest plugin to skip `@pytest.mark.slow` tests by default.
Include the slow tests with `--slow`.

现在我们可以使用 `flit build` 来构建一个可安装的包：

```
$ flit build
Built sdist: dist/pytest-skip-slow-0.0.1.tar.gz          I-flit_core.sdist
Copying package file(s) from .../pytest_skip_slow.py     I-flit_core.wheel
Writing metadata files                                   I-flit_core.wheel
Writing the record of files                               I-flit_core.wheel
Built wheel: dist/pytest_skip_slow-0.0.1-py3-none-any.whl I-flit_core.wheel
```

太棒了！我们有了一个可安装的 wheel 文件。现在我们可以随心所欲地使用它。我们可以将 `.whl` 文件通过电子邮件发送给某人试用。我们也可以直接安装 wheel 文件来自己试用：

```
$ pip install dist/pytest_skip_slow-0.0.1-py3-none-any.whl
Processing ./dist/pytest_skip_slow-0.0.1-py3-none-any.whl
...
Installing collected packages: pytest-skip-slow
Successfully installed pytest-skip-slow-0.0.1
$ pytest examples/test_slow.py
============================= test session starts =============================
collected 2 items

examples/test_slow.py .s                                                [100%]

======================== 1 passed, 1 skipped in 0.01s =========================
$ pytest --slow examples/test_slow.py
============================= test session starts =============================
collected 2 items

examples/test_slow.py ..                                                [100%]

========================== 2 passed in 0.00s ===========================
```

很好。它工作了。

如果我们想在这里停下来，你应该记住还有几个步骤要做：

-   确保 `__pycache__` 和 `dist` 被你的版本控制系统忽略。对于 Git，将这些添加到 `.gitignore` 中。
-   提交 `LICENSE`、`README.md`、`pyproject.toml`、`examples/test_slow.py` 和 `pytest_skip_slow.py`。

然而，我们不打算在这里停下来。在接下来的章节中，我们将添加测试并介绍发布插件的过程。

## 使用 pytester 测试插件

插件是代码，需要像任何其他代码一样进行测试。然而，测试对测试工具的更改有点棘手。当我们用 `test_slow.py` 手动测试插件时，我们

-   使用 `-v` 运行以确保标记为慢速的测试被跳过，
-   使用 `-v --slow` 运行以确保两个测试都运行，以及
-   使用 `-v -m slow --slow` 运行以确保只运行慢速测试。

我们将借助一个名为 `pytester` 的插件来自动化这些测试。`pytester` 随 pytest 一起提供，但默认是禁用的。因此，我们需要做的第一件事是在 `conftest.py` 中启用它：

```
ch15/pytest_skip_slow_final/tests/conftest.py
pytest_plugins = ["pytester"]
```

现在我们可以使用 `pytester` 来编写我们的测试用例。`pytester` 为每个使用 `pytester` fixture 的测试创建一个临时目录。`pytester` 文档⁷ 列出了一堆函数来帮助填充这个目录：

-   `makefile()` 创建任何类型的文件。
-   `makepyfile()` 创建一个 Python 文件。这通常用于创建测试文件。
-   `makeconftest()` 创建 `conftest.py`。
-   `makeini()` 创建 `tox.ini`。
-   `makepyprojecttoml()` 创建 `pyproject.toml`。
-   `maketxtfile()` ... 你明白的。
-   `mkdir()` 和 `mkpydir()` 创建带有或不带有 `__init__.py` 的测试子目录。
-   `copy_example()` 将文件从项目目录复制到临时目录。这是我最喜欢的，也是我们将用于测试插件的方法。

在我们填充好临时目录后，我们可以运行 `pytest()`，它返回一个 `RunResult` 对象。⁸ 有了这个结果，我们可以检查测试运行的结果并检查输出。

让我们看一个例子：

```
ch15/pytest_skip_slow_final/tests/test_plugin.py
import pytest

@pytest.fixture()
def examples(pytester):
    pytester.copy_example("examples/test_slow.py")
```

> 7. https://docs.pytest.org/en/latest/reference/reference.html#std-fixture-pytester
> 8. https://docs.pytest.org/en/latest/reference/reference.html#pytest.RunResult

```
def test_skip_slow(pytester, examples):
    result = pytester.runpytest("-v")
    result.stdout.fnmatch_lines(
        [
            "*test_normal PASSED*",
            "*test_slow SKIPPED (need --slow option to run)*",
        ]
    )
    result.assert_outcomes(passed=1, skipped=1)
```

`copy_example()` 将我们的示例 `test_slow.py` 复制到我们用于测试的临时目录中。我将 `copy_example()` 调用放入了 `examples` fixture 中，以便它可以在所有测试中重用。这只是为了通过将公共设置移出各个测试来保持测试更整洁。`examples` 目录在我们的项目目录中，这是 `copy_example()` 用作其顶级目录的目录。这可以通过在我们的项目设置文件中设置 `pytester_example_dir` 来更改。然而，我喜欢在 `copy_example()` 调用中保留相对路径的明确性。

`test_skip_slow()` 调用 `runpytest("-v")` 以使用 `-v` 运行 pytest。`runpytest()` 返回一个结果，允许我们检查 `stdout` 和 `assert_outcomes()`。有多种方法可以查看 `stdout`，但我发现 `fnmatch_lines()` 最方便。这个名字来源于它基于标准库中的 `fnmatch`。⁹ 我们向 `fnmatch_lines()` 提供一个我们希望匹配的行列表，按相对顺序排列。`*` 是一个通配符，对于从它获得任何合理的结果非常重要。

结果可以使用 `assert_outcomes()` 检查，它让你传入预期的结果并为你进行断言，或者使用 `parseoutcomes()`。`parseoutcomes()` 返回一个结果字典。然后我们可以自己对那个字典进行断言。我们将在我们的一个测试中使用 `parseoutcomes()`，看看它是如何工作的。

让我们看下一个测试：

```
ch15/pytest_skip_slow_final/tests/test_plugin.py
def test_run_slow(pytester, examples):
    result = pytester.runpytest("--slow")
    result.assert_outcomes(passed=2)
```

嗯，真简单。我们重用了 `examples` fixture 来复制 `test_slow.py`。所以我们只需要使用 `--slow` 运行 pytest 并断言两个测试都通过了。为什么我们不需要用 `fnmatch_lines()` 查看输出？我们可以这样做。然而，只有两个测试，所以如果两个都通过了，就没有太多其他需要测试的了。我在第一个测试中使用了 `fnmatch_lines`，以确保预期的测试通过，预期的测试被跳过。

9. https://docs.python.org/3/library/fnmatch.html#fnmatch.fnmatch

让我们在下一个测试中使用 `parseoutcomes()`（主要是为了学习新内容）：

```python
ch15/pytest_skip_slow_final/tests/test_plugin.py
def test_run_only_slow(pytester, examples):
    result = pytester.runpytest("-v", "-m", "slow", "--slow")
    result.stdout.fnmatch_lines(["*test_slow PASSED*"])
    outcomes = result.parseoutcomes()
    assert outcomes["passed"] == 1
    assert outcomes["deselected"] == 1
```

对于 `test_run_only_slow()`，我重新添加了 `-v` 参数，这样我们就能查看输出。我们有两个测试，但只想运行其中一个——那个标记为慢速的测试。`fnmatch_lines()` 用于确保运行的是正确的测试。

`parseoutcomes()` 调用返回一个字典，我们可以对其进行断言。在这个例子中，我们期望有一个“通过”的测试和一个“被跳过”的测试。

现在，为了好玩，让我们确保帮助文本能通过 `--help` 显示出来：

```python
ch15/pytest_skip_slow_final/tests/test_plugin.py
def test_help(pytester):
    result = pytester.runpytest("--help")
    result.stdout.fnmatch_lines(
        ["*--slow * include tests marked slow*"]
    )
```

这为我们的插件提供了相当不错的功能覆盖。

在运行之前，让我们先针对可编辑代码进行测试：

```bash
$ cd /path/to/code/ch15/pytest_skip_slow_final
$ pip uninstall pytest-skip-slow
$ pip install -e .
```

`pip install -e .` 中的点（`.`）表示当前目录。请记住，`pip` 需要 21.3 或更高版本才能正常工作。

现在我们知道，我们正在测试的就是我们正在查看的代码。

```bash
$ pytest -v
============================= test session starts =============================
collected 4 items

tests/test_plugin.py::test_skip_slow PASSED                          [ 25%]
tests/test_plugin.py::test_run_slow PASSED                            [ 50%]
tests/test_plugin.py::test_run_only_slow PASSED                       [ 75%]
tests/test_plugin.py::test_help PASSED                                [100%]

============================== 4 passed in 0.20s ===============================
```

很好。看起来不错。接下来，让我们使用 tox 来测试我们的插件在多个 Python 版本下的表现。

## 使用 tox 测试多个 Python 和 pytest 版本

在[第 11 章，tox 与持续集成，第 151 页](https://example.com)中，我们使用 tox 来测试 Cards 在多个 Python 版本下的表现。我们将对我们的插件做同样的事情，但也会测试几个版本的 pytest。

这是我们插件的 `tox.ini` 文件：

```ini
ch15/pytest_skip_slow_final/tox.ini
[pytest]
testpaths = tests

[tox]
envlist = py{37, 38, 39, 310}-pytest{62,70}
isolated_build = True

[testenv]
deps =
    pytest62: pytest==6.2.5
    pytest70: pytest==7.0.0
commands = pytest {posargs:tests}
description = Run pytest
```

我们在这里使用了几个 tox 的新技巧：

- `envlist = py{37, 38, 39, 310}-pytest{62,70}`。花括号和连字符创建了一个测试环境矩阵。这是一种简写，告诉 tox 为列出的四个 Python 版本和两个 pytest 版本的所有组合创建环境。更多信息请参阅 tox 文档<sup>10</sup>。
- `deps` 部分有两行：`pytest62: pytest==6.2.5` 和 `pytest70: pytest==7.0.0`。这告诉 tox，对于每个以 `-pytest62` 结尾的环境，它应该安装 pytest 6.2.5。同样，对于 `-pytest70` 环境，安装 pytest 7.0.0。

现在我们只需运行它：

```bash
$ tox -q --parallel
...
__________________________ summary ___________________________
  py37-pytest62: commands succeeded
  py37-pytest70: commands succeeded
  py38-pytest62: commands succeeded
  py38-pytest70: commands succeeded
  py39-pytest62: commands succeeded
  py39-pytest70: commands succeeded
  py310-pytest62: commands succeeded
  py310-pytest70: commands succeeded
congratulations :)
```

10. [https://tox.wiki/en/latest/example/basic.html#compressing-dependency-matrix](https://tox.wiki/en/latest/example/basic.html#compressing-dependency-matrix)

`-q` 减少了 tox 的输出，`--parallel` 告诉 tox 并行运行环境。由于 4x2 矩阵创建了八个测试环境，并行运行可以节省一些时间。

现在让我们继续讨论发布。

## 发布插件

既然我们已经构建并测试了一个插件，我们希望与其他项目、我们的公司，甚至全世界分享它。哇哈哈！

要发布你的插件，你可以：

- 将你的插件代码推送到一个 Git 仓库，然后从那里安装。
  - 例如：`pip install git+https://github.com/okken/pytest-skip-slow`
  - 请注意，你可以在 `requirements.txt` 文件和 `tox.ini` 的依赖项中列出多个 `git+https://...` 仓库。
- 将 wheel 文件 `pytest_skip_slow-0.0.1-py3-none-any.whl` 复制到某个共享目录，然后从那里安装。
  - `cp dist/*.whl path/to/my_packages/`
  - `pip install pytest-skip-slow --no-index --find-links=path/to/my_packages/`
- 发布到 PyPI。
  - 查看 Python 打包文档中的“上传分发归档”¹¹ 部分。
  - 同时参阅 Flit 文档的“控制包上传”¹² 部分。

## 回顾

哇。在本章中，我们创建了一个插件，并使其距离发布到 PyPI 仅一步之遥。我们研究了如何从 `conftest.py` 文件中的钩子函数，转变为一个可安装和可分发的打包 pytest 插件。

11. https://packaging.python.org/tutorials/packaging-projects/#uploading-the-distribution-archives
12. https://flit.readthedocs.io/en/latest/upload.html#controlling-package-uploads

此外，我们：

- 使用了 `conftest.py` 和简单的测试代码来手动开发插件的钩子函数；
- 将 `conftest.py` 代码移动到一个新目录和 `pytest_skip_slow.py` 文件中；
- 将测试代码移动到一个 `examples` 目录；
- 使用 `flit init` 创建了一个 `pyproject.toml` 文件，然后根据 pytest 插件的特殊需求修改了该文件；
- 尝试使用 `flit build` 进行构建，并使用构建好的 wheel 进行手动测试；
- 开发了利用 `pytester` 和示例测试文件的测试代码；以及
- 查看了分发包的不同方式。

## 练习

逐步完成从 `pytest-skip-slow` 到 `pytest-skip-slow-full` 的步骤，将帮助你学习如何构建和测试插件。

提供的源代码包括：

- `local`（本地的 conftest 插件）
- `pytest-skip-slow`（只是从 local 复制并重命名）
- `pytest-skip-slow-full`（完成插件的可能最终布局）

1. 在 `local` 目录中尝试 `-v`、`--slow` 和 `-v -m slow --slow`。
2. 进入 `pytest-skip-slow` 目录。
3. `pip install flit` 并运行 `flit init`。使用你自己的信息。
4. 按照章节描述修改 `pyproject.toml` 文件。
5. 运行 `flit build` 并尝试生成的 wheel 文件。
6. 添加测试和一个 `tox.ini` 文件，以使用 `pytest` 或 `tox` 运行测试。
7. （加分项）创建一个使用 fixture 而不是钩子函数的插件。特别是在团队或大型项目中，使用通用的 fixture 可以真正加速测试开发。这个 fixture 可以是返回有趣数据、假数据、或连接到临时数据库（填充或为空）的东西。这真的可以是任何东西。尝试让它对你感兴趣的事情或你正在从事的项目有用。

## 下一步

最后一章将回顾参数化。我们已经用单个参数和简单值（如字符串）对测试进行了参数化。在下一章中，我们将使用多个值、对象作为值，甚至在自定义函数中生成参数值。我们还将查看自定义标识符，以帮助保持我们的测试节点名称能够清晰地表达我们试图测试的内容。

# 第 16 章

## 高级参数化

我们将通过回到参数化并研究一些高级技巧来结束本书。在[第 5 章，参数化，第 61 页](#)中，我们研究了对测试和 fixture 进行参数化，你学习了如何使用钩子函数 `pytest_generate_tests()` 实现参数化测试。然而，那一章结束时，我们只使用了带有字符串值的单个参数对测试进行了相当简单的参数化。在本章中，我们将做更多。

在本章中，我们将探讨：

- 使用数据结构或对象作为值。这会使测试用例标识符稍微复杂一些，但我们将使用自定义标识符使测试节点 ID 易于阅读。
- 使用动态值。我们将使用一个函数在运行时动态生成值。
- 使用多个参数。我们将在每个测试用例中使用多个参数，然后堆叠 `parametrize` 装饰器以生成一个值矩阵。
- 使用一种称为“间接参数化”的技术，通过 fixture 拦截值。

## 使用复杂值

有时你可能想使用数据结构或对象作为值进行参数化。让我们从[第 5 章，参数化，第 61 页](#)中的字符串值参数化开始，并将其修改为使用 `Cards` 对象。

这是我们在第5章中使用的函数参数化：

```
ch16/test_ids.py
@pytest.mark.parametrize("start_state", ["done", "in prog", "todo"])
def test_finish(cards_db, start_state):
    c = Card("write a book", state=start_state)
    index = cards_db.add_card(c)
    cards_db.finish(index)
    card = cards_db.get_card(index)
    assert card.state == "done"
```

这段代码包含一个参数 `start_state`，其字符串值在 `parametrize()` 装饰器中静态列出。

这会产生易于阅读的测试节点名称：

```
$ cd /path/to/code/ch16
$ pytest -v test_ids.py::test_finish
========================= test session starts ==========================
collected 3 items

test_ids.py::test_finish[todo] PASSED                           [ 33%]
test_ids.py::test_finish[in prog] PASSED                         [ 66%]
test_ids.py::test_finish[done] PASSED                            [100%]

========================== 3 passed in 0.01s ===========================
```

> **确保已安装 Cards 和 pytest**

我们回到使用已安装版本的 Cards 项目。你可以使用早期章节中的虚拟环境，或者创建一个新的。使用 `cd /path/to/code; pip install ./cards_proj; pip install pytest` 安装 Cards 和 pytest。

让我们对这个测试做一个小改动。我们不再传入用于创建起始卡片的初始卡片状态，而是直接传入起始卡片：

```
ch16/test_ids.py
@pytest.mark.parametrize(
    "starting_card",
    [
        Card("foo", state="todo"),
        Card("foo", state="in prog"),
        Card("foo", state="done"),
    ],
)
def test_card(cards_db, starting_card):
    index = cards_db.add_card(starting_card)
    cards_db.finish(index)
    card = cards_db.get_card(index)
    assert card.state == "done"
```

这里我们将 `Card()` 对象的构造移到了参数化值列表的内部。

当你这样做时，你不再使用字符串值，而是使用对象值，而 pytest 实际上不知道该用什么作为标识符：

```
$ pytest -v test_ids.py::test_card
============================= test session starts =============================
collected 3 items

test_ids.py::test_card[starting_card0] PASSED                          [ 33%]
test_ids.py::test_card[starting_card2] PASSED                          [ 66%]
test_ids.py::test_card[starting_card1] PASSED                          [100%]

============================== 3 passed in 0.07s ===============================
```

因此，对于没有明显字符串值的对象，pytest 会给它们编号："starting_card0"、"starting_card1" 等等。编号的标识符可以用来区分节点 ID，但对我们来说没有意义。我们可以通过使用几种可用方法之一来创建自定义标识符，以解决这些令人困惑的标识符问题。

## 创建自定义标识符

你可以使用 `ids` 参数定义一个函数来生成标识符。通常内置的 `str` 或 `repr` 函数就很好用。

让我们尝试使用 `str` 作为 ID 函数：

```
ch16/test_ids.py
card_list = [
    Card("foo", state="todo"),
    Card("foo", state="in prog"),
    Card("foo", state="done"),
]

@pytest.mark.parametrize("starting_card", card_list, ids=str)
def test_id_str(cards_db, starting_card):
    ...
```

这里我们添加了 `ids=str`。我们还将卡片列表移到了一个命名变量中，以便在本节的其余部分使用更短的代码示例。

现在我们的节点 ID 看起来是这样的：

```
$ pytest -v test_ids.py::test_id_str
============================= test session starts =============================
collected 3 items

test_ids.py::test_id_str[Card(summary='foo', owner=None,
                              state='todo', id=None)] PASSED [ 33%]
test_ids.py::test_id_str[Card(summary='foo', owner=None,
                                state='in prog', id=None)]           PASSED [ 66%]
test_ids.py::test_id_str[Card(summary='foo',
                                owner=None, state='done', id=None)] PASSED [100%]
============================= 3 passed in 0.01s ==============================
```

对于 `Card` 对象来说，这有点难以阅读。对于较小的结构，如小元组和列表，`str` 或 `repr` 作为 ID 函数可能效果不错。对于类，即使是像 `Card` 这样的小类，使用 `str` 或 `repr` 也显得过于冗长，并且隐藏了重要的细节。重要的细节是状态不同。但这些信息被埋没在大量其他噪音中。我们可以通过编写自己的函数来解决这个问题。

## 编写自定义 ID 函数

让我们定义自己的 ID 函数。它需要接受一个 `Card` 对象并返回一个字符串。然后我们将 `ids` 设置为我们的新函数：

```
ch16/test_ids.py
def card_state(card):
    return card.state
```

```
@pytest.mark.parametrize("starting_card", card_list, ids=card_state)
def test_id_func(cards_db, starting_card):
    ...
```

这在突出测试用例中的状态差异方面效果好得多：

```
$ pytest -v test_ids.py::test_id_func
============================= test session starts =============================
collected 3 items

test_ids.py::test_id_func[todo] PASSED                       [ 33%]
test_ids.py::test_id_func[in prog] PASSED                    [ 66%]
test_ids.py::test_id_func[done] PASSED                       [100%]
============================= 3 passed in 0.02s ==============================
```

许多 ID 函数会很短。如果它是一个单行函数，lambda 函数就非常合适：

```
ch16/test_ids.py
@pytest.mark.parametrize(
    "starting_card", card_list, ids=lambda c: c.state
)
def test_id_lambda(cards_db, starting_card):
    ...
```

输出看起来完全一样：

```
$ pytest -v test_ids.py::test_id_lambda
============================= test session starts =============================
collected 3 items

test_ids.py::test_id_lambda[todo] PASSED                          [ 33%]
test_ids.py::test_id_lambda[in prog] PASSED                       [ 66%]
test_ids.py::test_id_lambda[done] PASSED                          [100%]

============================== 3 passed in 0.02s ===============================
```

`ids` 功能也适用于参数化夹具和 `pytest_generate_tests`。还有两种方法可以创建自定义标识符：`pytest.param` 和 ID 列表。

## 向 pytest.param 添加 ID

在第82页的“标记文件、类和参数”中，我们使用了 `pytest.param` 为参数化值添加标记。`pytest.param` 也可以用来添加 ID。在下面的例子中，我们将为一个参数添加一个“特殊”ID：

```
ch16/test_ids.py
c_list = [
    Card("foo", state="todo"),
    pytest.param(Card("foo", state="in prog"), id="special"),
    Card("foo", state="done"),
]

@pytest.mark.parametrize("starting_card", c_list, ids=card_state)
def test_id_param(cards_db, starting_card):
    ...
```

这种方法与其他方法结合使用时特别有用。在这个例子中，我们用 `pytest.param` 指定了一个“特殊”ID，并让 `ids=card_state()` 生成其余的 ID。

生成的测试运行如下所示：

```
$ pytest -v test_ids.py::test_id_param
============================= test session starts =============================
collected 3 items

test_ids.py::test_id_param[todo] PASSED                          [ 33%]
test_ids.py::test_id_param[special] PASSED                       [ 66%]
test_ids.py::test_id_param[done] PASSED                          [100%]

============================== 3 passed in 0.02s ===============================
```

如果你只有一两个需要特殊处理的 ID，使用 `pytest.param` 是很棒的。如果你想手写所有的 ID，`pytest.param` 可能会很繁琐。如果你想为所有值编写自定义 ID，使用列表可能更易于维护。

## 使用 ID 列表

你可以向 `ids` 提供一个列表，而不是一个函数，像这样：

```
ch16/test_ids.py
id_list = ["todo", "in prog", "done"]

@pytest.mark.parametrize("starting_card", card_list, ids=id_list)
def test_id_list(cards_db, starting_card):
    ...
```

你必须格外小心以保持列表同步。否则，ID 就会出错。一种将 ID 和值保持在一起的方法是使用字典，将 ID 作为键。然后你可以使用 `.keys()` 作为 ID 列表，使用 `.values()` 作为参数列表。当 ID 不容易用函数生成时，以这种方式使用字典特别有用：

```
ch16/test_ids.py
text_variants = {
    "Short": "x",
    "With Spaces": "x y z",
    "End In Spaces": "x   ",
    "Mixed Case": "SuMmArY wItH MiXeD cAsE",
    "Unicode": "iç€¥§©®°±²³´µ¶·¹º»¼½¾",
    "Newlines": "a\nb\nc",
    "Tabs": "a\tb\tc",
}

@pytest.mark.parametrize(
    "variant", text_variants.values(), ids=text_variants.keys()
)
def test_summary_variants(cards_db, variant):
    i = cards_db.add_card(Card(summary=variant))
    c = cards_db.get_card(i)
    assert c.summary == variant
```

字典技术的一个很好的特点是，ID 位于代码行的开头，而不是像 `pytest.param` 那样位于末尾。

对于那些习惯于永远不信任字典顺序的人来说，以这种方式使用字典可能会令人惊讶。然而，`keys()` 和 `values()` 返回的是字典的视图对象。¹ 只要在调用之间没有对字典进行更改，Python 保证 `keys()` 和 `values()` 的元素将一一对应。

我们已经研究了几种创建自定义标识符的方法。接下来，让我们探索动态值。

> 1. https://docs.python.org/3/library/stdtypes.html#dictionary-view-objects

## 使用动态值进行参数化

在前面使用字典的示例中，参数值来自一个函数 `text_variants.values()`。我们可以编写自己的函数来生成参数值。

让我们将文本变体的生成移入一个函数 `text_variants()` 中，我们稍后会定义它。然后，我们可以为参数值调用该函数：

```
ch16/test_param_gen.py
@pytest.mark.parametrize("variant", text_variants())
def test_summary(cards_db, variant):
    i = cards_db.add_card(Card(summary=variant))
    c = cards_db.get_card(i)
    assert c.summary == variant
```

现在我们需要定义我们的 `text_variants()` 函数。它可以是任何东西，但让我们像之前一样使用一个字典，并用它来生成 `pytest.param` 对象，其中包含参数值和设置的 ID：

```
ch16/test_param_gen.py
def text_variants():
    variants = {
        "Short": "x",
        "With Spaces": "x y z",
        "End in Spaces": "x   ",
        "Mixed Case": "SuMmArY wItH MiXeD cAsE",
        "Unicode": "¡¢£¥¦§¨©ª«¬®¯°±²³´µ¶·¸¹º»¼½¾¿",
        "Newlines": "a\nb\nc",
        "Tabs": "a\tb\tc",
    }
    for key, value in variants.items():
        yield pytest.param(value, id=key)
```

`text_variants()` 函数在代码中仍然有固定的数据，但它不必如此。它完全可以从文件、数据库或 API 端点读取数据。天空才是极限。或者更准确地说，计算机内存才是极限。整个列表将在 pytest 的测试收集阶段、测试开始之前加载。

## 使用多个参数

到目前为止，我们已经研究了每个测试或 fixture 只有一个参数变化的测试。然而，你可以使用多个参数。假设你有一个摘要、所有者和状态的列表，我们想要针对摘要、所有者、状态的所有组合来测试 `cards_db.add_card()` 方法：

```
ch16/test_multiple.py
summaries = ["short", "a bit longer"]
owners = ["First", "First M. Last"]
states = ["todo", "in prog", "done"]
```

你可以使用多个参数，并传入一个元组或值列表来与这些参数对齐。在接下来的示例中，我们使用逗号分隔的参数名称列表：`"summary, owner, state"`。你也可以使用字符串列表，即 `["summary", "owner", "state"]`。前者输入量稍少一些：

```
ch16/test_multiple.py
@pytest.mark.parametrize(
    "summary, owner, state",
    [
        ("short", "First", "todo"),
        ("short", "First", "in prog"),
        # ...
    ],
)
def test_add_lots(cards_db, summary, owner, state):
    """确保添加到数据库不会改变值。"""
    i = cards_db.add_card(Card(summary, owner=owner, state=state))
    card = cards_db.get_card(i)

    expected = Card(summary, owner=owner, state=state)
    assert card == expected
```

如果你只有少量组合，这种方法效果很好：

```
$ pytest test_multiple.py::test_add_lots -v
========================= test session starts ==========================
collected 2 items

test_multiple.py::test_add_lots[short-First-todo] PASSED       [ 50%]
test_multiple.py::test_add_lots[short-First-in prog] PASSED    [100%]

========================== 2 passed in 0.01s ===========================
```

然而，如果你真的想测试所有组合，堆叠参数是可行的方法：

```
ch16/test_multiple.py
@pytest.mark.parametrize("state", states)
@pytest.mark.parametrize("owner", owners)
@pytest.mark.parametrize("summary", summaries)
def test_stacking(cards_db, summary, owner, state):
    """确保添加到数据库不会改变值。"""
    ...
```

这将类似于级联的 for 循环，从底部装饰器到顶部装饰器循环参数：

```
$ pytest test_multiple.py::test_stacking -v
============================= test session starts =============================
collected 12 items

test_multiple.py::test_stacking[short-First-todo] PASSED                   [  8%]
test_multiple.py::test_stacking[short-First-in prog] PASSED                [ 16%]
test_multiple.py::test_stacking[short-First-done] PASSED                   [ 25%]
...
test_multiple.py::test_stacking[a bit longer-First M. Last-done] PASSED [100%]

============================== 12 passed in 0.03s ==============================
```

因为我们有两个摘要、两个所有者和三个状态，所以我们得到 2 x 2 x 3 = 12 个测试用例。

## 使用间接参数化

我们要研究的最后一个参数化技术是间接参数化。*间接参数*是指在传递给测试函数之前先传递给 fixture 的参数。间接参数化允许我们根据参数值执行操作。

其工作方式是将 `indirect` 设置为要间接传递的参数名称列表，例如 `indirect=["param1", "param2"]`。如果你想让所有参数都是间接的，也可以设置 `indirect=True`。然后你需要一个与参数同名的 fixture。

举个例子，假设我们已经扩展了 Cards，为不同的用户角色设置了不同的访问权限。我们可以用一个用户参数来参数化测试：

```
ch16/test_indirect.py
@pytest.mark.parametrize(
    "user", ["admin", "team_member", "visitor"], indirect=["user"]
)
def test_access_rights(user):
    print(f"Test access rights for {user}")
```

这里我们通过 `indirect=["user"]` 将 `user` 设置为间接参数。由于 `user` 是唯一的参数，我们也可以使用 `indirect=True`。我们还需要一个 `user` fixture：

```
ch16/test_indirect.py
@pytest.fixture()
def user(request):
    role = request.param
    print(f"\nLog in as {role}")
    yield role
    print(f"\nLog out {role}")
```

该 fixture 能够通过 `request.param` 检索值，就像使用参数化 fixture 一样。

现在，对于 `user` 的每个值，pytest 都会调用 `user` fixture：

```
$ pytest -s -v test_indirect.py
============================= test session starts =============================
collected 3 items

test_indirect.py::test_access_rights[admin]
Log in as admin
Test access rights for admin
PASSED
Log out admin

test_indirect.py::test_access_rights[team_member]
Log in as team_member
Test access rights for team_member
PASSED
Log out team_member

test_indirect.py::test_access_rights[visitor]
Log in as visitor
Test access rights for visitor
PASSED
Log out visitor

============================= 3 passed in 0.01s ================================
```

间接参数也可用于从参数化 fixture 中选择值的子集。

## 选择 fixture 参数的子集

假设我们已经参数化了我们的 `user` fixture：

```
ch16/test_subset.py
@pytest.fixture(params=["admin", "team_member", "visitor"])
def user(request):
    ...
```

对于需要所有用户角色的测试，我们可以正常使用它：

```
ch16/test_subset.py
def test_everyone(user):
    ...
```

我们也可以将其用于只需要 fixture 参数的一个或子集的测试：

```
ch16/test_subset.py
@pytest.mark.parametrize("user", ["admin"], indirect=["user"])
def test_just_admin(user):
    ...
```

当我们运行这两个测试时，我们会看到 `test_everyone()` 针对所有用户角色进行测试，而 `test_just_admin()` 仅针对管理员角色运行：

```
$ pytest -v test_subset.py
============================= test session starts =============================
collected 5 items

test_subset.py::test_everyone[admin] PASSED                       [ 20%]
test_subset.py::test_everyone[author] PASSED                      [ 40%]
test_subset.py::test_everyone[editor] PASSED                      [ 60%]
test_subset.py::test_everyone[visitor] PASSED                     [ 80%]
test_subset.py::test_just_admin[admin] PASSED                     [100%]

============================== 5 passed in 0.01s ===============================
```

间接参数本质上允许我们参数化 fixture，同时将参数值保留在测试函数中，而不是 fixture 函数中。这允许不同的测试使用相同的 fixture，但使用不同的参数值。

## 创建可选的间接 fixture

间接参数最后一个有趣的方面是使用可选的间接 fixture。这种技术允许我们在参数化和非参数化测试中使用同一个期望值的 fixture。

要使用这种技术，我们需要一个 fixture，它检查测试是否被参数化，如果没有，则使用默认值：

```
ch16/test_optional.py
@pytest.fixture()
def user(request):
    role = getattr(request, "param", "visitor")
    print(f"\nLog in as {role}")
    return role
```

在这个例子中，我们使用 `getattr(request, "param", "visitor")` 来检查是否存在参数值。如果测试被参数化，pytest 会将 `request.param` 设置为该值，`getattr()` 会找到它。否则，将使用默认值 `"visitor"`。

`user` fixture 可以被非参数化测试使用：

```
ch16/test_optional.py
def test_unspecified_user(user):
    ...
```

并且通过将 `user` 指定为间接参数的参数化测试：

```python
# ch16/test_optional.py
@pytest.mark.parametrize(
    "user", ["admin", "team_member"], indirect=["user"]
)
def test_admin_and_team_member(user):
    ...
```

现在，参数化和非参数化测试都可以使用同一个 fixture：

```
$ pytest -v -s test_optional.py
============================= test session starts =============================
collected 3 items

test_optional.py::test_unspecified_user
Log in as visitor
PASSED
test_optional.py::test_admin_and_team_member[admin]
Log in as admin
PASSED
test_optional.py::test_admin_and_team_member[team_member]
Log in as team_member
PASSED

============================== 3 passed in 0.01s ===============================
```

`indirect` 特性也可与 `pytest_generate_tests` 一起使用。

## 回顾

本章充满了参数化的乐趣！我们涵盖了：

- 使用数据结构和对象作为参数值，以及这如何导致编号的测试 ID；
- 使用 `ids` 和 ID 函数创建自定义标识符，包括 `repr`、`str`、自定义函数和 lambda；
- 使用 `pytest.param` 的 `id` 设置来指定标识符；
- 使用列表来设置 ID，以及使用字典来跟踪测试用例和标识符；
- 使用函数作为参数值，这允许我们在测试收集时动态创建值；
- 使用多个参数，甚至堆叠 `parametrize` 装饰器来创建测试矩阵；以及
- 使用间接参数化将参数值从 fixture 移动到测试函数。

## 练习

本章我们以相当快的节奏介绍了许多技术。亲自实践这些技术将帮助你在真正需要时记住这些特性。

1.  从本章开头开始，阅读并理解每种技术的代码示例。
2.  为每个示例运行 pytest。
3.  务必理解所有自定义标识符技术。它们最终都会变得有用。
4.  当我们在[使用多个参数，第 227 页](https://example.com)中堆叠参数时，"summary" 在底部，"state" 在顶部。尝试反转它们。这对测试节点 ID 有什么影响？

## 下一步

你绝对准备好走出去，在自己的项目中尝试 pytest 了。如果你跟上了本书的大部分内容，做得很好。这里有很多材料。如果你还亲自实践了代码示例并完成了练习，我敢说你在 pytest 知识方面远超平均水平。为自己鼓掌吧。除非这会弄疼你，那就别这么做；让别人轻轻拍拍你的背。

pytest 不是一个静态工具。它是一个动态项目，有许多了不起的人自愿维护它并添加功能。我建议保持联系。我将继续在我的博客 pythontest.com 上撰写关于 pytest、软件开发、测试和相关主题的文章，并在我的播客 Test & Code 和 PythonBytes 中讨论它们。

你将继续学习，并可能想要分享你所学到的东西。请随时通过博客、播客或 Twitter @brianokken 联系我。我总是对精彩的故事和酷炫的技术感兴趣！

- https://pythontest.com
- https://testandcode.com
- https://pythonbytes.fm
- https://twitter.com/brianokken

## 附录 1

### 虚拟环境

Python 虚拟环境使你能够设置一个独立的 Python 沙盒，拥有自己的一套包，与系统 site-packages 分离，以便在其中工作。使用虚拟环境有很多原因，例如，如果你有多个服务使用同一个 Python 安装运行，但具有不同的包和包版本要求。此外，你可能会发现为每个你处理的 Python 项目保持依赖包要求分离很方便。虚拟环境让你可以做到这一点。

从 Python 3.3 开始，`venv` 虚拟环境模块已作为标准库的一部分包含在内。但是，有报告称在某些 Linux 版本上使用 `venv` 存在一些问题。如果你在使用 `venv` 时遇到任何问题，请改用 `virtualenv`。只需记住先 `pip install virtualenv`。

使用 `venv` 的基本工作流程：

- 创建
  - `python -m venv env_dir_name [--prompt my_proj]`
- 激活
  - 在 macOS 和 Linux 上使用 `source env_dir_name/bin/activate` 激活。
  - 在 Windows 上使用 `env_dir_name\Scripts\activate.bat` 激活。
  - 在 Windows PowerShell 中使用 `env_dir_name\Scripts\Activate.ps1` 激活。
- 停用
  - 完成后使用 `deactivate`。

你可以选择任何你想要的目录名称。然而，使用 `venv` 或 `.venv` 作为目录名称是相当常见的约定。`--prompt` 参数是可选的。如果你不提供，提示符将与目录名称匹配。从 Python 3.9 开始，提供 `--prompt .`（仅使用一个点作为提示符名称）将告诉 `venv` 使用父目录作为提示符。

例如，以下是在 macOS 和 Linux 中设置虚拟环境的方法：

```
$ mkdir proj_name
$ cd proj_name
$ python3 -m venv venv --prompt .
$ source venv/bin/activate
(proj_name) $ which python
/path/to/proj_name/venv/bin/python
... do your work ...
(proj_name) $ deactivate
```

在 Windows 中，激活行有所变化。以下是 `cmd.exe` 的示例：

```
C:/> mkdir proj_name
C:/> cd proj_name
C:/> python3 -m venv venv --prompt .
C:/> venv\Scripts\activate.bat
(proj_name) C:/>
... do your work ...
(proj_name) C:/> deactivate
```

以及 PowerShell：

```
PS C:/> mkdir proj_name
PS C:/> cd proj_name
PS C:/> python3 -m venv venv --prompt .
PS C:/> venv\Scripts\Activate.ps1
(proj_name) PS C:/>
... do your work ...
(proj_name) PS C:/> deactivate
```

当你完成虚拟环境的使用后，可以删除该目录。

`venv` 是一个灵活的工具，有许多选项。这里我们只介绍了 `venv` 的基础知识和常见用例。务必查看 `python -m venv --help`。此外，Python 关于 `venv`¹ 的文档值得一读。另外，如果你在创建虚拟环境时遇到任何问题，`venv` 文档可能会有所帮助。例如，其中有关于 PowerShell 执行策略的说明。

¹ https://docs.python.org/3/library/venv.html

## 附录 2

### pip

`pip` 是用于安装 Python 包的工具，它作为 Python 安装的一部分被安装。`pip` 据说是一个递归首字母缩写，代表 *Pip Installs Python* 或 *Pip Installs Packages*。如果你的系统上安装了多个 Python 版本，每个版本都有自己的 `pip` 包管理器。

默认情况下，当你运行 `pip install something` 时，`pip` 会：

1.  连接到 [https://pypi.org/pypi](https://pypi.org/pypi) 上的 PyPI 仓库。
2.  查找名为 `something` 的包。
3.  下载适合你的 Python 版本和系统的 `something` 的相应版本。
4.  将 `something` 安装到用于调用 `pip` 的 Python 安装的 `site-packages` 目录中。

这只是对 `pip` 功能的粗略描述——它还做很酷的事情，比如设置包定义的脚本、轮子缓存等等。

如前所述，每个 Python 安装都有自己的 `pip` 版本与之关联。如果你使用虚拟环境，`pip` 和 `python` 会自动链接到你创建虚拟环境时指定的 Python 版本。如果你不使用虚拟环境，并且安装了多个 Python 版本，例如 python3.9 和 python3.10，请使用 `python3.9 -m pip` 或 `python3.10 -m pip` 而不是直接使用 `pip`。效果是一样的。

要检查 `pip` 的版本以及它关联的 Python 版本，请使用 `pip --version`：

```
(venv) $ pip --version
pip 21.2.4 from /path/to/code/venv/lib/python3.10/site-packages/pip (python 3.10)
```

要列出你当前使用 `pip` 安装的包，请使用 `pip list`。如果其中有你不再需要的东西，可以使用 `pip uninstall something` 卸载它。

例如：

```
(venv) $ pip list
Package    Version
---------- -------
pip        21.2.4
setuptools 57.4.0a
(venv) $ pip install pytest
...
Installing collected packages: pyparsing, toml, py, pluggy, packaging,
    iniconfig, attrs, pytest
Successfully installed ...
...
(venv) $ pip list
Package    Version
---------- -------
attrs      21.2.0
iniconfig  1.1.1
packaging  21.0
pip        21.2.4
pluggy     1.0.0
py         1.10.0
pyparsing  2.4.7
pytest     6.2.5
setuptools 57.4.0
toml       0.10.2
```

如图所示，`pip` 安装了我们想要的包以及任何尚未安装的依赖项。

`pip` 非常灵活。它可以从其他地方安装东西，例如 GitHub、我们自己的服务器、共享目录或我们正在开发的本地包。

你也可以使用 `pip` 从 [pypi.org](https://pypi.org) 安装带有版本号的包，前提是它是 PyPI 知道的发布版本：

```bash
$ pip install pytest==6.2.5
```

你可以使用 `pip` 直接从 Git 仓库安装包。例如，从 GitHub：

```bash
$ pip install git+https://github.com/pytest-dev/pytest-cov
```

你也可以指定版本标签：

```bash
$ pip install git+https://github.com/pytest-dev/pytest-cov@v2.12.1
```

或者你可以指定一个分支：

```
$ pip install git+https://github.com/pytest-dev/pytest-cov@master
```

从 Git 仓库安装在你将自身工作存储在 Git 中，或者所需的插件或插件版本不在 PyPI 上时尤其有用。

你可以使用 pip 安装本地包：

```
$ pip install /path/to/package
```

如果与包在同一目录下，使用 `./package_name`：

```
$ cd /path/just/above/package
$ pip install my_package # pip 会在 PyPI 中查找 "my_package"
$ pip install ./my_package # 现在 pip 在本地查找
```

你可以使用 pip 安装已下载为 zip 文件或 wheel 的包，而无需解压它们。

你还可以使用 pip 通过 `requirements.txt` 文件一次性安装多个包：

```
(venv) $ cat requirements.txt
pytest==6.2.5
pytest-xdist==2.4.0

(venv) $ pip install -r requirements.txt
...
Successfully installed ... pytest-6.2.5 pytest-xdist-4.2.0
```

你可以使用 pip 将各种版本的包下载到本地缓存中，然后将 pip 指向该缓存而不是 PyPI，以便稍后将它们安装到虚拟环境中，即使在离线状态下也可以。

以下命令下载 pytest 及其所有依赖项：

```
(venv) $ mkdir ~/.pipcache
(venv) $ pip download -d ~/pipcache pytest
Collecting pytest
...
Successfully downloaded pytest attrs pluggy py iniconfig packaging pyparsing toml
```

稍后，即使离线，你也可以从缓存安装：

```
(venv) $ pip install --no-index --find-links=~/pipcache pytest
Looking in links: /Users/okken/pipcache
...
Successfully installed attrs-21.2.0 iniconfig-1.1.1 packaging-21.0 pluggy-1.0.0 py-1.10.0 pyparsing-2.4.7 pytest-6.2.5 toml-0.10.2
```

这对于运行 tox 或持续集成测试套件而无需从 PyPI 获取包的情况非常有用。我也使用这种方法在旅行前获取一堆包，这样我就可以在飞机上编码了。
Python Packaging Authority 文档¹ 是获取更多关于 pip 信息的绝佳资源。

+   1. https://pip.pypa.io

## 索引

符号
:: (冒号，双)，指定测试子集，25–26
$ (美元符号)，命令提示符，12
. (点)，PASSED 结果，5，8
""" (引号)，在参数化选择中，70

使用 pip 安装的应用程序，*参见* 包
使用 requirements.txt 的应用程序，165，172–175
Arrange-Act-Assert 模式，23–24
断言重写，16–17，20–21
assert 语句，3，16–19，23
assert_called() 方法，145–146
assert_outcomes() 函数，215
断言辅助函数，20–21
属性，模拟，140–141
autospec=True 选项，与模拟一起使用，144–145
fixtures 的 autouse 参数，45–46

动态修改类或模块，54–57
列表，49，58
内置标记
列表，73–74
列出，92
用于预期失败的测试，77–79
用于跳过的测试，74–77

A
a(rgs) 命令，pdb，187
addopts 设置，配置文件，115
and 关键字
与 pytest -k 选项一起使用，28，70
与 pytest -m 选项一起使用，85–86
API（应用程序编程接口）
关于，xiv
为测试添加的功能，57
测试，33，102–103，108，147
应用程序代码，*另见* 代码覆盖率
关于，11
影响测试策略，101–103
模拟，137
修补其环境，55
理解，使用测试，15

B
BDD（行为驱动开发），23
betamax 插件，148
黑盒测试，101
Black 代码格式化器，117
分支覆盖率，123，*另见* 代码覆盖率
breakpoint() 函数，186
内置 fixtures
关于，49
捕获输出，51–54
创建临时目录，49–51

C
c(ontinue) 命令，pdb，187
cache fixture，58
capfd fixture，54，58
capfdbinary fixture，54，58
caplog fixture，54，58
capsys fixture，51–54，58，169
capsys.disabled() 方法，53
capsys.readouterr() 方法，52，169
capsysbinary fixture，54
Cards 项目
关于，xiv，xvii，104
命令，12，33，51，56，179–181
数据类，测试，13–16
目录结构，114
安装，11–12
以可编辑模式安装，182–183
路径位置，12
运行，12
源代码，xvii–xviii，12
测试用例实现，109
测试用例，105–108
测试范围，100
测试策略，102–104，108–109
.cfg 文件格式，117
变更检测测试，146
chdir() 函数，monkeypatch，55
CI（持续集成）
关于，151–152
覆盖率报告，156–158
使用 GitHub Actions，159–162
用于多个 Python 环境，155
用于并行多个环境，156
工具，159
使用 tox，152–155
类作用域，37
类，模拟，141–143，另见数据类；测试类
@classmethod 装饰器，13
CLI（命令行接口）
关于，xiv
隔离，137
测试，54–56，102–103，137，139–140，147–148
CliRunner 类，54–56，139–140，174
代码覆盖率，另见 coverage.py；pytest-cov；tox
关于，123
覆盖率驱动开发，129
排除代码，129，133
HTML 报告，127–128
解释结果，126，128
列出所有运行的测试，130–131
最低覆盖率级别，157
对目录，131–132
对单个文件，132–133
终端报告，124–126
工具，使用，123–126，156–158
本书中使用的代码示例，xvii–xviii，另见 Cards 项目；pytest-skip-slow 插件示例

冒号，双 (::)，指定测试子集，25–26
命令行应用程序，本书中使用，xv
命令提示符 ($)，12
命令行接口，见 CLI
commands 设置，tox.ini，154，156
配置文件，另见依赖项
访问其中的值，58
用于 coverage.py，125
用于 fixtures，119
用于钩子函数，119
列表和位置，113–114
根目录，118–119
用于设置和标志，114–118，170–172
用于测试运行，确定，118–119
conftest.py 文件，38–40，113，119，214，另见配置文件
持续集成，见 CI
copy_example() 函数，214–215
核心功能，测试，103–104
覆盖率，见代码覆盖率
覆盖率驱动开发，129
coverage.py
关于，123
配置文件，125
排除已覆盖的代码，129，133
HTML 报告，127–128
安装，123
列出所有运行的测试，130–131
报告缺失的行，126，128
对目录，131–132
对单个文件，132–133
运行，124
与 pytest-cov 一起运行，124
与 tox 一起运行，156–158
终端报告，125
.coveragerc 文件，125，156

D
数据库
模拟访问，148
设置和拆卸，33–34
TinyDB，xiv，102，104
@dataclass 装饰器，13
数据类，13–16
调试
使用 pdb，186–189
pytest 标志，183–185
重新运行失败的测试，184–185
工具，179
装饰器，32，另见特定装饰器
delattr() 函数，monkeypatch，55
delenv() 函数，monkeypatch，55
delitem() 函数，monkeypatch，55
依赖项
隔离，102
在 pyproject.toml 中，182，212
在 requirements.txt 中，165，172
在 tox.ini 中，156，174
版本，指定，172
deps 设置，tox.ini，154，156，217
字典
作为参数化标识符，226
用于动态参数化值，227
目录
代码覆盖率，131–132
项目结构，114
在 Python 搜索路径中，170–172
运行所有测试，6，26
临时，创建，49–51
临时，修补，55–57
Django，172
Docker，172
doctest_namespace fixture，58
美元符号 ($)，命令提示符，12
点 (.)，PASSED 结果，5，8

E
E (ERROR) 结果，32
可编辑模式，安装代码，182–183
最终状态，测试用例，105，107
环境变量，修补，57
enlist 设置，tox.ini，154–155，217
ERROR (E) 结果，8，32
错误状态/条件，测试，105–107，146
示例项目，见 Cards 项目；pytest-skip-slow 插件示例
异常
导致测试失败，19
预期，测试，21–23，77–79
在 fixtures 中处理，32
专业知识，需要的功能，103
表达式，运行匹配的测试，26–28

依赖，作用域，39
依赖，指定，41–43
异常处理，32
查找定义，39–40
用于间接参数化，229
位置，119
模拟，143
多级，40–42
每个测试多个，指定，42–43
命名，35
参数化，标记，83
参数化，66–67
重命名，46–47
作用域，36–38
作用域，动态，43–45
使用设置和拆卸，33–36
共享，38–39
跟踪执行，35–36
with 块，34
yield 关键字，34

钩子函数
用于构建插件，207
位置，119
pytest_generate_tests() 函数，67–69
HTTP 服务器，模拟，148

I
IDE（集成开发环境），179
import 语句，不用于 conftest.py，39
可导入脚本，测试，165，168–170
__init__.py 文件，113，119–121，另见配置文件
输入集，测试用例，105，107
输入验证，测试，100
可安装插件，创建，209–213
安装，另见 pip
Cards 项目，11–12，182–183
pytest，3–4，12
第三方包，76，123
tox，154
集成开发环境 (IDE)，179
invoke() 函数，CliRunner，54，139–141
isolated_build 设置，tox.ini，154

F
F，在 fixture 跟踪中，36
FAILED (f) 结果，5，8，77–78
失败的测试，另见调试；ERROR (E) 结果；XFAIL (x) 结果
使用 assert，16–17
导致失败的条件，19
预期，测试，21–23，77–79
FAILED (f) 结果，5，8，77–78
使用 fixtures，32
使用 pytest.fail()，19
重新运行，184–185
回溯，5，16
Faker，89，200
伪造，见模拟
要测试的功能，100，103–104
文件，见配置文件；测试文件
fixtures
关于，31–32
autouse 参数，45–46
与标记结合，88–91
装饰器，31–32

fixtures，内置
关于，49
捕获输出，51–54
创建临时目录，49–51
动态修改类或模块，54–57
列表，49，58
Flit 项目，116，210–213
fnmatch_lines() 函数，215
函数作用域，36–37
功能测试，100
函数，测试，见测试函数

G
Git，从 Git 安装包，238
Git 仓库，发布插件，218
GitHub Actions，159–162
Given-When-Then 模式，23–24

L
l(ist) 命令，pdb，186
LICENSE 文件，210
行覆盖率，123，另见代码覆盖率
Linux
安装 pytest，3
虚拟环境，235–236
列表，作为参数化标识符，226
ll 命令，pdb，186–187
负载，测试，100
日志记录，捕获输出，54

H
h(elp) 命令，pdb，186
快乐路径测试用例，105–106

M
macOS
安装 pytest，3
虚拟环境，235–236

## 索引

makeconftest() 函数，214
makefile() 函数，214
makeini() 函数，214
makepyfile() 函数，214
makepyprojecttoml() 函数，214
maketxtfile() 函数，214

在 fixture 中实现，143
方法，142–143
使用其进行 mock 漂移，143
相关插件，148–149
与 Typer，139–140
使用时机，147

第三方包，76, 123, 238, *另请参见特定包*
packaging 包，76

标记
关于，73
内置，73–79
与 fixture 结合使用，88–91
自定义，添加多个，84
自定义，添加到 fixture 参数，83
自定义，添加到函数参数，83
自定义，添加到测试类，82
自定义，添加到测试文件，82
自定义，添加到测试函数，80–82
自定义，与逻辑关键字结合使用，85–86
自定义，注册，81
自定义，使用其运行测试，79–88
自定义，带参数，89–91
列出，92
在配置文件中注册，115

model-bakery 插件，200
模块作用域，36–37
模块（测试文件）
添加标记，82
动态修改，54–57
命名，3, 7
运行其中所有测试，6, 26
monkeypatch fixture，54–57
多层测试，147–148

参数化
关于，61–64, 221
比较类型，67–68
用例的自定义标识符，223–226
使用动态参数值，227
fixture 的参数化，66–67
使用间接参数，229–232
标记特定参数，83
使用多个参数，227–229
使用对象或复杂参数，222–223
使用 pytest_generate_tests() 函数，67–69
选择测试用例子集，69–70
使用字符串参数，65, 221
测试函数的参数化，64–66

N

n(ext) 命令，pdb，187

命名
避免冲突，119–121
fixture，35, 46–47
测试，3, 7
具有重复名称的测试，130

Node 接口，208

not 关键字
与 pytest -k 选项，28
与 pytest -m 选项，85–86

标记设置，配置文件，115

parseoutcomes() 函数，215

PASSED () 结果，5, 8

通过的测试，其 PASSED () 结果，5, 8. *另请参见* XPASS (X) 结果

O

在线资源，*参见* 资源

or 关键字
与 pytest -k 选项，28, 70
与 pytest -m 选项，85–86

patch.object() 方法，mock，140–141

合并代码，151–152, *另请参见* CI（持续集成）

修补，*参见* monkeypatch fixture

方法，mock，142–143

pathlib.Path 对象，内置 fixture 返回，49–51

混合层测试，147–148

输出
捕获，51–54
CliRunner 提供的钩子，54
阻止 pytest 捕获，52

模式，运行匹配的测试，26–28

mkdir() 函数，214

mock 包，140

mock
关于，137
替代方案，147–148
属性，140–141
autospec=True 选项，144–145
检查错误条件处理，146
检查函数是否被正确调用，145–146
类，141–143
缺点，146

P

p(rint) 命令，pdb，187

包作用域，37

包，安装，*参见* pip 包，测试，*参见* pytest；测试

pdb 调试器，179
关于，186
其中的命令，186–187
从 pytest 运行，186
与 tox 一起使用，189–191

性能，测试，100

pip
关于，237–240
安装可编辑包，182–183
从 Git 安装，238
安装到本地缓存，239
安装 pytest，3–4
安装特定版本，238
安装第三方包，76, 123
列出已安装包，238
--version 选项，237
pip install 命令，3–4, 76, 123, 237–238
-e 选项，182
-r 选项，172–173, 239
pip list 命令，238
pluginmanager，访问，58
插件
创建，205–209
使用的钩子函数，207
可安装的 wheel，213, 218
创建可安装的，209–213
发布，218
测试，214–218
第三方插件
控制输出，199
生成假数据，200
查找，197–198
安装，198
列表，198–200
用于 mock，148–149
并行运行测试，201–202
随机顺序运行测试，203–204
控制测试运行流程，199
测试插件，214–217
用于 Web 开发，199
Poetry 项目，116
PowerShell
安装 pytest，4
虚拟环境，235–236
pp 命令，pdb，187–188, 190
pragma 语句，129, 133
有问题的功能，测试，103
项目目录结构，114
项目示例，参见 Cards 项目；pytest-skip-slow 插件示例
属性，记录，58
发布插件，218

py.path.local 对象，51
PyPI（Python 包索引），3, 197, 218
pyproject.toml 文件，113, 116–118, 154, 210–212, 214, 另请参见配置文件
pytest，另请参见配置文件；fixture；标记；插件；测试函数
关于，xiii
优点，xiii
用于使用 requirements.txt 的应用程序，174
与 unittest 比较，16
调试标志，179, 183–185
文档，3
安装，3–4, 12
结果，列表，8
控制其输出，183
通过 tox 传递参数，158–159, 189
运行测试子集，25–28
从其运行 pdb，186
运行测试，4–7
选择要运行的测试，183
用于测试脚本，167
更新的功能，xvi
版本，xvi
pytest 命令，4–7
--basetemp 选项，51
--capture=no 选项，46, 52
--cov 选项，124, 156–158
--cov-fail-under 选项，157
-ff (--failed-first) 选项，183
--fixtures 选项，39
--fixtures-per-test 选项，40
-k 选项，26–28, 69–70, 158
-l (--showlocals) 选项，183, 185
-lf (--last-failed) 选项，183–184, 186
-m 选项，80, 85–86
--markers 选项，92
--maxfail 选项，183
-nf (--new-first) 选项，183
--no-cov 选项，158, 190
--pdb 选项，183, 186, 190
--pdbcls 选项，183
{posargs} 选项，158–159, 189
--ra 选项，115
-ra 选项，75
-rfE 选项，76
-s 选项，46, 52
--setup-show 选项，35–36
--strict-config 选项，115
--strict-markers 选项，87, 115
--sw (--stepwise) 选项，183
--sw-skip (--stepwise-skip) 选项，183
--tb 选项，6, 22, 183–185
--trace 选项，183, 186
-v (--verbose) 选项，5, 40, 69, 183
-vv 选项，17–18
-x (--exitfirst) 选项，183–184
pytest-asyncio 插件，200
pytest-bdd 插件，200
pytest-benchmark 插件，200
pytest-cov
关于，123, 200
HTML 报告，127–128
安装，123
列出所有运行的测试，130–131
报告缺失行，126, 128
对目录运行，131–132
对单个文件运行，132–133
运行，124
终端报告，124–126
与 tox 一起使用，156–158
pytest-dev 组，198
pytest-django 插件，199
pytest-dynamodb 插件，148
pytest-factoryboy 插件，200
pytest-flask 插件，199
pytest-freezegun 插件，200
pytest-html 插件，199
pytest-httpserver 插件，148
pytest-instafail 插件，199
pytest-mimesis 插件，200
pytest-mock 插件，148–149, 200
pytest-mongo 插件，148
pytest-mysql 插件，148
pytest-order 插件，199
pytest-postgresql 插件，148
pytest-randomly 插件，199, 203–204
pytest-repeat 插件，199
pytest-rerunfailures 插件，199
pytest-selenium 插件，199
pytest-skip-slow 插件示例
构建，207–209
构思，205–207
使其可安装，209–213
发布，218
测试，214–218
pytest-splinter 插件，199
pytest-sugar 插件，199
pytest-timeout 插件，200
pytest-xdist 插件，199, 201–202
pytest.fail() 函数，19, 32
@pytest.fixture() 装饰器，31–32, 66–67, 83, 229
pytest.ini 文件，81, 113–116, 170–172, 另请参见配置文件
@pytest.mark.filterwarnings() 标记，73
@pytest.mark.marker_name 标记，80, 82
@pytest.mark.parametrize() 标记，64–66, 74, 83
ids 参数，223–226
indirect 参数，229–232
@pytest.mark.skip() 标记，73–76
@pytest.mark.skipif() 标记，74, 76–77
@pytest.mark.usefixtures() 标记，74
@pytest.mark.xfail() 标记，74, 77–79
pytest.param() 函数，83, 225
pytest.raises() 函数，21–23
pytest_adoption() 函数，207
pytest_collection_modifyitems() 函数，207–208
pytest_configure() 函数，207
pytest_generate_tests() 函数，67–69, 225, 232
pytestconfig fixture，58
pytester 插件，58, 214–217
pytestmark 属性，82
Python
关于，xiii
检查与 pip 绑定的版本，237
pdb 调试器，179, 186–189
从其运行测试，18
更新的功能，xvi
版本，xvii, 4
在 tox 中指定版本，154–155
python（或 python3）命令
-m venv 选项，3, 235
运行脚本，166, 168
运行测试，19
本书中的用法，4
Python 包索引（PyPI），3, 197, 218
Python 搜索路径，170–172
python3 -m venv 命令，166
pythonpath 设置，配置文件，170–172

Q

q(uit) 命令，pdb，186
引号（"），在参数化选择中，70

R

r(eturn) 命令，pdb，187
README.md 文件，210, 212
近期功能，测试，103
record_property fixture，58
record_testsuite_property fixture，58
recwarn fixture，58
repr 函数，223
request fixture，58
requirements.txt 文件，165, 172–175, 239
资源
pip，237–240
pytest，3
本书使用的源代码，xviii, 12
Python 中的测试，xviii
虚拟环境，235–236
responses 插件，148
return 命令，pdb，188
Rich，102
风险，涉及风险的功能，103–104
rootdir 目录，118
rstrip() 函数，52
runpytest() 函数，214
运行时环境，动态修改，54–57

S

s (SKIPPED) 结果，75
s(tep) 命令，pdb，187
作用域，用于测试策略，99–100
作用域，用于 fixture
默认，36
用于依赖 fixture，39
动态，43–45
多级，40–42
指定，36–38
脚本
关于，165
代码覆盖率，132–133
可导入的，测试，165, 168–170
从子进程运行，166
分离代码和测试，170
测试，133, 166–170
安全性，测试，99
会话作用域，37, 41
setattr() 函数，monkeypatch，55
setenv() 函数，monkeypatch，55
setitem() 函数，monkeypatch，55
测试的 setup，33–36
setup.cfg 文件，113, 116–118, 另请参见配置文件
Setuptools 库，116
shlex.split() 函数，140
skip_missing_interpreters 设置，tox.ini，155
SKIPPED (s) 结果，8, 75
跳过测试，8, 74–77
skipsdist 选项，tox.ini，167
晚上睡个好觉，测试足够多，100
冒烟测试，80
软件架构，影响测试策略，101–103
本书使用的源代码，xvii–xviii, 另请参见 Cards 项目；pytest-skip-slow 插件示例
间谍，参见 mock
src 目录，170
起始状态，测试用例，105, 107

索引 • 247

stderr，捕获输出，51–54
stdout，捕获输出，51–54, 215
step 命令，pdb，188
str 函数，223
存根，参见 mocking
subprocess.run() 方法，51, 166–168
sys.path 变量，170–172
syspath_prepend() 函数，monkeypatch，55

测试方法
命名，7
运行单个测试方法，26
并行运行，201–202
随机顺序运行，203–204
运行匹配表达式的测试，26–28
用于脚本，166–170
设置与拆卸，33–36
运行时跳过某些测试，8, 74–77
组织结构，23–24
编写，14–19

测试策略
概述，99
要测试的功能，优先级排序，103–104
确定测试范围，99–100
软件架构的影响，101–103
创建测试用例，105–108
编写，108–109

tests 目录，170
第三方包，76, 123, 238，另请参见特定包

T
TDD（测试驱动开发），23
测试的拆卸，33–36
临时目录
创建，49–51
修补，55–57
测试类
添加标记，82
动态修改，54–57
使用类分组测试，24–25
命名，7
运行单个测试方法，26
运行类中的所有测试，25–26

测试驱动开发（TDD），23
可测试性，设计，57
testdir fixture，58
testpaths 设置，配置文件，115
测试，另请参见 CI（持续集成）；fixtures；pytest；tox
用于使用 requirements.txt 的应用程序，172–175
用于 CLI，54–56, 102–103, 137, 139–140, 147–148
预期失败的测试，运行，21–23, 77–79
使用类分组，24–25
用于可导入的脚本，168–170
位置，115
避免名称冲突，119–121
命名，3, 7, 130
结果，显示原因，75
结果，解释，5
结果，列表，8
参数化，64–66
用于插件，214–218
运行，4–7
运行单个测试函数，7, 26
运行单个测试方法，26
运行目录中的所有测试，6, 26
运行测试类中的所有测试，25–26
运行测试文件中的所有测试，6, 26
基于自定义标记运行，79–88
从 Python 运行，18

第三方插件
用于控制输出，199
用于生成假数据，200
查找，197–198
安装，198
列表，198–200
用于 mocking，148–149
并行运行测试，201–202
随机顺序运行测试，203–204
用于测试运行流程，199
用于测试插件，214–217
用于 Web 开发，199
TinyDB, xiv, 102, 104
tmp_path fixture，49–51
tmp_path_factory.mktemp() 函数，50
tmp_path_factory fixture，49–51
tmpdir fixture，51, 58
tmpdir_factory fixture，51, 58
TOML 格式，117
tox
概述，152–153
替代方案，153
用于使用 requirements.txt 的应用程序，174
使用 tox 生成覆盖率报告，156–158
安装，154
通过 tox 传递 pytest 参数，158–159, 189
与 pdb 调试器一起使用，189–191
用于插件，217–218
使用的 Python 版本，154–155
运行，154–155
并行运行环境，156
用于脚本，167
设置，153–154

测试代码与应用程序代码的比较，11
测试覆盖率，参见代码覆盖率
测试发现，6–8
测试替身，参见 mocking；monkeypatch fixture
测试文件（模块）
添加标记，82
动态修改，54–57
命名，3, 7
运行其中的所有测试，6, 26
测试函数
命名，3, 7
参数化，64–66
运行单个测试函数，7, 26
组织结构，23–24
编写，14–19
测试辅助函数，参见 fixtures

until 命令，pdb，188
用户可见功能，测试，99–100

# W

w(here) 命令，pdb，186
警告消息，测试，58

wheel，用于可安装插件，213, 218

Windows
安装 pytest，4
虚拟环境，235–236

with 块，34

# X

XFAIL (x) 结果，8, 78
XML 报告，添加数据，58

XPASS (x) 结果，8, 77–78

# Y

YAGNI（"你不会需要它"），79

yield 关键字，34

.yml 文件，159

# V

venv, 4, 235，另请参见虚拟环境

版本控制，151

虚拟环境
概述，235–236
激活，3–4, 235
由 tox 创建，152
创建，3–4, 12, 166, 235
停用，235
将 Cards 项目安装到其中，12
将 pytest 安装到其中，3–4

virtualenv, 4, 235，另请参见虚拟环境

# U

unittest，与 pytest 比较，16

unt(il) 命令，pdb，187

tox 命令
-c 选项，155
-e 选项，157–158, 190
-p 选项，156
--parallel 选项，218
-q 选项，218

tox.ini 文件，113, 116–118, 152–156, 189, 217，另请参见配置文件

回溯，5, 16
关闭，6

_tracebackhide_ 选项，20

Typer, 54, 102, 104, 139–140, 173–174

# 感谢您！

您喜欢这本书吗？请告诉我们。请花点时间通过 support@pragprog.com 给我们发送电子邮件，提供您的反馈。告诉我们您的故事，您就有机会赢得免费电子书。请使用主题行“Book Feedback”。

准备好阅读您的下一本精彩的 Pragmatic Bookshelf 书籍了吗？请访问 [https://pragprog.com](https://pragprog.com) 并使用优惠券代码 BUYANOTHER2022 在您的下一本电子书上节省 30%。

在禁止、限制或不受欢迎的地方无效。请勿在水边使用电子书。如果皮疹持续，请咨询医生。不适用于 *The Pragmatic Programmer* 电子书，因为它比 Pragmatic Bookshelf 本身还要古老。副作用可能包括知识和技能的增加、市场竞争力的提升以及深深的满足感。请定期增加剂量。

感谢您一如既往的支持。

The Pragmatic Bookshelf

![](img/8ce8a0431205b984d8bf8f61752c8633_258_0.png)

# Python 脑筋急转弯

我们极客喜欢谜题并解决它们。Python 编程语言很简单，但像所有其他语言一样，它也有其怪癖。本书通过 30 个简单的 Python 程序，利用这些怪癖作为教学机会，挑战您对 Python 的理解。这些脑筋急转弯将帮助您避免错误，发现知识盲区，并在您所做的事情上变得更出色。使用这些脑筋急转弯给您的同事留下深刻印象，或者只是为了在那些无聊的会议中消磨时间。脑筋急转弯很有趣！

Miki Tebeka
(116 页) ISBN: 9781680509007. $18.95
https://pragprog.com/book/d-pybrain

![](img/8ce8a0431205b984d8bf8f61752c8633_259_0.png)

# Pandas 脑筋急转弯

本书包含 25 个简短的程序，将挑战您对 Pandas 的理解。像任何大型项目一样，Pandas 开发者不得不做出一些设计决策，这些决策有时看起来令人惊讶。本书利用这些怪癖作为教学机会。通过理解您知识中的盲区，您将在您所做的事情上变得更出色。其中一些脑筋急转弯来自作者将 bug 发布到生产环境的经验，另一些则来自其他人犯的同样错误。脑筋急转弯和谜题很有趣，学习如何解决它们可以教您避免编程错误，甚至可能给您的同事和未来的雇主留下深刻印象。

Miki Tebeka
(110 页) ISBN: 9781680509014. $18.95
https://pragprog.com/book/d-pandas

![](img/8ce8a0431205b984d8bf8f61752c8633_259_1.png)

# Python 中的复杂网络分析

使用 networkx（一个 Python 语言模块）构建、分析和可视化网络。网络分析是一个强大的工具，您可以将其应用于各种数据集和场景。了解如何处理各种网络，包括社交网络、产品网络、时间网络、空间网络和语义网络。将几乎任何现实世界的数据转换为复杂网络——例如化妆品共同使用的推荐、模糊的对冲基金联系和在线友谊。分析和可视化网络，并根据您的分析做出商业决策。如果您是一位好奇的 Python 程序员、数据科学家，或者对自动化日常任务感兴趣的 CNA 专家，您的生产力将呈指数级增长。

![](img/8ce8a0431205b984d8bf8f61752c8633_260_0.png)

Dmitry Zinoviev
(260 页) ISBN: 9781680502695. $35.95
https://pragprog.com/book/dzcnapy

# Python 数据科学基础

通过这本为忙碌的数据科学家准备的快速参考指南，从存储在 SQL 和 NoSQL 数据库中的杂乱、非结构化数据，转变为整洁、组织良好的数据集。理解文本挖掘、机器学习和网络分析；使用 NumPy 和 Pandas 模块处理数值数据；使用统计和网络理论方法描述和分析数据；并查看数据分析的实际工作示例。这个一站式解决方案涵盖了您在 Python 中所需的基础数据科学知识。

![](img/8ce8a0431205b984d8bf8f61752c8633_260_1.png)

Dmitry Zinoviev
(224 页) ISBN: 9781680501841. $29
https://pragprog.com/book/dzpyds

## 便携式 Python 项目

探索使用功能强大的新型树莓派硬件轻松控制家居的简便方法。编写简短的 Python 脚本，这些脚本将检测家中的变化，并根据你编写的指令做出反应。使用新的附加配件来监测各种测量值，从光照强度和温度到运动检测和漏水情况。通过你自己的自定义扩展来扩展基础项目，以完美匹配你自己的家庭设置。本书中的大多数项目都可以在一小时内完成，让你有更多时间享受和调整你的自主创作。无需面包板或电子知识！

![](img/8ce8a0431205b984d8bf8f61752c8633_261_0.png)

迈克·莱利
(180 页) ISBN: 9781680508598. $45.95
https://pragprog.com/book/mrpython

## Pythonic 编程

通过遵循经过验证且有效的 Pythonic 编程技巧，让你优秀的 Python 代码变得更好。避免那些通常不被 Python 代码检查工具和格式化程序检测到的逻辑错误，例如在长列表中频繁查找数据、不恰当地使用局部和全局变量，以及错误处理用户输入。发现一些罕见的语言特性，如 rational numbers、set comprehensions、counters 和 pickling，这些特性可能会提高你的生产力。了解如何在你的 Python 代码中应用通用的编程模式，包括缓存。成为一名优于平均水平的 Python 程序员，并开发出自文档化、可维护、易于理解、运行速度快且难以破坏的程序。

![](img/8ce8a0431205b984d8bf8f61752c8633_261_1.png)

德米特里·齐诺维耶夫
(150 页) ISBN: 9781680508611. $26.95
https://pragprog.com/book/dzpythonic

## 直觉式 Python

开发者使用 Python 来驱动他们的项目，因为它强调可读性、易用性，并且可以访问一套精心维护的包和工具。该语言本身随着每个版本的发布而不断改进：用 Python 编写代码充满了可能性。但要维护一个成功的 Python 项目，你需要了解的不仅仅是语言本身。你需要工具和直觉来帮助你充分利用可用的资源。将本书作为你的指南，帮助你磨练技能，打造一个能够经受时间考验的 Python 项目。

大卫·穆勒
(140 页) ISBN: 9781680508239. $26.95
https://pragprog.com/book/dmpython

![](img/8ce8a0431205b984d8bf8f61752c8633_262_0.png)

## 实用编程，第三版

经过数万名学生的课堂检验，这本畅销编程入门书籍的新版适用于任何想要理解计算机科学的人。学习设计、算法、测试和调试。通过 Python 3.6——一种在数百万设备中使用的语言——发现编程的基础知识。编写程序来解决现实世界的问题，并掌握生产高质量代码所需的一切。本版已更新，以使用 Python 3.6 中的新语言特性。

保罗·格里斯，詹妮弗·坎贝尔，杰森·蒙托霍
(410 页) ISBN: 9781680502688. $49.95
https://pragprog.com/book/gwpy3

![](img/8ce8a0431205b984d8bf8f61752c8633_262_1.png)

## 务实书架

务实书架收录了由专业开发者为专业开发者撰写的书籍。这些书延续了著名的《务实程序员》风格，并持续获得奖项和热烈好评。随着开发变得越来越困难，务实程序员们将提供更多书籍和产品，帮助你保持领先。

## 在线访问

**本书主页**
https://pragprog.com/book/bopytest2
本书的源代码、勘误和其他资源。也欢迎给我们反馈！

**保持更新**
https://pragprog.com
加入我们的公告邮件列表（低频）或在 Twitter 上关注我们 @pragprog，获取新书、促销、优惠券、热门提示等信息。

**新书与精选**
https://pragprog.com/news
查看最新的务实动态、新书和其他产品。

## 购买本书

如果你喜欢这本电子书，也许你会想要一本纸质版的书。平装本可从你当地的独立书店以及所有销售优质书籍的地方购买。

## 联系我们

| 在线订购： | https://pragprog.com/catalog |
| 客户服务： | support@pragprog.com |
| 国际版权： | translations@pragprog.com |
| 学术用途： | academic@pragprog.com |
| 为我们撰稿： | http://write-for-us.pragprog.com |
| 或致电： | +1 800-699-7764 |