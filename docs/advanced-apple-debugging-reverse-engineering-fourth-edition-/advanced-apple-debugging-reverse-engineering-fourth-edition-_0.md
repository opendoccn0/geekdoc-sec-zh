
![](img/cover-image.png)

# 高级 Apple 调试与逆向工程

作者：Walter Tyree

基于 Derek Selander 的材料

版权所有 ©2023 Kodeco Inc.

## 权利声明

保留所有权利。未经版权所有者事先书面许可，不得以任何方式复制或分发本书或相应材料（如文本、图像或源代码）的任何部分。

## 免责声明

本书及所有相应材料（如源代码）均按“原样”提供，不附带任何明示或暗示的保证，包括但不限于对适销性、特定用途适用性和不侵权的保证。在任何情况下，作者或版权所有者均不对任何索赔、损害或其他责任负责，无论是在诉讼、合同、侵权或其他情况下，因软件或与软件相关的其他交易而引起、产生或与之相关。

## 商标

本书中出现的所有商标和注册商标均为其各自所有者的财产。

# 开始之前

本节将告诉你在开始之前需要了解的一些事项，例如硬件和软件要求、本书项目文件的获取位置等。

# 你需要什么

要跟随本书中的教程操作，你需要以下条件：

*   一台运行 `macOS Ventura` (13.3) 或更高版本的 Mac。更早的版本可能有效，但未经测试。

*   `Xcode 14.3` 或更高版本。`Xcode` 中捆绑了最新且功能最强大的 `LLDB` 调试器，你将在本书中广泛使用它。在撰写本文时，`Xcode` 捆绑的 `LLDB` 版本为 `lldb-1403.0.17.64`。

*   `Python 3`。`LLDB` 使用 `Python 3.9.6` 来运行其 Python 脚本。不幸的是，Python 不再随 macOS 自动提供。要*获取 Python*，请参阅*附录 B：获取 Python*了解下载说明。你可以通过在 `Terminal` 中输入 `python --version` 来验证是否安装了正确的版本。

*   一台运行 iOS 16 或更高版本的 64 位 iOS 设备，以及付费的 iOS 开发计划会员资格 *[可选]*。对于本书的大多数章节，你可以在模拟器中运行任何 iOS 程序。然而，使用 64 位 iOS 设备来测试本书中散布的某些想法或建议，将使你从本书中获得更多收益。

一旦你具备了这些条件，你将能够跟随本书中几乎每一章的内容进行操作。对于某些部分，你需要禁用*无根*安全功能才能使用某些工具（即 `DTrace`）。这将在第 1 章中讨论。

# 本书源代码与论坛

## 从哪里下载本书材料

本书的材料可以从 GitHub 书籍材料仓库克隆或下载：

*   [`github.com/kodecocodes/dbg-materials/tree/editions/4.0`](https://github.com/kodecocodes/dbg-materials/tree/editions/4.0)

## 论坛

我们还为本书在 [`forums.kodeco.com/c/books/advanced-apple-debugging`](https://forums.kodeco.com/c/books/advanced-apple-debugging) 设置了一个官方论坛。这是询问本书相关问题或提交你可能发现的任何错误的好地方。

# 献词

“献给 Nina、Carter、Icarus、Kitty 和 Mattie，即使在我自己都不相信的时候，他们也相信我能做到。”

— *Walter Tyree*

## 关于作者

![](img/img1.png)

*Walter Tyree* 在手抄纸质杂志代码的时代就开始调试了。当他不忙于本书的工作时，他经营着一家极小的技术咨询公司。他编写软件，同时也通过演讲和撰写文章帮助他人学习如何编写软件。工作之余，他喜欢编织、烤面包、和狗狗玩耍，以及和妻子跳舞。你可以在他的公司网站 [`www.tyreeapps.com`](https://www.tyreeapps.com) 找到他。

## 关于编辑

![](img/img2.jpg)

*Emily Wydeven* 是一位热衷于寻找拼写和语法错误的“寻宝者”。她在科技行业拥有广泛的工作经验，还编辑过各种各样的项目，如城市休闲指南、大学学习材料和企业收购提案。她对技术、猫咪、医学史和漫画书（以及许多其他事物）都充满热情。虽然她最喜欢的漫画角色是死侍和松鼠女，但 Emily 最认同的角色是南希·怀特黑德。

![](img/img3.jpg)

*Matt Galloway* 是一位追求卓越的软件工程师。当 iOS 编程刚兴起时，他偶然涉足其中，从此便一发不可收拾。不写代码的时候，他喜欢自己酿造啤酒。

![](img/img4.png)

*Darren Ferguson* 是本书的终审编辑。他是一位软件开发人员，对移动开发充满热情，目前就职于华盛顿特区都会区北弗吉尼亚州的一家领先系统集成提供商。不写代码的时候，你可以看到他和妻子、女儿一起享受生活，尽可能多地去旅行。

# 致谢

我们要感谢许多人的帮助，使这一切成为可能：

*   *Derek Selander:* 感谢他对本书前几版所做的大量工作。

*   *我们的家人:* 感谢在这段疯狂的时间里包容我们，我们夜以继日地工作，只为让本书准备好出版！

*   *Apple 的所有人:* 感谢他们开发了一个了不起的平台，不断激励我们提升自己的水平和技能，并使许多开发者能够以自己热爱的事情谋生！

*   *最重要的是，kodeco.com 的读者们——尤其是你！* 非常感谢你阅读我们的网站和本书。你持续的阅读和支持是这一切得以实现的基础！

# 引言

调试的名声相当不好。我的意思是，如果开发者对程序有完全的理解，就不会有任何 bug，他们一开始就不需要调试，对吧？

*别这么想*。

你的软件中总会存在 bug——任何软件都是如此。无论你的产品经理施加多少测试覆盖率，都无法解决这个问题。事实上，将调试*仅仅*视为修复损坏东西的过程，实际上是一种有害的思维方式，会在心理上阻碍你的分析能力。

相反，你应该将调试视为*一个更好地理解程序的过程*。这是一个微妙的区别，但如果你真正相信它，之前任何调试的苦差事都会烟消云散。

同样的负面含义也适用于逆向工程软件。你可能会想到戴着面具的黑客窃取银行账户和信用卡的画面，但对于本书而言，逆向工程实际上就是没有源代码的调试——这反过来又能帮助你更好地理解程序或系统。

逆向工程本身并没有错。事实上，如果调试是一个游戏，那么逆向工程只是在“困难”模式下进行调试——如果你玩这个游戏有一段时间了，这其实是一个相当有趣的模式。:]

在本书中，你将意识到调试是一个令人愉快的过程，能帮助你更好地理解软件。你不仅将学会更快地找到 bug，还将学习其他开发者如何解决与你类似的问题。你还将学习如何创建自定义、强大的调试脚本，这些脚本将帮助你快速找到任何引起你兴趣的问题的答案，无论是在你的代码中——还是在别人的代码中。

## 本书适合谁

调试代码的艺术真的应该被每个开发者学习。然而，你们中的一些人将从本书中获得更多收益。本书是为以下人群编写的：

*   希望使用 `LLDB` 提高调试能力的开发者

*   希望使用 `LLDB` 构建复杂调试命令的开发者




*   希望深入了解 Swift 和 Objective-C 内部机制的开发者
*   对通过逆向工程能对自己的程序做些什么感兴趣的开发者
*   对现代、主动的逆向工程策略感兴趣的开发者
*   希望能自信地找到关于计算机或软件问题的答案的开发者

本书面向中级到高级开发者，旨在帮助他们将调试和代码探索能力提升到新的水平。

## 自定义 LLDB 脚本仓库

最后，你可以在这里找到一个有趣的 LLDB Python 脚本仓库：

[`github.com/DerekSelander/LLDB`](https://github.com/DerekSelander/LLDB)

这些脚本将有助于你的调试/逆向工程会话，并为编写你自己的 LLDB 脚本提供新颖的思路。

# 第一部分：LLDB 命令入门

本节将涵盖使用 Apple 的软件调试器 LLDB 的基础知识。你将探索一个名为 *Signals* 的应用程序，这是一个 Objective-C/Swift 应用程序，展示了如何在应用程序中处理 Unix 信号。你将学习一些查找和创建 Swift 语法风格断点以及 Objective-C 风格断点的策略。在本节结束时，你将能够使用调试器执行调试所需的大部分基本任务，并创建自己的简单自定义命令。

# 第 1 章：入门

在本章中，你将熟悉 LLDB 并研究内省和调试程序的过程。你将从内省一个你甚至没有编写的程序开始！

你将快速浏览一个使用 LLDB 的调试会话，并发现你可以对一个你完全没有源代码的程序进行的惊人更改。本章主要侧重于实践而非学习，因此许多概念和对某些 LLDB 功能的深入探讨将在后面的章节中重新介绍并加以解释。

让我们开始吧。

## 绕过系统完整性保护 (SIP)

在开始使用 LLDB 之前，你需要了解 Apple 引入的一个用于阻止恶意软件的功能。不幸的是，这个功能 *也* 阻止了你使用 LLDB 和其他工具（如 DTrace）进行内省和调试的尝试。不过别担心，因为 Apple 为那些知道自己在做什么的人提供了一种关闭此功能的方法——而你将成为这些知道自己在做什么的人之一！

阻止你内省和调试尝试的功能是 *系统完整性保护 (SIP)*，也称为 *rootless*。此系统限制了程序可以执行的操作——即使它们具有 root 权限——以阻止恶意软件将自身植入系统深处。

尽管 SIP 在安全性方面是一个重大进步，但它也带来了一些麻烦，因为它使程序更难调试。具体来说，它阻止其他进程将调试器附加到 Apple 签名的程序上。

由于本书不仅涉及调试你自己的应用程序，还涉及调试你感兴趣的任何应用程序，因此在学习调试时移除此功能非常重要，这样你就可以检查你选择的任何应用程序。

如果你当前启用了 SIP，你将无法附加到计算机上的大多数程序。

例如，尝试将 LLDB 附加到 `Finder` 应用程序。

打开一个终端窗口并查找 Finder 进程，如下所示：

```
lldb -n Finder
```

你将注意到以下错误：

```
error: attach failed: attach failed (Not allowed to attach to process.  Look in the console messages (Console.app), near the debugserver entries, when the attach failed.  The subsystem that denied the attach permission will likely have logged an informative message about why it was denied.)
```

*注意*：附加到进程的方法有很多，LLDB 成功附加时也有特定的配置。你将在第 3 章“使用 LLDB 附加”中了解所有关于附加到进程的知识。

### 禁用系统完整性保护

*注意*：遵循本书更安全的方法是使用 *VMWare* 或 *VirtualBox* 创建一个专用虚拟机，并按照下面详述的步骤在该虚拟机上禁用 SIP。根据你的计算机硬件（和网速！），下载和设置 macOS 虚拟机可能需要大约一个小时。请从 Google 获取最新的虚拟机安装说明，因为 macOS 版本和虚拟机软件将有不同的安装步骤。

在 WWDC 2022 上，Apple 更新了他们自己的虚拟化技术以支持 macOS 虚拟机。如果你运行的是 Apple Silicon 计算机，请查看 Session 10002 “创建 macOS 或 Linux 虚拟机”（[`developer.apple.com/videos/play/wwdc2022/10002/`](https://developer.apple.com/videos/play/wwdc2022/10002/)），该会议解释了这项技术，甚至提供了一个演示项目，你可以创建一个虚拟机与本书一起使用。如果你确实使用了 Apple 的演示代码，可以通过将 `.startUpFromMacOSRecovery` 选项设置为 `true` 并将其添加到 *AppDelegate* 中的 `virtualMachine.start` 命令来以恢复模式启动虚拟机。你对演示代码的更改将如下所示：

```
let options = VZMacOSVirtualMachineStartOptions()
options.startUpFromMacOSRecovery = true
virtualMachine.start(options: options, completionHandler:
```

如果你选择在没有虚拟机的情况下在计算机上禁用 SIP，最好在完成该特定章节后重新启用 SIP。幸运的是，本书中只有少数几章需要禁用 SIP！

要禁用 SIP，请执行以下步骤：

1.  重新启动你的 macOS 机器。

2.  当屏幕变为空白时，按住 *Command-R* 直到出现 Apple 启动标志（适用于 x86 Mac），或者按住电源按钮直到出现 Apple 启动标志（适用于 Apple Silicon Mac）。这会将你的计算机置于 *恢复模式*。

3.  现在，从顶部找到 *实用工具* 菜单，然后选择 *终端*。

4.  在终端窗口打开的情况下，输入：

```
csrutil disable && reboot
```

5.  如果 `csrutil disable` 命令成功，你的计算机将在禁用 SIP 的情况下重新启动。

*注意*：Apple 提供了文档（[`support.apple.com/guide/mac-help/intro-to-macos-recovery-mchl46d531d6/mac`](https://support.apple.com/guide/mac-help/intro-to-macos-recovery-mchl46d531d6/mac)），说明如何在不同的 Mac 型号上进入恢复模式。如果按照上述说明无法进入恢复模式，请查看文档。

你可以通过在计算机启动后在终端中输入以下命令来查询其状态，以验证是否已成功禁用 SIP：

```
csrutil status
```

你应该看到以下内容：

```
System Integrity Protection status: disabled.
```

现在 SIP 已禁用，请执行与之前相同的“附加到 Finder” LLDB 命令。

```
lldb -n Finder
```

你的计算机将要求输入密码，然后 LLDB 应该会附加到当前的 Finder 进程。成功附加的输出应如下所示：

![](img/img5.png)

验证附加成功后，通过关闭终端窗口或在 LLDB 控制台中输入 `quit` 并确认来分离 LLDB。

## 将 LLDB 附加到 Notes 应用程序

既然你已经禁用了 SIP，你就可以将 LLDB 附加到 macOS 机器上的任何进程（可能会有一些障碍，例如 `ptrace` 系统调用，但我们稍后会讲到）。你将首先研究一个保证安装在你计算机上的应用程序——Notes！

打开一个新的终端窗口。接下来，通过按 *Command-Shift-I* 显示检查器弹出窗口来编辑终端选项卡的标题。将 *选项卡标题* 编辑为 *LLDB*。

![](img/img6.png)

接下来，如果 Notes 正在运行，请在 Mac 上关闭它。你不希望有多个 Notes 实例运行，这会让人困惑。

在终端中，输入以下内容：

```
$ lldb
```




这将启动 LLDB！按下 `Command-T` 创建一个新的终端标签页。使用 `Command-Shift-I` 编辑新标签页的标题，并将其命名为 `stderr` 或其他有趣的名字。这个标签页将包含 Notes.app 在运行时通常发送到系统日志的所有输出。它还将包含你在调试会话中打印的任何输出。

确保你仍在新的终端标签页中，然后输入命令获取其地址：

```
$ tty
```

终端应该会返回该标签页的地址。它看起来应该类似于下面这样：

```
/dev/ttys001
```

如果你的地址不同，请不要担心；这是这个特定终端实例的地址。

为了说明你将如何使用 `stderr` 标签页，创建*另一个*标签页并在其中输入此命令：

```
$ echo "hello debugger" 1>/dev/ttys001
```

如果地址与示例中的不同，请务必使用你从 `tty` 命令获取的地址。现在切换回 `stderr` 标签页。`hello debugger` 这几个字应该已经出现了。你将使用同样的技巧将 Notes 的 stderr 输出管道传输到这个标签页。

最后，关闭未命名的第三个标签页，返回 LLDB 标签页。

总结一下，你现在应该打开了两个终端标签页：

*   一个名为“LLDB”的标签页，其中包含一个正在运行的 LLDB 实例

*   一个名为“stderr”的标签页，其中包含你刚刚执行的 `tty` 命令

然后，在 LLDB 终端标签页中输入以下内容：

```
(lldb) file /System/Applications/Notes.app
```

这将把可执行目标设置为 Notes。

现在从 LLDB 启动 Notes 进程，再次将 `/dev/ttys027` 替换为你的 Notes stderr 标签页的 `tty` 地址：

```
(lldb) process launch -e /dev/ttys027 --
```

启动参数 `e` 指定了 `stderr` 的位置。常见的日志记录功能，例如 Objective-C 的 `NSLog` 或 Swift 的 `print` 函数，会输出到 stderr——是的，不是 stdout！你稍后会将你自己的日志打印到 stderr。

Notes 将在片刻后启动。切换到 Notes 并确保你正在查看一个全新的、空白的笔记。你将使用调试器进行更改，如果你破坏了那个很棒的巧克力曲奇食谱笔记或其他重要笔记，那就太可惜了。

![](img/img7.png)

你现在有了一个新笔记。安排窗口，以便你可以同时看到终端和 Notes。

*注意*：你可能会注意到 stderr 终端窗口上有一些输出——好吧，很多输出 :]。这是由于 Notes 的作者通过 `NSLog` 或其他 stderr 控制台打印函数记录的内容所致。

### “Swift” 变化的格局

苹果在自己的软件中采用 Swift 一直很谨慎。然而，自该语言诞生以来，苹果一直在逐步增加 Swift 的使用。采用仍然很谨慎，考虑到该语言仍在发展并需要进一步的实战检验，这是可以理解的。

Swift 在苹果自身应用程序中的采用范围从 iOS 模拟器甚至 Xcode 到 Notes 应用程序！

Notes 有几百个 Swift 函数，并引用了大约三十个 Swift 库。

*注意*：你如何自己验证这些信息？这些信息是使用 `nm` 和 `otool` 的组合以及附录 C “有用的 Python 脚本”中找到的辅助 LLDB 脚本获得的，这些脚本对所有人都是免费的。安装说明在仓库的 README 中。当遇到通过这些 LLDB 脚本可以显著简化的情况时，我将在本书中引用此仓库。

获取此信息的可怕命令如下。如果你希望执行此命令，你需要安装上面注释中提到的仓库。

```
(lldb) sys echo "$(dclass -t swift)" | grep -v _ | grep "\." | cut -d. -f1 | uniq | wc -l
```

分解这个命令，`dclass -t swift` 命令是一个自定义 LLDB 命令，它转储进程中所有已知的 Swift 类。`sys` 命令允许你像在终端中一样执行命令，但 `$()` 中的任何内容都会首先通过 LLDB 进行求值。然后，就是处理 `dclass` 命令给出的所有 Swift 类的输出。

Swift 类命名通常具有 `ModuleName.ClassName` 的形式，其中模块是实现该类的框架。命令的其余部分执行以下操作：

*   `grep -v _`：排除任何包含下划线的 Swift 名称，这是 Swift 标准 The request was rejected because it was considered high risk


*注意*：输出结果会因你点击的位置和使用的 Notes 版本不同而有所差异。它可能返回一个 Notes 专有的私有类，也可能返回一个属于 Cocoa 的公共类。

在 LLDB 中，输入以下命令以恢复程序执行：

```
(lldb) continue
```

程序不会继续执行，而是很可能再次命中 `hitTest:` 的另一个断点并暂停。这是因为 `hitTest:` 方法会递归地为被点击的父视图中包含的所有子视图调用此方法。你可以检查这个断点的内容，但这很快会变得乏味，因为构成 Notes 界面的视图实在太多了。

*注意*：Apple 使用一种他们称为“响应者链”的模式。由于 UI 由层层嵌套的视图组成，每个视图都有机会响应点击事件，然后将点击传递给下一个视图，直到到达根窗口。这也是为什么在视图代码中调用 `super` 如此重要的另一个原因。

### 自动化 hitTest:

点击视图、暂停、`po` 出 `arg1` 寄存器然后继续执行的过程很快就会变得令人厌倦。如果你创建一个断点来自动化所有这些操作会怎样？

有几种方法可以实现，但也许最简洁的方法是声明一个具有所有你想要特性的新断点。这难道不酷吗？:]

使用以下命令删除之前的断点：

```
(lldb) breakpoint delete
```

LLDB 会询问你是否确定要删除所有断点，按回车键或输入 'Y' 然后按回车键确认。

现在，使用以下命令创建一个新断点：

```
(lldb) breakpoint set -n  "-[NSView hitTest:]" -C "po $arg1" -G1
```

这个命令的要点是：在 `-[NSView hitTest:]` 上创建一个断点，让它执行 "`po $arg1`" 命令，然后在执行命令后自动继续。你将在后面的章节中了解更多关于这些选项的信息。

使用 `c` 或 `continue` 命令恢复执行：

```
(lldb) continue
```

现在，在 Notes 中任意位置点击，并查看 LLDB 控制台中的输出。你会看到许多许多 `NSView` 被调用，以检查它们是否应该接收鼠标点击！

### 为重要内容过滤断点

由于构成 Notes 的 `NSView` 如此之多，你需要一种方法来过滤掉一些无关信息，只在与你正在查找的内容相关的 `NSView` 上停止。这是一个调试频繁调用方法的例子，你希望找到一个独特的案例来帮助定位你真正要找的东西。

由于 Notes 主要用于保存文本，它有很多处理文本的视图。有些是公共的，有些是私有的，比如 `ICMacTextView`。

假设你只想在点击 `ICMacTextView` 实例时中断。你可以通过使用*断点条件*来修改现有断点，使其仅在点击 `ICMacTextView` 时停止。

假设你仍然设置了 `-[NSView hitTest:]` 断点，并且它是你 LLDB 会话中唯一活动的断点，你可以使用以下 LLDB 命令修改该断点：

```
(lldb) breakpoint modify -c '(BOOL)[NSStringFromClass((id)[$arg1 class]) containsString:@"ICMacTextView"]' -G0
```

此命令修改调试会话中的所有现有断点，并创建一个条件，该条件在每次 `-[NSView hitTest:]` 触发时都会被求值。如果条件求值为真，则执行将在调试器中暂停。此条件检查 `NSView` 实例是否为 `ICMacTextView` 类型。最后的 `-G0` 表示修改断点，使其在操作执行后不自动恢复执行。

在修改上述断点后，在 LLDB 中使用 `c` 或 `continue` 命令恢复 Notes 的执行。现在点击 Notes 中的主笔记区域，即你输入文本的地方。LLDB 应该会在 `hitTest:` 处停止。打印出调用此方法的类的实例：

```
(lldb) po $rdi
```

你的输出应类似于以下内容：

```
<ICMacTextView: 0x1010cf200>
  Frame = {{0.00, 0.00}, {505.00, 604.00}}, Bounds = {{0.00, 0.00} {505.00, 604.00}}
  Horizontally resizable: NO, Vertically resizable: YES
  MinSize = {505.00, 604.00}, MaxSize = {731.00, 10000000.00}
```

这打印出了对象的*描述*。你会注意到其中有一个指针引用。那是这个 `ICMacTextView` 在内存中的位置。在 LLDB 中输入以下内容：

```
(lldb) p/x $arg1
```

你会得到类似以下的结果：

```
(unsigned long) $3 = 0x0000000110a42600
```

由于 `arg1` 指向一个有效的 Objective-C `NSObject` 子类（用 Swift 编写），你也可以通过 `po` 这个地址而不是寄存器来获取相同的信息。

在 LLDB 中输入以下内容，确保将地址替换为你自己的地址：

```
(lldb) po 0x0000000110a42600
```

你会得到与之前相同的输出。

你可能怀疑 `arg1` 寄存器指向的这个引用是否真的指向显示你代码的 `NSView`。你可以通过在 LLDB 中输入以下内容轻松验证这一点：

```
(lldb) po [$rdi setHidden:!(BOOL)[$rdi isHidden]]; [CATransaction flush]
```

*注意*：这个命令有点长，对吧？在第 10 章：“正则表达式命令”中，你将学习如何构建便捷的快捷方式，这样你就无需输入这些冗长的 LLDB 命令。如果你选择安装前面提到的 LLDB 仓库，有一个方便的命令可以执行上述操作，即 `tv` 命令，或“切换视图”。

假设 `arg1` 指向正确的引用，你的笔记编辑器视图将会消失！

![](img/img9.png)

你可以通过反复按 `Enter` 键来切换此视图的显示和隐藏。LLDB 将自动执行上一个命令。

![](img/img10.png)

由于这是 `NSView` 的子类，`NSView` 的所有方法都适用。例如，`string` 命令可以通过 LLDB 查询你的源代码内容。输入以下内容：

```
(lldb) po [$arg1 string]
```

这将转储出你的笔记编辑器的内容。很酷吧！

请始终记住，你在开发周期中使用的任何 API 都可以在 LLDB 中使用。如果你足够疯狂，你甚至可以通过执行 LLDB 命令来创建一个完整的应用程序！

当你厌倦了在这个实例上使用 `NSView` API 时，记下 `arg1` 引用的地址（将其复制到剪贴板或添加到便笺应用）。你稍后会再次引用它。

或者，你注意到 `p/x $arg1` 命令输出中十六进制值前面的内容了吗？在我的输出中，我得到了 `$3`，这意味着你可以使用 `$3` 作为你刚刚获取的指针值的引用。当 `arg1` 寄存器指向其他内容而你仍然想稍后引用这个 `NSView` 时，这非常有用。

### Swift 与 Objective-C 调试

等等——我们在一个 Swift 类上使用 Objective-C？没错！你会发现一个 Swift 类在底层*大部分*都是 Objective-C（然而 Swift 结构体则不然）。你将通过使用 Swift 在 LLDB 中修改笔记内容来确认这一点！

首先，在 Swift 调试上下文中导入以下模块：

```
(lldb) ex -l swift -- import Foundation
(lldb) ex -l swift -- import AppKit
```

`ex` 命令（`expression` 的缩写）允许你评估代码，是你 `p`/`po` LLDB 命令的基础。`-l swift` 告诉 LLDB 将你的命令解释为 Swift 代码。你刚刚导入了头文件，以便通过 Swift 调用这两个模块中的适当方法。这些是大型模块，因此如果 LLDB 需要几秒钟来加载每个模块，请不要惊慌。你将在接下来的两个命令中需要它们。

输入以下内容，将 `0x0110a42600` 替换为你最近复制到剪贴板的 `NSView` 子类的内存地址：

```
(lldb) ex -l swift -o -- unsafeBitCast(0x0110a42600, to: NSView.self)
```



此命令会打印出 `ICMacTextView` 实例——但这次是使用 Swift！

现在，通过 LLDB 向你的笔记添加一些文本：

```
(lldb) ex -l swift -o -- unsafeBitCast(0x0110a42600, to: NSView.self).insertText("Yay! Swift!")
```

你不会立即看到任何变化，因为 LLDB 已经暂停了你的应用。使用 `c` 或 `continue` 命令几次让它出现。根据你在 Xcode 控制台中的光标位置，你会看到新的字符串 "Yay! Swift!" 被添加到你的源代码中。

当调试器突然停止，或在 Objective-C 代码上停止时，LLDB 在调试时会默认使用 Objective-C 上下文。这意味着你执行的 `po` 将期望 Objective-C 语法，除非你像上面那样强制 LLDB 使用不同的语言。虽然可以更改这一点，但本书更倾向于使用 Objective-C，因为 Swift REPL 在错误检查方面可能很苛刻，执行命令时编译时间较慢，通常 bug 更多，并且会阻止你执行 Swift LLDB 上下文不知道的方法。

所有这些最终都会消失，但我们必须耐心等待。

## 关键点

*   `SIP` 是 Apple 的一项技术，用于防止进程意外附加到其他进程。

*   你只能在 Mac 处于恢复模式时启用/禁用 `SIP`。

*   只要你有权限，LLDB 可以附加到 Mac 上的任何进程。

*   附录 C “实用的 Python 脚本” 包含了你在学习本书过程中会用到的许多脚本。

*   当应用命中断点时，它会被暂停。在 LLDB 中使用 `c` 或 `continue` 命令重新启动它。

*   LLDB 使用 `arg1` 作为虚拟地址，表示受断点影响的代码的地址。

## 接下来该怎么做？

这是一个广度优先、旋风式的 LLDB 使用介绍，以及如何附加到一个没有任何源代码可供参考的进程。本章略过了很多细节，但目标是让你直接进入调试/逆向工程过程。

对一些人来说，这第一章可能显得有点吓人，但从这里开始，我们会放慢速度，详细描述方法。还有很多章节等着你深入了解细节！

继续阅读，学习第 1 节剩余部分的基础知识。调试愉快！

如果你禁用了 `SIP`，可以按照本章开头的步骤，在恢复模式下执行 `csrutil enable` 命令来启用它。在你的常规计算机上保持 `SIP` 禁用状态是危险的。

# 第 2 章：概述与获取帮助

LLDB 是一个强大的调试器，包含在名为 LLVM 项目（[`llvm.org`](https://llvm.org)）的一套编译器工具和技术中。LLDB 是一个开源项目，因此如果你愿意，可以编译并运行自己的版本。LLDB 支持多个平台（如 Linux、Windows、NetBSD），但其主要用户是使用 Apple 平台（如 iOS 和 macOS）的工程师。因此，本书主要面向 Apple 开发。

为 Apple 平台构建的开发者可能很少需要从源代码构建 LLDB，而是选择使用 `Xcode` 中预编译的 LLDB 版本，位于 `Xcode.app/Contents/Developer/usr/bin/lldb`。Xcode 附带的 LLDB 版本不断变化，并且与公共 LLVM 版本无关。输入 `lldb --version` 会给你一个 Apple 内部的版本。然而，[`en.wikipedia.org/wiki/Xcode`](https://en.wikipedia.org/wiki/Xcode) 有一个表格，映射了 Xcode 版本与相关 LLVM 工具链版本的对应关系。在撰写本文时，Apple 在 Xcode 14.3 中提供了 LLVM 15。Xcode 的 LLVM 工具链版本通常比 LLVM 项目直接发布的版本稍旧。这对于追踪 bug 或预期功能可能很有用。

*注意*：当指代程序可执行文件时，`lldb` 是小写的。而当指代作为 LLVM 系统的 LLDB 时，则使用大写。

## 通过 Xcode 构建 LLDB

本书的任何章节都*不要求*你构建 LLDB。但是，我不能在不提供源代码说明和构建方法的情况下给你一本关于 LLDB 的书，特别是对于那些感兴趣的人。如果这不感兴趣，请随时跳过本节。

如果编译 LLDB 有兴趣，你需要几个工具以及计算机上大约 50GB 的可用空间。构建 LLDB 需要的第一个工具是 `CMake`。`CMake` 是一个用于生成构建指令的程序，其他工具可以使用这些指令来实际构建项目。也就是说，如果你想使用命令行和 GNU Makefile 进行构建，你可以告诉 `CMake` 这样做。或者，如果你像我一样想使用 Xcode 进行构建，你可以告诉 `CMake` 生成一个 `xcodeproj` 文件。构建 LLVM 组件的“首选”方式是使用 `CMake` 和 `Ninja`。`Ninja` 是一个轻量级的构建系统，旨在提高速度。但是，面对像 LLVM 这样复杂的代码库，最好使用你最熟悉的工具，因此你将使用 Xcode，代价是构建时间稍慢。

通过 [`brew.sh`](https://brew.sh) 或 [`cmake.org`](https://cmake.org) 安装 `CMake`。如果你已经设置了 `brew`，只需执行以下命令即可：

```
brew install cmake
```

除了 `CMake`，你还需要 `clang` 编译器，我期望你通过 Xcode 13 或更高版本拥有它。

之后，你就可以开始了。切换到你想安装 LLVM 的目录：

```
cd code
```

克隆 LLVM 仓库：

```
git clone --depth 1 --branch "release/13.x" https://github.com/llvm/llvm-project.git
cd llvm-project
```

你指定了 `--depth` 为 1，因为 LLVM 是一个巨大的仓库。这个 `--depth` 标志限制了下载的提交历史并加快了克隆速度（如果你的网速不错，可以跳过 `--depth 1` 选项）。你正在检出 `release/13.x` 分支，当你阅读本文时，这很可能是当前的 LLVM 版本。

克隆完成后，创建一个构建目录，`cd` 进入该构建目录并运行 `CMake`：

```
mkdir build-lldb-xcode
cd build-lldb-xcode
cmake -G Xcode -DLLVM_ENABLE_PROJECTS="clang;lldb;libcxx" -DLLVM_BUILD_RUNTIME=Off -DLLVM_INCLUDE_TESTS=Off  -DCMAKE_BUILD_TYPE=RelWithDebInfo -DLLVM_INCLUDE_EXAMPLES=Off ../llvm
```

`CMake` 命令通过 `-G Xcode` 参数被指示为 Xcode 项目进行构建。任何以 `-D` 开头的参数都是传递给构建系统的参数。`CMake` 使用这些参数和一个名为 `CMakeLists.txt` 的文件来决定做什么。使用上述参数，你是在告诉构建系统你想要构建 `clang`、LLDB 和 C++ 标准库（`libcxx`）。LLDB 依赖于 `clang`，而 `clang` 又依赖于 `libcxx` 库。

在我的计算机上，`CMake` 命令花了 4 分钟运行。完成后，会在 `build-lldb` 目录中生成一个 `LLVM.xcodeproj`。

如果你列出所有 Xcode 构建目标，输出可能会让你警铃大作。

```
xcodebuild -list | wc -l
1281
```

`LLVM.xcodeproj` 是一个巨大的项目，它将包含 `lldb`、`clang` 和 C++（由之前传递给 `CMake` 的 `LLVM_ENABLE_PROJECTS` 参数决定）的所有可执行文件。

现在你已经设置了基础设施，编译 `lldb`：

```
xcodebuild -scheme lldb
```

在我的 2020 M1 Macbook Air 上运行上述命令大约需要 25 分钟；你的耗时可能会因 CPU 数量和 RAM 而异。构建 LLDB 创建的编译产物占用约 24GB 空间。同样，你的磁盘使用量会因构建类型、你构建的提交以及你选择的 `CMake` 选项而异。

如果一切顺利，那么一个新的 `lldb` 可执行文件将位于 `./lldb-build/Debug/bin/lldb`。

### 通过 Ninja 构建 LLDB

如果你有更偏向 C++ 的背景，或者你讨厌 Xcode，你也可以使用 `Ninja` 构建 LLDB 项目。如果你更喜欢使用 Visual Studio Code 或 CLion 作为 IDE，这是理想的选择。



该过程与上述基本相同。确保已安装 CMake 并克隆 LLVM 的相关版本/提交。如果需要，安装 Ninja：

```
brew install ninja
```

为 Ninja 构建创建一个专用的构建目录，并使用 CMake 生成 Ninja 项目。

```
mkdir build-lldb-ninja
cd build-lldb-ninja
cmake -G Ninja -DLLVM_ENABLE_PROJECTS="clang;lldb;libcxx" -DLLVM_BUILD_RUNTIME=Off -DLLVM_INCLUDE_TESTS=Off  -DCMAKE_BUILD_TYPE=RelWithDebInfo -DLLVM_INCLUDE_EXAMPLES=Off ../llvm
```

你可以使用 `ninja -t targets` 来显示所有可构建的项目。

使用以下命令构建 `lldb` 可执行文件：

```
ninja lldb
```

*注意*：在对 LLDB 的源代码进行重大修改时，需要对 CMake 及其 `CMakeLists.txt` 结构有深入的了解。CMake 不在本书的讨论范围内，但建议感兴趣的读者在深入研究 LLVM 复杂的 CMake 结构之前，先通过搜索引擎查找并实践一些简单的示例。

### LLDB 的设计

为了创建一个功能齐全的调试器，LLDB 被分解为几个组件。首先是 `lldb` 可执行文件，它负责协调一切。

与 `lldb` 可执行文件配套的是一个“特殊”的框架。如果你曾经尝试在 lldb 中通过 `(lldb) po something_here` 执行命令，其中可能隐藏着一些*可能*需要发生的复杂过程。像 Swift 这样的编译型语言*需要被编译*。因此，LLDB 需要一个编译器来动态解析你的表达式，即时编译它，然后将结果返回到 lldb 的输出。为了实现这一点，LLDB 在一个框架内使用了一个“精简版”的 clang 编译器。如果你安装了 Xcode，可以在 `Xcode.app/Contents/SharedFrameworks/LLDB.framework` 找到这个框架。

这个框架提供了本书第四部分讨论的第三方消费者 API。这些 API 被称为 *Script Bridging* 代码，是一系列强大的 C++ API，多年来保持相对稳定。由于并非每个人都喜欢 C++，LLDB 使用 SWIG（一种语言转换器）为 C++ Script Bridging API 生成 Python 包装器。就像 Swift Playground 一样，使用 Python Script Bridging 包装器是快速尝试实时程序、学习和创建 LLDB 高级命令的首选方式。本书主要通过 Python 接口关注这些 API，但如果执行速度至关重要，你总是可以回退到 C++。

最后，一个名为 `debugserver`（有时也称为 `lldb-server`）的“控制进程”负责操作被调试的进程。`debugserver` 充当一个无脑但强大的助手，而 `lldb` 充当大脑，通过 Unix 端口将其意愿传达给 `debugserver`。

#### LLDB 的设计 + 远程 Apple 设备

上述描述在调试自己计算机上的进程时是没问题的，但在远程主机上呢？调试在 iPhone 或 iPad 上运行的 iOS 应用程序呢？

为了实现这一点，一个 `DeveloperDiskImage.dmg` 挂载文件（位于 `Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/DeviceSupport/`）会被加载到 iOS 设备上。这个 DMG 包含一个 `debugserver` 以及多个调试可执行文件和框架。但即使你的机器上有 `lldb`，远程 iOS 设备上有 `debugserver`，仍然需要一种方式来启动两个设备之间的通信桥梁。这就是 `/usr/libexec/lockdown`（在 iOS 设备上找到）发挥作用的地方。这个守护进程是通过 iOS 设备的 lightning/USB 电缆连接与软件请求进行通信的守门人。像 Xcode 这样的工具会向设备发起特定“服务”的请求。如果 `lockdownd` 接受该请求，它将执行所需的设置。对于调试的情况，`lockdownd` 会将端口转发给 `debugserver`，并在计算机上的 `lldb` 和远程主机上的 `debugserver` 之间建立桥梁。

Xcode 使用一个名为 `MobileDevice` 的私有框架来促进 Xcode 和 `lockdownd` 之间的通信。这个框架已经被许多人彻底逆向工程，感兴趣的读者应该查看以下网址：

*   [`github.com/ios-control/ios-deploy`](https://github.com/ios-control/ios-deploy)，从命令行安装和调试 iOS 应用程序。

*   [`libimobiledevice.org`](https://libimobiledevice.org)，MobileDevice 框架的完整重新实现。

*   [`bit.ly/46BRXzM`](http://bit.ly/46BRXzM)，在 Github 上搜索常用 MobileDevice “连接”符号引用的用法。

现在你已经对 LLDB 项目有了概览，以及 lldb 如何与其他组件交互，是时候看看当你需要帮助时如何获取帮助了。

如果你有更偏 C++ 的背景，或者你不喜欢 Xcode，你也可以使用 Ninja 构建 LLDB 项目。如果你更喜欢使用 Visual Studio Code 或 CLion 作为你的 IDE，这是理想的选择。

就像任何受人尊敬的开发工具一样，lldb 附带了丰富的文档。知道如何浏览这些文档——包括一些比较晦涩的命令标志——对于掌握 LLDB 至关重要。

打开一个 `Terminal` 窗口并输入 `lldb`。lldb 提示符将会出现。然后，输入 `help` 命令：

```
(lldb) help
```

这将输出所有可用的命令，包括从你的 `~/.lldbinit` 加载的自定义命令——但更多内容稍后介绍。

```
Debugger commands:
  apropos           -- List debugger commands related to a word or subject.
  breakpoint        -- Commands for operating on breakpoints (see 'help b' for
                       shorthand.)
  command           -- Commands for managing custom LLDB commands.
  disassemble       -- Disassemble specified instructions in the current
                       target.  Defaults to the current function for the
                       current thread and stack frame.
  expression        -- Evaluate an expression on the current thread.  Displays
                       any returned value with LLDB's default formatting.
  frame             -- Commands for selecting and examining the current thread's
                       stack frames.
  gdb-remote        -- Connect to a process via remote GDB server.
                       If no host is specified, localhost is assumed.
                       gdb-remote is an abbreviation for 'process connect
                       --plugin gdb-remote connect://<hostname>:<port>'
  gui               -- Switch into the curses based GUI mode.
  help              -- Show a list of all debugger commands, or give details
                       about a specific command.
  kdp-remote        -- Connect to a process via remote KDP server.
                       If no UDP port is specified, port 41139 is
                       assumed.
                       kdp-remote is an abbreviation for 'process connect
                       --plugin kdp-remote udp://<hostname>:<port>'
  language          -- Commands specific to a source language.
...
```

LLDB 可以使用相当多的命令。不幸的是，`help` 没有分页开关，所以你必须使用终端窗口中的滚动条来阅读长条目。

命令也可以包含子命令，而子命令又可以包含自己的子子命令及其文档。我告诉过你，文档量相当丰富！

以 `breakpoint` 命令为例。输入以下内容来查看 `breakpoint` 的文档：

```
(lldb) help breakpoint
```

你将看到以下输出：



# 第三章：使用 LLDB 附加进程

## 操作断点的命令

操作断点的命令（简写形式请参见 `help b`。）

语法：`breakpoint <子命令> [<命令选项>]`

支持以下子命令：

- `clear` -- 删除或禁用与指定源文件和行号匹配的断点。
- `command` -- 用于添加、移除和列出断点被命中时执行的 LLDB 命令。
- `delete` -- 删除指定的断点。如果未指定断点，则删除所有断点。
- `disable` -- 禁用指定的断点而不删除它们。如果未指定，则禁用所有断点。
- `enable` -- 启用指定的已禁用断点。如果未指定，则启用所有断点。
- `list` -- 以可配置的详细程度列出部分或全部断点。
- `modify` -- 修改可执行文件中某个断点或一组断点的选项。如果未指定断点，则作用于最后创建的断点。除 `-e`、`-d` 和 `-i` 外，传递空参数会清除修改。
- `name` -- 管理断点名称标签的命令。
- `read` -- 读取并设置之前通过 `breakpoint write` 保存到文件的断点。
- `set` -- 在可执行文件中设置一个或一组断点。
- `write` -- 将列出的断点写入文件，该文件可通过 `breakpoint read` 读取。如果未提供参数，则写入所有断点。

要获取任何特定子命令的更多帮助，请输入 `help <命令> <子命令>`。

在那里，你可以看到几个支持的子命令。通过输入以下内容查找 `breakpoint name` 的文档：

```
(lldb) help breakpoint name
```

你将看到以下输出：

```
管理断点名称标签的命令

语法：breakpoint name <子命令> [<命令选项>]

支持以下子命令：

      add       -- 为提供的断点添加名称。
      configure -- 配置提供的断点名称的选项。如果你提供了一个断点 ID，选项将从该断点复制，否则仅设置指定的选项到该名称上。
      delete    -- 从提供的断点中删除一个名称。
      list      -- 列出断点的名称或给定名称的信息。不带参数时，列出所有名称

要获取任何特定子命令的更多帮助，请输入 'help <命令> <子命令>'。
```

如果你现在还不理解 `breakpoint name`，别担心——你很快就会熟悉断点以及所有后续命令。目前，`help` 命令是你能记住的最重要的命令。

## apropos 命令

有时你不知道要搜索的命令名称，但你知道某个可能指向正确方向的单词或短语。`apropos` 命令可以为你做到这一点；它有点像使用搜索引擎在网页上查找内容。

`apropos` 会对 LLDB 文档进行不区分大小写的搜索，查找任何单词或字符串，并返回任何匹配的结果。例如，尝试搜索与 Swift 相关的任何内容：

```
(lldb) apropos swift
```

你将看到以下输出：

```
以下命令可能与 'swift' 相关：
  swift    -- 一组用于操作 Swift 语言运行时的命令。
  demangle -- 反混淆 Swift 混淆名称
  refcount -- 检查 Swift 对象的引用计数数据

以下设置变量可能与 'swift' 相关：

  target.swift-extra-clang-flags -- 传递给 Swift ClangImporter 的额外 -Xcc 标志。
  target.swift-framework-search-paths -- 定位 Swift 框架时要搜索的目录列表。
  target.swift-module-search-paths -- 定位 Swift 模块时要搜索的目录列表。
  target.use-all-compiler-flags -- 在设置 Swift 表达式解析器时，尝试使用所有模块的编译器标志，而不仅仅是主可执行文件。
  target.experimental.swift-create-module-contexts-in-parallel -- 并行创建每个模块的 Swift AST 上下文。
  symbols.swift-module-loading-mode -- 加载 Swift 模块时使用的模块加载模式。
  symbols.use-swift-clangimporter -- 调试 Swift 代码时，从头文件重建 Clang 模块依赖关系。
  symbols.use-swift-dwarfimporter -- 调试 Swift 代码时，从 DWARF 重建 Clang 模块依赖关系。
  symbols.use-swift-typeref-typesystem -- 优先使用 Swift Remote Mirrors 而非 Remote AST。
```

这会转储所有可能与 Swift 这个词相关的内容：首先是命令，然后是可用于控制 lldb 操作方式的设置。

你也可以使用 `apropos` 搜索特定的句子。例如，如果你正在搜索有助于引用计数的内容，可以尝试以下操作：

```
(lldb) apropos "reference count"
以下命令可能与 'reference count' 相关：
  refcount -- 检查 Swift 对象的引用计数数据
```

注意单词 `"reference count"` 周围的引号。`apropos` 只接受一个参数进行搜索，因此引号对于将输入视为单个参数是必要的。

这不是很棒吗？`apropos` 是一个方便的查询工具。它不像现代互联网搜索引擎那样复杂，但通过一些尝试，你通常可以找到你想要的东西。

## 其他有用的资源

除了 `lldb` 工具本身，网络上还散布着大量有用的资源：

- Stack Overflow 的 LLDB 标签 ([`stackoverflow.com/search?q=lldb`](https://stackoverflow.com/search?q=lldb))，包括来自核心 LLDB 开发者（如 Jim Ingham ([`stackoverflow.com/users/2465073/jim-ingham`](http://stackoverflow.com/users/2465073/jim-ingham))）的回复。
- [`www.reddit.com/r/llvm`](https://www.reddit.com/r/llvm)
- LLDB 的源码文档 ([`github.com/llvm/llvm-project/blob/main/lldb/docs`](https://github.com/llvm/llvm-project/blob/main/lldb/docs))
- LLDB 的存档 ([`lists.llvm.org/pipermail/lldb-dev/`](https://lists.llvm.org/pipermail/lldb-dev/))

很容易忘记即将涌来的大量 LLDB 命令，但请尝试将这两个命令 `help` 和 `apropos` 牢记在心。它们是查询命令信息的基础，在你掌握调试的过程中会一直使用它们。

## 使用 LLDB 附加进程

既然你已经了解了两个最基本的命令 `help` 和 `apropos`，现在是时候研究 LLDB 附加到进程的所有方式了。

如前面章节所用，短语 LLDB “附加”实际上有点误导性。一个名为 `debugserver` 的程序——在 macOS 上位于 `Xcode.app/Contents/SharedFrameworks/LLDB.framework/Resources/`——负责“附加”到目标进程。LLDB 的职责是启动并与 `debugserver` 协调。

## 创建调试目标程序

要理解 LLDB 如何附加到程序，你需要有一个你控制的简单程序——以防你在第一章没有禁用 SIP。

打开 *终端* 并导航到全局 `tmp` 目录：

```
$ cd /tmp
```

此目录的内容在计算机重启时会被清除。它是存放临时程序或不需要保留内容的绝佳位置。

使用你喜欢的文本编辑器创建一个名为 *hello_world.swift* 的文件。为简单起见，步骤使用 *nano* 编辑器描述。

```
$ nano hello_world.swift
```

添加以下 Swift 代码：

```swift
import Foundation

print("hello, world!")
CFRunLoopRun()
```



要在 nano 中保存文件，请使用 `Control-O`。要退出，请使用 `Control-X`。

退出文本编辑器，然后编译程序：

```
$ swiftc hello_world.swift
```

成功后，你将得到一个名为 `hello_world` 的可执行文件，它会打印 `"hello, world!"` 并由于 `CFRunLoopRun()` 调用而永远在循环中等待。

通过输入以下内容来测试 `hello_world` 程序：

```
$ ./hello_world
```

你的终端窗口应显示“hello, world!”，然后不再有其他内容。当兴奋感消退后，使用 `Control-C` 终止此程序。稍后你将使用此程序来探索 LLDB 附加到进程的不同方式。

## 附加到现有进程

现在，你将看到如何将 LLDB 附加到现有进程。首先，你需要创建一个要调试的进程，然后附加到它。

在你的终端中，通过输入以下内容在后台启动 `hello_world`：

```
$ ./hello_world &
```

& 符号意味着 `hello_world` 作为后台进程执行。这允许你继续使用终端而不会阻塞输入。另一种方法是使用不同的终端标签页或窗口来启动 `hello_world` 可执行文件。

你现在有了一个要调试的进程。通过指定程序名称使用 LLDB 附加到此程序：

```
$ lldb -n hello_world
```

你的计算机可能会在继续之前要求输入密码。附加到随机进程当然可能是危险的。一旦附加成功，LLDB 将暂停程序并显示一些关于你附加时程序正在做什么的信息。现在，通过输入 `quit` 或简单的 `q` 从 `hello_world` 程序分离：

```
(lldb) q
```

LLDB 会询问你是否确定要退出。回应你*确实*想退出调试器，你将返回到正常的终端提示符。

或者，你可以通过提供正在运行的程序的 PID 来附加到 `hello_world`。由于你之前在后台运行了该程序，程序的 PID 在启动时已显示给你。

*注意*：提醒一下——如果你没有在 macOS 计算机上禁用 SIP，你将无法将 LLDB 附加到 Apple 应用程序。在较新的 macOS 版本上，你也无法附加到从 App Store 发布的第三方应用程序。

如果你忘记了 PID 或清除了终端，你可以使用进程 grep 命令找到 `hello_world` 可执行文件的 PID：

```
$ pgrep -x hello_world
```

这将输出每个名为“hello_world”的进程的 PID。请注意，这可能不止一个进程。

接下来，使用 `-p` 参数启动 LLDB，将 `57086` 替换为上述命令输出的数字：

```
$ lldb -p 57086
```

这告诉 LLDB 附加到具有给定 PID 的进程。在这种情况下，这是你正在运行的 `hello_world` 进程。LLDB 将再次暂停程序并显示它附加时的位置。

## 附加到未来进程

前面的命令仅处理正在运行的进程。如果你要调试的进程未运行，或已附加到调试器，前面的命令将失败。如果你不知道 PID 且不直接启动进程，如何捕获即将启动的进程？

你可以使用 `-w` 参数来实现，这会导致 LLDB 等待，直到一个进程以使用 `-p` 或 `-n` 参数提供的标准匹配的 PID 或可执行文件名启动。

使用 `q` 或 `quit` 或按 `Control-D` 退出 LLDB 以返回到终端提示符。现在，使用 `pkill` 命令终止 `hello_world` 进程：

```
pkill hello_world
```

一旦你回到命令行，在终端中输入以下内容：

```
$ lldb -n hello_world -w
```

这告诉 LLDB 在下次启动时附加到名为 `hello_world` 的进程。接下来，打开一个新的终端标签页，并执行 `hello_world` 程序的新实例：

```
$ /tmp/hello_world
```

切换回你的第一个终端标签页，你会注意到 LLDB 现在已附加到新创建的 `hello_world` 进程。

*注意*：虽然你在使用 `-w` 参数之前终止了进程，但这并非完全必要。LLDB 监视进程的*下一次启动*。只是这样似乎更不容易混淆。

## 使用 LLDB 启动进程

附加到进程的另一种方法是指定可执行文件的路径，然后从 LLDB 内部启动进程：

```
$ lldb -f /tmp/hello_world
```

这会启动 LLDB 并告诉它将在某个时候附加到 `hello_world` 可执行文件。

一旦你准备好开始调试会话，只需在 LLDB 会话中输入以下内容：

```
(lldb) process launch
```

你应该会看到——现在熟悉的——LLDB 中的附加确认。

*注意*：一个有趣的副作用是，当手动启动进程时，`stderr` 输出——即 Swift 的 `print`、Objective-C 的 `NSLog`、C 的 `printf` 等——会自动发送到终端窗口。其他 LLDB 附加配置不会自动执行此操作。

## 启动时的选项

`process launch` 命令附带一系列值得进一步探索的选项。如果你好奇并想查看 `process launch` 的完整可用选项列表，只需在 LLDB 会话中输入 `help process launch`。

关闭之前的 LLDB 会话，通过 `pkill hello_world` 删除任何正在运行的 `hello_world` 实例，打开一个新的终端窗口，并输入以下内容：

```
$ lldb -f /bin/ls
```

这告诉 LLDB 使用 `/bin/ls`（文件列表命令）作为目标可执行文件。

*注意*：如果你省略 `-f` 选项，LLDB 会自动推断第一个参数为要启动和调试的可执行文件。调试终端可执行文件时，输入 `lldb $(which ls)`（或等效命令）会很有帮助，这会被转换为 `lldb /bin/ls`。

你将看到以下输出：

```
(lldb) target create "/bin/ls"
Current executable set to '/bin/ls' (arm64e).
```

由于 `ls` 是一个快速程序——它启动、执行任务然后退出——它是下一部分的一个很好的样本，因为你将多次使用不同的参数运行此程序以探索每个参数的作用。

另一方面，你需要按照第 1 章“入门”中的说明禁用 SIP，因为你不是 `ls` 可执行文件的所有者。因此，如果你不能或不想禁用 SIP，你只需在不执行命令的情况下跟随操作。

要从 LLDB 启动不带参数的 `ls`，请输入以下内容：

```
(lldb) process launch
```

你将看到以下输出：

```
Process 7681 launched: '/bin/ls' (arm64e)
... # 省略目录列表输出
Process 7681 exited with status = 0 (0x00000000)
```

一个 `ls` 进程将在你启动的目录中启动。要更改当前工作目录，请使用 `-w` 选项告诉 LLDB 在哪里启动。输入以下内容：

```
(lldb) process launch -w /Applications
```

这会从 `/Applications` 目录内启动 `ls`。这等同于以下操作：

```
$ cd /Applications
$ ls
```

还有*另一种*方法可以做到这一点。你可以直接向程序传递参数，而不是告诉 LLDB 更改到目录然后运行程序。

尝试以下操作：

```
(lldb) process launch -- /Applications
```

这与前面的命令效果相同，但这次它执行的是以下操作：

```
$ ls /Applications
```

同样，这会输出你所有的 macOS 程序，但你指定了一个参数而不是更改启动目录。那么将你的桌面目录指定为启动参数呢？尝试运行这个：

```
(lldb) process launch -- ~/Desktop
```

你将看到以下内容：

```
Process 57442 launched: '/bin/ls' (arm64e)
ls: ~/Desktop: No such file or directory
Process 57442 exited with status = 1 (0x00000001)
```

哎呀，这没起作用。你需要 shell 来展开参数中的*波浪号*。尝试这个：

```
(lldb) process launch -X true -- ~/Desktop
```




`-X` 选项会展开你提供的任何 shell 参数，例如波浪号。LLDB 为此提供了一个快捷方式：只需输入 `run`。要了解更多关于创建自定义命令快捷方式的内容，请查看第 9 章，“持久化与自定义命令”。

输入以下内容以查看 `run` 的文档：

```
(lldb) help run
```

你将看到以下内容：

```
...
Command Options Usage:
  run [<run-args>]

'run' is an abbreviation for 'process launch -X true --'
```

看到了吗？它是你刚刚运行的命令的缩写！输入以下命令来试试看：

```
(lldb) run ~/Desktop
```

## 环境变量

对于终端程序，*环境变量*与程序的参数同等重要。如果你查阅 `man 1 ls`，你会看到 `ls` 命令可以以彩色显示输出，前提是启用了颜色环境变量 `CLICOLOR`。你还有“调色板”环境变量 `LSCOLORS` 来指定如何显示某些文件类型。

在 LLDB 中设置目标后，你可以使用任意组合的环境变量来启动和设置程序。

例如，要显示 `ls` 命令启动时将使用的所有环境变量，请在 LLDB 中运行以下命令：

```
(lldb) env
```

这将显示目标的所有环境变量。需要注意的是，LLDB 在目标至少运行一次之前不会显示环境变量。如果你没有看到任何输出，只需在执行 `env` 命令之前简单地运行一次 `run`。

你可以在启动前使用 `settings set|show|replace|clear|list target.env-vars` 命令来检查和增加这些环境变量。不过，你也可以在启动时使用 `process launch` 命令的 `-E` 选项直接指定它们！

是时候用刺眼的颜色显示 `/usr/share` 目录了！

```
(lldb) process launch -E LSCOLORS=Db -E CLICOLOR=1  -- /usr/share
```

![](img/img11.png)

哇！这简直要闪瞎眼睛了！试试用以下命令换种颜色：

```
(lldb) process launch -E LSCOLORS=Af -E CLICOLOR=1  -- /usr/share
```

这等同于你在终端中不使用 LLDB 执行以下操作：

```
LSCOLORS=Af CLICOLOR=1 ls /Applications/
```

许多终端命令会在其 `man` 页面中包含环境变量及其描述。务必阅读你期望环境变量如何增强程序功能的说明。

此外，许多命令——以及 Apple 框架！——都有未在任何文档或 `man` 页面中讨论的“私有”环境变量。你将在本书后面学习如何从可执行文件中提取这些信息。

## stdin、stderr 和 stdout

使用启动选项，你可以控制程序输出的发送位置。

输入以下内容：

```
(lldb) process launch -o /tmp/ls_output.txt -- /Applications
```

`-o` 选项告诉 LLDB 将 `stdout` 管道传输到给定文件。

你将看到以下输出：

```
Process 15194 launched: '/bin/ls' (arm64e)
Process 15194 exited with status = 0 (0x00000000)
```

注意，没有直接来自 `ls` 的输出。

打开另一个终端标签页并运行以下命令：

```
$ cat /tmp/ls_output.txt
```

正如预期，这又是你的应用程序目录输出！

`stdin`，即标准输入，也有一个类似的选项 `-i`。要查看其实际效果，首先输入以下内容：

```
(lldb) target delete
```

这将移除 `ls` 作为目标。接下来，输入这个：

```
(lldb) target create /usr/bin/wc
```

这将 `/usr/bin/wc` 设置为新目标。`wc` 会计算输入到 `stdin` 中的字符、单词或行数。

你已经将 LLDB 会话的目标可执行文件从 `ls` 切换到了 `wc`。现在，你需要提供一些数据给 `wc`。打开一个新的终端标签页并输入以下内容：

```
$ echo "hello world" > /tmp/wc_input.txt
```

你将使用此文件为 `wc` 提供一些输入。

切换回 LLDB 会话并输入以下内容：

```
(lldb) process launch -i /tmp/wc_input.txt
```

你将看到以下输出：

```
Process 24511 launched: '/usr/bin/wc' (arm64e)
       1       2      12
Process 24511 exited with status = 0 (0x00000000)
```

这在功能上等同于以下操作：

```
$ wc < /tmp/wc_input.txt
```

有时，你不需要 `stdin`。这对于像 Xcode 这样的 GUI 程序很有用，但对于像 `ls` 和 `wc` 这样的终端命令则没什么帮助。

为了说明，运行不带参数的 `wc` 目标，如下所示：

```
(lldb) run
```

程序会挂在那里，因为它期望从 `stdin` 读取一些内容。

通过输入 `hello world` 给它一些输入。按 *Return* 键，然后按 *Control-D*，这是传输结束字符。`wc` 将解析输入并退出。你将看到与之前使用文件作为输入时相同的输出。

现在，像这样启动进程：

```
(lldb) process launch -n
```

你会看到 `wc` 立即退出，并显示以下输出：

```
Process 28849 launched: '/usr/bin/wc' (arm64e)
Process 28849 exited with status = 0 (0x00000000)
```

`-n` 选项告诉 LLDB 不要创建 `stdin`；因此，`wc` 没有数据可处理，立即退出。

## curses 界面

如果你在 Xcode 中花了大量时间调试，你可能已经习惯了在调试器中查看堆栈跟踪、变量窗口和其他数据。在终端中，你可以使用 `curses` 风格的 GUI 来获得类似的体验。在 LLDB 提示符下，输入：

```
(lldb) gui
```

一个窗口将会出现：

![](img/img12.png)

在这里，你可以使用 *N* 键单步执行代码，或使用 *S* 键步入代码。你也可以使用功能键来检查变量、堆栈和帧。

要退出回到常规的 LLDB 控制台，按 *F1* 调出 LLDB 菜单，然后按 *X* 退出。

## 要点

*   使用 `-n`、`-p` 或 `-w` 开关启动 LLDB 并附加到进程。

*   使用 `-f` 开关启动 LLDB，然后在 LLDB 内部显式启动进程。

*   使用 `target create` 和 `target delete` 将可执行文件加载到正在运行的 LLDB 会话中或从中分离。

*   使用 `process launch` 在 LLDB 内部启动进程。

*   使用 `-E` 标志为目标进程设置环境变量。

*   使用 `-i` 和 `-o` 控制目标进程的输入和输出位置。

*   `run` 命令是 `process launch --` 的别名。

*   `gui` 命令在你使用终端进行 `lldb` 会话时，提供了一个类似 Xcode 的界面。

## 接下来去哪里？

你可以通过 `help` 命令找到更多有趣的选项来尝试，但这需要你自己去探索。

现在，尝试附加到 GUI 和非 GUI 程序。没有源代码你可能觉得理解不了太多，但你将在接下来的章节中发现你对这些程序拥有多少信息和控制权。

# 第 4 章：在代码中停止

无论你使用的是 Swift、Objective-C、C++、C，还是技术栈中的其他语言，你都需要学习如何创建断点。在 Xcode 中点击侧面板使用 GUI 创建断点很容易，但 `lldb` 控制台可以让你对断点有更多控制。

在本章中，你将全面了解断点以及如何使用 LLDB 创建它们。

## 信号

在本章中，你将查看一个名为 *Signals* 的 Xcode 项目，你可以在本章的资源包中找到它。

![](img/img13.png)

使用 Xcode 打开 *Signals* 起始项目。Signals 是一个基本的主从项目，主题为美式橄榄球应用，显示一些相当极客命名的进攻战术呼叫。

该应用程序监控多个 Unix 信号，在收到信号时处理它们，并在列表中显示它们。




Unix 信号是一种基本的进程间通信形式。例如，其中一个信号 `SIGSTOP` 可用于保存状态并暂停进程执行，而其对应的 `SIGCONT` 则发送给程序以恢复执行。调试器可以使用这两个信号来暂停和继续程序的执行。

信号在多个方面都是一个有趣的应用，因为它不仅探讨了 Unix 信号处理，还突出了当控制进程（`lldb`）处理向被控进程传递 Unix 信号时会发生什么。默认情况下，`lldb` 对处理不同信号有自定义操作。当 `lldb` 附加时，某些信号不会传递给被控进程。

为了显示信号，你可以从应用程序内部 `raise` 一个信号，或者从另一个应用程序（例如在终端中运行的 bash）外部发送信号。

此外，有一个 `UISwitch` 用于切换信号处理。当开关被切换时，它会调用一个 C 函数 `sigprocmask` 来启用或禁用 Signals 应用正在监听的信号处理器。

最后，Signals 应用有一个 *超时* 栏按钮，它从应用程序内部触发 `SIGSTOP` 信号，本质上“冻结”程序。但是，如果 `lldb` 附加到 Signals 程序（默认情况下，当你通过 Xcode 构建和运行时，它会附加），调用 `SIGSTOP` 将允许你在 Xcode 中使用 `lldb` 检查执行状态。

在你首选的运行 iOS 16 或更高版本的 iOS 模拟器上构建并运行该应用。一旦 Signals 项目运行起来，导航到 Xcode 控制台并暂停调试器。

![](img/img14.png)

通过点击你用于暂停的同一个按钮来恢复 Xcode，并留意模拟器。每当调试器停止然后恢复执行时，`UITableView` 中就会添加一个新行。这是通过 Signals 监控 `SIGSTOP` Unix 信号事件并在每次发生时向数据模型添加一行来实现的。当进程停止时，任何新信号都不会立即被处理，因为程序某种程度上，嗯，停止了。

### Xcode 断点

在你通过 `lldb` 控制台学习那些酷炫、闪亮的断点之前，值得先介绍仅通过 Xcode 就能实现的功能。

*符号断点* 是 Xcode 的一个很棒的调试功能。它们允许你在应用程序中的一个 *符号* 上设置断点。符号的一个例子是 `-[NSObject init]`，它指的是 `NSObject` 实例的 `init` 方法。

符号断点允许你在符号而不是源代码行上设置断点，从而让你可以在 Apple 的代码以及你自己的代码上设置断点。一旦你创建了一个符号断点，下次程序启动时就不必重新创建它。

你现在将设置一个符号断点来显示所有正在创建的 `NSObject` 实例。

如果应用程序当前正在运行，请终止它。

![](img/img15.png)

1.  切换到 *断点导航器*。

2.  在左下角，点击加号按钮以显示上下文菜单。

3.  选择 *符号断点...* 选项。

将出现一个弹出窗口。在弹出窗口的 *符号* 部分输入：`-[NSObject init]`。在 *操作* 下，选择 *添加操作*，然后从下拉菜单中选择 *调试器命令*。接下来，在下面的框中输入 `po [$arg1 class]`。

最后，选择 *在评估操作后自动继续*。你的弹出窗口应类似于下图：

![](img/img16.png)

构建并运行应用程序。Xcode 会将运行 Signals 应用时初始化的所有类名转储到 Xcode 的控制台窗格中……查看后会发现数量相当多。事实上，数量如此之多，以至于我的应用程序有时在完成显示类名之前就崩溃了。

你在这里做的是设置一个断点，每当 `-[NSObject init]` 被调用时就会触发。当断点触发时，`lldb` 中会运行一个命令，程序的执行会自动继续。

*注意*：你将在第 11 章“汇编寄存器调用约定”中学习如何正确使用和操作寄存器，但现在只需知道 *`$arg1`* 等同于用于函数调用第一个参数的寄存器。根据你的计算机，这可能是 x86_64（Intel）机器的 `$rdi`，或者是较新的 ARM64（Apple Silicon）机器的 `$x0`。

一旦你完成检查所有转储的类名，通过在断点导航器中右键单击断点并选择 *删除断点* 来删除符号断点。

除了符号断点，Xcode 还支持几种类型的错误断点。其中之一是 *异常断点*。有时，你的程序出了问题，它只是简单地崩溃了。当这种情况发生时，你的第一反应应该是启用异常断点，它会在每次抛出异常时触发。Xcode 会向你显示有问题的行，这大大有助于找出导致崩溃的罪魁祸首。但要注意，一些较旧的框架在正常操作期间使用异常，你的断点会在到达你的错误之前被触发。当这种情况发生时，只需恢复 Xcode，最终你真正的错误会触发断点。

最后，还有 *Swift 错误断点*，它本质上是在 `swift_willThrow` 方法上创建一个断点，每当 Swift 抛出错误时就会停止。如果你正在使用任何可能容易出错的 API，这是一个很好的选择，因为它让你能够快速诊断情况，而不会对代码的正确性做出错误的假设。Swift 抛出错误使用的机制与 C++ 或 Objective-C 不同，这就是为什么你不能在 Swift 中直接使用异常断点。

## lldb 断点语法

既然你已经通过 *速成* 课程学习了使用 Xcode 的 IDE 调试功能，现在是时候学习如何通过 `lldb` 控制台创建断点了。为了创建有用的断点，你需要学习如何查询你正在寻找的内容。

`image` 命令是一个 The request was rejected because it was considered high risk


*注意*：当你需要精确匹配时（如果查询包含空格，请用引号括起来），请使用 `-n` 参数；使用 `-rn` 参数则进行正则表达式搜索。仅使用 `-n` 命令有助于确定匹配断点的精确查询，但在处理长符号名（这在 Swift 中经常出现）时会显得笨拙。本书将大量使用 `-rn` 参数选项，因为一个巧妙的正则表达式可以省去大量输入——你很快就会发现这一点。

### Objective-C 属性

学习如何查询已加载的代码，是学习如何在该代码上创建断点的基础。Objective-C 和 Swift 在编译器生成代码时都有特定的命名约定。这被称为*名称修饰*。

例如，以下 Objective-C 类在 Signals 项目中声明：

```
@interface TestClass : NSObject
@property (nonatomic, strong) NSString *name;
@end
```

编译器将为属性 `name` 的 setter 和 getter 生成代码。getter 看起来像：

```
-[TestClass name]
```

…而 setter 看起来像这样：

```
-[TestClass setName:]
```

如果 Signals 应用尚未运行，请构建并运行它，然后暂停程序。通过在 `lldb` 中输入以下内容来验证这些方法是否存在：

```
(lldb) image lookup -n "-[TestClass name]"
```

在控制台输出中，你将得到类似以下的内容：

```
1 match found in /Users/lolz/Library/Developer/Xcode/DerivedData/Signals-exknwuyeumkttfanwxtsssaetltk/Build/Products/Debug-iphonesimulator/Signals.app/Signals:
        Address: Signals[0x0000000100002354] (Signals.__TEXT.__text + 0)
        Summary: Signals`-[TestClass name] at TestClass.h:34
```

`lldb` 会转储有关可执行文件中包含的函数的信息。输出可能看起来有些吓人，但这里有一些有用的信息。

*注意*：当查询匹配大量代码时，`image lookup` 命令可能会产生大量输出，这可能会让眼睛非常疲劳。在后面的章节中，你将构建一个比 `lldb` 的 `image lookup` 命令更清晰的替代方案，以避免眼睛因过多输出而疲劳。

控制台输出告诉你 `lldb` 能够找到这个函数是在 `Signals.app/Signals` 可执行文件中实现的，位于文件 `__TEXT` 段的 `__text` 节中偏移量为 `0x0000000100002354` 的位置（如果这听起来不太明白，请不用担心，这是一个称为 Mach-O 的概念，将在本书的“底层”部分进行解释）。`lldb` 还能告诉你这个方法是在 `TestClass.h` 的第 34 行声明的。

你也可以检查 setter，如下所示：

```
(lldb) image lookup -n "-[TestClass setName:]"
```

你将得到与前一个命令类似的输出，这次显示的是 setter 的实现地址和 `name` 的声明。因为编译器在运行时创建了这些方法，所以在代码运行之前，它们实际上并不存在于 *TestClass.h* 的第 34 行。

如果 Signals 应用正在运行，请停止它，然后打开 *TestClass.h*。接下来，通过点击行号在第 34 行添加一个断点。现在打开断点导航器。注意，已设置了一个断点。

![](img/img17.png)

运行应用，Xcode 会添加两个断点：一个用于 `name` 属性的合成 setter 和 getter。

### Objective-C 属性与点表示法

对于初级 Objective-C（或仅使用 Swift）的开发者来说，Objective-C 属性的点表示法语法常常会让人误解。

Objective-C 点表示法是一个有些争议的编译器特性，它允许属性使用简写的 getter 或 setter。然而，在编译时，点表示法会被转换为标准语法。

考虑以下代码：

```
TestClass *a = [[TestClass alloc] init];

// 两者对 setter 等效
[a setName:@"hello, world"];
a.name = @"hello, world";

// 两者对 getter 等效
NSString *b;
b = [a name]; // b = @"hello, world"
b = a.name;   // b = @"hello, world"
```

在上面的例子中，即使使用了点表示法，`-[TestClass setName:]` 方法也被调用了两次。编译器不会生成一个单独的 `-[TestClass .name]` setter。对于 getter `-[TestClass name]` 也是如此。如果你正在处理 Objective-C 代码并试图为使用点表示法的属性的 setter 和 getter 创建断点，了解这一点很重要。

### Swift 属性

Swift 中属性的语法有很大不同。看看 *SwiftTestClass.swift* 中的代码，它包含以下内容：

```
class SwiftTestClass: NSObject {
  var name: String!
}
```

确保 Signals 正在运行并在 `lldb` 中暂停。你可以通过按 *Command-K* 或点击调试窗口中的垃圾桶图标来清除 `lldb` 控制台，以便重新开始。

在 `lldb` 控制台中，输入以下内容：

```
(lldb) image lookup -rn Signals.SwiftTestClass.name.setter
```

你将得到类似以下的输出：

```
1 match found in /Users/lolz/Library/Developer/Xcode/DerivedData/Signals-exknwuyeumkttfanwxtsssaetltk/Build/Products/Debug-iphonesimulator/Signals.app/Signals:
        Address: Signals[0x000000010000b0ec] (Signals.__TEXT.__text + 36248)
        Summary: Signals`Signals.SwiftTestClass.name.setter : Swift.Optional<Swift.String> at SwiftTestClass.swift:34
```

在输出中找到 `Summary` 一词之后的信息。这里有几个有趣的地方值得注意。

你看到函数名有多长了吗！？这整个东西都需要为*一个*有效的 Swift 断点输入！如果你想在这个 setter 上设置断点，你必须输入以下内容：

```
(lldb) b Signals.SwiftTestClass.name.setter : Swift.Optional<Swift.String>
```

这个符号实际上是一个*漂亮*的、未修饰的实际函数名表示，*`$s7Signals14SwiftTestClassC4nameSSSgvs`*。`lldb` 默认会隐藏未修饰的名称，但你可以通过在 `image lookup` 命令中添加 `--verbose` 选项，或仅使用 `-v` 来查看它们。

你可以使用以下终端命令验证这两个函数是否相同：

```
% xcrun swift-demangle s7Signals14SwiftTestClassC4nameSSSgvs  # 注意函数中的美元符号被移除了
$s7Signals14SwiftTestClassC4nameSSSgvs ---> Signals.SwiftTestClass.name.setter : Swift.String?
```

使用正则表达式是输入这个庞然大物的一个有吸引力的替代方案。

除了你生成的 Swift 函数名的长度之外，还要注意 Swift 属性是如何形成的。包含属性 `name` 的函数签名中，`setter` 一词紧跟在属性之后。也许同样的约定也适用于 getter 方法？

使用以下正则表达式查询同时搜索 `SwiftTestClass` 的 `name` 属性的 setter 和 getter：

```
(lldb) image lookup -rn Signals.SwiftTestClass.name
```

这使用正则表达式查询来转储所有包含短语 `Signals.SwiftTestClass.name` 的内容。

由于这是一个正则表达式，句点（`.`）被评估为通配符，这反过来又匹配实际函数签名中的句点。

你会得到相当多的输出，但每次在控制台输出中看到 *Summary* 一词时，都要仔细查看。你会发现输出匹配 getter（`Signals.SwiftTestClass.name.getter`）、setter（`Signals.SwiftTestClass.name.setter`），以及一些用于 Swift 构造函数的辅助方法和一些用于使用键路径的生成方法。

Swift 属性的函数名有一个模式：

`ModuleName.Classname.PropertyName.(getter|setter)`

转储方法、找到模式并缩小搜索范围的能力，是在你努力在代码中创建智能断点时，揭示 Swift/Objective-C 语言内部机制的好方法。

## 最后…创建断点

现在你知道如何查询代码中函数和方法的存在了，是时候开始在它们上面创建断点了。



如果你已经运行了 Signals 应用，请停止并重启该应用，然后点击暂停按钮以停止应用并调出 `lldb` 控制台。

创建断点有几种不同的方式。最基本的方法是直接输入字母 `b`，后跟断点的名称。这在 Objective-C 和 C 中相当容易，因为名称简短且易于输入（例如 `-[NSObject init]` 或 `-[UIView setAlpha:]`）。如上所示，在 C++ 和 Swift 中输入则相当棘手，因为编译器会将你的方法转换为名称相当长的符号。

由于 UIKit 主要是 Objective-C（至少在撰写本文时如此！），请使用 `b` 参数创建断点，如下所示：

```
(lldb) b -[UIViewController viewDidLoad]
```

你将看到以下输出：

```
Breakpoint 1: where = UIKitCore`-[UIViewController viewDidLoad], address = 0x00000001845f0278
```

当你创建一个有效的断点时，控制台会输出一些关于该断点的信息。在这个特定案例中，断点被创建为 `Breakpoint 1`，因为这是本次特定调试会话中的第一个断点。随着你创建更多断点，此断点 ID 将递增。如果 `lldb` 抱怨无法“将断点解析到任何实际位置”，请检查你的符号拼写和大小写。

恢复调试器。一旦你恢复执行，将显示一个新的 `SIGSTOP` 信号。点击单元格以调出详情 `UIViewController`。当详情视图控制器的 `viewDidLoad` 被调用时，程序应该会暂停。

*注意*：与许多简写命令一样，`b` 是另一个更长的 `lldb` 命令的缩写。运行 `help` 命令并附带 `b` 参数，以自行找出实际命令并了解 `b` 在底层可以做的所有酷炫技巧。

除了 `b` 命令，还有另一个更长的 `breakpoint set` 命令，它提供了大量可用选项。你将在接下来的几节中探索这些选项。许多命令将源自 `breakpoint set` 命令的各种选项。

### 正则表达式断点

另一个极其强大的命令是正则表达式断点 `rbreak`，它是 `breakpoint set -r %1` 的缩写。你可以使用智能正则表达式快速创建许多断点，以便在你想要的任何地方停止。

回到之前那个 Swift 属性函数名称极其冗长的例子，与其输入：

```
(lldb) b Signals.SwiftTestClass.name.setter : Swift.Optional<Swift.String>
```

你可以简单地输入：

```
(lldb) rb SwiftTestClass.name.setter
```

`rb` 命令将扩展为 `rbreak`（前提是你没有其他以“rb”开头的 LLDB 命令）。这将在 `SwiftTestClass` 中 `name` 的 setter 属性上创建一个断点。

为了更简洁，你可以简单地使用以下内容：

```
(lldb) rb name\.setter
```

这将在所有包含短语 `name.setter` 的地方创建断点。如果你知道你的项目中没有其他名为 `name` 的 Swift 属性，这将有效。此命令将为每个类（包括导入库中的类）创建断点，只要该类包含一个具有 setter 的“name”属性。你将在本章后面学习如何过滤符号以匹配特定的镜像和命名空间。

让我们提高这些正则表达式的复杂性。

在 `UIViewController` 的每个 Objective-C 实例方法上创建一个断点。在你的 `lldb` 会话中输入以下内容：

```
(lldb) rb '\-\[UIViewController\ '
```

`lldb` 应该会回应它已在大约 800 个位置设置了断点。

反斜杠是正则表达式转义字符，表示你希望字面字符出现在正则表达式搜索中。因此，此查询会在每个包含字符串 `-[UIViewController` 后跟空格的方法上中断。

但是等等……Objective-C 的分类（categories）呢？它们的形式是 `(-|+)[ClassName(categoryName) method]`。你必须重写正则表达式以包含分类。

在你的 `lldb` 会话中输入以下内容，并在提示时输入 `y` 进行确认：

```
(lldb) breakpoint delete
```

此命令会删除你设置的所有断点。

接下来，输入以下内容：

```
(lldb) rb '\-\[UIViewController(\ |\()'
```

此正则表达式经过调整，使得符号名称后可以跟一个空格或一个左括号。`lldb` 应该会回应比之前更多的位置。如果你愿意，可以输入 `breakpoint list` 来确认一些匹配项包含 `UIViewController` 的分类。

正则表达式断点允许你用单个表达式捕获各种各样的断点。

### 断点作用域

你可以使用 `-f` 选项将断点的作用域限制在特定文件。例如，你可以输入以下内容：

```
(lldb) rb . -f DetailViewController.swift
```

如果你正在调试 `DetailViewController.swift`，这将很有用。它将在此文件中的所有属性 getter/setter、块/闭包、扩展/分类以及函数/方法上设置断点。`-f` 被称为*作用域限制*。

如果你完全疯了并且喜欢痛苦（医生称之为受虐狂？），你可以省略作用域限制，简单地这样做：

```
(lldb) rb .
```

这将在所有内容上创建断点……是的，所有内容！这将在 Signals 项目中的所有代码、UIKit 以及 Foundation 中的所有代码、所有以（希望是）60 赫兹触发的事件运行循环代码上创建断点——所有内容。因此，如果你执行此操作，预计需要在调试器中输入相当多次 `continue`。

还有其他方法可以限制搜索范围。你可以使用 `-s` 选项限制到单个库：

```
(lldb) rb . -s Commons
```

这将在 `Commons` 库中的所有内容上设置断点，该库是 Signals 项目中包含的一个动态库。

这不仅限于你的代码；你可以使用相同的策略在 UIKitCore 中的每个函数上创建断点，如下所示：

```
(lldb) rb . -s UIKitCore
```

即使*那样*仍然有点疯狂。iOS 16.0 中有很多 UIKitCore 方法，因此此命令应该会在超过 160,000 个位置设置断点。如何只在你遇到的第一个 UIKitCore 方法上停止，然后简单地继续呢？`-o` 选项为此提供了一个解决方案。它创建所谓的“一次性”断点。

当一次性断点被命中时，该断点会被删除。因此它只会命中一次。

要查看实际操作，请在你的 LLDB 会话中输入以下内容：

```
(lldb) breakpoint delete
(lldb) rb . -s UIKitCore -o 1
```

在计算机执行此命令时请耐心等待，因为 `lldb` 必须在那些 160,000 多个位置设置你的断点。同时确保你使用的是模拟器，否则你将等待很长时间！

接下来，恢复调试器，并点击表格视图中的一个单元格。调试器将在此操作调用的第一个 UIKitCore 方法上停止。最后，恢复调试器，断点将不再触发。暂停应用并输入 `breakpoint list` 以确认 `No breakpoints currently set.`。

*注意*：`lldb` 在使用此方法创建多个断点时实际上是在修改内存。也就是说，`lldb` 将确定加载到内存中的符号的地址，创建一条汇编指令，让控制权停止，以便 `lldb`（或者更准确地说，`debugserver`）能够“捕获”程序。关于这些内部机制的解释可以在 Jonathan Levin 的 Make Debugging Great Again ([`newosxbook.com/articles/MDGA.html`](http://newosxbook.com/articles/MDGA.html)) 文章中找到。

### 其他酷炫的断点选项

`-L` 选项允许你按源语言进行过滤。因此，如果你只想针对 Signals 项目 `Commons` 模块中的 Swift 代码，你可以这样做：

```
(lldb) breakpoint set -L swift -r . -s Commons
```



这将在 Commons 模块中的每个 Swift 方法上设置一个断点。

如果你对 Swift `if let` 附近某个有趣的地方感兴趣，但完全忘了它在应用程序中的哪个位置，该怎么办？你可以使用*源码正则断点*来帮助定位感兴趣的位置！像这样：

```
(lldb) breakpoint set -A -p "if let"
```

这将在每个包含 `"if let"` 的源代码位置创建一个断点。当然，你可以使用更高级的用法，因为 `-p` 选项接受一个正则表达式断点，用于匹配复杂的表达式。`-A` 选项表示在项目已知的所有源文件中进行搜索。

如果你想将上述断点查询过滤到仅 `MainViewController.swift` 和 `DetailViewController.swift`，可以这样做：

```
(lldb) breakpoint set -p "if let" -f MainViewController.swift -f DetailViewController.swiftThe request was rejected because it was considered high risk


# 第五章：表达式

既然你已经学会了如何设置断点，现在是时候学习如何查询和操作你正在调试的软件了。在本章中，你将学习 `expression` 命令，它允许你检查变量并执行任意代码。这相当重要，因为你可以在不重新编译程序的情况下，动态地声明、初始化和注入代码！

## 使用 p 和 po 进行格式化

你可能熟悉常用的调试命令 `po`。`po` 用于显示程序中的信息或执行代码。如果 `lldb` 知道如何解释你 `po` 的值，它就能解释该值并向你显示有意义的信息。例如，`lldb` 可以解释：C 语言的 `int`、Objective-C 的 `NSObject` 或 Swift 的 `struct`、源代码中的变量、寄存器的值等。

如果你在 `lldb` 控制台中快速输入 `help po`，你会发现 `po` 实际上是 `expression -O --` 的简写形式。`-O` 参数用于打印对象的*描述*。

`po` 那常被忽视的兄弟 `p`，是另一个省略了 `-O` 选项的缩写，即 `expression --`。`p` 打印输出的格式取决于 *LLDB 类型系统*。LLDB 的类型格式化有助于确定 `lldb` 中变量的描述，并且可以完全自定义。

在接下来的章节中，你将学习如何修改 `p` 和 `po` 的输出，使其更符合你的调试需求。

你可以在被调试程序的源代码中影响 `po` 的内容。同样，也可以通过 `lldb` 的选项/公共 API 来控制 `p` 显示内容的格式。

### 修改对象的描述

为了更改 `lldb` 使用 `po` 显示对象的方式，你需要修改源代码中对象的 `description`。本章你将继续使用 Signals 项目。

在 Xcode 中打开 *Signals* 项目。打开 *MainViewController.swift*，在 `viewDidLoad()` 上方添加以下代码：

```swift
override var description: String {
  return "Yay! debugging " + super.description
}
```

在 `viewDidLoad` 中，在 `super.viewDidLoad()` 下方添加以下代码行：

```swift
print("\(self)")
```

在 *MainViewController.swift* 的 `viewDidLoad()` 中，你刚创建的 print 方法之后设置一个断点。使用 Xcode 图形界面的断点侧边栏来完成此操作。

构建并运行应用程序。

![](img/img18.png)

一旦 Signals 项目在 `viewDidLoad()` 处停止，在 `lldb` 控制台中输入以下内容：

```
(lldb) po self
```

你将得到类似以下的输出：

```
Yay! debugging <Signals.MainViewController: 0x14851c520>
```

注意 `print` 语句的输出以及它与你刚刚在调试器中执行的 `po self` 的匹配情况。

你还可以更进一步。`NSObject` 有一个用于调试的额外方法描述，称为 `debugDescription`。在你的 `description` 变量定义下方添加以下内容：

```swift
override var debugDescription: String {
  return "debugDescription: " + super.debugDescription
}
```

构建并运行应用程序。当调试器在断点处停止时，再次打印 `self`：

```
(lldb) po self
```

`lldb` 控制台的输出将类似于以下内容：

```
debugDescription: Yay! debugging <Signals.MainViewController: 0x15c608650>
```

注意，由于你实现了 `debugDescription`，`po self` 和 `print` 命令输出的 `self` 现在有所不同。当你从 `lldb` 打印一个对象时，调用的是它的 `debugDescription`，而不是 `description`。很巧妙！

*注意*：`description` 和 `debugDescription` 实际上源于集成到 `lldb` 中的 Objective-C 逻辑。Swift 通过一个名为 `CustomDebugStringConvertible` 的公共协议，为这个概念提供了一个优雅的包装，该协议要求采用者实现 `debugDescription` 方法。此协议仅适用于未显式继承自 `NSObject` 的 Swift 类（即 `class A { }`）。

如你所见，在使用 `NSObject` 类或子类时，拥有 `description` 或 `debugDescription` 会影响 `po` 的输出。

*注意*：一个出奇简单且有效的反调试措施，可以让脚本小子们束手无策，那就是让 `description` 和 `debugDescription` 返回空字符串。r/jailbreakdeveloperss 会不知道发生了什么。:]

那么，哪些 `NSObject` 类重写了这些描述方法呢？使用上一章的 `image lookup` 命令可以回答这个问题。你之前章节的学习已经派上用场了！

例如，如果你想知道所有重写了 `debugDescription` 的 Objective-C 类，你可以查询所有方法：

```
(lldb) image lookup -rn '\ debugDescription\]'
```

根据输出，似乎 Foundation 框架的作者们已经将 `debugDescription` 添加到了许多基础类型（如 `NSArray`）中，以使我们的调试工作更轻松。此外，还有一些私有类也重写了 `debugDescription` 方法。

你可能会注意到列表中的一个是 `CALayer`。这是一个用于在 iOS 上渲染 2D UI 并执行高效动画的公共类。看看 `CALayer` 中 `description` 和 `debugDescription` 的区别。

在你的 `lldb` 控制台中，输入以下内容：

```
(lldb) po self.view!.layer.description
```

你会看到类似以下的内容：

```
"<CALayer: 0x600002e9eb00>"
```

这有点无聊。现在输入以下内容：

```
(lldb) po self.view!.layer
```

你会看到类似以下的内容：

```
<CALayer:0x600001829a80; name = "VC:Signals.MainViewController"; position = CGPoint (195 422); bounds = CGRect (0 0; 390 844); delegate = <UITableView: 0x131065400; frame = (0 0; 390 844); clipsToBounds = YES; autoresize = W+H; gestureRecognizers = <NSArray: 0x600001608960>; layer = <CALayer: 0x600001829a80>; contentOffset: {0, 0}; contentSize: {0, 0}; adjustedContentInset: {0, 0, 0, 0}; dataSource: Yay! debugging <Signals.MainViewController: 0x132020a70>>; sublayers = (<CALayer: 0x600001829d40>, <CALayer: 0x600001829d80>); masksToBounds = YES; allowsGroupOpacity = YES; name = VC:Signals.MainViewController; backgroundColor = <CGColor 0x600003c56dc0> [<CGColorSpace 0x600003c721c0> (kCGColorSpaceICCBased; kCGColorSpaceModelRGB; sRGB IEC61966-2.1; extended range)] ( 0.980392 0.980392 0.980392 1 )>
```

## 接下来去哪里？

你在本章涵盖了很多内容。断点是一个重要主题，掌握快速找到感兴趣项目的技巧对于成为调试专家至关重要。你还开始探索使用正则表达式进行函数搜索。现在是复习正则表达式语法的好时机，因为你在本书的其余部分将大量使用正则表达式。

你才刚刚开始了解编译器如何在 Objective-C 和 Swift 中生成函数。尝试找出在 Objective-C 块或 Swift 闭包上停止的语法。一旦你做到了，尝试设计一个断点，使其仅在 Signals 项目 Commons 框架内的 Objective-C 块上停止。这些是你将来构建更复杂断点所需的正则表达式技能。

*   `rbreak` 是 `breakpoint set -r` 的缩写命令，允许你使用正则表达式匹配符号名称来设置断点。

*   `breakpoint set` 上的 `-s` 和 `-f` 开关允许你约束断点包含的位置数量。

*   `-p` 开关允许你在源代码中的表达式上设置断点。

*   `breakpoint` 的 `read` 和 `write` 子命令允许你将断点导出和导入到 `.json` 文件中，以便共享或保存。

*   `breakpoint list` 和 `breakpoint delete` 命令接受断点 ID 号或范围来约束其操作。



这更有趣——也更有用得多！显然，Core Animation 的开发者认为普通的 `description` 应该只显示对象引用，但如果你在调试器中，你会希望看到更多信息。

接下来，当你仍然在调试器中暂停时（如果不在，请返回到 `viewDidLoad()` 断点），对 `self` 执行 `p` 命令，如下所示：

```
(lldb) p self
```

你会得到类似下面截断的输出：

```
Signals.MainViewController) $R2 = 0x0000000132020a70 {
  UIKit.UITableViewController = {
    baseUIViewController@0 = {
      baseUIResponder@0 = {
        baseNSObject@0 = {
          isa = Signals.MainViewController
        }
      }
      _overrideTransitioningDelegate = 0x0000000000000000
      _view = some {
        some = 0x0000000131065400 {
          baseUIScrollView@0 = {
...
```

这将转储 `MainViewController` 实例的完整内部结构以及来自 `UIViewController` 的所有内部变量。这可能看起来很吓人，但让我们分解一下。

首先，`lldb` 输出 `self` 的类名。在本例中，是 `Signals.MainViewController`。

接下来是一个引用（`$R2`），从现在起你可以在本次 `lldb` 会话中使用它来引用此对象。你的引用编号会不同，因为这是 `lldb` 每次使用 `p` 或 `po` 时递增的数字。如果你想在会话后期再次访问此对象（可能在不同的作用域中，此时 `self` 不再是同一个对象），这个引用会很有用。在这种情况下，你可以通过 `$R2` 引用回此对象。要查看如何操作，请输入以下内容：

```
(lldb) p $R2
```

你会再次看到相同的信息打印出来。你将在本章后面了解更多关于这些 `lldb` 变量的内容。

在 `$R2` 变量名之后是此对象在内存中的地址，然后是此特定类类型的一些输出。在本例中，它显示了与 `UITableViewController` 相关的详细信息，它是 `MainViewController` 的超类。`UITableViewController` 的内部变量也以更高的缩进级别显示。

*注意*：通常，当你没有源代码时，类的内部变量对最终用户是隐藏的。然而，Objective-C 的一个优点是 `lldb`（以及其他逆向工程工具）可以提取这些私有信息来重建类的内部布局。对于名称已从二进制文件中移除的 C 结构体则无法做到这一点。

如你所见，`p` 命令输出的核心内容与 `po` 命令不同。`p` 的输出取决于*类型格式化*：`lldb` 作者为 Objective-C、Swift 和其他语言中的每个（值得注意的）数据结构添加的内部数据结构。需要注意的是，Swift 的格式化随着每个 LLVM 版本的发布都在积极开发中，因此当你在自己的 Xcode 版本上尝试时，`MainViewController` 的 `p` 输出可能与你看到的不同。

幸运的是，如果你愿意，你有能力更改 `lldb` 的默认类型格式化器。在你的 `lldb` 会话中，输入以下内容：

```
(lldb) type summary add Signals.MainViewController --summary-string "Wahoo!"
```

你现在告诉 `lldb`，当你打印 `MainViewController` 类的任何实例时，只返回静态字符串 `"Wahoo!"`。`Signals` 前缀对于 Swift 类至关重要，因为 Swift 在类名中包含模块以防止命名空间冲突。现在使用 `lldb` 打印 `self`：

```
(lldb) p self
```

输出应类似于以下内容：

```
(lldb) (Signals.MainViewController) $R7 = 0x0000000132020a70 Wahoo!
```

`lldb` 会跨应用启动记住此格式化，因此在玩完 `p` 命令后请务必将其移除。可以通过以下方式完成：

```
(lldb) type summary clear
```

现在输入 `p self` 将恢复到 `lldb` 格式化作者创建的默认实现。类型格式化是一个广泛的主题，`lldb` 作者提供了一个很好的资源（[`lldb.llvm.org/use/variable.html`](https://lldb.llvm.org/use/variable.html)）来描述如何使用它。

*另一种*获取对象信息的方法是在源代码中插入 `dump` 命令。

在 *MainViewController.swift* 中，将：

```
print("\(self)")
```

替换为以下内容：

```
dump(self)
```

最后，构建并运行应用。`dump` 命令会打印对象的 `debugDescription` 以及其层次结构和变量的数据，有点像 `print`、`po` 和 `p` 输出的混合体。

## Swift 与 Objective-C 调试上下文

需要注意的是，调试程序时有两种调试上下文：非 Swift 调试上下文和 Swift 上下文。默认情况下，当你在 Objective-C 代码中暂停时，`lldb` 将使用非 Swift（Objective-C、C、C++）调试上下文；如果你在 Swift 代码中暂停，`lldb` 将使用 Swift 上下文。听起来很合理，对吧？

如果你突然暂停调试器（例如，如果你在 Xcode 中点击进程暂停按钮），`lldb` 将默认选择非 Swift 上下文。

确保你在上一节中创建的 GUI Swift 断点仍然启用，然后构建并运行应用。当断点命中时，在你的 LLDB 会话中输入以下内容：

```
(lldb) po [UIApplication sharedApplication]
```

`lldb` 会向你抛出一个恼人的错误：

```
error: <EXPR>:8:16: error: expected ',' separator
[UIApplication sharedApplication]
               ^
              ,
```

你是在 Swift 代码中暂停的，所以你在 Swift 上下文中。但你试图执行 Objective-C 代码。这行不通。同样，在 Objective-C 上下文中，对 Swift 对象执行 `po` 也不会起作用。

你可以使用 `-l` 选项选择语言来强制表达式使用 Objective-C 上下文。然而，由于 `po` 表达式映射到 `expression -O --`，你将无法使用 `po` 命令，因为你提供的参数在 `--` *之后*，这意味着你必须输入完整的 `expression`。在 `lldb` 中，输入以下内容：

```
(lldb) expression -l objc -O -- [UIApplication sharedApplication]
```

这里你告诉 `lldb` 使用 `objc` 语言表示 Objective-C。如果需要，你也可以使用 `objc++` 表示 Objective-C++。

`lldb` 现在将显示共享应用程序对象的内存位置。尝试在 Swift 中做同样的事情。既然你已经在 Swift 上下文中暂停，尝试使用 Swift 语法打印 `UIApplication` 引用，如下所示：

```
(lldb) po UIApplication.shared
```

你会得到与使用 Objective-C 上下文打印时相同的地址。通过输入 `c` 或 `continue` 恢复程序，然后突然暂停 Signals 应用。

从那里，按上箭头键调出你刚刚执行的相同 Swift 命令，看看会发生什么：

```
(lldb) po UIApplication.shared
```

同样，`lldb` 会很恼人：

```
error: <user expression 2>:1:15: property 'shared' not found on object of type 'UIApplication'
UIApplication.shared
```

记住，突然暂停会将 `lldb` 置于 Objective-C 上下文。这就是为什么当你试图执行 Swift 代码时会得到这个错误。

当你在调试器中暂停时，你应该始终注意 `lldb` 期望使用哪种语言。

## 用户定义变量

正如你之前所看到的，`lldb` 会在打印对象时自动为你创建局部变量。你也可以创建自己的变量。

从程序中移除所有断点，然后构建并运行应用。突然暂停调试器，使其默认为 Objective-C 上下文。从那里输入：

```
(lldb) po id test = [NSObject new]
```

`lldb` 将执行此代码，它创建一个新的 `NSObject` 并将其存储到 `test` 变量中。现在，在控制台中打印 `test` 变量：

```
(lldb) po test
```

你会得到类似以下的错误：




```
error: <user expression 4>:1:1: function 'test' with unknown type must be given a function type
test
^~~~
```

这是因为你需要在想要让 `lldb` 记住的变量前加上 `$` 字符。

在 `test` 前加上 `$` 重新声明：

```
(lldb) po id $test = [NSObject new]
(lldb) po $test
```

现在，`lldb` 会愉快地显示你新对象的内存位置和类型。这个变量是在 Objective-C 上下文中创建的。但如果你尝试从 Swift 上下文中访问它会发生什么？试试输入以下内容：

```
(lldb) expression -l swift -O -- $test
```

到目前为止一切顺利。现在尝试在这个 Objective-C 类上执行一个 Swift 风格的方法。

```
(lldb) expression -l swift -O -- $test.description
```

你会得到一个类似这样的错误：

```
error: <EXPR>:3:1: error: cannot find '$test' in scope
$test
^~~~~
```

如果你在 Objective-C 上下文中创建了一个 `lldb` 变量，然后切换到 Swift 上下文，不要期望一切都能“正常工作”，因为使用的是不同的上下文。

那么，在 `lldb` 中创建引用在实际情况下如何使用呢？你可以获取一个对象的引用并执行（以及调试！）你选择的任意方法。要看到实际效果，请使用 Xcode 的符号断点功能，在 `MainViewController` 的父视图控制器 `MainContainerViewController` 上创建一个符号断点，针对 `MainContainerViewController` 的 `viewDidLoad`。

在 Symbol 部分，输入以下内容：

```
Signals.MainContainerViewController.viewDidLoad
```

你的断点应该如下所示：

![](img/img19.png)

构建并运行应用程序。注意 Xcode 为你的符号创建了两个断点。它会首先停在 `@objc Signals.MainContainerViewController.viewDidLoad()`。这有点太早了。你可以点击 Xcode 中的继续按钮，或者在 `lldb` 窗口中输入 `c` 来继续执行。现在 Xcode 会在 Swift 上下文中的 `MainContainerViewController.viewDidLoad()` 处中断。从那里，输入以下内容：

```
(lldb) p self
```

由于这是你在 Swift 调试上下文中执行的第一个参数，`lldb` 会创建变量 `$R0`。通过在 LLDB 中输入 `c` 或 `continue` 来恢复程序执行。

*注意*：还记得上一章你看到编译器为你的断点创建合成的 getter 和 setter 吗？这里发生的是同样的事情。底层有一个 Objective-C 类，因为这段代码使用了 `UIKit`，并且 `MainContainerViewController` 是 `UIViewController` 的子类。所以，你的符号得到了两个匹配项。你可以在断点导航器中通过点击断点图标，或者在 `lldb` 控制台中输入 `breakpoint disable` 并提供 ID 号来禁用 `@objc` 版本。所以，如果主断点是 ID 1，那么两个子断点将是 ID 1.1 和 1.2。或者，只需记住在 Objective-C 断点处停止时输入 `continue`。

现在你无法通过使用 `self` 来引用 `MainContainerViewController` 的实例，因为执行已经离开了 `viewDidLoad()` 并继续处理更大更好的运行循环事件。

哦，等等，你还有那个 `$R0` 变量！你现在可以引用 `MainContainerViewController`，甚至可以执行任意方法来帮助调试你的代码。

在调试器中手动暂停应用程序，然后输入以下内容：

```
(lldb) po $R0.title
```

不幸的是，你得到：

```
error: use of undeclared identifier '$R0'
```

你突然停止了调试器！记住，LLDB 默认使用 Objective-C；你需要使用 `-l` 选项来保持在 Swift 上下文中：

```
(lldb) expression -O -l swift -- $R0.title
```

输出将类似于以下内容：

```
▿ Optional<String>
  - some : "Quarterback"
```

当然，这是视图控制器的标题，显示在导航栏中。

现在，输入以下内容：

```
(lldb) expression -l swift -- $R0.title = "💩💩💩💩💩"
```

通过输入 `c` 或点击 Xcode 中的播放按钮来恢复应用程序。

*注意*：要在你的 macOS 机器上快速访问便便表情符号，请按 *Command-Control-Space*。从那里，你可以通过搜索短语“poop”轻松找到正确的表情符号。

生活中的小事值得珍惜！

![](img/img20.png)

如你所见，你可以轻松地按需操作变量。

此外，你还可以在代码上创建断点，执行代码，并导致断点被命中。如果你正在调试某些东西，并想使用特定输入单步执行一个函数以查看其操作方式，这会很有用。

例如，你仍然在 `viewDidLoad()` 中有一个符号断点，所以尝试执行该方法来检查代码。暂停程序执行，然后输入：

```
(lldb) expression -l swift -O -- $R0.viewDidLoad()
```

什么也没发生。断点没有命中。怎么回事？事实上，`MainContainerViewController` *确实*执行了该方法，但默认情况下，`lldb` 在执行命令时会忽略任何断点。你可以使用 `-i` 选项禁用此选项。

在你的 `lldb` 会话中输入以下内容：

```
(lldb) expression -l swift -O -i 0 -- $R0.viewDidLoad()
```

`lldb` 现在会在你之前创建的 `viewDidLoad()` 符号断点处中断。这个策略是测试方法逻辑的好方法。例如，你可以实现测试驱动调试，通过给函数不同的参数来查看它如何处理不同的输入。这是测试复杂条件逻辑的好策略！

### 代码注入

你不仅限于在 `lldb` 中定义数据。你还可以通过 `lldb` 动态创建函数、类和方法！为了持久化这些值，你需要在代码/类前加上美元符号，就像你之前对 `test` 变量所做的那样。

这是一个使用 Swift 上下文创建可执行代码的示例：

```
(lldb) expression -l swift -- func $donothing() -> Int { return 4 }
(lldb) exp -l swift -- $donothing()
(Int) $R5 = 4
```

上面声明了一个名为 `donothing()` 的 Swift 函数，它返回值 4。检查这个函数时，它看起来完全适合可执行内存。

```
(lldb) exp -l swift -- $donothing
() $R6 = 0x0000000102e85770
(lldb) memory region 0x0000000102e85770
[0x0000000102e84000-0x0000000102e88000) r-x
```

再次强调，*这非常酷*。你不仅可以修改现有代码中的内存（就像使用断点一样），还可以将可执行代码注入到现有进程中。让这个想法沉淀一下；你将在即将到来的章节中使用这些知识来实现代码插桩……

### 类型格式化

`lldb` 的一个很好的选项是能够格式化基本数据类型的输出。这使得 `lldb` 成为学习编译器如何格式化基本 C 类型的绝佳工具。当你在汇编级别进行探索时，这是必须了解的，你将在本书后面进行。

首先，移除之前的符号断点。接下来，构建并运行应用程序，并突然暂停调试器以确保你在 Objective-C 上下文中。

在你的 `lldb` 会话中输入以下内容：

```
(lldb) expression -G x -- 10
```

这个 `-G` 选项告诉 `lldb` 你想要输出的格式。G 代表 *GDB 格式*。如果你不知道，GDB 是 `lldb` 之前的调试器。因此，这表示你指定的是 GDB 格式说明符。在这种情况下，使用 `x` 表示十六进制。

你会看到以下输出：

```
(int) $0 = 0x0000000a
```

这是十进制 10 以十六进制打印。哇！

但等等！还有更多！`lldb` 允许你使用简洁的简写语法来格式化类型。输入以下内容：

```
(lldb) p/x 10
```

你会看到与之前相同的输出。但这样输入少多了！

这对于学习 C 数据类型背后的表示非常有用。例如，整数 10 的二进制表示是什么？

```
(lldb) p/t 10
```




`/t` 指定了二进制格式。你将看到十进制数 10 在二进制下的样子。当你处理位域时，这可能特别有用。

那么负 10 呢？

```
(lldb) p/t -10
```

十进制 10 的二进制补码表示。很简洁！

那么 10.0 的浮点二进制表示呢？

```
(lldb) p/t 10.0
```

这可能会派上用场！

字符 'D' 的 ASCII 值是多少？

```
(lldb) p/d 'D'
```

啊，'D' 是 68！`/d` 指定了十进制格式。

最后，这个整数背后隐藏的缩写词是什么？

```
(lldb) p/c 2051829580
```

`/c` 指定了 `char` 格式。它将数字按二进制拆分为 8 位（1 字节）的块，并将每个块转换为一个 ASCII 字符。在这种情况下，它是一个 4 字符代码（FourCC），表示 `LoLz`。:]

完整的输出格式列表如下（摘自 GDB 在线文档（[`sourceware.org/gdb/onlinedocs/gdb/Output-Formats.html`](https://sourceware.org/gdb/onlinedocs/gdb/Output-Formats.html)））：

*   `x`：十六进制

*   `d`：十进制

*   `u`：无符号十进制

*   `o`：八进制

*   `t`：二进制

*   `a`：地址

*   `c`：字符常量

*   `f`：浮点数

*   `s`：字符串

如果这些格式对你来说还不够，你可以使用 `lldb` 的额外格式化器，尽管你将无法使用 GDB 的格式化语法。

`lldb` 的格式化器可以这样使用：

```
(lldb) expression -f Y -- 2051829580
```

这将给你以下输出：

```
(int) $0 = 4c 6f 4c 7a             LoLz
```

`lldb` 使用这些格式化器（摘自 `lldb` 在线文档（[`lldb.llvm.org/use/variable.html`](https://lldb.llvm.org/use/variable.html)））：

*   `B`：布尔值

*   `b`：二进制

*   `y`：字节

*   `Y`：带 ASCII 的字节

*   `c`：字符

*   `C`：可打印字符

*   `F`：复数浮点数

*   `s`：C 字符串

*   `i`：十进制

*   `E`：枚举

*   `x`：十六进制

*   `f`：浮点数

*   `o`：八进制

*   `O`：OSType

*   `U`：unicode16

*   `u`：无符号十进制

*   `p`：指针

## 关键点

*   `po` 命令，类似于 Swift 的 `print` 函数，允许你查看对象的 `description` 和 `debugDescription` 属性。

*   `p` 命令，类似于 Swift 的 `dump` 函数，提供关于对象内部结构的信息。

*   `lldb` 会话中的变量以 `$` 开头，并在整个会话期间有效。

*   使用 `expression -l <language> -O --` 在 `lldb` 中切换语言上下文。

*   当你使用 Xcode 中的按钮暂停调试器时，你很可能处于 Objective-C 上下文中。

*   你可以使用 `expression` 命令向应用程序添加函数和注入代码，而无需重新编译。

*   `expression` 支持使用 `-G` 的 `GDB` 类型格式化器，以及使用 `-f` 的其自身格式化器。

## 从这里走向何方？

拍拍自己的肩膀——这又是一轮关于 `expression` 命令能做什么的密集内容。尝试通过执行 `help expression` 来探索一些其他的表达式选项，看看你是否能弄清楚它们的作用。

# 第 6 章：线程、帧与单步调试

你已经学习了如何创建断点、如何打印和修改值，以及如何在调试器暂停时执行代码。但到目前为止，你对于如何在调试器中移动以及检查超出当前作用域的数据还一无所知。是时候解决这个问题了！

在本章中，你将学习当 `lldb` 暂停程序时，如何让调试器在代码中进进出出。

这是一项关键技能，因为你经常需要在进入或退出代码片段时，检查随时间变化的值。

## 栈基础

当计算机程序执行时，它将值存储在*栈*和*堆*中。两者各有优点。作为一名高级调试器使用者，你需要很好地理解它们的工作原理。现在，让我们简要了解一下栈。

你可能已经知道计算机科学中关于栈是什么的全部说辞。无论如何，值得回顾/复习一下进程在执行时如何跟踪代码和变量。

栈是一个 LIFO（后进先出）队列，存储着对当前正在执行的代码的引用。这种 LIFO 顺序意味着最近添加的内容会最先被移除。想象一摞盘子。在顶部添加一个盘子，它将是你第一个拿走的盘子。

*栈指针*指向当前栈顶。在盘子的类比中，栈指针指向那个顶部的盘子，告诉你从哪里取下一个盘子，或者将下一个盘子放在哪里。

将盘子的类比迁移到计算机内存中的栈，现在想象盘子有魔术贴并附着在天花板上。每次你在最后一个盘子上添加一个盘子，栈就会向下朝地板方向增长。

![](img/img21.png)

在此图中，高地址显示在顶部（0xFFFFFFFF），低地址显示在底部（0x00000000），表明栈是向下增长的。

你将在第 13 章“汇编与栈”中深入研究栈指针和其他寄存器，但在本章中，你将探索各种方法来单步调试栈上的代码。

## 检查栈帧

本章你将继续使用 Signals 项目。

在 Xcode 中打开 *Signals* 项目。接下来，为 `MainViewController` 的 `viewWillAppear(_:)` 函数添加一个符号断点。请务必注意函数签名中的空格，否则断点将不会被识别。你总是可以在 GUI 中判断是否匹配了符号，因为断点名称旁边的旗帜会被填充以显示它是活动的。如果断点旗帜只是一个轮廓，`lldb` 就没有找到匹配项，如果它看起来是禁用的，那么它就是禁用的。

```
Signals.MainViewController.viewWillAppear
```

![](img/img22.png)

或者，只需在 *MainViewController.swift* 文件的 `viewWillAppear` 签名上设置一个常规断点。

记住上一章的内容，如果你设置了一个符号断点，它会中断两次。构建并运行程序。我们希望在 Swift 上下文中中断，所以如果你在 Objective-C 上下文中中断了，输入 `c` 或点击恢复按钮。正如预期的那样，调试器将在 `MainViewController` 的 `viewWillAppear(_:)` 方法上暂停程序。接下来，查看 Xcode 左侧面板中的堆栈跟踪。如果你还没有看到它，请点击左侧面板中的 *Debug Navigator*，或者如果你使用的是默认的 Xcode 键映射，按 *Command-7*。

确保右下角的三个按钮都处于禁用状态。这些按钮有助于将堆栈函数过滤为仅包含你拥有源代码的函数。由于你正在学习公共和私有代码，你应该始终禁用这些按钮，以便看到完整的堆栈跟踪。

![](img/img23.png)

在 Debug navigator 面板中，将显示*堆栈跟踪*，显示*栈帧*列表，第一个是 `viewWillAppear(_:)`。紧随其后的是 Swift/Objective-C 桥接方法 `@objc MainViewController.viewWillAppear(_:)`。此方法是自动生成的，以便 Objective-C 可以访问 Swift 代码。这就是你设置符号断点时总是会命中的地方。

之后，有几个来自 `UIKit`(`Core`) 的 Objective-C 代码栈帧。再深入一点，你会看到一些属于 `CoreAnimation` 的 `C++` 代码。`C++` 帧的名称中有很多 `::`。再深入一些，你会看到几个包含 `CFRunLoop` 名称的方法，它们属于 `CoreFoundation`。最后，作为总结，是 *`main`* 函数（是的，Swift 程序仍然有一个 `main` 函数，只是对你隐藏了）。

你在 Xcode 中看到的堆栈跟踪是 `lldb` 在 Xcode 底层所做工作的美化打印版本。

在 `lldb` 控制台中，输入以下内容：

```
(lldb) thread backtrace
```



你会看到一个堆栈跟踪，就像在 Xcode 的调试导航器中看到的一样。如果你愿意，也可以直接输入 `bt`，效果相同。`bt` 实际上是一个不同的命令，你可以通过你的好帮手 `help` 来查看区别。

`bt` 和 `thread backtrace` 会显示整个堆栈跟踪，但你也可以探索单个栈帧。在 `lldb` 中输入以下内容：

```
(lldb) frame info
```

你会得到类似下面的输出：

```
frame #0: 0x0000000104a7edcc Signals`MainViewController.viewWillAppear(animated=false, self=0x0000000000000000) at MainViewController.swift:53
```

如你所见，此输出与 Xcode 调试导航器中的内容相符。使用 `lldb` 控制台可以让你更精细地控制想要查看的信息。请记住，Xcode 向你展示的很多内容，只是命令行中可以找到的东西的图形界面包装。

回顾一下调试导航器，你会看到一些从 0 开始并随着向下遍历*调用栈*而递增的数字。这个编号有助于你关联正在查看的*栈帧*。通过输入以下内容选择栈中的另一个 The request was rejected because it was considered high risk


最后，单步跳过和单步进入按钮还有一个很酷的技巧。你可以通过按住 `Control` 和 `Shift` 键的同时点击这些按钮，来手动控制不同线程的执行。

这将导致仅在调试器暂停的线程上单步执行，而其余线程保持暂停状态。如果你正在处理一些难以调试的并发代码，比如网络编程或涉及 Grand Central Dispatch 的代码，这将是你工具箱中一个非常实用的技巧。

当然，`lldb` 也有等效的命令行方式，可以通过控制台使用 `--run-mode` 选项，或者更简单地使用 `-m` 后跟相应的选项来实现相同的功能。

## 检查栈中的数据

`frame` 命令一个非常有趣的选项是 `frame variable` 子命令。这个命令会利用可执行文件头文件中找到的调试符号信息（如果你的应用被剥离了符号，则是 dYSM 文件……稍后会详细介绍），并将特定栈帧的信息转储到控制台。得益于调试信息，`frame variable` 命令可以轻松地告诉你函数中所有变量的作用域，以及使用适当选项时程序中的任何全局变量。

再次运行 Signals 项目，并确保你命中了 `viewWillAppear(_:)` 断点。接下来，如果你还没有在栈顶，请通过点击 Xcode 调试导航器中的顶部栈帧，或在控制台中输入 `frame select 0`，或使用 LLDB 的简写命令 `f 0` 来导航到栈顶。

然后，输入以下内容：

```
(lldb) frame variable
```

你将得到类似以下的输出：

```
(Bool) animated = false
(Signals.MainViewController) self = 0x0000000138f0a770 {
  UIKit.UITableViewController = {
    baseUIViewController@0 = {
      baseUIResponder@0 = {
        baseNSObject@0 = {
          isa = Signals.MainViewController
        }
      }
      _overrideTransitioningDelegate = 0x0000000000000000
      _view = some {
        some = 0x000000013a016e00 {
          baseUIScrollView@0 = {
            baseUIView@0 = {
              baseUIResponder@0 = {
... 等等 ...
```

这会转储当前栈帧和代码行可用的变量。它还会转储当前对象的所有实例变量，包括公共和私有的（如果可用）。

*注意*：`frame variable` 的一个快捷方式是 `v`。

如果你在 `frame variable` 后添加一个变量名，例如 `frame variable self`，那么它将只打印出那个特定的对象。就像 `p` 和 `po` 一样，有一个 `frame variable -O --`，快捷方式是 `vo`，它会打印变量的简化描述。

`p` 和 `v` 默认列出对象内的所有实例变量，而 `po` 和 `vo` 打印对象的简化描述。

请记住，`lldb` 必须根据它正在执行的表达式来编译代码。`vo` 不编译和执行代码，这使得当开发者只对转储对象信息感兴趣时，`lldb` 的速度可以显著提升。这就是为什么在过去的几年里，`vo` 在 Swift 调试中越来越受欢迎，因为它不需要编译代码。

总结一下：执行代码时使用 `po`，提取对象信息时使用 `vo`。

Xcode 也在其调试器窗口内部使用了 `frame variable`。作为细心的读者，你可能会注意到 `frame variable` 的输出也与控制台窗口左侧的 *变量视图* 面板中的内容相匹配。

如果尚未展开，请点击 Xcode 右下角的左侧图标来展开变量视图。你可以将 `frame variable` 的输出与变量视图进行比较。你可能会注意到，`frame variable` 实际上会比变量视图提供关于 Apple 私有 API 的实例变量的更多信息。

![](img/img28.png)

如你所见，这是在使用 Apple 框架时探索公共变量的一种非常吸引人的方式。

建议你自行查看 `frame variable` 的选项（通过 `help v`），并找到最适合你工作流程的输出格式。以下是一些突出的选项及其输出。

## 关键点

*   在 *栈追踪* 中，每一级被称为一个 *帧*。

*   `thread backtrace` 和 `frame info` 命令提供的信息与 Xcode 的调试导航器窗格类似。

*   `frame select` 允许你将 `lldb` 切换到栈追踪中的不同帧。

*   `run` 命令会重新启动你的应用程序，而无需重新编译它。

*   使用 `next` 命令使你的应用程序前进一行。

*   `step` 命令将单步进入一个函数。添加 `-a0` 开关可以单步进入非你代码的函数。

*   使用 `finish` 或 `thread return` 单步跳出一个函数。

*   `frame variable`、`v` 和 `vo` 都是将当前帧的信息转储到控制台的方法。

## 接下来去哪里？

在本章中，你探索了栈帧及其内容。你还学习了如何通过单步进入、跳出和跳过代码来导航栈。

`thread` 命令中有很多选项你还没有涉及。尝试使用 `help thread` 命令探索其中一些选项，看看是否能学到一些很酷的功能。

看看 `thread until` 和 `thread jump` 子命令，它们用于导航栈。你稍后会用到它们，但它们是很有趣的命令，所以现在就试试看它们能做什么吧！

# 第 7 章：镜像

如果你已经读到这里，那么你现在已经有了扎实的调试基础。你可以找到并附加到感兴趣的进程，高效地创建正则表达式断点以覆盖广泛的嫌疑代码，导航栈帧，并使用 `expression` 命令调整变量。

是时候通过 `lldb` 的强大功能来探索寻找感兴趣代码的最佳工具之一了。你已经见过它几次了，但在本章中，你将深入了解 `image` 命令。

`image` 命令是 `target modules` 子命令的别名。`image` 命令专门用于查询存在于 *模块* 中的代码信息。“模块”是可执行代码的通用术语，例如可执行文件或共享库。共享库的例子包括 iOS 的 UIKit 等框架，或 libSystem.B.dylib 等动态库。模块可以适用于磁盘上的共享库或加载到进程中的代码。

## 列出模块

你将继续使用 `Signals` 项目。在 Xcode 中启动该项目，然后在模拟器上构建并运行。

*注意*：你可能想知道为什么你一直运行在模拟器上而不是设备上。这只是因为更简单、更快。你不必担心证书权限、与设备的连接等问题。此外，希望你电脑上的处理器比手机上的更快，所以停止和启动应用程序不会花费那么长时间。如果你 *想* 在设备上运行，Signals 应用的大部分功能应该也能正常工作。请继续。

在任何时候，暂停程序并在 `lldb` 中输入以下内容：

```
(lldb) image list
```

这个命令列出了当前加载的所有模块。你会看到很多！对于这样一个在内存中运行的简单程序，所有这些模块都必须加载到进程中！

列表的开头应该看起来像下面这样：




## 使用 `image` 命令

```
[  0] 88B10840-E223-3B24-B89F-922AFF796077 0x00000001027ac000 /Users/lolz/Library/Developer/Xcode/DerivedData/Signals-bugxmcyqgcvqzfdfkgoztexuneae/Build/Products/Debug-iphonesimulator/Signals.app/Signals
[  1] 86A8BA48-8BB4-3B30-9CDA-051F73C74F44 0x0000000102a80000 /usr/lib/dyld
[  2] CC38080D-7C09-357A-B552-DB1B456781CE 0x00000001029dc000 /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/usr/lib/dyld_sim
[  3] 4597B93E-E778-3BB5-BB66-E4344A5F2FDB 0x00000001c7be2000 /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/usr/lib/libBacktraceRecording.dylib
[  4] 14F79286-A67E-30FE-B786-E5A978D6DB0D 0x00000001c7bf5000 /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/usr/lib/libMainThreadChecker.dylib
...
```

像其他一些命令一样，有一个 `-b` 开关可以使输出“简洁”。输入以下命令：

```
(lldb) image list -b
```

现在你只会得到每个模块的名称。

第一个模块是主可执行文件 `Signals`。第二个模块是*动态链接编辑器*，或者更简单地说，是 *`dyld`*。`dyld` 负责将任何代码加载到内存中，并在你的代码有机会开始运行之前执行代码。

你可以通过指定名称来过滤模块。在 `lldb` 中输入以下内容：

```
(lldb) image list Foundation
```

输出将类似于以下内容：

```
[  0] E14C8373-8298-3E74-AFC5-61DDDC413228 0x00000001806ea000 /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/System/Library/Frameworks/Foundation.framework/Foundation
```

这是查找所需模块信息的有用方法。输出有几个值得注意的部分：

1.  模块的 UUID 首先打印：`E14C8373-8298-3E74-AFC5-61DDDC413228`。UUID 对于查找符号信息很重要，并且唯一标识 Foundation 框架的版本。

2.  UUID 之后是加载地址：`0x00000001806ea000`。这标识了模块加载到可执行文件进程空间的位置。

3.  最后，你拥有模块在磁盘上位置的完整路径。

*注意*：某些模块可能不在它们声称的磁盘物理位置。这很可能是因为它们是 *dyld 共享缓存*（`dsc`）的一部分。`dsc` 将数百个——有时是数千个——共享库打包在一起。从 macOS Monterey 开始，Apple 不再在磁盘上包含分离的动态库，如果你不深入内存探索，就只剩下 `dsc` 可以探索。你将在本章末尾了解更多关于 `dsc` 的信息。

深入了解另一个常见模块 UIKit。在 `lldb` 中输入以下内容：

```
(lldb) image dump symtab -s address UIKit
Symtab, file = /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/System/Library/Frameworks/UIKit.framework/UIKit, num_symbols = 3 (sorted by address):
               Debug symbol
               |Synthetic symbol
               ||Externally Visible
               |||
Index   UserID DSX Type            File Address/Value Load Address       Size               Flags      Name
------- ------ --- --------------- ------------------ ------------------ ------------------ ---------- ----------------------------------
[    0]      0     Data            0x0000000000000fc8 0x00000001ac4ebfc8 0x0000000000000030 0x001e0000 UIKitVersionString
[    1]      1     Data            0x0000000000000ff8 0x00000001ac4ebff8 0x0000000000000008 0x001e0000 UIKitVersionNumber
```

这会转储 UIKit 的所有符号表信息。记住，从代码的角度来看，UIKit 是私有 *UIKitCore* 模块的包装器。如你所见，由于 Mac Catalyst 的代码共享，UIKit 模块不包含很多符号。对 UIKitCore 重复相同的操作：

```
(lldb) image dump symtab UIKitCore -s address
```

输出多得让你应接不暇！由于 `-s address` 参数，此命令按每个函数的地址对输出进行排序。上面的 `lldb` 命令相当于通过 `nm` 转储符号表信息，但不同的是，它在内存中发生。*虽然不适用于 iOS 模拟器共享库，但这很方便，因为你无法在打包到* *`dsc`* *中的库上运行* *`nm`* *命令，因为* *`nm`* *期望磁盘上有一个实际的文件。*

`image dump` 输出包含很多有用的信息，但滚动浏览 UIKitCore 的整个符号表可能会让你眼睛疼。你需要一种有效查询 UIKitCore 模块的方法。

*`image lookup`* 命令非常适合缩小搜索范围。在 `lldb` 中输入以下内容：

```
(lldb) image lookup -n "-[UIViewController viewDidLoad]"
```

你将得到类似于以下内容的输出：

```
1 match found in /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/System/Library/PrivateFrameworks/UIKitCore.framework/UIKitCore:
        Address: UIKitCore[0x00000000004b9278] (UIKitCore.__TEXT.__text + 4943316)
        Summary: UIKitCore`-[UIViewController viewDidLoad]
```

这会转储仅与 `UIViewController` 的 `viewDidLoad` 实例方法相关的信息。`-n` 选项搜索*函数或符号*。在这台计算机上，`viewDidLoad` 方法位于磁盘上 UIKitCore 文件的偏移量 `0x00000000004b9278` 处，并在 UIKitCore 的 `UIKitCore.__TEXT.__text` 段中找到。`__TEXT.__text` 段是可执行代码通常所在的 R-X 映射内存段。你将在本书的“底层”部分了解 Mach-O 组件。

输入完整的 `-[UIViewController viewDidLoad]` 方法可能有点乏味，而且这只能转储你已经知道符号名称的方法。

这就是正则表达式再次发挥作用的地方。`-r` 选项允许你执行正则表达式查询。在 `lldb` 中输入以下内容：

```
(lldb) image lookup -rn UIViewController
```

这不仅会转储所有包含“UIViewController”的方法，还会输出像 `UIViewControllerBuiltinTransitionViewAnimator` 这样的结果，因为它包含“UIViewController”。你可以像设置断点时一样，聪明地使用正则表达式查询，只输出 `UIViewController` 方法。在 `lldb` 中输入以下内容：

```
(lldb) image lookup -rn '\[UIViewController\ '
```

这很好，但类别呢？它们的形式是 `(+|-)[UIViewController(CategoryName) methodName]`。搜索所有 `UIViewController` 类别方法：

```
(lldb) image lookup -rn '\[UIViewController\('
```

搜索 Objective-C 类名后紧跟的左括号，会返回该特定类的类别方法。这不仅会打印公共和未记录的 API，还会给你提示 `UIViewController` 类从其父类覆盖的方法。

*注意*：当搜索结果很多时，`image lookup` 的输出可能有点难以阅读。在接下来的章节中，你将研究如何通过命令别名和使用 `lldb` 的脚本桥接接口来操作 `lldb` 以提高可读性。你可以通过以下命令体验一下“漂亮”输出的样子：




```
script print("\n".join([i.GetSymbol().GetName() + "\n" for i in lldb.target.FindGlobalFunctions("\[UIViewController\(", 0, lldb.eMatchTypeRegex)]))
```

你也可以通过在搜索查询的末尾附加模块名称，将搜索范围限制在特定模块中。如果你想查看 `UIKitCore` 中所有 `viewDidLoad` 的实现，可以输入以下命令：

```
(lldb) image lookup -rn viewDidLoad\]$ UIKitCore
```

使用正则表达式语法，上述命令会查找任何 `viewDidLoad` 方法。`\]$` 语法规定了符号名称的最后一个字符是右方括号。这是一个很好的补充，因为 Objective-C 块（block）可以在 `viewDidLoad` 方法中实现。当这种情况发生时，块函数的符号名称将是创建该块的函数的符号名称，后跟 `__block_invoke` 短语，如果函数中实现了多个块，则还会附加一个递增的数字。

*注意*：关于 `lldb` 的命令接口，在模块中搜索代码（`image lookup`）与在模块中设置代码断点（`breakpoint set`）之间存在细微差别。如果你想搜索 `Commons` 框架中所有符号包含 `_block_invoke` 短语的块，你会使用 `image lookup -rn _block_invoke Commons`。如果你想为 `Commons` 框架中的每个块设置一个*断点*，你会使用 `rb appendSignal.*block_invoke -s Commons`。请注意 `-s` 参数与空格的区别。

*Note*: 值得一提的是，私有符号的名称可能会从共享库的代码中被剥离。私有符号是指无法从另一个模块链接的符号——即由 Swift 中的 `private` 关键字或 C 中的 `static` 符号声明所规定。私有符号名称出现在符号表中，暗示了 Apple 并未费心去移除它。如果 `lldb` 可以推断出某个地址处的符号，但找不到它的名称，`lldb` 会将该符号命名为 `___lldb_unnamed_symbol<Counter>$$<Module>`，其中 `Counter` 对于模块中每个未知的符号名称都会递增。通过 `image lookup -rn ___lldb` 可以查看有多少被剥离的私有符号。

## Swift 符号命名

Swift 与 C++ 类似，会根据源代码的上下文/属性生成修饰后的符号名称。编译一个简单的 C 文件，然后将其与 Swift 进行比较，最能说明这一点。在终端中，编译并查看 C 代码中的一个函数：

```
% echo "void somefunction(void) {}" > /tmp/mangling_test.c
% clang -o /tmp/mangling_test /tmp/mangling_test.c -shared
% nm /tmp/mangling_test
```

如果一切顺利，`nm` 会给你这样的输出：

```
0000000000003fb4 T _somefunction
```

`nm` 命令读取嵌入在二进制文件中的符号表，其中包含 `_somefunction`。所有 C 编译器通常都会在函数名称前添加下划线作为其符号，这是很常见的。注意 `somefunction` 在 C 源代码和符号表中看起来是一样的。

现在，在终端中，比较 Swift 如何生成相同的函数名称：

```
% echo "func somefunction() {}" > /tmp/mangling_test.swift
% swiftc -o /tmp/mangling_test /tmp/mangling_test.swift -emit-library
% nm /tmp/mangling_test
```

这一次，`nm` 会给你更长的输出：

```
0000000000003fb0 t _$s13mangling_test12somefunctionyyF
0000000000003fb4 s ___swift_reflection_version
```

生成的符号现在被命名为 `_$s13mangling_test12somefunctionyyF`。模块名称 `mangling_test` 被包含在 `somefunction` 符号中。除了下划线之外，名称开头还出现了 *`$s`* 子字符串，暗示该符号*可能*是使用稳定的 Swift ABI 编译的。

要查看未修饰的名称，可以将输出通过管道传递给 `swift-demangle` 命令，如下所示：

```
% nm /tmp/mangling_test | xcrun swift-demangle
```

现在，`swift-demangle` 会撤销所有的修饰：

```
The request was rejected because it was considered high risk


以下是从 UIKitCore 中提取的一些有趣 API，用于检查 Objective-C 对象的内容：

*   `-[NSObject(IvarDescription) _ivarDescription]` 可以转储用于存储 Objective-C 属性值的原始实例变量。

*   `-[NSObject(IvarDescription) _propertyDescription]` 列出该类的属性声明。

*   `-[NSObject(IvarDescription) _shortMethodDescription]` 列出该类实现的方法。

*   `-[NSObject(IvarDescription) _methodDescription]` 列出该类实现的方法，并递归列出其父类的方法。

你也可以使用 API 来检查 `UIViews` 和 `UIViewController` 的层级结构：

*   `-[UIViewController _printHierarchy]` 从 UIViewController 的角度打印整个视图层级。

*   `+[UIViewController _printHierarchy]` 打印整个视图层级。

请记住，这些 API 是以 Objective-C 为中心的，因此如果你不在 Objective-C 栈帧中执行它们，请务必使用 Objective-C 上下文。

为了好玩，在 Signals 项目中执行以下命令：

```
(lldb) exp -lobjc -O -- [[UIApplication sharedApplication] _ivarDescription]
```

你会得到大量输出，因为 `UIApplication` 在幕后持有许多实例变量。仔细扫描，找到你感兴趣的内容。

例如，持有对名为 `UIGestureEnvironment` 的类引用的私有 `__gestureEnvironment` 变量似乎很有趣。

你可以利用所学知识，使用以下命令转储关于此类的信息：

```
(lldb) image lookup -rn UIGestureEnvironment
```

深入任何你感兴趣的兔子洞，并使用 `-[NSObject _shortMethodDescription]` 和 `-[NSObject _ivarDescription]` 来探索 Objective-C 类的私有引用。

## Dyld 共享缓存

在处理所有这些共享库时，你可能注意到一些奇怪的地方。打开终端并输入以下命令：

```
% cd /tmp
% touch some_program.swift
% swiftc some_program.swift -framework CoreAudio
```

这将创建一个不执行任何操作的 Swift 命令行可执行文件——相当于 C 语言中的 `int main() { return 0; }`——并链接 CoreAudio 框架。验证 CoreAudio 是否链接到 `swift_program`：

```
% otool -L some_program
```

`otool` 命令应报告类似以下内容：

```
some_program:
  /usr/lib/libobjc.A.dylib (compatibility version 1.0.0, current version 228.0.0)
  /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1319.0.0)
  /System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio (compatibility version 1.0.0, current version 1.0.0)
```

`otool` 的 `-L` 选项显示在 `some_program` 的 Mach-O 头中找到的所需动态依赖库列表。

在 macOS 或任何最新版本的 iOS 中，你将无法在磁盘上找到这些库，这使得很难深入挖掘它们以获取更多有趣的方法名和对象属性。

```
% ls /usr/lib/libobjc.A.dylib
ls: /usr/lib/libobjc.A.dylib: No such file or directory
% ls /usr/lib/libSystem.B.dylib
ls: /usr/lib/libSystem.B.dylib: No such file or directory
% ls /System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio
ls: /System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio: No such file or directory
```

这是因为 Apple 将这些库/框架从它们预期的位置移动到了 *dyld 共享缓存* 或 *dsc* 中。这相当于一个“超级库”，在加载进程时提供了显著的优化提升。

`dsc` 的问题在于，你经常想要探索这些动态库，但如果它们被打包到一个似乎在每个主要操作系统版本中都会变化的结构中，你就无法做到。你可以探索几种解决方案来内省 `dsc` 中的单个库：

1.  使用 `lldb`。`lldb` 了解 `dsc` 格式，允许你快速查询已加载库的信息。

2.  使用公共/私有工具提取 `dsc` 共享库代码，以便你可以在磁盘上重新检查它们。虽然 `dyld` 在 Apple 的开源网站上可用（[`opensource.apple.com/tarballs/dyld/`](https://opensource.apple.com/tarballs/dyld/)），但 Apple 在发布当前实现方面经常滞后。你也可以查看由 @blacktop__（[`twitter.com/blacktop__`](https://twitter.com/blacktop__)）创建的 ipsw（[`github.com/blacktop/ipsw`](https://github.com/blacktop/ipsw)）工具。

### 无需第三方工具提取共享库

Apple 从大约 Big Sur 开始就在 `/usr/lib/dsc_extractor.bundle` 位置提供了一个特殊的 bundle。你可以链接到这个 bundle，并使用公开导出的符号 `dyld_shared_cache_extract_dylibs_progress` 来提取 `dsc` 库。

C 函数签名如下：

```
extern int
dyld_shared_cache_extract_dylibs_progress(const char* shared_cache_file_path,
                                          const char* extraction_root_path,
                                          void (^progress)(unsigned current, unsigned total));
```

你可以使用 `dlopen`/`dlsym` API 来链接和调用此函数。你将在本书的“底层”部分了解更多关于这些 API 的信息。

以下是加载 bundle 并调用 `dyld_shared_cache_extract_dylibs_progress` 函数的 Swift 代码。此代码也可在本书的材料下载中找到：

```
import Foundation

typealias extract_dylibs = @convention(c) (
  UnsafePointer<CChar>?,
  UnsafePointer<CChar>?, ((UInt32, UInt32) -> Void)?) -> Int32

if CommandLine.argc != 3 {
  print("\(String(utf8String: getprogname()) ?? "") <cache_path> <output_path>")
  exit(1)
}

guard let handle = dlopen("/usr/lib/dsc_extractor.bundle", RTLD_NOW) else {
  print("Couldn't find handle")
  exit(1)
}

guard let sym = dlsym(
  handle, "dyld_shared_cache_extract_dylibs_progress") else {

  print("Can't find dyld_shared_cache_extract_dylibs_progress")
  exit(1)
}

let extract_dylibs_func = unsafeBitCast(
  sym, to: extract_dylibs.self)
let err = extract_dylibs_func(CommandLine.arguments[1],
                              CommandLine.arguments[2])
 { cur, total in
    print("\(cur)/\(total)")
}

if err != 0 {
  print("Something went wrong")
  exit(1)
} else {
  print("success! files written at \"\(CommandLine.arguments[2])\"")
}
```

将此代码放入名为 `dsc_extractor.swift` 的文件中，然后运行以下命令：

```
% swiftc dsc_extractor.swift
```

这将生成 `dsc_exctractor` 可执行文件。该工具需要两个参数：

1.  dyld 共享缓存（`dsc`）文件的路径。

2.  输出路径，用于写入提取的 `dsc` 库内容。

然后你可以使用 `nm` 和 `otool` 来检查它生成的库，而无需将它们链接到应用程序并使用 `lldb`。

例如，使用以下命令运行它：

```
% dsc_extractor /System/Volumes/Preboot/Cryptexes/OS/System/Library/dyld/dyld_shared_cache_arm64e /tmp/dsc_payload
```

如果你尚未更新到 macOS Ventura，那么你可能在 `/System/Volumes/Preboot/Cryptexes/OS/System/Library/dyld/` 文件夹中没有共享缓存。请尝试以下位置：

```
% dsc_extractor /System/Library/dyld/dyld_shared_cache_arm64e /tmp/dsc_payload
```

如果你的终端提示找不到 `dsc_extractor`，请重试，但在命令开头添加 `./` 以提醒终端在此目录中查找。

*注意*：Apple 一直在移动 dyld 共享缓存文件，作为从 x86 迁移过程中清理文件系统的一部分。在 Ventura 中，缓存移动到了 `/System/Volumes/Preboot/Cryptexes/OS/System/Library/dyld/dyld_shared_cache_arm64e`。根据你阅读本文的时间，它可能已经再次移动。如果你找不到它并需要帮助，可以在本书的 Kodeco 论坛中询问。



*注意*：作者在配备 `arm64e` CPU 变体的 M1 Macbook Air 上创建了上述程序。你将在汇编部分了解更多关于此 CPU 架构的信息。请注意，所有 macOS 安装都包含 `arm64e` 和 `x86_64` dyld 共享缓存文件。

## 关键点

*   `image` 是 `target modules` 子命令的别名，允许你检查应用程序加载的库。

*   使用 `image lookup -n` 按名称搜索模块。添加 `-r` 标志还可以使用正则表达式语法来缩小搜索范围。

*   Swift 符号会被编译器修饰，但遵循一定的模式，因此你仍然可以使用正则表达式来匹配它们。

*   在 `lldb` 中使用 `language swift demangle` 来反修饰符号，或在终端中使用 `xcrun swift-demangle`。

*   使用 `image lookup` 在 Apple 的代码中搜索可能有助于调试的未记录方法。

*   Apple 将库组合成共享缓存，但你可以提取并检查单个库。

## 接下来去哪里？

本章中的许多挑战可以帮助你对符号探索产生兴趣：

*   使用 `image lookup` 找出在 Signals 模块中查找所有 Swift 闭包的模式。一旦你做到了这一点，就在 Signals 模块中的每个 Swift 闭包上创建一个断点。你如何为特定文件中的所有 Swift 闭包创建断点？

*   使用 `image lookup` 命令找出哪个 `UIKitCore` 方法包含最多的 Objective-C 块。

*   查看可以在 `didSet`/`willSet` 属性辅助方法或 `do`/`try`/`catch` 块上停止的 Swift 代码。你能使用正则表达式模式来停止此类代码吗？

*   使用 `image lookup -rs "Notification$" UIKitCore` 转储所有你可以通过 `UIKitCore` 观察到的 `NSNotification` 名称，并查看是否有任何有趣的未记录名称值得尝试。

## 需要另一个挑战吗？

使用私有的 `UIKitCore` `NSObject` 类别方法 `_shortMethodDescription` 以及你的 `image lookup -rn` 命令，附加到 `SpringBoard` 进程并搜索负责在状态栏左上角显示时间的类。请记住，你需要禁用 SIP。将该类的值更改为更有趣的内容。深入子视图，看看你是否可以使用迄今为止提供的工具找到它。

![](img/img29.png)

# 第 8 章：观察点

你已经学习了如何在可执行代码上创建断点；即具有读取和执行权限的内存。但仅使用断点会遗漏调试的一个重要组成部分——你可以监控指令指针何时执行某个地址，但使用断点无法监控内存何时被读取或写入。你无法监控堆上实例化的 Swift 对象的值变化，也无法监控对内存中特定地址（例如，硬编码字符串）的读取。这就是*观察点*发挥作用的地方。

观察点是一种特殊类型的断点，可以监控对内存中特定值的读取或写入，并且不像断点那样仅限于可执行代码。然而，使用观察点存在限制：每个架构允许的观察点数量有限（通常为 4 个），并且“监视”的内存大小通常上限为 8 字节。

## 观察点最佳实践

与所有调试技术一样，观察点是调试工具箱中的另一个工具。你可能不会经常使用这个工具，但在某些情况下它可能*极其*有用。观察点非常适合：

*   当你不知道属性是如何被设置的（即通过直接 ivar 访问、Swift `inout` 参数初始化、Objective-C 属性设置方法、Swift 属性设置方法、硬编码偏移访问或其他方法）时，跟踪已分配的 Swift/Objective-C 对象。

*   监控硬编码字符串何时被使用，例如在 `print`/`printf`/`NSLog`/`cout` 函数调用中。

*   监控特定类型汇编指令的指令指针。

当值被*设置*时，你应该使用观察点。你将在接下来的章节中了解另一个工具 `MallocStackLogging` 环境变量，用于监控对象何时被*分配*。

### 断点的局限性

观察点非常适合发现特定内存何时被读取或写入。一个实际的例子是，当一个实例变量被写入先前从堆分配的实例时，例如在 Objective-C/Swift 类实例中。

幸运的是，在 Swift 中，你无法直接访问实例变量。访问是通过编译器生成的设置方法进行门控的！此外，Swift 还为你提供了 `didGet` 和 `didSet` 方法，如果你有源代码可以增强，这为在 Swift 属性上使用观察点提供了一个有吸引力的替代方案。

同样的特性并未延续到 C/ObjC/ObjC++ 系列，其中内存中的值可以直接通过实例变量、通过属性设置方法，甚至通过直接内存访问进行修改。

不幸的是，即使 Swift 带来了所有的安全性，在 Swift 中仍有一些边缘情况，设置断点不会被使用，例如 `inout` 函数修改底层 ivar。以以下代码为例：

```
class SomeClass {
  var heresAVariable: Int = 0
}

func modifyVal(_ i : inout Int) { i = 4 }

var c = SomeClass()
modifyVal(&c.heresAVariable)
```

设置 `(lldb) rb setter` 断点不会在这里停止！生成的汇编代码将计算 `heresAVariable` 的偏移量并直接写入该内存。这意味着你不能总是依赖 Objective-C 的 `set{PropertyName}:` 断点语法或 Swift 的 `{Module}.{Class}.{Property}.setter` 方法来捕获可写内存被设置的情况！

## 查找属性的偏移量

你将探索如何使用观察点代替断点来捕获单例上特定的内存写入。

打开本章起始目录中的 *Signals* 应用程序并构建运行程序。

运行后，暂停应用程序并转到 `lldb` 控制台。输入以下内容：

```
(lldb) language objc class-table dump UnixSignalHandler -v
```

这将转储 `UnixSignalHandler` 的 Objective-C 类布局。输出将类似于以下内容：

```
isa = 0x100acc5d8 name = UnixSignalHandler instance size = 56 num ivars = 4 superclass = NSObject
  ivar name = source type = id size = 8 offset = 24
  ivar name = _shouldEnableSignalHandling type = bool size = 1 offset = 32
  ivar name = _signals type = id size = 8 offset = 40
  ivar name = _sharedUserDefaults type = id size = 8 offset = 48
  instance method name = initPrivate type = @16@0:8
  instance method name = appendSignal:sig: type = v28@0:8^{__siginfo=iiiiIi^v(sigval=i^v)q[7Q]}16i24
  instance method name = setShouldEnableSignalHandling: type = v20@0:8B16
 ...
```

查看名为 `_shouldEnableSignalHandling` 的 ivar，它是一个 `bool` 类型，偏移量为 32 字节，大小为 1 字节（是的，一个字节，*不是*一个比特）。

这意味着如果你知道 `UnixSignalHandler` 类的实例在堆上的位置，你可以将该地址加上 32 字节来获取该 `UnixSignalHandler` 实例中 `_shouldEnableSignalHandling` 的存储位置。

*注意*：`lldb` 命令 `language objc class-table dump` 在 Swift 类上并不像它可能做到的那样完善……即使在 Apple 平台上，Swift 类继承自 Objective-C 类。你可以尝试使用 `dsdump` 工具（[`github.com/DerekSelander/dsdump`](https://github.com/DerekSelander/dsdump)），这是一个用于在 Swift 代码中查找偏移量的最新 `class-dump` 工具。

现在你知道了在实例上查找 `_shouldEnableSignalHandling` ivar 的偏移量，是时候找到 `UnixSignalHandler` 单例的实例了。在 Xcode 中：

![](img/img30.png)




# 点击调试控制台顶部的 *Debug Memory Graph* 按钮。

# 选择 *Signals* 项目，然后选择 *Commons* 框架（该框架负责实现 `UnixSignalHandler`）。

深入查看，你将在 Xcode 中直观地看到 `UnixSignalHandler` 的实例及其内存地址。请注意下图，Xcode 提供了多种方式来查看对象的内存地址：它位于左侧的调试导航器中、顶部的面包屑指示器中，以及右侧窗格的 *Memory Inspector* 中。

![](img/img31.png)

一旦找到实例，请将 `UnixSignalHandler` 的内存地址复制到剪贴板或记在某处。

在我这个特定的 Signals 程序实例中，我可以看到 `UnixSignalHandler` 的单例实例的堆地址值以 `0x600002ce8940` 开头，但请注意你的地址会有所不同。

*注意*：我们提供的调试脚本可能比 Xcode 目前能提供的调试体验更好，不过我们不在此过多赘述。如果你不喜欢刚才执行的所有 GUI 点击操作，请查看附录 C：“实用 Python 脚本”中的 *search* 命令。该命令可以枚举 Swift/Objective-C 类的堆，并拥有一些 Xcode GUI 等效功能所缺乏的额外特性。

通过 `lldb`，将你的实例值加上 32，以找到 `_shouldEnableSignalHandling` 实例变量的位置。使用 `lldb` 的 `p/x`（打印十六进制）命令将输出格式化为十六进制。

```
(lldb) p/x 0x600002ce8940 + 32
```

`lldb` 返回 `(long) $0 = 0x0000600002ce8960`，这就是我们感兴趣的位置。是时候为它设置一个监视点（watchpoint）了！

现在你可以使用 `watchpoint set` 来放置监视点。如果你使用 `lldb` 进行内存计算，正确的地址已存储在 `lldb` 刚刚为你创建的变量中。在上面的例子中，它是 `$0`。如果你是手动计算内存偏移量，请使用你计算出的 `UnixSignalHandler` 偏移值。

```
(lldb) watchpoint set expression -s 1 -w write -- $0
```

这会创建一个新的监视点，它监控从地址 `0x0000600002ce8960` 开始的 1 字节范围（得益于 `-s 1` 参数），并且仅在值被设置时停止（`-w write`）。

*`-w`* 参数可以设置为以下值：

*   `read`：当值被读取时触发。

*   `write`：当值被写入时触发。

*   `read_write`：当值被读取或写入时触发。

现在，`lldb` 中的监控机制已经设置好，可以监视这个变化了。接下来，你将通过 Signals 应用的 GUI 来触发写入操作。如果应用仍处于暂停状态，请恢复它，然后点击 Playbook `UISwitch` 按钮。

![](img/img32.png)

Signals 应用将被挂起。请查看 Xcode 左侧的堆栈跟踪，了解程序是如何被停止的。

![](img/img33.png)

## Xcode GUI 监视点等效操作

Xcode 提供了用于设置监视点的 GUI。你可以通过在 `UnixSignalHandler` 单例的创建方法上设置断点，然后通过 GUI 设置监视点，来执行与上述方法等效的操作。但首先，你需要删除刚刚创建的监视点。

在 `lldb` 中，删除监视点，然后恢复执行：

```
(lldb) watchpoint delete
About to delete all watchpoints, do you want to do that?: [Y/n] Y
All watchpoints removed. (1 watchpoints)
(lldb) c
```

在 Signals 程序中，确保 Playbook `UISwitch` 被拨回开启状态。开启后，导航到 *UnixSignalHandler.m*，在返回单例实例的 `sharedHandler` 构造函数末尾设置一个 GUI 断点。该行代码为 `return sharedSignalHandler;`。

由于你在一个监控断点并引用该代码的回调函数上添加了断点，程序控制权应该会暂停。如果没有，请确保你的 Playbook `UISwitch` 处于活动状态。

一旦程序控制权暂停，请确保你的 *Variables View* 可见。该视图的开关位于 Xcode 的右下角。

![](img/img34.png)

在变量视图中，展开 *sharedSignalHandler* 实例，然后右键点击 *_shouldEnableSignalHandling* 变量。选择 *Watch* *_shouldEnableSignalHandling*。

![](img/img35.png)

现在，移除 GUI 断点，你刚才只是用它来在正确的堆栈帧中暂停应用。通过 Xcode 或 LLDB 恢复程序控制权。通过再次点击应用中的 Playbook `UISwitch` 来测试新创建的监视点。每次你切换开关，应用都会在 `_shouldEnableSignalHandling` 值被设置的那一行暂停。

### 其他监视点小知识

幸运的是，监视点的语法与断点的语法非常相似。你可以像使用 `lldb` 的断点语法一样，对它们进行 `delete`（删除）、`disable`（禁用）、`enable`（启用）、`list`（列出）、`command`（命令）或 `modify`（修改）操作。

其中更有趣的是 `command` 和 `modify` 操作。使用 `modify` 可以添加一个条件，仅当条件为 `true` 时才触发监视点。`command` 操作允许你在监视点被触发时执行一个独特的命令。

例如，如果你希望上面的监视点仅在新值被设置为 0 时才停止。

首先，找到要修改的监视点 ID：

```
(lldb) watchpoint list  -b
```

这表示以“简短”（`-b`）格式列出所有监视点。`lldb` 会返回关于所有当前监视点的信息：

```
Number of supported hardware watchpoints: 4
Current watchpoints:
Watchpoint 2: addr = 0x60000161be60 size = 1 state = enabled type = w
```

你可以看到监视点 ID 是 *2*。然后修改监视点 ID 2：

```
(lldb) watchpoint modify 2 -c '*(BOOL*)0x60000161be60 == 0'
```

这将修改监视点 ID 2，使其仅在 `_shouldEnableSignalHandling` 的新值被设置为 `false` 时才停止。

如果你在上面的例子中省略监视点 ID（即 2），你的修改将应用于进程中每个有效的监视点。

在结束本章之前，再举一个例子！你不必在 `_shouldEnableSignalHandling` 被设置为 0 时有条件地停止，而是可以简单地让 `lldb` 在每次它被设置时都打印堆栈跟踪。

使用 `modify` 子命令而不提供任何新条件，以移除所有监视点条件：

```
(lldb) watchpoint modify 2
```

这会移除你之前创建的条件。现在添加一个命令来打印回溯信息，然后继续执行。

```
(lldb) watchpoint command add 2
Enter your debugger command(s).  Type 'DONE' to end.
> bt 5
> continue
> DONE
```

监视点现在将不再有条件地停止，而是会在 `lldb` 控制台中打印前五个堆栈帧，然后继续执行。

一旦你厌倦了看到所有这些输出，你可以通过输入以下命令来移除此命令：

```
(lldb) watchpoint command delete 2
```

以上就是监视点的全部要点！

## 关键点

*   监视点可以监控内存地址的 `read`（读取）、`write`（写入）或 `read_write`（读写）操作。

*   `watchpoint` 命令具有与断点类似的子命令，例如：`list`（列出）、`delete`（删除）和 `disable`（禁用）。

*   使用 `watchpoint modify` 来添加条件，控制监视点应触发的频率。

*   当你希望监视点触发时执行的操作不仅仅是暂停代码执行时，请使用 `watchpoint command`。

*   你一次最多只能使用四个监视点。

*   当你追踪一个似乎在其正式访问方法之外发生变化的变量时，监视点非常有用。

*   使用 `class-table dump` 查找对象实例中变量的内存地址。

## 接下来去哪里？




观察点对于那些理解可执行文件在内存中布局的人来说，往往能发挥出色的作用。这种布局被称为 Mach-O，将在“底层”部分详细讨论。将这些知识与观察点结合，你就可以监视字符串何时被引用，或者静态指针何时被初始化，而无需在运行时费力地追踪这些位置。

但目前，只需记住，当你需要追踪某些东西是如何变化的，而你的断点又没有任何结果时，你有一个很棒的工具可以使用。

# 第 9 章：持久化与自定义命令

了解了观察点之后，你现在对 `lldb` 内的基本工作流程有了坚实的基础，但还有两个问题尚未解决：持久化你的 `lldb` 命令以及为它们创建快捷方式！

在本章中，你将学习如何创建简单的自定义命令，并将它们保存以供未来的 `lldb` 会话使用！

## 持久化……如何实现？

每当 `lldb` 被调用时，它都会在几个目录中搜索特殊的初始化文件。如果找到，这些文件将在 `lldb` 启动后、但在 `lldb` 附加到进程之前立即加载到 `lldb` 中。如果你试图在初始化文件中执行任意代码，这是一个重要的细节。

你可以使用这些文件来指定设置或创建自定义命令，以完成你的调试任务。

`lldb` 在以下位置搜索初始化文件：

1.  `~/.lldbinit-[context]`，其中 `[context]` 如果你使用 Xcode 调试，则为 `Xcode`；如果你使用命令行版本的 `lldb`，则为 `lldb`。

    例如，如果你希望某些命令仅在终端中调试时的 `lldb` 中可用，你会将内容添加到 `~/.lldbinit-lldb`；而如果你希望某些命令仅对 Xcode 可用，则使用 `~/.lldbinit-Xcode`。

2.  接下来，`lldb` 搜索 `~/.lldbinit` 中的内容。这是大多数逻辑的理想文件，因为你希望在 Xcode *和* 终端会话的 `lldb` 中都使用这些命令。

3.  最后，`lldb` 将搜索它被调用的目录。不幸的是，当 Xcode 启动 `lldb` 时，它会在 `/` 根目录启动 `lldb`。这不是放置 `.lldbinit` 文件的理想位置，因此本书将忽略这种特定的实现方式。

## 创建 .lldbinit 文件

在本节中，你将创建你的第一个 `.lldbinit` 文件。

首先，打开一个终端窗口并输入以下内容：

```
nano ~/.lldbinit
```

这将使用 `nano` 文本编辑器打开你的 `.lldbinit` 文件。如果该位置已存在文件，`nano` 将打开该文件而不是创建新文件。

*注意*：你确实应该使用某种形式的 *vi* 或 *emacs* 来编辑 `.lldbinit`，然后愤怒地写博客批评另一个编辑器多么不合常规。我建议使用 `nano` 是为了避免卷入这场大辩论。

文件打开后，将以下代码行添加到 `.lldbinit` 文件的末尾：

```
command alias -- Yay_Autolayout expression -l objc -O -- [[[[[UIApplication sharedApplication] keyWindow] rootViewController] view] recursiveDescription]
```

你刚刚创建了一个*别名*——一个更长表达式的快捷命令。它被命名为 `Yay_Autolayout`，它将执行一个 `expression` 命令来获取根 UIView（仅限 iOS）并转储根视图及其所有子视图的位置和布局。

按 *Ctrl + O* 保存你的工作，但暂时不要退出 `nano`。

打开 Signals Xcode 项目——你知道的，就是你在本节中一直使用的那个。构建并运行 Signals 应用程序。运行后，暂停执行并在调试器中输入别名：

```
(lldb) Yay_Autolayout
```

这将转储应用程序中的所有视图！很棒！

*注意*：这个命令的妙处在于它对你有源代码和没有源代码的应用程序都同样有效。理论上，你可以将 `lldb` 附加到模拟器的 SpringBoard 并使用完全相同的方法转储所有视图。

现在，使用 `lldb` 获取这个新命令的帮助：

```
(lldb) help Yay_Autolayout
```

输出看起来可能有点平淡。你可以做得更好。回到 `nano` 终端窗口，重写命令别名以包含一些有用的信息，如下所示：

```
command alias -H "Yay_Autolayout will get the root view and recursively dump all the subviews and their frames" -h "Recursively dump views" -- Yay_Autolayout expression -l objc -O -- [[[[[UIApplication sharedApplication] keyWindow] rootViewController] view] recursiveDescription]
```

确保 `nano` 通过按 *Ctrl + O* 保存文件。接下来，构建并运行 Signals 项目。

现在，当你停止调试器并输入 `help Yay_Autolayout` 时，你将在输出底部获得帮助文本。这是通过 `-H` 命令完成的。

你也可以通过只输入 `help` 来获取简要摘要，它会显示 `-h` 描述以及其他命令。

*注意*：你可能还会看到很多你没有编写的额外“帮助”文本。这似乎是 lldb 帮助系统中的一个缺陷（特性？），因为它除了提供你通过 `-h` 和 `-H` 开关指定的内容外，还提供了你别名的原始命令的帮助文本。例如，使用上面别名的 `help` 命令，会显示整个 `expression` 命令的帮助文本。不幸的是，由于别名的构造方式，列出的选项都无法使用……所以是缺陷？然而，为 `breakpoint list` 创建别名时，帮助显示的开关仍然有效，因为它们通常出现在命令之后……所以是特性？你在本书后面学习的创建更复杂自定义命令的技术将不会有这种行为。它们只会显示你提供的帮助文本。

现在这可能看起来有点无意义，但当你的 `.lldbinit` 文件中有许多许多自定义命令时，你会感激你为自己提供了文档。

## 带参数的命令别名

你刚刚创建了一个不需要任何参数的独立命令别名。然而，你通常会想要创建可以提供输入的别名。

回到终端中的 `nano` 窗口。在文件底部添加以下内容：

```
command alias cpo expression -l objc -O --
```

你刚刚创建了一个名为 `cpo` 的新命令。`cpo` 命令将执行普通的 `po`（打印对象），但它将使用 Objective-C 上下文。当你在 Swift 上下文中，但想使用 Objective-C 来打印你知道是有效 Objective-C 对象的地址或寄存器时，这是一个理想的命令。

在 nano 中保存你的工作，然后跳转到 Signals 项目。导航到 `MainViewController` 的 `viewDidLoad` 并在函数顶部设置一个断点。构建并运行应用程序。

![](img/img36.png)

为了最好地理解 `cpo` 命令的重要性，首先获取 MainViewController 的引用。

```
(lldb) po self
```

你将获得类似以下的输出：

```
<Signals.MainViewController: 0x15210c180>
```

获取输出末尾的内存地址（和往常一样，你的地址可能不同），并尝试在调试器中打印它。

```
(lldb) po 0x15210c180
```

这不会产生任何有意义的输出，因为你是在 Swift 文件中停止的，而 Swift 是一种类型安全的语言。在 Swift 中简单地打印一个地址不会有任何作用。这就是为什么 Objective-C 上下文在调试时如此有用，尤其是在处理汇编代码时，那里只有对内存地址的引用。

现在，使用你刚刚创建的新命令处理该地址：

```
(lldb) cpo 0x15210c180
```

你将看到与 `po self` 相同的输出：

```
<Signals.MainViewController: 0x15210c180>
```

这是一个有用的命令，可以获取 NSObject 的描述，无论它是用 Objective-C 还是 Swift 创建的。



你还可以使用 `%` 替换模式添加自己的替换参数。下面是一个说明性的示例。添加一个新命令，将你偏好的语言作为参数：

```
command alias lpo expression -l %1 -O --
```

当这个新的 `lpo` 别名执行时，它会将 `%1` 替换为命令后提供的第一个参数。使用 `%1`、`%2` 等，你可以指定任意数量的替换。现在重复之前的 `po self` 练习，但这次你每次都要提供语言 *swift* 或 *objc*。当 Signals 应用在 `viewDidLoad` 中暂停时，它处于 Swift 上下文中，因此使用 swift 执行命令：

```
(lldb) lpo swift self
```

你应该会得到与之前类似的输出。

```
<Signals.MainViewController: 0x152b0bc20>
```

现在获取内存地址并再次执行命令，指定 Swift 上下文。

```
(lldb) lpo swift 0x152b0bc20
```

同样，与之前一样，你得到了无趣的输出。但切换到 `objc` 上下文再次提供了类名和内存位置：

```
(lldb) lpo objc 0x152b0bc20
<Signals.MainViewController: 0x152b0bc20>
```

## 关键点

*   使用 `command alias` 为你常用的命令创建快捷方式。

*   `lldb` 会从 Xcode 的上下文 `.lldbinit` 文件（`.lldbinit-Xcode`）或终端的上下文文件（`.lldbinit-lldb`）加载初始化命令。

*   `lldb` 在启动时也会从通用的 `.lldbinit` 文件加载初始化命令。此文件在上述上下文文件之后读取。

*   你可以在 `lldb` 会话中指定别名，但它们仅在该会话期间有效。

*   对于别名，务必添加 `-h` 和 `-H` 帮助文本，以提醒未来的你为什么创建它们以及如何使用它们。

## 从这里走向何方？

你已经学会了如何为简单命令创建别名，以及如何将它们持久化到 `.lldbinit` 文件中。这将在 Xcode 和终端调用的 `lldb` 中都有效。

作为练习，在 `~/.lldbinit` 文件中为你新创建的 `cpo` 命令添加帮助消息，这样当你面对大量自定义命令时，就能记住如何使用它。记住 `-h` 选项是当你只输入 `help` 时显示的简短帮助消息，而 `-H` 选项是当你输入 `help command` 时使用的较长帮助命令。记得使用 `--` 将你的帮助输入参数与命令的其余部分分开。

此外，为你常用的东西编写一个命令别名。将此别名放入你的 `~/.lldbinit` 文件并尝试一下！

# 第 10 章：正则表达式命令

在上一章中，你学习了 `command alias` 以及如何通过 `lldbinit` 文件持久化命令。不幸的是，`command alias` 有一些限制，因为 `lldb` 在解析你的输入时本质上只是将别名替换为实际命令。

在本章中，你将结合上一章的输入替换技术和正则表达式，使用 `command regex` 创建更灵活的自定义 `lldb` 命令。

## command regex

`lldb` 命令 `command regex` 的作用与 `command alias` 非常相似，不同之处在于你可以为输入提供一个正则表达式，该表达式将被解析并应用于命令的动作部分。

`command regex` 接受的输入语法类似于以下内容：

```
s/<regex>/<subst>/
```

这是一个普通的正则表达式。它以 `s/` 开头，指定一个流编辑器输入以使用 *替换命令*。`<regex>` 部分是指定应被替换内容的部分。`<subst>` 部分指定用什么来替换它。

*注意*：此语法源自 *sed* 终端命令。了解这一点很重要，因为如果你正在尝试使用高级模式，你可以查看 `sed` 的 *man* 页面，以了解在替换格式语法中可以实现什么。

现在来看一个具体的例子。打开 *Signals* Xcode 项目。构建并运行，然后在调试器中暂停应用程序。一旦 `lldb` 控制台启动并准备好接收输入，在 `lldb` 中输入以下命令：

```
(lldb) command regex rlook 's/(.+)/image lookup -rn %1/'
```

你输入的这个命令将使你的镜像正则表达式搜索变得更加容易。你创建了一个名为 `rlook` 的新命令。这个新命令获取 `rlook` 之后的所有内容，并在其前面加上 `image lookup -rn`。它通过一个带有单个匹配器（括号）的正则表达式来实现这一点，该匹配器匹配一个或多个字符，并将整个内容替换为 `image lookup -rn %1`。`%1` 指定了匹配器的内容。

*注意*：与上一章的 `%` 替换相比，匹配行为有一个微妙但重要的区别。在上一章中，每个参数都与一个 `%` 占位符匹配，其余输入被附加到命令的末尾。现在，所有不匹配的内容都会被忽略。

所以，例如，如果你输入这个：

```
rlook FOO
```

`lldb` 实际上会执行以下操作：

```
image lookup -rn FOO
```

现在，你不必输入那令人崩溃的冗长 `image lookup -rn`，只需输入 `rlook` 即可！

但等等，情况会变得更好。只要字符 `rl` 没有冲突，你就可以简单地使用它。`lldb` 的一个特性是，你可以通过使用任何不与其他命令共享的前缀来指定任何命令，无论是内置的还是你自己的。

这意味着你可以使用*更*方便的输入量来轻松搜索像 `viewDidLoad` 这样的方法。现在试试：

```
(lldb) rl viewDidLoad
```

这将生成当前可执行文件中所有模块的所有 `viewDidLoad` 实现。尝试将其限制为仅 Signals 应用中的代码：

```
(lldb) rl viewDidLoad Signals
```

现在你对这个命令满意了，将以下代码行添加到你的 `~/.lldbinit` 文件中：

```
command regex rlook 's/(.+)/image lookup -rn %1/'
```

*注意*：实现 `regex command` 的最佳方式是在程序运行时使用 `lldb`。这让你可以迭代命令正则表达式（如果你不满意可以重新声明它）并进行测试，而无需重新启动 `lldb`。

一旦你对命令满意，将其添加到你的 `~/.lldbinit` 文件中，这样每次 `lldb` 启动时它都会可用。现在 `rlook` 命令将从现在开始对你可用，从而不再需要痛苦地输入完整的 `image lookup -rn` 命令。

*还记得几章前当* *`image lookup` 的输出被描述为不太理想吗？* 你可以改用以下 `command regex`！

```
command regex rsearch 's/(.+)/script print("\n".join([hex(i.GetSymbol().GetStartAddress().GetLoadAddress(lldb.target)) + " " +i.GetSymbol().GetName() + "\n" for i in lldb.target.FindGlobalFunctions("%1", 0, lldb.eMatchTypeRegex)]))/'
```

这使用了 `lldb` 的脚本桥接（在“自定义 LLDB 命令”部分讨论）与正则表达式命令相结合。在 Signals 项目中使用它将产生明显更清晰的信息显示：

```
(lldb) rsearch viewDidLoad\]$
0x18d6ff604 -[UIDocumentBrowserViewController viewDidLoad]

0x18d70a944 -[DOCRemoteViewController viewDidLoad]

0x18d728e5c -[DOCTargetSelectionBrowserViewController viewDidLoad]

0x18417b500 -[_UIAlertControllerTextFieldViewController viewDidLoad]

0x1841a10b0 -[UIAlertController viewDidLoad]

0x1844bfb34 -[_UIProgressiveBlurContextController viewDidLoad]

0x1844f1fa4 -[UITabBarController viewDidLoad]
...
```

## 执行复杂逻辑

可能仍然很难看出这比仅仅使用 `command alias` 是一个强大的改进，那么，是时候将 `command regex` 提升一个层次了！你实际上可以使用这个命令为单个别名执行多个命令。当 `lldb` 仍然暂停时，实现这个新命令：

```
(lldb) command regex -- tv 's/(.+)/expression -l objc -O -- @import QuartzCore; [%1 setHidden:!(BOOL)[%1 isHidden]]; (void)[CATransaction flush];/'
```



这个复杂但实用的命令将创建一个名为 `tv`（切换视图）的命令，它可以在调试器暂停时切换 `UIView`（或 `NSView`）的显示状态。当你在调试复杂布局并想确认是否正确获取了目标 UI 元素时，这会非常有用。

这个命令包含了三行独立的代码：

1.  `@import QuartzCore` 将 QuartzCore 框架的符号导入到 `lldb` 中。这使得 `lldb` 能够调用被调试进程中的代码。`lldb` 使用*模块*来调用进程内的符号（你将在“底层”部分了解更多关于模块的信息）。切换视图可见性的代码位于 QuartzCore 框架中，因此，以防 `QuartzCore` 尚未导入，你现在就进行导入。

2.  `[%1 setHidden:!(BOOL)[%1 isHidden]];` 会根据视图之前的状态，将其切换为隐藏或可见。注意，`isHidden` 不知道返回类型，因此你需要将其转换为 Objective-C 的 `BOOL` 类型。

3.  最后的命令 `[CATransaction flush]` 会刷新 `CATransaction` 队列。在调试器中操作 UI 通常意味着屏幕不会反映任何更新，直到调试器恢复执行。

    然而，此方法会立即更新屏幕，使得 `lldb` 无需 `continue` 即可显示视觉变化。

*注意*：由于输入参数的限制，`command regex` 不允许多行输入。这意味着你必须将所有命令连接到一行。这虽然不美观，但在编写这些正则命令时是必要的。然而，如果你在实际的 Objective-C/Swift 源代码中这样做，愿 Apple 之神用超长的应用审核时间惩罚你！:]

如果应用正在运行，请暂停它并执行这个新创建的 `tv` 命令。注意方括号的数量，`lldb` 和自动补全可能会联合起来把一切搞砸。

```
(lldb) tv [[[UIApp keyWindow] rootViewController] view]
```

![](img/img37.png)

打开模拟器以验证视图已经消失。

现在只需在 `lldb` 控制台中按 *Enter* 键，因为 `lldb` 会重复你输入的最后一个命令。视图将闪回正常状态。持续按 *Enter* 键会产生不错的频闪效果，哇哦！

既然你已经完成了 `tv` 命令的实现，请将其添加到你的 `~/.lldbinit` 文件中：

```
command regex -- tv 's/(.+)/expression -l objc -O -- @import QuartzCore; [%1 setHidden:!(BOOL)[%1 isHidden]]; (void)[CATransaction flush];/'
```

## 链式正则输入

选择这种奇怪的 `sed` 流编辑器输入风格来使用此命令是有原因的：这种格式让你可以轻松地为同一命令指定多个操作。当提供多个命令时，正则表达式会尝试匹配每个输入。如果输入匹配，则该特定的 `<subst>` 会应用于命令。如果输入与某个流不匹配，它会转到下一个命令，看看正则表达式是否能匹配该输入。

在处理内存和寄存器中的对象时，通常需要使用 Objective-C 上下文。此外，任何以方括号或‘@’字符开头的内容（很可能）都是 Objective-C。这是因为 Swift 使得操作内存变得困难，Swift 不允许你访问寄存器，而且 Swift 表达式通常也不会以方括号或‘@’字符开头。

你可以利用这些信息来自动检测给定输入需要使用哪个上下文。

让我们看看如何构建一个命令，从对象中获取类信息，并满足以下要求：

*   在 Objective-C 中，你会使用 `[objcObject class]`。

*   在 Swift 中，你会使用 `type(of: swiftObject)`。

在 Signals 项目中，在 The request was rejected because it was considered high risk


当你在周五晚上 11 点，只想搞清楚那个该死的 bug 时，你会感谢自己写了这份关于命令功能的文档。

# 第二部分：理解汇编

在挖掘程序有用信息时，了解计算机如何处理代码底层的那些 1 和 0 是一项极佳的技能。本节将为你提供本书剩余部分所需的理论基础，以便创建复杂的调试脚本——并为你介绍逆向工程代码背后的基本理论。

# 第 11 章：汇编寄存器调用约定

既然你已经对如何在调试器中操作有了基本了解，现在是时候深入可执行文件的“叠叠乐”塔，探索构成你源代码的 1 和 0 了。本节将聚焦于调试的底层方面。

在本章中，你将了解 CPU 使用的寄存器，探索并修改传递给函数调用的参数。你还将了解常见的 Apple 计算机架构及其寄存器在函数中的使用方式。这被称为架构的*调用约定*。

了解汇编的工作原理以及特定架构的调用约定是一项极其重要的技能。它让你能够观察没有源代码的函数参数，并修改传递给函数的参数。此外，有时深入到汇编层面甚至更好，因为你的源代码可能对变量使用了你不知道的、不同或未知的名称。

例如，假设你总是想知道函数调用的第二个参数是什么，无论参数名称是什么。汇编知识为你提供了一个强大的基础层，用于操作和观察函数中的参数。

## 汇编 101

等等，汇编到底是什么？

你是否曾在没有源代码的函数中停下，看到一堆内存地址后面跟着晦涩难懂的短命令？你是否曾蜷缩成一团，小声对自己说再也不会看这些晦涩的东西了？嗯……那些东西就叫做汇编！

这是一张 Xcode 中回溯的图片，展示了模拟器中一个函数的汇编代码。

![](img/img38.png)

观察上面的图片，汇编可以分解为几个部分。汇编指令中的每一行包含一个*操作码*，可以将其视为计算机执行的极其简单的指令。

那么操作码是什么样子的？操作码是在计算机上执行简单任务的指令。例如，考虑以下汇编代码片段：

```
stp    x0, x1, [sp]
sub    x0, x8, #0x3
mov    x8, x20
```

在这个无意义的汇编块中，你看到三个操作码：`stp`、`sub`和`mov`。将操作码项视为要执行的动作。操作码后面的内容是源和目标标签。也就是说，这些是操作码作用的对象。

在上面的例子中，有几个*寄存器*，显示为`x0`、`x8`、`x1`和`sp`。大多数寄存器以`x`或`r`开头，但也有一些特殊用途的寄存器，如`sp`、`fp`和`xzr`。

此外，你还可以找到一个十六进制表示的数字常量，如`0x3`。这个常量前面的`#`告诉你它是一个绝对数字。十六进制数字本身几乎总是内存位置。

目前无需知道这段代码在做什么，因为你首先需要学习寄存器和函数的调用约定。然后你将在未来的章节中了解更多关于操作码的知识，并编写自己的汇编代码。不过请记住，本书的重点是能够阅读和跟踪汇编以帮助调试，而不是编写大量汇编代码。

### x86_64 与 ARM64

作为 Apple 平台的开发者，在学习汇编时你会遇到两种主要架构：*x86_64*架构和*arm64*架构。`x86_64`是 macOS 计算机上使用“Intel”CPU 时的架构。`arm64`是 iOS 设备和使用“Apple Silicon”的 macOS 计算机上使用的架构。

`arm64`是一种*64 位*架构，这意味着每个地址最多可以容纳 64 个 1 或 0。或者，较旧的 Mac 和 iOS 设备使用*32 位*架构，但 Apple 在 2010 年代末停止生产 32 位 Mac。截至本书撰写时，Apple 也几乎完成了从`x86_64`到 Apple Silicon 的过渡。为了帮助 Apple Silicon 计算机的所有者运行旧的`x86_64`软件，Apple 创建了 Rosetta2 技术。

如果你对正在使用的硬件架构有任何疑问，可以通过在终端中运行以下命令来获取计算机的硬件架构：

```
uname -m
```

ARM 强调节能，因此与 x86 相比，它有一组简化的操作码，有助于在复杂汇编指令中促进能源消耗。这对你来说是个好消息，因为在 ARM 架构上你需要学习的指令更少。

Apple 最初在其许多设备中使用了 32 位 ARM 处理器，但后来转向了 64 位 ARM 处理器。32 位设备基本上已经过时，因为 Apple 通过各种 iOS 版本逐步淘汰了它们。例如，iOS 16 不支持任何 32 位设备。

由于最好专注于未来所需的内容，本书主要关注`arm64`汇编。

## arm64 寄存器调用约定

你的 CPU 使用一组寄存器来操作运行程序中的数据。这些是存储单元，就像计算机中的 RAM 一样。然而，它们位于 CPU 本身上，非常靠近需要它们的 CPU 部分。因此，CPU 的这些部分可以极其快速地访问这些寄存器。此外，寄存器的数量是有限的。

大多数指令涉及一个或多个寄存器，并执行诸如将寄存器内容写入内存、将内存内容读取到寄存器或对两个寄存器执行算术运算（加法、减法等）等操作。

在`arm64`中，有*31 个通用寄存器*供机器操作数据使用。

这些寄存器是`x0`到`x30`。你可能还会看到以`w`开头的寄存器。以`w`开头的寄存器引用 32 位数字。如果你正在使用 Metal 或一些浮点数学运算，那么寄存器可能以`s`、`d`、`q`、`h`或`b`开头，具体取决于它们的大小。现在，只需考虑以`x`开头的寄存器。

当你在`arm64`中调用函数时，寄存器的使用和方式遵循非常特定的约定。这规定了函数参数应该放在哪里，以及函数完成时返回值将位于何处。这很重要，这样用一个编译器编译的代码就可以与用另一个编译器编译的代码一起使用。

看看这段简单的 Swift 代码：

```
let fName = "Zoltan"
```

通过汇编查看代码时，计算机不关心变量的名称；它只关心内存中的位置。这是创建 String 对象并初始化它的汇编代码。

```
0x1044757a8 <+124>: adrp   x0, 8
0x1044757ac <+128>: add    x0, x0, #0x770            ; "Zoltan"
0x1044757b0 <+132>: mov    w8, #0x6
0x1044757b4 <+136>: mov    x1, x8
0x1044757b8 <+140>: mov    w8, #0x1
0x1044757bc <+144>: str    w8, [sp, #0x4]
0x1044757c0 <+148>: and    w2, w8, #0x1
0x1044757c4 <+152>: bl     0x10447b3f0               ; symbol stub for: Swift.String.init(_builtinStringLiteral: Builtin.RawPointer, utf8CodeUnitCount: Builtin.Word, isASCII: Builtin.Int1) -> Swift.String
```



像 `"Zoltan"` 这样的短字符串在 Swift 中被包含在一个结构体里，字符串数据位于开头，字符串长度位于结尾。上面的代码在 `x0` 中为 `"Zoltan"` 字符串预留了一些空间，然后将长度值 `#0x6` 加上并存储在 `x1` 中。`bl` 行调用了 `String.init` 函数。该函数期望给定的寄存器包含如上所示的适当值。当 `String.init` 函数返回时，`x0` 将包含新 `String` 的内存位置。

然而，一旦*函数序言*（函数开头用于准备栈和寄存器的部分）执行完毕，这些寄存器中的值很可能会改变。生成的汇编代码很可能会覆盖存储在这些寄存器中的值，或者当代码不再需要它们时，就直接丢弃这些引用。

这意味着一旦你离开函数的开头（通过单步跳过、单步进入或单步跳出），你就不能再假设这些寄存器会保持你想要观察的预期值，除非你实际查看汇编代码以了解它在做什么。

这种调用约定极大地影响了你的调试（和断点）策略。如果你要自动化任何类型的断点和探索，你将不得不在函数调用开始时停止，以便检查或修改参数，而无需实际深入汇编代码。

## Objective-C 与寄存器

正如你在上一节所学，寄存器使用特定的调用约定。你可以将同样的知识应用到其他语言中。

当 Objective-C 执行一个方法时，会执行一个特殊的 C 函数 `objc_msgSend`。实际上有几种不同类型的此类函数，但 `objc_msgSend` 是最广泛使用的，因为它是消息分发的核心。作为第一个参数，`objc_msgSend` 接收消息发送对象的引用。紧随其后的是一个*选择器*，它只是一个 `char *`，指定在对象上调用的方法名称。最后，如果选择器指定应该有参数，`objc_msgSend` 会在函数中接受可变数量的参数。

让我们在 iOS 上下文中看一个具体的例子：

```
[UIApplication sharedApplication];
```

编译器将把这段代码转换成以下伪代码：

```
id UIApplicationClass = [UIApplication class];
objc_msgSend(UIApplicationClass, "sharedApplication");
```

第一个参数是 `UIApplication` 类的引用，后面是 `sharedApplication` 选择器。判断是否有参数的一个简单方法是检查 Objective-C 选择器中是否有冒号。每个冒号代表选择器中的一个参数。

这里是另一个 Objective-C 示例：

```
NSString *helloWorldString = [@"Can't Sleep; " stringByAppendingString:@"Coffee for dessert was unwise."];
```

编译器将创建以下内容（以下以伪代码显示）：

```
NSString *helloWorldString;
helloWorldString = objc_msgSend(@"Can't Sleep; ", "stringByAppendingString:", @"Coffee for dessert was unwise.");
```

第一个参数是 `NSString` 的一个实例（`@"Can't Sleep; "`），后面是选择器，然后是一个参数，该参数也是一个 `NSString` 实例。

利用关于 `objc_msgSend` 的这些知识，你可以使用寄存器来帮助探索内容，你很快就会这样做。

## 将理论付诸实践

在本节中，你将使用本章资源包中提供的名为 *Registers* 的项目。

通过 Xcode 打开这个项目并运行它。

![](img/img39.png)

这是一个相当简单的应用程序，仅显示一些寄存器的内容。需要注意的是，这个应用程序无法显示任何给定时刻的寄存器值；它只能显示特定函数调用期间的寄存器值。这意味着你不会看到这些寄存器值的太多变化，因为在调用获取寄存器值的函数时，它们很可能具有相同（或相似）的值。

现在你已经了解了 Registers macOS 应用程序背后的功能，为 `NSViewController` 的 `viewDidLoad` 方法创建一个符号断点。记住使用 "NS" 而不是 "UI"，因为你正在处理一个 Cocoa 应用程序。

![](img/img40.png)

构建并重新运行应用程序。一旦调试器停止，在 LLDB 控制台中输入以下内容：

```
(lldb) register read
```

这将列出执行暂停状态下的所有主要寄存器。然而，信息太多了。你应该有选择地打印寄存器，并将它们视为 Objective-C 对象。

如果你回想一下，`-[NSViewController viewDidLoad]` 将被转换为以下汇编伪代码：

```
x0 = UIViewControllerInstance
x1 = "viewDidLoad"
objc_msgSend(x0, x1)
```

考虑到 arm64 调用约定，并知道 `objc_msgSend` 的工作原理，你可以找到正在加载的特定 `NSViewController`。

在 LLDB 控制台中输入以下内容：

```
(lldb) po $x0
```

你将得到类似以下的输出：

```
<Registers.ViewController: 0x6080000c13b0>
```

这将转储 `x0` 寄存器中持有的 `NSViewController` 引用，正如你现在所知，这是方法第一个参数的位置。记住你可以使用 `$arg1` 来引用持有*第一个*参数的寄存器。

在 LLDB 中，重要的是在寄存器前加上 `$` 字符，这样 LLDB 才知道你想要的是寄存器的值，而不是与源代码中作用域相关的变量。是的，这与你在反汇编视图中看到的汇编不同！很烦人，对吧？

*注意*：你们中观察力敏锐的人可能会注意到，每当你在 Objective-C 方法上停止时，你永远不会在 LLDB 回溯中看到 `objc_msgSend`。这是因为 `objc_msgSend` 系列函数在汇编中执行一个 *`b`* 或跳转操作码命令。这意味着 `objc_msgSend` 充当蹦床函数，一旦 Objective-C 代码开始执行，`objc_msgSend` 的所有堆栈跟踪历史都将消失。这是一种称为*尾调用优化*的优化。

尝试打印 `RSI` 寄存器，希望它包含被调用的选择器。在 LLDB 控制台中输入以下内容：

```
(lldb) po $x1
```

不幸的是，你会得到类似这样的垃圾输出：

```
8211036373
```

为什么会这样？

Objective-C 选择器基本上只是一个 `char *`。这意味着，像所有 C 类型一样，LLDB 不知道如何格式化这些数据。因此，你必须显式地将此引用转换为所需的数据类型。

尝试将其转换为正确的类型：

```
(lldb) po (char *)$x1
```

现在你会得到预期的：

```
"viewDidLoad"
```

当然，你也可以将其转换为选择器类型以产生相同的结果：

```
(lldb) po (SEL)$x1
```

现在，是时候探索一个带参数的 Objective-C 方法了。既然你已经在 `viewDidLoad` 上停止了，你可以安全地假设 `NSView` 实例已经加载。一个感兴趣的方法是 `NSView` 的父类 `NSResponder` 实现的 *`mouseUp:`* 选择器。

在 LLDB 中，为 `NSResponder` 的 `mouseUp:` 选择器创建一个断点并恢复执行。如果你不记得如何操作，以下是你需要的命令：

```
(lldb) b -[NSResponder mouseUp:]
(lldb) continue
```

现在，点击应用程序的窗口。确保点击 NSScrollView 的外部，因为它会吞掉你的点击，而 `-[NSResponder mouseUp:]` 断点将不会被命中。

![](img/img41.png)

一旦你松开鼠标或触控板，LLDB 将在 `mouseUp:` 断点处停止。通过在 LLDB 控制台中输入以下内容来打印 `NSResponder` 的引用：

```
(lldb) po $x0
```

你会得到类似以下的内容：

```
<NSView: 0x11d62e010>
```



不过，关于选择器（Selector）有个有趣的地方。它里面有一个冒号，这意味着有一个参数可以探索！在 LLDB 控制台中输入以下内容：

```
(lldb) po $x2
```

你将得到 `NSEvent` 的描述：

```
NSEvent: type=LMouseUp loc=(351.672,137.914) time=175929.4 flags=0 win=0x6100001e0400 winNum=8622 ctxt=0x0 evNum=10956 click=1 buttonNumber=0 pressure=0 deviceID:0x300000014400000 subtype=NSEventSubtypeTouch
```

你怎么知道它是一个 `NSEvent` 呢？嗯，你可以在线查找 `-[NSResponder mouseUp:]` 的文档，或者，你可以简单地使用 Objective-C 来获取类型：

```
(lldb) po [$x2 class]
```

很酷，对吧？

有时，使用寄存器和断点来获取你已知在内存中存活的对象的引用是很有用的。

例如，如果你想将前台的 `NSWindow` 改为红色，但你在代码中没有这个视图的引用，并且你不想重新编译任何代码更改怎么办？你可以简单地创建一个容易触发的断点，从寄存器中获取引用，然后随心所欲地操作该对象的实例。你现在将尝试将主窗口改为红色。

*注意*：尽管 `NSResponder` 实现了 `mouseDown:`，但 `NSWindow` 覆盖了此方法，因为它是 `NSResponder` 的子类。你可以转储所有实现了 `mouseDown:` 的类，并找出哪些类继承自 `NSResponder`，以确定该方法是否被覆盖，而无需访问源代码。转储所有实现了 `mouseDown:` 的 Objective-C 类的一个示例是 `image lookup -rn '\ mouseDown:'`

首先，使用 LLDB 控制台删除任何先前的断点：

```
(lldb) breakpoint delete
About to delete all breakpoints, do you want to do that?: [Y/n]
```

然后在 LLDB 控制台中输入以下内容：

```
(lldb) b "-[NSWindow mouseDown:]"
(lldb) continue
```

这将为 `mouseDown` 设置一个断点。

点击应用程序。点击后，断点应立即触发。然后在 LLDB 控制台中输入以下内容：

```
(lldb) po [$x0 setBackgroundColor:[NSColor redColor]]
(lldb) continue
```

恢复后，`NSWindow` 将变为红色！

![](img/img42.png)

## Swift 与寄存器

在 Swift 中探索寄存器时，你会遇到三个障碍，使得汇编调试比在 Objective-C 中更困难。

1.  首先，寄存器在 Swift 调试上下文中*不可用*。这意味着你必须获取所需的数据，然后使用 Objective-C 调试上下文来打印传递给 Swift 函数的寄存器。请记住，你可以使用 `expression -l objc -O --` 命令，或者使用你在 The request was rejected because it was considered high risk


你可能（也可能不会，取决于 Swift 版本）还会注意到其他参数存储在其他一些寄存器中。虽然确实如此，但这只是为剩余参数设置栈的代码留下的痕迹。请记住，第六个之后的参数会放在栈上。

## 返回寄存器

但是等等——还有更多！到目前为止，你已经了解了函数中如何调用寄存器，但返回值呢？

幸运的是，函数返回值只有一个指定的寄存器：`x0`。回到 `executeLotsOfArguments` 并修改函数以返回一个 `Int`：

```swift
func executeLotsOfArguments(one: Int, two: Int, three: Int,
                            four: Int, five: Int, six: Int,
                            seven: Int, eight: Int, nine: Int,
                            ten: Int) -> Int {
    print("arguments are: \(one), \(two), \(three), \(four),
          \(five), \(six), \(seven), \(eight), \(nine), \(ten)")
    return 100
}
```

在 `viewDidLoad` 中，修改函数调用以接收并忽略 String 值。

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    _ = self.executeLotsOfArguments(one: 1, two: 2,
          three: 3, four: 4, five: 5, six: 6, seven: 7,
          eight: 8, nine: 9, ten: 10)
}
```

在 `executeLotsOfArguments` 中的某个位置创建一个断点。再次构建并运行，等待执行在函数中停止。接下来，在 LLDB 控制台中输入以下内容：

```
(lldb) finish
```

这将完成当前函数的执行并再次暂停调试器。此时，函数的返回值应该在 `x0` 中。在 LLDB 中输入以下内容：

```
(lldb) re re x0 -fd
```

你会得到类似以下的结果：

```
 x0 = 100
```

砰！你的返回值！

了解 `x0` 中的返回值极其重要，因为它将构成你在后续章节中编写的调试脚本的基础。

## 更改寄存器中的值

为了巩固你对寄存器的理解，你将修改已编译应用程序中的寄存器。

关闭 Xcode 和 Registers 项目。打开一个终端窗口并启动 iPhone X 模拟器。通过输入以下命令来执行此操作：

```
xcrun simctl list
```

你会看到一长串设备列表。搜索你已安装模拟器的最新 iOS 版本。在该部分下，找到你最喜欢的设备。你一直在使用它来运行本书中的示例的设备效果最佳。

它看起来会像这样：

```
iPhone 14 (DE1F3042-4033-4A69-B0BF-FD71713CFBF6) (Shutdown)
```

UUID 是你要找的。使用它通过输入以下命令来打开 iOS 模拟器，根据需要替换你的 UUID：

```
open /Applications/Xcode.app/Contents/Developer/Applications/Simulator.app --args -CurrentDeviceUDID DE1F3042-4033-4A69-B0BF-FD71713CFBF6
```

确保模拟器已启动并停留在主屏幕上。你可以通过按 `Command + Shift + H` 来到达主屏幕。一旦你的模拟器设置好，前往终端窗口并将 LLDB 附加到 SpringBoard 应用程序：

```
lldb -n SpringBoard
```

这会将 LLDB 附加到在 iOS 模拟器上运行的 SpringBoard 实例！SpringBoard 是控制 iOS 主屏幕的程序。

*注意*：附加到 `SpringBoard` 需要禁用 SIP（系统完整性保护）。禁用此功能的步骤在第 1 章中概述。如果你不能或不想禁用 SIP，请在模拟器中启动你自己的程序。然后在终端中使用 `pgrep` 命令查找你的应用程序的进程 ID。接下来，使用 `lldb -p <你找到的进程 ID>` 并继续本章内容。选择一个包含一些 Objective-C 的应用程序，比如 `Signals` 应用程序。

附加后，在 LLDB 中输入以下内容：

```
(lldb) p/x @"Yay! Debugging"
```

你应该会得到类似以下的输出：

```
(__NSCFString *) $3 = 0x0000618000644080 @"Yay! Debugging!"
```

记下这个新创建的 `NSString` 实例的内存引用，因为你很快就会用到它。现在，在 LLDB 中为 `UILabel` 的 `setText:` 方法创建一个断点：

```
(lldb) br set -n  "-[UILabel setText:]" -C "po $x2 = 0x0000618000644080" -G1
```

上述断点将在 `-[UILabel setText:]` Objective-C 方法处停止。当这种情况发生时，由于 `-C` 或 `--command` 选项，它会将 RDX 寄存器的值分配为 `0x0000618000644080`。此外，你已通过 `-G` 或 `--auto-continue` 选项告诉 LLDB 在执行此命令后立即恢复执行，该选项需要一个布尔值来确定是否应自动继续。

退一步，回顾一下你刚刚做了什么。每当 `UILabel` 的 `setText:` 方法被触发时，你都在用另一个说 *Yay!* *Debugging!* 的不同 `NSString` 实例替换 `RDX`（第三个参数）中的内容。

使用 `continue` 命令恢复调试器：

```
(lldb) continue
```

探索 SpringBoard 模拟器应用程序，看看哪些内容发生了变化。上下滑动并观察变化：

![](img/img43.png)

尝试探索可能发生模态呈现的其他区域，因为这可能会导致一个新的 `UIViewController`（及其所有子视图）被延迟加载，从而触发断点操作。

![](img/img44.png)

虽然这看起来可能是一个很酷的噱头式编程技巧，但它提供了一个深入的视角，让你了解对寄存器和汇编的有限知识如何能在你没有源代码的应用程序中产生巨大的变化。

从调试的角度来看，这也是有用的，因为你可以快速直观地验证 `-[UILabel setText:]` 在 SpringBoard 应用程序中的执行位置，并运行断点条件来找到设置特定 `UILabel` 文本的确切代码行。

继续这个思路，任何文本没有改变的 `UILabel` 实例也告诉你一些信息。例如，文本没有更改为 `Yay! Debugging!` 的 `UIButton` 不言自明。也许 `UILabel` 的 `setText:` 是在更早的时间调用的？或者 SpringBoard 应用程序的开发者选择使用 `setAttributedText:` 代替？或者他们正在使用 SwiftUI 或未公开提供给第三方开发者的私有方法？

如你所见，使用和操作寄存器可以让你深入了解应用程序的功能。

## 关键点

*   架构定义了调用约定，该约定规定了函数参数及其返回值的存储位置。

*   在 Objective-C 中，`x0` 寄存器是调用 `NSObject` 的引用，`x1` 是选择器，`x2` 是第一个参数，依此类推。

*   在 Swift 中，仍然没有一致的寄存器调用约定。目前，类中对“self”的引用通过栈传递，允许参数从 `x2` 寄存器开始。但谁知道这会持续多久，以及随着 Swift 的发展会发生什么疯狂的变化。

*   无论你使用 Objective-C 还是 Swift，`x0` 寄存器都用于函数中的返回值。

*   确保在使用 `$` 打印寄存器时使用 Objective-C 上下文。

## 接下来去哪里？

呼！那是一个很长的部分，不是吗？坐下来休息一下，喝点你最喜欢的液体；你应得的。

你可以用寄存器做很多事情。尝试探索你没有源代码的应用程序；这很有趣，并将为解决棘手的调试问题打下良好的基础。

尝试附加到 iOS 模拟器上的应用程序，并使用汇编、智能断点和断点命令在 `UIViewController` 出现时绘制它们。

# 第 12 章：汇编与内存



你已经开启了这段旅程，并在上一章中学习了调用约定的奥秘。现在，当一个函数被调用时，你已经知道参数是如何传递给函数的，以及函数返回值是如何返回的。你尚未了解的是，当代码被加载到内存中时，它是如何被执行的。

在本章中，你将探索程序是如何执行的。你将了解一个特殊的寄存器，它用于告诉处理器应该从哪里读取下一条指令，以及不同大小和分组的内存如何产生*非常*不同的结果。

## 回顾阅读汇编

正如你在上一章所看到的，汇编指令包含一个操作码、一个源操作数和一个目的操作数。在历史发展过程中，汇编代码有两种格式，分别称为*Intel*格式和*AT&T*格式。它们改变了源操作数和目的操作数的顺序，并使用不同的前缀字符来表示寄存器、常量等。LLDB 的默认格式是 Intel 格式。它将目的操作数放在操作码之后的第一个参数位置。

```
操作码  目的操作数 源操作数
```

如果你遇到的反汇编代码中这些顺序是颠倒的，或者寄存器都以`%`符号为前缀，那么你看到的就是 AT&T 格式。根据你当时使用的系统，应该有一个设置可以切换格式。

在继续之前，对你的 LLDB 设置进行另一项更改会让一些事情变得更容易。在你的代码能够执行之前，函数需要在内存中分配空间，并将所有值放入正确的寄存器或按正确的顺序放入栈中。这被称为*函数序言*。在完成工作后，函数需要将一切恢复原状并进行清理。这就是*函数尾声*。

因为这两部分与函数的逻辑关系不大，LLDB 的默认行为是在你设置断点时跳过它们。然而，作为学习过程，观察序言如何移动数据是很重要的。所以，你将更改这个设置。

在你的`~/.lldbinit`文件底部添加以下行：

```
settings set target.skip-prologue false
```

这一行告诉 LLDB 不要跳过函数序言。你在本书前面已经遇到过这个设置，从现在开始，不跳过序言是明智的，因为你将从函数的第一条指令开始检查汇编。

*注意*：编辑你的`~/.lldbinit`文件时，确保不要使用像 TextEdit 这样的程序，因为它会在文件中添加不必要的字符，可能导致 LLDB 无法正确解析文件。一个简单（但危险）的方法是通过终端命令添加，如下所示：`echo "settings set target.skip-prologue false" >> ~/.lldbinit`。

确保你使用了两个`>>`，否则会覆盖`~/.lldbinit`文件中之前的所有内容。如果你对终端操作不熟悉，像`nano`（你之前用过）这样的编辑器是最佳选择。

### 创建 cpx 命令

首先，你将创建自己的 LLDB 命令，以便后续使用。

在你最喜欢的文本编辑器（`vim`，对吧？）中再次打开`~/.lldbinit`。然后在文件底部添加以下内容：

```
command alias -H "Print value in ObjC context in hexadecimal" -h "Print in hex" -- cpx expression -f x -l objc --
```

这个命令`cpx`是一个便捷命令，你可以使用它以十六进制格式打印内容，使用 Objective-C 上下文。这在打印寄存器内容时会很有用。

记住，寄存器在 Swift 上下文中不可用，所以你需要使用 Objective-C 上下文。

现在你拥有了通过汇编视角探索内存所需的工具！

### 位、字节和其他术语

在开始探索内存之前，你需要了解一些关于内存如何分组的术语。一个可以包含 1 或 0 的值被称为*位*。你可以说在 64 位架构中，每个地址有 64 位。很简单。

当 8 位组合在一起时，它们被称为*字节*。一个字节可以容纳多少个不同的值？你可以通过计算 2⁸ 来确定，结果是 256 个值，从 0 到 255。

许多信息以字节为单位表示。例如，C 语言的`sizeof()`函数返回对象的大小（以字节为单位）。

如果你熟悉 ASCII 字符编码，你会记得所有 ASCII 字符都可以保存在一个字节中。

是时候看看这些术语的实际应用，并在此过程中学习一些技巧了。

打开*Registers* macOS 应用程序，你可以在本章的资源文件夹中找到它。接下来，构建并运行应用程序。一旦它运行起来，暂停程序并调出 LLDB 控制台。如前所述，这将导致使用非 Swift 调试上下文。

```
(lldb) p sizeof('A')
```

这将打印出组成`A`字符所需的字节数：

```
(unsigned long) $0 = 1
```

接下来，输入以下内容：

```
(lldb) p/t 'A'
```

你将得到以下输出：

```
(char) $1 = 0b01000001
```

这是字符`A`在 ASCII 中的二进制表示。

另一种更常见的显示字节信息的方式是使用十六进制值。在十六进制中，需要两个十六进制数字来表示一个字节的信息。

使用你的新命令打印`A`的十六进制表示，或者如果你决定不添加它，就使用`p/x`：

```
(lldb) cpx 'A'
```

你将得到以下输出：

```
(char) $2 = 0x41
```

十六进制非常适合查看内存，因为一个十六进制数字正好代表 4 位。所以如果你有 2 个十六进制数字，你就有 1 个字节。如果你有 8 个十六进制数字，你就有 4 个字节。以此类推。

这里还有一些术语，你会发现它们在接下来的章节中很有用：

*   *半字节*：4 位，十六进制中的一个值

*   *半字*：16 位，或 2 字节

*   *字*：32 位，或 4 字节

*   *双字*或*巨字*：64 位或 8 字节。

有了这些术语，你就可以开始探索不同的内存块了。

## 程序计数器寄存器

当程序执行时，要执行的代码被加载到内存中。程序中下一条要执行的代码的位置由一个神奇的重要寄存器决定：`pc`，*程序计数器*或*指令指针*寄存器。

你现在将看到这个寄存器的实际应用。再次打开*Registers*应用程序并导航到`AppDelegate.swift`。修改文件使其包含以下代码：

```
@NSApplicationMain
class AppDelegate: NSObject, NSApplicationDelegate {

  func applicationWillBecomeActive(
    _ notification: Notification) {
      print("\(#function)")
      self.aBadMethod()
  }

  func aBadMethod() {
    print("\(#function)")
  }

  func aGoodMethod() {
    print("\(#function)")
  }
}
```

构建并运行应用程序。不出所料，方法名`applicationWillBecomeActive(_:)`出现在调试控制台中，接着是`aBadMethod`。`aGoodMethod`不会被执行。

使用 Xcode 图形界面在`aBadMethod`的最开始处创建一个断点：

![](img/img45.png)

再次构建并运行。一旦断点在`aBadMethod`的开头命中，使用 Xcode 中的*Debug*菜单选择*Debug ▸ Debug Workflow ▸ Always Show Disassembly*。你现在将看到程序的实际汇编代码！

![](img/img46.png)

接下来，在 LLDB 控制台中输入以下内容：

```
(lldb) cpx $pc
```

这使用你之前创建的`cpx`命令打印出指令指针寄存器。

你会注意到 LLDB 输出的地址与 Xcode 中绿色行高亮显示的地址相匹配：

```
(unsigned long) $1 = 0x0000000100dfda78
```



值得注意的是，你的地址可能与上述输出不同，但绿线地址和`pc`控制台输出将会匹配。如果不匹配，你可能没有调整本章开头的序言设置，你的绿线只是位于`bl`操作码之前。现在，在 LLDB 中输入以下命令：

```
(lldb) image lookup -vrn ^Registers.*aGoodMethod
```

这是经过验证的`image lookup`命令，带有典型的正则表达式参数，外加一个额外的参数`-v`，用于输出详细信息。

你会得到相当多的内容。搜索`range = `之后的内容；在这里按*Command-F*可能很有用。你要找的是范围括号中的第一个值。

![

这个地址被称为*加载地址*。这是该函数在内存中的实际物理地址。

这与你在`image lookup`命令中看到的通常输出不同，因为它只显示函数相对于可执行文件的偏移量，也称为*实现偏移量*。在查找函数地址时，区分可执行文件中的加载地址和实现偏移量很重要，因为它们会有所不同。

复制这个位于范围括号开头的新地址。在这个特定示例中，`aGoodMethod`的加载地址位于`0x0000000100dfdc48`。现在，将这个指向`aGoodMethod`方法开头的地址写入`pc`寄存器。

```
(lldb) register write $pc 0x0000000100dfdc48
```

使用 Xcode 调试按钮点击*继续*。重要的是你要这样做，而不是在 LLDB 中输入`continue`，因为在控制台中修改`pc`寄存器并继续时，有一个 bug 会让你出错。

按下 Xcode 继续按钮后，你会看到`aBadMethod()`没有被执行，而是执行了`aGoodMethod()`。通过查看控制台日志中的输出来验证这一点。

*注意*：修改`pc`寄存器实际上有点危险。根据 ARM 文档，在 64 位系统上`pc`寄存器是只读的。你需要确保保存`pc`寄存器先前值的寄存器数据不会被应用到新函数上，否则会对寄存器做出错误的假设。由于`aGoodMethod`和`aBadMethod`在功能上非常相似，你停在了开头，并且 Registers 应用程序没有应用优化，所以这不是问题。

## 寄存器与位分解

如前一章所述，arm64 有 31 个通用寄存器：`x0` - `x30`。为了与以前的架构（如 32 位架构）保持兼容，寄存器可以分解为 32 位、16 位或 8 位的值。

对于在不同架构中都有历史的寄存器，寄存器名称中的第一个字符决定了寄存器的大小。例如，`x0`寄存器以`x`开头，表示 64 位。如果你想要 x0 寄存器的 32 位等效值，你需要将`x`字符替换为`w`，得到`w0`寄存器。

此外，ARM64 有一组向量或浮点寄存器。这些寄存器每个都是 128 位。浮点寄存器以`v`开头。它们可以通过前缀`d`分解为 64 位，或通过前缀`s`分解为 32 位。目前，只需考虑整数寄存器，以及`x`或`w`。

为什么这很有用？在使用寄存器时，有时传递给寄存器的值不需要使用全部 64 位。例如，考虑布尔数据类型。

你真正需要的只是一个 1 或 0 来表示`true`或`false`，对吧？根据语言的特性和约束，编译器知道这一点，有时只会将信息写入寄存器的特定部分。

让我们看看实际操作。

移除 Registers 项目中的所有断点。构建并运行项目。现在，突然暂停程序。

停止后，输入以下内容：

```
(lldb) register write x0 0x0123456789ABCDEF
```

这会将一个值写入`x0`寄存器。

让我们暂停一下。提醒一下：你应该意识到写入寄存器可能会导致你的程序崩溃，特别是如果你写入的寄存器预期包含特定类型的数据。但你是以科学的名义这样做，所以如果程序崩溃了也不要担心！

确认这个值已成功写入`x0`寄存器：

```
(lldb) cpx $x0
```

由于这是一个 64 位程序，你会得到一个双字，即 64 位，或 8 字节，或 16 个十六进制数字。

现在，尝试打印`w0`寄存器：

```
(lldb) cpx $w0
```

`w0`寄存器是`x0`寄存器的最低有效半部分。所以你只会看到双字的最低有效半部分，即一个字。你应该看到以下内容：

```
0x89abcdef
```

在探索汇编时，注意不同大小的寄存器。寄存器的大小可以提供关于其中包含值的线索。

## 分解内存

既然你已经了解了程序计数器，是时候进一步探索它背后的内存了。

计数器实际上是一个*指针*。它不是执行存储在`pc`寄存器中的指令——它执行的是 pc 寄存器中指向的指令。

在 LLDB 中看到这一点可能会更好地描述它。回到 Registers 应用程序，打开*AppDelegate.swift*，再次在`aBadMethod`上设置断点。构建并运行应用程序。

一旦命中断点并停止程序，导航回汇编视图。如果你忘记了，并且没有为它创建键盘快捷键，它位于*Debug ▸ Debug Workflow ▸ Always Show Disassembly*下。

你会被操作码和寄存器的洪流所迎接。查看`pc`寄存器 The request was rejected because it was considered high risk


那条命令有点长，但这是因为如果你在 Swift 调试上下文中，需要使用必需的开关切换到 Objective-C 上下文。不过，如果你切换到 Objective-C 调试上下文，就可以使用一个简短得多的便捷表达式。

尝试点击 Xcode 左侧面板中的不同帧，进入一个不包含 Swift 或 Objective-C/Swift 桥接代码的 Objective-C 上下文。

点击任何位于 Objective-C 函数中的帧。

![](img/img48.png)

接下来，在 LLDB 控制台中输入以下内容：

```
(lldb) p/i 0xd10383ff
```

好多了，对吧？

现在，回到手头的应用程序。在 LLDB 中输入以下内容，再次将地址替换为你的 `aBadMethod` 函数地址：

```
(lldb) memory read -fi -c4 0x1005eda78
```

你会得到 10 倍的输出！这可是值得写在 LinkedIn 简历上的东西……

顺便说一下，执行上述命令有一个简写的便捷方式。你只需输入以下内容即可达到相同效果。

```
(lldb) x/4i 0x1005eda78
```

无论你选择哪个命令，都会得到类似以下的输出：

```
0xd10383ff   sub    sp, sp, #0xe0
0xa90c4ff4   stp    x20, x19, [sp, #0xc0]
0xa90d7bfd   stp    x29, x30, [sp, #0xd0]
0x910343fd   add    x29, sp, #0xd0
```

这里有个有趣的地方值得注意：arm64 指令在解码时可以有可变长度，但编码时总是 4 字节。另外，根据你之前的操作方式，你可能会认为存储在内存地址 `0x1005eda78` 的字节是 `d1`，即第一条指令编码的第一部分。

旁白：其实不是。

也许现在是谈谈*字节序*的好时机。

## 字节序……这东西是反的？

ARM 系列架构设备都使用*小端序*，这意味着数据在内存中存储时，最低有效字节在前。如果你要将数字 `0xabcd` 存储在内存中，`0xcd` 字节会先存储，然后是 `0xab` 字节。

回到指令示例，这意味着指令 `0xd10383ff` 在内存中将存储为 `0xff`，然后是 `0x83`，接着是 `0x03`，最后是 `0xd1`。

思考一下操作码编码，如果你在读取内存并尝试解码操作码时忘记了字节序，你可能会输入：

```
(lldb) p/i 0xff8303d1
```

现在你会得到一个非常没用的操作码：

```
0xff8303d1   .long  0xff8303d1 ; unknown opcode
```

让我们看一些小端序实际应用的例子。在 LLDB 中输入以下内容：

```
(lldb) memory read -s1 -c20 -fx 0x1005eda78
```

此命令读取地址 `0x1005eda78` 处的内存。由于 `-s1` 选项，它以 1 字节为单位读取；由于 `-c20` 选项，它读取 20 个单位。

你会看到类似这样的内容：

```
0x1005eda78: 0xff 0x83 0x03 0xd1 0xf4 0x4f 0x0c 0xa9
0x1005eda80: 0xfd 0x7b 0x0d 0xa9 0xfd 0x43 0x03 0x91
0x1005eda88: 0xe8 0x03 0x14 0xaa
```

现在，像这样将大小加倍，计数减半：

```
(lldb) memory read -s2 -c10 -fx 0x1005eda78
```

你会看到类似这样的内容：

```
0x1005eda78: 0x83ff 0xd103 0x4ff4 0xa90c 0x7bfd 0xa90d 0x43fd 0x9103
0x1005eda88: 0x03e8 0xaa14
```

注意当内存值被组合在一起时，由于小端序，它们被反转了。

现在再次将大小加倍，计数减半：

```
(lldb) memory read -s4 -c5 -fx 0x1005eda78
```

现在你会得到类似这样的内容：

```
0x1005eda78: 0xd10383ff 0xa90c4ff4 0xa90d7bfd 0x910343fd
0x1005eda88: 0xaa1403e8
```

与之前的输出相比，值再次被反转了。

记住这一点*非常*重要，也是探索内存时困惑的来源。不仅内存大小可能会给你一个潜在错误的答案，顺序也是如此。当你试图弄清楚某些东西应该如何工作而开始对着电脑大喊大叫时，请记住这一点！

## 关键点

*   LLDB 中汇编的默认格式是 `操作码 目标 源`，这被称为“Intel”格式。

*   当断点进入汇编时，LLDB 会跳过函数序言。你可以使用 `target.skip-prologue` 设置来更改此行为。

*   *位*是单个 `0` 或 `1` 值。位被组合成更大的块，称为*半字节*（4 位）、*字节*（8 位）、*字*（32 位）和*双字*（64 位）。

*   在 LLDB 会话期间，使用 `register read` 和 `register write` 来操作寄存器中的值。

*   `pc` 寄存器在技术上是只读的，但你可以写入它，有导致一切崩溃的风险。

*   ARM64 使用 `w` 前缀来指代任何 `x` 寄存器的低 32 位。

*   汇编操作码和参数无论多长，都编码为 4 字节组。

*   ARM64 使用*小端序*编码，其中最低有效字节首先存储。

## 接下来去哪里？

恭喜你完成了这一章。内存布局可能是一个令人困惑的主题。尝试在其他设备上探索内存，以确保你对小端序架构以及汇编如何组合在一起有扎实的理解。

在下一章中，你将探索栈帧以及函数是如何被调用的。

# 第 13 章：汇编与栈

当参数传递给函数时，有时它们通过寄存器传递，有时通过栈传递，有时两者兼有！但*通过栈传递*到底是什么意思？是时候从汇编的角度深入探讨函数被调用时发生的事情了，探索一些“与栈相关的”寄存器以及栈中的内容。

理解栈的工作原理在逆向工程程序时很有用，因为当没有调试符号可用时，你可以帮助推断某个函数中正在操作哪些参数。

让我们开始吧。

## 栈，再探

正如第 6 章“线程、帧与单步调试”中所讨论的，当程序执行时，内存布局使得栈从一个“高地址”开始，向下增长，朝向更低的地址；即朝向堆。

*注意*：在某些架构中，栈向上增长。但对于所有 Apple 设备，栈都是向下增长的。

困惑吗？这里有一张图片可以帮助澄清栈是如何移动的。

![](img/img49.png)

栈从一个高地址开始。具体多高，由操作系统内核决定。内核为每个运行的程序（嗯，每个线程）分配栈空间。

栈的大小是有限的，并通过在内存地址空间中向下增长来增加。随着栈上空间的耗尽，指向栈“顶部”的指针从最高地址向下移动到最低地址。

一旦栈达到内核给定的有限大小，或者如果它跨越了堆的边界，栈就会*溢出*。这是一个致命错误，通常被称为*栈溢出*。现在你知道你最喜欢的网站名字从何而来了！

## 栈指针、帧指针和链接寄存器

你尚未了解的两个非常重要的寄存器是 *`sp`* 和 *`lr`*。栈指针寄存器 `sp` 指向特定线程的栈顶。栈顶会向下增长，因此当需要为栈腾出更多空间时，`sp` 会递减。`sp` *总是*指向栈顶。

这是函数被调用时栈指针变化的可视化。

![](img/img50.png)

在上图中，栈指针的顺序如下：

1.  栈指针当前指向帧 3。

2.  指令指针寄存器指向的代码调用一个新函数。栈指针更新为指向一个新帧，帧 4，它可能负责为这个新调用的函数提供临时空间和数据。

3.  帧 4 中的执行完成，控制权恢复回帧 3。栈指针之前对帧 4 的引用被弹出，并恢复指向帧 3。



帧指针是另一个重要的寄存器，它与栈指针相关。栈指针指向栈顶的当前位置，而帧指针则指向栈指针上方、紧邻函数在序言中用于保存寄存器的空间之下的位置。

另一个重要的寄存器是链接寄存器，`lr`。它指向当前函数执行完毕后要执行的下一行指令。`lr` 实际上只是 `x30` 寄存器的便捷名称。

有趣的是，`x29` 和 `x30` 的先前内容会在被设置为当前函数的值*之前*存储在栈上。这是函数序言中发生的第一件事。你只需知道链接寄存器中的值，就可以遍历栈。调试器在显示栈跟踪时就是这么做的。

*注意*：有些系统不使用链接寄存器，而且可以将你的应用程序编译为省略使用链接寄存器。其逻辑是，拥有一个额外的寄存器可能有益。但这意味着你无法轻松地展开栈，这使得调试变得更加困难。

*注意*：当你通过点击 Xcode 中的某个栈帧或使用 LLDB 跳转到不同的栈帧时，`sp` 和 `lr` 寄存器的值都会改变以对应新的栈帧！这是预期的行为，因为函数的局部变量使用 `sp` 的偏移量来获取它们的值。

如果 `sp` 没有改变，你将无法打印该函数的局部变量，程序甚至可能崩溃。这可能会在探索 `lr` 和 `sp` 寄存器时造成困惑，所以请始终牢记这一点。你可以在 LLDB 中通过选择不同的栈帧并在 LLDB 控制台中输入 `cpx $lr` 或 `cpx $sp` 来验证这一点。

那么，为什么学习这两个寄存器很重要呢？当程序编译时带有调试信息，调试信息会引用栈指针寄存器的偏移量来获取变量。这些偏移量被赋予了名称，与你在源代码中给变量起的名称相同。

当程序为发布版本编译并优化后，打包到二进制文件中的调试信息会被移除。尽管这些变量和参数的引用名称被移除了，你仍然可以使用栈指针和基指针的偏移量来找到这些引用存储的位置。

## 与栈相关的操作码

到目前为止，你已经了解了调用约定和内存布局，但还没有真正探究 arm64 汇编中众多操作码实际上*做*了什么。现在是时候更详细地关注几个与栈相关的操作码了。

### `str` 和 `stp` 操作码

当任何东西，如 `int`、Objective-C 实例、Swift 类或引用需要保存到栈上时，会使用 `str` 操作码，或者它的近亲 `stp` 操作码。`str` 操作码将单个寄存器放入栈中，而 `stp` 则将一对寄存器放入栈中。

看一个具体的例子，考虑以下操作码：

```
str 0x00000005, [sp]
```

这将值 5 存储在栈指针指向的位置。作为编码者，你有责任确保栈上有足够的空间来存放该值。

### `ldr` 和 `ldp` 操作码

`ldr` 操作码与 `str` 操作码正好相反。`ldr` 从栈中取出值并存储到目标寄存器。你可以猜到 `ldp` 是干什么的，对吧？与某些其他指令集不同，在 ARM64 中，你不会移动栈指针来回收空间，直到函数结束。

下面是 `ldr` 的一个例子：

```
ldr x0, [sp, #0x8]
```

这将 `sp` 寄存器偏移 0x8 处的值存储到 `x0` 中。ARM64 布局确实希望事物保持对齐以提高效率，因此你经常会看到 0x8、0x10、0x20 等偏移量，因为不同的值从栈中被取出。

### `bl` 操作码

`bl` 操作码负责执行一个函数。`bl` 代表“带链接的分支”。它将 `lr` 寄存器设置为调用函数中下一条指令的位置。然后 `bl` 跳转到函数的内存位置。当它返回时，该函数的任何返回值都在寄存器 `x0` 中。`bl` 跳转后，你期望新函数做的第一件事就是存储 `x29` 和 `x30` 的值，以保持栈和帧的同步。

想象内存中有一个位于 `0x7fffb34df410` 的函数，如下所示：

```
0x7fffb34de913 <+227>: call   0x7fffb34df410            
0x7fffb34de918 <+232>: mov    edx, eax
```

当一条指令被执行时，首先 `pc` 寄存器（程序计数器）递增，然后执行该指令。因此，当 `call` 指令被执行时，`pc` 寄存器将递增到 `0x7fffb34de918`，然后执行 `0x7fffb34de913` 指向的指令。由于这是一个 `call` 指令，`pc` 寄存器被压入栈中（就像执行了 `push` 一样），然后 `pc` 寄存器被设置为值 `0x7fffb34df410`，即要执行的函数的地址。

从那里，执行继续在位置 `0x7fffb34df410`。

计算机是不是很酷？

### `ret` 操作码

`ret` 操作码与 `bl` 操作码相反，它跳转到 `x30` 或链接寄存器。因此，执行返回到函数被调用的地方。

现在你对这四个重要的操作码有了基本的了解，是时候看看它们的实际应用了。

确保函数序言中的所有 `stp` 操作码与函数尾声中的 `ldp` 操作码匹配*非常*重要，否则栈会失去同步。例如，如果一个 `stp` 没有对应的 `ldp`，当函数末尾发生 `ret` 时，它会跳转到错误的位置。执行将返回到某个随机位置，甚至可能不是程序中的有效位置。

幸运的是，编译器在将你的 Swift 或 Objective-C 编译成汇编时，会负责同步你的 `stp` 和 `ldp` 操作码。你只需要在编写自己的汇编代码时担心这一点。

## 观察寄存器的实际操作

现在你已经理解了 `sp` 和 `lr` 寄存器，以及一些操作栈的操作码，是时候看看它们的实际应用了。

在 Registers 应用程序中有一个名为 `StackWalkthrough(int)` 的函数。这个 C 函数接受一个整数作为参数，用汇编编写，位于 `StackWalkthrough.s` 中。打开这个文件看看；现在不需要理解全部内容。你很快就会了解它的工作原理。

这个函数通过桥接头文件 `Registers-Bridging-Header.h` 对 Swift 可用，因此你可以从 Swift 调用这个用汇编编写的方法。

现在来利用它。

打开 `ViewController.swift`，在 `viewDidLoad()` 下面添加以下内容：

```
override func awakeFromNib() {
  super.awakeFromNib()
  StackWalkthrough(42)
}
```

这将调用 `StackWalkthrough`，参数为 `42`。`42` 只是一个用来展示栈如何工作的值。`42` 的十六进制是 `0x2a`，所以你将在内存转储中寻找这个值。

在开始之前，这是 `Stackwalkthrough` 的代码：

```
sub  sp, sp, #0x20         ; 1
stp  x29, x30, [sp, #0x10] ; 2
add  x29, sp, #0x10        ; 3
str  xzr, [sp, #0x8]
str  xzr, [sp]             ; 4
                           ; end of the function prologue
str  x0, [sp]              ; 5
mov  x0, #0xF0             ; 6
ldr  x0, [sp]              ; 7
                           ; start the epilogue
ldp x29, x30, [sp, #0x10]  ; 8
add sp, sp, #0x20          ; 9
ret                        ; 10
```

以下是代码中发生的事情：

1.  在栈中为存储四个 8 字节的东西腾出空间。注意你是在从指针值中 `sub`tract（减去）。

2.  现在，将一对值——旧的帧指针和链接寄存器——存储到栈中，位于你刚刚为东西腾出的空间的末尾。



3.  将 `0x10` 加到栈指针上，并将其存储到 `x29`（帧指针）中。因此，这将帧指针设置为寄存器保存位置的末尾。

4.  清除已分配栈空间剩余部分中的数据。记住，你刚刚移动了栈指针，谁知道这些位置上原本存在什么值。`zxr` 等于 `0x0`，但能使代码更易于理解。你是在清除空间，而不是设置一个零值用于某些数学运算。

5.  将我们的函数参数存储到栈顶。

6.  将 `0xF0` 的值放入寄存器 `x0`，覆盖其原有内容。

7.  现在将栈顶的值放入寄存器 `x0`，覆盖其原有内容。

8.  恢复帧指针和链接寄存器。

9.  释放栈中为四个 8 字节数据预留的空间（与你在第一行所做的操作相反）。

10. 跳转到链接寄存器的值。

通读并尝试理解它。你已经熟悉 `mov` 指令，其余的汇编代码由你刚刚学过的与函数相关的操作码组成。

正如你所回忆的，这个函数接受传入的整数参数，第一个参数通过 `x0` 传递，并将此参数压入栈中。然后 `x0` 被设置为 `0xF0`，接着从栈中弹出的值被存回 `x0` 寄存器。这在 App Store 中肯定会大受欢迎。:]

确保你对这个函数中发生的事情有清晰的理解，因为你接下来将在 LLDB 中探索寄存器。

回到 Xcode，使用 Xcode 的 GUI 在 `ViewController.swift` 的 `awakeFromNib` 函数中的 `StackWalkthrough(42)` 行上创建一个断点。同时为 `StackWalkthrough` 创建一个符号断点，因为你想在探索寄存器时在 `StackWalkthrough` 函数的开头停止。

![](img/img51.png)

构建并运行，等待 GUI 断点触发。

现在点击 *Debug ▸ Debug Workflow ▸Always Show Disassembly* 以显示反汇编代码。你会看到令人兴奋的内容！

![](img/img52.png)

哇！看啊！你正好停在了一个 `bl` 操作码指令上。你是否好奇即将进入哪个函数？

*注意*：如果你没有使用 Xcode GUI 断点正好停在 `bl` 指令上，你可以使用 LLDB 的 *thread step-inst* 或者更简单的 *si* 来单步执行汇编指令。或者，你可以在 `bl` 跳转到 `StackWalkthrough` 函数的内存地址上创建一个 GUI 断点。

回想一下，`Stackwalkthrough` 接受一个参数，并且简单参数是通过寄存器传递的。确认 `x0` 包含值 42，或者你将其更改为的任何值：

```
(lldb) register read x0 lr sp
```

你应该会得到类似这样的输出：

```
x0 = 0x000000000000002a
lr = 0x4f238001044cb56c (0x00000001044cb56c) Registers`Registers.ViewController.awakeFromNib() -> () + 80 at ViewController.swift:65:11
sp = 0x000000016b936170
```

`x0` 寄存器包含函数的参数，`sp` 指向*当前函数*的栈顶，`lr` 指向此帧将返回的位置。

在 LLDB 中，输入以下内容：

```
(lldb) si
```

这是 `thread step-inst` 的别名，它告诉 LLDB 执行下一条指令然后暂停调试器。你现在已单步进入 `StackWalkthrough`。

从现在开始，你将单步执行每条汇编指令，同时监控栈内存。你还将检查一些寄存器的值。为此，在 LLDB 中输入以下内容：

```
(lldb) command alias dumpstack memory read $sp
```

这将创建一个名为 `dumpstack` 的命令，用于转储栈的前四个地址。现在执行 `dumpstack`：

```
(lldb) dumpstack
```

```
0x16b936170: b0 41 51 03 00 60 00 00 b0 41 51 03 00 60 00 00
0x16b936180: f0 46 4d 04 01 00 00 00 b0 41 51 03 00 60 00 00
```

由于你正处于函数的最开始，`sp` 仍然指向它在 `awakeFromNib` 中的位置。

现在在 `lldb` 控制台中输入 `si`，为这个函数的工作在栈上腾出一些空间。

再次输入 `dumpstack`。注意内存地址减少了 20。

```
0x16b936150: b0 41 51 03 00 60 00 00 00 e1 91 02 00 60 00 00
0x16b936160: 90 61 93 6b 01 00 00 00 6c b5 4c 04 01 80 23 4f
```

内存地址中的内容没有意义。有时你会看到零，有时是重复的噪声模式，有时是可识别的数据。随着栈指针在程序执行过程中上下移动，内存的相同部分会被反复使用。

再次执行 `si` 以将旧的 `lr` 和 `sp` 值存储到栈中。回想一下，`x29` 保存帧指针，对栈指针的局部更改是通过 `sp` 的偏移量完成的。

再次输入 `dumpstack`，然后确认 `lr` 和 `sp` 值已安全存储。使用 `register read` 来匹配这些值。

函数序言的下一步是将局部的 `sp` 值放入 `x29`（帧指针），这样如果在此函数中的某处发生另一个 `bl`，帧链将保持对彼此的引用。再次输入 `si` 以执行该命令。然后输入：

```
register read sp x29
```

你应该会看到类似以下的内容：

```
sp = 0x000000016ce76150
fp = 0x000000016ce76160
```

`x29` 寄存器指向此帧栈的末尾，`sp` 指向工作区域。序言的最后一部分是清除栈中的任何旧数据。输入 `si` 两次以执行两个 `str xzr` 命令。然后再次输入 `dumpstack`。看看这个准备好工作的漂亮栈：

```
0x16ce76150: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0x16ce76160: 90 61 e7 6c 01 00 00 00 74 b5 f8 02 01 00 00 00
```

你的绿色行断点应该指向 `str x0, [sp]`，这是函数实际工作的第一行。输入 `si` 将 `x0` 中的参数存储到栈中。然后输入 `dumpstack` 并查找你的参数。

```
0x16ce76150: 2a 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0x16ce76160: 90 61 e7 6c 01 00 00 00 74 b5 f8 02 01 00 00 00
```

`str` 命令创建了该值的副本。你可以查看寄存器 `x0`，它仍然保存着 `2a`。再次输入 `si` 以执行下一条命令，并用常量 `0xF0` 替换 `x0` 中的值。现在输入 `register read x0` 确认它保存了新值。再次输入 `si` 从栈中取出值并放入 `x0`。

输入 `register read x0` 并确认 `0xF0` 已被栈中的 `2a` 替换。函数中的工作已完成，现在进入尾声以清理一切。输入 `register read x29 sp x30` 查看当前状态：

```
fp = 0x000000016ce76160
sp = 0x000000016ce76150
lr = 0x0000000102f8b574  Registers`Registers.ViewController.awakeFromNib() -> () + 88 at ViewController.swift:67:3
```

现在再次输入 `si`，然后再次执行 `register read x29 sp 30` 命令。

```
fp = 0x000000016ce76190
sp = 0x000000016ce76150
lr = 0x0000000102f8b574  Registers`Registers.ViewController.awakeFromNib() -> () + 88 at ViewController.swift:67:3
```

帧指针现在指向此函数开始时的位置。最后一步是重置 `sp` 值。再次输入 `si` 以执行重置 `sp` 的命令。在你最后一次输入 `si` 离开此函数之前，请注意我们不会做任何事情来清理我们对栈所做的更改。但是，最后一次输入 `si` 并跳回 `awakeFromNib`。

哇哦！真有趣！一个简单的函数，但它通过 `stp`、`ldp` 和 `ret` 指令说明了栈是如何工作的。

## 栈与额外参数

如第 11 章所述，arm64 的调用约定将使用寄存器 `x0` - `x7` 来传递函数参数。当函数需要更多参数时，就需要使用栈。



*注意*：当一个大型结构体被传递给函数时，也可能需要使用栈。每个参数寄存器只能容纳 8 字节（在 64 位架构上），因此如果结构体需要超过 8 字节，它也需要通过栈传递。调用约定中定义了严格的工作规则，所有编译器都必须遵守。

打开 `ViewController.swift` 并找到名为 `executeLotsOfArguments(one:two:three:four:five:six:seven:eight:nine:ten:)` 的函数。你在第 11 章中使用过这个函数来探索寄存器。你现在将再次使用它来查看第 7 个及之后的参数是如何传递给函数的。

将以下代码添加到 `viewDidLoad` 的末尾：

```
_ = self.executeLotsOfArguments(one: 1, two: 2, three: 3,
                                four: 4, five: 5, six: 6,
                                seven: 7, eight: 8, nine: 9,
                                ten: 10)
```

接下来，使用 Xcode 图形界面，在你刚刚添加的行上创建一个断点。如果你不想再次体验 `StackWalkthrough` 的“荣耀”，可以删除其他断点。构建并运行应用程序，等待这个断点被触发。你应该会再次看到反汇编视图，如果没有，请使用 *始终显示反汇编* 选项。

![](img/img53.png)

正如你在 *与栈相关的操作码* 部分所学到的，`bl` 负责执行一个函数。在应用程序当前暂停的位置和 `viewDidLoad` 函数尾声开始之间，只有一个 `bl` 操作码，这意味着这个 `bl` 一定是负责调用 `executeLotsOfArguments(one:two:three:four:five:six:seven: eight:nine:ten:)` 的那个。

但是 `bl` 之前的所有其他指令是什么？让我们来找出答案。

这些指令设置栈以传递额外的参数。你可以看到你的参数被放入了适当的寄存器，这从每个值的 `mov` 指令中可以看出。注意，因为你传递的是小的 `Int` 值，编译器使用 `w` 大小的寄存器以获得更快的速度。

但是参数 `nine` 和 `ten` 需要通过栈传递。这是通过以下指令完成的：

```
0x102b3aed8 <+80>:  mov    x9, sp
0x102b3aedc <+84>:  mov    w8, #0x9
0x102b3aee0 <+88>:  str    x8, [x9]
0x102b3aee4 <+92>:  mov    w8, #0xa
0x102b3aee8 <+96>:  str    x8, [x9, #0x8]
```

看起来很吓人，不是吗？我来解释一下。

包含 `x9` 和一个可选值的方括号表示从内存位置读取，就像 C 编程中的解引用运算符 `*` 一样。上面第一行说“将 `sp` 放入 `x9`”。第二行说“将 `0x9` 放入 `x8` 的低部分，即 `w8`”。第三行说“将 `x8` 放入 `x9` 指向的内存地址”。然后这个过程重复，但将 `x8` 放入 `x9` 指向的内存地址加上 `0x8` 的位置。以此类推。ARM 使用 `x8` 和 `x9` 作为临时空间来移动数据。`x9` 被赋予 `sp` 的值，因为编译器不想意外地移动 `sp`。

你可以通过查看函数序言中的第一条指令来轻松确定是否为栈帧分配了额外的临时空间。例如，点击 `viewDidLoad` 栈帧并滚动到顶部。观察创建了多少临时空间：

![](img/img54.png)

编译器分配了 64 字节。其中 16 字节将用于存储 `sp` 和 `lr`，剩下 48 字节供其使用。

是时候更深入地了解这个临时空间了。

## 栈与调试信息

栈不仅在调用函数时使用，它还用作函数局部变量的临时空间。说到这个，调试器在打印属于该函数的变量名时，如何知道要引用哪些地址呢？

让我们找出答案！

清除你设置的所有断点，并在 `executeLotsOfArguments` 上创建一个新的符号断点。

![](img/img55.png)

构建并运行应用程序，然后等待断点被触发。

正如预期的那样，控制应该停在这个名字相当长的函数上：`executeLotsOfArguments(one:two:three:four:five:six:seven:eight:nine:ten:)`，从现在起，简称为 `executeLotsOfArguments`，因为它的全名有点拗口！

在 Xcode 的右下角，点击 *显示变量视图*：

![](img/img56.png)

从那里，查看 `one` 变量指向的值……它目前肯定没有持有 `0x1` 的值。这个值看起来像是乱码！

为什么 `one` 引用了一个看似随机的值？

答案存储在 Registers 应用程序调试构建中嵌入的 *DWARF 调试信息* 中。你可以转储这些信息，以帮助你深入了解 `one` 变量在内存中引用的内容。

在 LLDB 中，输入以下内容：

```
(lldb) image dump symfile Registers
```

你会得到大量的输出。搜索（Cmd + F）单词 *“one”*；在搜索中包含引号。

下面是（非常）截断的输出，包含相关信息：

```
0x106aa0758:   Block{0x3000007db}, ranges = [0x100002f5c-0x100003404)
0x4f875cd88:     Variable{0x3000007f8}, name = "one", type = {0000000300001126} 0x0000600008E87BA0 (Swift.Int), scope = parameter, decl = ViewController.swift:92, location = DW_OP_fbreg -24
```

根据输出，名为 `one` 的变量类型是 *Swift.Int*，位于 `executeLotsOfArguments` 中，其位置可以在 *DW_OP_fbreg* *-24* 找到。这个相当晦涩的代码实际上意味着帧指针减去 24，即 `x29 - 24`。或者用十六进制表示，`x29 - 0x18`。

这是重要的信息。它告诉调试器，名为 `one` 的变量总是可以在这个内存地址找到。嗯，不是总是，但总是在该变量有效时，即它在作用域内时。

你可能想知道为什么不能直接用 `x0`，因为那是值传递给函数的地方，而且它也是第一个参数。嗯，`x0` 可能需要在函数内部稍后重用，因此使用栈存储更安全。

调试器应该仍然停在 `executeLotsOfArguments` 上。确保你正在查看 *始终显示反汇编* 输出，并找到汇编代码：

```
stur   x0, [x29, #-0x18]
```

一旦你在 `executeLotsOfArguments` 的汇编输出中找到它，就在这行汇编上创建一个断点。你可能在更早的时候发现了一个包含 `xzr` 的错误命中。你能记住为什么吗？

继续执行，这样 LLDB 就会停在这行汇编上。

![](img/img57.png)

尝试在 LLDB 中打印 `one` 的输出：

```
(lldb) po one
```

仍然是乱码。哼。

记住，`x0` 将包含传递给函数的第一个参数。因此，为了使调试器能够看到 `one` 应该具有的值，需要将 `x0` 写入 `one` 存储的地址。在这种情况下，是 `x29 - 0x18`。

现在，在 LLDB 中执行一条汇编指令单步执行：

```
(lldb) si
```

再次打印 `one` 的值。

```
(lldb) po one
```

啊哈……是的！它起作用了！`one` 引用的值正确地持有值 `0x1`。

你可能想知道如果 `one` 改变会发生什么。嗯，在这种情况下，`x29 - 0x18` 也需要改变。这可能需要另一条指令将其写入那里以及值被使用的任何地方。这就是为什么调试构建比发布构建慢得多的原因。

## 关键点

*   栈地址向零方向递减。函数序言会将栈指针向下移动足够远，以为函数的需求腾出空间。

*   当每个新函数开始时，它会将 `sp` 和 `lr` 存储到栈上，以便在完成工作后可以返回到正确的位置。

*   `str` 和 `stp` 有点奇怪，因为目标位于参数寄存器行的末尾。对于大多数其他操作码，操作码后的第一个寄存器是目标。



*   函数序言（function prologue）和函数尾声（function epilogue）在移动 `sp`（栈指针）或栈的方式上必须匹配，否则栈会损坏。

*   寻找 `xzr` 指令，这是编译器正在清零某块内存空间的标志，这样新存储的值就不会拾取任何杂散的位。

*   在调试构建期间，Xcode 将变量存储在栈上，这样变量视图的值就不会因为寄存器值的变化而意外改变。

# 第三部分：底层原理

在扎实掌握了汇编理论基础之后，是时候探索程序工作的其他方面了。本部分是一个关于逆向工程、鲜少使用的 API 和调试策略的奇妙而有趣的研究大杂烩。

# 第 14 章：系统调用与 Ptrace

正如本书引言中所暗示的，调试并不仅仅是修复问题。调试是更好地理解幕后发生的过程。在本章中，你将探索调试工作的基础，即两个强大的 API，它们使 `lldb` 能够附加并控制一个进程。它们是 *mach 异常设置器* API 和系统调用 *`ptrace`*。

此外，你将学习一些开发者使用 `ptrace` 来防止进程附加到其程序的常见安全技巧。你还将学习一些针对这些开发者施加限制的简单变通方法。

## 系统调用

等等，等等，等等……`ptrace` 是一个系统调用。什么是*系统*调用？

*系统调用*是进入内核处理代码的入口点。系统调用是用户态代码执行任何有趣操作的基础，例如打开文件、启动进程、查询进程标识符的值等。

从用户态的角度来看，系统调用会整理适当的参数并将其发送给内核。用户态代码无法看到内核中发生的事情的实现细节（即汇编代码）。一个用户态函数接收参数并执行一个 *trap*（可以将其视为 arm64 的 `bl` 或 x86_64 的 `call` 指令），跳转到内核中的一个函数。内核接收参数，判断参数格式是否正确以及进程是否有权执行该操作。然后内核将执行该系统调用或相应地拒绝。

例如，*`getpid`*，用于获取当前进程的进程标识符，实际上就是一个系统调用。其用户态“源代码”是 xnu 的 `libsyscall/custom/__getpid.s`（[`github.com/apple/darwin-xnu/blob/main/libsyscall/custom/__getpid.s`](https://github.com/apple/darwin-xnu/blob/main/libsyscall/custom/__getpid.s)）中手写的汇编代码。在内核端，`getpid` 调用被接收，并最终调用 xnu 的 `bsd/kern/kern_prot.c`（[`github.com/apple/darwin-xnu/blob/main/bsd/kern/kern_prot.c`](https://github.com/apple/darwin-xnu/blob/main/bsd/kern/kern_prot.c)）中的 `getpid(proc_t p, __unused struct getpid_args *uap, int32_t *retval)`。

*注意*：有许多独特的系统调用包装器会调用内核，但也有一个通用的 API 可以通过 *`syscall(int, ...)`* 函数进行系统调用。你可以提供一个来自 `<sys/syscall.h>` 头文件的整数（或者找到一个正在使用的私有系统调用号），并传递该函数的预期参数。例如，要模拟 `__exit(int status)` 系统调用，你可以执行 `syscall(SYS_exit, status);`，其中 `status` 是你将传递给 `__exit` 的返回值。

### 查找系统调用

要获取系统调用列表，你可以浏览 opensource.apple.com 上的 xnu 源代码。或者，你可以使用 *DTrace* 在运行时动态查找它们。

macOS Ventura 大约有 557 个系统调用。打开一个终端窗口并运行以下命令，以获取系统中可用的系统调用数量：

```
sudo dtrace -ln 'syscall:::entry' | wc -l
```

*注意*：请记住，如果你想使用 DTrace，你需要禁用 SIP（参见第 1 章）。此外，由于 DTrace 可以监控多个用户的进程，并执行一些极其强大的操作，因此你还需要为 `DTrace` 命令使用 `sudo`。能力越大，责任越大——这就是为什么你需要 `sudo`。你将在本书的第 5 部分学习更多关于如何驾驭 DTrace 的知识。现在，你将使用简单的 DTrace 命令从 `ptrace` 中获取系统调用信息。

## ptrace

在解释了系统调用之后，你现在将更深入地了解 `ptrace` 系统调用。描述 `ptrace` 最简单的方法是，它允许为进程设置某些仅从内核端才能访问的调试相关标志。这允许调试器在被调试程序崩溃时捕获它。对于那些有兴趣探索源代码的人，请查看 `ptrace` 内核代码（[`github.com/apple/darwin-xnu/blob/main/bsd/kern/mach_process.c`](https://github.com/apple/darwin-xnu/blob/main/bsd/kern/mach_process.c)）以了解发生了什么，并搜索对 *`P_LTRACED`* 的引用。

是时候亲自使用 `ptrace` 了。打开一个终端控制台。开始之前，请确保通过按 *Command-K* 清除终端控制台。接下来执行这个 DTrace 内联脚本，看看 `ptrace` 是如何被调用的：

```
sudo dtrace -qn 'syscall::ptrace:entry { printf("%s(%d, %d, %d, %d) from %s\n", probefunc, arg0, arg1, arg2, arg3, execname); }'
```

打开 *helloptrace* 应用程序，你可以在本章的资源文件夹中找到它。这是一个 macOS 终端命令应用程序，目前功能不多。

这个项目中唯一有趣的是一个桥接头文件，用于将 `ptrace` 系统调用 API 导入 Swift。

打开 *main.swift* 并将以下代码添加到文件末尾：

```
while true {
  sleep(2)
  print("Hello ptrace!")
}
```

接下来，调整 Xcode 和 DTrace 终端窗口的位置，以便同时看到它们。构建并运行应用程序。一旦你的应用程序启动，观察 DTrace 脚本生成的输出。

![](img/img58.png)

回想一下本书开头的内容，`debugserver` 是 LLDB 用于附加到进程的进程。你实际附加到的进程是输出的第二个参数，在屏幕截图中是 `915`。

使用 *Open Quickly* 来阅读 *ptrace.h* 的头文件。按 *Command-Shift-O* 并输入 `ptrace.h`。将第一个参数与 *ptrace.h* 头文件进行比较，你会看到第一个参数 `14` 实际上代表 *`PT_ATTACHEXC`*。这个 `PT_ATTACHEXC` 是什么意思？要获取有关此参数的信息，首先，打开一个终端窗口。最后，输入 *man ptrace* 并搜索 `PT_ATTACHEXC`。

*注意*：你可以通过按 `/` 后跟搜索查询来对 `man` 页面执行区分大小写的搜索。你可以按 *N* 向下搜索到下一个匹配项，或按 *Shift-N* 向上搜索到上一个匹配项。

你会在 `ptrace` `man` 页面中找到一些关于 `PT_ATTACHEXC` 的相关信息，输出如下：

```
This request allows a process to gain control of an otherwise unrelated process and begin tracing it. It does not need any cooperation from the to-be-traced process, but the kernel does require the parent process to contain the right privileges. In this case, `pid` specifies the process ID of the to-be-traced process, and the other two arguments are ignored.
```

有了这些信息，第一次调用 `ptrace` 的原因应该很清楚了。这个调用说“嘿，附加到这个进程”，并附加到第二个参数提供的进程。

接下来看 DTrace 输出中的下一个 `ptrace` 调用：

```
ptrace(13, 915, 5635, 0) from debugserver
```

这个调用理解起来有点棘手，因为 Apple 决定不提供任何关于它的 `man` 文档。这个调用与进程附加到另一个进程的内部机制有关。



如果你查看 `ptrace` API 头文件，13 代表 `PT_THUPDATE`，它与控制进程（本例中为 `debugserver`）如何处理传递给被控进程（本例中为 `helloptrace`）的 UNIX 信号和 Mach 消息有关。内核需要知道如何处理从一个被另一个进程控制的进程中传递的信号，就像第 1 节中的 `Signals` 项目那样。控制进程可以声明它不想向被控进程发送任何信号。

这个特定的 `ptrace` 操作是 Mach 内核内部处理 `ptrace` 的一个实现细节；无需深究。幸运的是，还有其他*有文档记载的*信号绝对值得通过 `man` 探索。其中之一就是 `PT_DENY_ATTACH` 操作，你现在将学习它。

## 制造附加问题

一个进程实际上可以通过调用 `ptrace` 并提供 `PT_DENY_ATTACH` 参数来指定它不希望被附加。这通常被用作一种反调试机制，以防止不受欢迎的逆向工程师发现程序的内部结构。

你现在将尝试这个参数。打开 `main.swift`，在 `while` 循环之前添加以下代码行：

```
ptrace(PT_DENY_ATTACH, 0, nil, 0)
```

构建并运行，留意调试器控制台，看看会发生什么。

程序将退出并向调试器控制台输出以下内容：

```
Program ended with exit code: 45
```

*注意*：如果你是那种喜欢用快捷键的酷炫开发者，你可能需要通过点击 *View ▸ Debug Area ▸ Activate Console* 或按 *Command-Shift-Y* 来打开调试控制台。

发生这种情况是因为 Xcode 默认使用 LLDB 自动附加来启动 `helloptrace` 程序。如果你使用 `PT_DENY_ATTACH` 执行 `ptrace` 函数，LLDB 将提前退出，程序将停止执行。

如果你尝试执行 `helloptrace` 程序，并在之后尝试附加到它，LLDB 将无法附加，而 `helloptrace` 程序将继续愉快地执行，对 `debugserver` 的附加问题浑然不觉。

许多 macOS（和 iOS）程序在其生产版本中执行此操作。然而，绕过这个安全预防措施相当简单。忍者调试模式启动！

## 绕过 PT_DENY_ATTACH

一旦一个进程使用 `PT_DENY_ATTACH` 参数执行了 `ptrace`，附加的复杂性就会大大增加。然而，有一个*简单得多*的方法来解决这个问题。

通常，开发者会在主可执行文件的代码中某处执行 `ptrace(PT_DENY_ATTACH, 0, 0, 0)`——通常就在 main 函数中。

由于 LLDB 有 `-w` 参数来等待进程启动，你可以使用 LLDB 来“捕获”进程的启动，并在进程有机会执行 `ptrace` 之前执行逻辑来增强或忽略 `PT_DENY_ATTACH` 命令！

打开一个新的终端窗口并输入以下内容：

```
sudo lldb -n "helloptrace" -w
```

这将启动一个 `lldb` 会话并附加到 `helloptrace` 程序，但这次 `-w` 告诉 `lldb` 等待一个名为 `helloptrace` 的新进程启动。

你需要使用 `sudo`，因为当告诉 LLDB 等待终端程序启动时，LLDB 和 macOS 安全性存在一个持续存在的 bug。

接下来，转到 *Product* 菜单并选择 *Product ▸ Show Build Folder in Finder*。

接下来，将 `helloptrace` 可执行文件拖到一个新的终端标签页中。最后，按 *Enter* 启动可执行文件。

![](img/img59.png)

现在，打开之前创建的终端标签页，你让 LLDB 在那里等待 `helloptrace` 可执行文件。

如果一切按预期进行，LLDB 将看到 `helloptrace` 已启动，并将启动自身，附加到这个新创建的 `helloptrace` 进程。

在 LLDB 中，创建以下正则表达式断点，以便在任何包含 `ptrace` 一词的函数上停止：

```
(lldb) rb ptrace -s libsystem_kernel.dylib
```

这将在用户空间到实际内核 `ptrace` 函数的网关上添加一个断点。接下来，在终端窗口中输入 `continue`。

```
(lldb) continue
```

你将在 `ptrace` 函数即将执行之前中断。然而，你可以简单地使用 LLDB 提前返回，而不执行该函数。现在就这样做：

```
(lldb) thread return 0
```

接下来，只需继续：

```
(lldb) continue
```

尽管程序进入了 `ptrace` 用户空间网关函数，但你告诉 LLDB 提前返回，不执行将执行内核 `ptrace` 系统调用的逻辑。

*注意*：“防御”方的编程可以提高赌注，通过使用 `syscall`（即 `syscall(SYS_ptrace, PT_DENY_ATTACH, 0, nil, 0)`）来隐藏 `ptrace` API。与 `ptrace` 相比，`syscall` API 的调用频率要高得多，这将使在感兴趣的代码上设置断点变得更加困难。然而，在转储符号表时，引用 `syscall` 调用的代码也可能“跳出来”被研究人员发现。可以通过 `dlopen`/`dlsym` 动态解析 `syscall` 符号来隐藏这一点，或者使用不那么明显的方法来解析 `syscall`。一个更好的方法是复制进行 `ptrace` 调用所需的汇编代码，完全绕过符号表中任何可疑的引用。

导航到 `Hello ptrace!` 输出标签页，验证它是否在反复输出“`helloptrace`”。如果是这样，你已成功绕过 `PT_DENY_ATTACH`，并且在仍然附加到 `helloptrace` 命令的同时运行着 `lldb`！

在接下来的几章中，你将探索一种替代方法，通过检查 Mach-O 的 `__DATA.__la_symbol_ptr` 部分以及可爱的 `DYLD_INSERT_LIBRARIES` 环境变量，来削弱像 `ptrace` 这样的外部函数。

## 其他反调试技术

既然我们谈到了反调试，让我们把 iTunes 拿出来说说：长期以来，iTunes 实际上使用了 `ptrace` 的 `PT_DENY_ATTACH`。然而，较新版本的 iTunes 选择了一种不同的技术来防止调试：iTunes 现在会使用强大的 `sysctl` 函数检查它是否正在被调试，如果是，则终止自身。`sysctl` 是另一个内核函数（像 `ptrace` 一样），用于获取或设置内核值。iTunes 在运行时使用 `NSTimer` 反复调用 `sysctl` 来调用该逻辑。

以下是 iTunes 所做操作的简化 Swift 代码示例：

```
let mib = UnsafeMutablePointer<Int32>.allocate(capacity: 4)
mib[0] = CTL_KERN
mib[1] = KERN_PROC
mib[2] = KERN_PROC_PID
mib[3] = getpid()

var size: Int = MemoryLayout<kinfo_proc>.size
var info: kinfo_proc? = nil

sysctl(mib, 4, &info, &size, nil, 0)

if (info.unsafelyUnwrapped.kp_proc.p_flag & P_TRACED) > 0 {
  exit(1)
}
```

`sysctl` 预期参数的详细信息超出了本章的范围，感兴趣的读者可以自行探索，但要知道解决问题的方法不止一种。

## 要点

*   `ptrace` 是一个附加到其他进程的系统调用。

*   应用程序可以使用 `PT_DENY_ATTACH` 参数拒绝 `ptrace` 附加。

## 接下来去哪里？

使用你在本章中使用的 DTrace 转储脚本，探索系统的各个部分，看看 `ptrace` 何时被调用。

如果你感到自信，阅读 `ptrace` 的 `man` 页面，看看你是否能创建一个程序，自动附加到系统上的另一个程序。

还有精力？去 `man sysctl` 吧。那将是不错的夜间读物。

记住，有附加问题并不总是坏事！

# 第 15 章：共享库

共享库对于任何程序的运行都至关重要。本章重点介绍编译和链接过程，强调如何编写使用公共和私有 API 的代码。



共享库是一组在运行时加载到程序中的代码，而非在编译时包含。共享库无法独立运行——它们需要由可执行文件加载。iOS 中的共享库示例包括 `UIKit` 和 `Foundation` 框架。这些是 Apple 提供的第一方共享库，你可以链接它们。你也可以创建自己的框架，并将其打包到应用包中。

创建自己的共享库是一个有吸引力的开发选项。它们提供了可以在不同项目之间共享的代码封装。这也可以带来更严格的测试策略，你可以独立测试共享库，并确保其按预期工作。

## 共享库基础

有几种类型的共享库可以在运行时加载：*动态库*、*框架*和*插件*。

动态库，或 *dylib*，是一个仅包含可执行代码的共享可执行文件。

另一方面，框架更像是一个目录，它*可以*包含可执行代码——以及其他内容，如图像和 JSON 文件——几乎任何东西！事实上，一个框架甚至不需要包含*任何*代码就可以被归类为框架。框架以 `*.framework` 扩展名结尾，并包含封装资源的目录。

最后，还有插件。它们有点像框架，但应该尽可能自包含。也就是说，如果有人给你一个框架，你会期望调用该框架中实现的 API。插件应该尽可能自己完成工作，而不需要另一个实体调用其 API。

本章的重点主要是动态库，因为它是展示共享库和调用其代码的可执行文件的最简单选项。

为了理解动态库、链接和加载的工作原理，你将构建一个动态库和一个引用它的可执行文件。你将使用 `clang` 而不是 Xcode 来编译所有这些，以理解正在发生的事情。在这个示例中，你将创建一个调用 Swift 动态库代码的 C 可执行文件。你故意使用 Swift 和 C——而不是 Swift 和 Swift——因为它强调了符号名称解析的概念。当你学习 TBD 和模块映射时，你将学习如何从 Swift dylib 导入 Swift 代码。

### 构建 Swift 动态库

在以下部分中，鼓励你自己编写代码，但源代码可在 `starter` 目录中供复制/粘贴。

在终端中，导航到 `/tmp` 目录，并使用你喜欢的文本编辑器将以下代码添加到 `/tmp/SwiftSharedLibrary.swift`：

```swift
@_cdecl("swift_function")
public func swift_function() {
   print("hello from \(#function)")
}

public func mangled_function() {
   print("!!!!!! \(#function)")
}
```

使用以下命令将此代码编译为 dylib：

```bash
$ swiftc SwiftSharedLibrary.swift -emit-library -o libSwiftSharedLibrary.dylib
```

`swiftc` 命令是 `clang` 编译器的集成前端。这是花哨的技术术语，意思是它将编译 Swift 代码。:]

`-emit-library` 指示 `swiftc` 创建动态库而不是可执行文件。`-o` 标志允许你指定输出文件名，即 `libSwiftSharedLibrary.dylib`。默认情况下，Swift 会为你生成此名称。但是，明确指定是很好的，以防 Apple 将来决定更改此名称。

`SwiftSharedLibrary.swift` 源代码声明了三个函数（是的，三个）。Swift 编译器前端创建了两个修饰函数：

*   `swift_function`，其符号修饰名称为 `$s18SwiftSharedLibrary14swift_functionyyF`。

*   `mangled_function`，其修饰名称为 `s18SwiftSharedLibrary16mangled_functionyyF`。

此外，编译器生成了一个*类似 C 的未修饰函数*，名为 `swift_function`，它反过来调用修饰的等效函数。这一切都归功于 Swift 源代码中的 `@_cdecl("swift_function")` 属性。

通过转储符号表并 `grep` “function” 一词可以最好地看到这一点：

```bash
$ nm -U libSwiftSharedLibrary.dylib | grep function
0000000000003954 T _$s18SwiftSharedLibrary14swift_functionyyF
0000000000003c3c T _$s18SwiftSharedLibrary16mangled_functionyyF
0000000000003940 T _swift_function
```

`nm` 的 `-U` 选项过滤本地符号，这意味着它显示在 `libSwiftSharedLibrary.dylib` 中实现的符号，而不是在其他地方引用的符号。从输出中，大写 `T` 表示符号是*公共的*。这允许其他模块中的代码引用此符号。如果你在 Swift 源代码中没有包含 `public` 关键字，`t` 将是小写的，表示符号是私有的，不能从另一个模块引用——至少不能使用像 `dlsym` 这样的公共 API。

从输出中，观察通过 `@_cdel("swift_function")` 属性生成的未修饰 `_swift_function` 符号。注意编译器在编译代码时如何在（几乎）所有符号前添加下划线。

你还可以让 Swift 在任何像上面这样的输出中解修饰名称。你可以将任何输出通过管道传递给 `swift demangle`，你将看到解修饰的名称：

```bash
$ nm -U libSwiftSharedLibrary.dylib | grep function | swift demangle
0000000000003a48 T SwiftSharedLibrary.swift_function() -> ()
0000000000003cf4 T SwiftSharedLibrary.mangled_function() -> ()
0000000000003a34 T _swift_function
```

如果你需要查看 `nm` 输出中每个函数是什么，这会很有用。

### 构建 C 可执行文件

现在你将创建可执行文件以引用在 `libSwiftSharedLibrary.dylib` 中实现的未修饰 `swift_function`。将以下代码添加到 `/tmp/exe.c`：

```c
extern void swift_function(void);

int main() {
  swift_function();
  return 0;
}
```

上面的代码外部声明了 `swift_function()` 并尝试执行它。编译 `exe.c` 同时链接 `libSwiftSharedLibrary.dylib`：

```bash
$ clang exe.c -o exe libSwiftSharedLibrary.dylib
```

这次，你使用 `clang` 来编译 `exe.c` 文件。记住，`swiftc` 本质上是 `clang` 的包装器，内置了一些用于 Swift 的额外标志处理。

你刚刚将可执行文件编译为 `exe`。`clang` 足够聪明，推断出 `libSwiftSharedLibrary.dylib` 是一个动态库，并自动将其链接到你的可执行文件中。执行上述命令的另一种方式如下：

```bash
$ clang exe.c -o exe -lSwiftSharedLibrary -L./
```

此格式使用 `clang` 的 `-l` 选项告诉链接器它需要链接 `SwiftSharedLibrary`。当为动态库指定 `-l` 选项时，`ld` 将获取该名称，添加 `lib` 前缀，并在其搜索查询中附加 `.dylib`。因此，如果你传入 `-lPumpkinLatte`，`ld` 将在其动态库搜索路径中搜索 `libPumpkinLatte.dylib`。

但如何指定 `ld` 的搜索路径？这就是 `-L./` 标志的工作。此标志可以多次使用，它指示 `ld` 所有可能的位置来查找动态库。了解链接动态库的两种方式很重要，因为开发者和开发工具会交替使用这两种方法。

运行 `exe` 程序：

```bash
$ ./exe
```

`swift_function` 的预期输出出现了！

```
hello from swift_function()
```

#### 符号和依赖关系

在链接动态框架时，能够检查特定模块的依赖关系很有见地。对 `exe` 可执行文件使用 `otool -L` 来显示 `exe` 运行所需的共享库：

```bash
$ otool -L exe
```

这表明 `exe` 需要标准系统库和你的 `SwiftSharedLibrary.dylib` 才能运行。

```
exe:
   libSwiftSharedLibrary.dylib (compatibility version 0.0.0, current version 0.0.0)
   /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1319.100.3)
```



`-L` 选项会显示嵌入在 `exe` 可执行文件开头附近的框架加载命令，这将在后续章节中详细讨论。引用的 `libSwiftSharedLibrary.dylib` 被列为一项要求。

使用相同的 `otool -L` 选项，检查 `libSwiftSharedLibrary.dylib` 的依赖项：

```
$ otool -L libSwiftSharedLibrary.dylib
libSwiftSharedLibrary.dylib:
  libSwiftSharedLibrary.dylib (compatibility version 0.0.0, current version 0.0.0)
  /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1319.100.3)
  /usr/lib/swift/libswiftCore.dylib (compatibility version 1.0.0, current version 5.8.0)
```

重要的库是 `libswiftCore.dylib`，它提供了 Swift 源代码中引用的 `print` 等函数的 API。请记住 `libswiftCore.dylib` 这个名字，因为在后面处理静态库时会用到它。最终链接的库是 `libSystem.B.dylib`，它几乎被所有共享库导入，但与本示例无关。

在运行时，`dyld` 会获取这些库，解析 `exe` 的依赖项，然后递归地解析所有共享库的依赖项。这个过程会重复进行到下一层，直到没有更多需要加载的依赖项。你可以通过设置 `DYLD_PRINT_LIBRARIES` 环境变量来查看这个过程的实际运行情况。以下是我电脑上的部分摘录：

![](img/img60.png)

*注意*：如果你查看磁盘上的这些共享库，你会注意到一些奇怪的事情：这些库在指定位置的磁盘上并不存在！你可能还记得第 7 章“镜像”中提到的，Apple 已经将它们合并到了一个共享缓存中。在本章结束时，你将更深入地了解正在发生的事情及其原因。

当链接一个动态库时，通常——但并非总是！——是因为至少需要该库中的一个符号。使用 `nm` 显示 `exe` 的外部符号：

```
$ nm -mu ./exe
  (undefined) external _swift_function (from libSwiftSharedLibrary)
```

`-m` 选项显示符号引用自哪个模块。小写的 `-u` 只会显示外部符号。请记住，`-U` 用于模块中实现的符号，`-u` 用于模块中*未*实现的符号。

在编译时，链接器在 `libSwiftSharedLibrary.dylib` 中搜索 `swift_function` 符号，并在那里找到了一个引用。你不需要在你的环境中复制这个操作，但如果你将 C 源代码更改为调用一个不存在的函数，比如 `bad_function()`，你会得到以下错误，因为该符号无法解析：

```
$ sed  's/swift_function/bad_function/g'  exe.c > bad_exe.c
$ clang exe.c /tmp/libSwiftSharedLibrary.dylib
UUndefined symbols for architecture arm64:
  "_bad_function", referenced from:
      _main in bad_exe-d1e2511.o
ld: symbol(s) not found for architecture arm64
clang: error: linker command failed with exit code 1 (use -v to see invocation)
```

## 链接技巧

`@_cdecl()` 属性是一种常见的技巧，用于在非 Swift 代码中读取 Swift 符号，因为通常无法引用名称以美元符号开头的、经过名称修饰的 Swift 符号，例如 `$s18SwiftSharedLibrary16mangled_functionyyF`。

然而，有一些巧妙的技巧可以绕过这个问题！你将探索几种执行经过名称修饰的 `$s14SwiftSharedLibrary16mangled_functionyyF` 的技巧。

### 编译时链接

调用经过名称修饰的 Swift 函数的一种方法是使用 `ld` 的一个选项为所需函数创建一个别名。

```
$ clang exe.c libSwiftSharedLibrary.dylib -Xlinker -alias -Xlinker '_$s18SwiftSharedLibrary16mangled_functionyyF' -Xlinker _swift_function  -o ./exe
```

`-Xlinker` 命令一次向链接器 `ld` 传递一个参数。多次传递 `-Xlinker` 可能看起来很奇怪，但请考虑 `clang` 需要运行多个可执行文件——在不同的进程中！——并报告结果。如果你想查看 `ld` 的完整选项列表，请使用 `man ld`。只需记住，如果从 `clang` 调用，每个参数都必须以 `-Xlinker` 开头。另一种方法是使用 `-Wl` 标志，它期望用逗号代替空格，例如 `clang exe.c libSwiftSharedLibrary.dylib '-Wl,-alias,_$s18SwiftSharedLibrary16mangled_functionyyF,_swift_function' -o ./exe`。这很好，因为你只需要输入一次 `-Wl`。两种方法都可以——任你选择。

`-alias` 选项将所有对 `_swift_function` 的引用替换为 `_$s18SwiftSharedLibrary16mangled_functionyyF`。请小心提供正确的符号，因为失败时不会报告任何错误。现在运行 `exe` 会得到以下结果：

```
$ ./exe
!!!!!!! hello from mangled_function()
```

### 运行时链接

另一种选择是通过 `dlsym` API 使用运行时链接。你将在下一章深入探讨这个函数和 `dlopen`。但现在，我们先快速看一下。

将以下代码片段输入到名为 `exe2.c` 的文件中：

```
#include <dlfcn.h>
#include <stdlib.h>

int main() {
  void (*mangled_function)(void) = NULL;
  mangled_function = dlsym(
    RTLD_NEXT, "$s18SwiftSharedLibrary16mangled_functionyyF");

  if (mangled_function) {
    mangled_function();
  }
  return 0;
}
```

`dlsym` 将尝试在运行时查找该符号。如果成功，`mangled_function` 函数指针将包含该地址。

请注意，在运行时解析符号时，符号前面没有下划线。

然后，运行以下命令：

```
clang exe2.c libSwiftSharedLibrary.dylib -o exe2
```

执行它，你会再次看到相同的结果：

```
$ ./exe2
!!!!!!! hello from mangled_function()
```

*注意*：`dlsym` API 仅适用于公共符号——或者更技术性地说，适用于在其对应的 `nlist` 中包含 `N_EXT` 标志的符号。这意味着如果源代码有 C 的 `static` 或 Swift 的 `private` 属性，该符号将不会作为公共符号导出。你可以通过观察 `nm` 输出中的大写字符来轻松查看哪些符号是公共的，例如 `0000000000003894 T _swift_function` 中的 `T`。

### 链接符号？无所谓！！！符号

如果你知道一个动态库*永远不会*改变（即永远不会更新、永远不会重新编译），你可以根据模块的加载地址硬编码到该库的偏移量。

例如，如果你想在不使用符号的情况下调用 `libSwiftSharedLibrary.dylib` 中经过名称修饰的 `mangled_function()`，你可以找到代码在磁盘上的偏移量：

```
$ nm ./libSwiftSharedLibrary.dylib | grep mangled
0000000000003cf4 T _$s18SwiftSharedLibrary16mangled_functionyyF
```

在我的机器上，`mangled_function()` 位于偏移量 `0000000000003cf4`。这是一个十六进制值，需要在前面加上 `0x`。

然后，可以找到 `libSwiftSharedLibrary.dylib` 的起始加载地址，然后加上偏移量以获取该函数。以下是 `dontdothis.c` 的源代码：

```
#include <mach-o/dyld.h> // _dyld.* APIs
#include <string.h>      // strcmp
#include <libgen.h>      // basename

int main() {
  uintptr_t base = 0;
  // iterate over loaded images
  for (int i = 0; i < _dyld_image_count(); i++) {
    if (strcmp(basename((char*)_dyld_get_image_name(i)), "libSwiftSharedLibrary.dylib") == 0) {
      // we found the load address for libSwiftSharedLibrary.dylib
      base = (uintptr_t)_dyld_get_image_header(i);
      break;
    }
  }

  // execute mangled_function
  if (base) {
    void (*mangled_function)(void) = (void*)(base + 0x00000000003cf4);
    mangled_function();
  }

  return 0;
}
```

在我的机器上编译并运行会产生以下结果：

```
clang dontdothis.c libSwiftSharedLibrary.dylib -o ./dontdothis && ./dontdothis
!!!!!!! hello from mangled_function()
```

这里只是为了向你展示这是可以做到的。这是一个*糟糕*的主意——不要这样做！照我说的做，别学我。:]

### 防御性链接



最后一个技巧是为符号使用*弱*属性。如果符号无法解析，弱属性不会导致程序崩溃。

将以下内容添加到名为 `exe3.c` 的文件中：

```c
#include <stdio.h>

__attribute__((weak))
extern void swift_function(void);

__attribute__((weak))
extern void bad_function(void);

int main() {
  swift_function ? swift_function() : printf("swift_function not found!\n");
  bad_function ? bad_function() : printf("bad_function not found!\n");
  return 0;
}
```

使用 `-undefined dynamic_lookup` 选项进行编译，该选项告诉 `ld` 在编译时忽略未解析的符号，并在运行时尝试链接它们：

```
$ clang exe3.c -o exe3 libSwiftSharedLibrary.dylib -undefined dynamic_lookup && ./exe3
hello from swift_function()
bad_function not found!
```

*注意*：Xcode 在 iOS 上使用 `-undefined` 标志时会有一个烦人的警告。你可以通过 `-U` 选项显式列出你想要未定义的符号来绕过它，例如：`-Wl,-U,_bad_function,-U,_swift_function`。

注意 `swift_function` 被调用了，但 `bad_function` 没有被找到。重复编译，但这次不链接 `libSwiftSharedLibrary.dylib` 并运行 `exe3`：

```
$ clang exe3.c -o exe3 -undefined dynamic_lookup && ./exe3
swift_function not found!
bad_function not found!
```

如果没有 `__attribute__((weak))`，符号的地址会被假定为非零，从而导致 `dyld` 在运行时崩溃。

## 静态库

讨论动态库时，不提及其对应物——静态库，是不完整的！

有时，为符号设置单独的实体并不是理想的解决方案。当前的动态库设置使得 `libSwiftSharedLibrary.dylib` 及其路径成为可执行文件运行的必需依赖项。为了观察这一点，将 `libSwiftSharedLibrary.dylib` 的名称更改为其他名称：

```
$ mv libSwiftSharedLibrary.dylib libMovedSharedLibrary.dylib
$ ./exe
dyld: Library not loaded: libSwiftSharedLibrary.dylib
  Referenced from: /private/tmp/exe
  Reason: image not found
[1]    6074 abort      exe
```

如果你正在使用终端跟随示例操作，请务必将库重命名回其原始名称：

```
$ mv libMovedSharedLibrary.dylib libSwiftSharedLibrary.dylib
```

拥有这个外部的 `libSwiftSharedLibrary.dylib` 依赖要求可能是不理想的——特别是如果只有一个使用者使用它（在本例中是 `exe`）。

*注意*：有几种方法可以解决共享框架的依赖位置查找问题。动态库可以通过绝对路径或从调用模块的相对路径来引用。如果你有兴趣探索这一点，请查看 `ld` 的 `rpath` 选项。

编译动态库的另一种方法是将 `SwiftSharedLibrary.swift` 代码编译为*静态库*。静态库是一块可共享的编译代码，其行为有点像动态库，但被打包在调用模块内部。

将 `SwiftSharedLibrary.swift` 重新编译为静态库：

```
$ swiftc SwiftSharedLibrary.swift -static -emit-library -o SwiftSharedLibrary.a
```

使用 `-static` 选项与 `-emit-library` 一起会在 `SwiftSharedLibrary.a` 创建一个静态库。使用 `*.a` 是静态库的典型命名约定。

现在，编译 `exe.c` C 源文件，同时包含 `SwiftSharedLibrary.a` 静态库：

```
$ clang SwiftSharedLibrary.a exe.c -o exe
```

编译器会显示一些错误——好吧，很多错误：

```
ld: warning: Could not find or use auto-linked library 'swiftSwiftOnoneSupport'
ld: warning: Could not find or use auto-linked library 'swiftCore'
Undefined symbols for architecture arm64:
  "Swift.String.init(stringInterpolation: Swift.DefaultStringInterpolation) -> Swift.String", referenced from:
      SwiftSharedLibrary.swift_function() -> () in SwiftSharedLibrary.a(SwiftSharedLibrary-c49738.o)
      SwiftSharedLibrary.mangled_function() -> () in SwiftSharedLibrary.a(SwiftSharedLibrary-c49738.o)
... snip ...
```

糟糕！你包含了一个静态库，它有一些你没有链接的外部符号。还记得你使用 `otool -L` 查看 `libSwiftSharedLibrary.dylib` 时，看到它有一个依赖项 `libswiftCore.dylib` 来使用 Swift 的 `print` API 吗？由于 `libSwiftSharedLibrary.a` 的代码被直接编译到 `exe` 中，`exe` 现在需要链接到它的依赖项，比如 `/usr/lib/swift/libswiftCore.dylib`。

再次构建，但这次包含 `libSwiftSharedLibrary.a` 的依赖项 `libswiftCore.dylib`：

```
$ clang SwiftSharedLibrary.a exe.c -L/usr/lib/swift -lswiftCore -o exe
```

运行可执行文件，然后使用 `nm` 和 `otool` 检查 `exe` 中包含的编译本地符号和引用的框架：

```
$ ./exe
```

显示你期望的输出：

```
hello from swift_function()
```

现在，使用 `-L` 标志通过 `otool` 显示共享库：

```
$ otool -L exe
```

那些曾经单独打包在 `libSwiftSharedLibrary.dylib` 中的符号现在直接在 `exe` 中实现了！

```
exe:
   /usr/lib/swift/libswiftCore.dylib (compatibility version 1.0.0, current version 1205.0.24)
   /usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1292.100.5)
```

```
$ nm -mU exe | grep function
0000000100003908 (__TEXT,__text) external _$s14SwiftSharedLibrary14swift_functionyyF
0000000100003bf0 (__TEXT,__text) external _$s14SwiftSharedLibrary16mangled_functionyyF
00000001000038f4 (__TEXT,__text) external _swift_function
```

这是因为静态库本质上只是一堆目标文件，在链接时被添加到最终的二进制文件中。当使用 `nm` 检查代码时，来自库的函数与其余代码一起出现。它们最初来自单独文件这一事实不再明显。

请注意：如果你只将代码编译到一个模块中，则不需要静态库。如果你只是这样做，你应该直接添加代码，因为在这种情况下，创建静态库是一个多余的步骤。静态库旨在成为可共享的、多架构编译的代码，你可以分发给使用者，这对 SDK 制作者来说是一个很好的选择。

如果你打包的代码只应在一处调用，静态库非常有用。有时，供应商选择静态库而不是动态库，因为它可以为开发者提供更大的集成灵活性。例如，使用代码库可以将静态库直接嵌入到主可执行文件中，或者将静态库集成到动态库中，以便多个模块可以使用它。

### 基于文本的动态库文件

在上面的示例中，你创建了一个主可执行文件和一个动态库。编译时，链接器必须查看 `libSwiftSharedLibrary.dylib`，解析其符号表，并确保存在适当的符号以使链接成功。

当你退一步思考这个问题时，链接器不应该需要做所有这些繁重的工作。通过读取一个文本文件，就可以告诉链接器同样的事情。这就是*基于文本的动态库存根*或 **.tbd* 文件的作用。

了解基于文本的动态库（简称 TBD）文件的工作原理以及如何使用它们，对于引用公共和私有 API 至关重要。*如果你计划利用和链接远程主机（如 iOS）上私有框架中的 API，使用 TBD 文件非常有用！* 这是因为你不太可能物理访问开发机器上的共享库。从 Xcode 7 开始，Apple 不再为远程平台打包共享库，考虑到这会显著增加 Xcode 包的大小，这是可以理解的。

运行 `find` 终端命令：

```
$ find /Applications/Xcode.app -name "*.tbd"
```



这会导出 Xcode 中打包的所有 `*.tbd` 文件。这些文件在引用符号时被用作共享库的替代品。你可以通过 `open` 或 `cat` 终端命令查看其中任何一个看起来有趣的文件。以下是我最喜欢的一个：

```
$ cat /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/System/Library/PrivateFrameworks/CoreSymbolication.framework/CoreSymbolication.tbd
```

#### TBD 格式与 TAPI

基于文本的动态库存根需要有一个约定的格式，以便 `ld` 知道如何利用 TBD 文件。一个名为基于文本的应用程序编程接口（Text-based Application Programming Interface，或 *TAPI*）的开源实现可以从头文件或编译后的代码生成 TBD 文件。`tapi` 的源代码可以在 LLVM 仓库中找到，也是 [opensource.apple.com](https://opensource.apple.com/source/tapi/) 的一部分。你还可以查看 TBD 参数的额外文档（[`opensource.apple.com/source/tapi/tapi-1100.0.11/docs/TBD.rst.auto.html`](https://opensource.apple.com/source/tapi/tapi-1100.0.11/docs/TBD.rst.auto.html)）。

为了探索如何使用这些文件，你将编译一些代码，并将其视为一个你没有源代码（但*有*头文件，通过逆向工程或偶然发现 GitHub 上其他人的工作获得）的私有动态库。`starter` 项目目录包含 `Private.m` 和 `Private.h`，其中包含一个名为 `PrivateObjcClass` 的 Objective-C 类、一个名为 `SomeStringConstant` 的 `NSString` 常量和一个名为 `SomeCode` 的 C 函数。

在终端中，导航到你保存本章示例代码的位置。使用你喜欢的方法，检查 `Private.h` 和 `Private.m` 的内容。现在，将此代码编译为共享库，并将其视为一个私有库。

```
$ clang -shared -o /tmp/PrivateFramework.dylib Private.m -fmodules -arch arm64e -arch arm64 -arch x86_64
```

这会为所有当前支持的 macOS 硬件创建 `/tmp/PrivateFramework.dylib` 共享库。需要 `-fmodules`，因为 `Private.h` 头文件导入了一个模块，而不是 C 的 `#include` 头文件（参见 `Private.h` 中的 `@import Foundation;`）。使用 Xcode 中打包的 `tapi` 版本，为新创建的 `/tmp/PrivateFramework.dylib` 生成 TBD 文件。

```
$ /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/tapi stubify /tmp/PrivateFramework.dylib -o /tmp/libPrivateFramework.tbd
```

这会创建名为 `libPrivateFramework.tbd` 的 TBD 文件（记住，名称中的 `lib` 部分对于链接很重要！）。`tapi` 有几个选项，可以通过 `tapi --help` 查看。其中一个选项是 `stubify`，它从已编译的模块中提取符号。`-o` 参数指定文件的目标位置（如果你提供 `-o -`，它将输出到标准输出）。

使用上述命令创建的 TBD 文件在我的机器上具有以下内容：

```
--- !tapi-tbd
tbd-version:     4
targets:         [ x86_64-macos, arm64-macos, arm64e-macos ]
flags:           [ not_app_extension_safe ]
install-name:    '/tmp/PrivateFramework.dylib'
current-version: 0
compatibility-version: 0
exports:
  - targets:         [ x86_64-macos, arm64-macos, arm64e-macos ]
    symbols:         [ _SomeCode, _SomeStringConstant ]
    objc-classes:    [ PrivateObjcClass ]
...
```

上面的 TBD 使用了类似 YAML 的方式来声明值。上述一些重要的值：

*   `targets`：共享库包含的可执行文件切片。你之前在编译库时提供了三个架构，这在此处得到了反映。

*   `install-name`：共享库预期所在的实际路径。这应该与 `otool -L` 显示的内容匹配。

*   `symbols`：`exports` 下的一个子键。声明任何“类 C”符号，包括任何公共代码和数据。

*   `objc-classes`：`exports` 下的一个子键。声明任何 Objective-C 类。

上面的 TBD 文件声明了 `_SomeCode` 和 `_SomeStringConstant` 符号以及一个名为 `PrivateObjcClass` 的 Objective-C 类。加上相应的 `Private.h` 头文件，你现在拥有了编译可执行文件所需的所有组件。

TBD 文件将充当编译后的 `PrivateFramework.dylib` 模块的替代品用于链接。你将创建一个可执行文件，该文件将引用这些符号并通过 TBD 文件链接代码。

starter 项目包含一个名为 `tbdpoc.m` 的文件。编译此文件并将其与 TBD 文件链接。

```
$ clang tbdpoc.m -I. -L/tmp/ -lPrivateFramework -fmodules -o /tmp/tbdpoc
$ /tmp/tbdpoc
2023-04-06 14:42:56.710 tbdpoc[9757:587074] much wow, stuff of doing!
2023-04-06 14:42:56.710 tbdpoc[9757:587074] SomeStringConstant is: com.kodeco.tbd.example
```

`-L/tmp/ -lPrivateFramework` 组合在 TBD 文件上的工作方式与真实镜像文件一样。`-I.` 指示 `clang` 在当前目录中搜索头文件和包含文件。这是必要的，以便 `tbdpoc` 可以引用位于同一目录中的 `Private.h`。

除了 `-l`/`-L` 标志，你也可以直接指定 TBD 文件，编译器将读取该文件并链接到 `install-name` 中指定的框架。

这将产生完全相同的结果：

```
$ clang tbdpoc.m -I. libPrivateFramework.tbd -fmodules -o /tmp/tbdpoc
ld: warning: text-based stub file libPrivateFramework.tbd and library file libPrivateFramework.tbd are out of sync. Falling back to library file for linking.
```

值得注意的是，你可能会得到一个烦人的小警告，因为模块的 UUID（你已通过 `--no-uuids` 省略）不匹配，导致 `ld` 抱怨。浏览链接器的源代码 [`opensource.apple.com/source/ld64/`](https://opensource.apple.com/source/ld64) 显示，链接器将尝试将 TBD 文件中的 UUID 与磁盘上的 UUID 进行匹配——参见 [ld64/src/ld/Options.cpp](https://opensource.apple.com/source/ld64/ld64-530/src/ld/Options.cpp.auto.html)。这可以通过 `LD_PREFER_TAPI_FILE` 环境变量来抑制。

## 模块与模块映射

你已经尝试过 Swift 代码修饰名称并将其导入 C，也创建了将 Objective-C/C 代码导入 Objective-C/C 可执行文件的 TBD 文件。现在，是时候将一个 Objective-C 动态库导入 Swift 了。这是链接谜题的最后一块，因为 Swift 需要一个额外的组件才能正确地从外部库导入符号。

这个组件被称为*模块*。这个术语与本书中使用的模块的典型含义——编译后的代码——相冲突。LLVM 链接器版本的模块是头文件的“预编译”分组，与传统的 C `#include` 头文件相比，大大加快了编译过程。LLVM 有一篇关于模块及其可用参数的详细文章（[`clang.llvm.org/docs/Modules.html`](https://clang.llvm.org/docs/Modules.html)）。

你之前执行过包含模块的代码，在 Objective-C 代码中使用 `@import SomeModule;`，并告诉 `clang` 使用 `-fmodules` 参数编译模块。

你有几种方法可以在 Swift 中创建可用的模块。一种是通过 `swiftc` 命令工具使用 `-emit-module` 标志，它会创建一个 `*.swiftmodule`，可以在 Swift 代码中链接和引用。另一种是使用*模块映射*，这是一个 `clang` 理解的文本文件，作为 C 包含头文件和模块之间的桥梁。这种方法允许你从 Swift 调用私有 API，因为你可以在一个头文件中声明 API，将 The request was rejected because it was considered high risk


```
module YayModule {
  header "Private.h"
  export *
}
```

`module.modulemap` 文件至关重要！编译器会在指定的包含目录中查找此文件。如果存在，`clang` 会自动使用它。

这个 `module.modulemap` 定义了一个名为 `YayModule` 的模块，它导出了在 `Private.h` 中声明的 C/ObjC 符号。这将允许你即将创建的 Swift 源代码使用 `Private.h` 中引用的符号。选择 `YayModule` 这个模块名是为了强调你可以选择任何任意名称，只要在 Swift 源代码中导入相同的模块名即可。

`export *` 声明表示 `YayModule` 应该导出其所有导入的声明。这有点晦涩，所以用一个例子来更好地描述：`YayModule` 导入 `Private.h` 中的 Objective-C 头文件以声明 Objective-C 类。如果你不导出这些声明，除了 `YayModule` 模块外，你还必须手动导入一个 Objective-C 模块。*除非你清楚自己在做什么，否则你应该默认始终包含一个* *`export *`* *语句。*

你快完成了。创建一个名为 `/tmp/mmpoc.swift` 的 Swift 源文件，包含以下代码：

```
import YayModule

print("calling external: \(SomeStringConstant)")
SomeCode();
let c = PrivateObjcClass()
c.doStuff()
```

提醒一下，你现在应该在 `/tmp` The request was rejected because it was considered high risk


## 关键要点

*   `共享库`是你的代码之外的代码，在运行时或编译时加载。

*   除非你确实计划与多个客户端共享代码，否则创建一个库通常不值得付出这些开销。

*   `nm`和`otool`命令允许你检查共享库以查找函数名。

*   `swift demangle`命令将修饰后的函数名转换为你可以在代码中调用它们的形式。

*   链接器会自动解析动态框架的依赖关系。对于静态库，你需要自己进行解析。

*   链接器有一个`weak`属性，你可以在链接时使用，这样如果某个符号无法解析，程序就不会崩溃。

*   一个基于文本的动态库，或 TBD 文件，扩展名为`.tbd`，可以在编译代码时充当共享库的替代品。

*   `模块映射`文件充当 Swift 和 Objective-C 代码之间的桥梁。

## 接下来去哪里？

你的头开始疼了吗？在本章中，你学到了比你想要知道的更多关于动态框架的知识。你探索了编译和链接过程，同时意识到这并非关于语言本身，而更多是关于链接器需要解析符号。你学会了如何生成`*.tbd`文件来链接到你计算机磁盘上实际没有的库。你学会了如何使用`clang`的模块来导入私有代码以在 Swift 中使用。最后，你了解了 dyld 共享缓存以及如何在 Swift 中列出其库。

别忘了回顾第 7 章“镜像”，了解从共享缓存中转储内容的策略。现在，你可以在探索时检查它们并链接到它们。

尽管之前提到过，但你真的应该查看`ld`的`man`页面。链接器可以执行一些令人着迷的选项，这些选项可以为你节省数小时的头痛和在 Stack Overflow（[`stackoverflow.com`](https://stackoverflow.com)）上寻找半成品答案的时间。

# 第 16 章：使用 dlopen 和 dlsym 钩取与执行代码

使用 LLDB，你已经看到创建断点并检查感兴趣的内容是多么容易。你还看到了如何创建通常无法访问的类。不幸的是，你无法在开发时运用这种能力，因为如果框架或其任何类或方法被标记为私有，你就无法获得公共 API。然而，这一切即将改变。

是时候学习使用这些框架进行开发的互补技能了。在本章中，你将学习“钩取”Swift 和 C 代码的方法和策略，以及在开发时执行通常无法访问的方法。

当你在处理诸如私有框架之类的东西，并希望在自己的应用程序中执行或增强现有代码时，这是一项关键技能。为此，你将借助两个强大的函数：`dlopen`和`dlsym`。

## Objective-C 运行时 vs. Swift & C

Objective-C，得益于其强大的运行时，是一门真正的动态语言。即使在编译和运行时，甚至程序本身也不知道当下一个`objc_msgSend`出现时会发生什么。

钩取和执行 Objective-C 代码有不同的策略；你将在后面的章节中探索这些策略，但本章重点介绍如何在 Swift 下钩取和使用这些框架。

Swift 的行为非常像 C 或 C++。如果它不需要 Objective-C 的动态分派，编译器就不必使用它。这意味着当你查看一个不需要动态分派的 Swift 方法的汇编代码时，汇编代码可以直接调用包含该方法的地址。这种“直接”函数调用正是`dlopen`和`dlsym`真正大放异彩的地方。这就是你将在本章中学到的内容。

## 设置你的项目

在本章中，你将使用一个名为`Watermark`的入门项目，位于`starter`文件夹中。

这个项目非常简单。它所做的只是在一个`UIImageView`中显示一张带水印的图片。

![](img/img64.png)

然而，这张带水印的图片有些特别之处。实际显示的图片被隐藏在编译到程序中的字节数组中。也就是说，图片并非作为单独的文件捆绑在应用程序内。相反，图片实际上位于可执行文件本身内部。显然，作者不希望分发原始图片，预料到人们会逆向工程`Assets.car`文件，这是应用程序中存放图片的常见位置。相反，图片的数据存储在可执行文件的`__TEXT`段中，该段在通过 App Store 分发时由 Apple 加密。如果那个`__TEXT`段听起来很陌生，你将在第 17 章“你好，Mach-O”中了解它。

首先，你将探索钩取一个常见的 C 函数。一旦你掌握了概念，你将执行一个私有的 Swift 方法，由于 Swift 编译器的原因，该方法在开发时对你不可用。使用`dlopen`和`dlsym`，你将能够调用并执行框架内的这个私有方法，而无需对框架代码进行任何修改。

既然你在引言部分已经获得了比你想要的更多的理论知识，那么现在终于可以开始了。

## 简单模式：钩取 C 函数

在学习如何使用`dlopen`和`dlsym`函数时，你将针对`getenv`这个 C 函数。这个简单的 C 函数接受 The request was rejected because it was considered high risk


一旦你的可执行文件执行了 `main`，它就已经导入了加载命令中指定的所有动态框架，正如你在前面章节中所学到的。动态链接器将以深度优先的方式递归加载框架。如果你调用一个外部框架，它可以被 `dyld` 懒加载，或者在模块加载时立即加载。通常，大多数外部函数都是懒加载的，除非你指定了特殊的链接器标志。

对于懒加载的函数，第一次调用该函数时，会发生一系列活动，`dyld` 会找到负责该函数的模块和位置。然后，这个值会被放入内存中的一个特定 `section`（`__DATA.__la_symbol_ptr`，但我们稍后会讨论这个）。一旦外部函数被解析，所有对该函数的未来调用将不再由 `dyld` 解析。

这意味着，如果你想在应用程序启动之前就 hook 该函数，你需要创建一个动态框架来放置 hook 逻辑，这样它就能在 `main` 函数开始之前就可用。你将首先探索在你自己的可执行文件中 hook 一个 C 函数这个简单案例。

回到 `Watermark` 项目！

打开 `AppDelegate.swift`，并将 `application(_:didFinishLaunchingWithOptions:)` 替换为以下内容：

```swift
func application(
  _ application: UIApplication,
  didFinishLaunchingWithOptions launchOptions:
  [UIApplication.LaunchOptionsKey : Any]? = nil)
  -> Bool {
  if let cString = getenv("HOME") {
    let homeEnv = String(cString: cString)
    print("HOME env: \(homeEnv)")
  }
  return true
}
```

这会创建一个对 `getenv` 的调用，以获取 `HOME` 环境变量。

接下来，移除你之前创建的符号断点 `getenv`，然后构建并运行应用程序。

控制台输出将类似于以下内容：

```
HOME env: /Users/wtyree/Library/Developer/CoreSimulator/Devices/53BD59A2-6863-444C-8B4A-6C2E8159D81F/data/Containers/Data/Application/839B711F-0FB2-42B0-BC93-018868852A31
```

这是为你正在运行的模拟器设置的 `HOME` 环境变量。

假设你想要 hook `getenv` 函数，使其行为完全正常，但仅当参数是 `HOME` 时，返回与上述输出不同的内容。

如前所述，你需要创建一个 `Watermark` 可执行文件所依赖的框架，以获取 `getenv` 的地址，并在它在主可执行文件中被解析之前更改它。

在 Xcode 中，导航到 *File ▸ New ▸ Target*，并在“Framework & Library”部分选择 *Framework*。选择 `HookingC` 作为产品名称，并将语言设置为 *Objective-C*。

![](img/img66.png)

创建这个新框架后，创建一个新的 C 文件。在 Xcode 中，选择 *File ▸ New ▸ File*，然后选择 *C file*。将此文件命名为 `getenvhook`。取消选中 *Also create a header file* 复选框。将文件与项目其余部分一起保存。

![](img/img67.png)

确保此文件属于你刚刚创建的 `HookingC` 框架，而*不是* `Watermark`。

![](img/img68.png)

好吧……你终于要开始写一些代码了……我发誓。

打开 `getenvhook.c` 并将其内容替换为以下内容：

```c
#include <dlfcn.h>
#include <assert.h>
#include <stdio.h>
#include <dispatch/dispatch.h>
#include <string.h>
```

*   `dlfcn.h` 负责两个非常有趣的函数：`dlopen` 和 `dlsym`。

*   `assert.h` 用于测试包含真实 `getenv` 的库是否已正确加载。

*   `stdio.h` 将暂时用于 C 的 `printf` 调用。

*   `dispatch.h` 将用于正确设置 GCD 的 `dispatch_once` 函数的逻辑。

*   `string.h` 将用于 `strcmp` 函数，该函数比较两个 C 字符串。

接下来，使用下面显示的硬编码存根重新声明 `getenv` 函数：

```c
char * getenv(const char *name) {
  return "YAY!";
}
```

最后，构建并运行你的应用程序，看看会发生什么。你将得到以下输出：

```
HOME env: YAY!
```

太棒了！你用自己的函数替换了这个方法。然而，这还不是你想要的。你想要调用原始的 `getenv` 函数，并在输入为 `"HOME"` 时增强返回值。

如果你尝试在你的 `getenv` 函数内部调用原始的 `getenv` 函数会发生什么？现在就试试。添加一些临时代码，使 `getenv` 看起来像这样：

```c
char * getenv(const char *name) {
  return getenv(name);
  return "YAY!";
}
```

你可能会看到像这样的警告，但无论如何都要构建并运行。为了研究。

![](img/img69.png)

你的程序会……某种程度上……运行，然后最终崩溃。这是因为你刚刚创建了一个栈溢出。既然你已经创建了自己的 `getenv` 函数，所有对先前链接的 `getenv` 的引用现在都消失了。

撤销之前的那行代码。那个想法行不通。你需要一个不同的策略来获取原始的 `getenv` 函数。

首先，你需要弄清楚哪个库包含 `getenv` 函数。确保那行有问题的代码已被移除，然后再次构建并运行应用程序。暂停执行并打开 LLDB 控制台。

控制台弹出后，输入以下内容：

```
(lldb) image lookup -s getenv
```

你将得到类似于以下内容的输出：

```
1 symbols match 'getenv' in /Users/wtyree/Library/Developer/Xcode/DerivedData/Watermark-dlayapbfrqyqcyeehrxxaiewhkma/Build/Products/Debug-iphonesimulator/Watermark.app/Frameworks/HookingC.framework/HookingC:
        Address: HookingC[0x0000000000003f60] (HookingC.__TEXT.__text + 0)
        Summary: HookingC`getenv at getenvhook.c:15
1 symbols match 'getenv' in /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/usr/lib/system/libsystem_c.dylib:
        Address: libsystem_c.dylib[0x0000000000056378] (libsystem_c.dylib.__TEXT.__text + 347788)
        Summary: libsystem_c.dylib`getenv
1 symbols match 'getenv' in /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/System/Library/PrivateFrameworks/AppleAccount.framework/AppleAccount:
```

你会得到几个匹配项。其中一个将是你自己创建的 `getenv` 函数。更重要的是，你会得到你真正关心的 `getenv` 函数的位置。看起来这个函数位于 `libsystem_c.dylib` 中，其完整路径是 `/usr/lib/system/libsystem_c.dylib`。请记住，模拟器会在这些目录前加上那个长长的路径，但动态链接器足够智能，可以在正确的区域搜索。`RuntimeRoot` 之后的所有内容都是这个框架在真实 iOS 设备上实际存储的位置。

现在你确切地知道这个函数加载在哪里了，是时候调用神奇的“dl”二人组中的第一个了，`dlopen`。它的函数签名如下：

```c
extern void * dlopen(const char * __path, int __mode);
```

`dlopen` 期望一个 `char *` 形式的完整路径和第二个参数，这是一个表示为整数的模式，用于确定 `dlopen` 应如何加载模块。如果成功，`dlopen` 返回一个不透明句柄（一个 `void *`），如果失败则返回 `NULL`。

在 `dlopen`（希望）返回对模块的引用后，你将使用 `dlsym` 来获取对 `getenv` 函数的引用。`dlsym` 的函数签名如下：

```c
extern void * dlsym(void * __handle, const char * __symbol);
```

`dlsym` 期望将 `dlopen` 生成的引用作为第一个参数，将函数名作为第二个参数。如果一切顺利，`dlsym` 将返回第二个参数中指定符号的函数地址，如果失败则返回 `NULL`。

将你的 `getenv` 函数替换为以下内容：



```
char * getenv(const char *name) {
  void *handle = dlopen("/usr/lib/system/libsystem_c.dylib",
                        RTLD_NOW);
  assert(handle);
  void *real_getenv = dlsym(handle, "getenv");
  printf("Real getenv: %p\nFake getenv: %p\n",
          real_getenv,
          getenv);
  return "YAY!";
}
```

你使用了 `dlopen` 的 `RTLD_NOW` 模式，意思是：“嘿，别等待或搞什么花哨的延迟加载。现在就打开这个模块。”在通过 C 语言的 `assert` 确保句柄不是 `NULL` 之后，你调用 `dlsym` 来获取“真实” `getenv` 的句柄。

构建并运行应用程序。你将得到类似以下的输出：

```
Real getenv: 0x1018fe378
Fake getenv: 0x100d57e40
HOME env: YAY!
```

你的函数指针地址会与我的输出不同，但请注意真实和伪造的 `getenv` 之间的地址差异。

你开始明白该如何操作了。不过，你需要先对上面的代码做一些调整。例如，你可以将函数指针转换为你期望使用的精确函数类型。目前，`real_getenv` 函数指针是 `void *`，这意味着它可能是任何东西。你已经知道 `getenv` 的函数签名，所以可以直接将其转换为该类型。

最后一次用以下代码替换你的 `getenv` 函数：

```
char * getenv(const char *name) {
  static void *handle;      // 1
  static char * (*real_getenv)(const char *); // 2

  static dispatch_once_t onceToken;
  dispatch_once(&onceToken, ^{  // 3
    handle = dlopen("/usr/lib/system/libsystem_c.dylib",
                    RTLD_NOW);
    assert(handle);
    real_getenv = dlsym(handle, "getenv");
  });

  if (strcmp(name, "HOME") == 0) { // 4
    return "/WOOT";
  }

  return real_getenv(name); // 5
}
```

你可能不习惯这么多 C 代码，所以我们来分解一下：

1.  这创建了一个名为 `handle` 的 `static` 变量。它是静态的，所以这个变量将存在于函数的作用域之外。也就是说，当函数退出时，这个变量不会被擦除，但你仍然只能在 `getenv` 函数内部访问它。

2.  你在这里做了同样的事情，将 `real_getenv` 变量声明为静态，但你对 `real_getenv` 函数指针做了其他更改。你已将此函数指针转换为与 `getenv` 的签名匹配。这允许你通过 `real_getenv` 变量调用真实的 `getenv` 函数。很酷，对吧？

3.  你使用 GCD 的 `dispatch_once`，因为你真的只需要设置一次。这很好地补充了你在几行之前声明的 `static` 变量。你不想每次增强的 `getenv` 运行时都执行查找逻辑！

4.  你使用 C 语言的 `strcmp` 来查看你是否在查询 `"HOME"` 环境变量。如果是，你只需返回 `"/WOOT"` 来向自己展示你可以更改这个值。本质上，你是在覆盖 `getenv` 函数返回的内容。

5.  如果输入参数不是 `"HOME"`，那么就回退到默认的 `getenv`。

打开 `AppDelegate.swift`，并用以下代码替换 `application(_:didFinishLaunchingWithOptions:)`：

```
func application(
  _ application: UIApplication,
  didFinishLaunchingWithOptions launchOptions:
  [UIApplication.LaunchOptionsKey : Any]? = nil)
  -> Bool {
  if let cString = getenv("HOME") {
    let homeEnv = String(cString: cString)
    print("HOME env: \(homeEnv)")
  }

  if let cString = getenv("PATH") {
    let homeEnv = String(cString: cString)
    print("PATH env: \(homeEnv)")
  }
  return true
}
```

构建并运行应用程序。如果一切顺利，你将得到类似以下的输出：

```
HOME env: /W00T
PATH env: /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/usr/bin:/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/bin:/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/usr/sbin:/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/sbin:/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/usr/local/bin
```

如你所见，你钩住的 `getenv` 增强了 `HOME` 环境变量，但对于 `PATH` 则默认使用了正常的 `getenv`。

尽管有些烦人，但值得最后再强调一点。如果你调用一个 `UIKit` 方法，而 `UIKit` 调用了 `getenv`，你的增强版 `getenv` 函数将不会被调用，因为当 `UIKit` 的代码加载时，`getenv` 的地址已经被解析了。

为了更改 `UIKit` 对 `getenv` 的调用，你需要了解间接符号表，并修改存储在 `UIKit` 模块的 `__DATA.__la_symbol_ptr` 部分中的 `getenv` 地址。这将在后面的章节中学习。

## 高级模式：钩住 Swift 方法

处理非动态的 Swift 代码与处理 C 函数非常相似。然而，这种方法有几个复杂之处，使得钩住 Swift 方法稍微困难一些。

首先，Swift 在典型开发中经常使用类或结构体。这是一个独特的挑战，因为 `dlsym` 只会给你一个 C 函数。你需要增强这个函数，以便 Swift 方法可以引用 `self`（如果你获取的是实例方法）或引用类（如果你调用的是类方法）。当访问属于一个类的方法时，汇编代码在执行方法时通常会引用 `self` 或类的偏移量。由于 `dlysm` 会给你一个 C 类型的函数，你需要利用你对汇编、参数和寄存 The request was rejected because it was considered high risk


在 Xcode 中，确保 *项目导航器* 可见，按下 *Command-1*。接着，打开 *Products* 目录并右键点击 `Watermark.app`。然后，选择 *在 Finder 中显示*。

*注意*：在最近的版本中，Xcode 一直隐藏着 *Products* 文件夹。如果你在项目导航器中看不到它，请使用 *Product ▸ Show Build Folder in Finder*。

![](img/img70.png)

当 Finder 窗口弹出后，右键点击 `Watermark` 包并选择 *显示包内容*。

实际的 `Watermark` 可执行文件就位于这个目录中，因此你只需找到 `HookingSwift` 框架的可执行文件相对于这个 `Watermark` 可执行文件的位置即可。

![](img/img71.png)

接下来，选择 Frameworks 目录。最后选择 *HookingSwift.framework*。在这个目录中，你会找到 `HookingSwift` 二进制文件。

![](img/img72.png)

这意味着你已经找到了可以提供给 `dlopen` 的相对路径。修改你刚刚添加的 `dlopen` 函数调用，使其如下所示：

```
if let handle =
  dlopen("./Frameworks/HookingSwift.framework/HookingSwift",
         RTLD_NOW) {
}
```

现在进入困难的部分。你想要获取 `CopyrightImageGenerator` 类中负责 `originalImage` 属性的方法名称。到现在为止，你知道可以使用 `image lookup` LLDB 函数来搜索编译到可执行文件中的方法名。

既然你知道 `originalImage` 是用 Swift 实现的，那就使用 `image lookup` 命令进行“Swift 风格”的搜索。确保应用程序正在运行，然后在 LLDB 中输入以下内容：

```
(lldb) image lookup -rn HookingSwift.*originalImage
```

你将得到类似以下的输出：

```
1 match found in /Users/wtyree/Library/Developer/Xcode/DerivedData/Watermark-dlayapbfrqyqcyeehrxxaiewhkma/Build/Products/Debug-iphonesimulator/Watermark.app/Frameworks/HookingSwift.framework/HookingSwift:
  Address: HookingSwift[0x0000000000003264] (HookingSwift.__TEXT.__text + 328)
  Summary: HookingSwift`HookingSwift.CopyrightImageGenerator.originalImage.getter : Swift.Optional<__C.UIImage> at CopyrightImageGenerator.swift:45
```

在输出中，搜索包含 `Address: HookingSwift[0x0000000000003264]` 的行。这就是该方法在 `HookingSwift` 框架内的实现位置。对你来说，这个地址可能会有所不同。

在这个特定示例中，该函数在 `HookingSwift` 框架内的偏移量 `0x0000000000003264` 处实现。复制这个地址并在 LLDB 中输入以下命令：

```
(lldb) image dump symtab -m HookingSwift
```

这会转储 `HookingSwift` 框架的符号表。除了转储符号表，你还告诉 LLDB 显示 Swift 函数的修饰名称。显示中会出现相当多的符号。你可以使用复制到 LLDB 过滤栏中的那个地址，以便输出量变得可控。

你将得到一个与你复制的地址匹配的地址：

![](img/img73.png)

这是你感兴趣的行。

```
[    8]     54 D X Code            0x0000000000003264 0x0000000100e73264 0x00000000000000d4 0x000f0000 $s12HookingSwift23CopyrightImageGeneratorC08originalD033_71AD57F3ABD678B113CF3AD05D01FF41LLSo7UIImageCSgvg
```

是的，末尾那个巨大的字母数字块就是 Swift 修饰后的函数名。你将把这个庞大的字符串放入 `dlsym` 中，以获取 `originalImage` getter 方法的地址。

打开 *ViewController.swift* 并在你刚刚添加的 `if let` 内添加以下代码：

```
let sym = dlsym(handle, "$S12HookingSwift23CopyrightImageGeneratorC08originalD033_71AD57F3ABD678B113CF3AD05D01FF41LLSo7UIImageCSgvg")!
print("\(sym)")
```

*注意*：不要忘记清除 LLDB 过滤窗口中的任何值，否则你将看不到任何输出。

你选择了隐式解包可选值，因为你希望在符号名称错误时应用程序会崩溃。构建并运行应用程序。如果一切顺利，你将在控制台输出的末尾得到一个内存地址（你的地址可能会有所不同）：

```
0x00000001005df264
```

这个地址是 `dlsym` 提供的 `CopyrightImageGenerator` 的 `originalImage` 方法的位置。你可以通过在 LLDB 中为此地址创建断点来验证这一点：

```
(lldb) b 0x0000000103105770
```

LLDB 在以下函数上创建了一个断点：

```
Breakpoint 2: where = HookingSwift`HookingSwift.CopyrightImageGenerator.originalImage.getter : Swift.Optional<__C.UIImage> at CopyrightImageGenerator.swift:45, address = 0x00000001005df264
```

太好了！你可以在运行时获取此函数的地址，但如何调用它呢？幸运的是，你可以使用 `typealias` Swift 关键字来转换函数签名。

打开 *ViewController.swift*，在你刚刚添加的 `print` 调用正下方添加以下内容：

```
typealias privateMethodAlias = @convention(c) (Any) -> UIImage? // 1
let originalImageFunction = unsafeBitCast(sym, to: privateMethodAlias.self) // 2
let originalImage = originalImageFunction(imageGenerator) // 3
self.imageView.image = originalImage // 4
```

以下是其作用：

1.  这声明了一个在语法上等同于 `originalImage` 属性 getter 的 Swift 函数的函数类型。这里有一个非常重要的点需要注意。`privateMethodAlias` 被设计为接受一个 `Any` 类型的参数，但实际的 Swift 函数不接受任何参数。为什么呢？

    这是因为通过查看此方法的汇编代码，`self` 的引用预期在 `x0` 寄存器中。这意味着你需要将类的实例作为第一个参数提供给函数，以欺骗这个 C 函数，让它认为这是一个 Swift 方法。如果你不这样做，应用程序有可能会崩溃！

2.  现在你已经创建了这个新的别名，你正在将 `sym` 地址转换为这个新类型并将其命名为 `originalImageFunction`。

3.  你正在执行该方法，并将类的实例作为第一个也是唯一的参数提供给函数。这将导致 `x0` 寄存器被正确设置为类的实例。它将返回没有水印的原始图像。

4.  你正在将 `UIImageView` 的图像设置为没有水印的原始图像。

应用这些新的更改，构建并运行应用程序。正如预期的那样，原始的、无水印的图像现在将显示在应用程序中。

![](img/img74.png)

恭喜——你发现了两个新的强大函数以及如何正确使用它们。在运行时获取代码位置是一个强大的功能，它让你能够访问编译器通常阻止你访问的隐藏代码。此外，它还让你能够钩入代码，以便在运行时执行自己的修改。

## 关键点

*   `getenv` 函数在你的 `main` 函数之前很久就被调用了。因此，当你想钩入应用程序的开头时，`getenv` 是一个设置断点的好地方。

*   当你想钩入库时，请创建框架，因为一旦你的 `main` 加载，所有符号地址都将被绑定，你的应用程序将不再执行符号查找或加载。

*   使用 `dlopen` 显式加载模块，然后使用 `dlsym` 获取模块中函数的句柄。

*   处理 Swift 方法需要修饰名称，但你可以使用 `image dump symtab` 找到它们。

*   在 Swift 中，你可以使用 `typealias` 来转换函数签名。

## 从这里走向何方？

你正在学习如何操作动态框架。上一章向你展示了如何在 LLDB 中动态加载它们。本章向你展示了如何修改或执行你通常无法访问的 Swift 或 C 代码。在下一章中，你将玩转 Objective-C 运行时，动态加载框架，并使用 Objective-C 的动态调度来执行你没有 API 的类。



这是逆向工程中最令人兴奋的特性之一——所以请做好准备，喝杯咖啡，迎接你踏入下一章的旅程吧！

# 第 17 章：你好，Mach-O

Mach-O 是在任何 Apple 操作系统上运行的编译程序所使用的文件格式。了解这种格式对于调试和逆向工程都很重要，因为 Mach-O 定义的布局既适用于可执行文件在磁盘上的存储方式，也适用于可执行文件加载到内存中的方式。

了解指令引用的是内存的哪个区域在逆向工程方面很有用，但在探索 Mach-O 时，调试方面也有许多有用的隐藏宝藏。例如：

*   你可以在运行时内省一个外部函数调用。

*   你可以快速找到单例内存地址的引用，而无需触发断点。

*   你可以检查和修改你自己的应用或其他框架中的变量。

*   你可以执行安全审计，确保没有内部的、秘密的消息以字符串或方法的形式泄露到生产环境中。

本章介绍 Mach-O 的概念，而下一章 *Mach-O 乐趣* 将展示运用这些知识可以实现的有趣事情。请确保你在学习本章时摄入了足够的咖啡因，因为理论先行，乐趣将在下一章呈现。

## 术语

在深入研究你即将看到的所有不同 C `结构体` 的细节之前，最好先从高层次上了解一下 Mach-O 的布局。

这是每个编译后的可执行文件的布局；每个主程序、每个框架、每个内核扩展，*所有在 Apple 平台上编译的东西*。

![](img/img75.png)

每个编译后的 Apple 程序的开头都是 *Mach-O 头部*，它提供了关于该程序可以运行的 CPU 类型、可执行文件的类型（是框架？还是独立程序？）以及紧随其后的 *加载命令* 数量的信息。

加载命令是关于如何加载程序的指令，由 C `结构体` 组成，其大小因加载命令的类型而异。

其中一些加载命令提供了如何加载 *段* 的指令。可以将段视为具有特定内存保护类型的内存区域。例如，可执行代码应该只有读和执行权限；它不需要写权限。

程序的其他部分，如全局变量或单例，需要读和写权限，但不需要执行权限。这意味着可执行代码和全局变量的地址将位于不同的段中。

段可以有 0 个或多个称为 *节* 的子组件。这些是更细粒度的区域，受其父段赋予的相同内存保护约束。

再看一下上面的图表。`段命令 1` 指向可执行文件中的一个偏移量，该偏移量包含四个节命令，而 `段命令 2` 指向一个包含 0 个节命令的偏移量。最后，`段命令 3` 不指向可执行文件中的 *任何* 偏移量。

正是这些节对开发者和逆向工程师具有深远的意义，因为它们各自对程序有独特的用途。例如，有一个特定的节用于存储硬编码的 UTF-8 字符串，有一个特定的节用于存储对静态定义变量的引用，等等。

这两章 Mach-O 的最终目标是在本章向你展示一些有趣的加载命令，并在下一章揭示一些有趣的节。

在本章中，你将看到很多对系统头文件的引用。如果你看到类似 `mach-o/stab.h` 的内容，你可以通过 Xcode 的 `快速打开` 菜单（按 `Command-Shift-O`（默认设置））来查看它，然后输入 `/usr/include/mach-o/stab.h`。

![](img/img76.png)

我建议在搜索查询中添加 `/usr/include/`，因为 Xcode 有时并不那么智能。

如果你想在不使用 Xcode 的情况下查看此头文件，那么其物理位置将在：

```
${PATH_TO_XCODE}/Contents/Developer/Platforms/${SYSTEM_PLATFORM}.platform/Developer/SDKs/${SYSTEM_PLATFORM}.sdk/usr/include/mach-o/stab.h
```

其中 `${SYSTEM_PLATFORM}` 可以是 `MacOSX`、`iPhoneOS`、`iPhoneSimulator`、`WatchOS` 等。

现在你已经有了鸟瞰式的概述，是时候深入细节，查看所有可爱的 C `结构体` 了。

## Mach-O 头部

每个编译后的 Apple 可执行文件的开头都有一个特殊的 `结构体`，它表明这是一个 Mach-O 可执行文件。这个 `结构体` 可以在 *mach-o/loader.h* 中找到。

请记住这个头文件的名称，因为它在本章中会被频繁引用。

这个 `结构体` 有两个变体：一个用于 32 位操作系统（`mach_header`），另一个用于 64 位操作系统（`mach_header_64`）。除非另有说明，本章将默认讨论 64 位系统。

让我们看看 `struct mach_header_64` 的布局。

```
struct mach_header_64 {
  uint32_t  magic;    /* mach magic number identifier */
  cpu_type_t  cputype;  /* cpu specifier */
  cpu_subtype_t cpusubtype; /* machine specifier */
  uint32_t  filetype; /* type of file */
  uint32_t  ncmds;    /* number of load commands */
  uint32_t  sizeofcmds; /* the size of all the load commands */
  uint32_t  flags;    /* flags */
  uint32_t  reserved; /* reserved */
};
```

第一个成员 `magic` 是一个硬编码的 32 位无符号整数，它表明这是 Mach-O 头部的开始。

这个 `magic` 数字的值是多少？在 `mach-o/loader.h` 头文件稍后的位置，你会找到以下内容：

```
/* Constant for the magic field of the mach_header_64 (64-bit architectures) */
#define MH_MAGIC_64 0xfeedfacf /*the 64-bit mach magic number*/
#define MH_CIGAM_64 0xcffaedfe /*NXSwapInt(MH_MAGIC_64)*/
```

这意味着每个 64 位的 Mach-O 可执行文件都将以 `0xfeedfacf` 开头，或者如果字节顺序被交换，则以 `0xcffaedfe` 开头。在 32 位系统上，`magic` 值是 `0xfeedface`，或者如果字节顺序被交换，则是 `0xcefaedfe`。

正是这个值让你能够快速确定文件是否是 Mach-O 可执行文件，以及它是为 32 位还是 64 位架构编译的。

`magic` 数字之后是 `cputype` 和 `cpusubtype`，它们表明此 Mach-O 可执行文件被允许在何种类型的 CPU 上运行。

`filetype` 对于了解你正在处理哪种类型的可执行文件很有用。

同样，查阅 *mach-o/loader.h* 会显示以下定义…

```
#define MH_OBJECT 0x1   /* relocatable object file */
#define MH_EXECUTE  0x2 /* demand paged executable file */
#define MH_FVMLIB 0x3   /* fixed VM shared library file */
#define MH_CORE   0x4   /* core file */
... // there’s way more below but ommiting for brevity...
```

因此，对于主可执行文件（即不是框架），`filetype` 将是 `MH_EXECUTE`。

在 `filetype` 之后，头部下一个最有趣的方面是 `ncmds` 和 `sizeofcmds`。加载命令指示了属性以及可执行文件如何加载到内存中。

是时候从理论中休息一下，在实际中看看这个了，通过在终端中检查可执行文件的 Mach-O 头部的原始字节。

### grep 中的 Mach-O 头部

打开一个 *终端* 窗口。我将以 *grep* 可执行命令为例，但你可以选择任何你感兴趣的终端命令。输入以下内容：

```
xxd -l 32 /usr/bin/grep
```

此命令表示仅转储 `grep` 可执行文件完整路径的前 32 个原始字节。为什么是 32 字节？在 `struct mach_header_64` 声明中，有 8 个变量，每个变量长 4 字节。

你将得到类似以下的内容：

```
00000000: cffa edfe 0700 0001 0300 0080 0200 0000  ................
00000010: 1300 0000 4007 0000 8500 2000 0000 0000  ....@..... .....
```



现在正是提醒自己的好时机：Apple Silicon、arm64 系统使用*小端*格式。这意味着字节顺序是反转的。

如果你的魔数与上面列出的不匹配，也与提到的另一个选项不匹配，那么你可能有一个*胖*可执行文件。下一节将更详细地介绍胖可执行文件的结构，但它将建立在本节内容的基础上，所以不要完全跳到下一节，请继续阅读！

*注意*：尽管现代 Apple 架构是小端的，但 Apple 可以将 Mach-O 信息存储为大端或小端格式，这部分是由于可以追溯到 PPC 架构的历史原因。

iOS 不会这样做，因此每个 iOS 文件的 Mach-O 头在磁盘和内存中都是小端的。

相比之下，macOS 上磁盘中的 Mach-O 头顺序可以是任一格式，但在内存中将是小端的。

在本节后面，你将查看 macOS 的 `CoreFoundation` 模块，其 Mach-O 头以大端格式存储。标准，嗯？

*注意*：如果你没有得到任何正确的输出，请确保你的 `grep` 实际上位于 `/usr/bin/grep`。由于 homebrew 和 oh-my-zsh 等工具提升了你的体验，有时基本实用程序会被移动或设置别名。

仔细查看 `xxd` 输出的前 4 个字节。

```
cffa edfe
```

这可以拆分为单个字节……

```
cf fa ed fe
```

然后按字节反转……

```
fe ed fa cf
```

现在，`MH_MAGIC_64`，又名 `0xfeedfacf` 魔数变量，应该显而易见了，表明这是为 64 位系统编译的。

幸运的是，`xxd` 终端命令有一个针对小端架构的特殊选项：*-e* 选项。在你之前的终端命令中添加 `-e` 选项。

```
xxd -e -l 32 /usr/bin/grep
```

你会得到类似以下的内容：

```
00000000: feedfacf 01000007 80000003 00000002  ................
00000010: 00000013 00000740 00200085 00000000  ....@..... .....
```

让我们将所有这些值放入 `struct mach_header_64`：

```
struct mach_header_64 {
  uint32_t      magic      = 0xfeedfacf
  cpu_type_t    cputype    = 0x01000007
  cpu_subtype_t cpusubtype = 0x80000003
  uint32_t      filetype   = 0x00000002
  uint32_t      ncmds      = 0x00000013
  uint32_t      sizeofcmds = 0x00000740
  uint32_t      flags      = 0x00200085
  uint32_t      reserved   = 0x00000000
};
```

在这里，你可以看到第一个值的 `magic` 数是 *0xfeedfacf*。这比在脑海中反转字节要容易一些！

在 `0xfeedfacf` 之后，有一个 `0x01000007`。要弄清楚这个值，你必须查阅 *mach/machine.h*，其中包含以下值：

```
#define CPU_ARCH_ABI64    0x01000000  /* 64 bit ABI */
...
#define CPU_TYPE_X86    ((cpu_type_t) 7)
```

机器类型是 `CPU_ARCH_ABI64` 与 `CPU_TYPE_X86` 进行或运算，产生十六进制的 `0x01000007`（或十进制的 `16777223`）。

*注意*：根据你的计算机型号和 `grep` 的版本，你可能会收到一些不同的输出，但 Mach-O 的格式将保持不变。将其作为参考，并解读你自己的唯一值。

同样，`cpusubtype` 值 `0x80000003` 可以从同一个头文件中确定，由 `CPU_SUBTYPE_LIB64` 和 `CPU_SUBTYPE_X86_64_ALL` 进行或运算得到。`filetype` 的值为 `0x00000002`，或者更准确地说，是 `MH_EXECUTE`。

有 19 个加载命令（十六进制为 `0x00000013`，其大小为 `0x00000740`）。*`flags`* 值 `0x00200085` 包含一系列或运算在一起的选项，但我将让你自己深入 *mach-o/loader.h* 来弄清楚它们。

如果你需要一个具体的作业任务，请找出 `flags` 变量中 `0x00200000` 值的含义。

最后，是 `reserved` 值，这只是一堆无聊的零，在这里没有任何意义！

### 胖头

一些可执行文件实际上是一组一个或多个可执行文件“粘合”在一起。例如，许多应用程序同时编译 32 位和 64 位可执行文件，并将它们放入一个“胖”可执行文件中。这种多个可执行文件的“粘合”由一个*胖头*指示，它也有一个独特的 `magic` 值，将其与 Mach-O 头区分开来。

紧随胖头之后的是 `struct`，它们指示 CPU 类型和文件中胖头存储位置的偏移量。

![](img/img77.png)

查看 *mach-o/fat.h* 给出以下结构体：

```
#define FAT_MAGIC 0xcafebabe
#define FAT_CIGAM 0xbebafeca  /* NXSwapLong(FAT_MAGIC) */

struct fat_header {
  uint32_t  magic;    /* FAT_MAGIC or FAT_MAGIC_64 */
  uint32_t  nfat_arch;  /* number of structs that follow */
};

...
#define FAT_MAGIC_64  0xcafebabf
#define FAT_CIGAM_64  0xbfbafeca  /* NXSwapLong(FAT_MAGIC_64) */
```

尽管有一个 64 位等效的胖头，但 32 位版本在 64 位系统中仍然广泛使用。64 位胖头实际上仅在可执行文件切片的偏移量大于 4MB 时使用。这与你在上一节看到的 Mach-O 64 位变体头不同，后者仅在 64 位系统中使用。

胖头包含一定数量的*胖架构*结构体，其数量由紧随胖头之后的值 `nfat_arch` 指示。

这是胖架构的 64 位版本：

```
struct fat_arch_64 {
  cpu_type_t  cputype;  /* cpu specifier (int) */
  cpu_subtype_t cpusubtype; /* machine specifier (int) */
  uint64_t  offset;   /* file offset to this object file */
  uint64_t  size;   /* size of this object file */
  uint32_t  align;    /* alignment as a power of 2 */
  uint32_t  reserved; /* reserved */
};
```

这是胖架构的 32 位版本：

```
struct fat_arch {
  cpu_type_t  cputype;  /* cpu specifier (int) */
  cpu_subtype_t cpusubtype; /* machine specifier (int) */
  uint32_t  offset;   /* file offset to this object file */
  uint32_t  size;   /* size of this object file */
  uint32_t  align;    /* alignment as a power of 2 */
};
```

胖头中的 `magic` 值将指示使用这些 32 位或 64 位结构体中的哪一个。

想看看带有胖头的可执行文件的真实示例吗？查看 macOS 的 *WebKit* 框架。在终端中，输入：

```
file /System/Library/Frameworks/WebKit.framework/Frameworks/libWebKitSwift.dylib
```

你会看到类似以下的内容：

```
/System/Library/Frameworks/WebKit.framework/Frameworks/libWebKitSwift.dylib: Mach-O universal binary with 2 architectures: [x86_64:Mach-O 64-bit dynamically linked shared library x86_64] [arm64e:Mach-O 64-bit dynamically linked shared library arm64e]
/System/Library/Frameworks/WebKit.framework/Frameworks/libWebKitSwift.dylib (for architecture x86_64):  Mach-O 64-bit dynamically linked shared library x86_64
/System/Library/Frameworks/WebKit.framework/Frameworks/libWebKitSwift.dylib (for architecture arm64e):  Mach-O 64-bit dynamically linked shared library arm64e
```

这表示 `WebKit` 由两个架构切片并粘合在一起：*x86_64*、*arm64e*。你可以在空闲时间，使用 LLDB 在加载 `WebKit` 模块的程序上查看加载了哪个架构。

例如，以下操作在调试链接到 `dyld` 的 macOS 应用程序时有效。示例片段将来自我计算机上 `grep` 的胖二进制文件。打开一个终端窗口并为可执行文件启动 lldb：

```
lldb /usr/bin/grep
```

这将为 `grep` 应用程序打开一个 LLDB 会话，这是一个随 macOS 附带的小工具，用于查找和替换文本。

然后在 LLDB 会话中，输入以下内容：

```
(lldb) image list -h dyld
[  0] 0x000000019607e000
```

这将转储 dyld 模块的加载地址。获得加载地址后，转储包含 Mach-O 头的内存。

```
(lldb) x/8wx 0x000000019607e000
0x19607e000: 0xfeedfacf 0x0100000c 0x80000002 0x00000007
0x19607e010: 0x0000000f 0x00000838 0x80000085 0x00000000
```



在我的计算机上，`cpusubtype` 的值为 `0x80000002`，这对应于 `mach/machine.h` 中的以下定义：

```
#define CPU_SUBTYPE_LIB64       0x80000000      /* 64 bit libraries */
#define CPU_SUBTYPE_PTRAUTH_ABI 0x80000000      /* pointer authentication with versioned ABI */
....
#define CPU_SUBTYPE_ARM64E              ((cpu_subtype_t) 2)
```

因此，我可以判断 `dyld` 的 Arm64e 切片已被加载到我的进程中，因为这两个值是合并在一起的。

现在转向 `dyld` 的磁盘表示，转储原始字节。退出 LLDB 或打开一个新的终端标签页，输入以下命令：

```
xxd -l 68 -e /usr/lib/dyld
```

这将产生类似于以下的输出：

```
00000000: bebafeca 03000000 07000000 03000000   ................
00000010: 00400000 f0570d00 0e000000 07000001   ..@...W.........
00000020: 03000000 00c00d00 d0e80f00 0e000000   ................
00000030: 0c000001 02000080 00c01d00 50620f00   ..............bP
00000040: 0e000000                              ....
```

`0xbebafeca` 或 `FAT_CIGAM` 是一个字节序交换（大端）格式的 32 位胖头。这意味着 `-e` 参数并非必需。为什么使用 68 字节作为长度？让我们来计算一下……

*   在开头有一个 `struct fat_header`，包含两个 4 字节的成员，分别称为 `magic` 和 `nfat_arch`。`nfat_arch` 的值为 `0x03000000`，但既然你知道它是字节序交换的，实际值就是 `0x00000003`。这使得到目前为止这个头的总计数为 8 字节。

*   紧随 `fat_header` 之后是三个 `struct fat_arch`（因为 `nfat_arch` 是 3）。`fat_arch` 是 32 位等效结构，包含 5 个 4 字节的成员。这意味着还有额外的 60 字节（20 字节 × 3）值得关注，使得总字节数达到 68。

通过将 `-e` 参数替换为字节大小参数（`-g`），来增强上述终端命令，指定以 4 字节分组显示输出。

```
xxd -l 68 -g 4 /usr/lib/dyld
```

现在原始胖头数据应该更易于查看。

```
00000000: cafebabe 00000003 00000007 00000003  ................
00000010: 00004000 000d57f0 0000000e 01000007  ..@...W.........
00000020: 00000003 000dc000 000fe8d0 0000000e  ................
00000030: 0100000c 80000002 001dc000 000f6250  ..............bP
00000040: 0000000e                             ....
```

*注意*：如果胖头是 64 位变体，`-g 4` 选项将无法工作，因为在 `struct fat_arch_64` 中混合了 8 字节和 4 字节的变量。

前两个值——`0xcafebabe` 和 `0x00000003`——是 `struct fat_header`，而其余字节属于三个 `struct fat_arch` 中的一个。检查第一个 `struct fat_arch`，我们可以看到它是用于 i386 的，因为 cputype 为 `0x00000007`，cpusubtype 为 `0x00000003`，你之前已经见过。i386 切片的起始偏移量为 `0x00004000`（16384），其大小为 `0x000d57f0`。

为了证明 i386 切片位于文件起始偏移量 16384 处，使用 `xxd` 的 `-s` 选项转储 i386 头。

```
xxd -l 32 -e -s 16384 /usr/lib/dyld
```

正如你所猜测的，`-s` 选项指定起始偏移量。你将看到 i386 切片的 Mach-O 头，其中的 `feedface` 与 `loader.h` 中的 magic 条目匹配。

```
00004000: feedface 00000007 00000003 00000007   ................
00004010: 00000012 000006d4 00000085 00000001   ................
```

查看 `/usr/lib/dyld` 的头，你能破译出另外两个切片是什么吗？在终端窗口中，你可以通过输入 `file /usr/lib/dyld` 来检查你的猜测。

既然已经讨论了头，现在是时候深入加载命令了。

## 加载命令

紧随 Mach-O 头之后的是加载命令，它们提供了关于如何将可执行文件加载到内存中的指令，以及其他杂项细节。这就是有趣的地方。每个加载命令由一系列 `struct` 组成，每个结构的大小和参数各不相同。

幸运的是，对于每个加载命令 `struct`，前两个变量始终是一致的，即 `cmd` 和 `cmdsize`。

`cmd` 将指示加载命令的类型，而 `cmdsize` 将给出 `struct` 的大小。这使你可以遍历加载命令，然后根据适当的 `cmdsize` 进行跳转。

Mach-O 的作者预见到了这种情况，并提供了一个通用的加载命令 `struct`，名为 `struct load_command`。

```
struct load_command {
  uint32_t cmd;   /* type of load command */
  uint32_t cmdsize; /* total size of command in bytes */
};
```

这使你可以从每个加载命令开始，将其视为这个通用的 `struct load_command`。一旦你知道了 `cmd` 的值，就可以将内存地址转换为适当的 `struct`。

那么 `cmd` 可以有哪些值呢？我们再次信任 `mach-o/loader.h`。

```
#define LC_SEGMENT_64 0x19  /*64-bit segment of this file to be mapped*/
#define LC_ROUTINES_64  0x1a  /* 64-bit image routines */
#define LC_UUID   0x1b  /* the uuid */
```

如果你看到一个以 `LC` 开头的常量，那么你就知道那是一个加载命令。加载命令有 64 位和 32 位等效版本，因此请确保使用适当的版本。64 位加载命令的名称将以“`_64`”结尾。话虽如此，64 位系统仍然可以使用 32 位加载命令。例如，`LC_UUID` 加载命令的名称中不包含 `_64`，但它包含在所有可执行文件中。

`LC_UUID` 是较简单的加载命令之一，因此是一个很好的入门示例。`LC_UUID` 提供了*通用唯一标识符*，用于标识可执行文件的特定版本。此加载命令不提供任何特定的段信息，因为它全部包含在 `LC_UUID` 结构中。

实际上，`LC_UUID` 加载命令的加载命令结构是 `mach-o/loader.h` 中的 `struct uuid_command`：

```
/*
 * The uuid load command contains a single 128-bit unique random number that
 * identifies an object produced by the static link editor.
 */
struct uuid_command {
    uint32_t  cmd;    /* LC_UUID */
    uint32_t  cmdsize;  /* sizeof(struct uuid_command) */
    uint8_t uuid[16]; /* the 128-bit uuid */
};
```

回到 `grep`，你可以使用 `otool` 命令的 `-l`（加载命令）选项查看 `grep` 的 UUID。

```
otool -l /usr/bin/grep | grep LC_UUID -A2
```

这将转储包含短语 `LC_UUID` 的任何匹配项之后的两行。

```
 cmd LC_UUID
  cmdsize 24
    uuid F6870A1F-5337-3CF8-B7F5-2573A085C90E
```

`otool` 已将 `cmd` 从 `0x1b` 转换为 `LC_UUID`，将 `cmdsize` 显示为 `sizeof(struct uuid_command)`（即 24 字节），并以漂亮的格式显示了 UUID 值。如果你使用的是与我相同的 macOS 版本，那么你将拥有相同的 UUID！

## 段

`LC_UUID` 是一个简单的加载命令，因为它是自包含的，并且不提供指向可执行文件段/节的偏移量。现在是时候将你的注意力转向*段*了。

段是具有特定权限的内存分组。一个段可以有 0 个或多个名为*节*的子组件。

在深入提供段指令的加载命令结构之前，让我们先讨论一下程序中通常能找到的一些段。

*   `__PAGEZERO` 段是内存中的一个区域，本质上是一个“无人区”。此段包含 0 个节。此内存区域没有读、写或执行权限，并在 64 位进程中占据低 32 位。这在开发者搞错指针或解引用 `NULL` 时很有用；如果发生这种情况，程序将崩溃，因为该内存区域（位 0 到 2³²）没有读权限。只有主可执行文件（即不是框架）才会包含 `__PAGEZERO` 加载命令。




## `__TEXT` 段

`__TEXT` 段存储可读且可执行的内存。这是应用程序代码所在的位置。如果你想存储一些不应在内存中被修改的内容（如可执行代码或硬编码字符串），那么这就是存放内容的段。通常，`__TEXT` 段会有多个节，用于存储各种不可变数据。

## `__DATA` 段

`__DATA` 段存储可读且可写的内存。这是大多数 Objective-C 数据（因为该语言是动态的，可以在运行时更改）以及内存中的可变变量所在的位置。通常，`__DATA` 段会有多个节，用于存储各种可变数据。

## `__LINKEDIT` 段

`__LINKEDIT` 段是一个只具有读取权限的内容集合。此段存储符号表、权限文件（如果不在模拟器上）、代码签名信息以及其他使程序能够运行所必需的信息。尽管此段包含大量重要数据，但它没有节。

## 真实案例

让我们通过一个真实案例来巩固这些信息。使用 LLDB 并附加到任何进程。是的，任何进程！我将选择模拟器的 `SpringBoard` 作为示例。

启动模拟器后，输入以下内容：

```
lldb -n SpringBoard
```

附加后，输入以下内容：

```
(lldb) image dump sections SpringBoard
```

这将转储 `SpringBoard` 模块的节（和段）。

```
Sections for '/Users/wtyree/vmShare/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/System/Library/CoreServices/SpringBoard.app/SpringBoard' (arm64):
  SectID     Type             Load Address                             Perm File Off.  File Size  Flags      Section Name
  ---------- ---------------- ---------------------------------------  ---- ---------- ---------- ---------- ----------------------------
  0x00000100 container        0x0000000000000000-0x0000000100000000)* ---  0x00000000 0x00000000 0x00000000 SpringBoard.__PAGEZERO
  0x00000200 container        [0x0000000102bc0000-0x0000000102bd0000)  r-x  0x00000000 0x00010000 0x00000000 SpringBoard.__TEXT
  0x00000001 code             [0x0000000102bc15cc-0x0000000102bc15d0)  r-x  0x000015cc 0x00000004 0x80000400 SpringBoard.__TEXT.__text
  ... 等等 ...
```

再次强调，这是不同段和节在内存中的分解。如果你想查看磁盘上的 Mach-O 布局指令，可以使用以下命令：

```
(lldb) image dump objfile SpringBoard
```

这将给你相当多的信息，因为它会输出 Mach-O 加载命令以及模块中找到的所有符号。如果你滚动到顶部，你会找到所有的加载命令。

需要注意的是，段和节在磁盘上的位置与在内存中的实际位置是不同的，因为一旦加载到内存中，它们的值将会不同。

*注意*：和往常一样，我编写了一个 LLDB 命令，它以更好的格式显示输出，并提供了更高级的选项来从可执行文件的特定节中提取信息。它叫做 `section`。你可以在本书的附录 C：“有用的代码片段”材料中找到它。

## 以编程方式查找段和节

在本章的演示部分，你将构建一个 macOS 可执行文件，该文件遍历已加载的模块，并打印每个模块中找到的所有段和节。

打开 Xcode，创建一个新项目，选择 `macOS`，然后选择 `Command Line Tool`，并将此程序命名为 `MachOSegments`。确保选择了 `Swift` 语言。

![

打开 `main.swift` 并将其内容替换为以下内容：

```swift
import Foundation
import MachO // 1

for i in 0..<_dyld_image_count() { // 2
  let imagePath =
    String(validatingUTF8: _dyld_get_image_name(i))! // 3
  let imageName = (imagePath as NSString).lastPathComponent
  let header = _dyld_get_image_header(i)! // 4
  print("\(i) \(imageName) \(header)")
}

CFRunLoopRun() // 5
```

分解如下：

1.  尽管 `Foundation` 会间接导入 `MachO` 模块，但为了安全和代码清晰，你显式导入了 `MachO` 模块。你很快将使用 `mach-o/loader.h` 中的几个结构体。

2.  `_dyld_image_count` 函数将返回进程中所有已加载模块的总数。你将使用它在 for 循环中遍历所有模块。

3.  `_dyld_get_image_name` 函数将返回镜像的完整路径。

4.  `_dyld_get_image_header` 将返回当前模块的 Mach-O 头（`mach_header` 或 `mach_header_64`）的加载地址。

5.  `CFRunLoopRun` 将防止应用程序退出。这是理想的，因为我会让你在输出完成后用 LLDB 检查该进程。

构建并运行该程序。你会看到一个模块列表及其加载地址输出到控制台。这些加载地址是该特定模块的 Mach-O 头在内存中的位置。这几乎与在 LLDB 中执行 `image list -b -h` 完全相同！如果你好奇并想查看其中一个值的 Mach-O 头，请复制其中一个值并使用 LLDB 转储内存。

例如，在我的输出中，我看到以下内容：

```
8 CoreFoundation 0x00007fff33cf6000
```

你可以通过暂停执行并在 LLDB 中输入以下内容来查看 `CoreFoundation` 的 Mach-O 头的原始字节：

```
(lldb) x/8wx 0x00007fff33cf6000
```

然后你会看到类似以下的内容：

```
0x7fff33cf6000: 0xfeedfacf 0x01000007 0x00000008 0x00000006
0x7fff33cf6010: 0x00000013 0x00001100 0xc2100085 0x00000000
```

现在你已经有了 `MachOSegments` 程序的基本输出，请将以下代码添加到 `for` 循环的末尾：

```swift
var curLoadCommandIterator = Int(bitPattern: header) +
  MemoryLayout<mach_header_64>.size // 1
for _ in 0..<header.pointee.ncmds {
  let loadCommand =
    UnsafePointer<load_command>(
      bitPattern: curLoadCommandIterator)!.pointee // 2

  if loadCommand.cmd == LC_SEGMENT_64 {
    let segmentCommand =
      UnsafePointer<segment_command_64>(
        bitPattern: curLoadCommandIterator)!.pointee // 3

    print("\t\(segmentCommand.segname)")
  }

  curLoadCommandIterator =
    curLoadCommandIterator + Int(loadCommand.cmdsize) // 4
}
```

这就是 Swift 和 C 互操作性的丑陋之处真正开始显现的地方。再次进行数字分解：

1.  加载命令紧接在 Mach-O 头之后开始，因此将头地址加上 `mach_header_64` 的加载地址大小，以确定加载命令的起始位置。一个好的程序会通过确定 `magic` 值来检查它是否在 32 位模式下运行，但偶尔冒险一下也很有趣……

2.  使用 Swift 的 `UnsafePointer` 将加载命令转换为你之前看到的“通用” `load_command` 结构体。如果此结构体包含正确的 `cmd` 值，你将把此内存地址转换为相应的 `segment_command_64` 结构体。

3.  在这里你知道 `load_command` 结构体实际上应该是一个 `segment_command_64` 结构体，所以我们再次使用 Swift 的 `UnsafePointer` 对象。

4.  在每次循环结束时，我们需要将 `curLoadCommandIterator` 变量增加当前 `loadCommand` 的大小，该大小由其 `cmdsize` 变量决定。

*注意*：当我看到值 `LC_SEGMENT_64` 时，我怎么知道要转换 `segment_command_64` 结构体？在 `mach-o/loader.h` 头文件中，搜索所有对 `LC_SEGMENT_64` 的引用。有定义 `LC_SEGMENT_64` 的声明，然后有 `segment_command_64`，它指出其 `cmd` 是 `LC_SEGMENT_64`。

找到对加载命令的所有引用将为你提供相应的 C `struct`。

构建并运行。




执行后，你会得到一些相当难看的输出，就像下面这个被截断的示例一样。

```
0 MachOPOC 0x0000000100000000
  (95, 95, 80, 65, 71, 69, 90, 69, 82, 79, 0, 0, 0, 0, 0, 0)
  (95, 95, 84, 69, 88, 84, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)
  (95, 95, 68, 65, 84, 65, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)
  (95, 95, 76, 73, 78, 75, 69, 68, 73, 84, 0, 0, 0, 0, 0, 0)
```

这是因为 Swift 在与 C 交互时表现得非常糟糕。`segmentCommand.segname` 被声明为一个由 `Int8` 组成的 Swift 元组。这意味着你需要编写一个辅助函数，将这些值转换为可读的 Swift `String`。

跳转到 `main.swift` 文件的顶部，声明以下函数。

```
func convertIntTupleToString(name : Any) -> String {
  var returnString = ""
  let mirror = Mirror(reflecting: name)
  for child in mirror.children {
    guard let val = child.value as? Int8,
      val != 0 else {
      break
    }
    returnString.append(Character(UnicodeScalar(UInt8(val))))
  }

  return returnString
}
```

使用 `Mirror` 对象，你可以处理任意大小的元组并对其进行迭代。这比硬编码一个包含 16 个 `Int8` 的元组参数要清晰得多。

回到主函数体，将 `print("\t\(segmentCommand.segname)")` 替换为以下代码：

```
let segName = convertIntTupleToString(
  name: segmentCommand.segname)
print("\t\(segName)")
```

构建并运行。

```
0 libBacktraceRecording.dylib 0x0000000100118000
  __TEXT
  __DATA_CONST
  __DATA
  __LINKEDIT
1 libMainThreadChecker.dylib 0x0000000100214000
  __TEXT
  __DATA_CONST
  __DATA
  __LINKEDIT
2 MachOSegments 0x0000000100000000
  __PAGEZERO
  __TEXT
  __DATA_CONST
  __DATA
  __LINKEDIT
...
```

好多了，对吧？现在每个模块都会打印出它包含的段。

你快完成了！最后的障碍是打印出每个段的剩余节。

在你刚刚创建的新打印命令下方，添加以下代码：

```
for j in 0..<segmentCommand.nsects { // 1
  let sectionOffset = curLoadCommandIterator +
    MemoryLayout<segment_command_64>.size // 2
  let offset = MemoryLayout<section_64>.size * Int(j) // 3
  let sectionCommand =
    UnsafePointer<section_64>(
      bitPattern: sectionOffset + offset)!.pointee

  let sectionName =
    convertIntTupleToString(name: sectionCommand.sectname) // 4
  print("\t\t\(sectionName)")
}
```

最后一轮数字解释：

1.  在每个 `struct segment_command_64` 中，都有一个成员指定了紧随其后的 `section_64` 命令的数量。你将使用另一个 `for` 循环来遍历每个段中找到的所有节。

2.  首先，你获取内存中第一个 `struct section_64` 的基地址。

3.  在 `for` 循环的每次迭代中，你从偏移地址开始，然后加上 `struct section_64` 的大小乘以迭代器变量 `j`。如果你将 `sectionOffset + offset` 相加，你将得到要引用的正确 `section_64` 地址。

4.  `struct section_64` 也有一个 `sectname` 变量，它是一个 `Int8` 元组。你将使用之前创建的同一个函数来获取一个漂亮的 Swift 字符串。

代码部分就到此为止。构建并运行。下面包含了一小段你将得到的输出。

```
2 MachOSegments 0x0000000100000000
  __PAGEZERO
  __TEXT
    __text
    __stubs
    __swift5_typeref
    __cstring
    __objc_methname
    __swift5_entry
    __const
    __swift5_builtin
    __swift5_reflstr
    __swift5_fieldmd
    __swift5_types
    __unwind_info
    __eh_frame
  __DATA_CONST
    __got
    __const
    __objc_imageinfo
  __DATA
    __objc_selrefs
    __data
  __LINKEDIT
```

如你所见，只有主可执行文件有 `__PAGEZERO` 段，它包含 0 个节。有很多节包含 `swift5`。在 `__DATA` 段中有一堆与 Objective-C 相关的节，因为在 Apple 平台上，Swift 离不开 Objective-C。

在下一章中，你将更仔细地研究其中一些节，并利用本章学到的知识做一些更有趣的事情。

## 关键点

*   所有 Apple 可执行文件和库都符合 Mach-O 格式。

*   每个编译后的可执行文件的开头都是 Mach-O 头，它提供了关于二进制文件的信息。

*   Mach-O 文件可以包含单一架构或多种架构。包含多种架构的文件被称为 *fat* 文件。

*   当文件加载到内存中时，模块和节的偏移量可能与存储在磁盘上时不同。

## 接下来去哪里？

如果我还没有间接暗示得足够多，那就去看看 `mach-o/loader.h`。我自己读过那个头文件很多次，每次读我仍然能学到新东西。那里有很多内容，所以如果这一章让你感到沮丧，请不要灰心。

用你创建的结构体来操作所有的变量。查看其他加载命令，并将它们与相应的结构体匹配。将这些命令添加到你创建的演示项目中，看看你能从中提取出什么信息。

# 第 18 章：Mach-O 乐趣

希望你没有因为上一章转储原始字节并将其与 `struct` 进行比较而感到太疲惫，因为真正的乐趣来了！

为了巩固不同的 Mach-O 节类型，你将在本章中构建一系列示例。你将从一个“扫描器”开始，它查找加载到进程中的任何不安全的 `http:` 硬编码字符串。之后，你将学习如何欺骗那些愚蠢的、赌博或免费增值游戏，让你永远赢不到战利品。

开始乐趣时间 *喵*。

## Mach-O 复习

为了让你知道对你的期望，你将从上一章的简要复习开始。

*段* 是磁盘和内存中具有相同内存保护属性的分组。一个分组内可以有零个或多个节。

*节* 是在段中找到的子组件。它们为程序执行特定目的。例如，有一个特定的节用于编译代码，另一个不同的节用于硬编码字符串。

节和段由 *加载命令* 决定，这些命令位于可执行文件的开头，紧随 *Mach-O 头* 之后。

你在上一章中看到了一些重要的段，特别是 `__TEXT`、`__DATA` 和 `__LINKEDIT` 段。

## Mach-O 节

本章包含一个名为 `MachOFun` 的 iOS 项目。打开它并四处看看。

这是一个简单的 `UITabBarController` 应用程序，它将本章中你将实现的不同示例分隔开来。

一个标签页展示了一个带有占位符数据的 `UITableViewController`。你将首先构建一个数据源，查找内存中所有硬编码的不安全 HTTP URL，然后将它们显示在 `UITableView` 中，作为一种“公开羞辱”。

另一个标签页显示了一个相当丑陋的老虎机赌博实现，你将利用你的 Mach-O 知识来欺骗系统并总是获胜。

![](img/img79.png)

构建并运行。在任何时候，通过 LLDB 挂起程序并运行以下命令。

```
(lldb) image dump sections MachOFun
```

正如你在上一章所学，这将转储在 `MachOFun` 模块中找到的所有段和相应的节。

搜索 `MachOFun.__TEXT.__text` 节，它存储了 `MachOFun` 应用程序中的可执行代码。

*注意*：我并不是 `image dump sections [modulename]` LLDB 命令的忠实粉丝，因为它会产生大量输出，而且对眼睛不友好。此外，如果你忘记提供模块，LLDB 将默认为加载到进程中的每个模块，这会产生巨大的输出量。但该命令是默认的，不需要额外设置。如果你在视觉上解析节有困难，请使用 Xcode 右下角的 LLDB 控制台过滤器来让你的生活更轻松。只需记住在完成后将其关闭。



在控制台输出中，你会看到类似以下的内容，尽管你的内存地址可能有所不同。

```
 0x00000001 code             [0x00000001006e0240-0x00000001006e8b34)  r-x  0x00004240 0x000088f4 0x80000400 MachOFun.__TEXT.__text
```

分解这个输出：

*   `0x00000001` 是 LLDB 用来标识该节的方式。
*   LLDB 已将内容识别为 `code`。
*   方括号中的地址是该节在内存中的位置。
*   `0x00004240` 是磁盘上的偏移量，而 `0x000088f4` 值是该节在磁盘上的大小。
*   最后，标志位的值为 `0x80000400`，这是 `S_ATTR_SOME_INSTRUCTIONS` 和 `S_ATTR_PURE_INSTRUCTIONS` 进行 OR 运算的结果。我再次将此留给你在 `mach-o/loader.h` 中研究。

*注意*：一个节或段在磁盘上的大小与加载到内存中的大小可能不同。这将由 Mach-O 加载命令决定。例如，`__PAGEZERO` 段在磁盘上占用 0 字节，但在加载到内存时，在 64 位进程中它占用前 2³² 位。你可以通过检查加载命令来验证任何可执行文件（我以 `ls` 为例）：`otool -l $(which ls) | grep "Load command 0" -A11`，其中 `filesize` 变量为 0，而 `vmsize` 变量为 `0x0000000100000000`，即 2³²。

现在你知道如何解析 LLDB 输出了，是时候将注意力转回到 `__TEXT.__text` 节了。

使用 LLDB，选取你能想到的任何方法或函数，并找到它所在的节。我将使用我惯用的默认方法 `-[UIViewController viewDidLoad]`，但你应该选择不同的方法。

```
(lldb) image lookup -n "-[UIViewController viewDidLoad]"
```

你会看到类似以下的输出：

```
1 match found in /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/Library/CoreSimulator/Profiles/Runtimes/iOS.simruntime/Contents/Resources/RuntimeRoot/System/Library/PrivateFrameworks/UIKitCore.framework/UIKitCore:
        Address: UIKitCore[0x0000000000abb3f8] (UIKitCore.__TEXT.__text + 11243624)
        Summary: UIKitCore`-[UIViewController viewDidLoad]
```

方法 `-[UIViewController viewDidLoad]` 位于 `UIKitCore` 中。如前所述，如果你运行的是早于 12 的 iOS 版本，那么此方法将位于 `UIKit` 中。上面的输出给出了 `UIKitCore` 模块的完整路径。磁盘上的偏移量通过 `UIKitCore[0x0000000000abb3f8]` 显示；它包含在 `UIKitCore.__TEXT.__text` 节中，偏移量为 `11243624`。如果你想在输出中显示加载地址，可以向 LLDB 提供 `--verbose` 选项（或仅 `-v`）。

清除屏幕并再次运行 `image dump sections MachOFun` LLDB 命令。这次，搜索 `MachOFun.__TEXT.__cstring` 节。

在我的输出中，我得到了以下内容：

```
0x00000006 data-cstr        [0x0000000109e6a320-0x0000000109e6b658)  r-x  0x0000c320 0x00001338 0x00000002 MachOFun.__TEXT.__cstring
```

这是存储你打印语句、键值编码/观察或源代码中引号之间任何其他内容的 UTF-8 硬编码字符串的地方。使用 LLDB，通过引用大小和起始加载地址来转储此节中的内存。

```
(lldb) memory read -r -fC -c 0x00001338 0x0000000109e6a320
```

这将打印从地址 `0x0000000109e6a320` 开始的内存，将输出格式化为可打印字符（`-fC`），重复该过程 `0x00001338` 次，并强制（`-r`）打印整个计数，因为 LLDB 默认上限为 1024 字节。你会在这里看到许多熟悉的字符串，例如 `"Unexpectedly found nil while unwrapping an Optional value"`。浏览这些字符串，看看你能发现什么。

或者，你可以使用 Xcode 的图形内存查看器，通过 *Debug ▸ Debug Workflow ▸ View Memory* 菜单。然后将 `0x0109e6a320` 粘贴或输入到 *Address* 文本框中。然后在 *Number of Bytes* 下拉菜单中选择一个大于 `0x1338` 的值。你可以使用 LLDB 命令 `p/d 0x1338` 将值转换为十进制。然后只需选择一个大于该值的数字即可。

许多其他节包含用于不同目的的 UTF-8 字符串。例如，`__TEXT.__objc_methname` 节包含你的应用程序直接引用的 Objective-C 方法名称。`__TEXT.__swift4_reflstr` 节包含对 Swift 反射项目的引用。Swift 运行时反射的一个候选对象是对 `IBOutlet` 或 `IBInspectable` 变量的引用。

我强烈建议你自己进一步探索这些节。

## 查找 HTTP 字符串

现在你知道硬编码的 UTF-8 字符串存储在 `__TEXT.__cstring` 模块中，你将利用这一知识搜索进程中的每个模块，看看是否有任何字符串以字符 `"http:"` 开头。

打开 `InsecureNetworkRequestsTableViewController.swift` 并在 `import UIKit` 下添加以下内容：

```
import MachO
```

接下来，导航到 `setupDataSource` 函数。

逻辑已全部设置好以显示来自 `dataSource` 变量的任何命中项，但它目前只包含占位符数据。`dataSource` 变量是 `(module: String, strings: [String])` 的类型别名数组。这意味着对于数组中的每个元素，将有一个模块名称，加上一个包含任何不安全 `"http:"` 字符串的该模块字符串数组。

删除 `setupDataSource` 中的代码并替换为以下内容：

```
for i in 0..<_dyld_image_count() {
    let imagePath = _dyld_get_image_name(i)!
    let name = String(validatingUTF8: imagePath)!
    let basenameString = (name as NSString).lastPathComponent

    var module : InsecureHTTPRequestsData = (basenameString, [])
    var rawDataSize: UInt = 0
    guard let rawData =
      getsectdatafromFramework(basenameString,
                               "__TEXT",
                               "__cstring",
                               &rawDataSize) else {
      continue
    }

    print(
      "__TEXT.__cstring data: \(rawData), \(basenameString)")
}
```

此代码中主要关注点是 `getsectdatafromFramework` API。此函数接受模块名称、包含段的名称以及节的名称，并给出指向内存中该节位置的指针！此外，还有一个名为 `rawDataSize` 的 `inout` 变量，它给出内存中该节的大小。

构建并运行。你会看到每个包含 `__TEXT.__cstring` 节的模块，以及在内存中可以找到它的相应加载地址。

从控制台输出中，你会看到大量输出。我得到了 360 个命中项，包括：

```
__TEXT.cstring data: 0x0000000102bae5e0, libBacktraceRecording.dylib
__TEXT.cstring data: 0x0000000102b82688, libRPAC.dylib
__TEXT.cstring data: 0x0000000102bedf88, libViewDebuggerSupport.dylib
__TEXT.cstring data: 0x0000000102a6a0a0, MachOFun
...
```

暂停应用程序。然后选取你找到的任何地址，并使用 LLDB 查询相关信息。我将选取我进程中 `libViewDebuggerSupport.dylib` 的 `__TEXT.__cstring` 加载地址。一如既往，你的加载地址输出可能有所不同。

获取 `libViewDebuggerSupport.dylib` 的 `__TEXT.__cstring` 加载地址，使用 LLDB 查询其信息：

```
(lldb) image lookup -a 0x0000000102bedf88
```

我得到以下输出：

```
Address: libViewDebuggerSupport.dylib[0x000000000002df88] (libViewDebuggerSupport.dylib.__TEXT.__cstring + 0)
Summary: "numberOfSections"
```



`libViewDebuggerSupport.dylib[0x000000000002df88]` 显示了 `__TEXT.__cstring` 位置在磁盘上的偏移量。请记住，如果可执行文件是包含多个架构切片的胖可执行文件，这可能不是最终的磁盘偏移量。输出的 `Summary` 部分中的 `"numberOfSections"` 可能看起来有点误导性，但请记住，这是硬编码 UTF-8 字符串的存储位置。使用 LLDB，打印出 `libViewDebuggerSupport.dylib.__TEXT.__cstring` 处的第一个字符串，如下所示：

```
(lldb) x/s 0x0000000102bedf88
```

你将得到：

```
0x102bedf88: "numberOfSections"
```

编译到 `libViewDebuggerSupport.dylib` 模块中的第一个硬编码字符串是字符串 `"numberOfSections"`。这是在我的机器上编译版本的 `libViewDebuggerSupport.dylib` 的输出，第一个字符串在其他版本的 `libViewDebuggerSupport.dylib` 中可能不同。

既然你已经找到了 `__TEXT.__cstring` 节的起始地址，现在是时候解析整个内存缓冲区，以搜索任何以 `"http:"` 开头的字符串了。

请记住，这个内存缓冲区是一堆 UTF-8 C 字符串。这意味着你需要解析一个字符串，直到遇到 NULL 字节为止。

打开 `InsecureNetworkRequestsTableViewController.swift`，在 `setupDataSource()` 中，删除你之前添加的 `print` 语句，并替换为以下代码：

```
var index = 0
while index < rawDataSize {
  let cur = rawData.advanced(by: index)
  let length = strlen(cur)
  index = index + length + 1

  guard let str = String(utf8String: cur),
    length > 0 else {
      continue
  }

  if str.hasPrefix("http:") {
    module.strings.append(str)
  }
}

if module.strings.count > 0 {
  dataSource.append(module)
}
```

这段代码将获取指向内存中 `__TEXT.__cstring` 节的 `rawData`。`while` 循环执行多项检查，确保存在一个长度大于 0 的有效 UTF-8 字符串。如果存在，则检查字符串的开头是否包含字符 `"http:"`。如果包含，则将该字符串添加到 `strings` 数组中。最后，如果一个模块有任何包含 `"http:"` 的字符串，则将其添加到 `dataSource` 变量中。

最后，确保你在 `MachOFun` 模块中有一个受控的测试，以确保其正常工作。

在 `viewDidLoad` 中，在 `super.viewDidLoad()` 之后添加以下代码：

```
let _ = "https://www.google.com"
let _ = "http://www.altavista.com"
```

如果一切按预期工作，`https://www.google.com` 字符串将不会显示（因为它以“https”开头），而 `http://www.altavista.com` 字符串将（希望如此？）显示出来。

构建并运行。

![](img/img80.png)

如你所见，不仅在 `MachOFun` 模块中，而且在 `libxml2.2dylib`、`GeoServices`、`CFNetwork` 等模块中，都存在许多不安全的硬编码 URL。

## `__DATA` 段中的节

既然你已经完成了公开不安全 URL 的工作，现在是时候将注意力转移到可写的 `__DATA` 段，并探索一些有趣的节了。

挂起 `MachOFun` 应用程序，并使用 LLDB 查询数据节。执行以下 LLDB 命令：

```
(lldb) image dump sections MachOFun
```

在输出中搜索 `__DATA_CONST.__objc_classlist` 节。在我的进程中，我得到了以下内容…

```
0x00000015 data-ptrs        [0x000000010213c7a8-0x000000010213c7c8)  rw-  0x000107a8 0x00000020 0x10000000 MachOFun.__DATA_CONST__objc_classlist
```

此节存储指向 Objective-C 或 Swift 类的 `Class` 指针。此节是一个 `Class` 指针数组，指向存储在 `__DATA.__objc_data` 中的实际 `Class`。可以将 `__DATA.__objc_data` 节视为打包在一起的 Objective-C 数据缓冲区，就像硬编码的 UTF-8 字符串存储在 `__TEXT.__cstring` 节中一样。

回到 `__DATA_CONST.__objc_classlist` 节，你可以快速确定 `MachOFun` 模块实现了四个类。如何确定？段大小 `0x00000020` 除以 64 位进程中指针的大小（8 字节），得出四个 Objective-C/Swift 类。

使用 LLDB 转储 `__DATA_CONST.__objc_classlist` 节中的原始指针，以证明这是正确的。

```
(lldb) x/4gx 0x0000010dcae8e0
0x10dcae8e0: 0x000000010dcb0580 0x000000010dcb0690
0x10dcae8f0: 0x000000010dcb0758 0x000000010dcb0800
```

然后对于每个指针：

```
(lldb) exp -l objc -O -- 0x000000010dcb0580
MachOFun.CasinoContainerView

(lldb) exp -l objc -O -- 0x000000010dcb0690
MachOFun.CasinoViewController

(lldb) exp -l objc -O -- 0x000000010dcb0758
MachOFun.InsecureNetworkRequestsTableViewController

(lldb) exp -l objc -O -- 0x000000010dcb0800
MachOFun.AppDelegate
```

在 `MachOFun` 内部，有四个 Swift 类，因为模块和句点位于类名之前。

像 `class-dump` ([`stevenygard.com/projects/class-dump/`](http://stevenygard.com/projects/class-dump/)) 这样的工具使用此信息以及许多其他 Mach-O 节来显示 Swift/Objective-C 类。

### `__bss`、`__common` 和 `__const` 节

有时模块需要保持对超出函数调用范围的数据的引用。正如你之前所学，如果你在函数内部声明一个常量，例如 `let v = UIView()`，指针 `v` 存储在栈上，指向堆上分配的内存。但一旦指令指针离开函数，对 `v` 变量的引用就消失了。这就是为什么在 `__DATA` 段中有几个节被设计用于在进程的整个生命周期内存储变量。

当你声明一个*全局变量*（即在任何方法或函数范围之外的变量）时，它通常会被放入 `__DATA.__common` 节中。此节期望在模块之间甚至跨其他模块共享信息。

如果开发者希望一个变量在函数调用之间存活，但又不希望它被任何其他模块访问，甚至不被同一模块中的其他源文件访问，该怎么办？这通常通过将变量存储在 `__DATA.__bss` 节中来实现。C/Objective-C 系列通过变量的 *static* 声明来实现这一点。在 Swift 中，可以通过在 Swift 变量上使用 `private` 声明来实现。

最后，有些全局变量你希望在程序的整个生命周期内保持不变。你可以在 C/Objective-C 中将它们标记为 `const`，以将变量存储在 `__DATA.__const` 节中。从开发者的角度来看，Swift 大多不需要你接触 `__DATA.__const` 节，因为 `let` 关键字和在编译时检查变量的更改。

## 欺骗免费增值游戏

`__DATA` 段不仅存储模块中数据的引用，还提供对外部变量、类、方法和函数的引用，这些引用在模块内未定义。

思考一下为什么会出现这种情况。理论上，如果一个模块可以加载到任何地址，则必须使用一个参考点来指示在调用该代码时从何处开始查找。由于此位置在运行时之前未知，因此此起始参考点*必须*可从调用模块写入。

这适用于外部 C 函数、Swift/Objective-C 类、全局变量等。



`__DATA_CONST.__got` 段是一个相当有趣的段，它存储了对外部函数的引用，这些函数在运行时被调用时才会被延迟解析。为了实现这种复杂的协调机制，`__DATA_CONST.__got` 段存储了一系列函数指针，这些指针指向调用模块中 `__TEXT.__stub_helper` 段内的偏移量。这会引发一系列活动，因为 `dyld` 会解析这个外部函数的位置。我不会深入探讨其中的复杂细节，但你需要知道，默认情况下，外部函数是通过 `__DATA_CONST.__got` 段来引用的，并且如果函数指针没有指向 `__TEXT.__stub_helper` 段中的地址，它们就会被“解析”。整个过程被称为*修复*。

恢复 `MachOFun` 程序的执行，并将应用导航到 Casino 标签页。到达老虎机后，转动几次。

对于你们这些中级到高级的读者，看看你们是否能回忆起生成随机数的 API 或 API 组合。记住你的猜测，然后在下面验证它是否正确。暂停程序并在 LLDB 中输入以下内容：

```
(lldb) exp -l objc -O -- [[NSBundle mainBundle] executablePath]
```

这将给你正在运行的应用程序的完整路径。将完整路径复制到剪贴板，然后在 LLDB 中输入以下内容，将 `${APP_PATH}` 替换为你复制的路径：

```
(lldb) platform shell dyld_info -fixups ${APP_PATH}
```

你正在运行终端命令 `dyld_info`，搜索 `MachOFun` 可执行文件中所有 `dyld` 需要绑定的符号。

现在使用过滤器、查找功能或直接滚动输出，找到你认为最可能是随机数生成器函数的条目。

你猜对函数了吗？我找到了：

```
__DATA_CONST __got            0x1000102D0              bind  libSystem.B.dylib/_arc4random_uniform
```

这意味着 `arc4random_uniform` 在 `MachOFun` 代码的某处被调用。这个函数将生成一个范围由第一个参数指定的随机数。

这个 `0x1000102D0` 值是内存中计算出的偏移量，不包含 ASLR 滑动值。这个 `0x1000102D0` 值包含了 `__PAGEZERO` 偏移量（由 `0x100000000` 给出）以及磁盘上实际的*真实*偏移量 `0x102D0`。

你如何将这个 `0x1000102D0` 值转换为内存地址？你可以使用 `_dyld_get_image_vmaddr_slide` API 来获取地址滑动值！还记得本章前面在查找 `__cstring` 段时打印所有 `_dyld_get_image_name(i)` 的时候吗？

在 LLDB 中，输入以下内容，将 `3` 替换为与 `MachOFun` 镜像匹配的索引：

```
(lldb) po (char *)_dyld_get_image_name(3)
```

这是为了确保你引用的是模块中的正确索引。确保输出引用的是 `MachOFun` 可执行文件。

```
/Users/virtualadmin/Library/Developer/CoreSimulator/Devices/53BD59A2-6863-444C-8B4A-6C2E8159D81F/data/Containers/Bundle/Application/D62A2699-1881-4BC5-BD11-ACAD2479D057/MachOFun.app/MachOFun
```

之后，使用 LLDB 和相同的索引号，调用 `_dyld_get_image_vmaddr_slide` API，并将其加到你从 `objdump` 命令获取的值上：

```
(lldb) p/x (intptr_t)_dyld_get_image_vmaddr_slide(3) + 0x1000102D0
```

对我来说，我得到的值是 `0x00000001005ec2d0`。这个值是 `arc4random_uniform` 外部存根引用在*内存中*位置的已解析加载地址。使用 LLDB 解引用这个地址的值并检查它：

```
(lldb) x/gx 0x00000001005ec2d0
```

这将产生类似以下的内容：

```
0x1005ec2d0: 0x00000001800d8bc4
```

查询这个新地址，看看它解析成了什么：

```
(lldb) image lookup -a 0x00000001800d8bc4
```

然后，你会惊讶地发现，你得到了 `arc4random_uniform` 的内存地址：

```
Address: libsystem_c.dylib[0x0000000000023bc4] (libsystem_c.dylib.__TEXT.__text + 141016)
Summary: libsystem_c.dylib`arc4random_uniform
```

这意味着 `arc4random_uniform` 函数已经被解析了，因为 `__DATA_CONST.__got` 中的函数指针指向的是 `arc4random_uniform`，而不是 `__TEXT.__stub_helper` 段中的偏移量。

见鬼，你甚至不打算在 `arc4random_uniform` 上设置断点，因为你非常确信这个老虎机正在调用 `arc4random_uniform` 来生成随机数。你将直接修改内存中的指针，看看会发生什么！

在 LLDB 中，创建一个始终返回值 5 的全局函数。

```
(lldb) exp -l objc -p -- int lolzfunc()  { return 5; }
```

这个不寻常的 `-p` 选项表示在任何栈帧之外执行此代码。这是必要的，因为你不能在其他 C 代码内部声明函数。这意味着有一个名为 `lolzfunc` 的全局函数漂浮在内存中的某处。

通过 LLDB 获取 `lolzfunc` 的地址：

```
(lldb) p/x lolzfunc
(int (*)()) $0 = 0x00000001018209b0
```

攻击计划现在应该很清楚了。你将把 `arc4random_uniform` 外部存根的指针更改为新创建的函数 `lolzfunc` 的地址。

在 LLDB 中，输入以下内容：

```
(lldb) memory write -s8 0x00000001005ec2d0 0x00000001018209b0
```

第一个指针是你之前找到的 `arc4random_uniform` 的原始地址。第二个指针是新的 `lolzfunc` 地址。

这告诉 LLDB 在位置 `0x00000001005ec2d0` 写入 8 个字节（`-s8`），值为 `0x00000001018209b0`。

你刚刚遵循了一套非常复杂的指令。回顾一下步骤：

1.  使用 `ex -l objc -O -- [[NSBundle mainBundle] executablePath]` 获取正在运行的可执行文件的路径。

2.  使用 `platform shell dyld_info -fixups <the_path_from_step_1>` 转储所有需要修复的符号。

3.  找到 `_arc4random_uniform` 的条目并复制内存地址。

4.  使用 `(char *)_dyld_get_image_name(<index>)` 确定主可执行文件的索引。

5.  使用 `p/x (intptr_t)_dyld_get_image_vmaddr_slide(<the_index_from_step_4>) + <the_memory_address_from_step_3>` 获取已解析的地址。

6.  使用 `exp -l objc -p -- int lolzfunc() { return 5; }` 创建作弊函数。

7.  使用 `p/x lolzfunc` 获取作弊函数的地址。

8.  使用 `memory write -s8 <resolved_address_from_step_5> <memory_address_from_step_7>` 插入作弊函数。

恢复应用程序，然后再次转动游戏，看看会发生什么。

![](img/img81.png)

你赢了……每次都赢……这概率有多大？太疯狂了，对吧？

### Objective-C 方法交换 vs 函数插桩

与 Objective-C 方法交换不同，延迟指针加载是*按模块*发生的。这意味着你刚刚执行的技巧只在 `MachOFun` 模块调用 `arc4random_uniform` 时有效。如果，比如说，`CFNetwork` 调用 `arc4random_uniform`，它就不会起作用。

回到 MachOFun 应用，你看到那个“Print a random number to console”按钮了吗？

![](img/img82.png)

那段代码解析为一个 `IBAction` 方法，该方法调用 `SomeClassInAFramework.printARandomNumber()`。该代码在一个名为 *AFramework* 的不同框架中实现。在静态 `printARandomNumber()` 函数内部，调用了 `arc4random_uniform`。

按几次按钮，观察 `arc4random_uniform` 如何正常工作。这意味着如果你想交换所有的 `arc4random_uniform` 存根，你必须遍历每个模块，找到内存中的 `arc4random_uniform` 位置存根，并将其替换为新函数的地址。

在你自己的时间里，你可能想探索 `dyld` 中的一个宏 `DYLD_INTERPOSE`，或者 Facebook 的 Fishhook ([`github.com/facebook/fishhook`](https://github.com/facebook/fishhook))。它将允许你向 Mach-O 文件添加一个新的 `DATA__interpose` 段，以交换 dyld 符号，并为你的整个可执行文件执行你刚刚为 `arc4random` 的一个实例所做的操作。

## 关键点



*   使用 `image dump sections` 查找模块的所有段和节。

*   `TEXT.__cstring` 保存可执行文件中硬编码的 UTF-8 字符串。你认为其他字符串存储在哪里？

*   探索 `__DATA` 节，查找指向其他模块的链接以及符号名称和元数据。

*   终端应用程序 `nm`、`otool` 和 `dyld_info` 可以帮助你发现应用程序中的符号。

## 接下来该学什么？

天哪！关于 Mach-O，你还有太多东西要学，但目前的旅程就到此为止了。

*   查看 Jonathan Levin 关于 Mach-O 的著作（[`newosxbook.com/articles/DYLD.html`](http://newosxbook.com/articles/DYLD.html)）。

*   我甚至还没有开始介绍 `__LINKEDIT` 段的复杂性和强大功能。一个出奇好的参考资料是 Facebook 的 Fishhook（[`github.com/facebook/fishhook`](https://github.com/facebook/fishhook)），这是一个用于修改外部存根的运行时库，可以在这里找到。你将在后面的章节中简要了解 `__LINKEDIT` 的符号表，但还有很多信息可以在其他地方学到。

# 第 19 章：代码签名

啊，代码签名：iOS 开发者的克星。代码签名很少是每个 iOS 开发者的首要议程，但深入了解代码签名的工作原理对于解决问题以及确立你在开发团队中的关键地位非常有用。没有什么比一个能够重新签名过时的 Swift 2.2 iOS 应用程序的开发者更“值得加薪”的了，而不是在时间紧迫的情况下修复可能成千上万的 Swift 编译器错误。

本章将通过让你剖析开源的 iOS Wordpress v10.9 应用程序（[`github.com/wordpress-mobile/WordPress-iOS/releases/tag/10.9`](https://github.com/wordpress-mobile/WordPress-iOS/releases/tag/10.9)）来为你提供代码签名工作原理的基本概述。

![](img/img83.png)

你将探索应用程序在发送到 App Store Connect 之前的代码签名阶段。此外，你将重新签名 Wordpress 应用程序，以便它可以在你自己的 iOS 设备上运行！

## 准备工作

为了完成本章的所有内容，你需要一些物品。首先，你需要一个合适的 *iOS Apple 开发者账户* 来生成配置描述文件。你还需要一个物理 iOS 设备来安装 `Wordpress` iOS 应用程序。

## 术语

要真正理解代码签名的工作原理，你需要理解三个关键组件：*公钥/私钥*、*权利* 和 *配置描述文件*。你将从广度优先的角度开始，然后深入探讨每个组件的深度优先视角。

*公钥/私钥* 用于签署你的应用程序。这是你的数字签名，Apple 知道它，并且 Apple 通过它来验证你就是你。私钥用于对应用程序及其功能（或 *权利*）进行加密签名。权利实际上只是嵌入在你应用程序中的一个 XML 字符串，它说明了应用程序可以做什么，不能做什么。

权利的分组、批准设备的列表以及用于验证代码签名的公钥都打包在你应用程序中的 *配置描述文件* 中。所有信息都通过你的私钥创建的签名来强制执行，并且可以通过你的公钥进行验证。

这需要消化很多信息，而且从这里开始会变得更加混乱。所以让我们分别研究配置文件的每个组件。

## 公钥/私钥

这可能是学习代码签名过程中最难理解的部分，因为公钥/私钥引入了密码学，这很快就会变成一个关于知识、格式、格式化和陷阱的兔子洞。

简单来说，有两种不同类型的密码学：*对称密码学* 和 *非对称密码学*。

对称密码学是一种只包含一个密钥的密码学。如果 A 试图向 B 发送一条秘密消息，他们双方都必须知道那个共享的秘密才能加密和解密消息。

在非对称密码学中，有两个密钥：一个公钥（每个人都可以知道）和一个私钥（只有你自己知道）。A 和 B 都有自己独特的私钥和自己独特的公钥。这样，他们可以在不知道对方私钥的情况下共享信息。这超出了本章的范围，但如果这是新知识，你应该在业余时间自己学习更多关于这个概念的内容。

如果你还记得设置 Apple 开发者账户时，你经历了 *从证书颁发机构请求证书* 的过程。你创建了一个公钥/私钥对，将公钥（通过 `.csr` 文件）发送到 Apple 服务器。这个过程的最终结果创建了一个由 Apple 签名的签名，这是 Apple 唯一识别你的方式。这意味着 Apple——以及延伸的你——使用非对称密码学来分发应用程序。

你可以使用以下终端命令查看用于签署应用程序的公钥/私钥对的名称或 *身份*：

```
security find-identity -p codesigning -v
```

此命令查询 macOS 系统钥匙串，查找包含私钥（`-v`）且类型可以进行代码签名（`-p codesigning`）的有效身份。

此输出将显示有效的身份，这些身份可以生成代码签名的应用程序。如果你查找包含“Apple Development”短语的身份，很可能此身份可用于在你的设备上签署 iOS 应用程序。

例如，我得到了以下包含“Apple Development”术语的身份输出：

```
4) 61940D752C3E5CDD3C20FFE498B86E5B78D0078F "Apple Development: walter@tyreeapps.com (78L6PC9H2P)"
```

如果你得到了类似的结果，你的计算机已正确设置，可以在你的 macOS 机器上签署有效的 iOS 应用程序。

你可以在 GUI 等效程序 *钥匙串访问* 中查看此身份。打开钥匙串访问，导航到 *我的证书*，然后通过省略引号来搜索你的等效字符串。

![](img/img84.png)

请注意，你有一个公钥或 *证书*，以及下面的 *私钥*。证书可以重新创建，但私钥比黄金更珍贵。永远，永远不要删除私钥！如果你删除了，你就放弃了证明你是你的证据，你需要通过 Apple 重新创建一个新的身份。

让我重新审视一下你可能在上面段落中错过的一点。从这个意义上说，证书只是 *公钥*。因此，如果你使用钥匙串访问导出你的身份，并且你想将其格式化为 *.cer*（证书）格式，你将只导出公钥。如果你想同时导出私钥，你必须使用 PKCS12 格式（*.p12*）来正确导出完整的身份，包括私钥和所有内容。

如果你想导出身份以便其他开发者可以，比如说，使用匹配的分发（即 App Store）身份生成构建，这一点很重要。但要小心：拥有私钥的人可以假定该公司的完整身份，至少从 Apple 的角度来看是这样！

回到终端等效命令，你可以使用以下命令导出公共证书：

```
security find-certificate -c "Apple Development: walter@tyreeapps.com (78L6PC9H2P)" -p
```

这将输出 *Apple Development: walter@tyreeapps.com (78L6PC9H2P)* 的公共 x509 证书到 `stdout`，并以 *PEM* 格式格式化。有两种显示证书的方式：DER 和 PEM。PEM 可以被终端读取（因为它是 base64 编码的），而 DER，用非常专业的编码术语来说，会产生乱码并使终端发出很多哔哔声。

重复上面的命令，并将输出写入 `/tmp/public_cert.cer`。请务必将身份替换为你自己的身份：



```
security find-certificate  -c "Apple Development: walter@tyreeapps.com (78L6PC9H2P)"  -p > /tmp/public_cert.cer
```

使用终端命令 `cat` 查看这个新创建的文件：

```
cat /tmp/public_cert.cer
```

你会看到类似以下的内容：

```
-----BEGIN CERTIFICATE-----
MIIFnDCCBISgAwIBAgIIFMKm2AG4HekwDQYJKoZIhvcNAQELBQAwgZYxCzAJBgNV
BAYTAlVTMRMwEQYDVQQKDApBcHBsZSBJbmMuMSwwKgYDVQQLDCNBcHBsZSBXb3Js
ZHdpZGUgRGV2ZWxvcGVyIFJlbGF0aW9uczFEMEIGA1UEAww7QXBwbGUgV29ybGR3
...
```

这就是如何判断该证书是 PEM 格式的方法。终端不会出错，并且包含了头部 `-----BEGIN CERTIFICATE-----`。如果证书是 DER 格式，则不会出现这种情况。

接下来，你可以使用 `openssl` 终端命令来查询你的公钥 x509 证书：

```
openssl x509 -in /tmp/public_cert.cer -inform PEM -text -noout
```

是的，这里有很多参数！

*   `x509` 选项表示 `openssl` 命令应能处理 `x509` 证书。

*   你通过 `-in` 指定 `public_cert.cer` 的路径，并指定解码格式为 PEM (`-inform PEM`)。

*   你通过 `-noout` 参数指定不输出证书本身。

*   但相反，你希望通过 `-text` 选项以（某种程度上）可读的“文本”格式查看证书信息。

关于此公钥证书的信息将显示在终端中。

请记住这个 `openssl` 命令，因为当你阅读关于配置描述文件（provisioning profiles）的内容时，会再次遇到 x509 证书的概念，这些配置描述文件内部嵌入了这些公钥证书。

## 权限

（几乎）每个编译后的应用程序都嵌入了一组*权限*：同样，这是一个嵌入在应用程序中的 XML 字符串，说明了应用能做什么和不能做什么。其他程序会检查权限（或权限缺失）并相应地授予或拒绝请求。可以将其想象为 Xcode 中的*功能*部分。

![](img/img85.png)

许多权限检查是由其他守护进程执行的，它们会检查你程序的权限。例如，*App Groups*、*iCloud Services*、*Push Notifications*、*Associated Domains* 都会修改你应用的权限。Xcode 中显示的这些功能只是 Apple 平台上权限的一小部分，因为大部分权限是 Apple 私有的，并通过代码签名强制执行。

感谢 Jonathan Levin 的权限数据库（[`newosxbook.com/ent.jl`](http://newosxbook.com/ent.jl)），你可以看到在实际应用中发现的完整权限列表。

可能最重要的权限，至少在本书中，是 *get-task-allow* 权限，它存在于所有使用开发者证书编译的软件中。这允许相关程序被附加到调试器。

在 macOS 上，你可以通过禁用 SIP 来绕过缺少此权限的问题，适用于任何在此键值上没有设置为 `true` 的应用程序。在 iOS 上，如果你试图调试一个没有此权限的应用程序，除非通过越狱禁用了代码验证，否则你将无法成功。

你可以通过 `codesign` 终端命令查看应用程序的权限。

查找 macOS *Finder* 应用程序的权限：

```
codesign -d --entitlements :- /System/Library/CoreServices/Finder.app/Contents/MacOS/Finder
```

`-d` 选项表示显示命令中紧随其后的选项，即 `--entitlements`。你还会看到那个看起来奇怪的 `:-`，它做了两件事：

*   `-` 表示输出到 `stdout`（标准输出）。

*   `:` 表示省略 blob 头部和长度。

就像在 Mach-O 中一样，代码签名信息存储在一个魔数头部之后，紧接着是一个长度。"`:`" 表示从输出中剥离此头部信息，*仅*显示实际的权限 XML 字符串。

## 配置描述文件

最后，轮到讨论配置描述文件了。一个配置描述文件包括公钥 x509 证书、已批准设备列表以及所有嵌入到一个文件中的权限。

配置描述文件的默认位置在这里：

```
~/Library/MobileDevice/Provisioning Profiles/
```

不幸的是，配置描述文件是按其 UUID 命名的，而不是按你（或 Xcode）为它们起的名字命名。这使得你在目录中执行 `ls` 命令时，看到的文件列表乍一看缺乏上下文信息。

```
ls ~/Library/MobileDevice/Provisioning\ Profiles/
```

幸运的是，你可以再次使用 `security` 命令来转储原始信息。选择一个你的 `.mobileprovision` 文件并执行 `security` 命令，如下所示：

```
PP_FILE=$(ls ~/Library/MobileDevice/Provisioning\ Profiles/*mobileprovision | head -1)
security cms -D -i "$PP_FILE"
```

第一条命令获取一个配置描述文件并将其赋值给 `PP_FILE` 变量。

`PP_FILE` 变量被传递给 `security` 命令，该命令解码（`-D`）配置描述文件的加密消息语法（`cms`）格式，并通过 `-i` 选项指定输入路径。

输出将是 plist XML 格式。由于你开发的应用程序性质、指定的权限、使用的设备和代码签名以及生成配置描述文件时使用的环境（即开发/分发）不同，你的内容将与我的*非常*不同。

我将讨论我的一个配置描述文件的输出，作为帮助你探索自己文件的指南。如果你想逐字跟随，确切的配置描述文件包含在本章的资源目录中。其文件名以 `6da7f785` 开头。

从输出中，以下是一些要点：

*   `AppIDName` 包含值 `XC com razeware woot`。这是与此配置描述文件关联的应用程序 ID 的名称，可以在你的开发者门户（[`developer.apple.com/account/resources/identifiers/list`](https://developer.apple.com/account/resources/identifiers/list)）中找到。

*   `Entitlements`，毫不意外，包含了应用在此签名下能做什么和不能做什么的权限。这通常是 Xcode 生成的配置描述文件出现问题的原因，因为 Xcode 需要更新 App ID 配置（这本质上就是权限），然后生成具有正确值的新配置描述文件。

*   `IsXcodeManaged` 是一个布尔值，指示 Xcode 是否管理此配置描述文件。整个代码签名过程给许多开发者带来了头痛，因此 Apple 正试图在其端完成更多工作，包括使用你的分发证书签署应用程序。这是一把双刃剑，因为让 Xcode 为你管理更容易，但如果 Xcode 做了你意想不到的事情，底层错误可能更难追踪。

*   `Name` 包含值 `DS Twitter PP`，这是 Apple 在开发者门户（[`developer.apple.com/account/resources/profiles/list`](https://developer.apple.com/account/resources/profiles/list)）上显示的用于标识配置描述文件的名称。

*   `ProvisionedDevices` 包含一个数组，列出了此配置描述文件可以安装的已批准设备，由设备的 UDID 给出。

*   `DeveloperCertificates` 是一个数组，包含 base64 编码的 `x509` 证书。这将包含之前通过 `security find-certificate` 命令提取的相同公钥证书。在代码签名应用程序时，这些证书也会被编码到实际的可执行文件本身中。我的配置描述文件包含两个名称完全相同的不同证书，一个证书在 2019 年过期，另一个在 2018 年过期。

呼！理论部分很多，但现在你可以继续进行一些实际的代码签名工作了。

## 探索 WordPress 应用



就像你在 iOS 设备上典型的调试工作流程一样，在将应用提交到 Apple App Store Connect 主站之前，你必须使用配置文件来编译应用。这个配置文件包含在每个*上架前*的 `.app` 文件中，文件名为 *embedded.mobileprovision*。正是这个配置文件告诉 iOS 该应用是有效的，并且来自你。

前往本章的资源目录。然后打开 *Pre App Store* 目录中的 *WordPress.app* 容器。如果你使用的是 Finder，可以通过右键点击它并选择 *显示包内容* 来打开容器。

现在回到你的终端窗口。为了本教程的目的，将一个终端变量 *`WORDPRESS`* 赋值为 WordPress.app 的完整路径，如下所示：

```
WORDPRESS="/full/path/to/WordPress.app/"
```

### 配置文件

在 WordPress 应用程序内部找到 *embedded.mobileprovision* 配置文件，并对其使用 *security* 命令。

```
security cms -D -i "$WORDPRESS/embedded.mobileprovision"
```

在这个特定的配置文件中，你可以看到以下内容：

*   Apple 已将团队标识符 *3TMU3BH3NK* 授予了 *Automattic, Inc.* 公司。

*   由于权利字典中存在 *com.apple.developer.icloud** 键，WordPress 应用使用了 iCloud 服务。它似乎还使用了某些扩展，例如“App Groups”。

*   *get-task-allow* 为 `false`，这意味着无法附加调试器，因为此应用是使用分发签名身份签名的。

从 *DeveloperCertificates* 键中复制 base64 编码的数据。它应该以 `MIIFozCCBIu...` 开头，如果有尾随的等号，请确保一并复制。

通过终端，将此值赋给名为 *CERT_DATA* 的变量：

```
CERT_DATA=MIIFozCCBIu...
```

变量 `CERT_DATA` 现在包含了用于签署应用程序的 base64 编码的 x509 证书。

现在，解码此 base64 数据并将其通过管道输出到 */tmp/wordpress_cert.cer*：

```
echo "$CERT_DATA" | base64 -D > /tmp/wordpress_cert.cer
```

你现在在 */tmp/wordpress_cert.cer* 处拥有了 DER 格式的 WordPress 证书。现在你可以执行以下 `openssl` 命令：

```
openssl x509 -in /tmp/wordpress_cert.cer -inform DER -text -noout
```

你将看到以下输出：

```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: 786948871528664923 (0xaebcdd447dc4f5b)
    Signature Algorithm: sha256WithRSAEncryption
        Issuer: C=US, O=Apple Inc., OU=Apple Worldwide Developer Relations, CN=Apple Worldwide Developer Relations Certification Authority
        Validity
            Not Before: Jan 17 13:26:41 2018 GMT
            Not After : Jan 17 13:26:41 2019 GMT
        Subject: UID=PZYM8XX95Q, CN=iPhone Distribution: Automattic, Inc. (PZYM8XX95Q), OU=PZYM8XX95Q, O=Automattic, Inc., C=US
... truncated ...
```

这意味着在“Automattic, Inc”工作的人在其钥匙串中拥有一个名为“iPhone Distribution: Automattic, Inc. (PZYM8XX95Q)”的身份，该身份用于签署此应用程序。

### 嵌入式可执行文件

如果应用程序包含扩展（即分享扩展、今日小组件或其他），则在 *./Plugins* 目录中会有更多已签名的打包包，这些包包含它们自己的应用程序标识符和 *embedded.mobileprovision* 配置文件。

这些为应用程序提供了应用程序之外的额外功能。

你可以利用相同的 `security` 命令，在深入探索 `./Plugins` 目录中的容器时，分别检查每个 *embedded.mobileprovision* 文件，从而自行验证这一点。

### _CodeSignature 目录

在真实的 iOS 应用程序包中（但在模拟器中没有）包含一个名为 *_CodeSignature* 的文件夹，其中包含一个名为 *CodeResources* 的文件。这是一个 XML plist 文件，它是此目录中每个非可执行文件的校验和。

例如，如果你执行：

```
cat "$WORDPRESS/_CodeSignature/CodeResources"  | head -10
```

你会看到文件 *AboutViewController.nib* 有一个值为 *rSZAWMReahogETtlwDpstztW6Ug=* 的校验和。

这可以通过 `openssl` 自行计算：

```
openssl sha1 -binary "$WORDPRESS/AboutViewController.nib"  | base64
```

这将产生匹配的 `rSZAWMReahogETtlwDpstztW6Ug=` 值。

Apple 已开始从 SHA-1 校验和过渡到 SHA-256，Xcode 10 为 iOS 应用程序生成两种算法的校验和。

这个 `CodeResources` 文件本身也有一个校验和，该文件嵌入在实际的 WordPress 应用程序中！这意味着如果用户修改了任何文件，甚至在 .app 目录中添加了一个目录而没有重新签署 WordPress 应用程序，iOS 应用程序将无法在用户的手机上安装。

## 重新签署 WordPress 应用程序

是时候体验一些代码签名的乐趣了！

你现在将通过使用你的 Apple 签名重新签署应用程序，将 WordPress 应用程序安装到你的 iOS 设备上。

从高层次的角度来看，你需要执行以下操作：

1.  将有效的配置文件复制到 WordPress `.app` 目录中的 *embedded.mobileprovision*。

2.  将 `Info.plist` 键 *CFBundleIdentifier* 更改为新配置文件中提供的新应用程序标识符。

3.  通过嵌入式配置文件中包含的身份（该身份也包含在配置文件中）以及适当的权限，重新签署 WordPress 应用程序。

你可以在 `~/Library/MobileDevice/Provisioning Profiles/` 搜索有效的配置文件，或者你可以从开发者门户 ([`developer.apple.com/`](https://developer.apple.com/)) 下载有效的配置文件。

如果你拥有符合上述要求的有效配置文件，你可以跳过下一步。你可以通过运行与上面讨论的相同 `security cms` 命令来确定你是否拥有有效的配置文件。

如果你没有包含你的设备且未过期的有效配置文件，你需要在 Apple 开发者门户中创建一个新的配置文件。

### （可选）生成有效的配置文件

如果你没有满足上述要求（UDID，未过期）的配置文件，你需要前往开发者门户 ([`developer.apple.com/`](https://developer.apple.com/)) 并创建一个新的配置文件。

尽管 Apple 会不时更改此网站的 UI/UX，但请前往最接近 *Identifiers* 的等效位置。到达那里后，使用 *+* 按钮创建一个新的 ID，选择 *App ID* 并按照步骤操作。

![](img/img86.png)

如果你有多个 App ID 前缀（像我一样），你可能会感到困惑。

要解决这个问题，请记住一切都源于你的签名身份。你可以从之前执行的命令中自行查询此信息。

假设你有一个有效的 `signing identity`，你可以使用以下终端查询：

```
security find-certificate -c "Apple Development: walter@tyreeapps.com (78L6PC9H2P)" -p > /tmp/public_cert.PEM
```

这会从身份中提取公共证书。现在你可以使用 `openssl` 搜索存储在 x509 证书的 *Organizational Unit*（缩写为 *OU*）中的 App ID 前缀。

```
openssl x509 -in /tmp/public_cert.PEM -inform pem -noout -text | grep OU=
```

我得到了以下输出：

```
Issuer: C=US, O=Apple Inc., OU=Apple Worldwide Developer Relations, CN=Apple Worldwide Developer Relations Certification Authority

Subject: UID=V969KV7V2B, CN=Apple Development: walter@tyreeapps.com (78L6PC9H2P), OU=K75NL9T9H7, O=Derek Selander, C=US
```

在我的例子中，我想使用的签名身份具有 App 前缀 *K75NL9T9H7*，所以我将在 Apple 开发者门户中选择它。

在开发者门户中创建新的 App ID 后，前往 *Profiles* 部分。点击 *+* 添加新的配置文件。



选择 *iOS App Development*，然后点击 *Continue*。

![](img/img87.png)

在下一页，选择你刚刚创建的 App ID，然后再次点击 *Continue*。

![](img/img88.png)

选择所有可用于签署 iOS 应用程序的有效 iOS 证书。

![](img/img89.png)

最后，选择你希望安装此描述文件的所有设备。

![](img/img90.png)

为描述文件指定一个有效的名称。

一个通用建议：如果你在一个 iOS 开发团队中工作，并且正在生成一个分发描述文件，我会建议在名称中加入你的姓名首字母和日期。这样，如果出现问题或描述文件即将过期，人们就知道该找谁了。

![](img/img91.png)

完成后，下载你新创建的描述文件。请务必将它保存在一个你能记住的位置，因为你稍后会用到它。

![](img/img92.png)

### 复制描述文件

此时，你应该已经拥有一个有效的描述文件，你将用它来重新签署 WordPress 应用程序，无论是通过创建新的描述文件还是使用现有的描述文件。将 `PP_PATH` 终端变量赋值为你期望用于此实验的描述文件的完整路径。

你的路径会与我的不同：

```
PP_PATH=~/Downloads/Code_Signing_Example_ProvisProfile_92618.mobileprovision
```

将 `PP_PATH` 处的描述文件复制到 WordPress 应用程序中的 `embedded.mobileprovision` 文件。

在终端中，执行：

```
cp "$PP_PATH" "$WORDPRESS/embedded.mobileprovision"
```

### 删除插件

WordPress 应用程序在 `./Plugins` 目录下的主应用中嵌入了几个扩展应用。每个扩展都包含一个具有唯一应用程序标识符的唯一描述文件。你可以为每个扩展使用唯一的描述文件进行签名，但这对于本演示来说会变得过于复杂。

相反，你将禁用部分 WordPress 功能，不使用这些扩展。删除 WordPress 应用程序的整个 `Plugins` 目录。

因此，新的、重新签署的应用程序将不具备 iOS 今日扩展功能，但这对于本演示来说是可以接受的。

### 修改 Info.plist

我希望你已经记住了描述文件的 App ID 名称！你需要将其插入到 `Info.plist` 的 `CFBundleIdentifier` 键中。如果你不记得了，可以从描述文件中查询。

以下是获取该信息的方法：

```
security cms -D -i "$PP_PATH" | grep application-identifier -A1
```

这给了我需要插入到 `Info.plist` 中的应用程序标识符。

```
<key>application-identifier</key>
<string>H4U46V6494.com.selander.code-signing</string>
```

对我来说，我的应用程序标识符是 `H4U46V6494.com.selander.code-signing`。

当你有了你的应用程序标识符后，将其替换到 WordPress 的 `Info.plist` 中 `CFBundleIdentifier` 键的值。

```
plutil -replace CFBundleIdentifier -string H4U46V6494.com.selander.code-signing "$WORDPRESS/Info.plist"
```

同时，更改显示名称以进一步强调这实际上是一个你可以完全按需调整的东西。更改 WordPress 的视觉显示名称：

```
plutil -replace CFBundleDisplayName -string "Woot" "$WORDPRESS/Info.plist"
```

这将把视觉显示名称从 WordPress 更改为 Woot，前提是你能将应用程序安装到你的 iOS 设备上。

### 提取权限

你快完成了！

你的下一个任务是使用描述文件中找到的有效权限重新签署应用程序。由于权限在描述文件中是以字典形式嵌入的，而不是 XML，因此可能更容易先从主可执行文件中提取权限，然后用描述文件中找到的新权限修补该文件。

将权限提取到 `/tmp/ent.xml`：

```
codesign -d --entitlements :/tmp/ent.xml "$WORDPRESS/WordPress"
```

*注意*：上面的命令是*追加*到文件——它不会覆盖文件。如果你多次执行此命令，你将得到一个格式不正确的文件，因为 `/tmp/ent.xml` 中会有多个权限。如果你多次执行此命令，请确保在再次执行前 `rm` 删除该文件。

使用 `cat` 验证权限是否有效：

```
cat /tmp/ent.xml
```

如果权限有效，你可以从当前描述文件中提取权限并放入这个新文件。

首先，将描述文件 XML 写入名为 `/tmp/scratch` 的文件：

```
security cms -D -i "$PP_PATH" > /tmp/scratch
```

现在使用 `xpath` 终端命令仅将权限信息提取到剪贴板。

顺便说一下，在将其通过管道传输到剪贴板（使用 `pbcopy`）之前，你应该先试用一下这个命令，以便理解它获取的内容。只需移除 `| pbcopy` 部分即可检查你实际提取的值。

```
xpath -e '//*[text() = "Entitlements"]/following-sibling::dict' /tmp/scratch | pbcopy
```

你现在剪贴板中有了有效的权限。打开 `/tmp/ent.xml`，移除外层 `<dict>` 的内容，并用你剪贴板中的内容替换。

你最终的 `/tmp/ent.xml` 文件应类似于以下权限：

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>keychain-access-groups</key>
    <array>
        <string>H4U46V6494.*</string>       
    </array>
    <key>get-task-allow</key>
    <true />
    <key>application-identifier</key>
    <string>H4U46V6494.com.selander.code-signing</string>
    <key>com.apple.developer.team-identifier</key>
    <string>H4U46V6494</string>
</dict>
</plist>
```

此文件也包含在章节目录中，以防你想从那里开始。

*注意*：最近，Apple 改变了布尔值在 XML 文件中的渲染方式。`<true />` 在某些版本的 macOS 上无法解析。你可以手动移除空格使其变为 `<true/>`，或者在遇到 `AMFIUnserializeXML: syntax error` 错误时执行此命令：`plutil -convert xml1 /tmp/ent.xml`。

### 最后，签署 WordPress 应用程序

你现在已经完成了所有设置。你有一个有效的签名身份；你有一个有效的描述文件嵌入在 WordPress 应用程序的 `embedded.mobileprovision` 中；你已经移除了 `Plugins` 目录；并且你在 `/tmp/ent.xml` 中有了新描述文件的权限。

你现在可以用你的签名身份签署应用程序了！

在执行此操作之前，请对 WordPress 应用程序进行备份复制，因为这部分很容易搞砸，而且一旦搞砸，撤销操作会很棘手。

*注意*：`codesign` 工具希望使用证书的“通用名称”，如果你有重复项，它会静默失败。大多数人没有重复项，所以这不是问题，并且随着你多年来续订和更新证书，你不必担心更新任何 `codesign` 参数。如果你有重复的名称，`codesign` 可以使用指纹工作。在本章开头，当你执行 `security find-identity` 命令时，通用名称之前的那个长字符串就是 SHA-1 指纹。

一旦你有了 WordPress 应用程序的副本，使用 `codesign` 命令和你的签名身份对 WordPress 应用程序的 `Frameworks` 目录进行签名：

```
codesign -f -s "Apple Development: walter@tyreeapps.com (78L6PC9H2P)" "$WORDPRESS"/Frameworks/*
```

你需要先签署这个目录。

```
codesign --entitlements /tmp/ent.xml -f -s "Apple Development: walter@tyreeapps.com (78L6PC9H2P)" "$WORDPRESS"
```



现在是见证奇迹的时刻！看看你能否成功安装 WordPress 应用程序。打开 Xcode 并导航至 `Window ▸ Devices and Simulators`。你可以将 `Wordpress.app` 拖放到其他应用程序所在的列表中，或者使用 `+` 按钮打开文件选择对话框。

![](img/img93.png)

### 成功了吗？

只要你*严格*遵循了上述步骤，你将看到一个带有 WordPress 标志的新应用程序，其下方显示名称“Woot”！

更棒的是，如果你使用了开发者配置文件对应用程序进行了签名，你将拥有 `get-task-allow` 权限，这意味着你可以调试这个 WordPress 应用程序！

在你的 iOS 设备上启动新安装的 WordPress 应用程序。

启动 Xcode，选择 *Debug* 菜单，选择 *Attach to Process* 并搜索 WordPress 应用程序。然后点击暂停执行按钮以启动 LLDB。

## 关键点

*   使用 PEM 格式以人类可读的方式显示证书信息。

*   使用 `openssl` 命令行工具或 Mac 上的 GUI 钥匙串工具查询证书。

*   权限指定了你的应用程序拥有的权限。如果你想使用 LLDB 进行附加调试，则需要 `get-task-allow` 权限。

*   通常，Xcode 会自动为你处理代码签名和配置文件，但你也可以前往开发者门户自行创建。

*   处理 `.xml` 文件时，`xpath` 工具可以在保持结构的同时查询数据。

## 接下来该怎么做？

本章只是触及了代码签名的皮毛。还有很多其他优秀的内容专注于代码签名的其他组件。

如果你想真正了解代码签名的方方面面，请查看 Jonathan Levin 的 *OS Internals Volume III Security* *&* *Insecurity*，该书以前所未有的深度讨论了代码签名，并为你展示了所有内容，直至 C 结构体。

也请查看这篇 objc.io 文章（[`www.objc.io/issues/17-security/inside-code-signing/`](https://www.objc.io/issues/17-security/inside-code-signing/)），这是从开发者角度来看我最喜欢的代码签名文章之一。

# 第四部分：自定义 LLDB 命令

你已经学习了基本的 LLDB 命令、构成代码的汇编语言以及使程序成为程序的各种底层概念。

现在是时候将这些知识结合起来，创建一些非常强大且复杂的调试脚本了。正如你即将看到的，你唯一的限制是你的技能和想象力——以及找到正确的类（或头文件）来执行你的调试指令。

LLDB 附带了一个集成的 Python 模块，允许你通过 Python 访问调试器的大部分部分。这让你能够利用 Python（及其模块）的所有强大功能来帮助揭示任何困扰你的黑暗秘密。

# 第 20 章：你好，脚本桥接

LLDB 提供了几种创建自定义命令的方法。第一种方法是通过第 9 章“持久化与自定义命令”中介绍的易于使用的 `command alias`。此命令只是为静态命令创建一个别名。虽然易于实现，但它实际上只允许你执行没有输入的命令。

接下来是 `command regex`，它允许你指定一个正则表达式来捕获输入，然后将其应用于命令。你在第 10 章“正则表达式命令”中学习了这个命令。当你想向 LLDB 命令提供输入时，此命令效果很好，但执行多行命令和提供多个可选参数可能会变得非常混乱。

在便利性和复杂性之间的权衡中，接下来是 LLDB 的*脚本桥接*。通过脚本桥接，你几乎可以做任何你喜欢的事情。脚本桥接是 LLDB 使用的一个 *Python* 接口，用于帮助扩展调试器以实现你最疯狂的调试梦想。

然而，脚本桥接接口是有代价的。它学习曲线陡峭，而且文档，专业地说，很糟糕。幸运的是，你手中有这本书来帮助指导你学习脚本桥接。一旦你掌握了 LLDB 的 Python 模块，你就可以做一些非常酷（而且令人兴奋地危险！）的事情。

## 功劳归功于功劳

在我们正式开始讨论脚本桥接之前，我想提一个让我大开眼界的 Python 脚本。如果没有这个脚本，这本书就不会在你手中。

```
/Applications/Xcode.app/Contents/SharedFrameworks/LLDB.framework/Versions/A/Resources/Python/lldb/macosx/heap.py
```

正是*这个*脚本让我深入学习了 LLDB。我从未像最初试图理解这段代码中发生的事情时那样，经历过如此好的精神冲击。

这个脚本拥有一切：查找 `malloc` 分配对象的堆栈跟踪（`malloc_info -s`），获取 `NSObject` 特定子类的所有实例（`obj_refs -O`），查找内存中指向特定引用的所有指针（`ptr_refs`），查找内存中的 C 字符串（`cstr_ref`）。

你可以使用以下 LLDB 命令将此脚本的内容加载到任何 LLDB 会话中，并使用其函数：

```
(lldb) command script import lldb.macosx.heap
```

遗憾的是，随着编译器的更改，而此代码未更新，此脚本的功能已有些过时，导致其几个组件无法使用。

读完本节后，我强烈建议你尝试理解此脚本的内容。你可以从中学习*很多*。

好了，现在回到我们定期安排的阅读程序……

## Python 101

如前所述，LLDB 的脚本桥接是调试器的 Python 接口。这意味着你可以在 LLDB 中加载和执行 Python 脚本。在这些 Python 脚本中，你包含 `lldb` 模块以与调试器交互，获取诸如自定义命令的参数等信息。

不懂 Python？别担心。Python 是最友好的学习语言之一。就像每个人都为之疯狂的 Swift Playgrounds 一样，Python 有一个吸引人的 REPL 用于学习。

*注意*：LLDB 已完全从 Python 版本 2 过渡到 Python 3。然而，世界上仍有许多为 Python 2 编写的教程和博客文章。由于这些不同版本之间存在重大更改，请仔细注意你使用的 Python 版本以及某人博客中讨论的版本。在撰写本文时，LLDB 使用 Python 3.9.6。

让我们找出 LLDB 使用的 Python 版本。打开一个终端窗口并输入以下内容：

```
lldb
```

如预期，LLDB 将启动。从那里，执行以下命令以找出链接到 LLDB 的 Python 版本：

```
(lldb) script print (sys.version)
```

`script` 命令启动 LLDB 的 Python 解释器。如果你只输入 `script` 而没有参数，你将看到 LLDB 的 Python REPL。

如果 LLDB 的 Python 版本不是 3.x.x，请在本书的论坛上大声抱怨。

*注意*：你系统安装的 Python 版本不必完全匹配 3.9.6；错误修复版本也可以。

现在你知道了 LLDB 使用的 Python 版本，请确保你拥有正确版本的 Python 符号链接到 `python` 终端命令。打开一个新的终端窗口并输入以下内容：

```
python3 --version
```

如果 Python 版本与 LLDB 的版本匹配，那么在终端中无参数启动 Python：

```
python3
```

如果你链接了不同版本的 Python（即 3.X.Y），你需要使用正确的版本号启动 Python。例如，在终端中，输入 `python` 并按 Tab 键。可能会弹出不同版本的 Python 及其正确的版本号。

输入与 LLDB Python 版本关联的正确版本号：

```
python3.9.6
```

无论哪种方式，确保 LLDB 的 Python 版本与你在终端中的版本匹配：

```
>>> import sys
>>> print (sys.version)
```




请注意，在实际的 Python REPL 中，无需在任何命令前加上 LLDB 脚本命令前缀。

### 在 Python 中尝试

如果你不熟悉 Python，本节将帮助你快速熟悉这门语言。如果你已经对 Python 有所了解，可以随意跳到下一节。

在你的终端会话中，输入以下命令打开一个 Python REPL：

```
python3
```

接下来，在 Python REPL 中，输入以下内容：

```
>>> h = "hello world"
>>> h
```

你将看到以下输出：

```
'hello world'
```

Python 允许你赋值变量而无需事先声明类型。与 Swift 不同，Python 并没有真正的常量概念，因此无需使用 `var` 或 `let` 来声明变量。

*注意*：如果你使用的是不同版本的 Python，某些命令的语法可能有所不同。你需要查阅 Google 来找出正确的等效命令。

进一步尝试，操作变量 `h` 并进行一些基本的字符串处理：

```
>>> h.split()
['hello', 'world']
```

这将返回一个 Python *列表*，它类似于一个可以存储不同类型对象的数组。

如果你需要 Swift 的等效概念，可以想象一个列表类似于以下 Swift 代码：

```
var h: [Any] = []
```

你可以通过查看 Python 的类类型来验证这一点。在 Python REPL 中，按上箭头键调出上一个命令，并在末尾添加 `.__class__` 调用，如下所示：

```
>>> h.split(" ").__class__
<type 'list'>
```

请注意，单词 *class* 前后各有两个下划线。

变量 `h` 是什么类型的类？

```
>>> h.__class__
<type 'str'>
```

这很有用；字符串被称为 `str`。你可以通过输入以下命令获取 `str` 对象的帮助信息：

```
>>> help (str)
```

这将输出所有与 `str` 相关的信息，目前内容太多，难以消化。

输入 `q` 字符退出此文档，并仅搜索之前使用的 `split` 函数来缩小范围：

```
>>> help (str.split)
```

你将获得类似以下的文档输出：

```
Help on method_descriptor:

split(self, /, sep=None, maxsplit=-1)
  Return a list of the words in the string, using sep as the delimiter string.

  sep
    The delimiter according which to split the string.
    None (the default value) means split according to any whitespace,
    and discard empty strings from the result.
  maxsplit
    Maximum number of splits to do.
    -1 (the default value) means no limit.
```

阅读上述文档，你可以看到第一个可选参数期望一个字符串，第二个可选参数用于指示分割字符串的最大上限。

你认为执行以下命令会发生什么？在执行之前，尽力想一想。

```
>>> h.split(" ", 0)
```

现在将注意力转向函数。Python 使用缩进来定义作用域，而不是像许多其他语言（包括 Swift 和 Objective-C）那样使用花括号。这是 Python 的一个优点，因为它迫使开发者在代码缩进上不能懒散。

在 REPL 中声明一个函数：

```
>>> def test(a):
...
```

你将得到一个省略号作为输出，这表明你已开始创建一个函数。输入两个空格，然后输入以下代码。如果你的缩进不一致，Python 函数将产生错误。

```
...   print(a + " world!")
```

再次按 *Enter* 键退出函数。现在，测试你新创建的 `test` 函数：

```
>>> test("hello")
```

你将得到预期的 `hello world!` 输出。

既然你可以“真实地”在简历上写上三年的 Python 经验了，是时候创建一个 LLDB Python 脚本了。

## 创建你的第一个 LLDB Python 脚本

从这里开始，你将在 `~/lldb` 目录中创建所有 LLDB Python 脚本。如果你想将它们放在不同的目录中，每次我说 `~/lldb` 时，你需要调用你的“心理符号链接”指向你决定使用的任何目录。

在终端中，创建 `~/lldb` 目录：

```
mkdir ~/lldb
```

在你最喜欢的 ASCII 文本编辑器中，在新创建的 `~/lldb` 目录中创建一个名为 `helloworld.py` 的新文件。对于这个特定示例，我将使用“我的编辑器更好”的中立参数 `nano`。

*注意*：如果你已经提前查看了附录 B “Python 环境设置”并已开始或想要开始使用比 `nano` 更强大的 Python IDE，请使用另一个“心理符号链接”并立即开始使用它。即使是 Apple 也为 `nano` 设置了一个指向 `pico` 的符号链接，因为这两个文本编辑器在 macOS 系统上都不再安装。在本书中，如果你看到任何 Python 代码的截图，它将来自 VS Code 或 vim，因为这些是我使用的工具。

```
nano ~/lldb/helloworld.py
```

将以下代码添加到文件中：

```
def your_first_command(debugger, command, result, internal_dict):
  print ("hello world!")
```

确保你缩进了 `print ("hello world")` 行（最好用两个空格），否则它将不会被包含为函数的一部分！

目前，忽略传递给函数的参数。还记得你学习 `hello_world.c` 或 `hello_world.java` 时，老师（或互联网）说现在先忽略 main 中的参数吗？是的，这里也是一样。这些参数是 LLDB 与你的 Python 代码交互的定义方式。你将在接下来的章节中探索它们。

保存文件。如果你使用 `nano`，按 *Control-O* 将写入磁盘。

在终端中创建一个新标签页并启动一个新的 LLDB 会话：

```
lldb
```

这将启动一个空白的、未附加的 LLDB 会话。

在这个新的 LLDB 会话中，导入你创建的脚本：

```
(lldb) command script import ~/lldb/helloworld.py
```

如果脚本导入成功，将没有输出。

但如何执行命令呢？上述命令所做的只是将 `helloworld`（是的，以文件命名）模块的路径作为候选引入以供 Python 使用。

如果你计划使用 `helloworld` 中的任何代码，你需要导入该模块。这与 Swift 的概念类似：你可以通过将其添加到 Swift Package Manager 列表来链接一个 Swift 包，但直到你将其 `import` 到 Swift 文件中才能实际使用代码。在 LLDB 中输入以下内容：

```
(lldb) script import helloworld
```

你可以通过转储 `helloworld` Python 模块中的所有方法来验证是否成功导入了模块：

```
(lldb) script dir(helloworld)
```

`dir` 函数将转储模块的内容。如果你成功导入了模块，你将看到以下输出：

```
['__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'your_first_command']
```

请注意，你之前创建的函数：`your_first_command` 列在输出中。

尽管上述两个命令对于设置命令并非必要，但它确实向你展示了此脚本桥接的工作原理。你将 `helloworld` 模块导入到 LLDB 的 Python 上下文中，但当你执行普通命令时，你并不是在 Python 上下文中执行（尽管底层的命令逻辑可能使用 Python）。

那么，如何使你的命令仅通过 LLDB 可用，而不是通过 LLDB 的 Python 上下文呢？

回到 LLDB 并输入以下内容：

```
(lldb) command script add -f helloworld.your_first_command yay
```

这会向 LLDB 添加一个命令，该命令在 `helloworld` Python 模块中由函数 `your_first_command` 实现。此脚本函数被分配给 LLDB 命令 `yay`。

现在执行 `yay` 命令：

```
(lldb) yay
```

如果一切正常，你将得到预期的 `hello world!` 输出。

## 高效设置命令




一旦在脚本桥接中创建自定义函数的新鲜感消退，你就会意识到，你不想每次启动 LLDB 时都输入这些东西。你希望这些命令在 LLDB 启动时就为你准备就绪。

幸运的是，LLDB 有一个名为 `__lldb_init_module` 的实用函数，它是一个钩子函数，在你的模块加载到 LLDB 时立即被调用。

这意味着你可以将创建 LLDB 命令的逻辑放在这个函数中，从而无需每次启动 LLDB 时都手动设置你的 LLDB 函数！

打开你创建的 `helloworld.py` 文件，并在 `your_first_command` 的定义下方添加以下函数：

```
def __lldb_init_module(debugger, internal_dict):
    debugger.HandleCommand('command script add -f helloworld.your_first_command yay')
```

这里你使用了传递给函数的一个名为 `debugger` 的参数。通过这个对象（`SBDebugger` 的一个实例），你使用了它的一个名为 `HandleCommand` 的方法。调用 `debugger.HandleCommand` 几乎等同于直接在 LLDB 中输入内容。

例如，要将 LLDB 控制台中的命令 `po "hello world"` 放入脚本中，等效的命令将是 `debugger.HandleCommand('po "hello world"')`

还记得你之前使用的 Python `help` 命令吗？你可以通过输入以下内容获取此命令的帮助文档：

```
(lldb) script help(lldb.SBDebugger.HandleCommand)
```

在撰写本文时，你会得到相当令人失望的帮助文档量：

```
HandleCommand(self, command)
  HandleCommand(SBDebugger self, char const * command)
```

这就是为什么这些东西的学习曲线如此陡峭，也是为什么没有多少人冒险去学习脚本桥接的原因。这就是你拿起这本书的原因，对吧？

保存你的 `helloworld.py` 文件，并在你喜欢的编辑器中打开你的 `~/.lldbinit` 文件。

你现在将指定你希望每次 LLDB 启动时都加载 `helloworld` 模块。

在文件末尾，将以下行添加到你的 `~/.lldbinit` 文件末尾：

```
command script import ~/lldb/helloworld.py
```

保存并关闭文件。

打开终端，并像这样启动另一个包含 LLDB 的标签页：

```
lldb
```

由于你指定了在启动时将 `helloworld` 模块导入 LLDB，并且你还指定了在 `helloworld` Python 模块加载时通过 `__lldb_init_module` 模块创建 `yay` 函数，因此 `yay` LLDB 命令将立即可用。

现在试一试：

```
(lldb) yay
```

如果一切顺利，你将看到以下输出：

```
hello world!
```

太棒了！你现在有了在 LLDB 中构建一些非常复杂脚本的基础。在接下来的章节中，你将探索更多关于如何使用这个极其强大的工具的内容。

现在，关闭所有这些终端标签页，给自己一个鼓励吧。

## 关键点

*   MacOS 和内置的 `lldb` 使用 Python3，而不是 Python 2。请注意博客文章和在线教程中引用的版本。

*   运行 `lldb` 并输入 `script print(sys.version)` 以检查 LLDB 使用的 Python 版本。

*   在终端中，使用 `python3 --version` 检查你的系统默认使用的 Python 版本。

*   Python 使用空格而不是花括号来表示代码中的不同作用域。

*   在 Python REPL 中（在终端中运行 `python3`），输入 `help (<whatever>)` 查看关键字或对象的在线文档。

*   本书将假设你将所有脚本放在系统上的 `~/lldb` 文件夹中。

*   在 `.py` 文件中，创建一个 `__lldb_init_module` 函数，以自动将你的命令加载到 `lldb` 会话中。

## 接下来该怎么做？

如果你对 Python 不太熟悉，现在是时候开始温习它了。如果你有过去的开发经验，你会发现 Python 是一门有趣且友好的语言。它是一门非常适合快速构建其他工具以帮助日常编程任务的语言。

# 第 21 章：调试脚本桥接

你已经学习了 LLDB Python 脚本桥接的基础知识。现在你即将进入制作完整 LLDB Python 脚本的令人沮丧但又令人兴奋的世界。

在学习 Python lldb 模块中的类和方法时，你难免会做出错误的假设或简单地输入不正确的代码。简而言之，你会搞砸。根据错误的不同，有时这些脚本会静默失败，或者它们可能会伴随着愤怒的 `stderr` 而崩溃。

你需要一种有条理的方法来找出 LLDB 脚本中出了什么问题，这样你就不会抓狂了。在本章中，你将探索如何使用 Python `pdb` 模块来检查你的 LLDB Python 脚本，该模块用于调试 Python 脚本。此外，你可以在 `SBDebugger` 或 `SBCommandReturnObject` 的 `HandleCommand` 方法中执行你自己的“普通” Objective-C、Objective-C++、C、Swift 甚至其他语言的代码。

事实上，还有其他方法可以执行非 Python 代码，你将在接下来的章节中了解，但现在，你将坚持使用 `HandleCommand`，并了解如何管理构建时错误或修复产生不正确结果的脚本。

尽管一开始可能看起来并非如此，但这是 LLDB Python 部分中*最重要*的一章，因为它将教你如何在学习这个新的 Python 模块时探索和调试方法。当我第一次学习*脚本桥接*模块时，我（比喻地？）会为这样一章而“杀”红眼。

## 使用 pdb 调试你的调试脚本

你的系统上的 Python 发行版中包含一个名为 `pdb` 的 Python 模块，你可以用它在 Python 脚本中设置断点，就像你在 LLDB 本身中所做的那样！此外，`pdb` 还有其他基本的调试功能，允许你单步进入、退出和跳过代码，以检查潜在的感兴趣区域。如果你决定使用插件设置 VS Code 或 vim，在完成本章后，一定要探索它们如何与 `pdb` 交互。你使用的任何花哨的 Python IDE 都会包含一些与 `pdb` 的集成。

你将继续使用上一章中 `~/lldb` 中的 `helloworld.py` 脚本。如果你还没有阅读那一章，请将 `starter` 目录中的 `helloworld.py` 复制到你主目录中名为 `lldb` 的目录中。

无论如何，你现在应该在 `~/lldb/helloworld.py` 处有一个文件。

打开 `helloworld.py` 并导航到 `your_first_command` 函数，将其替换为以下内容：

```
def your_first_command(debugger, command, result, internal_dict):
    breakpoint()
    print ("hello world")
```

*注意*：值得指出的是，当你在 Xcode 中调试 Python 脚本时，`pdb` 将无法工作。一旦 `pdb` 追踪脚本，Xcode 控制台窗口就会挂起，因此你需要在 Xcode 之外进行所有 pdb Python 脚本调试。

保存你的更改并打开一个终端窗口，输入以下内容以创建一个新的 LLDB 会话：

```
lldb
```

接下来，像这样执行 `yay` 命令（记得它是在 `helloworld.py` 中定义的吗？）：

```
(lldb) yay woot
```

执行将停止，你将得到类似以下的输出：

```
> /Users/wtyree/lldb/helloworld.py(3)your_first_command()
-> print ("hello world")
(Pdb)
```

LLDB 脚本让位给了 `pdb`。Python 调试器已在 `helloworld.py` 中的 `your_first_command` 函数内的 `print` 代码行处停止了执行。

在使用 Python 创建 LLDB 命令时，定义的 Python 函数中需要特定的参数。你现在将探索这些参数，即 `debugger`、`command` 和 `result`。由于 `pdb` 在函数内部停止，这些参数当前在作用域内并被赋值。

首先通过输入以下内容到你的 `pdb` 会话中来探索 `command` 参数：

```
(Pdb) command
```



这会将你提供给自定义 LLDB 命令 `yay` 的命令转储出来。无论你输入的是多个参数还是整数，它总是以 `str` 的形式呈现。由于没有逻辑来处理任何命令，`yay` 命令会静默地忽略所有输入。如果你像之前那样输入 `yay woot`，那么只有 `woot` 会作为 `command` 出现。

接下来要探索的参数是 `result` 参数。在 `pdb` 中输入以下内容：

```
(Pdb) result
```

这将转储出类似以下内容：

```
<lldb.SBCommandReturnObject; proxy of <Swig Object of type 'lldb::SBCommandReturnObject *' at 0x110323060> >
```

这是 `SBCommandReturnObject` 的一个实例，它是 lldb 模块使用的一个类，用于让你指示 LLDB 命令的执行是否成功。此外，你还可以在命令完成时附加要显示的消息。

在 `pdb` 中输入以下内容：

```
(Pdb) result.AppendMessage("2nd hello world!")
```

这会附加一条消息，LLDB 将在命令完成时显示它。在这种情况下，一旦你的命令执行完毕，它将显示 `2nd hello world!`。然而，由于 `pdb` 的存在，你的脚本目前被冻结在时间中。

随着你的 LLDB 脚本变得越来越复杂，`SBCommandReturnObject` 将会派上用场，但对于简单的 LLDB 脚本来说，它并不是必需的。你将在本章后面更深入地探索 `SBCommandReturnObject` 命令。

最后，来看一下 debugger 参数。在 `pdb` 中输入以下内容：

```
(Pdb) debugger
```

这将转储出一个 `SBDebugger` 类的对象，类似于以下内容：

```
<lldb.SBDebugger; proxy of <Swig Object of type 'lldb::SBDebugger *' at 0x110067180> >
```

你在上一章中已经简要探索过这个类，以帮助创建 LLDB 的 `yay` 命令。你已经学习了 `SBDebugger` 中最有用的命令之一：`HandleCommand`。

在 `pdb` 中恢复执行。与 LLDB 类似，它有逻辑来处理 `c` 或 `continue` 以恢复执行。

在 `pdb` 中输入以下内容：

```
(Pdb) c
```

你将得到以下输出：

```
hello world!
2nd hello world!
```

当你需要在特定位置暂停执行以找出问题所在时，`pdb` 非常有用。例如，你可能有一些复杂的设置代码，并在逻辑似乎不正确的区域暂停。

这比不断在 LLDB 中输入 `script` 来一次执行一行 Python 代码要吸引人得多。

## pdb 的事后调试

现在你已经对调试脚本的过程有了基本的了解，是时候让你深入实际 LLDB 脚本的深水区，看看你是否能使用 `pdb` 的事后调试功能来修复它。

根据错误类型，`pdb` 提供了一个有吸引力的选项，让你在运行的代码抛出异常时探索有问题的堆栈跟踪。这种调试方法仅在 Python 抛出异常时有效；如果你收到意外输出但代码执行没有错误，这种方法将*不*有效。

然而，如果你的代码有错误处理（随着脚本变得越来越复杂，它们确实应该有），你可以在构建脚本时轻松地追踪潜在错误。

找到本章资源的 *starter* 文件夹。接下来，将 `findclass.py` 文件复制到你的默认 `~/lldb` 目录。记住，如果你固执地决定使用不同的目录位置，你需要相应地进行调整。

甚至不要看这段代码是做什么的。它不会按原样完成执行，你将在查看错误后使用 `pdb` 来检查它。

一旦脚本被复制到正确的目录，打开一个终端窗口，启动并将 LLDB 附加到任何包含 Objective-C 的程序。你可以选择一个 macOS 应用程序或 iOS 模拟器上的东西，甚至可能是一个 watchOS 应用程序。

在这个例子中，我将附加到 macOS 的 `Photos` 应用程序，但强烈建议你附加到不同的应用程序。嘿，这就是探索者的一部分！

*注意*：你需要禁用 SIP 才能附加到 Mac 上的大多数进程。你将无法附加到你未编写的模拟器上的应用程序。要附加到你在 iOS 模拟器上编写的东西，请通过点击模拟器中的图标启动应用程序，然后在终端中使用 `pgrep` 搜索应用程序的 PID。现在，使用 PID 进行附加。例如，启动第 1 节中的 `Signals` 应用程序，然后在终端中输入 `pgrep Signals` 以获取 PID。然后输入 `lldb -p <the pid>` 进行附加。如果你使用 Xcode 启动了 `Signals`，那么你无法附加，因为 Xcode 已经附加了。

确保应用程序处于活动状态并正在运行，然后将 LLDB 附加到它：

```
lldb -n Photos
```

一旦进程已附加，将新脚本导入 LLDB：

```
(lldb) command script import ~/lldb/findclass.py
```

只要你将脚本放在正确的目录中，你应该不会得到任何输出。脚本将静默安装。

通过查看文档来弄清楚这个命令的作用，因为你还没有查看源代码。在 LLDB 中输入以下内容：

```
(lldb) help findclass
```

你将得到类似以下的输出：

```
Syntax: findclass

The `findclass` command will dump all the Objective-C runtime classes it knows about. Alternatively, if you supply an argument for it, it will do a case-sensitive search looking only for the classes that contain the input.

Usage: findclass  # All Classes
Usage: findclass UIViewController # Only classes that contain UIViewController in name
```

酷！让我们试试这个命令。尝试转储出 Objective-C 运行时知道的所有类。

```
(lldb) findclass
```

你将得到一个相当无礼的错误断言，类似于以下内容：

```
Traceback (most recent call last):
  File "/Users/wtyree/lldb/findclass.py", line 40, in findclass
    raise AssertionError("Uhoh... something went wrong, can you figure it out? :]")
AssertionError: Uhoh... something went wrong, can you figure it out? :]
```

很明显，这个脚本的作者在提供关于 `AssertionError` 中发生了什么的合理信息方面很糟糕。幸运的是，它抛出了一个错误！你可以使用 `pdb` 来检查错误抛出时的堆栈跟踪。

在 LLDB 中，输入以下内容：

```
(lldb) script import pdb
(lldb) findclass
(lldb) script pdb.pm()
```

这会将 `pdb` 导入 LLDB 的 Python 上下文，再次运行 `findclass`，然后要求 `pdb` 执行“事后分析”。

LLDB 将切换到 pdb 界面并跳转到抛出错误的行。所以，现在脚本暂停在第 40 行的最开始，即将执行 `raise AssertionError`

```
> /Users/<username>/lldb/findclass.py(71)findclass()
-> raise AssertionError("Uhoh... something went wrong, can you figure it out? :]")
(Pdb)
```

从这里，你可以使用 `pdb` 作为你的新 BFF 来帮助探索正在发生的事情。

说到正在发生的事情，你甚至还没有查看源代码！让我们改变这一点。

在 `pdb` 中输入以下内容：

```
(Pdb) l 32, 83
```

这将列出 `findclass.py` 脚本中从第 32 行到第 83 行的内容。

你有一个典型的函数签名，它处理这些命令中的大部分逻辑：

```
def findclass(debugger, command, result, internal_dict):
```

接下来有趣的是一个名为 `codeString` 的长字符串，它从第 49 行开始定义。它是一个 Python 多行字符串，以三个引号开始，在第 66 行以三个引号结束。这个字符串是这个命令逻辑的核心所在。

在你的 `pdb` 会话中，输入以下内容：

```
(Pdb) codeString
```

你会得到一些不太美观的输出，因为转储 Python 字符串包括所有换行符。



```
'\n    @import Foundation;\n    int numClasses;\n    Class * classes = NULL;\n    classes = NULL;\n    numClasses = objc_getClassList(NULL, 0);\n    NSMutableString *returnString = [NSMutableString string];\n    classes = (__unsafe_unretained Class *)malloc(sizeof(Class) * numClasses);\n    numClasses = objc_getClassList(classes, numClasses);\n\n    for (int i = 0; i < numClasses; i++) {\n      Class c = classes[i];\n      [returnString appendFormat:@"%s,", class_getName(c)];\n    }\n    free(classes);\n    \n    returnString;\n    '
```

让我们再试一次。使用 `pdb` 来打印 `codeString` 变量的格式化版本。

```
(Pdb) print (codeString)
```

好多了！

```
@import Foundation;
int numClasses;
Class * classes = NULL;
classes = NULL;
numClasses = objc_getClassList(NULL, 0);
NSMutableString *returnString = [NSMutableString string];
classes = (__unsafe_unretained Class *)malloc(sizeof(Class) * numClasses);
numClasses = objc_getClassList(classes, numClasses);

for (int i = 0; i < numClasses; i++) {
  Class c = classes[i];
  [returnString appendFormat:@"%s,", class_getName(c)];
}
free(classes);

returnString; 
```

这个 `codeString` 包含 Objective-C 代码，它使用 Objective-C 运行时来获取它所知道的所有类。这段代码的最后一行 `returnString`，本质上是让你将 `returnString` 的值返回给 Python 脚本。稍后会详细介绍。

扫描下一个有趣的部分。在第 40 行，调试器当前停在一个 `raise` 调用处。这也是导致你从 LLDB 收到那个烦人的模糊消息的那一行。

```
68    res = lldb.SBCommandReturnObject()
69    debugger.GetCommandInterpreter().HandleCommand("po " ...
70    if res.GetError():
71 ->     raise AssertionError("Uhoh... something went wron...
72    elif not res.HasResult():
73        raise AssertionError("There's no result. Womp wom...
```

注意第 71 行的 `->`。这表示 `pdb` 当前暂停的位置。

但是等等，`res.GetError()` 看起来很有趣。既然在 `pdb` 拥有堆栈跟踪时，所有东西都可以探索，为什么不探索一下这个错误，看看是否能从中获得一些有用的信息呢？

```
(Pdb) print (res.GetError())
```

看！根据你决定在 macOS、iOS、watchOS 或 tvOS 应用上中断，你可能会得到略有不同的错误消息数量，但思路是一样的。

```
error: warning: got name from symbols: classes
error: 'objc_getClassList' has unknown return type; cast the call to its declared return type
error: 'objc_getClassList' has unknown return type; cast the call to its declared return type
error: 'class_getName' has unknown return type; cast the call to its declared return type
```

这里的问题是 `codeString` 中的代码让 LLDB 有些困惑。这种错误在 LLDB 中非常常见。你经常需要告诉 LLDB 函数的返回类型，因为它不知道那是什么。在这种情况下，`objc_getClassList` 和 `class_getName` 都具有未知的返回类型。

快速查阅 Apple 的文档（[`developer.apple.com/documentation/objectivec/objective-c_runtime`](https://developer.apple.com/documentation/objectivec/objective-c_runtime)）告诉我们，这两个有问题的方法具有以下签名：

```
int objc_getClassList(Class *buffer, int bufferCount);
const char * class_getName(Class cls);
```

你所需要做的就是在 `codeString` 代码中将返回类型转换为正确的值。

打开 `~/lldb/findclass.py` 并找到以下行：

```
numClasses = objc_getClassList(NULL, 0);
```

将其替换为：

```
numClasses = (int)objc_getClassList(NULL, 0);
```

这将 `objc_getClassList` 的返回值转换为 `int`。

接下来找到以下内容：

```
numClasses = objc_getClassList(classes, numClasses);
```

再次添加到 `int` 的转换，如下所示：

```
numClasses = (int)objc_getClassList(classes, numClasses);
```

最后，找到这一行：

```
 [returnString appendFormat:@"%s,", class_getName(c)];
```

添加从 `class_getName` 返回值到 `char *` 的转换，如下所示：

```
 [returnString appendFormat:@"%s,", (char *)class_getName(c)];
```

保存你的工作并跳回 LLDB 终端窗口。你仍然在 `pdb` 内部，所以按 *Control-D* 退出。接下来，输入以下内容：

```
(lldb) command script import ~/lldb/findclass.py
```

这将使用源代码中的新更改将脚本重新加载到 LLDB 中。如果你对源代码进行了任何更改，并且希望在不重新启动 LLDB 的情况下再次测试命令，这是必需的。

*注意*：当你重新加载时，LLDB 可能会抱怨 `error: cannot add command: user command exists and force replace not set`，但是，它仍然会重新加载脚本。快速查阅 `help command script import` 指出“重新加载总是允许的”，所以只需在加载内容时注意，这感觉像是未来版本中会改变的事情。

再试一次运气，转储你进程中所有可用的 Objective-C 类。

```
(lldb) findclass
```

砰！你会得到一大堆输出，包含你程序中的所有 Objective-C 类。来自你的应用、来自 `Foundation`、来自 `CoreFoundation`，等等。嘿……比你想象的要多，对吧？

尝试将你的查询限制在稍微更易于管理的内容。搜索所有包含 `ViewController` 一词的类：

```
(lldb) findclass ViewController
```

根据你附加到的进程，你会得到不同数量的包含 ViewController 名称的类。

在使用 Python 脚本桥接开发命令时，`pdb` 是一个极好的工具，可以帮助你理解正在发生的事情。它非常适合检查复杂的部分，并在你的 Python 脚本中出现问题的区域中断。

## 如何处理问题

正如我在本章引言中所暗示的，你在构建这些脚本时会遇到问题。让我们回顾一下，根据你在构建这些脚本时遇到的问题类型，你有哪些选择。

通常，你应该对 Python 脚本进行迭代开发，保存，然后在 LLDB 附加到进程且进程仍在运行时重新加载你的脚本。

### Python 构建错误

重新加载脚本时，你可能会遇到类似这样的情况：

![](img/img94.png)

这是我在创建脚本时发生的一个构建错误示例。由于存在 Python 语法错误，此命令将无法成功加载。避免这些错误是探索 Python IDE 而不仅仅是使用文本编辑器的最佳理由之一。

这是最直接的问题类型，因为重新加载脚本会向我显示错误。我可以判断在第 37 行，我在 `findclass` Python 脚本中存在不匹配的缩进。

### Python 运行时错误或意外值

如果你的 Python 脚本加载正常，并且在重新加载时没有收到任何构建错误到控制台——但你收到了意外的输出，或者你的脚本崩溃了，你需要进一步检查发生了什么？

现在，你可以使用 Python 的 `pdb` 模块。当代码没有崩溃但输出似乎错误时，转到你的 Python 脚本（在本例中为 *findclass.py*），并在你预期问题发生的位置之前添加以下代码行：

```
breakpoint()
```

跳转到终端（同样，`pdb` 会冻结 Xcode，所以终端是你使用 `pdb` 的唯一选择），并使用 LLDB 附加到一个进程，然后再次尝试你的命令。

从那里，执行最终会冻结并命中你由 `pdb` 触发的断点，你可以在那里检查参数并单步执行执行流程。

![](img/img95.png)

当你的代码处理错误并引发异常时，你可以将 `pdb` 导入到你的 LLDB 会话中，再次运行崩溃的命令，然后使用 `pdb.pm()` 命令返回到发生异常的代码中。



### JIT 代码构建错误

通常，你是在进程内执行实际代码，然后将值返回给你的 Python 脚本。同样，在本书的剩余部分中，这将被称为 *JIT 代码*。

想象一下：你正在执行一段很长的 JIT 代码批处理，并且当在 LLDB Python 模块的 `HandleCommand` 方法中运行 JIT 代码时，你收到一个错误，提示某些内容无法工作。

这是使用这些脚本时比较烦人的方面之一，因为调试器不会随错误一起提供行信息。如果你无法唯一确定错误可能源自何处，你就需要系统地注释掉代码区域，直到 `HandleCommand` 对 JIT 代码不再产生错误。

从那里，你可以专注于任何给你带来问题的位置，并修复它们。

## 关键点

*   添加 `import pdb; pdb.set_trace()` 以在你的 Python 脚本中设置断点。

*   对于处理错误并抛出异常的 Python 脚本，`script pdb.pm()` 命令可以在异常抛出之前暂停执行。

*   使用 `pdb` 检查变量时，使用 `print(<the thing>)` 以获得格式良好的输出。

*   使用 `command script import` 重新加载 Python 命令脚本时，LLDB 可能会说它没有重新加载脚本，但它确实重新加载了。

*   使用支持 Python 的 IDE 有助于在 `command script import` 之前避免 Python 构建错误。

## 接下来该怎么做？

你现在已准备好在创建自己的自定义脚本的同时处理最棘手的调试问题！

`pdb` 的功能远不止我在这里描述的那样。查看 `pdb` 的文档（[`docs.python.org/3.9/library/pdb.html`](https://docs.python.org/3.9/library/pdb.html)）并阅读 `pdb` 的其他酷炫功能。请务必记住，`pdb` 的版本必须与 LLDB 使用的 Python 版本匹配。

与此同时，现在是时候开始探索其他 Python 模块，看看它们还有哪些其他酷炫的功能了。你不仅拥有 lldb Python 模块，在创建高级调试脚本时，你还可以使用 Python 的全部功能。

# 第 22 章：脚本桥接类与层次结构

你已经学习了使用 LLDB Python 模块的基础知识，以及如何使用 Python 的 pdb 调试模块纠正任何错误。

现在，你将探索 lldb Python 模块中的主要参与者，以全面了解基本类。

在学习这些类的同时，你将构建一个更复杂的 LLDB Python 脚本。你将创建一个正则表达式断点，该断点仅在断点命中的作用域执行完毕后才停止。这在探索初始化和访问器类型方法时非常有用，并且你想在函数执行后检查返回的对象。

在本章中，你将学习如何在了解 LLDB 模块中主要类的同时创建此脚本背后的功能。在下一章中，你将继续使用此脚本，探索如何添加可选参数以根据你的调试需求调整脚本。

## 基本类

在 lldb 模块中，有几个重要的类：

*   `lldb.SBDebugger`：你将使用这个“瓶颈”类来访问自定义调试脚本中其他类的实例。

    始终会有一个此类实例的引用作为 `debugger` 函数参数传递给你的脚本。此类负责处理输入到 LLDB 的命令，并可以控制其显示输出的位置和方式。

*   `lldb.SBTarget`：负责内存中正在调试的可执行文件、调试文件以及磁盘上可执行文件的物理文件。

    在典型的调试会话中，你将使用 `SBDebugger` 的实例来获取选定的 `SBTarget`。从那里，你将能够通过 `SBTarget` 访问大多数其他类。

*   `lldb.SBProcess`：处理内存访问（读/写）以及进程内的多个线程。

*   `lldb.SBThread`：管理该特定线程内的栈帧（`SBFrames`），并管理单步执行的控制逻辑。

*   `lldb.SBFrame`：管理局部变量（通过调试信息提供）以及在该特定帧冻结的任何寄存器。

*   `lldb.SBModule`：表示一个特定的可执行文件。你在探索动态库时已经了解了模块；一个模块可以包括主可执行文件或任何动态加载的代码（如 Foundation 框架）。

    你可以使用 `image list` 命令获取加载到可执行文件中的模块的完整列表。

*   `lldb.SBFunction`：这表示一个通用函数——加载到内存中的代码。此类与 `SBFrame` 类具有一对一的关系。

明白了吗？没有？别担心！一旦你看到这些类如何相互交互，你就会更好地理解它们在程序中的位置。

此图是主要 LLDB Python 类如何相互交互的*简化*版本。

![](img/img96.png)

如果一个类到另一个类没有直接路径，你仍然可以通过访问其他变量（图中未显示）来访问一个类，这些变量指向一个类的实例（或所有实例）（其中许多在图中未显示）。

话虽如此，大多数这些对象的入口点将通过 `SBDebugger` 的实例，在你的脚本中作为名为 `debugger` 的实例变量传入。从那里，你可能会通过 `GetSelectedTarget()` 获取 `SBTarget` 以访问所有其他实例。

### 通过…… LLDB 探索 lldb 模块

由于你将在接下来的两章中逐步构建一个相当复杂的脚本，你需要一种方法来重新加载你的 LLDB 脚本，而无需停止、重新运行并附加到进程。你将创建一个别名，以便在运行 LLDB 时重新加载 `~/.lldbinit` 脚本。

将以下内容附加到你的 `~/.lldbinit` 文件：

```
command alias reload_script command source ~/.lldbinit
```

这会添加一个名为 `reload_script` 的命令，该命令重新加载 `~/.lldbinit` 文件。现在，每当你保存工作时，你只需重新加载更新的内容，而无需重启 LLDB 及其附加的进程。

此外，这是一个有用的命令，可确保 `~/.lldbinit` 文件中的所有内容仍然有效。通常，`~/.lldbinit` 中的错误会被忽略，因为 LLDB 在启动时无法访问你的 stderr。但是，在 LLDB 处于活动状态时重新加载会将脚本中的任何语法错误直接转储到 LLDB 控制台。

在构建这个新脚本时，你将创建一个一次性的临时项目来探索这些 LLDB Python API。为了有所变化，这次你将创建一个 *tvOS* 项目。

打开 Xcode。选择 *File ▸ New ▸ Project…*。选择 *tvOS\Single View Application*。将这个新项目命名为 *Meh*（因为我已经没有创意名称可用了！）。确保语言设置为 *Swift*。然后将项目保存到你想要的任何位置。

项目创建后，打开 *ViewController.swift* 并在 `viewDidLoad()` 的开头添加一个 GUI 断点。

构建、运行并等待断点被触发。跳转到 LLDB 控制台。

The request was rejected because it was considered high risk



在 LLDB 中输入以下内容：

```
(lldb) script lldb.target
```

你将得到类似如下的输出：

```
<lldb.SBTarget; proxy of <Swig Object of type 'lldb::SBTarget *' at 0x1142daae0> >
```

这对你来说可能目前意义不大，因为它只显示了类的实例，而没有说明它的作用或代表什么。

这就是为什么当你刚开始探索这些类时，`print` 命令可能更有用。

```
(lldb) script print (lldb.target)
```

这将给你一些可理解的输出，提供一些上下文：

```
Meh
```

使用 `print` 命令是获取实例摘要的一个有用技巧，就像在 Objective-C 中对对象调用 `po` 会给你 `NSObject` 的 `description` 方法一样。如果你不使用 `print` 命令，你就必须深入研究 `SBTarget` 的属性和特性才能找出目标的名称。

*注意*：在单行脚本中使用全局 Python 变量是可以的。然而，重要的是不要在实际的 Python 脚本中使用这些全局变量，因为你可以修改状态（例如，跳出函数），而这些全局变量在你的脚本完成之前不会更新。

引用这些实例的正确方法是从 `SBDebugger` 开始，它被传递到你的脚本函数中，然后从那里深入到相应的变量。

浏览其余的主要全局变量并打印它们。从以下开始：

```
(lldb) script print (lldb.process)
```

你将得到以下内容：

```
SBProcess: pid = 47294, state = stopped, threads = 7, executable = Meh
```

这打印了正在运行的进程。和往常一样，你的数据可能不同（`pid`、`state`、`thread` 等……）。

接下来，在 LLDB 中输入以下内容：

```
(lldb) script print (lldb.thread)
```

这次你会得到类似如下的内容：

```
thread #1: tid = 0x13a921, 0x000000010fc69ab0 Meh`ViewController.viewDidLoad(self=0x00007fa8c5b015f0) -> () at ViewController.swift:13, queue = 'com.apple.main-thread', stop reason = breakpoint 1.1
The request was rejected because it was considered high risk


你将如何设计一个命令，使其在函数执行后立即停止，打印出返回值，然后继续执行？花点时间愉快地思考一下，试着弄清楚你将如何创建这个脚本。

我是认真的——在你认真尝试之前，请停止阅读。我会等你。

……

……

……

很好。你得出了什么结论？

编写这类脚本时，始终要先设想你想要实现的目标，然后从那里反向推导。

你将把你的命令脚本命名为 `BreakAfterRegex.py`。该命令需要执行的步骤如下：

*   首先，使用 LLDB 创建一个正则表达式断点。

*   接下来，添加一个断点操作，以*单步跳出*执行（来自第 6 章，“线程、帧与单步调试”），直到当前帧执行完毕。

*   最后，你将运用第二部分中学到的寄存器知识，打印出保存返回值的正确寄存器。

使用你最喜欢的文本编辑器，在你的 `~/lldb` 目录中创建 `BreakAfterRegex.py`。

文件创建后，打开它并添加以下内容：

```python
import lldb

def breakAfterRegex(debugger, command, result, internal_dict):
  print ("yay. basic script setup with input: {}".format(command))

def __lldb_init_module(debugger, internal_dict):
  debugger.HandleCommand('command script add -f BreakAfterRegex.breakAfterRegex bar')
```

你现在应该知道这是在做什么了——但以防你忘了，`__lldb_init_module` 是一个回调函数，在你的脚本加载到 Python 地址空间后由 LLDB 调用。

然后，它引用一个作为 `debugger` 传入的 `SBDebugger` 实例来执行以下代码行：

```
command script add -f BreakAfterRegex.breakAfterRegex bar
```

这会添加一个名为 `bar` 的命令，该命令由模块 `BreakAfterRegex`（自然是以文件命名的）中的 `breakAfterRegex` 实现。如果你给了一个像 `wootwoot` 这样傻乎乎的命令而不是 `bar`，你的 LLDB 命令就会被命名为那个。

打开你的 `~/.lldbinit` 文件并添加以下行：

```
command script import ~/lldb/BreakAfterRegex.py
```

保存文件。打开 Xcode，它应该仍然暂停在 `viewDidLoad()` 上。在 LLDB 控制台中，使用你新创建的便捷命令重新加载脚本：

```
(lldb) reload_script
```

你会得到不同数量的输出，因为 LLDB 会显示它正在加载的所有脚本。这将重新加载 `lldbinit` 文件中的内容，并使 `bar` 命令生效。

让我们试试 `bar` 命令。在 LLDB 中，输入以下内容：

```
(lldb) bar UIViewController test -a -b
```

![](img/img99.png)

你的新 LLDB 脚本中的输出将回显你提供给它的参数。

你已经搭建好了基本的骨架并使其工作。现在是时候编写代码，根据你的输入创建一个断点。你将从创建专门用于处理正则表达式的输入开始。

回到 `BreakAfterRegex.py` 并找到 `def breakAfterRegex(debugger, command, result, internal_dict):`。

删除 `print` 语句，并用以下逻辑替换它：

```python
def breakAfterRegex(debugger, command, result, internal_dict):
  # 1
  target = debugger.GetSelectedTarget()
  breakpoint = target.BreakpointCreateByRegex(command)

  # 2
  if not breakpoint.IsValid() or breakpoint.num_locations == 0:
    result.AppendWarning(
      "Breakpoint isn't valid or hasn't found any hits.")
  else:
    result.AppendMessage("{}".format(breakpoint))

  # 3
  breakpoint.SetScriptCallbackFunction(
    "BreakAfterRegex.breakpointHandler")
```

以下是你的操作步骤：

1.  使用从提供的参数中获取的正则表达式输入创建一个断点。`breakpoint` 对象将是 `SBBreakpoint` 类型。

2.  如果断点创建不成功，脚本会警告你它找不到任何可以中断的地方。如果成功，则会打印出断点对象。

3.  最后，设置断点，以便在断点命中时调用 `breakpointHandler` 函数。

什么是 `SBBreakpoint`？嗯，你可以通过 LLDB 查阅它！

```
(lldb) script help(lldb.SBBreakpoint)
```

如果在 LLDB 控制台中浏览输出让你眼花缭乱，可以在这里找到更方便的文档查看方式：

[`lldb.llvm.org/python_reference/lldb.SBBreakpoint-class.html`](https://lldb.llvm.org/python_reference/lldb.SBBreakpoint-class.html)。

如果你安装了前面提到的 `gdocumentation` 命令，你可以简单地输入以下内容：

```
(lldb) gdocumentation SBBreakpoint
```

查看帮助文档的第一行表明，`SBBreakpoint` 类表示一个逻辑断点及其相关设置。

好了——在那次小小的“观光旅行”之后，回到主路上来。我们讲到哪儿了？哦对了——你还没有创建断点被命中时将调用的处理函数。你现在就来做这个。

就在 `breakAfterRegex` 下方，添加以下函数：

```python
def breakpointHandler(frame, bp_loc, dict):
  function_name = frame.GetFunctionName()
  print("stopped in: {}".format(function_name))
  return True
```

这个函数会在你使用新命令创建的任何断点被命中时被调用，并打印出函数名。注意函数末尾返回的 `True`。返回 `True` 会导致你的程序停止执行。返回 `False`，甚至省略 `return` 语句，都会导致程序在该方法执行后继续运行。

这是一个微妙但重要的点。在为断点创建回调函数时（即你刚刚创建的 `breakpointHandler` 函数），你需要实现一个不同的方法签名。它包括一个 `SBFrame`、一个 `SBBreakpointLocation` 和一个 Python 字典。

`SBFrame` 代表你停止所在的帧。`SBBreakpointLocation` 是你在 `SBBreakpoint` 中找到的断点之一的实例。这是有道理的，因为一个断点可能有多个命中点，特别是当你尝试在一个频繁实现的函数（如 `main`）上设置断点，或者使用一个匹配良好的正则表达式时。

这是另一张图表，展示了当你停在特定函数上时，类之间简化的交互：

![](img/img100.png)

正如你（可能已经）注意到的，`SBFrame` 和 `SBBreakpointLocation` 是你在断点回调函数中访问大多数重要 lldb 类的生命线。使用前面的图表，你可以通过 `SBFrame` 或通过 `SBFrame` 对 `SBModule` 的引用来获取所有主要的类实例。

记住，你永远不应该在脚本内部使用 `lldb.frame` 或其他全局变量，因为它们在脚本中执行时可能持有过时的状态，所以你必须从 `frame` 或 `bc_loc` 开始遍历变量，以获取你想要的类实例。

如果你不小心打错了字，或者不理解某些代码，只需使用 Python pdb 模块在脚本中插入一个断点，然后从那里反向推导。你在第 21 章“调试脚本桥接”中学习了 pdb 模块。

这个脚本开始变得复杂了——看起来是重新加载并测试它的好时机。打开 Xcode 控制台窗口并重新加载你的脚本：

```
(lldb) reload_script
```

再次执行一些命令来测试它：

```
(ldb) bar somereallylongmethodthatapplehopefullydidntwritesomewhere
```

你会得到类似以下的输出：

```
warning: Breakpoint isn't valid or hasn't found any hits
```

好的，很好。现在试试一个真正的断点。让我们针对一个相当频繁执行的方法。

在 LLDB 控制台中输入：

```
(lldb) bar NSObject.init\]
```

你会看到类似以下的内容：

```
SBBreakpoint: id = 3, regex = 'NSObject.init\]', locations = 2
```




如果你得到大约一百万个位置，请检查自动补全是否“帮”了你，多加了一个括号，导致你实际输入的是 `[NSObject.init\]`。谢谢自动补全。

继续执行，并使用模拟器遥控器在 tvOS 模拟器中点击以触发断点。如果你难以触发断点，一个万无一失的方法是导航到模拟器的主屏幕。在模拟器中，选择 *设备 ▸ 主屏幕* 或按下 *Command-Shift-H*。

![](img/img101.png)

酷。你已经成功添加了一个命令来创建正则表达式断点！这真是太棒了。

现在，你停在了 `NSObject` 的一个 `init` 方法上，这可能是一个类方法或实例方法。这很可能是一个 `NSObject` 的子类。你将使用 LLDB 手动复制你即将在 Python 脚本中实现的操作。

使用 LLDB 控制台，完成执行此方法：

```
(lldb) finish
```

还记得你的寄存器调用约定吗？由于你正在 tvOS 模拟器上工作，并且此架构可能是 arm64 或 x64，你将需要使用 LLDB 映射到 `x0` 或 `rax` 的 *`ARG1`* 寄存器。在 LLDB 中打印出 `NSObject` 的 `init` 的返回值。

```
(lldb) po $arg1
```

根据你使用模拟器的方式和位置，你会看到不同的对象。我收到了以下输出：

```
<_CFXNotificationNameWildcardObjectRegistration: 0x61000006e8c0>
```

单步跳出并打印正是你现在将在自定义脚本回调函数中实现的逻辑。

打开 `BreakAfterRegex.py` 并重新查看 `breakpointHandler` 函数。将其修改为如下所示：

```
def breakpointHandler(frame, bp_loc, dict):
  # 1
  '''The function called when the regular
  expression breakpoint gets triggered
  '''

  # 2
  thread = frame.GetThread()
  process = thread.GetProcess()
  debugger = process.GetTarget().GetDebugger()

  # 3
  function_name = frame.GetFunctionName()

  # 4
  debugger.SetAsync(False)

  # 5
  thread.StepOut()

  # 6
  output = evaluateReturnedObject(debugger,
                                  thread,
                                  function_name)
  if output is not None:
    print(output)

  return False
```

*B-B-B-B-B-Breakdown time!*

1.  是的，如果你正在构建一个完整的 Python 命令脚本，你必须添加一些文档字符串。你以后会感谢自己的。相信我。

2.  你正在攀爬分层引用链以获取 `SBDebugger` 和 `SBThread` 的实例。你的起点是通过 `SBFrame`。

3.  这会获取父函数的名称。由于你即将单步跳出当前的 `SBFrame`，它即将失效，因此请在单步跳出发生之前获取任何可用的堆栈引用。

4.  `SetAsync` 是在程序中编写脚本时篡改控制流时使用的一个有趣函数。调试器在执行程序时将异步运行，因此你需要告诉它同步等待，直到 `stepOut` 完成执行，然后再将控制权交还给 Python 脚本。

    一个优秀的程序员会将状态清理到异步的先前值，但这变得有点复杂，因为如果多个断点触发此回调函数，你可能会遇到线程问题。当你在调试时，这不是一个明显的设置更改，所以保持关闭是可以的。

5.  然后你单步跳出该方法。执行此行后，你将不再处于先前停止的帧中。

6.  你正在调用一个即将实现的方法 `evaluateReturnedObject`，该方法接受适当的信息并生成输出消息。此消息将包含你停止的帧、返回对象以及断点单步跳出到的帧。

你已经完成了那个 Python 函数！现在你需要实现 `evaluateReturnedObject`。将其添加到你刚刚编写的函数下方：

```
def evaluateReturnedObject(debugger, thread, function_name):
  '''Grabs the reference from the return register
  and returns a string from the evaluated value.
  TODO ObjC only
  '''

  # 1
  res = lldb.SBCommandReturnObject()

  # 2
  interpreter = debugger.GetCommandInterpreter()
  target = debugger.GetSelectedTarget()
  frame = thread.GetSelectedFrame()
  parent_function_name = frame.GetFunctionName()

  # 3
  expression = 'expression -lobjc -O -- $arg1'

  # 4
  interpreter.HandleCommand(expression, res)

  # 5
  if res.HasResult():
    # 6
    output = '{}\nbreakpoint: '\
      '{}\nobject: {}\nstopped: {}'.format(
        '*' * 80,
        function_name,
        res.GetOutput().replace('\n', ''),
        parent_function_name)
    return output
  else:
    # 7
    return None
```

以下是它的作用：

1.  你首先实例化一个新的 `SBCommandReturnObject`。你已经在你的主要函数中见过这个类作为 `result` 参数。然而，你在这里创建自己的实例，因为你将使用此实例来评估和修改表达式。一个典型的 `po "something"` 会产生输出，包括两个换行符，直接输出到控制台。你需要在它输出到控制台之前获取此输出并删除那些换行符……因为你就是这么花哨。在第 24 章“使用 SBValue 和内存进行脚本桥接”中，你将探索一种更干净的替代方案来评估代码和获取输出，但目前你将利用现有的 `SBCommandReturnObject` 类知识。

2.  你获取一些变量以供以后使用。

3.  在这里，你创建要执行的表达式，该表达式使用 LLDB 创建的虚拟寄存器打印出返回值。

    这是必需的，因为你无法知道此脚本是在 watchOS、iOS、tvOS 还是 macOS 设备上运行，因此你需要让 LLDB 决定使用哪个寄存器。记住，你还需要使用 Objective-C 上下文，因为 Swift 会向你隐藏寄存器。

4.  最后，你通过调试器的命令解释器 `SBCommandInterpreter` 执行表达式。此类解释你的命令，但允许你控制输出的去向，而不是立即将其管道传输到 stderr 或 stdout。

5.  一旦 `HandleCommand` 执行完毕，表达式的输出现在应该位于 `SBCommandReturnObject` 实例中。然而，确保返回对象确实 The request was rejected because it was considered high risk


这是一个你可以随时使用的有趣工具。例如，你可以创建一个精心设计的正则表达式断点，以便在任何应用程序（无论是否由你拥有）中每次创建`NSURL`时触发。例如，你可以尝试：

```
(lldb) bar NSURL(\(\w+\))?\ init
```

之所以需要这种“奇怪”的语法，是因为`NSURL`的许多初始化方法都位于分类中。或者，你也可以将此脚本用于 Core Data 对象的某个有问题的 getter 方法，该方法返回了异常值。

## 关键点

*   使用`lldb.SBDebugger`作为你的入口，以在 LLDB 脚本中访问其他重要对象。

*   你可以使用`lldb.SBDebugger`上的`GetSelectedTarget()`方法来获取`lldb.SBTarget`，即正在执行和调试的代码。

*   当你想了解内存和线程信息时，需要查阅`lldb.SBProcess`类。

*   栈帧和单步调试逻辑来自`lldb.SBThread`类。

*   `lldb.SBFrame`类让你能够访问 LLDB 暂停代码时作用域内的所有变量。

*   `lldb.SBModule`类让你能够访问代码的所有已加载依赖项。

*   大多数脚本桥接类都有间接方法，可用于获取其他类的句柄。

*   你在`(lldb)`提示符下使用过的所有命令，在脚本桥接中都有对应的方法和函数。

*   除了阅读 LLVM 的 Python 参考文档外，还可以在 LLVM 论坛上搜索“未公开”和有用的笔记。

*   随着你的脚本变得越来越复杂，别忘了不时插入断点并使用`pdb`来检查你的进度。

## 接下来该怎么做？

你已经开始着手创建具有真实世界复杂性的 Python LLDB 脚本。在下一章中，你将进一步扩展这个脚本，并添加一些很酷的选项来自定义它。

但现在，尽情玩转这个`bar`脚本吧！将 LLDB 附加到模拟器中运行的一些应用程序上，尝试使用这个命令。试试前面提到的`NSURL`初始化或`NSURLRequest`初始化断点。

一旦你对此感到厌倦，可以通过检查`-[NSManagedObject valueForKey:]`的返回值来看看哪些对象正在使用 Core Data，或者通过在`initWithCoder:`方法上设置断点来查看从 nib 或 storyboard 创建的所有项目。

# 第 23 章：带选项和参数的脚本桥接

当你创建自定义调试命令时，通常会希望根据提供给命令的选项或参数来微调功能。一个只能以一种方式完成工作的自定义 LLDB 命令是乏味的“一招鲜”。

在本章中，你将探索如何将可选参数（即选项）以及参数（*预期*的参数）传递给你的自定义命令，以改变自定义 LLDB 脚本中的功能或逻辑。

你将继续使用上一章创建的`bar`（“break-after-regex”）命令。在本章中，你将通过添加处理脚本中选项的逻辑来完成`bar`命令。

到本章结束时，`bar`命令将具备处理以下可选参数的逻辑：

*   *非正则表达式搜索*：使用`-n`或`--non_regex`选项将使`bar`命令改用非正则表达式断点搜索。此选项*不会*接受任何额外参数。

*   *按模块过滤*：使用`-m`或`--module`选项将仅在该特定模块中搜索断点。此选项将需要一个额外的参数来指定模块的名称。

这将是一个内容密集但有趣的章节。确保你备足了咖啡因！

## 设置

如果你已经完成了上一章并且你的`bar`命令正在工作，那么你可以继续使用该脚本并忽略此部分。否则，请转到本章资源中的*starter*文件夹，并将`BreakAfterRegex.py`文件复制到你的`~/lldb`文件夹中。确保你的`~/.lldbinit`文件包含以下行（你应该在上一章中已经添加过）：

```
command script import ~/lldb/BreakAfterRegex.py
```

如果你对这个命令是否成功加载到 LLDB 中有任何疑问，只需在终端中启动一个新的 LLDB 实例：

```
lldb
```

然后检查`bar`命令的帮助文档字符串：

```
(lldb) help bar
```

![](img/img103.png)

如果出现错误，则表示未成功加载。然而，即使加载成功，你也不会得到一些非常有用的帮助信息。你现在就要修复这个问题。记得在本书前面，你添加了`-h`和`-H`标志来添加一些帮助字符串。另一种添加帮助文本的方法是使用*文档字符串*。在`BreakAfterRegex.py`中，在`def breakAfterRegex(debugger, command, result, internal_dict):`这一行之后、第一行代码之前添加以下内容：

```
 '''Creates a regular expression breakpoint and adds it.
  Once the breakpoint is hit, control will step out of the current
  function and print the return value. Useful for stopping on
  getter/accessor/initialization methods
  '''
```

现在，保存你的工作并重启`lldb`，然后再次运行`help bar`。你现在应该能看到你那漂亮、更健壮的帮助文本了。

### RWDevCon 项目

在本章中，你将使用一个名为*RWDevcon*的应用程序。

![](img/img104.png)

这个应用程序是几年前 RWDevCon 会议（[`www.rwdevcon.com/`](https://www.rwdevcon.com/)）的配套应用。

对于这个项目，我从提交`84167c68`分叉而来，该提交可以在*starter*文件夹中找到。不过，你也可以在 GitHub（[`github.com/kodecocodes/RWDevCon-App`](https://github.com/kodecocodes/RWDevCon-App)）上获取一个更新（尽管仍然有些古老）的版本。

导航到*starter*文件夹，然后打开、构建并运行此应用程序。四处看看，熟悉一下这个项目。

无需探索任何源代码。借助`bar`命令，你将能够通过智能断点查询来探索不同的感兴趣项。

但在我们这样做之前，让我们先谈谈如何让这个 bar 命令变得更加强大。

## optparse Python 模块

LLDB Python 脚本的妙处在于你可以利用 Python 及其模块的全部威力。

Python 附带了三个值得注意的模块，在解析选项和参数时值得研究：`getopt`、`optparse`和`argparse`。

`getopt`有点底层，而`optparse`由于在 Python 2.7 之后已被弃用，所以正在逐步淘汰。不幸的是，`argparse`主要是为与 Python 的`sys.argv`配合使用而设计的——而你的 Python LLDB 命令脚本无法直接访问它。这意味着`optparse`将是你的首选。Facebook 的 Chisel、Apple 自己的自定义 LLDB 脚本以及我都使用这个模块。所以，它可以说是解析参数的事实标准。;]

`optparse`模块允许你定义一个`OptionParser`类型的实例，这是一个负责解析所有参数的类。为了使这个类工作，你需要声明你的命令支持哪些参数和选项。这是合理的，因为可选参数可能接受也可能不接受该特定选项的额外值。

简要看一下一个例子。考虑以下内容：

```
some_command woot -b 34 -a "hello world"
```

该命令名为`some_command`。但传递给此命令的参数和选项是什么？

如果你没有给解析器任何上下文，那么这个语句是模糊的。解析器不知道`-b`或`-a`选项是否应该为该选项接受参数。例如，解析器可能认为该命令传递了三个参数：`['woot', '34', 'hello world']`，以及两个没有参数的选项`-b`、`-a`。然而，如果解析器期望`-b`和`-a`接受参数，那么解析器会给你参数`['woot']`，`-b`选项的值为`'34'`，`-a`选项的值为`'hello world'`。



让我们进一步探讨 `optparse`，看看如何用它来处理类似的情况。

## 添加无参数选项

既然你已经了解了如何告知解析器预期的参数，现在是时候添加第一个选项了。这个选项将改变 `bar` 命令的功能，使其在不使用正则表达式的情况下应用 `SBBreakpoint`，而是使用普通表达式。

这个参数将由一个 Python `布尔` 值支持，因此此选项不需要参数。该选项的存在（或不存在）就是你确定 `布尔` 值所需的全部信息。如果参数存在，则为 `True`。否则，为 `False`。

值得注意的是，一些脚本作者会设计一个选项，该选项会鼓励使用一个 `布尔` 选项，该选项明确要求一个布尔值参数，并在未提供该选项时默认为 `True` 或 `False`。

例如，以下命令接受一个无参数的选项 `-f`：

```
some_command -f
```

这将变成：

```
some_command -f true
```

这并不是我的风格。但如果你正在为更广泛的受众构建脚本，你可能需要考虑这个设计决策，因为它给了用户更明确的意图。

好了，闲聊到此为止。让我们开始实现这个解析器。

打开 `BreakAfterRegex.py`，在文件顶部 `import lldb` 行之前或之后添加以下 `import` 语句：

```
import optparse
import shlex
```

`optparse` 模块之前已经介绍过，它包含 `OptionParser` 类，用于解析传递给你的命令的任何额外输入。

`shlex` 模块有一个很好的 Python 函数，可以方便地为你拆分传递给命令的参数，同时保持字符串参数完整。它的行为与 shell（如 `bash` 或 `zsh`）相同。

例如，考虑以下 Python 代码：

```
import shlex
command = '"hello world" "2nd parameter" 34'
shlex.split(command)
```

这将产生以下输出：

```
['hello world', '2nd parameter', '34']
```

这返回一个包含已解析 Python `字符串` 的 Python `列表`。

如果你按空格拆分，那么列表的前两项将是 `"hello` 和 `world"`。这显然不是预期的结果。这展示了 `shlex` 的强大之处。

但在你使用这个 `split` 方法之前，你需要先创建解析器本身。转到 `BreakAfterRegex.py` 的最底部，添加以下方法：

```
def generateOptionParser():
  '''Gets the return register as a string for lldb
    based upon the hardware
  '''
  usage = "usage: %prog [options] breakpoint_query\n" +\
          "Use 'bar -h' for option desc"
  # 1
  parser = optparse.OptionParser(usage=usage, prog='bar')
  # 2
  parser.add_option("-n", "--non_regex",
                    # 3
                    action="store_true",
                    # 4
                    default=False,
                    # 5
                    dest="non_regex",
                    # 6
                    help="Use a non-regex breakpoint instead")
  # 7
  return parser
```

让我们逐个参数分解：

1.  你正在创建 `OptionParser` 实例，并为其提供 `usage` 参数和 `prog` 参数。如果你搞砸了，给解析器一个它不知道如何处理的参数，`usage` 将会显示。`prog` 选项用于指定程序的名称。我总是包含它，因为它解决了一个奇怪的小问题，让你可以运行 `-h` 或 `--help` 选项来获取自定义命令的所有支持选项。如果 `prog` 参数不在里面，`-h` 命令将无法正常工作。这是生活中的一个小谜团。:]

2.  这一行（以及接下来的四行非注释代码）将 `--non_regex` 或 `-n` 参数添加到 `parser`。

3.  `action` 参数描述了当提供此参数时应执行的操作。`"store_true"` 告诉解析器，当提供此选项时，存储 Python 布尔值 `True`。

4.  `default` 参数表示初始值将为 `False`。如果未给出此选项，这将是该值。

5.  `dest` 参数将确定属性的名称 `non_regex`，当 `OptionParser` 解析你的输入时，你将赋予该属性此名称。

正如你稍后将看到的，`parse_args` 方法生成一个 Python 元组，其中包含一个选项列表（称为 `options`）和一个参数列表（称为 `args`）。`options` 变量现在将包含 `non_regex` 属性。

6.  `help` 将为你提供帮助文档。你可以通过 `--help` 选项获取所有参数及其信息。例如，当这在 `bar` 命令中正确设置后，你只需输入 `bar -h` 即可查看所有选项及其功能的列表。

7.  一旦你创建了 `OptionParser` 并添加了 `-n` 选项，你就返回了 `OptionParser` 的实例。

你刚刚创建了一个方法，该方法将生成你需要开始解析这些参数的 `OptionParser` 实例。现在是时候使用它了。

跳回到 `breakAfterRegex` 函数的开头。删除以下两行：

```
target = debugger.GetSelectedTarget()
breakpoint = target.BreakpointCreateByRegex(command)
```

然后，在它们的位置添加以下代码：

```
# 1
command = command.replace('\\', '\\\\')
# 2
command_args = shlex.split(command, posix=False)

# 3
parser = generateOptionParser()

# 4
try:
  # 5
  (options, args) = parser.parse_args(command_args)
except:
  result.SetError(parser.usage)
  return

target = debugger.GetSelectedTarget()

# 6
clean_command = shlex.split(args[0])[0]

# 7
if options.non_regex:
  breakpoint = target.BreakpointCreateByName(
                      clean_command)
else:
  breakpoint = target.BreakpointCreateByRegex(
                      clean_command)

# The rest remains unchanged
```

确保你的缩进正确！这应该缩进两个空格，或者你选择的任何单个制表符宽度，因为它都是函数的一部分。

以下是该代码的功能：

1.  当你将输入解析到 `OptionParser` 时，它会将斜杠解释为转义字符。例如，`"\'"` 被解释为仅 `"'"`。这意味着你需要转义命令中的任何反斜杠字符。

2.  正如你在前面的章节中所学到的，传递给自定义 LLDB 脚本的 `command` 参数是一个 Python `字符串`，其中包含传递给你的参数的所有输入。你将把这个变量传递给 `shlex.split` 方法，以获得一个包含 Python `字符串` 的 Python `列表`。此外，还有 `posix=False`，它有助于处理任何包含特殊字符（如破折号）的输入；否则，`OptionParser` 会错误地认为这是一个正在传递的选项。这很重要，因为 Objective-C 的实例方法中有破折号，所以你不希望破折号被错误地解释为选项！

3.  使用新创建的 `generateOptionParser` 函数，你创建一个解析器来处理命令的输入。

4.  解析输入可能容易出错。Python 处理错误的通常方法是抛出异常。毫不奇怪，`optparse` 在发现错误时会抛出异常。如果你不在脚本中捕获异常，LLDB 将会崩溃，这也会导致进程崩溃！因此，解析被包含在一个 try-except 块中，以防止 LLDB 因错误输入而崩溃。

5.  `OptionParser` 类有一个 `parse_args` 方法。你将 `command_args` 变量传递给此方法，并将收到一个元组作为返回。这个元组由两个值组成：`options`，包含所有选项参数，目前只有 `non_regex` 选项。元组的另一半包含所有 `args`，由解析器解析的任何其他输入组成。



6.  你正在获取第一个捕获的参数（断点查询），并将其赋值给名为 `clean_command` 的变量。还记得第 2 点中提到的 `posix=False` 吗？该逻辑会保留捕获参数周围的引号，从而保留你精确的语法。如果没有 `posix=False`，你本可以使用 `args[0]`，但那样你就无法在正则表达式查询中使用转义反斜杠字符，从而丧失了正则表达式的强大功能。

7.  你正在启用第一个选项！你正在检查 `options.non_regex` 的真值。如果为 `True`，你将执行 `SBTarget` 中的 `BreakpointCreateByName` 方法来实现非正则表达式断点。如果 `non_regex` 为 `False`，那么你的脚本将使用正则表达式搜索。同样，你只需在 `bar` 命令的输入中添加 `-n`，即可使 `non_regex` 为 `True`。

### 测试你的第一个选项

代码部分到此为止。现在来测试这个脚本。

不要使用你在前面章节中用过的 `reload_script` 命令，尝试一种你可能会喜欢的替代策略来重新加载脚本。

跳转到 Xcode 并创建一个新的符号断点。

确保选中了 *断点导航器* 选项卡，然后找到左下角那个孤零零的 *+* 图标。然后选择 *符号断点…*。或者，对于你们这些酷小孩，按下 **Command-Control-**

在 *符号* 部分输入 `getenv`。

添加 *两个操作*。第一个操作添加以下命令：

```
br dis 1
```

点击 *+* 图标添加第二个操作。在此操作中，添加你的 `bar` 命令：

```
bar -n "-[NSUserDefaults(NSUserDefaults) objectForKey:]"
```

最后选择 *在评估操作后自动继续*。

一切就绪后，你的符号断点应如下所示：

![](img/img105.png)

你能弄清楚你刚刚做了什么吗？你创建了一个针对 `getenv` C 函数的符号断点。如果我想在“我的”代码开始执行之前，或者在逆向工程一个应用程序之前设置断点或运行一些脚本，这是一个很好的选择，可以在 LLDB 中钩住任何你想要的自定义命令逻辑。

我不喜欢在 `main` 中这样设置断点，因为很多可执行文件都包含 `main` 函数，而且主可执行文件的 `main` 符号在生产构建中可能会被剥离。我们知道 `getenv` 肯定会被命中，并且会在我的代码开始运行之前被命中。

那么那些操作呢？第一个操作表示要移除那个 `getenv` 断点。你不是在删除它；你只是在禁用它。这是理想的，因为 `getenv` 会被频繁调用，你需要在设置好 LLDB 逻辑后移除这个断点。之所以使用 *1*，是因为这个断点是本次会话中创建的第一个断点，它会在运行一次后禁用这个符号断点。

之后，你正在 `NSUSerDefaults` 的 `objectForKey:` 方法上创建一个非正则表达式断点。我们期望这个方法返回一个 `id` 或 `nil`，所以让我们看看这个 RWDevCon 应用正在读取（或写入）我们的 `NSUserDefaults` 什么内容。

构建并运行应用程序。

如果你还没有深入研究这个应用，你可能会得到很多 `nil` 值。这意味着这个方法肯定被这个应用中的某些代码读取了。继续点击 Xcode 中的恢复按钮，或者在 `(lldb)` 控制台中输入 `c` 或 `continue`，直到你最终到达应用的主视图。

![](img/img106.png)

点击任何一个工作坊以调出详细视图控制器。持续恢复应用，直到详细视图出现。

在继续之前，按 *Command-K* 清除 LLDB 窗口。

从那里，点击 *添加到我的日程表*，同时留意控制台输出。

![](img/img107.png)

再恢复应用几次，直到你能看到有一个对象被添加到 `NSUserDefaults` 中，并且与 `When` 时间匹配。

## 添加带参数的选项

你已经学会了如何添加一个不需要参数的选项。现在你将添加另一个需要参数的选项。下一个选项将是 `--module` 选项，用于指定你想将正则表达式查询限制在哪个模块内。

这与 `breakpoint set` 的 `-s` 或 `--shlib` 选项非常相似，该选项期望在选项后立即提供模块名称。你在第 4 章“在代码中停止”中探索过这个。

在 *BreakAfterRegex.py* 脚本中，跳回到 `generateOptionParser` 函数，并在 `return parser` 之前添加以下代码：

```
# 1
parser.add_option("-m", "--module",
                  # 2
                  action="store",
                  # 3
                  default=None,
                  # 4
                  dest="module",
                  help="Filter a breakpoint by only searching within a specified Module")
```

1.  你正在向 OptionParser 实例添加一个新选项 `-m` 或 `--module`。

2.  在之前的选项中，`action` 是 `"store_true"`；这次是 `"store"`。这意味着这个选项需要一个参数。

3.  这个参数的默认值是 `None`。

4.  这个属性的名称将是 `module`。

跳回到 `breakAfterRegex` 函数，找到以下几行：

```
if options.non_regex:
  breakpoint = target.BreakpointCreateByName(clean_command)
else:
  breakpoint = target.BreakpointCreateByRegex(clean_command)
```

将 `options.module` 作为第二个参数添加到这两个函数中。

```
if options.non_regex:
  breakpoint = target.BreakpointCreateByName(clean_command, options.module)
else:
  breakpoint = target.BreakpointCreateByRegex(clean_command, options.module)
```

那么这是如何工作的呢？让我们现在打印出 `BreakpointCreateByRegex` 的方法签名。在 LLDB 中输入以下内容：

```
(lldb) script help (lldb.SBTarget.BreakpointCreateByRegex)
```

这将转储该函数的少量文档。虽然这个方法没有帮助文档，但它确实给出了其方法签名的列表。

![](img/img108.png)

以下签名值得讨论：

```
BreakpointCreateByRegex(SBTarget self, str symbol_name_regex, str module_name=None) -> SBBreakpoint
```

注意最后一个参数：`module_name=None`。它是一个可选参数的事实意味着，如果你不提供参数，`module_name` 将取值为 `None`。这意味着当 `OptionParser` 实例解析选项时，你可以将 `options.module` 传入 `BreakpointCreateByRegex` 方法，因为 `options.module` 的默认值将是 `None`，这与不提供额外参数相同。

是时候测试一下了。在你的脚本中保存你的工作。跳转到 Xcode 并修改那个 `getenv` 符号断点。将第二个操作替换为以下代码行：

```
bar @objc.*.init -m RWDevCon
```

确保 `'Con'` 中的 `'C'` 是大写的！另外，还记得第一个操作 `br dis 1` 吗？它每次都会禁用断点，所以别忘了勾选左上角的框以“启用符号断点”。在 `RWDevCon` 模块中没有对 `-NSUserDefaults(NSUserDefaults) objectForKey:]` 的引用，所以我们需要尝试一个不同的断点。

![](img/img109.png)

这将为所有被 Swift 对象子类化的 Objective-C 对象创建一个正则表达式断点，并在其初始化器上设置断点。你正在将此断点查询过滤为仅在 *RWDevCon* 模块内搜索断点。

运行应用程序并查看所有被 Swift 对象子类化的 Objective-C 对象。

快速查看输出。在显示主视图之前，持续恢复应用，让它处理所有类。你会得到很多 `__ObjC.NSEntityDescription` 的命中。这一定意味着有一些用 Swift 编写的 CoreData 逻辑，对吧？

没错！



持续恢复应用程序，直到它开始从 CoreData 存储中加载 `Session` 对象。注意，堆栈跟踪中最后一个 Swift 帧在列表中相当靠后，在截图中是第 22 个。现在，从中挑选任意一个你喜欢的 `Session` 对象。

![](img/img110.png)

将地址复制到剪贴板。

在将地址粘贴到命令之前，让我们先转储这个 `Session` 类实现的所有方法。由于它是一个 Objective-C 子类，你可以使用之前创建的所有内省命令。

在 LLDB 中输入以下内容：

```
(lldb) methods Session
```

如果你在之前的章节中没有创建 `methods` 命令，请记住它只是使用了私有的 `_shortMethodDescription` 内省辅助方法。你可以输入完整内容：

```
(lldb) expression -lobjc -O -- [Session _shortMethodDescription]
```

这将转储 Objective-C 运行时所知的 `Session` 类实现的所有方法。请注意，我说的是 *Objective-C 运行时*。如果这个类继承自 `NSObject`，那么它可能还实现了 Objective-C 运行时甚至不知道的 Swift 方法！

当然，你可以通过将 "Session" 替换为你之前复制的内存地址，在有效的 `Session` 实例上执行这些方法中的任何一个。

![](img/img111.png)

这只是常规提醒：在闪亮的 SwiftUI 和 Swift 代码之下，仍然有大量的 Objective-C 代码和对象。

## 关键点

*   在 Python `def` 开头放置一些帮助文本，并用 `'''` 引号括起来，将被视为函数的文档。当你运行 `help <my_function>` 时，会显示此文档。

*   Python 中的 `optparse` 模块已弃用，但仍与 `lldb` 模块广泛使用。请留意官方切换到 `argparse`，但目前尚未发生。

*   `shlex` 词法分析器提供了 `.split` 和 `.join` 命令，你可以使用它们来操作传递给函数的参数，以你作为 shell 用户所期望的方式处理它们。例如，当传递包含空格的字符串时，你可以用引号括起来。

*   解析器的 `.add_option` 命令允许你为该选项提供默认值和帮助文本。

*   在 `getenv` 或 `main` 中设置符号断点是每次代码运行时设置 `lldb` 命令和断点的常用技术。你也可以用它为特定项目创建 `.lldbinit` 类型的文件。

## 接下来去哪里？

这相当密集，但你已经学会了如何将选项合并到你自己的 Python 脚本中。

在极不可能的情况下，如果你在阅读本章后仍有精力，你应该为 `bar` 命令实现某种回溯选项。在调试时，有很多次我希望我知道一个有趣对象的堆栈跟踪！

然而，添加这样的选项并使用 `.HandleCommand` 执行代码很快就会变得乏味。在下一章中，你将看到如何使用 `SBValue` 与代码中的对象进行交互。

# 第 24 章：使用 SBValue 和内存进行脚本桥接

到目前为止，在评估 JIT 代码（即通过你的 Python 脚本执行的 Objective-C、Swift、C 等代码）时，你使用了一小组 API 来评估代码。

例如，你使用了 `SBDebugger` 和 `SBCommandReturnObject` 的 `HandleCommand` 方法来评估代码。`SBDebugger` 的 `HandleCommand` 直接输出到 `stderr`，而你对 `SBCommandReturnObject` 结果的最终位置有更多控制。一旦评估完成，你必须手动解析返回输出以获取任何感兴趣的内容。这种对 JIT 代码输出的手动搜索有点不雅观，并阻碍你制作任何有用且复杂的东西。没有人喜欢字符串类型的东西！

所以，是时候了解 lldb Python 模块中的另一个类 `SBValue`，以及它如何简化 JIT 代码输出的解析了。打开本章 `starter` 文件夹中名为 `Allocator` 的 Xcode 项目。这是一个简单的应用程序，它根据文本字段的输入动态生成类。

![](img/img112.png)

这是通过获取文本字段中的字符串并将其用作 `NSClassFromString` 函数的输入来实现的。如果返回一个有效的类，则使用普通的 `init` 方法初始化它。否则，它会生成一个错误。

构建并运行该应用程序。你将不会对该项目进行任何修改，但你将通过 `SBValue` 以及通过 LLDB 使用指针手动探索内存中的对象布局。

## 内存布局之旅

为了真正欣赏 `SBValue` 类的强大功能，你将探索 Allocator 应用程序中三个独特对象的内存布局。你将从一个 Objective-C 类开始，然后探索一个没有超类的 Swift 类，最后探索一个继承自 `NSObject` 的 Swift 类。

这三个类都有三个属性，顺序如下：

*   一个名为 `eyeColor` 的 `UIColor`。

*   一个语言特定的字符串（`String`/`NSString`），名为 `firstName`。

*   一个语言特定的字符串（`String`/`NSString`），名为 `lastName`。

这些类的每个实例都使用相同的值初始化。它们是：

*   `eyeColor` 将是 `UIColor.brown` 或 `[UIColor brownColor]`，具体取决于语言。

*   `firstName` 将是 `"Derek"` 或 `@"Derek"`，具体取决于语言。

*   `lastName` 将是 `"Selander"` 或 `@"Selander"`，具体取决于语言。

### Objective-C 内存布局

你将首先探索 Objective-C 类，因为它是这些对象在内存中布局的基础。跳转到 `DSObjectiveCObject.h` 并查看它。以下是供你参考的内容：

```
@interface DSObjectiveCObject : NSObject

@property (nonatomic, strong) UIColor *eyeColor;
@property (nonatomic, strong) NSString *firstName;
@property (nonatomic, strong) NSString *lastName;

@end
```

如前所述，有三个属性：`eyeColor`、`firstName` 和 `lastName`，顺序如上。

跳转到实现文件 `DSObjectiveCObject.m` 并查看它，以了解初始化此 Objective-C 对象时发生的情况：

```
@implementation DSObjectiveCObject

- (instancetype)init
{
  self = [super init];
  if (self) {
    self.eyeColor = [UIColor brownColor];
    self.firstName = @"Derek";
    self.lastName = @"Selander";
  }
  return self;
}
@end
```

没什么太疯狂的。属性将被初始化为上面刚刚描述的值。

当它编译时，这个 Objective-C 类实际上看起来像一个 C 结构体。编译器创建一个类似于以下伪代码的结构体：

```
struct DSObjectiveCObject {
  Class isa;
  UIColor *eyeColor;
  NSString *firstName
  NSString *lastName
}
```

注意 `Class isa` 变量作为第一个参数。这是 Objective-C 类被视为 Objective-C 类的魔力所在。这个 `isa` 值始终是对象实例内存布局中的第一个值，并且是指向该对象所属类的指针。之后，属性按照它们在源代码中出现的顺序添加到此结构体中。

让我们通过 LLDB 来实际看看这一点。执行以下步骤：

1.  确保在 `UIPickerView` 中选择了 `DSObjectiveCObject`。

2.  点击 `Allocate Class` 按钮。

3.  一旦引用地址出现在控制台中，将该地址复制到剪贴板。

4.  暂停执行并打开 LLDB 控制台窗口。

![](img/img113.png)

`DSObjectiveCObject` 的一个实例已经创建。你现在将使用 LLDB 来深入探索这个对象内容的偏移量。

从控制台输出中复制内存地址，并确保 `po` 它会给你一个有效的引用（例如，你不是在打印此地址时停在 Swift 帧上）。

在我的情况下，我得到了指针 `0x600000031f80`。一如既往，你的会有所不同。通过 LLDB 打印出地址：



```
(lldb) po 0x600000031f80
```

你应该会得到类似如下的输出：

```
<DSObjectiveCObject: 0x600000031f80>
```

由于这可以被视为一个 C 结构体，你将开始深入探究这个指针内容的偏移量。

在 LLDB 控制台中，输入以下内容（将指针替换为你自己的）：

```
(lldb) po object_getClass(0x600000031f80)
```

这将给你 `isa` 类的值，因此也就是对象的类型。你不能直接引用 `isa` 指针，因为它并不存在为一个普通的指针。相反，你必须通过 `object_getClass` 函数来获取 `isa` 指针。

大约在 2012 年左右，当苹果真正开始将 64 位作为未来方向时，有人注意到 `isa` 指针中有大量空间永远不会被使用。因此，以优化的名义，它被重新利用了。现在，关于实例的元数据被编码在以前未使用的位中。你可以查看 [objc-object.h](https://opensource.apple.com/source/objc4/objc4-818.2/runtime/objc-object.h.auto.html) 的头文件，看看它们是如何被使用的。诸如引用计数、对象当前是否正在被释放、是否有关联对象等等信息都被编码在这些位中。所有这些都说明了一点：当你想查看一个对象的类时，请使用 `object_getClass` 而不是 `isa`。

你应该会看到这个输出：

```
DSObjectiveCObject
```

正如预期的那样，这是类对象的描述。

让我们看看另一种查看此内存的方式。使用 `x` 命令（即 `examine`，源自 GDB 中该命令的流行用法）跳转到起始指针，然后 `po` 它。输入以下内容：

```
(lldb) x/gt 0x600000031f80
```

这个命令表示以下含义：

*   检查内存 (`x`)

*   打印出一个*巨型*字的大小（64 位，或 8 字节） (`g`)

*   最后，以二进制格式化它 (`t`)。

假设你只想以二进制形式查看此位置的第一个字节，你可以输入 `x/bt 0x600000031f80`。这将被解释为检查 (`x`)，一个字节 (`b`)，以二进制格式 (`t`)。`examine` 命令绝对是探索内存时工具箱中必备的命令之一。

你将看到以下输出（或者至少是类似的输出，因为你的值会不同）：

```
0x600000031f80: 0b0000000100000000000000000000000100000100101110111100111101010001
```

这为你提供了内存地址 `0x600000031f80` 处的值，即所有那些 isa 元数据。你可以交叉引用 `objc-object` 头文件来解码所有内容，但这留给你作为练习。

让我们再深入一点，看看 `eyeColor` 属性。在 LLDB 控制台中：

```
(lldb) po *(id *)(0x600000031f80 + 0x8)
```

这表示“从 `0x600000031f80`（或等效地址）开始，向上移动 8 字节，并获取此指针指向的内容。”你将得到以下输出：

```
UIExtendedSRGBColorSpace 0.6 0.4 0.2 1
```

我是如何得到数字 8 的？在 LLDB 中试试这个：

```
(lldb) po sizeof(Class)
```

`isa` 变量的类型是 `Class`。因此，通过知道 `Class` 的大小，你就知道它在结构体中占用了多少空间，从而知道 `eyeColor` 的偏移量。

*注意*：在使用 64 位架构（x64 或 ARM64）时，所有指针都是 8 字节。此外，`Class` 类本身是一个指向 C 结构体的指针，该结构体未在头文件中定义。这意味着在 64 位架构中，你只需在不同指针之间跳转 8 字节即可！

有些类型的字节大小不同，例如 `int`、`short`、`bool` 等，编译器可能会填充内存以适应预定义的大小。不过，现在无需担心这一点，因为这个 `DSObjectiveCObject` 类只包含指向 `NSObject` 子类的指针，以及 `isa` 变量中保存的元数据。

继续前进。在 LLDB 中将偏移量再增加 8 字节：

```
(lldb) po *(id *)(0x600000031f80 + 0x10)
```

你再加 8 得到十六进制的 0x10（或十进制的 16）。你将得到 `@"Derek"`，这是 `firstName` 属性的内容。再增加 8 字节以获取 `lastName` 属性：

```
(lldb) po *(id *)(0x600000031f80 + 0x18)
```

你将得到 `@"Selander"`。很酷，对吧？让我们直观地回顾一下你刚才所做的，以加深理解：

![](img/img114.png)

你从一个指向 `DSObjectiveCObject` 实例的基地址开始。对于这个特定示例，起始地址是 `0x600000031f80`。你首先解引用这个指针，得到 `isa` 元数据，然后以 8 字节的偏移量跳转到下一个 Objective-C 属性，解引用该偏移量处的指针，将其转换为 `id` 类型，并输出到控制台。

深入探究内存是一种有趣且具有指导意义的方式，可以了解幕后发生的事情。这让你更加欣赏 `SBValue` 类。但你还没有到讨论 `SBValue` 类的时候，因为你还有两个类要探索。第一个是没有超类的 Swift 类，第二个是继承自 `NSObject` 的 Swift 类。你将首先探索没有超类的 Swift 对象。

### 没有超类的 Swift 内存布局

*注意*：值得一开始就提出来：Swift 仍在不断演进。尽管 Swift 在版本 5 中实现了 ABI 稳定性，在版本 5.1 中实现了模块稳定性，但随着 Swift 开始支持其他 CPU 和操作系统，事情仍在不断变化和发展。因此，如果你发现某些东西发生了变化，请务必查看论坛，因为我们都会进行调整。

是时候探索一个没有超类的 Swift 类了！在 Allocator 项目中，跳转到 `ASwiftClass.swift` 并查看 The request was rejected because it was considered high risk


本文档摘自 [`github.com/apple/swift/blob/master/stdlib/public/core/StringObject.swift`](https://github.com/apple/swift/blob/main/stdlib/public/core/StringObject.swift)。

在 64 位平台上，小字符串具有以下逐字节布局。当存储在内存中（小端序）时，其第一个字符（‘a’）位于最低地址，而其顶部半字节和计数位于最高地址。

```
┌───────────────┬─────────────────────────────┐
│ _countAndFlags                │ _object                                     │
├─┬─┬─┬─┬─┬─┬─┬─┼─┬─┬──┬──┬──┬──┬──┬──────────┤
│ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │ 10 │ 11 │ 12 │ 13 │ 14 │     15     │
├─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼──┼──┼──┼──┼──┼──────────┤
│ a │ b │ c │ d │ e │ f │ g │ h │ i │ j │ k  │ l  │ m  │ n  │ o  │ 1x10 count │
└─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴──┴──┴──┴──┴──┴──────────┘
```

从文档中可以看出，如果一个普通字符串能放入 16 字节的空间，它就会被直接存储，最后一个字节是长度计数。然而，如果它多了一个字节，或者是 Unicode 或某种“特殊”格式，它就会神奇地以不同的方式存储。再次参考 `StringObject` 文档：

所有非小字符串形式共享另一半位（即非对象位）的相同结构，该结构是一个包含代码单元计数和各种性能标志的字。高 16 位是非必要的标志；这些对于正确操作并非关键，但它们可能提供额外的保证，以允许更高效的操作或更可靠的运行时错误检测。低 48 位包含代码单元计数（也称为 endIndex）。

```
┌──────┬──────┬──────┬──────┬──────┬──────────┬────────┐
│ b63  │ b62  │ b61  │ b60  │ b59  │  b58:48  │  b47:0 │
├──────┼──────┼──────┼──────┼──────┼──────────┼────────┤
│ ASCII│ NFC  │native│ tail │ UTF8 │ reserved │  count │
└──────┴──────┴──────┴──────┴──────┴──────────┴────────┘
```

因此，对于较大的字符串，或者非 ASCII 或纯 C 字符串，字符串本身存储在其他地方，而这 16 字节只包含一些元数据和指向“真实”字符串的指针。

`String` 结构体的布局使得汇编调用约定相当有趣。如果你将一个 `String` 传递给一个函数，它实际上会传递两个参数（并使用两个寄存器），而不是传递一个指向包含这两个参数的结构体的指针（在一个寄存器中）。不相信我？等你读完这一章后，自己验证一下吧！

回到 LLDB 和跳转到对象。在接下来的部分，你将使用 Xcode 提供的图形工具来筛选内存。记住之前提到的，Xcode 提供的许多调试工具只是 LLDB 的图形化包装。首先，在 *ViewController.swift* 中，在 Swift 类创建之后设置一个 GUI 断点：

```
else if let clsSwift = cls as? ASwiftClass.Type {
  let object = clsSwift.init()
```

你将要检查 `object`，所以确保 GUI 断点设置在这段代码之后，但在当前作用域结束之前。

设置好断点后，确保应用程序正在运行。你将对 `ASwiftClass` 执行与 `DSObjectiveCObject` 完全相同的操作。使用开发者/设计师“认可”的 `UIPickerView` 并选择 *Allocator.SwiftClass*。记住，要正确引用一个 Swift 类（即在 `NSClassFromString` 及类似函数中），你需要在类名前加上模块名，并用句点分隔两者。

点击 *Allocate Class* 按钮，等待你的断点被触发。现在，调整你的 Xcode 窗格，以便你能看到变量视图，并在 *Debug navigator* 中的堆栈跟踪下方留出至少一点空间。接下来，打开 `object` 变量的详细信息。你的屏幕应该看起来像下图：

![](img/img115.png)

`object` 行上的十六进制数字是其内存地址。右键单击内存地址以打开上下文菜单，然后选择 *View memory of* *“object”*。现在，你将看到实际的内存。此时，我通常会调整 Xcode 窗口的大小，使内存显示在合理的位置换行，并且灰色列中的地址有意义。

你会得到类似以下的结果：

![](img/img116.png)

在这里，你可以看到 Xcode 窗口已调整为每行显示 8 个字节，你可以看到：

1.  对象本身的内存地址

2.  `eyeColor` 属性的内存

3.  `firstName` 的内存

4.  `lastName` 的内存

5.  你访问过的所有内存位置的运行列表，以便你可以快速跳回它们。

回想一下之前的内容，在类的第一部分，即 *isa* 变量所在的位置，Apple 现在放置了元数据。你可以看到的一件事是引用计数字节。使用你的 `object` 类型的位置，在 lldb 控制台中输入：

```
exp -l objc -O -- [0x6000002ec400 retain]
```

因为你使用的是 Swift 代码中的 GUI 断点，所以你处于 Swift 上下文中，因此你必须跳转到 Objective-C 上下文。为了好玩，使用向上箭头并再执行几次该命令。现在右键单击 `object` 变量并 *View memory of* *“object”* 以刷新内存映射。如果你已将 Xcode 调整为每行显示 8 个字节，你应该能在第二行的中间看到引用计数。现在执行几次 `release` 命令使其减少：

```
exp -l objc -O -- [0x6000002ec400 release]
```

执行几次 `release` 命令后，再次 *View memory of* *“object”*，它将会改变。哇哦！:]

`eyeColor` 的内存很有趣。`eyeColor` 的值应该在偏移量 `0x10` 处。在本例中，这将是 `0x6000002ec410`。但是请注意，在截图中的变量视图中，`eyeColor` 对象位于 `0x00006000002ec480`。查看偏移量 `0x10`（即 `0x6000002ec410`）处的内存映射，你可以看到实际存储在 `0x10` 偏移量处的是 `UIColor` 所在的“真实”数据的内存地址。这是因为 `UIColor` 是一个类，Swift 使用指针来引用该对象。

回顾变量视图，注意 `firstName` 和 `lastName` 没有内存地址。但是，你可以看到它们分别从基地址偏移 `0x18` 和 `0x28`。因为它们都短于 16 字节，所以它们被内联存储，最后一个半字节是长度。字符串 “Derek” 的计数为 5，“Selander” 的计数为 8。在变量视图中，点击以显示 `firstName` 的详细信息，你会看到 `_guts`，然后是另一个 `_object`，接着是 `_countAndFlagBits` 和 `_object`。`_countAndFlagBits` 和 `_object` 是字符串结构体的两个 8 字节部分。

![](img/img117.png)

事实上，你可以使用第 5 章 “表达式” 中介绍的类型格式化来证明 `_coundAndFlagBits` 的 `UInt64` 就是原始字符串。

### 带有 NSObject 超类的 Swift 内存布局

最后一个。你知道流程，所以我们会加快一点速度，跳过实际的调试会话。

查看 *ASwiftNSObjectClass.swift* 的源代码：

```
class ASwiftNSObjectClass: NSObject {
  let eyeColor = UIColor.brown
  let firstName = "Derek"
  let lastName = "Selander"

  required override init() { }
}
```

它与 `ASwiftClass` 相同，只是它继承自 `NSObject` 而不是无。

那么生成的 C 结构体伪代码有什么不同吗？

```
struct ASwiftNSObjectClass {
  Class isa;
  UIColor *eyeColor;

  struct _StringCore {
    uintptr_t _object;
    uintptr_t rawBits;
  } firstName;

  struct _StringCore {
    uintptr_t _object;
    uintptr_t rawBits;
  } lastName;
}
```

几乎一样！唯一的区别是 `ASwiftNSObjectClass` 实例缺少了偏移量 `0x8` 处的 `refCounts` 变量，内存中的其余布局将是相同的。



让我们跳过调试会话，直接讨论当你尝试`retain`这个类的实例时会发生什么：`refCounts`变量不会被修改。这很合理，因为 Objective-C 有自己不同于 Swift 实现的`retain`/`release`机制。

现在你终于可以看看我一直想向你介绍的`SBValue`类了！希望这个练习能向你展示，为什么在代码中使用像`SBValue`这样的抽象，而不是直接操作数据，在更复杂的 LLDB 脚本中至关重要。

## SBValue

太棒了！是时候谈谈这个超赞的类了。

`SBValue`负责解释来自你 JIT 代码的解析表达式。可以把`SBValue`想象成一个表示，让你能够探索对象内部的成员，就像你之前做的那样，但无需进行那些繁琐的解引用操作。在`SBValue`实例内部，你可以轻松访问结构体的所有成员……呃，我是说，你的 Objective-C 或 Swift 类。

在`SBTarget`和`SBFrame`类中，有一个名为`EvaluateExpression`的方法，它接受你的表达式作为 Python `str`，并返回一个`SBValue`实例。此外，还有一个可选的第二个参数，让你指定代码的解析方式。你将从不使用这个可选参数开始，稍后再探索它。

跳回 LLDB 控制台，确保 Allocator 项目仍在运行。如果它已暂停，请恢复它。之前的 GUI 断点将你置于 Swift 上下文中，而你需要 ObjectiveC 上下文，因此你需要使用 Xcode 的*暂停程序执行*按钮来暂停 Allocator 项目。确保 LLDB 控制台已打开（即程序已暂停），清空控制台并输入以下内容：

```
(lldb) po [DSObjectiveCObject new]
```

你会得到类似以下的输出：

```
<DSObjectiveCObject: 0x61800002eec0>
```

这确保你可以创建一个有效的`DSObjectiveCObject`实例。

这段代码有效，因此你可以将其应用于全局`SBTarget`或`SBFrame`实例的`EvaluateExpression`方法：

```
(lldb) script lldb.frame.EvaluateExpression('[DSObjectiveCObject new]')
```

你会得到通常那种晦涩的输出，显示类名但没有上下文来描述其作用：

```
<lldb.SBValue; proxy of <Swig Object of type 'lldb::SBValue *' at 0x10ac78b10> >
```

你必须使用`print`来获取这些类的上下文：

```
(lldb) script print (lldb.target.EvaluateExpression('[DSObjectiveCObject new]'))
```

你会得到你已习惯的、令人愉快的`debugDescription`。

```
(DSObjectiveCObject *) $2 = 0x0000618000034280
```

*注意*：如果你输入有误，你仍然会得到一个`SBValue`实例，因此请确保打印出的项目是你预期的。例如，如果你输入 JIT 代码有误，你可能会从`SBValue`得到类似`** = <could not resolve type>**`的输出。

你可以通过检查`SBValue`中的`SBError`实例来验证`SBValue`是否成功。如果你的`SBValue`命名为`sbval`，你可以执行`sbval.GetError().Success()`，或者更简单地`sbval.error.success`。`print`是快速查看是否成功的便捷方式。

修改此命令，将其赋值给 Python 上下文中的变量`a`：

```
(lldb) script a = lldb.target.EvaluateExpression('[DSObjectiveCObject new]')
```

现在将 Python `print`函数应用于变量`a`：

```
(lldb) script print (a)
```

再次，你会得到类似以下的输出：

```
(DSObjectiveCObject *) $3 = 0x0000608000033260
```

太好了！你有一个存储在`a`中的`SBValue`实例，并且已经了解了`DSObjectiveCObject`的内存布局。你知道`a`持有一个指向`DSObjectiveCObject`类的`SBValue`指针。

你可以通过使用`SBValue`的`GetDescription()`方法，或者更简单地使用`description`属性来获取`DSObjectiveCObject`类的`description`。

输入以下内容：

```
(lldb) script print (a.description)
```

你会看到类似以下的输出：

```
<DSObjectiveCObject: 0x608000033260>
```

你也可以获取`value`属性，它返回一个包含此实例地址的 Python `String`：

```
(lldb) script print (a.value)
```

这次只显示值：

```
0x0000608000033260
```

复制`a.value`的输出，并确保`po`这个指针能给你原始的、正确的引用：

```
(lldb) po 0x0000608000033260
```

是的：

```
<DSObjectiveCObject: 0x608000033260>
```

如果你想以 Python 数字而不是 Python `str`的形式表示地址，可以使用`signed`或`unsigned`属性：

```
(lldb) script print (a.signed)
```

像这样：

```
106102872289888
```

将数字格式化为十六进制将生成指向此`DSObjectiveCObject`实例的指针：

```
(lldb) p/x 106102872289888
```

你又回到了之前的状态：

```
(long) $5 = 0x0000608000033260
```

### 通过 SBValue 偏移量探索属性

那么塞在那个`DSObjectiveCObject`实例里的属性呢？让我们来探索一下！

使用`SBValue`可用的`GetNumChildren`方法来获取其子项数量：

```
(lldb) script print (a.GetNumChildren())
```

你会得到 4（或者根据 LLDB 版本/运行条件可能为 3，这会隐藏实例的`isa`变量）。

你可以把子项想象成一个数组。有一个特殊的 API 用于遍历类中的子项，叫做`GetChildAtIndex`，这样你就可以在 LLDB 中探索子项 0-3。

子项 0：

```
(lldb) script print (a.GetChildAtIndex(0))
(NSObject) NSObject = {
  isa = DSObjectiveCObject
}
```

子项 1：

```
(lldb) script print (a.GetChildAtIndex(1))
(UICachedDeviceRGBColor *) _eyeColor = 0x0000608000070e00
```

子项 2：

```
(lldb) script print (a.GetChildAtIndex(2))
(__NSCFConstantString *) _firstName = 0x000000010db83368 @"Derek"
```

子项 3：

```
(lldb) script print (a.GetChildAtIndex(3))
(__NSCFConstantString *) _lastName = 0x000000010db83388 @"Selander"
```

每个子项本身都会返回一个`SBValue`，因此如果你愿意，可以进一步探索该对象。以`firstName`属性为例，输入以下内容以仅获取描述：

```
(lldb) script print (a.GetChildAtIndex(2).description)
Derek
```

重要的是要记住 Python 变量`a`是一个指向对象的指针。输入以下内容：

```
(lldb) script (a.size)
8
```

这将打印出一个值，表明`a`长 8 字节。但你想要获取实际内容！幸运的是，`SBValue`有一个`deref`属性，它返回另一个`SBValue`。使用`size`属性探索输出：

```
(lldb) script a.deref.size
```

这将返回值*32*，因为它由`isa`、`eyeColor`、`firstName`和`lastName`组成，每个本身都是 8 字节长，因为它们都是指针。

这是另一种查看`deref`属性作用的方式。探索`SBValue`的`SBType`类（你可以自己查阅）。

```
(lldb) script print (a.type.name)
```

你会得到这个：

```
DSObjectiveCObject *
```

现在通过`deref`属性做同样的事情：

```
(lldb) script print (a.deref.type.name)
```

你现在会得到正常的类名：

```
DSObjectiveCObject
```

### 通过 SBValue 查看原始数据

你甚至可以使用`SBValue`中的`data`属性转储原始数据！这由一个名为`SBData`的类表示，这是另一个你可以自行查阅的类。

打印出指向`DSObjectiveCObject`的指针的数据：

```
(lldb) script print (a.data)
```

这将打印出构成该对象的物理字节。再次强调，这是指向`DSObjectiveCObject`的指针，而不是对象本身。

```
60 32 03 00 80 60 00 00
```

记住，每个字节可以用十六进制的两位数字表示。

你还记得在第 12 章“汇编与内存”中介绍的*小端*格式，以及原始数据是如何反转的吗？

将此与`SBValue`的`value`属性进行比较。



```
(lldb) script print (a.value)
```

这将给你预期的 `0x0000608000033260`：

![](img/img118.png)

注意值是如何被翻转的。例如，我指针的最后两个十六进制数字是原始数据中的第一个分组（即字节）。在我的例子中，原始数据包含 `0x60` 作为第一个值，而指针包含 `0x60` 作为最后一个值。

使用 `deref` 属性来获取构成这个 `DSObjectiveCObject` 的所有字节。

```
(lldb) script print (a.deref.data)
f0 54 b8 0d 01 00 00 00 00 0e 07 00 80 60 00 00  .T...........`..
68 33 b8 0d 01 00 00 00 88 33 b8 0d 01 00 00 00  h3.......3......
```

这是另一种可视化正在发生的事情的方式。当你使用那个可爱的 `po *(id*)(0x0000608000033260 + multiple_of_8)` 命令在内存中探索时，你每次跳过了 8 个字节。

### SBExpressionOptions

正如在讨论 `EvaluateExpression` API 时提到的，有一个可选的第二个参数，它接受一个 `SBExpressionOptions` 类型的实例。你可以使用这个命令来传递特定的选项给 JIT 执行。

在 LLDB 中，清除屏幕，重新开始并输入以下内容：

```
(lldb) script options = lldb.SBExpressionOptions()
```

成功时你将不会得到任何输出。接下来，输入：

```
(lldb) script options.SetLanguage(lldb.eLanguageTypeSwift)
```

`SBExpressionOptions` 有一个名为 `SetLanguage` 的方法（如有疑问，使用 `gdocumentation SBExpressionOptions`），它接受一个 `lldb::LanguageType` 类型的 LLDB 模块枚举。LLDB 作者有一个惯例，在枚举前加一个“e”，然后是枚举名称，最后是唯一值。

这将设置选项以将代码作为 Swift 进行求值，而不是基于 `SBFrame` 的语言类型的默认值。

现在告诉 `options` 变量将 JIT 代码解释为 ID 类型（即 `po`，而不是 `p`）：

```
(lldb) script options.SetCoerceResultToId()
```

`SetCoerceResultToId` 接受一个可选的布尔值，它决定是否应该将其解释为 `id`。默认情况下，这被设置为 `True`。

回顾一下你在这里做了什么：你设置了选项，使用 Python API 来解析这个表达式，而不是通过表达式命令传递给我们的选项。

例如，你到目前为止声明的 `SBExpressionOptions` 几乎等同于 `expression` 命令中的以下选项：

```
expression -lswift -O -- your_expression_here
```

接下来，仅使用 `expression` 命令创建一个 `ASwiftClass` 方法的实例。如果这有效，你将在 `EvaluateExpression` 命令中尝试相同的表达式。在 LLDB 中输入以下内容：

```
(lldb) e -lswift -O -- ASwiftClass()
```

你将得到一个丑陋的小错误输出…

```
error: <EXPR>:3:1: error: use of unresolved identifier 'ASwiftClass'
ASwiftClass()
^~~~~~~~~~~
```

哦，是的，——你需要导入 `Allocator` 模块才能让 Swift 在调试器中正常工作。

在 LLDB 中：

```
(lldb) e -lswift -- import Allocator
```

*注意*：这是许多 LLDB 用户抱怨的问题：LLDB 无法正确求值本应能够执行的代码。添加这个导入逻辑将修改 LLDB 的 Swift *表达式前缀*，这基本上是一组在 JIT 代码求值之前引用的头文件。

当你在非 Swift 调试上下文中停止时，LLDB 无法在 JIT 代码中看到 `ASwiftClass` 类。这意味着你需要将属于 Allocator 模块的头文件附加到表达式前缀中。

LLDB 作者之一 Jim Ingham 对这个问题有一个很好的解释，作为对这个 StackOverflow 问题（[`stackoverflow.com/questions/19339493/why-cant-lldb-evaluate-this-expression`](http://stackoverflow.com/questions/19339493/why-cant-lldb-evaluate-this-expression)）的回答。

再次执行之前的命令。按两次上箭头然后按回车：

```
(lldb) e -lswift -O -- ASwiftClass()
```

你将得到一个 `ASwiftClass()` 实例的引用。

既然你知道这有效，现在使用 `EvaluateExpression` 方法，将 `options` 参数作为第二个参数，并将输出赋值给变量 `b`，如下所示：

```
(lldb) script b = lldb.target.EvaluateExpression('ASwiftClass()', options)
```

如果一切顺利，你将在 `b` Python 变量中得到一个 `SBValue` 的引用。

*注意*：值得指出的是，`SBValue` 的某些属性与 Swift 配合得不太好。例如，使用 `SBValue` 的 `deref` 或 `address_of` 属性来解引用 Swift 对象将无法正常工作。你可以通过将指针转换为 `SwiftObject` 来将此指针强制转换为 Objective-C 引用，然后一切都会正常工作。就像我说的，当你试图在 Swift 中处理指针时，他们会让你费点劲！

### 使用 SBValue 按名称引用变量

通过 `SBValue` 的 `GetChildAtIndex` 引用子 `SBValue` 是一种相当乏味的方式来导航到内存中的对象。如果这个类的作者在 `eyeColor` 之前添加了一个属性，完全搞乱了你遍历这个 `SBValue` 时的偏移逻辑怎么办？

幸运的是，`SBValue` 还有另一个方法，让你可以通过名称而不是偏移来引用实例变量：`GetValueForExpressionPath`。

跳回 LLDB 并输入以下内容：

```
(lldb) script print (b.GetValueForExpressionPath('.firstName'))
```

如果你愿意，可以继续深入到子对象自身的结构中：

我是如何获得子 `SBValue` 的名称的？如果你不知道子 `SBValue` 的名称，你所要做的就是使用 `GetIndexOfChild` API 获取子对象，然后使用该 `SBValue` 子对象的 `name` 属性。

例如，如果我不知道在 *b* `SBValue` 中找到的 `UIColor` 属性的名称，我可以这样做：

![](img/img119.png)

## lldb.value

最后一件很酷的事情是创建一个 Python 引用，它将 `SBValue` 的属性作为 Python 对象的属性（等等……什么？）。可以将其视为一个对象，你可以通过 Python 属性而不是字符串来引用变量。

回到控制台，从你的 `b` `SBValue` 实例化一个新的 `value` 对象：

```
(lldb) script c = lldb.value(b)
```

这将创建一个特殊类型的 LLDB Python 对象 `value`。现在你可以像引用普通对象一样引用它的实例变量！

在 LLDB 中输入以下内容：

```
(lldb) script print (c.firstName)
```

你也可以将子对象转换回 `SBValue`，以便你可以查询它或将其应用于 `for` 循环，如下所示：

```
(lldb) script print (c.firstName.sbvalue.signed)
```

同样，如果你不知道子 `SBValue` 的名称，请使用 `GetChildAtIndex` API 获取子对象，并从 `name` 属性获取其名称。

*注意*：虽然 `lldb.value` 类很棒，但这是有代价的。通过这种类型的类创建和访问属性是相当昂贵的。如果你正在解析一个巨大的 `NSArray`（或者对于 Swift 爱好者来说是 `Array<Any>`），使用这个类肯定会拖慢你的速度。尝试一下，找到速度和便利性之间的最佳平衡点。

## 关键点

*   `isa` 变量的未使用位正被重新用于其他用途，因此使用 `object_getClass` 来找出你正在探索的对象类型。

*   在 lldb 中使用 `x` 命令或 *View Memory* 调试工作流来查看对象的实际字节。

*   Swift 和 Objective-C 中的类对象根据类型将属性偏移 `0x8` 或 `0x10`。指针的大小始终为 `0x8`。

*   根据其属性，Swift `String` 可能直接存储在类中，或者存储在内存中的其他位置。这可能会在运行时随着字符串的变化而改变。

*   不继承自 `NSObject` 的 Swift 类保留自己的引用计数。

*   `SBValue` 将不同的数据抽象为具有公共接口的东西。

*   使用 `GetNumChildren()` 来探索 `SBValue` 所代表的对象的属性。



# 第 25 章：SB 示例，改进的查找功能

本节剩余章节将重点介绍 Python 脚本。

如前所述，`image lookup -rn`命令即将被淘汰。是时候编写一个更美观的脚本来显示内容了。

以下是当前使用`image lookup -rn`命令得到的结果：

![](img/img120.png)

完成本章后，你将拥有一个名为`lookup`的新脚本，它以*更*简洁的方式进行查询。

![](img/img121.png)

此外，你将为`lookup`命令添加几个参数，为你的新搜索增添一些实用功能。

## 自动化脚本创建

本项目的*starter*目录中包含两个 Python 脚本，它们将简化你创建 LLDB 脚本内容的过程。它们分别是：

*   `generate_new_script.py`：此脚本会根据你提供的名称创建新的骨架脚本，并将其放入`generate_new_script`所在的同一目录中。

*   `lldbinit.py`：此脚本会枚举与其位于同一目录下的所有脚本（以`.py`结尾的文件），并尝试将它们加载到 LLDB 中。此外，如果有任何扩展名为`txt`的文件，LLDB 将尝试通过`command import`加载这些文件的内容。

将本章*starter*文件夹中找到的这两个文件复制到你的*~/lldb/*目录中。

文件放置到正确位置后，打开你的*~/.lldbinit*文件并添加以下代码行：

```
command script import ~/lldb/lldbinit.py
```

这将加载`lldbinit.py`文件，该文件会枚举同一目录下找到的所有`.py`文件和`.txt`文件，并将它们加载到 LLDB 中。这意味着从现在开始，只需将脚本文件添加到`~/lldb`目录，LLDB 启动时就会自动加载它。

### 创建 Lookup 命令

新工具设置完成后，打开一个终端窗口。启动一个新的 LLDB 实例：

```
lldb
```

如预期一样，你会看到 LLDB 提示符。如果你一直在跟着操作并向`.lldbinit`添加内容，你应该会看到`error: cannot add command`错误，因为它尝试加载了两次。请记住，脚本*确实*被加载了。如果你决定保留这个`lldbinit.py`，你需要在某个时候清理你的`.lldbinit`文件。

确保你现有的所有 LLDB 脚本中没有构建错误：

```
(lldb) reload_script
```

如果你的输出没有*实际*错误，现在可以尝试你的新命令`__generate_script`了。

在 LLDB 中，输入：

```
(lldb) __generate_script lookup
```

如果一切按预期进行，你将得到类似以下的输出：

```
Opening "/Users/derekselander/lldb/lookup.py"...
```

此外，一个 Finder 窗口会弹出，显示文件的位置。这些 Python 脚本能做的事情相当疯狂，对吧？

请暂时保留 Finder 窗口——不要关闭它。回到 LLDB 终端窗口并执行`reload_script`命令。

由于`lookup.py`脚本是在与`lldbinit.py`文件相同的目录中创建的，并且你刚刚重新加载了`~/.lldbinit`的内容，你现在将拥有一个可工作的`lookup.py`文件骨架。试一下这个命令。

```
(lldb) lookup
```

你将得到以下输出：

```
Hello! The lookup command is working!
```

现在，你只需两个 LLDB 命令就能创建和使用自定义命令。是的，你可以在一个命令中完成所有设置，但我喜欢控制脚本重新加载的时机。

## lldbinit 目录结构建议

我组织自己`lldbinit`文件的方式可能对一些人有启发。这不是必需章节，更多是关于如何组织所有自定义脚本和 LLDB 内容的建议。

我倾向于保持`~/.lldbinit`尽可能轻量，并使用像`lldbinit.py`这样的脚本从特定目录加载所有内容。Facebook 的 Chisel（[`github.com/facebook/chisel`](https://github.com/facebook/chisel)）在`fblldb.py`文件中也做了同样的事情。如果你感兴趣，可以看看。

我将该目录置于版本控制之下，以防需要将逻辑转移到另一台计算机，或者以防我完全搞砸了某些事情。例如，我实际的`~/.lldbinit`文件（在不编写本书时）只包含以下内容：

```
command script import /Users/derekselander/lldb_repo/lldb_commands/lldbinit.py
command script import /Users/derekselander/chisel/chisel/fblldb.py
```

`lldb_repo`是一个公共 git 仓库，位于[`github.com/DerekSelander/lldb`](https://github.com/DerekSelander/lldb)，包含一些为逆向工程设计的 LLDB 脚本。本书的*materials*下载中有一个该仓库的分支和一些额外的脚本。更多信息请查看附录 C“实用 Python 脚本”。

我也将 Facebook 的 Chisel 置于版本控制之下，因此每当那些开发者推送新的、有趣的版本时，我只需从他们在 GitHub 上的仓库拉取最新内容。下次我运行 LLDB 或通过`reload_script`重新加载脚本时，我将拥有所需的一切。

在我的`lldb_commands`目录中，我有所有的 Python 脚本以及两个文本文件。一个文本文件名为`cmds.txt`，包含我所有的`command regex`和`command alias`。我还有一个名为`settings.txt`的文件，用于增强任何 LLDB 设置。

例如，我目前`settings.txt`文件中唯一的内容是：

```
settings set target.skip-prologue false
settings set target.x86-disassembly-flavor intel
```

你可能已经在本书前面将设置添加到了`~/.lldbinit`文件中，但我更喜欢这种实现方式，将自定义 LLDB 命令与 LLDB 设置分开，这样在`grep`我的`~/.lldbinit`文件时就不会混淆。

然而，对于本书，我选择保持每章内容独立，以便于脚本安装。这意味着你手动向`~/.lldbinit`文件添加了内容，因此你知道发生了什么。当你（如果？）完成本书时，你应该重新审视这种新的结构实现，因为这种建议的布局有几个好处。好处如下：

1.  调用`reload_script`只会显示`~/.lldbinit`正在加载的命令；它不会显示正在加载的子脚本。例如，它会回显正在加载的`lldbinit.py`，但不会回显`lldbinit.py`本身加载的内容。

    这使得创建脚本更容易，因为我经常使用`reload_script`作为检查最新脚本是否有错误消息的方式。执行`reload_script`时的输出越少，检查控制台错误时需要审查的输出就越少。

## 接下来该怎么做？

天哪……这一章信息量真大！幸运的是，你已经完成了一个完整的循环。你可以使用自定义命令提供的选项来动态生成你的 JIT 脚本代码。从 JIT 代码的返回值中，你可以编写具有自定义逻辑的脚本，这些逻辑基于通过`EvaluateExpression` API 解析的返回`SBValue`。

这可以为你解锁一些惊人的脚本。在任何你可以附加 LLDB 的进程中，你都可以运行自己的自定义代码，并在 Python 脚本中处理自己的自定义返回值。无需处理签名问题或框架加载之类的事情。

本节剩余章节将重点介绍一些创意脚本的组成，以及它们如何使你的调试（或逆向工程）生活变得简单得多。理论时间结束了。是时候来点有趣的了！

## 附加说明

*   使用`SBValue`的`.data`属性获取对象的原始字节。

*   使用`SBExpressionOptions`设置影响`EvalutateExpression`命令的选项。

*   `lldb.value()`创建一个特殊的 Python 对象，帮助你避免必须使用字符串类型属性。



2.  如前所述，`~/.lldbinit` 中的内容越少，就越容易在不同计算机之间迁移配置，尤其是当这些内容处于版本控制之下时。

3.  最后，使用这种实现方式添加新脚本要容易得多。只需将它们与 `lldbinit.py` 文件放在同一目录下，下次启动时就会自动加载。另一种方法是手动将脚本路径添加到 `~/.lldbinit` 文件中，如果你经常这样做，可能会变得很烦人。

以上是我对此主题的个人看法。在本节的剩余脚本中，你将使用这种实现策略，因为你只需将脚本添加到 `~/lldb` 目录，它们就会被加载到 LLDB 中……这相当不错，对吧？

回到 `lookup` 命令！

## 实现 Lookup 命令

正如你在第 7 章“Image”中简要看到的，这个 `lookup` 命令背后的基础相当简单。但是，使用默认的 `image lookup`，指定过滤器和读取输出都很困难。你将专注于增强 `FindGlobalFunctions` 的工作方式。

你将继续使用本章 `starter` 文件夹中的 `Allocator` Xcode 项目。

打开项目，构建并运行。你将使用此项目来测试新的 `lookup` 命令查询，因为脚本将在本章中逐步推进。

运行后，暂停应用程序并打开 LLDB。

第一步是确定你需要为 `FindGlobalFunctions` 收集哪些输入。在 LLDB 中输入以下内容：

```
(lldb) script help(lldb.SBTarget.FindGlobalFunctions)
```

你将得到以下显示方法签名的输出：

```
FindGlobalFunctions(self, *args) unbound lldb.SBTarget method
    FindGlobalFunctions(self, str name, uint32_t max_matches, MatchType matchtype) -> SBSymbolContextList
```

由于它是一个 Python 类，你可以忽略第一个 `self` 参数。名为 `name` 的 `str` 参数将是你的查找查询。`max_matches` 将决定你想要的最大命中数。如果你指定数字 0，它将返回所有可用的匹配项。`matchType` 参数是一个 lldb Python 枚举，你可以使用它执行不同类型的搜索，例如正则表达式或非正则表达式搜索。

由于正则表达式搜索确实是唯一可行的方法，你将使用 LLDB 枚举值 `lldb.eMatchTypeRegex`。

其他枚举值可以在 LLVM 的 `eMatchTypeRegex` 参考文档中找到（[`lldb.llvm.org/python_reference/_lldb%27-module.html#eMatchTypeRegex`](https://lldb.llvm.org/python_reference/_lldb%27-module.html#eMatchTypeRegex)）。

现在在 `lookup.py` 脚本中实现它。在你喜欢的文本编辑器中打开 `~/lldb/lookup.py`。在 `handle_command` 的末尾找到以下代码：

```
# Uncomment if you are expecting at least one argument
# clean_command = shlex.split(args[0])[0]
result.AppendMessage('Hello! The lookup command is working!')
```

删除上述代码，并替换为以下内容，确保保留缩进：

```
# 1
clean_command = shlex.split(args[0])[0]
# 2
target = debugger.GetSelectedTarget()

# 3
contextlist = target.FindGlobalFunctions(clean_command, 0, lldb.eMatchTypeRegex)
# 4
result.AppendMessage(str(contextlist))
```

以下是其作用：

1.  使用与你之前看到的相同技巧，获取传递给脚本的命令的清理版本。

2.  使用 `SBDebugger` 获取当前的 `SBTarget` 实例。

3.  使用 `FindGlobalFunctions` API 和 `clean_command`。你提供 0 作为结果数量的上限，并给它 `eMatchTypeRegex` 匹配类型以使用正则表达式搜索。

4.  你将 `contextlist` 转换为 Python `str`，然后将其附加到 `SBCommandReturnObject`。

回到 Xcode，通过 LLDB 控制台重新加载内容：

```
(lldb) reload_script
```

试试 `lookup` 命令。还记得你在上一章探索过的 `DSObjectiveCObject` 类吗？通过 LLDB 转储所有与之相关的内容：

```
lookup DSObjectiveCObject
```

你将得到的输出实际上看起来比 `image lookup -rn DSObjectiveCObject` 更糟糕：

![](img/img122.png)

使用 LLDB 的 `script` 命令来确定需要进一步探索哪些 API：

```
(lldb) script k = lldb.target.FindGlobalFunctions('DSObjectiveCObject', 0, lldb.eMatchTypeRegex)
```

这将复制你在 `lookup.py` 脚本中所做的操作，并将 `FindGlobalFunctiona` 的输出（一个 `SBSymbolContextList` 实例）赋值给变量 `k`。我是个在探索 API 名称时喜欢使用短变量名的人——如果你还没注意到的话。

查阅 `SBSymbolContextList` 的文档：

```
(lldb) gdocumentation SBSymbolContextList
```

或者，如果你之前没有实现 `gdocumentation` 脚本，可以在 [llvm.org](https://lldb.llvm.org/python_api/lldb.SBSymbolContextList.html#lldb.SBSymbolContextList) 找到文档。

同时，转储 `SBSymbolContextList` 实现的所有方法。在 LLDB 中：

```
(lldb) script dir(lldb.SBSymbolContextList)
```

这将转储出 `SBSymbolContextList` 实现或重写的所有方法。有很多。但重点关注 `__iter__` 和 `__getitem__`。

![](img/img123.png)

这对你的脚本来说是个好消息，因为这意味着 `SBSymbolContextList` 是*可迭代的*并且是*可索引的*。刚才，你刚刚通过 LLDB 将一个 `SBSymbolContextList` 实例赋值给了名为 `k` 的变量。

在 LLDB 控制台中，使用索引来探索 `k` 对象中的第一个项目。

```
(lldb) script k[0]
```

这等同于 `script k.__getitem__(0)`，但输入要少得多。你将得到类似以下的内容：

```
<lldb.SBSymbolContext; proxy of <Swig Object of type 'lldb::SBSymbolContext *' at 0x113a83780> >
```

很高兴知道！`SBSymbolContextList` 持有一个 `SBSymbolContext` 的“数组”。

使用 `print` 命令获取此 `SBSymbolContext` 的上下文：

```
(lldb) script print (k[0])
```

你的输出可能不同，但我得到了代表 `-[DSObjectiveCObject setLastName:]` 的 `SBSymbolContext`，如下所示：

```
Module: file = "/Users/wtyree/Library/Developer/Xcode/DerivedData/Allocator-adwweurwxijqutezmvmbahiztsjd/Build/Products/Debug-iphonesimulator/Allocator.app/Allocator", arch = "arm64"

CompileUnit: id = {0x00000000}, file = "/Users/wtyree/Repos/dbg-materials/26-sb-examples-improved-lookup/projects/starter/Allocator/Allocator/DSObjectiveCObject.m", language = "<not loaded>"
  Function: id = {0x100000258}, name = "-[DSObjectiveCObject setLastName:]", range = [0x0000000100003b0c-0x0000000100003b40)
  FuncType: id = {0x100000258}, byte-size = 0, decl = DSObjectiveCObject.h:36, compiler_type = "void (NSString *)"
  Symbol: id = {0x00000112}, range = [0x0000000100003b0c-0x0000000100003b40), name="-[DSObjectiveCObject setLastName:]"
```

你将使用 `SBSymbolContext` 的属性和/或 getter 方法来获取此函数的名称。

最简单的方法是通过 `symbol` 属性从 `SBSymbolContext` 中获取 `SBSymbol`。从那里，`SBSymbol` 包含一个 `name` 属性，它返回你想要的 Python 字符串。

确保这在你的 LLDB 控制台中有效：

```
(lldb) script print (k[0].symbol.name)
```

在我的情况下，我收到了以下内容：

```
-[DSObjectiveCObject setLastName:]
```

这提供了足够的信息来构建你的脚本。你将从 `SBSymbolContextList` 开始，遍历项目并打印出你找到的每个函数的名称。

回到你的 `lookup.py` 脚本，修改 `handle_command` 函数中的内容。找到以下几行：

```
contextlist = target.FindGlobalFunctions(clean_command, 0, lldb.eMatchTypeRegex)

result.AppendMessage(str(contextlist))
```

将它们替换为以下内容（正确缩进！）：



```
contextlist = target.FindGlobalFunctions(clean_command, 0, lldb.eMatchTypeRegex)

output = ''
for context in contextlist:
    output += context.symbol.name + '\n\n'

result.AppendMessage(output)
```

你现在正在遍历返回的 `SBSymbolContextList` 中的所有 `SBSymbolContext`，查找函数名称并用两个换行符分隔它们。

回到 Xcode，重新加载你的脚本：

```
(lldb) reload_script
```

然后在 LLDB 中测试你更新后的 `lookup` 命令：

```
(lldb) lookup DSObjectiveCObject
```

你会得到比之前更漂亮的输出：

```
-[DSObjectiveCObject setLastName:]

-[DSObjectiveCObject .cxx_destruct]

-[DSObjectiveCObject setFirstName:]

-[DSObjectiveCObject eyeColor]

-[DSObjectiveCObject init]

-[DSObjectiveCObject lastName]

-[DSObjectiveCObject setEyeColor:]

-[DSObjectiveCObject firstName]
```

这已经好多了，但如果你能看到这些函数在进程中的位置，那就更好了。当打印输出时，你会将所有函数分组到特定的模块（一个 `SBModule`）中，并用模块名称和该模块的命中次数作为标题分隔它们。

回到 `lookup.py` 文件。你现在将创建两个新函数。

第一个函数命名为：`generateFunctionDictionary`，它将接收你的 `SBBreakpointContextList` 并生成一个 Python 字典列表。这个 `dict` 将包含每个模块的键。对于字典中的值，每个被命中的 `SBSymbolContext` 都会有一个 Python 列表。

第二个函数将是：`generateOutput`，它将解析你创建的这个字典以及你从 `OptionParser` 实例接收到的 `options`。此方法将返回一个字符串，打印回控制台。

首先，在 `lookup.py` 脚本的 `handle_command` 函数下方实现 `generateModuleDictionary` 函数：

```
def generateModuleDictionary(contextlist):
    mdict = {}
    for context in contextlist:
        # 1
        key = context.module.file.fullpath
        # 2
        if not key in mdict:
            mdict[key] = []

        # 3
        mdict[key].append(context)
    return mdict
```

以下是具体说明：

1.  你使用类型为 `SBSymbolContext` 的 `context` 来获取一个 `SBModule`（`module`），然后是 `SBFileSpec`（`file`），接着是 `fullPath` 的 Python 字符串，并将其赋值给名为 `key` 的变量。获取 `fullPath`（而不是，比如说，`SBFileSpec` 的 `basename` 属性）很重要，因为可能存在多个具有相同 `basename` 的模块。

2.  这个 `mdict` 变量将保存按模块划分的所有找到的符号列表。此字典中的键将是模块名称，值将是该模块中找到的符号数组。在这一行，你正在检查字典是否已经包含此模块的列表。如果没有，为此模块键添加一个空列表。

3.  你正在将 `SBSymbolContext` 实例添加到此模块的相应列表中。你可以放心地假设，对于 `mdict` 变量中的每个键，至少会有一个或多个 `SBSymbolContext` 实例。

*注意*：获取唯一键的一种更简单的方法是直接使用 `SBModule`（以及 LLDB Python 模块中几乎每个类）的 `__str__()` 方法。这是在 Python 中对这些对象调用 `print` 时调用的函数。然而，如果你只是依赖 `__str__()` 方法，你就不会在过程中学习所有这些类、属性和方法。:]

在 `generateModuleDictionary` 函数正下方，实现 `generateOutput` 函数：

```
def generateOutput(mdict, options, target):
    # 1
    output = ''
    separator = '*' * 60 + '\n'
    # 2
    for key in mdict:
        # 3
        count = len(mdict[key])
        firstItem = mdict[key][0]
        # 4
        moduleName = firstItem.module.file.basename
        output += '{0}{1} hits in {2}\n{0}'.format(separator,
                                                   count,
                                                   moduleName)
        # 5
        for context in mdict[key]:
            query = ''
            query += context.symbol.name
            query += '\n\n'
            output += query
  return output
```

以下是它的作用：

1.  `output` 变量将是最终传递给你的 `SBCommandReturnObject` 的返回字符串，包含所有内容。

2.  枚举在 `mdict` 字典中找到的所有键。

3.  这将获取数组的计数和列表中的第一个项目。你将使用此信息稍后查询模块名称。

4.  你正在获取模块名称，用于每个部分的标题输出。

5.  这将遍历 Python `list` 中的所有 `SBSymbolContext` 项，并将名称添加到 `output` 变量中。

在测试之前，还有最后一个调整。

增强 `handle_command` 函数中的代码，使其利用你刚刚创建的两个新方法。找到以下代码：

```
output = ''
for context in contextlist:
    output += context.symbol.name + '\n\n'
```

并将其替换为以下内容：

```
mdict = generateModuleDictionary(contextlist)
output = generateOutput(mdict, options, target)
```

你知道该怎么做。转到 Xcode；在 LLDB 中重新加载内容。

```
(lldb) reload_script
```

查看你新的改进后的 lookup 命令：

```
(lldb) lookup DSObjectiveCObject
```

你会得到类似以下的内容：

```
************************************************************
8 hits in Allocator
************************************************************
-[DSObjectiveCObject setLastName:]

-[DSObjectiveCObject .cxx_destruct]

-[DSObjectiveCObject setFirstName:]

-[DSObjectiveCObject eyeColor]

-[DSObjectiveCObject init]

-[DSObjectiveCObject lastName]

-[DSObjectiveCObject setEyeColor:]

-[DSObjectiveCObject firstName]
```

酷。查找所有以 `initWith` 开头且仅包含两个参数的 Objective-C 方法。

```
(lldb) lookup initWith([A-Za-z0-9_]+\:){2}\]
```

你会从公共和私有模块中都得到命中，所有这些都加载到 Allocator 进程中。

*注意*：在编写本章时，使用 `\w` 或 `[[:word:]]` 由于某种原因不起作用，所以使用了等效的 `[A-Za-z0-9_]`。LLVM 文档建议它支持 POSIX ERE 语法，所以这可能是一个 bug。

### 为 Lookup 添加选项

你将保持选项简单明了，只实现两个不需要任何额外参数的选项。

你将实现这些选项：

*   为每个查询添加加载地址。如果你想了解函数在内存中的实际位置，这是理想的。

*   仅提供模块摘要。不生成函数名称，只列出每个模块的命中次数。

![](img/img124.png)

`__generate_script` 命令为 `lookup.py` 文件底部的 `generateOptionParser` 方法添加了一些占位符。在 `generateOptionParser` 函数中，更改函数使其包含以下代码：

```
def generateOptionParser():
    usage = "usage: %prog [options] code_to_query"
    parser = optparse.OptionParser(usage=usage, prog="lookup")

    parser.add_option("-l", "--load_address",
          action="store_true",
          default=False,
          dest="load_address",
          help="Show the load addresses for a particular hit")

    parser.add_option("-s", "--module_summary",
          action="store_true",
          default=False,
          dest="module_summary",
          help="Only show the amount of queries in the module")
    return parser
```

没有必要深入研究这段代码，因为你在前面的章节中已经学过了。你正在创建两个支持的选项：`-l` 或 `--load_address`，以及 `-s` 或 `--module_summary`。



你将首先实现加载地址选项。在 `generateOutput` 函数中，找到遍历 `SBSymbolContext` 的 for 循环，该循环以 `for context in mdict[key]:` 这行代码开始。

将该 for 循环修改为如下形式：

```python
for context in mdict[key]:
    query = ''

    # 1
    if options.load_address:
        # 2
        start = context.symbol.addr.GetLoadAddress(target)
        end = context.symbol.end_addr.GetLoadAddress(target)
        # 3
        startHex = '0x' + format(start, '012x')
        endHex = '0x' + format(end, '012x')
        query += '[{}-{}]\n'.format(startHex, endHex)

    query += context.symbol.name
    query += '\n\n'
    output += query
```

以下是其作用说明：

1.  你添加了条件判断，检查 `load_address` 选项是否已设置。如果已设置，这将向输出中添加内容。

2.  这会遍历 `SBSymbolContext` 到 `SBSymbol`（`symbol` 属性），再到 `SBAddress`（`addr` 或 `end_addr`），并通过 `GetLoadAddress` 方法获取一个 Python `long` 类型的值。实际上 `SBAddress` 有一个 `load_addr` 属性可用，但我发现它有时会出点问题，所以我通常改用 `GetLoadAddress` API。此方法需要 `SBTarget` 作为输入参数。

3.  在你获得以 Python `long` 类型表示的 `start` 和 `end` 地址后，使用 Python 的 `format` 函数将它们格式化得美观且一致。这会在需要时用零填充数字，指定其长度应为 12 位，并将其格式化为十六进制。

保存你的工作，然后回到 Xcode 和 LLDB 控制台。重新加载脚本。

```
(lldb) reload_script
```

试试你的新选项：

```
(lldb) lookup -l DSObjectiveCObject
```

你将得到类似以下截断输出的结果：

```
************************************************************
8 hits in Allocator
************************************************************
[0x0001099d2c00-0x0001099d2c40]
-[DSObjectiveCObject setLastName:]

[0x0001099d2c40-0x0001099d2cae]
-[DSObjectiveCObject .cxx_destruct]
```

在此列表中选择一个地址设置断点，以确认它与函数匹配。操作如下，将地址替换为你列表中的一个：

```
(lldb) b 0x0001099d2c00
Breakpoint 3: where = Allocator`-[DSObjectiveCObject setLastName:] at DSObjectiveCObject.h:33, address = 0x00000001099d2c00
```

干得好！再实现一个选项就完成了！

最后一次回到 `generateOutput` 函数。找到以下这行代码：

```python
moduleName = firstItem.module.file.basename
```

在该行代码之后立即添加以下代码：

```python
if options.module_summary:
    output += '{} hits in {}\n'.format(count, moduleName)
    continue
```

这简单地添加了每个模块中的命中次数，并跳过了添加实际符号信息。

就是这样。没有更多代码了。保存，然后回到 Xcode 重新加载你的脚本：

```
(lldb) reload_script
```

试试你的 `module_summary` 选项：

```
(lldb) lookup -s viewWillAppear
```

你将得到类似这样的结果：

```
2 hits in Allocator
1 hits in DocumentManager
54 hits in UIKitCore
6 hits in ShareSheet
5 hits in PrintKitUI
1 hits in GLKit
8 hits in MapKit
```

就是这样！你完成了！你从零开始创建了一个相当强大的脚本。在未来的章节中，你将使用这个脚本来搜索代码。当你进行广泛搜索然后想进一步缩小范围时，摘要选项是一个非常有用的工具。

## 关键要点

*   现在就花点时间思考如何组织你的 `.lldbinit` 文件和加载脚本，趁你只有几个脚本的时候。

*   在尝试编写脚本之前，先在 `lldb` 控制台中试验命令，这样你可以更快地进行实验和迭代。

*   LLDB 的 Script Bridge 模块中通常有多个 API 可以返回相同的信息。要时刻留意替代方案。

*   你可以在 `generateOptionParser` 中添加一些目前还不起作用的选项。然后逐个为每个选项添加代码，这样你就可以分别编码和测试每个选项。

## 接下来去哪里？

你可以为这个 `lookup` 命令添加更多选项。你可以通过访问 `SBSymbolContext` 的 `SBFunction`（通过 `function` 属性）来调用 `GetLanguage()` API，从而实现 `-S` 或 `--Swift_only` 查询。同时，你还应该添加 `-m` 或 `--module` 选项，以便将内容过滤到特定模块。另外，别忘了添加一些通用的帮助文本。

如果你想看看还有什么其他可能性，请查看我在附录 C “实用 Python 脚本” 的 `lookup.py` 材料中实现的 lookup 命令。

享受添加这些选项的乐趣吧！

# 第 26 章：SB 示例，对剥离符号的 ObjC 二进制文件进行重新符号化

这将是一个新颖的示例，展示如何结合 Objective-C 运行时知识和 lldb Python 模块知识来完成任务。

当 LLDB 遇到剥离了符号的可执行文件（即没有 DWARF 调试信息的可执行文件）时，LLDB 将没有符号信息来为你提供正确的堆栈跟踪。

相反，LLDB 会为它识别为方法但不知道如何命名的任何方法生成一个*合成*名称。

以下是在一个有趣的进程中由 LLDB 创建的合成方法示例：

```
___lldb_unnamed_symbol906$$SpringBoard
```

逆向工程该方法名称的一种策略是为其设置一个断点，并在方法开始时探索寄存器。

利用你对 Objective-C 运行时的汇编知识，你知道 `RSI` 寄存器（x64）或 `X1` 寄存器（ARM64）将包含保存方法名称的 Objective-C 选择器。此外，你还有 `RDI`（x64）或 `X0`（ARM64）寄存器，其中保存着实例（或类）的引用。请记住，你可以使用 `arg1` 和 `arg2` 作为这些寄存器的别名，因此你不必担心芯片架构。

然而，一旦你离开函数序言，你就无法保证这两个寄存器中的任何一个仍然包含你感兴趣的值，因为它们很可能被覆盖了。如果一个你感兴趣的剥离了符号的方法调用了另一个函数怎么办？你关心的寄存器现在丢失了，因为它们被设置为这个新函数的参数。你需要一种方法来重新符号化堆栈跟踪，而不必依赖这些寄存器。

在本章中，你将构建一个 LLDB 脚本，用于重新符号化堆栈跟踪中剥离了符号的 Objective-C 函数。

![](img/img125.png)

当你为此进程调用 `bt` 时，LLDB 没有高亮方法的函数名。你将构建一个名为 `sbt` 的新命令，它将查找剥离了符号的函数，并尝试使用 Objective-C 运行时重新符号化它们。在本章结束时，你的 `sbt` 命令将为相同的堆栈跟踪产生如下结果：

![](img/img126.png)

那些曾经被剥离的 Objective-C 函数调用现在被重新符号化了。与任何这些脚本一样，只要 LLDB 能够附加到目标，你就可以在任何 Objective-C 可执行文件上运行这个新的 `sbt` 脚本。

## 那么，你具体是如何做到的呢？

首先，让我们讨论一下如何使用 Objective-C 运行时在剥离了符号的二进制文件中重新符号化 Objective-C 代码。

Objective-C 运行时可以列出特定镜像（镜像可以是主可执行文件、动态库、`NSBundle` 等）中的所有类，前提是你拥有该镜像的完整路径。这可以通过 `objc_copyClassNamesForImage` API 实现。

然后，你可以获取 `objc_copyClassNamesForImage` 返回的所有类列表，并使用 `class_copyMethodList` API 转储特定类的所有类方法和实例方法。

因此，你可以获取所有方法地址，并将它们与堆栈跟踪中的地址进行比较。如果堆栈跟踪中的函数无法生成默认函数名（例如，如果 `SBSymbol` 是由 LLDB 合成生成的），那么你可以假设 LLDB 没有该地址的调试信息。



使用 lldb Python 模块，你可以获取特定函数的起始地址——即使函数的执行已部分完成。这是通过 `SBValue` 对 `SBAddress` 的引用来实现的。然后，你可以将所有已获取的 Objective-C 方法地址与合成的 `SBSymbol` 的起始地址进行比较。如果两个地址匹配，那么你就可以将剥离的（合成的）方法名替换为通过 Objective-C 运行时获取的函数名。

别担心：在构建 Python 脚本之前，你将使用 LLDB 的 `script` 命令系统地探索这一点。

## 50 Shades of Ray

入门目录中包含一个名为 *50 Shades of Ray* 的应用程序。在我看来，这是一个为展示 Ray Wenderlich 多面性而精心挑选的项目名称。这里有温柔的 Ray，有超级英雄 Ray，有困惑的 Ray，甚至还有山羊死党 Ray！

![](img/img127.png)

点击底部的 `UIButton` 会在一个随机大小的 `UIView` 中生成一张 Ray 的随机图片。

哇，这将在 App Store 上赚取*数十亿*！

打开 *50 Shades of Ray* 项目并构建运行该应用。在 Xcode 项目中，有两个方案。确保你选择了 *50 Shades of Ray* 方案，而不是 *Stripped* 方案。你稍后会用到那个方案。

在你享受完生成 Ray 的随机图片后，点击右上角的 *ObjC* `UIBarButtonItem`。

![](img/img128.png)

这个 `UIBarButtonItem` 绑定到一个 `IBAction`，该操作会打印出主可执行文件实现的所有方法，并将它们显示到控制台的 `stderr`。事实上，你可以在控制台输出中看到触发控制台输出的方法名！

在控制台中搜索方法 `-[ViewController dumpObjCMethodsTapped:]`。正是这个方法转储了主可执行文件中的所有 Objective-C 方法。

函数前面有一个数字（在我的例子中是 `4449531728`），它保存了这个 Objective-C 方法的起始地址。

不相信我？暂停执行并在 LLDB 中输入以下内容：

```
(lldb) image lookup -a 4449531728
```

你的地址会不同。这是在内存中查找地址 `4449531728` 的位置，并查看它与你的项目的关联。

```
Address: 50 Shades of Ray[0x00000001000017e0] (50 Shades of Ray.__TEXT.__text + 624)
Summary: 50 Shades of Ray`-[ViewController dumpObjCMethodsTapped:] at ViewController.m:36
```

太棒了。这告诉你内存中的位置 `4449531728` 是从 `-[ViewController dumpObjCMethodsTapped:]` 加载的。现在看看这个方法中的代码。

进入 *ViewController.m* 并查找 *dumpObjCMethodsTapped:*

具体细节不需要过于深入，但值得指出以下几点：

*   主可执行文件中实现的所有 Objective-C 类都通过 `objc_copyClassNamesForImage` 进行枚举。

*   对于每个类，都有逻辑来获取所有类方法和实例方法。

*   为了获取特定 Objective-C 类的类方法，你必须获取*元类*。不，这个术语不是某个穿着紧身牛仔裤、格子衬衫和留着胡子的时髦开发者编造的。元类是负责特定类静态方法的类。例如，所有以 *+* 开头的方法都是由元类实现的，而不是类本身。

*   所有方法都聚合到一个 `NSMutableDictionary` 中，其中每个方法的键是函数所在的内存位置。

### 使用 Script 引导你的探索

是时候使用 `script` LLDB 命令来探索 lldb 模块 API，并构建一个快速的概念验证，看看你将如何着手查找函数在内存中的起始地址。

在 LLDB 控制台中，为 `NSLog` 设置断点：

```
(lldb) b NSLog
```

你会得到多个 `SBBreakpointLocation` 命中。没关系。现在继续运行应用程序。

点击模拟器右上角的 *ObjC* `UIBarButtonItem`。

执行将在应用程序写入 `stderr` 之前停止。

使用全局变量 `lldb.frame`，深入研究有哪些 API 可供你获取 `NSLog` 函数的起始地址。

从全局变量开始，然后逐步构建。

```
(lldb) script print (lldb.frame)
```

你会得到 `SBFrame` 的 `__str__()` 表示。没什么新意。

```
frame #0: 0x000000010b472390 Foundation`NSLog
```

如果你决定使用 `gdocumentation` 来搜索 `SBFrame` 的文档（来自第 22 章“脚本桥接类与层次结构”），你会看到 `SBFrame` 有几个潜在的候选方法可以获取函数的起始地址。

`pc` 看起来很有趣，可以获取 `RIP` 寄存器（x64）或 `PC`（ARM64），但这只在函数开始时有效。你需要从 `SBFrame` 内的任何偏移量获取起始地址。

不幸的是，`SBFrame` 中没有 API 可以从函数内的任何指令偏移量获取起始地址。你需要将注意力转向 `SBFrame` 引用的其他类来获取所需内容。

获取 `SBFrame` 的 `SBSymbol` 引用：

```
(lldb) script print (lldb.frame.symbol)
```

`SBSymbol` 负责 `NSLog` 的实现偏移地址。也就是说，`SBSymbol` 会告诉你这个函数在模块中的实现位置；它不保存 `NSLog` 加载到内存中的实际地址。

但是，你可以使用 `SBAddress` 属性以及 `SBAddress` 的 `GetLoadAddress` API 来查找 `NSLog` 在当前进程中的起始位置。

```
(lldb) script print (lldb.frame.symbol.addr.GetLoadAddress(lldb.target))
```

你会得到一个十进制数。我得到了 `4484178832`。使用 LLDB 将其转换为十六进制，并将输出与 `NSLog` 的起始地址进行比较：

```
(lldb) p/x 4484178832
```

我得到的十六进制表示是 `0x000000010b472390`。

将你的输出与 `NSLog` 的起始地址进行比较，看看是否匹配。

![](img/img129.png)

哇！匹配了！这就是你重新符号化的救赎之路。

### lldb.value 与 NSDictionary

既然你已经在这里了，你可以再探索一件事。你将如何解析这个包含所有地址的 `NSDictionary`？

你将*几乎*逐字复制生成所有方法的代码，并将其应用于 `EvaluateExpression` API 以获取 `SBValue`。

你应该仍然暂停在 `NSLog` 的开头。跳转到调用帧 `-[ViewController dumpObjCMethodsTapped:]`。

```
(lldb) f 1
```

这将进入上一个帧 `dumpObjCMethodsTapped:`。你现在可以访问此方法内的所有变量，包括负责转储主可执行文件中所有实现方法的 `retdict`。

获取 `retdict` 引用的 `SBValue` 解释。

```
(lldb) script print (lldb.frame.FindVariable('retdict'))
```

这将打印 `retdict` 的 `SBValue`：

```
(__NSDictionaryM *) retdict = 0x000060800024ce10 10 key/value pairs
```

由于这是一个 `NSDictionary`，你实际上想要解引用这个值以便枚举它。

```
(lldb) script print (lldb.frame.FindVariable('retdict').deref)
```

你会得到一些更相关的输出（已截断）：

```
(__NSDictionaryM) *retdict = {
  [0] = {
    key = 0x000060800002bb80 @"4411948768"
    value = 0x000060800024c660 @"-[AppDelegate window]"
  }
  [1] = {
    key = 0x000060800002c1e0 @"4411948592"
    value = 0x000060800024dd10 @"-[ViewController toolBar]"
  }
  [2] = {
    key = 0x000060800002bc00 @"4411948800"
    value = 0x000060800024c7e0 @"-[AppDelegate setWindow:]"
  }
  [3] = {
    key = 0x000060800002bba0 @"4411948864"
    value = 0x000060800004afe0 @"-[AppDelegate .cxx_destruct]"
  }
```

这就是你想要开始的地方，因为它打印出了所有 `key` 对应的 `value`。



将此 `SBValue` 转换为 `lldb.value` 并赋值给变量 `a`。

```
(lldb) script a = lldb.value(lldb.frame.FindVariable('retdict').deref)
```

这是那种我更倾向于使用 `lldb.value` 而非 `SBValue` 的情况之一。从这里，你可以轻松探索此 `NSDictionary` 中的值。

打印此 `lldb.value` `NSDictionary` 中的第一个值。

```
(lldb) script (print a[0])
```

从那里，你可以获得 `key` 或 `value` 以供打印。

首先打印 `key`：

```
(lldb) script print (a[0].key)
```

你将得到类似以下的输出：

```
(__NSCFString *) key = 0x000060800002bb80 @"4411948768"
```

打印 `value`：

```
(lldb) script print (a[0].value)
```

这将打印类似以下的内容：

```
(__NSCFString *) value = 0x000060800024c660 @"-[AppDelegate window]"
```

![](img/img130.png)

如果你只想要返回值而不需要引用地址，你需要将此 `lldb.value` 转换回 `SBValue`，然后获取 `description`。

```
(lldb) script print (a[0].value.sbvalue.description)
```

这将为你获得所需的 `-[AppDelegate window]` 输出。请注意，你的方法可能有所不同。

如果你想转储此 `lldb.value` `a` 实例中的所有 `key`，可以使用 Python 列表推导式来转储所有键。

```
(lldb) script print ('\n'.join([x.key.sbvalue.description for x in a]))
```

你将得到类似以下的输出：

```
4411948768
4411948592
4411948800
4411948864
4411948656
4411948720
4411949072
4411946944
4411946352
4411946976
```

对于 `value` 采用相同的方法：

```
(lldb) script print ('\n'.join([x.value.sbvalue.description for x in a]))
```

现在你知道了如何解析这个 `NSDictionary`，假设它被放置在某个 JIT 代码中……

计划是将 `dumpObjCMethodsTapped:` 中的代码复制到 Python 脚本中，并让它作为 JIT 代码执行。然后，你将使用相同的流程从 `NSDictionary` 中解析它。

你在控制台中进行了大量探索。Xcode 确实会在 `DerivedData` 中保存控制台一段时间，但这不是一个安全的长期位置。在 Xcode 中，你可以转到 *Reports Navigator* 并点击其中一个 *Run* 项目来查看该会话的 lldb 控制台输出。

![](img/img131.png)

然后你可以右键单击以调出上下文菜单，并 *Show in Finder* 以显示实际的日志。将 `.xcresult` 文件复制到安全的地方。

![](img/img132.png)

你可以随时在 Xcode 中打开它来查看你的笔记。

听起来不错？准备好你的行动计划，然后进入下一节吧！

## “精简版” 50 Shades of Ray

是的，这个标题引起了你的注意，不是吗？

在 50 Shades of Ray 可执行文件的 Xcode 方案中，有一个名为 *Stripped 50 Shades of Ray* 的方案。

通过按 *Command-.* 或你偏好的任何方法停止当前进程的执行，然后选择 *Stripped 50 Shades of Ray* Xcode 方案。

![](img/img133.png)

此方案构建一个调试可执行文件，但会移除你在日常开发周期中已习惯的调试信息。

构建并运行可执行文件。此项目中包含一个 *共享符号断点*。启用此断点。

无需修改此符号断点，但值得注意的是此断点的作用。

![](img/img134.png)

此断点将在 `-[UIView initWithFrame:]` 处停止，并且有一个条件，仅当 `UIView` 是 `UIView` 的子类 `RayView` 类型时才停止。此 `RayView` 负责在应用程序中显示 Ray Wenderlich 的可爱图像。

点击 *Generate a Ray!* 按钮。执行将在 `-[UIView initWithFrame:]` 方法处停止。

查看堆栈跟踪。

![](img/img135.png)

堆栈帧 1 和 3 有一些有趣之处：其中没有调试信息。LLDB 默认为这些方法生成了合成函数名称。根据你的硬件，你可能会看到略有不同的顺序，但在回溯的顶部附近应该有两个被精简的帧。

在 LLDB 中确认这一点。

在 LLDB 中，确保你处于起始的 `initWithFrame:`。如果你在不同的帧中，或者你只是想确定你在正确的位置，请在 `lldb` 控制台中输入 `f 0`。

使用 `script` 查看帧零是否是合成的：

```
(lldb) script lldb.frame.symbol.synthetic
```

你将得到 `False`。这很合理，因为你知道这是 `initWithFrame:`。跳转到其中一个合成帧：

```
(lldb) f 1
```

执行之前的 `script` 逻辑：

```
(lldb) script lldb.frame.symbol.synthetic
```

这次你将得到 `True`。

这足以让你开始使用 Python 脚本。

## 构建 sbt.py

在 *starter* 文件夹中包含一个名为 *sbt.py* 的 Python 脚本。

将此脚本放入你的 `~/lldb` 目录。只要你安装了 `lldbinit.py` 脚本，这将把所有 Python 文件加载到 LLDB 目录中。

如果你没有按照第 25 章 “SB Examples, Improved Lookup” 中的步骤操作，你可以通过修改你的 `~/.lldbinit` 文件来手动安装 `sbt.py`。

一旦你将 `sbt.py` 文件放入 `~/lldb` 目录，请使用你在第 22 章 “Script Bridging Classes & Hierarchy” 中创建的 `reload_script` 重新加载 `~/.lldbinit` 中的命令。

检查 LLDB 是否正确识别了 `sbt` 命令：

```
(lldb) help sbt
```

如果 LLDB 识别该命令，你将获得一些帮助文本。这将是 `sbt` 命令的起点。

在符号断点仍然激活且程序停止的情况下，通过在 `lldb` 控制台中输入 `sbt` 来运行脚本。

你应该会看到与之前相同的堆栈跟踪，其中有一些被精简的帧，因为你还没有添加重新符号化符号的逻辑。

是时候进行一些修改来解决这个问题了。

## 实现代码

JIT 代码已经设置好了。你需要做的就是调用它，然后将返回的 `NSDictionary` 与任何合成的 `SBValue` 进行比较。

找到 `processStackTraceStringFromAddresses` 并搜索这些注释：

```
 # New content start 1
    # New content end 1
```

在此处添加一些新代码，调用 JIT 代码以在 `NSDictionary` 中生成潜在方法列表：

```
 # New content start 1
    methods = target.EvaluateExpression(script,
                                        generateOptions())
    methodsVal = lldb.value(methods.deref)
    # New content end 1
```

你已经调用了返回 `NSDictionary` 表示的代码，并将其赋值给 `SBValue` 实例变量 `methods`。

你可以将 `SBValue` 转换为 `lldb.value`（技术上它只是一个 `value`，但如果我不包含模块，你可能会感到困惑）并将其赋值给变量 `methodsVal`。

现在是 Python 代码的最后一部分。你需要做的就是确定 `SBFrame` 的 `SBSymbol` 是否是 `synthetic` 的，并执行相应的逻辑。

在 `processStackTraceStringFromAddresses` 中更下方搜索以下被注释掉的代码：

```
 # New content start 2
    name = symbol.name
    # New content end 2
```

将其更改为如下所示：

```
 # New content start 2
  if symbol.synthetic: # 1
      children = methodsVal.sbvalue.GetNumChildren() # 2
      name = symbol.name + r' ... unresolved womp womp' # 3

      loadAddr = symbol.addr.GetLoadAddress(target) # 4

      for i in range(children):
          key = long(methodsVal[i].key.sbvalue.description) # 5
          if key == loadAddr:
              name = methodsVal[i].value.sbvalue.description # 6
              break
  else:
      name = symbol.name # 7

  # New content end 2

  offset_str = ''
```

分解一下，你有以下内容：



1.  你正在枚举那些出现在此代码块作用域之外的帧。对于每个符号，都会执行检查以确定该符号是否为 `synthetic`（合成符号）。如果是，则将其内存地址与收集到的 `NSDictionary` 地址字典进行比较。

2.  这会获取 `lldb.value` 中的子项数量，并检查是否与 Objective-C 类列表中的某个类匹配。

3.  无论如何，都需要为堆栈跟踪的显示生成一个对 `name` 变量的有效引用。你选择表明你知道这是一个合成函数，但如果后续逻辑未能产生结果，则无法解析它。

4.  这会获取所讨论的合成函数在内存中的地址。

5.  `lldb.value` 提供的 `key` 值内部由 `NSNumber` 构成，因此你需要获取此方法的 `description` 并将其转换为数字。令人困惑的是，它也被赋值给了一个名为 `key` 的 Python 变量。

6.  如果 `key` 变量等于 `loadAddr`，则匹配成功。将 `name` 变量赋值为 `NSDictionary` 中该变量的 `description`。

应该就是这样了。保存你的工作，并使用 `reload_script` 重新加载 LLDB 内容，然后试一试。

假设你仍然处于 `Stripped 50 Shades of Ray` 方案中，并且暂停在仅在 `UIView` 的 `initWithFrame:` 中停止的符号断点（带有特殊条件），在调试器中运行 `sbt` 命令，看看原本不可用的帧现在是否有符号了。

```
(lldb) sbt
frame #0 : 0x11466a130 UIKitCore`-[UIView initWithFrame:]
frame #1 : 0x1042b1d78 ShadesOfRay`-[RayView initWithFrame:] + 556
frame #2 : 0x1042b12f8 ShadesOfRay`-[ViewController generateRayViewTapped:] + 72
frame #3 : 0x1141fb6c8 UIKitCore`-[UIApplication sendAction:to:from:forEvent:] + 96
```

完美。

## 关键点

*   使用 `SBTarget` 的 `EvaluateExpression` 命令允许你在运行应用程序的上下文中，从你的 Python 脚本执行 Swift 或 Objective-C 代码。

*   Objective-C 运行时可以访问应用程序中的*所有*方法，无论符号是否被剥离。

*   在规划 LLDB 脚本时，使用交互式控制台来尝试各种想法。

*   控制台日志存储在 `DerivedData` 中，如果你想保留它们以供参考，需要将它们移动到安全的地方。

## 接下来该怎么做？

恭喜！你已经成功使用 Objective-C 运行时为剥离了符号的二进制文件重新添加了符号！正确应用 Objective-C 所能做到的事情真是令人难以置信。

这个脚本仍然存在一些缺陷。它无法很好地处理 Objective-C 块（blocks）。然而，仔细研究块的实现方式以及探索 lldb Python 模块*可能*会揭示一种方法来指示那些已被剥离的 Objective-C 块函数。

此外，此脚本不适用于 release 模式的 iOS 可执行文件。LLDB 将无法找到函数供合成的 `SBSymbol` 引用起始地址。这意味着你必须手动在 ARM64 汇编中向上搜索，直到偶然发现一条看起来像函数开头的汇编指令（你能猜到要寻找哪些指令吗？）。

如果这些脚本扩展功能不吸引你，可以尝试研究如何为 Swift 可执行文件重新添加符号。挑战难度肯定会提升一个数量级，但使用 LLDB 仍然在可行范围内。祝你玩得开心！

# 第 27 章：SB 示例，Malloc 日志记录

作为本节的最后一章，你将经历我自己为理解 `MallocStackLogging` 环境变量如何用于在对象创建时获取堆栈跟踪所采取的相同步骤。

从那里，你将创建一个自定义 LLDB 命令，该命令可以提供对象在内存中被分配或释放时的堆栈跟踪——即使堆栈跟踪早已从调试器中消失。

知道对象在程序中创建位置的堆栈跟踪不仅对逆向工程有用，而且在日常调试中也有很大的用例。当进程崩溃时，了解该内存的历史记录以及在你的进程崩溃之前发生的任何分配或释放事件是非常有帮助的。

这是另一个使用堆栈相关逻辑的脚本示例，但本章将重点介绍探索、学习然后实现一个相当强大的自定义命令的完整周期。

## 设置脚本

本章有几个脚本需要使用（并实现！）。让我们逐一介绍它们以及你将如何使用它们：

*   `msl.py`：这是你将在本章中处理的命令（`MallocStackLogging` 的缩写）脚本。它包含了逻辑的基本框架。

*   `lookup.py`：等等——你已经创建了这个命令，对吧？是的，但我会给你我自己的 `lookup` 命令版本，它以更丑陋的代码为代价增加了一些额外的选项。你将使用其中一个选项将搜索过滤到进程内的特定模块。

*   `sbt.py`：这个命令获取带有未符号化符号的回溯，并将其符号化。你在上一章创建了它，并且在本章的最后会需要它。以防你没有完成上一章，它已包含在本章的资源中供你安装。

*注意*：这些脚本也包含在附录 C “实用 Python 脚本”中。查看它以获取一些其他关于 LLDB 脚本的新颖想法。需要注意的是，附录 C 中的许多脚本都依赖于其他文件，因此如果你尝试只使用一个脚本，那么在包含完整文件集之前它可能无法编译。

现在进行常规设置。将本章 `starter` 目录中找到的所有 Python 文件复制到你的 `~/lldb` 目录中。我假设你已经按照第 25 章 “SB 示例，改进的 Lookup” 中的说明设置好了 `lldbinit.py` 文件。

在终端中启动一个 LLDB 会话，并运行所有 `help` 命令以确保每个脚本都已成功加载：

```
(lldb) help msl
(lldb) help lookup
(lldb) help sbt
```

## MallocStackLogging 详解

以防你不熟悉 `MallocStackLogging` 环境变量，当 `MallocStackLogging` 环境变量设置为 `true` 时，它将监控并记录堆上内存的分配和释放。非常棒！

`starter` 目录中包含了上一章的 `50 Shades of Ray` Xcode 项目，并为本章添加了一些额外的逻辑。打开该项目。

在运行之前，你需要根据你的目的修改方案。选择 `50 Shades of Ray` 方案（确保名称中没有 “Stripped”），然后按 `Command-Shift-<` 来编辑方案。

![](img/img136.png)

1.  选择 `Run`。

2.  选择 `Diagnostics`。

3.  选择 `Malloc Stack Logging`，然后选择 `All Allocation and Free History`。

启用此环境变量后，构建 `50 Shades of Ray` 程序并运行它。

如果 `MallocStackLogging` 环境变量已启用，你将看到 LLDB 控制台输出一些类似以下的内容：

```
ShadesOfRay(12911,0x104e663c0) malloc: stack logs being written into /tmp/stack-logs.12911.10d42a000.ShadesOfRay.gjehFY.index

ShadesOfRay(12911,0x104e663c0) malloc: recording malloc and VM allocation stacks to disk using standard recorder

ShadesOfRay(12911,0x104e663c0) malloc: process 12673 no longer exists, stack logs deleted from /tmp/stack-logs.12673.11b51d000.ShadesOfRay.GVo3li.index
```

不要担心输出的细节；只需寻找类似这样的输出存在即可，因为它表明 `MallocStackLogging` 正在正常工作。

当应用程序运行时，点击底部的 `Generate a Ray` 按钮。

![](img/img137.png)



一旦创建了新的 Ray（也就是说，你在模拟器中看到 Ray Wenderlich 那张极具创新精神且英俊的面孔弹出），请执行以下步骤：

![](img/img138.png)

1.  选择位于 Xcode LLDB 控制台顶部的 *Debug Memory Graph*。

2.  在左侧面板中选择 *Show the Debug navigator*。

3.  在左侧面板底部，选择 *Show only content from workspace*。

4.  选择引用 *RayView* 的内存地址。

5.  在 Xcode 的右侧面板中，确保选中了 *Show the Memory Inspector*。

一旦你完成了所有这些步骤，你就能通过 Xcode 窗口右侧的 *Backtrace* 部分，获得这个 `RayView` 实例被创建时的精确堆栈跟踪。这多酷啊？！Xcode（及其*众多*模块）的作者们通过这些内存调试功能让我们的生活轻松了一些！

### 攻击计划

你已经看到可以为实例化的对象获取堆栈跟踪，但你将做得比 Apple 更好。

你的命令将能够通过 LLDB 随意开启 `MallocStackLogging` 功能，这意味着你不必依赖环境变量。这还有一个额外的好处：如果你在调试会话期间忘记开启它，你不需要重启你的进程。

那么，你打算如何弄清楚这个 `MallocStackLogging` 功能是如何工作的呢？

当我完全不知道从哪里开始探索内置代码时，我会遵循以下相当宽松的流程，并根据场景或输出调整查询：

*   我会寻找一些关键点，在那里我可以安全地假设某些感兴趣的逻辑会被执行。如果我知道我可以复制某些感兴趣的操作，我会在监控它的同时强制该操作发生。

*   当监控感兴趣的代码时，我会使用各种工具，如 LLDB 或 DTrace（你将在下一节中了解），来找到包含感兴趣代码的模块。再次说明，模块是动态库、框架、`NSBundle` 或类似的东西。

*   一旦我找到了感兴趣的模块，我会转储该模块的所有代码，然后使用各种自定义脚本（如 `lookup.py`）来过滤我需要的内容。

*   如果我找到一个看起来与我兴趣相关的特定函数，我会先尝试在网上搜索它。我经常在 Apple 的开源代码网站（[`opensource.apple.com/`](https://opensource.apple.com/)）上找到一些非常有用的提示，这些提示揭示了如何使用我所发现的内容。

*   通过搜索 Apple 的开源 URL，我会尽可能多地获取关于感兴趣代码的上下文信息。有时 C/C++ 源文件中的代码会让我了解如何将参数构造成函数调用，或者我可能会在头文件中获得代码或其用途的描述。

*   如果从网络搜索中找不到任何文档，我会在感兴趣的代码上设置断点，看看是否能自然地触发该函数。一旦命中，我会探索堆栈帧和寄存器，看看传递了什么样的参数，以及上下文是什么。

你将遵循这些相同的步骤，看看 `MallocStackLogging` 的代码位于何处，探索负责处理堆栈跟踪逻辑的模块，然后探索该模块中任何感兴趣的代码。

让我们开始吧！

## 寻找起点

正如你刚才看到的，当启用 `MallocStackLogging` 时，Xcode 为任何分配的对象提供了一个特殊的回溯。继续构建并运行应用程序，然后点击 `Generate a Ray!` 几次以创建一些 `RayView` 实例。现在使用 *Debug Memory Graph* 几次来停止应用程序。现在检查一些 `RayView` 实例以寻找模式。

你可能会注意到的一件事是，内存检查器中*所有*的 malloc 堆栈跟踪在帧 0 中都有类似这样的内容：

```
_malloc_zone_calloc_instrumented_or_legacy
```

在 LLDB 控制台中，使用 `lookup` 命令看看是否能在任何地方找到它：

```
(lldb) lookup _malloc_zone_calloc_instrumented_or_legacy
```

从输出中，你可以看到有一个 `.dylib` 包含该符号：

```
****************************************************
1 hits in: libsystem_malloc.dylib
****************************************************
_malloc_zone_calloc_instrumented_or_legacy
```

*注意*：你的堆栈跟踪可能显示的是 *`_malloc_zone_calloc`* 而不是帧 0 中的 *`_malloc_zone_calloc_instrumented_or_legacy`*。

模块名称 *libsystem_malloc.dylib* 符合实现 malloc 堆栈记录相关逻辑的东西。是这个吗？也许。值得检查吗？绝对值得！

深入研究这个模块，看看它能为你提供什么。

使用 `lookup` 命令，探索 *libsystem_malloc.dylib* 模块实现的所有你可以在进程中执行的方法。

```
(lldb) lookup . -m libsystem_malloc.dylib
```

在 iOS 16.0 中，我得到了 593 个结果。我*可以*浏览所有这些方法，但作为一个调试人员，我变得越来越懒了。让我们只搜索与单词“log”（用于记录）相关的所有内容，看看我们能得到什么。在 LLDB 中输入以下内容：

```
(lldb) lookup [lL]og -m libsystem_malloc.dylib
```

使用不区分大小写的搜索在 `libsystem_malloc.dylib` 模块中搜索单词 `log`，我得到了 26 个结果。

这个命中数量足够应付了。另一种过滤 593 个结果的方法是使用 Xcode LLDB 控制台右下角的 *Filter*。只需记住在完成后清除过滤器，否则你会因为所有 lldb 命令都没有输出而抓狂。

这些函数中有看起来有趣的吗？当然有！以下是一些看起来有趣的函数：

```
__mach_stack_logging_get_frames

__mach_stack_logging_get_frames_for_stackid

turn_off_stack_logging

turn_on_stack_logging

_malloc_register_stack_logger
```

其中，*turn_on_stack_logging* 和 *__mach_stack_logging_get_frames* 看起来值得深入研究。

你已经找到了感兴趣的模块，以及一些值得进一步探索的函数。是时候跳到互联网上看看有什么了。

### 搜索 JIT 函数候选者

搜索任何与 *turn_on_stack_logging* 相关的代码。看看这个搜索查询：

![](img/img139.png)

在我写这篇文章的时候，我从 Google 得到了三个结果（嗯，实际上在关闭“排除类似搜索”时是八个结果，但这不是重点）。

这些函数并不出名，通常也不会在 Apple 以外的任何圈子中讨论。事实上，我相当确信 Apple 的大多数 iOS 应用程序开发者也不知道它们，因为他们什么时候会用它们来编写应用程序呢？

这些东西属于 Apple 的底层 C 开发者，我们完全忽视了他们。

从 Google 搜索中，查看 Apple 开源站点上的 libmalloc（[`opensource.apple.com/source/libmalloc/libmalloc-116/private/stack_logging.h.auto.html`](https://opensource.apple.com/source/libmalloc/libmalloc-116/private/stack_logging.h.auto.html)）头文件中的以下代码：

```
typedef enum {
  stack_logging_mode_none = 0,
  stack_logging_mode_all,
  stack_logging_mode_malloc,
  stack_logging_mode_vm,
  stack_logging_mode_lite
} stack_logging_mode_type;

extern boolean_t turn_on_stack_logging(stack_logging_mode_type mode);
```

这是一些*非常好的*信息。`turn_on_stack_logging` 函数期望一个类型为 `int`（C 枚举）的参数。枚举 *stack_logging_mode_type* 告诉你，如果你想要 *stack_logging_mode_all* 选项，它的值将是 1。

你将进行一个实验：关闭堆栈记录环境变量，通过 LLDB 执行上述函数，然后看看在调用 `turn_on_stack_logging` 后，Xcode 是否会为任何 malloc 的对象记录堆栈跟踪。



在进行下一步之前，你首先需要探索另一个函数：`__mach_stack_logging_get_frames`。

### 探索 `__mach_stack_logging_get_frames`

幸运的是，`__mach_stack_logging_get_frames` 也可以在同一个头文件中找到。该函数的签名如下所示：

```
extern kern_return_t __mach_stack_logging_get_frames(
                                        task_t task,   
                          mach_vm_address_t address,
             mach_vm_address_t *stack_frames_buffer,
                          uint32_t max_stack_frames,
                                   uint32_t *count);
    /* Gets the last allocation record (malloc, realloc, or free) about address */
```

这是一个很好的起点，但如果你对某些参数的获取方式不是 100%确定怎么办？例如，`task_t task` 到底是什么？这基本上是一个指定该函数要作用于哪个进程的参数。但如果你不知道这一点呢？

当你对这类事情不确定时，使用 Google 搜索任何包含 `__mach_stack_logging_get_frames` 的实现文件会很有帮助。

经过一番随意的搜索，[heap_find.cpp](https://llvm.org/svn/llvm-project/lldb/trunk/examples/darwin/heap_find/heap/heap_find.cpp) 这个 URL 为理解该函数期望的第一个参数提供了线索。

该文件包含以下代码：

```
task_t task = mach_task_self();
/* Omitted code.... */
    stack_entry->address = addr;
    stack_entry->type_flags = stack_logging_type_alloc;
    stack_entry->argument = 0;
    stack_entry->num_frames = 0;
    stack_entry->frames[0] = 0;

    err = __mach_stack_logging_get_frames(task,
                       (mach_vm_address_t)addr,
                           stack_entry->frames,
                                    MAX_FRAMES,
                      &stack_entry->num_frames);

    if (err == 0 && stack_entry->num_frames > 0) {
      // Terminate the frames with zero if there is room
      if (stack_entry->num_frames < MAX_FRAMES)
        stack_entry->frames[stack_entry->num_frames] = 0;
    } else {
      g_malloc_stack_history.clear();
    }
  }
}
```

`task_t` 参数有一个简单的方法来获取代表当前进程的任务，即通过位于 `libsystem_kernel.dylib` 中的 `mach_task_self` 函数。你可以使用 LLDB 的 `lookup` 命令自行确认这一点。

## 测试这些函数

为了防止你无聊到流泪，我已经在应用程序内部实现了 `__mach_stack_logging_get_frames` 的逻辑。

希望你的应用程序还在运行。如果没有，请在仍然启用 `MallocStackLogging` 的情况下启动应用程序。

在 Xcode 中先构建你的概念验证（proof-of-concept）JIT 代码总是一个好主意，一旦它能工作，然后（并且只有在那时！）再将其转移到你的 LLDB 脚本中。如果你试图直接在 LLDB 中编写你的 POC JIT 脚本代码，你会恨透自己的。相信我。

在 Xcode 中，导航到 `stack_logger.cpp` 文件。`__mach_stack_logging_get_frames` 是用 C++ 编写的，因此你需要使用 C++ 代码来执行它。

该文件中唯一的函数是 `trace_address`：

```
void trace_address(mach_vm_address_t addr) {

  typedef struct LLDBStackAddress {
    mach_vm_address_t *addresses;
    uint32_t count = 0;
  } LLDBStackAddress;   // 1

  LLDBStackAddress stackaddress; // 2
  __unused mach_vm_address_t address = (mach_vm_address_t)addr;
  __unused task_t task = mach_task_self_;  // 3

  stackaddress.addresses = (mach_vm_address_t *)calloc(100,
                                sizeof(mach_vm_address_t)); // 4

  __mach_stack_logging_get_frames(task,
                               address,
                stackaddress.addresses,
                                   100,
                  &stackaddress.count); // 5

  // 6
  for (int i = 0; i < stackaddress.count; i++) {

    printf("[%d] %llu\n", i, stackaddress.addresses[i]);
  }

  free(stackaddress.addresses); // 7
}
```

分解时间到！

1.  众所周知，LLDB 只允许你返回一个对象进行求值。但是，作为一个富有创造力的、弦理论版本的你，可以创建包含任何你想要返回的类型的 C 结构体。
2.  声明该结构体的一个实例，以便在函数内使用。
3.  还记得之前引用的 `mach_task_self` 吗？全局变量 `mach_task_self_` 就是调用 `mach_task_self` 时返回的值。
4.  由于你处于更底层，没有 ARC 来帮助你在堆上分配项目。你正在分配 100 个 `mach_vm_address_t`，这对于处理任何堆栈跟踪来说都绰绰有余。
5.  然后执行 `__mach_stack_logging_get_frames`。如果存在任何堆栈跟踪信息，`LLDBStackAddress` 结构体的 `addresses` 数组将被填充相应的地址。
6.  打印出它找到的所有地址。
7.  最后，释放你创建的 `mach_vm_address_t` 对象。

是时候试一试了！

### LLDB 测试

确保应用程序正在运行，然后点击 *Generate a Ray!* 按钮几次。再次点击 *Debug Memory Graph* 按钮以暂停应用程序并调出图形。

我的模拟器上有三个奇妙而神奇的 Ray Wenderlich 头像，因此我得到以下输出：

![](img/img140.png)

获取其中任何一个地址，并在 `trace_address` 函数中执行逻辑：

```
(lldb) po trace_address(0x152d047c0)
```

你将得到如下所示的输出（已截断）：

```
[0] 4362273848
[1] 4346078816
[2] 4340224704
[3] 4711642824
[4] 4701717412
[5] 4701577380
[6] 4701577128
[7] 4711642824
[8] 4705047740
[9] 4705048576
...
```

*注意*：如果你没有得到任何输出，请确保你已将 *Malloc Stack Logging* 设置为 *All Allocations and Free History*。

这些是创建此对象的代码的实际地址。使用 `image lookup` 验证第一个地址是内存中的代码：

```
(lldb) image lookup -a 4362273848
```

你将获得有关该函数的详细信息：

```
Address: libsystem_malloc.dylib[0x000000000000f485] (libsystem_malloc.dylib.__TEXT.__text + 56217)
Summary: libsystem_malloc.dylib`calloc + 30
```

获取内存地址信息的方法不止一种。现在使用 `SBAddress` 从该地址获取信息：

```
(lldb) script print lldb.SBAddress(4454012240, lldb.target)
```

你将得到栈帧 0，格式略有不同，如下所示：

```
libsystem_malloc.dylib`_malloc_zone_calloc_instrumented_or_legacy + 220
```

知道获取相同数据的不同方法在编写脚本以及处于不同上下文、有不同对象可用时会派上用场。

### 使用 `lldb.value` 导航 C 数组

你将再次使用 `lldb.value` 类来解析在执行此函数时内联生成的 C 结构体的返回值。

在 `trace_address` 函数的末尾设置一个 GUI 断点。

![](img/img141.png)

使用 LLDB 执行相同的函数，但遵守断点，并记得将地址替换为你的一个 `RayView` 实例：

```
(lldb) e -lobjc++ -O -i0 -- trace_address(0x00007fa838414330)
```

执行将在 `trace_address` 的最后一行停止。你知道该怎么做。获取 C 结构体 `LLDBStackAddress` 的引用 `stackaddress`。

```
(lldb) script print (lldb.frame.FindVariable('stackaddress'))
```

如果成功，你将得到 `stackaddress` 变量的合成格式：

```
(LLDBStackAddress) stackaddress = {
  addresses = 0x00007fa838515cd0
  count = 30
}
```

将此结构体转换为 `lldb.value` 并将引用命名为 `a`：

```
(lldb) script a = lldb.value(lldb.frame.FindVariable('stackaddress'))
```

确保 `a` 有效：

```
(lldb) script print (a)
```

你现在可以轻松地在 `lldb.value` 内部引用你在 `LLDBStackAddress` 结构体中声明的变量。在 LLDB 中输入以下内容：

```
(lldb) script print (a.count)
```

你将得到栈帧计数：

```
(uint32_t) count = 30
```



`LLDBStackAddress` 结构体内部的 `addresses` 数组是什么情况？

```
(lldb) script print (a.addresses[0])
```

这是第一个栈帧的内存地址。那么在栈帧 2 中找到的 `generateRayViewTapped:` 方法呢？

```
(lldb) script print (a.addresses[2])
```

你会得到类似这样的结果：

```
(mach_vm_address_t) [2] = 4454012240
```

你看到这个工具是如何逐步构建起来的吗？从寻找感兴趣项目的瓶颈点，到探索模块中的代码，再到在 Apple 开源网站（[`opensource.apple.com/`](https://opensource.apple.com/)）上研究有用的信息片段，最后在跳转到 LLDB Python 代码之前在 Xcode 中实现概念验证——这一切背后蕴含着强大的能力。

别停下脚步——现在是*实现命令*的时候了！

## 将数字转换为栈帧

本章的 *starter* 目录中包含了用于 malloc 脚本日志记录的 *msl.py* 脚本。你已经在前面的“设置脚本”部分安装了这个 `msl.py` 脚本。

不幸的是，这个脚本目前功能有限，因为它不会产生任何输出。是时候改变这一点了。

在你喜欢的编辑器中打开 `~/lldb/msl.py`。找到 `handle_command` 并添加以下代码：

```
command_args = shlex.split(command)
parser = generateOptionParser()
try:
    (options, args) = parser.parse_args(command_args)
except:
    result.SetError(parser.usage)
    return

cleanCommand = args[0]
process = debugger.GetSelectedTarget().GetProcess()
frame = process.GetSelectedThread().GetSelectedFrame()
target = debugger.GetSelectedTarget()
```

所有这些逻辑对你来说应该不陌生，因为这是启动命令所需的“前导”部分。唯一值得注意的是，你选择省略了有时在 `shlex.split(command)` 中使用的 `posix=False` 参数。没有必要提供这个参数，因为这个命令不会处理任何奇怪的反斜杠或破折号字符。这也意味着从 `options` 和 `args` 变量解析输出会更加清晰。

现在你已经有了基本的脚本框架，在你刚刚编写的代码下方添加以下内容（这是脚本的核心部分）：

```
# 1
script = generateScript(cleanCommand, options)

# 2
sbval = frame.EvaluateExpression(script, generateOptions())

# 3
if sbval.error.fail:
    result.AppendMessage(str(sbval.error))
    return

val = lldb.value(sbval)
addresses = []

# 4
for i in range(val.count.sbvalue.unsigned):
    address = val.addresses[i].sbvalue.unsigned
    sbaddr = target.ResolveLoadAddress(address)
    loadAddr = sbaddr.GetLoadAddress(target)
    addresses.append(loadAddr)

# 5
retString = processStackTraceStringFromAddresses(
                                        addresses,
                                           target)

# 6
freeExpr = 'free('+str(val.addresses.sbvalue.unsigned)+')'
frame.EvaluateExpression(freeExpr, generateOptions())
result.AppendMessage(retString)
```

以下是需要关注的要点：

1.  使用我提供的 `generateScript` 函数，它返回一个字符串，其中包含与 `trace_address` 函数中大致相同的代码。

2.  执行代码。你知道这将返回一个 `SBValue`。

3.  进行健全性检查，查看 `EvaluateExpression` 是否失败。如果失败，则输出错误并提前退出。

4.  这个 for 循环枚举 `val` 对象中的内存地址（这些地址是 `script` 代码的输出），并将它们提取到 `addresses` 列表中。

5.  现在地址已经被提取到列表中，你将该列表传递给一个预定义的函数进行处理。这将返回你将要输出的堆栈跟踪字符串。

6.  最后，你手动释放内存，因为你是一个良好的内存公民，总是会清理自己留下的痕迹。你编写的大多数脚本都会泄漏内存，但现在你对这些东西更加熟练了，是时候做正确的事情，`free` 任何已分配的内存了。

跳回到 Xcode LLDB 控制台并重新加载你的内容：

```
(lldb) reload_script
```

假设没有错误，从内存图中获取一个 `RayView` 的引用。一旦你有了 `RayView` 的引用，就在其上运行你新创建的 `msl` 命令，如下所示：

```
(lldb) msl 0x00007fa838414330
```

你会得到与 Xcode 中一样的预期输出！

```
frame #0 : 0x11197d485 libsystem_malloc.dylib`calloc + 30
frame #1 : 0x10d3cbba1 libobjc.A.dylib`class_createInstance + 85
frame #2 : 0x10d3d5de4 libobjc.A.dylib`_objc_rootAlloc + 42
frame #3 : 0x10cde7550 ShadesOfRay`-[ViewController generateRayViewTapped:] + 64
frame #4 : 0x10e512d22 UIKit`-[UIApplication sendAction:to:from:forEvent:] + 83
```

恭喜！你已经创建了一个可以获取对象堆栈跟踪的脚本。现在是时候升级并给这个脚本添加一些酷炫的选项了！

## 从 Swift 对象获取堆栈跟踪

好吧——我知道你想让我谈谈 Swift 代码。你也会涵盖一个 Swift 示例。

在 50 Shades of Ray 应用中包含一个 Swift 模块，巧妙地命名为 *SomeSwiftModule*。在这个模块中有一个名为 `SomeSwiftCode` 的类，其中有一个静态变量，可以满足你对单例的需求。

*SomeSwiftCode.swift* 中的代码简单得不能再简单了：

```
public final class SomeSwiftCode {
  private init() {}
  static let shared = SomeSwiftCode()
}
```

你将使用 LLDB 调用这个单例，并检查创建此函数的堆栈跟踪。

首先，你必须导入你的 Swift 模块！在 LLDB 中输入以下内容：

```
(lldb) e -lswift -O -- import SomeSwiftModule
```

如果上述操作成功，你将不会得到任何结果。

在 LLDB 中，访问单例，如下所示：

```
(lldb) e -lswift -O -- SomeSwiftCode.shared
```

你会得到这个对象的地址：

```
<SomeSwiftCode: 0x600000033640>
```

现在你将把这个地址传递给 `msl` 命令。在此地址上使用 `msl` 命令：

```
(lldb) msl 0x600000033640
```

你会得到预期的堆栈跟踪。

让我们跳到我想简要讨论的最后一个主题：如何构建这些脚本，以便在 LLDB 脚本中创建功能时“不要重复自己”。

## DRY Python 代码

停止应用程序！在方案中，选择 *Stripped 50 Shades of Ray* Xcode 方案。

确保在 `Stripped 50 Shades of Ray` 方案中未选中 `MallocStackLogging` 环境变量。

![](img/img142.png)

很好。Ray 表示赞同。

是时候尝试 `turn_on_stack_logging` 函数了。构建并运行应用程序。

正如你在上一章中发现的，“Stripped 50 Shades of Ray”方案会剥离主可执行文件的内容，因此没有可用的调试信息。在使用 `msl` 命令时请记住这个事实。

一旦应用程序启动并运行，点击 *Generate a Ray!* 按钮以创建 `RayView` 的新实例。由于 `MallocStackLogging` 未启用，让我们看看会发生什么……

再次打开 *Debug Memory Graph* 并找到一个 `RayView` 实例。注意在 *Memory inspector* 中没有回溯信息。

看看 `msl` 命令是否适用于此地址：

```
(lldb) msl 0x1268051d0
```

没有任何输出。不过这是有道理的，因为环境变量没有提供给进程。是时候回过头来调用 `turn_on_stack_logging` 看看它做了什么。在 LLDB 中输入以下内容：

```
(lldb) po turn_on_stack_logging(1)
```

你会得到一些类似于为进程提供 `MallocStackLogging` 环境变量时的输出：

![](img/img143.png)

恢复执行，并通过点击底部按钮创建另一个 `RayView` 实例。

完成后，返回 *Debug Memory Graph* 视图并检查你所有的 `RayView` 实例。你自打开日志记录以来创建的任何实例现在都应该有回溯信息了。

复制这个新地址并对其应用 `msl` 命令。

```
(lldb) msl 0x00007f8250f0a170
```

这将给你堆栈跟踪！

![](img/img144.png)



这太棒了！你可以随意启用 malloc 日志记录，监控任何分配或释放事件，而无需重启进程。

等等等等。先停一下……这里有个符号被剥离了。

![](img/img145.png)

Ray 可不喜欢被剥离的函数。

如果你还记得上一章，你创建了 `sbt` 命令来对堆栈跟踪进行符号化。在 `sbt.py` 脚本中，你创建了 `processStackTraceStringFromAddresses` 函数，它接收一个数字列表（代表代码的内存地址）和 `SBTarget`。然后这个函数返回一个可能已符号化的堆栈跟踪字符串。

你已经完成了编写这个函数的艰苦工作，为什么不把这项工作包含在 `msl.py` 脚本中，以便选择性地执行它呢？

跳到 `msl.py` 函数的最顶部，添加以下导入语句：

```
import sbt
```

在 `msl.py` 的 `handle_command` 函数中，找到以下代码：

```
retString = sbt.processStackTraceStringFromAddresses(
                                            addresses,
                                               target)
```

将该代码替换为以下内容：

```
if options.resymbolicate:
    retString = sbt.processStackTraceStringFromAddresses(
                                                addresses,
                                                   target)
else:
    retString = processStackTraceStringFromAddresses(
                                        addresses,
                                           target)
```

你正在有条件地检查 `options.resymbolicate` 选项（我已经为你设置好了）。如果为 `True`，则调用 `sbt` 模块中的逻辑，看看它是否能生成一个重新符号化的函数字符串。

由于你编写该函数时使其具有通用性并能处理 Python 数字列表，你可以轻松地将此信息从你的 `msl` 脚本中传递过去。

在你测试之前，还有一个最后的组件需要实现。你需要创建一个便捷命令来启用 `turn_on_stack_logging`。

跳到 `__lldb_init_module` 函数（仍在 `msl.py` 中），添加以下代码行：

```
debugger.HandleCommand('command alias enable_logging expression -lobjc -O -- extern void turn_on_stack_logging(int); turn_on_stack_logging(1);')
```

这声明了一个便捷命令，通过调用 `libsystem_malloc.dylib` 中的方法来打开 malloc 堆栈日志。等等什么？请记住，`.dylib` 作为运行时的一部分始终被加载，并且与你所知的某些语言不同，你不必仔细导入和定义所有内容才能使用它，只需调用该函数即可。如果有任何东西，*任何东西*匹配该签名，代码就会运行。

太棒了！完成了！跳回 Xcode 并重新加载你的脚本：

```
(lldb) reload_script
```

在之前的 `RayView` 上使用 `--resymbolicate` 选项，以查看完全符号化的堆栈形式。

```
(lldb) msl 0x00007f8250f0a170 -r
```

![](img/img146.png)

面对这完全美丽的堆栈跟踪，我简直幸福得要哭了。吸鼻子。

## 关键点

*   一些 Xcode 功能只是 LLDB 的包装器，因此增强它们是练习创建脚本的好方法。

*   *Malloc 堆栈日志* 会在对象分配和释放时记录日志。

*   *Malloc 堆栈日志* 有 *所有分配和释放历史* 和 *所有分配* 选项。*释放历史* 选项记录更多数据。

*   使用 `image lookup -rn` 或我们自定义的 `lookup` 来搜索你发现的任何有趣的符号名称，作为探索的第一步。

*   搜索 `https://opensource.apple.com` 以查找头文件，这些文件通常包含你在其他地方找不到的有用注释和文档。

*   在 Xcode 中编写和测试任何你稍后想作为 JIT 代码引入 Python 脚本的函数。在脚本中调试 JIT 代码的工具实际上不存在。

*   Python 脚本可以导入 Python 脚本。在编写代码时，始终寻找重构的方法，以便你可以在多个地方重用你最好的工作。

## 接下来去哪里？

希望这个想法、研究和实施的完整循环已被证明是有用的，甚至激励你创建自己的脚本。在你的 `[i|mac|tv|watch]OS` 设备上已存在的众多框架中，隐藏着许多强大的功能。

你需要做的就是找到这些隐藏的宝石，并利用它们来制作一些疯狂的商业调试工具，甚至用于逆向工程以更好地理解正在发生的事情。

以下是你应该在实际 iOS 设备上探索的目录列表：

*   `/Developer/`

*   `/usr/lib/`

*   `/System/Library/PrivateFrameworks/`

前进吧，我的小调试器们，构建一些能彻底震撼我的东西！

# 第五部分：DTrace

什么？你从未听说过 DTrace？！它太棒了！DTrace 是一个工具，让你以动态和静态的方式探索代码。

[`dtrace.org/guide/preface.html`](http://dtrace.org/guide/preface.html)

你可以创建 DTrace 探针并将其编译到你的代码中（静态），或者你可以检查任何已编译并正在运行的代码（动态）。DTrace 是一个多功能工具：它可以是分析器、分析工具、调试器或任何你想要的东西。

当我毫无头绪该从哪里开始时，我经常使用 DTrace 对我想探索的代码撒下一张大网。

# 第 28 章：你好，Dtrace

天哪！是 *DTrace* 时间了！DTrace 是你（可能？）从未听说过的最酷工具之一。使用 DTrace，你可以使用所谓的 *探针* 来钩住一个函数或一组函数。从那里，你可以执行自定义操作来查询特定进程的信息，甚至是你计算机上的系统范围信息（并监控多个用户）！

如果你曾经使用过 Instruments 应用程序，你可能会惊讶地发现，其底层的许多功能都是由 DTrace 驱动的。

在本章中，你将通过跟踪已编译应用程序中的 Objective-C 代码，探索 DTrace 能力的一小部分。使用 DTrace 观察 iOS 框架（如 `UIKit`）可以让你深入了解作者是如何设计他们的代码的。

## 坏消息

让我们先把坏消息说出来，因为在那之后都是令人兴奋和酷炫的事情。关于 DTrace，有几件事你需要知道：

*   *你需要禁用 Rootless 才能使 DTrace 工作*。你还记得几十年前在第 1 章中我提到过，你需要禁用 Rootless 才能使某些功能工作吗？除了让 LLDB 附加到 macOS 上的任何进程之外，如果启用了 *系统完整性保护*，DTrace 将无法正常工作。如果你跳过了第 1 章，现在就回去禁用 Rootless。否则，你将不得不在本节的剩余部分中袖手旁观。

*   *DTrace 未在 iOS 设备上实现*。尽管 Instruments 应用程序在底层使用 DTrace 来完成相当多的事情，但它无法在你的 iOS 设备上运行自定义 DTrace 脚本。这意味着你只能在 iOS 设备上运行有限的预定义功能集。然而，你仍然可以在模拟器（或 macOS 上的任何其他应用程序）上运行任何你想要的 DTrace 脚本，无论你是否是代码的所有者。

*   *DTrace 学习曲线陡峭*。DTrace 期望你知道你在做什么以及你在查询什么。文档假设你知道 DTrace 组件的底层术语。你将在本章中学习基本概念，但确实有一整本书探讨了 DTrace 的许多方面，这些超出了我将教授你的范围。



事实上，值得一开始就指出的是，如果 DTrace 引起了你的兴趣，请访问 Brendan Gregg 的网站（[`www.brendangregg.com/dtracebook/index.html`](http://www.brendangregg.com/dtracebook/index.html)），或许可以阅读他的著作。该书涵盖了更广泛的主题，可能不直接涉及你的 Apple 调试/逆向工程策略，但它确实会教你如何使用 DTrace。

既然我已经把那些不那么有趣的部分说完了，现在是时候来点有意思的了。

## 直接上手

我不会用枯燥的术语来让你入门。没人有时间干这个。相反，你会先动手实践，然后再去弄明白你到底在做什么。

启动你最喜欢的`iPhone Simulator`。模拟器运行后，创建一个新的`Terminal`窗口。在`Terminal`中输入以下内容：

```
sudo dtrace -n 'objc$target:UIViewController::entry' -p `pgrep SpringBoard`
```

不，这不会偷偷破坏你的电脑，你需要加上`sudo`，因为 DTrace 功能极其强大，可以查询你电脑上其他用户的信息。这意味着你需要以`root`身份才能使用它。

这个 DTrace 命令接受两个选项：*name*选项（`-n`）和 PID（`-p`），两者稍后都会讨论。确保将你的查询用单引号括起来，否则它将无法工作。注意`pgrep SpringBoard`周围使用的是反引号而不是单引号。

如果你正确输入了所有内容，你会在`Terminal`窗口中得到类似以下的输出：

```
dtrace: description 'objc$target:UIViewController::entry' matched 718 probes
```

在模拟器中四处导航，同时留意`Terminal`窗口。

这将输出每一个包含 Objective-C 类名“UIViewController”的命中（即*探针*）。由于你将*函数*字段留空（别担心——术语描述将在下一节介绍），只要类是`UIViewController`，它就会匹配每一个 Objective-C 方法。

当你厌倦了查看弹出的内容时，使用*Ctrl + C*组合键终止`Terminal`中的 DTrace 脚本。

回到你的`Terminal`，输入以下内容：

```
sudo dtrace -n 'objc$target:UIViewController:-viewWillAppear?:entry { ustack(); }' -p `pgrep SpringBoard`
```

这次有几个细微的变化：

*   查询`-viewWillAppear?`被添加到了*函数*位置。同样，你稍后会了解术语。现在，你只需要知道，这个新的 DTrace 脚本不再匹配任何包含字符串“UIViewController”的类的所有函数，而只会匹配`-[UIViewController viewWillAppear:]`。问号在 DTrace 中代表一个通配符字符，它将解析为`viewWillAppear:`方法中的‘:’。

*   最后，你添加了包含一个名为`ustack()`函数的花括号。每次`-[UIViewController viewWillAppear:]`被命中时，这段逻辑都会被调用。`ustack()`是 DTrace 的内置函数之一，当此方法被命中时，它会转储用户态堆栈跟踪（在本例中即 SpringBoard）。

*   注意那个单引号，它从`entry`部分的末尾移到了花括号的末尾。

如果你正确输入了所有内容，你会得到：

```
dtrace: description 'objc$target:UIViewController:-viewWillAppear?:entry ' matched 1 probe
```

在 SpringBoard 中四处导航。向上滑动，向下滑动，滚动到最左边点击*Edit*按钮，做任何你需要做的事情来触发`UIViewController`的`viewWillAppear:`。

当`UIViewController`的`viewWillAppear:`被命中时，堆栈跟踪将被打印在`Terminal`中。

注意一些没有实际函数名，只有模块和地址的堆栈跟踪。

![](img/img147.png)

这告诉我们，我们没有调试信息或间接符号表来引用此函数的名称。

当你厌倦了探索 SpringBoard 进程中所有`viewWillAppear:`的堆栈跟踪后，再次终止 DTrace 脚本。

现在……你还记得关于`objc_msgSend`、寄存器以及第一个参数将是 Objective-C 类的实例（或类）的那番长篇大论吗？

例如，当`objc_msgSend`执行时，函数签名将如下所示：

```
objc_msgSend(self_or_class, SEL, ...);
```

你可以在 DTrace 中使用`arg0`参数获取第一个参数（即`UIViewController`的实例）。不幸的是，你只能获取指针的引用——你无法运行任何 Objective-C 代码，比如`[arg0 title]`。

在你的 DTrace 命令中，在`ustack()`函数之前添加以下代码行：

```
printf("\nUIViewcontroller is: 0x%p\n", arg0);
```

你的 DTrace 单行命令现在将如下所示：

```
sudo dtrace -n 'objc$target:UIViewController:-viewWillAppear?:entry { printf("\nUIViewcontroller is: 0x%p\n", arg0); ustack(); }' -p `pgrep SpringBoard`
```

在打印堆栈跟踪之前，你正在打印调用`viewWillAppear:`的`UIViewController`的引用。

如果你复制 DTrace 输出的这个指针地址，并将 LLDB 附加到 SpringBoard，你会发现它指向一个有效的`UIViewController`（前提是它尚未被`dealloc`）。

*注意*：从`arg0`获取指针很容易，但获取任何其他信息（即类名）是一个棘手的过程。

你无法在属于用户态进程（例如 SpringBoard）的 DTrace 脚本中执行任何 Objective-C/Swift 代码。你所能做的只是使用你拥有的引用来遍历内存。

让我们再做一个 DTrace 示例。

终止所有 DTrace 脚本，并创建一个脚本，用于聚合你在探索 SpringBoard 时执行的所有唯一类：

```
sudo dtrace -n 'objc$target::The request was rejected because it was considered high risk




### 探针描述

*探针描述* 封装了一组项目，用于指定 0 个或多个探针。它由 *provider*、*module*、*function* 和 *name* 组成，各项之间用冒号分隔。省略冒号之间的任何项将导致探针描述包含所有匹配项。你可以使用 `*` 或 `?` 运算符进行模式匹配。`?` 运算符将作为单个字符的通配符，而 `*` 将匹配任何内容。

#### Provider

*Provider* 可以理解为代码或通用功能的分组。在本章中，你将主要使用 `objc` provider 来跟踪 Objective-C 方法调用。`objc` provider 将所有 Objective-C 代码分组。你将在后面探索其他 provider。

> **注意**：`$target` 关键字是一个特殊关键字，它将匹配你提供给 DTrace 的任何 PID。某些 `provider`（如 `objc`）期望你提供此关键字。

将 `$target` 视为实际 PID 的占位符，用于监视特定进程中的 Objective-C。如果你确实引用了 `$target` 占位符，则必须通过 DTrace 命令中的 `-p` 或 `-c` 选项标志指定目标 PID。

通常，如果你知道确切的 PID，可以通过 `-p PID` 完成，或者更可能通过 `` -p `pgrep NameOFProcess` `` 完成。`pgrep` 终端命令将查找进程名为 `NameOFProcess` 的 PID，然后返回该 PID，该 PID 随后被应用于 `$target` 变量。

#### Module

在 `objc` provider 中，*module* 部分是你指定要观察的类名的地方。使用 `objc` provider 在这一点上有点独特，因为通常 module 用于引用代码来源的库。事实上，在某些 provider 中，根本没有 module！然而，`objc` provider 的作者选择使用 module 来引用 Objective-C 类名。对于本例，module 是 `NSObject`。

#### Function

探针描述中可以指定你要观察的函数名的部分。对于本例，函数是 `-description`。`objc` provider 的作者使用 `+` 或 `-` 来确定 Objective-C 函数是类方法还是实例方法（正如你所期望的那样！）。如果你将函数更改为 `+description`，它将查询任何具有 `+[NSObject description]` 的探针，而不是 `-[NSObject description]`。

#### Name

这通常指定函数内探针的位置。通常，有 `entry` 和 `return` 名称，分别对应函数的入口和出口。此外，在 `objc` provider 中，你还可以指定任何汇编指令偏移量以创建探针！对于本例，名称是 `entry`，即函数的开始。

#### Predicate

一个可选的表达式，用于评估 `action` 是否是执行的候选。将谓词视为 if 语句中的条件。只有当谓词求值为 true 时，action 部分才会执行。如果你省略谓词部分，则 action 块将为给定的探针每次执行。对于本例，谓词是 `/ arg0 != 0 /`，这意味着只有当 `arg0` 不是 `nil` 时，谓词后面的内容才会被求值。

#### Action

如果探针匹配探针描述且谓词求值为 true，则要执行的操作。这可以像打印某些内容到控制台一样简单，也可以执行更高级的功能。对于本例，操作是 `@[probemod] = count();` 代码。

当所有这些组件组合在一起时，将形成一个 DTrace *clause*。它由探针描述、可选的谓词和可选的操作组成。

简单地说，DTrace 子句的构造如下：

```
provider:module:function:name / predicate / { action }
```

DTrace “单行命令”可以包含多个子句，这些子句可以使用探针描述监视不同的项目，在谓词中检查不同的条件，并使用不同的操作执行不同的逻辑。

因此，使用示例：

```
dtrace -n 'objc$target:NSView:-init*:entry' -p `pgrep -x Xcode`
```

你有一个探针描述 `objc$target:NSView:-init*:entry`，其中包括 `NSView` 作为 module，`-init*` 作为 function，`entry` 作为 name，没有谓词和操作。DTrace 为跟踪生成默认输出（你可以使用 `-q` 选项将其静音）。此默认输出仅显示 `function` 和 `name`。例如，如果你在跟踪 `-[NSObject init]` 而没有静音默认 DTrace 操作，你的 DTrace 输出将如下所示：

```
dtrace: description ’objc$target:NSObject:-init:entry’ matched 1 probe
CPU     ID                    FUNCTION:NAME
  2 512130                      -init:entry
  2 512130                      -init:entry
  2 512130                      -init:entry
  2 512130                      -init:entry
```

从输出中，`-[NSObject init]` 在跟踪进程时被命中了 4 次。你可以通过将 `-q` 选项与 `print` 函数之一结合使用来告诉 DTrace 使用不同的格式化输出，以显示替代格式的输出。

`-n` 参数是什么意思？`-n` 参数指定 DTrace *name*，其形式可以是 `provider:module:function:name`、`module:function:name` 或 `function:name`。此外，name 选项可以接受一个可选的探针 `clause`，这就是为什么你将所有单行脚本内容用单引号括起来传递给 `-n` 参数。

明白了吗？不明白？你将使用一个有用的 DTrace 选项重复上述术语步骤，以强调你所学到的内容。

## 在列出探针时学习

DTrace 命令选项中包含一个很好的选项 `-l`，它将列出你在探针描述中匹配的所有探针。当你使用 `-l` 选项时，DTrace 将只列出探针而不执行任何操作，无论你是否提供了它们。

这使得 `-l` 选项成为了解哪些将起作用和哪些*不会*起作用的好工具。

你将再次查看探针描述，同时构建 DTrace 脚本并系统地限制其范围。考虑以下内容，**不要**执行此操作：

```
sudo dtrace -ln ’objc$target:::’ -p `pgrep -x Finder`
```

这将为 *Finder* 应用程序中的每个 Objective-C 类、方法和汇编指令创建一个探针描述。对于 DTrace 脚本来说，这是一个**非常糟糕**的想法，并且可能无法在你的计算机上运行，因为你将获得的命中次数。

> **注意**：我向 `pgrep` 提供了 `-x` 选项，因为 `pgrep` 查询可能会获得多个 PID，这将搞乱占位符 `$target`。`-x` 选项表示只给我与名称 *Finder* *完全*匹配的 PID。如果存在多个进程实例，你可以使用 `pgrep` 中的 `-o` 或 `-n` 选项获取最旧或最新的一个。如果这听起来令人困惑，请在终端中使用 `pgrep` 命令而不使用 DTrace 来了解其工作原理。

不要执行上述脚本，因为它会花费太长时间。但是，请执行其余的脚本，以便你了解正在发生的事情。

让我们稍微过滤一下。在终端中，键入以下内容：

```
sudo dtrace -ln 'objc$target:NSView::' -p `pgrep -x Finder`
```

按回车键，然后输入密码。

这将列出 `NSView` 实现的每个方法的所有方法和每个方法中的每个汇编指令的探针。仍然是一个糟糕的想法，但至少这个会在一秒钟后实际打印出来。

这是多少个探针？你可以通过将输出通过管道传递给 `wc` 命令来获得答案：

```
sudo dtrace -ln 'objc$target:NSView::' -p `pgrep -x Finder` | wc -l
```

在我的 macOS 机器上（截至撰写本文时为 13.3），我获得了 1423 个 Objective-C DTrace 探针，用于 Finder 进程中与 `NSView` 相关的任何代码。哇！这比几年前少多了，也许整个迁移到 SwiftUI 的事情进展顺利。




进一步筛选探测器描述：

```
sudo dtrace -ln 'objc$target:NSView:-initWithFrame?:' -p `pgrep -x Finder`
```

这将把探测器描述筛选为`-[NSView initWithFrame:]`中执行的每条汇编指令，以及*入口*和*返回*探测器。注意这里使用`?`而非冒号来指定 Objective-C 选择器（该选择器接受参数）。如果使用冒号，DTrace 会错误解析输入，认为`function`部分已完成并开始指定 DTrace 探测器中的`name`。此外，`function`描述开头的`-`表示这是一个 Objective-C 实例方法。

现在执行一个仅监控`-[NSView initWithFrame:]`方法起始部分的探测器，不监控其他部分。

```
sudo dtrace -ln 'objc$target:NSView:-initWithFrame?:entry' -p `pgrep -x Finder`
```

这将设置仅在`-[NSView initWithFrame:]`起始处触发的探测器，不监控该 Objective-C 方法的其他部分。

使用`-l`选项是在编写 DTrace 动作前了解探测器作用域的好方法。我建议你在开始学习 DTrace 时多使用`-l`选项。

## 生成 DTrace 脚本的脚本

使用 DTrace 时，你不仅要面对极其陡峭的学习曲线，如果遇到构建时或运行时 DTrace 错误，还会遇到一些晦涩的错误（是的，其晦涩程度与某些 Swift 编译器错误相当）。

为了帮助你在学习 DTrace 时缓解这些构建问题，我创建了一个名为`tobjectivec.py`（跟踪 Objective-C）的小脚本，这是一个 LLDB Python 脚本，只要你礼貌地请求，它就会为你生成自定义的 DTrace 脚本。

*注意*：哦对了，现在可以提一下，你可以创建 DTrace 脚本和 DTrace 单行命令。随着 DTrace 逻辑复杂度的增加，使用脚本是更好的选择。对于简单的 DTrace 查询，坚持使用单行命令即可。

你会在本章的起始目录中找到`tobjectivec.py`脚本。我假设你已经完成了第 25 章“SB 示例，改进查找”并安装了`lldbinit.py`脚本，将其放在了`~/lldb`文件夹中。如果你已完成此操作，只需将`tobjectivec.py`脚本复制粘贴到`~/lldb`目录中，下次 LLDB 启动时它就会自动加载。

如果你尚未完成此操作，请返回第 25 章并按照说明安装`lldbinit.py`文件。或者，如果你非常固执，我想你可以通过修改`~/.lldbinit`文件手动安装此`tobjectivec.py`。

### 通过 tobjectivec.py 探索 DTrace

现在开始快速浏览这个脚本，同时探索 Objective-C 代码的 DTrace。

起始文件夹中包含回收项目*Allocator*。打开该项目，构建、运行，然后在调试器中暂停。

一旦 Allocator 项目暂停，打开 LLDB 控制台并输入以下内容：

```
(lldb) tobjectivec -g
```

通常，`tobjectivec`脚本会在计算机的`/tmp/`目录中生成脚本。然而，此`-g`选项表示你正在调试脚本，因此它将输出显示到 LLDB 而不是在`/tmp/`中创建文件。使用`-g`（或`--debug`）选项，你当前的脚本会显示到控制台。

此`tobjectivec.py`的试运行没有额外参数，产生以下输出：

```
#!/usr/sbin/dtrace -s  /* 1 */

#pragma D option quiet  /* 2 */

dtrace:::BEGIN { printf("Starting... use Ctrl + c to stop\n"); } /* 3 */
dtrace:::END   { printf("Ending...\n"  ); }                      /* 4 */

/* Script content below */

objc$target:::entry /* 5 */
{
    printf("0x%016p %c[%s %s]\n", arg0, probefunc[0], probemod, (string)&probefunc[1]); /* 6 */
}
```

让我们分解一下：

1.  执行 DTrace 脚本时，第一行需要是`#!/usr/sbin/dtrace -s`，否则脚本可能无法正常运行。

2.  这一行表示不列出探测器数量，也不在探测器触发时执行默认的 DTrace 动作。相反，你将给 DTrace 提供自己的自定义动作。

3.  这是此脚本中 DTrace 子句的三分之一。DTrace 有探测器监控某些 DTrace 事件……比如 DTrace 脚本即将启动时。这表示，一旦 DTrace 启动，就打印出`"Starting... use Ctrl + c to stop"`字符串。

4.  这是另一个 DTrace 子句，当 DTrace 脚本完成时打印出`"Ending..."`。

5.  这是感兴趣的 DTrace 探测器描述。这表示跟踪你提供给此脚本的任何进程 ID 中找到的*所有*Objective-C 代码。

6.  此子句的动作部分打印出触发的 Objective-C 探测器实例，后跟 Objective-C 风格的输出。在这里，你可以看到使用了`probefunc`和`probemod`，它们将是函数和模块的`char*`表示。DTrace 有几个内置变量可供使用，`probefunc`和`probemod`是其中两个。你还可以使用`probeprov`和`probename`。记住，模块将代表类名，而函数将代表 Objective-C 方法。这结合了`probemod`和`probefunc`，并以你习惯的漂亮 Objective-C 语法显示。

现在你对这个脚本有了概念，移除`-g`选项，这样你就不再使用调试选项了。在 LLDB 中输入：

```
(lldb) tobjectivec
```

这次你会得到不同的输出：

```
Copied script to clipboard... paste in Terminal
```

你的剪贴板内容已被修改。跳转到终端，然后粘贴剪贴板的内容。这是我的，当然你的会不同：

```
sudo /tmp/lldb_dtrace_profile_objc.d  -p 95129  2>/dev/null
```

你最初看到的内容现在位于`/tmp/lldb_dtrace_profile_objc.d`中。如果你对此脚本的功能有任何疑虑，我建议你先`cat`它以确保你知道它在做什么。

脚本提供了 LLDB 附加的进程标识符（这样你就不必输入`pgrep Allocator`）。

一旦你得到密码提示，输入密码以获取 root 权限：

```
$ sudo /tmp/lldb_dtrace_profile_objc.d  -p 95129  2>/dev/null
Password:
Starting... use Ctrl + c to stop
```

等待 DTrace 脚本向你指示它正在启动。

在 Xcode 和终端都可见的情况下，在控制台中输入简单的`po [NSObject class]`。查看仅此方法就出现的大量 Objective-C 消息。

![](img/img150.png)

这将为你接下来要看到的内容做好准备。使用 LLDB 恢复执行：

```
(lldb) continue
```

在 iOS 模拟器中浏览 Allocator 应用（点击视图，使用*Command-Y*在模拟器中调出通话状态栏），同时留意 DTrace 终端窗口。

很吓人，对吧？

这东西太多了，除了炫耀之外没什么用。通过向模块说明符添加内容来过滤一些噪音。

回到 Xcode，暂停 Allocator 进程的执行并打开 LLDB。

生成一个新脚本，仅关注名称中包含`StatusBar`短语的 Objective-C 类。在 LLDB 中输入以下内容：

```
(lldb) tobjectivec -m *StatusBar* -g
```

这将进行试运行并给你以下截断输出：

```
objc$target:*StatusBar*::entry
{
  printf("0x%016p %c[%s %s]\n",
    arg0, probefunc[0], probemod, (string)&probefunc[1]);
}
```

注意探测器的模块部分如何变化。`*`可以看作是你在正则表达式中熟知和喜爱的`.*`。这意味着你正在查询当探测器进入函数起始处时，包含区分大小写的单词`StatusBar`的任何 Objective-C 类的探测器。



在 LLDB 中，移除 `-g` 选项，这样脚本就会被复制到你的剪贴板，然后重新执行该命令。

```
(lldb) tobjectivec -m *StatusBar*
```

切换到你的终端窗口。通过按 *Control-C* 终止之前的 DTrace 实例，然后粘贴你的新脚本。

```
sudo /tmp/lldb_dtrace_profile_objc.d  -p 2646  2>/dev/null
```

在 Xcode 中恢复执行。

跳转到模拟器，通过按 *Command-Y* 切换通话状态栏，或通过按 *Command-←* 或 *Command-→* 旋转模拟器，同时留意 DTrace 终端窗口。

你将再次获得大量输出。

你可以使用 DTrace 对代码进行大范围的追踪，性能影响极小，并在需要时快速深入分析。

### 追踪调试命令

我经常发现，了解执行简单调试命令时幕后发生的事情以及使其为我工作的背后代码，是很有启发性的。

观察一下，创建一个简单的 Objective-C `NSString` 需要多少次 Objective-C 方法调用。

回到 LLDB，输入以下内容：

```
(lldb) tobjectivec
```

将内容粘贴到终端窗口，但不要在 LLDB 中恢复执行。而是直接输入以下内容：

```
(lldb) po @"hi this is a long string to avoid tagged pointers"
```

一旦你按下回车键，查看 DTrace 终端窗口，看看输出了什么。你会得到类似以下的内容：

![](img/img151.png)

我们刚刚打印了一个简单的 `NSString`，看看这花了多少次 Objective-C 调用！

这里有一个给所有 Swift “纯粹主义者”的例子。

通过按 *Command-K* 清除终端屏幕，确保 DTrace 终端脚本仍在运行。回到 LLDB 并输入以下内容：

```
(lldb) expression -l swift -O -- class b { }; let a = b()
```

你正在使用 Swift 调试上下文创建一个纯 Swift 类，然后实例化它。观察创建此类时的 Objective-C 方法调用。

DTrace 将输出：

```
0x000000010336eb08 +[_TtCs12_SwiftObject initialize]
0x000000010336eb08 +[_TtCs12_SwiftObject class]
0x000000010589c9e8 +[_TtCs12_SwiftObject initialize]
0x000000010589c9e8 -[_TtCs12_SwiftObject self]
```

如果你复制 DTrace 刚刚显示的任何一个地址，然后 `po` 它，你将看到这个纯 Swift 类的大量 Objective-C 方法调用。

一个“纯” Swift 类并不像你想的那么纯粹，对吧？

### 追踪一个对象

你可以使用 DTrace 追踪特定引用的方法调用。

通过按 *Control-C* 停止之前的 DTrace 脚本。

当应用程序暂停时，使用 LLDB 获取 `UIApplication` 的引用。确保你处于 Objective-C 栈帧中。

```
(lldb) po UIApp
```

你会得到类似这样的内容：

```
<UIApplication: 0x7fa774600f90>
```

复制此引用，并用它来构建一个谓词，仅当此引用是 `arg0` 时才停止——记住，`objc_msgSend` 的参数是 Class 的实例或 Class 本身。

```
(lldb) tobjectivec -g -p 'arg0 == 0x7fa774600f90'
```

你将获得脚本的试运行输出，打印到控制台，类似于这个截断的输出：

```
/* Script content below */

objc$target:::entry / arg0 == 0x7fa774600f90 /
{
    printf("0x%016p %c[%s %s]\n", arg0, probefunc[0], probemod, (string)&probefunc[1]);
}
```

看起来不错！再次执行命令，不带 `-g` 选项：

```
(lldb) tobjectivec -p 'arg0 == 0x7fa774600f90'
```

在 LLDB 中恢复执行，然后将脚本粘贴到终端。

在模拟器中通过按 *Command-Shift-H* 触发主屏幕按钮，或使用 *Command-Y* 触发状态栏。

这将转储 `[UIApplication sharedApplication]` 实例上的每个 Objective-C 方法调用。

哦，输出太多看不过来？那就聚合内容吧！

回到 Xcode，暂停执行并在 LLDB 中：

```
(lldb) tobjectivec -g -p 'arg0 == 0x7fa774600f90' -a '@[probefunc] = count()'
```

这将生成以下脚本，已截断：

```
/* Script content below */

objc$target:::entry / arg0 == 0x7fa774600f90 /
{
    @[probefunc] = count()
}
```

你知道该怎么做。重新运行上面的 `tobjectivec` 命令，不带 `-g` 选项，然后将剪贴板内容粘贴到终端并在 LLDB 中恢复执行。

终端中暂时不会显示任何内容。但 DTrace 正在静默地聚合发送到 `UIApplication` 实例的每个方法。

在模拟器中移动，以获得发送到 `UIApplication` 的方法的合理计数。一旦你通过按 *Control-C* 终止此脚本，DTrace 将输出应用于 `UIApplication` 实例的所有 Objective-C 方法的总计数。

### 其他 DTrace 想法

这里有一些其他想法供你自行尝试：

追踪所有对象的所有初始化方法：

```
(lldb) tobjectivec -f ?init*
```

监控与进程间通信相关的逻辑（即 Webviews、键盘等）：

```
(lldb) tobjectivec -m NSXPC*
```

打印处理你 iOS 设备上起始触摸事件的 `UIControl` 子类：

```
(lldb) tobjectivec -m UIControl -f -touchesBegan?withEvent?
```

## 关键点

*   使用 DTrace 需要禁用 `系统完整性保护` 并使用 `sudo`。

*   DTrace 可以作为单行命令运行，也可以使用脚本进行更复杂的操作。

*   测试 DTrace 命令时使用 `-l` 开关，以避免系统崩溃。

*   使用 DTrace 时，始终考虑过滤结果，以免被输出淹没。

*   DTrace 在 iOS 设备上不工作，但在模拟器上可以工作。

## 下一步？

这只是 DTrace 冰山的一角。DTrace 还有 *更多* 可能性。

我建议你查看以下 URL，它们是学习 DTrace 的绝佳资源。

*   [`www.bignerdranch.com/blog/hooked-on-dtrace-part-1/`](https://www.bignerdranch.com/blog/hooked-on-dtrace-part-1/)

*   [`www.objc.io/issues/19-debugging/dtrace/`](https://www.objc.io/issues/19-debugging/dtrace/)

在下一章中，你将更深入地了解 DTrace 的可能性，并探索分析 Swift 代码。

# 第 29 章：中级 DTrace

本章将作为更多 DTrace 基础知识、破坏性操作（耶！）以及如何将 DTrace 与 Swift 结合使用的杂烩。在进入理论之前，我会先让你兴奋起来。我将从如何将 DTrace 与 Swift 结合使用开始，然后进入那些会让你昏昏欲睡、眼泪直流的概念。不，相信我，这 The request was rejected because it was considered high risk


首先，好消息：Swift 与 DTrace 模块配合得很好！这意味着根据代码实现的特定模块来过滤 Swift 代码非常容易。该模块（也称为 `probemod`）很可能就是你在 Xcode 中包含 Swift 代码的目标名称（除非你在 Xcode 的构建设置中更改了目标名称）。

这意味着你可以像下面这样过滤在 `SomeTarget` 模块中实现的 Swift 代码：

```
pid$target:SomeTarget::entry
```

这将在 `SomeTarget` 模块内实现的每个函数的起始处设置一个探针。由于 `pid$target` 会捕获所有非 Objective-C 代码，因此该探针也会捕获 C 和 C++ 代码，但正如你稍后将看到的，通过精心设计的查询可以轻松过滤掉这些代码。

现在说说坏消息。由于模块信息已被 The request was rejected because it was considered high risk



另一种类型是*子句局部*变量。它们通过在变量名前使用`this->`来标识，可以接受任何类型的值，包括`char*`。子句局部变量可以在*同一个*探针中持续存在。如果你尝试在不同的探针中引用它们，将无法工作。

例如，考虑以下情况：

```
pid$target::objc_msgSend:entry
{
  this->object = arg0;  
}

pid$target::objc_msgSend:entry / this->object != 0 / {
  /* Do some logic here */
}

obc$target:::entry {
  this->f = this->object; /* Won’t work since different probe */
}
```

我倾向于尽可能使用子句局部变量，因为它们速度很快，而且我不必像处理下一种变量那样手动释放它们……

## 线程局部变量

线程局部变量以速度为代价提供了最大的灵活性。此外，你必须手动释放它们，否则会导致内存泄漏。线程局部变量可以通过在变量名前加上`self->`来使用。

线程局部变量的优点是它们可以在不同的探针中使用，如下所示：

```
objc$target:NSObject:init:entry {
  self->a = arg0;
}

objc$target::-dealloc:entry / arg0 == self->a / {
  self->a = 0;
}
```

这会将`self->a`赋值为正在初始化的对象。当这个对象被释放时，你需要通过将`a`设置为 0 来手动释放它。

了解了 DTrace 中的变量后，让我们来谈谈如何使用变量执行条件逻辑。

## DTrace 条件

DTrace 内置的条件逻辑极其有限。DTrace 中没有 if/else 语句！这是一个有意识的决定，因为 DTrace 脚本被设计为快速执行。

然而，当你想根据特定探针或该探针中包含的信息有条件地执行逻辑时，这确实会给你带来问题。

为了克服这个限制，有两种显著的方法可以用来执行条件逻辑。

第一种解决方法是使用*三元运算符*。

考虑以下人为构造的 Objective-C 逻辑：

```
int b = 10;
int a = 0;

if (b == 10) {
  a = 5;
} else {
  a = 6;
}
```

这可以在 DTrace 中重写为使用三元运算符：

```
b = 10;
a = 0;
a = b == 10 ? 5 : 6
```

这是另一个没有 else 语句的条件逻辑示例：

```
int b = 10;
int a = 0;
if (b == 10) {
  a++;
}
```

用 DTrace 形式表示，这将是：

```
b = 10;
a = 0;
a = b == 10 ? a + 1 : a
```

另一种解决方案是使用多个 DTrace 子句和一个谓词。第一个 DTrace 子句设置第二个子句所需的信息，以查看它是否应该执行谓词中的操作。

我知道你可能已经忘记了所有这些 DTrace 组件的术语，所以我们也来看一个例子。

例如，假设你想跟踪函数开始和停止之间的每次调用。通常，我会建议只设置一个 DTrace 脚本来捕获所有内容，然后使用 LLDB 来执行命令。但如果你想完全在 DTrace 中完成这个操作呢？

对于这个特定的例子，你想跟踪`-[UIViewController initWithNibName:bundle:]`执行的所有 Objective-C 方法调用，使用以下 DTrace 脚本：

```
#!/usr/sbin/dtrace -s
#pragma D option quiet  

dtrace:::BEGIN
{
  tracing = 0;
}

objc$target:UIViewController:-initWithNibName?bundle?:entry {
  tracing = 1;
}

objc$target:::entry / tracing / {
  printf("%s\n", probefunc);
}

objc$target:UIViewController:-initWithNibName?bundle?:return {
  tracing = 0;
}
```

一旦进入`initWithNibName:bundle:`，`tracing`变量就被设置。从那时起，每个 Objective-C 方法都会被显示，直到`initWithNibName:bundle:`返回。

在编写 DTrace 脚本时，不能使用循环和条件最初可能看起来很烦人，但请将不依赖于你已习惯的常见编程习惯视为一个不错的脑力激荡。

是时候进行另一个大讨论了：在你的 DTrace 脚本中检查进程内存。

## 检查进程内存

你可能会感到惊讶，你一直在编写的 DTrace 脚本实际上是在内核本身中执行的。这就是它们如此之快的原因，也是为什么你不需要更改已编译程序中的任何代码就能执行动态跟踪。内核可以直接访问！

DTrace 在你的计算机上到处都有探针。内核中有探针，用户空间中有探针，甚至还有使用`fbt`提供者来描述内核和用户空间之间（反之亦然）交叉的探针。

这是一个可视化图，显示了你计算机上*非常非常*小一部分的 DTrace 探针。

![](img/img154.png)

通过探索`open`系统调用和`open_nocancel`系统调用，将你的关注点缩小到数千个探针中的两个。这两个函数都在内核中实现，负责任何类型的文件打开操作，用于读取、写入或两者兼有。

系统`open`具有以下函数签名：

```
int open(const char *path, int oflag, ...);
```

在内部，`open`有时会调用`open_nocancel`，其函数签名如下：

```
int open_nocancel(const char *path, int flags, mode_t mode);
```

这两个函数都包含一个`char*`作为第一个参数。你之前已经在 DTrace 探针中使用`arg0`和`arg1`从函数中获取参数。你还没有做的是解引用这些指针来查看它们的数据。就像前面章节中使用`SBValue`一样，你可以用 DTrace 在内存中探索，甚至可以获取`open`系统调用中第一个参数的字符串表示。

但有一个需要注意的地方。DTrace 脚本在内核中执行。`argX`参数是提供给你的，但这些是指向程序地址空间中值的指针。然而，DTrace 在内核中运行。因此，你需要手动将你读取的任何数据复制到内核的内存空间中。

这是通过`copyin`和`copyinstr`函数完成的。`copyin`接受一个地址和你想要读取的字节数，而`copyinstr`期望复制一个`char*`表示。对于`open`系列系统调用，你可以使用以下 DTrace 子句将第一个参数作为字符串读取：

```
sudo dtrace -n 'syscall::open:entry { printf("%s", copyinstr(arg0)); }'
```

例如，如果一个 PID 为 12345 的进程试图打开`"/Applications/SomeApp.app/"`，DTrace 可以使用`copyinstr(arg0)`读取这个第一个参数。

![](img/img155.png)

对于这个特定的例子，DTrace 将读取`arg0`，在这个例子中等于`0x7fff58034300`。使用`copyinstr`函数，`0x7fff58034300`内存地址将被解引用以获取路径名`"/Applications/SomeApp.app/"`的`char*`表示。

## 玩转 Open 系统调用

掌握了检查进程内存所需的知识后，创建一个 DTrace 脚本来监控 open 系列系统调用。在`终端`中，输入以下内容：

```
sudo dtrace -qn 'syscall::open*:entry { printf("%s opened %s\n", execname, copyinstr(arg0)); ustack(); }'
```

这将打印`open`（或`open_nocancel`）的内容，以及调用`open*`系统调用的程序，并附上负责该调用的用户空间堆栈跟踪。即使你的计算机没有做任何事情，也确实有很多调用。

DTrace 是不是很棒！？

增强你的`open`系列系统调用，只关注*Finding Ray*进程。

```
sudo dtrace -qn 'syscall::open*:entry / execname == "Finding Ray" / { printf("%s opened %s\n", execname, copyinstr(arg0)); ustack(); }'
```




*注意*：使用 DTrace 执行的操作有时会在终端中向 `stderr` 输出错误信息。根据错误类型，你可以通过使用 DTrace `谓词` 为适当的输入创建检查来规避此问题，或者你可以使用更少的探针来过滤 `探针描述` 查询。另一种方法是忽略 DTrace 产生的所有错误，只需在你的 DTrace 单行命令中添加 `2>/dev/null`。这实际上会告诉你的 DTrace 单行命令将任何 `stderr` 内容（2 是标准错误文件描述符）重定向到忽略。我经常使用这个解决方案来广泛探测可能出错的探针，但忽略我的跟踪产生的任何错误。

重新构建并启动应用程序。

现在，堆栈跟踪将仅在 *Finding Ray* 应用程序调用任何 `open*` 系统调用时显示。在模拟器中稍微操作一下应用程序，看看是否能输出一些内容！

### 按路径过滤 Open 系统调用

在 *Finding Ray* 项目中，我记得我曾使用过名为 `Ray.png` 的图片，但想不起来在哪里用过。幸好我有 DTrace 和 `grep` 来追踪 `Ray.png` 被打开的位置。

终止你当前的 DTrace 脚本，并修改脚本，使其将 `stderr` 直接丢弃。同时，附加一个 `grep` 查询，使其看起来像这样：

```
sudo dtrace -qn 'syscall::open*:entry / execname == "Finding Ray" / { printf("%s opened %s\n", execname, copyinstr(arg0)); ustack(); }' 2>/dev/null | grep Ray.png -A40
```

这会将所有 stderr 重定向到无处，将 stdout 重定向到 `grep`，并搜索对 `Ray.png` 图片的任何引用。如果找到匹配项，则打印出 DTrace 输出的接下来 40 行。

*注意*：实际上，你的电脑 `/usr/bin/` 目录中有一个非常棒的 DTrace 脚本，名为 *`opensnoop`*，它有许多用于监控 `open` 系列系统调用的选项，比编写这些脚本要容易得多。但如果我直接给你简单的出路，你就什么也学不到了，对吧？在你空闲时间，用 `man opensnoop` 查看这个脚本。你不会对它的功能感到失望。

有一种更优雅的方法可以做到这一点，而无需依赖管道（好吧，至少在我的*看来*更优雅）。你可以使用 DTrace 子句的谓词部分来搜索用户空间 `char*` 输入中的 `Ray.png` 字符串。

你将使用 *`strstr`* DTrace 函数来进行此检查。此函数接受两个字符串，并返回第二个字符串在第一个字符串中首次出现的指针。如果找不到匹配项，它将返回 `NULL`。这意味着你可以在谓词中检查此函数是否等于 `NULL`，以搜索包含 `Ray.png` 的路径！

将你日益丑陋——呃，*复杂*的 DTrace 脚本修改为如下所示：

```
sudo dtrace -qn 'syscall::open*:entry / execname == "Finding Ray" && strstr(copyinstr(arg0), "Ray.png") != NULL / { printf("%s opened %s\n", execname, copyinstr(arg0)); ustack(); }' 2>/dev/null
```

重新构建并重新运行应用程序。

你去掉了 `grep` 管道，并将其替换为谓词中的条件检查，以查找在 *Finding Ray* 进程中打开的任何包含 `Ray.png` 名称的文件。

此外，你已轻松定位到负责打开 `Ray.png` 图片的堆栈跟踪。

## DTrace 与破坏性操作

*注意*：我接下来要展示的内容非常危险。

让我重复一遍：接下来的内容非常危险。

如果你搞砸了一个命令，你可能会丢失一些你心爱的图片。请自行承担风险！

事实上，为了安全起见，请关闭任何与使用照片相关的应用程序（即照片、PhotoShop 等）。我或出版商对你的电脑上可能发生的任何事情均不承担法律责任。

你已被警告！

嘿……我打赌上面的法律条款让你紧张了。

你将使用 DTrace 执行一个*破坏性操作*。也就是说，通常 DTrace 只会监控你的计算机，但现在你将实际改变程序中的逻辑。

你将监控 *Finding Ray* 应用程序执行的 `open` 系统调用系列。如果某个 `open` 系统调用的第一个参数（即类型为 `char*` 的路径参数）包含短语 `.png`，你将用另一个不同的 PNG 图片替换该参数。

这一切都可以通过 *`copyout`* 和 *`copyoutstr`* DTrace 命令来完成。在这个例子中，你将明确使用 `copyoutstr`。你会注意到这些名称与 `copyin` 和 `copyinstr` 相似。这里的 `in` 和 `out` 指的是你复制数据的方向，要么是复制到 DTrace 可以读取的位置，要么是复制到进程可以读取的位置。

在 *projects* 目录中，有一个名为 *troll.png* 的独立图片。在 Finder 中使用 *⌘ + N* 创建一个新窗口，然后按 *⌘ + Shift + H* 导航到你的主目录。将 *troll.png* 拖放到此目录中（本章结束后可以随意删除）。这样做是有原因的——请耐心听我说！

为什么你需要这样做？你即将写入现有程序的内存。程序内存中为此字符串分配的空间是有限的。

这很可能是一个很长的字符串，因为你是在 iPhone 模拟器中，你的进程（主要）读取的是其自身沙盒中的图片。

你还记得搜索 *Ray.png* 吗？这是我电脑上的完整路径。你的路径显然会不同。

```
/Users/virtualadmin/Library/Developer/CoreSimulator/Devices/97F8BE2C-4547-470C-955F-3654A8347C41/data/Containers/Bundle/Application/102BDE66-79CB-453C-BA71-4062B2BC5297/Finding Ray.app/Ray.png
```

攻击计划是使用 DTrace 和一个更短的图片路径，这将在程序内存中产生类似这样的结果：

```
/Users/virtualadmin/troll.png\0veloper/CoreSimulator/Devices/97F8BE2C-4547-470C-955F-3654A8347C41/data/Containers/Bundle/Application/102BDE66-79CB-453C-BA71-4062B2BC5297/Finding Ray.app/Ray.png
```

你看到里面的 `\0` 了吗？那是 `char*` 的 `NULL` 终止符。所以本质上这个字符串实际上就是：

```
/Users/virtualadmin/troll.png
```

因为这就是 `NULL` 终止字符串的工作原理！

### 获取你的路径长度

在写出数据时，你需要弄清楚你的完整路径到 `troll.png` 有多少个 `char`。我知道我的路径长度，但不幸的是，我不知道你的名字，也不知道你电脑主目录的名称。

在 `终端` 中输入以下内容：

```
echo ~/troll.png
```

这将输出 `troll.png` 图片的完整路径。请稍等片刻，因为你将把它粘贴到你的脚本中。同时，在 `终端` 中计算一下这是多少个字符：

```
echo ~/troll.png | wc -m
```

在我的例子中，`/Users/virtualadmin/troll.png` 是 30 个 `char`。但这里有个陷阱：*你需要考虑空终止符*。这意味着我需要插入新字符串的总长度必须是一个长度至少为 31 的现有 `char*`。

`open*` 中的 `arg0` 指向内存中的某个位置。如果你在此位置写入比此字符串更长的内容，则可能会损坏内存并导致程序崩溃。显然，你不希望这样，所以你要做的是将 *troll.png* 放在一个字符数更少的目录中。

你还将通过 DTrace 谓词执行检查，以确保你有足够的空间。来吧，你是一个细致而勤奋的程序员，对吧？

在 `终端` 中输入以下内容，将 `/Users/virtualadmin` 和 `31` 替换为你的值：

```
sudo dtrace -wn 'syscall::open*:entry / execname == "Finding Ray" && arg0 > 0xfffffffe && strstr(copyinstr(arg0), ".png") != NULL && strlen(copyinstr(arg0)) >= 32 / { this->a = "/Users/virtualadmin/troll.png"; copyoutstr(this->a, arg0, 31); }'
```

在新的 DTrace 脚本处于活动状态时，重新构建并运行 *Finding Ray*。



只要你正确执行了所有步骤，每次*Finding Ray*进程尝试打开包含“.png”短语的文件时，你都会返回`troll.png`。

![](img/img156.png)

### 其他破坏性操作

除了`copyoutstr`和`copyout`，DTrace 还有一些其他值得注意的破坏性操作：

*   `stop(void)`：这将冻结当前正在运行的*用户态*进程（由`pid`内置参数指定）。如果你想停止用户态程序的执行，将 LLDB 附加到它上面并进一步探索，这是理想的选择。

*   `raise(int signal)`：这将向负责探测点的进程发送一个信号。

*   `system(string program, …)`：这让你可以像在`Terminal`中一样执行命令。这样做的额外好处是，你可以访问所有 DTrace 内置变量，例如`execname`和`probemod`，并在`printf`风格的格式化中使用它们。

我鼓励你在空闲时间自行探索这些破坏性操作（特别是`stop()`操作）。话虽如此，请小心使用`system`函数。如果使用不当，很容易造成很大的破坏。

## 关键要点

*   由于 Swift 目前构建在 C 和 Objective-C 之上，DTrace 可以轻松地跟踪 Swift 应用程序。

*   使用 DTrace 的`-q`标志来限制部分输出。

*   通过`grep`过滤输出，以进一步限制输出量。

*   `-F`开关会缩进函数的入口和返回。

*   标量变量作用域有限，但不会减慢执行速度。

*   处理*子句局部*变量时使用`this->`，这些变量在单个探测点中可能存在于不同的位置。

*   使用`self->`来指定*线程局部*变量，这些变量的生命周期最长，但记得要释放它们，否则会导致内存泄漏。

*   DTrace 使用三元运算符来解决缺乏适当条件分支的问题。

*   DTrace 探测点可以读取和写入内存地址，这可能会造成破坏。

## 接下来去哪里？

你的 macOS 机器上有许多强大的 DTrace 脚本。你可以使用`man -k dtrace`来搜索它们，然后系统地`man`查看每个脚本的功能。此外，通过研究它们的代码，你可以学到很多东西。记住，这些是*脚本*，而不是编译后的可执行文件，所以源代码是公开可用的。

另外，对破坏性操作要非常小心。话虽如此，你可以把 Ray Wenderlich*放在你电脑的任何地方*：

![](img/img157.png)

这不是你一直想要的吗？

说真的，你可以用 DTrace 对你的电脑做一些相当疯狂的事情，并获得很多洞察力。

# 结论

哇！你一路读到了这个结论！你一定是直接跳到了这一页，或者你比我预想的更喜欢自虐。

如果你对本书中的项目或概念有任何问题或评论，或者有任何来自你自己的调试冒险的故事，请访问我们的论坛 [`forums.kodeco.com`](https://forums.kodeco.com)。

从这里开始，根据你在本书中最感兴趣的内容，你有几条路径可以探索。

*   如果你对探索 Python 代码以制作更好的调试脚本感兴趣，那么你可能想看看 Python 3（或 LLDB 使用的等效 Python 版本）中还有哪些其他模块，看看你能走多远。你可以在以下位置找到 Python 3 的模块列表：[`docs.python.org/3/py-modindex.html`](https://docs.python.org/3/py-modindex.html) 或在亚马逊上搜索关于 Python 的众多书籍之一。

*   如果你对逆向工程 Apple 内部机制感兴趣，我强烈建议你查看*Jonathan Levin*关于 Apple 相关工作的任何内容，特别是他更新的书籍，如*MacOS and iOS Internals, Volume III: Security* *&* *Insecurity*或*MacOS and iOS Internals, Volume I: User Mode*，网址为 [`www.newosxbook.com/`](http://www.newosxbook.com/)。

*   另外，请查看@snakeninny ([`twitter.com/snakeninny`](https://twitter.com/snakeninny)) 的免费书籍，[`github.com/iosre/iOSAppReverseEngineering/`](https://github.com/iosre/iOSAppReverseEngineering/)

*   如果你对更通用的逆向工程/黑客技术感兴趣，那么你可能会对*Jon Erickson*的*Hacking: The Art of Exploitation, 2nd Edition*感兴趣，网址为 [`www.nostarch.com/hacking2.htm`](https://www.nostarch.com/hacking2.htm)。

*   如果你想要相当于 LLDB 的新闻通讯，我建议（礼貌地！）关注*Jim Ingham*在 Stack Overflow 上的活动 [`stackoverflow.com/users/2465073/jim-ingham`](https://stackoverflow.com/users/2465073/jim-ingham)。他在 Apple 从事 LLDB 工作，浏览他在 StackOverflow 上的回答会让你对 LLDB 有极大的了解。此外，查看 LLDB 存档 [`lists.llvm.org/pipermail/lldb-dev/`](https://lists.llvm.org/pipermail/lldb-dev/)。有很多内容需要挖掘，但你可以从 LLDB 作者那里找到一些非常有用的隐藏宝藏。

*   如果 DTrace 吸引了你，请查看 [`www.brendangregg.com/dtracebook/index.html`](https://www.brendangregg.com/dtracebook/index.html)。这本书涵盖的 DTrace 使用范围比我讨论的要广泛得多。

最后…*感谢*你购买本书。你的持续支持使得*Kodeco*的书籍、教程、视频和其他工作成为可能。我们真心感谢！

– Walter, Darren, Matt and Emily

*Advanced Apple Debugging* *&* *Reverse Engineering* 团队

# 附录

## 附录 A：LLDB 速查表

关于 LLDB 命令和使用方法的速查表。

### 获取帮助

```
(lldb) help
```

列出所有命令和别名。

```
(lldb) help po
```

获取`po`（`expression`）命令的帮助文档。

```
(lldb) help break set
```

获取`breakpoint set`的帮助文档。

```
(lldb) apropos step-in
```

搜索包含`step-in`的帮助文档。

### 查找代码

```
(lldb) image lookup -rn UIAlertController
```

查找所有包含`UIAlertController`的已编译或已加载到可执行文件中的代码。

```
(lldb) image lookup -rn (?i)hosturl
```

不区分大小写地搜索包含`"hosturl"`的任何代码。

```
(lldb) image lookup -rn 'UIViewController\ set\w+:\]'
```

查找`UIViewController`实现或重写的所有 setter 属性方法。

```
(lldb) image lookup -rn . Security
```

查找位于`Security`模块内的所有代码。

```
(lldb) image lookup -a 0x10518a720
```

根据地址`0x10518a720`查找代码。

```
(lldb) image lookup -s mmap
```

查找名为`mmap`的符号的代码。

### 断点

```
(lldb) b viewDidLoad
```

在 Swift 和 Objective-C 中所有名为`viewDidLoad`的方法上创建断点。

```
(lldb) b setAlpha:
```

在 Objective-C 方法`setAlpha:`或 Objective-C `alpha`属性的 setter 上创建断点。

```
(lldb) b -[CustomViewControllerSubclass viewDidLoad]
```

在 Objective-C 方法`[CustomViewControllerSubclass viewDidLoad]`上创建断点。

```
(lldb) rbreak CustomViewControllerSubclass.viewDidLoad
```

创建一个正则表达式断点，匹配包含`viewDidLoad`的 Objective-C 或 Swift 类`CustomViewControllerSubclass`。可能是 Objective-C 的`-[CustomViewControllerSubclass viewDidLoad]`，也可能是 Swift 的`ModuleName.CustomViewControllerSubclass.viewDidLoad () -> ()`。

```
(lldb) breakpoint delete
```

删除所有断点。

```
(lldb) breakpoint delete 2
```

删除 ID 为 2 的断点。

```
(lldb) breakpoint list
```

列出所有断点及其 ID。

```
(lldb) rbreak viewDid
```

在`.*viewDid.*`上创建正则表达式断点。

```
(lldb) rbreak viewDid -s SwiftRadio
```

在`.*viewDid.*`上创建断点，但将断点限制在`SwiftRadio`模块内。

```
(lldb) rbreak viewDid(Appear|Disappear) -s SwiftHN
```

在`SwiftHN`模块内的`viewDidAppear`或`viewDidDisappear`上创建断点。



## LLDB 命令参考

### 断点

```
(lldb) rb "\-\[UIViewController\ set" -s UIKit
```

在 `UIKit` 模块中，为任何包含 `-[UIViewController set` 的 Objective-C 风格断点创建一个断点。

```
(lldb) rb . -s SwiftHN -o 1
```

在 `SwiftHN` 模块的每个函数上创建一个断点，但一旦断点被命中，就移除所有断点。

```
(lldb) rb . -f ViewController.m
```

在 `ViewController.m` 中找到的每个函数上创建一个断点。

### 表达式

```
(lldb) po "hello, debugger"
```

无论调试上下文如何，都打印 `"hello, debugger"`。

```
(lldb) expression -lobjc -O -- [UIApplication sharedApplication]
```

在 Objective-C 上下文中打印共享的 `UIApplication` 实例。

```
(lldb) expression -lswift -O -- UIApplication.shared
```

在 Swift 上下文中打印共享的 `UIApplication` 实例。

```
(lldb) b getenv
(lldb) expression -i0 -- getenv("HOME")
```

在 `getenv` 上创建一个断点，执行 `getenv` 函数，并在 `getenv` 函数的开头停止。

```
(lldb) expression -u0 -O -- [UIApplication test]
```

如果执行的方法会导致程序崩溃，不要让 LLDB 展开堆栈。

```
(lldb) expression -p -- NSString *globalString = [NSString stringWithUTF8String: "Hello, Debugger"];
(lldb) po globalString
Hello, Debugger
```

声明一个名为 `globalString` 的全局 `NSString*`。

```
(lldb) expression -g -O -lobjc -- [NSObject new]
```

调试正在解析 `[NSObject new]` Objective-C 表达式的调试器。

### 单步调试

```
(lldb) thread return false
```

提前从代码中返回 `false`。

```
(lldb) thread step-in
(lldb) s
```

单步进入。

```
(lldb) thread step-over
(lldb) n
```

单步跳过。

```
(lldb) thread step-out
(lldb) finish
```

从函数中单步跳出。

```
(lldb) thread step-inst
(lldb) ni
```

如果即将执行函数，则单步进入。否则，单步执行一条汇编指令。

### GDB 格式化

```
(lldb) p/x 128
```

以十六进制打印值。

```
(lldb) p/d 128
```

以十进制打印值。

```
(lldb) p/t 128
```

以二进制打印值。

```
(lldb) p/a 128
```

以地址形式打印值。

```
(lldb) x/gx 0x000000010fff6c40
```

获取 `0x000000010fff6c40` 指向的值，并以 8 字节显示。

```
(lldb) x/wx 0x000000010fff6c40
```

获取 `0x000000010fff6c40` 指向的值，并以 4 字节显示。

### 内存

```
(lldb) memory read 0x000000010fff6c40
```

读取地址 `0x000000010fff6c40` 处的内存。

```
(lldb) po id $d = [NSData dataWithContentsOfFile:@"..."]
(lldb) mem read `(uintptr_t)[$d bytes]` `(uintptr_t)[$d bytes] + (uintptr_t)[$d length]` -r -b -o /tmp/file
```

获取远程文件的实例，并将其写入计算机上的 `/tmp/file`。

### 寄存器和汇编

```
(lldb) register read -a
```

显示系统上的所有寄存器。

```
(lldb) register read rdi rsi
```

在 x64 汇编中读取 `RSI` 和 `RDI` 寄存器。

```
(lldb) register read x0 x1
```

在 arm64 汇编中读取 `X0` 和 `X1` 寄存器。

```
(lldb) register read arg1 arg2
```

读取与传递给函数的前两个参数相关的寄存器。

```
(lldb) register write rsi 0x0
```

在 x64 汇编中将 `RSI` 寄存器设置为 `0x0`。

```
(lldb) register write x2 0x0
```

在 arm64 汇编中将 `X2` 寄存器设置为 `0x0`。

```
(lldb) register write arg2 0x42
```

将通用第二个寄存器设置为 `0x42`。

```
(lldb) register write rflags `$rflags ^ 64`
```

在 x64 汇编中切换零标志（用于增强条件逻辑）。

```
(lldb) register write rflags `$rflags | 64`
```

在 x64 汇编中设置零标志（设置为 1）（用于增强条件逻辑）。

```
(lldb) register write rflags `$rflags & ~64`
```

在 x64 汇编中清除零标志（设置为 0）（用于增强条件逻辑）。

```
(lldb) disassemble
```

显示当前停止位置所在函数的汇编代码。

```
(lldb) disassemble -p
```

反汇编当前位置周围的代码；如果在函数中间，这很有用。

```
(lldb) disassemble -b
```

在显示操作码的同时反汇编函数；对于了解什么负责什么很有用。

```
(lldb) disassemble -n '-[UIViewController setTitle:]'
```

反汇编 Objective-C 方法 `-[UIViewController setTitle:]`。

```
(lldb) disassemble -a 0x000000010b8d972d
```

反汇编包含地址 `0x000000010b8d972d` 的函数。

### 模块

```
(lldb) image list
```

列出加载到可执行文件进程空间中的所有模块。

```
(lldb) image list -b
```

获取加载到可执行文件进程空间中的所有模块的名称。

```
(lldb) process load /Path/To/Module.framework/Module
```

将位于路径的模块加载到可执行文件的进程空间中。

## 附录 B：Python 环境设置

如果你正在积极寻找用于 Python 相关章节的 Python 编辑器，这里有一些建议。

### 获取 Python

MacOS 不再预装 Python。但是，如果你打开一个终端窗口并尝试启动 Python，系统会提供下载并安装 Apple 推荐的版本以及其他命令行开发工具。在终端中，输入 `python3`，你的计算机将启动交互式 Python shell 或显示如下对话框：

![](img/img158.png)

如果由于某种原因，你喜欢在终端中 `rm` 随机内容并且需要重新安装 Python，你可以从官方下载页面 ([`www.python.org/downloads/`](https://www.python.org/downloads/)) 下载 Python，或使用 homebrew 包管理器。确保下载与 LLDB 打包版本匹配的 Python 版本。如果你不确定要获取哪个版本，可以通过终端获取 LLDB Python 版本：

```
% lldb
(lldb) script import sys; print(sys.version)
```

你会看到类似这样的内容：

```
3.9.6 (default, Mar 10 2023, 20:16:38)
[Clang 14.0.3 (clang-1403.0.22.14.1)]
```

这来自 Xcode 版本 14.3。如果你安装了更新的 Xcode，你的输出可能会有所不同。你可以忽略那里的 `Clang` 版本，因为那不相关。相关的是 `3.9.6`。

不要担心版本号的最后一部分。只要你有某个版本的 Python 3，你就可以。版本 2 和 3 之间有许多重大更改。

### Python 文本编辑器

官方网站维护着一个 Python 编辑器列表 ([`wiki.python.org/moin/PythonEditors`](https://wiki.python.org/moin/PythonEditors))。根据我女儿（她在大学学习计算机科学，嗨，Kitty！）的说法，想要免费编辑器的酷 Python 开发者使用 *Visual Studio Code* (VS Code) 或 *Vim*。

对于你将在本书中编写的简短快速的 Python 脚本，以及类似于 Xcode 的体验，我建议使用 Microsoft 的 *Visual Studio Code*。VS Code 是一个通用编辑器，最近在 Python 和在 Linux 上编写 Swift 的开发者中变得非常流行。你可以从 VS Code ([`code.visualstudio.com`](https://code.visualstudio.com)) 网站下载它。

![](img/img159.png)

上面是 VS Code 编辑器的截图，正在编辑一个 Python 文件，本例中是 `keychain.py`。

本书中所有的 LLDB Python 脚本都是在 VS Code 中编辑和测试的。

你需要添加一个 Python 支持扩展，以使开发和调试 LLDB Python 脚本更容易。幸运的是，Microsoft 维护着一个官方扩展，为 Python 代码提供代码补全、linting、调试等功能。

要向 VS Code 添加扩展，请按 *⌘-Shift-X* 切换到 *Extensions* 视图，然后在搜索框中输入“python”。你会看到相当多的选择，但找到 *Microsoft* 的那个，然后选择它。然后点击 *Install*。

![](img/img160.png)



另一个流行的选择是使用 Vim。即使你决定使用 VS Code 或其他编辑器，我也强烈建议你至少掌握 Vim 的基本用法。它默认安装在许多 *nix 系统上，包括 macOS。虽然它通常不是默认安装的，但安装起来通常非常容易。因此，当你在离家编程时，可以确保它可用。如果你在远程 Web 服务器上，或者在深夜坐在冰冷的数据中心地板上试图让公司系统重新上线，这一点就显得尤为重要。

与 VS Code 类似，也有扩展可以使处理 Python 代码更加容易。与 2015 年发布并由微软主导的 VS Code 不同，Vim 及其前身 vi 自《星球大战》原三部曲首次在影院上映以来就已存在。有许多包管理器和 Python 扩展——在 Vim 中，它们被称为 *插件*——可供使用。在网上搜索“python vim ide”，你会发现许多优秀的教程和资源来帮助你入门。

### 使用 LLDB Python 模块

使用 Python 时，你经常会导入模块来执行该模块中的代码或类。使用 LLDB 的 Python 模块时，你有时会在脚本中遇到 `import lldb`，通常是在最顶部。

默认情况下，Xcode 会启动一个捆绑在 Xcode 中的 Python 版本。当 Xcode 启动这个捆绑版本的 Python 时，`lldb` 模块位置的路径会自动设置。然而，在你正常的 Python 开发中，如果你通过 VS Code 或 Vim 执行脚本，你将无法访问此模块。因此，你需要修改 `PYTHONPATH` 环境变量，以包含 LLDB Python 模块所在的适当目录。

如果你不熟悉更新终端环境，请打开一个终端窗口并查看你正在使用的 shell。它会显示在终端窗口的标题栏中，可能是 `zsh` 或 `bash`。如果在标题栏中没有看到这两个中的任何一个，请输入以下命令：

```
% echo $0
```

终端将显示你当前 shell 的名称。现在，在你的主目录中，如果你使用 `bash`，则使用 `touch` 命令创建一个名为 `.bash_profile` 的文件；如果你使用 `zsh`，则创建 `.zshrc`。如果文件不存在，这将创建该文件。

```
% touch ~/.bash_profile
```

或者：

```
% touch ~/.zshrc
```

在你最喜欢的文本编辑器中打开刚刚创建的文件，并添加以下代码行：

```
export PYTHONPATH="/Applications/Xcode.app/Contents/SharedFrameworks/LLDB.framework/Resources/Python:$PYTHONPATH"
```

*注意*：这假设你的 Xcode 位于 `/Applications/Xcode.app`。如果不是，因为你特别喜欢与众不同，那么你需要更改路径。只需在终端中输入 `xcode-select -p` 即可找到 Xcode 的正确路径。

保存并关闭文件。现在，重启终端以加载你的更改。通过输入以下命令确认一切正常：

```
% echo $PYTHONPATH
```

终端应显示你刚刚添加的路径。现在，你将能够从计算机上的任何 Python 会话访问 `lldb` 模块。

这样做使你能够在调试时在 VS Code（或等效工具）中检查语法错误——而不是在脚本加载到 LLDB 时才发现语法错误。

## 附录 C：有用的代码片段

本书的原作者 Derek Selander 创建了一个很棒的 Python 脚本和其他实用程序仓库。你可以探索 Derek 仓库的当前版本（[`github.com/DerekSelander`](https://github.com/DerekSelander)），看看他现在正在做的所有有趣的事情。

本附录的材料包含 Derek 的 `LLDB` 仓库的一个分支。该仓库包含书中提到的一些实用程序，这些实用程序值得在各自章节之外有一个归宿。它们是有用的工具，欢迎你随意探索和使用。

随着 Apple 不断发展和更新其软件，这些工具可能会失效，我们将努力修复它们或寻找解决方法。请查看本书的在线论坛以提问或报告某些功能不再有效。
