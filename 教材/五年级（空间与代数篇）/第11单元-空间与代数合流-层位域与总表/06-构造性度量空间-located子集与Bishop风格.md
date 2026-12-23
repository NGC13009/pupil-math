# 11.6 构造性度量空间：located 子集、全有界＋完备，Bishop 风格

小朋友，在 ZFC 里我们想“任取一个 $x$”，写“若 $d(x,A)=0$ 则 $x\in A$”，说“紧致就是每个开覆盖有有限子覆盖”，都理直气壮。到了构造数学（Bishop 风格，在 CIC 里写成类型与数据）里，情况变了：**存在必须带构造，否定不等于肯定的另一面，排中律（LEM）不能随手用**。数学分析不能因此停摆；Bishop 在 1967 年把分析重新搭了一遍：实数用逼近序列给出，度量空间带着距离函数，子集要“有位置”（located），紧致就用“全有界 + 完备”来定义。这一节我们走进这座“构造工坊”，看清每个概念的构造内容，也把和经典点集紧致的差别记在账本上。

本节公式与说法在 CIC 中可写成类型；`Record` 片段是教学伪代码，不声称在具体版本上机编译。每一处额外假设都记入附录 B。

## 构造性实数：逼近就是数

回忆二年级第 10 单元的构造性实数。一个实数 $x$ 由一列带有模数的有理逼近给出：例如给出有理数 $x_N\in\mathbb Q$（$N=0,1,2,\ldots$），满足
$$
|x-x_N|<2^{-N}\qquad(N=0,1,2,\ldots),
$$
两个这样的名字 $x,y$ 相等，意思是
$$
x=y\iff \forall N,\ |x_N-y_N|\le 2^{-N+1}
$$
（或等价地用逐级逼近判定）。$\textcolor{red}{x=y\text{ 是一个命题（Prop），一般不可判定}}$。序关系用正信息定义：
$$
x<y\iff \exists q\in\mathbb Q,\ x<q<y,
$$
而 $x\le y$ 定义为 $\neg(y<x)$。注意 $x\ne0$ 在构造数学里通常写成“$x$ 离开 $0$”（apart from $0$），即 $x<0\lor x>0$，而不是仅仅 $\neg(x=0)$。

为什么等零不可判定？给一台图灵机 $M$，定义可计算实数 $x_M$：若 $M$ 在第 $k$ 步首次停机，则 $x_M=2^{-k}$；若永不停机，则 $x_M=0$。要逼近 $x_M$ 到 $2^{-N}$ 以内，只需模拟 $M$ 前 $N$ 步：若前 $N$ 步内停机就输出 $2^{-k}$，否则输出 $0$（若以后停机，误差 $<2^{-N}$）。所以 $x_M$ 是可计算实数，而判定 $x_M=0$ 就等于判定 $M$ 是否永不停机——停机问题不可判定。因此 $\textcolor{red}{\text{不能假设每个构造性实数都满足 }x=0\lor x\ne0}$，更不能假设三分律 $x<y\lor x=y\lor x>y$。

## 构造性度量空间

**定义 11.6.1（构造性度量空间）**  
一个 $\textcolor{blue}{\text{构造性度量空间}}$（Bishop 度量空间）由类型 $X$、距离函数 $d:X\times X\to\mathbb R$（$\mathbb R$ 是构造性实数）以及以下证明组成：
$$
\begin{aligned}
&\text{(M1)}\quad \forall x,y,\ 0\le d(x,y);\\
&\text{(M2)}\quad \forall x,\ d(x,x)=0;\\
&\text{(M3)}\quad \forall x,y,\ d(x,y)=0\ \Rightarrow\ x=y;\\
&\text{(M4)}\quad \forall x,y,\ d(x,y)=d(y,x);\\
&\text{(M5)}\quad \forall x,y,z,\ d(x,z)\le d(x,y)+d(y,z).
\end{aligned}
$$
在 CIC 中写成：

