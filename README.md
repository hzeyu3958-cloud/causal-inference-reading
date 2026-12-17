# 本科学术论文研究与写作 · 计量与因果推断课程资料库

> 西南财经大学中国金融研究院 · 朱哲良老师课程（第 4–14 讲）全套讲义 + 三篇公司金融/实证宏观顶刊论文 + 江艇中介效应经典文献。
>
> 本仓库按「原始资料 + 逐份精读笔记 + 跨资料知识地图 + Agent 接手任务清单」组织，**目的是让后续 Agent 能直接接手课程作业、论文复现与因果推断分析任务**。

---

## 快速导航（Agent 请先读这里）

| 你想做什么 | 去哪里 |
| --- | --- |
| 了解全局、我该从哪开始 | [`notes/handoff/AGENT_HANDOFF.md`](notes/handoff/AGENT_HANDOFF.md) ← **第一入口** |
| **写课程论文 / 图表怎么排版** | [`notes/course-paper/写作指引.md`](notes/course-paper/写作指引.md) ← **含老师要求、样图排版规范、真实数字表格、待办清单** |
| 笔记可信吗、哪里被修正过 | [`notes/handoff/REVIEW_第二轮复核.md`](notes/handoff/REVIEW_第二轮复核.md) ← **复核记录** |
| 查某个方法/概念怎么讲、代码怎么写 | [`notes/cross-cutting/`](notes/cross-cutting/) 概念词典 / 识别策略速查 / Stata 命令手册 |
| 看某一讲的精读总结 | [`notes/lectures/`](notes/lectures/) |
| 看某篇论文的精读总结 | [`notes/papers/`](notes/papers/) |
| 找原始数据 / 讲义 PDF | [`data/`](data/)、[`references/`](references/) |
| 全文关键词检索 | [`text/`](text/)（16 份纯文本，可直接 grep） |

---

## 资料清单与精读笔记索引

### A. 课程讲义（西南财大·朱哲良·本科学术论文研究与写作）

| 讲次 | 主题 | 讲义原件 | 精读笔记 | 配套数据 |
| --- | --- | --- | --- | --- |
| 第 4 讲 | Stata 从零开始 | [PDF](references/class4/lecture4/main.pdf) | [L04](notes/lectures/L04_Stata入门.md) | `data/firm_intro.*` |
| 第 5 讲 | 数据清理与描述性统计 | [PDF](references/class4/lecture5/main.pdf)（`references/lecture 5.pdf` 同） | [L05](notes/lectures/L05_数据清理与描述统计.md) | `data/raw_financial.xlsx`, `financial.dta`, `governance.dta` |
| 第 6 讲 | 线性回归：系数/标准误/显著性 | [PDF](references/lectures/第06讲_线性回归基础.pdf)（`references/main.pdf` 同） | [L06](notes/lectures/L06_线性回归基础.md) | `firm_panel_clean.dta`（讲义引用，未随包提供） |
| 第 7 讲 | 多元回归与控制变量、固定效应 | [PDF](references/lectures/第07讲_多元回归与控制变量.pdf) | [L07](notes/lectures/L07_多元回归与控制变量.md) | 复用 L06 数据 |
| 第 8 讲 | 基础 DID 与经典复现 | [PDF](references/lectures/第08讲_基础DID与经典复现.pdf) | [L08](notes/lectures/L08_基础DID与经典复现.md) | `simple_did.dta`, `card_krueger_input.dta`（讲义引用，未随包提供） |
| 第 9 讲 | 中国政策 DID、事件研究、安慰剂 | [PDF](references/lectures/第09讲_中国政策DID.pdf) | [L09](notes/lectures/L09_中国政策DID.md) | `policy_panel.dta`（讲义引用，未随包提供） |
| 第 11 讲 | 江艇论文精读：中介为何误判 | [PDF](references/lectures/第11讲_江艇论文精读.pdf) | [L11](notes/lectures/L11_江艇论文精读.md) | `mediation_demo.dta`（讲义引用，未随包提供） |
| 第 12 讲 | 内生性与工具变量 | [PDF](references/lectures/第12讲_内生性与工具变量.pdf) | [L12](notes/lectures/L12_内生性与工具变量.md) | `iv_training.dta`（讲义引用，未随包提供） |
| 第 13 讲 | 中文论文复现与结果检查 | [PDF](references/lectures/第13讲_论文复现与结果检查.pdf) | [L13](notes/lectures/L13_论文复现与结果检查.md) | `overtime_input.dta`（讲义引用，未随包提供） |
| 第 14 讲 | 贝叶斯入门 | [PDF](references/lectures/第14讲_贝叶斯入门.pdf) | [L14](notes/lectures/L14_贝叶斯入门.md) | `bayes_intro.m`（讲义引用，未随包提供） |
| 附 | 江艇（2022）原文 | [PDF](references/lectures/因果推断经验研究中的中介效应与调节效应.pdf) | [原文精读](notes/lectures/江艇2022_原文精读.md) | — |

