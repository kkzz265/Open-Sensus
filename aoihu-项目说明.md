# aoihu 项目说明

> 本文档是对 GitHub 公开仓库 **venraij/aoihu** 的中文解读与本地镜像说明。
> 编写日期：2026-12-22 · 依据提交：`2a0fb9baff7ca6e75ff48aaebeb1dd0d0b1f1af5`（main，2026-12-22 10:58 UTC）
> 本地镜像：`D:\工作\Sensus车机\aoihu\`（183 个文件，11,306,084 字节，已逐文件通过 git blob SHA1 校验）
> 仓库地址：<https://github.com/venraij/aoihu>
>
> 注意：本文是压缩转述。仓库原文对每条结论标注 **proven（已证实）/ inferred（推断）/ open（未解）** 并逐条引用来源；
> 在据此做任何硬件操作前，请以对应原文档的标注为准。
>
> **本地核对更正（2026-12-22，详见 §13）**：本说明 §5.5/§11 曾把作者两个大 VBF 的 `0x246` blob 起点、
> 非零 `loc` 等样本特征写成通用规则；本地经典 SPA_APPLICATION App VBF 为 **210 B 头、从 0xD2 开始、loc 全 0**，
> 目标路径由 manifest 的 `P/F` 表达。§5.2/§5.6 的 Manifest 平台代号与“App via usb/VBF”边界也补了本地证据。
> 已就地加注；冲突处**以 §13 为准**。

---

## 1. 项目概览

| 项 | 内容 |
|---|---|
| 定位 | 沃尔沃 Sensus（SPA 平台）车机 IHU 的**更新机制逆向研究** + 可复用工具链：更新投递、载荷容器与密码学、IHU 安装行为、App SDK |
| 终极目标 | DIY 一个 **USB 可安装的全屏 Apple CarPlay**（见 `docs/PLAN.md`），不依赖商业产品 |
| 作者 | VenRaij（Nick van Raaij） |
| 目标车辆 | Volvo **V60 T6 Twin Engine MY2020**（SPA，整车类型 225，发动机 B4204T46），WinCE Sensus |
| 创建 / 最近推送 | 2026-12-09 / 2026-12-22（持续高频更新） |
| 语言 / 许可 | Python 为主（工具纯标准库）；另有 C#/.NET 移植、C++/Qt 车机应用、shell 脚本。**LICENSE 文件为 MIT**（GitHub 元数据显示 "Other"，以文件为准） |
| 社区关系 | 受 [OpenIHU](https://openihu.com) 启发，研究成果将共享给该社区；OpenIHU Discord 目前关闭 |
| 范围界定 | 仅 SPA 平台 WinCE Sensus（类型 224/225/227，MY2019–2022；XC90 2016+、XC60 2018+、S90/V90 2017+、XC40 2018+、V60/V40）。**排除** Android Automotive（MY2023+）与 P3 "Sensus Connect"（类型 234/235/236/238/256） |

**研究方法论**：所有文档每条结论标注 proven / inferred / open 并内联引用来源；工具只用 Python 标准库、CLI 形态；
二进制不进 git（研究材料放 gitignore 的 `artifacts/`，仅 `tjs/` 的公开 NHTSA PDF 例外）；
离线单元测试 + CI；`test_doc_links.py` 强制文档索引一致。存在 **lab（私有工作层）→ public（法律中性公开层）** 的双层发布流程（`scripts/sync_public.py` 单向同步，共享路径必须字节一致；curated 公开文档手工改写，不自动同步）。

---

## 2. 本地镜像与校验

- **内容**：main 分支全部 183 个公开文件（docs 30、tools 107、scripts 7、apps 14、tjs 20、.github 1、根部 4）。
- **校验**：对每个文件计算 git blob SHA1（`sha1("blob <size>\0" + 内容)`），与 GitHub API 文件树逐一比对，**183/183 一致**，无缺失/多余/损坏。
- **获取方式**：本机直连 GitHub（raw/codeload/jsDelivr/各镜像）均被重置；系统配置的代理端口 `127.0.0.1:33210`（HTTP/SOCKS5 混合）启动后，因受限进程内 Schannel 无法取得 TLS 凭证（curl/PowerShell HTTPS 全失败），改用捆绑 Python 的 **OpenSSL** 走 CONNECT 隧道从 codeload 下载官方 zip（8,468,546 字节）后解压。
- **附带产物**（位于 `D:\工作\Sensus车机\.pip_tmp\`）：
  - `aoihu-main.zip` —— 原始压缩包备份；
  - `dl_aoihu.py` —— 代理隧道下载脚本；
  - `extract_verify.py` —— 解压 + 全量 SHA1 校验脚本。
  - **更新镜像**：保持代理开启，依次重跑这两个脚本即可（脚本会重新拉取文件树并校验）。
- **不在镜像内的内容**：`artifacts/`（抓包 pcap、下载缓存、解码输出、研究源材料、恢复的部署脚本等）被 gitignore，本就不公开；仓库无 Releases。

---

## 3. 仓库结构

```
aoihu/
├── README.md / LICENSE(MIT) / .gitignore / .gitattributes
├── .github/workflows/tests.yml      # CI：ubuntu-22.04 + Python 3.9，unittest 离线测试
├── docs/                            # 全部研究文档（30 篇）
│   ├── PLAN.md                      # 总计划：全屏 CarPlay，Phases 0–6 + Track G
│   ├── RESEARCH.md                  # 研究综述（2026-12-08，架构章节已被 ARCHITECTURE 取代）
│   ├── ARCHITECTURE.md              # ★ 权威架构汇总（2026-12-21，证据分级）
│   ├── README.md                    # 文档总索引
│   ├── navigation/                  # HERE 地图投递 + 容器 + 已安装地图卷（6 篇）
│   ├── apps/                        # App SDK（2 篇）
│   └── updates/                     # 更新工具链 / USB 契约 / VBF / 在位提取（18 篇）
├── tools/                           # 纯 stdlib Python CLI + .NET 移植 + 测试（107 文件）
│   ├── sensus_gui.py / sensus_update.py / sensus_dl.py   # 官方更新工具重实现
│   ├── map_enc.py / mapimg.py / nds_container.py / sha256sums.py
│   ├── vbf_inspect.py / vbf_make.py / vbf_lzss.c
│   ├── sensus_sdk.py                # App 脚手架/打包/部署/netcheck
│   ├── hotspot_host.py / ihu_sniff.py / ihu_mitm.py / mdns_responder.py
│   ├── smb_dialect_probe.py / udp_probe.py / block_probe.py / capture_inventory.py
│   ├── make_cert_sha1.py / verify_cert_sha1.py / packages.json
│   ├── sensus-cs/                   # C# .NET / GTK4 移植（Core + Gui + 72 项单元测试）
│   └── tests/                       # 离线测试 + 字节级 fixtures（.dec/.cmp）
├── scripts/                         # 流量观测变体 A–E + sync_public.py（7 文件）
├── apps/FileExport_app/             # 车机 Qt 应用源码：文件浏览 + 导出 USB + HTTP 服务（14 文件）
└── tjs/                             # 19 份公开沃尔沃 Technical Journal（NHTSA PDF）+ 目录 README
```

---

## 4. 目标与路线图（docs/PLAN.md）

**完成定义**（在作者的车上）：iPhone 插 USB → CarPlay 渲染在**整个竖屏中控**上；保留 stock 行为（空调、倒车影像、方向盘按键、原车音频通路、mic/Siri）；（若配置允许）手机导航上 12.3" 仪表 DIM；**从 U 盘安装与更新**，可干净回滚；无永久硬件改动；经得起休眠/唤醒、拔插、倒车打断、1h+ 连续使用。

**三条实现路径**（Phase 2 逆向后决策）：

| | A. 补丁 stock CarPlay | B. 自写接收器应用 | C. 商业产品 |
|---|---|---|---|
| 思路 | 让原车 CarPlay 组件请求/占用全屏表面 | 在重构 SDK 上从零构建 CarPlay 接收器 | 安装 ihudeployment.com 产品 |
| 工作量 | 低–中 | 极高（iAP2 + MFi 认证 + H.264 解码 + 音频 + 触摸 + DIM，CE7/Qt 5.1.1） | 低 |
| 风险 | 中（未签名二进制补丁） | 高（CE7 长尾怪癖） | 低技术 / 许可未知 |
| 先例 | 保时捷 QNX 机型补丁 CarPlay 分辨率 | 商业产品存在 → 3.0–3.2 上可行 | — |

车主约束：**不依赖商业产品**，走 DIY（A 或 B）。

**阶段**：
- Phase 0 识别目标（车型已确认；IHU 硬件代际 3.0/3.1/3.2 与软件版本待确认，MY2020 大概率 3.2）；
- Phase 1 访问与材料（规划自有 IHU dump，材料存 `artifacts/` 不再分发）；
- Phase 2 逆向 stock CarPlay 组件（定位 `\HDD3\Qt\0x…` 包或独立 EXE、几何决定机制、USB→iAP2→MFi→解码→显示全数据通路；工具 Binary Ninja/Ghidra PE32 ARM + QtArbiter 日志）→ **决策门**；
- Phase 3 工具链搭建（Windows VM：VS2008 vC9 + Qt 5.1.1 CE7-ARM；从实机 DLL 生成导入库；先部署 sensus-sdk 预编译示例验证安装路径）；
- Phase 4 原型（按选定路径增量实现）；
- Phase 5 USB 可安装打包（复刻 stock 检测+安装；候选：官方更新器接受的更新 / SBL 刷写 / 侧载+安装器应用）；
- Phase 6 验证矩阵（音频、Siri、空调弹窗、倒车延迟、DIM、休眠×10、拔插×10、官方 OTA 后存活、完整回滚演练）。
- **Track G**：在位（不拆机）IHU 提取，与上述并行。

**当前状态**：PC 侧工作已完成并验证（分发链破解、地图解码、VBF 编解码、SDK 工具）；
**最大瓶颈是车端使能**——实机入站 TCP 全静默，telnet/共享不可见，SPA 工程模式启用方法无公开文档。

---

## 5. 关键技术结论

### 5.1 平台架构（docs/ARCHITECTURE.md，2026-12-21 汇总）

- **OS：Windows Embedded CE 7，ARMv7**（proven：PE32 CE 可执行文件、COFF machine `0x01C2`、MSVC/eVC C++ ABI、`coredll.dll` 序号导入、进程表含 `NK.EXE`）。论坛"QNX 说"被二进制证据否定。
- **应用平台：Qt 5.1.1**（`QtVersionRequirement = 511`），QML 应用。
- **硬件**：IHU 3.0/3.1/3.2 三代，三菱 Melco（Sanda 工厂）制造；DoC 身份 NR-0V（MY2020+）/ NR-1V（MY2021+）；3.0/3.1 模拟 mic（3 同轴）vs 3.2 数字 mic（2 线，推断）；存储代际 90GB HDD → 120/128GB SSD（社区推断）；当前软件 **SW 5.0.5**；**无公开 CPU/RAM 数据**。整机可 3.0→3.2 互换但需 VIDA 市场证书重载（推断）；VIN↔配置绑定会拒绝不匹配的软件重载（proven，社区文章）。
- **存储布局**：OS 在板载 flash（推断）；**HDD2 = FAT32 地图卷**（proven：Melco 市场镜像就是它的裸 dump）；**HDD3 = Qt 应用树** `\HDD3\Qt\0x000000XX\`（proven）；硬盘 ATA 密码保护，克隆需先付费解锁（推断）。
- **进程清单**（AMI 实机 dump，2026-12-09，约 40 进程，~545MB mapped / ~3.7GB 跨进程）：
  `NK.EXE`、`shell.exe`、`HMIManager.exe`（最大 HMI 进程 ~241MB）、`Navi.exe`（~142MB）、
  **`MapUpdate.exe`（USB 地图安装器）**、**`OTAManager.exe`（OTA 路径）**、**`AndroidAuto.exe`（AA/CarPlay 组件，Phase 2 目标）**、
  `QtArbiter.exe` / `QtPreloader.exe`（shell 栈）、`DIMmanager.exe`、`VehicleFunction.exe`、`CamRecv.exe`、
  `TEL/BT/Radio/Player/WLAN/ADB/Telematics/Communication/Diag/FileCleaner/HFDebugIF/WatchDog.exe` 等。
  **清单中无 telnet/SSH/FTP/SMB 服务进程**——与入站 TCP 静默测量一致。`ADB.exe` 存在但依赖前需验证。

### 5.2 App 平台与 shell 契约（docs/apps/sensus-app-sdk.md，REA 7.0 + Hopper 对预编译示例验证）

- **shell**：`QtArbiter.exe` 从 `ManifestFile.ini` 发现/启动应用（`[AppMng] CreateProcess(%s %s)`）。
- **包结构**：编号槽位 `\HDD3\Qt\0x000000XX\`，`app\`（EXE、ManifestFile.ini、icon.png、tile.png、qml\main.qml、SpaComponents\ 框架模块、languages\*.qm 29  locale）+ `data\`（可写状态）。
- **Manifest 关键字段**（作者较新车型 FormatVersion 4；本地经典样本为 FormatVersion 1 / Qt510 / 0x5A5A…，见 §13）：
  `PackageID`（决定槽位目录）、`ViewProcessName`（必须匹配 EXE 名）、`QtVersionRequirement=511`、`UseApplicationMemory`、图标路径、本地化节。
- **示例应用静态导入 = 6 个**（`IVIExtension.dll → QIVIBuiltInSystemUI`，包装 `QVICIFBuiltInSystemUI`；完整接口远不止 6 个，见下方本地核对）：
  ctor、`requestGetStartUpInformation`、`getWidgetAttribute`、`reportWillSetWidgetStateCompleted`、`reportDidSetWidgetStateCompleted`、`requestSwitchImageOperationOnTile`。
  握手流程：shell 通知（notifyWill/DidSetWidgetState）→ 应用应用新 `SystemUI_LayoutInfo` → 应用报告完成（PausingResult/DrawingResult）。
  > 本地核对：6 个是**该预编译示例的静态导入**；本地 `sensus-sdk/lib/IVIExtension.def` 中仅 `QIVIBuiltInSystemUI`
  > 就有 49 个导出（`IVIExtension.h` 还有更多），HelloSENSUS 也使用 `RequestFullScreenView` 等接口。完整契约不止 6 个。
- **几何**：`SpaApplicationArea` 固定 **768×1024** 根画布；`SpaFullscreenView` **758×828 @ y=84**；HMI layout state 4 → `RenderStateFullscreen(3)`，state 5 → `RenderStatePageGroupView(2)`。**全屏表面本身是容易的部分**。
- **PackageID**：stock 应用 0x02 Glympse … 0x42 VoiceNote；sls13n 示例用 0x7B；第三方段 **0x80–0xFF 只是作者实验室约定**；量产 shell 是否接受未签名 PackageID = **open**。
  > 本地核对：本项目经典 SPA 样本的官方槽位是 `0x5A5A0002/0x5A5A0004`，自研 `HelloSENSUS 0x5A5A0100` 已台架安装成功；
  > 说明中的 0x80–0xFF 与 FormatVersion=4 / QtVersionRequirement=511 属作者较新车型，不是本项目硬规则（§13）。
- **文件系统访问**：SDK 应用用 QDir/QFileInfo/QFile + 原生 CreateFileW；SDK 源码中 `FrameworkObject.fileAccessibility` 默认 **true**，路径解析器接受绝对路径（对运行中应用为强推断）。**核心未解：运行中的 app 能否看见并写 USB 盘卷**（SDK 中零 USB 提及）。
- **构建配方**：Windows VM，VS2008（vC9）+ Toradex Qt 5.1.1 CE7-ARM qmake/nmake；`SENSUS_SDK` 环境变量指向 SDK runtime（`sdk/spa/sensus_spa.pri`）。
- **公开 SDK**：sls13n/sensus-sdk 是唯一公开 WinCE7-ARM 二进制语料（重构头文件、ce7-arm 导入库 stub、SpaApplicationViewer 元对象 parity：33 属性/104 方法/32 信号；示例曾在实机运行）。**无 LICENSE → 仅作参考/学习，复用代码前须征得作者同意**。预编译 `HelloWorld.exe`（56KB）、`TransparentHole.exe`（224KB）可作部署载荷。

### 5.3 更新分发链（PC 端已全链路打通，proven）

```
bootstrap EXE（按区域 slug）→ manifest XML → 节点列表 → 包文件（纯 HTTP，无鉴权）
```

- `GET https://sensusupdate.volvocars.com/windows/spa/{slug}` → bootstrap EXE（2,452,424 B；russia 2,497,128 B），.rdata 内嵌 **5 个 24-hex UTF-16 ID**：`[appPartner, vehiclePartner, mapPkg, uiPkg, appPkg]`（idx2 = 该区域车辆包 ID）。
- manifest：`http://cache.manifests.reloadedtech.com/manifests/<packageId>/current.xml`
- 节点列表：`…/nodes/<partnerId>.xml`（`node9/10/12/15.reloadedtech.com` + `node14.rti-cdn.com`，加权 CDN）
- 数据：`http://<node>/packages/<partnerId>/<packageId>/<versionId>/<file>`，按 manifest 的 `chunksize` 做 HTTP Range GET。
- 完整性：`<checksums>` = **每块 CRC32 链**（每块 8 个大端 hex 字符）；`<md5>` = 整文件。
- 地理围栏：manifest 每版本带 `policy` + `countryCodes`；国家判定来自 `http://events.analytics.reloadedtech.com/geo-location`。
- **枚举关闭**：S3 桶对一切列表请求返回 403，包 ID 只能来自 bootstrap 或 IHU 侧。
- 官方更新器 **Sensus Update SPA v1.3.2**（Reloaded Technologies 构建）：appPkg `54e40ff89bafa20b9035c67e` → `SensusCompressed.exe`（137,856 B，PE32 i386 GUI）+ `SensusCompressed.7z`（12,784,001 B）；2026-12-17→12-21 复查字节未变。
- 重实现：`tools/sensus_dl.py` 下载+验证与官方工具（Wine 运行输出）**sha256 一致**；GUI/CLI 跨 Linux/Windows/macOS，无需 Volvo 账号。

