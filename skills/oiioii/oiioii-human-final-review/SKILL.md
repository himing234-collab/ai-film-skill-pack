---
name: oiioii-human-final-review
description: |
  用户要把一部 AI 动画/短片当成可交付成片，或问"审片查什么""交付前检查什么""能不能发"时使用。按七项逐条给出通过/待修/阻断结论与返工清单，任一未通过不放行。
  不适用于：单镜头三检（走 oiioii-animation-studio 路由入口（per-shot-generation-check 卡））；平台内容审核规则；法律意见（本卡只做风险清单，不替代法律判断）。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.capability-id: cap.oiioii.human-final-review
  cangjie.capability-revision: 3
  cangjie.bundle-id: bundle.oiioii-animation-studio
  cangjie.source-title: OiiOii 多智能体动画工作流
  cangjie.tags: ai-video, review, quality-gate, deliverable
---
<!-- capability_id: cap.oiioii.human-final-review | revision: 3 | status: active -->

# 人工终审七项质量门

## R — 原文

> 脚本节奏、人物一致性、中文文字、口型与声音、版权、品牌规范和最终事实仍需人工终审。
> 关键不是"一键到底"：每一步都允许回看与修正；高质量项目仍需要人负责故事判断、事实、版权与最终质量。
>
> — src-xhs-huoyaoxing，图 1 正文与图 6 底注

## I — 方法论骨架

"生成完成"只表示流程走完，不表示作品可交付。终审是把工作流产物变成可信交付物的最后一道门，而且是**人**负责，不是 Agent 自评。

七项按风险类别分组：**叙事**（脚本节奏）、**视觉**（人物一致性）、**文字**（中文文字正确性）、**声音**（口型与声音）、**法律**（版权）、**合规**（品牌规范）、**事实**（最终事实）。每项的失败表现不同，发现后应回到对应环节修正，而不是在成片上打补丁。

成片层建议先做一次最低视觉验收（剧情连贯、角色连续、风格统一；这是实践建议，非源方法的强制前置），再跑七项终审。任一项未通过 → 不放行。

原文未给每项的通过阈值与责任角色；本卡的阈值是实践约定。中文文字、口型与声音在公开材料中没有质量数据，必须实际听看后判断，不能凭 Agent 报告放行。

## A1 — 应用示例

### 示例 1: 记者实测——成片三一致
- **类型与来源**: reported_case；src-elsewhere-20 实测流程记录第 11 条
- **问题/输入**: 水彩流浪猫短片成片
- **方法论的使用**: 检查剧情连贯、角色连续、视觉风格一致
- **结论**: 原文称三项均保持
- **结果**: 未报告七项终审的执行情况（版权/品牌/事实未提及）

### 示例 2: 合成演练——客户品牌片终审
- **类型与来源**: 原书未提供此输入；以下为按原文规则设计的合成演练
- **问题/输入**: 一部 60 秒成片，含中文字幕与 BGM，品牌为客户
- **方法论的使用**: 七项逐条：脚本节奏（过）/ 人物一致性（第 5 镜发色漂移，待修）/ 中文文字（字幕"在"误为"再"，待修）/ 口型与声音（角色对白口型不同步，待修）/ 版权（BGM 来源不明，阻断）/ 品牌规范（logo 位置错，待修）/ 最终事实（产品参数与客户资料不符，阻断）
- **结论**: 不放行；输出返工清单
- **结果**: 演练输出可逐项回溯到环节（角色→步 02；字幕→后期；BGM→步 05）

## A2 — 触发场景

### 用户会在什么情境下需要这个能力?
1. 一部 AI 动画/短片接近完成，用户问"能不能发"
2. 用户要给团队定一套审片口径
3. 用户在交付前发现字幕、口型、BGM 来源、品牌元素有问题，想知道查哪些
4. 用户要把"生成成功"与"可交付"区分开

### 语言信号
- "帮我审片 / 这片能不能发"
- "交付前要检查什么"
- "终审清单 / 审片清单"
- "字幕、口型、版权、品牌、事实怎么查"
- "review / QC / final check / can I ship"

### 与相邻能力的区分
- 与 `oiioii-per-shot-generation-check` 的区别: 那张是逐镜三检（构图/动作/衔接）；本卡是成片级七项
- 与 `oiioii-consistency-as-system-constraint` 的区别: 那张诊断一致性根因；本卡只判定人物一致性这一项过不过
- 与 `oiioii-timeline-sound-delivery` 的区别: 那张做时间线与配乐；本卡审它们的产物

## E — 可执行步骤

**必需输入**: 成片或接近成片的工作流产物；品牌规范（如有）；版权来源记录；事实依据（产品/人物/事件）
**交付物与完成标准**: 七项逐条"通过 / 待修 / 阻断"结论 + 返工清单（含回溯环节）+ 放行/不放行

1. **脚本节奏**
   - 完成标准: 因果、节奏、镜头顺序成立；无断裂或拖沓
2. **人物一致性**
   - 完成标准: 跨镜头可辨识为同一角色；外观/身份/动作无漂移
3. **中文文字**
   - 完成标准: 字幕与画面文字无错字、无乱码、无断句错误（实际逐帧看）
4. **口型与声音**
   - 完成标准: 对白口型同步；音量/音质可接受（实际听）
5. **版权**
   - 完成标准: BGM、音效、素材、参考来源均有授权记录；无来源不明 → 阻断
6. **品牌规范**
   - 完成标准: logo、色彩、字体、称谓符合客户规范
7. **最终事实**
   - 完成标准: 产品参数、人物、事件与客户资料一致；不一致 → 阻断
8. **放行判定**
   - 完成标准: 七项全过才导出；任一阻断/待修 → 不放行，返工后重跑

## B — 边界

### 不要在以下情况使用
- 单镜头三检 → 走 oiioii-animation-studio 路由入口（per-shot-generation-check 卡）
- 用户要的是平台内容审核规则（各平台发布规范）→ 本卡不做平台合规
- 用户要法律意见 → 本卡只做版权风险清单，不替代法律判断

### 作者警告的失败模式
- 把 Agent 报告"已完成"当成可发布 → 字幕/口型/版权/事实只在发布后被指出（ce09）
- 把产品演示当一次交付保证 → 按零返工排期与承诺（ce08）
- 一键到底、所有选项默认接受 → 到剪辑才发现剧情或角色不符（ce07）

### 作者的盲点 / 来源局限
- 每项的通过阈值、责任角色、返工路由未公开
- 中文文字、口型、声音无公开质量数据（C7）
- 七项清单来自拆解者整理，官方页面未逐项列出

### 容易混淆的邻近能力
- per-shot-generation-check：单镜三检 vs 成片七项
- consistency-as-system-constraint：根因诊断 vs 一致性这一项的判定

## 相关能力

- depends-on: oiioii-production-pipeline（流程末端）
- composes-with: oiioii-per-shot-generation-check, oiioii-timeline-sound-delivery, oiioii-consistency-as-system-constraint

## 配套资源

路径相对于本文件；脚本需先检查运行条件，不因附带而自动执行。

- [resources/role-enhancements.md](resources/role-enhancements.md)
- [resources/roles/00-loading-rules.md](resources/roles/00-loading-rules.md)
- [resources/roles/01-direction.md](resources/roles/01-direction.md)
- [resources/roles/06-timeline.md](resources/roles/06-timeline.md)
