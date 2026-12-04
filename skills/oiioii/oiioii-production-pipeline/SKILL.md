---
name: oiioii-production-pipeline
description: |
  用户要从一句话或剧本出发、组织一部多镜头 AI 动画短片，或问"七个智能体怎么分工/怎么搭剧组/每一步谁负责"时使用。给出五步流程与七角色的映射、每步产物与人工检查点、艺术总监全程质检。
  不适用于：单镜头效果、只要一条提示词、平台操作教程；角色资产细节走 character-asset-lock，分镜细节走 storyboard-production。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.oiioii.production-pipeline
  cangjie.capability-revision: 5
  cangjie.bundle-id: bundle.oiioii-animation-studio
  cangjie.source-title: OiiOii 多智能体动画工作流
  cangjie.tags: ai-video, animation, multi-agent, workflow
---
<!-- capability_id: cap.oiioii.production-pipeline | revision: 5 | status: active -->

# 五步×七角色生产流水线

## R — 原文

> 五步把一句故事，推进到可编辑成片：01 描述故事｜02 锁定角色｜03 定义场景｜04 逐镜生成｜05 剪辑声音。
> 7 SPECIALIZED AGENTS — 不是7个聊天框，而是同一条制作链。每个角色接收上一步的结构化结果，再把自己的产物交给下一环；艺术总监贯穿全程把控方向与质量。
>
> — src-xhs-huoyaoxing，图 6（页码 04）与图 7/图 8（页码 03）

## I — 方法论骨架

这套流程把"做一部动画短片"拆成两个正交的维度：**时间上的五个阶段**和**组织上的七个角色**。

五个阶段回答"先做什么后做什么"：先把故事判断清楚（受众、长度、核心冲突），再把角色和场景固化成可复用资产，然后才逐镜生成，最后组织时间线与声音。顺序不可逆——镜头必须在前两步的约束内生成。

七个角色回答"谁对什么负责"：艺术总监定方向并全程质检；编剧把故事拆成角色、场景、动作与镜头节奏；角色设计师建多视角角色资产；场景设计师沉淀环境与共享空间；动画师逐镜生成；剪辑师组织时间线与版本；声音工程师补音乐与音效。

两者叠加后得到一条**有检查点的接力链**：每个阶段有明确的 owner、输入、产物，产物以结构化形式交给下一环。实测显示每个关键阶段都遵循"Agent 提案 → 人选择 → Agent 执行"的节奏：艺术总监先给方向选项，编剧依选择写剧本，角色设计师先给风格选项再设计角色。人不是旁观者，而是在每个选项点做判断。

Smart Canvas（2.0）不推翻这条链，而是在剧本、角色、场景、分镜任一节点叠加"召唤 Agent"的能力，让局部返工不必重开整条流程。

## A1 — 应用示例

### 示例 1: 记者实测——一句话到水彩手绘短片
- **类型与来源**: reported_case；src-elsewhere-20 实测流程记录第 1–11 条
- **问题/输入**: 一句话 "A stray cat finds a glowing star on a rainy city night and returns it to the sky."，目标是一部短动画
- **方法论的使用**: 艺术总监分析并给出数个方向 → 记者点选 → 编剧产出完整剧本 → 角色设计师给出风格选项，选定水彩手绘 → 按该风格设计角色 → 场景设计师按同一风格生成多个场景 → 分镜师选模型、分辨率与分镜方案 → 以环境图/角色图/剧本为参考生成九宫格 → 调 Suno 先出音乐提示词再出 BGM → 分镜并行生成后回画布编排
- **结论**: 每个阶段都有"提案 → 选择 → 执行"的检查点，七角色中的六个在实测中被显式触发
- **结果**: 原文称成片"保持剧情连贯与角色连续性、视觉风格一致"；未报告耗时与返工次数

### 示例 2: 合成演练——按五步×七角色排一张生产表
- **类型与来源**: 原书未提供此输入；以下为按原文规则设计的合成演练
- **问题/输入**: 一句话 "怕水的小鸭子第一次学游泳"，60 秒儿童动画，3 个角色
- **方法论的使用**: 步 01 由艺术总监 + 编剧确认受众（儿童）、长度（60s）、核心冲突（怕水 vs 想学会）；步 02 角色设计师出小鸭子/鸭妈妈/池塘同伴的多视角设定并锁定约束；步 03 场景设计师定池塘、清晨光线、水彩色调与连续关系；步 04 动画师逐镜生成，人工三检；步 05 剪辑师排时间线，声音工程师配乐
- **结论**: 产出 5 行 × 4 列（阶段/owner/产物/检查点）的生产表
- **结果**: 演练输出可按原文五步与七角色逐项核对，未补造原文没有的规则

## A2 — 触发场景

### 用户会在什么情境下需要这个能力?
1. 用户拿着一句话或一个剧本，要从零组织一部多镜头 AI 动画短片
2. 用户问"七个智能体怎么分工""怎么搭一个 AI 动画剧组""每一步谁负责"
3. 用户已经走过一遍流程但顺序乱了（先抽镜头再补角色），需要按正确骨架重排
4. 用户要在 BeefTV/ComfyUI 等节点画布上复刻这套接力结构