**已知区域包**（2026-12，地图版本 1560）：

| slug | 产品 | packageId | 布局 |
|---|---|---|---|
| benelux | EU_UR146_BE-LU-NL | `54d0c8ef9bafa209404b32cd` | DBINFO + zip（.enc 成员） |
| europe | EU_904 | `546a1287ef91100850d3e1c3` | Melco MUD 裸分卷镜像（60×1GiB） |
| germany | EU_UR142_DE | `54d0c8b49bafa209404b32cb` | DBINFO + 分卷 zip |
| france | EU_UR149_AD-FR-MC | `54d0c9839bafa209404b32d3` | DBINFO + 分卷 zip |

.NET 版自动刷新（上游 MIT 表 `bwesterb/volvo-sensus16-maps` regions.go，约 72 区域）已实测新增 italy（`EU_UR151_IT-MA`，`54d0cc169bafa209404b32d5`，U 盘输出通过官方全量验证）、russia、arabia、africa-and-middle-east 等；2026-12-21 的研究复查另见 11 个新 slug（含 japan `SPA_JP` v26w46）。

### 5.4 地图 .enc 加密与 NDS 容器（docs/navigation/ + sensus-update-tool-analysis.md §5.6–5.7）

- **已破（2026-12-10）**：按文件家族**重复 8 字节 XOR**。NDS 家族密钥 **`921bb96a64e019af`**，在全部 21 个 NDS 成员上证明（零串 + 共享 64B 头 + 公共 trailer；最大 539MB FTS 验证通过）。
- 容器几何：**8B 头 + 4KiB 块 + trailer**；magic `fd2b1503cc064d0e…`，trailer `1688cbb06ea51fe7`。
- 21 个 NDS 家族 + 6 个 zcf 成员已破；fcf/sha256sums 大概率同钥。
- **未解**：`DBINFO.ME`（已知明文恢复 57B keystream；判定为 CBC 类 8 字节块密码、固定 IV、PKCS#7 填充；GF(2) 亲和性测试非线性；DES/Blowfish/CAST5/RC2/RC5/IDEA 扫描 0 命中）；`PICTURE.BMP`（两个候选 XOR 密钥均失败）。
- 工具：`map_enc.py`（decrypt-zip 流式解密整个 Benelux zip ~1.3GiB 并验证 trailer/magic；encrypt 对称重加密字节精确；**pack-zip 重打包 46/46 成员与官方字节一致**，仅容器 deflate 差异）。
- NDS 容器结构（64B wrapper 语义、SQLite filestore trailer）见 `nds-container.md`（NDS.Live 规范 + HERE NDS/NDK/FileStore + bwesterb 旁证）；完整结构解析待 IHU 二进制。
- SHA256SUMS 清单：**Europe 已安装卷格式已解**（577 条 ASCII 记录，84,387B）；Benelux 513 槽位本体 open。
- 市场镜像 = **HDD2 卷的裸 FAT32 dump**（proven）：Europe EU_904 共 63 文件 / 59.05GiB；part001 即 FAT32 卷（label HDD2），根目录 `$RECYCLE.BIN/`、`SYSTEM~1/`、`MAP_DATA/`、`SHA256SUMS.TXT`；`mapimg.py` 做 BPB 解析/FAT 链行走/SFN 目录/文件提取。

