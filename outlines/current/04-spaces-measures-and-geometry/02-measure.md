# 卷4《函数空间与流形》：测度大纲

所属：卷四《函数空间与流形》第二部分“测度”（第6—10章）。卷入口：[volume.tex](../../../tex/04-spaces-measures-and-geometry/volume.tex)；部分入口：[part.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/part.tex)。以下按 `volume.tex → part.tex → 章 → 节 → 小节 → paragraph` 的实际层级记录当前正文；章号在卷内连续，本部分为第6—10章。目标结构依据[十卷计划的本部分细纲](../../../plans/ten-volume-migration/04-spaces-measures-and-geometry/02-measure.md)。

## 部分主线与导读

部分主线：本部分从集合的大小重新建立积分，再用积分研究局部平均、弱导数以及测度之间的关系。第6章规定可测集合族、以可数可加性定义测度，构造Lebesgue测度等例子，处理有符号测度的分解，并建立可测映射、可测函数与简单函数逼近；第7章由简单函数的加权和定义实值与复值Lebesgue积分，比较经典积分，证明极限定理、Fubini–Tonelli、Lebesgue微分定理与含参积分的条件；第8章在欧氏开集上用卷积磨光构造光滑逼近，再用测试函数的积分恒等式定义弱导数并研究其性质；第9章比较测度的零测集关系，建立Radon–Nikodym密度与Lebesgue分解、换测度规则和密度计算；第10章研究质量沿可测映射的转移，建立推前测度的积分恒等式，并在目标参考测度下讨论坐标换元、分支累计与坐标投影。函数空间的范数、完备性与嵌入留到第三部分。

部分导读（`\BookPartGuide`）的自然段：

1. 以区间长度与有限集计数为对照，指出许多需要测量的集合不是区间的有限并，黎曼积分要求有限分割逼近、难以处理极限与积分交换；说明本部分从集合的大小重新建立积分，再研究局部平均、弱导数与测度关系。

2. 说明前两章的分工：第6章规定可测集合、以可数可加性定义测度、构造Lebesgue测度并引入可测函数与简单函数逼近；第7章由简单函数加权和定义Lebesgue积分，证明单调收敛、控制收敛与Fubini–Tonelli等换序定理，并联系经典积分、微积分基本定理与含参积分。

3. 说明后三章怎样使用这些工具：第8章用卷积做局部平均构造光滑逼近并定义弱导数，第9章研究一个测度何时能写成另一个测度的加权积分，第10章研究质量沿可测映射的转移以及目标空间积分怎样回到原空间。

4. 提示全部分区分“处处”与“几乎处处”、可测与可积、存在密度与可以计算密度，并说明函数空间的范数、完备性与嵌入属于第三部分。

## 第6章 测度

正文入口：[01-measure.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure.tex)，章内依次输入[01-size-and-additivity.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/01-size-and-additivity.tex)、[02-measure-spaces.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/02-measure-spaces.tex)、[03-construction.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/03-construction.tex)、[04-signed-measures.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/04-signed-measures.tex)、[05-measurable-maps.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/05-measurable-maps.tex)、[06-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/06-summary.tex)。

章职责与主线：本章把“分开测量、合起来相加”的规则从有限分割推广到可数分割。先由计数、长度、体积与Jordan测量提取有限可加性，并用有理点集说明有限覆盖的局限，提出对可数运算封闭的集合族与可数可加性两项要求；再分别用$\sigma$代数与测度落实这两项要求，并讨论零测集与完备化；随后由外测度、Carathéodory判据与延拓定理构造Lebesgue测度和Stieltjes测度，区分延拓的存在与唯一；然后允许测度取正负值，建立Hahn分解、Jordan分解与全变差；最后用原像定义可测映射与可测函数，证明运算与可数极限保持可测性，并构造非负可测函数的递增简单函数逼近，为第7章的积分准备对象。本章不使用积分，测度之间的比较与密度留到第9章，推前测度留到第10章。

1. 章首第一段以数元素、量长度、称重量三种“这一部分有多大”的问题进入，提炼出不交相加这条共同规则，作为全章要推广的对象。

2. 第二段转向困难：以区间中的有理点和反复挖去中间三分之一后的点集为例，指出只用有限个区间逼近时，这些集合的大小得不到可靠回答，由此引出全章的问题。

3. 第三段说明本章把相加规则推广到可数分割，并交代前三节的衔接：6.1提出可数可加的要求，6.2分开建立可测集合、测度的定义与基本性质及完备化，6.3按“预测度$\to$外测度$\to$测度延拓”构造Lebesgue测度、Stieltjes测度并进一步处理允许负值的有符号测度。

4. 第四段说明6.4节转向可测空间上的函数：用原像定义可测映射与可测函数，证明常见运算与可数极限保持可测性，并用简单函数从下方逼近非负可测函数，作为第7章定义积分的出发点。

5. 第五段划定范围：本章只用集合运算、可数性与级数，不使用积分；测度之间的比较留到第9章，沿映射转移质量留到第10章。

### 6.1 集合大小与可加性

正文：[01-size-and-additivity.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/01-size-and-additivity.tex)

1. 第一段提出本节要解决的问题：怎样给空间中形状各异的子集赋予合理的大小，并保持“拆成不交的几块分别测量、再合起来相加”的基本规则。

2. 第二段交代三步推进路线：6.1.1直接规定有限集计数、区间长度、高维矩形体积及有限不交矩形并的体积，提炼有限可加性；6.1.2针对无法由有限个矩形精确拼出的弯曲区域，从内外矩形夹逼的直觉例子引出Jordan测量；6.1.3分析Jordan测量在稠密点集与可数运算下的局限，引出建立测度空间的两项要求。

#### 6.1.1 计数、长度与体积

1. 指出最基本的测量对象包括离散有限点集与连续区间、矩形，先分别规定大小，再考察有限不交拼接的规则。

###### paragraph：计数与加权计数

1. 对有限集合用元素个数$\#A$计数，依据“不交合并时每个元素恰被数一次”得到$\#(A\cup B)=\#A+\#B$，这是最基本的不交相加规则。

2. 给每点配非负权重$w_x$，定义$w(A)=\sum_{x\in A}w_x$，说明权重全为$1$时回到计数、不同权重可表示质量或频率，而上一段的相加规则仍然保持。

3. 用配图`fig:meas-count-length`(a)的五点例子（权重$0.5,1,2,0.5,1$，分组$A=\{1,2,3\}$、$B=\{4,5\}$）计算$5=3+2$与$5=3.5+1.5$，得到两种大小数值可不同、规则相同的认识，并转向无法逐个数的区间。

###### paragraph：区间长度

1. 指出区间含无限多个点、无法逐个计数，于是不论端点开闭，规定端点为$a\leq b$的有界区间长度为$\ell(I)=b-a$，并说明$a=b$时退化为单点集或空集，长度为$0$。

2. 以任意两个非退化区间都与$\mathbb R$等势（回指卷一“基数”章）对比$[0,1]$与$[0,2]$长度不同，说明长度不是计数的推广，谈论无限集合的大小前须先说明所用赋值。

###### paragraph：矩形体积

1. 从实轴进入$\mathbb R^d$，将各边与坐标轴平行的矩形$R=I_1\times\cdots\times I_d$的体积定义为各边区间长度之积$\lvert R\rvert=\ell(I_1)\cdots\ell(I_d)$。

2. 说明$d=1$回到长度、$d=2$为长乘宽的面积，以及任一坐标方向退化为单点时乘积体积为$0$（如平面水平线段）。

###### paragraph：有限个不交矩形的体积

1. 对有限个两两不交矩形之并规定体积为各矩形体积之和，指出同一集合有多种拆法，所以这一定义首先要证明结果与拆法无关。

2. 先处理一维：区间被切点分开后，小区间长度之和逐项相消，等于$b-a$，得到切开区间不改变长度的基本事实。

3. 对两种拆法取全部端点组成共同细分，由上一段知每种拆法的长度和都等于全体细分小区间的长度和，从而一维情形与拆法无关。

4. 把论证推广到$d$维：在每个坐标方向取全部边的端点得到网格，依据乘积对每个因子的切分可加，得到两种拆法总体积相同。

5. 用配图`fig:meas-count-length`(b)中$E=[0,2)\cup[3,4)$的两种拆法逐项计算，长度和都是$3$，并读出共同细分的切点，使前面的抽象论证有具体的算例对应。

6. 配图`fig:meas-count-length`：(a)用圆的大小表示五个点的权重并分成$A$、$B$两组，(b)画出同一集合的两种不交分割与共同细分的虚线，把计数、加权计数和长度放在同一条相加规则下比较。

7. 小结本小节已解决有限个不交矩形精确拼出的集合体积，指出圆盘、抛物线下方区域等弯曲图形无法由有限个平直矩形精确拼出，由此自然引出下一小节的内外逼近。

#### 6.1.2 Jordan测量

1. 明确本小节要解决的问题：当有界集合$E\subseteq\mathbb R^d$不能写成有限个矩形的并时，怎样只利用6.1.1节已有的有限矩形体积来确定$E$的大小。

2. 以抛物线下方区域$E=\{0\leq x\leq1,\,0\leq y\leq x^2\}$为例，将底边$n$等分，在每段上分别放置完全落在内部的矮矩形和从外部盖住图形的高矩形。

3. 算出内部$n$个矩形面积和$\lvert P_n\rvert=\tfrac13-\tfrac1{2n}+\tfrac1{6n^2}$与外部$n$个矩形面积和$\lvert Q_n\rvert=\tfrac13+\tfrac1{2n}+\tfrac1{6n^2}$，说明两者之差$1/n$来自跨在边界上的小方框，$n\to\infty$时内外两侧共同夹出面积$1/3$，并与圆盘铺细方格网及卷二区域积分方法相联系。

###### paragraph：内外逼近

1. 将有限个有界矩形的并定义为初等集合，说明它总能切成有限个不交矩形之并，因而体积有明确定义。

2. 由$Q\setminus P$仍是初等集合推出初等集合的体积对包含关系单调，说明任何内部初等集合体积都不超过任何外部初等集合体积，为上下确界夹逼提供依据。

3. 定义（Jordan测量）`def:meas-jordan`：用内部初等集合体积的上确界与外部初等集合体积的下确界定义内、外测量（式`eq:meas-jordan-content`），两者相等时称集合Jordan可测。

4. 由内部集合含于外部集合得$J_*(E)\leq J^*(E)$，解释Jordan可测就是从内撑大和从外收紧能夹到同一个数。

###### paragraph：边界判据

1. 由内外逼近之差盖住边界$\partial E$，引用卷二已证的判据：有界集合Jordan可测当且仅当边界能被有限个总体积任意小的矩形覆盖（$J^*(\partial E)=0$）。

2. 用细网格解释内、外逼近之差恰为与边界相交的小块，说明圆盘、多边形和曲边梯形等边界分段光滑的集合满足判据。

###### paragraph：可测的无限点集

1. 引出含无限多个点的离散集合示例，对$E=\{1/n:n\geq1\}$由不含非退化区间算出内测量为$0$。

2. 用一个区间$[0,1/N]$兜住尾部、$N-1$个小区间盖住前$N-1$个点，估计外部长度并令$N\to\infty$、$\varepsilon\to0$得$J^*(E)=0$，从而$J(E)=0$。

3. 区分元素个数无限与每次逼近所用区间个数有限，指出该例能成功的条件是无限多个点只在$0$一处聚集。

#### 6.1.3 Jordan测量的局限

1. 指出Jordan测量只允许用有限个矩形逼近，当点或空隙在区域内稠密分布时便无法把集合与空隙分开，并工整概括三个方面的局限：有限覆盖无法测量稠密集，对可数并不封闭，可数拆分无法相加。

###### paragraph：有限覆盖无法测量稠密集

1. 取$E=\mathbb Q\cap[0,1]$，由任何非退化区间都含无理数，推出含于$E$的初等集合只能由有限个单点组成，得$J_*(E)=0$。

2. 设外部初等集合由有限个区间组成，取闭包后得含$E$的闭集，由$E$在$[0,1]$中稠密推出它必含$[0,1]$，从而外部体积不小于$1$，得$J^*(E)=1$。

3. 由内外测量不相等及边界$\partial E=[0,1]$得出$E$不Jordan可测，指出症结在于只许用有限个区间，不得不把中间的无理数一并盖住。

4. 把有理点排成一列，给第$k$个点分配长度$\varepsilon2^{-k}$的开区间，由几何级数得总长度为$\varepsilon$，说明放宽为可数个区间后局面完全改变。

5. 结合配图`fig:meas-jordan-rationals`对比两种覆盖：有限覆盖必须铺满$[0,1]$，可数覆盖越排越短、总长任意小，得出在可数覆盖之下有理点集的大小应为零。

6. 配图`fig:meas-jordan-rationals`：(a)画有限个区间铺满$[0,1]$，(b)取$\varepsilon=0.4$画以$q_1,\dots,q_5$为中心、长度依次减半的区间，展示两种覆盖的差别。

###### paragraph：对可数并不封闭

1. 指出每个单点$\{q_k\}$及有限集$E_n=\{q_1,\dots,q_n\}$都Jordan可测且测量为$0$。

2. 说明它们的可数并$E=\bigcup_{k\geq1}\{q_k\}=\bigcup_{n\geq1}E_n$却不再Jordan可测，症结在于Jordan可测集族只对有限次集合运算封闭、对可数并与可数交不封闭，因而必须要求允许测量的集合族对补集和可数并封闭。

###### paragraph：可数拆分无法相加

1. 把$[0,1)$按中点依次切成长度减半的可数段，说明有限可加性推不出可数无穷项的级数求和；并在$E=\bigcup_{k\geq1}\{q_k\}$上对比$\sum_{k\geq1}J^*(\{q_k\})=0$与$J^*(E)=1$，指出可数拆分下的相加直接失效。

2. 以$[0,1]$是不可数个长度为$0$的单点之并说明相加规则不能越过“可数”推广到不可数拆分，从而确定应当把可加性准确推广到可数次不交拆分。

3. 对照三项局限总结新的测量体系所需的两项基本要求（集合族对补集和可数并封闭、可数不交拆分下可加），说明第一项只规定封闭性而不假定所有子集可测，并交代6.2节与6.3节的分工。

### 6.2 测度空间

正文：[02-measure-spaces.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/02-measure-spaces.tex)

1. 第一段承接上一节，指出两项要求分别针对“哪些集合允许测量”和“怎样赋予大小”两个对象，所以本节把它们分开建立。

2. 第二段交代顺序：先用$\sigma$代数规定哪些子集属于可测集合并得到Borel集，再定义测度，随后逐条推导比较集合大小、估计重叠集合并及对单调集合列取极限的基本性质，最后讨论零测集与完备化。

#### 6.2.1 可测集合

1. 在四点集合上比较全部子集与只区分$\{1,2\}$、$\{3,4\}$的四个集合，说明底集相同的集合族区分能力可以不同，单点在后一种清单下无法单独测量。

2. 把集合族类比为“允许提问的清单”，由上一节的封闭性要求写出两条提问规则：能问在$A$中就能问不在$A$中，能问一列集合就能问至少在其中一个中，引出定义。

3. 定义（$\sigma$代数）`def:meas-sigma-algebra`：含全集、对补集和可数并封闭的子集族称为$\sigma$代数，并引入可测空间与可测集合。

4. 由定义推出空集、有限并可测，并用De Morgan律把可数交化为补集与并，说明定义虽只列两种运算，其他运算都可由它们得到。

5. 加上差集后总结：经可数次补、并、交、差得到的集合仍可测，并回到开头两份清单，核对它们都满足定义。

###### paragraph：生成的$\sigma$代数

1. 从实际上只点名少数集合出发，定义$\sigma(\mathcal C)$为所有包含$\mathcal C$的$\sigma$代数之交，依据是幂集总包含$\mathcal C$，所以这个交有意义。

2. 逐条核对这个交确实是$\sigma$代数，并说明它是包含$\mathcal C$的最小者，即只加入封闭性迫使加入的集合。

3. 用线性代数中由向量组张成的子空间作类比：都是包含给定对象的最小结构，也都可写成交；同时指出差别，$\sigma(\mathcal C)$一般没有“全体有限组合”那样的显式表达。

4. 示例（有限分组生成的$\sigma$代数）`ex:meas-partition-sigma`：由$\{1\}$、$\{2\}$出发，补集迫使$\{3,4\}$进入，得到$2^3=8$个集合，$\{3\}$不在其中，具体走一遍生成过程。

5. 引入配图`fig:meas-partition-sigma`，比较三种分组，得出有限集合上的$\sigma$代数由分组决定、组越细可单独测量的集合越多的认识。

6. 配图`fig:meas-partition-sigma`：四点集合的三种分组，分别对应$4$、$8$、$16$个可测集合，可测集合恰是若干组之并。

7. 转向生成操作的局限：在$\mathbb R$上取全体单点为生成族，并引入可数集与补集可数的集合组成的族$\mathcal D$，准备用它界住$\sigma(\mathcal C)$。

8. 逐条验证$\mathcal D$是含全部单点的$\sigma$代数，于是得到$\sigma(\mathcal C)\subseteq\mathcal D$。

9. 由$[0,1]$与其补集都不可数得$[0,1]\notin\mathcal D$，得出要测量区间就必须把区间或开集直接放进生成族，引出Borel集。

###### paragraph：Borel集

1. 回指第1、3章用开集表达连续、收敛与紧性，说明把开集作生成族能使可测范围与这些结构相容。

2. 定义（Borel $\sigma$代数）`def:meas-borel`：由全体开集生成的$\sigma$代数称为Borel $\sigma$代数，其中的集合称为Borel集。

3. 由封闭性列举闭集、可数个闭集之并与可数个开集之交都是Borel集，并以$\mathbb Q$和$[0,1)$作具体例子。

4. 强调$\mathcal B(X)$只规定测量范围、不规定大小，同一Borel结构上可放置长度、点质量或其组合，为后面的多种测度预留空间。

###### paragraph：实轴上的生成族

1. 指出直接处理全部开集不方便，提出用较小的区间族生成，关键是把任意开集写成可数个区间之并。

2. 引理（开集的有理区间表示）`lem:meas-open-rational-intervals`：$\mathbb R$中每个开集都是有理端点开区间的可数并。

3. 证明第一段由开集定义取邻域，再由有理数稠密在$x$两侧取有理端点，得到$x\in(p,q)\subseteq U$。

4. 证明第二段把$U$写成所有含于$U$的有理端点开区间之并，并由$\mathbb Q\times\mathbb Q$可数得到这是可数并。

5. 定理（$\mathcal B(\mathbb R)$的生成族）`thm:meas-borel-generators`：开区间、两类半直线、左开右闭区间都生成$\mathcal B(\mathbb R)$，半直线只取有理端点也够用。

6. 证明第一段先说明各族生成的$\sigma$代数都含于Borel $\sigma$代数，再把反方向归结为证明每个开集属于其中，族(1)由上面的引理直接得到。

7. 证明第二段处理半直线：用严格递减趋于$a$的有理数列把$(a,+\infty)$写成可数并，再由取补得到族(3)与族(2)等价。

8. 证明第三段用$(a,b]$是两条半直线之差、$(a,b)$是可数个半开区间之并，把开区间纳入族(3)与族(4)生成的$\sigma$代数，完成证明。

9. 说明同样的论证在$\mathbb R^d$中成立，开矩形与左开右闭矩形都生成$\mathcal B(\mathbb R^d)$，为多维Lebesgue测度作准备。

#### 6.2.2 测度的定义

1. 说明确定可测集合范围后要配上非负的大小，解释为何允许取$+\infty$，同时约定$[0,+\infty]$中的加法与非负级数的和。

2. 定义（测度）`def:meas-measure`：在可测空间上满足空集取零与可数可加（式`eq:meas-countable-additivity`）的映射称为测度，并引入测度空间。

3. 解释非负级数与次序无关，使可数可加性右端不依赖排列；说明空集条件排除处处取$+\infty$的赋值，且只要有一个有限值的集合就能由可数可加推出它。

###### paragraph：计数测度与点质量

1. 定义计数测度，并按“有限个有限集”和“出现无限集或无限多非空集”两种情形核对可数可加性，给出第一个例子。

2. 定义Dirac测度$\delta_x$，依据不交集合列中至多一个含$x$核对可数可加性，给出把全部质量集中在一点的例子。

3. 指出$\delta_x$只读取可测集合是否含$x$，不要求单点可测，并用四点集合上的粗$\sigma$代数说明，澄清一个容易误解的地方。

4. 把可数个点质量按权重相加得到$\mu=\sum_kw_k\delta_{x_k}$，由非负二重级数可交换求和次序核对可数可加性，并说明它推广了上一节的加权计数。

5. 在$\mathbb N$上取$\mu=\sum_n2^{-n}\delta_n$手算总量$1$与偶数集测度$1/3$，用具体数字走一遍这类测度的计算。

###### paragraph：有限性条件

1. 指出测度整体可取$+\infty$，但“无限”的方式差别很大，后面的结论需要区分，引出有限性定义。

2. 定义（有限测度、概率测度与$\sigma$有限测度）`def:meas-finiteness`：按总量有限、总量为$1$、可切成可数个有限片给出三种条件。

3. 说明有限测度都$\sigma$有限，并以$\mathbb N$上的计数测度为例，展示整体无限却能切成可数个有限片的情形。

4. 给出反例：$\mathbb R$上以全部子集为可测范围的计数测度不是$\sigma$有限的，否则$\mathbb R$可数；并说明后文只在需要时单独声明这一条件。

###### paragraph：限制与加权和

1. 定义限制$\mu|_E(A)=\mu(A\cap E)$，说明它只保留落在$E$内的质量且仍是测度，给出由已有测度直接生成新测度的第一种操作。

