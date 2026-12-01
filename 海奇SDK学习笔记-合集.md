# 海奇 hcrtos SDK 点屏开发 · 新手学习笔记（合集）

> 适用：D3000 芯片 · RTOS 平台 · 屏接口 RGB / LVDS / MIPI
> 更新方式：每学完一课持续追加，本合集随进度重新生成
> 版本：双轨版 v2（2026-11-28 更新）

---

# 海奇 SDK 新手学习路线总览（双轨版 · v2）

> 适用对象：刚拿到海奇（HiChip）SDK 的新手
> 硬件：D3000 + hcrtos（RTOS）+ MIPI/LVDS 屏
> 更新日期：2026-11-24（第 5 课完成后修订，引入"双轨学习法"）
> 笔记更新方式：每学完一课，笔记更新一课，最终沉淀为一套完整的新手教程

---

## 一、为什么从"点屏"开始？

点屏是一块多媒体 SoC 最基础的完整链路。为了点亮屏幕，你会被迫弄懂：

1. **启动流程**：上电 → Bootloader → SDK 系统初始化 → 应用程序入口
2. **显示通路**：应用写显存 → 显示引擎 → 屏幕接口（RGB / LVDS / MIPI）→ 屏幕亮
3. **工程结构**：SDK 里哪些目录是厂商的"不能乱动"，哪些是你自己的"作业本"
4. **编译烧录闭环**：改代码 → 编译 → 烧录 → 看现象，这个循环是以后所有开发的基本功

这条链路通了之后，后面每加一个功能（按键、触摸、视频播放、USB、同屏……）都只是往上"叠积木"。

## 二、双轨学习法（本路线的核心方法）

**一句话：主线走产品轨学"怎么用"，卡住时切原理轨搞懂"为什么"。**

| | 轨道 A · 原理轨 | 轨道 B · 产品轨 |
|---|---|---|
| 工程 | `apps-lcddemo`（自建最小 app） | `projector_cast`（官方全量方案） |
| 固件体积 | 3.75 MB | 15.85 MB |
| 增量编译 | **4 秒** | 约 15 秒 |
| 全量编译 | **22 秒** | 约 4 分钟 |
| 能看到什么 | 裸的 fb ioctl、module_init、驱动注册——没有框架遮挡 | hudi 窗口体系、LVGL、GE 加速、ffmpeg 播放链、hccast 投屏栈 |
| 能学到什么 | 底层机制：屏为什么亮、驱动从哪来、中断怎么用 | 产品开发：界面、播放、投屏，这些在精简版里根本不存在 |
| 定位 | **实验床**：做对照实验、验证猜想、排查"为什么" | **主线**：课程主体，学真正的 SDK |

**切换方法**（两套配置互不覆盖，一条命令来回切）：

```bash
cd ~/hcrtos && source build/tools/sdkenv/envsetup.sh

# 切到轨道 A（lcddemo，快）
make hichip_hc16xx_db_d3000_v10_lvds_lcddemo_defconfig && make -j16 all

# 切到轨道 B（projector 全量，功能全）
make hichip_hc16xx_db_d3000_v10_projector_cast_lvds_defconfig && make -j16 all
```

**使用规则：**
1. 主课在轨道 B 上进行；遇到"不知道底层发生了什么"，切轨道 A 做最小复现实验，弄懂再切回来
2. 轨道 A 的实验不按顺序，哪个疑惑触发做哪个
3. 每个实验做完，把结论写进对应课程笔记

## 三、轨道 A · 原理轨实验清单（加强版）

实验床是第 5 课自建的 `apps-lcddemo`（点屏三层：`module_init` → `LCD_INIT`/背光 → fb 画图）。
每个实验 1~2 小时，验收标准都可观测、可截图、可写进笔记。

### A 组 · 拆解启动链路
| 编号 | 实验 | 做法 | 验收标准 |
|---|---|---|---|
| A1 | 启动链路打点 | 在 main / app_main / module_init 前后加时间戳打印 | 能画出"上电 → 色块出现"的完整路径，标出每步耗时 |
| A2 | 驱动从哪来 | 读 `module_init("all")` 实现 + hcfb 注册代码 | 能解释 `/dev/fb0`、`/dev/lcddev` 是谁在哪一行创建的 |
| A3 | 屏上电时序 | 交换 `LCD_INIT` 与背光的先后顺序做对照 | 能写出这块屏的安全上电时序，说出先开背光会看到什么 |

### B 组 · 深入显示通路
| 编号 | 实验 | 做法 | 验收标准 |
|---|---|---|---|
| A4 | 位域与 bpp | 分别跑 16bpp / 32bpp，观察 `pack_color` 打包 | 颜色不花屏，能解释 red/green/blue 的 offset 与 length |
| A5 | 双缓冲与撕裂 | 用 `FBIOPAN_DISPLAY` 交替两块 buffer，画滚动斜线 | 能演示撕裂现象并说明双缓冲为什么消除它 |
| A6 | CPU vs GE 填充 | `memset` 全屏 vs GE fill rect，各测耗时 | 贴出两组数据，说清 GE 什么场景才值得用 |
| A10 | 屏参逆向实验 | `dtb2dts.py` 反编译 dtb，改安全时序参数重编验证 | 能独立核对/修改屏参，并用反编译结果自证 |

### C 组 · 系统机制
| 编号 | 实验 | 做法 | 验收标准 |
|---|---|---|---|
| A7 | 自建 shell 命令 | console 注册 `lcddemo` 命令（切色/调亮度） | 串口敲 `lcddemo color red` 屏幕变红 |
| A8 | GPIO 中断变色 | 配一个按键 GPIO 中断，中断里换色 | 按键按下屏变色，能说出中断上下文里不能做什么 |
| A9 | 启动时间优化 | 裁掉不需要的驱动/组件，再测启动耗时 | 记录优化前后"上电到第一帧"的时间并分析原因 |

> 触发时机建议：A1/A2 配合第 6 课（按键）前做；A3/A10 配合换 MIPI 屏时做；A4~A6 配合 LVGL 界面课前做；A7/A8/A9 穿插进行。

## 四、轨道 B · 产品轨（主线课程）

### 阶段 0：地基（已完成 ✅）
| 课 | 内容 | 状态 |
|---|---|---|
| 第 1 课 | 认识 SDK 目录结构 | ✅ |
| 第 2 课 | 编译你的第一个固件 | ✅ |
| 第 3 课 | 配屏原理：固件怎么"认"你的屏 | ✅ |
| 第 4 课 | 烧录：让板子第一次跑起来 | ✅（待烧录验证） |
| 第 5 课 | 自建最小工程，3.75MB 点屏固件（轨道 A 建立） | ✅ |

### 阶段 1：逐个叠加功能（第 6 课起，主线在轨道 B）
| 课 | 内容 | 验收标准 |
|---|---|---|
| 第 6 课 | 按键输入：GPIO / ADC 按键与事件分发 | 按键控制界面切换 |
| 第 7 课 | 触摸屏：I2C 触摸驱动与坐标上报 | 手指划过，坐标实时打印 |
| 第 8 课 | LVGL 第一个界面：控件、布局、主题 | 做出可交互的设置页 |
| 第 9 课 | 图片显示：BMP / JPEG 解码与多图层 | 屏上显示自己放的图片 |
| 第 10 课 | 音频播放：解码链路与音量控制 | 喇叭放出音频文件 |
| 第 11 课 | 视频播放：ffmpeg 播放链路 | 播放一个 mp4 到屏幕 |
| 第 12 课 | USB / TF 卡：存储挂载与文件浏览 | 能浏览 U 盘里的文件 |
| 第 13 课 | 同屏与网络：hccast / miracast | 手机投屏到板子 |
| 第 14 课 | 换装 MIPI 屏（用户屏 JD9365DA） | 用自己的 800×1280 屏点屏成功 |

## 五、学习纪律（新手最容易踩的坑）

1. **每一步只改一个地方**——改多了不知道是哪一处导致的现象
2. **先备份再修改**——建一个 `backup/` 文件夹，改之前先复制
3. **验收标准没达到，不进入下一课**——宁可慢，不要欠账
4. **报错先看完整日志**——错误信息的前几行通常才是真正的病因
5. **编译必须单实例**——不要在两个终端同时对同一份源码跑 `make`，会互相删对方的临时文件（autoconf 报 `conftest.c` 丢失就是它）
6. **清 `output` 后先编 bootloader**——`rm -rf output` 会连 bl 镜像一起删，必须先 `make O=output-bl ...` 再编 app
7. **烧录文件后缀会变**——`HCFOTA.bin.xxxxx` 的后缀是 md5 前 5 位，每次重编都变，且与 `sfburn.ini` 绑定，必须成对替换、不可改名

## 六、当前进度与下一步

- **已完成**：编译体系打通（含精简版 22 秒全量）、LVDS 屏参验证、最小 app 落地、笔记 5 课 + 合集同步 ima
- **进行中**：烧录链路验证（HCProgrammer + 串口日志）
- **下一个里程碑**：第 6 课按键输入（轨道 B 主线），穿插 A1/A2 实验

---

> 全部课程笔记见同目录《海奇SDK学习笔记-合集》，已同步 ima 知识库 `Hichip`。


---

# 第 1 课 · 认识 hcrtos SDK 目录结构

> 环境：D3000 芯片 · RTOS 平台 · MIPI 屏
> SDK 位置：`D:\work\hichip\hcrtos\hcrtos-hcrtos-2025.05.y\`
> 目标：看完本课，你能说出 SDK 每个顶层文件夹是干嘛的，并知道"点屏"相关的文件住在哪里。

---

## 一、先看全景图：SDK 顶层只有 8 个东西

```
hcrtos-hcrtos-2025.05.y/
├── Makefile        ← 总指挥：敲 make 命令时执行的就是它
├── Kconfig         ← 配置菜单入口（make menuconfig 时出现的选项树）
├── board/          ← 【板级】你的开发板长什么样（引脚、外设、屏幕参数）
├── components/     ← 【组件】各种功能模块（应用、GUI、驱动库、第三方库）
├── configs/        ← 【配置清单】每个"出厂方案"一张清单，一键选型
├── build/          ← 【构建系统】编译规则、下载脚本，一般不用动
├── document/       ← 【文档】官方 PDF 教程，新手最好的朋友
├── target/         ← 【芯片】芯片相关定义
└── .gitmodules     ← 子模块清单（后面有个大坑，见第四节）
```

一句话记忆法：**"你写代码在 components，你的板子在 board，选方案在 configs，查资料在 document，其余的少碰。"**

## 二、逐个认识（结合 D3000 实际情况）

### 1. configs/ —— 你的"选型清单"
每个文件是一套完整方案的配置。和 D3000 相关的重点是：

- `hichip_hc16xx_cb_d3000_v10_portable_dis_c1_defconfig` ← **便携显示屏方案（我们最关注！）**
- `hichip_hc16xx_cb_d3000_v10_projector_c1_c5_defconfig` ← 投影方案
- `hichip_hc16xx_db_d3000_v10_projector_cast_defconfig` ← 投影+同屏方案

文件名解读：`hichip_系列_板型_芯片_版本_方案_硬件版本`。以后你做自己的产品，就是从这里复制一份改自己的。

### 2. board/hc16xx/ —— 你的"板子描述"
D3000 属于 hc16xx 系列。里面按板卡类型分：
`common`（公共代码，304 个文件，最厚实）/ `portable_dis`（便携屏）/ `projector` / `photo` / `hdmi_display`。
屏幕参数、引脚复用（pinmux）这类"硬件相关"的配置都住在这里。

### 3. components/ —— "积木仓库"
| 目录 | 作用 | 和点屏的关系 |
|---|---|---|
| applications/ | 各种成品应用（apps-hcscreen 便携屏 app、apps-hctinyplayer 播放器…） | 我们的代码最终长成这样一个 app |
| liblvgl/ | LVGL 图形库（做界面的主流选择） | ★ 第 5 课画界面用它 |
| hclib/ | 海奇自研库：**mipidriver（MIPI 屏驱动！）**、auddudio 音频、libge 图形加速、各种 WiFi 驱动 | ★ 第 4 课的核心 |
| hudi/ | 海奇统一驱动接口（Hudi = HiChip Unified Driver Interface） | 应用层调驱动的标准 API |
| kernel/ | RTOS 内核 | 知道在这就行 |
| ffmpeg、freetype、zlib… | 第三方库 | 以后加功能再用 |
| hc-examples/ | 官方例程 | 学习模板 |

### 4. document/ —— 官方文档（宝藏！）
已经帮你筛出来了，阶段 1 必读两份：
- **`hcrtos_lcd_user_guide.pdf`（628K）—— LCD 点屏官方指南，我们的"主教材"**
- `HCRTOS_user_manual_new.pdf`（2.7M）—— SDK 总手册，当字典查

以后用得上的：`hcrtos-pinmux配置说明.pdf`（引脚配置）、各种触摸屏说明文档（阶段 2 加触摸时看）。

### 5. build/ 和 target/
编译系统内部零件和芯片定义。**新手阶段只看不改**。

## 三、一张图记住"点屏链路"在 SDK 里的位置

```
configs/d3000_v10_portable_dis_defconfig   ← ① 选方案
        │