```coq
Record CMetricSpace := {
  X : Type;
  d : X -> X -> R;
  d_nonneg : forall x y : X, 0 <= d x y;
  d_refl   : forall x : X, d x x = 0;
  d_sep    : forall x y : X, d x y = 0 -> x = y;
  d_sym    : forall x y : X, d x y = d y x;
  d_tri    : forall x y z : X, d x z <= d x y + d y z
}.
```

这里 `X : Type` 是点的类型，`d` 是真正返回构造性实数的**函数**（计算数据），五条公理是 `Prop` 里的证明。若把 `d_sep` 换成“$d(x,y)=0$ 只给出等价关系 $\equiv$ 的证明”，得到伪度量与商；实际使用时把 $X$ 换成商类型或把等词换成集合体（setoid）等价即可。开球仍定义为
$$
B(x,r)=\{y\in X:d(x,y)<r\}\qquad(r>0);
$$
这里 $r>0$ 是正信息，$d(x,y)<r$ 也是正信息。

**序列与完备.** 序列 $x_n\to x$ 定义为 $\forall\varepsilon>0\ \exists N\ \forall n\ge N,\ d(x_n,x)<\varepsilon$；柯西列定义为 $\forall\varepsilon>0\ \exists N\ \forall m,n\ge N,\ d(x_m,x_n)<\varepsilon$。

> [!IMPORTANT] 模数要写进数据
> 在构造版本里，我们常把一个序列连同**模数函数**一起给出：给定 $k\in\mathbb N$（代表 $\varepsilon=2^{-k}$），直接给出 $N(k)$，使 $m,n\ge N(k)\Rightarrow d(x_m,x_n)<2^{-k}$。若只写 $\forall k\ \exists N$ 而想把 $N$ 当成函数取出来，这一步是**可数选择（CC）**，在 CIC 中不能免费做。本节的“柯西列”“收敛”在构造工坊里都理解为带模数的数据；经典 ZFC 写法则把它当成普通命题。

**定义 11.6.2（完备、全有界）**  
度量空间 $(X,d)$ 叫作：

- $\textcolor{blue}{\text{完备的}}$，如果每个带模数的柯西列都收敛到 $X$ 中一点；
- $\textcolor{blue}{\text{全有界的}}$，如果对每个 $\varepsilon>0$，存在 $n\in\mathbb N$ 与有限个点 $x_1,\ldots,x_n\in X$（允许 $n=0$ 处理空空间），使对每个 $x\in X$ 存在 $i$ 满足 $d(x,x_i)<\varepsilon$。这样的有限集叫 $\varepsilon$-网。

全有界说的是：不管精度要求多高，整个空间都能被**有限个**小球盖住，而且求网的过程要有构造。经典 ZFC 里全有界也是同一个定义。

## located 子集与正距离

在 ZFC 中，任意非空子集 $A\subseteq X$ 的距离 $d(x,A)=\inf_{a\in A}d(x,a)$ 都存在，因为实数有确界原理；所以“located”在经典数学里不显眼。但在构造数学里，$\inf$ 不会凭空存在；需要给出下界和任意精度的逼近。

**定义 11.6.3（located 子集）**  
设 $(X,d)$ 是构造性度量空间，$A\subseteq X$ 是非空子集（给定至少一个元素，或另作处理）。$A$ 叫作 $\textcolor{blue}{\text{located}}$（有位置的），如果对每个 $x\in X$，下确界
$$
d(x,A)=\inf_{a\in A}d(x,a)
$$
作为构造性实数存在：即有一个函数 $d_A:X\to\mathbb R$ 满足

1. 下界：$\forall a\in A,\ d_A(x)\le d(x,a)$；
2. 逼近：$\forall\varepsilon>0\ \exists a\in A,\ d(x,a)<d_A(x)+\varepsilon$。

第二点是关键在于：它不只是“$d_A(x)$ 比谁都小”，而是**给出任意精度的见证点 $a$**；下界加逼近唯一确定 $d_A(x)$。在 CIC 中可写成：

```coq
Record Located (X : CMetricSpace) (A : X -> Prop) := {
  dA : X -> R;
  dA_lower : forall (x : X) (a : X), A a -> dA x <= d x a;
  dA_approx : forall (x : X) (eps : R), 0 < eps ->
      exists a : X, A a /\ d x a < dA x + eps
}.
```

