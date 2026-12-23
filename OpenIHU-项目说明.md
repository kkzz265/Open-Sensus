# OpenIHU 项目说明

> 本文档是对 GitHub 公开仓库 **x119/OpenIHU** 的中文解读与本地镜像说明。
> 编写日期：2026-12-23 · 依据提交：`86e343f82b2eb9caf185333b2bb8203b89286e3e`（main，2026-12-22 16:55 UTC）
> 本地镜像：`D:\工作\Sensus车机\OpenIHU\`（54 个文件，184,384 字节，已逐文件通过 git blob SHA1 校验，54/54）
> 仓库地址：<https://github.com/x119/OpenIHU> · 社区网站：<https://openihu.com>
>
> 注意：本文是压缩转述，细节以仓库原文为准。所有涉及刷写车机的操作均为**非官方、自担风险**。

---

## 1. 项目概览

| 项 | 内容 |
|---|---|
| 定位 | **开放、非商业**的沃尔沃 Sensus 车机开发社区：为 SPA / CMA 平台车机编写新应用、提供开发工具与文档 |
| 口号 | "Take control of your Volvo." |
| 缘起 | 沃尔沃关停了老 SPA1 Sensus 的联网应用（Local Search、Weather、Wikilocation、Yelp、Internet Maps），HERE 服务已下线且官方不再替换 → 社区自己做 |
| 作者 | X119 / OpenIHU 社区；核心致谢 **Saki（sls13n）** 的 [sensus-sdk](https://github.com/sls13n/sensus-sdk)；解码器技巧另谢 tomsek |
| 创建 / 重启 | 2025-01-22 建库（仅 README）；**2026-12-22 重启**，一次性公开 SDK v0.1 + 全屏 CarPlay 指南 |
| 语言 / 许可 | Python（补丁/工具脚本）+ C/C++/ARM 汇编（SDK）；SDK 自有代码与文档 **MIT**（`sdk/LICENSE`） |
| 硬件对象 | 三菱 **PCB-NAVI-A**，**Renesas R-Car H2 / Cortex-A15**，**Windows Embedded Compact 7 on ARM**，PowerVR SGX GPU；老 "v3.0" IHU，9" 竖屏 |
| 商业边界 | **明确非商业**，不卖任何东西；**Aurora / IHU Deployment 是独立商业项目，不属于 OpenIHU、不在此支持**（与 aoihu 文档提到的 ihudeployment.com 对应） |

**社区已达成**（README 宣称）：竖屏中控上的**全屏 CarPlay 与 Android Auto**（取代原车小窗）、**手机导航上 DIM 仪表**。本仓库公开了其中 CarPlay 全屏的完整 DIY 方案与脚本。

**与 aoihu 的关系**：aoihu 文档里"OpenIHU 已做出全屏 CarPlay 但材料锁在 Discord"的状态已改变——**2026-12-22 起 SDK 和 CarPlay 补丁脚本已在 GitHub 公开**。aoihu 的 PLAN 终极目标（DIY 全屏 CarPlay）这里给出了可复现的公开实现。

---

## 2. 本地镜像与校验

- **内容**：main 分支全部 54 个公开文件（`sdk/` 47 个 + `docs/carplay-fullscreen/` 6 个 + 根部 README/.gitignore）。
- **校验**：逐文件计算 git blob SHA1（`sha1("blob <size>\0" + 内容)`）与 GitHub API 文件树比对，**54/54 一致**。
- **获取方式**：本机直连 GitHub 被重置；经本地代理 `127.0.0.1:33210`（HTTP/SOCKS5 混合端口），用捆绑 Python 的 **OpenSSL** 走 CONNECT 隧道从 codeload 下载官方 zip（89,026 字节）后解压。受限进程内 Schannel 无法取得 TLS 凭证，故 curl/PowerShell 的 HTTPS 不可用，Python OpenSSL 可用。
- **附带产物**（`D:\工作\Sensus车机\.pip_tmp\`）：`openihu-main.zip`（原始包）、`openihu_zip.py`（代理隧道下载+解压+校验，可重跑同步）。
- **不在镜像内**：仓库不分发任何沃尔沃/微软二进制、提取物或预构建 VBF；模拟器固件镜像（`emmc_real.img`）需自备，不在库内。

---

## 3. 仓库结构

```
OpenIHU/
├── README.md / .gitignore
├── sdk/                              # OpenIHU SDK v0.1（preview）
│   ├── README.md / LICENSE(MIT) / Makefile / sdk.mk / .gitignore
│   ├── include/ihu/                  # ce.h(Win32/CE 子集) egl.h gles2.h ihu.h(助手)
│   ├── crt/                          # crt0.c(入口) entry.s(ARM 入口桩) ihulib.c(日志/文件/进程)
│   ├── spec/                         # 导入规格 coredll.spec / egl.spec / gles2.spec
│   ├── runtime/ihuboot/              # 启动器 ihuboot.exe（读 autostart.txt）
│   ├── runtime/qmlhost/              # 实验性 clang QML 宿主 exe（Qt tile 应用的 view 进程）
│   ├── samples/hello-tile/           # 原生 GLES2 示例（main.c ~300 行 + font5x7.h）
│   ├── samples/hello-qml/            # Qt tile 应用包示例（app.conf + pkg/ → 49000001AA.vbf）
│   ├── tools/                        # 7 个 Python 工具（见 §5）
│   ├── emu/ihu-emu-install.sh        # QEMU 模拟器安装助手
│   └── docs/                         # toolchain/native-apps/qt-apps/deployment/system-notes/emulator + img/
└── docs/carplay-fullscreen/          # ★ 全屏原生 CarPlay DIY（已实车验证）
    ├── README.md                     # 指南总览
    ├── PATCHES.md                    # 每一处补丁的 stock→new 字节与原理 + 文件格式
    ├── patch_app.py                  # 补丁 app 部件 EXE_32141790.vbf（~5 分钟）
    ├── patch_os.py                   # 补丁 OS 部件 EXE_32141792.vbf（~10 分钟）
    ├── vbf_tool.py                   # VBF 解包/重打包（含 OS 的 CE ROM）
    └── ihulib.py                     # 容器库：VBF / Volvo LZSS / LZ4 帧 / CE ROM / FAT32
