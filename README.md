# Tesla T10 解锁 60 SM（Windows / UEFI）

把 Tesla T10 的 SM 从原厂 56 提到 60（+4 SM，+7.1%）。易失性 fuse-shadow 解锁，**断电即失效**，每次开机都要重跑。

## 效果

| 项 | 原厂 | 解锁后 |
|---|---|---|
| SM 数量 | 56 | **60** |
| 计算能力 | cc 7.5 | cc 7.5（不变） |
| 显存 | 16384 MiB | 16384 MiB（不变） |
| SM 频率上限 | 1590 MHz | 1590 MHz（不变） |
| 功耗墙 | 150 W | 150 W（不变） |
| VBIOS | 90.02.41.00.01 | 90.02.41.00.01（不变，不刷写） |

只改 SM 数量，其余全部与原厂一致。

**不是 70 SM，而且这是硬件限制不是驱动限制。** T10 的 `STATUS_OPT_GPC 0x21c1c` 读出 `0x2`，即 GPC1 是**整块缺陷硅片**。它的 TPC 缺陷字只盖住 TPC0（`DEFECTIVE = DISABLE_CP = 0x1`），其余 5 个 TPC 读起来像"干净可开"，所以只看 `disable & ~(DEFECTIVE|DISABLE_CP)` 会误判成可以开到 70 SM。整块启用缺陷 GPC 后 Windows 驱动在 `RmInitAdapter` 阶段拒绝该拓扑，随即 PF FLR 清掉解锁（实测 `full`/`sm`/`gpc`/`gpctpc` 在旧逻辑下全部 Code 43）。

现在工具会读 `STATUS_OPT_GPC`，带缺陷位的 GPC 在 GPC 级和 TPC 级都被跳过，**不可能再打开缺陷块**。安全可开量就是 GPC0.TPC0 + GPC2.TPC0 两个 TPC：56 → 60 SM。

## 适用条件

- 显卡必须是 **Tesla T10**，PCI ID `10de:1e37`。其他卡（含 Tesla T4，`10de:1eb8`）会直接 `GPU_NOT_FOUND GPU_WRITES=0` 退出，不写任何寄存器。
- 显存 **16384 MiB**（WPR 几何按 16 GiB 硬编码）。
- 主板支持 UEFI 启动，**Secure Boot 必须关闭**（EFI 应用未签名）。
- 驱动实测 `621.14`（Windows 11）。其他版本未验证。

已在 Gigabyte B660M AORUS ELITE DDR4 + i7-14790F 上验证通过。**其他主板 / CPU 未测试**——本包不保证在别的硬件上一定能跑通。

Windows 设备管理器里这张卡会显示成 `NVIDIA Tesla T4`，这是驱动的通用命名，实际是 T10。

## 文件清单

```
EFI\BOOT\BOOTX64.EFI            419328 B  ← 实际启动的就是它
EFI\40HX\cmp40-unlock-full.efi  419328 B  ← 同一文件的备份
EFI\40HX\GEN3.CFG               18 B      CMP40HX_GEN3_V1=1
EFI\40HX\GEN3SUB.CFG            22 B      CMP40HX_GEN3SUB_V1=sm
EFI\40HX\LOGS\                  空目录，运行时写日志用
probe_sm.py                     验证脚本
```

`BOOTX64.EFI` SHA256：`00fa7f421d5d0f6fdffae7b0efc7b821abefce38f8f78dd2ce5e7faf37f4f38a`

## 安装

1. 准备一个 U 盘，格式化成 **FAT32**。
2. 把 `EFI` 整个目录复制到 U 盘根目录，保持目录结构。
3. 重启，按主板的启动菜单键（常见 F12 / F11 / F8 / Esc），选 U 盘启动。
4. 屏幕会滚动一串日志，最后出现 `CMPUNLOCKER: HANDOFF_READY Full` 然后自动进 Windows。

