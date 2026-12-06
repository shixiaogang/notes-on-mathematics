# 卷三《图》第二部分：图上的组合优化

所属：卷三《图》第二部分“图上的组合优化”，本卷第4—9章。正文入口：[volume.tex](../../../tex/03-graphs/volume.tex) → [part.tex](../../../tex/03-graphs/02-combinatorial-optimization/part.tex)。以下按实际正文顺序记录内容提要。

## 部分主线

本部分在有限图上给边配上长度、造价、容量或成本，从满足结构要求的众多候选中选出数值最好者。第4章求单源与全源最短路，第5章求最小生成树并由图拟阵刻画排序贪心精确最优的条件，第6章求最大流与最小割并导出Menger定理，第7章将二部图匹配化为单位容量最大流并导出König定理与Hall婚姻定理，第8章加入成本研究指派问题（可行标号、KM与Auction），第9章在一般容量与供需下最小化费用并统一最大流、匹配与指派。各核心算法统一按“问题与思路 / 算法实现（含执行过程） / 算法分析（正确性→复杂度→适用范围）”组织，并在各章末尾作方法比较与本章小结。

部分导读（`\BookPartGuide`，不计入章数）：

1. 回顾第一部分只问连接是否存在，以交通网络上的最短路线、最低造价连通线路和最大输送量说明本部分选择对象与边权含义。
2. 说明第4、5章的分工：最短路建立距离标签与松弛基础并展开单源与全源算法；最小生成树靠割性质与非树边条件，由图拟阵回扣精确贪心条件。
3. 说明第6章的定位：最大流建立残量网络、最大流最小割定理与Menger定理，除支撑后续配对问题对偶分析外，最小$s$--$t$割还在第三部分用于精确求解次模成对二值配置优化。
4. 说明第7—9章的分工：二部图匹配导出König与Hall定理及增广算法；指派引入可行标号与价格支撑KM与Auction；最小费用流由无负环与节点势统一前文流与配对问题。
5. 交代依赖（第1章路径、树与割，第2章广度优先遍历与拓扑序，第3章并查集）、规模记号$n=|V|$、$m$（无向边数）、$a$（有向弧数）及两条阅读主线（结构最优性条件；算法前提条件与运行时间的区分）。

## 第4章 最短路

正文入口：[`01-shortest-paths.tex`](../../../tex/03-graphs/02-combinatorial-optimization/01-shortest-paths.tex)，章内输入[`01-foundations.tex`](../../../tex/03-graphs/02-combinatorial-optimization/01-shortest-paths/01-foundations.tex)、[`02-single-source.tex`](../../../tex/03-graphs/02-combinatorial-optimization/01-shortest-paths/02-single-source.tex)、[`03-all-pairs.tex`](../../../tex/03-graphs/02-combinatorial-optimization/01-shortest-paths/03-all-pairs.tex)、[`04-summary.tex`](../../../tex/03-graphs/02-combinatorial-optimization/01-shortest-paths/04-summary.tex)。全章统一记顶点数$n=|V|$、有向弧数$a=|E|$。

### 4.1 最短路问题
- **4.1.1 问题的定义**：以全体有限行走成本的下确界定义最短路距离（`def:graph-opt-shortest-path`），区分单源与全源最短路，并以`\paragraph{编辑距离}`演示状态图建模（配图`fig:graph-opt-edit-distance-dag`与表`tab:graph-opt-edit-distance`）。
- **4.1.2 问题的三类结果**：建立定理`thm:graph-opt-distance-trichotomy`区分不可达（$+\infty$）、受可达负环影响（$-\infty$）与有限简单路径达到三类结果（配图`fig:graph-opt-distance-outcomes`），说明全源无$-\infty$当且仅当全图无负环，并以`\paragraph{无向图中的负边}`说明双向弧转换的限制。
- **4.1.3 松弛操作**：定义距离标签、前驱指针与逐弧松弛（配图`fig:graph-opt-relaxation`），以`\paragraph{上界不变量}`归纳证明有限标签总有实际行走见证。
- **4.1.4 最优性条件**：以`\paragraph{单源最短路}`（`thm:graph-opt-optimality`）与`\paragraph{全源最短路}`（`thm:graph-opt-apsp-optimality`）证明上界见证加逐弧三角不等式刻画最优距离，并补充含可达负环时对$-\infty$集合$N$的出弧封闭检验条件；以`\paragraph{局部不动点方程的局限}`用零权环反例说明路线见证的必要性；以`\paragraph{路线恢复}`证明单份前驱数组在标签稳定后于有限距离顶点上无环且回溯得最短路树。

