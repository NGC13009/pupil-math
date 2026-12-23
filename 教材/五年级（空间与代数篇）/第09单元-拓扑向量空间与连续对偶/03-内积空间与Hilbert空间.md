# 9.3 内积空间与 Hilbert 空间：$L^2(\mu)$、$\ell^2$、Cauchy–Schwarz、投影定理

范数只记住向量的“长度”，却把角度弄丢了。在平面里，点积不但给出长度，还能判断垂直；在函数空间里，积分 $\int f\bar g$ 也扮演同样的角色。把“长度 + 角度”一起装进向量空间，就得到内积空间；如果它再完备，就是 $\textcolor{blue}{\text{Hilbert 空间}}$。这一节证明 Cauchy–Schwarz 不等式、平行四边形恒等式与投影定理，并认识 $L^2(\mu)$ 和 $\ell^2$。

## 内积公理与我们的约定

本册全程固定一个约定：

> $\textcolor{red}{\text{内积对第一变量线性，对第二变量共轭线性。}}$

设 $\mathbb F=\mathbb R$ 或 $\mathbb C$，$V$ 是 $\mathbb F$ 上的向量空间。

**定义 9.3.1（内积空间）**  
映射 $\langle\cdot,\cdot\rangle:V\times V\to\mathbb F$ 叫做 $V$ 上的 $\textcolor{blue}{\text{内积}}$，如果对任意 $x,y,z\in V$、$\alpha,\beta\in\mathbb F$ 都有
$$
\text{(I1) }\langle\alpha x+\beta y,z\rangle=\alpha\langle x,z\rangle+\beta\langle y,z\rangle;
\qquad
\text{(I2) }\langle x,y\rangle=\overline{\langle y,x\rangle};
$$
$$
\text{(I3) }\langle x,x\rangle\ge0,\qquad \langle x,x\rangle=0\iff x=0.
$$
带有一个内积的向量空间 $(V,\langle\cdot,\cdot\rangle)$ 叫 $\textcolor{blue}{\text{内积空间}}$。

由 (I1)、(I2)，第二变量是共轭线性的：
$$
\langle x,\alpha y\rangle=\overline{\langle \alpha y,x\rangle}
=\overline{\alpha\langle y,x\rangle}
=\bar\alpha\langle x,y\rangle,
\qquad
\langle x,y+z\rangle=\langle x,y\rangle+\langle x,z\rangle.
$$
实情形 $\bar\alpha=\alpha$，共轭对称就是普通对称；复情形不能把内积说成“对称双线性型”。

**例：** 在 $\mathbb F^n$ 上取标准内积 $\langle x,y\rangle=\sum_{j=1}^n x_j\overline{y_j}$。在 $\mathbb C^2$ 中，$\langle(1,\mathrm i),(1,1)\rangle=1+\mathrm i$，交换后为 $1-\mathrm i$，正好共轭。

## 诱导范数与 Cauchy–Schwarz 不等式

在内积空间 $V$ 上定义 $\|x\|:=\sqrt{\langle x,x\rangle}$。由 (I3)，$\|x\|\ge0$ 且 $\|x\|=0\iff x=0$。

**定理 9.3.2（Cauchy–Schwarz 不等式）**  
对任意 $x,y\in V$，
$$
\textcolor{green}{|\langle x,y\rangle|\le\|x\|\,\|y\|.}
$$
当 $y\ne0$ 时，等号成立当且仅当 $x\in\operatorname{span}\{y\}$。