### 5.5 VBF 容器与 0x10 载荷编解码（docs/updates/vbf-ihu-install.md、vbf-0x10-codec.md）

- **容器**（proven，作者的两个官方大 VBF 全文件 RE）：v2.5 明文头（generator "Convert HB2 to VBF For SPA" v2.5.36/35），头以 `}` 结束；
  载荷 = blob 链 **`[loc u32 BE][size u32 BE][data][crc16 u16]`**，从 header 结束处走到精确 EOF；
  **作者这两个大包的起点为 0x246——不是所有 VBF 的固定值**：本地经典 SPA_APPLICATION App VBF 的 header 为 210 B，
  首块 off 为 **0xD2**，block header 的 `loc` 全为 0，目标路径由 manifest records 的 `P/F` 表示（详见 §13）。
  `file_checksum` = 整个 blob 区的 **CRC-32（IEEE）**（本地 V3 的 blob 区从 0xD2 起，`crc32(file[0xD2:])` 命中）；
  `loc` 非零的目标镜像偏移语义仅适用于作者的大包；`ecu_address=0x1201`、`sw_part_type=EXE`；
  **SPA 路径无签名字段**。
- **0x10 编解码已解决（2026-12-13）**：标准 **Okumura LZSS，EI=10 / EJ=4**（P=1，F=20，环形缓冲 1024；作者解码器初值全 `' '`，
  本地 `vbf_core.py` 为 1007 个 `' '` + 17 个 0；实测两者对 V3/Hello427 输出相同，列作待统一细节；MSB-first 标志位流，mask 128 右移）：
  标志 1 → 8-bit 字面量；标志 0 → 10-bit 偏移 i + 4-bit 长度 j，**i==0 = 流结束**，否则从 `buffer[(i-1+k)&1023]` 复制 j+2 字节（匹配长 2..17）；
  `len` 字段 = 压缩后长度；**每 blob CRC16 = CCITT-FALSE（poly 0x1021），对解压后数据**——两个官方 VBF 共 **11/11 blob 全部验证通过**。
  早期"专有编解码、deflate 排除"的结论是首版解码器 bug（终止符语义），文档保留完整纠错轨迹。
