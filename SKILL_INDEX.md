# SKILL_INDEX｜通用小说创作 Skill 索引

> 仓库快照版本：0.1.2｜更新：2026-12-01
> 权威仓库：wenzhong0606-dev/novel-creation-skills

## 当前可调用模块

**目前没有正式发布或可默认调用的Skill模块。**

架构、治理和集成规范是体系文档，不是可直接调用的Skill。下列候选仅为Draft，不得登记为已启用或成熟模块。

| Skill ID | 名称 | 版本 | 成熟度 | 生命周期 | 入口路径 | 状态 |
|---|---|---|---|---|---|---|
| — | 暂无 | — | — | — | — | 尚未开发 |

## 体系与治理文档

- [体系架构](docs/architecture/novel-creation-skill-architecture-v0.1.md)
- [仓库与版本治理规范](docs/governance/skill-repository-and-versioning-v1.0.md)
- [ChatGPT Project—GitHub调用规范](docs/integration/chatgpt-project-github-skill-calling-v1.0.md)

## 登记规则

只有同时具备同一锁定版本的`manifest.yaml`、`SKILL.md`及必要的发布和验证记录，才可进入本索引。项目级使用还必须由对应项目的`PROJECT_SKILLS.md`锁定完整Commit SHA。


## 候选开发（Draft｜未启用、不可作为正式默认调用）

| Skill ID | 名称 | 版本 | 成熟度 | 生命周期 | 入口路径 | 状态 |
|---|---|---|---|---|---|---|
| workflow-longform-chapter-creation | 长篇小说章节创作与首稿验收 | 0.4.4 | Draft | Active | skills/workflows/workflow-longform-chapter-creation/SKILL.md | 0.1.0—0.3.0三轮未达准入；0.4.0 S02失败；0.4.4场景必要性门禁待回归 |
| story-event-and-mystery-design | 核心事件与悬疑设计 | 0.1.2 | Draft | Active | skills/specialized/story-event-and-mystery-design/SKILL.md | 初始封装，候选调度契约已建立，实际集成未验证 |
| workflow-character-design | 人物体系与行动设计 | 0.1.2 | Draft | Active | skills/workflows/workflow-character-design/SKILL.md | 初始封装，候选调度契约已建立，实际集成未验证 |
| workflow-emotional-architecture | 情绪架构与关系体验 | 0.1.2 | Draft | Active | skills/workflows/workflow-emotional-architecture/SKILL.md | 初始封装，候选调度契约已建立，实际集成未验证 |
| literary-narrative-realization | 文学叙述与首读体验 | 0.1.2 | Draft | Active | skills/specialized/literary-narrative-realization/SKILL.md | 初始封装，候选调度契约已建立，实际集成未验证 |
| chapter-sequence-and-field-events | 连续章节与现场事件设计 | 0.1.4 | Draft | Active | skills/specialized/chapter-sequence-and-field-events/SKILL.md | 候选调度契约已建立，实际集成未验证 |
| professional-continuity-audit | 专业可行性与连续性审计 | 0.1.3 | Draft | Active | skills/specialized/professional-continuity-audit/SKILL.md | 候选调度契约已建立，实际集成未验证 |
| workflow-longform-story-planning | 长篇故事与单元规划 | 0.1.2 | Draft | Active | skills/workflows/workflow-longform-story-planning/SKILL.md | 候选调度契约已建立，实际集成未验证 |
| longitudinal-character-development | 长期人物成长与关系演进 | 0.1.2 | Draft | Active | skills/specialized/longitudinal-character-development/SKILL.md | 候选调度契约已建立，实际集成未验证 |
| world-timeline-and-return-continuity | 多世界时间与回访连续性 | 0.1.2 | Draft | Active | skills/specialized/world-timeline-and-return-continuity/SKILL.md | 候选调度契约已建立，实际集成未验证 |
| foreshadowing-and-promise-lifecycle | 伏笔与悬念生命周期 | 0.1.2 | Draft | Active | skills/specialized/foreshadowing-and-promise-lifecycle/SKILL.md | 候选调度契约已建立，实际集成未验证 |
| workflow-literary-revision | 文学择优修订与版本保护 | 0.1.3 | Draft | Active | skills/workflows/workflow-literary-revision/SKILL.md | 候选调度契约已建立，实际集成未验证 |
| workflow-creative-method-research | 创作方法研发与评审治理 | 0.1.3 | Draft | Active | skills/workflows/workflow-creative-method-research/SKILL.md | 候选调度契约已建立，实际集成未验证 |
| novel-project-orchestrator | 小说项目总控 | 0.1.3 | Draft | Active | skills/orchestrator/novel-project-orchestrator/SKILL.md | 调度契约已封装，未验证 |

候选模块只有在完成隔离真实任务试用、输入输出与边界验证、回归评测后，才可申请提升成熟度；项目级采用仍须锁定精确Commit SHA并经项目批准。
