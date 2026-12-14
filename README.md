# zh-qingbao — 情报分析与信息差挖掘 Skill

把 7 本经典深度蒸馏成一个可安装、可触发的主题 Skill：**情报分析 · 财务打假 · 信息差挖掘 · 深度思考**。

> 7 本书：克拉克《情报分析：以目标为中心的方法》、霍耶尔《结构化分析方法》（SATs）、陈功《信息分析的核心》、毛泽东军事情报论文、施利特《财务诡计》第4版、郭永清《财务报表分析与股票估值》、希凯《深度思考》。蒸馏底稿约 1.9 万行，浓缩为约 2000 行主文件。

---

## 一、怎么让其他 AI 用它

### 方式 A：装进支持 Skill 目录的 Agent（推荐）

| Agent | 安装命令 |
|---|---|
| Claude Code | `git clone <本repo> ~/.claude/skills/zh-qingbao` |
| Codex | `git clone <本repo> ~/.codex/skills/zh-qingbao` |
| DeepSeek Harness (DSH) | `git clone <本repo> ~/.dsh/skills/zh-qingbao` |
| 通用 Agents（豆包/Trae 等） | clone 到该 Agent 的 skills 目录，路径以各家文档为准 |

装好后对 Agent 说触发语即可，例如：

- 「**情报分析**一下这个事件」「**财务分析**这家公司」「帮我判断**这个信息是真的吗**」
- 「识别这份财报有没有**造假**」「帮我挖一下这里的**信息差**」「**全面调研一家公司**」

### 方式 B：任何能读文件/网址的 AI 直接引用

无需安装，让 AI 读这两个入口文件即可（raw 链接直接可用）：

1. 先读 [`SKILL.md`](SKILL.md) —— 它是路由入口，会告诉 AI 按处境去读哪个文件
2. AI 按路由表继续读 `references/` 下对应文件（workflow / techniques / financial / casebook / checklists）

对任何 AI 说：「读取这个仓库的 SKILL.md 并按其中的流程分析：<repo 地址>」

### 方式 C：手动粘贴

把 SKILL.md + 对应的 references 文件内容贴给网页版 AI（ChatGPT / Claude / 豆包 / Muse 均可），让它「按此方法论执行」。

---

## 二、文件地图

| 文件 | 内容 | 什么时候读 |
|---|---|---|
| `SKILL.md` | 路由表 + 八步主流程 + 心智模型/误读/张力/边界 | **永远先读** |
| `references/workflow.md` | 克拉克目标中心流程第 0-6 步、采集计划、组织化升级 | 接到调研/情报任务 |
| `references/techniques.md` | 37 张分析技术卡（ACH、魔鬼代言人、红队分析……） | 复杂判断、多方解释竞争 |
| `references/financial.md` | 15 种财务诡计图 + 检测总流程 7 步 + 五把标尺 + 红旗清单 + A 股外部勾稽三件套 | 财报打假、财务分析 |
| `references/casebook.md` | 30 张案例卡（情报成败/财务造假/真伪判断/商业判断） | 找可类比先例 |
| `references/checklists.md` | 57 项复选框（真伪 12 法、财报红旗 31 条、12 问、判断分级） | 交付前质检 |
| `references/research/` | 7 本书蒸馏底稿 + 先验快照 + **holdout.md 封存考题**（含双臂验证记录） | 追溯某个结论的书内出处 |
| `references/sources/SOURCES.md` | 7 本书版本与管线申报 | 核对来源 |

## 三、方法来源与边界

- 方法论内核：克拉克目标中心流程（主干）、霍耶尔 SATs（技术层）、施利特×郭永清（财务检测层）、陈功（真伪判断）、希凯（商业判断）、毛泽东情报思想（采集纪律）。
- 每张技术卡、每条检测器都标注书内出处（章/案例），可溯源。
- 局限已写进 SKILL.md：Skill 不替代原始数据采集，产出为「分析框架 + 判断分级 + 证据采集计划」，概率词为校准用法而非承诺。

## 四、声明

- 本仓库为**个人学习笔记性质的方法论蒸馏**，不含任何书籍原文整段复制；书籍版权归原作者所有，请支持正版。
- 案例信息（财务造假案等）均来自公开的监管处罚文书与公开报道。
- `references/research/holdout.md` 是封存考题与双臂对照验证记录（A 臂带 Skill 52/60 vs B 臂裸模型 47/60），仅供评测用，勿在下结论前当作答案参考。

---

> 本 Skill 由女娲（huashu-nuwa）生成
