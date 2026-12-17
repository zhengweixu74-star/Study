# Java 单例与类初始化

[返回笔记目录](../README.md)

单例让多个调用方从同一个入口取得同一个对象。判断一种写法是否合适，可以先问两个问题。只调用其他静态方法时，会不会顺带创建这个对象？两个线程同时第一次来取时，能否拿到同一个、已经初始化好的对象？

## 本文目录

- [类加载、类初始化与对象初始化](#类加载类初始化与对象初始化)
- [六种写法的创建时机与代价](#六种写法的创建时机与代价)
- [饿汉式与静态内部类](#饿汉式与静态内部类)
- [从懒汉式到双重检查锁](#从懒汉式到双重检查锁)
- [枚举、反射与反序列化](#枚举反射与反序列化)
- [Kotlin 单例与共享范围](#kotlin-单例与共享范围)

## 类加载、类初始化与对象初始化

类加载器（`ClassLoader`）根据包含包名的类名查找类的定义，也可以委托其他加载器完成。Java 虚拟机（JVM）用 `Class` 对象表示运行时的类型。`User.class` 取得类型对象，`new User()` 创建用户实例。类可以提前加载，加载后还要经过验证、为静态字段准备存储等步骤。仅加载类不会执行静态代码块。

```java
class User {
    static int count = 10;
    static { System.out.println("类初始化 " + count); }

    User() { System.out.println("对象初始化"); }
    static void test() { System.out.println("调用 test"); }
}
```

假设此前没有使用过 `User`，在另一个类的方法中依次执行下面几行。

```java
User a = null;             // 只声明引用并赋初值
Class<?> t = User.class;   // 取得类型对象
User.test();               // 打印「类初始化 10」，再打印「调用 test」
User.test();               // 只打印「调用 test」
a = new User();            // 打印「对象初始化」
User b = new User();       // 再打印一次「对象初始化」
```

**类初始化**时，JVM 按源码顺序执行这里的静态字段赋值和 `static { ... }` 代码块。首次调用该类声明的静态方法会触发初始化，完成后才进入方法体。静态代码块在这个类上只执行一次，静态方法每次调用都会执行。

如果第一行直接写 `User a = new User()`，触发类初始化的是右侧的 `new User()`。随后每次创建对象都会初始化该实例的字段、执行实例代码块和构造方法体，构造成功后才把引用赋给变量。

读写 `User.count` 也会触发声明它的类初始化。创建 `new User[3]` 只创建数组，三个元素都是 `null`。读取 `static final int LIMIT = 10` 这样的编译期常量也不会触发初始化。对象引用即便写成 `static final`，也不属于这类常量。

## 六种写法的创建时机与代价

下表的线程安全仅指并发获取实例。各段代码是相互独立的写法。

| 实现 | 创建时机 | 并发获取 | 取舍 |
| --- | --- | --- | --- |
| 饿汉式 | 外部类初始化时 | 安全 | 实现简单，其他静态操作也可能提前创建实例 |
| 无锁懒汉式 | 第一次获取时 | 不安全 | 代码短，只适合能保证单线程访问的场景 |
| 同步方法懒汉式 | 第一次获取时 | 安全 | 容易写对，每次获取都要加锁 |
| 双重检查锁（DCL） | 首次在锁内确认实例为空时 | 安全，需正确同步 | 能在调用时决定初始化逻辑，后续读取可跳过锁，但容易漏掉同步条件 |
| 静态内部类（Holder） | 首次读取 Holder 的静态字段时 | 安全 | 按需创建，无需手动加锁，适合无动态参数的场景 |
| 单元素枚举 | 枚举类初始化时 | 安全 | 标准反射和 Java 原生反序列化保留唯一性，创建时机与枚举类绑定 |

如果每次调用会传入不同参数，要先明确后续调用应如何处理不同值。需要按账号分别保存状态时，一个全局实例容易混用数据，可让上层创建并传入各自的对象，见[单例、共享状态与依赖传入](<../engineering/设计模式与 Swift 实践.md#单例共享状态与依赖传入>)。

## 饿汉式与静态内部类

饿汉式把实例放在外部类的静态字段中。它可能直到首次使用该类才创建，应用启动时不一定已经存在。

```java
final class Eager {
    private Eager() {}
    private static final Eager INSTANCE = new Eager();
    static void test() {}
    static Eager getInstance() { return INSTANCE; }
}
```

静态内部类写法把字段移到独立初始化的嵌套类 `Holder` 中。

```java
final class Singleton {
    private Singleton() {}
    private static class Holder {
        static final Singleton INSTANCE = new Singleton();
    }
    static void test() {}
    static Singleton getInstance() { return Holder.INSTANCE; }
}
```

先分别调用 `Eager.test()` 和 `Singleton.test()`。两个方法体都是空的，但前者已经创建了 `Eager` 对象，后者只初始化了外部类。直到 `getInstance()` 读取 `Holder.INSTANCE`，JVM 才需要初始化 `Holder`。

`static class Holder` 不依赖外部实例。字段上的 `static` 让实例引用属于这个类，`final` 限制引用重新赋值。两个线程同时首次读取时，JVM 只让一个线程执行类初始化，另一个等待。初始化成功后，等待线程可以看到已构造好的对象，因此无需再为这个字段添加 `volatile` 或手写同步代码。

## 从懒汉式到双重检查锁

最简单的懒汉式把创建动作放在获取方法中。下面的写法用 `synchronized` 让线程轮流进入同一个静态方法。

```java
final class Lazy {
    private static Lazy instance;
    private Lazy() {}
    static synchronized Lazy getInstance() {
        if (instance == null) instance = new Lazy();
        return instance;
    }
}
```

去掉 `synchronized` 就是无锁版本。线程 A 和 B 都可能在对方赋值前读到 `null`，各自执行一次 `new Lazy()`。保留同步方法能避免重复创建，但实例已经存在时，调用方仍要获取锁。

双重检查锁（DCL）让已经读到对象的线程直接返回。这里用普通字段 `value` 观察构造结果，假设之后没有人再修改它。

```java
final class Singleton {
    private static volatile Singleton instance;
    private int value;

    private Singleton() { value = 100; }

    static Singleton getInstance() {
        Singleton result = instance;
        if (result == null) {
            synchronized (Singleton.class) {
                result = instance;
                if (result == null) {
                    result = new Singleton();
                    instance = result;
                }
            }
        }
        return result;
    }
}
```

**为什么第二次判断能看到新值？** 假设 A、B 都在锁外读到了 `null`，A 先拿到锁。A 写入 `instance` 并释放锁，B 随后获取同一把锁。Java 保证 A 解锁前的写入对 B 可见。B 必须用 `result = instance` 重新读取共享字段。只再检查一次自己的局部变量，看到的仍然是旧的 `null`。省掉第二次检查则会再次创建对象。

**为什么有锁还要用 volatile？** 如果 B 第一次就读到非空引用，它不会获取锁。假如去掉 `volatile` 且没有其他同步，B 即使拿到了引用，也可能读到 `value` 的默认值 0。这个例子描述的是另一个线程可能观察到的结果，不能据此断定处理器一定先赋引用再执行构造方法。

A 先写 `value = 100`，再写入 `volatile instance`。B 通过这个字段读到 A 发布的引用后，再读取 `value` 就能看到 100。这叫**安全发布**，即其他线程拿到引用时也能看到发布前的初始化结果。`volatile` 本身不能让判空和创建合成一次操作。两条路径的同步规则见 [Java 线程同步与锁的实现](<Java 线程同步与锁的实现.md#同一把锁与-volatile-的可见性>)。

## 枚举、反射与反序列化

Swift 的 `enum` 是值类型。Java 的 `enum` 声明一种特殊的类，隐式继承 `java.lang.Enum`，可以实现接口。每个枚举常量都是该类型的一个对象，只声明一个常量就得到单元素枚举。

```java
enum Service { INSTANCE }

class Demo {
    static void check() {
        Service a = Service.INSTANCE;
        Service b = Service.INSTANCE;
        System.out.println(a == b); // true
    }
}
```

这里赋值复制的是对象引用。Java 引用之间的 `==` 判断对象身份，对应 Swift 类实例的 `===`。从使用方式看，`Service.INSTANCE` 更接近 Swift 类的 `static let shared`。

### 私有构造方法与反射

[反射](<Java 接口、Lambda 与动态代理.md#classmethod-与反射调用>)允许程序在运行时查找并调用类成员。以下片段针对前面的普通 `Singleton` 类，放在另一个类声明了 `throws ReflectiveOperationException` 的方法里，并假设模块允许访问私有成员。

```java
Singleton s1 = Singleton.getInstance();
java.lang.reflect.Constructor<Singleton> ctor =
        Singleton.class.getDeclaredConstructor(); // 找到无参构造方法
ctor.setAccessible(true);                       // 让这个反射对象跳过访问检查
Singleton s2 = ctor.newInstance();              // 调用构造方法，另建一个对象
System.out.println(s1 == s2);                    // false
```

`ctor` 描述怎样构造对象。取得它时还没有创建 `s2`，只有 `newInstance()` 才会创建。这个调用绕过了 `getInstance()`，原来的静态字段仍指向 `s1`。对于枚举，标准反射 API `Constructor.newInstance()` 会拒绝创建新实例，即使访问检查已经放宽。

### 从字节数据恢复对象

普通单例如果实现了 `Serializable`，Java 原生反序列化默认可能恢复出另一个对象。可以在该类中声明下面的方法，让反序列化返回已有实例。

```java
private Object readResolve() {
    return getInstance();
}
```

`readResolve()` 替换的是返回结果，恢复过程中仍可能创建临时对象。Java 原生反序列化枚举时，按枚举类型和常量名查找已有对象，效果类似 `Enum.valueOf(Service.class, "INSTANCE")`。这条规则只针对 Java 原生序列化机制。

## Kotlin 单例与共享范围

Kotlin 的 `object` 声明在首次访问时线程安全地初始化。需要让某个属性比单例本身更晚创建时，可以用 [by lazy 属性委托](<Kotlin 基础语法与 Swift 对照.md#属性委托by-与-lazy>)。

```kotlin
object Cache {
    val entries by lazy { mutableMapOf<String, Int>() }
}
```

在 JVM 上，默认的 `lazy` 使用 `LazyThreadSafetyMode.SYNCHRONIZED`，首次成功初始化后复用结果。这个保证只覆盖属性初始化。两个线程同时把同一个计数从 0 加到 1，各自写回 1，最终可能只有 1。对共享数据的更新仍需单独同步。

**唯一性有范围。** 同一进程中，运行时类型由类的二进制名称和定义它的类加载器共同确定。两个加载器各自定义同名类时，各有一份静态字段。如果它们都委托同一加载器取得同一个类，仍然共享这份字段。

Android 的启动类加载器（`BootClassLoader`）负责核心类，`PathClassLoader` 常用于加载已安装应用的代码，`DexClassLoader` 可用于动态加载含 DEX 字节码的文件。即使应用代码相同，不同进程也各有自己的内存和单例。要让多个进程访问同一份状态，可以让一个进程管理数据，其他进程通过 `ContentProvider` 或 AIDL 定义的跨进程接口访问。
