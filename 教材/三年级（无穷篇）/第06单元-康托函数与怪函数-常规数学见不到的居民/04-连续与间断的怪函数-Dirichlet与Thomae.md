# 6.4 连续与间断的怪函数：Dirichlet 与 Thomae

小朋友，画函数图像时最喜欢“笔尖不离开纸”。可有的函数偏偏每个点都在跳，根本连不起来；还有的函数看起来到处是“爆米花”一样的小尖峰，却几乎处处连续，甚至还能做黎曼积分。这一节请出两位居民：**Dirichlet 函数**和 **Thomae 函数**。它们专门用来分清“连续”“黎曼可积”“勒贝格可积”这几件事。

## 连续性与稠密性：两件旧武器

按一年级下册 12.3，$f$ 在 $a$ 处连续，是指

$$
\forall\varepsilon>0\ \exists\delta>0\ \forall x:\quad |x-a|<\delta\ \Longrightarrow\ |f(x)-f(a)|<\varepsilon.
$$

要证明“不连续”，只需找到一个 $\varepsilon>0$，使任意 $\delta>0$ 都有某个 $x$ 满足 $|x-a|<\delta$ 但 $|f(x)-f(a)|\ge\varepsilon$。

还要用 12.3 证明过的事实：任意两个不同实数之间既有有理数，也有无理数。所以任何区间里，有理点和无理点都“挤得满满的”。

## Dirichlet 函数：有理点 1，无理点 0

在 $[0,1]$ 上定义

$$
\textcolor{blue}{D(x)=\mathbf 1_{\mathbb Q}(x)=}
\begin{cases}
1, & x\in\mathbb Q\cap[0,1],\\
0, & x\in[0,1]\setminus\mathbb Q.
\end{cases}
$$

**处处不连续。** 任取 $a\in[0,1]$，取 $\varepsilon=\frac12$。对任意 $\delta>0$，区间 $(a-\delta,a+\delta)\cap[0,1]$ 里既有有理点也有无理点；取与 $a$ 类型相反的一个 $x$，则 $|D(x)-D(a)|=1\ge\varepsilon$。所以 $D$ 在每个点都不连续（12.3 已证）。

**黎曼不可积。** 任取 $[0,1]$ 的一个分割 $P:0=t_0<t_1<\cdots<t_m=1$。每个小区间 $[t_{i-1},t_i]$ 都含有理点和无理点，所以 $D$ 在其上最大值是 $1$、最小值是 $0$。于是

$$
U(D,P)=\sum_{i=1}^m 1\cdot(t_i-t_{i-1})=1,\qquad
L(D,P)=\sum_{i=1}^m 0\cdot(t_i-t_{i-1})=0.
$$

上积分是 $1$，下积分是 $0$，两者不等，所以 $D$ 在 $[0,1]$ 上黎曼不可积（见一年级下册第 13 单元）。

**勒贝格可积，积分为 0。** $\mathbb Q$ 可数，因而勒贝格零测；$D$ 有界、可测，并且 $D=0$ a.e.。由一年级下册 14.3，$\textcolor{green}{\int_0^1D\,dm=0}$。黎曼积分被稠密的有理点“每个小区间都要看最坏值”打败；勒贝格积分把零测集上的值整体忽略，于是 $D$ 和零函数没有区别。

## Thomae 函数：有理点越高越矮的“爆米花”

在 $[0,1]$ 上定义 $\textcolor{blue}{f}$：

$$
f(x)=
\begin{cases}
\dfrac1q, & x=\dfrac pq\in(0,1],\ p,q\in\mathbb N,\ \gcd(p,q)=1,\ q\ge1,\\[2mm]
0, & x\in[0,1]\setminus\mathbb Q\ \text{或}\ x=0.
\end{cases}
$$

这里 $p/q$ 要求是最简分数。几个值：$f(1/2)=1/2$，$f(1/3)=f(2/3)=1/3$，$f(1)=1$，$f(\sqrt2/2)=0$，而 $f(0)=0$ 是**额外约定**（不把 $0$ 写成 $0/1$ 去取 $1$）。它的图像是一串点：分母越大，点越贴近 $x$ 轴，所以也叫“爆米花函数”（popcorn function）。

**定理 6.4.1（连续性）**  $f$ 在 $[0,1]$ 的每个无理点连续，在 $0$ 处也连续；在每个 $a\in\mathbb Q\cap(0,1]$ 处不连续。

**证明。** 先证无理点。设 $a\in[0,1]\setminus\mathbb Q$，则 $f(a)=0$。任给 $\varepsilon>0$，考虑“高个子”集合

$$
S_\varepsilon:=\{x\in[0,1]:\ f(x)\ge\varepsilon\}.
$$

对有理点 $x=p/q$（最简，$0<x\le1$），$f(x)=1/q\ge\varepsilon$ 当且仅当 $q\le1/\varepsilon$。对每个 $q\le1/\varepsilon$，满足 $0<p\le q$ 的 $p$ 只有有限多个；所以 $S_\varepsilon$ 是有限集。又 $a$ 是无理点，不在 $S_\varepsilon$ 中。令

