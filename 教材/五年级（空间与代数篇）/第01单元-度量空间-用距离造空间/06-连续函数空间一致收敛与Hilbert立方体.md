# 1.6 连续函数空间与一致收敛；Hilbert 立方体

小朋友，前面我们研究的是“点”的空间。可数学里还有一类主角：函数。给定度量空间 $X,Y$，把所有连续函数 $f:X\to Y$ 收集起来，能不能也给它装上一把尺子，让它自己变成一个度量空间？能。量两个函数有多不一样，就看它们“最不像的地方差多少”，这叫上确界度量。它管出来的收敛叫一致收敛，比逐点收敛强得多。最后我们去一个无穷维的紧致小盒子——Hilbert 立方体 $[0,1]^{\mathbb N}$——逛逛。

## 连续函数空间与上确界度量

**定义 1.6.1（有界函数与 $C_b(X,Y)$）**  
设 $(X,d_X)$、$(Y,d_Y)$ 是度量空间，$f:X\to Y$。称 $f$ $\textcolor{blue}{\text{有界}}$，如果它的像 $f(X)$ 在 $Y$ 中有界，即存在 $y_0\in Y$ 和 $M>0$ 使 $d_Y(f(x),y_0)\le M$ 对所有 $x\in X$ 成立（等价地 $\operatorname{diam} f(X)<\infty$）。用
$$
C_b(X,Y)=\{f:X\to Y:\ f\text{ 连续且有界}\}
$$
记有界连续函数的集合。若 $X$ 紧致、$Y=\mathbb R$，连续函数一定有界：$X=\bigcup_{n\ge1}f^{-1}((-n,n))$ 是开覆盖，紧致性给出有限子覆盖，从而 $|f(x)|<N$ 对某个 $N$ 成立；所以此时 $C_b(X,\mathbb R)=C(X,\mathbb R)$ 就是全部连续函数。以下默认 $X\ne\varnothing$（$X=\varnothing$ 时只有一个空函数，一切平凡）。

**定义 1.6.2（上确界度量）**  
在 $C_b(X,Y)$ 上定义（$Y=\mathbb R$ 时这就是例 1.1.5 的有界函数空间度量，这里允许值域是一般度量空间）
$$
\textcolor{blue}{d_\infty(f,g)=\sup_{x\in X}d_Y\bigl(f(x),g(x)\bigr)}.
$$
先检查它有限：若 $C_b(X,Y)$ 非空则 $Y\ne\varnothing$，任取一个 $y_0\in Y$。由 $f,g$ 有界，存在常数 $M_f,M_g$ 使 $d_Y(f(x),y_0)\le M_f$、$d_Y(g(x),y_0)\le M_g$ 对所有 $x$ 成立（若原来的有界性以别的点为中心，用三角不等式换到这个公共参照点并增大常数即可）。于是由三角不等式
$$
d_Y(f(x),g(x))\le d_Y(f(x),y_0)+d_Y(y_0,g(x))\le M_f+M_g,
$$
所以上确界是有限实数。再检查三条度量公理：

1. **正定：** $d_\infty(f,g)\ge0$；若 $d_\infty(f,g)=0$，则每个 $x$ 都有 $d_Y(f(x),g(x))=0$，故 $f(x)=g(x)$，函数逐点相同即 $f=g$；反之 $f=g$ 时 $d_\infty(f,g)=0$。
2. **对称：** $d_Y(f(x),g(x))=d_Y(g(x),f(x))$，取上确界不变。
3. **三角不等式：** 对每个 $x\in X$，$d_Y(f(x),h(x))\le d_Y(f(x),g(x))+d_Y(g(x),h(x))\le d_\infty(f,g)+d_\infty(g,h)$；右边与 $x$ 无关，取左边对 $x$ 的上确界得 $d_\infty(f,h)\le d_\infty(f,g)+d_\infty(g,h)$。

