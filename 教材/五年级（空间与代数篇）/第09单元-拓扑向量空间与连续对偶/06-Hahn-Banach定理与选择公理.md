# 9.6 Hahn–Banach 定理与选择公理；几何分离形式

上一节我们把连续线性泛函收集成连续对偶 $V'$。有限维时 $V'=V^*$，泛函多得很；可一到无限维，$V'$ 可能小得让人担心：它真的能把每个向量“量”出来吗？这一节的 Hahn–Banach 定理回答“够多”，而且它有两种长相：**解析形式**讲“泛函可以从子空间延拓出去”，**几何形式**讲“凸集可以用超平面分开”。代价是：证明要用到 Zorn 引理，也就是某种形式的选择公理，必须记到附录 B 的账本上。

本节的 $\mathbb F$ 取 $\mathbb R$ 或 $\mathbb C$；赋范空间可以不完备。凡是提到“几何分离”，都默认在**实**赋范空间里；复空间的情形在后面单独说明。

## 次线性泛函与实 Hahn–Banach 定理

**定义 9.6.1（次线性泛函、半范数）**  
设 $V$ 是实向量空间。映射 $p:V\to\mathbb R$ 叫 $\textcolor{blue}{\text{次线性泛函}}$，如果
$$ p(tx)=t\,p(x)\quad(t\ge0),\qquad p(x+y)\le p(x)+p(y)\quad(x,y\in V). $$
如果对一切 $\lambda\in\mathbb R$（或 $\mathbb C$）都有 $p(\lambda x)=|\lambda|p(x)$，就称 $p$ 为 $\textcolor{blue}{\text{半范数}}$。范数是半范数，半范数是次线性泛函。

注意：次线性泛函**不要求非负**。取 $t=0$ 得 $p(0)=0$，但 $p(x)$ 可以是负数（例如 $\mathbb R$ 上的 $p(x)=x$）。半范数则自动非负：$0=p(0)\le p(x)+p(-x)=2p(x)$。这一点在后面写支配条件 $f(x)\le p(x)$ 时很重要。

**定理 9.6.2（实 Hahn–Banach，次线性泛函支配形式）**  
设 $V$ 是实向量空间，$p:V\to\mathbb R$ 是次线性泛函，$M\le V$ 是子空间，$f_0:M\to\mathbb R$ 是线性泛函，并且
$$ f_0(u)\le p(u)\qquad(\forall u\in M). $$
那么存在线性泛函 $f:V\to\mathbb R$，使得 $f|_M=f_0$，并且
$$ \textcolor{green}{f(v)\le p(v)\qquad(\forall v\in V).} $$

**证明思路（单步延拓 + Zorn 引理）。**

**第一步：只多延拓一个向量。** 取 $x_0\in V\setminus M$，令 $M_1=M+\mathbb Rx_0$。若 $f_1:M_1\to\mathbb R$ 线性并延拓 $f_0$，它在 $x_0$ 上的值只能是一个实数 $c=f_1(x_0)$，并且
$$ f_1(u+tx_0)=f_0(u)+t\,c\qquad(u\in M,\ t\in\mathbb R). $$
要让 $f_1\le p$，由正齐性只需检查 $t=\pm1$：
$$ f_0(u)+c\le p(u+x_0),\qquad f_0(w)-c\le p(w-x_0)\qquad(u,w\in M). $$
也就是说 $c$ 必须满足
$$ f_0(w)-p(w-x_0)\ \le\ c\ \le\ p(u+x_0)-f_0(u)\qquad(u,w\in M). $$
这样的 $c$ 存在，当且仅当对一切 $u,w\in M$ 都有
$$ f_0(w)-p(w-x_0)\le p(u+x_0)-f_0(u). $$
而这是真的，因为
$$
f_0(u)+f_0(w)=f_0(u+w)\le p(u+w)
=p\bigl((u+x_0)+(w-x_0)\bigr)\le p(u+x_0)+p(w-x_0).
$$
于是上界集合与下界集合不交叉；由实数的确界性质，可以取下界集合的上确界作为 $c$。这样 $f_1$ 就延拓到了多一维的空间。