这里 `dA` 是计算数据的函数；若希望“逼近点”本身也能被程序取出，应把 `exists` 换成类型层的 `sigT : { a : X | A a /\ ... }`。只写成 `Prop` 的存在适合证明，不等于可计算。

**定理 11.6.4（located 距离函数是 1-Lipschitz 的）**  
若 $A$ 是 located 的，则对任意 $x,y\in X$，
$$
\textcolor{green}{|d(x,A)-d(y,A)|\le d(x,y)}.
$$
特别地 $x\mapsto d(x,A)$ 一致连续。

**证明.**  
对任意 $a\in A$，由三角不等式 $d(x,a)\le d(x,y)+d(y,a)$。由下界 $d(x,A)\le d(x,a)$，所以
$$
d(x,A)\le d(x,y)+d(y,a)\qquad(\forall a\in A).
$$
这说明 $d(x,A)-d(x,y)$ 是族 $\{d(y,a):a\in A\}$ 的一个下界。$d(y,A)$ 是最大下界（下确界），故
$$
d(x,A)-d(x,y)\le d(y,A),\quad\text{即}\quad d(x,A)-d(y,A)\le d(x,y).
$$
交换 $x,y$ 得反向不等式，合并即得结论。证明只用了下界与下确界的定义，没有用排中律或选择公理。$\square$

**例子 11.6.5（有位置的集合）**  
在 $\mathbb R$ 中：

- 有限集 $\{r_1,\ldots,r_n\}$ 是 located 的：$d(x,A)=\min_i|x-r_i|$，有限个实数的 $\min$ 可以按构造性方式逐对取较小者；
- 闭区间 $[a,b]$ 是 located 的：$d(x,[a,b])=\max\{a-x,\ 0,\ x-b\}$（三个构造性实数的最大值可计算）；
- 开区间 $(a,b)$ 是 located 的：$d(x,(a,b))=\max\{a-x,\ 0,\ x-b\}$（在区间内距离为 $0$，在外面是到端点的距离；逼近点可取靠近端点的有理点）；
- 闭球 $\overline B(c,r)=\{x:d(x,c)\le r\}$ 在 $\mathbb R^n$ 中是 located 的：$d(x,\overline B(c,r))=\max\{d(x,c)-r,0\}$；注意对构造性实数，取 $\max$ 是可计算的（不是用排中律分类）。

**例子 11.6.6（一个不可 located 的候选）**  
设 $P$ 是一个尚未判定的命题，定义
$$
A_P=\{x\in\mathbb R:x=0\ \text{或}\ (P\ \text{且}\ x=1/2)\}.
$$
若 $A_P$ 是 located 的，设 $d=d_{A_P}(1/2)$。由逼近性质取误差 $\varepsilon=1/8$，存在 $a\in A_P$ 使 $|1/2-a|<d+1/8$；同时把 $d$ 用有理数 $q$ 逼近到误差 $1/8$。

- 若 $q<1/4$，则 $d<3/8$，于是存在 $a\in A_P$ 使 $|1/2-a|<1/2$。在 $A_P$ 中满足这个不等式的元素只能是 $a=1/2$（$a=0$ 时距离正好 $1/2$），这只有在 $P$ 成立时才能把 $1/2$ 放进 $A_P$，所以推出 $P$。
- 若 $q\ge1/4$，则 $d>1/8>0$。若 $P$ 成立，则 $1/2\in A_P$，距离应为 $0$，矛盾；所以推出 $\neg P$。

因此 $A_P$ located $\Rightarrow$ $P\lor\neg P$。对任意不可判定命题，我们不能构造地证明 $A_P$ located。这正是 located 的“信息含量”：它把下确界变成可计算的函数，能帮助判定 $P$。在 ZFC 中当然每个这样的 $A_P$ 都有距离（因为 $P$ 非真即假），所以上述讨论只在去掉 LEM 的构造框架里发生。

