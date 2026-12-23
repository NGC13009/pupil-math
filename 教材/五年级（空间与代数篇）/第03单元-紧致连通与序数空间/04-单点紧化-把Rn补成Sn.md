# 3.4 单点紧化：把 $\mathbb R^n$ 补成 $S^n$

小朋友，实数轴 $\mathbb R$ 两头无限长，用有限多个开区间罩不住，所以不紧致。可不可以不改变原来每个点的远近，只在很远很远的地方添上一个“无穷远点” $\infty$，就把整条实数轴卷成一个圆圈 $S^1$？在平面上只添一个点，能变成球面 $S^2$ 吗？答案是：只要空间“局部紧致、Hausdorff”，就可以，而且添法唯一。这叫**单点紧化**（one-point compactification，也叫 Alexandroff 紧化）。把 $\mathbb R^n$ 补成 $S^n$ 的具体工具是**球极投影**（stereographic projection）。

## 局部紧致：每点附近有个紧致小窝

**定义 3.4.1（局部紧致）**  
称拓扑空间 $X$ 在点 $x$ $\textcolor{blue}{\text{局部紧致}}$，如果存在 $x$ 的开邻域 $U$ 使闭包 $\overline U$ 紧致。若 $X$ 在每点局部紧致，就称 $X$ **局部紧致**（locally compact）。

在 Hausdorff 空间中，这也等价于：$x$ 有一个紧致邻域 $K$（即有开集 $U$ 使 $x\in U\subseteq K$ 且 $K$ 紧致）。一方面若 $\overline U$ 紧致，取 $K=\overline U$；另一方面若 $x\in U\subseteq K$ 且 $K$ 紧致，则 $K$ 闭（定理 3.1.5），而 $\overline U\subseteq K$ 是紧致集的闭子集，由定理 3.1.4 也紧致。

几个例子：

- **$\mathbb R^n$（$n\ge1$）局部紧致**：对任意 $x$，开球 $B(x,1)$ 的闭包是闭球 $\{y:\|y-x\|\le1\}$，它在 $\mathbb R^n$ 中闭且有界，由 Heine–Borel 定理（第 1.5 节）紧致。但 $\mathbb R^n$ 本身不紧致：它不是有界的，或者开覆盖 $\{B(0,m):m\ge1\}$ 没有有限子覆盖。
- **紧致空间都局部紧致**：取 $U=X$，闭包 $X$ 紧致。**离散空间也局部紧致**：单点集就是紧致邻域。
- **$\mathbb Q$ 不局部紧致**：若不然，存在 $0$ 在 $\mathbb Q$ 中的开邻域 $U$ 使 $K:=\overline U$ 在 $\mathbb Q$ 中紧致。由子空间拓扑，$U$ 包含某个 $(-\varepsilon,\varepsilon)\cap\mathbb Q$。把包含映射 $\mathbb Q\hookrightarrow\mathbb R$ 作用在 $K$ 上，由定理 3.1.3，$K$ 作为 $\mathbb R$ 的子集仍紧致；由 Heine–Borel，$K$ 在 $\mathbb R$ 中有界且闭。因为 $K$ 在 $\mathbb R$ 中闭且包含稠密于 $[-\varepsilon,\varepsilon]$ 的有理点，所以 $K$ 包含整个闭区间 $[-\varepsilon,\varepsilon]$，特别包含无理数，与 $K\subseteq\mathbb Q$ 矛盾。故 $\mathbb Q$ 不局部紧致。

## 添上一个无穷远点

**定理/定义 3.4.2（单点紧化）**  
设 $X$ 是非紧致、局部紧致、Hausdorff 空间。取一个不在 $X$ 中的新点 $\infty$，令
$$
X^*:=X\cup\{\infty\}.
$$
在 $X^*$ 上规定
$$
\tau^*:=\tau\ \cup\ \bigl\{\{\infty\}\cup(X\setminus K):\ K\subseteq X\text{ 紧致}\bigr\},
$$
其中 $\tau$ 是 $X$ 的拓扑。则 $\tau^*$ 是 $X^*$ 上的拓扑，并且：

1. $X$（作为 $X^*$ 的子空间）的拓扑就是原来的 $\tau$；
2. $X^*$ 紧致；
3. $X^*$ Hausdorff；
4. $X$ 在 $X^*$ 中稠密。

称 $(X^*,\tau^*)$ 为 $X$ 的**单点紧化**。以后把 $X$ 看作 $X^*$ 的子空间。

**证明**  
先检查 $\tau^*$ 是拓扑。记 $\mathcal N_\infty=\{\{\infty\}\cup(X\setminus K):K\subseteq X\text{ 紧致}\}$。

