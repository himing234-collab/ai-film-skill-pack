---
name: oiioii-character-asset-lock
description: |
  用户要做多角色/多镜头项目、需要锁定角色跨镜头一致性，或抱怨"角色崩坏/每镜像不同人"、问"角色设定图要不要多视角/角色资产怎么建"时使用。产出多视角设定与身份/服装/特征约束表。
  不适用于：只改一个已有角色细节（走 oiioii-animation-studio 路由入口的 targeted-edit-via-agent 卡）；场景资产（走 scene-asset-definition 卡）；单镜头无复用需求。英文 wardrobe drift / continuity sheet 细则见 character-continuity。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.oiioii.character-asset-lock
  cangjie.capability-revision: 3
  cangjie.bundle-id: bundle.oiioii-animation-studio
  cangjie.source-title: OiiOii 多智能体动画工作流
  cangjie.tags: ai-video, character, consistency, asset
---
<!-- capability_id: cap.oiioii.character-asset-lock | revision: 3 | status: active -->

# 角色资产锁定

## R — 原文

> 02 锁定角色｜生成多视角设定，并把身份、服装与特征保存为后续约束。
> 全局资产记忆库，上传角色参考图后，系统自动提取角色特征并存储，确保跨镜头角色形象稳定。
>
> — src-xhs-huoyaoxing，图 6 步 02 与图 3 角色一致性保障

## I — 方法论骨架

角色一致性不是"在每个镜头的提示词里把外貌写清楚"，而是**在镜头生成之前，把角色做成一份可继承的资产**。

这份资产有两个部分。第一部分是**多视角设定**：正面、侧面、背面等，让后续不同机位都有同一个体态与外观可参考，而不是只靠一张正面图让模型自己猜侧面。第二部分是**约束表**：身份（这个角色是谁、什么年龄/性格/体态）、服装（可识别的外观）、特征（脸型、发型、标志物、配色），这些被保存下来供后续镜头继承。

机制上对应两个动作：上传或生成参考图后**入库**（全局资产记忆库提取并存储特征）；生成后若形象不对，**定向修改**而不是重新抽卡（交互式调整）。顺序上，风格选择在角色设计之前——实测中角色设计师先给出风格选项，人选定水彩手绘后才按该风格设计角色。

原文未公开多视角张数、约束字段数、参考图权重；本卡给出的字段是实践约定，不是官方 schema。

## A1 — 应用示例

### 示例 1: 记者实测——水彩手绘角色
- **类型与来源**: reported_case；src-elsewhere-20 实测流程记录第 3 条
- **问题/输入**: 流浪猫主角，需要与后续场景、分镜风格一致
- **方法论的使用**: 角色设计师先给出数个风格选项 → 记者选水彩手绘 → 系统按该风格自动设计角色 → 后续场景设计师按同一风格生成场景
- **结论**: 风格选择先于角色设计；角色资产携带风格约束
- **结果**: 原文称场景"按同一美术风格"生成；未报告角色在多镜头中的漂移率

### 示例 2: 合成演练——小鸭子三视角与约束表
- **类型与来源**: 原书未提供此输入；以下为按原文规则设计的合成演练
- **问题/输入**: 角色"小鸭子"，水彩风格，需正面/侧面/背面
- **方法论的使用**: 选定水彩风格 → 生成三视角 → 填约束表：身份（幼年鸭子、怕水、好奇心强）、服装（无衣物，黄色绒毛）、特征（圆脸、短翅、橙色扁嘴、头顶一撮翘毛）
- **结论**: 产出三视角设定图 + 三列约束表
- **结果**: 演练输出可被后续镜头逐项引用；字段为实践约定

## A2 — 触发场景

### 用户会在什么情境下需要这个能力?
1. 项目有多个镜头，同一角色要在不同机位/景别出现
2. 用户抱怨"角色崩坏""每镜像不同人""发色/服装变了"
3. 用户在准备角色设定图，问要不要多视角、要定哪些字段
4. 用户要给后续镜头一份可引用的角色约束

### 语言信号
- "角色一致性怎么保证"
- "角色每镜都不一样 / 角色崩了"
- "角色设定图要做几个角度"
- "角色卡要写什么"
- "character sheet / multi-view / consistency / identity lock"

### 与相邻能力的区分
- 与 `oiioii-consistency-as-system-constraint` 的区别: 那张解释"为什么靠资产不靠提示词"并做根因诊断；本卡是建资产的具体操作
- 与 `oiioii-targeted-edit-via-agent` 的区别: 那张改已有角色；本卡从零建
- 与 `oiioii-scene-asset-definition` 的区别: 那张建场景；本卡建角色；两者风格必须一致

## E — 可执行步骤

**必需输入**: 角色清单（来自剧本）；已选美术风格；可选的角色参考图；每个角色的叙事功能
**交付物与完成标准**: 每个主要角色一份多视角设定 + 一张身份/服装/特征约束表；约束表可被分镜与逐镜生成直接引用；风格列与场景卡一致

1. **选风格**（owner: 人 + 艺术总监）
   - 动作: 角色设计师给出 2–4 个风格选项；人选定一个
   - 完成标准: 风格被记录为全片约束，后续角色与场景均继承
   - 判停: 风格未定 → 不设计角色
2. **识别角色**
   - 完成标准: 从剧本列出全部出场角色；标注主要/次要
3. **生成多视角设定**
   - 完成标准: 每个主要角色至少正面/侧面/背面（三视角为实践约定，非官方）；同一角色各视角可辨识为同一人
4. **填写约束表**
   - 完成标准: 身份/服装/特征三列非空；特征列至少含脸型、发型、标志物、配色四项（实践约定）
5. **入库**
   - 完成标准: 设定图与约束表被保存为全局资产；后续镜头引用同一份
6. **复核**
   - 完成标准: 抽 1–2 个非设定视角（如远景/背影）检查是否仍可辨识

## B — 边界

### 不要在以下情况使用
- 只有一个镜头且角色不再出现 → 无需资产化
- 只想改已有角色的一个细节 → 走 oiioii-animation-studio 路由入口（targeted-edit-via-agent 卡）
- 需要的是场景/环境 → 走 oiioii-animation-studio 路由入口（scene-asset-definition 卡）

### 作者警告的失败模式
- 角色只存在于单张参考图或单个镜头 → 跨镜头脸型/发型/服装随机重组（ce03 角色崩坏）
- 用每次重写提示词维持一致性 → 提示词越写越长仍不稳（ce02）
- 对不满意的角色反复抽卡 → 已满意的部分一起洗掉（ce04）

### 作者的盲点 / 来源局限
- 全局资产记忆库的特征提取算法、存储结构、修改范围控制未公开
- 多视角张数、约束字段数、参考图权重无官方口径；本卡字段为实践约定
- 无跨镜头漂移率的量化数据

### 容易混淆的邻近能力
- targeted-edit-via-agent：改已有 vs 从零建
- scene-asset-definition：角色 vs 场景
- consistency-as-system-constraint：诊断 vs 操作

## 相关能力

- depends-on: oiioii-production-pipeline（步 02 的字段级展开）
- composes-with: oiioii-scene-asset-definition（同一风格约束）, oiioii-storyboard-production（分镜引用角色图）
- contrasts-with: oiioii-targeted-edit-via-agent（建 vs 改）

## 配套资源

路径相对于本文件；脚本需先检查运行条件，不因附带而自动执行。

- [resources/role-enhancements.md](resources/role-enhancements.md)
- [resources/roles/00-loading-rules.md](resources/roles/00-loading-rules.md)
- [resources/roles/03-character.md](resources/roles/03-character.md)
