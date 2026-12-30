# Study

个人学习笔记与技术记录。把学习中遇到的问题、推导过程和实践心得整理在这里，方便日后查阅。

## 文档目录

- [WebP 有损压缩：从像素到比特](./webp/README.md) — 从 RGB、色度采样讲到预测、变换、量化和熵编码，配有图解和手算示例。

- [知识笔记总目录](./notes/README.md) — 按主题查阅通用概念、工作机制与独立示例。

- [iOS 本地多语言与即时切换](<notes/ios/iOS 本地多语言与即时切换.md>) — 本地语言资源、偏好持久化、UIKit 文案刷新与 Locale。
- [iOS 组件化：职责、接口与依赖](<notes/engineering/iOS 组件化.md>) — 组件边界、公开接口及工程组织方式。

## 按主题查阅

| 分类 | 文档数 | 内容 |
| --- | --- | --- |
| [语言与运行时](./notes/README.md#语言与运行时) | 19 | Swift 基础语法与类型系统；Swift 内存管理、值语义与对象引用；Swift 内存区域、对象头与引用计数实现；Swift 并发；Swift 属性、初始化方法与扩展限制；Swift 集合、KeyPath 与写时复制；Swift Codable 与序列化复制；Swift / Objective-C 运行时与方法派发；Objective-C 消息机制；Objective-C ARC；调用私有接口；KVC 与 KVO；TypeScript、JavaScript 与 Worker 线程通信；C++ 静态存储期对象与初始化；Kotlin 基础语法与 Swift 对照；Kotlin 协程与 suspend；Java 接口、Lambda 与动态代理；Java 单例与类初始化；Java 线程同步与锁的实现 |
| [iOS 界面、事件与调度](./notes/README.md#ios-界面事件与调度) | 7 | Darwin、应用框架与系统服务；iOS 应用启动、窗口与输入事件；UIKit 布局、列表与 MVVM；SwiftUI 声明式界面与布局；响应式编程与事件通知；iOS 线程与任务调度；Core Animation 渲染与性能分析工具 |
| [Android 应用开发](./notes/android/README.md) | 14 | 系统分层与应用启动；工程结构、依赖库与安装包；资源与 R 类；应用组件、Context 与权限；Activity、Fragment 与页面组织；页面生命周期与状态保存；主线程、Handler 与 ANR；StateFlow 与 repeatOnLifecycle；View、ViewGroup 与 XML 布局；View 绘制流程与屏幕刷新；触摸事件；列表复用；ValueAnimator；内存泄漏与 OOM |
| [跨平台与宿主通信](./notes/README.md#跨平台与宿主通信) | 2 | WebView 与 Lynx 双向通信；Lynx 渲染、线程模型与资源更新 |
| [软件设计与工程工具](./notes/README.md#软件设计与工程工具) | 7 | 设计模式与 Swift 实践；Xcode 工程管理与构建；XCTest 与 UI 自动化测试；CocoaPods、Podfile 与依赖管理；iOS 组件化；SDK 接口设计、版本兼容与二进制分发；Gradle 构建脚本与 .kts 文件 |
| [网络与存储](./notes/README.md#网络与存储) | 16 | 网络请求与代理；HTTP/1.1、HTTP/2 与流式响应；消息分帧与序列化格式；字符编码：ASCII、Unicode、UTF-8 与 URL 编码；长连接的建立、保活、断开与重连；TCP 连接建立与数据传输；TCP 连接关闭；移动端远程推送；本机网络路径：网卡、路由表、网关、系统代理、TUN 模式、DNS 与 VPN；iOS 文件存储；iOS 数据持久化；数据库索引与 B+ 树；SQL 多表查询：JOIN 与 UNION；Android 数据存储；数据库范式；MySQL 事务并发、锁与日志 |
| [实验与统计](./notes/README.md#实验与统计) | 1 | A/B 实验与统计：显著性、实验归因、多实验并行与指标口径 |
| [AI 辅助开发](./notes/README.md#ai-辅助开发) | 1 | AI Agent 原理与开发验证 |

[Android 应用开发](./notes/android/README.md)：14 篇文档，从系统分层、应用启动、工程构建和应用组件，到页面、主线程、界面绘制、触摸事件和内存管理。