- $\varnothing\in\tau\subseteq\tau^*$；$X^*=\{\infty\}\cup(X\setminus\varnothing)$，且空集紧致，所以 $X^*\in\tau^*$。
- **有限交**：只需看非平凡的情形。若 $O\in\tau$、$K$ 紧致，则
  $$
  O\cap\bigl(\{\infty\}\cup(X\setminus K)\bigr)=O\setminus K=O\cap(X\setminus K).
  $$
  因为 $X$ Hausdorff，紧集 $K$ 闭（定理 3.1.5），所以 $O\setminus K$ 是 $X$ 的开集。若 $K_1,K_2$ 紧致，则有限并 $K_1\cup K_2$ 紧致（分别取有限子覆盖再合并），且
  $$
  \bigl(\{\infty\}\cup(X\setminus K_1)\bigr)\cap\bigl(\{\infty\}\cup(X\setminus K_2)\bigr)
  =\{\infty\}\cup\bigl(X\setminus(K_1\cup K_2)\bigr)\in\mathcal N_\infty.
  $$
- **任意并**：设 $\{V_\alpha\}$ 是 $\tau^*$ 中的一族。若所有 $V_\alpha\in\tau$，并仍在 $\tau$ 中。否则取一个 $V_{\alpha_0}=\{\infty\}\cup(X\setminus K_0)$。令 $W:=\bigcup_\alpha(V_\alpha\setminus\{\infty\})$；每个 $V_\alpha\setminus\{\infty\}$ 都是 $X$ 的开集（当 $V_\alpha=\{\infty\}\cup(X\setminus K)$ 时，它就是 $X\setminus K$，由 $K$ 闭而是开集），所以 $W$ 开。于是
  $$
  \bigcup_\alpha V_\alpha=\{\infty\}\cup W=\{\infty\}\cup(X\setminus(X\setminus W)).
  $$
  由于 $X\setminus K_0\subseteq W$，有 $X\setminus W\subseteq K_0$；又 $X\setminus W$ 在 $X$ 中闭，由定理 3.1.4 它是紧致集的闭子集，因而紧致。所以并属于 $\tau^*$。

因此 $\tau^*$ 是拓扑。

1. $X$ 是 $X$ 的开集（全空间是开集），所以 $X\in\tau\subseteq\tau^*$，即 $X$ 是 $X^*$ 的开子集。对任意 $V\in\tau^*$，$V\cap X$ 是 $X$ 的开集：若 $V\in\tau$，则 $V\cap X=V\in\tau$；若 $V=\{\infty\}\cup(X\setminus K)$，则 $V\cap X=X\setminus K$，由 $K$ 紧致闭而是 $X$ 的开集。反过来每个 $X$ 的开集 $O$ 都属于 $\tau\subseteq\tau^*$，且 $O\cap X=O$。故子空间拓扑等于 $\tau$。

2. 设 $\mathcal U$ 是 $X^*$ 的开覆盖。取含 $\infty$ 的成员 $U_0=\{\infty\}\cup(X\setminus K)$。对每个 $x\in K$，有某个 $U_x\in\mathcal U$ 含 $x$；所有 $U\cap X$（$U\in\mathcal U$）是 $X$ 的开集，并且覆盖 $K$。由 $K$ 紧致，存在有限个 $U_1,\dots,U_m\in\mathcal U$ 使
   $$
   K\subseteq U_1\cup\cdots\cup U_m.
   $$
   于是 $X^*=U_0\cup U_1\cup\cdots\cup U_m$，所以 $X^*$ 紧致。

3. 任取 $X^*$ 中两个不同点。若都在 $X$ 中，由 $X$ Hausdorff 得 $X$ 中不交开邻域，它们也是 $X^*$ 中开集。若一点是 $x\in X$、一点是 $\infty$，由局部紧致取 $x$ 的开邻域 $U$ 使 $K:=\overline U$ 紧致；则 $U$ 与 $X^*\setminus K=\{\infty\}\cup(X\setminus K)$ 都是 $X^*$ 的开集，分别含 $x,\infty$，且不交（$U\subseteq K$）。所以 $X^*$ Hausdorff。

4. 任取 $\infty$ 的开邻域 $V=\{\infty\}\cup(X\setminus K)$。若 $X\setminus K=\varnothing$，则 $K=X$ 紧致，与 $X$ 非紧致矛盾；所以 $X\setminus K\ne\varnothing$，取 $x\in X\setminus K$，则 $x\in V\cap X$。因此 $\infty\in\overline X$，$X$ 在 $X^*$ 中稠密。$\square$

