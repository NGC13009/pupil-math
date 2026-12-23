# 1.5 全有界、列紧、紧致；Heine–Borel 定理

小朋友，上一节我们有了完备性：柯西列一定收敛。这一节再加一个“小得能用有限个球罩住”的条件，就能把无穷多个点的空间压缩成“有限可管”的紧致空间。在 $\mathbb R^n$ 里，这件事有一个人人爱用的名字——Heine–Borel 定理：“闭且有界就是紧致”。但先打个预防针：$\textcolor{red}{\text{在一般度量空间里，闭且有界并不等于紧致}}$。这一节我们把道理讲清楚，并把哪一步用了选择公理记在账本上。

## 全有界：有限个球就能罩住

**定义 1.5.1（全有界）**  
设 $(X,d)$ 是度量空间。称 $X$ $\textcolor{blue}{\text{全有界}}$，如果对每个 $\varepsilon>0$，都存在有限个点 $x_1,\dots,x_n\in X$，使得
$$
X=\bigcup_{i=1}^n B(x_i,\varepsilon).
$$
也就是说，任意给定精度 $\varepsilon$，都能用有限多个半径为 $\varepsilon$ 的开球把整个空间盖住；点集 $\{x_1,\dots,x_n\}$ 叫作一个有限 $\varepsilon$-网（网点本身要在 $X$ 里）。空空间约定为全有界（取 $n=0$）。

这里开球取严格小于，即 $B(x,\varepsilon)=\{y\in X:d(x,y)<\varepsilon\}$。把半径写成 $\varepsilon/2$ 就能从“$\le\varepsilon$ 的网”换到“$<\varepsilon$ 的网”，所以两种约定等价。

> [!NOTE] 有界与全有界不是一回事
> 有界说的是“整个空间能装进一个球”，全有界说的是“任意精度下都能用有限多个小球罩住”。后者比前者强。

**命题 1.5.2（全有界的基本性质）**  
1. 全有界的度量空间一定有界。
2. 有限度量空间总是全有界的。
3. 全有界空间的子集也全有界。

**证明。**  
1. 取 $\varepsilon=1$，设 $F=\{x_1,\dots,x_n\}$ 是有限 $1$-网。固定一点 $x_0\in X$（若 $X=\varnothing$ 平凡）。对任意 $x\in X$，有某个 $x_i$ 使 $d(x,x_i)<1$，于是
   $$
   d(x,x_0)\le d(x,x_i)+d(x_i,x_0)<1+\max_{1\le j\le n}d(x_j,x_0).
   $$
   所以 $X$ 包含在 $B\bigl(x_0,\,1+\max_j d(x_j,x_0)\bigr)$ 里，有界。
2. 若 $X=\{x_1,\dots,x_n\}$ 有限，则对任意 $\varepsilon>0$，$X\subseteq\bigcup_{i=1}^n B(x_i,\varepsilon)$。
3. 若 $Y\subseteq X$，任给 $\varepsilon>0$。因为 $X$ 全有界，存在有限 $\varepsilon/2$-网 $F=\{x_1,\dots,x_n\}\subseteq X$。对每个满足 $B(x_i,\varepsilon/2)\cap Y\ne\varnothing$ 的 $i$，取一个点 $y_i\in B(x_i,\varepsilon/2)\cap Y$（有限次选取，不用 AC）；这些 $y_i\in Y$ 组成有限集 $G$。任取 $y\in Y$，有某个 $x_i\in F$ 使 $d(y,x_i)<\varepsilon/2$，于是对应的 $y_i$ 存在，且
   $$
   d(y,y_i)\le d(y,x_i)+d(x_i,y_i)<\frac{\varepsilon}{2}+\frac{\varepsilon}{2}=\varepsilon,
   $$
   故 $G$ 是 $Y$ 的有限 $\varepsilon$-网（网点都在 $Y$ 里）。所以 $Y$ 全有界。$\square$

