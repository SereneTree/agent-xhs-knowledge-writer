# agent-xhs-knowledge-writer

面向 **AI Agent 方向校招 / 实习面试**的小红书发布稿写作技能（user skill）。服务计算机专业本科生与研究生（含研三 / 博三、应届硕士，开发岗为主），用可溯源的原理讲解、工程取舍与教学案例建立专业形象，产出「教材 + 发布正文 + 手绘总结封面」三件套。

> 本技能在豆包 / Doubao Agent 环境内挂载使用，配合 `lark-doc`、`doubao-visualization` 等宿主技能完成云文档与渲染；不是独立 pip 包，脚本均为本地流程校验工具。

技能承载两类并行内容：**技术机制／面试拆解**（下文四阶段流程与三件套，规则保持不变）与 **AI 新闻与行业解读**（独立类别，按「发生了什么 → 为什么重要 → 对谁有什么影响 → 接下来值得观察什么」四段结构写作，事实分已证实／媒体报道／分析判断三级并注明核验时间，不做新闻搬运、过度预测与投资建议，不套用教材、封面与固定结尾流程，详见 `references/news-category.md`）。路由以用户显式指定类别优先。

## 产出形态

| 产物 | 规格（非空白可见字符口径，脚本实测） |
|---|---|
| 完整教材 | 5000—10000 字；确需超长须 `--over-reason` 说明不可删内容 |
| 发布正文 | 1500 字，前置追加进同一份飞书云文档，教材模块完整保留在后 |
| 总结封面 | 1—2 个竖版 9:15 单元（参考 1080×1800），默认 1 张；密度不可读时并列分块为 2 张；0 张或 ≥3 张拒绝。封面分 V1（冻结）/V2（当前默认）两轨，manifest 记 `cover_version` |

正文不是 100—200 字导语，封面不是吸睛海报：封面承担「一眼看完答题骨架」，正文承担「把面试问题讲清楚」。

## 四阶段流程（自动顺序执行，质量门不跳过）

```
A 选题思路（对话展示并登记 outline）
   ↓
B 教材写作与复核（来源核验 / 代码可复现 / 字数与图结构检查 → 飞书云文档）
   ↓
C 同文档前置追加 1500 字发布正文（云端回读 snapshot 证据）
   ↓
D 1—2 张竖版 9:15 手绘总结封面（manifest 结构校验 + 逐页渲染证据）
```

本地状态机：`new → outline_shown → textbook_done → post_done → done`。脚本只做本地证据与 hash 防呆，不替代云端内容回读；云端结论以实际回读为准。

## 目录结构

| 路径 | 作用 |
|---|---|
| `SKILL.md` | 技能主规则：目标边界、四阶段流程、质量门与交付约束 |
| `references/editorial.md` | 写作规范、分层讲解、字数口径、小红书竖屏排版规则、发布稿形态 |
| `references/news-category.md` | 「AI 新闻与行业解读」类别规则：四段结构、事实三级标注、禁止事项、与技术类流程的边界 |
| `references/cover-style.md` | 手绘封面硬性规范：手绘感三要素、9:15 尺寸、1—2 单元双页规则、验收清单 |
| `references/technical-review.md` | 事实 / 代码 / 图结构 / 反例复核要求与云文档回读证据要求 |
| `references/operations.md` | 命令用法、cover manifest 与 cover-review 最小字段示例 |
| `references/sample-notes.md` | 历史对标笔记复盘与可信度边界（存档口径，不反向约束现行规则） |
| `references/acceptance-cases.md` | 修改技能后的行为验收场景 |
| `scripts/check_content.py` | 字数统计、排版结构检查（教材顺序要点换行 / 发布稿 h1 分节与键帽成行）、教材 diagram 结构检查、封面 manifest 结构检查 |
| `scripts/check_v2_eyebrow.py` | V2 封面顶部眉题预检（SVG/HTML 文本源；V1 不调用；非文本成品跳过机检转人工核对） |
| `scripts/stage_gate.py` | 阶段登记与阻断校验：hash 绑定、证据齐全、顺序与数量门 |
| `scripts/sketch.py` | 零依赖手绘 SVG 图元生成器（标准库 random + math，固定种子可复现） |
| `assets/` | 两张封面风格参考图（仅提取版式 / 线条 / 色彩气质，不直接发布） |

## 快速上手

在每篇选题的独立项目目录（`$TOPIC_DIR`）操作；`$SKILL` 为本技能根目录绝对路径。