含 $\infty$ 的开集恰好就是 $\mathcal N_\infty$ 中的成员；直观上，$\infty$ 的邻域就是“把 $X$ 中一个紧致块挖掉后剩下的尾巴再加上 $\infty$”。

> [!IMPORTANT] 三个条件各管一件事
> Hausdorff 保证紧子集闭，所以 $O\setminus K$ 仍是开集，$\tau^*$ 才是拓扑；局部紧致保证每点与 $\infty$ 能用不交开集分开，$X^*$ 才是 Hausdorff；非紧致保证 $X\setminus K$ 永不空，$X$ 才在 $X^*$ 中稠密。若 $X=\mathbb Q$，添点后的空间仍是紧致的（同样的有限子覆盖论证成立），却不是 Hausdorff：$\mathbb Q$ 中紧集没有内点（否则它在 $\mathbb R$ 中的像紧致闭且含一个区间，从而含无理数），所以任意 $q\in\mathbb Q$ 的开邻域与任意 $\{\infty\}\cup(\mathbb Q\setminus K)$ 相交，$q$ 与 $\infty$ 无法分开。若 $X$ 本身就紧致，补上的 $\infty$ 会成为孤立点，$X$ 在 $X^*$ 中不稠密，不是这里所说的单点紧化。

## 唯一性：紧化只有一种

**定理 3.4.3（单点紧化的唯一性）**  
设 $X$ 非紧致、局部紧致、Hausdorff。若 $Y$ 是紧致 Hausdorff 空间，$X$ 是 $Y$ 的稠密子空间，并且 $Y\setminus X=\{p\}$ 只有一个点，那么存在同胚
$$
\varphi:Y\longrightarrow X^*,\qquad \varphi(x)=x\ (x\in X),\quad \varphi(p)=\infty.
$$
也就是说，单点紧化在“保持 $X$ 中每点不动的同胚”意义下唯一。

**证明**  
首先 $X$ 是 $Y$ 的开子集：$Y$ Hausdorff，所以单点集 $\{p\}$ 闭（定理 3.1.5），于是 $X=Y\setminus\{p\}$ 开。按下式定义 $\varphi$：在 $X$ 上是恒等映射，把 $p$ 送到 $\infty$。它是双射：在 $X$ 上是一一对应，而 $Y$ 中剩下的唯一点 $p$ 正好映到 $X^*$ 中剩下的唯一点 $\infty$。

证明 $\varphi$ 连续。取 $X^*$ 中的开集 $V$。

- 若 $V\in\tau$（含于 $X$），则 $\varphi^{-1}(V)=V$，而 $V$ 在 $X$ 中开、$X$ 在 $Y$ 中开，所以 $V$ 在 $Y$ 中开。
- 若 $V=\{\infty\}\cup(X\setminus K)$，其中 $K\subseteq X$ 紧致，则 $\varphi^{-1}(V)=Y\setminus K$。因为 $K$ 在 $X$ 中紧致，它也在 $Y$ 中紧致：任意 $Y$ 中的开覆盖与 $X$ 相交就得到 $K$ 的 $X$-开覆盖，取有限子覆盖即可。于是 $K$ 是紧致 Hausdorff 空间 $Y$ 中的紧集，由定理 3.1.5 闭，所以 $Y\setminus K$ 开。

所以 $\varphi$ 连续。

最后，$Y$ 紧致、$X^*$ Hausdorff。连续双射从紧致空间到 Hausdorff 空间一定是同胚：若 $F\subseteq Y$ 闭，则 $F$ 紧致（定理 3.1.4），$\varphi(F)$ 紧致（定理 3.1.3），因而在 Hausdorff 空间 $X^*$ 中闭（定理 3.1.5）；所以 $\varphi$ 是闭映射，连续双射加闭映射即为同胚。$\square$

**推论 3.4.4（局部紧致的刻画）**  
Hausdorff 空间 $X$ 局部紧致，当且仅当 $X$ 同胚于某个紧致 Hausdorff 空间的开子空间。

**证明**  
若 $X$ 局部紧致且紧致，则 $X$ 本身就是紧致 Hausdorff 空间的开子空间；若 $X$ 局部紧致且非紧致，由定理 3.4.2，$X$ 是紧致 Hausdorff 空间 $X^*$ 的开子空间（$X=X^*\setminus\{\infty\}$，而 $\{\infty\}$ 闭）。

