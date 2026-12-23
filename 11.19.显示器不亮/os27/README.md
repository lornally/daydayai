# os27 专用（不要和 os15 的共享脚本混用）

os27 = Mac Studio (M1 Max)，三块屏：WSM `C3273IUY`、PHL 438P1、MSI PS341WU。

## 2026-11-28 关键发现：黑屏可以用整机睡眠→完整唤醒恢复

WSM 卡死时的状态：DDC 全部失败，CG 里只剩一个空壳（无 EDID、无模式），
软件接回 / 软件拔插 / HiDPI↔1x / 显示睡眠 全部无效。

**有效恢复：整机睡眠 → 完整唤醒。** 已验证一次：

- `pmset sleepnow` 进入 Sleep；
- DarkWake 之后用 `caffeinate -u -t 10` 触发 FullWake（只 DarkWake 不够，显示器不会亮）；
- 唤醒后 WSM 自动重新枚举，DDC 读到 50，布局和窗口都不受影响。

命令：

```bash
fix-wescom-os27 --sleep-wake     # 自动做上面的睡眠+唤醒并验证 DDC
fix-wescom-os27                  # 只读诊断
fix-wescom-os27 --save           # 保存当前布局
fix-wescom-os27 --restore        # 恢复布局（WSM 黑屏时拒绝执行）
```

## 2026-12-21 Letv LS3228UH 黑屏（已纳入看护 + 自动修复）

现象：Letv 黑屏，但 Mac 侧指标全部“正常”——CG online/active、`screencapture` 有完整桌面、
IORegistry 的 DP 状态 HPD High / HBR3 8.1Gbps / 4 lane / Active=Yes（与正常的 L32J1 一致）、
DDC 亮度/对比度/standby/input 都能读。DCP 日志显示开机时它 `Already set to timingID: 60`、
跳过了完整 modeset（正常启动路径是 `set_mode` + `shutdown_link_gated` + `completeLink`）。

**唯一可观测差异**：DDC `input`（VCP 0x60）与 `input-alt`（VCP 0xF4）不一致：
黑屏时 `input=8`、`input-alt=80`；整机睡眠→完整唤醒后两者都=`8`。另外 `input=8`
是这块屏厂商自定义的有信号输入值，不是“不存在的 DP3”（正常工作的 L32J1 读 50、WSM 读 17）。

**恢复**：`fix-wescom-os27 --sleep-wake`（整机睡眠→完整唤醒复位 DCP；已验证恢复，
布局不变，应用不退出）。

**看护** `wescom-watchdog-os27` 现在同时看两块屏：

- **WSM**：保持原逻辑——只读 DDC；卡死时唯一动作是用 `wescom-dpfix off` 把黑屏移出桌面，
  让窗口退回可用屏，然后通知。不会改分辨率/布局/主屏。
- **Letv**：开机后检查一轮 + 每次亮屏后检查 5 分钟。`input` 与 `input-alt` 不一致
  （或 DDC 读不到）连续 3 次判为异常，**自动执行 `fix-wescom-os27 --sleep-wake`** 修复；
  修复后 10 分钟内不再重复自动睡眠。Letv 未连接/断电时只记日志、不自动修复。
  黑屏时 `input-alt` 会在 `8 / 0 / 无回复` 之间抖动（2026-12-23 复证实测），单个 ok
  不清零异常计数，需连续 2 次 ok 才算恢复。该检测基于 2026-12-21 的实测；
  若以后黑屏但 `input`/`input-alt` 完全正常，看护可能识别不到，手动执行
  `fix-wescom-os27 --sleep-wake` 即可。

**2026-12-23 复发**：11:35:59 亮屏后 Letv 黑屏，看护于 11:38:54 连续 3 次异常触发
自动 sleep-wake，11:39:16 修复完成，恢复后 DDC 亮度 80、`input=8`、`input-alt=8`。

## 安装

```bash
./install-os27.sh
```

会把本目录的脚本装到 `~/.local/bin/`，并让本机旧名字 `fix-wescom` / `wescom-watchdog`
也指向 os27 版本；os15 的共享脚本保持原样，不要在 os27 上运行它们。

看护已包含 Letv 检测与自动修复（见上文）；手动诊断 `fix-wescom-os27` 会同时报告 WSM 和 Letv。