```bash
# 1. 初始化选题状态
python "$SKILL/scripts/stage_gate.py" --state "$TOPIC_DIR/workflow.json" init --topic "题目"

# 2. 登记思路（思路全文先在对话展示，落盘仅为登记）
python "$SKILL/scripts/stage_gate.py" --state "$TOPIC_DIR/workflow.json" record --stage outline --file "$TOPIC_DIR/outline.txt"

# 3. 教材字数校验 + 登记（绑定 tb-review.json 与云文档 URL）
python "$SKILL/scripts/check_content.py" count "$TOPIC_DIR/textbook.txt" --stage textbook
python "$SKILL/scripts/stage_gate.py" --state "$TOPIC_DIR/workflow.json" record --stage textbook \
  --file "$TOPIC_DIR/textbook.txt" --url "飞书云文档URL" --review "$TOPIC_DIR/tb-review.json"

# 4. 发布正文字数校验 + 登记（须带云端回读 snapshot）
python "$SKILL/scripts/check_content.py" count "$TOPIC_DIR/post.txt" --stage post
python "$SKILL/scripts/stage_gate.py" --state "$TOPIC_DIR/workflow.json" record --stage post \
  --file "$TOPIC_DIR/post.txt" --url "飞书云文档URL" --snapshot "$TOPIC_DIR/doc-snapshot.json"

# 5. 封面 manifest 校验 + finish 登记
python "$SKILL/scripts/check_content.py" cover "$TOPIC_DIR/cover.json"
python "$SKILL/scripts/stage_gate.py" --state "$TOPIC_DIR/workflow.json" finish \
  --post "$TOPIC_DIR/post.txt" --cover-manifest "$TOPIC_DIR/cover.json" \
  --cover-review "$TOPIC_DIR/cover-review.json" --doc-url "飞书云文档URL"

# 封面单独修改（不动教材 / 正文 / 云文档版本）
python "$SKILL/scripts/stage_gate.py" --state "$TOPIC_DIR/workflow.json" cover-edit \
  --cover-manifest "$TOPIC_DIR/cover.json" --cover-review "$TOPIC_DIR/cover-review.json"

# 旧版 schema 1 工作流迁移（历史确认记录保留，不视为质量通过）
python "$SKILL/scripts/stage_gate.py" --state "$TOPIC_DIR/workflow.json" migrate
```

## 封面规则要点

- **尺寸硬约束**：每个单元竖版 `9:15`（宽:高 = 9:15，参考 1080×1800）；manifest 必填 `canvas: {"ratio": "9:15", "width": 1080, "height": 1800}`，脚本校验 `height > width` 且 `height×9 = width×15（精确）`。
- **数量规则**：默认 1 单元；提炼层次后仍密度不可读（字号过小、节点重叠、连线交叉、安全区被占）才拆 2 页并列分块；拆分理由与两页分工写入证据文件。双页无独立总览页，共用一份 manifest / diagram_type / 节点清单，`core_points` 逐个标注 `page: 0|1`。
- **版本路由**：新选题默认 V2（`cover-style-v2.md`，锚点 `assets/cover-anchor-v2.webp`）；用户明确指定才走 V1（`cover-style.md`，旧两张参考资产）。manifest / workflow / cover-review 三处版本一致，未知版本拒绝；V2 每条 cover_files 记录 `version`，V1 可选兼容；历史未标版按 V1 兼容只读，不回写。跨版本重做在独立目录重新 init 另起 revision，不回写旧 release。
- **可编辑形式**：每个单元 = 可编辑源 + 预览；manifest 用 `covers: [{source, preview}, ...]`（1—2 项），单张兼容 `cover: {source, preview}`。
- **手绘特征**：框线抖动重描、手绘两笔箭头（不用规整 marker）；V2 中英均明显手写，捆绑配对中文 `LXGW WenKai`、英文默认 `Patrick Hand`、备 `Caveat`（仅显式选择，不自动回切）；固定字样锚点 `assets/font-anchor-patrick-hand.png`；中文缺字 preflight fail，不自动回落黑体或系统楷体，英文无 generic cursive；渲染后须逐节点、逐标签、手机宽度复核。
- **顶部无眉题**：V2 封面顶部第一排只排具体大标题，不加栏目/系列/期次/主题小标签；文本源经 `check_v2_eyebrow.py` 预检，非文本成品由渲染人工核对并写入 style_check 证据。

## 质量门摘要

- 教材：来源原文与版本留痕；代码 / schema / 参数可复现；`sources`、`counts` 必须 pass，其余范围可带理由 not_applicable；顺序要点（第一、/第一点/第一，等）逐项换行，结构机检只认明确枚举标记，不误报首先/其次/第一步/第一次。交付教材不设独立参考来源章节，行内出处简注保留，完整出处与 claim ledger 留本地复核记录。
- 正文：1500 字硬边界；每个主题小节用 h1「一、二、三、」编号、小节内禁用低级标题，段内 1️⃣2️⃣3️⃣ 逐项成行且小节内从 1️⃣ 重新编号（结构机检，不替代语义复核）；结尾固定句「关于<主题词>相关问题，欢迎一起交流～」，标签在其前，句后无正文或标签；云文档模块顺序必须为 `post → textbook`，snapshot 实读 body 文件 hash。
- 封面：单元数量、canvas 比例、page 标注、版本一致、必备类别（V1：problem / judgment / module / mechanism；V2：problem / judgment + module/mechanism 至少一类；failure / tradeoff / boundary 缺项须 `coverage_na` 理由）、V2 关键项（`critical`/`critical_points`）映射有效且不被 NA 排除、V2 顶部无栏目/系列/期次/主题眉题（文本源预检 + 非文本成品人工核对）、`source_revision` 与教材 sha256 绑定；六项封面证据均须 `{status: pass, evidence: 逐项说明}`。关键清单齐全性由人工语义证据承担。

## 边界（不做事项）

- 不编造面试真题来源、录取率、履历与「面了多少人」类表述；无真实来源时标明模拟面试题 / 备考讲解。
- 不做发布、私信、评论、关注、收费等账号动作；不承诺 offer 结果。
- 新闻类不做新闻搬运、无依据预测与任何投资建议（不荐股、不评判估值、不把商业成功等同技术优越）。
- 不把教材内部教学插图混进对外封面集合；不把截图中间件当封面交付。
