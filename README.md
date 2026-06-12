# Codex Personal Skills

这是一套面向个人开发、只使用 Codex 的轻量 Skills。

它借鉴：

- Superpowers 的 skill 思路
- OpenSpec 的 active/archive 变更流程
- Spec-driven development
- Domain model as single source of truth

## 文件列表

```text
skills/
  feature-change.md
  domain-model-change.md
  api-change.md
  db-migration.md
  frontend-implementation.md
  backend-implementation.md
  code-review.md
```

## 建议用法

在项目根目录放：

```text
AGENTS.md
docs/
  prd.md
  user_flow.md
  domain_model.yaml
specs/
  active/
  archive/
skills/
generated/
migrations/
```

AGENTS.md        极简入口，常驻
skills/*.md      按任务加载
docs/*.md        按需要加载
specs/active/*   只在当前功能加载

## 如何让codex 渐进式加载
**初始化项目**
请读取 AGENTS.md。

这是第一次初始化产品，不要创建 specs/active。

请帮我创建：
1. docs/prd.md
2. docs/user_flow.md
3. docs/domain_model.yaml

**新功能**
请读取 AGENTS.md 和 skills/feature-change.md。

我要新增功能：Collection 公开分享。

请先创建 specs/active/add-collection-sharing/：
- proposal.md
- design.md
- tasks.md

在 spec 完成前不要写业务代码。

**改数据模型**
请读取 AGENTS.md 和 skills/domain-model-change.md。

我要给 Summary 增加 quotes 类型。
请判断是否需要更新 domain_model、generated 文件和 migration。

**前端代码**
请读取 AGENTS.md、skills/frontend-implementation.md、docs/user_flow.md、generated/types.ts、generated/openapi.yaml。

请实现 EpisodeDetailPage。

**后端代码**
请读取 AGENTS.md、skills/backend-implementation.md、docs/domain_model.yaml、generated/openapi.yaml。

请实现 POST /episodes。


AGENTS.md = 路由器
skills/*.md = 详细说明书
docs/*.md = 项目事实
specs/active = 当前任务上下文