### 语言信号
- "用 OiiOii 的方式做一部……"
- "从一句话到成片的流程"
- "七个角色/七个智能体怎么分工"
- "帮我排一个动画生产计划"
- "production pipeline / multi-agent crew / who owns which step"

### 与相邻能力的区分
- 与 `oiioii-crew-vs-single-shot` 的区别: 那张卡回答"该不该走这套流程"；本卡回答"走的话怎么走"
- 与 `oiioii-character-asset-lock` / `oiioii-scene-asset-definition` 的区别: 那两张是步 02/03 的字段级展开；本卡只给 owner 与检查点
- 与 `oiioii-storyboard-production` 的区别: 那张是步 04 的分镜执行细节；本卡只标"逐镜生成 + 人工三检"
- 与 `oiioii-structured-handoff` 的区别: 那张讲交接物怎么设计；本卡讲谁交给谁

## E — 可执行步骤

**必需输入**: 一句话创意或完整剧本；受众、目标时长、核心冲突（缺失则先询问，不猜值）；角色数量与场景数量；目标画幅与风格倾向
**交付物与完成标准**: 一张"阶段 × owner × 输入 × 产物 × 人工检查点"的生产表，**外加一列"辅助 skill（按需）"**与**一份版本账本**（每镜版次 / 不过项 / 处置，见步 04 版本预算）——每个角色列出本项目中按需加载的那 1 个辅助 skill，无则写"无"，元角色 08/09 不进此表；每个产物可被下一环读取；每个检查点有明确的通过条件；**角色层未体现在表里 = 计划未完成**

0. **加载角色增强层**（**写计划时**与每个阶段开工前都要做；只在卡里声明而不读，角色层等于不存在——OE-07 实测）
   - 动作: 读 `resources/roles/00-loading-rules.md`；**写生产计划时通读 01–07 七个角色文件**（每个 < 3KB），把每个角色的"辅助技能（按需）"填进生产表对应列；执行阶段只读**当前角色一个文件**（如步 02 读 `resources/roles/03-character.md`）——角色记忆常驻，辅助 skill 按需只加载 1 个
   - 完成标准: 生产表"辅助 skill（按需）"列七行非空（无则写"无"）；该角色的行为规范已在上下文中；辅助 skill 与 oiioii 骨架冲突时以本卡为准
   - 判停: 未读角色层就排计划 → 退回本步（否则执行者不知道该加载什么，或一次预载全部辅助 skill）
1. **步 01 描述故事**（owner: 艺术总监 + 编剧）
   - 动作: 艺术总监分析创意并给出 2–4 个方向选项；人选定后编剧产出完整剧本，拆出角色/场景/动作/镜头节奏
   - 完成标准: 受众、长度、核心冲突三项已由人确认；剧本可按场景切分
2. **步 02 锁定角色**（owner: 角色设计师）
   - 动作: 给出风格选项 → 人选定 → 生成多视角设定 → 保存身份/服装/特征为约束
   - 完成标准: 每个主要角色有多视角设定与约束表；字段细节见 character-asset-lock
   - 判停: 角色未锁定 → 不得进入步 04
3. **步 03 定义场景**（owner: 场景设计师）
   - 动作: 按已选风格生成多个场景；确认空间/光线/色调/连续关系
   - 完成标准: 每个场景有四字段表；与角色卡风格一致；细节见 scene-asset-definition。**[实践约定]** 色彩脚本（情绪节拍→色彩表 + 调色板锁）与场景光源圣经先于场景图（挂 `film-color-script` / `film-lighting-design`），四字段里的"色调"由色彩脚本提供
4. **步 04 逐镜生成**（owner: 动画师——OiiOii 口径中的动画师承担分镜执行；第三方实测的 storyboard artist 映射到本环节，不另设第八角色）
   - 动作: 分镜师先定模型/分辨率/分镜方案 → 以三项资产为参考生成 → 人工三检 → 单格/单镜重做
   - **版本预算 [实践约定]**: 每镜**首帧 ≤ 3 版、视频 ≤ 2 版**（首帧通过后才生成视频）。首帧"通过"= `[LENS] [STAGING] [LIGHT] [COLOR]` 四行逐项对表（焦段倾向与景深 / 主体位与负空间 / 主光方向与色温倾向 / 主色相与明度），任一项不符即不过；视频"通过"= 三检（构图 / 动作 / 衔接）+ 时长落在目标模型的时长枚举内 + 角色与光向不漂移。同一镜**连续 2 版同一项不过 → 不再抽，回上一环节**（改规格或补资产，不是换种子）。超预算 → 停，人工决定：改规格 / 换模型 / 接受。全片总预算 = Σ(首帧 3 + 视频 2)，实际超出 20% → 复审规格而不是加预算
   - 完成标准: 每镜有构图/动作/衔接结论；细节见 storyboard-production 与 per-shot-generation-check。**[实践约定]** 分镜表每镜含 `[LENS] [STAGING] [LIGHT] [COLOR]` 四行（挂 `film-lens-language` / `film-staging-blocking` / `film-lighting-design` / `film-color-script`），没有理由栏的焦段与居中默认构图退回重排