反过来，设 $X$ 是紧致 Hausdorff 空间 $Y$ 的开子空间。若 $X=Y$，则 $X$ 紧致，从而局部紧致，不必再证；以下设 $F:=Y\setminus X\ne\varnothing$。任取 $x\in X$。$F$ 是 $Y$ 的闭集，因而是紧致空间 $Y$ 的紧子集（定理 3.1.4）。因为 $Y$ Hausdorff，对每个 $y\in F$，存在开集 $U\ni x$ 与 $W\ni y$ 使 $U\cap W=\varnothing$。收集所有满足下面条件的开集 $W$：
$$
\mathcal W:=\{W\subseteq Y:\ W\text{ 开，且存在含 }x\text{ 的开集 }U\text{ 使 }U\cap W=\varnothing\}.
$$
对每个 $y\in F$ 都有某个 $W\in\mathcal W$ 含 $y$，所以 $\mathcal W$ 覆盖紧集 $F$。由 $F$ 紧致，存在有限个 $W_1,\dots,W_m\in\mathcal W$ 覆盖 $F$。对每个 $i=1,\dots,m$，按定义选取一个开集 $U_i\ni x$ 使 $U_i\cap W_i=\varnothing$（只做有限次选择）。令
$$
U:=U_1\cap\cdots\cap U_m.
$$
则 $U$ 是 $x$ 在 $Y$ 中的开邻域，且 $U\cap W_i=\varnothing$ 对每个 $i$ 成立，所以
$$
U\subseteq Y\setminus(W_1\cup\cdots\cup W_m)\subseteq Y\setminus F=X.
$$
右边 $Y\setminus(W_1\cup\cdots\cup W_m)$ 是闭集（有限并 $W_1\cup\cdots\cup W_m$ 开），它包含 $U$，所以也包含 $\overline U$。因此 $\overline U\subseteq X$。在子空间 $X$ 中，$U$（注意 $U\subseteq X$）是 $x$ 的开邻域，它在 $X$ 中的闭包就是 $\overline U$（闭包与开子空间 $X$ 取交仍是 $\overline U$），作为紧致空间 $Y$ 的闭子集仍紧致（定理 3.1.4）。所以 $X$ 在 $x$ 局部紧致；$x$ 任意，$X$ 局部紧致。$\square$

## 球极投影：把 $\mathbb R^n$ 补成 $S^n$

设 $n\ge1$。记 $n$ 维单位球面为
$$
S^n:=\Bigl\{y=(y_1,\dots,y_{n+1})\in\mathbb R^{n+1}:\ y_1^2+\cdots+y_{n+1}^2=1\Bigr\},
$$
配 $\mathbb R^{n+1}$ 的子空间拓扑。它是连续函数 $y\mapsto y_1^2+\cdots+y_{n+1}^2-1$ 的零点集，因而是 $\mathbb R^{n+1}$ 中的闭集；又有界（每点的范数都是 $1$），由 Heine–Borel 定理紧致；又作为度量空间 Hausdorff。记北极
$$
N:=(0,\dots,0,1)\in S^n,\qquad S:=(0,\dots,0,-1)\in S^n.
$$

**定理 3.4.5（球极投影）**  
映射
$$
\sigma:\mathbb R^n\longrightarrow S^n\setminus\{N\},\qquad
\sigma(x)=\left(\frac{2x_1}{1+\|x\|^2},\ \dots,\ \frac{2x_n}{1+\|x\|^2},\ \frac{\|x\|^2-1}{1+\|x\|^2}\right)
$$
是双射，其逆为
$$
\sigma^{-1}:S^n\setminus\{N\}\longrightarrow\mathbb R^n,\qquad
\sigma^{-1}(y)=\frac{(y_1,\dots,y_n)}{1-y_{n+1}}.
$$
而且 $\sigma$ 与 $\sigma^{-1}$ 都连续，因此 $\sigma$ 是同胚。

**证明**  
这里 $\|x\|^2=x_1^2+\cdots+x_n^2$。

**良定。** 对任意 $x\in\mathbb R^n$，直接计算
$$
\sum_{i=1}^n\left(\frac{2x_i}{1+\|x\|^2}\right)^2+\left(\frac{\|x\|^2-1}{1+\|x\|^2}\right)^2
=\frac{4\|x\|^2+(\|x\|^2-1)^2}{(1+\|x\|^2)^2}
=\frac{(\|x\|^2+1)^2}{(1+\|x\|^2)^2}=1.
$$
并且 $\sigma(x)$ 的最后一个坐标满足
$$
\frac{\|x\|^2-1}{1+\|x\|^2}<1,
$$
所以 $\sigma(x)\ne N$，确实落在 $S^n\setminus\{N\}$ 中。

