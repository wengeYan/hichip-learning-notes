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
