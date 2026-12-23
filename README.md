# Sensus 车机 / HelloSENSUS 项目资料汇总与格式说明

- 整理日期：**2026-12-23 09:30（+08）**
- 工作区：`D:\工作\Sensus车机`
- 适用对象：后续接手本项目的开发者/分析者；也作为所有阶段报告、样本、工具、VBF 与应用格式的总入口。
- 说明：本文是**汇总说明/索引**，不是新实验结论。凡台架结论都标注了证据边界；**台架只证明了的事才写成已证明**。

> GitHub 仓库说明：本仓库为 2026-12-23 交付说明的托管副本；文中的 `D:\`、`I:\`、`F:\` 为制作机路径。
> 原文件仍在制作机；本仓库根目录收录主说明（Word/PDF/Markdown）、5 张关键截图、历史说明与参考摘要。

---

## 0. 先读这一页（当前状态与最重要的结论）

### 0.1 项目当前状态（截至 2026-12-23 09:30）

| 项 | 状态 |
|---|---|
| HelloSENSUS UI | 已做到 **v3.4 候选**：完整 EXE 1,922,560 B、源码 ZIP 711,944 B、预览/说明齐全；**未在目标台架运行** |
| 目标台架已装应用 | **OpenSensus** `\HDD3\Qt\0xdb305aa4\`（AV302，运行中）与商店应用 **FindParking** `\HDD3\Qt\0x00000035\`（EXE 1.7 MB） |
| HelloSENSUS 应用 | **尚未装成**；`\HDD3\Qt` 一直没有 HelloSENSUS 的 PackageID 目录 |
| 当前 U 盘 `I:\` 根目录 | `HelloSENSUS_APP_49000034ZZ.vbf`（APP VBF，295,676 B）与 `0x4F490034.zip`（295,355 B）；另有说明文档目录 |
| 最新台架反馈 | 第一版 APP VBF（`PartNumber=49000034AA`，因此 `sw_version=AA`）被提示 **“已安装更新的版本”**；已重打 **`49000034ZZ`（sw_version=ZZ、AV436）**，**截至本文写作尚无新台架结果** |
| 旧语音类 VBF | 已从 U 盘根移走、D 盘保留备份；不再建议用它们装 App |
| F 盘 | 当前已挂载，旧归档在 `F:\Hello_SENSUS_工程材料\`（主归档到 22 号；后续资料见本文第 10 节） |

### 0.2 五条最关键的结论（避免重复踩坑）

1. **“HDD7 出现 zip”不等于“应用已安装”**。此前所有语音/兼容数据 VBF（`sw_part_type=EXE`、
   `data_format_identifier=0x10`、`sw_part_number=31494215`）只把 App ZIP 写进 `\HDD7\apl\`；
   没有触发 QtArbiter 的 **NotifyInstall / `IPI_QtArbiterNotifyInstallEvent`**。所以 HDD3\Qt 不会出现目录。
2. **Qt tile App 有两种正确交付入口**：
   - **APP 类型 VBF**：`sw_part_type=APP`、`data_format_identifier=0x00`、
     `sw_part_number=<8位数字>`、`sw_version=<2位字母>`；块 `@0xFFFFFFFF`=`0x<PackageID>.zip` 文件名，
     块 `@0xFFFFFF02`=App ZIP（详见 §3.4）；
   - 或图1的 **USB ZIP → 复制到 `\HDD7\apl\` → 调用 NotifyInstall**（只复制不通知＝不安装）。
3. **App ZIP 大小不是障碍**：商店下载的 FindParking.exe **1.7 MB**、ManifestFile.ini **13.6 KB** 仍正常安装；
   我们 lean v3.4 的 EXE 448,000 B、Manifest 658 B 也失败。此前“256 KiB App ZIP 上限”的推断已被截图推翻；
   安装路径打通后可恢复 1.92 MB 完整 EXE。
4. **native C 程序 ≠ Qt tile App**：OpenIHU 文档明确指出，新 exe 名不在 HMIManager 内置 ~35 个客户端名单里，
   **原生程序不能作为 HMI 屏幕注册**；原生程序应走 `\SD2\APL\OpenIHU\` + `ihuboot/autostart`（不是 `HDD3\Qt`）；
   Qt/QML tile app 的 view exe 必须为 Qt 5.1 并响应 `IVIExtension` widget-state 握手。
   HelloSENSUS 是 **COREDLL + 动态 EGL/GLES/QIVI 的原生 GL 程序**（虽然源码里有 QIVI bindings）。
5. **版本门不是一条简单公式**：多次台架出现“已安装更新的版本 / 此版本”，说明版本字段与已装上下文相关；
   工具里的 `version_assessment` 只是证据判读，**不是安装预测**。目前正在验证：把 APP VBF 的
   `sw_version` 从 `AA` 提到 `ZZ` 能否通过此前语音包留下的 `FP` 版本状态（待台架）。

---

## 1. 平台与项目背景

### 1.1 平台速查（来自 OpenIHU / aoihu / 本地逆向的交叉结论）

| 项 | 值 |
|---|---|
| 主机 | 三菱 PCB-NAVI-A，Renesas R-Car H2 / Cortex-A15，WinCE 7 on ARM |
| 图形 | PowerVR SGX，EGL 1.4 / GLES2，GL 表面 **768×1024** 竖屏；EGL 可用 RGB565 |
| Qt | Qt 5.1.0（本地 QML/应用样本），MSVC 2008 ABI、`wchar_t=16-bit`、`qreal=float`；仅 QtQuick 2.0 |
| 系统分组 | `AppLoader.exe`→`Startup.exe` 分组起 HMIManager / VehicleFunction / TOM / Navi / Player / … / **QtArbiter** / WatchDog |
| 应用树 | Qt tile：`\HDD3\Qt\0x<PackageID>\app` + `data`；由 `QtArbiter.exe` 管理 |
| 系统/原生应用 | `\SD2\APL\*.exe`；Qt DLL、plugins、qml imports 也在 `\SD2\APL` |
| 语音 DB / 系统 | `\SD\VERSION\SPEECH\V02_spDB.ver`；更新器也处理语音/系统包 |
| 地图卷 | `HDD2` FAT32；地图 `.enc`、NDS 研究在 aoihu/本地资料 |
| 安全/签名 | 本地 SPA VBF 头无签名字段；OpenIHU 文档确认 APP VBF 无签名；多数试验包未被签名门阻止 |
| 原型/模拟器 | `wince7-sandbox` QEMU/CE 模拟器可辅助静态/局部运行，但 **QtArbiter 与 WatchDog 不起来**，不能替代台架 |

### 1.2 本项目的三条并行资料线

1. **HelloSENSUS 应用与 UI**：自研 WinCE 原生 GL 文件管理器（v3.0→v3.4），以及为它寻找
   “能装到 Sensus 车机”的 VBF/应用包装路径。
2. **OpenSensus**：已能在台架运行的自定义应用（`0xDB305AA4`，AV302；Qt/QML 形态，含 qml +
   SpaComponents；文件管理/局域网调试/硬件信息）。它既是已装样例，也是 v4 扩展 VBF 的来源。
3. **外部研究与公开 SDK**：
   - **OpenIHU**（x119/OpenIHU，最新镜像在 `OpenIHU\`，中文解读 `OpenIHU-项目说明.md`）：OpenIHU SDK v0.1
     （APP VBF、Qt/QML tile、native SDK、QML host、autostart hook、USB load mode、QEMU 指南）与
     全屏原生 CarPlay 补丁；
   - **aoihu**（镜像 `aoihu\`，中文解读 `aoihu-项目说明.md`）：地图/更新链/VBF 0x10/App SDK/网络/存量提取等；
   - **sensus-sdk**（镜像 `sensus-sdk\`，分析 `sensus-sdk-用途分析.md`）：sls13n 的 SPA Qt App 运行时；
   - **app_permission_boundary**：QtArbiter 安装/白名单/权限、HMI 客户端名单等逆向证据。

### 1.3 本地镜像与上游关系（容易混）

- 最新 OpenIHU 镜像：`D:\工作\Sensus车机\OpenIHU\`（54 文件，184,384 B；中文解读
  `OpenIHU-项目说明.md`，所记提交 `86e343f82b2eb9caf185333b2bb8203b89286e3e`，含 CarPlay 文档）。
- 我们早期下载的 `analysis\OpenIHU_repo\OpenIHU-main\` 是较旧快照（不含 `docs/carplay-fullscreen/`）；
  **以根目录 `OpenIHU\` 和 `OpenIHU-项目说明.md` 为准**。
- aoihu / sensus-sdk 镜像位于根目录同名文件夹；`aoihu-项目说明.md` 末尾 §13 有本地核对更正，必须看。
- 这些外部仓库内容属于**参考资料**；本地试验记录与上游文档冲突时，以带日期的台架实测为准。

---

## 2. 路径、命名与文件角色（速查）

| 路径/命名 | 含义/用途 |
|---|---|
| `\HDD7\apl\0x<PackageID>.zip` | App ZIP 的投放/暂存位置；旧语音 VBF、NotifyInstall 流程均写这里。**仅到这里不是安装** |
| `\HDD3\Qt\0x<PackageID>\app\` | **Qt tile 应用安装后的目录**（QtArbiter 解包结果） |
| `\HDD3\Qt\0x<PackageID>\data\` | Qt 应用可写数据目录 |
| `\SD2\APL\OpenIHU\` | **原生 OpenIHU 应用**的文件位置（ihuboot.exe、autostart.txt、app.exe）；不是 tile |
| `\SD2\APL\*.exe` | 原厂系统进程/服务（HMIManager、QtArbiter、TOM 等） |
| `\HDD7\apl\0xDB305AA4.zip` | OpenSensus APP ZIP 的投放名；其已装目录为 `\HDD3\Qt\0xdb305aa4` |
| `\HDD3\Qt\0x00000035` | 台架应用商店安装的 FindParking（8 位零填充十六进制 ID） |
| `\HDD3\Qt\0x5a5a0004` | 旧 LyraTool 槽（历史保留）；我们用过但未装成 HelloSENSUS |
| `\HDD3\Qt\0x5a5a0100` | 历史上自研 HelloSENSUS 用过的已装槽（CL427 成功） |
| `\HDD3\Qt\0x4f490034` | 当前 OpenIHU 规范的 HelloSENSUS APP VBF 目标 ID（待验证） |
| `\HDD7\apl\0x5A5A0008.dat` | 我们为保 v4 形式添加的 22 B 占位数据记录（**不是应用**） |
| `\SD\VERSION\SPEECH\V02_spDB.ver` | 语音数据库版本记录（DBVER）；语音 VBF 会更新它 |
| `\Temp\HelloSENSUS.log` / `HelloSensus_boot.log` | 旧版 Hello 的运行时日志；OpenSensus app 目录有 `HelloSensus_boot.log` 151.6 KB |

**PackageID 规则**：8 位十六进制、`0x` 前缀、建议零填充（如 `0x00000035`）；目录名/文件名在 FAT 上
大小写不敏感（实际 OpenSensus 目录为小写 `0xdb305aa4`）。官方历史槽 `0x5A5A0002`（Lyra）、
`0x5A5A0004`（LyraTool）；OpenIHU 建议第三方 **`0x4F49xxxx`** 和 **`PartNumber=8 位数字+2 位大写字母`**
（如 `49000034AA`，同时是 APP VBF 的 part number）。**不要复用工厂槽**。

---

## 3. VBF 格式详解

本工作区实际接触了 **四类 VBF**，不要混为一谈：

| 类型 | 典型样本 | 外层头 | data_format | 块结构 | 用途/结果 |
|---|---|---|---|---|---|
| **A. SPA 语音/兼容数据更新 VBF**（经典 210 B 头） | V3.0、`31494215` 语音包、我们所有 Hello 语音 VBF | 固定 210 B、`sw_part_number=31494215`、`sw_part_type=EXE` | `0x10`（LZSS） | manifest + PBR(512) + App ZIP(1–2个) + V02 | **只更新 Voice DB、写 App ZIP 到 HDD7；不会安装 Qt App** |
| **B. SPA SDK v4 扩展 VBF** | `OpenSensus_...FK_DB2030166.vbf`（148,346 B） | 同 A 的 210 B 头 | `0x10` | 5 块：manifest + PBR + App ZIP（嵌套） + 22 B `.dat` + V02 | 可含嵌套 App/多节 v4 清单；只做载体会写文件，仍需 NotifyInstall 才装 App |
| **C. OpenIHU APP VBF** | `HelloSENSUS_APP_49000034AA.vbf`、`...ZZ.vbf` | 文本头 `sw_part_type=APP`、`data_format_identifier=0x00`、`sw_part_number=49000034`、`sw_version=AA/ZZ` | `0x00`（无压缩） | **2 块**：`0xFFFFFFFF`=ZIP 文件名；`0xFFFFFF02`=App ZIP | **OpenIHU 文档规定的 Qt tile App 正确交付格式**；是否装车尚待验证 |
| **D. OpenIHU 全屏 CarPlay 补丁 VBF** | `EXE_32141790.vbf`（app 部件~243 MB）、`EXE_32141792.vbf`（OS~74 MB） | VBF 2.5 文本头 | `0x10` | app 部件 block1=FAT32 卷；OS 部件 block1=LZ4 槽→CE ROM | 另一个主题：修改 stock 文件；**不是** Hello 应用路径；勿混用 |

### 3.1 通用容器与 LZSS（A/B/D 类）

- VBF 2.5，明文文本头；头结束于 `}`。`file_checksum` = **zlib CRC32(头结束 `}` 之后的所有字节)**。
- 之后是块链：`[loc u32 BE][size u32 BE][data][crc16 u16 BE]`；`size` 为存储长度。
- **CRC16** = CCITT-FALSE（poly 0x1021，init 0xFFFF，`binascii.crc_hqx(raw,0xFFFF)`），计算对象是**解压后的 raw 数据**。
- `data_format_identifier=0x10`：Volvo/Okumura LZSS：`EI=10`（环 1024）、`EJ=4`（匹配长 2..17）、
  MSB-first；`1`+8 bit=字面量；`0`+10 bit `p`+4 bit `n`=复制 `n+2`；`p=0` 结束。环形缓冲初值
  本地实现为 1007 个空格+17 个 0；OpenIHU 记为零填充、aoihu 记为空格初值（当前实测输出等价，
  细节见 `vbf_tool/README.md` 与 `aoihu-项目说明.md` §13）。`0x00` = 不压缩（APP VBF）。
- **经典 A/B 类的 210 B 头**（`SPA_CLASSIC`）：`vbf_version=2.5`、`sw_part_number=31494215`、
  `sw_version=2 大写字母`、`sw_part_type=EXE`、`data_format_identifier=0x10`、`ecu_address=0x1201`、
  `file_checksum`；块从 0xD2 开始，块头 `loc` 恒为 0（目标位置由 manifest records 的 `P/F` 给出）。
  头文本以 `\r\n`，固定 210 B，`}` 后无换行。
- **A 类的清单记录**（`manifest` 块）是文本，带 globals `M/Z/W/V` 和 records：
  `S`（类型，`2C`=PBR/语音镜像、`1B`=HDD5_SDS/应用/数据、`2D`=CompatibleData/V02）、`N`、`B`、`L`（raw 长）、
  `A`、`C`（CRC32 raw）、`P`（目标目录）、`F`（文件名）、`a`（块地址/偏移）、`l`（raw长度）、`i`（记录序号）。
  A 类常见记录：
  - `P=HDD7\apl\`、`F=0x<PackageID>.zip`（应用，最多 2 槽）
  - `P=SD\VERSION\SPEECH\`、`F=V02_spDB.ver`（V02 115 B 左右）
  - `F=HDD_P0_PBR.img`（512 B）
  - SDK v4 扩展还会出现 `1B/HDD5_SDS` 的 `.dat` 数据记录（如 `0x5A5A0004.dat` 22 B）
- **A 类 4 块/5 块**：单应用 = manifest + PBR + app + V02（4 块，M=03）；双应用 = manifest + PBR + appA +
  appB + V02（5 块，M=04）；SDK v4 单应用+数据记录也是 5 块（M=04）。
- 我们所有语音类 Hello VBF 的实证：写入正常、HDD7 出现 App ZIP，但 **HDD3 无目录** —— 就是缺
  NotifyInstall / 不是 APP VBF 的安装触发（见 §4.4）。

### 3.2 语音/经典 VBF 的版本字段（经验证据，不是公式）

| 字段 | 规则/范围 | 说明 |
|---|---|---|
| `sw_version` | 2 位字母（如 CI/CJ/CK/CL/CN/CO/FP） | 外层与清单同步；部分上下文与 DBVER/应用版本共同过门 |
| `DBVER` | 5–8 位数字；如 2029124→2029127→2029130→2030166 | 语音数据库版本；V02 里更新后，后续包若 DBVER 低于已装值会“已安装更新的版本” |
| `ApplicationVersion` | 1–6 位正整数（427/428/…/436） | 每 App manifest 独立；历史曾仅升此值也安装成功（如 427→？） |
| `PackageID` | 0x+8 hex | 唯一；历史 Hello 用 `0x5A5A0100` 成功，`0x5A5A0004`/`0x5A5A7E34` 未装成 |
| `PartNumber` | 经典工具仅提示长度；OpenIHU 要求 8 位数字+2 字母 | 与槽 ID 无必然对应；`HELLOSENSUS-001` 曾被警告 |
| `sw_part_type` | 经典 `EXE`；OpenIHU APP=`APP` | 决定更新器路径 |
| `data_format_identifier` | 经典/扩展 `0x10`；APP `0x00` | 决定是否 LZSS |

**历史实测（见 `vbf_tool/README.md` / `docs/VBF版本号字段规律总结_2026-12-20.md`）**：
- `R3/续测` 中“仅升外层/仅升应用/回退”都出现过成功；同理也有被拒，**不能归纳成单调规则**；
- 观测到“已安装更新版本”“已安装此版本”等不同拒绝文案；`version_assessment` 只覆盖经典 5 块/M=04/
  双应用/31494215 样本，对 SDK v4/单应用不适用；
- 我们的语音包连续拉高 DBVER 后，低 DBVER 的语音对照包被拒（CL/2029127/428）；
- 首次 APP VBF 的 `sw_version=AA` 被拒（当前已装语音状态停在 `FP`/2030171），这符合“字母序比较”
  的假设，但**未从更新器代码证实**；已改 `ZZ` 待测（见 §5.5）。

### 3.3 SDK v4 扩展 VBF 的样本事实（OpenSensus）

- 文件：`OpenSensus_0xDB305AA4_AV302_FK_DB2030166.vbf`（148,346 B，SHA
  `b4cf7fbc2cd632a7a3f511d0a367271741060444e600900e350550db41701d6b`；即 `OpenSensus_原始包.vbf`）。
- 外层：`sw_version=FK`、`sw_part_number=31494215`、`data_format_identifier=0x10`、`ecu_address=0x1201`；
  210 B 头，5 块，块资料 904/512/130,639/22/115 B；整文件 `file_checksum=0x6A1ACDDE`。
- 记录：`PBR`；`P=HDD7\apl\ F=0xDB305AA4.zip`（OpenSensus，130,639 B，nested ZIP）；
  `P=HDD7\apl\ F=0x5A5A0004.dat`（22 B 空 ZIP 占位）；`V02` 到 `SD\VERSION\SPEECH\`，DBVER 2030166。
- 清单 `M=04`、`Z=000200D8`、`W=001`、`V=083402140E00`。
- OpenSensus app ZIP 成员：manifest 638 B、`HelloSensus.exe` 276,480 B、`icon.png`/`iconota.png` 12,657 B、
  `qml/main.qml` 18,911 B、`qml/Hardware.qml` 6,217 B、`qml/NamePad.qml` 2,467 B、`qml/OsButton.qml` 949 B、
  `SpaComponents/internal/SpaMain.qml` 1,859 B；ZIP 130,639 B，SHA `85099d138f035b6a…`。
- OpenSensus 已装目录（截图）：`\HDD3\Qt\0xdb305aa4\app\` 内有 `HelloSensus.exe` 270.0 KB、`icon.png` 12.4 KB、
  `iconota.png` 12.4 KB、`qml/`、`SpaComponents/`、`ManifestFile.ini` 638 B、`HelloSensus_boot.log` 151.6 KB。
- **注意**：我们试过用它的模板做“双应用/单应用/换 ID/换版本/嵌套/lean”等语音 VBF，均只写 HDD7、
  从未安装出 HelloSENSUS。**不能”用“OpenSensus 装成过”反推“语音 VBF 能装 App”**：OpenSensus
  很可能是通过另一条真正的安装通路（APP VBF / NotifyInstall / 原先已装）落的盘；本文不宣称知道其确切来源。

### 3.4 OpenIHU APP VBF（当前正确的 Qt tile App 交付格式）

来源：<https://github.com/x119/OpenIHU> 的 `sdk/docs/deployment.md` 与 `sdk/tools/ihu-vbf.py`。
文件头（示例为我们的 ZZ 版）：

```text
vbf_version = 2.5;
header{
    sw_part_number = "49000034";
    sw_version = "AA";            // 重打 ZZ 后为 "ZZ"
    sw_part_type = APP;
    data_format_identifier = 0x00;
    ecu_address = 0x1201;
    file_checksum = 0xAD981E04;   // CRC32（header 的 } 之后全部字节）
}
```

- 只有 2 个块（无 PBR/V02、无 LZSS）：
  - 地址 `0xFFFFFFFF`：zip 文件名 `0x4F490034.zip`（14 B）
  - 地址 `0xFFFFFF02`：App ZIP（295,355 B）
- 每块仍是 `address u32 BE | length u32 BE | data | CRC16-CCITT u16 BE`；`file_checksum` 同前。
- `sw_part_number` = PartNumber 前 8 位数字；`sw_version` = PartNumber 后 2 位字母；`sw_part_type=APP`；
  `data_format_identifier=0x00`；`ecu_address=0x1201`。
- 生成：`ihu-vbf.py pack <pkgdir> <out.vbf>`（读取 manifest 的 PackageID/PartNumber；PartNumber 必须
  `^\d{8}[A-Z]{2}$`）；检查：`ihu-vbf.py info`、`unpack`。
- **状态**：OpenIHU 文档称包格式已对原厂 app VBF 验证，但“openihu VBF 安装上车”尚未确认；我们的
  `AA` 版被版本门拒绝、`ZZ` 版待台架（见 §5.5）。

### 3.5 OpenIHU 全屏 CarPlay 补丁 VBF（另一个主题，资料已收录）

- 参考 `OpenIHU\docs\carplay-fullscreen\README.md`、`PATCHES.md`、`patch_app.py`、`patch_os.py`、`ihulib.py`。
- 目标：老 v3.0 IHU 的 CarPlay 从原车 748×480 小窗变为 **748×840 全屏**（窗口 (10,72)）；需自己提供
  stock `EXE_32141790.vbf`（app 部件）与 `EXE_32141792.vbf`（OS 部件）；脚本只改等长字节，不分发原厂文件。
- 文件格式补充：app 部件 block1 解出 ~400 MB FAT32 卷（`DiPO.exe`/`DipoClient.dll` 在 `/APL/`）；
  OS 部件 block1 是 4 MiB LZ4 槽→WinCE ROM（nk 加载 0x8C000000）；块 CRC16 对解码数据。
- 经验：app 与 OS 尺寸必须精确一致；解码器启动宽度报 960（sls13n 发现）；不是 H.264 level 问题；
  高度须为 4 的倍数；勿删共享界面部件。实车验证构建 B13 app + B17 OS；不要随意刷。
- 这条 VBF 路线与 HelloSENSUS 的“装 App”无关，仅作为资料库/格式参考，不要混用。

### 3.6 VBF 工具链与验证等级

- **`vbf_tool\`**（主工具工作台）：
  - `vbf_core.py` 唯一算法实现；`vbf.py` CLI；`vbf_server.py` + 桌面 launcher/UI；
    `app_compat.py`（PE/导入/图标/签名/风险静态分析）；`vbf_catalog.py`（版本目录）；`vbf_version_rules.py`（规则判读）；
  - 关键约束：只支持 `SPA_APPLICATION` / `data_format=0x10` / 210 B 头；应用槽 ≤2；扩展构建不改 INI、总块数≤5；
  - 自测 152/152；`README.md`、`实现说明.md`、`SELFTEST.md`、`selftest_report.txt`；报告/目录在 `output/`、`catalog/`、`unpacked/`。
  - **验证 ≠ 可安装**：`STRUCTURALLY_VALID_UNVERIFIED`、`BENCH_UPGRADE_*` 的不同状态要严格区分；
    `BENCH_UPGRADE_HELLOSENSUS` 仅表示 CL/2029127/AV427 在已有安装的台架上 VBF 安装成功（非干净状态；
    应用是否运行未确认）。
- **OpenIHU**：`OpenIHU\sdk\tools\ihu-vbf.py`（info/unpack/pack）、`ihu-manifest.py`（app.conf→v4 manifest）。
- **宿主编译/独立交叉校验**：`vbf_tool` 的 C++ host、`vbf_generic` 独立容器/LZSS/CRC 解码；我们 v3.4 里的
  `vbf_generic.cpp`（独立校验）对 V3/CHG/AV1/AV2/CL427/7 位等 7/7 `CROSS=PASS`；
  这些只证明容器自洽，不预测安装。 
- 样例验证命令（工作台上已有）：
  `python vbf.py verify <vbf>`、`python vbf.py inspect <vbf>`、`python vbf.py build ...`、
  `python OpenIHU\sdk\tools\ihu-vbf.py info <app.vbf>`（APP VBF 专用）。
- `vbf_packroom` 是另一个打包 UI/工具；`vbf_two_apps` 是 2026-12-19/20 双应用/版本/编码实验档案；
  详见各自 README/REPORT。

---

## 4. 应用格式与安装通路

### 4.1 两类 App：Qt/QML tile vs native

| | **Qt/QML tile App** | **Native C app** |
|---|---|---|
| 界面 | QML + JS（QtQuick 2.0）+ Qt view exe | 自己顶层面/EGL GLES2 |
| 呈现 | 自己的 tile / Applications 条目 | 全屏窗口；**不是 tile** |
| 启动 | `QtArbiter.exe` 启动 manifest 的 `ViewProcessName` | OpenIHU `ihuboot.exe` + autostart hook |
| 交付 | **APP VBF**（或 HDD7\apl + **NotifyInstall**） | `\SD2\APL\OpenIHU\`（USB load mode 冷启动或 app 分区 VBF） |
| 安装位置 | `\HDD3\Qt\0x<PackageID>\app` + `data` | `\SD2\APL\OpenIHU\` |
| view 要求 | Qt 5.1 程序 + qml + `IVIExtension` widget-state 握手 | 原生 CE/GLES；不能注册为 HMI 屏 |
| 状态 | OpenIHU 示例/sensus-sdk 实机有证据；OpenIHU SDK qmlhost 仍实验 | OpenIHU emulator 可跑，车上未确认 |

### 4.2 已装 Qt App 的目录结构（截图 + 解包实测）

| | **OpenSensus**（已装、运行） | **FindParking**（商店安装） | **HelloSENSUS（目标）** |
|---|---|---|---|
| 目录 | `\HDD3\Qt\0xdb305aa4\app` | `\HDD3\Qt\0x00000035\app` | 未出现（目标 `0x4f490034`） |
| EXE | `HelloSensus.exe` 270.0 KB (276,480 B) | `FindParking.exe` **1.7 MB** | `HelloSensusFM.exe` 448,000 B（lean；已有 1,922,560 B 完整版） |
| Manifest | `ManifestFile.ini` **638 B**，FormatVersion=1、13 键 | `ManifestFile.ini` **13.6 KB** | v1 13 键 658 B（旧）；现用 OpenIHU v4 9,232 B |
| 图标 | `icon.png`、`iconota.png`（各12,657 B） | `icon.png` 3.5 KB、`logo.png` 15.8 KB、`mini.png` 3.4 KB | 旧 `appicon/otaicon/minicon.png` 14,795 B；OpenIHU 版用 `app_pane/icon/mini/tile_icon.png` |
| QML/组件 | **`qml/`（4 文件）+ `SpaComponents/internal/SpaMain.qml`** | **`qml/` + `SpaComponents/`** + `languages/` | 只有为 nested 加的 `res/readme.txt`；OpenIHU 版补了 QML/SpaComponents |
| 其他 | `HelloSensus_boot.log` 151.6 KB（运行期产生，不在原 ZIP） | 无（未见） | 未产生（未装成） |
| App ZIP | 130,639 B；SHA `85099d13…` | —（应用商店装成，ZIP 未在这里看到） | 237,495 B（lean，0x5A5A7E34 版）；295,355 B（OpenIHU 版） |

**截图说明**：`analysis\交付说明_应用包与配置差异_20261222\附件1_OpenSensus_HDD3_app目录_2313.jpg`、
`附件2_FindParking_HDD3_app目录_2313.jpg`。

### 4.3 ManifestFile.ini：两种格式

**经典 v1（本地旧样本 / OpenSensus）**：UTF-16LE BOM、CRLF、单 `[Common]`、13 键：
`FormatVersion=1`、`PackageID`、`PartNumber`、`QtVersionRequirement=510`、`TileTemplate=1`、
`ApplicationCategory=3`、`AudioOutputPriority`、`ApplicationVersion`、`ApplicationName`、
`UseApplicationMemory=16384`、`IconPath`、`IconPathOTA`、`ViewProcessName`。
- OpenSensus 值：`0xDB305AA4`、`DB305AA4AA`、`Open Sensus`、`HelloSensus.exe`、`icon.png`/`iconota.png`、AV302、Audio0。
- 旧 Hello 值：`0x5A5A0100` 等、`HELLOSENSUS-001`、`HelloSENSUS`、`HelloSENSUS.exe`（后改 `HelloSensusFM.exe`）、
  `appicon.png`/`otaicon.png`、AV427…、Audio1。
- 差异/风险：`PartNumber` 非 10 位、`AudioPriority`、图标命名、`ApplicationName` 空格等；OpenSensus 已证明
  **13 键经典 v1 组件本身可被系统接受**（它已装）；但是否由 QtArbiter 安装仍无定论。

**OpenIHU / SDK v4 格式（较新/商店样式）**：`ihu-manifest.py` 生成，**9,232 B**、UTF-16LE BOM、`CR CR LF`、
38 个 `[ApplicationName*]` 语言节 + `[Framework] AppIcon`：
`FormatVersion=4`、`PackageID=0x4F490034`、`PartNumber="49000034ZZ"`（8 位数字+2 字母）、
`QtVersionRequirement=511`、`ApplicationCategory=3`、`EnableMaximizedTile=1`、`AudioOutputPriority=1`、
`ApplicationVersion=436`、`UseApplicationMemory=16384`、`IconPath="app_pane.png"`、`IconPathOTA="icon.png"`、
`IconPathMinimized="mini.png"`、`ViewProcessName="HelloSensusFM.exe"`、`ApplicationName="HelloSENSUS"`。
**图标约定**：`app_pane.png` 84×84、`icon.png` 84×84、`mini.png` 80×80、`tile_icon.png` 176×176。
**QML/SpaComponents**：OpenIHU 文档说 Zip 应含 `qml/main.qml` 与 `SpaComponents/`（原厂组件需从自己的包拷）；
view exe 要响应 `QIVIBuiltInSystemUI` 的 `notifyWillSetWidgetState` / `reportDidSetWidgetStateCompleted`。
我们给 OpenIHU 包的 qml/SpaComponents 是从 OpenSensus 拷的（HelloSENSUS 自己的 native exe 不读取它们）。
**注意**：`ihu-manifest.py` 强制 PartNumber 8 位数字+2 位大写字母；旧 `HELLOSENSUS-001` 会直接报错。
`vbf_tool` 的 README 说明经典格式的规则（Qt510、13键、无空格）**不能套到 v4 样本**上。

### 4.4 安装触发路径（本轮最重要的修正）

**正确的图1/图2流程**（来自用户图示 + OpenIHU 文档 + 本地 QtArbiter 逆向互证）：

```
U盘选择 0x<PackageID>.zip
  → 复制到 \HDD7\apl\0x<PackageID>.zip
  → 获取 PackageID（读 Manifest）
  → 调用 NotifyInstall
  → QtArbiter 收到 IPI_QtArbiterNotifyInstallEvent(packageID, path, install_type)
  → InstallRequest → UnZipTemporary → ReadManifestFile → CreateFolder / CreateDataFolder
  → 安装登记 → 发 NotifyInstallEnd → \HDD3\Qt\0x<ID>\app + data，出 tile