### 4.2 单源最短路
- **4.2.1 有向无环图上的最短路**：
  - **4.2.1.1 问题与思路**：利用拓扑序使每个顶点的入弧先全部松弛完毕。
  - **4.2.1.2 算法实现**：给出算法框`alg:graph-opt-dag-shortest-path`与`\paragraph{执行过程}`（配图`fig:graph-opt-dag-labels`）。
  - **4.2.1.3 算法分析**：按`\paragraph{正确性}`→`\paragraph{复杂度}`$O(n+a)$（回扣编辑距离）→`\paragraph{适用范围}`（允许负权但不能有环）展开。
- **4.2.2 Bellman--Ford算法**：
  - **4.2.2.1 问题与思路**：同步按弧数逐轮扫描全部弧以逼近最短路径。
  - **4.2.2.2 算法实现**：给出同步递推、算法框`alg:graph-opt-bellman-ford`、就地更新说明与`\paragraph{执行过程}`（配四轮内联图及表`tab:graph-opt-bellman-ford-rounds`、`tab:graph-opt-bellman-ford-negative`）。
  - **4.2.2.3 算法分析**：按`\paragraph{正确性}`（引理`lem:graph-opt-bellman-ford-k-arcs`与三类结果判定定理`thm:graph-opt-bellman-ford-negative-cycles`）→`\paragraph{复杂度}`（就地$O(n+na)$与同步$O(n(n+a))$）→`\paragraph{适用范围}`（任意有环图与负权，并说明显式提取负环需前驱回退）展开。
- **4.2.3 Dijkstra算法**：
  - **4.2.3.1 问题与思路**：非负边权下最小未定标签已不可能再被改小，可永久确定。
  - **4.2.3.2 算法实现**：说明状态与单步操作、算法框`alg:graph-opt-dijkstra`与`\paragraph{执行过程}`（配四步内联图与表`tab:graph-opt-dijkstra-trace`）。
  - **4.2.3.3 算法分析**：按`\paragraph{正确性}`（定理`thm:graph-opt-dijkstra`）→`\paragraph{复杂度}`（二叉堆$O((n+a)\log n)$与数组$O(n^2+a)$）→`\paragraph{适用范围}`（三弧负边反例图`fig:graph-opt-dijkstra-counterexample`）展开。
- **4.2.4 方法比较**：表`tab:graph-opt-shortest-path-methods`汇总三种算法，区分允许负边与存在负环。

### 4.3 全源最短路
- **4.3.1 全源最短路问题**：定义距离矩阵与前驱矩阵，对比$n$次Dijkstra与$n$次Bellman--Ford（$O(n^2+n^2a)$），引出Floyd--Warshall与Johnson两条路线。
- **4.3.2 Floyd--Warshall算法**：
  - **4.3.2.1 问题与思路**：分析按弧数归纳的局限，转为按中间顶点编号归纳，给出状态转移方程与图`fig:floyd-warshall-case-split`。
  - **4.3.2.2 算法实现**：给出就地矩阵更新与负对角线检测、算法框`alg:floyd-warshall`与`\paragraph{执行过程}`（配四点图`fig:floyd-warshall-example`）。
  - **4.3.2.3 算法分析**：按`\paragraph{正确性}`（定理`thm:floyd-warshall-correctness`与循环次序说明）→`\paragraph{复杂度}`（$\Theta(n^3)$时间、$\Theta(n^2)$空间）→`\paragraph{适用范围}`（稠密图与矩阵输入）展开。
- **4.3.3 Johnson算法**：
  - **4.3.3.1 问题与思路**：以全局平移反例图`fig:johnson-naive-shift`引出势函数裂项相消与超级源点Bellman--Ford构造非负势。
  - **4.3.3.2 算法实现**：给出两步预处理与$n$次Dijkstra还原、算法框`alg:johnson-apsp`与`\paragraph{执行过程}`（配图`fig:johnson-reweighting`）。
  - **4.3.3.3 算法分析**：按`\paragraph{正确性}`（定理`thm:johnson-correctness`）→`\paragraph{复杂度}`（$O(na+n^2\log n)$）→`\paragraph{适用范围}`（含负权弧的稀疏图）展开。