**互逆。** 对 $x\in\mathbb R^n$，记 $y=\sigma(x)$，则
$$
1-y_{n+1}=1-\frac{\|x\|^2-1}{\|x\|^2+1}=\frac{2}{\|x\|^2+1},\qquad
\frac{y_i}{1-y_{n+1}}=x_i\quad(1\le i\le n),
$$
所以 $\sigma^{-1}(\sigma(x))=x$。反过来，对 $y\in S^n\setminus\{N\}$，有 $y_{n+1}<1$，令 $x_i=y_i/(1-y_{n+1})$。由 $y_1^2+\cdots+y_n^2=1-y_{n+1}^2$ 得
$$
\|x\|^2=\frac{1-y_{n+1}^2}{(1-y_{n+1})^2}=\frac{1+y_{n+1}}{1-y_{n+1}},
$$
于是
$$
1+\|x\|^2=\frac{2}{1-y_{n+1}},\qquad
\frac{2x_i}{1+\|x\|^2}=\frac{2y_i/(1-y_{n+1})}{2/(1-y_{n+1})}=y_i,
$$
并且
$$
\frac{\|x\|^2-1}{\|x\|^2+1}
=\frac{\frac{1+y_{n+1}}{1-y_{n+1}}-1}{\frac{1+y_{n+1}}{1-y_{n+1}}+1}
=y_{n+1}.
$$
故 $\sigma(x)=y$，即 $\sigma(\sigma^{-1}(y))=y$。所以 $\sigma$ 是双射，逆映射如所写。

**连续。** $\sigma$ 的每个坐标都是 $x$ 的有理函数，分母 $1+\|x\|^2>0$；$\sigma^{-1}$ 的每个坐标都是 $y$ 的有理函数，分母 $1-y_{n+1}>0$（在 $S^n\setminus\{N\}$ 上）。因此两个映射的坐标函数都连续；乘积拓扑中的映射连续当且仅当各坐标连续，所以 $\sigma$ 与 $\sigma^{-1}$ 都连续。故 $\sigma$ 是同胚。$\square$

> [!NOTE] 公式里的 $\dfrac{2}{1+\|x\|^2}$ 从哪里来
> 把 $\mathbb R^n$ 看作 $\mathbb R^{n+1}$ 中的超平面 $x_{n+1}=0$。过北极 $N=(0,\dots,0,1)$ 与点 $(x_1,\dots,x_n,0)$ 的直线是
> $$
> t(x_1,\dots,x_n,0)+(1-t)N=(tx_1,\dots,tx_n,1-t).
> $$
> 要求它落在 $S^n$ 上，解 $t^2\|x\|^2+(1-t)^2=1$，得 $t=0$（北极 $N$ 本身）或 $t=\dfrac{2}{1+\|x\|^2}$；把后者代回直线方程，正好得到 $\sigma(x)$。所以 $\sigma$ 就是“从北极把平面投影到球面上”的球极投影。

**推论 3.4.6（$\mathbb R^n$ 的单点紧化是 $S^n$）**  
对每个 $n\ge1$，$\mathbb R^n$ 是非紧致、局部紧致、Hausdorff 空间；$S^n$ 是紧致 Hausdorff 空间；$\sigma$ 把 $\mathbb R^n$ 同胚到 $U:=\sigma(\mathbb R^n)=S^n\setminus\{N\}$（$U$ 取 $S^n$ 的子空间拓扑）。而 $U$ 是 $S^n$ 的开稠密子空间，补集只有一点 $\{N\}$（稠密：$N$ 的任意邻域都含有 $(\sin\theta,0,\dots,0,\cos\theta)$ 这样不在 $N$ 的球面点，取 $\theta>0$ 足够小即可）。由唯一性定理 3.4.3，存在同胚 $U^*\to S^n$，它在 $U$ 上是恒等映射并把 $U^*$ 的新点送到 $N$。单点紧化在同胚下保持不变：用 $x\mapsto\sigma(x)$ 把 $\mathbb R^n$ 换成 $U$，并把新点 $\infty$ 送到新点，得到同胚 $(\mathbb R^n)^*\to U^*$（紧集在同胚下对应，所以紧集的补集——也就是新点的邻域——也对应）。与 $U^*\to S^n$ 复合，得到同胚
$$
\sigma^+:(\mathbb R^n)^*\longrightarrow S^n,\qquad
\sigma^+(x)=\sigma(x)\ (x\in\mathbb R^n),\quad \sigma^+(\infty)=N.
$$
所以
$$
\textcolor{green}{(\mathbb R^n)^*\cong S^n\qquad(n\ge1).}
$$
特别地，$(\mathbb R)^*=(\mathbb R\cup\{\infty\})\cong S^1$；$\mathbb C\cong\mathbb R^2$ 的单点紧化 $\mathbb C\cup\{\infty\}\cong S^2$，常叫作**黎曼球面**（Riemann sphere）。

