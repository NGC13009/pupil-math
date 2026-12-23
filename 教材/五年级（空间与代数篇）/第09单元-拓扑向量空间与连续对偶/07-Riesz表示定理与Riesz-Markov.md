# 9.7 Riesz 表示定理：$H'\cong H$；$C(K)'$ 与 Riesz–Markov（地图）

9.6 节的 Hahn–Banach 告诉我们连续对偶“够多”，但没有说它“长什么样”。这一节给三个最常用空间的对偶拍三张证件照：

- Hilbert 空间 $H$ 的连续对偶由 $H$ 自己给出：$H'\cong H$（Riesz 表示定理）；
- 序列空间 $\ell^p$ 的连续对偶是 $\ell^q$（$1<p<\infty$，$\frac1p+\frac1q=1$）；
- 紧致 Hausdorff 空间 $K$ 上 $C(K)$ 的连续对偶由 $K$ 上的正则 Borel 测度给出（Riesz–Markov 表示定理）。

全节固定 $\mathbb F=\mathbb R$ 或 $\mathbb C$。内积空间一律约定**对第一变量线性、对第二变量共轭线性**：
$$
\langle \alpha x+\beta y,z\rangle=\alpha\langle x,z\rangle+\beta\langle y,z\rangle,
\qquad
\langle x,\alpha y+\beta z\rangle=\bar\alpha\langle x,y\rangle+\bar\beta\langle x,z\rangle.
$$
实情形共轭不起作用，内积就是对称双线性型。

> [!IMPORTANT] 连续对偶与代数对偶不要混
> 这里 $C(K)'=\mathcal B(C(K),\mathbb F)$ 是**连续对偶**；代数对偶 $C(K)^*=\mathrm{Hom}_{\mathbb F}(C(K),\mathbb F)$ 在 $C(K)$ 无限维时包含大量不连续泛函（9.5 节用 Hamel 基造过），并不等于测度空间。下面统一写 $C(K)'$。

## Hilbert 空间 Riesz 表示定理

固定 $y\in H$。映射 $x\mapsto\langle x,y\rangle$ 对第一变量线性，所以是线性泛函；由 Cauchy–Schwarz，
$$ |\langle x,y\rangle|\le\|y\|\,\|x\|, $$
它还是有界的。记
$$ \textcolor{blue}{f_y(x):=\langle x,y\rangle}\qquad(x\in H). $$
注意：因为内积对第二变量共轭线性，$y\mapsto f_y$ 在复情形是**共轭线性**的，而**不是**复线性。