2. 说明测度的非负加权和仍是测度，由交换非负二重级数核对可数可加性，并解释约定$0\cdot(+\infty)=0$的作用。

#### 6.2.3 测度的基本性质

1. 指出可数可加性只对两两不交的可数集合列写出了等式，围绕集合的并、集合的包含与单调集合列的极限，按“可加性（有限与可数）、单调性、连续性”三组依次展开，证明核心都是先拆成两两不交部分再回到可数可加性。

###### paragraph：可加性

1. 区分两两不交集合的有限可加性与彼此可能重叠集合的次可加性，说明后者需按顺序做不交化、只保留尚未被前面集合覆盖的新增部分。

2. 定理（有限可加与次可加性）`thm:meas-basic-properties`：列出两两不交时的有限可加性（式`eq:meas-finite-additive`），以及不必不交时的可数次可加性（式`eq:meas-countable-subadditive`）与有限次可加性。

3. 证明第一段由可数可加性中第$m$项以后全取空集得到有限可加性。

4. 证明第二段构造不交化集合列$B_1=A_1$、$B_n=A_n\setminus\bigcup_{k<n}A_k$，将每个$A_n$拆为不交并$B_n\cup(A_n\setminus B_n)$由第1条得$\mu(B_n)\leq\mu(A_n)$，再对$B_n$应用可数可加性证得可数次可加性，令后续项为空集即得有限次可加性。

5. 指出不交化构造是把一般可数并化为不交可数并的标准桥梁，可数次可加性常用于覆盖估计和合并可数个零测集。

###### paragraph：单调性

1. 说明比较有包含关系的两个集合$A\subseteq B$时，将$B$拆为$A$与$B\setminus A$两块不交部分即可同时得到大小顺序与差集公式。

2. 定理（测度的单调性与差集）`thm:meas-monotone`：$A\subseteq B$蕴含$\mu(A)\leq\mu(B)$；若还有$\mu(A)<+\infty$，则$\mu(B\setminus A)=\mu(B)-\mu(A)$（式`eq:meas-monotone-difference`）。

3. 证明由不交并$B=A\cup(B\setminus A)$及有限可加性得$\mu(B)=\mu(A)+\mu(B\setminus A)\geq\mu(A)$，并在$\mu(A)<+\infty$时两端减去$\mu(A)$得到差集公式。

4. 说明差集公式中$\mu(A)<+\infty$不能省略：当$\mu(A)=+\infty$时出现$+\infty=+\infty+\mu(B\setminus A)$，并以$\mathbb N$上计数测度下$B=\mathbb N$分别减去$A=\{2,3,\dots\}$与$A=\mathbb N$得到不同结果为例说明。

###### paragraph：连续性

1. 说明当集合列单调递增扩张到并集或单调递减收缩到交集时，需要把“极限集合的测度”化为“各步测度的数值极限”。

2. 定理（测度的单调连续性）`thm:meas-continuity`：递增集合列满足从下连续性（式`eq:meas-continuity-below`），首项测度有限的递减集合列满足从上连续性（式`eq:meas-continuity-above`）。

3. 证明第一段把递增列拆成不交环带$D_k=A_k\setminus A_{k-1}$，利用可数可加性、级数部分和定义与有限可加性得到从下连续性。

4. 证明第二段在首项$A_1$内取补集$C_n=A_1\setminus A_n$转为递增列，应用第1条并由$\mu(A_1)<+\infty$调用差集公式消去$\mu(A_1)$，得到从上连续性。

5. 在$\mu=\sum_n2^{-n}\delta_n$下手算递增列$\{1,\dots,n\}$与递减列$\{n,n+1,\dots\}$的测度序列，分别趋于$1$与$0$，具体对应两条连续性。

6. 以$\mathbb N$上计数测度与递减尾集$B_n=\{n,n+1,\dots\}$为反例，说明从上连续性的有限性条件$\mu(A_1)<+\infty$不可省略，并总结从下连续性无条件成立、从上连续性只需从某一项起测度有限。

#### 6.2.4 测度的完备化

###### paragraph：零测集与几乎处处

1. 从测量中质量为零的例外点出发，提出要能表达“除去可忽略的集合后某性质成立”。

2. 定义（零测集与几乎处处）`def:meas-null-set`：测度为零的可测集称为零测集，失败点集含于零测集时称性质几乎处处成立。

3. 对比逐点成立与几乎处处成立，并解释定义只要求失败点集“包含于”零测集，是因为它本身未必可测。

4. 用$\delta_0$与$\delta_1$的对比说明几乎处处依赖当前测度，换一个测度就要重新判断。

5. 由可数次可加性得到可数个零测集之并仍零测，因而一列几乎处处成立的性质同时几乎处处成立，并预告不可数并时这一论证失效。

###### paragraph：零测集的子集

1. 用三点集合上$\mu=\delta_1$的例子说明零测集的子集可以不可测，连“测度为零”这句话都说不出，提出修补的需要。

2. 定义（完备测度空间）`def:meas-complete`：每个零测集的每个子集都可测的测度空间称为完备的。

3. 区分这里的完备与度量空间的Cauchy完备性，并指出修补时不能改变原有集合的测度，引出完备化定理。

4. 定理（测度空间的完备化）`thm:meas-completion`：形如$A\cup M$的集合全体构成$\sigma$代数，规定$\overline\mu(A\cup M)=\mu(A)$得到完备测度并延拓原测度。

5. 证明第一段用单调性与次可加性证明$\overline\mu$与表示方式无关，并由$M=\varnothing$得到延拓关系。

6. 证明第二段写出补集的分解式并处理可数并，证明$\overline{\mathcal A}$是$\sigma$代数。

7. 证明第三段由$A_n$两两不交把可数可加性归结到$\mu$上，得到$\overline\mu$是测度。

8. 证明第四段由$\mu(A)=0$把任意子集放入零测集$A\cup N$，得到完备性。

9. 回到三点例子算出完备化为全部子集，说明完备化只把含于零测集的集合纳入并赋值为零。

10. 说明是否需要完备化取决于问题，修改函数时方便，乘积截面时带来额外例外，并回指第7章。

### 6.3 测度的构造

正文：[03-construction.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/03-construction.tex)、[04-signed-measures.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/04-signed-measures.tex)

1. 第一段指出前面只验证了测度公理可实现，真正需要的长度与体积测度还未构造出来：在实轴上只会给有限个不交半开区间$(a,b]$的并赋予长度，不知如何可数可加地延拓到$\mathcal B(\mathbb R)$。

2. 第二段给出“$(\mathcal R,\mu_0)\to(\mathcal P(X),\mu^*)\to(\mathcal M,\mu)\supseteq(\sigma(\mathcal R),\mu)$”的三步构造链条及全节五小节的分工：6.3.1在集合代数$\mathcal R$上规定预测度$\mu_0$，6.3.2由可数覆盖生成$\mathcal P(X)$上的外测度$\mu^*$并验证其在$\mathcal R$上保持$\mu_0$，6.3.3用Carathéodory分割条件筛出可测集$\sigma$代数$\mathcal M$并证明延拓的存在与唯一，6.3.4构造Stieltjes测度与Lebesgue测度，6.3.5进一步处理由两个测度之差得到的有符号测度。

#### 6.3.1 预测度

1. 指出构造测度的第一步是在一族结构简单、便于直接计算大小的子集上规定初始赋值，并明确该赋值能够延拓为测度所需的相容条件。

##### 6.3.1.1 集合代数与预测度

1. 以左开右闭区间或矩形的有限不交并引出只对有限运算封闭、对可数并不封闭的简单集合族。

2. 说明若希望将集合代数$\mathcal R$上的初始赋值$\mu_0$延拓为$\sigma(\mathcal R)$上的测度，当$\mathcal R$中两两不交集合的可数并恰好仍属于$\mathcal R$时，$\mu_0$必须已满足可数可加性。

3. 定义（集合代数与预测度）`def:meas-algebra-premeasure`：定义含全集、对补集和有限并封闭的集合代数$\mathcal R$，以及满足式`eq:meas-premeasure-additivity`的预测度$\mu_0$和$\sigma$有限性。

4. 由De Morgan律与后续项取空集，说明集合代数对有限交和差封闭，预测度自动满足有限可加性与单调性。

5. 示例（集合代数上的两个预测度）`ex:meas-premeasure-examples`：建立贯穿本节的两个具体例子——(1)三点集$X=\{1,2,3\}$上集合代数$\mathcal R=\{\varnothing,\{1\},\{2,3\},X\}$的不可分块预测度（$\{2\},\{3\}$等不在$\mathcal R$中）；(2)实轴上有限个不交半开区间$(a,b]$之并组成的集合代数$\mathcal R$与长度预测度（开区间$(0,1)$和有理点集$\mathbb Q\cap(0,1]$不能写成有限个半开区间的并，不属于$\mathcal R$）。

6. 结合实轴例子总结预测度的局限：在$\mathcal R$上虽具备可加性，但定义域$\mathcal R$只对有限运算封闭，无法涵盖经可数次运算生成的开集、闭集与有理点集。

##### 6.3.1.2 预测度的可数可加条件

1. 指出预测度的可数可加条件`eq:meas-premeasure-additivity`不能减弱为有限可加性，集合代数上仅满足有限可加的函数一般无法延拓为测度。

2. 在$\mathbb N$上取有限集与补集有限集组成的集合代数$\mathcal R$，规定有限集赋$0$、补集有限集赋$1$，核对它满足有限可加性。

3. 用$\mathbb N=\bigcup_{n\geq1}\{n\}\in\mathcal R$核对式`eq:meas-premeasure-additivity`左右两端分别为$1$与$0$，说明该赋值不是预测度，也不可能延拓为$\mathcal P(\mathbb N)$上的测度。

4. 提出下一步问题：如何借助$\mathcal R$上的预测度$\mu_0$刻画不属于$\mathcal R$的一般子集$E\subseteq X$的大小，由此引出6.3.2节的外测度。

#### 6.3.2 外测度

1. 指出为测量不属于$\mathcal R$的任意子集$E\subseteq X$，自然的想法是从外部用$\mathcal R$中的简单集合可数覆盖$E$，以覆盖总量的下确界作为外部大小估计。

##### 6.3.2.1 可数覆盖与外测度

1. 承接6.1.3节用可数个小区间覆盖有理点集的做法，提出用$\mathcal R$中的可数个简单集合$C_n$覆盖任意子集$E$、对覆盖总量$\sum_n\mu_0(C_n)$取下确界的扩充方式，指出它对$X$的每个子集都有明确定义，并引出外测度公理。

2. 定义（外测度）`def:meas-outer`：定义在幂集$\mathcal P(X)$上满足空集为零、单调性和可数次可加性（式`eq:meas-outer-subadditive`）的映射$\mu^*$。

3. 引出由可数覆盖生成外测度的引理，说明从任何含空集的基本集合族及其非负赋值出发都能生成外测度。

4. 引理（由可数覆盖生成外测度）`lem:meas-cover-outer`：按式`eq:meas-cover-outer`由可数覆盖总量下确界定义的$\mu^*$是外测度。

5. 证明第一段核对$\mu^*(\varnothing)=0$与单调性。

6. 证明第二段针对可数次可加性，对每个$E_n$选取总量不超过$\mu^*(E_n)+\varepsilon2^{-n}$的可数覆盖，将双指标覆盖族重排为一列并求和，令$\varepsilon\to0$得可数次可加性。

##### 6.3.2.2 外测度的性质与局限

1. 提出将引理`lem:meas-cover-outer`应用于$(\mathcal R,\mu_0)$得到外测度$\mu^*$后需考察的两项核心性质：在$\mathcal R$上是否与$\mu_0$一致，以及在$\mathcal P(X)$上为何还不是测度。

###### paragraph：外测度在简单集合上保持预测度

1. 提出对原本属于$\mathcal R$的简单集合$A$，改用可数覆盖下确界定义的$\mu^*(A)$是否保持原值$\mu_0(A)$的问题。

2. 引理（外测度对预测度的保持）`lem:meas-outer-agrees-premeasure`：由集合代数$\mathcal R$上的预测度$\mu_0$生成的外测度$\mu^*$，在每个$A\in\mathcal R$上都满足$\mu^*(A)=\mu_0(A)$。

3. 证明第一段取单个集合$A$覆盖自身，得$\mu^*(A)\leq\mu_0(A)$。

4. 证明第二段对$A$的任意可数覆盖$C_n\in\mathcal R$在$A$内做不交化$D_n=(A\cap C_n)\setminus\bigcup_{k<n}C_k\in\mathcal R$，由预测度在$\mathcal R$上的可数可加性与单调性得$\mu_0(A)=\sum_n\mu_0(D_n)\leq\sum_n\mu_0(C_n)$，取下确界即证$\mu^*(A)=\mu_0(A)$。

5. 示例（由预测度生成的外测度）`ex:meas-outer-from-premeasure`：继续例`ex:meas-premeasure-examples`的两个例子——(1)在三点集上算出全部$8$个子集的外测度，其中$\mu^*(\{2\})=\mu^*(\{3\})=2$、$\mu^*(\{1,2\})=\mu^*(\{1,3\})=3$；(2)在实轴上用$\mathcal R$中半开区间的可数覆盖算出原本不在$\mathcal R$中的开区间外测度$\lambda^*((0,1))=1$及有理点集外测度$\lambda^*(\mathbb Q\cap(0,1])=0$。

###### paragraph：外测度为何还不是测度

1. 指出外测度$\mu^*$虽然把定义域扩充到了全体子集$\mathcal P(X)$、在$\mathcal R$上保持原值并给$(0,1)$等集合赋予了合理大小，但在$\mathcal P(X)$上一般只满足可数次可加性、不满足可加性。

2. 以例`ex:meas-outer-from-premeasure`三点集中$\mu^*(\{2\})+\mu^*(\{3\})=4>2=\mu^*(\{2,3\})$以及两点集$\mathcal R=\{\varnothing,X\}$中$\mu^*(\{1\})+\mu^*(\{2\})=2>1=\mu^*(X)$（图`fig:meas-carath-cut`(b)），说明当待测子集将$\mathcal R$中不可再分的极小非空集拆成两部分时，每一部分都会将该基本块的预测度重复计入一次。

3. 得出结论：外测度是从预测度通往测度的中间桥梁，必须从$\mathcal P(X)$中筛选出与外测度覆盖结构相容、拆分任何集合都不引起重复计量的子集，由此自然进入6.3.3节的测度延拓。

#### 6.3.3 测度延拓

1. 交代本小节路线：通过Carathéodory分割条件从$\mathcal P(X)$中筛选可测集族$\mathcal M$，证明$\mu^*$在$\mathcal M$及$\sigma(\mathcal R)$上的限制是延拓$\mu_0$的测度，并利用$\pi$--$\lambda$定理建立延拓的唯一性。

##### 6.3.3.1 Carathéodory可测集

1. 结合图`fig:meas-carath-cut`(a)解释集合$A$与外测度$\mu^*$保持可加相容的直观含义：对任意测试集$E$，被$A$拆出的$E\cap A$与$E\setminus A$两部分外测度之和都恰好等于$\mu^*(E)$。

2. 配图`fig:meas-carath-cut`：(a)测试集合$E$被$A$拆分为$E\cap A$与$E\setminus A$两部分，可测性要求两部分外测度之和恒等于$\mu^*(E)$；(b)集合代数仅有$\{\varnothing,X\}$且$\mu_0(X)=1$时，把$X=\{1,2\}$拆成两个单点会使每一点外测度都等于$1$，故$\{1\}$不满足分割判据。

3. 定义（Carathéodory可测）`def:meas-caratheodory-measurable`：对任意测试集$E\subseteq X$都满足分割等式`eq:meas-caratheodory-criterion`的子集$A$称为$\mu^*$-Carathéodory可测。

4. 由外测度的次可加性指出检验时只需对$\mu^*(E)<+\infty$的测试集证明“$\geq$”方向，并核对两点集例子中$\{1\}$不可测。

5. 在例`ex:meas-premeasure-examples`和例`ex:meas-outer-from-premeasure`的三点集$X=\{1,2,3\}$上检验$\{1\}$可测而拆开基本块$\{2,3\}$的$\{2\}$不可测，得出满足分割判据的可测集族恰为$\mathcal M=\{\varnothing,\{1\},\{2,3\},X\}$，四个破坏可加性的子集均被排除。

6. 引出Carathéodory定理：由分割判据筛选出的可测集族$\mathcal M$总是构成$\sigma$代数，外测度限制在$\mathcal M$上即成为真正的可数可加测度。

7. 定理（Carathéodory定理）`thm:meas-caratheodory`：全体$\mu^*$-Carathéodory可测集$\mathcal M$是$\sigma$代数，$\mu=\mu^*|_{\mathcal M}$是$(X,\mathcal M)$上的完备测度，外测度为零的子集都属于$\mathcal M$。

8. 预告证明分三步展开：补集与有限并、可数不交并与可数可加性、一般可数并与完备性。

9. 证明第一步由分割等式对称性得补集封闭，再对$A,B\in\mathcal M$依次拆分$E$与$E\setminus A$并结合次可加性，证明$\mathcal M$对有限并、有限交和差集封闭。

10. 证明第二步对两两不交的$A_n\in\mathcal M$先归纳证得测试集上的有限可加$\mu^*(E\cap B_n)=\sum_{k=1}^n\mu^*(E\cap A_k)$，再用$B_n$拆分$E$、令$n\to\infty$得不等式链`eq:meas-caratheodory-chain`，同时证得可数不交并$B\in\mathcal M$及$\mu^*(B)=\sum_{k\geq1}\mu^*(A_k)$。

11. 证明第三步通过不交化把一般可数并化为不交可数并，得出$\mathcal M$是$\sigma$代数且$\mu=\mu^*|_{\mathcal M}$是测度。

12. 证明第四步由单调性核对零外测度集及其子集都满足分割判据，证得$(X,\mathcal M,\mu)$完备。

##### 6.3.3.2 延拓的存在性

1. 把6.3.1节的预测度$\mu_0$、6.3.2节的外测度$\mu^*$与Carathéodory定理衔接起来，指出要将$\mu^*$限制到$\sigma(\mathcal R)$上，只需确认原有的简单集合族$\mathcal R\subseteq\mathcal M$。

2. 定理（测度延拓的存在性）`thm:meas-extension-existence`：由集合代数$\mathcal R$上的预测度$\mu_0$生成外测度$\mu^*$时，$\mathcal R\subseteq\mathcal M$，从而$\sigma(\mathcal R)\subseteq\mathcal M$，$\mu^*|_{\sigma(\mathcal R)}$（或$\mu^*|_{\mathcal M}$）就是延拓$\mu_0$的测度。

3. 证明第一段对$A\in\mathcal R$和$\mu^*(E)<+\infty$的测试集$E$取接近$\mu^*(E)$的可数覆盖$C_n\in\mathcal R$，利用$\mathcal R$对交和差封闭以及$\mu_0$在$\mathcal R$上的有限可加性把每个覆盖块的预测度拆为$\mu_0(C_n\cap A)+\mu_0(C_n\setminus A)$，从而证得$A\in\mathcal M$。

4. 证明第二段由$\mathcal R\subseteq\mathcal M$及$\mathcal M$是$\sigma$代数得$\sigma(\mathcal R)\subseteq\mathcal M$，结合引理`lem:meas-outer-agrees-premeasure`完成从预测度到$\sigma(\mathcal R)$上测度的延拓。

5. 小结三步构造中各环节的数学作用：$\mathcal R$对交与差封闭保证$\mathcal R\subseteq\mathcal M$，预测度的可数可加性保证$\mu^*|_{\mathcal R}=\mu_0$，Carathéodory定理将可测范围扩充为包含$\sigma(\mathcal R)$的完备$\sigma$代数$\mathcal M$并恢复可数可加性。

###### paragraph：预测度、外测度与测度的关系和区别

1. 在三点集例子中对照三个阶段：预测度$\mu_0$仅对$\mathcal R$中$4$个集合有定义；外测度$\mu^*$扩充到全部$8$个子集但在拆开基本块$\{2,3\}$的$\{2\},\{3\}$上只满足次可加性；Carathéodory分割判据把这$4$个破坏可加性的子集重新筛除，测度$\mu=\mu^*|_{\mathcal M}$在$\mathcal M=\mathcal R$上恢复可加性。

2. 在实轴长度例子中对照三个阶段：半开区间代数$\mathcal R$可任意细分，故$\mathcal R\subseteq\mathcal M$；又因$\mathcal M$对可数运算封闭，原本不属于$\mathcal R$的开区间$(0,1)$、有理点集$\mathbb Q\cap(0,1]$及全体Borel集$\mathcal B(\mathbb R)=\sigma(\mathcal R)$全部被纳入$\mathcal M$，测度$\lambda=\lambda^*|_{\mathcal M}$继承外测度值并满足可数可加性，而破坏分割可加性的Vitali集$V$被排除在$\mathcal M$之外。

3. 总结三者的核心区别（预测度可加但定义域过小，外测度定义域最大但仅具次可加性，测度在$\sigma$代数上实现可数可加性），并给出对照表`tab:meas-pre-outer-measure`。

4. 表`tab:meas-pre-outer-measure`：从定义域、集合族封闭性、可加性规则、三点集例与实轴长度例五个方面并列对照预测度$\mu_0$、外测度$\mu^*$与测度$\mu$。

##### 6.3.3.3 延拓的唯一性

1. 承接存在性定理，提出延拓的唯一性问题：若在$\sigma(\mathcal R)$上另有一测度$\nu$在初始集合代数$\mathcal R$上与$\mu$取值相同，在$\sigma(\mathcal R)$的一切可测集上$\mu$与$\nu$是否必然相等。

###### paragraph：$\pi$系统与$\lambda$系统

