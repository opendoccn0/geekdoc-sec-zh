

# 使用 Python 和 Neo4j 进行图数据科学

通过 Python 和 Neo4j 集成进行数据可视化与分析的实践项目，运用图数据科学构建企业战略

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_0_0.png)

Timothy Eastridge

# 使用 Python 和 Neo4j 进行图数据科学

通过 Python 和 Neo4j 集成进行数据可视化与分析的实践项目，运用图数据科学构建企业战略

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_1_0.png)

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_1_1.png)

Timothy Eastridge

# 使用 Python 和 Neo4j 进行图数据科学

通过 Python 和 Neo4j 集成进行数据可视化与分析的实践项目，运用图数据科学构建企业战略

**Timothy Eastridge**

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_2_0.png)

[www.orangeava.com](http://www.orangeava.com)

版权所有 © 2024 Orange Education Pvt Ltd, AVA™

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、存储在检索系统中或传播本书的任何部分，除非在评论文章或评论中嵌入简短引用。

在编写本书时，我们已尽一切努力确保所提供信息的准确性。然而，本书所含信息是按“原样”出售的，不附带任何明示或暗示的保证。作者、**Orange Education Pvt Ltd** 或其经销商和分销商均不对因本书直接或间接造成的任何损害或声称造成的损害负责。

**Orange Education Pvt Ltd** 已尽力通过适当使用大写字母来提供本书中提及的所有公司和产品的商标信息。然而，**Orange Education Pvt Ltd** 无法保证此信息的准确性。在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也并不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。

**首次出版：** 2024年3月
**出版商：** Orange Education Pvt Ltd, AVA™
**地址：** 9, Daryaganj, Delhi, 110002 **(印度)**

275 New North Road Islington Suite 1314 London,
N1 7AA United Kingdom **(英国)**

**ISBN：** 978-81-97081-96-5

[www.orangeava.com](http://www.orangeava.com)

# 献给

我的儿子们
愿你们永远能超越数据
看到一个更完整、更全面的世界

# 关于作者

**Timothy Eastridge** 是一位洞察策略师，以在将知识图谱与生成式人工智能和大型语言模型（LLM）集成方面的创新和思想领导力而闻名。他擅长从复杂数据集中提取可操作的洞察，这使他成为将数据转化为洞察的领导者。Tim 的创新解决方案为一家大型银行产生了数十亿美元的与薪资保护计划（PPP）相关的可疑活动报告（SARs）。他还曾为美国政府的疫情应对问责委员会（PRAC）提供咨询，领导团队使用无监督机器学习和推荐系统的组合来识别、优先处理和起诉欺诈者。

Tim 还在私募股权领域领导了生成式人工智能项目，通过实施图神经网络（GNN）来发现阿尔法和新的投资策略，为客户带来了数百万美元的价值。他的使命是帮助客户揭示数据中隐藏的联系，从而发现可操作的洞察。

# 关于技术审校者

**Siddhant Agarwal** 目前在 Neo4j 领导亚太地区的开发者社区。此前，他曾作为印度第100家独角兽公司 Open Financial Technologies 的“开发者关系负责人”，开创了印度第一个金融科技社区。在此之前，他在印度的谷歌开发者关系团队担任项目经理，负责开发者学生俱乐部、TensorFlow 用户组、谷歌开发者小组和谷歌开发者专家等项目，引领社区工作。2019年，他与印度电子和信息技术部合作，推出了“为数字印度而构建”项目，吸引了超过7,000名学生参与解决印度的挑战。

他热衷于设计思维，并喜欢指导初创公司提升其用户体验和设计。作为 ACM 杰出演讲者之一，他近十年的职业生涯致力于在印度建设、扩展和发展开发者和初创公司社区，推出教育科技项目，促进设计创新，并为初创公司生态系统做出贡献。

2021年，他因在社区建设方面的贡献被提名为 CMX 社区行业奖的决赛选手。作为一名热衷的公共演讲者，他在1,000多个国内外论坛上分享见解，触达超过300,000人。

# 致谢

撰写《使用 Python 和 Neo4j 进行图数据科学》的旅程是一次丰富的经历，没有许多人的支持和鼓励，我无法开启这段旅程。

首先，我向我的数据科学同行们表示衷心的感谢。你们的专业知识和反馈非常宝贵。你们的兴奋、热情和好奇心是灵感的源泉，这本书是我们社区集体知识和精神的见证。

感谢我的家人。特别感谢我出色的妻子，她容忍并支持我清晨的写作时光。你的耐心、爱和对我工作的信念为这项努力提供了急需的力量。

最后，我要感谢全球数据科学和开源社区。本书借鉴了这个充满活力的社区的丰富开源工具、共享知识和集体智慧。我们共同推动着可能性的边界，对周围的世界产生切实的影响。

感谢大家参与这段旅程。让我们继续探索、发现和创新，以推动数据科学的发展，造福人类。

# 前言

## 本书适合谁？

数据科学的重点是从数据中提取可操作的洞察和智能。图数据科学是数据科学的一个重要领域，它将数据架构与设计、数据分析、统计分析和机器学习整合在一起。

在《使用 Python 和 Neo4j 进行图数据科学》中，您将找到对图理论数据分析的全面分析，并附有涵盖图数据科学多个方面和领域的实践练习。读者将掌握基础知识以及自行实施这种数据分析形式的实践经验。本书涵盖了与探索性数据分析、监督式机器学习、无监督式机器学习、推荐系统等相关的图数据科学主题。

无论您是数据科学新手还是经验丰富的资深人士，您都会发现本书是对这种分析形式的清新、简洁的介绍和应用。

从本质上讲，图数据科学只是连接数据的一种直观表示。本书将说明我们如何利用这种直观的、连接的数据设计来增强我们的数据分析能力。

## 本书涵盖的内容

本书超越了表面解释，深入探讨了网络结构、图算法和相似性网络的细节。本书提供了对图数据科学概念的全面理解。

[第1章. 图数据科学简介](Chapter 1. Introduction to Graph Data Science)

本章是图数据科学的入门。它从图论的基础知识开始，强调了图可视化在使数据洞察易于理解方面的价值。它探讨了数据科学、机器学习和图技术之间的协同作用。此外，它介绍了 Python 编程作为利用 Neo4j 功能的关键技能，并为后续章节中高级的基于图的分析奠定了基础。

# 第2章. Python 和 Neo4j 入门

本章将指导您完成使用 Python 和 Neo4j 进行图数据科学的环境设置初始步骤。首先介绍安装 Python，然后介绍用于与 Neo4j 数据库交互的 Cypher 查询语言。本章还介绍了 Neo4j 的界面，清晰地说明了如何有效地导航和利用它们，包括如何在 Python 和 Neo4j 数据库之间建立连接。

# 第3章. 将数据导入 Neo4j 图数据库

本章将图数据库与传统关系数据库进行比较，并阐述 Neo4j 图数据库的优势。它介绍了图数据库术语，为理解图数据结构奠定了基础。本章还涵盖了用于查询和操作 Neo4j 中数据的 Neo4j Cypher 查询语言的基础知识。最后，它将指导读者完成将数据导入 Neo4j 的过程。

# 第4章. Cypher 查询语言

本章重点介绍如何编写 Cypher 查询。它从基本的 MATCH、WHERE 和 RETURN 操作开始，然后介绍使用 COLLECT、CONTAINS 和 EXISTS 的高级技术。它介绍了计算关系或节点“度”的概念。本章包含一个关于生成图数据科学（GDS）投影以及基于共同属性在节点间创建“相似”关系的章节。最后，本章介绍了用于优化查询性能的Cypher查询“解释”计划。

# 第5章 可视化图网络

本章深入探讨使用Neo4j Bloom进行图可视化。章节从设置说明开始，解释了基于规则的样式设置，以及将数据导出为CSV以供共享和进一步分析。本章还讨论了将图数据与Power BI集成以进行高级可视化分析，简化了从设置到创建引人注目的图可视化的过程。

# 第6章 使用ChatGPT丰富数据

本章首先介绍ChatGPT技术，为将AI驱动的洞察整合到图数据分析中奠定基础。本章探索了一个专利数据集，展示了如何从丰富的专利网络中发现模式和洞察。本章探讨了使用Python中的ChatGPT API来丰富数据。接下来，它详细介绍了创建专利摘要的嵌入向量，这是理解和利用专利语义内容的关键步骤。最后，本章以减少向量嵌入大小的技术作结，使其能够在Python中使用Plotly进行可视化。

# 第7章 Neo4j向量索引与检索增强生成（RAG）

本章涵盖Neo4j中的向量索引，从准备用于向量嵌入的股市文本数据开始。它概述了在Neo4j中创建和存储这些嵌入的过程，展示了如何利用上下文数据增强知识图谱的深度和实用性。

# 第8章 Neo4j中的图算法

本章探索高级图分析技术，从中心性度量开始，以识别网络中最具影响力的节点。然后探讨社区检测算法，该算法将图划分为紧密连接的簇。本章还介绍了网络嵌入和图神经网络，这些是将图结构转换为数值表示的前沿方法，便于在图数据上进行机器学习应用。

# 第9章 使用嵌入向量的推荐引擎

本章引导读者完成将专利数据库转储加载到Neo4j Desktop环境的过程。它介绍了构建推荐引擎的两种方法：1）检索增强生成（RAG）方法，以及2）检索问答（RetrievalQA）方法。RAG部分探讨了如何通过将检索能力与生成模型集成来增强推荐系统，而RetrievalQA部分则涵盖了用于更精确推荐的问答模型。

# 第10章 欺诈检测

本章讨论了欺诈检测分析，由于互联数据的特性，这是图数据库的一个常见用例。它讨论了数据工程的重要性以及丰富欺诈数据集所涉及的过程。此外，本章还介绍了专为欺诈检测量身定制的图数据科学技术。

# 结语总结：图数据科学的未来

这最后一章展望了图数据科学的未来。它强调了图技术在获取可操作洞察方面的作用，以及知识图谱与GPT等大型语言模型之间的协同作用，以实现更深层次的上下文理解。这一前瞻性视角旨在激发在图数据科学领域的持续探索。

- 库/工具/软件/平台/编程语言/技术：
- Neo4j：图数据库平台
- Python：用于数据科学的编程语言
- Cypher：Neo4j的查询语言
- Neo4j Bloom：用于可视化图数据的工具
- 图嵌入：节点嵌入和表示的技术

## 作者寄语

亲爱的读者们，
欢迎踏上这段激动人心的图数据科学之旅！我撰写本书是为了帮助他人更快地理解图数据科学的概念，以便他们能够开始在自己的数据上探索和实施这些概念。这个主题极大地改变了我对最佳数据实践的认知，因为许多数据用例本质上都是图问题。我相信，随着阅读本书，您将很快理解并接受这一点。我的目标是帮助像您这样的人尽快上手。书中提供了代码示例和包含所有代码的GitHub仓库，以确保您能够跟随示例并立即动手实践图数据科学！

我们将从介绍知识图谱的概念开始，这些图谱存在于我们周围，同时介绍本书中用于交流和实施图数据科学的技术，包括Neo4j和Python。一旦我们打下基础，我们将深入探讨实际应用，例如使用NLP技术从结构化和非结构化数据构建知识图谱、实现图算法以及可视化图数据以从数据中获取洞察和知识。

此外，我们将通过许多图算法进行讲解，并提供有用的代码示例，以便您能够以有意义的方式跟随和理解信息。图算法帮助我们回答常规（但困难）的问题。例如，“在这个社交图中，谁是‘最重要’的人？”或者“这个人‘最有可能’选择购买哪个物品？”，或者“这些企业中哪些可能涉及非法洗钱计划？”

正如您将看到的，图数据科学的主题跨越了许多垂直领域，这就是我想要写这本书的原因——帮助数据从业者更好地表示和解释他们的数据。让我们准备好一起踏上这段图数据科学之旅。您所要做的就是跟随并保持好奇心——您的大脑将从本书的内容中编织出一个知识图谱，在广阔的图数据科学领域中传递智慧！

- 蒂姆·伊斯特里奇

## 下载代码包和彩色图片

请按照链接或扫描二维码下载本书的**代码包和图片**：

https://github.com/ava-orange-education/Graph-Data-Science-with-Python-and-Neo4j

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_15_0.png)

本书的代码包和图片也托管在
https://rebrand.ly/674a11

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_15_1.png)

如果代码有任何更新，将在现有的GitHub仓库中进行更新。

## 勘误

我们**Orange Education Pvt Ltd**对自己的工作感到无比自豪，并遵循最佳实践以确保内容的准确性，为我们的订阅者提供沉浸式的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思并改进在出版过程中可能出现的任何人为错误。为了让我们保持质量并帮助我们联系到可能因任何不可预见的错误而遇到困难的读者，请写信给我们：[errata@orangeava.com](mailto:errata@orangeava.com)
您的支持、建议和反馈我们深表感谢。

## 您知道吗

您知道Orange Education Pvt Ltd为出版的每本书都提供电子书版本，提供PDF和ePub文件吗？您可以在[www.orangeava.com](http://www.orangeava.com)升级到电子书版本，作为纸质书客户，您有权享受电子书副本的折扣。请通过以下方式联系我们：[info@orangeava.com](mailto:info@orangeava.com)了解详情。
在[www.orangeava.com](http://www.orangeava.com)，您还可以阅读免费技术文章合集，注册各种免费通讯，并获得AVA™图书和电子书的独家折扣和优惠。

## 盗版

如果您在互联网上以任何形式发现我们作品的任何非法副本，如果您能提供位置地址或网站名称，我们将不胜感激。请通过[info@orangeava.com](mailto:info@orangeava.com)联系我们，并附上指向该材料的链接。

## 您有兴趣与我们合作著书吗？

如果您在某个主题上拥有专业知识，并且有兴趣撰写或参与一本书的写作，请写信给我们：[business@orangeava.com](mailto:business@orangeava.com)。我们正在致力于帮助开发者和技术专业人士了解全球正在发生的技术进步和创新，并建立一个相信知识最好通过与他人分享和学习来获得的社区。请联系我们，了解我们的受众需求以及您如何参与这场教育改革。我们也欢迎您的想法

## 评论

请留下您的评论。在阅读并使用本书后，何不在您购买本书的网站上留下评论？潜在读者可以看到并利用您的客观意见来做出购买决定。我们Orange Education非常希望了解您对我们产品的看法，我们的作者也能从您的反馈中学习。谢谢！

如需了解更多关于Orange Education的信息，请访问 [www.orangeava.com](http://www.orangeava.com)。

## 目录

1. [图数据科学导论](Introduction to Graph Data Science)
   - [引言](Introduction)
   - [结构](Structure)
   - [数据科学与机器学习](Data Science and Machine Learning)
   - [定义图](Defining Graph)
     - *[图结构的重要性](The importance of Graph Structures)*
   - [Neo4j图数据库简介](Introducing Neo4j Graph Database)
   - [知识图谱](Knowledge Graphs)
   - [Python编程语言简介](Introducing Python Programming Language)
   - [结论](Conclusion)
   - [选择题](Multiple Choice Questions)
     - *[答案](Answers)*

2. [Python与Neo4j入门](Getting Started with Python and Neo4j)
   - [引言](Introduction)
   - [结构](Structure)
   - [安装和设置Python与Neo4j](Installing and Setting Up Python and Neo4j)
     - *[安装Python](Installing Python)*
   - [使用常用库执行Python代码](Executing Python Code Using Common Libraries)
     - *[使用Conda集成新库](Incorporating New Libraries Using Conda)*
   - [Neo4j中的Cypher简介](Introduction to Cypher in Neo4j)
   - [安装GDS和APOC插件](Installing GDS and APOC Plugins)
   - [安装和设置Neo4j数据库](Installing and Setting Up the Neo4j Database)
   - [在本地机器上安装Neo4j Desktop](Neo4j Desktop Installation on Local Machine)
   - [Neo4j Aura数据库简介](Introduction to Neo4j Aura Database)
   - [将Python连接到Neo4j](Connecting Python to Neo4j)
   - [本地部署或云配置](On-Premise or Cloud Configurations)
   - [结论](Conclusion)

3. [将数据导入Neo4j图数据库](Import Data into the Neo4j Graph Database)
   - [引言](Introduction)
   - [结构](Structure)
   - [理解Neo4j图数据库](Understanding the Neo4j graph database)
   - [Neo4j用于图数据科学的特性和优势](Features and advantages of Neo4j for graph data science)
   - [图数据库术语和概念](Graph database terminology and concepts)
   - [Cypher查询语言简介](Introduction to Cypher query language)
   - [数据导入](Data import)
     - [Neo4j中的数据转换和预处理](Data transformations and preprocessing in Neo4j)
     - [使用Cypher创建数据](Creating data with Cypher)
   - [将数据导入Neo4j Aura](Importing data into Neo4j Aura)
   - [使用admin import将数据导入Neo4j desktop](Importing data into Neo4j desktop with admin import)
   - [使用CSV和Python将数据导入Neo4j](Importing data into Neo4j with CSVs and Python)
   - [使用Pandas将数据导入Neo4j](Importing data into Neo4j with Pandas)
   - [结论](Conclusion)
   - [需要记住的事项](Things to Remember)

4. Cypher查询语言
   - [引言](Introduction)
   - [结构](Structure)
   - [Cypher查询的关键元素](Key elements of a Cypher query)
   - [Cypher入门](Getting started with Cypher)
   - [使用Cypher查询个人数据](Querying data of individuals with Cypher)
   - [使用Cypher查询食谱数据](Querying data of recipes with Cypher)
   - [使用Cypher进行高级查询和数据操作](Advanced querying and data manipulation with Cypher)
   - [高级过滤](Advanced filtering)
   - [度函数](Degree functions)
   - [图投影](Graph projections)
   - [创建SIMILAR_RECIPE关系](Creating SIMILAR_RECIPE relationship)
   - [取消长时间运行的查询](Canceling long-running queries)
   - [执行前解释查询](Explaining queries before executing)
   - [结论](Conclusion)
   - [需要记住的要点](Points to Remember)

5. 可视化图网络
   - [引言](Introduction)
   - [结构](Structure)
   - [使用Bloom进行图可视化](Graph Visualizations with Bloom)
   - [设置Neo4j Bloom](Setting Up Neo4j Bloom)
   - [在Bloom中保存Cypher查询](Saving Cypher Queries in Bloom)
   - [格式化您的Bloom可视化](Formatting Your Bloom Visualization)
   - [Bloom中基于规则的格式化](Rules-based Formatting in Bloom)
   - [在Bloom中使用Expand和Scene操作扩展节点](Expanding Nodes in Bloom with Expand and Scene Actions)
   - [使用Power BI进行可视化](Visualizing with Power BI)
   - [结论](Conclusion)
   - [需要记住的要点](Points to Remember)

6. 使用ChatGPT丰富Neo4j数据
   - [引言](Introduction)
   - [结构](Structure)
   - [ChatGPT入门](Getting Started with ChatGPT)
   - [在Aura DB中导入数据库](Importing the Database in Aura DB)
   - [专利数据库的探索性数据分析（EDA）](Exploratory Data Analysis (EDA) of the Patent Database)
   - [使用ChatGPT丰富Neo4j数据](Enriching Neo4j Data with ChatGPT)
   - [创建专利摘要的嵌入向量](Creating Embeddings of the Patent Summaries)
   - [降低嵌入向量的维度](Reducing the Dimension of Embeddings)
   - [结论](Conclusion)
   - [需要记住的要点](Points to Remember)

7. Neo4j向量索引与检索增强生成（RAG）
   - [引言](Introduction)
   - [结构](Structure)
   - [Neo4j向量索引](Neo4j Vector Indexing)
   - [向量嵌入的数据准备](Data Preparation for Vector Embeddings)
   - [将数据作为向量嵌入存储在Neo4j中](Storing the Data in Neo4j as a Vector Embedding)
   - [从嵌入向量中丰富知识图谱](Enriching the Knowledge Graph from the Embeddings)
   - [使用Streamlit构建语义搜索应用](Semantic Search App with Streamlit)
   - [结论](Conclusion)
   - [需要记住的要点](Points to Remember)

8. Neo4j中的图算法
   - 引言
   - 结构
   - 中心性
     - PageRank
   - 社区检测
     - Louvain层次聚类
   - 相似性
     - Jaccard相似性指数
   - 链接预测
     - Adamic-Adar指数
   - 网络嵌入与图神经网络
     - GraphSAGE
   - 结论
   - 需要记住的要点

9. 使用嵌入向量的推荐引擎
   - 引言
   - 结构
   - 专利推荐
   - 加载专利数据
   - 专利的RAG检索
   - 专利的RetrievalQA链
   - 结论
   - 需要记住的要点

10. 欺诈检测
    - 引言
    - 结构
    - 欺诈检测数据集的探索性分析
    - 数据工程
    - 用于欺诈检测的图数据科学
    - 结论
    - 选择题
      - 答案

# 结语总结：图数据科学的未来

- 引言
- 图技术的演进
- 本书的关键要点

## 索引

# 第1章
## 图数据科学导论

## 引言

在本章中，我们将介绍图数据科学作为一种探索数据中上下文关系的方法，并概述其概况。我们将探讨图在各个领域的重要性和多功能性。我们的日常生活充满了图，从社交媒体到我们开车上班时使用的地图，再到我们喜爱的电视流媒体网络提供的推荐。

我们将分析Python和Neo4j作为学习和探索图的工具。这些工具提供了广泛的库以及强大的社区支持，这使它们成为图数据科学之旅的绝佳选择。

## 结构

在本章中，将涵盖以下主题：

- 理解图、图网络及其相关性
- Neo4j图数据库简介
- 图可视化重要性概述
- 数据科学与机器学习
- 图数据科学简介
- Python编程语言简介

## 数据科学与机器学习

在我们深入探索图数据科学这个引人入胜的领域之前，澄清两个基本术语很重要：“数据科学”和“机器学习”。虽然我们假设您对这些概念有一定了解，但我们会在此过程中为您进行引导。

**数据科学**是一个多学科领域，涉及通过数据挖掘、数据可视化和统计分析等多种技术从数据中提取知识和见解。数据科学涵盖了获取、清理、转换和分析数据的端到端过程，以发现模式、做出预测并推动更好的决策：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_25_0.png)

**图 1.1：** 端到端数据分析可视化（**来源：** [https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRXeY_2rpyHpnH9QJYk61usUlQ1NTXrWrQefA&usqp=CAU](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRXeY_2rpyHpnH9QJYk61usUlQ1NTXrWrQefA&usqp=CAU)）

另一方面，**机器学习**是数据科学的一个子集，专注于开发算法和模型，使计算机能够从数据中学习，并在没有明确编程的情况下做出预测或采取行动。机器学习算法从历史数据中学习，以识别模式、做出预测，并在新的、前所未见的数据上自动化决策过程。

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_26_0.png)

**图 1.2：** *计算机处理大量历史数据然后导出预测的可视化*（**来源：** [https://www.dataversity.net/future-analytics-hype-real/](https://www.dataversity.net/future-analytics-hype-real/)）

总而言之，虽然这两个术语经常被用作同义词，但数据科学提供了探索、解释数据并从中获取见解的基础和工具，而机器学习则利用数据来构建预测模型并做出准确的预测和/或自动化决策。两者结合在一起，形成了一个强大的组合，推动创新并实现数据驱动的解决方案。

## 定义图

虽然您可能首先想到的图是饼图或带有 x 轴和 y 轴的图表，但本书中我们所指的*图*完全是另一回事。在离散数学和图论中，图是一种由对象或节点（在[图 1.3](#)中以点表示）组成的结构，其中成对的对象或节点以某种方式连接或关联。这些对象可以称为顶点、节点或点。在本书中，我们将这些对象称为**节点**。

顶点之间的连接称为边、关系或链接（在[图 1.3](#)中以连接点的线表示）。在本书中，我们将节点之间的连接称为关系。

在 Neo4j 中，数据可以存储在节点和关系上。我们将这些数据称为节点或**关系**的属性：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_27_0.png)

图 1.3：节点和关系（使用 DALL-E 创建）

## 图结构的重要性

虽然图的概念最初可能看起来过于“数学化”或抽象，但事实是图存在于我们的日常生活中，我们经常在不知不觉中以图的方式进行思考。

考虑一下您的社交圈或朋友网络。每个人可以表示为一个节点，而个体之间的连接或友谊可以表示为关系。这形成了一个社交图，帮助我们理解人们是如何相互连接的，以及信息如何在我们的社交圈中流动。

在互联网搜索领域，图是 Google 等搜索引擎的核心。当您输入搜索查询时，Google 会分析网络图以确定不同网页的相关性和重要性。这使得搜索引擎能够考虑页面受欢迎程度、链接模式以及网络图的整体结构等因素，为您提供最相关的结果。

在运输和物流领域，图在路线规划和优化中起着至关重要的道路网络可以表示为图，其中交叉口是节点，道路是关系。通过分析这个交通图，算法可以计算从一个地点到另一个地点的最短或最快路线，帮助我们高效导航。

在银行业，图在检测交易数据中潜在的可疑和欺诈行为方面起着至关重要的作用。银行使用基于图的技术分析交易数据，以识别可能表明欺诈活动的模式和异常。通过将客户账户、交易及其关系表示为图，银行可以检测异常连接，例如与单个个人关联的多个账户、意外的资金流动或类似于已知欺诈方案的模式。基于图的分析使银行能够主动监控和降低风险，保护金融系统的完整性，并保护客户免受欺诈活动的侵害。图提供了交易网络的全面视图，使银行能够在与金融犯罪的持续斗争中保持领先一步。

图也是推荐系统不可或缺的一部分，这些系统根据我们的偏好推荐产品、电影或音乐。通过分析我们过去的交互，例如购买、评分或点击，推荐引擎会创建一个个性化的偏好图。然后，它们利用基于图的算法来查找相似的用户或项目，从而能够提供相关且个性化的推荐。

这些例子只是触及了图在各个领域应用的表面。我们将在本书中深入探讨每个主题。

在本章中，我们不仅仅为您提供知识库。实施图数据科学技术最初可能看起来令人生畏，但别担心！我们将通过实际的代码示例来指导您，这些示例不仅会加深您的理解，还将使您具备自己实施这些概念所需的技术能力。虽然可能存在学习曲线，但请坚持下去。本书将为您提供成功所需的一切。最后，您会感激自己投入时间阅读本书，因为它将使您能够充分利用图的潜力，并在数据分析工作中解锁新的见解。

## 介绍 Neo4j 图数据库

Neo4j 是一个高效的原生图数据库。术语*原生*意味着它是专门为处理图数据结构及其相关算法和操作而构建的。Neo4j 拥有强大的社区和文档。作为一个开源平台，它既受到 Neo4j 内部开发人员的维护，也受到外部开发人员组成的多元化社区的维护。

Neo4j 与非原生图数据库（如 MongoDB、Amazon Neptune、SQL Server 和 ArangoDB 等 NoSQL 或关系型数据库）不同。此外，原生图数据库与**资源描述框架 (RDF)** 数据库（如 Virtuoso、Stardog 等，专门用于 Web 上的数据交换）也不同。最后，自 ChatGPT 和其他更新的**大型语言模型 (LLM)** 发布以来，向量数据库的受欢迎程度有所增加。在本书中，我们将探讨利用 Neo4j 存储向量并实现相似性搜索。然而，重要的是要注意，与 Pinecone、Milvus、**FAISS (Facebook AI Similarity Search)** 等不同，Neo4j 本身并不被视为向量数据库。

总而言之，Neo4j 是一个非常受欢迎的图数据库，因为它具有可扩展性、社区支持和原生图数据结构。对于存储许多数据点之间连接，并且需要仔细研究这些数据点之间相互关联的数据集来说，它是一个极好的软件选择。

## 知识图谱

作为一名职业数据科学家，理解并欣赏根据手头特定问题定制数据的价值至关重要。无论您是旨在从数据中提取关键见解的分析师、致力于构建准确预测的数据科学家，还是寻求经济高效、灵活且优雅的数据设计的高管，将数据存储为图都可以满足您和利益相关者的需求。

在图数据科学领域，可视化作为揭示复杂网络内在联系的强大工具，占据着核心地位。它们使我们能够理解互联数据中的微妙关系，并有效传达有价值的见解。可视化表示在弥合原始数据与可操作知识之间的鸿沟方面发挥着至关重要的作用：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_31_0.png)

**图 1.4：** *图的 3D 图像（使用 DALL-E 创建）*

数据叙事传达见解，使数据变得可关联且具有影响力。图通过可视化呈现复杂信息、突出模式并吸引受众，从而增强沟通效果。图能浓缩数据、支持叙述，并支持交互以进行更深入的探索。有效的数据叙事将叙述与简洁直观的可视化相结合，以吸引并告知受众，促进数据驱动的决策。

在本章中，我们将利用 Bloom 以及 NetworkX 进行网络可视化。Bloom 由 Neo4j 公司开发和支持，提供了一个出色的数据探索和网络分析平台。NetworkX 是一个开源的 Python 包，常在学术界用于研究复杂网络的结构、动态和连接。NetworkX 使用 Matplotlib 后端提供基本的可视化功能，但该库的可视化功能相当有限，可能不适合探索较大的网络。在这种情况下，可以选择使用 Bloom。此外，还有几种供应商工具和开源选项可用于网络可视化，这些超出了本书的范围，但在此提及：

- **Linkurious：** 它广泛应用于欺诈检测、情报分析和网络安全等多个领域。
- **GraphAware 的 Hume：** Hume 构建在 Neo4j 之上，旨在帮助组织通过可视化、分析和机器学习从互联数据中获取见解。Hume 允许用户创建反映现实世界实体和关系的可视化，从而更容易理解复杂网络。
- **R 中的 VizNetwork 包：** VizNetwork 是 R 编程语言中可用的一个包。它专注于网络和图的可视化。VizNetwork 允许用户创建交互式网络图，并且高度可定制，支持不同类型的节点、边和图布局。
- **Gephi：** Gephi 是一个开源的网络可视化和分析工具。它允许用户通过各种图形、交互式可视化和统计报告来探索数据。Gephi 在学术和研究界尤其受欢迎，因其功能广泛且可定制性强。
- **D3.js：** D3.js 是一个基于数据操作文档的 JavaScript 库。它可用于在 Web 浏览器中创建复杂的交互式图形可视化。
- **Power BI：** 微软的 Power BI 有一些网络可视化插件，可用于将图形数据可视化整合到更广泛的 BI 仪表板和报告中。然而，截至本书出版时，Power BI 的网络可视化功能相对有限。用户受限于特定的可视化，自定义能力不强。

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_34_0.png)

**图 1.5：** *使用 Neo4j Bloom 进行图可视化*

## 介绍 Python 编程语言

Python 是一种通用且易于学习的编程语言，通常是从事数据分析、聚合和操作的开发者的首选。Neo4j 公司支持一个 Python API 驱动程序来连接 Neo4j 数据库，实现无缝集成。我们将在本书中介绍所有配置和连接步骤。此外，由于其易用性、丰富的库和社区支持，Python 近年来已成为数据科学社区中最受欢迎的编程语言之一。该语言可读性强，因此非常适合没有传统软件工程背景的专业人士。在数据科学中，Python 被广泛用于统计分析、**自然语言处理 (NLP)**、机器学习、深度学习等任务。

Python 与 Neo4j 的连接是天作之合，这得益于其在数据科学社区的相关性、Neo4j 支持的驱动程序，以及其对 NetworkX 等库的扩展，该库专为创建、操作和分析复杂图网络而设计。

同样值得注意的是，Neo4j 支持其他编程语言的驱动程序，如 C#、Java 和 Node.js。出色的 Neo4j 社区还为 Go、PHP、Ruby、R 和 Scala 创建了社区驱动程序。

## 结论

在本章中，我们探讨了图在各个领域的重要性和多功能性。图在我们的日常生活中至关重要。这种数据结构的灵活性为数据存储、数据科学和可视化带来了许多新的机遇。

图在许多领域都至关重要，包括网络连接、社交互动、欺诈检测、最佳运输路线、制药等等。

我们探讨了为什么本书选择 Python 和 Neo4j 作为学习和探索图的工具。这些工具提供了丰富的库、简洁性和强大的社区支持，使其成为图数据科学之旅的绝佳选择。

总之，本章为理解图数据科学及其在现实世界应用中的相关性奠定了基础。在下一章中，我们将逐步介绍 Python 和 Neo4j 的安装和配置，以便您能够跟随本书中的代码示例进行操作。

## 多项选择题

1. 以下哪项最能定义理解网络的重要性？
   a. 分析社交媒体趋势
   b. 绘制各个领域的连接和关系图
   c. 为演示文稿创建视觉效果
   d. 增加计算机存储空间

2. 知识图谱的主要功能是什么？
   a. 显示统计数据
   b. 连接互联的数据和概念
   c. 创建 3D 图形
   d. 在表格中组织数据

3. 为什么 Python 经常被选用于图相关任务？
   a. 它是最新的编程语言
   b. 它有蛇形标志
   c. 它提供了一系列适合图操作的库和工具
   d. 它仅用于 Web 开发

4. Neo4j 主要用于什么？
   a. 存储关系数据库表
   b. 处理大型文本文件
   c. 存储和查询图数据
   d. 设计网站界面

5. 为什么图可视化在网络和图的背景下至关重要？
   a. 它们使数据变得丰富多彩
   b. 它们有助于轻松发现模式和关系
   c. 它们是打印所必需的
   d. 它们提高了数据库的速度

## 答案

1. b
2. b
3. c
4. c
5. b

# 第 2 章
Python 和 Neo4j 入门

## 简介

Python 和 Neo4j 都是图数据科学的绝佳工具。每个工具都提供了强大的工具和框架来分析互联数据。理论上，单独使用 Python 或 Neo4j 都可以实现端到端的图数据科学。然而，在实践中，将两者结合使用以最大化每个工具的价值要简单得多。

Python 由于其丰富的库和包生态系统，已成为数据科学社区中最受欢迎的编程语言之一，允许所有用户利用他人令人难以置信的工作成果并快速启动他们的分析。Python 附带了几个**集成开发环境 (IDE)**，这些环境促进了代码可视化，使用户不仅可以查看和调试代码，还可以创建图形、图表和各种其他数据的可视化表示。

Neo4j 是一个高效的原生图数据库，以其有效管理复杂数据关系的能力而闻名。它是最流行和最突出的图数据库，这意味着其社区和文档成熟且完善。充满活力的开发者社区使 Neo4j 与众不同。作为一个开源平台，它受益于这些开发者的贡献。强大的社区和高效的速度的结合，使 Neo4j 成为图数据库领域的绝佳选择。

## 结构

在本章中，将涵盖以下主题：

## 安装和设置 Python 与 Neo4j

现在，我们将逐步介绍在您的系统上安装和设置 Python 与 Neo4j 的过程。正如我们之前讨论的，Python 是一种通用的编程语言，广泛应用于数据科学领域，而 Neo4j 是一个强大的图数据库，能够高效地管理和分析相互关联的数据。本指南将帮助您释放这两个免费软件工具在图数据科学项目中的强大功能和潜力。

请注意，Neo4j 提供免费的 Neo4j Desktop 版本以及付费的企业版数据库。在我们的演示中，我们将使用免费的 Neo4j Desktop 数据库的 5.15 版本。

## 安装 Python

Python 可在多种操作系统上使用，包括 Linux/Unix、Windows、macOS、Android、iOS 以及其他系统，如树莓派的 Raspbian。Python 的跨平台兼容性使其在几乎任何环境中都非常有用。以下是安装 Python 的步骤：

1.  访问 Anaconda 网站 ([https://www.anaconda.com/download](https://www.anaconda.com/download)) 并下载与您操作系统对应的安装程序。Anaconda 是一个流行的 Python 和 R 编程发行版，旨在简化数据科学和机器学习项目所需的软件包管理和部署。Anaconda 提供了简单而强大的包管理、预安装库和环境管理。对于新手和经验丰富的数据爱好者来说，它都是一个绝佳的选择，因为它简化了分析所需工具和库的设置和管理。

2.  按照屏幕上的说明操作，运行下载的安装程序。选择安装路径并选择适合您需求的选项。

3.  打开 Anaconda Navigator，这是一个**图形用户界面 (GUI)**，可以访问 Python 包、工具和集成开发环境，如 **Jupyter Notebook**，如下图所示：

    ![](img/e2c6529c9c91e5e69d13e1c6ed43680a_40_0.png)

    *图 2.1：Anaconda 应用程序主屏幕*

## Python 的 “Hello-World” 示例

“Hello World” 是一种编程实践，用于验证编程语言的功能并确保所有内容都已正确安装。

一旦您打开了 Anaconda Navigator 仪表板，点击 Jupyter Notebook 下的 **Launch**。接下来，选择 **New** 按钮，然后选择 **Python 3**（或您机器上安装的任何 Python 版本）。这将打开一个新的 Jupyter Notebook：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_41_0.png)

**图 2.2：创建 Jupyter Notebook**

新的 Jupyter Notebook 看起来会像这样：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_41_1.png)

**图 2.3：新的 Jupyter Notebook 界面**

接下来，在空白单元格中输入 `print('Hello World!')` 并按 CTRL + Enter 执行所选单元格。Shift + Enter 将运行当前单元格，然后自动移动到下一个单元格。请注意，我们在本书的演示中使用的是 Windows。在 macOS 上，命令将是 Command + Enter。

或者，您可以点击笔记本顶部工具栏中的 **Run** 按钮：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_41_2.png)