所以 $(C_b(X,Y),d_\infty)$ 是度量空间。当 $Y=\mathbb R$ 时，$d_\infty(f,g)=\sup_x|f(x)-g(x)|$，并记 $\|f\|_\infty=\sup_x|f(x)|$；特别地，$C([0,1],\mathbb R)$ 配上 $d_\infty$ 是这本册子后面反复出现的函数空间（第 9 单元会看到它还是 Banach 空间）。

## 一致收敛：整条函数一起靠近

**定义 1.6.3（一致收敛）**  
设 $f_n,f\in C_b(X,Y)$（或更一般地取值于度量空间 $Y$ 的函数）。称 $f_n$ $\textcolor{blue}{\text{一致收敛}}$到 $f$，记 $f_n\rightrightarrows f$，如果
$$
\forall\varepsilon>0\ \exists N\ \forall n\ge N\ \forall x\in X,\qquad
d_Y\bigl(f_n(x),f(x)\bigr)<\varepsilon.
$$
在 $C_b(X,Y)$ 中，这与“$d_\infty(f_n,f)\to0$”完全等价：若 $d_\infty(f_n,f)<\varepsilon$，则所有 $x$ 的误差都小于 $\varepsilon$；反过来若对所有 $x$ 有误差 $<\varepsilon$，则 $d_\infty(f_n,f)\le\varepsilon$，把 $\varepsilon$ 换成 $\varepsilon/2$ 即得 $d_\infty(f_n,f)\to0$。与之对比，**逐点收敛**只要求对每个固定的 $x$，数列 $f_n(x)\to f(x)$；量词顺序是 $\forall x\,\forall\varepsilon\,\exists N$，$N$ 可以随 $x$ 变。

**定理 1.6.4（一致极限保持连续）**  
设 $f_n:X\to Y$ 连续，且 $f_n\rightrightarrows f$。则 $f$ 连续。

**证明。** 任取 $x_0\in X$ 和 $\varepsilon>0$。由一致收敛，存在 $N$ 使
$$
d_Y(f_N(x),f(x))<\frac{\varepsilon}{3}\qquad(\forall x\in X).
$$
$f_N$ 在 $x_0$ 连续，故存在 $\delta>0$ 使 $d_X(x,x_0)<\delta$ 时 $d_Y(f_N(x),f_N(x_0))<\varepsilon/3$。于是当 $d_X(x,x_0)<\delta$ 时，
$$
d_Y(f(x),f(x_0))
\le d_Y(f(x),f_N(x))+d_Y(f_N(x),f_N(x_0))+d_Y(f_N(x_0),f(x_0))
<\frac{\varepsilon}{3}+\frac{\varepsilon}{3}+\frac{\varepsilon}{3}=\varepsilon.
$$
所以 $f$ 在 $x_0$ 连续；$x_0$ 任意。$\square$

**定理 1.6.5（$C_b(X,Y)$ 的完备性）**  
若 $(Y,d_Y)$ 完备，则 $(C_b(X,Y),d_\infty)$ 完备。

**证明。** 设 $(f_n)$ 是 $C_b(X,Y)$ 中的柯西列。任给 $\varepsilon>0$，取 $N$ 使 $m,n\ge N$ 时 $d_\infty(f_m,f_n)<\varepsilon/2$，即对所有 $x\in X$ 有 $d_Y(f_m(x),f_n(x))<\varepsilon/2$。固定 $x$，数列 $(f_n(x))$ 是 $Y$ 中的柯西列，由 $Y$ 完备，它收敛；记极限为 $f(x)$。这样定义了函数 $f:X\to Y$。对 $m\ge N$ 和任意 $x$，令 $n\to\infty$ 得
$$
d_Y(f_m(x),f(x))\le\frac{\varepsilon}{2}<\varepsilon,
$$
所以 $f_m\rightrightarrows f$。再由 $f$ 有界：取 $\varepsilon=2$，上面的估计给出某个 $N$ 使 $d_\infty(f_N,f)\le1$，而 $f_N$ 有界，由三角不等式 $f$ 有界。最后，每个 $f_m$ 连续，由定理 1.6.4，$f$ 连续，故 $f\in C_b(X,Y)$。因此 $f_n\to f$ 在 $d_\infty$ 下成立。这个证明不用选择公理：每个 $x$ 处的极限由 $Y$ 中极限唯一性确定，$\varepsilon/2$ 估计逐点进行（度量的完备性按 ZFC 地基提供）。$\square$

