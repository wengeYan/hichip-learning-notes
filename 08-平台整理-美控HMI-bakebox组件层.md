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