**证明**  
若 $y=0$，两边都是 $0$。设 $y\ne0$，记 $a=\langle x,y\rangle$、$b=\langle y,y\rangle=\|y\|^2>0$。由正定性，对任意 $\lambda\in\mathbb F$，
$$
0\le\|x-\lambda y\|^2
=\|x\|^2-\bar\lambda a-\lambda\bar a+|\lambda|^2b.
$$
取 $\lambda=a/b$，并注意 $\langle y,x\rangle=\bar a$，得
$$
0\le\|x\|^2-\frac{|a|^2}{b}-\frac{|a|^2}{b}+\frac{|a|^2}{b}
=\|x\|^2-\frac{|a|^2}{\|y\|^2}.
$$
整理得 $|a|^2\le\|x\|^2\|y\|^2$，开平方即得。等号成立时 $\|x-\lambda y\|^2=0$，故 $x=\lambda y$；反过来直接代入可验证等号。$\square$

**命题 9.3.3（内积诱导范数）**  
$\|x\|=\sqrt{\langle x,x\rangle}$ 是 $V$ 上的范数；每个内积空间都是赋范空间。

**证明**  
正定性已知。齐次性：$\|\lambda x\|^2=\langle\lambda x,\lambda x\rangle=\lambda\bar\lambda\|x\|^2=|\lambda|^2\|x\|^2$。三角不等式：由共轭对称，
$$
\|x+y\|^2=\|x\|^2+\langle x,y\rangle+\langle y,x\rangle+\|y\|^2
=\|x\|^2+2\operatorname{Re}\langle x,y\rangle+\|y\|^2.
$$
由 $\operatorname{Re}\langle x,y\rangle\le|\langle x,y\rangle|\le\|x\|\|y\|$（Cauchy–Schwarz），
$$
\|x+y\|^2\le\|x\|^2+2\|x\|\|y\|+\|y\|^2=(\|x\|+\|y\|)^2,
$$
开方即得 $\|x+y\|\le\|x\|+\|y\|$。$\square$

## 平行四边形恒等式

**定理 9.3.4（平行四边形恒等式）**  
在内积空间中，对任意 $x,y\in V$，
$$
\textcolor{green}{\|x+y\|^2+\|x-y\|^2=2\bigl(\|x\|^2+\|y\|^2\bigr).}
$$

**证明**  
展开（与上一段同理）：
$$
\|x\pm y\|^2=\|x\|^2+\|y\|^2\pm2\operatorname{Re}\langle x,y\rangle.
$$
两式相加，交叉项抵消，即得结论。$\square$

几何上，它说四条边长的平方和等于两条对角线长的平方和。反过来，满足平行四边形恒等式的范数可由极化恒等式恢复内积（实情形 $\langle x,y\rangle=\frac14(\|x+y\|^2-\|x-y\|^2)$；复情形再加上 $\frac{\mathrm i}{4}(\|x+\mathrm i y\|^2-\|x-\mathrm i y\|^2)$），所以它是“范数来自内积”的判别法。

**反例：并非每个范数都来自内积。**  
在 $C([0,1])$ 上取上确界范数，令 $f(t)=t$、$g(t)=1-t$。则 $\|f\|_\infty=\|g\|_\infty=1$，$\|f+g\|_\infty=\|1\|_\infty=1$，$\|f-g\|_\infty=\|2t-1\|_\infty=1$；平行四边形恒等式左边为 $2$，右边为 $4$，不相等，故这个范数不可能来自任何内积。$\ell^1$ 范数也违反它：取 $x=e_1,y=e_2$，左边 $2^2+2^2=8$，右边 $2(1^2+1^2)=4$。

## $L^2(\mu)$ 与 $\ell^2$

**例 1：$L^2(\mu)$。**  
设 $(X,\Sigma,\mu)$ 是测度空间。在几乎处处相等的等价类空间 $L^2(\mu)$ 上定义
$$
\langle [f],[g]\rangle_{L^2}:=\int_X f(x)\overline{g(x)}\,d\mu(x).
$$
积分存在：$|f\bar g|\le\frac12(|f|^2+|g|^2)$，故 $f\bar g$ 可积；改变代表元只改变零测集上的值，积分不变。第一变量线性来自积分线性；共轭对称由
$$
\overline{\langle [g],[f]\rangle}=\overline{\int g\bar f}
=\int\overline{g\bar f}=\int f\bar g=\langle [f],[g]\rangle
$$
得到；正定性因为 $\langle[f],[f]\rangle=\int|f|^2\ge0$，等于 $0$ 当且仅当 $f=0$ a.e.，即 $[f]=[0]$。诱导范数正是 $\|\cdot\|_2$，由 Riesz–Fischer 定理 $L^2(\mu)$ 完备，所以它是 Hilbert 空间。

