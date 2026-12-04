---
name: film-staging-blocking
description: |
  用户要设计多镜头 AI 视频的画面构图、人物站位与关系表达，或问"构图怎么定""人物站哪""怎么用画面表现孤独/控制/亲密""轴线怎么不穿"时使用。产出逐镜构图调度表（构图法则 / 主体九宫格位 / 前中后景 / 人物相对位置 / 运动起点→终点 / 轴线侧）和每镜"构图约束"行，写进首帧与视频提示词。
  不适用于：运镜轨迹（走 shot-director）、焦段景深（走 film-lens-language）、3D 场景建模、剪辑。
metadata:
  pack: film-language
  pack-version: v1-2026-12-02
  attached-roles: 动画师（分镜执行）, 场景设计师（空间布局，共享）
  source-type: 电影工艺实践约定 + 《包宝宝》拉片；非 OiiOii 蒸馏源
---
<!-- film-language card v1 | 实践约定，非蒸馏源 -->

# 构图与调度 Staging & Blocking

> 挂：动画师（分镜执行）；空间布局与场景设计师共享。来源标注：**[实践约定]** / **[拉片-Bao]**（`pilot/拉片-Bao.md` §4）/ **[小样]**。
> 参照片库：见 `film-color-script` 卡内 references 目录的《参照片库·情绪节拍》文件（K1 负空间、K3 对角，BeefTV 画布 65a1d824…）

## R — 依据

- **[拉片-Bao]** 框中框：门框、窗框、蒸笼的圆反复把人物"框住"，暗示控制与被控制；负空间表达孤独：母亲一个人在画面一角，大片空厨房；站位即关系：母子同框时的前后/左右/距离变化就是关系变化，和解时两人第一次**并肩**而非前后。
- **[实践约定]** 三层深度（前/中/后景）；180° 轴线；AI 调度必须写起止状态。
- **[小样]** 现状没有构图法则，只有"主体居中/低机位"这类默认。

## I — 原则

1. **站位即关系**：距离 / 角度 / 高度的变化 = 关系变化。和解时第一次并肩，而不是前后。
2. **负空间表达孤独**：人物在画面一角，大片空；空得有方向（看向空处）。
3. **框中框 = 控制 / 被困**：门框、窗框、树枝、蒸笼的圆。
4. **三层深度**：前景 / 中景 / 背景至少两层有内容或光；只有一层是"纸板"。
5. **轴线**：相邻镜头不越 180°，否则方向感断裂；视线方向与屏幕方向一致。
6. **AI 调度必须写起止状态**：模型不会"连续调度"，每镜写清起点与终点，首帧承担起点。

## A1 — 应用示例

### 示例 1: 拉片——Bao 的构图母题
| 母题 | 画面 | 含义 |
|---|---|---|
| 框中框 | 门框、窗框、蒸笼圆 | 控制 / 被困 |
| 负空间 | 母亲一角 + 空厨房 | 孤独 |
| 站位变化 | 前后 → 并肩 | 控制 → 和解 |

### 示例 2: 小样——小鸭子 60 秒（合成演练）
| 镜 | 构图法则 | 主体位 | 前中后景 | 人物相对位置 | 运动 | 关系含义 |
|---|---|---|---|---|---|---|
| 1 | 负空间 | 左下 | 前景芦苇 / 中景鸭子 / 远景对岸 | 独自 | 静止 | 怕、世界大 |
| 3 | 三分 | 左 | 前景妈妈翅尖 / 中景鸭子 | 妈妈从右入，站鸭子后方半步 | 右→左靠近 | 保护 |
| 5 | 框中框 | 中 | 柳枝框上缘 | 独自 | 微微后退 | 犹豫被困 |
| 7 | 对角 | 中下 | 前景水花 | 独自 | 上→下入水 | 冲动 |
| 9 | 对称 | 中 | 前景荷叶 / 中景两只 | **并肩** | 同向游 | 平等 |

## A2 — 触发场景

- 用户拿着分镜表问"人物站哪""怎么表现孤独/亲密/对峙""这镜构图怎么定"
- 用户抱怨"人物永远在中间""两个人同框没感觉""方向乱了"
- 动画师写首帧提示词之前；场景设计师定空间布局时
- **语言信号**："构图 / staging / blocking / 站位 / 负空间 / 框中框 / 轴线 / 180 度"
- **近邻区分**：`film-lens-language` 管焦段景深；`shot-director` 管运镜；`oiioii-scene-asset-definition` 定场景四字段（本卡用其空间布局）。

## E — 可执行步骤

**必需输入**: 分镜表；场景资产（空间布局）；角色资产
**交付物与完成标准**: ① 轴线图（简单示意，标主轴线与每镜所在侧）② 逐镜构图调度表（六列非空）③ 每镜 `[STAGING]` 行。

1. **画轴线**
   - 动作: 定主轴线（人物关系线或运动方向线），标每镜所在侧
   - 完成标准: 每镜有侧标；越轴镜必须写"越轴理由"
2. **逐镜填表**
   - 动作: 构图法则（三分 / 对称 / 框中框 / 负空间 / 对角）/ 主体九宫格位 / 前中后景 / 人物相对位置（左右、前后、距离、高低）/ 运动：起点→终点 / 关系含义
   - 完成标准: 六列非空；"关系含义"指向剧情
