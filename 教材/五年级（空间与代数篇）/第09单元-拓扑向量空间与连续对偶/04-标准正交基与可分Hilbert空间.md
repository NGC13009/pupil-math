# 9.4 标准正交基与 Zorn 引理；可分 Hilbert 空间 $\cong\ell^2$

上一节的内积让我们能谈“垂直”。在 $\mathbb R^3$ 里，标准基 $e_1,e_2,e_3$ 不但线性无关，而且两两垂直、长度都是 $1$；有了它，每个向量只要把三个坐标投影出来就全恢复了。到了无限维 Hilbert 空间，我们想要同样的东西：一族两两正交的单位向量，使每个向量都能按它们“展开”。

但要小心：无限维的展开是**极限意义下的无穷和**，不是有限线性组合；而“足够大的标准正交集一定存在”需要 $\textcolor{red}{\text{Zorn 引理（等价于选择公理 AC）}}$。这一节把这两件事说清楚，并证明：无限维可分 Hilbert 空间只有一个，就是 $\ell^2$。

## 正交、正交补与标准正交集

设 $H$ 是 $\mathbb F=\mathbb R$ 或 $\mathbb C$ 上的内积空间。

**定义 9.4.1（正交）**  
若 $\langle x,y\rangle=0$，就说 $x$ 与 $y$ $\textcolor{blue}{\text{正交}}$，记 $x\perp y$。对子集 $E\subseteq H$，定义它的正交补
$$
E^\perp=\{x\in H:\langle x,e\rangle=0\text{ 对所有 }e\in E\}.
$$

由共轭对称，$x\perp y\iff y\perp x$。若 $x\perp y$，则
$$
\|x+y\|^2=\|x\|^2+\|y\|^2,
$$
因为交叉项 $\langle x,y\rangle+\langle y,x\rangle=0$。这叫**勾股定理**；对有限个两两正交的向量，反复使用可得 $\|\sum_{i=1}^n x_i\|^2=\sum_{i=1}^n\|x_i\|^2$。

**命题 9.4.2（正交补是闭子空间）**  
对任意 $E\subseteq H$，$E^\perp$ 是 $H$ 的闭线性子空间。

**证明**  
$0\in E^\perp$。若 $x,y\in E^\perp$、$\alpha,\beta\in\mathbb F$，则对 $e\in E$，
$$
\langle \alpha x+\beta y,e\rangle=\alpha\langle x,e\rangle+\beta\langle y,e\rangle=0,
$$
故 $\alpha x+\beta y\in E^\perp$，所以 $E^\perp$ 是子空间。再证闭：若 $x_n\in E^\perp$ 且 $x_n\to x$，则对每个 $e\in E$，
$$
|\langle x,e\rangle|=|\langle x-x_n,e\rangle|
\le\|x-x_n\|\,\|e\|\to0,
$$
故 $\langle x,e\rangle=0$，$x\in E^\perp$。$\square$

**定义 9.4.3（标准正交集、标准正交基）**  
设 $E\subseteq H$。若对任意 $e,f\in E$ 都有
$$
\langle e,f\rangle=\begin{cases}1,&e=f,\\0,&e\ne f,\end{cases}
$$
就说 $E$ 是一个 $\textcolor{blue}{\text{标准正交集}}$。若标准正交集 $E$ 在“包含关系”下极大（不能再加上任何新的单位向量而仍保持两两正交），就称 $E$ 是 $H$ 的一个 $\textcolor{blue}{\text{标准正交基}}$。

最熟悉的例子是 $\ell^2$ 的标准向量 $e_n=(0,\dots,0,1,0,\dots)$（第 $n$ 位为 $1$）：它们两两正交且 $\|e_n\|_2=1$，构成 $\ell^2$ 的标准正交基。

