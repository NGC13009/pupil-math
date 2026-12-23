# 9.2 赋范空间、Banach 空间：$C(K)$ 的上确界范数、$\ell^p$、$L^p$

上一节把拓扑与向量运算绑在一起；这一节再加一把量长度的尺子——范数。有了范数，向量之间就有了距离，可以谈 Cauchy 列和完备性。完备的赋范空间叫 $\textcolor{blue}{\text{Banach 空间}}$；本节认识 $C(K)$、$\ell^p$、$L^p(\mu)$ 三个例子家族，并用 $(c_{00},\|\cdot\|_\infty)$ 记住不完备的样子。

## 范数公理与诱导度量

设 $\mathbb F$ 表示 $\mathbb R$ 或 $\mathbb C$。设 $V$ 是 $\mathbb F$ 上的向量空间。

**定义 9.2.1（范数、赋范空间）**  
函数 $\|\cdot\|:V\to[0,\infty)$ 叫做 $V$ 上的 $\textcolor{blue}{\text{范数}}$，如果对任意 $x,y\in V$、$\lambda\in\mathbb F$：
$$
\text{(N1) }\|x\|=0\iff x=0;\qquad
\text{(N2) }\|\lambda x\|=|\lambda|\,\|x\|;\qquad
\text{(N3) }\|x+y\|\le\|x\|+\|y\|.
$$
二元组 $(V,\|\cdot\|)$ 叫 $\textcolor{blue}{\text{赋范空间}}$。在 $\mathbb F^n$ 上，$1\le p<\infty$ 时 $\|x\|_p=(\sum_{j=1}^n|x_j|^p)^{1/p}$，$p=\infty$ 时 $\|x\|_\infty=\max_j|x_j|$，这些函数都满足范数公理（有限维的 Minkowski 不等式或逐项上确界即可验证）；由定理 9.1.5，它们彼此等价，因此拓扑、收敛与完备性等性质只需对其中一个范数验证。

**命题 9.2.2（范数诱导度量与拓扑）**  
在赋范空间 $(V,\|\cdot\|)$ 上令 $d(x,y)=\|x-y\|$。则：

1. $d$ 是 $V$ 上的度量，$d(x,y)=0\iff x=y$，$d(x,y)=d(y,x)$，$d(x,z)\le d(x,y)+d(y,z)$；
2. 开球 $B(x,r)=\{y:\|y-x\|<r\}$，$x_n\to x\iff\|x_n-x\|\to0$，Cauchy 列 $\iff\|x_n-x_m\|\to0$；
3. $x\mapsto\|x\|$ 连续，且 $\bigl|\|x\|-\|y\|\bigr|\le\|x-y\|$；该拓扑使 $V$ 成为 Hausdorff 拓扑向量空间。