**例 2：$\ell^2$。**  
对 $x=(x_n),y=(y_n)\in\ell^2$，定义 $\langle x,y\rangle_{\ell^2}=\sum_{n=1}^\infty x_n\overline{y_n}$。级数绝对收敛：对前 $N$ 项用有限维 Cauchy–Schwarz，
$$
\sum_{n=1}^N|x_n\overline{y_n}|
\le\Bigl(\sum_{n=1}^N|x_n|^2\Bigr)^{1/2}\Bigl(\sum_{n=1}^N|y_n|^2\Bigr)^{1/2}
\le\|x\|_2\|y\|_2,
$$
令 $N\to\infty$ 即得。内积公理逐项验证；诱导范数就是 $\ell^2$ 范数，完备性由定理 9.2.7，故 $\ell^2$ 是 Hilbert 空间。

## Hilbert 空间与例子

**定义 9.3.5（Hilbert 空间）**  
完备的内积空间叫做 $\textcolor{blue}{\text{Hilbert 空间}}$。

例如 $\mathbb R^n,\mathbb C^n$、$\ell^2$、任意测度空间上的 $L^2(\mu)$，以及任何有限维内积空间（9.1 节保证有限维完备）。不完备的内积空间不是 Hilbert 空间：$c_{00}$ 配 $\ell^2$ 内积时，Cauchy 列 $(1,1/2,\dots,1/k,0,\dots)$ 的极限 $(1/n)$ 不在 $c_{00}$ 中；它的完备化是 $\ell^2$。

> [!IMPORTANT] 内积与代数对偶配对不同
> 第 8 单元的配对 $\langle f,v\rangle=f(v)$ 只是泛函作用在向量上，没有共轭与正定性；这里的内积 $\langle x,y\rangle$ 是共轭双线性型。两者用了同一个尖括号，读时看括号里是谁。9.7 节会用内积把 Hilbert 空间和它的连续对偶 $H'$ 对上号。

## 投影定理：闭凸集里的最佳逼近

**定理 9.3.6（投影定理）**  
设 $H$ 是 Hilbert 空间，$C\subseteq H$ 非空、闭、凸。则对每个 $x\in H$，存在唯一的 $p\in C$ 使
$$
\|x-p\|=\operatorname{dist}(x,C):=\inf_{y\in C}\|x-y\|.
$$
$p$ 叫做 $x$ 在 $C$ 上的最佳逼近（或正交投影）。

**证明**  
记 $d=\operatorname{dist}(x,C)$。由 $C$ 非空、距离有下界 $0$ 与实数完备性，$d$ 存在。在 ZFC 中选取 $y_n\in C$ 使 $\|x-y_n\|<d+1/n$（这一步用可数选择，记入附录 B）。下面证 $(y_n)$ 是 Cauchy 列。

由 $C$ 凸，$\frac{y_n+y_m}{2}\in C$，故 $\bigl\|x-\frac{y_n+y_m}{2}\bigr\|\ge d$。对 $u=x-y_n$、$v=x-y_m$ 用平行四边形恒等式：$u+v=2\bigl(x-\frac{y_n+y_m}{2}\bigr)$、$u-v=y_m-y_n$，所以
$$
\|y_n-y_m\|^2
=2\|x-y_n\|^2+2\|x-y_m\|^2-4\Bigl\|x-\frac{y_n+y_m}{2}\Bigr\|^2
\le2\|x-y_n\|^2+2\|x-y_m\|^2-4d^2.
$$
当 $m,n\to\infty$ 时右边趋于 $0$，故 $(y_n)$ 是 Cauchy 列。$H$ 完备，存在 $p\in H$ 使 $y_n\to p$；$C$ 闭，故 $p\in C$；范数连续，故 $\|x-p\|=\lim_n\|x-y_n\|=d$。