**第二步：用 Zorn 引理一次延拓到底。** 考虑所有配对 $(N,g)$，其中
- $N$ 是 $V$ 的子空间且 $M\subseteq N$；
- $g:N\to\mathbb R$ 线性，$g|_M=f_0$，且 $g\le p$ 在 $N$ 上成立。

按“延拓”排序：$(N_1,g_1)\preceq(N_2,g_2)$ 当且仅当 $N_1\subseteq N_2$ 且 $g_2|_{N_1}=g_1$。这个偏序集非空，因为 $(M,f_0)$ 在里面。任取一条链 $\{(N_i,g_i)\}_{i\in I}$，令 $N_*=\bigcup_{i\in I}N_i$。它是子空间：任取 $x,y\in N_*$ 和数 $a,b$，因链是全序的，$x,y$ 同属链中某个较大的 $N_k$，于是 $ax+by\in N_k\subseteq N_*$。定义 $g_*(x)=g_i(x)$（取任意满足 $x\in N_i$ 的 $i$）；若 $x$ 也在 $N_j$，由链的全序性，$N_i,N_j$ 中有一个包含另一个，两个 $g$ 在公共元素上一致，所以 $g_*$ 定义良好。线性与 $g_*\le p$ 都逐个向量验证，而每个向量只需看链中一个成员。故 $(N_*,g_*)$ 是这条链的上界。

由 Zorn 引理，存在极大元 $(N_{\max},g_{\max})$。如果 $N_{\max}\ne V$，取 $x_0\in V\setminus N_{\max}$（经典逻辑下，“不相等”就有这样的元素），用第一步把 $g_{\max}$ 再延拓到 $N_{\max}+\mathbb Rx_0$，与极大性矛盾。因此 $N_{\max}=V$，$g_{\max}$ 就是所求的 $f$。$\square$

> [!IMPORTANT] 账本：Hahn–Banach 与选择公理
> - 上面的证明用了 **Zorn 引理**（在 ZF 中等价于 **选择公理 AC**），还用了实数的确界性质与经典逻辑（排中律）。请记入附录 B。
> - Hahn–Banach 定理本身在 ZF 中不能证明，但它严格弱于 AC；本册不细分强弱，统一记在 **AC/Zorn** 账上。
> - 证明不要求 $V$ 完备；只要求 $V$ 是向量空间并配上合适的次线性泛函（实情形）或半范数（复情形）。

## 复 Hahn–Banach 与实部形式

复向量空间上，标量乘法要乘 $i$，所以不能直接把 $f_0(u)\le p(u)$ 当成控制条件；正确的控制是模长 $|f_0(u)|\le p(u)$，而复数线性泛函被它的实部完全决定。

**定理 9.6.3（复 Hahn–Banach，半范数支配形式）**  
设 $V$ 是复向量空间，$p:V\to\mathbb R$ 是半范数，$M\le V$ 是复子空间，$f_0:M\to\mathbb C$ 是复线性泛函，并且
$$ |f_0(u)|\le p(u)\qquad(\forall u\in M). $$
那么存在复线性泛函 $f:V\to\mathbb C$，使得 $f|_M=f_0$，并且
$$ \textcolor{green}{|f(v)|\le p(v)\qquad(\forall v\in V).} $$

**证明（实部化归）。** 把 $V$ 暂时只看成实向量空间，记 $g_0(u)=\operatorname{Re} f_0(u)$。$g_0:M\to\mathbb R$ 是实线性的，并且 $g_0(u)\le|f_0(u)|\le p(u)$。对实线性映射 $g_0$ 用定理 9.6.2，得到实线性 $g:V\to\mathbb R$，满足 $g|_M=g_0$ 且 $g(v)\le p(v)$ 对一切 $v$ 成立。把 $v$ 换成 $-v$，并用 $p(-v)=p(v)$，又得 $-g(v)=g(-v)\le p(-v)=p(v)$，所以
$$ |g(v)|\le p(v)\qquad(\forall v\in V). $$

