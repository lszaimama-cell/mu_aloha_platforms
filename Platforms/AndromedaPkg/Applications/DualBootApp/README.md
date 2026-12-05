# DualBootApp — K20 Pro UEFI 双系统切换器（骨架）

一个跑在 ESP 上的 UEFI 应用：开机列出 Windows / Android，选 Android 就把
`\android\boot.img` 写进 GPT 里名为 `boot` 的分区，然后冷重启。

**不改固件**，编出来是个 `.efi`，丢了最多启动菜单少一项。

---

## 文件

| 文件 | 说明 |
|---|---|
| `DualBootApp.c` | 全部逻辑（绘图 / BMP 解码 / 分区查找 / 写入校验） |
| `DualBootApp.inf` | 模块描述，含依赖协议 |

## 一、集成到固件仓库（二选一）

### 方式 A：编进固件（推荐，开机自动进菜单）

1. 把整个 `DualBootApp/` 放到
   `Platforms/AndromedaPkg/Applications/DualBootApp/`

2. 编辑 `Platforms/AndromedaPkg/Andromeda.dsc.inc`，在 `[Components.common]` 段里加：

   ```
   Platforms/AndromedaPkg/Applications/DualBootApp/DualBootApp.inf
   ```

3. 编辑 `Platforms/AndromedaPkg/Andromeda.fdf.inc`，在 `[FV.DXEFV]` 段里加：

   ```
   INF Platforms/AndromedaPkg/Applications/DualBootApp/DualBootApp.inf
   ```

4. 编译：

   ```bash
   bash scripts/ci_setup.sh && ./build_uefi.py -d xiaomi-raphael
   ```

> 想让它“开机先出菜单”，需要在 Andromeda 的启动流程里把默认启动项指向
> `DualBootApp`（一般改 `BuiltInMenu`/`BootOrder` 或 FrontPage 的默认项）。
> 这一步先别做，用方式 B 验证通过再说。

### 方式 B：独立编成 .efi，丢 ESP（零固件风险，先走这个）

在 EDK2 工作区里（`edk2/` 与你的 `mu_aloha_platforms/` 同级）：

```bash
cd edk2
source edksetup.sh
build -a AARCH64 -t GCC5 -b RELEASE \
      -p ../mu_aloha_platforms/Platforms/AndromedaPkg/Andromeda.dsc \
      -m ../mu_aloha_platforms/Platforms/AndromedaPkg/Applications/DualBootApp/DualBootApp.inf \
      -D SECURE_BOOT_ENABLE=FALSE
# 产物：Build/Andromeda/RELEASE_GCC5/AARCH64/DualBootApp.efi
```

拷到 ESP：

```
ESP/
├── EFI/BOOT/BOOTAA64.EFI          ← 原有 Windows 引导
├── EFI/DualBoot/DualBootApp.efi   ← 本程序
├── android/windows.bmp            ← 64KB
├── android/android.bmp            ← 64KB
└── android/boot.img               ← Android boot 备份（≤160MB）
```

然后在 Mu 里进 **Boot Manager** 选 `EFI/DualBoot/DualBootApp.efi` 启动。

## 一·补、GitHub Actions 上编译（可以）

**能跑，做法是让 Actions 顺带把它编出来。**

1. 把 `DualBootApp/` 放进 fork 的
   `Platforms/AndromedaPkg/Applications/DualBootApp/`
2. 在 `Andromeda.dsc.inc` 的 `[Components.common]` 里加一行
   （**不加这行不会编译**）：
   ```
   Platforms/AndromedaPkg/Applications/DualBootApp/DualBootApp.inf
   ```
3. 把 `workflow/build-dualboot.yml` 拷到你 fork 的
   `.github/workflows/build-dualboot.yml`
4. 推到 GitHub → Actions → **Build Raphael UEFI + DualBootApp** → Run workflow
5. 跑完下载 artifact `raphael-dualboot`，里面有：
   - `DualBootApp.efi` ← 只要这个也能用（丢 ESP）
   - `ci_artifacts/*` ← 完整固件（含本程序）
6. 首次跑如果 dsc 里报缺少 `[LibraryClasses]`，看报错补进去即可

> 注意：仓库自带 workflow 是 `Build UEFI for selected Device`，
> 输入 `xiaomi-raphael` 也会编译它（只要 dsc 里有那一行）。

## 二、数据准备

```bash
# 用 TWRP 把当前 boot 分区 dump 出来（切回 Android 用）
dd if=/dev/block/by-name/boot of=/sdcard/boot.img

# 拷进 ESP 的 android/ 目录，命名必须是 boot.img
```

**注意**：`boot.img` 必须是完整分区镜像或合法 Android boot image；
程序会校验头 8 字节是否为 `ANDROID!`，不是就拒绝写入。

## 三、测试顺序（千万别跳）

| 阶段 | 验证什么 | 风险 |
|---|---|---|
| 1 | 能显示界面、能返回（选 Windows 即退出） | 无 |
| 2 | 打印分区列表，确认找得到 `boot` | 无 |
| 3 | 手动触发写入，能进 Android | 中（写 boot） |
| 4 | 超时 10 秒自动进 Android；手动选择才弹确认框 | 中 |

阶段 1、2 只读，翻车最多黑屏重启。

## 四、已知待办

- [ ] **按键映射**：目前读 `ConIn` 的 ScanCode（0x01 上 / 0x02 下）。若音量键不产生
      扫描码，需改成 Mu 的按键协议或 GPIO
- [ ] **中文字形**：走 `HiiFont`，字形依赖固件自带字体；若显示方框，需把文字换成点阵图
- [ ] **触摸**：未支持
- [x] **超时策略**：10 秒无操作直接进 Android，不弹确认框（已实现）
- [ ] **ESP 空间检查**：boot.img + 两张图 > ESP 剩余时应提示
- [ ] **SecureBoot 版**：未签名，需 NoSB 固件

## 五、安全设计（已实现）

1. 写前校验 `ANDROID!` magic
2. 分区容量不足直接拒绝（`EFI_VOLUME_FULL`）
3. 按 4MB 分块写，块对齐
4. 写完回读首块比对，不一致报 `EFI_DEVICE_ERROR`
5. 任一步失败都**不重启**，屏幕上留错误信息 3~5 秒
6. 二次确认框，默认焦点在“取消”

<!-- trigger 1796442033 -->
