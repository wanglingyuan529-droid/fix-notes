# niri 总览背景板仍是静态壁纸：layer-rule 的 place-within-backdrop 决定谁进背景板

> 日期：2026-12-07 · 环境：Arch Linux + niri 26.04 (Wayland) + Noctalia 5.6.0 静态壁纸 + we-layerd v0.2.11（Wallpaper Engine 原生运行时）· 状态：✅ 已解决
> 一句话结论：niri 总览的背景板只渲染带 `place-within-backdrop true` 层规则的 background 表面，其他背景表面跟着工作区缩放、只出现在缩略图里；给 we-layerd 的 `wallpaper-engine-renderer` 补上同款 layer-rule 后，背景板与缩略图都变成动态壁纸。

## 现象

用 we-layerd 跑 Wallpaper Engine 场景壁纸（动态），正常桌面显示没问题。但按 Win+Tab 进 niri 总览时：

- 背景板（工作区缩略图之外的大片区域）显示的仍是 **Noctalia 静态壁纸**（V家-二次元 Miku 特写，1:1 铺满、不随缩放）；
- 每个工作区缩略图内部显示的是 **动态壁纸**（明月场景）。

即同一块屏幕，总览内外两种壁纸并存。

## 根因

niri 把 background 层的 layer surface 分成两类绘制，分类依据是 layer-rule 里的 `place-within-backdrop`：

1. **带 `place-within-backdrop true` 的表面**：绘制在“背景板”上，铺满整屏、不随工作区缩放。总览打开时它就是缩略图后面那一层。
2. **不带该规则的表面**：按普通背景处理，“跟着工作区走”（niri 源码注释原话：*Background and bottom layers move together with the workspaces.*），因此只出现在各工作区缩略图里。

niri 渲染时按 `for_backdrop` 分两批遍历（`src/niri.rs`，`for for_backdrop in [false, true]`），过滤条件：

```rust
// fn layers_in_render_order(..., for_backdrop: bool)
if for_backdrop != mapped.place_within_backdrop() {
    return None;
}
```

本机 `~/.config/niri/rules.kdl` 当时只给静态壁纸配了这条规则：

```kdl
layer-rule {
    match namespace="^noctalia-wallpaper*"
    place-within-backdrop true
}

layer-rule {
    match namespace="^mpvpaper$"
    place-within-backdrop true
}
```

we-layerd 的层表面 namespace 是 `wallpaper-engine-renderer`，没有对应规则，所以只画在缩略图里。

附带冷知识：`overview { backdrop-color }` 的 alpha 会被 niri 强制改成 1（源码 `backdrop_color[3] = 1.;`），这个底色只有在没有任何背景板表面时才会露出来——所以“总览背景板颜色改了没效果”不是配置没生效。

## 修复

在 `~/.config/niri/rules.kdl` 给 we-layerd 的 namespace 补一条 layer-rule（和静态壁纸、mpvpaper 同级）：

```kdl
// we-layerd（Wallpaper Engine 原生运行时）的渲染表面：与静态壁纸一样画进总览背景板
layer-rule {
    match namespace="^wallpaper-engine-renderer$"
    place-within-backdrop true
}
```

改前先备份（`cp rules.kdl /tmp/rules.kdl.bak`），改后校验：

```bash
niri validate -c ~/.config/niri/config.kdl
```

**关键步骤**：层规则是在 surface map（创建）时生效的，改完规则必须让 we-layerd 重建表面，否则看到的还是旧行为：

```bash
export NIRI_SOCKET=/run/user/1000/niri.wayland-*.sock   # 以 ls /run/user/1000/niri.wayland-* 实际文件为准
~/apps/we-layerd.AppImage --cli ctl stop
sleep 2
setsid nohup ~/apps/we-layerd.AppImage --cli run --config ~/.config/we-layerd/config.toml >>/tmp/we-layerd-run.log 2>&1 &
```

## 验证

1. 两个背景表面都在：

```bash
niri msg layers | grep -i wallpaper
#   Namespace: "noctalia-wallpaper"
#   Namespace: "wallpaper-engine-renderer"
```

2. 打开总览截图（Win+Tab 或 `niri msg action toggle-overview`）：背景板显示动态壁纸，缩略图里窗口照常缩放，内外一致。
3. 副作用（可接受、通常是想要的）：壁纸不再随工作区横向滚动一起移动。

## 教训

- niri 的“总览背景板”和工作区背景不是同一套渲染路径；壁纸不跟着进总览，先查 layer-rule 的 `place-within-backdrop`，而不是怀疑壁纸进程没渲染。
- layer-rule 按 namespace 匹配，换一个壁纸运行时（mpvpaper → we-layerd）就得补一条；`niri msg layers` 是拿准 namespace 的最快手段。
- 层规则只在 surface map 时生效，改配置后必须重启对应的渲染进程；只改 rules.kdl 不够。
- 给动态壁纸表面加背景板规则后，静态壁纸仍垫在最底层（多层叠加），停止动态壁纸会自然回落到静态壁纸，不需要额外处理。