**反例 1.5.3（有界但不全有界）**  
取一个无限集 $X$ 配上离散度量
$$
d(x,y)=\begin{cases}0,&x=y,\\1,&x\ne y.\end{cases}
$$
它的直径是 $1$，所以有界。但取 $\varepsilon=\tfrac12$，每个球 $B(x,\tfrac12)=\{x\}$ 只含一个点，任何有限个球只能盖住有限多个点，盖不住无限集 $X$。所以 $X$ 不是全有界的。这个例子还说明：在有界性上，“直径不超过 $1$”并不稀奇，稀奇的是全有界。

## 度量空间里紧致、列紧、完备全有界三等价

**定义 1.5.4（列紧与紧致）**  
- 称 $(X,d)$ $\textcolor{blue}{\text{列紧}}$，如果 $X$ 中每个序列都有收敛子列，且子列的极限在 $X$ 里。  
- 称 $(X,d)$ $\textcolor{blue}{\text{紧致}}$，如果 $X$ 的每个开覆盖都有有限子覆盖：只要一族开集 $\{U_i\}_{i\in I}$ 满足 $X=\bigcup_{i\in I}U_i$，就存在有限个下标 $i_1,\dots,i_m$ 使 $X=U_{i_1}\cup\cdots\cup U_{i_m}$。

紧致是拓扑性质，列紧看起来像序列性质；在度量空间里它们碰巧等价，但证明里藏着一个选择原则。

**定理 1.5.5（度量空间的基本定理）**  
设 $(X,d)$ 是度量空间。下列三条等价：
$$
\text{(1) }X\text{ 紧致};\qquad
\text{(2) }X\text{ 列紧};\qquad
\text{(3) }X\text{ 完备且全有界}.
$$

**证明梗概（每一步的依据都写出来）。**

**(1) $\Rightarrow$ (2).** 设 $(x_n)$ 是 $X$ 中序列，反设它没有收敛子列。先说明：对每个 $x\in X$，都存在 $r>0$，使开球 $B(x,r)$ 只含序列中的有限多项。否则若对每个 $k\ge1$，$B(x,1/k)$ 都含无穷多项，就递归取 $n_k$ 为大于 $n_{k-1}$ 且满足 $x_{n_k}\in B(x,1/k)$ 的最小下标（自然数的非空子集有最小元）。这样 $d(x_{n_k},x)<1/k$，得到子列 $x_{n_k}\to x$，矛盾。

现在把“所有只含有限多项的开球”收集成族 $\mathcal U$。由上面一段，$\mathcal U$ 覆盖 $X$；每个成员都是开集。由紧致性，取有限个球 $B(x_1,r_1),\dots,B(x_m,r_m)\in\mathcal U$ 覆盖 $X$。每个球只含有限多项，有限个这样的球合起来只含有限多项，但所有 $x_n$ 都在它们的并里，矛盾。故 $(x_n)$ 必有收敛子列。这里只用经典逻辑（反证法与取最小下标），不用选择公理。

**(2) $\Rightarrow$ (3) 之完备性.** 设 $(x_n)$ 是柯西列。由列紧取子列 $x_{n_k}\to x$。对任意 $\varepsilon>0$，取 $N$ 使 $m,n\ge N$ 时 $d(x_m,x_n)<\varepsilon/2$；再取 $k$ 使 $n_k\ge N$ 且 $d(x_{n_k},x)<\varepsilon/2$。则当 $n\ge N$ 时
$$
d(x_n,x)\le d(x_n,x_{n_k})+d(x_{n_k},x)<\varepsilon,
$$
所以 $x_n\to x$，$X$ 完备。

