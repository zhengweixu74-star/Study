# KVC 与 KVO

[返回笔记目录](../README.md)

本文说明 KVC 按键读写属性的规则、查找顺序与返回值装箱、KVO 的注册与属性要求、自动 KVO 的动态子类机制、通知选项与手动通知，以及 dynamic 对 KVO 访问路径的影响。

## 本文目录

- [KVC 按键访问属性](#kvc-按键访问属性)
- [KVC 的查找顺序、装箱与类型检查](#kvc-的查找顺序装箱与类型检查)
- [KVO 观察关系与属性访问](#kvo-观察关系与属性访问)
- [自动 KVO 的动态子类机制](#自动-kvo-的动态子类机制)
- [KVO 通知选项与自动通知](#kvo-通知选项与自动通知)
- [dynamic 对 KVO 访问路径的影响](#dynamic-对-kvo-访问路径的影响)

## KVC 按键访问属性

KVC（Key-Value Coding，键值编码）是通过字符串键在运行时读取或设置对象属性的机制。`NSObject` 提供 `value(forKey:)` 和 `setValue(_:forKey:)` 的默认实现。自定义的 Swift 属性要支持 KVC，必须暴露给 Objective-C，通常显式标记 `@objc`，并且属性类型能用 OC 表示。只使用 KVC 不需要 `dynamic`；KVO 的要求见下文。

```swift
import Foundation

class Person: NSObject {
    @objc var name: String = ""
    @objc var age: Int = 0
}

let person = Person()
person.setValue("小明", forKey: "name")
let name = person.value(forKey: "name") as? String
```

`setValue(_:forKey:)` 收到 `"name"` 后，按命名规则查找 setter，这里找到的是 `setName:`。`value(forKey:)` 按规则查找 getter，结果以 `Any?` 返回，调用方需要转换类型。找不到访问方法时，如果类允许直接访问实例变量，还会查找名称对应的实例变量。键完全找不到时，KVC 抛出“未定义键”异常，而不是返回 `nil`；给 Int 这类不能为空的属性设置 `nil`，也会抛出异常。

`key` 是单个属性名，`keyPath` 是用点连接的属性路径，例如 `"address.city"`，`value(forKeyPath:)` 沿路径逐级读取。`#keyPath(Person.name)` 在编译时检查属性存在并生成字符串 `"name"`，手写字符串没有这项检查。Swift 原生的 `\Person.name` 是另一种东西：它是带根类型和值类型的 [KeyPath](<Swift 集合、KeyPath 与写时复制.md#mapkeypathsequencecollection-与-set>) 值，不是字符串，也可以用于 struct。

KVC 负责按键读写属性；KVO 负责在属性变化时调用已注册的观察回调。Swift 中使用 KVO，被观察的属性需要标记 `@objc dynamic`。

## KVC 的查找顺序、装箱与类型检查

`valueForKey:` 收到键 `"frame"` 后按以下顺序查找，这里省略了针对集合属性的访问方法：

1. 查找名为 `getFrame`、`frame`、`isFrame`、`_frame` 的访问方法，找到就调用。
2. 没有访问方法，且类的 `accessInstanceVariablesDirectly` 返回 `YES`（默认值）时，查找名为 `_frame`、`_isFrame`、`frame`、`isFrame` 的实例变量，找到就直接读取。
3. 都没有找到时，调用 `valueForUndefinedKey:`，默认实现抛出 `NSUnknownKeyException`。

查找只看运行时中实际存在的方法和实例变量，不看头文件有没有声明，所以 KVC 也能读到未公开的属性，见[调用私有接口](<调用私有接口.md#kvc按名字读取未公开的属性>)。

`valueForKey:` 的返回类型是 `id`，只能返回对象。属性本身不是对象时，KVC 把值包装成对象再返回，这个过程叫装箱：

| 属性类型 | 返回的对象 | 取回原值 |
| --- | --- | --- |
| `BOOL`、`NSInteger`、`double` 等数值 | `NSNumber` | `boolValue`、`integerValue`、`doubleValue` |
| `CGRect`、`CGPoint`、`CGSize` 等结构体 | `NSValue` | `CGRectValue`、`CGPointValue`、`CGSizeValue` |
| 对象 | 对象本身 | 不需要转换 |

```objc
NSValue *value = [element valueForKey:@"frame"];
if ([value isKindOfClass:[NSValue class]]) {
    CGRect frame = value.CGRectValue;
}
```

`id` 可以赋给任何对象指针类型，编译器不检查，运行时赋值这一步也不检查。返回的对象不是 `NSValue` 时，第一行照常执行，要到调用 `CGRectValue` 时才因为对象没有这个方法而抛出 unrecognized selector 异常。所以按字符串读取来源不确定的属性时，先用 `isKindOfClass:` 确认类型，再取值。

## KVO 观察关系与属性访问

```swift
import Foundation

class Person: NSObject {
    @objc dynamic var age: Int = 18
}

let person = Person()
let observation = person.observe(\.age) { _, _ in
    print("收到了 age 的变化通知")
}

person.age = 20
observation.invalidate()
```

- Person 继承 NSObject，NSObject 提供 KVO 所需的实现。
- @objc 把 age 的 getter／setter 暴露给 OC；dynamic 让 Swift 代码对 age 的读写也走 OC 消息派发，KVO 才能拦截。OC 消息派发是 Objective-C Runtime 在运行时按 selector（方法名标识）查找并调用方法实现的过程，见[Objective-C 互操作、Selector 与 IMP](<Swift、Objective-C 运行时与方法派发.md#objective-c-互操作selector-与-imp>)。
- observe 为 person 这一个实例的 age 注册观察。
- `person.age = 20` 调用 setter 修改属性值，KVO 在 setter 中调用观察闭包。
- observe 返回的 observation 必须在观察期间保持存活，页面中通常保存为属性；调用 invalidate 停止观察。

只写 @objc dynamic 不会注册观察，也不会产生回调；必须调用 observe。这里讲的是 Foundation 的 KVO，不是 Swift 的 Observation 框架。

## 自动 KVO 的动态子类机制

isa 是对象中指向所属类的指针，OC 消息查找从 isa 指向的类开始，见[isa 与类型元数据指针](<Swift、Objective-C 运行时与方法派发.md#isa-与类型元数据指针>)。

注册观察时，KVO 在运行时创建（或复用）Person 的一个子类，在子类中重写被观察属性的 setter，再把被观察对象的 isa 改为指向这个子类，于是消息查找从子类开始。下面的 KVO_Person 只是示意名称，实际类名由系统决定。

```text
未注册观察：
person → isa → Person → 原 setter

注册观察后：
person → isa → KVO_Person → 带通知逻辑的 setter → Person 原 setter
```

对象还是原来那个 person，没有被复制；变量在 Swift 中的声明类型也仍是 Person。变化的只是 isa，也就是方法查找的起点。只有注册了观察的对象的 isa 会改变，其他 Person 实例不受影响。

系统会复用已经创建的动态子类，不会每次 observe 都新建一个类。注销观察后 isa 何时恢复，属于系统内部实现，代码不能依赖。

## KVO 通知选项与自动通知

对前文的 Person.age 调用 observe 注册观察后，KVO 在属性变化时调用注册时传入的闭包，并传入被观察对象和变化信息。这里说的“通知”就是这次闭包调用，与 NotificationCenter 无关。

属性赋值时，先进入 KVO 子类重写的 setter，再由这个 setter 调用 Person 原来的 setter。下面以 age 从 18 改成 19、未指定 .prior 为例，展示调用层级。这只是效果示意，不是系统源码，开发者也不需要自己写 KVO 子类。

```text
person.age = 19
    ↓
进入 KVO 子类重写的 age setter
    ├─ willChangeValue(forKey: "age")
    │      告诉 KVO 即将修改，此时 age = 18
    ├─ 调用 Person 原来的 age setter
    │      将 age 写成 19，原 setter 返回
    ├─ didChangeValue(forKey: "age")
    │      KVO 触发修改后的通知
    │      调用观察闭包，闭包返回
    └─ KVO setter 返回
    ↓
继续执行赋值之后的代码
```

willChangeValue 和 didChangeValue 分别报告修改开始和结束，它们不是观察闭包；虽然分前后两步，默认只在 didChangeValue 中调用一次闭包。观察闭包在执行赋值的线程上同步调用：赋值语句要等闭包返回后才继续，闭包也不会被切到主线程执行。

options 是注册观察时传入的选项集合。下面沿用前文的 Person 定义；observation 需要在观察期间保留。

```swift
let person = Person() // age 初始为 18
let observation = person.observe(
    \.age,
    options: [.old, .new]
) { person, change in
    print("当前值：", person.age)
    print("旧值：", change.oldValue as Any)
    print("新值：", change.newValue as Any)
}

person.age = 19
// 闭包调用一次：当前值 19、旧值 Optional(18)、新值 Optional(19)
observation.invalidate()
```

| 选项 | 注册时 | 一次 18 → 19 修改中的闭包调用 |
| --- | --- | --- |
| [] | 不调用 | 修改后一次；不要求 change 提供旧值和新值 |
| [.old, .new] | 不调用 | 修改后一次；oldValue 为 18，newValue 为 19 |
| [.prior, .old, .new] | 不调用 | 修改前一次、修改后一次 |
| [.initial, .new] | 立即调用一次，newValue 为当前值 18 | 修改后一次，newValue 为 19 |

.old 和 .new 只决定 change 中是否包含旧值和新值，不改变通知次数。不请求这两个值时，change 中没有旧值和新值，但仍可以通过闭包参数 person 读取当前的 age。

.prior 让 KVO 在修改前多通知一次。修改前那次通知中，change.isPrior 为 true，person.age 仍是 18；修改后那次通知中，isPrior 为 false，person.age 是 19。修改前的通知没有 newValue，指定了 .old 时有旧值。

.initial 让 KVO 在 observe 返回前立即调用一次闭包，这时属性还没有被修改。这次初始通知没有 oldValue；要通过 newValue 拿到当前值，还要指定 .new。.initial 与 .prior 可以一起使用：注册时通知一次，之后每次修改前后各通知一次。以上次数都以一次普通赋值为前提。

自动通知是指系统在 setter 中自动发送修改前后的通知，前文的 @objc dynamic 属性直接赋值即可触发。

手动通知是指属性的实现者自己在修改前调用 willChangeValue(forKey:)、修改后调用 didChangeValue(forKey:)。改为手动通知时，要重写 automaticallyNotifiesObservers(forKey:)，对这个属性返回 false，其他属性交给父类实现决定。如果自动通知仍开着，又手动发送同一组通知，观察者会收到重复的通知。

## dynamic 对 KVO 访问路径的影响

**有 @objc dynamic，但这个对象还没有注册任何 KVO 观察：** 赋值仍走 OC 消息派发。isa 指向原类 Person，查找 setAge: 找到的是原 setter，所以只修改值，不发通知。dynamic 只决定“通过消息查找实现”，查到哪个实现由 isa 决定。本例的原 setter 由编译器生成；如果自己写了 setter，执行的就是自己写的逻辑。

**去掉 dynamic、只保留 @objc：** Swift 代码对 age 的赋值不再走 OC 消息派发，可能通过 Swift 虚方法表调用，也可能直接调用或内联。属性照常读写，只是不经过 OC 的方法查找。

```text
有 @objc dynamic 且注册观察：
Swift 赋值 → OC 消息派发 → KVO setter → 原 setter + 通知

只有 @objc 的一种可能路径：
Swift 赋值 → 直接调用／Swift 虚方法表 → 原 Swift setter
```

第二条路径不经过 KVO 子类的 setter，所以会出现“值改变了，观察者却没收到通知”。不过，OC 代码调用 setAge: 时，即使属性没有 dynamic，这次调用也走 OC 消息派发，仍会经过 KVO 子类。

还要注意：age 没有被观察，不代表对象的 isa 还指向原类。同一个对象的其他属性被观察后，对象的 isa 已经指向 KVO 子类。
