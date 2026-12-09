# SDK 接口设计、版本兼容与二进制分发

[返回笔记目录](../README.md)

本文说明 SDK 公开接口的设计要点、SDK 升级时的兼容规则、Swift 二进制库的模块稳定与库演进，以及通过 Swift Package Manager 分发 SDK 的方式。示例使用一个虚构的广告 SDK `AdSDK`，游戏 App 集成 `AdSDK` 播放激励视频广告。

## 本文目录

- [SDK 公开接口设计](#sdk-公开接口设计)
  - [初始化流程](#初始化流程)
  - [回调线程约定](#回调线程约定)
  - [错误码设计](#错误码设计)
- [版本兼容：源码兼容与二进制兼容](#版本兼容源码兼容与二进制兼容)
  - [语义化版本号](#语义化版本号)
  - [源码兼容的改法](#源码兼容的改法)
  - [符号、方法签名与二进制兼容](#符号方法签名与二进制兼容)
- [Swift 二进制库的模块稳定与库演进](#swift-二进制库的模块稳定与库演进)
  - [ABI 稳定与模块稳定](#abi-稳定与模块稳定)
  - [.swiftinterface 文本接口](#swiftinterface-文本接口)
  - [库演进模式与类型布局](#库演进模式与类型布局)
  - [@unknown default 与 default](#unknown-default-与-default)
  - [库演进的代价与限制](#库演进的代价与限制)
- [SDK 二进制产物的集成问题](#sdk-二进制产物的集成问题)
- [通过 Swift Package Manager 分发 SDK](#通过-swift-package-manager-分发-sdk)
  - [Git tag 与版本号](#git-tag-与版本号)
  - [Package.swift 与 binaryTarget](#packageswift-与-binarytarget)
  - [CocoaPods 与 SPM 的对比](#cocoapods-与-spm-的对比)

## SDK 公开接口设计

SDK（Software Development Kit，软件开发工具包）是供其他开发者集成某项能力的一组交付内容，定义见 [SDK、API 与交付形式](<iOS 组件化.md#sdkapi-与交付形式>)。接口是 SDK 对外公开、让调用方使用的类、方法和参数。调用方是集成并调用 SDK 的一方，例如游戏 App。调用方只能看到接口，看不到 SDK 内部实现，所以接口必须写明初始化方式、回调线程和失败原因。

### 初始化流程

初始化是 SDK 在正式工作前做的一次性准备，例如校验 AppKey、拉取配置、准备缓存。

```swift
AdSDK.initialize(appKey: "abc123") { result in
    switch result {
    case .success:
        print("初始化完成，可以加载广告")
    case .failure(let error):
        print("初始化失败：\(error.code)")
    }
}
```

执行顺序：

1. 游戏 App 在启动时调用 `AdSDK.initialize`，传入 AppKey 和完成回调。
2. `AdSDK.initialize` 立即返回，主线程继续执行。
3. `AdSDK` 在后台线程校验 AppKey、拉取配置。
4. `AdSDK` 完成准备后调用完成回调，传入成功或错误。

设计时要规定以下情况：

- **异步返回结果**：联网需要时间。初始化接口同步等待网络结果时，App 启动阶段的主线程会被卡住，所以初始化结果通过回调返回。
- **重复调用**：调用方调用两次 `initialize` 时，`AdSDK` 只真正执行一次，第二次调用拿到同一个结果。
- **初始化完成前调用其他接口**：`AdSDK` 可以立即通过回调返回“未初始化”错误，也可以把请求排队，等初始化完成后执行。两种做法都要写进文档。
- **懒加载**：懒加载是把非必需的准备工作推迟到第一次用到时再做。宿主 App 是集成 SDK 的那个 App，宿主 App 的启动速度直接影响用户体验，所以初始化只做必需的工作。

### 回调线程约定

回调是调用方先把一段代码（闭包或 delegate 方法）交给 SDK，SDK 在某件事发生后执行这段代码。主线程是 iOS 上唯一允许更新界面的线程。

回调闭包由调用方编写，执行线程却由 SDK 决定，所以 SDK 必须在文档中约定回调线程。例如：

```swift
AdSDK.loadRewardedAd { result in
    self.showAdButton.isHidden = false
}
```

`showAdButton` 是界面控件。`AdSDK` 在主线程调用这个闭包时，按钮正常显示；`AdSDK` 在后台线程调用时，按钮可能显示错乱，Main Thread Checker 会报警告，严重时 App 崩溃。调用方看不到 SDK 内部代码，无法自己查出回调线程。

后台线程回调还会引发数据竞争。数据竞争是两个线程同时读写同一个变量，且至少一个线程在写，读写结果不可预测。调用方知道回调线程，才能判断是否要给共享变量加锁。

常见做法是 SDK 统一切回主线程再回调：

```swift
func notifyLoaded(_ completion: @escaping (Result<Void, AdError>) -> Void) {
    DispatchQueue.main.async {
        completion(.success(()))
    }
}
```

`DispatchQueue.main.async` 把闭包放进主线程的任务队列，主线程稍后执行闭包。另一种做法是让调用方传入回调队列，调用方不传时默认使用主线程。

回调还要满足两条规则：

- **每次请求只回调一次**：`AdSDK` 先因为超时回调失败、之后网络结果到达又回调成功时，游戏 App 可能发放两次奖励。
- **delegate 使用弱引用**：`weak var delegate` 不增加对象的引用计数，页面关闭后页面对象可以正常释放。

### 错误码设计

错误码是 SDK 在失败时返回的编号或枚举值，用来说明失败的具体原因。

调用方根据失败原因采取不同行动：

| 失败原因 | 调用方的行动 |
|---|---|
| 未初始化 | 先调用 `initialize` |
| 网络错误 | 稍后重试 |
| 无填充（暂时没有广告可播） | 隐藏“看广告领奖励”按钮 |
| AppKey 无效 | 开发阶段修改配置，重试无效 |

```swift
public enum AdErrorCode: Int {
    case notInitialized = 1001
    case invalidAppKey  = 1002
    case network        = 2001
    case noFill         = 3001
}

public struct AdError: Error {
    public let code: AdErrorCode
    public let message: String              // 给开发者看的说明
    public let underlyingError: Error?      // 系统或网络库返回的原始错误
}
```

设计原则：

- **按调用方的处理方式分类**：调用方处理方式相同的情况合并成一个错误码。
- **数值按区间分段**：1xxx 表示配置错误，2xxx 表示网络错误，3xxx 表示广告错误。
- **发布后不改含义**：调用方代码里写了 `if code == .noFill` 或判断数值 `3001`。SDK 新版本改变 `3001` 的含义后，调用方的判断会在没有任何编译错误的情况下出错。
- **保留原始错误**：`underlyingError` 让排查问题时能看到最底层的原因。

## 版本兼容：源码兼容与二进制兼容

一个 SDK 会被很多 App 集成，各 App 升级 SDK 的时间不同。兼容分两个层次：

- **源码兼容**：SDK 升级后，调用方的源代码不用修改，重新编译就能通过。
- **二进制兼容**：SDK 升级后，已经编译好的二进制文件不用重新编译，和新 SDK 放在一起也能正常运行。二进制是编译器把源代码翻译成的机器可执行文件。

### 语义化版本号

语义化版本号写作 `主版本.次版本.修订号`，例如 `2.3.1`：

| 变化 | 示例 | 含义 |
|---|---|---|
| 修订号 +1 | `2.3.1` → `2.3.2` | 只修复 bug，接口不变 |
| 次版本 +1 | `2.3.2` → `2.4.0` | 新增功能，旧接口仍可用 |
| 主版本 +1 | `2.4.0` → `3.0.0` | 存在破坏兼容的改动，调用方需要改代码 |

以下改动会破坏兼容，只能出现在主版本升级中：删除或重命名公开的方法、类、属性；给已有方法增加必填参数；修改参数或返回值类型；改变原有行为，例如回调线程从主线程改成后台线程；修改已有错误码的含义。

### 源码兼容的改法

**新增参数时给默认值：**

```swift
// 旧版本
func showRewardedAd(from vc: UIViewController)

// 新版本：旧代码 showRewardedAd(from: vc) 仍能编译
func showRewardedAd(from vc: UIViewController, muted: Bool = false)
```

旧代码没有传 `muted`，编译器在编译调用方代码时自动补上默认值 `false`。

**接口改名时先标记废弃，再删除：**

```swift
@available(*, deprecated, renamed: "showRewardedAd(from:)")
func playAd(from vc: UIViewController) {
    showRewardedAd(from: vc)   // 旧方法转调新方法
}
```

调用方继续使用 `playAd` 时，代码照常运行，Xcode 显示废弃警告并提示新名字。过几个版本后，SDK 再删除 `playAd` 并在更新说明中写明。从标记废弃到删除的这段时间叫废弃周期。

**用配置对象代替一长串参数：**

```swift
public struct AdConfig {
    public var appKey: String
    public var testMode: Bool = false
    public var timeout: TimeInterval = 10
}

AdSDK.initialize(config: config) { ... }
```

以后新增配置项时，只给 `AdConfig` 增加带默认值的属性，`initialize` 的方法签名保持不变。

### 符号、方法签名与二进制兼容

方法签名是方法名加上参数标签和参数类型。编译器编译一处方法调用时，把调用写成符号；符号是函数或方法在二进制中的名字，由方法签名编码而来。运行时，系统按符号在库的二进制里查找方法。

给方法增加带默认值的参数，只保证源码兼容。下面用简化后的可读名字说明（真实符号是编码后的字符串）：

1. 旧版 `showRewardedAd(from:)` 的符号相当于 `showRewardedAd_from_UIViewController`。
2. 新版 `showRewardedAd(from:muted:)` 的符号变成 `showRewardedAd_from_UIViewController_muted_Bool`，新版 `AdSDK` 中不再有旧符号。
3. 第三方“广告适配器”插件只发布二进制，适配器用旧版 `AdSDK` 编译，二进制里记录的是旧符号。
4. 游戏 App 把 `AdSDK` 升级到新版，适配器仍是旧二进制，游戏 App 无法重新编译适配器。
5. 系统按旧符号在新 `AdSDK` 中查找失败：静态链接时链接器报 `Undefined symbol`；动态链接时 App 启动报 `dyld: Symbol not found` 并崩溃。

保持二进制兼容的做法是保留旧方法，旧方法转调新方法：

```swift
public func showRewardedAd(from vc: UIViewController) {
    showRewardedAd(from: vc, muted: false)
}

public func showRewardedAd(from vc: UIViewController, muted: Bool) { ... }
```

新版 `AdSDK` 同时提供旧符号和新符号。旧适配器按旧符号找到旧方法；新编译的代码直接调用新方法。

结论：SDK 只要可能被其他预编译库依赖，就只能新增公开方法，不能删除或修改已发布公开方法的签名。

## Swift 二进制库的模块稳定与库演进

Xcode 构建设置 `BUILD_LIBRARY_FOR_DISTRIBUTION`（Build Libraries for Distribution）只影响以二进制形式分发的 Swift 库。以源码分发的库由调用方现场编译，不需要这个设置。开启后，Xcode 为库生成 `.swiftinterface` 文本接口，并开启库演进模式。

### ABI 稳定与模块稳定

调用方使用一个 Swift 二进制库要经过两个阶段：

1. **编译阶段**：调用方的 Swift 编译器从库的模块描述文件中读取公开类型、方法和参数类型，检查调用代码并生成调用。
2. **运行阶段**：调用方的机器码调用库的机器码。双方对参数传递方式、对象内存布局等约定必须一致，这套约定叫 ABI（Application Binary Interface，应用二进制接口）。

| 阶段 | 需要的稳定性 | Swift 版本 | 是否需要开关 |
|---|---|---|---|
| 运行阶段 | ABI 稳定：不同编译器版本生成的机器码能互相调用 | Swift 5.0 | 不需要 |
| 编译阶段 | 模块稳定：新版本编译器能读取旧版本编译器生成的模块描述 | Swift 5.1 | 需要开启 `BUILD_LIBRARY_FOR_DISTRIBUTION` |

Swift 编译器默认为库生成 `.swiftmodule` 模块描述文件。`.swiftmodule` 是二进制格式，和生成它的编译器版本严格绑定。例如 SDK 团队用 Swift 5.9 编译器生成 `AdSDK.xcframework`，游戏团队用 Swift 6 编译器编译游戏，游戏的编译器读不懂 Swift 5.9 的 `.swiftmodule`，编译失败：

```text
Module compiled with Swift 5.9 cannot be imported by the Swift 6.0 compiler
```

不开启模块稳定时，调用方每升级一次 Xcode，SDK 团队都要用同版本 Xcode 重新编译发版。

### .swiftinterface 文本接口

开启 `BUILD_LIBRARY_FOR_DISTRIBUTION` 后，Xcode 在 `.swiftmodule` 之外生成 `.swiftinterface`。`.swiftinterface` 是文本文件，内容是 Swift 代码形式的公开声明，不包含实现：

```swift
// swift-interface-format-version: 1.0
// swift-compiler-version: Apple Swift version 5.9
// swift-module-flags: -target arm64-apple-ios13.0 -enable-library-evolution -module-name AdSDK
import Foundation
import UIKit

public enum AdSDKManager {
  public static func initialize(appKey: Swift.String, completion: @escaping (Swift.Result<Swift.Void, AdSDK.AdError>) -> Swift.Void)
}
```

调用方编译时的过程：

1. 游戏的 Swift 6 编译器发现 `AdSDK.swiftmodule` 来自旧版本编译器，无法读取。
2. 编译器读取 `AdSDK.swiftinterface`，按 Swift 源代码解析公开声明。
3. 编译器根据 `.swiftinterface` 生成自己能读取的模块描述，并缓存起来。
4. 编译器用这份描述检查游戏代码、生成对 `AdSDK` 的调用。
5. 运行时，ABI 稳定保证游戏的机器码能正确调用 `AdSDK` 的机器码。

兼容方向是新编译器读取旧库：用 Swift 5.9 编译的 SDK 可以给 Swift 5.10、Swift 6 的 App 使用。旧编译器可能不认识新语法，所以 SDK 团队一般用仍被支持的较旧 Xcode 编译发版。

### 库演进模式与类型布局

库演进模式（library evolution）是让库在新版本中改变类型布局、而已编译的调用方仍能正确运行的编译模式。`.swiftinterface` 中的 `-enable-library-evolution` 表示库演进已开启。类型布局是类型的大小以及每个字段在内存中的偏移。

```swift
public struct AdConfig {
    public var appKey: String
    public var timeout: Double
}
```

未开启库演进时，调用方的编译器知道 `AdConfig` 的大小和各字段偏移，并把这些数字写进调用方的机器码。SDK 新版给 `AdConfig` 增加字段 `testMode` 后，大小和布局都变了；调用方没有重新编译时，仍按旧布局读写，结果是读错数据或崩溃。

开启库演进后，调用方的编译器不写死 `AdConfig` 的布局。调用方运行时通过库提供的函数查询类型大小和字段位置，所以布局变化后仍能正确读写。库演进模式下，SDK 可以在不破坏二进制兼容的前提下：

- 给公开结构体或类增加存储属性；
- 调整私有属性的顺序；
- 给公开枚举增加 case。

`@frozen` 标记表示类型的布局（对枚举来说包括 case 列表）以后不再改变。编译器会对 `@frozen` 类型写死布局，换取更快的访问；`@frozen` 发布后不能撤销，撤销会破坏二进制兼容。

### @unknown default 与 default

库演进模式下、没有标 `@frozen` 的公开枚举，以后可能增加 case。调用方 `switch` 这类枚举时，即使列全了已知 case，编译器也要求补一个 `@unknown default` 或 `default` 分支。缺少时，Swift 5 语言模式下是警告，Swift 6 语言模式下是错误。

两种分支在运行时的行为相同：值没有匹配前面任何 case 时进入该分支。区别在编译时的检查：

- `default` 接住所有没有写出的 case，编译器不再检查漏写。
- `@unknown default` 只负责接住编译时还不存在的未来 case，编译器仍检查当前已知的 case 是否全部写出，漏写时给出警告。

```swift
switch error.code {
case .notInitialized:
    AdSDKManager.initialize(...)
case .invalidAppKey:
    assertionFailure("AppKey 配置错误")
case .network:
    retryLater()
case .noFill:
    hideAdButton()
@unknown default:
    hideAdButton()   // 将来 SDK 新增的错误码进入这里
}
```

`AdSDK 2.4` 新增 `case adExpired` 后：

| 写法 | 游戏重新编译时 | 运行时遇到 `adExpired` |
|---|---|---|
| `default` | 没有警告，开发者不知道新增了错误码 | 进入 `default` |
| `@unknown default` | 警告 `add missing case: '.adExpired'` | 开发者补充处理前，进入 `@unknown default` |

`@unknown default` 只能用于枚举的 `switch`，并且必须是最后一个分支。自己工程中定义的枚举列全所有 case 即可，以后新增 case 时编译器会直接报错，见 [可选类型、状态表达与并发支持](<../language/Swift 基础语法与类型系统.md#可选类型状态表达与并发支持>)。

### 库演进的代价与限制

- **访问速度略慢**：调用方运行时查询类型布局，比按写死的偏移直接读取多一步。
- **依赖也要开启**：SDK 的公开接口用到另一个 Swift 库的类型时，那个库也必须以库演进模式构建，否则 `.swiftinterface` 无法生成。
- **公开类型不要与模块同名**：模块叫 `AdSDK`，模块中又有 `public class AdSDK` 时，`.swiftinterface` 中的 `AdSDK.AdError` 无法判断 `AdSDK` 指模块还是类，解析失败。

## SDK 二进制产物的集成问题

静态库与动态库在链接、打包、装载上的区别见 [编译、链接、嵌入与装载](<Xcode 工程管理与自动化测试.md#编译链接嵌入与装载>)。SDK 以二进制交付时，还要处理以下问题：

- **`.framework` 只是包装格式**：`.framework` 目录里放二进制、头文件、资源和模块信息，里面的二进制可以是静态库也可以是动态库，由构建设置 `Mach-O Type` 决定。`XCFramework` 再把多个平台的 `.framework` 或 `.a` 组织在一起。
- **静态库不能直接携带资源**：`.a` 只包含代码，SDK 需要另外提供 `.bundle` 存放图片和配置；`.framework` 可以直接包含资源。
- **静态库的重复符号**：静态版 `AdSDK` 内部打包了一份 `AFNetworking`，游戏 App 自己也引入 `AFNetworking` 时，链接器把两份代码都放进可执行文件，报 `duplicate symbol`，或者 Objective-C 运行时发现同名类、只使用其中一个。SDK 的规避方法是少依赖第三方库；必须依赖时声明为外部依赖，由调用方引入一份；或者给打包进 SDK 的第三方类加前缀改名。
- **分类需要 `-ObjC`**：静态库中的 Objective-C 分类可能不被链接器提取，原因见 [静态库的目标文件提取与代码裁剪](<Xcode 工程管理与自动化测试.md#静态库的目标文件提取与代码裁剪>)。SDK 文档通常要求集成方在 `Other Linker Flags` 中添加 `-ObjC`，或在 podspec 中自动添加。
- **第三方动态库不跨 App 共享**：iOS 上每个 App 都在自己的安装包中携带一份第三方动态库，只有 UIKit、Foundation 等系统动态库被所有 App 共用。iOS 上选择第三方动态库的理由是携带资源、多个模块共用一份代码，而不是节省内存。

## 通过 Swift Package Manager 分发 SDK

Swift Package Manager（SPM）是苹果官方的包与依赖管理工具，内置在 Xcode 和 Swift 工具链中。调用方在 Xcode 中选择 File → Add Package Dependencies，填写 SDK 的 Git 仓库地址并选择版本规则，Xcode 下载 SDK 并直接加入工程，不生成额外的工程或 workspace。Xcode 把最终选中的版本记录在 `Package.resolved` 中。CocoaPods 的分发方式见 [podspec：源码、二进制与资源](<CocoaPods、Podfile 与依赖管理.md#podspec源码二进制与资源>)。

### Git tag 与版本号

Git 每次提交（commit）保存一份代码快照，并用 40 位哈希值标识这份快照。tag（标签）是给某一个提交起的固定名字：

```bash
git tag 2.3.5            # 给当前提交打上名字 2.3.5
git push origin 2.3.5    # 把 tag 推到远端仓库
```

分支会随新提交向前移动；tag 打好后始终指向同一个提交，所以适合表示版本号。SPM 没有中心化索引，Git 仓库地址就是包的身份，tag 就是版本号。调用方选择“从 `2.3.0` 起、不超过 `3.0.0`”时，SPM 读取仓库的全部 tag，选出符合规则的最大版本，例如 `2.3.5`，再取出该 tag 指向的代码。

### Package.swift 与 binaryTarget

SDK 开发者在 Git 仓库根目录放置 `Package.swift`。`Package.swift` 是用 Swift 编写的包描述文件：

```swift
// swift-tools-version:5.9
import PackageDescription

let package = Package(
    name: "AdSDK",
    platforms: [.iOS(.v13)],
    products: [
        .library(name: "AdSDK", targets: ["AdSDK"])
    ],
    targets: [
        .binaryTarget(
            name: "AdSDK",
            url: "https://example.com/AdSDK-2.3.5.xcframework.zip",
            checksum: "3f2a...e91c"
        )
    ]
)
```

- `products`：包对外提供的库，调用方选择需要的 product。
- `targets`：包内部的构建单元。开源 SDK 用 `.target` 指向源码目录；闭源 SDK 用 `.binaryTarget` 指向编译好的 XCFramework 压缩包。
- `checksum`：根据 zip 文件内容计算出的校验值。Xcode 下载 zip 后重新计算，结果不一致时拒绝使用，防止文件被篡改。

发布新版本时，SDK 开发者上传新的 zip，修改 `url` 和 `checksum`，提交后打上新的 tag。

### CocoaPods 与 SPM 的对比

| 对比项 | CocoaPods | SPM |
|---|---|---|
| 出品方 | 社区工具，Ruby 实现 | 苹果官方，内置在 Xcode 中 |
| 集成方式 | 生成 `Pods.xcodeproj` 和 `.xcworkspace`，修改工程配置 | Xcode 原生支持，不修改工程结构 |
| SDK 侧描述文件 | podspec | `Package.swift` |
| 版本锁定文件 | `Podfile.lock` | `Package.resolved` |
| 版本来源 | 公共 Specs 仓库中的 podspec | Git 仓库的 tag |
| 闭源二进制 | `vendored_frameworks` | `binaryTarget` |
| 自定义编译参数 | 灵活，可通过 xcconfig 修改大量设置 | 只能设置少量参数 |

商业 SDK 通常同时提供 podspec、`Package.swift` 和可直接下载的 XCFramework。每次发版只编译一次 XCFramework，再分别更新 podspec 的版本号以及 `Package.swift` 的 `url` 和 `checksum`。Unity 导出的 iOS 工程常通过 External Dependency Manager 插件生成 Podfile 并执行 `pod install`，所以游戏行业中 CocoaPods 仍然常见。