先看 $f_0$ 和 $g_0$ 的关系。写 $f_0=g_0+i h_0$，其中 $h_0=\operatorname{Im}f_0$ 是实线性的。由复线性，
$$ f_0(iu)=i f_0(u)=i g_0(u)-h_0(u). $$
左边实部是 $g_0(iu)$，右边实部是 $-h_0(u)$，所以 $h_0(u)=-g_0(iu)$，从而
$$ \textcolor{blue}{f_0(u)=g_0(u)-i\,g_0(iu)}. $$
受此启发，定义
$$ f(v):=g(v)-i\,g(iv)\qquad(v\in V). $$
它延拓 $f_0$，并且是复线性的：实线性由 $g$ 实线性得到，而
$$ f(iv)=g(iv)-i\,g(-v)=g(iv)+i\,g(v)=i\bigl(g(v)-i\,g(iv)\bigr)=i\,f(v), $$
于是对 $\lambda=a+bi$ 有 $f(\lambda v)=a f(v)+b f(iv)=\lambda f(v)$。

最后验证模长控制。任取 $v\in V$；若 $f(v)=0$ 无须证。否则取单位复数 $e^{i\theta}=\frac{f(v)}{|f(v)|}$，令 $w=e^{-i\theta}v$。则 $f(w)=e^{-i\theta}f(v)=|f(v)|\in\mathbb R$，所以 $f(w)=g(w)$（虚部 $-g(iw)$ 必须为零）。于是由 $|g|\le p$ 与半范数的齐性，
$$ |f(v)|=f(w)=g(w)\le p(w)=p(e^{-i\theta}v)=p(v).\ \square $$

> [!NOTE] 实部形式
> 定理的证明同时给出：复线性泛函 $f$ 与其实部 $g=\operatorname{Re}f$ 一一对应，$f(v)=g(v)-i\,g(iv)$；而 $|f|\le p$ 等价于对应的实线性 $g$ 满足 $g\le p$（因为把 $-v$ 也代入就得到 $|g|\le p$）。所以复情形的 Hahn–Banach 没有新的选择原则，只是把实情形“补出虚部”。

**推论 9.6.4（保范延拓）**  
设 $V$ 是 $\mathbb R$ 或 $\mathbb C$ 上的赋范空间，$M\le V$ 是子空间，$f_0\in M'$。那么存在 $f\in V'$，使 $f|_M=f_0$ 且
$$ \textcolor{green}{\|f\|_{V'}=\|f_0\|_{M'}.} $$

**证明。** 若 $f_0=0$，取 $f=0$。否则令 $p(v)=\|f_0\|\,\|v\|$。这是 $V$ 上的半范数，并且在 $M$ 上 $|f_0(u)|\le p(u)$。实情形用定理 9.6.2（把 $f_0(u)\le|f_0(u)|\le p(u)$ 作为支配条件），复情形用定理 9.6.3，都得到线性 $f$ 延拓 $f_0$ 且 $|f(v)|\le p(v)$，所以
$$ \|f\|_{V'}=\sup_{v\ne0}\frac{|f(v)|}{\|v\|}\le\|f_0\|_{M'}. $$
另一方面，$M$ 中的向量也是 $V$ 中的向量，故 $\|f\|_{V'}\ge\|f_0\|_{M'}$ 由 $f|_M=f_0$ 直接得到。两边合起来 $\|f\|_{V'}=\|f_0\|_{M'}$。$\square$

延拓一般不唯一：在 $C([0,1])$ 上，常数函数子空间上的求值泛函可以有多个保范延拓，第 9.7 节的 Riesz–Markov 会把它们都认成测度。延拓“存在”靠 Hahn–Banach，“是谁”则要看具体空间。

## 几何分离形式

解析 Hahn–Banach 说的是泛函延拓；把它用在 Minkowski 泛函上，就变成“用超平面把凸集切开”的几何定理。固定实赋范空间 $V$。对 $f\in V'\setminus\{0\}$ 与 $\alpha\in\mathbb R$，称
$$ H_{f,\alpha}:=\{x\in V:f(x)=\alpha\} $$
为闭超平面（$f$ 连续，单点闭，所以原像闭）；$\{f<\alpha\}$、$\{f>\alpha\}$ 是开半空间，$\{f\le\alpha\}$、$\{f\ge\alpha\}$ 是闭半空间。一个集合 $C\subseteq V$ 叫凸集，如果对任意 $x,y\in C$ 与 $t\in[0,1]$ 都有 $tx+(1-t)y\in C$。