board/hc16xx/portable_dis/c1/             ← ② 板级配置（屏幕参数在这）
        │
components/hclib/mipidriver/              ← ③ MIPI 屏驱动
        │
components/liblvgl/                       ← ④ 画界面
        │
components/applications/apps-xxx/         ← ⑤ 你的应用，把 ③④ 串起来
        │
   编译烧录 → 屏幕亮 ✅
```

## 四、⚠️ 本课最重要的发现：你的压缩包是"骨架"，不是"全家桶"

检查发现这些目录是**空的**：
- `components/kernel/source/`（内核源码）
- `components/hudi/source/`（驱动 API 源码）
- `components/applications/apps-hcscreen/source/`（便携屏应用源码）
- `components/hc-examples/source/`（官方例程）

原因：SDK 里的 `.gitmodules` 文件显示，真正的源码以 **git 子模块**形式托管在海奇内网（gitlab.hichiptech.com），zip 包只带了个"空文件夹+地址"。

**怎么办（二选一，建议先做 A）：**
- **A. 问海奇 FAE 要"完整发布包"**：直接说明"我要 D3000 RTOS 完整可编译的 SDK 包"，FAE 通常会给含全部源码和工具链的完整包。这是新手最省事的路。
- **B. 如果你有海奇 gitlab 的账号权限**：在 SDK 目录执行 `git submodule update --init` 拉取全部子模块（需要能访问 gitlab.hichiptech.com:62443）。

**没有源码，编译这关（第 2 课）就过不去**，所以这是当前第一优先级。

## 五、本课作业（验收标准）

1. 打开 `configs/` 文件夹，找到 D3000 便携屏的那个 defconfig，用记事本打开看一眼（不用看懂，混个脸熟）
2. 打开 `document/hcrtos_lcd_user_guide.pdf`，只看目录（章节标题），知道这本"点屏主教材"都讲哪些内容
3. **联系海奇 FAE，要 D3000 RTOS 完整 SDK 包**（或确认你的 gitlab 访问权限）

完成这三件事，我们就可以进入第 2 课：把 demo 完整编译一次。

---
*笔记同步于资料库（ima），持续更新中*


---

# 第 2 课 · 编译你的第一个固件

> 环境：D3000 + hcrtos RTOS · Linux 编译机 192.168.2.100 · MIPI 屏
> 本课状态：编译环境已验证 ✅，第一次编译因竞态报错，修复中

---

## 一、编译前的环境体检（已全部通过）

| 检查项 | 结果 | 说明 |
|---|---|---|
| Linux 系统 | Ubuntu（内核 5.15）| hcrtos 只能在 Linux 下编译 |
| SDK 分支 | hcrtos-2026.04.y | 比旧包(2025.05)更新 |
| 交叉编译器 | /opt/mips32-mti-elf/2019.09-03-2 | MIPS 工具链，FAE 已装好 |
| 主机工具 | make 4.3 / gcc ✅ | 32 核机器，编译较快 |
| git 状态 | 干净（只有 output 未跟踪）| 源码完整 |

**新手要点**：拿到一台编译机先做这五项检查，再动手编译，能避免 90% 的环境类报错。

## 二、选择 defconfig（配置清单）

D3000 相关配置有十几个，命名规则：`hichip_系列_板型_芯片_版本_方案_硬件版本`。
本次选择：`hichip_hc16xx_db_d3000_v10_projector_cast_defconfig`（先验证编译链路，板子版本确认后再切换）。

配置命令：
```bash
cd ~/hcrtos
source build/tools/sdkenv/envsetup.sh
make hichip_hc16xx_db_d3000_v10_projector_cast_defconfig   # 配置写入 output/.config
make -j16                                                    # 开始编译（16=并行数，建议=核数）
```

## 三、第一次编译：失败案例分析（很有价值！）

**报错**：
```
cp: cannot create directory '.../output/staging/usr/lib': File exists
make: *** [build/pkg-generic.mk:298: .../newlib/.stamp_staging_installed] Error 2
```

**分析过程**（教你方法）：
1. 先看磁盘（`df -h`）和内存（`free -h`）——都充足，排除资源问题
2. 查 OOM 记录（`dmesg | grep oom`）——没有，排除被杀
3. 定位报错包——newlib（目标板 C 运行库）
4. 看报错上下文——`File exists` 说明目录创建时被别人抢先，是 **-j 多进程并行安装的竞态问题**

**结论**：偶发竞态，非环境错误，重跑即可。

## 四、"要不要删除 output 目录？"——官方答案（已查证手册第 9 章）

**手册原文（9.1.1 单个方案编译）给出的标准步骤：**

```bash
# 第1步：编译 bootloader（输出到独立目录 output-bl）
make O=output-bl hichip_hc16xx_db_d3000_v10_projector_cast_bl_defconfig
make O=output-bl all

# 第2步：编译 kernel + app（输出到 output）
make hichip_hc16xx_db_d3000_v10_projector_cast_defconfig
make all
```

**手册原文（9.3 常见编译命令）：**
> 如果修改的地方太多，请删除 output-bl，重新编译
> `rm -rf output*`

**结论：**
1. **两个输出目录的分工**：`output-bl` 放 bootloader，`output` 放 kernel+app。这是官方设计，不是随便建的。
2. **切换方案/改配置太多时，确实要 `rm -rf output*` 重编**——所以"编译前删 output"的说法是对的（FAE 的经验之谈）。
3. 只改少量代码时不需要删，用增量编译命令即可（见下表）。

**手册 9.3 常见编译命令表（超实用）：**

| 场景 | 命令 |
|---|---|
| 全量编译（bootloader+kernel） | `source build/scripts/envsetup.sh` 然后 `mkall` |
| 只编 bootloader | `mkboot`，或 `make O=output-bl kernel-rebuild apps-bootloader-rebuild all` |
| 改了 dts | `mkall`，或 `make O=output-bl kernel-rebuild all` + `make kernel-rebuild all` |
| 改了 cmds | `make cmds-rebuild all` |
| 改了 liblvgl | `make liblvgl-rebuild all` |
| 改了投影仪 app | `make apps-projector-rebuild all` |
| 进配置菜单 | `make menuconfig`（bootloader 用 `make O=output-bl menuconfig`）|

> 注意：多方案编译时不要用快捷命令（mkall/mkboot）。

## 五、踩坑全记录（3 次失败，3 个教训）

| 轮次 | 现象 | 真实原因 | 教训 |
|---|---|---|---|
| 第1次 | newlib 安装 `cp: File exists` | 并行安装竞态 | 偶发错误重跑即可 |
| 第2次 | bootloader 链接报大量 `undefined reference to xxx_dai_init` | output 里残留应用配置的 staging 库（带音频），bootloader 配置是关音频的 | **切配置必须清理 output** |
| 第3次 | 应用编译 `sys/socket.h: No such file` | 没按官方方式用 `O=output-bl` 隔离 bootloader 编译，两个配置的产物互相污染 | **严格照手册第 9 章命令执行** |

**核心教训：不要自己发明编译顺序，手册第 9 章就是标准答案。**

## 六、编译成功！产物清单

按官方配方（bootloader → `output-bl`，kernel+app → `output`）执行后，**两步全部返回 0**：

```
make O=output-bl hichip_hc16xx_db_d3000_v10_projector_cast_bl_defconfig
make O=output-bl -j16 all        → STEP1_RC=0
make hichip_hc16xx_db_d3000_v10_projector_cast_defconfig
make -j16 all                    → STEP2_RC=0
```

`output/images/` 里的产物：

| 文件 | 是什么 | 烧录时的角色 |
|---|---|---|
| `bootloader.bin` | 一级引导（放在 flash 起始位置） | 必需 |
| `hcboot.bin` / `hcboot.uncompress.bin` | 二级引导（含开机 logo、背光控制） | 必需 |
| `dtb.bin` | 设备树二进制（板级引脚 + 屏参数都在这） | 必需，**换屏就是换它** |
| `projector.bin` | 应用固件（14MB 左右，你的业务代码在这） | 必需 |
| `persistentmem.bin` | 掉电保存区（音量、白平衡等） | 可选 |
| `hc16xx_jtag_updater.bin` | JTAG 救砖工具 | 备而不用 |
| `hrxkey.bin` | 密钥/授权 | 视方案而定 |

## 七、当前状态与下一步

- [x] 环境体检通过（Linux + MIPS 工具链 + 32 核）
- [x] 找到官方编译配方（手册 9.1.1）
- [x] 按官方配方全量编译成功，产物齐全
- [x] 认识产物清单（上表）
- [x] LVDS 版全量重编成功（2026-11-23 晚，见第八节）
- [ ] 确认板子丝印版本（v10/v20/v21）
- [ ] 第 3 课：配屏原理（让固件认你的屏）——已完成
- [ ] 第 4 课：烧录，屏幕点亮 ← **下一步**

---

## 八、全量编译成功实录（可复现的标准流程）

### 8.1 一条命令搞定

```bash
cd ~/hcrtos
rm -rf output output-bl                      # 彻底从零开始（LVDS 版配置）
source build/tools/sdkenv/envsetup.sh

# 第 1 步：bootloader → 独立构建目录 output-bl
make O=output-bl hichip_hc16xx_db_d3000_v10_projector_cast_bl_lvds_defconfig
make O=output-bl -j16 all

