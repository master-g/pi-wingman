# 三个功能的行为与调参

> 项目记忆的主题文件，索引与回写状态见 [PROJECT_MEMORY.md](../PROJECT_MEMORY.md)。

## 已验证的事实

<!-- 追加：确认过的决策和约束，每条一行：结论 + 原因 + 来源。同主题改写既有条目，不追加第二条。 -->

- [2026-10-19] heads-up 与 advisor 共享 audit.ts 审计管线，仅输出通道不同：heads-up 只 notify/widget 告警给用户，advisor 以 `deliverAs: "steer"` 注入主 agent——参照 oh-my-pi advisor 设计，用户确认。
- [2026-10-19] hint 的 Tab/Enter 接受交互走 CustomEditor 子类（`ctx.ui.setEditorComponent` + 按键转发基类），对齐 Claude Code prompt suggestions：Tab 填入可编辑、Enter 直接发送、任意按键清除——依据 pi-tui types 与 border-status-editor.ts 示例。
- [2026-10-19] heads-up 交互对齐 Claude Code 真实样例:widget 三态(折叠一句话+1/2/0 选项 → 展开要点 → 按 2 用 setEditorText 拷进输入框),不自动注入主 agent;数字键仅编辑器为空时捕获,且与 hint 共用一个 WingmanEditor(setEditorComponent 全局限一个)——用户提供的 claude-code 实际样例。
- [2026-10-19] advisor 防循环按注入文本识别:message_end 见带 ADVISOR_MARKER 的 user 消息→下一 turn_end 跳过;审计后台跑,裁决回来时 `ctx.isIdle()` 则只 notify 不 steer(顾问不自行唤醒 agent)——用户决定。
- [2026-10-19] heads-up 按 0 或 2 都把 finding（level+summary）记入本会话抑制集，同一发现不再弹。两者目前语义相同，留着以后按类别抑制。已知限制：空编辑器里想输入 0/1/2 开头的文本，会先被 heads-up 拿走（对齐 Claude Code）。
- [2026-10-19] advisor 的旁注回合不更新用户目标、不审计；steer 被中断时，跳过量在下一次真实 prompt 重置。冷却 60 s 兼控成本，体感与成本未在真实 TUI 里评估。
- [2026-10-19] 试用反馈「advisor/heads-up 没动静」根因是审计多判 ok 且 ok/失败都静默(pty 实测两条链路都在跑),故加底栏 setStatus 显示 ⋯/✓级别/✗原因;glm-5.3-flash 在 effort=max 下偶发 stopReason=error。
- [2026-10-19] hint「触发率低」根因是 effort=max 下 glm-5.3-flash 一半请求超 10s(真实会话回放串行实测 5.8–14.1s,不设 effort 1.7–3.3s)且失败静默;故超时放宽到 30s、状态进底栏。回放并发 8 次会撞 zai 429 限流,测延迟要串行。

## 失败尝试

<!-- 追加：走不通的路径和原因，每条一行。 -->

- [2026-10-19] 不用 `pi.registerShortcut` 绑 Tab 做 hint 接受：会与编辑器补全/默认行为冲突且无法条件触发——否决于 2026-10-19 方案调研，改走 CustomEditor。
