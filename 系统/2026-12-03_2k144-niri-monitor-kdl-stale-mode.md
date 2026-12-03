# 换 2K 144Hz 显示器后 niri 仍跑 60Hz：monitor.kdl 残留旧模式

> 日期：2026-12-03 · 环境：Arch Linux + niri 26.04 (Wayland) · 硬件：Stargate TF-G270 27" 2560×1440 · 状态：✅ 已解决
> 一句话结论：`~/.config/niri/monitor.kdl` 里还写着旧显示器的 `mode "1920x1080@99.930"`，新屏没有该模式，niri 静默回退到 preferred 60Hz。

## 现象

换了一台 2560×1440 27" 显示器（接 HDMI），系统能正常显示，但 niri 跑在 60Hz，`niri msg outputs` 里 HDMI-A-1 的模式只有 60Hz 实际生效。用户想要 144Hz。

## 根因

`~/.config/niri/monitor.kdl` 是旧显示器时代写的：

```kdl
output "HDMI-A-1" {
    mode "1920x1080@99.930"
    scale 1.0
}
```

niri 按名称匹配输出后，尝试设置指定 mode；新显示器没有 1920x1080@99.930 这个模式，niri 不报错，直接回退到 EDID preferred mode（2K@60）。所以「144Hz 开不出来」不是显卡/线材问题，是配置残留。

## 修复

1. 先确认显示器能力：

```bash
niri msg outputs                    # 看 Current mode 和 Available modes
edid-decode /sys/class/drm/card0-HDMI-A-1/edid   # 看 DTD 里有哪些刷新率
```

EDID 里确认有 60/100/120/144Hz 四个 1440p 时序（144Hz pixel clock 581.65MHz）。

2. 临时切换验证：

```bash
export NIRI_SOCKET=/run/user/1000/niri.wayland-1.761.sock
niri msg output HDMI-A-1 mode "2560x1440@144.001"
```

3. 持久化到 config：

```kdl
output "HDMI-A-1" {
    mode "2560x1440@144.001"
    scale 1.0
}
```

## 验证

- `niri msg outputs` 显示 `Current mode: 2560x1440 @ 144.001 Hz`
- 屏幕无闪屏/黑屏

## 教训

- 换显示器后先清掉 `monitor.kdl` 里写死的 `mode`，或改成按输出自动匹配；残留的无效 mode 会被静默忽略并回退，不报错，很容易误判为「不支持高刷」。
- 1440p@144 8bpc RGB 约 17.4Gbps，HDMI 2.0 的 18Gbps 刚好够用；同一模式下不要开 10bit/HDR，会超带宽导致闪屏或黑屏。
- 线材必须是 HDMI 2.0 认证线，否则间歇黑屏先怀疑线。
- niri 的 IPC socket 名会随会话变化（`/run/user/1000/niri.wayland-1.<pid>.sock`），脚本里别写死，`ls /run/user/1000/niri.wayland-*` 现查。