```

---

## 4. 全屏原生 CarPlay（docs/carplay-fullscreen/， headline）

### 4.1 目标与前提

- 原车 CarPlay 是屏幕下半部 **748×480** 黑边小窗；补丁后让 CarPlay 以原生 **748×840** 填满状态栏与空调栏之间的整个区域，比例正确、触摸对齐。
- **仅适用老 v3.0 IHU**（新硬件不同，勿用）。
- 需要**你自己的**两个 stock reload 文件：
  - `EXE_32141790.vbf` —— **app 部件**（~243 MB）：CarPlay 客户端 `DiPO.exe` / `DipoClient.dll`；
  - `EXE_32141792.vbf` —— **OS 部件**（~74 MB）：视频解码器、渲染器、HMI。
- 一个能刷 VBF 的工具（如 DoIP/UDS 诊断仪）；Python 3.8+（无第三方包）；~3 GB 空闲内存。
- **不分发任何沃尔沃软件**：脚本只含定位用的短字节模式，读你的 stock 文件、按模式找编辑点、写出新文件供刷写。

### 4.2 用法

```sh
python patch_app.py EXE_32141790.vbf EXE_32141790_carplay748x840.vbf
python patch_os.py  EXE_32141792.vbf  EXE_32141792_carplay748x840.vbf
```

- **先刷 app，再刷 OS，二者是匹配对**：app 向 iPhone 请求的尺寸必须与 OS 解码器期望的完全一致，只刷一个会黑屏。
- 每个脚本：校验输入（部件号、`file_checksum`、每块 CRC16）→ 按字节模式在所属文件/ROM 模块内定位 → **模式出现 0 次或多次、或该处不是 stock 字节就停止、不写任何东西**（说明是别的固件版本，勿强行）→ 打印每处改动 → 重编码后再解码比对，确认无误才写盘。
- 回滚：成对刷回 stock app + OS。
- 刷写时接电瓶充电/维护器；**行车中勿看屏幕**。

### 4.3 视频链各阶段的改动（每处等长替换，ROM 内不移动、无需重链接）

| 阶段 | 位置 | 改动 |
|---|---|---|
| 请求 iPhone 渲染的尺寸 | app `DiPO.exe` | 748×840，物理高 150 mm（方形像素），30 fps，触摸区与映射 |
| app↔OS 帧缓冲 | app `DipoClient.dll`、OS `DipoSourceFilter.dll` | 460,800 B → 2 MiB（帧过大被静默丢弃→黑屏） |
| 解码器媒体类型 | OS `DipoSourceFilter.dll` | 748×840，与 app 精确一致 |
| **解码器启动宽度** | OS `DecoderFilterH264.dll` | 把 748 宽的流**向解码器报成 960 宽**（sls13n 的关键发现） |
| 渲染器尺寸上限 | OS `DTDVideoRenderer.dll` | 1,843,200 → 3 MiB |
| 窗口与布局 | OS `HMIManager.exe`、`layoutCreators.dat` | 视频置于 (10,72) 748×840；第 4 个 home tile 可长到全屏；普通 home 屏不变 |
| 标题板/logo/标题 | OS `HMIManager.exe` | 仅 CarPlay 全屏时隐藏，退出时恢复 |

### 4.4 经验教训（PATCHES.md / README）

- **app 与 OS 尺寸必须精确一致**——开发期大多数黑屏源于不匹配。
- **解码器启动宽度是缺失的一环**：其余阶段都对，748×840 仍黑屏，直到把解码器启动宽度报成 960。此前最大可用 576×648。
- **不是 H.264 level 限制**：解码器可接受到 1920×1080。
- **勿删共享界面部件**：视频上的灰板属于 18 个屏幕共用的工具栏部件，只隐藏 CarPlay 自己的副本、且仅全屏时。
- **高度必须是 4 的倍数**。

### 4.5 状态与验证

- 这些是**实车验证过的构建**（**B13 app + B17 OS**）的 CarPlay 编辑；脚本逐字节对照过这些构建（OS 解码器编辑对照 B15，亦实车验证）。
- **CarPlay-only 组合（保留 stock Android Auto）尚未实车驾驶验证**——stock AA 与 CarPlay 共用 home 第 4 tile，补丁后 AA 全屏会落在更高的 tile 里，AA 画面本身不变。单独的 AA 全屏指南将推出。
- 仅在一个软件级别上测试；脚本对其他版本会安全停止。
- B17 OS 里的 Android Auto 相关编辑**未包含**在此（PATCHES.md "Left out" 列出：`AndroidAutoAdapter.dll`、`AndroidAuto.exe`、`AAPSourceFilter.dll`、解码器高度门 1000→1200 与 B16 合并 960 码、`NEventWatcher.exe`、HMIManager 的 AA 窗口/图标/字符串、`layoutCreators.dat` 的 ScrAndroidAuto、OS block 2 解码/缩放固件）。

### 4.6 文件格式（PATCHES.md 详述，ihulib.py 实现）

- **VBF**：文本头（`vbf_version`、`header{…file_checksum=0x…;}`）+ 块 `address(u32 BE)|length(u32 BE)|data|CRC16(u16 BE)`。
  - `data_format_identifier=0x10`：每块数据为 **Volvo LZSS**；块 CRC16 = CRC-16/CCITT（poly 0x1021，init 0xFFFF，`binascii.crc_hqx(data,0xFFFF)`）对**解码后**数据。
  - `file_checksum` = CRC-32（zlib）对头闭合 `}` 之后的一切；只改那个 hex 数，头文本长度不变。
- **Volvo LZSS（0x10）**：MSB-first 位流；`1`+8bit=字面量；`0`+10bit `p`+4bit `n`=从环位置 `p-1` 复制 `n+2` 字节，`p=0` 结束；**环 1024 字节、零填充**，写入位置 = 输出位置 mod 1024。等长编辑只影响编辑点前到后 1024 字节的 token → `ihulib.lzss_splice` 只重编码这些段，其余位原样保留。
- **app 部件 EXE_32141790**：block 1 解码为 ~400 MB **FAT32** 卷，`DiPO.exe`/`DipoClient.dll` 在 `/APL/`；脚本读 FAT 取每文件字节与位置，按文件搜模式。
- **OS 部件 EXE_32141792**：block 1 解码为 **4 MiB 槽**，每槽 `checksum(u32 LE)|decoded size(u32 LE)|frame size(u32 LE)` + 裸 **LZ4 块**；checksum = 槽内（首字之后）小端字的 32 位和。解码帧拼接 = **WinCE ROM 镜像**（`nk`，加载于 `0x8C000000`，`ECEC`@+0x40、ROMHDR 地址@+0x44）；ROMHDR 模块表给各 exe/dll 的节（`o32` 数据指针），文件表给 `layoutCreators.dat` 等；被编辑节均非压缩存储。block 0/2/3 不动（block 2 是解码/缩放固件；block 0 记录 block 1 长度，故 block 1 解码长度不能变）。`ihulib.lz4_splice` 只重编码含编辑字节的 LZ4 序列（最优解析），槽近满（末槽 0 字节余量），帧增大则重编码其他窗口夺回字节。
- stock 文件 SHA-256 前缀：`EXE_32141790.vbf` `1B03C75E…779F0518`，`EXE_32141792.vbf` `473D03B8…7301ACE6`。脚本不依赖偏移，搜模式后校验 stock 字节。

> **与 aoihu 的交叉点**：Volvo LZSS 0x10 的参数（窗 1024、10+4 位、CRC16-CCITT 对解码数据）与 aoihu `vbf-0x10-codec.md` 一致；但**环初值不同**——OpenIHU 说"零填充"，aoihu 说 Okumura "环初始 `' '`（空格）"。两者对象不同（OpenIHU 针对 app/OS VBF，aoihu 针对 speech/Gracenote VBF），可能是变体差异或某处误记，值得用本地 VBF 实测核对。

---

## 5. OpenIHU SDK（sdk/，v0.1 preview）

### 5.1 两类应用

| | **Qt/QML tile 应用**（推荐） | **原生 C 应用** |
|---|---|---|
| 写什么 | QML + JavaScript（Qt Quick 2.0） | C，调 Win32/CE + OpenGL ES 2.0 |
| 呈现为 | 自己的 tile / Applications 条目（像原厂应用） | 自己的全屏窗口 |
| 由谁启动 | IHU 应用管理器 `QtArbiter.exe` | OpenIHU autostart 钩子 |
| 交付形式 | 新 **APP VBF**（自有部件号） | `\SD2\APL\OpenIHU\` 下的文件（USB load mode 或 app 分区 VBF） |
| view exe 构建 | sensus-sdk（MSVC2008 + Qt5.1 CE7，作者实机测过）或本 SDK 实验性 clang `qmlhost` | 本 SDK（clang，Linux/macOS） |
| 状态 | 包格式已对原厂 app VBF 验证；**OpenIHU VBF 装车尚未确认** | **模拟器里可运行**（启动器+GLES2 示例）；实车未测 |

### 5.2 工具链（docs/toolchain.md）

- 用 stock **LLVM**（clang + lld-link）+ 少量 Python 后链接工具，全程 Linux/macOS（微软 CE7 编译器难获取）。
- 关键编译标志：`--target=thumbv7-pc-windows-msvc -mcpu=cortex-a15 -mthumb -mfpu=vfpv4-d16 -mno-unaligned-access -fno-vectorize -fno-slp-vectorize -mno-movt -ffreestanding -fno-builtin -fno-stack-protector -mno-stack-arg-probe -fshort-wchar`。
  - `-mcpu=cortex-a15`：A15 有硬件除法，clang 内联 sdiv/udiv，无需 `__rt_sdiv` 助手；
  - `-mno-movt`：CE7 加载器拒绝 `ARM_MOV32` 重定位，此标志让绝对地址都是带 HIGHLOW 重定位的普通 32 位字；
  - 禁 NEON/非对齐：新 QEMU（及可能实机）会触发对齐异常；
  - `-fshort-wchar`：Windows wchar_t 16 位。
- 链接：`lld-link /machine:arm /filealign:0x1000 /subsystem:windows /entry:ihu_arm_entry /nodefaultlib /base:0x10000 /merge:.rdata=.data`。
- **ARM 入口**：CE7 内核以 **ARM 状态**启动主线程；Thumb 入口（奇地址）会在 coredll/locale 加载后静默崩溃。`crt/entry.s` 是 6 字 ARM 桩调 Thumb `WinMainCRTStartup`；`ihu-cefix.py` 清掉 lld 给入口加的 Thumb 位。
- **无 CRT**：`crt0.c` 提供 `ihu_main()` + memset/memcpy/memmove/memcmp/strlen；`ihulib.c` 提供日志/堆/读文件/起进程；其余来自 coredll。
- **导入 thunk**（两个 clang 限制）：① `-mno-movt` 下 dllimport 失效（clang 丢 `__imp_` 前缀）→ 不用 dllimport，`ihu-genimports.py` 为每函数生成 Thumb thunk `ldr.w r12,=__imp_X; ldr.w pc,[r12]`；② **浮点 softfp**：IHU 的 DLL 用核心寄存器传 float（softfp），clang Windows target 仅 hard-float → 对带 float 的导入生成整数 thunk `ihu_x_X` + 内联包装 `ihu_w_X`（把 float 位转 unsigned），头文件 `#define` 名字到包装。返回 float 的 DLL 函数尚未覆盖。
- C++（Qt）导入用 `ihu-cxximports.py` 处理 MSVC mangled 符号；Qt 用 `wchar_t=unsigned short`（mangled `G`）、`qreal=float`（取 qreal 的方法遇 softfp 问题，避开或手加包装）。

