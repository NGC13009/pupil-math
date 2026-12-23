# 2.6 分离公理 $T_0$–$T_4$；Hausdorff 空间里极限唯一

小朋友，2.5 节我们发现：一般拓扑空间里序列的极限可能不唯一，平凡拓扑里一个序列甚至收敛到每个点。原因很直观：开集太少，点与点“挤”在一起分不开。这一节我们给“能不能分开”排出五个等级 $T_0,T_1,T_2,T_3,T_4$，看清它们谁强谁弱，并证明：$\textcolor{green}{\text{Hausdorff 空间里序列、网、滤子的极限都唯一}}$。

## 从 $T_0$ 到 $T_2$：点与点怎么分开

以下 $(X,\tau)$ 都是拓扑空间；$x\neq y$ 表示 $x,y$ 是两个不同的点。

**定义 2.6.1（$T_0,T_1,T_2$）**  
- 称 $X$ 是 $\textcolor{blue}{T_0}$ 空间（Kolmogorov 空间），如果对任意不同的 $x,y\in X$，存在开集 $U$ 恰好包含其中一个，即 $(x\in U,\ y\notin U)$ 或 $(y\in U,\ x\notin U)$。
- 称 $X$ 是 $\textcolor{blue}{T_1}$ 空间，如果对任意不同的 $x,y\in X$，存在开集 $U$ 使 $x\in U$ 且 $y\notin U$。
- 称 $X$ 是 $\textcolor{blue}{T_2}$ 空间（或 **Hausdorff 空间**），如果对任意不同的 $x,y\in X$，存在开集 $U,V$ 使 $x\in U$、$y\in V$、$U\cap V=\emptyset$。

三句话记：$T_0$ 要求“至少有一个开集能辨别两点”；$T_1$ 要求“一个点能被开集从另一个点单方面隔开”；$T_2$ 要求“两点各有一个互不相交的开邻域”。注意 $T_1$ 定义中 $x,y$ 是任意不同的两点，对调 $x,y$ 的角色，就得到反方向的隔离；所以 $T_1$ 实际上两个方向都有，只是两个方向可以各用各的开集。

**命题 2.6.2（$T_1$ 的几种说法）**  
对拓扑空间 $X$，以下条件等价：

1. $X$ 是 $T_1$ 空间；
2. 对每个 $y\in X$，单点集 $\{y\}$ 是闭集；
3. 对每个 $y\in X$，$X\setminus\{y\}$ 是开集；
4. $X$ 的每个有限子集都是闭集。

**证明**  
(1)$\Rightarrow$(2)：固定 $y$。令 $V=\bigcup\{U\subseteq X:U\text{ 开且 }y\notin U\}$。由拓扑公理，$V$ 是开集。每个参与并的 $U$ 都不含 $y$，所以 $V\subseteq X\setminus\{y\}$。反过来，任取 $x\in X\setminus\{y\}$，则 $x\neq y$，由 $T_1$ 存在开集 $U$ 使 $x\in U$、$y\notin U$，于是 $x\in V$。所以 $X\setminus\{y\}=V$ 是开集（若 $X=\{y\}$，这是空并 $\emptyset$，也是开集）。所以补集 $\{y\}$ 闭。  
(2)$\Leftrightarrow$(3)：这是闭集的定义：$F$ 闭当且仅当 $X\setminus F$ 开。  
(3)$\Rightarrow$(1)：若 $x\neq y$，则 $X\setminus\{y\}$ 是开集，它包含 $x$ 而不包含 $y$。  
(2)$\Leftrightarrow$(4)：若每个单点集闭，则有限个单点集的并闭（2.1 节有限并闭），而任意有限子集都形如 $\{x_1,\dots,x_n\}$；反过来，单点集本身就是有限子集。$\square$

**命题 2.6.3（$T_2\Rightarrow T_1\Rightarrow T_0$）**  
若 $X$ 是 $T_2$ 空间，则 $X$ 是 $T_1$ 空间；若 $X$ 是 $T_1$ 空间，则 $X$ 是 $T_0$ 空间。

**证明**  
$T_2\Rightarrow T_1$：设 $x\neq y$。由 $T_2$ 取不交开集 $U,V$ 使 $x\in U$、$y\in V$。因为 $U\cap V=\emptyset$ 且 $y\in V$，所以 $y\notin U$；故 $U$ 是 $T_1$ 要求的开集。  
$T_1\Rightarrow T_0$：设 $x\neq y$。由 $T_1$ 取开集 $U$ 使 $x\in U$、$y\notin U$，这正是 $T_0$ 定义中“$U$ 恰好包含 $x,y$ 中一个”的第一种情形。$\square$

## Hausdorff 空间里极限唯一

**定理 2.6.4（Hausdorff 空间中极限唯一）**  
设 $X$ 是 $T_2$ 空间。则：

1. 若 $X$ 中序列 $(x_n)$ 满足 $x_n\to x$ 且 $x_n\to y$，则 $x=y$；
2. 更一般地，若 $X$ 中网 $(x_d)_{d\in D}$ 满足 $x_d\to x$ 且 $x_d\to y$，则 $x=y$；
3. 若 $X$ 上滤子 $\mathcal F$ 满足 $\mathcal F\to x$ 且 $\mathcal F\to y$，则 $x=y$。

