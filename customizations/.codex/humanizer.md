# Humanizer 中文写作偏好

**状态：停用，仅作备份。** 目前中文稿件使用 `wenqi-content-polish`，去除 AI 式表达优先用 `stop-slop`。以下是以往添加的本地规则，只有主动恢复 Humanizer 时才需合并。

## description 追加内容

用户说“AI 痕迹太重”“AI味太重”“太像 AI 写的”“去 AI 化”“不像人写的”或要求减少机器感时，使用此 skill 优化当前文本。

## Wenqi's local preferences

When Wenqi flags AI-sounding wording, apply this skill to the provided text or the current draft in the conversation. Match the original language. For Chinese text, also use the available `wenqi-content-polish` skill for structure and voice; use Humanizer to remove writing patterns.

For formal Chinese documents, keep a steady, direct, factual tone. Remove empty abstractions, inflated judgments, mechanical contrasts, forced parallel lists, and repeated summaries. Do not add casual banter, humor, personal anecdotes, or first-person reactions unless requested. Preserve meaningful headings, lists, and emphasis.

Keep all facts, numbers, names, technical terms, boundaries, and the writer's intended judgments. By default, return only the final rewrite. Provide diagnosis or intermediate drafts only when requested. These local preferences take precedence over the pasted-text output format below.
