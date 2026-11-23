# 给 AI：在用户 Mac 上装好官方微信双开同步工具 `wechat2-sync`

目标：把 `3-参考脚本（作者机器上在跑的，AI照着改）/wechat2-sync` 装进用户的 PATH，生成独立数据、粉色图标的 `/Applications/WeChat2.app`（「微信2」），让两个微信号同时在线，并且以后官方微信升级时可以无痛同步。

## 1. 先查清对方电脑

| 要弄清的 | 怎么查 / 不清楚怎么办 |
|---|---|
| 系统 | 必须是 macOS（`uname -s` 为 `Darwin`）；Windows 不适用，直接告知用户 |
| 官方微信在哪 | `ls -d /Applications/WeChat.app`；版本 `defaults read /Applications/WeChat.app/Contents/Info.plist CFBundleShortVersionString` |
| Python 3 和 Pillow | `python3 -c "import PIL.Image; print('ok')"`；没有 `PIL` 问用户用哪种 Python 环境，或用 `pip3 install --user pillow` / `uv` / venv 安装（没装 Pillow 时图标会跳过换色，但分身仍能用） |
| 已有微信2 没 | `ls -d /Applications/WeChat2.app 2>/dev/null`；若已存在并正在运行，提示用户先彻底退出「微信2」再操作 |
| PATH 放哪 | 优先 `~/.local/bin/`，确认它在用户的 `PATH` 里（不在就补进 `~/.zshrc`） |

## 2. 核心原理

1. **双开靠独立的 `CFBundleIdentifier`**：把官方微信改名为 `WeChat2.app` 并把 `Info.plist` 里的 `CFBundleIdentifier` 改成 `com.tencent.xinWeChat2`，macOS 就会给它单独开一套沙盒容器 `~/Library/Containers/com.tencent.xinWeChat2`，与原版微信完全隔离、可同时运行。
2. **必须删掉 `_MASReceipt`**：App Store 版微信带着回执目录，直接复制会和原版抢 App Store 更新标记、导致更新队列错乱。脚本复制完立即删除副本里的 `Contents/_MASReceipt`。
3. **图标改色要先删 `CFBundleIconName`**：现代 macOS 应用有 `Assets.car` 时系统会优先按 `CFBundleIconName` 取图标，不删它改 `AppIcon.icns` 不会生效。删掉后再用 `iconutil` 拆包、`PIL` 旋转绿色色相为粉色，再压回 `.icns`。
4. **本地 adhoc 重签**：改过 `Info.plist` 和图标后原签名失效，必须执行 `codesign --force --sign -`，否则 macOS Gatekeeper / TCC 会直接拦掉启动或权限。
5. **只同步 App 本体，不动容器数据**：因为数据在 `~/Library/Containers/com.tencent.xinWeChat2`，覆盖 `/Applications/WeChat2.app` 不会丢任何聊天记录；旧版先挪进 `~/.Trash/` 留退路。

## 3. 流程

```text
查清环境（macOS + WeChat.app + Pillow）
   ↓
安装 wechat2-sync 到 ~/.local/bin/（chmod +x，确保在 PATH）
   ↓
确认「微信2」未运行 → 执行 wechat2-sync
   ↓
验证 /Applications/WeChat2.app 的 Bundle ID、版本、签名
   ↓
请用户打开「微信2」扫码登录第二个微信号
```

## 4. 关键格式与参数

`3-参考脚本（作者机器上在跑的，AI照着改）/wechat2-sync` 是作者本机正在用的脚本，无任何个人路径和密钥，可直接复制安装。

脚本支持通过环境变量调整行为（不需要用户自己改代码）：

| 环境变量 | 默认值 | 用途 |
|---|---|---|
| `SRC` | `/Applications/WeChat.app` | 源微信路径（想从下载的 dmg 里直接同步新版时可指过去） |
| `DST` | `/Applications/WeChat2.app` | 目标分身路径 |
| `FORCE` | `0` | 设为 `1` 允许降级覆盖（平时默认阻止降级） |

若用户自己还想改分身名字或颜色，可在安装后的脚本顶部调整 `NAME`（显示名）、`BID`（Bundle ID）和 `PINK_SHIFT`（默认 `190` 为粉色）。

## 5. 实现细节（实测踩过的坑）

1. **没有 Pillow 时不阻断双开，但要补装才有粉色图标**：如果用户环境里装 `Pillow` 很麻烦（比如系统 Python 报 externally-managed-environment），可用 `uv venv` 或 `python3 -m venv ~/.venvs/wechat2 && ~/.venvs/wechat2/bin/pip install pillow`，把脚本里那句 `python3 - "$NEW" "$PINK_SHIFT"` 改成对应的 venv python 路径即可，不要动系统 Python。
2. **脚本里改 `InfoPlist.strings` 读的是 UTF-16**：官方微信的本地化字符串文件是 UTF-16 编码，不能用普通 sed/UTF-8 读写，参考脚本已用 Python `decode("utf-16")` / `encode("utf-16")` 处理。
3. **重签后第一次打开需要点「允许」或「仍要打开」**：因为本地 adhoc 重签没有苹果开发者证书，部分 macOS 版本首次双击可能被 Gatekeeper 拦一次，提醒用户在「系统设置 → 隐私与安全性」点允许。另外 adhoc 重签后系统每次同步可能会重新弹一次通知/麦克风权限提示，属正常现象。
4. **脚本跑完需要 10～30 秒**：`ditto` 复制约 1 GB 的官方微信加上拆解高分辨率图标需要一点时间，耐心等它打印 `完成：微信2 = ...`。
5. **权限和卸载**：如果用户以后不用微信2 了，直接把 `/Applications/WeChat2.app` 拖进废纸篓即可；如果想连分身的聊天数据一起清，才去删 `~/Library/Containers/com.tencent.xinWeChat2`（删数据前务必让用户自己确认）。

## 6. 落地顺序

1. 按第 1 节查清系统、`/Applications/WeChat.app` 和 Python Pillow。
2. `mkdir -p ~/.local/bin`，把参考脚本拷为 `~/.local/bin/wechat2-sync` 并 `chmod +x ~/.local/bin/wechat2-sync`。若 `~/.local/bin` 不在 `PATH` 中，加到 `~/.zshrc`（`export PATH="$HOME/.local/bin:$PATH"`）。
3. 跑 `bash -n ~/.local/bin/wechat2-sync` 确认语法无误。
4. 若 `/Applications/WeChat2.app` 正在运行，先请用户退出它。然后执行 `~/.local/bin/wechat2-sync`。
5. 验证结果：
   - `defaults read /Applications/WeChat2.app/Contents/Info.plist CFBundleIdentifier` 应输出 `com.tencent.xinWeChat2`；
   - `codesign -v /Applications/WeChat2.app` 应退出码为 0（不报错）；
   - `ls -d /Applications/WeChat2.app/Contents/_MASReceipt 2>/dev/null` 应不存在。
6. 告诉用户：已装好，请去「应用程序」里打开粉色的「微信2」登录第二个账号；以后官方微信升级了，先退出微信2 再喊你运行一次 `wechat2-sync` 即可同步。
