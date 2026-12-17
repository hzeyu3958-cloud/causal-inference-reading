# 第 4 讲 · Stata 从零开始

> **一句话**：从认识界面到写出可重复运行的 do-file，完成"导入 Excel → 生成变量 → 另存 → 从头重跑"的最小可复现分析。

## 教学目标
1. 认三个位置：Command（输入）、Results（结果/报错）、Variables（变量名）；History 记录历史命令。
2. 逐条运行基础命令，读懂行（观察值）与列（变量）。
3. 把操作存成代码，理解数据与代码是两类文件。
4. 完成一份最小的可复现分析。

## 核心知识点

**数据**：`firm_intro.dta` / `.xlsx`，6 行 4 列 = 3 家公司 × 2 年。一行 = 一家公司一年（观察值），不能说成 6 家公司。
- `firmid` 字符串（保前导零，仅作标识）；`revenue`/`rd` 数值；`.` = 数值缺失（不是 0）。

**基础命令**：
```stata
display 1 + 1              // 结果区显示 2
describe                   // 6 obs, 4 vars；firmid 类型 str6
list firmid year revenue rd
list firmid year revenue in 1/3        // 当前排序前 3 行
summarize rd               // 5 条有效（1 条缺失）；均值 5 万元
summarize revenue, detail  // 逗号后加选项；中位数=(100+120)/2=110
tabulate year              // 每年 3 条，合计 6
summarize revenue if year==2023, detail  // if 限定 + 选项
help summarize             // 看 Syntax/Examples/Options
```

**语法复盘**：`summarize revenue if year == 2023, detail` 逐段读 = 对 revenue 做描述统计 / 只用 2023 年 / 显示详细统计量。

## do-file 与工作目录
- Do-file Editor（`doedit`）写代码；`Ctrl+S` 保存；Tools→Execute (do) 运行。**换行≠保存≠运行**，三个动作分开。
- `pwd` 显示当前工作目录（相对文件名的查找起点）；`cd "路径"` 切换；路径可用正斜杠，含空格/中文用英文双引号。
- 打开 do-file 不等于切换工作目录；找不到文件先 `pwd`。
- 两类文件：`firm_intro.dta`（数据）、`my_first.do`（代码）。互相不包含——发代码要连数据一起发。

## 完整小任务（可复现）
```stata
clear all
set more off
import excel "firm_intro.xlsx", firstrow clear
describe
summarize rd
generate rd_pct = 100 * rd / revenue     // 研发强度（%）；5/100×100=5
label variable rd_pct "研发强度（%）"
summarize rd_pct                          // 5 条有效：5,5,2.5,3,5；均值 4.1%
save "firm_intro_processed.dta", replace
```
- **成功标准**：无红色报错；6 行 5 列；rd_pct 1 个缺失；研发费用均值 5 万、研发强度均值 4.1%；从头再跑结果不变。
- 从头重跑要 `clear all` 从同一干净起点，否则 `generate` 会报"变量已定义"。

## 报错排查
| 提示 | 先查 |
| --- | --- |
| file not found | `pwd` 看目录，核对文件名/扩展名/引号 |
| variable not found | `describe` 核对拼写（rd≠RD） |
| variable already defined | 重复执行了 generate，从开头完整重跑 |
| data in memory would be lost | 有未保存修改，先另存或用 clear |
| invalid syntax | 英文逗号/引号/空格，是否抄入中文说明 |

## 本讲知识地图
| 核心概念 | 基本操作 | 常见问题 |
| --- | --- | --- |
| Command/Results/Browse/Do-file Editor | 打开、查看、统计、生成研发强度、另存、完整重跑 | 把保存当运行、路径没设对、缺失当 0、覆盖原始数据、只跑半段 |

## 与其他资料的联系
第 5 讲在此之上处理真实"脏数据"（缺失、重复、异常、合并）。本讲的"最小可复现"是全套课程对 do-file 的基本要求。

**数据**：`references/class4/lecture4/stata/beginner/firm_intro.dta/.xlsx`（本仓库 `data/` 已有副本）。
