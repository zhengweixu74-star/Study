# Java 接口、Lambda 与动态代理

[返回笔记目录](../README.md)

调用 `proxy.rotate(90)` 时，谁接收了数字 `90`，谁决定是否执行旋转？Java 可以在运行时创建一个实现指定接口的对象，把每次调用交给一段处理逻辑。理解这段代码需要分清接口约定、Lambda 捕获的值和本次调用传入的参数。

## 本文目录

- [接口与抽象方法](#接口与抽象方法)
- [函数式接口与 Lambda](#函数式接口与-lambda)
- [局部变量捕获与 final](#局部变量捕获与-final)
- [Class、Method 与反射调用](#classmethod-与反射调用)
- [用 Proxy 创建代理对象](#用-proxy-创建代理对象)
- [一次调用中的两个 invoke](#一次调用中的两个-invoke)

## 接口与抽象方法

接口（`interface`）约定调用方能使用哪些操作，类似 Swift 的 `protocol`。抽象方法声明方法名、参数和返回类型，具体实现由实现方提供。下面两个接口方法都隐含 `public abstract`，声明以分号结束。实现类写下 `public void export() {}` 时已经提供了方法体，只是执行时什么也不做。

```java
interface ImageService {
    void rotate(int angle);
    void export();
}

final class RealImageService implements ImageService {
    @Override
    public void rotate(int angle) {
        System.out.println("旋转 " + angle + " 度");
    }

    @Override
    public void export() {
        System.out.println("导出图片");
    }
}
```

`implements` 表示类实现接口，`@Override` 让编译器检查方法是否正确实现或重写了已有方法。`void` 表示无返回值。执行 `ImageService service = new RealImageService();` 时，左边的接口类型限定可调用的操作，右边的 `new` 创建实际执行这些操作的实例。

抽象类也能声明抽象方法，例如 `abstract class Exporter { public abstract void export(); }`。抽象类不能直接实例化，可以同时保存实例状态并提供已实现的方法。子类用 `extends` 继承它，具体子类必须补齐仍未实现的抽象方法。

## 函数式接口与 Lambda

函数式接口只要求实现一个逻辑上的抽象方法。Java 可以根据这个唯一的方法确定 Lambda 表达式的参数和返回类型。带方法体的 `default` 方法和静态方法不增加抽象方法数量。与 `Object` 的公开实例方法签名相同的声明也不计入，继承来的等价声明可以合并。声明为 `sealed` 的密封接口不能作为函数式接口。

```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}
```

`@FunctionalInterface` 可省略。加上它后，如果再声明一个独立的抽象方法，编译器会在接口定义处报错。下面两种写法都给 `calculate` 提供了加法实现。

```java
Calculator first = new Calculator() {
    @Override
    public int calculate(int a, int b) {
        return a + b;
    }
};
Calculator second = (a, b) -> a + b;
System.out.println(second.calculate(3, 5)); // 8
```

第一种写法定义了一个没有显式类名的实现类，并立即创建实例。第二种写法中，`->` 左侧是形参，右侧表达式的结果作为返回值。编译器从左侧的 `Calculator` 推断两个参数和返回值都是 `int`。Swift 可以直接写 `let add: (Int, Int) -> Int = { a, b in a + b }`，用 `add(3, 5)` 调用。

前面的 `ImageService` 有两个独立的抽象方法，一个 Lambda 无法同时实现它们。动态代理用 Lambda 实现的是负责接收调用的 `InvocationHandler`，该接口只要求实现 `invoke`。

## 局部变量捕获与 final

Lambda 使用外层方法的局部变量时，会保留创建 Lambda 时该变量的值，这叫捕获。下面的 `Runnable` 是 Java 内置的函数式接口，唯一的抽象方法是无参数、无返回值的 `run()`。

```java
static Runnable makeTask(int angle) {
    return () -> System.out.println(angle);
}
```

调用 `Runnable task = makeTask(90);` 时只创建任务。即便 `makeTask` 已经返回，之后执行 `task.run()` 仍然会打印 `90`。此时使用的是捕获的值，无须访问已结束的方法调用中的局部存储。

Java 要求被捕获的局部变量或参数是 `final`，或者满足“事实上的 final”（`effectively final`）。对于声明时就初始化的局部变量，后者意味着即使没写 `final`，后续也没有重新赋值、自增或自减。即使只在同一个线程执行，也要遵守这条编译规则。

```java
int angle = 90;
Runnable task = () -> System.out.println(angle);
// angle = 180;  // 取消注释后，Lambda 对 angle 的捕获编译不通过
task.run();
```

如果允许重新赋值，外层变量的新值和 Lambda 已捕获的旧值就可能不同。另一种语言设计是让双方共享可变存储，这又会引入并发读写问题。Java 限制局部变量的重新赋值，Swift 闭包则可以共享外层变量的存储，详见 [Swift 默认捕获与捕获列表](<Swift 基础语法与类型系统.md#默认捕获与捕获列表>)。

**引用固定，实例仍可变化。** 对象变量中保存的是引用，捕获时复制的也是这个引用。以下示例使用 `java.util.concurrent.atomic.AtomicInteger`，它把读取、加一和写回合成一次不可分割的更新。

```java
final AtomicInteger count = new AtomicInteger(0);
Runnable increment = () -> count.incrementAndGet();
increment.run();
increment.run();
System.out.println(count.get()); // 2
```

外部和 Lambda 都指向同一个计数器。让 `count` 改为指向另一个计数器会违反 `final` 约束，更新现有计数器的数值则允许。这里自增的原子性由 `incrementAndGet()` 提供，`final` 本身不保证对象的线程安全。

## Class、Method 与反射调用

反射允许程序在运行时获取类型和方法信息，并据此调用方法。`ImageService.class` 是描述接口的 `Class<ImageService>` 对象，类似 Swift 用 `.self` 表示类型。`new RealImageService()` 才创建处理图片的实例。

下面的片段用到 `java.lang.reflect.Method`，假设所在方法声明了 `throws ReflectiveOperationException`，允许向调用方传递反射相关的受检异常。受检异常是编译器要求代码捕获处理或在方法声明中列出的异常。

```java
ImageService realService = new RealImageService();
Method rotate = ImageService.class.getMethod("rotate", int.class);
Object result = rotate.invoke(realService, 90);
```

`getMethod` 用方法名和形参类型定位公开方法，`int.class` 指定参数是基本类型 `int`。得到的 `Method` 描述要执行的操作，`invoke` 的第一个参数指定在哪个实例上执行，后续参数才是业务实参。结果与直接调用 `realService.rotate(90)` 一样，打印“旋转 90 度”。由于方法返回类型是 `void`，反射调用的结果为 `null`。

## 用 Proxy 创建代理对象

[代理模式与访问控制](<../engineering/设计模式与 Swift 实践.md#代理模式与访问控制>)讨论代理何时转发请求。JDK 动态代理在运行时生成或复用实现指定接口的代理类，把接口调用交给 `InvocationHandler` 处理。下面沿用前面的 `ImageService`，用布尔参数简化导出权限，创建时传入的权限在这个代理的生命周期内保持不变。

```java
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Proxy;

final class ImageServices {
    static ImageService create(ImageService realService, boolean canExport) {
        InvocationHandler handler = (proxyObject, method, args) -> {
            System.out.println(method.getName());
            if ("export".equals(method.getName()) && !canExport) {
                throw new SecurityException("没有导出权限");
            }
            try {
                return method.invoke(realService, args);
            } catch (InvocationTargetException e) {
                throw e.getCause();
            }
        };

        return (ImageService) Proxy.newProxyInstance(
            ImageService.class.getClassLoader(),
            new Class<?>[]{ImageService.class},
            handler
        );
    }
}
```

`newProxyInstance` 的三个实参分别指定谁来定义代理类、代理类实现哪些接口、谁处理调用。类加载器负责加载和定义类，这里使用能看到 `ImageService` 的接口类加载器。`Class<?>` 表示具体类型未知的类型对象，`new Class<?>[]{ImageService.class}` 创建只包含一个接口的数组。使用数组是因为一个代理类可以实现多个接口。

该方法声明返回 `Object`，所以用 `(ImageService)` 将返回值转换成接口类型。真实对象并未传给 `newProxyInstance`。处理器通过 Lambda 捕获了 `realService` 和 `canExport`，创建代理时不会执行旋转或导出。

## 一次调用中的两个 invoke

```java
ImageService proxy = ImageServices.create(new RealImageService(), false);
proxy.rotate(90); // 先打印 rotate，再打印 旋转 90 度
proxy.export();   // 打印 export，随后抛出 SecurityException
```

**第一步由代理调用处理器。** 运行时生成的 `rotate` 方法将调用交给 `InvocationHandler.invoke(proxyObject, method, args)`。其中 `proxyObject` 就是外部的 `proxy`，`method` 描述 `rotate(int)`，`args` 是只有一个元素的 `Object[]`。基本类型的 `90` 被包装成 `Integer` 放入数组。调用无参数的 `export()` 时，`args` 为 `null`。

**第二步由处理器决定是否调用目标。** 旋转请求通过检查，`Method.invoke(realService, args)` 在真实对象上执行旋转。若把接收者写成 `proxyObject`，同一次旋转又会进入处理器，反复递归直至栈溢出。导出请求则在权限检查处抛错，真实对象的 `export()` 一次也没有执行。

真实方法抛出的异常会被反射包装成 `InvocationTargetException`，示例取出原始异常再抛出。若处理器抛出接口方法未允许的受检异常，代理还会将其包装为 `UndeclaredThrowableException`。示例只演示业务方法，实际使用时还需考虑代理的 `equals`、`hashCode` 和 `toString`，它们也会进入处理器。

处理器也可以直接构造返回值。例如 Retrofit 的接口方法 `Call<User> getUser(int id)` 配合 HTTP 注解使用时，处理器可根据方法信息和实参 `123` 构造请求调用对象。此时无需手写一个实现 `getUser` 的业务类，返回调用对象也不代表网络请求已经完成。