**图 2.4：在 Jupyter Notebook 中执行的命令**

## 使用常用库执行 Python 代码

当您通过 Anaconda 发行版使用 Python 时，有几个预加载的包可供使用。这些包涵盖了广泛的功能，我们将深入探讨其中一些最常见的包。

在下面的代码块中，我们将在前五行加载包，然后创建一个 pandas 数据框。接下来，我们将使用 Matplotlib 绘制数据，并使用 scikit-learn 执行简单的线性回归，为数据集生成一条最佳拟合线。以下是几个描述：

-   **pandas**：一个用于数据操作和分析的 Python 库，适用于处理行和列中的结构化数据、处理缺失数据以及执行其他有用的转换和分析。
-   **Matplotlib**：一个包含动画、交互式可视化和其他科学可视化基础工具的绘图库。
-   **scikit-learn**：一个用于机器学习的 Python 库，包含分类、回归等算法。它以其简单易用而闻名。
-   **数据集中的“最佳拟合”**：在机器学习的背景下，“最佳拟合”指的是最能代表变量之间关系的模型或线条。例如，在线性回归中，最佳拟合线是一条最小化数据点之间距离的直线。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from scipy import stats

# Creating a Pandas DataFrame
data = {'Column1': [1, 2, 3, 4, 5], 'Column2': [6, 7, 8, 9, 10]}
df = pd.DataFrame(data)

# Plotting the data points from the DataFrame using Matplotlib
plt.scatter(df['Column1'], df['Column2'], color='red',
            label='Data Points')

# Plotting the line using Matplotlib
plt.plot(df['Column1'], df['Column2'], label='Line of Best Fit')

# Adding labels and title
plt.xlabel('Column1')
plt.ylabel('Column2')
plt.title('Simple Plot with Data Points and Line of Best Fit')
plt.legend()

# Display the plot
plt.show()

# Performing a simple linear regression using scikit-learn
X = df['Column1'].values.reshape(-1, 1)
y = df['Column2'].values
model = LinearRegression().fit(X, y)

# Using SciPy to perform a simple t-test
t_statistic, p_value = stats.ttest_ind(df['Column1'],
                                      df['Column2'])
print("t-statistic:", t_statistic, "p-value:", p_value)
```

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_44_0.png)

t-statistic: -5.0 p-value: 0.001052825793366539

**图 2.5：** Python 折线图示例

在上图中，我们使用 Matplotlib 库可视化了最佳拟合线，该线最小化了红色数据点之间的距离。这是一种常见的机器学习技术，用于表示现有数据点之间的距离，以预测新的和未见过的数据。

## 使用 Conda 集成新库

如前所述，使用 Anaconda 作为您的 Python 发行版有几个优点，包括包管理器 Conda。Conda 是一个强大的包管理器，拥有超过 7500 个开箱即用的数据科学和机器学习库的综合库。

我们将在下一节中使用 `xgboost` 库来说明在一个流行的数据科学数据集上的高级机器学习。但是，`xgboost` 并未随 Anaconda 预安装。因此，我们需要使用 Conda 包管理器来安装这个库。如果您在安装 `xgboost` 之前尝试加载它，您将看到一条错误消息，如下图所示：

```
In [4]: import xgboost as xgb

ModuleNotFoundError Traceback (most recent call last)
~\AppData\Local\Temp\ipykernel_10108\591698938.py in <module>
----> 1 import xgboost as xgb

ModuleNotFoundError: No module named 'xgboost'
```

**图 2.6：** 加载 Python 包时的错误消息示例

让我们使用 Conda 来安装这个包：

```
In [5]: conda install xgboost

Collecting package metadata (current_repodata.json): ...working... done
Solving environment: ...working... done
```

**图 2.7：** Python 包安装

接下来，让我们安装稍后需要通过 Python API 连接到 Neo4j 数据库所需的库，并将这些库加载到我们的工作区中：

```
conda install neo4j

conda install graphdatascience

import xgboost as xgb
from neo4j import GraphDatabase
from graphdatascience import GraphDataScience
```

**图 2.8：** 安装并加载必要的 Python 包

## Neo4j 中的 Cypher 简介

Cypher 是一种为处理图数据库（特别是 Neo4j）而设计的查询语言。就像关系数据库使用 SQL 一样，图数据库使用 Cypher。它用于从图数据库创建、更新和检索数据。其结构直观，允许进行清晰且富有表现力的模式匹配。

例如，`MATCH` 语句用于检索数据。以 `MATCH (p:Person)` 开头的查询将搜索所有 person数据库中的节点。然后，我们可以使用 **WHERE** 子句来指定要检索哪些人员。最后，我们可以使用 RETURN 语句来指示结果集中要返回哪些元素。

对于图数据库和 Neo4j 的初学者来说，掌握 Cypher 是有效查询和分析图数据的重要一步。我们将在本书中持续使用 Cypher，以帮助读者理解和掌握这种查询语言。

## 安装 GDS 和 APOC 插件

**图数据科学 (GDS)** 库和 **Awesome Procedures on Cypher (APOC)** 是两个能显著增强 Neo4j 数据库功能的插件。我们需要安装这些插件来执行高级图算法、操作，以及通过 GDS 驱动连接到 Python。

Neo4j 公司支持 GDS 库，其中包含 50 多种数据科学算法。

APOC 是一个包含一系列用户自定义过程和函数的库，用于补充和扩展 Neo4j 的功能。APOC 库用于许多任务，例如：

- 集成各种数据源（如 JSON 或 XML）的数据
- 实用函数，如批处理和生成 UUID
- 并行执行 Cypher 查询
- 性能监控工具和执行计划
- 地理空间函数，如计算两个坐标之间的距离
- 时间序列分析

如果您只使用 Aura，则无需担心安装这些插件。如果您使用的是 Neo4j Desktop，则需要按照以下步骤操作：

1.  点击 **Start** 按钮左侧的灰色区域以选择数据库。
2.  点击 **Plugins** 选项卡。
3.  在 APOC 和 GDS 的下拉菜单下分别点击 **Install**。

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_47_0.png)

**图 2.9：** *在 Neo4j Desktop 上安装插件的步骤*

## 安装和设置 Neo4j 数据库

Neo4j 以其管理、查询和分析具有复杂关系和相互连接元素的数据的能力而闻名。接下来，我们将指导您完成将 Python 连接到免费的 Neo4j Desktop 以及完全托管的 Aura 云数据库所需的设置，后者提供了一个免费的小型服务器用于实验。

Neo4j Desktop 是一个便捷的本地开发环境，非常适合那些希望在不使用云配置或复杂连接的情况下探索 Neo4j 功能的人。它对于正在开发原型或学习如何使用图数据库的小团队和个人非常有益。Neo4j Desktop 允许开发人员同时运行多个图实例和项目。此外，其用户友好的界面使得管理数据库和安装插件更加容易。最后，由于数据存储在本地机器上，数据隐私本质上得到了更好的控制。

另一方面，Neo4j Aura 是一个基于云的、完全托管的数据库即服务，非常适合生产部署和扩展。开发人员可以专注于构建应用程序，而无需担心运行数据库相关的维护任务和运营开销。Aura 提供自动备份、高可用性和无缝可扩展性；然而，这需要一定的经济成本。不用担心，在本书中，我们将使用 Aura 的免费版本进行尝试。

## 在本地机器上安装 Neo4j Desktop

Neo4j 提供了多种方式来利用其图数据库软件。请访问此链接 ([https://neo4j.com/download-center/#desktop](https://neo4j.com/download-center/#desktop)) 以获取将 Neo4j Desktop 安装到本地机器的选项：

安装完成后，点击 **Add** 按钮在项目中创建一个新数据库：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_48_0.png)

**图 2.10：** *在项目中添加新数据库*

接下来，点击 **Start** 启动数据库：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_49_0.png)

**图 2.11：** 启动 Neo4j Desktop 数据库

数据库运行后，点击 **Open** 旁边的下拉菜单，选择 **Neo4j Browser**。我们将从这个界面开始，与一些示例数据进行交互：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_49_1.png)

**图 2.12：** 打开 Neo4j Browser

Neo4j Browser 打开后，在控制台中输入 **':play movies'**，然后按 Enter 执行这行代码：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_50_0.png)

**图 2.13：** 在 Neo4j Browser 中运行 Movies 教程命令

您将看到一个带有 1/8 个标签页的滑动框，如上图所示。此教程旨在帮助初学者了解如何使用 Neo4j。导航到第二页，如 [图 2.14](Figure 2.14) 所示，点击 **Play** 按钮，您将看到您的第一个图出现在 Neo4j 中！这是一个图，其中节点代表人物和电影，关系表示这些人是参演了 (ACTED_IN)、制作了 (PRODUCED) 还是导演了 (DIRECTED) 该电影：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_51_0.png)

**图 2.14：** *Neo4j Browser 电影数据可视化*

## Neo4j Aura 数据库简介

访问 Neo4j 的另一种方法是使用托管的云环境 Aura。要连接，请导航到 Neo4j Aura 网站并注册一个帐户。登录后，点击“New Instance”。请务必保存一次性生成的密码副本。Neo4j 不会要求提供信用卡，因此无需担心使用免费数据库会产生费用。如果您决定稍后扩展应用程序，您可以增加实例大小并在那时添加信用卡信息。

更多信息，请访问 [https://neo4j.com/cloud/platform/aura-graph-database/](https://neo4j.com/cloud/platform/aura-graph-database/)

实例创建后，点击 **Query**：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_52_0.png)

**图 2.15：** *打开 Neo4j Browser 以查询新的 Aura 数据库*

Neo4j Browser 加载后，您可以在控制台中运行相同的 '**:play movies**'，然后按 'Enter' 执行这行代码：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_52_1.png)

**图 2.16：** *运行 Play Movies 示例*

从这里，您可以按照上述步骤在 Aura 数据库环境中创建您的第一个图！

## 将 Python 连接到 Neo4j

将 Python 连接到 Neo4j 使开发人员能够使用 Python 脚本与 Neo4j 图数据库进行交互。一旦在 Python 和 Neo4j 之间建立了连接，您就可以高效、轻松地在 Neo4j 数据库中创建、读取、更新和删除节点及关系。我们将首先连接到数据库，然后在后续章节中介绍这些附加功能。

**连接到 Neo4j Desktop** 使用本地连接。（如果您使用的是 Aura DB，则会有一个 URI 连接字符串，稍后将介绍。）Neo4j Desktop 中的端口号对于连接至关重要，可以通过启动 Neo4j Browser 来找到。打开 Neo4j Browser 并查看左上角：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_53_0.png)

*图 2.17：连接到 Neo4j Browser 的本地主机连接*

接下来，运行以下代码连接到 Neo4j。在此代码片段中，首先加载所有必要的库。其次，输入 URI 字符串、用户名和密码。最后，使用 GraphDataScience 函数在 Python 和 Neo4j 之间创建 API 连接：

### 连接到 Neo4j

```python
from neo4j import GraphDatabase
from graphdatascience import GraphDataScience
import pandas as pd
```

```python
uri = "bolt://localhost:7687" # 更改为您的端口号
user = "neo4j"
password = "neo4j12345"     # 更改密码