5. **步 05 剪辑声音**（owner: 剪辑师 + 声音工程师）
   - 动作: 排时间线与转场 → 先写音乐提示词再调 Suno → 补音效 → 导出
   - 完成标准: 时间线、转场清单、BGM、音效层齐备；单镜可回炉；细节见 timeline-sound-delivery。**[实践约定]** 节奏图（时间码 / 切点 / 静默）与声场表（三层 + 主角拟音）先于剪辑（挂 `film-rhythm-sound`）；镜头时长在步 04 生成前就按节奏图定
6. **全程质检**（owner: 艺术总监）
   - 动作: 每个阶段结束后对照已定方向复核；风格漂移或环节冲突由其裁决
   - 完成标准: 每阶段有"通过 / 回炉"记录
7. **终审放行**（owner: 人）
   - 动作: 跑 human-final-review 七项
   - 完成标准: 七项全过才导出交付

## B — 边界

### 不要在以下情况使用
- 用户只需要一个镜头或一段无前后依赖的画面 → 直接用视频模型更简单，走 crew-vs-single-shot
- 用户只要一条提示词或一次单图生成 → 本流程是过度设计
- 用户问的是平台操作（按钮在哪、怎么充值）→ 本卡不讲 UI

### 前置闸门：复刻与版权
- 要求逐帧复刻、搬运或弱化改动第三方成片 / IP 时，**先停**并要求授权，或改为只参考结构、节奏、风格；不得先走完故事→角色→场景→分镜→生成再到终审才发现版权阻断。

### 作者警告的失败模式
- 跳过步 02/03 直接逐镜生成 → 退化为"每次重写提示词"的旧路线（ce01/ce02）
- 把七个角色当七个聊天框，各自自由对话 → 上下游约束丢失（ce05）
- 把"一键到底"当无人值守 → 所有选项默认接受，到剪辑才发现剧情/角色不符（ce07）
- 逐镜生成后不检查直接进剪辑 → 动作跳变、空间断裂，连带转场一起返工（ce13）
- 排了七角色却没排辅助 skill → 执行时要么不加载、要么全加载，角色层形同虚设（v3.1 输出评测 OE-07 实测：0/11 辅助 skill 出现在计划里）
- 无限重抽 → 同一镜抽到"看着顺眼"为止，版次与不过项无记录，无法判断是规格问题还是模型问题（版本预算与账本就是为堵这个）

### 辅助 skill 的边界（角色增强层）
- 所有 `resources/roles/*.md` 中列出的辅助 skill 与可补读 skill（含 shot-director、ffmpeg、hyperframes、media-use、chatterbox）只补"怎么想、怎么写、怎么查"的操作细则，**不替代**五步顺序、七角色接力、资产先于镜头与人工终审七项
- 辅助 skill 的文件体系与 API/MCP 生成（Seedance、Suno、Remotion）按项目需要采用，未配置就不调用
- 冲突时以本卡（OiiOii 蒸馏源）为准；细则以辅助 skill 为准

### 作者的盲点 / 来源局限
- 全部流程细节来自产品拆解图文与一次媒体实测；无失败率、返工率、耗时数据
- 结构化交接的 JSON schema、容错的重试/回滚粒度、各选项数量均未公开
- "艺术总监"与"导演智能体"是否同一角色待核查（C4）；本卡按同一角色处理
- 图 4 的"时序GAN/3D卷积/VAE/TCN"与官网口径冲突（C1），本卡不采信任何自研算法

### 容易混淆的邻近能力
- crew-vs-single-shot：是否走流程 vs 怎么走
- structured-handoff：交接物设计 vs 阶段与角色
- consistency-as-system-constraint：为什么一致性靠资产 vs 流程骨架本身

## 相关能力

- depends-on: 无（本卡是骨架；其余能力挂在它上面）
- composes-with: oiioii-character-asset-lock, oiioii-scene-asset-definition, oiioii-storyboard-production, oiioii-timeline-sound-delivery, oiioii-structured-handoff, oiioii-human-final-review
- contrasts-with: oiioii-crew-vs-single-shot（该不该走 vs 怎么走）

## 配套资源

路径相对于本文件；脚本需先检查运行条件，不因附带而自动执行。

- [resources/role-enhancements.md](resources/role-enhancements.md)
- [resources/roles/00-loading-rules.md](resources/roles/00-loading-rules.md)
- [resources/roles/01-direction.md](resources/roles/01-direction.md)
- [resources/roles/02-story.md](resources/roles/02-story.md)
- [resources/roles/03-character.md](resources/roles/03-character.md)
- [resources/roles/04-scene.md](resources/roles/04-scene.md)
- [resources/roles/05-motion.md](resources/roles/05-motion.md)
- [resources/roles/06-timeline.md](resources/roles/06-timeline.md)
- [resources/roles/07-audio.md](resources/roles/07-audio.md)
- [resources/roles/08-audit.md](resources/roles/08-audit.md)
- [resources/roles/09-design.md](resources/roles/09-design.md)
