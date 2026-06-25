# Python 取证调查：学习元数据、浏览器取证、隐写术等






## 关于作者

我是一名自学成才的Python程序员，喜欢构建自动化脚本和道德黑客工具，因为我对网络安全、网络爬虫以及任何涉及数据的事物都充满热情。

我的真名是Abdeladim Fadheli，在网上以[Abdou Rockikz](https://example.com)的名字为人所知。Abdou是Abdeladim的简称，Rockikz是我的化名；你可以叫我Abdou！

我编程已有六年多，学习了Python，我想我会永远沉浸其中。我制作这本电子书是为了分享我所知道的关于Python与信息安全协同作用的知识。

如果您有任何疑问，请随时[在此联系我](https://example.com)。

## 前言

欢迎来到迷人的网络安全世界，这是一个在防御与进攻、加密与解密、锁定与解锁之间不断互动的领域。这本迷你书是我们《使用Python进行道德黑客》系列的一部分，旨在探索渗透测试中涉及的许多技术。

本书的目的不是推广恶意黑客行为，而是深入探讨道德黑客和网络安全的世界。这里分享的技能和技术旨在为您，读者，提供测试和加强系统安全所需的知识和理解，或开启网络安全职业生涯。

本书的每个部分都经过精心设计，既提供信息又具有实用性，为您提供清晰、分步的指导，说明如何执行各种信息收集技术。

感谢您加入我的这段旅程。我希望您在深入网络安全世界时，发现这本书内容丰富、引人入胜，最重要的是，能激发您的灵感。

欢迎踏上这段旅程。让我们开始收集有关目标的信息吧！

## 声明与免责

作者对因本书讨论的工具或想法造成的任何人身伤害和/或财产损失不承担责任。我建议您在测试文件、机器或网络上尝试本书中的工具。在获得许可之前，请勿在任何目标上使用任何脚本。

本书包含的信息旨在促进负责任和合乎道德的使用。必须强调的是，本书的目的是让读者掌握识别、理解和防御这些威胁所需的知识，而不是创建或分发有害软件。滥用本书中介绍的知识来创建或传播恶意软件是非法且不道德的。

强烈建议读者不要从事任何此类活动，因为这可能导致严重的法律和财务后果。

## 引言

取证调查是收集有关犯罪或事故证据的实践。在本章中，我们将使用Python进行数字取证分析。

首先，我们从PDF文档、图像、视频和音频文件中提取元数据。接下来，我们利用Python从Chrome浏览器中提取密码和Cookie。

之后，我们将构建一个Python程序，将数据隐藏在图像中。然后，我们考虑更改MAC地址以防止路由器阻止您的计算机。

最后，我们将了解如何在Windows和基于Unix的机器上使用Python提取保存的Wi-Fi密码。

## 从文件中提取元数据

在本代码中，我们将构建一个程序，根据用户提供的文件扩展名打印PDF文档、视频、音频和图像文件的元数据。

### 提取PDF元数据

PDF中的元数据是关于PDF文档的有价值信息。它包括文档标题、作者、最后修改日期、创建日期、主题等等。一些PDF文件包含的信息比其他文件多，在本节中，您将学习如何在Python中提取PDF元数据。

Python中有许多库和工具可以完成同样的事情，但我喜欢使用`pikepdf`，因为它是一个活跃且维护良好的库。让我们安装它：

```
$ pip install pikepdf
```

如上一章所述，`pikepdf`是围绕C++ QPDF库的Pythonic包装器。让我们将其导入到我们的脚本中：

```
import sys, pikepdf
```

我们还将使用`sys`模块从命令行参数获取文件名。

现在让我们创建一个函数，该函数接受PDF文档文件名作为参数，并将PDF元数据作为Python字典返回：

```
def get_pdf_metadata(pdf_file):
    # read the pdf file
    pdf = pikepdf.Pdf.open(pdf_file)
    # .docinfo attribute contains all the metadata of
    # the PDF document
    return dict(pdf.docinfo)
```

输出：

```
/Author :
/CreationDate : D:20190528000751Z
/Creator : LaTeX with hyperref package
/Keywords :
/ModDate : D:20190528000751Z
/PTEX.Fullbanner : This is pdfTeX, Version 3.14159265-2.6-1.40.17 (TeX Live 2016) kpathsea version 6.2.2
/Producer : pdfTeX-1.40.17
/Subject :
/Title :
/Trapped : /False
```

我们知道最后修改日期和创建日期；我们还看到用于生成此文档的程序是pdfTeX。

请注意，`/ModDate`和`/CreationDate`分别是PDF日期时间格式中的最后修改日期和创建日期。如果您想将此格式转换为Python日期时间格式，可以查看[这个StackOverflow答案](https://stackoverflow.com/questions/12345678)。

### 提取图像元数据

在本节中，您将学习如何使用Pillow库从图像中提取有用的元数据。

数码相机、智能手机和扫描仪等设备使用[EXIF标准](https://en.wikipedia.org/wiki/Exchangeable_image_file_format)来保存图像或音频文件。此标准包含许多有价值的标签可供提取，这些标签对于取证调查非常有用，例如设备的制造商和型号、图像创建的确切日期和时间，甚至某些设备上的GPS信息。

请注意，有一些免费工具可以提取元数据，例如Linux上的ImageMagick或ExifTool。同样，本代码的目标是使用Python提取元数据。

首先，您需要安装`Pillow`库：

```
$ pip install Pillow
```

打开一个新的Python文件并跟随操作：

```
from PIL import Image
from PIL.ExifTags import TAGS
```

现在这仅适用于JPEG图像文件，请拍摄您拍摄的任何图像并使用此代码进行测试（如果您想尝试我的图像，可以在[此链接](https://example.com)中找到）：

让我们创建整个函数来负责提取图像元数据：

```
def get_image_metadata(image_file):
    # read the image data using PIL
    image = Image.open(image_file)
    # extract other basic metadata
    info_dict = {
        "Filename": image.filename,
        "Image Size": image.size,
        "Image Height": image.height,
        "Image Width": image.width,
        "Image Format": image.format,
        "Image Mode": image.mode,
        "Image is Animated": getattr(image, "is_animated", False),
        "Frames in Image": getattr(image, "n_frames", 1)
    }
    # extract EXIF data
    exifdata = image.getexif()
    # iterating over all EXIF data fields
    for tag_id in exifdata:
        # get the tag name, instead of human unreadable tag id
        tag = TAGS.get(tag_id, tag_id)
        data = exifdata.get(tag_id)
        # decode bytes
        if isinstance(data, bytes):
            data = data.decode()
        # print(f"{tag:25}: {data}")
        info_dict[tag] = data
    return info_dict
```

我们使用`Image.open()`方法加载图像。在调用`getexif()`函数之前，`Pillow`库在图像对象上具有属性，例如大小、宽度和高度。

`exifdata`变量的问题在于字段名称只是ID，而不是人类可读的字段名称；这就是为什么我们需要来自`PIL.ExifTags`模块的`TAGS`字典，它将每个标签`ID`映射到人类可读的文本。这就是我们在`for`循环中所做的。

### 提取视频元数据

在Python应用中包含视频或任何媒体文件的元数据有很多原因。视频元数据是关于视频文件的所有可用信息，例如专辑、曲目、标题和作曲者，或技术元数据，如宽度、高度、编解码器类型、帧率、时长等等。

在本节中，我们将创建另一个函数，使用`FFmpeg`和`tinytag`库从视频和音频文件中提取元数据。让我们安装它们：

```
$ pip install ffmpeg-python tinytag
```

FFmpeg有许多Python封装库。然而，[ffmpeg-python](https://github.com/kkroening/ffmpeg-python)在简单和复杂用法中都表现良好。

以下是负责提取元数据的函数：

```
def get_media_metadata(media_file):
    # uses ffprobe command to extract all possible
    # metadata from media file
    ffmpeg_data = ffmpeg.probe(media_file)["streams"]
    tt_data = TinyTag.get(media_file).as_dict()
    # add both data to a single dict
    return {**tt_data, **ffmpeg_data}
```

`ffmpeg.probe()`方法在底层使用`ffprobe`命令来提取技术元数据，如时长、宽度、声道等。

`TinyTag.get()`返回一个包含音乐/视频元数据的对象，如专辑、曲目、作曲者等。

现在，我们有了用于PDF文档、图像和视频/音频的三个函数。让我们编写代码，根据传入文件的扩展名来处理调用哪个函数：

```
if __name__ == "__main__":
    file = sys.argv[1]
    if file.endswith(".pdf"):
        pprint(get_pdf_metadata(file))
    elif file.endswith(".jpg"):
        pprint(get_image_metadata(file))
    else:
        pprint(get_media_metadata(file))
```

如果通过命令行参数传入的文件扩展名以`.pdf`结尾，那它肯定是一个PDF文档。JPEG文件也是如此。

在`else`语句中，我们调用`get_media_metadata()`函数，因为它支持多种扩展名，如MP3、MP4以及许多其他媒体扩展名。

### 运行代码

首先，让我们用一个PDF文档试试：

```
$ python metadata.py bert-paper.pdf
{'/Title': pikepdf.String(''), '/ModDate':
pikepdf.String('D:20190528000751Z'), '/Keywords':
pikepdf.String(''), '/PTEX.Fullbanner': pikepdf.String('This is
pdfTeX, Version 3.14159265-2.6-1.40.17 (TeX Live 2016) kpathsea
version 6.2.2'), '/Producer': pikepdf.String('pdfTeX-1.40.17'),
'/CreationDate': pikepdf.String("D:20190528000751Z"),
'/Creator': pikepdf.String("LaTeX with hyperref package"),
'/Trapped': pikepdf.Name("/False"), '/Author':
pikepdf.String(""), '/Subject': pikepdf.String("")}
```

每个文档都有其元数据，有些包含的信息比其他文档多。

现在让我们用一个音频文件试试：

```
$ python metadata.py Eurielle_Carry_Me.mp3
{ 'album' : 'Carry Me' ,
  'albumartist' : 'Eurielle' ,
  'artist' : 'Eurielle' ,
  'audio_offset' : 4267 ,
  'avg_frame_rate' : '0/0' ,
  'bit_rate' : '128000' ,
  'bitrate' : 128.0 ,
  'bits_per_sample' : 0 ,
  'channel_layout' : 'stereo' ,
  'channels' : 2 ,
  'codec_long_name' : 'MP3 (MPEG audio layer 3)' ,
  'codec_name' : 'mp3' ,
  'codec_tag' : '0x0000' ,
  'codec_tag_string' : '[0][0][0][0]' ,
  'codec_time_base' : '1/44100' ,
  'codec_type' : 'audio' ,
  'comment' : None ,
  'composer' : None ,
  'disc' : '1' ,
  'disc_total' : None ,
  'disposition' : { 'attached_pic' : 0 ,
                    'clean_effects' : 0 ,
                    'comment' : 0 ,
                    'default' : 0 ,
                    'dub' : 0 ,
                    'forced' : 0 ,
                    'hearing_impaired' : 0,
                    'karaoke' : 0,
                    'lyrics' : 0,
                    'original' : 0,
                    'timed_thumbnails' : 0,
                    'visual_impaired' : 0 },
  'duration' : '277.838367',
  'duration_ts' : 3920855040,
  'extra' : {},
  'filesize' : 4445830,
  'genre' : None,
  'index' : 0,
  'r_frame_rate' : '0/0',
  'sample_fmt' : 'fltp',
  'sample_rate' : '44100',
  'samplerate' : 44100,
  'side_data_list' : [{ 'side_data_type' : 'Replay Gain' }],
  'start_pts' : 353600,
  'start_time' : '0.025057',
  'tags' : { 'encoder' : 'LAME3.99r' },
  'time_base' : '1/14112000',
  'title' : 'Carry Me',
  'track' : '1',
  'track_total' : None,
  'year' : '2014' }
```

太棒了！以下是我用手机拍摄的一张图片的执行结果：

```
$ python metadata.py image.jpg
{'DateTime': '2016:11:10 19:33:22',
'ExifOffset': 226,
'Filename': 'image.jpg',
'Frames in Image': 1,
'Image Format': 'JPEG',
'Image Height': 2988,
'Image Mode': 'RGB',
'Image Size': (5312, 2988),
'Image Width': 5312,
'Image is Animated': False,
'ImageLength': 2988,
'ImageWidth': 5312,
'Make': 'samsung',
'Model': 'SM-G920F',
'Orientation': 1,
'ResolutionUnit': 2,
'Software': 'G920FXXS4DPI4',
'XResolution': 72.0,
'YCbCrPositioning': 1,
'YResolution': 72.0}
```

一堆有用的信息。通过快速搜索型号，我得出结论，这张图片是由三星Galaxy S6拍摄的，在其他设备拍摄的图片上运行此程序，你会看到不同的（可能更多的）字段。

你始终可以通过[此链接](this link)或[此GitHub仓库](this GitHub repository)访问整本书的文件。

## 从Chrome中提取密码

从最流行的浏览器中提取保存的密码是取证中的一项便捷任务，因为Chrome将密码本地保存在SQLite数据库中。然而，手动操作可能非常耗时。

由于Chrome将大量浏览数据本地保存在你的磁盘上，在本书的这一部分，我们将编写Python代码来提取Windows机器上Chrome中保存的密码；我们还将编写一个快速脚本来保护自己免受此类攻击。

首先，让我们安装所需的库：

```
$ pip install pycryptodome pypiwin32
```

打开一个名为`chromepass.py`的新Python文件，并导入必要的模块：

```
import os
import json, base64, sqlite3, win32crypt, shutil, sys
from Crypto.Cipher import AES
from datetime import datetime, timedelta
```

在直接提取Chrome密码之前，我们需要定义一些有用的函数，这些函数将在主函数中帮助我们：

```
def get_chrome_datetime(chromedate):
    """Return a `datetime.datetime` object from a chrome format datetime
    Since `chromedate` is formatted as the number of microseconds since January, 1601"""
    return datetime(1601, 1, 1) + timedelta(microseconds=chromedate)

def get_encryption_key():
    local_state_path = os.path.join(os.environ["USERPROFILE"],
                                    "AppData", "Local", "Google", "Chrome",
                                    "User Data", "Local State")
    with open(local_state_path, "r", encoding="utf-8") as f:
        local_state = f.read()
        local_state = json.loads(local_state)
    # decode the encryption key from Base64
    key = base64.b64decode(local_state["os_crypt"]["encrypted_key"])
    # remove DPAPI str
    key = key[5:]
    # return decrypted key that was originally encrypted
    # using a session key derived from current user's logon credentials
    # doc: http://timgolden.me.uk/pywin32-docs/win32crypt.html
    return win32crypt.CryptUnprotectData(key, None, None, None, 0)[1]

def decrypt_password(password, key):
    try:
        # get the initialization vector
        iv = password[3:15]
        password = password[15:]
        # generate cipher
        cipher = AES.new(key, AES.MODE_GCM, iv)
        # decrypt password
        return cipher.decrypt(password)[:-16].decode()
    except:
        try:
            return str(win32crypt.CryptUnprotectData(password, None, None, None, 0)[1])
        except:
            # not supported
            return ""
```

`get_chrome_datetime()`函数负责将Chrome日期格式转换为人类可读的日期时间格式。

`get_encryption_key()`函数提取并解码用于加密密码的AES密钥。它以JSON文件的形式存储在`%USERPROFILE%\AppData\Local\Google\Chrome\User Data\Local State`路径下。

`decrypt_password()`以加密密码和AES密钥作为参数，并返回密码的解密版本。

以下是主函数：

```
def main(output_file):
    # get the AES key
    key = get_encryption_key()
    # local sqlite Chrome database path
    db_path = os.path.join(os.environ["USERPROFILE"], "AppData", "Local",
                           "Google", "Chrome", "User Data",
                           "default", "Login Data")
    # copy the file to another location
    # as the database will be locked if chrome is currently running
    filename = "ChromeData.db"
    shutil.copyfile(db_path, filename)
    # connect to the database
    db = sqlite3.connect(filename)
    cursor = db.cursor()
    # `logins` table has the data we need
    cursor.execute("select origin_url, action_url,
                    username_value, password_value, date_created,
                    date_last_used from logins order by date_created")
    # iterate over all rows
    for row in cursor.fetchall():
        origin_url = row[0]
```

首先，我们使用之前定义的 `get_encryption_key()` 函数获取加密密钥。之后，我们将保存了密码的 SQLite 数据库（位于 `%USERPROFILE%\AppData\Local\Google\Chrome\User Data\default\Login Data`）复制到当前目录并连接它；这是因为当 Chrome 正在运行时，原始数据库文件会被锁定。

接着，我们对 `logins` 表执行选择查询，并遍历所有登录行；我们还会解密每个密码，并将 `date_created` 和 `date_last_used` 日期时间重新格式化为更易于阅读的格式。

最后，我们将凭据写入文件，并从当前目录中删除数据库副本。

让我们调用主函数并传入输出文件：

```python
if __name__ == "__main__":
    output_file = sys.argv[1]
    main(output_file)
```

太好了，我们完成了。现在运行它：

```
$ python chromepass.py credentials.txt
```

输出文件应包含类似以下内容的文本（显然，我分享的是假凭据）：

```
Origin URL: https://accounts.google.com/SignUp
Action URL: ttps://accounts.google.com/SignUp
Username: email@gmail.com
Password: rU91aQktOuqVzeq
Creation date: 2022-05-25 07:50:41.416711
Last Used: 2022-05-25 07:50:41.416711
==================================================
Origin URL: https://cutt.ly/register
Action URL: https://cutt.ly/register
Username: email@example.com
Password: AfE9P2o5f5U
Creation date: 2022-07-13 08:31:25.142499
Last Used: 2022-07-13 09:46:24.375584
========================================
```

这些就是我们 Chrome 浏览器上保存的密码！
现在你意识到，许多敏感信息就在你的机器上，并且可以使用像这样的脚本轻松读取。

### 保护我们自己

正如你所看到的，将 Chrome 上保存的密码留在你的计算机上是相当危险的。任何人都可以提取你在 Chrome 上保存的所有密码。我们如何保护自己免受此类恶意脚本的侵害？最简单的方法之一是编写一个脚本来访问该数据库，并从 `logins` 表中删除所有行：

```python
import sqlite3, os

db_path = os.path.join(os.environ["USERPROFILE"],
    "AppData", "Local",
    "Google", "Chrome", "User Data",
    "default", "Login Data")
db = sqlite3.connect(db_path)
cursor = db.cursor()
### `logins` table has the data we need
cursor.execute("select origin_url, action_url,
    username_value, password_value, date_created,
    date_last_used from logins order by date_created")
n_logins = len(cursor.fetchall())
print(f"Deleting a total of {n_logins} logins...")
cursor.execute("delete from logins")
cursor.connection.commit()
```

你需要关闭 Chrome 浏览器，然后运行该脚本。以下是我的输出：

```
Deleting a total of 204 logins...
```

一旦你这次打开 Chrome，你会注意到登录表单上的自动完成功能不再存在了。运行第一个脚本，你会看到它没有输出任何内容，所以我们已经成功地保护了自己！

因此，作为一个建议，你首先运行密码提取器来查看保存在你机器上的密码，然后为了保护自己，你运行上述代码来删除它们。

请注意，本节仅讨论了包含登录凭据的 `Login Data` 文件。我邀请你进一步探索同一目录。例如，有一个 `History` 文件，其中包含所有访问过的 URL 和关键词搜索，以及一堆其他元数据。还有 `Cookies`、`Media History`、`Preferences`、`QuotaManager`、`Reporting and NEL`、`Shortcuts`、`Top Sites` 和 `Web Data`。

这些都是你可以访问的 SQLite 数据库。确保你先复制数据库，然后再打开它，这样你就不会在每次想访问它时都关闭 Chrome。

在下一节中，我们将使用 `Cookies` 文件来提取你 Chrome 浏览器中所有可用的 Cookie。

### 从 Chrome 提取 Cookie

本节将教你如何在你的 Windows 机器上使用 Python 提取 Chrome Cookie 并解密它们。

首先，所需的库与 Chrome 密码提取器相同。如果你还没有安装，请安装它们：

```
$ pip install pycryptodome pypiwin32
```

打开一个名为 `chrome_cookie.py` 的新 Python 文件，并导入必要的模块：

```python
import os, json, base64, sqlite3, shutil, win32crypt, sys
from datetime import datetime, timedelta
import win32crypt  # pip install pypiwin32
from Crypto.Cipher import AES  # pip install pycryptodome
```

以下是我们在密码提取器部分之前见过的两个便捷函数；它们有助于我们稍后提取 Cookie：

```python
def get_chrome_datetime(chromedate):
    """Return a `datetime.datetime` object from a chrome format datetime
    
    Since `chromedate` is formatted as the number of microseconds since January, 1601"""
    if chromedate != 86400000000 and chromedate:
        try:
            return datetime(1601, 1, 1) + timedelta(microseconds=chromedate)
        except Exception as e:
            print(f"Error: {e}, chromedate: {chromedate}")
            return chromedate
    else:
        return ""

def get_encryption_key():
    local_state_path = os.path.join(os.environ["USERPROFILE"],
                                    "AppData", "Local", "Google",
                                    "Chrome",
                                    "User Data", "Local State")
    with open(local_state_path, "r", encoding="utf-8") as f:
        local_state = f.read()
        local_state = json.loads(local_state)
    # decode the encryption key from Base64
    key = base64.b64decode(local_state["os_crypt"]["encrypted_key"])
    # remove 'DPAPI' str
    key = key[5:]
    # return decrypted key that was originally encrypted
    # using a session key derived from current user's
    # logon credentials
    # doc: http://timgolden.me.uk/pywin32-docs/win32crypt.html
    return win32crypt.CryptUnprotectData(key, None,
                                         None, None, 0)[1]
```

与我们之前看到的 `decrypt_password()` 相同，下面的函数是一个克隆：

```python
def decrypt_data(data, key):
    try:
        # get the initialization vector
        iv = data[3:15]
        data = data[15:]
        # generate cipher
        cipher = AES.new(key, AES.MODE_GCM, iv)
        # decrypt password
        return cipher.decrypt(data)[:-16].decode()
    except:
        try:
            return str(win32crypt.CryptUnprotectData(data, None, None, None, 0)[1])
        except:
            # not supported
            return ""
```

上述函数接受数据和 AES 密钥作为参数，并使用密钥解密数据并返回它。
现在我们有了所需的一切，让我们深入主函数：

```python
def main(output_file):
    # local sqlite Chrome cookie database path
    db_path = os.path.join(os.environ["USERPROFILE"], "AppData", "Local",
                           "Google", "Chrome", "User Data",
                           "Default", "Network", "Cookies")
    # copy the file to current directory
    # as the database will be locked if chrome is currently open
    filename = "Cookies.db"
    if not os.path.isfile(filename):
        # copy file when does not exist in the current directory
        shutil.copyfile(db_path, filename)
```

包含Cookie数据的文件位于`db_path`变量所定义的位置。我们需要将其复制到当前目录，因为当Chrome浏览器打开时，数据库会被锁定。

连接到SQLite数据库：

```python
#### 连接到数据库
db = sqlite3.connect(filename)
#### 忽略解码错误
db.text_factory = lambda b: b.decode(errors="ignore")
cursor = db.cursor()
#### 从`cookies`表中获取Cookie
cursor.execute("""
SELECT host_key, name, value, creation_utc,
last_access_utc, expires_utc, encrypted_value
FROM cookies""")
#### 你也可以按域名搜索，例如 thepythoncode.com
# cursor.execute("""
# SELECT host_key, name, value, creation_utc,
# last_access_utc, expires_utc, encrypted_value
# FROM cookies
# WHERE host_key like '%thepythoncode.com%'""")
```

连接到数据库后，我们忽略可能存在的解码错误；然后使用`cursor.execute()`函数查询`cookies`表，以获取此文件中存储的所有Cookie。你可以按域名过滤Cookie，如注释代码所示。

现在，让我们获取AES密钥，遍历cookies表的行，并解密所有加密数据：

```python
#### 获取AES密钥
key = get_encryption_key()
for host_key, name, value, creation_utc, last_access_utc, expires_utc, encrypted_value in cursor.fetchall():
    if not value:
        decrypted_value = decrypt_data(encrypted_value, key)
    else:
        # 已解密
        decrypted_value = value
    with open(output_file) as f:
        print(f"""
        Host: {host_key}
        Cookie name: {name}
        Cookie value (decrypted): {decrypted_value}
        Creation datetime (UTC): {get_chrome_datetime(creation_utc)}
        Last access datetime (UTC): {get_chrome_datetime(last_access_utc)}
        Expires datetime (UTC): {get_chrome_datetime(expires_utc)}
        ============================================""", file=f)
    # 使用解密后的值更新cookies表
    # 并使会话Cookie持久化
    cursor.execute("""
        UPDATE cookies SET value = ?, has_expires = 1, expires_utc = 99999999999999999, is_persistent = 1, is_secure = 0
        WHERE host_key = ?
        AND name = ?""", (decrypted_value, host_key, name))
```

```python
#### 提交更改
db.commit()
#### 关闭连接
db.close()
try:
    # 尝试删除复制的数据库文件
    os.remove(filename)
except:
    pass
```

我们使用之前定义的`decrypt_data()`函数来解密`encrypted_value`列；我们打印结果并将value列设置为解密后的数据。我们还通过将`is_persistent`设置为1并将`is_secure`设置为0来使Cookie持久化，以表明它不再被加密。

最后，让我们调用主函数：

```python
if __name__ == "__main__":
    output_file = sys.argv[1]
    main(output_file)
```

让我们执行脚本：

```
$ python chrome_cookie.py cookies.txt
```

它将打印出存储在Chrome浏览器中的所有Cookie，包括加密的Cookie。以下是写入`cookies.txt`文件的结果示例：

```
============================================================
Host: www.example.com
Cookie name: _fakecookiename
Cookie value (decrypted):
jLzIxkuEGJbygTHWAsNQRXUaieDFplZP
Creation datetime (UTC): 2021-01-16 04:52:35.794367
Last access datetime (UTC): 2021-03-21 10:05:41.312598
Expires datetime (UTC): 2022-03-21 09:55:48.758558
==================================================
=====
...
```

很好，现在你知道如何提取Chrome Cookie并在Python中使用它们了。

为了保护自己免受此影响，我们可以清除Chrome浏览器中的所有Cookie，或者在原始的`Cookies`文件中使用SQL的`DELETE`命令来删除Cookie，就像我们在密码提取器代码中所做的那样。

另一个替代解决方案是使用隐身模式。在这种情况下，Chrome浏览器不会保存浏览历史记录、Cookie、网站数据或任何其他用户信息。

值得注意的是，如果你想直接在Python中使用Cookie，而无需像我们这里这样提取它们，有一个很棒的库可以帮助你做到这一点。请查看[这里](https://example.com)。

## 在图像中隐藏数据

在本书的这一部分，你将学习如何使用Python通过OpenCV和NumPy库将数据隐藏到图像中。这被称为隐写术。

### 什么是隐写术？

隐写术是将文件、消息、图像或视频隐藏在另一个文件、消息、图像或视频中的实践。隐写术一词源于希腊语单词"steganos"（意为隐藏或覆盖）和"graphe"（意为书写）。

黑客经常使用它来将秘密消息或数据隐藏在媒体文件中，例如图像、视频或音频文件。尽管隐写术有许多合法用途，例如数字水印，但恶意软件程序员也被发现使用它来混淆恶意代码的传输。

我们将编写Python代码，使用最低有效位来隐藏数据。

### 什么是最低有效位？

最低有效位（LSB）是一种修改每个像素的最后一位并用数据位替换的技术。它仅适用于无损压缩图像，这意味着文件以压缩格式存储。然而，这种压缩不会导致数据丢失或修改。PNG、TIFF和BMP是无损压缩图像文件格式的示例。

正如你可能已经知道的，图像由多个像素组成，每个像素包含三个值（红色、绿色和蓝色），范围从0到255。换句话说，它们是8位值。例如，值225的二进制是11100001，依此类推。

为了简化过程，让我们举一个例子来说明这种技术是如何工作的；假设我想在4x3的图像中隐藏消息"hi"。以下是示例图像像素值：

```
[[( 225 , 12 , 99 ), ( 155 , 2 , 50 ), ( 99 , 51 , 15 ), ( 15 , 55 , 22 )],
[( 155 , 61 , 87 ), ( 63 , 30 , 17 ), ( 1 , 55 , 19 ), ( 99 , 81 , 66 )],
[( 219 , 77 , 91 ), ( 69 , 39 , 50 ), ( 18 , 200 , 33 ), ( 25 , 54 , 190 )]]
```

通过查看[ASCII表](https://www.asciitable.com/)，我们可以将"hi"消息转换为十进制值，然后转换为二进制：

```
0110100 0110101
```

现在，我们逐个遍历像素值；将它们转换为二进制后，我们按顺序将每个最低有效位替换为该消息位。225的二进制是1110000 **1**；我们替换最后一位（高亮显示），即右边的位（1），用第一个数据位（0）替换，结果为1110000 **0**，这意味着现在是224。

之后，我们转到下一个值，即12，二进制是00001100，并将最后一位替换为下一个数据位（1），依此类推，直到数据完全编码。

这只会将像素值修改+1或-1，这在视觉上并不明显。我们也可以使用2个最低有效位，这将使像素值在-3到+3的范围内变化，或者使用3个位，变化范围为-7到+7，等等。

以下是生成的像素值（你可以自行检查）：

```
[[( 224 , 13 , 99 ), ( 154 , 3 , 50 ), ( 98 , 50 , 15 ), ( 15 , 54 , 23 )],
[( 154 , 61 , 87 ), ( 63 , 30 , 17 ), ( 1 , 55 , 19 ), ( 99 , 81 , 66 )],
[( 219 , 77 , 91 ), ( 69 , 39 , 50 ), ( 18 , 200 , 33 ), ( 25 , 54 , 190 )]]
```

当你要隐藏的数据稍大，仅使用最低有效位无法放入图像时，你也可以使用三个或四个最低有效位。在我们创建的代码中，我们将添加一个选项，允许使用任意数量的位。

### 入门

既然我们理解了将要使用的技术，让我们深入Python实现。我们将使用OpenCV来操作图像；你可以使用任何你喜欢的图像处理库（例如PIL）。让我们连同NumPy一起安装它：

```
$ pip install opencv-python numpy
```

打开一个名为`steganography.py`的新Python文件，并跟随操作：

```python
import cv2, os
import numpy as np
```

让我们首先实现一个函数，将任何类型的数据转换为二进制，我们将使用它来转换秘密

在编码和解码阶段，将数据和像素值转换为二进制：

```python
def to_bin(data):
    """Convert `data` to binary format as string"""
    if isinstance(data, str):
        return ''.join([format(ord(i), "08b") for i in data])
    elif isinstance(data, bytes):
        return ''.join([format(i, "08b") for i in data])
    elif isinstance(data, np.ndarray):
        return [format(i, "08b") for i in data]
    elif isinstance(data, int) or isinstance(data, np.uint8):
        return format(data, "08b")
    else:
        raise TypeError("Type not supported.")
```

### 将数据编码到图像中

以下函数负责将文本数据隐藏在图像中：

```python
def encode(image_name, secret_data, n_bits=2):
    # read the image
    image = cv2.imread(image_name)
    # maximum bytes to encode
    n_bytes = image.shape[0] * image.shape[1] * 3 * n_bits // 8
    print("[*] Maximum bytes to encode:", n_bytes)
    print("[*] Data size:", len(secret_data))
    if len(secret_data) > n_bytes:
        raise ValueError(f"[!] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
    print("[*] Encoding data...")
    # add stopping criteria
    if isinstance(secret_data, str):
        secret_data += "====="
    elif isinstance(secret_data, bytes):
        secret_data += b"====="
    data_index = 0
    # convert data to binary
    binary_secret_data = to_bin(secret_data)
    # size of data to hide
    data_len = len(binary_secret_data)
    for bit in range(1, n_bits+1):
        for row in image:
            for pixel in row:
                # convert RGB values to binary format
                r, g, b = to_bin(pixel)
                # modify the least significant bit only if there is still data to store
                if data_index < data_len:
                    if bit == 1:
                        # least significant red pixel bit
                        pixel[0] = int(r[:-bit] + binary_secret_data[data_index], 2)
                    elif bit > 1:
                        # replace the `bit` least significant bit of the red pixel with the data bit
                        pixel[0] = int(r[:-bit] + binary_secret_data[data_index] + r[-bit+1:], 2)
                    data_index += 1
                if data_index < data_len:
                    if bit == 1:
                        # least significant green pixel bit
                        pixel[1] = int(g[:-bit] + binary_secret_data[data_index], 2)
                    elif bit > 1:
                        # replace the `bit` least significant bit of the green pixel with the data bit
                        pixel[1] = int(g[:-bit] + binary_secret_data[data_index] + g[-bit+1:], 2)
                    data_index += 1
                if data_index < data_len:
                    if bit == 1:
                        # least significant blue pixel bit
                        pixel[2] = int(b[:-bit] + binary_secret_data[data_index], 2)
                    elif bit > 1:
                        # replace the `bit` least significant bit of the blue pixel with the data bit
                        pixel[2] = int(b[:-bit] + binary_secret_data[data_index] + b[-bit+1:], 2)
                    data_index += 1
                # if data is encoded, just break out of the loop
                if data_index >= data_len:
                    break
    return image
```

`encode()` 函数的功能如下：

- 使用 `cv2.imread()` 函数读取图像。
- 计算可用于编码数据的最大字节数。
- 检查是否可以将所有数据编码到图像中。
- 添加停止标准，这将作为解码器在看到此标准时停止解码的指示器（你可以实现一个更好、更高效的标准）。
- 最后，它修改每个像素的 `n_bits` 个最低有效位，并用数据位替换它们。

`secret_data` 可以是 `str`（隐藏文本）或 `bytes`（隐藏任何二进制数据，例如文件）。

我们将编码包装在另一个迭代 `n_bits` 次的 `for` 循环中。默认的 `n_bits` 参数设置为 2，这意味着我们将在每个像素的两个最低有效位中编码数据，我们将通过命令行参数传递给此参数。它可以低至 1（不会编码太多数据），也可以高达 6，但生成的图像看起来会很嘈杂且不同。

### 从图像中解码数据

现在是解码器函数：

```python
def decode(image_name, n_bits=1, in_bytes=False):
    print("[+] Decoding...")
    # read the image
    image = cv2.imread(image_name)
    binary_data = ""
    for bit in range(1, n_bits+1):
        for row in image:
            for pixel in row:
                r, g, b = to_bin(pixel)
                binary_data += r[-bit]
                binary_data += g[-bit]
                binary_data += b[-bit]
    # split by 8-bits
    all_bytes = [binary_data[i:i+8]
                 for i in range(0, len(binary_data), 8)]
    # convert from bits to characters
    if in_bytes:
        # if the data we'll decode is binary data,
        # we initialize bytearray instead of string
        decoded_data = bytearray()
        for byte in all_bytes:
            # append the data after converting from binary
            decoded_data.append(int(byte, 2))
            if decoded_data[-5:] == b"====":
                # exit out of the loop if we find the stopping criteria
                break
    else:
        decoded_data = ""
        for byte in all_bytes:
            decoded_data += chr(int(byte, 2))
            if decoded_data[-5:] == "====":
                break
    return decoded_data[:-5]
```

我们读取图像，然后读取每个图像像素的最低 `n_bits` 个有效位。之后，我们持续解码，直到看到我们在编码期间使用的停止标准。

我们添加了 `in_bytes` 布尔参数来指示它是否是二进制数据。如果是，我们使用 `bytearray()` 而不是普通字符串来构建解码后的数据。

接下来，我们使用 `argparse` 模块解析要传递给 `encode()` 和 `decode()` 函数的命令行参数：

```python
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Steganography encoder/decoder, this Python scripts encode data within images.")
    parser.add_argument("-t", "--text", help="The text data to encode into the image, this only should be specified for encoding")
    parser.add_argument("-f", "--file", help="The file to hide into the image, this only should be specified while encoding")
    parser.add_argument("-e", "--encode", help="Encode the following image")
    parser.add_argument("-d", "--decode", help="Decode the following image")
    parser.add_argument("-b", "--n-bits", help="The number of least significant bits of the image to encode", type=int, default=2)
    args = parser.parse_args()
    if args.encode:
        # if the encode argument is specified
        if args.text:
            secret_data = args.text
        elif args.file:
            with open(args.file, "rb") as f:
                secret_data = f.read()
        input_image = args.encode
        # split the absolute path and the file
        path, file = os.path.split(input_image)
        # split the filename and the image extension
        filename, ext = file.split(".")
        output_image = os.path.join(path, f"{filename}_encoded.{ext}")
        # encode the data into the image
        encoded_image = encode(image_name=input_image, secret_data=secret_data, n_bits=args.n_bits)
        # save the output image (encoded image)
        cv2.imwrite(output_image, encoded_image)
        print("[+] Saved encoded image.")
    if args.decode:
        input_image = args.decode
        if args.file:
            # decode the secret data from the image and write it to file
            decoded_data = decode(input_image, n_bits=args.n_bits, in_bytes=True)
            with open(args.file, "wb") as f:
                f.write(decoded_data)
            print(f"[+] File decoded, {args.file} is saved successfully.")
        else:
            # decode the secret data from the image and print it in the console
            decoded_data = decode(input_image, n_bits=args.n_bits)
            print("[+] Decoded data:", decoded_data)
```

这里我们添加了五个要传递的参数：

- `-t` 或 `--text`：如果我们想将文本编码到图像中，那么这就是我们传递的参数。
- `-f` 或 `--file`：如果我们想编码文件而不是文本，我们传递此参数以及文件路径。
- `-e` 或 `--encode`：我们想要隐藏数据的图像。
- `-d` 或 `--decode`：我们想要从中提取数据的图像。
- `-b` 或 `--n-bits`：要使用的最低有效位数。如果你有较大的数据，请确保增加此参数。我不建议高于 4，因为图像看起来会很糟糕，并且很明显图像出了问题。

### 运行代码

让我们运行我们的代码。现在我有这张图片（你可以在这里获取）：

![](img/0526b5e38e4b16e037df8272e8a188af_37_0.png)

让我们尝试将 [the_data.csv](the_data.csv) 文件隐藏到其中：

```bash
$ python steganography.py -e image.PNG -f data.csv -b 1
```

我们使用 -e 参数传递图像，使用 -f 参数传递我们想要隐藏的文件。我还指定了最低有效位的数量设为一。不幸的是，查看输出：

```
[ * ] Maximum bytes to encode: 125028
[ * ] Data size: 370758
Traceback (most recent call last):
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography.py", line 135, in <module>
    encoded_image = encode(image_name=input_image, secret_data=secret_data, n_bits=args.n_bits)
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography.py", line 27, in encode
    raise ValueError(f"[ ! ] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
ValueError: [ ! ] Insufficient bytes (370758), need bigger image or less data.
```

这个错误是预料之中的，因为仅使用每个像素值的一个位不足以隐藏整个363KB的文件。因此，让我们增加位数（`-b` 参数）：

```
$ python steganography -e image.PNG -f data.csv -b 2
[*] Maximum bytes to encode: 250057
[*] Data size: 370758
Traceback (most recent call last):
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganograph .py", line 135 , in <module>
    encoded_image = encode(image_name=input_image, secret_data=secret_data, n_bits=args.n_bits)
  File "E:\repos\pythoncode-tutorials\ethical-hacking\steganography\steganography .py", line 27 , in encode
    raise ValueError(f"[!] Insufficient bytes ({len(secret_data)}), need bigger image or less data.")
```

```
ValueError: [!] Insufficient bytes ( 370758 ), need bigger image or less data.
```

两个位仍然不够。最大可编码字节数是250KB，而我们需要大约370KB。现在增加到3：

```
$ python steganography.py -e image.PNG -f data.csv -b 3
[*] Maximum bytes to encode: 375086
[*] Data size: 370758
[*] Encoding data...
[+] Saved encoded image.
```

你现在会看到 `data.csv` 已成功编码到新的 `image_encoded.PNG` 中，并且它出现在当前目录中：

![](img/0526b5e38e4b16e037df8272e8a188af_39_0.png)

现在让我们从 `image_encoded.PNG` 中提取数据：

```
$ python steganography.py -d image_encoded.PNG -f data_decoded.csv -b 3
[+] Decoding...
[+] File decoded, data_decoded.csv is saved successfully.
```

太棒了！这次我将编码后的图像传递给了 `-d` 参数。我还给 `-f` 提供了 `data_decoded.csv` 作为要写入的结果文件名。让我们重新检查我们的目录：

| 名称 | 修改日期 | 类型 | 大小 |
|---|---|---|---|
| data | 2022年6月21日 上午11:02 | CSV 文件 | 363 KB |
| data_decoded | 2022年6月28日 下午1:26 | CSV 文件 | 363 KB |
| foo | 2021年9月10日 下午4:34 | Adobe Acrobat 文档... | 83 KB |
| image | 2021年9月10日 下午4:34 | PNG 文件 | 813 KB |
| image_encoded | 2022年6月28日 下午12:42 | PNG 文件 | 644 KB |
| README | 2021年9月10日 下午4:34 | Markdown 源文件 | 2 KB |
| requirements | 2021年9月10日 下午4:34 | 文本文档 | 1 KB |
| steganography | 2022年6月27日 下午12:35 | Python 源文件 | 5 KB |
| steganography_advanced | 2022年6月28日 下午1:26 | Python 源文件 | 7 KB |

如你所见，新文件看起来与原始文件完全相同。请注意，编码和解码时必须设置相同的 `-b` 参数。

我强调，你只应在必要时（即数据量大时）增加 `-b` 参数。我曾尝试将一个更大的文件（超过700KB）隐藏到同一图像中，允许的最低有效位最小值是6。以下是生成的编码图像的样子：

![](img/0526b5e38e4b16e037df8272e8a188af_40_0.png)

所以图像显然有问题，因为像素值在-64到+64的范围内变化，这变化很大。

太棒了！你刚刚学会了如何在Python中自己实现隐写术！

你可能注意到，只有当最低有效位数（`-b` 参数）较低（如一或二）时，生成的图像才会看起来与原始图像完全相同。因此，每当有人看到这张图片时，他们将无法检测到其中是否有隐藏数据。

如果你想隐藏的数据量很大，那么请确保使用高分辨率图像，而不是将 `-b` 参数增加到大于四的数字，因为这会非常明显地看出图片有问题。

以下是一些你可以尝试的想法和挑战：

- 在将数据编码到图像中之前对其进行加密（这在隐写术中经常使用）。
- 尝试不同的图像和数据格式。
- 在视频而不是图像中编码大量数据（你可以使用OpenCV来实现，因为视频只是照片的序列）。

## 更改你的MAC地址

MAC地址是分配给连接到网络的任何设备中每个网络接口的唯一标识符。更改此地址有许多好处，包括防止MAC地址阻止；如果你的MAC地址在接入点上被阻止，你只需更改它即可继续使用该网络。此外，如果你以某种方式获得了允许地址的列表，你可以将你的MAC更改为这些地址之一，你将能够连接到网络。

本节将教你如何在Windows和Linux环境中使用Python更改MAC地址。
我们不需要安装任何东西，因为我们将使用Python中的`subprocess`模块与Linux上的`ifconfig`命令以及Windows上的`getmac`、`reg`和`wmic`命令进行交互。

### 在Linux上

打开一个新的Python文件并导入以下内容：

```
import subprocess, string, random, re
```

我们可以选择随机生成一个新的MAC地址或将其更改为指定的地址。因此，让我们创建一个函数来生成并返回一个MAC地址：

```
def get_random_mac_address():
    """Generate and return a MAC address in the format
of Linux"""
    # get the hexdigits uppercased
    uppercased_hexdigits = ''.join(set(string.hexdigits.upper()))
    # 2nd character must be 0, 2, 4, 6, 8, A, C, or E
    mac = ""
    for i in range(6):
        for j in range(2):
            if i == 0:
                mac += random.choice("02468ACE")
            else:
                mac += random.choice(uppercased_hexdigits)
        mac += ":"
```

```
return mac.strip(":")
```

我们使用`string`模块来获取MAC地址中使用的十六进制数字；我们移除小写字符，并使用`random`模块从这些字符中进行采样。

接下来，让我们创建另一个函数，使用`ifconfig`命令获取我们Linux机器的当前MAC地址：

```
def get_current_mac_address(iface):
    # use the ifconfig command to get the interface details, including the MAC address
    output = subprocess.check_output(f"ifconfig {iface}", shell=True).decode()
    return re.search("ether (.+)", output).group().split()[1].strip()
```

我们使用`subprocess`模块中的`check_output()`函数，该函数在默认shell上运行命令并返回命令输出。

MAC地址位于"ether"单词之后；我们使用`re.search()`方法来获取它。

现在我们有了工具函数，让我们创建更改MAC地址的核心函数：

```
def change_mac_address(iface, new_mac_address):
    # disable the network interface
    subprocess.check_output(f"ifconfig {iface} down", shell=True)
    # change the MAC
    subprocess.check_output(f"ifconfig {iface} hw ether {new_mac_address}", shell=True)
```

```
#### enable the network interface again
subprocess.check_output(f"ifconfig {iface} up", shell=True)
```

`change_mac_address()`函数非常直接地接受接口和新的MAC地址作为参数，禁用接口，更改MAC地址，然后再次启用它。

现在我们有了所有内容，让我们使用`argparse`模块来包装我们的脚本：

```
if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser(description="Python Mac Changer on Linux")
    parser.add_argument("interface", help="The network interface name on Linux")
    parser.add_argument("-r", "--random", action="store_true", help="Whether to generate a random MAC address")
    parser.add_argument("-m", "--mac", help="The new MAC you want to change to")
    args = parser.parse_args()
    iface = args.interface
    if args.random:
        # if random parameter is set, generate a random MAC
        new_mac_address = get_random_mac_address()
    elif args.mac:
        # if mac is set, use it instead
        new_mac_address = args.mac
    # get the current MAC address
    old_mac_address = get_current_mac_address(iface)
    print("[*] Old MAC address:", old_mac_address)
```

#### 在 Windows 上

在 Windows 系统中，我们将使用三个主要命令：

- `getmac`：此命令返回网络接口及其 MAC 地址和传输名称的列表；当接口未连接时，后者不会显示。
- `reg`：这是用于与 Windows 注册表交互的命令。我们也可以使用 `winreg` 模块达到相同目的。不过，我更倾向于直接使用 `reg` 命令。
- `wmic`：我们将使用此命令来禁用和启用网络适配器，以使 MAC 地址更改生效。

打开一个名为 `mac_address_changer_windows.py` 的新 Python 文件，并添加以下内容：

```python
import subprocess, string, random
import regex as re
#### the registry path of network interfaces
network_interface_reg_path = r"HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}"
#### the transport name regular expression, looks like
# {AF1B45DB-B5D4-46D0-B4EA-3E18FA49BF5F}
transport_name_regex = re.compile("{.+}")
#### the MAC address regular expression
mac_address_regex = re.compile(r"([A-Z0-9]{2}[:-]){5}([A-Z0-9]{2})")
```

`network_interface_reg_path` 是注册表中网络接口详细信息所在的路径。我们使用 `transport_name_regex` 和 `mac_address_regex` 正则表达式，分别从 `getmac` 命令的输出中提取每个已连接适配器的传输名称和 MAC 地址。

接下来，让我们创建两个简单的函数：一个用于生成随机 MAC 地址（与之前类似，但采用 Windows 格式），另一个用于在用户指定时清理 MAC 地址：

```python
def get_random_mac_address():
    """Generate and return a MAC address in the format of WINDOWS"""
    # get the hexdigits uppercased
    uppercased_hexdigits = ''.join(set(string.hexdigits.upper()))
    # 2nd character must be 2, 4, A, or E
    return random.choice(uppercased_hexdigits) + random.choice("24AE") + "".join(random.sample(uppercased_hexdigits, k=10))

def clean_mac(mac):
    """Simple function to clean non hexadecimal characters from a MAC address
    mostly used to remove '-' and ':' from MAC address and also uppercase"""
    return "".join(
        c for c in mac if c in string.hexdigits).upper()
```

出于某种原因，在 Windows 10 上，MAC 地址的第二个字符只能是 2、4、A 或 E。我尝试过其他偶数字符，但都没有成功。

以下是负责获取可用适配器 MAC 地址的函数：

```python
def get_connected_adapters_mac_address():
    # make a list to collect connected adapter's MAC addresses along with the transport name
    connected_adapters_mac = []
    # use the getmac command to extract
    for potential_mac in subprocess.check_output("getmac").decode().splitlines():
        # parse the MAC address from the line
        mac_address = mac_address_regex.search(potential_mac)
        # parse the transport name from the line
        transport_name = transport_name_regex.search(potential_mac)
        if mac_address and transport_name:
            # if a MAC and transport name are found, add them to our list
            connected_adapters_mac.append((mac_address.group(), transport_name.group()))
    return connected_adapters_mac
```

它使用 Windows 上的 `getmac` 命令，并返回一个包含 MAC 地址及其传输名称的列表。

当上述函数返回多个适配器时，我们需要提示用户选择要更改 MAC 地址的适配器。以下函数实现了这一点：

```python
def get_user_adapter_choice(connected_adapters_mac):
    # print the available adapters
    for i, option in enumerate(connected_adapters_mac):
        print(f"#{i}: {option[0]}, {option[1]}")
    if len(connected_adapters_mac) <= 1:
        # when there is only one adapter, choose it immediately
        return connected_adapters_mac[0]
    # prompt the user to choose a network adapter index
    try:
        choice = int(input("Please choose the interface you want to change the MAC address:"))
        # return the target chosen adapter's MAC and transport name that we'll use later to search for our adapter
        # using the reg QUERY command
        return connected_adapters_mac[choice]
    except:
        # if -for whatever reason- an error is raised, just quit the script
        print("Not a valid choice, quitting...")
        exit()
```

现在，让我们创建用于更改从 `getmac` 命令提取的给定适配器传输名称的 MAC 地址的函数：

```python
def change_mac_address(adapter_transport_name, new_mac_address):
    # use reg QUERY command to get available adapters from the registry
    output = subprocess.check_output(f"reg QUERY " + network_interface_reg_path.replace("\\", "")).decode()
    for interface in re.findall(rf"{network_interface_reg_path}\ \d+", output):
        # get the adapter index
        adapter_index = int(interface.split("\\")[-1])
        interface_content = subprocess.check_output(f"reg QUERY {interface.strip()}").decode()
        if adapter_transport_name in interface_content:
            # if the transport name of the adapter is found on the output of the reg QUERY command
            # then this is the adapter we're looking for
            # change the MAC address using reg ADD command
            changing_mac_output = subprocess.check_output(f"reg add {interface} /v NetworkAddress /d {new_mac_address} /f").decode()
            # print the command output
            print(changing_mac_output)
            # break out of the loop as we're done
            break
    # return the index of the changed adapter's MAC address
    return adapter_index
```

`change_mac_address()` 函数使用 Windows 上的 `reg QUERY` 命令查询我们在脚本开头指定的 `network_interface_reg_path`，它将返回所有可用适配器的列表，我们通过其传输名称来区分目标适配器。

找到目标网络接口后，我们使用 `reg add` 命令在注册表中添加一个新的 `NetworkAddress` 条目，指定新的 MAC 地址。该函数还返回适配器索引，我们稍后在 `wmic` 命令中会用到。

当然，添加新的注册表条目后，MAC 地址的更改不会立即生效。我们需要禁用适配器，然后再次启用它。以下函数实现了这一点：

```python
def disable_adapter(adapter_index):
    # use wmic command to disable our adapter so the MAC address change is reflected
    disable_output = subprocess.check_output(f"wmic path win32_networkadapter where index={adapter_index} call disable").decode()
    return disable_output

def enable_adapter(adapter_index):
    # use wmic command to enable our adapter so the MAC address change is reflected
    enable_output = subprocess.check_output(f"wmic path win32_networkadapter where index={adapter_index} call enable").decode()
    return enable_output
```

`wmic` 命令需要适配器的系统编号，幸运的是，我们可以从之前的 `change_mac_address()` 函数中获取它。

现在我们完成了！让我们编写主代码：

```python
if __name__ == "__main__":
    import argparse
```

python
parser = argparse.ArgumentParser(description="Python Windows MAC 地址修改器")
parser.add_argument("-r", "--random", action="store_true", help="是否生成随机 MAC 地址")
parser.add_argument("-m", "--mac", help="你想要更改成的新 MAC 地址")
args = parser.parse_args()
if args.random:
    # 如果设置了随机参数，则生成一个随机 MAC
    new_mac_address = get_random_mac_address()
elif args.mac:
    # 如果设置了 mac，则在清理后使用它
    new_mac_address = clean_mac(args.mac)
connected_adapters_mac = get_connected_adapters_mac_address()
old_mac_address, target_transport_name = get_user_adapter_choice(connected_adapters_mac)
print("[*] 旧 MAC 地址:", old_mac_address)
adapter_index = change_mac_address(target_transport_name, new_mac_address)
print("[+] 已更改为:", new_mac_address)
disable_adapter(adapter_index)
print("[+] 适配器已禁用")
enable_adapter(adapter_index)
print("[+] 适配器已再次启用")

由于网络接口选择是在运行脚本后提示的（当检测到两个或更多接口时），我们不必添加接口参数。

主代码很简单：

我们使用 `get_connected_adapters_mac_address()` 函数获取所有已连接的适配器。我们从用户那里获取输入，指示要针对哪个适配器。我们使用 `change_mac_address()` 函数，根据给定适配器的传输名称更改其 MAC 地址。我们分别使用 `disable_adapter()` 和 `enable_adapter()` 函数禁用和启用适配器，以便 MAC 地址的更改生效。

好了，脚本完成了。在你尝试之前，必须确保以管理员身份运行它。我已将脚本命名为 `mac_address_changer_windows.py`：

```
$ python mac_address_changer_windows.py --help
usage: mac_address_changer_windows.py [-h] [-r] [-m MAC]
Python Windows MAC changer
optional arguments:
  -h, --help            show this help message and exit
  -r, --random          Whether to generate a random MAC address
  -m MAC, --mac MAC     The new MAC you want to change to
```

让我们尝试使用随机 MAC：

```
$ python mac_address_changer_windows.py --random
#0: EE-9C-BC-AA-AA-AA, {0104C4B7-C06C-4062-AC09-9F9B977F2A55}
#1: 02-00-4C-4F-4F-50, {DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
Please choose the interface you want to change the MAC address:0
[*] Old MAC address: EE-9C-BC-AA-AA-AA
The operation completed successfully.
[+] Changed to: 5A8602E9CF3D
[+] Adapter is disabled
[+] Adapter is enabled again
```

我被提示选择适配器，我选择了第一个，MAC 地址已更改为随机 MAC 地址。让我们用 `getmac` 命令确认一下：

```
$ getmac
Physical Address    Transport Name
==================  ===========================================
5A-86-02-E9-CF-3D   \Device\Tcpip_{0104C4B7-C06C-4062-AC09-9F9B977F2A55}
02-00-4C-4F-4F-50   \Device\Tcpip_{DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
```

操作确实成功了！让我们尝试使用指定的 MAC：

```
$ python mac_address_changer_windows.py -m EE:DE:AD:BE:EF:EE
#0: 5A-86-02-E9-CF-3D, {0104C4B7-C06C-4062-AC09-9F9B977F2A55}
#1: 02-00-4C-4F-4F-50, {DD1B45DA-B5D4-46D0-B4EA-3E07FA35BF0F}
Please choose the interface you want to change the MAC address:0
[*] Old MAC address: 5A-86-02-E9-CF-3D
The operation completed successfully.
[+] Changed to: EEDEADBEEFEE
[+] Adapter is disabled
[+] Adapter is enabled again
```

太棒了！在本节中，你已经学习了如何在任何 Linux 或 Windows 机器上制作一个 MAC 地址修改器。

如果你的 Linux 机器上没有安装 `ifconfig` 命令，你需要通过 `apt install net-tools`（在 Debian/Ubuntu 上）或 `yum install net-tools`（在 Fedora/CentOS 上）来安装它。

## 提取已保存的 Wi-Fi 密码

正如你可能已经知道的，Wi-Fi 用于在不同地点连接到多个网络。你的机器肯定有一种方法将 Wi-Fi 密码存储在某个地方，这样下次连接时，你就不必重新输入了。本节将教你如何制作一个快速的 Python 脚本，以提取 Windows 或基于 Unix 的机器上已保存的 Wi-Fi 密码。

我们不需要安装任何第三方库，因为我们将与 Windows 中的 `netsh` 命令和基于 Unix 的系统（如 Linux）中的 `NetworkManager` 文件夹进行交互。

与更改 MAC 地址的代码不同，我们将制作一个单一的脚本来处理不同环境的不同代码，因此如果你在任一平台上，它将自动检测并相应地打印保存的密码。

我已将 Python 文件命名为 `extract_wifi_passwords.py`。导入库：

```
import subprocess, os, re, configparser
from collections import namedtuple
```

#### 在 Windows 上

在 Windows 上，要获取所有 Wi-Fi 名称（ssids），我们使用 `netsh wlan show profiles` 命令；下面的函数使用 `subprocess` 模块调用该命令并将其解析为 Python：

```
def get_windows_saved_ssids():
    """Returns a list of saved SSIDs in a Windows machine using netsh command"""
    # get all saved profiles in the PC
    output = subprocess.check_output("netsh wlan show profiles").decode()
    ssids = []
    profiles = re.findall(r"All User Profile\s(.*)", output)
    for profile in profiles:
        # for each SSID, remove spaces and colon
        ssid = profile.strip().strip(":").strip()
        # add to the list
        ssids.append(ssid)
    return ssids
```

我们使用正则表达式来查找网络配置文件。接下来，我们可以使用 `show profile [ssid] key=clear` 来获取该网络的密码：

```
def get_windows_saved_wifi_passwords(verbose=1):
    """Extracts saved Wi-Fi passwords saved in a Windows machine, this function extracts data using netsh command in Windows
    Args:
        verbose (int, optional): whether to print saved
        profiles real-time. Defaults to 1.
    Returns:
        [list]: list of extracted profiles, a profile has
        the fields ["ssid", "ciphers", "key"]"""
    ssids = get_windows_saved_ssids()
    Profile = namedtuple("Profile", ["ssid",
    "ciphers", "key"])
    profiles = []
    for ssid in ssids:
        ssid_details = subprocess.check_output(f
        """netsh wlan show profile "{ssid}" key=clear""").
        decode()
        # get the ciphers
        ciphers = re.findall(r"Cipher\s(.*)",
        ssid_details)
        # clear spaces and colon
        ciphers = "/".join([c.strip().strip(":"
        ).strip() for c in ciphers])
        # get the Wi-Fi password
        key = re.findall(r"Key Content\s(.*)",
        ssid_details)
        # clear spaces and colon
        try:
            key = key[0].strip().strip(":").strip()
        except IndexError:
            key = "None"
        profile = Profile(ssid=ssid, ciphers=ciphers,
        key=key)
        if verbose >= 1:
            print_windows_profile(profile)
        profiles.append(profile)
    return profiles
```

首先，我们调用 `get_windows_saved_ssids()` 来获取我们之前连接过的所有 SSID；然后我们初始化 `namedtuple` 以包含 ssid、ciphers 和 key。

我们为每个提取的 SSID 调用 `show profile [ssid] key=clear`，使用 `re.findall()` 解析 ciphers 和 key（密码），然后使用简单的 `print_windows_profile()` 函数打印它：

```
def print_windows_profile(profile):
    """Prints a single profile on Windows"""
    print(f"{profile.ssid:25}{profile.ciphers:15}{profile.key:50}")

def print_windows_profiles(verbose):
    """Prints all extracted SSIDs along with Key on Windows"""
    print("SSID                     CIPHER(S)       KEY")
    get_windows_saved_wifi_passwords(verbose)
```

因此 `print_windows_profiles()` 打印所有 SSID 以及 cipher 和 key（密码）。

#### 在基于 Unix 的系统上

这些系统有所不同；在 `/etc/NetworkManager/system-connections/` 目录中，所有以前连接过的网络都作为 INI 文件存放在这里。我们只需读取这些文件并以可读格式打印它们：

```
def get_linux_saved_wifi_passwords(verbose=1):
    """Extracts saved Wi-Fi passwords saved in a Linux machine, this function extracts data in the `/etc/NetworkManager/system-connections/` directory
    Args: verbose (int, optional): whether to print saved profiles real-time. Defaults to 1.
    Returns: [list]: list of extracted profiles, a profile has the fields ["ssid", "auth-alg", "key-mgmt", "psk"]"""
    network_connections_path = "/etc/NetworkManager/system-connections/"
    fields = ["ssid", "auth-alg", "key-mgmt", "psk"]
    Profile = namedtuple("Profile", [f.replace("-", "_") for f in fields])
    profiles = []
    for file in os.listdir(network_connections_path):
        data = {k.replace("-", "_"): None for k in fields}
        config = configparser.ConfigParser()
        config.read(os.path.join(network_connections_path, file))
        for _, section in config.items():
            for k, v in section.items():
                if k in fields:
                    data[k.replace("-", "_")] = v
        profile = Profile(**data)
        if verbose >= 1:
            print_linux_profile(profile)
        profiles.append(profile)
    return profiles
```

如前所述，我们使用 `os.listdir()` 函数列出该目录中的所有文件。然后我们使用 `configparser` 读取 INI 文件并遍历其项目。如果我们找到我们感兴趣的字段，只需将其包含在数据中即可。

还有其他信息，但我们只关注 `ssid`、`auth-alg`、`key-mgmt` 和 `psk`（密码）。接下来，现在调用函数：

```
def print_linux_profile(profile):
    """Prints a single profile on Linux"""
    print(f"{str(profile.ssid):25}{str(profile.auth_alg):5}{str(profile.key_mgmt):10}{str(profile.psk):50}")

def print_linux_profiles(verbose):
    """Prints all extracted SSIDs along with Key (PSK) on Linux"""
    print("SSID                         AUTH KEY-MGMT   PSK")
    get_linux_saved_wifi_passwords(verbose)
```

## 整合代码并运行

最后，让我们创建一个函数，根据操作系统调用 `print_linux_profiles()` 或 `print_windows_profiles()`：

```
def print_profiles(verbose=1):
    if os.name == "nt":
        print_windows_profiles(verbose)
    elif os.name == "posix":
        print_linux_profiles(verbose)
    else:
        raise NotImplementedError("Code only works for either Linux or Windows")

if __name__ == "__main__":
    print_profiles()
```

运行脚本：

```
$ python get_wifi_passwords.py
```

以下是在我的 Windows 机器上的输出：

| SSID | 加密方式 | 密钥 |
|---|---|---|
| OPPO F9 | CCMP/GCMP | 0120123489@ |
| Access Point | CCMP/GCMP | super123 |
| HUAWEI P30 | CCMP/GCMP | 00055511 |
| HOTEL VINCCI MARILLIA | CCMP | 01012019 |
| nadj | CCMP/GCMP | burger010 |
| AndroidAP | CCMP/GCMP | 185338019mbs |
| Point | CCMP/GCMP | super123 |

以下是在我的 Linux 机器上的输出：

| SSID | 认证 密钥管理 | 预共享密钥 |
|---|---|---|
| KNDOMA | open wpa-psk | 5060012009690 |
| TP-LINK_C4973F | None None | None |
| None | None None | None |
| Point | open wpa-psk | super123 |

好了，本节内容就到这里。我相信这段代码能帮助你快速获取本机或任何你有权访问的机器上保存的 Wi-Fi 密码。

## 总结

在这本小册子中，我们展示了如何使用 Python 进行数字取证调查。我们从 PDF 文档、视频、音频和图像中提取了元数据。接着，我们构建了 Python 脚本，从 Chrome 浏览器中提取密码和 Cookie。之后，我们创建了一个 Python 程序，可以在两种环境（Windows 和基于 Unix 的系统）中更改你的 MAC 地址。最后，我们学习了如何使用 Python 提取保存的 Wi-Fi 密码。