## 一张单点紧化对照表

| 空间 $X$ | 非紧、局部紧、Hausdorff？ | 单点紧化 $X^*$ | 理由 |
| --- | --- | --- | --- |
| $\mathbb N$（离散） | 是；紧子集恰为有限集 | $\omega+1$ | $\infty$ 的邻域是余有限集，正好是 $\omega+1$ 中 $\omega$ 的邻域（见 3.5） |
| $\mathbb R$ | 是 | $S^1$ | $n=1$ 的球极投影；$\pm\infty$ 都对应北极 |
| $\mathbb R^n$（$n\ge1$） | 是 | $S^n$ | 定理 3.4.5 与推论 3.4.6 |
| $\mathbb C$ | 是（看作 $\mathbb R^2$） | $S^2$（黎曼球面） | $n=2$ 的球极投影 |
| $[0,1)$ | 是 | $[0,1]$ | $[0,1)$ 是 $[0,1]$ 的稠密开子空间，补集为 $\{1\}$；用唯一性 |
| $(0,1)$ | 是 | $S^1$ | $(0,1)\cong\mathbb R$（如 $x\mapsto\tan\pi(x-\tfrac12)$），再用唯一性 |
| 紧致 Hausdorff 空间 | 紧致，不适用 | 不补点 | 补上的点成为孤立点，$X$ 不稠密 |
| $\mathbb Q$ | 否，不局部紧致 | 补点后紧致但不 Hausdorff | 紧集无内点，$q$ 与 $\infty$ 无法分开 |

## 逻辑账本

| 步骤/结论 | 用到的原则 | 说明 |
| --- | --- | --- |
| 局部紧致的例子；$\mathbb Q$ 不局部紧致 | LEM、Heine–Borel（1.5） | 闭球紧；反证 $\mathbb Q$ 的紧集无内点 |
| $\tau^*$ 是拓扑 | LEM；无 AC | 用紧集闭、有限并紧、闭子集紧（3.1） |
| $X^*$ 紧致、Hausdorff、$X$ 稠密 | LEM；无 AC | 覆盖取有限子覆盖；不交邻域直接构造 |
| 唯一性定理 3.4.3 | LEM；无 AC | 紧致到 Hausdorff 的连续双射是同胚（3.1） |
| 球极投影是同胚 | LEM；无 AC | 显式有理公式互逆，分母恒正 |
| $\mathbb Q$ 补点紧致但不 Hausdorff | LEM | 反证紧集无内点 |

本节没有使用选择公理；凡用到排中律、反证与 Heine–Borel 定理（其证明在第 1.5 节也记了账）的地方，都记入附录 B。

## 动手试试

1. 判断对错并说明理由：
   (a) 任何非紧致 Hausdorff 空间添上一个无穷远点，都能得到紧致 Hausdorff 空间；
   (b) 对每个 $n\ge1$，$\mathbb R^n$ 局部紧致；
   (c) $[0,1)$ 的单点紧化是 $S^1$；
   (d) 紧致 Hausdorff 空间也局部紧致；
   (e) 在非紧致局部紧致 Hausdorff 空间 $X$ 的单点紧化 $X^*$ 中，$\{\infty\}$ 是开集；
   (f) $\mathbb Q$ 按“补紧集”添上 $\infty$ 后是 Hausdorff 空间。
2. 写出并说明：
   (a) $\mathbb N$（离散拓扑）的单点紧化，并说明为什么它就是 $\omega+1$；
   (b) $[0,1)$ 与 $(0,1)$ 的单点紧化分别是什么；
   (c) 为什么 $[0,1]$ 本身不需要单点紧化？
3. 球极投影计算：
   (a) 取 $n=1$，写出 $\sigma(x)$ 的具体公式，求 $\sigma(3)$、$\sigma(-1)$、$\sigma^{-1}(\tfrac35,\tfrac45)$、$\sigma^{-1}(0,-1)$；说明 $x\to+\infty$ 与 $x\to-\infty$ 时 $\sigma(x)$ 都趋于哪一点。
   (b) 取 $n=2$，求 $\sigma(0,0)$、$\sigma(1,0)$、$\sigma^{-1}(0,0,-1)$、$\sigma^{-1}(\tfrac35,\tfrac45,0)$。
   (c) 证明 $\sigma$ 把 $\{x\in\mathbb R^n:\|x\|=1\}$ 映成 $S^n$ 的赤道 $\{y\in S^n:y_{n+1}=0\}$，并把原点映成南极 $(0,\dots,0,-1)$。