**证明**  
(1) 反设 $x\neq y$。由 $T_2$，存在开集 $U,V$ 使 $x\in U$、$y\in V$、$U\cap V=\emptyset$。由 $x_n\to x$，存在 $N_1$ 使 $n\ge N_1$ 时 $x_n\in U$；由 $x_n\to y$，存在 $N_2$ 使 $n\ge N_2$ 时 $x_n\in V$。取 $n=\max(N_1,N_2)$，则 $x_n\in U\cap V=\emptyset$，矛盾。所以 $x=y$。

(2) 反设 $x\neq y$，仍取不交开集 $U\ni x$、$V\ni y$。由 $x_d\to x$，存在 $d_1$ 使 $d\ge d_1$ 时 $x_d\in U$；由 $x_d\to y$，存在 $d_2$ 使 $d\ge d_2$ 时 $x_d\in V$。由有向集的定义，存在 $d_3\in D$ 使 $d_3\ge d_1$ 且 $d_3\ge d_2$。于是 $x_{d_3}\in U\cap V=\emptyset$，矛盾。故 $x=y$。

(3) 反设 $x\neq y$，取不交开集 $U\ni x$、$V\ni y$。因为 $U,V$ 分别是 $x,y$ 的邻域，由 $\mathcal F\to x$ 和 $\mathcal F\to y$ 得 $U\in\mathcal F$、$V\in\mathcal F$。滤子对交封闭，所以 $U\cap V=\emptyset\in\mathcal F$，与滤子公理 $\emptyset\notin\mathcal F$ 矛盾。故 $x=y$。$\square$

