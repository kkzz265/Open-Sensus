# OpenSensus 原始包（OpenSensus_原始包.vbf）全方位分析

分析日期：2026-12-22  
样本：`D:\工作\Sensus车机\OpenSensus_原始包.vbf`

> 证据标注：**[观测]** = VBF 工具/解包/反编译可直接确认；**[用户反馈]** = 用户转述的其他台架结果，本机没有重复动态验证；**[推断]** = 由静态结构推导，未实机复验；**[未知]** = 本轮不能确认。

## 1. 一句话结论

这是一个**以 Qt Quick / QML 实现的文件管理器“Open Sensus”（AV302）**，采用 SDK v4 扩展式 VBF 封装（单应用 ZIP + 空 ZIP 占位 `.dat`），
包内 **QML 源码、Manifest、图标、诊断网页 HTML 均可直接提取**。
它通过普通 WinCE 文件 API 管理 `HDD*` 等存储卷，没有看到内核/驱动级提权导入；[用户反馈] 该包在另一台台架上可安装、可运行，且能访问内部存储。
此样本证明：**8 位十六进制 PackageID + `HDD7\apl\0xDB305AA4.zip` 投放路径、SDK v4 扩展包（嵌套 ZIP、空格应用名、额外数据记录）在这套台架上可以工作**。

## 2. VBF 容器层

| 项 | 值 |
|---|---|
| 文件 | `OpenSensus_原始包.vbf` |
| 大小 | 148,346 B |
| SHA-256 | `b4cf7fbc2cd632a7a3f511d0a367271741060444e600900e350550db41701d6b` |
| VBF 版本 / 头部长度 | 2.5 / 210 B |
| `sw_part_number` | `31494215` |
| `sw_version` | **`FK`**（外层头 + 内层清单一致） |
| `sw_part_type` | `EXE` |
| `data_format_identifier` / `ecu_address` | `0x10` / `0x1201` |
| `DBVER`（V02） | **`2030166`** |
| manifest globals | `M=04`, `Z=000200D8`, `W=001`, `V=083402140E00` |
| 格式档案判定 | `SPA_SDK_V4_EXT`（见 §4） |
| `vbf.py verify` | **69/69 检查通过**，无 error；工具当前状态 `STRUCTURALLY_VALID_UNVERIFIED` |
| 外层 CRC / 各块 CRC16 | 全部匹配；外层 `file_checksum=0x6A1ACDDE` |
| 签名 | 无 VBF/PE 签名（`vbf_tool` 报告 unsigned/info） |

### 2.1 五个数据块

| 块 | 内容 | raw 字节 | stored 字节 | 原始哈希（SHA-256 前16） | 压缩流 |
|---:|---|---:|---:|---|---|
| 1 | 内层 manifest | 904 | 536 | `b6100aac58f5803b` | greedy |
| 2 | `HDD_P0_PBR.img` 语音库 | 512 | 466 | `b5580c4ee1e4eab7` | greedy |
| 3 | `0xDB305AA4.zip` 应用 ZIP | 130,639 | 146,970 | `85099d138f035b6a` | literal（存储比原文件略大是正常） |
| 4 | `0x5A5A0004.dat` | 22 | 26 | `8739c76e681f9009` | literal |
| 5 | `V02_spDB.ver` | 115 | 88 | `cea107644614801f` | greedy |

### 2.2 内层 manifest 的投放记录

