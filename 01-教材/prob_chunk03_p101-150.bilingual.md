
<!-- ===== PDF p101 ===== -->
<span style="color:#2471a3;">**[example]**</span>

### <span style="color:#c0392b;">例 2.3：问答问题（The Quiz Problem）</span>（续）

如果第一次尝试回答的问题答错了，问答测验就提前终止，也就是说，此人**不允许再尝试回答第二道题**（is not allowed to attempt the second question）。

答案并不显而易见，因为这里存在一个权衡（tradeoff）：先试着回答更<mark>难</mark>但奖励更高的问题，一旦答对可获得更高奖励，但答对的概率更低；反之，先回答较简单的问题虽然成功概率更高，但随后仍有机会去争取更高的奖励。因此我们就把奖励金额 $X$ 视为一个**随机变量**（as a random variable），并针对两种策略分别计算 $X$ 的**期望值**（expected value）$E[X]$（cf. 图 2.9）：

---

**策略 (a)：先回答第 1 题。** 此时 $X$ 的概率质量函数（PMF, probability mass function）由下式给出（cf. 图 2.9 的左半部分）：

<span style="color:#00838f;">$X$ 取 0 元（第 1 题答错，测验以此终止）：</span>

```math
p_X(0) = 0.2,
```

<span style="color:#00838f;">$X$ 取 100 元（第 1 题答对、第 2 题答错）：</span>

```math
p_X(100) = 0.8 \cdot 0.5,
```

<span style="color:#00838f;">$X$ 取 300 元（两道题都答对）：</span>

```math
p_X(300) = 0.8 \cdot 0.5,
```

于是我们得到

```math
E[X] = 0.8 \cdot 0.5 \cdot 100 + 0.8 \cdot 0.5 \cdot 300 = \$160.
```

---

**策略 (b)：先回答第 2 题。** 此时 $X$ 的概率质量函数为（cf. 图 2.9 的右半部分）：

<span style="color:#00838f;">$X$ 取 0 元（第 2 题答错，测验以此终止）：</span>

```math
p_X(0) = 0.5,
```

<span style="color:#00838f;">$X$ 取 200 元（第 2 题答对、第 1 题答错）：</span>

```math
p_X(200) = 0.5 \cdot 0.2,
```

<span style="color:#00838f;">$X$ 取 300 元（两道题都答对）：</span>

```math
p_X(300) = 0.5 \cdot 0.8,
```

于是我们得到

```math
E[X] = 0.5 \cdot 0.2 \cdot 200 + 0.5 \cdot 0.8 \cdot 300 = \$140.
```

由于策略 (a) 下的期望奖励更高，因此先回答第 1 题是更优的策略（preferred strategy）。

---

<span style="color:#7f8c8d;">**Figure 2.9: Sequential description of the sample space of the quiz problem**（图 2.9：问答问题样本空间的序列化描述，sequential description）</span>

<!-- ===== PDF p102 ===== -->
# <span style="color:#c0392b;">第 2 章 离散型随机变量（Discrete Random Variables）</span>

<span style="color:#2471a3;">**[example·续]**</span> <span style="color:#c0392b;">答 题 得 奖 例 子 的 收 尾 与 推 广</span>

因此，最好先尝试较简单的那道题。

现在我们来推广这个分析。设 $P_1$ 与 $P_2$ 分别为正确回答第 1、2 两题的概率，并设 $V_1$ 与 $V_2$ 为与之对应的奖品（prize）价值。如果先回答第 1 题，我们有

```math
E_1 = P_1 V_1 + P_1 P_2 V_2 = P_1 \bigl( V_1 + P_2 V_2 \bigr),
```

而如果先回答第 2 题，我们有

```math
E_2 = P_2 V_2 + P_2 P_1 V_1 = P_2 \bigl( V_2 + P_1 V_1 \bigr).
```

由此可见，当且仅当

```math
\frac{P_1 V_1}{1 - P_1} \; > \; \frac{P_2 V_2}{1 - P_2}
```

时，先回答第 1 题才是最优的。

因此，最优的做法是**按照表达式 $P V/(1 - P)$ 递减的顺序**来排列各题；对于一个正确回答概率为 $P$、价值为 $V$ 的题目而言，这个表达式恰好提供了一种便捷的"品质指标"（index of quality）。有趣的是，这一规则可以推广到多于两题的情形（见章末习题）。

> <span style="color:#1e8449;">**[note] 译者注:**</span> 这里导师用一个数字 $E[X]$ 比较两种策略，背后其实是一次更底层的方法论选择：为什么用期望，而不是"最大可能奖励"或"最坏情况"。第一性原理是，期望在"重复试验取平均"的意义下度量单位投入的平均回报，它是可线性相加的标量，于是能把一整个随机结果压缩成一条可排序的数字；而"最大值"只盯着最好的分支、看不见概率权重，"最坏情形"又过度保守。你在 6.042J 的排序与博弈讨论里其实已见过同一动机：当结果不确定时，理性决策往往收敛于最大化某个"概率加权的收益"，而不是咬住一个极端分支。注意适用边界：期望适合"可以重复、越平均越稳"的场景；若你只能玩一次而且输不起，最坏情形或方差才是更合适的抓手——这正是本章后面引入方差的伏笔。

---

<span style="color:#2471a3;">**[section]**</span> <span style="color:#c0392b;">2.5 多个随机变量的联合分布律（Joint PMFs of Multiple Random Variables）</span>

概率模型常常涉及多个随机变量（random variable）。例如，在医学诊断的情境（context）中，若干项检验（test）的结果可能具有重要意义；在网络的情境中，若干台路由器（router）的工作负载（workload）可能令人关注。所有这些随机变量都联系于同一个试验（experiment）、同一个样本空间（sample space）和同一条概率律（probability law），而它们的取值之间可能以有趣的方式相互关联。这促使我们去考虑那些**同时涉及多个随机变量**的事件的概率。在本节中，我们将把迄今所建立的分布律（PMF）与期望（expectation）的概念推广到多个随机变量。稍后，我们还会建立与第 1 章所讨论思想密切平行的条件作用（conditioning）与独立性（independence）的概念。

考虑两个与同一试验相联系（associated with the same experiment）的离散型随机变量 $X$ 与 $Y$。$X$ 与 $Y$ 所能取的各值的概率，由 $X$ 与 $Y$ 的联合分布律（joint PMF）刻画，记为 $P_{X,Y}$。

<span style="color:#2471a3;">**[definition]**</span> <span style="color:#00838f;">特别地，若 $(x,y)$ 是 $X$ 与 $Y$ 的一组可能取值（pair of possible values），那么这一组 $(x,y)$ 的概率质量（probability mass）就是事件 $\{X = x,\ Y = y\}$ 的概率：</span>

```math
P_{X,Y}(x, y) = P(X = x,\ Y = y).
```

在本文及别处，我们都使用缩写的记号 $P(X = x,\ Y = y)$，以取代更严格、更完整的写法 $P(\{X = x\} \cap \{Y = y\})$ 或 $P(X = x \text{ 且 } Y = y)$。

<!-- ===== PDF p103 ===== -->
<span style="color:#2471a3;">**[section]**</span> 第 2.5 节 多随机变量的联合概率质量函数（Joint PMFs of Multiple Random Variables） — 页 93

联合 PMF 决定了任何可用随机变量 $X$ 和 $Y$ 描述的**事件（event）**的概率。例如，若 $A$ 是全体具有某种性质的二元组 $(x,\,y)$ 所构成的集合，那么

```math
P\bigl((X,Y) \in A\bigr) = \sum_{(x,y)\in A} P_{X,Y}(x,y)\,.
```

事实上，我们还可以利用以下公式计算 $X$ 和 $Y$ 各自的概率质量函数：

```math
p_X(x) = \sum_y P_{X,Y}(x,y)\,,
```

```math
p_Y(y) = \sum_x P_{X,Y}(x,y)\,.
```

$p_X(x)$ 的公式可用如下计算加以验证：

```math
p_X(x) = P(X = x) = \sum_y P(X = x,\ Y = y)\,,
```

其中第二个等式成立是因为事件 $\{X = x\}$ 正是当 $y$ 遍历 $Y$ 的一切不同取值时，互不相交事件 $\{X = x,\ Y = y\}$ 之并。$p_Y(y)$ 的公式可类似地验证。我们有时把 $p_X$ 和 $p_Y$ 称为**边际概率质量函数（marginal PMF）**，以区别于联合 PMF。

我们可以用**表格法（tabular method）**由联合 PMF 计算边际 PMF。在这里，$X$ 与 $Y$ 的联合 PMF 排布在一张二维表中，$X$ 或 $Y$ 在某一给定取值处的边际 PMF 分别通过对表格中相应一列或一行的表项求和得到。该方法由下面的例子与图（Fig.）2.10 说明。

---

<span style="color:#2471a3;">**[example]**</span> **例 2.9（Example 2.9）**　　考虑两个随机变量 $X$ 和 $Y$，其联合 PMF 如图 2.10（Fig. 2.10）所示。边际 PMF 通过沿各列（对 $X$ 的边际 PMF）与沿各行（对 $Y$ 的边际 PMF）对表项求和而算出，正如图中所示。

---

<span style="color:#2471a3;">**[section]**</span> <span style="color:#c0392b;">**多随机变量的函数**</span>

当存在多个感兴趣的随机变量时，可以通过考虑涉及这些随机变量中若干者的**函数（function）**来生成新的随机变量。特别地，随机变量 $X$ 与 $Y$ 的某一函数 $Z = g(X, Y)$ 定义了另一个随机变量。其 PMF 可根据联合 PMF 依下式计算：

```math
p_Z(z) = \sum_{ \{(x,y)\,:\, g(x,y) = z\} } P_{X,Y}(x,y)\,.
```

<!-- ===== PDF p104 ===== -->
<span style="color:#2471a3;">**[本节接续]**</span> 2.5 相互独立下的多个随机变量&#160;§2.5&#160;Joint PMFs and their Marginals（联合 PMF 及其边缘分布）——本页为 **Example 2.9 的续接（PDF 续接自 103，内容跨至 105）**。

<span style="color:#2471a3;">**[OCR 残缺/图注提示]**</span> 本页顶部为 **Fig. 2.10** 图注区域（横轴为 $x$、纵轴为 $y$ 的坐标标注 `<span style="color:#7f8c8d;">[OCR 残缺]</span>`，为例 2.9 中联合 PMF 的联合分布图）。图中每个方格中的数字即表示 $\boldsymbol{p}_{X,Y}(x,y)$ 的取值。

---

## <span style="color:#c0392b;">2.5 联合 PMF 及其边缘分布（续）</span>

**计算某函数/边缘 PMF 的表格方法（method for calculating PMFs from the joint PMF table）：**

当 $X,Y$ 的联合 PMF $\boldsymbol{p}_{X,Y}(x,y)$ 以表格给出时，表中每个方格 `(x, y)` 的数字即给出 $\boldsymbol{p}_{X,Y}(x,y)$ 的值。

计算边缘 PMF（marginal PMF）$P_X(x)$：对给定的 $x$ 值，把表格中**对应 $x$ 的一列**的数字相加。对于任意 $y$ 值，则可得到 $P_Y(y)$。
同理，为计算 $P_Y(y)$：对给定的 $y$ 值，把表格中**对应 $y$ 的一行**的数字相加。
例如（for example）：

```math
P_X(2) = \frac{7}{20}
```

<span style="color:#7f8c8d;">[OCR 残缺：上式的中间若干分母项 $\frac{\cdot}{20}+\frac{\cdot}{20}+\cdots=\frac{7}{20}$ 未能清晰辨识；边缘求和中以列求和实现，其加和结果 $P_X(2)=7/20$ 可确认。]</span>

---

### <span style="color:#c0392b;">期望值法则（Expected Value Rule）用于函数的情形</span>

期望值法则（the expected value rule）对于函数的情形自然推广为如下形式：

```math
\boxed{\ \text{E}\big[g(X,Y)\big]=\sum_{x}\sum_{y} g(x,y)\,p_{X,Y}(x,y)\ }
```

**线性特殊情形（linear special case）：** 当 $g$ 具有形如 $aX+bY+c$ 的**线性（linear）**形式时，有：

```math
\text{E}[aX+bY+c]=a\,\text{E}[X]+b\,\text{E}[Y]+c
```

---

> <span style="color:#1e8449;">**[note] 译者注:**</span> 这一页把两个动作缝合在一起：由联合 PMF 沿列/沿行求和得到边缘 PMF $p_X,p_Y$，再对函数 $Z=g(X,Y)$ 用 $E[Z]=\sum_x\sum_y g(x,y)p_{X,Y}(x,y)$ 取期望。请把"按行/按列把表格全部项加总"命名成模板「表格边缘化求和」——它就是 6.042J 里多重求和的顺序重排，也是 Strang《18.065 矩阵》中"按列法与按行法得到同一总数"的离散版本：一张二维表就是联合分布，沿 $y$ 求和就坍缩回关于 $x$ 的一维分布。与 6.042J product-rule 的接通点在联合概率上：求 $\{X=x,Y=y\}$ 这类交事件的概率，正是"先按 $y$ 划分、再在每片内按规则累加"。要记住的分界是：边缘求和永远成立(因为 $\{X=x,Y=y\}$ 两两互斥)，而把它继续拆成更简单的乘积则要看独立性——那是下一节的引子。

### <span style="color:#c0392b;">例 2.9（续，Z=X+2Y）（Example 2.9, continued, Z=X+2Y）</span>

给定 $X$ 与 $Y$ 的联合 PMF（joint PMF）：其**联合分布表见图（Fig. 2.10）**，并考虑由此定义的一个**新随机变量（random variable）**

```math
Z=X+2Y
```

则 $Z$ 的 PMF $p_Z(z)$ 可通过遍历集合（the set）

```math
\{(x,y)\ \big|\ x+2y=z\}
```

将其中所有相应的联合概率 $p_{X,Y}(x,y)$ 求和而得到（<span style="color:#7f8c8d;">[OCR 残残缺]</span> 本页为 **Example 2.9（续）之开端**，具体求和运算与逐项结果续接至 PDF 第 105 页）。

<span style="color:#7f8c8d;">[OCR 残余提示]</span> 本页文字在 $p_Z(z)$ 求和的集合定义处断续，行末 "$Z$ 可取的 case / 对应的 $z$ 值分类" 等文字残缺，无法审定，故以续接方式标注。

<!-- ===== PDF p105 ===== -->
# <span style="color:#c0392b;">Discrete Random Variables（离散随机变量）— 第 2 章 · 第 95 页（接上页）</span>

<span style="color:#2471a3;">**[section]**</span> ## 2.5 多个随机变量的联合 PMF（Joint PMFs of Multiple Random Variables）

本页为 **Example 2.9（续）**（$Z = X + 2Y$）的**续接**——继续利用 Fig. 2.10 中的联合 PMF 计算 $Z$ 的 PMF 及其期望值；页末开启新小节「多于两个随机变量的情形」。

---

### <span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">Example 2.9（续，Z=X+2Y）：compute the PMF and expectation of $Z$</span>

利用 Fig. 2.10 给出的 joint PMF（联合 PMF），我们有如下的 PMF 取值（denominator（分母）统一为 $20$）：

```math
\begin{aligned}
p_Z(3) &= \tfrac{1}{20}, & p_Z(4) &= \tfrac{1}{20}, & p_Z(5) &= \tfrac{2}{20}, \\
p_Z(6) &= \tfrac{2}{20}, & p_Z(7) &= \tfrac{4}{20}, & p_Z(8) &= \tfrac{3}{20}, \\
p_Z(9) &= \tfrac{3}{20}, & p_Z(10) &= \tfrac{2}{20}, & p_Z(11) &= \tfrac{1}{20}, \\
p_Z(12) &= \tfrac{1}{20}.
\end{aligned}
```

$Z$ 的期望值（expected value）可从其 PMF 直接求得：

```math
E[Z] = \sum_z z\,p_Z(z)
= 3\cdot\frac{1}{20} + 4\cdot\frac{1}{20} + 5\cdot\frac{2}{20} + 6\cdot\frac{2}{20} + 7\cdot\frac{4}{20}
+ 8\cdot\frac{3}{20} + 9\cdot\frac{3}{20} + 10\cdot\frac{2}{20} + 11\cdot\frac{1}{20} + 12\cdot\frac{1}{20}
= \frac{151}{20} = 7.55 \; .
```

若数值总和复算：$\big(3 + 4 + 10 + 12 + 28 + 24 + 27 + 20 + 11 + 12\big)/20 = 151/20$。

---

此外，我们也可以利用下述公式得到 $E[Z]$：

```math
E[Z] = E[X] + 2E[Y] \; .
```

由图 2.10 给出的 marginal PMFs（边缘 PMF / 边缘分布），我们有：

```math
E[Y] = 1\cdot\frac{3}{20} + 2\cdot\frac{7}{20} + 3\cdot\frac{7}{20} + 4\cdot\frac{3}{20} = \frac{50}{20} \; .
```

即边缘分布 $p_Y(y)$ 取值为 $\frac{3}{20},\frac{7}{20},\frac{7}{20},\frac{3}{20}$（对 $y = 1, 2, 3, 4$，总和为 $20$）。

<span style="color:#7f8c8d;">[OCR 残缺：$E[X]$ 表中式 $E[X] = 1\cdot p_X(1) + 2\cdot p_X(2) + 3\cdot p_X(3) + 4\cdot p_X(4)$ 右侧各分式分子在提取时错位（读到 $\frac{3}{20},\frac{8}{20},\frac{3}{20},\frac{6}{20}$ 之类，但其加权和与结果不符），无法一一核对；可确认的拼版结果（result）为 $E[X] = 51/20$。]</span>

```math
E[X] = \frac{51}{20} \; , \qquad E[Y] = \frac{50}{20} \; .
```

因此

```math
E[Z] = \frac{51}{20} + 2\cdot\frac{50}{20} = \frac{151}{20} = 7.55 \; .
```

此结果与前面对 $Z$ 的 PMF 直接求期望得到的一致，验证了期望的线性性质（linearity of expectation）。

---

### <span style="color:#2471a3;">**[section]**</span> More than Two Random Variables（多于两个随机变量的情形）

三个随机变量 $X, Y, Z$ 的 joint PMF（联合 PMF）的界定方式与上述情形完全类似（by analogy with the above）：

```math
p_{X,Y,Z}(x, y, z) = P(X = x,\; Y = y,\; Z = z),
```

对所有可能的数值三元组（all possible triplets of numerical values）$(x, y, z)$ 成立。相应的 marginal PMFs（边缘 PMF）也类似地由如下形式的等式得到：

```math
p_{X,Y}(x, y) = \sum_z p_{X,Y,Z}(x, y, z),
```

以及

```math
p_X(x) = \sum_y \sum_z p_{X,Y,Z}(x, y, z) \; .
```

> <span style="color:#7f8c8d;">[跨页续接：本页在 $p_X(x) = \sum_y \sum_z p_{X,Y,Z}(x, y, \cdot)$ 求和式处截断，后续关于「三变量及以上情形」的展开（含函数期望值法则推广）续接至 PDF 第 96 页。]</span>

<!-- ===== PDF p106 ===== -->
# <span style="color:#c0392b;">Discrete Random Variables（离散随机变量）— 第 2 章 · 第 96 页（接上页）</span>

<span style="color:#2471a3;">**[公式规则]**</span> 关于函数的期望值规则（期望规则，expected value rule for functions）由下式给出：

```math
E[g(X, Y, Z)] = \sum_x \sum_y \sum_z g(x, y, z)\, p_{X, Y, Z}(x, y, z)
```

若 $g$ 是线性函数（linear），且具有形式：

```math
g(x, y, z) = ax + by + cz + d
```

那么

