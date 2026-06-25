# Python 漏洞赏金自动化：漏洞猎人的秘密





![](img/898a3478eb4d91dacf55ab9daee141ea_0_0.png)




![](img/898a3478eb4d91dacf55ab9daee141ea_1_0.png)


# 关于作者

Syed Abuthahir，又名Syed，目前在一家产品公司担任安全工程师，在信息安全领域拥有超过4年的经验。他是一名活跃的漏洞赏金猎人，同时也是一名Python开发者。他曾被列入微软、苹果、雅虎、宝马、Adobe、IBM、SAP、福特、OPPO等众多知名公司的荣誉榜。他曾两次获得荷兰政府的表彰信，三次获得Avira的表彰信。他毕业于印度泰米尔纳德邦拉马纳塔普拉姆的工程学院计算机科学与工程专业。他的职业生涯始于Python开发者，一年后转向网络安全领域。他也作为开发者为开源社区做出贡献。

你可以在GitHub上关注他 - [https://github.com/abuvanth](https://github.com/abuvanth)

如有任何疑问和需要澄清的地方，请随时通过 [developerabu@gmail.com](mailto:developerabu@gmail.com) 联系。

# 关于本书

这是这位作者的第一本书。本书演示了针对目录中提到的每个主题，使用Python进行实践自动化操作。本书为你提供了关于如何自动化某些任务以减少重复性工作，并执行开源情报和侦察的自动化方法的基本概念。本书还在Python速成课程部分提供了Python编程的概述。本书是《使用Python实现漏洞赏金自动化》系列的第一部分。

# 免责声明

本书中提供的信息纯粹用于教育目的。本书作者不对因错误使用而造成的任何损害负责。

##### 结论

# 为什么我们需要自动化？

重复的手动工作浪费我们的时间和精力。它可能会让你对自己正在做的事情感到筋疲力尽。因此，我们需要将这些重复性任务自动化，以节省我们的时间和精力，专注于其他领域。

# 为什么选择Python？

Python对于新手和初学者来说非常容易学习。它具有简化的语法，因此任何人都可以轻松阅读和理解代码。Python有大量的工具和模块可用，只需编写几行代码即可完成我们的任务。

# 什么是漏洞赏金？

漏洞赏金是公司或个人为世界上任何人发现其网站或基础设施中的安全漏洞而提供的金钱奖励或纪念品。许多组织有负责任的披露政策，他们可能不提供金钱奖励，但会在其网站的荣誉榜页面上提及发现其系统中有效安全漏洞的人的名字。

# Python

Python是一种解释型语言，这意味着我们不需要将整个程序编译成机器代码来运行程序。Python解释器在运行时逐行翻译代码，因此我们可以直接运行Python程序而无需编译。Python已经包含在基于Linux的操作系统中。如果你是Windows用户，你可以从Python官方网站下载并安装它 - https://www.python.org/downloads/ 。对Python2的支持已不再提供，因此我们将只使用Python3。

## Python速成课程

在进入漏洞赏金自动化之前，我们应该学习Python编程的基础知识。我们不会深入探讨Python，但我们将学习Python编程的基本原理和必要主题。

让我们编码

Hello World:

```
print("Hello Bug Bounty World")
```

将上述代码保存为hello.py，并通过以下命令执行程序。

```
python hello.py
```

恭喜，你已成功执行了第一个Python程序。

### 变量和数据类型

变量声明不是必需的。Python是动态类型的。因此，我们可以直接将任何值存储到变量中，如下所示

```
url = "http://google.com"   # string
port = 8080                 # int
version = 5.5               # float
vulnerable = True           # boolean, True or False
domains = ['uber.com','yahoo.com','ebay.com'] # list
ip = ("216.58.197.46","192.168.1.1") # tuple
server = {"uber":"nginx","zomato":"envoy"} # dictionary
vulnerable_versions = {4.4,4.5,4.6,4.7} # set

"""
This is the multi line comments,
which is used to describe the code.
This part is ignored at runtime.
"""
```

在上面的代码中，字符串后面跟着井号（#）的是注释。这些不会被执行。

### 字符串

字符串是用单引号或双引号括起来的字符集合。我们可以将字符串视为数组。例如，如果你想打印url中的字符'g'，你可以像数组一样通过字符的索引来访问特定字符。

```
url = "http://google.com"
print(url[7])  # g is in 7th position.Index starting from 0
print(len(url)) # print number of characters in url.
```

#### 字符串函数示例

##### Split

我们将使用split函数来分离域名和url方案

```
print(url.split('/')[2])
```

在上面的代码中，split函数将字符串分隔成子字符串，并以列表形式输出，如['http:', '', 'google.com']

##### Strip

strip函数用于从字符串的开头和结尾删除特定字符。

示例

```
language = "malayalam"
print(language.strip("m"))
```

这段代码的输出将是 'alayala'

##### Rstrip

rstrip用于删除字符串末尾的特定字符。

示例

```
language = "malayalam"
print(language.rstrip("m"))
```

这段代码的输出将是 'malayala'

##### Lstrip

lstrip 函数用于移除字符串开头的指定字符。

示例

```
language = "malayalam"
print(language.lstrip("m"))
```

此代码的输出将是 'alayalam'

##### Replace

replace 函数用于将字符串中的一个子串替换为另一个子串。

```
language = "malayalam"
print(language.replace("l","j"))
```

此代码的输出将是 'majayajam'

##### Count

Count 函数用于查找字符串中字符出现的次数。

```
language = "malayalam"
print(language.count('l'))
```

##### STARTSWITH AND ENDSWITH

startswith 函数用于查找字符串是否以指定字符开头。
endswith 函数用于查找字符串是否以指定字符结尾。
这两个函数返回 True 或 False。

```
language = "malayalam"
print(language.startswith('m'))
print(language.endswith('m'))
```

##### STRING FORMATTING

Python 使用类似 C 语言的字符串格式化，% 运算符用于格式化一组变量，其值包含在元组中。

```
app = "wordpress"
version = 4.8
print("%s version %s is vulnerable" % (app,version))
```

- %s 用于字符串
- %d 用于整数
- %f 用于浮点数
- %x 用于整数的十六进制表示

##### PYTHON COLLECTIONS

Python 中有四种集合数据类型。

- 列表 (List)
- 元组 (Tuple)
- 集合 (Set)
- 字典 (Dictionary)

##### LIST

Python 列表类似于数组，但我们可以存储不同数据类型的集合，并且可以像数组一样使用索引访问元素。

示例：

```
data = ["google.com",80,5.5]
print("domain "+data[0])
print(data[-2]) # 负索引，你可以通过 -1 索引访问最后一个元素，通过 -2 访问倒数第二个元素
print(len(data)) # 打印列表的大小
```

在上面的代码中，+ 运算符执行两个字符串的连接。

如果你想将字符串与整数连接，你应该将整数转换为字符串，如下所示：

```
print("Port :"+str(data[1]))
```

列表函数示例

```
ports = [80,81]
ports.remove(80)  # remove 函数从列表中删除元素 80
ports.append(8080) # append 函数在末尾添加元素 8080
ports.insert(1,81) # insert 函数在指定位置添加元素 81
ports.pop()       # pop 函数移除指定索引的元素，如果未指定索引，它将移除最后一个元素。
ports.clear()     # 使列表变为空列表
```

还有更多列表函数，我们稍后会学习。

##### TUPLE

元组类似于列表，但元组是不可变的，一旦定义就不能删除或插入元素。

示例：

```
tup = ("google.com",80,5.5)
```

##### SET

集合是用花括号括起来的唯一值的集合。我们可以执行并集、交集等集合操作。

示例

```
numbers = {1,2,3,4,5,6}
numbers_2 = {4,5,6,7,8,9}
print(numbers.union(numbers_2))
print(numbers.intersection(numbers_2))
```

集合函数示例

```
numbers = {1,2,3,4,5,6}
numbers.add(7) # 向集合添加新元素
numbers.discard(5) # 从集合中移除元素 5
numbers.remove(8) # 我们可以使用 remove 函数，但如果元素不存在，它会引发异常
```

##### DICTIONARY

字典是一个无序的 Python 对象，它像 JSON 一样保存键值对。

示例

```
phone = {"redmi":10000,"nokia":15000,"oppo":10000}
print(phone['redmi'])
print(phone['nokia'])
```

在上面的代码中，我们定义了一个字典，并通过其键访问其值。

```
print(phone.keys())
print(phone.values())
```

在上面的代码中，keys 函数返回字典中的键列表，values 函数给出值列表。

你可以使用 update 函数更新字典。

示例

```
phone.update({"oneplus":20000})
print(phone)
del phone["oppo"]
print(phone)
```

在上面的代码中，我们更新了 phone 字典并从字典中删除了一个条目。

```
print(phone.get("redmi"))
```

在上面的代码中，我们使用 get 函数访问元素，如果元素不存在，它将返回 None。

##### BASIC OPERATORS

与其他编程语言一样，加法、减法、乘法、除法可以用于数字以执行算术运算。

```
a = 5
b = 2
print(a + b) # 加法
print(a - b) # 减法
print(a * b) # 乘法
print(a / b) # 除法，结果为 2.5
print(a // b) # 整除，结果为 2
print(a ** b) # 幂运算符，5 的 2 次方结果为 25。
```

我们可以对字符串使用加法运算符来连接两个或多个字符串。

```
string_1 = "Bug "
string_2 = "Bounty "
string_3 = "Automation"
print(string_1+string_2+string_3)
```

我们可以对字符串使用乘法运算符来形成具有重复序列的字符串。

```
hello= "hello"
print(hello*5)
```

上面的代码打印 5 次 hello。

我们可以对列表使用加法运算符来连接两个以上的列表。我们也可以对列表使用乘法运算符。

```
list_1 = [1,2,3,4,5]
list_2 = [6,7,8,9,0]
print(list_1 + list_2)
print(list_1*3)
```

##### CONDITIONS AND LOOPS

条件和循环是任何编程语言中非常重要的部分，没有条件，程序就无法做出决策，这意味着程序无法决定哪个执行路径是正确或错误的。循环会一遍又一遍地执行代码块，直到条件得到满足。

##### IF CONDITIONS

条件决定是否执行代码块。如果条件为假，则执行 else 块。if 条件表达式后的冒号很重要，缩进也很重要。缩进意味着在 if 条件、循环或函数之后有四个空格。

示例

```
fixed_version = 8.4
version = 8.3
if version < fixed_version:
    print("version {} is vulnerable".format(version))
else:
    print("Not Vulnerable")
```

Format 是一个字符串函数，用于在花括号内插入任何值。

##### ELSE IF

```
app = 'wordpress'
if app == 'drupal':
    wordlist = 'drupal.txt'
elif app == 'wordpress':
    wordlist = 'wordpress.txt'
```

上面的代码根据应用程序选择字典文件。

##### WHILE LOOP

While 循环执行代码块，直到其条件为真。当条件变为假时，控制退出循环。

```
i=1
while i<=50:
    print(i)
    i+=1
```

上面的代码打印 1 – 50。

##### FOR LOOP

For 循环用于遍历 Python 对象，如列表、元组、集合、字典和字符串。我们将在自动化中主要使用 For 循环。

```
for i in range(1,51): #range 函数生成一个从 1 到 50 的列表。
    print(i) #打印 1 到 50

domains = ['google.com','ebay.com','yahoo.com']
for domain in domains:
    print(domain)

phones  = {"redmi":10000,"nokia":15000,"oppo":10000}
for phone in phones:
    print(phones[phone])

url = "https://google.com"
for u in url:  # 遍历字符串
    print(u)
```

##### FUNCTIONS

函数是可以在程序中被多次调用的语句块。一个函数可以接受一个值作为参数，执行某些操作，然后返回一个值。让我们举一个编写函数的例子。

```
def hello(): # 无参数的函数
    print("Hello World")
hello()

def add(a,b): # 无参数的函数
    return a+b

print(add(5,4))

def isdomainlive(domain):
    #这里做一些事情来检查域名是否存活。
    return True #或 False

if isdomainlive("subdomain.example.com"):
    #如果域名存活则执行某些操作
    print("domain is alive")
```

##### ARBITRARY ARGUMENTS

任意参数用于将多个值作为参数传递给函数，该函数将把这些值作为元组接收。在函数定义中的参数名前添加 *。

```
def printdomains(*domains): # 函数定义
    for domain in domains:
        print(domain)

printdomains("google.com","apple.com","microsoft.com") # 函数调用
```

##### ARBITRARY KEYWORD ARGUMENTS

任意关键字参数用于将带有键的值传递给函数，该函数将把这些参数作为字典接收。在函数定义中的参数前添加 **。

```
def domaininfo(**domain):
    for key in domain:
        print(domain[key])

domaininfo(host="google.com",port=443)
```

##### 默认参数值

如果我们不带参数调用函数，它将使用默认值。

```python
def vulnerable(yes=True):
    if yes:
        print("Vulnerable")
    else:
        print("Not Vulnerable")

vulnerable(yes=False) # 输出为 not vulnerable
vulnerable()          # 输出为 vulnerable，因为它使用了默认值。
```

我们可以将列表、元组、集合、字典作为参数传递。

```python
def printobjects(data):
    if isinstance(data, dict):
        for key in data:
            print(data[key])
    else:
        for value in data:
            print(value)

printobjects([1, 2, 3, 4, 5])
printobjects(("A", "B", "C", "D"))
printobjects({1.1, 2.2, 3.3, 4.4})
printobjects({"redmi": 7000, "oppo": 10000})
```

这里的 `isinstance` 是一个函数，用于检查变量是否是给定类型的实例。字典只有键，所以我们检查了变量是否是 `dict` 的实例。`isinstance` 函数返回 `True` 或 `False`。

##### 文件操作

我们可以使用 Python 执行文件操作，如读取、写入、追加。

示例：以读取模式打开文件并打印其内容。

domain.txt

```
google.com
yahoo.com
ebay.com
```

```python
domain_file = open("domains.txt", "r")
print(domain_file.read())
for domain in domain_file.readlines():
    print(domain)
domain_file.close()
```

在上面的代码中，我们以读取模式 (`r`) 打开了一个名为 `domains.txt` 的文件，`read` 函数将文件内容作为字符串返回，`readlines` 函数返回文件中存在的行列表。

示例：以写入模式打开文件并写入一些内容。

```python
domains = ["google.com", "yahoo.com", "ebay.com"]
domain_file = open("domain_list.txt", "w")
for domain in domains:
    domain_file.write(domain + "\n")
domain_file.close()
```

在上面的代码中，我们以写入模式 (`w`) 打开了一个文件，如果文件不存在，它将被创建。

示例：以追加模式打开文件以追加一些内容。

```python
domains = ["facebook.com", "pinterest.com", "amazon.com"]
domain_file = open("domain_list.txt", "a")
for domain in domains:
    domain_file.write(domain + "\n")
domain_file.close()
```

与写入模式不同，追加模式不会删除文件的旧内容。

##### 异常处理

异常处理是一种处理运行时错误的机制，有时程序可能因运行时错误而停止工作。因此，我们应该使用异常处理来处理运行时错误。例如，如果我们尝试打开一个不存在的文件，就会导致运行时错误。

示例：

```python
try:
    testfile = open("filename.txt", "r")
except:
    print("File not found")
```

##### 正则表达式

正则表达式在自动化领域扮演着重要角色，因此学习 Python 中的 `re` 模块很重要。

让我们考虑一个场景，在生产部署中启用 Django 调试模式会导致敏感数据泄露。我们可以通过在网页中搜索特定模式来识别它。

网页中预期的词是 “URLconf defined”。

```python
import re
webpage_content = """ Django error occurred something....
    URLconf defined
"""
if re.search(r'URLconf\sdefined', webpage_content):
    print("Django Debug mode enabled")
```

在上面的代码中，我们使用 `import` 关键字包含了 `re`（正则表达式）模块。下一行你可以注意到三引号 (`'''`)，这意味着 Python 支持多行字符串。`re` 模块中的 `search` 函数在 `webpage_content` 中查找指定的模式，如果找到任何匹配，条件将为真。你可以看到正则字符串以 `r`（`r` 表示法）开头，这意味着正则表达式是一个原始字符串。

##### 正则表达式速成课

-   `\w` – 匹配一个字符或数字
-   `\d` – 仅匹配数字
-   `\s` – 匹配一个空格
-   `\w+` – 匹配一个或多个字符，包括数字
-   `\d+` – 仅匹配一个或多个数字
-   `\w*` – 匹配零个或多个字符，包括数字
-   `\d*` – 匹配零个或多个数字
-   `\s+` – 匹配一个或多个空格
-   `\s*` – 匹配零个或多个空格

你可以在这里玩转正则表达式 – https://regex101.com/

##### 让我们写一些正则表达式示例

> AwsAccessKey - AKIAIOSFODNN7EXAMPLE 或 ASIAIOSFODNN7EXAMPLE
> aws_secret_access_key=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLE

1.  匹配 AwsAccessKey 的正则表达式 - `A[SK]IA\w{16}`
2.  匹配 SecretKey 的正则表达式 - `[a-zA-Z0-9\/\=]{40}`

在这里你可以看到访问密钥以字符 ‘A’ 开头，下一个字母可能是 ‘K’ 或 ‘S’。所以我们使用 `[SK]` 来匹配 S 或 K，后跟字符 ‘A’。之后，`IA` 对所有访问密钥都是通用的。这些是识别 AWS 访问密钥的独特模式，那么其余部分呢？有 16 个随机字符，所以我们用 `\w{16}` 来匹配。

然后 AWS 密钥的长度是 40，并且没有像访问密钥那样的独特模式。斜杠 (`/`) 和 `=` 位于字符之间，所以我们在方括号中使用了它们。在这个正则表达式中，你可以注意到我使用了 `a-zA-Z0-9` 而不是 `\w`。因为 `\w` 也会匹配下划线 `_`。我们不需要匹配下划线 (`_`)，所以我没有使用 `\w`。

你可以在 regex101.com 上验证它。

让我们开始漏洞赏金自动化。

##### 使用 Python 进行自动化

我们将进行许多自动化以减少重复任务，从而节省我们的时间和精力。

##### 抓取漏洞赏金网站

你可以在这里查看漏洞赏金网站列表 – https://www.vulnerability-lab.com/list-of-bug-bounty-programs.php

现在我们将抓取这个网站，并获取拥有漏洞赏金计划或负责任披露政策的网站列表。

我们将使用 `bs4` 和 `requests` 模块，它们是第三方 Python 模块，因此我们首先应该通过执行以下命令来安装这些模块。

```
pip install bs4 requests
```

如果发生错误，请在命令中使用 `sudo`。

让我们编写一个抓取代码。

##### 网站列表

```python
from bs4 import BeautifulSoup as sp
import requests
url = "https://www.vulnerability-lab.com/list-of-bug-bounty-programs.php"
webpage = requests.get(url=url) # 发送一个 GET 请求
soup = sp(webpage.content, 'html.parser')
tables = soup.find_all('table')
a_tags = tables[4].find_all('a')
sites_list = open("bug-bounty-sites.txt", "w")
for a in a_tags:
    sites_list.write(a.get('href') + '\n')
```

首先，我们需要导入必要的模块并向 URL 发送 GET 请求以获取网页的 HTML 内容，然后为 BeautifulSoup 类创建一个对象 (`soup`) 用于解析 HTML，你可以使用浏览器的检查元素功能找到网站列表在 HTML 中的位置，你会发现一个包含网站列表的表格，这个网页中有 6 个表格，所以我使用 `find_all` 函数并以 `table` 作为参数来选择所有表格，`find_all` 函数返回表格内容的列表。第五个表格只包含网站列表，所以我使用索引 4 选择第 5 个表格，然后应用 `find_all` 函数，参数为 ‘a’。现在 `find_all` 函数返回所有 ‘a’ 标签。

我们可以使用 `for` 循环迭代它，将网站写入文件。在 `for` 循环中，`a` 标签一个接一个地出现，我们只需要链接，所以我们可以通过调用 `get('href')` 函数来获取它。现在 `bug-bounty-sites.txt` 文件已创建，其中包含漏洞赏金网站列表。

##### 域名列表

现在我们将清理网站以获取不带协议和路径的域名。这个域名列表对于执行子域名枚举过程非常有用。

示例：从 `https://google.com/test/path` 到 `google.com`

让我们编写代码。

```python
site_list = open("bug-bounty-sites.txt", 'r')
sites = site_list.readlines()
domain_list = open("bug-bounty-domains.txt", "w")
for site in sites:
    if not 'mailto' in site:
        split_site = site.split('/')
        if len(split_site) > 1:
            domain_list.write(split_site[2] + '\n')
```

在上面的代码中，我们打开了网站列表文件，并打开了一个新文件来写入域名，然后遍历网站，检查是否存在 `mailto` 关键字以移除不必要的电子邮件，然后使用 `split('/')` 函数分割网站中的协议和路径，该函数返回 `['https:', '', 'google.com', 'path', 'path2']`，并通过索引 2 访问它并将其写入文件。

##### 关键词列表

关键词列表在进行OSINT（开源情报）自动化时非常有用。

现在我们将从域名列表中获取关键词列表。

```python
domain_list = open("bug-bounty-domains.txt","r")
word_list = open("bug-bounty-wordlist.txt","w")
for domain in domain_list.readlines():
    split_domain = domain.split(".")
    if len(split_domain)>1:
        if len(split_domain[-2])>2:
            word_list.write(split_domain[-2]+"\n")
```

第一行以读取模式打开域名列表文件，第二行以写入模式打开关键词列表文件。第三行遍历域名列表，第四行使用点号分割域名，将域名关键词与域名本身分离。`split('.')`函数返回`['google','com']`。如果域名长度小于2则忽略该域名，如果关键词长度小于3则忽略该关键词。因为这些关键词在进行OSINT时可能会产生误报。这段代码存在一些缺点，因为它会排除像`domain.co.uk`这样的域名。如果你需要精确的域名关键词，可以使用名为`tldextract`的第三方模块来获取域名关键词。

```bash
pip install tldextract
```

```python
import tldextract
domain_list = open("bug-bounty-domains.txt","r")
word_list = open("bug-bounty-wordlist.txt","w")
for domain in domain_list.readlines():
    tld = tldextract.extract(domain)
    word_list.write(tld.domain+"\n")
```

这种方法需要一些时间，因为该模块通过API查询来检索域名信息。如果你的网速很快，可以优先选择这种方法来获取精确的域名关键词。

##### 使用SHODAN进行OSINT自动化

Shodan是一个爬取全球整个互联网的搜索引擎。Shodan监控每一个公共IP地址，收集有关各个IP地址所使用的服务和技术的信息。

示例：使用Shodan查询获取启用了调试模式的Django服务器

```
html:"URLconf defined"
```

![](img/898a3478eb4d91dacf55ab9daee141ea_47_0.png)

你可以从上图看到，有24375台服务器在其Django服务器中启用了调试模式。

生产环境中的调试模式会导致敏感信息泄露。让我们将其升级为敏感信息泄露。只需复制IP地址并向`https://IPADDRESS/admin`发送POST请求，这将返回包含敏感信息（如内部IP地址）的回溯信息，并且可能包含可见的MongoDB URI、Redis缓存URI凭证，但像密码、密钥这样的敏感信息默认会被Django隐藏。如果你获得了Redis缓存URI，可以通过写入crontab文件来实现RCE（远程代码执行）。

你可以在网上找到关于Redis服务器RCE的相关文章。
https://book.hacktricks.xyz/pentesting/6379-pentesting-redis#redis-rce

如何查找属于漏洞赏金网站的启用了调试模式的Django服务器。

Shodan查询示例

```
html:"URLconf defined" ssl:"sony"
```

让我们开始自动化。

##### DJANGO调试模式SHODAN自动化

让我们通过执行以下命令安装shodan模块。

```bash
pip install shodan
```

```python
import shodan
SHODAN_API_KEY = "YOUR_SHODAN_API"
api = shodan.Shodan(SHODAN_API_KEY)
words = open("bug-bounty-wordlist.txt","r")
django_debug_list = open("django-debug-list.txt","w")
for word in words.readlines():
    query = "html:'URLconf defined' ssl:"+word.strip('\n')
    try:
        results = api.search(query)
        print('Results found: {}'.format(results['total']))
        for result in results['matches']:
            print(word)
            print('IP: {}'.format(result['ip_str']))
            port = result['port']
            if port in [80,443]:
                if port==443:
                    ip = "https://"+result['ip_str']
                else:
                    ip = "http://"+result['ip_str']
            else:
                ip = "http://"+result['ip_str']+":"+str(port)
            django_debug_list.write(ip+'\n')
            print('')
    except Exception as e:
        print(e)
```

这个shodan python模块是shodan API的官方封装。我们可以通过这个模块使用shodan文档中指定的所有过滤器。你需要在shodan.io上创建一个账户来获取API密钥。每年11月作为黑色星期五优惠，shodan会以5美元的价格提供会员账户。你可以负担得起。

在上面的程序中，我们打开了一个域名关键词列表文件并遍历它，然后构建shodan查询，该查询可以传递给shodan搜索API函数，该函数返回一个字典列表。你可以手动检查IP地址，也可以自动化这个过程。

好的，让我们开始自动化

```python
import requests,re
django_debug_list = open("django-debug-list.txt","w")
regex = r"(?:mongodb|redis):\/\/"
for ip in django_debug_list.readlines():
    try:
        response = requests.post(url=ip.rstrip("\n")+"/admin",data={},verify=False)
        if re.search(regex,response.content):
            print("Mongodb/Redis URI Found")
    except Exception as e:
        print(e)
```

这里你可以看到用于匹配`mongodb://`或`redis://`或两者的正则表达式。你可以看到一个`rstrip`函数，它用于删除字符串右侧的内容，这里我删除了换行符（`\n`）。我传递了一个参数`verify=False`，这意味着我告诉程序不要验证服务器的SSL证书。你可以使用自己的正则表达式来匹配mongodb/redis URI以外的其他内容。

##### LARAVEL调试模式泄露敏感信息

与Django调试模式类似，Laravel框架也会通过回溯泄露敏感信息。

Shodan查询

```
html:"Whoops! There was an error"
```

![](img/898a3478eb4d91dacf55ab9daee141ea_51_0.png)

在Laravel框架中，凭证默认不会被隐藏。因此你可以寻找更多的凭证以及敏感配置。
你可以通过更改Django调试模式自动化中的代码来自动化这个过程。

- 更改Shodan查询
- 添加更多正则表达式，如AWS访问密钥/秘密密钥

就是这样。

##### SPRING BOOT ACTUATOR端点暴露敏感数据

Spring Boot Actuator用于监控和管理使用Spring Boot框架开发的应用程序。有时开发者启用了敏感的Actuator端点，却忘记为这些端点启用身份验证。如果你在Spring Boot服务器中发现了Actuator端点会怎样？你可以关闭服务器，可以检索导致账户接管的访问令牌和会话凭证，还可以看到许多内部网络配置。你可以在网上找到许多关于此问题的文章。

##### 使用SHODAN查找SPRING BOOT服务器

使用以下Shodan查询查找Spring Boot服务器。

```
http.favicon.hash:116323821
```

![](img/898a3478eb4d91dacf55ab9daee141ea_53_0.png)

在图片中你可以看到超过20万台服务器运行着Spring Boot框架。

让我们开始自动化

```python
import shodan

SHODAN_API_KEY = "YOUR_SHODAN_API_KEY"

api = shodan.Shodan(SHODAN_API_KEY)
out_file=open('sping-boot-servers.txt','a')
query='http.favicon.hash:116323821'
try:
    results = api.search(query)
    print('Results found: {}'.format(results['total']))
    for result in results['matches']:
        print('IP: {}'.format(result['ip_str']+':'+str(result['port'])))
        if result['port'] in [80,443]:
            if result['port']==80:
                scheme = "http://"
            else:
                scheme = "https://"
            out = scheme+result['ip_str']
        else:
            out = "http://"+result['ip_str']+':'+str(result['port'])
        out_file.write(out+'\n')
        print('')
except shodan.APIError as e:
    print('Error: {}'.format(e))
```

这个脚本与前一个脚本的功能完全相同。

现在我们有了Spring Boot服务器IP地址列表。

让我们用Actuator端点对IP进行模糊测试。我们将使用wfuzz工具，这是一个第三方模块。所以在编写代码之前请先安装该模块。

```bash
pip install wfuzz
```

```python
import requests
import wfuzz
wordlist = requests.get('https://raw.githubusercontent.com/danielmiessler/SecLists/master/Discovery/Web-Content/spring-boot.txt').text.split("\n")
springs = open("spring-boot-servers.txt","r")
payloads = wfuzz.get_payload(wordlist)
for spring in springs.readlines():
    print("Fuzzing - "+spring)
    try:
        fuzzer = payloads.fuzz(url=spring.rstrip("\n")+"/FUZZ",sc=[200])
        for result in fuzzer:
            print(result)
    except:
        pass
```

我们导入了必要的模块，并使用requests模块从SecLists仓库获取了Spring Boot特定的关键词列表。我们打开了一个包含Spring Boot服务器IP列表的文件。下一行我们通过提供关键词列表生成了载荷。遍历IP列表进行模糊测试。我们只过滤了200响应代码。

如果存在shutdown端点，这意味着你可以关闭服务器。如果存在heap dump端点，你可以获取用于接管账户的密钥。你可以在网上阅读关于此的详细信息。

我们可以根据服务器中使用的技术更改关键词列表。我们稍后会学习相关内容。

许多安全研究人员通过这些问题赚取了大量收入。你可以在hackerone的hacktivity页面上看到公开的漏洞报告。

##### 配置错误的 Jenkins 实例

Jenkins 实例用于执行与开发、部署、测试和集成等相关的任务。许多 Jenkins 实例在认证方面配置错误，这意味着任何 GitHub 用户都可以登录到该配置错误的 Jenkins 实例。许多 Jenkins 实例使用默认凭据（如 admin/password）运行，许多实例在没有认证的情况下运行。许多实例启用了注册功能，这意味着任何人都可以创建账户并获得该 Jenkins 实例的管理员访问权限。

如果你获得了管理员访问权限，你可以访问他们开发的软件仓库，其中可能包含凭据，你可以通过脚本控制台执行远程代码执行。
你可以在网上找到许多与此问题相关的文章。

我通过这个问题赚了超过 1 万美元。

用于查找 Jenkins 实例的 Shodan 查询：

| 无认证的 Jenkins | "X-Jenkins" http.title:"Dashboard" |
| 使用 SSO（单点登录）登录，如 github、bitbucket 等 | html:"securityRealm" |
| 所有 Jenkins 实例 | "X-Jenkins" |

![](img/898a3478eb4d91dacf55ab9daee141ea_57_0.png)

Shodan 上有超过 8.7 万个 Jenkins 实例。

你可以使用之前的 Python 脚本，只需更改 Shodan 查询。

我已经实现了使用 GitHub 场景的自动化登录

```python
from selenium import webdriver
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.firefox.options import Options
import re
options = Options()
options.headless = False
username = "Your Github username"
password = "Your github password"
jenkins_list = open('jenkins-instances.txt','r').readlines()
for jenkins in jenkins_list:
    jenkins = jenkins.rstrip('\n')
    print('Checking - '+jenkins)
    driver = webdriver.Firefox(options=options)
    driver.set_page_load_timeout(20)
    try:
        driver.get(jenkins)
    except:
        print("Page load timeout")
    driver.implicitly_wait(20) #gives an implicit wait for 10 seconds
    try:
        element = driver.find_element_by_id('login_field')
        element.send_keys(username)
        element = driver.find_element_by_id('password')
        element.send_keys(password)
        element = driver.find_element_by_name('commit')
        element.click()
        element = driver.find_element_by_id('js-oauth-authorize-btn')
        element.click()
    except:
        pass
    if re.findall(r'Manage\sJenkins',driver.page_source):
        print(jenkins+' - Jenkins Misconfigured')
    driver.quit()
```

我们使用了 Selenium 进行浏览器自动化，导入了必要的包，我们将 headless 模式设置为 false，因为有时 GitHub 会要求你输入 OTP，那时你需要浏览器来输入 GitHub OTP，之后你可以将 headless 设置为 True，这可以防止打开浏览器。
我们创建了一个 webdriver 对象并传递了 URL 来获取页面。这里我们将等待时间设置为 20 秒，因为 find_element_by_id 会抛出异常，因为它在页面加载之前执行。所以我们设置了 20 秒的等待时间。如果你的互联网连接很快，可以减少时间。
一旦页面加载完成，它将找到名为 login_field 的用户名字段 ID 和密码字段来填写凭据，并自动点击登录按钮，然后页面会加载另一个名为授权按钮的按钮，它也会自动点击，完成后它将重定向到 Jenkins 实例。
如果 Jenkins 实例配置错误，它将打印“Misconfigured jenkins instance”，因为我们搜索了正则表达式“Manage\sJenkins”，就是这样。
我将在本书的后续部分自动化其他 SSO 提供商。

##### 使用默认凭据的 SonarQube 实例

SonarQube 是一个开源的静态代码分析工具，它持续检查代码质量和代码中的安全漏洞。一些开发者忘记了移除默认凭据。

SonarQube 的默认凭据是 admin/admin

用于查找 SonarQube 实例的 Shodan 查询

```
http.title:"SonarQube"
```

```python
import shodan
SHODAN_API_KEY = "YOUR_SHODAN_API_KEY"
api = shodan.Shodan(SHODAN_API_KEY)
out_file=open('sonarqube-instances.txt','a')
query='http.title:"SonarQube"'
try:
    results = api.search(query)
    print('Results found: {}'.format(results['total']))
    for result in results['matches']:
        print('IP: {}'.format(result['ip_str']+':'+str(result['port'])))
        if result['port'] in [80,443]:
            if result['port']==80:
                scheme = "http://"
            else:
                scheme = "https://"
            out = scheme+result['ip_str']
        else:
            out = "http://"+result['ip_str']+':'+str(result['port'])
        out_file.write(out+'\n')
        print('')
except shodan.APIError as e:
    print('Error: {}'.format(e))
```

相同的代码，但这里只更改了查询以获取 SonarQube 的 URL 列表。

```python
import requests as rt
import urllib3
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
urls = open("sonarqube-instances.txt","r")
data = {"login":"admin","password":"admin"}
endpoint="/api/authentication/login"
for url in urls.readlines():
    print("Testing - "+url)
    try:
        req = rt.post(url=url.rstrip("\n")+endpoint,data=data,verify=False)
        if req.status_code==200:
            print("Login success")
    except:
        pass
```

在上面的代码中，rt 是 requests 的别名，你可以使用“as”关键字将其命名为任何名称。

##### Jenkins 默认凭据测试

同样，你也可以测试 Jenkins 实例的登录。

Shodan 查询 - x-jenkins

```python
import requests as rt
import urllib3
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
urls = open("jenkins-instances.txt","r")
data = {"j_username":"admin","j_password":"password"}
endpoint="/j_acegi_security_check"
for url in urls.readlines():
    url = url.rstrip("\n")
    print("Testing - "+url)
    try:
        req = rt.post(url=url+endpoint,data=data,verify=False)
        if req.headers.get('location') and not "loginError" in req.headers["location"]:
            print("Login success")
    except:
        pass
```

这里的第三行是什么？我们在向 HTTPS 站点发出请求时禁用了 SSL 验证。因此终端中出现了嘈杂的 SSL 警告，所以我通过导入 urllib3 库将其禁用了。

你可以在这里看到 - [https://github.com/abuvanth/default-credentials](https://github.com/abuvanth/default-credentials) 我的仓库包含了应用程序的默认凭据。

##### 无认证的 Prometheus 实例

Prometheus 是一个开源的监控系统，用于监控应用程序服务器、数据库服务器、Kubernetes 集群或该集群中运行的任何内容。

这个 Prometheus 实例默认没有认证，这意味着该实例应该在本地网络或 VPC（虚拟私有云）内运行。许多开发者忘记了限制该实例对互联网的可见性。

如果你获得了对该实例的访问权限，你可以看到大量关于网络和内部资源的日志和信息。

Shodan 查询：

```
http.title:"Prometheus Time series"
```

![](img/898a3478eb4d91dacf55ab9daee141ea_62_0.png)

Shodan 上有超过 3 万个无认证的 Prometheus 实例可见。你可以检查是否有任何漏洞赏金网站暴露了该实例。

##### 使用默认凭据的 Grafana 实例

Grafana 是一个开源的分析仪表板，用于监控服务器、数据库服务器和云资源的性能。有时开发者忘记了更改默认凭据。

Shodan 查询：

```
http.title:"Grafana"
```

![](img/898a3478eb4d91dacf55ab9daee141ea_63_0.png)

Shodan 上有超过 8.1 万个 Grafana 实例可见。

你可以在每个实例中测试默认凭据。凭据 - admin/admin

```python
import shodan
SHODAN_API_KEY = "Your Shodan Api"
api = shodan.Shodan(SHODAN_API_KEY)
out_file=open('grafana-instances.txt','a')
query='http.title:"Grafana"'
try:
    results = api.search(query)
    print('Results found: {}'.format(results['total']))
    for result in results['matches']:
        print('IP: {}'.format(result['ip_str']+':'+str(result['port'])))
        if result['port'] in [80,443]:
            if result['port']==80:
                scheme = "http://"
            else:
                scheme = "https://"
            out = scheme+result['ip_str']
        else:
            out = "http://"+result['ip_str']+':'+str(result['port'])
        out_file.write(out+'\n')
        print('')
except shodan.APIError as e:
    print('Error: {}'.format(e))
```

测试 Grafana 的默认凭据

```python
import requests as rt
import urllib3
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
urls  = open("grafana-instances.txt","r")
data = {"user":"admin","password":"admin"}
endpoint="/login"
for url in urls.readlines():
    print("Testing - "+url)
    try:
        req = rt.post(url=url.rstrip("\n")+endpoint,json=data,verify=False)
        if req.status_code==200:
            print("Login success")
```

##### 如何查找登录端点和参数

让我们看看我是如何找到登录端点和参数的，这非常简单，在浏览器中打开网址，填写用户名和密码，点击登录按钮，然后用 Burp Suite 拦截请求，你就能看到如下所示的请求头和请求体：

![](img/898a3478eb4d91dacf55ab9daee141ea_66_0.png)

你可以看到这里的 POST 请求体是 JSON 格式，这就是为什么我们在代码中使用了 `json=data`。

##### 无身份验证的 Apache Airflow 实例

Apache Airflow 是一个开源的工作流管理软件。在我撰写本文时，默认安装是没有身份验证的。如果你获得访问权限，你可以在源代码中看到敏感的配置和凭证。

Shodan 查询：

```
http.title:"Airflow - DAGs"
```

![](img/898a3478eb4d91dacf55ab9daee141ea_67_0.png)

你可能会在这里找到更多 Shodan 查询 - [https://github.com/jakejarvis/awesome-shodan-queries](https://github.com/jakejarvis/awesome-shodan-queries)

##### 子域名枚举

一个网站可以有任意数量的子域名，这些子域名可用于运行应用程序的预发布和开发版本，也可能运行着像 Jenkins、SonarQube 以及我上面提到的所有实例，或者开发者可以托管任何东西。

我们可以编写一个子域名枚举工具，但重新发明轮子没有意义，开源社区中已经有许多现成的子域名枚举工具。

我个人使用的是用 Python 编写的 sublist3r 工具。它速度快，并且可以集成到我们的脚本中。好的，让我们来自动化我们的工作。

使用以下命令安装 sublist3r。

```
git clone https://github.com/aboul3la/Sublist3r.git
cd Sublist3r
pip install -r requirements.txt
python3 setup.py install
```

安装完成后，你可以返回到存放域名列表文件的目录。我们在 `bug-bounty-domains.txt` 文件中有一个域名列表，但有些域名以 "www" 开头，而 sublist3r 的输入应该是 `google.com` 而不是 `www.google.com`。所以我们需要从域名中去除 "www."。让我们写一个脚本

```
domains = open("bug-bounty-domains.txt","r")
domains2 = open("bug-bounty-domains-2.txt","w")
for domain in domains.readlines():
    domains2.write(domain.lstrip('www.'))
```

这里的 `lstrip` 是一个字符串函数，用于从字符串开头移除 "www."。

让我们进行子域名枚举

```
import sublist3r
domains = open("bug-bounty-domains-2.txt","r")
for domain in domains.readlines():
    domain = domain.rstrip("\n") #删除换行符(\n)
    subdomains = sublist3r.main(domain, 40,
domain+'_subdomains.txt',silent=True,engines=None,
enable_bruteforce=False,verbose= False,ports= None)
    for sub in subdomains:
        print(sub)
```

`sublist3r` 的 `main` 函数的第一个参数是域名，第二个是线程数，第三个参数是存储子域名列表的文件名。这里我们禁用了子域名暴力破解，因为它需要一段时间才能给出结果，但使用暴力破解可能会覆盖更多可能的域名。如果你希望使用暴力破解，可以通过在 `sublist3r` 的 `main` 函数中设置 `enable_bruteforce=True` 来启用它。该域名的子域名将以 `domain.com_subdomains.txt` 的形式存储。

子域名枚举完成，接下来我们要做什么？

##### 目录模糊测试

让我们对子域名的目录进行模糊测试，你可能会发现类似管理面板、备份文件或任何敏感内容的东西。

假设你在目录模糊测试期间发现了 `.git` 目录，你可以使用 git dumper 工具下载应用程序的源代码 - [https://github.com/arthaud/git-dumper](https://github.com/arthaud/git-dumper)。源代码可能包含凭证。我多次遇到这类问题，并获得了超过 2000 美元的赏金。你可以在网上找到许多与此问题相关的文章。

##### 域名可用性检查

在进行目录模糊测试之前，我们需要检查域名是否存活，因为向一个已失效的域名发送大量请求是浪费时间和带宽。

让我们写一段代码

```
import requests
import urllib3
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
def isdomainlive(domain):
    httpsUrl = "https://"+domain
    httpUrl = "http://"+domain
    urls = []
    try:
        requests.get(httpsUrl+"/robots.txt",timeout=5,verify=False)
        urls.append(httpsUrl)
    except:
        pass
    try:
        requests.get(httpUrl+"/robots.txt",timeout=5,verify=False)
        urls.append(httpUrl)
    except:
        pass

if urls:
    return urls
else:
    return False
```

将此代码保存为 `checkdomains.py`。这里我们做的是向端口 80 和 443 发送请求以检查域名的可用性。我们访问 `robots.txt` 端点，因为除此之外的端点内容都很大。`pass` 关键字在 Python 中什么都不做，它只是用来填充 `except` 块。`isdomainlive` 函数返回一个包含相应协议的域名列表（如果可用），否则返回 `False`。

##### 模糊测试

```
import requests
import wfuzz
import checkdomains
wordlist = requests.get('https://raw.githubusercontent.com/maurosoria/dirsearch/master/wordlists/common.txt').text.splitlines()
domains = open("bug-bounty-domains-2.txt","r")
payloads = wfuzz.get_payload(wordlist)
for domain in domains.readlines():
    subdomains = open(domain.rstrip("\n")+"_subdomains.txt","r")
    for subdomain in subdomains.readlines():
        urls = checkdomains.isdomainlive(subdomain.rstrip("\n"))
        if urls:
            for url in urls:
                print("Fuzzing - "+url)
                try:
                    fuzzer = payloads.fuzz(url=url+"/FUZZ",sc=[200])
                    for result in fuzzer:
                        print(result)
                except:
                    pass
```

这里我们导入了必要的模块，并从 dirsearch 仓库下载了目录字典。我们检查了域名是否存活。如果域名存活，则开始模糊测试，否则转到下一个子域名。整个过程需要一些时间，因为域名和子域名的数量很多。

如果你关闭终端窗口，脚本将停止工作。如果你想在后台运行此脚本，可以使用 `screen`。你可以在网上找到许多关于在终端中使用 `screen` 的文章。

##### 从 HTML、JS 中查找 S3 存储桶

S3 存储桶是亚马逊开发的静态文件存储，被数百万开发者用于软件开发。许多开发者通过 S3 存储桶（如 `something.s3.amazonaws.com/js/main.js`）引用静态文件，如 js、html、图像、css。在创建 S3 存储桶时，有时开发者会为公共用户配置不必要的策略和配置。这可能导致未授权的文件访问、上传/删除。我们可以编写自动化脚本，使用正则表达式来查找 S3 存储桶和密钥。

在编写自动化脚本之前，我们应该编写一个正则表达式来检测 S3 存储桶。

S3 存储桶 URL 的可能性有：

1.  `http://s3.amazonaws.com/[bucket_name]/`
2.  `http://[bucket_name].s3.amazonaws.com/`

有时 URL 中也包含区域，如 `http://bucketname.s3-east-1.amazonaws.com`

所以我们需要覆盖所有可能性。

让我们写一个正则表达式。

1.  `[\w\-\.]+\.s3\.?(?:[\w\-\.]+)?\.amazonaws\.com`

这里我们写了第一种可能性，并匹配了区域。

2.  `(?<!\.)s3\.?(?:[\w\-\.]+)?\.amazonaws\.com\?\/[\w\-\.]+`

将它们组合在一起

```
[\w\-\.]+\.s3\.?(?:[\w\-\.]+)?\.amazonaws\.com|(?<!\.)s3\.?(?:[\w\-\.]+)?\.amazonaws\.com\?\/[\w\-\.]+
```

正则表达式已准备好用于 S3 存储桶，但我们需要收集 js 文件以在 js 文件中搜索 S3 存储桶。所以我们需要编写一个正则表达式来检测 js 路径。

```
(?<=src=["'])[a-zA-Z0-9_\.\-\/:]+\.js
```

这里我们使用了正向前瞻来匹配 js 文件。

让我们编写代码来检测 S3 存储桶。

```
import requests,re
from urllib.parse import unquote
import checkdomains
domains = open("bug-bounty-domains-2.txt","r")
for domain in domains.readlines():
    subdomains = open(domain.rstrip("\n")+"_subdomains.txt","r")
    for subdomain in subdomains.readlines():
        buckets = []
        urls = checkdomains.isdomainlive(subdomain.rstrip("\n"))
        if urls:
            for url in urls:
                print("checking - "+url)
                try:
                    html=requests.get(url=url,timeout=10,verify=False).content
                    try:
                        html=unquote(str(html))
                    except Exception as e:
                        print(e)
                    regjs=r"(?<=src=['"])[a-zA-Z0-9_\.\-\/:]+\.js"
                    regs3=r"[\w\-\.]+\.s3\.?(?:[\w\-\.]+)?\.amazonaws\.com|(?!\.)s3\.?(?:[\w\-\.]+)?\.amazonaws\.com\?/[\w\-\.]+"
                    js=re.findall(regjs,html)
                    s3=re.findall(regs3,html)
                    buckets=buckets+s3
                    if len(js)>0:
                        for i in js:
                            if i.startswith('//'):
                                jsurl=i.replace('//','http://')
                            elif i.startswith('http'):
                                jsurl=i
```

else:
    jsurl=url+'/'+i
    try:
        jsfile=requests.get(jsurl,timeout=10).content
        s3=re.findall(regs3,jsfile)
    except Exception as y:
        pass
    if s3:
        buckets=buckets+s3
except Exception as x:
    pass
for bucket in buckets:
    print(bucket)

这里我们从`urllib`模块导入`unquote`函数，因为HTML内容是URL编码格式，所以我们需要解码。如果不解码，正则表达式将无法匹配。
首先获取一个网页，搜索S3存储桶并收集所有JS文件，然后遍历JS URL，获取JS文件并对每个JS文件应用正则表达式搜索。如果你发现了一个S3存储桶，可以手动测试它。

在测试S3存储桶之前，我们需要配置AWS CLI。

```
pip install aws-cli
aws configure
```

它会要求输入访问密钥和秘密密钥。你需要在亚马逊创建一个账户来获取这些凭证。

配置好AWS CLI后。

我们可以通过以下命令测试S3存储桶。

```
aws s3 ls s3://bucketname
```

检查S3存储桶中是否存在任何敏感文件。

```
aws s3 cp s3://bucketname/secret.txt .
```

如果文件存在，尝试下载该秘密文件。

```
aws s3 mv testfile.txt s3://bucketname/
```

尝试将testfile.txt上传到S3存储桶。

我通过这个问题赚了超过1000美元。

我们也可以自动化这个过程，我们将在本书的下一部分中进行。

##### 结论

本书的第一部分到此结束。我们将在本书的后续部分中学习使用高级Python和优化技术进行漏洞赏金自动化。
阅读本书后，请留下您的评论。我将根据您的评论撰写后续部分。

谢谢！