| 序号 | `S`/`B` | `P`（目标目录） | `F`（文件名） | 大小 | 备注 |
|---:|---|---|---|---:|---|
| 1 | `2C` / SpeechDB_Image | 空（根） | `HDD_P0_PBR.img` | 512 B | 语音库镜像 |
| **2** | **`1B` / HDD5_SDS** | **`HDD7\apl\`** | **`0xDB305AA4.zip`** | **130,639 B** | **真正的应用 ZIP** |
| 3 | `1B` / HDD5_SDS | `HDD7\apl\` | `0x5A5A0004.dat` | 22 B | 数据记录；不是 ZIP 应用 |
| 4 | `2D` / CompatibleData | `SD\VERSION\SPEECH\` | `V02_spDB.ver` | 115 B | 兼容数据/DBVER |

即：应用实际投放路径是 **`\HDD7\apl\0xDB305AA4.zip`**，8 位十六进制 ID；这与之前截图里 `\HDD7\apl` 的命名规范一致。

## 3. 应用身份、Manifest 与“为什么它显示得了”

应用 ZIP：130,639 B，SHA-256 `85099d138f035b6a4ba82df2e58b4ff02e3f8a05e3385498f5fbe29823841697`。
ManifestFile.ini：638 B，UTF-16LE BOM + CRLF，`[Common]` 13 键（与经典格式同字段顺序），SHA-256 `113b96f923c431d043b8551b07bcd73161ec6854ab9ef2e7e44810cfb952716a`。

| 字段 | 值 | 与经典 HelloSENSUS 的差异 |
|---|---|---|
| FormatVersion | `1` | 相同 |
| **PackageID** | **`0xDB305AA4`** | 全新的 8 位 hex ID；不再是 0x5A5A0100 / 0x05A5A008 |
| PartNumber | `DB305AA4AA` | 非 10 位纯数字，工具仅提示 |
| QtVersionRequirement | `510` | 要求 Qt 5.10 |
| TileTemplate / ApplicationCategory / AudioOutputPriority | `1` / `3` / `0` | 经典包 AudioPriority 为 1 |
| **ApplicationVersion** | **`302`** | 与经典包 427 不同；界面显示 AV302 |
| **ApplicationName** | **`Open Sensus`** | **含空格**；经典校验会拒绝，但 v4 扩展可接受 |
| UseApplicationMemory | `16384` | 相同 |
| **IconPath / IconPathOTA** | **`icon.png` / `iconota.png`** | 84×84 RGBA，两文件完全相同、12657 B、全 alpha=255（**全不透明**，SHA-256 `d528acbe…deff8`） |
| ViewProcessName | `HelloSensus.exe` | 与经典 HelloSENSUS 同名（大小写写法不同，WinCE 不区分） |

图标结论：**OpenSensus 的可用图标同样是不透明 84×84 RGBA PNG**，因此之前 HelloSENSUS 的图标不显示不是“PNG 带不透明底”或尺寸/alpha 的原因；ID/文件名/落盘路径更关键。

### 3.1 第二个记录 `0x5A5A0004.dat`

- **[观测]** 内容是 22 字节的空 ZIP EOCD：`50 4B 05 06` + 18 个 00。
- **[观测]** 该 22 字节与早先 SDK v4 样本 IHUProbe 中的 `VOICE_CARRIER.dat` **逐字节相同**（同 SHA-256 `8739c76e…6d85`）。
- **[推断]** 它是 SDK v4 模板附带的“占位数据记录”（沿用了 IHUProbe 的 22 字节空 ZIP），并非应用；不会成为 UI 图标/入口。它被改名成 `0x5A5A0004.dat` 可能是为了替换/占位旧 LyraTool（0x5A5A0004）槽位，实际是否触发旧包清理 **[未知]**，没有在 QtArbiter 中验证。

## 4. 为什么被 vbf_tool 归为 SDK v4 扩展格式

`vbf.py verify` 的判定证据是：
1. 应用 ZIP **非平铺**（含 `qml/`、`SpaComponents/internal/` 子目录）；
2. 清单存在第二个非 `.zip` 的 `1B/HDD5_SDS` 数据记录 `0x5A5A0004.dat`。

但应用内 `ManifestFile.ini` 仍是 UTF-16LE BOM + CRLF、单 `[Common]`、13 键；`FormatVersion=1`。所以它是“**经典 manifest + v4 扩展布局/嵌套资源**”。
`vbf_tool` 仍把它标为“未台架验证、生成路径实验性”；[用户反馈] 其他台架已运行正常，因此**此次样本是 SDK v4 扩展格式可用的第一份实际运行证据**（但还不足以外推到其它任意 v4 组合）。

## 5. 包内文件清单（ZIP 9 个成员全部可提取）

| 成员 | 大小 | SHA-256 |
|---|---:|---|
| `ManifestFile.ini` | 638 | `113b96f923c431d043b8551b07bcd73161ec6854ab9ef2e7e44810cfb952716a` |
| `HelloSensus.exe` | 276,480 | `70e8bac71ca47450ffc63d4fbaa945c9beb70102f66aba6ce70959a2e6f337c1` |
| `icon.png` | 12,657 | `d528acbe8793ad23c3dcba5b7e162b45975f7c0db7b8ff016663c944a4edeff8` |
| `iconota.png` | 12,657 | 同 `icon.png` |
| `qml/main.qml` | 18,911 | `193cf6bbca2026b55a676c8139d022f8ea4f3c0b8976910c989af642471aee56` |
| `qml/Hardware.qml` | 6,217 | `b7a84a04ed45f6a812fcb9a8072a15d6ac47486bf3dd86fb2a3e21db2b1b3e60` |
| `qml/NamePad.qml` | 2,467 | `ccf7548f7bc950ebfa3345c9fa63b488ef6a7cbc87e80ca91e37f2b1a231d1b8` |
| `qml/OsButton.qml` | 949 | `460b959a0db069c7b02431937fb810c19da286e491be3817171863e5dec07aa2` |
| `SpaComponents/internal/SpaMain.qml` | 1,859 | `4142bed795d2b94212100fb1d5eec6c73886b76188d987035cf1644bf571980b` |

**QML 是明文源码，未加密、未混淆，可直接阅读/复用**；没有 `qmldir`、没有编译后的 `.qmlc`。
**没有隐藏的大型数据文件**；ZIP 外的第二记录只是 22 B 空 ZIP。EXE 无 `.rsrc` 节、无 PE group icon。

## 6. 应用功能与界面（从 QML 源码直接还原）

### 6.1 文件管理（主页面，`qml/main.qml`）

- 顶部标题 `Open Sensus`、`AV302`、全屏状态按钮；三页签：**文件管理 / 局域网调试 / 硬件信息**；画布 748×856（compact 时 height<735 自适应）。
- 文件管理器首页显示“存储卷与目录”，非首页显示当前路径、上级/刷新；条目显示文件夹/文件图标、名称、大小；支持分页 上一页/下一页。
- 操作：打开目录、上级、刷新、复制（选择源）、粘贴、清除选择、新建文件夹、新建空文件、重命名、删除。
  - 删除是两步：先 `arm`，再弹窗 `confirm`；QML 文案限定“只可删除空文件夹”。
  - 目标已存在、只读/权限、路径过长、名称无效、目录层级过深、磁盘/内存不足、复制校验失败都可能弹出中文提示。
  - 复制：内部剪贴板，粘贴异步执行；复制中文件带 `.copying` 后缀；结束发 `copyFinished(resultCode)`。
- 文件名输入：自绘 `NamePad.qml`，10 键×4 行+大小写切换/清空/退格，最大长度 160，字符集 `a-z0-9_ . - 空格`（可切换大写）。

`Tools.action(op, index, name)` 的动作字符串完整集合（从二进制字符串/反编译确认）：
`open, home, up, refresh, next, prev, copy, paste, mkdir, newfile, rename, cancel, arm, confirm, clear`。

QML 中可见错误码映射（对复刻文件管理器有用）：

| 返回码 | QML 提示 |
|---:|---|
| 20001 / 2 / 3 | 内容已变化，请刷新目录 |
| 20002 / 5 / 19 | 受保护、只读或无操作权限 |
| 20003 / 123 / 206 | 名称无效或路径过长 |
| 20004 | 请重新选择项目 |
| 20005 / 80 / 183 | 目标已存在，请换一个名称或目录 |
| 145 | 文件夹不为空，未删除 |
| 32 | 文件正在使用 |
| 112 / 39 | 存储空间不足 |
| 20007 | 目录层级过深 |
| 20006 | 复制校验未通过 |
| 21 | 未找到可用的局域网地址 |

反编译还确认：操作进入时会先查 busy 锁，busy 时返回 `0xAA`（170）；复制文件名会拼 `.copying` 临时后缀，若原名加后缀超过约 260 宽字符会拒绝；这解释了“请检查 .copying 项”的提示。

### 6.2 局域网调试（第二页签）

- 内置 **Winsock2 原生 HTTP 服务器**（导入 `WS2.dll`: socket/bind/listen/accept/recv/send/ioctlsocket 等 14 个函数；无 QtNetwork）；IP 来自 `iphlpapi.dll!GetIpAddrTable`。
- UI 显示：局域网 IPv4、端口、8 位配对码、调试剩余时间、网卡切换（多网卡时 `GetIpAddrTable` 枚举）。
- 操作命令：`start / stop / scan / next`；界面写“开启后优先使用 8787”，默认不启动，**15 分钟自动关闭**，也可手动关闭。
- 内置网页 HTML 直接嵌在 EXE 中（已提取为 `embedded_webui.html`，5,318 B）：
  - `GET /`：诊断页面；`GET /status`：JSON 状态；
  - 请求需带 `X-OpenSensus-Code: <8位码>`；错误状态 403/429；响应带 `Cache-Control: no-store`、`X-Content-Type-Options: nosniff`、`X-Frame-Options: DENY`、CSP 等；
  - 页面显示：应用渲染状态/页面、整屏画布、系统分配的 panel 尺寸与原点、运行时间、调试剩余时间、复制 busy 状态和最近事件日志；
  - 页面明确写“只读诊断 · HTTP · 15 分钟后自动关闭”“浏览器不能访问文件或执行命令”；[观测] JS 只有 `/status` 轮询，没有文件读写/命令接口。
- 配对码：QML 要求 8 位数字并显示 `net.pin`；EXE 导入 `CeGenRandom`，未见硬编码 PIN，[推断] 为运行时随机生成。
- 风险提示：明文 HTTP、8 位 PIN、局域网暴露面；设计上有手工开启、限时关闭、PIN 鉴权和 429 限速。开启期间仍建议只用可信局域网。

### 6.3 硬件信息（第三页签，`qml/Hardware.qml`）

- 调用 `Tools.refreshHardware()`，显示：处理器架构、逻辑处理器数、处理器类型、内存页大小、系统版本、OEM 信息、物理内存总计/已用/可用/百分比、系统屏幕、应用画布、Viewer 内容区域与原点。
- 对应 WinCE API：`GetSystemInfo`、`GlobalMemoryStatus`、`GetVersionExW`、`SystemParametersInfoW`、`GetSystemMetrics`（来自 coredll 导入）。

### 6.4 布局 / 全屏 / Sensus UI 适配（本样本最有价值的部分）

`SpaComponents/internal/SpaMain.qml` 的规则：

- QQuickView 根对象固定 768×1024；只有当
  `width=768 && height=1024 && Viewer.renderState===3 && Viewer.renderWidth===748 && Viewer.renderHeight===856 && ((renderX=10,renderY=56) || (renderX=0,renderY=0))`
  时才把 app 面板放在 `(10,56) 748×856`；否则铺满 768×1024（兜底）。
- `SpaApplicationViewer`/`HmiShellBridge` 负责与 `IVIExtension.dll` 交互：
  - 静态导入 6 个 `QIVIBuiltInSystemUI` 符号：构造、`requestGetStartUpInformation`、`getWidgetAttribute`、`requestSwitchImageOperationOnTile`、`reportDidSetWidgetStateCompleted`、`reportWillSetWidgetStateCompleted`；字符串还包含动态 `LoadLibrary` + `GetProcAddress` 的旧版兼容入口（`IIVIExtension.dll`、`requestFullScreenView`、`requestPageGroupView`、`reportPageGroupViewDeactivation`）。
  - 日志字符串显示：创建 `QIVIBuiltInSystemUI` → 连接 `statusChanged`/`frameSwapped`/`notifyDidSetWidgetState`/`notifyWillSetWidgetState` → `initialize complete`。
  - `reportWillSetWidgetStateCompleted(NoCapture)`；首帧/缓存帧后 `reportDidSetWidgetStateCompleted(FirstDrawCompleted: true/false)`；无绘制兜底走 `NoDraw` 分支。
  - 布局日志字段：`layout x=%ld y=%ld w=%ld h=%ld sx=%ld sy=%ld state=%lu`，并映射到 `renderState`。
- `main.qml` 启动后 900 ms 调 `Viewer.openFullscreenView()`；3200 ms 若 `renderState!==3` 再请求一次。相比我们 HelloSENSUS 当前的单次调用，这是更稳的“重试触发全屏”模式。
- 可用 Viewer 属性：`renderState/renderX/renderY/renderWidth/renderHeight/requestedSource`；方法 `openFullscreenView()`。
- 其它 context property（字符串观测）：`Framework, Settings, LocalSettings, ProfileSettings, GlobalSettings, Navigation, Speech, Localization, SpaCloud, QPTimer, Theme, HmiProvider, Analytics, SpaMath, MediaPlayer`；其中不少可能是 SDK 兼容桩（如 `StubQmlObject`）。

> 对我们此前 HelloSENSUS 优化的直接启发：OpenSensus 给出了 `QIVIBuiltInSystemUI` 的**静态链接用法的参考实现**及完整状态机日志（Will/DidSetWidgetState、FirstDraw/NoDraw、NoCapture），可用于补齐我们 README 中“未实现握手”的缺口。它不是完整源代码，需要按反编译结果重建。

## 7. 原生 EXE 静态画像

| 项 | 值 |
|---|---|
| 名称 / 大小 / SHA-256 | `HelloSensus.exe` / 276,480 B / `70e8bac71ca47450ffc63d4fbaa945c9beb70102f66aba6ce70959a2e6f337c1` |
| 格式 | PE32, ARM `0x01C2`, subsystem 9 `WINDOWS_CE_GUI`, imagebase 0x10000, entry RVA 0x28B44 |
| 时间戳 / 链接器 | 2026-12-22 00:51:17 UTC / 9.0 |
| 节 | `.text` raw 0x29000; `.rdata` 0x16400; `.data` 0xC00; `.pdata` 0x3400 |
| 资源/签名 | 无 `.rsrc`、无 PE 图标、无证书表、无导出表 |
| 体积特征 | 静态/动态编译的 QtQuick 应用；Ghidra 识别 2,011 个函数 |

### 7.1 导入表（共 351 项 / 8 个 DLL）

| DLL | 条目数 | 代表能力 |
|---|---:|---|
| `COREDLL.dll` | 88（按 ordinal） | 文件查找/读写、目录/复制/移动/删除、内存/系统信息、线程/互斥、随机数等 |
| `WS2.dll` | 14 | socket/bind/listen/accept/recv/send/ioctlsocket/getsockname 等原始 Winsock |
| `iphlpapi.dll` | 1 | `GetIpAddrTable`（枚举本机 IPv4/网卡） |
| `IVIExtension.dll` | 6 | `QIVIBuiltInSystemUI` 构造、启动信息、布局、全屏/页面组接口、Will/DidSetWidgetState 回报 |
| `Qt5Quick.dll` | 36 | QQuickView、QQuickWindow、截图、鼠标/触摸/键盘事件 |
| `Qt5Qml.dll` | 10 | QQmlEngine/Context、image provider、QML 加载 |
| `Qt5Gui.dll` | 32 | QGuiApplication、QImage、QWindow 等 |
| `Qt5Core.dll` | 164 | QString/QByteArray/QSettings/QTimer/QObject 信号槽等 |

关键 coredll 文件 API（ordinal→名称已用 WM5 SDK coredll.lib 映射）：
`FindFirstFileW`, `FindNextFileW`, `FindClose`, `GetFileAttributesW`, `CreateFileW`, `ReadFile`, `WriteFile`, `SetFilePointer`, `FlushFileBuffers`, `CreateDirectoryW`, `CopyFileW`, `MoveFileW`, `DeleteFileW`, `RemoveDirectoryW`, `CloseHandle`。
另有 `CreateThread`, `WaitForSingleObject`, `CreateMutexW`, `TerminateProcess`, `CeGenRandom`, `GetTickCount`, `GetModuleFileNameW`, `LoadLibraryW`, `GetProcAddressW` 等。
（两个 coredll ordinal 2512、2696 不在本机抽取的旧 WM5 导出表中，名称未知；不影响主要行为判断。）

未观察到直接导入 `CreateProcessW`/`ShellExecute`/`KernelIoControl`/`DeviceIoControl`；**不具备明显的内核/驱动提权接口**（Qt5Core 的间接调用不在本句范围）。

### 7.2 存储卷/路径白名单（反编译观测）

Ghidra 在 `FUN_00012588` 看到对路径做 11 个卷名前缀的 `_wcsnicmp` 匹配，名字表为：
`Storage Card, Hard Disk, Flash Disk, Removable, CF Card, Disk, NAND, USB, MMC, SD, HDD`。
`FUN_00012ef8` 调用它做路径校验（同时检查当前/上级路径、属性等）。
**因此 `HDD7`（以 HDD 开头）等内部/可移动存储卷是文件管理器设计上允许访问的范围**；`\Windows` 等系统目录不在该白名单。
**[未知]** 该前缀过滤对 `..`、大小写、尾随字符的全部边界是否严谨，本轮未做动态绕过测试，不应把它当作安全审计结论。

### 7.3 运行时组件（RTTI / 字符串）

EXE 中可见类：`OpenTools`（自定义文件/网络/硬件后端）、`ViewerObject`、`SpaApplicationViewer`、`HmiShellBridge`、`HmiProviderObject`、`SettingsStoreObject`、`FrameworkObject`、`FrameworkSettings`、`SpaCloud`、`ThemeObject`、`AnalyticsObject`、`LogObject`、`SpaMathObject`、`MediaPlayerObject`、`StubQmlObject`、`ThemedImageProvider`。
`main` 通过 `setContextProperty("Tools", OpenTools实例)` 等向 QML 暴露接口；启动时 `QDir::setCurrent(appDir)`，优先加载 `SpaComponents\internal\SpaMain.qml`，找不到时回退 `qml\main.qml`。
日志在 `\Temp\` 下生成 `.log` / `_boot.log`（具体文件名由运行期模块名/应用名拼接，本次未取得台架实际文件名）；截图尝试写 `\Temp\SpaApplicationViewer_screenshot.png`，失败回退 `.bmp`。

## 8. 可访问内部存储的原因与权限含义

1. **[观测]** 文件管理器只用用户态 `COREDLL` 文件 API 和 `QSettings`/Qt 文件类；没有内核/驱动访问或提权路径。
2. **[观测]** 路径校验接受 `HDD` 等 11 类卷名前缀，`\HDD7` 正在白名单内。
3. **[用户反馈]** 其他台架实测：该应用可用，可访问内部存储（与上述静态路径能力一致）。
4. **[推断，基于 12-19/20 QtArbiter 逆向]** QtArbiter 以普通 `CreateProcessW` 启动应用，无 token 降权、无文件系统沙箱、无 manifest 权限字段；应用继承 QtArbiter 同一登录会话/用户令牌。因此“能访问内部存储”更可能是**调用方自身令牌本来就有相应文件 ACL**，而非 OpenSensus 有特殊权限。
5. **边界**：本包只能证明它可读写其白名单卷中普通用户可访问的文件；不能证明可访问受 DACL 保护的系统、内核或其它安全域。开启局域网调试只暴露只读状态，不提供文件下载/命令接口（按 QML/JS 设计）。

## 9. 与 HelloSENSUS 的关系 / 可直接复用的信息

### 9.1 下载包定位

- 这是**另一个应用身份**：PackageID `0xDB305AA4`、图标/名称 `Open Sensus`、版本 `FK / 2030166 / 302`。
  它**不是**此前 HelloSENSUS 的 0x5A5A0100 / 0x5A5A008 / 0x05A5A008 家族，也不是同一 EXE/UI。
- 其 `ViewProcessName` 仍叫 `HelloSensus.exe`，文件管理器/文件命名沿用了 HelloSENSUS 工程的部分痕迹；[推断] 可能是另一条开发线的参考成品。
- 不建议直接拿它的版本号/ID 给 HelloSENSUS 用；两者版本规则和身份不同。

### 9.2 可复用的实战结论

1. **8 位 hex ID 是实机规范**：包内 ID 为 `0xDB305AA4`，投放名精确为 `0xDB305AA4.zip`；之前 7 位 `0x5A5A008.zip` 会被拒是符合证据的。我们已把 HelloSENSUS 修正为 `0x05A5A008`（同一数值补足 8 位）。
2. **PNG 像素透明度不是图标不显示的原因**：本可用样本的图标也是 84×84 RGBA、alpha 全 255；应优先核对包 ID、ZIP/F 文件路径、QtArbiter 图标缓存。
3. **SDK v4 扩展 VBF 已具运行实证**：嵌套子目录 ZIP、含空格的 `ApplicationName=Open Sensus`、1 个真实应用 ZIP + 1 个 `.dat` 数据记录，可在台架运行。`vbf_tool` 目前仍把这类标为“未台架验证”，该判定对样本已过时；但 `vbf_tool` 的只读读取/解包结果正好完整还原了它。
4. **最值得借鉴的源码**：`qml/main.qml` 的完整文件管理器 UI、`NamePad.qml`、错误码与状态机、`SpaMain.qml` 的 768×1024/748×856 兼容布局、`embedded_webui.html` 的局域网只读诊断界面。
5. **IVIExtension/QIVIBuiltInSystemUI 的调用样板**：完整代码虽需反编译重建，但该样本同时静态导入 6 个官方符号并保留旧版动态兼容接口；日志明确给出启动握手、WillSet/DidSet、FirstDraw/NoDraw、全屏/页面组切换和重试逻辑。可作为补齐 HelloSENSUS “未实现握手”的直接参考。
6. **文件管理器的权限模型**：普通 WinCE 文件 API + 11 个卷名前缀白名单 + 可写/锁定标志；不依赖提权。若 HelloSENSUS 需要“内部存储浏览”，可以沿用这一白名单语义并复用 QML 的交互/错误码设计。
7. **安全边界**：未签名包能被安装/运行；应用内部只有普通用户态文件能力。若后续要求安全合规，本地 HTTP 调试服务器需默认关闭并限时（该样本已这样做）。

## 10. 已提取产物索引

全部位于 `D:\工作\Sensus车机\analysis\OpenSensus\`：

- `unpacked\report.json`：vbf_tool 完整检查/兼容性报告（69/69）
- `unpacked\manifest.txt`、`unpacked\apps\0xDB305AA4\ManifestFile.ini`：清单
- `unpacked\apps\0xDB305AA4\qml\*.qml`：完整 QML 源码
- `unpacked\apps\0xDB305AA4\SpaComponents\internal\SpaMain.qml`
- `unpacked\apps\0xDB305AA4\HelloSensus.exe`、`icon.png`、`iconota.png`
- `embedded_webui.html`：从 EXE 提取的内置局域网诊断页面
- `inventory.txt`、`pe_info.txt`、`strings_ascii.txt`、`strings_wide.txt`、`coredll_imports_named.txt`、`coredll_exports.txt`
- `ghidra_probe2.log`、`ghidra_refs.log`：Ghidra 反编译摘录（OpenTools、卷白名单、qt_static_metacall 等）
- `OpenSensus_提取资料_20261222.zip`：上述 QML/图标/清单/诊断页/分析摘录的打包副本

## 11. 未解决 / 不能由本样本得出的结论

- 没有在本机台架重复动态验证“安装/访问存储”；该部分依据 [用户反馈]。
- 不知道 QtArbiter 如何处置第二记录 `0x5A5A0004.dat`（空 ZIP）以及是否影响旧 LyraTool；没有看到 QML 使用它。
- 不知道 `\Temp\` 日志/截图在这台车机上的精确文件名与是否成功落地。
- 没有验证路径前缀白名单对 `..`/符号链接/大小写尾部边界的抗绕过性。
- Qt5Quick/Qml/Gui/Core、IVIExtension 需目标镜像提供；本包不自带这些 DLL。其他台架能运行，说明目标镜像具备。
