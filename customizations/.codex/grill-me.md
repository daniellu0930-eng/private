# 保留 grill-me 入口

从安装清单中的 `skills/productivity/grilling` 获取完整流程，安装目录沿用 `grill-me`。将入口文件顶部的 YAML 替换为以下内容，正文沿用上游版本。不要再同时安装仅转发调用的同名入口。

```yaml
---
name: grill-me
description: Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree. Use when user wants to stress-test a plan, get grilled on their design, or mentions "grill me".
---
```
