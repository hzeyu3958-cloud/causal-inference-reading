# Stata 命令手册（按讲次，含逐行要点）

> 从讲义中抽取的全部命令，按使用场景归类。可直接抄用前先确认变量名、工作目录与数据口径。

## A. 入门与数据管理（L4/L5）

```stata
clear all                          // 清空内存
set more off                       // 输出不暂停翻页
pwd                                // 显示当前工作目录
cd "D:/path/to/stata"              // 切换工作目录（路径用英文双引号）
help summarize                     // 打开帮助（看 Syntax/Examples/Options）

use "data/x.dta", clear            // 读入 dta；clear 允许替换内存数据
import excel "data/x.xlsx", sheet("Sheet1") firstrow clear   // 导入 Excel，首行作变量名
save "output/y.dta", replace       // 保存内存数据（replace 覆盖同名）
export delimited using "output/y.csv", replace               // 导出 CSV

describe                           // 看结构：观察数、变量数、类型、标签
list var1 var2 in 1/5              // 列前 5 行（按当前排序，不是编号）
browse                             // 浏览窗口（只读）
tabulate year                      // 频数/占比/累计
summarize var                      //  Obs/均值/标准差/最小/最大
summarize var, detail              // 加中位数、分位数
tabstat varlist, statistics(n mean sd min max)                 // 自定义统计表
tabstat varlist, by(group) statistics(n mean sd min max)       // 分组统计

generate new = expr                // 生成新变量；= 赋值
replace new = expr if cond         // 修改已有变量
label variable new "说明（单位）"  // 加标签，不改数值
rename old new                     // 改变量名，不改数值
drop var                           // 删列
keep if cond                       // 保留符合条件的行（会改内存数据）
keep varlist                       // 只保留这些列
```

**易混点**（讲义反复强调）：
- `if cond` 只限定本次命令，`keep if` 才会真的删行。
- `==` 判断相等，`=` 赋值。
- 文本值加英文引号（`if reporttype == "A"`）；数值缺失是 `.` 不是 0。
- 保存数据 ≠ 保存代码：主窗口 Ctrl+S 存数据，Do-file Editor Ctrl+S 存代码。

## B. 数据清理专用（L5）

```stata
generate year = real(substr(Accper, 1, 4))    // 从日期文本前4位提取数值年份
count if missing(rd_expense)                   // 数缺失条数
misstable summarize rd_expense revenue assets  // 缺失汇总（Obs=. 普通缺失；Obs<. 非缺失）
duplicates report firmid year                  // 报告重复组合
duplicates tag firmid year, generate(dup)      // 给重复行打标记
isid firmid year                               // 检查组合唯一且非缺失
generate leverage = debt/assets if assets > 0 & assets < .   // 保护分母（>0 且非缺失）
```

**merge 与 append**：
```stata
merge 1:1 firmid year using "data/governance.dta"   // 一对一匹配合并
tabulate _merge          // _merge==1 仅主表；==2 仅用表；==3 匹配成功
keep if _merge == 3
drop _merge
append using "data/other_year.dta"                  // 追加同类记录（按列名对齐）
```
- merge 按"键"配对，不是按行号；append 按列名对齐。
- 1:1 / m:1 / 1:m 看哪一侧的键唯一。

**面板与滞后**：
```stata
xtset firm_num year          // 声明面板；报告 balanced/unbalanced、时间跨度
generate lag_roa = L.roa     // 滞后一期（按同一对象的实际年份，不是上一行）
bysort industry year: egen ind_mean_rd = mean(rdint)   // 组内均值填回每行
preserve                     // 暂存当前数据
collapse (mean) mrd=rdint (count) n=rdint, by(year)    // 汇总（行变少）
restore                      // 恢复暂存的数据
```

## C. 回归与固定效应（L6/L7）

