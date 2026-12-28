# pi SDK 的实际行为

> 项目记忆的主题文件，索引与回写状态见 [PROJECT_MEMORY.md](../PROJECT_MEMORY.md)。

## 已验证的事实

<!-- 追加：确认过的决策和约束，每条一行：结论 + 原因 + 来源。同主题改写既有条目，不追加第二条。 -->

- [2026-10-19] 旁路模型调用统一经 llm.ts 封装 `ctx.modelRegistry.streamSimple().result()`(effort 只能经 provider 中立的 `reasoning` 传,`complete()` 的选项没有;不传即关推理);idle 时 `ctx.signal` 不存在,用自有 AbortController,session_shutdown 统一 abort——依据 extensions.md 与 model-registry.d.ts。
- [2026-10-19] /new、/resume、/fork、reload 都重建 runtime 并重新执行扩展工厂(loader.js initializeExtension),工厂内状态天然按会话隔离,session_start 里重置状态是多余的——读 SDK dist 核实。
- [2026-10-20] advisor steer 在 run 活跃时必达主 agent:在 turn 边界(本 turn 工具跑完后)以 role:user 进上下文;末 turn 后才入队,post-run 循环 hasQueuedMessages→continue 多跑一轮回应;sendUserMessage 先 await input handlers 再查 isStreaming,此窄窗口内 run 结束会新起 run——读 agent-loop.js/agent-session.js 核实。
- [2026-10-19] 复用 pi 的 ModelSelectorComponent 要 ModelRuntime,扩展只有 ModelRegistry:组件只调 getAvailableSnapshot/getModel/getError/refresh,registry 一一转发,故用 4 方法适配对象 `as unknown as ModelRuntime`;组件需 initTheme(TUI 里已初始化),失败回退手输——读 model-selector.js 并用真组件无头跑通。
- [2026-10-19] 扩展可 import `@earendil-works/pi-ai`(loader 别名到 compat 入口,packages.md 要求 peerDependencies 写 "*"):effort 档位用 getSupportedThinkingLevels/clampThinkingLevel。
- [2026-10-19] CustomEditor 构造参数里的 keybindings 是 app 键位;输入键位(tui.input.tab/submit)要用 pi-tui 的 `getKeybindings()`,与基类编辑器一致——读 editor.js 核实。
- [2026-10-19] 备用 API，尚未使用：`ctx.ui.addAutocompleteProvider(cur => wrapped)` 可替代 ghost text；`ctx.ui.select(title, options)` 模态框可替代 heads-up 数字键；`pi.appendEntry()` 存随会话分支走的状态。`setEditorComponent(undefined)` 恢复默认编辑器。

## 失败尝试

<!-- 追加：走不通的路径和原因，每条一行。 -->
