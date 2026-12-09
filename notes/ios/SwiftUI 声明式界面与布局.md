# SwiftUI 声明式界面与布局

[返回笔记目录](../README.md)

本文说明 SwiftUI 与 UIKit 的区别：命令式与声明式两种写法、状态变化后界面如何刷新，以及 SwiftUI 用容器和修饰符完成布局的方式。

## 本文目录

- [命令式与声明式](#命令式与声明式)
- [状态变化后界面如何刷新](#状态变化后界面如何刷新)
- [UIKit 与 SwiftUI 的对比](#uikit-与-swiftui-的对比)
- [容器与修饰符](#容器与修饰符)
- [布局过程：建议尺寸、实际尺寸与放置](#布局过程建议尺寸实际尺寸与放置)
- [常见布局需求的写法](#常见布局需求的写法)

## 命令式与声明式

UIKit 和 SwiftUI 都是苹果提供的界面框架。两者的主要区别是谁负责让界面和数据保持一致。

- 命令式：代码写明修改界面的每一步。UIKit 属于命令式，数据改变后，开发者自己调用方法修改每一处界面。
- 声明式：代码描述“某个状态下界面应该是什么样”。SwiftUI 属于声明式，数据改变后，框架按描述重新生成界面。

同一个计数器的两种写法：

```swift
// UIKit：点击后先改数据，再手动改 label
class CounterViewController: UIViewController {
    var count = 0
    let label = UILabel()

    @objc func tap() {
        count += 1
        label.text = "\(count)"
    }
}
```

```swift
// SwiftUI：点击后只改数据
struct CounterView: View {
    @State var count = 0

    var body: some View {
        Button("\(count)") { count += 1 }
    }
}
```

两段代码运行后的效果相同：点击按钮，数字加 1。区别在点击回调中执行的代码：

- UIKit 的 `tap()` 执行两行：`count += 1` 修改数据，`label.text = "\(count)"` 修改界面。删掉第二行后，`count` 变成 1，屏幕仍显示 0。
- SwiftUI 的点击回调只执行 `count += 1`。`Button("\(count)")` 写在 `body` 中，表示“按钮文字等于当前 `count` 的值”，是一条界面规则，没有修改界面的代码。

## 状态变化后界面如何刷新

`@State` 是 SwiftUI 提供的属性包装器，标记由视图自己管理的状态。SwiftUI 监视 `@State` 标记的值；值改变后，SwiftUI 重新调用使用这个值的视图的 `body`。

点击一次 `CounterView` 的按钮，执行顺序如下：

```text
1. SwiftUI 调用 body，得到“文字为 0 的按钮”，显示到屏幕
2. 用户点击，点击回调执行 count += 1，count 变为 1
3. @State 记录到 count 改变，通知 SwiftUI
4. SwiftUI 重新调用 body，得到“文字为 1 的按钮”
5. SwiftUI 对比两次结果，只更新发生变化的文字
```

第 3～5 步由 SwiftUI 完成。

多处界面依赖同一个数据时，两种写法的差别更明显。下面的页面有三处依赖 `count`：数字、提示文字和按钮颜色。

```swift
// UIKit：每个修改 count 的方法都要同步三处界面
@objc func increase() {
    count += 1
    numberLabel.text = "\(count)"
    tipLabel.text = "已点击 \(count) 次"
    button.backgroundColor = count > 10 ? .red : .blue
}

@objc func reset() {
    count = 0
    numberLabel.text = "0"
    tipLabel.text = "已点击 0 次"
    // 漏写按钮颜色：count 已为 0，按钮仍是红色
}
```

```swift
// SwiftUI：界面规则只写一次，修改数据的地方只改数据
var body: some View {
    VStack {
        Text("\(count)")
        Text("已点击 \(count) 次")
        Button("+1") { count += 1 }
            .background(count > 10 ? .red : .blue)
        Button("重置") { count = 0 }
    }
}
```

SwiftUI 写法中，修改数据的代码不接触界面，所以不会出现漏改某一处界面的问题。

## UIKit 与 SwiftUI 的对比

| | UIKit | SwiftUI |
| --- | --- | --- |
| 写法 | 命令式 | 声明式 |
| 界面的基本单位 | `UIView`、`UIViewController`，是类，对象长期存在 | `View`，通常是结构体，只是一份界面描述，可以被反复重新创建 |
| 数据与界面同步 | 开发者手动修改界面 | 状态变化后框架重新计算 `body` 并更新界面 |
| 布局方式 | `frame` 或 Auto Layout 约束 | 容器嵌套与修饰符，见下文[容器与修饰符](#容器与修饰符) |
| 最低系统版本 | iOS 2 | iOS 13 |

两者可以混用：`UIHostingController` 把 SwiftUI 视图放进 UIKit 页面，`UIViewRepresentable` 把 UIKit 视图放进 SwiftUI。UIKit 的布局与列表见[UIKit 布局、列表与 MVVM](<UIKit 布局、列表与 MVVM.md>)。

Android 有同样的两套写法：传统 View 体系属于命令式，例如调用 `textView.setText()` 修改文字；Jetpack Compose 属于声明式，见[Android View、ViewGroup 与 XML 布局](<../android/Android View、ViewGroup 与 XML 布局.md>)。

## 容器与修饰符

SwiftUI 没有约束。SwiftUI 用容器决定子视图的排列方式，用修饰符设置间距、尺寸和对齐。

| 容器 | 排列方式 | UIKit 中相近的写法 |
| --- | --- | --- |
| `VStack` | 子视图从上到下排列 | 竖向 `UIStackView` |
| `HStack` | 子视图从左到右排列 | 横向 `UIStackView` |
| `ZStack` | 子视图叠放，后写的在上层 | 多个子视图加到同一父视图并重叠 |

`VStack(alignment: .leading, spacing: 8)` 让子视图左对齐，子视图之间间隔 8pt。

修饰符是写在视图后面、以 `.` 开头的方法。每个修饰符返回一个新视图，新视图在原视图外面包一层，加上一项设置。

| 修饰符或视图 | 作用 | 示例 |
| --- | --- | --- |
| `.padding()` | 在视图四周加内边距 | `.padding(16)`：四周各留 16pt |
| `.frame()` | 指定外层框的宽高 | `.frame(width: 100, height: 44)` |
| `.frame(maxWidth: .infinity)` | 外层框宽度撑满父视图 | 相当于左右边缘贴住父视图 |
| `Spacer()` | 尽量占满剩余空间的空白视图，把其他视图推开 | 见下文示例 |
| `.overlay()` | 在视图上叠放另一个视图 | 图片右上角的角标 |
| `.offset()` | 绘制时平移视图，不影响其他视图的位置 | `.offset(x: 10)` |

修饰符从内向外逐层包裹，所以顺序不同，结果不同：

```swift
Text("A").padding(10).background(.red)   // 先加边距再设背景：红色区域包含边距
Text("A").background(.red).padding(10)   // 先设背景再加边距：只有文字区域是红色
```

## 布局过程：建议尺寸、实际尺寸与放置

SwiftUI 的布局分三步：

```text
1. 父视图给子视图一个建议尺寸，例如“可用空间 390 × 100”
2. 子视图根据建议尺寸决定自己的实际尺寸，例如文字只需要 60 × 20
3. 父视图按对齐方式把子视图放在自己内部，默认居中
```

以 `Text("Tom").frame(width: 200)` 为例：

```text
frame 建议 Text 使用 200 的宽度
→ Text 只需要 30 的宽度，实际尺寸为 30
→ frame 自身宽度仍为 200，把 30 宽的 Text 放在中间
```

所以 `.frame()` 设置的是外层框的尺寸，文字本身仍是 30 宽。要让文字在 200 宽的框中靠左，写 `.frame(width: 200, alignment: .leading)`。

`GeometryReader` 是读取父视图建议尺寸的容器，用于按比例计算子视图尺寸，作用接近 Auto Layout 约束中的 `multiplier`：

```swift
GeometryReader { proxy in
    Rectangle().frame(width: proxy.size.width * 0.5)   // 宽度为父视图建议宽度的一半
}
```

## 常见布局需求的写法

**头像在左，名字紧挨头像，按钮贴在最右侧：**

```swift
HStack(spacing: 12) {
    Image("avatar").frame(width: 40, height: 40)
    Text("Tom")
    Spacer()                     // 占满中间的剩余宽度，把按钮推到最右
    Button("关注") { }
}
.padding(.horizontal, 16)        // 整行左右各留 16pt
```

用 Auto Layout 实现同样效果，需要头像左边距、名字与头像的间距、按钮右边距和三者垂直居中等多条约束。

**视图在父视图中居中：** 不需要额外代码。SwiftUI 默认把子视图放在父视图中间。

**图片右上角放角标：**

```swift
Image("photo")
    .overlay(alignment: .topTrailing) {    // 在图片上叠一层，对齐到右上角
        Text("NEW").padding(4).background(.red)
    }
```
