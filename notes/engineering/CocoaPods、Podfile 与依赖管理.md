# CocoaPods、Podfile 与依赖管理

[返回笔记目录](../README.md)

## 本文目录

- [工具与配置文件的职责](#工具与配置文件的职责)
- [Podfile 的 Ruby 代码与对象上下文](#podfile-的-ruby-代码与对象上下文)
- [依赖声明与版本范围](#依赖声明与版本范围)
- [podspec：源码、二进制与资源](#podspec源码二进制与资源)
- [subspec：Pod 内部的子模块](#subspecpod-内部的子模块)
- [podspec 的编译设置](#podspec-的编译设置)
- [公共 Specs 仓库、trunk 与 CDN](#公共-specs-仓库trunk-与-cdn)
- [依赖来源：Specs 仓库与外部来源](#依赖来源specs-仓库与外部来源)
- [Molinillo 解析依赖与 Xcodeproj 集成工程](#molinillo-解析依赖与-xcodeproj-集成工程)
- [Podfile.lock 与安装、更新](#podfilelock-与安装更新)
- [YAML 与锁文件中的数据](#yaml-与锁文件中的数据)
- [Gemfile 与 Ruby 工具版本](#gemfile-与-ruby-工具版本)
- [用 Python 读取 Podfile](#用-python-读取-podfile)

## 工具与配置文件的职责

CocoaPods 是用于管理 iOS 等 Apple 平台项目依赖的工具，主要使用 Ruby 实现。依赖是项目或某个库需要使用的其他库；应用在 Podfile 中直接声明的库是直接依赖，这些库继续需要的其他库是间接依赖。CocoaPods 负责确定依赖版本、获取依赖并配置 Xcode 工程。

| 文件 | 管理的内容 |
| --- | --- |
| `Podfile` | 应用各个 target 需要哪些 pod，以及允许的版本、来源和集成配置 |
| `Podfile.lock` | CocoaPods 已确定的依赖版本及相关记录 |
| podspec | 一个库自身的名称、版本、源码范围、资源和依赖，由库作者编写 |
| `Gemfile` | 当前开发环境需要哪些 Ruby 软件包及版本要求，例如 CocoaPods 工具 |
| `Gemfile.lock` | Bundler 已确定的 Ruby 软件包版本及相关记录 |

target 是 Xcode 中描述一个构建目标及其配置的单位，例如一个应用或测试目标。Podfile 中的 target 声明用于组织该目标的依赖配置。podspec 的字段见下文 [podspec：源码、二进制与资源](#podspec源码二进制与资源)。

## Podfile 的 Ruby 代码与对象上下文

Podfile 是可执行的 Ruby 代码。CocoaPods 在 Ruby 上提供了面向依赖配置的专用写法，称为 DSL（领域专用语言）：通过 `target`、`pod` 等方法表达配置，同时仍可以使用 Ruby 变量、条件判断和方法调用。

```ruby
library_name = 'Alamofire'

target 'Demo' do
  if ENV['USE_NETWORK'] == '1'
    pod library_name, '~> 5.9'
  end
end
```

这段代码先把库名保存到 `library_name`。执行 `target 'Demo'` 时，CocoaPods 建立或进入 Demo 对应的依赖配置。随后代码读取进程环境变量 `USE_NETWORK`；只有值恰好为字符串 `'1'` 时，才声明 Demo 使用 Alamofire。变量未设置或值为其他字符串时，本段代码不添加这条声明；Demo 是否还依赖 Alamofire，仍要看其他声明和间接依赖。

`do ... end` 包围的是 Ruby 代码块，调用方把代码块交给 `target` 方法执行。`ENV` 提供当前进程的环境变量。在这个例子中，修改环境变量会改变 Podfile 执行后得到的依赖配置。

`Pod::Podfile` 是 CocoaPods 用来表示整份 Podfile 配置的 Ruby 类，`Pod` 是命名空间，`Podfile` 是类名。CocoaPods 加载一份 Podfile 时，会创建对应的 `Pod::Podfile` 对象，并在该对象作为 `self` 的上下文中执行文件内容。`self` 是省略接收者时方法调用默认作用的对象。文件中的 `target`、`pod` 调用没有写接收者，因此 Ruby 在 `Pod::Podfile` 对象上查找这两个方法，找到的正是 CocoaPods 提供的方法。

整份 Podfile 只对应一个 `Pod::Podfile` 对象。`Pod::Podfile` 对象为每个目标维护一个配置对象 `TargetDefinition`。执行 `target` 代码块时，CocoaPods 把其中每次 `pod` 调用作为一条依赖声明，记录到当前目标的 `TargetDefinition` 中。

```text
一个 Podfile 对应的配置对象
└── Demo 的目标配置
    └── Alamofire 的依赖声明（条件成立时）
```

## 依赖声明与版本范围

`pod library_name, '~> 5.9'` 的作用是记录“当前目标需要 Alamofire，版本应满足这个范围”。执行这一行只记录要求，不下载 Alamofire。CocoaPods 后续结合其他依赖要求，从符合范围的版本中确定一个版本安装。

`~>` 是版本要求运算符。上界由运算符和后面版本号的位数共同决定：

| 写法 | 允许范围 | 示例 |
| --- | --- | --- |
| `'~> 5.9'` | `>= 5.9` 且 `< 6.0` | 允许 `5.9.1`、`5.10.0`，不允许 `6.0.0` |
| `'~> 5.9.0'` | `>= 5.9.0` 且 `< 5.10.0` | 允许 `5.9.1`，不允许 `5.10.0` |
| `'5.9.1'` | 固定为 `5.9.1` | 不自动改为其他版本 |

上表只考虑普通正式版本，预发布版本另有选择规则。`'~> 5.9'` 没有写出 `< 6.0`；按 Ruby 的版本要求规则，`~>` 加上两段版本号 `5.9`，就表示上界为 `< 6.0`。

## podspec：源码、二进制与资源

podspec 是库作者编写的库描述文件，使用 Ruby 语法。podspec 描述库的名称、版本、下载地址、源码或二进制文件、资源、依赖，以及支持的平台和最低系统版本。

```ruby
Pod::Spec.new do |s|
  s.name     = 'AdSDK'
  s.version  = '2.3.5'
  s.platform = :ios, '13.0'
  s.source   = { :http => 'https://example.com/AdSDK-2.3.5.zip' }

  s.vendored_frameworks = 'AdSDK.xcframework'
  s.resource_bundles    = { 'AdSDK' => ['Resources/*'] }
  s.dependency 'AFNetworking', '~> 4.0'
  s.pod_target_xcconfig = { 'OTHER_LDFLAGS' => '-ObjC' }
end
```

`s` 是 podspec 的配置对象。`source` 只说明去哪里下载：开源库通常写 Git 仓库地址和 tag，例如 `{ :git => '仓库地址', :tag => '2.3.5' }`；闭源库通常写 zip 包地址。下载内容中的每个文件做什么用，由下表中的其他字段说明：

| 字段 | 含义 | CocoaPods 的处理 |
| --- | --- | --- |
| `source_files` | 这些文件是源码，例如 `'Sources/**/*.swift'` | 在 Pods 工程中为库建立 target 并编译 |
| `vendored_frameworks`／`vendored_libraries` | 这些文件是已经编译好的 framework 或 `.a` | 不编译，只配置链接；动态库还要复制进 App 包 |
| `resource_bundles` | 这些文件是资源 | 打包成 `.bundle` 放进 App 包 |
| `dependency` | 本库依赖的其他 pod | 一起参与依赖解析和安装 |
| `pod_target_xcconfig` | 本库需要的构建设置 | 写入工程配置，例如自动添加 `-ObjC`；其他编译设置见下文 [podspec 的编译设置](#podspec-的编译设置) |

下载内容中没有被任何字段匹配的文件，例如示例工程和 README，不进入 App。`Sources/**/*.swift` 匹配 `Sources` 目录及其子目录中的 Swift 文件；只有被源码规则匹配到的文件参与编译，修改规则后需要检查实际匹配到的文件集合。

大多数开源 pod 以源码分发，所以 `pod install` 生成的 Pods 工程需要在 Xcode 构建时先编译这些库，再与 App 链接。源码分发让调用方按自己的 CPU 架构、最低系统版本、Debug／Release 配置和编译器版本现场编译，并且可以在库源码中调试。商业闭源 SDK 通常用 `vendored_frameworks` 交付二进制。

## subspec：Pod 内部的子模块

subspec 是 podspec 文件内部的一段声明，描述这个 Pod 的一个子模块。调用方通过 subspec 只集成一个 Pod 的一部分。

```ruby
Pod::Spec.new do |s|
  s.name    = 'ImageKit'
  s.version = '1.2.0'

  s.subspec 'Core' do |ss|
    ss.source_files = 'Core/**/*.swift'
  end

  s.subspec 'GIF' do |ss|
    ss.source_files = 'GIF/**/*.swift'
    ss.frameworks   = 'ImageIO'
    ss.dependency 'ImageKit/Core'
  end

  s.subspec 'WebP' do |ss|
    ss.source_files = 'WebP/**/*.swift'
    ss.dependency 'ImageKit/Core'
    ss.dependency 'libwebp'
  end
end
```

`ImageKit` 是一个 Pod，只有一个 podspec 文件和一个版本号 1.2.0。`Core`、`GIF`、`WebP` 是 `ImageKit` 的三个 subspec。引用 subspec 的写法是“Pod 名/subspec 名”，例如 `ImageKit/GIF`。

| | podspec | subspec |
| --- | --- | --- |
| 形态 | 一个独立文件 | podspec 中的一个 `s.subspec '名字' do ... end` 代码块 |
| 描述对象 | 整个 Pod | Pod 的一部分 |
| 版本号 | 由 `s.version` 声明 | 沿用所属 Pod 的版本号 |
| 可声明的内容 | 名称、版本、下载地址、源码、资源、依赖、编译设置 | 源码、资源、依赖和大部分编译设置 |

顶层 `s` 上声明的源码、依赖和编译设置对每个 subspec 都生效。subspec 能声明哪些编译设置，见下文 [编译设置在 subspec 中的作用范围](#编译设置在-subspec-中的作用范围)。

Podfile 有两种写法选用 subspec：

```ruby
pod 'ImageKit/GIF'                              # 写法一：选用一个 subspec
pod 'ImageKit', :subspecs => ['GIF', 'WebP']    # 写法二：选用多个 subspec
```

采用写法一时，CocoaPods 集成 `GIF` 和 `GIF` 依赖的 `Core`；`WebP` 目录下的源码不参与编译，`libwebp` 也不安装。采用写法二时，CocoaPods 集成 `GIF`、`WebP` 和 `Core`，并安装 `libwebp`。

Podfile 只写 `pod 'ImageKit'` 时，CocoaPods 集成全部 subspec。podspec 用 `s.default_subspecs = 'Core'` 指定默认子集后，`pod 'ImageKit'` 只集成 `Core`。

一个 Pod 被选中的所有 subspec 合并成一个编译目标，产出一个模块。无论选用了哪些 subspec，调用方代码都写 `import ImageKit`。

## podspec 的编译设置

podspec 的编译设置是一组属性，这些属性决定编译器和链接器怎样处理这个 Pod 的源码。

### 语言版本与最低系统版本

| 属性 | 作用 | 示例 |
| --- | --- | --- |
| `swift_version` | 指定用哪个 Swift 语言版本编译这个 Pod | `s.swift_version = '5.0'` |
| `ios.deployment_target` | 指定这个 Pod 支持的最低 iOS 版本 | `s.ios.deployment_target = '13.0'` |

`s.platform = :ios, '13.0'` 同时声明两件事：这个 Pod 只支持 iOS，最低版本是 13.0。`s.ios.deployment_target = '13.0'` 只声明 iOS 上的最低版本，podspec 还可以用 `s.osx.deployment_target` 等属性声明其他平台。

### pod_target_xcconfig 与 user_target_xcconfig

build setting 是 Xcode 的一个键值对，每个键控制编译器或链接器的一个行为，常见的键见 [构建设置与 Debug／Release](<Xcode 工程管理与自动化测试.md#构建设置与-debugrelease>)。`pod_target_xcconfig` 接收一组 build setting，CocoaPods 把这组键值写进这个 Pod 的构建配置。

| 键 | 作用 |
| --- | --- |
| `SWIFT_ACTIVE_COMPILATION_CONDITIONS` | 定义 Swift 条件编译标记，Swift 代码用 `#if 标记名` 判断 |
| `GCC_PREPROCESSOR_DEFINITIONS` | 定义 C 和 Objective-C 的预处理宏，Objective-C 代码用 `#if 宏名` 判断 |
| `OTHER_LDFLAGS` | 给链接器追加参数，例如 `-ObjC`，原因见 [静态库的目标文件提取与代码裁剪](<Xcode 工程管理与自动化测试.md#静态库的目标文件提取与代码裁剪>) |
| `CLANG_ENABLE_OBJC_WEAK` | 允许手动管理引用计数的 Objective-C 文件使用 `__weak` |

一个开关要同时对 Swift 文件和 Objective-C 文件生效时，前两个键成对出现：

```ruby
s.pod_target_xcconfig = {
  'SWIFT_ACTIVE_COMPILATION_CONDITIONS' => '$(inherited) PREMIUM',
  'GCC_PREPROCESSOR_DEFINITIONS'        => '$(inherited) PREMIUM=1'
}
```

这段配置生效后，这个 Pod 的 Swift 文件中 `#if PREMIUM` 分支参与编译，Objective-C 文件中 `#if PREMIUM` 的判断结果为真。`$(inherited)` 表示保留上层配置已有的值，再追加新值；省略 `$(inherited)` 时，新值覆盖上层配置的值。

`user_target_xcconfig` 把 build setting 写进集成这个 Pod 的 App target，影响范围是整个 App。两个 Pod 对同一个键写入不同的值时，CocoaPods 报告冲突。只影响 Pod 自身的设置写在 `pod_target_xcconfig` 中。

### 编译器参数与 ARC

ARC（自动引用计数）是编译器自动插入 retain 和 release 调用的内存管理方式；关闭 ARC 的文件由开发者手动书写这些调用。

| 属性 | 作用 | 示例 |
| --- | --- | --- |
| `requires_arc` | 声明源文件是否使用 ARC，默认 `true` | `ss.requires_arc = false` |
| `compiler_flags` | 给源文件追加编译器命令行参数 | `ss.compiler_flags = '-Wno-deprecated-declarations'` |

`requires_arc = false` 时，CocoaPods 给对应的源文件加上编译参数 `-fno-objc-arc`。`requires_arc` 也可以写成文件匹配规则，例如 `s.requires_arc = 'Classes/ARC/**/*.m'` 表示只有匹配到的文件使用 ARC。

### 系统库与预编译库的链接

| 属性 | 作用 | 示例 |
| --- | --- | --- |
| `frameworks` | 链接系统 framework | `s.frameworks = 'Photos', 'ImageIO'` |
| `weak_frameworks` | 弱链接系统 framework | `s.weak_frameworks = 'MetalKit'` |
| `libraries` | 链接系统库，名称省略 `lib` 前缀 | `s.libraries = 'z', 'sqlite3'` 链接 `libz` 和 `libsqlite3` |
| `vendored_frameworks`／`vendored_libraries` | 链接 Pod 自带的预编译 framework 或 `.a` | `s.vendored_frameworks = 'AdSDK.xcframework'` |
| `static_framework` | 声明这个 Pod 按静态 framework 构建 | `s.static_framework = true` |

弱链接是指 App 启动时允许这个 framework 不存在。运行 App 的系统版本缺少被弱链接的 framework 时，App 仍能启动，framework 中的符号地址为空，代码在使用前需要先判断系统版本。普通链接的 framework 不存在时，App 在启动阶段终止。

`use_frameworks!` 是 Podfile 的指令，让 CocoaPods 把每个 Pod 构建成 framework，默认是动态 framework。`static_framework = true` 让这个 Pod 在 `use_frameworks!` 生效时仍按静态方式链接。两种链接方式的区别见 [静态链接与动态链接的取舍](<Xcode 工程管理与自动化测试.md#静态链接与动态链接的取舍>)。

### 头文件与模块

| 属性 | 作用 |
| --- | --- |
| `public_header_files` | 指定哪些头文件对其他 Pod 可见；不写时，`source_files` 匹配到的头文件全部可见 |
| `private_header_files` | 指定哪些头文件只在 Pod 内部可见 |
| `module_map` | 指定自定义的 module map 文件 |
| `module_name` | 指定 `import` 时使用的模块名，默认与 Pod 名相同 |

module map 是描述一个模块包含哪些头文件的文本文件。Swift 代码 `import` 一个 Objective-C 模块时，编译器读取 module map 找到头文件。Pod 构建为 framework，或 Podfile 启用 `use_modular_headers!` 时，CocoaPods 自动为 Pod 生成 module map。

### 编译设置在 subspec 中的作用范围

subspec 的定义见上文 [subspec：Pod 内部的子模块](#subspecpod-内部的子模块)。

- subspec 可以声明：`pod_target_xcconfig`、`compiler_flags`、`requires_arc`、`frameworks`、`weak_frameworks`、`libraries` 和头文件属性。
- 只能在 podspec 顶层声明：`swift_version`、`static_framework`，以及 `name`、`version`、`source`。
- `compiler_flags` 和 `requires_arc` 只作用于所在 subspec 的源文件。
- `pod_target_xcconfig` 作用于整个 Pod：被选中的所有 subspec 合并成一个编译目标，各 subspec 的 `pod_target_xcconfig` 也合并到这个编译目标上。

例如 `GIF` subspec 声明了 `pod_target_xcconfig = { 'SWIFT_ACTIVE_COMPILATION_CONDITIONS' => 'GIF' }`。调用方选用 `GIF` 后，`Core` 目录下的 Swift 文件中 `#if GIF` 分支同样参与编译。

## 公共 Specs 仓库、trunk 与 CDN

CocoaPods 的公开库通过三个部分发布和查询：

| 名称 | 作用 |
| --- | --- |
| trunk | 发布服务。库作者执行 `pod trunk push AdSDK.podspec`，trunk 校验 podspec 后把它写进 Specs 仓库 |
| Specs 仓库 | 公共索引，保存所有公开库每个版本的 podspec |
| CDN | `pod install` 查询 podspec 时实际访问的下载服务 |

发布流程是：库作者执行 `pod trunk push` → trunk 校验 podspec → podspec 写入 Specs 仓库 → 调用方执行 `pod install` 时通过 CDN 查询到新版本。按 CocoaPods 官方 2024 年公布的计划，trunk 从 2026 年 12 月起变为只读，不再接受新的 podspec 发布，已发布的版本仍可安装。新版本库因此更多改用 Swift Package Manager 分发，或者发布到团队自建的私有 Specs 仓库。

## 依赖来源：Specs 仓库与外部来源

`pod` 声明除了版本要求，还可以指定 CocoaPods 从哪里取得这个库的 podspec 和文件：

| 写法 | podspec 和文件的来源 | 版本由谁决定 |
| --- | --- | --- |
| `pod 'A', '~> 1.0'` | Podfile 用 `source` 列出的 Specs 仓库 | 依赖解析在版本范围内选择 |
| `pod 'A', :path => '../A'` | 本机目录 `../A` | 该目录中 podspec 的 `version` |
| `pod 'A', :git => '仓库地址', :branch => 'dev'` | Git 仓库的指定分支，也可以用 `:tag`、`:commit` 指定 | 检出的提交中 podspec 的 `version` |

### source 声明的 Specs 仓库

```ruby
source 'https://cdn.cocoapods.org/'
source 'git@example.com:team/specs.git'
```

`source` 声明一个 Specs 仓库的地址，上例第一行是公共 Specs 仓库，第二行是团队的私有 Specs 仓库。Podfile 没有 `source` 时，CocoaPods 使用公共 Specs 仓库。Podfile 写了任意一条 `source` 后，CocoaPods 只在列出的仓库中查找；项目还需要公开库时，公共 Specs 仓库也要列出。同名的库出现在多个仓库时，CocoaPods 采用排在前面的仓库。

### :path 与 :git 外部来源

`:path` 和 `:git` 称为外部来源。带外部来源的声明让 CocoaPods 跳过 Specs 仓库，直接读取指定位置的 podspec。外部来源对整个依赖图生效：其他库通过 podspec 依赖 A 时，使用的也是 Podfile 指定位置的 A。

假设 Specs 仓库中 A 的最新版本是 2.0.0，库 B 的 podspec 写了 `s.dependency 'A'`，本机 `../A/A.podspec` 的版本是 2.1.0。Podfile 的声明和结果如下：

```ruby
pod 'B'
pod 'A', :path => '../A'
```

CocoaPods 安装本机目录中的 A 2.1.0，B 使用的也是这份 A，Specs 仓库中的 A 2.0.0 不被下载。去掉第二行后，CocoaPods 改为从 Specs 仓库安装 A 2.0.0。

用 `:path` 声明的库称为开发 Pod。CocoaPods 不复制开发 Pod 的源码，Pods 工程直接引用本机目录中的文件。修改源码后重新构建即可生效；增加或删除源文件后需要重新执行 `pod install`，让 Pods 工程更新文件引用。

## Molinillo 解析依赖与 Xcodeproj 集成工程

依赖解析是从各个库的可用版本中，找到一组同时满足版本范围、平台要求和依赖关系的版本组合。CocoaPods 使用 Molinillo 提供的解析能力，并向解析器提供候选版本、依赖关系和锁定要求。

假设库 A 要求公共依赖 C 的版本 `>= 1.0` 且 `< 3.0`，库 B 要求 C 的版本 `>= 2.0` 且 `< 4.0`。两个要求的交集是 `>= 2.0` 且 `< 3.0`。如果存在 C 2.5，且其他条件都满足，2.5 就可以成为候选版本。若 A 要求 `< 2.0`，B 又要求 `>= 2.0`，则这两个要求没有共同版本。

Molinillo 会尝试候选版本，并继续检查候选版本引入的依赖。发现冲突时，解析器可以撤销先前的版本选择，尝试其他候选版本；这称为回溯。找不到满足全部要求的组合时，CocoaPods 报告依赖冲突。每条 `pod` 声明单独看都合法时，整组声明仍可能冲突，因此需要对整组依赖一起解析。

解析结果需要进一步接入 Xcode。Xcodeproj 是用于读取、创建和修改 Xcode 工程等文件的 Ruby 库。CocoaPods 决定应生成哪些目标、文件引用和构建配置，再通过 Xcodeproj 等组件写入工程文件。选择 pod 版本由 CocoaPods 借助 Molinillo 完成，Xcodeproj 只负责读写工程文件。

常规 `pod install` 流程可以概括为：

1. CocoaPods 执行 Podfile，读取已有锁文件，收集依赖描述和配置。
2. CocoaPods 解析版本及依赖关系，获取需要的依赖源码或其他交付文件。
3. CocoaPods 生成依赖工程、构建配置和必要的集成脚本，并把这些配置接入用户工程。
4. CocoaPods 写入锁文件等安装结果。

上述顺序是概括，下载也可能发生在解析之前。对于某些外部来源，CocoaPods 可能先获取文件，以取得解析所需的 podspec；缓存也可能使部分依赖无需重新下载。

默认单个 Pods 工程配置下，常见产物包括 `Pods/Pods.xcodeproj`、保存构建参数的 `.xcconfig` 文件，以及把用户工程和 Pods 工程组织在一起的 `.xcworkspace`。CocoaPods 还会配置用户工程对依赖的引用及必要的链接、资源处理等步骤。不同选项下产物结构可以不同。`pod install` 完成依赖安装与工程集成后，应用的实际编译和链接仍由后续 Xcode 构建执行。

## Podfile.lock 与安装、更新

Podfile.lock 记录 CocoaPods 已经确定的依赖版本，使后续安装能够沿用同一组版本。Podfile 表示允许选择什么，Podfile.lock 表示已经选定什么。

例如 Podfile 声明 `'~> 5.9'`，一次成功安装选中了 Alamofire 5.9.1。即使之后出现符合范围的 5.9.2，在保留锁文件、声明仍然兼容且没有请求更新该依赖的条件下，再次执行 `pod install` 会沿用锁定的 5.9.1。

团队将 Podfile 和 Podfile.lock 一起纳入版本控制后，其他成员可以依据相同锁文件安装依赖。锁文件还记录间接依赖等信息，作用不只限于 Podfile 中直接出现的库。

| 命令 | 主要用途 |
| --- | --- |
| `pod install` | 根据当前 Podfile 安装依赖，并尽量沿用现有锁定版本；新增或变化的要求可能需要重新解析 |
| `pod update Alamofire` | 请求重新选择 Alamofire 的版本，并按依赖关系更新必要的相关依赖和锁文件 |
| `pod update` | 请求更新全部依赖，不继续把原有版本锁定作为更新限制 |

更新仍受 Podfile 的版本要求等条件限制。例如 Podfile 声明 `'~> 5.9'` 时，`pod update Alamofire` 只会在 `< 6.0` 的范围内选择新版本，不会升级到 6.0。锁文件只记录依赖版本；Ruby 工具版本、系统环境或可变的本地依赖等条件仍可能影响结果。

修改 Podfile 后，在下一次成功安装之前，Podfile.lock 可能仍记录旧的结果。

`pod install` 成功后，CocoaPods 把 Podfile.lock 复制一份，保存为 `Pods/Manifest.lock`。`Pods/Manifest.lock` 记录 `Pods` 目录是按哪一份锁文件安装的。Xcode 构建时，CocoaPods 添加的 `[CP] Check Pods Manifest.lock` 脚本比较 Podfile.lock 和 `Pods/Manifest.lock`。两个文件内容不一致时，构建报错 `The sandbox is not in sync with the Podfile.lock`；重新执行 `pod install` 后，两个文件恢复一致。

## YAML 与锁文件中的数据

YAML 是用文本表示结构化数据的格式，能够表达键值映射、列表和字符串等数据。缩进表示层级，常见的 `键: 值` 表示映射项，`-` 开头的条目表示列表项。层级缩进使用空格，不使用制表符。

Podfile.lock 使用 YAML 保存数据。下面是经过简化的片段，不是完整锁文件：

```yaml
PODS:
  - Alamofire (5.9.1)

DEPENDENCIES:
  - Alamofire (~> 5.9)
```

在这个例子中，`PODS` 和 `DEPENDENCIES` 是两个键，每个键对应一个列表。YAML 解析器把 `Alamofire (5.9.1)` 读取为一个字符串；库名和括号内版本的含义由 CocoaPods 定义，CocoaPods 再从这个字符串中拆出库名和版本。

`PODS` 列出全部已确定的库，包括间接依赖；`DEPENDENCIES` 只列出 Podfile 直接声明的依赖。完整的锁文件还包含下列键：

| 键 | 内容 |
| --- | --- |
| `SPEC REPOS` | 每个 Specs 仓库提供了哪些库 |
| `EXTERNAL SOURCES` | 使用 `:path`、`:git` 等外部来源的库，以及每个库的来源位置 |
| `CHECKOUT OPTIONS` | `:git` 来源实际检出的 commit |
| `SPEC CHECKSUMS` | 每个库 podspec 的校验值，podspec 内容变化时校验值随之变化 |
| `PODFILE CHECKSUM` | Podfile 内容的校验值 |
| `COCOAPODS` | 生成这份锁文件的 CocoaPods 版本 |

外部来源的含义见上文 [:path 与 :git 外部来源](#path-与-git-外部来源)。

Podfile 使用 Ruby 表达并执行配置逻辑，Podfile.lock 使用 YAML 保存结果数据。YAML 只描述数据，没有 `if`、方法调用这类执行逻辑。

## Gemfile 与 Ruby 工具版本

gem 是 Ruby 软件包的发布单位。CocoaPods 自身以名为 `cocoapods` 的 gem 发布。Gemfile 声明项目使用的 Ruby 软件包及版本要求，Bundler 是根据 Gemfile 安装这些软件包并管理版本组合的工具。

例如下面把 CocoaPods 工具版本固定为 1.16.2，1.16.2 只是示例版本号：

```ruby
source 'https://rubygems.org'

gem 'cocoapods', '1.16.2'
```

`source` 指定获取 Ruby 软件包的来源。Gemfile 也采用 Ruby DSL，但由 Bundler 解释；Podfile 则由 CocoaPods 解释，两者的配置方法和管理对象不同。

在包含 Gemfile 的项目目录中执行：

```sh
bundle install
bundle exec pod install
```

第一条命令安装 Gemfile 要求的 Ruby 软件包，并依据已有 Gemfile.lock 使用锁定版本；首次确定版本时会生成 Gemfile.lock。第二条命令在 Bundler 选定的 Ruby 软件包环境中运行 `pod install`，再由 CocoaPods 安装 Podfile 描述的 iOS 依赖。

因此，Gemfile/Gemfile.lock 可以控制“使用哪个版本的 CocoaPods 工具”，Podfile/Podfile.lock 则控制“应用使用哪些 pod 版本”。团队只共享 Podfile.lock 时，各成员使用的 CocoaPods 工具版本仍可能不同；统一工具版本还需要共享 Gemfile 和 Gemfile.lock。

## 用 Python 读取 Podfile

如果目标是获取 Podfile 执行后的依赖配置，可以由 Python 启动 CocoaPods 命令，让 Ruby 和 CocoaPods 按实际规则执行文件，再读取结构化输出。仅用正则表达式寻找 `pod '名称'` 会漏掉变量、条件判断、循环、辅助方法和加载其他文件等情况。

CocoaPods 的两个命令输出格式不同：

| 命令 | 输出 |
| --- | --- |
| `pod ipc podfile Podfile` | YAML |
| `pod ipc podfile-json Podfile` | JSON |

JSON 是另一种结构化数据格式，可以由 Python 标准库的 `json` 模块解析。`json.loads` 只能解析 JSON，因此 Python 读取时使用第二个命令。

下面的示例假设 Podfile 所在目录有适用的 Gemfile，且已经执行过 `bundle install`。代码使用该 Bundler 环境中的 CocoaPods：

```python
import json
import subprocess
from pathlib import Path


def parse_podfile(path: str) -> dict:
    podfile = Path(path).expanduser().resolve(strict=True)
    result = subprocess.run(
        [
            "bundle", "exec", "pod", "ipc", "podfile-json", str(podfile),
            f"--project-directory={podfile.parent}",
            "--no-ansi",
        ],
        cwd=podfile.parent,
        stdout=subprocess.PIPE,
        encoding="utf-8",
        check=True,
    )
    return json.loads(result.stdout)
```

Python 先把路径解析为存在的绝对路径，再运行 CocoaPods。`cwd` 指定子进程的工作目录，`--project-directory` 指定 CocoaPods 的项目目录。`stdout` 保存正常输出，错误输出仍单独发送到标准错误流，避免错误信息被混入 JSON。`check=True` 让非零退出状态触发异常；命令成功后，`json.loads` 把输出转成 Python 数据。

项目不使用 Bundler 时，可以直接运行 `pod ipc podfile-json`。Bundler 执行失败时，应直接报告失败；自动改用系统中另一个版本的 CocoaPods，可能让同一份 Podfile 得到不同结果。

`pod ipc podfile-json` 只执行 Podfile 并输出依赖声明，与 `pod install` 不同：这个命令不做依赖解析、下载和工程集成，也不运行正常安装流程中的 `post_install` 钩子。钩子是 Podfile 注册给 CocoaPods、由指定阶段调用的代码块。Podfile 顶层的任意 Ruby 代码仍会执行，可能产生副作用，因此读取工具只能用于可信的 Podfile。

结果中的 `target_definitions` 及目标的 `children` 表示目标层级。处理工具需要保留层级，并按 `inherit!` 等设置解释父子目标之间的依赖继承；每个 target 的依赖要按层级分别计算。实际已确定的版本应另外读取 Podfile.lock，并考虑锁文件可能尚未更新的情况。

环境变量、被加载的辅助文件和 CocoaPods 工具版本都可能影响结果，读取时这些条件需要与实际安装时一致。例如 `USE_NETWORK=1` 与变量未设置时，前面的条件示例会产生不同声明。Podfile 自己向标准输出打印的文本会混进 JSON 输出，可能导致解析失败；Podfile 和辅助代码应把诊断信息写到标准错误流。读取工具遇到异常输出时应报告错误，而不是自行截取部分内容继续解析。

结构化输出通常不保留原始代码、注释和格式，因此不适合直接用于保真改写 Podfile。若必须在不执行 Ruby 的情况下分析文件，可以使用 Ruby 语法解析器构建 AST，即表示代码语法结构的树。静态工具只解释明确支持的写法；遇到无法确定的动态表达式时，应报告为未知，并说明得到的依赖集合可能不完整。