- **载荷身份**：Gracenote `31667039AA.vbf`（2,804,498,761 B，md5 `F981540EDA60E9338B65A2B2F1CF3610`，2017-05 起未变）= **5 个链式 SQLite CDDB 库**（album_storage 198,295 / contrib 215,868 / track_table 1,119,145 / images_300x300 114,537），构成一条连续 loc 链；
  speech `31494215AA.vbf`（1.86GiB）= **1.98GB MSDOS5.0 FAT 卷**（ASR/SDS/TTS，Nuance 风格）+ SDS 语言 zip + 版本 INI。
- **生成侧完整**：`vbf_make.py`（Okumura 编码器 + 容器打包器）生成的 `my_custom.vbf` 自校验全绿；`vbf_inspect.py`（+ C helper `vbf_lzss.c`，首次使用自动编译）做容器行走 + 解码。
- **open**：IHU 侧是否接受自制 VBF（F2）；0x10 的 IHU 侧解包器定位（MapUpdate/OTAManager/SBL，grep `LZSS`、`data_format_identifier`、`Convert HB2`、`FordSWDL005` 等）。
- 公开旁证：Sirse/VolvoTools 提交记录参数（EI=10/EJ=4/P=1、CRC 覆盖解压数据）但拒绝 packed 文件；qvbf（Okumura 公有领域 lzss.cpp）与 VBFeditor（实际解码 0x10）为 Ford 系工具，参数与 Volvo 一致；Ford 谱系名 **FordSWDL005**（VBF 2.4 起，Fusion/MK5 时代），Ford 侧可能再叠 AES-CBC，SPA 路径仅压缩（熵 7.879，无 AES 迹象）。

### 5.6 USB 安装契约（docs/updates/ihu-usb-contract.md、research-usb-install-package.md）

**四类产品全部裸文件平铺 U 盘根目录**（raw 文件名、无包裹文件夹、一盘一类）：

| 产品类 | 盘根内容 | 检测依据 |
|---|---|---|
| 区域地图增量 | `<REGION>_<rel>.DBINFO` + `<REGION>_<rel>.zip`（成员全 .enc） | DBINFO 的 MAP-PN/RegionID；zip 成员 = .enc 容器 |
| 市场地图镜像 | `CHECKSUM`（540B，60 行每 part CRC32，首行 `fb00a43c`）+ `DBINFO.ME` + `MapImageSPA.001..060` + `MelcoMapUpdateMain_SPA.dat`（63 文件） | MUD 文件标识（EU_904）、Compress=0、40-hex `//Signature` 全零 |
| 语音 | 单文件 `31494215AA.vbf` | 明文 VBF v2.5 头 |
| Gracenote | 单文件 `31667039AA.vbf` | 同上（**VBF 单独即够，无旁文件**） |

- 写入规则（proven）：FAT32/exFAT/NTFS 均可；官方工具**从不格式化**；按 manifest `f.Path` 裸写；一盘一个镜像 XOR 区域集；DBINFO.ME 先 `.part` 下载最后改名。
- `DBINFO.ME`（Europe，盘上明文）= `DBINFO.ME_EU_Ver1.0` INI：Display<Market>、FilePath 映射（PARAM3=PARAM3.ME…）、SW-ID、`MAP-PN=32433752 AA`、`hmiver=EUROPE SPA 1560 260818.00`。
- **安装顺序**：基础地图必须先装（TJ 36745.1.1："installation will not start"）；同一盘上语音 VBF 先于地图安装（TJ 30991，type-256/P3 实例）；恢复出厂受 SW 版本 + Total Upgrade 门控（TJ 36507.2.0）。含 app 分支的通用检测顺序 = open（F2.1）。
- **签名**：地图路径 Volvo 自己发全零 `//Signature` → **未观察到签名强制**（完整性靠 CRC 文件）；VBF 头无签名字段；系统软件路径（VBF/SBL）的验证规则仍未证（F2.2）。
- **App 安装**：官方只走 **OTA / Download Center**（TJ 31543.4.3 流程图；TJ 30592 为 P3 时代），**USB 只用于系统/语音/地图**；`SENSUS_APP/` 目录约定是本仓库自创（lab），侧载接受度 = open（F2.5）。
  > 本地核对补充：官方路径结论成立；但本项目台架已有**自研 App VBF 安装成功**的实测记录
  > （`vbf_tool/README.md` `BENCH_UPGRADE_HELLOSENSUS`，CL/2029127/AV427，非干净状态，运行未单独确认）。
  > 因此“App via custom VBF = OPEN”对我们台架至少已走到安装层；仍不能外推到未知 PackageID/干净状态。
- App-install 服务器：目录由 Volvo 服务器驱动（Power6）；Gracenote VBF 目标区域**零空闲空间**（无注入 config 条目余地）；改/增 app 服务器 = PLAUSIBLE-BUT-UNPROVEN，**config 位置 + TLS 信任**是两个 open 门。

### 5.7 实机网络行为（20+ 次抓包，作者自己的车；capture-analysis.md / ihu-inplace-access.md）

