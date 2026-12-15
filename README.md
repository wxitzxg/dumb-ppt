# PPT Skills for Claude Code

从「卡尔的人感PPT专家团」中抽取的 5 个 PPT 技能，整理为独立仓库，供 Claude Code 直接使用。

## 设计理念

> PPT is not an information container. PPT is an audience state-transfer artifact.

核心是 AST（Audience-State-Transfer）理论：先把原始材料"想清楚"，再渲染成幻灯片，避免渲染器直接吞原始材料导致的总结腔和结构混乱。

## 5 个技能与关系

| 技能 | 角色 | 定位 |
|---|---|---|
| `humanize-ppt` | O（上游大纲导演） | 把原始材料转成 6 份 AST 契约（brief / ast-outline / slide-plan / speaker-intent / asset-manifest / video-slots） |
| `guizang-ppt-skill` | P（渲染路径 A） | 中文稳定版，单文件 HTML，杂志风格，适合分享与 demo |
| `frontend-slides` | P（渲染路径 B） | 风格探索版，可部署 HTML + PDF/PPTX 导出，适合多方案对比 |
| `html-ppt` | C（后处理增强） | 演讲者模式（notes / 计时 / 前后页预览），36 主题视觉素材库 |
| `remotion-video-toolkit` | 视频动效 | 处理 `video_slots.json` 中的视频位，含渲染/字幕/转场规则 |

流水线：`humanize-ppt` → 选 `guizang` 或 `frontend-slides` 之一渲染 → `html-ppt` 做演讲模式增强 → `remotion` 补视频位。

**铁律**：P 层两条路径互斥，不可混用；C 层只做包装，不改写画面。

## 在 Claude Code 中安装

```bash
cp -r skills/* ~/.claude/skills/
# 重启 Claude Code，技能在启动时加载
```

## 用法

- **最快**：直接说"用 html-ppt 做一份关于 XX 的 PPT"，或 `/guizang-ppt-skill`
- **高质量**：先 `/humanize-ppt` 产出 6 份契约，确认大纲后再渲染

## 来源

提取自 humanize-ppt-team 插件包（含 agents/ 编排层和 rules/ 协作规则）。本仓库只保留 skills/ 执行层，符合 Claude Code 的 Skill-first 使用模式。
