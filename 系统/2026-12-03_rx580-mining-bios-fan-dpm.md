# RX 580 矿卡 BIOS 导致风扇狂转：DPM 锁死 + 风扇曲线异常

> 日期：2026-12-03 · 环境：Arch Linux + AMD RX 580 2048SP (Polaris 10, amdgpu) · 状态：✅ 已解决
> 一句话结论：卡刷的是矿卡 VBIOS（WEIKENG/YT 2020-04-28），空闲也锁 sclk 1284MHz / mclk 1750MHz 功耗 70W，风扇曲线在 48℃ 就拉满；用 hwmon 手动 PWM 曲线接管风扇后从 3400+ RPM 降到约 1780 RPM。

## 现象

换显示器后显卡风扇一直猛转，接近满速（3429~3452 RPM，上限 3500），但 GPU 温度只有 48℃。用户以为是 144Hz 导致。

## 根因

1. **VBIOS 是矿卡固件**：

```bash
strings /sys/bus/pci/devices/0000:01:00.0/rom | head
# POLARIS20
# D00033 Polaris20 XL A1 GDDR5 256Mx32 8GB 300e/400m
# WEIKENG_POLARIS20_D00033_YT_GD5_25632_UPI200428MIC\config.h
```

`WEIKENG` + `YT` + `config.h` + 2020-04-28 的日期，是典型的挖矿定制 BIOS，不是蓝宝石/迪兰/讯景原厂固件。

2. **DPM 电源管理被锁死**：`gpu_busy_percent=0` 时仍 `sclk=1284MHz`（最高档 P7）、`mclk=1750MHz`（最高档 P2），PPT ~70W。切到 60Hz 也一样，说明与刷新率无关，是 BIOS 删掉了低功耗 DPM 档。`echo low > power_dpm_force_performance_level` 能写进去，但最低档仍只到 P6 1209MHz / P2 1750MHz，降不下来。

3. **风扇曲线异常**：`pwm1_enable=2`（BIOS 自动曲线）时，48℃ 就给 27%~100% 的 PWM 来回跳，所以风扇在 2000~3400 RPM 剧烈波动。

关键验证：手动接管有效——

```bash
echo 1 > .../hwmon/hwmon2/pwm1_enable   # 切手动
echo 58 > .../hwmon/hwmon2/pwm1         # 约 23%
# 风扇立刻从 3450 RPM 降到 1339 RPM，温度仍 48℃
```

## 修复

写一个 systemd 服务，按 GPU 温度线性控制 PWM（绕过 BIOS 自动曲线）：

`/usr/local/bin/gpu-fan-curve.sh`：

```bash
#!/usr/bin/env bash
set -u
PIDEV="0000:01:00.0"
HW=$(ls -d /sys/bus/pci/devices/$PIDEV/hwmon/hwmon* 2>/dev/null | head -1)
[ -z "$HW" ] && exit 1
PWM="$HW/pwm1"; EN="$HW/pwm1_enable"; TMP="$HW/temp1_input"
cleanup() { echo 2 > "$EN" 2>/dev/null; }   # 退出交还 BIOS
trap cleanup EXIT INT TERM
echo 1 > "$EN" || exit 1
while :; do
    t=$(cat "$TMP" 2>/dev/null) || { sleep 2; continue; }
    t=$((t/1000))
    if   [ "$t" -lt 53 ]; then p=64    # 25%
    elif [ "$t" -lt 58 ]; then p=82    # 32%
    elif [ "$t" -lt 62 ]; then p=107   # 42%
    elif [ "$t" -lt 68 ]; then p=140   # 55%
    elif [ "$t" -lt 73 ]; then p=179   # 70%
    elif [ "$t" -lt 78 ]; then p=217   # 85%
    else                       p=255   # 100%
    fi
    echo "$p" > "$PWM" 2>/dev/null
    sleep 2
done
```

systemd 单元 `gpu-fan-curve.service`：`ExecStart=/usr/local/bin/gpu-fan-curve.sh`、`Restart=always`、`WantedBy=multi-user.target`。

## 验证

- 服务 `enabled/active`：`systemctl status gpu-fan-curve`
- 风扇从 3400+ RPM 降到 **1774~1778 RPM**，温度稳定在 **54℃**（crit 94℃）
- 功耗仍 70W 左右（BIOS 锁 DPM 无法避免，但散热余量充足）

## 教训

- 二手 RX 580 2048SP 大概率是矿卡，BIOS 被改过：DPM 低功耗档被删、风扇曲线激进、功耗偏高。先 `strings rom` 看 VBIOS 标识再下结论。
- amdgpu 风扇三件套：`pwm1_enable`（0/1=手动，2=BIOS 自动）、`pwm1`（0-255）、`fan1_input`（RPM）；`pwm1_enable=2` 时的异常曲线只能靠手动接管解决。
- 判断「风扇狂转」先看温度：48℃ 还满转一定是曲线/控制问题，不是散热不够。
- 想根治只能刷回原厂 VBIOS，但无核显的机器（如 i3-10100F）刷坏只能盲刷/备用卡救砖，风险高；手动风扇曲线是低风险且立竿见影的方案。
- 高刷（144Hz）会让显存带宽需求上升，但本机测试切 60Hz 后 DPM 依然锁最高档，所以不要把「风扇转」简单归因于刷新率。