- **WiFi**：加入车主自建 AP（SSID+PSK 输一次后自动重连）；client MAC `c4:f8:39:83:d0:38` **全球唯一**（U/L 位=0，EUI-64 `fe80::c6f8:39ff:fe83:d038`），19/21 次抓包字节一致（早期"随机 MAC"标签已更正为 open）；车内网段 `192.168.55.0/28`，DHCP 路由 `192.168.55.1`。
- **DHCP 指纹**：option 60 vendor class **`udhcp 1.24.1`**（WinCE 上的 BusyBox 衍生网络组件，推断）；option 55 `[1,3,6,12,15,28,42]`（28 未解）；option 61 `01c4f83983d038`；option 12 hostname **`ISTA-VCCYV1ZWBFDL1378056`**（ISTA- 前缀 + VIN 派生标识，推断）。
- **TLS 两套栈**：97B legacy hello（:443，**无 SNI**，×355）、517B modern（:443，SNI `1.cep…`/`cepdl…`，×63）、307B（**:8883 MQTT**，无 SNI，×13）、129B 离群（×1）。legacy 无 SNI → 服务端按 IP 路由/固定（推断）。
- **固定信任**：对自签证书回 `TLSV1_ALERT_UNKNOWN_CA` → 车机用自己的 CA  store 验链，**自签 MITM 死路**（proven）。
- **CENP 链 + MQTT**：`cnep → cnep.prod.c3 → ELB` CNAME 链；:8883 MQTT 发往 52.17.121.192 / 99.81.215.160 / 46.51.166.40；**MQTT 腿在 :443 应用网关握手成功后才发**；`cepdl` 是独立下载端点（E-225703 中 ×1,568）。
- **服务端身份绑定**：IHU↔Volvo 服务器 TLSv1.2；下载请求携带 **VIN**；Volvo 匹配 VIN↔IHU 唯一编号并在不匹配时阻断（社区抓包，推断）。
- **入站 TCP 全静默**：1–65535 全端口扫描（2026-12-16，~17 分钟）无 RST、无应答、无 ICMP port-unreachable；E-132534 内 65,535 个不同 dstport 全 SYN-only；车机从未主动 TCP 连 AP 地址；过滤器协议无关（通用探测已证，协议特定 UDP 探测待做）。**stock 无 telnet/SMB/FTP 监听**——sls13n 的 telnet:23@`192.168.10.127` 是*他的*机器（疑似工程模式使能）。
- **DNS**：完整递归行走——根服务器（按名且按 IP）、gTLD（`192.x.30` 家族，PTR 证明）、权威 NS（`ns-*.awsdns-*`）按名直查、CNAME 链跟随；不可解析名重试风暴（cnep 单次 ×137,459）；**跨网络缓存 nameserver**（换网后仍查旧 iPhone 网关 `172.20.10.1`）；解析器不满意时**按 IP 直查 CSC NS**（`204.74.66.1`=udns1.cscdns.net、`204.74.111.1`=udns2.cscdns.uk，PTR 证明）。
- **缓存 IP 直连**：有过真实 DNS 会话后，直接拨缓存端点、无新 DNS（如 `52.18.243.11:443`，每连接 SYN×3）。
- **开机 FTP 占位**：每次运行恰好一个 0 字节 SYN 到 **`192.0.32.9:21`**（目的地含义 open；该地址不属 RFC5737/1918，早期范围标签已更正）。
- **NTP**：DHCP 请求 option 42 但所有抓包**零 NTP 流量**（是否走 LTE 同步 = open）。
- **IP 栈**：UDP TTL 64 / TCP TTL 127（双栈或按协议默认 = open）；链路本地 IPv6（EUI-64），仅 MLD+RS，无 DHCPv6、无全局 IPv6。
- **mDNS**：整个语料**零车机 mDNS 查询**（12-13 那次 `_smb._tcp.local` 扫描溯源为笔记本发出，归因已更正）；但 **2026-12-15 实测车机开机自扫 Bonjour**：`_smb._tcp.local` + 6 种服务类型，RFC1035 压缩 question；**应答线格式已对 avahi 字节验证**（PROVEN），SMB 会话端口 139；车机对应答的 follow-through = **open**。

### 5.8 在位提取（Track G，不拆机；ihu-inplace-access.md / research-no-mechanical-file-export.md）

候选向量（排序）：hotspot telnet/SMB 拉取、**EEL-to-stick**（TJ 32044，Volvo 自己的写盘流程）、UI 按键组合（hold rewind+fast-forward → "written to HDD"）、**VIDA "IHU Export Log Files"**（TJ 31602 谱系 + TJ 31295.1.9，覆盖本车）、payload pull。
- SPA 工程模式启用**无公开文档**（d5t5.com 只有 P3 时代 HOW-TO；OpenIHU 材料 Discord 门槛，Discord 关闭中，swedespeed 泄露的邀请链接已过期）。
- **公开缺口（NEGATIVE list，2026-12-21）**：无完整 SPA WinCE HDD 镜像、无 IHU/OS VBF reload 文件、无 SBL/NK.nb0/EBOOT.nb0、无 security-code 清单、无 stock CarPlay/AA EXE、无工程模式文档。
- 社区线索：Power6（swedespeed 663122）提供 HDD 提取；TechInTheCloud（r/CarHacking，2023-08）经 SATA 密码移除拉过 SPA HDD 镜像但从未发布。
- `apps/FileExport_app` 即为逐级验证访问阶梯设计的探针应用（见 §6.4）。

---

## 6. 工具链清单

### 6.1 地图更新工具（官方 Sensus Update 重实现）

| 文件 | 作用 |
|---|---|
| `sensus_gui.py` | tkinter GUI（Linux/Windows/macOS） |
| `sensus_update.py` | CLI + 共享逻辑：`list / inspect / geofence / download / verify / usb / bootstrap`；目录、地理围栏、布局、ID 提取 |
| `sensus_dl.py` | 下载引擎：manifest/node 解析、分块 Range GET、断点续传（.part）、每块 CRC32 + 整文件 MD5 验证 |
| `packages.json` | 区域/包目录 + 来源注记 |

流程与官方一致：选包 → 选目标（自动检测可移动盘，检查容量/文件系统）→ 并行 3 文件下载 → 验证（"Check Download"）→ 弹出插車。
安全姿态：地理围栏阻断不可 GUI 覆盖（CLI 有 `--force`）；写盘前确认；容量不足硬阻断；**从不格式化/删除**；续传状态存 per-OS state 目录。

### 6.2 载荷/容器工具

| 文件 | 作用 |
|---|---|
| `map_enc.py` | .enc 家族 XOR 编解码：decrypt-zip（流式 ~1.3GiB + trailer/magic 验证）、encrypt（字节精确往返）、pack-zip（46/46 重打包一致） |
| `mapimg.py` | FAT32 地图卷读取：BPB 解析、FAT 链行走、SFN 目录、文件提取 |
| `nds_container.py` | NDS 家族容器解析：64B 头字段（magic/type/file-id/group）、块几何（size ≡ 8 mod 4096）、trailer 校验；dump 解密成员 |
| `sha256sums.py` | SHA256SUMS 清单：Europe 577 记录格式 + Benelux .enc 槽位视图 |
| `vbf_inspect.py` | VBF 容器解码 + 载荷解包：blob 链 EOF 精确行走、file_checksum CRC-32 校验、decode/decode-all（0x10 LZSS）、每 blob CRC16 校验 |
| `vbf_make.py` | VBF 生成器：Okumura LZSS 编码 + 容器打包，自制 .vbf 自洽（verify 三项全绿） |
| `vbf_lzss.c` | C helper（首次使用自动编译） |
| `block_probe.py` | DBINFO.ME 8 字节块密码已知明文探测：CBC/CBC-P-first 家族、GF(2) 亲和性、密码扫描、IV 自然性过滤 |

### 6.3 App SDK 与网络观测

| 文件 | 作用 |
|---|---|
| `sensus_sdk.py` | **Sensus app SDK CLI**：`new/pack/probe/ps/deploy/logs/usb/info` + `netcheck`（只读发现车 WiFi 网关与可达 TCP 服务）；telnet 进程控制 + share/FTP 传输后端，MD5 逐文件验证部署；USB 侧载写 `SENSUS_APP/` 布局 |
| `hotspot_host.py` | 反转网络：笔记本托管 AP（nmcli）+ 自服务 DHCP（RFC5366 编解码），让 IHU 加入*我们*；租约到达即探测 |
| `ihu_sniff.py` | 被动抓包（tcpdump，无需 tshark）：plan/capture/parse，stdlib pcap 读取 + 名字解析 |
| `ihu_mitm.py` | DNS/HTTP 拦截：stage --apply/--undo（NAT 规则按规格删除）、dns（A 记录指向笔记本，UDP+TCP :53）、http（记请求、服务 webroot、**安装路径默认 403**，realpath 限制）、report（TSV）；车端行为 UNTESTED |
| `mdns_responder.py` | 原始 Bonjour/mDNS 应答器：按 avahi 验证的线格式应答 IHU 开机 `_smb._tcp` 类扫描（RFC1035 压缩 question） |
| `smb_dialect_probe.py` | 监听 TCP :139，记录 IHU 发来的 SMB1 协商请求（只记录不应答） |
| `udp_probe.py` | 协议特定 UDP 探测（DNS/mDNS/NTP 形态） |
| `capture_inventory.py` | artifacts/captures/ 全部 pcap 的机器可读清单（每帧类型 DNS/mDNS/TCP/UDP 计数） |
| `make_cert_sha1.py` / `verify_cert_sha1.py` | 蜜罐证书 SHA-1 重签（OpenSSL 4 拒签 SHA-1）与签名结构校验 |