唯一性：若 $p,q\in C$ 都满足 $\|x-p\|=\|x-q\|=d$，则 $\frac{p+q}{2}\in C$，故 $\bigl\|x-\frac{p+q}{2}\bigr\|\ge d$。对 $u=x-p$、$v=x-q$ 用平行四边形恒等式：
$$
\|p-q\|^2+4\Bigl\|x-\frac{p+q}{2}\Bigr\|^2
=2\|x-p\|^2+2\|x-q\|^2=4d^2.
$$
第二项至少为 $4d^2$，故 $\|p-q\|^2\le0$，即 $p=q$。$\square$

### 闭子空间的正交分解

设 $M\subseteq H$ 是闭线性子空间（自动凸且含 $0$）。定义正交补
$$
M^\perp=\{y\in H:\langle y,m\rangle=0\text{ 对所有 }m\in M\}.
$$
$M^\perp$ 是闭子空间：若 $y_k\in M^\perp$、$y_k\to y$，则 $|\langle y,m\rangle|=|\langle y-y_k,m\rangle|\le\|y-y_k\|\|m\|\to0$，所以 $y\in M^\perp$。

**推论 9.3.7（正交投影与分解）**  
设 $M$ 是 Hilbert 空间 $H$ 的闭子空间，$x\in H$，$p$ 是 $x$ 在 $M$ 上的唯一最佳逼近。则：

1. $x-p\perp M$；
2. 反之，若 $p\in M$ 且 $x-p\perp M$，则 $p$ 就是 $x$ 在 $M$ 上的最佳逼近；
3. $H=M\oplus M^\perp$：每个 $x\in H$ 唯一写成 $x=p+q$，其中 $p\in M,q\in M^\perp$。

**证明**  
1. 对 $m\in M$、$t\in\mathbb R$，$p+tm\in M$，故 $\|x-p-tm\|^2\ge\|x-p\|^2$。展开：
   $$
   \|x-p-tm\|^2=d^2-2t\operatorname{Re}\langle x-p,m\rangle+t^2\|m\|^2.
   $$
   这是 $t$ 的二次函数且在 $t=0$ 最小，故一次项系数为零：$\operatorname{Re}\langle x-p,m\rangle=0$。复情形把 $m$ 换成 $\mathrm i m$，由 $\operatorname{Re}\langle x-p,\mathrm i m\rangle=\operatorname{Im}\langle x-p,m\rangle$ 得虚部也为零，故 $x-p\perp M$。  
2. 若 $x-p\perp M$，对任意 $m\in M$ 有 $p-m\in M$，所以 $(x-p)\perp(p-m)$，由勾股定理
   $$
   \|x-m\|^2=\|x-p\|^2+\|p-m\|^2\ge\|x-p\|^2,
   $$
   等号当且仅当 $m=p$。  
3. 由定理 9.3.6 取 $p\in M$，令 $q=x-p\in M^\perp$，则 $x=p+q$。若 $x=p_1+q_1=p_2+q_2$，则 $p_1-p_2=q_2-q_1\in M\cap M^\perp$；而 $v\in M\cap M^\perp$ 时 $\langle v,v\rangle=0$，故 $v=0$，唯一性成立。$\square$

