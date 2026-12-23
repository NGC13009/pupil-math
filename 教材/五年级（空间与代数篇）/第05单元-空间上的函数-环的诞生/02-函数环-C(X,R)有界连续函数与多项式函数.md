# 5.2 函数环：$C(X,\mathbb R)$、有界连续函数、多项式函数，逐点加法与乘法

小朋友，给你一个空间 $X$，把所有连续函数 $f:X\to\mathbb R$ 放进一个口袋。口袋里任意拿两个函数 $f,g$，你可以**逐点**把它们加起来、乘起来：
$$(f+g)(x)=f(x)+g(x),\qquad (fg)(x)=f(x)g(x).$$
这就像两台机器并排工作：在每一点 $x$，先各自算出实数，再在 $\mathbb R$ 里做加法或乘法。我们要问：加出来、乘出来的函数还连续吗？单位是谁？会不会有零因子？多项式函数又在这个大口袋里占什么位置？

答案是：$C(X,\mathbb R)$ 是一个交换环；它的单位恰好是“处处不为零”的连续函数；在 $[0,1]$ 上它可以有零因子；多项式函数组成它的一个子环，但通常只是很小的一部分。

## 逐点运算与 $C(X,\mathbb R)$ 是交换环

设 $X$ 是拓扑空间，$\mathbb R$ 取通常的度量拓扑。记
$$
C(X,\mathbb R)=\{f:X\to\mathbb R:f\text{ 连续}\}.
$$
在 $C(X,\mathbb R)$ 上定义逐点运算：
$$(f+g)(x)=f(x)+g(x),\quad (fg)(x)=f(x)g(x),\quad (-f)(x)=-f(x),$$
并定义零函数 $0(x)=0$ 与常值一函数 $1(x)=1$。注意：这里的 $0$ 和 $1$ 是**函数**，不是实数。

要证明这些运算不跑出口袋，关键是下面的引理。

**引理 5.2.1（实数加法和乘法是连续映射）**  
映射
$$
A:\mathbb R^2\to\mathbb R,\ (u,v)\mapsto u+v;\qquad
M:\mathbb R^2\to\mathbb R,\ (u,v)\mapsto uv
$$
都连续。

**证明**  
在 $\mathbb R^2$ 上取度量 $d_\infty((u,v),(u_0,v_0))=\max\{|u-u_0|,|v-v_0|\}$，它诱导 $\mathbb R^2$ 的通常拓扑（与积拓扑一致）。

对 $A$：给定 $(u_0,v_0)$ 和 $\varepsilon>0$。取 $\delta=\varepsilon/2$。若 $d_\infty((u,v),(u_0,v_0))<\delta$，则
$$|u+v-(u_0+v_0)|\le|u-u_0|+|v-v_0|<\delta+\delta=\varepsilon,$$
所以 $A$ 连续。

对 $M$：给定 $(u_0,v_0)$ 和 $\varepsilon>0$。取
$$\eta=\min\left\{1,\frac{\varepsilon}{2(|u_0|+|v_0|+1)}\right\}>0.$$
若 $|u-u_0|<\eta$、$|v-v_0|<\eta$，则 $|v|\le|v_0|+|v-v_0|<|v_0|+1$（因为 $\eta\le1$），于是
$$|uv-u_0v_0|=|(u-u_0)v+u_0(v-v_0)|\le|u-u_0||v|+|u_0||v-v_0|$$
$$<\eta(|v_0|+1)+|u_0|\eta=\eta(|u_0|+|v_0|+1)\le\frac{\varepsilon}{2}<\varepsilon.$$
所以 $M$ 连续。$\square$

**定理 5.2.2（$C(X,\mathbb R)$ 是交换环）**  
按逐点运算，$C(X,\mathbb R)$ 是交换环。若 $X\ne\varnothing$，则它是非零环；若 $X=\varnothing$，它只有一个空函数，是零环。