> [!WARNING] “标准正交基”不是 Hamel 基
> 在第 7 单元，Hamel 基要求每个向量写成基元素的**有限**线性组合。这里标准正交基在无限维时只保证每个向量是有限线性组合的**极限**。例如在 $\ell^2$ 中，$x=(1,1/2,1/3,\dots)$ 不能写成有限个 $e_n$ 的线性组合，却能写成 $\sum_{n=1}^\infty \frac1n e_n$（按 $\ell^2$ 范数收敛）。两种“基”不是一回事。

## Bessel 不等式

**定理 9.4.4（Bessel 不等式）**  
设 $E$ 是内积空间 $H$ 中的标准正交集。则对每个 $x\in H$，
$$
\textcolor{green}{\sum_{e\in E}|\langle x,e\rangle|^2\le\|x\|^2,}
$$
其中左边定义为所有有限子集 $F\subseteq E$ 的和 $\sum_{e\in F}|\langle x,e\rangle|^2$ 的上确界。并且至多可数多个 $e\in E$ 使 $\langle x,e\rangle\ne0$。

**证明**  
先取 $E$ 的任意有限子集 $F$，令
$$
s_F=\sum_{e\in F}\langle x,e\rangle e.
$$
对每个 $e'\in F$，由标准正交性，
$$
\langle s_F,e'\rangle=\sum_{e\in F}\langle x,e\rangle\langle e,e'\rangle=\langle x,e'\rangle,
$$
所以 $x-s_F\perp e'$，即 $x-s_F\perp s_F$（$s_F$ 是 $F$ 中元素的有限线性组合）。由勾股定理，
$$
\|x\|^2=\|s_F\|^2+\|x-s_F\|^2\ge\|s_F\|^2.
$$
由标准正交性，$\|s_F\|^2=\bigl\|\sum_{e\in F}\langle x,e\rangle e\bigr\|^2=\sum_{e\in F}|\langle x,e\rangle|^2$，故每个有限部分和都不超过 $\|x\|^2$，取上确界即得 Bessel 不等式。

再证非零系数至多可数。对每个正整数 $m$，令 $E_m=\{e\in E:|\langle x,e\rangle|\ge 1/m\}$。若 $F\subseteq E_m$ 是有限子集且共有 $N$ 个元素，则
$$
\frac{N}{m^2}\le\sum_{e\in F}|\langle x,e\rangle|^2\le\|x\|^2,
$$
所以 $N\le m^2\|x\|^2$，即 $E_m$ 是有限集。使 $\langle x,e\rangle\ne0$ 的 $e$ 必属于某个 $E_m$（因 $|\langle x,e\rangle|>0$ 时取 $m>1/|\langle x,e\rangle|$），所以这些 $e$ 组成 $\bigcup_{m=1}^\infty E_m$，是至多可数个有限集的并，至多可数。$\square$

## 标准正交基与 Parseval 等式

**定理 9.4.5（标准正交基的刻画与 Parseval 等式）**  
设 $H$ 是 Hilbert 空间，$E\subseteq H$ 是标准正交集。下面几条等价：

1. $E$ 是标准正交基（极大）；
2. $E^\perp=\{0\}$；
3. 对每个 $x\in H$，$x=\sum_{e\in E}\langle x,e\rangle e$（按极限意义：把非零系数排成序列，部分和按范数收敛到 $x$）；
4. 对每个 $x\in H$，Parseval 等式成立：
   $$
   \textcolor{green}{\|x\|^2=\sum_{e\in E}|\langle x,e\rangle|^2.}
   $$

**证明**  
(1)$\iff$(2)：若 $E$ 不极大，则有标准正交集 $F$ 严格包含 $E$；取 $f\in F\setminus E$，则 $f\ne0$ 且 $f\perp E$，归一化 $f/\|f\|\in E^\perp$，所以 $E^\perp\ne\{0\}$。反过来，若 $E^\perp\ne\{0\}$，取 $x\in E^\perp$ 且 $x\ne0$，则 $x/\|x\|$ 与 $E$ 中每个元素正交且长度为 $1$，可以加入 $E$ 得到更大的标准正交集，故 $E$ 不极大。

