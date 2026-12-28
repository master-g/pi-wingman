# 产品决定

> 项目记忆的主题文件，索引与回写状态见 [PROJECT_MEMORY.md](../PROJECT_MEMORY.md)。

## 已验证的事实

<!-- 追加：确认过的决策和约束，每条一行：结论 + 原因 + 来源。同主题改写既有条目，不追加第二条。 -->

- [2026-10-19] 命名 pi-wingman：npm 上 pi-sidekick/pi-radar/pi-nudge/pi-whisper 均已被 pi 生态占用（sidekick 还是第二模型委派，概念撞车），@master.g/pi-wingman 空闲——逐个 `npm view` 核实。
- [2026-10-19] 激活语义:三功能默认全关(旁路有成本,用户定);advisor/heads-up 必须 enabled && model 且模型可解析才激活,拼错也不回退当前模型;hint 无 model 时回退当前模型(`/wingman hint on`)——审计修复。
- [2026-10-19] 配置入口集中:只有 `/wingman [advisor|hint|headsup] [<model> [effort]|on|off]`(用户要求合并,原 /advisor /hint /headsup 已删),`<model>` 先 registry 校验,effort 须在 getSupportedThinkingLevels 内,换模型清 effort,on/off 都保留,共用 applyFeatureArg;编辑器安装归 EditorManager,条件 `hint.enabled || headsup.enabled`。
- [2026-10-20] pi 没有语言设置(settings.json 与运行时均无 locale 概念,docs/settings.md 与 dist 核实),故 i18n.ts 自建解析。LC_ALL 不识别(如 C)时继续看 LANG 而非按 POSIX 截断、手改配置宽松解析而命令只收 en|zh|auto、命令描述与 llm 失败原因固定英文,均为有意保留——2026-10-21 用户决定。

## 失败尝试

<!-- 追加：走不通的路径和原因，每条一行。 -->