```

- 本地逆向证据：`app_permission_boundary\evidence_bench_behavior.md` §3.2/§3.3：
  入口事件为单包 `IPI_QtArbiterNotifyInstallEvent`；之后 `InstallRequest::DoAction` 构造 phases；
  `UnZipTemporary`→`ReadManifestFile`→…→`NotifyInstallEnd`；存在 `Busy!`、`PackageMax!` 等闸门。
- **只复制到 HDD7\apl 不等于安装**：没有 NotifyInstall，QtArbiter 不会自己扫描该 ZIP。
- **APP VBF** 是另一种交付：由刷写器/更新系统按 APP 类型处理，触发安装；OpenIHU 文档明确“flash → QtArbiter installs tile”。
- 我们此前的语音 VBF（A 类）走的是“Voice DB 更新”路径：它把 Zip 写到 HDD7，但**没有发出
  NotifyInstall**。所以反复改 PackageID/版本/体积/qml 都没用。
- **⚠️ 尚未验证**：图1/图2 是否已有可用的现成安装器（谁调 NotifyInstall）；我们的 APP VBF AA 被版本门拒、
  ZZ 待测；OpenIHU 文档自述 APP VBF 装车尚未确认。

### 4.5 应用安装历史证据（为何以前“只写 zip 不装”）

| 现象 | 观测 |
|---|---|
| `\HDD7\apl` 出现 `0x5A5A0004.zip` 412.7 KB、`0x5A5A0008.dat` 22 B；HDD3 无 `0x5a5a0004` | 语音 VBF 只写了数据记录；没有 app 安装请求 |
| `\HDD3\Qt` 只有 `0xdb305aa4`，没有 0x5a5a/0x05a5a/0x5a5a7e34/0x4f497e34 | 多轮包都未触发 QtArbiter；换 ID/尺寸/嵌套均无效 |
| `HDD7` 中旧的 `0x5A5A0002/0006/0100/5A5A008/05A5A008` 等 zip | 历史测试残留；清理后只剩目标 zip 仍不装 |
| 双应用槽只装 OpenSensus（第一） | 早期我们以为是 Busy；后来文档显示根本 trigger 不完整；**不能据此断言 QtArbiter 双应用必丢** |
| “已安装 Voice control database”、应用列表为空 | 语音 DB 更新成功；App 未安装 |
| `已安装更新的版本` | 版本门拒绝 VBF（语音外层 DBVER、APP VBF sw_version、或同版本 App 等）；非包体结构错 |
| FindParking 1.7 MB EXE 正常装、Manifest 13.6 KB | 推翻“大小/清单过大”假设 |

### 4.6 当前正确的应用收尾清单（未来真正要跑通时）

- 目标 Qt tile 路径：`\HDD3\Qt\0x4f490034\app\HelloSensusFM.exe`（+ `data`）。
- 如果是 **APP VBF**：`sw_part_type=APP`、`data_format_identifier=0x00`、`sw_part_number=49000034`、
  `sw_version=当前高值`，2 块；用支持新 part number 的 VBF 刷写器。目前 `sw_version=ZZ` 待测。
- 如果是 **NotifyInstall**：ZIP 就位后调用 NotifyInstall（PackageID `0x4F490034` + `\HDD7\apl\0x4F490034.zip`），
  等到结果，再看 HDD3。
- 如果 **native OpenIHU 路线**：`\SD2\APL\OpenIHU\` + `ihuboot.exe` + `autostart.txt`，通过 USB load mode
  （`APL_LOAD_MODE_ON.dat` + `APL\`，冷启动）或 app 分区 VBF；不是 tile，需要 autostart hook（例如
  `ihu-autostart-patch.py` 改 TOM.exe 等；**未实车确认**）。
- 若担心 HelloSENSUS 是 native 而不能作为 Qt tile：可以先验证安装触发是否通（HDD3 出现目录即可证明
  QtArbiter 已处理），再处理 Qt/QML/IVIExtension 启动握手或切换 native 路线。

---

## 5. HelloSENSUS 项目资料

### 5.1 UI 演进与当前候选

| 版本 | 资料位置 | 主要变化/状态 |
|---|---|---|
| v3.0 / v3.1 | `analysis\ui_preview_v3_20261222\`、`ui_preview_v3_1_...`、`analysis\vm\out\ui_v3_...` | 文件管理初版/设计预览、启动开屏等（见对应 README） |
| v3.2 | `analysis\design_freeze_v3_2_20261222\`、`ui_preview_v3_2_20261222\`、`ui_v3_2_20261222` | 设计冻结；嵌入 768×1024 极光开屏图 |
| v3.3 | `analysis\ui_preview_v3_3_20261222\`、`ui_v3_3_20261222` | 文件管理器多页、版本信息、VBF 列表/详情等 |
| **v3.4** | `analysis\ui_preview_v3_4_20261222\`、`analysis\vm\out\ui_v3_4_20261222\` | 挂载候选扩展、存储卷自检、VBF 独立交叉校验、通用查看器、新极光图标；**未台架** |

**v3.4 候选产物**：
- `HelloSENSUS_UI3_4_candidate.exe`：**1,922,560 B**，SHA
  `2a3515243a71529aea68b9d12d8cbb4522c60dc6387b84f874fcb89af408c46a`；PE32/ARM `0x1C2`/subsystem9；
  仅 `COREDLL.dll` 71 ordinal 导入；`build_local_log.txt` 含 BUILD_OK。
- 源码 ZIP：`HelloSENSUS-UI3_4-20261222-source.zip` 711,944 B，SHA `ad56f8aa…`；源码在
  `analysis\vm\stage\lyra_fm_sku\`（已在 `ui_v3_4_20261222\src`）。
- 新图标：`appicon.png`/`otaicon.png`/`minicon.png` 84×84 RGBA 14,795 B，SHA `6413a2ea…`；另有 96/48 BMP
  与 1024 master。
- 预览/说明：`analysis\ui_preview_v3_4_20261222\README_UI_v3_4_更新说明_20261222.md`、`README_当前状态.md` 等。
- lean 载荷：`analysis\vm\out\ui_v3_4_lean_20261222\HelloSENSUS_UI3_4_lean.exe` **448,000 B**，
  SHA `16ea69b8…`；开屏图从 768×1024 降为 192×256；用于“缩小体积”实验（现已知非必要）。
- **v3.4 完整说明**：`analysis\vm\out\ui_v3_4_20261222\README_UI_v3_4_更新说明_20261222.md` 及
  `README_当前状态.md`（含构建、验证、台架前必须确认项、未决项）。

### 5.2 UI v3.4 功能（摘要）

- 文件管理：U 盘/本机卷浏览、排序、查找、新建文件夹、空文件、复制/移动/删除、64 位大小/修改时间。
- **挂载候选扩展 + 存储卷自检**：候选名 USBHD/Storage Card/SDMC/FlashDisk/Flash/MSOCF/USB/MMC/SD/Hard Disk/HDD2/HDD3；
  自检会写/删 4 字节 `.hs_vol_probe.tmp` 探针（用户手动页），写日志 `\Temp\HelloSENSUS.log`。
- **VBF 独立交叉校验**（`vbf_generic.cpp`）：独立 header/blob/LZSS/CRC；≤32MB/data_format0x10 深解；
  详情页显示“独立交叉校验 通过 · N/N 块”。
- **通用 VBF 查看器**：列表/块表/CRC/独立解码；非 SPA_APPLICATION 或 >32MB 可看；不安装。
- **新图标**（去白边极光）：84×84 RGBA / BMP；未随旧 VBF 进台架。
- 版本页显示 AV428、v3.4、构建日期、768×1024、日志；顶部只有“文件管理器”。
- 旧版 v3.3 的功能在 v3.4 保持。详细界面见预览 `previews\`（HTML+Chrome 设计图，不是实机截图）。

### 5.3 Hello 的 VBF/ID 尝试（关键时间线）

| 尝试（文件/ID） | 载荷/版本 | 台架结果/证据 |
|---|---|---|
| **CL/2029127/AV427, `0x5A5A0100`**，`HelloSENSUS_0x5A5A0100_CL_DB2029127_AV427_installed_on_usb.vbf` | 旧 230,912 B EXE，App ZIP 138,834 B；SHA `c3ed283a…` | **唯一有记录的台架“已安装”**（`BENCH_UPGRADE_HELLOSENSUS`，非干净状态；但用户反馈未显示图标，运行未确认） |
| DA/2029128/AV2 等 | older | 被拒“已安装更新版本” |
| 7 位 `0x5A5A008`（CM/2029128/AV428） | old | VBF 写入正常，但软件未安装 |
| 8 位 `0x05A5A008`（CM/2029128/AV428） | old | 后续台架/目录无 Hello |
| `0x05A5A008 / CN / 2029129 / AV429` | v3.4 新 EXE 1,922,560 B；App ZIP 422,581 B；SHA `2fcd840c…` | VBF 可读、写入正常，**未装**；只出现 Voice DB 更新 |
| `0x5A5A0100 / CL / 2029127 / AV428` 对照 | v3.4 新 EXE | 提示“已安装了新的版本”（版本门拒绝；当时 DB 已经 2029130） |
| `0x5A5A0100 / CO / 2029130 / AV430` | v3.4 新 EXE | 显示“已安装 Voice control database”，HDD3 无应用；用户确认版本号升了、应用为空 |
| `0x5A5A0100 / CP / 2029131 / AV431` 小载荷（旧 230,912 B EXE） | small | 仍无 HelloSENSUS（详细反馈未单独记录；HDD7 留 135.6 KB zip） |
| **OpenSensus + Hello 双应用（OpenSensus 第一）** `FK/2030166` | 新 v3.4 422 KB；`0x5A5A0004` | HDD7 两 zip 写入；HDD3 只 `0xdb305aa4`；Hello 无目录 |
| 双应用 v2（Hello 第一、`HelloSensusFM.exe`、FL/2030167） | 新 v3.4 | 仍无 Hello；HHD7 zip 412.7 KB；HDD3 只 OpenSensus |
| lean v3.4（FM/2030168，App ZIP 237,310 B） | lean 448,000 B | 被“已安装更新的版本”拒绝 |
| 单应用 v4（无 OpenSensus） FN/2030169 | lean | 只新增 22 B `.dat`，无新 zip、HDD3 无目录 |
| 单应用 nested v4 FO/2030170（`0x5A5A0004`） | nested（加 `res/readme.txt`） | HDD7 两文件写入正常（zip 237,494 B + dat）；HDD3 无目录 |
| **新 ID `0x5A5A7E34`** FP/2030171 | nested lean | HDD7 有 `0x5A5A7E34.zip`；HDD3 无目录 |
| **APP VBF AA** `0x4F490034 / PartNumber 49000034AA` | OpenIHU APP VBF；AV435 | 提示“已安装更新的版本” |
| **APP VBF ZZ** `49000034ZZ`，AV436 | OpenIHU APP VBF；sw_version=ZZ | **已重打、待台架**（截至 2026-12-23 09:30 无结果） |

### 5.4 前几版对照的来源

- `analysis\vm\out\vbf_ui3_4_*` 及 `analysis\安装路径校正...`、`analysis\交付说明_应用包与配置差异...`；
  `vbf_tool\catalog\catalog.json` 有每条构建记录（id/时间/SHA/字段/备注/报告路径）。
- 旧版 v3.4 全量包：`analysis\vm\out\ui_v3_4_20261222\`；预览：`analysis\ui_preview_v3_4_20261222\`。
- 完整历史报告见这些目录下 README（含 `README_未安装_样本对比与对照包_...`、`README_反馈2...`、
  `README_反馈3...`、`README_双应用v2...`、`README_lean...`、`README_新PackageID...` 等）。

### 5.5 当前 OpenIHU APP VBF 交付（最新，待测）

工作目录：`analysis\vm\out\openihu_app_vbf_20261222\`；交付副本：
`analysis\安装路径校正_OpenIHU_20261222\`；U 盘根。

| 文件 | 大小 | SHA-256 | 状态 |
|---|---:|---|---|
| `HelloSENSUS_APP_49000034ZZ.vbf` | 295,676 B | `377a0f9c7aba2dbec792016800aa737b0c0f127c138d6fbf4b903b4fc2bd54c5` | **当前 U 盘**；待台架 |
| `0x4F490034.zip`（ZZ 配套） | 295,355 B | `fae498d68f3ccfe4133162dd7f6940ff5956a14e0716778529f5c1e636a26c65` | 当前 U 盘；NotifyInstall 用 |
| `HelloSENSUS_APP_49000034AA.vbf`（旧） | 295,676 B | `27c3bd2f…`（备份） | 被“已安装更新的版本”拒绝 |
| `0x4F490034.zip`（AA 旧） | 295,355 B | `059bbbe8…`（备份） | 历史 |
| `pkg\ManifestFile.ini` | 9,232 B | — | FormatVersion=4、PartNumber=49000034ZZ、AV436 |
| `pkg\HelloSensusFM.exe` | 448,000 B | `16ea69b8…` | lean v3.4（低清开屏） |

**APP VBF 检查结果（`ihu-vbf.py info`）**：`sw_part_number="49000034"`、`sw_version="ZZ"`、
`sw_part_type=APP`、`data_format_identifier=0x00`、`ecu_address=0x1201`、`file_checksum` OK；
块 `0xFFFFFFFF`=14 B `0x4F490034.zip`、块 `0xFFFFFF02`=295,355 B ZIP，CRC16 均 OK。
`pkg` 含 QML/SpaComponents（从 OpenSensus 拷贝，不参与 native exe 运行）与四张标准名图标。
- **判定树**：
  - ZZ 仍“已安装更新的版本” → 版本门不是 sw_version / 该入口不接受新 part → 改走 NotifyInstall 或 native 路线；
  - 写入成功但 HDD3 无 `0x4f490034` → APP VBF 可能未触发 QtArbiter/该刷写器未认可 APP；
  - HDD3 出现 `0x4f490034` 但 tile 不出/点击无反应 → native exe 缺 Qt/QML widget-state 握手 → 做 Qt 壳或 native 路线；
  - 有 tile 能打开 → 成功；之后可恢复 1.92 MB 高清开屏 EXE 并重打一次。

### 5.6 当前未决事项（按优先级）

1. **APP VBF ZZ 的台架结果**（是否通过版本门、是否在 HDD3 出现 0x4f490034 / tile）。
2. **如何调用 NotifyInstall**：台架图已指出需要，但本地没有找到现成安装器/接口实现；需要向用户/OpenIHU 问或复制其工具。
3. **Hi 等原生/tile 启动**：native Hello 与 Qt tile 的架构差别（QML/SpaComponents/IVIExtension 握手）；
   需要判断是否把 Hello 封装为 Qt view 还是走 `\SD2\APL\OpenIHU` 原生路线。
4. **版本门规则**：经典 5 块样本的局部现象不能外推到 APP VBF；不要盲升版本。
5. **旧版 UI 的新图标**挂载/裁切、VBF 查看器/自检在实机 coredll 环境的表现未台架验证。

---

## 6. 其他关键资料线（摘要）

### 6.1 OpenIHU（根目录 `OpenIHU\`；中文解读 `OpenIHU-项目说明.md`）

- 2026-12-22 公开 **OpenIHU SDK v0.1 preview** 与 **全屏 CarPlay DIY 指南**；非商业，MIT（SDK自有代码）；
  不分发沃尔沃二进制。仓库镜像 54 文件（含 `docs/carplay-fullscreen` 6 文件）。
- 两类 app（见 §4.1）、工具链（clang+lld、ARM 入口修复、thunk/softfp、crt0）、QEMU 模拟器；
  APP VBF + `ihu-manifest.py`/`ihu-vbf.py`；native autostart、`APL_LOAD_MODE_ON.dat` 冷启动 load mode；
  HMI 客户端名单（~35）与 widget-state 握手；Qt 5.1/QML 约束。
- CarPlay 全屏：补丁 app/OS 字节、解码器启动宽度 960、748×840、B13/B17 实车；
  与 Hello 的安装路线无关（见 §3.5）。
- 完整阅读顺序见 `OpenIHU-项目说明.md` 第 9 节；原始文档优先于解读。

### 6.2 aoihu（根目录 `aoihu\`；中文解读 `aoihu-项目说明.md`）

- 覆盖：平台架构、Qt App/shell 契约、官方地图更新分发链（bootstrap→manifest→nodes→chunks）、
  `.enc`/NDS 解密（NDS 8 字节重复 XOR 密钥 `921bb96a64e019af`）、VBF 0x10 编解码、USB 安装契约、
  实机网络抓包、存量提取向量、工具链。
- 本地核对更正（§13）：**VBF blob 起点 0x246 不是全局常量**（本地经典 App VBF 是 210 B 头 / 0xD2 起、
  `loc=0`，目标由 manifest P/F 表达）；Manifest 有代际差异（v1/Qt510 vs v4/Qt511）；
  官方 App 只走 OTA 的结论需补本地“自研 App VBF 曾装过”的例外；QIVI 6 导入只是示例静态导入（实际更多）。
- 对 Hello 相关：Qt App 包结构、Manifest 字段、QtArbiter/白名单背景；不要把作者较新车型规则全盘套本地。

### 6.3 sensus-sdk（`sensus-sdk\`；分析 `sensus-sdk-用途分析.md`）

- 基于公开 reverse-engineering 的 SPA Qt App 运行时（SpaApplicationViewer、HMI shell bridge、
  Framework/Settings 等）；`IVIExtension` 导入库与示例；MSVC2008 + Qt5.1 CE7 ARM；
  示例作者实机测过；**无 LICENSE，仅参考，复用前需联系作者**。
- 若要制作真正的 Qt tile Hello（带 QML/widget-state 握手），这是最现实的参考路线。

### 6.4 QtArbiter / 权限边界与白名单（`app_permission_boundary\`）

- 入口：`QtArbiter.exe` 从 Manifest 读包；事件驱动安装（见 §4.4）；`Busy!`/`PackageMax!`/`HddWarning!`
  等拒绝分支；回滚/恢复目录机制；安装完成 `NotifyInstallEnd`。
- **无 per-PackageID 文件/进程权限隔离**证据；Manifest 无 Permission 字段；QtArbiter 的 AccessControl
  更多是 IPI 白名单/通知；`HMIManager` 只认内置 ~35 个客户端（大写比较）——因此新 native exe 名不能
  直接注册 HMI，这也解释了 OpenIHU native 路线（自绘全屏窗口）与 Qt tile 的区别。
- 证据文件：`evidence_bench_behavior.md`、`evidence_app_comparison.md`、`evidence_qtarbiter_access.md`、
  `可投放应用系统权限边界确认报告_2026-12-19.md`、`IHU_SDK_导出清单_阅读笔记_2026-12-19.md`。
- 旧样本 2.vbf 双应用只装一个：`Busy!` 是最可能解释（当时我们的安装触发仍来自语音 VBF/上游不明确，
  不要把它当 QtArbiter 的绝对规律；见证据文档 §3.3）。
- `qtarbiter_*` 顶层 .txt 是当时从 eMMC 提取的字符串/反汇编资料；`qtarbiter_paths.txt` 可查日志候选路径。

### 6.5 其他

- `vbf_analysis\`：官方三包（V3、CHG、CZ）结构和块对比，`audit_structure.md`、`audit_payload.md`。
- `vbf_two_apps\`：2026-12-19/20 双应用与版本/编解码实验（大量审计、readback、ROUND2/3、版本控制）；
  关键文档：`REPORT.md`、`FINAL_ANALYSIS_2026-12-19.md`、`VBF_可安装生成说明_2026-12-20.md`、
  `VBF版本号字段规律总结_2026-12-20.md`、`WHY_STILL_REJECTED.md`、`VBF版本号...` 等。
- `vbf_packroom\`：图形打包工具与样例/模板；`README.md`。
- `team\`：第二轮审计与验证报告（dedb、exact_manifest、slot remap、version bump 等）。
- `VBF三包对比报告_2026-12-19\`：DOCX 768 KB + PDF 1.47 MB，三包对比（适合直接阅读）。
- `wince7-sandbox\`：QEMU/WinCE7 沙盒（镜像/工具/日志）；`README.md` 说明局限（QtArbiter 不起）。
- `log_analysis\`、`vcc_dat_analysis\`：台架日志解析与 vcc_dat 数据；`vcc_dat_阅读报告.md`。
- `aoihu\apps\FileExport_app`：USB/文件访问探针参考（`UsbExporter` 候选卷名、日志），
  v3.4 的卷候选来自这里。
- `release\_tools`：Inno Setup、嵌入式 Python 等打包尝试工具。
- `analysis\LyraTool\`、`analysis\aoihu_review_20261222\`、`analysis\design_freeze_v3_2_20261222\` 等：
  分主题分析/设计冻结。`analysis\ui_preview_v3_*` 是各版设计图与预览。
- `.deps`、`.pip_tmp`、`.zig_tmp2`：依赖/工具链缓存；`tools\ghidra_12.2_PUBLIC`、`jdk...` 为 RE 工具。

---

## 7. 证据等级与常见误读（复盘）

| 容易误读 | 正确理解 |
|---|---|
| “VBF 写入流程正常 → 应用应该出现了” | 只证明 updater 写了 `\HDD7\apl`；**未调用 NotifyInstall** 就不算安装请求（本轮更正） |
| “OpenSensus 装上了，所以我们的语音 VBF 能装 app” | OpenSensus 的安装来源未定；可能是 APP VBF/商店/NotifyInstall 先装好；不能用它来证明语音载体能装 App |
| “换上新的 PackageID 就能装” | 我们试过 0x5A5A0004、0x5A5A7E34、0x4F490034；若未触发 notify / 版本门未过，ID 无意义 |
| “App ZIP 体积上限 256 KiB” | 商店 FindParking.exe 1.7 MB、manifest 13.6 KB 可装；推翻；lean 非必需 |
| “有 qml/SpaComponents 就一定能装” | 两个已装样例都有；但先决是安装通道；是否必须/是否足够尚未证 |
| “VBF 版本号按固定规则递增就能过” | 历史成功/被拒混合，H9/H10/H11 未证；`version_assessment` 不是安装预测 |
| “APP VBF 是 OpenIHU 实车验证过的” | OpenIHU README 明确：包格式对原厂样本校对，**装车尚未确认**；我们的 AA 被拒、ZZ 待测 |
| “native OpenIHU app 能像 tile 一样出现” | 文档说 native 走 autostart 自绘窗口，不是 tile；HMIManager 不认新 exe 名 |
| “QEMU 沙盒通过 = 台架通过” | 沙盒缺 QtArbiter/WatchDog，coredll 也不完全匹配；不能替代实机 |
| “日志/README 的旧结论永远有效” | `aoihu-项目说明.md` §13 已修订若干旧说法；以带日期的最新章节/本地实测为准 |

---

## 8. 当前 U 盘、最新产物与版本

### 8.1 U 盘 `I:\` 当前（2026-12-23 09:30 查询）

```
I:\
├─ HelloSENSUS_APP_49000034ZZ.vbf  295,676 B  (APP VBF, sw=49000034/ZZ, AV436; 待台架)
├─ 0x4F490034.zip                  295,355 B  (同内容 App ZIP; NotifyInstall 用)
├─ 安装路径校正_OpenIHU_20261222\             (新路径说明 + 图1-3 + ZZ VBF/ZIP/Manifest)
└─ 交付说明_20261222\                          (旧版差异分析 + 截图；顶部已加更正)
```

- 旧的语音类 VBF 已从 U 盘移走；主要备份在 `analysis\vm\out\...`；不要误用。
- F 盘已挂载：`F:\Hello_SENSUS_工程材料\` 有 01–22 主归档；本轮最新 APP/说明文档可另归档到
  `F:\Hello_SENSUS_工程材料\`（若本次整理同步）。
- 最新 `analysis\vm\out` 目录：`openihu_app_vbf_20261222\`（当前 APP VBF 生成/解包/校验）、
  `ui_v3_4_20261222\`、`ui_v3_4_lean_20261222\`、`vbf_ui3_4_*` 系列（历史实验）。完整列表见 §10。

### 8.2 核心产物哈希速查

| 对象 | 大小 | SHA-256 |
|---|---:|---|
| HelloSENSUS UI v3.4 完整 EXE | 1,922,560 B | `2a3515243a71529aea68b9d12d8cbb4522c60dc6387b84f874fcb89af408c46a` |
| v3.4 源码 ZIP | 711,944 B | `ad56f8aa4ec1ea4b40f98ac85420607aa5e2bf587027b1cbc1090794984fceff` |
| lean v3.4 EXE | 448,000 B | `16ea69b874ce6040213c57c282232e96e7422e72963be960c24bb3388c67cec2` |
| 新图标（84×84） | 14,795 B | `6413a2ea7b700434568162c75501a6c692d738832fb4292cce345335f16d8962` |
| OpenSensus 原始 VBF | 148,346 B | `b4cf7fbc2cd632a7a3f511d0a367271741060444e600900e350550db41701d6b` |
| OpenSensus App ZIP | 130,639 B | `85099d138f035b6a4ba82df2e58b4ff02e3f8a05e3385498f5fbe29823841697` |
| 旧成功 Hello CL/AV427 VBF | 157,486 B | `c3ed283a20f530a1ff5707703e2f77e5df3bc9e0d216c4b6b37dbcaabb881802` |
| HelloSENSUS APP VBF ZZ（当前） | 295,676 B | `377a0f9c7aba2dbec792016800aa737b0c0f127c138d6fbf4b903b4fc2bd54c5` |
| 0x4F490034.zip（当前） | 295,355 B | `fae498d68f3ccfe4133162dd7f6940ff5956a14e0716778529f5c1e636a26c65` |
| APP VBF AA（被拒） | 295,676 B | `27c3bd2fb323b83a07e5c87187a844bff1860cc1c545c57493a47c052acd4705` |
| 最新 APP manifest（ZZ） | 9,232 B | —（FormatVersion=4、PartNumber=49000034ZZ、AV436） |

---

## 9. 建议的下一步路线（按顺序）

1. **先验证 APP VBF ZZ**：用支持新 part number 的 VBF 刷写工具刷 `I:\HelloSENSUS_APP_49000034ZZ.vbf`；
   看是否过版本门、是否写/解包到 `\HDD3\Qt\0x4f490034`、是否出 tile。若仍“已安装更新的版本”，
   说明该版本门不是 `sw_version`；不要继续盲升，改走 2/3。
2. **找/做 NotifyInstall 安装器**：按图1/图2（USB ZIP → `\HDD7\apl\0x4F490034.zip` → NotifyInstall）。
   这是绕开语音 VBF 版本门的正路；可向 OpenIHU 社区/原工具作者确认接口或工具。
3. **如果安装通道打通（HDD3 出现 0x4f490034）但 tile 不工作**：针对 `native GL vs Qt/QML`：
   - 做 Qt/QML view 外壳（sensus-sdk/OpenIHU qmlhost 路线；需 widget-state 握手），或
   - 走 native OpenIHU 路线：`\SD2\APL\OpenIHU\` + `ihuboot`/`autostart`/USB load mode（需改 stock TOM 等，风险高）；
   - 这已不是 VBF 头能解决的。
4. **安装成功后**：恢复完整 v3.4 1.92 MB EXE（现 lean 只是历史实验），重打 APP VBF/ZIP，再测试开屏/新图标/自检/通用查看器。
5. **想进一步确认失败阶段**：取 QtArbiter 日志（`UI_QTARBITER.LOG` 候选见 `qtarbiter_paths.txt`），
   关键词：`OnIPI_QtArbiterNotifyInstallEvent`、`Busy!`、`PackageMax!`、`UnZipTemporaryFailure`、
   `ManifestReadFailure`、`InstallFailure packageid=0x4f490034`、`InstallRequest DoAction`、`NotifyInstallEnd`。
6. **不要**在没有新证据时继续改：PackageID、App ZIP 大小、qml 目录、PartNumber 试验；先解决安装触发与版本门。

---

## 10. 资料地图（目录 → 内容）

以下文件数/体积为 2026-12-23 09:20 左右统计（排除 `__pycache__`/`node_modules`），用于找资料，不是必须逐文件读。

| 目录 | 文件数 | 大小 | 内容/首要入口 |
|---|---:|---:|---|
| `analysis\` | 7,636 | 427.7 MB | 全部专题分析/预览/构建输出；重点见 `analysis\vm\out\`、`analysis\ui_preview_v3_4_*`、`analysis\安装路径校正_OpenIHU_20261222\`、`analysis\交付说明_应用包与配置差异_20261222\`、`analysis\OpenSensus\` |
| `aoihu\` | 183 | 10.8 MB | aoihu 公开仓库镜像（地图/更新/VBF/App SDK/网络研究）；中文解读 `aoihu-项目说明.md`（根目录） |
| `OpenIHU\` | 54 | 0.2 MB | OpenIHU 最新镜像（SDK + CarPlay）；中文解读 `OpenIHU-项目说明.md` |
| `sensus-sdk\` | 25 | 1.3 MB | sls13n Sensus SDK 镜像；分析 `sensus-sdk-用途分析.md` |
| `app_permission_boundary\` | 20 | 0.9 MB | QtArbiter 安装/白名单/权限逆向证据（`evidence_*.md` 等） |
| `vbf_tool\` | 962 | 209.6 MB | VBF 工作台代码/文档/自测/版本目录/上传与产物；`README.md`、`实现说明.md`、`vbf.py`、`catalog\catalog.json`、`output\`、`uploads\` |
| `vbf_packroom\` | 141 | 31.9 MB | 图形化 VBF 打包室（`README.md`、`PACKROOM.exe`、samples/templates） |
| `vbf_two_apps\` | 391 | 40.3 MB | 2026-12-19/20 双应用/编解码/版本实验档案（`REPORT.md` 等） |
| `vbf_analysis\` | 52 | 2.1 MB | 官方三包结构/载荷审计与提取块 |
| `vbf_metadata_sync\` | 26 | 1.2 MB | 元数据同步实验（REPORT/verify） |
| `team\` | 585 | 21.6 MB | 第二轮/第三轮审计验证（多份 *_audit.md） |
| `wince7-sandbox\` | 3,574 | 1.35 GB | QEMU WinCE7 沙盒/镜像/日志/工具；`README.md`（限制） |
| `log_analysis\` | 18 | 1.8 MB | 台架日志解析（decoded/screenshots/汇总） |
| `vcc_dat_analysis\` | 4 | 1.4 MB | vcc_dat 解析报告与 CSV |
| `VBF三包对比报告_2026-12-19\` | 7 | 2.9 MB | DOCX+PDF 三包对比 |
| `tools\` | 5,898 | 1.83 GB | Ghidra/JDK/RE 工具与下载（多为工具；非项目结论） |
| `release\_tools\` | 4 | 3.1 MB | Inno Setup/Python embed/hello 测试等 |
| `analysis\OpenIHU_repo\` | — | — | 我们早期的 OpenIHU 下载副本（较旧，不含 CarPlay 文档）；最新用根 `OpenIHU\` |
| `analysis\ui_preview_v3_*` | 多个 | — | 各版本设计预览、HTML、PNG、预览清单/说明 |
| `analysis\vm\out\ui_v3_*` | 多个 | — | 各版 UI 源码/候选 EXE/预览；v3.4 当前候选见上 |
| `analysis\vm\out\vbf_*` | 多个 | — | 各轮 VBF 实验、build/verify/host 结果、失败备份 |
| `analysis\vm\out\openihu_app_vbf_20261222\` | — | — | 当前 APP VBF 包、解包 ZIP、manifest、校验 |
| `F:\Hello_SENSUS_工程材料\` | — | — | F 盘归档 01–22（源码/预览/候选/aoihu核对/早期 VBF）；当前可追加 23+ |

### 首要阅读顺序（从结论到细节）

1. 本文 §0、§5.5（当前状态与最新 APP VBF）、§4.4（安装路径）。
2. `analysis\安装路径校正_OpenIHU_20261222\README_安装路径校正_OpenIHU_20261222.md`（含图1-3 + ZZ 追加）。
3. `OpenIHU-项目说明.md` → `OpenIHU\sdk\README.md` → `sdk\docs\{system-notes,qt-apps,deployment,native-apps}.md`。
4. `analysis\vm\out\ui_v3_4_20261222\README_当前状态.md` + `README_UI_v3_4_更新说明_20261222.md`。
5. `vbf_tool\README.md`（格式/状态/版本规则/扩展格式）与 `docs\VBF版本号字段规律总结_2026-12-20.md`。
6. `analysis\交付说明_应用包与配置差异_20261222\交付说明_应用包与配置差异分析_20261222.md`（截图差异；顶部有更正）。
7. `aoihu-项目说明.md` §13 与 `app_permission_boundary\evidence_bench_behavior.md`（安装机制）。
8. `vbf_two_apps\REPORT.md`、`ROUND3_RESULTS_2026-12-20.md`、`FINAL_ANALYSIS_2026-12-19.md`（历史实证）。

### 关键源文档/工具文件

- VBF 核心：`vbf_tool\vbf_core.py`、`vbf_tool\vbf.py`、`vbf_tool\vbf_version_rules.py`、`vbf_tool\app_compat.py`；
- 独立通用解析：`analysis\vm\out\ui_v3_4_20261222\src\vbf_generic.cpp`、`vbf_cpp_test\host\`；
- OpenIHU：`OpenIHU\sdk\tools\ihu-vbf.py`、`ihu-manifest.py`、`sdk\samples\hello-qml\app.conf`、`sdk\samples\hello-qml\pkg\`；
- Hello 源码：`analysis\vm\stage\lyra_fm_sku\src\`（有构建脚本 `build_local.bat`）；
  UI HTML/CSS 预览源：`analysis\ui_preview_v3_4_20261222\html\`、`build_v34_previews.py`；
- 已装包样本：`analysis\OpenSensus\unpacked\apps\0xDB305AA4.zip`、`OpenSensus\unpacked\apps\0xDB305AA4\`。
- 台架截图：`analysis\交付说明...\附件1_OpenSensus...jpg`、`附件2_FindParking...jpg`；
  `analysis\安装路径校正...\图1...png`、`图2...png`、`图3...jpg`；其它用户上传见 `C:\Users\hp\.dsh\attachments\v1\objects\`。

---

## 11. 重要外部链接与法律/风险提醒

- OpenIHU：<https://github.com/x119/OpenIHU>（本地 `OpenIHU\`；中文 `OpenIHU-项目说明.md`；网站 <https://openihu.com>）
- aoihu：本地 `aoihu\`；中文 `aoihu-项目说明.md`
- sensus-sdk：本地 `sensus-sdk\`；分析 `sensus-sdk-用途分析.md`
- QtArbiter 资料：`app_permission_boundary\` 中的 `evidence_*.md` 和 `qtarbiter_*` 顶层文本
- **非官方、自担风险**：改车机可能需重刷/失保；刷写时接稳定电源；保留 stock VBF；仅驻车操作；
  不用于分发原厂沃尔沃/微软/Qt 文件。OpenIHU 是非商业社区，与 Aurora/IHU Deployment 无关。
- **本文写作时尚未验证**：APP VBF ZZ 的台架结果、NotifyInstall 工具是否存在、Qt tile 是否接受
  native Hello exe、OpenIHU 的 APP VBF 本身也“尚未在车上确认”。请勿把“文档规范”当成“实测成功”。

---

## 12. 附录：快速命令与关键文件

### 12.1 通用 VBF（经典/A/B 类）与 APP VBF（OpenIHU）别混用

```powershell
# 经典/扩展 VBF：校验/查看/构建（vbf_tool）
cd D:\工作\Sensus车机\vbf_tool
python vbf.py verify <file.vbf>
python vbf.py inspect <file.vbf>
python vbf.py build --base <base.vbf> --app-a <app.zip> ... --out <out.vbf>

