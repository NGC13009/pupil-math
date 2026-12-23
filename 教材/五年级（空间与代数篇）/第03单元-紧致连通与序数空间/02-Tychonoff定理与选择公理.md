# 3.2 Tychonoff 定理与选择公理；有限乘积的构造性证明

小朋友，前面知道了“紧致”是什么。现在把两个紧致空间并排放在一起，做成乘积空间 $X\times Y$，它还紧致吗？两个可以，三个可以，有限多个都可以。可如果把**任意无穷多个**紧致空间装进一个大乘积 $\prod_{i\in I}X_i$，还想让它紧致，事情就突然变得不平凡了：这就是 Tychonoff 定理。它是对的，但它的证明要用到选择公理；而且在 ZF 里，一般的 Tychonoff 定理和选择公理是等价的。

这一节分两段走：先老老实实证明有限乘积紧致，不碰选择公理；再陈述并证明一般 Tychonoff 定理，把选择公理的账一笔笔记清。

## 有限乘积：管状引理与直接证明

先约定乘积拓扑：$X\times Y$ 以所有 $U\times V$（$U\subseteq X,V\subseteq Y$ 开）为基；一般乘积 $\prod_{i\in I}X_i$ 以有限个坐标预像 $\pi_{i_1}^{-1}(U_1)\cap\cdots\cap\pi_{i_k}^{-1}(U_k)$ 为基。

**引理 3.2.1（管状引理，tube lemma）**  
设 $X,Y$ 是拓扑空间，$Y$ 紧致。若 $W\subseteq X\times Y$ 是开集，且对某个 $x_0\in X$ 有
$$
\{x_0\}\times Y\subseteq W,
$$
则存在 $x_0$ 在 $X$ 中的开邻域 $U$，使
$$
U\times Y\subseteq W.
$$

**证明**  
对每个 $y\in Y$，点 $(x_0,y)$ 属于开集 $W$。由乘积拓扑基的定义，存在 $X$ 中的开集 $A$ 和 $Y$ 中的开集 $V$，使
$$
x_0\in A,\qquad y\in V,\qquad A\times V\subseteq W.
$$
为了不做逐点选择，定义
$$
\mathcal V=\{V\subseteq Y:\ V\text{ 开，且存在 }X\text{ 的开集 }A\ni x_0\text{ 使 }A\times V\subseteq W\}.
$$
每个 $y\in Y$ 都属于某个这样的 $V$，所以 $\mathcal V$ 是紧致空间 $Y$ 的开覆盖。取有限子覆盖 $V_1,\dots,V_n\in\mathcal V$。按定义，对每个 $i=1,\dots,n$ 选取一个开集 $A_i\ni x_0$，使 $A_i\times V_i\subseteq W$（只做有限次选择）。令
$$
U=A_1\cap\cdots\cap A_n.
$$
则 $U$ 是 $x_0$ 的开邻域。任取 $(x,y)\in U\times Y$，因为 $y\in V_1\cup\cdots\cup V_n$，存在 $i$ 使 $y\in V_i$；又 $x\in U\subseteq A_i$，所以 $(x,y)\in A_i\times V_i\subseteq W$。因此 $U\times Y\subseteq W$。$\square$

**定理 3.2.2（两个紧致空间的乘积紧致）**  
若 $X,Y$ 紧致，则 $X\times Y$ 紧致。

**证明**  
若 $X$ 或 $Y$ 为空，乘积为空，结论成立。以下设二者非空。设 $\mathcal W$ 是 $X\times Y$ 的开覆盖。

先固定 $x\in X$。切片 $\{x\}\times Y$ 与 $Y$ 同胚，因而紧致；把 $\mathcal W$ 中的每个开集与 $\{x\}\times Y$ 相交，得到切片的一个开覆盖，于是存在有限个 $W_{x,1},\dots,W_{x,m_x}\in\mathcal W$，使
$$
\{x\}\times Y\subseteq W_{x,1}\cup\cdots\cup W_{x,m_x}.
$$
记右边的并集为 $W_x$，它是包含 $\{x\}\times Y$ 的开集。由管状引理，存在 $x$ 的开邻域 $U_x$，使 $U_x\times Y\subseteq W_x$。