```math
E[aX + bY + cZ + d] = aE[X] + bE[Y] + cE[Z] + d \, .
```

此外，上述结论可自然地推广到超过三个随机变量的情形。例如，对任意随机变量 $X_1, X_2, \ldots, X_n$ 和任意标量（scalars）$a_1, a_2, \ldots, a_n$，我们有：

```math
E\!\left[\sum_{i=1}^{n} a_i X_i\right] = \sum_{i=1}^{n} a_i E[X_i] \, .
```

---

> <span style="color:#1e8449;">**[note] 译者注:**</span> $E\big[\sum_{i=1}^{n}a_iX_i\big]=\sum a_iE[X_i]$ 是整章"最危险又最强大"的一条性质，因为它**不需要 $X_i$ 相互独立**。第一性原理是：期望本质是一个"把每个结果乘以概率再加总"的线性算子，求和号与系数 $a_i$ 都能直接穿进内层累加里交换次序，而这个交换只用到加法交换/结合律，和 $X_i$ 之间是否有关、有多少关联毫无关系。你可以用 CSAPP 的思维来锚定：把每个 $X_i$ 看作一个"带权随机贡献"、把 $E$ 看作一个线性累加器，只要累加器对每个分量分别记账，总账就等于各分账之和；依赖结构只改动"波动"(联合分布)，不碰"账本合计"。这与下一节的方差形成鲜明对照——均值恒可线性叠加，而 $var(\sum X_i)$ 必须具备独立性。6.006(CLRS) 里无数随机化分析(如线性搜索期望次数、快排期望复杂度)其实都在反复调用这一条。

<span style="color:#2471a3;">**[例]**</span> <span style="color:#c0392b;">**Example 2.10. Mean of the Binomial（二项分布的均值）.**</span> 你的概率班有 300 名学生（students），每名学生以概率 $1/3$ 获得 A，且与其他任何学生相互独立。设 $X$ 为获得 A 的学生人数（number of students that get an A），问 $X$ 的均值（mean）是多少？记

```math
X_i = \begin{cases} 1, & \text{若第 } i \text{ 名学生获得 A，}\\ 0, & \text{否则。} \end{cases}
```

于是 $X_1, X_2, \ldots, X_n$ 是以公共均值 $p = 1/3$ 的伯努利随机变量（Bernoulli random variables）。它们的和

```math
X = X_1 + X_2 + \cdots + X_n
```

即为获得 A 的学生人数。由于 $X$ 是 $n$ 次独立试验（independent trials）中“成功”（successes）的次数，因此它是参数为 $n$ 和 $p$ 的二项随机变量（binomial random variable）。利用 $X$ 作为 $X_i$ 之和的线性性质（linearity），我们有

```math
E[X] = \sum_{i=1}^{300} E[X_i] = \sum_{i=1}^{300} \frac{1}{3} = 300 \cdot \frac{1}{3} = 100 .
```

若将同样的计算推广到一般的学生人数 $n$ 和等于 $p$ 的获得 A 的概率，我们得到

```math
E[X] = \sum_{i=1}^{n} E[X_i] = \sum_{i=1}^{n} p = np .
```

---

<span style="color:#2471a3;">**[例]**</span> <span style="color:#c0392b;">**Example 2.11. The Hat Problem（帽子问题）.**</span> 假设 $n$ 个人把帽子都扔进一个盒子里，然后每人随机拿取一顶帽子（Each hat can be picked by only one person，每顶帽子只能被一个人拿走；且每个帽子到人的分配等可能）。设 $X$ 为拿回自己帽子的人数（number of people that get back their own hat），问 $X$ 的期望值（expected value）是多少？

对第 $i$ 个人，我们引入一个随机变量 $X_i$，当此人选回/拿到自己的帽子时取值 1，否则取值 0。由于 $P(X_i = 1) = 1/n$ 且 $P(X_i = 0) = 1 - 1/n$，故 $X_i$ 的均值为

```math
E[X_i] = 1 \cdot \frac{1}{n} + 0 \cdot \left(1 - \frac{1}{n}\right) = \frac{1}{n} .
```

<!-- ===== PDF p107 ===== -->
# <span style="color:#c0392b;">97</span>

> 承接上一页的例题（指示随机变量 indicator random variables 的应用）：
>
> 现在我们得到
>
> ```math
> E[X] = E[X_1] + E[X_2] + \cdots + E[X_n] = n \cdot \frac{1}{n} = 1 .
> ```

---

> <span style="color:#1e8449;">**[note] 译者注:**</span> 帽子问题把"拿回自己帽子的人数 $X$"拆成 $n$ 个最简单的伯努利指示变量 $X_i$(第 $i$ 人拿回帽子则取 1)，再用期望线性性 $E[X]=\sum E[X_i]=n\cdot\tfrac{1}{n}=1$ 一笔算毕。请把「指示随机变量法(Indicator Trick)」当作一条命名模板背下来：凡是"计数型"随机变量，几乎总能写成一系列取值 0/1 的指示变量之和，于是期望退化为把各"命中概率"相加，而 $E[X_i]$ 又等于单点概率 $P(X_i=1)$。这里的诀窍是：要找期望，只需单个事件概率 $1/n$，根本不用碰"至少一人拿回自己帽子"这类带依赖的联合事件，正是线性性让我们绕开了相关性。CSAPP 的随机化与 6.006 的算法分析里这是家常便饭——分析哈希表期望冲突数、随机化快排交换次数，本质都在重复这一招。

# <span style="color:#c0392b;">关于联合 PMF 的事实小结（Summary of Facts About Joint PMFs）</span>

<span style="color:#2471a3;">**[定义/说明]**</span>
设 $X$ 和 $Y$ 是与同一个实验（experiment）相关联的随机变量（random variables）。$X$ 与 $Y$ 的联合 PMF（joint PMF）$p_{X,Y}$ 定义为

```math
p_{X,Y}(x,\, y) = P(X = x,\ Y = y).
```

- $X$ 与 $Y$ 的边缘 PMF（marginal PMFs）可由联合 PMF 通过如下公式求得：

```math
p_X(x) = \sum_y p_{X,Y}(x,\, y), \qquad
p_Y(y) = \sum_x p_{X,Y}(x,\, y).
```

- $X$ 与 $Y$ 的函数 $g(X, Y)$ 定义了另一个随机变量（another random variable），且

```math
E\big[\,g(X, Y)\,\big] = \sum_x \sum_y g(x,\, y)\, p_{X,Y}(x,\, y).
```

- 若 $g$ 是线性的（linear），形如 $aX + bY + c$，则

```math
E\big[\,aX + bY + c\,\big] = a\,E[X] + b\,E[Y] + c.
```

- 以上结论当涉及两个以上的随机变量时，均有自然的推广（natural extensions）。

---

# <span style="color:#c0392b;">2.6 条件作用（CONDITIONING）</span>

与我们在第 1 章的讨论类似，条件概率（conditional probabilities）可用于捕获各类事件（events）关于某随机变量各可能取值所传达的信息。由此我们自然而然引入条件 PMF（conditional PMFs），即针对某一特定事件发生、或针对另一个随机变量取某给定值的情形。在本节中，我们将发展这一思想，并讨论条件 PMF 的性质。实际上，其中并没有多少全新的内容，只是对第 1 章已熟悉的诸多概念做进一步的阐述（elaboration），并引入一些新的记号（notation）。

<!-- ===== PDF p108 ===== -->
# <span style="color:#c0392b;">Discrete Random Variables（离散随机变量）</span>

## <span style="color:#c0392b;">Conditioning a Random Variable on an Event（对事件条件下的随机变量条件化）</span>

随机变量 $X$ 在特定事件 $A$（其中 $P(A)>0$）下的**条件分布列**（conditional PMF）由下式定义：

```math
P_{X\mid A}(x)=P(X=x \mid A)=\frac{P(\{X=x\}\cap A)}{P(A)}.
```

注意，对不同取值 $x$，事件 $\{X=x\}\cap A$ 是互不相交的，它们的并集为 $A$，因此

```math
P(A)=\sum_{x} P(\{X=x\}\cap A).
```

将上面两式结合，我们看到 $P_{X\mid A}$ 是一个**合法的分布列**（legitimate PMF）。

条件分布列的计算与其无条件情形相似：要求得 $P_{X\mid A}(x)$，我们把导致 $X=x$ 且属于条件事件 $A$ 的那些结果概率相加，然后除以 $P(A)$ 进行**归一化**（normalize）。

---

<span style="color:#2471a3;">**[Example 例题 2.12]**</span>

**单次掷出偶数面（例 2.12，原文为英文）**

掷一枚均匀的六面骰子，设 $X$ 为掷出的点数，设 $A$ 为事件「掷出的点数为偶数」。则由上述公式可得：

```math
P_{X\mid A}(k)=P(X=k\mid \text{roll is even})=\frac{P(X=k\text{ and }X\text{ is even）}}{P(\text{roll is even})}
```

即

```math
P_{X\mid A}(k)=
\begin{cases}
1/3, & \text{if } k=2,\,4,\,6,\\
0, & \text{otherwise}.
\end{cases}
```

---

<span style="color:#2471a3;">**[Example 例题 2.13]**</span>

**重复参加考试（例 2.13，原文为英文）**

一名学生将反复参加某次考试，最多可参加 $n$ 次，每次通过的概率为 $p$，且与之前的尝试次数独立。已知该学生通过了考试，求所需尝试次数的分布列（PMF）。

设 $A$ 为事件「该学生通过了考试」（在至多 $n$ 次尝试内）。我们引入随机变量 $X$，它表示在允许无限次尝试的情况下所需的尝试次数。于是 $X$ 是参数为 $p$ 的**几何随机变量**（geometric random variable），且 $A=\{X\le n\}$。我们有

```math
P(A)=\sum_{m=1}^{n}(1-p)^{m-1}p.
```

---

<span style="color:#7f8c8d;">[OCR 残缺：本页末尾的求和与推导在原文 OCR 中字符错乱，已按几何分布求和语义还原；公式部分字符无法辨认处未臆造。例 2.13 的求解（对 $P_{X\mid A}$ 的归一化）延续至下一页。]</span>

<!-- ===== PDF p109 ===== -->
# <span style="color:#c0392b;">Discrete Random Variables（离散随机变量）</span>

## <span style="color:#c0392b;">对事件条件下的随机变量条件化（续 Example 2.13，p.109）</span>

---

<span style="color:#2471a3;">**[figure]**</span> <span style="color:#c0392b">**Fig. 2.11**</span>

> <span style="color:#7f8c8d;">Bertsekas & Tsitsiklis, §2.4, p.109</span>

**图 2.11：条件分布列 $p_{X\mid A}$ 的 Visualization（可视化）与 calculation（计算）。**

我们沿用连续上一页的 Example（例题）2.13。我们从 $X$ 的分布列（PMF）出发，将不属于条件事件 $A$ 的所有 $k$ 所对应的 PMF 取值**设为 $0$**（set to zero），然后用 $P(A)$ 对这些取值进行 **归一化**（normalize），从而得到条件分布列（conditional PMF）：

```math
p_{X\mid A}(k) =
\begin{cases}
\ldots, & \text{if } k=1,\ldots,12,\\
\ldots, & \text{otherwise}.
\end{cases}
```

<span style="color:#7f8c8d;">[OCR 残缺：原图中该分段函数在 $k=1,\ldots,12$ 与 otherwise 时的具体取值因字符错乱无法辨认，此处未臆造，仅保留可辨识的取值域与分界结构 $k=1,\ldots,12$。]</span>

---

<span style="color:#2471a3;">**[figure]**</span> <span style="color:#c0392b">**Fig. 2.12**</span>

> <span style="color:#7f8c8d;">Bertsekas & Tsitsiklis, §2.4, p.109</span>

**图 2.12：条件分布列 $p_{X\mid A}(x)$ 的 Visualization（可视化）与 calculation（计算）。**

对于每个 $x$，我们把落在交集 $\{X=x\}\cap A$ 中那些结果的概率**相加**（add），再用 $P(A)$ 进行 **归一化**（normalize）：

```math
p_{X\mid A}(x) = \frac{\sum_{\text{outcomes in }\{X=x\}\cap A} P(\text{outcome})}{P(A)}.
```

> 两种视角（图 2.11 的「置零 + 归一化」与图 2.12 的「交集切片求和 + 归一化」）在数学上等价，都源自定义式 $p_{X\mid A}(x)=P(\{X=x\}\cap A)/P(A)$ 的直接演绎。

<span style="color:#7f8c8d;">[OCR 残缺：图 2.12 下方用于标注具体概率数值的坐标轴刻度行（原文形如 "JI." '-' Jl... 的一行）在图片 OCR 中完全乱码，无法还原，故外部数值轴未予转录。]</span>

---

## <span style="color:#c0392b;">在观测到另一随机变量取值下的条件化（Conditioning on a Random Variable）</span>

<span style="color:#2471a3;">**[section]**</span>

在许多情况下，我们并不精确知道随机变量（random variable）$X$ 的实现值，而只知道某**部分信息**（partial knowledge）——例如，我们可能对另一个随机变量 $Y$ 的取值有了局部的了解，即已知 $Y$ 落在了某个取值上（其满足 $p_Y(y)>0$）。这种知识（This knowledge）便由**条件分布列**（conditional PMF）……

<span style="color:#7f8c8d;">[OCR 残缺：本页结尾关于“该部分知识如何被条件分布列 $p_{X\mid Y}$ 捕获”的完整叙述在 OCR 中仅有零散单词（"is captured…"），句子不完整，故未臆造补全；内容继续衔接至下一页图 2.13（条件 PMF $p_{X\mid Y}(x\mid y)$ 的可视化）。]</span>

---

<span style="color:#7f8c8d;">[跨页续接：本节「在给定另一随机变量 $Y$ 的取值下求 $X$ 的条件分布」正式定义与公式见下一页（Fig. 2.13，第 110 页）。]</span>

<!-- ===== PDF p110 ===== -->
# <span style="color:#c0392b;">2.13 图：条件 PMF $P_{X\mid Y}(x\mid y)$ 的可视化</span>

<span style="color:#2471a3;">图注</span>

**Figure 2.13**: Visualization of the conditional PMF $P_{X\mid Y}(x\mid y)$ (图 2.13：条件 PMF $P_{X\mid Y}(x\mid y)$ 的可视化)。

For each $y$, we view the slice $Y = y$ and renormalize so that we obtain the conditional PMF $P_{X|Y}$ and its normalization equals $1$.

（对于每个 $y$，我们取切片 $Y = y$（the slice $Y=y$）并重新归一化（renormalize），从而得到条件 PMF $P_{X|Y}$，其归一化结果为 $1$。）

<span style="color:#7f8c8d;">[本页为插图页，正文 OCR 不可用]</span>

<!-- ===== PDF p111 ===== -->
# <span style="color:#c0392b;">Sec. 2.6 Conditioning（条件化）</span>

## <span style="color:#c0392b;">用序贯方法计算联合分布列（Joint PMF via the Sequential Approach）</span>

**条件分布列**（conditional PMF）在计算**联合分布列**（joint PMF）时往往很方便，可采用序贯（sequential）的方法，并利用如下公式：

```math
p_{X,Y}(x,y)=p_Y(y)\,p_{X\mid Y}(x\mid y),
```

或其对偶形式：

```math
p_{X,Y}(x,y)=p_X(x)\,p_{Y\mid X}(y\mid x).
```

该方法与第 1 章中**乘法规则**（multiplication rule）的用法完全类似。下面的例子给出说明。

---

> <span style="color:#1e8449;">**[note] 译者注:**</span> $p_{X,Y}(x,y)=p_Y(y)\,p_{X\mid Y}(x\mid y)$ 是把"条件的先后顺序"写进分布律里，本质就是 6.042J 中"先按条件分组、再在组内按比例分配"思想的随机变量版本。直觉读法是：先问 $Y=y$ 有多常见(权重 $p_Y(y)$)，再在"已知 $Y=y$"的切片内部，用 $p_{X\mid Y}(x\mid y)$ 这个在切片上已归一的分布去分配 $X$。这其实是第一章全概率定理的随机变量版：把样本空间按 $Y$ 的全部取值切分成互斥的片，再对各片加权求和 $p_X(x)=\sum_y p_Y(y)p_{X\mid Y}(x\mid y)$。命名成模板「给定条件的归一化」：在 $Y=y$ 的切片上"重新归一化"得到的 $p_{X\mid Y}$，在这个子集内部自行满足概率和为 1，与第一章序贯树状图中"分支权重×叶条件概率"的乘法规则完全同构。

<span style="color:#2471a3;">**[Example 例题 2.14]**</span>

**梅·B·赖特教授（Professor May B. Right）**

赖特教授经常把事实搞错，她对学生每个问题的回答都是错误的概率为 $1/4$，且与其他问题**相互独立**（independent）。在每节课中，赖特教授会被问到 $0$、$1$ 或 $2$ 个问题，概率相等，各为 $1/3$。设 $X$ 为赖特教授在某节课被问到的题目数，设 $Y$ 为该节课上她答错的题目数。为构造联合分布列 $p_{X,Y}(x,y)$，我们需要对 $x$ 与 $y$ 的各种取值组合计算概率 $P(X=x,\,Y=y)$。这可以通过对实验进行序贯描述并运用乘法规则来完成，如图 2.14 所示。例如，对于「被问到一道题且答错」的情形，我们有：

```math
p_{X,Y}(1,1)=p_X(x)\,p_{Y\mid X}(y\mid x)=\frac{1}{3}\cdot\frac{1}{4}=\frac{1}{12}.
```

联合分布列可用一个二维表格表示，如图 2.14 所示。它可用来计算任何感兴趣事件的概率。例如，我们有：

```math
P(\text{至少答错一道题})=p_{X,Y}(1,1)+p_{X,Y}(2,1)+p_{X,Y}(2,2)=\frac{1}{12}+\frac{6}{48}+\frac{1}{48}=\frac{4}{48}+\frac{6}{48}+\frac{1}{48}=\frac{11}{48}.
```

<span style="color:#2471a3;">图注</span> **Figure 2.14**: The joint PMF represented as a two-dimensional table（图 2.14：以二维表格表示的联合分布列，本页图内具体取值在原文 OCR 中未完整给出）。

<span style="color:#7f8c8d;">[本页无独立插图，图 2.14 为上文所述「二维表格」示意；表中各单元格数值由正文箭头文中的公式核对，'11/48' 结果按 $p_{X,Y}(1,1)=\frac{1}{12}=\frac{4}{48}$、$p_{X,Y}(2,1)=\frac{6}{48}$、$p_{X,Y}(2,2)=\frac{1}{48}$ 求和还原。]</span>

---

## <span style="color:#c0392b;">条件分布列与边缘分布列（Conditional PMF and Marginal PMFs）</span>

条件分布列也可用来计算**边缘分布列**（marginal PMFs）。特别地，利用定义可得：

```math
p_X(x)=\sum_{y}p_{X,Y}(x,y),\qquad p_Y(y)=\sum_{x}p_{X,Y}(x,y).
```

<span style="color:#7f8c8d;">[OCR 残缺：原文此处两行公式字符错乱（仅余两个孤立的 “y”），无法逐字符辨认；上方为边缘分布列的标准求和公式，系按语义词义还原，未臆造具体内容。]</span>

该公式提供了计算边缘分布列的一种**分而治之**（divide-and-conquer）方法。它在本质上与第 1 章给出的**全概率定理**（total probability theorem）相同，只是换用了不同的记号来表述。下面的例子给出说明。

---

<span style="color:#2471a3;">**[Example 例题 2.15]**</span>

**计算机网络上的消息传输时间（transmitter over a computer network）**

考虑一台在计算机网络中发送消息的**发射机**（transmitter）。我们定义如下两个随机变量：

