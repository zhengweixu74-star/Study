# XCTest 与 UI 自动化测试

[返回笔记目录](../README.md)

## 本文目录

- [自动化测试与断言](#自动化测试与断言)
  - [XCTest 与 Swift Testing](#xctest-与-swift-testing)
- [UI 测试与设备端 Driver](#ui-测试与设备端-driver)
  - [UI 测试与目标 App](#ui-测试与目标-app)
  - [命令行工具与设备端 Driver](#命令行工具与设备端-driver)
  - [USB 端口转发与 CoreDevice 隧道](#usb-端口转发与-coredevice-隧道)
  - [隧道内的连接与分层](#隧道内的连接与分层)
  - [XCTest 真机会话与 DTX](#xctest-真机会话与-dtx)
  - [无障碍快照与截图](#无障碍快照与截图)
  - [界面静止等待与元素位置稳定](#界面静止等待与元素位置稳定)
  - [被遮挡的元素与按坐标点击](#被遮挡的元素与按坐标点击)
  - [合成触摸事件](#合成触摸事件)
- [测试的创建与运行](#测试的创建与运行)
  - [创建和运行 XCTestCase](#创建和运行-xctestcase)
  - [Scheme 与测试计划](#scheme-与测试计划)
  - [宿主 App、运行环境与构建范围](#宿主-app运行环境与构建范围)

## 自动化测试与断言

自动化测试把“准备数据 → 执行操作 → 检查结果”写成程序，由工具重复执行。单元测试直接验证函数或状态逻辑；UI 自动化测试通过操作界面验证交互流程。AI 可以帮助生成用例和代码；测试是否通过，由实际执行时的断言结果决定。测试通过只说明被覆盖的场景符合预期，未覆盖的场景仍可能有问题。

下面用“在数组中按 ID 查找评论”演示单元测试：数组包含 A、B、C，查找 B 应返回 B；查找不存在的 D 或查询空数组应返回 nil。示例数据由测试代码构造，不依赖网络接口：

```swift
import XCTest

final class CommentTests: XCTestCase {
    struct Comment {
        let id: String
        let text: String
    }

    func findComment(id: String, in comments: [Comment]) -> Comment? {
        comments.first { $0.id == id }
    }

    func testFindExistingComment() {
        let comments = [
            Comment(id: "A", text: "评论 A"),
            Comment(id: "B", text: "评论 B"),
            Comment(id: "C", text: "评论 C")
        ]
        let result = findComment(id: "B", in: comments)
        XCTAssertEqual(result?.id, "B")
    }

    func testMissingComment() {
        let result = findComment(id: "D", in: [Comment(id: "A", text: "评论 A")])
        XCTAssertNil(result)
    }

    func testEmptyList() {
        XCTAssertNil(findComment(id: "B", in: []))
    }
}
```

`XCTAssertEqual` 检查两值相等，`XCTAssertNil` 检查结果为空；不满足预期就报告失败。若误把查找实现改成无条件返回 `comments.first`，前两项会失败：查 B 却得到 A，查 D 也错误地得到 A。空列表用例仍然通过，因为 `comments.first` 对空数组同样返回 nil；这说明需要用多个用例覆盖不同情况。

测试代码由 XCTest 的测试运行器执行。开发者不用手动进入页面，也不用在 `main.swift`、AppDelegate 或页面里创建测试类并调用测试方法。启动测试后，测试运行器负责创建测试实例、调用符合规则的测试方法、收集断言结果。页面里手动构造数据也可验证逻辑，区别见[页面验证与独立验证](<设计模式与 Swift 实践.md#独立验证与页面验证>)。

### XCTest 与 Swift Testing

| 对比 | XCTest | Swift Testing |
|-|-|-|
| 导入 | `import XCTest` | `import Testing` |
| 测试组织 | 类继承 `XCTestCase` | 可使用结构体、类或独立函数 |
| 标记测试 | 无参数、返回 Void，方法名以 `test` 开头 | 使用 `@Test` 标记函数 |
| 检查预期 | `XCTAssertEqual(a, b)`、`XCTAssertNil(value)` 等 | `#expect(a == b)`、`#expect(value == nil)` 等 |
| 主要适用范围 | 单元、集成、UI、性能测试 | 单元、集成测试 |

二者可以在同一个测试 Target 中共存。新建文件时选项中的 `Language: Swift` 只表示代码语言；继承 `XCTestCase`、使用 `XCTAssert...` 的测试属于 XCTest，与用 Swift 语言编写无关。

## UI 测试与设备端 Driver

### UI 测试与目标 App

`XCTest` 是 Apple 提供的测试框架，支持单元测试、集成测试、UI 测试和性能测试。单元测试调用被测函数并检查结果；UI 测试通过测试运行程序启动或激活 App、查找控件、执行输入，再检查界面状态。UI 测试代码通常在独立的测试运行程序中执行，与被测 App 分属不同进程。

`XCUIApplication` 是 XCTest 中代表某个 App、供 UI 测试查询和控制的对象。创建 `XCUIApplication` 对象不会启动 App，调用 `launch()` 才会启动：

```swift
// 使用 UI 测试目标中配置的目标 App。
let configuredApp = XCUIApplication()

// 显式指定目标 App。
let specifiedApp = XCUIApplication(bundleIdentifier: "com.example.Demo")
specifiedApp.launch()
```

`bundleIdentifier` 使用 App 的应用标识，即用于区分应用的 `CFBundleIdentifier` 值，例如 `com.example.Demo`。显示在主屏幕上的名称可能与应用标识不同。`XCUIApplication()` 使用 UI 测试目标中配置的目标 App，与当前前台显示哪个 App 无关。

`launch()` 启动 App，并在必要时重新启动已经运行的目标 App。需要保留现有运行状态并切到前台时，可使用 `activate()`；需要结束 App 进程时，可使用 `terminate()`。

`XCUIElement` 是 UI 测试中代表一个可查询界面元素的对象。测试按元素类型、标签或无障碍标识定位按钮和输入框，再调用公开 UI 测试方法执行操作。例如，App 已为保存按钮设置 `accessibilityIdentifier = "saveButton"`：

```swift
import XCTest

final class DemoUITests: XCTestCase {
    func testSave() {
        let app = XCUIApplication(bundleIdentifier: "com.example.Demo")
        app.launch()

        let saveButton = app.buttons["saveButton"]
        XCTAssertTrue(saveButton.waitForExistence(timeout: 5))
        saveButton.tap()

        XCTAssertTrue(app.staticTexts["已保存"].waitForExistence(timeout: 5))
    }
}
```

测试先等待按钮出现，再点击按钮，最后检查完成提示。`waitForExistence(timeout:)` 在给定时限内等待元素出现。元素存在时仍可能被遮挡或不可交互，见下文[被遮挡的元素与按坐标点击](#被遮挡的元素与按坐标点击)；用例要求按钮可点击时，还应检查 `isHittable` 或等待对应的可交互条件。`tap()` 执行完只说明点击已经发出；保存是否成功，要靠最后一步检查“已保存”提示来确认。

### 命令行工具与设备端 Driver

命令行工具（CLI）是接收命令名称和参数并执行工作的程序。设备端 Driver 是运行在设备上、接收自动化请求并调用设备操作能力的程序。这里的 Driver 指自动化执行程序，与硬件驱动无关；Driver 是各工具自己的叫法，Apple 没有规定统一的组件名称。

`ios-use` 是第三方命令行工具。`dom`、`tap`、`swipe`、`input` 等命令名称及参数由工具作者定义。Apple 只提供 XCTest 及相关 UI 测试能力；工具把这些能力组织成自己的请求和执行方式。命令类别可以包括：

| 能力 | 工具命令示例 | 输入或结果 |
| --- | --- | --- |
| 读取界面 | `dom` | 返回可访问元素的名称、类型、状态和区域 |
| 模拟操作 | `tap`、`longpress`、`swipe` | 根据元素或坐标执行点击、长按或滑动 |
| 输入文字 | `input` | 向选定的可输入控件传入文本 |
| 管理 App | `activateApp`、`terminateApp` | 使用应用标识激活或结束指定 App |
| 获取画面 | `screenshot` | 返回屏幕截图 |
| 系统操作 | `home`、`dismissAlert` | 返回主屏幕或按命令约定关闭弹窗 |

各命令的具体参数和支持范围取决于工具版本。表中的名称是工具命令，与 XCTest 的方法名是两套名称。

采用设备端 Driver 的 UI 操作链路通常为：

```text
AI 读取界面并选择动作
    → 电脑上的 CLI 解析命令与参数
    → CLI 将请求编码并通过设备连接发送
    → 设备端 Driver 解析请求并选择处理方法
    → Driver 查询元素或调用测试能力执行操作
    → Driver 返回结果
    → AI 再次观察界面并检查预期结果
```

例如，电脑执行 `tap` 命令后，CLI 先把目标元素或坐标编码成请求，再发送给 iPhone 上的 Driver。Driver 收到请求后解析操作类型，再调用设备上的 UI 测试能力。系统最终将输入事件交给前台 App，App 按正常事件处理流程响应。

普通 UI 测试执行完预设步骤后结束。要让 Driver 持续接收命令，可以让测试方法启动一个监听端口的服务，并在服务运行期间保持测试方法运行。这样 CLI 可以多次连接同一个 Driver，单次连接结束后测试会话仍可继续。

CLI 与 Driver 之间的请求格式由工具自己定义。例如 Appium 的 iOS 组件 WebDriverAgent（WDA）在设备上提供 HTTP 接口，请求和响应使用 JSON 文本；也有工具直接在 TCP 连接上使用“长度前缀 + 二进制序列化”的自定义帧。两种格式的区别见[消息分帧与序列化格式](<../network-and-storage/消息分帧与序列化格式.md>)。

命令与 Apple API 不一定一一对应。某个工具可能按标签查找元素后调用 `XCUIElement.tap()`，也可能先取得区域、计算坐标，再合成按下和松开的输入事件，见下文[合成触摸事件](#合成触摸事件)。滑动可以通过坐标拖动能力实现。使用私有测试接口的工具还受系统和工具版本约束；私有接口属于特定版本的内部实现，Apple 不把私有接口作为公开 API 提供。

设备管理命令还可以直接调用设备服务。选择设备决定在哪台设备上操作，应用标识决定要启动哪个 App。启动请求发出后，工具可以再让 Driver 确认目标 App 是否已进入前台。

### USB 端口转发与 CoreDevice 隧道

usbmux 允许一条 USB 线承载多条独立连接。Mac 上的后台进程 `usbmuxd` 在 `/var/run/usbmuxd` 接收本机程序的请求，通信方式见[本地套接字](<../ios/iOS 进程间通信与应用扩展.md#socket文件系统路径与实际数据传递>)。CLI 根据设备唯一标识（UDID）选定设备后，向 `usbmuxd` 指定设备编号和目标端口。连接成功后，双方就能经 USB 收发字节。

连接请求中写明设备编号和手机上的 TCP 端口号。`usbmuxd` 回复成功后，同一个本地套接字不再用于和 `usbmuxd` 对话，变成通向手机上那个 TCP 端口的字节通道，`usbmuxd` 只负责在套接字和 USB 之间搬运字节，不解析内容。一次请求只接通一个 TCP 端口，要连接手机上的另一个 TCP 端口，需要再打开一个本地套接字并重新请求。在手机上监听的进程看来，就是有客户端连上了自己的 TCP 端口。

例如，真机上的 Driver 在回环地址 `127.0.0.1:8102` 监听，Mac 可以通过 usbmux 连接手机的 8102 端口并发送点击请求。模拟器运行在 Mac 上，CLI 可以直接连接本机端口。

Lockdown 是电脑与 iPhone 上的后台进程 `lockdownd` 之间的设备管理协议。配对时，用户确认信任关系，电脑保存配对记录。之后电脑可以用已有记录发起 `StartSession`，再通过 `StartService` 请求开启指定的设备服务。服务可用时，手机返回端口，电脑通过 usbmux 另建连接访问该服务。

`lockdownd` 固定监听手机的 TCP 端口 62078，这是唯一事先已知的入口。其他设备服务的 TCP 端口不固定，都要先向 `lockdownd` 询问。

例如，安装应用时可以请求 `com.apple.mobile.installation_proxy`，再把安装请求发给安装服务。Lockdown 消息可用[属性列表](<../network-and-storage/消息分帧与序列化格式.md#plist-的-xml-与二进制表示>)表示。服务名决定要连接哪项系统能力，应用标识则用来指定具体应用。

CoreDevice 是苹果的设备管理技术。以 iOS 17.4 及以上的一种 USB 连接方式为例，电脑通过 Lockdown 开启 `CoreDeviceProxy` 服务，再用 usbmux 连接返回的端口。两端在这条连接里传输完整的 IPv6 数据包，形成一条网络隧道。USB 负责传输字节，两端按网络协议处理数据包，即使没有 Wi-Fi 或互联网也能通信。

隧道建立后，远程服务发现机制（RSD）提供服务名和端口的对应关系。假设隧道内手机地址为 `fd00::2`，某服务的端口为 `12345`，客户端就通过隧道连接 `[fd00::2]:12345`。直接把 12345 交给 usbmux 无法指定隧道内的 IPv6 地址。具体入口取决于系统版本和服务提供的接口，部分服务同时提供两种入口。地址写法见[IPv6 地址与端口](<../network-and-storage/本机网络路径.md#ipv6-地址与端口>)。

### 隧道内的连接与分层

隧道建立在一条普通连接上。电脑经 usbmux 连到 `CoreDeviceProxy` 的 TCP 端口并建立 TLS 会话，再做一次握手：电脑说明要建立隧道，手机回复双方在隧道内使用的 IPv6 地址，以及服务目录所在的 TCP 端口。握手之后，这条连接上只传输一个接一个的完整 IPv6 数据包。接收方先读 40 字节的 IPv6 头，从头部取出载荷长度，再读出载荷，得到一个完整的数据包。

手机上的 `CoreDeviceProxy` 把收到的 IPv6 数据包交给手机内核的网络协议栈，内核按包头中的目的地址和目的 TCP 端口投递给监听的服务。开发者服务只监听隧道内的那个 IPv6 地址，所以只能经隧道访问。服务本身不在隧道连接的另一端，隧道连接的另一端是 `CoreDeviceProxy`。回包时，手机内核把收到的数据包的源地址作为目的地址，数据包经 `CoreDeviceProxy` 写回同一条连接。隧道内可以同时存在多条 TCP 连接，靠包头中的地址和 TCP 端口区分。

各层的嵌套关系，从外到内：

```text
USB
└─ usbmux 转接的连接（电脑的本地套接字 ↔ 手机上 CoreDeviceProxy 的 TCP 端口）
   └─ TLS 记录
      └─ IPv6 数据包
         └─ TCP 段（隧道内的 TCP 连接）
            └─ 业务协议的消息（RemoteXPC 或 DTX）
```

这里有两层 TCP。外层是 usbmux 转接出来的连接，由 `usbmuxd` 和手机系统处理，电脑上的程序只拿到一个可读写的文件描述符。内层是 IPv6 数据包中的 TCP 段，目的地是各个开发者服务的 TCP 端口。TLS 位于 IPv6 数据包的外面，保护的是整条隧道。

| 连接 | 通向手机的哪个 TCP 端口 | 电脑上的程序读写的内容 | TCP 由谁处理 |
| --- | --- | --- | --- |
| usbmux 端口转发 | Driver 等进程监听的端口 | 应用层字节 | `usbmuxd` 和手机系统 |
| 隧道本身 | `CoreDeviceProxy` 的端口 | TLS 加密后的 IPv6 数据包 | `usbmuxd` 和手机系统 |
| 隧道内的连接 | 开发者服务的端口 | 自己构造的 IPv6 数据包 | 电脑一侧要自己解决 |

隧道只提供收发 IP 数据包的能力。隧道内的 IPv6 地址不属于电脑的任何一块网卡，电脑内核无法把数据包送到这个地址，所以电脑一侧要么创建虚拟网卡让内核处理 TCP，要么由程序自己实现 TCP，两种做法见[内核协议栈与用户态协议栈](<../network-and-storage/本机网络路径.md#内核协议栈与用户态协议栈>)。手机一侧的 TCP 由手机内核正常处理，开发者服务使用的是普通的 TCP 套接字。

### XCTest 真机会话与 DTX

测试运行器（Runner）是承载 UI 测试代码的程序。真机执行 UI 测试时，应用管理服务负责启动运行器进程，iPhone 上的测试管理进程 `testmanagerd` 负责协调测试会话和授权。

远程过程调用（RPC）允许一个进程把方法名和参数发送给另一个进程，请对方执行方法并返回结果。DTX 是苹果开发工具使用的一种二进制 RPC 协议。Mac 可以通过同一条 CoreDevice 隧道连接不同服务。应用管理服务使用另一种跨设备通信协议 RemoteXPC，测试管理服务的远程接口使用 DTX。

以运行器已安装的真机为例，Mac 先通过 DTX 建立测试会话，再把运行器的应用标识交给应用管理服务。假设启动后返回的进程编号为 4321，Mac 就通过 DTX 请求 `testmanagerd` 为进程 4321 授权。授权成功、测试配置就绪后，Mac 请求执行测试计划，运行器才开始执行测试方法。

测试方法启动 Driver 的监听服务后，后续点击请求可以走独立的 USB 端口转发连接。控制测试会话和传递界面操作命令可以同时使用同一根 USB 线。

### 无障碍快照与截图

无障碍信息是 App 向系统暴露的界面元素名称、类型、状态和操作语义。自动化工具可以读取某一时刻的元素快照，用这些信息定位控件。

工具命令 `dom` 返回的结果通常是根据无障碍快照组织的元素树。这棵元素树与网页 DOM 无关，也只包含 `UIView` 层级中暴露为无障碍元素的部分。装饰视图可能不暴露为独立元素，多个子视图也可能合并为一个无障碍元素。自绘界面缺少元素信息时，可以用截图和坐标补充操作，但需要考虑屏幕尺寸与布局变化。

快照是一棵树，树根是代表整个 App 的 `Application` 节点，下面是窗口，再往下是导航栏、列表和按钮等元素。每个节点的 `frame` 使用屏幕坐标，原点在屏幕左上角，对应 UIKit 的 `accessibilityFrame`。`UIView.frame` 则相对父视图。例如列表在屏幕上从 y=100 开始，第一行距列表顶部 44 点：这一行的 `UIView.frame.origin.y` 是 44，快照中对应节点的 `frame.origin.y` 是 144。节点区域已经是屏幕坐标，可以直接取中心点作为点击位置。`Application` 节点的区域是 App 的显示范围，iPhone 上 App 全屏显示时等于屏幕范围，iPad 分屏时只是屏幕的一部分。

元素快照和截图都只反映获取时的界面状态。列表刷新、弹窗出现或页面切换后，应重新查询，避免使用过期元素信息和坐标。AI 怎样把操作结果转成验收证据，见 [AI 辅助验收](<../ai/AI 辅助开发的检查与验证.md#ai-辅助验收>)。

### 界面静止等待与元素位置稳定

界面静止指被测 App 没有正在进行的动画，主线程也处于空闲状态，空闲的含义见[主线程 RunLoop 的事件来源](<../ios/RunLoop、Timer 与 CADisplayLink.md#主线程-runloop-的事件来源>)。`XCUIElement.tap()` 在操作前先等待界面静止；自己按坐标合成输入事件的工具，也要在计算坐标前等待。

等待静止要设置上限。页面上有无限循环的动画时，App 一直不进入静止状态，没有上限的等待会耗尽整条命令的时间。

静止之后取到的坐标仍可能过期，原因有两个：

- 静止只描述检查那一刻的状态。App 可以在之后才修改布局，例如延后执行的代码把列表滚动到上次的位置，或代码不带动画地直接设置滚动位置。
- 无障碍信息与界面由系统分别更新，界面变化后，无障碍快照中的元素区域可能还是旧值。

按元素名称点击的工具可以在静止之后再确认一次元素位置：每隔一小段时间取一次快照，比较目标元素的区域，连续多次一致才认为位置稳定；超过时限仍不稳定就返回错误，不发出点击。

例如每 50 毫秒取一次快照，要求连续 3 次一致。第一次取到目标元素在 y=300；第二次列表完成了滚动，取到 y=520，与上一次不一致，重新计数；之后连续 3 次都是 y=520，工具点击 y=520 处的位置。只取第一次快照就点击时，点击会落在 y=300 处的另一个元素上。

### 被遮挡的元素与按坐标点击

快照中的元素不一定能被点到。XCTest 给出的可见性反映元素是否在屏幕范围内、是否被父容器裁掉，不反映元素是否被别的视图盖住。App 自己绘制的半透明弹层、悬浮按钮、底部标签栏和键盘盖住下层元素时，下层元素仍然留在快照中，区域也在屏幕内。

按坐标合成的触摸由系统做[命中测试](<../ios/UIKit 触摸事件、手势与键盘输入.md>)，交给落点处最上层的视图。工具按名称找到被盖住的元素、取区域中心点击时，触摸实际落在上层视图上，而提交本身没有出错，工具会报告点击成功。例如表单下半部分被键盘盖住，点击其中一行，实际按下的是键盘上的某个键，输入框里多出一个字符。

系统的全屏模态页面是例外：模态页面显示时，快照不再包含下层页面的内容，按名称查找下层元素会直接失败。

判断元素是否被遮挡有三种做法：

| 做法 | 依据 | 限制 |
| --- | --- | --- |
| `XCUIElement.isHittable` | XCTest 判断元素能否在自己的位置上被点到 | 要对存活的元素再查询一次，较慢；在部分自定义容器上不准确 |
| App 进程内的 `hitTest` | UIKit 返回某个点实际由哪个视图接收触摸 | 只能在 App 进程内调用；UI 测试进程与 App 不在同一个进程，拿不到视图层级 |
| 根据快照中的节点顺序推断 | 无障碍元素默认按子视图顺序提供，排在后面的节点通常绘制在上层 | 只是经验规律：系统导航栏排在滚动内容之前，却显示在内容之上；App 也可以自己指定无障碍元素的顺序 |

节点顺序只对系统返回的原始顺序有意义，工具整理快照时如果调整过顺序，这条规律就不能用。无论采用哪种做法，点击之后都要重新读取界面，确认预期的变化确实发生。

### 合成触摸事件

合成触摸事件是测试进程自己描述一次触摸的坐标和时间，再交给系统注入。被测 App 收到的合成触摸与真实手指的触摸走同一条处理路径。XCTest 内部用两个私有类描述一次触摸：

| 私有类 | 表示什么 |
| --- | --- |
| `XCPointerEventPath` | 一根手指的轨迹：在哪个坐标按下、什么时候移动、什么时候抬起 |
| `XCSynthesizedEventRecord` | 一次完整的手势，装着一条或多条手指轨迹，并记录屏幕方向和目标显示屏 |

一次点击的执行顺序：

1. 创建 `XCSynthesizedEventRecord`，传入手势名称和当前屏幕方向。
2. 用 `initForTouchAtPoint:offset:` 创建 `XCPointerEventPath`，表示在第 0 秒于某个坐标按下；再调用 `liftUpAtOffset:`，例如传入 0.08，表示 0.08 秒后抬起。长按只是把抬起时间改长。
3. 调用 `addPointerEventPath:`，把手指轨迹装进手势记录。双指缩放等多指手势，就是一条记录中装多条轨迹。
4. 从 `XCUIDevice` 取得事件合成器，调用 `synthesizeEvent:completion:` 提交手势记录。XCTest 把记录发给 testmanagerd，testmanagerd 是设备上管理 XCTest 会话的系统进程，由 testmanagerd 向系统注入触摸。
5. 完成回调被调用后，调用方根据回调中的错误判断提交是否成功。

按坐标合成触摸与调用 `XCUIElement.tap()` 的区别：

- `tap()` 先查找元素、等待界面静止，再点击；按坐标合成触摸跳过这两步，查找和等待由调用方自己控制。
- 合成触摸可以指定按住时长、屏幕方向和目标显示屏。
- 合成触摸的完成回调给出明确的错误，调用方可以把失败返回给上层。

这两个类和相关方法都没有公开，调用方式见[调用私有接口](<../language/调用私有接口.md>)。

## 测试的创建与运行

### 创建和运行 XCTestCase

1. 在 Xcode 的 `File → New → Target` 中选择对应平台的 `Unit Testing Bundle`。已有单元测试 Target 时直接复用。测试是否需要关联宿主 App，按[宿主与运行环境](#宿主-app运行环境与构建范围)判断。
2. 用 `File → New → New File From Template → XCTest Unit Test` 创建文件。配置页 `Class` 填 `CommentTests`（不加 `.swift`），`Subclass of` 保持 `XCTestCase`，`Language` 选 Swift；类名填好后再点击 Next。
3. 保存时选择测试 Target。对已有文件，在 File Inspector 的 `Target Membership` 确认归属。文件是否参与测试构建由 `Target Membership` 决定，与所在文件夹的名称无关。
4. 让一个 Scheme 的 Test 操作包含这个测试 Target，或关联包含它的测试计划；具体关系见[Scheme 与测试计划](#scheme-与测试计划)。
5. 选择适用的运行目的地。macOS 测试可以选择 `My Mac`；iOS 测试选择适用的设备或模拟器。点击测试方法左侧菱形里的播放按钮运行单项；`Product → Test` 执行当前配置选中的测试。运行器会编译所需代码并执行测试，绿色／红色表示通过／失败，失败时查看对应断言信息。

被测代码若和测试文件一起编译进测试 Target，可以直接调用。若来自另外一个 Swift 模块，则导入实际模块名；访问其 internal 成员时，需要该模块启用 `Enable Testability`，并使用 `@testable import 模块名`。`@testable` 只开放 internal 成员，private 成员仍不可见；目标依赖和链接仍需单独配置。被测算法位于命令行可执行 Target 时，可以把算法源文件直接加入测试 Target，测试代码就无需导入那个可执行模块。

### Scheme 与测试计划

Scheme 是构建、运行、测试等操作的执行方案。Scheme 和 Target 是不同概念：Scheme 决定执行哪些操作、使用什么配置；Target 决定构建什么。两者的名称经常相同。

| Scheme 中的配置 | 作用或例子 |
|-|-|
| Build 中的 Target 列表及操作勾选 | 指定哪些 Target 参与 Run、Test、Archive 等操作 |
| 各操作的 Build Configuration | 例如 Test 使用 Debug，采用各 Target 对应的构建设置 |
| Run 的 Executable | 例如构建后启动 DemoApp.app |
| 调试器、启动参数和环境变量 | 是否连接调试器，以及向运行进程传入哪些值 |
| Test 中的测试目标或测试计划 | 决定测试操作要执行哪些测试 |

测试计划通常保存为 `.xctestplan`，集中选择测试 Target、测试类、方法，并保存一套或多套测试配置。其常见选项包括：

| 测试计划选项 | 用途 |
|-|-|
| 语言、地区 | 验证中文／英文等环境下的表现 |
| 启动参数、环境变量 | 向被测进程传值；自定义值需要相应代码读取和处理，不会自动模拟网络错误等行为 |
| 执行顺序、重复方式、超时 | 检查顺序依赖、偶发问题和超时 |
| 诊断检查 | 例如 Address Sanitizer、Thread Sanitizer、Main Thread Checker |
| 代码覆盖率 | 记录测试实际执行过的代码范围 |

例如同一套界面测试可在“中文＋中国地区”和“英文＋美国地区”两套配置下分别执行。测试计划中的配置与 Debug／Release 构建配置是两回事；部分运行参数既可以写在测试计划中，也可以写在 Scheme 中。测试计划是可选的，Scheme 也可以直接列出测试 Target。

### 宿主 App、运行环境与构建范围

**宿主 App** 是承载单元测试运行的 App。使用宿主的 XCTest 单元测试，会先准备并启动宿主 App，再将测试包加载到它的进程里，由 XCTest 执行测试；这个过程中开发者同样不用在 App 入口创建测试类。无宿主的测试配置由系统测试运行器承载，例如独立的 macOS 算法测试。以上进程关系只适用于单元测试；UI 测试的代码运行在独立的测试运行程序中，与被测 App 分属不同进程。

**运行环境** 是代码执行时已经具备的系统能力、服务和状态。例如“加载当前用户评论”可能依赖登录用户 ID、配置好的网络服务、已打开的缓存数据库。App 启动可能初始化其中一些服务，测试也可以自行初始化或注入模拟对象；是否需要宿主，取决于真实依赖和平台／测试工具支持。

`twoSum([2, 7, 11, 15], 9)` 只依赖输入值；前面的评论查找示例也使用测试自己构造的数组。因此这两个例子都不需要宿主 App。**宿主 App 只承载测试运行，测试数据从哪里来由测试代码决定，**可以是构造值、文件、Mock 或真实接口。

点击某个测试方法的菱形，只限定执行哪项测试。构建阶段仍要编译测试 Target、所需依赖，以及 Scheme 中为 Test 启用的其他目标，编译范围比被点击的函数大得多。
