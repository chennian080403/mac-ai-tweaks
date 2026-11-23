# 给 AI：在 Mac 菜单栏显示 CPU/GPU 温度和负载

目标：用 Stats（开源菜单栏监控，github.com/exelban/stats）在菜单栏显示 CPU 负载、GPU 负载、CPU 温度、GPU 温度，简洁，而且确实看得见。

## 0. 没装 Stats 就先装

`brew install --cask stats`；没有 brew 就去 GitHub Releases 下 dmg 拖进「应用程序」。**装完先手动打开一次**，走完欢迎页、看到菜单栏出现图标，`eu.exelban.Stats` 这份设置才会生成，之后才能改。首次打开被系统拦就右键 → 打开。

## 1. 先查清对方电脑

| 要弄清 | 怎么查 |
|---|---|
| 芯片 | `sysctl -n machdep.cpu.brand_string`（Apple M 系列和 Intel 的温度项名字不同） |
| 系统版本 | `sw_vers -productVersion` |
| 有没有装 Stats、什么版本 | `defaults read /Applications/Stats.app/Contents/Info.plist CFBundleShortVersionString` |
| 现有设置 | `defaults read eu.exelban.Stats`（先 `defaults export eu.exelban.Stats ~/Desktop/Stats设置备份.plist` 留底） |
| 是不是刘海屏、菜单栏挤不挤 | 屏宽（点）：`osascript -e 'tell application "Finder" to get bounds of window of desktop'` 的第 3 个数；截菜单栏 `screencapture -x -R 0,0,<屏宽>,26 menubar.png` 自己看。终端要有「屏幕录制」权限，否则截出来是空图 |
| 用户除了温度和负载，还要不要内存、网速、磁盘 | 问用户 |

## 2. 核心原理

- **Stats 的设置全在 `eu.exelban.Stats` 这个 defaults 域里。** 改之前先退出 Stats，改完再启动，否则运行中的 Stats 退出时会把旧设置写回去。
- **温度在 Sensors（传感器）模块。** 模块开着也没用：每个温度项要单独勾上才会出现在菜单栏，默认一个都没勾，这是「装了看不到温度」的头号原因。
- **每个模块可以叠好几种样式**（小数字、折线、柱状、饼图、仪表盘……），叠多了又乱又占地方。只留小数字最省。
- **刘海屏会吞图标。** 菜单栏右侧放不下时，新图标会被放到刘海后面，看起来就像没显示。这不是 Stats 坏了。

## 3. 流程

标「人」的步骤 AI 做不了，要停下来请用户做，做完 AI 再用命令确认。

```
（人）装好并打开一次 Stats → 查清电脑 → 留底备份 → 退出 Stats → 写设置 → 启动 Stats → 截图看菜单栏
                                                    ↓ 看不见
                               确认是不是被刘海挡 → 腾地方（关模块 / 合并 / 缩间距）
```

## 4. 关键格式

键名规则：`<模块>_state` 开关模块，`<模块>_widget` 是逗号分隔的样式列表，`sensor_<温度项名>` 勾选某个温度项。

推荐的最简配置（Apple 芯片）：

```sh
osascript -e 'tell application "Stats" to quit'; sleep 2
D=eu.exelban.Stats
defaults write $D CPU_state -bool true;     defaults write $D CPU_widget "mini"
defaults write $D GPU_state -bool true;     defaults write $D GPU_widget "mini"
defaults write $D Sensors_state -bool true; defaults write $D Sensors_widget "sensors"
defaults write $D "sensor_Average CPU" -bool true
defaults write $D "sensor_Average GPU" -bool true
open -g -a Stats
defaults read $D CPU_widget   # 应输出 mini，不对就是没写进去，别往下走
```

Stats 不是沙盒应用，设置就在 `~/Library/Preferences/eu.exelban.Stats.plist`，`defaults` 直接改它，不用去 `Containers` 里找。

| 样式名 | 样子 |
|---|---|
| `mini` | 小数字加百分比，最省地方 |
| `line_chart` / `bar_chart` / `pie_chart` / `tachometer` | 折线、柱状、饼图、仪表盘，按需 |
| `sensors` | 温度专用，勾两项就在一个图标里上下两行显示（实测：上 CPU、下 GPU） |

## 5. 实现细节（实测踩过的坑）

1. **Apple 芯片的温度项名**：`Average CPU`、`Average GPU`（还有 `Hottest CPU`、`Hottest GPU` 等）。在 Stats 3.0.24、M4 上实测过 `Average CPU/GPU` 能显示。如果写了不出数字，就（人）请用户打开 Stats 设置 → Sensors，手动勾一次 CPU 和 GPU 温度，再用 `defaults read eu.exelban.Stats | grep sensor_` 看实际的键名，以那个为准。Intel 机器的温度项名不一样，同样用这个办法拿到。
2. **判断是不是被刘海挡了**：
   ```sh
   osascript -e 'tell application "System Events" to tell process "Stats"
   set out to ""
   repeat with x in menu bar items of menu bar 2
   set out to out & (item 1 of (position of x as list)) & " 宽" & (item 1 of (size of x as list)) & linefeed
   end repeat
   return out
   end tell'
   ```
   要逐个读：一次性 `get position of every menu bar item` 实测会报「无效的索引」。
   横坐标落在屏幕正中间附近（刘海大约在中线左右各 100 点的范围），就是被挡了：被挡的图标照样返回正常的正坐标，只是看不见。实测样例（屏宽 1710 点）：6 个图标的横坐标是 632、679、726、753、780、822，全在刘海里，截图上一个都没有。需要先在「系统设置 → 隐私与安全性 → 辅助功能」里给终端授权。
3. **腾地方，按代价从小到大**：
   - 关掉 Stats 里用户不看的模块（`RAM_state`、`Disk_state`、`Network_state` 设成 false），马上生效
   - `CombinedModules` 设成 true，把 Stats 的各个模块合并成一个图标
   - 缩小系统菜单栏图标间距：`defaults -currentHost write -globalDomain NSStatusItemSpacing -int 6` 和 `… NSStatusItemSelectionPadding -int 4`。所有图标都会变紧凑，**要注销重新登录才生效**；想改回原样就把这两个键 `delete` 掉
   - 让用户按住 Command 把不常看的别家图标拖出菜单栏
4. 菜单栏截图只能 AI 自己看图判断，没有命令能直接告诉你「这个图标被挡住了」，只能对照坐标。

## 6. 落地顺序

1. 查清电脑，备份现有设置。
2. 只写温度两项，启动 Stats，截图确认温度出来了（最小可用）。
3. 再把 CPU、GPU 精简成 `mini`，按用户需要处理别的模块。
4. 看不见就按第 5 节第 2、3 条处理。
5. 告诉用户温度参考范围，以及怎么改回去：
   - Stats 设置：先退出 Stats，`defaults import eu.exelban.Stats <备份文件>`，再打开。原来没装过、没有备份的，就 `defaults delete eu.exelban.Stats` 回到出厂设置
   - 改过图标间距的：`defaults -currentHost delete -globalDomain NSStatusItemSpacing` 和 `… NSStatusItemSelectionPadding`，注销重新登录
   - 拖出菜单栏的别家图标，要在各自软件里重新打开显示