**正距离.** 两个子集 $A,B$ 叫作**正分离**的（有正距离），如果存在有理数 $r>0$ 使
$$
\forall a\in A\ \forall b\in B,\quad d(a,b)\ge r.
$$
记作 $d(A,B)>0$。注意“$A\cap B=\varnothing$”是一个否定命题：$\forall x,\ \neg(A(x)\land B(x))$；它不提供任何 $r>0$。即使 $A=\{0\}$、$B=\mathbb R\setminus\{0\}$ 不交，距离也是 $0$。所以在构造讨论中，需要正距离时要把“存在正下界 $r$”明确列为假设（例如说“$A,B$ 正分离”），不能从“不交”自动变出来。经典 ZFC 里“紧致集与不交闭集有正距离”的证明用到了 LEM 和序列/开覆盖论证，到了构造框架要重新检查条件。

## 全有界＋完备：Bishop 的紧致

**定义 11.6.7（紧致，Bishop 意义）**  
一个构造性度量空间叫作 $\textcolor{blue}{\text{紧致的}}$（Bishop 意义），如果它**完备且全有界**。本册有时写“Bishop 紧致”以区别于点集拓扑的开覆盖紧致。

**定理 11.6.8（$[0,1]$ 是 Bishop 紧致的）**  
闭区间 $[0,1]$ 在构造意义下完备且全有界。

**证明（全有界）.** 给定 $\varepsilon>0$，由阿基米德性质取 $n\in\mathbb N$ 使 $2/n<\varepsilon$。取有限网
$$
F_n=\Bigl\{0,\frac1n,\frac2n,\ldots,1\Bigr\}.
$$
对任意 $x\in[0,1]$，把 $x$ 用有理数 $q$ 逼近到 $|x-q|<1/n$。因为 $x\in[0,1]$，有 $-1/n<q<1+1/n$，于是 $nq\in(-1,n+1)$。取整数 $k\in\{0,1,\ldots,n\}$ 使 $|nq-k|<1$（在 $[0,n]$ 中取最接近 $nq$ 的整数即可），则 $|q-k/n|<1/n$，从而
$$
\Bigl|x-\frac kn\Bigr|\le |x-q|+\Bigl|q-\frac kn\Bigr|<\frac1n+\frac1n=\frac2n<\varepsilon.
$$
故 $F_n$ 是 $\varepsilon$-网，$[0,1]$ 全有界；求 $F_n$ 的过程只用有理数运算与阿基米德性质。

**证明（完备）.** 设 $(x_m)$ 是 $[0,1]$ 中带模数的柯西列。由构造性实数的完备性（二年级第 10 单元），它在 $\mathbb R$ 中有极限 $x$。验证 $x\in[0,1]$：若 $x<0$，取有理数 $\varepsilon>0$ 使 $x+\varepsilon<0$（例如 $\varepsilon=-x/2$ 的逼近），并取 $m$ 使 $|x_m-x|<\varepsilon/2$，则 $x_m<x+\varepsilon/2<0$，与 $x_m\ge0$ 矛盾。所以 $\neg(x<0)$，即 $0\le x$。同理 $x\le1$。因此极限落回 $[0,1]$。$\square$

类似地，任意闭区间 $[a,b]$、有限乘积 $[0,1]^n$、以及 Cantor 空间 $2^{\mathbb N}$（取度量 $d(\alpha,\beta)=2^{-n}$，$n$ 为第一位不同的下标，相同则 $0$）都是 Bishop 紧致的。有限乘积的证明是构造性的：全有界用乘积分点，完备用逐坐标求极限；这正是第 3.2 节“有限乘积的构造性证明”的度量版本。

**与开覆盖紧致的比较.** 点集拓扑里的紧致是：每个开覆盖有有限子覆盖。它和 Bishop 紧致在经典 ZFC 的度量空间里等价，但这条等价不是免费的：

