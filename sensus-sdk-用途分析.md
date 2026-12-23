# sensus-sdk(2).zip 文件用途分析

> 分析对象：`D:\下载\xwechat_files\kkzz265_c07f\msg\file\2026-12\sensus-sdk(2).zip`  
> SHA-256：`6C36C16572E62F638EDE68D8728AE7E111B96A8AFD3766F0D11BE67A00FCBD13`  
> 分析方式：解压到 `D:\工作\Sensus车机\sensus-sdk`，逐个文件做静态阅读；没有运行包内脚本、没有执行任何二进制、没有上车实测。

## 一、结论

这是一个**从车机固件逆向还原出来的、非官方的 Sensus 车机应用开发包/脚手架**，不是一个可以直接运行的程序，也不是官方 SDK。它的目标是让开发者用 **Qt 5.1 + Qt Quick 2** 为沃尔沃 Sensus（SPA）车机编写第三方应用，并通过车机自带的 `IVIExtension.dll` 与系统 UI、车辆数据和媒体/导航服务交互。

按包内 `README.md` 的说法，目标环境是：Windows Embedded Compact 7（WinCE 7）、ARM、Qt 5.1.0、Visual Studio 2008。这个定位来自 README 的自述；压缩包本身不含固件或 DLL，无法单凭这个包复核固件中的版本、编译器和导出表。

包的组成可以概括为三部分：

1. **接口还原**：`include/IVIExtension.h`、`lib/*.def`、`docs/*`，把车机 DLL 的 API/ABI 写成可供 MSVC 2008 使用的头文件和导出列表。
2. **最小示例**：`sample/MyApp/`，演示怎样创建一个 Qt Quick 界面、绑定 `Hmi` 对象、完成 `QIVIBuiltInSystemUI` 的启动与窗口状态握手。
3. **打包工具**：`tools/pack.py` 生成 `ManifestFile.ini` 和应用 zip，并打印需要加到 `OTALIST.INI` 的条目。

**压缩包内没有任何 DLL、EXE、LIB、Qt 源码/头文件/编译器或可执行安装包。** 25 个文件全部是文本：源码、头文件、`.def` 符号列表、文档和脚本。解压后共 1,377,450 字节，其中 `.def` 文件约占 91%。它能让开发者“写出并链接”应用，但真正编译、加载、运行仍要另备 VS2008/WinCE SDK/Qt 5.1 工具链和车机上的实际 DLL。

## 二、文件清单与用途

