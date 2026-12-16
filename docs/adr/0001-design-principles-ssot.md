# ADR-0001：10 条 PPT 设计原则采用「单一事实来源 + 引用」

- 日期：2026-12-16
- 状态：已确认（用户拍板）

## 背景

用户提出 10 条 PPT 设计哲学，分三层：内容哲学（1-4）、节奏哲学（5-6）、边界哲学（7-10）。需要整合进本仓库，供上下游 skill 共同遵守。

现状盘点：现有契约（`slide_plan.schema.json` / `ast-outline.schema.md` / `speaker-intent.template.md`）只覆盖雏形，第 3/4/8 条为真空，第 9 条只绑在 guizang 一处。

## 决策

1. **不把原则正文复制进各个 skill**。建一份 `PHILOSOPHY.md` 作为 10 条原则的唯一事实来源（SSOT），完整定义只此一份。
2. **各 skill 只放引用**：在需要遵守原则的 `SKILL.md` 里加一句显式引用，指向 `PHILOSOPHY.md`，不复制正文。理由：Claude Code 的 skill 是触发才加载，孤立文档不会被自动读取，必须显式引用才生效；同时避免多副本漂移导致的信息丢失。
3. **密度冲突的裁决**：第 4 条「事实先于修辞」优先于 guizang 的杂志美学留白。当真实分支名/版本号/命令与"大标题≤5 字、留白呼吸感"冲突时，保具体事实。

## 权衡

- 放弃：各 skill 完全自包含（离线单独分发时引用会失效）。
- 换来：改一处全链生效、零漂移；上下游看到同一份定义。

## 后果

- 需新增 `PHILOSOPHY.md`，并确认 Claude Code 的 skill 引用路径写法（相对路径能否跨 skill 解析）。
- 每个相关 skill 的 `SKILL.md` 需加引用句。
- 这是 Q1 上游决策，下游 Q1.1-Q1.4（与 AST 关系、逐 skill 分配、术语沉淀）待逐一敲定。

## 补充决策（2026-12-16 同日追加）

设计树全部收敛，补齐四条下游决策：

1. **Q1.1 与 AST 关系**：AST 为纲、10 条为执行细则。已写入 `CONTEXT.md`。
2. **Q1.2 分配方式**：5 个 skill 全部引用全文，不做按层切分（避免漏条）。
3. **Q1.3 密度冲突**：事实先于修辞优先（见上文决策 3）。
4. **Q1.3 技术载体（关键）**：散装 `~/.claude/skills/` 平铺会导致"根目录 PHILOSOPHY.md 无法被跨目录引用"，实测 symlink 在本机 `Operation not permitted`、junction/hardlink 可行但 clone 后会散。**最终裁决：仓库改回 plugin 形态**，5 个 skill 共处于 plugin 根目录树下，`PHILOSOPHY.md` 放 plugin 根一份，各 skill 用相对路径引用。官方确认 plugin 可含多 skill、支持 `--plugin-dir` 本地加载、无需发布 marketplace。安装方式由 `cp skills/* ~/.claude/skills/` 改为 plugin 加载。

### 技术验证记录

| 方案 | 结果 |
|---|---|
| Git Bash symlink | 失败：`Operation not permitted` |
| Windows junction | 可行，改源即时可见 |
| Windows hardlink | 可行，改源后链接同步 |
| Plugin 根目录共享 | 官方支持，零副本（选用）|