gds = GraphDataScience(uri, auth=(user,password))
gds.set_database("neo4j")
```

```python
gds.run_cypher("""
MATCH (n:Person)
RETURN n.name as Name
LIMIT 5
""")
```

| Name |
|---|
| Keanu Reeves |
| Carrie-Anne Moss |
| Laurence Fishburne |
| Hugo Weaving |
| Lilly Wachowski |

**图 2.18：** 使用 Python API 连接到 Neo4j

在 URI 字符串中，我们使用 Bolt 协议与 Neo4j 通信。这是一种二进制协议，意味着它针对传输图数据进行了优化。在数据传输方面，Bolt 比 HTTP/HTTPS 更快。此外，Bolt 开箱即支持 TLS 加密，以确保安全的数据传输。

## 本地部署或云配置

虽然本地部署和专门的云 Neo4j 配置主题超出了本书的范围，但值得一提的是 Neo4j 在此主题上提供了详尽的文档。云计算和大规模本地服务器集群在生产环境中非常常见，系统管理员通常处理各种组件，例如：

- 系统安装和设置
- 内存配置
- 安全配置
- 性能调优
- 备份和恢复
- 网络配置

## 日志与监控

如果您是系统管理员，并希望了解更多关于云端 Neo4j 的信息，请参考以下文档链接。如果您正在安装本地 Linux 服务器，也可以在同一链接找到相关文档：[https://neo4j.com/developer/guide-cloud-deployment/](https://neo4j.com/developer/guide-cloud-deployment/)

## 结论

恭喜！您已成功安装 Python 和 Neo4j，创建了您的第一个 Neo4j 图模型，并将您的 Python 环境连接到 Neo4j 数据库。在本章中，我们讨论了如何安装 Python 和 Neo4j，以便您能够快速推进您的图数据科学之旅。我们逐步讲解了利用 Anaconda 发行版安装 Python 的过程、Cypher 查询语言的介绍以及 Neo4j 数据库的安装。

在下一章中，我们将开始在 Neo4j 数据库内进行分析，然后将 Python 连接到 Neo4j，以便在后续章节中进一步加强我们的分析。

## 第三章：将数据导入 Neo4j 图数据库

## 简介

在一个数据不断膨胀、数据点之间关系日益复杂的世界中，图数据库已成为一种强大的方法，能够以高效且有意义的方式对互联数据进行建模、存储和查询。Neo4j 处于图数据革命的前沿，提供了一个配套产品，内置各种分析方法，使您能够充分发挥数据的潜力。

在本章中，我们将更深入地了解 Neo4j 数据库及其灵活且可扩展的设计，该设计有助于快速查询和分析数据中的这些关系。您将对 Neo4j 的基本机制有深入的理解。

本章包含代码示例，鼓励您积极参与本章的代码实践。这种动手实践的方法将有助于加深对本章讨论的每个概念的理解。

## 结构

在本章中，我们将涵盖以下主题：

- 理解图数据库与传统关系型数据库之间的差异
- Neo4j 图数据库的特性和优势
- 图数据库术语
- Neo4j Cypher 查询语言简介
- 将数据导入 Neo4j

## 理解 Neo4j 图数据库

Neo4j 是一个高度灵活且可扩展的图数据库。与使用表存储数据的传统关系型数据库不同，像 Neo4j 这样的图数据库使用包含节点、边和属性的图结构来表示和存储数据。

Neo4j 是一个开源的图数据库，使用 Java 实现。Neo4j 的架构从零开始构建，旨在管理具有以下关键方面的图：

- **原生图存储**：这意味着节点和关系在底层存储中彼此靠近，从而实现更快的检索时间。
- **无索引邻接**：Neo4j 使用无索引邻接存储数据，这意味着节点在存储中物理指向其连接的节点。这消除了对索引查找和大型表扫描的需求，从而显著加快了查询性能。
- **可扩展性**：Neo4j 具有高度可扩展性，可以处理非常大的数据集以及数据点之间的复杂关系。
- **ACID 事务**：ACID（**原子性、一致性、隔离性、持久性**）属性是数据库事务的基本属性，保证了数据库管理系统中数据的可靠性：
    - **原子性**确保每个事务被视为一个不可分割的单元，如果任何步骤失败，则不会提交任何更改，从而防止部分更新和/或数据损坏。这在金融或电子商务等行业中极其重要，因为每个单独的单元都极其重要，交易的准确性必须得到 100% 的保证。
    - 事务的**一致性**意味着保证事务在从一个状态转换到另一个状态时保持一致。这在医疗保健等行业中非常重要，因为患者记录必须在所有记录中保持一致。
    - **隔离性**使事务能够以一种看起来像是顺序处理的方式发生，从而防止一个事务影响另一个事务使用的数据。这在航空预订或股票交易等行业中很重要，因为多个客户同时试图获取资源。隔离性确保这些事务不会相互干扰，并且事务能够准确执行。
    - **持久性**保证已提交的事务即使在服务器故障或断电的情况下也能保持一致。这在灾难恢复情况下非常重要，以确保关键数据不会丢失。

## Neo4j 在图数据科学中的特性和优势

Neo4j 提供了许多开箱即用的图算法，使您能够运行“数据库内分析”。这种在数据库中运行算法而无需将数据移植到另一个运行 Python 或 SAS 的分析环境的能力将更加高效，通过减少架构的复杂性以及减少数据冗余和服务器能源成本来为您节省资金。

此外，Neo4j 提供了灵活的模式。与需要严格模式的传统关系型数据库不同，Neo4j 允许使用可适应的数据模型，该模型可以随时间推移进行调整和塑造。这使您能够在新的数据源出现时演进您的数据存储并重构您的模式。复杂的数据模型可以无需大量规划和重新设计即可实现，从而缩短开发周期。

Cypher 查询语言是 Neo4j 开发的一种独特的、直观的查询语言，旨在简化图数据的操作。该语言易于阅读，并反映了我们可视化图的方式。Cypher 允许用户使用模式匹配，用简单的 2-3 行代码生成复杂的多跳查询。相比之下，关系型数据库中完成相同任务的查询可能需要数十行代码，涉及多个子查询和表连接，并且运行速度比 Neo4j 中的 Cypher 查询慢。

总而言之，对于您的许多互联数据需求，Neo4j 更快且更易于使用，从而为您节省时间和金钱。您不仅可以更快地开始构建数据，还可以更高效地查询数据。在决定切换到像 Neo4j 这样的图数据库时，您需要确定*适合工作的正确工具*。如果您处理的数据包含许多与其他数据点的连接迭代，那么 Neo4j 可能是适合您的正确工具。

## 图数据库术语和概念

当我们深入图数据库时，熟悉基本术语至关重要。理解这些基础元素将为您提供成功使用图数据库的知识。有时，将图数据库想象成一个复杂的蜘蛛网是最简单的，其中每个数据点都与其他数据点相连。图数据库有助于解决首席技术官那个价值百万美元（或十亿美元）的问题：我们如何连接这些点以获得数据洞察。

**节点**是“连接点”中的“点”。节点非常类似于数据库中的单个*记录*（或 Excel 电子表格中的*行*）。每个节点可以由一个**标签**表示，例如“电影”或“演员”。标签可以被视为关系数据中表的*列*。

**关系**连接节点（或“连接点”类比中的点）。关系是有方向的，并且始终具有起始节点和结束节点，表示节点之间的关联。例如，您可能有“个人”节点，并且您可以使用“FRIEND_OF”关系连接这些个人，以说明一个人是另一个人的朋友。

**属性**是存储在节点上的附加数据元素。例如，你可能有一个个人标签，其属性包括姓名、出生日期和唯一标识符。属性可以看作是关系数据库中的附加列，用于描述数据中的每条记录/行。

**关系属性**是存储在关系中的数据元素。例如，你可能有两个个体之间存在“FRIEND_OF”关系，并且你可能希望用额外的属性来丰富这个关系，例如最近交互的时间戳、个体间的消息数量以及推导出的友谊权重/分数。

**图遍历**是通过关系在节点之间移动的过程。这是查询图数据库的基本操作，源于图数据库存储连接的方式。与图遍历频繁相关的一个术语是“**跳数**”。在此上下文中，一跳指的是通过关系从一个节点过渡到另一个节点。例如，在一个社交网络图中，如果Mitch是Carl的朋友，Carl是Nathan的朋友，那么从Mitch移动到Carl就是一跳。同样，从Mitch移动到Nathan就是两跳。跳数可以用来衡量图中节点之间的亲近程度。

**“分离度”**是一个与“跳数”概念密切相关的术语。分离度是社交网络中常用的术语，用于描述基于关系的两点之间的距离，或关系链所需的最小连接数。例如，在前面Mitch、Carl和Nathan的例子中，Mitch和Nathan被认为是两度分离。

## Cypher查询语言简介

Cypher是Neo4j开发的查询语言，提供了一种直观的方式来处理图数据。Cypher本质上是声明式的，这允许你描述要查找的内容，而无需明确编写如何查找。它经常被比作关系数据库的SQL，因为它是一种向数据库请求所需数据的直观方式。Cypher以其简洁性而闻名，是高效查询、转换和提取数据的一种手段。

Cypher设计有直接的图模式匹配语法，使查询可读且易于理解。让我们分解以下查询：

1.  使用单词‘MATCH’来选择我们要返回的模式。
2.  创建一个变量i1，来指定我们希望在查询中匹配的第一个节点的标签。你的数据库中通常有多个标签，例如‘Individual’、‘Address’和‘Phone’，可用于区分不同的实体。
3.  创建变量r，来指定我们希望用于匹配查询中两个节点的关系类型。在本例中，我们希望返回‘FRIENDS_OF’关系。
4.  结合‘WHERE’子句来指定被查询的节点和关系必须满足的具体条件。在本例中，个体i1必须具有一个属性‘name’，其值等于‘Mitch’。
5.  使用‘RETURN’子句来规定要返回的元素。星号将指示查询返回整个匹配元素集。你也可以不使用星号，而是写“RETURN i1, r, i2”来达到相同的结果：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_62_0.png)

**图3.1：Cypher查询的语法**

当我们谈论图数据库时，不仅图形表示有价值，以结构化、表格格式检索数据的能力也很有价值。Cypher可以高效地将数据作为关系表返回。在下面的例子中，我们展示了Cypher能够返回与上面相同的数据，但以表格、关系的形式：

```
1 MATCH (i1:Individual)-[r:FRIEND_OF]-(i2:Individual)
2
3 WHERE i1.name = 'Mitch'
4
5 RETURN i2.name as Name, i2.age as Age, i2.state as State
```

| Name | Age | State |
|---|---|---|
| "Emma" | 27 | "Oregon" |
| "Carl" | 28 | "New York" |
| "David" | 35 | "Illinois" |
| "Michael" | 33 | "Pennsylvania" |
| "Lucy" | 31 | "Washington" |
| "Olivia" | 26 | "Ohio" |
| "Sarah" | 29 | "Florida" |
| "Emily" | 28 | "Michigan" |

**图3.2：** Cypher查询的关系型、表格数据输出

## 数据导入

数据导入是所有数据分析过程的基础步骤，它将数据源桥接到一个统一的平台进行分析。数据导入至关重要，因为它提供了分析所需的数据，并影响派生洞察的质量和准确性。有效的数据导入确保后续的数据处理、转换和模式检测步骤能产生有意义的结果。

## Neo4j中的数据转换和预处理

转换数据（又称预处理）是将数据摄入Neo4j之前的关键步骤。图数据库依赖于连接数据，你能获得的洞察质量取决于数据的连接和结构化程度。

**提取、转换和加载（ETL）**是从各种来源提取数据、将其转换为结构化格式并加载到目标数据存储或数据库的过程。在Neo4j的上下文中，ETL很重要，因为它使我们能够高效地存储、管理和操作图数据。

我们包含了一个Python脚本，该脚本执行了用于创建本章所用数据集的ETL过程。虽然我们不会逐步讲解，但我们鼓励你查看此文件，并熟悉你可以用来将文件排列成所需格式的各种方法，以获得最佳的图导入性能。

通常，最佳实践是以**逗号分隔值（CSV）**格式创建节点和关系文件。CSV文件是使用逗号分隔值的纯文本文件，这使得它们用途广泛，并与许多处理工具兼容。对于那些习惯使用Excel的用户，你可能遇到过Excel有行数限制的问题，这在处理大文件时可能成为一个约束。而CSV文件则没有此限制。通过使用CSV文件作为节点和关系文件，你可以处理更大的数据集。最后，与其他存储方法相比，CSV文件在处理时间和内存使用方面通常更高效，这是导入到像Neo4j这样的图数据库时的一个优势。

## 使用Cypher创建数据

如前所述，将数据加载到Neo4j的一种方法是通过Cypher直接进行事务处理。在下面的代码中，你可以看到我们创建了带有标签‘Individual’的新节点，并用‘FRIEND_OF’关系连接这些个体。

```
CREATE (mitch:Individual {name: 'Mitch'});
CREATE (carl:Individual {name: 'Carl'}),
      (nathan:Individual {name: 'Nathan'}),
      (sophia:Individual {name: 'Sophia'}),
      (emma:Individual {name: 'Emma'}),
      (olivia:Individual {name: 'Olivia'}),
      (james:Individual {name: 'James'}),
      (michael:Individual {name: 'Michael'}),
      (emily:Individual {name: 'Emily'}),
      (madison:Individual {name: 'Madison'}),
      (david:Individual {name: 'David'}),

(mitch)-[:FRIEND_OF]->(carl),
(mitch)-[:FRIEND_OF]->(sophia),
(mitch)-[:FRIEND_OF]->(emma),
(mitch)-[:FRIEND_OF]->(olivia),
(mitch)-[:FRIEND_OF]->(james),
(mitch)-[:FRIEND_OF]->(michael),
(mitch)-[:FRIEND_OF]->(emily),
(mitch)-[:FRIEND_OF]->(madison),
(mitch)-[:FRIEND_OF]->(david),

(carl)-[:FRIEND_OF]->(nathan);
```

虽然这种导入方法直接、直观且能快速完成任务，但对于大型数据文件来说并不可行。在接下来的章节中，我们将探讨一些将大规模数据导入Neo4j的最常用方法。

## 将数据导入Neo4j Aura

Neo4j Aura可能是将数据导入Neo4j最方便且最容易上手的方法之一。Aura自带一个“数据导入工具”。
在本节中，我们将逐步引导你完成将数据导入Neo4j Aura的过程，帮助你理解基础知识，同时熟悉Neo4j Aura环境。
我们将从加载本章代码文件中的食谱数据集开始。Aura的免费版本限制为200,000个节点和400,000个关系。因此，我们将使用食材和食谱的‘Sample_’文件来演示加载过程。

处理并专注于将完整数据加载到 Neo4j Desktop 的后续章节。

1.  首先，点击 Aura 中的 **Import** 按钮：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_66_0.png)

**图 3.3：** 在 Aura DB 中导入数据

2.  在这里，你可以点击下拉菜单并选择 ‘**Open model (with data)**’，然后从本章的参考文件夹中选择文件 ‘**Aura-Recipe-data-importer.zip**’，或者使用参考文件夹中的示例文件重新创建以下数据模型。

此数据集的数据模型很简单：一个食谱使用多种食材。这些食材在多个食谱中共享。此外，‘**Recipe**’ 节点包含每个食谱的制作步骤以及一个 URL，允许你在线查找原始食谱：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_67_0.png)

**图 3.4：** 在 Aura DB 中创建用于导入的数据模型

3.  一旦你点击 ‘**Recipe**’ 节点，‘**Mapping Details**’ 将出现在屏幕右侧。在这里，你可以选择所有希望从 CSV 文件中包含的属性：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_68_0.png)

**图 3.5：** 在 Aura DB 中选择用于映射的属性

4.  接下来，点击关系 ‘uses’ 以指定连接节点的唯一 ID。在此示例中，我们有一个 ‘Recipe_ID’，它是每个食谱的唯一数字 ID。类似地，我们有 ‘Ingredient_ID’ 来指定每种唯一的食材。
你会注意到 ‘From’ 和 ‘To’ 这两个术语，它们标识了节点之间关系的方向。这些术语也可以理解为 ‘Source’ 和 ‘Target’，其中 ‘Source’ 对应 ‘From’，代表关系的起点，而 ‘Target’ 与 ‘To’ 对齐，表示关系的终点：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_69_0.png)

**图 3.6：** 在 Aura DB 中创建关系映射

5.  一旦你正确格式化了数据模型，并且看到节点和关系上方的绿色对勾，然后点击 **Run Import** 按钮：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_69_1.png)

**图 3.7：** Aura DB 中数据导入的确认消息

6.  导入成功完成后，让我们打开 Neo4j Bloom 来可视化数据！点击 Aura 主页上的 ‘**Explore**’ 按钮：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_70_0.png)

**图 3.8：** 使用 Bloom 探索 Aura DB

7.  我们将在本书后面解释如何格式化 Neo4j Bloom。现在，导航到 Bloom 的左上角并选择 ‘neo4j’ 以返回 Perspectives 页面。我们将导入一个为你创建的 Bloom perspective，并将其保存在本章的参考资料中：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_71_0.png)

**图 3.9：** 导航回 Bloom perspectives

8.  在这里，你需要首先点击 ‘**Import**’，然后选择 ‘Bloom_Recipe_Perspective.json’ 文件。
9.  其次，选择方框 ‘Bloom_Recipe_Perspective’ 以打开 Bloom perspective：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_72_0.png)

**图 3.10：** *导入 Bloom Perspective*

10. 在搜索栏中输入 ‘Return Recipe Graph’，然后点击 *Enter*：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_72_1.png)

**图 3.11：** *在 Bloom 中运行 Return Recipe Graph 命令*

11. 你将看到以下网络出现。如果你双击其中一个食谱，你将看到制作该食谱所涉及的所有步骤。

如你所见，“黄油”和“蘑菇奶油汤”是所选食谱中的两种共享食材。我们将在本书后面的章节中更深入地探讨共享连接、常用食材和图数据科学算法，以更详细地探索这些数据：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_73_0.png)

**图 3.12：** Bloom 中食谱图的可视化

## 使用 Admin Import 将数据导入 Neo4j Desktop

Neo4j Admin Import 工具是一个命令行实用程序，随 Neo4j Desktop、Neo4j Server 和 Neo4j Enterprise 捆绑提供。它旨在促进将大量数据高性能地导入 Neo4j 数据库。这是将数据导入 Neo4j 的最快方法，因为它绕过了需要日志记录的事务层，从而减少了开销，尤其在你需要加载大量新数据时特别有益。

虽然使用 Admin Import 有许多优点，但承认与该工具相关的某些限制和先决条件也很重要。该工具不允许更新或修改数据库中的现有数据。它的用途仅限于加载新数据。此外，Admin Import CSV 文件的设置过程比其他导入方法稍微复杂一些。最后，必须拥有管理员权限才能从命令行终端执行 Admin Import 工具。因此，在管理员访问受限的某些环境中，这可能会构成限制。在决定何时以及如何有效使用 Admin Import 工具时，权衡这些优点和考虑因素非常重要。

其他导入方法，例如 Apache Spark，目前需要将每个事务记录到 Neo4j。因此，即使 Spark 并行写入数据，与 Admin Import 相比，导入数据的速度也要慢得多。据经验，拥有超过 **10 亿** 个节点和关系的大型 Neo4j 数据库使用 Spark 加载大约需要 48 小时。Admin Import 将数据转储到数据库的能力将加载时间从 48 小时减少到 **不到 1 小时**。

### 在开始使用 Admin Import 之前，请遵循以下步骤：

1.  检查你的操作系统的文档。
2.  检查你的 Neo4j 版本。如果你使用的是版本 4 而不是版本 5，那么语法可能与本书中显示的有所不同。

### 以下是运行 Admin Import 的步骤：

1.  重命名 CSV 标题以符合 Admin Import 标准。有关更多信息，请参阅以下文档：
    a. [https://neo4j.com/docs/operations-manual/current/tutorial/neo4j-admin-import/](https://neo4j.com/docs/operations-manual/current/tutorial/neo4j-admin-import/)
    b. [https://neo4j.com/docs/operations-manual/current/tools/neo4j-admin/neo4j-admin-import/#import-tool-header-format](https://neo4j.com/docs/operations-manual/current/tools/neo4j-admin/neo4j-admin-import/#import-tool-header-format)
2.  将 CSV 文件移动到 Neo4j Import 文件夹。
3.  打开终端并运行 neo4j-admin 脚本。
4.  *可选*，从终端更新新数据库的文件夹权限。
5.  从 Neo4j Browser 运行 ‘CREATE DATABASE <databaseName>’ 命令。
6.  *可选*，重启 Neo4j 服务/服务器。

Admin Import 过程的第一步是将 CSV 文件移动到你的 Neo4j Import 文件夹。这可以在 Neo4j Desktop 中通过选择 ‘Open Folder’ 然后从下拉菜单中选择 ‘Import’ 选项来完成：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_75_0.png)

**图 3.13：** *在 Neo4j Desktop 中导航到 Import 文件夹*

这是一个示例命令：

```
neo4j-admin database import full --
nodes=import/Sample_Admin_Import_Recipe_Node.csv --
nodes=import/Sample_Admin_Import_Ingredient_Node.csv --
relationships=import/Sample_Admin_Import_Recipe_to_Ingredient_Relationship.csv --id-type INTEGER recipe
```

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_75_1.png)

**图 3.14：** *Admin Import 完成消息*

## 使用 CSV 和 Python 将数据导入 Neo4j

将数据导入 Neo4j 最常见的方法之一是通过使用 Cypher 进行 CSV 导入。我们可以直接从 Python 运行这些 Cypher 命令。CSV 文件必须首先保存在数据库的 Import 文件夹中。

以下代码将从 Import 文件夹读取 CSV，将 CSV 保存为名为 row 的变量，然后根据数据集的每一行创建新的 Recipe 节点：

```
LOAD CSV WITH HEADERS FROM 'file:///Fake_Data_FBI_Neo4j.csv' AS row
CALL {
  WITH row
  CREATE (:Person {
    full_name: row.full_name,
    ssn: row.ssn,
    ip_address: row.ip_address,
    email: row.email,
    phone_number: row.phone_number,
    address: row.address,
    suspicious_activity_report: row.suspicious_activity_report,
    FBI_case_number: row.FBI_case_number
  })
}
```

**注意：** *在 Python 中运行此命令时，你可能需要使用双括号 {{}}，以便 Python 解释器能够识别括号内的代码。你将在本章的配套代码中看到此说明。*

使用 CSV 导入方法时，我们建议使用批量导入将 CSV 分成较小的块，以避免遇到内存限制。你可以修改前面的查询，使用以下代码将 CSV 分块读入 Neo4j，每块 1000 行：

```
LOAD CSV WITH HEADERS FROM 'file:///Fake_Data_FBI_Neo4j.csv' AS row
```

## 使用 Pandas 将数据导入 Neo4j

处理结构化数据时，Pandas 是 Python 中常用的数据操作与处理库。从 Pandas 数据框导入数据到 Neo4j 既灵活又方便。然而，与高性能数据导入工具（如 Admin Import 工具）相比，这种灵活性是以速度为代价的。使用 Pandas（或 Spark）加载数据较慢的主要原因是每个事务都必须写入事务日志。而 Admin Import 工具则无需写入日志，只需批量导入数据。我们曾使用大规模并行 Spark 方法和 Admin Import 方法向 Neo4j 加载了数十亿条关系，可以证明 Admin Import 工具的速度可以快 10 倍以上。

让我们看看如何使用 Pandas 加载数据，这是一种灵活的数据导入方法。此方法不需要管理员权限，因此可以作为首选方法来加载临时的小型数据集，无需其他团队成员协助导入数据。

Neo4j 的 GDS 库目前不支持直接从 Pandas 加载数据。因此，我们将在本节中创建一个驱动程序来连接数据库。请注意，使用驱动程序和会话时，完成操作后关闭会话非常重要。因此，我们将在同一命令中创建并关闭会话，以确保不会留下多个打开的会话，这可能会导致其他数据库用户出现延迟：

```
from neo4j import GraphDatabase
from getpass import getpass

password = getpass()
........

driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", password))
```

**图 3.16：** 使用驱动程序连接到 Neo4j

我们将使用数据科学和机器学习社区中一个名为“Iris”的流行数据集。该数据集可以被视为机器学习的“hello world”数据集。它包含来自三种鸢尾花物种（Setosa、Virginica 和 Versicolor）的各 150 个样本。目标是仅根据花朵的数值属性（花萼长度、花萼宽度、花瓣长度和花瓣宽度，均以厘米为单位）来预测花朵的物种。特征的组合可以帮助我们创建一个分类机器学习模型来区分不同的物种。

我们将采用一种创新的方法，将表格数据分析转换为基于图的分析。基于图的分析将使我们能够利用 Neo4j 及其内置预测算法的力量来补充我们的机器学习流程。以下是该数据集的快照：

| Sepal_Length | Sepal_Width | Petal_Length | Petal_Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |

**图 3.17：** *Iris 数据集快照*

请按照提供的代码操作，首先将此数据集转换为字典列表，然后我们可以将其导入 Neo4j：

```
{'Sepal_Length': 4.9,
 'Sepal_Width': 3.0,
 'Petal_Length': 1.4,
 'Petal_Width': 0.2,
 'Species': 'setosa',
 'Id': '1',
 'Target': 0}
```

**图 3.18：** *表示为字典列表的 Iris 数据集*

一旦数据存储为字典列表，我们就可以使用以下 Cypher 将此数据导入 Neo4j。

`UNWIND` 子句将元素列表展开为单独的行，有效地获取 data 参数并遍历每个称为“row”的字典。
`MERGE` 子句确保数据库中存在具有该标签的节点。如果标签不存在，则创建一个新节点。如果存在，则匹配现有节点。
`ON CREATE SET` 子句用于在节点创建后设置节点的附加属性。然后我们创建一个逗号分隔的列表，将原始数据集中的每一列设置为新节点的属性：

```
with driver.session() as session:
    session.run("""
    UNWIND $data AS row
    MERGE (s:Flower_Record {Row_ID: toInteger(row['Id'])})
    ON CREATE SET s.Target = toInteger(row['Target'])
    , s.Sepal_Length = row['Sepal_Length']
    , s.Sepal_Width = row['Sepal_Width']
    , s.Petal_Length = row['Petal_Length']
    , s.Petal_Width = row['Petal_Width']
    , s.Species = row['Species']""",
    {"data":data})
```

完成后，您将在 Neo4j 中看到新的“Flower_Record”节点。每个 Flower Record 包含来自原始数据行的各种数据元素，作为新节点的属性：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_81_0.png)

数据以这种格式存储后，我们现在可以使用 Cypher 将每个节点属性扩展为新节点。在下一步中，我们将数据从静态的、逐行的数据转换为相互连接的图数据，这将增强我们的数据分析和机器学习能力：

```
// 首先，确保存在 Petal_Length 节点
MERGE (p:Petal_Length)
ON CREATE SET p.name = 'Petal Length' // 如果需要，可以在此处设置属性

