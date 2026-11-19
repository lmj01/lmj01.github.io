# Community

- [the Journal of Computer Graphics Techniques, peer-reviewed,open access,and free to all](https://jcgt.org/)
- [软件工程定律](https://lawsofsoftwareengineering.com/)
- [Battle-Tested Patterns生产验证的编程模式46个模式](https://totoro-jam.github.io/battle-tested-patterns/zh/)

[Archive归档记录](https://archive.org/)


<details>
<summary> UX(User Experience用户体验) </summary>

- [Laws of UX is a collection of best practices that designers can consider when building user interfaces](https://lawsofux.com/)

## [D2](https://declarative-dragging.github.io/D2.pdf)

Declarative Dragging 


</details>

<details>
<summary> Architecture</summary>

- IaaS, Infrastructure as a service
- PaaS, Platform as a service
- SaaS, Software as a service
- IQaaS, Intelligence as a service
- [设计模式目录](https://refactoringguru.cn/design-patterns/catalog)

### Actor

- [CAF is an open source implementation of the actor model for C++ featuring lightweight & fast actor implementations, pattern matching for messages, network transparent messaging, and more.](https://www.actor-framework.org/)
- [document](https://actor-framework.readthedocs.io/en/stable/Introduction.html)

### Paradigm

[What,if anything, is a programming paradigm? Robert Harper Carnegie Mellon University April 2017](https://www.cs.cmu.edu/~rwh/papers/paradigms/paradigm.pdf)

[Programming paradigms for dummies: what every programmer should know](https://blog.acolyer.org/2019/01/25/programming-paradigms-for-dummies-what-every-programmer-should-know/)

#### Publish/Subscribe messaging paradigm

- [Publisher-Subscriber pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber)

### Functional Programming

- [FRP-Functional Reactive Programming](../nodejs/frp.md)

### UnDo-Redo

- 命令绑定事件，命令系统与事件系统联合起来才能体现起强大的灵活性，是大型与复杂的必然性

- [姆拉卡斯特关于undo/redo的文章，设计Alkemion Studio富文本编辑器](/articles/2025/undo_redo.md)

</details>

<details>
<summary> Document</summary>

## [Kids encyclopedia facts](https://kids.kiddle.co/)

Use the search form above to search for facts in the Kiddle encyclopedia (Kpedia).

## Documentation system

文档系统-程序员如何写好文档

[Divio Documentation system](https://documentation.divio.com/)
[中文翻译](https://tinggengyan.github.io/2021/10/03/the-documentation-system_how_to_write_good_document/)

## [Spec-Driven Development](https://github.com/github/spec-kit)

- [Specification-Driven Development (SDD)](https://github.com/github/spec-kit/blob/main/spec-driven.md)
- [Specification-Driven Development (SDD) - 规范驱动开发](https://hobbytp.github.io/zh/projects/code_assistant/spec-driven-dev/)


## [D2 Declarative Diagramming](https://d2lang.com/)

A modern language that turns text to diagrams

</details>

<details>
<summary> 协议</summary>

### License

[Licensecc -- a C++ software license manager](https://github.com/open-license-manager/licensecc)


### [IDL(Interface Definition Language)](https://www.omg.org/spec/IDL/)

- [An OMG® Interface Definition Language™ Publication Interface Definition Language™](https://www.omg.org/spec/IDL/4.2/PDF)

### [mqtt](https://mqtt.org/)
MQTT（Message Queuing Telemetry Transport，消息队列遥测传输协议），是一种基于发布/订阅（publish/subscribe）模式的“轻量级”通讯协议，该协议构建于TCP/IP协议上，由IBM在1999年发布。

- []()

### Fair-code

- [Fair-code, is not a software license, it describes a software model where software:一种旨在使开发人员获得报酬的开源替代方案](https://faircode.io/)

- [Fair Code vs Open Source, Which Wins The Future? ](https://fosspost.org/fair-code-open-source/)

- [editor.js](https://github.com/codex-team/editor.js)
- [AVA (AVA examples Visual Analytics) is a technology framework designed for more convenient visual analytics.](https://github.com/antvis/AVA)
- [n8n - Workflow automation tool](https://github.com/n8n-io/n8n)
- [Moveable is Draggable, Resizable, Scalable, Rotatable, Warpable, Pinchable, Groupable, Snappable](https://github.com/daybrush/moveable)
- [rrweb refers to 'record and replay the web', which is a tool for recording and replaying users' interactions on the web](https://github.com/rrweb-io/rrweb)

### [SWIG](https://swig.org/)

SWIG is a software development tool that connects programs written in C and C++ with a variety of high-level programming languages. SWIG is used with different types of target 

languages including common scripting languages such as Javascript, Perl, PHP, Python, Tcl and Ruby.

### DICOM

- IODs Information Object Definitions信息对象定义
- SOPs Service-Object Pairs服务对象配对，

</details>

<details>
<summary> 开源Tools</summary>

- [这是一款开源、多语言、自托管的项目管理工具，兼容了 Trello 和 Notion 的特点](https://www.focalboard.com/)
- [github](https://github.com/mattermost/focalboard)
- [款开源、安全、跨平台的密码管理器。该项目是采用 C++ 开发的免费、离线、无广告的密码管理工具](https://github.com/keepassxreboot/keepassxc)
- [同步程序Syncthing is a continuous file synchronization program.](https://syncthing.net/)
    - [github](https://github.com/syncthing/syncthing)

- [Khronos Standards community discussions github-account](https://community.khronos.org/)
- [The three.js community discourse. github-account](https://discourse.threejs.org/)

## 软件

### [debloat replace the junk](https://debloat.dev/)
开源替换软件的分类，可以找到收费软件的替代品，不一定适合，但是可以参考。

</details>

<details>
<summary> 新架构思想</summary>

软件架构是很重要的，都是很差的代码，但是能不能替换代码是重要的维护一环，如果能替换的代码，那边目前代码写的很差都不影响。
重要的是三件事：
- 数据如何在系统中流动，当前的数据从哪里输入，输出什么以及存储哪些数据
- 用户体验如何，有明显的漏洞、糟糕的性能、前后不一致的行为吗
- 基本的抽象概念是否正确，是否误用

[cordis内核](https://github.com/cordiverse/cordis)是一个很优秀的内核空间，看其论文是与[Koishi 是一个跨平台、可扩展、高性能的聊天机器人框架Cross-platform chatbot framework made with love](https://github.com/koishijs/koishi)也是有相同的思想在里面，插件化的思维。


## 环境影响软件

在我读书时代那时候硬件是稀缺且昂贵的，那时候的人开始榨干硬件性能，就像俄罗斯软件那样。在后来的变化中，我没有理解到软件会因为性价比的改变产生开发模式的改变。在云平台越普遍的使用情况下，工程师一层层的叠加框架还能活下去，那是时代的人快速的适应。几个G的内存根本不影响，是因为的大部分人使用的硬件资源优于软件资源，硬件是一次性的可以投资，但是软件大家的习惯就是不习惯付费购买。

这个让我曾经感叹的就是公司的架构觉得了公司的软件项目的架构，人力资源匹配的就是当前公司的软件架构基础。这就是环境影响软件的开发。

当网络环境不稳定，就必然在人机交互和代码效率上走到物理极限地步去，美国和中国的云很丰富，就是这样的。而且阅读很多美国的软件架构时，都会发现很多这样的概念太多了，大家都被卷得太快地抢占式得发展，以致软件得开发模式在改变。

硅谷用架构得复杂去掩盖硬件的消耗，俄罗斯软件用代码的密度去逼退物理极限，

</details>

<details>
<summary> 开源游戏</summary>

[Pokemon Auto Chess Game. Made by fans for fans. Open source, non profit. All rights to the Pokemon Company. ](https://github.com/keldaanCommunity/pokemonAutoChess)

[online](https://pokemon-auto-chess.com/)

[supertux]()

[A free and open-source Touhou Project fangame 开发语言是C](https://github.com/taisei-project/taisei)

[DOS Games Online](https://dos.zone/)


### [ js13kGames Coding competition for web game developers, with a 13KB size limit.](https://github.com/js13kGames)
- [13th Floor - a js13kGames 2024 competition entry by @roblouie. ](https://github.com/js13kGames/13th-floor)
- [Coup Ahoo（阿胡起义）](https://github.com/js13kGames/coup-ahoo)


### [Native 32](https://bootleggames.fandom.com/wiki/Native_32)

Native 32 is a piece of hardware by the Taiwanese company Sunplus. [逆向了一个 20 年前的 DVD 播放器游戏格式，做了个Native32模拟器](https://zhuanlan.zhihu.com/p/2051661510162789725)

[A Native32 game emulator written in Rust.](https://github.com/AloysHF/Native32Emu) 有个链接给出了百度网盘的资源，游戏资源。

</details>