**证明**  
先看运算封闭。设 $f,g\in C(X,\mathbb R)$。由积空间的通用性质（第 2.4 节），映射
$$F:X\to\mathbb R^2,\qquad F(x)=(f(x),g(x))$$
连续，因为两个坐标分量 $f,g$ 都连续。于是
$$f+g=A\circ F:X\to\mathbb R,\qquad fg=M\circ F:X\to\mathbb R$$
都是连续映射的复合，故连续。零函数、常值一函数及常值 $-1$ 函数都是常值映射，连续。若 $f$ 连续，则 $-f=(-1)\cdot f$，其中 $-1$ 看作常值函数；上面已证两个连续函数的乘积连续，所以 $-f$ 连续。因此逐点运算确实在 $C(X,\mathbb R)$ 内封闭。

再逐条验证环公理。两个函数相等，当且仅当它们在每一点的值相等。对任意 $x\in X$，由 $\mathbb R$ 是交换环，有
$$((f+g)+h)(x)=(f(x)+g(x))+h(x)=f(x)+(g(x)+h(x))=(f+(g+h))(x),$$
$$(f+g)(x)=f(x)+g(x)=g(x)+f(x)=(g+f)(x),$$
$$((fg)h)(x)=(f(x)g(x))h(x)=f(x)(g(x)h(x))=(f(gh))(x),$$
$$(f(g+h))(x)=f(x)(g(x)+h(x))=f(x)g(x)+f(x)h(x)=(fg+fh)(x),$$
$$((f+g)h)(x)=(f(x)+g(x))h(x)=f(x)h(x)+g(x)h(x)=(fh+gh)(x),$$
$$(f+0)(x)=f(x)+0=f(x),\quad (f+(-f))(x)=f(x)-f(x)=0,$$
$$(f\cdot1)(x)=f(x)\cdot1=f(x),\qquad (fg)(x)=f(x)g(x)=g(x)f(x)=(gf)(x).$$
在每一点成立，就在函数层面成立。因此 $C(X,\mathbb R)$ 是交换环。

最后看 $1$ 是否为 $0$。若 $X\ne\varnothing$，取 $x_0\in X$，则 $0(x_0)=0\ne1=1(x_0)$ 在 $\mathbb R$ 中成立，所以零函数与常值一函数不同，即 $1\ne0$，是非零环。若 $X=\varnothing$，从空集到 $\mathbb R$ 的函数只有一个（空函数），零函数与常值一函数是同一个函数，逐点运算只有一种结果，这就是零环。$\square$

## 有界连续函数 $C_b(X,\mathbb R)$

**定义 5.2.3（有界连续函数）**  
称 $f\in C(X,\mathbb R)$ **有界**，如果存在实数 $M\ge0$，使得对所有 $x\in X$ 都有 $|f(x)|\le M$。记
$$
C_b(X,\mathbb R)=\{f\in C(X,\mathbb R):f\text{ 有界}\}.
$$
当 $f$ 有界时，记 $\|f\|_\infty=\sup_{x\in X}|f(x)|$（$X\ne\varnothing$ 时这是有限实数）；它叫 $f$ 的**上确界范数**，第 9.2 节会专门研究它。对于无界函数，我们只是不把它放进 $C_b$，并不改变它在 $C(X,\mathbb R)$ 中的地位。

**命题 5.2.4（$C_b$ 是子环）**  
$C_b(X,\mathbb R)$ 是 $C(X,\mathbb R)$ 的子环，因此也是交换环。

**证明**  
用子环判别法（命题 5.1.13）。常值函数 $1$ 满足 $|1(x)|=1\le1$，所以 $1\in C_b(X,\mathbb R)$。设 $f,g\in C_b(X,\mathbb R)$，取 $M,N\ge0$ 使 $|f(x)|\le M$、$|g(x)|\le N$ 对所有 $x$ 成立。则对每个 $x$，
$$|(f-g)(x)|=|f(x)-g(x)|\le|f(x)|+|g(x)|\le M+N,$$
$$|(fg)(x)|=|f(x)||g(x)|\le MN,$$
所以 $f-g\in C_b(X,\mathbb R)$，$fg\in C_b(X,\mathbb R)$。由子环判别法，$C_b(X,\mathbb R)$ 是 $C(X,\mathbb R)$ 的子环。$\square$