// 匹配所有 Flower_Record 节点并将它们连接到 Petal_Length 节点
WITH p
MATCH (s:Flower_Record)
MERGE (s)-[r:PETAL_LENGTH]->(p)
SET r.Petal_Length = toFloat(s.Petal_Length)
```

通过执行这些步骤中的每一步，您将创建一个密集的网络，其中包含所有 Iris 数据集记录以及与花朵属性的连接。在本书的后续章节中，我们将实现图算法来进一步探索这些数据：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_83_0.png)

**图 3.20：** *Iris 数据集中连接的花朵元素示意图*

## 结论

在本章中，我们探讨了数据导入方法，包括 Aura DB 导入工具、Admin Import 工具、Pandas 数据框导入和 CSV 平面文件导入。Admin Import 工具非常适合高性能数据摄取，因为它消除了日志记录的需要。然而，Admin import 工具比其他导入方法稍微复杂一些，并且需要管理员权限才能运行导入命令。因此，值得探索最适合您和您组织用例的选项。

通过 CSV 和/或 Pandas 数据框导入数据是一种更灵活的方法。虽然由于事务日志记录，这种方法较慢，但它用途广泛，不需要任何管理权限。此外，通过导入过程，可以方便地使用 Pandas 或 Cypher 操纵数据，例如循环遍历列表或解析特定属性，以适应您的数据设计。

在下一章中，我们将深入探讨用于数据转换和检索的 Cypher 查询语言。这是我们分析中的一个关键步骤，它利用了图数据库的真正力量和速度，以闪电般的速度为用户提供所需的数据。

## 要点回顾

- **图数据库 vs. 关系型数据库**：像 Neo4j 这样的图数据库与传统数据库有本质的不同。它们擅长处理复杂的关系和相互连接的数据。而传统数据库则针对表格数据结构进行了优化。
- **Neo4j 的特性**：Neo4j 以其强大的开箱即用功能集而脱颖而出，例如 ACID 合规性、灵活的模式以及对关系遍历的强大支持。
- **图数据库术语**：熟悉节点、关系、属性和标签等术语对于使用像 Neo4j 这样的图数据库至关重要，并且将使读者在本书的剩余部分受益匪浅。
- **Cypher 查询语言**：Neo4j 使用其自己的查询语言 Cypher 来高效遍历数据库。Cypher 对于在 Neo4j 中进行高效的查询、操作和关系匹配至关重要。
- **数据导入过程**：将数据导入 Neo4j 是数据分析过程中一个非平凡但重要的步骤。了解最佳实践以及哪些选项最适合特定情况，将确保最佳的导入性能和更快的数据洞察。

## 第 4 章

## Cypher 查询语言

## 简介

在本章中，我们将讨论 Cypher 查询语言。Cypher 是一种声明式图查询语言，允许对图数据库进行高效的查询和更新。它由 Neo4j 开发，用于查询 Neo4j 数据库。

Cypher 是开放且可自由使用的。Neo4j 通过将其贡献给一个名为 openCypher 的开源项目，努力使 Cypher 成为查询图数据库的标准。openCypher 项目旨在让更广泛的社区能够使用 Cypher 查询语言。

以下是一个简单的 Cypher 查询示例：

```
MATCH (a:Person)-[r:LIKES]->(b:Person)
WHERE a.name = 'Carl'
RETURN b.name
```

在此查询中，我们返回关于“Carl”喜欢的人的数据。我们首先锚定到名为“Carl”的人物节点，然后根据“LIKES”关系扩展到其他人，并返回这些人的名字。

## 结构

在本章中，我们将涵盖以下主题：

- Cypher 路径查找查询的基础（MATCH、WHERE、RETURN）
- 高级 Cypher 路径查找查询（COLLECT、CONTAINS、EXISTS）
- 包括节点的关系计数（或“度”）
- 生成 GDS 投影
- 在共享共同属性的节点之间创建“相似”关系
- Cypher 查询“解释”计划和取消长时间运行的查询

## Cypher 查询的关键元素

让我们回顾一下 Cypher 查询的一些关键元素：

- **节点**：这些是图的实体，在 Cypher 中用括号括起来表示，括号后跟分号和节点标签名称，例如 `(:Person)`。它们以键值对的形式保存属性。
- **关系**：关系显式地连接节点，并且可以像节点一样包含属性。在 Cypher 中，这些用方括号和破折号以及大于号（`>`）或小于号（`<`）来表示方向，例如 `(p1:Person)-[r:CONNECTED_TO]->(p2:Person)`。
- **MATCH 子句**：这与 SQL 中的 `SELECT` 语句有些相似。此子句匹配您正在搜索的节点和关系的模式。
- **RETURN 子句**：指定从查询返回的数据。MATCH 子句识别要匹配的模式，但 RETURN 子句指定应返回模式的哪些元素。
- **WHERE 子句**：用于在查询中根据特定条件过滤数据。这类似于使用 SQL 过滤数据。一旦 MATCH 子句定义了要搜索的模式，WHERE 子句就会通过仅过滤具有特定属性的模式来限制搜索结果。**注意**：最佳实践是在 WHERE 子句中使用的任何节点或关系属性上设置索引，以提高查询性能。
- **LIMIT 子句**：此子句将限制响应的数量，以确保事务不会使服务器不堪重负。这类似于其他语言中的其他限制函数，例如 `head()`、`TOP 100` 等。

## Cypher 入门

在本节中，我们将开始基于上一章加载的数据编写 Cypher 查询。虽然 Cypher 直观易读，但我们建议您将 Cypher 查询复制并粘贴到您自己的 Neo4j 浏览器中，以跟随本节内容。阅读 Cypher 代码并可视化查询结果将大大帮助您熟练掌握 Cypher。

## 使用 Cypher 查询个人数据

在本节中，我们将逐步讲解查询。首先，让我们根据上一章加载的数据，匹配“Individual”的模式。创建此数据的查询也可以在本章相关的 Jupyter Notebook 中找到。

一旦我们匹配到“Individual”标签并将所有这些节点分配给变量 `n1`，接下来让我们过滤这些结果，仅返回名称等于“Mitch”的节点。完成后，我们返回 `*` 或所有匹配的模式。我们还将结果限制为 25，以防有许多节点符合此条件。在这种情况下，只有一个节点匹配此模式，并如下图所示返回：

```
1 MATCH (n1:Individual)
2 WHERE n1.name = 'Mitch'
3 RETURN *
4 LIMIT 25
```

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_88_0.png)

**图 4.1：** *根据 WHERE 子句返回单个节点*

接下来，我们可以再次匹配“Individual”标签，并返回数据库中所有个人的计数以及所有个人姓名的逗号分隔列表。

首先，我们匹配一个 Individual，然后使用 Cypher 函数 `count()` 和 `collect()` 来聚合模式的结果。如您所见，我们可以通过使用 `count(n)` 来计算变量 `n` 中的节点数量。要收集这些节点上每个节点的“name”属性，我们必须指定我们想要收集的 `n` 节点上的哪个属性。在这种情况下，我们收集 `n.name` 属性。

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_89_0.png)

**图 4.2：** *返回匹配此模式的所有个人的集合*

作为此个人网络的一个简单说明，让我们返回这些节点之间的所有“FRIEND_OF”关系。首先，我们匹配我们感兴趣的模式。在这种情况下，我们将变量 `r` 分配给 FRIEND_OF 关系，并使用 `*` 从 MATCH 子句返回所有内容。请注意，在此示例中，我们在关系子句中没有使用方向箭头。虽然您可以使用方向箭头，但“FRIEND_OF”的方向对于“MATCH”子句并不重要。Neo4j 在底层需要存储方向，但它不需要在 Cypher 查询中指定：

```
1 MATCH (n1:Individual)-[r:FRIEND_OF]-(n2:Individual)
2 RETURN *
```

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_90_0.png)

**图 4.3：** 个人网络

最后，可以从 MATCH 模式生成数据表。在下面的示例中，我们可以看到方向组件被添加到了“FRIEND_OF”关系中，这防止了模式在 Cypher 响应中被重复。此外，我们使用 Cypher 函数 `type()` 来指定关系的类型，这在可能使用多种关系类型的情况下非常有帮助。

连接节点，例如，`REFERRED_BY`、`NEIGHBOR_OF`、`SENT_MESSAGE_TO`：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_91_0.png)

**图 4.4：** *使用 Neo4j Cypher 的数据表示例*

## 使用 Cypher 查询食谱数据

要开始查询食谱数据，我们必须首先确保连接到的是 `recipe` 数据库，而不是 `neo4j` 数据库。在下图中，你可以使用用户界面手动选择 `recipe` 数据库。或者，你也可以使用 Cypher 通过 `:use recipe` 命令来指定数据库名称：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_92_0.png)

**图 4.5：** 连接到 `recipe` 数据库

让我们看看所有玉米面包的食谱。我来自美国东南部地区，玉米面包多年来一直是我饮食的主食。与用小麦粉制作的面包不同，玉米面包主要由玉米粉制成，这是一种由干玉米/玉蜀黍磨成的面粉。玉米面包通常作为配菜与炸鸡、辣椒或感恩节火鸡等餐食一起食用。玉米面包呈金棕色，触感易碎。它的味道可以是甜的，也可以是咸的——但我更喜欢它像蛋糕一样甜。

首先，在我们搜索这个字符串以查找玉米面包食谱之前，我们需要在属性 `Recipe_Title` 上设置一个索引。索引是提高数据检索查询性能的关键特性。如果没有索引，查询可能必须扫描数据库中的每个节点来搜索请求的属性，随着数据规模的增长，这变得越来越不切实际。

```
cypher
CREATE INDEX Recipe_Title IF NOT EXISTS FOR (n:Recipe) ON (n.Recipe_Title)
```

接下来，在运行任何需要此索引的查询之前，确保索引已完全填充。使用 `SHOW INDEX` 命令确保索引已完全填充：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_93_0.png)

**图 4.6：** 显示索引

一旦索引显示状态为 `ONLINE`，则运行以下查询以识别 100 个食谱标题中包含单词 `cornbread` 的食谱：

```
1 MATCH (r:Recipe)
2 WHERE r.Recipe_Title CONTAINS 'cornbread'
3 RETURN *
4 LIMIT 100
```

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_94_0.png)

**图 4.7：** *玉米面包食谱 - 限制为 100 个*

我们现在可以检查一下标题中包含 `cornbread` 的食谱的确切数量：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_95_0.png)

**图 4.8：** *返回标题中包含 cornbread 的食谱数量*

这个数据库中有 8,688 个制作玉米面包的食谱。看来喜欢玉米面包的不止我一个人！接下来，让我们看看其中一个食谱的制作步骤和配料：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_95_1.png)

**图 4.9：** *显示其中一个玉米面包食谱的制作步骤和配料*

正如我们所看到的，这个食谱要求使用“sharp cheese”作为配料之一。此外，这个食谱的制作步骤有点有限。让我们重写这个查询，请求一个至少有 500 个字符（更多制作步骤）以及使用不同类型的奶酪（不是“sharp cheese”）的食谱：

```
gds.set_database('recipe')
```

```
gds.run_cypher("""
MATCH (recipe)-[r:USES]->(i:Ingredient)
WHERE recipe.Recipe_Title CONTAINS 'cornbread'
    AND size(recipe.Directions) > 500
    AND i.Ingredient_Name <> 'sharp cheese'
RETURN recipe.Recipe_Title as Recipe_Title
, recipe.Directions as Directions
, collect(i.Ingredient_Name) as Ingredients
ORDER BY Recipe_Title
LIMIT 3
""")
```

| Recipe_Title | Directions | Ingredients |
|---|---|---|
| "first" skillet cornbread | heat oven to 400 degrees f, in 8 cast iron skillet over medium heat, cook bacon until crisp transfer to paper towels to drain crumble, remove all but 1 1/2 teaspoons bacon drippings, brush sides and bottom of pan with remaining drippings, place skillet in oven for 5 minutes, meanwhile, in medium bowl, stir together cornbread mix, mexicorn, jalapeno, egg, cheese, milk, and bacon until combined, spoon batter into heated skillet and bake 15 minutes, or until golden, trade the jalapenos and cheese for fillings that taste best with your summer feast, garlic lover stir 2oz shredded provolone cheese, 1tsp italian seasoning, and 1 clove minced garlic into batter until just combined, like it hot stir 2 oz diced or shredded pepper jack cheese, 1/2 teaspoons southwest chipotle seasoning like mrs dash, and 1 tsp whole mexican oregano, like mccormick, into batter until just combined, subtle more your style stir 2oz shredded gruyere cheese, 1tsp herbes de provence and 1/2 teaspoons seasoned pepper blend into batter until just combined | [egg, milk, corn, bacon, cheddar cheese, jalapeno pepper] |
| "hot" mexican cornbread | preheat oven to 400, brown and drain ground chuck, then add the salt and pepper seasoning along with chopped onion, cook slowly until ground beef and onion have cooked through, pour crisco in a 13 x 9inch cake pan and heat, when crisco is hot, pour about half into cornbread batter and mix, then pour about 1/2 of batter into pan, add your ground chuck and seasonings, then add your drained mexican corn, slice velveeta cheese to cover mixture, then add remaining cornbread batter, cook until golden brown allow to cool cut into squares | [batch, Velveeta cheese, salt, ground chuck, liquid, onion, corn] |
| "jiffy" roasted corn and jalapeno cornbread | melt butter in a saute pan, add the corn, onion and red pepper and saute on medium heat until some of the corn kernels start to turn golden brown, whisk egg, corn liquid, and cream together, stir into corn muffin mix with a fork, stir in diced jalapenos and cheddar cheese, quickly stir in hot sauteed corn and onion mixture, just mixing in slightly, pour into 8 x 8 buttered baking dish, bake at 350 for 15 minutes, remove cornbread, turn off oven, drizzle cornbread with honey and put back in hot oven for 5 minutes if you prefer not to use honey just bake for a total of 20 minutes, remove from oven and let stand for 10 minutes before serving, note you may want to use 1 1/2 cups frozen corn in place of the canned corn just use 1/4 cup milk in place of the 1/4 cup reserved corn liquid | [honey, heavy cream, red bell pepper, butter, egg, whole kernel corn, corn muffin, jalapenos, onion, cheddar cheese] |

**图 4.10：** 返回玉米面包食谱

在这个示例中，我们看到三个玉米面包食谱按字母顺序排序，这是通过使用 `ORDER BY` 子句实现的。我们还可以看到这些结果中的制作步骤更长，因为我们指定了 `size()` 必须大于 500 个字符。最后，我们使用 `gds.set_database()` 命令来指定针对 `recipe` 数据库运行查询。

这些食谱中有许多非常相似。在下一节中，我们将深入探讨一种量化食谱之间相似性的技术。

## 使用 Cypher 进行高级查询和数据操作

恭喜你完成了 Cypher 之旅的入门步骤！我们到目前为止涵盖的信息将为我们接下来讨论的主题提供基础构建模块。从本质上讲，图数据科学是研究图遍历和理解节点之间关系含义的学科。既然你已经了解了在 Cypher 中编写模式和返回属性的基础知识，你就能理解 Cypher 查询语言中更细微的差别，这将使你能够实现更强大的技术和算法。

### 高级过滤

与传统关系数据库一样，Neo4j 提供了许多过滤选项。`WHERE` 子句的工作方式与其 SQL 对应部分类似，用于根据满足特定条件的数据进行过滤。你可以使用以下运算符设置条件：

- =
- >
- <
- <>
- >=
- <=
- LIKE
- CONTAINS
- EXISTS

`AND`、`OR` 和 `NOT` 逻辑运算符可以在 `WHERE` 子句中使用，以组合或排除条件，为你的查询提供更大的灵活性。例如，你可能有一个当你需要根据多个条件的组合进行匹配时：

```
MATCH (n:Recipe)
WHERE n.Recipe_Title = 'broccoli casserole'
  AND (n.Recipe_ID < 10000
  OR n.Source = 'gathered')
RETURN n
LIMIT 25
```

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_98_0.png)

**图 4.11：** 基于多个条件进行过滤的示例

此外，你可能遇到需要匹配某些条件但排除其他条件的情况：

```
MATCH (n:Recipe)
WHERE n.Recipe_Title = 'broccoli casserole'
AND not n.Source = 'gathered'
RETURN n
LIMIT 25
```

在这个查询中，我们锚定在食谱标题为‘broccoli casserole’但食谱来源不等于‘gathered’的Recipe节点上。然后，我们返回符合此条件的前25个节点：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_99_0.png)

你可能会遇到需要根据部分列表或多个匹配项来过滤结果的情况。在本节中，我们将使用食谱数据库来过滤包含一系列食材的食谱。
让我们找一个同时包含杏仁和核桃的食谱。橱柜里各有一包，而且都是无盐的，目标是找到一个将这两种食材混合成烤制混合物的食谱。
在这个查询中，我们首先通过模式匹配将我们的食谱与食材进行匹配。接下来，我们过滤出食材名称是杏仁或核桃，并且食谱标题包含‘spice’一词的食材节点。一旦返回了初始模式，我们使用WITH关键字来收集此查询的结果，并将所有食材收集到一个名为‘ingredients’的列表中。最后，我们使用ALL()函数来确保目标食材都包含在收集到的食材列表中。提醒一下，查询末尾需要使用RETURN()来确定应返回匹配集的哪些元素。在这种情况下，我们返回一个数据集，并将结果限制为前10条记录。

```
MATCH (recipe:Recipe)-[:USES]->(i:Ingredient)
WHERE i.Ingredient_Name IN ['almonds', 'walnuts']
AND recipe.Recipe_Title CONTAINS 'spice'
WITH recipe, collect(i.Ingredient_Name) as ingredients
WHERE ALL(ingredient IN ['almonds', 'walnuts'] WHERE ingredient IN ingredients)
RETURN recipe.Recipe_Title as Recipe_Title, recipe.Directions as Directions, recipe.Link as Link
LIMIT 10
```

| Recipe_Title | Directions |
|---|---|
| "fall harvest spice cake" | "preheat oven to 375 degrees, grease and flour two 9 inch round baking pans" |
| "honey roasted spiced nuts recipe" | "preheat oven to 325f, line a baking sheet with parchment paper, combine all ingredients in a medium" |
| "lebanon's new mama spiced tea (ainar)" | "add spices to water use a tea ball, if you have one and bring to a boil, cover and simmer 15 minutes," |
| "no guilt spiced mixed nuts" | "preheat oven to 225 degrees f 110 degrees c line a baking sheet with waxed paper, mix brown sugar" |
| "spiced nuts" | "preheat oven to 300, combine egg white and water, mix nuts and toss in egg white to coat, mix sugar" |

**图 4.13：** 香料坚果查询的结果

‘honey roasted spiced nuts recipe’听起来很美味。让我们看看所有涉及的食材：

```
MATCH (n:Recipe) WHERE n.Recipe_Title = "honey roasted spiced nuts recipe" RETURN n
```

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_101_0.png)

**图 4.14：** *蜂蜜烤香料坚果食谱*

## 度函数

度函数是一种捕获节点入度和出度关系数量的方法。例如，下面的食谱图示具有6的出度。如你所见，有6条关系从源节点出发并指向目标节点。度函数可分为三类：

- **出度：** 这是从源节点离开的关系总数
- **入度：** 这是指向源节点的关系总数（在以下示例中为零）
- **度：** 入度和出度关系的总数

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_102_0.png)

**图 4.15：** *一个出度为6的节点图示*

接下来，让我们编写Cypher代码来确定‘recipe’数据库中每个食谱的度。为此，我们将使用SIZE()函数来表示匹配模式中包含的模式数量。我们将命令限制为仅包含Recipe_Title中包含‘cornbread’一词的节点，以减少查询响应时间：

```
MATCH (recipe)-[r:USES]->(i:Ingredient)
WHERE recipe.Recipe_Title CONTAINS 'cornbread'
WITH recipe, apoc.node.degree(recipe) as degree
SET recipe.degree = degree
```

我们现在有了每个玉米面包食谱的节点度。在下图中，我们可以看到度最高且食材数量最多的食谱：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_103_0.png)

**图 4.16：** *食材数量最多的食谱*

要发现这个食谱，我们可以使用以下cypher查询：

```
MATCH (r:Recipe)
WHERE r.degree is not null
WITH max(r.degree) as max_degree
MATCH (r:Recipe)-[u:USES]->(i:Ingredient)
WHERE r.degree = max_degree
RETURN r,u,i
```

在这个查询中，我们首先匹配包含degree属性的食谱。接下来，我们使用`max()`函数来发现哪个节点的度最高。一旦我们知道最大度，我们就将其与度等于最大度的食谱进行匹配，并扩展到所有连接的食材。最后，我们返回食谱（变量r）、食材（变量i）以及两个节点之间的关系（变量u）。

## 图投影

Neo4j中的图投影以针对图算法执行优化的格式表示存储的图数据。类似于在关系数据库中创建“视图”，图投影由Neo4j **图数据科学（GDS）**库创建和管理。

虽然原生图模型对于图遍历和分析很高效，但这种存储方法对于执行许多图算法来说并不总是最高效的。例如，许多图算法需要知道每个节点的度（回想一下，这是连接到节点的关系数量）。图投影以更利于算法的格式存储在内存中，例如邻接矩阵。

Neo4j提供两种类型的图投影方法：

- **原生图投影**：这些使用现有的图结构和标签，是计算效率最高的投影方法。
- **Cypher投影**：这些为用户提供了灵活性，可以定义要推送到内存的节点和关系的特定模式。

首先，让我们使用食谱数据库模式来说明原生投影方法。如你所见，我们需要设置投影的名称，然后是节点类型/标签，最后是分析中要包含的关系：

```
CALL gds.graph.project(
  'recipeGraph', // 图投影的名称。
  ['Recipe', 'Ingredient'], // 要包含的节点标签。
  {USES: {orientation: 'UNDIRECTED'}} // 要包含的关系类型。
);
```

当我们运行这个图投影时，我们可以看到230万个节点和2100万条关系被传递到图数据科学内存中：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_105_0.png)

**图 4.17：** *图投影命令的输出*

接下来，让我们看看Cypher投影方法。同样，第一行设置投影的名称。第二行使用Cypher指定投影中要使用的节点。第三行使用Cypher表示用于投影的完整模式。
如你所见，这种方法非常灵活，因为你可以编写Cypher查询来匹配你想要分析的特定模式。然而，这种方法有其局限性，包括无法指定‘UNDIRECTED’，这对于某些图算法很重要，我们将在后面的章节中看到。此外，这种方法在计算上不如原生投影方法高效，因此，根据数据库的大小/规模，可能不适合你的分析：

```
MATCH (r1:Recipe)-[:USES]->(i:Ingredient)<-[:USES]-(r2:Recipe)
WITH gds.graph.project('projectedGraph', r1, r2) AS g
WHERE r1.degree is not null
  AND r2.degree is not null
RETURN
  g.graphName AS graph, g.nodeCount AS nodes,
  g.relationshipCount AS rels
```

通过这种灵活的方法，我们现在可以将图投影限制为仅包含具有degree属性的食谱。如下图所示，这显著减小了图投影的大小，仅包含6208个节点：

| graph | nodes | rels |
|---|---|---|
| "projectedGraph" | 6208 | 27283918 |

**图 4.18：** *图投影命令的输出*

Cypher投影方法在只需要推送图的一个子集的情况下可以成为一个有用的工具

## 创建 SIMILAR_RECIPE 关系

在本节中，我们将比较各种食谱的配料，并在相似的食谱之间创建新的关系。对于每个食谱，我们将能够量化相似配料的数量。

首先，我们需要创建一个图投影，以便我们可以使用 Jaccard 相似度算法来查找相似的食谱。该算法基于共享属性的交集来计算节点之间的相似性。在食谱数据的情况下，食谱的相似性将基于共享配料的数量来计算。在本例中，我们将使用 Cypher 投影方法，作为限制推送到内存的数据量的一种手段。

在以下查询中，我们创建一个名为‘cornbreadGraph’的图投影，仅投影食谱标题中包含‘cornbread’一词的食谱。回想一下，我们设置了包含‘cornbread’一词的食谱的度，并在属性‘degree’上设置了索引。我们将使用此属性来限制图投影中返回的节点数量。此外，我们将仅限于度大于 10 的食谱，以进一步降低本示例的计算复杂性。

请记住，为查询 WHERE 子句中使用的属性建立索引非常重要。**如果您忘记为这些属性建立索引，那么 Neo4j 数据库可能会崩溃**，因为数据库需要搜索每个节点标签以查找列出的属性：

```
CALL gds.graph.project.cypher(
  ‘cornbreadGraph’,
  ‘MATCH (r:Recipe) WHERE r.degree > 10 RETURN id(r) AS id’,
  ‘MATCH (r1:Recipe)-[:USES]->(i:Ingredient)<-[:USES]-(r2:Recipe)
   WHERE r1.degree > 10 AND r2.degree > 10
   RETURN id(r1) AS source, id(r2) AS target’
);
```

```python
gds.run_cypher("""
CALL gds.graph.project.cypher(
    'cornbreadGraph',
    'MATCH (r:Recipe) WHERE r.degree > 10 RETURN id(r) AS id',
    'MATCH (r1:Recipe)-[:USES]->(i:Ingredient)<-[:USES]-(r2:Recipe)
     WHERE r1.degree > 10 AND r2.degree > 10
     RETURN id(r1) AS source, id(r2) AS target'
);
""")
```

| nodeQuery | relationshipQuery | graphName | nodeCount | relationshipCount |
| :--- | :--- | :--- | :--- | :--- |
| MATCH (r:Recipe) WHERE r.degree > 10 RETURN id(r) AS id | MATCH (r1:Recipe)-[:USES]->(i:Ingredient)<-[:USES]-(r2:Recipe) WHERE r1.degree > 10 AND r2.degree > 10 RETURN id(r1) AS source, id(r2) AS target | cornbreadGraph | 1230 | 3933770 |

**图 4.19：** 玉米面包食谱相似性的 Cypher 投影

在此投影中，有 1230 个食谱节点和 3,933,770 个与其他食谱节点的关系。大量的关系是由于共享配料数量众多。在编写投影之前计算节点数量非常有帮助，以确保投影不会比预期大得多。在这种情况下，可以通过以下查询完成：

```
MATCH (r1:Recipe)-[:USES]->(i:Ingredient)<-[:USES]-(r2:Recipe)
WHERE r1.degree > 10
  AND r2.degree > 10
  AND id(r1) < id(r2)