### 5.3 七个 Python 工具（sdk/tools/）

| 工具 | 作用 |
|---|---|
| `ihu-genimports.py` | 读 `.spec`（`@dll NAME` 下的 C 原型）→ 生成 `imports_<spec>.h`（原型+#define 路由到 thunk）、`<spec>.lib`（llvm-dlltool）、`libihu_<spec>.a`（每函数一个 Thumb thunk） |
| `ihu-cxximports.py` | 同上，针对 MSVC mangled C++ 导出（`qt.imports`） |
| `ihu-cefix.py` | 后链接修复：Machine=THUMB(0x1C2)、OS/子系统版本 7.0、子系统 WINDOWS_CE_GUI(9)、清 DYNAMIC_BASE/NX、4 字节对齐导入/导出目录（CE 加载器对非对齐会 fault）、清入口 Thumb 位 |
| `ihu-check.py` | 构建体检：只允许 HIGHLOW（及 ABSOLUTE 填充）重定位（CE7 拒 MOV32）、禁导入编译器助手（`__rt_*`/`__chkstk`）、打印导入 DLL/函数清单 |
| `ihu-autostart-patch.py` | 给**你自己的** `\SD2\APL` 程序（如 TOM.exe/WatchDog.exe）加 `.oihu` 节 + 一个 CreateThread/Sleep/CreateProcessW 导入；启动时起线程等 `--delay` 秒后跑 `--launch`（默认 ihuboot.exe），原程序照常运行 |
| `ihu-manifest.py` | 从 `app.conf` 写 `ManifestFile.ini`（UTF-16LE BOM、CR CR LF 行尾、FormatVersion 4，含全部 !MANDATORY! 键与 38 语言节） |
| `ihu-vbf.py` | Qt 应用包 VBF：`info`/`unpack`/`pack`（读 manifest 的 PackageID/PartNumber） |