**定理 9.6.5（开凸集与凸集的分离）**  
设 $A,B\subseteq V$ 是非空凸集，$A$ 是开集，且 $A\cap B=\varnothing$。那么存在 $f\in V'$ 与 $\alpha\in\mathbb R$，使得
$$ \textcolor{green}{f(a)<\alpha\le f(b)\qquad(\forall a\in A,\ b\in B).} $$

**证明。** 平移 $A,B$ 不影响结论，于是可设 $0\in A$。回忆：若 $U$ 含 $0$ 且为开凸集，则 Minkowski 泛函
$$ p_U(x)=\inf\{t>0:x\in tU\} $$
是次线性泛函，并且 $U=\{x:p_U(x)<1\}$；这是因为 $U$ 凸且吸收，$x\in U$ 时由开性还能把 $x$ 再放大一点仍在 $U$ 中，所以 $p_U(x)<1$。考虑差集 $C=A-B=\{a-b:a\in A,\ b\in B\}$：它是开凸集，且 $0\notin C$（否则 $A\cap B\ne\varnothing$）。

下面证明核心引理：若 $C$ 是开凸集且 $0\notin C$，则存在非零连续线性泛函 $f\in V'$ 使 $f(c)\le0$ 对一切 $c\in C$ 成立。取 $c_0\in C$，令 $U=C-c_0$。则 $U$ 是含 $0$ 的开凸集，且 $x_0:=-c_0\notin U$（否则 $0\in C$），故 $x_0\ne0$。设 $p=p_U$，由 $U=\{x:p(x)<1\}$ 得 $p(x_0)\ge1$。在子空间 $M=\mathbb Rx_0$ 上定义 $f_0(tx_0)=t\,p(x_0)$：当 $t\ge0$ 时 $f_0(tx_0)=p(tx_0)$，当 $t<0$ 时 $f_0(tx_0)<0\le p(tx_0)$，故 $f_0\le p$ 在 $M$ 上成立。由实 Hahn–Banach 定理 9.6.2，存在线性 $f:V\to\mathbb R$ 延拓 $f_0$ 且 $f\le p$ 在 $V$ 上成立。因 $U$ 是 $0$ 的邻域，取 $\varepsilon>0$ 使 $B(0,\varepsilon)\subseteq U$；对 $x\ne0$，取 $t>\|x\|/\varepsilon$，则 $\|x/t\|<\varepsilon$，故 $x/t\in U$ 且 $p(x)\le t$，令 $t\downarrow\|x\|/\varepsilon$ 得 $p(x)\le\|x\|/\varepsilon$。对 $-x$ 同样有 $p(-x)\le\|x\|/\varepsilon$，于是 $\pm f(x)\le\|x\|/\varepsilon$，即 $|f(x)|\le\|x\|/\varepsilon$，所以 $f$ 连续、$f\in V'$。又 $f(c_0)=-f(x_0)=-p(x_0)\le-1$；对 $c\in C$，$c-c_0\in U$，故 $p(c-c_0)<1$，从而
$$
f(c)=f(c_0)+f(c-c_0)\le -p(x_0)+p(c-c_0)<0.
$$
核心引理得证。把它用于差集 $C=A-B$，写 $c=a-b$ 就是 $f(a)\le f(b)$ 对一切 $a\in A,b\in B$ 成立。由于 $A$ 是开集且 $f\ne0$ 连续，$f(A)$ 是 $\mathbb R$ 中的开区间；取 $\alpha=\sup_{a\in A}f(a)$，则 $\alpha\notin f(A)$，所以 $f(a)<\alpha$ 对一切 $a\in A$ 成立，同时 $\alpha\le f(b)$ 对一切 $b\in B$ 成立。这就得到 $f(a)<\alpha\le f(b)$。核心引理的证明用到定理 9.6.2（其证明用了 Zorn 引理/AC），记入附录 B。$\square$