3. **相邻镜检查**
   - 动作: 轴线、视线方向、屏幕方向
   - 完成标准: 无无理由越轴；视线匹配
4. **关系转折镜**
   - 动作: 找出剧情关系变化的镜（和解/对峙/离开）
   - 完成标准: 至少一个站位变化与剧情对应（前后→并肩、远→近、同高→高差）
5. **写提示词行**
   - 格式: `[STAGING] 主体位 + 前中后景 + 人物相对位置 + 起点→终点`
   - 示例: `[STAGING] duckling lower-left, vast empty water upper-right; willow branch frames top edge; mother enters from right and stands half a step behind`
   - 完成标准: 首帧图体现起点；视频提示词写终点

**判停**: 轴线图没画不排镜；关系转折无站位变化 → 回 2。

## AI 视频写法（落成提示词）

- **用空间词不用情绪词**："rule of thirds, subject lower-left, large negative space upper-right" 而非 "lonely composition"。
- **起点→终点**："starts at X, ends at Y"；首帧图承担起点，视频提示词写终点与路径。
- **多人**："A in left foreground facing right, B in right background facing left, 3 m apart" ——左右 / 前后 / 朝向 / 距离四项写全。
- **模型常忽略负空间**：先把首帧图做对（空就是空），视频提示词重复 "keep large negative space"。
- **框中框**要写实物："willow branches frame the top edge" 比 "framed composition" 有效。
- **对角线要写"线的方向 + 相机倾斜"** [2026-12-02 实测]："diagonal composition" 模型常给水平构图；写成 "the shoreline runs from the upper-left corner down to the lower-right corner; camera tilted so the bank-and-water line crosses the frame diagonally" 后 17/17 命中。
- **姿势写正例 + 反例** [实测]：只写 "crouched, about to jump" 会变成张翅站立；加 "wings folded TIGHT against its body (not spread open), neck stretched forward" 才稳定。
- **首帧 = 视频起点，绝不摆成终点** [实测]：镜 9 首帧排成最终并肩队形，导致视频里"妈妈靠拢成排"的动作消失。起止状态栏写成"首帧摆 X（起始/交错/未完成态），视频结束于 Y"；如果首帧已经是结果，改动作段为"保持并推进"。

### 构图措辞词典（抽象词 → 必写三要素）[2026-12-03，基于镜 6 v1→v2 实验 + 推广]

抽象词单独写，命中率 82%；按下表展开后 100%（镜 6 v2 实测 17/17）。**每一行都要落到"线/点位置 + 相机 + 反例"三个具体要素**：

| 抽象词 | 无效写法 | 必写三要素（有效写法） |
|---|---|---|
| 对角 | "diagonal composition" | ① 线的方向："the shoreline runs from the upper-left corner down to the lower-right corner" ② 相机："camera tilted so the bank-and-water line crosses the frame diagonally" ③ 姿势反例："wings folded TIGHT (not spread open)" |
| 对称 | "symmetric composition" | ① 轴线位置："a vertical center axis through the duckling" ② 两侧镜像对象："mother at the left third, companion at the right third, equidistant" ③ 反例："no character closer to camera than the others" |
| 负空间 | "large negative space" | ① 空在哪："empty water fills the upper-right two-thirds of the frame" ② 主体压缩到哪："subject compressed into the lower-left third, small in frame" ③ 反例："no objects, boats or ripples in the empty area" |
| 框中框 | "framed composition" | ① 框的实物与位置："willow branches cross the top edge of the frame" ② 被框者位置："duckling centered beneath the branch gap" ③ 反例："branches do not cover the character's face" |
| 前中后景 | "layered depth" | ① 每层内容："foreground reeds (bottom edge), midground duckling, far bank background" ② 清晰度分工："all three layers in focus (deep DOF)" 或 "background soft" ③ 反例："no empty layer"（至少两层有实物或光） |
| 站位即关系 | "protective staging" | ① 相对方位："mother half a step BEHIND the duckling, both facing right" ② 距离："close enough that her wing edge enters the frame" ③ 关系含义写进动作："she does not move in front (not blocking, accompanying)" |
| 起止状态 | "movement across frame" | ① 起点："starts crouched at the bank (upper-left third)" ② 终点："ends in the water at the lower-right third" ③ 路径："small arc from upper-left to lower-right" |

> 用法：写 [STAGING] 行时，先查这张表把抽象词展开；每镜至少包含"主体九宫格位 + 前中后景 + 起点终点"三组，构图法则按表展开成三要素。

## B — 边界

### 不要在以下情况使用
- 运镜轨迹 → `shot-director`；焦段景深 → `film-lens-language`
- 3D 场景建模（Blender / three.js）
- 单人单镜随手构图

### 失败模式（编号 ce-S*）
- 主体永远居中，像证件照（ce-S1）
- 人物同框无前后 / 距离变化，关系无法读（ce-S2）
- 越轴，观众方向感断裂（ce-S3）
- 没写起止状态，模型自由发挥导致漂移（ce-S4）

### 盲点
- AI 对"负空间"理解弱，需要首帧锚定。
- 群戏（> 3 人）调度表会膨胀，此时只写关键关系的站位。

## 相关能力

- 挂载角色: 动画师（空间部分与场景设计师共享）
- composes-with: film-lens-language（同镜）、film-lighting-design（前中后景的光层）、oiioii-scene-asset-definition
- contrasts-with: shot-director（运动轨迹 vs 空间关系）
