---
type: output
status: draft
publish: true
draft: true
title:
description:
date: 2026-11-29
tags:
  - chrome
  - exploit
  - V8
categories:
  - 二进制安全
---

Chrome 漏洞利用（Chrome Exploitation）是现代浏览器安全研究中最重要的技术方向之一。它不仅涉及浏览器自身的漏洞，还涉及 JavaScript 引擎、操作系统内存管理、进程隔离、IPC 通信、GPU、操作系统内核等多个安全边界。
如果从安全研究和漏洞利用技术的角度来看，Chrome 的发展史实际上就是一场持续升级的攻防博弈：
- 早期：利用 JavaScript 引擎的内存破坏漏洞，实现浏览器进程内代码执行。
- 中期：绕过 DEP、ASLR、CFG 等操作系统安全缓解机制。
- 随后：突破 Chrome Sandbox，实现从 Renderer 到 Browser 或操作系统的逃逸。
- 现代：利用多个漏洞组成 Exploit Chain，完成 Renderer RCE、Sandbox Escape，甚至 Kernel Privilege Escalation。
- 当前：V8 JIT、WebAssembly、垃圾回收、共享内存、跨进程通信及硬件安全机制成为重要研究方向。
有一个概念需要先明确：
**Chrome 漏洞（Vulnerability）不等于 Chrome 漏洞利用（Exploit）。**
一个漏洞可能只能造成崩溃，而一个完整的利用链需要将漏洞转化为可控的内存状态、执行能力，并跨越必要的安全边界。
## 一、先理解 Chrome 的安全架构
研究 Chrome Exploitation，首先要理解 Chrome 的多进程架构。因为 Chrome 的安全机制决定了漏洞利用的难度和最终影响范围。