> [!IMPORTANT] 这一证明用了排中律
> 上面三段最后都从“$x\neq y$ 导致矛盾”推出“$x=y$”。在经典逻辑里这是同一件事；在构造性逻辑里，$\neg(x\neq y)$ 只是 $\neg\neg(x=y)$，不能直接化成 $x=y$。所以**“Hausdorff 空间极限唯一”的结论在 CIC 中需要额外假设**：只需假设 carrier 上的相等稳定（$\neg\neg(x=y)\to x=y$）即可；常用的更强充分假设包括相等可判定（$x=y$ 或 $x\neq y$）、把“不同”当作正向且紧致的 apartness 关系（$\neg(x\#y)\to x=y$），或者直接假设排中律。这一步不用选择公理；对固定的 $x,y$ 取一对分离开集只用一次存在实例化。记入附录 B 账本。

## 正则与 $T_3$：点与闭集怎么分开

$T_0,T_1,T_2$ 只谈点和点。再往上，我们要让“一个点”与“一个不包含它的闭集”分开。

**定义 2.6.5（正则空间）**  
称拓扑空间 $X$ 是 $\textcolor{blue}{\text{正则的}}$，如果对任意闭集 $F\subseteq X$ 和任意 $x\in X\setminus F$，存在不交开集 $U,V$ 使 $x\in U$、$F\subseteq V$。

**命题 2.6.6（正则性的等价刻画）**  
拓扑空间 $X$ 正则，当且仅当：对任意 $x\in X$ 和任意 $x$ 的邻域 $W$，存在 $x$ 的开邻域 $U$，使 $\overline U\subseteq W$。

**证明**  
($\Rightarrow$) 设 $x$ 的邻域 $W$ 给定。取开集 $O$ 使 $x\in O\subseteq W$，令 $F=X\setminus O$，则 $F$ 闭且 $x\notin F$。由正则性，存在不交开集 $U,V$ 使 $x\in U$、$F\subseteq V$。因为 $U\cap V=\emptyset$，所以 $U\subseteq X\setminus V$；而 $X\setminus V$ 是包含 $U$ 的闭集，按闭包的最小性，$\overline U\subseteq X\setminus V$。又 $F=X\setminus O\subseteq V$ 给出 $X\setminus V\subseteq O\subseteq W$，故 $\overline U\subseteq W$。  
($\Leftarrow$) 设 $F$ 闭、$x\notin F$。则 $W=X\setminus F$ 是 $x$ 的开邻域。按假设存在 $x$ 的开邻域 $U$ 使 $\overline U\subseteq W$。令 $O=U$、$V=X\setminus\overline U$。$O$ 开且含 $x$；$\overline U$ 闭，所以 $V$ 开；$\overline U\subseteq X\setminus F$ 说明 $F\subseteq X\setminus\overline U=V$；并且 $U\subseteq\overline U$ 说明 $O\cap V=\emptyset$。所以 $X$ 正则。$\square$

**定义 2.6.7（$T_3$ 空间）**  
若拓扑空间 $X$ 既是正则的又是 $T_1$ 的，就称 $X$ 是 $\textcolor{blue}{T_3}$ 空间。

> [!WARNING] 约定提醒：正则不等于 $T_3$
> 有的书把“正则”直接叫 $T_3$，不要求 $T_1$；本书统一约定 $\textcolor{red}{T_3=\text{正则}+T_1}$。不加 $T_1$ 时，正则性推不出 Hausdorff：例如至少两点的平凡拓扑是正则的（唯一的闭集 $\emptyset,X$ 中，不含 $x$ 的闭集只有 $\emptyset$，条件空洞成立），却不是 $T_1$，也不是 $T_0$。所以读别的书时先看它的约定。

**命题 2.6.8（$T_3\Rightarrow T_2$）**  
若 $X$ 是 $T_3$ 空间，则 $X$ 是 Hausdorff 空间。

**证明**  
设 $x\neq y$。由 $T_1$，单点集 $\{y\}$ 闭（命题 2.6.2），且 $x\notin\{y\}$。由正则性，存在不交开集 $U,V$ 使 $x\in U$、$\{y\}\subseteq V$，也就是 $y\in V$。这正是 $T_2$ 的要求。$\square$

## 正规与 $T_4$：闭集与闭集怎么分开

**定义 2.6.9（正规空间）**  
称拓扑空间 $X$ 是 $\textcolor{blue}{\text{正规的}}$，如果对任意两个不相交的闭集 $A,B\subseteq X$，存在不交开集 $U,V$ 使 $A\subseteq U$、$B\subseteq V$。

**命题 2.6.10（正规性的等价刻画）**  
拓扑空间 $X$ 正规，当且仅当：对任意闭集 $A$ 和任意包含 $A$ 的开集 $W$，存在开集 $U$ 使 $A\subseteq U$ 且 $\overline U\subseteq W$。

**证明**  
($\Rightarrow$) 令 $B=X\setminus W$，则 $B$ 闭且与 $A$ 不交。正规性给出不交开集 $U\supseteq A$、$V\supseteq B$。于是 $U\subseteq X\setminus V$，而 $X\setminus V$ 闭，所以 $\overline U\subseteq X\setminus V\subseteq X\setminus B=W$。  
($\Leftarrow$) 设 $A,B$ 是不交闭集。令 $W=X\setminus B$，它是包含 $A$ 的开集。取开集 $U$ 使 $A\subseteq U$、$\overline U\subseteq W$，并令 $V=X\setminus\overline U$。则 $V$ 开，$B\subseteq X\setminus W\subseteq X\setminus\overline U=V$，并且 $U\subseteq\overline U$ 给出 $U\cap V=\emptyset$。所以 $X$ 正规。$\square$

**定义 2.6.11（$T_4$ 空间）**  
若拓扑空间 $X$ 既是正规的又是 $T_1$ 的，就称 $X$ 是 $\textcolor{blue}{T_4}$ 空间。

> [!WARNING] 约定提醒：正规不等于 $T_4$
> 本书统一约定 $\textcolor{red}{T_4=\text{正规}+T_1}$。不加 $T_1$ 时，正规性同样推不出 Hausdorff；例如至少两点的平凡拓扑是正规的（任何两个不交闭集中必有一个是 $\emptyset$，用 $\emptyset$ 与 $X$ 即可分开），却不是 $T_3$、$T_4$。

**命题 2.6.12（$T_4\Rightarrow T_3$）**  
若 $X$ 是 $T_4$ 空间，则 $X$ 是 $T_3$ 空间。

**证明**  
已知 $X$ 正规且 $T_1$。设 $F$ 是闭集，$x\notin F$。由 $T_1$，单点集 $\{x\}$ 是闭集（命题 2.6.2），且 $\{x\}\cap F=\emptyset$。由正规性，存在不交开集 $U,V$ 使 $\{x\}\subseteq U$、$F\subseteq V$，即 $x\in U$、$F\subseteq V$。所以 $X$ 正则；再加上 $T_1$，得 $X$ 是 $T_3$。$\square$

把前面的命题串起来，得到本节的包含关系：

```mermaid
flowchart LR
    T4["T4：正规 + T1"] --> T3["T3：正则 + T1"]
    T3 --> T2["T2：Hausdorff"]
    T2 --> T1["T1：单点集闭"]
    T1 --> T0["T0：能区分不同两点"]
```

## 反例：四条箭头都不能倒过来

下面四个反例分别说明：$T_0\not\Rightarrow T_1$、$T_1\not\Rightarrow T_2$、$T_2\not\Rightarrow T_3$、$T_3\not\Rightarrow T_4$。

### $T_0$ 但非 $T_1$：Sierpiński 空间

取 $X=\{0,1\}$，规定 $\tau=\{\emptyset,\{0\},\{0,1\}\}$。直接检查：空集与全集在其中；非空开集只有 $\{0\}$ 与 $X$，$\{0\}\cap X=\{0\}$、$\{0\}\cup X=X$ 仍在 $\tau$ 中，所以它是拓扑。$T_0$：开集 $\{0\}$ 包含 $0$ 而不包含 $1$，能区分两点。非 $T_1$：包含 $1$ 的开集只有 $X$，它也包含 $0$，所以不存在包含 $1$ 而不包含 $0$ 的开集。

### $T_1$ 但非 $T_2$：$\mathbb R$ 的余有限拓扑

在 $\mathbb R$ 上令 $\tau_{\mathrm{cof}}=\{\emptyset\}\cup\{U\subseteq\mathbb R:\mathbb R\setminus U\text{ 有限}\}$。它是拓扑：$\emptyset$ 按定义在 $\tau_{\mathrm{cof}}$ 中，且 $\mathbb R\setminus\mathbb R=\emptyset$ 有限，故 $\mathbb R\in\tau_{\mathrm{cof}}$；任意并若为 $\emptyset$ 则已在 $\tau_{\mathrm{cof}}$ 中，否则取一个非空成员，其补集有限，而并的补集含于该有限集；有限交若为 $\emptyset$ 则已在 $\tau_{\mathrm{cof}}$ 中，否则两个成员都非空，其补集都是有限集，交的补集是这两个有限集之并。$T_1$：对任意 $x$，$\{x\}$ 有限，故 $\mathbb R\setminus\{x\}$ 是开集，所以单点集闭；由命题 2.6.2 得 $T_1$。非 $T_2$：若 $U,V$ 是非空开集，则 $\mathbb R\setminus U$、$\mathbb R\setminus V$ 有限，从而 $\mathbb R\setminus(U\cap V)=(\mathbb R\setminus U)\cup(\mathbb R\setminus V)$ 有限；但 $\mathbb R$ 无限，所以 $U\cap V\neq\emptyset$。任何两个非空开集都相交，当然找不到不交的非空开集来分离两个点。

### $T_2$ 但非 $T_3$：K-拓扑 $\mathbb R_K$

令 $K=\{1/n:n\ge1\}\subseteq\mathbb R$，规定 $\mathbb R_K$ 的基为 $\mathcal B=\{(a,b):a<b\}\cup\{(a,b)\setminus K:a<b\}$。$\mathcal B$ 满足基的两条判定：每个 $x$ 属于 $(x-1,x+1)$；对 $B_1,B_2\in\mathcal B$ 及 $x\in B_1\cap B_2$，若 $x\in K$ 则 $B_1,B_2$ 都只能是通常开区间，取 $(x-\delta,x+\delta)\subseteq B_1\cap B_2$；若 $x\notin K$，取 $(x-\delta,x+\delta)\subseteq B_1\cap B_2$，则 $(x-\delta,x+\delta)\setminus K$ 是含 $x$ 的基元素并含于 $B_1\cap B_2$。所以 $\mathbb R_K$ 是拓扑空间。

$\mathbb R$ 的每个通常开集都是 $\mathbb R_K$ 的开集，所以 $\tau_{\mathrm{std}}\subseteq\tau_K$；通常拓扑是 Hausdorff 的，加细后仍 Hausdorff：分离两点的通常开集在 $\mathbb R_K$ 中仍开。故 $\mathbb R_K$ 是 $T_2$。

下面证它不是正则的。首先 $K$ 是闭集，因为
$$
\mathbb R\setminus K=(-\infty,0)\cup\bigl((-1,1)\setminus K\bigr)\cup(1,\infty)
$$
是开集：$(-\infty,0)$ 与 $(1,\infty)$ 是通常开区间，因而是 $\mathbb R_K$ 的开集；$(-1,1)\setminus K$ 是基元素，也是开集（它把 $0$ 以及 $(0,1)$ 中不在 $K$ 里的点都包含进来）。而 $0\notin K$，因为 $K$ 的每个元素都是正整数的倒数，都大于 $0$。若 $\mathbb R_K$ 正则，应存在不交开集 $U\ni0$、$V\supseteq K$。取基元素 $B$ 使 $0\in B\subseteq U$。

- 若 $B=(a,b)$ 是通常开区间，则 $a<0<b$；取 $n$ 足够大使 $1/n\in(a,b)$，则 $1/n\in K\cap B\subseteq V\cap U$，矛盾。
- 若 $B=(a,b)\setminus K$，则 $a<0<b$。取 $n$ 使 $1/n<b$；虽然 $1/n$ 属于 $K$ 而不属于 $B$，但 $1/n\in(a,b)$ 且 $1/n\in K\subseteq V$。由 $V$ 开，取基元素 $C$ 使 $1/n\in C\subseteq V$。因为 $1/n\in K$，$C$ 不可能是 $(c,d)\setminus K$，只能是通常开区间 $(c,d)$，满足 $c<1/n<d$。在区间 $(\max\{a,c,\frac1{n+1}\},\frac1n)$ 中取一点 $y$（左边严格小于 $1/n$，因为 $a<0$、$c<1/n$、$1/(n+1)<1/n$，所以区间非空）。这个 $y$ 落在 $(1/(n+1),1/n)$ 内，而该区间不含 $K$ 中的点（若有 $1/m$，则 $n<m<n+1$，不可能有整数 $m$），所以 $y\notin K$；同时 $y\in(a,b)$，故 $y\in(a,b)\setminus K=B\subseteq U$；又 $y\in(c,d)=C\subseteq V$。于是 $y\in U\cap V$，矛盾。

因此不存在这样的 $U,V$，$\mathbb R_K$ 不是正则的；它虽 $T_2$，却不是 $T_3$。

### $T_3$ 但非 $T_4$：Sorgenfrey 平面 $\mathbb R_\ell^2$

Sorgenfrey 直线 $\mathbb R_\ell$ 的基是 $\{[a,b):a<b\}$（详见 2.7 节）。半开区间 $[a,b)$ 是闭集：其补集 $(-\infty,a)\cup[b,\infty)$ 是开集（$(-\infty,a)$ 是通常开区间；$[b,\infty)=\bigcup_{k\ge0}[b+k,b+k+1)$ 是基元素的并）。所以 $[a,b)$ 是既开又闭的（clopen）。Sorgenfrey 平面 $\mathbb R_\ell^2=\mathbb R_\ell\times\mathbb R_\ell$ 的基是矩形 $[a,b)\times[c,d)$。

**$\mathbb R_\ell^2$ 是 $T_3$**：首先 $\mathbb R_\ell$ 是 $T_1$，因为 $\mathbb R_\ell\setminus\{x\}=(-\infty,x)\cup(x,\infty)$ 是通常开集之并，故开。乘积 $\mathbb R_\ell^2$ 也是 $T_1$：对点 $(x,y)$，其补集等于 $((\mathbb R\setminus\{x\})\times\mathbb R)\cup(\mathbb R\times(\mathbb R\setminus\{y\}))$，其中每个因子都是开集，所以每个乘积是基本开矩形之并，整体是开集。验证正则性：任取点 $(x,y)$ 和它的基本邻域 $[a,b)\times[c,d)$，则 $[x,b)\times[y,d)\subseteq[a,b)\times[c,d)$ 是含 $(x,y)$ 的基元素；它是两个既开又闭集合的乘积，因此既开又闭，它的闭包就是它自己，含于 $[a,b)\times[c,d)$。对任意邻域，先取含于其中的基本邻域再重复此论证，由命题 2.6.6 得 $\mathbb R_\ell^2$ 正则。故 $\mathbb R_\ell^2$ 是 $T_3$。

**$\mathbb R_\ell^2$ 不是正规的**。下面给出一个用基数计数的证明。令反对角线 $L=\{(x,-x):x\in\mathbb R\}$。

先看 $L$ 的两个性质。

- $L$ 是闭集：若 $(a,b)\notin L$，即 $a+b>0$ 或 $a+b<0$。若 $a+b>0$，任取 $\varepsilon>0$，矩形 $[a,a+\varepsilon)\times[b,b+\varepsilon)$ 中的点 $(x,y)$ 满足 $x+y\ge a+b>0$，不落在 $L$ 上；若 $a+b<0$，取 $\varepsilon>0$ 使 $2\varepsilon<-(a+b)$，矩形中的点满足 $x+y\le a+b+2\varepsilon<0$。所以 $L$ 的补集是开集，$L$ 闭。
- $L$ 的每个子集都是 $\mathbb R_\ell^2$ 的闭集。先看 $L$ 的子空间拓扑是离散的：对任意 $(x,-x)\in L$，基元素 $[x,x+1)\times[-x,-x+1)$ 与 $L$ 的交只有 $(x,-x)$ 这一个点（若 $(t,-t)$ 在交中，则 $t\in[x,x+1)$ 且 $-t\in[-x,-x+1)$，后者即 $t\in(x-1,x]$，两者合起来只能是 $t=x$）。所以 $L$ 的每个子集在 $L$ 中闭；又 $L$ 自身在 $\mathbb R_\ell^2$ 中闭，于是每个子集也在 $\mathbb R_\ell^2$ 中闭（若 $L$ 闭且 $E\subseteq L$ 在 $L$ 中闭，则 $E=F\cap L$ 其中 $F$ 为全空间闭集，从而是两个闭集的交，闭）。

反设 $\mathbb R_\ell^2$ 正规。令 $D=\mathbb Q\times\mathbb Q$。$D$ 可数，并且在 $\mathbb R_\ell^2$ 中稠密：任取非空基本开矩形 $[a,b)\times[c,d)$（$a<b,c<d$），在 $(a,b)$ 中取有理数 $q_1$、在 $(c,d)$ 中取有理数 $q_2$，则 $(q_1,q_2)\in[a,b)\times[c,d)$。对每个非空真子集 $A\subsetneq L$（$A\neq\emptyset$、$A\neq L$），$A$ 与 $L\setminus A$ 都是不相交闭集；由正规性，可以选取不交开集 $U_A,V_A$ 使 $A\subseteq U_A$、$L\setminus A\subseteq V_A$。（这里对每个 $A$ 同时做一次选择，用到了选择公理 AC，记入附录 B 账本；在 ZFC 中进行。）定义映射 $\theta:\mathcal P(L)\to\mathcal P(D)$：
$$
\theta(\emptyset)=\emptyset,\qquad \theta(L)=D,\qquad \theta(A)=D\cap U_A\ (A\text{ 非空真子集}).
$$

我们证明 $\theta$ 是单射。

- 若 $A$ 是非空真子集，则 $\theta(A)\neq\emptyset$：$U_A$ 是包含 $A$ 中点的非空开集，而 $D$ 稠密，所以 $D$ 中有点落在 $U_A$ 里。同理 $V_A$ 非空开（含 $L\setminus A$ 中的点），故 $D\cap V_A\neq\emptyset$；而 $U_A\cap V_A=\emptyset$，所以 $D\setminus\theta(A)\supseteq D\cap V_A\neq\emptyset$，即 $\theta(A)\neq D$。因此 $\theta(A)$ 既不是 $\theta(\emptyset)$ 也不是 $\theta(L)$。
- 若 $A,B$ 是两个不同的非空真子集，不妨设存在 $x\in A\setminus B$。那么 $x\in L\setminus B\subseteq V_B$，同时 $x\in A\subseteq U_A$，所以 $x\in U_A\cap V_B$。这是非空开集，由 $D$ 稠密，存在 $d\in D\cap U_A\cap V_B$。于是 $d\in D\cap U_A=\theta(A)$；而 $d\in V_B$ 且 $U_B\cap V_B=\emptyset$，所以 $d\notin U_B$，即 $d\notin\theta(B)$。故 $\theta(A)\neq\theta(B)$。

所以 $\theta$ 是单射。另一方面，$D$ 是可数无限集，$\mathcal P(D)$ 与 $\mathcal P(\mathbb Z_{\ge1})$ 等势；而 $\mathcal P(\mathbb Z_{\ge1})$ 可以单射到 $L$：对 $S\subseteq\mathbb Z_{\ge1}$，令 $r_S=\sum_{i\in S}\frac{1}{10^i}\in\mathbb R$，并令 $\varphi(S)=(r_S,-r_S)\in L$。这个级数收敛（部分和不超过 $\sum_{i\ge1}10^{-i}$），且 $\varphi$ 是单射：若 $S\neq T$，取最小的 $n$ 属于对称差 $S\triangle T$（自然数集非空子集有最小元），不妨 $n\in S\setminus T$；则 $r_S-r_T$ 中 $10^{-n}$ 这一项是 $+10^{-n}$，而所有更高位 $i>n$ 的差的总绝对值不超过 $\sum_{i>n}10^{-i}=\frac{10^{-n}}9<10^{-n}$，所以 $r_S-r_T>0$，$r_S\neq r_T$。于是得到单射
$$
\mathcal P(L)\xrightarrow{\ \theta\ }\mathcal P(D)\longrightarrow\mathcal P(\mathbb Z_{\ge1})\longrightarrow L.
$$
但 Cantor 定理说明：对任意集合 $L$，不存在从 $\mathcal P(L)$ 到 $L$ 的单射（否则取逆像就得到 $L$ 到 $\mathcal P(L)$ 的满射，与 Cantor 对角线论证矛盾）。矛盾！所以 $\mathbb R_\ell^2$ 不是正规的，因而不是 $T_4$。

> [!NOTE] 这个反例还说明什么
> Sorgenfrey 直线 $\mathbb R_\ell$ 本身是正规的（2.7 节会验证），但两个正规空间的乘积 $\mathbb R_\ell^2$ 可以不正规。所以“正规”这个性质对乘积不遗传。Sorgenfrey 平面是 $T_3$ 但非 $T_4$，正好说明 $T_3\not\Rightarrow T_4$。

## 度量空间都是 $T_4$

**定理 2.6.13**  
每个度量空间 $(X,d)$ 都是 $T_4$ 空间。

**证明**  
先证 $T_1$：对 $x\neq y$，令 $r=d(x,y)>0$，则开球 $B(x,r)$ 包含 $x$ 而不包含 $y$（若 $y\in B(x,r)$ 则 $d(x,y)<r=d(x,y)$，矛盾）。这说明 $X\setminus\{y\}$ 的每个点都有一个含于 $X\setminus\{y\}$ 的开球，所以 $X\setminus\{y\}$ 是开集；单点集闭，故 $T_1$。

再证正规。设 $A,B$ 是不相交闭集。若 $A=\emptyset$，取 $U=\emptyset$、$V=X$；若 $B=\emptyset$，取 $U=X$、$V=\emptyset$。下设 $A,B$ 非空，对 $x\in X$ 记 $d(x,A)=\inf\{d(x,a):a\in A\}$；实数下确界存在这一步用了实数的完备性（确界原理），不用选择公理。定义
$$
U=\{x\in X:d(x,A)<d(x,B)\},\qquad V=\{x\in X:d(x,B)<d(x,A)\}.
$$
$U\cap V=\emptyset$：若 $x\in U\cap V$，则 $d(x,A)<d(x,B)$ 且 $d(x,B)<d(x,A)$，一个实数不可能同时严格小于另一个又严格大于它。

$A\subseteq U$：若 $x\in A$，则 $d(x,A)=0$（$0$ 是下界且被 $a=x$ 取到）。又 $x\notin B$ 且 $B$ 闭；若 $d(x,B)=0$，则对每个 $n\ge1$ 存在 $b\in B$ 使 $d(x,b)<1/n$，这说明每个开球 $B(x,1/n)$ 都与 $B$ 相交，于是 $x\in\overline B=B$，与 $x\notin B$ 矛盾。所以 $d(x,B)>0=d(x,A)$，即 $x\in U$。同理 $B\subseteq V$。

$U,V$ 开：设 $x\in U$，令 $r=\frac{d(x,B)-d(x,A)}{2}>0$。对任意 $y\in B(x,r)$，由三角不等式（对任意 $a\in A$，$d(y,a)\le d(y,x)+d(x,a)$，对 $a$ 取下确界）得 $d(y,A)\le d(y,x)+d(x,A)<r+d(x,A)=\frac{d(x,B)+d(x,A)}{2}$。另一方面，对任意 $b\in B$，$d(x,b)\le d(x,y)+d(y,b)$，对 $b$ 取下确界得 $d(x,B)\le d(x,y)+d(y,B)$，所以 $d(y,B)\ge d(x,B)-d(x,y)>d(x,B)-r=\frac{d(x,B)+d(x,A)}{2}>d(y,A)$。因此 $y\in U$，即 $B(x,r)\subseteq U$；所以 $U$ 是开集。同理 $V$ 是开集。故 $A,B$ 被不交开集 $U,V$ 分开，$X$ 正规，加上 $T_1$ 得 $X$ 是 $T_4$。$\square$

## 小结与逻辑账本

| 公理 | 定义要点 | 已知蕴含 | 不能倒推的反例 |
| --- | --- | --- | --- |
| $T_0$ | 不同两点可被某个开集辨别 | 最弱 | — |
| $T_1$ | 单点集闭；每点可从另一点单方面隔开 | $T_1\Rightarrow T_0$ | Sierpiński 空间是 $T_0$ 非 $T_1$ |
| $T_2$（Hausdorff） | 不同两点有不相交开邻域；极限唯一 | $T_2\Rightarrow T_1$ | $\mathbb R$ 的余有限拓扑是 $T_1$ 非 $T_2$ |
| $T_3$ | 正则 + $T_1$ | $T_3\Rightarrow T_2$ | $\mathbb R_K$ 是 $T_2$ 非 $T_3$ |
| $T_4$ | 正规 + $T_1$ | $T_4\Rightarrow T_3$ | Sorgenfrey 平面 $\mathbb R_\ell^2$ 是 $T_3$ 非 $T_4$ |

逻辑账本（记入附录 B）：$T_0,T_1,T_2,T_3,T_4$、正则、正规的定义，以及命题 2.6.2、2.6.3、2.6.8、2.6.12 的推导，只用 ZFC 的经典逻辑，不用选择公理；证明中按反证法推理的地方用排中律。定理 2.6.4 “Hausdorff 空间里极限唯一”从“$x\neq y$ 矛盾”推出“$x=y$”，用了排中律（相等类型的稳定性/可判定性），不用选择公理。定理 2.6.13 “度量空间是 $T_4$”用了实数下确界存在（实数完备性），不用选择公理。K-拓扑 $\mathbb R_K$ 非正则的论证只用阿基米德性质与排中律，不用选择公理。Sorgenfrey 平面非正规的证明中，对每个非空真子集 $A\subsetneq L$ 同时选取分离开集 $U_A,V_A$，用了选择公理 AC；Cantor 定理的对角线论证本身不用选择公理。

## 小试牛刀

1. 写出下列空间在 $T_0$–$T_4$ 中满足的最高等级，并说明理由：
   (1) Sierpiński 空间 $X=\{0,1\}$，开集为 $\emptyset,\{0\},\{0,1\}$；
   (2) 至少含两个点的平凡拓扑空间；
   (3) $\mathbb R$ 带余有限拓扑；
   (4) 至少含两个点的离散空间。
2. 不翻书，证明：对任意拓扑空间 $X$，以下等价：(a) $X$ 是 $T_1$；(b) 每个单点集是闭集；(c) 每个有限子集是闭集。
3. 设 $(X,d)$ 是度量空间，$A,B$ 是不相交闭集且都非空。定义 $U=\{x:d(x,A)<d(x,B)\}$，$V=\{x:d(x,B)<d(x,A)\}$。验证 $U,V$ 是分离 $A,B$ 的不交开集；并说明 $A=\emptyset$ 或 $B=\emptyset$ 时如何取 $U,V$。
4. 证明：一个正则空间如果还是 $T_0$ 的，那么它一定是 $T_1$ 的。因此按本节约定，$T_3$ 的定义中把“$T_1$”换成“$T_0$”也不改变 $T_3$ 这个类。
5. 判断对错并说明理由：
   (1) 在 $T_1$ 空间中，收敛序列的极限一定唯一；
   (2) 离散空间一定是 $T_4$；
   (3) 每个度量空间都是 $T_3$，也是 $T_4$；
   (4) 正规空间一定是正则空间。

> [!SUCCESS]- 答案与提示
> 1. (1) 最高只到 $T_0$。$\{0\}$ 包含 $0$ 不含 $1$，所以 $T_0$；但包含 $1$ 的开集只有 $X$，必含 $0$，所以不是 $T_1$，从而更不是 $T_2,T_3,T_4$。 (2) 连 $T_0$ 都不是：设 $x\neq y$，唯一的非空开集 $X$ 同时包含 $x,y$，没有开集恰好包含其中一个，所以 $T_0$–$T_4$ 全不满足（它正则、正规，但不 $T_1$）。 (3) 最高只到 $T_1$。单点集闭（补集余有限，开），所以 $T_1$；但任意两个非空开集的补集有限，其并有限，不可能覆盖无限的 $\mathbb R$，所以两个非空开集必相交，不是 $T_2$，从而也不是 $T_3,T_4$。 (4) $T_4$。离散空间中所有子集既开又闭，所以单点集闭（$T_1$），任意两个不交闭集 $A,B$ 直接取 $U=A,V=B$（它们都是开集）即可分离，故正规。
> 2. (a)$\Rightarrow$(b)：固定 $y$，令 $V=\bigcup\{U\subseteq X:U\text{ 开且 }y\notin U\}$。则 $V$ 是开集且 $V\subseteq X\setminus\{y\}$；反过来每个 $x\neq y$ 由 $T_1$ 落在某个含 $x$ 不含 $y$ 的开集中，故 $x\in V$，于是 $X\setminus\{y\}=V$ 是开集，所以 $\{y\}$ 闭（$X=\{y\}$ 时 $V=\emptyset$，也开）。(b)$\Rightarrow$(c)：有限个单点集的并闭，而任意有限子集都是这样的并。(c)$\Rightarrow$(a)：若 $x\neq y$，则 $\{y\}$ 是有限子集，从而闭，所以 $X\setminus\{y\}$ 是开集，含 $x$ 不含 $y$。
> 3. $U\cap V=\emptyset$：若 $x\in U\cap V$，则 $d(x,A)<d(x,B)$ 且 $d(x,B)<d(x,A)$，矛盾。$A\subseteq U$：若 $x\in A$，则 $d(x,A)=0$；又 $x\notin B$、$B$ 闭，若 $d(x,B)=0$ 则每个球 $B(x,1/n)$ 都与 $B$ 相交，推出 $x\in\overline B=B$，矛盾，故 $d(x,B)>0$，$x\in U$。同理 $B\subseteq V$。$U$ 开：对 $x\in U$，令 $r=(d(x,B)-d(x,A))/2>0$。对 $y\in B(x,r)$，由三角不等式 $d(y,A)\le d(y,x)+d(x,A)<r+d(x,A)$，且 $d(y,B)\ge d(x,B)-d(x,y)>d(x,B)-r$，而 $r+d(x,A)=d(x,B)-r$，所以 $d(y,A)<d(y,B)$，即 $y\in U$；因此 $B(x,r)\subseteq U$。同理 $V$ 开。$A=\emptyset$ 时取 $U=\emptyset,V=X$；$B=\emptyset$ 时取 $U=X,V=\emptyset$。
> 4. 设 $X$ 正则且 $T_0$，取 $x\neq y$。由 $T_0$，存在开集 $U$ 恰好包含 $x,y$ 中一个；把含在 $U$ 里的那个点记作 $z$，另一个记作 $w$，则 $z\in U$、$w\notin U$ 且 $\{z,w\}=\{x,y\}$。令 $F=X\setminus U$，则 $F$ 闭，$w\in F$，$z\notin F$。由正则性，存在不交开集 $A,B$ 使 $z\in A$、$F\subseteq B$。于是 $w\in F\subseteq B$ 且 $A\cap B=\emptyset$，所以 $w\notin A$；同理 $z\in A$ 给出 $z\notin B$。因此 $A$ 是包含 $z$ 不含 $w$ 的开集，$B$ 是包含 $w$ 不含 $z$ 的开集。由于 $\{z,w\}=\{x,y\}$，$x,y$ 两个方向都能被开集单方面隔开，$X$ 是 $T_1$。因此“正则 + $T_0$”与“正则 + $T_1$”等价。
> 5. (1) 错。$T_1$ 只保证单点集闭，不保证两点的开邻域不交。反例：$\mathbb R$ 的余有限拓扑是 $T_1$，序列 $x_n=n$ 收敛到每个实数 $x$：对任意 $x$ 的余有限邻域 $U$，补集有限，只有有限多个 $n$ 落在补集中，所以从某项起 $n\in U$。（在 Hausdorff 空间中极限才一定唯一。） (2) 对。离散空间每个子集既开又闭，单点集闭，故 $T_1$；任意两个不交闭集 $A,B$ 本身就是开集，取 $U=A,V=B$ 即分离，故正规，所以是 $T_4$。 (3) 对。由定理 2.6.13，度量空间是 $T_4$；由 $T_4\Rightarrow T_3$（命题 2.6.12），它也是 $T_3$。 (4) 错。Sierpiński 空间 $\{0,1\}$（开集 $\emptyset,\{0\},\{0,1\}$）是正规的：它的闭集只有 $\emptyset,\{1\},X$，两个非空闭集 $\{1\},X$ 相交，所以不相交的闭集对中总有一个是 $\emptyset$，用 $\emptyset$ 和 $X$ 即可分开。但它不是正则的：$F=\{1\}$ 是闭集，$0\notin F$，而包含 $0$ 的开集 $\{0\}$ 或 $X$ 与包含 $1$ 的唯一开集 $X$ 总是相交，无法找到不交开集。所以“正规”单独（不加 $T_1$）不推出正则。