> [!WARNING] 逐点收敛不够好
> 逐点极限可能不连续，也可能不保持别的性质。两个标准反例：
> - $f_n(x)=x^n$ 在 $[0,1]$ 上逐点收敛到 $f$：$x<1$ 时 $f(x)=0$，而 $f(1)=1$。极限不连续，所以不可能一致收敛（否则由定理 1.6.4 极限应连续）。
> - $f_n(x)=n x(1-x)^n$ 在 $[0,1]$ 上每个 $f_n$ 连续，逐点极限是连续函数 $0$，但并不一致收敛：$f_n$ 在 $x=\frac1{n+1}$ 处取最大值 $\bigl(\frac n{n+1}\bigr)^{n+1}\to e^{-1}$，所以 $\|f_n-0\|_\infty\to e^{-1}\ne0$。
>
> 经验：**逐点收敛只看每一点自己的速度；一致收敛要求所有点同时达到精度。**

```mermaid
flowchart LR
  A["f_n → f 一致收敛"] -->|"定理 1.6.4"| B["f 连续（若 f_n 连续）"]
  A -->|"Y 完备 + 柯西列"| C["极限仍在 C_b(X,Y)"]
  D["f_n → f 逐点收敛"] -.->|"反例 x^n, n x(1-x)^n"| E["极限可不连续 / 可不一致"]
  style A fill:#dcfce7,stroke:#16a34a
  style D fill:#fee2e2,stroke:#dc2626
```

## Hilbert 立方体 $[0,1]^{\mathbb N}$

**定义 1.6.6（Hilbert 立方体与它的度量）**  
令
$$
Q=[0,1]^{\mathbb N}=\bigl\{(x_1,x_2,\dots):\ x_n\in[0,1]\ \text{对所有 }n\ge1\bigr\}
$$
（这里的 $[0,1]$ 取通常度量），定义
$$
\textcolor{blue}{d(x,y)=\sum_{n=1}^{\infty}2^{-n}|x_n-y_n|}.
$$
因为 $|x_n-y_n|\le1$，级数被几何级数 $\sum 2^{-n}=1$ 控制，所以它收敛，且 $0\le d(x,y)\le1$：整个 $Q$ 的直径不超过 $1$，是“有界得不能再有界”的空间。

先逐条检查 $d$ 是度量：

- **正定：** 每项非负；若 $d(x,y)=0$，则每个 $2^{-n}|x_n-y_n|=0$，故 $x_n=y_n$ 对所有 $n$ 成立，$x=y$；反之 $x=y$ 时 $d=0$。
- **对称：** $|x_n-y_n|=|y_n-x_n|$。
- **三角不等式：** 对每个 $n$ 有 $|x_n-z_n|\le|x_n-y_n|+|y_n-z_n|$，同乘 $2^{-n}$ 后对 $n$ 求和（两个收敛的非负级数，逐项不等式在取部分和后取极限仍成立）：
  $$
  d(x,z)\le\sum_{n=1}^\infty2^{-n}\bigl(|x_n-y_n|+|y_n-z_n|\bigr)=d(x,y)+d(y,z).
  $$

