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
