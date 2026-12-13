# Objective-C ARC：返回值所有权、方法族与出参

[返回笔记目录](../README.md)

本文说明 ARC 在 Objective-C 方法调用前后插入 retain 和 release 的依据：调用方是否持有返回的对象，编译器怎样从方法名和声明中判断，出参怎样处理，以及 ARC 为什么要求每个被调用的方法都有声明。

## 本文目录

- [引用计数与返回值所有权](#引用计数与返回值所有权)
- [方法族：按方法名判断返回值所有权](#方法族按方法名判断返回值所有权)
  - [ARC 按方法族插入的代码](#arc-按方法族插入的代码)
- [所有权标注：覆盖方法名的判断](#所有权标注覆盖方法名的判断)
- [参数的所有权与出参](#参数的所有权与出参)
- [ARC 为什么要求方法声明](#arc-为什么要求方法声明)

## 引用计数与返回值所有权

引用计数是每个对象记录的、有多少个地方持有这个对象的计数。retain 让计数加 1，release 让计数减 1，计数减到 0 时对象被释放。

MRC（手动引用计数）下，retain 和 release 由程序员手写。ARC（自动引用计数）下，编译器在编译时按规则插入 retain 和 release 调用，插入的方式见 [ARC 与 Android GC](<Swift 内存管理、值语义与对象引用.md#arc-与-android-gc引用计数可达性与引用环>)。

方法返回一个对象时，调用方是否已经持有这个对象分两种情况：

| 返回方式 | 含义 | 调用方要做的事 |
| --- | --- | --- |
| +1 返回 | 方法把一个已经 retain 过的对象交给调用方 | 用完后 release 一次 |
| +0 返回 | 调用方没有持有返回的对象 | 要长期保存，先 retain 一次，用完再 release |

+0 返回的对象通常已经登记到自动释放池，池清空时才收到 release，自动释放池见[自动释放池与 AutoreleasePoolPage](<Swift、Objective-C 运行时与方法派发.md#自动释放池与-autoreleasepoolpage>)。

## 方法族：按方法名判断返回值所有权

方法族是 Clang 按方法名开头的单词给方法划分的类别。下面四个方法族的方法返回 +1，其他方法返回 +0：

| 方法族 | 例子 |
| --- | --- |
| `alloc` | `alloc`、`allocWithZone:` |
| `new` | `new`、`newObject` |
| `copy` | `copy`、`copyWithZone:`、`copyName` |
| `mutableCopy` | `mutableCopy`、`mutableCopyWithZone:` |

`init` 族的方法也返回 +1，同时接管 `self` 的所有权：调用方传入的 `self` 由 `init` 方法负责，`init` 返回的对象再交给调用方。

判断时，前缀必须是一个完整的单词：前缀后面要么没有字符，要么紧跟一个大写字母。方法名开头的下划线不参与判断。

- `newObject`：`new` 后面是大写的 `O`，属于 `new` 族，返回 +1。
- `newsFeed`：`new` 后面是小写的 `s`，不属于任何方法族，返回 +0。
- `copying`：`copy` 后面是小写的 `i`，不属于任何方法族，返回 +0。

### ARC 按方法族插入的代码

下面三个变量都是强引用的局部变量：

```objective-c
NSString *a = [[NSString alloc] initWithFormat:@"%d", 1];  // alloc 族 + init 族，+1
NSString *b = [NSString stringWithFormat:@"%d", 1];        // 不属于任何方法族，+0
NSString *c = [b copy];                                     // copy 族，+1
```

- **`a` 和 `c`**：返回值是 +1，调用方已经持有对象。ARC 在赋值时不插入 retain，只在变量离开作用域时插入一次 release。
- **`b`**：返回值是 +0，调用方还没有持有对象。ARC 在赋值时插入一次 retain，在变量离开作用域时插入一次 release。

两种情况下，retain 和 release 的次数都正好抵消。

方法实现一侧遵守同一套规则。ARC 下实现名为 `copyName` 的方法时，编译器让方法交出一个已经 retain 过的对象；实现名为 `name` 的方法时，编译器让方法交出一个 +0 的对象。调用方和实现方都按方法名判断，两边的结论一致。

## 所有权标注：覆盖方法名的判断

方法名与实际行为对不上时，可以在方法声明上加标注，强制指定返回值的所有权。例如一个 MRC 时期的方法以 `create` 开头，实际返回 +1；按方法名，ARC 会判断成 +0。

```objective-c
- (Thing *)createThing NS_RETURNS_RETAINED;         // 方法名不属于任何方法族，声明为 +1
- (Document *)newDocument NS_RETURNS_NOT_RETAINED;  // 方法名属于 new 族，声明为 +0
```

- `NS_RETURNS_RETAINED` 是 `__attribute__((ns_returns_retained))` 的宏，表示返回值是 +1。
- `NS_RETURNS_NOT_RETAINED` 是 `__attribute__((ns_returns_not_retained))` 的宏，表示返回值是 +0。

方法声明上有标注时，ARC 按标注插入代码，方法名不再参与判断。

## 参数的所有权与出参

**普通对象参数按 +0 传递。** 调用方不为参数额外 retain，调用结束后也不 release。被调用的方法要长期保存参数，由被调用的方法自己 retain。

**出参。** 出参是调用方传入一个变量的地址、由被调用方往这个地址写入结果的参数，例如 `NSError **error`。ARC 下，`NSError **` 类型的参数默认等同于 `NSError * __autoreleasing *`。`__autoreleasing` 表示被调用方写进去的是一个已登记到自动释放池的对象，写入时不做 retain。

调用方的变量通常是强引用：

```objective-c
NSError *err = nil;   // 默认是 __strong
BOOL ok = [manager loadWithError:&err];
```

被调用方如果直接往强引用变量 `err` 里写值，`err` 原来指向的对象不会被 release，新写入的对象也没有被 retain，自动释放池清空后 `err` 指向一个已释放的对象。所以编译器看到参数类型是 `NSError * __autoreleasing *` 后，把调用改写成下面的等价代码：

```objective-c
NSError * __autoreleasing tmp = err;          // 1. 创建 __autoreleasing 临时变量
BOOL ok = [manager loadWithError:&tmp];       // 2. 传入临时变量的地址
err = tmp;                                    // 3. 写回强引用变量：retain 新对象，release 旧对象
```

这一改写称为写回（writeback）。

**`ns_consumed` 参数。** 声明可以用 `__attribute__((ns_consumed))` 标注某个参数，表示被调用方接管这个参数的所有权，并负责 release。调用方据此在传参前多 retain 一次。

## ARC 为什么要求方法声明

ARC 从被调用方法的声明中读出三类信息：

1. **返回值是不是对象指针**，决定要不要对返回值做引用计数管理。
2. **返回值是 +0 还是 +1**，由方法族和所有权标注决定。
3. **参数的类型和所有权**，决定出参是否需要写回、参数是否要多 retain 一次。

方法名写在调用语句里，编译器没有声明也能看到；返回类型、参数类型和所有权标注只写在声明里。编译器猜错时的后果：

| 实际情况 | 编译器的猜测 | 后果 |
| --- | --- | --- |
| 方法返回 +1 对象 | 按 +0 处理，又插入一次 retain | 计数永远减不到 0，内存泄漏 |
| 方法返回 +0 对象 | 按 +1 处理，不插入 retain，作用域结束时仍 release | 对象被提前释放，之后访问时崩溃（`EXC_BAD_ACCESS`） |
| 方法返回 `void` | 当作返回对象处理 | 把返回寄存器里残留的值当作对象 retain，程序崩溃 |

参数类型还决定参数放进哪个寄存器，见[消息发送的机器码与参数传递](<Objective-C 消息机制.md#消息发送的机器码与参数传递>)。

MRC 下，调用一个没有声明的方法只产生警告，编译器默认这个方法返回 `id`，内存管理的对错由程序员负责。ARC 下，retain 和 release 由编译器插入，猜错不会有任何提示，错误要到运行时才以泄漏或崩溃的形式出现，所以 ARC 把这种调用改成编译错误。接收者类型是 `id` 和具体类时，错误信息分别是：

```text
error: no known instance method for selector 'loadWithError:'
error: no visible @interface for 'Manager' declares the selector 'loadWithError:'
```

调用未公开的方法时，先自己补上声明，做法见[补全声明：分类与协议](<调用私有接口.md#补全声明分类与协议>)。