### 6.4 车机应用与脚本

- **`apps/FileExport_app/`**（Qt 5.1.1 CE7-ARM，PackageID 0x80，源码级）：
  `FileBrowserModel`（C++ QDir 模型，QML 无法自行枚举 FS）、`UsbExporter`（detectUsb 探测 WinCE 挂载点 + testWrite + 分块拷贝）、`HttpServer`（HTTP/1.0 :8080 目录列表+下载）。
  **刻意设计为研究探针**：每个卷/挂载/写入/HTTP bind 都记 `\Temp\FileExport.log`，即使 UI/网络不可用也能回答 open 问题（app 能否看见/写 USB 盘？入站 TCP 是否应答？）。
  构建需 Windows 工具链（VS2008 + Toradex Qt 5.1.1 CE7-ARM）；打包/部署走 `sensus_sdk.py pack/usb/deploy`。
- **`scripts/variant-a..e.sh`**：A 同网嗅探（已测）、B AP+真实上行（UNTESTED 路由组合）、C AP+自答 DNS（默认只读，安装路径保持阻断）、D USB 数据口 host-to-host 线（UNTESTED 前提，只读枚举）、E Bonjour/SMB。统一形态：起网 → 抓包到 artifacts/captures/ → Ctrl-C 自拆 → 无特权分析。
- **`scripts/sync_public.py`**：lab → public 单向同步（--check 报告漂移 / --apply 复制+跑公开测试+提交 / --push）；共享路径字节一致；curated 公开文档与 doc-links 测试永不自动同步。

### 6.5 .NET 移植（tools/sensus-cs/）

- C# **.NET / GTK4（GirCore）** 移植 tkinter GUI：`SensusUpdate.Core` 引擎（Manifest/Nodes/Verifier/Http/Downloader/StateStore/Catalog/Geofence/Sticks/Ejector/CapacityAdvisor/BootstrapScanner/Layout 等）+ `SensusUpdate.Gui`（Map update 页 + Advanced 自动刷新页）+ xUnit 测试。
- **72 项单元测试全绿**；续传状态与 Python 工具 schema 兼容（同路径同 JSON）；`compare_output.py verify/diff` 对照官方工具输出。
- **自动刷新目录**：CDN 锁桶不可枚举 → slug 来自上游 MIT 表 regions.go（~72 区域），包 ID/manifest 永远活取；实测 italy 自动加入并通过官方全量验证。
- Python 工具保留为参考实现与交叉测试向量源；CI 不构建 .NET。

### 6.6 测试与 CI

- `python -m unittest discover -s tools/tests`（快速、离线）；fixtures 字节精确（`.gitattributes`：`*.dec -text`、`*.cmp -text`）。
- `test_doc_links.py` 强制每篇文档同时列入桶 README 与 docs/README 索引。
- CI（.github/workflows/tests.yml）：ubuntu-22.04 + Python 3.9 + actions/checkout@v5。
- 实车相关变更：贡献者现场测试可选，但**声称的测试结果必须附证据**（日志/抓包），维护者合并前实测。

---

## 7. TJ 文档目录（tjs/，19 份 PDF ≈ 10MB）

来源：Volvo 不公开 TJ，但随 **NHTSA 召回/TSB 备案**公开（`static.nhtsa.gov/odi/tsbs/<year>/MC-<number>-9999.pdf`；备选 oemdtc/dot.report）；全部 `%PDF` 头验证 + 首页 TJ 号核对。
范围（2026-12-17 业主决定）：**仅 SPA Sensus**；剔除 20 份（4 卡车、7 Android/iCUP、1 Intellisafe、8 P2/P3）。

| 组 | 关键文件 | 要点 |
|---|---|---|
| A 软件下载/重载 | TJ 31543 系列、TJ 37052.1.1 | 官方 SPA 软件安装 = OTA/Download Center；CSD 更换后无法重载的处置 |
| B 日志导出/复位/诊断 | TJ 31602.9.2–9.5、**TJ 32044.4.0/4.1**、TJ 36507.2.0 | VIDA "IHU Export Log Files"；**EEL stick 导出**（Volvo 自己的写盘程序）；恢复出厂门控 |
| C 导航/地图 | TJ 35058.1.3/1.4、**TJ 36745.1.1** | 基础地图版本表（SPA 类型 224/225=MY2019-2022 vs P3 234/236/238）；**USB 装图 base-map-first** |
| D 连接性 | TJ 36626.1.0 | 连接证书（IHU/VCM/TCAM 重载；Sensus=3 证书） |
| E CarPlay | **TJ 37070.2.0**、P10263、TJ 30991 | USB-C iPhone 需带 **56kΩ 电阻**的线缆接 Sensus USB-A 口；CarPlay 修复随 **Total Software Upgrade** 下发；CarPlay 随软件包安装、"整车断电 3 分钟重启后才可见" |

---

## 8. 生态与相关项目

