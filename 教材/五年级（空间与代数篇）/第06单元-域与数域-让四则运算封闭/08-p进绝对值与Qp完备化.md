# 6.8 $p$-进绝对值、$\mathbb Q_p$ 的完备化、Ostrowski 定理（地图）

小朋友，通常的绝对值量一个数“离 $0$ 多远”，数越大越“大”。还有另一把尺子：它不看数有多大，而看分子分母含多少个素因子 $p$——含 $p$ 越多反而越小。这把尺子给出超度量距离，补上 $\mathbb Q$ 的洞之后得到与 $\mathbb R$ 截然不同的域 $\mathbb Q_p$。这一节把尺子、完备化、展开式和 Ostrowski 定理依次说清。

## $p$-进赋值与 $p$-进绝对值

固定素数 $p$。每个 $x\in\mathbb Q^\times$ 唯一写成 $x=p^k\frac ab$，其中 $k\in\mathbb Z$，$a,b\in\mathbb Z$ 且 $p\nmid a,b$（唯一性：若 $p^ka/b=p^{k'}a'/b'$，则 $p^{k-k'}ab'=a'b$，比较两边 $p$ 的因子个数得 $k=k'$）。定义 $\textcolor{blue}{v_p(x)=k}$，并约定 $v_p(0)=+\infty$，且 $\infty>n$、$n+\infty=\infty+\infty=\infty$。

**命题 6.8.1（赋值的基本性质）** 对任意 $x,y\in\mathbb Q$：
1. $v_p(xy)=v_p(x)+v_p(y)$；
2. $v_p(x+y)\ge\min\{v_p(x),v_p(y)\}$；
3. 若 $v_p(x)\ne v_p(y)$，则 $v_p(x+y)=\min\{v_p(x),v_p(y)\}$；
4. $v_p(-x)=v_p(x)$。

**证明。** 1、4 由标准形相乘、取负直接得。2、3：$x=0$ 或 $y=0$ 时直接验；设 $m=v_p(x)\le n=v_p(y)$，写 $x=p^mu$、$y=p^nv$，$u,v$ 是 $p$-进单位（分子分母都不含 $p$）。若 $m=n$，$x+y=p^m(u+v)$，而 $u+v$ 分母不被 $p$ 整除、分子为整数，故 $v_p(x+y)\ge m$。若 $m<n$，通分写 $u=a/b$、$v=c/b$（$p\nmid b$），则 $u+p^{n-m}v=(a+p^{n-m}c)/b$，分子不被 $p$ 整除，所以 $v_p(x+y)=m$。这也证明了第 3 条。$\square$

定义 $\textcolor{blue}{|x|_p=p^{-v_p(x)}}$（$x\ne0$），$|0|_p=0$。

**命题 6.8.2（$p$-进绝对值）** 对任意 $x,y\in\mathbb Q$：$|x|_p\ge0$ 且 $|x|_p=0\iff x=0$；$|xy|_p=|x|_p|y|_p$；并且满足**超度量不等式**
$$|x+y|_p\le\max\{|x|_p,|y|_p\},$$
当 $|x|_p\ne|y|_p$ 时取等号。因此普通三角不等式 $|x+y|_p\le|x|_p+|y|_p$ 也成立。

**证明。** 前两条直接由指数得。若 $x+y\ne0$，由 $v_p(x+y)\ge\min\{v_p(x),v_p(y)\}$ 及 $t\mapsto p^{-t}$ 递减得 $|x+y|_p\le p^{-\min}=\max\{|x|_p,|y|_p\}$；在 $v_p(x)\ne v_p(y)$ 时取等。最后 $\max\{a,b\}\le a+b$（$a,b\ge0$）。$\square$

例如 $p=5$：$|5|_5=\frac15$，$|25|_5=\frac1{25}$，$|\frac15|_5=5$，$|4|_5=|6|_5=1$。对一切整数 $n$ 有 $|n|_p\le1$，而 $|p^k|_p=p^{-k}\to0$。称满足 $|x+y|\le\max\{|x|,|y|\}$ 的绝对值为**非阿基米德绝对值**；通常绝对值（记作 $|\cdot|_\infty$）不满足它，称为阿基米德的。注意这是**绝对值**的性质，与第 6.7 节有序域的“阿基米德性”是不同语境（但 $|n|_p\le1$ 与有序域中自然数无界恰好相反）。