$$
\delta:=\min\{|a-s|:s\in S_\varepsilon\}>0
$$

（若 $S_\varepsilon$ 为空，任取 $\delta=1$）。当 $|x-a|<\delta$ 时，$x\notin S_\varepsilon$：若 $x$ 是无理点或 $0$，$|f(x)-f(a)|=0$；若有理点，$f(x)<\varepsilon$。两种情形都给出 $|f(x)-f(a)|<\varepsilon$。所以 $f$ 在 $a$ 连续。

再看 $0$。$f(0)=0$。任给 $\varepsilon>0$，取 $\delta=\varepsilon$。若 $0<x<\delta$ 且 $x=p/q$ 为最简分数（$p\ge1$），则 $1/q\le p/q=x<\varepsilon$，所以 $|f(x)-f(0)|=f(x)=1/q<\varepsilon$；无理点处函数值是 $0$。所以 $f$ 在 $0$ 连续。

最后看 $a=p/q\in\mathbb Q\cap(0,1]$（最简）。$f(a)=1/q>0$。取 $\varepsilon=\frac1{2q}$。任意 $\delta>0$，区间 $(a-\delta,a+\delta)\cap[0,1]$ 中有无理点 $x$，而 $f(x)=0$，于是 $|f(x)-f(a)|=\frac1q\ge\varepsilon$。所以 $f$ 在 $a$ 不连续。$\square$

> [!NOTE] 约定带来的小例外
> 通常说 Thomae 函数“在无理点连续、在有理点不连续”，这是对定义域 $(0,1)$ 或 $\mathbb R\setminus\{0\}$ 说的。在 $[0,1]$ 上把 $f(0)$ 定义为 $0$ 后，$0$ 是有理点却连续——它是不连续点集合 $\mathbb Q\cap(0,1]$ 的唯一例外。写结论时不要漏掉这个约定。

**定理 6.4.2（黎曼可积）**  $f$ 在 $[0,1]$ 上黎曼可积，且 $\int_0^1f(x)\,dx=0$。

**证明。** 任给 $\varepsilon>0$。集合 $S:=\{x\in[0,1]:f(x)\ge\varepsilon/2\}$ 是有限集（理由同上，取 $q\le2/\varepsilon$）。$0\notin S$（因为 $f(0)=0$），$S$ 中最多有 $k$ 个点。

若 $S=\varnothing$，则 $f<\varepsilon/2$ 处处成立，任意分割的上和都不超过 $\varepsilon/2<\varepsilon$。

若 $S\ne\varnothing$，取一个分割 $P$，使 $S$ 的每个点都落在一个小区间里，并且这些“特殊小区间”的长度之和小于 $\varepsilon/2$：具体地，给每个 $s\in S$ 配一个含 $s$ 的小区间 $J_s\subseteq[0,1]$（若 $s=1$ 就取 $[1-\eta,1]$，若 $s\in(0,1)$ 取 $[s-\eta,s+\eta]$），取 $\eta>0$ 足够小，使这些小区间的并的总长度小于 $\varepsilon/2$；相邻或重叠的区间合并，再把它们的端点补进分割，得到 $P$。

在特殊小区间上，$0\le f\le1$，贡献至多 $1\times$（总长度）$<\varepsilon/2$。在其余小区间上，每个点都不属于 $S$，即 $f<\varepsilon/2$ 处处成立，所以上确界不超过 $\varepsilon/2$，总贡献不超过 $\frac{\varepsilon}{2}\times1=\frac{\varepsilon}{2}$。于是

$$
U(f,P)<\frac{\varepsilon}{2}+\frac{\varepsilon}{2}=\varepsilon.
$$

另一方面 $f\ge0$，所以 $L(f,P)\ge0$。对一切 $\varepsilon>0$ 有 $0\le\underline{\int}f\le\overline{\int}f\le\varepsilon$，故上下积分都等于 $0$，$f$ 黎曼可积且积分为 $0$。$\square$

同样地，$f=0$ a.e.（只在可数个有理点上不为零），所以勒贝格积分也是 $0$。事实上，有界函数黎曼可积当且仅当不连续点集是零测集（Lebesgue 判别法，这里不展开）；$D$ 的不连续点集是整个 $[0,1]$，$f$ 的不连续点集只是可数集，两者的差别正好被这条判别法抓住。

## 两位居民对比表