- $X$：给定消息的**传输时间**（travel time）；
- $Y$：给定消息的**长度**（length）。

我们知道具有给定长度的消息其传输时间的分布列，也知道消息长度的分布列。我们想要找到消息传输时间的（无条件的）分布列（the (unconditional) PMF of the travel time of a message）。

<span style="color:#7f8c8d;">[本页结尾处：例 2.15 的求解（所谓「无条件」分布列即用前一节的边缘求和公式求得 $p_X$）延续至下一页。]</span>

<!-- ===== PDF p112 ===== -->
## <span style="color:#c0392b;">2.6 条件（Conditioning）—— 例 2.15（续）</span>

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b">**Example 2.15（例 2.15，续）**</span>

（本页为例 2.15 的续页，讨论给定另一随机变量 $Y$ 时随机变量 $X$ 的条件计算。OCR 文本损坏严重，以下仅还原可辨识的叙述与公式，无法辨认的表述以灰色［OCR 残缺］标注，不臆造。）

---

…这里考虑的是 joint PMF（联合 PMF）$p_{X,Y}(x,y)$ 在 $Y=y$ 的切片下条件概率的运用。网络在传输时刻存在 congestion（拥塞）……<span style="color:#7f8c8d;">[OCR 残缺]</span> 具体而言，及 travel time（传输时间/旅行时间）……

——给定 $Y=y$ 时，$X$ 取 $y$ seconds 的概率为 $1/2$，取 $10^{-3}y$ seconds 的概率为 $1/3$，以及……<span style="color:#7f8c8d;">[OCR 残缺]</span> 我们使用 total probability formula（全概率公式）得到如下结果。

---

给出 $Y$ 的 marginal PMF（边缘 PMF）：

```math
p_{Y}(y)=
\begin{cases}
1/6, & \text{if } y=10^{-2},\\[2pt]
1/3, & \text{if } y=1,\\[2pt]
1/2, & \text{if } y=100.
\end{cases}
```

（核验：$\tfrac16+\tfrac13+\tfrac12 = \tfrac16+\tfrac26+\tfrac36=1$，概率归一正确。）

条件 PMF <span style="color:#7f8c8d;">[OCR 残缺]</span>

```math
p_{X\mid Y}(x\mid y)=
\begin{cases}
1/3, & \text{if } \ldots\\[2pt]
1/6, & \text{if } x=1,\\[2pt]
\ldots, & \text{if } x=10,\\[2pt]
1/2, & \text{if } x=100,
\end{cases}
```

（其中条件取值的组合方式及 $X=10^{-2}$、$X=10$ 的对应项因 OCR 残缺无法完全还原，见下页核对。）

---

由 total probability formula（全概率公式）逐值计算 $X$ 的 marginal PMF $p_X$：

```math
p_X(10^{-2})=\frac{1}{6}\cdot\frac{1}{2},
```

```math
p_X(10)=\frac{1}{6}\cdot\frac{1}{3},
```

```math
p_X(1)=\frac{1}{6}\cdot\frac{1}{2}+\frac{1}{3}\cdot\frac{1}{3}+\ldots,
```

```math
p_X(100)=\frac{1}{6}\cdot\frac{1}{6}+\ldots
```

<span style="color:#7f8c8d;">［OCR 残缺：本例中条件概率项的组合方式、中间因子的正确配对（哪一项来自哪个 $y$ 切片）以及各 $x$ 值的全部求和项未能可靠识别。上述公式中的数值均已按可见 OCR 逐字还原，未加臆造；建议比对原版 PDF 就该处推导做人工核对。］</span>

---

<span style="color:#7f8c8d;">[本页为中缝插图/公式密集页，OCR 极差，正文叙述缺失严重]</span>

<!-- ===== PDF p113 ===== -->
# <span style="color:#c0392b;">Sec. 2.6 Conditioning（条件化）</span>

## <span style="color:#c0392b;">页 103</span>

我们最后指出，可以定义涉及**两个以上随机变量**的**条件 PMF**，例如 $p_{X,\,Y\mid Z}(x,\,y)$ 或 $p_{X\mid Y,\,Z}(x,\,y)$。上述概念与方法可以很容易地推广。

---

<hr style="border:none;border-top:1px solid #2471a3;margin:12px 0;"/>

<span style="color:#2471a3;">**[要点总结]**</span> **关于条件 PMF 的一些事实（Summary of Facts About Conditional PMFs）**

设 $X$ 与 $Y$ 是与同一**随机试验**（same experiment）相关联的随机变量。

- **条件 PMF** 与普通 PMF 相似，但适用于**条件事件已知发生**的那一"世界/母体"（universe）。

- 给定事件 $A$（且 $P(A)>0$）时，$X$ 的**条件 PMF** 定义为
  $p_{X\mid A}(x) = P(X=x \mid A)$，
  并且满足 [下面的边际公式]。

- 若 $A_1, \dots, A_n$ 是构成**样本空间**（sample space）的一个分割的**互不相交事件**，且对所有 $i$ 有 $P(A_i)>0$，则
  $p_X(x) = \sum_{i=1}^{n} P(A_i)\, p_{X\mid A_i}(x)$ 。
  （这是**全概率定理**（total probability theorem）的特例。）进一步地，对任何满足 $P(B_i)>0$（对所有 $i$）的事件 $B$，我们有
  $p_{X\mid B}(x) = \sum_{i=1}^{n} P(A_i \mid B)\, p_{X\mid A_i\cap B}(x)$ 。

- 给定 $Y=y$ 时 $X$ 的**条件 PMF** 与**联合 PMF** 由下式联系：
  $p_{X,Y}(x,y) = p_Y(y)\, p_{X\mid Y}(x \mid y)$ 。

- $X$ 给定 $Y$ 的**条件 PMF** 可用来通过下式计算 $X$ 的**边际 PMF**：
  $p_X(x) = \sum_{y} p_Y(y)\, p_{X\mid Y}(x \mid y)$ 。

- 上述结论有涉及**两个以上随机变量**的自然推广。

---

<!-- ===== PDF p114 ===== -->
## <span style="color:#c0392b;">第 2 章 离散随机变量（Discrete Random Variables）· 标称页 104</span>

---

### <span style="color:#c0392b;">条件期望（Conditional Expectation）</span>

一种条件概率质量函数（conditional PMF，即 conditional probability mass function）可以被视作某个由条件事件（conditioning event）所确定的新宇宙（universe）上的普通概率质量函数。同理，条件期望（conditional expectation）与普通期望（expectation）含义相同，只是它指向这个新宇宙，且所有概率与概率质量函数（PMF）都被替换为其条件对应版本。

（条件方差（conditional variance）亦可以类似方式处理。）下面列出主要的定义及相关事实。

---

<span style="color:#2471a3">要点归纳</span>：关于条件期望的要点归纳（Summary of Facts About Conditional Expectations）

设 $X$ 与 $Y$ 为与同一试验相关的随机变量（random variables）。

- 对满足 $P(A) > 0$ 的事件 $A$，给定 $A$ 时 $X$ 的条件期望（conditional expectation）定义为：

```math
E[X \mid A] = \sum_{x} x\, p_{X \mid A}(x)
```

- 对于某个函数 $g(X)$，我们有：

```math
E[g(X) \mid A] = \sum_{x} g(x)\, p_{X \mid A}(x)
```

- 给定 $Y$ 的某个取值 $y$ 时，$X$ 的条件期望定义为：

```math
E[X \mid Y = y] = \sum_{x} x\, p_{X \mid Y}(x \mid y)
```

- 若 $A_1, \ldots, A_n$ 为互不相交的事件，对每个 $i$ 都有 $P(A_i) > 0$，且它们构成样本空间（sample space）的一个分割（partition），则：

```math
E[X] = \sum_{i=1}^{n} P(A_i)\, E[X \mid A_i]
```

- 此外，对任意满足对每个 $i$ 都有 $P(A_i \cap B) > 0$ 的事件 $B$，我们有：

```math
E[X \mid B] = \sum_{i=1}^{n} P(A_i \mid B)\, E[X \mid A_i \cap B]
```

- 我们有：

```math
E[X] = \sum_{y} p_Y(y)\, E[X \mid Y = y]
```

上述最后三个等式分别适用于不同情形，但本质上是等价的，并将被统称为全期望定理（total expectation theorem）……

> <span style="color:#1e8449;">**[note] 译者注:**</span> $E[X]=\sum_{i=1}^{n}P(A_i)\,E[X\mid A_i]$ 叫全期望定理(total expectation theorem)，它把第一章全概率定理里的"事件概率"原地升级成"数值期望"：把样本空间按互斥分割 $A_i$ 切块，再对每块的条件平均按块概率加权求和。请命名成模板「树状全期望」：把样本空间看成 $n$ 条树杈，每条杈上挂两块——权重 $P(A_i)$ 与叶子含量 $E[X\mid A_i]$，最后在树根汇成无条件期望。它与第一章贝叶斯公式一母同胞，区别只在累加的对象：贝叶斯累加的是"条件概率"，这里累加的是"条件期望"，度量对象从一个集合(事件)换成了一个函数($X$)。向前预告两点：第 4 章会把 $E[X\mid Y]$ 本身当作一个随机变量(条件期望的随机变量版)并推出 law of iterated expectation；而 LOTUS 则让你用 $X$ 的分布直接算 $E[g(X)]$，不必先去求 $g(X)$ 自己的分布。

<span style="color:#7f8c8d;">[跨页继续：此页末句截至「total expectation」，后接「theorem」及全期望定理正文应位于下一页]</span>

<!-- ===== PDF p115 ===== -->
# <span style="color:#c0392b;">Sec. 2.6 Conditioning（条件作用 / 条件概率）</span>

<页面续接前文 total expectation theorem（全期望定理）>

> <span style="color:#7f8c8d;">Bertsekas & Tsitsiklis, *Introduction to Probability, 2nd ed.* §2.6, p.105</span>

---

<span style="color:#2471a3;">**[theorem]**</span> 上文所述 **total expectation theorem（全期望定理）** 的三条等式都可由 **total probability theorem（全概率定理）** 推得，它们表达的核心事实是：**"无条件平均值可以通过对条件平均值求平均来得到"**——也就是 *"the unconditional average can be obtained by averaging the conditional averages"*。这些等式可用于一种 **divide-and-conquer（分而治之）** 的思路，通过条件 PMF 或期望来计算无条件期望 $\mathrm{E}[X]$。

为验证三条等式中的第一条，我们写出

```math
p_X(x) = \sum_{i=1}^{n} P(A_i)\, p_{X \mid A_i}(x),
```

两边同时乘以 $x$，并对所有 $x$ 求和：

```math
\mathrm{E}[X]
= \sum_x x\, p_X(x)
= \sum_{i=1}^{n} P(A_i)\, \mathrm{E}[X \mid A_i].
```

<span style="color:#2471a3;">**[proof]**</span> 其余两条等式同理可证（*the remaining two equalities are verified similarly*）。

---

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b;">**Example 2.16（例 2.16）—— 传输时延的平均值**</span>

一台位于 Boston（波士顿）的计算机通过数据网络发送消息，这些消息以概率 $0.5$ 发往 New York（纽约）、以概率 $0.3$ 发往 Chicago（芝加哥）、以概率 $0.2$ 发往 San Francisco（旧金山）。消息的 **transit time（传输时间）** $X$ 是随机的。若目的地是纽约，其均值（mean）为 $0.05$ 秒；若目的地是芝加哥，均值为 $0.1$ 秒；若目的地是旧金山，均值为 $0.3$ 秒。于是利用 **total expectation theorem（全期望定理）** 即可轻松算得 $\mathrm{E}[X]$：

```math
\mathrm{E}[X] = 0.5 \cdot 0.05 + 0.3 \cdot 0.1 + 0.2 \cdot 0.3 = 0.115 \ \text{秒}.
```

---

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b;">**Example 2.17（例 2.17）—— 几何分布的均值与方差（Mean and Variance of the Geometric）**</span>

<span style="color:#2471a3;">**[note]**</span> *Question（问题）：* 你反复编写一个软件程序，每次尝试都以概率 $p$ 使其正确运行，且各次尝试相互独立（independent of previous attempts）。求 $X$（直到程序首次正确运行所需的尝试次数）的均值与方差是多大？

我们识别出 $X$ 是一个 **geometric random variable（几何随机变量）**，其 PMF 为

```math
p_X(k) = (1-p)^{k-1} p, \qquad k = 1, 2, \ldots
```

<span style="color:#2471a3;">**[note]**</span> $X$ 的均值与方差由下式给出：

```math
\mathrm{E}[X] = \sum_{k=1}^{\infty} k (1-p)^{k-1} p,
```

```math
\mathrm{var}(X) = \sum_{k=1}^{\infty} \bigl(k - \mathrm{E}[X]\bigr)^2 (1-p)^{k-1} p.
```

<br/>

<此后为下一页内容——利用几何级数级数求和技巧分别计算上述无穷级数。>

<!-- ===== PDF p116 ===== -->
# <span style="color:#c0392b;">Discrete Random Variables（离散随机变量）</span>

<span style="color:#7f8c8d;">〔接上页：几何分布的期望与方差计算〕</span>

但是逐一计算这些无穷和稍显繁琐。作为一种替代方案，我们将应用<span style="color:#2471a3;">全期望定理（total expectation theorem）</span>，令 $A_1 = \{X = 1\} = \{\text{第一次尝试成功}\}$，$A_2 = \{X > 1\} = \{\text{第一次尝试失败}\}$，从而得到一个远为简单的计算。

如果第一次尝试成功，则有 $X = 1$，且

```math
E[X \mid X = 1] = 1.
```

如果第一次尝试失败（$X > 1$），我们浪费了一次尝试，并回到了初始状态。因此，剩余尝试次数的期望为 $E[X]$，于是

```math
E[X \mid X > 1] = 1 + E[X].
```

由此，

```math
E[X] = P(X = 1)\,E[X \mid X = 1] + P(X > 1)\,E[X \mid X > 1]
```

```math
= p + (1 - p)(1 + E[X]),
```

据此我们得到

```math
E[X] = \frac{1}{p}.
```

用类似的推理，我们还有

```math
E[X^2 \mid X = 1] = 1,
```

并且 $E[X^2 \mid X > 1] = E[(1 + X)^2]$，从而由此得到

```math
E[X^2] = \frac{1 + 2(1 - p)E[X]}{p},
```

再利用上面导出的公式 $E[X] = 1/p$，可得

```math
E[X^2] = \frac{2 - p}{p^2}.
```

我们得出结论

```math
\operatorname{var}(X) = E[X^2] - (E[X])^2 = \frac{2 - p}{p^2} - \frac{1}{p^2} = \frac{1 - p}{p^2}.
```

---

<span style="color:#2471a3;">**[example]**</span> <span style="color:#c0392b;">例题 2.18 两个信封悖论（The Two-Envelopes Paradox）</span> 这是一个被广泛讨论的谜题，其中涉及一个关于条件期望的微妙数学要点。有人递给你两个信封，并告诉你其中一个里装着的钱是另一个信封的 $m$ 倍，其中 $m$ 是满足 $m > 1$ 的整数。你打开其中一个信封，看到里面的金额。你现在可以选择保留这个金额，也可以切换信封并保留另一个信封里的金额。什么是最优策略？

<!-- ===== PDF p117 ===== -->
# <span style="color:#c0392b;">第 2 章 · 第 2.6 节 条件化（Conditioning）</span>

**Sec. 2.6** ｜ **页 107** ｜ **Conditioning（条件化）**

<span style="color:#2471a3;">**[例题：双信封悖论（The Two-Envelope Paradox）（续，跨页）]**</span>

---

下面是一条支持更换（switching）信封的推理思路。设 A 为你打开的信封，B 为你可能换到的信封；再设 x 与 y 分别为 A 与 B 中的金额（amounts）。于是，按这一论证的逻辑，要么 $y = x/m$，要么 $y = mx$，二者的概率各为 $1/2$，所以在给定 x 的条件下，y 的期望值（expected value）为

```math
E[Y \mid X = x]\;=\;\frac12\cdot\frac{x}{m}\;+\;\frac12\cdot mx\;=\;\frac{1+m^2}{2m}\,x\;>\;x
```

因为当 $m > 1$ 时，总有 $1+m^2 > 2m$。因此，你应当始终换到信封 B！

---

然而，既然无论 A 中的金额是多少你都应当更换，那么你不如一开始就打开 B；可一旦你打开 B，你又应当再次更换，如此循环不止……

支撑这一悖论式（paradoxical）推理的，是两个在某种程度上都有缺陷的假设（assumption）：

- (a) 你对信封中的金额没有任何先验知识（a priori knowledge），因此在给定 x 时，你对 y 所能知道的仅仅是它要么是 $x/m$、要么是 m 乘以 x，并且没有任何理由假定二者之一比另一个更可能。
- (b) 给定两个表示金额的随机变量（random variables）X 与 Y，若对 X 的所有可能取值 x 都有 $\mathbf{E}[Y \mid X = x] > x$，那么总是换到 Y 的策略（strategy）会带来更高的期望货币收益（expected monetary gain）。

让我们来仔细审视这两个假设。

---

假设 (a) 之所以有缺陷，是因为它依赖于一个未被完整指定的概率模型（probabilistic model）。事实上，在任何正确的模型中，所有事件——包括 X 与 Y 的可能取值——都必须具有定义良好（well-defined）的概率。一旦具备了关于 X 与 Y 的这种概率知识，X 的取值就可能揭示关于 Y 的大量信息。

例如，假设如下概率模型：某人按某种分布（distribution）从一个已知范围 $\left[\,\underline{z},\,z\,\right]$ 中选取一个整数美元金额 Z，将这一金额放入随机选定的一个信封，并在另一个信封中放入该金额的 m 倍。<span style="color:#7f8c8d;">[OCR 残缺：范围下界符号损坏，此处以 $\underline{z}$ 作复原，下界的具体写法因 OCR 无法辨认]</span>

然后你选择打开两个信封之一（概率相等），并查看其中封装的金额 X：

- 如果 X 结果大于范围上限（upper range limit）$z$，你就知道 X 是两个金额中较大的那一个，因此不应更换信封。
- 另一方面，对 X 的某些其他取值，例如范围下限（lower range limit）$\underline{z}$，你则应更换信封。

因此，在该模型中，是否更换信封的选择应当取决于 X 的取值。粗略地说，如果你对 X 取值的范围与似然（likelihood）有所了解，你便能判断 A 中的金额 X 相对较小还是相对较大，并据此决定更换或不更换信封。

---

从数学上看，在一个正确的概率模型中，我们必须拥有随机变量 X 与 Y（分别是信封 A 与 B 中的金额）的联合概率质量函数（joint PMF）。该联合 PMF 通过为随机变量 Z——即两个信封中金额的较小者——引入一个 PMF $p_Z$ 而给出。于是，对所有 z，有

```math
p_{X,Y}(mz,\, z)\;=\;p_{X,Y}(z,\, mz)\;=\;\tfrac12\,p_Z(z)\,,
```

并且

```math
p_{X,Y}(x,\, y)\;=\;0\,,
```

<span style="color:#7f8c8d;">[跨页：关于其余情形下联合 PMF 取零的说明及其推导延续至下一页]</span>

<!-- ===== PDF p118 ===== -->
# <span style="color:#c0392b;">离散随机变量 Discrete Random Variables</span>

<span style="color:#2471a3;">**续：信封悖论例（Conditional Expectation，条件期望）**</span>

对于每个不是形如 $(m^z\,,\,z)$ 或 $(z\,,\, m^z)$ 的 $(x, y)$，据此规定 $p_{X\mid Y}(x, y)$，并且在给定了 $X = x$ 的前提下，就可以用如下规则（rule）：

