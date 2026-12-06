# 卷三《图》第三部分：图上的配置优化

所属：卷三《图》第三部分“图上的配置优化”，本卷第10—14章。正文入口：[volume.tex](../../../tex/03-graphs/volume.tex) → [part.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/part.tex)。以下按实际正文顺序记录内容提要。

## 部分主线

本部分研究给图上每个顶点赋离散状态使局部成本之和最小的配置优化问题。第10章统一建立配置空间、局部成本函数、耦合图表示与计算任务，并指明精确求解的两条互补途径；第11章针对满足次模性的二值成对特例，用最小$s$--$t$割在任意图上多项式时间精确求优；第12—14章面向非次模、含硬约束、多值状态及高阶作用域的一般情形，按“树上的动态规划 → 一般图上的变量消元 → 一般图上的树分解”依次展开，并在收尾处借交换半环统一推广至计数与加权求和。

## 第10章 配置优化问题

正文：[01-configuration-optimization-problem.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/01-configuration-optimization-problem.tex)

- **10.1 配置空间**：定义有限状态集合$\mathcal X_i$、全局配置$\bm x\in\prod_i\mathcal X_i$与子集部分配置$\bm x_S$，分析$q^n$枚举瓶颈及二值配置与集合函数的对应。
- **10.2 局部成本函数**：从点成本与边成本出发（配图`fig:graph-dp-configuration-scopes`），推广到一般局部函数和$F(\bm x)=\sum_{a\in A}\phi_a(\bm x_{S_a})$、作用域$S_a$与$+\infty$硬约束，给出三元作用域算例（表`tab:graph-dp-ternary-tables`）。
- **10.3 耦合结构的图表示**：介绍成对依赖图、因子图、原始关系图与超图（配图`fig:graph-dp-three-representations`），以三元奇偶约束算例说明高阶约束不能拆分为成对边约束。
- **10.4 计算任务**：定义全局最小成本与最优配置、条件最小成本表$F_R(\bm x_R)$，并引出相关的可行配置计数与加权求和任务。
- **10.5 精确求解的两条途径**：以图着色与最大独立集说明一般问题的困难性，对照“利用次模性化归图割”（第11章）与“利用稀疏结构做动态规划”（第12—14章）两条精确路线。
- **10.6 本章小结**：收束统一设定并引出后续四章。

## 第11章 成对二值函数的最小化

正文：[02-pairwise-binary-minimization.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/02-pairwise-binary-minimization.tex)

- **11.1 二值成对配置问题**：将第10章模型特化为$\mathcal X_i=\{0,1\}$与有限点边成本目标（定义`def:graph-setfn-pairwise-problem`），以两顶点权衡算例（示例`ex:graph-setfn-two-vertex`、图`fig:v3-pairwise-binary-setting`、图`fig:graph-setfn-pairwise-config-table`）展示邻接耦合。
- **11.2 图割表示**：
  - **11.2.1 基本思路**：建立“源侧取$0$、汇侧取$1$”的配置—割双射（图`fig:v3-config-cut-bijection`）与三类有向弧计费机制（图`fig:v3-pairwise-cut-arc-gadgets`）。
  - **11.2.2 成对项的分解**：证明引理`lem:graph-setfn-pairwise-decomposition`，将任意$2\times2$边成本表拆为常数、单点修正项与异态项$w_{i,j}|x_i-x_j|$（图`fig:graph-setfn-pairwise-decomposition`）。
  - **11.2.3 边成本的非负条件**：导出$w_{i,j}\geq0$等价于成对次模条件（式`eq:graph-setfn-pairwise-submodular`）及边际递减含义。
  - **11.2.4 点成本负值的处理**：合并单点修正项后统一减去各点较小值$m_i$并归入全局常数$K$（式`eq:graph-setfn-shifted-objective`）。
  - **11.2.5 网络构造**：构造非负容量网络并证明割表示定理`thm:graph-setfn-cut-representation`（表`tab:graph-setfn-cut-check`）。