- **4.3.4 方法比较**：表`tab:apsp-methods-comparison`对比四种全源求解方案。

### 4.4 本章小结
总结单源与全源最短路的共同基础、五种核心算法的分工，并引向第5章最小生成树与第8、9章的标号和节点势。

## 第5章 最小生成树

正文入口：[`02-minimum-spanning-tree.tex`](../../../tex/03-graphs/02-combinatorial-optimization/02-minimum-spanning-tree.tex)。

- **5.1 最小生成树问题**：定义最小生成树（`def:graph-opt-mst`），以`\paragraph{与最短路树的区别}`（配图`fig:graph-opt-mst-vs-spt`）及`\paragraph{非连通、负权与平局}`说明问题边界。
- **5.2 割性质与最优性条件**：定义割与轻边，证明割性质（`lem:graph-opt-cut-property`，配图`fig:graph-opt-cut-exchange`）并说明安全不等于必选；随后证明从整棵树刻画全局最优的非树边条件（`thm:graph-opt-mst-cycle-certificate`）。
- **5.3 Kruskal算法**：
  - **5.3.1 问题与思路**：按边权全局升序扫描并借并查集避免成环。
  - **5.3.2 算法实现**：给出算法框`alg:graph-opt-kruskal`与`\paragraph{执行过程}`（配表`tab:graph-opt-kruskal-trace`、图`fig:graph-opt-kruskal-steps`）。
  - **5.3.3 算法分析**：按`\paragraph{正确性}`→`\paragraph{复杂度}`$O(n+m\log n)$→`\paragraph{适用范围}`（任意边权与非连通最小生成森林）展开。
- **5.4 Prim算法**：
  - **5.4.1 问题与思路**：维护单棵生长树与各外部顶点的最小接入边键。
  - **5.4.2 算法实现**：给出算法框`alg:graph-opt-prim`与`\paragraph{执行过程}`（配图`fig:graph-opt-prim-steps`、表`tab:graph-opt-prim-trace`及换起点例）。
  - **5.4.3 算法分析**：按`\paragraph{正确性}`→`\paragraph{复杂度}`（$O(n^2+m)$与$O((n+m)\log n)$）→`\paragraph{适用范围}`（负权与非连通分量重启）展开。
- **5.5 图拟阵**：回顾卷一拟阵与Rado–Edmonds定理，证明无向图森林族构成图拟阵（`thm:graphic-matroid`），并对比无向图匹配与有向树形图为何是双拟阵交。
- **5.6 方法比较**：按稠密程度、边表与邻接矩阵及非连通图比较Kruskal与Prim。
- **5.7 本章小结**：总结割性质、非树边条件、两种算法及图拟阵，引向第6章最大流。

## 第6章 最大流与最小割

正文入口：[`03-max-flow-min-cut.tex`](../../../tex/03-graphs/02-combinatorial-optimization/03-max-flow-min-cut.tex)。

- **6.1 流、容量与割**：定义流网络、流与流值（`def:graph-opt-flow`）及$s$--$t$割容量，证明弱对偶引理`lem:graph-opt-weak-duality`（配图`fig:graph-flow-cut-cancellation`与`fig:graph-opt-flow-network-cut`）。
- **6.2 残量网络与增广**：以单位容量网络说明撤回旧流量的必要性，定义残量网络（图`fig:graph-opt-residual-arc`、`fig:graph-opt-undo-flow`）、增广路径与瓶颈容量，证明可行性引理`lem:graph-opt-augment`、给出Ford–Fulkerson框架（`alg:graph-opt-ford-fulkerson`）、整数容量有限终止定理`thm:graph-opt-integer-termination`、增广路径判据`thm:graph-opt-augmenting-path`（图`fig:graph-opt-max-flow-certificate`）及成对残量边表示。
- **6.3 Edmonds--Karp算法**：
  - **6.3.1 问题与思路**：每次选择弧数最少的增广路（配图`fig:graph-opt-edmonds-karp-choice`）。
  - **6.3.2 算法实现**：给出算法框`alg:graph-opt-edmonds-karp`与`\paragraph{执行过程}`（配表`tab:graph-opt-edmonds-karp-trace`）。
  - **6.3.3 算法分析**：按`\paragraph{正确性}`（层数单调引理`lem:graph-opt-levels-monotone`、$na$次增广定理`thm:graph-opt-edmonds-karp`与最大流最小割定理`thm:graph-opt-max-flow-min-cut`）→`\paragraph{复杂度}`$O(na^2)$→`\paragraph{适用范围}`（任意有限非负实容量）展开。