**定理 9.7.1（Hilbert 空间 Riesz 表示定理）**  
设 $H$ 是 $\mathbb F$ 上的 Hilbert 空间，$f\in H'$。那么存在唯一的 $y\in H$，使得
$$ \textcolor{green}{f(x)=\langle x,y\rangle\qquad(\forall x\in H),} $$
并且
$$ \textcolor{green}{\|f\|_{H'}=\|y\|_H.} $$
于是映射
$$ \Phi:H\to H',\qquad \Phi(y)=f_y,\qquad f_y(x)=\langle x,y\rangle $$
是双射且等距：
$$ \|\Phi(y)-\Phi(z)\|_{H'}=\|f_{y-z}\|_{H'}=\|y-z\|_H. $$
当 $\mathbb F=\mathbb R$ 时 $\Phi$ 是线性等距同构；当 $\mathbb F=\mathbb C$ 时 $\Phi$ 是**共轭线性**等距同构。
$$ \textcolor{blue}{\Phi(\lambda y+\mu z)=\bar\lambda\,\Phi(y)+\bar\mu\,\Phi(z)}\qquad(\lambda,\mu\in\mathbb C). $$

**证明。**

**唯一性。** 若 $y,y'\in H$ 都表示 $f$，则对一切 $x\in H$ 有 $\langle x,y-y'\rangle=0$。取 $x=y-y'$，得 $\|y-y'\|^2=0$，由内积正定性 $y=y'$。

**存在性。** 若 $f=0$，取 $y=0$ 即可。设 $f\ne0$，令
$$ M:=\ker f=\{x\in H:f(x)=0\}. $$
$f$ 连续，$\{0\}$ 是 $\mathbb F$ 中的闭集，所以 $M=f^{-1}(\{0\})$ 是闭线性子空间。又 $f\ne0$，故 $M\ne H$。由 9.3 节的投影定理（按该节账本用了可数选择 $\mathrm{AC}_\omega$，记入附录 B；这里不用 Zorn 引理或完整 AC），
$$ H=M\oplus M^\perp. $$
因为 $M\ne H$，$M^\perp\ne\{0\}$。取 $z\notin M$ 并作正交分解 $z=m+n$（$m\in M$，$n\in M^\perp$）；则 $f(z)=f(m)+f(n)=f(n)\ne0$，所以 $n\in M^\perp$ 且 $f(n)\ne0$。把 $n$ 改记为 $z_0$，我们找到
$$ z_0\in M^\perp,\qquad f(z_0)\ne0. $$

对任意 $x\in H$，令
$$ w:=x-\frac{f(x)}{f(z_0)}\,z_0. $$
则 $f(w)=f(x)-\frac{f(x)}{f(z_0)}f(z_0)=0$，即 $w\in M$，而 $z_0\in M^\perp$，所以 $\langle w,z_0\rangle=0$。按第一变量展开：
$$ \langle x,z_0\rangle-\frac{f(x)}{f(z_0)}\,\|z_0\|^2=0, $$
于是
$$ f(x)=\frac{f(z_0)}{\|z_0\|^2}\,\langle x,z_0\rangle. $$
取
$$ y:=\frac{\overline{f(z_0)}}{\|z_0\|^2}\,z_0, $$
利用第二变量的共轭线性 $\langle x,\bar c z_0\rangle=c\langle x,z_0\rangle$（这里 $c=f(z_0)/\|z_0\|^2$），得
$$ \langle x,y\rangle=\frac{f(z_0)}{\|z_0\|^2}\langle x,z_0\rangle=f(x)\qquad(\forall x\in H). $$
存在性得证。

**范数。** 由 Cauchy–Schwarz，$|f(x)|=|\langle x,y\rangle|\le\|y\|\|x\|$，故 $\|f\|\le\|y\|$。若 $y\ne0$，取 $x=y$ 得 $f(y)=\langle y,y\rangle=\|y\|^2$，故 $\|f\|\ge\|y\|^2/\|y\|=\|y\|$；若 $y=0$，则 $f=0$，两边都是 $0$。所以 $\|f\|=\|y\|$。这也说明当 $y\ne0$ 时，$\|f\|$ 在 $x=y/\|y\|$ 处取到。

**共轭线性与等距。** 由内积对第二变量的共轭线性，
$$
f_{\lambda y+\mu z}(x)=\langle x,\lambda y+\mu z\rangle
=\bar\lambda\langle x,y\rangle+\bar\mu\langle x,z\rangle
=\bigl(\bar\lambda f_y+\bar\mu f_z\bigr)(x),
$$
所以 $\Phi(\lambda y+\mu z)=\bar\lambda\Phi(y)+\bar\mu\Phi(z)$。特别地 $\Phi(y)-\Phi(z)=f_{y-z}$，从而 $\|\Phi(y)-\Phi(z)\|=\|y-z\|$。存在性与唯一性合起来说明 $\Phi$ 是双射。$\square$

> [!WARNING] 不要和“线性”较劲
> 在复情形，由 Riesz 映射给出的这个“$\cong$”是**共轭线性**等距同构，不是复线性的：$f_y$ 对应 $y$，但 $i f_y$ 对应的是 $-i y$（因为 $f_{-iy}=\overline{-i}f_y=i f_y$）。若改用“对第二变量线性”的内积约定，公式会变成 $f(x)=\langle y,x\rangle$，但 $y\mapsto f$ 仍是共轭线性的（$\langle\lambda y,x\rangle=\bar\lambda\langle y,x\rangle$）；两种约定不能混用。本册从头到尾采用第一变量线性，所以公式固定为 $f(x)=\langle x,y\rangle$。几何上 $\ker f=y^\perp$。

## $\ell^p$ 的对偶：$(\ell^p)'\cong\ell^q$

**定理 9.7.2（$\ell^p$ 的连续对偶）**  
设 $1<p<\infty$，$q$ 满足 $\frac1p+\frac1q=1$。对 $b=(b_n)_{n\ge1}\in\ell^q$ 定义
$$ (\Phi(b))(a):=\sum_{n=1}^\infty b_n a_n\qquad(a=(a_n)\in\ell^p). $$
那么 $\Phi:\ell^q\to(\ell^p)'$ 是线性（复情形也是复线性）等距同构，即
$$ \textcolor{green}{(\ell^p)'\cong\ell^q,\qquad \|\Phi(b)\|_{(\ell^p)'}=\|b\|_q.} $$

**证明。** **良定义与范数上界。** 由 Hölder 不等式，$\sum |b_n a_n|\le\|b\|_q\|a\|_p<\infty$，故级数绝对收敛，$\Phi(b)$ 是线性泛函，且 $|\Phi(b)(a)|\le\|b\|_q\|a\|_p$，所以 $\|\Phi(b)\|\le\|b\|_q$。

**范数取等。** 设 $b\ne0$，令
$$ a_n:=|b_n|^{q-2}\overline{b_n}\quad(b_n\ne0),\qquad a_n:=0\quad(b_n=0), $$
即 $a_n b_n=|b_n|^q\ge0$ 且 $|a_n|=|b_n|^{q-1}$。由 $p(q-1)=q$，
$$ \sum|a_n|^p=\sum|b_n|^q=\|b\|_q^q<\infty, $$
所以 $a\in\ell^p$，且 $\|a\|_p=\|b\|_q^{q/p}=\|b\|_q^{q-1}$（因为 $\frac1p+\frac1q=1$ 推出 $\frac qp=q-1$）。于是
$$ (\Phi(b))(a)=\sum|b_n|^q=\|b\|_q^q, $$
从而 $\|\Phi(b)\|\ge\|b\|_q^q/\|b\|_q^{q-1}=\|b\|_q$。结合上界得 $\|\Phi(b)\|=\|b\|_q$。

**满射。** 任取 $f\in(\ell^p)'$。设 $e_n=(0,\dots,0,1,0,\dots)$ 是第 $n$ 位为 $1$ 的标准单位向量，令
$$ b_n:=f(e_n). $$
对任意只有有限个非零项的 $a=\sum_{n=1}^N a_n e_n$，有 $f(a)=\sum_{n=1}^N a_n b_n$。对每个 $N$，仍取 $a^{(N)}_n:=|b_n|^{q-2}\overline{b_n}$（$n\le N$），$n>N$ 时取 $0$。则
$$
\sum_{n=1}^N|b_n|^q=f(a^{(N)})\le\|f\|\,\|a^{(N)}\|_p
=\|f\|\left(\sum_{n=1}^N|b_n|^q\right)^{1/p}.
$$
若左边非零，两边除以 $(\sum_{n\le N}|b_n|^q)^{1/p}$，并注意 $1-\frac1p=\frac1q$，得
$$
\left(\sum_{n=1}^N|b_n|^q\right)^{1/q}\le\|f\|.
$$
令 $N\to\infty$，得 $b\in\ell^q$ 且 $\|b\|_q\le\|f\|$。有限支集序列在 $\ell^p$ 中稠密：因为对 $a\in\ell^p$，截断 $a^{(N)}=(a_1,\dots,a_N,0,\dots)$ 满足 $\|a-a^{(N)}\|_p^p=\sum_{n>N}|a_n|^p\to0$。$f$ 与 $\Phi(b)$ 都在 $\ell^p$ 上连续，并在所有 $e_n$ 上相等，因而在所有有限支集序列上相等，再由稠密性在整个 $\ell^p$ 上相等。所以 $f=\Phi(b)$，$\Phi$ 满射；并且 $\|f\|=\|\Phi(b)\|=\|b\|_q$。$\square$

> [!NOTE] 与 Hilbert Riesz 的对照；端点情形
> - $p=2$ 时 $q=2$，但定理里的配对是 $\sum a_n b_n$（对两个变量都线性），不是 Hilbert 内积 $\sum a_n\bar y_n$。若 $y$ 是 Riesz 表示向量，则 $b_n=\bar y_n$；这样 $\Phi(b)$ 对 $b$ 线性，而 $y\mapsto f_y$ 对 $y$ 共轭线性，两者不矛盾。
> - $p=1$，$q=\infty$ 时同样有 $(\ell^1)'\cong\ell^\infty$（把 Hölder 换成 $\sum|b_na_n|\le\|b\|_\infty\|a\|_1$，取等时用符号/相位选 $a_n$）。但 $(\ell^\infty)'$ 比 $\ell^1$ 大得多：9.6 节用 Hahn–Banach 造出的 Banach 极限就是 $\ell^1$ 之外的连续泛函。所以不要写 $(\ell^\infty)'\cong\ell^1$。

## $C(K)'$ 与 Riesz–Markov 表示定理

设 $K$ 是非空紧致 Hausdorff 空间，$C(K)$ 是 $K$ 上 $\mathbb F$-值连续函数配确界范数 $\|f\|_\infty=\sup_{x\in K}|f(x)|$。9.2 节已经知道 $C(K)$ 是 Banach 空间。记 $\mathcal B(K)$ 为 $K$ 的 Borel $\sigma$-代数，即包含所有开集的最小 $\sigma$-代数（一年级测度单元）。

**定义 9.7.3（正则 Borel 测度与全变差）**  
$\mathcal B(K)$ 上的有限正测度 $\nu$（即 $\nu(K)<\infty$）叫正则的，如果对每个 $E\in\mathcal B(K)$ 都有
$$
\nu(E)=\inf\{\nu(U):E\subseteq U,\ U\text{ 开}\}
=\sup\{\nu(F):F\subseteq E,\ F\text{ 紧}\}.
$$
有限符号测度（$\mathbb F=\mathbb R$）或复测度（$\mathbb F=\mathbb C$）是取值于 $\mathbb F$ 的可数可加函数 $\mu:\mathcal B(K)\to\mathbb F$。它的全变差定义为
$$
|\mu|(E):=\sup\left\{\sum_{j=1}^n|\mu(E_j)|:\ n\ge1,\ E=\bigsqcup_{j=1}^n E_j,\ E_j\in\mathcal B(K)\right\},
$$
并设 $\|\mu\|:=|\mu|(K)<\infty$。称 $\mu$ 正则，如果正测度 $|\mu|$ 正则。所有这样的 $\mu$ 组成向量空间 $M(K)$，配范数 $\|\mu\|=|\mu|(K)$。

**定理 9.7.4（Riesz–Markov–Kakutani 表示定理）**  
设 $K$ 是非空紧致 Hausdorff 空间。映射
$$
\Psi:M(K)\to C(K)',\qquad
(\Psi(\mu))(f):=I_\mu(f):=\int_K f\,d\mu
$$
是线性等距同构：每个 $\Lambda\in C(K)'$ 都唯一地对应一个有限正则 Borel 测度 $\mu$，使得
$$
\textcolor{green}{\Lambda(f)=\int_K f\,d\mu\quad(\forall f\in C(K)),\qquad
\|\Lambda\|_{C(K)'}=|\mu|(K).}
$$
$\mathbb R$ 情形 $M(K)$ 是有限正则符号测度空间；$\mathbb C$ 情形是有限正则复测度空间。特别地，$M(K)$ 配全变差范数也是 Banach 空间。

### 测度从哪里来：证明地图

这个定理最容易被误读成“先有一个测度，再对函数积分”。恰好相反：**测度是从泛函 $\Lambda$ 身上长出来的**。下面以实线性泛函为主，给出地图级证明思路。

**第一步：先设 $\Lambda$ 是正泛函。** 即 $f\ge0$（逐点）蕴含 $\Lambda(f)\ge0$。这时先对开集 $U\subseteq K$ 定义
$$ \textcolor{blue}{\mu(U):=\sup\{\Lambda(g):g\in C(K),\ 0\le g\le1,\ \operatorname{supp}g\subseteq U\}}, $$
其中 $\operatorname{supp}g=\overline{\{x:g(x)\ne0\}}$。直观上，$\mu(U)$ 是“用支集缩在 $U$ 里的 $0$ 到 $1$ 之间的连续函数去量 $\Lambda$”所得的最大读数。立刻有 $\mu(\varnothing)=0$，且
$$ \mu(K)=\Lambda(1)=\|\Lambda\|. $$
这里 $\mu(K)=\Lambda(1)$ 是因为 $g\equiv1$ 可取到，而 $0\le g\le1$ 时由正性 $\Lambda(g)\le\Lambda(1)$；$\|\Lambda\|=\Lambda(1)$ 则是因为 $|\Lambda(f)|\le\Lambda(|f|)\le\Lambda(1)\|f\|_\infty$，并且 $f\equiv1$ 时取到等号。

**第二步：从开集到外测度。** 对任意 $E\subseteq K$ 定义
$$ \mu^*(E):=\inf\{\mu(U):E\subseteq U,\ U\text{ 开}\}. $$
它是外测度（单调、可数次可加）。可数次可加的证明正好用到紧致性：若 $E\subseteq\bigcup_n E_n$，取开集 $U_n\supseteq E_n$ 使 $\mu(U_n)$ 接近 $\mu^*(E_n)$，则 $U=\bigcup_n U_n$ 盖住 $E$。任取支集在 $U$ 中的 $g$（$0\le g\le1$），$\operatorname{supp}g$ 紧，所以被有限个 $U_{n_1},\dots,U_{n_m}$ 盖住；由紧致 Hausdorff 空间的正规性与 Urysohn 引理，可在这有限个开集上作单位分解 $h_1+\dots+h_m=1$（在 $\operatorname{supp}g$ 上），且 $0\le h_i\le1$、$\operatorname{supp}h_i\subseteq U_{n_i}$。于是 $g=\sum_i g h_i$，每个 $g h_i$ 在 $\mu(U_{n_i})$ 的定义里是可取函数，故 $\Lambda(g)=\sum_i\Lambda(gh_i)\le\sum_i\mu(U_{n_i})\le\sum_n\mu(U_n)$。对 $g$ 取上确界得 $\mu(U)\le\sum_n\mu(U_n)$，再令逼近误差趋于 $0$，得 $\mu^*(E)\le\sum_n\mu^*(E_n)$。

**第三步：Carathéodory 可测与正则性。** 把一年级/二年级学过的 Carathéodory 构造用在这里：令 $\mathcal M$ 为所有满足
$$ \mu^*(A)=\mu^*(A\cap E)+\mu^*(A\setminus E)\qquad(\forall A\subseteq K) $$
的集合 $E$ 组成的族。用 Urysohn 引理把紧集与不交闭集用连续函数分开，可以验证每个开集（从而每个 Borel 集）都属于 $\mathcal M$；Carathéodory 定理给出 $\mu:=\mu^*|_{\mathcal M}$ 是可数可加测度。外正则性由 $\mu^*$ 的定义直接成立：对开集 $U$，任何覆盖它的开集 $V$ 满足 $\mu(V)\ge\mu(U)$，取 $V=U$ 即得 $\mu^*(U)=\mu(U)$。内正则性由有限性与补集得到：对 Borel 集 $E$ 和 $\varepsilon>0$，对 $K\setminus E$ 取开集 $U\supseteq K\setminus E$ 且 $\mu(U)\le\mu(K\setminus E)+\varepsilon$，则 $F:=K\setminus U$ 是紧集，$F\subseteq E$，且
$$ \mu(F)=\mu(K)-\mu(U)\ge\mu(K)-\mu(K\setminus E)-\varepsilon=\mu(E)-\varepsilon. $$
所以 $\mu$ 是有限正则 Borel 正测度。

**第四步：验证积分等于 $\Lambda$。** 先看实值 $f\in C(K)$ 且 $0\le f\le1$。对任意 $n\ge1$，令 $U_k:=\{x\in K:f(x)>k/n\}$（$k=0,1,\dots,n-1$），它们都是开集。逐点检查可得“分层夹逼”
$$ f(x)\le\frac1n\sum_{k=0}^{n-1}\mathbf 1_{U_k}(x)\le f(x)+\frac1n\qquad(x\in K). $$
对每个 $k$ 取 $g_k\in C(K)$ 满足 $0\le g_k\le1$、$\operatorname{supp}g_k\subseteq U_k$ 且 $\Lambda(g_k)>\mu(U_k)-1/n$（$\mu(U_k)=0$ 时取 $g_k=0$），令 $g=\frac1n\sum_{k=0}^{n-1}g_k$。因为 $g_k(x)\ne0$ 迫使 $x\in U_k$ 即 $f(x)>k/n$，在 $f(x)=t$ 处非零的 $g_k$ 至多有 $nt+1$ 个（$t>0$），$t=0$ 时一个也没有，所以
$$ g(x)\le f(x)+\frac1n\qquad(x\in K). $$
于是
$$
\int_K f\,d\mu\le\frac1n\sum_{k=0}^{n-1}\mu(U_k)
\le\Lambda(g)+\frac1n
\le\Lambda(f)+\frac1n\Lambda(1)+\frac1n.
$$
令 $n\to\infty$ 得 $\int f\,d\mu\le\Lambda(f)$。再把同一结论用在 $1-f$ 上：由 $\Lambda(1)=\mu(K)=\int_K1\,d\mu$，
$$
\mu(K)-\int f\,d\mu=\int(1-f)\,d\mu\le\Lambda(1-f)=\mu(K)-\Lambda(f),
$$
所以 $\Lambda(f)\le\int f\,d\mu$。因此 $\Lambda(f)=\int f\,d\mu$ 对 $0\le f\le1$ 成立；一般实值连续函数减去常数（或写正部减负部）即得全部实值 $f$。复值函数拆成实部与虚部即可。

**第五步：一般实/复泛函。** 对实线性 $\Lambda\in C(K)'$，用 Jordan 分解写成两个正泛函之差 $\Lambda=\Lambda^+-\Lambda^-$（例如对 $f\ge0$ 令 $\Lambda^+(f)=\sup\{\Lambda(g):0\le g\le f\}$）。对 $\Lambda^\pm$ 分别用第一到第四步造出正测度 $\mu^\pm$，令 $\mu=\mu^+-\mu^-$。Jordan 分解保证 $\mu^+,\mu^-$ 互相奇异且 $|\mu|=\mu^++\mu^-$，于是
$$ \|\Lambda\|=\Lambda^+(1)+\Lambda^-(1)=\mu^+(K)+\mu^-(K)=|\mu|(K). $$
对复线性 $\Lambda$，把 $\Lambda$ 限制在实值连续函数上，实部与虚部是两个实线性泛函 $\Lambda_1,\Lambda_2$；分别造出实符号测度 $\mu_1,\mu_2$，令 $\mu=\mu_1+i\mu_2$；由 $\Lambda(f)=\Lambda(u)+i\Lambda(v)$（$f=u+iv$，$u,v$ 实值）与积分的线性得 $\Lambda(f)=\int f\,d\mu$。范数等式 $|I_\mu(f)|\le\|f\|_\infty|\mu|(K)$ 给出一边，反向用极分解 $d\mu=h\,d|\mu|$（$|h|=1$）并让连续函数在 $L^1(|\mu|)$ 中逼近 $\bar h$ 得到（连续函数在 $L^1(|\mu|)$ 中稠密，来自正则性与 Urysohn 引理）。

**第六步：唯一性。** 若 $\int f\,d\mu=0$ 对一切 $f\in C(K)$ 成立，要证 $\mu=0$。任取 Borel 集 $E$ 与 $\varepsilon>0$。由 $|\mu|$ 的正则性，取紧集 $F\subseteq E$ 和开集 $O\supseteq E$ 使 $|\mu|(O\setminus F)<\varepsilon$。$K$ 紧致 Hausdorff 因而正规，由 Urysohn 引理取 $f\in C(K)$，$0\le f\le1$，$f|_F=1$，$\operatorname{supp}f\subseteq O$。则
$$ \mu(F)=-\int_{O\setminus F}f\,d\mu\quad(\text{因为 }0=\int f\,d\mu=\mu(F)+\int_{O\setminus F}f\,d\mu), $$
所以 $|\mu(F)|\le|\mu|(O\setminus F)<\varepsilon$，进而
$$ |\mu(E)|\le|\mu(F)|+|\mu|(E\setminus F)<\varepsilon+|\mu|(O\setminus F)<2\varepsilon. $$
令 $\varepsilon\to0$ 得 $\mu(E)=0$，所以 $\mu=0$。唯一性得证。$\square$

> [!IMPORTANT] 账本与前提：Riesz–Markov 用了什么
> 1. **测度论前提**（一年级/二年级）：Borel $\sigma$-代数、有限测度、外测度与 Carathéodory 延拓、Lebesgue 积分、简单/分层逼近、Jordan 分解与复测度的极分解（Radon–Nikodym）；这些是经典测度论工具，证明中用到的选择与完备性要按前册账本理解。
> 2. **拓扑前提**：紧致 Hausdorff 空间的正规性、Urysohn 引理、单位分解；它们在 ZFC 中证明，使用了选择原则（AC 的标准形式，如选取 Urysohn 函数与覆盖细化）。本定理整体记入附录 B 的 ZFC/AC 账页。
> 3. **没有预先假设测度**：测度由泛函在“支集躲进开集的 $0$–$1$ 连续函数”上的取值（上确界）制造出来；Carathéodory 把它变成定义在 Borel 集上的可数可加测度；正则性来自紧致性与外测度定义；唯一性来自正则性 + Urysohn。
> 4. **Hahn–Banach 在哪里**：正泛函的测度构造本身不用 HB；但 9.6 的 HB 保证 $\ell^\infty$ 上存在测度写不出密度的怪泛函（Banach 极限），提醒我们 $C(K)'$ 比 $L^1(K)$ 大得多。对于局部紧但非紧的 Hausdorff 空间，通常要把 $C(K)$ 换成 $C_0(K)$ 并修改条件（如允许无穷全变差或放宽测度的有限性）；对更一般的非紧致空间需另选函数空间，不能把本定理原样搬过去。

### 两个 Hilbert / $C(K)$ 对偶的对照

| | Hilbert Riesz | $C(K)$ Riesz–Markov |
| --- | --- | --- |
| 空间 | $H$（Hilbert） | $C(K)$，$K$ 紧致 Hausdorff（Banach） |
| 对偶 | $H'$ | $C(K)'$ |
| 表示对象 | $y\in H$ | 有限正则 Borel 测度 $\mu\in M(K)$ |
| 配对公式 | $f_y(x)=\langle x,y\rangle$ | $I_\mu(f)=\int_K f\,d\mu$ |
| 对应映射 | $y\mapsto f_y$：实情形线性，复情形共轭线性 | $\mu\mapsto I_\mu$：线性 |
| 范数 | $\|f_y\|=\|y\|$ | $\|I_\mu\|=\|\mu\|$ |
| 核心构造 | 投影定理（$\ker f$ 的垂直方向） | 开集上的上确界 + Carathéodory + Urysohn |

**例 9.7.5（$K=[0,1]$ 上的测度）**  
- $\Lambda(f)=\int_0^1f(t)\,dt$ 对应 Lebesgue 测度 $dt$，范数 $1$；
- 求值 $\Lambda(f)=f(x_0)$ 对应 Dirac 测度 $\delta_{x_0}$（$x_0\in E$ 时值为 $1$，否则为 $0$），范数 $1$；
- $\Lambda(f)=f(0)-2f(1)$ 对应 $\mu=\delta_0-2\delta_1$，全变差 $|\mu|([0,1])=1+2=3$，所以 $\|\Lambda\|=3$；
- 若 $h\in L^1([0,1])$，则 $\Lambda_h(f)=\int_0^1 f(t)h(t)\,dt$ 对应测度 $h\,dt$；但 $\delta_0$ 这样的测度不能写成任何 $L^1$ 密度 $h\,dt$（见练习 5）。

## 小试牛刀

1. 在 $H=\mathbb C^2$ 上取标准内积（第一变量线性），令 $f(x_1,x_2)=2x_1+(1-i)x_2$。求 $y\in H$ 使 $f(x)=\langle x,y\rangle$，求 $\|f\|$，并验证 $f_{iy}=-i f_y$ 以说明 $y\mapsto f_y$ 的共轭线性。
2. 设 $1<p<\infty$，$\frac1p+\frac1q=1$，$b\in\ell^q$ 非零。验证在 $\ell^p$ 对偶的证明中取 $a_n=|b_n|^{q-2}\overline{b_n}$ 时有 $a\in\ell^p$ 且 $\|a\|_p=\|b\|_q^{q-1}$，并说明为什么 $p=2$ 时 Riesz 表示向量是 $y=(\bar b_n)$。
3. 在 $C([0,1])$（确界范数）上写出下列泛函对应的正则 Borel 测度，并求范数：
   (1) $\Lambda_1(f)=\int_0^1 x f(x)\,dx-2f(1)$；
   (2) $\Lambda_2(f)=\frac{f(0)+f(1)}2$；
   (3) $\Lambda_3(f)=\int_0^1(1-x)f(x)\,dx$。
4. 设 $K$ 紧致 Hausdorff，$\Lambda\in C(K)'$ 是正泛函。按正文的定义，对开集 $U\subseteq K$ 令 $\mu(U)=\sup\{\Lambda(g):g\in C(K),0\le g\le1,\operatorname{supp}g\subseteq U\}$。证明：(1) $U\subseteq V$（均开）时 $\mu(U)\le\mu(V)$；(2) $\mu(K)=\Lambda(1)=\|\Lambda\|$。
5. 证明不存在 $h\in L^1([0,1])$，使得 $f(0)=\int_0^1f(x)h(x)\,dx$ 对一切 $f\in C([0,1])$ 成立。这说明什么？

> [!SUCCESS]- 答案与提示
> 1. 需要 $\langle x,y\rangle=x_1\bar y_1+x_2\bar y_2=2x_1+(1-i)x_2$，所以 $\bar y_1=2$，$\bar y_2=1-i$，即 $y=(2,1+i)$。范数 $\|y\|=\sqrt{|2|^2+|1+i|^2}=\sqrt{4+2}=\sqrt6$，由定理 9.7.1 得 $\|f\|=\sqrt6$（也可由 Cauchy–Schwarz 得 $\|f\|\le\sqrt6$，取 $x=y/\|y\|$ 取到等号）。$f_{iy}(x)=\langle x,iy\rangle=\bar i\langle x,y\rangle=-i f_y(x)$，所以 $f_{iy}=-i f_y$；更一般地 $f_{\lambda y}=\bar\lambda f_y$，这正是共轭线性。
> 2. $a_n b_n=|b_n|^q$ 是非负实数，$|a_n|=|b_n|^{q-1}$，故 $\sum|a_n|^p=\sum|b_n|^{p(q-1)}$。由 $\frac1p+\frac1q=1$ 得 $p+q=pq$，从而 $p(q-1)=q$（例如两边乘 $p$：$pq-p=p(q-1)$，而 $p+q=pq$ 给 $pq-p=q$）。于是 $\|a\|_p^p=\|b\|_q^q$，$\|a\|_p=\|b\|_q^{q/p}$；又 $\frac qp=q-1$，故 $\|a\|_p=\|b\|_q^{q-1}$。$p=2$ 时 $q=2$，$\Phi(b)(a)=\sum a_n b_n$；要让它等于 Hilbert 内积 $\langle a,y\rangle=\sum a_n\bar y_n$，需 $\bar y_n=b_n$，即 $y_n=\bar b_n$；这也解释了为什么 $\Phi$ 对 $b$ 线性而 Riesz 映射 $y\mapsto f_y$ 对 $y$ 共轭线性。
> 3. (1) 测度为 $\mu_1=x\,dx-2\delta_1$；连续部分 $x\,dx$ 与点测度 $2\delta_1$ 互相奇异，所以 $|\mu_1|=x\,dx+2\delta_1$，$\|\Lambda_1\|=|\mu_1|([0,1])=\frac12+2=\frac52$。(2) $\mu_2=\frac12(\delta_0+\delta_1)$，$\|\Lambda_2\|=\frac12+\frac12=1$。(3) $\mu_3=(1-x)\,dx$ 是非负测度，$\|\Lambda_3\|=\int_0^1(1-x)\,dx=\frac12$。
> 4. (1) 若 $U\subseteq V$，支集在 $U$ 中的可取 $g$ 也以 $V$ 为支集容器，所以 $\{g:0\le g\le1,\operatorname{supp}g\subseteq U\}\subseteq\{g:0\le g\le1,\operatorname{supp}g\subseteq V\}$，取 $\Lambda$ 后的上确界满足 $\mu(U)\le\mu(V)$。(2) $g\equiv1$ 满足 $0\le g\le1$ 且 $\operatorname{supp}g=K\subseteq K$，故 $\mu(K)\ge\Lambda(1)$。反之对任意可取 $g$ 有 $0\le g\le1$，正性给出 $\Lambda(1-g)\ge0$，所以 $\Lambda(g)\le\Lambda(1)$；取上确界得 $\mu(K)\le\Lambda(1)$，故 $\mu(K)=\Lambda(1)$。又对实值 $f$ 且 $\|f\|_\infty\le1$，$f\le|f|$ 且 $-f\le|f|$，正性给出 $\pm\Lambda(f)=\Lambda(\pm f)\le\Lambda(|f|)\le\Lambda(1)$，所以 $|\Lambda(f)|\le\Lambda(1)$。复值 $f$ 取 $\theta$ 使 $e^{-i\theta}\Lambda(f)=|\Lambda(f)|$，写 $e^{-i\theta}f=g+ih$（$g,h$ 实值）；正泛函在实值函数上取实值，故 $|\Lambda(f)|=\Lambda(e^{-i\theta}f)=\Lambda(g)$，且 $g\le|f|$，于是 $|\Lambda(f)|=\Lambda(g)\le\Lambda(|f|)\le\Lambda(1)$。因此对一切 $\|f\|_\infty\le1$ 有 $|\Lambda(f)|\le\Lambda(1)$，即 $\|\Lambda\|\le\Lambda(1)$；而 $f\equiv1$ 给出 $\|\Lambda\|\ge|\Lambda(1)|=\Lambda(1)$，故 $\|\Lambda\|=\Lambda(1)$。
> 5. 反设这样的 $h$ 存在。取连续函数 $f_n$ 满足 $0\le f_n\le1$、$f_n(0)=1$、$\operatorname{supp}f_n\subseteq[0,1/n]$（例如在 $[0,1/(2n)]$ 上取 $1$、在 $[1/n,1]$ 上取 $0$ 的折线函数）。则 $f_n\to0$ 逐点（除 $x=0$ 外），且 $|f_n h|\le|h|\in L^1$，由控制收敛定理 $\int_0^1f_n(x)h(x)\,dx\to0$。但按假设它应等于 $f_n(0)=1$ 对一切 $n$ 成立，矛盾。这说明点求值泛函 $\delta_0$ 不能由任何 $L^1$ 密度 $h\,dx$ 表示；$C([0,1])'$ 严格大于 $L^1([0,1])$ 通过 $h\mapsto\int fh$ 嵌入的像，而 Riesz–Markov 把 $\delta_0$ 解释为正则 Borel 测度 $\delta_0$。