$Q$ 上的坐标投影 $p_k:Q\to[0,1]$，$p_k(x)=x_k$，满足
$$
|p_k(x)-p_k(y)|=|x_k-y_k|\le2^k\,d(x,y),
$$
所以 $p_k$ 是 $2^k$-Lipschitz 的，连续。事实上，$d$ 诱导的拓扑正好是乘积拓扑：一方面，给定 $x$ 和 $\varepsilon>0$，选 $N$ 使 $2^{-N}<\varepsilon/2$，只要前 $N$ 个坐标满足 $|y_n-x_n|<\varepsilon/2$，就有
$$
d(x,y)\le\sum_{n=1}^N2^{-n}\frac{\varepsilon}{2}+\sum_{n>N}2^{-n}
<\frac{\varepsilon}{2}+2^{-N}<\varepsilon;
$$
另一方面，只限制有限个坐标 $|y_{n_j}-x_{n_j}|<\delta_j$ 的乘积开集包含一个 $d$-球：取 $r=\min_j\delta_j2^{-n_j}$，若 $d(x,y)<r$，则 $|y_{n_j}-x_{n_j}|\le2^{n_j}d(x,y)<\delta_j$。第 2 单元讲乘积拓扑时会再正式对一次表。

**定理 1.6.7（Hilbert 立方体紧致）**  
$Q=[0,1]^{\mathbb N}$ 配上上述度量 $d$ 是紧致度量空间。它完备、全有界、列紧，且不是离散空间。

**证明（直接做，不用 Tychonoff 定理，也不用选择公理）。** 分三步。

**第一步：每个序列有收敛子列。** 先看一个坐标上的实数列 $(a^{(k)})\subseteq[0,1]$。用二分法取子列：令 $I_0=[0,1]$。设闭区间 $I_m=[u_m,v_m]$ 中出现了序列的无穷多项（即有无限多个下标 $k$ 使 $a^{(k)}\in I_m$）。把 $I_m$ 从中点分成左右两半；两半中至少有一半含无穷多项（若两边都只含有限多项，它们的并 $I_m$ 也只含有限多项，矛盾）。若左半含无穷多项就取左半，否则取右半，记为 $I_{m+1}$。再令 $n_m$ 为大于 $n_{m-1}$（约定 $n_{-1}=0$）且满足 $a^{(n_m)}\in I_m$ 的最小下标（这样的下标存在，因为 $I_m$ 含无穷多项；自然数集有最小元）。于是 $j,k\ge m$ 时 $|a^{(n_j)}-a^{(n_k)}|\le|I_m|=2^{-m}$，故 $(a^{(n_m)})$ 是柯西列，由 $[0,1]$ 完备收敛。注意这里每次“取左还是取右”“取最小下标”都是唯一规定的，只用排中律分辨“左半是否含无穷多项”，没有用到选择公理。

现在回到 $Q$ 中的序列 $(x^{(k)})$，$x^{(k)}=(x_1^{(k)},x_2^{(k)},\dots)$。递归定义严格递增的抽取映射 $\varphi_m:\mathbb N\to\mathbb N$（下标从 $1$ 起）：$\varphi_0(n)=n$；已知 $\varphi_{m-1}$，把第一步的二分法用到第 $m$ 个坐标的序列 $\bigl(x_m^{(\varphi_{m-1}(n))}\bigr)_{n\ge1}$ 上，得到严格递增的 $\psi_m$ 使 $\bigl(x_m^{(\varphi_{m-1}(\psi_m(n)))}\bigr)_n$ 收敛，令 $\varphi_m=\varphi_{m-1}\circ\psi_m$。对角线 $y^{(j)}=x^{(\varphi_j(j))}$，$j=1,2,\dots$。由于 $\varphi_{j+1}(j+1)=\varphi_j(\psi_{j+1}(j+1))\ge\varphi_j(j+1)>\varphi_j(j)$，序列 $(y^{(j)})$ 是 $(x^{(k)})$ 的子列。固定坐标 $m$；当 $j\ge m$ 时，$\varphi_j$ 是 $\varphi_m$ 的子列，且对角线选出的位置随 $j$ 趋于无穷，所以 $y_m^{(j)}$ 是收敛列 $\bigl(x_m^{(\varphi_m(n))}\bigr)_n$ 的尾部子列，因而收敛。记
$$
y_m=\lim_{j\to\infty}y_m^{(j)}\in[0,1],\qquad y=(y_1,y_2,\dots)\in Q.
$$
**第二步：逐坐标收敛推出 $d$-收敛。** 给定 $\varepsilon>0$，取 $N$ 使 $2^{-N}<\varepsilon/2$。对前 $N$ 个坐标分别取 $J_m$ 使 $j\ge J_m$ 时 $|y_m^{(j)}-y_m|<\varepsilon/2$；令 $J=\max_{1\le m\le N}J_m$（有限个数取最大，不用选择）。当 $j\ge J$ 时，
$$
d(y^{(j)},y)
\le\sum_{m=1}^N2^{-m}\frac{\varepsilon}{2}+\sum_{m>N}2^{-m}
<\frac{\varepsilon}{2}+2^{-N}<\varepsilon.
$$
所以 $y^{(j)}\to y$。于是 $Q$ 列紧。