# OpenIHU APP VBF：info/unpack/pack
python D:\工作\Sensus车机\OpenIHU\sdk\tools\ihu-vbf.py info <app.vbf>
python D:\工作\Sensus车机\OpenIHU\sdk\tools\ihu-vbf.py unpack <app.vbf> <outdir>
# 或用 app.conf+manifest 从 pkg 目录重打
```

### 12.2 当前判断/排查顺序（速记）

1. 是否用 **APP VBF 或 NotifyInstall**？只写 HDD7 不算。
2. 提示是什么？`已安装更新版本/已安装此版本` = 版本门；`已安装Voice control database` = 走了语音 DB；写 zip 正常但没安装 = 没 notify。
3. HDD7 文件/大小与 manifest/CRC；HDD3 是否出现 `\HDD3\Qt\0x<ID>`；应用列表 tile。
4. 只有 HDD3 目录但 tile 不行 → 查 Qt/QML/IVIExtension 或 native 路线，不再改 VBF。
5. 所有结论标注日期与证据；旧 README 若与本文冲突，以本文最新核对/带日期章节为准。

### 12.3 关键截图（内嵌）

以下图片已放在本仓库根目录（原图来自用户上传/此前交付）：

![OpenSensus HDD3 app 目录](01_OpenSensus_HDD3_app.jpg)

**图 A**：已安装 OpenSensus 的 `\HDD3\Qt\0xdb305aa4\app`；有 qml/、SpaComponents/、icon.png 与 `HelloSensus_boot.log`。

![FindParking HDD3 app 目录](02_FindParking_HDD3_app.jpg)

**图 B**：商店安装的 FindParking 的 `\HDD3\Qt\0x00000035\app`；EXE 1.7 MB、ManifestFile.ini 13.6 KB、有 qml/ 与 SpaComponents/。

![USB ZIP → HDD7\\apl 流程](03_USB_zip_HDD7_flow.png)

**图 C**：USB 选择 zip → 复制到 `\HDD7\apl\` → 获取 PackageID → **调用 NotifyInstall** → 等待系统安装结果。

![NotifyInstall → InstallRequest 流程](04_NotifyInstall_InstallRequest_flow.png)

**图 D**：NotifyInstall → InstallRequest → UnZipTemporary → 读取 ManifestFile.ini → 后续安装及注册。

![箭头：复制这一步就要通知 Qt](05_arrow_notify_qt.jpg)

**图 E**：用户标注“复制到 \HDD7\apl 这一步就要通知 qt（QtArbiter）”。

> 注：本文的 DOCX 版本也内嵌了以上 5 张图；若 Markdown 阅读器不支持相对图片路径，可直接打开同目录的 5 张图片或对应的原始附件。

### 12.4 本次整理新增/改动

- 新增本文件（`D:\工作\Sensus车机\交付汇总_20261223\README_项目资料汇总与格式说明_20261223.md`）。
- 本文件引用并汇总了：
  - 新加入的 `OpenIHU-项目说明.md` / `OpenIHU\`、`aoihu-项目说明.md` / `aoihu\`、`sensus-sdk-用途分析.md` / `sensus-sdk\`；
  - 之前的 `analysis\安装路径校正_OpenIHU_20261222\`（含 ZZ 追加）、`analysis\交付说明_应用包与配置差异_20261222\`（顶部已更正）；
  - `vbf_tool\`、`vbf_two_apps\`、`app_permission_boundary\`、`analysis\vm\out\ui_v3_4_*` 等。
- 未修改任何 VBF/镜像/原始资料；只新增本汇总文档及（如已同步）F 盘/ U 盘副本。
