# 第三方 Skill 安装清单

共 24 个不同的 Skill，按原安装位置列出 27 条记录。以下链接指向公开来源的具体版本，供按需恢复。未打包第三方文件，安装前请查看对应来源的使用条款和依赖。

## 恢复方法

打开条目链接，将包含 `SKILL.md` 的目录放到对应技能目录下，以清单中的目录名命名。上游入口位于仓库根目录时，保留仓库中的相关资源和脚本，不复制 Git 历史。已有同名技能时先比较版本，避免覆盖本地修改。只使用一个客户端时，同名项通常安装一份即可。

## .codex/skills

- [`stop-slop`](https://github.com/hardikpandya/stop-slop/tree/8da1f030185bdfe8471220585162991eaeb970e9)：检查套话和机械表达。
- [`grill-me`](https://github.com/mattpocock/skills/tree/5863806dd4e15c63174bee4e7515a4256792ecfa/skills/productivity/grilling)：分析取舍。恢复旧入口见下方说明。
- [`humanizer`](https://github.com/blader/humanizer/tree/b48c832f0f809c1b5658edbb838c2521b72f2413)：旧版，默认不安装、不启用。
- [`fireworks-tech-graph`](https://github.com/yizhiyanhua-ai/fireworks-tech-graph/tree/8a6972ba36959aaf3e7d6803fe6fb560f86aa823)：技术图和演示图。
- [`market-research-reports`](https://github.com/K-Dense-AI/scientific-agent-skills/tree/ec59a29a03d5c40f73ab40878df04860bc00e876/skills/market-research-reports)：市场调研。
- [`zhangxuefeng-skill`](https://github.com/alchaincyf/zhangxuefeng-skill/tree/38bbd944e2ecbd7ec0232a7448fcb27ab4710da0)：入口名称为 `zhangxuefeng-perspective`。
- [`hatch-pet`](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/hatch-pet)：公开参考版本，不保证与本地 v2 完全相同。
- [`pdf`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/pdf)
- [`pptx`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/pptx)
- [`skill-creator`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/skill-creator)

`grill-me` 使用上游的 `grilling` 正文，参见[入口适配](customizations/.codex/grill-me.md)。[Humanizer 中文偏好](customizations/.codex/humanizer.md)仅供归档。

## .agents/skills

- [`algorithmic-art`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/algorithmic-art)
- [`brand-guidelines`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/brand-guidelines)
- [`canvas-design`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/canvas-design)
- [`claude-api`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/claude-api)
- [`doc-coauthoring`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/doc-coauthoring)
- [`docx`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/docx)
- [`frontend-design`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/frontend-design)
- [`internal-comms`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/internal-comms)
- [`mcp-builder`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/mcp-builder)
- [`pdf`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/pdf)
- [`pptx`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/pptx)
- [`skill-creator`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/skill-creator)
- [`slack-gif-creator`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/slack-gif-creator)
- [`theme-factory`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/theme-factory)
- [`web-artifacts-builder`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/web-artifacts-builder)
- [`webapp-testing`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/webapp-testing)
- [`xlsx`](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/xlsx)

本目录的修订作者和助手名称适配，见[本地偏好](customizations/.agents/preferences.md)。