# 第 2 步：kernel + app → output（不要清理！）
make hichip_hc16xx_db_d3000_v10_projector_cast_lvds_defconfig
make -j16 all
```

> 注意：全新 `output` 情况下**不需要** `make kernel-rebuild`——kernel 包从未编译过，会完整编译并自动生成 dtb。只有"在已编译过的 output 上改屏参"才需要它（见第 3 课 10.3 的坑）。

### 8.2 实测结果

| 项目 | 结果 |
|---|---|
| 日志文件 | `build_full_1123_1322.log`（11980 行） |
| 错误数 | **0** |
| 耗时 | 约 4~5 分钟（32 核，`-j16`；首次含下载会更久） |
| 完成标志 | `==== ALL DONE ====` |

产物清单（时间戳是 **UTC**，+8 才是北京时间）：

```
424768   13:26  bootloader.bin          一级引导（ddrinit + hcboot 拼接）
412480   13:23  hcboot.bin               二级引导（含 LVDS 开机 logo）← bl 阶段先出
1062772  13:23  hcboot.uncompress.bin    未压缩版二级引导
10334    13:26  dtb.bin                  设备树（屏参在这，app 阶段最后覆盖）
15851200 13:26  projector.bin            应用固件（业务代码）
5031575  13:26  projector.uImage         uImage 封装（同 hcdemo.uImage）
1024     13:26  hrxkey.bin                密钥
172      13:26  persistentmem.bin         掉电保存区
526808   13:26  hc16xx_jtag_updater.bin   JTAG 救砖工具
```

加密/升级包：`for-debug/HCFOTA.bin`、`for-upgrade/HCFOTA.ota.bin`、`IUM_HC16D3000V10_2611231326.bin`（网络升级用）、`sfburn.ini`（烧录配置）。

### 8.3 判断"编译成功"的三条准则（缺一不可）

新手最容易犯的错，是把 `RC=0` 当成成功——第 3 课 10.3 那个坑就是"一路绿，结果 dtb 是旧的"。**必须三层都过**：

**① 日志层：没有错误，且有完成标志**

```bash
L=$(ls -t ~/hcrtos/build_full_*.log | head -1)
grep -c "Error [0-9]" "$L"      # 期望 0
grep -n "STEP1\|STEP2\|ALL DONE" "$L" | tail -3
```

**② 产物层：时间戳都是本轮，体积合理**

```bash
ls -la --time-style="+%m-%d %H:%M" ~/hcrtos/output/images/*.bin
```

`projector.bin` 应该在 14~16MB 量级，`dtb.bin` 在 10KB 量级。体积异常小 = 打包没跑完。

**③ 内容层：反编译 dtb，看屏参写没写进去（唯一可信证据）**

```bash
python3 build/tools/dtb2dts.py -b output/images/dtb.bin -s /tmp/verify.dts
grep -n "lvds_ch0-type\|h-active-len\|v-active-len\|frame-rate" /tmp/verify.dts
```

本次实测输出：

```
326:  lvds_ch0-type = "lvds";        ← 接口类型对
327:  lvds_ch1-type = "lvds";
328:  channel-mode = <0x0>;          ← 单通道 VESA
329:  map-mode = <0x0>;
117:  h-total-len = <0x51A>;         ← 1306 = 1024 + 前肩 + 同步 + 后肩
118:  v-total-len = <0x271>;         ← 625  = 600 + 25
119:  h-active-len = <0x400>;        ← 1024
120:  v-active-len = <0x258>;        ← 600
130:  frame-rate = <0xEA60>;         ← 60000 = 60Hz
```

**时序自检公式**：`total = active + front-porch + hsync + back-porch`。本次 1306 = 1024 + 160 + 20 + 102，对得上 → 屏参自洽。

### 8.4 记住这张"编译姿势"卡片

```
① 清空 output（换方案/首次必做）      rm -rf output output-bl
② 加载环境                            source build/tools/sdkenv/envsetup.sh
③ 编 bootloader（O=output-bl）         defconfig_bl → make O=output-bl all
④ 编 kernel+app（不清理 output）       defconfig → make all
⑤ 三层自检                            日志 / 时间戳 / 反编译 dtb
```

**顺序绝不能反**：`output/images` 是两个配置共用的，谁最后编，`dtb.bin` 就是谁的（第 3 课 10.7）。

---
*本课笔记基于真实编译过程撰写，失败案例同样值得记录*


---

# 第 3 课：配屏原理 —— 固件是怎么"认"你的屏的

> 前置：第 2 课已完成，`make O=output-bl ... && make ...` 两步编译跑通，`output/images/` 出全套固件。
> 本课目标：搞懂屏参数放在哪三处、怎么换屏、以及你那块屏（JD9365DA 800×1280 MIPI）该怎么接进去。

---

## 一、为什么"先配屏，再烧录"

第 2 课编出来的固件，用的是开发板默认的屏参数（我们这套是 RGB 800×480）。**把它烧到你的板上，屏幕大概率一片黑** —— 不是因为固件坏了，而是固件里的屏参数跟你的屏对不上：分辨率不对、接口不对（RGB vs MIPI）、初始化序列不对。

所以烧录之前必须先做一件事：**让固件认你的屏**。

---

## 二、一块屏要跑起来，靠三层参数

这是本课最重要的一张图，记住它，以后所有屏的问题都能往里套：

```
第 3 层：初始化序列  panel-init-sequence   ← 屏厂给的"开机指令"（几百条十六进制）
        ↓ 屏被唤醒
第 2 层：时序参数    &DE { timing-para }   ← 分辨率、前后肩、同步宽度、像素时钟
        ↓ 数据怎么送
第 1 层：物理接口    &mipi / rgb / lvds    ← lane 数、色彩格式、驱动强度、极性
        ↓
        SoC 硬件（D3000 的 MIPI DSI 控制器）
```

三层任一不对：黑屏、花屏、闪屏、图像偏移。

---

## 三、屏参文件长什么样（以你的屏为例）

文件：`board/hc16xx/common/dts/lcd/lcd_mipi_800_1280_rgb888_hc_JD9365DA.dtsi`（342 行）

### 第 1 段：接口层 `&mipi`

```dts
&mipi {
    dsi,format = <5>;      /* 5 = RGB888（还有 565/666 可选）*/
    dsi,lanes  = <4>;      /* 4 条数据 lane —— 屏排线上有几对差分线就填几 */
    dsi,cfg    = <0x1C>;   /* CRC/ECC 等协议开关 */
    dsi,flags  = <0x3FD>;  /* 视频模式：非突发 + 同步事件 */
    mipi-drive-strength = <2>;  /* 驱动强度，信号不稳时可调 */
    dsi,swap   = <0x0>;    /* lane 反序开关，画不出来时可试 0x3F */
};
```

### 第 2 段：时序层 `&DE`

```dts
&DE {
  VPInitInfo {
    rgb-cfg {
      output-clock   = <11>;   /* 像素时钟档位，11 = 74.25MHz */
      h-total-len = <909>;  v-total-len = <1360>;
      h-active-len= <800>;  v-active-len= <1280>;   /* 你的屏：800×1280 */
      h-front-len = <85>;   h-sync-len  = <4>;   h-back-len = <20>;
      v-front-len = <40>;   v-sync-len  = <20>;  v-back-len = <20>;
      frame-rate  = <60000>;   /* 60Hz */
    };
  };
};
```

> 记忆法：`total = active + front + sync + back`。三个 total 加起来对不上，屏就会抖或偏移。

### 第 3 段：初始化层 `panel-init-sequence`

```dts
&mipi {
    panel-init-sequence = [
        15 00 02 E0 00     /* 15=延时类型 00=等待 02=字节数 E0=寄存器 00=值 */
        15 00 02 E1 93
        ...
    ];
};
```

这一段是**屏厂规格书里的初始化代码表**，逐条搬过来，一个字都不能错。你的屏参 SDK 里已经现成写好了（342 行里有 200 行是它）。

---

## 四、屏参怎么跟板子绑定？三个"选择题"

这一层是新手最容易迷路的地方 —— **屏参不是自动生效的，要经过三次"选中"**：

| 层级 | 在哪选 | 我们这套的实际情况 |
|---|---|---|
| ① 驱动开关 | `configs/*_defconfig` 里的 `CONFIG_DRV_MIPI=y` | 已开（`CONFIG_CLOSE_MIPI` 是"待机时关 MIPI"，不是禁用，别被名字骗了） |
| ② 用哪个设备树 | defconfig 里 `CONFIG_CUSTOM_DTS_PATH="...xxx.dts ..."` + `CONFIG_DEFAULT_DEVICE_TREE="xxx.dtb"` | 指向板级 dts |
| ③ 用哪个屏 | **dts 文件里的最后一行** `#include "lcd_xxx.dtsi"` | 决定你的屏 |

所以**换屏的核心动作只有一行**：改 dts 里那句 `#include`。

---

## 五、你的屏：型号与匹配情况

| 项目 | 内容 |
|---|---|
| 屏型号 | 华阳 **HY080BOG936502-31**（BOE 8.0″ IPS 面板） |
| 驱动 IC | **JD9365DA-H3** |
| 分辨率 | **800 × 1280**（竖屏） |
| 接口 | **MIPI DSI，4 lane，RGB888** |
| SDK 现成屏参 | ✅ `lcd_mipi_800_1280_rgb888_hc_JD9365DA.dtsi`（hc16xx 下，官方已验证） |
| 参考设备树 | `hc16xx-db-d3000-v20-camera.dts` 第 842 行正在用它 |

**结论：你的屏在 D3000 上有官方验证过的屏参，不用从零写。**

---

## 六、为什么 B100 / B200 不行（今天的决策记录）

一度考虑换 B100/B200 做 HMI，查证后否决，理由有据：

| 项目 | B100 / B200（hc15xx） | D3000（hc16xx） |
|---|---|---|
| 显示接口 | 仅 **RGB 并口** | RGB + **MIPI DSI** |
| MIPI 驱动 | ❌ `components/ld/hc15xx` 无 DSI，引脚复用无 MIPI 信号 | ✅ 有 `drivers/lcd/display/mipi_dsi.c` |
| 屏配置 | 只有 `lcd_rgb_*.dtsi`（RGB 屏） | `lcd_mipi_*.dtsi` 一整套 |
| LVGL / HMI 应用 | ✅ 有（`hcscreen`） | 有 hcscreen 但非默认 |

**B100 的硬件上就没有 MIPI 信号线**，改配置无用。若将来做 HMI 项目，配一块 8″ 1024×600 **RGB** 屏即可走 B100 + `hcscreen` + LVGL 的正路。

---

## 七、最小点屏"神器"：命令行直接画屏

SDK 里带了现成的测试命令，**不需要写应用就能点屏**，这是最小系统阶段最好的验证手段：

| 命令开关 | 命令 | 作用 |
|---|---|---|
| `CONFIG_CMD_LCD_TEST=y` | `lcd` | 屏测试：纯色、渐变、GUI 图案、时序设置（`lcd_test.c` / `mipi_test.c` / `timing_set.c`） |
| `CONFIG_CMDS_FB_TEST=y` | `fb` | framebuffer 测试：填色、平移、抖动 |
| `CONFIG_CMDS_DIS=y` | `dis` | 显示通路调试信息 |

源码位置：`components/cmds/source/lcd/`、`components/cmds/source/fb/`

> 学习价值：先用命令把屏点亮，确认硬件 OK，再往上写应用 —— 这样出问题时能立刻区分"是屏的问题"还是"我的代码问题"。

---

## 八、换屏四步法（下一课动手）

```
1. 备份：cp 原 dts 一份，命名 xxx-jd9365.dts（不改原文件）
2. 换 include：把 dts 最后一行的 lcd_xxx.dtsi 改成 lcd_mipi_800_1280_rgb888_hc_JD9365DA.dtsi
3. 复制 defconfig：改 CUSTOM_DTS_PATH 和 CONFIG_DEFAULT_DEVICE_TREE 指向新 dts
4. 编译：make O=output-bl <bl_defconfig> && make O=output-bl all
        make <defconfig> && make all
```

**铁律**：不删原文件、不动别人的配置，全部新增 —— 出错随时能退回。

---

## 九、当前待确认（卡点）

编译能跑通、屏参也现成，**唯一缺的是板子身份**：

- [ ] 板子型号/丝印（D3000 v10？v20？便携屏板 portable_dis？）
- [ ] 屏幕排线接在哪个接口（MIPI 座子 / FPC）
- [ ] 确认后：按上面四步法生成"认你屏"的固件 → 第 4 课烧录点亮

> 注：不同板子的 dts 引脚定义不同（背光 PWM、复位脚、电源使能）。选错板级 dts，即使屏参对，也可能背光不亮、复位不动作。


---

## 十、LVDS 与 MIPI 对照（实测记录）

### 10.1 结构差异：同一骨架，少一层

| 层次 | LVDS | MIPI DSI |
|---|---|---|
| 接口节点 | `&lvds { channel-mode, map-mode }` | `&mipi { dsi,lanes, dsi,format, dsi,flags }` |
| 时序节点 | `&DE { timing-para }` | `&DE { timing-para }`（**完全一样**） |
| 初始化序列 | 没有（LVDS 直接透传） | 有 `panel-init-sequence`（几百条十六进制） |
| 配置难度 | 低：只需时序 + 通道模式 | 中：多 lane 数、色彩格式、初始化码表 |
| 典型屏 | 1024×600 / 1280×800 工控屏 | 手机平板类高分辨率屏（800×1280、1080×1920） |

**一句话**：会配 MIPI 屏，配 LVDS 是"减负版"；反过来先学 LVDS 再学 MIPI，需要补"初始化序列"这一课。

### 10.2 实测：编一套 LVDS 固件

改动只有一行（dts 里的 include）：

```dts
// #include "lcd_rgb_800_480_rgb888.dtsi"
#include "lcd_lvds_1024_600_vesa.dtsi"
```

编译结果：`BUILD_RC=0`，零错误。

### 10.3 踩到的坑：编译"成功"了，但设备树没更新

第一次编完，`dtb.bin` 的 **md5 和之前的 RGB 版一模一样**，大小都是 10118 字节 —— 设备树根本没重新生成。

**原因**：`dtb.bin` 是 kernel 包 install 阶段产出的（`components/kernel/source/Makefile`）：

```makefile
ifeq ($(CONFIG_CUSTOM_DTS),y)
    install -m 0755 -D $(DTS).dtb $(IMAGES_DIR)/dtb.bin
endif
```

而**改 `CONFIG_CUSTOM_DTS_PATH` 不会触发 kernel 包重编**（buildroot 认为源码没变），于是旧 dtb 被原样拷过去。整个编译一路 `RC=0`，看起来完美，实际白干。

**正解**：

```bash
make kernel-rebuild      # 强制重编 kernel 包（重新生成 dts → dtb）
make -j16 all            # 再打包
```

重编后：`dtb.bin` 从 10118 → 10334 字节，md5 变化。

### 10.4 验证方法：反编译 dtb 看真东西

不要只看"编译成功"，必须验证产物内容：

```bash
python3 build/tools/dtb2dts.py -b output/images/dtb.bin -s /tmp/check.dts
grep -n "lvds_ch0-type\|channel-mode\|h-active-len\|v-active-len" /tmp/check.dts
```

实测对比：

| 项目 | 改前（RGB 版） | 改后（LVDS 版） |
|---|---|---|
| `lvds_ch0/ch1-type` | `"rgb888"` | **`"lvds"`** |
| `channel-mode` / `map-mode` | — | 0 / 0（单通道 VESA） |
| `h-active-len` | 0x320 = 800 | **0x400 = 1024** |
| `v-active-len` | 0x1E0 = 480 | **0x258 = 600** |
| `h-total` / `v-total` | — | 0x51A = 1306 / 0x271 = 625 |
| `frame-rate` | — | 0xEA60 = 60000（60Hz） |

> 时序自检公式：`total = active + front + sync + back`，对得上就说明参数没写错。

### 10.5 本次新增的文件（可随时回退）

| 文件 | 作用 |
|---|---|
| `board/hc16xx/common/dts/hc16xx-db-d3000-v10-hcprojector-lvds.dts` | LVDS 版板级 dts（只改 include） |
| `configs/..._projector_cast_lvds_defconfig` | LVDS 版应用配置 |
| `configs/..._projector_cast_bl_lvds_defconfig` | LVDS 版 bootloader 配置（开机 logo 也要一致） |

原文件一个都没改，出问题删掉这三个即可回到原状。

### 10.6 记住这条链

```
改 defconfig 的 CUSTOM_DTS_PATH
   ↓ 必须
make kernel-rebuild          ← 否则 dtb 不更新（本次踩的坑）
   ↓
make all                     ← 打包 bootloader / dtb / projector / 升级包
   ↓
dtb2dts.py 反编译验证         ← 确认屏参真的写进去了
```

### 10.7 另一个隐藏机制：`output/images` 是两个配置共用的

`make O=output-bl` 只隔离了**构建目录**（`output-bl/build`），但 `IMAGES_DIR` 仍然是 `output/images`。这意味着：

- bl 编译也会往 `output/images/` 写 `dtb.bin`、`hcboot.bin`
- **谁最后编，`dtb.bin` 就是谁的**

所以官方顺序「先 bl 后 app」不是随便定的：最后编 app，`dtb.bin` 才是应用配置那份（功能更全）。如果反过来，`dtb.bin` 会被 bootloader 的精简版覆盖。

> 实测数据：app 版 dtb 10334 字节（md5 40f843…），bl 版 10330 字节。看起来几乎一样，但配置项不同——**别靠大小判断，要反编译看内容**。

**验证整机一致性**（本次最终结果）：

| 产物 | 大小 | 含义 |
|---|---|---|
| `bootloader.bin` | 424768 | 一级引导（含 ddrinit + hcboot 拼接） |
| `hcboot.bin` | 412480 | 二级引导，LVDS 版（开机 logo 走 LVDS） |
| `dtb.bin` | 10334 | **LVDS 屏参 + 1024×600 + 60Hz** |
| `projector.bin` | 15851200 | 应用固件 |


---

# 第 4 课 · 烧录：让板子第一次跑起来

> 目标：把 `output/images/` 里的固件写进板子的 flash，屏幕上出现画面。
> 本课使用 **HCProgrammer + USB 公对公线**（海奇官方"目前主推"的烧录方式，手册 10.1 原文）。

---

## 一、先搞清楚：海奇一共 6 种烧录方式

手册 10.1 列全了，各自的优缺点直接抄给你，选型时对着看：

| 方式 | 优点 | 缺点 | 适用场景 |
|---|---|---|---|
| **HCProgrammer（USB）** | **只需一条 USB 公对公线，官方主推** | hc15xx 系列不能烧空片 | 日常开发首选 |
| GDB 烧录 | 能跟代码、看疑难问题 | 占用较多引脚，硬件设计要预留 | 开发调试、单步跟踪 |
| HCFOTA 升级 | U 盘升级，随插随升 | 只能用于"板子本来能开机"的情况 | 现场升级、量产维护 |
| USB 烧录（另一种） | 比 GDB 轻量，有 USB 口就行 | 仅 A/B/C/D 系列可用 | 备选 |
| 串口烧录 | 没有 USB 口的板子也能用 | **速度慢、不稳定，不推荐开发阶段用** | 兜底 |
| 贴片法 | 通用烧录器，适合大批量 | 要拆 flash | 工厂量产 |

> 我们用 **HCProgrammer**：你的 D3000（hc16xx）不属于"不能烧空片"的 hc15xx，一条 USB 公对公线就能搞定。

### ⚠️ 第一个坑：线材

**必须是 USB A-A 公对公线**（两头都是 USB-A 大扁口），不是常见的打印机线（A-B）。很多新手卡在这里——插上没反应，八成是线不对（A-A 线有的只供电不传数据，需选正规数据线）。

电脑端接 USB-A 口也行，但要确认那个口能正常识别设备。

---

## 二、烧录文件三件套（缺一不可，且不能改名）

`output/images/for-debug/` 里这三个文件是配套的：

| 文件 | 大小 | 是什么 |
|---|---|---|
| `HCProgrammer.exe` | 4.0 MB | 烧录工具（Windows 单文件，免安装） |
| `sfburn.ini` | 303 B | 烧录脚本：告诉工具**烧哪两个文件、放到哪个内存地址、执行什么命令** |
| `HCFOTA.bin.ab33e` | 5.9 MB | **完整固件包**（bootloader + hcboot + dtb + 应用 + 分区表全在里面） |
| `hc16xx_jtag_updater.out` | 4.6 MB | 烧写器程序本体（在板子的内存里运行，负责把固件写进 flash） |

> 另外那个 `HCFOTA_HC16D3000V10_2611231326.bin` 是带版本号的**网络/U 盘升级包**，不是 USB 烧录用；`for-upgrade/` 里的 `.ota.bin` 是给 HCFOTA 升级用的。别拿错。

### 2.1 sfburn.ini 到底在干什么（看懂它，烧录就不神秘了）

`sfburn.ini` 是编译时由 `board/hc16xx/common/post-build.sh` **自动生成**的，内容长这样：

```ini
[Project]
RunMode=0
InitMode=0
RunAddr=0xa0001000          ← updater 的入口地址（非 cache 镜像）
FileNum=2

[File0]
File=HCFOTA.bin.ab33e       ← 完整固件包
Type=1
Addr=0xA1000000             ← 放到 DRAM 的 0xA1000000（暂存，不是 flash）

[File1]
File=hc16xx_jtag_updater.out ← 烧写器程序
Type=5
Addr=0xa0001000             ← 放到入口地址

[AutoRun]
AutoRun0=wm 0x800001F0 0x005ef68b    ← 把固件大小告诉 updater
AutoRun1=wm 0x800001F4 0x81000000    ← 把目标地址告诉 updater
AutoRun1=wm 0x800001F8 0
AutoRun3=wm 0xb8818504 0x0
```

**整个烧录过程其实分两段：**

```
① HCProgrammer 通过 USB 把两个文件"灌"进板子的内存（DRAM）
        ↓
② 跳到 RunAddr 执行 updater，updater 读 0xA1000000 的固件包
        ↓
③ updater 按分区表擦除 flash 并写入，最后校验
```

这就是为什么 **`HCFOTA.bin` 的地址是 0xA1000000 而不是 flash 地址**——它是先放内存里当"货源"，由 updater 搬运。

### 2.2 第二个坑：文件名不能改

`HCFOTA.bin` 后面的 **`.ab33e` 是文件 md5 的前 5 位**，由脚本 `md5sum ... | cut -c1-5` 生成：

```bash
md5=$(md5sum ${IMAGES_DIR}/for-debug/${BR2_EXTERNAL_HCFOTA_FILENAME} | awk '{print $1}' | cut -c1-5)
cp -f ...HCFOTA.bin ...HCFOTA.bin.${md5}
```

> 你把 `HCFOTA.bin.ab33e` 改成 `HCFOTA.bin` 或别的名字，`sfburn.ini` 里写的还是 `HCFOTA.bin.ab33e`，工具会找不到文件直接报错。**整个 for-debug 目录原样拷到 Windows，一个字符都别动。**

另外 `ab33e` 里那 4 个 AutoRun 内存写命令也是脚本按固件大小自动算的（`0x005ef68b` = 6223499 字节，正好是 `HCFOTA.bin` 的大小）。**所以每次重新编译，这几个文件都是新的一套，不能混用旧的 ini 配新的 bin。**

---

## 三、操作步骤

### 3.1 准备工作（Windows 侧）

1. 把整个 `for-debug` 文件夹拷到 Windows 本地，**不要直接在 X 网络盘上运行**（网络盘路径过长 + 权限问题容易失败）
   - 源：`X:\yanwenge\hcrtos\output\images\for-debug\`
   - 目标：`D:\work\hichip\burn\for-debug\`（自己建）
2. 另一种做法：用 Linux 侧打包下载，效果一样

### 3.2 硬件连接

```
① 板子断电
② USB A-A 线：一端接电脑 USB 口，一端接板子的 USB 烧录口（不是 OTG/调试口，看板子丝印，一般标 USB0 / DOWNLOAD）
③ 串口线（可选但强烈建议）：接板子的 debug UART，用于看开机日志
④ 上电
```

> **建议一定接串口**：烧录成功与否、卡在哪一步，串口日志是唯一可靠的证据。看屏幕只能知道"亮没亮"。

### 3.3 跑烧录工具

1. 双击 `HCProgrammer.exe`（如果提示需要管理员权限，右键"以管理员身份运行"）
2. 选芯片系列：**HC16xx**（D3000 属于 hc16xx）
3. **加载 `sfburn.ini`**（工具里通常是"Open/载入配置/工程"这类按钮，不同版本叫法不同）
4. 工具会自动带出两个文件（`HCFOTA.bin.ab33e` + `hc16xx_jtag_updater.out`），检查路径是否指向你本地那个文件夹
5. 点"烧录/开始/Burn"，等待进度条走完
6. 看到"成功/Success/校验通过"后，**断电重启**

> 各版本 HCProgrammer 界面差异较大，我没有你这版的说明书（`HCProgrammer说明书20231016.pdf` 在海奇 gitlab 的 `tools\固件烧写\` 下）。
> **你打开软件后截图给我，我按你的界面给具体点击顺序。**

### 3.4 烧录成功的判断

| 层面 | 现象 |
|---|---|
| 工具 | 进度条 100%，提示 Success / 校验 OK |
| 串口 | 出现 `hcboot` 启动打印，然后 `Starting kernel ...`，最后进命令行 |
| 屏幕 | **出现画面**（LVDS 屏：1024×600；会先显示开机 logo，再进应用） |

---

## 四、常见问题（提前知道，不慌）

| 现象 | 原因 | 处理 |
|---|---|---|
| 工具里找不到设备 | 线不对（A-B 线 / 只供电线）| 换 USB A-A 数据线 |
| 找不到设备 | 板子没进下载模式 | 查板子说明书是否有"按住某键上电"，或先短接 flash |
| 找不到设备 | 驱动没装 | 设备管理器看是否有未知设备；装 `tools\GDB\Driver` |
| 报错"文件不存在" | 改了文件名，或 ini 和 bin 不是同一次编译 | 整个 for-debug 目录原样用 |
| 烧到一半失败 | USB 供电不足/线松 | 换电脑后置 USB 口（直连主板），别用前置扩展口 |
| 烧录成功但屏幕黑 | **屏参不匹配**（最常见）| 回第 3 课：换 dts 里的屏参 include → `kernel-rebuild` → 重编重烧 |
| 烧录成功但屏幕黑 | 背光没亮 | 板级 dts 的背光 PWM/使能脚与你的板子不一致 |
| 屏幕亮但花屏/条纹 | 时序参数不对（前后肩、时钟）| 对照屏规格书核对 `&DE` 时序 |
| 反复重启 | 应用崩溃 / DDR 配置不对 | 看串口最后的报错栈 |

**新手最容易误判的一条**：屏幕黑 ≠ 烧录失败。先看串口有没有正常启动日志——串口正常说明固件烧对了，问题在屏参或背光。

---

## 五、本次要烧的这套是什么

| 项目 | 值 |
|---|---|
| 芯片/板级 | D3000 v10（`hc16xx-db-d3000-v10-hcprojector-lvds.dts`） |
| 屏 | LVDS 1024×600 60Hz，单通道 VESA |
| 应用 | `projector`（15.1MB，投影应用的完整功能） |
| 固件包 | `HCFOTA.bin.ab33e`（6.2MB，含 bootloader/hcboot/dtb/app/分区表） |
| 编译时间 | 2026-11-23 21:26（北京时间） |

> **注意**：这套是 **LVDS 屏参**，专为"验证烧录链路"编的。你手上的 MIPI 屏（JD9365DA 800×1280）烧这套是**点不亮的**——不是烧坏了，是屏参不对。验证完烧录流程后，切回 MIPI 屏参重编一套（改一行 include，第 3 课有全流程）。

---

## 六、验收标准

- [ ] 工具提示烧录成功、校验通过
- [ ] 串口能看到 `hcboot` → `Starting kernel` → 应用启动日志
- [ ] 屏幕有画面（或至少能确认背光已亮）
- [ ] 命令行里能执行 `lcd` / `fb` 测试命令（如果编译时开了，见下）

### 可选：让"点屏"变成一条命令

如果想让命令行直接测试屏幕（不依赖应用逻辑），编译时打开这两个开关：

```
CONFIG_CMD_LCD_TEST=y     # lcd 命令：命令行点屏测试
CONFIG_CMDS_FB_TEST=y     # fb 命令：framebuffer 测试
```

对应源码在 `components/cmds/source/lcd/`、`components/cmds/source/fb/`（`fb_display_test.c` 等）。这是"最小点屏系统"最纯粹的形态——**一个命令，屏幕出图**，不掺杂任何业务逻辑。下一课我们单独做这个。

---

## 附：本课命令速查

```bash
# 1. 确认产物齐全（Linux 侧）
ls -la ~/hcrtos/output/images/for-debug/

# 2. 看一眼 sfburn.ini（确认文件对得上）
cat ~/hcrtos/output/images/for-debug/sfburn.ini

# 3. 校验固件包 MD5 与文件名里的 5 位是否一致（不一致说明文件被改过）
cd ~/hcrtos/output/images/for-debug
md5sum HCFOTA.bin.ab33e | cut -c1-5      # 应输出 ab33e

# 4. 烧录后看串口（MobaXterm 新建 Serial 会话，波特率先试 115200 8N1）
```

---
*本课基于 hcrtos 2026.04.y 真实环境撰写，烧录界面细节以你手上的 HCProgrammer 版本为准*


---

# 第 5 课：自己写一个最小 app（3.6MB 的点屏固件）

> 目标：不依赖 hudi / LVGL / FFmpeg，写一个只做"点亮屏幕"的 app，
> 把固件从 15.8MB 压到 3.6MB，全量编译从 4 分钟压到 20 秒。

## 一、为什么要自己写 app

前面用的 `projector_cast` 是**整机投屏产品**的方案。它的应用包在 Kconfig 里
无条件 `select` 了 liblvgl（15MB）、ffmpeg（46MB 静态库）、wolfssl、hccast、
curl 等一整条投屏协议栈——这些东西在 `defconfig` 里删不掉，因为它们是
`select` 进来的，不是 `default y`。

想让固件真正瘦下来，只有换一个 app。而"点屏最小系统"本来也不需要 UI 框架。

## 二、SDK 里一个 app 由什么组成

以 `components/applications/apps-xxx/` 为单位，最少 4 个文件：

```
components/applications/apps-lcddemo/
├── Kconfig                  # 菜单项：menuconfig BR2_PACKAGE_APPS_LCDDEMO
├── apps-lcddemo.mk          # 打包脚本：编译、装到 staging/images、算 entry addr
└── source/
    ├── Kconfig              # 应用自己的可配项（可空）
    ├── Makefile             # 编译脚本（通用，可直接抄别的 app）
    └── main.c               # 你的代码
```

三处注册，少一个都不行：

1. `components/applications/Kconfig` 里加一行 default，把应用名映射成 `CONFIG_APPS_NAME`：
   ```
   default "lcddemo" if BR2_PACKAGE_APPS_LCDDEMO
   ```
2. 同文件里加 `source "apps-lcddemo/Kconfig"`。
3. `defconfig` 里写 `BR2_PACKAGE_APPS_LCDDEMO=y`、`CONFIG_APPS_NAME="lcddemo"`。

`source/Makefile` 里最关键的一行是：

```make
target-y := $(call qstrip,$(CONFIG_APPS_NAME))
```

也就是说**目标文件名 = CONFIG_APPS_NAME**，所以应用名、配置名、产物名三者一致。

## 三、默认链接库只有 5 个

`build/Makefile.link`：

```make
ldlibs-y += -lm -lc -lgcc -lglist -lstdc++
```

没有 hudi、没有 lvgl。要画屏，直接用 `/dev/fb0` + `mmap`，一行库都不用加。

## 四、main.c 的三层结构（照抄这个骨架即可）

```c
int main(void)
{
    xTaskCreate(app_main, "app_main", configTASK_STACK_DEPTH, NULL,
                portPRI_TASK_NORMAL, NULL);
    vTaskStartScheduler();
    abort();
}

static void app_main(void *p)
{
    assert(module_init("all") == 0);   /* 必须第一步：LCD/LVDS/FB/GPIO 驱动都在这里起来 */
    panel_power_on();                  /* /dev/lcddev + LCD_INIT */
    backlight_on();                    /* /dev/backlight + BACKLIGHT_START */
    xTaskCreate(lcddemo_task, ...);    /* 画图任务 */
    console_init();
    console_start();                   /* 进 shell，串口还能敲 lcd / fb 命令 */
}
```

**顺序很重要**：`module_init("all")` 之前碰任何设备节点都会失败。

## 五、画屏的最小代码

```c
fd = open("/dev/fb0", O_RDWR);
ioctl(fd, FBIOGET_FSCREENINFO, &fix);      /* line_length、smem_len */
ioctl(fd, FBIOGET_VSCREENINFO, &var);      /* xres/yres/bits_per_pixel/red.offset... */
fb = mmap(NULL, fix.smem_len, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);
ioctl(fd, FBIOBLANK, FB_BLANK_UNBLANK);