(1),(2)$\Rightarrow$(3),(4)：设 $E^\perp=\{0\}$。由 Bessel 定理，非零系数至多可数。若只有有限多个非零系数，直接对它们求有限部分和即可；下面设非零系数有可数无限多个，排成 $e_1,e_2,\dots$（在 ZFC 中合并可数个有限集 $E_m$ 的枚举，用了可数选择 $\mathrm{AC}_\omega$，记入附录 B）。记 $c_n=\langle x,e_n\rangle$，$s_N=\sum_{n=1}^N c_n e_n$。当 $M>N$ 时，由标准正交性
$$
\|s_M-s_N\|^2=\sum_{n=N+1}^M|c_n|^2\to0
$$
（因为 $\sum_n|c_n|^2\le\|x\|^2<\infty$，级数尾项趋于 $0$），所以 $(s_N)$ 是 Cauchy 列。$H$ 完备，故 $y=\lim_N s_N\in H$ 存在。

现在对任意 $e\in E$，由内积连续性（$|\langle y-s_N,e\rangle|\le\|y-s_N\|\to0$），
$$
\langle y,e\rangle=\lim_{N\to\infty}\langle s_N,e\rangle
=\begin{cases}c_j,&e=e_j,\\0,&e\notin\{e_1,e_2,\dots\}.\end{cases}
$$
于是 $\langle x-y,e\rangle=0$ 对所有 $e\in E$ 成立，即 $x-y\in E^\perp=\{0\}$，所以 $x=y=\lim_N s_N$，这就是 (3)。又由范数连续与有限勾股定理，
$$
\|x\|^2=\lim_{N\to\infty}\|s_N\|^2
=\lim_{N\to\infty}\sum_{n=1}^N|c_n|^2
=\sum_{n=1}^\infty|\langle x,e_n\rangle|^2,
$$
而其余 $e\in E$ 的系数为 $0$，故 (4) 成立。

(3)$\Rightarrow$(4) 由范数连续与有限勾股定理即得。(4)$\Rightarrow$(2)：若 $x\in E^\perp$，则所有 $\langle x,e\rangle=0$，由 (4) 得 $\|x\|=0$，故 $x=0$。$\square$

特别地，在标准正交基下，
$$
\langle x,y\rangle=\sum_{e\in E}\langle x,e\rangle\overline{\langle y,e\rangle},
$$
因为两边对 $x,y$ 都是共轭双线性的，且 $x,y$ 都按标准正交基展开（也可由 Parseval 对 $x\pm y$ 用极化恒等式得到）。

## Zorn 引理：一般 Hilbert 空间的标准正交基存在

**定理 9.4.6（标准正交基存在性）**  
每个 Hilbert 空间 $H$ 都有标准正交基。

**证明**  
令 $\mathcal P$ 为 $H$ 的所有标准正交集组成的集合，按包含关系 $\subseteq$ 排序。$\mathcal P$ 非空（$\varnothing\in\mathcal P$）。设 $\mathcal C\subseteq\mathcal P$ 是一条链（其中任意两个元素可比较）。令 $U=\bigcup_{A\in\mathcal C}A$。验证 $U$ 标准正交：任取 $e,f\in U$，则存在 $A,B\in\mathcal C$ 使 $e\in A,f\in B$；由链性，不妨 $A\subseteq B$，于是 $e,f\in B$，而 $B$ 标准正交，故 $\langle e,f\rangle=\delta_{ef}$。所以 $U\in\mathcal P$，且 $U$ 是链 $\mathcal C$ 的上界。

由 Zorn 引理，$\mathcal P$ 有极大元 $M$。按定义，极大标准正交集就是标准正交基。$\square$