**第三步：完备与全有界，从而紧致。** 完备性：若 $(x^{(k)})$ 是 $Q$ 中的柯西列，对每个坐标 $m$，由 $|x_m^{(p)}-x_m^{(q)}|\le2^m d(x^{(p)},x^{(q)})$ 知 $(x_m^{(k)})_k$ 是 $[0,1]$ 中的柯西列，收敛到 $x_m\in[0,1]$，定义 $x=(x_m)\in Q$；再用第二步同样的“切尾”估计（前 $N$ 个坐标先靠近、尾项用 $2^{-N}$ 控制）得 $d(x^{(k)},x)\to0$。全有界性：给定 $\varepsilon>0$，取 $N$ 使 $2^{-N}<\varepsilon/2$，取正整数 $M$ 使 $1/M<\varepsilon/2$；令
$$
F=\bigl\{(k_1/M,\dots,k_N/M,0,0,\dots):0\le k_i\le M\bigr\}.
$$
这是有限集。任意 $x\in Q$，前 $N$ 个坐标各找一个 $k_i/M$ 使 $|x_i-k_i/M|\le1/(2M)<1/M$，以这个 $F$ 中的点为 $y$，则
$$
d(x,y)\le\sum_{i=1}^N2^{-i}\frac1M+\sum_{i>N}2^{-i}
\le\frac1M+2^{-N}<\varepsilon.
$$
所以这个 $F$ 是有限 $\varepsilon$-网，$Q$ 全有界。完备且全有界，由定理 1.5.5 得 $Q$ 紧致（定理 1.5.5 的 $(3)\Rightarrow(1)$ 里选有限网的一步，在这里网 $F$ 已由公式显式给出，所以不需要再选）。$Q$ 不是离散的，因为给定 $x$ 和 $\varepsilon>0$，取 $n$ 使 $2^{-n}<\varepsilon$，把 $x$ 的第 $n$ 位换成 $[0,1]$ 中另一个值（例如 $x_n\ne0$ 时换成 $0$，$x_n=0$ 时换成 $1$）得 $x'\ne x$，且 $d(x,x')=2^{-n}|x_n-x'_n|\le2^{-n}<\varepsilon$，所以 $\{x\}$ 不是开集，$Q$ 不是离散空间。$\square$

> [!IMPORTANT] Hilbert 立方体的逻辑账本
> - 上面的对角线证明：每一步都按“左半含无穷多项就取左，否则取右”“取最小下标”规定，只用排中律 LEM 和自然数递归，**不需要 AC 或 DC**。
> - 完备性与全有界性的估计只用到有限取最大和显式网格；最后一步用定理 1.5.5 的 $(3)\Rightarrow(1)$ 时，有限网已显式给出，也不必再用 AC$_\omega$。
> - 若走另一条路：$[0,1]$ 紧致（Heine–Borel），再用“任意乘积的紧致空间紧致”的 **Tychonoff 定理**，那么要记 **选择公理 AC**；Tychonoff 定理与 AC 的关系在第 3.2 节展开，账本先记在附录 B。
> - 注意：上面“不用选择”是在本册的 ZFC 实数完备性基础上说的；若从更弱的集合论地基（ZF）逐条重建实数与 $[0,1]$ 的完备性，还要另记实数逼近所需的选择原则。