### 5.4 Qt 应用包与 manifest（docs/qt-apps.md）

- 应用 = zip 装在 **APP VBF** 里；QtArbiter 解到 `\HDD3\Qt\0x<PackageID>\app`（+ 可写 `data`），加 tile，开 tile 时启动 view 进程。
- zip 内容：`ManifestFile.ini`、`<View>.exe`（Qt5.1 C++，显示 qml/main.qml）、`qml/main.qml`+QML/JS、`SpaComponents/`（原厂 QML 组件集，**不在 SDK**，需从自己 unit 的包拷）、图标（app_pane/icon 84×84、mini 80×80、tile_icon 176×176）、`languages/`（可选 .qm）。
- **ID 约定**：PackageID `0x4F49xxxx`（"OI"）、部件号 `49xxxxxxAA`；发布前在社区频道登记避免碰撞；**勿复用原厂 ID**。
- view exe 必须答应 HMI 的 widget-state 消息（`IVIExtension.dll` 的 `QIVIBuiltInSystemUI`：notifyWillSetWidgetState/reportDidSetWidgetStateCompleted），否则可能卡 spinner 或被杀。
  - **A. sensus-sdk（当前推荐）**：sls13n 重构的 SPA runtime（SpaApplicationViewer、HMI shell bridge、Framework/Settings），HelloWorld 作者实机测过；Windows + VS2008 + Qt5.1 CE7 ARM qmake 构建，产物用 `ihu-vbf.py pack` 成 VBF。
  - **B. OpenIHU qmlhost（clang，实验）**：无需 Windows/Qt SDK，用 unit 自己的 Qt DLL 建 QGuiApplication+QQuickView 显示 qml/main.qml @768×1024；**尚未做 widget-state 握手**，未在 unit/模拟器运行（QtArbiter 模拟器里不起）。