为了避免对每个 $x$ 同时选一次 $U_x$，把所有“能用有限个 $\mathcal W$ 的成员罩住整条 $Y$”的开集收集起来：
$$
\mathcal U=\Bigl\{U\subseteq X:\ U\text{ 开，且存在有限个 }W_1,\dots,W_m\in\mathcal W\text{ 使 }U\times Y\subseteq W_1\cup\cdots\cup W_m\Bigr\}.
$$
上面的 $U_x$ 都属于 $\mathcal U$，所以 $\mathcal U$ 是紧致空间 $X$ 的开覆盖。取有限子覆盖 $U_1,\dots,U_k\in\mathcal U$。每个 $U_j$ 对应有限个 $W_{j,1},\dots,W_{j,m_j}\in\mathcal W$（一共只选有限次）；这些有限多个 $W$ 合在一起覆盖
$$
(U_1\times Y)\cup\cdots\cup(U_k\times Y)=X\times Y.
$$
所以 $\mathcal W$ 有有限子覆盖，$X\times Y$ 紧致。$\square$

**定理 3.2.3（有限乘积紧致）**  
若 $X_1,\dots,X_n$ 紧致（$n\ge1$），则乘积 $X_1\times\cdots\times X_n$ 紧致。

**证明**  
对 $n$ 归纳。$n=1$ 是已知。设对 $n$ 成立，考虑 $n+1$ 个空间。映射
$$
\varphi:(X_1\times\cdots\times X_n)\times X_{n+1}\longrightarrow X_1\times\cdots\times X_{n+1},\qquad
((x_1,\dots,x_n),x_{n+1})\longmapsto(x_1,\dots,x_{n+1})
$$
是双射。$X_1\times\cdots\times X_{n+1}$ 的每个子基开集 $\pi_i^{-1}(U_i)$（$1\le i\le n+1$）在 $\varphi$ 下的原像，分别是左边乘积的第 $i$ 个坐标预像或第二个因子的坐标预像，都是子基开集；反过来也一样。所以 $\varphi$ 与 $\varphi^{-1}$ 都连续，$\varphi$ 是同胚。由归纳假设，$X_1\times\cdots\times X_n$ 紧致；再由定理 3.2.2，$(X_1\times\cdots\times X_n)\times X_{n+1}$ 紧致；再由定理 3.1.3，它在连续映射 $\varphi$ 下的像 $X_1\times\cdots\times X_{n+1}$ 紧致。$\square$

> [!IMPORTANT] 有限乘积的证明是构造性的
> 定理 3.2.2 与 3.2.3 的每一步都只是在操作显式的有限子覆盖：先由紧致性取出有限个 $V_i$，再取有限个 $A_i$，再取有限个子覆盖。没有使用超滤子、Zorn 引理或选择公理；若把“开覆盖”和“有限子覆盖”当作显式数据，这个证明在 CIC 中也可逐句形式化，不需要排中律。

## 一般 Tychonoff 定理

**定理 3.2.4（Tychonoff 定理）**  
设 $\{X_i\}_{i\in I}$ 是一族紧致拓扑空间（$I$ 为任意集合），则乘积空间
$$
X=\prod_{i\in I}X_i
$$
在乘积拓扑下紧致。

有限情形已经在定理 3.2.3 证过。下面看无穷情形。为了看清证明用到了什么，先引入滤子与超滤子。

**定义 3.2.5（滤子、超滤子）**  
设 $X$ 是非空集合。$\mathcal F\subseteq\mathcal P(X)$ 叫 $X$ 上的**滤子**（filter），如果：

1. $X\in\mathcal F$ 且 $\varnothing\notin\mathcal F$；
2. 若 $A\in\mathcal F$ 且 $A\subseteq B\subseteq X$，则 $B\in\mathcal F$；
3. 若 $A,B\in\mathcal F$，则 $A\cap B\in\mathcal F$。

滤子 $\mathcal F$ 叫**超滤子**（ultrafilter），如果它是按包含关系极大的真滤子：不存在真滤子 $\mathcal G$ 使 $\mathcal F\subsetneq\mathcal G$。

**引理 3.2.6（超滤子的二分性质）**  
设 $\mathcal U$ 是 $X$ 上的超滤子。则对每个 $A\subseteq X$，$A$ 与 $X\setminus A$ 中恰有一个属于 $\mathcal U$。

**证明**  
两者不能都属于 $\mathcal U$，否则由滤子对有限交封闭，$\varnothing=A\cap(X\setminus A)\in\mathcal U$，矛盾。下面证至少有一个属于 $\mathcal U$。

