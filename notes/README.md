# 知识笔记

[返回 Study](../README.md)

按 10 个主题整理的 85 篇学习笔记，内容限于通用概念、工作机制和独立示例。每篇笔记开头有本文目录，可以直接跳到具体章节。

## 分类目录

| 分类 | 文档数 |
| --- | --- |
| [语言与运行时](#语言与运行时) | 19 |
| [iOS 界面、事件与调度](#ios-界面事件与调度) | 15 |
| [Android 应用开发](android/README.md) | 14 |
| [跨平台与宿主通信](#跨平台与宿主通信) | 3 |
| [软件设计与工程工具](#软件设计与工程工具) | 7 |
| [网络与存储](#网络与存储) | 16 |
| [实验与统计](#实验与统计) | 1 |
| [AI 辅助开发](#ai-辅助开发) | 2 |
| [数据结构](data-structures/README.md) | 2 |
| [操作系统基础](operating-systems/README.md) | 6 |

## 语言与运行时

| 文档 | 内容范围 |
| --- | --- |
| [Swift 基础语法与类型系统](<language/Swift 基础语法与类型系统.md>) | 类型安全与动态能力、类型推断与数值转换、运行时类型转换；可选类型与可选绑定；函数签名、回调类型与错误处理、Swift Error 与 NSException；逃逸闭包、捕获列表与可选回调；协议继承、some 与 any；符号引用与对象引用、声明与定义；Swift 与 C 接口互操作；多行字符串、Data 与字符串解码、元组与 Void、defer |
| [Swift 内存管理、值语义与对象引用](<language/Swift 内存管理、值语义与对象引用.md>) | 类型、实例与对象引用；值语义、值类型与引用类型的选择、mutating、函数参数、inout 与独占访问、值的生命周期；ARC 与 Android GC、编译器插入 retain 与 release；weak 与 unowned；闭包与 Delegate；浅拷贝与深拷贝；相等与对象身份 |
| [Swift 内存区域、对象头与引用计数实现](<language/Swift 内存区域、对象头与引用计数实现.md>) | 代码段、数据段、堆、栈与寄存器、栈帧与栈大小、栈提升、堆内存块与 box；HeapObject 对象头、InlineRefCounts 的 strong 与 unowned 计数、IsDeiniting；side table 的创建条件与 weak 引用的读写过程；allocate、initialize、deinitialize 与 deallocate；存在容器的布局与值缓冲区 |
| [Swift 并发：async/await、actor、Sendable 与 Task](<language/Swift 并发.md>) | async/await 与回调接口、协作线程池与阻塞导致的死锁、用 withCheckedContinuation 包装回调接口；actor 的默认隔离、外部访问与非隔离成员、重入与重复工作、MainActor 与主队列；Sendable 与 @Sendable、隐式推断与 public 类型、Dispatch 闭包的 @Sendable 要求；Swift 6 并发检查与版本条件；Task 与 Task.detached、任务结果类型、上下文继承与取消、async let、TaskLocal |
| [Swift 属性、初始化方法与扩展限制](<language/Swift 属性、初始化方法与扩展限制.md>) | 存储属性、计算属性与访问器、lazy 属性、计算属性与 lazy 属性只能用 var、协议的 { get } 与 { get set } 属性要求；实例属性初始化、指定与便利初始化方法、required 与 override、init?(coder:)、两阶段初始化；扩展中的类型属性与实例存储限制 |
| [Swift 集合、KeyPath 与写时复制](<language/Swift 集合、KeyPath 与写时复制.md>) | map 与 KeyPath、Sequence、Collection 与 Set、for-in 遍历、stride、last 与 reversed、数组值语义与写时复制、ArraySlice、集合与泛型协议约束 |
| [Swift Codable 与序列化复制](<language/Swift Codable 与序列化复制.md>) | Codable 编码与解码、CodingKeys，以及编码再解码复制对象时的状态保留、对象共享与循环引用问题 |
| [Swift / Objective-C 运行时与方法派发](<language/Swift、Objective-C 运行时与方法派发.md>) | 类的声明、分类与类扩展、class_addIvar；自动释放池、+load 与 +initialize、关联对象、实例布局与类型元数据、isa、静态派发与虚方法表、内联与编译优化选项、协议见证表、Selector 与 IMP、@objcMembers |
| [Objective-C 消息机制：动态方法解析、消息转发与 Method Swizzling](<language/Objective-C 消息机制.md>) | 消息发送与方法查找、实例对象、类对象与元类、隐藏参数、类型编码与 super、消息发送的机器码与 arm64 调用约定、objc_msgSend 跳板函数、链接与方法登记、selector 唯一化；动态方法解析的过程与适用场景、快速转发、完整转发与 NSInvocation、三步的区别；Method Swizzling 的交换代码、继承来的方法与适用场景 |
| [Objective-C ARC：返回值所有权、方法族与出参](<language/Objective-C ARC.md>) | +1 与 +0 返回、方法族的判断规则与 ARC 插入的代码、所有权标注、普通对象参数、出参的 `__autoreleasing` 与写回、`ns_consumed`、ARC 要求方法声明的原因 |
| [调用私有接口：补全声明、运行时查找与 dlsym](<language/调用私有接口.md>) | 私有接口的含义与查找方法（class-dump、nm、运行时查询、反汇编）、直接调用失败的阶段、用分类和协议补全声明、`id<协议>`、NSClassFromString 与 objc_msgSend 强制转换、NSInvocation、dlsym 取 C 函数、用 KVC 读取未公开的属性并捕获异常、存在性检查与系统版本差异 |
| [KVC 与 KVO](<language/KVC 与 KVO.md>) | KVC 按键读写属性、key 与 keyPath、查找顺序、返回值装箱与类型检查；KVO 的注册与属性要求、自动 KVO 的动态子类机制、通知选项、自动通知与手动通知、dynamic 对 KVO 访问路径的影响 |
| [TypeScript、JavaScript 与 Worker 线程通信](<language/TypeScript、JavaScript 与 Worker 线程通信.md>) | Node.js 与浏览器、类型标注与推断、number 与 Int／Double、接口与泛型、类型擦除、事件循环与异步、Worker 消息通信及回调执行位置 |
| [C++ 静态存储期对象与初始化](<language/C++ 静态存储期对象与初始化.md>) | 静态存储期、静态数据成员、构造函数、全局对象与静态局部对象的初始化时机 |
| [Kotlin 基础语法与 Swift 对照](<language/Kotlin 基础语法与 Swift 对照.md>) | 变量与空安全、val 与 const val、Swift let 对照、数字字面量与整数除法、Array／List／MutableList 与引用语义、类与继承、Java getter／setter 的属性写法、嵌套类与 inner 内部类、data class、object、companion object、sealed class、对象表达式、属性委托 by 与 lazy、函数、单表达式函数、扩展函数与 lambda、when 表达式、作用域函数 |
| [Kotlin 协程与 suspend](<language/Kotlin 协程与 suspend.md>) | 协程与挂起函数、启动与执行顺序、挂起与阻塞，以及与 Swift Task、async、await 的对应关系 |
| [Java 接口、Lambda 与动态代理](<language/Java 接口、Lambda 与动态代理.md>) | 抽象方法与函数式接口、Lambda 捕获与 final、Class 与反射、JDK 动态代理的创建、调用转发与异常处理 |
| [Java 单例与类初始化](<language/Java 单例与类初始化.md>) | 类加载与初始化、六种单例写法、静态内部类、双重检查锁与安全发布、枚举与 Swift 对照、反射与反序列化、Kotlin 单例和多进程边界 |
| [Java 线程同步与锁的实现](<language/Java 线程同步与锁的实现.md>) | synchronized 的锁对象、先行发生与 volatile、CAS 抢锁、获取与释放语义、x86 和 ARM64 原子指令、JVM 与 ART 的锁和等待机制 |

## iOS 界面、事件与调度

| 文档 | 内容范围 |
| --- | --- |
| [Darwin、应用框架与系统服务](<ios/Darwin、应用框架与系统服务.md>) | Darwin 与 XNU、XNU 的 Mach／BSD／I/O Kit 组成、基础系统组件、应用框架、系统服务、守护进程与 launchd、服务与进程的关系及通知协作示例 |
| [iOS 应用生命周期、启动与窗口](<ios/iOS 应用生命周期、启动与窗口.md>) | 应用运行状态与生命周期回调、Scene 生命周期、启动到首帧、LaunchScreen 与自定义启动页、main 之前的 dyld 工作、启动计时与启动优化、动态库数量与地址修正；多个 UIWindow 与关键窗口 |
| [iOS 后台执行机制](<ios/iOS 后台执行机制.md>) | 挂起与后台执行的前提、beginBackgroundTask、后台模式、BGTaskScheduler、后台 URLSession、静默推送，以及与 Android 后台执行方式的对照 |
| [UIKit 触摸事件、手势与键盘输入](<ios/UIKit 触摸事件、手势与键盘输入.md>) | 触摸事件分发路径、触摸数据到达主线程的过程、局部坐标与 bounds、hitTest 命中测试、事件穿透、扩大点击区域；响应链与触摸回调；手势同时识别、点击与长按协调、长按状态；屏幕键盘与第一响应者 |
| [UIKit 布局、列表与 MVVM](<ios/UIKit 布局、列表与 MVVM.md>) | 控制器初始化与视图加载、push 与 present、sheet 样式、viewDidLayoutSubviews、UIButton 与 tintColor；frame 与 Auto Layout、transform、autoresizingMask、固有内容尺寸与优先级、约束复用；视图层级与前后顺序、子视图回调、容器控制器、分栏界面；UITableView 重用、Cell 倒计时、行删除与批量更新；Cell ViewModel、MVVM、长列表性能与高度缓存、reload 后定位 |
| [SwiftUI 声明式界面与布局](<ios/SwiftUI 声明式界面与布局.md>) | 命令式与声明式、@State 与界面刷新、UIKit 与 SwiftUI 对比、VStack／HStack／ZStack 与修饰符、建议尺寸与实际尺寸的布局过程、常见布局写法 |
| [UICollectionView 与布局](<ios/UICollectionView 与布局.md>) | UICollectionView 的分工与复用、分区与 IndexPath、数据源与代理回调；FlowLayout 的按行排列与滚动方向、行间距与项目间距、分区边距、布局代理回调；CompositionalLayout 的 item、group 与 section 组合 |
| [响应式编程与事件通知](<ios/响应式编程与事件通知.md>) | NotificationCenter；OpenCombine 的 Subject、@Published、CurrentValueSubject、receive(on:)、removeDuplicates；CombineX 的订阅关系；RxSwift 的 Observable、debounce、distinctUntilChanged、observe(on:)、flatMapLatest 与 flatMap |
| [iOS 线程、GCD 与同步](<ios/iOS 线程、GCD 与同步.md>) | 进程与线程、逻辑 CPU 与线程状态、线程接口与任务调度接口；数据竞争、i++ 与线程安全方式、CAS 与 ABA、锁的分类与等待方式、NSCondition 的等待与唤醒、优先级反转；GCD 的 sync 与 async、barrier 单写多读、死锁；DispatchGroup 的配对规则与 DispatchSemaphore 的负计数、阻塞线程的占用、看门狗的组成与两种形式、带超时的等待与超时后的工作状态；OperationQueue 的依赖、取消与异步任务限流 |
| [RunLoop、Timer 与 CADisplayLink](<ios/RunLoop、Timer 与 CADisplayLink.md>) | RunLoop 与运行模式、线程阻塞在 mach_msg 上的休眠与唤醒、Source0 与 Source1、一轮循环的执行顺序、主线程 RunLoop 的事件来源、Timer 的调度与重复触发、倒计时与单调时钟、CADisplayLink 的回调时机与动画进度、Timer 与 CADisplayLink 的停止与引用、弱引用代理 |
| [Core Animation 渲染与性能分析工具](<ios/Core Animation 渲染与性能分析工具.md>) | 图层动画与渲染管线、anchorPoint 与 position、UIViewPropertyAnimator、图层重用、圆角裁剪与离屏渲染、画家算法与抗锯齿导致的先合成再加工、mask 的 alpha 图、shouldRasterize、卡顿监测（回调 FPS、帧时间与 RunLoop 状态）、Time Profiler、Animation Hitches 与 MetricKit |
| [iOS 图片加载、解码与内存](<ios/iOS 图片加载、解码与内存.md>) | 共享加载服务、压缩数据与像素内存、降采样与 ImageIO、提前解码、缓存与释放、长列表图片任务调度、过期回调校验；Kingfisher 与 SDWebImage |
| [iOS 进程间通信与应用扩展](<ios/iOS 进程间通信与应用扩展.md>) | App Extension、App Groups 共享目录、Darwin 通知、UNIX domain socket、XPC 的使用条件、XPC 消息的类型与编码、RemoteXPC，以及 Mach 消息 |
| [iOS 内存泄漏与无用对象排查](<ios/iOS 内存泄漏与无用对象排查.md>) | 预期释放时机、Allocations 分代筛选、Memory Graph 强引用追踪、分配调用栈与 Leaks，以及修改后的复测 |
| [iOS 本地多语言与即时切换](<ios/iOS 本地多语言与即时切换.md>) | 文案键、.strings 与 String Catalog、本地 Bundle 选择、语言偏好保存、通知刷新已有界面，以及 Locale 的语言与地区 |

## Android 应用开发

14 篇文档，列表见 [Android 分类目录](android/README.md)。

## 跨平台与宿主通信

| 文档 | 内容范围 |
| --- | --- |
| [WebView 与 Lynx 双向通信](<cross-platform/WebView 与 Lynx 双向通信.md>) | WebView 和 Lynx 的消息、原生模块注册、请求回调与事件通知 |
| [Lynx 渲染、线程模型与资源更新](<cross-platform/Lynx 渲染、线程模型与资源更新.md>) | Lynx 渲染、双线程、首帧直出、后台接管与动态资源更新 |
| [KMP 跨平台编译与鸿蒙库集成](<cross-platform/KMP 跨平台编译与鸿蒙库集成.md>) | 共享源码与平台产物、源码依赖与已发布库、.so、ArkTS、HAR，以及接口和版本匹配 |

## 软件设计与工程工具

| 文档 | 内容范围 |
| --- | --- |
| [设计模式与 Swift 实践](<engineering/设计模式与 Swift 实践.md>) | 耦合与解耦、依赖反转与依赖注入，策略、工厂、单例、建造者与代理模式，虚拟代理、静态与动态代理、Delegate 与装饰器的职责及 Swift 示例 |
| [Xcode 工程管理与构建](<engineering/Xcode 工程管理与构建.md>) | 源码搜索与索引、界面预览、第三方库接入；编译、链接、嵌入与装载，静态与动态链接、Rebase 与 Binding、IPA 与 Mach-O、ASLR、包体积优化 |
| [XCTest 与 UI 自动化测试](<engineering/XCTest 与 UI 自动化测试.md>) | 自动化测试与断言、XCTest 与 Swift Testing；UI 测试与目标 App、命令行工具与设备端 Driver、USB 端口转发与 CoreDevice 隧道、Lockdown 与服务发现、隧道内的连接与分层、XCTest 真机会话与 DTX、无障碍快照与节点坐标、界面静止等待与元素位置稳定、被遮挡的元素与按坐标点击、合成触摸事件；创建和运行 XCTestCase、Scheme 与测试计划、宿主 App 与运行环境 |
| [CocoaPods、Podfile 与依赖管理](<engineering/CocoaPods、Podfile 与依赖管理.md>) | Ruby DSL、依赖声明与版本范围、podspec 的源码／二进制／资源字段、subspec、podspec 的编译设置、公共 Specs 仓库与 trunk、Specs 仓库与外部来源、Molinillo 与 Xcodeproj、锁文件与 Manifest.lock、YAML、Gemfile，以及用 Python 读取 Podfile |
| [iOS 组件化：职责、接口与依赖](<engineering/iOS 组件化.md>) | 组件边界、协议协作、模块与仓库、SDK 与 API、源码与二进制交付、XCFramework、Swift Package／Framework／CocoaPods 的用途，以及收益和维护成本 |
| [SDK 接口设计、版本兼容与二进制分发](<engineering/SDK 接口设计、版本兼容与二进制分发.md>) | SDK 初始化流程、回调线程约定与错误码；语义化版本号、源码兼容与二进制兼容、符号与方法签名；ABI 稳定与模块稳定、BUILD_LIBRARY_FOR_DISTRIBUTION、.swiftinterface、库演进与 @frozen、@unknown default；SDK 二进制产物的集成问题；Git tag、Package.swift 与 binaryTarget、CocoaPods 与 SPM 对比 |
| [Gradle 构建脚本与 .kts 文件](<engineering/Gradle 构建脚本与 .kts 文件.md>) | 构建脚本、.kt 与 .kts 的区别，以及 Groovy 与 Kotlin 两种写法 |

## 网络与存储

| 文档 | 内容范围 |
| --- | --- |
| [网络请求与代理](<network-and-storage/网络请求与代理.md>) | 连接与超时、幂等重试、TCP、代理、HTTPS 抓包、TLS 记录的认证标签与证书信任；HTTP 方法与文件上传、请求正文格式、gzip；URLSession、会话配置、重定向与 URLCache；Alamofire 的请求与响应模型 |
| [本机网络路径：网卡、路由表、网关、系统代理与 VPN](<network-and-storage/本机网络路径.md>) | 物理网卡、虚拟网卡与网络服务、网卡与 IP 地址的对应、IPv6 地址简写、回环地址与端口；子网掩码、路由表与最长前缀匹配；默认网关、路由器与网关的区别；系统代理、例外列表、代理环境变量与代理客户端模式；系统代理模式与 TUN 模式的区别；TUN 模式的数据流、虚拟 DNS 地址、DNS 污染与 DNS 绕过虚拟网卡；出口审查的三种拦截方式与代理绕行；VPN 隧道封装、隧道路由与权限、内核协议栈与用户态协议栈、VPN 网关与全局隧道绕行；代理叠加 VPN 的路径、出口 IP 地区判定与延迟测量 |
| [HTTP/1.1、HTTP/2 与流式响应：chunked、SSE 与 WebSocket](<network-and-storage/HTTP1.1、HTTP2 与流式响应.md>) | HTTP/1.1 的文本格式、请求解析步骤与单请求连接、HTTP/2 的二进制帧、stream、多路复用与头部压缩；Content-Length、分块传输编码、DATA 帧与 END_STREAM；SSE 的消息格式与消息边界、WebSocket 握手与双向通信；大模型回复的流式输出 |
| [长连接：建立、心跳保活、断开检测与重连](<network-and-storage/长连接.md>) | 长连接的建立与鉴权；心跳与 NAT 映射、探活与心跳间隔；关闭的发起方、服务端空闲超时、正常关闭顺序与 HTTP 连接复用；异常断开、RST 与写入超时；NWPathMonitor 等网络状态判断；指数退避与抖动、网络切换重连、消息序号补齐；WebSocket 心跳与重连示例 |
| [TCP 连接建立与数据传输：序列号、滑动窗口与校验和](<network-and-storage/TCP 连接建立与数据传输.md>) | 三次握手与双向序列号、TCP 分段与 IPv6 包边界、发送窗口与接收缓冲区、隧道内多连接分发、伪首部与校验和的进位回卷 |
| [TCP 连接关闭：四次挥手、TIME_WAIT 与 2MSL](<network-and-storage/TCP 连接关闭.md>) | 四次挥手的过程、状态与半关闭；MSL 与 2MSL、TIME_WAIT 重传最后一个 ACK 与让旧报文过期；连接控制块、各关闭状态的等待事件与持续时间、TIME_WAIT 堆积与端口耗尽、CLOSE_WAIT 堆积 |
| [消息分帧与序列化格式：分隔符、长度前缀、文本与二进制](<network-and-storage/消息分帧与序列化格式.md>) | TCP 字节流与应用层协议；分隔符分帧与长度前缀分帧、大端序与长度校验；接收方确定数据格式的方式；文本格式与二进制格式的字节表示、Plist 的 XML 与二进制表示、固定开销与按字节增长的开销、Base64 与字段名重复、基于共享结构定义的二进制序列化、接口描述文件与类型标注、Protocol Buffers 字段编号及取舍 |
| [字符编码：ASCII、Unicode、UTF-8 与 URL 编码](<network-and-storage/字符编码.md>) | 字节与字符编码；ASCII 单字节编码；Unicode 码点与有效位数；UTF-8 字节格式、解码与编码步骤、字符边界与 ASCII 兼容；URL 百分号编码的两层解码；HTTP/1.1 头部的 ASCII 字符与按字节解析 |
| [移动端远程推送：APNs、FCM 与厂商通道](<network-and-storage/移动端远程推送.md>) | 系统推送通道与 NAT、推送链路角色、device token 注册、服务端调用推送服务器、长连接与心跳；iOS 与 Android 的通知展示、通知消息与透传消息；点击后启动应用：iOS 冷启动与热启动的点击回调、PendingIntent 与 Activity；deeplink 路由与页面就绪前暂存 deeplink；两端差异汇总 |
| [iOS 文件存储](<network-and-storage/iOS 文件存储.md>) | Documents、Application Support、Caches 和 tmp 的用途、清理与备份规则 |
| [iOS 数据持久化](<network-and-storage/iOS 数据持久化.md>) | UserDefaults、文件、Keychain、SQLite、Core Data 与 SwiftData；数据库事务、ACID 与崩溃恢复；自动提交与批量写入；SQLite 建表约束、参数绑定、WAL 与回滚日志的并发、多线程访问与连接，以及数据库迁移 |
| [数据库索引与 B+ 树](<network-and-storage/数据库索引与 B+ 树.md>) | 索引与全表扫描、B+ 树与 B 树、InnoDB 与自适应哈希索引、聚簇索引与回表、覆盖索引、联合索引与最左前缀、索引下推、索引失效、查询计划、SQLite 的 rowid 与深分页 |
| [SQL 多表查询：JOIN 与 UNION](<network-and-storage/SQL 多表查询.md>) | 各种连接与全外连接的替代写法、别名、UNION 与 UNION ALL、ON 与 WHERE、子句的逻辑执行顺序、嵌套循环连接与驱动表 |
| [Android 数据存储：私有目录、键值存储与数据库](<network-and-storage/Android 数据存储.md>) | filesDir 与 cacheDir 的用途、删除时机与备份规则，SharedPreferences 的 apply 与 commit、DataStore、Room，以及与 iOS 存储方式的对照 |
| [数据库范式：第一、第二、第三范式](<network-and-storage/数据库范式.md>) | 主键、候选键与函数依赖，第一范式，冗余与更新、插入、删除异常，部分依赖与第二范式，传递依赖与第三范式，拆表后的连接查询与反范式 |
| [MySQL 事务并发、锁与日志](<network-and-storage/MySQL 事务并发、锁与日志.md>) | 并发异常与隔离级别、MVCC、快照读与当前读、索引锁、乐观锁与悲观锁、redo log 与 binlog |

## 实验与统计

| 文档 | 内容范围 |
| --- | --- |
| [A/B 实验与统计](<statistics/AB 实验与统计.md>) | 显著性、p 值与有效样本量；使用人数少时的功能上线判断；客户端精准曝光实验与服务端实验；实验参与范围、统计分母、绝对提升与相对提升；随机分组归因、组合指标的去重与灵敏度、总指标与过程指标；正交、互斥与交互效应；指标口径、数据上下游与指标血缘、埋点下线后的口径对齐、统一收口事件与离散事件聚合 |

## AI 辅助开发

| 文档 | 内容范围 |
| --- | --- |
| [AI Agent 运行原理与上下文管理](<ai/AI Agent 运行原理与上下文管理.md>) | Agent 与 Harness、工具调用循环、模型幻觉、Skill／Tool／MCP、Skill 格式与上下文控制、AGENTS.md 的加载、用项目导航定位代码 |
| [AI 辅助开发的检查与验证](<ai/AI 辅助开发的检查与验证.md>) | AI 辅助开发的流程、判断条件、技术方案检查、双端分别实现与共享实现的选择、代码审查、验证证据的范围、AI 辅助验收与设备操作、跨端 UI 一致性验证 |

## 数据结构

| 文档 | 内容范围 |
| --- | --- |
| [HashMap 的结构与实现原理](<data-structures/HashMap 的结构与实现原理.md>) | 键值映射、哈希与相等规则、单向冲突链、插入查找删除、负载因子与扩容、Java HashMap 冲突链转为红黑树的条件、复杂度 |
| [LRU 缓存：哈希表与双向链表](<data-structures/LRU 缓存.md>) | LRU 淘汰规则、哈希表与双向链表的分工、前驱指针、节点中的键与哨兵节点、Swift 实现与执行示例 |

## 操作系统基础

| 文档 | 内容范围 |
| --- | --- |
| [虚拟内存、按需分配与缺页异常](<operating-systems/虚拟内存、按需分配与缺页异常.md>) | 虚拟地址与物理内存、页表、按需分配、缺页异常及非法访问 |
| [macOS 隔离标记](<operating-systems/macOS 隔离标记.md>) | 隔离标记的含义、首次打开时的影响，以及查看与移除 |
| [内核、用户态与系统调用](<operating-systems/内核、用户态与系统调用.md>) | 内核的职责、用户态与内核态、系统调用，以及进入内核、线程阻塞与线程切换的区别 |
| [文件描述符、管道与 epoll](<operating-systems/文件描述符、管道与 epoll.md>) | 文件描述符、管道与 Shell 中的 \|、eventfd、epoll 的注册与等待、epoll_wait 的超时参数、阻塞等待与忙等 |
| [套接字：监听、连接与本地套接字](<operating-systems/套接字.md>) | 网络套接字与本地套接字的地址、监听套接字与已连接套接字、accept 与等待队列、TCP 端口与连接的四项标识、本地套接字的路径与权限、套接字与管道的区别 |
| [文件锁：flock 与进程间互斥](<operating-systems/文件锁.md>) | 进程内的锁与进程间互斥、flock 的共享锁、排他锁、解锁与非阻塞标志、加锁示例、锁的释放时机、建议性锁 |

## 文档锚点、内部链接与交叉引用

锚点是文档中跳转目标的标记。HTML 用 `id` 声明锚点，Markdown 链接用 `#` 加片段标识跳到这个位置。

```html
<a id="symbol-search"></a>
```

```markdown
[符号搜索](#symbol-search)
```

同一文档中的锚点 id 必须唯一。修改标题时保留原来的 id，基于这个 id 的链接仍然有效。是否支持 HTML 锚点，取决于文档渲染器。

交叉引用是在一处内容中指向另一处相关内容，本笔记之间通过相对链接互相引用。
