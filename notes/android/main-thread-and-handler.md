# Android 主线程、Handler 与 ANR

[返回 Android 分类目录](README.md)

本文说明 Android 主线程的规则、主线程如何靠消息循环运行、Handler 如何把代码投递到指定线程、协程如何回到主线程、消息循环如何休眠与唤醒、同步屏障如何让绘制消息优先执行，以及消息执行过久时出现的卡顿与 ANR。

## 主线程规则

主线程是 App 进程启动时创建的第一个线程，也叫 UI 线程。Android 只允许主线程修改 View，这条规则和 iOS 只允许主线程修改 UIView 相同。

主线程同时负责处理触摸、绘制界面和执行生命周期回调。主线程执行耗时工作时，这些工作都要排队等待，界面就会卡住。所以网络请求、读写大文件、解码大图要放到子线程执行，执行完再回到主线程更新 View。

Android 在主线程发起网络请求时直接抛出 `NetworkOnMainThreadException`，App 崩溃。iOS 不会因为在主线程发网络请求而崩溃。

## Looper、MessageQueue 与 Handler

Android 主线程靠消息循环运行：主线程不断从消息队列取出一条消息，执行，再取下一条。用户点击、界面绘制、生命周期回调，都是队列中的一条条消息。消息循环的思路与 iOS 的 RunLoop 相同，RunLoop 见[RunLoop、Timer 与 CADisplayLink](../ios/runloop-timer-and-displaylink.md)。

| 对象 | 职责 |
| --- | --- |
| `Message` | 一条待执行的消息，记录执行时间、要执行的代码或数据，以及处理这条消息的 Handler |
| `MessageQueue` | 按执行时间排序的消息队列 |
| `Looper` | 绑定在一个线程上，在线程中不断从 `MessageQueue` 取出到期的消息，交给消息记录的 Handler 处理 |
| `Handler` | 向某个 Looper 的 `MessageQueue` 投递消息；Looper 取出消息后，在 Looper 所在线程上调用 Handler 处理消息 |

App 进程启动时，`ActivityThread.main()` 为主线程创建 Looper，并调用 `Looper.loop()` 进入消息循环，见[Android 系统分层与应用启动](system-architecture-and-app-launch.md)。子线程默认没有 Looper，需要时调用 `Looper.prepare()` 创建。

## 用 Handler 回到主线程

```kotlin
val mainHandler = Handler(Looper.getMainLooper())   // 向主线程消息队列投递消息的 Handler

thread {                                            // 创建并启动一个子线程
    val text = loadFromDisk()                       // 子线程读磁盘，主线程继续处理其他消息
    mainHandler.post { titleView.text = text }      // 把更新界面的代码投递到主线程
}
```

执行顺序：

1. 子线程调用 `mainHandler.post {}`。
2. `mainHandler` 把代码块包装成一个 `Message`，放进主线程的 `MessageQueue`。
3. 主线程的 Looper 取出这个 `Message`。
4. 主线程执行代码块，修改 `titleView`。

`mainHandler.post {}` 的作用相当于 iOS 的 `DispatchQueue.main.async {}`。`Handler.postDelayed(代码块, 1000)` 把消息的执行时间设为 1 秒后，Looper 到时间才取出这条消息。

## Looper 把消息交还给 Handler：msg.target.dispatchMessage

Handler 投递消息时，把自己记录在 `Message` 的 `target` 字段中：

```java
msg.target = this;                  // this 是投递消息的 Handler
queue.enqueueMessage(msg, when);
```

`Looper.loop()` 的核心循环（简化）：

```java
for (;;) {
    Message msg = queue.next();         // 取下一条到期消息；没有消息时线程休眠
    msg.target.dispatchMessage(msg);    // 交给投递这条消息的 Handler 处理
    msg.recycleUnchecked();             // 回收 Message 对象供以后复用
}
```

`msg.target.dispatchMessage(msg)` 在 `Looper.loop()` 所在的线程上执行。主线程的 Looper 在主线程循环，所以子线程投递的代码最终在主线程执行，Handler 由此完成线程切换。

`dispatchMessage()` 按固定优先级选择处理消息的代码：

```java
public void dispatchMessage(Message msg) {
    if (msg.callback != null) {               // ① post(Runnable) 投递的代码块
        msg.callback.run();
    } else {
        if (mCallback != null) {              // ② 创建 Handler 时传入的 Callback
            if (mCallback.handleMessage(msg)) {
                return;                       //    Callback 返回 true 表示已处理完
            }
        }
        handleMessage(msg);                   // ③ Handler 子类重写的 handleMessage()
    }
}
```