设 $A\notin\mathcal U$。若又有 $X\setminus A\notin\mathcal U$，考虑
$$
\mathcal G=\{B\subseteq X:\ \exists F\in\mathcal U,\ F\cap A\subseteq B\}.
$$
直接检查：$X\in\mathcal G$（取 $F=X$）；若 $\varnothing\in\mathcal G$，则存在 $F\in\mathcal U$ 使 $F\cap A=\varnothing$，即 $F\subseteq X\setminus A$，由滤子向上封闭得 $X\setminus A\in\mathcal U$，矛盾，所以 $\varnothing\notin\mathcal G$；向上封闭与有限交封闭也容易逐条验证。因此 $\mathcal G$ 是真滤子。又 $A\in\mathcal G$（取 $F=X$），而 $A\notin\mathcal U$，所以 $\mathcal U\subsetneq\mathcal G$，与 $\mathcal U$ 极大矛盾。因此 $X\setminus A\in\mathcal U$。$\square$

**引理 3.2.7（超滤子引理）**  
$X$ 上的每个滤子都包含在一个超滤子中。

**证明**  
设 $\mathcal F$ 是滤子。考虑偏序集
$$
\mathscr P=\{\mathcal G:\mathcal G\text{ 是 }X\text{ 上的滤子且 }\mathcal F\subseteq\mathcal G\},
$$
按包含关系排序。它非空，因为 $\mathcal F\in\mathscr P$。任取一条非空链 $\{\mathcal G_\alpha\}$，令 $\mathcal G=\bigcup_\alpha\mathcal G_\alpha$（空链的上界直接取 $\mathcal F$）。若 $A,B\in\mathcal G$，则存在 $\alpha,\beta$ 使 $A\in\mathcal G_\alpha,B\in\mathcal G_\beta$；因链线性有序，不妨 $\mathcal G_\alpha\subseteq\mathcal G_\beta$，于是 $A,B\in\mathcal G_\beta$，故 $A\cap B\in\mathcal G_\beta\subseteq\mathcal G$。其余滤子公理也直接成立；且 $\varnothing$ 不在任何 $\mathcal G_\alpha$ 中，所以 $\varnothing\notin\mathcal G$。故 $\mathcal G$ 是 $\mathscr P$ 的上界。由 Zorn 引理，$\mathscr P$ 有极大元 $\mathcal U$。若 $\mathcal U$ 不是超滤子，就有真滤子 $\mathcal V\supsetneq\mathcal U$，则 $\mathcal V\in\mathscr P$，与极大性矛盾。因此 $\mathcal U$ 是超滤子。$\square$

> [!IMPORTANT] 账本第一笔：Zorn 与选择公理
> 引理 3.2.7 用了 Zorn 引理。Zorn 引理与选择公理 AC 在 ZF 中等价。超滤子引理本身严格弱于 AC，但不能仅用 ZF 证明；引理 3.2.6 中“$A$ 与 $X\setminus A$ 恰有一个属于 $\mathcal U$”的二分论证则另外用了排中律（在构造性逻辑中不成立）。

滤子怎样和紧致性联系？靠“收敛”。

**定义 3.2.8（滤子收敛）**  
称滤子 $\mathcal F$ 收敛到 $x\in X$，记 $\mathcal F\to x$，如果 $x$ 的每个邻域都属于 $\mathcal F$。

**引理 3.2.9（紧致 $\Leftrightarrow$ 每个超滤子收敛）**  
拓扑空间 $X$ 紧致，当且仅当 $X$ 上的每个超滤子都收敛到至少一个点。

**证明**  
先设 $X$ 紧致。若存在超滤子 $\mathcal U$ 不收敛到任何点，那么对每个 $x\in X$，都存在 $x$ 的开邻域 $N_x$ 使 $N_x\notin\mathcal U$。考虑所有不属于 $\mathcal U$ 的开集：
$$
\mathcal N=\{O\subseteq X:\ O\text{ 开且 }O\notin\mathcal U\}.
$$
它覆盖 $X$。由紧致性，可取有限个 $O_1,\dots,O_m\in\mathcal N$ 覆盖 $X$。对每个 $i$，由二分性质与 $O_i\notin\mathcal U$ 得 $X\setminus O_i\in\mathcal U$。于是
$$
\varnothing=X\setminus X=X\setminus(O_1\cup\cdots\cup O_m)=(X\setminus O_1)\cap\cdots\cap(X\setminus O_m)\in\mathcal U,
$$
矛盾。故 $\mathcal U$ 收敛到某点。

