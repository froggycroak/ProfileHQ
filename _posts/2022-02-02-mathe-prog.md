---

layout: post_a
abbrev: MatheProg
tags: 技术分享
year: 2022

title: 
title-cn: 数学规划在建筑设计中的应用
team:
team-cn: 胡潜

---

---

<div class="mathe-prog" markdown="1">

<p class="plainpassage-brief">建筑设计中，怎样把“排得紧凑”“彼此相邻”“从一点到达各处”说清楚？本文用填充和寻径两个例子，介绍如何用数学规划表达这些设计要求。前一个例子用模板拼贴推敲户型排布，后一个例子从普通的源点、汇点寻径出发，稍改相邻层的连接规则，就可以用来设计外挂楼梯。</p>

<h5 class="chapter-heading-left">目录</h5>

- [1 数学规划概述](#mp-1)
- [2 例一：格网填充与户型排布](#mp-2)
- [3 例二：从常规寻径到外挂楼梯](#mp-3)
- [4 工程实现与求解经验](#mp-4)

---

<h5 class="chapter-heading-left" id="mp-1">1 数学规划概述</h5>

数学规划（Mathematical Programming）把设计中可以调整的量写成**决策变量**，把必须满足的条件写成**约束**，再用**目标函数**比较可行方案。同样在一张格网上，填充问题要决定每块模板放在哪里，寻径问题要决定哪些边相连。两者都可以用 0 和 1 表示一次选择。

**1.1 问题形式**

变量的取值、表达式的形式和目标的数量，是区分模型的三个角度。

- **整数规划（IP）**要求决策变量取整数。本文用得最多的是 0–1 变量，表示某个位置是否放置户型、某条边是否启用。
- **混合整数线性规划（MILP）**允许整数变量与连续变量并存，目标和约束都是线性的。
- **混合整数二次规划（MIQP）**常用二次目标表达平方偏差。若二次项出现在约束中，则属于带二次约束的模型（如 MIQCP）。下文的相邻数量约束就是一例。
- **非线性规划（NLP）**的目标或约束包含非线性关系，例如用连续坐标表达两点间的欧氏距离。
- **多目标规划**处理多个需要权衡的目标，例如在建筑布局中同时考虑用地效率和日照。下文寻径虽有多个汇点，优化目标仍然只有一个。

**1.2 通用求解器**

<div class="model-table" markdown="1">

| 求解器 | 特点与常用接口 | 在本文场景中的用途 |
| --- | --- | --- |
| Gurobi | 商业求解器，支持 Java、Python、C++、C# 等 | 本文用 Java 接口实现排布与寻径 |
| CPLEX | 商业求解器，提供 Java、C++、Python 等接口 | 建立线性整数模型，用指示约束表达条件逻辑 |
| SCIP | 开源优化框架，可通过 C 或 PySCIPOpt 建模 | 探索混合整数及非线性约束 |
| GLPK | 开源线性和整数规划工具，提供 C 接口 | 验证小规模线性填充模型 |
| COIN-OR | 开源项目集合，包括 Clp 和 CBC | 用 CBC 求解线性化后的整数模型 |

</div>

把设计问题写成模型之前，可以先问两个问题。**哪些选择是离散的？** 如果构件遵循统一模数，格网可以直接表达拼接关系。如果位置可以连续变化，格网间距就会影响哪些方案能被找到。**哪些条件可以写成线性关系？** 下面的填充案例中，“不能重叠”和“必须与指定数量的模板相邻”就有不同的写法。

---

<h5 class="chapter-heading-left" id="mp-2">2 例一：格网填充与户型排布</h5>

**2.1 填充问题**

给定若干种形状和数量已知的模板，怎样把它们放进一个宽度固定的容器，使它们互不重叠，占用的高度又尽可能小？如果再指定某类模板必须与另一类模板相邻，排布会发生什么变化？

集合住宅的户型排布可以用这个问题来描述。把错跃、叠拼等户型的剖面轮廓画在同一套格网上，每一户就成了一块可以整体移动的模板。

{% include figure_full.html link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/03.png" alt="经典集合住宅剖面排布案例对比" note="图 1：不同集合住宅的剖面组织。沿着户型轮廓，可以读出单元之间的拼接关系。" %}

**2.2 格网与模板**

1. **格网（Grid）**：二维空间中由均匀横线、竖线划分出的定位体系，用于实现绝对定位与相对定位。
2. **单元（Unit）**：格网体系中度量长度与面积的最小基本单位。
3. **模板（Mould）**：由若干相互连通的面积单元拼接而成的整体。它既可以指代画布上某个固定位置的模板个体，也可以指代一类共享相同形状属性的户型剖面。
4. **容器（Container）**：限定了宽度（及高度上限）的二维格网，用于界定所有模板的活动范围，例如“20 个单元宽的容器”。
5. **基准点（Reference Point）**：用于在格网中标注模板位置的参考单元（通常直接取模板包含的某一个单元）。由于单个模板占据多个格网单元，选定一个基准点即可唯一确定该模板在容器中的位置。
6. **水线（Waterline，`wtrLine`）**：从容器底部量起，能盖住所有模板的最低水平线的高度。

在面宽和户型配比固定时，所有模板的总面积不变。水线每降低一格，包住所有户型的矩形就少一整排空格。这样，“紧凑”有了一个可以比较的尺度。不过，同样高度的两个方案，空隙可能集中在一处，也可能零散分布，水线本身无法区分这两种情况。

{% include figure_full.html link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/04.png" alt="空间概念抽象示意图" note="图 2：从抽屉式集合住宅抽象出的六个核心概念：单元、模板、基准点、格网、容器与水线" %}

**2.3 从建筑到图形，再到规划的三层转化**

基于上述概念体系，整个问题可以清晰地拆解为三个递进层次：

- **建筑问题**：给定宽度为 <span markdown="0">$w$</span> 的基地、<span markdown="0">$k$</span> 种规定数量 <span markdown="0">$num[t]$</span> 的户型 <span markdown="0">$mod[t]$</span>（<span markdown="0">$0 \le t &lt; k$</span>，概括为剖面形态），以及某一户型 <span markdown="0">$mod[a]$</span> 周边紧邻另一户型 <span markdown="0">$mod[b]$</span> 的额定数量 <span markdown="0">$sum(b,\text{near},a)$</span>，要求在二维剖面空间中生成紧凑的排布方案。
- **图形问题**：在宽度为 <span markdown="0">$w$</span>、高度为 <span markdown="0">$h$</span> 的有限格网容器中，放入 <span markdown="0">$k$</span> 种互不重叠、满足规定数量 <span markdown="0">$num[t]$</span> 的模板，同时满足指定的相邻数量要求，求紧凑的模板填充方案。
- **规划问题**：构建三维 0-1 变量组 <span markdown="0">$hatch[t][i][j]$</span>，以 <span markdown="0">$0$</span> 或 <span markdown="0">$1$</span> 表示模板 <span markdown="0">$mod[t]$</span> 的基准点是否落在 <span markdown="0">$(i,j)$</span> 上；将所有几何条件转化为关于 <span markdown="0">$hatch[t][i][j]$</span> 的方程或不等式，以最小化水线 <span markdown="0">$wtrLine$</span> 作为优化目标。

{% include figure_full.html link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/05.png" alt="从建筑问题到图形问题再到规划问题的转化路径" note="图 3：建筑问题 → 图形问题 → 规划问题的三层抽象路径" %}

**2.4 输入条件的数据结构表达**

落地到程序输入端，已知条件可以归纳为三个部分：

**模板属性**：模板种类集合 <span markdown="0">$\{a, b, c, \dots\}$</span>、各自的数量 <span markdown="0">$num[t]$</span> 以及形态。模板形态直接按各成员单元相对于基准点的坐标偏移来定义，以二维数组表示。例如，一个 <span markdown="0">$2 \times 2$</span> 的方块模板可写为：

<div class="equation">$$\{\{0,0\},\ \{0,1\},\ \{1,0\},\ \{1,1\}\}$$</div>

{% include figure_full.html link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/06.png" alt="预定义户型模板形态示例" note="图 4：实验中预定义的几种典型剖面模板形态（T 形、L 形、O 形等）" %}

**模板相邻关系**：以映射列表记录，例如 <span markdown="0">$\{\{a,b,2\},\ \{c,b,1\}\}$</span>，其中 <span markdown="0">$\{a,b,2\}$</span> 表示“每个 <span markdown="0">$a$</span> 模板周围紧邻的 <span markdown="0">$b$</span> 模板数量必须恰好为 2 个”。
**容器信息**：宽度 <span markdown="0">$w$</span> 个单位，高度 <span markdown="0">$h$</span> 个单位。

**2.5 “图层法”变量与水线目标**

针对“格网 + 模板”类排布问题，采用**图层法**建模最为直观：为每一种模板单独建立一张 <span markdown="0">$w \times h$</span> 的二维 `BINARY` 表格，将 <span markdown="0">$k$</span> 种模板的表格叠合在一起，即构成一个三维 0-1 变量组；同时引入一个整型水线变量：

**三维二元变量组**

<div class="equation">$$hatch[t][i][j] \in \{0, 1\},\quad 0 \le t &lt; k,\ 0 \le i &lt; w,\ 0 \le j &lt; h$$</div>

当容器中 <span markdown="0">$(i,j)$</span> 位置放置了模板 <span markdown="0">$t$</span> 的基准点时，对应图层上的该位置取 <span markdown="0">$1$</span>，否则取 <span markdown="0">$0$</span>。
**水线变量**

<div class="equation">$$wtrLine \in \mathbb{Z}_{\ge 0}$$</div>

**优化目标**

<div class="equation">$$\min\ wtrLine$$</div>

{% include figure_full.html link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/07.png" alt="规划模型给定条件、待解变量与优化目标概览" note="图 5：BlockFullfilling 模型的已知条件、图层变量与水线目标一览" %}

**2.6 五组约束与“预求判定区”**

变量与目标确定之后，需要将全部几何规则准确翻译为数学约束：

**（1）每种模板的个体数量限制**

对任意模板 <span markdown="0">$t$</span>，其对应图层上所有 0-1 变量之和必须等于额定数量 <span markdown="0">$num[t]$</span>：

<div class="equation">$$\forall t,\quad \sum_{i} \sum_{j} hatch[t][i][j] = num[t]$$</div>

**（2）模板不越出容器边界**

基准点虽然位于容器内部，但模板的其他成员单元可能伸出容器边界之外。因此对任意模板 <span markdown="0">$t$</span>、任意位置 <span markdown="0">$(i,j)$</span> 以及模板成员偏移 <span markdown="0">$(i_u, j_u) \in mod[t]$</span>，均要求：

<div class="equation">$$\text{若 } hatch[t][i][j] = 1,\quad \text{则 } 0 \le i + i_u &lt; w,\quad 0 \le j + j_u &lt; h$$</div>

建模前先排除所有越界的基准点。下文约定，任何越界或不可用的位置，其变量都取零。

**（3）水线高于所有模板**

从下往上把单元行号记为 <span markdown="0">$0,1,\ldots,h-1$</span>。令 <span markdown="0">$H_t=1+\max_{(u,v)\in mod[t]}v$</span>，即从基准单元底部到模板顶部的高度。放置模板时，水线至少要到达它的顶边。例如，底部在第 3 行、向上占两格的方块，顶边高度是 5。

<div class="equation">$$(j+H_t)\,hatch[t][i][j]\le wtrLine$$</div>

**（4）模板之间互不重叠**

逐格检查覆盖次数。对于模板内的每个偏移 <span markdown="0">$(u,v)$</span>，把它从当前单元坐标中减去，就得到了可能覆盖该单元的基准点。将这些位置的变量相加，每个单元至多被覆盖一次。

<div class="equation">$$\forall(i,j),\quad\sum_t\sum_{(u,v)\in mod[t]}hatch[t][i-u][j-v]\le 1$$</div>

**（5）特定模板的相邻数量限制（预求相邻判定区）**

一个模板可能沿着多条边接触同一个邻居。要数相邻户型的个数，就要让这个邻居只被计入一次。

具体做法如下：在定义模板成员时，先计算每个模板的外围块状边界；设置相邻关系 <span markdown="0">$(mod[a], mod[b], num_{a_{\text{near}}b})$</span> 时，遍历该边界成员，预先求出当 <span markdown="0">$mod[a]$</span> 固定在原点时，所有能够使 <span markdown="0">$mod[b]$</span> 与之紧邻（且不重叠）的 <span markdown="0">$mod[b]$</span> 基准点集合，记为相邻判定区 <span markdown="0">$jdg(a_{\text{near}}b)$</span>。

以固定的 L 形模板为例，移动绿色 O 形模板，把所有能共边且不重叠的基准点去重，就得到图 6 中的紫色区域。

{% include figure_full.html link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/08.png" alt="L形模板与O形模板预求相邻判定区示意图" note="图 6：固定 L 形模板后，紫色区域标出 O 形模板可以与之相邻的基准点。" %}

把相邻判定区内的变量之和记作 <span markdown="0">$S_{ab}(i,j)$</span>，规定每个 <span markdown="0">$a$</span> 周围恰好有 <span markdown="0">$n_{ab}$</span> 个 <span markdown="0">$b$</span>。

<div class="equation">$$S_{ab}(i,j)=\sum_{(u,v)\in jdg(a_{\text{near}}b)}hatch[b][i+u][j+v]$$</div>

**2.7 条件语句的二次约束转化**

只有在 <span markdown="0">$(i,j)$</span> 放置了 <span markdown="0">$a$</span> 时，才要求 <span markdown="0">$S_{ab}(i,j)=n_{ab}$</span>。实验中用一条二次等式表达这个条件：

<div class="equation">$$hatch[a][i][j]\,(S_{ab}(i,j)-n_{ab})=0$$</div>

当 <span markdown="0">$hatch[a][i][j] = 0$</span> 时，等式左侧恒为 <span markdown="0">$0$</span>，约束自动失效；一旦 <span markdown="0">$hatch[a][i][j] = 1$</span>，括号内的相邻数量便必须严格等于额定值。

也可以保留线性形式。令 <span markdown="0">$x=hatch[a][i][j]$</span>，<span markdown="0">$U$</span> 为判定区内可用基准点的个数，则 <span markdown="0">$0\le S_{ab}\le U$</span>。用下面两条不等式就可以表达同一条件：

<div class="equation">$$n_{ab}x\le S_{ab}(i,j)\le n_{ab}x+U(1-x)$$</div>

当 <span markdown="0">$x=0$</span> 时，只剩下原有的上下界。当 <span markdown="0">$x=1$</span> 时，上下界同时收紧到规定的邻居数。实际求解时，可以用同一组输入比较这种写法与二次约束的耗时。

**2.8 填充结果**

先看只要求紧凑排布的结果。蓝色和绿色模板的凸出部分嵌在相邻模板之间，内部仍能看到一些空格。目标函数只比较最高处的高度，因而允许这些空格存在。

再看一组带相邻要求的实验。规定每个红色十字形模板周围恰好有 4 个绿色方形模板。此时，即使某处的空隙恰好能放下一个十字形，也要看它周围能否放下规定数量的邻居。

<div class="figures-container">
    {% include figure_part.html
        link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/template-packing-aligned.png"
        note="图 7：模板拼贴结果。最高的一排蓝色模板决定了水线高度。"
    %}
    {% include figure_part.html
        link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/11-aligned.png"
        note="图 8：添加相邻约束后的实验一——每个红色十字形节点四周均被绿色方形单元规整环绕，蓝色条形模板则负责填补边角空隙"
    %}
</div>

---

<h5 class="chapter-heading-left" id="mp-3">3 例二：从常规寻径到外挂楼梯</h5>

**3.1 常规寻径**

给定一个源点和若干汇点，求一组总长度尽可能短的边，把源点和所有汇点连起来。多条路径可以共用一段边，计算总长度时这段边只计一次。

把每个格网单元的中心当作一个节点，只允许在上下左右相邻的节点之间通行。一组求解结果见图 9，后文再与外挂楼梯对照。

**3.2 用流量守恒表达连通性**

- **对边赋值**：每条边有两个可能的方向，用二元变量记录方向是否启用，用整数记录经过的流量。
- **对顶点赋值**：每个汇点消耗一单位流量，源点供应所有汇点需要的总量，普通点不消耗流量。

这种机制之所以能够强制路径连通，原因在于：若仅优化“路径总长度最小”，极端最优解将是**不选取任何边**（所有边取值为 <span markdown="0">$0$</span>）。而一旦为源点和汇点赋予非零值，借助守恒方程将非零值沿容许连通的边逐级传递，求解器就必须生成连接起终点的有效通路。

例如，一个汇点流入 3 单位，留下 1 单位，其余 2 单位继续流向别的汇点。因此路径可以穿过某个汇点，也可以在普通点分岔。这里守恒的是流量，流入和流出的边数可以不同。

**3.3 格网寻径模型**

在 <span markdown="0">$w \times h$</span> 的格网容器中，定义四组二元方向弧变量和两组整型边权重变量：

- **水平方向二元弧变量**：<span markdown="0">$rf[i][j],\ lf[i][j] \in \{0,1\}$</span>（向右、向左）
- **竖直方向二元弧变量**：<span markdown="0">$uf[i][j],\ df[i][j] \in \{0,1\}$</span>（向上、向下）
- **水平与竖直方向整型边权重**：<span markdown="0">$rlw[i][j],\ udw[i][j] \in \mathbb{Z}_{\ge 0}$</span>

设汇点数为 <span markdown="0">$N$</span>。以水平边为例，记两个方向的变量为 <span markdown="0">$r,l$</span>，边权重为 <span markdown="0">$q$</span>。每条边至多启用一个方向，启用时承载 1 到 <span markdown="0">$N$</span> 单位流量。竖直边同理。

<div class="equation">$$r+l\le 1,\qquad r+l\le q\le N(r+l)$$</div>

**优化目标**为最小化所有被激活的弧的总数：

<div class="equation">$$\min \left( \sum rf[i][j] + \sum lf[i][j] + \sum uf[i][j] + \sum df[i][j] \right)$$</div>

横向边按右端点编号，竖向边按上端点编号。记节点 <span markdown="0">$(i,j)$</span> 的加权净流入量为：

<div class="equation">$$\begin{aligned}
F(i,j) &amp;= rlw[i+1][j]\big(lf[i+1][j] - rf[i+1][j]\big) + rlw[i][j]\big(rf[i][j] - lf[i][j]\big) \\
&amp;\quad + udw[i][j+1]\big(df[i][j+1] - uf[i][j+1]\big) + udw[i][j]\big(uf[i][j] - df[i][j]\big)
\end{aligned}$$</div>

对应的四类约束如下：

- **汇点**（净流入为 <span markdown="0">$1$</span>，允许穿越后继续向下游输出）：<span markdown="0">$\forall \text{汇点 }(i,j),\ F(i,j) = 1$</span>
- **源点**向全网供应 <span markdown="0">$N$</span> 单位流量，<span markdown="0">$F(i,j)=-N$</span>。
- **普通点**（有进必有出，收支平衡）：<span markdown="0">$\forall \text{普通点 }(i,j),\ F(i,j) = 0$</span>
- **越界边清零**（伸出容器边界的边权重强制为 <span markdown="0">$0$</span>）：<span markdown="0">$rlw[i][j] = 0 \ (i = 0 \text{ 或 } w)$</span>，<span markdown="0">$udw[i][j] = 0 \ (j = 0 \text{ 或 } h)$</span>

**3.4 改变相邻层的连接关系**

现在把格网的一行看作一个楼层。常规寻径时，一个点可以直接连到上一行同一列的点。在建筑外侧布置楼梯时，上一层的落点和下一层的起点之间还需要一段水平距离。

于是保留同层的水平连接，把相邻层之间原本上下对齐的连接改为向左或向右错开的斜向连接。仍然要求源点能够到达每个汇点，流量守恒的条件也不变。变化的是每个点有哪些邻点可选。

<div class="figures-container">
    {% include figure_part.html
        link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/source-sinks-aligned.png"
        note="图 9：常规寻径。绿色为源点，红色为汇点，黑线为求解得到的连接。"
    %}
    {% include figure_part.html
        link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/external-stairs-aligned.png"
        note="图 10：外挂楼梯寻径。与常规寻径对照，层间的竖向连接变成了斜向连接。"
    %}
</div>

前面公式中的四个方向对应常规格网。换成楼梯时，只要按新的邻接关系列出每个点的入边和出边，再分别求和。若要比较实际长度，还需用各段的长度加权，不能把水平段和斜段都按一格计。

**3.5 把两步结果叠起来**

两个例子可以接起来用。第一步做填充，确定每一户的位置。给每种户型标出入口，模板落位后，各户入口的位置也就确定了。第二步把这些入口作为汇点，从给定的源点出发，按楼梯的层间连接规则寻径。

<div class="figure-half">
{% include figure_full.html link="https://workhub.oss-cn-shanghai.aliyuncs.com/picture/morepost/mathe-prog/units-and-stairs-aligned.png" alt="彩色户型模板上叠加通往各户入口的外挂楼梯路径" note="图 11：户型排布与外挂楼梯叠加。色块表示各户，黑线连接各户入口。" %}
</div>

图中上方一排蓝色户型的入口处于同一标高，可以用水平段串联。不同标高的入口之间则出现了折返的梯段。这里先固定户型排布，再求楼梯路径。若改变某一户的入口位置，即使模板形状和排布不变，第二步的寻径结果也可能改变。

---

<h5 class="chapter-heading-left" id="mp-4">4 工程实现与求解经验</h5>

上述两组实验均基于 **Java 与 Gurobi 优化器（Gurobi Java API）** 实现。为保证几何逻辑与规划求解充分解耦，整体代码划分为五个核心模块：

<div class="model-table" markdown="1">

| 模块/类名 | 职责说明 | 核心设计细节 |
| :--- | :--- | :--- |
| `Point` / `Line` | 自定义几何基础类 | 处理格网坐标加减、边界包含判定以及路径线段输出 |
| `Mould`（模板类） | 封装模板形态与邻接属性 | 存储相对坐标 `basic`、预计算的块状/线状边界 `srdP`/`srdL`、相邻关系表 `nabor`/`naborNumMap`、相邻判定区生成方法 `curNbrJdg()`，以及静态模板库 `modLib`（如 `O`、`O3`、`T`、`M`、`Z`、`ten`） |
| `Container`（容器类） | 封装有限格网尺寸 | 记录 `w`、`h` 并提供容器外圈边界点集 `toMould().getSrdP()` |
| `FillModel` / `PathModel` | 规划求解器封装类 | 在 `run()` 中统一完成 `GRBEnv`/`GRBModel` 初始化、设置 `TimeLimit=120`、批量注册 `BINARY`/`INTEGER` 变量、通过 `GRBLinExpr` 和 `GRBQuadExpr` 装配线性与二次约束、调用 `model.optimize()` 并回写布尔图层或路径线段 |
| 画板类（`Board` / `Board3D`） | 参数输入与结果渲染 | 通过 `setFM()`、`setPm()` 快速配置模板配比、颜色、相邻规则或起终点，求解后直接进行可视化展示 |

</div>

在工程实现层面，有两点经验尤为关键：
1. **尽量前置纯几何预计算**：诸如模板边界 `srdP`、越界基准点集合、相邻判定区 `curNbrJdg` 等纯几何关系应在建模前计算完毕，避免交由求解器在约束中动态判断，从而显著简化约束表达式。
2. **分层验证约束**：先检查数量、边界和覆盖，再引入相邻关系。实验设置了 120 秒的求解时限。如果达到时限时已经找到可行解，还需查看最优界和最优间隙，才能判断它离最优解有多远。

</div>