> [!WARNING] 两个闭凸集不一定能“两侧都严格”
> 定理 9.6.5 的证明用到了 $A$ 是开集。若 $A,B$ 都只是闭凸集，即使不交，也不一定能找到严格间隙 $\sup_{a\in A}f(a)<\inf_{b\in B}f(b)$。例如在 $\mathbb R^2$ 中，
> $$
> A=\{(x,y):x>0,\ xy\ge1\},\qquad B=\{(x,y):x\le0\}
> $$
> 都是闭凸集且不交；直线 $x=0$ 给出的 $f(x,y)=x$ 满足 $f(b)\le0<f(a)$，但 $\inf_{(x,y)\in A}x=0=\max_{(x,y)\in B}x$，取不到严格间隙（事实上 $B$ 含整条 $y$ 轴，任何分离泛函的 $y$ 系数都必须为 $0$，所以分离方向只能沿 $x$ 轴，同样没有严格间隙）。要让两侧都严格，需要再加紧致性等条件（见推论 9.6.7）。

**定理 9.6.6（点与闭凸集的严格分离）**  
设 $C\subseteq V$ 是非空闭凸集，$x_0\in V\setminus C$。记 $d=\inf_{c\in C}\|x_0-c\|$（因 $C$ 闭且 $x_0\notin C$，有 $d>0$）。那么存在 $f\in V'$，$\|f\|=1$，使得
$$ \textcolor{green}{f(c)\le\alpha<f(x_0)\qquad(\forall c\in C),} $$
其中可以取 $\alpha=\sup_{c\in C}f(c)$，并且有定量估计
$$ f(x_0)-\alpha\ge d>0. $$

**证明思路。** 开球 $B(x_0,d)=\{u:\|u-x_0\|<d\}$ 是开凸集，且与 $C$ 不交（否则有 $c\in C$ 满足 $\|x_0-c\|<d$，违反 $d$ 的定义）。对 $A=B(x_0,d)$ 与 $B=C$ 用定理 9.6.5：存在 $g\in V'$ 与 $\beta\in\mathbb R$，使
$$ g(u)<\beta\le g(c)\qquad(u\in B(x_0,d),\ c\in C). $$
$g$ 不可能为零，否则 $0<\beta\le0$。在球上取上确界：$g(u)=g(x_0)+g(u-x_0)$ 在 $B(x_0,d)$ 上的上确界是 $g(x_0)+d\|g\|$，所以
$$ g(x_0)+d\|g\|\le\beta\le\inf_{c\in C}g(c). $$
令 $f=-g/\|g\|$，$\alpha=-\beta/\|g\|$。于是 $\|f\|=1$，且对 $c\in C$，
$$ f(c)\le\alpha\le f(x_0)-d<f(x_0). $$
又 $\alpha\ge f(c)$ 对一切 $c$ 成立，所以 $\sup_{c\in C}f(c)\le\alpha$；而 $\alpha\le f(x_0)-d$，故 $\sup_{c\in C}f(c)\le f(x_0)-d$，并且可以把 $\alpha$ 调整为 $\sup_{c\in C}f(c)$ 仍满足所有不等式。$\square$

**推论 9.6.7（紧凸集与闭凸集的强分离）**  
设 $A\subseteq V$ 非空紧凸，$B\subseteq V$ 非空闭凸，$A\cap B=\varnothing$。那么存在 $f\in V'$ 与 $\alpha\in\mathbb R$，使
$$ \textcolor{green}{\sup_{a\in A}f(a)<\alpha<\inf_{b\in B}f(b).} $$