| 项目 | 性质 | 状态/相关性 |
|---|---|---|
| [OpenIHU](https://openihu.com)（github x119/OpenIHU 仅 README stub） | 社区 RE | **全屏 CarPlay + DIM 导航已做出**；持有 SBL、完整 VBF reload、HDD 镜像、stock AA/CarPlay EXE、工程模式文档——全部 Discord 门槛（关闭中） |
| ihudeployment.com | 商业产品 | 2026-12-15 发售；纯软件、IHU 3.0/3.1/3.2、**要求原车已启用 CarPlay（"not a bypass"）**；45fps 中控/30fps DIM（3.1/3.2）；无损有线音频；合作方安装（如珠海 VSHIN），自装计划中；EULA 未公布 |
| [sls13n/sensus-sdk](https://github.com/sls13n/sensus-sdk) | 公开 RE/SDK | 唯一公开 CE7-ARM 二进制语料 + 重构框架；示例实机运行过；**无 LICENSE**；无 CarPlay 工作；BUG-001 最小化→最大化恢复延迟 |
| [bwestberg/volvo-sensus16-maps](https://github.com/bwestberg/volvo-sensus16-maps) | MIT Go 下载器 | 独立重实现同一分发通道；regions.go ~72 区域；旁证 U 盘布局 |
| [Sirse/VolvoTools](https://github.com/Sirse/VolvoTools) | P3 刷写器 | 提交记录 Volvo LZSS 参数；拒绝 packed 文件（"no unpacker"）；2026-08-22 删除死压缩层 |
| [smartgauges/qvbf](https://github.com/smartgauges/qvbf) / [bigunclemax/VBFeditor](https://github.com/bigunclemax/VBFeditor) | Ford 系 VBF 工具 | Okumura LZSS 同参数；VBFeditor **实际解码 0x10** |
| EWYan/vbf-tool、gorgiaxx/vbf_extractor、consp/vbfdecode、daftracing/VBFflasher、autors/vbf-rs、dnicotra/hb2parser | 容器/生成工具 | 0x00/0x10 语义、CRC 参考（crc16_ccitt_false / crc32_iso_hdlc）、HB2 解析 |
| mynetx/mib2-navi-psf、sapphire-bt/lcn2kai-decompress | 旁系 RE | VW MIB2 HERE NDS 2.5.4 .psf 容器；Nissan Connect 3 块容器 |
| avahi / nds.live / gisarea CRYPTNAV / richard.burtons.org lcn-patcher | 规范/先例 | mDNS 线格式 ground truth；NDS 规范；HERE 地图加密讨论；Nissan 地图修改先例 |
| 论坛 | 线索 | swedespeed（Power6 663122、OpenIHU 711762）、volvo4life.es（fasser 84710，P2 PF00_SUBLOCKS）、microhacker（tasicky 169，VBF 2.4+）、icanhack.nl ch.16（LZSS，Storer & Szymanski JACM 1982）、fl.ru 5351070（VBF CONVERT 5.2.0 头）、spaycetech 519（硬件矩阵/互换/VIN 绑定）、v-spa.net（已关站；VIDA [Crypt] 涂黑 + 配置匹配锁死警告）、r/CarHacking、r/Volvo、d5t5.com（P3 工程模式） |
| ISUDAR V1/V2 | 硬件模块 ~€320–340 | 软件路线停滞时的外置盒退路 |

---

## 9. 未解问题清单（open，汇总自 ARCHITECTURE §10 / PLAN / 各文档）

1. 各 WinCE IHU 修订的 CPU/RAM；官方 P/N↔MY 表。
2. OTA/LTE 上的 NTP 同步（抓包网络零 NTP）。
3. DHCP option 28 含义；TTL 64/127 分裂原因。
4. `192.0.32.9:21` 开机占位目的地含义；CSC-NS-by-IP 是硬编码还是缓存。
5. 车机自身 mDNS 行为（语料未观测）；Bonjour 应答后的 follow-through。
6. **入站 TCP 使能**（SPA 工程模式激活无公开文档）——当前最大瓶颈。
7. **运行中 app 对 USB 盘卷的可见性/可写性**（文件导出核心）。
8. **USB 侧载接受度**（SENSUS_APP/ 或未知 PackageID）；量产 QtArbiter 是否校验 PackageID/签名。
9. VBF 0x10 的 IHU 侧解包器定位与自制包接受度（F2）。
10. 系统级材料：HDD 镜像、VBF reload、SBL、security codes、工程模式文档——均不公开（OpenIHU/Power6 门槛）。
11. NDS 容器完整结构解析；DBINFO.ME 长密钥流/块密码；PICTURE.BMP 密钥；Benelux sha256sums 513 槽位本体。
12. stock CarPlay 是否标准 SPA Qt 应用（路径 A 可行性）；第三方进程能否触达 MFi 认证芯片。
13. sls13n 代码与 OpenIHU 材料的复用许可条款。

---

## 10. 法律与风险姿态（仓库原文立场）

- 仓库 MIT；工具**仅含原创代码**（来自观察行为与公开事实：URL 方案、manifest 格式、校验和语义）。
- **不持有、不再分发** Volvo/Reloaded/HERE 二进制、UI 资产、地图内容；`bootstrap` 子命令从 Volvo 官方主机取官方文件仅供自用参考。
- 网络研究工具只观察/应答车机**自己的开放标准协议**（Bonjour/mDNS、SMB、DNS、端口探测），在自有车辆网络上进行，不绕过车辆安全或技术保护措施。
- 逆向自有设备用于互操作在 NL/EU 允许（Software Directive 2009/24/EC art.5/6）；**分发**固件/修改二进制是另一回事——artifacts 保持私有。
- sls13n SDK 无 LICENSE → 参考/学习；平台事实不受版权保护，实现文件受保护。
- 变砖风险真实但可恢复（VBF/SBL reload 或经销商 VIDA，可能标记修改配置）；保修/保险——保留 stock 镜像，进店前恢复；**安全**——倒车影像与空调必须保持可用，仅驻车测试。

---

## 11. 与本地工作区（D:\工作\Sensus车机）的对照

| 本地已有工作 | 仓库对应材料 | 可交叉点 |
|---|---|---|
| `vbf_tool/`、`vbf_analysis/`、`vbf_packroom/`、`vbf_two_apps/`、`VBF三包对比报告_2026-12-19/`、`OpenSensus_原始包.vbf` | `tools/vbf_inspect.py`、`vbf_make.py`、`vbf_lzss.c`；`docs/updates/vbf-0x10-codec.md`、`vbf-ihu-install.md`、`sensus-update-tool-analysis.md` §5.5 | 0x10 = Okumura LZSS EI=10/EJ=4；CRC16-CCITT-FALSE 对**解压后**数据；file_checksum = CRC-32 整 blob 区；**本地 App VBF 是 210 B 头、从 0xD2 起且 loc 全 0（0x246 只是作者大包样本）**；aoihu 的 `vbf_inspect.py` 能动态识别 V3 的 0xD2 并独立复算（本轮已验证 5/5、4/4 块一致；其 `walk` 的 `exact` 标志对非零头会误报 False，勿作截断判据） |
| `sensus-sdk/`、`sensus-sdk-用途分析.md`、`HelloSENSUS-opt-2026-12-22-source.zip`、`HelloSENSUS-利用SensusSDK优化评估.md` | `docs/apps/sensus-app-sdk.md`；`tools/sensus_sdk.py` | ManifestFile.ini 模板（**作者较新车型的 FormatVersion 4 / Qt511 / 0x80–0xFF 约定**）；**本项目经典样本是 FormatVersion 1 / Qt510 / 0x5A5A…，自研 0x5A5A0100 已台架安装成功**；不要直接套用作者模板；6 个只是示例静态导入，完整 QIVIBuiltInSystemUI 导出 49 个（§13） |
| `qtarbiter_*`（access/policy/whitelist/createproc/handler 反汇编与字符串） | ARCHITECTURE §6；open 问题"量产 shell 是否校验 PackageID/签名"；`research-custom-app-vbf-file-export.md` | 本地 whitelist/policy 字符串正是回答该 open 问题的证据源；可对照其 CreateProcess(%s %s) 发现机制 |
| `log062_*`（contexts/dtc/errors/packageid/paths） | `MapUpdate.exe`/`OTAManager.exe` RE 目标（F2 blocked list） | grep 清单：DBINFO、MapImageSPA、MelcoMapUpdateMain、.vbf、CHECKSUM、EU_904、SHA256SUMS、USB 挂载点；检测顺序 map vs VBF vs app |
| `app_permission_boundary/` | `research-custom-app-vbf-file-export.md` §2 | app FS→USB 可见性/可写性核心；SDK 源码 fileAccessibility 默认 true、绝对路径解析 |
| `wince7-sandbox/` | §4 工具链；`apps/FileExport_app/` | **FileExport 是 Qt5.1.1 CE7-ARM 应用，需 Toradex Qt 工具链/运行时；当前通用 sandbox 没有 Qt，不能“直接”实验**。其 `UsbExporter::kMountCandidates` 与写日志思路可借鉴；本地可用 native coredll 探针（存储卷自检）回答同等问题 |
| `vcc_dat_analysis/`、`vbf_metadata_sync/` | `MelcoMapUpdateMain_SPA.dat`、DBINFO.ME 字段（MAP-PN、hmiver、FilePath 映射） | MUD/DBINFO 元数据字段对照 |
| `builtin_icons_sheet.png` | 包内 icon.png/tile.png（shell tile art） | 图标规格与 Manifest IconPath/IconPathOTA |

---

## 12. 推荐阅读顺序

1. `README.md` → `docs/README.md`（总索引）
2. **`docs/ARCHITECTURE.md`**（权威架构全景，证据分级）
3. `docs/PLAN.md`（目标、路径、阶段、当前状态）
4. `docs/updates/README.md` 链条：sensus-update-tool-analysis → ihu-usb-contract → vbf-ihu-install → vbf-0x10-codec → ihu-bonjour-smb-discovery → ihu-inplace-access → ihu-connected-services-dns → capture-analysis → ihu-file-export-design
5. `docs/navigation/README.md` 链条：nds-container → sha256sums-format → map-image-fat32 → dbinfo-me-keystream → bmp-key
6. `docs/apps/sensus-app-sdk.md`（动手装 app 的 how）
7. `tools/README.md`、`scripts/README.md`、`tjs/README.md`、`tools/sensus-cs/README.md`
8. 源考类（需要原始出处时）：research-no-mechanical-file-export、research-ihu-files-shared-online、research-custom-app-vbf-file-export、research-app-install-server、research-usb-install-package、research-openihu-engmode、research-ihu-dumps-executables-spa

---

## 附录：关键常量速查

| 常量 | 值 |
|---|---|
| NDS 家族 XOR 密钥 | `921bb96a64e019af`（8 字节重复） |
| .enc 容器 | 8B 头 + 4KiB 块 + trailer；magic `fd2b1503cc064d0e…`；trailer `1688cbb06ea51fe7` |
| VBF blob 链起点 | **作者大包：0x246；本地经典 SPA_APPLICATION App VBF：0xD2（header 210 B）**；`[loc u32 BE][size u32 BE][data][crc16 u16]` |
| VBF file_checksum | CRC-32（IEEE），整 blob 区（本地 App VBF 从 0xD2 起） |
| VBF 每 blob CRC16 | CCITT-FALSE（poly 0x1021），**解压后**数据 |
| 0x10 压缩 | Okumura LZSS：EI=10（窗 1024）、EJ=4（匹配 2..17）、P=1、F=20；MSB-first 标志流；偏移 0 = EOF；作者解码器环形初值全 `' '`、本地为 1007 空格 + 17 个 0（实测等价） |
| VBF 关键字段 | `ecu_address=0x1201`、`sw_part_type=EXE`、`data_format_identifier=0x10`、generator "Convert HB2 to VBF For SPA"（大包）；本地 App VBF 的 `loc` 全 0、目标由 manifest 的 `P/F` 表达 |
| Gracenote VBF | `31667039AA.vbf`，2,804,498,761 B，md5 `F981540EDA60E9338B65A2B2F1CF3610` |
| Speech VBF | `31494215AA.vbf`，1.86 GiB |
| 地图包 ID | benelux `54d0c8ef9bafa209404b32cd` / europe `546a1287ef91100850d3e1c3` / germany `54d0c8b49bafa209404b32cb` / france `54d0c9839bafa209404b32d3` / italy `54d0cc169bafa209404b32d5` |
| 更新器 appPkg | `54e40ff89bafa20b9035c67e`（Sensus Update SPA v1.3.2） |
| 车机网络 | `192.168.55.0/28`，网关 `.55.1`；MAC `c4:f8:39:83:d0:38`；hostname `ISTA-VCCYV1ZWBFDL1378056`；DHCP vendor `udhcp 1.24.1` |
| 云端 | CENP 链 cnep→cnep.prod.c3→ELB；MQTT :8883（52.17.121.192 / 99.81.215.160 / 46.51.166.40）；开机占位 SYN `192.0.32.9:21` |
| 全屏几何 | 根画布 768×1024；SpaFullscreenView 758×828 @ y=84；HMI state 4 → RenderStateFullscreen(3) |
| sls13n 开发访问 | telnet :23 @ `192.168.10.127`（他的机器）；`shell.exe -c gi proc` / `kp <slot>`；日志 `\Temp\<App>.log`；文件系统挂载 `Z:`（Z:\HDD3） |

---

## 13. 本地核对更正（2026-12-22）

> 以下为使用本地 VBF 样本、源码、台架记录与 aoihu 自带工具复核后所作的修订。完整核对过程见
> `analysis\aoihu_review_20261222\README_aoihu说明核对与可行功能_20261222.md`。**只修订未修改 aoihu 镜像文件。**

1. **VBF 起点/`loc` 不是全局常量（改 §5.5、§11、附录）**  
   作者的两个大 VBF（Gracenote/Speech）payload 起点是 0x246、`loc` 为镜像偏移；但本地经典
   SPA_APPLICATION App VBF（V3.0、HelloSENSUS CL427/AV428 等）为 210 B 头（**0xD2** 起）、5 或 4 块、
   block header `loc=0`、目标由 manifest 的 `P/F` 表示。实测 `crc32(file[0xD2:]) = 0x71EB4E43`
   与 V3 头一致；按 0x246 算则为 `0xEBBBCEE4`（不对）。aoihu `vbf_inspect.py walk` 对 V3 会自动显示
   `payload_off=0xd2` 并正确列出 5 块，仅其 `exact` 判断漏加 payload 偏移而误报 False；应使用
   “payload_off + chain == file_size” 判断。实现/引用时不要把 0x246 写死。
2. **Manifest/平台代号有代际差异（改 §5.2、§11）**  
   作者较新车型使用 FormatVersion 4、QtVersionRequirement 511、lab PackageID 0x80–0xFF；
   本地经典样本是 FormatVersion 1、QtVersionRequirement 510、PackageID `0x5A5A0002/4`，自研
   `0x5A5A0100` 的 App VBF 已台架安装成功。不要将作者模板直接替换到本地经典包；这也不证明
   任意未知 PackageID 可行（`0x05A5A008` 7 位样本未安装）。它可为 aoihu 的 open F2.5 补一条数据点。
3. **App via USB/VBF 的 open 判定需加本地证据（改 §5.6）**  
   官方 App 安装仍只走 OTA/Download Center；但本地台架已装过自研 App VBF（`BENCH_UPGRADE_HELLOSENSUS`，
   CL/2029127/AV427，非干净状态，运行未单独确认）。不能再说“App via custom VBF 完全不可装”；但
   不能外推到未知 PackageID、干净状态或所有车型。
4. **shell API 的“6 个导入”是示例静态导入（改 §5.2）**  
   本地 `IVIExtension.def` 中 `QIVIBuiltInSystemUI` 有 49 个导出（另有更多接口）；HelloSENSUS
   也调用 `RequestFullScreenView` 等。6 个只代表那个预编译示例；完整接口远不止 6 个。
5. **LZSS 环形缓冲初值、`vbf_inspect.py exact`、FileExport 沙盒可运行性（低优先级）**  
   - 作者解码器初值全为 `' '`，本地 `vbf_core.py` 为 1007 个 `' '` + 17 个 0；用 aoihu 的
     Python `lzss_decode` 解 V3 5 块、Hello427 4 块，raw 与 CRC16 均和本地一致；当前无观测差异，列为待统一。
   - `FileExport_app` 是 Qt 5.1.1 CE7-ARM 程序，当前通用 `wince7-sandbox` 没有 Qt；不能“直接纳入实验”。
     其 `UsbExporter::kMountCandidates`（`\USBHD`、`\Storage Card`、`\SDMC`、`\FlashDisk`、`\Flash`、
     `\MSOCF`、`\USB`、`\MMC`、`\SD`、`\Hard Disk`、`\HDD2`、`\HDD3`）与写日志探针可作为参考。
   - 说明中仍保留旧 CRC16 未解/旧 mDNS 结论，但已标注纠错；引用时以带日期较新的章节为准。

---

*本说明基于 2026-12-22 的公开仓库快照编写；仓库仍在高频更新，引用前请核对本地镜像或上游最新提交。*