- **6.4 Dinic算法**：
  - **6.4.1 问题与思路**：构造分层网络并一次推送阻塞流（`def:graph-opt-blocking-flow`，配图`fig:graph-opt-dinic-phases`）。
  - **6.4.2 算法实现**：引入当前弧指针与递归推送，给出算法框`alg:graph-opt-dinic`与`\paragraph{执行过程}`。
  - **6.4.3 算法分析**：按`\paragraph{正确性}`（阶段距离严格增加引理`lem:graph-opt-dinic-distance`）→`\paragraph{复杂度}`（定理`thm:graph-opt-dinic`给出$O(n^2a)$）→`\paragraph{适用范围}`（依赖当前弧指针）展开。
- **6.5 割与不相交路径的对偶**：分别以`\paragraph{边不相交路径与最小边割}`和`\paragraph{点不相交路径、拆点网络与最小点分隔集}`（配图`fig:menger-vertex-splitting`）证明边不相交与点不相交Menger定理（`thm:menger-edge`、`thm:menger-vertex`）。
- **6.6 方法比较**：比较Edmonds--Karp与Dinic算法，并说明最小割不唯一时残量可达集给出包含最小的源侧。
- **6.7 本章小结**：总结流割对偶、两种算法与Menger定理，引向第7章二部图匹配、第9章最小费用流及第三部分成对二值函数的最小化。

## 第7章 二部图匹配

正文入口：[`04-bipartite-matching.tex`](../../../tex/03-graphs/02-combinatorial-optimization/04-bipartite-matching.tex)。

- **7.1 二部图匹配问题**：定义二部图与匹配、最大匹配、完美匹配、极大匹配（`def:graph-opt-matching`），以小例图`fig:graph-opt-match-maximal-maximum`区分极大与最大匹配。
- **7.2 匹配与最大流的对应**：构造单位容量网络（图`fig:graph-opt-match-flow-network`），定义交替路径与增广路径，证明翻转引理`lem:graph-opt-match-flip`与增广路径判据`thm:graph-opt-match-augmenting`。
- **7.3 König定理与Hall婚姻定理**：将中间弧容量设为$n+1$建立小容量割与顶点覆盖的保值双射，证明König定理（`thm:konig-bipartite`），进而证明Hall婚姻定理（`thm:hall-marriage`）并给出亏损公式（配图`fig:konig-hall-duality`）。
- **7.4 匈牙利算法**：
  - **7.4.1 问题与思路**：通过交替让位链为左侧未配顶点腾出空位（配图`fig:graph-opt-match-augment`）。
  - **7.4.2 算法实现**：维护双侧伙伴与时间戳，给出算法框`alg:graph-opt-augmenting-matching`与`\paragraph{执行过程}`（配表`tab:graph-opt-match-trace`及失败搜索边界图`fig:graph-matching-search-barrier`）。
  - **7.4.3 算法分析**：按`\paragraph{正确性}`→`\paragraph{复杂度}`$O(n+pm)$→`\paragraph{适用范围}`（依赖二部划分）展开。
- **7.5 分层增广与方法比较**：介绍Hopcroft--Karp分层阻塞流机制与$O(n+m\sqrt n)$时间界，比较直接流归约、匈牙利算法与Hopcroft--Karp算法。
- **7.6 本章小结**：总结无权二部图匹配的对偶定理与增广算法，引向第8章带成本的指派问题。

## 第8章 指派与带权二部图匹配

正文入口：[`05-assignment.tex`](../../../tex/03-graphs/02-combinatorial-optimization/05-assignment.tex)。