**命题 5.2.5（紧致空间上没有“无界”的连续实函数）**  
若 $X$ 是紧致空间，则 $C_b(X,\mathbb R)=C(X,\mathbb R)$。

**证明**  
按定义 $C_b(X,\mathbb R)\subseteq C(X,\mathbb R)$。反过来，设 $f\in C(X,\mathbb R)$。由第 3.1 节，紧致空间在连续映射下的像 $f(X)\subseteq\mathbb R$ 是紧致的；由 Heine–Borel 定理（第 1.5 节），$\mathbb R$ 的紧致子集有界，所以存在 $M\ge0$ 使 $|f(x)|\le M$ 对所有 $x$ 成立，即 $f\in C_b(X,\mathbb R)$。$\square$

## 单位：哪些连续函数可逆

**定理 5.2.6（$C(X,\mathbb R)$ 的单位）**  
设 $f\in C(X,\mathbb R)$。则 $f$ 是 $C(X,\mathbb R)$ 的单位，当且仅当
$$
\textcolor{green}{\forall x\in X,\quad f(x)\ne0.}
$$
此时 $f^{-1}$ 就是逐点倒数 $x\mapsto1/f(x)$。

**证明**  
（$\Rightarrow$）设 $fg=1$ 且 $g\in C(X,\mathbb R)$。对每个 $x\in X$，$f(x)g(x)=1$。若某个 $x_0$ 满足 $f(x_0)=0$，则 $0=0\cdot g(x_0)=1$ 在 $\mathbb R$ 中成立，矛盾；所以 $f(x)\ne0$ 对所有 $x$ 成立。并且 $g(x)=1/f(x)$，即 $g$ 必须等于逐点倒数。

（$\Leftarrow$）设 $f(x)\ne0$ 对所有 $x$ 成立。先看倒数映射
$$r:\mathbb R\setminus\{0\}\to\mathbb R,\qquad r(t)=\frac1t.$$
它在每一点 $t_0\ne0$ 连续：给定 $\varepsilon>0$，取
$$\delta=\min\left\{\frac{|t_0|}{2},\frac{\varepsilon|t_0|^2}{2}\right\}>0.$$
若 $|t-t_0|<\delta$，则 $|t|>|t_0|/2$，从而
$$\left|\frac1t-\frac1{t_0}\right|=\frac{|t_0-t|}{|t||t_0|}<\frac{\delta}{(|t_0|/2)|t_0|}=\frac{2\delta}{|t_0|^2}\le\varepsilon,$$
所以 $r$ 连续。

把 $f$ 看作映入子空间 $\mathbb R\setminus\{0\}$ 的映射（因为 $f$ 的值都在其中）：对 $\mathbb R\setminus\{0\}$ 中任一开集 $W=U\cap(\mathbb R\setminus\{0\})$（$U$ 为 $\mathbb R$ 中开集），$f^{-1}(W)=f^{-1}(U)$ 在 $X$ 中开，所以这个限制值域的 $f$ 仍连续。于是逐点倒数 $1/f=r\circ f:X\to\mathbb R$ 是连续映射的复合，属于 $C(X,\mathbb R)$。又 $(f\cdot(1/f))(x)=1$ 对所有 $x$ 成立，所以 $f\cdot(1/f)=1$；交换性给出 $(1/f)\cdot f=1$，即 $f$ 是单位，逆元为 $1/f$。$\square$

**推论 5.2.7（$C_b(X,\mathbb R)$ 的单位）**  
设 $X\ne\varnothing$，$f\in C_b(X,\mathbb R)$。则 $f$ 是 $C_b(X,\mathbb R)$ 的单位，当且仅当
$$
\textcolor{green}{\inf_{x\in X}|f(x)|>0}
$$
（即 $f$ “有界地远离 $0$”）。