- **11.3 算法实现**：给出图割最小化算法`alg:graph-setfn-graph-cut`，在两顶点算例上演示建网、最大流与残量可达集读解（图`fig:graph-setfn-st-cut-construction`）。
- **11.4 算法分析**：
  - **11.4.1 正确性**：证明定理`thm:graph-setfn-alg-correctness`。
  - **11.4.2 复杂度**：分析$O(n+m)$建网及Edmonds--Karp/Dinic多项式时间复杂度。
  - **11.4.3 适用范围**：剖析非次模边成本与硬约束、全局约束、多值状态与高阶交互三道边界。
  - **11.4.4 与约束子集选择的比较**：对照卷一约束次模最大化贪心近似与本章无约束精确图割。
- **11.5 本章小结**：总结图割方法并过渡至树上动态规划。

## 第12章 树上的动态规划

正文：[03-tree-dynamic-programming.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/03-tree-dynamic-programming.tex)

- **12.1 分步最小化的基本原理**：
  - **12.1.1 固定接口拆分子问题**：以三变量三状态链说明接口变量固定后两侧解耦为独立单变量子问题。
  - **12.1.2 按接口状态汇总子问题**：对照局部贪心锁死接口的失败，说明延迟决策、按接口各状态汇总左侧并消去内部变量$x_1$（配图`fig:graph-dp-interface-options`）。
  - **12.1.3 最小值的运算规则**：分别说明无关项外提（式`eq:graph-dp-min-rule-shift`）、分步取最小（式`eq:graph-dp-min-rule-nested`）与分组取最小（式`eq:graph-dp-min-rule-separable`）三条规则及$+\infty$情形。
- **12.2 链上的动态规划**：
  - **12.2.1 问题与思路**：前缀表$D_k$递推式`eq:graph-dp-chain-recursion`与回溯表$p_k$，配接口右移推进图`fig:graph-dp-chain-interface-shift`并引出动态规划概念。
  - **12.2.2 算法实现**：算法`alg:graph-dp-chain`与四变量链追踪（表`tab:graph-dp-chain-trace`、图`fig:graph-dp-chain-recursion`）。
  - **12.2.3 算法分析**：归纳证明正确性、$O(nq^2)$复杂度与无环成对适用范围。
- **12.3 树上的动态规划**：
  - **12.3.1 问题与思路**：删边分侧与单变量消息`eq:graph-dp-tree-message`（图`fig:graph-dp-message-side`）。
  - **12.3.2 算法实现**：后序消息与前序回溯算法`alg:graph-dp-tree-messages`及五顶点树演示（表`tab:graph-dp-tree-trace`、图`fig:graph-dp-tree-messages`）。
  - **12.3.3 算法分析**：证明定理`thm:graph-dp-tree-message`、分析$O(nq^2)$复杂度与适用范围。
  - **12.3.4 各顶点的条件最小成本表**：由根向叶补发反向消息（图`fig:graph-tree-two-pass`）并以前后缀和避免$\infty-\infty$，在$O(nq^2)$内求全部顶点条件最小成本表。
- **12.4 本章小结**：收束树上递推并引出含环图变量消元。

## 第13章 一般图上的变量消元

正文：[04-variable-elimination.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/04-variable-elimination.tex)

- **13.1 从树到含环图**：
  - **13.1.1 单步变量消元**：由树上消叶推广出一般消元步`eq:graph-dp-elimination-step`与消元簇$B_i$，并在四环算例（式`eq:graph-dp-four-cycle`、表`tab:graph-dp-four-cycle-costs`、表`tab:graph-dp-four-cycle-enumeration`）上演示消去$x_1$得$\psi_1(x_2,x_4)$。
  - **13.1.2 边的填充与多变量接口**：说明消去变量在原始图上产生填充边并形成新的多变量接口（图`fig:graph-dp-cycle-interface`、图`fig:graph-dp-elimination-step`），论证多变量表不可拆分为单变量表之和，并定义消元次序、填充图与诱导宽度。
- **13.2 变量消元算法**：
  - **13.2.1 问题与思路**：全消元配合逆序回溯求全局最优，部分消元停在$R$求条件最小成本表，并指出多点查询复用的局限。
  - **13.2.2 算法实现**：算法`alg:graph-dp-variable-elimination`，在三元作用域算例上演示全消元（图`fig:graph-dp-elimination-trace`等5幅步进图、表`tab:graph-dp-elimination-trace`）并在四环算例上演示保留$R=\{1,3\}$的部分消元。
  - **13.2.3 算法分析**：建立消元不变量`eq:graph-dp-elimination-invariant`与定理`thm:graph-dp-elimination`，分析$O((|A|+n)q^{w+1})$复杂度与适用范围。