反过来，设 $X$ 上每个超滤子都收敛，但 $X$ 不紧致。那么存在开覆盖 $\{U_i\}_{i\in I}$ 没有有限子覆盖。令 $F_i=X\setminus U_i$，则任意有限个 $F_i$ 的交非空，即 $\{F_i\}$ 具有有限交性质。考虑由它们生成的滤子
$$
\mathcal F_0=\Bigl\{B\subseteq X:\ \exists\text{ 有限 }I_0\subseteq I,\ \bigcap_{i\in I_0}F_i\subseteq B\Bigr\}
$$
（空交约定为 $X$；这个定义也避免了“每个有限子族选一个点”）。因为有限交都非空，$\varnothing\notin\mathcal F_0$，直接验证可知 $\mathcal F_0$ 是滤子。由超滤子引理，存在超滤子 $\mathcal U\supseteq\mathcal F_0$。按假设，$\mathcal U$ 收敛到某点 $x$。因为 $\{U_i\}$ 覆盖 $X$，存在 $j$ 使 $x\in U_j$。$U_j$ 是 $x$ 的邻域，所以 $U_j\in\mathcal U$；另一方面 $F_j=X\setminus U_j\subseteq F_j$ 属于 $\mathcal F_0\subseteq\mathcal U$。于是 $\varnothing=U_j\cap F_j\in\mathcal U$，矛盾。所以 $X$ 紧致。$\square$

现在可以证明 Tychonoff 定理了。

**定理 3.2.4 的证明**  
若某个 $X_i=\varnothing$，则乘积 $X=\varnothing$ 紧致；以下设所有 $X_i\ne\varnothing$。取乘积空间 $X=\prod_{i\in I}X_i$ 上的任意超滤子 $\mathcal U$。对每个 $i$，把 $\mathcal U$ 推到第 $i$ 个坐标上：
$$
(\pi_i)_*(\mathcal U):=\{A\subseteq X_i:\ \pi_i^{-1}(A)\in\mathcal U\}.
$$
直接验证可知 $(\pi_i)_*(\mathcal U)$ 是 $X_i$ 上的超滤子。因为 $X_i$ 紧致，由引理 3.2.9，它收敛到某个点 $x_i\in X_i$。对每个 $i$ 同时取定这样一个 $x_i$，得到点
$$
x=(x_i)_{i\in I}\in\prod_{i\in I}X_i.
$$
这一步“对每个 $i$ 选一个 $x_i$”正是一般情形下的选择公理（若各 $X_i$ 是紧致 Hausdorff 空间，极限点唯一，则可按唯一性定义，不需要在这里逐坐标选；但引理 3.2.7 中的超滤子引理已经是一项独立的非 ZF 原则）。

下面证 $\pi_i$ 把 $\mathcal U$ 收敛到的这个 $x$ 是整个乘积空间中的极限。取 $x$ 的任一基本开邻域
$$
O=\pi_{i_1}^{-1}(V_1)\cap\cdots\cap\pi_{i_k}^{-1}(V_k),
$$
其中 $i_1,\dots,i_k\in I$，每个 $V_j\subseteq X_{i_j}$ 是开集且包含 $x_{i_j}$。因为 $(\pi_{i_j})_*(\mathcal U)$ 收敛到 $x_{i_j}$，有 $V_j\in(\pi_{i_j})_*(\mathcal U)$，即 $\pi_{i_j}^{-1}(V_j)\in\mathcal U$。由滤子对有限交封闭，
$$
O=\bigcap_{j=1}^k\pi_{i_j}^{-1}(V_j)\in\mathcal U.
$$
若 $W$ 是 $x$ 的任意邻域，则包含某个这样的基本开邻域 $O$，由向上封闭得 $W\in\mathcal U$。所以 $\mathcal U\to x$。由引理 3.2.9，$X$ 紧致。$\square$

> [!WARNING] 选择公理用在哪里
> 在上面的证明里，有两处关键的使用。第一处是引理 3.2.7：用 Zorn 引理把所有滤子扩张成超滤子。第二处是对每个 $i$ 选一个 $(\pi_i)_*(\mathcal U)$ 的极限点 $x_i$。如果 $X_i$ 不是 Hausdorff，极限点可能不止一个，这个“同时选一族极限点”的动作不能省。

## Tychonoff 定理与选择公理的关系

反过来，一般的 Tychonoff 定理能推出选择公理。我们把它证出来。

**定理 3.2.10（一般 Tychonoff 定理 $\Rightarrow$ AC）**  
假设“任意一族紧致空间的乘积紧致”成立，则选择公理成立。

**证明**  
设 $\{A_i\}_{i\in I}$ 是一族非空集合，要构造选择函数 $i\mapsto a_i\in A_i$。