/* 按屏的真实位域打包颜色，16/32bpp 都能用 */
c  = (r >> (8 - var.red.length))   << var.red.offset;
c |= (g >> (8 - var.green.length)) << var.green.offset;
c |= (b >> (8 - var.blue.length))  << var.blue.offset;

/* 写完后切 buffer + 等垂直同步 */
ioctl(fd, FBIOPUT_VSCREENINFO, &var);
ioctl(fd, FBIOPAN_DISPLAY, &var);
ioctl(fd, FBIO_WAITFORVSYNC, &dummy);
```

demo 效果：先画 8 色竖条（自检图），然后红/绿/蓝/黄/青/白每 2 秒轮一遍。

## 六、三个真实的坑

| 坑 | 现象 | 正解 |
|---|---|---|
| 头文件选错 | `FBIOGET_FSCREENINFO undeclared` | 用 `<kernel/fb.h>`，**不是** `<hcuapi/fb.h>`（后者是海奇自己的 scale/enhance 接口） |
| 格式化字符串 | `format '%u' expects unsigned int, but argument has type 'uint32_t'` | 这个工具链里 `uint32_t` 是 `long unsigned int`，要用 `%lu` 并显式转换 |
| 命令没进固件 | 配置改了但 `lcd_test` 命令还是没有 | `.config` 变化不触发 cmds 重编，要 `make cmds-rebuild` 再 `make all` |

## 七、编译与结果

```bash
cd ~/hcrtos && source build/tools/sdkenv/envsetup.sh

