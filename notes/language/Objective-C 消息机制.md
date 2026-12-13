# Objective-C 消息机制：动态方法解析、消息转发与 Method Swizzling

[返回笔记目录](../README.md)

本文说明 Objective-C 的方法调用怎样编译、怎样查找实现，查找失败后 Runtime 依次给出的三次处理机会，以及在运行时改变方法实现的 Method Swizzling。Runtime 指 Objective-C Runtime，是程序运行期间负责注册类、查找方法和发送消息的系统库。

## 本文目录

- [消息发送与方法查找](#消息发送与方法查找)
  - [实例对象、类对象与元类](#实例对象类对象与元类)
  - [隐藏参数、类型编码与 super](#隐藏参数类型编码与-super)
  - [消息发送的机器码与参数传递](#消息发送的机器码与参数传递)
  - [链接、方法登记与 selector 唯一化](#链接方法登记与-selector-唯一化)
- [方法查找失败后的三步处理](#方法查找失败后的三步处理)
  - [动态方法解析的执行过程](#动态方法解析的执行过程)
  - [动态方法解析的适用场景](#动态方法解析的适用场景)
  - [快速转发：指定另一个接收者](#快速转发指定另一个接收者)
  - [完整转发：NSMethodSignature 与 NSInvocation](#完整转发nsmethodsignature-与-nsinvocation)
  - [三步的区别与选择](#三步的区别与选择)
- [Method Swizzling 与使用场景](#method-swizzling-与使用场景)
  - [交换代码与继承来的方法](#交换代码与继承来的方法)
  - [适用场景与直接修改方法的区别](#适用场景与直接修改方法的区别)

## 消息发送与方法查找

Objective-C 把方法调用称为发送消息。编译器把 `[person run]` 编译成 `objc_msgSend(person, @selector(run))`，`person` 是消息接收者。本文用到三个术语：

| 术语 | 含义 |
| --- | --- |
| selector（类型 `SEL`） | 方法的名称标识，例如 `run` |
| IMP | 方法实现的函数地址 |
| 方法列表 | 每个类保存的一张表，记录 selector 到 IMP 的对应关系 |

`objc_msgSend` 先查接收者所属类的方法缓存，再查这个类的方法列表，然后沿父类逐级查到 `NSObject`，找到 IMP 后跳转执行。查找只向父类方向进行。缓存和查找的完整说明见 [Objective-C 互操作、Selector 与 IMP](<Swift、Objective-C 运行时与方法派发.md#objective-c-互操作selector-与-imp>)。

### 实例对象、类对象与元类

Objective-C 中有三种对象：实例对象、类对象和元类对象。三种对象的内存开头都有一个 isa 指针，Runtime 通过 isa 找到“这个对象的方法保存在哪里”。Swift 中“对象”通常专指类的实例。

类对象的方法列表保存实例方法；类方法保存在元类（meta class）的方法列表中。每个类有一个自己的元类，元类只保存这一个类的类方法。

isa 的指向分两种：实例对象的 isa 指向类对象，类对象的 isa 指向元类。所有元类的 isa 指向根类 `NSObject` 的元类（根元类），根元类的 isa 指向根元类自己。

`objc_msgSend` 对实例方法和类方法使用同一条规则：取出消息接收者的 isa，在 isa 指向的结构中查找，查不到就沿这个结构的父类指针向上。元类之间的父类指针与类的继承关系平行，根元类的父类指针指向 `NSObject` 类对象。

假设 `Student` 继承 `Person`，`Person` 继承 `NSObject`，`stu` 是 `Student` 的实例：

| 调用 | 消息接收者 | 查找路径 |
| --- | --- | --- |
| `[stu run]` | 实例 `stu` | `Student` 类 → `Person` 类 → `NSObject` 类 |
| `[Student sayHi]` | `Student` 类对象 | `Student` 元类 → `Person` 元类 → `NSObject` 元类 → `NSObject` 类 |

元类沿父类指针查找，使类方法可以被继承：`Person` 实现了 `+sayHi` 而 `Student` 没有实现时，`[Student sayHi]` 在 `Person` 元类中找到实现。

类方法查找路径的最后一站是 `NSObject` 类对象，所以类对象也能响应 `NSObject` 的实例方法，例如 `[Student respondsToSelector:@selector(sayHi)]`。

### 隐藏参数、类型编码与 super

每个 Objective-C 方法编译后是一段机器码。这段机器码的调用形式与 C 函数相同：有固定的入口地址，按 C 的调用约定接收参数，前两个参数固定为 `self` 和 `_cmd`。`self` 是消息接收者；`_cmd` 的类型是 `SEL`，值是当前方法的 selector。

`-run` 的调用形式等同于 C 函数 `void run(id self, SEL _cmd)`。`objc_msgSend(p, @selector(run))` 调用这个函数时，把 `p` 传给 `self`，把 `@selector(run)` 传给 `_cmd`，所以在 `-run` 中执行 `NSStringFromSelector(_cmd)` 得到 `"run"`。

`self` 的值由 `objc_msgSend` 传入，等于这一次消息的接收者。方法的代码写在哪个类或分类中，对 `self` 的值没有影响：`Person` 的实例收到消息后执行到一段写在 `Student` 分类中的代码，这段代码中的 `self` 仍是这个 `Person` 实例。

方法列表中的每条记录（`Method`）包含 selector、IMP 和类型编码三项。类型编码是一个 C 字符串，用字符依次描述返回值类型和各个参数的类型。Runtime 只凭 IMP 无法知道函数有几个参数、各占多少字节，`class_addMethod` 的最后一个参数和消息转发中的方法签名都使用类型编码。

| 方法 | 类型编码 | 各字符的含义 |
| --- | --- | --- |
| `- (void)run` | `"v@:"` | `v` 返回 void，`@` 是 `self`（对象），`:` 是 `_cmd`（SEL） |
| `- (int)add:(int)a` | `"i@:i"` | 返回 int，`self`，`_cmd`，一个 int 参数 |

`super` 是编译器关键字。`[super foo]` 编译为对 `objc_msgSendSuper` 的调用，消息接收者仍是 `self`，方法查找改从当前类的父类开始。

在 `Student` 的实例方法中，`[self class]` 和 `[super class]` 都返回 `Student`。两次调用最终都执行 `NSObject` 的 `-class` 实现，这个实现返回接收者 `self` 所属的类，而两次调用的 `self` 是同一个 `Student` 实例。

### 消息发送的机器码与参数传递

`objc_msgSend` 是 Runtime 库 `libobjc` 中用汇编实现的函数。编译器把每次消息发送编译成一次普通的 C 函数调用，被调用的函数就是 `objc_msgSend`，所以消息发送编译后的机器码与调用 C 函数的形式相同。LLVM IR 是编译器内部使用、与具体 CPU 无关的中间代码；在 LLVM IR 中，消息发送已经是一条调用 `objc_msgSend` 的指令。

调用约定是调用方与被调用方事先约定的参数传递规则：每个参数放在哪个寄存器或栈位置，返回值从哪里取。arm64 上的规则是：

- 整数和指针依次放进通用寄存器 `x0`～`x7`。
- `float`、`double` 依次放进浮点寄存器 `d0`～`d7`。
- 由 2～4 个相同浮点类型成员组成的结构体，例如 `CGPoint`，拆开后放进连续的浮点寄存器。

以 `- (void)moveToPoint:(CGPoint)point animated:(BOOL)animated` 为例，`[view moveToPoint:p animated:YES]` 的参数这样放置：

| 参数 | 类型 | 寄存器 |
| --- | --- | --- |
| `view`（传给 `self`） | 对象指针 | `x0` |
| `@selector(moveToPoint:animated:)`（传给 `_cmd`） | `SEL` | `x1` |
| `p.x` | `double` | `d0` |
| `p.y` | `double` | `d1` |
| `YES` | `BOOL` | `w2`，即 `x2` 的低 32 位 |

`objc_msgSend` 不改动这些寄存器，找到 IMP 后直接跳转执行，IMP 按同一套约定从寄存器读取参数。调用方必须知道每个参数的类型，才能把参数放进正确的寄存器。类型对不上时，被调用方从约定的寄存器读到的是残留的值，例如调用方把整数参数放进 `d0`，被调用方仍从 `x2` 读取。

在代码中直接调用 `objc_msgSend` 时，先把 `objc_msgSend` 强制转换成与目标方法一致的函数指针类型，编译器据此安排寄存器：

```objective-c
((void (*)(id, SEL, CGPoint, BOOL))objc_msgSend)(view, @selector(moveToPoint:animated:), p, YES);
```

Xcode 14 起，编译器默认为每个 selector 生成一个跳板函数，名字形如 `_objc_msgSend$moveToPoint:animated:`。调用方跳到跳板函数，跳板函数把 selector 装进 `x1`，再跳到 `objc_msgSend`。这样做减少了每个调用位置的指令，缩小代码体积，最终执行的仍是 `objc_msgSend`。

### 链接、方法登记与 selector 唯一化

调用 C 函数 `foo(1)` 编译成跳到符号 `_foo` 的指令，`_foo` 的地址在链接时或由 dyld 加载时确定，地址关联的过程见 [Rebase 与 Binding](<../engineering/Xcode 工程管理与构建.md#rebase-与-binding地址修正>)。消息发送的目标在运行时按 selector 查找，所以链接阶段只需要 `objc_msgSend` 的符号和 selector 的名字字符串，被调用的方法本身不需要导出任何符号。

dyld 每加载一个二进制，例如 App 主程序或某个框架，Runtime 就读取二进制中的类列表，把每个类的方法列表登记下来。方法列表的每一项包含 selector 名、类型编码和 IMP，IMP 指向这个二进制中的方法代码。

Runtime 保证同名的 selector 在整个进程中只有一个值。调用方的二进制中记录着它用到的 selector 引用，加载时这些引用被修正成与方法列表中相同的值。所以调用方按名字发出的消息，能匹配到另一个二进制中实现的方法。

方法是否写进公开头文件，只影响编译阶段能否通过检查。在运行时，公开方法和未公开的方法登记在同一张方法列表中，查找方式相同。调用未公开方法的做法见[调用私有接口](<调用私有接口.md>)。

## 方法查找失败后的三步处理

接收者所属的类和所有父类都没有某个 selector 的实现时，Runtime 按固定顺序给出三次处理机会。以 `[person fly]` 为例，`Person` 和 `NSObject` 都没有实现 `fly`：

```text
Runtime 找不到 fly 的 IMP
  → 第一步 动态方法解析：Runtime 调用 +resolveInstanceMethod:
        Person 类添加了 fly 的实现 → 重新查找并执行，结束
  → 第二步 快速转发：Runtime 调用 -forwardingTargetForSelector:
        person 返回另一个对象 → Runtime 把 fly 消息发给返回的对象，结束
  → 第三步 完整转发：Runtime 调用 -methodSignatureForSelector: 和 -forwardInvocation:
        person 在 forwardInvocation: 中处理这次调用 → 结束
  → Runtime 调用 -doesNotRecognizeSelector:，抛出 unrecognized selector 异常
```

第二步和第三步合称消息转发。三步只适用于 Objective-C 消息派发；普通 Swift 方法调用找不到实现时，编译阶段就会报错。

### 动态方法解析的执行过程

动态方法解析是方法查找失败后的第一个处理机会：Runtime 调用类的 `+resolveInstanceMethod:`，类在其中用 `class_addMethod` 把缺失的方法加入方法列表。`NSObject` 的默认实现不添加方法，返回 NO。

```objective-c
void flyIMP(id self, SEL _cmd) {
    NSLog(@"fly");
}

@implementation Person
+ (BOOL)resolveInstanceMethod:(SEL)sel {
    if (sel == @selector(fly)) {
        class_addMethod(self, sel, (IMP)flyIMP, "v@:");
        return YES;
    }
    return [super resolveInstanceMethod:sel];
}
@end
```

`Person` 没有实现 `fly`，调用方执行 `[person performSelector:@selector(fly)]`：

```text
在 Person 和 NSObject 的方法缓存、方法列表中查找 fly：未找到
      ↓
Runtime 调用 [Person resolveInstanceMethod:@selector(fly)]
      ↓
class_addMethod 在 Person 的方法列表中加入 fly → flyIMP
      ↓
Runtime 重新查找 fly：找到 flyIMP，调用，打印 fly
```

添加之后，`fly` 是 `Person` 方法列表中的正式记录。之后的 `fly` 消息在正常查找中直接命中，Runtime 不再调用 `+resolveInstanceMethod:`。

Runtime 判断解析是否成功，依据是重新查找时能否找到 IMP。`+resolveInstanceMethod:` 返回 YES 但没有添加方法时，重新查找仍然失败，Runtime 进入消息转发。

类方法找不到实现时，Runtime 调用的是 `+resolveClassMethod:`。类方法保存在元类的方法列表中，所以 `class_addMethod` 的第一个参数要传元类。`object_getClass(self)` 返回 `self` 的 isa 指向的结构；在类方法中 `self` 是类对象，得到的就是元类：

```objective-c
+ (BOOL)resolveClassMethod:(SEL)sel {
    if (sel == @selector(eat)) {
        class_addMethod(object_getClass(self), sel, (IMP)eatIMP, "v@:");
        return YES;
    }
    return [super resolveClassMethod:sel];
}
```

### 动态方法解析的适用场景

方法名和实现在写代码时都已确定时，直接把方法写在类的声明和实现中。动态方法解析适合下面两种情况，共同点是编写 `+resolveInstanceMethod:` 的人只能写出一条规则，无法逐个写出方法：

| 情况 | 例子 |
| --- | --- |
| 编写规则的人不知道将来有哪些方法 | 框架作者面对使用者定义的属性。Core Data 的 `NSManagedObject` 在运行时为使用者定义的属性添加 getter 和 setter |
| 方法数量多，各个实现只有方法名不同 | 一组属性都从同一个键值存储中按属性名取值 |

这两种情况通常配合 `@dynamic` 使用。`@dynamic name;` 告诉编译器不要生成 `name` 的 getter 和 setter，由运行时提供。

下面的 `Config` 类从 `NSUserDefaults`（系统提供的键值存储）读取设置。所有属性共用一个 getter 函数，函数用 `_cmd` 得到被调用的方法名，再把方法名当作 key：

```objective-c
@interface Config : NSObject
@property (nonatomic, copy) NSString *userName;
@property (nonatomic, copy) NSString *city;
@end

static id dynamicGetter(id self, SEL _cmd) {
    return [NSUserDefaults.standardUserDefaults objectForKey:NSStringFromSelector(_cmd)];
}

@implementation Config
@dynamic userName, city;

+ (BOOL)resolveInstanceMethod:(SEL)sel {
    // class_getProperty 检查 Config 是否声明过这个名字的属性
    if (class_getProperty(self, sel_getName(sel))) {
        class_addMethod(self, sel, (IMP)dynamicGetter, "@@:");
        return YES;
    }
    return [super resolveInstanceMethod:sel];
}
@end
```

执行 `config.city`：Runtime 找不到 `city` 的实现，调用 `+resolveInstanceMethod:`；`class_getProperty` 确认 `Config` 声明过属性 `city`，`class_addMethod` 把 `city` 指向 `dynamicGetter`；`dynamicGetter` 执行时 `_cmd` 是 `city`，返回 `NSUserDefaults` 中 `"city"` 对应的值。`userName` 走同一个函数，取 `"userName"` 对应的值。给 `Config` 新增属性时，只需要增加 `@property` 声明和 `@dynamic`。

### 快速转发：指定另一个接收者

快速转发是第二个处理机会：Runtime 调用接收者的 `-forwardingTargetForSelector:`，接收者返回另一个对象，Runtime 把同一条消息原样发给返回的对象。

假设对象 A 没有实现 `speak`，A 的 `speaker` 属性引用对象 B，且 B 实现了 `speak`。A 可以提供下面的方法，把 `speak` 消息交给 B。

```objective-c
- (id)forwardingTargetForSelector:(SEL)aSelector {
    if (aSelector == @selector(speak)) {
        return self.speaker;
    }
    return [super forwardingTargetForSelector:aSelector];
}
```

调用方给 A 发送 `speak` 消息。正常查找和动态方法解析没有提供实现后，Runtime 调用 A 的 `forwardingTargetForSelector:`，传入 `speak` 对应的 selector。A 返回 B，Runtime 执行 `objc_msgSend(B, @selector(speak))`。B 的 `speak` 方法体中，`self` 是 B。接收者由 A 自己指定，Runtime 不会在程序中搜索其他实现了 `speak` 的对象。

`forwardingTargetForSelector:` 返回 nil 时，Runtime 进入完整转发。

快速转发适合把整条消息原样交给一个对象，参数和返回值都不需要改动：

- **交给内部持有的对象。** 对象把一部分工作委托给自己持有的另一个对象，外部代码仍然只和原对象打交道。
- **弱引用代理。** 代理对象弱引用真正的目标，在 `forwardingTargetForSelector:` 中返回目标，收到的消息全部转给目标。用代理打破 Timer 引用环的做法见[弱引用代理](<../ios/RunLoop、Timer 与 CADisplayLink.md#弱引用代理>)。
- **防止 unrecognized selector 崩溃。** 在 `NSObject` 的分类中实现 `forwardingTargetForSelector:`，返回一个兜底对象；兜底对象用动态方法解析给自己添加空实现，原本会崩溃的调用变成不执行任何逻辑，同时上报日志。

### 完整转发：NSMethodSignature 与 NSInvocation

完整转发是第三个处理机会，用到两个类：

| 类 | 含义 |
| --- | --- |
| `NSMethodSignature`（方法签名） | 描述一个方法的返回值类型、参数个数和每个参数类型的对象 |
| `NSInvocation` | 把一次消息发送打包成的对象，保存接收者（`target`）、selector、所有参数和返回值 |

Runtime 分两次调用接收者的方法：

1. Runtime 调用 `-methodSignatureForSelector:` 索要方法签名。Runtime 依靠方法签名得知这次调用有几个参数、每个参数占多少字节，才能把参数完整取出。返回 nil 时，Runtime 直接调用 `doesNotRecognizeSelector:` 抛出异常。
2. Runtime 用方法签名创建 `NSInvocation` 对象，存入这次调用的接收者、selector 和参数，再调用 `-forwardInvocation:`，把 `NSInvocation` 对象传给接收者。

沿用上一节的 A 和 B：

```objective-c
- (NSMethodSignature *)methodSignatureForSelector:(SEL)aSelector {
    if (aSelector == @selector(speak)) {
        return [NSMethodSignature signatureWithObjCTypes:"v@:"];
    }
    return [super methodSignatureForSelector:aSelector];
}

- (void)forwardInvocation:(NSInvocation *)anInvocation {
    [anInvocation invokeWithTarget:self.speaker];
}
```

`invokeWithTarget:` 把 `NSInvocation` 中保存的调用发给 B，执行 B 的 `speak`。

普通的方法调用写出来就立刻执行。`NSInvocation` 把调用保存成数据，所以 `forwardInvocation:` 能完成快速转发做不到的操作：

- 把同一个 `NSInvocation` 依次发给多个对象。
- 用 `setArgument:atIndex:` 修改参数，用 `setSelector:` 换成另一个方法名。
- 用 `getReturnValue:` 读取返回值，用 `setReturnValue:` 修改返回值。
- 保存 `NSInvocation`，过一段时间再执行。
- 不执行任何调用。这条消息被丢弃，程序继续运行。

对应的使用场景：

- **一条消息发给多个对象。** 中间对象保存 3 个监听者，外部代码给中间对象发送一次回调消息，中间对象在 `forwardInvocation:` 中对 3 个监听者各执行一次。
- **在方法执行前后插入代码。** 中间对象先记录日志或耗时，再把调用发给真正的对象。
- **保存调用，稍后执行。** `NSUndoManager`（负责撤销操作的系统类）记录“撤销时调用哪个方法、传什么参数”，用户撤销时执行保存的 `NSInvocation`。

### 三步的区别与选择

| | 动态方法解析 | 快速转发 | 完整转发 |
| --- | --- | --- | --- |
| Runtime 调用的方法 | `+resolveInstanceMethod:` | `-forwardingTargetForSelector:` | `-methodSignatureForSelector:`、`-forwardInvocation:` |
| 谁执行这条消息 | 原接收者 | 另一个对象，只能指定一个 | 由代码决定，可以是零个、一个或多个对象 |
| 能否修改参数和返回值 | 不涉及 | 不能 | 能 |
| 开销 | 只在第一次触发，之后是普通方法调用 | 每次多一次方法调用 | 每次创建 `NSMethodSignature` 和 `NSInvocation`，三步中最慢 |

选择依据：原接收者自己能提供实现，用动态方法解析；整条消息原样交给一个对象，用快速转发；需要发给多个对象、修改参数或返回值、保存调用，用完整转发。

## Method Swizzling 与使用场景

Method Swizzling 是在运行时修改 selector 与 IMP 的对应关系，让同一个 selector 调用到另一个实现。`method_exchangeImplementations` 交换两条 `Method` 记录中的 IMP，selector 保持不变。

假设同一个类中已有 `speak` 和 `trackedSpeak` 两个方法，其参数和返回类型一致。交换前后可以表示为：

| Selector | 交换前的实现 | 交换后的实现 |
| --- | --- | --- |
| `speak` | 原始发声逻辑 | 记录调用并调用原始逻辑 |
| `trackedSpeak` | 记录调用并调用原始逻辑 | 原始发声逻辑 |

下面是交换完成后包装方法中的逻辑，执行交换的代码见下文[交换代码与继承来的方法](#交换代码与继承来的方法)。

```objective-c
- (void)trackedSpeak {
    NSLog(@"记录一次 speak 调用");
    [self trackedSpeak]; // 交换后，这个 Selector 对应原始 speak 实现
}
```

交换完成后，调用方仍发送 `speak` 消息。Runtime 找到的是包装实现：先记录调用，再调用 `trackedSpeak`，而交换后 `trackedSpeak` 对应的是原始的 speak 实现，所以执行原始逻辑。如果在交换之前执行这个包装方法，`[self trackedSpeak]` 会调用自己，形成无限递归。

包装方法中必须保留 `[self trackedSpeak]` 这一行，原始逻辑才会执行。包装方法的名称通常加上自己的前缀，例如 `xx_speak`：两个分类给同一个类添加同名方法时只有一个实现生效，前缀可以避免与系统私有方法或第三方库的方法重名。

消息转发处理的是“接收者找不到实现”的消息，改变的是由谁接收；Swizzling 处理的是正常能找到实现的消息，改变的是 selector 对应哪个实现。

### 交换代码与继承来的方法

交换通常写在分类的 `+load` 中，使交换在业务代码运行前完成，`+load` 的调用时机见[Objective-C +load：调用时机与自动注册](<Swift、Objective-C 运行时与方法派发.md#objective-c-load调用时机与自动注册>)。`dispatch_once` 保证交换代码在进程内只执行一次；交换执行两次会把两个实现换回原状。

假设 `Person` 实现了 `speak`，`Student` 继承 `Person` 且没有重写 `speak`。下面的分类只给 `Student` 的 `speak` 增加记录逻辑，`trackedSpeak` 是前文的包装方法。

```objective-c
@implementation Student (Tracking)
+ (void)load {
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        Class cls = self;
        SEL originalSEL = @selector(speak);
        SEL swizzledSEL = @selector(trackedSpeak);
        Method originalMethod = class_getInstanceMethod(cls, originalSEL);
        Method swizzledMethod = class_getInstanceMethod(cls, swizzledSEL);

        BOOL added = class_addMethod(cls, originalSEL,
                                     method_getImplementation(swizzledMethod),
                                     method_getTypeEncoding(swizzledMethod));
        if (added) {
            class_replaceMethod(cls, swizzledSEL,
                                method_getImplementation(originalMethod),
                                method_getTypeEncoding(originalMethod));
        } else {
            method_exchangeImplementations(originalMethod, swizzledMethod);
        }
    });
}
@end
```

`Student` 自己没有 `speak`，`class_getInstanceMethod(cls, originalSEL)` 沿父类链返回的是 `Person` 方法列表中的记录。代码按 `class_addMethod` 的返回值分两种情况：

- 返回 YES：`Student` 原先没有自己的 `speak`。这次调用在 `Student` 的方法列表中加入“`speak` → 包装实现”，随后 `class_replaceMethod` 把 `Student` 的 `trackedSpeak` 指向 `Person` 原来的 `speak` 实现。两步都只修改 `Student` 的方法列表。
- 返回 NO：`Student` 已有自己的 `speak`，两条记录都在 `Student` 的方法列表中，直接交换。

如果省略 `class_addMethod`、直接调用 `method_exchangeImplementations`，被修改的是 `Person` 方法列表中的 `speak` 记录，三种调用的结果如下：

| 调用 | 结果 | 原因 |
| --- | --- | --- |
| `[student speak]` | 正常 | 沿父类找到 `Person` 的 `speak` 记录，执行包装实现；`self` 是 `student`，`[self trackedSpeak]` 在 `Student` 中找到原始实现 |
| `[student trackedSpeak]` | 正常，只执行原始逻辑 | `Student` 的 `trackedSpeak` 记录现在指向原始实现 |
| `[person speak]` | 因 unrecognized selector 崩溃 | 执行包装实现时 `self` 是 `person`；`trackedSpeak` 只在 `Student` 的方法列表中，方法查找只向父类方向进行，`Person` 和 `NSObject` 中都找不到 |

### 适用场景与直接修改方法的区别

如果原方法的源码由自己维护，直接在方法中加入记录逻辑就能完成需求；有共同父类时，也可以在父类中统一实现。只是为了加统计，不需要使用 Swizzling。

| 场景 | 需要补充的行为 | 采用 Swizzling 的原因 |
| --- | --- | --- |
| 通用页面统计组件 | 在页面出现等方法执行时记录事件 | 组件无法逐个修改接入方页面的源码，且相关调用经过目标方法 |
| 第三方集成组件 | 在应用回调发生时记录或转交信息 | 组件需要参与宿主已有回调，但不直接维护宿主实现 |
| 方法调用诊断 | 记录调用次数、参数或同步执行耗时 | 目标实现无法直接编辑，需要在相应运行时入口补充逻辑 |

两种方式都不用改调用方的代码。区别在于：直接修改改的是方法的源码，Swizzling 改的是运行时的 selector 与 IMP 对应关系。系统框架和已编译的库没有源码可改，这时才需要 Swizzling。

使用 Swizzling 要注意：

- 交换作用于整个类，这个类的所有实例都受影响。交换 `UIViewController` 的 `viewWillAppear:` 后，系统页面和第三方库的页面也执行包装实现。
- 子类重写了这个方法、且重写的实现不调用父类实现时，子类实例不受影响。
- 多个组件交换同一个方法，交换的先后顺序会影响最终的调用顺序。

所以使用前要确认目标类、目标方法、调用是否经过 OC 消息派发，以及在什么时候执行交换。

Swizzling 只影响 Objective-C 消息派发。Swift 的静态调用和虚方法表调用不经过 selector 查找，交换 OC 方法实现对这些调用不起作用；`@objc` 与 `dynamic` 的作用见[Objective-C 互操作、Selector 与 IMP](<Swift、Objective-C 运行时与方法派发.md#objective-c-互操作selector-与-imp>)。
