[← 复习目录](README.md) · [综合练习](14-check.md)

# 操作系统图册

**先点主题，再看图。** 每组附有对应的解题笔记，点图片可看大图。图号只用于本图册。

[老师的六份课件](#class)　·　[01–04　CPU、I/O 与 Cache](#hardware)　·　[05–08　进程、线程与阻塞](#process)　·　[09–10　P、V 与条件通知](#pv)　·　[10　水果盘与监考](#fruit)　·　[11–13　互斥、死锁与银行家算法](#lock)　·　[14–17　CPU 时间线与调度](#schedule)　·　[18–19　分区与伙伴系统](#memory)　·　[20　分页与地址转换](#paging)　·　[21–22　分段、缺页与重试](#fault)　·　[第 7、8 章　置换与地址题](#hw)

**来源**　原图指对话里可提取的 48 个矢量图或局部元素，补了白底、标题和个别箭头。27 张补绘图根据例题数据或上下文重建，含原图表数据的复绘。另有 6 张课堂图，按老师课件重新画出关键步骤。对话里仅余按钮和文字的交互过程用静态图展开。

<a id="class"></a>

## 老师的六份课件

[看解题过程](README.md)

**01　设备打断 CPU 后，原程序从哪儿接着跑？**　课堂重画

![设备打断 CPU 后，原程序从哪儿接着跑？](figures/class-interrupt.svg)

**02　CPU 同样忙 6 分钟，利用率为什么翻倍？**　课堂重画

![CPU 同样忙 6 分钟，利用率为什么翻倍？](figures/class-jobs.svg)

**03　第 40 条指令后，为什么轮到 C？**　课堂重画

![第 40 条指令后，为什么轮到 C？](figures/class-dispatch.svg)

**04　A 做阻塞式 I/O，B 和 C 还能跑吗？**　课堂重画

![A 做阻塞式 I/O，B 和 C 还能跑吗？](figures/class-kernel.svg)

**05　两次通知，保证车门在正确的时刻开关**　课堂重画

![两次通知，保证车门在正确的时刻开关](figures/class-bus.svg)

**06　P1 获批后，第二个请求从哪一行算？**　课堂重画

![P1 获批后，第二个请求从哪一行算？](figures/class-claim.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="hardware"></a>

## 01–04　CPU、I/O 与 Cache

[看解题过程](01-04-hardware.md)

**07　CPU、内存、硬盘与 I/O 的分工**　原图

![CPU、内存、硬盘与 I/O 的分工](figures/original/p155-1.svg)

**08　周转时间包括排队、执行和阻塞**　原图

![周转时间包括排队、执行和阻塞](figures/original/p154-1.svg)

**09　一个周期里各占一半的 I/O 与 CPU**　原图

![一个周期里各占一半的 I/O 与 CPU](figures/original/p153-1.svg)

**10　读数据和处理数据可以耗时不同**　原图

![读数据和处理数据可以耗时不同](figures/original/p151-1.svg)

**11　输入、计算与保留结果**　原图

![输入、计算与保留结果](figures/original/p150-1.svg)

**12　同样的 20 ms 计算，为什么用了 25 ms？**　补绘

![同样的 20 ms 计算，为什么用了 25 ms？](figures/io-cpu.svg)

**13　MAR 存地址，MBR 存内容**　原图

![MAR 存地址，MBR 存内容](figures/original/p148-1.svg)

**14　把指令 3005 拆成操作码和设备号**　原图

![把指令 3005 拆成操作码和设备号](figures/original/p148-2.svg)

**15　Cache 命中与未命中的两条路**　原图

![Cache 命中与未命中的两条路](figures/original/p146-1.svg)

**16　100 次访问，90 次命中 Cache 后还剩几次**　原图

![100 次访问，90 次命中 Cache 后还剩几次](figures/original/p146-2.svg)

**17　换一组条件概率，磁盘访问占 6%**　原图

![换一组条件概率，磁盘访问占 6%](figures/original/p145-1.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="process"></a>

## 05–08　进程、线程与阻塞

[看解题过程](05-08-process.md)

**18　运行、就绪、阻塞三态转换**　原图

![运行、就绪、阻塞三态转换](figures/original/p145-2.svg)

**19　七状态队列，缺事件和缺内存要分开看**　补绘

![七状态队列，缺事件和缺内存要分开看](figures/seven.svg)

**20　进程里有两条线程，切换时要换什么？**　补绘

![进程里有两条线程，切换时要换什么？](figures/threads.svg)

**21　做饭与吃饭的先后关系**　原图

![做饭与吃饭的先后关系](figures/original/p142-1.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="pv"></a>

## 09–10　P、V 与条件通知

[看解题过程](09-10-pv.md)

**22　P 操作，先减再判负**　原图

![P 操作，先减再判负](figures/original/p138-1.svg)

**23　V 操作，先加再判断是否唤醒**　原图

![V 操作，先加再判断是否唤醒](figures/original/p138-2.svg)

**24　做饭完成后才能吃饭**　原图

![做饭完成后才能吃饭](figures/original/p130-2.svg)

**25　下载完成后才能打印**　原图

![下载完成后才能打印](figures/original/p129-1.svg)

**26　谁发出信号，谁等待信号**　原图

![谁发出信号，谁等待信号](figures/original/p128-1.svg)

**27　蔬菜和肉都买齐才能做饭**　原图

![蔬菜和肉都买齐才能做饭](figures/original/p127-1.svg)

**28　生产者和消费者的小图**　原图局部

![生产者和消费者的小图](figures/original/p118-1.svg)

**29　空缓冲区，消费者先拿锁会怎样**　原图

![空缓冲区，消费者先拿锁会怎样](figures/original/p139-1.svg)

**30　等待商品时占住锁的后果**　原图

![等待商品时占住锁的后果](figures/original/p138-3.svg)

**31　满缓冲区，生产者先拿锁会怎样**　原图

![满缓冲区，生产者先拿锁会怎样](figures/original/p130-1.svg)

**32　满缓冲区中两次 P 的错误次序**　原图

![满缓冲区中两次 P 的错误次序](figures/original/p123-1.svg)

**33　车位与通道形成循环等待**　原图

![车位与通道形成循环等待](figures/original/p119-1.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="fruit"></a>

## 10　水果盘与监考

[看解题过程](09-10-pv.md)

**34　水果盘参与者的小图**　原图局部

![水果盘参与者的小图](figures/original/p118-2.svg)

**35　一个盘子，两种水果，三个进程**　原图

![一个盘子，两种水果，三个进程](figures/original/p117-1.svg)

**36　盘中是苹果，谁能拿**　原图

![盘中是苹果，谁能拿](figures/original/p116-1.svg)

**37　唤醒女儿后，单格盘中的苹果**　原图局部

![唤醒女儿后，单格盘中的苹果](figures/original/p112-1.svg)

**38　单格盘中的一个苹果**　原图局部

![单格盘中的一个苹果](figures/original/p112-2.svg)

**39　一格盘，女儿能拿，爸爸不能放**　原图

![一格盘，女儿能拿，爸爸不能放](figures/original/p111-1.svg)

**40　两格盘，女儿能拿，爸爸也能放**　原图

![两格盘，女儿能拿，爸爸也能放](figures/original/p111-2.svg)

**41　五名学生和一名老师，谁在等谁？**　补绘

![五名学生和一名老师，谁在等谁？](figures/exam-gate.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="lock"></a>

## 11–13　互斥、死锁与银行家算法

[看解题过程](12-13-deadlock.md) · [互斥反例](11-locks.md)

**42　两人都看到锁空着，结果一起进去了**　补绘

![两人都看到锁空着，结果一起进去了](figures/race.svg)

**43　严格轮换，空闲的临界区也进不去**　原图

![严格轮换，空闲的临界区也进不去](figures/original/p092-1.svg)

**44　双标志后检查，双方一直忙等**　原图

![双标志后检查，双方一直忙等](figures/original/p090-1.svg)

**45　两把锁以相反顺序申请**　原图

![两把锁以相反顺序申请](figures/original/p072-1.svg)

**46　统一顺序后没有环路**　原图

![统一顺序后没有环路](figures/original/p072-2.svg)

**47　多一份资源，环路就可能被打破**　补绘

![多一份资源，环路就可能被打破](figures/resource.svg)

**48　安全、不安全与死锁的包含关系**　原图

![安全、不安全与死锁的包含关系](figures/original/p062-1.svg)

**49　找不到安全序列能说明什么**　原图

![找不到安全序列能说明什么](figures/original/p048-1.svg)

**50　银行家算法的安全性检查循环**　原图

![银行家算法的安全性检查循环](figures/original/p050-1.svg)

**51　P5 先拿到资源，能让所有进程完成吗？**　补绘

![P5 先拿到资源，能让所有进程完成吗？](figures/banker.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="schedule"></a>

## 14–17　CPU 时间线与调度

[看解题过程](15-17-scheduling.md) · [两条任务的 I/O 时间线](14-check.md)

**52　CPU 空了 10 ms，两条任务都在等什么？**　补绘

![CPU 空了 10 ms，两条任务都在等什么？](figures/timeline.svg)

**53　时间片用完，运行回到就绪**　原图

![时间片用完，运行回到就绪](figures/original/p035-1.svg)

**54　同样的四个进程，五种调度结果**　补绘

![同样的四个进程，五种调度结果](figures/schedule.svg)

**55　优先级抢占与多级反馈队列**　补绘

![优先级抢占与多级反馈队列](figures/priority.svg)

**56　接纳作业、换入换出与分配 CPU**　原图

![接纳作业、换入换出与分配 CPU](figures/original/p033-1.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="memory"></a>

## 18–19　分区与伙伴系统

[看解题过程](18-19-memory.md)

**57　绝对地址 1200 直接访问物理内存**　原图

![绝对地址 1200 直接访问物理内存](figures/original/p030-1.svg)

**58　先检查范围，再加基址**　补绘

![先检查范围，再加基址](figures/base-limit.svg)

**59　已分配区域内的浪费**　原图

![已分配区域内的浪费](figures/original/p024-1.svg)

**60　同一笔 3 MB 请求，四种算法落在哪里？**　补绘

![同一笔 3 MB 请求，四种算法落在哪里？](figures/fit.svg)

**61　256 KB 分成一对 128 KB 的伙伴**　原图

![256 KB 分成一对 128 KB 的伙伴](figures/original/p018-1.svg)

**62　伙伴系统的八次操作**　补绘

![伙伴系统的八次操作](figures/buddy.svg)

**63　释放 B 后，哪两块仍不能合并？**　补绘

![释放 B 后，哪两块仍不能合并？](figures/buddy-tree.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="paging"></a>

## 20　分页与地址转换

[看解题过程](20-paging.md)

**64　逻辑地址 1100 拆出页号 1 和偏移 76**　原图局部

**1100 ÷ 1024**

![逻辑地址 1100 拆出页号 1 和偏移 76](figures/original/p013-1.svg)

左边是页号 1，右边是偏移 76。完整过程见下一张图。

**65　逻辑地址 1100，为什么会落到物理地址 76？**　补绘

![逻辑地址 1100，为什么会落到物理地址 76？](figures/page-map.svg)

**66　20 位页号换成 18 位框号，12 位偏移不变**　原图局部

**输入**　20 位页号 ＋ 12 位偏移

![20 位页号换成 18 位框号，12 位偏移不变](figures/original/p010-1.svg)

**输出**　18 位页框号 ＋ 原有的 12 位偏移。例题给 1 GB 物理内存、4 KB 页长。

**67　快表命中，到底省了哪一步？**　补绘

![快表命中，到底省了哪一步？](figures/tlb.svg)

**68　页号 1025，怎么从两级页表里找到它？**　补绘

![页号 1025，怎么从两级页表里找到它？](figures/page-levels.svg)

**69　只用 1 字节的末页留下 4095 字节碎片**　原图

![只用 1 字节的末页留下 4095 字节碎片](figures/original/p002-1.svg)

**70　先用页表长度检查页号，再查询页表**　原图

![先用页表长度检查页号，再查询页表](figures/original/p002-2.svg)

**71　页表项里，为什么不用再存偏移？**　补绘

![页表项里，为什么不用再存偏移？](figures/page-entry.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="fault"></a>

## 21–22　分段、缺页与重试

[看解题过程](21-22-virtual.md)

**72　先选段，再选页，最后加偏移**　补绘

![先选段，再选页，最后加偏移](figures/segments.svg)

**73　数据段不足两页，第二页只有前 2048 字节有效**　原图

![数据段不足两页，第二页只有前 2048 字节有效](figures/original/segment-end.svg)

**74　程序有 5 页，为什么只占 3 个页框？**　补绘

![程序有 5 页，为什么只占 3 个页框？](figures/resident.svg)

**75　读到不在内存的页 7，CPU 会一直等吗？**　补绘

![读到不在内存的页 7，CPU 会一直等吗？](figures/fault.svg)

**76　等一页数据，串起五个知识点**　补绘

![等一页数据，串起五个知识点](figures/overview.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)

<a id="hw"></a>

## 第 7、8 章　置换与地址题

[看解题过程](exercises-07-08.md)

**77　同一串访问，哪一种策略缺页少？**　补绘

![同一串访问，哪一种策略缺页少？](figures/rates.svg)

**78　三个页框，逐列读出置换过程**　补绘

![三个页框，逐列读出置换过程](figures/replace.svg)

**79　四个页框，33 次访问的命中情况**　补绘

![四个页框，33 次访问的命中情况](figures/hits.svg)

**80　逻辑地址 4635，分三步换成物理地址**　补绘

![逻辑地址 4635，分三步换成物理地址](figures/homework-map.svg)

**81　请求段页式，先检查页号再查在内存没有**　补绘

![请求段页式，先检查页号再查在内存没有](figures/segment.svg)

[回到目录](README.md) · [回到图册开头](atlas.md)