- **8.1 指派问题**：定义$r$阶二部图最小权完美匹配（`def:graph-opt-assignment`），区分指派与一般最大权匹配。
- **8.2 可行标号与最优性条件**：定义可行标号、剩余量、紧边与相等子图，证明共同下界与紧边指派最优性定理`thm:graph-opt-tight-assignment`。
- **8.3 KM算法**：
  - **8.3.1 问题与思路**：以$2\times2$算例与交替树说明紧边扩充（配图`fig:graph-opt-km`）。
  - **8.3.2 算法实现**：给出标号初始化、松弛量增量维护、算法框`alg:graph-opt-hungarian`与`\paragraph{执行过程}`（配表`tab:graph-opt-hungarian-trace`）。
  - **8.3.3 算法分析**：按`\paragraph{正确性}`（调标引理与图`fig:graph-km-slack-blocks`）→`\paragraph{复杂度}`$O(r^3)$→`\paragraph{适用范围}`（负成本、禁配、矩形补零与未配对惩罚归约）展开。
- **8.4 Auction算法**：
  - **8.4.1 问题与思路**：引入物品价格与涨价公式的拍卖竞价机制（配图`fig:graph-opt-auction`）。
  - **8.4.2 算法实现**：维护价格、持有者与未指派队列，给出算法框`alg:graph-opt-auction`与`\paragraph{执行过程}`（配表`tab:graph-opt-auction-trace`）。
  - **8.4.3 算法分析**：按`\paragraph{正确性}`（$\varepsilon$互补松弛`def:graph-opt-eps-cs`、误差界定理`thm:graph-opt-auction`与出价次数界）→`\paragraph{复杂度}`（$O(r^2+rB)$与$\varepsilon$缩放）→`\paragraph{适用范围}`（完整矩阵前提、禁配可行性检查、单选项固定与浮点精度）展开。
- **8.5 方法比较**：比较KM与Auction的机制、保证与开销，指出标号与价格的对偶转化并引出第9章节点势。
- **8.6 本章小结**：总结可行标号、KM、Auction与模型归约，引向第9章最小费用流。

## 第9章 最小费用流

正文入口：[`06-min-cost-flow.tex`](../../../tex/03-graphs/02-combinatorial-optimization/06-min-cost-flow.tex)。

- **9.1 最小费用流问题**：定义供需、上下界与单位费用模型（`def:graph-opt-min-cost-flow`，配图`fig:graph-opt-mcf-network`），说明供需平衡必要性、下界平移（图`fig:graph-opt-mcf-lower-bound`）、循环流与最小费用最大流。
- **9.2 费用残量网络与最优性条件**：建立费用残量网络（图`fig:graph-opt-mcf-residual-cycle`），证明负费用环判据`thm:graph-opt-negative-cycle`，引入节点势与约化费用（图`fig:graph-opt-mcf-potentials`）并证明逐弧互补松弛最优性定理`thm:graph-opt-potential-certificate`。
- **9.3 网络单纯形法**：
  - **9.3.1 问题与思路**：利用树基与基本环在界内打环降低费用（配图`fig:graph-opt-ns-why-tree`与`fig:graph-opt-ns-loop`）。
  - **9.3.2 算法实现**：给出树基与势记录表`tab:graph-opt-ns-state`、两阶段人工根初始化图`fig:graph-opt-ns-artificial-start`、单轮换基与词典序防退化、算法框`alg:graph-opt-network-simplex`与`\paragraph{执行过程}`（配图`fig:graph-opt-ns-pivots`与`fig:graph-opt-ns-degenerate`）。
  - **9.3.3 算法分析**：按`\paragraph{正确性}`（树流唯一、词典序非退化证明与定理`thm:graph-opt-network-simplex`）→`\paragraph{复杂度}`（单轮$O(n+a)$与实现加速）→`\paragraph{适用范围}`（无穷容量无界判定、下界还原与浮点容差）展开。
- **9.4 最大流、匹配与指派的统一表示**：将最大流、二部最大匹配与指派统一编码为最小费用流或循环流（配图`fig:graph-opt-problem-relations`），说明统一表示与专门算法的关系。
- **9.5 其他求解方法与方法比较**：以`\paragraph{负环消去}`、`\paragraph{逐次最短路}`、`\paragraph{费用缩放}`与`\paragraph{方法比较}`梳理其他三条残量/势路线并与网络单纯形法作比较。
- **9.6 本章小结**：总结第9章最小费用流的建模、最优性条件与求解算法，自然过渡到第三部分《图上的动态规划》。
