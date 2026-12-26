---
title: Android 架构讨论
date: 2026-12-26 09:45:00 +0800
tags: [Android]
description: 从 Loader 到 APP 五层，自底向上过一遍 Android 的启动与架构。
---

## 前言

想了很久，第一篇技术blog还是以Android的架构为开始点吧。

从入这个行业起我只有一些java技术知识，还有一些算法与计算机知识。

Android我记得是2008年第一部手机上市，2013年前后手机爆火这个领域兴起，有大量岗位。

现在都十几年过去了，人人都有手机，每个人都会接触到安卓，但是网上技术论坛关于安卓的热度却很低。

唉，反正入了坑就是领域的一份子，blog有任何错误欢迎指正！！

## 正文

不知道从哪本书上介绍的安卓分为五层：

- Apps
- JavaFramework
- C++Framework（Native）
- Kernel
- Loader

（官方分法里ART和HAL是独立层，这里是我自己的归纳）

根据分层，自然也就有了不同的职业，比如安卓开发工程师，安卓Framework开发工程师，安卓系统开发工程师，驱动工程师，嵌入式软件工程师等等。

我们先从下往上说。

### Loader层

Cpu刚上电，DDR没有初始化，存储芯片也无法执行，所以就是把下一层的代码搬进能运行的内存去执行。

当然不同厂商平台可能有些差异，但是大部分是：BootROM、前置引导阶段、狭义Bootloader。

**BootRom**：芯片厂烧死在芯片内的一小段代码，CPU一上电，硬件电路就强制让它跑指令。

干的啥：初始化基础的硬件，去存储芯片位置读BootLoader，检查签名，搬进SRAM，执行。

**前置引导**：本身在存储芯片内，被BootROM搬到SRAM里运行，体积也不大。

主要的作用就是启动DDR，初始化时钟，电源管理芯片，验证签名把BootLoader搬到DDR跳过去。

DDR不是通电就能用，每个板子内存颗粒不同，需要时序校准。

**Bootloader**：存在存储芯片的Bootloader分区，运行在DDR内。

主要是初始化交互硬件：屏幕，USB，音量，还有fastboot模式。

如果正常开机，从boot分区读出boot.img（kernel+ramdisk，Android 13+的新设备ramdisk拆到了init_boot分区），验签，传递参数给内核，跳入kernel。

### Kernel层

先自动解压，建立页表，开启MMU。

每个代码都是虚拟地址，每个进程都以为独占内存，实际上是kernel在做映射，这是进程隔离的基础。

然后拉起核心子系统：进程调度器，内存管理，中断，定时器。

初始化驱动：存储，触摸，USB，设备树。

把ramdisk挂载成根文件系统，然后找到/init 执行，这个是全系统第一个用户态进程，PID=1。

Kernel进程分为两种：

- 用户进程跑用户态内存：init，zygote，app
- 内核线程只在内核跑，干的kernel的杂活

三个祖先：

- Swapper（PID=0）：idle进程，CPU没活干时的兜底，每个CPU一个
- init（PID=1）：用户进程的祖先
- kthreadd（PID=2）：内核线程的祖先

内核线程：kworker，ksoftirqd，kswapd0，migration —— 驱动，软中断，内存回收，调度。

### Native层

之前说过用户态进程init，这个是用户态的老大。

这一层全是C/C++写的，因为音频，内存查杀要高性能，和硬件交流。

**Syscall**：用户进程无法和硬件交互，所以使用syscall请求kernel干活，libc（bionic）会自动包装格式。

**Init**：PID=1。

首先就是挂载分区，kernel只挂内存的ramdisk，真正的system vendor product分区是init挂的，所以system/bin才能执行。

然后是解析.rc脚本，按照配置拉起服务。

任何进程的父进程死了，就会过继给init，然后负责waitpid，防止系统堆僵尸进程。

管理属性系统：安卓全局键值对，getprop setprop读写的ro.build.version，sys.boot_completed。

init唯一有权写属性的进程，别人改要经过它审批。

**Native Daemons**：后台守护进程。

servicemanager，surfaceflinger，audioserver，lmkd，logd，adbd，installd，vold等，跟Binder、画面、音频、内存查杀、系统日志、apk、存储有关。

**HAL**：Google定义标准接口，厂商写实现，实现就是HAL，HAL代码住在vendor区。

zygote是init解析.rc后较早拉起的服务，开机动画bootanimation反而在它之后：SurfaceFlinger就绪才启动动画，等系统启动完（sys.boot_completed）动画才退出。

### JavaFramework层

首先是init->zygote的过渡：

init fork+exec出app_process（fork后立刻exec换上新程序，和zygote只fork不exec不同）-> main创建AndroidRuntime调用JNI_CreateJavaVM：把ART虚拟机创建出来，注册几百个JNI方法（Framework c++给java），通过JNI调用ZygoteInit.main。

**Zygote**：所有APP进程的母体。

ZygoteInit.main() 首先预加载，把几千个常用类（Activity，View，String）系统资源，共享库提前加入内存。

然后fork出SystemServer。

进入死循环，监听socket，以后每启动一个APP，都是AMS通过socket下单，Zygote fork一个子进程。

Fork有什么好处？

- 首先是快，子进程直接继承母体加载的一切
- 然后是省内存，fork使用写时复制，父子进程共享同一份物理内存页

为什么用socket而不用binder？

binder通信是多线程，多线程进程fork出的子进程只保留调用线程，其他线程持有锁在子进程是死锁，所以zygote保持单线程。

**SystemServer**：Zygote fork出的第一个进程就是system_server，几乎所有系统服务的真身都在这个一个进程内。

main分三次启动：

- bootstrap：AMS，PMS，PowerMS
- core：BatteryService，UsageStats
- other：WMS，IMS，通知，定位

服务启动后，通过JNI->Binder驱动，去servicemanager电话簿登记名字。

我们APP进程通过getSystemService拿到的系统服务都不是服务真身，而是代理（四大组件里的Service组件是跑在自己进程里的真代码）。

Framework，之前的Framework层包含SystemServer和FrameworkAPI，/system/framework/framework.jar。

### APP层

进程是怎么创建的：

点击图标，launcher调用startActivity Binder到AMS，AMS发现没有，socket通知zygote fork，子进程执行ActivityThread。

这个不是Thread是普通类而已。

APP进程是一个消息循环，Looper.loop后，主线程阻塞在循环里等消息，来一条干一条，生命周期、触摸、绘制全是消息驱动的。

**四大组件**：APP层系统只认四个组件，它们被登记过，能被系统跨进程拉起的：

- Activity
- Service
- BroadcastReceiver
- ContentProvider

与他们相关的还有生命周期：onCreate，onStart，onResume，onPause，onStop，onDestroy。

这次先不细讲了，每个人的不同年龄段不同知识储备理解的架构在表述中有所不同，希望能帮助你~