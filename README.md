# AI Film Skill Pack · 电影语言卡 + OiiOii 多智能体工作流

> 由两轮实战 AI 纪录片项目（《地球online》48 镜 4K 成片、《地球online 2 · 山河与人》132 镜）蒸馏出的 Codex/Claude Skill 包。

[中文](#中文) | [English](#english) | [📖 使用指南](docs/使用指南.md) · [📦 安装教程](docs/安装教程.md) · [💬 触发话术](docs/触发话术.md) · [🎞️ 电影语言卡介绍](docs/电影语言卡介绍.md) · [🎬 OiiOii 介绍](docs/OiiOii工作流介绍.md)

[致谢](ACKNOWLEDGMENTS.md) · 方法源自 OiiOii 社区公开资料，所有引用的开源知识见 [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md)

---

## 中文

### 这是什么

两组可直接安装到 `~/.agents/skills/`（或 `~/.codex/skills/`）的技能包：

**1. `skills/film-language/` — 电影语言卡（5 张，自创，MIT）** — [📄 详细介绍](docs/电影语言卡介绍.md)

把"电影感"翻译成 AI 视频提示词里的可执行约束。每张卡含 R/I/A/E/B 骨架 + 「AI 视频写法」段 + 失败模式编号：

| 卡片 | 产出 | 落到提示词的标注 |
|[致谢](ACKNOWLEDGMENTS.md) · 方法源自 OiiOii 社区公开资料，所有引用的开源知识见 [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md)

---|[致谢](ACKNOWLEDGMENTS.md) · 方法源自 OiiOii 社区公开资料，所有引用的开源知识见 [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md)

---|[致谢](ACKNOWLEDGMENTS.md) · 方法源自 OiiOii 社区公开资料，所有引用的开源知识见 [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md)

---|
| film-color-script | 情绪节拍→色相/明度/饱和映射、色彩关键帧、调色板锁 | `[COLOR]` |
| film-lens-language | 焦段/景深/焦点转移/机位高度逐镜表 | `[LENS]` |
| film-staging-blocking | 构图法则/站位/前中后景/轴线 | `[STAGING]` |
| film-lighting-design | 主光源动机/光位/光比/色温/阴影软硬 | `[LIGHT]` |
| film-rhythm-sound | 剪辑节奏图 + 声场表（动作/环境/情绪三层） | 步骤 05 |

**实战数据**（3 镜真实生成验证，Muse Image/Video）：首帧 v1 命中率 92%，STAGING 措辞修正后一次 94%；12 维拉片复评从 4.4 → 2.5 分。

**2. `skills/oiioii/` — OiiOii 多智能体动画工作流（6 入口）** — [📄 详细介绍](docs/OiiOii工作流介绍.md)

把"剧组"装进 AI 会话：七角色（艺术总监/编剧/角色设计师/场景设计师/动画师/剪辑师/声音工程师）+ 五步流程 + 每镜版本预算（首帧 ≤3 版、视频 ≤2 版）+ 终审质量门。

- 验证：触发盲测 33/33；有 skill 输出评测 24/24 vs 无 skill 基线 3/5
- 定位：**skill 是"剧组组织与质控层"，不是"电影感生成器"**——它保证口径统一与忠实执行；电影感来自上面的电影语言卡 + 模型能力
- 方法源自 OiiOii 社区公开资料，版权归原作者；本仓库为其结构性蒸馏与重写（CC-BY-4.0，署名要求见 LICENSE-CCBY.md）。

### 安装

```bash
# 复制到 skills 目录（Codex: ~/.codex/skills，Claude: ~/.agents/skills）
cp -r skills/film-language/* ~/.agents/skills/
cp -r skills/oiioii/*        ~/.agents/skills/
```

### 怎么用（推荐分层装配）

1. **执行硬栈**先跑通（画布/批量生成/登记回执——这部分本仓库不含，见 examples）
2. **导演语言层**写分镜规范：用 5 张卡产出每镜 `[LENS][STAGING][LIGHT][COLOR]` 四行 + 密封运镜六段式提示词（见 `examples/earth-online-2_STORYBOARD_SPEC.md`，132 镜实战规范，merge 校验 0 问题）
3. **组织质控层**用 oiioii 分工质检：七角色各挂对应卡，终审走 human-final-review

完整实战样例（提示词模板、审片清单、混音命令行）见 [`examples/`](examples/)；手把手图文教程见 [`docs/使用指南.md`](docs/使用指南.md)。

### 许可

- `skills/film-language/`、`examples/`：**MIT**
- `skills/oiioii/`：**CC-BY-4.0**（方法论蒸馏自公开资料，需署名，详见 [docs/SOURCE-AND-LICENSING.md](docs/SOURCE-AND-LICENSING.md)）

[致谢](ACKNOWLEDGMENTS.md) · 方法源自 OiiOii 社区公开资料，所有引用的开源知识见 [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md)

---

## English

Two installable skill packs distilled from two real AI documentary productions (48-shot and 132-shot, Muse Image/Video, ~30 min of finished film).

- **`skills/film-language/`** (MIT): 5 "film language cards" that translate cinematic craft into per-shot prompt constraints — `[COLOR] [LENS][STAGING][LIGHT]` lines + sealed six-part camera-move prompts. Battle-tested: 92–94% first-frame acceptance across a 132-shot production.
- **`skills/oiioii/`** (CC-BY-4.0): a multi-agent "film crew" workflow — 7 roles (art director / writer / character / scene / animator / editor / sound), 5-phase pipeline, per-shot version budgets (≤3 frames, ≤2 videos), and a final-review gate. Blind-trigger test 33/33; with-skill output fidelity 24/24 vs 3/5 baseline. The methodology originates from publicly available OiiOii community materials — credit belongs to the original authors; this repo is a structural distillation (CC-BY-4.0, see LICENSE-CCBY.md).

Install: copy the folders into `~/.agents/skills/` (Claude) or `~/.codex/skills/` (Codex). Layer them: production stack first, then film-language cards to write the per-shot spec, then oiioii for crew QC. Key finding: skills provide *fidelity and consistency* (organization/QC), not magic "cinematic look" — the wall after process is model capability and taste.

See [`examples/`](examples/) for a real 132-shot storyboard spec and prompt library. Illustrated Chinese guide: [docs/使用指南.md](docs/使用指南.md).







---

## 🏆 推荐栏目：实战技能效率排行 Top 10

两轮真实 AI 纪录片生产（48 镜 + 132 镜）复盘出的技能排行，含每条的量化证据与源头仓库链接：**[docs/技能排行推荐.md](docs/技能排行推荐.md)**