**超度量三角形都是等腰的。** 对三点 $x,y,z$，令 $a=d_p(x,y),b=d_p(y,z),c=d_p(x,z)$。若 $a\ne b$，不妨 $a<b$，则 $b\le\max\{a,c\}$ 给 $c\le b$（若 $c<b$ 则 $b\le\max\{a,c\}<b$ 矛盾），故 $c=b=\max\{a,b\}$。即任意三点中若两条边不等，第三条边必等于较长者；所以没有不等边三角形。

**乘积公式。** 对 $x\in\mathbb Q^\times$，写 $x=\pm\prod_q q^{k_q}$（有限多个素数），则 $|x|_\infty=\prod_q q^{k_q}$，$|x|_q=q^{-k_q}$，其余 $|x|_p=1$，故
$$|x|_\infty\prod_p|x|_p=1.$$

## 从距离到 $\mathbb Q_p$：完备化

令 $d_p(x,y)=|x-y|_p$。由命题 6.8.2，$d_p$ 是度量且 $d_p(x,z)\le\max\{d_p(x,y),d_p(y,z)\}$。按第 1.4 节对 $(\mathbb Q,d_p)$ 作完备化：对 Cauchy 列定义 $(x_n)\sim(y_n)\iff|x_n-y_n|_p\to0$，得到 $\mathbb Q_p$，元素记 $[a_n]$，度量为 $d_p([a_n],[b_n])=\lim_n|a_n-b_n|_p$。$\mathbb Q$ 通过常值列等距嵌入且稠密，$\mathbb Q_p$ 关于 $d_p$ 完备。

**定理 6.8.3（$\mathbb Q_p$ 是域）** 在 Cauchy 列上逐项定义 $[a_n]+[b_n]=[a_n+b_n]$、$[a_n][b_n]=[a_nb_n]$，并令 $|[(a_n)]|_p=\lim_n|a_n|_p$。则 $\mathbb Q_p$ 是交换域，包含 $\mathbb Q$ 为子域；$|\cdot|_p$ 良定义并满足绝对值公理与超度量不等式，延拓 $\mathbb Q$ 上的 $|\cdot|_p$。

**证明。** Cauchy 列有界：取 $N$ 使 $n\ge N$ 时 $|a_n-a_N|<1$，则 $n\ge N$ 时 $|a_n|\le\max(|a_N|,1)$，前有限项再取最大。若 $a_n\sim a_n'$、$b_n\sim b_n'$，则和的差趋于 $0$；又取公共界 $C$，有
$$|a_nb_n-a_n'b_n'|\le C|b_n-b_n'|+C|a_n-a_n'|\to0,$$
故运算良定义；交换、结合、分配律逐项继承自 $\mathbb Q$，零元 $[0]$、单位 $[1]$。  
设 $[a_n]\ne[0]$，则存在 $\varepsilon>0$，使任意 $N$ 都有某个 $n\ge N$ 满足 $|a_n|\ge\varepsilon$。取 $M$ 使 $m,n\ge M\Rightarrow|a_m-a_n|<\varepsilon/2$，再取 $n_0\ge M$ 使 $|a_{n_0}|\ge\varepsilon$；则 $m\ge M$ 时 $|a_m|\ge|a_{n_0}|-|a_m-a_{n_0}|>\varepsilon/2$。对 $n\ge M$ 令 $b_n=1/a_n$（$n<M$ 任意补值），则
$$|b_m-b_n|=\frac{|a_n-a_m|}{|a_ma_n|}\le\frac{4}{\varepsilon^2}|a_m-a_n|\to0,$$
且 $a_nb_n=1$（$n\ge M$），故 $[a_n][b_n]=[1]$：每个非零元可逆，且同理非零元乘积非零，所以是域。  
最后 $|a_n|_p$ 是实 Cauchy 列（$\bigl||a_m|-|a_n|\bigr|\le|a_m-a_n|$）故极限存在；等价列极限相同，所以 $|\cdot|_p$ 良定义。对逐项不等式 $|a_n+b_n|\le\max(|a_n|,|b_n|)$、$|a_nb_n|=|a_n||b_n|$ 取极限即得公理。$\square$

