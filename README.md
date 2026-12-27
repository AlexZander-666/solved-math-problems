# 已公开的数学成果

**Bowen Zuo · East China University of Science and Technology**

这里汇集 28 个数学项目、39 个公开版本。下表按数学问题列出已证明的范围；同一论文的修订版沿用原项目。GitHub 与 Zenodo 的公开记录涵盖预印本、形式化证明和软件。期刊发表状态以期刊记录为准。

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
| [第一 Turán 变换的相邻次数严格交错](https://github.com/AlexZander-666/boros-moll-interlacing) | 对每个整数 n ≥ 1，Boros–Moll 系数的第一 Turán 变换多项式 Mₙ 有 n 个互异负实根。Mₙ₊₁ 的根与 Mₙ 的根严格交错，两端各多一根。 | [v1.0.0](https://github.com/AlexZander-666/boros-moll-interlacing/releases/tag/v1.0.0) |

Bowen Zuo、Xiaojuan Luo（通讯作者） · [论文](papers/boros-moll-interlacing/v1.0.0/Boros-Moll-interlacing.pdf) · [作者贡献与 AI 披露](https://github.com/AlexZander-666/boros-moll-interlacing/blob/f13e3b57912d2a4993739f3089658b2e15b122a1/docs/AI-DISCLOSURE.md)

## 下载与引用

浏览单项结果可直接点击项目名。要下载每个项目当前固定的源码，可运行以下命令。历史版本见[版本表](PUBLICATIONS.md)中的固定提交。

```bash
git clone --recurse-submodules https://github.com/AlexZander-666/solved-math-problems.git
```

子模块固定到索引所列发布提交。大型证书和独立重建材料可从对应 Release 下载。引用论文时请采用 PDF 上的作者和题名；引用复现材料时，有软件 DOI 的版本请采用相应 DOI，其余请注明仓库、版本和固定提交。源码、论文及第三方材料各自沿用原项目的许可。