[![Escaping the Chrome Sandbox with RIDL - Project Zero|854](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-01.jpg)](https://projectzero.google/2020/02/escaping-chrome-sandbox-with-ridl.html)

### 1\. Chrome 的主要进程

| 进程 | 主要职责 | 安全研究价值 |
|--------|--------|--------|
| Browser Process | 浏览器核心管理、标签页管理、权限控制 | 高价值攻击目标 |
| Renderer Process | Blink 页面渲染、JavaScript 执行 | 传统 Web 漏洞主要入口 |
| GPU Process | GPU 加速、图形渲染 | 图形驱动和 IPC 攻击面 |
| Network Service | 网络请求、协议处理 | 网络协议解析攻击面 |
| Utility Process | 音视频、数据处理等 | 独立服务攻击面 |

其中，Renderer Process 是传统浏览器漏洞利用最重要的入口，当用户访问恶意网页时，攻击者通常首先尝试在 Renderer 中触发漏洞。
但 Renderer 受到 Sandbox 限制：
- 无法任意访问本地文件。
- 无法任意启动系统进程。
- 无法直接访问大量系统资源。
- 无法自由操作其他进程的内存。
- 受到操作系统权限和 Chrome 自身 IPC 安全机制的双重限制。
因此，现代 Chrome 利用通常需要解决两个不同的问题：

![](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-00.png)

这是典型的多阶段利用模型，并非每个 Chrome 漏洞都能完成全部阶段。理解这套架构之后，再看 Chrome 漏洞利用技术的历史，就会非常清晰。
## 二、Chrome 漏洞利用的历史演进
我把整个发展过程划分为六个阶段。这里的时间线不是说某种技术在某一年突然出现，而是指当时最具代表性的攻击方式和攻防重点。
### 第一阶段：2008-2012 年--浏览器内存破坏与早期沙箱突破
`(早期浏览器 Exploitation)`
[![WT-4072, Rendering Web Content at 60fps, by Vangelis Kokkevis, Antoine Labour and Brian Salomon | PDF|864](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-02.jpg)](https://www.slideshare.net/slideshow/wt4072-rendering-web-content-at-60fps-by-vangelis-kokkevis-antoine-labour-and-brian-salomon/28535210) 
[![Pinkie Pie Pwns Chrome for the Second Time to Get $60,000 - Softpedia|865](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-03.jpg)](https://news.softpedia.com/news/Pinkie-Pie-Pwns-Chrome-for-the-Second-Time-to-Get-60-000-298383.shtml)

这是 Chrome 安全架构和早期漏洞利用技术形成的阶段，Chrome 从设计之初就采用多进程架构和沙箱机制，这使它与当时许多传统浏览器存在明显区别。
早期攻击研究主要围绕以下漏洞类型：
**1\. 内存破坏漏洞**
主要集中在：
- Heap Buffer Overflow：堆缓冲区溢出。
- Integer Overflow：整数溢出。
- Use-After-Free（UAF）：释放后使用。
- Type Confusion：类型混淆。
- Out-of-Bounds Access：越界访问。
**2\. JavaScript 引擎漏洞**
Chrome 使用 V8 执行 JavaScript，V8 的优化编译器、对象布局、数组元素表示和垃圾回收机制，都可能引入内存安全问题。早期研究者开始探索如何将 JavaScript 层面的异常行为转化成底层内存破坏。
**3\. Sandbox Escape**
这一时期最值得关注的事件是 2012 年 Pwnium 2，Pinkie Pie 展示了一个完整 Chrome 利用链：
1. 利用 WebKit SVG 漏洞攻破 Renderer。
2. 利用 IPC 层的另一个漏洞突破 Chrome Sandbox。
3. 最终实现完整 Chrome 利用。

这次攻击获得了 6 万美元奖励。
它的重要意义在于：攻击者证明了浏览器内存漏洞和 IPC 漏洞可以组合成完整的沙箱逃逸链。\[[Chromium Blog: Pwnium 2: results and wrap-up](https://blog.chromium.org/2012/10/pwnium-2-results-and-wrap-up_10.html?version=published%253Fvisited%3Dtrue&utm_source=chatgpt.com)\]

**这一阶段的技术特点：**

| 研究方向              | 核心目标                 |
| ----------------- | -------------------- |
| Heap Exploitation | 控制堆内存状态              |
| V8 Exploitation   | 将 JS 行为转化为内存破坏       |
| IPC Exploitation  | 寻找跨进程边界的安全问题         |
| Sandbox Escape    | 从 Renderer 逃逸到更高权限进程 |
这一时期奠定了后来 Chrome Exploit Chain 的基本模式。
### 第二阶段：2013-2016 年--现代浏览器 Exploit 技术成熟
`(现代内存利用技术形成)`
[![Pinkie Pie Pwns Chrome for the Second Time to Get $60,000 - Softpedia](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-03.jpg)](https://news.softpedia.com/news/Pinkie-Pie-Pwns-Chrome-for-the-Second-Time-to-Get-60-000-298383.shtml)

[![Understanding V8's Bytecode|650](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-04.jpg)](https://www.fhinkel.rocks/posts/Understanding-V8-s-Bytecode)

[![Bypassing DEP using ROP | PPTX|653](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-05.jpg)](https://www.slideshare.net/slideshow/bypassing-dep-using-rop/153236748)
[![Zero Day Initiative — Announcing Pwn2Own Vancouver for 2023|637](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-06.jpg)](https://www.zerodayinitiative.com/blog/2023/1/11/announcing-pwn2own-vancouver-for-2023)

这一阶段的核心变化是：**攻击者不再满足于触发内存破坏，而是开始系统性研究如何绕过操作系统和浏览器的安全缓解机制。**
#### 1\. 从简单内存破坏到 Exploit Primitive
漏洞利用研究开始强调 `Primitive`（原语）。
常见的原语包括：

| Primitive | 含义 | 利用价值 |
|--------|--------|--------|
| Address Leak | 地址泄露 | 降低 ASLR 的保护效果 |
| Arbitrary Read | 任意地址读取 | 读取对象、指针和内存布局 |
| Arbitrary Write | 任意地址写入 | 修改关键数据 |
| Type Confusion | 类型混淆 | 造成对象解释错误 |
| UAF | 释放后使用 | 利用对象生命周期错误 |
| OOB | 越界访问 | 访问对象边界之外的内存 |
需要注意：这些原语并不是每个漏洞都能提供的，而且原语的权限和范围也可能受到沙箱或其他隔离机制限制。
#### 2\. ASLR、DEP 成为重点
当时的利用技术必须面对两个重要机制：
- ASLR（Address Space Layout Randomization）：随机化内存布局。
- DEP / NX（Data Execution Prevention）：阻止在不可执行内存中执行代码。
攻击者开始研究：
- 信息泄露与地址随机化绕过。
- ROP（Return-Oriented Programming）。
- JIT 内存管理与代码执行限制。
- 堆布局可预测性与对象生命周期。
#### 3\. Flash 成为重要攻击目标

在这一时期，Chrome 的攻击面并不只有 V8 和 Blink，Flash 插件曾经是非常重要的漏洞入口。浏览器和操作系统的插件隔离机制也成为攻击链研究对象。
Google 后来逐步限制 Flash 的自动运行，并在 Chrome 88（2021 年 1 月）中移除了 Flash 支持。
这导致攻击研究逐渐转向浏览器自身的 JavaScript 引擎和渲染组件。\[[Google Online Security Blog: What's up with in-the-wild exploits? Plus, what we're doing about it.](https://security.googleblog.com/2022/03/whats-up-with-in-wild-exploits-plus.html?m=1&utm_source=chatgpt.com)\]
这一阶段最重要的变化：**从单纯寻找漏洞，转向寻找漏洞之后可以获得什么能力，以及这些能力如何绕过安全缓解机制。
### 第三阶段：2017-2019 年--V8 JIT 成为核心攻击面
`(V8 Exploitation 兴起)`
[![Web Browser Anatomy – Val's Tech Blog](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-07.jpg)](https://valerii-udodov.com/posts/web-browser-anatomy/)

[![V8 CVE-2021-21224 Renderer RCE Root Cause Analysis | s1r1us Blog|625](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-08.jpg)](https://s1r1us.ninja/posts/v8-rca/)

[![Problems about Math.Expm1 Bug in V8|628](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-09.jpg)](https://mem2019.github.io/jekyll/update/2019/09/05/Problems-About-Expm1.html)

[![V8 Design History - CTF Wiki|639](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-10.jpg)](https://ctf-wiki.org/pwn/browser/chrome/js-engine/history/)

[![Chrome Browser Exploitation, Part 2: Introduction to Ignition, Sparkplug and JIT Compilation via TurboFan - Jack Hacks|650](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-11.jpg)](https://jhalon.github.io/chrome-browser-exploitation-2/)


这是 Chrome 漏洞研究史上非常重要的转折点，研究者开始大量关注 V8 的 JIT 编译器。
#### 1\. 为什么 JIT 是高价值攻击面？

JavaScript 引擎需要将动态语言转换为机器码，以提高执行效率，V8 的基本执行过程可以抽象为：**JIT 优化会根据运行时类型、对象结构和执行情况做出假设。
例如：
- 一个变量通常是整数。
- 一个对象通常具有固定的 Shape。
- 一个数组通常具有某种固定的 Elements Kind。
- 某个对象访问不会产生别名冲突。
如果编译器的假设与实际执行状态不一致，就可能产生类型混淆、越界读写等内存安全问题。
#### 2\. Crankshaft 与 TurboFan
V8 历史上出现过多个重要的优化编译器：

| 编译器          | 特点           |
| ------------ | ------------ |
| Full-Codegen | 早期机器码生成机制    |
| Crankshaft   | 早期优化编译器      |
| TurboFan     | 新一代优化编译器     |
| Sparkplug    | 非优化快速基线编译器   |
| Maglev       | 中间层优化编译器     |
| Turboshaft   | 新一代编译器 IR 架构 |
这些编译器的变化不仅影响性能，也影响漏洞研究方向。
#### 3\. Type Confusion 成为经典利用入口
Type Confusion 是 V8 漏洞利用中非常重要的一类问题。
例如，编译器认为某个位置存储的是 JavaScript 对象，但运行时该位置实际上可能存储另一种类型的数据。
**这种错误可能造成：**
- 对象指针被错误解释。
- 数组元素类型不匹配。
- 内存访问边界检查失效。
- 对象属性访问发生异常。
#### 4\. 典型案例：CVE-2017-5070

Google Project Zero 在 2021 年发布的 Chrome 实战攻击分析中，详细介绍了这个漏洞。该漏洞涉及 Crankshaft 的别名分析问题，错误的编译器优化造成对象 Map 状态判断失效，最终产生对象指针与浮点数之间的类型混淆。
这个案例说明：**编译器优化正确性本身就是浏览器安全边界的一部分。**
\[[In-the-Wild Series: Chrome Exploits](https://projectzero.google/2021/01/in-wild-series-chrome-exploits.html?utm_source=chatgpt.com)\]
### 第四阶段：2020-2021 年--真实攻击链与 JIT Exploitation 的成熟
`(真实世界攻击案例)`
[![Google unravels state-of-art Android and Windows exploit chains - iTnews](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-12.jpg)](https://www.itnews.com.au/news/google-unravels-state-of-art-android-and-windows-exploit-chains-559699)

[![V8 Heap Sandbox Escape with Regexp - 1 | c0w5un’s blog](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-13.jpg)](https://kangwoosun.github.io/v8/2024/11/25/v8_sandbox_escape.html)

[![CVE-2025–10585 Explained | Inside the Chrome V8 Zero-Day Exploit | by Motasem Hamdan | Medium](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-14.jpg)](https://motasemhamdan.medium.com/cve-2025-10585-explained-inside-the-chrome-v8-zero-day-exploit-e886556e668c)

[![My Take on Chrome Sandbox Escape Exploit Chain | by Adam Jordan | The Startup | Medium](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-15.jpg)](https://medium.com/swlh/my-take-on-chrome-sandbox-escape-exploit-chain-dbf5a616eec5)

[![Out of bound write in v8 javascript engine (CVE-2024-0517) - vsociety](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-16.jpg)](https://www.vicarius.io/vsociety/posts/out-of-bound-write-in-v8-javascript-engine-cve-2024-0517)

[![Cleanly Escaping the Chrome Sandbox - Theori BLOG](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-17.jpg)](https://theori.io/blog/cleanly-escaping-the-chrome-sandbox)

[![In-the-Wild Series: October 2020 0-day discovery - Project Zero](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-18.jpg)](https://projectzero.google/2021/03/in-wild-series-october-2020-0-day.html)

[![RCE trong Chrome: Hacker chỉ cần bạn mở trang web là đủ!](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-19.jpg)](https://fpt-is.com/goc-nhin-so/rce-trong-chrome-hacker/)

[![Действительно ли C++ — лучший язык, чтобы выстрелить себе в ногу? / Хабр](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-20.jpg)](https://habr.com/ru/companies/kaspersky/articles/787586/)

这一时期，Chrome 漏洞利用技术开始出现非常明显的专业化趋势。Project Zero 对真实攻击活动的研究尤其值得学习。
#### 1\. 2020 年攻击活动

Project Zero 在 2020 年披露了一起复杂的真实攻击活动，攻击链涉及多个浏览器和操作系统组件。其中 Chrome 利用链的重要研究对象包括网络服务及其进程架构。
Project Zero 的研究展示了如何从 Chrome Network Stack 的漏洞入手，理解跨进程攻击和安全边界问题。[[A day Several months in the life of Project Zero - Part 2: The Chrome exploit of suffering](https://projectzero.google/2020/02/several-months-in-life-of-part2.html]
#### 2\. 2021 年：V8 JIT 漏洞成为实战攻击重点

Project Zero 在《In-the-Wild Series: Chrome Exploits》中分析了一组真实攻击者使用的 Chrome 漏洞。
其中多个漏洞都来自 V8 JIT 编译器。
研究指出，这些漏洞有几个特点：
- 可以利用编译器错误的优化假设。
- 能够形成比较强的内存操作原语。
- 不同 JIT 漏洞在利用思路上具有一定共通性。
- Web Worker 可以为某些利用场景提供独立的 V8 Heap 和执行线程。
其中涉及的 CVE-2017-5070 就是典型案例。\[[In-the-Wild Series: Chrome Exploits](https://projectzero.google/2021/01/in-wild-series-chrome-exploits.html?utm_source=chatgpt.com)\]
#### 3\. PartitionAlloc 开始改变堆利用研究
Chrome 从 89 版本开始采用 PartitionAlloc 作为重要的内存分配器。这对传统 Heap Exploitation 产生了影响。
过去研究者经常关注：
- 堆块分配与释放顺序。
- 相邻对象布局。
- 堆块重用。
- 释放对象的重新分配。
PartitionAlloc 引入了更加细分的分配分区和隔离策略，使某些传统堆布局控制方法变得更加困难。但它并不意味着 UAF 或堆内存破坏不再存在。
GitHub Security Lab 对 CVE-2021-30528 的分析，就是一个非常有代表性的案例：通过 Chrome Browser Process 中 C++ 和 Java 对象生命周期交互产生的 UAF，实现 Android Chrome 沙箱逃逸。\[[The fugitive in Java: Escaping to Java to escape the Chrome sandbox](https://github.blog/security/vulnerability-research/the-fugitive-in-java-escaping-to-java-to-escape-the-chrome-sandbox/?utm_source=chatgpt.com)\]
### 第五阶段：2022-2024 年--V8 Sandbox 与纵深防御
`(现代 Chrome 安全机制)`

[![Google Introduces V8 Sandbox to Tackle Memory Corruption in Chrome](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-21.jpg)](https://zerosecurity.org/google-introduces-v8-sandbox-to-tackle-memory-corruption-in-chrome/14171/)

[![PartitionAlloc. PartitionAlloc is very well documented… | by Lurkinthedark | Medium](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-22.jpg)](https://ilurkinthedark.medium.com/partitionalloc-f5887d088c8e)

[![An Introduction to Chrome Exploitation  - Maglev Edition ::   — uf0](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-23.jpg)](https://www.matteomalvica.com/blog/2024/06/05/intro-v8-exploitation-maglev/)

[![\[Research\Starting Chrome Exploitation with Type Confusion 101 ^-^☆ Part 4.(EN) - hackyboiz|679](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-24.jpg)](https://hackyboiz.github.io/2025/10/10/OUYA77/Chrome_part4/en/)

[![Starting Chrome Exploitation with Type Confusion 101 ^-^☆ Part 4.(EN) - hackyboiz](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-25.jpg)](https://hackyboiz.github.io/2025/10/10/OUYA77/Chrome_part4/en/)

[![My Take on Chrome Sandbox Escape Exploit Chain | by Adam Jordan | The Startup | Medium](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-15.jpg)](https://medium.com/swlh/my-take-on-chrome-sandbox-escape-exploit-chain-dbf5a616eec5)

[![Chrome users get Site Isolation by default to ward off Spectre attacks - Help Net Security|667](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-26.jpg)](https://www.helpnetsecurity.com/2018/07/13/chrome-67-spectre-protection/)

[![V8 Heap Sandbox Escape with Regexp - 1 | c0w5un’s blog|670](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-13.jpg)](https://kangwoosun.github.io/v8/2024/11/25/v8_sandbox_escape.html)

这是我认为研究现代 Chrome Exploitation 时必须重点掌握的阶段。
因为 Chrome 的防御思路发生了变化：**以前主要依靠进程隔离、操作系统保护和漏洞修复。现在则进一步在 JavaScript 引擎内部建立更细粒度的内存隔离。**
#### 1\. MiraclePtr

MiraclePtr 是 Chromium 推进的 UAF 缓解技术之一。
它通过对特定类型的指针和内存分配进行保护，降低部分悬空指针被重新利用的风险。
Google 在 2024 年发布的零日漏洞回顾中提到：
- 2022 年推出 MiraclePtr。
- 此前已知可利用 Chrome Bug 中，UAF 占据很大比例。
- 2023 年首次没有发现被实战利用的 Chrome UAF 零日漏洞。
但这里需要区分：这不代表 Chrome 不再存在 UAF，而是说明特定攻击方式受到了有效遏制。\[[Google   2024 March Investing in Exploit Mitigati](https://storage.googleapis.com/gweb-uniblog-publish-prod/documents/Year_in_Review_of_ZeroDays.pdf?utm_source=chatgpt.com)\]
#### 2\. V8 Sandbox
[![OSCHINA - 开源 × AI · 开发者生态社区](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-27.jpg)](https://www.oschina.net/news/286633/v8-engine-sandbox)

V8 Sandbox 是这一时期最值得关注的安全技术之一。它的核心设计思想是：
**即使攻击者成功破坏 V8 Heap，也尽量不让破坏扩散到整个 Renderer 进程的地址空间。**
传统情况下，V8 Heap 中的内存破坏可能进一步影响宿主进程中的其他数据结构。
V8 Sandbox 则通过限制 V8 内部可访问的内存范围、隔离外部指针等方式，降低内存破坏的影响范围。
其关键设计包括：

| 技术 | 主要目的 |
|--------|--------|
| Sandbox Memory Cage | 限制 V8 内部内存访问范围 |
| Pointer Compression | 缩小和管理对象指针表示 |
| External Pointer Table | 管理指向 Sandbox 外部的指针 |
| Code Pointer Table | 隔离和管理代码指针 |
| Sandbox Checks | 检查关键内存访问是否越界 |

需要特别区分：
- Chrome Sandbox：进程级沙箱。
- V8 Sandbox：V8 内部的内存隔离机制。
它们不是同一个东西。
2024 年 4 月，V8 团队宣布 V8 Sandbox 经过多年开发后不再被视为实验性安全功能，并纳入 Chrome Vulnerability Reward Program。\[[The V8 Sandbox](https://v8.dev/blog/sandbox?utm_source=chatgpt.com)\]
#### 3\. Site Isolation
Site Isolation 是另一个重要变化。
它将不同站点的数据隔离到不同的 Renderer 进程中，降低一个站点攻破 Renderer 后直接读取其他站点数据的风险。它特别重要的背景是 Spectre 等侧信道攻击。
Site Isolation 并不能阻止所有内存破坏，但可以改变攻击者能够访问的数据范围。
#### 4\. 安全缓解机制的叠加
现代 Chrome 已经形成多层防御体系：
## 现代 Chrome Defense in Depth
这意味着现代浏览器攻击通常不能只依靠一个内存破坏漏洞完成所有事情。
### 第六阶段：2025-2026 年--多层隔离、复杂利用链与内存安全
`(当前研究方向)`

[![Google Introduces V8 Sandbox to Tackle Memory Corruption in Chrome](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-21.jpg)](https://zerosecurity.org/google-introduces-v8-sandbox-to-tackle-memory-corruption-in-chrome/14171/)

[![CSDL | IEEE Computer Society](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-28.jpg)](https://www.computer.org/csdl/proceedings-article/sp/2025/223600a039/21B7QrWwN20)


到了这个阶段，Chrome 漏洞研究的难点已经不只是寻找一个可以触发内存破坏的 Bug，而是要理解多个安全机制之间的交互。
理解以下五个方向现代研究趋势。
**1\. V8 Sandbox Bypass**
V8 Sandbox 的出现改变了传统 V8 利用的目标。以前，V8 Heap 内存破坏可能进一步影响 Renderer 进程中的其他数据。现在，研究者还需要分析：
- Sandbox 边界的正确性。
- 外部指针的管理。
- 对象引用和生命周期。
- Sandbox 检查的完整性。
- V8 与宿主进程之间的数据交互。
需要强调，获得 V8 Sandbox 内部的读写能力，并不等于获得整个 Renderer 的任意读写能力，更不等于 RCE。
**2\. Mojo IPC Exploitation**
Mojo 是 Chromium 重要的进程间通信机制。它连接 Renderer、Browser、Network Service、GPU 等进程。
现代 IPC 安全研究重点包括：
- 接口权限检查。
- 参数校验。
- 消息生命周期。
- Handle 与对象引用管理。
- 不可信 Renderer 对 Browser 接口的调用边界。
- 不同进程之间的信任关系。
与传统的单进程内存破坏不同，IPC 漏洞有时涉及的是设计层面的安全问题。
**3\. JIT 与 WebAssembly**
V8 的 JIT 和 WebAssembly 编译器仍然是值得重点关注的研究方向。
尤其是：
- TurboFan 优化错误。
- Maglev 编译器错误。
- Turboshaft IR 转换问题。
- Wasm 类型系统与类型验证。
- Bounds Check Elimination。
- 对象初始化与类型不变量。
例如，2024 年的 CVE-2024-0517 就是 V8 中的越界写漏洞；CVE-2024-7971 则是被实战利用的 V8 类型混淆漏洞。\[[Chrome ZeroDay Vulnerabilities](https://cert.europa.eu/publications/security-advisories/2024-088/pdf?utm_source=chatgpt.com)\]
**4\. Memory Safety 与硬件防护**
现代研究也开始更多关注硬件提供的内存安全机制。例如 ARM MTE（Memory Tagging Extension），可以通过内存标签检测部分非法内存访问。
另外，C++ 内存安全问题的长期解决方案还包括：
- Rust 在新代码中的应用。
- 更严格的 C++ 安全规范。
- 智能指针与生命周期管理。
- Control Flow Integrity。
- 更强的运行时检查。
**5\. 从单漏洞到完整攻击链**
这是现代 Chrome Exploitation 最核心的特征。
攻击链可能涉及多个独立漏洞：

| 阶段 | 可能涉及的技术 |
|--------|--------|
| 初始入口 | HTML、JavaScript、WebAssembly |
| Renderer RCE | V8、Blink、Skia 等漏洞 |
| 内存操作能力 | 类型混淆、UAF、OOB |
| 安全机制绕过 | 地址泄露、Sandbox 边界问题 |
| Sandbox Escape | Mojo、Browser Process、GPU 等组件 |
| 系统权限突破 | 操作系统或驱动漏洞 |
这里还要区分两种目标：
- Browser-level Compromise：控制浏览器的高权限进程。
- OS-level Compromise：进一步取得操作系统层面的执行能力或更高权限。
两者不是同一回事。
## 三、Chrome 漏洞利用技术的核心分类
理解了历史之后，我们可以将 Chrome Exploitation 拆成几个技术领域。
这也是我当前开展系统性研究时采用的知识体系。
### 1\. V8 JavaScript Engine Exploitation
[![Chrome Browser Exploitation, Part 1: Introduction to V8 and JavaScript Internals - Jack Hacks|695](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-29.jpg)](https://jhalon.github.io/chrome-browser-exploitation-1/)
这是最经典的研究方向。
主要研究对象：

| 技术领域 | 研究内容 |
|--------|--------|
| V8 Heap | 对象内存布局、分配和释放 |
| Hidden Class / Map | 对象结构及类型转换 |
| Elements Kind | 数组元素表示 |
| Garbage Collection | 对象生命周期和内存回收 |
| JIT Compiler | 编译优化与类型假设 |
| WebAssembly | 类型系统、线性内存和编译器 |
其中三个概念尤其重要。
**Map**
V8 使用 Map 描述对象的结构信息，例如对象属性布局和元素类型等。
如果编译器对 Map 的假设不正确，就可能导致类型混淆。
**Elements Kind**
V8 根据数组元素的类型采用不同的内部表示。
例如，整数、浮点数和普通对象数组可能采用不同的存储策略。
类型转换和优化假设出现问题时，可能造成内存安全问题。
**Garbage Collection**
垃圾回收负责对象的生命周期管理。
GC 与对象引用、指针更新以及 JIT 优化之间的交互，是研究 UAF 和对象状态错误时的重要基础。
### 2\. Blink Exploitation
[![Towards richer colors on the Web | Darker Ink|749](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-30.jpg)](https://darker.ink/writings/Towards-richer-colors-on-the-Web)

Blink 是 Chrome 的渲染引擎。主要研究方向包括：
- DOM 对象生命周期。
- CSS 解析和样式计算。
- Layout Tree。
- SVG 处理。
- Animation。
- Event Handling。
- Frame 和 Document 生命周期。
- C++ 与 JavaScript 对象之间的绑定。
与 V8 不同，Blink 研究更关注 DOM、渲染对象和 C++ 对象之间的交互。
典型漏洞包括：
- Use-After-Free。
- Type Confusion。
- Heap Buffer Overflow。
- 对象生命周期管理错误。
### 3\. Renderer Sandbox Exploitation
这一领域研究如何突破 Renderer 的限制，重点是理解：
- Linux Namespace。
- Seccomp-BPF。
- Windows Integrity Level。
- Windows AppContainer。
- macOS Sandbox。
- Chrome 自身的进程权限模型。
这里必须结合具体操作系统分析，因为 Chrome 在 Windows、Linux、macOS 和 Android 上采用的沙箱实现并不相同。
### 4\. Mojo IPC Exploitation
[![My Take on Chrome Sandbox Escape Exploit Chain | by Adam Jordan | The Startup | Medium|807](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-31.jpg)](https://medium.com/swlh/my-take-on-chrome-sandbox-escape-exploit-chain-dbf5a616eec5)

这是现代 Chrome 漏洞研究中非常重要、但初学者容易忽略的方向。
建议重点研究：

- Mojo Interface。
- Message Pipe。
- Remote / Receiver。
- Associated Interface。
- Data Pipe。
- Shared Buffer。
- Browser-side Interface。
- 权限与调用方身份验证。
理解 Mojo 的关键不是单纯理解通信协议，而是理解：
**一个低权限进程能够要求高权限进程执行什么操作，以及高权限进程是否正确验证了请求。**
### 5\. GPU Process Exploitation
[![Isolating GPU Access in its Own Process | PDF|733](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-32.jpg)](https://www.slideshare.net/slideshow/isolating-gpu-access-in-its-own-process/112298190)
GPU Process 也是一个值得研究的攻击面。
主要涉及：
- GPU Command Buffer。
- OpenGL / Vulkan。
- ANGLE。
- Dawn / WebGPU。
- GPU Driver。
- Shared Memory。
- 图形资源生命周期。
它的复杂性在于涉及浏览器代码、图形 API、驱动和操作系统多个层次。
## 四、Chrome 漏洞利用发展时间线
下面将前面提到的技术变化放在一起。

| 时间        | 重要变化                  | 技术重点                      |
| --------- | --------------------- | ------------------------- |
| 2008-2011 | Chrome 多进程与沙箱架构发展     | 进程隔离、内存破坏                 |
| 2012      | Pwnium 2 完整 Chrome 利用 | Renderer RCE + IPC Escape |
| 2013-2016 | 浏览器利用技术成熟             | ASLR、DEP、ROP、堆利用          |
| 2017-2019 | V8 JIT 研究深入           | Type Confusion、JIT Bug    |
| 2020      | 复杂真实攻击链披露             | Network Service、跨进程攻击     |
| 2021      | V8 JIT 实战利用分析         | JIT Exploitation、UAF      |
| 2022      | MiraclePtr 等缓解机制推进    | UAF 防护                    |
| 2023      | V8 Sandbox 逐步成熟       | 内存隔离                      |
| 2024      | V8 Sandbox 纳入 VRP     | Sandbox Bypass、纵深防御       |
| 2025-2026 | 多层内存安全与复杂组件交互         | IPC、Wasm、JIT、内存安全         |

这里的 2025-2026 是研究趋势概括，并非声称所有相关防护在这两年才首次出现。
### 五、值得长期跟踪的研究资料
下面这些资料不是普通的 Chrome 使用文档，而是能够帮助你理解真实漏洞、源码实现和现代防御机制的研究材料。

[![今後は脆弱性の指摘からキッチリ90日後に情報開示 ～GoogleのProject Zeroチームがポリシーを変更 - 窓の杜|673](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-33.jpg)](https://forest.watch.impress.co.jp/docs/news/1228366.html)

**1\. Google Project Zero**
真实攻击、零日漏洞、浏览器利用技术
[Project Zero 官方研究](https://projectzero.google/?utm_source=chatgpt.com)
[历史漏洞研究归档](https://projectzero.google/archive.html?utm_source=chatgpt.com)

[![Compile and embed V8 engine in C++ application on MacOS Big Sur | by chientrm | Medium|69](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-34.jpg)](https://chientrm.medium.com/compile-and-embed-v8-engine-in-c-application-on-macos-big-sur-48587575fddf)

**2\. V8 官方技术博客**
JIT、编译器、内存管理和 Sandbox
[V8 Blog](https://v8.dev/blog?utm_source=chatgpt.com)
[The V8 Sandbox](https://v8.dev/blog/sandbox?utm_source=chatgpt.com)

[![ファイル:Chromium Logo.svg - ウィキニュース|62](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-35.jpg)](https://ja.wikinews.org/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%3AChromium_Logo.svg)

**3\. Chromium 源码与安全文档**
浏览器架构、IPC、进程隔离和安全机制
[Chromium Source Code](https://chromium.googlesource.com/chromium/src/?utm_source=chatgpt.com)
[Chromium Security](https://www.chromium.org/Home/chromium-security/?utm_source=chatgpt.com)

[![Capture the flag | GitHub Security Lab|41](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-36.jpg)](https://securitylab.github.com/ctf/)

**4\. GitHub Security Lab**
浏览器漏洞分析、C++ 内存安全和漏洞案例
[Security Lab Research](https://securitylab.github.com/research/?utm_source=chatgpt.com)

[![Google Chrome 77 Brings Site Isolation to All Users|74](/assets/posts/漫谈Chrome漏洞利用技术的发展演进史：从浏览器脚本攻击到完整沙箱逃逸与内核提权（Part-1）/chrome-exploit-37.jpg)](https://www.digitalinformationworld.com/2019/10/google-improves-site-isolation-for-stronger-chrome-browser-security.html)

**5\. Chrome Vulnerability Reward Program**
漏洞报告、奖励政策与安全研究范围
[Google Bug Hunters](https://bughunters.google.com/?utm_source=chatgpt.com)
### 六、建议重点精读的五篇文章
这些文章尤其适合从历史案例进入实际技术分析：
1. **2012：Pwnium 2** -- Pwnium 2: results and wrap-up：理解最早期完整 Chrome 利用链的典型模式。
2. **2020：Chrome Exploit of Suffering** -- Project Zero 技术分析：理解 Network Service 和跨进程利用。
3. **2021：In-the-Wild Series: Chrome Exploits** -- Project Zero 技术分析：理解 V8 JIT 漏洞如何出现在真实攻击中。
4. **2021：The Fugitive in Java** -- GitHub Security Lab 技术分析：理解 Android Chrome 的 Browser Process UAF 和沙箱逃逸。
5. **2024：The V8 Sandbox** -- V8 官方技术分析：理解现代 V8 内存隔离机制。

Google 的 2024 年零日漏洞与缓解机制回顾 很适合用来了解现代缓解机制对真实攻击的影响。
