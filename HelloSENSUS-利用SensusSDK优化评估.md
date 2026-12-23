# HelloSENSUS 利用 Sensus SDK 接口数据的优化评估

日期：2026-12-22  
对象：`analysis\vm\stage\lyra_fm_sku`（Hello SENSUS 文件管理器，WinCE 7 / ARM / 原生 C++98 + EGL/GLES2）  
资料：`sensus-sdk`（本次从 `sensus-sdk(2).zip` 解压的还原接口包）

## 结论

**可以利用，但应当“借语义、补原生绑定”，而不是把 HelloSENSUS 改成 Qt 应用并直接链接 `IVIExtension`。**

HelloSENSUS 目前是纯原生 WinCE 程序：自己加载 `QtVictoriaIF.dll`、`libEGL.dll`、`libGLESv2.dll`，用 GetProcAddress 按修饰名调用底层 `QVICIF*` 接口；只用 `coredll.lib` 链接，没有 Qt 依赖（见 [README.md](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/README.md#L55-L69>)）。小 SDK 的 `IVIExtension.h` 是 Qt 5.1 的 C++ 接口（QObject/QString/信号），示例还需要 Qt5Quick/Qt5Core 等；而且固件里的 `IVIExtension.dll` 是调试版，依赖 `Qt5Cored.dll`、`msvcr90d.dll`。直接引入会改变依赖结构并带来加载失败风险，收益不成比例。

但 `IVIExtension` 的接口清单、信号、结构体和两个已知枚举值，正好可以指导修复 HelloSENSUS 当前最薄弱的一环：**只调用了 `RequestFullScreenView`，没有按 `QIVIBuiltInSystemUI` 示例做窗口状态握手和布局查询**。同时，SDK 中多数系统 UI 能力在原生 `QtVictoriaIF.dll` 里都有对应的 `QVICIFBuiltInSystemUI` 导出，已有动态加载框架可以继续用，不必引入 Qt。

## 一、现在 HelloSENSUS 做了什么、缺什么

现状（源码观察）：

- 生命周期：`QVICIFRoot` 的 `GetInstance → Initialize → InitializeEventLoop → SetOnEventCallback → NotifyStartupComplete → ProcessEvents → Finalize...` 已实现；`QVICIFCarConfiguration`、`QVICIFUserInterface` 只做了 `Initialize`。见 [main.cpp](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/src/main.cpp#L387-L425>)。
- 窗口：只用 `GetSystemMetrics(SM_CXSCREEN/SM_CYSCREEN)` 建全屏窗口，用 `eglQuerySurface` 得到绘制宽高（[main.cpp](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/src/main.cpp#L343-L375>)）；没有读取 `SystemUI_LayoutInfo`。
- 系统 UI：只调用 `g_sysui.Initialize()` 和 `RequestFullScreenView()`（[main.cpp](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/src/main.cpp#L391-L394>)）；**从未调用**已经绑定好的 `ReportWillSetWidgetStateCompleted`、`ReportDidSetWidgetStateCompleted`，从未调用 `RequestSwitchImageOperationOnTile`，也没有注册任何 SystemUI 事件回调。
- 渲染循环：固定 `Sleep(16)`，每轮无条件 `UiDraw + eglSwapBuffers`（[main.cpp](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/src/main.cpp#L403-L419>)）；没有用 `QVICIFRoot` 的事件句柄做等待，也没有脏标记/按需重绘。
- 文本输入：重命名/新建目录只处理 `WM_KEYDOWN/WM_CHAR`（[main.cpp](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/src/main.cpp#L269-L289>)）；没有软键盘 UI，触控屏上若没有硬键盘就无法输入名字（README 自己把“硬键盘或系统输入”列为限制）。

现有的原生绑定 `SystemUiApi` 已经有 `RequestFullScreenView`、`ReportWillSetWidgetStateCompleted`、`ReportDidSetWidgetStateCompleted`、`RequestPageGroupView`、`RequestSwitchHardkeySuppress` 等（[qvicif_bindings.h](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/include/qvicif_bindings.h#L53-L82>)）。`out/bindings.md` 还列出了当前没有绑定的原生导出：`RequestGetWidgetAttribute`、`RequestGetStartUpInformation`、`RequestSwitchImageOperationOnTile` 等（[bindings.md](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/include/../out/bindings.md#L16-L38>)）。

## 二、SDK 能带来的具体优化

### P0：补上 QIVIBuiltInSystemUI 的窗口状态握手（稳定性）

小 SDK 的示例 [hmibridge.cpp](<D:/工作/Sensus车机/sensus-sdk/sample/MyApp/hmibridge.cpp#L14-L83>) 和 [README.md](<D:/工作/Sensus车机/sensus-sdk/README.md#L53-L61>) 揭示了官方参考应用使用的流程：

1. 启动时读取 `requestGetStartUpInformation()`、`getWidgetAttribute()`；
2. `notifyWillSetWidgetState()` → 重新读取布局 → `reportWillSetWidgetStateCompleted(NoCapture)`；
3. `notifyDidSetWidgetState()` → 重新读取布局；下一帧真正 `eglSwapBuffers` 后 `reportDidSetWidgetStateCompleted(FirstDrawCompleted)`；1 秒内未出帧则 `reportDidSetWidgetStateCompleted(NoDraw)`。

SDK 明确给出的枚举值（[IVIExtension.h](<D:/工作/Sensus车机/sensus-sdk/include/IVIExtension.h#L295-L299>)）：

- `DrawingResult::FirstDrawCompleted = 0`，`NoDraw = 1`；
- `PausingResult::NoCapture = 1`。

原生侧对应方法已存在：`QVICIFBuiltInSystemUI::requestGetStartUpInformation` / `RequestGetStartUpInformation`、`RequestGetWidgetAttribute`、`ReportWillSetWidgetStateCompleted`、`ReportDidSetWidgetStateCompleted`、`RequestSwitchImageOperationOnTile` 等都在 `QtVictoriaIF.dll` 导出中（[bindings.md](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/out/bindings.md#L10-L38>)）。工作区实际 eMMC 里的 `IVIExtension.dll` 也确实静态导入 `QtVictoriaIF.dll`（252 个符号）和 `Qt5Cored.dll`、`msvcr90d.dll`，说明它是原生层之上的 Qt 封装；HelloSENSUS 继续用原生层是合理路线。

**能带来的收益**：减少切到后台/返回时应用被外壳判超时、转圈或显示异常的风险；这才是 SDK 最有价值的部分。风险：必须知道 `notify...` 何时到达。原生 `QVICIFBuiltInSystemUI::AddEventCallback` 的回调 vtable 布局在小 SDK 中没有给出，需要结合 `AbstractQVICIFBuiltInSystemUICallBack` 逆向或上台架验证；不要照抄小示例的 Qt `SIGNAL(...)` 字符串。另一个可行方向是引入极薄的 Qt/QIVI 桥，但会重新引入 Qt 依赖，需单独评估。

### P1：用 `SystemUI_LayoutInfo` 取代只靠屏幕指标和 EGL 查询（布局正确性）

小 SDK 给出了结构体大小 28 字节和字段（[IVIExtension.h](<D:/工作/Sensus车机/sensus-sdk/include/IVIExtension.h#L97-L105>)）：

```cpp
struct SystemUI_LayoutInfo {
    long x, y, width, height;
    long scaleX, scaleY;
    unsigned long state;
};
```

这正好可以给原生 `QVICIFBuiltInSystemUI::RequestGetWidgetAttribute` 的返回值提供布局语义。当前 HelloSENSUS 只用 `GetSystemMetrics` + `eglQuerySurface`，不知道外壳分配的 x/y、缩放比例和窗口状态；当车机把应用从全屏切到分屏/瓦片或不同分辨率时，布局不会跟着变。建议的改进：

- 启动 `g_sysui.Initialize()` 后查询一次布局，作为建窗/EGL 表面/视口/布局常量的依据（或至少在日志中记录）；
- 若宽高变化，重建或调整 EGL 表面并重新 `UiInit`/`RenderInit` 的尺寸；触发一次重绘；
- 状态变化时重新读取布局而不是硬编码全屏。

注意：SDK 自己声明 `state` 的 0–4 顺序只是假定（README “未知”一节），所以**不要把 0–4 的枚举顺序当成事实**；只有 `DrawingResult`、`PausingResult` 的上述值是已知的。另外，在 ARM MSVC 下返回 28 字节结构体走隐藏返回指针；从已有 `IhuProbe.exe` 的实际调用点可观察到 `r0 = this, r1 = 输出缓冲区`，因此原生绑定应定义为 `void (*)(void* self, LayoutInfo* out)` 一类的调用形式，而不是直接把返回值当 `int`。

### P1（UX）：软键盘输入

SDK 的信号里有 `QIVIBuiltInSWKeyboard`（开始/内容/停止），原生层 `QVICIFUserInterface` 也有 `RequestStartSWKeyboard` / `RequestStopSWKeyboard`（[bindings.md](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/out/bindings.md#L119-L124>)）。HelloSENSUS 的“重命名/新建目录”在纯触控车机上目前无法可靠输入文字，这是直接的体验短板。

但小 SDK 只给了 Qt 侧的信号名和函数名，**没有给** `QVICIF_UserInterface_KeyboardInfo` 的结构布局、回调布局和 `KeypadType/DisplayType` 数值；不能直接凭头文件接线。适合作为第二阶段：先补齐原生结构/回调的逆向信息，再在台架验证。

### P2：其他可选优化

- `requestSwitchImageOperationOnTile(true)`：小示例启动时调用；可在 `g_sysui.Initialize()` 后尝试，需台架确认对瓦片/手势的实际影响。
- `requestGetStartUpInformation()`：用于判断是否为恢复启动、应用类别/音频优先级；主要价值是日志、恢复行为，不是核心瓶颈。
- `QIVILocale`/`QIVIHUInfo` 的系统语言：帮助以后做中英文界面，但对文件管理核心逻辑影响小。
- `QIVIDebug`、`QIVICryptoAPIWrapper` 等对文件管理器基本无用；不要为了“用上 SDK”而引入。

## 三、不建议的做法

1. **不要把 `IVIExtension.h` 直接加进现在的 HelloSENSUS 构建**：它会引入 QtCore/QObject/QString、Qt 的信号 ABI、MOC 产物与 Qt 运行库；当前 `.pro`/build.bat 和运行环境都不是 Qt 应用。小 SDK 的作者也提醒它不是完整可用的官方 SDK。
2. **不要用 `sensus-sdk/lib/*.def` 生成的 `.lib` 替换当前 LoadLibrary/GetProcAddress 方案**：`.def` 只覆盖符号名，当前工程不链接导入库，且 Qt5 的 `.lib` 是给 Qt 5.1.0/wchar_t 为 unsigned short 的 MSVC ARM 工具链用的；HelloSENSUS 的 VM 编译链是 PocketPC2003 头 + WM5 coredll 的兼容绕行，不匹配风险高。
3. **不要整体改用 Qt Quick 示例**：小示例连 VS2008 实编都未验证，且对设备上的调试 Qt 依赖很敏感。HelloSENSUS 自绘 UI 的路线已经能绕开 Qt 依赖，不应开倒车。
4. **不要把 `pack.py` 流程照搬**：HelloSENSUS 已走 VBF 打包和台架安装路线；小 SDK 的 Manifest 示例是仿照另一个参考包，不是这台车机 VBF 安装所需格式。

## 四、与 SDK 无关、但更划算的性能优化（可顺带做）

这些不来自小 SDK，而是当前源码直接可见的问题：

- 主循环每 16ms 无条件重绘+交换（[main.cpp](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/src/main.cpp#L403-L419>)）。加 `dirty` 标记：只在按键/触摸/状态变化、进度更新、窗口暴露或布局变化时重绘。文件管理器静态停留时可大幅降低 GPU 和 CPU 占用。
- 主循环用 `Sleep(16)` + `PeekMessage` 轮询，而 `QVICIFRoot` 已有 `GetEventHandles()`/`GetNumOfEventHandles()`（[qvicif_bindings.h](<D:/工作/Sensus车机/analysis/vm/stage/lyra_fm_sku/include/qvicif_bindings.h#L34-L35>)）。可改为 `WaitForMultipleObjects(handles…, timeout)` 等待根事件，再 `ProcessEvents()`，降低无意义唤醒（需保留窗口消息唤醒）。
- `OnProgress` 每复制一块就 `UiDraw + eglSwapBuffers`，大目录复制会很卡；可节流为每 N 毫秒或每 N% 刷新一次。
- `Initialize`/`RequestFullScreenView` 的返回值当前被忽略，失败时没有日志；建议记录到自己的日志文件，台架定位会快很多。

## 五、建议的实施顺序

1. **先做低风险验证版（不改变链接依赖）**：在 staging 副本给 `qvicif_bindings` 补 `RequestGetWidgetAttribute`、`RequestGetStartUpInformation`、`RequestSwitchImageOperationOnTile` 的运行期解析；在 `g_sysui.Initialize()` 后读取并记录布局/启动信息。确认不会崩、布局是否合理。
2. **再做握手**：确认 `QVICIFBuiltInSystemUI` 的原生事件回调接口（或改用已验证的 Qt `QIVIBuiltInSystemUI` 信号桥），实现 WILL/DID 上报；每次把实际 `eglSwapBuffers` 当作“一帧完成”的时机，并保留 1 秒 `NoDraw` 兜底。连续重绘时 `FirstDrawCompleted` 容易满足；如果以后改成按需重绘，需要保留“缓存帧仍可见”时直接回 `FirstDrawCompleted` 的处理，避免恢复时等新帧等到超时。
3. **最后做体验项**：软键盘、按布局自适应、可选瓦片开关。
4. 所有改动都应在 staging 副本先编译（沿用之前的 VM/fallback 链），再在台架测试；没有台架结果前，不应把“握手已完成”当成已验证事实。

## 六、证据与边界

- **观测**：HelloSENSUS 当前源码只调用 `RequestFullScreenView` 等少量系统 UI 方法；没有 `Report...`、`RequestGetWidgetAttribute`、`RequestSwitchImageOperationOnTile` 调用。
- **观测**：`sensus-sdk` 文档/头文件提供了上述信号名、两个枚举的已知数值、`SystemUI_LayoutInfo` 的 28 字节布局；原生 `QtVictoriaIF.dll` 的导出清单（`out/bindings.md`）中有对应名字。
- **观测**：工作区 eMMC 提取的 `IVIExtension.dll` 导入 QtVictoriaIF 252 个符号以及 Qt5Cored/msvcr90d，是小 SDK 所述 Qt 封装与调试依赖的旁证。
- **推断**：握手可减少超时/转圈；原生绑定可工作。**未知/未验证**：当前设备上相关事件何时到达、回调接口布局、布局状态枚举含义、软键盘结构布局。所有结论需在台架或真机（非行驶状态）验证。