> [!NOTE] 逻辑账本：Zorn 引理就是选择公理
> 全节在 ZFC 经典逻辑（排中律 LEM）中工作。定理 9.4.6 中“偏序集每个链有上界，所以有极大元”正是 Zorn 引理；在 ZFC 中 Zorn 引理与选择公理 AC 等价，这里明确记账，记入附录 B。另外，在 Bessel/Parseval 的证明中把可数个有限集 $E_m$ 分别枚举再合并，用了可数选择 $\mathrm{AC}_\omega$，也记在附录 B。有限维情形只需有限次线性代数，不需要 Zorn；可分情形的 Gram–Schmidt 构造（见下）也不需要 Zorn，只需经典逻辑下的是非判断。

## 可分 Hilbert 空间同构于 $\ell^2$

**定义 9.4.7（可分）**  
拓扑空间 $X$ 叫 $\textcolor{blue}{\text{可分的}}$，如果它有可数稠密子集（可数包括有限或与 $\mathbb N$ 等势）。

**引理 9.4.8（可分 Hilbert 空间有可数标准正交基）**  
设 $H$ 是可分 Hilbert 空间，则 $H$ 有至多可数的标准正交基。

**证明**  
取 $H$ 的可数稠密子集 $D=\{d_1,d_2,\dots\}$（有限时在后面重复添加也无妨，使下标为 $\mathbb N$）。用 Gram–Schmidt 递归构造标准正交集 $E$：从 $E_0=\varnothing$ 开始。第 $n$ 步，若 $d_n\in\operatorname{span}(E_{n-1})$，就跳过；否则令
$$
v_n=d_n-\sum_{e\in E_{n-1}}\langle d_n,e\rangle e.
$$
因为 $d_n$ 不在 $E_{n-1}$ 的有限线性张成中，$v_n\ne0$；且对每个 $e'\in E_{n-1}$，$\langle v_n,e'\rangle=0$。令 $e_n=v_n/\|v_n\|$，令 $E_n=E_{n-1}\cup\{e_n\}$ 并把 $e_n$ 收入 $E$；跳过的情形令 $E_n=E_{n-1}$。

每一步只涉及有限和，并且是否跳过由“$d_n$ 是否属于有限维子空间”决定，因此 $E$ 是至多可数的标准正交集。又对每个 $n$，$d_n\in\operatorname{span}(E)$（被选中的情形由 $d_n=v_n+\sum_{e\in E_{n-1}}\langle d_n,e\rangle e$ 且 $v_n=\|v_n\|e_n$ 得到；跳过的情形在更早的有限张成里）。所以 $D\subseteq\operatorname{span}(E)$。设 $x\perp E$，则 $x$ 垂直于 $E$ 的所有有限线性组合，由内积连续性 $x$ 垂直于 $\overline{\operatorname{span}(E)}$；而 $D\subseteq\overline{\operatorname{span}(E)}$ 且 $D$ 稠密，故 $\overline{\operatorname{span}(E)}=H$，于是 $x\perp H$，特别是 $\langle x,x\rangle=0$，$x=0$。因此 $E^\perp=\{0\}$，由定理 9.4.5，$E$ 是标准正交基。$\square$

**定理 9.4.9（可分 Hilbert 空间的分类）**  
设 $H$ 是 $\mathbb F=\mathbb R$ 或 $\mathbb C$ 上的可分 Hilbert 空间。

- 若 $\dim H=n<\infty$，则 $H$ 等距同构于 $\mathbb F^n$（配标准内积）；
- 若 $\dim H=\infty$，则 $H$ 等距同构于 $\ell^2=\ell^2(\mathbb N)$。

也就是说，可分 Hilbert 空间在等距同构意义下只有 $\mathbb F^n$ 和 $\ell^2$ 这两类。