```stata
regress rdint size if year == 2024, vce(robust)     // 简单OLS + 稳健SE
twoway (scatter rdint size) (lfit rdint size)       // 散点+拟合线
graph export "output/fig.png", replace
predict fitted, xb                                  // 拟合值（紧接回归）
predict resid, residuals                            // 残差
regress rdint i.state_owned, vce(robust)            // 虚拟变量回归
margins state_owned                                 // 各组预测均值
marginsplot, recast(scatter)                        // 画图（类别用散点不用连线）

regress rdint size controls, vce(cluster firm_num)  // 聚类SE
regress rdint size controls i.industry i.year, vce(cluster firm_num)  // 行业/年份FE
estimates store m1                                  // 暂存结果（内存）
estimates table m1 m2 m3, keep(size) b(%9.4f) se(%9.4f) stats(N r2)   // 并列成表

xtset firm_num year
xtreg rdint size controls i.year, fe vce(cluster firm_num)   // 企业FE
ssc install reghdfe            // 首次安装（需联网）
reghdfe rdint size controls, absorb(firm_num year) vce(cluster firm_num)  // 等价写法
```
**关键区分**：`vce(cluster)` 只改 SE；`fe`/`absorb()` 才加固定效应。

## D. DID 与事件研究（L8/L9）

```stata
generate post = year >= 2020
generate did = treat * post
regress employment treat post did, vce(cluster id)
regress employment i.treat##i.post, vce(cluster id)   // 因子变量等价写法
margins treat#post
marginsplot, xdimension(post) plotdimension(treat)

xtreg innovation did size leverage roa i.year, fe vce(cluster firm)  // 多期DID

* 事件研究
generate event_time = year - 2020
generate pre5 = treat * (event_time == -5)     // ... pre4 pre3 pre2
generate current = treat * (event_time == 0)   // ... post1 post2 post3 post4
xtreg innovation pre5 pre4 pre3 pre2 current post1 post2 post3 post4 ///
      size leverage roa i.year, fe vce(cluster firm)
test pre5 pre4 pre3 pre2                       // 联合检验政策前系数

* 安慰剂（虚拟政策时点）
generate placebo_2018 = treat * (year >= 2018)
xtreg innovation placebo_2018 controls i.year if year < 2020, fe vce(cluster firm)
```
**必做检查**：平行趋势（事件研究）、安慰剂、提前反应/溢出排除、聚类层级匹配政策层级。

## E. 工具变量（L12）

```stata
regress wage train_hours, vce(robust)                 // OLS（对照）
regress train_hours invite, vce(robust)               // 第一阶段
test invite                                           // 第一阶段F（单个工具=t²）
regress wage invite, vce(robust)                      // 简约式
regress train_hours invite, vce(robust)
predict double train_hat, xb
regress wage train_hat, vce(robust)                   // 手工第二阶段（仅理解系数）
ivregress 2sls wage (train_hours = invite), vce(robust) small  // 正式2SLS（用其SE）
estimates table ols iv, keep(train_hours) b(%9.4f) se(%9.4f) stats(N)
```
**不可忘**：报告第一阶段 F；论证外生性与排除限制；SE 用 `ivregress` 输出。

## F. 论文复现（L13）

```stata
areg LS OT_year ROA Size logL Lev CI LHolding Double IndD Age Loss HHI logGDP i.year, ///
     absorb(ID) vce(cluster ID)        // 企业FE用 absorb，聚类
list ID year LS IndD if e(sample)==0   // 找未进入回归的记录（缺失）
keep if e(sample)                      // 锁定基准样本
estimates store annual
estimates table annual weekday weekend, keep(OT_year OT_norm OT_wend) ///
     b(%9.4f) se(%9.4f) stats(N N_clust r2_a)
areg LS OT_year controls i.year if self_building==1, absorb(ID) vce(cluster ID)  // 稳健性子样本
```
**复现核对顺序**：观测数/企业数 → 变量口径（是否又缩尾/取对数/加滞后）→ 模型设定 → 括号是 SE 还是 t 值 → 小数位。

## G. 常用选项速记

| 写法 | 含义 |
| --- | --- |
| `i.var` | 按类别处理（生成虚拟变量） |
| `i.a##i.b` | 含 a、b 主效应及交互项 |
| `i.a#i.b` | 只含交互项 |
| `vce(robust)` | 异方差稳健 SE |
| `vce(cluster var)` | 按 var 聚类 SE |
| `fe` / `absorb()` | 固定效应 |
| `if` | 限定本次命令样本 |
| `in 1/5` | 按当前排序取前 5 行 |
| `///` | 命令续行 |
| `, replace` | 覆盖同名输出 |