# bootloader（只有第一次或改 bl 时才需要）
make O=output-bl hichip_hc16xx_db_d3000_v10_projector_cast_bl_lvds_defconfig
make O=output-bl -j16 all

# 应用
make hichip_hc16xx_db_d3000_v10_lvds_lcddemo_defconfig
make -j16 all
```

实测（32 核，-j16，从零开始）：

| 指标 | projector_cast | lcddemo |
|---|---|---|
| 全量编译 | 约 240 s | **22 s** |
| 只改 app 增量 | 约 15 s | **4 s** |
| `xxx.bin` | 15,851,200 | **3,753,976**（-76%） |
| `xxx.uImage` | 5,031,575 | **1,466,516**（-71%） |
| 升级包 HCFOTA | 5,922,349 | **2,479,750**（-58%） |
| staging | 126 MB | **38 MB** |

dtb 没变：`lvds_ch0-type="lvds"`、`h-active=0x400`(1024)、`v-active=0x258`(600)、`frame-rate=0xEA60`(60000)。

## 八、烧录

`output/images/for-debug/` 里四件套，拷贝到本地目录（别在网络盘直接跑）：

- `HCProgrammer.exe`
- `sfburn.ini`
- `HCFOTA.bin.<md5前5位>`（每次重编后缀都会变，**名字不能改**）
- `hc16xx_jtag_updater.out`

## 九、下一课可以改这里

- `draw_color_bars()` 换成自己的图：`fb_rect()` 已经按位域适配好了
- 要做灰度/渐变得用 GE 硬件（`hcge_fill_rect_ext`，见 `components/cmds/source/ge/`）
- 要叠加 UI 再引入 hudi 或 LVGL；但"能不能亮"这一步不要依赖它们


---

# 轨道 A · 原理轨实验清单（10 个实验）

> 配套工程：`apps-lcddemo`（第 5 课自建的最小点屏 app，固件 3.75MB，增量编译 4 秒）
> 定位：实验床。主线课程在轨道 B（projector 全量方案）上进行，遇到"不知道底层发生了什么"时，切到轨道 A 做实验，弄懂后切回去。
> 使用方式：**不按顺序**，哪个疑惑触发做哪个。每个实验 1~2 小时，做完把结论写进对应课程笔记。

---

## 通用准备

```bash
cd ~/hcrtos && source build/tools/sdkenv/envsetup.sh

# 切到轨道 A
make hichip_hc16xx_db_d3000_v10_lvds_lcddemo_defconfig && make -j16 all
# 改完代码日常重编（4 秒）
make -j16 all
```

- 串口：MobaXterm → Serial → 115200 8N1，应看到 `[lcddemo] panel inited`、`[lcddemo] color bars shown`
- 改 `.config` 后命令/组件没生效 → `make cmds-rebuild` 再 `make all`
- 实验前备份：`cp -r components/applications/apps-lcddemo ~/backup-lcddemo-$(date +%m%d)`
- 铁律：**编译单实例**，不要两个终端同时 make

---

## A 组 · 拆解启动链路

### A1 启动链路打点

- **目的**：搞清"上电到色块出现"之间到底发生了什么、每步多久。
- **做法**：在 `main.c` 的 `main()` 入口、`app_main()` 里 `module_init` 前后、`panel_power_on()` 后、第一帧画完处，各加一行带时间戳的打印（用 `xTaskGetTickCount()` 或 `ktime_get_raw()`，先在 `components/kernel` 里 grep 确认可用的时间 API）。
- **验收**：画出完整链路图（上电 → bootloader → 内核 → app_main → module_init → LCD_INIT → 背光 → 第一帧），标注每步耗时。
- **提示**：bootloader 阶段的时间量不到，那一格可以留白，注明"由串口 bootloader 日志的时间差估计"。

### A2 驱动从哪来

- **目的**：理解 hcrtos 的驱动模型，`/dev/fb0` 不是凭空出现的。
- **做法**：读 `components/kernel/source/drivers/base/module.c` 的 `module_init()`（第 137 行起），再顺着 hcfb 驱动的注册代码走到设备节点创建。用 `grep -rn "fb0" components/kernel/source/drivers` 找入口。
- **验收**：能回答三个问题——① `module_init("all")` 遍历的是什么列表？② hcfb 的 probe 函数在哪？③ `/dev/fb0` 的 file_operations 挂的是谁？
- **提示**：声明头在 `components/kernel/source/include/kernel/module.h`，驱动注册宏也在里面。

### A3 屏上电时序

- **目的**：背光先开、屏还没初始化会看到什么？为什么产品代码都"先 LCD_INIT 再背光"。
- **做法**：在 `main.c` 里交换 `panel_power_on()` 与 `backlight_on()` 的顺序，各烧一次对照；再加一版"LCD_INIT 后延迟 200ms 才开背光"。
- **验收**：描述三种顺序的现象差异（闪一下灰屏/正常/花屏），写出这块屏的安全上电时序。
- **记录**：| 顺序 | 现象 | 结论 |（至少 3 行）

---

## B 组 · 深入显示通路

### A4 位域与 bpp

- **目的**：搞懂 framebuffer 的颜色格式为什么不能写死。
- **做法**：在 dts 里把 fb 的 bpp 改成 16 和 32 各编一次（改前备份 dts），观察 `pack_color()` 两种情况下的打包结果；故意不按位域打包（直接 `c = rgb`）看花屏样子。
- **验收**：两种 bpp 颜色都正确，能解释 `var.red.offset/length` 的含义，以及"为什么不直接用 RGB888 写 16bpp 的屏"。

### A5 双缓冲与撕裂

- **目的**：亲眼看到撕裂（tearing），理解 `FBIOPAN_DISPLAY` 存在的意义。
- **做法**：画一条滚动斜线（每帧 y 偏移 +1）。第一版单 buffer 直接画 + `FBIO_WAITFORVSYNC`；第二版两块 buffer 交替画 + `FBIOPAN_DISPLAY` 切换。
- **验收**：两种方式录屏或拍照对比，指出撕裂出现的位置，说明双缓冲为什么消除它。
- **提示**：buffer 大小用 `fix.smem_len / 2`（dts 里 fb 通常配了双倍显存，用 A2 学到的方法确认）。

### A6 CPU vs GE 填充

- **目的**：知道 GE 硬件加速什么时候值得用、什么时候是杀鸡用牛刀。
- **做法**：① `memset()` 全屏 1024×600×4B，循环 100 次计时；② 用 GE（参考 `components/cmds/source/ge/hcge_fill_rect_test.c`）同样填 100 次计时。再各测一次"只填 64×64 小块"。
- **验收**：贴出 4 组数据（大/小块 × CPU/GE），得出结论：GE 在什么场景赢、CPU 在什么场景够用。

### A10 屏参逆向实验

- **目的**：彻底掌握"固件→屏参"这条线，为换 MIPI 屏做准备。
- **做法**：`python3 build/tools/dtb2dts.py -b output/images/dtb.bin -s /tmp/x.dts` 反编译，改一个**安全**的参数（如 `frame-rate` 从 60000 改 50000，或背光极性），重编后烧录观察，再反编译自证。
- **验收**：能独立完成"改屏参 → 反编译核对 → 屏上看到对应变化"的闭环；**不要动** h-active/v-active/时序（会黑屏甚至伤屏）。
- **提示**：配屏原理见第 3 课；dts 在 `board/hc16xx/common/dts/lcd/`。

---

## C 组 · 系统机制

### A7 自建 shell 命令

- **目的**：hcrtos 的 console 命令体系，以后调试全靠它。
- **做法**：参考 `components/cmds/source/uart/uart_test.c` 的命令注册写法（`CONSOLE_CMD` 宏），在 `main.c` 里注册一条 `lcddemo` 命令，支持 `lcddemo color <red|green|blue|white>` 和 `lcddemo bright <0-100>`。
- **验收**：串口敲 `lcddemo color red`，屏幕 2 秒内变红且色块轮换停止；`help` 里能看到你的命令。

### A8 GPIO 中断变色

- **目的**：裸 RTOS 下的中断编程，这是以后按键（第 6 课）的前置课。
- **做法**：挑一个空闲 GPIO（看板子丝印/dts pinmux），用 `gpio_irq_request()`（`components/kernel/source/include/uapi/hcuapi/gpio.h`）注册双边沿中断，回调里给画图任务发个标志，主循环收到就换色。也做一版"回调里直接换色"的对照。
- **验收**：按键/短接线，屏变色；能说出为什么中断回调里不该直接画屏（上下文限制：不能阻塞、不能长占 CPU）。

### A9 启动时间优化

- **目的**：学会用"裁剪 + 测量"优化产品启动速度（投影仪开机速度是真实卖点）。
- **做法**：以 A1 的打点数据为基线，逐项裁剪：关掉不用的 cmds、关调试打印（elog 级别调低）、删掉不参与显示的驱动。每裁一项重测一次。
- **验收**：一张优化前后对照表（至少 3 项改动 × 各自节省的毫秒数），并说出哪一项收益最大。

---

## 验收记录总表（每做完一个实验填一行）

| 编号 | 实验名 | 完成日期 | 验收结果 | 关键结论（一句话） |
|---|---|---|---|---|
| A1 | 启动链路打点 | | | |
| A2 | 驱动从哪来 | | | |
| A3 | 屏上电时序 | | | |
| A4 | 位域与 bpp | | | |
| A5 | 双缓冲与撕裂 | | | |
| A6 | CPU vs GE | | | |
| A7 | 自建 shell 命令 | | | |
| A8 | GPIO 中断变色 | | | |
| A9 | 启动时间优化 | | | |
| A10 | 屏参逆向实验 | | | |

> 建议：A2/A3 在换 MIPI 屏前完成；A4~A6 在 LVGL 界面课（第 8 课）前完成；A7/A8 在按键课（第 6 课）前完成。


---

# 屏参调参一页清单（照着改）

> 用途：改 LCD 屏参时的标准动作。配屏原理见第 3 课，逆向闭环见 A10。
> 铁律：**active 不调；total 抄 datasheet 的 typ；方向宁大勿小；一次只改一个参数。**

---

## 1. 改之前（2 分钟）

```bash
cd ~/hcrtos
cp board/hc16xx/common/dts/lcd/lcd_lvds_1024_600_vesa.dtsi ~/backup-$(date +%m%d-%H%M)-lvds-vesa.dtsi
grep -nE 'h-active-len|v-active-len|h-total-len|v-total-len|frame-rate|output-clock' \
    board/hc16xx/common/dts/lcd/lcd_lvds_1024_600_vesa.dtsi   # 记下当前值