> **当且仅当** $\mathrm{E}[Y \mid X = x] > x$ **时才交换信封 switch。**

按照这一决策规则（decision rule），你可能交换也可能不交换信封，取决于 $X$ 的值，如前所述。

那么，在上述概率模型（probabilistic model）和决策规则下，是否应当对某些值 $x$ 交换、对另一些值 $x$ 不交换呢？通常是的，正如前面那个 $Z$ 在有界范围内取值的例子所示。

然而，这里有一个恶作剧般的例子（devilish example），由于一个微妙的数学怪癖（subtle mathematical quirk），你**总是会交换！**

---

掷一枚公平硬币（fair coin），直到出现正面为止。设 $N$ 为投掷次数。于是，一个信封中放入 $m^N$ 美元，另一个信封中放入 $m^{N-1}$ 美元。设 $X$ 为你打开的那个信封（信封 $A$）里的金额，$Y$ 为另一个信封（信封 $B$）里的金额。

现在，如果 $A$ 中包含 1 美元，显然 $B$ 中应该包含 $m$，所以你应该交换信封。另一方面，如果 $A$ 中包含 $m^n$ 美元，其中 $n > 0$，那么 $B$ 中要么包含 $m^{n-1}$ 要么包含 $m^{n+1}$ 美元。由于 $N$ 具有几何 PMF（geometric PMF，几何概率质量函数），我们有

```math
\frac{\mathrm{P}(Y = m^{n+1} \mid X = m^n)}{\mathrm{P}(Y = m^{n-1} \mid X = m^n)}
= \frac{\mathrm{P}(Y = m^{n+1},\, X = m^n)}{\mathrm{P}(Y = m^{n-1},\, X = m^n)}
= \frac{\mathrm{P}(N = n+1)}{\mathrm{P}(N = n)}
= \frac{1}{2}
```

因此

```math
\mathrm{P}(Y = m^{n+1} \mid X = m^n) = \frac{1}{3},
\qquad
\mathrm{P}(Y = m^{n-1} \mid X = m^n) = \frac{2}{3}
```

且有

```math
\mathrm{E}[\text{ 金额 } B \mid X = m^n] = \frac{1}{3} m^{n+1} + \frac{2}{3} m^{n-1}
= \frac{m^2 + 2}{3m}\, m^n
```

我们有：$(2 + m^2)/3m > 1$ 当且仅当 $m^2 - 3m + 2 > 0$，即 $(m-1)(m-2) > 0$。因此，如果 $m > 2$，则

```math
\mathrm{E}[\text{ 金额 }B \mid X = m^n] > m^n
```

即为了最大化期望货币收益（expected monetary gain），你应该**总是交换到 $B$！**

这个例子中发生的是：你之所以对所有值 $x$ 都交换，是因为

```math
\mathrm{E}[Y \mid X = x] > x
\qquad \text{对一切 }x \text{ 成立}
```

对全期望定理（total expectation theorem）的天真应用似乎会表明 $\mathrm{E}[Y] > \mathrm{E}[X]$。然而这不可能成立，因为 $X$ 与 $Y$ 具有相同的 PMF。相反，我们实际拥有的是

```math
\mathrm{E}[Y] = \mathrm{E}[X] = \infty
```

这与关系式 $\mathrm{E}[Y \mid X = x] > x$ 对一切 $x$ 成立并不必然矛盾。

结论是：**当且仅当** $\mathrm{E}[Y \mid X = x] > x$ **才交换**的这条决策规则，在 $\mathrm{E}[Y] = \mathrm{E}[X] = \infty$ 的情形下并不能改善期望货币收益，表面的悖论（paradox）就此化解。

> <span style="color:#1e8449;">**[note] 译者注:**</span> 悖论的裂纹不在"贪心交换"的逻辑推演，而在 $E[Y]=E[X]=\infty$ 这一行，它是第一性原理的一记重击：全期望定理"条件平均的加权和等于无条件平均"的直觉，只在所有相关期望有限时才站得住；一旦 $X,Y$ 的期望发散到无穷，"对一切 $x$ 都有 $E[Y\mid X=x]>x$"就不能再推出 $E[Y]>E[X]$。原因在于无穷情形下"平均"失去代表性，条件都开始各自为政。这正是你正在学的 100B 实分析"条件收敛对重排敏感"的一个概率投影：$\sum_k k(1-p)^{k-1}p$ 只有在绝对收敛时才能放心重排与加括号，而这里恰是它不绝对收敛的反例。它与早期"无穷对应"这类数论直觉的关键区别是：那讨论的是"能否比较"，而这讨论的是"在发散的分布上，期望这个工具本身失灵"。它和 St. Petersburg 悖论同源——重尾 / 期望无穷让"最大化期望"的人脑直觉脱钩。

---

<span style="color:#7f8c8d;">[OCR 残缺：页面底部页码/页眉信息无法辨认]</span>

<!-- ===== PDF p119 ===== -->
# <span style="color:#c0392b;">Sec. 2.7 Independence（独立性）</span>

<页面始自本章 2.7 节 "Independence（独立性）" 一节开头，印刷页 p.109>

> <span style="color:#7f8c8d;">Bertsekas & Tsitsiklis, *Introduction to Probability, 2nd ed.* §2.7, p.109</span>

---

我们下面讨论与随机变量相关的独立性概念（*concepts of independence related to random variables*）。这些概念与（参见 Chapter 1 第 1 章）诸事件之间的独立性概念相类似。它们的建立方法是：直接引入若干涉及各个随机变量可能取值的合适事件，并考虑这些事件的独立性（independence）。

---

## <span style="color:#c0392b;">随机变量与事件的独立性（Independence of a Random Variable from an Event）</span>

一个随机变量与一个事件的独立性，类似于两个事件之间的独立性。其核心思想是：**知道条件事件是否发生，不会为随机变量的取值提供任何新信息**（knowing the occurrence of the conditioning event provides no new information on the value of the random variable）。更形式化地说，我们称随机变量 $X$ 独立于事件 $A$（*the random variable $X$ is independent of the event $A$*），若对所有 $x$ 都有

```math
P(X = x,\ A) = P(X = x)\, P(A) = p_X(x)\, P(A),
```

这等同于要求：对任意 $x$ 的取值，两个事件 $\{X = x\}$ 与 $A$ 相互独立（independent）。由条件 PMF（conditional PMF）的定义，我们有

```math
P(X = x,\ A) = p_{X \mid A}(x)\, P(A),
```

因此，只要 $P(A) > 0$，独立性就等价于条件：对所有 $x$ 有

```math
p_{X \mid A}(x) = p_X(x).
```

---

<span style="color:#2471a3;">**[example]**</span> <span style="color:#2471a3;">**Example 2.19（例 2.19）**</span>

考虑一枚公平硬币的两次独立投掷（*two independent tosses of a fair coin*）。设 $X$ 为正面出现的次数，设 $A$ 为"出现正面的次数为偶数"这一事件。$X$ 的（无条件，unconditional）PMF 为

```math
p_X(x) =
\begin{cases}
1/4, & \text{if } x = 0,\\
1/2, & \text{if } x = 1,\\
1/4, & \text{if } x = 2,
\end{cases}
```

并且 $P(A) = 1/2$。条件 PMF 由定义 $p_{X \mid A}(x) = P(X = x\ \text{and}\ A)/P(A)$ 得到：

```math
p_{X \mid A}(x) =
\begin{cases}
1/2, & \text{if } x = 0,\\
0, &\text{if } x = 1,\\
1/2, & \text{if } x = 2.
\end{cases}
```

显然 $X$ 与 $A$ 并不独立，因为 PMF $p_X$ 与 $p_{X \mid A}$ 不同。为给出一个独立于 $A$ 的随机变量的例子，可考虑如下随机变量：若第一次投掷为正面，则该变量取值为 $0$；若第一次投掷为反面，则该变量取值为 $1$。这一结论凭直觉清晰可见，也可通过独立性的定义加以验证。

<!-- ===== PDF p120 ===== -->
<span style="color:#2471a3;">**Discrete Random Variables（离散随机变量）**</span> 　Chap. 2

---

### <span style="color:#c0392b;">随机变量的独立性（Independence of Random Variables）</span>

两个随机变量（random variables）的**独立性**（independence）概念，与“一个随机变量独立于某个事件”相类似。我们说两个随机变量 $X$ 与 $Y$ 是**独立的**（independent），如果

对于所有 $x,\,y$，有

```math
p_{X,Y}(x,y) = p_X(x)\, p_Y(y).
```

这等同于要求：对每一个 $x$ 和 $y$，事件 $\{X=x\}$ 与 $\{Y=y\}$ 是独立的。最后，公式

```math
p_{X,Y}(x,y) = p_{X\mid Y}(x\mid y)\, p_Y(y)
```

表明独立性等价于条件

```math
p_{X\mid Y}(x\mid y) = p_X(x),
```

即对于所有满足 $p_Y(y) > 0$ 的 $y$ 以及所有的 $x$ 都成立。

直观上，独立性（independence）意味着 $Y$ 的取值不提供关于 $X$ 取值的任何信息（provides no information on the value of $X$）。

---

### <span style="color:#c0392b;">条件独立性（Conditional Independence）</span>

在给定一个具有 $P(A) > 0$ 的事件 $A$ 的条件下，两个随机变量也存在类似的条件独立性（conditional independence）概念。条件事件 $A$ 定义了一个新的全集（new universe），所有概率（或 PMF）都必须换成其条件对应物（conditional counterparts）。例如，给定一个正概率事件 $A$，若

```math
P(X=x,\, Y=y \mid A) = P(X=x \mid A)\, P(Y=y \mid A),
```

对所有 $x$ 和 $y$ 成立，则称 $X$ 与 $Y$ 在 $A$ 给定下**条件独立**（conditionally independent）；或用本节的记号写作

```math
p_{X,Y\mid A}(x,y)=p_{X\mid A}(x)\,p_{Y\mid A}(y)
```

对于所有 $x$ 和 $y$，成立。

再一次地，这等价于

```math
p_{X\mid Y,A}(x\mid y)=p_{X\mid A}(x)
```

对于所有满足 $p_{Y\mid A}(y) > 0$ 的 $x$ 和 $y$，成立。

如同事件的情形（第 1.5 节）一样，条件独立性（conditional independence）不一定蕴含无条件独立性（unconditional independence），反之亦然。这一点由图 2.15（Fig. 2.15）中的例子加以说明。

---

### <span style="color:#c0392b;">独立随机变量的乘积期望（Expectation of Product of Independent Random Variables）</span>

如果 $X$ 与 $Y$ 是独立随机变量（independent random variables），则

```math
E[XY] = E[X]\, E[Y],
```

如下面的计算所示：

```math
E[XY] = \sum_x \sum_y xy\, p_{X,Y}(x, y)
```

```math
= \sum_x \sum_y xy\, p_X(x)\, p_Y(y) \qquad \text{（by independence，利用独立性）}
```

```math
= E[X]\, E[Y].
```

<!-- ===== PDF p121 ===== -->
# <span style="color:#c0392b;">第 2 章 离散随机变量（续）</span>

<span style="color:#2471a3;">**图 2.15**</span>

对于图中所示的一维边缘概率质量函数 join P M F **joint PMF（联合概率质量函数）**，随机变量 $X$ 与 $Y$ **不独立（not independent）**。例如，我们有

$P(X=1,\ Y=1) = 1/2 \neq p_X(1)\,p_Y(1) = 1/4$

的情形，说明二者不独立。

另一方面，在事件 $A=\{X \le 2,\ Y \ge 3\}$（图中**灰色阴影部分 shaded set（阴影集合）**）的条件下，可以看作随机变量 $X$ 与 $Y$ **条件独立（conditionally independent）**。

特别地，对两个值 $y = 3$ 与 $y = 4$ 均有

$p_{X \mid A}(x) = 1/3,\qquad x = 1, 2$

即给定事件 $A$ 后，$X$ 与 $Y$ 的条件分布相互独立。

---

<span style="color:#2471a3;">**性质 / 命题（条件独立与无条件独立的关系）**</span>

条件独立（conditional independence）**不一定蕴含（may not imply）**无条件独立（unconditional independence），反之亦然。

需要注意的是：若随机变量 $X$ 与 $Y$ **独立（independent）**，则对于任意函数 $g$ 与 $h$ 有

```math
E[g(X)\,h(Y)] = E[g(X)]\,E[h(Y)].
```

事实上，这一关系直观上显然成立（intuitively clear）：因为联合 PMF 可分解为各分量 PMF 之积，从而期望可拆成乘积。更一般地，一旦我们证明了两随机变量可交换性（interchangeability）的讨论，对一般函数 $g(X)$ 与 $h(Y)$ 同样成立。其完整证明留给读者作为练习（verification is left as an exercise）。

---

<span style="color:#2471a3;">**例题（相互独立随机变量之和的方差）**</span>

设 $X$ 与 $Y$ 相互独立，我们利用中心化技巧推导：

$\operatorname{var}(X + Y) = \operatorname{var}(X) + \operatorname{var}(Y).$

先引入**零均值（zero-mean）**变量：当随机变量被平移（shifted）一个常数时，方差保持不变，因此可设

$\tilde X = X - E[X], \qquad \tilde Y = Y - E[Y],$

其中 $\tilde X$ 与 $\tilde Y$ 仍相互独立。由于 $\tilde X$、$\tilde Y$ 均值为 0，$E[\tilde X+\tilde Y]=0$，故方差等于 $E[(\tilde X+\tilde Y)^2]$。于是

```math
\operatorname{var}(X+Y) = E[(X+Y)^2] - \bigl(E[X+Y]\bigr)^2 = E[(\tilde X + \tilde Y)^2] = E[\tilde X^2 + 2\tilde X \tilde Y + \tilde Y^2].
```

由于 $\tilde X$、$\tilde Y$ 相互独立且均为零均值，交叉项期望为零：

```math
E[\tilde X \tilde Y] = E[\tilde X]\,E[\tilde Y] = 0.
```

因此

```math
\operatorname{var}(X+Y) = E[\tilde X^2] + E[\tilde Y^2] = \operatorname{var}(X) + \operatorname{var}(Y).
```

即相互独立随机变量之和的方差等于各分量方差之和。

<!-- ===== PDF p122 ===== -->
# <span style="color:#c0392b;">第 2 章 离散随机变量（续）</span>

<span style="color:#2471a3;">**方差可加性的证明收尾（续上页）**</span>

我们已在上面使用了性质 $E[\tilde X \tilde Y] = 0$，其理由如下。随机变量 $\tilde X = X - E[X]$ 与 $\tilde Y = Y - E[Y]$ **相互独立（independent）**（因为它们是相互独立的随机变量 $X$ 与 $Y$ 的函数），并且它们又是**零均值（zero-mean）**的，于是我们得到

```math
E[\tilde X \tilde Y] = E[\tilde X]\,E[\tilde Y] = 0.
```

总之，两个相互独立随机变量的**和的方差（variance of the sum）**等于它们各自方差之和。一个有趣的对比值得注意：两个随机变量之和的**均值（mean）**总是等于它们均值之和，即使这两个随机变量**不独立（not independent）**也是如此。

> <span style="color:#1e8449;">**[note] 译者注:**</span> $var(X+Y)=var(X)+var(Y)$ 的证明全靠一个漂亮动作——「零均值中心化」：令 $\tilde X=X-E[X]$，它把期望归零而方差不变(平移不改散布)，于是交叉项 $E[\tilde X\tilde Y]$ 变成天然为零的量(因 $\tilde X,\tilde Y$ 独立又零均值，期望之积为 0)。请把「零均值中心化」存成模板：想看清一个量的"波动"，先扣掉期望只看偏离量，很多交叉效应立刻消失。务必盯紧它和均值的关键分歧：均值线性性永不需要独立性，而方差可加性**严格需要 $X_i$ 相互独立**——因为唯一的交叉修正项协方差 $cov$ 只有在独立时才是 0。对应统计直觉"方差分解"：一批独立误差的总方差是各单误差方差之和，所以把 $n$ 个独立测量取平均能把方差压到单次的 $1/n$。到第 6 章你会看到，正是这一条支撑着中心极限定理与弱大数定律的成型。

---

### 关于独立随机变量的若干事实总结 <span style="color:#7f8c8d;">（Summary of Facts About Independent Random Variables）</span>

设 $A$ 是一个事件，且 $P(A) > 0$，并设 $X$ 与 $Y$ 是与同一实验相关的随机变量。

- $X$ 独立于事件 $A$，当且仅当
  ```math
  p_{X \mid A}(x) = p_X(x), \qquad \text{对所有 } x,
  ```
  也就是说，若对任意 $x$，事件 $\{X = x\}$ 与 $A$ 均相互独立。

- $X$ 与 $Y$ 相互独立，如果对所有 pairs（有序对）$(x, y)$，事件 $\{X = x\}$ 与 $\{Y = y\}$ 均相互独立，或等价地
  ```math
  p_{X,Y}(x, y) = p_X(x)\,p_Y(y), \qquad \text{对所有 } x, y。
  ```

- 若 $X$ 与 $Y$ 是相互独立的随机变量，则
  ```math
  E[XY] = E[X]\,E[Y].
  ```
  更进一步，对任意函数 $g$ 与 $h$，随机变量 $g(X)$ 与 $h(Y)$ 相互独立，并且我们有
  ```math
  E\bigl[g(X)\,h(Y)\bigr] = E\bigl[g(X)\bigr]\,E\bigl[h(Y)\bigr].
  ```

- 若 $X$ 与 $Y$ 相互独立，则
  ```math
  \operatorname{var}(X + Y) = \operatorname{var}(X) + \operatorname{var}(Y).
  ```

---

### <span style="color:#c0392b">多个随机变量的独立性（Independence of Several Random Variables）</span>

前面的讨论可以自然地推广到多于两个随机变量的情形。例如，三个随机变量 $X$、$Y$ 与 $Z$ 被称为……

<!-- ===== PDF p123 ===== -->
第 2.7 节、第 113 页（Sec. 2.7, p. 113）

# <span style="color:#c0392b;">独立性（Independence）</span>

若 $X, Y, Z$ 相互独立（independent），则对任意 $x, y, z$ 成立

```math
p_{X,Y,Z}(x,y,z) = p_X(x)\,p_Y(y)\,p_Z(z).
```

如果 $X, Y$ 和 $Z$ 是独立随机变量，那么形如 $f(X)$、$g(Y)$ 和 $h(Z)$ 的任何三个随机变量（any three random variables）也是独立的。类似地，形如 $g(X,Y)$ 和 $h(Z)$ 的任何两个随机变量也是独立的。另一方面，形如 $g(X,Y)$ 和 $h(Y,Z)$ 的两个随机变量通常**并非**独立（independent），因为它们都受到 $Y$ 的影响。如果把独立性理解为互不干预的（子）试验（noninteracting (sub)experiments），上述诸如此类的性质在直观上是清晰的。它们可以形式化地加以验证，但这有时很繁琐。幸运的是，直观与数学上正确的结果之间存在普遍的一致。这基本上证明了我们对独立性的定义充分反映了其预期的含义。

---

# <span style="color:#c0392b;">独立随机变量之和的方差（Variance of the Sum of Independent Random Variables）</span>

独立随机变量之和在多种情境下特别重要。例如，它们出现在统计应用中当我们要"平均"若干独立的测量值（independent measurements），以最小化测量误差的影响时。它们也出现在处理多个独立随机性来源的累积效应时。我们在后续的例子中给出一些说明，并将在后面的章节中再次回到这一主题。

在下面的例子中，我们将用到如下关键性质。如果 $X_1, X_2, \dots, X_n$ 是独立随机变量，那么

```math
\mathrm{var}(X_1 + X_2 + \cdots + X_n) = \mathrm{var}(X_1) + \mathrm{var}(X_2) + \cdots + \mathrm{var}(X_n).
```