| 优先级 | 投递方式 | 处理代码的位置 |
| --- | --- | --- |
| ① | `handler.post { ... }` | `post` 传入的代码块，保存在 `msg.callback` 中 |
| ② | `handler.sendMessage(msg)` | 创建 Handler 时传入的 `Handler.Callback` |
| ③ | `handler.sendMessage(msg)` | 继承 Handler 并重写的 `handleMessage()` |

`sendMessage()` 投递的消息通常用 `msg.what` 区分类型。例如 `handler.sendEmptyMessage(1)` 投递一条 `what` 为 1 的空消息，主线程稍后在 `handleMessage()` 中按 `msg.what` 执行对应的分支。

## 协程回到主线程：Dispatchers.Main 与 Dispatchers.Main.immediate

调度器决定协程在哪个线程上执行，以及怎样把协程交给这个线程。协程的基本概念见[Kotlin 协程与 suspend](../language/kotlin-coroutines-and-suspend.md)。Android 提供两个主线程调度器：

| 调度器 | 协程需要开始或继续执行时 |
| --- | --- |
| `Dispatchers.Main` | 不论当前在哪个线程，都通过主线程的 Handler 把任务投递到主线程 `MessageQueue` 的末尾，排队等待执行 |
| `Dispatchers.Main.immediate` | 先判断当前线程：已经在主线程时，不投递，当场执行；在其他线程时，与 `Dispatchers.Main` 一样投递到主线程的消息队列 |

两者只在调用方已经位于主线程时表现不同。下面在按钮的点击回调中启动协程，点击回调本身运行在主线程：

```kotlin
button.setOnClickListener {
    println("1 点击回调开始")
    lifecycleScope.launch(Dispatchers.Main) {
        println("协程开始")
    }
    println("2 点击回调结束")
}
```

1. 主线程执行点击回调，打印“1 点击回调开始”。
2. `launch` 把协程代码投递到主线程消息队列的末尾，然后立即返回。
3. 主线程继续执行点击回调，打印“2 点击回调结束”，点击回调结束。
4. Looper 取出排队的协程任务，打印“协程开始”。

输出顺序是：1 点击回调开始 → 2 点击回调结束 → 协程开始。

把 `Dispatchers.Main` 换成 `Dispatchers.Main.immediate` 后，第 2 步发现当前已在主线程，当场执行协程代码，直到协程结束或第一次挂起才返回。输出顺序变为：1 点击回调开始 → 协程开始 → 2 点击回调结束。

与 iOS 对照：`Dispatchers.Main` 相当于 `DispatchQueue.main.async {}`，即使已在主线程也排队执行。`Dispatchers.Main.immediate` 相当于下面的判断：

```swift
if Thread.isMainThread {
    work()                                    // 已在主线程：当场执行
} else {
    DispatchQueue.main.async(execute: work)   // 不在主线程：排队执行
}
```

`lifecycleScope` 和 `viewModelScope` 默认使用 `Dispatchers.Main.immediate`，所以在这两个作用域中调用 `launch(Dispatchers.Main.immediate)` 与省略调度器参数效果相同。两个作用域的用法见[ViewModel 状态暴露与页面收集](stateflow-and-lifecycle-collection.md)。

## 消息循环的休眠与唤醒

### 主线程为什么一直循环

线程执行完入口代码就结束。主线程的入口是 `ActivityThread.main()`，这个方法的最后一步调用 `Looper.loop()`（简化）：

```java
public static void main(String[] args) {
    Looper.prepareMainLooper();   // 为主线程创建 Looper 和 MessageQueue
    // ... 创建 ActivityThread，与系统服务建立通信 ...
    Looper.loop();                // 进入消息循环，正常情况下不返回
    throw new RuntimeException("Main thread loop unexpectedly exited");
}
```

`main()` 返回意味着主线程结束，App 进程随之退出。App 要持续响应触摸、绘制和生命周期回调，所以 `Looper.loop()` 写成不会主动退出的循环。

循环只有在空闲时让线程休眠，才不会耗电。线程等待事件有两种方式：

- 忙等：线程在循环中反复检查有没有新消息，CPU 一直被占用。
- 阻塞等待：线程请求内核让自己休眠，有新消息时再由内核唤醒，休眠期间不占用 CPU。

`Looper` 采用阻塞等待，底层使用 Linux 的 epoll。epoll 是让一个线程同时等待多个文件描述符（fd）上事件的系统调用；fd 是内核分配给进程、代表文件或管道等资源的整数编号。两者的详细说明见[文件描述符、管道与 epoll](../operating-systems/file-descriptors-pipes-and-epoll.md)。