> [!NOTE] Hilbert 立方体为什么重要
> $Q$ 是有界、紧致、无限维的度量空间，$\mathbb R^n$ 的“闭有界”在这里靠的是无穷多个坐标的一起挤压，而不是一个有限维盒子。后面会看到，许多紧致度量空间都能嵌入 $Q$；它就像一个万能的紧致小盒子（这里只先预告，不展开证明）。

## 动手试试

1. 在 $C([0,1],\mathbb R)$ 配 $d_\infty$ 中，计算：
   (a) $d_\infty(x^n,0)$ 与 $d_\infty(x^n,x^{2n})$（$n\ge1$）；
   (b) 序列 $f_n(x)=x^n$ 在 $d_\infty$ 下收敛吗？若收敛，极限函数是谁？
2. 判断下列函数列在指定区间上是否一致收敛，并证明：
   (a) $f_n(x)=x^n$ 在 $[0,1]$ 上；
   (b) $f_n(x)=x/n$ 在 $[0,1]$ 上，以及在 $\mathbb R$ 上；
   (c) $f_n(x)=\dfrac{x}{1+nx}$ 在 $[0,\infty)$ 上；
   (d) $f_n(x)=n x(1-x)^n$ 在 $[0,1]$ 上。
3. 把定理 1.6.4（一致极限保持连续）的证明补全成自己的话：写出每处 $\varepsilon/3$ 从哪来、为什么 $N$ 不依赖 $x$。
4. Hilbert 立方体 $Q$ 中，记 $e^{(k)}$ 为第 $k$ 位是 $1$、其余为 $0$ 的点。
   (a) 计算 $d(e^{(1)},e^{(2)})$；
   (b) 令 $z^{(k)}$ 为前 $k$ 位都是 $1$、其余为 $0$ 的点，证明 $z^{(k)}\to(1,1,1,\dots)$ 于 $Q$，并求 $d(z^{(k)},(1,1,\dots))$；
   (c) 证明坐标投影 $p_m:Q\to[0,1]$ 是 $2^m$-Lipschitz 的；
   (d) 说明为什么 $Q$ 是有界的、紧致的，而且不是离散空间。
5. 逻辑账本：Hilbert 立方体紧致性的对角线证明用到哪些逻辑原则？如果改用 Tychonoff 定理，账本上要多记什么？定理 1.6.5 证明中哪一步用到了 $Y$ 的完备性？