- **开覆盖紧致 $\Rightarrow$ 全有界**：这一步可以构造地证明。对给定的 $\varepsilon>0$，全体开球 $\{B(x,\varepsilon):x\in X\}$ 是一个开覆盖；有限子覆盖 $B(x_1,\varepsilon),\ldots,B(x_n,\varepsilon)$ 的中心 $x_1,\ldots,x_n$ 就是 $\varepsilon$-网。这一步没有用 LEM，也没有选代表。
- **开覆盖紧致 $\Rightarrow$ 完备**：常见证明若从“逐级取总有界网、抽子列”入手，会用到可数选择/依赖选择（CC/DC）；但直接对给定柯西列用开覆盖紧致性制造矛盾（或先得到聚类点，再用最小下标递归取子列）只需排中律/经典逻辑，不必额外选择。构造上两条路线都不能原样照搬。
- **全有界 + 完备 $\Rightarrow$ 开覆盖紧致**：这是经典的“度量空间紧致性定理”，证明通常用反证与序列构造（若开覆盖无有限子覆盖，则用 DC 逐次造点列并推出与全有界/完备矛盾），**账本：LEM、DC/可数选择**。
- **Bishop 紧致不能构造地推出开覆盖紧致**：$[0,1]$ 是 Bishop 紧致的，但“$[0,1]$ 的每个开覆盖都有有限子覆盖”在 Bishop 构造体系中不是可证定理（它不是 Bishop 紧致定义的推论）；若把它当作公理加入，会得到比 Bishop 体系更强的原则。反之，开覆盖紧致本身在无 LEM 的框架里是一个很强的二阶式条件（量化到所有开集族），不是由“有限 $\varepsilon$-网 + 完备”这些正数据免费长出来的。

所以在本册中说“紧致”时，先看上下文：**点集拓扑章节（ZFC）** 默认开覆盖紧致；**构造性一节（CIC/Bishop）** 默认全有界 + 完备。两者靠定理连接，而定理有账本。

## 逐点连续性、实数与账本

**定义 11.6.9（逐点连续与一致连续）**  
$f:(X,d_X)\to(Y,d_Y)$ 在 $x\in X$ 处连续，如果
$$
\forall\varepsilon>0\ \exists\delta>0\ \forall y\in X,\quad d_X(x,y)<\delta\ \Rightarrow\ d_Y(f(x),f(y))<\varepsilon.
$$
$f$ 一致连续，如果
$$
\forall\varepsilon>0\ \exists\delta>0\ \forall x,y\in X,\quad d_X(x,y)<\delta\ \Rightarrow\ d_Y(f(x),f(y))<\varepsilon.
$$
两者在写法上只差量词顺序：一致连续的 $\delta$ 不依赖 $x$。证明“一致连续 $\Rightarrow$ 连续”只需固定任意 $x_0$，在一致连续定义中把第一个变量取为 $x_0$（保留 $y$ 任意）并取同一个 $\delta$，无用选择。但从“对每个 $x$ 有 $\delta(x,\varepsilon)$”想得到一个函数 $(x,\varepsilon)\mapsto\delta(x,\varepsilon)$，需要从 $\forall x\exists\delta$ 选择——在 CIC 里这正是不允许的（除非定义里已经把 $\delta$ 作为数据的函数给出）。

**哪些结论可以放心用，哪些要记账.** 下面这张表是本节的“使用说明”：

| 步骤/结论 | 构造性状态（CIC/Bishop） | 说明 |
| --- | --- | --- |
| 度量公理、开球、三角不等式 | 可直接构造，不用 LEM/AC | 只用定义与正信息 |
| 从 $\forall k\exists N$ 取模数函数 $N(k)$ | **需要可数选择（CC）**或把模数写进定义 | CIC 中 `forall k, exists N` 不能变出函数 |
| 柯西列收敛极限唯一 | 可构造 | 若 $x_n\to x,y$，则 $d(x,y)=0$（对任意 $\varepsilon$ 用三角不等式） |
| 任意非空子集有距离（located） | **一般不成立**；ZFC 中成立 | 经典靠 LEM+确界原理；构造中 located 是额外数据 |
| 不交子集有正距离 | **不成立**；“正分离”要作为假设 | 不交是否定命题，不给 $r>0$ |
| $[0,1]$、$2^{\mathbb N}$、有限乘积 Bishop 紧致 | 可构造 | 全有界网与完备性都可显式给出 |
| 开覆盖紧致 $\Rightarrow$ 全有界 | 可构造 | 用全体 $\varepsilon$-球覆盖取有限子覆盖 |
| 全有界 + 完备 $\Leftrightarrow$ 开覆盖紧致 $\Leftrightarrow$ 列紧 | 只在 ZFC 中成立（LEM + DC/CC） | 构造上不自动；Bishop 紧致不推开覆盖紧致 |
| 紧致（Bishop）上逐点连续 $\Rightarrow$ 一致连续 | 不自动推出；需额外一致模数、附加连续模假设或 Fan Theorem 类原则 | 本册不把“裸的 $\forall x\,\exists\delta$”自动变成一致连续 |
| 符号变化函数的零点 | 近似中值定理：在适当的连续性/一致连续或有界性条件下，可用区间搜索/带容差的二分构造任意精度的近似零点（对任意 $\varepsilon>0$ 找到使 $\lvert f(x)\rvert<\varepsilon$ 的 $x$） | 一般“存在 $c$ 使 $f(c)=0$”的精确中值定理不构造成立，需额外条件或数据（如有效根隔离）；不能靠实数的序三分律选择半步 |

