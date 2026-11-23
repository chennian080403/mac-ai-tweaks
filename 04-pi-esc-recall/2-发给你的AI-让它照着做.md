# 给 AI：在对方机器上复刻「ESC 中断后回填消息」扩展

目标产物：`<Pi 扩展目录>/<随便起的名字>.ts`，一个文件，几十行，无依赖。

## 1. 先查清对方电脑（查不清就问用户）

| 要查什么 | 怎么查 | 为什么重要 |
|---|---|---|
| Pi 装没装、版本 | `pi --version`；`which pi` | 事件名和 API 在 3.x 才有（`agent_settled`、`ctx.ui.setEditorText`） |
| Pi 的 agent 目录在哪 | 默认 `~/.pi/agent`；也可以看 `~/.pi/agent/settings.json` 里的配置 | 扩展要放 `<agent 目录>/extensions/` 才会自动加载 |
| 已经装了哪些扩展 | `ls <agent 目录>/extensions` | 避免同名冲突；也看有没有人已经绑过 `escape` |
| 对方用什么终端 | 问用户；或看 `echo $TERM_PROGRAM` | ESC 在大多数终端都能收到；但如果是 tmux/远程，要提醒「双击 ESC 可能被吞」 |
| Pi 的类型定义在不在 | `ls $(npm root -g)/@earendil-works/pi-coding-agent/dist/core/extensions/types.d.ts` | 写代码时可以对照真实签名，别猜 |

## 2. 核心原理（三条底线，复刻时不能丢）

1. **不要用扩展快捷键去绑 ESC。** 扩展快捷键在编辑器里**先于**内置按键处理被检查（编辑器 `handleInput` 第一步就是 `onExtensionShortcut`）。一旦绑了 `escape`，Pi 自己的 ESC 会整条失效：取消自动补全、停 bash、双击 ESC 打开会话树、把排队消息放回输入框——全没了。而且扩展快捷键的处理器一旦匹配就"吞掉"这次按键，没法和内置行为共存。
2. **用运行结束事件里的 `aborted` 标志判断"是不是被中断的"。** Pi 提供 `agent_settled` 事件，带字段 `aborted: boolean`。只有 `true` 才回填。这样正常答完、报错结束都不会动输入框。
3. **输入框有草稿就绝不覆盖。** 写之前读 `ctx.ui.getEditorText()`，非空白就只弹提示。

## 3. 流程

```
用户按 ESC
  → Pi 自己做中断（排队消息同时被放回输入框）
  → agent_settled 事件（aborted: true）
  → 扩展：从会话记录倒着找最后一条 role == "user" 的消息，取文字
  → 输入框为空？ → 是：写进去 + 提示；否：只提示，不写
```

## 4. 关键格式 / API 契约

扩展文件形状：

```ts
import type { ExtensionAPI, ExtensionContext } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.on("agent_settled", (event, ctx) => { /* ... */ });
  pi.registerCommand("recall", { description: "...", handler: async (_args, ctx) => { /* ... */ } });
}
```

| 用到的 API | 签名要点 |
|---|---|
| `pi.on("agent_settled", handler)` | `handler = (event, ctx)`；`event.aborted: boolean` |
| `ctx.sessionManager.getEntries()` | 返回会话条目数组，条目形如 `{ type: "message" \| "custom" \| ..., message?: { role, content } }` |
| `message.content` | 可能是 `string`，也可能是块数组；只拼 `{ type: "text", text }` 的块 |
| `ctx.ui.getEditorText()` / `setEditorText(text)` | 读写主输入框；后者是整体替换 |
| `ctx.ui.notify(msg, "info" \| "warning" \| "error")` | 状态提示 |
| `pi.registerCommand(name, { description, handler })` | `handler(args: string, ctx)` |

## 5. 实现细节（实测会踩的坑）

1. **别 import `@earendil-works/pi-tui` 的运行时函数**（比如 `Key`）。用户目录下的扩展不一定能解析到这个包名。真要类型就 `import type`。
2. **扩展是被类型擦除直接执行的 `.ts`**：不能用 `enum`、`namespace`、constructor 参数属性；只用可擦除语法。
3. **`ctx.abort()` 等于「把排队消息放回输入框 + 中止」**。如果你的方案是自己调 `abort()` 再回填，注意别把排队内容冲掉——沿用「输入框非空就不写」最省事，也就不会有两段内容打架。
4. **回填的是"最新一条 user 消息"**。连着发了好几条的话，取的是最后一条；前面的排队消息由 Pi 自己放回。
5. **只回填文字**：带图片的消息，图片部分不会回来。若要提醒用户，就在提示语里写一句。
6. **别在工厂函数里起定时器/进程**；这个扩展不需要任何长生命周期资源。

## 6. 落地顺序

1. 先写最小版：`pi.on("agent_settled")` 里只 `ctx.ui.notify(...)` 打印 `event.aborted`，确认**按 ESC 后确实收到 `aborted: true`**（这是整条链最关键的一环）。
2. 确认后加上「取最后一条 user 消息」并 `notify` 出前 20 个字，验证取到的是你以为的那条。
3. 最后才写 `setEditorText`，并加上「非空不覆盖」判断。
4. 用一次真实中断验收：发一句 → 按 ESC → 输入框里出现原文、能看到提示、按回车能正常重发。
5. 收尾：同一份代码里加个 `/recall` 命令，方便空闲时取回。