**(2) $\Rightarrow$ (3) 之全有界性.** 反设 $X$ 不全有界，则存在 $\varepsilon>0$，使 $X$ 没有有限 $\varepsilon$-网。任取 $x_1\in X$；若已取 $x_1,\dots,x_n$，则集合
$$
X\setminus\bigcup_{i=1}^n B(x_i,\varepsilon)
$$
非空（否则 $\{x_1,\dots,x_n\}$ 就是有限 $\varepsilon$-网），从中取 $x_{n+1}$。这样递归得到的序列满足：当 $i<j$ 时 $d(x_i,x_j)\ge\varepsilon$，因此它没有任何柯西子列，更没有任何收敛子列，与列紧矛盾。这里递归地从随 $n$ 变化的非空集合中取点，用的是**可数依赖选择 DC**。

**(3) $\Rightarrow$ (1).** 设 $X$ 完备且全有界。先证列紧。对每个 $k\ge1$，取有限 $1/k$-网 $F_k$（若对每个 $k$ 同时选一个网，这一步用**可数选择 AC$_\omega$**；若把一串网作为给定数据，就不需要用选择）。设 $(x_n)$ 是任意序列；若它的取值只有有限多个，则某个值出现无穷多次，常值子列收敛。否则按如下方式抽取子列：约定 $S_0=\{1,2,\dots\}$、$n_0=0$。已知无限集 $S_{k-1}$，因为 $F_k$ 是有限 $1/k$-网，至少有一个 $f_k\in F_k$ 使 $B(f_k,1/k)$ 含 $S_{k-1}$ 中无穷多个下标；令 $S_k=\{n\in S_{k-1}:x_n\in B(f_k,1/k)\}$，它是无限集，再取 $n_k$ 为 $S_k$ 中大于 $n_{k-1}$ 的最小下标。于是 $j,k\ge m$ 时，$x_{n_j},x_{n_k}\in B(f_m,1/m)$，故
$$
d(x_{n_j},x_{n_k})<\frac2m.
$$
所以 $(x_{n_k})$ 是柯西列，由完备性收敛。故 $X$ 列紧。

再证列紧推出紧致。设开覆盖 $\mathcal U$ 没有有限子覆盖。对每个 $k$，取有限 $1/k$-网 $F_k$。如果对每个 $f\in F_k$ 都存在 $U_f\in\mathcal U$ 使 $B(f,1/k)\subseteq U_f$，那么有限多个 $U_f$ 就覆盖 $X$，矛盾；所以存在 $f_k\in F_k$，使 $B(f_k,1/k)$ 不包含于任何 $U\in\mathcal U$。序列 $(f_k)$ 有收敛子列 $f_{k_j}\to x$。取 $U\in\mathcal U$ 使 $x\in U$；由 $U$ 开，存在 $r>0$ 使 $B(x,r)\subseteq U$。当 $j$ 足够大时 $d(f_{k_j},x)<r/2$ 且 $1/k_j<r/2$，于是对任意 $y\in B(f_{k_j},1/k_j)$，
$$
d(y,x)\le d(y,f_{k_j})+d(f_{k_j},x)<\frac1{k_j}+\frac r2<r,
$$
即 $B(f_{k_j},1/k_j)\subseteq B(x,r)\subseteq U$，与 $f_{k_j}$ 的取法矛盾。故 $\mathcal U$ 有有限子覆盖，$X$ 紧致。$\square$

> [!IMPORTANT] 第 1.5 节选择与逻辑账本
> - 紧致 $\Rightarrow$ 列紧：只用经典逻辑（反证法、自然数取最小元），不用 AC。
> - 列紧 $\Rightarrow$ 完备：不用选择。
> - 列紧 $\Rightarrow$ 全有界：递归从非空集合取点，用**可数依赖选择 DC**。
> - 完备 + 全有界 $\Rightarrow$ 紧致：同时选每个 $k$ 的有限 $1/k$-网，用**可数选择 AC$_\omega$**；若网已经作为数据给出，则这一步不用选择。
> - 结论：在 ZFC 中，“度量空间中紧致 $\Leftrightarrow$ 列紧 $\Leftrightarrow$ 完备且全有界”成立。DC 与 AC$_\omega$ 的账记在附录 B。构造性版本不把“全有界”当纯存在命题，而把有限 $\varepsilon$-网作为数据交出来（见第 11.6 节）。

