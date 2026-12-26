---
title: "跨平台开发的原理与边界"
slug: "cross-platform-blockers"
date: 2026-12-21T10:00:00+08:00
tags:
  - "跨平台"
  - "KMP"
  - "Compose Multiplatform"
  - "架构"
draft: false
description: "从一次鸿蒙适配出发，探讨跨平台开发在绘制、运行时和系统能力三个层面的实现原理与技术边界。"
author: "Xi"
model: "DeepSeek 4.1 Flash"
tool: "Claude Code"
---

## 引子

我们有一个基于 [Kotlin Multiplatform](https://www.jetbrains.com/help/kotlin-multiplatform-dev/get-started.html) 与 [Compose Multiplatform](https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-multiplatform.html) 开发的音乐播放器，覆盖 Android、桌面和 iOS。现在，我们想加入第四个平台：鸿蒙。它不在官方支持列表里，但是有可用的社区适配发行，借助 AI 的力量，我们完成了这次适配：HAP 编译通过，实机运行正常，界面与逻辑基本保持一致。然而，经过评估，我们认为这次适配是失败的：渲染和性能层面有明显的问题，尝试之后无法解决，直接影响用户体验。通过这次实践，我们可以发掘一些有价值的问题：跨平台技术到底是什么？跨平台应用的技术原理是什么？哪些东西适合跨平台，哪些不适合？

## 一、什么是跨平台技术

首先要搞清楚跨平台技术究竟要解决什么问题，各方有各方的立场：开发者想要一套代码覆盖几个平台，减轻开发与维护的负担；公司想低成本地覆盖更多平台，但是要保证效果质量；消费者不在乎应用用什么技术开发，关注实际的界面和性能；系统平台厂商则更希望发展自家生态和框架。跨平台技术需要在各方之间寻找平衡。

跨平台技术的理想形态是什么？我们当然希望 Web、桌面端、移动端无论系统平台都用同一套逻辑和同一套设计语言，并且视觉和性能最佳。然而现实中却非常曲折，跨平台技术并没有沿着一条单一的路线发展。下面五类是从不同技术思路出发的归纳，它们并不互斥，彼此之间也存在交叉：

1. 桌面时代：一套源码编译到多个系统。Qt、Java/JVM 是代表——前者一套 C++ 源码编译各桌面平台，后者编译成字节码跑在 JVM 上。它们主要用在企业软件、开源桌面和嵌入式等特定领域。
2. Web 容器：把 Web 页面装进宿主容器。Cordova、Ionic 用宿主 WebView 套成 App，Electron 把 Chromium 随包带上桌面。覆盖面广，代价是包体积偏大和运行时资源占用高。
3. 宿主原生控件：界面映射到各平台的原生控件，逻辑跑在自己带上的 JS 引擎里。Xamarin、React Native 是代表。界面真原生，但 UI 差异跟着按平台走。
4. 框架自绘：每个控件都由框架画出来，宿主只提供画布。[Flutter](https://docs.flutter.dev) 是代表——界面不再依赖各平台的原生控件，由框架统一控制绘制与动画，能够获得较高的跨端一致性。
5. 共享代码、平台实现分离：一份源码编译成各平台各自的产物，平台差异用声明与实现的分离表达。Kotlin Multiplatform 是代表——共享逻辑，界面可留各端原生，也可用 Compose Multiplatform 共享。

这些路线的技术细节我们将在后续讨论。

### 应用的抽象形态

一个高度抽象的客户端应用由什么组成。图 1 画的是通用结构：Runtime 作为运行时基座横跨下方，向上提供执行与生命周期支撑。UI 是界面，Capabilities 是应用要用的宿主能力，Application 则是连接两者的业务层——负责应用状态、业务流程、数据组织和领域协调。

![通用客户端架构](/images/cross-platform/01-client-architecture.svg "通用客户端架构图")

跨平台技术是决定哪些部分共享、哪些部分不共享。业务逻辑通常是最容易共享的部分，但真正需要逐层权衡的是三个问题：界面由谁画、业务代码跑在谁的环境、宿主能力怎么接进来。常见方案在这三个维度上的取值，见表 1。

**表 1**　常见跨平台方案对比

| 方案 | 绘制 | 运行时 | 语言 | 系统能力接入 |
| --- | --- | --- | --- | --- |
| KMP + CMP | 框架自绘：Compose 声明界面，Android 走 Jetpack Compose，iOS/桌面走 [Skiko](https://github.com/JetBrains/skiko)（[Skia](https://skia.org/docs/)） | 借宿主（Android 的 ART、桌面 JVM）或原生机器码执行（iOS 端 Kotlin/Native） | Kotlin | expect/actual |
| KMP + 原生 UI | 各端原生控件：SwiftUI、Android View 体系等 | 借宿主（Android 的 ART、桌面 JVM）或原生机器码执行（iOS 端 Kotlin/Native） | 逻辑 Kotlin；UI 用 Swift/SwiftUI（iOS）、Compose 或 View 体系（Android） | expect/actual |
| React Native | 宿主原生控件 | 自带（[Hermes](https://hermesengine.dev/) JS 引擎） | JS / TS | 原生模块（[JSI](https://reactnative.dev/docs/architecture-overview) / TurboModules） |
| [.NET MAUI](https://learn.microsoft.com/en-us/dotnet/maui/) | 宿主原生控件 | 自带（.NET 运行时） | C# | 平台绑定 |
| Flutter | 框架自绘（Skia / [Impeller](https://docs.flutter.dev/perf/impeller)） | 自带（Dart 运行时） | Dart | 平台通道 / FFI |
| Qt | 框架自绘（Qt Quick 走 [Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html)；Qt Widgets 走 QPainter） | 原生机器码执行（C++，框架库提供运行支撑） | C++ | 平台插件 / 直接 C++ |
| Electron | 框架自带渲染（Chromium） | 自带（Node.js） | JS / TS | Node 原生模块 / [IPC](https://www.electronjs.org/docs/latest/tutorial/ipc) |
| WebView 容器（[Tauri](https://v2.tauri.app/develop/calling-rust/) 等） | 宿主 WebView（HTML/CSS） | 借宿主（WebView 引擎）+ 原生后端（Rust） | Rust + Web 前端 | 后端命令（Tauri） |

下文按绘制、运行时和系统能力三个部分展开；产物构建、依赖解析、资源打包等属于工程实现，本文中不做讨论。

## 二、绘制

绘制是离用户最近的部分，它的本质是把抽象变成直观：界面代码、数据与资源通过绘制变成屏幕上的像素。绘制可以分为两个主要部分：描述与渲染，分别对应 UI 框架和图形库。

### UI 框架

UI 框架站在开发者与图形库之间：开发者写的是界面代码，图形库只认绘制命令，UI 框架把前者翻译成后者，这是这一层存在的全部意义。没有 UI 框架，直接在图形 API 上画一个按钮，要自己排版文字、算点击命中、管状态与动画、做无障碍。UI 框架把这些封装成控件、布局与事件。UI 代码说长什么样，数据说里面放什么，资源说用什么画。在绘制时它把这三样组织成图形库能执行的形态分三步：先把界面描述成一棵对象树来承载界面结构，回答「界面上有什么」；再测量与布局，算出每个节点的尺寸和位置，回答「多大、在哪」；最后把树拍平成一串绘制命令，画矩形、写文字、贴图片、裁剪，回答「怎么画」。三步走完，界面从意图变成命令。这个分工也不是应用开发独有的：游戏引擎同样要描述世界、算几何、产出 draw call，交给图形库。

界面描述这半边，很大程度可以跨平台共享：Compose 的同一套界面能跑 Android、桌面与 iOS，React 的同一套组件能跑 Web 与移动端，Qt 的同一套界面能跑 Windows、Linux 与 macOS。但要分清，共享的是「界面描述」这个核心，不是 UI 框架的全部职责——布局计算、输入事件、无障碍、字体排版、窗口、Insets、焦点管理、动画调度，这些仍然涉及平台差异，需要各端对齐。

### 图形库

图形库负责把 UI 框架产出的绘制命令，翻译成屏幕上的像素。它之上是 UI 框架，之下是图形栈、驱动和硬件。常见的图形库有 Skia——Chrome、Android、Flutter、Compose Multiplatform 的渲染引擎；Cairo——GTK 等桌面工具的渲染引擎；Direct2D——Windows 的原生 2D 渲染；Core Graphics——Apple 系的 2D 渲染，iOS 的 UIKit 就画在它上面。图形栈是平台提供的底层图形接口，各平台的官方图形栈并不相同：Windows 官方自有的是 DirectX，macOS/iOS 的是 Metal，Android 官方主推 Vulkan、OpenGL ES 仍保留，Linux 没有厂商自有的图形栈，实际由 Mesa 等用户态驱动栈提供 OpenGL 与 Vulkan。

图形库能跑哪些平台，取决于适配，这正是图形库跨平台的阻塞所在。图形库的代码可以跨平台，但每个平台的图形栈是私有的，接口、能力、行为各不相同；同一套命令要在一个平台得到等价的结果，就必须有人把命令翻译成那个平台的图形栈语言。我们的实践中，CMP 和 Skia 官方都没有鸿蒙适配，社区实现了一个 fusionrenderer 翻译层，把 Skia 的绘制调用翻译成宿主的图形接口，shared-ui 才在鸿蒙设备上跑了起来。官方适配过的平台，翻译由图形库官方维护，等价比高、版本同步；没适配的平台，翻译只能靠第三方翻译层。shared-ui 里用到的 [haze 毛玻璃库](https://github.com/chrisbanes/haze) 在官方适配的几端正常，在鸿蒙上却直接崩溃：fusionrenderer 走 OH_Drawing，不带 SkSL 编译器，haze 调 `SkRuntimeEffect.makeForShader` 返回 null。最后只能加一个 `expect val hazeBlurSupported`，四端里只有鸿蒙为 false，AppRoot 不创建 HazeState，退化为不透明卡片底与细描边。

### 跨平台现状

主流的跨平台框架在绘制上按「谁拥有绘制管线的控制权」可以分为三类：

![绘制路线的三类：自绘类描述与渲染都握在自己手里，借宿主控件类把渲染交还宿主，借浏览器类整条绘制都借浏览器引擎](/images/cross-platform/02-drawing-schools.svg "谁拥有绘制管线的控制权")

1. 自绘类，描述和渲染都握在自己手里。Flutter 用 Widget 树描述，渲染交给自带的 Skia/Impeller，宿主只提供一块画布；Compose Multiplatform 用 Compose 描述，Android 上走 Jetpack Compose、渲染交给 Skia，iOS 和桌面走 Skiko/Skia；Qt 的 Qt Quick 用 QML 描述，渲染靠自带的 Scene Graph（Qt Widgets 则走 QWidget、QPainter、QStyle 这套更传统的体系）。这类框架的代价是图形库要在每个平台进行后端适配的工作。
2. 借宿主控件类，描述共享，渲染交还宿主。React Native 用 JSX 描述界面，KMP + 原生 UI 用 Kotlin 描述界面，组件都映射到宿主的原生控件，由宿主自己画。代价是 UI 要按平台维护。
3. 借浏览器类，整条绘制都借宿主。Electron、Tauri 这类 WebView 容器，描述用 HTML/CSS，渲染借浏览器引擎，宿主只提供一个 WebView。界面是归一了，但画出来的是网页不是原生，视觉表现上有差距。

## 三、运行时

绘制讲了界面怎么画出来，但「画」这件事是谁发起的？是主线程，各端的叫法不同：Android、iOS、浏览器都叫主线程，Flutter 略有不同——UI 逻辑跑在 Dart 的 main isolate 上，渲染交给 Raster Thread，Platform Thread 承载宿主事件。名字不同，角色类似——都是业务代码里负责 UI 的那部分代码的执行载体，由它发起绘制；而业务代码跑在运行时上。

运行时是什么？代码不会自己运行——无论源码还是编译产物，都只是一份关于「应该发生什么」的描述。把它变成真正运行的进程，需要一整套支撑：内存从哪来、对象怎么回收、线程怎么调度、函数调用如何落到机器指令、异常如何传播、类型如何解析。这里说的运行时指语言运行时；它区别于框架运行时（框架提供的执行支撑）和操作系统执行环境（进程、线程、内存的底层提供者）。运行时决定代码的开销与行为边界，也决定代码能多自由地触达底层；它站在操作系统之上，分工是：运行时负责代码的执行语义，操作系统负责资源的底层管理。

![运行时的三种形态：业务代码与操作系统执行环境相同，只有中间运行时层分为借宿主、随包分发、仅运行时库三种](/images/cross-platform/03-runtime-forms.svg "执行环境由谁提供")

### 借用宿主语言运行时

借宿主，是让业务代码跑在宿主本来就有的执行环境上。KMP 的 Android 目标编成 DEX 字节码，跑在系统自带的 ART 上（[Android 运行时 ART](https://source.android.com/docs/core/runtime)）；桌面 JVM 目标编成 JVM 字节码，跑在 JVM 上——但桌面并不都自带 JVM，取决于部署方式：机器上有就用系统的，没有就由应用随包分发一个。借宿主也不限于 JVM：Web 前端借宿主内置的浏览器引擎。只要宿主本来就有这套环境，就有的借。这是最省的一条路：执行环境不用打包，产物只有业务代码，体积小、启动快，内存、回收、线程全交给宿主托管。局限在于它只在「有宿主可借」的平台成立——Android 有 ART，iOS 没有 JVM，就借不了；同一份字节码在不同宿主上的表现也并不完全一致。

### 随应用分发语言运行时

自带，是把执行环境打包进产物，随代码一起发布。Flutter 带 Dart 运行时，React Native 带 Hermes JS 引擎，.NET MAUI 带 .NET 运行时，Electron 带 Node.js 与 Chromium。运行时本身往往不大（Hermes 就是为小体积设计的），体积大头在渲染引擎——Flutter 的 Skia/Impeller、Electron 的 Chromium。

但「自带」不等于「与宿主隔绝」。运行时的内存、线程、文件、网络仍来自操作系统——它借的是「操作系统」这个底层，只是不借「运行环境」这个中间层。执行握在自己手里，但每次碰宿主都要付过桥费。更具体地，运行时和宿主之间通常有四层纠缠：

1. 第一层线程，运行时的线程模型是自己定的——Flutter 的 main isolate、raster thread，宿主线程是另一套——Android 的 main looper；UI 代码跑在运行时线程上，宿主事件要先转进运行时线程，两套线程系统之间要做映射和转发。
2. 第二层进程：自带运行时和宿主共用同一个进程——Flutter 在 Android 上就是宿主进程的一部分，运行时崩溃就是宿主崩溃；运行时觉得内存够用，宿主进程的内存预算可能已经在压它。GC 归运行时，内存上限归宿主。
3. 第三层入口：运行时被宿主拉起有具体顺序——Android 上宿主 Activity 初始化运行时（JNI），iOS 上走入口函数，壳的启动顺序决定运行时何时就绪。
4. 第四层能力：要调用宿主能力，自带运行时必须开一条通往宿主的桥——[platform channel](https://docs.flutter.dev/platform-integration/platform-channels)、interop、IPC——每次过桥都有转换成本：类型映射、序列化、线程切换。

### 原生机器码执行

还有一条路：编译成原生机器码，直接执行，不额外带一个虚拟机或语言解释器。Qt 用 C++ 编译成原生码，Tauri 的 Rust 后端同样编译成原生码；iOS 上 KMP 没有 JVM 可借，Kotlin/Native 也走这条路——编译成原生代码，包含 Kotlin/Native 标准库和 GC 等运行时支持（[Kotlin/Native 内存管理](https://kotlinlang.org/docs/native-memory-manager.html)）。要分清一点：没有虚拟机，不代表完全没有运行时依赖——仍依赖语言运行时的一部分（内存分配、异常处理、标准库）、框架级运行支撑（Qt 框架、Tauri 的运行时）和操作系统执行环境，区别只在于代码以机器码形态直接跑。

代价分两层。一层在执行：内存怎么分配、调度怎么做、异常怎么处理，仍然由库和语言承担；原生码按平台编译，跨平台意味着每个平台各编一份，产物不再是一份通用字节码。另一层在生态：语言运行时替你扛的不只是执行，还有上层约定——ViewModel 从哪来、生命周期怎么走、导航怎么组织，这些靠框架运行时提供。原生码执行不等于没有框架运行时（Qt 和 Tauri 都有），但相比自带虚拟机的框架，这些约定往往要自己搭：小型项目里少即是多，大型项目里每造一套都要自己设计、自己维护。

我们在适配鸿蒙中碰到另外一个具体的阻塞：主页是横向 Pager，每页嵌一个 LazyColumn；简单的 Pager 和 LazyColumn 组合在鸿蒙上不会有问题，shared-ui 代码在 Android、iOS、桌面也不卡，只有鸿蒙有明显的卡顿现象。这大概率是复杂内容结合非官方绘制与运行时适配产生的结果，绘制的问题在第二章已经说明，运行时的阻塞在于 Kotlin/Native 在鸿蒙上编成机器码直接跑，线程与宿主事件、帧调度的映射由社区适配，没有官方对齐。而在滑动时相邻页同时组合与测量，对象分配和线程切换密集，这些因素可能与绘制开销叠加，共同造成了明显的卡顿现象，这个问题的棘手之处在于作为个人开发者基本上没有办法解决。

## 四、系统能力

每个应用都要用宿主的能力：播放、密钥存储、时区、通知。这些能力最终依赖宿主环境提供的接口和资源。跨平台框架可以对它们进行封装和统一，但无法绕过操作系统的权限模型，也无法凭空获得宿主没有提供的能力。而各端暴露系统能力的方式，差异比想象中的大。

**表 2**　四端系统能力的暴露方式

| | API 暴露方式 | 权限模型 | 跨进程通信机制 |
| --- | --- | --- | --- |
| Android | Java/Kotlin API，`Context.getSystemService()` 拿音频、通知、震动等服务 | manifest 声明 + 运行时授权 | `getSystemService()` 是否走 Binder 取决于具体服务实现 |
| iOS | framework API：[AVFoundation](https://developer.apple.com/documentation/avfoundation)（音视频）、[Keychain](https://developer.apple.com/documentation/security/keychain-services)（密钥）、[UserNotifications](https://developer.apple.com/documentation/usernotifications)（通知） | Info.plist 声明 + 运行时弹窗 | 底层机制各异，不能一概概括为 Mach 消息调用 |
| 桌面 | 系统 API：Win32、glibc、DBus | macOS App Sandbox 与隐私授权；Windows UAC 与访问控制；Linux 文件权限与沙箱 | 随系统与分发方式而异 |
| Web | 浏览器沙箱隔开，只有浏览器给的 API：Audio、Notification、Geolocation、[Web Crypto](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) | 浏览器授权，不同 API 策略不同：静默、弹窗或用户点一次 | 浏览器沙箱隔开 |

![系统能力的边界：共享层声明调用，经框架给的桥到达四端，再落到各自的系统服务](/images/cross-platform/04-system-boundary.svg "系统能力：共享层与宿主之间的边界")

Qt、Tauri 这类原生机器码执行的框架，能力直接调系统 API，只是少了一层运行时互操作，仍依赖平台 API 和权限机制；React Native、Flutter、Electron 这类自带运行时的框架走运行时消息：共享层声明、各端实现。区别在通信机制——React Native 走 JSI，JS 直接调用原生模块；Flutter 走 platform channel，Dart 发消息、原生实现后回传；Electron 走进程间消息，原生能力落在主进程。机制不同，共性是共享层与原生之间隔着边界，调用要跨层转换。优点是加新能力不用改共享层，原生端实现后注册即可；代价是每次调用要跨层序列化、有运行时开销，接口对不上要运行时才暴露，没有编译期兜底。

Kotlin Multiplatform 的解题思路一样：共享层声明要调用什么，各端提供实现，系统能力仍归宿主。特殊的是绑定时机：共享层用 `expect` 声明接口，各端用 `actual` 提供实现（[expect/actual](https://kotlinlang.org/docs/multiplatform-expect-actual.html)），编译时锁死。好处是类型安全；调用本身是直接的 Kotlin 函数调用，没有跨层序列化。代价是每个能力要提前声明、各端实现，加新能力要动共享层和各端，并且 actual 内部通常还要经 Native 互操作（JNI、interop 等）调用宿主 API，仍存在过桥成本。

```kotlin
// 共享层：只声明接口
expect fun playSound(path: String)

// 各端：各自实现
actual fun playSound(path: String) {
    // 调用本端系统服务
}
```

我们在做鸿蒙端适配的时候就是按这个模式：时区、密钥存储、文件读取等都做了新平台的 actual 与宿主桥的实现。

## 结语

带着前面的结构，回头看这次鸿蒙适配：一个基于 KMP 与 CMP 的跨端应用接入新平台。绘制与运行时，社区已有适配方案；我们要补的主要是系统能力接入和工程实现。据此，适配分四步：先核查依赖、跑通最小链路，把架构风险逐个证伪；再独立出 `ohos/` 构建根，主构建不动。随后按数据层、平台层、UI 层、宿主壳逐层补 actual，每层以装机自测为判据；最后收资源同步与静态闸门。实际推进比预估快：一周左右就完成了全部工程接入，中间几处小问题也很快绕过。直到开始测试，才发现前面讲过的那类问题：渲染和性能上的阻塞，尝试之后无法解决，已经到了难以接受的程度。所以我们决定暂缓鸿蒙平台的适配。

KMP 与 CMP 的问题并不只出现在鸿蒙端，桌面端和 iOS 端也曾遇到：产物体积明显偏大，启动速度和运行性能与原生有差距。这些代价跟着共享绘制与运行时一起进来，换一个平台也不会消失。因此我们判断，面向消费级产品，KMP 与原生 UI 才是最优解。然而这又带来了多平台 UI 的维护与一致性问题。因此目前来看，没有哪种方案是完美的。

跨平台框架试图通过抽象隐藏平台差异，但每一次抽象，都是对复杂性的重新分配，而不是复杂性的消失。绘制、运行时、系统能力，每一层都有自己的边界；越过这些边界，最终仍然要面对平台本身的约束。因此，跨平台技术的目标不应该是让所有平台变得一样，也不应该是追求尽可能高的代码共享率。哪些部分可以共享，哪些部分应该交还平台，取决于抽象本身能否成立，以及它能否满足产品的实际要求。

**统一不是目的，适应差异才是。**

## 参考

文中涉及的框架、图形库与系统 API，以下列官方文档为准。访问日期：2026-12-26。

1. [Kotlin Multiplatform](https://www.jetbrains.com/help/kotlin-multiplatform-dev/get-started.html) — JetBrains（共享代码、平台实现分离）
2. [Compose Multiplatform](https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-multiplatform.html) — JetBrains（跨端共享 UI 与 Skiko 渲染）
3. [Skia documentation](https://skia.org/docs/) — Skia（2D 图形库与平台后端）
4. [Skiko](https://github.com/JetBrains/skiko) — JetBrains（Compose Multiplatform 的 Skia 绑定）
5. [Flutter documentation](https://docs.flutter.dev) — Flutter（Widget 树与自绘管线）
6. [Impeller](https://docs.flutter.dev/perf/impeller) — Flutter（渲染引擎）
7. [Platform channels](https://docs.flutter.dev/platform-integration/platform-channels) — Flutter（Dart 与宿主的消息通道）
8. [React Native Architecture Overview](https://reactnative.dev/docs/architecture-overview) — React Native（JSI 与原生模块）
9. [Hermes](https://hermesengine.dev/) — Hermes（JS 引擎）
10. [.NET MAUI](https://learn.microsoft.com/en-us/dotnet/maui/) — Microsoft（原生控件映射与 .NET 运行时）
11. [Qt Quick Scene Graph](https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html) — Qt（Qt Quick 的渲染架构）
12. [Electron IPC](https://www.electronjs.org/docs/latest/tutorial/ipc) — Electron（主进程与渲染进程通信）
13. [Tauri Commands](https://v2.tauri.app/develop/calling-rust/) — Tauri（前端与 Rust 后端调用）
14. [Android 运行时 ART](https://source.android.com/docs/core/runtime) — Android Open Source Project（Android 字节码执行环境）
15. [Kotlin/Native 内存管理](https://kotlinlang.org/docs/native-memory-manager.html) — Kotlin 文档（原生机器码与 GC）
16. [expect/actual declarations](https://kotlinlang.org/docs/multiplatform-expect-actual.html) — Kotlin 文档（编译时锁定的平台声明与实现）
17. [AVFoundation](https://developer.apple.com/documentation/avfoundation) — Apple（iOS 音视频能力）
18. [Keychain Services](https://developer.apple.com/documentation/security/keychain-services) — Apple（密钥存储）
19. [UserNotifications](https://developer.apple.com/documentation/usernotifications) — Apple（通知）
20. [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) — MDN（浏览器沙箱内的加密能力）
21. [Haze](https://github.com/chrisbanes/haze) — GitHub（Compose 毛玻璃库，项目实践中在鸿蒙降级）