RETURN count(distinct r1) as Recipe_Count
```

此查询返回响应：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_109_0.png)

**图 4.20：** *满足条件的食谱总数的查询响应*

现在我们有了所有包含‘cornbread’一词且配料超过 10 种的食谱的图投影，让我们运行 Jaccard 相似度算法，根据它们的共享配料来发现非常相似的食谱。简而言之，该算法计算共享共同连接的两个节点之间的重叠/成对相似性。要了解更多关于该算法的信息，您可以参考 Neo4j 文档：[https://neo4j.com/docs/graph-data-science/current/algorithms/node-similarity/](https://neo4j.com/docs/graph-data-science/current/algorithms/node-similarity/)。以下代码利用了我们创建的‘cornbreadGraph’投影。我们设置了一个参数 similarityCutoff 为 90%。这意味着 SIMILAR_TO 关系将仅在源食谱的共享配料数量大于或等于目标食谱相同配料的 90% 时，通过将一个食谱连接到另一个食谱来创建。如果食谱共享大于或等于 90% 的相同配料，则会在食谱之间创建新的关系，并在关系上设置属性‘similarity’以指定匹配百分比：

```
CALL gds.nodeSimilarity.write(‘cornbreadGraph’, {
  writeRelationshipType: ‘SIMILAR_TO’,
  writeProperty: ‘similarity’,
  similarityCutoff: 0.90
})
YIELD nodesCompared, relationshipsWritten;
```

一旦创建了 SIMILAR_TO 关系，我们就可以查询其中的一些食谱。这不会返回所有相似或在同一社区/集群中的食谱，但将有助于我们进行视觉检查。我们可以运行此查询以更仔细地查看结果：

```
MATCH p=()-[r:SIMILAR_TO]->() RETURN p LIMIT 25
```

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_111_0.png)

**图 4.21：** *SIMILAR_TO 关系的图示*

看起来我们有一个由名为‘mexican cornbread’和‘jalapeno cornbread’的相似玉米面包食谱组成的小型集群/社区。如您所见，Neo4j 通过算法识别相似性的能力可以通过整合数据库中的相似记录为您节省大量的时间和精力。在后面的章节中，我们将探讨‘实体解析’的主题，它同样接受一组相似的节点，并寻求整合为一个主实体。让我们更仔细地看看这些相似食谱中的配料。这可以在 Neo4j 浏览器中通过选择食谱节点，然后点击工具提示中的‘expand’选项来完成：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_112_0.png)

**图 4.22：** 检查相似玉米面包食谱之间的共享配料

看起来许多这些墨西哥辣椒/墨西哥玉米面包食谱使用了以下配料的组合：

- 墨西哥辣椒
- 黄玉米粉
- 鸡蛋
- 奶油状
- 苏打水
- 洋葱
- 植物油
- 糖

如您所见，一些食谱使用了甜椒、灯笼椒或碎肉，但并非所有食谱都使用。这就是为什么我们看到相似度测量值从 90% 到 100% 不等。并非所有食谱都使用相同的配料，但相似的食谱使用相似的配料是有道理的。

## 取消长时间运行的查询

虽然 Neo4j 效率极高，但您可能会遇到长时间运行的查询，并且需要取消这些查询。您可以使用 show transactions 或在 Neo4j 浏览器或 Cypher Shell 中使用 :queries 来查看当前正在运行的查询。这将返回所有活动查询、开始时间、使用的 CPU 以及其他有用信息：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_113_0.png)

**图 4.23：** *显示活动运行的查询*

要终止或取消长时间运行的查询，您可以使用 dbms.killQuery(queryId) 命令，并插入从 CALL dbms.listQueries() 命令中发现的 queryId。在 Neo4j 中取消查询是一个协作操作，查询会定期检查是否应该停止。然而，某些操作可能在相当长的时间内对终止请求没有响应。因此，最好监控查询性能，在执行前优化查询，并管理数据库资源以尽量减少查询取消的必要性。

如果您尝试取消查询但没有成功，那么您也可以重启数据库。重启数据库会清除临时状态、重置连接并允许新配置生效，这将有效解决长时间运行的查询问题。如果您在服务器上运行 Neo4j 并且具有管理员权限，那么您可以使用 neo4j restart 命令。如果您从浏览器运行 Neo4j，那么您可以点击此重启按钮：

## 在执行前解释查询

在任何数据库管理系统（包括Neo4j）中，在执行查询前先解释它是一个良好的实践。这能让你在运行查询之前，深入了解数据库服务器计划的操作。这使你能够优化查询性能，并预测对数据库系统的影响。

在Neo4j中，你可以在Cypher查询前添加‘EXPLAIN’，以获取数据库执行计划的详细分解，而无需实际执行查询的开销。这将提供一个执行策略，告诉你检索数据的计划，包括查询将触及的节点、关系和属性：

**图4.25：** *‘EXPLAIN’ Cypher查询功能示意图*

类似地，‘PROFILE’命令也提供执行计划。然而，‘PROFILE’更进一步，它执行查询并提供每个阶段的数据库统计信息：

```
PROFILE MATCH (r1:Recipe)-[:USES]->(i:Ingredient)<-[:USES]-(r2:Recipe)
    WHERE r1.degree > 10
        AND r2.degree > 10
        AND id(r1) < id(r2)
RETURN *
LIMIT 100
```

在像Neo4j这样的图数据库中，解释和分析查询是关键操作，因为在遍历关系时存在指数级增长的可能性。理解查询路径和数据库命中次数将帮助你避免无意中执行可能消耗大量资源并可能需要重启数据库的查询。

## 结论

本章作为深入掌握Neo4j图数据库查询语言Cypher的指南。本章介绍了Cypher查询的基本组成部分，如节点、关系、属性，以及关键子句如**MATCH**、**RETURN**、**WHERE**和**LIMIT**。本章提供了许多实用技巧和应用。本章建议利用属性来加速查询性能，并使用食谱数据集来说明如何实际实施这些解决方案。涵盖了高级技术，例如使用degree函数来理解连接到节点的关系数量。此外，还介绍了图投影及其重要性，作为高效执行图算法的一种方式。介绍了原生投影和Cypher投影，以及各自的优缺点。本章还探讨了基于Jaccard相似性算法在食谱数据集中创建相似食谱之间的关系，强调了图数据库在识别模式和相似性方面的强大能力，这些在传统关系数据库中通常极难发现。无论你是刚开始使用Cypher的初学者，还是希望加深对Neo4j理解的人，本章都提供了精通查询和操作图数据库所需的基础知识和实践技能。在下一章中，我们将深入探讨图可视化，它在向利益相关者传达数据结构和见解以及辅助探索性分析方面发挥着至关重要的作用。

## 要点回顾

- **Cypher查询**：Cypher是Neo4j的强大查询语言，理解路径查找查询的基本组成部分，如**MATCH**、**RETURN**、**WHERE**和**LIMIT**，是查询图数据库的基础。
- **利用节点和关系的属性**：优化查询性能对于图数据库项目的成功至关重要。如果你正确地为数据库属性建立索引，那么你将能够比不包含索引时快几个数量级地运行查询。节点和关系都可以存储属性，然后可以对这些属性进行索引。
- **理解GDS投影**：GDS投影和Cypher投影都是有效图分析的基础。理解每种方法的差异、优点和缺点将使你能够进行有效且高效的图分析。
- **创建“相似”关系**：本章探讨了使用Jaccard相似性算法创建相似关系，并强调了原生图数据库发掘模式的能力，这些模式在传统数据库中具有挑战性（且常常是不可能）检测到的。
- **查询管理**：Cypher查询的“解释”计划以及取消长时间运行查询的能力，将使你能够管理和优化查询性能。

# 第5章

## 可视化图网络

## 引言

数据可视化在数据科学中扮演着关键角色。它帮助我们将数据的复杂维度转化为易于理解、消化和可操作的见解。在本章中，我们将通过结合Python的多功能编程能力和Neo4j的图数据建模，深入探索复杂图数据的可视化之旅。无论你是数据可视化艺术的初学者还是经验丰富的专业人士，本章旨在提供一份全面的指南，帮助你驾驭图数据表示的复杂性。这些可视化将从复杂数据中产生有意义的叙述，以加深理解并增强决策能力。

## 结构

在本章中，我们将涵盖以下主题：

- 设置Neo4j Bloom
- 在Bloom中保存Cypher查询
- 格式化Bloom可视化
- Bloom中基于规则的格式化
- 从Bloom导出CSV
- Power BI数据导入
- Power BI图可视化

## 使用Bloom进行图可视化

在我们探索图可视化时，最直观和有效的工具之一是Neo4j Bloom。这是一个最先进的图探索工具，使我们能够可视化和调查存储在Neo4j中的数据。Neo4j Bloom提供了一个引人入胜的用户界面，并使用户能够把握全局。Neo4j对技术和非技术受众都具有吸引力，因为它在视觉上吸引人的用户界面中支持点击查询功能以及复杂的Cypher查询。

Neo4j Bloom随Neo4j Desktop版本免费提供。如果你的组织需要Neo4j Server，那么你需要一个许可证密钥才能使用Neo4j Bloom。

在本节中，我们将逐步介绍打开Bloom、使用其功能与Neo4j数据交互，以及自定义节点和关系上的功能以使可视化尽可能吸引人的过程。

## 设置Neo4j Bloom

Neo4j Bloom的设置过程与Neo4j Browser类似，旨在用户友好且简单。Bloom是Neo4j Desktop和Neo4j Aura套件的一部分，因此无需额外安装。只需点击**Open**下拉菜单并选择**Neo4j Bloom**：

**图5.1：** *打开Neo4j Bloom*

首先，我们需要导航到正确且对应的数据库进行分析。在本节中，我们将使用食谱数据库。这要求我们导航到Bloom主页，使用以下步骤选择食谱数据库：

1. 点击左上角的**Settings**按钮。
2. 点击`neo4j`返回Bloom主页。
3. 从可用数据库列表中选择`recipe`。
4. 选择**Create**，然后选择‘**Blank Perspective**’。
5. 打开新创建的透视图：

**图5.2：** 步骤1和2：返回Bloom主页

从下拉菜单中选择recipe。这将把Bloom切换到食谱数据库，而不是指向名为neo4j的数据库：

**图5.3：** 步骤3：从数据库列表中选择recipe

点击**Create**按钮生成一个新的空白透视图：

## 在 Bloom 中保存 Cypher 查询

接下来，我们将保存一个 Cypher 查询，以便在空白画布上呈现网络图。虽然 Neo4j Browser 允许用户通过简单点击快速匹配与给定标签关联的前 25 个节点，但 Bloom 需要一个初始 Cypher 查询来启动数据探索过程。为说明这一点，让我们使用以下与玉米面包相关的 Cypher 查询：

```
MATCH (recipe)-[r:USES]->(i:Ingredient)
WHERE recipe.Recipe_Title CONTAINS 'cornbread'
  AND size(recipe.Directions) > 500 //only include recipes with decent, lengthy directions
  AND i.Ingredient_Name <> 'sharp cheese' //exclude sharp cheese recipes
RETURN *
LIMIT 1000 //limit the number of results
```

现在，我们将把这段 Cypher 代码作为**已保存的 Cypher** 搜索短语添加。这将允许我们在 Bloom 画布上渲染查询结果：

**图 5.6：** 点击“已保存的 Cypher”以在 Bloom 中返回图可视化

在 **Saved Cypher** 面板中保存 Cypher 查询后，返回到 Bloom 的空白画布。你会在页面左上角看到一个搜索栏。选择 **Return Cornbread** 选项：

**图 5.7：** *选择 Bloom 已保存的查询，“Return Cornbread”*

选择你的 Cypher 查询后，点击 Enter，你将看到查询结果出现在 Bloom 中。

## 格式化你的 Bloom 可视化

一旦可视化出现在 Bloom 的空白画布上，你会注意到节点是空白的圆圈。我们可以更改：

- 这些圆圈中出现的图标
- 基于节点属性值的圆圈大小
- 基于关系属性的关系线宽度
- 关系线的颜色

首先，我们可以通过选择一个**图标**来解释节点标签，从而更改圆圈中出现的图标。在右下角，点击“展开”按钮以显示右侧面板。接下来，选择你想要设置样式的节点。最后，点击图标下拉菜单，输入一个图标的名称来解释你的节点标签，然后选择该图标：

**图 5.8：** 使用节点图标为 Bloom 设置样式

除了用有用的图标标记节点外，Bloom 还允许你在节点上包含文本。首先，选择 **Text** 下拉菜单。接下来，选择要填充到节点上的节点属性。在以下示例中，我们使用 **Ingredient Name** 属性显示在 Ingredient 节点上：

我们还可以根据节点标签更改节点的大小。例如，在这种情况下，可能适合减小 Ingredient 节点的大小，而不是 Recipe 节点的大小，因为每个食谱包含多种成分：

**图 5.10：** 减小 Bloom 中节点的大小

## Bloom 中基于规则的格式化

Neo4j Bloom 使用户能够使用基于规则的格式化来表示图数据，并根据特定标准或条件自定义图的外观。随着图的规模和复杂性增长，识别特定类型的节点会变得繁琐。在图 5.10 中，我们已经可以看到识别我们最感兴趣的节点可能有多困难。通过使用基于规则的格式化来突出显示差异、数据模式和见解，我们可以引导用户的视线和注意力到图中最有意义的部分。

如果你导航到 **Rule-based** 部分，你可以选择你想要设置规则的属性。然后，该规则可以更改节点的大小或颜色。在图 5.11 中，我们将连接数（“度”）超过 10 个的节点大小增加到原始节点大小的四倍。这将使具有多种成分的节点在页面上凸显出来：

**图 5.11：** *Bloom 中基于规则的大小调整示例*

类似地，我们可以添加另一个规则，根据特定条件为节点着色。在以下示例中，我们突出显示包含 **mexican** 一词的食谱，以帮助我们准确定位我们最感兴趣的实验类型：

**图 5.12：** Bloom 中用于颜色格式化的字符串搜索示例。如果标题包含单词 mexican，则节点被着色为绿色

## 在 Bloom 中使用展开和场景操作扩展节点

Bloom 最有用的功能之一是能够扩展节点以探索数据，并逐步发现数据中的新连接。以下是步骤：

1. 按住键盘上的 Ctrl 键并选择一些节点。
2. 通过右键单击并选择 **Dismiss Other Nodes** 来减少画布上的节点数量：

**图 5.13：** 在 Bloom 中忽略其他节点

现在画布上只有少数节点，我们可以再次选择所有节点，右键单击，然后导航到 **Expand → USES** 关系。这将通过扩展 **USES** 关系，从食谱节点扩展到所有成分：

**图 5.14：** *在 Bloom 中扩展节点*

如下图所示，可视化现在显示了每个食谱中涉及的所有成分。通过这种手动探索，我们可以了解到食谱中共享的一些成分：

- 洋葱
- 辣椒
- 切达奶酪
- 盐
- 牛奶
- 鸡蛋

**图 5.15：** *扩展的墨西哥玉米面包食谱节点*

场景操作将把这种手动探索更进一步。它们允许我们使用 Cypher 来控制画布上返回的模式。这在较大的图中非常强大且有用，因为一个节点可能连接到数百或数千个其他节点。场景操作使我们能够精确控制节点的扩展。

创建场景操作的第一步是导航到 **Saved Cypher** 下拉菜单，选择 **Scene Actions**，然后选择 **Add Scene Action**：

**图 5.16：** *在 Bloom 中创建新的场景操作*

让我们编写一个场景操作，仅扩展并返回两个食谱之间的共享成分。这在我们不想通过扩展所有连接节点而使可视化变得杂乱的情况下很有用。我们只想返回节点之间存在共享信息的数据。一旦添加了这个场景操作，我们将能够点击扩展以仅查看共享成分：

**图 5.17：** *返回所选节点之间共同连接的场景操作*

我们现在可以通过按住 Ctrl 键并选择每个节点来突出显示我们想要查看共同成分的两个或更多食谱。接下来，右键单击节点并选择我们的新场景操作。

## 使用 Power BI 进行可视化

Power BI 是 Microsoft 推出的一款出色的商业智能（BI）工具。虽然 Power BI 的图可视化工具包在某些方面有所欠缺，但该工具的优点往往大于缺点。

Power BI 不支持与 Neo4j 数据库的动态 API 连接，这意味着数据必须首先导出为 CSV，然后才能导入到 Power BI。然而，许多组织已经在其技术栈中安装了 Power BI，这使得它成为一个直接的架构决策——尤其是在开发的概念验证阶段。

首先，我们需要创建一个图数据集。你可以从 Bloom 导出 **Return Cornbread** 命令的结果，或者使用本书相关章节参考信息中包含的 Excel 文件：

## 结论

在本章中，我们探讨了 Neo4j Bloom 作为无缝集成的商业智能工具与 Neo4j 图数据库交互的各个方面。我们从设置 Bloom 浏览器、配置节点和关系样式开始，进而整合 Cypher 查询和场景操作，以最大化该工具作为探索性数据洞察机制的效用。
本章还重点介绍了 Bloom 的其他功能，例如导出为 CSV 方法，该功能使我们能够导出分析结果，并与他人分享或导入到其他可视化工具（如 Power BI）中。

超越 Bloom，本章还探讨了图数据与 Power BI 的集成。我们逐步介绍了安装 Power BI、导入数据的过程，并展示了图数据与市场上最常用的商业智能工具之一 Power BI 之间的协同效应。

总而言之，本章全面介绍了 Neo4j Bloom 和 Power BI 作为图数据科学探索机制的功能。图可视化在向利益相关者解释以图格式存储数据所带来的价值和益处方面发挥着重要作用。

在下一章中，我们将探讨图数据库与大语言模型（LLMs）之间的关系，以此作为丰富现有图数据并拓展从数据中提取有意义洞察的可能性边界的一种方式。

## 要点回顾

- **在 Bloom 中利用 Cypher 查询和场景操作：** 我们探讨了在 Bloom 中整合 Cypher 查询和场景操作，展示了该工具在探索性图分析中的有效性和实用性。
- **导出为 CSV 功能：** Bloom 的一个关键功能——导出为 CSV 被重点介绍，以展示其共享分析结果的能力以及与 Power BI 等其他可视化工具的兼容性。
- **与 Power BI 集成：** 探讨了图数据与 Power BI 的集成，以说明将图数据科学融入商业智能领域的机会。

# 第 6 章

## 使用 ChatGPT 丰富 Neo4j 数据

## 简介

ChatGPT 由 OpenAI 于 2022 年首次发布。它是一个大语言模型（LLM）。自然语言处理（NLP）多年来一直是数据科学的一个重要分支，而 ChatGPT 的发展被业内许多人视为 NLP 模型效能的一个转折点。
虽然存在许多其他 LLM 模型（例如 Google 的 Bard），并且还有更多模型正在开发中，但本章我们将专注于 ChatGPT，以说明我们如何利用这些出色的新工具来丰富现有数据，并将数据存储在 Neo4j 中。
使用 ChatGPT 丰富数据具有广泛的影响。在数据驱动决策的时代，ChatGPT 可以帮助释放数据中尚未开发的潜力。它能够理解你的文本提示、生成新数据、提供代码帮助你评估数据、增强基于文本的数据，以及更多其他能力。这种数据转换能力为许多行业和研究领域开辟了新的可能性。例如，从丰富数据中获得的洞见可以揭示隐藏的模式和关联，从而有助于做出更具战略性的决策。

## 结构

在本章中，我们将涵盖以下主题：

- 学习 ChatGPT 基础知识
- 将 Neo4j 数据库导入 Neo4j Aura
- 专利数据集的探索性数据分析
- 在 Python 中使用 ChatGPT API 丰富数据
- 创建专利摘要的向量嵌入
- 减小向量嵌入的大小以便在 Python 中使用 Plotly 进行可视化

## ChatGPT 入门

开始使用 ChatGPT 最简单的方法是使用浏览器版本：[https://chat.openai.com/](https://chat.openai.com/)。登录后，在聊天窗口中输入消息并按 *Enter*。ChatGPT 会保存你的对话，以便你日后可以继续：

正如我们在回复中看到的，我们需要首先向 OpenAI 请求一个 API 密钥。我们也可以询问 ChatGPT 如何完成此操作的步骤。然而，由于 ChatGPT 是在 2021 年底之前的数据上训练的，我们有时需要通过 Google/Bing 搜索来补充：

我想在 Python 和 ChatGPT 之间建立一个 API 连接。你能帮我编写 Python 代码吗？

当然！我很乐意帮助你建立 Python 和 ChatGPT 之间的 API 连接。为此，我们可以使用 Python 中的 `requests` 库与 OpenAI 提供的 API 进行交互，以访问 ChatGPT。

在继续之前，请确保你已安装 `requests` 库。如果尚未安装，你可以在终端或命令提示符中运行以下命令进行安装：

```bash
pip install requests
```

安装 `requests` 库后，你可以使用以下 Python 代码向 ChatGPT 发送 API 请求：

```python
import requests

def get_chatgpt_response(prompt):
    # 将 'your-api-key' 替换为你从 OpenAI 获取的实际 API 密钥
    api_key = 'your-api-key'

    # 定义 API 端点
    api_url = 'https://api.openai.com/v1/chat/completions'

    # 设置包含 API 密钥的请求头
    headers = {
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {api_key}'
    }
```

**图 6.2：** *来自 ChatGPT 的包含 API 说明的响应*

要创建一个新的密钥以直接从我们的 Python Jupyter Notebook 与 ChatGPT 通信，请导航到以下链接：[https://platform.openai.com/account/api-keys](https://platform.openai.com/account/api-keys)。你可能还需要注册并支付费用，API 才能正常工作：

## 在 Aura DB 中导入数据库

在本示例中，我们将导入一个由以下文章提供的 Neo4j 数据库转储文件：[https://frodnar.github.io/posts/2023-09-30_building_llm_chatbot_neo4j/](https://frodnar.github.io/posts/2023-09-30_building_llm_chatbot_neo4j/)。或者，你也可以直接导航到本书本章的源文件来下载该文件。

接下来，请按照[第 3 章：将数据导入 Neo4j 图数据库](第 3 章：将数据导入 Neo4j 图数据库)中概述的步骤操作，如果你尚未创建在线 Neo4j Aura DB 账户，请先创建一个。我们将利用此账户高效地导入数据库转储文件。

创建实例后，点击以下框中的空白区域。这将引导你进入导入数据库的界面：

**图 6.5：** Neo4j Aura DB 主屏幕

进入数据库实例信息面板后，我们必须遵循以下步骤：

1.  点击 **Import Database** 选项卡，导航至文件拖放框，如下图所示：
2.  将数据库转储文件拖放到以下框中。
3.  在出现提示时选择 **Upload** 以开始导入过程：

**图 6.6：** *将数据库转储文件拖放到此位置*

通过遵循这些步骤，你将创建一个包含 2023 年上半年专利的数据库，该数据库包含 39,000 个节点和 377,000 个关系。在展示如何使用 ChatGPT 丰富此数据库中的信息之前，我们将先探索这个专利数据库。

## 专利数据库的探索性数据分析 (EDA)

在探索新数据库时，**探索性数据分析 (EDA)** 是重要的第一步。在 Neo4j 中，一个自然的起点是检查节点和关系的数量，以及数据库中存储的属性。我们可以在 Neo4j 浏览器窗口的左侧面板中查看这些信息，可以看到数据库中存储了 39,270 个节点和 377,387 个关系：

**图 6.7：** *查看数据库的摘要信息*

专利是一种**知识产权** (IP) 形式，用于为投资者的原创创作或创新提供法律保护。发明者被赋予该想法的法律权利，以换取公开披露发明的细节，这使得更广泛的社区能够在专利保护期过后学习并在此基础上进行构建。

专利作为图数据问题以及在**大型语言模型** (LLM) 的背景下尤其引人入胜，因为专利的领域庞大且相互关联。每项专利通常引用先前的专利，反过来又被后续专利引用。此外，LLM 可以帮助深入挖掘专利的内容和背景。专利文件内容密集、技术性强且难以理解。因此，LLM 可以协助总结信息，并为文档创建嵌入向量，通过这些向量我们可以找出专利之间的相似性。例如，这项专利 ([https://patents.google.com/patent/US20230000008A1/en?oq=US20230000008A1](https://patents.google.com/patent/US20230000008A1/en?oq=US20230000008A1)) 提供了用于创建 Neo4j 数据模型的模板，其中包含专利的各个要素，包括：

- **受让人：** 通常是持有专利所有权的个人或实体。这可以是个人、公司，甚至是大学。
- **发明人：** 构思了发明原始想法并因专利的创新工作而获得认可的个人或群体。
- **主题：** 指专利的具体主题或技术领域。这可以涵盖制药、技术、机械设备等多个领域。

在开始使用 ChatGPT 丰富我们的数据之前，让我们编写几个 Cypher 查询来更好地理解数据库。首先，让我们找出数据库中有多少专利文件。

```
MATCH (a:Document) RETURN count(a) as Number_Documents
```

**图 6.8：** 2023 年上半年的专利数量

我们也想知道这些专利最常涵盖哪些主题。通过此处给出的 Cypher 查询，我们可以按链接到每个主题的文档数量查看最常见的主题。

```
MATCH (a:Topic)<-[r:IS_IN]-(b:Document)
RETURN a.name as Topic_Name, count(b) as topic_count
ORDER BY topic_count DESC
LIMIT 5
```

运行此代码后，可以看到最大的主题类别是医疗设备；2023 年上半年有 390 项专利授予了该主题：

**图 6.9：** 统计链接到每个主题的文档数量

一旦我们知道了按主题授予的专利数量，下一个自然要问的问题是谁在申请这些专利？在下一个查询中，我们搜索链接到文档的受让人，并按降序返回结果，以便首先查看提交专利数量最多的受让人：

```
MATCH (a:Document)-[r:ASSIGNED_TO]->(b:Assignee)
RETURN b.name as Assignee_Name, count(a) as document_count
ORDER BY document_count DESC
LIMIT 5
```

**图 6.10：** 统计链接到每个文档的受让人数量

在下一节中，我们将利用此数据库来展示如何使用 ChatGPT 丰富此数据库中的信息。

## 使用 ChatGPT 丰富 Neo4j 数据

首先，你需要通过我们之前创建的 API 密钥连接到 Aura DB 以及 OpenAI。

连接到 Neo4j 和 OpenAI 后，我们可以提取所有与机器学习主题相关的专利，并使用 ChatGPT 来丰富这些数据。对于这个特定用例，ChatGPT 有许多途径可以帮助我们丰富数据，包括：

- 简洁的专利摘要
- 主题扩展
- 投资者概况
- 识别专利之间的相似性

在本节中，我们将重点关注第一点，*简洁的专利摘要*。*专利*是冗长而复杂的文件。通常，专利使用的术语对门外汉来说既复杂又令人困惑。因此，我们可以设计一个提示，将专利文件提供给 ChatGPT，并请求其提供专利的简洁摘要。这将使我们能够快速理解专利的意图，并帮助我们进一步分析和导航复杂的专利领域。

通过在 Python 中执行以下代码，我们可以将与机器学习主题相关的专利文件从 Neo4j 提取到 pandas 数据框中。如果你使用 Jupyter Notebook 运行此代码，首先需要连接到 Aura DB。此代码可以在本章附带的代码中找到：

```
MATCH (c:Topic)<-[r2:IS_IN]-(a:Document)-[r:ASSIGNED_TO]->
(b:Assignee)
WHERE c.name = 'Machine Learning'
RETURN id(a) as ida
, a.title as Patent_Title
, b.name as Patent_Owner
, a.abstract as Patent_Abstract
LIMIT 300
```

## 创建专利摘要的嵌入向量

让我们深入探讨如何通过将ChatGPT等大型语言模型（LLMs）与我们的Neo4j数据库集成，来对复杂的专利数据进行转换。我们不再需要筛选冗长的专利摘要，现在可以使用嵌入向量来以一种紧凑的数字表示形式来表示文本。嵌入向量捕获了文本文档的精髓和语义含义，同时提供了一种分析海量数据的精简方式。

嵌入向量是一种浓缩大量信息的方法，在自然语言处理领域常用于压缩文本。虽然嵌入向量生成的数字列表看起来可能意义不大，但它们通过利用人工智能，特别是深度神经网络，学习数据结构的最佳表示，从而保留了原始信息的精髓。

以下代码获取我们在上一节创建的摘要列表，使用OpenAI的“ada”模型处理每个摘要以获得嵌入向量（或向量表示），然后收集并显示这些嵌入向量：

```python
embeddings = OpenAIEmbeddings(openai_api_key=openai_api_key,
model_name="ada")
embeddings_list = []
for summary in df['Summary']:
    embeddings_list.append(embeddings.embed_query(summary))