### 休眠：nativePollOnce 与 epoll_wait

`MessageQueue` 在 native 层创建了一个 epoll 实例，并让这个实例监视一个专门用于唤醒的 eventfd。native 层指用 C/C++ 编写、编译成机器码的代码，见[Java 层、native 层与 JNI](system-architecture-and-app-launch.md#java-层native-层与-jni)；eventfd 是内核提供、以 fd 形式使用的计数器。

`MessageQueue.next()` 没有可取的消息时，调用 native 方法 `nativePollOnce(ptr, timeoutMillis)`：

```text
MessageQueue.next()
  → nativePollOnce(ptr, timeoutMillis)      Java 层通过 JNI 进入 C++
  → C++ Looper::pollOnce(timeoutMillis)
  → epoll_wait(..., timeoutMillis)          主线程阻塞休眠
```

`nativePollOnce` 在 native 层用 epoll 等待一轮事件：有 fd 就绪、被唤醒或超时，就返回一次，再由 `next()` 重新检查队列。`timeoutMillis` 由队列状态决定：

| 队列状态 | `timeoutMillis` | 结果 |
| --- | --- | --- |
| 队列为空 | -1 | 一直休眠，直到被唤醒 |
| 队首消息 2 秒后才到期，例如 `postDelayed(r, 2000)` | 2000 | 最多休眠 2 秒，到期后自动醒来处理 |

### 唤醒：enqueueMessage 与 nativeWake

其他线程调用 `handler.sendMessage(msg)` 后，主线程按以下步骤被唤醒：

1. `MessageQueue.enqueueMessage()` 按执行时间把 `msg` 插入队列。
2. 主线程正在休眠，并且新消息需要比当前等待的时间更早处理时，`enqueueMessage()` 调用 `nativeWake()`。
3. `nativeWake()` 向唤醒用的 eventfd 写入数据。早期版本用管道实现同样的唤醒，管道是内核提供的单向字节通道。
4. epoll 发现 eventfd 可读，`epoll_wait` 返回，主线程醒来。
5. `next()` 取出 `msg`，`Looper` 交给 `msg.target` 处理。
6. 队列再次没有可取的消息时，主线程重新进入 `epoll_wait`。

触摸事件也通过 fd 唤醒主线程。系统通过一个 socket 把触摸事件送到 App，这个 socket 的 fd 同样注册在主线程的 epoll 实例上，所以用户触摸屏幕时主线程会被唤醒。

所以消息循环在没有消息时处于休眠状态，循环本身不会造成卡顿；卡顿和 ANR 来自某一条消息执行太久，见下文[消息执行过久：卡顿与 ANR](#消息执行过久卡顿与-anr)。

iOS 主线程的 RunLoop 采用相同的思路，空闲时阻塞在 `mach_msg` 调用上等待 Mach 端口消息，见[RunLoop 与运行模式](../ios/runloop-timer-and-displaylink.md#runloop-与运行模式)。

## 同步屏障与异步消息

同步屏障让绘制相关的消息越过队列中的普通消息先执行。没有同步屏障时，绘制消息可能被普通消息拖后。例如队列中依次排着普通任务 A、B、C 和一条绘制消息，A、B、C 各耗时 8 ms，绘制消息要等 24 ms 才能执行，超过一帧的 16.6 ms，这一帧就会错过刷新。

### 三种消息

| 消息类型 | 产生方式 | 特征 |
| --- | --- | --- |
| 同步消息 | `handler.sendMessage()`、`handler.post()` 默认投递的消息 | `target` 指向投递消息的 Handler |
| 异步消息 | 调用 `msg.setAsynchronous(true)` 标记的消息 | `target` 指向 Handler，`isAsynchronous()` 返回 `true` |
| 屏障消息 | 调用 `MessageQueue.postSyncBarrier()` 插入 | `target` 为 `null` |

同步消息和异步消息都要交给某个 Handler 处理，所以 `target` 一定有值；`target` 为 `null` 的消息不交给任何 Handler，`MessageQueue` 用这一点识别屏障。

异步消息同样在 Looper 所在的线程执行，“异步”只是允许消息越过屏障的标记。

### next() 遇到屏障时的取消息规则

`MessageQueue.next()` 取消息时先检查队首（简化）：

```java
Message msg = mMessages;                     // mMessages 是队首消息
if (msg != null && msg.target == null) {     // 队首是屏障
    do {                                     // 沿链表向后跳过同步消息
        prevMsg = msg;
        msg = msg.next;
    } while (msg != null && !msg.isAsynchronous());
}
// msg 是找到的第一条异步消息；没有异步消息时 msg 为 null，线程进入休眠
```

- 屏障和普通消息一样按插入时间排进队列，只影响排在屏障后面的同步消息。
- 屏障位于队首时，`next()` 只取异步消息。
- 屏障后面没有异步消息时，即使同步消息已经到期，线程也继续休眠。
- 屏障一直留在队列中，直到有代码调用 `removeSyncBarrier(token)`。`token` 是 `postSyncBarrier()` 返回的编号，用来指定删除哪个屏障。

### ViewRootImpl 用屏障保证绘制

`ViewRootImpl` 是连接窗口与 View 树的系统对象，负责发起 View 树的测量、布局和绘制。VSYNC 是屏幕每次准备刷新时发出的同步信号；`Choreographer` 是收到 VSYNC 后在主线程执行每一帧工作的系统对象，两者见[VSYNC 与 Choreographer](view-drawing-and-frame-refresh.md#vsync-与-choreographer)。

View 调用 `invalidate()` 或 `requestLayout()` 后，请求最终交给 `ViewRootImpl.scheduleTraversals()`（简化）：

```java
void scheduleTraversals() {
    if (!mTraversalScheduled) {
        mTraversalScheduled = true;
        // 向主线程消息队列插入屏障，保存屏障编号
        mTraversalBarrier = mHandler.getLooper().getQueue().postSyncBarrier();
        // 向 Choreographer 登记遍历任务，并请求下一次 VSYNC
        mChoreographer.postCallback(Choreographer.CALLBACK_TRAVERSAL, mTraversalRunnable, null);
    }
}

void doTraversal() {                         // mTraversalRunnable 执行的方法
    mTraversalScheduled = false;
    mHandler.getLooper().getQueue().removeSyncBarrier(mTraversalBarrier);  // 删除屏障
    performTraversals();                     // 测量 → 布局 → 绘制
}
```

执行顺序：

```text
0 ms   invalidate() → scheduleTraversals() 插入屏障
       队列：[屏障] [普通任务A] [普通任务B] [普通任务C]
5 ms   VSYNC 到达，Choreographer 向主线程发送一条异步消息
       队列：[屏障] [普通任务A] [普通任务B] [普通任务C] [异步消息]
       next() 跳过 A、B、C，取出异步消息
5 ms   Choreographer.doFrame() 执行遍历回调 → doTraversal() 删除屏障并开始测量、布局、绘制
12 ms  绘制完成，A、B、C 按原顺序执行
```

### 使用限制

- `postSyncBarrier()` 和 `removeSyncBarrier()` 是隐藏 API，由系统框架调用。App 可以发送异步消息，例如调用 `msg.setAsynchronous(true)`，或用 `Handler.createAsync(looper)` 创建只发送异步消息的 Handler。
- 插入屏障后必须删除。屏障一直留在队首时，后面的同步消息都不会执行，界面表现为点击无响应。

## 消息执行过久：卡顿与 ANR

主线程一次只处理一条消息。某条消息执行太久，排在后面的绘制消息和输入事件都要等待。例如 `onClick()` 在主线程读取大文件，耗时 3 秒：

```text
0 ms      用户点击按钮，主线程开始执行 onClick()
16 ms     VSYNC 到达，绘制消息排队等待，画面停在上一帧
...       用户再次触摸屏幕，触摸事件排队等待
3000 ms   onClick() 结束，主线程才开始处理积压的绘制消息和触摸事件
```

绘制消息不能在一帧内执行，屏幕继续显示上一帧，用户看到掉帧，即卡顿，见[VSYNC 与 Choreographer](view-drawing-and-frame-refresh.md#vsync-与-choreographer)。积压超过系统阈值时，系统判定 ANR。

ANR（Application Not Responding，应用无响应）是系统检测到 App 长时间没有完成某项必须及时完成的工作时，弹出的“应用无响应”对话框。用户可以选择等待或关闭 App。iOS 中相近的机制是 watchdog 结束长时间卡死的 App。

AOSP（Android 开源项目）中常见的默认阈值：

| 场景 | 阈值 |
| --- | --- |
| 输入事件（触摸、按键）没有处理完 | 5 秒 |
| 前台广播的 `onReceive()` 没有执行完 | 10 秒 |
| 前台 Service 的生命周期方法没有执行完 | 20 秒 |

这些工作都在主线程执行，所以 ANR 的直接原因通常是主线程被阻塞：主线程在做耗时计算或磁盘读写，或者主线程在等待锁、等待其他线程的结果。

Handler 持有页面导致的内存泄漏见[Android 内存泄漏与 OOM](memory-leaks-and-oom.md)。