## Heine–Borel 定理与它的边界

**定理 1.5.6（Heine–Borel，$\mathbb R^n$ 版本）**  
在 $\mathbb R^n$ 中取欧氏度量 $d_2$（或第 1.7 节的 $d_1,d_\infty$；它们与 $d_2$ 互相控制，因而有相同的紧致子集）。对子集 $A\subseteq\mathbb R^n$，
$$
\textcolor{green}{A\text{ 紧致}\iff A\text{ 在 }\mathbb R^n\text{ 中闭且有界}.}
$$

**证明。**  
若 $A=\varnothing$，它闭、有界且紧致，结论成立；以下设 $A\ne\varnothing$。先设 $A$ 闭且有界。因为 $A$ 有界，存在 $M>0$ 使 $A\subseteq[-M,M]^n$。给定 $\varepsilon>0$，取整数 $N$ 使 $\frac{2M\sqrt n}{N}<\varepsilon$，把 $[-M,M]^n$ 均分成有限多个边长 $\frac{2M}{N}$ 的小方盒；每个小方盒取一个顶点，得到有限集 $F$。任意 $x\in[-M,M]^n$ 到所在小方盒所选顶点的距离不超过小方盒对角线 $\frac{2M\sqrt n}{N}<\varepsilon$，所以 $F$ 是 $[-M,M]^n$ 的有限 $\varepsilon$-网（且 $F\subseteq[-M,M]^n$），即 $[-M,M]^n$ 全有界；再由命题 1.5.2(3)，子集 $A$ 也全有界。又 $\mathbb R^n$ 完备（坐标柯西列在 $\mathbb R$ 中收敛，有限个坐标同时取极限即得向量极限），而完备空间的闭子集仍完备：若子集中的柯西列在 $\mathbb R^n$ 中收敛到 $x$，由闭性 $x\in A$。于是 $A$ 完备且全有界；按定理 1.5.5 的证明路线走 $(3)\Rightarrow(1)$，这里所需的有限 $1/k$-网由上述显式网格给出，不需要再选择，故 $A$ 紧致。

反过来，设 $A$ 紧致。由定理 1.5.5，$A$ 完备且全有界；全有界由命题 1.5.2 推出有界。再证 $A$ 闭：设 $x\notin A$。对每个 $a\in A$，$d(a,x)>0$，所有满足 $0<r<d(a,x)/2$ 的球 $B(a,r)$ 覆盖 $A$。由紧致性取有限个球 $B(a_1,r_1),\dots,B(a_m,r_m)$ 覆盖 $A$，其中 $r_i<d(a_i,x)/2$。令 $\delta=\frac12\min_i d(a_i,x)>0$。若 $y\in B(x,\delta)$ 且 $y\in B(a_i,r_i)$，则
$$
d(a_i,x)\le d(a_i,y)+d(y,x)<r_i+\delta<d(a_i,x),
$$
矛盾。所以 $B(x,\delta)$ 与 $A$ 不交，补集 $\mathbb R^n\setminus A$ 开，$A$ 闭。$\square$

> [!NOTE] 为什么 $\mathbb R^n$ 这么乖
> 关键在于“有界 $\Rightarrow$ 全有界”。在 $\mathbb R^n$ 里，有界集可以装进有限维盒子，盒子用有限网格就能任意精度地罩住；到无限维，这个办法立刻失效。