这可以通过反复使用对两个独立随机变量 $X$ 和 $Y$ 成立的公式 $\mathrm{var}(X+Y) = \mathrm{var}(X) + \mathrm{var}(Y)$ 来加以验证。

---

> <span style="color:#2471a3;">**[例题]**</span> <span style="color:#c0392b;">**例 2.20 二项分布与泊松分布的方差（Variance of the Binomial and the Poisson）。**</span>

我们考虑 $n$ 次独立的抛硬币试验，每次抛掷出现正面的概率为 $p$。对每个 $i$，我们令 $X_i$ 为伯努利随机变量（Bernoulli random variable）：若第 $i$ 次抛掷出现正面则取 $1$，否则取 $0$。于是 $X = X_1 + X_2 + \cdots + X_n$ 是一个二项随机变量（binomial random variable）。其均值为 $E[X] = np$，如例 2.10 中所推导的那样。由抛硬币试验的独立性，随机变量 $X_1, \dots, X_n$ 相互独立，且

```math
\mathrm{var}(X) = \sum_{i=1}^{n} \mathrm{var}(X_i) = np(1-p).
```

正如第 2.2 节所讨论的，参数为 $\lambda$ 的泊松随机变量 $Y$（Poisson random variable）可视为当 $n \to \infty$、$p \to 0$ 而 $np = \lambda$ 时二项分布的"极限"。因此，对二项分布的均值与方差取极限，我们非形式化地得到泊松分布的均值与方差：$E[Y] = \mathrm{var}(Y) = \lambda$。我们确实 \\

<!-- ===== PDF p124 ===== -->
# <span style="color:#c0392b;">离散随机变量（Discrete Random Variables）</span>

## <span style="color:#c0392b;">第 2 章（Chap. 2）</span>

---

- **第 124 页（page 124）** — 上接例 2.7，验证泊松随机变量 $Y$ 的均值与方差公式 $E[Y] = \mathrm{var}(Y) = \lambda$；本例源于泊松分布（Poisson distribution）。

我们在例 2.7（Example 2.7）中验证了泊松分布的均值 $E[Y] = \lambda$。为验证方差公式 $\mathrm{var}(Y) = \lambda$，我们写出

```math
\sum_{m=0}^{\infty} m\,(m{-}1)\,p_Y(m) \;=\; \lambda\big(E[Y]+1\big) \;=\; \lambda(\lambda+1),
```

由此得到

```math
\mathrm{var}(Y) = \lambda(\lambda+1) - \lambda^{2} = \lambda .
```

---

> <span style="color:#1e8449;">**[note] 译者注:**</span> $E[Y]=var(Y)=\lambda$ 对泊松分布是它的"身份指纹"，且绝非巧合，而是出身使然：泊松就是二项分布的极限，当 $n\to\infty,\ p\to0,\ np=\lambda$ 固定时，$E[X]=np=\lambda$、$var[X]=np(1-p)\to\lambda$，均值和方差一起被钉在同一个 $\lambda$ 上。你已会用 $(1-\lambda/n)^n\to e^{-\lambda}$ 推泊松的 PMF，现在只消把均值与方差也罩进同一套极限。第一性原理：均值=方差=λ 意味着泊松刻画的是"低概率×大时空窗"的稀有事件计数，其波动 $\sqrt{\lambda}$ 随均值同步增长，与方差固定的分布(如伯努利/均匀)气质截然不同；这也是"均方差相等"能作为"它是泊松"快速判据的原因。与实分析/组合里的 Poisson(二项) 近似一脉相承：常见结论是"稀有事件遵循泊松律"。预告：到第 6 章泊松会被升级成计数过程，均方差相等正是其稀疏、无记忆假设的概率签名。

随机变量加权和（weighted sum of random variables）的均值与方差的公式，构成了许多统计方法的基础；这些方法通过平均大量独立样本（independent samples）来估计一个随机变量的均值。典型的情形在下面的例题中说明。

---

<span style="color:#2471a3;">**█ 例题 2.21　样本均值（Sample Mean）的均值与方差**</span>

我们希望估计一位总统的支持率，记其为 $B$。为此，我们从选民总体（voter population）中随机抽取 $n$ 人，并令 $X_i$ 为对第 $i$ 个人的回答进行编码的随机变量（random variable）：

```math
X_i = \begin{cases} 1, & \text{若第 } i \text{ 个人认可 } B \text{ 的表现（approves } B\text{'s performance）},\\ 0, & \text{若第 } i \text{ 个人不认可 } B \text{ 的表现（disapproves } B\text{'s performance）}. \end{cases}
```

我们将 $X_1, X_2, \ldots, X_n$ 建模为相互独立的伯努利随机变量（independent Bernoulli random variables），具有共同的均值 $p$ 与方差 $p(1-p)$。自然，我们把 $p$ 视为 $B$ 的真实支持率（true approval rating）。我们对这些回答取“平均”，并计算样本均值（sample mean）$S_n$，定义为

```math
S_n = \frac{X_1 + X_2 + \cdots + X_n}{n}.
```

因此，随机变量 $S_n$ 就是我们这 $n$ 人样本中 $B$ 的支持率。

利用 $S_n$ 作为 $X_i$ 的函数所具有的线性性（linearity），我们得到

```math
E[S_n] = \frac{1}{n}\sum_{i=1}^{n} E[X_i] = \frac{1}{n}\sum_{i=1}^{n} p = p,
```

并且利用 $X_1, \ldots, X_n$ 的独立性（independence），得到

```math
\mathrm{var}(S_n) = \frac{1}{n^2}\sum_{i=1}^{n} \mathrm{var}(X_i) = \frac{p(1-p)}{n}.
```

<!-- ===== PDF p125 ===== -->
### <span style="color:#c0392b;">Sec. 2.8（第 125 页，接上页 Example 2.21 讨论）</span>

样本均值 $S_n$ 可被看作批准率 $p$ 的一个「好」估计（*good estimate*）。这是因为它具有正确的期望值，即批准率 $p$，而且它的精度——由方差反映——会随样本容量（*sample size*）增大而提高。注意，即便随机变量 $X_i$ 并非伯努利（*Bernoulli*）分布，只要 $X_i$ 相互独立、具有公共均值 $E[X]$ 与公共方差 $\text{var}(X)$，同样的计算仍给出

```math
\text{var}(S_n) = \frac{\text{var}(X)}{n}
```

因此，再次地，随着样本容量增大，样本均值便成为真实均值 $E[X]$ 的一个好估计（就方差而言）。我们将在第 5 章结合大数定理（*laws of large numbers*）重新审视样本均值的这些性质，并作远为详细的讨论。

---

<span style="color:#2471a3;">**【例题 2.22｜用模拟估算概率（Estimating Probabilities by Simulation）】**</span>

在许多实际情形中，对某个感兴趣事件的概率进行解析计算（*analytical calculation*）是非常困难的。然而，如果我们有一台物理或计算机模型（*model*），能够按照真实概率生成给定实验的结果，我们就可以用模拟（*simulation*）来高精度地计算任何给定事件 $A$ 的概率。具体来说，我们用模型独立地生成 $n$ 个结果，记录落入感兴趣事件 $A$ 的结果个数 $m$，并用 $m/n$ 来近似 $P(A)$。例如，为了计算一枚硬币正面朝上的概率 $p = P(\text{Heads})$，我们抛掷硬币 $n$ 次，并用比值（记录到的正面次数）/ $n$ 来近似 $p$。

为考察这一过程的精度，考虑相互独立的伯努利随机变量 $X_1, X_2, \dots, X_n$，每个都具有如下的 PMF（概率质量函数）：

```math
p_{X_i}(k) =
\begin{cases}
P(A), & \text{若 } k = 1,\\[2mm]
1 - P(A), & \text{若 } k = 0.
\end{cases}
```

在模拟语境中， $X_i$ 对应第 $i$ 个结果，当第 $i$ 个结果属于事件 $A$ 时取值为 $1$。随机变量

```math
X = \frac{X_1 + X_2 + \cdots + X_n}{n}
```

的值即为模拟所提供的对 $P(A)$ 的估计。根据 Example 2.21， $X$ 具有均值 $P(A)$ 和方差 $P(A)(1-P(A))/n$，因此对于大的 $n$，它能提供 $P(A)$ 的精确估计。

> <span style="color:#1e8449;">**[note] 译者注:**</span> 例 2.22 用样本均值 $X=(X_1+\cdots+X_n)/n$ 代替 $P(A)$：$n$ 个独立 0/1 变量相加正好是二项，其样本均值的期望恰为 $P(A)$、方差为 $P(A)(1-P(A))/n$——也就是说估计以 $\mathrm{O}(1/\sqrt n)$ 的标准差随 $n$ 收敛，这是"随机模拟/蒙特卡洛"最朴素又可靠的理由：只要拥有能按真实概率生成结果的模型，用大样本频率逼近解析概率就能让误差受控，无需手工去算联合分布。它与 6.006 的随机化算法思路同构：随机化判定/算法正确性的概率分析，靠的往往也是"大量独立试验的样本均值集中于期望"。务请注意它与精确计算的差别：模拟给出的是"估计 + 误差界"，而非精确值，真正把它钉死的是第 5 章的大数定律(以及后续的中心极限定理)，它们把"样本均值 − 总体均值"的差距写成依概率收敛/依分布收敛的语言。

---

### <span style="color:#c0392b;">2.8 总结与讨论（SUMMARY AND DISCUSSION）</span>

随机变量（*random variables*）为处理这样一类概率模型——其中结果决定了我们关心的若干个数值——提供了自然的工具。在本章中，我们聚焦于离散随机变量（*discrete random variables*），并建立了一个概念框架及若干相关工具。

具体来说，我们引入了如 PMF、均值（*mean*）与方差（*variance*）等概念，它们在不同程度上刻画了概率性质的细节……

<!-- ===== PDF p126 ===== -->
# <span style="color:#c0392b;">离散随机变量（Discrete Random Variables）</span>

## <span style="color:#c0392b;">第 2 章（Chap. 2）</span>

---

- **第 126 页（page 126）** — 特殊随机变量（special random variables）结论汇总（Summary of Results）。

我们展示了如何利用一个随机变量 $X$ 的概率质量函数（PMF，probability mass function）来计算相关随机变量 $Y = g(X)$ 的均值与方差，而无需计算 $Y$ 的概率质量函数。在 $g$ 是线性函数（linear function）$Y = aX + b$ 的特殊情形下，$X$ 与 $Y$ 的均值和方差由下式相关联：

```math
E[Y] = aE[X] + b,\qquad \mathrm{var}(Y) = a^{2}\,\mathrm{var}(X).
```

我们还讨论了几种特殊的随机变量，并推导出它们的概率质量函数、均值与方差，如下面表格所汇总。

---

## <span style="color:#c0392b;">特殊随机变量结论汇总（Summary of Results for Special Random Variables）</span>

<span style="color:#2471a3;">**█ 离散均匀分布（Discrete Uniform）于 $[a, b]$：**</span>

随机变量 $X$ 以等概率取值 $k = a, a+1, \ldots, b$。

```math
p_X(k) = \begin{cases} \dfrac{1}{b-a+1}, & \text{若 } k = a, a+1, \ldots, b,\\[6pt] 0, & \text{其他情形（otherwise）}, \end{cases}
```

```math
E[X] = \frac{a+b}{2},\qquad \mathrm{var}(X) = \frac{(b-a)(b-a+2)}{12}.
```

---

<span style="color:#2471a3;">**█ 参数为 $p$ 的伯努利分布（Bernoulli with Parameter $p$）：**</span>（描述单次试验（a single trial）中的成功或失败。）

```math
p_X(k) = \begin{cases} p, & \text{若 } k = 1,\\ 1-p, & \text{若 } k = 0, \end{cases}
```

```math
E[X] = p,\qquad \mathrm{var}(X) = p(1-p).
```

---

<span style="color:#2471a3;">**█ 参数为 $p$ 与 $n$ 的二项分布（Binomial with Parameters $p$ and $n$）：**</span>（描述 $n$ 次独立伯努利试验（independent Bernoulli trials）中成功的次数。）

```math
p_X(k) = \binom{n}{k}p^{\,k}(1-p)^{\,n-k},\qquad k = 0, 1, \ldots, n,
```

```math
E[X] = np,\qquad \mathrm{var}(X) = np(1-p).
```

---

<span style="color:#2471a3;">**█ 参数为 $p$ 的几何分布（Geometric with Parameter $p$）：**</span>（描述在一列独立伯努利试验中，直到首次成功（the first success）为止所需的试验次数。）

```math
p_X(k) = (1-p)^{\,k-1}\,p,\qquad k = 1, 2, \ldots,
```

```math
E[X] = \frac{1}{p},\qquad \mathrm{var}(X) = \frac{1-p}{p^{2}}.
```

---

<span style="color:#2471a3;">**█ 参数为 $\lambda$ 的泊松分布（Poisson with Parameter $\lambda$）：**</span>（用于近似二项分布 PMF，条件为 $n$ 很大、$p$ 很小且 $\lambda = np$。）

```math
p_X(k) = \frac{e^{-\lambda}\lambda^{k}}{k!}, \qquad k = 0, 1, 2, \ldots,
```

```math
E[X] = \lambda, \qquad \mathrm{var}(X) = \lambda .
```

---

<!-- ===== PDF p127 ===== -->
## <span style="color:#c0392b;">Joint PMFs 与 Conditional PMFs（联合/条件概率质量函数）</span>

我们还考虑了多个随机变量，并引入了 joint PMFs（联合 PMF）、conditional PMFs（条件 PMF）以及与之相关的期望值。Conditional PMFs（条件 PMF）常常是概率模型（probabilistic models）的出发点，可以借助**顺序法**（sequential approach）或**分治法**（divide-and-conquer approach）用于计算其他感兴趣的量，例如 marginal PMFs（边际 PMF）、joint PMFs（联合 PMF）和期望。特别地，给定条件 PMF

```math
p_{X\mid Y}(x \mid y),
```

可进行如下计算：

- **(a) 联合 PMF 可以由下式计算：**
```math
p_{X,Y}(x, y) = p_Y(y)\, p_{X\mid Y}(x \mid y).
```
这可以推广到三个或更多随机变量的情形，例如
```math
p_{X,Y,Z}(x, y, z) = p_Z(z)\, p_{Y\mid Z}(y \mid z)\, p_{X\mid Y,Z}(x \mid y, z),
```
这与第 1 章讨论过的基于 multiplication rule（乘法规则）的 sequential tree-based calculation method（顺序树式计算法）相类似。

- **(b) 边际 PMF 可以由下式计算：**
```math
p_X(x) = \sum_y p_Y(y)\, p_{X\mid Y}(x \mid y),
```
它推广了我们第 1 章讨论过的 divide-and-conquer calculation method（分治计算法）。

- **(c) 上述 (b) 中的分治计算法可以进一步推广，用于借助 total expectation theorem（全期望定理）计算期望值：**
```math
E[X] = \sum_y p_Y(y)\, E[X \mid Y = y].
```

---

我们引入了随机变量独立（independence of random variables）的概念，这与事件的独立（independence of events）概念相类似。在其余主题中，我们重点关注了由若干独立随机变量相加所得的随机变量
```math
X_1, \dots, X_n,
```
即
```math
X = X_1 + \dots + X_n.
```

---

<!-- ===== PDF p128 ===== -->
# <span style="color:#c0392b;">离散随机变量（Discrete Random Variables）</span>

## <span style="color:#c0392b;">第 2 章（Chap. 2）</span>

---

- **第 128 页（page 128）** — 第 2 章章末小结段：和的均值（mean）等于均值之和、和的方差（variance）等于方差之和；均值公式无需独立性（independence），方差公式则需；并预告方法与概念将自然延拓到下一章的连续随机变量（continuous random variables）。

我们论证了，和的均值与方差分别等于均值之和与方差之和：

```math
E[X] = E[X_1] + \cdots + E[X_n],
```

```math
\mathrm{var}(X) = \mathrm{var}(X_1) + \cdots + \mathrm{var}(X_n).
```

均值公式并不要求各 $X_i$ 相互独立（independent），但方差公式需要独立性。

本章的概念与方法能恰当地延拓到一般的随机变量（general random variables，参见下一章），并且是我们这门学科的基础。

---

<!-- ===== PDF p129 ===== -->
# <span style="color:#c0392b;">Problems（习题）</span>

## <span style="color:#c0392b;">SECTION 2.2. Probability Mass Functions（概率质量函数）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 1.</span> MIT 足球队在一个周末安排了两场比赛。第一场不输的概率为 $0.4$，第二场不输的概率为 $0.7$，且与第一场的结果独立。若某场比赛没有输，则该队赢或平的机会均等，并与另一场比赛的结果无关。MIT 队赢一场得 $2$ 分，平一场得 $1$ 分，输一场得 $0$ 分。求该队在这个周末所得分数的 PMF。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 2.</span> 你去参加一个有 $500$ 位客人的聚会。恰好有一位其他客人与你同一天生日的概率是多少？请给出精确计算结果，并用 Poisson PMF 给出近似计算。（为简单起见，排除 2 月 29 日的生日。）

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 3.</span> Fischer 与 Spassky 下棋比赛，谁先赢一局谁就取得整场胜利。若连续 $10$ 局皆是和局，则整场判为和局。每一局 Fischer 获胜的概率为 $0.4$，Spassky 获胜的概率为 $0.3$，和局的概率为 $0.3$，各局之间相互独立。

(a) Fischer 赢得整场比赛的概率是多少？
(b) 整场比赛时长（总局数）的 PMF 是什么？

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 4.</span> 一家互联网服务商（ISP）用 $50$ 台调制解调器（modem）为 $1000$ 位客户提供服务。据估计，在任意给定时刻，每位客户需要建立连接的概率为 $0.01$，且与其他客户独立。

(a) 该给定时刻正在使用的调制解调器数量的 PMF 是什么？
(b) 把「需要连接的客户数」的 PMF 改用 Poisson PMF 近似，重做 (a)。
(c) 需要连接的客户数多于调制解调器数的概率是多少？请给出精确公式，以及基于 (b) 中 Poisson 近似的近似公式。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 5.</span> 一个分组通信系统（packet communication system）由一个缓存（buffer）和一条通信线路组成：缓存存放来自信源的分组，线路则从缓存取出分组并发送给接收端。系统按时隙对（time-slot pair）运作。在第一个时隙里，系统存入信源按参数为 $\lambda$ 的 Poisson PMF 生成的一批分组；但可存放的分组数最多为给定整数 $b$，到达已满缓存的分组则被丢弃。在第二个时隙里，系统发送已存放的全部分组或 $c$ 个分组（取两者中较小者）。其中 $c$ 是给定整数，满足 $0 < c < b$。

<!-- ===== PDF p130 ===== -->
## <span style="color:#c0392b;">Discrete Random Variables（离散随机变量）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 5.</span> <span style="color:#7f8c8d;">[本题题设见上一页，此处仅收录本页可见的 (a)–(b) 两问]</span>

(a) 假设第一个时隙开始时缓存为空，求第一个时隙结束时、以及第二个时隙结束时缓存中分组数的 PMF。

(b) 第一个时隙内有分组被丢弃的概率是多少？

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 6.</span> Celtics 与 Lakers 将进行 $n$ 场季后赛，$n$ 为奇数。Celtics 在任何一场中获胜的概率为 $p$，各场之间相互独立。

(a) 求使 $n = 5$ 对 Celtics 比 $n = 3$ 更有利的 $p$ 的取值。