为避免“为每个 $i$ 挑一个新点”，统一定义
$$
\infty_i:=(i,1),\qquad \widetilde A_i:=A_i\times\{0\},\qquad X_i:=\widetilde A_i\cup\{\infty_i\}.
$$
则 $\infty_i\notin\widetilde A_i$，且 $\widetilde A_i$ 与 $A_i$ 一一对应（$a\mapsto(a,0)$）。给 $X_i$ 装上拓扑
$$
\tau_i=\{\varnothing,\ \{\infty_i\},\ X_i\}.
$$
$X_i$ 紧致：任取 $X_i$ 的开覆盖，为了覆盖非空的 $\widetilde A_i$ 中任意一点，覆盖中必须出现唯一包含该点的开集 $X_i$，于是 $\{X_i\}$ 本身就是有限子覆盖。注意 $\widetilde A_i=X_i\setminus\{\infty_i\}$ 是闭集。

由假设，乘积 $X=\prod_{i\in I}X_i$ 紧致。对每个 $i$，令
$$
C_i=\pi_i^{-1}(\widetilde A_i),
$$
它在 $X$ 中是闭集。下面看闭集族 $\{C_i\}_{i\in I}$。任取有限个下标 $i_1,\dots,i_n$：在每个 $A_{i_k}$ 中取一个元素 $a_{i_k}$（有限次选择），在 $X$ 中令第 $i_k$ 个坐标为 $(a_{i_k},0)$，其它坐标取 $\infty_j$，就得到 $X$ 中一点落在 $C_{i_1}\cap\cdots\cap C_{i_n}$ 中，所以 $\{C_i\}$ 具有有限交性质。由 $X$ 紧致和定理 3.1.7，
$$
\bigcap_{i\in I}C_i\ne\varnothing.
$$
取 $x=(x_i)_{i\in I}\in\bigcap_{i\in I}C_i$，则对每个 $i$ 都有 $x_i\in\widetilde A_i=A_i\times\{0\}$，所以可唯一写成 $x_i=(a_i,0)$，其中 $a_i\in A_i$。由替换公理，$i\mapsto a_i$ 是一个函数，且 $a_i\in A_i$ 对每个 $i$ 成立。于是 $i\mapsto a_i$ 就是所求的选择函数。$\square$

综合定理 3.2.4 与 3.2.10，在经典逻辑下：

> $\textcolor{green}{\text{一般 Tychonoff 定理（任意紧致空间的乘积紧致）}\iff\text{选择公理 AC}}$。

不过还要分清一个常见细节：如果只对**紧致 Hausdorff 空间**陈述 Tychonoff 定理，那么它不等价于全 AC，而等价于超滤子引理（也等价于布尔素理想定理），严格弱于 AC；但如果去掉 Hausdorff 条件，允许上面证明中那种三开集紧空间，就足以推出全 AC。有限乘积则完全不需要这些。

| 命题 | 需要的逻辑/选择原则 | 说明 |
| --- | --- | --- |
| 有限乘积紧致（定理 3.2.2、3.2.3） | 无，构造性可证 | 只用有限次选取和管状引理 |
| 每个滤子可扩成超滤子（引理 3.2.7） | Zorn 引理（由 AC 推出）+ LEM | 标准证明用 Zorn；本引理本身严格弱于 AC，但 ZF 不能证 |
| 紧致 Hausdorff 空间的任意乘积紧致 | 超滤子引理 + 唯一极限 | 严格弱于 AC，不能由 ZF 单独推出 |
| 一般紧致空间的任意乘积紧致 | AC + LEM | 与 AC 等价（定理 3.2.10） |
| 紧致 $\Leftrightarrow$ 超滤子收敛（引理 3.2.9） | LEM + 超滤子引理中的非 ZF 部分 | 记入附录 B |

## 动手试试

1. 判断对错并说明理由：  
   (a) 任意两个紧致空间的乘积紧致，这个结论在 ZF 中可证；  
   (b) 每一个滤子都收敛到某点；  
   (c) 在紧致空间上，每个超滤子都收敛；  
   (d) 只对紧致 Hausdorff 空间陈述的 Tychonoff 定理与全 AC 等价。
2. 设 $X$ 是无限集，$\mathcal F$ 是 $X$ 上的余有限滤子，即
   $$
   \mathcal F=\{A\subseteq X:\ X\setminus A\text{ 有限}\}.
   $$
   验证 $\mathcal F$ 是滤子，并说明在通常拓扑的 $[0,1]$ 上，余有限滤子不收敛到任何点。