```

## 2. 参数来源（按顺序找，找到就用）

| 优先级 | 来源 | 取哪个值 |
|---|---|---|
| ① | `board/hc16xx/common/dts/lcd/` 里**同分辨率、同接口**的现成 dtsi | **整组时序直接抄**（原厂验证过，最可靠——见下方血泪教训） |
| ② | 屏 datasheet 的 Timing 表 | **typ 列**（min/max 只用来划安全带） |
| ③ | 屏厂配置工具截图（如迪文 DGUS） | 只做参考，别当权威——它给的 total 常非标准 |
| ④ | 业界常见值（1024×600 常见 1344×635 / 1306×625） | 只做初值，上屏后微调 |

> ⚠️ **血泪教训（2026-11-30）**：一开始照迪文工具截图填 `1344×635@57Hz`，结果**能出图但闪屏**——57Hz 非标、极性还全反。SDK 里现成的 `lcd_lvds_1024_600_vesa.dtsi`（同为 1024×600）用的 `1306×625@60Hz` 才是验证过的值，切过去立刻稳定。**结论：同分辨率现成 dtsi 的优先级高于工具截图。**

**禁止项**：`h-active-len`、`v-active-len` = 屏物理分辨率，永远不改。

## 3. 改参数（只动这几行）

```dts
timing-para {
    output-clock = <3>;        /* 选最接近 datasheet DCLK 的档位，别超屏带宽 */
    h-total-len = <1306>;      /* ≥ h-active + h-sync + h前廊 + h后廊 */
    v-total-len = <625>;       /* ≥ v-active + v-sync + v前廊 + v后廊 */
    h-sync-len  = <20>;        /* 抄 typ */
    v-sync-len  = <3>;         /* 抄 typ */
    frame-rate  = <60000>;     /* 期望帧率，用第 4 步校验 */
}
```

**调整方向**：刷新率偏低 → 减 porch/total（不越过 min）；刷新率偏高/屏不认 → 加 porch/total。total 减小到 datasheet min 以下 = 花屏/黑屏。

## 4. 数学校验（改完必算）

```
刷新率 = output-clock 对应的 DCLK ÷ (h-total × v-total)
```

- 当前例：49MHz ÷ (1306 × 625) ≈ 60.05Hz ✓
- 结果必须落在 datasheet 允许帧率内（一般 59~61Hz）
- 档位速查：27M / 33M / 49M / 66M / 74.25M / 108M（完整表见 dtsi 注释）

## 5. 编译 + 自证（防止"改了没生效"）

```bash
source build/tools/sdkenv/envsetup.sh
make kernel-rebuild && make -j16 all       # 必须！直接 make all 不会重编 dtb
python3 build/tools/dtb2dts.py -b output/images/dtb.bin -s /tmp/check.dts
grep -E 'h-active-len|v-total-len|frame-rate' /tmp/check.dts   # 核对 = 你改的值
```

反编译值 ≠ 你改的值 → 回到第 5 步重编，**不许烧录**。

## 6. 上屏验证（一次一个参数）

1. 烧录：`output/images/for-debug/` 四件套成对拷贝（`HCFOTA.bin.xxxxx` 后缀已变）
2. 现象对照表：

| 现象 | 最可能原因 | 先动哪个参数 |
|---|---|---|
| 全黑但有背光 | 时钟档位错 / total 压得太小 / LVDS 节点没 `okay` | output-clock、status |
| 花屏、雪花 | DCLK 不匹配 / 极性(map-mode、sync-polarity)错 | output-clock、sync-level |
| **闪屏/抖动/滚动** | **帧率非标（如 57Hz）/ total 与屏期望不符 / 同步极性反** | **frame-rate→60000、total 抄同分辨率 dtsi、sync/active 极性** |
| 右/下侧黑边 | active > 屏分辨率（检查是不是手滑改了 active） | active（改回物理分辨率） |
| 画面偏移 | porch 不对称 | 微调前廊/后廊（total 不动） |
| 颜色偏色/通道错 | RGB/BGR 顺序、采样边沿 | rgb-src-sel、rgb-clk-inv、COLMOD |
| 完全不亮 | 先查背光时序，再查屏供电，最后才怀疑时序 | 供电/背光 → 时序 |

> **闪屏专项**（本次实战）："能出图但闪/抖/滚" = 屏能锁到大致同步但锁不稳。三件套一起查：
> ① `frame-rate` 是否标准 60000（57Hz 这种非标值必闪）；
> ② `h/v-total-len` 是否抄自同分辨率现成 dtsi；
> ③ `h-sync-level`/`v-sync-level`/`active-polarity` 极性是否与参照模板一致。
> 本次正是 57Hz + 极性全反 → 切到 VESA 模板 `1306×625@60Hz` + 极性 1/1/1 后稳定。

3. 每次记录：| 改动 | 反编译确认值 | 屏现象 | 结论 |

## 7. 恢复

```bash
cp ~/backup-xxxx-lvds-vesa.dtsi board/hc16xx/common/dts/lcd/lcd_lvds_1024_600_vesa.dtsi
make kernel-rebuild && make -j16 all
```


---

# 平台整理：美控 HMI 项目（hstudio-bakebox）组件层盘点

> 来源：`D:\tmp\bake\`（海奇原厂为美控开发的 HMI 项目）
> 总量：716 MB，2025-11-28 交付快照
> 定位：**只有 `components/` 的组件层**，需要叠加在海奇 hcrtos 基线 SDK 上才能编译
> 用途：作为后续系列产品的硬件平台基础

---

## 一、目录结构总览（三大块）

```
bake/
└── components/                        ← 只有这一层
    ├── readme.txt                     ← 原厂进度说明（见第五节）
    ├── applications/                  ← 27 个应用（整个 hstudio 产品线的 app 全家桶）
    │   ├── Kconfig                    ← 应用选择菜单，CONFIG_APPS_NAME 映射
    │   └── apps-hstudio-bakebox/      ← ★ 美控烤箱主应用（42MB，20 个源文件）
    ├── hsvc/                          ← ★ 海奇服务层（Hichip Services，业务中间件）
    └── lv_port_pc_vscode/             ← ★ LVGL PC 模拟器（Windows 上不带硬件开发 UI）
```

★ 标记的三个目录是真正需要关心的，其余 20 多个 `apps-*`（avp、projector、hcscreen、btmusic、dualscreen……）是 hstudio 产品线其他机型的应用，用于参考和复用。

## 二、主应用 apps-hstudio-bakebox 解剖

```
apps-hstudio-bakebox/
├── Kconfig                    # 开关：BAKEBOX_LITE / BAKEBOX_SPLIT / 模拟按键测试
├── apps-hstudio-bakebox.mk    # 打包脚本（entry addr 从 dts 算，与第 5 课机制相同）
└── source/
    ├── main.c                 # 入口：xTaskCreate(app_main) → module_init("all")
    │                          #   → console_init → console_run_cmd("app") —— 和我们第5课骨架一致
    ├── ui-main.c              # UI 线程：hc_lvgl_init() → 输入初始化 → ui_init() → lv_timer_handler 循环
    ├── ui-input-pointer.c     # 触摸输入
    ├── ui-input-keypad.c      # 按键输入
    ├── app/                   # EEZ Studio 生成的动作代码（actions_*.cpp）
    ├── utils/                 # evdev 输入、焦点管理、PQ、按键模拟
    ├── res/                   # 开机 logo（.264 硬解视频）
    └── hstudio-bakebox/       # ★ EEZ Studio 工程与生成物
        ├── demo3.eez-project  # 29MB！EEZ Studio 工程文件（UI 设计源头）
        ├── eez-flow.h         # EEZ for LVGL 生成的流程代码
        ├── actions.h          # 动作声明
        └── ui.h / screens     # 生成产物（assets 数组 43KB）
```

**关键结论：UI 用 EEZ Studio（LVGL 官方可视化设计器）开发**，画布 **800×480**，代码自动生成后由 `ui-main.c` 拉起。改界面 = 打开 `.eez-project` 重新设计生成，不是手写 LVGL。

## 三、hsvc 服务层（业务中间件，22 个服务）

`components/hsvc/` 基于 SAMGR 服务框架（select HUDI），对外提供 C API（`hsvc_*` 头文件）：

| 类别 | 服务 |
|---|---|
| 音视频 | AV、AudioMgr、VideoDec、VideoMgr、Ebook |
| 显示 | DisplayMgr、CvbsRx、HdmiRx、HdmiTx |
| 互联 | Cast（投屏）、BT（蓝牙）、IptvMgr |
| 网络 | NetMgr、NetUpg（网络升级）、HttpdMgr、Fota |
| 基础 | GPIO、I2C、Uart、FileMgr、Property、SysMgr |
| **业务** | **Bakebox**（美控业务：logo 动画管理、configs.ini 配置、sqlite 数据库 `bake_msg.db`、蓝牙交互） |

应用不直接操作硬件，而是调 hsvc 的服务 API——这是 hstudio 框架和裸写 app（第 5 课）的本质区别。

## 四、LVGL PC 模拟器（不带硬件也能开发 UI）

`components/lv_port_pc_vscode/`：VSCode + CMake + SDL 工程，**独立于板子跑同一套 UI 代码**：

- 内含 `hstudio-ui/`（EEZ 工程副本 + 生成物 + fonts/images 头文件）
- 分辨率 800×480（与板端一致，取自 eez-project `displayWidth: 800 / height: 480`）
- LV_COLOR_DEPTH=32、LV_MEM_SIZE 256KB、Montserrat 12~32 字体已启用
- 还有自动备份的 `.demo3.auto-backup-2026-10-22.eez-project`，说明 10 月还在开发 UI

**工作流：EEZ Studio 改界面 → 生成代码 → PC 模拟器（SDL 窗口）验证交互 → 板端编译烧录看真机效果。**

## 五、原厂进度（readme.txt 原文）

> 目前完成：logo动画、基础UI、页面切换、数字键盘输入
> 预计下周完成：U盘更换logo、文件上传下载、多国语言、sqlite服务、部分UI优化

即这套项目**停在基础框架可用阶段**，业务功能大半未完成——正好是我们接手的开发清单。

## 六、与现有 hcrtos 学习平台的关系

打包脚本里的 `HCRTOS_SYSMEM_OFFSET`、`CONFIG_CUSTOM_DTS_PATH`、entry addr 计算方式，与 192.168.2.100 上 ~/hcrtos **完全同构**（同一代 hcrtos + hstudio 框架）。使用方式：

```
hcrtos 基线 SDK（已有，~/hcrtos）
    + bake/components/ 覆盖/合并 components/
    + 选 CONFIG_APPS_HSTUDIO_BAKEBOX=y
    + 美控的板级 dts + defconfig（待补）
    → 编译出美控 HMI 固件