> 注：第 10 讲在资料包中缺失；第 11 讲与「江艇原文」为配套关系（课件 + 原文）。讲义中引用但包内未附的 `.dta`/`.do` 已在笔记里逐一标注，见 AGENT_HANDOFF。

### B. 英文论文（顶刊精读）

| 论文 | 期刊 | 精读笔记 |
| --- | --- | --- |
| Capital Gains Taxes and Real Corporate Investment: Evidence from Korea (Moon) | AER | [笔记](notes/papers/Moon2019_韩国资本利得税.md) |
| Home Values and Firm Behavior (Bahaj, Foulis, Pinter) | AER 2020, 110(7) | [笔记](notes/papers/Bahaj2020_房价与企业行为.md) |
| Monetary Policy, Corporate Finance, and Investment (Cloyne, Ferreira, Froemel, Surico) | JEEA 2023, 21(6) | [笔记](notes/papers/Cloyne2023_货币政策与企业投资.md) |

> 三篇论文的共同主线：**金融摩擦（融资约束/抵押品渠道）如何放大政策冲击对企业投资的影响**，识别策略涵盖 DID、IV、LP-IV、空间/地区房价差异。它们是课程讲义方法（DID、IV、异质性/机制分析）的真实顶刊应用场景。

### C. 跨资料知识地图

- [课程知识地图与学习路径](notes/cross-cutting/00_知识地图.md)
- [核心概念词典（系数/标准误/固定效应/DID/IV/中介调节/贝叶斯）](notes/cross-cutting/01_概念词典.md)
- [因果识别策略速查表](notes/cross-cutting/02_识别策略速查表.md)
- [Stata 命令手册（按讲次）](notes/cross-cutting/03_Stata命令手册.md)
- [常见误用与写作边界清单](notes/cross-cutting/04_误用与写作清单.md)

---

## 目录结构

```
.
├── README.md                      # 本文件：总入口
├── notes/
│   ├── handoff/
│   │   ├── AGENT_HANDOFF.md       # ★ Agent 接手指南（任务清单 + 数据状态）
│   │   └── REVIEW_第二轮复核.md   # ★ 精读复核记录（修正了什么、确认了什么）
│   ├── course-paper/              # ★ 课程论文写作指引
│   │   ├── 写作指引.md            #   老师要求 + 排版规范 + 真实数字表格 + 待办
│   │   └── assets/                #   老师要求课件图、样图样式参考
│   ├── cross-cutting/             # 跨资料知识地图（5 份）
│   ├── lectures/                  # 逐讲精读笔记（11 份）
│   └── papers/                    # 论文精读笔记（3 份）
├── references/                    # 原始 PDF（只读，勿改）
│   ├── lectures/                  # 中文讲义 + 江艇原文
│   ├── papers/                    # 英文论文
│   ├── class4/                    # 第 4/5 讲讲义 + 配套 Stata 数据
│   ├── lecture 5.pdf
│   └── main.pdf
├── data/                          # 所有 .dta / .xlsx 汇总（便于发现）
└── text/                          # 16 份纯文本（供全文检索）
```

---

## 精读约定

- 每份精读笔记统一结构：**一句话定位 → 核心问题 → 方法/模型 → 关键结果（含数字）→ 识别条件与局限 → 可复现要点 → 与其他资料的联系**。
- 数字均来自讲义/PDF 原文；讲义中的模拟数据结果明确标注「模拟」，不代表真实经济结论。
- 涉及图片/图表结论处，笔记标明来源页，便于回查原件核对。
- 论文精读区分「作者结论」与「精读评注」，避免把教学推断当作原文主张。
