# 已公开的数学成果

**索引维护者 Bowen Zuo · East China University of Science and Technology**

引用论文时，请按各版本题名页列出全部作者。

这里汇集 83 个数学项目，含 88 个 GitHub Release 和 7 个仅以仓库快照收录的项目。按主题查找论文和证明材料；同一论文的修订版沿用原项目。GitHub 与 Zenodo 的公开记录涵盖预印本、形式化证明和软件。期刊发表状态以期刊记录为准。

**[浏览所有论文 PDF、版本 DOI 与固定源码](PUBLICATIONS.md)** · [按项目和版本下载论文原件](papers) · [机器可读目录](catalog.json) · [全部项目源码](projects)

## 有序集合划分

| 项目 | 已公开结果的范围 | 最新版本 |
| --- | --- | --- |
| [初始区间及有界比例](https://github.com/AlexZander-666/ordered-partition-large-blocks) | 对所有 j ≥ 2，初始相邻行严格交错直至首次四次行；另证全部正阶阶乘矩从首次出现起严格增长。完整窗口版本证明：对每个固定 C ≥ 1、充分大 j、j ≤ n ≤ Cj 和所有 1 ≤ h ≤ j，第 n 行与第 n+h 行的全部根严格交错。 | [bounded-window-v1.0.0](https://github.com/AlexZander-666/ordered-partition-large-blocks/releases/tag/bounded-window-v1.0.0) |
| [阈值二](https://github.com/AlexZander-666/ordered-partition-threshold-two) | 在全部规模上，任意连续三行两两严格交错；四行窗口不能一致成立。 | [v1.0.0](https://github.com/AlexZander-666/ordered-partition-threshold-two/releases/tag/v1.0.0) |
| [阈值三](https://github.com/AlexZander-666/ordered-partition-threshold-three) | 在全部规模上，任意连续四行两两严格交错；四行是最大统一窗口。 | [v1.0.0](https://github.com/AlexZander-666/ordered-partition-threshold-three/releases/tag/v1.0.0) |
| [阈值四](https://github.com/AlexZander-666/ordered-partition-threshold-four) | 在全部规模上，任意连续五行两两严格交错；五行是最大统一窗口。 | [v1.0.0](https://github.com/AlexZander-666/ordered-partition-threshold-four/releases/tag/v1.0.0) |
| [模最大的根](https://github.com/AlexZander-666/ordered-partition-extreme-roots) | 固定阈值 j 和根数 K，规模充分大时，最外侧 K 个根简单、为负，并在 j+1 行窗口内交错。 | [v1.0.0](https://github.com/AlexZander-666/ordered-partition-extreme-roots/releases/tag/v1.0.0) |
| [最近复根与内侧根的交错](https://github.com/AlexZander-666/ordered-partition-inner-radii) | 涵盖固定阈值的最近复根极限，以及固定阈值、固定最大行距时，正比例内侧根的严格交错。两个问题的版本与引用见下表。 | [v1.2.0](https://github.com/AlexZander-666/ordered-partition-inner-radii/releases/tag/v1.2.0) |

## 排列统计

在 Alexandersson 的原猜想中，ProgramComputer 的全阈值论证采用 Bowen Zuo 对阈值 4、5、6 的全规模证明，并列出双方各自给出的阈值 3 证明。阈值 ≥ 7 的部分归于 ProgramComputer。该汇总将覆盖全猜想的 Lean 验证标为部分完成。[全阈值证明与贡献归属（固定版本）](https://github.com/ProgramComputer/open-math-research/blob/7200ebfa302e8520b1967eca71ac77d865a6aeeb/topics/long-cycle-excedances/all-cutoffs/README.md)

| 项目 | 已公开结果的范围 | 最新版本 |
| --- | --- | --- |
| [四字模式的下降顶集分类](https://github.com/AlexZander-666/descent-top-wilf-classification) | 按每个长度和每个下降顶值集合刻画全部四字经典模式的等价类。Lean 证明涵盖五个非单元素类和全部 266 对跨类分离，并给出 2314 与 3124 同时保持下降顶集、上升底集及末项的双射存在性。 | [v1.0.0](https://github.com/AlexZander-666/descent-top-wilf-classification/releases/tag/v1.0.0) |
| [简单排列的双侧 γ 非负性](https://github.com/AlexZander-666/simple-permutation-gamma) | 对每个正整数 n，长度 n 的简单排列的下降数与逆下降数联合多项式在双侧 γ 基下的全部系数都是非负整数。 | [v1.0.0](https://github.com/AlexZander-666/simple-permutation-gamma/releases/tag/v1.0.0) |
| [普通下降数](https://github.com/AlexZander-666/cycle-minimum-descent-real-roots) | 各最小循环长度的普通下降数行全部实根；同规模整行的非负非零组合也全部实根。后续版本给出共同的 Eulerian 根间隔。 | [v1.1.0](https://github.com/AlexZander-666/cycle-minimum-descent-real-roots/releases/tag/v1.1.0) |
| [长循环严格超越数](https://github.com/AlexZander-666/long-cycle-excedance-interlacing) | 硬阈值 3 至 7 的非退化相邻行去掉共同单零根后严格交错。阈值七版本另证五个独立短循环权重下，上行规模 n ≥ 96 即充分，并注明硬阈值七的独立先行工作。 | [v1.3.0](https://github.com/AlexZander-666/long-cycle-excedance-interlacing/releases/tag/v1.3.0) |
| [允许全部长循环的非实根反例](https://github.com/AlexZander-666/unrestricted-tail-excedance-counterexample) | 在 40 个字母上，一组允许全部长度 ≥ 39 的循环的选择规则产生四个非实根。它检验一般独立权重扩展。 | [v1.0.0](https://github.com/AlexZander-666/unrestricted-tail-excedance-counterexample/releases/tag/v1.0.0) |
| [混合、依赖性及交错失效](https://github.com/AlexZander-666/excedance-cycle-profile-mixtures) | 规模 34、44 给出实根端点的非实根混合；规模 129、130 给出同一选择规则下各自实根却不相互交错的相邻行。 | [v1.2.0](https://github.com/AlexZander-666/excedance-cycle-profile-mixtures/releases/tag/v1.2.0) |

## 多面体与图多项式

| 项目 | 已公开结果的范围 | 最新版本 |
| --- | --- | --- |
| [棱柱切片的 Ehrhart 分子与单位拆分](https://github.com/AlexZander-666/prism-slice-interlacing) | 对任意整数层 k ≥ 2 和任意合法单位拆分，当坐标数 n ≥ Ck 时，两行的根均为简单负实根并严格交错。显式常数 C 与上界向量、标记和层数无关。结合 ProgramComputer 的反例，最坏情形阈值为 Θ(k)。 | [v1.0.0](https://github.com/AlexZander-666/prism-slice-interlacing/releases/tag/v1.0.0) · [DOI](https://doi.org/10.5281/zenodo.25594092) |
| [多边形面格的 Ehrhart 系数](https://github.com/AlexZander-666/polygon-ehrhart-signs) | 对每个凸 n 边形，面格的序多胞体恰有 max(n−12, 0) 个负 Ehrhart 系数，并确定其全部次数。十三边形先例归于 Patel。 | [v1.0.0](https://github.com/AlexZander-666/polygon-ehrhart-signs/releases/tag/v1.0.0) |
| [相同旗向量的反例](https://github.com/AlexZander-666/equal-flags-order-polytopes) | 两个三维多面体有相同的完整旗向量，其面格的序多胞体却分别有 35,946 和 35,944 个 25 维面。 | [v1.0.0](https://github.com/AlexZander-666/equal-flags-order-polytopes/releases/tag/v1.0.0) |
| [完全图不交并的对数凹性](https://github.com/AlexZander-666/clique-union-mobius-log-concavity) | 对有限个完全图的不交并，带符号加权 bond Möbius 多项式与图拟结合多胞体 h 多项式之差的系数对数凹；论文还分类了等号。 | [v1.0.0](https://github.com/AlexZander-666/clique-union-mobius-log-concavity/releases/tag/v1.0.0) |

## 图着色与匹配

| 项目 | 已公开结果的范围 | 最新版本 |
| --- | --- | --- |
| [二行梯图的线性着色数与树深](https://github.com/AlexZander-666/linear-colouring-ladders) | 对每个整数 n ≥ 1，梯图 P₂ □ Pₙ 的线性着色数与树深相等。共同值满足 U(1) = 2、U(2) = 3，n ≥ 3 时 U(n) = 2 + U(⌊(n−1)/2⌋)。 | [v1.0.0](https://github.com/AlexZander-666/linear-colouring-ladders/releases/tag/v1.0.0) |
| [6k 阶极小 k-可扩展二部图的极值例](https://github.com/AlexZander-666/extremal-bipartite-6k) | 对每个整数 k ≥ 3，6k 阶极小 k-可扩展二部图中，至少有两个互不同构的图达到边数上界 2k(2k+1)。 | [v1.0.0](https://github.com/AlexZander-666/extremal-bipartite-6k/releases/tag/v1.0.0) |

## 超梳、Ramsey 数与图的结构

| 项目 | 已公开结果的范围 | 最新版本 |
| --- | --- | --- |
| [任意缺齿的均匀线性超梳](https://github.com/AlexZander-666/partial-hypercombs) | 对任意 n ≥ 1、ℓ ≥ 3，在有 n 条脊边的 ℓ 元线性超梳中任意保留 k 个齿（0 ≤ k ≤ n+1）。强独立集按大小计数的正支撑恰为 0 至 n+k，序列在每个内点弱对数凹。 | [v1.0.0](https://github.com/AlexZander-666/partial-hypercombs/releases/tag/v1.0.0) |
| [星、匹配与挂边三角的三色 Ramsey 数](https://github.com/AlexZander-666/star-matching-paw) | 对所有整数 t ≥ 4、m ≥ 3，红色 t 叶星、绿色 m 边匹配和蓝色挂边三角的三色 Ramsey 数为 max(2m+t, 2t+m)。均按非诱导子图计。 | [v1.0.0](https://github.com/AlexZander-666/star-matching-paw/releases/tag/v1.0.0) |
| [恰有四个简单圈的连通图](https://github.com/AlexZander-666/connected-sets-four-cycles) | 恰有四个简单圈的 n 阶连通简单图存在当且仅当 n ≥ 6。非空连通诱导点集数的最大值为 2^(n−1)+n+3，并给出全部取等图。 | [v1.0.0](https://github.com/AlexZander-666/connected-sets-four-cycles/releases/tag/v1.0.0) |
| [底图为圈的有向图的 solid-metric 维数](https://github.com/AlexZander-666/solid-metric-cycles) | 对每个底图为简单圈 Cₙ（n ≥ 3）的无自环有向图，每条边可取任一方向或双向。定理 2 构造最小 solid-resolving 集并给出其大小。 | [v1.0.0](https://github.com/AlexZander-666/solid-metric-cycles/releases/tag/v1.0.0) |

## Hurwitz 多项式

| 项目 | 已公开结果的范围 | 最新版本 |
| --- | --- | --- |
| [半亏格、单部分 Hurwitz 行](https://github.com/AlexZander-666/half-genus-hurwitz-interlacing) | 确定连通单部分半亏格单调 Hurwitz 行在所有非平凡规模的根数，并证明去掉共同零根后的连续严格交错。 | [v1.0.0](https://github.com/AlexZander-666/half-genus-hurwitz-interlacing/releases/tag/v1.0.0) |
| [亏格二的两个分拆](https://github.com/AlexZander-666/hurwitz-two-profile-interlacing) | 对分拆 (3,2) 与 (4,2)，在每个实参数 b ≠ −1 处非零根严格交替；b = −1 时两行恒为零。 | [v1.0.0](https://github.com/AlexZander-666/hurwitz-two-profile-interlacing/releases/tag/v1.0.0) |
| [亏格零的全部圈型](https://github.com/AlexZander-666/genus-zero-deformed-monotone-hurwitz) | 对于每个 d ≥ 2 的固定目标置换，亏格零变形单调 Hurwitz 多项式在零处有一个单根，另有 d − 2 个互异负根。d = 1 时多项式为 1。这给出 Coulter、Do 和 Moskovsky 猜想 3.13 的亏格零情形。同一论文第 2 节证明，对任意两个正圈长，将其中一个加一，去掉共同零根后两行的负根严格交错，覆盖猜想 3.14 的亏格零双圈情形。 | [v1.0.0](https://github.com/AlexZander-666/genus-zero-deformed-monotone-hurwitz/releases/tag/v1.0.0) |

## 有限域调和分析

| 项目 | 已公开结果的范围 | 最新版本 |
| --- | --- | --- |
| [含顶点四维锥的锐四次矩](https://github.com/AlexZander-666/vertex-cone-fourth-moment) | 确定含顶点四维椭圆锥（素数 p ≡ 3 mod 4）和分裂行列式锥（任意奇素数 p）的锐四次矩常数，并分类全部复值极值函数。 | [v1.0.0](https://github.com/AlexZander-666/vertex-cone-fourth-moment/releases/tag/v1.0.0) |

## 几何多项式

| 项目 | 已公开结果的范围 | 最新版本 |
| --- | --- | --- |
| [导数渐近式的中点余项](https://github.com/AlexZander-666/geometric-derivative-midpoint) | 在 t = −1/2 和正的四倍数 n 上，定理 5 的归一化导数误差乘 n 后严格小于 −2，并沿该子序列趋于 −2。文中还给出以定理 4 为前提的双项修正式。 | [v1.0.0](https://github.com/AlexZander-666/geometric-derivative-midpoint/releases/tag/v1.0.0) |

## Boros–Moll 多项式的第一 Turán 变换

| 项目 | 已公开结果的范围 | 最新版本 |
| --- | --- | --- |
| [第一 Turán 变换的相邻次数严格交错](https://github.com/AlexZander-666/boros-moll-interlacing) | 对每个整数 n ≥ 1，Boros–Moll 系数的第一 Turán 变换多项式 Mₙ 有 n 个互异负实根。Mₙ₊₁ 的根与 Mₙ 的根严格交错，两端各多一根。 | [v1.0.1](https://github.com/AlexZander-666/boros-moll-interlacing/releases/tag/v1.0.1) |

Bowen Zuo、Xiaojuan Luo（通讯作者） · [论文](papers/boros-moll-interlacing/v1.0.1/paper.pdf) · [作者贡献与 AI 披露](https://github.com/AlexZander-666/boros-moll-interlacing/blob/e315ecfeac09f5e4d2767cc085d27474b214129d/docs/AI-DISCLOSURE.md)

## 图论、排列与数值半群补编

| 主题 | 项目 | 论文 | 版本 |
| --- | --- | --- | --- |
| 图的结构与计数 | [不变生成树最大数的对数修正](https://github.com/AlexZander-666/invariant-spanning-tree-correction) | [PDF](papers/invariant-spanning-tree-correction/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/invariant-spanning-tree-correction/releases/tag/v1.0.0) |
| 图的结构与计数 | [全团隔离数至少为三的最小阶数](https://github.com/AlexZander-666/total-clique-isolation-threshold) | [PDF](papers/total-clique-isolation-threshold/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/total-clique-isolation-threshold/releases/tag/v1.0.0) |
| 图的结构与计数 | [固定块数的块图与连通集](https://github.com/AlexZander-666/connected-sets-block-graphs) | [PDF](papers/connected-sets-block-graphs/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/connected-sets-block-graphs/releases/tag/v1.0.0) |
| 图的结构与计数 | [指定直径与超额的禁团图生成树](https://github.com/AlexZander-666/clique-free-diameter-spanning-trees) | [PDF](papers/clique-free-diameter-spanning-trees/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/clique-free-diameter-spanning-trees/releases/tag/v1.0.0) |
| 图的结构与计数 | [环面网格与无权毛毛虫树的成对相容图](https://github.com/AlexZander-666/toroidal-grids-cat-pcg) | [PDF](papers/toroidal-grids-cat-pcg/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/toroidal-grids-cat-pcg/releases/tag/v1.0.0) |
| 图着色与匹配 | [有完美匹配的树与独立集数的末端对数凹性](https://github.com/AlexZander-666/perfect-matching-even-orders) | [PDF](papers/perfect-matching-even-orders/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/perfect-matching-even-orders/releases/tag/v1.0.0) |
| 图着色与匹配 | [非三角数偏移下二树的慢染色代价](https://github.com/AlexZander-666/slow-coloring-2-trees) | [PDF](papers/slow-coloring-2-trees/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/slow-coloring-2-trees/releases/tag/v1.0.0) |
| 排列统计 | [图支撑排列统计与圈乘积的恢复](https://github.com/AlexZander-666/graph-permutation-cycle-products) | [PDF](papers/graph-permutation-cycle-products/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/graph-permutation-cycle-products/releases/tag/v1.0.0) |
| 排列统计 | [避开 23-1-4 的排列与 Callan 生长操作](https://github.com/AlexZander-666/callan-word-growth) | [PDF](papers/callan-word-growth/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/callan-word-growth/releases/tag/v1.0.0) |
| 数值半群 | [区间生成半群多项式的倒根幂和](https://github.com/AlexZander-666/interval-semigroup-power-sums) | [PDF](papers/interval-semigroup-power-sums/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/interval-semigroup-power-sums/releases/tag/v1.0.0) |

仓库快照固定到公开提交，未计入 Release。各篇的 Lean 声明、验证记录和引用信息见[版本清单](PUBLICATIONS.md#图论排列与数值半群补编)。

## 图论仓库快照

| 主题 | 项目 | 论文 | 版本或固定提交 |
| --- | --- | --- | --- |
| 图着色与匹配 | [广义 Petersen 图 GP(n,3) 的完美三着色与标号计数](https://github.com/AlexZander-666/gp3-perfect-three-colourings/tree/bb0e8c72b303922dabc9af0ef4ce29b35a4a62e3) | [PDF](papers/gp3-perfect-three-colourings/v1.0.0/paper.pdf) | [bb0e8c72b](https://github.com/AlexZander-666/gp3-perfect-three-colourings/tree/bb0e8c72b303922dabc9af0ef4ce29b35a4a62e3) |
| 图的结构与计数 | [图的联结与 P₄ 稀疏图上的容错电力支配](https://github.com/AlexZander-666/fort-join-power-domination) | [PDF](papers/fort-join-power-domination/v1.0.1/paper.pdf) | [v1.0.1](https://github.com/AlexZander-666/fort-join-power-domination/releases/tag/v1.0.1) |
| 图的结构与计数 | [非三角数阶局部不规则图的极值构造与同构类计数](https://github.com/AlexZander-666/nontriangular-locally-irregular-graphs/tree/40213ba4046eadafec11915eaf5dd93e2e362cd2) | [PDF](papers/nontriangular-locally-irregular-graphs/40213ba4046e/paper.pdf) | [40213ba40](https://github.com/AlexZander-666/nontriangular-locally-irregular-graphs/tree/40213ba4046eadafec11915eaf5dd93e2e362cd2) |

[版本清单](PUBLICATIONS.md#图论仓库快照)列出各篇的适用条件、先行工作、Lean 声明和验证记录。

## 整数分拆与双令牌图

| 主题 | 项目 | 论文 | 版本或固定提交 |
| --- | --- | --- | --- |
| 整数分拆 | [分拆图稳定性与边数的 Lean 验证](https://github.com/AlexZander-666/partition-graph-ferrers-lean/tree/2f52db4cf8718b169236aa72d6a8a61a490d4e6e) | [PDF](papers/partition-graph-ferrers-lean/2f52db4cf871/paper.pdf) | [2f52db4cf](https://github.com/AlexZander-666/partition-graph-ferrers-lean/tree/2f52db4cf8718b169236aa72d6a8a61a490d4e6e) |
| 图的结构与计数 | [圈的双令牌图中固定亏量的独立集计数](https://github.com/AlexZander-666/cycle-two-token-deficit) | [PDF](papers/cycle-two-token-deficit/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/cycle-two-token-deficit/releases/tag/v1.0.0) |

[版本清单](PUBLICATIONS.md#整数分拆与双令牌图)列出各篇的适用条件、先行工作、Lean 声明和验证记录。

## 停车函数、整数分拆与图论

| 主题 | 项目 | 论文 | 版本 |
| --- | --- | --- | --- |
| 排列统计 | [指定幸运车集合的停车结果下降分布](https://github.com/AlexZander-666/parking-outcome-descents) | [PDF](papers/parking-outcome-descents/8109afaa8d58/paper.pdf) | [仓库快照](https://github.com/AlexZander-666/parking-outcome-descents/tree/8109afaa8d5867078bb1831f97c7f64139214056) |
| 图与超图 | [完全二部图 K₃,ₘ 的三棋子图支配数](https://github.com/AlexZander-666/three-token-domination-k3m) | [PDF](papers/three-token-domination-k3m/8021599f99cf/main.pdf) | [仓库快照](https://github.com/AlexZander-666/three-token-domination-k3m/tree/8021599f99cfbfe3b6242e5ca2a077cc57959833) |
| 图与超图 | [锦标赛最小 solid-metric dimension 的对数阶](https://github.com/AlexZander-666/tournament-solid-metric-dimension) | [PDF](papers/tournament-solid-metric-dimension/d9c59204592a/tournament.pdf) | [仓库快照](https://github.com/AlexZander-666/tournament-solid-metric-dimension/tree/d9c59204592acedb92d4c418b0805abb3c6a4b8b) |
| 图与超图 | [Cat-PCG 区间差标号类的极小禁图](https://github.com/AlexZander-666/cat-pcg-obstructions) | [PDF](papers/cat-pcg-obstructions/d011c9e32fcb/main.pdf) | [v1.0.0](https://github.com/AlexZander-666/cat-pcg-obstructions/releases/tag/v1.0.0) |
| 排列统计 | [停车与 Foata 第二基本变换的交换条件](https://github.com/AlexZander-666/foata-parking-layers) | [PDF](papers/foata-parking-layers/v1.1.0/paper.pdf) | [v1.1.0](https://github.com/AlexZander-666/foata-parking-layers/releases/tag/v1.1.0) |
| 图与超图 | [六点度单调路径饱和数的两个余类](https://github.com/AlexZander-666/six-vertex-degree-monotone-saturation) | [PDF](papers/six-vertex-degree-monotone-saturation/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/six-vertex-degree-monotone-saturation/releases/tag/v1.0.0) |
| 图与超图 | [单圈图全 {k} 支配数与同时取等判据](https://github.com/AlexZander-666/unicyclic-total-k-domination) | [PDF](papers/unicyclic-total-k-domination/5cfb34eaebe5/main.pdf) | [v1.0.0](https://github.com/AlexZander-666/unicyclic-total-k-domination/releases/tag/v1.0.0) |
| 图与超图 | [给定边数的连通图最大线性排列与全部取等情形](https://github.com/AlexZander-666/connected-maximum-linear-arrangements) | [PDF](papers/connected-maximum-linear-arrangements/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/connected-maximum-linear-arrangements/releases/tag/v1.0.0) |
| 整数分拆 | [由折叠高度方阵恢复全部分拆](https://github.com/AlexZander-666/inverse-folded-heights) | [PDF](papers/inverse-folded-heights/v1.0.1/paper.pdf) | [v1.0.1](https://github.com/AlexZander-666/inverse-folded-heights/releases/tag/v1.0.1) |
| 图与超图 | [有向圈幂的容错分辨多项式](https://github.com/AlexZander-666/directed-cycle-power-resolving) | [PDF](papers/directed-cycle-power-resolving/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/directed-cycle-power-resolving/releases/tag/v1.0.0) |
| 图与超图 | [6 × 7 网格上无彩虹等距三元组的反例](https://github.com/AlexZander-666/rainbow-free-path-boxes) | [PDF](papers/rainbow-free-path-boxes/9bad651e496a/note.pdf) | [v1.0.0](https://github.com/AlexZander-666/rainbow-free-path-boxes/releases/tag/v1.0.0) |
| 图与超图 | [极小四点双覆盖的三次缺口](https://github.com/AlexZander-666/cubic-gap-double-covers) | [PDF](papers/cubic-gap-double-covers/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/cubic-gap-double-covers/releases/tag/v1.0.0) |

[版本清单](PUBLICATIONS.md#停车函数整数分拆与图论)列出各篇的适用条件、先行工作、Lean 声明和验证记录。

## 极值集合论与偏序集

| 项目 | 适用范围 | 论文 | 版本 |
| --- | --- | --- | --- |
| [秩至多三的极大反链的最小 LYM 权与取等分类](https://github.com/AlexZander-666/rank-three-lym-minimum) | n ≥ 10000，在整个布尔格中检验极大性 | [PDF](papers/rank-three-lym-minimum/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/rank-three-lym-minimum/releases/tag/v1.0.0) |

## 图论、几何、组合与不等式

| 主题 | 项目 | 论文 | 版本 |
| --- | --- | --- | --- |
| 图的结构与计数 | [大直径单圈图的连通诱导点集极值](https://github.com/AlexZander-666/unicyclic-diameter-connected-sets) | [PDF](papers/unicyclic-diameter-connected-sets/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/unicyclic-diameter-connected-sets/releases/tag/v1.0.0) |
| 凸几何 | [周长 Winternitz 猜想的反例](https://github.com/AlexZander-666/perimeter-winternitz-counterexample) | [PDF](papers/perimeter-winternitz-counterexample/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/perimeter-winternitz-counterexample/releases/tag/v1.0.0) |
| 不等式 | [以调和平均为参照的幂平均差之比的最优界](https://github.com/AlexZander-666/harmonic-power-mean-ratio) | [PDF](papers/harmonic-power-mean-ratio/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/harmonic-power-mean-ratio/releases/tag/v1.0.0) |
| 图的结构与计数 | [齿长相差至多一的耙树的闭球覆盖](https://github.com/AlexZander-666/rake-burning-two-heights) | [PDF](papers/rake-burning-two-heights/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/rake-burning-two-heights/releases/tag/v1.0.0) |
| 图的结构与计数 | [六行网格中最长诱导路径的转弯计数](https://github.com/AlexZander-666/six-row-grid-snakes) | [PDF](papers/six-row-grid-snakes/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/six-row-grid-snakes/releases/tag/v1.0.0) |
| 随机图 | [稀疏随机二部图中的同色峰](https://github.com/AlexZander-666/sparse-bipartite-peaks) | [PDF](papers/sparse-bipartite-peaks/d5db36273026/paper.pdf) | [仓库快照](https://github.com/AlexZander-666/sparse-bipartite-peaks/tree/d5db36273026e29f3ce2669031c262e1c3218a4d) |
| 图的结构与计数 | [树中最大广义 5-独立集计数](https://github.com/AlexZander-666/maximum-generalized-five-independent-sets) | [PDF](papers/maximum-generalized-five-independent-sets/v1.0.0/paper.pdf) · [TeX](papers/maximum-generalized-five-independent-sets/4ac7c0eef4be/tree5.tex) · [验证记录](https://github.com/AlexZander-666/maximum-generalized-five-independent-sets/blob/4ac7c0eef4be0e64144d48324853a4dd24226cef/verification/run.json) | [v1.0.0](https://github.com/AlexZander-666/maximum-generalized-five-independent-sets/releases/tag/v1.0.0) |
| 排列统计 | [di-sk 树上八个初始段的联合极限](https://github.com/AlexZander-666/di-sk-joint-limit) | [PDF](papers/di-sk-joint-limit/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/di-sk-joint-limit/releases/tag/v1.0.0) |
| 图的结构与计数 | [给定合法分解时距离遗传图的诱导路径族计数](https://github.com/AlexZander-666/induced-path-family-counts) | [PDF](papers/induced-path-family-counts/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/induced-path-family-counts/releases/tag/v1.0.0) |
| 图的结构与计数 | [单圈图中比例门槛激活的最小种子数极值](https://github.com/AlexZander-666/unicyclic-contagious-sets) | [PDF](papers/unicyclic-contagious-sets/dc9177255fed/paper.pdf) | [仓库快照](https://github.com/AlexZander-666/unicyclic-contagious-sets/tree/dc9177255feddd614eb571f79cda8b0f5201bba8) |
| 极值组合 | [固定占用格数时矩形棋盘内满十字的最大数目](https://github.com/AlexZander-666/rectangular-packed-centers) | [PDF](papers/rectangular-packed-centers/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/rectangular-packed-centers/releases/tag/v1.0.0) |
| 图的结构与计数 | [直径 d ≥ 4 且 n − d − 1 ≥ 64 的连通简单二部图的严格第二大生成树数](https://github.com/AlexZander-666/bipartite-diameter-second-trees) | [PDF](papers/bipartite-diameter-second-trees/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/bipartite-diameter-second-trees/releases/tag/v1.0.0) |
| 图着色与匹配 | [固定高度和强迫数超额的矩形网格完美匹配计数](https://github.com/AlexZander-666/rectangle-grid-forcing-layers) | [PDF](papers/rectangle-grid-forcing-layers/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/rectangle-grid-forcing-layers/releases/tag/v1.0.0) |
| 凸几何 | [单位线段、边长 1/2 的正三角形与边长 1/3 的正方形的最小凸包面积](https://github.com/AlexZander-666/square-triple-minimum) | [PDF](papers/square-triple-minimum/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/square-triple-minimum/releases/tag/v1.0.0) |
| 组合词论 | [Ding 九状态词的阿贝尔复杂度是 2-正则序列](https://github.com/AlexZander-666/ding-nine-state-abelian-complexity) | [PDF](papers/ding-nine-state-abelian-complexity/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/ding-nine-state-abelian-complexity/releases/tag/v1.0.0) |
| 排列组合 | [避免 321 的排列在等长递增分解中的混合类数](https://github.com/AlexZander-666/mixed-class-staircase) | [PDF](papers/mixed-class-staircase/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/mixed-class-staircase/releases/tag/v1.0.0) |
| 概率组合 | [均匀无向增长历史的不连通概率及其渐近展开](https://github.com/AlexZander-666/uig-disconnection) | [PDF](papers/uig-disconnection/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/uig-disconnection/releases/tag/v1.0.0) |
| 概率论 | [固定比例取整对最大最小间距上尾的影响](https://github.com/AlexZander-666/rounding-maximal-minimal-spacing) | [PDF](papers/rounding-maximal-minimal-spacing/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/rounding-maximal-minimal-spacing/releases/tag/v1.0.0) |
| 离散几何 | [三维空间中六个内部互不相交的单位球的最小二阶矩](https://github.com/AlexZander-666/six-sphere-moment) | [PDF](papers/six-sphere-moment/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/six-sphere-moment/releases/tag/v1.0.0) |
| 图的结构与计数 | [环面网格上七个带标号机器人的一般位置联合可达性](https://github.com/AlexZander-666/torus-labelled-reachability) | [PDF](papers/torus-labelled-reachability/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/torus-labelled-reachability/releases/tag/v1.0.0) |
| 概率组合 | [连通闭曲流中带符号拱数的格点局部极限定理](https://github.com/AlexZander-666/signed-arch-local-limit) | [PDF](papers/signed-arch-local-limit/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/signed-arch-local-limit/releases/tag/v1.0.0) |
| 图论 | [给定阶与路径覆盖数的细分树 coronas 的最小认证支配集](https://github.com/AlexZander-666/subdivided-corona-tree-extrema) | [PDF](papers/subdivided-corona-tree-extrema/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/subdivided-corona-tree-extrema/releases/tag/v1.0.0) |
| 化学图论 | [树上一般 Trinajstić 指标临界指数的显式界](https://github.com/AlexZander-666/trinajstic-critical-exponent) | [PDF](papers/trinajstic-critical-exponent/v1.1.0/paper.pdf) | [v1.1.0](https://github.com/AlexZander-666/trinajstic-critical-exponent/releases/tag/v1.1.0) |
| 排列组合 | [交错 Eulerian 行的最终严格 2-对数凹性](https://github.com/AlexZander-666/alternating-eulerian-strict-log-concavity) | [PDF](papers/alternating-eulerian-strict-log-concavity/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/alternating-eulerian-strict-log-concavity/releases/tag/v1.0.0) |
| 组合矩阵 | [具有唯一完美匹配的二值矩阵的不同永久子式](https://github.com/AlexZander-666/unique-matching-minors) | [PDF](papers/unique-matching-minors/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/unique-matching-minors/releases/tag/v1.0.0) |
| 度量几何 | [具有指定最近邻对数的极少闭球](https://github.com/AlexZander-666/metric-balls-mutual-pairs) | [PDF](papers/metric-balls-mutual-pairs/v1.0.2/paper.pdf) | [v1.0.2](https://github.com/AlexZander-666/metric-balls-mutual-pairs/releases/tag/v1.0.2) |
| 概率组合 | [固定长度组合的 Gini 指数正态逼近](https://github.com/AlexZander-666/fixed-length-composition-gini) | [PDF](papers/fixed-length-composition-gini/v1.0.0/paper.pdf) | [v1.0.0](https://github.com/AlexZander-666/fixed-length-composition-gini/releases/tag/v1.0.0) |

## 下载与引用

浏览单项结果可直接点击项目名。要下载每个项目当前固定的源码，可运行以下命令。历史版本见[版本表](PUBLICATIONS.md)中的固定提交。

```bash
git clone --recurse-submodules https://github.com/AlexZander-666/solved-math-problems.git
```

子模块固定到索引所列版本或快照的提交。大型证书和独立重建材料可从对应 Release 下载。引用论文时请采用 PDF 上的作者和题名；引用复现材料时，有软件 DOI 的版本请采用相应 DOI，其余请注明仓库、版本和固定提交。源码、论文及第三方材料各自沿用原项目的许可。
