# 系统

系统安装、磁盘分区、引导、双系统相关排障。
| 日期 | 主题 | 一句话结论 |
|---|---|---|
| 2026-09-08 | [Arch + Win11 双系统安装（ext4 缩容踩坑）](2026-09-08_arch-win11-dualboot-ext4-shrink.md) | resize2fs 用 GiB、parted 用十进制 GB，缩容顺序不能反且每步要验证 |
| 2026-09-09 | [GLava 圆形频谱 · Hyprland 配置与排障全程](2026-09-09_glava-hyprland-visualizer.md) | 自定义波形 shader + hyprwinwrap 垫底桌面层 + 音频源切换要重启；Hyprland Lua 配置改前备份、整文件写 |
| 2026-09-08 | [蓝牙耳机 DM02 突然连不上](2026-09-08_bluetooth-dm02-reconnect.md) | 被 remove 过的设备必须重新扫描发现+配对，别急着怀疑扫描/内核坏了 |
| 2026-09-10 | [fcitx5 5.1 主题不生效（配置文件格式变更）](2026-09-10_fcitx5-theme-not-applied.md) | 5.1.x 的 classicui.conf 改扁平键值、无 [Appearance] 段；用 D-Bus SetConfig 让 fcitx5 自己写盘最稳 |
| 2026-09-16 | [双系统蓝牙冲突：Windows 用过耳机后 Linux 连不上](2026-09-16_bluetooth-dualboot-linkkey.md) | 双系统各存一份 link key、耳机端只认最后配对的那份；重配兜底、共享 key 治本，但改 Windows 注册表前必须先确认是「重启」而非快速启动关机，否则 hive 脏会写坏注册表 |
| 2026-10-13 | [卸载 KDE Plasma 与 Hyprland：五个会把系统搞坏的坑](2026-10-13_kde-hyprland-removal-five-pitfalls.md) | `-Rns plasma-meta` 会连带删掉 `pipewire-pulse` 导致系统静默无声；虚拟依赖要先 `--asexplicit` 指定提供者 |
| 2026-10-13 | [卸载 waybar 误伤共享依赖：壁纸快捷键、下拉终端、剪贴板历史集体失效](2026-10-13_waybar-removal-broke-shared-deps.md) | `-Rns` 前必须 `--print` 看级联清单；旧组件的依赖可能被新环境复用，先反查反向依赖 |
| 2026-10-13 | [快捷键绑定的程序从未安装：nautilus 缺失导致 Mod+E 无反应](2026-10-13_nautilus-missing-mod-e-dead.md) | niri 的 `spawn` 失败是静默的；快捷键没反应先手工执行绑定命令 |
| 2026-10-15 | [重启 logind 毁掉整个图形会话](2026-10-15_logind-restart-killed-session.md) | `systemctl restart systemd-logind` 会销毁该用户所有会话；配置类改动不需要重启服务，验证优先用只读接口 |
| 2026-10-15 | [所有 Mod 快捷键集体失效：Win 键被键盘硬件锁定](2026-10-15_win-key-locked-diagnosis.md) | 所有 Mod 组合键同时失效时先怀疑修饰键没发出来；`evtest` 抓原始事件流是唯一可靠判据，检查顺序要从硬件往配置走 |
| 2026-10-17 | [pkill -f 把自己杀了](2026-10-17_pkill-self-match-killed-own-shell.md) | `pkill -f` 匹配完整命令行，调用者自身命令行含该串就会自杀；改用 `[y]ay` 方括号技巧或先 `pgrep` 取 PID 再 kill；破坏性操作与善后清理别绑在同一条命令 |
| 日期 | 主题 | 一句话结论 |
|---|---|---|
| 2026-09-08 | [Arch + Win11 双系统安装（ext4 缩容踩坑）](2026-09-08_arch-win11-dualboot-ext4-shrink.md) | resize2fs 用 GiB、parted 用十进制 GB，缩容顺序不能反且每步要验证 |
| 2026-09-09 | [GLava 圆形频谱 · Hyprland 配置与排障全程](2026-09-09_glava-hyprland-visualizer.md) | 自定义波形 shader + hyprwinwrap 垫底桌面层 + 音频源切换要重启；Hyprland Lua 配置改前备份、整文件写 |
| 2026-09-08 | [蓝牙耳机 DM02 突然连不上](2026-09-08_bluetooth-dm02-reconnect.md) | 被 remove 过的设备必须重新扫描发现+配对，别急着怀疑扫描/内核坏了 |
| 2026-09-10 | [fcitx5 5.1 主题不生效（配置文件格式变更）](2026-09-10_fcitx5-theme-not-applied.md) | 5.1.x 的 classicui.conf 改扁平键值、无 [Appearance] 段；用 D-Bus SetConfig 让 fcitx5 自己写盘最稳 |
| 2026-09-16 | [双系统蓝牙冲突：Windows 用过耳机后 Linux 连不上](2026-09-16_bluetooth-dualboot-linkkey.md) | 双系统各存一份 link key、耳机端只认最后配对的那份；重配兜底、共享 key 治本，但改 Windows 注册表前必须先确认是「重启」而非快速启动关机，否则 hive 脏会写坏注册表 |
| 2026-10-13 | [卸载 KDE Plasma 与 Hyprland：五个会把系统搞坏的坑](2026-10-13_kde-hyprland-removal-five-pitfalls.md) | `-Rns plasma-meta` 会连带删掉 `pipewire-pulse` 导致系统静默无声；虚拟依赖要先 `--asexplicit` 指定提供者 |
| 2026-10-13 | [卸载 waybar 误伤共享依赖：壁纸快捷键、下拉终端、剪贴板历史集体失效](2026-10-13_waybar-removal-broke-shared-deps.md) | `-Rns` 前必须 `--print` 看级联清单；旧组件的依赖可能被新环境复用，先反查反向依赖 |
| 2026-10-13 | [快捷键绑定的程序从未安装：nautilus 缺失导致 Mod+E 无反应](2026-10-13_nautilus-missing-mod-e-dead.md) | niri 的 `spawn` 失败是静默的；快捷键没反应先手工执行绑定命令 |
| 2026-10-15 | [重启 logind 毁掉整个图形会话](2026-10-15_logind-restart-killed-session.md) | `systemctl restart systemd-logind` 会销毁该用户所有会话；配置类改动不需要重启服务，验证优先用只读接口 |
| 2026-10-15 | [所有 Mod 快捷键集体失效：Win 键被键盘硬件锁定](2026-10-15_win-key-locked-diagnosis.md) | 所有 Mod 组合键同时失效时先怀疑修饰键没发出来；`evtest` 抓原始事件流是唯一可靠判据，检查顺序要从硬件往配置走 |
| 2026-10-17 | [pkill -f 把自己杀了](2026-10-17_pkill-self-match-killed-own-shell.md) | `pkill -f` 匹配完整命令行，调用者自身命令行含该串就会自杀；改用 `[y]ay` 方括号技巧或先 `pgrep` 取 PID 再 kill；破坏性操作与善后清理别绑在同一条命令 |
| 2026-12-03 | [换 2K 144Hz 显示器后 niri 仍跑 60Hz：monitor.kdl 残留旧模式](2026-12-03_2k144-niri-monitor-kdl-stale-mode.md) | `~/.config/niri/monitor.kdl` 里还写着旧显示器的 `mode "1920x1080@99.930"`，新屏没有该模式，niri 静默回退到 preferred 60Hz。 |
| 2026-12-03 | [GRUB 菜单里没有 Windows：os-prober 缺失 + BootNext 绕路](2026-12-03_grub-no-windows-chainloader.md) | 没装 os-prober，grub.cfg 里只有 `31_efi_bootnext` 生成的「设置 BootNext 再重启」条目，不是直接引导项；补一条 chainloader 直连即可。 |
| 2026-12-03 | [RX 580 矿卡 BIOS 导致风扇狂转：DPM 锁死 + 风扇曲线异常](2026-12-03_rx580-mining-bios-fan-dpm.md) | 卡刷的是矿卡 VBIOS（WEIKENG/YT 2020-04-28），空闲也锁 sclk 1284MHz / mclk 1750MHz 功耗 70W，风扇曲线在 48℃ 就拉满；用 hwmon 手动 PWM 曲线接管风扇后从 3400+ RPM 降到约 1780 RPM。 |
| 2026-12-03 | [开机慢 81 秒：一个 USB 设备枚举失败拖死 initrd](2026-12-03_usb-enumeration-81s-boot.md) | USB 端口 1-3 上一个全速设备反复枚举超时（error -110/-71/-62），内核重试 5 轮耗掉 80 秒，占 initrd 总耗时 81.1s 的绝大部分。 |
| 日期 | 主题 | 一句话结论 |
|---|---|---|
| 2026-09-08 | [Arch + Win11 双系统安装（ext4 缩容踩坑）](2026-09-08_arch-win11-dualboot-ext4-shrink.md) | resize2fs 用 GiB、parted 用十进制 GB，缩容顺序不能反且每步要验证 |
| 2026-09-09 | [GLava 圆形频谱 · Hyprland 配置与排障全程](2026-09-09_glava-hyprland-visualizer.md) | 自定义波形 shader + hyprwinwrap 垫底桌面层 + 音频源切换要重启；Hyprland Lua 配置改前备份、整文件写 |
| 2026-09-08 | [蓝牙耳机 DM02 突然连不上](2026-09-08_bluetooth-dm02-reconnect.md) | 被 remove 过的设备必须重新扫描发现+配对，别急着怀疑扫描/内核坏了 |
| 2026-09-10 | [fcitx5 5.1 主题不生效（配置文件格式变更）](2026-09-10_fcitx5-theme-not-applied.md) | 5.1.x 的 classicui.conf 改扁平键值、无 [Appearance] 段；用 D-Bus SetConfig 让 fcitx5 自己写盘最稳 |
| 2026-09-16 | [双系统蓝牙冲突：Windows 用过耳机后 Linux 连不上](2026-09-16_bluetooth-dualboot-linkkey.md) | 双系统各存一份 link key、耳机端只认最后配对的那份；重配兜底、共享 key 治本，但改 Windows 注册表前必须先确认是「重启」而非快速启动关机，否则 hive 脏会写坏注册表 |
| 2026-10-13 | [卸载 KDE Plasma 与 Hyprland：五个会把系统搞坏的坑](2026-10-13_kde-hyprland-removal-five-pitfalls.md) | `-Rns plasma-meta` 会连带删掉 `pipewire-pulse` 导致系统静默无声；虚拟依赖要先 `--asexplicit` 指定提供者 |
| 2026-10-13 | [卸载 waybar 误伤共享依赖：壁纸快捷键、下拉终端、剪贴板历史集体失效](2026-10-13_waybar-removal-broke-shared-deps.md) | `-Rns` 前必须 `--print` 看级联清单；旧组件的依赖可能被新环境复用，先反查反向依赖 |
| 2026-10-13 | [快捷键绑定的程序从未安装：nautilus 缺失导致 Mod+E 无反应](2026-10-13_nautilus-missing-mod-e-dead.md) | niri 的 `spawn` 失败是静默的；快捷键没反应先手工执行绑定命令 |
| 2026-10-15 | [重启 logind 毁掉整个图形会话](2026-10-15_logind-restart-killed-session.md) | `systemctl restart systemd-logind` 会销毁该用户所有会话；配置类改动不需要重启服务，验证优先用只读接口 |
| 2026-10-15 | [所有 Mod 快捷键集体失效：Win 键被键盘硬件锁定](2026-10-15_win-key-locked-diagnosis.md) | 所有 Mod 组合键同时失效时先怀疑修饰键没发出来；`evtest` 抓原始事件流是唯一可靠判据，检查顺序要从硬件往配置走 |
| 2026-10-17 | [pkill -f 把自己杀了](2026-10-17_pkill-self-match-killed-own-shell.md) | `pkill -f` 匹配完整命令行，调用者自身命令行含该串就会自杀；改用 `[y]ay` 方括号技巧或先 `pgrep` 取 PID 再 kill；破坏性操作与善后清理别绑在同一条命令 |
| 2026-09-08 | [Arch + Win11 双系统安装（ext4 缩容踩坑）](2026-09-08_arch-win11-dualboot-ext4-shrink.md) | resize2fs 用 GiB、parted 用十进制 GB，缩容顺序不能反且每步要验证 |
| 2026-09-09 | [GLava 圆形频谱 · Hyprland 配置与排障全程](2026-09-09_glava-hyprland-visualizer.md) | 自定义波形 shader + hyprwinwrap 垫底桌面层 + 音频源切换要重启；Hyprland Lua 配置改前备份、整文件写 |
| 2026-09-08 | [蓝牙耳机 DM02 突然连不上](2026-09-08_bluetooth-dm02-reconnect.md) | 被 remove 过的设备必须重新扫描发现+配对，别急着怀疑扫描/内核坏了 |
| 2026-09-10 | [fcitx5 5.1 主题不生效（配置文件格式变更）](2026-09-10_fcitx5-theme-not-applied.md) | 5.1.x 的 classicui.conf 改扁平键值、无 [Appearance] 段；用 D-Bus SetConfig 让 fcitx5 自己写盘最稳 |
| 2026-09-16 | [双系统蓝牙冲突：Windows 用过耳机后 Linux 连不上](2026-09-16_bluetooth-dualboot-linkkey.md) | 双系统各存一份 link key、耳机端只认最后配对的那份；重配兜底、共享 key 治本，但改 Windows 注册表前必须先确认是「重启」而非快速启动关机，否则 hive 脏会写坏注册表 |
| 2026-10-13 | [卸载 KDE Plasma 与 Hyprland：五个会把系统搞坏的坑](2026-10-13_kde-hyprland-removal-five-pitfalls.md) | `-Rns plasma-meta` 会连带删掉 `pipewire-pulse` 导致系统静默无声；虚拟依赖要先 `--asexplicit` 指定提供者 |
| 2026-10-13 | [卸载 waybar 误伤共享依赖：壁纸快捷键、下拉终端、剪贴板历史集体失效](2026-10-13_waybar-removal-broke-shared-deps.md) | `-Rns` 前必须 `--print` 看级联清单；旧组件的依赖可能被新环境复用，先反查反向依赖 |
| 2026-10-13 | [快捷键绑定的程序从未安装：nautilus 缺失导致 Mod+E 无反应](2026-10-13_nautilus-missing-mod-e-dead.md) | niri 的 `spawn` 失败是静默的；快捷键没反应先手工执行绑定命令 |
| 2026-10-15 | [重启 logind 毁掉整个图形会话](2026-10-15_logind-restart-killed-session.md) | `systemctl restart systemd-logind` 会销毁该用户所有会话；配置类改动不需要重启服务，验证优先用只读接口 |
| 2026-10-15 | [所有 Mod 快捷键集体失效：Win 键被键盘硬件锁定](2026-10-15_win-key-locked-diagnosis.md) | 所有 Mod 组合键同时失效时先怀疑修饰键没发出来；`evtest` 抓原始事件流是唯一可靠判据，检查顺序要从硬件往配置走 |
| 2026-10-17 | [pkill -f 把自己杀了](2026-10-17_pkill-self-match-killed-own-shell.md) | `pkill -f` 匹配完整命令行，调用者自身命令行含该串就会自杀；改用 `[y]ay` 方括号技巧或先 `pgrep` 取 PID 再 kill；破坏性操作与善后清理别绑在同一条命令 |
| 2026-12-03 | [换 2K 144Hz 显示器后 niri 仍跑 60Hz：monitor.kdl 残留旧模式](2026-12-03_2k144-niri-monitor-kdl-stale-mode.md) | `~/.config/niri/monitor.kdl` 里还写着旧显示器的 `mode "1920x1080@99.930"`，新屏没有该模式，niri 静默回退到 preferred 60Hz。 |
| 2026-12-03 | [GRUB 菜单里没有 Windows：os-prober 缺失 + BootNext 绕路](2026-12-03_grub-no-windows-chainloader.md) | 没装 os-prober，grub.cfg 里只有 `31_efi_bootnext` 生成的「设置 BootNext 再重启」条目，不是直接引导项；补一条 chainloader 直连即可。 |
| 2026-12-03 | [RX 580 矿卡 BIOS 导致风扇狂转：DPM 锁死 + 风扇曲线异常](2026-12-03_rx580-mining-bios-fan-dpm.md) | 卡刷的是矿卡 VBIOS（WEIKENG/YT 2020-04-28），空闲也锁 sclk 1284MHz / mclk 1750MHz 功耗 70W，风扇曲线在 48℃ 就拉满；用 hwmon 手动 PWM 曲线接管风扇后从 3400+ RPM 降到约 1780 RPM。 |
| 2026-12-03 | [开机慢 81 秒：一个 USB 设备枚举失败拖死 initrd](2026-12-03_usb-enumeration-81s-boot.md) | USB 端口 1-3 上一个全速设备反复枚举超时（error -110/-71/-62），内核重试 5 轮耗掉 80 秒，占 initrd 总耗时 81.1s 的绝大部分。 |
| 2026-12-07 | [niri 总览背景板仍是静态壁纸：layer-rule 的 place-within-backdrop 决定谁进背景板](2026-12-07_niri-overview-backdrop-layer-rule.md) | niri 总览的背景板只渲染带 `place-within-backdrop true` 层规则的 background 表面，其他背景表面跟着工作区缩放、只出现在缩略图里；给 we-layerd 的 `wallpaper-engine-renderer` 补上同款 layer-rule 后，背景板与缩略图都变成动态壁纸。 |