**定理 1.5.7（一般度量空间的正确版本）**  
设 $(X,d)$ 完备，$A\subseteq X$。则
$$
A\text{ 紧致}\iff A\text{ 在 }X\text{ 中闭，且 }A\text{ 全有界}.
$$
这是把“有界”换成“全有界”后的普遍定理。证明：若 $A$ 在 $X$ 中闭且全有界，则由例 1.4.5，$A$ 作为闭子集完备，再由定理 1.5.5 得 $A$ 紧致。反过来，若 $A$ 紧致，则 $A$ 作为度量空间完备且全有界（定理 1.5.5）；又紧致子集在 Hausdorff 空间中闭（第 3.1 节，或仿定理 1.5.6 的反向证明），故 $A$ 在 $X$ 中闭。特别地，一般度量空间里只能说“紧致 $\Rightarrow$ 闭且有界”，反过来不成立。

> [!WARNING] Heine–Borel 在一般度量空间不成立的四个反例
> 1. **空间本身不完备：** 取 $X=(0,1)$ 配通常度量。$A=X$ 在 $X$ 中闭且有界，但开覆盖 $\{(1/n,1):n\ge2\}$ 没有有限子覆盖（有限个区间 $(1/n_1,1),\dots,(1/n_k,1)$ 的并是 $(1/N,1)$，其中 $N=\max n_i$，取 $1/(N+1)$ 就漏掉）；等价地，序列 $1/n$（$n\ge2$）在 $X$ 中没有收敛子列。它不是紧致的。
> 2. **有界毫无约束：** 无限集 $X$ 配离散度量。$X$ 本身闭、有界（直径 $1$）、完备，但不全有界，因而不紧致；开覆盖由所有单点集组成，没有有限子覆盖。
> 3. **空间完备且无限维：** 取有界实序列空间
>    $$
>    \ell^\infty=\Bigl\{a=(a_n)_{n\ge1}:\sup_n|a_n|<\infty\Bigr\},\qquad
>    d_\infty(a,b)=\sup_n|a_n-b_n|.
>    $$
>    它是完备度量空间（柯西列逐坐标收敛且一致有界）。令 $e^{(k)}$ 为第 $k$ 位是 $1$、其余为 $0$ 的序列，则 $e^{(k)}$ 全在闭单位球 $\overline{B(0,1)}$ 中，而 $k\ne l$ 时 $d_\infty(e^{(k)},e^{(l)})=1$。闭单位球闭且有界，但其中序列 $(e^{(k)})$ 没有收敛子列（收敛列必为柯西列，而两两距离为 $1$ 的序列不可能是柯西列），所以它不是紧致的。
> 4. **连 $\mathbb Q$ 里也会出事：** $A=\mathbb Q\cap[0,1]$ 在 $\mathbb Q$ 中闭且有界。取 $r_n\in\mathbb Q\cap[0,1]$ 使 $r_n\to\sqrt2/2$（例如十进制截断），则 $(r_n)$ 是 $A$ 中的柯西列，它的任何子列在 $\mathbb R$ 中仍收敛到 $\sqrt2/2\notin\mathbb Q$，故在 $\mathbb Q$ 中没有收敛子列；所以 $A$ 不列紧、不紧致。

一个度量空间如果满足“每个闭且有界子集都紧致”，就说它具有 $\textcolor{blue}{\text{Heine–Borel 性质}}$。$\mathbb R^n$ 有；上面四个例子分别是无限离散空间、不完备度量空间和无限维赋范空间中的反例（第 4 个例子又给出了不完备的 $\mathbb Q$），说明这些类型的空间未必具有 Heine–Borel 性质。

## 一致连续：$\delta$ 不随点跑

