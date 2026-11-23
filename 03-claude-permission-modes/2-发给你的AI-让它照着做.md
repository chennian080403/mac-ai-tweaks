# 给 AI：配置 Claude Code 权限两档（平时 Auto，需要时 Bypass）

目标：让用户的 Claude Code 在**终端 CLI** 和 **VS Code 扩展**里都能随时切到 Bypass（终端按 `Shift+Tab`，VS Code 用模式菜单），平时默认是 Auto，最危险的命令在任何档里都被拦住。默认档按用户选的用法定：

| 用法 | 默认档 | 说明 |
|---|---|---|
| A. 平时 Auto，大活切 Bypass | Auto | 稳妥，Auto 拿不准会问 |
| B. 常驻 Bypass，高风险才问 | VS Code 默认 Bypass；终端用 `clx` | 日常零打扰，只靠 ask 清单兜底 |

## 1. 先查清对方电脑

动手前逐条弄清，查不到的问用户：

| 要查的 | 怎么查 | 影响什么 |
|---|---|---|
| 系统 | `uname` / 看是不是 Windows | 别名写在哪、VS Code 设置文件在哪 |
| 用的哪个 shell | `echo $SHELL`；Windows 看是不是 PowerShell | 别名写进 `~/.zshrc`、`~/.bashrc` 还是 PowerShell `$PROFILE` |
| Claude Code 版本 | `claude --version` | 旧版本可能没有 Auto 模式，见第 5 节 |
| 有没有 Auto 模式 | 让用户在 Claude Code 里按 `Shift+Tab` 轮换，看有没有 auto | 没有就用 `acceptEdits` 当「平时档」 |
| 用不用 VS Code 扩展 | `code --list-extensions \| grep -i claude` | 不用就跳过 VS Code 那一步 |
| 用户全局设置 | 读 `~/.claude/settings.json`（Windows：`%USERPROFILE%\.claude\settings.json`） | 只合并，不覆盖已有内容 |
| 有没有已经叫 `clx` 的命令 | `type clx` / `Get-Command clx` | 撞名就换个名字，问用户 |
| `claude` 是不是已经有别名、函数或包装命令 | `type claude` / `Get-Command claude -All` | 有就把参数加进已有的那个，不要再套一层 |
| 选用法 A 还是 B | 问用户，把上面那张表给他看 | VS Code 默认档、要不要加 4.4 |
| 用户想在两档里都拦住哪些命令 | 问用户，给默认建议（见第 4 节） | `ask` 清单 |
| VS Code 有没有多个窗口/多个数据目录（多账号、`--user-data-dir`） | 问用户；看每个数据目录下的 `User/settings.json` 是不是同一份 | 每份 VS Code 设置都要改到，或软链到同一份 |

## 2. 核心原理

1. **权限模式是「默认档」，规则是「底线」**。模式决定没写规则的操作要不要问；`permissions.ask` 的规则在任何模式下都**照样弹确认**，Bypass 也一样，而且优先于 allow 规则。（实测：Claude Code 2.1.307，`--dangerously-skip-permissions` 和 `--permission-mode auto` 下，命中 ask 的命令都要确认才执行。）所以安全底线放在 ask 规则里，不放在模式里。
2. **Bypass 默认是锁着的**。终端有两个启动参数：`--allow-dangerously-skip-permissions` 只解锁，按 `Shift+Tab` 能轮到 Bypass，但开局仍是平时档；`--dangerously-skip-permissions` 是一启动就进 Bypass。CLI 没有对应的设置项（2.1.309 查过），只能靠启动参数，所以用别名把 `claude` 包一层，让平时敲的 `claude` 自带前一个参数；VS Code 扩展必须先在 VS Code 设置里打开 `claudeCode.allowDangerouslySkipPermissions`，模式菜单里才会出现 Bypass permissions。
3. **平时档写进全局设置**：`~/.claude/settings.json` 的 `permissions.defaultMode`。终端和 VS Code 扩展读的是同一份，所以两边默认档一致。
4. **用法 A 不把 Bypass 设成默认**，要大权限时临时开，用完回 Auto。**用法 B 让 VS Code 默认进 Bypass**，这时安全全靠 ask 清单，所以清单必须把「删整个目录」的常见写法补全（见 4.1），并跟用户讲清：覆盖文件、联网上传不会被拦。
5. **只合并不覆盖**：用户的 settings.json、VS Code settings.json、shell 配置都可能已有大量内容，只加需要的键，改前先备份。

