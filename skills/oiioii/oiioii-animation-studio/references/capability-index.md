# 能力索引（完整版）

| capability_id | 标题 | 重要度 | 意图 | 关键词 | 能力卡 |
|---|---|---|---|---|---|
| cap.oiioii.production-pipeline | 五步×七角色生产流水线 | critical | 用 OiiOii 的方式做一部动画短片；从一句话或剧本组织多镜头动画生产；七个智能体怎么分工、交接什么；怎么搭一个 AI 动画剧组 | oiioii、多智能体、七角色、五步流程、艺术总监、编剧、角色设计师、场景设计师、动画师、剪辑师、声音工程师、production pipeline、multi-agent crew | capabilities/oiioii-production-pipeline.md |
| cap.oiioii.crew-vs-single-shot | 剧组模式 vs 直接用视频模型 | high | 这个项目该不该用多智能体剧组流程；要不要走完整动画生产流程；什么内容适合 OiiOii 这类工具 | 适用范围、单镜头、多镜头、剧组模式、过度设计、scope、when-to-use、crew mode | capabilities/oiioii-crew-vs-single-shot.md |
| cap.oiioii.character-asset-lock | 角色资产锁定 | critical | 角色跨镜头不一致怎么办；怎么锁定角色一致性；角色设定图要多视角吗；角色资产怎么建 | 角色一致性、角色崩坏、多视角、角色设定、身份、服装、特征、全局资产记忆库、character sheet、consistency | capabilities/oiioii-character-asset-lock.md |
| cap.oiioii.storyboard-production | 分镜生产：九宫格、三项引用、单格重做、并行编排 | critical | 分镜怎么组织更稳定；九宫格分镜怎么做；分镜能不能并行生成；一格不满意要不要全部重做 | 分镜、九宫格、9-grid、storyboard、单格重做、并行生成、分镜方案、景别、shot list | capabilities/oiioii-storyboard-production.md |
| cap.oiioii.human-final-review | 人工终审七项质量门 | high | AI 动画成片怎么审片；交付前要检查什么；人工终审清单；这片子能不能发 | 审片、终审、质量门、放行、版权、品牌规范、中文文字、口型、事实核查、review checklist | capabilities/oiioii-human-final-review.md |
| cap.oiioii.consistency-as-system-constraint | 一致性是系统约束而非提示词重写 | high | 多镜头一致性怎么保证；角色/场景漂移的根因是什么；为什么提示词越写越长画面还是不稳 | 一致性、系统约束、提示词重写、漂移、资产、共享上下文、consistency、drift、root cause | capabilities/oiioii-consistency-as-system-constraint.md |
| cap.oiioii.structured-handoff | 结构化交接与三重可靠性机制 | high | 多个 Agent 之间怎么交接不丢信息；编剧给角色设计师交什么；多智能体流程怎么容错 | 结构化交接、JSON、工作流编排、容错、子任务、交接物、handoff、orchestration、fault tolerance | capabilities/oiioii-structured-handoff.md |
| cap.oiioii.scene-asset-definition | 可复用场景资产定义 | high | 场景怎么保持一致；场景资产要定哪些字段；多个场景怎么统一风格 | 场景资产、环境、空间、光线、色调、连续关系、风格继承、scene、environment、location | capabilities/oiioii-scene-asset-definition.md |
| cap.oiioii.per-shot-generation-check | 逐镜生成与人工三检 | high | 每个镜头生成完要检查什么；镜头之间衔接怎么查；逐镜验收标准 | 逐镜生成、三检、构图、动作、衔接、验收、重做、per-shot、continuity check | capabilities/oiioii-per-shot-generation-check.md |
| cap.oiioii.targeted-edit-via-agent | 定向修改：Prompt 与 Agent 双入口 + 画布就地改 | high | 角色细节不满意怎么改；改提示词还是让 Agent 改；怎么改才不会把满意的部分也改掉 | 定向修改、Prompt 手改、Agent 对话、交互式调整、重抽、保留项、修改项、Smart Canvas、edit | capabilities/oiioii-targeted-edit-via-agent.md |
| cap.oiioii.timeline-sound-delivery | 时间线、剪辑与 Suno 配乐交付 | high | 成片时间线怎么组织；AI 动画怎么配乐；Suno 提示词怎么写；一个镜头坏了要不要重做整片 | 时间线、剪辑、转场、配乐、Suno、音乐提示词、音效、导出、timeline、BGM、score | capabilities/oiioii-timeline-sound-delivery.md |
| cap.oiioii.creation-mode-routing | 五种创作模式路由 | medium | 我这个内容该选哪种创作模式；漫画转视频走哪个入口；MV 和剧情短片有什么区别 | 创作模式、快速生视频、剧情短片、MV、漫画转视频、衍生品、入口、routing、mode | capabilities/oiioii-creation-mode-routing.md |
| cap.oiioii.model-routing | 多模型按任务动态路由 | medium | 不同镜头该用哪个模型；多个模型混用怎么避免风格冲突；OiiOii 支持哪些模型 | 多模型、动态路由、模型选择、Sora2、Kling、Seedance、GPT-image、风格冲突、model routing | capabilities/oiioii-model-routing.md |