| 项目 | Dirichlet 函数 $D=\mathbf 1_{\mathbb Q}$ | Thomae 函数 $f$（$f(0)=0$） |
| --- | --- | --- |
| 取值 | 有理点 $1$，无理点 $0$ | 无理点与 $0$ 处 $0$，最简分数 $p/q$ 处 $1/q$ |
| 连续点 | 没有 | 全部无理点，以及 $0$ |
| 不连续点 | 整个 $[0,1]$ | $\mathbb Q\cap(0,1]$（可数集） |
| 不连续点集的测度 | $1$ | $0$ |
| 黎曼积分 | 不可积：任意分割上和 $1$、下和 $0$ | 可积，$\int_0^1f=0$ |
| 勒贝格积分 | 可积，$\int_0^1D=0$ | 可积，$\int_0^1f=0$ |
| 靠什么被“原谅” | 勒贝格积分忽略零测集 $\mathbb Q$ | 坏点只有可数个，且峰值随分母变小 |

## 动手试试

1. 按定理 6.4.1 的证法，写出 $f$ 在 $a=\sqrt2/2$ 处连续的完整论证（可用“对给定 $\varepsilon$，$S_\varepsilon$ 有限且不含 $\sqrt2/2$”的格式）。
2. 证明 $f$ 在 $a=1/2$ 处不连续；并写出 $f$ 在 $x=0$ 与 $x=1$ 处的连续性和理由。
3. 写出 $D$ 在 $[0,1]$ 上的上积分与下积分，并解释为什么 $D$ 黎曼不可积却勒贝格可积、积分为 $0$。
4. 对 Thomae 函数，列出 $\varepsilon=\frac13$ 时集合 $S_\varepsilon=\{x\in[0,1]:f(x)\ge\frac13\}$ 的全部元素，并求 $U(f,P)$ 的一个尽量小的上界（取一个具体分割）。

> [!SUCCESS]- 答案与提示
> 1. $a=\sqrt2/2$ 是无理数，$f(a)=0$。任给 $\varepsilon>0$，$S_\varepsilon=\{x\in[0,1]:f(x)\ge\varepsilon\}$ 只含分母 $q\le1/\varepsilon$ 的最简分数，因而有限；又 $a\notin S_\varepsilon$。令 $\delta=\min\{|a-s|:s\in S_\varepsilon\}>0$（$S_\varepsilon$ 空时任取 $\delta=1$）。当 $|x-a|<\delta$ 时，$x$ 是无理点或 $0$ 时 $|f(x)-f(a)|=0$；$x$ 是有理点时 $x\notin S_\varepsilon$，故 $f(x)<\varepsilon$。总之 $|f(x)-f(a)|<\varepsilon$，所以 $f$ 在 $\sqrt2/2$ 连续。
> 2. $f(1/2)=1/2$。取 $\varepsilon=1/4$；任意 $\delta>0$，$(1/2-\delta,1/2+\delta)\cap[0,1]$ 内有无理数 $x$，$f(x)=0$，于是 $|f(x)-f(1/2)|=1/2\ge\varepsilon$，故不连续。在 $0$ 处：$f(0)=0$，任意 $\varepsilon>0$ 取 $\delta=\varepsilon$，$0<x<\varepsilon$ 时无理点函数值 $0$，有理点 $p/q$ 有 $1/q\le p/q=x<\varepsilon$，故连续。在 $1$ 处：$f(1)=1$，附近有有理点 $1-1/q$（最简分母 $q$）函数值 $1/q\to0$，以及无理点函数值 $0$，取 $\varepsilon=1/2$ 即知不连续。
> 3. 任意分割 $P$ 的每个小区间都含有理点与无理点，所以 $U(D,P)=1$、$L(D,P)=0$；上积分 $1$，下积分 $0$，不可积。Lebesgue 方面：$D$ 有界可测，且只在可数集 $\mathbb Q\cap[0,1]$ 上非零，所以 $D=0$ a.e.，$\int_0^1D\,dm=0$。
> 4. $f(x)\ge\frac13$ 当且仅当 $x=p/q$ 最简且 $q\le3$，再加上 $x=1$ 也满足（$f(1)=1$）。$q=1$：$x=1$；$q=2$：$x=1/2$；$q=3$：$x=1/3,2/3$。所以 $S_{1/3}=\{1/3,1/2,2/3,1\}$。取分割 $P=\{0,\frac13-\eta,\frac13+\eta,\frac12-\eta,\frac12+\eta,\frac23-\eta,\frac23+\eta,1-\eta,1\}$（$0<\eta<\frac1{12}$）；四个特殊小区间总长 $7\eta$（前三个各长 $2\eta$，含 $1$ 的长 $\eta$），其余区间上 $f<\frac13$，故 $U(f,P)\le 7\eta\cdot1+\frac13\cdot(1-7\eta)<7\eta+\frac13$；这个粗上界随 $\eta\to0$ 可任意接近 $\frac13$（例如 $\eta=\frac1{100}$ 时 $U<\frac7{100}+\frac13<0.41$）。若再利用剩余区间上 $f\le\frac14$（剩余区间含 $1/4,3/4$ 而不含分母 $1,2,3$ 的其他有理点），还可得到更小的上界 $U(f,P)\le7\eta+\frac14(1-7\eta)$。