**证明**  
(1) 正定性来自 (N1)；对称性 $d(y,x)=\|(-1)(x-y)\|=|-1|\|x-y\|=d(x,y)$；三角不等式由 (N3) 作用于 $(x-y)+(y-z)$。  
(2) 就是度量诱导拓扑的定义（第 1.2 节）。  
(3) 由 $\|x\|=\|(x-y)+y\|\le\|x-y\|+\|y\|$ 及交换 $x,y$ 得反三角不等式；取 $\delta=\varepsilon$ 即得连续。加法连续性由
$$
\|(x+y)-(x'+y')\|\le\|x-x'\|+\|y-y'\|
$$
得到；数乘连续性由
$$
\|\lambda x-\lambda'x'\|=\|(\lambda-\lambda')x+\lambda'(x-x')\|
\le|\lambda-\lambda'|\,\|x\|+|\lambda'|\,\|x-x'\|
$$
得到，对 $|\lambda-\lambda'|$ 与 $\|x-x'\|$ 分别取足够小的界即可。Hausdorff 性来自度量空间 Hausdorff（$x\ne y$ 时半径 $\|x-y\|/2$ 的两个开球不交）。$\square$

**定义 9.2.3（Banach 空间）**  
完备的赋范空间叫做 $\textcolor{blue}{\text{Banach 空间}}$：其中每个 Cauchy 列都收敛。由推论 9.1.6，$\mathbb R^n,\mathbb C^n$ 配任意范数都是 Banach 空间。

## 连续函数空间 $C(K)$ 的上确界范数

设 $K$ 是非空紧致 Hausdorff 空间，$C(K)$ 是 $K$ 上全体取值于 $\mathbb F$ 的连续函数，逐点加法、数乘。规定
$$
\|f\|_\infty=\sup_{t\in K}|f(t)|.
$$

**定理 9.2.4（上确界范数；$C(K)$ 是 Banach 空间）**  
设 $K$ 是非空紧致 Hausdorff 空间。则 $\|\cdot\|_\infty$ 是 $C(K)$ 上的范数，且 $(C(K),\|\cdot\|_\infty)$ 是 Banach 空间。

**证明**  
连续函数 $f$ 把紧致集 $K$ 映成 $\mathbb F$ 中的紧致集 $f(K)$（第 3.1 节）。由 Heine–Borel 定理，$f(K)$ 有界且闭，所以 $\|f\|_\infty=\max_t|f(t)|<\infty$。范数三条：$\|f\|_\infty=0\iff f(t)=0$ 对所有 $t$；$\|\lambda f\|_\infty=|\lambda|\|f\|_\infty$；逐点 $|f(t)+g(t)|\le\|f\|_\infty+\|g\|_\infty$ 后取上确界得 (N3)。

完备性：设 $(f_n)$ 是 Cauchy 列。对每个 $t$，$|f_n(t)-f_m(t)|\le\|f_n-f_m\|_\infty$，故 $(f_n(t))$ 是 $\mathbb F$ 中的 Cauchy 列，定义 $f(t)=\lim_n f_n(t)$。给定 $\varepsilon>0$，取 $N$ 使 $n,m\ge N$ 时 $\|f_n-f_m\|_\infty<\varepsilon/2$；固定 $t$ 后让 $m\ge N$ 趋于无穷，得 $|f_n(t)-f(t)|\le\varepsilon/2<\varepsilon$（$n\ge N$），所以 $\|f_n-f\|_\infty\le\varepsilon$，即 $f_n\to f$ 按上确界范数。

再证 $f$ 连续：固定 $t_0$ 与 $\varepsilon>0$，取 $n$ 使 $\|f_n-f\|_\infty<\varepsilon/3$。由 $f_n$ 在 $t_0$ 连续，存在邻域 $U$ 使 $t\in U$ 时 $|f_n(t)-f_n(t_0)|<\varepsilon/3$。于是 $t\in U$ 时
$$
|f(t)-f(t_0)|\le|f(t)-f_n(t)|+|f_n(t)-f_n(t_0)|+|f_n(t_0)-f(t_0)|<\varepsilon.
$$
故 $f$ 连续，$f\in C(K)$，Cauchy 列收敛。$\square$

> 上确界范数收敛就是一致收敛：$\|f_n-f\|_\infty\to0$ 等价于“误差上界整体趋于 $0$”。定理的最后一句话正是“连续函数的一致极限仍连续”。

## 序列空间 $\ell^p$

**定义 9.2.5（$\ell^p$ 空间）**  
对 $1\le p<\infty$，令 $\ell^p=\{x=(x_n)\in\mathbb F^{\mathbb N}:\sum_{n=1}^\infty|x_n|^p<\infty\}$，$\|x\|_p=(\sum_{n=1}^\infty|x_n|^p)^{1/p}$；对 $p=\infty$，令 $\ell^\infty=\{x:\sup_n|x_n|<\infty\}$，$\|x\|_\infty=\sup_n|x_n|$。

**引理 9.2.6（Hölder 与 Minkowski，序列版）**  
设 $1<p<\infty$，$q=\frac{p}{p-1}$，则 $\frac1p+\frac1q=1$。

1. 若 $a\in\ell^p,b\in\ell^q$，则 $\sum_n|a_nb_n|\le\|a\|_p\|b\|_q$；
2. 若 $a,b\in\ell^p$，则 $a+b\in\ell^p$ 且 $\|a+b\|_p\le\|a\|_p+\|b\|_p$。

**证明**  
1. 对 $u,v\ge0$，由加权 AM–GM（令 $s=u^p,t=v^q$）有 Young 不等式 $uv\le\frac{u^p}{p}+\frac{v^q}{q}$。若 $\|a\|_p\|b\|_q=0$ 不等式直接成立；否则令 $u_n=|a_n|/\|a\|_p$，$v_n=|b_n|/\|b\|_q$，则 $u_nv_n\le\frac{u_n^p}{p}+\frac{v_n^q}{q}$，求和得 $\sum u_nv_n\le\frac1p+\frac1q=1$，乘回 $\|a\|_p\|b\|_q$ 即得。

2. 对每个 $n$，
$$
|a_n+b_n|^p\le|a_n|\,|a_n+b_n|^{p-1}+|b_n|\,|a_n+b_n|^{p-1}.
$$
先对前 $N$ 项求和，用有限版第 1 条（令 $c_n=|a_n+b_n|^{p-1}$，则 $\sum_{n\le N}c_n^q=\sum_{n\le N}|a_n+b_n|^p$）：
$$
\sum_{n\le N}|a_n+b_n|^p
\le(\|a\|_p+\|b\|_p)\Bigl(\sum_{n\le N}|a_n+b_n|^p\Bigr)^{1/q}.
$$
若左边和为零，则 $a_n+b_n=0$（$n\le N$），不等式两边都为零，自动成立；否则除以右边的 $(\sum_{n\le N}|a_n+b_n|^p)^{1/q}$，注意 $1-\frac1q=\frac1p$，得
$$
\Bigl(\sum_{n\le N}|a_n+b_n|^p\Bigr)^{1/p}\le\|a\|_p+\|b\|_p.
$$
令 $N\to\infty$ 并用单调收敛，即得 $a+b\in\ell^p$ 且 $\|a+b\|_p\le\|a\|_p+\|b\|_p$。$\square$

于是 $\ell^p$（$1\le p\le\infty$）是赋范空间（$p=1$ 用 $|a_n+b_n|\le|a_n|+|b_n|$，$p=\infty$ 用逐项上确界）。

**定理 9.2.7（$\ell^p$ 是 Banach 空间）**  
对每个 $1\le p\le\infty$，$\textcolor{green}{(\ell^p,\|\cdot\|_p)}$ 是 Banach 空间。

**证明**  
设 $1\le p<\infty$，$(x^{(k)})$ 是 $\ell^p$ 中的 Cauchy 列。对每个 $n$，$|x_n^{(k)}-x_n^{(m)}|\le\|x^{(k)}-x^{(m)}\|_p$，故坐标列 $(x_n^{(k)})_k$ 是 $\mathbb F$ 中的 Cauchy 列，定义 $x_n=\lim_k x_n^{(k)}$。给定 $\varepsilon>0$，取 $K$ 使 $k,m\ge K$ 时 $\|x^{(k)}-x^{(m)}\|_p<\varepsilon$。对任意 $N$，有限和与极限可交换：
$$
\sum_{n=1}^N|x_n^{(k)}-x_n|^p
=\lim_{m\to\infty}\sum_{n=1}^N|x_n^{(k)}-x_n^{(m)}|^p
\le\varepsilon^p\qquad(k\ge K).
$$
让 $N\to\infty$ 得 $\sum_{n=1}^\infty|x_n^{(k)}-x_n|^p\le\varepsilon^p$，所以 $x^{(k)}-x\in\ell^p$，从而 $x=x^{(k)}-(x^{(k)}-x)\in\ell^p$，且 $\|x^{(k)}-x\|_p\le\varepsilon$（$k\ge K$）。故 $x^{(k)}\to x$。  
$p=\infty$ 时同理：每个坐标有极限 $x_n$，取 $K$ 使 $k,m\ge K$ 时 $\|x^{(k)}-x^{(m)}\|_\infty\le\varepsilon$，对固定 $n$ 令 $m\to\infty$ 得 $|x_n^{(k)}-x_n|\le\varepsilon$，于是 $x\in\ell^\infty$ 且 $\|x^{(k)}-x\|_\infty\le\varepsilon$。$\square$

## $L^p(\mu)$ 与 Riesz–Fischer 定理

设 $(X,\Sigma,\mu)$ 是测度空间（一年级测度与积分单元）。对可测函数 $f:X\to\mathbb F$，若 $1\le p<\infty$ 且 $\int_X|f|^p\,d\mu<\infty$，称 $f$ 为 $p$-可积。若 $\mu(\{x:f(x)\ne g(x)\})=0$，记 $f\sim g$（几乎处处相等），这是等价关系。

**定义 9.2.8（$L^p(\mu)$）**  
对 $1\le p<\infty$，令
$$
\textcolor{blue}{L^p(\mu)}=\{[f]:f\text{ 可测且 }\int_X|f|^p\,d\mu<\infty\},\qquad
\|[f]\|_p=\Bigl(\int_X|f|^p\,d\mu\Bigr)^{1/p}.
$$
对 $p=\infty$，令 $L^\infty(\mu)$ 为本质上界有限的可测函数的等价类全体，并令
$$
\|[f]\|_\infty=\operatorname*{ess\,sup}|f|:=\inf\{M\ge0:|f|\le M\ \mu\text{-a.e.}\}.
$$
这些定义与代表元无关：$f\sim g$ 时 $\int|f|^p=\int|g|^p$；正定性来自 $\int|f|^p=0\iff f=0$ a.e.。由 Hölder 与 Minkowski 不等式（测度空间版），$L^p(\mu)$ 是赋范空间。这里必须取商：若不取商，只在零测集上非零的“尖刺”函数会有 $\|f\|_p=0$ 却不是零函数，(N1) 就坏了。

**定理 9.2.9（Riesz–Fischer 定理）**  
对任意测度空间 $(X,\Sigma,\mu)$ 和任意 $1\le p\le\infty$，$\textcolor{green}{L^p(\mu)}$ 是 Banach 空间。

**证明思路（$1\le p<\infty$ 的完整主干）**  
设 $([f_n])$ 是 $L^p$ 中的 Cauchy 列。对每个 $n$ 选定代表元 $f_n$（为可数多个等价类各选代表元，用可数选择 $\mathrm{AC}_\omega$，记入附录 B）。取子列 $n_1<n_2<\cdots$ 使 $\|[f_{n_{k+1}}]-[f_{n_k}]\|_p<2^{-k}$（每次取满足条件的最小下标，这一步不用额外 AC）。以下按所选代表元计算，令
$$
g=|f_{n_1}|+\sum_{k=1}^\infty|f_{n_{k+1}}-f_{n_k}|.
$$
对有限部分和用 Minkowski 再取极限（单调收敛），
$$
\|g\|_p\le\|f_{n_1}\|_p+\sum_{k=1}^\infty2^{-k}<\infty,
$$
故 $g(x)<\infty$ a.e.。在 $g(x)<\infty$ 处，级数 $f_{n_1}(x)+\sum_k(f_{n_{k+1}}(x)-f_{n_k}(x))$ 绝对收敛，令其和为 $f(x)$，例外零测集上令 $f=0$，则 $f$ 可测且 $f_{n_k}\to f$ a.e.。对固定 $k$ 用 Fatou 引理：
$$
\int|f_{n_k}-f|^p\,d\mu
\le\liminf_{j\to\infty}\|[f_{n_k}]-[f_{n_j}]\|_p^p.
$$
子列 Cauchy，故右边随 $k\to\infty$ 趋于 $0$；于是 $f_{n_k}-f\in L^p$，从而 $f\in L^p$，且 $\|[f_{n_k}]-[f]\|_p\to0$。最后用三角不等式把子列收敛传回原序列：给定 $\varepsilon>0$，取 $K$ 使 $n,m\ge K$ 时 $\|f_n-f_m\|_p<\varepsilon$，再取 $k$ 使 $n_k\ge K$ 且 $\|f_{n_k}-f\|_p<\varepsilon$，则 $n\ge K$ 时 $\|f_n-f\|_p<2\varepsilon$。故 $L^p$ 完备。  
$p=\infty$ 时把“一致小”换成“在某个零测集外一致小”，把可数个零测集并掉再取极限，论证平行。$\square$

> [!NOTE] 逻辑账本
> 本节在 ZFC 经典分析（LEM）中工作。Riesz–Fischer 用到单调收敛与 Fatou 引理（一年级测度与积分）；取子列选最小下标不用 AC，但在 Riesz–Fischer 证明中为可数多个 $L^p$ 等价类各选代表元用了可数选择 $\mathrm{AC}_\omega$（记入附录 B）。$C(K)$ 有界性与有限维范数等价用 Heine–Borel（9.1 节已记账）。Zorn 引理（AC）要到 9.4、9.5 节才使用并记入附录 B。

## 不完备的例子：$(c_{00},\|\cdot\|_\infty)$

令 $c_{00}=\{x=(x_n)\in\mathbb F^{\mathbb N}:\text{存在 }N,\ n>N\Rightarrow x_n=0\}$，即有限支撑序列空间，配 $\|x\|_\infty=\sup_n|x_n|$。

**命题 9.2.10（$c_{00}$ 配 $\|\cdot\|_\infty$ 不完备）**  
$\textcolor{red}{(c_{00},\|\cdot\|_\infty)}$ 不是 Banach 空间。

**证明**  
对 $k\ge1$，令 $x^{(k)}=(1,\frac12,\dots,\frac1k,0,\dots)\in c_{00}$。当 $m>k$ 时，
$$
\|x^{(m)}-x^{(k)}\|_\infty=\frac1{k+1}\to0,
$$
所以 $(x^{(k)})$ 是 Cauchy 列。若它在 $c_{00}$ 中收敛到 $y=(y_n)$，则对每个固定 $n$，$|x_n^{(k)}-y_n|\le\|x^{(k)}-y\|_\infty\to0$；当 $k\ge n$ 时 $x_n^{(k)}=1/n$，故 $y_n=1/n$ 对所有 $n$ 成立，与 $y\in c_{00}$（最终为 $0$）矛盾。因此该 Cauchy 列在 $c_{00}$ 中无极限。$\square$

$c_{00}$ 的完备化是 $c_0=\{x:\lim_n x_n=0\}$ 配 $\|\cdot\|_\infty$；$c_{00}$ 在 $c_0$ 中稠密，例如上面的极限点 $x=(1/n)$ 就是补进来的点。

## 动手试试

1. 证明范数映射 $x\mapsto\|x\|$ 连续，并写出所用的反三角不等式。
2. 证明 $\ell^1\subseteq\ell^2\subseteq\ell^\infty$，且 $x\in\ell^1$ 时 $\|x\|_\infty\le\|x\|_2\le\|x\|_1$；举例说明 $\ell^2\not\subseteq\ell^1$。
3. 证明 $c_0$ 配 $\|\cdot\|_\infty$ 是 Banach 空间，并证明 $c_{00}$ 在 $c_0$ 中稠密。

> [!SUCCESS]- 答案与提示
> 1. 由 $\|x\|=\|(x-y)+y\|\le\|x-y\|+\|y\|$ 得 $\|x\|-\|y\|\le\|x-y\|$；交换 $x,y$ 得 $\|y\|-\|x\|\le\|x-y\|$，故 $\bigl|\|x\|-\|y\|\bigr|\le\|x-y\|$。给定 $\varepsilon>0$ 取 $\delta=\varepsilon$，则 $\|x-y\|<\delta$ 时 $\bigl|\|x\|-\|y\|\bigr|<\varepsilon$，连续。
> 2. 若 $x\in\ell^2$，则 $\sum|x_n|^2<\infty$，故 $|x_n|\to0$，序列有界，即 $x\in\ell^\infty$；且 $\|x\|_\infty^2\le\sum|x_n|^2=\|x\|_2^2$。若 $x\in\ell^1$，同理 $x\in\ell^\infty$，并且
>    $$
>    \|x\|_2^2=\sum|x_n|^2\le\|x\|_\infty\sum|x_n|=\|x\|_\infty\|x\|_1\le\|x\|_1^2,
>    $$
>    所以 $\|x\|_2\le\|x\|_1$；又 $\|x\|_\infty\le\|x\|_2$。取 $x_n=1/n$，则 $\sum1/n^2<\infty$ 而 $\sum1/n$ 发散，所以 $x\in\ell^2\setminus\ell^1$。
> 3. $c_0$ 是 $\ell^\infty$ 的子空间。若 $x^{(k)}\in c_0$ 且 $x^{(k)}\to x$ 于 $\ell^\infty$，给定 $\varepsilon>0$ 取 $k$ 使 $\|x^{(k)}-x\|_\infty<\varepsilon/2$，再取 $N$ 使 $n>N$ 时 $|x_n^{(k)}|<\varepsilon/2$，则 $n>N$ 时 $|x_n|\le|x_n-x_n^{(k)}|+|x_n^{(k)}|<\varepsilon$，故 $x\in c_0$。所以 $c_0$ 是 Banach 空间 $\ell^\infty$ 的闭子空间，因而完备：$c_0$ 中的 Cauchy 列在 $\ell^\infty$ 中收敛，极限由闭性仍在 $c_0$ 中。  
>    稠密性：任取 $x\in c_0$ 与 $\varepsilon>0$，取 $N$ 使 $n>N$ 时 $|x_n|<\varepsilon$，令 $y=(x_1,\dots,x_N,0,\dots)\in c_{00}$，则 $\|x-y\|_\infty\le\varepsilon$，故 $c_{00}$ 在 $c_0$ 中稠密。