**证明**  
（$\Rightarrow$）设 $g\in C_b(X,\mathbb R)$ 满足 $fg=1$。取 $M\ge0$ 使 $|g(x)|\le M$ 对所有 $x$ 成立。由 $f(x)g(x)=1$ 知 $g(x)\ne0$，所以对每个 $x$，
$$|f(x)|=\frac1{|g(x)|}\ge\frac1M.$$
这里 $M>0$：若 $M=0$，则 $g$ 是零函数，$fg=0\ne1$，矛盾。于是 $\inf_{x\in X}|f(x)|\ge1/M>0$。

（$\Leftarrow$）设 $c=\inf_{x\in X}|f(x)|>0$。则对每个 $x$ 有 $|f(x)|\ge c>0$，故 $f(x)\ne0$。由定理 5.2.6，$1/f\in C(X,\mathbb R)$，且
$$\left|\frac1{f(x)}\right|=\frac1{|f(x)|}\le\frac1c,$$
所以 $1/f$ 有界，属于 $C_b(X,\mathbb R)$，并且是 $f$ 在 $C_b(X,\mathbb R)$ 中的逆元。$\square$

> [!NOTE] 同一个函数，在不同环里地位不同
> 在 $C((0,1),\mathbb R)$ 中，$f(x)=x$ 处处不为零，逆元 $1/x$ 连续，所以 $f$ 是单位。但 $f$ 在 $C_b((0,1),\mathbb R)$ 中不是单位：因为 $\inf_{0<x<1}x=0$，而它的倒数 $1/x$ 无界，不在 $C_b((0,1),\mathbb R)$ 里。类似地，在 $C(\mathbb R,\mathbb R)$ 中 $h(x)=1/(1+x^2)$ 是单位（逆元 $1+x^2$ 连续），但在 $C_b(\mathbb R,\mathbb R)$ 中不是单位（$\inf h=0$）。

## 多项式函数

设 $X\subseteq\mathbb R$，并给 $X$ 取子空间拓扑。对实数系数多项式（这里按通常的多项式加法与乘法理解；5.3 节会给出形式多项式环的定义）
$$
p(t)=a_0+a_1t+\cdots+a_nt^n\in\mathbb R[t],
$$
定义它在 $X$ 上的**多项式函数**
$$
\widehat p:X\to\mathbb R,\qquad \widehat p(x)=a_0+a_1x+\cdots+a_nx^n,
$$
其中约定 $x^0=1$（包括 $x=0$ 时 $0^0=1$，这样常数项在 $0$ 处也照常取值）。记
$$
\mathcal P(X)=\{\widehat p:p\in\mathbb R[t]\}\subseteq\mathbb R^X.
$$
也可以把 $p$ 写成有限和 $p(t)=\sum_{k\ge0}a_kt^k$（只有有限个 $a_k\ne0$），此时 $\widehat p(x)=\sum_{k\ge0}a_kx^k$。

**命题 5.2.8（多项式函数组成子环）**  
$\mathcal P(X)$ 是 $C(X,\mathbb R)$ 的子环；对应 $p\mapsto\widehat p$ 是满的环同态 $\mathbb R[t]\to\mathcal P(X)$。

**证明**  
先证 $\widehat p$ 连续。常值函数 $c$ 与恒等函数 $\mathrm{id}_X:x\mapsto x$ 连续（后者是子空间嵌入）。由定理 5.2.2 中连续函数对乘法与加法封闭，归纳得每个 $x\mapsto x^k$ 连续，每个线性组合 $\sum a_kx^k$ 也连续；所以 $\widehat p\in C(X,\mathbb R)$。