- unit 上的 Qt：**5.1.0**，MSVC2008 ABI，wchar_t=unsigned short，qreal=float；DLL 在 `\SD2\APL`，插件 `/SD2/APL/Qt/plugins`，QML imports `/SD2/APL/Qt/qml`；**只写 QtQuick 2.0**，无 QtQuick.Controls。

### 5.5 系统要点（docs/system-notes.md）

- **启动链**：`AppLoader.exe` 挂 eMMC（`\SD`、`\SD2`）、查 USB load-mode 钥匙文件 → `Startup.exe`（"SYMBIO"）按内置表分组起应用（组等命名事件）：g1 HMIManager、g2 VehicleFunction、g3 TOM/AMM、g4 Navi/BT/RSM、g5 Player/Radio … g11 QtArbiter … g19 WatchDog。HMIManager/VehicleFunction/Navi 在 OS 镜像，其余在 `\SD2\APL\*.exe`。QtArbiter 跑 `\HDD3\Qt` 的 Qt 包。
- **与 HMI 通信**：原生应用是 HMIManager 的 "FDB server"（经 `UICommonLib.dll`；Qt 用 `QtUICommonLib.dll`/`QtIPCCommLib.dll`）；HMIManager **只连内置客户端名单（~35 个名字，大写比较）里的进程**——新 exe 名不在名单 → 新原生应用无法注册为 HMI 屏幕。故原生 OpenIHU 应用画自己的 topmost 窗口，tile 应用走 QtArbiter。
- **按键**：方向盘/硬键经静态表只路由到 HMIManager 与 QtArbiter；QtArbiter 转发给前台 Qt 应用（`NTF_notifyKeyEvent`），Qt 应用可请求抑制硬键（`NTF_requestSuppressHardkey`）；**原生应用只见触摸、不见方向盘键**。
- **显示/图形**：中控竖屏，GL 表面 **768×1024**；GPU PowerVR（R-Car H2 上 SGX），GLES2 经 `libEGL.dll`/`libGLESv2.dll`，EGL 1.4，RGB565 窗口表面可用；投影（CarPlay/AA）与仪表有独立管线，应用不往那画。
- **coredll**：CE 无 SetEvent/ResetEvent 导出，用 `EventModify(h,3)`/`EventModify(h,2)`（ce.h）。