**定理 6.8.4（$p$-进展开）** 每个 $x\in\mathbb Q_p$ 都有唯一的标准展开
$$x=\sum_{k=-N}^{\infty}a_kp^k,\qquad N\ge0,\ a_k\in\{0,1,\dots,p-1\},$$
其中约定：$x=0$ 时取 $N=0$ 且所有 $a_k=0$；$x\in\mathbb Z_p$ 时取 $N=0$（非负次项允许前导零）；$x\notin\mathbb Z_p$ 时取最小的 $N\ge1$ 使 $|p^Nx|_p\le1$，此时必有首位 $a_{-N}\ne0$。如果把 $N$ 改大并在前面补零，得到的视为同一展开的非标准写法。级数在 $d_p$ 下收敛。特别地 $\mathbb Z_p:=\{x\in\mathbb Q_p:|x|_p\le1\}$ 是子环，等于 $\{\sum_{k\ge0}a_kp^k\}$，称为 $p$-进整数环，并且 $\mathbb Q_p=\bigcup_{N\ge0}p^{-N}\mathbb Z_p=\mathbb Z_p[1/p]$。

**证明要点。** 先看 $x\in\mathbb Z_p$。对每个 $n\ge1$，由 $\mathbb Q$ 稠密取 $r\in\mathbb Q$ 使 $|x-r|_p\le p^{-n}$；强三角不等式给 $|r|_p\le1$。写最简分数 $r=a/b$，则 $p\nmid b$，取 $t$ 使 $bt\equiv1\pmod{p^n}$，则 $r-at$ 分子被 $p^n$ 整除、分母为 $p$-进单位，故 $|r-at|_p\le p^{-n}$。取 $A_n\in\{0,\dots,p^n-1\}$ 为 $at$ 模 $p^n$ 的余数，则 $|x-A_n|_p\le p^{-n}$。唯一性：两个这样的整数之差 $A_n-A_n'$ 满足 $|A_n-A_n'|_p\le p^{-n}$，即 $p^n\mid(A_n-A_n')$；但通常绝对值 $|A_n-A_n'|_\infty<p^n$，所以 $A_n=A_n'$。写 $A_n=\sum_{k=0}^{n-1}a_kp^k$，由 $|x-A_{n+1}|_p\le p^{-(n+1)}\le p^{-n}$ 和唯一性知 $A_{n+1}\equiv A_n\pmod{p^n}$，低位数字稳定；$|x-A_n|_p\le p^{-n}\to0$ 给 $x=\lim A_n=\sum_{k\ge0}a_kp^k$。  
反之，数字级数的部分和相邻之差属于 $p^{n+1}\mathbb Z_p$、其 $p$-进绝对值 $\le p^{-(n+1)}\to0$，故是 Cauchy 列，在完备的 $\mathbb Q_p$ 中收敛；若两个数字序列首个不同位置为 $k_0$，差在 $p^{k_0}$ 位的系数是 $1-p,\dots,p-1$ 中非零数，不被 $p$ 整除，故差非零，唯一性成立。  
对一般 $x\ne0$，若 $x\in\mathbb Z_p$ 就取 $N=0$，用上面的展开；若 $x\notin\mathbb Z_p$，取使 $|p^Nx|_p\le1$ 的最小 $N\ge1$，令 $y=p^Nx\in\mathbb Z_p$ 并写 $y=\sum_{k\ge0}a_kp^k$。若 $a_0=0$，则 $y=pz$，其中 $z=\sum_{k\ge1}a_kp^{k-1}\in\mathbb Z_p$，于是 $|p^{N-1}x|_p=|z|_p\le1$，与 $N$ 的最小性矛盾；故 $a_0\ne0$，且 $|y|_p=|a_0+p(\cdots)|_p=1$（$|a_0|_p=1$ 而尾项 $p$-进绝对值 $\le p^{-1}$），于是 $|x|_p=p^N$、$a_{-N}=a_0\ne0$。除以 $p^N$ 得 $x=\sum_{k=-N}^\infty a_kp^k$，标准展开存在。唯一性：对 $x\notin\mathbb Z_p$，标准展开的首项 $a_{-N}\ne0$ 给出 $|x|_p=p^N$，故 $N$ 由 $x$ 唯一决定；乘回 $p^N$ 后化为 $\mathbb Z_p$ 中的数字展开，由上面已证的唯一性知各位数字相同。对 $x\in\mathbb Z_p$（含 $x=0$），标准约定 $N=0$，其数字展开也由 $\mathbb Z_p$ 的情形唯一。把 $N$ 增大并在前头补零不改变值，只是同一展开的非标准写法。$\mathbb Z_p$ 对加法（强三角）、乘法（$|xy|=|x||y|$）封闭。任意 $x$ 乘适当 $p^N$ 落入 $\mathbb Z_p$，故 $\mathbb Q_p=\bigcup_Np^{-N}\mathbb Z_p$。$\square$

**例子。** 1. 对任意素数 $p$，$-1=\sum_{k=0}^\infty(p-1)p^k$：部分和 $(p-1)(1+\cdots+p^{n-1})=p^n-1$，与 $-1$ 差 $p^n$，绝对值 $p^{-n}\to0$。  
2. 在 $\mathbb Q_5$ 中 $\frac12=3+2\cdot5+2\cdot5^2+2\cdot5^3+\cdots$：因为 $|5|_5<1$，几何级数 $\sum_{k\ge0}5^k=1/(1-5)=-1/4$，故右边 $=3+2\cdot5\cdot(-1/4)=3-\frac52=\frac12$。  
3. 在 $\mathbb Q_5$ 中 $\frac1{10}=\frac15\cdot\frac12=3\cdot5^{-1}+2+2\cdot5+2\cdot5^2+\cdots$，有负次项，所以不是 $5$-进整数（$|\frac1{10}|_5=5$）。  
4. 在 $\mathbb Q_3$ 中 $\frac12=2+1\cdot3+1\cdot3^2+\cdots$，因为 $2+3/(1-3)=2-\frac32=\frac12$。

> [!NOTE] 有理数与不可数多
> 与十进制类似，有理数 $a/b$ 的 $p$-进展开最终循环（对长除法的余数用抽屉原理），反之最终循环的展开是有理数。所以有理数在 $\mathbb Q_p$ 中只占可数多个；而数字序列有 $p^{\aleph_0}$ 个，故 $\mathbb Q_p$ 不可数，其中有大量元素不是有理数，也不是 $\mathbb Q$ 上的代数元（$\mathbb Q_p$ 中在 $\mathbb Q$ 上代数的元素全体可数：$\mathbb Q[x]$ 可数，每个多项式在域中只有有限多个根）。

## $\mathbb Q_p$ 不是有序域，也不是数域

**命题 6.8.5（Hensel 引理，$p$ 为奇素数）** 设 $f\in\mathbb Z[x]$、$a\in\mathbb Z$，若 $f(a)\equiv0\pmod p$ 且 $f'(a)\not\equiv0\pmod p$，则存在 $\alpha\in\mathbb Z_p$ 使 $f(\alpha)=0$ 且 $\alpha\equiv a\pmod p$。

**证明要点。** 取 $a_1=a$。设 $f(a_k)\equiv0\pmod{p^k}$、$a_k\equiv a\pmod p$，写 $a_{k+1}=a_k+p^kt$（$0\le t<p$）。由泰勒展开
$$f(a_k+p^kt)\equiv f(a_k)+p^kt\,f'(a_k)\pmod{p^{k+1}}$$
（因为 $(p^k)^2$ 被 $p^{k+1}$ 整除）。令 $f(a_k)=p^kc_k$，需 $c_k+t f'(a_k)\equiv0\pmod p$；由于 $f'(a_k)\equiv f'(a)\not\equiv0\pmod p$，$t$ 模 $p$ 有唯一解，取 $0,\dots,p-1$ 中的代表。于是 $a_{k+1}\equiv a_k\pmod{p^k}$，$(a_k)$ 是 Cauchy 列，收敛到 $\alpha\in\mathbb Z_p$；$|f(a_k)|_p\le p^{-k}\to0$ 且多项式连续，故 $f(\alpha)=0$。$\square$

**$\mathbb Q_p$ 不能成为有序域。** 有序域中非零元平方为正，所以只要找到平方等于某个负有理数的 $\mathbb Q_p$ 元素即可。
- $p\equiv1\pmod4$：$\mathbb F_p^\times$ 是 $p-1$ 阶循环群（第 6.6 节），$-1=g^{(p-1)/2}$，$(p-1)/2$ 为偶数，故 $-1$ 是模 $p$ 的平方；由 Hensel 引理，$x^2+1$ 在 $\mathbb Z_p$ 中有根，即 $-1$ 有平方根。
- $p\equiv3\pmod4$：取模 $p$ 的二次非剩余 $c$；非剩余是生成元的奇次幂，$-1=g^{(p-1)/2}$ 也是奇次幂，两者乘积 $-c$ 是偶次幂，即模 $p$ 的平方。Hensel 引理给 $x^2+c=0$ 的根，即 $-c<0$ 有平方根。
- $p=2$：$-7\equiv1\pmod8$。奇数单位 $u$ 在 $\mathbb Z_2$ 中有平方根当且仅当 $u\equiv1\pmod8$（必要性：奇数平方模 $8$ 为 $1$；充分性：从模 $8$ 的根出发逐位提升，类似 Hensel）。故 $-7$ 在 $\mathbb Q_2$ 中有平方根。

**$\mathbb Q_p$ 不是数域。** $\mathbb Q_p$ 是特征 $0$ 的域，并且按 $d_p$ 完备。数字序列 $a_0,a_1,\dots$ 给出 $\mathbb Z_p$ 中不同元素，所以 $|\mathbb Q_p|\ge2^{\aleph_0}$；$\mathbb Q_p$ 是 $\mathbb Q^{\mathbb N}$ 的商集，故至多 ${\aleph_0}^{\aleph_0}=2^{\aleph_0}$，即基数为连续统，不可数。数域是 $\mathbb Q$ 的有限扩张，作为 $\mathbb Q$-向量空间同构于 $\mathbb Q^n$，可数，所以 $\mathbb Q_p$ 不是数域（它是局部域，内部还有大量超越于 $\mathbb Q$ 的元素）。

> [!IMPORTANT] 三种对象不要混淆：$\textcolor{red}{\mathbb Q_p\text{ 不可排序、不是数域}}$
> $\mathbb R$ 是完备有序域，不是数域；$\mathbb Q_p$ 是度量完备的域，**不可排序**，不是数域；数域（如 $\mathbb Q(\sqrt2)$、$\mathbb Q(\mathrm i)$）是 $\mathbb C$ 的子域、对 $\mathbb Q$ 有限维、可数，其中有的可排序（如 $\mathbb Q(\sqrt2)$），有的不可排序（如含 $\mathrm i$ 的 $\mathbb Q(\mathrm i)$），并且按通常度量都不完备。它们都是域，但带的结构不同。

## Ostrowski 定理（地图）

**定义 6.8.6（绝对值与等价）** $\mathbb Q$ 上的绝对值是函数 $|\cdot|:\mathbb Q\to\mathbb R_{\ge0}$，满足 $|x|=0\iff x=0$、$|xy|=|x||y|$、$|x+y|\le|x|+|y|$；若 $|x|=1$ 对一切 $x\ne0$ 成立称平凡。两个绝对值等价，若它们定义相同拓扑（在下面的分类里，即一个是另一个的正实数次幂）。对 $c>0$，若 $|x|^c$ 仍满足公理，则与原绝对值等价。

**定理 6.8.7（Ostrowski）** $\textcolor{green}{\mathbb Q\text{ 上每个非平凡绝对值都等价于 }|\cdot|_\infty\text{ 或某个 }|\cdot|_p}$；不同素数给出的 $|\cdot|_p$ 互不等价，也与 $|\cdot|_\infty$ 不等价。因此 $\mathbb Q$ 的“位置”是 $\infty$ 与全体素数 $p$。

**证明地图。** 设 $|\cdot|$ 非平凡。  
**情形一：整数上无界（阿基米德型）。** 取 $b\ge2$ 使 $|b|>1$（无界性保证存在）。把 $n$ 写成 $b$ 进制 $n=\sum_{j=0}^k a_jb^j$。由三角不等式
$$|n|\le\sum_{j=0}^k|a_j|\,|b|^j\le C_b\sum_{j=0}^k|b|^j\le C_b'|b|^k,$$
其中 $C_b=\max_{0\le a<b}|a|$，而 $\sum_{j=0}^k|b|^j\le\frac{|b|}{|b|-1}|b|^k$，故可取与 $k$ 无关的 $C_b'=C_b\frac{|b|}{|b|-1}$；因 $n\ge b^k$ 得 $k\le\log_b n$，于是 $|n|\le C_b'n^{\log_b|b|}$。把 $n$ 换成 $n^m$、开 $m$ 次方并令 $m\to\infty$（$C_b'^{1/m}\to1$），得 $|n|\le n^c$，其中 $c=\log_b|b|$。

反向不等式（此处补出原地图省略的估计）：对 $n\ge2$，把 $b^m$ 按 $n$ 进制展开
$$
b^m=\sum_{j=0}^r c_jn^j,\qquad 0\le c_j<n,\quad r=\lfloor\log_n b^m\rfloor.
$$
记 $C_n=\max_{0\le c<n}|c|$，则 $|b|^m\le C_n\sum_{j=0}^r|n|^j$。若 $|n|\le1$，右边 $\le C_n(r+1)$ 而左边随 $m$ 指数增长（$|b|>1$），取 $m$ 足够大即矛盾，故 $|n|>1$。此时几何和 $\le C_n''|n|^r$（$C_n''$ 与 $m$ 无关），故 $|b|^m\le C_n''|n|^r$；开 $m$ 次方并令 $m\to\infty$（$r/m\to\log_n b$）得 $|b|\le|n|^{\log_n b}$。两边取 $\log_b n$ 次幂得 $|n|\ge|b|^{\log_b n}=n^{\log_b|b|}=n^c$。因此 $|n|=n^c$ 对所有 $n\in\mathbb N$ 成立。由 $|2|\le2$ 得 $2^c=|2|\le2$，故 $0<c\le1$；对正有理数 $a/b$ 有 $|a/b|=|a|/|b|=a^c/b^c=(|a/b|_\infty)^c$，负数由 $|-1|=1$ 同样成立。所以 $|\cdot|$ 等价于 $|\cdot|_\infty$，完备化是 $\mathbb R$。  
**情形二：整数上有界（非阿基米德型）。** 即 $|n|\le1$ 对所有 $n\in\mathbb Z$。由二项式定理，对 $x,y\in\mathbb Q$：
$$|x+y|^n\le\sum_{k=0}^n\left|\binom nk\right||x|^k|y|^{n-k}\le(n+1)\max\{|x|,|y|\}^n,$$
开 $n$ 次方令 $n\to\infty$，得强三角不等式 $|x+y|\le\max\{|x|,|y|\}$。令 $\mathfrak p=\{a\in\mathbb Z:|a|<1\}$。由强三角不等式与 $|m|\le1$，$\mathfrak p$ 是理想：对加法封闭，且 $a\in\mathfrak p,m\in\mathbb Z\Rightarrow|ma|\le|a|<1$；$|1|=1$ 故 $1\notin\mathfrak p$。它非零：若只有 $|0|<1$，则对所有非零整数 $m$ 有 $|m|\ge1$，又 $|m|\le1$，故 $|m|=1$；于是对任意非零有理数 $a/b$ 有 $|a/b|=|a|/|b|=1$，绝对值平凡，矛盾。由第 5.5 节 $\mathbb Z$ 是主理想整环，故 $\mathfrak p=(d)$ 对某个 $d\ge0$ 成立；由 $\mathfrak p\ne(0)$ 且 $1\notin\mathfrak p$ 得 $d\ge2$。若 $d$ 是合数 $d=ab$（$1<a,b<d$），由 $|a||b|=|d|<1$ 且 $|a|,|b|\le1$ 得 $|a|<1$ 或 $|b|<1$，即 $a$ 或 $b$ 属于 $(d)$，但 $0<a,b<d$ 不能被 $d$ 整除，矛盾。所以 $\mathfrak p=(p)$ 对某个素数 $p$ 成立，$|p|<1$。  
对 $p\nmid m$ 的整数 $m$，任取 $k$，取整数 $m'$ 使 $mm'\equiv1\pmod{p^k}$，则 $|mm'-1|\le|p|^k\to0$。若 $|m|<1$，则 $|mm'|\le|m|<1$，但由三角不等式
$$1=|1|=|(1-mm')+mm'|\le|1-mm'|+|m|\to|m|,$$
令 $k\to\infty$ 得 $1\le|m|<1$，矛盾；故 $|m|=1$。于是对 $x=p^ka/b$（$p\nmid a,b$），$|x|=|p|^k$。令 $c=-\log_p|p|>0$，则 $|p|=p^{-c}$，故 $|x|=p^{-ck}=|x|_p^c$，所以 $|\cdot|$ 等价于 $|\cdot|_p$，完备化是 $\mathbb Q_p$。  
**互不等价：** $p\ne q$ 时 $|p|_p<1$ 而 $|p|_q=1$，等价保持“绝对值小于 $1$”这一性质；通常绝对值对 $n\ge2$ 有 $|n|_\infty>1$ 而 $|n|_p\le1$，也不等价。$\square$

```mermaid
flowchart LR
    Q["有理数域 Q，带非平凡绝对值"] --> C{"整数上是否有界？"}
    C -->|"无界（阿基米德型）"| INF["等价于 |·|∞"]
    INF --> R["完备化 ≅ R（有序、连通）"]
    C -->|"有界（非阿基米德型）"| P["存在唯一素数 p：|p|<1"]
    P --> PP["等价于 |·|p"]
    PP --> QP["完备化 ≅ Qp（不可排序、全不连通）"]
```

**推论：** $\mathbb Q$ 按非平凡绝对值完备化，在同构意义下为 $\mathbb R$（对应 $\infty$）以及每个素数 $p$ 各一个 $\mathbb Q_p$。因为素数无穷多，所以不是“只有两个完备化”，而是“一个阿基米德类加可数多个非阿基米德类”。

> [!NOTE] 逻辑账本
> - 按第 1.4 节一般度量完备化定理证 $\mathbb Q_p$ 完备时，“每个 Cauchy 列收敛”那一半要对可数多个等价类各取代表，用**可数选择（$\mathrm{AC}_\omega$）**；记入附录 B。
> - $\mathbb Q_p$ 有**显式数字模型**（数字展开，或逆向极限 $\varprojlim\mathbb Z/p^n\mathbb Z$）：运算逐位定义，完备性直接验证，不需要选择；两种模型同构。
> - Hensel 引理、数字展开只用递归取唯一数字，不用选择；$\mathbb Q_p$ 不可数用基数/对角线（经典逻辑，排中律）。Ostrowski 证明在 ZFC 经典分析中进行，用实数完备性、反证与极限，不用 Zorn 引理。“$\mathbb Q_p$ 不可排序、不是数域”只用定义与显式构造。

## 小试牛刀

1. 计算：(1) $v_3(\frac{27}{4})$、$|\frac{27}{4}|_3$、$v_3(-\frac19)$、$|-\frac19|_3$、$v_3(6)$、$|6|_3$、$v_3(0)$、$|0|_3$；(2) $v_2(72)$、$|72|_2$、$v_2(\frac18)$、$|\frac18|_2$。
2. 在 $\mathbb Q_5$ 中验证 $|1+4|_5<\max\{|1|_5,|4|_5\}$ 与 $|1+5|_5=\max\{|1|_5,|5|_5\}$，并用“等腰三角形”解释。
3. 证明乘积公式 $|x|_\infty\prod_p|x|_p=1$，并对 $x=\frac{12}{25}$ 具体验证。
4. 在 $\mathbb Q_5$ 中验证 $\frac12=3+2\cdot5+2\cdot5^2+\cdots$；再求 $\frac12$ 在 $\mathbb Q_3$ 中的展开并验证。
5. 用 Hensel 引理说明 $\mathbb Q_5$ 中存在平方等于 $-1$ 的元素，并求出它在 $\mathbb Z_5$ 中模 $125$ 的值（取模 $5$ 等于 $2$ 的根）；再说明 $\mathbb Q_3$ 中存在平方等于 $-2$ 的元素。
6. 判断对错并说明理由：(1) 对一切非零 $x\in\mathbb Q$ 都有 $|x|_p\le1$；(2) 对一切整数 $n$ 都有 $|n|_p\le1$；(3) 对每个奇素数 $p$，$\mathbb Q_p$ 中都有平方等于 $-1$ 的元素；(4) $\mathbb Q_p$ 不可数且不是数域；(5) Ostrowski 定理说明 $\mathbb Q$ 只有两个非平凡绝对值；(6) 一般度量完备化证完备性用可数选择，而 $\mathbb Q_p$ 的显式数字模型可避开。

> [!SUCCESS]- 答案与提示
> 1. (1) $\frac{27}{4}=\frac{3^3}{4}$：$v_3=3$，$|\frac{27}{4}|_3=3^{-3}=\frac1{27}$；$-\frac19=-\frac1{3^2}$：$v_3=-2$，$|-\frac19|_3=3^2=9$；$6=2\cdot3$：$v_3=1$，$|6|_3=\frac13$；$v_3(0)=+\infty$，$|0|_3=0$。 (2) $72=2^3\cdot3^2$：$v_2=3$，$|72|_2=\frac18$；$\frac18=2^{-3}$：$v_2=-3$，$|\frac18|_2=8$。
> 2. $|1|_5=|4|_5=1$，$|1+4|_5=|5|_5=\frac15<1=\max$；$|1|_5=1$，$|5|_5=\frac15$，$|1+5|_5=|6|_5=1=\max$。超度量中任意三点若两边不等，第三边等于较长边；若两边相等（如 $|1|_5=|4|_5=1$），第三边可以更短（$\frac15$）。所以三点 $0,-1,4$ 的三边为 $1,1,\frac15$，三点 $0,-1,5$ 的三边为 $1,\frac15,1$，都是等腰三角形。
> 3. 把 $x=\pm\prod_q q^{k_q}$（有限多个素数）分解，$|x|_\infty=\prod_q q^{k_q}$，$|x|_q=q^{-k_q}$，其余素因子处绝对值为 $1$，乘起来为 $1$。对 $x=\frac{12}{25}=\frac{2^2\cdot3}{5^2}$：$|x|_\infty=\frac{12}{25}$，$|x|_2=\frac14$，$|x|_3=\frac13$，$|x|_5=25$，其余为 $1$，乘积 $\frac{12}{25}\cdot\frac14\cdot\frac13\cdot25=1$。
> 4. 在 $\mathbb Q_5$ 中 $|5|_5<1$，$\sum_{k\ge0}5^k=\frac1{1-5}=-\frac14$，所以 $3+2\cdot5\sum5^k=3+10(-\frac14)=3-\frac52=\frac12$；部分和形式为 $3+2\cdot5\frac{1-5^{n-1}}{1-5}=\frac12+\frac52\cdot5^{n-1}\to\frac12$。在 $\mathbb Q_3$ 中 $2+3\sum3^k=2+\frac3{1-3}=2-\frac32=\frac12$，部分和为 $2+3\frac{1-3^{n-1}}{1-3}=\frac12+\frac32\cdot3^{n-1}\to\frac12$，所以 $\frac12=2+1\cdot3+1\cdot3^2+\cdots$。
> 5. $f(x)=x^2+1$：$f(2)=5\equiv0\pmod5$，$f'(2)=4\not\equiv0\pmod5$，Hensel 给根 $\alpha\equiv2\pmod5$。设 $\alpha=2+5t$，$(2+5t)^2+1=5(1+4t+5t^2)$，需 $1+4t\equiv0\pmod5$，即 $t\equiv1\pmod5$，故 $\alpha\equiv7\pmod{25}$。再设 $\alpha=7+25s$，$7^2+1=50$，$(7+25s)^2+1=25(2+14s+25s^2)$，需 $2+14s\equiv0\pmod5$，即 $2+4s\equiv0$，$s\equiv2\pmod5$，故 $\alpha\equiv7+50=57\pmod{125}$（验证 $57^2+1=3250=26\cdot125$）。对 $\mathbb Q_3$：$f(x)=x^2+2$，$f(1)=3\equiv0\pmod3$，$f'(1)=2\not\equiv0\pmod3$，Hensel 给 $\alpha^2=-2$ 的 $\alpha\in\mathbb Z_3$。
> 6. (1) 错，$x=1/p$ 时 $|x|_p=p>1$。(2) 对，整数 $n$ 满足 $v_p(n)\ge0$，故 $|n|_p\le1$；$n=0$ 也为 $0$。(3) 错，$p=3$ 时 $x^2=-1$ 两边模 $3$ 得 $x^2\equiv2\pmod3$，而平方模 $3$ 只有 $0,1$；事实上对奇素数 $p$，仅 $p\equiv1\pmod4$ 时 $-1$ 才有平方根。(4) 对，见正文：数字序列不可数；数域可数。(5) 错，Ostrowski 说等价于 $|\cdot|_\infty$ 或某个 $|\cdot|_p$；素数无穷多个，所以有无穷多个等价类（一个阿基米德类加每个素数 $p$ 一个非阿基米德类）。(6) 对：一般完备化证完备性要对可数多个等价类取代表，用可数选择；数字模型给出确定代表，不需要选择。