print(embeddings_list)
```

嵌入向量是包含文本文档上下文的数字列表。正如你在下图中看到的，这个向量既不可读，也没有揭示明确信息的故事。然而，在数字层之下，是多层丰富的含义和上下文：

| 摘要 | 摘要_嵌入向量 |
|---|---|
| 本公开描述了用于行为威胁检测引擎的系统和方法。该行为威胁检测引擎管理一个或多个虚拟... | [-0.061152393007540926, -0.015168556483798452, 0.006146453134689828, -0.0024838179062750734, -0.014012983575432807, 0.03195757322012071, -0.02024245200794006, -0.011701837758701514, -0.015128708917328678, -0.007903056911012332, 0.001043502326161314, 0.02959329545211796, 0.005136987038724144, 0.0053827123016372685, 0.0076042020251341136, 0.013587944729066968, 0.030655891636710012, -0.005847598248811609, 0.0072854228903597345, 0.003142959343005747, 0.019153290779034826, 0.0040743913197933655, -0.017771915925329666, -0.006813896147768371, -0.023138025074271196, -0.00627595679439405, 0.030523066415144094, -0.03445467248439919, -0.020999552045575597, 0.008500767614091315, 0.0017034740369420928, -0.018542298485121796, -0.004735193071793613, 0.005459086338376397, -0.0054657275994546934, 0.02511710969973279, 0.013986418531119624, 0.005887445349620111] |
| ... | ... |

**图 6.13：** *摘要文本的嵌入向量*

OpenAI模型可以解释这个向量，并支持问答、相似性匹配以及更多强大的分析功能。其能力远不止于解释文本。在下一节中，我们将使用一种降维技术来可视化专利文档的社区。

## 降低嵌入向量的维度

常言道，一图胜千言。可视化复杂数据，例如高维向量，可以成为探索和分析数据的一种有益方法。然而，由于嵌入向量的高维特性，它们并不适合直接可视化。因此，我们经常需要将向量从数千个维度降低到仅两个维度，以便我们的人脑能够解释数据点之间的相似性。本节探讨使用一种称为**主成分分析（PCA）**的方法，将高维向量降维到二维或三维空间。PCA是一种线性

## 结论

在我们致力于让专利数据更易于获取的旅程中，我们集成了ChatGPT，以提供简洁且对非专业人士友好的摘要。我们通过生成数值向量或嵌入进一步转化了这些简化文本，这些向量或嵌入概括了专利的内容。

一旦我们从文本转向数值嵌入，我们便触及了众多分析可能性。首先，我们实现了K均值聚类，将相似的专利分组。接着，我们利用PCA将嵌入降维为一种格式，使我们能够在二维图中查看数据。

结合ChatGPT的文本智能与Neo4j的灵活性和强大功能，为未来的工作和分析开辟了许多途径。在下一章，[第7章，Neo4j向量索引与检索增强生成（RAG）](第7章，Neo4j向量索引与检索增强生成（RAG)），我们将继续沿着利用ChatGPT与Neo4j的道路前进，通过说明如何使用Neo4j向量存储来扩展我们嵌入的存储，以及我们可以在这些嵌入之上实现的分析。

## 要点回顾

- **ChatGPT增强：** ChatGPT允许我们将复杂、充满术语的专利数据简化为清晰且有意义的摘要。
- **嵌入与向量：** 文本摘要和其他复杂的数据表示可以转换为称为嵌入的数值向量。这些嵌入使得对原始文本文件进行高级分析成为可能。
- **使用PCA进行降维：** 主成分分析（PCA）是一种用于简化多维嵌入复杂性的技术。通过降低维度，我们将数据结构提炼为更易于理解的形式。
- **使用K均值进行社区检测：** 我们使用k均值聚类方法对嵌入进行聚类，以识别专利的群组或社区。这些聚类暗示了专利文本中共享的主题或模式。
- **使用Plotly进行可视化：** 正如俗话所说“一图胜千言”，有效的可视化加强了分析。使用plotly库，我们能够制作专利嵌入的动态可视化。

# 第7章
Neo4j向量索引与检索增强生成（RAG）

## 引言

检索增强生成（RAG）模型是自然语言处理（NLP）中的一种创新方法，它结合了大规模信息检索的优势与强大的语言生成能力。RAG从文本语料库/文本文档中检索相关的文档片段，并利用这些片段生成与上下文相关的输出。RAG可以显著减少大型语言模型（LLM）常见的“幻觉”或错误响应问题。通过将LLM的生成过程基于检索到的、与上下文相关的信息，RAG有助于确保输出在上下文上是准确的。

借助像Neo4j这样的可扩展数据库解决方案，我们现在可以使用向量嵌入（类似于我们在前一章讨论的）来运行RAG模型，将数据的语义本质存储在高维空间中。这种能力使我们能够以高效的方式搜索向量空间中的相似项，将分析从大型文本文档转变为新的、具有上下文感知能力的、文档之间错综复杂的联系。

为了从文本文档中发现知识，为什么不使用像Neo4j这样的知识图谱来优化我们的搜索呢？让我们来探索一下。

## 结构

在本章中，我们将涵盖以下主题：

- 创建Neo4j向量索引
- 为向量嵌入准备股票市场文本数据
- 在Neo4j中创建和存储嵌入
- 从嵌入中丰富知识图谱

## Neo4j向量索引

向量索引代表一种特殊类型的索引，旨在促进在高维数据空间中的高效搜索。在传统数据库中，索引通过使用键或属性来帮助加速搜索。然而，随着数据变得更加复杂，传统的索引方法往往力不从心。

向量索引使我们能够搜索向量的空间关系，并在高维空间中搜索相似性的范围。由于数据存储在数据库中，我们不必面对试图将过多数据一次性存储在计算机上的一些常见障碍。相反，我们可以将这种复杂的处理卸载到数据库，只检索相关文档。Neo4j数据库的可扩展性及其对实时应用程序的支持，使得向量嵌入的存储成为依赖于实时检索大型、复杂信息的应用程序（例如，欺诈检测、推荐系统）的游戏规则改变者。

此外，我们可以将向量查询无缝集成到我们的图模型中。这使我们不仅能够遍历所有相关的文本文档，还能在统一且无缝的集成中搜索知识图谱。

## 为向量嵌入准备数据

在接下来的练习中，我们将利用特斯拉公司的公开信息。特斯拉制造电动汽车，并在纽约证券交易所上市交易。由于该股票是公开交易的，公司需要提交一份名为10-K的年度报告，向股东通报公司内部的重大更新以及财务信息。

我们的第一步将涉及从报告中创建片段，然后嵌入每个片段以保存在Neo4j中。正如我们在前一章讨论的，嵌入为我们提供了以计算机可读格式存储大量文本数据的能力，同时也保留了文本的语义含义。通过将10-K章节嵌入为向量，我们将能够将10-K的主题与知识图谱中关于公司的其他相关信息联系起来。

美国证券交易委员会（SEC）提供了一个API，我们可以使用它来获取10-K中的信息。请参考本章的参考代码，从特斯拉的10-K中提取完整概述。

```python
# URL of Tesla’s 10-K filing
filing_10_k_url = 'https://www.sec.gov/Archives/edgar/data/1318605/000156459021004599/tsla-10k_20201231.htm'
# extract text section “Item 1 - Business” from 10-K
item_1_text = extractorApi.get_section(filing_10_k_url, '1', 'text')
```

此代码片段将从大型10-K文档中提取初始概述。输出内容大致如下：

## 第1项。

## 业务

### 概述

我们设计、开发、制造、销售和租赁高性能全电动汽车以及能源生成和储能系统，并提供与我们可持续能源产品相关的服务。我们通常直接向客户销售产品，包括通过我们的网站和零售门店。我们还通过全球范围的车辆服务中心、移动服务技术人员、车身维修店、超级充电站和目的地充电器网络，持续扩大面向客户的基础设施，以加速我们产品的广泛普及。我们在产品的设计和制造中强调性能、吸引人的造型以及用户和员工的安全，并持续开发全自动驾驶技术以提升安全性。我们还通过持续努力降低制造成本以及提供金融

**图7.1：** *来自10-K文件的特斯拉概述*

如我们所见，SEC提供的API使我们能够快速轻松地获取我们关注公司的相关信息。这是我们分析公司嵌入的关键第一步，因为它简化了检索公司相关且及时信息的过程。

接下来，我们需要创建一个向量索引，以便在创建嵌入后存储它们。我们可以使用以下Cypher命令来创建索引：

```python
graph.query("""
CALL db.index.vector.createNodeIndex(
    'TeslaEmbeddings', //index name
    'Chunk', //node label
    'tesla_embedding', //property name
    1536, //vector size
    'cosine' //similarity metric
)
""")
```

此代码在标记为`Chunk`（即文本块）的节点中创建一个名为`TeslaEmbeddings`的新索引。向量大小取决于您打算使用的嵌入。我们从OpenAI使用的嵌入长度为1536。

余弦相似度是自然语言处理中常用的相似度度量，也是我们在此嵌入分析中将使用的度量。余弦相似度通过计算两个向量在高维空间中投影的角度来衡量它们之间的相似性。从数学上讲，余弦相似度的计算首先取两个向量的点积，即两个数字序列中对应条目的乘积之和，然后将其除以两个向量的大小（或向量线的长度）的乘积。计算结果范围从-1（表示完全相反的向量）到1（完全相同）。在文本分析中，余弦相似度很有用，因为它不受文本长度的影响，而是受两个向量之间角度的影响。这样，即使一个文档比另一个文档长得多，如果使用的词语相似，相似度仍然可能很高。

我们需要将文本文档拆分成更小的块，以便以高效的方式将信息传递给OpenAI API。因此，我们将使用以下代码，利用`LangChain`库（一个常用于自然语言处理和大型语言模型应用的框架）来拆分/分块文本：

```python
text_splitter = CharacterTextSplitter(chunk_size=2000,
                                      chunk_overlap=20)
docs = text_splitter.split_documents(combined_docs)
```

`chunk_size`是一个参数，用于确定每个块中传递的令牌长度。`chunk_overlap`参数允许我们在块之间保留少量重叠，以保留从一个块到下一个块的一些上下文。虽然块重叠可能导致处理中的冗余或低效，但为了保留文档的上下文，这通常被认为是值得的。

### 将数据作为向量嵌入存储在Neo4j中

创建了向量索引并将文档存储为块后，我们现在可以运行以下代码来创建每个块的嵌入，并将每个块的嵌入作为其自己的节点存储在Neo4j中：

```python
hybrid_db = Neo4jVector.from_documents(
    docs,
    OpenAIEmbeddings(),
    url=url,
    username=username,
    password=password,
    index_name="TeslaEmbeddings",
    search_type="hybrid"
)
```

此代码将运行存储在docs变量中的每个块，通过OpenAI嵌入模型，并使用我们创建的名为TeslaEmbeddings的索引将结果嵌入存储在Neo4j中。下图说明了Neo4j中的结果：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_168_0.png)

**图7.2：** *说明存储在Neo4j中的嵌入*

嵌入以及相关块的文本都存储在Neo4j的节点上。这种在原生图数据库中存储嵌入的能力为我们的分析打开了许多新的大门。例如，我们现在可以构建应用程序，不仅搜索经典知识图谱的上下文信息，还搜索密集表示丰富信息的高维嵌入。例如，我们可以直接向这些嵌入提问，并将查询结果存储回知识图谱。接下来，让我们向嵌入提一个问题：这些文档涵盖了哪些主题？

```python
print(qa({"question": "What are the topics covered in these documents?"})["answer"])
```

这些文档涵盖以下主题：

1.  与环境法规相关的法律诉讼和潜在处罚。
2.  特斯拉业务概述，包括电动汽车以及能源生成和储能系统的设计、开发、制造和销售。
3.  分部信息，包括汽车分部和能源生成与储能分部。
4.  锂离子电池组的使用、存储和处置以及持续的监管变化。
5.  适用于太阳能和电池存储提供商的法规，包括与公用事业公司的互联协议。
6.  净计量及其在美国大多数州对太阳能客户的可用性。
7.  汽车市场的竞争。

**图7.3：** 使用Python API返回存储在Neo4j中的嵌入

当我们向OpenAI发送上述查询时，它首先嵌入问题本身，然后运行余弦相似度搜索以从嵌入中返回相关信息。让我们稍作停顿，反思一下这种能力的存在是多么令人难以置信。换句话说，我们可以在数据库中存储一串数字，向数据库提问，GPT会返回我们请求的信息，而无需我们阅读文档。哇！

### 从嵌入中丰富知识图谱

我们可以请求GPT总结上一节概述的七个部分中的每一个，然后将这些总结信息写回Neo4j知识图谱。我们无需阅读每个部分，而是可以将工作卸载给GPT，并以有意义的方式大规模存储结果：

```python
regulatory = qa({"question": "Which regulatory impacts and changes are discussed?"})["answer"]
print(regulatory)
```

这些文件讨论了若干监管影响和变化，包括：

1.  遵守NHTSA管理的联邦法律：公司需要遵守各种联邦法律，如CAFE标准、防盗法案要求、消费者信息标签要求、早期预警报告要求等。
2.  披露要求：美国汽车信息和披露法要求制造商披露有关制造商建议零售价、可选设备和定价的某些信息。还需要包括燃油经济性评级和安全评级。
3.  外国法规：在美国以外销售的车辆须遵守外国安全、环境和其他法规。这些法规可能与美国的不同，可能需要重新设计和重新测试车辆。
4.  欧盟法规：欧盟制定了关于额外合规监督的新规则，于2020年开始实施。英国脱欧也存在监管不确定性。
5.  自动驾驶汽车法规：有关自动驾驶汽车的法律在全球范围内不断演变。虽然目前美国没有专门针对自动驾驶汽车的联邦法规，但NHTSA已发布推荐指南。美国某些州对自动驾驶汽车有法律限制，其他州正在考虑类似限制。其他市场也存在类似的限制和法规，例如遵循联合国欧洲经济委员会法规和中国法规的市场。
6.  环境法规：公司已收到湾区空气质量管理区关于弗里蒙特工厂空气许可和合规性的违规通知。公司正在与该地区沟通，预计不会对其业务产生重大不利影响。此外，德国联邦环境局已向公司在德国的子公司发出通知并处以罚款，原因是涉嫌违反有关报废电池产品的适用法律。此事的结果尚不确定，但预计不会对业务产生重大不利影响。
7.  EPA合规性：公司已收到EPA的后续信息请求，询问其弗里蒙特工厂运营是否符合《清洁空气法》下的适用要求。此事的结果尚不确定，但目前预计不会对业务产生重大不利影响。

**图7.4：** *从存储在Neo4j中的嵌入中查询特定信息*

在这个由GPT识别的文本类别示例中，我们可以看到特斯拉目前面临七项不同的监管挑战。在试图量化公司价值时，监管风险是重要的考虑因素。然而，这些风险对于股东来说往往很复杂，难以理解。上述GPT输出将文本简化为更易于理解的风险摘要。

在我们综合了GPT AI模型识别的每个类别的信息后，可以将这些摘要写回知识图谱。在分析股票估值等复杂主题时，以灵活的方式存储尽可能多的信息以便于简单检索非常重要。因此，我们将直接链接每个主题到公司节点，特斯拉：

```python
q = f"""
MATCH (t:Company)
WHERE t.company_name = 'Tesla'
```

WITH t
MERGE (RegulatoryImpacts:RegulatoryImpacts)
WITH RegulatoryImpacts, t
MERGE (RegulatoryImpacts)<-[l:REGULATORY_IMPACTS {{description: "{regulatory}"}}]-(t)
RETURN count(l)
"""
graph.query(q)
```

通过这段代码，我们使用MERGE命令创建了一个名为`RegulatoryImpacts`的新节点（如果它在数据库中尚不存在）。新节点创建后，我们接着在`RegulatoryImpacts`和公司节点之间创建了一个新的关系。这个新关系被称为`REGULATORY_IMPACTS`。它将来自GPT的监管影响摘要存储在一个名为`description`的属性中。

我们为特斯拉公司创建了以下关系：

- BUSIENSS_OVERVIEW
- LEGAL_DESCRIPTION
- REGULATORY_IMPACTS
- COMPETITION_INFORMATION

通过以下Cypher查询，我们可以从Neo4j数据库中返回来自GPT的综合信息：

```
MATCH (t:Company)-[r:BUSIENSS_OVERVIEW|LEGAL_DESCRIPTION|REGULATORY_IMPACTS|COMPETITION_INFORMATION]->(a)
WHERE t.company_name = 'Tesla'
RETURN *
```

此查询首先锚定在公司名称为特斯拉的公司节点上。接着，查询沿着上述四种关系到达关联节点，并返回所有信息。如果我们设计架构时，将GPT识别的每个组件拆分为单独的节点，那么此查询仍然会返回所有相关信息。例如，我们不必将七项监管影响存储在从特斯拉到RegulatoryImpacts节点的关系上，而是可以将每项影响保存为一个单独的节点，并通过REGULATORY_IMPACTS关系进行链接。这是一种设计偏好，正确的架构取决于具体的业务用例和领域。一旦我们运行此查询，就可以在Neo4j浏览器中看到以下信息：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_172_0.png)

**图 7.5：** *Neo4j中特斯拉查询响应的示意图*

在此特定架构中，GPT生成的描述存储在关系上。我们也可以通过在前面的查询中包含EMBEDDING关系，将特斯拉节点与其所有关联的嵌入向量连接起来。在这个特定示例中，有25个嵌入向量与特斯拉相连，这些向量用于创建上述所示的描述。

## 使用Streamlit的语义搜索应用

在本节中，我们将使用流行的Python库Streamlit为语义搜索创建一个前端用户界面。Streamlit提供了一个简单的框架，允许快速开发Web应用程序。基于我们对LLM语义搜索能力的基础理解，我们可以将这些专业知识应用于一个使用电影数据的真实示例。本章仓库材料中包含的电影数据集代表了超过20,000部电影及其描述。通过在“角色描述”文本框中应用我们的搜索查询条件，我们可以执行应用程序以返回最接近的匹配项：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_173_0.png)

**图 7.6：** *用于电影推荐的语义搜索应用*

为了运行此应用，您需要首先安装所有必需的依赖项，包括Streamlit库。然后，我们需要打开一个终端来执行以下简单命令来运行Python脚本，该脚本存储在本章的代码仓库中：

```
streamlit run text_column_semantic_search_20240122.py
```

一旦您在终端中运行此命令，您将看到Streamlit应用出现。从这里，只需插入您的OpenAI API密钥以及您想观看的电影描述，然后将Excel文件拖放到输入框中。

此程序在CSV/Excel文件中查找名为‘text’的列作为要嵌入的文本主体。您可以将任何文本体上传到此应用，只要它有一个名为‘text’的列，此应用就会提供与所提供角色最匹配的行的分数。或者，如果您的表中有一个不同的名称（例如‘description’），您可以调整代码以读取不同的列。

一旦您点击“运行”按钮，您将看到一个类似于下面的数据框出现。此数据框按匹配分数从最接近到最远排序。应用将嵌入您数据框的每一行以及提供的角色，然后它将运行余弦相似度搜索并提供一个名为‘Score’的列来查看结果：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_174_0.png)

**图 7.7：** *电影推荐语义搜索应用的输出*

正如您在我们的提示结果中看到的，《大力士》是与所提供角色“*英雄拯救世界的动画动作片*”最匹配的电影。Streamlit库提供了一个优秀的用户界面，可以使用OpenAI嵌入向量来探索和实验语义搜索。

此演示展示了现代AI和NLP技术的能力，并使我们能够通过将这些结果与知识图谱的属性相结合，来发现和探索该能力的未来发展。

## 结论

在本章中，我们利用AI的力量增强了知识发现。值得花点时间反思一下现代AI，特别是GPT模型，为知识图谱检索和数据分析带来的变革性能力。我们在本章中涵盖的不仅仅是一项技术成就，更是迈向未来的一大步，在这个未来，海量文本文档变得易于浏览。

通过在数据库中嵌入问题并使用余弦相似度搜索，我们绕过了传统信息检索过程，这些过程可能既缓慢又不准确。能够向数据库提问并获得精确信息返回的能力是惊人的。

将从GPT收集的信息写回Neo4j，提升了我们可以从数据中获得的洞察质量。它使我们能够扩展分析，引入数千家公司的信息，并以新的方式评估共同点、优势和劣势。

我们还深入探讨了使用Streamlit作为前端可视化工具，利用电影数据集展示这些嵌入向量的强大功能。Streamlit是一个强大的Python包，可以帮助我们迭代和探索实验结果。

通过利用GPT的嵌入和丰富功能与Neo4j知识图谱的强大存储，我们正站在数据分析革命的前沿。繁重的分析工作被转移给AI，使人类能够以准确和可操作的方式与综合知识进行交互。

在下一章中，我们将探讨Neo4j中一些内置的算法。数据库内分析通过提供我们需要应用于数据的分析工具，而无需将数据传输到单独的计算环境中，从而增强了我们的分析能力。

## 要点回顾

- **Neo4j向量索引：** 新的Neo4j向量索引使我们能够存储嵌入向量并高效地运行相似性搜索。
- **数据分块：** 在NLP任务中，通常需要将文本分成可管理的部分。分块重叠使我们能够在分块之间保留上下文。
- **创建和存储嵌入向量：** 我们使用GPT将文本转换为其结构的数值表示，以便AI系统进行检索。
- **深度洞察与扩展分析：** GPT的摘要和丰富功能允许通过结合Neo4j灵活而强大的存储来扩展对大型数据集的分析。
- **用于数据探索的Streamlit：** Streamlit是一个强大的Python库，用于创建前端可视化。我们使用该库通过OpenAI嵌入向量探索电影推荐。

# 第8章

## Neo4j中的图算法

## 引言

随着数据变得越来越相互关联，图算法在帮助从数据中提取意义方面发挥着重要作用。知识图谱提供了一个独特的机会来导航和理解相互关联数据的复杂网络。具体来说，Neo4j提供了在数据库中直接运行图算法的独特机会。
图算法是复杂网络分析的支柱，解决诸如节点中心性、社区检测、最短路径以及使用神经网络的图嵌入等问题。图算法为复杂分析打开了许多可能性的大门。
在本章结束时，您将了解如何使用Neo4j中的图算法将数据转化为可操作的洞察。

## 结构

在本章中，我们将涵盖以下类型的算法：

- 中心性
- 社区检测
- 相似性
- 链接预测
- 网络嵌入与图神经网络

## 中心性

中心性算法在图数据科学中扮演着关键角色，因为它们旨在帮助揭示网络中哪些节点最为关键、最具影响力和/或最为重要。一个具体的例子是，我们在社交媒体平台上看到中心性算法的应用，其中最受关注的“网红”会被推送到新闻源的顶部。这些有影响力的节点是通过各种中心性度量来发现的。

## PageRank

PageRank算法最初由谷歌联合创始人拉里·佩奇和谢尔盖·布林开发。它是一种中心性度量，彻底改变了网络搜索算法。其前提既优雅又强大，即根据节点（例如网页）在网络（例如万维网）中的连接关系来衡量其重要性。

一个来自高排名节点到另一个节点的连接会提升新节点的排名。该算法迭代计算节点连接之间的分数。算法还包含一个阻尼因子，以减少连接的随机性，并确保所有页面都具有非零排名。

首先，我们必须按照以下方式创建Cypher投影：

```
MATCH (source:Recipe)-[:USES]->(target:Ingredient)
WHERE source.Recipe_Title CONTAINS 'cornbread'
WITH gds.graph.project('ingredients', source, target) AS g
RETURN
  g.graphName AS graph, g.nodeCount AS nodes,
  g.relationshipCount AS rels