再看对应 $\Theta:\mathbb R[t]\to\mathcal P(X)$，$\Theta(p)=\widehat p$。对任意 $x\in X$，
$$\widehat{p+q}(x)=p(x)+q(x)=\widehat p(x)+\widehat q(x),\qquad
\widehat{pq}(x)=p(x)q(x)=\widehat p(x)\widehat q(x),$$
所以 $\widehat{p+q}=\widehat p+\widehat q$、$\widehat{pq}=\widehat p\,\widehat q$；又 $\Theta(1)$ 是常值一函数 $1$。所以 $\Theta$ 是环同态，并且按 $\mathcal P(X)$ 的定义它是满射。由命题 5.1.17，像 $\mathcal P(X)$ 是子环。$\square$

要比较“多项式”和“多项式函数”，需要一个小工具。

**引理 5.2.9（非零实系数多项式根有限）**  
若 $p\in\mathbb R[t]$ 是非零多项式，$\deg p=n$，则 $p$ 在 $\mathbb R$ 中至多有 $n$ 个不同的根。

**证明**  
对 $n$ 归纳。$n=0$ 时 $p$ 是非零常数，没有根。设 $n\ge1$。若 $p$ 没有根，结论成立；否则取一个根 $a$。由恒等式
$$t^k-a^k=(t-a)\sum_{j=0}^{k-1}t^{k-1-j}a^j$$
（$k=1$ 时右边是 $(t-a)\cdot1$；一般情形展开右边即可验证），得
$$p(t)-p(a)=\sum_{k=1}^n a_k(t^k-a^k)=(t-a)q(t),$$
其中 $q(t)=\sum_{k=1}^n a_k\sum_{j=0}^{k-1}t^{k-1-j}a^j$，首项系数仍是 $a_n\ne0$，所以 $\deg q=n-1$。因 $p(a)=0$，有 $p=(t-a)q$。若 $b\ne a$ 是 $p$ 的根，则 $(b-a)q(b)=0$；在 $\mathbb R$ 中 $b-a\ne0$，故 $q(b)=0$。由归纳假设 $q$ 至多有 $n-1$ 个根，加上 $a$，$p$ 至多有 $n$ 个根。$\square$

**例子 5.2.10**  
- 在 $X=\{0,1\}$ 上（子空间拓扑是离散拓扑，每个函数都连续），每个函数 $f$ 都是多项式函数：
  $$p(t)=f(0)+(f(1)-f(0))t,\qquad p(0)=f(0),\ p(1)=f(1).$$
  所以 $\mathcal P(\{0,1\})=C(\{0,1\},\mathbb R)$。但多项式 $t^2-t$ 不是零多项式（$t^2$ 的系数是 $1\ne0$），它在 $\{0,1\}$ 上的函数值却是 $0,0$，即 $\widehat{t^2-t}=0$。这说明 $\Theta$ 在有限集上可以有非零的核。
- 在 $X=[0,1]$ 上，函数 $x\mapsto|x-\tfrac12|$ 连续，但不是多项式函数：若它是某个 $\widehat p$，令 $q(t)=p(t)-(\tfrac12-t)\in\mathbb R[t]$。对一切 $x\in[0,\tfrac12]$ 有 $|x-\tfrac12|=\tfrac12-x$，故 $q(x)=0$，即非零时 $q$ 有无穷多个根；由引理 5.2.9 得 $q=0$，即 $p(t)=\tfrac12-t$。但 $\widehat p(1)=-\tfrac12\ne\tfrac12=|1-\tfrac12|$，矛盾。所以 $\mathcal P([0,1])\subsetneq C([0,1],\mathbb R)$。
- 若 $X\subseteq\mathbb R$ 是无限集，则 $\Theta$ 是单射：若 $\widehat p=0$，则 $p$ 在无限多个点取 $0$，由引理 5.2.9 得 $p=0$。所以此时 $\mathbb R[t]\cong\mathcal P(X)$，多项式与多项式函数可以不加区分。

## 零因子：函数环通常不是整环

