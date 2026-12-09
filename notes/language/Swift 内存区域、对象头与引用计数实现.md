# Swift 内存区域、对象头与引用计数实现

[返回笔记目录](../README.md)

本文说明 Swift 程序运行时的内存区域，堆上类实例的对象头和引用计数字段，weak 引用依赖的 side table，手动申请内存的四个步骤，以及协议类型变量使用的存在容器。ARC 何时增减计数、weak 与 unowned 的使用条件见 [Swift 内存管理、值语义与对象引用](<Swift 内存管理、值语义与对象引用.md>)。

## 本文目录

- [进程的内存区域](#进程的内存区域)
  - [栈与栈帧](#栈与栈帧)
  - [堆与堆内存块](#堆与堆内存块)
- [类实例的对象头与引用计数字段](#类实例的对象头与引用计数字段)
- [side table 与 weak 引用的读写过程](#side-table-与-weak-引用的读写过程)
- [手动申请内存：allocate、initialize、deinitialize 与 deallocate](#手动申请内存allocateinitializedeinitialize-与-deallocate)
- [存在容器：协议类型变量的存储](#存在容器协议类型变量的存储)

## 进程的内存区域

字长是 CPU 一次处理的数据宽度，64 位 iOS 设备上 1 个字长等于 8 字节。指针和对象引用都占 1 个字长。

| 区域 | 保存的内容 | 生命周期 |
| --- | --- | --- |
| 代码段 | 编译后的机器码，例如函数和方法的实现 | 程序映像加载后一直存在 |
| 数据段与 BSS 段 | 全局变量和 static 变量；数据段保存有初始值的变量，BSS 段保存初始值为零的变量 | 程序运行期间一直存在 |
| 堆 | 运行时按需申请的内存块，例如类实例 | 由引用计数或手动释放决定 |
| 栈 | 函数调用时的局部变量、参数和返回地址 | 函数返回时自动回收 |
| 寄存器 | CPU 内部的少量存储单元，保存正在参与计算的值 | 随指令执行不断被覆盖 |

方法的机器码在代码段中只有一份，不占用实例内存。类型元数据、虚方法表和协议见证表也是每个类型一份，见 [实例布局、静态存储与类型元数据](<Swift、Objective-C 运行时与方法派发.md#实例布局静态存储与类型元数据>)。

### 栈与栈帧

栈帧是一次函数调用在栈上占用的一段内存，保存这次调用的局部变量、参数和返回地址。栈指针 `sp` 是保存当前栈顶地址的寄存器。调用函数时，`sp` 移动让出新栈帧的空间；函数返回时，`sp` 移回原位，这个栈帧的内存就被回收，不需要引用计数。

每条线程有自己的栈，大小固定。iOS 主线程的栈默认是 1 MB，用 `Thread` 创建的子线程默认是 512 KB。递归层数过深时，栈帧超出栈空间，程序因栈溢出崩溃。

编译器能证明一个类实例不会离开当前函数时，会把实例直接放在栈帧里，这种优化称为栈提升。栈提升后的实例省掉了堆分配和引用计数操作。

### 堆与堆内存块

堆是进程中按需申请、按需释放的内存区域。Swift 创建类实例时调用 `swift_allocObject`，`swift_allocObject` 再调用 `malloc` 从堆上申请一块内存。

以下几类值保存在堆上，并由 Swift runtime 管理：

- 类实例。
- 被闭包捕获并会被修改的局部变量。编译器把这种变量放进一个堆上的 box，闭包和原函数都通过 box 访问同一个变量。
- 数组、字符串等集合的元素存储。数组变量本身只保存一个指向元素存储的引用，写时复制机制见 [数组值语义、写时复制与返回值](<Swift 集合、KeyPath 与写时复制.md#数组值语义写时复制与返回值>)。
- 存在容器放不下的大值，见下文 [存在容器](#存在容器协议类型变量的存储)。

由 Swift runtime 管理的堆内存块都带有对象头，对象头中有引用计数。引用计数按整块内存计：例如 `[Int]` 的元素存储是一块内存，只有一个引用计数，块中的每个 `Int` 没有自己的计数。

只有 class 实例可以被 `weak` 和 `unowned` 引用。box 和集合的元素存储虽然也有引用计数，但代码无法直接拿到指向它们的引用。

## 类实例的对象头与引用计数字段

纯 Swift 类实例在内存中的开头是 `HeapObject` 结构，也就是对象头：

```text
偏移 0：metadata 指针        8 字节，指向类型元数据
偏移 8：InlineRefCounts      8 字节，内联引用计数
偏移 16：存储属性……
```

`InlineRefCounts` 是一个 64 位整数，按位划分为几个字段：

| 字段 | 含义 |
| --- | --- |
| strong 额外计数 | 强引用数减 1。新建实例时字段值为 0，表示有 1 个强引用 |
| unowned 计数 | unowned 引用数加 1，初始值为 1。多出的 1 代表“对象还没有 deinit 完” |
| `IsDeiniting` | 实例是否已经开始执行 deinit |
| `UseSlowRC` | 字段中保存的不再是计数，而是 side table 的地址 |

引用计数的变化过程：

1. strong 计数归零时，runtime 设置 `IsDeiniting`，调用 deinit，销毁存储属性。
2. runtime 把 unowned 计数减 1，抵消初始值中多出的 1。
3. unowned 计数也归零时，runtime 调用 `free` 释放实例内存。还有 unowned 引用时，实例内存保留，只是对象已经 deinit。

通过 unowned 引用访问对象时，runtime 先检查 `IsDeiniting`；对象已经 deinit 时，程序直接崩溃。所以 unowned 引用访问已销毁的对象，结果是确定的崩溃，而不是读到垃圾数据。

继承 `NSObject` 的类实例由 Objective-C runtime 管理，引用计数保存在 isa 中，溢出时放进全局的 SideTable，规则与上面不同。

## side table 与 weak 引用的读写过程

side table 是 runtime 在堆上为某个对象单独创建的结构 `HeapObjectSideTableEntry`，里面保存对象的 strong、unowned、weak 三种计数，以及指回对象的指针。

runtime 在两种情况下创建 side table：

- 第一次有 weak 引用指向这个对象。
- 内联计数的位数不够用，发生溢出。

创建 side table 后，对象头中的 `InlineRefCounts` 改为保存 side table 的地址，并设置 `UseSlowRC`。之后的计数操作都通过 side table 完成。

weak 变量保存的是 side table 的地址，不是对象的地址。一条 weak 引用经历的过程：

```swift
var strongRef: Person? = Person()
weak var weakRef = strongRef      // 1. swift_weakInit
print(weakRef?.name as Any)        // 2. swift_weakLoadStrong
strongRef = nil                    // 3. strong 计数归零
print(weakRef as Any)              // 4. 再次读取，得到 nil
```

1. `swift_weakInit`：对象还没有 side table 时，runtime 新建一个，再用 CAS 把 side table 地址写进对象头。多个线程同时为同一个对象创建 side table 时，只有一个 CAS 成功，失败的线程丢弃自己创建的 side table，改用已经写入的那个。CAS 的定义见 [CAS 与 ABA 问题](<../ios/iOS 线程、GCD 与同步.md#cas-与-aba-问题>)。之后 weak 计数加 1，`weakRef` 保存 side table 的地址。
2. `swift_weakLoadStrong`：runtime 通过 side table 找到对象，用原子操作尝试把 strong 计数加 1。对象还没开始 deinit 时尝试成功，读取返回一个强引用，用完后释放。
3. `strongRef = nil` 让 strong 计数归零，对象执行 deinit 并释放实例内存。side table 仍然保留，因为还有 weak 计数。
4. 再次读取 `weakRef` 时，side table 显示对象已经 deinit，尝试加计数失败，读取返回 `nil`。

所以 weak 引用“自动变成 nil”发生在读取时：runtime 不会在对象释放时逐个修改 weak 变量，而是在每次读取时检查对象状态。weak 变量本身被销毁时调用 `swift_weakDestroy`，weak 计数减 1；weak 计数归零后，runtime 释放 side table。

## 手动申请内存：allocate、initialize、deinitialize 与 deallocate

`UnsafeMutablePointer<T>.allocate(capacity:)` 从堆上申请能放 `capacity` 个 `T` 值的内存。这块内存没有对象头，也没有引用计数，必须由代码自己按四个步骤管理：

```swift
let p = UnsafeMutablePointer<Person>.allocate(capacity: 2)   // 1. 申请 16 字节
p.initialize(to: Person(name: "A"))                           // 2. 在第 0 个位置写入值
(p + 1).initialize(to: Person(name: "B"))
p.deinitialize(count: 2)                                      // 3. 销毁 2 个值
p.deallocate()                                                // 4. 把内存还给分配器
```

| 步骤 | 做什么 | 结果 |
| --- | --- | --- |
| `allocate` | 申请内存 | 内存未初始化，不能读取 |
| `initialize` | 把值写进未初始化的内存 | 写入引用时，被引用对象的 strong 计数加 1 |
| `deinitialize` | 销毁内存中的值 | 值中的引用被 release；内存仍归代码所有，可以再次 initialize |
| `deallocate` | 把整块内存还给分配器 | 指针失效，之后不能再访问 |

只调用 `deallocate` 不调用 `deinitialize` 时，两个 `Person` 实例的 strong 计数不会减少，实例泄漏。

`Person` 是 class 时，`Person` 类型的值是一个对象引用，`MemoryLayout<Person>.size` 等于 8，所以 `allocate(capacity: 2)` 申请 16 字节，只保存两个引用；两个 `Person` 实例各自在别处的堆内存中。`Person` 是结构体时，`MemoryLayout<Person>.size` 等于结构体所有存储属性按对齐规则排列后的大小。例如只有一个 `Double` 属性的结构体占 8 字节，方法不占实例内存。

## 存在容器：协议类型变量的存储

存在容器是编译器为协议类型（`any Shape`）的变量生成的固定大小结构。协议类型的变量可以保存任意遵循协议的类型的值，这些值的大小各不相同，所以编译器用一个固定布局的容器保存它们：

```text
值缓冲区：3 个字长（24 字节）
metadata 指针：1 个字长，指向值的实际类型的元数据
协议见证表指针：1 个字长，每遵循一个协议多 1 个字长
```

只有一个协议约束时，存在容器共 5 个字长，即 40 字节。值的大小不超过 3 个字长时，值直接保存在值缓冲区中；超过 3 个字长时，runtime 在堆上申请一个 box 保存值，值缓冲区只保存 box 的地址。

```swift
protocol Shape { func area() -> Double }
struct Circle: Shape { var r: Double; func area() -> Double { r * r * 3.14 } }

let s: any Shape = Circle(r: 2)
```

`Circle` 只有一个 `Double`，占 1 个字长，直接放进 `s` 的值缓冲区。调用 `s.area()` 时，程序通过 metadata 指针得知实际类型是 `Circle`，再通过协议见证表找到 `Circle` 的 `area` 实现，见 [协议见证表与遵循关系](<Swift、Objective-C 运行时与方法派发.md#协议见证表与遵循关系>)。

协议用 `AnyObject` 约束为只能由类遵循时，存在容器没有值缓冲区，只保存一个对象引用和协议见证表指针。

存在容器本身和普通值一样，放在变量所在的位置：局部变量在栈上，类的存储属性在实例的堆内存中。