1. 说明直接验证相等集合族$\mathcal D=\{A\in\sigma(\mathcal R):\mu(A)=\nu(A)\}$是$\sigma$代数会在一般交并处遇到障碍，而在有限测度下$\mathcal D$容易对补集和两两不交的可数并封闭，由此将$\sigma$代数的封闭性拆解为“对有限交封闭”与“对补集和不交可数并封闭”两个概念。

2. 定义（$\pi$系统与$\lambda$系统）`def:meas-pi-lambda-systems`：对有限交封闭的子集族称为$\pi$系统，含全集且对补集和两两不交可数并封闭的子集族称为$\lambda$系统（或Dynkin系）。

3. 说明同时是$\pi$系统与$\lambda$系统的集合族必为$\sigma$代数，引出$\pi$--$\lambda$定理。

4. 定理（$\pi$--$\lambda$定理）`thm:meas-pi-lambda`：若$\pi$系统$\mathcal P$包含于$\lambda$系统$\mathcal D$，则$\sigma(\mathcal P)\subseteq\mathcal D$。

5. 证明第一段取包含$\mathcal P$的最小$\lambda$系统$\ell(\mathcal P)$，把目标化为证明$\ell(\mathcal P)$是$\pi$系统（对两个集合的交封闭）。

6. 证明第二段定义辅助族$\mathcal D_A=\{B\subseteq X:A\cap B\in\ell(\mathcal P)\}$，逐条验证当$A\in\ell(\mathcal P)$时$\mathcal D_A$是$\lambda$系统。

7. 证明第三段分两步利用$\ell(\mathcal P)$的最小性：第一步固定$A\in\mathcal P$得$\ell(\mathcal P)\subseteq\mathcal D_A$，第二步固定$B\in\ell(\mathcal P)$得$\ell(\mathcal P)\subseteq\mathcal D_B$，从而$\ell(\mathcal P)$对交封闭。

###### paragraph：生成$\pi$系统上的唯一性

1. 说明借助$\pi$--$\lambda$定理判断两测度相等只需在生成$\pi$系统上核对，全空间测度无限时用生成$\pi$系统中的一列有限测度集合分片化归为有限情形。

2. 定理（生成$\pi$系统上的唯一性）`thm:meas-uniqueness`：两测度在$\pi$系统$\mathcal P$上取值相同，且全空间有限或存在$\mathcal P$中的有限测度覆盖列时，在$\sigma(\mathcal P)$上相等；$\sigma$有限预测度的延拓因而唯一。

3. 证明第一段在有限测度下利用差集公式与可数可加性验证相等集合族$\mathcal D$是$\lambda$系统，由$\pi$--$\lambda$定理得$\sigma(\mathcal P)\subseteq\mathcal D$。

4. 证明第二段将两测度限制到每个覆盖片$X_n\in\mathcal P$上应用第1条，再将覆盖列不交化为$B_n$逐片求和得$\mu=\nu$。

5. 证明第三段指出集合代数是$\pi$系统，$\sigma$有限预测度按定义直接提供所需覆盖列。

6. 用四点集上对交不封闭的$\mathcal C=\{\{1,2\},\{2,3\},X\}$与两个具体概率测度说明$\pi$系统条件不可省略。

7. 用$\mathbb R$上半开区间$\pi$系统$\mathcal P$与有理点计数测度$\mu$、$\nu=2\mu$说明有限测度覆盖片必须取自生成$\pi$系统$\mathcal P$。

8. 总结存在性（定理`thm:meas-extension-existence`）与唯一性（定理`thm:meas-uniqueness`）结合起来构成完整的Carathéodory延拓定理。

#### 6.3.4 Lebesgue测度与Stieltjes测度

1. 交代本小节任务：将Carathéodory延拓定理由抽象集合代数落到实轴$\mathbb R$与欧氏空间$\mathbb R^d$上，依次构造Stieltjes测度与Lebesgue测度，并考察完备化、Cantor集与不可测集。

##### 6.3.4.1 Stieltjes测度

###### paragraph：单调函数的增量赋值

1. 把区间长度$b-a$看作恒等函数$x\mapsto x$的增量，推广为一般单调不减函数$F$的增量$F(b)-F(a)$以描述非均匀质量分布与离散点质量，说明可先对一般的$F$建立Stieltjes测度再取$F(x)=x$导出Lebesgue测度。

2. 解释统一采用左开右闭区间$(a,b]$的原因：相邻区间不重不漏地拼接，函数增量恰好相加，并与$F$的右连续性相配合。

3. 将左开右闭区间的有限不交并组成集合代数$\mathcal R$，由定理`thm:meas-borel-generators`知$\sigma(\mathcal R)=\mathcal B(\mathbb R)$。

###### paragraph：有限开覆盖的增量估计

1. 指出应用延拓定理的核心是验证$\mathcal R$上的可数可加性，为此利用有界闭区间的紧性（回指第3章）将可数开覆盖化归为有限开覆盖，再沿实轴归纳估计。

2. 引理（闭区间的有限开覆盖估计）`lem:meas-finite-cover`：开区间覆盖闭区间$[a,b]$时，$F(b)-F(a)$不超过各开区间上$F$的增量之和（式`eq:meas-finite-cover`）。

3. 证明第一段对开区间个数$m$作数学归纳，取包含右端点$b$的开区间$(c_m,d_m)$。

4. 证明第二段处理$c_m<a$的情形，单个开区间已覆盖$[a,b]$，由$F$的单调性得结论。

5. 证明第三段处理$c_m\geq a$的情形，闭子区间$[a,c_m]$由其余$m-1$个开区间覆盖，应用归纳假设后相加即得结论。

###### paragraph：Stieltjes测度的存在唯一性

1. 承接引理，说明借助$F$的右连续性将半开区间微调为闭区间与开区间，即可验证$\mathcal R$上的可数可加性。

2. 定理（Stieltjes测度）`thm:meas-stieltjes`：单调不减且右连续的函数$F:\mathbb R\to\mathbb R$在$\mathcal B(\mathbb R)$上唯一确定满足$\mu_F((a,b])=F(b)-F(a)$（式`eq:meas-stieltjes`）的Lebesgue--Stieltjes测度$\mu_F$。

3. 证明第一段在$\mathcal R$上定义增量赋值$\mu_0$，由共同细分上增量逐项相消说明定义与拆法无关且满足有限可加性。

4. 证明第二段针对单个半开区间拆为可数个不交半开区间的情形，先由前$m$个不交子区间的增量和不超过总增量证得“$\geq$”方向。

