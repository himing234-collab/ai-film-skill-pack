---
name: oiioii-animation-studio
description: |
  若用户意图已明确命中某个晋级 Skill（oiioii-production-pipeline / oiioii-crew-vs-single-shot / oiioii-character-asset-lock / oiioii-storyboard-production / oiioii-human-final-review），直接使用该 Skill，不必读本入口。
  OiiOii 多智能体动画工作流的来源路由入口：按用户意图分发到七角色接力、五步流程、角色/场景资产、九宫格分镜、定向修改、时间线与配乐、人工终审、模式路由、模型路由等能力卡；晋级为独立 Skill 的五项（production-pipeline / crew-vs-single-shot / character-asset-lock / storyboard-production / human-final-review）优先直接使用。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: router
  cangjie.bundle-id: bundle.oiioii-animation-studio
  cangjie.capability-count: 13
  cangjie.entrypoint-count: 6
---
# OiiOii 多智能体动画工作流 — 来源路由入口（compact pack）

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 单镜头效果生成、纯剪辑/加字幕、通用文案或单条图像提示词
- OiiOii 平台操作教程、定价、账号与积分问题
- 自研动画算法（时序GAN/3D卷积/VAE/TCN）——来源冲突 C1，不采信
- 18 维分镜拆解的完整清单（官方未公开，见 needs-review nr01）

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 先组织剧组，再生成镜头：镜头是约束内的执行结果，不是彼此独立的抽卡
2. 约束前置：故事定义约束 → 角色与场景固化约束 → 镜头在约束内生成 → 时间线与声音完成交付
3. 一致性是系统问题：用角色资产、场景资产和共享上下文共同约束，不靠每次重写提示词
4. 每一步可回看与修正：不是一键到底，人工终审七项通过后才放行
5. 多模型按任务路由：不靠单一模型硬扛所有子任务，注意相邻镜头的风格冲突
6. 单镜头直接用视频模型更简单：剧组模式只对多镜头、系列内容值得

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 用 OiiOii 的方式做一部动画短片；从一句话或剧本组织多镜头动画生产；七个智能体怎么分工、交接什么；怎么搭一个 AI 动画剧组 | references/capabilities/oiioii-production-pipeline.md | 已晋级为独立 Skill `oiioii-production-pipeline`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 这个项目该不该用多智能体剧组流程；要不要走完整动画生产流程；什么内容适合 OiiOii 这类工具 | references/capabilities/oiioii-crew-vs-single-shot.md | 已晋级为独立 Skill `oiioii-crew-vs-single-shot`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 角色跨镜头不一致怎么办；怎么锁定角色一致性；角色设定图要多视角吗；角色资产怎么建 | references/capabilities/oiioii-character-asset-lock.md | 已晋级为独立 Skill `oiioii-character-asset-lock`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 分镜怎么组织更稳定；九宫格分镜怎么做；分镜能不能并行生成；一格不满意要不要全部重做 | references/capabilities/oiioii-storyboard-production.md | 已晋级为独立 Skill `oiioii-storyboard-production`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| AI 动画成片怎么审片；交付前要检查什么；人工终审清单；这片子能不能发 | references/capabilities/oiioii-human-final-review.md | 已晋级为独立 Skill `oiioii-human-final-review`（已安装时优先直接使用；本卡仅作原文与背景补充） |
| 多镜头一致性怎么保证；角色/场景漂移的根因是什么；为什么提示词越写越长画面还是不稳 | references/capabilities/oiioii-consistency-as-system-constraint.md | references/capabilities/oiioii-character-asset-lock.md、references/capabilities/oiioii-scene-asset-definition.md、references/capabilities/oiioii-structured-handoff.md、references/capabilities/oiioii-production-pipeline.md |
| 多个 Agent 之间怎么交接不丢信息；编剧给角色设计师交什么；多智能体流程怎么容错 | references/capabilities/oiioii-structured-handoff.md | references/capabilities/oiioii-production-pipeline.md、references/capabilities/oiioii-consistency-as-system-constraint.md |
| 场景怎么保持一致；场景资产要定哪些字段；多个场景怎么统一风格 | references/capabilities/oiioii-scene-asset-definition.md | references/capabilities/oiioii-character-asset-lock.md、references/capabilities/oiioii-storyboard-production.md、references/capabilities/oiioii-consistency-as-system-constraint.md |
| 每个镜头生成完要检查什么；镜头之间衔接怎么查；逐镜验收标准 | references/capabilities/oiioii-per-shot-generation-check.md | references/capabilities/oiioii-storyboard-production.md、references/capabilities/oiioii-human-final-review.md、references/capabilities/oiioii-targeted-edit-via-agent.md |
| 角色细节不满意怎么改；改提示词还是让 Agent 改；怎么改才不会把满意的部分也改掉 | references/capabilities/oiioii-targeted-edit-via-agent.md | references/capabilities/oiioii-character-asset-lock.md、references/capabilities/oiioii-scene-asset-definition.md、references/capabilities/oiioii-per-shot-generation-check.md |
| 成片时间线怎么组织；AI 动画怎么配乐；Suno 提示词怎么写；一个镜头坏了要不要重做整片 | references/capabilities/oiioii-timeline-sound-delivery.md | references/capabilities/oiioii-storyboard-production.md、references/capabilities/oiioii-human-final-review.md、references/capabilities/oiioii-per-shot-generation-check.md |
| 我这个内容该选哪种创作模式；漫画转视频走哪个入口；MV 和剧情短片有什么区别 | references/capabilities/oiioii-creation-mode-routing.md | references/capabilities/oiioii-crew-vs-single-shot.md、references/capabilities/oiioii-production-pipeline.md |
| 不同镜头该用哪个模型；多个模型混用怎么避免风格冲突；OiiOii 支持哪些模型 | references/capabilities/oiioii-model-routing.md | references/capabilities/oiioii-storyboard-production.md、references/capabilities/oiioii-consistency-as-system-constraint.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 用户只需要一个镜头或一段无前后依赖的画面 → 直接用视频模型，不启动本流程
- 受众、长度、核心冲突未确认 → 停在步 01，不进入角色锁定
- 角色或场景资产未锁定 → 不进入批量逐镜生成
- 终审七项任一未通过 → 不放行交付
- 要求逐帧复刻他人视频 → 停止并提示版权风险
