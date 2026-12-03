# GRUB 菜单里没有 Windows：os-prober 缺失 + BootNext 绕路

> 日期：2026-12-03 · 环境：Arch Linux + Windows 双系统（GPT/UEFI） · 状态：✅ 已解决
> 一句话结论：没装 os-prober，grub.cfg 里只有 `31_efi_bootnext` 生成的「设置 BootNext 再重启」条目，不是直接引导项；补一条 chainloader 直连即可。

## 现象

开机只能默认进 Arch Linux，切换不到 Windows。用户以为「GRUB 没了」。

## 根因

排查下来 GRUB 本身完好：

```bash
efibootmgr
# BootCurrent: 0002 (GRUB)
# BootOrder: 0002,0000,0003,0001   ← GRUB 在第一位，Windows 在 0000
```

问题出在 grub.cfg 的条目生成：

1. **os-prober 未安装**，且 `GRUB_DISABLE_OS_PROBER` 默认禁用探测，所以没有标准的 `Windows Boot Manager (on /dev/sdb1)` 条目。
2. grub.cfg 里唯一的 Windows 项来自 `31_efi_bootnext`，动作是「写 EFI BootNext → 重启」，绕一圈且名字不直观，很容易以为没有 Windows 入口。
3. `GRUB_TIMEOUT=5`，菜单一闪而过；换 2K 显示器后 GRUB 在 UEFI GOP 阶段还可能因分辨率不匹配黑屏（`GRUB_GFXMODE=auto` 时）。

Windows 的 EFI 分区本身是完整的：`/dev/sdb1`（UUID `C643-54F4`）里 `EFI/Microsoft/Boot/bootmgfw.efi` 和 `BCD` 都在。

## 修复

在 `/etc/grub.d/40_custom` 里加直接 chainload 条目（不经过 BootNext、不重启）：

```sh
menuentry "Windows Boot Manager (直接引导 /dev/sdb1)" --class windows --class os {
    insmod part_gpt
    insmod fat
    search --no-floppy --fs-uuid --set=root C643-54F4
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}
```

同时调整 `/etc/default/grub`：

```conf
GRUB_TIMEOUT=10
GRUB_GFXMODE=1920x1080,auto
```

重新生成：

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

## 验证

- `grub-mkconfig` 输出里出现自定义 menuentry（无 Windows 时 40_custom 也会原样保留）
- 重启后 10 秒内可见菜单，选「Windows Boot Manager (直接引导 /dev/sdb1)」直接进 Windows
- `efibootmgr -v` 里 GRUB 仍是 BootOrder 第一

## 教训

- GRUB 里「没有 Windows」先分两种情况查：①ESP 里 bootmgfw.efi 在不在；②grub.cfg 里条目是怎么生成的。EFI 文件在 ≠ 菜单有直接条目。
- os-prober 在 Arch 上默认不装，`grub-mkconfig` 不会自动找 Windows；想要自动条目录 `pacman -S os-prober` 并设 `GRUB_DISABLE_OS_PROBER=false`。
- `31_efi_bootnext` 的「BootNext + reboot」方式能进 Windows，但每次都要重启，体验差；chainloader 直连是更干净的做法。
- 换高分屏后 GRUB 黑屏不要急着判定引导损坏：先按 Esc/方向键看菜单是否其实在，再限制 `GRUB_GFXMODE` 或改 `GRUB_TERMINAL`。
- 双系统务必在 Windows 里关闭「快速启动」，避免 NTFS 分区被锁定。