**定义 1.5.8（一致连续；与定义 1.3.6 相同，这里重述以便引用）**  
设 $(X,d_X)$、$(Y,d_Y)$ 是度量空间，$f:X\to Y$。称 $f$ $\textcolor{blue}{\text{一致连续}}$，如果
$$
\forall\varepsilon>0\ \exists\delta>0\ \forall x,y\in X,\qquad
d_X(x,y)<\delta\ \Longrightarrow\ d_Y(f(x),f(y))<\varepsilon.
$$
比较连续的定义：
$$
\text{连续：}\quad \forall x\in X\ \forall\varepsilon>0\ \exists\delta>0\ \forall y\in X,\quad d_X(x,y)<\delta\Rightarrow d_Y(f(x),f(y))<\varepsilon.
$$
区别只在量词顺序：一致连续的 $\delta$ 只依赖 $\varepsilon$，对所有点 $x$ 通用；连续则每个 $x$ 可以有自己的 $\delta$。若存在常数 $L\ge0$ 使
$$
d_Y(f(x),f(y))\le L\,d_X(x,y)\qquad(\forall x,y\in X),
$$
称 $f$ 是 $\textcolor{blue}{L\text{-Lipschitz}}$ 的；取 $\delta=\frac{\varepsilon}{L+1}$ 便知 Lipschitz 映射一致连续。

**定理 1.5.9（紧致定义域上的连续函数一致连续）**  
设 $X$ 紧致，$Y$ 是度量空间，$f:X\to Y$ 连续，则 $f$ 一致连续。

**证明。** 若 $X=\varnothing$ 结论平凡，设 $X\ne\varnothing$。给定 $\varepsilon>0$。对每个 $x\in X$，由 $f$ 在 $x$ 连续，存在 $\eta>0$ 使 $d_X(x,y)<\eta$ 时 $d_Y(f(x),f(y))<\varepsilon/2$。为避免对每个 $x$ 同时挑选一个 $\eta$，用上确界规范地定义
$$
\delta(x)=\sup\Bigl\{\delta\in(0,1]:\ \forall y\in X,\ d_X(x,y)<\delta\Rightarrow d_Y(f(x),f(y))<\varepsilon/2\Bigr\}.
$$
这个集合非空（含足够小的正数）、关于半径向下封闭，且以 $1$ 为上界，所以上确界存在，且 $\delta(x)>0$；任何小于 $\delta(x)$ 的正数都属于该集合（因为可在集合中取更大的半径）。开球族 $\{B(x,\delta(x)/2):x\in X\}$ 覆盖 $X$；由 $X$ 紧致，取有限子覆盖
$$
X=\bigcup_{i=1}^m B\bigl(x_i,\delta(x_i)/2\bigr).
$$
令 $\delta=\frac12\min_{1\le i\le m}\delta(x_i)>0$。若 $d_X(x,y)<\delta$，取 $i$ 使 $x\in B(x_i,\delta(x_i)/2)$，则
$$
d_X(y,x_i)\le d_X(y,x)+d_X(x,x_i)<\delta+\frac{\delta(x_i)}2\le\delta(x_i),
$$
所以 $d_Y(f(y),f(x_i))<\varepsilon/2$；同理 $d_X(x,x_i)<\delta(x_i)/2<\delta(x_i)$ 给出 $d_Y(f(x),f(x_i))<\varepsilon/2$。于是
$$
d_Y(f(x),f(y))\le d_Y(f(x),f(x_i))+d_Y(f(x_i),f(y))<\varepsilon.
$$
故 $f$ 一致连续。$\square$

> [!NOTE] 这里的账本
> 证明用上确界 $\delta(x)$ 一次定出所有点的半径，避免了对每个 $x\in X$ 使用选择公理；实际用的是实数完备性（上确界存在）与经典逻辑。若按某些教材逐个选取 $\delta_x$，那一步是在 $X$ 上做一次选择，账本要记 AC。

**例子 1.5.10.**  
- $f(x)=x^2$ 在 $[0,1]$ 上连续且定义域紧致，所以一致连续；在 $\mathbb R$ 上不一致连续：取 $x_n=n$，$y_n=n+1/n$，则 $|x_n-y_n|=1/n\to0$，而 $|f(x_n)-f(y_n)|=2+1/n^2>2$。
- $f(x)=1/x$ 在 $(0,1)$ 上连续，但取 $x_n=1/n$、$y_n=1/(2n)$（$n\ge2$），有 $|x_n-y_n|=1/(2n)\to0$，而 $|f(x_n)-f(y_n)|=n\to\infty$，所以不一致连续。定义域不紧致时，连续不保证一致连续。
- $f(x)=\sin x$ 在 $\mathbb R$ 上满足 $|\sin x-\sin y|\le|x-y|$（和差化积公式），是 $1$-Lipschitz，因而一致连续。

