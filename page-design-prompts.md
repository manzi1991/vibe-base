# Minimal Page Design Prompts

## Design Page

```text
请读取 AGENTS.md 和 skills/page-design.md。

请根据 docs/user_flow.md、docs/domain_model.yaml、generated/types.ts、generated/openapi.yaml，
为【页面名称】输出页面设计方案。

要求：
- 不写代码
- 不发明字段
- 包含 loading / empty / error / success
- 风格现代、简洁、SaaS、内容优先
```

## Generate Figma / v0 Prompt

```text
请读取 skills/page-design.md。

请为【页面名称】生成一个 Figma / v0 / Lovable 可用的 UI prompt。

要求：
- 遵循 docs/user_flow.md
- 使用 generated/types.ts 中已有数据
- 不发明新功能
- 包含 loading / empty / error / success
```

## Implement Page

```text
请读取 AGENTS.md、skills/page-design.md、skills/frontend-implementation.md。

请实现【页面名称】。

要求：
- 使用 generated/types.ts
- API 遵循 generated/openapi.yaml
- 实现 loading / empty / error / success
- 不保留 mock data
```


<!-- 请读取 Agents.md 和 skills/page-design.md。

这个任务涉及页面设计，所以请同时读取 docs/design.md。

请根据 docs/user_flow.md、docs/domain_model.yaml、generated/types.ts、generated/openapi.yaml，
为 EpisodeDetailPage 输出页面设计方案。
不要发明字段，不要发明产品功能。 -->

<!-- 或者实现页面的时候说：
请读取 Agents.md、skills/page-design.md、skills/frontend-implementation.md、docs/design.md、generated/types.ts、generated/openapi.yaml。

请实现 EpisodeDetailPage。
要求遵循 docs/design.md 的视觉风格，并实现 loading / empty / error / success。 -->