## 3. 流程

```
查电脑 → 备份三个文件 → 改 ~/.claude/settings.json（defaultMode、skip 提示、ask）
      → 加终端别名（claude 自带解锁参数、clx） → 改 VS Code 设置（allowDangerouslySkipPermissions）
      → 校验 JSON → 逐条验收 → 告诉用户怎么用
```

## 4. 关键格式

### 4.1 `~/.claude/settings.json`（合并进去，不要整份覆盖）

```json
{
  "permissions": {
    "defaultMode": "auto",
    "ask": [
      "Bash(git push --force*)",
      "Bash(git push -f*)",
      "Bash(git reset --hard*)",
      "Bash(rm -rf *)",
      "Bash(rm -fr *)",
      "Bash(rm -Rf *)",
      "Bash(rm -r *)",
      "Bash(rm -R *)",
      "Bash(find * -delete*)",
      "Bash(sudo *)"
    ]
  },
  "skipDangerousModePermissionPrompt": true
}
```

| 键 | 作用 |
|---|---|
| `permissions.defaultMode` | 平时档。`auto`（小写，2.1.307 实测可用）；没有 Auto 的版本用 `acceptEdits` |
| `permissions.ask` | 两档都要用户确认的命令。上面是建议默认值，问用户要不要增删。别加 `Bash(rm *)` 这种删单个文件也拦的规则，用法 B 的用户会被频繁打扰 |
| `skipDangerousModePermissionPrompt` | 进入 Bypass 时不再弹「你确定吗」的警告。用户想保留这道警告就不加 |

已有 `permissions.allow`、`ask` 时，把新条目并进数组并去重，不要删用户原有的。

### 4.2 终端别名

macOS / Linux（zsh 写 `~/.zshrc`，bash 写 `~/.bashrc`）：

```sh
# Claude Code：平时 Auto，对话里 Shift+Tab 能轮到 bypass
alias claude='claude --allow-dangerously-skip-permissions'
# 一启动就进 bypass（可选）
alias clx='command claude --dangerously-skip-permissions'
```

Windows PowerShell（写进 `$PROFILE`，文件不存在就先建）：

```powershell
# Claude Code：平时 Auto，对话里 Shift+Tab 能轮到 bypass
function claude { & (Get-Command claude -CommandType Application | Select-Object -First 1).Source --allow-dangerously-skip-permissions @args }
# 一启动就进 bypass（可选）
function clx { & (Get-Command claude -CommandType Application | Select-Object -First 1).Source --dangerously-skip-permissions @args }
```

PowerShell 的函数名和程序同名，函数里必须用 `Get-Command -CommandType Application` 找到真正的程序，直接写 `claude` 会无限调用自己。Windows 这段未实测。

用户如果平时不是直接用 `claude` 启动（比如有自己的包装命令），就把 `--allow-dangerously-skip-permissions` 加进那个包装命令，参数照样透传。别名只在交互终端里生效，脚本里调用 `claude` 不受影响。

### 4.3 VS Code 用户设置

| 系统 | 文件 |
|---|---|
| macOS | `~/Library/Application Support/Code/User/settings.json` |
| Windows | `%APPDATA%\Code\User\settings.json` |
| Linux | `~/.config/Code/User/settings.json` |

加一行：

```json
"claudeCode.allowDangerouslySkipPermissions": true
```

也可以让用户在 VS Code 设置界面搜 `Allow Dangerously Skip Permissions` 勾选，效果一样。

### 4.4 用法 B：VS Code 默认进 Bypass

在同一个 VS Code settings.json 里再加一行：

```json
"claudeCode.initialPermissionMode": "bypassPermissions"
```