## 动手试试

1. 判断下列空间是否（i）有界、（ii）全有界、（iii）完备、（iv）紧致，并简述理由：  
   (a) 无限集 $X$ 配离散度量；  
   (b) $(0,1)$ 配通常度量；  
   (c) $\{0\}\cup\{1/n:n\ge1\}$ 配通常度量；  
   (d) $\mathbb Q\cap[0,1]$ 配通常度量。
2. 证明：若 $A$ 是度量空间 $X$ 的全有界子集，则 $A$ 的闭包 $\overline A$ 也全有界。
3. 判断下列函数是否一致连续，并给出证明或反例：  
   (a) $f(x)=x^2$ 在 $[0,1]$ 上；  
   (b) $f(x)=x^2$ 在 $\mathbb R$ 上；  
   (c) $f(x)=1/x$ 在 $(0,1)$ 上；  
   (d) $f(x)=\sin x$ 在 $\mathbb R$ 上。
4. 判断对错并说明理由：  
   (a) $\mathbb R^2$ 中的闭单位圆盘 $\{x:x_1^2+x_2^2\le1\}$ 是紧致的；  
   (b) 在 $\mathbb Q$ 中，$[0,1]\cap\mathbb Q$ 是紧致的；  
   (c) 在 $\ell^\infty$ 中，闭单位球是紧致的；  
   (d) 在任意完备度量空间中，闭且有界都推出紧致。
5. 逻辑账本小测：定理 1.5.5 的三个方向中，哪些不需要选择公理？哪些用到了可数选择 AC$_\omega$ 或可数依赖选择 DC？为什么构造性数学要把有限 $\varepsilon$-网当作“给出来的数据”？