**证明思路。** 先说明 $A,B$ 的距离 $d(A,B)=\inf\{\|a-b\|:a\in A,b\in B\}>0$。距离函数 $a\mapsto d(a,B)=\inf_{b\in B}\|a-b\|$ 是连续函数（由三角不等式，$|d(a,B)-d(a',B)|\le\|a-a'\|$）；它在紧集 $A$ 上取得最小值（第 1.5 节紧致性的基本性质）。这个最小值不能是 $0$，否则有 $a_n\in A$ 与 $b_n\in B$ 使 $\|a_n-b_n\|\to0$；紧性取出子列 $a_{n_k}\to a\in A$，则 $b_{n_k}\to a$，而 $B$ 闭，故 $a\in B$，与 $A\cap B=\varnothing$ 矛盾。所以 $d(A,B)>0$。

再令 $C=B-A=\{b-a:b\in B,\ a\in A\}$。$C$ 是凸集；它也是闭集：若 $b_n-a_n\to z$，由 $A$ 紧，取子列 $a_{n_k}\to a\in A$，则 $b_{n_k}\to z+a$，而 $B$ 闭，所以 $z+a\in B$，从而 $z=(z+a)-a\in C$。又 $0\notin C$（否则 $A\cap B\ne\varnothing$），且 $d(0,C)=d(A,B)>0$。对 $C$ 与 $x_0=0$ 用定理 9.6.6，得到 $h\in V'$，$\|h\|=1$，以及 $\alpha'<0$ 使 $h(c)\le\alpha'<0=h(0)$ 对一切 $c\in C$ 成立。写 $c=b-a$ 得
$$ h(b)-h(a)\le\alpha'<0\qquad(\forall a\in A,\ b\in B). $$
于是 $\sup_{b\in B}h(b)\le\inf_{a\in A}h(a)+\alpha'<\inf_{a\in A}h(a)$。令 $f=-h$，再在 $\sup_A f$ 与 $\inf_B f$ 之间取 $\alpha$，即得结论。$\square$

> [!NOTE] 复赋范空间的几何分离
> 几何分离本质上是实的：把复赋范空间暂时只看成实赋范空间，用上面的定理得到实线性连续泛函 $g$；再按 9.6.3 的公式 $f(v)=g(v)-i\,g(iv)$ 补成复线性连续泛函，满足 $\operatorname{Re}f=g$ 且 $\|f\|=\|g\|$（一方面 $|g(v)|\le|f(v)|$ 给 $\|g\|\le\|f\|$；另一方面取 $e^{i\theta}=f(v)/|f(v)|$ 得 $|f(v)|=f(e^{-i\theta}v)=g(e^{-i\theta}v)\le\|g\|\|v\|$，给 $\|f\|\le\|g\|$）。所以复空间的分离不等式写成 $\operatorname{Re} f(a)<\alpha\le\operatorname{Re} f(b)$ 或直接使用实线性泛函。

## 应用：连续对偶足够多

现在把解析形式用在“测量向量”上。以下 $V$ 是 $\mathbb R$ 或 $\mathbb C$ 上的赋范空间（不要求完备）。

**定理 9.6.8（分离点与范数公式）**  
1. 对任意 $x,y\in V$，$x\ne y$，存在 $f\in V'$，使 $f(x)\ne f(y)$。
2. 对每个 $x\in V$，若 $x\ne0$，存在 $f\in V'$，$\|f\|=1$，使 $f(x)=\|x\|$；若 $x=0$，零泛函满足 $f(0)=\|0\|$。
3. 对每个 $x\in V$，
$$ \textcolor{green}{\|x\|=\sup_{\substack{f\in V'\\ \|f\|\le1}}|f(x)|.} $$
4. 若 $f(x)=0$ 对一切 $f\in V'$ 成立，则 $x=0$。

**证明。** 先证 2。$x=0$ 时取 $f=0$ 即可（此时 $\|f\|=0$，不用 $\|f\|=1$ 的结论）。设 $x\ne0$，令 $M=\mathbb Fx$（一条直线），定义 $f_0(\lambda x)=\lambda\|x\|$（$\lambda\in\mathbb F$）。$f_0$ 是线性的，且
$$ |f_0(\lambda x)|=|\lambda|\,\|x\|=\|\lambda x\|, $$
所以 $f_0\in M'$ 且 $\|f_0\|=1$。由推论 9.6.4，存在保范延拓 $f\in V'$，$\|f\|=\|f_0\|=1$，并且 $f(x)=f_0(x)=\|x\|$。这就证明了 2。

由 2，若 $x\ne y$，则 $x-y\ne0$，取 $f\in V'$ 使 $f(x-y)=\|x-y\|>0$，于是 $f(x)-f(y)\ne0$，1 成立。4：若 $x\ne0$，由 2 取 $f$ 使 $f(x)=\|x\|>0$，与 $f(x)=0$ 矛盾，故 $x=0$。

最后证 3。对任意 $\|f\|\le1$，由 $|f(x)|\le\|f\|\|x\|\le\|x\|$，取上确界得 $\sup\le\|x\|$。反过来，若 $x=0$，两边都是 $0$（零泛函使右边至少为 $0$）；若 $x\ne0$，由 2 取 $\|f\|=1$ 且 $f(x)=\|x\|$，于是 $|f(x)|=\|x\|$，故 $\sup\ge\|x\|$。两边合起来即得公式。$\square$

**推论 9.6.9（闭凸集是闭半空间的交）**  
设 $V$ 是实赋范空间，$C\subseteq V$ 是非空闭凸集。那么
$$ C=\bigcap\Bigl\{\{x\in V:f(x)\le\alpha\}:\ f\in V',\ \alpha\in\mathbb R,\ C\subseteq\{x:f(x)\le\alpha\}\Bigr\}. $$

**证明。** 右边包含 $C$ 是定义使然。反过来，任取 $x_0\notin C$；由定理 9.6.6，存在 $f\in V'$ 与 $\alpha\in\mathbb R$ 使 $f(x_0)>\alpha\ge f(c)$ 对一切 $c\in C$ 成立。于是 $C\subseteq\{x:f(x)\le\alpha\}$，而 $x_0$ 不在这个闭半空间里，所以 $x_0$ 不在右边的交中。因此右边的交不含任何 $C$ 之外的点，只能等于 $C$。$\square$

> [!WARNING] 延拓存在，不等于能写出公式
> Hahn–Banach 保证的延拓一般没有显式公式，而且可能非常“野”：设 $c=\{(x_n):\lim_nx_n\text{ 存在}\}\le\ell^\infty$ 是收敛序列空间。在实情形，令
> $$ p(x):=\limsup_{n\to\infty}\frac1n\sum_{k=1}^n x_k\qquad(x\in\ell^\infty). $$
> 这是 $\ell^\infty$ 上的次线性泛函，且在 $c$ 上 $p(x)=\lim_nx_n$。对 $c$ 上的极限泛函用 Hahn–Banach（定理 9.6.2）保范延拓，得到 $L:\ell^\infty\to\mathbb R$，满足 $L\le p$、$L(1)=1$。由 $L(x)\le p(x)$ 与 $L(-x)\le p(-x)$ 可得 $\|L\|=1$。记左移 $Sx=(x_2,x_3,\dots)$；Cesàro 平均望远镜求和给出 $p(x-Sx)=p(Sx-x)=0$，故 $L(Sx)=L(x)$；对 $x\ge0$ 有 $p(-x)\le0$，故 $L(x)\ge0$。这样的 $L$ 叫 Banach 极限；复情形对实部与虚部分别延拓。你写不出它在每个有界序列上的具体值。这正是选择公理在分析里留下的痕迹，记入附录 B。

## 小试牛刀

1. 设 $M\le V$ 是赋范空间，$f_0\in M'$。完整写出用 Hahn–Banach 证明“存在 $f\in V'$ 延拓 $f_0$ 且 $\|f\|=\|f_0\|$”的步骤（实、复两种情形都要说清用了哪个定理）。
2. 在 $V=(\mathbb R^2,\|\cdot\|_\infty)$ 中取 $x=(1,-2)$。直接计算 $\sup_{\|f\|\le1}|f(x)|$，并指出一个取到上确界的 $f\in V'$。
3. 设 $V$ 是复向量空间，$p$ 是半范数，$M\le V$，$f_0:M\to\mathbb C$ 复线性且 $|f_0|\le p$。验证 $f_0(u)=g_0(u)-i\,g_0(iu)$（其中 $g_0=\operatorname{Re}f_0$），并说明怎样由实 Hahn–Banach 得到复线性延拓 $f$ 且 $|f|\le p$。
4. 在 $\mathbb R^2$ 的标准欧氏范数下，取闭单位圆盘 $C=\{(x,y):x^2+y^2\le1\}$ 与 $x_0=(2,0)$。找出 $f\in V'$ 与 $\alpha\in\mathbb R$，使 $\|f\|=1$、$f(x_0)>\alpha\ge f(c)$ 对一切 $c\in C$ 成立，并检查 $f(x_0)-\alpha\ge d(x_0,C)$。
5. 设 $V$ 是实赋范空间。证明推论 9.6.9：非空闭凸集 $C$ 等于所有包含它的闭半空间的交。

> [!SUCCESS]- 答案与提示
> 1. 取半范数 $p(v)=\|f_0\|\,\|v\|$。实情形：$f_0(u)\le|f_0(u)|\le p(u)$，由实 Hahn–Banach（定理 9.6.2）得线性 $f:V\to\mathbb R$ 延拓 $f_0$ 且 $f\le p$；把 $v$ 换成 $-v$ 得 $-f(v)\le p(v)$，故 $|f(v)|\le p(v)=\|f_0\|\|v\|$，于是 $\|f\|\le\|f_0\|$。复情形：$|f_0(u)|\le p(u)$，由复 Hahn–Banach（定理 9.6.3）得复线性 $f$ 延拓 $f_0$ 且 $|f(v)|\le p(v)$，同样得 $\|f\|\le\|f_0\|$。反过来，$f$ 在 $M$ 上与 $f_0$ 相同，且对 $u\in M$ 有 $|f_0(u)|\le\|f_0\|\|u\|$，取上确界得 $\|f\|\ge\|f_0\|$（更直接地，$\sup_{\|v\|\le1}|f(v)|\ge\sup_{u\in M,\|u\|\le1}|f_0(u)|$）。所以 $\|f\|=\|f_0\|$。
> 2. $V'$ 中的泛函都可写成 $f_{a,b}(x,y)=ax+by$，其范数为 $\|f_{a,b}\|=\sup_{|x|,|y|\le1}|ax+by|=|a|+|b|$。约束 $|a|+|b|\le1$ 下，$|a-2b|\le|a|+2|b|\le2$，故上确界 $\le2$。取 $(a,b)=(0,1)$，即 $f(x,y)=y$，则 $\|f\|=1$ 且 $f(1,-2)=-2$，$|f(x)|=2$；所以上确界为 $2=\|(1,-2)\|_\infty$，且被 $f(x,y)=y$（或 $f(x,y)=-y$）取到。
> 3. 写 $f_0=g_0+i h_0$，其中 $h_0=\operatorname{Im}f_0$ 是实线性的。由 $f_0(iu)=i f_0(u)$ 得 $g_0(iu)+i h_0(iu)=-h_0(u)+i g_0(u)$，比较实部得 $g_0(iu)=-h_0(u)$，所以 $h_0(u)=-g_0(iu)$，即 $f_0(u)=g_0(u)-i\,g_0(iu)$。又 $g_0(u)\le|f_0(u)|\le p(u)$，由实 Hahn–Banach（定理 9.6.2，把 $V$ 看成实向量空间）得实线性 $g:V\to\mathbb R$ 延拓 $g_0$ 且 $g\le p$；再用 $p(-v)=p(v)$ 得 $|g|\le p$。定义 $f(v)=g(v)-i\,g(iv)$：验证 $f$ 复线性、延拓 $f_0$ 的过程与定理 9.6.3 的证明相同；对模长，任取 $v$，取单位复数 $e^{i\theta}=f(v)/|f(v)|$（$f(v)\ne0$），令 $w=e^{-i\theta}v$，则 $f(w)=|f(v)|\in\mathbb R$，从而 $f(w)=g(w)\le p(w)=p(v)$，即 $|f(v)|\le p(v)$。
> 4. 开球 $B(x_0,1)$ 与 $C$ 不交，定理 9.6.6 保证分离泛函存在；这里直接取 $f(x,y)=x$，它的范数为 $1$，且 $f(x_0)=2$。对 $c=(c_1,c_2)\in C$ 有 $f(c)=c_1\le1$，所以取 $\alpha=1$ 满足 $f(x_0)=2>1\ge f(c)$ 对一切 $c\in C$ 成立。这里 $d(x_0,C)=2-1=1$（最近点是 $(1,0)$），于是 $f(x_0)-\alpha=2-1=1=d(x_0,C)$，定量估计取到等号。
> 5. 右边记为 $I$。每个含 $C$ 的闭半空间都含 $C$，所以 $C\subseteq I$。若 $x_0\notin C$，由定理 9.6.6 存在 $f\in V'$ 与 $\alpha\in\mathbb R$，使 $f(c)\le\alpha<f(x_0)$ 对一切 $c\in C$ 成立。于是 $H=\{x:f(x)\le\alpha\}$ 是包含 $C$ 的闭半空间，而 $x_0\notin H$，故 $x_0\notin I$。这证明 $I\subseteq C$，所以 $I=C$。若 $C=V$，则右边是所有包含 $V$ 的闭半空间之交，每个这样的半空间都等于 $V$（若 $V=\{0\}$ 也一样），交也是 $V$。