- **13.3 消元次序的选择**：
  - **13.3.1 消元次序对表规模的影响**：对比不同次序的填充边与表规模（表`tab:graph-dp-elimination-orders`、图`fig:graph-dp-elimination-orders`）。
  - **13.3.2 无填充情况下的完美消元序**：先在无填充情形定义单纯顶点、完美消元序与弦图（图`fig:graph-dp-chordal-four-cycle`），证明定理`thm:graph-dp-chordal-peo`并给出构造算法`alg:graph-dp-peo-construction`及LexBFS线性时间结论；最后以五环填充图示意（图`fig:graph-dp-filled-chordal`）阐明填充图与弦化，并证明引理`lem:graph-dp-filled-chordal-forward`与定理`thm:graph-dp-filled-chordal`。
  - **13.3.3 一般情况下的贪心选序**：定义当前度数$d_{\mathcal H}$与缺边数$f_{\mathcal H}$并先结合六顶点图（图`fig:graph-dp-min-degree-min-fill`）说明最小度与最小填充的差异，再给出算法`alg:graph-dp-greedy-order`与完整追踪（表`tab:graph-dp-greedy-order-trace`）及启发式性质。
- **13.4 本章小结**：总结变量消元与选序，过渡至一般图上的树分解。

## 第14章 一般图上的树分解

正文：[05-tree-decomposition-dp.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/05-tree-decomposition-dp.tex)

- **14.1 树分解基础**（[01-foundations.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/05-tree-decomposition-dp/01-foundations.tex)）：
  - **14.1.1 树分解的定义**：从消元簇抽象出袋与接口（图`fig:graph-dp-bags-interface`），给出定义`def:graph-dp-tree-decomposition`、梯子图示例（图`fig:graph-dp-ladder-decomposition`）、运行交集反例（图`fig:graph-dp-running-intersection`）及共享边计数核验判据。
  - **14.1.2 树分解的基本性质**：证明子树相交引理`lem:graph-dp-subtree-helly`、团容纳引理`lem:graph-dp-clique-in-bag`（图`fig:graph-dp-clique-in-bag`）与接口分隔引理`lem:graph-dp-interface-separation`（图`fig:graph-dp-interface-separation`）。
  - **14.1.3 树宽**：正式定义宽度与树宽（定义`def:graph-dp-treewidth`），以连贯段落确定无边图、树与森林、环、梯子图及完全图的精确树宽（图`fig:graph-dp-treewidth-examples`）。
  - **14.1.4 团树**：
    - **14.1.4.1 冗余子袋的收缩**：证明收缩引理`lem:graph-dp-bag-contraction`，将满足$B_s\subseteq B_t$的相邻袋合并保持树分解合法性与宽度，并得到互不包含的紧凑树分解。
    - **14.1.4.2 极大团与团树**：定义团树`def:graph-dp-clique-tree`（每个袋对应弦图的一个极大团），配六顶点弦图分叉团树图`fig:graph-dp-clique-tree-example`。
    - **14.1.4.3 消元序无关性与换根复用**：阐明给定弦化下的极大团集合与完美消元序无关，且团树支持任意换根与双向消息复用。
- **14.2 计算结构的构建**（[02-construction.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/05-tree-decomposition-dp/02-construction.tex)）：
  - **14.2.1 由消元次序构造袋树**：
    - **14.2.1.1 问题与思路**：将每个变量的消元簇连向其后续最早消去的邻居形成消元森林。
    - **14.2.1.2 算法实现**：给出算法`alg:graph-dp-order-to-decomposition`、追踪表`tab:graph-dp-decomposition-trace`与配图`fig:graph-dp-elimination-to-decomposition`。
    - **14.2.1.3 算法分析**：证明合法性与宽度定理`thm:graph-dp-elimination-decomposition`，分析复杂度并指出可能残留冗余子袋的局限。
  - **14.2.2 由弦图构造团树**：
    - **14.2.2.1 问题与思路**：由弦图提取全部极大团并按交集大小构造最大权生成树。
    - **14.2.2.2 算法实现**：给出算法`alg:graph-dp-clique-tree`与配图`fig:graph-dp-clique-tree-mst`。
    - **14.2.2.3 算法分析**：引用收缩引理`lem:graph-dp-bag-contraction`证明定理`thm:graph-dp-clique-tree-mst`，分析复杂度与弦图适用范围。
  - **14.2.3 树分解与消元次序的等价性**：给出剥叶读序反向算法`alg:graph-dp-decomposition-to-order`与四环团树换根算例，证明定理`thm:graph-dp-treewidth-induced-width`并统一树宽、最小诱导宽度与最小弦化团数减一。