4. 证明与应用：
   (a) 设 $X$ 非紧致、局部紧致、Hausdorff。证明 $X^*$ 中含 $\infty$ 的开集恰好形如 $\{\infty\}\cup(X\setminus K)$，其中 $K\subseteq X$ 紧致。
   (b) 在 $(\mathbb R^n)^*$ 中，写出 $\infty$ 的一组可数局部基（用闭球 $\overline{B(0,m)}$），并说明这组邻域在 $S^n$ 中对应北极 $N$ 的怎样一组邻域。
   (c) 利用唯一性证明 $(0,1)$ 的单点紧化同胚于 $S^1$。

> [!SUCCESS]- 答案与提示
> 1. (a) 错。还需要 $X$ 局部紧致；$\mathbb Q$ 是反例，添点后紧致但在任意 $q\in\mathbb Q$ 与 $\infty$ 处无法用不交开集分开。  
>    (b) 对。开球 $B(x,1)$ 的闭包是闭球，由 Heine–Borel 紧致。  
>    (c) 错。$[0,1)$ 的单点紧化是 $[0,1]$：它是 $[0,1]$ 的稠密开子空间，补集是单点 $\{1\}$；而 $(0,1)$ 的单点紧化才是 $S^1$。  
>    (d) 对。紧致空间取 $U=X$，闭包 $X$ 紧致。  
>    (e) 错。若 $\{\infty\}$ 开，则它属于 $\mathcal N_\infty$，即有紧集 $K\subseteq X$ 使 $\{\infty\}=\{\infty\}\cup(X\setminus K)$，从而 $X\setminus K=\varnothing$，$X=K$ 紧致，与 $X$ 非紧致矛盾。直观上 $\infty$ 是 $X$ 的聚点，不是孤立点。  
>    (f) 错。$\mathbb Q$ 的紧集没有内点，所以任意 $q\in\mathbb Q$ 的开邻域与任意 $\{\infty\}\cup(\mathbb Q\setminus K)$ 都相交，$q$ 与 $\infty$ 无法分开；补点后的空间紧致但不 Hausdorff。
> 2. (a) 离散空间 $\mathbb N$ 的单点紧化是 $\mathbb N\cup\{\infty\}$，其中每个 $n$ 是孤立点，$\infty$ 的邻域是 $\{\infty\}\cup(\mathbb N\setminus F)$（$F\subseteq\mathbb N$ 有限），即余有限集。在 $\omega+1=\{0,1,2,\dots,\omega\}$ 的序拓扑中，每个自然数 $n$ 是孤立点（$\{n\}=(n-1,n+1)$，$n=0$ 时 $\{0\}=[0,1)$），而 $\omega$ 的基本邻域是 $(\gamma,\omega]=\{n:n>\gamma\}\cup\{\omega\}$，正是余有限集（每个余有限集包含一个这样的尾段，每个尾段也余有限）。两者邻域系相同，恒等映射是同胚。  
>    (b) $[0,1)$ 的单点紧化是 $[0,1]$；$(0,1)$ 的单点紧化是 $S^1$（因为 $(0,1)\cong\mathbb R$，而 $\mathbb R^*\cong S^1$）。  
>    (c) $[0,1]$ 已经紧致 Hausdorff。单点紧化的定义要求原空间非紧致，使得 $X$ 在新空间里稠密；若硬给 $[0,1]$ 再添一点 $\infty$，这个点会成为孤立点，$[0,1]$ 不稠密，得到的只是不交并 $[0,1]\sqcup\{\infty\}$，不是这里的单点紧化。
> 3. (a) $n=1$ 时 $\sigma(x)=\left(\dfrac{2x}{1+x^2},\dfrac{x^2-1}{1+x^2}\right)$。于是
>    $$
>    \sigma(3)=\left(\frac35,\frac45\right),\quad \sigma(-1)=(-1,0),\quad \sigma^{-1}\!\left(\frac35,\frac45\right)=\frac{3/5}{1-4/5}=3,\quad \sigma^{-1}(0,-1)=0.
>    $$
>    当 $x\to+\infty$ 或 $x\to-\infty$ 时，第一坐标 $\frac{2x}{1+x^2}\to0$，第二坐标 $\frac{x^2-1}{1+x^2}\to1$，所以两端都趋于北极 $N=(0,1)$；因此把 $\mathbb R$ 的两头用同一个 $\infty$ 接起来，得到的紧化是圆周。  
>    (b) $n=2$ 时 $\sigma(x_1,x_2)=\left(\dfrac{2x_1}{1+x_1^2+x_2^2},\dfrac{2x_2}{1+x_1^2+x_2^2},\dfrac{x_1^2+x_2^2-1}{1+x_1^2+x_2^2}\right)$。所以 $\sigma(0,0)=(0,0,-1)$（南极），$\sigma(1,0)=(1,0,0)$；$\sigma^{-1}(0,0,-1)=\dfrac{(0,0)}{1-(-1)}=(0,0)$，$\sigma^{-1}(\frac35,\frac45,0)=\dfrac{(3/5,4/5)}{1-0}=(\frac35,\frac45)$。  
>    (c) 若 $\|x\|=1$，则 $\sigma(x)$ 的前 $n$ 个坐标是 $\frac{2x_i}{2}=x_i$，最后一个坐标是 $\frac{1-1}{2}=0$，所以像在赤道 $y_{n+1}=0$ 上；反过来若 $y\in S^n$ 且 $y_{n+1}=0$，令 $x=(y_1,\dots,y_n)$，则 $\|x\|^2=y_1^2+\cdots+y_n^2=1$，且 $\sigma(x)=y$，所以像正好是整个赤道。$\sigma(0,\dots,0)=(0,\dots,0,-1)$ 是南极。
> 4. (a) 按定义 $\tau^*=\tau\cup\mathcal N_\infty$，而 $\tau$ 中每个成员都是 $X$ 的子集，不含 $\infty$。因此若开集 $V\subseteq X^*$ 含 $\infty$，它不可能属于 $\tau$，只能属于 $\mathcal N_\infty$，即存在紧致 $K\subseteq X$ 使 $V=\{\infty\}\cup(X\setminus K)$。反过来，任意紧致 $K$ 对应的 $\{\infty\}\cup(X\setminus K)$ 按定义就是开集。（“并、交后仍是这个形状”已在定理 3.4.2 验证拓扑公理时检查过，这里直接引用那个结论。）
>    (b) 对 $m\ge1$，令 $K_m:=\overline{B(0,m)}=\{x:\|x\|\le m\}$，由 Heine–Borel 紧致；取
>    $$
>    V_m=\{\infty\}\cup(\mathbb R^n\setminus K_m)=\{\infty\}\cup\{x:\|x\|>m\}.
>    $$
>    任给 $\infty$ 的开邻域 $U=\{\infty\}\cup(\mathbb R^n\setminus K)$，$K$ 紧致；由 Heine–Borel，$K$ 有界，存在 $m$ 使 $K\subseteq B(0,m)\subseteq K_m$，于是 $V_m\subseteq U$。所以 $\{V_m:m\ge1\}$ 是 $\infty$ 的可数局部基。在 $(\mathbb R^n)^*\cong S^n$ 下，$\infty$ 对应北极 $N$。对 $x\in\mathbb R^n$，$\sigma(x)$ 的最后一个坐标是 $\frac{\|x\|^2-1}{\|x\|^2+1}$，它随 $\|x\|$ 严格递增；所以条件 $\|x\|>m$ 等价于 $\sigma(x)$ 的最后一个坐标 $>\frac{m^2-1}{m^2+1}$。再加上北极 $N$，$V_m$ 在同胚下就对应开半球帽
>    $$
>    \Bigl\{y\in S^n:\ y_{n+1}>\frac{m^2-1}{m^2+1}\Bigr\},
>    $$
>    这是北极附近越来越小的帽状邻域，边界是纬度 $y_{n+1}=\frac{m^2-1}{m^2+1}$ 的小圆。  
>    (c) 映射 $h:(0,1)\to\mathbb R$，$h(x)=\tan\pi(x-\tfrac12)$ 是连续双射，逆 $h^{-1}(t)=\tfrac12+\tfrac1\pi\arctan t$ 也连续，所以是同胚。若两个非紧致局部紧致 Hausdorff 空间同胚，则它们的单点紧化同胚（把同胚延拓为 $\hat h(\infty)=\infty$ 即可：紧集在后拉/前推下仍紧，邻域系对应）。由 $\mathbb R^*\cong S^1$（推论 3.4.6 的 $n=1$ 情形）得 $(0,1)^*\cong\mathbb R^*\cong S^1$。直观上 $(0,1)$ 的两端 $0,1$ 被同一个 $\infty$ 粘在一起，区间就卷成了圆周。