(b) 推广 (a)：对任意 $k > 0$，求使 $n = 2k + 1$ 对 Celtics 比 $n = 2k - 1$ 更有利的 $p$ 的取值。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 7.</span> 你刚租下一栋大房子，中介给了你 5 把钥匙，对应房子的 5 扇门各一把。不幸的是所有钥匙外形完全相同，因此要打开前门只能随机地逐个试。

(a) 在下列两种不同假设下，求打开门所需试开次数的 PMF：(1) 每次试开失败后给对应钥匙做上标记，从而不再试它；(2) 每次试开都等可能地任选一把钥匙。

(b) 若中介为 5 扇门各多给了一把重复的钥匙，重做 (a)。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 8.</span> *二项 PMF 的递推计算（Recursive computation of the binomial PMF）。* 设 $X$ 是参数为 $n$ 与 $p$ 的二项（binomial）随机变量。证明它的 PMF 可以从下式出发计算

```math
p_X(0) = (1 - p)^n,
```

然后使用递推公式（recursive formula）

```math
p_X(k+1) = \frac{p}{1-p} \cdot \frac{n-k}{k+1} \cdot p_X(k), \qquad k = 0, 1, \ldots, n-1.
```

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 9.</span> *二项 PMF 的形状（Form of the binomial PMF）。* 考虑参数为 $n$ 与 $p$ 的二项随机变量 $X$。设 $k^{*}$ 为不超过 $(n+1)p$ 的最大整数。证明 PMF $p_X(k)$ 在 $k$ 从 $0$ 到 $k^{*}$ 的范围内随 $k$ 单调非降，而在 $k \ge k^{*}$ 时随 $k$ 单调下降。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 10.</span> *Poisson PMF 的形状（Form of the Poisson PMF）。* 设 $X$ 是参数为 $\lambda$ 的 Poisson 随机变量。证明 PMF $p_X(k)$ 随 $k$ 增大而单调上升，直至 $k$ 到达不超过 $\lambda$ 的最大整数；此后随 $k$ 单调下降。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 11.</span> *火柴盒问题（the matchbox problem）——由 Banach 的吸烟习惯引发。* 一位吸烟的数学家在右口袋和左口袋里各放一盒火柴。每次想点烟时，他都以概率 $p = 1/2$ 从任一口袋取出一盒火柴，与先前的选择独立。两盒火柴最初各有 $n$ 根。求他伸手去取火柴、却发现对应的盒子已经空了的那一刻，另一盒中剩余火柴数的 PMF。若取左口袋与取右口袋的概率分别为 $p$ 与 $1 - p$，又该如何推广？

<!-- ===== PDF p131 ===== -->
## <span style="color:#c0392b;">Problems（习题）</span>

<span style="color:#c0392b;">**Problem 11.**</span> *（解答，续）*

**解.** 设 $X$ 为发现某一盒已空时另一盒中剩余的根数。对 $k = 0, 1, \ldots, n$，记 $L_k$（相应地 $R_k$）为「首次发现的空盒在左（相应地右）口袋、而此时右（相应地左）口袋中火柴数为 $k$」的事件。$X$ 的 PMF 为

```math
p_X(k) = \binom{2n-k}{n}\left(\frac{1}{2}\right)^{2n-k}, \qquad k = 0, 1, \ldots, n.
```

把「取左口袋」与「取右口袋」分别看作 $2n-k$ 次试验中的「成功」与「失败」，则 $P(L_k)$ 就是「前 $2n-k$ 次试验中恰有 $n$ 次成功、且第 $2n-k+1$ 次试验为成功」的概率，即

```math
P(L_k) = \binom{2n-k}{n}\left(\frac{1}{2}\right)^{2n-k+1}, \qquad k = 0, 1, \ldots, n.
```

由对称性 $P(L_k) = P(R_k)$，于是

```math
p_X(k) = P(L_k) + P(R_k) = 2 \cdot \binom{2n-k}{n}\left(\frac{1}{2}\right)^{2n-k+1}
= \binom{2n-k}{n}\left(\frac{1}{2}\right)^{2n-k}, \qquad k = 0, 1, \ldots, n.
```

在更一般的情形下，取左、右口袋的概率分别为 $p$ 与 $1 - p$。用类似的推理可得

```math
P(L_k) = \binom{2n-k}{n} p^{n+1}(1-p)^{n-k}, \qquad k = 0, 1, \ldots, n,
```

以及

```math
P(R_k) = \binom{2n-k}{n} p^{n-k}(1-p)^{n+1}, \qquad k = 0, 1, \ldots, n,
```

于是得到

```math
p_X(k) = P(L_k) + P(R_k)
= \binom{2n-k}{n}\Bigl(p^{n+1}(1-p)^{n-k} + p^{n-k}(1-p)^{n+1}\Bigr), \qquad k = 0, 1, \ldots, n.
```

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">**Problem 12.**</span> *Poisson 近似性质（Poisson approximation property）的论证。* 考虑参数为 $n$ 与 $p$ 的二项随机变量的 PMF。证明：当 $n \to \infty$、$p \to 0$ 而 $np$ 固定为给定值 $\lambda$ 时，该 PMF 渐近地趋于参数为 $\lambda$ 的 Poisson 随机变量的 PMF。

**解.** 利用关系 $\lambda = np$，把二项 PMF 写成

```math
p_n(k) = \frac{n!}{(n-k)!\,k!}\, p^k (1-p)^{n-k}
= \frac{n(n-1)\cdots(n-k+1)}{n^k} \cdot \frac{\lambda^k}{k!} \cdot \left(1 - \frac{\lambda}{n}\right)^{n-k}.
```

<!-- ===== PDF p132 ===== -->
<span style="color:#c0392b;">**Problem 12.**</span> *（解答，续）*

**解.** …… 固定 $k$，令 $n \to \infty$。对 $j = 1, \ldots, k$，有

```math
\frac{n - k + j}{n} \to 1, \qquad \left(1 - \frac{\lambda}{n}\right)^{n-k+j} \to e^{-\lambda}.
```

因此，对每个固定的 $k$，当 $n \to \infty$ 时得到

```math
p_n(k) \to e^{-\lambda}\cdot\frac{\lambda^{k}}{k!},
```

（<span style="color:#7f8c8d;">[OCR 缺式，按教材重建]</span>）

## <span style="color:#c0392b;">SECTION 2.3. Functions of Random Variables（随机变量的函数）</span>

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">**Problem 13.**</span> 一个家庭有 5 个亲生孩子，另外收养了 2 个女孩。每个亲生孩子在男、女之间的概率相等，且与其他孩子独立。求 7 个孩子中女孩数的 PMF。

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">**Problem 14.**</span> 设 $X$ 是从 0 到 9 取值的随机变量，各值概率均为 $1/10$。

(a) 求随机变量 $Y = X \bmod 3$ 的 PMF。

(b) 求随机变量 $Y = 5 \bmod (X + 1)$ 的 PMF。

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">**Problem 15.**</span> 设 $K$ 是取区间 $[-n, n]$ 内各个整数值的随机变量，各值概率均为 $1/(2n+1)$。求随机变量 $Y = a|K|$ 的 PMF，其中 $a$ 为正数。 <span style="color:#7f8c8d;">[OCR 残缺]</span>

## <span style="color:#c0392b;">SECTION 2.4. Expectation, Mean, and Variance（期望、均值与方差）</span>

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">**Problem 16.**</span> 设 $X$ 是 PMF 为下式的随机变量

```math
p_X(x) = \begin{cases} x^2/a, & \text{if } x = -3, -2, -1, 0, 1, 2, 3, \\ 0, & \text{otherwise.} \end{cases}
```

(a) 求 $a$ 与 $E[X]$。

(b) 随机变量 $Z = (X - E[X])^2$ 的 PMF 是什么？

(c) 利用 (b) 的结果求 $X$ 的方差。

(d) 利用公式 $\operatorname{var}(X) = \sum_x (x - E[X])^2\, p_X(x)$ 求 $X$ 的方差。

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">**Problem 17.**</span> 某城市的气温被建模为均值与标准差都等于 10 摄氏度（Celsius）的随机变量。若某天的气温落在均值的一个标准差范围之内，就称这一天为「正常日」。如果把气温改用华氏度（Fahrenheit）表示，正常日的气温范围是多少？

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">**Problem 18.**</span> 设 $a$ 与 $b$ 为正整数且 $a \leq b$，$X$ 是等概率地取区间 $[2^a, 2^b]$ 内各个 2 的幂作为值的随机变量。求 $X$ 的期望值与方差。

<!-- ===== PDF p133 ===== -->
## <span style="color:#c0392b;">Problems（习题）</span>

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">**Problem 19.**</span> 一个奖品被随机放进 10 个编号 1 到 10 的盒子之一。你通过提出是/否问题来寻找奖品。对下列每种策略，求「直到你确定奖品所在位置为止所提问题数」的期望。

(a) 逐一枚举（enumeration）策略：所提问题形如「它在第 $k$ 个盒子里吗？」。

(b) 折半（bisection）策略：用形如「它在编号不超过 $k$ 的盒子里吗？」的问题，尽量每次排除掉剩余盒子的一半。

**解.** 我们将通过计算「直到找到奖品为止所提问题数」的期望，来求各策略的期望收益（expected gain）。

(a) 在这一策略下，用 $i$ 个问题（$i = 1, \ldots, 10$）定位到奖品的概率为 $1/10$。因此问题数的期望为

```math
\frac{1}{10}\sum_{i=1}^{10} i \;=\; \frac{1}{10} \cdot 55 \;=\; 5.5.
```

(b) 可以核验：在 10 个可能的盒号中，有 4 个恰好需要 4 个问题，另外 6 个只需 3 个问题。因此该策略下问题数的期望为

```math
\frac{4}{10}\cdot 4 \;+\; \frac{6}{10}\cdot 3 \;=\; 3.4.
```

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">**Problem 20.**</span> 作为一项广告活动，一家巧克力工厂在部分巧克力棒中放入金券（golden ticket），并承诺：持金券可参观巧克力工厂，且终生免费吃巧克力。若找到金券的概率为 $p$，求为找到一张金券而需要吃掉的巧克力棒数目的均值与方差。

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">**Problem 21.**</span> *圣彼得堡悖论（St. Petersburg paradox）。* 你独立地抛一枚均匀硬币，数到第一次出现反面为止的抛掷次数。若该次数为 $n$，你得到 $2^n$ 美元。你所得金额的期望是多少？你愿意付多少钱来玩这个游戏？

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">**Problem 22.**</span> 同时抛两枚硬币，直到其中一枚正面朝上、另一枚反面朝上为止。第一枚硬币正面朝上的概率为 $p$，第二枚为 $q$。假设所有抛掷相互独立。

(a) 求抛掷次数的 PMF、期望值与方差。

(b) 第一枚硬币最后一次抛掷结果为正面朝上的概率是多少？

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">**Problem 23.**</span>

(a) 反复独立地抛一枚均匀硬币，直到出现连续两个正面或连续两个反面为止。求抛掷次数的 PMF、期望值与方差。

(b) 现在假设一直抛硬币，直到出现「紧接在一个正面之后的反面」为止。求抛掷次数的 PMF 与期望值。

<!-- ===== PDF p134 ===== -->
## <span style="color:#c0392b;">2.5 Joint PMFs of Multiple Random Variables（多个随机变量的联合 PMF）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 24.</span> 一位股市交易者买入 100 股股票 A 与 200 股股票 B。设 $X$ 与 $Y$ 分别为 A 与 B 在某段时间内的价格变化量，并假设 $X$ 与 $Y$ 的联合 PMF 在满足下式的整点 $(x, y)$ 上均匀分布，

```math
-2 \le x \le 4, \qquad -1 \le y - x \le 1.
```

(a) 求 $X$ 与 $Y$ 的边际 PMF 与均值。
(b) 求这位交易者利润的均值。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 25.</span> 一个 $n$ 名学生的班级参加一场含 $m$ 道题的测验。设学生 $i$ 提交了前 $m_i$ 道题的答案。

(a) 评分者随机抽取一份答案，记为 $(I, J)$，其中 $I$ 是学生学号（取值 $1, \dots, n$），$J$ 是题号（取值 $1, \dots, m$）。假设所有答案被抽到的可能性相同。求 $I$ 与 $J$ 的联合 PMF 与边际 PMF。
(b) 假设第 $j$ 题由学生 $i$ 提交的答案正确的概率为 $p_{ij}$。每份答案正确得 $a$ 分、否则得 $b$ 分。求学生 $i$ 得分的期望值。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 26.</span> 多个随机变量最小值的 PMF。某天你的高尔夫成绩以概率 0.1 取 101 到 110 之间的每个值，各天之间相互独立。为提高成绩，你决定在不同的三天各打一场，并把这三天的成绩 $X_1$、$X_2$、$X_3$ 中的最小值 $X$ 作为自己的成绩。

(a) 计算 $X$ 的 PMF。
(b) 由于打了三天，你的期望成绩改善了多少？

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 27. ...</span> 多项分布（The multinomial distribution）。一颗有 $r$ 个面、编号 $1, \dots, r$ 的骰子被投掷固定的 $n$ 次。任一次投掷出现第 $i$ 面的概率记为 $p_i$，并假设各次投掷的结果相互独立。设 $X_i$ 为第 $i$ 面出现的次数。

(a) 求联合 PMF $p_{X_1, \dots, X_r}(k_1, \dots, k_r)$。
(b) 求 $X_i$ 的期望值与方差。
(c) 对 $i \ne j$ 求 $E[X_i X_j]$。

<span style="color:#c0392b;">Solution.</span> (a) 对于满足「第 $i$ 面出现 $k_i$ 次（$i = 1, \dots, r$）」的一列投掷结果，其概率为 $p_1^{k_1} \cdots p_r^{k_r}$。每一个这样的结果都把 $n$ 次投掷的集合划分成 $r$ 个子集，其中第 $i$ 个子集的大小为 $k_i$（该子集就是第 $i$ 面出现的那批投掷 <span style="color:#7f8c8d;">[OCR 残缺]</span>

<!-- ===== PDF p135 ===== -->
## <span style="color:#c0392b;">Solution (continued)（解答，续）</span>

）。这类划分的个数就是多项系数（multinomial coefficient，cf. 第 1.6 节）

```math
\binom{n}{k_1, \ldots, k_r} = \frac{n!}{k_1! \cdots k_r!}.
```

因此，当 $k_1 + \cdots + k_r = n$ 时

```math
P_{X_1, \ldots, X_r}(k_1, \ldots, k_r) = \frac{n!}{k_1! \cdots k_r!}\, p_1^{k_1} \cdots p_r^{k_r},
```

否则 $P_{X_1, \ldots, X_r}(k_1, \ldots, k_r) = 0$。

**(b)** 随机变量 $X_1$ 是参数为 $n$ 与 $p_1$ 的二项随机变量。因此 $E[X_1] = n p_1$，且 $\operatorname{var}(X_1) = n p_1 (1 - p_1)$。

**(c)** 设 $i \neq j$，令 $Y_{i,k}$（或 $Y_{j,k}$）为「第 $k$ 次投掷出现第 $i$ 面（相应地第 $j$ 面）时取 $1$、否则取 $0$」的伯努利（Bernoulli）随机变量。注意 $Y_{i,k} Y_{j,k} = 0$，且当 $l \neq k$ 时 $Y_{i,k}$ 与 $Y_{j,l}$ 独立，故 $E[Y_{i,k} Y_{j,l}] = p_i p_j$。因此

```math
E[X_i X_j] = E\left[ (Y_{i,1} + \cdots + Y_{i,n})(Y_{j,1} + \cdots + Y_{j,n}) \right]
= n(n-1)E[Y_{i,1} Y_{j,2}]
= n(n-1) p_i p_j .
```

## <span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 28.</span> *问答问题（The quiz problem）。*

考虑一场问答竞赛：参赛者拿到一份 $n$ 道题的清单，可以按自己选定的任意顺序作答。第 $i$ 题被答对的概率为 $p_i$，答对后参赛者获得奖励 $v_i$。一旦出现第一个答错，竞赛即终止，参赛者保留此前已获得的奖励。问题在于选择题目顺序，使所得总奖励的期望最大。证明：按 $p_i v_i / (1 - p_i)$ 非增的顺序作答是最优的。

**解.** 我们使用所谓交换论证（interchange argument），它在排序（sequencing）问题中常常很有用。设在一个最优排序表 $L$ 中，$i$ 与 $j$ 分别是第 $k$ 个与第 $(k+1)$ 个问题。考虑把 $L$ 中问题 $i$ 与 $j$ 的次序互换后得到的表 $L'$。我们计算 $L$ 与 $L'$ 的奖励期望，并注意到由于 $L$ 是最优排序，故有

```math
E[\text{reward of } L] \geq E[\text{reward of } L'].
```

定义问题 $i$ 的权重（weight）为

```math
w(i) = \frac{p_i v_i}{1 - p_i}.
```

<!-- ===== PDF p136 ===== -->
# <span style="color:#c0392b;">Discrete Random Variables（离散随机变量）— Chapter 2 (Problems／习题)</span>

## <span style="color:#c0392b;">Solution（解答，前述期望奖励问题的收尾）</span>

我们将证明：凡按权重非增顺序排列题目所得的排列，都使期望奖励最大。

若 $L = (i_1, \ldots, i_n)$ 是题目的一种排列，记 $L^{(k)}$ 为把 $L$ 中第 $k$ 与第 $k+1$ 个问题互换后得到的排列。先计算 $L$ 与 $L^{(k)}$ 的期望奖励之差。我们有

```math
E[\text{reward of }L] = p_{i_1}v_{i_1} + p_{i_1}p_{i_2}v_{i_2} + \cdots + p_{i_1}\cdots p_{i_{k-1}}v_{i_{k-1}}
+ p_{i_1}\cdots p_{i_{k-1}}p_{i_k}v_{i_k} + p_{i_1}\cdots p_{i_{k-1}}p_{i_k}p_{i_{k+1}}v_{i_{k+1}}
+ p_{i_1}\cdots p_{i_{k+2}}v_{i_{k+2}} + \cdots + p_{i_1}\cdots p_{i_n}v_{i_n},
```

以及

```math
E[\text{reward of }L^{(k)}] = p_{i_1}v_{i_1} + p_{i_1}p_{i_2}v_{i_2} + \cdots + p_{i_1}\cdots p_{i_{k-1}}v_{i_{k-1}}
+ p_{i_1}\cdots p_{i_{k-1}}p_{i_{k+1}}v_{i_{k+1}} + p_{i_1}\cdots p_{i_{k-1}}p_{i_{k+1}}p_{i_k}v_{i_k}
+ p_{i_1}\cdots p_{i_{k+2}}v_{i_{k+2}} + \cdots + p_{i_1}\cdots p_{i_n}v_{i_n}.
```

因此，

```math
\begin{aligned}
E[\text{reward of }L^{(k)}] - E[\text{reward of }L]
&= p_{i_1}\cdots p_{i_{k-1}}\bigl(p_{i_{k+1}}v_{i_{k+1}} + p_{i_{k+1}}p_{i_k}v_{i_k} - p_{i_k}v_{i_k} - p_{i_k}p_{i_{k+1}}v_{i_{k+1}}\bigr)\\
&= p_{i_1}\cdots p_{i_{k-1}}\,(1 - p_{i_k})(1 - p_{i_{k+1}})\bigl(w_{i_{k+1}} - w_{i_k}\bigr).
\end{aligned}
```

现在回到我们的问题。考虑题目的任意排列 $L$。若对某个 $k$ 有 $w_{i_k} < w_{i_{k+1}}$，则由上式可知排列 $L^{(k)}$ 的期望奖励大于 $L$ 的期望奖励。因此，题目的最优排列必须按权重非增的顺序排列。