**两个 CFG 文件不能漏。** 缺 `GEN3.CFG` 时程序默认开启 gen3 阶段，缺 `GEN3SUB.CFG` 时默认 `Scope::Full`。`Full` 包含 GPC + TPC + TTU 全套，是实测通过的配置；缺陷 GPC 由代码按 `STATUS_OPT_GPC` 自动屏蔽，不依赖 scope 取值。

## 验证

进 Windows 后确认：

```
nvidia-smi -L
```

应能看到 `GPU 1: Tesla T10`。再用 CUDA API 读真实 SM 数：

```
python probe_sm.py
```

预期输出 `dev N: Tesla T10 | SM=60 | cc=7.5`。需要 `nvcuda.dll`（装了 NVIDIA 驱动就有），不需要 PyTorch。

## 失败时怎么办

如果屏幕停住并显示：

```
CMPUNLOCKER: FAILURE_PARKED ... GPU_ATTEMPTED=1
Power off physically. Do not continue Windows or retry this boot.
```

这是**设计行为**，不是死机。程序在解锁中途失败时会 `cli; hlt` 停住，避免带着半解锁状态交接给 Windows。**必须物理断电**（长按电源键 10–15 秒，最好拔电源线），再重新上电。热重启无效。

如果 Windows 里 T10 落 Code 43（日志里会看到 `GPU recovery action changed from 0x0 (None) to 0x1 (PF FLR)`），先看日志的 `GEN3_SHADOWS ... sgpc=` 字段：正常应为 `sgpc=2`（GPC1 被识别为缺陷块并跳过）。若 `sgpc=0` 且 `sms=70`，说明跑的是旧版 EFI，换成 SHA256 `00fa7f42...` 这一版。

## 排障

| 现象 | 原因 |
|---|---|
| `GPU_NOT_FOUND GPU_WRITES=0` | 卡不是 T10（`10de:1e37`），或显存不是 16 GiB |
| 启动后直接进 Windows，日志没跑 | U 盘不是 FAT32，或 BIOS 启动顺序没选到 U 盘 |
| `FWSEC_ROM parse failed` | 卡上 VBIOS 的 FWSEC 描述符版本不是 2 |
| Code 43 + PF FLR | EFI 是旧版（未按 `STATUS_OPT_GPC` 屏蔽缺陷 GPC），日志里 `sgpc=0` 且 `sms=70` |
| `0xc0000221` / 镜像校验失败 | 与本工具无关，是系统或硬件问题 |

每次运行会在 `EFI\40HX\LOGS\` 写一个 `Lxxxxxxx.LOG`，里面有完整的寄存器回读记录。

## 风险说明

- 这是易失性 fuse-shadow 写入，**不刷写 VBIOS，不改 OTP**，断电后恢复原厂 56 SM。
- 工具只开 `disable & ~(DEFECTIVE | DISABLE_CP)` 且所在 GPC 的 `STATUS_OPT_GPC` 位为 0 的 TPC。**缺陷硅片不会被启用**，因此不会像旧版那样触发 PF FLR。
- 工具只操作 `10de:1e37` 这一个 PCI 设备，同机其他显卡不受影响（已在 4070 SUPER 共存下验证）。
- 整机性能提升有限（+7.1% SM），主要是让原本被 binning 关掉的 SM 能用上。

## 后续想追 70 SM

**在这张卡上不建议尝试。** 70 SM 需要整块启用 GPC1，而 GPC1 的 `STATUS_OPT_GPC` 位为 1，属于缺陷硅片。Linux + open-kernel-modules 路径同样不该开——驱动版本不是问题，硅片本身是问题。刷 Titan RTX VBIOS 风险最高（需要那 16 个 SM 物理存在且完好，未验证）。

CUDA 层面解锁不了：SM 数量是 RM 在 `RmInitAdapter` 时按 fuse shadow 建表，CUDA API 只能读不能写。