```

这将为所有玉米面包食谱投影出从食谱到食材的关系。我们可以移除玉米面包的限制条件，但这有助于限制投影的大小。投影将数据从数据库移动到针对图分析优化的内存位置，并将帮助我们确定哪些食材在玉米面包食谱中最为重要。

接下来，我们可以按照以下方式运行`pageRank`算法：

```
CALL gds.pageRank.write('ingredients', { writeProperty: 'pageRank' })
```

在Neo4j **图数据科学（GDS）** 中的语法很直接。我们指定了投影的名称“ingredients”，以及我们想要使用的算法。然后，我们将算法的结果写回到食材节点的一个名为“pageRank”的属性中。我们可以在Neo4j浏览器中查看新写入的属性：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_180_0.png)

**图 8.1：** *存储在数据库中的pageRank属性示意图*

最后，我们可以编写一个Cypher查询来确定玉米面包食谱中最具影响力的食材：

```
MATCH (r:Recipe)-[:USES]->(i:Ingredient)
WHERE r.Recipe_Title CONTAINS 'cornbread'
WITH DISTINCT i
RETURN i.Ingredient_Name AS Ingredient, i.pageRank AS PageRank
ORDER BY i.pageRank DESC
LIMIT 10
```

此查询根据pageRank算法返回玉米面包食谱中最具影响力的前10种食材。如您所见，鸡蛋是制作玉米面包时需要考虑的最重要食材：

| 食材 | PageRank |
|---|---|
| 鸡蛋 | 54.182461 |
| 盐 | 46.786139 |
| 洋葱 | 38.607501 |
| 牛奶 | 28.057664 |
| 糖 | 24.776241 |
| 泡打粉 | 24.219077 |
| 面粉 | 20.145594 |
| 蛋 | 18.830970 |
| 酪乳 | 16.750039 |
| 黄油 | 15.792249 |

**图 8.2：** *玉米面包食谱中最具影响力的前10种食材*

如我们所见，鸡蛋是玉米面包食谱中最重要的食材，其次是盐和洋葱。
节点中心性可以成为聚焦图中最重要的元素的强大工具。在处理与图相关的挑战时，识别关键节点通常是一个主要目标。该指标引导我们找到网络功能的关键要素。

## 社区检测

社区检测帮助我们解读图的模块化结构。社区是网络中的集群。我们可以设置参数来确定集群的连接密度应该更紧密还是更松散。
无论我们是在映射社交互动、解析复杂的生物系统，还是分析复杂的欺诈网络，社区检测都能帮助我们识别具有强内部连接的子群。

## Louvain层次聚类

Louvain是一种高效且广泛用于大型网络社区检测的方法。Louvain旨在优化一个称为模块度的指标。模块度是一个衡量网络划分为模块或社区强度的尺度值。与k-means聚类等方法不同，层次聚类会创建一个称为树状图的聚类树。这种方法在理解数据结构和识别数据中有意义的分组方面特别有用。
Louvain分两个阶段工作。首先，它将节点分配给一个社区。接下来，它聚合同一社区的节点并构建一个新的社区网络，直到模块度无法进一步提高。

我们将使用上一节中用于玉米面包节点中心性的相同图投影。一旦我们在这个投影上运行Louvain，我们将看到玉米面包食谱的社区浮现出来。让我们运行这段代码，将**louvain**社区写入食谱和食材节点：

```
CALL gds.louvain.write('ingredients', { writeProperty: 'louvainCommunity' })
YIELD communityCount, modularity, modularities
```

通过这个代码块，我们可以捕获玉米面包图的结构。一旦我们将这些社区写入每个节点，我们就可以简单地聚合节点，使用这种方法来发现最大的社区：

```
MATCH (r:Recipe)
WHERE r.louvainCommunity IS NOT NULL
RETURN r.louvainCommunity as louvainCommunity
, count(*) as communityCount
ORDER BY communityCount DESC
LIMIT 10
```

一旦我们运行这段代码，我们可以看到有几个非常大的社区，其中许多食谱非常相似。基于我们在前几章对玉米面包食谱的探索性分析，这是直观的。许多食谱是重复的，使用非常相似的食材。然而，既然我们已经运行了社区检测，新的模式已经开始浮现：

| louvainCommunity | communityCount |
| --- | --- |
| 542 | 2388 |
| 8535 | 2117 |
| 4205 | 766 |
| 2647 | 479 |
| 6906 | 359 |
| 7403 | 52 |
| 21 | 22 |
| 5750 | 6 |
| 5693 | 4 |
| 267 | 3 |

**图 8.3：** 玉米面包食谱中最大的前10个社区

例如，我们可以看到社区#5750只包含六个食谱。这可以作为一个很好的例子，让我们通过可视化来更好地理解为什么这个群体被从每个超过2000个食谱的最大社区中解析出来：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_185_0.png)

虽然图像中移除了一些食谱和食材以使其适应页面，但我们可以看到像“**希腊酸奶**”和“**杏仁奶**”这样的食材被用于这个小型的玉米面包食谱社区。这些相对独特的食材解释了为什么这个社区从更大的玉米面包食谱网络中分离出来。这些食谱使用黄油和盐等典型食材，但它们的独特性有助于将这些食谱与其他食谱区分开来。

## 相似性

相似性算法旨在量化图中节点之间的相似性或相似程度。这些算法比较图的特征，例如用户节点之间的年龄或位置。核心思想是确定两个节点彼此之间的相关程度。

在上一章中，我们介绍了节点嵌入之间的余弦相似性。余弦相似性是文本分析和**自然语言处理（NLP）**领域中一个强大且常用的算法，因为它衡量了多维空间中两个向量之间的相似性。

不同的相似性算法在不同类型的数据和应用中具有优势。在下一节中，我们将探讨Jaccard相似性算法。

## Jaccard相似性指数

在本节中，我们将研究Jaccard相似性指数，这是一种常用于量化两个集合之间相似性的方法。这种方法在节点之间的关系定义节点成员资格的场景中特别有用，例如根据共享食材确定食谱之间的相似性。

该算法衡量两个节点之间的交集，然后除以集合的并集大小。在下面的例子中，我们看到两个食谱“**南方玉米面包**”和“**纯素玉米面包**”，我们想根据它们的食材来衡量这两个食谱之间的相似性。

- 南方玉米面包 = {玉米粉、面粉、酪乳、鸡蛋和黄油}
- 纯素玉米面包 = {玉米粉、面粉、杏仁奶和亚麻籽}

要计算Jaccard相似性指数，我们首先计算交集（或共同食材），在这种情况下是 2。接下来，我们除以并集（所有配料），在此例中为 7。因此，该算法计算出的相似度指数为 2/7 或 28.5%。

接下来，让我们在 Neo4j 中探索此算法的实现。我们将使用与之前相同的图投影，将玉米面包食谱投影到图的内存表示中。然后，我们将运行以下代码来流式传输最相似的前 10 个食谱：

```
CALL gds.nodeSimilarity.stream('ingredients')
YIELD node1, node2, similarity
WITH gds.util.asNode(node1).Recipe_Title AS Recipe_Title1,
     gds.util.asNode(node2).Recipe_Title AS Recipe_Title2,
     similarity
WHERE Recipe_Title1 IS NOT NULL
RETURN *
ORDER BY similarity DESC
LIMIT 10;
```

在此示例中，我们使用流功能返回查询结果，而不是将结果写回数据库本身。当我们运行此查询时，结果如下所示：

| Recipe_Title1 | Recipe_Title2 | similarity |
|---|---|---|
| african-american cornbread | basic cornbread | 1.0 |
| african-american cornbread | yellow cornbread | 1.0 |
| "tot's" cornbread | cornbread from the south(johnnycake) | 1.0 |
| 1st place state fair cornbread | buttery cornbread | 1.0 |
| (perfect) cornbread | perfect cornbread | 1.0 |
| african-american cornbread | cornbread | 1.0 |
| "mama's" cornbread | buttermilk cornbread | 1.0 |
| "cream of wheat" cornbread | tenth cloud cornbread(for those who cannot eat cornbread.) | 1.0 |
| "cream of wheat" cornbread | cornbread | 1.0 |
| alber's cornbread | cornbread | 1.0 |

**图 8.5：** 相似的玉米面包食谱

这些结果表明，此处显示的所有食谱都共享相同的配料，因此非常相似。这种方法有助于在数据中存在多个重复节点时，对实体进行去冲突或解析。如果存在由相似社区组成定义的重复节点，那么 Jaccard 相似度指数将量化相似度，并允许您对数据进行去重。

我们可以使用此 Cypher 查询返回这两个食谱之间所有共享配料的可视化表示，以验证它们确实共享相同的配料：

```
MATCH (r:Recipe)-[u:USES]->(i:Ingredient)
WHERE r.Recipe_Title IN ['african-american cornbread','basic cornbread']
AND r.Recipe_ID IN [156423,1065844]
RETURN *
```

从生成的图像中我们可以看到，所有配料都在两个食谱之间共享：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_189_0.png)

**图 8.6：** *食谱之间相同的配料*

总之，Jaccard 相似度指数是一个有用的、直接的算法，用于比较节点之间的集合交集，以基于共享成员关系来衡量相似度。然而，该算法可能对大小变化敏感。例如，在食谱配料数量差异显著的情况下，这可能会影响相似度指数。该算法的简单性和可解释性使其成为探索性数据分析和相似度比较的热门选择。

## 链接预测

链接预测是理解复杂网络中潜在连接的一种强大方法。在本节中，我们将展示流行的 Adamic-Adar 指数算法。该技术超越了简单地计算邻居之间共享的连接数量。相反，它认识到罕见连接的重要性，并在链接预测算法中赋予这些连接更高的权重。例如，在食谱和配料数据集中，如果两个食谱共享一种独特的香料，那么与牛奶或盐等常见配料相比，Adamic-Adar 指数将赋予这种共享配料更高的权重。

链接预测在许多领域都可以成为强大的工具，包括社交网络分析、推荐系统或电子商务。在社交网络中，链接预测可以通过检查当前连接以及这些连接与其他个人的关系来帮助建议新的朋友或联系。在医疗保健和药物发现领域，链接预测可以识别药物和疾病之间的潜在联系，为更有效的治疗方法铺平道路。

## Adamic-Adar 指数

Adamic-Adar 指数是图数据科学的一个关键方面，因为它以能够通过强调较少见链接的重要性来识别网络中的潜在连接而闻名。从概念上讲，它植根于这样一个观点：网络中节点之间共享的所有连接并非同等重要。如果存在罕见或不常见的连接，那么这些连接将被赋予更高的权重。

我们现在可以将此算法应用于食谱数据集。发现新的、令人兴奋的食谱取决于多种配料之间的复杂关系。使用 Adamic-Adar 指数，我们可以探索现有食谱之间的关系，寻找可能新颖且创新的配料组合。
首先，我们可以使用之前确定的两个相似的玉米面包食谱，并计算这两个食谱之间的 Jaccard 相似度指数和 Adamic-Adar 指数：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_191_0.png)

**图 8.7：** *相似的玉米面包食谱*

在此图中，我们可以看到这两个食谱共享两种配料。杏仁奶是玉米面包食谱中相对独特的配料。因此，我们应该预期这两个食谱与其他玉米面包食谱相比具有更高的相似度。

当我们运行以下 Cypher 查询时，我们需要指定我们的锚节点，在此例中是“cornbread waffle blt's with garlic aioli”，以及搜索组以限制数据库所需的链接预测计算量。我们将使用 **louvaincommunity** ID 来帮助限制搜索空间：

```
MATCH (p1:Recipe)
MATCH (p2:Recipe)
WHERE p1.Recipe_ID = 1278977
AND p2.louvainCommunity = 5750
RETURN p1.Recipe_Title as Recipe_Title1
, p2.Recipe_Title as Recipe_Title2
, ROUND(gds.alpha.linkprediction.adamicAdar(p1, p2,
{relationshipQuery: 'USES'}),3) AS score
ORDER BY score DESC
LIMIT 3
```

执行 Adamic-Adar 指数后，我们可以看到，推荐给锚食谱的最高分食谱确实是“diabetic mini cornbread muffins”。

| Recipe_Title1 | Recipe_Title2 | score |
| :--- | :--- | :--- |
| cornbread waffle blt's with garlic aioli | diabetic mini cornbread muffins | 0.326 |
| cornbread waffle blt's with garlic aioli | mary's cast iron skillet cornbread | 0.157 |
| cornbread waffle blt's with garlic aioli | low fat double cornbread with stevia & yogurt | 0.156 |

**图 8.8：** 链接预测到锚节点的结果

这种向锚节点推荐相似节点的方法是一项非常有价值的技术。我们不仅能够导航复杂网络以解析到锚节点的连接，而且还能够根据相对频率自动为连接加权，这可以显著提高我们分析的有效性。

## 网络嵌入与图神经网络

网络嵌入和**图神经网络 (GNN)** 代表了人工智能与网络科学交叉的前沿。本节深入探讨这些先进技术，探索算法从图结构数据中提取深层见解的能力和应用。

嵌入图结构的目的是在将图转换为向量、计算机可读表示的同时保留图的结构。这种转换促进了多种形式的分析，包括节点分类和链接预测，以及聚类和可视化。

## GraphSAGE

**GraphSAGE (Graph Sample and AggregatE)** 通过采样和聚合节点局部邻域的特征来生成嵌入，为 GNN 引入了一种新颖的方法。GraphSAGE 支持对未见过的数据进行预测，并且由于其对每个节点采样固定数量的邻居，因此具有很强的可扩展性。

GraphSAGE 可用于推荐系统、节点分类、链接预测、欺诈检测、药物发现等。在以下示例中，我们将使用食谱数据集来演示如何利用 GraphSAGE 将配料和食谱嵌入到向量空间中，并使用嵌入来评估基于配料组成的食谱之间的相似性和差异性。

我们将首先创建一个包含所有与玉米面包食谱相关的节点和食谱的图投影。

## 结论

本章阐述了图算法在解读和处理互联数据方面的重要性。我们探讨了中心性、社区检测、相似性、链接预测和网络嵌入等核心领域。每种算法都为互联数据提供了独特且可操作的见解。

Neo4j 数据库在数据库内部提供了这些算法，使其成为图数据科学的强大工具。数据库内分析简化了数据工程师和数据科学家的数据处理流程，最终使终端利益相关者能够更快、更有效地获得洞察并采取行动。

虽然本章仅触及了图算法的皮毛，但我们涵盖了许多基础原理，旨在打开你想象力的大门，去探索其他算法可能如何应用于你的特定用例。图数据科学的力量在于能够揭示互联数据中的隐藏模式，从而赋能创新与发现。在接下来的两章中，我们将实现其中一些算法，以应用于典型的现实世界数据科学用例。

## 要点回顾

- **图算法对于复杂网络分析至关重要：** 它们在解读互联数据结构方面发挥着关键作用。图算法有助于导航和理解互联数据网络，揭示隐藏的模式和关系。
- **涵盖的图算法类型：**
    - **中心性：** 识别网络中最具影响力的节点。
    - **社区检测：** 发现节点组或集群，突出网络的模块化结构。
    - **相似性：** 衡量节点之间的相似度或结构等价性。
    - **链接预测：** 预测两个节点之间形成连接的可能性。
- **网络嵌入与图神经网络：** 利用先进的机器学习技术来表示图结构，以进行更深入的分析。

# 第 9 章
## 使用嵌入的推荐引擎

## 简介

推荐引擎是一种旨在预测或呈现最可能引起用户兴趣的项目的工具。推荐的重要性在于其独特的个性化以及用户参与度，以最好地协助用户的决策过程。如果你想想亚马逊或 Netflix 等流行的流媒体服务，它们都使用推荐引擎，根据你之前的经验帮助你选择最佳电影。

推荐引擎可分为三类：

- **基于内容的过滤**：这种方法旨在根据用户过去喜欢的内容来推荐内容。以电影推荐为例，这将涉及推荐与用户过去观看过的电影相似的电影。
- **协同过滤**：这种方法通过查看相似用户来指导对当前用户的推荐。其背后的理念是，相似用户在未来会对项目偏好达成一致。
- **混合系统**：这结合了基于内容和协同过滤，以减轻每种方法的局限性，并通常提供更全面的推荐。

知识图谱因其固有的结构而增强了推荐引擎。通过关系映射节点非常适合于丰富的上下文分析、可扩展性和灵活性，以及实时推荐。最后，知识图谱结构非常适合基于图的算法，如链接预测，这提高了推荐的整体准确性。

## 结构

在本章中，我们将涵盖以下主题：

- 将专利数据库转储加载到 Neo4j Desktop
- 使用检索增强生成（RAG）方法的推荐引擎
- 利用 RetrievalQA 方法的推荐引擎

## 专利推荐

为了说明推荐引擎的概念，我们将使用专利数据库。专利对于创新和研究至关重要。它们有助于在发明人和公司研究和开发新创新时提供法律保护。专利也是宝贵的信息来源，提供对最新进展的见解。专利是高度技术性的文件，通常由律师撰写，可能很复杂。除了阅读文档的复杂性之外，专利分析还可能因信息量巨大以及专利之间重叠上下文的模糊性而受阻。**检索增强生成（RAG）** 流程是处理这种复杂且丰富的数据源的理想方法。RAG 可用于检索相关专利，用附加信息丰富专利，并最终为用户生成见解和建议。RAG 在专利分析可以克服专利研究中面临的一些典型挑战。

## 加载专利数据

首先，我们需要将专利数据库加载到我们的Neo4j Desktop数据库中。我们可以创建一个名为Patents的新数据库，并利用最新版本的Neo4j来确保我们已安装向量存储：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_201_0.png)

*图 9.1：* 创建新的Patents数据库

我们将从本章附带的文件中导入Patents数据库转储。在上一步创建好新的Patents数据库后，在Neo4j Desktop中导航到**Open Folder**，然后点击**DBMS**：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_202_0.png)

**图 9.2：** *导航到DBMS文件夹*

点击DBMS后，将出现一个文件资源管理器。这将提供导入专利数据库转储文件所需的路径。文件资源管理器路径应如下所示：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_203_0.png)

**图 9.3：** bin文件夹的路径

文件资源管理器将向您显示bin文件夹的路径。找到bin文件夹后，导航到bin目录，然后复制bin文件夹的路径。例如，以下是为Windows用户提供的文件路径：

```
C:\Users\TimEa\AppData\Local\Neo4j\Relate\Data\dbmss\dbms-d5a8ee11-5898-4856-85e3-e73a1ca2e226\bin
```

接下来，您需要打开一个命令提示符，并在上一步中Neo4j数据库bin目录的路径前添加‘cd’。点击Enter后，您将进入新Neo4j数据库的bin目录：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_204_0.png)

**图 9.4：** 访问新Patents数据库的bin目录

一旦您看到自己处于新Patents数据库的bin目录中（如上所示），请运行以下命令，将转储文件从您保存的位置加载到Neo4j数据库bin文件夹中。此命令要正常运行，文件需要命名为“neo4j.dump”：

```
neo4j-admin database load neo4j --from-path=C:\Users\TimEa\Downloads\Patents patents --overwrite-destination=true
```

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_204_1.png)

**图 9.5：** 加载Patents数据库转储后的成功消息

恭喜，您已成功将专利数据的数据库转储加载到您的新Patents数据库中！这将使您能够运行GDS和APOC函数，从而免费地直接在我们的图数据上运行图数据科学功能。如果尚未安装这些插件，请继续安装，以便您稍后可以使用这些功能。

## 专利的RAG检索

正如我们在本章开头提到的，推荐引擎可以涉及多种方法和方法论。在本例中，我们将重点介绍使用基于内容的过滤和文本分析进行专利检索。此方法涉及分析文本以提取含义，并提供相关且精确的推荐。通过这种方式，我们可以准确地将专利与用户兴趣匹配，并通过精确的推荐来增强搜索引擎。使用Neo4j作为后端数据库运行**检索增强生成（RAG）**流程的第一步是连接到向量索引。我们Patents数据库中向量索引的名称是‘embeddingsindex’。要继续此示例，您需要获取一个OpenAI密钥：

```python
embedding_provider = OpenAIEmbeddings()

patent_abstract_vector = Neo4jVector.from_existing_index(
    embedding_provider,
    url=uri,
    username=user,
    password=pw,
    index_name="embeddingsindex",
    embedding_node_property="embedding",
    text_node_property="abstract",
)
```

连接到向量索引后，我们可以使用前面的patent_abstract_vector变量对新的描述或人物角色运行相似性搜索。例如，我们可以运行以下代码来查找与给定描述最相似的单个专利：

```python
r = patent_abstract_vector.similarity_search("A system for removing an occlusive clot from a blood vessel.", k=1)
print(r)
```

在此示例中，我们设置k=1以返回与给定人物角色最接近的单个描述。结果是一个标题为**‘CLOT RETRIEVAL SYSTEM FOR REMOVING OCCLUSIVE CLOT FROM A BLOOD VESSEL’**的专利，毫不奇怪，该专利的摘要描述与人物角色非常匹配：“*一种用于从血管中清除阻塞血栓的系统，包括一根导管和一个用于产生脉动真空力以脉动导管远端压力梯度的装置。脉冲发生器可以与真空泵一体或分离。脉冲发生器可以应用于真空泵和导管近端之间的柔性管。*”

我们可以使用相同的方法从潜在匹配列表中过滤掉误报。例如，假设您在数据库中搜索与**虚拟现实（VR）**功能相关的任何专利。不幸的是，您可能会返回数千个潜在结果。其中许多响应可能是不正确和不准确的。我们可以使用RAG方法对与我们人物角色描述最相似的响应进行排名，然后设置一个截止值来过滤掉许多误报。

在下面的代码中，我们现在返回与我们描述匹配的前1000个专利。正如您接下来将看到的，列表底部的许多响应都是误报：

```python
r = patent_abstract_vector.similarity_search("An immersive VR system designed for education.", k=1000)
pd.set_option('display.max_columns', None)
pd.set_option('display.width', None)
pd.set_option('display.max_colwidth', None)
data_list = []
for document in r:
    page_content = document.page_content
    title = document.metadata['title']
    data_list.append({'Title': title})
df = pd.DataFrame(data_list)
display(df)
```

运行此代码后，我们将注意到第0-4行与提供的虚拟现实人物角色非常匹配。另一方面，第995-999行可能在其人物角色中提到了虚拟现实，但很明显，虚拟现实并非这些专利的主要焦点或目的：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_207_0.png)

总之，RAG可以成为基于文本搜索的绝佳推荐引擎。在专利等复杂领域，RAG的实施对于在筛选误报匹配的同时保持文本的语义本质至关重要。

## 专利的RetrievalQA链

除了RAG实现提供的语义相似性搜索外，我们还可以运行**检索问答**（RetrievalQA）链查询。这用于将LLM响应与外部专有数据库相结合。检索组件查询外部数据源或文档集合——在本例中是Neo4j。然后将此信息传递给LLM，以生成更知情、准确和相关的响应。这在聊天机器人应用程序中非常有用，因为返回给用户的信息需要是最新的和相关的。

我们可以运行以下代码来向LLM提供提示，并请求LLM查询我们的Neo4j数据库：

```python
retrievalQA = RetrievalQA.from_llm(
    llm=chat_llm,
    retriever=patent_abstract_vector.as_retriever(),
    verbose=True,
    return_source_documents=True
)