| 日期 | 主题 | 一句话结论 |
|---|---|---|
| 2026-09-08 | [Arch + Win11 双系统安装（ext4 缩容踩坑）](2026-09-08_arch-win11-dualboot-ext4-shrink.md) | resize2fs 用 GiB、parted 用十进制 GB，缩容顺序不能反且每步要验证 |
| 2026-09-09 | [GLava 圆形频谱 · Hyprland 配置与排障全程](2026-09-09_glava-hyprland-visualizer.md) | 自定义波形 shader + hyprwinwrap 垫底桌面层 + 音频源切换要重启；Hyprland Lua 配置改前备份、整文件写 |
| 2026-09-08 | [蓝牙耳机 DM02 突然连不上](2026-09-08_bluetooth-dm02-reconnect.md) | 被 remove 过的设备必须重新扫描发现+配对，别急着怀疑扫描/内核坏了 |
| 2026-09-10 | [fcitx5 5.1 主题不生效（配置文件格式变更）](2026-09-10_fcitx5-theme-not-applied.md) | 5.1.x 的 classicui.conf 改扁平键值、无 [Appearance] 段；用 D-Bus SetConfig 让 fcitx5 自己写盘最稳 |
| 2026-09-16 | [双系统蓝牙冲突：Windows 用过耳机后 Linux 连不上](2026-09-16_bluetooth-dualboot-linkkey.md) | 双系统各存一份 link key、耳机端只认最后配对的那份；重配兜底、共享 key 治本，但改 Windows 注册表前必须先确认是「重启」而非快速启动关机，否则 hive 脏会写坏注册表 |
| 2026-10-13 | [卸载 KDE Plasma 与 Hyprland：五个会把系统搞坏的坑](2026-10-13_kde-hyprland-removal-five-pitfalls.md) | `-Rns plasma-meta` 会连带删掉 `pipewire-pulse` 导致系统静默无声；虚拟依赖要先 `--asexplicit` 指定提供者 |
| 2026-10-13 | [卸载 waybar 误伤共享依赖：壁纸快捷键、下拉终端、剪贴板历史集体失效](2026-10-13_waybar-removal-broke-shared-deps.md) | `-Rns` 前必须 `--print` 看级联清单；旧组件的依赖可能被新环境复用，先反查反向依赖 |
| 2026-10-13 | [快捷键绑定的程序从未安装：nautilus 缺失导致 Mod+E 无反应](2026-10-13_nautilus-missing-mod-e-dead.md) | niri 的 `spawn` 失败是静默的；快捷键没反应先手工执行绑定命令 |
| 2026-10-15 | [重启 logind 毁掉整个图形会话](2026-10-15_logind-restart-killed-session.md) | `systemctl restart systemd-logind` 会销毁该用户所有会话；配置类改动不需要重启服务，验证优先用只读接口 |
| 2026-10-15 | [所有 Mod 快捷键集体失效：Win 键被键盘硬件锁定](2026-10-15_win-key-locked-diagnosis.md) | 所有 Mod 组合键同时失效时先怀疑修饰键没发出来；`evtest` 抓原始事件流是唯一可靠判据，检查顺序要从硬件往配置走 |
| 2026-10-17 | [pkill -f 把自己杀了](2026-10-17_pkill-self-match-killed-own-shell.md) | `pkill -f` 匹配完整命令行，调用者自身命令行含该串就会自杀；改用 `[y]ay` 方括号技巧或先 `pgrep` 取 PID 再 kill；破坏性操作与善后清理别绑在同一条命令 |
| 2026-09-08 | [Arch + Win11 双系统安装（ext4 缩容踩坑）](2026-09-08_arch-win11-dualboot-ext4-shrink.md) | resize2fs 用 GiB、parted 用十进制 GB，缩容顺序不能反且每步要验证 |
| 2026-09-09 | [GLava 圆形频谱 · Hyprland 配置与排障全程](2026-09-09_glava-hyprland-visualizer.md) | 自定义波形 shader + hyprwinwrap 垫底桌面层 + 音频源切换要重启；Hyprland Lua 配置改前备份、整文件写 |
| 2026-09-08 | [蓝牙耳机 DM02 突然连不上](2026-09-08_bluetooth-dm02-reconnect.md) | 被 remove 过的设备必须重新扫描发现+配对，别急着怀疑扫描/内核坏了 |
| 2026-09-10 | [fcitx5 5.1 主题不生效（配置文件格式变更）](2026-09-10_fcitx5-theme-not-applied.md) | 5.1.x 的 classicui.conf 改扁平键值、无 [Appearance] 段；用 D-Bus SetConfig 让 fcitx5 自己写盘最稳 |
| 2026-09-16 | [双系统蓝牙冲突：Windows 用过耳机后 Linux 连不上](2026-09-16_bluetooth-dualboot-linkkey.md) | 双系统各存一份 link key、耳机端只认最后配对的那份；重配兜底、共享 key 治本，但改 Windows 注册表前必须先确认是「重启」而非快速启动关机，否则 hive 脏会写坏注册表 |
| 2026-10-13 | [卸载 KDE Plasma 与 Hyprland：五个会把系统搞坏的坑](2026-10-13_kde-hyprland-removal-five-pitfalls.md) | `-Rns plasma-meta` 会连带删掉 `pipewire-pulse` 导致系统静默无声；虚拟依赖要先 `--asexplicit` 指定提供者 |
| 2026-10-13 | [卸载 waybar 误伤共享依赖：壁纸快捷键、下拉终端、剪贴板历史集体失效](2026-10-13_waybar-removal-broke-shared-deps.md) | `-Rns` 前必须 `--print` 看级联清单；旧组件的依赖可能被新环境复用，先反查反向依赖 |
| 2026-10-13 | [快捷键绑定的程序从未安装：nautilus 缺失导致 Mod+E 无反应](2026-10-13_nautilus-missing-mod-e-dead.md) | niri 的 `spawn` 失败是静默的；快捷键没反应先手工执行绑定命令 |
| 2026-10-15 | [重启 logind 毁掉整个图形会话](2026-10-15_logind-restart-killed-session.md) | `systemctl restart systemd-logind` 会销毁该用户所有会话；配置类改动不需要重启服务，验证优先用只读接口 |
| 2026-10-15 | [所有 Mod 快捷键集体失效：Win 键被键盘硬件锁定](2026-10-15_win-key-locked-diagnosis.md) | 所有 Mod 组合键同时失效时先怀疑修饰键没发出来；`evtest` 抓原始事件流是唯一可靠判据，检查顺序要从硬件往配置走 |
| 2026-10-17 | [pkill -f 把自己杀了](2026-10-17_pkill-self-match-killed-own-shell.md) | `pkill -f` 匹配完整命令行，调用者自身命令行含该串就会自杀；改用 `[y]ay` 方括号技巧或先 `pgrep` 取 PID 再 kill；破坏性操作与善后清理别绑在同一条命令 |
| 2026-12-03 | [换 2K 144Hz 显示器后 niri 仍跑 60Hz：monitor.kdl 残留旧模式](2026-12-03_2k144-niri-monitor-kdl-stale-mode.md) | `~/.config/niri/monitor.kdl` 里还写着旧显示器的 `mode "1920x1080@99.930"`，新屏没有该模式，niri 静默回退到 preferred 60Hz。 |
| 2026-12-03 | [GRUB 菜单里没有 Windows：os-prober 缺失 + BootNext 绕路](2026-12-03_grub-no-windows-chainloader.md) | 没装 os-prober，grub.cfg 里只有 `31_efi_bootnext` 生成的「设置 BootNext 再重启」条目，不是直接引导项；补一条 chainloader 直连即可。 |
| 2026-12-03 | [RX 580 矿卡 BIOS 导致风扇狂转：DPM 锁死 + 风扇曲线异常](2026-12-03_rx580-mining-bios-fan-dpm.md) | 卡刷的是矿卡 VBIOS（WEIKENG/YT 2020-04-28），空闲也锁 sclk 1284MHz / mclk 1750MHz 功耗 70W，风扇曲线在 48℃ 就拉满；用 hwmon 手动 PWM 曲线接管风扇后从 3400+ RPM 降到约 1780 RPM。 |
| 2026-12-03 | [开机慢 81 秒：一个 USB 设备枚举失败拖死 initrd](2026-12-03_usb-enumeration-81s-boot.md) | USB 端口 1-3 上一个全速设备反复枚举超时（error -110/-71/-62），内核重试 5 轮耗掉 80 秒，占 initrd 总耗时 81.1s 的绝大部分。 |
| 2026-09-08 | [Arch + Win11 双系统安装（ext4 缩容踩坑）](2026-09-08_arch-win11-dualboot-ext4-shrink.md) | resize2fs 用 GiB、parted 用十进制 GB，缩容顺序不能反且每步要验证 |
| 2026-09-09 | [GLava 圆形频谱 · Hyprland 配置与排障全程](2026-09-09_glava-hyprland-visualizer.md) | 自定义波形 shader + hyprwinwrap 垫底桌面层 + 音频源切换要重启；Hyprland Lua 配置改前备份、整文件写 |
| 2026-09-08 | [蓝牙耳机 DM02 突然连不上](2026-09-08_bluetooth-dm02-reconnect.md) | 被 remove 过的设备必须重新扫描发现+配对，别急着怀疑扫描/内核坏了 |
| 2026-09-10 | [fcitx5 5.1 主题不生效（配置文件格式变更）](2026-09-10_fcitx5-theme-not-applied.md) | 5.1.x 的 classicui.conf 改扁平键值、无 [Appearance] 段；用 D-Bus SetConfig 让 fcitx5 自己写盘最稳 |
| 2026-09-16 | [双系统蓝牙冲突：Windows 用过耳机后 Linux 连不上](2026-09-16_bluetooth-dualboot-linkkey.md) | 双系统各存一份 link key、耳机端只认最后配对的那份；重配兜底、共享 key 治本，但改 Windows 注册表前必须先确认是「重启」而非快速启动关机，否则 hive 脏会写坏注册表 |
| 2026-10-13 | [卸载 KDE Plasma 与 Hyprland：五个会把系统搞坏的坑](2026-10-13_kde-hyprland-removal-five-pitfalls.md) | `-Rns plasma-meta` 会连带删掉 `pipewire-pulse` 导致系统静默无声；虚拟依赖要先 `--asexplicit` 指定提供者 |
| 2026-10-13 | [卸载 waybar 误伤共享依赖：壁纸快捷键、下拉终端、剪贴板历史集体失效](2026-10-13_waybar-removal-broke-shared-deps.md) | `-Rns` 前必须 `--print` 看级联清单；旧组件的依赖可能被新环境复用，先反查反向依赖 |
| 2026-10-13 | [快捷键绑定的程序从未安装：nautilus 缺失导致 Mod+E 无反应](2026-10-13_nautilus-missing-mod-e-dead.md) | niri 的 `spawn` 失败是静默的；快捷键没反应先手工执行绑定命令 |
| 2026-10-15 | [重启 logind 毁掉整个图形会话](2026-10-15_logind-restart-killed-session.md) | `systemctl restart systemd-logind` 会销毁该用户所有会话；配置类改动不需要重启服务，验证优先用只读接口 |
| 2026-10-15 | [所有 Mod 快捷键集体失效：Win 键被键盘硬件锁定](2026-10-15_win-key-locked-diagnosis.md) | 所有 Mod 组合键同时失效时先怀疑修饰键没发出来；`evtest` 抓原始事件流是唯一可靠判据，检查顺序要从硬件往配置走 |
| 2026-10-17 | [pkill -f 把自己杀了](2026-10-17_pkill-self-match-killed-own-shell.md) | `pkill -f` 匹配完整命令行，调用者自身命令行含该串就会自杀；改用 `[y]ay` 方括号技巧或先 `pgrep` 取 PID 再 kill；破坏性操作与善后清理别绑在同一条命令 |
| 2026-09-08 | [Arch + Win11 双系统安装（ext4 缩容踩坑）](2026-09-08_arch-win11-dualboot-ext4-shrink.md) | resize2fs 用 GiB、parted 用十进制 GB，缩容顺序不能反且每步要验证 |
| 2026-09-09 | [GLava 圆形频谱 · Hyprland 配置与排障全程](2026-09-09_glava-hyprland-visualizer.md) | 自定义波形 shader + hyprwinwrap 垫底桌面层 + 音频源切换要重启；Hyprland Lua 配置改前备份、整文件写 |
| 2026-09-08 | [蓝牙耳机 DM02 突然连不上](2026-09-08_bluetooth-dm02-reconnect.md) | 被 remove 过的设备必须重新扫描发现+配对，别急着怀疑扫描/内核坏了 |
| 2026-09-10 | [fcitx5 5.1 主题不生效（配置文件格式变更）](2026-09-10_fcitx5-theme-not-applied.md) | 5.1.x 的 classicui.conf 改扁平键值、无 [Appearance] 段；用 D-Bus SetConfig 让 fcitx5 自己写盘最稳 |
| 2026-09-16 | [双系统蓝牙冲突：Windows 用过耳机后 Linux 连不上](2026-09-16_bluetooth-dualboot-linkkey.md) | 双系统各存一份 link key、耳机端只认最后配对的那份；重配兜底、共享 key 治本，但改 Windows 注册表前必须先确认是「重启」而非快速启动关机，否则 hive 脏会写坏注册表 |
| 2026-10-13 | [卸载 KDE Plasma 与 Hyprland：五个会把系统搞坏的坑](2026-10-13_kde-hyprland-removal-five-pitfalls.md) | `-Rns plasma-meta` 会连带删掉 `pipewire-pulse` 导致系统静默无声；虚拟依赖要先 `--asexplicit` 指定提供者 |
| 2026-10-13 | [卸载 waybar 误伤共享依赖：壁纸快捷键、下拉终端、剪贴板历史集体失效](2026-10-13_waybar-removal-broke-shared-deps.md) | `-Rns` 前必须 `--print` 看级联清单；旧组件的依赖可能被新环境复用，先反查反向依赖 |
| 2026-10-13 | [快捷键绑定的程序从未安装：nautilus 缺失导致 Mod+E 无反应](2026-10-13_nautilus-missing-mod-e-dead.md) | niri 的 `spawn` 失败是静默的；快捷键没反应先手工执行绑定命令 |
| 2026-10-15 | [重启 logind 毁掉整个图形会话](2026-10-15_logind-restart-killed-session.md) | `systemctl restart systemd-logind` 会销毁该用户所有会话；配置类改动不需要重启服务，验证优先用只读接口 |
| 2026-10-15 | [所有 Mod 快捷键集体失效：Win 键被键盘硬件锁定](2026-10-15_win-key-locked-diagnosis.md) | 所有 Mod 组合键同时失效时先怀疑修饰键没发出来；`evtest` 抓原始事件流是唯一可靠判据，检查顺序要从硬件往配置走 |
| 2026-10-17 | [pkill -f 把自己杀了](2026-10-17_pkill-self-match-killed-own-shell.md) | `pkill -f` 匹配完整命令行，调用者自身命令行含该串就会自杀；改用 `[y]ay` 方括号技巧或先 `pgrep` 取 PID 再 kill；破坏性操作与善后清理别绑在同一条命令 |
| 2026-12-03 | [换 2K 144Hz 显示器后 niri 仍跑 60Hz：monitor.kdl 残留旧模式](2026-12-03_2k144-niri-monitor-kdl-stale-mode.md) | `~/.config/niri/monitor.kdl` 里还写着旧显示器的 `mode "1920x1080@99.930"`，新屏没有该模式，niri 静默回退到 preferred 60Hz。 |
| 2026-12-03 | [GRUB 菜单里没有 Windows：os-prober 缺失 + BootNext 绕路](2026-12-03_grub-no-windows-chainloader.md) | 没装 os-prober，grub.cfg 里只有 `31_efi_bootnext` 生成的「设置 BootNext 再重启」条目，不是直接引导项；补一条 chainloader 直连即可。 |
| 2026-12-03 | [RX 580 矿卡 BIOS 导致风扇狂转：DPM 锁死 + 风扇曲线异常](2026-12-03_rx580-mining-bios-fan-dpm.md) | 卡刷的是矿卡 VBIOS（WEIKENG/YT 2020-04-28），空闲也锁 sclk 1284MHz / mclk 1750MHz 功耗 70W，风扇曲线在 48℃ 就拉满；用 hwmon 手动 PWM 曲线接管风扇后从 3400+ RPM 降到约 1780 RPM。 |
| 2026-12-03 | [开机慢 81 秒：一个 USB 设备枚举失败拖死 initrd](2026-12-03_usb-enumeration-81s-boot.md) | USB 端口 1-3 上一个全速设备反复枚举超时（error -110/-71/-62），内核重试 5 轮耗掉 80 秒，占 initrd 总耗时 81.1s 的绝大部分。 |
| 2026-12-07 | [niri 总览背景板仍是静态壁纸：layer-rule 的 place-within-backdrop 决定谁进背景板](2026-12-07_niri-overview-backdrop-layer-rule.md) | niri 总览的背景板只渲染带 `place-within-backdrop true` 层规则的 background 表面，其他背景表面跟着工作区缩放、只出现在缩略图里；给 we-layerd 的 `wallpaper-engine-renderer` 补上同款 layer-rule 后，背景板与缩略图都变成动态壁纸。 |
| 2026-12-10 | [FlClash 在 niri(Wayland) 下打不开 / 窗口能显示但点不动：Flutter Impeller 把 GTK 主线程锁死在 GPU fence](2026-12-10_flclash-niri-wayland-impeller-hang.md) | FlClash 的 Flutter Impeller OpenGLES 在后端提交帧后卡在 `drm_syncobj_array_wait_timeout`，把 GTK 主线程拖进 futex 死锁——窗口照常绘制、数字照常跳，但输入和关闭请求全部不处理；同时它占着单实例锁与 D-Bus 名，重复启动会等 25 秒 D-Bus 超时报 `Failed to register: Timeout was reached`。在 AppRun 里强制 `GDK_BACKEND=x11` 走 XWayland 即恢复。 |
