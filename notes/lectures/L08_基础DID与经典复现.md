# 第 8 讲 · 基础 DID 与经典复现

> **一句话**：从四格表手算双重差分，到回归逐项核对，再到用真实调查数据复现 Card–Krueger 最低工资与就业——DID 的核心是反事实与平行趋势。

## 教学目标
①四均值手算 DID，讲清反事实/平行趋势；②模拟数据回归，核对系数与四格表；③真实数据复现最低工资基础比较（宽表转长表为拓展）。

## 两份数据
- `simple_did.dta`：120 家店铺×2 期=240 行，教四格表/交互项。
- `card_krueger_input.dta`：410 家快餐店，前后就业在不同列（宽表），先构造 FTE 再算 DID。

## 一、DID 原理（手算）

四格表（假设均值，每店就业人数）：处理组 20→22（+2），对照组 23→26（+3）。
**DID = (22−20) − (26−23) = 2−3 = −1**。
- 处理组就业实际增加 2 人，但 DID=−1 表示它**比对照组少增 1 人**，不是绝对减少。
- **反事实**：处理组"若无政策"看不到的状态，借对照组变化推测（20.33+3）。
- **平行趋势**：若无政策两组应有相同平均变化；起点不同（20 vs 23）不违反。只有一个政策前期无法看趋势；多期走势接近只是支持证据。

**有政策+对照组还不够**：同期其他冲击、政策溢出、提前反应、样本变化（只剩继续营业的店）都可能污染。回归显著不能替代这些判断。

## 二、模拟数据 DID

```stata
table treat post, statistic(mean employment) statistic(count employment)
generate did = treat * post
regress employment treat post did, vce(cluster id)         // 或 i.treat##i.post
margins treat#post
marginsplot, xdimension(post) plotdimension(treat)
```
四格回归 `Y=α+βtreat+γpost+δdid+ε`：α=对照组前均值、β=政策前组间差、γ=对照组变化、**δ=DID**。
- 必须同时放 treat/post/did；只放 did 会混入组别/时期差异。
- 实际结果：did = **−1.072 人**（SE 0.240，95%CI [−1.547,−0.598]），与手算一致；N=240，聚类=120 店。
- 处理组变化 = post+did = 1.3136−1.0723 = 0.2413（仍增加）；无政策估计 21.6397 vs 实际 20.5674。

`i.treat##i.post`（#=交互、##=主效应+交互）与手工 did 数值一致；`1.treat#1.post` 对应 did 系数。margins 四格均值 20.04396/21.35756/20.32611/20.56737 = 样本均值；margins 的 p 检验均值是否为 0，DID 检验仍看交互项。

**与 FE 衔接**：`Y=α+δDID+μ_i+λ_t+ε`，treat 被店铺 FE 吸收、post 被时期效应吸收，did 可识别；平衡两期无控制时与基础 DID 同系数。

## 三、真实案例：Card–Krueger（1994，AER）

- 1992/2–3 第一次调查；4/1 NJ 最低工资 4.25→5.05 美元；11–12 第二次调查。
- 处理组 NJ（state=1，331 家），对照组 PA 东部（state=0，79 家）。问题：NJ 就业相对 PA 有何不同？

**FTE（全职当量）** = 全职 + 经理 + 0.5×兼职（10+2+0.5×6=15）。0.5 是本案例权重，不照搬。

**关闭店铺处理**（status2）：0 拒绝/2 装修/4 施工/5 火灾→缺失；3 永久关闭→记 0（就业确实为 0，保留变化）；1 完成→按公式。**不能把所有关闭都删掉或填 0**。

**样本**：410 行 → fte_pre 缺 12、fte_post 缺 14（不重叠）→ change_fte 有效 **384** 家。`misstable summarize` 看 Obs=. 。

**⚠️ 均值后减前 ≠ 平均变化**：PA 前后各 77 家均值相减 −2.1656，但两期都有效的 75 家平均变化 −2.2833（前后两列可能不是同一批店）。核对 DID 必须用同一批店。

**变化量回归**（第一重差分已在 change_fte 中完成）：
```stata
regress change_fte state, vce(robust)     // state=0 PA 截距=-2.283；state=1 NJ 多出 δ
```
- 结果：**state 系数 = 2.750 FTE**（SE 1.338，p=0.040），N=384。同一样本四格手算：NJ +0.46667 − PA(−2.28333) = 2.75。
- 2.75 是 NJ 相对 PA 的额外变化，不是每家 NJ 店新增 2.75 人。
- 加控制 `i.chain i.co_owned` → 2.7846（ck2），样本仍 384。

**拓展·宽表转长表**：
```stata
preserve
keep if !missing(fte_pre, fte_post, state)
rename fte_pre fte0
rename fte_post fte1
reshape long fte, i(storeid) j(post)
regress fte i.state##i.post, vce(cluster storeid)
restore
```
768 条店铺-时期记录；交互项仍 = 2.75（同 384 店、无额外控制）。**768 是记录数，不能与 384 家店混比**。

## 写进论文前还要检查
- 同一样本、同一设定再比较系数；变化量回归加品牌 ≠ 长表水平回归简单加品牌。
- 政策在州层面、只有两个州：按店铺聚类或稳健 SE 不能解决州层面相关冲击；也不能机械改成两州聚类就宣称可靠。
- 结论范围：本例"NJ 就业相对 PA 没明显下降"≠"任何地方提高最低工资都增加就业"。

## 与其他资料的联系
第 9 讲把两组两期扩展到两组多期（事件研究、安慰剂）。本讲的四格表手算是理解 DID 代数的最佳起点。

**数据**：`simple_did.dta`、`card_krueger_input.dta`（讲义引用，资料包未附；原文 https://davidcard.berkeley.edu/papers/min-wage-ff-nj.pdf ）。
