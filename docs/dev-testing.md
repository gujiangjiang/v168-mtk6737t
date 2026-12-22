# 开发与测试指南（免刷机 / 少刷机）

> 目标：改代码不再"每改一次就刷一遍机"，把刷写次数压到里程碑级别。
> 配套脚本：[`tools/dev/push_test.sh`](../tools/dev/push_test.sh)（QEMU 环节随 Phase 1 提供）。

## 0. 先消除焦虑：我们从未刷过 system

| 操作 | 单次写入量 | 1000 次累计 | 说明 |
|---|---|---|---|
| 刷 recovery（我们唯一在做的事） | 16MB | **16.8GB** | eMMC 寿命通常数十 TB 级 + 磨损均衡，可忽略 |
| 刷 system.img（从来不做） | ~3GB | 3000GB | 这才需要警惕 |

结论：恢复/测试性刷 recovery 分区完全不用担心 NAND 寿命；**system 分区定终身，只在必要时动一次**。

## 1. 测试金字塔

### L1 · 本机 / QEMU（零设备参与）

调用户态逻辑：init 脚本、fb 绘制、输入解析、网络配置。

```sh
# macOS 需先: brew install qemu
sh tools/qemu/run_phase1.sh          # 首次自动构建 initramfs + 拉取 Debian ARM32 内核
sh tools/qemu/run_phase1.sh --rebuild  # 改完代码重建再跑
```

- 通用 ARM 内核只当"司机"，不代表真机驱动；
- `-device ramfb` 提供 `/dev/fb0`、`virtio-tablet` 提供触摸事件，足以调通程序逻辑；
- QEMU 用的 `.cpio.gz` 不能直接刷入 recovery。真机测试需要带内核和 fbconsole 的 `out/linux-phase1.img`。

### Phase 1 与同机型 Linux 移植的区别

对照 [v168-ci 快照](https://github.com/kesry-mobile/v168-ci/tree/99908d8e6c17a5d7155bb2487c0149a201c15a82)：两库原厂 zImage（含 DTB）的 SHA-256 均为 `661f69a3ce46d2599ee08a7f0ba5a0bc614cf41bf0ca9a82c59de16063d96130`。
本库直接在 `0x40008000` 启动原厂 3.18.19 ARM32 内核和 BusyBox。对方的 [构建流程](https://github.com/kesry-mobile/v168-ci/blob/99908d8e6c17a5d7155bb2487c0149a201c15a82/.github/workflows/build.yml) 在 `0x40200000` 启动 zimage64，再切到 ARM64 主线内核和配套设备树。两者都保留原厂 LK。不能只改加载地址或换上 arm64 用户态。

本库的 [`/init`](../tools/linux/overlay/init) 先挂载 proc/sysfs，再初始化 `/dev`。若 devtmpfs 不可用，使用 tmpfs、mdev 和 sysfs 设备号创建设备节点。此前缺少 fb0 会导致演示程序退出；现在 PID 1 保持运行，演示程序在收到触摸事件前就绘制首帧。左上角连点两次会结束演示并清屏。上述逻辑只涉及 Linux Phase 1；TWRP 和 OrangeFox 使用各自的 init。

从 GitHub Actions 的 **Build Linux Phase 1** 下载 `linux-phase1`，解压后在产物的 `out/` 下运行 `shasum -a 256 -c SHA256SUMS`。本地重打时，把产物中的 `tools/linux/bin/fbconsole` 复制到仓库同名位置，运行 `sh tools/linux/build_phase1_initramfs.sh`。缺少该程序时只生成 QEMU 包并移除旧真机镜像，避免误用。

### L2 · 真机零写入（把已刷的 TWRP 当测试容器）

TWRP 的 adb shell 是 root，能直接在真机上跑 ARM32 程序、读触摸和探测帧缓冲——**不写任何分区**：

```sh
# 手机进 TWRP 后:
sh tools/dev/push_test.sh run tools/linux/bin/fbconsole --info  # 枚举显示与输入设备
sh tools/dev/push_test.sh run tools/linux/bin/fbconsole --demo  # 测试首帧和触摸
sh tools/dev/push_test.sh getevent                       # 真实触摸事件流
sh tools/dev/push_test.sh fbinfo                         # 帧缓冲节点探测
sh tools/dev/push_test.sh shell                          # 交互 shell
```

能验证什么：
- ARM32 二进制兼容性、系统调用、busybox 工具链；
- **真实触摸**（`/dev/input/eventX`，evdev 允许多个读者，与 TWRP 互不干扰）；
- **真实屏幕**：`/dev/graphics/fb0` 的 FBIOGET_VSCREENINFO / 直接写像素（TWRP 只在自己刷新时重绘，静态图案会停留，按一下键恢复 UI）；
- 背光/电量/温度等 sysfs 探测。

### L3 · 真机全流程（仅里程碑刷一次）

以下操作会覆盖当前 recovery，若镜像不能启动，可能失去原有恢复环境。请先备份、确认能进入 fastboot 并有可用的恢复镜像，再决定是否执行：

```sh
fastboot flash recovery out/linux-phase1.img
fastboot oem reboot-recovery
```

> 附：本机 LK 的 fastboot 命令表（实测自 `firmware/stock/lk.bin`）只有
> `download/erase/flash/getvar/oem/reboot-bootloader`，**没有 `boot:`**，
> 因此不存在 `fastboot boot` 免刷启动，L3 必须写 recovery 分区（写入量可忽略）。

## 2. Phase 2 的零写入终局架构

Linux rootfs 放 **SD 卡**（或 `/data`），recovery 分区里只放几乎不变的 initramfs 引导器：

- 改应用/配置 → 拔卡插电脑改文件，eMMC 零写入；
- 改引导逻辑 → 才需要刷 recovery；
- 真机调用户态时也可以先在 TWRP shell 里 `chroot` 跑 rootfs（不写 eMMC）。

## 3. 建议节奏

1. 日常改代码：L1（QEMU）跑通；
2. 需要真机确认：L2（TWRP 容器）验证输入/显示/二进制；
3. 里程碑：L3 刷 recovery 一次性验证完整引导链。
