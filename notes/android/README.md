# Android 应用开发

[返回笔记目录](../README.md)

| 文档 | 内容范围 |
| --- | --- |
| [Android 系统分层与应用启动](<Android 系统分层与应用启动.md>) | 系统分层、ART 与 DEX、字节码与机器码、NDK 与 .so、Java 层、native 层与 JNI、AOT 与 JIT、ART 的堆与 GC 触发时机、ART／Dalvik／JVM、进程与 UID 沙盒、Zygote 与 system_server、Binder、冷启动流程、Application 与系统创建 Activity |
| [Android 工程结构、依赖库与安装包](<Android 工程结构、依赖库与安装包.md>) | 工程目录与 iOS 对照、API level 与 minSdk、AndroidX、Support Library 与 Jetpack、库／包名／依赖的区别、构建变体、APK 内容、AAB、R8 压缩与混淆 |
| [Android 资源与 R 类](<Android 资源与 R 类.md>) | 资源 ID 与命名规则、XML 与代码引用、findViewById 的查找范围、资源限定符、多语言、多模块中的 R 类 |
| [Android 应用组件、Context 与权限](<Android 应用组件、Context 与权限.md>) | 四种应用组件、后台的两种含义、Service 的线程与启动方式、进程优先级与后台限制、前台 Service 与常驻通知、前台 Service 类型、WorkManager、BroadcastReceiver、ContentProvider、Context 与 Application、普通权限与运行时权限 |
| [Activity、Fragment 与页面组织](<Activity、Fragment 与页面组织.md>) | Activity 与 Fragment 的职责、宿主和窗口、Activity 与 Window、DecorView 的持有关系、窗口的显示／输入／窗口规则、页面组合、创建 Fragment 并放进 Activity、清单声明、启动流程、显式与隐式 Intent、页面参数与 Parcelable、任务栈与启动模式、启动 flag、复用实例时用 onNewIntent 接收新 Intent、外部入口打开内页后的返回目标、页面用 Activity 还是 Fragment、UIViewController 对照 |
| [Android 页面生命周期与状态保存](<Android 页面生命周期与状态保存.md>) | Activity 的基本回调与页面跳转时的回调顺序、配置变化与重建、configChanges、Jetpack ViewModel、ViewModelStore 与 by viewModels()、进程结束后的状态恢复、onSaveInstanceState 与 Bundle、SavedStateHandle、Fragment 实例与视图的生命周期、Fragment 中协程使用 viewLifecycleOwner.lifecycleScope |
| [Android 主线程、Handler 与 ANR](<Android 主线程、Handler 与 ANR.md>) | 主线程规则、Looper、MessageQueue 与 Handler、用 Handler 回到主线程、msg.target 与 dispatchMessage 的处理优先级、Dispatchers.Main 与 Dispatchers.Main.immediate、消息循环为什么不退出、忙等与阻塞等待、nativePollOnce 与 epoll_wait 休眠、enqueueMessage 与 eventfd 唤醒、同步屏障与异步消息、ViewRootImpl 用屏障保证绘制、单条消息执行过久导致的卡顿、ANR 与阈值 |
| [ViewModel 状态暴露与页面收集：StateFlow 与 repeatOnLifecycle](<ViewModel 状态暴露与页面收集.md>) | StateFlow 与 MutableStateFlow、私有可变与公开只读状态、viewModelScope 与 Dispatchers.IO、lifecycleScope 与 repeatOnLifecycle、页面不可见时停止收集、LiveData 与 StateFlow |
| [Android View、ViewGroup 与 XML 布局](<Android View、ViewGroup 与 XML 布局.md>) | View 与 ViewGroup 的职责、容器嵌套、常见布局容器及与 UIKit 的对照、XML 布局、Jetpack Compose、px、dp 与 sp、DisplayMetrics、布局预览的示例数据 |
| [Android View 绘制流程与屏幕刷新](<Android View 绘制流程与屏幕刷新.md>) | 测量、布局与绘制、MeasureSpec、requestLayout 与 invalidate、硬件加速与 RenderNode、属性修改的开销、滚动偏移与 scrollTo／scrollBy、屏幕坐标与目标滚动位置、VSYNC 与 Choreographer、ViewRootImpl 与同步屏障、掉帧 |
| [Android 触摸事件与 View 事件处理](<Android 触摸事件与 View 事件处理.md>) | MotionEvent 与触摸序列、ACTION_DOWN、监听器返回值、OnTouchListener 与 onTouchEvent 的调用关系、取消处理、ViewGroup 拦截事件、一次触摸的完整分发路径、onInterceptTouchEvent 与 onTouchEvent 的分工、UIKit 对照 |
| [Android 列表复用：ListView、RecyclerView 与 ViewHolder](<Android 列表复用.md>) | ListView 与 RecyclerView、Adapter 与 UITableViewDataSource 对照、ViewHolder、创建与绑定流程、复用与逐条 addView 的开销对比、viewType 与多种列表项布局、局部更新、ListAdapter、提交数据与行 View 创建的时机、RecyclerView 滚动的回收／填充／平移、四级缓存（Scrap、mCachedViews、ViewCacheExtension、RecycledViewPool）、Scrap 与 mCachedViews 的差别、缓存中 ViewHolder 持有的图片、scrollToPositionWithOffset 与位置修正、滚动状态、smoothScrollToPosition 与 LinearSmoothScroller |
| [ValueAnimator、插值器与滚动动画](<ValueAnimator、插值器与滚动动画.md>) | 每帧执行顺序、插值器与动画进度、动画值、TypeEvaluator 与颜色渐变、滚动距离与取消行为、AnimationHandler 与运行中动画的引用、cancel 与 CADisplayLink.invalidate 对照、ValueAnimator／ObjectAnimator／ViewPropertyAnimator 的区别与性能 |
| [Android 内存泄漏与 OOM](<Android 内存泄漏与 OOM.md>) | 可达引用链与泄漏、常见泄漏场景与修正（含未取消的无限动画）、Handler 泄漏的两种修正与 WeakReference、LeakCanary、OOM 与 Java 堆、Bitmap 内存计算 |