**证明**  
由引理 9.4.8，取至多可数的标准正交基 $E$。若 $H$ 无限维，则 $E$ 必为可数无限：若 $E$ 有限，$\operatorname{span}(E)$ 是有限维闭子空间（推论 9.1.6），由 $E^\perp=\{0\}$ 与正交分解得 $H=\operatorname{span}(E)$，与无限维矛盾。于是把 $E$ 排成 $e_1,e_2,\dots$。

定义
$$
U:H\to\ell^2,\qquad U(x)=(\langle x,e_1\rangle,\langle x,e_2\rangle,\dots).
$$
$U$ 是线性的（内积对第一变量线性）。由 Parseval 等式，
$$
\|Ux\|_2^2=\sum_{n=1}^\infty|\langle x,e_n\rangle|^2=\|x\|^2,
$$
所以 $U$ 保持范数，特别地 $\ker U=\{0\}$，$U$ 是单射。再证满射：任取 $y=(y_n)\in\ell^2$，令 $x_N=\sum_{n=1}^N y_n e_n$。由标准正交性，当 $M>N$ 时
$$
\|x_M-x_N\|^2=\sum_{n=N+1}^M|y_n|^2\to0,
$$
故 $(x_N)$ 是 Cauchy 列；$H$ 完备，存在 $x\in H$ 使 $x_N\to x$。对每个固定的 $j$，由内积连续性，
$$
\langle x,e_j\rangle=\lim_{N\to\infty}\langle x_N,e_j\rangle=y_j
$$
（当 $N\ge j$ 时 $\langle x_N,e_j\rangle=y_j$）。故 $Ux=y$，$U$ 是满射，从而是线性等距同构。线性等距同构保持内积：把范数等式代入极化恒等式即可。有限维情形用同一坐标映射到 $\mathbb F^n$。$\square$

最后说明 $\ell^2$ 确实可分：令 $D$ 为“有限支撑且每个坐标都是有理数”的序列全体（复情形取有理实部、有理虚部），$D$ 可数。任给 $x\in\ell^2$ 和 $\varepsilon>0$，先取 $N$ 使尾部 $\sum_{n>N}|x_n|^2<\varepsilon^2/4$（级数收敛的尾部性质），再对前 $N$ 个坐标各取有理数 $q_n$ 使 $|x_n-q_n|<\varepsilon/(2\sqrt N)$，则截断有理序列 $q\in D$ 满足 $\|x-q\|_2<\varepsilon$。所以 $\ell^2$ 可分。

反过来，对一般指标集 $I$ 令 $\ell^2(I)=\{x:I\to\mathbb F:\sum_{i\in I}|x_i|^2<\infty\}$（这里无穷和是有限子集和的上确界；对每个 $m$，$|x_i|^2\ge1/m$ 的 $i$ 只有有限多个，所以非零坐标至多可数）。若 $I$ 不可数，则标准正交基 $\{e_i:i\in I\}$ 给出的开球 $B(e_i,1/2)$ 两两不交；每个稠密集 $D$ 都必须与每个球相交，而每个点至多属于一个球，于是 $D$ 到 $I$ 有满射，$D$ 不可数，故 $\ell^2(I)$ 不可分。所以可分 Hilbert 空间的标准正交基只能至多可数。

## 动手试试

1. 证明任意 $E\subseteq H$ 的正交补 $E^\perp$ 是闭子空间；在 $\mathbb R^2$ 中求 $\operatorname{span}\{(1,1)\}$ 的正交补。
2. 用 Gram–Schmidt 把 $v_1=(1,1,0)$、$v_2=(1,0,1)$ 化为标准正交组（按给定顺序），并验证结果。
3. 在 $\ell^2$ 中验证标准向量 $e_n=(0,\dots,0,1,0,\dots)$ 是标准正交基；对 $x=(1/2^n)_{n\ge1}$ 计算 $\langle x,e_n\rangle$、$\sum_{n\ge1}|\langle x,e_n\rangle|^2$ 与 $\|x\|_2^2$，验证 Parseval 等式。
4. 证明 $\ell^2(\mathbb N)$ 可分（写出可数稠密子集并证明稠密性）。