**命题 5.2.11（$C([0,1],\mathbb R)$ 有零因子）**  
在 $[0,1]$ 上定义
$$
f(x)=\max\{0,2x-1\}=\frac{2x-1+|2x-1|}{2},\qquad
g(x)=\max\{0,1-2x\}=\frac{1-2x+|1-2x|}{2}.
$$
则 $f,g\in C([0,1],\mathbb R)$，$f\ne0$，$g\ne0$，但 $fg=0$。因此 $C([0,1],\mathbb R)$（也等于 $C_b([0,1],\mathbb R)$，因为 $[0,1]$ 紧致）不是整环。

**证明**  
$f,g$ 是连续函数的和、绝对值与复合，故连续。$f(1)=1\ne0$，$g(0)=1\ne0$。若 $0\le x\le\tfrac12$，则 $2x-1\le0$，所以 $f(x)=0$；若 $\tfrac12\le x\le1$，则 $1-2x\le0$，所以 $g(x)=0$。因此对每个 $x\in[0,1]$，$f(x)g(x)=0$，即 $fg$ 是零函数。按定义 5.1.8，$f,g$ 都是零因子，所以这个环不是整环。$\square$

> [!NOTE] 拓扑会影响函数环的“脾气”
> 若 $X=\{p\}$ 是单点空间，则 $C(X,\mathbb R)\cong\mathbb R$ 是域，没有零因子。更出人意料的是：若 $X\ne\varnothing$ 上只取平凡拓扑 $\{\varnothing,X\}$，则每个连续函数 $f:X\to\mathbb R$ 都是常值函数（对任意 $y\in\mathbb R$，单点集 $\{y\}$ 是闭集，所以 $f^{-1}(\{y\})$ 是 $X$ 的闭集，只有 $\varnothing$ 或 $X$ 两种可能；$f$ 取到的那个值对应的原像只能是 $X$），于是 $C(X,\mathbb R)\cong\mathbb R$，同样没有零因子。另一方面，如果 $X=U\cup V$ 是两个非空不交开集之并，那么示性函数 $\mathbf 1_U,\mathbf 1_V$ 连续、非零，且乘积为零，给出零因子。

> [!NOTE] 逻辑账本
> 本节在“$f(x)=0$ 还是 $f(x)\ne0$”“多项式有没有根”等分类处按经典逻辑使用排中律，记入附录 B；连续函数的构造、逐点倒数与多项式函数都是显式的，没有使用选择公理、依赖选择或 Zorn 引理。

## 动手试试

1. 下列函数中，哪些是 $C(\mathbb R,\mathbb R)$ 的单位？哪些是 $C_b(\mathbb R,\mathbb R)$ 的单位？说明理由。
   $$f(x)=x^2+1,\qquad g(x)=x^2-1,\qquad h(x)=\frac1{x^2+1}.$$
2. 在 $(0,1)$ 上，$f(x)=x$ 是 $C((0,1),\mathbb R)$ 的单位吗？是 $C_b((0,1),\mathbb R)$ 的单位吗？为什么？
3. 证明：若 $f\in C(X,\mathbb R)$ 且对某个 $n\ge1$ 有 $f^n=0$，则 $f=0$。也就是说，$C(X,\mathbb R)$ 没有非零的幂零元。
4. 多项式函数：
   (1) 在 $\{0,1,2\}$ 上求次数不超过 $2$ 的多项式 $p(t)$，使 $p(0)=1,p(1)=2,p(2)=5$；
   (2) 说明 $t^2-t$ 与零多项式在 $\{0,1\}$ 上给出同一个函数，但在 $\mathbb R[t]$ 中不相等；这对应 $\Theta$ 的什么性质？
   (3) 设 $X\subseteq\mathbb R$ 无限，证明若 $\widehat p=\widehat q$，则 $p=q$。
5. 证明 $[0,1]$ 上的连续函数 $|x-\tfrac12|$ 不是多项式函数；并在 $\mathbb R$ 上举出两个非零连续函数乘积为零的例子。