| 路径 | 用途 | 关键点 |
|---|---|---|
| [README.md](<D:/工作/Sensus车机/sensus-sdk/README.md#L1-L105>) | 总说明 | 车机环境、各部分用途、可信度边界、启动握手、编译步骤、清单格式、风险提示；是理解整个包的入口。 |
| [include/IVIExtension.h](<D:/工作/Sensus车机/sensus-sdk/include/IVIExtension.h#L1-L602>) | 核心：还原的 `IVIExtension.dll` C++ 头文件 | 21 个类、54 个结构体、43 个枚举（其中 41 个只有占位值）、45 个 Qt 信号；提供 `IviCreate<T>()` 规避未知的类大小。仅用于匹配 MSVC 2008 ARM 的既有 ABI，不是可移植的 C++ 接口。 |
| [lib/IVIExtension.def](<D:/工作/Sensus车机/sensus-sdk/lib/IVIExtension.def#L1-L395>) | 主车机接口的导出列表 | `LIBRARY IVIExtension.dll` + 393 个导出符号（C++ 修饰名 + `DATA` 数据导出），用于生成 `IVIExtension.lib`。 |
| [lib/make_libs.bat](<D:/工作/Sensus车机/sensus-sdk/lib/make_libs.bat#L1-L14>) | 生成导入库的批处理 | 在 VS2008 命令行调用 `lib.exe /def:... /machine:THUMB`，遍历本目录 14 个 `.def`，各生成同名 `.lib`。它不编译应用、不安装任何东西。 |
| [docs/IVIExtension_exports.txt](<D:/工作/Sensus车机/sensus-sdk/docs/IVIExtension_exports.txt#L1-L788>) | 393 个导出的“翻译版” | 把 MSVC 修饰名还原成人类可读的类名/函数签名，方便查 API、核对头文件；是还原过程的产物与审计资料。 |
| [docs/signals_and_structs.md](<D:/工作/Sensus车机/sensus-sdk/docs/signals_and_structs.md#L1-L161>) | 信号与结构体大小表 | 45 个 Qt 信号的参数名；42 个结构体的字节大小（另有 3 个标为未知）；写 `SIGNAL(...)`/`connect` 和核对 ABI 时使用。 |
| [sample/MyApp/MyApp.pro](<D:/工作/Sensus车机/sensus-sdk/sample/MyApp/MyApp.pro#L1-L21>) | qmake 工程文件 | 目标 `MyApp`，`QT += core gui qml quick`，包含 `../../include`，链接 `-lIVIExtension`，并把 `wchar_t` 编译选项设为 `-Zc:wchar_t-` 以匹配车机 Qt 的 `ABI`。 |
| [sample/MyApp/main.cpp](<D:/工作/Sensus车机/sensus-sdk/sample/MyApp/main.cpp#L1-L62>) | 示例入口 | 安装日志处理器（写到车机 `\Temp\MyApp.log`）；创建 `QGuiApplication`/`QQuickView`，把当前目录切到 exe 所在目录，实例化 `HmiBridge` 并注册成 QML 上下文属性 `Hmi`，加载 `qml/main.qml`，调用 `bridge.initialize()`，进入事件循环。 |
| [sample/MyApp/hmibridge.h](<D:/工作/Sensus车机/sensus-sdk/sample/MyApp/hmibridge.h#L1-L52>)、[sample/MyApp/hmibridge.cpp](<D:/工作/Sensus车机/sensus-sdk/sample/MyApp/hmibridge.cpp#L1-L84>) | 示例的核心：车机 HMI 握手桥 | 创建 `QIVIBuiltInSystemUI`；连接 `notifyWillSetWidgetState()`、`notifyDidSetWidgetState()` 和 `frameSwapped()`；取启动信息与窗口布局；设置窗口几何；通过 Q_PROPERTY 向 QML 暴露 `renderState`/`renderWidth`/`renderHeight`；实现 1 秒未出帧的兜底上报。 |
| [sample/MyApp/qml/main.qml](<D:/工作/Sensus车机/sensus-sdk/sample/MyApp/qml/main.qml#L1-L38>) | 最小 Qt Quick 2 页面 | 768×1024 深色页面，显示 `MY SENSUS APP`、当前 render state 与真实宽高，以及一个显示点击次数的 Rectangle/MouseArea 按钮。用于验证 QML 能加载、Hmi 属性能读取、触摸能响应。 |
| [tools/pack.py](<D:/工作/Sensus车机/sensus-sdk/tools/pack.py#L1-L82>) | 打包脚本 | 把已构建的应用目录写成 `ManifestFile.ini`（UTF-16 LE BOM、LF），压缩成 `<PackageID>.zip`，并打印要加到 `OTALIST.INI` 的 `package_id/packagename/Identifier/PartNo/version/.../filepath/size/status` 字段。不签名、不安装、不修改车机。 |

### `lib/` 下 14 个导出列表

| `.def` 文件 | 导出条目数 | 对应 DLL 的作用（按名称与符号判断） |
|---|---:|---|
| [IVIExtension.def](<D:/工作/Sensus车机/sensus-sdk/lib/IVIExtension.def>) | 393 | 车机 HMI 扩展接口，封装系统 UI、车辆状态、设置等（见下节） |
| [Qt5Core.def](<D:/工作/Sensus车机/sensus-sdk/lib/Qt5Core.def>) | 6,191 | QtCore：QObject、QString、容器、线程、文件等基础库 |
| [Qt5Gui.def](<D:/工作/Sensus车机/sensus-sdk/lib/Qt5Gui.def>) | 6,814 | QtGui：窗口、字体、图像、事件输入等 |
| [Qt5Multimedia.def](<D:/工作/Sensus车机/sensus-sdk/lib/Qt5Multimedia.def>) | 2,098 | QtMultimedia：音视频/媒体播放 |
| [Qt5Network.def](<D:/工作/Sensus车机/sensus-sdk/lib/Qt5Network.def>) | 1,155 | QtNetwork：网络与套接字 |
| [Qt5Qml.def](<D:/工作/Sensus车机/sensus-sdk/lib/Qt5Qml.def>) | 2,309 | QtQml：QML 引擎与类型系统 |
| [Qt5Quick.def](<D:/工作/Sensus车机/sensus-sdk/lib/Qt5Quick.def>) | 3,077 | QtQuick：QML 场景图、窗口与渲染 |
| [Qt5Sql.def](<D:/工作/Sensus车机/sensus-sdk/lib/Qt5Sql.def>) | 472 | QtSql：数据库访问 |
| [Qt5Svg.def](<D:/工作/Sensus车机/sensus-sdk/lib/Qt5Svg.def>) | 148 | QtSvg：SVG 支持 |
| [Qt5Xml.def](<D:/工作/Sensus车机/sensus-sdk/lib/Qt5Xml.def>) | 442 | QtXml：XML 解析/生成 |
| [QtGestureLib.def](<D:/工作/Sensus车机/sensus-sdk/lib/QtGestureLib.def>) | 168 | 厂商手势库（GestureLib、触摸/组件手势相关符号） |
| [QtIPCCommLib.def](<D:/工作/Sensus车机/sensus-sdk/lib/QtIPCCommLib.def>) | 151 | 厂商进程间通信（QtIPC Sender/Receiver/Manager 等） |
| [QtUICommonLib.def](<D:/工作/Sensus车机/sensus-sdk/lib/QtUICommonLib.def>) | 22 | 厂商界面公共层：触控/多点触控信息、布局设置等 |
| [QtVictoriaIF.def](<D:/工作/Sensus车机/sensus-sdk/lib/QtVictoriaIF.def>) | 690 | 厂商 Victoria 接口层：大量回调、数据管理/发送/接收接口，是更底层的车机服务接口 |
| **合计** | **24,130** | 14 个 DLL 的导出名集合；不是库文件本身 |

其中最小示例只显式链接 `IVIExtension`，并通过 Qt 的 `core gui qml quick` 用到 Core/Gui/Qml/Quick 等库；Multimedia、Network、Sql、Svg、Xml 以及几个厂商库是给功能更完整的应用预留的导出列表。`Qt5*.def` 中包含大量非公开/内部修饰符号，说明这些列表是从 DLL 导出表机械提取的，而不是 Qt 官方 API 文档。

## 三、`IVIExtension` 暴露的能力

头文件按功能可分为：

| 分组 | 类 | 能力 |
|---|---|---|
| 基础/工具 | `AbstractIVIExtension`、`AbstractQIVIDataConverter`、`AbstractQIVIReceiver`、`AbstractQIVISender`、`QIVIDebug` | 所有 QIVI 对象的基类；整数/字节数组/QString 转换；发送/接收抽象；向车机日志系统输出字符串/数值/转储 |
| 系统 UI/外壳 | `QIVIBuiltInSystemUI` | 启动信息、窗口/显示属性、布局与渲染状态、窗口状态切换上报、全屏/页面组视图、通知与弹窗按钮、硬键屏蔽、声音、图标、音频预缓冲、应用间数据共享、播放位置等 |
| 内建服务 | `QIVIBuiltInBrowser`、`QIVIBuiltInDIM`、`QIVIBuiltInNavi`、`QIVIBuiltInRecentSource`、`QIVIBuiltInSWKeyboard`、`QIVIBuiltInSpeech`、`QIVIBuiltInTelephone` | 激活内建浏览器；DIM 应用项/正在播放信息；导航目的地/文本搜索；最近音源列表与应用启动；软键盘内容与显示；TTS 朗读；拨打电话 |
| 车辆与设置 | `QIVICarConfiguration`、`QIVICarSignal`、`QIVICarStatus`、`QIVIPersonalSettings` | 车型/硬件/座位/灯光/空调等配置；电源模式、车辆信号、空气质量、ECU 软件版本；路线/行程/目的地/当前位置/ADAS 信息；个人配置中的 ACC、摄像头、空调、门锁、座椅、悬架等 |
| 信息与本地化 | `QIVIHUInfo`、`QIVILocale`、`QIVICommon` | 系统时间/语言、驾驶员分心状态、内存警告、文件访问警告、云端入口；时钟/日期/距离/燃油/胎压/温度/音量单位等格式；各枚举的公共命名空间 |
| 加密封装 | `QIVICryptoAPIWrapper` | 对 WinCE CryptoAPI 的封装：`CryptAcquireContext`、哈希、加解密、派生密钥、随机数等 |

对开发最小示例来说，真正被调用/使用的主要是 `QIVIBuiltInSystemUI` 的 `requestGetStartUpInformation()`、`getWidgetAttribute()`、`requestSwitchImageOperationOnTile()`、`reportWillSetWidgetStateCompleted()`、`reportDidSetWidgetStateCompleted()`，以及两个 `notify...WidgetState()` 信号。其余类在头文件中有声明，但示例没有实际验证。

## 四、最小示例的工作流程

按 [README.md](<D:/工作/Sensus车机/sensus-sdk/README.md#L53-L61>) 和 [hmibridge.cpp](<D:/工作/Sensus车机/sensus-sdk/sample/MyApp/hmibridge.cpp#L14-L83>)：

1. **启动**：`IviCreate<QIVIBuiltInSystemUI>()` 创建对象 → `requestGetStartUpInformation()` 读取是否恢复、应用类别等 → `getWidgetAttribute()` 取位置/大小/缩放/状态并设置 `QQuickView` 几何 → `requestSwitchImageOperationOnTile(true)`。
2. **即将切换窗口状态**（`notifyWillSetWidgetState`）：清掉已画帧标记 → 重新读取布局 → `reportWillSetWidgetStateCompleted(NoCapture)`。
3. **窗口状态已切换**（`notifyDidSetWidgetState`）：重新读取布局；若已经画过帧就直接 `reportDidSetWidgetStateCompleted(FirstDrawCompleted)`，否则置等待标记、启动 1 秒单次定时器并请求重绘。
4. **出帧**（`frameSwapped`）：标记已画帧，若在等待则停定时器并上报 `FirstDrawCompleted`。
5. **超时**（1 秒内没有出帧）：上报 `NoDraw`，避免车机一直等。

这些步骤是从参考应用 `MinimalSpaApp.exe` 的导入、日志和反汇编推断出来的，README 明确说**没有在车机上实测**；如果不回这两个 report，应用可能被 `QtArbiter.exe` 判超时，这也只是推断。

## 五、打包与部署链路（README 描述的预期流程）

1. 准备 Visual Studio 2008 专业版 + SP1（带 Smart Device 组件）、WinCE 7 ARMv4I SDK、Qt 5.1.x 源码（只需产出 qmake、moc 和头文件）。
2. `cd lib` 运行 `make_libs.bat` → 得到 14 个 `.lib`。
3. `cd sample\MyApp` → `qmake MyApp.pro` → `nmake` → `MyApp.exe`。
4. 把 `MyApp.exe`、`qml\`、自己的 `icon.png` 放到同一个应用文件夹。
5. `python tools\pack.py <应用文件夹> --id 0x5A5A0010 --name "My App" --exe MyApp.exe` → 生成应用 zip，并打印要加到 `OTALIST.INI` 的内容。
6. 按 README：zip 放到车机 `P3\OTA\Accessory\New\`，把打印出的条目加到 `OTALIST.INI` 的 `[Accessory]` 下（`count` 加一，`N` 换成下一个索引）。

这些是脚本和 README 表达的意图；是否会被车机接受、是否需要签名/白名单，包内没有证据。

## 六、可信度、限制与风险

### 1. 这是逆向还原的接口，不是官方稳定 SDK

- 头文件顶部和 [README.md](<D:/工作/Sensus车机/sensus-sdk/README.md#L33-L51>) 都说明：成员函数名/参数/const 属性、信号列表等来自 DLL 导出表和 Qt 元对象表，但**枚举数值、结构体字段、类大小**大量未知。
- **43 个枚举中 41 个只有 `*_Unknown0 = 0` 占位值**；只有 `DrawingResult` 和 `PausingResult` 有样例来源的已知值。
- **54 个结构体中 12 个是不透明前向声明**，无法按值使用；其余 40 个只保留原始字节（`unsigned char raw[N]`），另有 `SystemUI_LayoutInfo`、`SystemUI_StartUpInfo` 两个字段被还原。也就是说只有 2 个结构体的字段含义是已知的。
- 42 个结构体有大小记录，但多数类的 `sizeof` 未知；`IviCreate<T>()` 用 512 字节清零内存 + 定位 new 的“宽松分配”是作者设计的规避手段，只保证让构造函数有足够空间，`README` 也提醒对象应活到进程结束（不析构/不释放）。这不是经过 ABI 验证的通用做法，换成别的类仍有越界风险。
- 因此，**只有最小示例实际用到的那一小块接口相对有依据**；其他 `request*`/`get*` 接口只有名字和签名，字段含义与运行时行为都未验证。

### 2. 包内自述的验证程度有限

README 说头文件已用 clang 按 MSVC ARM 命名规则做过编译检查、引用的成员符号能在导出表中找到；但它同时承认：**没有用 VS2008 真正编译过示例**。第一次构建大概率要按编译器报错微调。包里也没有编译产物或可运行验证脚本。

### 3. 最关键的兼容性风险：调试版 DLL 依赖

[README.md](<D:/工作/Sensus车机/sensus-sdk/README.md#L102-L105>) 特别提醒：固件里的 `IVIExtension.dll` 是调试版，依赖 `Qt5Cored.dll` 和 `msvcr90d.dll`，而 P2 中没有这两个调试库（可能在系统 ROM 中，也可能这个文件被换过）。如果车机上没有它们，任何用到 `IVIExtension.dll` 的应用都会加载失败，现象可能只是“点了没反应、无报错”。这是投入开发前最应先核实的一点。本压缩包不含这些 DLL，无法在这里确认。

### 4. 车机/安全风险

- 这是对车机系统 UI 和车辆服务接口的非官方调用。错误调用、错误的结构体布局、错误枚举值可能造成界面卡死、服务异常，甚至请求电话/导航/车辆设置等真实动作。建议只在台架或备用车机上测试，不要在行驶中使用，并先备份。
- 修改车机软件可能影响保修，也可能受当地法规/授权限制；README 也声明“没有任何官方 SDK 内容”。
- 打包脚本只生成 zip 和清单，不负责签名或校验；能否安装由车机端策略决定，包内没有验证。

### 5. 代码静态审阅的边界

- 25 个文件全为文本，未发现二进制可执行体、隐藏的可执行载荷、网络下载、凭据窃取或自启动修改代码。`pack.py` 只做本地文件写入和 zip；`make_libs.bat` 只调用 VS 的 `lib.exe`。从静态内容看是开发辅助工具，不是恶意软件。
- 这不等于“绝对安全”：使用老旧的 VS2008/WinCE 工具链、来源不明的固件 DLL、以及对车机的实际写入都有各自风险。

## 七、对 `tools/pack.py` 的静态审阅备注

1. 脚本要求应用目录里已经存在 `--exe` 指定的文件和 `--icon` 指定的图标（默认 `icon.png`）。**压缩包里没有 `icon.png`，需要自己准备。**
2. `--out` 默认是相对当前工作目录的 `dist`；脚本在 `os.walk(folder)` 之前创建输出 zip，却没有排除输出目录。按 README 在 SDK 根目录运行时输出到 `sensus-sdk\dist\`，不在应用目录内，没问题；但若在应用目录里运行且使用默认 `--out dist`，`dist` 会成为待打包内容的一部分，可能把正在写的 zip 自身也加入。建议始终从 SDK 根目录运行，或把 `--out` 指到应用目录之外。
3. 脚本会直接把 `ManifestFile.ini` 写进应用目录，再打 zip；对原目录有副作用。重复运行会覆盖已有清单。
4. 打印的 `OTALIST.INI` 字段里索引是字面量 `N`，需要手动替换；`filepath` 固定写成 `\HDD7\OTA\Accessory\New\<id>.zip`，与 `--out` 无关；`--version` 没有做整数校验（只是帮助文本说 integer）；`ApplicationName` 等值没有做 INI 转义。用于自己的应用没问题，但不要把这些输出当成车机已经验证过的格式。
5. 清单自述“字段名来自 `QtArbiter.exe`，字段值照参考包 `0x5A5A0002.zip`”；这是推断/仿照的结果，不是官方规范。

## 八、总体判断与建议

**性质**：一个体积很小、以还原文本和示例为主的第三方 Sensus 车机 Qt 应用起步包，而不是完整 SDK 或成品软件。

**适合**：研究车机接口、在备用设备上做 Qt Quick 最小应用验证、理解 `QIVIBuiltInSystemUI` 的窗口状态握手、继续自行补齐还原接口。

**不适合直接依赖**：把未验证的接口用于稳定产品、在真实车辆上无条件运行、或期待“解压即可编译运行”。

**建议的下一步**：

1. 先确认目标车机 ROM/文件中确实有匹配的 `Qt5Cored.dll`、`msvcr90d.dll`、`Qt5Core.dll`、`Qt5Gui.dll`、`Qt5Qml.dll`、`Qt5Quick.dll`、`IVIExtension.dll` 等文件；重点核实调试 DLL 问题。
2. 按 README 准备 VS2008 + WinCE7 ARMv4I SDK + Qt 5.1.x，先运行 `make_libs.bat` 并编译最小示例，做好第一次编译会报错需要修的预期。
3. 给自己的应用补一个 `icon.png`；在 SDK 根目录运行 `pack.py`（不要用应用目录作为当前目录 + 默认 `dist`），并确认包 ID 不与已有应用冲突。
4. 只在台架/备用车机上测试安装；每新增一个 `IVIExtension` 调用，先在台架上确认枚举值、结构体字段和实际行为，再决定是否用于真实车辆。