> [!WARNING] 闭与凸都不能随便丢
> - 不闭：在 $\ell^2$ 中 $M=c_{00}$ 不闭，$x=(1/n)\in\ell^2$ 到 $M$ 的距离是 $0$（截断序列逼近），但 $x\notin M$，故没有最佳逼近。
> - 不凸：在 $\mathbb R^2$ 中 $C=\{y:\|y\|=1\}$ 闭而不凸；对 $x=0$，$C$ 中每点到 $x$ 的距离都是 $1$，最佳逼近不唯一。

> [!NOTE] 逻辑账本
> 本节在 ZFC 的经典分析框架（使用排中律 LEM）中陈述与证明。投影定理里从距离的定义选取极小化序列 $y_n$ 用了可数选择 $\mathrm{AC}_\omega$，记入附录 B；其余步骤只用实数完备性、平行四边形恒等式与内积的连续性，不再额外调用选择公理。

## 动手试试

1. 在 $\mathbb C^2$ 上用标准内积，计算 $\langle(1,\mathrm i),(1,1)\rangle$、两个向量的范数，并验证 Cauchy–Schwarz 不等式与共轭对称关系。
2. 从内积公理出发证明平行四边形恒等式；再用 $C([0,1])$ 的上确界范数举一个反例，说明并非每个范数都来自内积。
3. 在 $H=\mathbb R^2$ 中，设 $M=\{(t,t):t\in\mathbb R\}$，求 $x=(1,0)$ 在 $M$ 中的最佳逼近 $p$、距离 $\operatorname{dist}(x,M)$，并验证 $x-p\perp M$。
4. 在 $H=L^2([0,1])$ 中，设 $M$ 是常数函数组成的闭子空间。求 $f(t)=t$ 在 $M$ 上的投影，并计算误差 $\|f-p\|_2$。

> [!SUCCESS]- 答案与提示
> 1. $\langle(1,\mathrm i),(1,1)\rangle=1\cdot1+\mathrm i\cdot1=1+\mathrm i$；交换得 $1-\mathrm i$，正好共轭。$\|(1,\mathrm i)\|=\sqrt2$，$\|(1,1)\|=\sqrt2$；Cauchy–Schwarz 左边 $|1+\mathrm i|=\sqrt2\le2=\sqrt2\cdot\sqrt2$，成立。
> 2. 由共轭对称 $\langle x,y\rangle+\langle y,x\rangle=2\operatorname{Re}\langle x,y\rangle$，于是 $\|x\pm y\|^2=\|x\|^2+\|y\|^2\pm2\operatorname{Re}\langle x,y\rangle$，相加得 $\|x+y\|^2+\|x-y\|^2=2(\|x\|^2+\|y\|^2)$。反例：在 $C([0,1])$ 上取 $\|\cdot\|_\infty$，$f(t)=t$、$g(t)=1-t$，则 $\|f\|_\infty=\|g\|_\infty=\|f+g\|_\infty=\|f-g\|_\infty=1$；左边 $2$，右边 $4$，不满足平行四边形恒等式，故不可能来自内积。
> 3. $M$ 是闭子空间，设 $p=(a,a)$。由 $x-p=(1-a,-a)\perp(1,1)$ 得 $(1-a)+(-a)=0$，故 $a=1/2$，$p=(1/2,1/2)$；距离 $\|x-p\|=\|(1/2,-1/2)\|=\sqrt2/2$，且 $(x-p)\cdot(t,t)=\frac12t-\frac12t=0$。
> 4. 常数函数子空间由 $1$ 张成，一维闭。设 $p(t)\equiv c$，由 $f-p\perp M$ 得 $0=\int_0^1(t-c)dt=\frac12-c$，所以 $c=1/2$，$p\equiv1/2$。误差
>    $$
>    \|f-p\|_2=\Bigl(\int_0^1(t-\tfrac12)^2dt\Bigr)^{1/2}
>    =\Bigl(\int_{-1/2}^{1/2}u^2du\Bigr)^{1/2}
>    =\Bigl(\frac1{12}\Bigr)^{1/2}=\frac{\sqrt3}{6}.
>    $$
