# 来源与开源许可说明（开源前必读）

## film-language（5 张卡）：MIT，干净

- 2026-12-02 由本项目自创；内容标注为 [实践约定]（实战沉淀）与 [拉片-Bao]（对《包宝宝》的自主拉片）。
- 参照片库 references/beat-library.md 中的 5 张节拍参考帧为**按卡规格自行生成**（非拉片截图），可随包分发；如你保留该文件，请在 README 保留"AI 生成"说明。

## oiioii（6 入口）：CC-BY-4.0，带来源义务

- 结构蒸馏自公开资料（火耀星拆解图文 8 页、OiiOii 官网 3 页、elsewhere.news 2.0 实测、NemoVideo、社媒，共 8 来源），按仓颉 RIA-TV++ 五阶段完成；蒸馏过程中登记了 8 条来源冲突并做了取舍。
- 蒸馏全记录在项目归档（oiioii-source.md、books/、DIGEST.md），**未随本仓库分发**——如需可审计的溯源材料，请先自行确认上游作者（火耀星/OiiOii 官方）对再分发的态度，必要时在 README 加一句"方法源自 OiiOii 社区公开资料，版权归原作者"。
- 结论：以 CC-BY-4.0 + 署名 + 指向本文件的方式开源是稳妥的；**不要**声称方法论为原创。

## examples：MIT，注意脱敏

- `earth-online-2_STORYBOARD_SPEC.md` 与 `earth-online-2_PROMPT_LIBRARY.md` 均为方法层文本，不含项目私有信息（无画布 ID、无账号数据、无密钥）。
- 不要把 `接力记录.md`、tasks.sqlite3、自动任务.json 等项目运行时文件放进仓库。

## 版本预算卡（v3.4 要点，随 oiioii-production-pipeline 分发）

- 首帧每镜 ≤3 版、视频 ≤2 版；连续 2 版同一项不过 → 回规格层修提示词，不要继续烧版本。