最后一行提醒：在构造实数上，方程 $f(x)=0$ 的解集 $\{x:f(x)=0\}$ 未必是 located 的，也未必能判定某点属不属于它。要区分近似零点与精确零点：在适当的连续性/一致连续条件下可用区间搜索或带容差的二分求任意精度的近似零点；精确零点存在需要额外条件或数据，不能靠对 $f(c)-y$ 作“非正即负”的三分律来直接二分定位。构造性分析不是把经典定理逐字抄一遍，而是**把每个“存在”换成可计算的逼近，把每个“非此即彼”换成明确的假设**。

## 小试牛刀

1. 在任意构造性度量空间中，证明开球 $B(x,r)$ 是开集：对每个 $y\in B(x,r)$，构造 $\delta>0$ 使 $B(y,\delta)\subseteq B(x,r)$。证明中不能使用排中律，只需正信息。
2. 不用“$x$ 落在哪个小区间”的分类，证明 $[0,1]$ 全有界：对给定 $\varepsilon>0$，写出一个有限 $\varepsilon$-网，并说明任意 $x\in[0,1]$ 为什么能构造地找到网中离它小于 $\varepsilon$ 的点。
3. 证明 located 子集的距离函数满足 $|d(x,A)-d(y,A)|\le d(x,y)$；再验证 $A=[0,1]$ 时 $d(x,A)=\max\{-x,0,x-1\}$ 满足定义中的下界与逼近两条。
4. 设 $P$ 是未判定命题，$A_P=\{0\}\cup\{1/2:P\text{ 成立}\}$（即 $x\in A_P\iff x=0\lor(P\land x=1/2)$）。证明：若 $A_P$ 是 located 的，则 $P\lor\neg P$。说明这个例子为什么在 ZFC 中不构成反例。
5. 判断对错并说明理由：
   (1) 在构造数学中，Bishop 紧致度量空间一定是开覆盖紧致的；
   (2) 在构造数学中，开覆盖紧致的度量空间一定全有界；
   (3) 两个不交子集一定有正距离；
   (4) 在 ZFC 中，每个非空子集都是 located 的；
   (5) 在纯 CIC 中，从“对每个 $x,\varepsilon$ 存在 $\delta$”可以直接定义一个函数 $\delta(x,\varepsilon)$。