加完退出重进 VS Code（或 **Developer: Reload Window**）一次，之后每个新对话默认就是 Bypass，不用每次再操作。`~/.claude/settings.json` 的 `defaultMode` 保持 `auto` 不动，终端里直接敲 `claude` 仍是 Auto，要 Bypass 按 `Shift+Tab` 或用 `clx`。

## 5. 实现细节（会踩的坑）

| 坑 | 怎么办 |
|---|---|
| VS Code 的 settings.json 可能带注释或末尾逗号（JSONC），标准 JSON 解析会报错 | 不要用 JSON 库读写整份再写回（会丢注释）。用文本方式在第一个 `{` 后面插一行，或在已有 `claudeCode.` 键旁边插；插完人工看一眼逗号 |
| 改完 VS Code 设置，菜单里看不到 Bypass | 要重载窗口：命令面板执行 **Developer: Reload Window** |
| 改完 shell 配置，`clx` 找不到、`Shift+Tab` 轮不到 bypass | 新开一个终端，或 `source ~/.zshrc` / `. $PROFILE` |
| `Shift+Tab` 的轮换顺序 | 2.1.309 实测：auto → manual → accept edits → plan → bypass permissions → auto。不带 `--allow-dangerously-skip-permissions` 时没有 bypass 这一档 |
| 版本没有 Auto 模式，写了 `"auto"` | 旧版本可能不认，平时档改用 `acceptEdits`（自动放行改文件，命令仍要确认） |
| 企业/团队管理的设置里禁用了 Bypass | 托管设置优先级更高，用户这边打不开；如实告诉用户，不要绕 |
| 在 Bypass 里以为 `ask` 规则会失效 | 不会，实测照样弹确认。想在 Bypass 里真正放开某条命令，就把它从 `ask` 里拿掉 |
| 规则按字面前缀匹配，参数换个顺序就漏 | 实测：`Bash(rm -rf *)` 拦得住 `rm -rf ./x`，拦不住 `rm -fr ./x`，所以常见变体要分别写。2.1.308 在 Bypass 下实测：默认清单里的 `rm -r`、`rm -fr`、`rm -Rf`、`rm -rf`、`find … -delete` 都被拦，`cd x && rm -rf y` 这种拼接的也拦，`rm 单个文件` 放行。`rm -r -f`（参数分开写）这类写法清单兜不全，Bypass 下没人拦 |
| 多个 VS Code 数据目录（多账号各开一个窗口） | 每个数据目录的 `User/settings.json` 都要有 4.3、4.4 那几行，最省事是软链到同一份；每个窗口都要重进一次 |
| `claude -p`（无人值守）配合 Bypass 时撞上 ask 规则 | 没人点确认，那一步会被拒绝。脚本里跑的命令别落在 ask 清单里 |

## 6. 落地顺序（小步跑通）

1. 备份：`~/.claude/settings.json`、shell 配置文件、VS Code settings.json，各复制一份 `.bak`。
2. 改 `~/.claude/settings.json`，用 JSON 解析校验一遍能读。
3. 加终端别名，新开终端运行 `type claude`、`type clx`（PowerShell：`Get-Command claude`、`Get-Command clx`），确认分别带上 `--allow-dangerously-skip-permissions` 和 `--dangerously-skip-permissions`。
4. 改 VS Code 设置，提醒用户重载窗口。
5. 验收（逐条做，结果告诉用户）：
   - 新开终端运行 `claude`，开局是 auto（或你设的平时档）；按几次 `Shift+Tab` 能轮到 bypass permissions，再轮回 auto。
   - 运行 `clx`，状态栏显示 bypass permissions。
   - 在 Bypass 会话里让 AI 运行一条 ask 清单里的无害命令（比如在临时目录 `rm -rf ./空目录`），确认仍然弹确认。
   - VS Code 重载后，模式菜单里出现 **Bypass permissions**。
   - 选了用法 B：VS Code 新开对话，模式直接是 Bypass；让 AI 删一个临时文件（不弹），再让它 `rm -r` 一个临时目录（弹确认）。
6. 删掉验收时建的临时目录。`.bak` 留着，告诉用户放在哪。