> [!SUCCESS]- 答案与提示
> 1. 子空间验证：$0\in E^\perp$；若 $x,y\in E^\perp$，则 $\langle \alpha x+\beta y,e\rangle=\alpha\langle x,e\rangle+\beta\langle y,e\rangle=0$。闭性：若 $x_n\in E^\perp$、$x_n\to x$，则 $|\langle x,e\rangle|=|\langle x-x_n,e\rangle|\le\|x-x_n\|\|e\|\to0$，故 $x\in E^\perp$。在 $\mathbb R^2$ 中，$(a,b)\perp(1,1)\iff a+b=0\iff(a,b)=a(1,-1)$，所以正交补是 $\operatorname{span}\{(1,-1)\}$。
> 2. $e_1=v_1/\|v_1\|=(1,1,0)/\sqrt2=(1/\sqrt2,1/\sqrt2,0)$。$\langle v_2,e_1\rangle=1/\sqrt2$，所以
>    $$
>    v_2-\langle v_2,e_1\rangle e_1=(1,0,1)-\Bigl(\frac12,\frac12,0\Bigr)=\Bigl(\frac12,-\frac12,1\Bigr).
>    $$
>    它的范数为 $\sqrt{\frac14+\frac14+1}=\sqrt{\frac32}=\frac{\sqrt6}{2}$，故
>    $$
>    e_2=\frac{1}{\sqrt6}(1,-1,2)=\Bigl(\frac1{\sqrt6},-\frac1{\sqrt6},\frac2{\sqrt6}\Bigr).
>    $$
>    可验证 $\|e_1\|=\|e_2\|=1$，$e_1\cdot e_2=\frac1{\sqrt{12}}-\frac1{\sqrt{12}}=0$。
> 3. $e_n$ 两两正交且 $\|e_n\|_2=1$。若 $x=(x_n)\in\ell^2$ 且 $x\perp e_n$ 对所有 $n$ 成立，则 $x_n=\langle x,e_n\rangle=0$ 对所有 $n$ 成立，故 $x=0$；所以 $\{e_n\}$ 是标准正交基。对 $x_n=1/2^n$，$\langle x,e_n\rangle=1/2^n$，
>    $$
>    \sum_{n=1}^\infty\Bigl|\frac1{2^n}\Bigr|^2=\sum_{n=1}^\infty\frac1{4^n}=\frac{1/4}{1-1/4}=\frac13,
>    \qquad \|x\|_2^2=\sum_{n=1}^\infty\frac1{4^n}=\frac13,
>    $$
>    两者相等。
> 4. 取 $D=\{(q_1,\dots,q_N,0,0,\dots):N\ge1,\ q_j\in\mathbb Q\}$（复情形取 $q_j\in\mathbb Q+\mathrm i\mathbb Q$）。每个 $N$ 的有限有理坐标序列可数，可数个可数集的并可数，故 $D$ 可数。任给 $x\in\ell^2$ 与 $\varepsilon>0$，取 $N$ 使 $\sum_{n>N}|x_n|^2<\varepsilon^2/4$（先取 $N\ge1$），再取 $q_j\in\mathbb Q$（复情形 $\mathbb Q+\mathrm i\mathbb Q$）使 $|x_j-q_j|<\varepsilon/(2\sqrt N)$（$1\le j\le N$），令 $q=(q_1,\dots,q_N,0,\dots)\in D$。则
>    $$
>    \|x-q\|_2^2=\sum_{j=1}^N|x_j-q_j|^2+\sum_{n>N}|x_n|^2
>    <N\cdot\frac{\varepsilon^2}{4N}+\frac{\varepsilon^2}{4}=\frac{\varepsilon^2}{2}<\varepsilon^2,
>    $$
>    所以 $\|x-q\|_2<\varepsilon$，$D$ 在 $\ell^2$ 中稠密。