> [!SUCCESS]- 答案与提示
> 1. 在 $C(\mathbb R,\mathbb R)$ 中（单位 $\iff$ 处处不为零）：$f$ 是单位（$f(x)\ge1>0$，逆元为 $1/(x^2+1)=h$）；$g$ 不是单位（$g(1)=g(-1)=0$）；$h$ 是单位（处处大于 $0$，逆元为 $x^2+1$）。在 $C_b(\mathbb R,\mathbb R)$ 中（单位 $\iff$ 有界地远离 $0$）：$f$ 与 $g$ 本身都无界，不属于 $C_b(\mathbb R,\mathbb R)$，所以都不是 $C_b$ 的单位（其中 $g$ 还有零点；$f$ 的倒数 $h$ 虽然有界，但 $f\notin C_b$）；$h\in C_b$（$0<h\le1$），但不是单位，因为 $\inf_{x\in\mathbb R}h(x)=0$（如 $h(n)\to0$），其倒数 $x^2+1$ 无界，不在 $C_b$ 中。所以这三个函数中没有一个是 $C_b(\mathbb R,\mathbb R)$ 的单位。
> 2. $f$ 在 $(0,1)$ 上处处不为零，倒数 $1/x$ 在 $(0,1)$ 上连续，所以 $f$ 是 $C((0,1),\mathbb R)$ 的单位。但 $\inf_{0<x<1}x=0$，$1/x$ 在 $(0,1)$ 上无界，所以 $f$ 不是 $C_b((0,1),\mathbb R)$ 的单位（$f$ 本身倒是有界的）。
> 3. 对每个 $x\in X$，$f(x)^n=(f^n)(x)=0$。若 $f(x)\ne0$，则有限个非零实数的乘积 $f(x)^n$ 仍非零（实数乘法无零因子），矛盾；所以 $f(x)=0$ 对所有 $x$ 成立，即 $f=0$。
> 4. (1) 设 $p(t)=a+bt+ct^2$。由 $p(0)=1$ 得 $a=1$；$p(1)=2$ 得 $b+c=1$；$p(2)=5$ 得 $2b+4c=4$，即 $b+2c=2$。相减得 $c=1$，$b=0$。所以 $p(t)=1+t^2$。  
>    (2) 把 $0,1$ 代入 $t^2-t$ 都得 $0$，与零多项式的函数值相同；但 $t^2-t$ 的 $t^2$ 项系数为 $1\ne0$，不是零多项式。这说明 $\Theta:\mathbb R[t]\to\mathcal P(\{0,1\})$ 不是单射，有非零的核。  
>    (3) 令 $r=p-q$。则 $\widehat r=\widehat p-\widehat q=0$，即 $r(x)=0$ 对所有 $x\in X$ 成立。$X$ 无限，所以 $r$ 有无穷多个根；由引理 5.2.9，非零多项式根有限，故 $r=0$，即 $p=q$。
> 5. 若存在 $p\in\mathbb R[t]$ 使 $\widehat p(x)=|x-\tfrac12|$ 对所有 $x\in[0,1]$ 成立，令 $q(t)=p(t)-(\tfrac12-t)$。在 $[0,\tfrac12]$ 上 $|x-\tfrac12|=\tfrac12-x$，故 $q(x)=0$，即 $q$ 在该区间上有无穷多个根；由引理 5.2.9 得 $q=0$，于是 $p(t)=\tfrac12-t$。但 $\widehat p(1)=-\tfrac12\ne\tfrac12=|1-\tfrac12|$，矛盾。所以它不是多项式函数。在 $\mathbb R$ 上，取 $f(x)=\max\{0,x\}$，$g(x)=\max\{0,-x\}$：两者连续、非零（$f(1)=1$，$g(-1)=1$）；$x>0$ 时 $g(x)=0$，$x<0$ 时 $f(x)=0$，$x=0$ 时两者都为 $0$，故 $f(x)g(x)=0$ 对所有 $x$ 成立，即 $fg=0$。
