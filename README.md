# dumb-ppt · 人感 PPT 技能集

从「卡尔的人感PPT专家团」抽取的 5 个 PPT 技能，整理为一个 Claude Code plugin。

## 设计理念：两层体系

> PPT is not an information container. PPT is an audience state-transfer artifact.

本仓库的设计哲学分两层，**纲举目张**：

| 层 | 文件 | 回答什么 |
|---|---|---|
| **纲（战略层）** | `skills/humanize-ppt/` 内的 AST 理论 | 这场演讲要把受众从什么状态转移到什么状态？讲什么、为什么讲？ |
| **目（战术层）** | [`PHILOSOPHY.md`](PHILOSOPHY.md) | 每页具体怎么做？12 条设计哲学（内容 / 节奏 / 边界）|

**12 条原则速览**：

- **内容哲学**：一页一主张 · 标题即结论 · 页内自洽 · 事实先于修辞
- **节奏哲学**：披露即节奏 · 图文同频 · 环节级联动（图内环节与文字同步点亮）· 逻辑图形化（核心逻辑要有图的锚点，图不行就改图）
- **边界哲学**：三问定内容 · 一个例子贯穿 · 术语零漂移 · 细节外置

`PHILOSOPHY.md` 是原则的**唯一事实来源**（见 [ADR-0001](docs/adr/0001-design-principles-ssot.md)）。5 个 skill 只引用、不复制，改一处全链生效。

## 5 个技能与关系

| 技能 | 角色 | 定位 |
|---|---|---|
| `humanize-ppt` | O（上游大纲导演） | 把原始材料转成 6 份 AST 契约（brief / ast-outline / slide-plan / speaker-intent / asset-manifest / video-slots）|
| `guizang-ppt-skill` | P（渲染路径 A） | 中文稳定版，单文件 HTML，杂志风格，适合分享与 demo |
| `frontend-slides` | P（渲染路径 B） | 风格探索版，可部署 HTML + PDF/PPTX 导出，适合多方案对比 |
| `html-ppt` | C（后处理增强） | 演讲者模式（notes / 计时 / 前后页预览），36 主题视觉素材库 |
| `remotion-video-toolkit` | 视频动效 | 处理 `video_slots.json` 中的视频位，含渲染/字幕/转场规则 |

流水线：`humanize-ppt` → 选 `guizang` 或 `frontend-slides` 之一渲染 → `html-ppt` 做演讲模式增强 → `remotion` 补视频位。

**铁律**：P 层两条路径互斥，不可混用；C 层只做包装，不改写画面。

## 安装

本仓库是一个 Claude Code plugin（清单在 `.claude-plugin/plugin.json`）。本地加载无需发布 marketplace：

```bash
# 会话级加载
claude --plugin-dir /path/to/dumb-ppt

# 需要长期自动加载时，可改用 CLAUDE_CODE_PLUGIN_DIRS 环境变量（见官方文档）
```

启动后 skill 以 `/dumb-ppt:<skill-name>` 形式调用。

> 启动方式（会话参数 vs 环境变量自动加载）尚未最终确定，见 [ADR-0001](docs/adr/0001-design-principles-ssot.md) 的后续决策。

## 用法

- **最快**：直接说"用 html-ppt 做一份关于 XX 的 PPT"，或 `/dumb-ppt:guizang-ppt-skill`
- **高质量**：先 `/dumb-ppt:humanize-ppt` 产出 6 份契约，确认大纲后再渲染
- 无论哪条路径，各 skill 都会先读取 `PHILOSOPHY.md` 并遵守 12 条原则

## 文档索引

- `PHILOSOPHY.md` — 12 条设计哲学（单一事实来源）
- `CONTEXT.md` — 术语与关系表
- `docs/adr/0001-design-principles-ssot.md` — 架构决策记录

## 来源

提取自 humanize-ppt-team 插件包的 skills/ 执行层。各技能目录保留原始 LICENSE。