5. 证明第三段针对“$\leq$”方向，利用$F$的右连续性将左端点$a$右移至$a'$、将各右端点$b_n$右移至$b'_n$，再用$[a',b]$的紧性取出有限开子覆盖并应用引理`lem:meas-finite-cover`，令$\varepsilon\to0$及截断$M\to\infty$证得$\mu_0$是预测度。

6. 证明第四段由$\mu_0((-n,n])=F(n)-F(-n)<+\infty$说明$\mu_0$是$\sigma$有限的，结合延拓的存在性与唯一性定理得到$\mathcal B(\mathbb R)$上的唯一测度$\mu_F$。

7. 说明右连续性在证明中的微调作用，并从测度从上连续性（$\mu_F((a,b])=\lim_{n\to\infty}\mu_F((a,b+1/n])$）解释右连续性的必要性，指出改用$[a,b)$时应要求左连续。

###### paragraph：点质量与非均匀增量

1. 将单点集$\{x\}$表为递减半开区间列的交集，由从上连续性导出$\mu_F(\{x\})=F(x)-F(x-)$（式`eq:meas-stieltjes-point-mass`），说明点质量恰为$F$在$x$处的跳跃高度，$F$在$x$处连续当且仅当$\mu_F(\{x\})=0$。

2. 以单位阶跃函数$F=\mathbf 1_{[0,+\infty)}$得到Dirac测度$\mu_F=\delta_0$，并说明给$F$加上任意常数不改变所确定的Stieltjes测度。

3. 示例（长度与点质量的混合分布）`ex:meas-stieltjes-mixture`：给出在$(0,1)$上斜率为$1/2$、在$x=1$处跳跃$1/2$的分段函数$F$，读出点质量$\mu_F(\{1\})=1/2$。

4. 示例第二段分别计算$\mu_F((0.5,1])=0.75$与$\mu_F((0.5,1))=0.25$，结合图`fig:meas-stieltjes-jump`说明差额$0.5$来自右端点$1$处的点质量，并验证$\mu_F(\mathbb R)=1$为概率测度。

5. 配图`fig:meas-stieltjes-jump`：(a)函数$F$的图像及$(0.5,1]$上的增量$0.75$；(b)对应测度$\mu_F$由$[0,1]$上密度为$1/2$的均匀连续质量与$x=1$处的离散点质量$\frac12\delta_1$叠加而成。

##### 6.3.4.2 Lebesgue测度

###### paragraph：实轴上的Lebesgue测度

1. 在定理`thm:meas-stieltjes`中取$F(x)=x$得到$\mathcal B(\mathbb R)$上唯一满足$\lambda((a,b])=b-a$的测度$\lambda$，由单点测度为零说明开、闭、半开区间的测度均等于长度$b-a$。

2. 说明半开区间与开区间可相互逼近覆盖，因此Lebesgue外测度$\lambda^*(E)$等价地等于可数开区间覆盖总长度的下确界，并引出配图`fig:meas-outer-cover`。

3. 配图`fig:meas-outer-cover`：用可数个开区间覆盖$E=[0,1]\cup\{1.5,1.75,1.875,\dots\}$，展示总长度为$1.4$的一种覆盖及继续收紧趋于$\lambda^*(E)=1$的几何直观。

4. 定义（Lebesgue测度）`def:meas-lebesgue`：关于$\lambda^*$满足Carathéodory分割判据的子集称为Lebesgue可测集（组成$\sigma$代数$\mathcal L$），$\lambda=\lambda^*|_{\mathcal L}$称为实轴上的Lebesgue测度，其在$\mathcal B(\mathbb R)$上的限制仍记作$\lambda$。

5. 由区间平移保持长度推出外测度与Carathéodory判据均平移不变，从而$\mathcal L$对平移封闭且Lebesgue测度具有平移不变性。

6. 由单点测度为零与可数可加性推出一切可数集的Lebesgue测度均为$0$，算出$\lambda(\mathbb Q\cap[0,1])=0$与$\lambda([0,1]\setminus\mathbb Q)=1$，并以$[0,1]$是不可数个零测单点之并再次说明不可数并集不保持零测性。

###### paragraph：Borel测度与它的完备化

1. 由Carathéodory定理指出$(\mathbb R,\mathcal L,\lambda)$完备且$\mathcal B(\mathbb R)\subseteq\mathcal L$，提出$\mathcal L$与$\mathcal B(\mathbb R)$之间的差别恰好在于Borel零测集的子集。

2. 对有限测度的$E\in\mathcal L$利用开区间覆盖构造开集$U_n\supseteq E$使$\lambda(U_n\setminus E)<1/n$，取交集$G=\bigcap_{n\geq1}U_n\in\mathcal B(\mathbb R)$得$\lambda(G\setminus E)=0$；再对零测集$G\setminus E$同样取出Borel零测集$G'\supseteq G\setminus E$，写出分解$E=(G\setminus G')\cup(E\cap G')$，并说明无限测度情形可分片处理。

3. 结合反方向包含与完备化定理（定理`thm:meas-completion`），证明$(\mathbb R,\mathcal L,\lambda)$恰好是Borel测度空间$(\mathbb R,\mathcal B(\mathbb R),\lambda)$的完备化。

4. 以$\mu_F=\delta_0$完备化后全体子集均只可测为例，说明一般Stieltjes测度完备化的可测集族依赖于具体测度，应区分定义域固定为$\mathcal B(\mathbb R)$的Borel测度与完备化测度。

###### paragraph：多维Lebesgue测度

1. 在$\mathbb R^d$中将半开区间替换为左开右闭矩形$R=\prod_{i=1}^d(a_i,b_i]$、长度替换为体积$\lvert R\rvert$，说明利用有界闭矩形的紧性与网格切分可建立引理`lem:meas-finite-cover`的$d$维形式，从而验证体积在矩形有限不交并代数$\mathcal R_d$上的可数可加性。

2. 由Carathéodory延拓定理得到$\mathcal B(\mathbb R^d)$上唯一满足$\lambda_d(R)=\lvert R\rvert$的$d$维Lebesgue测度$\lambda_d$及其完备化可测集，指出它同样平移不变，并在第7章乘积测度中等于$d$个一维Lebesgue测度的乘积。

##### 6.3.4.3 Cantor集与不可测集

1. 提出关于Lebesgue测度结构的两个基本问题：测度为零的集合是否一定可数，以及完备化后的Lebesgue可测集$\mathcal L$是否已包含$\mathbb R$的全部子集，预告Cantor集与Vitali集分别给出否定回答。

###### paragraph：Cantor集

1. 引出实轴上测度为零但与$\mathbb R$等势的不可数闭集构造。

2. 示例（Cantor三分集）`ex:meas-cantor-set`：从$C_0=[0,1]$出发逐步三等分并删去中间开区间得到闭集列$C_n$，定义Cantor集$C=\bigcap_{n\geq0}C_n$，由$\lambda(C)\leq(2/3)^n\to0$证得$\lambda(C)=0$。

3. 示例第二段从各步删去的互不相交开区间总长度$\sum_{n\geq1}2^{n-1}3^{-n}=1$核验$\lambda(C)=1-1=0$。

4. 配图`fig:meas-cantor-set`：展示Cantor集构造的前四步$C_0,\dots,C_3$，右侧标注保留总长度$(2/3)^n$，区间下方标注三进制数字$0$或$2$。

5. 用各位三进制数字仅取$0$或$2$的级数定义映射$\phi:\{0,1\}^{\mathbb N}\to C$，说明前$n$位决定前$n$步的左右选择从而$\phi(s)\in C$。

6. 由首个不同位置第$k$位之后的差值不超过$3^{-k}$证明$\phi$是单射，得出$C$与$\mathbb R$等势（不可数），阐明测度与基数是两个独立维度的概念。

7. 利用$\lambda(C)=0$、$\mathcal L$的完备性以及$\mathcal P(C)$与$\mathcal P(\mathbb R)$等势，对比Borel集族$\mathcal B(\mathbb R)$的基数等于$\mathbb R$的基数（引用Folland著作），证明存在不是Borel集的Lebesgue可测集。

###### paragraph：不可测集的存在性

1. 提出$\mathcal L$是否等于$\mathcal P(\mathbb R)$的问题，引入Vitali集构造。

2. 在$[0,1)$上按有理差定义等价关系$x\sim y\iff x-y\in\mathbb Q$，由选择公理选取代表元集$V\subseteq[0,1)$，并对$[0,1)\cap\mathbb Q=\{r_k\}_{k\geq1}$定义$V$的模$1$有理平移$V_k$，验证各$V_k$两两不交且$\bigcup_{k\geq1}V_k=[0,1)$。

3. 假设$V\in\mathcal L$，由Lebesgue测度的平移不变性与可数可加性导出$1=\lambda([0,1))=\sum_{k\geq1}\lambda(V)$，而右端常数项级数只能取$0$或$+\infty$，由矛盾证得$V\notin\mathcal L$，从根本上说明引入$\sigma$代数与Carathéodory筛选的必要性。

#### 6.3.5 有符号测度

正文：[04-signed-measures.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/04-signed-measures.tex)

1. 第一段以电荷、收支、两个概率分布之差说明许多量有正有负，提出最直接的构造是把两个测度相减。

2. 第二段列出本小节的问题：在哪里取正负、能否唯一写回两个不重叠的普通测度之差、怎样度量总量，并说明仍在集合层面讨论。

##### 6.3.5.1 正集与负集

###### paragraph：从测度之差到有符号测度

1. 设$\mu$有限，逐项相减核对$\eta=\nu-\mu$保留可数可加性，并指出它可取$+\infty$而不取$-\infty$。

2. 以$\mathbb N$上的计数测度$\nu$与$\mu=2\nu$说明两个无限测度不能直接相减，出现了$+\infty-(+\infty)$。

3. 进一步说明即使勉强赋值也与可数可加性冲突，不同拆法给出不同结果或没有定义，因而必须禁止同时出现两种无穷。

4. 定义（有符号测度）`def:meas-signed`：至多取一种无穷、空集取零、满足可数可加（式`eq:meas-signed-additivity`）并在左端有限时级数绝对收敛的映射。

5. 解释“至多取一种无穷”保证级数有意义，绝对收敛来自不交并与次序无关，并指出测度和有限测度之差都是特例。

6. 强调有符号测度是给集合赋值的规则，$\eta(A)<0$表示$A$上负质量多于正质量，不要与点上取负值的函数混淆。

7. 示例（正负抵消）`ex:meas-signed-weights`：四点集合上给出单点值$2,-1,1,-2$，并写成$\nu-\mu$，建立本节贯穿使用的例子。

8. 示例的第二段计算$\eta(X)=0$、$\eta(\{1,3\})=3$、$\eta(\{2,4\})=-3$等值，说明全空间净值为零并不表示$\eta$处处小。

9. 用$(\nu+\delta_1)-(\mu+\delta_1)$说明“测度减测度”的表示不唯一，提出要找没有多余抵消的表示，第一步是找出正负所在的区域。

###### paragraph：正集与负集的定义

1. 用$\eta(\{1,2\})\geq0$而其子集$\{2\}$取负的例子说明只看整体符号不够，正区域的每个可测部分都须非负。

2. 定义（正集与负集）`def:meas-positive-set`：每个可测子集上$\eta\geq0$（$\leq0$）的集合称为正集（负集）。

3. 在四点例子中指认$\{1,3\}$是正集、$\{2,4\}$是负集、$\{1,2\}$都不是，并说明$\eta$处处取零的集合同时是二者。

4. 由不交化证明正集的可测子集和可数并仍是正集，这两条封闭性是后面拼接正负区域的依据。

##### 6.3.5.2 Hahn分解与Jordan分解

1. 由四点例子能按符号一刀切开，提出一般有符号测度能否如此，并交代先证有限情形、再处理扩展值。

###### paragraph：有界性与单调连续性

1. 说明构造正负区域的思路是寻找使$\eta$最小的集合，因而先要证取值有下界和单调连续性。

2. 引理（有限有符号测度有界）`lem:meas-signed-bounded`：有限有符号测度的取值有界。

3. 证明第一段引入“无界集”，假设$X$无界，准备构造一列不交集使每个$\lvert\eta(B_n)\rvert\geq1$。

4. 证明第二段对无界集$A$取子集$E$，由三角不等式得$A\setminus E$的值也不小于$1$。

5. 证明第三段说明$E$与$A\setminus E$至少一个无界，把无界一块留下继续、另一块作为$B$。

6. 证明第四段反复操作得到不交的$B_n$，由定义`def:meas-signed`级数收敛时通项趋零，得到矛盾。

7. 引理（有符号测度的单调连续性）`lem:meas-signed-continuity`：有限有符号测度对递增和递减集合列都连续。

8. 证明第一段用相邻差集和可数可加性处理递增列。

9. 证明第二段把递减列转化为递增列，并消去有限数$\eta(A_1)$。

10. 对比普通测度，说明这里递减情形不需额外有限性假设，因为$\eta$只取有限值。

###### paragraph：Hahn分解

1. 用“把负质量收拢到使$\eta$最小的$D$”作直观：若最小值能达到，拿走正值部分或添入负值部分都会更小，于是$D$是负集，难点是最小值的达到性。

2. 定理（Hahn分解）`thm:meas-hahn`：存在正集$P$使其补集是负集，且两组分解之差上$\eta$处处取零。

3. 证明第一段设$\eta$有限，由有界性引理得$m=\inf\eta$有限，取$A_n$使$\eta(A_n)<m+2^{-n}$。

4. 证明第二段由$\eta(A\cup B)+\eta(A\cap B)=\eta(A)+\eta(B)$得到近乎最小的集合取交后仍近乎最小。

5. 证明第三段固定$n$对$k$归纳，得到有限交$C_{n,k}$的估计$\eta(C_{n,k})<m+2^{1-n}$。

6. 证明第四段先对$k$再对$n$取单调极限，由连续性引理得$\eta(D)=m$，最小值被达到。

7. 证明第五段说明从$D$中拿走正值部分或添入负值部分都会使值小于$m$，得到$D$是负集、补集是正集。

8. 证明第六段转入扩展值情形，经换号设$\eta$不取$+\infty$，取正集值的上确界$s$并由可数并封闭性得到达到它的正集$P$。

9. 证明第七段设$N$内有$\eta(A)>0$的集合，在$A$上用已证的有限情形取出正集$A^+$，由$P\cup A^+$的值超过$s$得矛盾，所以$N$是负集。

10. 证明第八段说明$P\cap N'$既含于正集又含于负集，其可测子集上$\eta$都取零，两组分解的差别对两种情形同样成立。

11. 回到四点例子读出$m=-3$由$D=\{2,4\}$达到，取$N=D$、$P=\{1,3\}$，把证明中的最小化构造对应到具体分割。

12. 以$\lambda|_{[0,1]}-\lambda|_{[2,3]}$的两组正区域$(-\infty,3/2)$与$(-\infty,2)$说明Hahn分解不唯一，结合配图`fig:meas-hahn-decomposition`指出差异只在$\eta$完全为零的区域，还可差一个零测集。

13. 配图`fig:meas-hahn-decomposition`：蓝块与红块是系数$\pm1$的长度，黄色的$[3/2,2)$可划给任一侧，两条箭头表示两种正区域。

###### paragraph：Jordan分解

1. 指出区域不唯一但限制到区域上的质量唯一，把$\eta$限制到正负区域得到两个测度。

2. 定理（Jordan分解）`thm:meas-jordan`：由式`eq:meas-jordan-parts`定义$\eta^\pm$，它们是至少一个有限的测度，满足式`eq:meas-jordan-identities`，与Hahn分解无关，且相互奇异的测度差表示是唯一的。

3. 证明第一段由正集性质得$\eta^\pm$非负，并由$\eta$继承可数可加性。

4. 证明第二段说明至少一个有限，沿Hahn分解切开$A$得$\eta=\eta^+-\eta^-$，且差有意义。

5. 证明第三段用定理`thm:meas-hahn`中两组分解之差上$\eta$取零，得到$\eta(A\cap P)=\eta(A\cap P')$，即与分解的选取无关。

6. 证明第四段说明满足分离条件时$(S,X\setminus S)$本身是Hahn分解，由无关性得$\alpha=\eta^+$、$\beta=\eta^-$。

7. 回到四点例子得$\eta^+=2\delta_1+\delta_3$、$\eta^-=\delta_2+2\delta_4$，恰为开头的$\nu,\mu$，而多余的表示不满足分离条件。

8. 解释分离条件即两个测度相互奇异（第9章再系统比较），并指出唯一性离不开这一条件。

9. 用$\lambda|_{[0,3]}$与$\lambda|_{[1,2]}+2\lambda|_{[2,3]}$之差给出同一$\eta$的另一表示，逐段核对系数，总量都是$3$而$\eta^\pm$的总量只有$1$，显示重叠造成的多余质量。

10. 由$\eta^+(A)=\alpha(A\cap P)-\beta(A\cap P)\leq\alpha(A)$证明任何表示都不小于Jordan分解，得出Jordan分解最小。

11. 引入表`tab:meas-hahn-jordan`，把两种分解放在一起对照。

12. 表`tab:meas-hahn-jordan`：比较Hahn分解与Jordan分解的输出、是否唯一及在例子中的结果。

##### 6.3.5.3 全变差

1. 指出$\lvert\eta(A)\rvert$只是相抵后的净值，会掩盖局部差别，要累计全部质量应把正负变差相加。

2. 定义（全变差）`def:meas-total-variation`：$\lvert\eta\rvert=\eta^++\eta^-$（式`eq:meas-total-variation`）称为全变差测度，$\lvert\eta\rvert(X)$称为全变差。

###### paragraph：全变差的分割刻画

1. 提出不借助Jordan分解读取全变差：把$A$切成有限块、累加各块净值的绝对值，切得越合适抵消越少，最合适的切法是沿Hahn分解切开。

2. 定理（全变差的分割刻画）`thm:meas-total-variation-partition`：全变差等于有限可测分割上净值绝对值之和的上确界（式`eq:meas-total-variation-partition`）。

3. 证明第一段由三角不等式得任一分割的和不超过$\lvert\eta\rvert(A)$。

4. 证明第二段用沿Hahn分解的两块分割达到上确界。

5. 回到四点例子算出三种分割的值$0,2,6$，并由单点绝对值之和为$6$知再细分不会更大，所以$\lvert\eta\rvert(X)=6$。

6. 配图`fig:meas-total-variation-partition`：同一组权重$+2,-1,+1,-2$按三种方式分组，从不分割到按符号分组，抵消逐渐消失。

###### paragraph：净值与总量

1. 由平凡分割得$\lvert\eta(A)\rvert\leq\lvert\eta\rvert(A)$，比较净值与总量，并说明$\lvert\eta\rvert$的零测集正是$\eta$完全看不见的集合，对有符号测度的“几乎处处”以它为准。

###### paragraph：有限与扩展值两种情形

1. 分别说明有限有符号测度的全变差有限、与有界性引理一致，以及取$+\infty$时只能在$\lvert\eta\rvert$有限的集合上作数值比较。

2. 对两个概率测度之差，由$\eta(X)=0$得$\eta^+(X)=\eta^-(X)$，再由Hahn分解得式`eq:meas-total-variation-probability`，把全变差写成集合上差值的上确界。

3. 说明全变差后面用于控制积分误差，有符号测度何时写成可积函数乘参考测度留到第9章，衔接后续内容。

### 6.4 可测映射

正文：[05-measurable-maps.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/05-measurable-maps.tex)

1. 第一段以细杆总质量和随机实验的读数为例，说明对函数输出提问时要在输入端测量相应点集。

2. 第二段交代本节路线：可测映射的定义与判据，运算与可数极限保持可测性，简单函数逼近为下一章准备对象。

#### 6.4.1 可测映射

###### paragraph：原像与可测性

1. 定义原像为“输出落在$B$中”的输入全体，并强调它对任意映射都有意义，不要求可逆。

2. 结合配图`fig:meas-level-sets`说明把水平带内的函数值投影回定义域得到原像，它可以是一段也可以分成多段，由此提出可测的含义。

3. 配图`fig:meas-level-sets`：(a)$x^2$对$[1,2)$的原像$[1,\sqrt2)$，(b)$1+\sin3x$对$[1.5,1.9)$的原像由六段组成。

4. 定义（可测映射）`def:meas-measurable-map`：可测集的原像都可测的映射称为可测映射。

5. 开始说明可测性同时取决于两端的$\sigma$代数，设定四点集合上的粗$\sigma$代数与$Y=\{a,b\}$上的幂集。

6. 分别检验$f$的原像都可测、$g$的原像$\{1\}$不可测，说明输入端只知分组时无法回答某些输出问题。

7. 把$Y$上的$\sigma$代数换成平凡的，$g$又变成可测，确认可测性依赖两端。

8. 对比连续性与可测性：形式相同，前者关心邻近关系，后者只关心集合问题能否在输入端回答。

###### paragraph：生成族判据

1. 指出$\mathcal B(\mathbb R)$的集合无法逐一列出，而原像与集合运算可交换，所以只需检查生成族。

2. 引理（生成族判据）`lem:meas-generator-criterion`：生成族中集合的原像可测时，映射可测。

3. 证明说明满足原像可测的集合全体是$\sigma$代数，含$\mathcal C$，所以含$\mathcal B$。

4. 由定义得到可测映射的复合规则，并指出中间空间要用同一个$\sigma$代数。

###### paragraph：可测函数

1. 说明实值可测映射的目标端取$\mathcal B(\mathbb R)$，允许$\pm\infty$时在扩展实数上取相应的$\sigma$代数。

2. 由半直线生成$\mathcal B(\mathbb R)$并加上两个无穷单点的表示，把判据化为检查阈值集合。

3. 定义（可测函数）`def:meas-measurable-function`：阈值集合$\{f>a\}$都可测的函数称为可测函数，定义在$\mathbb R^d$的Borel结构上时称Borel可测函数。

4. 由生成族判据把定义与可测映射等同，推出其他阈值集合可测，并手算$f(x)=x^2$的阈值集合，确认它Borel可测。

5. 规定复值函数的可测性为实部与虚部都可测。

6. 由$\mathbf 1_A$的阈值集合得出它可测当且仅当$A$可测，并以$\mathbf 1_{\mathbb Q}$回应6.1.2的例子：Borel可测但对应集合不Jordan可测。

###### paragraph：连续映射与可测性

1. 由开集原像是开集及生成族判据，得出连续映射都是Borel可测的。

2. 用阶跃函数与$\mathbf 1_{\mathbb Q}$说明逆向不成立，可测性对函数的局部变化没有要求。

3. 指出结论依赖两端都取Borel结构，两端都换成$\mathcal L$时存在连续严格单调函数使零测集子集的原像不可测。

4. 说明这一构造要用Cantor函数和不可测集、可查阅Folland的著作，并由此强调必须写清两端的集合族，本书实值函数的目标端总取Borel结构。

#### 6.4.2 可测函数的运算

###### paragraph：代数运算

1. 指出和的阈值集合不能写成两个阈值集合的有限组合，需要用有理数作可数分拆，引出定理。

2. 定理（可测函数的运算）`thm:meas-function-operations`：可测函数的数乘、和、积、绝对值、最值、与连续函数的复合都可测，$g$处处非零时商也可测。

3. 证明第一段用复合得到$\varphi\circ f$可测，并取特殊$\varphi$得到数乘、绝对值与平方。

4. 证明第二段在$f(x)$与$a-g(x)$之间插入有理数，得式`eq:meas-sum-threshold`，从而和可测。

5. 证明第三段用和与平方表示积、最大值与最小值，得到它们可测。

6. 证明第四段把$1/t$在$0$处任意赋值得到Borel函数，与$g$复合得到$1/g$可测，从而商可测。

7. 说明复值可测函数按实部、虚部计算，取模时先由$u^2+v^2$可测再开方。

###### paragraph：扩展实值的运算范围

1. 指出扩展实值下$+\infty-\infty$和$0\cdot(\pm\infty)$需要先说明或约定，只有运算结果确定后才能谈可测性。

2. 对非负可测函数，逐情形核对式`eq:meas-sum-threshold`在取$+\infty$时仍然成立，所以它们的和总有定义且可测。

###### paragraph：函数列的上下确界与极限

1. 说明许多函数作为极限得到，下一章的收敛定理要处理这类极限，先确认极限对象仍可测。

2. 定理（可数极限的可测性）`thm:meas-limits`：可测函数列的上下确界、上下极限及存在时的极限都可测。

3. 证明第一段由上确界的阈值集合是可数并得到它可测，再由取负得下确界可测。

4. 证明第二段把上下极限写成可数次上下确界的组合，得到它们可测，极限存在时等于上极限。

5. 用不可数个单点指示函数的上确界$\mathbf 1_S$（$S$非Borel）说明可数性不可缺少。

6. 指出定理只保证极限对象可测，极限函数的积分等于积分的极限是下一章收敛定理的内容。

###### paragraph：零测修改

1. 说明零测修改是否保持可测性取决于完备性，并在完备空间中分解$\{g>a\}$，证明修改后的函数可测。

2. 用6.2.3的三点例子说明不完备时结论失败：$f=0$与$g=\mathbf 1_{\{2\}}$只在零测集内不同，而$\{g>0\}$不可测。

3. 总结在一般测度空间中谈几乎处处相等时，要先确认函数可测或换到完备化空间。

#### 6.4.3 简单函数逼近

###### paragraph：简单函数

1. 指出函数只取有限个值时累计最容易，是“值乘集合的测度”再相加，因而是下一章积分的起点。

2. 定义（简单函数）`def:meas-simple-function`：只取有限多个实数值的可测函数称为简单函数。

3. 由取值集合得到标准表示（式`eq:meas-simple-canonical`），并用函数作为无限维向量的类比说明简单函数落在有限个指示函数张成的空间里。

4. 说明可测集合指示函数的有限线性组合都是简单函数，同一函数有多种写法，积分不依赖写法留到下一章，简单函数对和、积、最大值封闭。

###### paragraph：按取值分层逼近

1. 对比Riemann和切定义域的做法，以$\mathbf 1_{\mathbb Q}$说明一般可测函数上这一做法失效。

2. 提出改切值域、读出每层的原像，结合配图`fig:meas-level-sets`说明这些点集可测，引出定理。

3. 定理（简单函数逼近）`thm:meas-simple-approximation`：式`eq:meas-dyadic-approximation`定义的$\varphi_n$递增地从下方收敛到非负可测函数$f$，$f$有界时收敛一致。

4. 证明第一段说明各层是$f$的原像，$\varphi_n$是把$\min\{f,n\}$向下取到$2^{-n}$整数倍的简单函数，所以$\varphi_n\leq f$。

5. 证明第二段由每层对半分和截断高度升高得到$\varphi_n\leq\varphi_{n+1}$。

6. 证明第三段由$n>f(x)$时误差小于$2^{-n}$得点态收敛，分别处理$f(x)=+\infty$的点和$f$有界时的一致收敛。

7. 结合配图`fig:meas-dyadic-approximation`以$[0,2]$上$x^2$为例，说明断点由函数值决定，出现在$\sqrt{k/4}$处，越靠近陡峭处越密。

8. 在$x=1.3$手算$\varphi_1,\varphi_2,\varphi_3$依次为$1,1.5,1.625$，看到取值逐步逼近$f(x)=1.69$且误差在估计之内。

9. 配图`fig:meas-dyadic-approximation`：$n=1,2$时的蓝色阶梯、曲线$f$与截断高度，阶梯位于曲线下方并随$n$升高。

10. 用$f=f^+-f^-$把逼近推广到实值可测函数，并得到$\lvert\varphi_n^+-\varphi_n^-\rvert\leq\lvert f\rvert$。

11. 总结下一章要用到的三点：从下方逼近提供积分的候选定义，单调性对应收敛定理，无条件存在且无界函数由截断逐步纳入。

### 6.5 本章小结

正文：[06-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/01-measure/06-summary.tex)

1. 回答章首问题：有限可加性与Jordan测量的能力和局限，有理点集内外测量为$0$与$1$，改用可数覆盖后总长度可任意小。

2. 总结两项要求及其落实：$\sigma$代数、生成、Borel集规定范围，测度给出单调性与连续性，零测集与完备化处理可忽略的例外。

3. 总结“预测度$\to$外测度$\to$测度延拓”的三步构造路线，以及唯一性所需的$\sigma$有限和$\pi$--$\lambda$定理。

4. 总结Stieltjes测度与跳跃、Lebesgue测度的平移不变与完备化，并由Cantor集与不可测集说明测度与基数的区别和可测范围的必要性。

5. 总结有符号测度的值域限制、Hahn分解不唯一、Jordan分解唯一且最小，以及全变差的两种刻画。

6. 总结可测映射与阈值判据、连续与可测的关系、运算和可数极限的封闭性，以及零测修改与完备性的关系。

7. 以简单函数逼近收束，说明它是第7章定义积分的出发点，并把测度比较与质量转移留到第9、10章。

## 第7章 积分

正文入口：[02-integration.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration.tex)，章内依次输入[01-definition.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/01-definition.tex)、[02-basic-properties.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/02-basic-properties.tex)、[03-classical-integrals.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/03-classical-integrals.tex)、[04-limits.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/04-limits.tex)、[05-fundamental-theorem.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/05-fundamental-theorem.tex)、[06-iterated-integrals.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/06-iterated-integrals.tex)、[07-parametric-integrals.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/07-parametric-integrals.tex)、[08-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/08-summary.tex)。

章职责与主线：本章在第6章的测度空间上建立Lebesgue积分并研究它与其他运算的交换。以有限集上的加权求和为类比，先从“层高乘以层的测度”出发，用下方逼近定义非负积分，再以正负部分与实部虚部处理实值与复值函数；随后核对线性性、单调性、绝对值估计与区域可加性的条件，并与黎曼积分和反常积分比较。后半章由尖峰例子引出积分与极限的交换，依次证明单调收敛、Fatou引理与支配收敛；在区间上用绝对连续性建立微积分基本定理并以Cantor函数标出边界；构造乘积测度并证明Tonelli与Fubini定理；最后给出含参积分的连续性、积分号下求导与变动区域上的求导。

1. 章首第一段以线密度不同的细杆总质量、函数列极限的累计、依赖参数的累计量三个问题进入，指出共同对象是测度空间上可测函数的积分。

2. 第二段给出有限集上的加权求和：积分是取值向量与质量向量的内积，具有线性、单调、对指示函数退化为测度的性质，本章要把它推广到不可数情形。

3. 第三段说明类比的失效处：不可数个点无法逐点相加，黎曼的切定义域要求函数在小段上近似常数，因此改切值域。

4. 第四段交代前三节：7.1定义积分，7.2核对性质的条件，7.3与黎曼积分、反常积分比较。

5. 第五段交代后四节：7.4积分与极限，7.5微积分基本定理，7.6累次积分，7.7含参积分。

6. 第六段划定范围：本章只用第6章的测度、可测函数与简单函数逼近，第8章要用这里的换序、含参求导与积分恢复；收敛方式与一致可积性放在第12章，加权表示测度放在第9章，沿映射换元放在第10章。

### 7.1 积分的定义

正文：[01-definition.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/01-definition.tex)

1. 以$\mathbf 1_{\mathbb Q}$说明黎曼式切定义域的近似无从进行，提出按函数值分层、层高乘以层的测度再相加的做法。

2. 引导读图：同一函数在切定义域时小矩形沿横轴并排，切值域时一层可由横轴上不相邻的三段组成，贡献只由高度与总长决定。

3. 配图`fig:integ-slicing-comparison`对比$f(x)=1.4+\sin(2.2x)$的十二等分下和矩形与值域层$[1.6,2.0)$所占的三段集合。

4. 交代本节依次处理简单函数、非负可测函数、实值函数与复值函数。

#### 7.1.1 非负积分

###### paragraph：简单函数的积分

1. 说明非负简单函数已有现成分层，累计方式是高度乘测度再求和。

2. 说明测度可为$+\infty$时要约定$0\cdot(+\infty)=0$，否则$\mathbb R$上的零函数没有积分。

3. 给出非负简单函数积分的定义（按标准表示求和，式`eq:integ-simple`）。

4. 以$[0,3]$上取$2$与$0.5$的两层简单函数为例，算得积分$3.75$，说明每一层由不相邻的两段组成而公式只用总长。

5. 配图`fig:integ-simple-height`画出该函数及两层在横轴上占据的集合。

6. 指出同一函数有多种写法，计算时希望任意分块，由此引出下面的引理。

7. 引理`lem:integ-simple-properties`陈述分块计算的一致性、线性、单调性和$E\mapsto\int\varphi\mathbf 1_E$为测度。

8. 证明依次用有限可加性合并同值块、在公共细分$A_i\cap C_j$上计算线性与单调性、把第4条写成有限个测度的非负加权和。

###### paragraph：一般非负函数的积分

1. 说明无限多值函数没有有限分层，下方简单函数给出累计的下界，且上一章的递增逼近使下界可任意接近，由此把上确界定义为积分。

2. 给出非负可测函数积分的定义（式`eq:integ-nonnegative`）。

3. 说明对简单函数两个定义一致，依据是简单函数积分的单调性且$f$本身是候选。

4. 从定义读出非负积分的单调性。

5. 用$\mathbb R$上的常数$1$和$(0,1]$上的$1/x$（具体下方简单函数与调和级数）说明积分可取$+\infty$，区分“有定义”与“有限”。

###### paragraph：递增逼近的积分

1. 说明定义中的上确界集合庞大，计算时希望只用一列具体逼近。

2. 引理`lem:integ-increasing-simple`陈述递增简单函数列的积分趋于$f$的积分。

3. 证明取$c\in(0,1)$与集合$E_n=\{\varphi_n\geq cs\}$，说明$E_n$递增到全空间，再由测度的从下连续性和$c\uparrow1$得结论。

4. 解释因子$c<1$的作用：处理$f=s$的点，并预告第7.4.2节用图说明。

5. 例`ex:integ-x-dyadic`用二进分层逼近算出$\int_{[0,1]}x\,\mathrm dx=1/2$，列出前三项$1/4,3/8,7/16$。

6. 解读配图：从第$n$步到第$n+1$步面积增量为$2^{-n-2}$，与公式吻合。

7. 配图`fig:integ-dyadic-approx`展示$n=1,2,3$的台阶函数逐步填满三角形。

###### paragraph：非负积分的可加性

1. 用两列递增简单函数之和与引理得到非负积分的可加性（式`eq:integ-nonnegative-additive`），并说明有限非负系数的数乘，系数取$+\infty$放到线性性一节。

#### 7.1.2 有符号积分

###### paragraph：正部与负部

1. 说明正负贡献混在一起累计可能依赖先后，因此分开累计再相减，定义$f^\pm$并写出$f=f^+-f^-$与$\lvert f\rvert=f^++f^-$。

2. 配图`fig:integ-positive-negative-parts`以$\sin x$展示正负部分解。

3. 指出唯一障碍是$+\infty-(+\infty)$，引出定义。

4. 定义`def:integ-signed`给出积分存在、可积与Lebesgue积分。

5. 用三个例子区分积分不存在、积分存在但不可积、可积三种情形。

6. 由可加性说明$\int\lvert f\rvert$有限等价于两部分积分都有限，并得到绝对值的初步估计。

###### paragraph：零测集与几乎处处等价类

1. 说明零测层高度再大贡献也是零，引出下面的引理。

2. 引理`lem:integ-null-sets`陈述Markov不等式、积分有限推出几乎处处有限、积分为零的刻画、几乎处处相等不改变积分。

3. 证明逐条完成：用下方简单函数$t\mathbf 1_{\{f\geq t\}}$、令$t\to+\infty$、可数并、以及去掉零测层比较下方简单函数。

4. 命名Markov不等式并以$f(x)=x$、$t=1/2$验证。

5. 说明实值函数的积分只依赖几乎处处等价类，可在零测集上改动或不赋值。

6. 指出可积函数只在零测集上取无穷，可改成处处实值；等价类的空间结构放到第12章。

#### 7.1.3 复值积分

###### paragraph：复值可测函数的可积性

1. 以Fourier分析的需要引入复值积分，说明没有正负之分，看成平面向量分别累计两个坐标，可积性由模规定。

2. 定义`def:integ-complex`给出复值积分。

3. 指出定义右端要求实部虚部可积，引出下面的引理。

4. 引理`lem:integ-complex-integrable`陈述复值可积当且仅当实部虚部可积。

5. 证明用向量长度与坐标的三个不等式及单调性、可加性。

###### paragraph：共轭与几乎处处相等

1. 由定义得到积分与复共轭交换，并说明复值积分同样只依赖几乎处处等价类。

2. 例`ex:integ-complex-cancel`在四点空间上取$\mathrm i^k$，算出积分为零而模的积分为一。

3. 说明复值积分为第13章的$L^2$内积和第15章的Fourier运算提供共同基础。

### 7.2 积分的基本性质

正文：[02-basic-properties.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/02-basic-properties.tex)

1. 列出计算中的三类操作（拆项、比较、分区域），指出它们在有限和中都无条件成立。

2. 指出积分值可为$+\infty$带来的限制，交代每条规则要写明适用范围。

#### 7.2.1 线性性

###### paragraph：三种情形的线性性

1. 说明线性性要回答线性组合是否可积与能否逐项积分，非负函数与可积函数的系数范围不同。

2. 定理`thm:integ-linearity`分非负、实值可积、复值可积三种情形陈述（式`eq:integ-linearity`）。

3. 证明第1条：由可加性化为数乘，分$\mu(\{f>0\})$是否为零处理系数$+\infty$；证明第2条的可积性、数乘与加法（把负项移项后用非负情形）；证明第3条按实部虚部展开复数乘积。

###### paragraph：条件不能省略

1. 用$f\equiv1$、$g\equiv-1$说明只知积分存在不足以相加。

2. 说明系数非负的作用，并指出积分是可积函数空间上的线性映射，与有限维线性函数对应。

#### 7.2.2 单调性

###### paragraph：逐点比较

1. 说明比较是估计积分的常用手段，可积情形借助线性性把不等式化为差的非负性。

2. 定理`thm:integ-monotonicity`陈述几乎处处单调性及等号情形。

3. 证明先把例外集上的值改为零，再分非负与可积情形比较，等号情形用积分为零的刻画。

4. 以$\mathbf 1_{\mathbb Q}$为例说明不等式放宽到几乎处处的用处。

###### paragraph：复值积分不比较大小

1. 说明复数没有相容的次序，能比较的是实部、虚部和模，为下一小节铺垫。

#### 7.2.3 积分的绝对值估计

###### paragraph：实值与复值情形

1. 把绝对值估计类比为向量的三角不等式：总位移不超过路程之和。

2. 定理`thm:integ-absolute-estimate`陈述绝对值估计（式`eq:integ-absolute-estimate`）。

3. 证明实值情形用双边不等式，复值情形乘单位复数$\alpha$把积分转到正实轴，再比较实部与模。

4. 解释旋转的作用，并以例`ex:integ-complex-cancel`说明不等式可严格。

###### paragraph：误差控制

1. 把估计用于两函数之差得到误差界（式`eq:integ-error-bound`）。

2. 以二进分层逼近检验误差界：上界$2^{-n}$，实际误差$2^{-n-1}$。

#### 7.2.4 积分区域的可加性

###### paragraph：子集上的积分

1. 说明用指示函数把区域外清零即可沿用全空间定义。

2. 定义`def:integ-subset`给出子集上的积分。

3. 说明这与限制到子集上的积分一致，且可积函数在每个可测子集上可积。

###### paragraph：有限拆分与零测集

1. 由线性性得到不交区域的可加性（式`eq:integ-domain-additive`）并归纳到有限个。

2. 说明增删零测集不改变积分，区间端点开闭无关紧要。

###### paragraph：可数拆分

1. 指出可数拆分需要交换积分与无限求和，预告单调收敛的结论（式`eq:integ-domain-countable`），并说明$A\mapsto\int_Af$是测度，由第9章反向刻画。

### 7.3 与经典积分的关系

正文：[03-classical-integrals.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/03-classical-integrals.tex)

1. 提出问题：切值域与切定义域给出的数是否相同，新积分多处理了哪些函数。

2. 交代分黎曼可积函数与反常积分两种情形比较，测度都是Lebesgue测度。

#### 7.3.1 与黎曼积分的关系

###### paragraph：阶梯函数与上下和

1. 说明两种理论在阶梯函数上一致，上下和正是阶梯函数的积分。

2. 回顾Darboux判据，引出用不连续点的测度替代它的判据。

###### paragraph：振幅与不连续点

1. 定义振幅（式`eq:integ-oscillation`），以$\mathbf 1_{[1/2,1]}$为例，并写出不连续点集。

2. 用一句话引出判据。

3. 定理`thm:integ-riemann-lebesgue`陈述Lebesgue判据及两种积分相等。

4. 命名判据并交代三步证明的路线。

5. 第一步由递增加细分割的阶梯函数夹逼得到几乎处处相等，再由完备性得可测，由简单函数递增逼近得两种积分相等。

6. 第二步说明分点之外振幅受上下阶梯函数之差控制，所以不连续点集零测。

7. 第三步由$\{\omega_f\geq\varepsilon\}$紧致零测取有限开覆盖，其余部分分细，分两部分估计上下和之差。

8. 解释三步的意义：共同范围内一致，黎曼可积的障碍是不连续点占正长度。

9. 说明完备性的作用：黎曼可积函数未必Borel可测。

###### paragraph：有理点指示函数

1. 定义Dirichlet函数并算出Lebesgue积分为零，说明它不黎曼可积。

2. 以Cantor集的指示函数对照：不连续点不可数但零测，黎曼可积且积分为零。

3. 配图`fig:integ-dirichlet-function`对比两类不连续点集。

4. 总结决定黎曼可积性的是不连续点集的测度，而非基数或稠密性。

#### 7.3.2 与反常积分的关系

###### paragraph：截断区间的极限

1. 说明反常积分先截断再取极限，新积分直接累计，非负函数的截断积分递增。

2. 定理`thm:integ-improper`陈述非负情形相等与绝对收敛时一致。

3. 说明证明依赖单调收敛定理，放到第7.4.2节。

4. 用$x^{-1/2}$与$x^{-2}$两个例子计算，并说明可正可负函数只在绝对收敛时一致。

###### paragraph：条件收敛不足以保证可积

1. 以$\sin x/x$引出反常积分与Lebesgue积分的区别。

2. 分部积分说明反常积分存在。

3. 按瓣估计绝对值的积分发散，由定理得不Lebesgue可积。

4. 说明正负部分的积分都为$+\infty$，积分不存在。

5. 配图`fig:integ-sinc-improper`画出前几瓣的正负面积。

6. 解读图像，类比条件收敛级数的值依赖次序。

7. 说明测度积分不用次序，只接受绝对收敛，必要时仍可用截断极限表达。

### 7.4 积分与极限

正文：[04-limits.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/04-limits.tex)

1. 提出用近似函数计算积分的需求。

2. 对比有限情形逐项取极限，说明无限情形需要条件，交代本节路线，收敛方式放到第12章。

#### 7.4.1 逐点逼近与积分极限

###### paragraph：逐点收敛与几乎处处收敛

1. 定义逐点收敛，并类比函数作为向量的逐分量收敛。

2. 由积分看不见零测集定义几乎处处收敛。

3. 说明几乎处处的极限只确定到零测集。

4. 说明极限函数可取可测代表。

###### paragraph：积分不随逐点极限收敛的例子

1. 定义尖峰列$f_n=n\mathbf 1_{(0,1/n)}$。

2. 分$x=0$与$x>0$说明逐点收敛到零。

3. 计算每个积分为$1$，极限与积分不交换。

4. 解读配图：矩形形状变化，观察点$x=0.3$的取值为$1,2,3,0,0,\dots$。

5. 配图`fig:integ-spike-mass`同时展示矩形和数列。

6. 说明质量被挤进窄区间，预告三种条件。

#### 7.4.2 单调收敛

###### paragraph：单调收敛定理

1. 说明递增列质量只加入不挤走，由递增简单函数的论证推广。

2. 定理`thm:integ-monotone-convergence`陈述单调收敛（式`eq:integ-monotone-convergence`）。

3. 证明先合并例外集，再用$E_n=\{f_n\geq cs\}$得到反向不等式。

4. 以$f_n=x^{1/n}$、$c=0.8$说明$E_n=[0.8^n,1]$逐步扩大，$c=1$时集合只含一点。

5. 配图`fig:integ-mct-sets`展示曲线与集合$E_n$。

6. 说明积分可为$+\infty$，非负性可放宽到$f_1$可积。

###### paragraph：非负级数与可数区域

1. 由部分和递增得到逐项积分（式`eq:integ-series-termwise`），并得到可数区域分解。

2. 第一个应用：计数测度上的积分即级数，呼应章首的有限和。

3. 第二个应用：逐项积分$-\log(1-x)$，裂项得到$1$。

###### paragraph：反常积分定理的证明

1. 指出下面补上第7.3.2节的依据。

2. 定理`thm:integ-improper`的证明：先得可测性，第1条用单调收敛，第2条用$\lvert f\rvert$与$f^\pm$的黎曼可积性。

#### 7.4.3 Fatou估计

###### paragraph：下极限的积分

1. 说明非负函数的质量只能丢失不能产生，用尾部下确界得到递增列。

2. 定理`thm:integ-fatou`陈述Fatou引理（式`eq:integ-fatou`）。

3. 证明用单调收敛和$g_n\leq f_k$。

###### paragraph：严格不等与单向性

1. 尖峰例子中左边为$0$右边为$1$，说明一般只有单向估计。

2. 取相反数说明非负性不可省，并预告用可积下界处理符号。

#### 7.4.4 支配收敛

###### paragraph：支配收敛定理

1. 说明共同可积上界使质量无处可逃。

2. 定理`thm:integ-dominated-convergence`陈述支配收敛（式`eq:integ-dominated-convergence`）。

3. 证明对$h_n=2g-\lvert f_n-f\rvert$用Fatou引理并消去有限项，复值情形按实部虚部处理。

4. 说明$\int\lvert f_n-f\rvert\to0$强于积分值收敛，并对每个可测子集同时成立。

###### paragraph：共同上界的作用

1. 以$x^n$被常数$1$控制为例，算出积分$1/(n+1)\to0$。

2. 配图`fig:integ-dominating-envelope`对照可控的$x^n$与不可控的尖峰上包络。

3. 尖峰的上包络满足$h\geq1/x-1$，不可积，解释积分极限失败的原因。

4. 说明支配条件充分不必要，一致可积性放到第12章，并给出一致有界的常用特例。

5. 引出比较表。

6. 表`tab:integ-limit-theorems`比较三个结论的条件与结果。

### 7.5 微积分基本定理

正文：[05-fundamental-theorem.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/05-fundamental-theorem.tex)

1. 回顾卷一微积分基本定理的两个方向。

2. 提出新框架下的两个问题，限定在有界闭区间上。

#### 7.5.1 变上限积分的导数

###### paragraph：绝对连续函数

1. 说明需要控制许多不交小区间上的总增量。

2. 定义`def:integ-absolutely-continuous`给出绝对连续（式`eq:integ-ac-length`、`eq:integ-ac-increment`）。

3. 比较一致连续，并以$\sqrt x$的四段区间算出增量和约$0.562$。

4. 配图`fig:integ-absolute-continuity-intervals`展示区间与增量。

5. 说明Lipschitz函数、连续可导函数绝对连续，线性组合封闭。

6. 区分函数的绝对连续与第9章测度的绝对连续。

###### paragraph：变上限积分的绝对连续性

1. 定义变上限积分（式`eq:integ-indefinite`），指出需要小测度集上积分小。

2. 引理`lem:integ-small-sets`陈述积分的绝对连续性。

3. 证明用截断与单调收敛。

4. 由引理得到$G$绝对连续，并以$\sqrt x$为无界导数的例子。

5. 区分$g$只确定到零测集而$G$处处确定，结论只能几乎处处成立。

###### paragraph：Vitali覆盖

1. 用短区间铺满集合的图景引出选择引理。

2. 定义Vitali覆盖。

3. 引理`lem:integ-vitali`陈述结论（式`eq:integ-vitali`）。

4. 证明归纳选取尽量长的区间，用总长有限得$k_n\to0$，再用五倍放大接住漏掉的点。

5. 解读配图中的放大论证。

6. 配图`fig:integ-vitali-cover`用具体区间示意五倍放大。

###### paragraph：单调函数的导数

1. 定义四个Dini导数。

2. 说明积分的平移不变性。

3. 用一句话说明单调函数的全局约束迫使差商收敛，引出定理。

4. 定理`thm:integ-monotone-differentiable`陈述几乎处处可导及积分上界（式`eq:integ-monotone-derivative-bound`）。

5. 证明用两次Vitali选择夹出$vs\leq us$，由$\tilde F$得四导数相等，再用Fatou引理与平移得积分估计。

6. 用阶跃函数说明只是不等式。

###### paragraph：变上限积分的导数

1. 交代证明路线需要判零引理。

2. 引理`lem:integ-vanishing-intervals`陈述区间积分全为零的函数几乎处处为零。

3. 证明取Borel代表，用$\pi$-$\lambda$定理把区间扩展到Borel集。

4. 引出主要结论。

5. 定理`thm:integ-lebesgue-differentiation`陈述Lebesgue微分定理（式`eq:integ-lebesgue-differentiation`）。

6. 证明先处理有界非负情形（支配收敛与判零），再用截断处理一般非负情形。

7. 解释局部平均恢复函数值，与卷一比较。

8. 以$g=\mathbf 1_{[0,1]}$在$[0,2]$上计算$G=\min\{x,1\}$，例外集是单点。

9. 以$\mathbf 1_{\mathbb Q}$说明“几乎处处”不能改成“处处”。

#### 7.5.2 由导数恢复函数

###### paragraph：有界变差与导数的存在

1. 说明第二个方向先要确认$F'$存在且可积，定义变差与有界变差函数。

2. 引理`lem:integ-ac-bv`陈述绝对连续函数有界变差且为单调函数之差。

3. 证明等分区间估计变差，用变差函数分解。

4. 由单调函数定理得$F'$几乎处处存在且可积。

###### paragraph：零导数引理

1. 把恢复公式归结为零导数引理，并说明绝对连续性的作用。

2. 引理`lem:integ-zero-derivative`陈述结论。

3. 证明用Vitali选择，选中区间由导数为零控制，间隙由绝对连续性控制。

###### paragraph：恢复公式

1. 引出双向刻画。

2. 定理`thm:integ-ftc`陈述Lebesgue微积分基本定理（式`eq:integ-ftc`）。

3. 证明合并前面的结论。

4. 命名定理，说明绝对连续函数恰为可积函数的变上限积分加常数。

5. 说明恢复公式需要一点的函数值和一个导数代表。

6. 以$\lvert x\rvert$在$[-1,1]$上计算恢复出$F(0)=0$、$F(1)=1$。

###### paragraph：Cantor函数

1. 构造分段线性逼近$c_n$。

2. 由单调性得$\sup\lvert c_{n+1}-c_n\rvert\leq2^{-n}$，一致收敛到Cantor函数，并说明它的性质。

3. 配图`fig:integ-cantor-function`展示逼近过程和第二步的区间与增量。

4. 计算$\int c'=0\neq1$，并直接从定义说明它不绝对连续。

5. 用Cantor函数分开连续、有界变差、绝对连续，写出蕴含链（式`eq:integ-regularity-chain`）及反例。

6. 指出它作为奇异连续测度在第9章的用途。

### 7.6 累次积分

正文：[06-iterated-integrals.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/06-iterated-integrals.tex)

1. 指出先后积分与双重级数都把联合累计拆成依次累计。

2. 以有限矩阵的两种求和次序作类比，预告无穷矩阵的反例并交代路线。

#### 7.6.1 乘积测度

###### paragraph：可测矩形与乘积$\sigma$代数

1. 定义可测矩形，由它们生成$\sigma$代数。

2. 定义`def:integ-product-sigma`给出乘积$\sigma$代数。

3. 以$A$由两段组成的矩形说明边可以是任意可测集，面积为$1.8$。

4. 说明矩形之交仍是矩形，构成$\pi$系统。

5. 配图`fig:integ-product-rectangles`展示两块组成的可测矩形和圆盘的矩形逼近。

6. 证明欧氏空间上乘积$\sigma$代数等于Borel代数（式`eq:integ-borel-product`）。

###### paragraph：截面

1. 定义集合截面与函数截面。

2. 以圆环说明截面形状取决于位置，引出可测性。

3. 引理`lem:integ-section-measurable`陈述截面可测。

4. 证明说明截面与补、可数并交换，矩形的截面可测。

###### paragraph：截面测度的可测性

1. 把乘积测度的候选写成切片累计，指出需要$x\mapsto\nu(E_x)$可测。

2. 引理`lem:integ-section-measure`陈述$\sigma$有限时截面测度可测。

3. 证明先在有限测度下用$\pi$-$\lambda$定理逐条核对，再用$\sigma$有限分解。

###### paragraph：乘积测度的构造

1. 说明沿两个坐标累计得到两个候选。

2. 定理`thm:integ-product-measure`陈述存在唯一性与两种累计（式`eq:integ-product-rectangle`、`eq:integ-product-sections`）。

3. 证明逐项积分得测度，核对矩形取值，再用$\pi$系统上的唯一性。

4. 定义`def:integ-product-measure`给出乘积测度。

5. 引出网格验证，两种切法对应先行后列。

6. 例`ex:integ-product-grid`在$2\times3$网格上两种切法都得到$12$。

###### paragraph：与Lebesgue测度的关系

1. 由唯一性得$\lambda\otimes\lambda=\lambda_2$，说明$\mathbb R^d$上积分可逐坐标计算。

###### paragraph：乘积集合族与完备化

1. 用$S\times\{0\}$说明乘积$\sigma$代数未必完备。

2. 说明完备化下不能默认截面可测，例外限制在零测参数集上。

#### 7.6.2 Tonelli定理

###### paragraph：非负函数的换序

1. 说明沿构造步骤推广，非负贡献不抵消，定义累次积分。

2. 定理`thm:integ-tonelli`陈述可测性与三者相等（式`eq:integ-tonelli`）。

3. 证明分指示函数、简单函数、递增极限三步。

4. 说明换序的用处，引出$e^{y^2}$的例子。

5. 例`ex:integ-tonelli-swap`换序算得$(e-1)/2$。

6. 解读配图：两种切片方式决定新的积分限。

7. 配图`fig:integ-section-swap`展示三角形的两种截面。

###### paragraph：完备化下的Tonelli定理

1. 说明完备化可测时结论改为几乎所有参数。

2. 第一步找乘积可测的替身。

3. 第二步由$\int\nu(N_x)=0$把零测影响限制在参数上。

4. 由替身得到结论，并指出$\mathbb R^d$上Lebesgue可测函数属于这种情形。

###### paragraph：$\sigma$有限条件

1. 用对角线与计数测度构造反例的对象。

2. 两种次序得$1$与$0$，指出唯一性论证的缺口。

###### paragraph：非负双重级数

1. 取计数测度得到非负双重级数总可换序，预告有正有负时的差别。

#### 7.6.3 Fubini定理

###### paragraph：绝对可积函数的换序

1. 说明抵消可能依赖次序，先对$\lvert f\rvert$核对绝对可积性。

2. 定理`thm:integ-fubini`陈述条件（式`eq:integ-fubini-condition`）与三条结论（式`eq:integ-fubini`）。

3. 证明对$\lvert f\rvert$用Tonelli，定义例外集$N$，对$f^\pm$用Tonelli并相减，复值按实部虚部。

4. 解释内层积分在零测例外集上取零的原因，并说明完备化下的情形。

###### paragraph：缺少绝对可积时的反例

1. 写出无穷矩阵$a_{i,j}$。

2. 按行累计得$0$。

3. 按列累计得$1$。

4. 配图`fig:integ-fubini-counterexample`标出矩阵的左上角及行和、列和。

5. 指出绝对和发散是原因，与有限矩阵形成对比。

6. 总结使用Fubini定理的标准步骤。

### 7.7 含参积分

正文：[07-parametric-integrals.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/07-parametric-integrals.tex)

1. 提出参数连续性和求导的问题。

2. 说明问题可化为函数列的积分极限，支配收敛是主要工具。

#### 7.7.1 积分对参数的连续性

###### paragraph：连续性定理

1. 设定含参积分（式`eq:integ-parametric`），指出需要与参数无关的可积上界。

2. 定理`thm:integ-parameter-continuity`陈述连续性条件。

3. 证明用序列检验和支配收敛。

4. 说明控制要覆盖参数邻域，零测集要与参数无关。

5. 以$e^{-x}\cos(tx)$为例验证。

###### paragraph：控制失效的情形

1. 以$te^{-tx}$说明$F$在$0$处不连续。

2. 解读配图：质量向右摊开，上包络$1/(ex)$不可积。

3. 对比尖峰例子。

4. 配图`fig:integ-parameter-continuity`展示四条曲线与包络的切点。

#### 7.7.2 积分号下求导

###### paragraph：求导定理

1. 说明差商的控制由中值定理转化为导数的控制。

2. 定理`thm:integ-differentiation-under-integral`陈述条件与结论（式`eq:integ-differentiation-under-integral`）。

3. 证明先由中值定理得可积性，再对差商用支配收敛。

4. 说明控制条件可局部化。

5. 引出逐阶手算的例子。

6. 例`ex:integ-gamma-derivatives`由$\int e^{-tx}=1/t$逐阶求导得到$n!/t^{n+1}$。

###### paragraph：偏导数逐点存在不等于可以交换

1. 以$t^3e^{-t^2x}$算出$F(t)=t$、$F'(0)=1$。

2. 算出$\partial_tf(x,0)=0$，交换失败。

3. 求出导数的上包络$1/(ex)$，说明控制必须覆盖参数邻域。

#### 7.7.3 变动区域上的积分

###### paragraph：变限的一元积分

1. 说明变化来自内部与边界两部分。

2. 定理`thm:integ-variable-limits`陈述变限积分的求导（式`eq:integ-variable-limits`）。

3. 证明把增量拆成三部分，内部用支配收敛，边界用连续性。

4. 说明两个边界项的符号。

5. 以$F(t)=\int_0^txt\,\mathrm dx$在$t=1$、$h=0.25$处把增量分成$0.5$、$0.125$、$0.3516$三块。

6. 按定理算出$3/2$，并比较差商。

7. 配图`fig:integ-moving-domain`画出原有面积、内部变化和边界新添三部分。

8. 与卷二在连续可微条件下的公式比较。

###### paragraph：有参数的多元区域

1. 用参数化$\Phi_t$和换元把变动区域化为固定区域。

2. 说明两类条件及一元情形的对应。

3. 说明边界通量形式需要散度定理，指向卷二。

### 7.8 本章小结

正文：[08-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/02-integration/08-summary.tex)

1. 回应章首问题，总结积分的定义、实值与复值情形及几乎处处等价类。

2. 总结基本性质各自的条件。

3. 总结与黎曼积分、反常积分的关系。

4. 总结积分与极限交换的三个结论。

5. 总结微积分基本定理与Cantor函数标出的边界。

6. 总结乘积测度、Tonelli与Fubini定理及含参积分的条件。

7. 说明第9章的用途及第9、10章的分工。

## 第8章 弱导数

正文入口：[03-smoothing-and-weak-derivatives.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/03-smoothing-and-weak-derivatives.tex)，章内依次输入[01-convolution-smoothing.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/03-smoothing-and-weak-derivatives/01-convolution-smoothing.tex)、[02-weak-derivatives.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/03-smoothing-and-weak-derivatives/02-weak-derivatives.tex)、[03-mollification-derivatives.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/03-smoothing-and-weak-derivatives/03-mollification-derivatives.tex)、[03-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/03-smoothing-and-weak-derivatives/03-summary.tex)。

章职责与主线：怎样给只在几乎处处意义下确定的局部可积函数定义导数？先用卷积建立局部磨光，再由分部积分定义弱导数，把测试函数判别用于唯一性。以折点、跳跃与一维积分恢复说明定义的含义，最后证明磨光能同时在局部逼近函数与它的弱导数。

1. 从阶跃函数、绝对值函数和几乎处处确定的测量信号进入，指出逐点差商的局限。

2. 把导数移到测试函数上，由分部积分引出用局部可积函数表示导数的问题。

3. 说明磨光值本身就是测试积分，局部逼近用于证明弱导数唯一；随后比较折点与跳跃，并证明磨光与求导交换。

4. 第7章提供积分工具；第21章控制全域$L^p$函数误差，第22章同时控制函数与各阶弱导数的全域误差。

### 8.1 卷积光滑化

正文：[01-convolution-smoothing.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/03-smoothing-and-weak-derivatives/01-convolution-smoothing.tex)

1. 以阶跃函数在原点断开进入，说明邻域内光滑权重的平均可消除断点，需要先规定可平均的函数与权重。

2. 约定记号：$x,y,z\in\mathbb R^d$不加粗，$\Omega$为非空开集，$\operatorname{dist}(x,\Omega^{c})$在$\Omega=\mathbb R^d$时取$+\infty$。

#### 8.1.1 局部可积函数与测试函数

1. 以$(0,1)$上的$1/x$说明局部平均只需局部可积，从而引出定义。

2. 定义局部可积：每个紧集上$\int_K\lvert f\rvert<\infty$，几乎处处相等者视为同一元素。

3. 核对$1/x\in L^1_{\mathrm{loc}}(0,1)$但不可积，说明函数可在边界附近任意增大。

4. 把$1/x$放到实轴上不再局部可积，说明局部可积依赖区域。

###### paragraph：支撑与测试函数

1. 说明权重须只读内部值、在分部积分中不留边界项，因而要求在边界附近恒为零。

2. 定义支撑与$C_c^\infty(\Omega)$。

3. 由紧集与不交闭集距离为正，说明测试函数在边界附近恒为零。

4. 给出估计式`eq:weakd-local-pairing`，说明局部可积正是使乘测试函数再积分有意义的条件，且只读等价类信息。

###### paragraph：光滑隆起函数

1. 说明解析函数不能作测试函数，需要一个在某点全部导数为零却不恒零的光滑函数。

2. 定义$E(s)=\exp(-1/s)$（$s>0$），归纳写出$E^{(k)}=P_k(1/s)\exp(-1/s)$及求导递推。

3. 由$t^m\mathrm e^{-t}\to0$得$E^{(k)}(s)\to0$（$s\to0^+$）。

4. 用差商逐阶核对$E^{(k)}(0)=0$，得到$E$光滑且Taylor级数恒零而不等于自身。

5. 以$1-\lvert x\rvert^2$代入得隆起函数式`eq:weakd-bump`。

6. 平移缩放得到任意内点附近、支撑任意小的测试函数。

7. 说明图的三步构造。

8. 配图`fig:weakd-bump`：$E(s)$、$\psi$与放入$\Omega=(0,3)$的测试函数及其支撑。

#### 8.1.2 卷积

1. 说明局部平均的权重只依赖相对位置，从熟悉的数列滑动平均入手。

2. 写出权重$(\frac14,\frac12,\frac14)$的滑动平均式`eq:weakd-moving-average`，并对台阶向量算出$b_{-1},b_0,b_1,b_2$。

3. 说明台阶被摊开，权重总和为$1$使常数向量不变。

4. 配图`fig:weakd-moving-average`：台阶向量、权重与平均结果。

5. 让下标连续变化，引出函数作为“每点一个分量”的向量。

6. 表`tab:weakd-dictionary`：数列滑动平均与卷积的对应。

7. 指出类比的边界：单点在积分中没有权重，卷积只读等价类。

###### paragraph：平移与缩放的积分规则

1. 说明卷积计算要用变量替换，固定记号$h,a,\lambda_d$。

2. 由矩形在平移、反射、缩放下的变化得到外测度的变化。

3. 得到可测集映成可测集及三条测度规则。

4. 由指示函数、简单函数、单调收敛推广到函数积分的规则式`eq:weakd-translation-scaling`。

###### paragraph：卷积的定义

1. 定义卷积式`eq:weakd-convolution`，指出被积函数未必可积。

2. 处理Borel情形的可测性。

3. 说明在Borel零测集上改值只影响$\mathbb R^{2d}$中的零测集。

4. 定理`thm:weakd-convolution-l1`：可积函数的卷积几乎处处有定义、可积，满足式`eq:weakd-young-l1`并可交换。

5. 证明第一步：Tonelli定理算出二重积分有限。

6. 证明第二步：几乎处处$G(x)<\infty$。

7. 证明第三步：由Fubini定理得可积与式`eq:weakd-young-l1`。

8. 证明第四步：替换$y\mapsto x-y$得交换律。

9. 以$f=g=1$说明可积性不可少，并指出紧支撑有界核时只需局部可积。

10. 引出可手算的例子。

11. 例`ex:weakd-box-convolution`：两个盒函数卷积算出三角形，面积$1$等于积分之积。

12. 解释盒子滑动时重叠长度连续变化，两个不连续函数卷积后连续。

13. 配图`fig:weakd-convolution-box`：$x=0.5$与$x=1.5$的重叠及三角形结果。

#### 8.1.3 局部磨光

1. 说明平均邻域须留在$\Omega$内，这决定磨光的定义域。

###### paragraph：磨光核与磨光

1. 归一化隆起函数得式`eq:weakd-mollifier`，用缩放规则核对积分为$1$。

2. 说明$\varepsilon$减小时的形状变化，定义磨光核的一般要求。

3. 给出一维常数$c_1$、峰值及矩$m_1\approx0.3345$、$m_2\approx0.1581$，并指出$\rho$为偶函数。

4. 定义$\Omega_\varepsilon$与磨光式`eq:weakd-mollification`。

5. 说明积分有限、磨光是球上的加权平均，并与卷积一致。

6. 说明定义域缩小的原因，引用图的(a)。

7. 配图`fig:weakd-interior`：$\Omega_\varepsilon$与越界的球；紧集$K$与邻域$K'$。

###### paragraph：磨光函数的光滑性

1. 说明导数可全部移到核上，只需检查积分号下求导的条件。

2. 定理`thm:weakd-mollification-smooth`：$f_\varepsilon\in C^\infty(\Omega_\varepsilon)$及式`eq:weakd-mollifier-derivative`，并引入多重指标。

3. 证明第一步：固定$x_0$与紧集$K$，把被积函数限于$K$。

4. 证明第二步：对一阶偏导给出可积控制并用积分号下求导。

5. 证明第三步：对阶数归纳。

6. 证明第四步：由含参积分的连续性得到偏导连续。

7. 指出光滑性来自核，转入$\lvert x\rvert$的手算。

8. 手算$x\geq\varepsilon$时$f_\varepsilon(x)=x$，$\lvert x\rvert\geq\varepsilon$处磨光不变。

9. 手算$f_\varepsilon(0)=\varepsilon m_1$，$\varepsilon=0.5$时约$0.167$，并给出符号函数的相应结果。

10. 配图`fig:weakd-mollifier`：$\rho_\varepsilon$、$\lvert x\rvert$的磨光与$\operatorname{sgn}$的磨光。

#### 8.1.4 平移的积分连续性

1. 说明磨光误差由平移误差控制，对比逐点误差大而积分误差小。

2. 以$\mathbf 1_{[0,1]}$平移$h=0.2$的条带给出积分误差$0.4$，提出一般结论。

###### paragraph：集合的开集外逼近与紧集内逼近

1. 把问题归结为用矩形有限并逼近有限测度集。

2. 引理`lem:weakd-regularity`：外逼近与内逼近。

3. 证明外逼近。

4. 证明内逼近的取$m$与外逼近$Q\setminus A_m$。

5. 证明$K=Q\setminus V$满足内逼近。

6. 说明开集是可数个有理开矩形之并，由紧性取有限覆盖。

7. 得到矩形有限并的逼近式`eq:weakd-box-approx`，解释外逼近与内逼近的分工。

###### paragraph：平移误差趋零

1. 设定矩形$R$、边长与平移量。

2. 分析$(R+h)\setminus R$被$d$块矩形盖住。

3. 互换角色得式`eq:weakd-box-translation`，一维时为$2\lvert h\rvert$。

4. 二维数值例：$\ell=(2,1)$，$h=(0.2,0.1)$，实际对称差$0.76$，上界$0.8$。

5. 配图`fig:weakd-translation`：一维条带与二维对称差。

6. 引出一般可积函数的定理。

7. 定理`thm:weakd-translation-continuity`：式`eq:weakd-translation-modulus`。

8. 证明第一步：用简单函数逼近$F$。

9. 证明第一步续：用矩形有限并替换，得$\int\lvert F-u\rvert<2\eta$。

10. 证明第二步：三角不等式得$\omega_F(h)<4\eta+\omega_u(h)$。

11. 证明第三步：把$\mathbf 1_{E_i}$的平移误差拆到各矩形。

12. 证明第三步续：有限和趋零，$h$足够小时$\omega_F(h)<5\eta$。

13. 对比积分误差与逐点误差。

#### 8.1.5 磨光的局部逼近

1. 说明只在紧集上比较，思路是截断后写成平移误差的平均。

2. 定理`thm:weakd-local-approximation`：式`eq:weakd-local-approximation`。

3. 证明第一步：取$\delta_0=\min\{\delta,1\}$，构造$K'$与截断$F$。

4. 证明第二步：把误差写成平移误差的加权平均。

5. 证明第三步：Tonelli定理与权重非负、总量为$1$。

6. 解释核非负且积分为$1$的作用及去掉条件的后果。

7. 例`ex:weakd-step-mollification`的前半：写出$H_\varepsilon$及积分误差的分解。

8. 例的中段：由偶性与Tonelli定理算得积分误差恰为$\varepsilon m_1$。

9. 例的后段：逐点最大误差恰为$\tfrac12$。

10. 说明两种误差的对比。

11. 配图`fig:weakd-step-error`：$H_\varepsilon$的形状与两种误差随$\varepsilon$的变化。

12. 由局部磨光转入弱导数唯一性中的测试函数判别。

### 8.2 弱导数

正文：[02-weak-derivatives.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/03-smoothing-and-weak-derivatives/02-weak-derivatives.tex)

1. 对比$\lvert x\rvert$与阶跃函数，说明逐点导数分不清两种情形，改用积分描述变化。

#### 8.2.1 经典导数的测试恒等式

1. 由数列前向差分的分部求和式说明导数转移是转置关系。

2. 用$a_k=k^2$与有限非零权重核对两端均为$19$。

3. 指出有限非零权重无边界项，转入函数情形。

4. 引理`lem:weakd-integration-by-parts`：式`eq:weakd-integration-by-parts`、`eq:weakd-repeated-parts`。

5. 证明第一步：$u=f\varphi$补零为紧支撑$C^1$函数。

6. 证明第二步：沿第$j$方向用微积分基本定理，再用Fubini定理。

7. 证明第三步：乘积法则得一阶恒等式。

8. 证明第四步：对阶数归纳。

9. 解释方向、符号与边界项三个约定。

10. 指出右端不出现$f$的导数，只要求$f$局部可积。

#### 8.2.2 弱导数的定义

1. 反问能否用局部可积函数代替左端的导数。

2. 定义`def:weakd-weak-derivative`与式`eq:weakd-weak-derivative`。

###### paragraph：测试函数判别

1. 两个候选弱导数之差与每个测试函数的乘积积分为零，由此引出判零问题。

2. 说明测试积分读出局部加权平均，单个测试积分可能因正负抵消为零。

3. 配图`fig:weakd-test-probe`：宽探针读数为零，窄探针读数约$0.425$。

4. 指出至多几乎处处为零，磨光值本身就是测试积分。

5. 定理`thm:weakd-test-criterion`：与全部测试函数积分为零的局部可积函数几乎处处为零。

6. 证明第一步：磨光值是测试积分，$h_\varepsilon\equiv0$。

7. 证明第二步：由局部逼近得紧集上$\int_K\lvert h\rvert=0$。

8. 证明第三步：可数个紧集填满$\Omega$。

9. 说明最后一步不能省及复值情形。

10. 得到等价类由全部测试积分决定的识别结论，并用于弱导数唯一性。

###### paragraph：唯一性和基本性质

1. 定理`thm:weakd-uniqueness`：几乎处处唯一，与经典导数相容。

2. 证明(1)：相减后用测试函数判别。

3. 证明(2)：由式`eq:weakd-repeated-parts`。

4. 说明唯一的是等价类，引出对比表。

5. 表`tab:weakd-classical-weak`：经典导数与弱导数的对比。

6. 说明弱导数的线性。

7. 推出与光滑函数相乘的乘积法则。

#### 8.2.3 弱导数与分布导数

1. 交代用两个函数检验定义，结局不同。

###### paragraph：尖点

1. 在原点两侧分部积分，得$\lvert x\rvert$的弱导数是$\operatorname{sgn}x$，四个端点项都为零。

2. 取$C^1$紧支撑函数$\varphi=(1-x^2)^2(1+x)$准备手算，说明只用到一次分部积分。

3. 算出左端为$-\frac13$。

4. 算出右端为$-\frac13$，两端相等。

5. 配图`fig:weakd-abs-sign`：$\lvert x\rvert$、$\operatorname{sgn}x$及后面一维恢复用的有向面积。

6. 指出端点项相消靠连续性，转入跳跃。

###### paragraph：跳跃

1. 算出式`eq:weakd-step-derivative`，并用上面的$\varphi$核对。

2. 说明零函数不满足要求，提出任何局部可积函数都不行。

3. 例`ex:weakd-step-no-weak-derivative`：缩窄测试函数与支配收敛导出矛盾。

4. 解释机制，联系点质量$\delta_0$。

5. 由$H_\varepsilon'=\rho_\varepsilon$的尖峰说明同一现象。

6. 配图`fig:weakd-step-spike`：$\rho_\varepsilon$的尖峰，缩窄测试函数与$g$的积分面积。

7. 推出$\lvert x\rvert$没有二阶弱导数。

###### paragraph：分布导数

1. 定义分布导数式`eq:weakd-distributional-derivative`。

2. 对比有限维泛函可表示为内积，指出这里未必能由函数表示。

3. 表`tab:weakd-distribution-examples`：三个函数的分布导数与弱导数。

4. 把弱导数刻画为能由局部可积函数表示的分布导数，说明本章使用分布导数的范围。

#### 8.2.4 一维弱导数与绝对连续性

1. 以$x=-1,y=0.5$算出$\lvert x\rvert$可由导数积分恢复，阶跃函数不能。

2. 提出“有可积弱导数”与“有绝对连续代表”等价，转入弱导数为零的情形。

3. 引理`lem:weakd-zero-derivative`：弱导数为零的函数几乎处处为常数。

4. 证明第一步：积分为零的测试函数是某测试函数的导数。

5. 证明第二步：分解任意测试函数。

6. 证明第三步：得到$f-c$与全部测试函数积分为零。

7. 指出积分为零恰是原函数紧支撑的条件。

8. 配图`fig:weakd-primitive`：积分为零时原函数回到零，积分非零时停在正高度。

9. 引出等价定理。

10. 定理`thm:weakd-absolute-continuity`：式`eq:weakd-integral-representation`。

11. 证明第一步：变上限积分$G$以$g$为弱导数。

12. 证明必要性。

13. 证明充分性。

14. 证明唯一性。

15. 说明端点值属于连续代表，高维的情形见第22章。

16. 局部可积假设下得到内部紧区间上的结论。

17. 以$\ln x$说明不能延拓到端点。

18. 例`ex:weakd-power`：$x^{1/2}$的弱导数在$0$附近无界；阶跃函数没有绝对连续代表。

### 8.3 磨光的求导规则

正文：[03-mollification-derivatives.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/03-smoothing-and-weak-derivatives/03-mollification-derivatives.tex)

1. 由图的现象提出先磨光再求导与先取弱导数再磨光相同。

2. 定理`thm:weakd-mollification-commute`：式`eq:weakd-mollification-commute`。

3. 证明第一步：$\varphi_x$的导数带符号。

4. 证明第二步：用弱导数定义于$\varphi_x$。

5. 说明定义中“所有测试函数”在此被具体用上。

###### paragraph：函数与导数的同时逼近

1. 把交换规则与局部逼近结合。

2. 定理`thm:weakd-simultaneous-approximation`：式`eq:weakd-simultaneous-approximation`。

3. 证明第一步：光滑性与第一个极限。

4. 证明第二步：对弱导数用局部逼近。

5. 手算$\lvert x\rvert$的导数误差$2\varepsilon m_1$。

6. 由偶性写出$A=f_\varepsilon-f\geq0$。

7. 算出函数误差$\varepsilon^2m_2$。

8. 说明两种误差的阶不同。

9. 表`tab:weakd-simultaneous-errors`：三个$\varepsilon$下的误差数值。

10. 说明阶跃函数的导数不在积分意义下收敛。

11. 指明局部逼近的范围，全局光滑稠密性在第22章。

### 8.4 本章小结

正文：[03-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/03-smoothing-and-weak-derivatives/03-summary.tex)

1. 回顾分部积分怎样产生定义弱导数的测试恒等式。

2. 将测试函数判别用于唯一性，说明局部磨光收敛如何把零测试积分变成几乎处处为零的结论；指出弱导数与经典导数相容。

3. 总结尖点与跳跃区分弱导数与分布导数。

4. 总结一维绝对连续代表，以及磨光能同时局部逼近函数和弱导数。

5. 分清第21章的全域$L^p$函数误差与第22章对函数和各阶弱导数的全域误差，再转向测度的密度。

## 第9章 测度的密度

正文入口：[04-measure-densities.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities.tex)，章内依次输入[01-absolute-continuity-singularity.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/01-absolute-continuity-singularity.tex)、[02-relative-density.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/02-relative-density.tex)、[03-decomposition.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/03-decomposition.tex)、[04-density-rules.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/04-density-rules.tex)、[05-density-computation.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/05-density-computation.tex)、[06-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/06-summary.tex)。

章职责与主线：本章在同一可测空间上比较两个测度，研究目标测度何时能写成参考测度的加权积分、权重怎样计算、积分怎样改写，全章以有限点集上的非负向量与对角矩阵作类比，并说明类比在单点质量为零时失效。第一节只用零测集定义绝对连续与相互奇异；第二节由权重生成测度、定义相对密度，再证明Radon–Nikodym定理并处理有限有符号测度；第三节作Lebesgue分解并在实轴上分出原子、绝对连续与奇异连续成分；第四节建立换测度公式与线性组合、链式、倒数规则；第五节由点质量之比和累积函数的导数计算密度。测度构造与Hahn、Jordan分解回用第6章，积分与绝对连续函数回用第7章，沿映射转移质量留给第10章。

1. 以$[0,1]$上均匀、向右堆积和部分集中于一点的质量进入，说明前两种是长度的倍数，而点质量不能由长度乘倍数得到。

2. 由物理密度的类比提出本章问题：目标测度何时能写成参考测度的加权积分，权重怎样算，积分怎样改写。

3. 说明有限点集上测度是非负向量、权重是逐分量比值，困难在无限集合上的$0/0$，要用集合上的积分代替逐点比值。

4. 说明前三节的路线：只看零测集比较两种关系，由权重生成测度并用Radon–Nikodym定理回答存在唯一，再把一般测度拆成有权重部分与奇异部分。

5. 说明后两节：建立换测度公式及线性组合、链式、倒数规则，由点质量之比和累积函数导数计算密度，并说明导数恢复不了点质量与奇异连续质量。

6. 划定范围：测度都在同一空间上，测度构造与Hahn、Jordan分解来自第6章，积分与绝对连续函数来自第7章，质量沿映射转移属于第10章。

### 9.1 绝对连续与相互奇异

正文：[01-absolute-continuity-singularity.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/01-absolute-continuity-singularity.tex)

1. 说明比较测度时最基本的信息是它们怎样对待可忽略的集合，这一比较只看是否为零，不涉及积分。

2. 在有限点集上把测度写成非负向量，说明$\mu(A)=0$恰好表示$A$中下标全是零分量。

3. 比较零分量位置得到两种极端情形，引出表`tab:dens-zero-patterns`。

4. 表`tab:dens-zero-patterns`对照绝对连续、相互奇异在向量与一般测度上的形式。

5. 指出向量类比的失效：长度下单点分量全为零，一般定义必须对每个可测集提出要求。

6. 约定记号：$\lambda$为实轴Lebesgue测度，$\lambda|_E$为限制测度（仍定义在整条实轴上），$\delta_a$为单位点质量。

#### 9.1.1 测度的绝对连续

1. 以“参考测度忽略的集合目标也忽略”说明几乎处处结论可以传递，并预告这是加权表示的前提。

2. 定义绝对连续$\nu\ll\mu$（式`eq:dens-ac-def`）与等价测度$\mu\sim\nu$。

3. 解释关系有方向、参考测度写在右边，只比较是否为零而不比较非零值；等价只表示零测集族相同。

4. 例子`ex:dens-two-point`：两点空间上写成向量$(1,1)$与$(1,0)$，$\delta_0\ll\delta_0+\delta_1$而反向不成立；$2\delta_0+5\delta_1$与$\delta_0+\delta_1$等价但质量不同。

5. 指出参考测度不必是Lebesgue测度；以$\lambda$为参考时单点检查足以否定$\delta_0\ll\lambda$，但一般不够。

6. 例子`ex:dens-two-intervals`：$\lambda|_{[0,1]}$与$\lambda|_{[2,3]}$单点质量都为零却互不绝对连续，而$\lambda|_{[0,1]}\ll\lambda$，用可数可加性解释单点检查失败的原因。

7. 配图`fig:dens-absolute-continuity`对照两例：(a)由有无柱子判断，(b)单点无柱子，只能看整段区间。

###### paragraph：与函数的绝对连续

1. 区分第7章函数的绝对连续与测度的绝对连续，预告9.5.2说明单调函数绝对连续当且仅当其增量测度相对于$\lambda$绝对连续。

2. 陈述有限目标测度的$\varepsilon$-$\delta$刻画（式`eq:dens-epsilon-delta`），说明零的比较在$\nu$有限时带来小量的比较。

3. 证明前半：由刻画取$\mu(A)=0$得绝对连续；反设$\varepsilon$无对应$\delta$，取$\mu(A_n)<2^{-n}$、$\nu(A_n)\geq\varepsilon$。

4. 证明后半：令$B=\bigcap_m\bigcup_{n\geq m}A_n$，由次可加性得$\mu(B)=0$，由有限测度的从上连续性得$\nu(B)\geq\varepsilon$，矛盾；以密度$x^{-1}$说明有限性不可少。

#### 9.1.2 测度的相互奇异

1. 以与绝对连续相对的另一极端引入，定义测度集中在可测集上。

2. 定义相互奇异$\mu\perp\nu$（式`eq:dens-singular-def`）。

3. 说明定义对称，直观上是一个可测集把两种质量分开。

4. 以$\lambda|_{[0,1]}$与$\tfrac12\delta_{1/2}$为例，说明相互奇异不要求位置分开。

5. 比较两种关系检查的不同事项，证明二者同时成立只能是零测度。

6. 以$\lambda|_{[0,1]}+\delta_2$相对$\lambda$既不绝对连续也不奇异，预告9.3的分解，并与向量按下标分解对照。

###### paragraph：集中集合与闭支撑

1. 指出把相互奇异想象成距离分开是错误的；定义Borel测度的闭支撑，说明它是闭集。

2. 以$\lambda|_{[0,1]}$与$\delta_{1/2}$的闭支撑相交而测度奇异为例，引出更极端的例子。

3. 例子`ex:dens-rationals`：以$\mathbb Q$与$\mathbb Q+\sqrt2$上的加权点质量构造两个概率测度，证明两集合不交从而相互奇异；两集合都稠密，闭支撑都是整条实轴。

4. 配图`fig:dens-mutually-singular`：(a)点质量在区间内部，(b)两组点交错而分离集不是区间。

5. 证明闭支撑不交蕴含相互奇异（闭支撑补集是可数个有理零测球之并）。

6. 说明这是充分非必要条件，并指出例中两测度都与$\lambda$相互奇异。

### 9.2 相对密度

正文：[02-relative-density.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/02-relative-density.tex)

1. 说明绝对连续没有给出函数；本节先由权重得到测度、定义相对密度，再问反方向，由Radon–Nikodym定理回答$\sigma$有限时绝对连续恰是所需条件且权重几乎处处唯一。

#### 9.2.1 由密度生成测度

1. 提出用权重函数从参考测度得到新测度的问题，交代顺序：有限点集上的乘数、积分推广、几乎处处确定。

###### paragraph：有限点集上的质量之比

1. 三点集上计算目标相对计数测度和相对权重$(2,1,1)$的乘数。

2. 把乘数写成对角矩阵乘向量，并核对$\nu(\{a,b\})=0.7$。

3. 配图`fig:dens-mass-ratio`：目标不变而参考改变时乘数改变，乘数是目标相对参考的换算比例。

4. 说明长度测度下单点质量相除成为$0/0$，对角矩阵类比失效，只能保留“集合上加权累计得到目标质量”，并约定$\int_Ah\,\mathrm d\mu$的含义。

###### paragraph：加权测度

1. 预告“给定权重产生测度”总是可行，相当于对角矩阵乘向量。

2. 定理`thm:dens-weighted-measure`：非负可测$h$生成的$\nu_h$（式`eq:dens-weighted`）是测度且$\nu_h\ll\mu$。

3. 证明：空集为零；不交并上$h\mathbf 1_A$逐点为级数，由单调收敛逐项积分得可数可加；$\mu$零测集上积分为零得绝对连续。

4. 指出证明不需要任何有限性，$\nu_h$可能不$\sigma$有限；能由参考加权得到的测度都相对于参考绝对连续。

5. 定义相对密度（Radon–Nikodym密度）$\mathrm d\nu/\mathrm d\mu$与参考测度（式`eq:dens-definition`）。

6. 说明密度数值同时依赖目标与参考，记号不是坐标导数而是换算权重，并由定理得出密度存在的必要条件$\nu\ll\mu$。

###### paragraph：几乎处处版本

1. 说明几乎处处相等的权重生成同一测度，以$1$与$1+\mathbf 1_{\mathbb Q\cap[0,1]}$为例。

2. 结论：密度只确定到$\mu$零测集，逐点断言只在几乎处处意义下有意义，并与有限点集逐点确定对比。

3. 例子`ex:dens-piecewise`：分段常值密度在每块上乘系数累计，核对总质量$1$与$\nu_h([1/4,3/4])=1/2$。

4. 配图`fig:dens-weighted-measure`：(a)面积表示质量，(b)零测点改值不改变面积。

5. 说明概率质量函数与概率密度函数分别是相对计数测度和Lebesgue测度的密度（引卷七），一般密度总积分为$\nu(X)$。

6. 说明概率密度的点值可以大于$1$，密度值不是该点的概率。

#### 9.2.2 Radon–Nikodym定理

1. 提出反方向问题，指出$\nu\ll\mu$必要，而充分性是真问题：要同时满足不可数多个等式。

2. 有限点集上答案是逐分量比值，一般情形没有逐点比值，转而用优化办法求权重。

3. 定理`thm:dens-radon-nikodym`：两个$\sigma$有限测度且$\nu\ll\mu$时存在有限值密度（式`eq:dens-rn`），且任一密度与之$\mu$几乎处处相等。

4. 与加权测度定理对照，说明$\sigma$有限范围内“有密度”与“绝对连续”等价，交代证明先有限后$\sigma$有限。

###### paragraph：有限情形：取最大的候选权重

1. 说明思路：在所有处处不超过$\nu$的权重中取积分最大者，用堆沙作比喻。

2. 引理`lem:dens-rn-finite`：有限测度且$\nu\ll\mu$时密度存在（式`eq:dens-rn-finite`）。

3. 证明第一步：定义候选族$\mathcal G$，按$\{g_1\geq g_2\}$分割证明两候选的最大值仍是候选。

4. 证明第二步：取积分趋于上确界$s$的候选，逐次取最大值得递增列，单调收敛给出达到上确界的$h$，并把$+\infty$值改为$0$。

5. 证明第三步前半：剩余质量$r$有限且相对于$\mu$绝对连续；反设$r(X)>0$，取$\varepsilon$并对$r-\varepsilon\mu$用Hahn分解得到$P$。

6. 证明第三步后半：先证$\mu(P)>0$，再证$h+\varepsilon\mathbf 1_P$仍是候选而积分更大，矛盾。

7. 解释第三步：剩余不为零时可找到$r$至少是$\varepsilon$倍参考的区域再加高。

8. 例子`ex:dens-rn-step`：两点空间上$\mu=(1,2)$、$\nu=(3,1)$，由候选$(2,\tfrac12)$算出$r=(1,0)$、$\varepsilon=\tfrac16$、$P=\{a\}$，抬高后总积分由$3$升到$\tfrac{19}6$。

9. 配图`fig:dens-rn-candidate`：连续例子$f=1.2+0.6\sin2\pi x$中$h=\min(f,1)$在$P$上抬高$\varepsilon=0.25$仍在$f$之下。

10. 定理证明的有限分块、存在性（块上用引理并拼接）、唯一性（块上相减，取可数并）。

11. 指出唯一性只用到$\nu$的$\sigma$有限性，并以单点空间上$\mu(\{0\})=+\infty$的反例说明缺少时常数$1$与$2$都是密度。

###### paragraph：有限性条件不能随意去掉

1. 以$[0,1]$上计数测度为参考：$\lambda\ll c$但逐点比较迫使候选密度为零，失败在于$c$不是$\sigma$有限。

2. 说明$\sigma$有限不是必要条件：以$c$为参考，$\delta_0$有密度$\mathbf 1_{\{0\}}$。

###### paragraph：有限有符号测度的密度

1. 回顾Jordan分解与总变差，指出不能把定理套到任意测度之差，对有限有符号测度应分别对两个变差求密度。

2. 定理`thm:dens-signed`：$\lvert\eta\rvert\ll\mu$当且仅当存在可积实值密度（式`eq:dens-signed`），并有正负变差与总变差的表示（式`eq:dens-signed-parts`）。

3. 证明：必要性对两个变差用Radon–Nikodym定理；充分性由$\{h\geq0\}$是Hahn分解读出变差；唯一性由两有限积分相减。

4. 解释集合层面正负分解对应函数正负部，可积性来自总变差有限。

5. 以$h=1-2x$算出$\eta^\pm([0,1])=\tfrac14$，说明正负抵消而总变差为$\tfrac12$。

### 9.3 测度的分解

正文：[03-decomposition.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/03-decomposition.tex)

1. 说明一般测度介于两个极端之间，有限点集上按$m_i>0$与否把向量分成两部分。

2. 交代本节先作Lebesgue分解并表示绝对连续部分，再在实轴上细分奇异部分，并说明累积函数的普通导数能读出什么。

#### 9.3.1 Lebesgue分解

1. 提出把目标质量分成参考看不见与看得见的两份，列出三个问题：构造、唯一性、密度表示。

2. 定理`thm:dens-lebesgue-decomposition`：两个$\sigma$有限测度下存在唯一分解（式`eq:dens-lebesgue-split`），由$\mu$零测集$N$给出（式`eq:dens-lebesgue-set`），并有密度形式（式`eq:dens-lebesgue-form`）。

3. 命名Lebesgue分解及两部分。

4. 以$\lambda|_{[0,1]}+\delta_2$分别相对$\lambda$与$\delta_2$分解，说明分解依赖参考测度。

###### paragraph：构造：承载最多质量的零测集

1. 说明$N$应在保持$\mu$零测的同时装下最多$\nu$质量，先在$\nu$有限时用上确界实现。

2. 证明：取$\mu$零测集上$\nu$的上确界$M$，可数并得到达到$M$的$N$；以$N$限制得两部分；对$\mu$零测集$A$由$M+\nu(A\setminus N)\leq M$消去得绝对连续性。

3. 指出消去需要$M$有限。

4. 对$\sigma$有限的$\nu$在每片上构造并合并零测集，说明构造只用可数次可加性、上确界与限制测度。

###### paragraph：唯一性

1. 把两个奇异部分的零测集合并为$T$，设定记号。

2. 在$T$与补集上分别读取$\nu$，得两种分解相同。

3. 指出唯一性不做减法、不需有限性；$\sigma$有限只用于存在性，并以$\lambda$与计数测度的反例说明不能去掉。

###### paragraph：密度表示

1. 说明$\nu_{\mathrm{ac}}\leq\nu$因而$\sigma$有限，对它用Radon–Nikodym定理得到式`eq:dens-lebesgue-form`。

2. 由分解唯一性与密度唯一性得表示唯一，并证明“有密度当且仅当奇异部分为零”。

3. 总结三部分依据不同，说明奇异部分不能写成密度的原因，并指出有符号测度可对两个变差分别分解。

#### 9.3.2 实轴测度的分解

1. 指出以$\lambda$为参考时点质量必属奇异部分，提出奇异部分是否只有点质量。

###### paragraph：原子至多可数

1. 定义原子。

2. 引理`lem:dens-atoms-countable`：有限Borel测度的原子集至多可数。

3. 证明：按质量下界$1/k$分组，每组至多$k\rho(\mathbb R)$个点。

4. 定义离散部分$\rho_{\mathrm d}$与无原子的剩余$\rho_{\mathrm c}$。

5. 定理`thm:dens-three-part`：有限测度唯一分解为离散、绝对连续与奇异连续三部分（式`eq:dens-three-part`），定义奇异连续测度。

6. 证明存在性（对$\rho_{\mathrm c}$作Lebesgue分解）与唯一性（单点质量决定离散部分，再用Lebesgue分解唯一性）。

7. 说明离散部分与$\lambda$奇异，三项是同一测度的成分。

8. 说明推广到$\sigma$有限Borel测度时需核对的两点，局部有限测度是最常见情形。

###### paragraph：累积函数读出原子

1. 由从上、从下连续性得右连续与式`eq:dens-jump`。

2. 说明跳跃点就是原子，累积函数连续只能排除离散部分，并引出Cantor测度。

###### paragraph：Cantor测度

1. 回用第7章的Cantor函数，记作$F_C$，由第6章Stieltjes构造得到$\mu_C$。

2. 以构造的第$n$步说明每段质量$2^{-n}$、总长度$(2/3)^n$，质量不变而承载长度趋于零。

3. 核对总质量$1$、无原子、集中在$C$上，从而是非零奇异连续测度。

4. 引出表`tab:dens-three-components`。

5. 表`tab:dens-three-components`对照三种成分的集中位置、累积函数表现与例子。

6. 例子`ex:dens-three-part-mixture`：$\rho=\tfrac12\lambda|_{[0,1]}+\tfrac14\delta_{1/2}+\tfrac14\mu_C$按定理步骤分出三部分，密度部分为$\tfrac12\mathbf 1_{[0,1]}$。

7. 配图`fig:dens-lebesgue-form`：三部分在同一实轴上，只有蓝色区域能用高度表示。

###### paragraph：普通导数能恢复什么

1. 写出例子的累积函数并逐项求导，$G'=\tfrac12$几乎处处，恰为绝对连续部分的密度。

2. 把$G'$积分回去只恢复$\tfrac12$，差额$\tfrac12$由跳跃$\tfrac14$与Cantor增长$\tfrac14$组成；配图`fig:dens-cantor-cumulative`。

3. 呼应第7章结论；陈述一般有限Borel测度累积函数的导数结论，说明证明较长并给出文献，本章只在绝对连续时用导数求密度（指向9.5.2）。

### 9.4 密度的运算

正文：[04-density-rules.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/04-density-rules.tex)

1. 列出围绕换参考测度的四类操作。

2. 说明有限点集上它们都是对角矩阵的运算，本节逐条注明测度关系与几乎处处意义。

#### 9.4.1 换测度的积分公式

1. 说明密度定义只涉及指示函数，可沿积分的构造路线推广。

2. 定理`thm:dens-change-of-measure`：非负函数满足式`eq:dens-change-of-measure`；实值或复值函数在可积性等价的前提下等式成立。

3. 证明非负情形（指示函数、简单函数、单调收敛）与有符号情形（对$\lvert f\rvert$确认可积性，分正负部、实虚部）。

4. 命名换测度公式，说明变量与被积函数不变，只改累计权重。

5. 以$h=2x$、$f=x$算得$\tfrac23$，联系期望计算；配图`fig:dens-change-of-measure`。

6. 比较两部分条件：非负情形无需可积性，有符号情形须先确认绝对可积；公式不要求有限性。

#### 9.4.2 密度的线性组合

1. 提出相对同一参考组合目标测度时密度怎样组合。

###### paragraph：共同参考下的非负组合

1. 由非负积分线性得$\sum a_i\nu_i$的密度为$\sum a_ih_i$。

2. 强调参考必须相同，并与对角矩阵作用在同一向量上对照，可数和由单调收敛保证。

3. 引出共同参考还能统一表示相对长度没有密度的测度。

4. 例子`ex:dens-mixed-reference`：以$\lambda|_{[0,1]}+\delta_0$为参考，算出两个密度，得到$a\lambda|_{[0,1]}+b\delta_0$的统一密度。

5. 说明原点处的密度值不能随意改动，密度值是否有意义取决于参考在那里有无质量。

###### paragraph：带符号的组合

1. 有限测度之差的密度是$ah_1-bh_2$，与定理`thm:dens-signed`一致。

2. 以$\nu_1=\nu_2=\lambda$说明无限测度相减可能是$\infty-\infty$，至少一项有限时差才在每个集合上有意义。

#### 9.4.3 链式规则

1. 说明换算比例可连乘，对应对角矩阵相乘，并约定用$\rho$表示底层参考测度。

2. 定理`thm:dens-chain-rule`：$\nu\ll\mu\ll\rho$且都$\sigma$有限时$\nu\ll\rho$，式`eq:dens-chain`$\rho$几乎处处成立。

3. 证明：取两段密度$g,k$，对$\mathbf 1_Ag$用换测度公式得$gk$是密度，由唯一性得几乎处处相等。

4. 命名密度的链式规则，说明依据是换测度公式而非坐标求导，写出逐次与直接换参考的同一积分表示。

5. 数值例子：$2x$与$\tfrac32x$相乘得$3x^2$，两种算法都给出$\nu([0,\tfrac12])=\tfrac18$；配图`fig:dens-chain-rule`。

###### paragraph：各因子的几乎处处意义

1. 证明$g$的不同版本只在$\mu$零测集$M$上不同，而$k$在$M$上$\rho$几乎处处为零。

2. 结论：乘积给出同一个$\rho$几乎处处确定的密度。

#### 9.4.4 倒数规则

1. 说明等价测度可互相换参考，对应对角矩阵求逆，须先保证原密度几乎处处不为零也不为无穷。

2. 定理`thm:dens-inverse`：等价的$\sigma$有限测度满足$0<h<\infty$几乎处处且式`eq:dens-inverse`。

3. 证明：$\{h=0\}$的$\nu$质量为零从而$\mu$质量为零；定义$u=1/h$并用换测度公式验证。

4. 说明也可由链式规则读出。

5. 以$2x$与$1/(2x)$为例说明反向密度可无界但仍正确恢复长度。

###### paragraph：单向绝对连续时的信息丢失

1. 单向时密度可在正测度区域为零，相当于对角元为零；以$\mu=\lambda|_{[0,2]}$、$\nu=\lambda|_{[0,1]}$为例，正密度区域上反向表示成立。

2. 零密度区域$(1,2]$上任何加权都恢复不了$\mu$的质量，反向密度不存在；配图`fig:dens-one-sided-loss`。

3. 一般地，$\mathbf 1_P/h$是$\mu|_P$相对$\nu$的密度。

4. $\mu|_{X\setminus P}$与$\nu$相互奇异，是$\mu$相对$\nu$的Lebesgue分解的奇异部分，不能通过相除恢复。

### 9.5 密度的计算

正文：[05-density-computation.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/05-density-computation.tex)

1. 说明本节处理离散测度与累积函数给出的实轴测度，按“固定参考、查绝对连续、求密度、代入换测度公式核对”的顺序进行。

#### 9.5.1 离散测度的密度

1. 说明可数集合上每点可单独称量，向量类比完全成立，需要分别处理参考质量为零的点。

###### paragraph：点质量之比

1. 写出可数集上的$\mu,\nu$，说明两者$\sigma$有限。

2. 说明绝对连续当且仅当$m_i=0$推出$p_i=0$，给出式`eq:dens-discrete`。

3. 用加权求和核对$h$恢复$\nu$。

4. 区分两类点：参考质量为正处密度唯一确定，参考零测点上可任意取值；以计数测度为参考时密度就是概率质量函数。

###### paragraph：参考零测点上的目标质量

1. 说明$m_i=0$而$p_i>0$时任何取值都不满足要求，问题在于绝对连续不成立。

2. 先作Lebesgue分解，写出奇异部分与绝对连续部分。

3. 三点例子算出$\nu_{\mathrm{ac}}$的密度$\tfrac12,\tfrac14$与奇异部分$\tfrac14\delta_2$。

4. 例子`ex:dens-poisson`：Poisson分布相对计数测度与几何权重的密度，给出前六项并核对$\nu(\{0,1\})$，说明两种密度由链式规则联系。

5. 配图`fig:dens-discrete`：两组点质量及比值。

6. 说明密度计算与总质量是否有限无关，并用$f(k)=k$代入换测度公式核对Poisson均值为$1$。

#### 9.5.2 由累积函数求密度

1. 回用第6章Stieltjes构造，提出$\mu_F$何时有Lebesgue密度、怎样从$F$算出。

2. 定理`thm:dens-cumulative`：$F$在每个有界闭区间上绝对连续时密度为$F'$（式`eq:dens-cumulative`）；反之$\mu_F\ll\lambda$推出$F$局部绝对连续。

3. 证明(1)：回用第7章的积分恢复公式与$F'\geq0$，构造$\int_AF'$并由延拓唯一性得相等。

4. 证明(2)：由Radon–Nikodym定理写$F(x)=F(a)+\int_a^xh$，变上限积分绝对连续。

5. 解释定理联系函数绝对连续与测度绝对连续，密度是导数且只在几乎处处意义下确定。

6. 例子`ex:dens-square-cdf`：$F=x^2$在$[0,1]$上，密度$2x\mathbf 1_{(0,1)}$，换测度公式算出$\tfrac23$。

###### paragraph：检查原子与奇异连续部分

1. 给出一般累积函数的检查步骤：先读跳跃得原子，再检查去掉跳跃后是否绝对连续。

2. 例子`ex:dens-mixed-cdf`：$F$在$0$处跳$\tfrac12$，得$\mu_F=\tfrac12\delta_0+\tfrac12\lambda|_{[0,1]}$；取$g=1+x$，正确积分为$\tfrac54$，误用$F'$只得$\tfrac34$。

3. 配图`fig:dens-cumulative-jump`：跳跃高度对应箭头，斜率对应密度。

4. 回指9.3.2的Cantor混合例，说明连续且几乎处处可导仍不足，必须绝对连续。

5. 对有界变差函数先写成两个单调函数之差再分别处理。

### 9.6 本章小结

正文：[06-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/04-measure-densities/06-summary.tex)

1. 回应本章问题，引出向量类比总表。

2. 表`tab:dens-vector-analogy`列出有限点集上的向量与一般测度的对应及类比失效后的替代。

3. 回应零测集层面：绝对连续有方向且须对每个可测集检查，相互奇异是可测集合层面的分离。

4. 回应密度存在：加权方向总可行；Radon–Nikodym定理由绝对连续保证存在且几乎处处唯一，证明取最大候选并用Hahn分解；有限有符号测度的密度对应Jordan分解。

5. 回应分解：Lebesgue分解的构造、唯一性与密度表示依据不同；实轴上奇异部分分成原子与奇异连续部分，普通导数只恢复绝对连续部分。

6. 回应积分改写与运算：换测度公式只改累计权重；非负组合、带符号组合的有限性要求、链式规则中零测例外的归属、等价时取倒数及单向时的信息丢失。

7. 回应具体计算：离散测度取点质量之比、参考零测点上有质量时先分出奇异部分；累积函数绝对连续时导数即密度；并引出下一章沿映射转移质量时结合换测度与坐标换元。

## 第10章 推前测度

正文入口：[05-pushforward-measures.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/05-pushforward-measures.tex)，章内依次输入[01-construction.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/05-pushforward-measures/01-construction.tex)、[02-integral-identity.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/05-pushforward-measures/02-integral-identity.tex)、[03-mapped-densities.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/05-pushforward-measures/03-mapped-densities.tex)、[04-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/05-pushforward-measures/04-summary.tex)。

章职责与主线：本章以“搬沙子”为图景，研究原空间上的测度经可测映射后怎样分布在目标空间，以及目标空间上的积分怎样回到原空间计算。第一节用原像定义推前测度，核对可数可加性与复合规则，并用有限集合、取整、伸缩与坐标投影观察质量的转移、汇合与信息保留；第二节证明不要求可逆或密度的推前积分恒等式，并用矩阵与转置给出有限维对应；第三节在目标参考测度下讨论推前密度，分别以逆映射Jacobian、有限分支求和与沿纤维积分处理微分同胚、多分支映射和坐标投影，用常值映射说明密度可以不存在，用同一族圆周纤维上的两个输出函数说明一般降维的权重须单独核对。延拓唯一性回用第6章，积分定理回用第7章，换测度公式回用第9章，流形上的体积与积分留给第29章。

1. 章首第一段以$[-1,1]$上均匀的沙子经$x\mapsto x^2$搬到$[0,1]$提出两个问题（区间里有多少沙子、积分能否回到原区间），指出坐标变换、取部分坐标和随机变量的函数共有“原测度—可测映射—目标空间”的结构。

2. 第二段说明前两节：第一节用原像定义推前测度并观察质量转移、汇合与保留的信息；第二节证明推前积分恒等式，强调它只用原像、不要求可逆或密度。

3. 第三段说明第三节：在目标空间选参考测度后讨论推前密度，分三种机制（逆映射Jacobian、分支相加、对舍去坐标积分），并以常值映射说明密度未必存在。

4. 第四段划定范围：可测映射与延拓唯一性来自第6章，单调收敛与Tonelli、Fubini定理来自第7章，相对密度与换测度公式来自第9章；曲面面积测度与一般沿纤维积分超出本章，流形上的体积与积分在第29章。

### 10.1 推前测度的构造

正文：[01-construction.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/05-pushforward-measures/01-construction.tex)

1. 把测度比作沙子、映射比作搬运：目标集合里的沙子，就是将要落进它的沙粒搬动前的总质量。

2. 交代本节写成定义、核对测度性与复合、用例子观察质量分配。

#### 10.1.1 推前测度的定义

1. 设定可测映射$T:(X,\mathcal A)\to(Y,\mathcal B)$与测度$\mu$，写出原像，说明可测性保证它能被测量；引图说明原像可分成几块、不同点可以落到同一位置。

2. 配图`fig:push-preimage-definition`：蓝色原像分两块，蓝点沿箭头落进绿色集合$B$，灰点的像在$B$外不计入。

3. 说明定义只比较集合、不需坐标或距离，并引出定义。

4. 定义`def:push-pushforward`：式`eq:push-definition`给出$T_\#\mu(B)=\mu(T^{-1}(B))$。

5. 核对空集：空集原像为空，取值为零。

6. 核对可数可加：不交集合的原像不交，原像保持并。

7. 代入定义并用$\mu$的可数可加性，逐行得到$T_\#\mu$可数可加，因而是测度。

8. 由$T^{-1}(Y)=X$得式`eq:push-total-mass`，总质量不变，有限与概率性质保持。

###### paragraph：复合规则

1. 由搬两次与搬一次结果相同的直观，写出原像逆序作用$(S\circ T)^{-1}(C)=T^{-1}(S^{-1}(C))$。

2. 依次使用定义逐行得到式`eq:push-composition`，说明可把映射拆开逐步推前。

###### paragraph：总质量保持，$\sigma$有限性未必保持

1. 指出总质量不变不等于分散程度不变，无限多份有限质量可以堆到一处。

2. 以$\mathbb N$上计数测度映到单点为例，推前失去$\sigma$有限性，后面用延拓唯一性或Radon–Nikodym定理时须单独核对。

#### 10.1.2 映射下的质量转移

1. 说明用例子观察推前测度记录与丢掉的内容，先按原像确定目标测度，不预设密度。

###### paragraph：一一映射与多对一映射

1. 一一映射：四个带权点$0.1,0.2,0.3,0.4$一一送到四个点，推前只换位置、权重可读回。

2. 多对一映射：$T(1)=T(3)=a$、$T(2)=T(4)=b$，写出两个原像，得$0.4\delta_a+0.6\delta_b$。

3. 说明总量不变而原像之间的区分丢失，引图(a)。

4. 连续质量汇合成点质量：$\lambda|_{[0,1]}$经$\lfloor2x\rfloor$，列出三个原像，得$\tfrac12\delta_0+\tfrac12\delta_1$，原因是原像为一段区间。

5. 配图`fig:push-merge`：(a)四点条形累计到$a,b$；(b)两段半开区间汇集为点$0,1$处质量$\tfrac12$，点$2$未收到质量。

###### paragraph：平移与伸缩

1. 平移由原像$B-t$与平移不变性得$T_\#\lambda=\lambda$，定义保持测度的映射。

2. 伸缩$T(x)=2x$由区间原像、$\pi$系统与延拓唯一性得$T_\#\lambda=\tfrac12\lambda$。

3. 用细棒说明质量不变、底边两倍、高度减半，预告在10.3.1核对换元因子方向。

4. 配图`fig:push-dilation`：$(1,2]$上高度$1$的矩形搬到$(2,4]$上高度$\tfrac12$，面积都是$1$。

###### paragraph：坐标投影

1. 投影原像是柱形集合，得式`eq:push-marginal-measure`。

2. 定义边缘测度，说明它只保留柱形集合上的值，丢失其余坐标的分布与关联，并联系卷七的边缘分布。

3. 例子`ex:push-projection`：三个点质量向两坐标投影得两个离散边缘；另一测度$\mu'$具有相同边缘而给$(1,0)$正质量，逐项核对合计；单位正方形面积的第一坐标边缘由矩形面积与延拓唯一性得$\lambda|_{[0,1]}$。

4. 借图比较两个测度边缘相同而质量不同，把边缘比作只知道表格的行和与列和。

5. 配图`fig:push-projection`：(a)(b)两个点质量测度及相同的绿色边缘条；(c)竖条原像与单位正方形之交。

6. 说明$\lambda_2$的边缘处处无限、$\sigma$有限性可能丢失，输出可以是离散的；预告积分在10.2、边缘密度在10.3.3处理。

### 10.2 推前积分恒等式

正文：[02-integral-identity.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/05-pushforward-measures/02-integral-identity.tex)

1. 提出目标空间积分能否回到原空间。

2. 给出直观：沙粒带着质量读取$g(T(x))$，搬动前后累计结果相同。

3. 对指示函数核对，得式`eq:push-indicator`，引出定理。

4. 定理`thm:push-integral-identity`：非负可测$g$满足式`eq:push-integral-identity`（可同为$+\infty$）；实值或复值$g$在可积性等价的前提下成立。

5. 证明第1条：$g\circ T$可测，指示函数由式`eq:push-indicator`得到，简单函数由线性性得到，一般非负函数取$s_n\uparrow g$并两边用单调收敛定理；第2条对$\lvert g\rvert$确认可积性等价，再分正负部、实部虚部。

6. 强调定理只用可测性与推前定义，不要求可逆、可微、坐标或密度。

7. 引出与换测度公式的对照：换测度时沙粒原地重新称重，推前时搬家而重量不变。

8. 表`tab:push-vs-change`：从积分所在空间、点的位置、质量、被积函数、公式、是否需要密度六方面对照换测度与推前。

9. 说明恒等式的两种读法：已知原测度时在原空间计算目标积分；推前相同的映射给出相同的复合积分。

10. 引出用四点例子分别写出两边算法。

11. 例子`ex:push-finite-sum`：沿用四点数据与$g(a)=2,g(b)=5$，按输出累计与按输入累计都得$3.8$。

12. 借图说明逐点累计与先合并后乘函数值的差别，计算中不需要输出密度。

13. 配图`fig:push-finite-sum`：左列按输入、右列按输出累计，合计都是$3.8$。

###### paragraph：有限维的对应：矩阵与转置

1. 用矩阵$\bm A$记录映射，给出四点例子的$\bm A,\bm p,\bm g$。

2. 推前是$\bm A\bm p=[0.4,0.6]^\top$，复合函数是$\bm A^\top\bm g=[2,5,2,5]^\top$。

3. 恒等式对应$\bm g^\top(\bm A\bm p)=(\bm A^\top\bm g)^\top\bm p$，复合规则对应矩阵相乘，$\bm A$不可逆对应信息丢失。

4. 说明类比的边界：不可数空间单点质量为零，测度不是一列数，定理用简单函数和单调极限代替逐分量求和。

###### paragraph：连续情形与复合

1. 对$\lambda|_{[0,1]}$经$\lfloor2x\rfloor$及$g(y)=y^2+1$，左端按两个原子算得$\tfrac32$。

2. 右端分段积分也得$\tfrac32$，单点不影响积分。

3. 由复合规则说明恒等式可逐级使用。

###### paragraph：可积性条件

1. 取$T(x)=1/x$与三个函数，说明第2条的可积性条件不能省。

2. $g=\sin y$两边可积；$g=y$两边同为$+\infty$，仍是正确等式。

3. $g=y\sin y$：由第1条与代换把正部积分化为$\int_1^\infty(\sin y)^+/y\,\mathrm dy$。

4. 在每个$[2k\pi,(2k+1)\pi]$上估计下界，调和型求和发散。

5. 负部同理，两边都没有定义，因此应先对$\lvert g\rvert$确认可积再写有符号等式。

### 10.3 映射后的密度

正文：[03-mapped-densities.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/05-pushforward-measures/03-mapped-densities.tex)

1. 说明在目标空间希望把推前测度写成参考测度的加权形式。

2. 若推前测度有密度$h$，连续使用推前恒等式与换测度公式得两步改写式`eq:push-two-step`。

3. 说明两步依据不同定理、条件不同，第二步要求密度存在。

###### paragraph：密度未必存在

1. 给出必要条件$T_\#\mu\ll\lambda$，即映射不能把正质量压进零测集。

2. 以$[0,1]$上常值映射推前为$\delta_c$为例，说明压缩正长度区间为一点导致相互奇异、无密度。

3. 要求先确认映射不压缩正质量，预告三个小节分别处理光滑可逆映射、有限分支映射与坐标投影。

#### 10.3.1 光滑坐标换元

1. 定义$C^1$微分同胚，对$T^{-1}\circ T=\mathrm{id}$求导。

2. 取行列式得Jacobian非零与逆映射Jacobian公式式`eq:push-inverse-jacobian`，约定$S=T^{-1}$并取Borel版本。

###### paragraph：Lebesgue测度的推前

1. 小盒子得到的质量是原像体积，线性化给出近似比例，密度应是逆映射Jacobian。

2. 用极坐标算具体小盒子：$Q=[1,1.2]\times[0.3,0.8]$面积$0.1$，原像环形扇区面积$0.11$。

3. 比值$1.1$等于中心处$\lvert\det DS\rvert$，引图比较线性化平行四边形与真实扇区。

4. 配图`fig:push-local-volume`：左为环形扇区与线性化平行四边形，右为盒子$Q$，同一比例尺。

5. 回用卷二的经典换元公式式`eq:push-classical-change`，说明卷二给出陈述与证明思路、完整证明可查实分析教材，这里只用闭盒子与$f\equiv1$，再用延拓唯一性推广。

6. 定理`thm:push-lebesgue-diffeo`：式`eq:push-lebesgue-diffeo`，$T_\#\lambda_d$相对$\lambda_d$的密度是$\lvert\det DT^{-1}\rvert$。

7. 证明：闭盒子的原像是紧Jordan区域（边界为Lipschitz像，容量为零），由经典公式两测度在闭盒子上相等；闭盒子构成$\pi$系统、生成Borel $\sigma$代数、可数个覆盖$V$且两测度有限，由延拓唯一性相等。

8. 解释密度在新坐标取值、等价于$1/\lvert\det DT\rvert$，拉伸处密度变小。

###### paragraph：原测度有密度的情形

1. 说明把推前恒等式、换测度公式与上一定理接起来。

2. 定理`thm:push-density-diffeo`：推前密度为式`eq:push-density-diffeo`。

3. 证明：写成$\psi\circ T$，先用推前恒等式转到$V$，再用$T_\#\lambda_d$的密度与换测度公式，逐行得到积分表示。

###### paragraph：与通常换元公式对照

1. 把Lebesgue推前定理用于$S$得$S_\#\lambda_d$的密度$\lvert\det DT\rvert$。

2. 经推前恒等式得通常换元公式式`eq:push-jacobian-change`。

3. 比较两个公式：推前密度在新坐标取值、用逆映射Jacobian，换元公式在原坐标取值、用正向Jacobian。

4. 以伸缩$T(x)=2x$核对推前密度$\tfrac12$，与按原像所得一致。

5. 换元公式中的因子是$T'=2$，混用会差四倍。

6. 例子`ex:push-exponential`：均匀分布经$-\ln x$得指数分布，核对总质量与区间$(1,2]$的质量；仿射变换的推前密度为$p(\bm A^{-1}(\bm y-\bm b))/\lvert\det\bm A\rvert$。

7. 用等质量分割说明密度的来历：$(0.8,1)$映到长约$0.223$的区间、平均高度约$0.90$，$(0.2,0.4]$映到长约$0.693$、高度约$0.29$。

8. 配图`fig:push-exponential-bins`：(a)映射$y=-\ln x$与分点；(b)等质量矩形与极限密度，最左小段的质量落在尾部。

#### 10.3.2 多分支映射

1. 以$x^2$在两个半区间上分别是微分同胚说明多分支思路：分块用上一小节公式，再把贡献相加。

2. 定理`thm:push-branch-density`：分支两两不交、例外集零测、各分支为到开集的微分同胚时，推前密度为各分支贡献之和（式`eq:push-branch-density`）。

3. 证明：按分支拆分原像，$\mu\ll\lambda_d$使例外集不贡献，各分支用微分同胚的推前密度定理，有限求和与积分交换。

4. 解释前两个条件：不交保证不重复计算，例外集零测保证不遗漏（常值段可能产生原子）。

5. 解释像可重叠故需对多个原像求和，只取一支会漏质量；可数分支时由单调收敛交换求和与积分。

6. 例子`ex:push-square`：取$U=(-1,1)$，$[-1,1]$均匀分布经$x^2$两支相加得$1/(2\sqrt y)$，核对总质量与$B=[0.36,0.49]$的质量$0.1$，只取正分支总质量只有$\tfrac12$。

7. 借图说明输出区间碰到两个分支、各贡献$0.05$，相加后的密度与单分支的差别。

8. 配图`fig:push-square`：(a)映射与输出带、两段原像；(b)两支相加的密度与单分支虚线，$B$上面积$0.1$。

9. 说明输出密度在$0$附近无界但可积且无点质量；若输入在$0$有点质量，定理不适用，推前后出现不能用长度密度表示的点质量。

#### 10.3.3 坐标投影

1. 指出投影的原像是整条纤维、单点通常无质量，有限分支求和不适用而应沿纤维积分，为此需要原测度相对乘积参考测度有密度。

2. 定理`thm:push-marginal-density`：$\sigma$有限乘积空间上，投影的推前密度为$p_1(x_1)=\int p(x_1,x_2)\,\mu_2(\mathrm dx_2)$（式`eq:push-marginal-density`）。

3. 证明：$\pi^{-1}(B)=B\times X_2$，对非负被积函数用Tonelli定理得累次积分，并同时得到$p_1$可测。

4. 说明$p_1$可取$+\infty$，$\mu$有限时取$B=X_1$得几乎处处有限。

5. 有符号被积函数需先确认可积再用Fubini定理。

6. 参考测度为计数测度时就是离散联合分布求边缘的求和公式，对应图中逐行逐列的合计。

7. 例子`ex:push-square-marginal`：$[0,1]^2$上密度$x+z$，核对总质量，第一坐标边缘为$x+\tfrac12$，$[0,\tfrac12]$的质量用两种算法都是$\tfrac38$。

8. 取出$x=0.3$处的纤维，沿纤维积分得$p_1(0.3)=0.8$，引图。

9. 配图`fig:push-marginal-fiber`：(a)等值线与纤维；(b)沿纤维的密度及面积$0.8$；(c)边缘密度与$[0,\tfrac12]$上的质量。

###### paragraph：与分支求和的区别

1. 比较两种多对一机制：分支映射每点有限个原像、用Jacobian换算后相加；投影原像为整条纤维、须用参考测度积分；引出汇总表。

2. 表`tab:push-mechanisms`：从原像、参考测度、密度来源、依据四方面汇总三种机制。

3. 指出累次积分依赖乘积结构，一般非线性降维须另行核对条件与纤维参考测度，可先用微分同胚把纤维拉直。

4. 以单位圆盘均匀分布与半径映射为例，纤维是同心圆周，去掉零测射线后极坐标是微分同胚、Jacobian为$r$。

5. 由推前密度公式得$(r,\theta)$的密度$r/\pi$，再由复合规则与边缘密度定理得半径密度$2r$。

6. 用面积比$s^2$核对，并引图说明环带$0.5<r\leq0.6$的质量$0.11$。

7. 配图`fig:push-polar-fibers`：(a)圆周纤维；(b)拉直后的竖直线段；(c)半径密度$2r$，黄色为同一批点。

8. 指出误区：对$\theta$直接积分平面密度得常数$2$（漏掉Jacobian）；沿圆周用弧长积分$1/\pi$得$2r$，结果正确但有条件。

9. 换输出函数$t=x^2+z^2$，纤维相同，正确密度为$1$，而弧长积分仍得$2\sqrt t$，总积分$\tfrac43$。

10. 用相邻纤维间距$\mathrm dr$与$\mathrm dt/(2\sqrt t)$解释差别：纤维上的权重依赖输出函数。

### 10.4 本章小结

正文：[04-summary.tex](../../../tex/04-spaces-measures-and-geometry/02-measure/05-pushforward-measures/04-summary.tex)

1. 回应质量怎样分布：推前测度由原像定义，可数可加、总质量不变、与复合相容，$\sigma$有限性可能丢失。

2. 总结例子显示的信息：一一映射只搬动质量，多对一映射汇合质量并丢失原像区分、可把长度汇成点质量，伸缩改变比例，投影只保留柱形集合上的值。

3. 回应积分怎样回到原空间：推前积分恒等式沿积分构造推广，不要求可逆或密度，有限集合上是矩阵与转置的关系，并与换测度公式区分。

4. 说明两步改写的前提是推前测度有密度，常值映射说明这一前提可以失败。

5. 对照微分同胚的逆映射Jacobian与通常换元公式的正向Jacobian，以及多分支映射的不交、零测例外与求和条件。

6. 总结坐标投影的乘积参考测度与Tonelli定理，一般降维须先确定纤维上的参考测度，同一族纤维在不同输出函数下权重不同。

7. 指出测度部分主线至此完成，第三部分在积分工具上研究函数空间，流形上的体积与积分在第29章推广本章的坐标换元。