### 5.6 部署（docs/deployment.md）

- **Qt tile 应用**：刷 APP VBF（新部件号）。VBF 头 `sw_part_type=APP`、`ecu_address=0x1201`、`data_format_identifier=0x00`、无签名；块@`0xFFFFFFFF`=zip 文件名（`0x<PackageID>.zip`），块@`0xFFFFFF02`=zip；块 CRC16-CCITT(init 0xFFFF) 对解码数据，file_checksum=CRC32。刷后 QtArbiter 装包出 tile（预期，OpenIHU 包未确认）。
- **原生应用**：放 `\SD2\APL\OpenIHU\`，由 ihuboot.exe 经 autostart 钩子起。改 app 分区两法：
  - **a. USB load mode（钥匙文件）**：**冷启动**时 `AppLoader.exe` 找 U 盘根目录的 `APL_LOAD_MODE_ON.dat`（内容随意），有则把 U 盘整个 `\APL` 树拷到 `\SD2\APL` 再正常启动。仅真冷启动（彻底断电过夜或 UDS `$11` ECU 复位）触发，熄屏/唤醒不行；只增/覆盖文件，回滚同法拷回 stock。拷贝例程已在 AppLoader.exe 代码确认，**实车拷贝尚未确认**。
  - **b. app 分区 VBF**：app 分区也以 VBF 交付（该 unit 上部件 `32141790`，~243 MB，刷写慢）；用接受修改/未签名 app 块的刷写器可重建，但 SDK 暂无工具，原生应用优先 USB。
- **车上日志**：无串口控制台 → 原生应用调 `ihu_log_to_file()`；Qt 应用写 `data` 文件夹（`\HDD3\Qt\0x<PackageID>\data`）。

### 5.7 模拟器（docs/emulator.md）

- OpenIHU 模拟器套件用 **QEMU**（`qemu-system-arm`，vexpress-a15 机型）启动 IHU 软件；**需自备 unit 固件**（`emmc_real.img`），不在 SDK。
- 流程：拷镜像副本 → `emu/ihu-emu-install.sh` 注入文件（需 mtools；`-- AMM.exe` 把 ihuboot 放进启动表某程序槽，boot group 3 起，无需 autostart 钩子）→ `run-ihu.sh` 指向副本启动（home 屏需 5–10 分钟，QEMU 软件模拟 CPU）→ 看串口日志的 ihu_log。
- 调试：QEMU 加 `-s`，`gdb-multiarch` target remote :1234；镜像加载于 0x10000，用条件硬件断点（各进程共享低地址）。
- **局限**：模拟器只过前几个 boot group，**QtArbiter（故 Qt tile 应用）与 WatchDog 不起**；GPU 是软件替身，性能须实机核对。替身 GL 每次 eglSwapBuffers 直拷全屏（HMI 与应用帧轮流显示）；shader 解释器对顶点 shader 的 `vec4(vec2,float,float)` 构造处理有误（hello-tile 直接传完整 vec4 裁剪空间位置规避）。

---

## 6. 与 aoihu 及本地工作区的对照

| 主题 | OpenIHU | aoihu / 本地工作区 | 交叉价值 |
|---|---|---|---|
| 全屏 CarPlay | **已公开补丁脚本 + 实车验证**（748×840） | aoihu PLAN 的终极目标，原以为锁在 Discord | OpenIHU 给出了 aoihu 想要的可复现公开实现；patch_app/patch_os 是现成参考 |
| Volvo LZSS 0x10 | 窗 1024 **零填充**、10+4 位、CRC16-CCITT 对解码数据 | aoihu `vbf-0x10-codec.md`：Okumura EI=10/EJ=4、环初始 `' '` | 参数一致但**环初值记载不同**，用本地 VBF 实测核对 |
| VBF 容器 | `ihulib.py`/`vbf_tool.py`：VBF+LZSS+LZ4+CE ROM+FAT32 | 本地 `vbf_tool/`、`vbf_analysis/`、`OpenSensus_原始包.vbf` | ihulib 的 CE ROM/LZ4/FAT32 解析可补本地工具链 |
| 硬件 CPU | **R-Car H2 / Cortex-A15**（明确） | aoihu ARCHITECTURE §3 "无公开 CPU/RAM" open | 回答了 aoihu 的 open 问题 |
| QtArbiter / shell | system-notes：HMIManager ~35 客户端名单、widget-state 握手 | 本地 `qtarbiter_*` 反汇编/whitelist/policy 字符串 | 名单机制与本地 whitelist 分析互证 |
| App 包格式 | APP VBF（0x1201、0x00、块@FFFFFFFF/FFFFFF02）、manifest 0x4F49xxxx | aoihu `sensus-app-sdk.md`、本地 `sensus-sdk/`、HelloSENSUS | 包格式与 ID 约定可直接对照本地打包流程 |
| 部署/USB | USB load mode（APL_LOAD_MODE_ON.dat 冷启动拷 \APL） | aoihu USB 契约（地图/语音/VBF） | 原生应用侧载路径，补 aoihu 的 app 分支 open |
| 商业产品 | 明确切割 Aurora/IHU Deployment | aoihu 提到 ihudeployment.com 2026-12-15 发售 | 社区版 vs 商业版边界清晰 |

---

## 7. 法律与风险姿态（仓库原文立场）

- **不分发任何沃尔沃文件**：无二进制、无提取物、无预构建 VBF；需要沃尔沃软件的工具都在**你自己的**文件上跑。
- **自担风险**：改车机软件可能变砖需经销商恢复；**保留 stock 文件以便回刷**；刷写时接稳定电源；**仅驻车使用**，行车勿看屏。
- **非商业**：不卖任何东西，无人获授权代卖；Aurora/IHU Deployment 是独立商业项目，不属于 OpenIHU。
- SDK 自有代码与文档 MIT；沃尔沃/Qt/微软商标归各自所有者；sensus-sdk 有其自身条款（无 LICENSE，参考用）。
- 非沃尔沃/三菱/苹果/谷歌关联或背书；"as is" 无任何担保；刷修改软件可能失保或致主机不可用直至重刷。

---

## 8. 关键常量速查

| 常量 | 值 |
|---|---|
| 硬件 | 三菱 PCB-NAVI-A · Renesas R-Car H2 / Cortex-A15 · WinCE7 ARM · PowerVR SGX · GLES2/EGL1.4 |
| 中控 GL 表面 | 768×1024（竖屏） |
| CarPlay 原车 → 补丁 | 748×480 → **748×840**，视频窗口 (10,72)，30 fps，物理高 150 mm |
| 解码器启动宽度技巧 | 748 宽流报成 **960 宽**（sls13n）；否则 748×840 黑屏；解码器上限 1920×1080 |
| app 部件 | `EXE_32141790.vbf` ~243 MB，block1→~400 MB FAT32，DiPO.exe/DipoClient.dll 在 /APL/ |
| OS 部件 | `EXE_32141792.vbf` ~74 MB，block1→4 MiB LZ4 槽→CE ROM（nk@0x8C000000，ECEC@+0x40，ROMHDR@+0x44） |
| 实车验证构建 | B13 app + B17 OS（解码器编辑对照 B15） |
| VBF 块 | `addr(u32 BE)|len(u32 BE)|data|CRC16(u16 BE)`；CRC16-CCITT poly 0x1021 init 0xFFFF 对**解码**数据 |
| VBF file_checksum | CRC-32(zlib) 对头 `}` 之后一切 |
| APP VBF（Qt 应用） | sw_part_type=APP，ecu_address=0x1201，data_format=0x00；块@0xFFFFFFFF=zip 名、@0xFFFFFF02=zip |
| Volvo LZSS 0x10 | MSB-first；1+8bit 字面量；0+10bit p+4bit n 复制 n+2（p=0 结束）；环 1024 **零填充** |
| OS LZ4 槽 | checksum(u32 LE)|decoded size(u32 LE)|frame size(u32 LE)+裸 LZ4；checksum=槽内小端字 32 位和 |
| Qt 应用 ID | PackageID `0x4F49xxxx`（"OI"），PartNumber `49xxxxxxAA`；manifest UTF-16LE BOM、CR CR LF、FormatVersion 4 |
| unit Qt | 5.1.0，MSVC2008 ABI，wchar_t=unsigned short，qreal=float，仅 QtQuick 2.0 |
| 原生应用路径 | `\SD2\APL\OpenIHU\`；USB 钥匙文件 `APL_LOAD_MODE_ON.dat`（冷启动） |
| 编译 target | `thumbv7-pc-windows-msvc -mcpu=cortex-a15 -mthumb -mfpu=vfpv4-d16 -mno-movt -fshort-wchar` |
| 链接 | `/machine:arm /filealign:0x1000 /subsystem:windows /entry:ihu_arm_entry /nodefaultlib /base:0x10000 /merge:.rdata=.data` |
| PE 修复 | Machine THUMB 0x1C2，子系统 WINDOWS_CE_GUI 9，版本 7.0，导入/导出目录 4 字节对齐 |
| 模拟器 | QEMU qemu-system-arm vexpress-a15；gdb :1234；镜像加载 0x10000；QtArbiter/WatchDog 不起 |

---

## 9. 推荐阅读顺序

1. `README.md`（社区定位与已达成）
2. **`docs/carplay-fullscreen/README.md` → `PATCHES.md`**（全屏 CarPlay 方案与每一处补丁；headline）
3. `sdk/README.md`（SDK 总览、两类应用）
4. `sdk/docs/system-notes.md`（启动链/HMI/按键/显示——理解平台）
5. `sdk/docs/toolchain.md`（clang/lld、thunk、softfp、ARM 入口）
6. `sdk/docs/native-apps.md` / `qt-apps.md`（两条应用路线）
7. `sdk/docs/deployment.md` / `emulator.md`（部署与模拟器）
8. 脚本源码：`docs/carplay-fullscreen/ihulib.py`（容器库）、`patch_app.py`/`patch_os.py`（补丁表）、`sdk/tools/*`

---

*本说明基于 2026-12-23 的公开仓库快照（HEAD 86e343f8）编写；仓库近期高频更新，引用前请核对本地镜像或上游最新提交。*