最后我们证明：任意两个这样的排列都有相同的期望奖励。设 $L$ 是这样的排列，且对某个 $k$ 有 $w_{i_k} = w_{i_{k+1}}$。我们知道互换 $i_k$ 与 $i_{k+1}$ 不改变期望奖励。因此，任何按权重非增顺序排列的排列 $L'$ 的期望奖励都等于 $L$ 的期望奖励，因为 $L'$ 可以通过反复互换相邻的等权重问题由 $L$ 得到。

## <span style="color:#c0392b;">Problem 29.* — 容斥公式（The inclusion–exclusion formula）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">**Problem 29.***</span> 容斥公式。设 $A_1, A_2, \ldots, A_n$ 为事件。

令 $S_1 = \{i_1 \mid 1 \le i_1 \le n\}$，$S_2 = \{\{i_1, i_2\} \mid 1 \le i_1 < i_2 \le n\}$，更一般地，令 $S_m$ 为所有满足 $1 \le i_1 < i_2 < \ldots < i_m \le n$ 的下标 $m$ 元组 $(i_1, \ldots, i_m)$ 的集合。证明

<span style="color:#7f8c8d;">[OCR 残缺：此处应为容斥公式 (inclusion–exclusion formula)]</span>

**提示：** 设 $X_i$ 是「$A_i$ 发生取 $1$、否则取 $0$」的二值（binary）随机变量。把所关心的事件与随机变量 $(1 - X_1)(1 - X_2)\cdots(1 - X_n)$ 联系起来。

## <span style="color:#c0392b;">Solution（解答）</span>

我们把事件 $B = \cup_{k=1}^n A_k$ 用随机变量 $X_1, \ldots, X_n$ 表示出来。补事件 $B^c$ 发生当且仅当 $X_1, \ldots, X_n$ 全部为 $0$，而这当且仅当随机变量 $Y = (1 - X_1)(1 - X_2)\cdots(1 - X_n)$ 等于 $1$。

<!-- ===== PDF p137 ===== -->
##

注意 $Y$ 只能取值于集合 $\{0, 1\}$，故 $P(B) = P(Y = 1) = E[Y]$。因此

```math
P(B) = 1 - E\Big[ (1 - X_1)(1 - X_2)\cdots(1 - X_n) \Big]
= E[X_1 + \cdots + X_n] - E\!\Big[\sum_{(i_1, i_2) \in S_2} X_{i_1} X_{i_2} \Big]
+ \cdots + (-1)^{r-1} E[X_1\cdots X_n].
```

我们注意到

```math
E[X_i] = P(A_i),
```

```math
E[X_{i_1} X_{i_2}] = P\big(A_{i_1} \cap A_{i_2}\big),
```

```math
E[X_{i_1} X_{i_2} X_{i_3}] = P\big(A_{i_1} \cap A_{i_2} \cap A_{i_3}\big),
```

```math
E[X_1 X_2 \cdots X_n] = P\Big(\bigcap_{k=1}^{n} A_k\Big),
```

依此类推，由此即得所需公式。

##

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 30.</span> *Alvin 的通讯录里有 $n$ 条朋友记录，但由于一处软件故障，地址与姓名以完全随机的方式错配。Alvin 给每位朋友写一张节日卡片，并按（已被软件弄坏的）地址寄出。至少有一位朋友收到正确卡片的概率是多少？**提示：** 使用容斥公式。

<span style="color:#c0392b;">Solution.</span> 设 $A_k$ 为「第 $k$ 张卡片被寄到正确地址」的事件。对任意的 $k$、$j$、$i$，有

```math
P(A_k) = \frac{1}{n} = \frac{(n-1)!}{n!},
```

```math
P(A_k \cap A_j) = P(A_k)\,P(A_j \mid A_k) = \frac{1}{n}\cdot\frac{1}{n-1} = \frac{(n-2)!}{n!},
```

```math
P(A_k \cap A_j \cap A_i) = \frac{1}{n}\cdot\frac{1}{n-1}\cdot\frac{1}{n-2} = \frac{(n-3)!}{n!},
```

依此类推，并且

应用容斥公式（inclusion–exclusion formula），

```math
P\!\Big(\bigcup_{k=1}^{n} A_k\Big) = \sum_{i \in S_1} P(A_i) \;-\; \sum_{(i_1, i_2) \in S_2} P\big(A_{i_1} \cap A_{i_2}\big) + \cdots
```

就得到所求的概率

```math
P\!\Big(\bigcup_{k=1}^{n} A_k\Big)
= \binom{n}{1}\frac{(n-1)!}{n!} \;-\; \binom{n}{2}\frac{(n-2)!}{n!}
\;+\; \binom{n}{3}\frac{(n-3)!}{n!} \;-\; \cdots \;+\; (-1)^{n-1}\frac{1}{n!}
```

```math
= 1 - \frac{1}{2!} + \frac{1}{3!} - \cdots + (-1)^{n-1}\frac{1}{n!}.
```

当 $n$ 很大时，该概率可以用 $1 - e^{-1}$ 近似。

<!-- ===== PDF p138 ===== -->
## <span style="color:#c0392b;">SECTION 2.6. Conditioning（条件化）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 31.</span> 考虑独立地投掷一颗 6 面骰子四次。设 $X$ 为出现 1 点的次数，$Y$ 为出现 2 点的次数。$X$ 与 $Y$ 的联合 PMF 是什么？

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 32.</span> D. Bernoulli 的夫妻同存问题（problem of joint lives）。考虑在某一时刻共同生活的 $m$ 对夫妻、共 $2m$ 人。假设在之后的某个时刻，每个人活着的概率为 $p$，且与其他人相互独立。到那个时刻，设 $A$ 为活着的人数，$S$ 为夫妻双方都活着的夫妻对数。对任意存活人数 $a$，求 $E[S \mid A = a]$。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 33. \*</span> 反复独立地抛掷一枚正面概率为 $p$ 的硬币，直到出现连续两次正面或连续两次反面为止。求抛掷次数的期望值。

**解.** 这里的一种做法是先算出 $X$（游戏结束时的抛掷次数）的 PMF，再用它计算 $E[X]$。但在硬币不均匀时，这条路会很繁重，因此我们改为使用全期望定理（total expectation theorem）以及对样本空间作合适的划分来论证。设 $H_k$（或 $T_k$）为「第 $k$ 次抛掷出现正面（相应地反面）」的事件，并令 $p$（相应地 $q$）为 $H_k$（相应地 $T_k$）的概率。由于 $H_1$ 与 $T_1$ 构成样本空间的一个划分，且 $P(H_1) = p$、$P(T_1) = q$，我们有

```math
E[X] = pE[X \mid H_1] + qE[X \mid T_1].
```

再次使用全期望定理，可得

```math
E[X \mid H_1] = pE[X \mid H_1 \cap H_2] + qE[X \mid H_1 \cap T_2] = 2p + q(1 + E[X \mid T_1]),
```

其中我们用到了 $E[X \mid H_1 \cap H_2] = 2$（因为接连两次正面后游戏结束），以及

```math
E[X \mid H_1 \cap T_2] = 1 + E[X \mid T_1]
```

（因为若游戏尚未结束，则决定还需抛多少次直到结束时，只有最后一次抛掷是相关的）。同理可得

```math
E[X \mid T_1] = 2q + p(1 + E[X \mid H_1]).
```

把上述两个关系式合并、整理各项，并利用 $p + q = 1$，经过一些计算得到

```math
E[X \mid T_1] = \frac{2 + p^2}{1 - pq},
```

同理可得

```math
E[X \mid H_1] = \frac{2 + q^2}{1 - pq}.
```

<!-- ===== PDF p139 ===== -->
## <span style="color:#c0392b;">Problems（习题）</span>

从而，

```math
E[X] = p \cdot \frac{2+q^{2}}{1-pq} + q \cdot \frac{2+p^{2}}{1-pq},
```

最后利用 $p+q=1$，

```math
E[X] = \frac{2+pq}{1-pq}.
```

若硬币是均匀的（$p=q=1/2$），则得到 $E[X]=3$。还可以验证
对 $p$ 的所有取值都有 $2 \le E[X] \le 3$。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 34.</span>* 一只蜘蛛与一只苍蝇沿一条直线移动。每一秒，苍蝇以相等的概率 $p$ 向右或向左移动一个单位步长，并以概率 $1-2p$ 停在原地。蜘蛛总是朝着苍蝇的方向移动一个单位步长。初始时蜘蛛与苍蝇相距 $D$ 个单位，$D$ 是取正整数值、具有给定 PMF 的随机变量。若蜘蛛落到苍蝇身上，过程即结束。求这一过程所需时间的期望值。

**解.** 设 $T$ 为蜘蛛落到苍蝇身上的时刻。我们定义

$A_d$：初始时刻蜘蛛与苍蝇相距 $d$ 个单位的事件。
$B_d$：一秒之后蜘蛛与苍蝇相距 $d$ 个单位的事件。

我们的做法是：先对（条件版本的）全期望定理应用一次，算出 $E[T \mid A_d]$，再用所得结果算出 $E[T \mid A_{2}]$，并同样依次算出所有相关 $d$ 值对应的 $E[T \mid A_d]$。然后对（无条件版本的）全期望定理应用一次，算出 $E[T]$。

我们有

$P(B_d \mid A_d) = p$, $\;$ $P(B_{d-1} \mid A_d) = 1 - 2p$, $\;$ $P(B_{d-2} \mid A_d) = p$,

其中 $d > 1$。

这是因为：若蜘蛛与苍蝇相距 $d > 1$，则一秒之后它们的距离将为 $d$（若苍蝇远离蜘蛛）、$d-1$（若苍蝇不动）或 $d-2$（若苍蝇朝蜘蛛移动）。当蜘蛛与苍蝇起初相距一个单位时，我们还有

$P(B_1 \mid A_1) = 2p$, $\;$ $P(B_0 \mid A_1) = 1 - 2p$.

利用全期望定理，得到

```math
E[T \mid A_d] = P(B_d \mid A_d)E[T \mid A_d \cap B_d] + P(B_{d-1} \mid A_d)E[T \mid A_d \cap B_{d-1}] + P(B_{d-2} \mid A_d)E[T \mid A_d \cap B_{d-2}],
```

其中 $d > 1$，

而

```math
E[T \mid A_1] = P(B_1 \mid A_1)E[T \mid A_1 \cap B_1] + P(B_0 \mid A_1)E[T \mid A_1 \cap B_0],
```

其中 $d = 1$。

从题给数据可以看出

$P(B_1 \mid A_1) = 2p$,

$P(B_0 \mid A_1) = 1 - 2p$,

<!-- ===== PDF p140 ===== -->
## <span style="color:#c0392b;">Solution（解答，续 · Problem 34）</span>

我们有

$E[T \mid A_1 \cap B_1] = 1 + E[T \mid A_1]$, $\;$ $E[T \mid A_1 \cap B_0] = 1$,

于是把 $d = 1$ 的情形代入公式，得到

```math
E[T \mid A_1] = 2p\,(1 + E[T \mid A_1]) + (1 - 2p),
```

或

```math
E[T \mid A_1] = \frac{1}{1 - 2p}.
```

把 $d = 2$ 代入该公式，得到

我们有

$E[T \mid A_2 \cap B_0] = 1$,

$E[T \mid A_2 \cap B_1] = 1 + E[T \mid A_1]$,

$E[T \mid A_2 \cap B_2] = 1 + E[T \mid A_2]$,

把这些关系代入 $E[T \mid A_2]$ 的表达式，得到

```math
E[T \mid A_2] = p\,(1 + E[T \mid A_2]) + (1 - 2p)\,(1 + E[T \mid A_1]) + p
```

```math
\qquad = p\,(1 + E[T \mid A_2]) + (1 - 2p)\left(1 + \frac{1}{1 - 2p}\right) + p.
```

该方程经过一些计算可得

```math
E[T \mid A_2] = \frac{2}{1 - p}.
```

加以推广，对 $d \geq 2$ 我们得到

```math
(1 - p)\,E[T \mid A_d] = (1 - 2p)\,E[T \mid A_{d-1}] + p\,E[T \mid A_{d-2}] + 1.
```

因此，只要把前面得到的 $E[T \mid A_1]$ 与 $E[T \mid A_2]$ 取作初始
条件，就可以对任意初始距离 $d$ 递推生成 $E[T \mid A_d]$。

最后，$T$ 的期望值可以利用
初始距离 $D$ 的给定 PMF 与全期望定理求出：

```math
E[T] = \sum_d p_D(d)\,E[T \mid A_d].
```

## <span style="color:#c0392b;">Problem 35（习题）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 35.</span>* 验证期望值法则（expected value rule）

```math
E[g(X, Y)] = \sum_x \sum_y g(x, y)\,p_{X,Y}(x, y),
```

这里用到的是「单个随机变量的函数」的期望值法则。然后，用它在
线性函数这一特殊情形下验证公式

```math
E[aX + bY] = aE[X] + bE[Y].
```

<!-- ===== PDF p141 ===== -->
## <span style="color:#c0392b;">Problem 35 Solution（续）</span>

……其中 $a$ 与 $b$ 是给定的标量。

**解.** 我们用全期望定理把问题化归为
单个随机变量的情形。具体地，有

```math
E[g(X, Y)] = \sum_y p_Y(y)\,E[g(X, Y) \mid Y = y]
```

```math
= \sum_y p_Y(y)\,E[g(X, y) \mid Y = y]
```

```math
= \sum_y \sum_x g(x, y)\,p_{X,Y}(x, y),
```

这正是所要的结论。注意上面第三个等号用的是「单个随机变量 $X$ 的函数」即 $g(X, y)$ 的期望值法则。


对线性这一特殊情形，期望值法则给出

```math
E[aX + bY] = \sum_y \sum_x (ax + by)\,p_{X,Y}(x, y)
```

```math
= a \sum_x x \sum_y p_{X,Y}(x, y) \;+\; b \sum_y y \sum_x p_{X,Y}(x, y)
```

```math
= a \sum_x x\,p_X(x) \;+\; b \sum_y y\,p_Y(y)
```

```math
= aE[X] + bE[Y].
```

## <span style="color:#c0392b;">Problem 36（习题）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 36.</span>* 条件 PMF 的乘法规则（The multiplication rule for conditional PMFs）。设 $X$、$Y$、$Z$ 为随机变量。

(a) 证明

```math
p_{X,Y,Z}(x, y, z) = p_X(x)\,p_{Y \mid X}(y \mid x)\,p_{Z \mid X, Y}(z \mid x, y).
```

(b) 如何把这个公式解释为第 1.3 节所给的乘法规则的
一个特例？

(c) 推广到多于三个随机变量的情形。

**解.** (a) 我们有

```math
p_{X,Y,Z}(x, y, z) = P(X = x, Y = y, Z = z)
```

```math
= P(X = x)\,P(Y = y, Z = z \mid X = x)
```

```math
= P(X = x)\,P(Y = y \mid X = x)\,P(Z = z \mid X = x, Y = y)
```

```math
= p_X(x)\,p_{Y \mid X}(y \mid x)\,p_{Z \mid X, Y}(z \mid x, y).
```

(b) 该公式可以写成

```math
P(X = x, Y = y, Z = z) = P(X = x)\,P(Y = y \mid X = x)\,P(Z = z \mid X = x, Y = y),
```

<!-- ===== PDF p142 ===== -->
# <span style="color:#c0392b;">Discrete Random Variables（离散随机变量）</span>

*(续前页，第 2.6 节示例收尾)*

这正是乘法规则的一个特例。

**(c)** 推广形式为

```math
P_{X_1,\ldots,X_n}(x_1,\ldots,x_n) \;=\; P_{X_1}(x_1)\;P_{X_2\mid X_1}(x_2\mid x_1)\cdots P_{X_n\mid X_1,\ldots,X_{n-1}}(x_n\mid x_1,\ldots,x_{n-1}).
```

---

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 37.</span> *<span style="color:#c0392b;">Poisson 随机变量的分裂（Splitting a Poisson random variable）。</span>* 一个发送端以概率 $p$ 发出 **1**、以概率 $1-p$ 发出 **0**，且与先前的发送独立。若在给定时段内发送次数服从参数为 $\lambda$ 的 Poisson PMF，证明同一时段内发出的 **1** 的个数服从参数为 $p\lambda$ 的 Poisson PMF。

**解.** 设 $X$ 与 $Y$ 分别为发出的 **1** 与 **0** 的个数，并令 $Z = X + Y$ 为发出的符号总数。我们有

```math
\begin{aligned} P(X=n,\;Y=m) &= P(X=n,\;Y=m \mid Z = n+m)\,P(Z = n + m) \\ &= \binom{n+m}{n}p^{n}(1-p)^{m}\,\frac{e^{-\lambda}\lambda^{n+m}}{(n+m)!} \\ &= \frac{e^{-\lambda p}(\lambda p)^{n}}{n!}\,\frac{e^{-\lambda(1-p)}(\lambda(1-p))^{m}}{m!}. \end{aligned}
```

因此，

```math
\begin{aligned} P(X=n) &= \sum_{m=0}^{\infty}P(X=n,\;Y=m) \\ &= \frac{e^{-\lambda p}(\lambda p)^{n}}{n!}\;e^{-\lambda(1-p)}\sum_{m=0}^{\infty}\frac{(\lambda(1-p))^{m}}{m!} \\ &= \frac{e^{-\lambda p}(\lambda p)^{n}}{n!}\;e^{-\lambda(1-p)}\,e^{\lambda(1-p)} \\ &= \frac{e^{-\lambda p}(\lambda p)^{n}}{n!}, \end{aligned}
```

于是 $X$ 服从参数为 $\lambda p$ 的 Poisson 分布。

---

## <span style="color:#c0392b;">SECTION 2.7. Independence（独立性）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 38.</span> Alice 上班路上要经过四个红绿灯，每个灯为绿或为红的可能性相同，且彼此独立。

**(a)** Alice 遇到红灯数的 PMF、均值与方差是多少？

**(b)** 假设每个红灯使 Alice 恰好延误两分钟。她的通勤时间的方差是多少？

---

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 39.</span> 每天早晨「饿汉」Harry 都要吃几个鸡蛋。任一天早晨他所吃的鸡蛋数等可能地取 2、3、4、5 或 6，且与其它每个早晨独立。 <span style="color:#7f8c8d;">[OCR 残缺：题面续至下一页]</span>

<!-- ===== PDF p143 ===== -->
## <span style="color:#c0392b;">Problems（习题）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 39.</span> …… 与他过去所作所为如何无关。设 $X$ 为 Harry 在 10 天内所吃的鸡蛋数。求 $X$ 的均值与方差。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 40.</span> 某位教授以评分政策的随意著称。每份作业从集合 $\{A,\ A^{-},\ B^{+},\ B,\ B^{-},\ C^{+}\}$ 中等概率地得到一个评分，且与其他作业独立。你期望在交上多少份作业之后，才能得到上述每一种评分至少一次？

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 41.</span> 你每周开车上班 5 天，全年共 50 周；任意一天收到交通罚单的概率为 $p = 0.02$，且各天独立。设 $X$ 为你全年收到的罚单总数。

(a) 你收到的罚单数恰好等于 $X$ 的期望值的概率是多少？

(b) 用 Poisson 近似近似计算 (a) 中的概率。

(c) 任意一张罚单的金额为 \$10、\$20 或 \$50，概率分别为 $0.5$、$0.3$ 与 $0.2$，且与其他罚单独立。求你全年在交通罚单上所付金额的均值与方差。

(d) 假设你不知道被开罚单的概率 $p$，但你在这一年里收到了 5 张罚单，于是用样本均值来估计 $p$：

```math
\hat{p} = \frac{5}{250} = 0.02.
```