> [!SUCCESS]- 答案与提示
> 1. (a) 有界（直径 $1$）；不全有界（$\varepsilon=\tfrac12$ 时球是单点）；完备（柯西列最终常值）；不紧致（无限个单点构成开覆盖，无有限子覆盖）。  
>    (b) 有界；全有界（对任意 $\varepsilon>0$ 取 $N\ge2$ 使 $1/N<\varepsilon$，有限格点 $\{k/N:1\le k\le N-1\}\subseteq(0,1)$ 就是 $\varepsilon$-网：靠近 $0$ 的点到 $1/N$ 的距离小于 $1/N$，其余点到最近格点的距离不超过 $1/(2N)$，靠近 $1$ 的点同理）；不完备（$1/n$（$n\ge2$）柯西但极限 $0\notin(0,1)$）；不紧致（覆盖 $\{(1/n,1):n\ge2\}$ 无有限子覆盖）。  
>    (c) 有界；全有界（是紧致集 $[0,1]$ 的子集，或直接构造网）；完备（闭子集，或柯西列极限在集合中）；紧致（闭且有界，Heine–Borel）。  
>    (d) 有界；全有界（是 $[0,1]$ 的子集）；不完备（取有理数 $r_n\to\sqrt2/2$，它是 $\mathbb Q$ 中的柯西列但极限不在 $\mathbb Q$）；不紧致（在 $\mathbb Q$ 中不列紧）。
> 2. 任给 $\varepsilon>0$。由 $A$ 全有界，存在有限集 $F=\{x_1,\dots,x_n\}$ 使 $A\subseteq\bigcup_{i=1}^n B(x_i,\varepsilon/2)$。取闭包：
>    $$
>    \overline A\subseteq \operatorname{cl}\Bigl(\bigcup_{i=1}^n B(x_i,\varepsilon/2)\Bigr)
>    =\bigcup_{i=1}^n\operatorname{cl}B(x_i,\varepsilon/2)
>    \subseteq\bigcup_{i=1}^n\{y:d(x_i,y)\le\varepsilon/2\}
>    \subseteq\bigcup_{i=1}^n B(x_i,\varepsilon).
>    $$
>    这里 $\operatorname{cl}$ 表示取闭包，有限并的闭包等于闭包的并；闭球 $\{d(x_i,y)\le\varepsilon/2\}$ 含在开球 $B(x_i,\varepsilon)$ 里（注意闭球 $\overline B(x_i,\varepsilon/2)$ 与开球的闭包 $\operatorname{cl}B(x_i,\varepsilon/2)$ 记号不同，后者总含于前者）。故同一个 $F$ 是 $\overline A$ 的有限 $\varepsilon$-网，$\overline A$ 全有界。
> 3. (a) 一致连续。理由一：$[0,1]$ 紧致且 $x^2$ 连续，由定理 1.5.9。也可直接算：$|x^2-y^2|=|x+y||x-y|\le2|x-y|$，取 $\delta=\varepsilon/2$。  
>    (b) 不一致连续。取 $x_n=n$、$y_n=n+1/n$，则 $|x_n-y_n|=1/n\to0$，但 $|x_n^2-y_n^2|=2+1/n^2\ge2$，取 $\varepsilon=1$ 就找不到公共 $\delta$。  
>    (c) 不一致连续。取 $x_n=1/n$、$y_n=1/(2n)$（$n\ge2$），则 $|x_n-y_n|=1/(2n)\to0$，但 $|1/x_n-1/y_n|=n\to\infty$；对 $\varepsilon=1$ 任何 $\delta>0$ 都不能保证函数值差小于 $1$。  
>    (d) 一致连续。对任意 $x,y\in\mathbb R$，
>    $$
>    |\sin x-\sin y|=2\Bigl|\sin\frac{x-y}{2}\cos\frac{x+y}{2}\Bigr|
>    \le 2\Bigl|\sin\frac{x-y}{2}\Bigr|\le|x-y|,
>    $$
>    所以 $\sin$ 是 $1$-Lipschitz 的；对 $\varepsilon>0$ 取 $\delta=\varepsilon$ 即可。
> 4. (a) 对。闭单位圆盘是 $\mathbb R^2$ 中的闭集且有界，由 Heine–Borel 定理紧致。  
>    (b) 错。$[0,1]\cap\mathbb Q$ 在 $\mathbb Q$ 中闭且有界，但 $\mathbb Q$ 不完备；取有理数序列 $r_n\to\sqrt2/2$，它在 $[0,1]\cap\mathbb Q$ 中却没有收敛子列（在 $\mathbb R$ 中收敛子列极限只能是 $\sqrt2/2\notin\mathbb Q$），故不列紧、不紧致。  
>    (c) 错。$\ell^\infty$ 中闭单位球闭且有界，但 $e^{(k)}$ 两两距离为 $1$，没有收敛子列；这正是定理 1.5.7 的第三个反例。  
>    (d) 错。反例同上：$\ell^\infty$ 完备，闭单位球闭且有界却不紧致。需要把“有界”加强成“全有界”，才有定理 1.5.7。
> 5. “紧致 $\Rightarrow$ 列紧”只用反证法和自然数取最小元，属经典逻辑 LEM，不用 AC；“列紧 $\Rightarrow$ 完备”不用选择；“列紧 $\Rightarrow$ 全有界”中递归从非空集合选 $x_{n+1}$，用 DC；“完备 + 全有界 $\Rightarrow$ 紧致”中同时选取每个 $k$ 的有限 $1/k$-网，用 AC$_\omega$（若这串网作为数据给出则不需要选择）。构造性数学不能从“存在有限网”直接“提取”出网来算，因为存在命题在 Prop 里不携带可计算数据；把网作为数据交出来，才能写出构造性证明与算法（第 11.6 节）。