response = retrievalQA(f"""
You are a patent expert. You provide insights and
recommendations on patents based on their content, technology,
and inventors.

I am researching wearable technology for health monitoring. Can
you recommend some patents that I should look into?
""")
```

当我们针对Neo4j数据库运行此**RetrievalQA**时，我们看到以下响应：

“根据您对健康监测可穿戴技术的兴趣，以下是您可能会觉得相关的几项专利：
1. 美国专利号 9,123,345：“可穿戴健康监测系统”
2. 美国专利号 10,265,482：“用于生理监测的可穿戴设备”
3. 美国专利号 8,946,135：“用于监测生命体征的可穿戴传感器系统”
4. 美国专利号 10,617,492：“用于远程健康监测的可穿戴设备”

## 5. 美国专利第9,752,837号：“可穿戴生物特征监测设备”

请注意，专利号和标题仅供参考，您应进行全面的搜索和分析，以确定最适合您研究需求的具体专利。

来自LLM的这一响应之所以强大，是因为它直接从我们的数据库中查询信息，并同时利用GPT模型的能力丰富了查询响应。

总而言之，`RetrievalQA`链也可以成为构建推荐引擎的强大工具，因为它们结合了LLM的力量和存储在您数据库中的专有数据。

## 结论

在本章中，我们首先回顾了将Neo4j数据库转储导入Neo4j Desktop数据库所需的步骤。这是一个关键步骤，因为它使我们能够免费运行GDS和APOC库来执行图数据科学算法，而这些算法是我们进行嵌入相似性搜索所必需的。

我们还通过利用**检索增强生成（RAG）**和`RetrievalQA`链的能力，探索了专利检索和推荐这一创新领域。这些先进技术可以改变专利分析和搜索方法的格局，提供更精确、相关且富有洞察力的推荐。

RAG方法论侧重于使用文本分析进行基于内容的过滤，从而实现对复杂专利数据的细致检索。通过连接Neo4j中的向量索引并利用相似性搜索，我们展示了如何提高专利搜索引擎的精确度。

我们还介绍了**RetrievalQA**链，它将LLM（如GPT）的响应与存储在Neo4j数据库中的数据相结合。这种集成使得能够构建一个复杂的聊天机器人，能够提供最新且相关的推荐。

这项技术的影响是深远的。它们为我们提供了无与伦比的能力，能够筛选海量数据，并识别出可能从未被发现的联系和见解。对于**知识产权（IP）**、**研发（R&D）**或其他前沿领域的专业人士来说，这些工具可以提供保持领先优势、进行创新并获得战略优势的手段。

在下一章中，我们将讨论图数据科学的一个常见用例：欺诈检测。我们将探讨客户之间的联系如何表明欺诈行为，并讨论从数据库中检索和探索此信息的方法。

## 要点回顾

- 检索增强生成（RAG）使用基于内容的过滤从文本中提取有意义的信息。
- Neo4j是RAG应用的绝佳后端工具。Python使我们能够轻松地与OpenAI的GPT模型以及存储在Neo4j中的嵌入进行交互。
- RAG方法论提供相似性分数，帮助我们对初始结果集中的潜在误报进行排序和过滤。
- **RetrievalQA**将大型语言模型的响应与来自Neo4j的数据相结合，以提供及时且相关的推荐。
- AI模型与Neo4j的结合增强了准确高效地分析和推荐结果集的能力。

# 第10章
## 欺诈检测

## 引言

数字交易每天包含数十亿个数据点，需要尖端技术来应对欺诈领域中的数据挑战。欺诈计划，如身份盗窃，会导致金融服务公司遭受重大经济损失和声誉风险。

归根结底，欺诈是为了个人利益而歪曲事实的行为。它影响着金融、医疗保健、在线零售和政府服务等许多领域。随着人工智能的兴起，欺诈计划变得越来越复杂，难以破解和理清。这需要转向先进的分析技术，例如知识图谱，以分析相互关联的关系。

了解不同类型的欺诈对于有效的欺诈检测至关重要。以下是欺诈检测中常用的一些术语和定义：

- **第一方欺诈**：当个人或实体歪曲自己的身份或提供虚假信息以获取经济利益时，就会发生这种情况。常见例子包括编造虚假信息以获取贷款或信贷，或伪造个人信息以获取福利或服务。换句话说，这是金融欺诈的主要受益者。
- **第二方欺诈**：这涉及第二方在欺诈计划中的共谋参与。例如，一个人可能自愿将个人信息交给另一个人，然后另一个人将其用于欺诈目的。
- **第三方欺诈**：这是最常见的欺诈类型，外部个人或实体在不知情的情况下窃取或使用他人的身份或信息。这包括身份盗窃、账户接管和信用卡欺诈。

知识图谱通过映射海量数据集中的复杂关系，以算法和可视化的方式精确定位风险，为打击欺诈提供了强大的工具。在本章中，我们将使用Neo4j的图数据科学库来检测表明欺诈活动的模式，并提供关于知识图谱如何在大数据新时代帮助识别欺诈的基础理解。

## 结构

在本章中，我们将涵盖以下主题：

- 欺诈检测数据集的探索性分析
- 欺诈检测中常用的连接标识符
- 数据工程与欺诈数据集的丰富
- 用于欺诈检测的图数据科学

## 欺诈检测数据集的探索性分析

我们将在本章中使用基于Neo4j数据库转储的模拟数据，该转储可在以下地址获取：[https://github.com/ava-orange-education/Graph-Data-Science-with-Python-and-Neo4j/tree/main/Chapter_10/Fraud_Detection](https://github.com/ava-orange-education/Graph-Data-Science-with-Python-and-Neo4j/tree/main/Chapter_10/Fraud_Detection)。Neo4j已在其GitHub仓库中发布了此数据集用于培训目的。我们将遵循Neo4j在其GitHub演示中概述的大部分相同方法和指南，并在本章中以简化的、易于遵循的格式呈现。

首先，我们需要加载与本章参考资料一起保存的数据库转储文件。要加载数据库转储文件，请按照我们在上一章中介绍的相同步骤操作。

我们的第一步分析是检查节点和关系的类型计数。使用以下代码，我们可以使用APOC库将节点标签与按标签计数连接起来：

```
CALL db.labels() YIELD label
CALL apoc.cypher.run('MATCH (:`'+label+'`) RETURN count(*) as count', {})
YIELD value
RETURN label as Label, value.count AS Count
ORDER BY Count DESC
```

运行此Cypher查询后，我们可以看到以下结果：

| 标签 | 计数 |
|---|---|
| Transaction | 323489 |
| CashIn | 149037 |
| CashOut | 76023 |
| Payment | 74577 |
| Transfer | 19460 |
| Debit | 4392 |
| Client | 2433 |
| SSN | 2238 |
| Phone | 2234 |
| Email | 2229 |
| Mule | 433 |
| Merchant | 347 |
| Bank | 3 |

**图10.1：** 欺诈检测数据集中的节点标签计数

Transaction节点是最常见的节点。Client和SSN节点也是非常重要的节点，因为它们有助于识别潜在欺诈的来源。

接下来，我们希望了解数据库中关系类型的计数。同样，我们可以使用APOC库来连接类型：

```
CALL db.relationshipTypes() YIELD relationshipType as type
CALL apoc.cypher.run('MATCH ()-[:`'+type+'`]->() RETURN count(*) as count', {})
YIELD value
RETURN type AS Relationship, value.count AS Count
ORDER BY Count DESC
```

运行此代码后，我们可以看到以下结果：

## 数据工程

将潜在可疑客户拼接在一起的第一步是标记“超级节点”，即具有大量连接的节点。统计每个节点的关系数量有两个目的：

- **筛选标准**：我们可以过滤掉可能是数据质量错误的虚假连接，这些错误会导致客户之间产生误报连接。例如，如果超过100个客户声称他们的电话号码是999-999-9999，那么我们希望在电话节点上设置一个名为‘node_degree’的属性，以表明该电话号码可能是虚假的，并且可以从社区检测中排除。
- **独立“超级节点”分析**：节点的度数可能使并行分析欺诈项目能够深入挖掘底层数据，以了解“超级节点”最初存在的原因。虽然客户之间的连接可能对社区检测无效，但基于大量连接可能存在欺诈证据。

我们可以运行以下代码为每个节点添加入度和出度：

```
CALL apoc.periodic.iterate(
  ‘MATCH (n) RETURN n’,
  ‘WITH n
   CALL {
     WITH n
     MATCH (n)-->()
     RETURN COUNT(*) AS out_degree
   }
   CALL {
     WITH n
     MATCH (n)<--()
     RETURN COUNT(*) AS in_degree
   }
   SET n.in_degree = in_degree, n.out_degree = out_degree
   RETURN n’,
  {batchSize:1000}
)
```

一旦我们知道每个节点的度数，我们就可以运行独立的“超级节点”分析。例如，我们可以从电子邮件节点开始，使用以下Cypher代码确定最常用的电子邮件地址：

```
MATCH (n:Email)
WITH n, n.in_degree + n.out_degree AS total_degree, labels(n)
AS labels
ORDER BY total_degree DESC
RETURN n.email as email, labels, total_degree
LIMIT 10
```

此查询将返回最常用的电子邮件地址列表，最高计数为10：

| email | labels | total_degree |
| :--- | :--- | :--- |
| kimberlyconley67@yahoo.com | [Email] | 8 |
| laylazimmerman09@mail.com | [Email] | 6 |
| sophiachan88@yahoo.com | [Email] | 6 |
| wood78@mail.com | [Email] | 5 |
| allison.anthony44@gmail.com | [Email] | 5 |
| bullock23@yahoo.com | [Email] | 5 |
| alyssa.clay89@yahoo.com | [Email] | 5 |
| spears63@mail.com | [Email] | 5 |
| ryan.powers25@gmail.com | [Email] | 5 |
| bennett21@yahoo.com | [Email] | 5 |

**图 10.3：** *电子邮件节点的度数*

虽然这是模拟数据，但我们可以很容易地想象一个真实世界的数据集，其中有数百个客户使用相同的电子邮件地址。很多时候，电子邮件可能是虚假的或自动生成的，例如“NONE@NA.com”。这些虚假电子邮件可以从分析中排除，或用于在源头修复数据质量问题。

接下来，当两个客户共享一个或多个上述标识符时，我们将在客户之间创建一个名为‘SHARED_IDENTIFIER’的新关系。为此，我们可以执行以下Cypher查询：

```
MATCH (c1:Client)-[r:HAS_EMAIL|HAS_PHONE|HAS_SSN]->(n)<-
[r2:HAS_EMAIL|HAS_PHONE|HAS_SSN]-(c2:Client)
WHERE id(c1) < id(c2)
WITH c1, c2, count(*) as cnt,
  SUM(
    CASE WHEN type(r) = 'HAS_EMAIL' THEN 1
      WHEN type(r) = 'HAS_PHONE' THEN 1.5
      WHEN type(r) = 'HAS_SSN' THEN 5
      ELSE 0
    END
  ) AS weight
MERGE (c1)-[:SHARED_IDENTIFIERS {count: cnt, weight: weight}]->
(c2);
```

在此命令中，我们在两个客户（c1和c2）之间锚定，并搜索它们之间间接连接这两个节点的共同标识符。我们在电子邮件、电话和SSN连接之间进行搜索，因为这些属性目前在我们的数据库中可用。我们还计算共享连接的数量，并将其作为SHARED_IDENTIFIERS关系上的属性添加，该关系现在直接映射两个客户。此外，我们可以包含业务规则来帮助确定两个客户之间连接的权重或强度。例如，如果两个客户共享两个相同的电子邮件和四个相同的电话，那么他们SHARED_IDENTIFIERS关系上的连接权重将是8（其中8 = 1.0 * 2 + 1.5 * 4）。当我们运行可以在计算中利用加权关系的图算法时，此权重将非常有用。

## 用于欺诈检测的图数据科学

一旦我们创建了共享标识符的客户之间的加权链接，下一步就是创建所有这些连接的无向图，并将权重属性也传递到图投影中：

```
CALL gds.graph.project('pg1',
  {
    Client: {
      label: 'Client'
    }
  },
  {
    SHARED_IDENTIFIERS:{
      type: 'SHARED_IDENTIFIERS',
      orientation: 'UNDIRECTED',
      properties: {
        count: {
          property: 'weight'
        }
      }
    }
  }
) YIELD graphName,nodeCount,relationshipCount,projectMillis;
```

此代码片段用于生成图投影，该投影有效地将数据从知识图谱重构为针对内存存储优化的格式。这种优化格式特别设计用于促进图数据科学算法的高效执行，从而实现更快、更有效的数据处理和分析。

现在数据已处于内存中的投影图中，我们可以通过运行弱连通分量算法来创建客户社区。此社区检测算法为任何共享链接的节点分配一个唯一的ID。在非常大的数据集中，此高效算法可以根据共享连接将客户识别为数以万计的组：

```
CALL gds.wcc.write('pg1', { writeProperty: 'WCC_ID' })
YIELD nodePropertiesWritten, componentCount;
```

现在每个客户都已为其社区分配了一个唯一的ID（称为WCC_ID），我们可以可视化这些社区（参见图10.4）：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_225_0.png)

**图 10.4：** 潜在欺诈团伙的分组

在*图10.4*中，我们可以看到九个不同的客户群体。每个群体由相互共享标识符的客户组成。例如，当我们放大其中一个社群时，可以看到几个客户通过电话、电子邮件和社保号等多种联系相互关联：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_226_0.png)

**图10.5：** *潜在欺诈团伙*

在上图中，我们可以看到九个蓝色标记的客户通过以下组合的联系相互关联：

- 3个电话号码
- 3个电子邮件地址
- 3个社保号

这些社群在欺诈检测中非常强大，因为它们将那些通过传统SQL和关系数据库方法可能计算效率低下或无法发现的实体联系在一起。随着数据规模的增长，使用知识图谱来整合不同联系的需求变得越来越必要。

例如，在上图中，我们可以看到Lauren Carver与Molly Santos间接相连，因为Lauren与Samuel共享一个电话号码，而Samuel又与Molly共享一个社保号。

Neo4j还提供了强大的路径查找算法，在这些情况下可以证明非常有价值。可以想象，这些欺诈网络可能变得相当大，有时会有成千上万的客户相互连接。你可能会遇到这样的情况：你知道一个可疑人员，并希望找到从这个人到社群中另一个人的最短路径。为了实现这一点，我们可以使用恰如其名的“最短路径”算法：

```
MATCH (start:Client {name: “Lauren Carver”}), (end:Client {name: “Molly Santos”})
MATCH path = shortestPath((start)-[*]-(end))
RETURN path
```

运行此查询后，我们可以看到Lauren和Molly之间的最短路径确实是通过Samuel：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_228_0.png)

**图10.6：** *Lauren和Molly之间的最短路径*

最短路径算法在欺诈检测中很有帮助，可用于映射同一弱连通分量社群内潜在欺诈者之间的联系。它在物流等行业中也是一个有用的算法，当需要分析供应链和两点之间的最短路径时。

在大型社群中，使用节点中心性度量来识别网络中哪些节点最重要或最具影响力是有帮助的。欺诈检测中常用的一种中心性度量是特征向量中心性算法。这种方法有助于揭示复杂关系网络中处于中心位置的潜在欺诈节点。特征向量中心性提供了对网络结构的更深入洞察，突出了对社群内连接性和流动性至关重要的节点。

```
CALL gds.eigenvector.write('pg1', {
  maxIterations: 20,
  writeProperty: 'eigenvectorCentrality'
})
YIELD nodePropertiesWritten, ranIterations
```

当我们在图投影上运行此代码时，我们现在为每个节点分配了节点中心性分数。考虑到这一点，我们可以运行以下代码来确定具有最高连接性分数的客户所在的社群：

```
MATCH (c:Client)
WITH c.WCC_ID as WCC_ID, max(c.eigenvectorCentrality) as eigenvectorCentrality
RETURN WCC_ID, ROUND(eigenvectorCentrality,2) as eigenvectorCentrality
ORDER BY eigenvectorCentrality DESC
LIMIT 5
```

执行此Cypher查询后，我们可以看到社群1865拥有连接性分数最高的客户。下图显示Lauren Hayden是该社群中中心性分数最高的客户，分数为0.32：

![](img/e2c6529c9c91e5e69d13e1c6ed43680a_230_0.png)

**图10.7：** *使用特征向量算法的节点中心性*

虽然Lauren Hayden在该社群内连接性很高，导致特征向量分数很高，但该社群仍然相对较小。在大规模欺诈检测中，节点中心性算法极其重要，因为它们有助于精确定位网络中的主要作恶者。

在欺诈检测中，识别初始线索对象以协助调查团队非常重要。大规模犯罪网络庞大而笨重。鉴于所涉及数据的敏感性和通常的机密性，调查人员需要仔细筛选信息。这种仔细的分析至关重要，因为它确保了发现的准确性，维护了调查的完整性，并保护了个人隐私。因此，实施精确高效的数据分析方法（如本文所述的方法）对于隔离关键对象和解开更广泛的欺诈活动网络变得非常宝贵。

## 结论

在本章中，我们探讨了欺诈检测的复杂性，并利用Neo4j的力量来解开连接之网。利用模拟数据，我们模拟了现实场景，以说明图技术如何揭露欺诈。

最初，我们使用数据库转储加载数据库，并基于交易和共享标识符（如电话、电子邮件和社保号）探索了客户之间的关系。我们还采取了重要步骤，基于这些共享联系在客户之间创建直接连接。

处理可能存在伪造数据的大型网络的一个重要方面是检查和标记“*超级节点*”的存在。超级节点可以作为欺诈分析的起点，因为这些是网络中最大连接数的直接计数。然而，如果这些不是客户之间的“真实连接”（例如，“NA@NONE.com”电子邮件地址），这些也可能被证明是有问题的。我们探讨了标记和从分析中移除这些连接的技术。

此外，我们实现了图算法，如社区检测、节点中心性和最短路径技术，以说明我们如何利用知识图谱的力量使大型网络的分析更易于管理和高效。这些技术揭示了潜在欺诈团伙中的核心人物，为欺诈检测提供了宝贵的见解。

总之，本章展示了Neo4j在解开复杂欺诈团伙方面的功效。通过详细的方法，我们使用模拟数据并处理了现实世界的欺诈检测挑战，突出了图数据库在现代数据分析和刑事调查中的重要性。

在下一章中，我们将总结关于图数据科学的讨论，并探讨这些分析在未来可能的样子。这项技术每天都在不断扩展和变化，未来有着巨大的机遇。

## 多项选择题

1. 识别联系：在使用Neo4j进行欺诈检测的背景下，以下哪个属性通常不用于将客户联系在一起？
    a. 社保号
    b. 喜欢的颜色
    c. 电子邮件地址
    d. IP地址
2. 理解图算法：在Neo4j中，哪种图算法通常用于欺诈分析中的社区检测？
    a. 最短路径
    b. PageRank
    c. 弱连通分量
    d. A*算法
3. 探索节点关系：在我们的Neo4j欺诈检测数据集中，两个Client节点之间的‘SHARED_IDENTIFIERS’关系表示什么？
    a. 两个客户拥有相同的银行账户
    b. 两个客户受雇于同一家公司
    c. 两个客户共享共同的标识符，如社保号、电子邮件或电话
    d. 两个客户在同一时间进行了交易

## 答案

1. b
2. c
3. c

## 结语摘要

## 图数据科学的未来

## 引言

现在让我们回顾一下我们迄今为止在图数据科学方面的旅程。我们已经探索了这种以节点和关系形式存储数据的方法如何释放数据的隐藏潜力，以发现新的模式和新的见解。我们展示了如何解开复杂的连接网络以突出网络中的关键影响者，如何创建客户社群，以及如何将嵌入的力量与知识图谱的可解释性相结合。

正如我们的大脑将人和互动视为网络一样，我们也应该以代表数据真实本质的格式存储数据。这样，我们就能理解联系和互动。以这种格式存储数据也对我们有益，因为我们可以运行专门为图数据结构设计的算法，如节点中心性、社区检测和图神经网络算法。

在本章中，我们试图利用我们所学的知识，对该技术的未来形成合理的展望。虽然我们已经深入探讨了图数据科学的现状及其能力，但我们相信这个领域正在快速发展。让我们探索图数据科学未来可能继续扩展的领域。

## 图技术的演进

“大数据”的格局正经历一场由数据量和复杂性呈指数级增长所驱动的重大转变。挑战不再仅仅在于处理海量数据，更在于从中提取有价值的信息和可操作的洞察。这种对更深层次理解的需求，正推动着图技术的演进。

图数据科学已成为这个数据转型与知识提取新时代不可或缺的工具。其库正在迅速扩展，新的算法被设计出来以应对这些日益复杂的数据挑战。这些新算法代表了数据分析的范式转变，因为它们超越了行列的局限，提供了一种解决复杂、相互关联问题的整体性方法。

这种旨在解锁知识新维度的范式转变，与**大语言模型（LLMs）**的进步直接相关。将LLM嵌入存储在知识图谱中，是一个及时且必要的整合机遇。与GPT等模型的这种整合，提供了一个革命性的机会，能够以以前不可能的方式理解结构化和非结构化数据之间的上下文关系。这些协同效应为数据科学开辟了一个新的前沿领域。

随着我们持续见证数据规模和复杂性的增长，知识图谱与LLM结合的重要性将愈发凸显。通过这样做，我们不仅在管理数据方面取得了重大进展，更在理解数据并释放其全部潜力方面取得了显著进步。

## 本书核心要点

本书是通往图数据科学这一迷人领域的综合指南，融合了基础理论与实践应用。它旨在帮助那些涉足此领域的初学者，以及希望在LLM和知识图谱新时代深化理解和技能的资深从业者。

我们首先回顾了图数据科学的基础知识。我们讨论了节点、关系和属性之间的区别，它们构成了我们知识图谱分析的基础构建块。我们还介绍了数据建模和数据导入，这些是高级主题的起点。

本书的一个重要亮点是Python与Neo4j的整合，它结合了Python编程语言的灵活性以及Neo4j数据库的工具包和处理能力，提供了强大的数据库内分析功能。我们讨论了Python如何增强Neo4j的功能，两者结合可以使数据科学家能够快速将图数据科学的力量融入他们的生产流水线。

数据建模和导入技术对于图数据科学项目至关重要。数据集的规模和复杂性要求采用特定技术，包括从CSV、JSON和API等常见来源导入数据。我们还介绍了如何将数据库转储文件加载到Neo4j Desktop和Aura数据库中。最后，我们讨论了Admin导入，这是将新数据导入Neo4j的最快方式。

我们还深入探讨了掌握Cypher查询语言。Cypher被用于多种图数据库技术，最初由Neo4j创建。我们探索了基本的CRUD（创建、读取、更新、删除）命令，以及更高级的模式匹配、聚合和子查询。本书还涵盖了Profile和Explain命令，用于调优Cypher查询的性能。

关于图数据科学的可视化，我们讨论了可视化呈现图数据之间连接的关键作用。通常，分析师会使用电子表格来解读文本和数字之间的联系。使用Neo4j Bloom等工具进行可视化，可以将数据转换为更易于访问、更直观且可操作的格式。除了Bloom，我们还研究了提供扩展功能和自定义选项的第三方工具和Python库。

通过将OpenAI的ChatGPT集成到我们的工作流中，我们展示了数据流水线的新可能性。我们演示了如何通过添加文本内容并相应更新知识图谱，用AI洞察来增强图数据。我们还展示了如何直接在Neo4j中将这些文本转换为嵌入向量，即保留文本上下文信息的计算机可读向量。直接在Neo4j中存储嵌入向量的能力非常强大，因为我们只需嵌入文本一次，将其存储在数据库中，然后就可以从这些嵌入向量中提取海量信息。我们展示了如何通过比较两个文本嵌入向量之间的距离来运行文本间的相似性搜索。这种方法使我们能够根据嵌入向量之间的距离，通过新的关系将两个相似的文本链接起来，从而更新知识图谱。

**检索增强生成（RAG）**的概念代表了利用GPT-4等LLM的嵌入输出，实现高效准确文本信息检索的一次飞跃。向量索引在需要快速访问信息的大规模应用中至关重要。Neo4j支持向量索引，使我们能够以Neo4j作为后端数据库构建RAG应用。

我们还介绍了Neo4j中众多图数据科学算法中的一部分，这些算法有助于解决节点重要性、社区检测、路径查找和图嵌入等主题。其中一些算法通过实际示例进行了说明，包括食谱数据集。通过参考Neo4j文档，可以发现更多算法。

个性化推荐在Netflix、亚马逊和谷歌等大公司当前提供的数据产品中非常普遍。通过对用户行为和偏好进行建模，我们可以构建机器学习模型，将列表中优先级最高的项目优先推荐。例如，如果你计划做饭但只有几种食材，我们可以根据你过去的烹饪经验（如果我们有这些数据）、包含可用食材的高评分食谱，为你推荐最佳食谱，并按评分从高到低排序。推荐引擎的用例持续增长，灵活的知识图谱结合基于LLM的嵌入，提供了一种独特的、可扩展的方法来应对最具挑战性和最有价值的数据问题。

最后，我们深入探讨了书中的欺诈检测主题。我们展示了知识图谱如何帮助解开复杂的欺诈计划，甚至帮助我们定位每个社区中最具影响力的恶意行为者。基于图的欺诈解决方案是当今复杂连接世界中唯一可行的解决方案。通过分析任何和所有连接标识符（如电话、电子邮件、银行账户、IP地址等），揭示看似无关的参与者和客户之间的多重连接，从而突出显示丰富的欺诈者社区，这只有通过图分析才成为可能。借助图数据科学的力量，我们现在可以向调查人员提供更少误报、更大风险缓解金额的线索，使数据科学家和调查人员的工作都变得更加轻松。

## 索引

### A

- ACID 事务
  - 关于 28
  - 基础 28
- 管理员导入
  - 关于 41, 42
  - 优点 41
  - 运行步骤 42
- Anaconda
  - 参考链接 12
- APOC
  - 安装 19
  - 任务 19
- Aura 图数据库
  - 参考链接 23

### B

- 本书核心要点 167-169

### C

- 中心性算法
  - 关于 126
  - PageRank 算法 126-128
- 使用 ChatGPT 97-100
- chunk_size 117
- 社区检测
  - 关于 128
  - Louvain 算法 129-131
- Cypher 18
  - 关于 31
  - 查询 31, 32
- Cypher 查询类型
  - 执行数据库操作 73-75
  - 操作数据 60
  - 查询个人数据 54-56
  - 查询包含数据的食谱 56-59
- Cypher 查询关键元素
  - LIMIT 子句 53
  - MATCH 子句 53

### D

- 数据导入
  - 关于 33
  - 又称预处理 33, 34
  - 使用 Cypher 创建数据 34, 35
- 数据科学 2
- 度函数
  - 关于 64
  - 数据库，确定 64, 66
- 度函数，类别
  - 度 64
  - 入度 64
  - 出度 64

### E

探索性数据分析 (EDA) 102, 103

### F

- 欺诈检测
  - 数据集，分析 153-155
  - 图数据科学 159-164
  - 方法 156
- 欺诈检测，属性
  - 银行账户 156
  - 电子邮件 155
  - 雇主 156
  - 互联网协议 (IP) 155
  - 电话 155
  - 实体地址 156
  - 社会安全号码 (SSN) 155
  - 可疑活动报告 (SAR) 155

### G

- Gephi 7
- 图
  - 关于 3
  - 概念 3-5
  - 知识 5, 6
- 图数据库
  - 关于 28
  - 优势 29
  - 特性 29
  - 术语，概念 29, 30
- 图数据库，关键方面
  - ACID 事务 28
  - 无索引邻接 28
  - 原生图存储 28
  - 可扩展性 28
- 图数据科学 (GDS)
  - 安装 19
- 图投影
  - 关于 66
  - 组合要素 72
  - 基础 66-68
  - 食谱关系，创建 68-71
- GraphSAGE 137-140
- 图技术
  - 数据科学，新兴 167
  - 演进 167
  - 大语言模型，连接 167
- 图遍历 30

### H

Hello World 13

### L

- 链接预测
  - 关于 134
  - Adamic-Adar 指数 134-136
- Louvain
  - 关于 129-131
  - 阶段 129

### M

机器学习 2, 3

### N

- Neo4j 5
  - 高级，过滤 60-63
  - 取消查询 73
  - ChatGPT，增强 105-108
  - 云，配置 26
  - 使用 Python 导入 CSV 43-45
  - Cypher 18
  - 数据，导入 35-40
  - 探索性数据分析 (EDA) 102, 103
  - 图数据库 28
  - 安装 20
  - 本地机器，安装 20-22
  - 长时间运行的查询 72
  - 本地部署组件 26
  - Pandas，导入 46-49
  - 插件步骤 19
  - Python，连接 24-26
  - 设置 20
- Neo4j Aura 数据库 24, 23
- Neo4j Bloom
  - 关于 78
  - Cypher 查询，保存 80-82
  - 数据库，使用 79, 80
  - 探索，要素 88
  - 手动探索 88, 89
  - 节点，展开 86-88
  - 基于规则，格式化 84, 85
  - 设置 78
  - 可视化 82-84
- Neo4j 数据库
  - Aura DB，导入 100-102
- Neo4j Desktop
  - 管理员导入 41, 42
- Neo4j 图数据库 5
- Neo4j 图投影，方法
  - Cypher 投影 66
  - 原生图投影 66
- 网络嵌入
  - 图神经网络 (GNNs) 136
  - GraphSAGE 136-140
- NetworkX 6
- NetworkX，供应商工具
  - D3.js 7
  - Gephi 7
  - graphaware with hume 6
  - linkurious 6
  - Power BI 7
  - VizNetwork 包 7

### P

PageRank 算法 126-128

- 专利
  - 关于 143
  - 数据，加载 143-146
  - RAG，检索 146-148
  - 推荐 143
  - RetrievalQA 149, 150
- 专利数据库
  - 关于 103-105
  - 维度，降维 110, 111
  - 嵌入 108, 109
  - 大语言模型，集成 108
- 专利数据库，数据模型
  - 受让人 103
  - 发明人 103
  - 主题 103
- Power BI
  - 关于 90
  - 可视化 90-94
- Python
  - 关于 8
  - 最佳拟合数据集 15
  - Conda，整合 17, 18
  - 安装 12-14
  - 库 15-17
- Python 库，类型
  - Matplotlib 15
  - pandas 15
  - scikit-learn 15

### R

检索增强生成 (RAG) 143

RetrievalQA 150

### S

- 相似度算法
  - 关于 131
  - Jaccard 相似度指数 131-134
- 使用语义搜索的 Streamlit 122, 123
- 超级节点 156-159
- 超级节点，目的
  - 标准，过滤 156
  - 独立，分析 156

### T

TeslaEmbeddings 116, 117

### V

- 向量嵌入
  - 余弦相似度 116
  - 数据准备 114-117
  - 数据，存储 117-119
  - 图，增强 119-121
- 向量索引 114