> [!SUCCESS]- 答案与提示
> 1. 设 $y\in B(x,r)$，即 $d(x,y)<r$，于是 $\delta:=(r-d(x,y))/2>0$（构造性实数减法与除以 $2$ 都可计算）。若 $z\in B(y,\delta)$，由三角不等式
>    $$d(x,z)\le d(x,y)+d(y,z)<d(x,y)+\delta<r,$$
>    故 $z\in B(x,r)$。全程只用严格不等式的正信息与三角不等式，没有分类或反证。
> 2. 取 $n\in\mathbb N$ 使 $2/n<\varepsilon$，令 $F_n=\{0,1/n,\ldots,1\}$。对 $x\in[0,1]$，取有理数 $q$ 使 $|x-q|<1/n$；由 $0\le x\le1$ 得 $-1/n<q<1+1/n$，所以 $nq\in(-1,n+1)$。取 $k\in\{0,\ldots,n\}$ 最接近 $nq$，则 $|q-k/n|<1/n$，于是 $|x-k/n|<2/n<\varepsilon$。有理数 $q$ 来自构造性实数的逼近数据，$k$ 可用有理数的有限比较算出，不需要判断 $x$ 与格点的大小关系。
> 3. 第一问见定理 11.6.4 的证明：对任意 $a\in A$ 有 $d(x,a)\le d(x,y)+d(y,a)$，取下界得 $d(x,A)-d(x,y)\le d(y,A)$，交换 $x,y$ 即得。第二问：记 $m(x)=\max\{-x,0,x-1\}$（构造性最大值可计算）。下界：对 $a\in[0,1]$，有 $-x\le a-x\le|x-a|$（因 $a\ge0$），$0\le|x-a|$，且 $x-1\le x-a\le|x-a|$（因 $a\le1$），故 $m(x)\le|x-a|=d(x,a)$。逼近：给定 $\varepsilon>0$，取有理数 $q$ 使 $|x-q|<\varepsilon/2$；有理数的序可判定，于是构造地取 $a\in[0,1]\cap\mathbb Q$：$q\le0$ 时取 $a=0$，$0\le q\le1$ 时取 $a=q$，$q\ge1$ 时取 $a=1$；此时 $|q-a|=m(q)$。三个函数 $-x,0,x-1$ 都是 $1$-Lipschitz 的，有限个 $1$-Lipschitz 函数的最大值仍是 $1$-Lipschitz 的，所以 $|m(q)-m(x)|\le|q-x|$。于是
>    $$|x-a|\le|x-q|+|q-a|<\frac{\varepsilon}{2}+m(q)\le\frac{\varepsilon}{2}+m(x)+|q-x|<m(x)+\varepsilon.$$
>    因此 $m$ 满足下界与任意精度逼近，$d(x,[0,1])=m(x)$。
> 4. 设 $d=d_{A_P}(1/2)$。由 located 的逼近性质（取 $\varepsilon=1/8$）与 $d$ 的有理逼近 $q$（误差 $<1/8$）：若 $q<1/4$，则 $d<3/8$，存在 $a\in A_P$ 使 $|1/2-a|<d+1/8<1/2$；$a=0$ 时左边 $=1/2$，故只能 $a=1/2$，按 $A_P$ 的定义推出 $P$。若 $q\ge1/4$，则 $d>1/8>0$；若 $P$ 真则 $1/2\in A_P$，距离为 $0$，矛盾，故 $\neg P$。于是 $P\lor\neg P$。在 ZFC 中每个命题 $P$ 非真即假，$A_P$ 是普通的 $\{0\}$ 或 $\{0,1/2\}$，距离都存在（$\inf$ 存在），所以这不是 ZFC 的反例；它只说明 located 在无 LEM 时不是自动的。
> 5. (1) 错；Bishop 紧致指全有界 + 完备，不能构造地推出开覆盖紧致；$[0,1]$ 就是例子（Bishop 紧致，但开覆盖紧致不是 Bishop 体系的定理）。(2) 对；取全体开球 $\{B(x,\varepsilon):x\in X\}$ 作为开覆盖，有限子覆盖的中心给出有限 $\varepsilon$-网，这一步不用选择。(3) 错；不交是 $\forall x\neg(Ax\land Bx)$ 的否定信息，不提供 $r>0$；例如 $\{0\}$ 与 $\mathbb R\setminus\{0\}$ 不交但距离为 $0$。要有正距离需额外假设正分离。(4) 对；ZFC 中实数有确界原理，非空下有界集合 $\{d(x,a):a\in A\}$ 的下确界存在，所以每个非空子集都有距离函数；located 是构造数学里才有内容的限制。(5) 错；从 `forall x, exists delta` 到函数 `fun x => delta` 需要选择原则（在 CIC 里没有），只能把 $\delta$ 作为数据写进“连续”的定义，或显式加入所需选择原则并记账。