3. 在 $\mathbb R$ 上取余可数拓扑：开集为 $\varnothing$ 以及补集至多可数的子集。对每个 $n\ge1$，令
   $$
   K_n=\{n,n+1,n+2,\dots\},\qquad U_n=\mathbb R\setminus K_n.
   $$
   证明 $\{U_n\}_{n\ge1}$ 是 $\mathbb R$ 的开覆盖，但没有有限子覆盖，所以这个空间不紧致。
4. 在平凡拓扑空间（也叫密着拓扑）$X=\{a,b\}$（开集只有 $\varnothing,X$）上，写出所有超滤子，并说明同一个超滤子可以同时收敛到 $a$ 和 $b$。这解释了一般的乘积证明中为什么需要选择极限点。

> [!SUCCESS]- 答案与提示
> 1. (a) 对：定理 3.2.2、3.2.3 的证明没有用 AC 或 Zorn。  
>    (b) 错：在通常拓扑的 $\mathbb R$ 上，余有限滤子（补集有限的集合全体）不收敛到任何点，因为任何开区间都有无限补集，不属于余有限滤子；滤子收敛不是自动的，需要紧致性配合超滤子。  
>    (c) 对：这正是引理 3.2.9 的“紧致 $\Rightarrow$ 每个超滤子收敛”。  
>    (d) 错：紧致 Hausdorff 版本的 Tychonoff 定理等价于超滤子引理，严格弱于 AC；只有允许任意紧致空间（包括非 Hausdorff）时，Tychonoff 才与 AC 等价。
> 2. 验证滤子公理：$X\setminus X=\varnothing$ 有限，故 $X\in\mathcal F$；$X\setminus\varnothing=X$ 无限，故 $\varnothing\notin\mathcal F$；若 $X\setminus A$ 有限且 $A\subseteq B$，则 $X\setminus B\subseteq X\setminus A$ 有限，所以 $B\in\mathcal F$；若 $X\setminus A,X\setminus B$ 有限，则 $X\setminus(A\cap B)=(X\setminus A)\cup(X\setminus B)$ 有限，所以 $A\cap B\in\mathcal F$。在 $[0,1]$ 中，任取 $x$，取足够小的 $\varepsilon\in(0,\frac12)$，邻域 $(x-\varepsilon,x+\varepsilon)\cap[0,1]$ 不覆盖整个 $[0,1]$（若 $x<\frac12$ 取 $\varepsilon<\frac{1-x}{2}$，若 $x\ge\frac12$ 取 $\varepsilon<\frac{x}{2}$），其余集含一个非退化区间，因而是无限集，不属于余有限滤子，所以 $\mathcal F$ 不收敛到 $x$；由 $x$ 任意，它不收敛到任何点。
> 3. 每个 $K_n=\{n,n+1,n+2,\dots\}$ 是可数集，所以 $U_n=\mathbb R\setminus K_n$ 是开集。任取 $x\in\mathbb R$：若 $x\notin\mathbb N$，则 $x\in U_1$；若 $x=m\in\mathbb N$，则 $m\notin K_{m+1}$，所以 $x\in U_{m+1}$。因此 $\{U_n\}_{n\ge1}$ 覆盖 $\mathbb R$。任取有限个成员 $U_{n_1},\dots,U_{n_s}$，令 $N=\max\{n_1,\dots,n_s\}$。因为
>    $$
>    K_{n_1}\cap\cdots\cap K_{n_s}=K_N,
>    $$
>    所以
>    $$
>    U_{n_1}\cup\cdots\cup U_{n_s}=\mathbb R\setminus(K_{n_1}\cap\cdots\cap K_{n_s})=\mathbb R\setminus K_N.
>    $$
>    这个并集漏掉正整数 $N$（因为 $N\in K_N$），所以这有限个成员不覆盖 $\mathbb R$。因此这个开覆盖没有有限子覆盖，空间不紧致。
> 4. 在 $X=\{a,b\}$ 上，超滤子只能是主超滤子 $\mathcal U_a=\{A\subseteq X:a\in A\}$ 与 $\mathcal U_b=\{A\subseteq X:b\in A\}$（因为有限集的超滤子必为主超滤子：二分性质逐点决定）。点 $a$ 的唯一邻域是 $X$，而 $X\in\mathcal U_a$，所以它收敛到 $a$；同理也收敛到 $b$。因此极限点不唯一，乘积证明中要同时对每个坐标选极限点时，不能只靠唯一性，必须使用选择公理。