假设 $\hat{p}$ 与真值 $p$ 之差在样本均值的标准差的 5 倍之内，那么 $p$ 的可能取值范围是多少？（注：原文此处把真值写作 sample mean，指被估计的总体均值。）

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 42.</span> 计算题。下面给出一种用概率方法计算单位正方形中给定子集 $S$ 面积的做法。该方法在单位正方形 $[0,1] \times [0,1]$ 中按均匀概率律独立地随机选取一串点。若第 $i$ 个点落在子集 $S$ 中，则令随机变量 $X_i = 1$，否则令 $X_i = 0$。设 $X_1, X_2, \ldots$ 是由此定义的随机变量序列，并对任意 $n$ 令

```math
S_n = \frac{X_1 + X_2 + \cdots + X_n}{n}.
```

(a) 证明 $E[S_n]$ 等于子集 $S$ 的面积，并证明 $\mathrm{var}(S_n)$ 随 $n$ 增大趋于 $0$。

(b) 证明：为计算 $S_n$，只需知道 $S_{n-1}$ 与 $X_n$，因此不必记住 $X_k$（$k = 1, \ldots, n-1$）的过去取值。给出相应公式。

(c) 针对子集 $S$ 为单位正方形内切圆的情形，编写计算机程序，用计算机的随机数生成器产生 $n = 1, 2, \ldots, 10000$ 时的 $S_n$。如何用你的程序实验性地测出 $\pi$ 的值？

(d) 用类似的程序，近似计算「落在单位正方形内且满足 $0 \le \cos \pi x + \sin \pi y \le 1$ 的所有 $(x, y)$ 构成的集合」的面积。

<!-- ===== PDF p144 ===== -->
<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">Problem 43.</span> * 设 $X$ 与 $Y$ 是独立同分布、参数为 $p$ 的几何（geometric）随机变量。证明

```math
P\{X = i \mid X + Y = n\} = \frac{1}{n - 1}, \qquad i = 1, \dots, n - 1.
```

**解.** 考虑反复独立地抛一枚正面概率为 $p$ 的硬币。我们可以把 $P\{X = i \mid X + Y = n\}$ 解释为：在「第 $n$ 次抛掷才出现第二个正面」的条件下，「第 $i$ 次抛掷才首次出现正面」的概率。直观上可以说：已知第二个正面出现在第 $n$ 次抛掷，那么第一个正面等可能地出现在 $1$ 到 $n-1$ 的任一次抛掷。

为严格证明这一点，注意有

```math
P\{X = i \mid X + Y = n\} = \frac{P\{X = i,\ X + Y = n\}}{P\{X + Y = n\}} = \frac{P\{X = i\}P\{Y = n - i\}}{P\{X + Y = n\}}.
```

又有

```math
P\{X = i\} = p(1 - p)^{i - 1}, \qquad \text{for } i \ge 1,
```

and

```math
P\{Y = n - i\} = p(1 - p)^{n - i - 1}, \qquad \text{for } n - i \ge 1.
```

于是推出

```math
P\{X = i\}P\{Y = n - i\} = \begin{cases} p^2 (1 - p)^{n - 2} & \text{if } i = 1, \dots, n - 1, \\ 0 & \text{otherwise.} \end{cases}
```

因此，对 $[1, n - 1]$ 中的任意 $i$ 与 $j$，我们有

```math
P\{X = i \mid X + Y = n\} = P\{X = j \mid X + Y = n\}.
```

从而

```math
P\{X = i \mid X + Y = n\} = \frac{1}{n - 1}, \qquad i = 1, \dots, n - 1.
```

---

<span style="color:#2471a3;">**[problem]**</span>

<span style="color:#c0392b;">Problem 44.</span> * 设 $X$ 与 $Y$ 是联合 PMF 给定的两个随机变量，$g$ 与 $h$ 分别是 $X$ 与 $Y$ 的函数。证明：若 $X$ 与 $Y$ 独立，则随机变量 $g(X)$ 与 $h(Y)$ 也独立。

**解.** 令 $U = g(X)$、$V = h(Y)$。则

```math
P_{U,V}(u, v) = \sum_{\{(x, y) : g(x) = u,\ h(y) = v\}} P_{X,Y}(x, y) = \sum_{\{(x, y) : g(x) = u,\ h(y) = v\}} P_X(x)P_Y(y)
```

```math
= \left( \sum_{\{x : g(x) = u\}} P_X(x) \right) \left( \sum_{\{y : h(y) = v\}} P_Y(y) \right) = P_U(u)P_V(v),
```

因此 $U$ 与 $V$ 独立。

<!-- ===== PDF p145 ===== -->
## <span style="color:#c0392b;">Problems（习题）</span>

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 45.\*</span> **方差的极端情形（Variability extremes）。** 设 $X_1,\ldots,X_n$ 是独立随机变量，$X = X_1 + \cdots + X_n$ 为它们的和。

(a) 假设每个 $X_i$ 是参数为 $p_i$ 的 Bernoulli 随机变量，并且 $p_1,\ldots,p_n$ 的取法使 $X$ 的均值为给定值 $\mu > 0$。证明：当所有 $p_i$ 都取 $\mu/n$ 时，$X$ 的方差达到最大。

(b) 假设每个 $X_i$ 是参数为 $p_i$ 的几何随机变量，并且 $p_1,\ldots,p_n$ 的取法使 $X$ 的均值为给定值 $\mu > 0$。证明：当所有 $p_i$ 都取 $n/\mu$ 时，$X$ 的方差达到最小。[注意 (a) 与 (b) 的结果在性质上差别之大。]

<span style="color:#00838f;">**解.**</span> (a) 我们有

```math
\operatorname{var}(X) = \sum_{i=1}^n \operatorname{var}(X_i) = \sum_{i=1}^n p_i(1-p_i) = \mu - \sum_{i=1}^n p_i^2 .
```

因此最大化方差等价于最小化 $\sum_{i=1}^n p_i^2$。可以看出（利用约束 $\sum_{i=1}^n p_i = \mu$）

```math
\sum_{i=1}^n p_i^2 \ge \frac{1}{n}\Bigl(\sum_{i=1}^n p_i\Bigr)^2 = \frac{\mu^2}{n},
```

故当所有 $i$ 都有 $p_i = \mu/n$ 时，$\sum_{i=1}^n p_i^2$ 取到最小值。

(b) 我们有

```math
\mu = \sum_{i=1}^n E[X_i] = \sum_{i=1}^n \frac{1}{p_i}
```

and

```math
\operatorname{var}(X) = \sum_{i=1}^n \operatorname{var}(X_i) = \sum_{i=1}^n \frac{1 - p_i}{p_i^2}.
```

引入变量替换 $Y_i = 1/p_i = E[X_i]$，可见约束变为

```math
\sum_{i=1}^n Y_i = \mu
```

且我们要在该约束下最小化 $\sum_{i=1}^n (Y_i^2 - Y_i) = \sum_{i=1}^n Y_i^2 - \mu$。这与 (a) 中的问题是同一个问题，因此那里的证明方法适用。

<span style="color:#2471a3;">**[problem]**</span> <span style="color:#c0392b;">Problem 46.\*</span> **熵与不确定性（Entropy and uncertainty）。** 考虑取值 $x_1,\ldots,x_n$、对应概率为 $p_1,\ldots,p_n$ 的随机变量 $X$。$X$ 的熵（entropy）定义为

```math
H(X) = -\sum_{i=1}^n p_i \log p_i .
```

<!-- ===== PDF p146 ===== -->
## 

<span style="color:#2471a3;">**[problem]**</span>
<span style="color:#c0392b;">Problem 46</span> (续) — *熵与不确定性（Entropy and uncertainty）*。

（本题中所有对数均以 2 为底。）熵 $H(X)$ 给出了对 $X$ 取值不确定性的一种度量。要体会这一点，注意 $H(X) \ge 0$，且当 $X$「几乎是确定的」——即以非常接近 $1$ 的概率取某个可能值——时 $H(X)$ 非常接近 $0$（因为当 $p \approx 0$ 或 $p \approx 1$ 时都有 $p\log p \approx 0$）。

熵这一概念在信息论（information theory）中是基本的；信息论源自 C. Shannon 的著名工作，并在许多专门教材中有所论述。例如可以证明：$H(X)$ 是「为确定 $X$ 的取值而必须提出的是/否问题个数（例如「$X = x_1$ 吗？」或「$X < x_5$ 吗？」）的平均值」的一个下界。进一步地，若 $k$ 是确定一串独立同分布随机变量 $X_1, X_2, \ldots, X_n$ 的取值所需的平均问题数，那么采用合适的策略，当 $n$ 很大时 $k/n$ 可以任意接近 $H(X)$。

(a) 证明：若 $q_1, \ldots, q_n$ 为非负实数且 $\sum_{i=1}^n q_i = 1$，则

```math
H(X) \le -\sum_{i=1}^n p_i \log q_i,
```

且等号成立当且仅当对所有 $i$ 都有 $p_i = q_i$。作为特例，证明 $H(X) \le \log n$，且等号成立当且仅当对所有 $i$ 都有 $p_i = 1/n$。提示：利用不等式 $\ln Q \le Q - 1$（$Q > 0$），它取等号当且仅当 $Q = 1$；这里 $\ln Q$ 表示自然对数。

(b) 设 $X$ 与 $Y$ 是取有限个值的随机变量，联合 PMF 为 $p_{X,Y}(x,y)$。定义

```math
I(X, Y) = \sum_x \sum_y p_{X,Y}(x , y) \log \frac{p_{X,Y}(x, y)}{p_X(x)\, p_Y(y)} .
```

证明 $I(X, Y) \ge 0$，且 $I(X, Y) = 0$ 当且仅当 $X$ 与 $Y$ 独立。

(c) 证明

```math
I(X, Y) = H(X) + H(Y) - H(X, Y),
```

其中

```math
H(X, Y) = - \sum_x \sum_y p_{X,Y}(x , y) \log p_{X,Y}(x, y),
\qquad
H(X) = - \sum_x p_X(x) \log p_X(x),
\qquad
H(Y) = - \sum_y p_Y(y) \log p_Y(y).
```

(d) 证明

```math
I(X, Y) = H(X) - H(X \mid Y),
```

其中 <span style="color:#7f8c8d;">[OCR 残缺：条件熵公式仅存零散下标，依据下方释义重建为 $H(X \mid Y) = \sum_y p_Y(y) H(X \mid Y = y)$，$H(X \mid Y = y) = - \sum_x p_{X \mid Y}(x \mid y) \log p_{X \mid Y}(x \mid y)$]</span>

[注意 $H(X \mid Y)$ 可看作在给定 $Y$ 时 $X$ 的条件熵，即「在 $Y = y$ 条件下 $X$ 的条件分布的熵」对 $y$ 取平均。]

<!-- ===== PDF p147 ===== -->
<span style="color:#2471a3;">**[problem]**</span>（上接前一页 Problem 续）……对 $y$ 的所有可能取值取平均。因此，量

```math
I(X, Y) = H(X) - H(X \mid Y)
```

就是当 $Y$ 变为已知时 $X$ 的熵（不确定性）的减少量。因此它可以解释为 $Y$ 所传达的关于 $X$ 的信息，称为 $X$ 与 $Y$ 的*互信息*（mutual information）。

## <span style="color:#c0392b;">Solution（解答）</span>

**解.** 我们将使用不等式 $\ln a \le a - 1$。（要看这个不等式为何成立，对 $a > 1$ 可写成

```math
\ln a = \int_1^a \beta^{-1}\,d\beta < \int_1^a d\beta = a - 1
```

而对 $0 < a < 1$ 可写成

```math
\ln a = -\int_a^1 \beta^{-1}\,d\beta < -\int_a^1 d\beta = a - 1
```

）

我们有

```math
H(X) = -\sum_i p_i \log p_i \le -\sum_i p_i \log q_i,
```

且等号成立当且仅当对所有 $i$ 都有 $p_i = q_i$。由于 $\ln p = (\log p)\,\ln 2$，即得所要的关系式

```math
H(X) \le -\sum_i p_i \log q_i.
```

不等式 $H(X) \le \log n$ 可令所有 $i$ 取 $q_i = \frac{1}{n}$ 得到。

**(b)** 数 $p_X(x)\,p_Y(y)$ 满足

```math
\sum_x \sum_y p_X(x)\,p_Y(y) = 1,
```

故由 (a) 得

```math
\sum_x \sum_y p_{X,Y}(x,y)\,\log\bigl(p_{X,Y}(x,y)\bigr) \ge \sum_x \sum_y p_{X,Y}(x,y)\,\log\bigl(p_X(x)\,p_Y(y)\bigr),
```

且等号成立当且仅当

```math
p_{X,Y}(x,y) = p_X(x)\,p_Y(y)
```

对所有 $x$ 与 $y$ 成立，而这等价于 $X$ 与 $Y$ 独立。

**(c)** 我们有

```math
I(X, Y) = \sum_x \sum_y p_{X,Y}(x,y)\,\log p_{X,Y}(x,y) - \sum_x \sum_y p_{X,Y}(x,y)\,\log\bigl(p_X(x)\,p_Y(y)\bigr),
```

以及

```math
\sum_x \sum_y p_{X,Y}(x,y)\,\log p_{X,Y}(x,y) = -H(X, Y).
```

又有

```math
\begin{aligned}
-\sum_x \sum_y p_{X,Y}(x,y)\,\log\bigl(p_X(x)\,p_Y(y)\bigr)
&= -\sum_x \sum_y p_{X,Y}(x,y)\,\log p_X(x) - \sum_x \sum_y p_{X,Y}(x,y)\,\log p_Y(y) \\
&= -\sum_x p_X(x)\,\log p_X(x) - \sum_y p_Y(y)\,\log p_Y(y) \\
&= H(X) + H(Y).
\end{aligned}
```

把上面三个关系式合并，得到

```math
I(X, Y) = H(X) + H(Y) - H(X, Y).
```

<!-- ===== PDF p148 ===== -->
##

<span style="color:#00838f;">**解.**</span> （续）

**(d)** 由 (c) 中的计算，我们有

```math
I(X;Y) \;=\; \sum_x \sum_y p_{X,Y}(x,y)\log p_{X,Y}(x,y) \;-\; \sum_x p_X(x)\log p_X(x) \;-\; \sum_x \sum_y p_{X,Y}(x,y)\log p_Y(y)
```

```math
=\; H(X) \;+\; \sum_x \sum_y p_{X,Y}(x,y)\log\left(\frac{p_{X,Y}(x,y)}{p_Y(y)}\right)
```

```math
=\; H(X) \;+\; \sum_y p_Y(y) \sum_x p_{X{\mid}Y}(x{\mid}y)\log p_{X{\mid}Y}(x {\mid} y)
```

```math
=\; H(X) \;-\; H(X {\mid} Y)\;.
```

<!-- ===== PDF p149 ===== -->
<span style="color:#c0392b;">**3**</span>

<span style="color:#c0392b;">**General Random Variables（一般随机变量）**</span>

<span style="color:#2471a3;">**[section]**</span> **Contents（目录）**

3.1 Continuous Random Variables and PDFs（连续随机变量与 PDF），见 p. 140
3.2 Cumulative Distribution Functions（累积分布函数），见 p. 148
3.3 Normal Random Variables（正态随机变量），见 p. 153
3.4 Joint PDFs of Multiple Random Variables（多元随机变量的联合 PDF），见 p. 158
3.5 Conditioning（条件作用），见 p. 164
3.6 The Continuous Bayes' Rule（连续贝叶斯公式），见 p. 178
3.7 Summary and Discussion（总结与讨论），见 p. 182
Problems（习题），见 p. 184

139

<!-- ===== PDF p150 ===== -->

# <span style="color:#c0392b;">第 3 章　General Random Variables（一般随机变量）</span>

具有连续取值范围的随机变量（random variables）相当常见；例如，沿高速公路行驶的车辆的速度就是一个例子。如果速度是用数字式速度表（digital speedometer）来测量的，那么我们可以把速度表的读数看作一个离散随机变量（discrete random variable）。但如果我们希望对精确速度进行建模，就需要用到连续随机变量（continuous random variable）。涉及连续随机变量的模型之所以有用，原因有几方面。除了颗粒度更细、可能更精确之外，它们还能利用来自微积分（calculus）的强大工具，并常常能给出在离散模型下不可能得到的、富有洞察力的分析。

第 2 章中引入的所有概念和方法，例如期望（expectation）、PMF 以及条件作用（conditioning），都有相应的连续版本。本章的主题就是建立并阐释这些对应版本。

---

## <span style="color:#c0392b;">3.1 连续随机变量与 PDF（Continuous Random Variables and PDFs）</span>

<span style="color:#2471a3;">**[definition]**</span>

连续随机变量（continuous random variable）与概率密度函数（probability density function）的定义如下：

<span style="color:#00838f;">一个随机变量 $X$ 被称为**连续的（continuous）**，如果存在一个非负函数 $f_X$，称为 $X$ 的概率密度函数（probability density function，简称为 **PDF**），使得</span>

```math
P(X \in B) = \int_B f_X(x) \, dx ,
```

<span style="color:#00838f;">对该实轴上（real line）每一个子集 $B$ 都成立。</span>

特别地，$X$ 的值落在某个区间内的概率为

```math
P(a < X < b) = \int_a^b f_X(x) \, dx,
```

它可被解释为 PDF 图像下方的面积（area under the graph of the PDF，见图 3.1）。

对于任何单个数值 $a$，我们都有 $P(X = a) = \int_a^a f_X(x) \, dx = 0$。因此，一个区间包含端点还是不包含端点，对其概率没有影响：

```math
P(a \le X \le b) = P(a < X \le b) = P(a \le X < b) = P(a < X < b) .
```

注意，要成为 PDF，一个函数 $f_X$ 必须是非负的（nonnegative），即对每个 $x$ 都有 $f_X(x) \ge 0$，而且必须满足规范化性质（normalization property）

```math
\int_{-\infty}^{\infty} f_X(x) \, dx = P(-\infty < X < \infty) = 1 .
```

---

> <span style="color:#1e8449;">**[note] 译者注:**</span> 这一页第一次告别"求和"改用积分定义 $P(X\in B)=\int_B f_X(x)dx$，把离散的 PMF 换成一枚连续的 PDF。第一性原理是"以密度计价"：$f_X$ 本身不是概率($P(X=a)=0$)，概率只来自"区间上曲线围出的面积"——正如 Strang 微积分里的"面积 = 高×宽的极限"，积分把无数细长条累加。所以 PDF 必须满足 $f_X\ge0$ 且 $\int_{-\infty}^{\infty}f_X=1$，这与 PMF 的"非负 + 总和为 1"完全同构，只是把求和换成积分。这里是你正在学的 100B 实分析的绝佳脚手架：目前这个 $\int$ 按黎曼(Riemann)积分理解(见脚注 t)，而当你想放开到任意"子集 $B$"、处理真正一般的密度时，就会滑向测度论里的勒贝格积分——那时 $f_X$ 会被重新解释为"概率测度关于勒贝格测度的 Radon–Nikodym 导数"，即密度本质上是一个"比例取极限"的比。教材强调分段连续 + 可数个不连续点，正是避开黎曼积分陷阱的充分条件，也是第 4 章做变量替换(雅可比公式)的可用前提。

脚注 t：

> <span style="color:#7f8c8d;">积分 $\int_B f_X(x) \, dx$ 应按照通常的微积分/黎曼（calculus/Riemann）意义来解释，并且我们隐含地假设它是良定义的（well-defined）。对于非常奇特的函数和集合，这个积分可能更难甚至根本无法定义，但这类问题属于对该主题更为深入处理的范畴。无论如何，令人欣慰的是，只要 $f_X$ 是一个分段连续的（piecewise continuous）函数，且其不连续点个数有限或可数（countable），并且 $B$ 是有限个或可数个区间的并集，那么这类数学上的微妙之处就不会出现。</span>