- **14.3 计算结构上的最小化**（[03-computation.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/05-tree-decomposition-dp/03-computation.tex)）：
  - **14.3.1 局部项的唯一归属**：定义袋本地成本`eq:graph-dp-bag-cost`（图`fig:graph-dp-single-factor-owner`）与字典序稠密表对齐。
  - **14.3.2 全局最小成本求解**：
    - **14.3.2.1 问题与思路**：证明唯一内部变量引理`lem:graph-dp-unique-internal`并建立袋合并、接口消息、根求优与回溯公式。
    - **14.3.2.2 算法实现**：给出算法`alg:graph-dp-bag-dp`、配图`fig:graph-dp-bag-message-table`与追踪表`tab:graph-dp-four-cycle-min-messages`。
    - **14.3.2.3 算法分析**：证明定理`thm:graph-dp-bag-message`与回溯正确性，分析复杂度与适用范围。
    - **14.3.2.4 与变量消元的对应关系**：证明定理`thm:graph-dp-elimination-equals-messages`及团树收缩多变量合并等价性。
  - **14.3.3 指定变量集的条件最小成本查询**：保留集$R$补团选根及根袋部分消元（图`fig:graph-dp-retained-query`、表`tab:graph-dp-four-cycle-retained`）。
  - **14.3.4 全部顶点的条件最小成本表**：沿袋树发送向上、向下两遍消息并配合前后缀和，在$O((|A|+N)q^{w+1})$内一次求得全部袋与顶点的条件最小成本表。
- **14.4 计算结构上的计数与求和**（[04-aggregation.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/05-tree-decomposition-dp/04-aggregation.tex)）：
  - **14.4.1 计数**：在变量消元与袋树递推中以“相乘+求和”求可行配置总数，交代孤立变量与独立分量相乘（图`fig:graph-dp-count-product`）。
  - **14.4.2 加权求和**：非负局部权重乘积总和与条件累计表，并在三元作用域算例上对照三种任务（表`tab:graph-dp-weights`、表`tab:graph-dp-three-aggregations`）。
  - **14.4.3 交换半环的统一解释**：以分配律统一解释优化、计数、加权求和与布尔可满足性。
  - **14.4.4 混合汇总的顺序限制**：配图`fig:graph-dp-mixed-aggregation`说明求和与取最小混用时不可任意换序。
- **14.5 计算代价分析**（[05-cost.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/05-tree-decomposition-dp/05-cost.tex)）：
  - **14.5.1 状态表的规模**：交代四类表格规模，对比异构状态乘积与$q^{w+1}$上界（图`fig:graph-dp-table-size`）。
  - **14.5.2 时间复杂度**：推导单遍向上求值（式`eq:graph-dp-upward-time`），概括配置恢复、保留集查询、两遍前后缀和消息、结构构建分摊及计数位宽与对数域稳定化。
  - **14.5.3 存储复杂度**：分析流式内部枚举降阶、消息存活前沿（式`eq:graph-dp-frontier-space`、图`fig:graph-dp-message-frontier`）及回溯表与条件查询（含$B_r\supsetneq R$时的根回溯表$b_r$）常驻空间（式`eq:graph-dp-backtrack-space`）。
  - **14.5.4 中间结果的保留策略**：按保留程度递减系统比较全部缓存、部分缓存（式`eq:graph-dp-local-recompute`、`eq:graph-dp-recompute-cost`与检查点分段重算）、用后释放与按需重算四种策略，并附对照表`tab:graph-dp-retention-strategies`。
- **14.6 本章小结**（[06-summary.tex](../../../tex/03-graphs/03-local-functions-and-dynamic-programming/05-tree-decomposition-dp/06-summary.tex)）：收束第三部分并过渡至第四部分《图的矩阵与谱》。