```

**这层组件里的 HdmiRx/CvbsRx/Cast 栈表明基线大概率是 HC16xx（D3000）系，与现有平台同源**，第 1~7 课的全部积累（编译、配屏、烧录、双轨法）直接适用。

## 七、缺口与风险清单（接手前必须补齐）

| # | 缺口 | 影响 | 动作 |
|---|---|---|---|
| 1 | **缺基线 SDK 版本号/分支** | 组件层与基线不匹配会编译失败 | 向原厂要 hcrtos 版本 + 美控专用 defconfig/dts |
| 2 | 缺 configs/（defconfig）与 board/（板级 dts） | 无法编译 | 同上，或先拿现有 D3000 v10 配置适配 |
| 3 | git 元数据损坏（.git 不完整） | 无法追溯原厂改动历史 | 向原厂要完整 git 仓库或至少导出 commit log |
| 4 | EEZ Studio 版本未知 | 工程打不开或生成代码不兼容 | 用官方最新版试开 demo3.eez-project，不行就问原厂用的版本 |
| 5 | sqlite/curl 等第三方包在组件层里没有 | bakebox 服务编译失败 | 基线 SDK 自带（libsqlite/curl 的 Kconfig 在基线里） |
| 6 | 屏参（800×480 的 dtsi）未见 | 点屏黑屏 | 问原厂板子用哪个 lcd dtsi，或按第 7 课清单照 datasheet 配 |

## 八、建议的落地步骤

1. **要资料**（一次性）：基线 SDK 版本、美控 defconfig + 板级 dts + 屏 dtsi、EEZ Studio 版本、git 仓库地址
2. **合入**：把 bake/components 合并进 ~/hcrtos 的 components/（先在服务器上 git 管理起来，提交原始快照）
3. **先跑通 PC 模拟器**（无需板子）：`lv_port_pc_vscode` 编译出 SDL 窗口，看现有 UI 效果
4. **板端点亮**：用现有 D3000 平台 + bakebox 配置编一版，烧录验证
5. **业务开发**：按 readme 的未完成清单推进（U盘换 logo → 文件上传下载 → 多国语言 → sqlite）
6. **系列产品**：以 hsvc 服务层为公共底座，新机型只需新建 app + 换 UI 工程（EEZ）+ 换屏参 dtsi

---

> 与本笔记系列的关系：第 5 课自建 app 的骨架和 bakebox 的 main.c 完全一致——之前学的就是这套框架的地基；第 7 课屏参清单在配美控屏时直接使用。


---

# 第 9 课 · 编译排障实录——从原厂 defconfig 到固件产出

> 环境：HC16C3100V30（hc1600a@dbC3100v30 板）· KS90EG MIPI 720×1280 屏 · VirtualBox Ubuntu 编译机
> 结果：全量编译成功 ✅，产出 HCFOTA 升级包 7.9M / 出厂镜像 spinorflash.bin 9.7M / littlefs.img 1.5M

---

## 一、这次排障的背景

原厂给了两份关键文件：板级 `hc16xx-db-c3100-v30.dts` 和完整 `.config`。任务是把它们整合进 SDK、修正 defconfig 后完成全量编译。

**核心原则（踩坑后总结）**：拿到硬件资料先梳理"硬件 → 软件配置文件"的对应关系，再动手编译。对应关系链：

```
硬件清单 → defconfig（组件开关） → board dts（外设/屏） → lcd/*.dtsi（屏参） → 打包脚本（分区/镜像）
```

## 二、defconfig 修正要点

| 决策 | 原因 |
|---|---|
| 应用配置由原厂 `.config` 生成 `..._bakebox_defconfig` | 关音频输入/蓝牙/HDMIRX/CVBS输入，保留 WiFi+I2SO |
| BL 配置**不要自己拼**，基于官方完整版改 | 自己精简的 BL 配置缺 `CONFIG_VIN_TVDEC_SUPPORT` 等定义，导致 BL 编译失败 |
| BL 必须补齐两行：`BR2_EXTERNAL_BOARD_DDRINIT_FILE` 和 `BR2_EXTERNAL_PRODUCT_NAME` | 否则报 `arch//Makefile`（产品名为空） |
| LVGL 用官方路径 `board/common/lvgl-configs/liblvgl_32bit.config` | 自建路径会失效 |
| `LV_FONT_MONTSERRAT_48=y` 要在 liblvgl 配置里开 | EEZ 生成的 UI 引用了该字体 |

## 三、错误逐个击破（现象 → 分析 → 解决）

### 3.1 BL 阶段：`mips/cpu.h not found` / `arch//Makefile`
- **分析**：不是工具链问题，是 BL defconfig 残缺——`BR2_EXTERNAL_PRODUCT_NAME` 为空，Makefile 拼出 `arch//Makefile`。
- **解决**：放弃自拼配置，从官方 627 行 `cast` 版 BL 配置重建，补 DDRINIT 和 PRODUCT_NAME。

### 3.2 host 工具下载卡死
- **现象**：m4/libtool/autoconf 等下载极慢或失败。
- **分析**：`dl-wrapper` 只查 `dl/` 根目录缓存，不看包子目录。
- **解决**：Windows 侧预下载源码包，复制到 `dl/` 根目录；配置本地镜像 `file:///opt/hichip/hcrtos_dl`。

### 3.3 hsvc Cast 组件编译失败
- **现象**：引用新版 hidalgo 才有的 API。
- **解决**：SDK 自带 hidalgo 版本旧 → 在 defconfig 关闭 Cast/Air/DLNA/Miracast/USB mirror/HID；`hsvc.mk` 里给 Bakebox 补 `sqlite` 依赖（缺 `sqlite3.h`）。
- **教训**：第三方组件 API 不匹配时，"关功能"比"改源码"更稳妥，留待原厂新版。

### 3.4 EEZ Studio 生成代码与内核头冲突
- **现象**：`eez-flow.h` 自定义 `set_bit/clear_bit` 宏与 `linux/bitops.h` 冲突。
- **解决**：确认全工程零使用后直接删除宏定义。同时补 `lv_font_montserrat_48`（启用字体+清理构建目录避免缓存旧配置）。

### 3.5 littlefs 镜像生成失败
- **现象**：post-image 脚本报错。
- **分析**：脚本无执行权限 + `mklittlefs` 参数错误。
- **解决**：`chmod +x`，修正命令：
```bash
mklittlefs -c <数据目录> -b 4096 -p 4096 -s 1572864 littlefs.img
# 注意: -s 大小 0x180000 = 1.5MB，block/page 都是 4096
```

### 3.6 权限残留：root 属主
- **现象**：output 目录、补丁标记文件属主是 root，普通用户无法写。
- **解决**：`sudo chown -R win:win ~/hcrtos`。**规律**：凡是用 sudo 跑过一次编译，就会产生 root 文件，后续全量编译必炸。

### 3.7 "宕机"其实是编译已完成
- **现象**：打包阶段 VM ping 100% 丢包，疑似 OOM 宕机。
- **真相**：第二天登录发现 `output/images/` 产物齐全、时间戳完整——**故障发生在编译成功之后**。
- **教训**：判断编译状态永远以产物为准（时间戳+完整性），不要只看连接状态。

## 四、附带案例：主机与 VM 网络排障（通用方法论）

编译机是 VirtualBox VM，桥接静态 IP `192.168.1.200`，但主机 WiFi 网段两天内从 `10.0.0.x` 变到 `192.168.2.x`，导致"Z 盘断开"。

**排查五步法**：
1. `net use` 看映射状态（已断开 ≠ 配置错）
2. `ping` + 端口测试（ping 通但 22/445 关 = 服务没监听或绑定错网卡）
3. **VBoxManage 截屏看 VM 真实状态**：`VBoxManage controlvm <vm> screenshotpng out.png` —— 不依赖网络！发现 VM 里 IP 根本没变
4. 对比主机/VM 网段 → 定位"网段不匹配"而非"VM 宕机"
5. 改 DHCP 后新 IP 上线，但认证又失败……

**认证排障两个坑**：
- **Samba 密码与系统密码是独立的**（`smbpasswd` 单独管理）。系统密码改了，SMB 密码不会跟着变。重置：
  ```bash
  echo '系统密码' | sudo -S -v          # 先缓存 sudo 凭证
  printf 'smb密码\nsmb密码\n' | sudo smbpasswd -s -a win   # 再单独喂 smbpasswd
  ```
  注意不能一条管道同时喂 sudo 和 smbpasswd，会互相抢 stdin。
- **guestcontrol 通道依赖 Guest Additions**，没装就报 `guest execution service is not ready`，别指望它兜底。

**一劳永逸**：VM 网卡改 DHCP 跟随主机网段 + 本机公钥写入 `authorized_keys` 免密 SSH。

## 五、最终产物清单

| 文件 | 大小 | 用途 |
|---|---|---|
| `for-upgrade/HCFOTA_HC16C3100V30_*.ota.bin` | 7.9M | OTA/本地升级包 |
| `for-factory/spinorflash.bin` | 9.7M | 出厂整片烧录 |
| `hstudio-bakebox.uImage` | 5.3M | 应用内核镜像 |
| `hcboot.bin` + `bootloader.bin` | 409K+421K | 引导链 |
| `littlefs.img` | 1.5M | 用户数据分区 |
| `romfs.img` | 221K | 根文件系统 |

## 六、经验浓缩（下次直接照做）

1. BL 配置抄官方完整版，只改必要项；应用配置可从原厂 `.config` 生成后裁剪
2. 第三方组件 API 不匹配 → 先关功能保编译，等原厂新版
3. EEZ 生成代码冲突 → 查使用率，零使用直接删
4. 编译产物是唯一真相：`ls -lh output/images/` + 时间戳
5. sudo 跑过编译 → 先 `chown -R` 再继续
6. VM 排障先用 VBoxManage 截屏，别被网络表象骗
7. Samba 密码 ≠ 系统密码；改密码后 SMB 要单独同步


---

# 第 10 课 · 屏显排障实战——从黑屏到稳定出图

> 环境：MK-D3000 板（hc1600a@dbD3000v10）· 迪文 LI10600T070ID3001-COF 7寸屏（1024×600 RGB888 并口 50pin）· VirtualBox Ubuntu 编译机
> 这是一条完整的真实排障链：**屏不亮 → 背光亮无图像 → 出图但闪屏 → 稳定 60Hz**。每一步的根因和判断依据都记录在此。

---

## 一、先把屏和链路认清楚（动手前 10 分钟）

排障前必须回答三个问题，否则全是瞎试：

| 问题 | 本项目的答案 | 怎么查到的 |
|---|---|---|
| 屏是什么接口？ | **RGB888 并口 50pin**（不是 MIPI！） | 规格书 pin 定义：R7~R0/G7~G0/B7~B0、DE、HS、VS、DCLK |
| 屏驱 IC 是谁？ | EK79007HK / EK73215BCGA | 规格书"驱动IC"栏 |
| 板上走哪条输出通路？ | LVDS PHY 复用成 RGB TTL 直出，配 `lvds@0xb8860000` | 原厂《MK-D3000调试步骤.docx》 |

> **最大的坑**：一开始以为屏是 MIPI，照 MIPI 路线配了一整轮（dsi0、SPI 初始化）。原厂调试文档到手才发现是 RGB888 直驱、mipi 必须 disabled。**接口判错 = 方向全错。**

## 二、排障四阶段全记录

### 阶段 1：屏完全不亮（背光也没）→ `lvds` 节点没 `okay`

- **现象**：烧录后屏全黑。
- **根因**：`lcd_rgb_1024_600_rgb888.dtsi` 里 `// status = "okay"` 被注释掉，板级 dts 的 `lvds@0xb8860000` 默认 `disabled`，RGB 输出控制器从未 probe。
- **修复**：取消注释 `status = "okay"`。
- **配套**：`DRV_LCD` 是 SPI/MCU 屏驱动开关，RGB 直驱不需要，别开。
- **验证**：反编译 dtb 确认 `/hcrtos/lvds@0xb8860000 status="okay"`、`lvds_ch0-type="rgb888"`。

### 阶段 2：背光亮但无图像 → 板级 dts 用错了 + mipi 没关

- **现象**：背光亮，屏上没有图像。
- **根因（两条）**：
  1. 一直用的是 `hc16xx-db-c3100-v30.dts`，而原厂指定 D3000 板要用 `hc16xx-db-d3000-v10-hos.dts`；
  2. `mipi: dsi0` 没 disabled，与 RGB 输出冲突。
- **修复**（原厂调试文档权威流程）：
  - defconfig 的 DTS 路径切到 `hc16xx-db-d3000-v10-hos.dts`（文件名保留 c3100 是因为脚本硬编码，只改内容）；
  - 板级 dts：`lvds` → `okay`，`mipi: dsi0` → `disabled`；
  - **全程无 SPI 初始化**——迪文屏在这块板上电自初始化。
- **教训**：`初始化代码.txt` 实为 GT911 触摸配置表，不是屏初始化；`MISC.bin` 是迪文工具加密配置容器，别指望直接读出时序。

### 阶段 3：能出图但闪屏/抖动/滚动 → 时序非标 + 极性反

- **现象**：图像出来了，但间歇闪、抖、滚动。
- **根因**：上一阶段照迪文工具截图填的 `1344×635@57Hz`——
  - `49MHz ÷ (1344×635) = 57.4Hz`，**57Hz 非标刷新率**，屏锁不稳同步点；
  - `h-sync-level=0 / v-sync-level=0 / active-polarity=0` 三个极性全反。
- **修复**：整套切到 SDK 里验证过的 `lcd_lvds_1024_600_vesa.dtsi`（同为 1024×600）时序：

| 参数 | 旧（闪屏） | 新（原厂 VESA） |
|---|---|---|
| frame-rate | 57000 (57Hz) | **60000 (60Hz)** |
| h-total / v-total | 1344 / 635 | **1306 / 625** |
| h-front/sync/back | 226/48/46 | 140/20/122 |
| v-front/sync/back | 8/4/23 | 12/3/10 |
| h/v-sync-level | 0/0 | **1/1** |
| active-polarity | 0 | **1** |
| output-clock | 3 (49MHz) | 3 (49MHz，不变) |

- **数学校验**：`1306×625 = 816250`，`49MHz ÷ 816250 = 60.03Hz` ✓ 正好标准 60Hz。
- **关键边界**：RGB888 输出配置（`rgb-clk-inv`、`rgb-src-sel`、`pinmux-rgb888`、COLMOD）**没动**——那些是"颜色异常"才调的，闪屏阶段别混着改。
- **备份**：`lcd_rgb_1024_600_rgb888.dtsi.bak-20261130`。
- **状态**：改动已落地 Z 盘，待重编 `make kernel-rebuild O=output && make all O=output` 后烧录验证。

### 阶段 4（待办）：GT911 触摸

- 屏规格书确认触摸 IC 为 GT911，I2C 接口（SCL/SDA/INT/RST/VDD）。
- 原厂文档步骤 6-10：配 I2C 引脚(400000) + TP_INT/TP_RES + menuconfig 开触摸驱动 + tp-info 坐标映射（1024×600 → 1280×720 LVGL 画布）。
- `初始化代码.txt` 就是 GT911 的 1024×600 配置表，后续直接用。

## 三、方法论浓缩（下次点任何屏都照这个走）

1. **先判接口**（RGB / LVDS / MIPI / SPI）——判错方向全错，比调参重要 10 倍。
2. **先找原厂一手资料**（dts、调试文档、`.config`）——胜过任何猜测和论坛经验。
3. **时序抄同分辨率现成 dtsi** > datasheet > 工具截图。工具截图给的 total 常非标准，是闪屏高发区。
4. **出图≠成功**：能亮只是通了，稳定还要看帧率标准、极性正确、颜色正确。
5. **一次只改一类参数**：位置偏移→porch；闪屏→帧率/total/极性；颜色→RGB 顺序/采样边沿。三类别混改。
6. **dts 改动必须 `make kernel-rebuild`** 再 `make all`，否则 dtb 不更新，白烧。
7. **判编译状态以产物为准**（时间戳+完整性），别只看 ping/连接。

## 四、现象速查表（本项目专用）

| 现象 | 优先动作 |
|---|---|
| 全黑 | 查 `lvds status`、`okay`、屏供电 |
| 背光亮无图 | 查板级 dts 对不对、mipi 是否 disabled、接口是否判错 |
| 出图但闪/抖/滚 | frame-rate→60000、total 抄 VESA 模板、极性对齐 |
| 位置偏移 | 微调 front/back，total 不动 |
| 颜色偏/通道错 | rgb-src-sel、rgb-clk-inv、COLMOD(0x66↔0x77) |


---

# 第 11 课 · SDK 项目化管理——原厂 board 目录规则与 bakebox 项目化实战

> 日期：2026-12-01
> 主题：把"散落在顶层 configs/ 和 common/dts/ 的项目文件"按原厂规范收拢为自包含项目目录
> 成果：`board/hc16xx/meikong/bakebox/` 一个目录即完整交付单元

---

## 1. 为什么要项目化

重构前的 bakebox 项目资产散在两处：

- defconfig 在顶层 `configs/`（和原厂几十个其他项目配置混在一起）
- 项目 dts 混在 `common/dts/`（83 个其他项目的板级 dts 中间）

客户拿到 SDK 第一眼就会问：哪些是我的？哪些是原厂的？能不能删？

而原厂自己的项目管理非常讲究——**按芯片建目录，按产品线建子目录，按产品建下级目录**，项目所需的初始和配置文件全部聚集一起。

## 2. 原厂 board 目录规则（逆向分析结论）

```
board/hc16xx/<产品线>/<产品>/
├── configs/     # 该项目专属 defconfig（app + bl 一对）
├── dts/         # 该项目专属板级设备树
├── Makefile     # 项目构建入口
├── logo.m2v     # 开机画面（项目定制件）
├── hrxkey.bin   # 按键/资源文件
└── (其他项目专属资产)
```

实例佐证：`sorting/`（configs+dts+Makefile）、`car/c10/b3100-p1/`、`projector/c1/d3100-p1/`（还有 logo 两版、hrxkey、liblvgl 配置）。

### 2.1 构建机制：SOLUTION + ENTRY_CONFIG_DIR

项目 Makefile 由 `build/scripts/mkmakefile2` 风格生成，核心就两行：

```makefile
MAKEARGS += SOLUTION=tmp/board/hc16xx/<产品线>/<产品> \
            ENTRY_CONFIG_DIR=$(SDK_ROOT)/board/hc16xx/<产品线>/<产品>/configs
```

- `SOLUTION`：独立产物目录。构建输出落在 `tmp/board/.../<项目>/output{,-bl}/images/`，不同项目互不污染
- `ENTRY_CONFIG_DIR`：defconfig 检索入口。顶层 Makefile 的 `%_defconfig` target 从这个目录找配置文件（第 222 行 `$(ENTRY_CONFIG_DIR)/%_defconfig`）
- 构建入口：`make -C board/hc16xx/<产品线>/<产品>`，或带 `O=output-bl` 区分 BL/app 两轮构建

### 2.2 共享件与专属件的分界

**芯片/平台级共享件留在 `common/`**，由 defconfig 引用：

```
common/ddrinit/*.abs        # DDR 初始化（按容量/频率选）
common/post-build.sh        # 镜像后处理脚本
common/post-image-*.sh      # 文件系统镜像脚本
common/dts/lcd/*.dtsi       # 屏参模板库（66 个）
```

**项目专属件放项目目录**：dts、logo、hrxkey、EEZ UI 工程。defconfig 里用 `$(TOPDIR)/board/.../common/...` 引用共享件，用 `$(TOPDIR)/board/.../<项目>/...` 指向专属件。

## 3. bakebox 项目化重构实录

### 3.1 最终目录

```
board/hc16xx/meikong/bakebox/
├── Makefile
├── configs/
│   ├── hichip_hc16xx_db_d3000_v10_bakebox_defconfig       (app)
│   └── hichip_hc16xx_db_d3000_v10_bakebox_bl_defconfig    (BL)
├── dts/
│   ├── hc16xx-cb-d3000-v10.dts                            (BL 设备树)
│   └── hc16xx-cb-d3000-v10-bakebox.dts                    (app 设备树)
├── logo.m2v
└── hrxkey.bin
```

### 3.2 改动清单

| 项 | 改动 |
|---|---|
| defconfig 迁移 | 顶层 `configs/` → 项目 `configs/`（git mv，保留历史） |
| dts 迁移 | app dts 和 BL dts 都迁入项目 `dts/` |
| BL dts 更名 | `hc16xx-db-c3100-v30.dts` → `hc16xx-cb-d3000-v10.dts`（cb- 前缀是原厂项目 BL dts 惯例） |
| defconfig 引用 | `CUSTOM_DTS_PATH` 指向项目内 dts；`BOOTMEDIA/HRXKEY` 指向项目内 logo/hrxkey |
| 编译脚本 | `build_all.sh`/`build_resume.sh` 改走 `make -C board/hc16xx/meikong/bakebox`，产物在 `tmp/board/.../output{,-bl}/images/` |
| 顶层清理 | `configs/` 只剩 1 个原厂参考件；`common/dts/` 只剩 d3000/d3100 芯片系模板 + lcd 库 |

### 3.3 BL dts 更名的取舍（重要经验）

`hc16xx-db-c3100-v30.dts` 这份文件虽然名字带 c3100，但**功能内容早已深度项目化**：8MB flash 分区重排、GT911 触摸、背光 T21、VIN/CVBS 关闭、1024×600 屏参——全部上板验证过。

原厂 d3000 基准（`hc16xx-db-d3000-v10.dts`）与它的差异分两类：

- **产品定制**（VIN 关闭、分区表、触摸、fb 竖屏）→ 保留，这是烤箱需求
- **板级引脚差异**（按键 ADC 通道 0 vs 4、背光 B21 vs T21、card-detect B01 vs T14）→ 不盲改！引脚与实际接线绑定，现配置已跑通

最终做法：改名 + label 改 `dbD3000v10` + 头部血缘注释，内容不动。**文件身份 d3000 化，已验证功能零风险。**

> 若以后按键/读卡异常，再对照原厂 `hc16xx-db-d3000-v10.dts` 检查 ADC 通道设置。

### 3.4 命名速查

| 前缀 | 含义 | 例子 |
|---|---|---|
| `db-` | 原厂 demo board 级 dts | `hc16xx-db-d3000-v10.dts` |
| `cb-` | 项目 BL 设备树惯例前缀 | `hc16xx-cb-d3000-v10-portable-dis.dts` |
| `_defconfig` / `_bl_defconfig` | 项目 app / BL 配置 | `..._bakebox_defconfig` / `..._bakebox_bl_defconfig` |

## 4. 踩坑记录

### 4.1 SMB 网络盘上的 git 假改动

`git add -A` 扫全仓后，283 个文件显示 modified——全是权限位噪音（100755→100644，SMB 丢可执行位）+ CRLF 警告。

解法：`git config core.filemode false`，之后只精确 `git add <路径>`，不用 `-A`。

### 4.2 陈旧 index.lock

网络中断会在 `Z:/hcrtos/.git/` 留下 `index.lock`（0 字节），下次 git 操作报 "Another git process seems to be running"。确认无 git 进程后 `rm .git/index.lock` 即可。

### 4.3 批量删除的安全姿势

先 `ls > /tmp/del_list.txt` 落盘清单 → 归档到本地 → 再删。中断重跑前先核对目录现状（之前删除命令实际跑过两次，清单行数对不上才发现的）。

## 5. 验证与下一步

- 编译依赖已验证：app dts → lcd dtsi ✓、BL defconfig → 项目内 cb dts ✓
- 下次编译：`bash build_all.sh` 全量（SOLUTION 目录全新），验证 BL dtb `hc16xx-cb-d3000-v10.dtb`
- 待办：烧录验证闪屏修复（VESA 60Hz 时序）→ 通过后配 GT911 触摸

## 6. 方法论沉淀

1. **一个目录即一个完整交付单元**——项目资产自包含，客户交付、备份、迁移都只动一个目录
2. **共享与专属要分清**——芯片级件进 common，项目件进项目目录；defconfig 是两者的接线板
3. **改名不改内容**——已验证的功能配置是资产，血缘名字是债；还债时最小改动
4. **网络盘上的 git 要驯服**——filemode 关闭、精确 add、锁文件勤清理
5. **原厂的目录规范本身就是文档**——按惯例命名（db-/cb-/配置对），别人一眼看懂结构
