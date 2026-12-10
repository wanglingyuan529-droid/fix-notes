# FlClash 在 niri(Wayland) 下打不开 / 窗口能显示但点不动：Flutter Impeller 把 GTK 主线程锁死在 GPU fence

> 日期：2026-12-10 · 环境：Arch Linux + niri 26.04 (Wayland) + XWayland + Noctalia 托盘 + AMD RX 580 (Polaris) + Mesa radeonsi + FlClash（Flutter/Impeller 打包 AppRun）· 状态：✅ 已解决
> 一句话结论：FlClash 的 Flutter Impeller OpenGLES 在后端提交帧后卡在 `drm_syncobj_array_wait_timeout`，把 GTK 主线程拖进 futex 死锁——窗口照常绘制、数字照常跳，但输入和关闭请求全部不处理；同时它占着单实例锁与 D-Bus 名，重复启动会等 25 秒 D-Bus 超时报 `Failed to register: Timeout was reached`。在 AppRun 里强制 `GDK_BACKEND=x11` 走 XWayland 即恢复。

## 现象

命令行执行 `flclash` 等待约 25 秒后报错退出：

```text
Failed to register: Timeout was reached
```

shell 提示符显示耗时 `in 25s42ms`。用启动器（super 键）搜索 FlClash 点开同样卡住。事后看进程：

- `pgrep -af FlClash` 有残留进程，但 `niri msg windows` 里**没有** FlClash 窗口；
- 偶尔窗口能出现（截图能看到完整「仪表盘」界面，运行时长、上传下载数字都在刷新），但**任何按钮都点不动**，鼠标点击无反应，连 `Mod+Q`（niri 关闭窗口）也关不掉；
- 只能 `kill -9`。

## 根因

分两层，第一层是表象、第二层是根：

**1）表象：单实例锁 + D-Bus 注册超时**

FlClash 用 `~/.local/share/com.follow.clash/FlClash.lock` 加 D-Bus 名 `com.follow.clash` 做单实例。卡死的旧进程仍持有这两样，新实例在注册阶段等待，25 秒正是 **D-Bus 默认调用超时**，与 `25s42ms` 完全对上。

**2）根因：Impeller 渲染线程卡 GPU fence，GTK 主线程 futex 死锁**

卡死进程的线程状态：

```bash
# 坏状态：主线程 futex 死锁
cat /proc/<pid>/task/<pid>/wchan        # futex_do_wait
cat /proc/<pid>/task/<pid>/wchan        # 启动瞬间则是 drm_syncobj_array_wait_timeout
# 健康状态应为：poll_schedule_timeout.constprop.0（GTK 事件循环）
```

Flutter 的 raster 线程和平台线程是分开的：**raster 还能继续把已排队的帧画出来（所以界面在动），但平台线程卡死后输入事件、窗口关闭请求都不再处理**。这就是"看得到界面、点不动、关不掉"的原因。

Impeller 日志可确认渲染后端：

```text
[IMPORTANT:flutter/shell/platform/embedder/embedder_surface_gl_impeller.cc(127)] Using the Impeller rendering backend (OpenGLESSDF).
```

本机是 AMD RX 580（Polaris）+ Mesa radeonsi，Wayland 路径下 Impeller 的 GL 提交后等 dmabuf/syncobj fence 一直不返回。内核日志里**没有** amdgpu reset/hang 记录，所以不是掉卡，是用户态渲染路径的兼容问题。改走 XWayland（X11 的 DRI3 路径）不经过这个死锁点。

**无损健康探针**（不用杀进程就能判断 GUI 活没活）：

```bash
busctl --user call com.follow.clash /com/follow/clash/window/1 org.gtk.Actions List
# 卡死：Call failed: Connection timed out（约 25s）
# 健康：as 0，0.003s 返回
```

`Peer.Ping` 会走 GDBus worker 线程，**卡死时也能通**，不能用它判断——必须用需要主线程处理的 `org.gtk.Actions` 接口。

## 修复

在启动入口强制 GDK 走 X11。FlClash 的所有入口（命令行 `~/.local/bin/flclash`、desktop、启动器）最终都 exec `~/.local/opt/flclash/AppRun`，改这里一处即可：

```bash
cp AppRun AppRun.bak-$(date +%Y%m%d)
```

在 `AppRun` 的 `exec ./FlClash "$@"` 之前加：

```bash
# niri(Wayland) 下 Flutter Impeller 渲染会让主线程死锁（窗口能显示但点不动、关不掉）
if [ -z "${GDK_BACKEND:-}" ] && [ -n "${DISPLAY:-}" ]; then
  export GDK_BACKEND=x11
fi
```

然后清理卡死状态并重启：

```bash
kill -9 <卡死PID>
for p in $(pgrep -f '^/home/iris/.local/opt/flclash/FlClashCore'); do kill -9 "$p"; done
rm -f ~/.local/share/com.follow.clash/FlClash.lock
setsid nohup ~/.local/bin/flclash >/tmp/flclash-start.log 2>&1 &
```

（`pkill -f FlClash` 会匹配到调用者自己的命令行而自杀，必须按 PID 精确杀，见另一篇 `pkill-self-match-killed-own-shell`。）

## 验证

```bash
P=$(pgrep -x FlClash | head -1)
tr '\0' '\n' < /proc/$P/environ | grep GDK_BACKEND        # GDK_BACKEND=x11
cat /proc/$P/task/$P/wchan                                # poll_schedule_timeout...
busctl --user call com.follow.clash /com/follow/clash/window/1 org.gtk.Actions List   # as 0，毫秒级
ss -lntp | grep 7890                                      # LISTEN，FlClashCore 持有
curl -s -m 8 -x http://127.0.0.1:7890 -o /dev/null -w '%{http_code}\n' https://www.google.com   # 200
```

另外实测：

- `niri msg windows` 能看到 `Title: "FlClash" / App ID: "Com.follow.clash"`（XWayland 下 app id 首字母会变大写）；
- 用 XTest 注入点击左侧导航「代理」，页面成功从仪表盘切到节点列表，证明输入链路正常；
- `kill -TERM <pid>` 能优雅退出（说明 `Mod+Q` 也恢复可用）。

## 教训

- **"窗口显示正常、数字还在跳"不等于 GUI 活着**。Flutter 的 raster 与平台线程分离，判断死活要看主线程 `wchan` 和需要主线程响应的 D-Bus 接口，不要看截图。
- 25 秒这个数字是线索：D-Bus 默认调用超时就是 25s，凡是"刚好 25 秒"的报错，先往单实例/D-Bus 注册方向想。
- `Peer.Ping` 通不代表进程健康（GDBus worker 线程代答）；用 `org.gtk.Actions` 这类必须主线程处理的接口做探针。
- niri 的 XWayland 有一个独立坐标系：**X root 只有窗口大小（本机 1262×1382），不是全屏 2560×1440**。用 XTest 注入点击时坐标要减掉窗口在屏幕上的偏移，否则会点在 XWayland 根窗口的空白处、怎么点都没反应。
- 升级/重装 FlClash 会覆盖 `AppRun`，补丁需重打；备份文件 `AppRun.bak-20261210` 留在安装目录里。
- 该修复只解决 GUI；`FlClashHelperService` 未运行（`/run/flclash/helper.sock` 不存在）时「虚拟网卡 / TUN 模式」不可用，系统代理与规则模式不受影响。
