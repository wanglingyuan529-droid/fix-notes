# 开机慢 81 秒：一个 USB 设备枚举失败拖死 initrd

> 日期：2026-12-03 · 环境：Arch Linux (systemd-initrd) · 状态：✅ 已定位，待物理排查
> 一句话结论：USB 端口 1-3 上一个全速设备反复枚举超时（error -110/-71/-62），内核重试 5 轮耗掉 80 秒，占 initrd 总耗时 81.1s 的绝大部分。

## 现象

`systemd-analyze` 总耗时 2min5.6s：

```
firmware 21.9s + loader 6.2s + kernel 4.3s + initrd 81.1s + userspace 11.9s
```

桌面进得慢，用户感觉「启动很久」。

## 根因

`dmesg -T` 里 USB 枚举连续报错：

```
19:38:00 usb 1-3: new full-speed USB device number 2 using xhci_hcd
19:38:16 usb 1-3: device descriptor read/64, error -110
19:38:32 usb 1-3: device descriptor read/64, error -110
19:38:47 usb 1-3: device descriptor read/64, error -110
19:39:03 usb 1-3: device descriptor read/64, error -110, attempt power cycle
19:39:09 usb 1-3: Device not responding to setup address
19:39:09 usb 1-3: device not accepting address 4, error -71
19:39:20 usb 1-3: device not accepting address 5, error -62
19:39:20 usb usb1-port3: unable to enumerate USB device
```

- `-110` = ETIMEDOUT（超时）
- `-71` = EPROTO（协议错误）
- `-62` = ETIME（无响应）

内核每轮枚举等 16 秒、重试 5 轮，从 19:38:00 到 19:39:20 正好 80 秒。这个设备是**全速（12Mbps）**设备，且枚举失败后从 `/sys` 消失（`lsusb` 看不到它），但物理上仍插在端口 1-3。

## 修复

1. 列出该端口的所有 USB 设备，确认接的是什么：

```bash
lsusb -t
sudo dmesg | grep "usb 1-3"
```

2. 逐个拔插物理设备定位：重点怀疑显示器 USB hub 上行线、无线鼠标接收器（12Mbps 全速设备常见）、键盘、USB 集线器。
3. 定位后拔掉、换口或换线；若设备本身故障直接更换。

## 验证

修复后重启：

```bash
systemd-analyze
systemd-analyze blame
sudo dmesg -T | grep -E "usb 1-3|error -110"
```

initrd 时间应从 81s 回落到个位数秒。

## 教训

- 开机慢先分层看：`systemd-analyze` 拆出 firmware/loader/kernel/initrd/userspace，再 `systemd-analyze blame` 看 userspace 明细，进不了这一步的问题看 `dmesg -T`。
- USB 枚举超时会串行阻塞 initrd 的 device 等待，单设备最坏能拖 80s+，比任何 userspace 服务都狠。
- 看到 `error -110/-71/-62` 三连基本可以断定是设备/线材/端口问题，不是内核配置。
- 同一个 USB 设备在枚举失败后会从 `/sys` 消失，所以「`lsusb` 里没有异常设备」不能排除它，要结合 dmesg 的端口号定位。
