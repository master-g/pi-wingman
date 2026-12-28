# 验证方法

> 项目记忆的主题文件，索引与回写状态见 [PROJECT_MEMORY.md](../PROJECT_MEMORY.md)。

## 已验证的事实

<!-- 追加：确认过的决策和约束，每条一行：结论 + 原因 + 来源。同主题改写既有条目，不追加第二条。 -->

- [2026-10-19] 骨架/命令可无头验证:print 模式 `pi --no-extensions -e <ext> --no-session -p "/cmd args"` 会加载扩展并派发斜杠命令(加载错误直接打印),但 `ctx.ui.notify` 无可见输出,验证处理器要用文件写入等副作用探针——用 throw 探针+文件探针双向核实。
- [2026-10-19] 无头单测 CustomEditor:mock `tui.terminal.{rows,cols}`(render 读 terminal.rows)与 `theme.borderColor`(构造函数赋值)即可跑通 render/handleInput/onSubmit——hint.test.ts 逐错误试出。
- [2026-10-19] 交互验收可用 pty 烟测:`( sleep; printf 'hi\r'; sleep 30; printf '\t'; … ) | script -q log pi -e ./index.ts --no-session`,从日志找 ghost 文本与新 turn 的 Working spinner 佐证;timeout 强杀收尾——M1 实测有效。
- [2026-10-19] pty 烟测看最终屏幕:差分渲染的日志直接 grep 不准,用 pyte(scratchpad venv)回放 `script` 日志得到 80x24 屏幕再比对,hint 内联与底栏状态都这样核实。
- [2026-10-19] heads-up 旁路管线的唯一观测口是 `WINGMAN_DEBUG=1`(追加写 /tmp/wingman-debug.log):pty 烟测靠它确认了聚合/去抖两路 flush 与 ok/note 门控静默;真实 concern 上屏未实测(审计总能正确判 ok/note,难以稳定诱发)。
- [2026-10-20] 端到端验证扩展行为可用 mock pi/ctx 直接驱动扩展工厂(不进仓库的 /tmp 脚本):同一事件多个 handler 要用数组派发(map 会被后注册的覆盖),编辑器工厂用 editor.test.ts 同款 tui/theme mock,配置改道 PI_CODING_AGENT_DIR。

## 失败尝试

<!-- 追加：走不通的路径和原因，每条一行。 -->