> [!SUCCESS]- 答案与提示
> 1. (a) $d_\infty(x^n,0)=\sup_{x\in[0,1]}|x^n|=1$（在 $x=1$ 取到）；$d_\infty(x^n,x^{2n})=\sup_{x\in[0,1]}x^n(1-x^n)$。令 $t=x^n\in[0,1]$，$t(1-t)\le1/4$，等号在 $t=1/2$，即 $x=2^{-1/n}\in[0,1]$，所以最大值为 $1/4$。  
>    (b) 不收敛于 $C([0,1],\mathbb R)$ 中任何函数。若一致收敛到某个连续 $f$，则必逐点收敛到同一个 $f$；但逐点极限是 $f_0(x)=0\ (0\le x<1)$、$f_0(1)=1$，它不连续，矛盾（一致极限应连续）。
> 2. (a) 不一致收敛。逐点极限为 $f(x)=0\ (x<1)$、$f(1)=1$，不连续；若一致收敛，由定理 1.6.4 极限应连续，矛盾。也可取 $x_n=(1/2)^{1/n}$ 得 $|f_n(x_n)-f(x_n)|=1/2$ 不趋于 0。  
>    (b) 在 $[0,1]$ 上一致收敛到 $0$：$\sup_{[0,1]}|x/n|=1/n\to0$。在 $\mathbb R$ 上逐点收敛到 $0$ 但不一致：取 $x_n=n$，则 $|f_n(x_n)-0|=1$ 不趋于 $0$（而且 $f_n$ 在 $\mathbb R$ 上无界，本来就不属于 $C_b(\mathbb R,\mathbb R)$）。  
>    (c) 一致收敛到 $0$。对 $x\ge0$，$0\le\frac{x}{1+nx}<\frac{x}{nx}=\frac1n$（$x>0$），且 $x=0$ 时为 $0$，故 $\sup_{x\ge0}f_n(x)\le1/n\to0$（事实上上确界 $1/n$ 不取到，在 $x\to\infty$ 趋近）。  
>    (d) 不一致收敛。逐点极限为 $0$（对固定 $x\in[0,1)$，$n(1-x)^n\to0$；$x=1$ 时为 0）。求导或令 $t=nx$： $f_n$ 在 $x=\frac1{n+1}$ 取最大值
>    $$
>    f_n\Bigl(\frac1{n+1}\Bigr)=\frac{n}{n+1}\Bigl(\frac n{n+1}\Bigr)^n=\Bigl(\frac n{n+1}\Bigr)^{n+1}\longrightarrow e^{-1}\ne0,
>    $$
>    所以 $\|f_n\|_\infty\to e^{-1}$，不一致收敛到 0。
> 3. 要点：由 $f_n\rightrightarrows f$，对 $\varepsilon/3$ 取 $N$，使 $n\ge N$ 时 **所有** $x$ 都满足 $d_Y(f_n(x),f(x))<\varepsilon/3$，所以 $N$ 与 $x$ 无关；固定 $x_0$，$f_N$ 在 $x_0$ 连续给出只依赖 $x_0,\varepsilon$ 的 $\delta$；估计
>    $$
>    d_Y(f(x),f(x_0))\le d_Y(f(x),f_N(x))+d_Y(f_N(x),f_N(x_0))+d_Y(f_N(x_0),f(x_0)).
>    $$
>    第一项和第三项由一致收敛压到 $\varepsilon/3$（第三项对所有 $x_0$ 成立，因为一致收敛），中间项由 $f_N$ 的连续性压到 $\varepsilon/3$。所以 $f$ 在 $x_0$ 连续。
> 4. (a) $d(e^{(1)},e^{(2)})=2^{-1}\cdot1+2^{-2}\cdot1=1/2+1/4=3/4$。  
>    (b) $d(z^{(k)},(1,1,\dots))=\sum_{m>k}2^{-m}=2^{-k}\to0$，所以收敛（注意 $(1,1,\dots)\in Q$）。  
>    (c) $|p_m(x)-p_m(y)|=|x_m-y_m|\le2^m\sum_{n\ge1}2^{-n}|x_n-y_n|=2^m d(x,y)$，这里用了第 $m$ 项非负且不超过整个和。  
>    (d) 有界：$d(x,y)\le\sum2^{-n}=1$；紧致：定理 1.6.7；不离散：对任意 $x$ 和 $\varepsilon>0$，取 $n$ 足够大使 $2^{-n}<\varepsilon$，把第 $n$ 位换成 $[0,1]$ 中另一个值（$x_n\ne0$ 时换成 $0$，$x_n=0$ 时换成 $1$）得到 $y\ne x$ 且 $d(x,y)\le2^{-n}<\varepsilon$，所以任何以 $x$ 为心的球都含别的点，$\{x\}$ 不是开集，空间不是离散的。
> 5. 对角线证明用排中律 LEM 和自然数递归（二分时判断哪一半含无穷多项、取最小下标），不用 AC/DC；完备性、全有界性用有限取最大与显式网格。若改用 Tychonoff 定理（$[0,1]$ 紧致，任意乘积紧致），要在账本上记选择公理 AC，具体对应第 3.2 节。定理 1.6.5 中，“固定 $x$，数列 $(f_n(x))$ 是 $Y$ 中的柯西列，从而有极限”这一步用到了 $Y$ 的完备性；若 $Y$ 不完备，$f_n$ 可能在 $C_b(X,Y)$ 中柯西但没有极限函数。
