# 2.7 例子馆：离散、平凡、余有限、Sorgenfrey 直线、Zariski 拓扑

小朋友，前几节我们学了不少定义和定理，可它们到底长什么样？这一节带大家逛一座“例子馆”，五个展柜依次是：**离散空间、平凡空间、余有限空间、Sorgenfrey 直线、Zariski 拓扑**。每到一个展柜，我们先看开集怎么规定，再检查拓扑公理，最后记下分离性、连通性、紧致性和收敛特点。逛完以后，后面再做证明题，你就能随时从口袋里掏出合适的例子。

先约定两个后面会用到的词（正式定义分别在 3.1、3.3 节）：拓扑空间**紧致**是指每个开覆盖都有有限子覆盖；**连通**是指不能写成两个不相交非空开集的并。

> [!NOTE] “余有限”不是“余可数”
> 余有限拓扑的开集补集是**有限**集；2.5 节的余可数拓扑补集是**至多可数**集。在 $\mathbb R$ 上，这两者很不一样：余有限拓扑里序列 $x_n=n$ 收敛到每个点；余可数拓扑里收敛序列只能最终常值。看名字时一定看清“有限”还是“可数”。

## 展柜一：离散空间

**定义 2.7.1（离散拓扑）**  
设 $X$ 是集合，规定 $\textcolor{blue}{\tau_{\mathrm{disc}}}=\mathcal P(X)$，即**每个子集都是开集**。$(X,\tau_{\mathrm{disc}})$ 叫离散空间。

它是拓扑：空集、全集都是 $X$ 的子集；任意多个子集的并、有限多个子集的交仍是 $X$ 的子集。它也由第 1 单元的离散度量 $d(x,y)=1\ (x\neq y)$、$d(x,x)=0$ 诱导。

- **闭集**：每个子集既开又闭，因为任意子集的补集仍是子集，也开。
- **分离性**：$T_4$。单点集闭（$T_1$）；若 $A,B$ 是不交闭集，它们本身都是开集，取 $U=A$、$V=B$ 就分开了。于是 $T_0,T_1,T_2,T_3,T_4$ 全成立。
- **第一可数**：$\{\{x\}\}$ 就是 $x$ 的邻域基。**第二可数**（定义 2.2.12）当且仅当 $X$ 可数：若 $\mathcal B$ 是基，对每个 $x$，存在 $B_x\in\mathcal B$ 使 $x\in B_x\subseteq\{x\}$，故 $B_x=\{x\}$，所有单点集都在基里，基至少与 $X$ 一样大；反过来 $X$ 可数时 $\{\{x\}:x\in X\}$ 是可数基。
- **可分**（定义 2.2.12）当且仅当 $X$ 可数：若 $D$ 稠密而 $D\neq X$，取 $x\in X\setminus D$，则非空开集 $\{x\}$ 与 $D$ 不交，矛盾；所以稠密子集只能是 $X$ 自己。
- **紧致**当且仅当 $X$ 有限：单点集全体是一个开覆盖，若有有限子覆盖则 $X$ 是有限个单点集的并，有限；反之有限空间的开覆盖中每个点取一个成员，就得到有限子覆盖。
- **连通**当且仅当 $|X|\le1$：若 $x\neq y$，则 $\{x\}$ 与 $X\setminus\{x\}$ 是两个不交非空开集，并为 $X$；$|X|\le1$ 时只有 $\emptyset,X$ 两个开集，不能分。
- **收敛**：$x_n\to x$ 当且仅当存在 $N$ 使 $n\ge N$ 时 $x_n=x$。因为 $\{x\}$ 是 $x$ 的邻域，收敛要求它最终包含全部 $x_n$；反过来，若存在 $N$ 使 $n\ge N$ 时 $x_n=x$，则任何含 $x$ 的集合都包含从第 $N$ 项起的全部 $x_n$，所以 $x_n\to x$。

## 展柜二：平凡空间（密着拓扑）

**定义 2.7.2（平凡拓扑）**  
设 $X$ 是集合，规定 $\textcolor{blue}{\tau_{\mathrm{ind}}=\{\emptyset,X\}}$。$(X,\tau_{\mathrm{ind}})$ 叫平凡空间（也叫密着空间）。

它是拓扑：$\emptyset,X$ 的并、交只可能是 $\emptyset$ 或 $X$。以下设 $|X|\ge2$（若 $|X|=1$，它就是离散空间；若 $X=\emptyset$，讨论更空洞）。

- **闭集**：也只有 $\emptyset$ 和 $X$。
- **分离性**：$T_0$ 都不成立：对 $x\neq y$，含 $x$ 的开集只有 $X$，它也含 $y$；不存在恰好包含两点中一个的开集。因此 $T_0$–$T_4$ 全不成立。不过要注意：它**正则且正规**（不含 $x$ 的闭集只能是 $\emptyset$，条件空洞成立；两个不交闭集中必有一个是 $\emptyset$，用 $\emptyset$ 和 $X$ 分开）。它不是 $T_3,T_4$，因为缺 $T_1$。这再次说明约定 $\textcolor{red}{T_3=\text{正则}+T_1}$、$\textcolor{red}{T_4=\text{正规}+T_1}$ 不能省。
- **可数性**：第一可数（$\{X\}$ 是每点的邻域基）、第二可数（$\{X\}$ 是基）、可分（任何非空子集都稠密，因为含它的闭集只有 $X$）。
- **紧致**：是。任意开覆盖要覆盖非空 $X$，必含一个非空开集，而非空开集只有 $X$，它单独就是子覆盖。
- **连通**：是。唯一的非空开集是 $X$，不能写成两个不交非空开集之并。
- **收敛**：对任意序列 $(x_n)$ 和任意 $x\in X$，每个 $x$ 的邻域只有 $X$，任何序列都在 $X$ 里，所以 $x_n\to x$。极限完全不唯一；任何滤子也都收敛到每个点。

## 展柜三：余有限空间

**定义 2.7.3（余有限拓扑）**  
设 $X$ 是无限集，规定
$$
\textcolor{blue}{\tau_{\mathrm{cof}}}=\{\emptyset\}\cup\{U\subseteq X:X\setminus U\text{ 有限}\}.
$$
（若 $X$ 有限，这个定义给出离散拓扑；所以有趣的讨论都在 $X$ 无限时。）

它是拓扑：$\emptyset$ 按定义在 $\tau_{\mathrm{cof}}$ 中，且 $X\setminus X=\emptyset$ 有限，所以 $X\in\tau_{\mathrm{cof}}$。任意并：若并集为 $\emptyset$，则它属于 $\tau_{\mathrm{cof}}$；否则取一个非空成员 $U_0$，由 $\bigcup_i U_i\supseteq U_0$ 得 $X\setminus\bigcup_i U_i\subseteq X\setminus U_0$ 有限。有限交：若交集为 $\emptyset$，则它属于 $\tau_{\mathrm{cof}}$；否则两个成员 $U,V$ 都非空，$X\setminus(U\cap V)=(X\setminus U)\cup(X\setminus V)$ 是两个有限集之并，有限。

- **分离性**：$T_1$ 但非 $T_2$，因此也不是 $T_3,T_4$。$T_1$：单点集 $\{x\}$ 的补集余有限，开，所以单点集闭。非 $T_2$：两个非空开集的补集都有限，它们交的补集也有限，不可能等于无限集 $X$，所以任意两个非空开集相交。既然 $T_1$ 成立而 $T_2$ 不成立，它不可能是 $T_3$（因为 $T_3\Rightarrow T_2$），也不可能是 $T_4$；同理不正则。
- **第一可数**当且仅当 $X$ 可数：若 $X$ 可数无限，把 $X\setminus\{x\}$ 枚举为 $\{x_1,x_2,\dots\}$，则 $U_n=X\setminus\{x_1,\dots,x_n\}$（$n\ge1$）是 $x$ 的可数邻域基：任意邻域 $U$ 的有限补集包含在某个 $\{x_1,\dots,x_N\}$ 中，于是 $U_N\subseteq U$。若 $X$ 不可数而 $\{U_n\}$ 是 $x$ 的可数邻域基，则每个 $U_n$ 都包含一个含 $x$ 的开集，而开集的补集有限，所以 $F_n=X\setminus U_n$ 也有限；在 ZFC 中 $\bigcup_nF_n$ 至多可数（可数多个有限集的并，用 $\mathrm{AC}_\omega$，记入附录 B），取 $y\in X\setminus(\{x\}\cup\bigcup_nF_n)$，则 $U=X\setminus\{y\}$ 是 $x$ 的邻域，但 $y\in U_n$ 对一切 $n$ 成立，所以 $U_n\not\subseteq U$，矛盾。
- **第二可数**当且仅当 $X$ 可数：第二可数 $\Rightarrow$ 第一可数，所以 $X$ 不可数时不行；$X$ 可数时，全体有限子集可数（把有限子集按元素个数和枚举位置编码即可），所以余有限拓扑本身只有可数个开集，取全部开集作基。
- **可分**：在 ZFC 中总是成立。$X$ 无限时，$X$ 含可数无限子集 $D$（这一步用可数选择 $\mathrm{AC}_\omega$，记入附录 B）；$D$ 稠密，因为任意非空开集的补集有限，不可能包含无限的 $D$。
- **紧致**：总是成立。任取开覆盖 $\{U_i\}$，若 $X=\emptyset$ 无需讨论；否则取覆盖中一个非空成员 $U_0$。若 $U_0=X$，它自己就是有限子覆盖；否则 $X\setminus U_0$ 是有限集 $\{y_1,\dots,y_m\}$，对每个 $y_j$ 取覆盖中含它的成员 $U_j$（只用有限次选择），则 $U_0,U_1,\dots,U_m$ 覆盖 $X$。
- **连通**：$X$ 无限时总是成立。若 $X=U\cup V$，$U,V$ 不交非空开，则 $U\cap V=X\setminus((X\setminus U)\cup(X\setminus V))$ 的补集是两个有限集的并，有限，不可能等于无限集 $X$，所以 $U\cap V\neq\emptyset$，矛盾。
- **收敛**：$x_n\to x$ 当且仅当对每个 $y\neq x$，只有有限多个 $n$ 满足 $x_n=y$。因为 $x$ 的邻域就是 $X$ 去掉一个不含 $x$ 的有限集。特别地，在无限集 $X$ 上各项互不相同的序列收敛到**每一个点**；$\mathbb N$ 上 $x_n=n$ 在余有限拓扑中收敛到每个自然数。这与 2.5 节不可数集上的余可数拓扑形成鲜明对比。

## 展柜四：Sorgenfrey 直线

**定义 2.7.4（Sorgenfrey 直线 / 下限拓扑）**  
在 $\mathbb R$ 上，令
$$
\textcolor{blue}{\mathcal B_\ell=\{[a,b):a,b\in\mathbb R,\ a<b\}},
$$
以 $\mathcal B_\ell$ 为基生成的拓扑记为 $\tau_\ell$，空间 $\textcolor{blue}{\mathbb R_\ell}=(\mathbb R,\tau_\ell)$ 叫 Sorgenfrey 直线（下限拓扑）。

先验证 $\mathcal B_\ell$ 是基：每个 $x$ 属于 $[x,x+1)$；若 $x\in[a,b)\cap[c,d)$，则 $e=\min(b,d)>x$，且 $[x,e)\in\mathcal B_\ell$ 满足 $x\in[x,e)\subseteq[a,b)\cap[c,d)$。所以它确实生成一个拓扑。

- **比通常拓扑细**：每个通常开区间 $(a,b)$ 都是 $\mathbb R_\ell$ 的开集，因为对每个 $x\in(a,b)$ 取有理数 $q$ 使 $x<q<b$，则 $x\in[x,q)\subseteq(a,b)$，所以
  $$
  (a,b)=\bigcup\{[x,q):a<x<q<b,\ q\in\mathbb Q\}
  $$
  是基元素的并。严格更细：$[0,1)$ 不是通常开集（任何包含 $0$ 的通常开区间都含负数，跑出 $[0,1)$）。
- **基本开集既开又闭**：$[a,b)$ 开是定义；其补集 $(-\infty,a)\cup[b,\infty)$ 开，因为 $(-\infty,a)$ 是通常开区间，而 $[b,\infty)=\bigcup_{n\ge0}[b+n,b+n+1)$ 是基元素的并。所以 $[a,b)$ 是 clopen。由此 $\mathbb R_\ell$ 不连通：$(-\infty,0)$ 与 $[0,\infty)$ 是两个不交非空开集，并为 $\mathbb R$。
- **分离性**：$T_4$（因此 $T_3,T_2,T_1,T_0$ 全成立）。先看 $T_1$：对任意 $x$，$\mathbb R_\ell\setminus\{x\}=(-\infty,x)\cup(x,\infty)$ 是开集（通常开区间是开集），所以单点集闭。再看正规：设 $A,B$ 是不交闭集。对每个 $a\in A$，因为 $a\notin B$ 且 $B$ 闭，$X\setminus B$ 是 $a$ 的开邻域，存在 $\varepsilon>0$ 使 $[a,a+\varepsilon)\subseteq X\setminus B$；于是存在正整数 $n$ 使 $[a,a+1/n)\cap B=\emptyset$。令 $n(a)$ 是满足此条件的最小正整数（自然数集良序，**不需要选择公理**）。同理对每个 $b\in B$ 令 $m(b)$ 是最小正整数使 $[b,b+1/m(b))\cap A=\emptyset$。定义
  $$
  U=\bigcup_{a\in A}\Bigl[a,a+\frac1{n(a)}\Bigr),\qquad
  V=\bigcup_{b\in B}\Bigl[b,b+\frac1{m(b)}\Bigr).
  $$
  它们开，且 $A\subseteq U$、$B\subseteq V$。若 $U\cap V\neq\emptyset$，取 $a\in A,b\in B$ 及 $z\in[a,a+1/n(a))\cap[b,b+1/m(b))$。若 $a=b$，与 $A\cap B=\emptyset$ 矛盾；若 $a<b$，则 $b\le z<a+1/n(a)$，所以 $b\in[a,a+1/n(a))\cap B$，与 $n(a)$ 的选取矛盾；若 $b<a$ 同理与 $m(b)$ 的选取矛盾。故 $U\cap V=\emptyset$，$X$ 正规，从而是 $T_4$。
- **第一可数**：对每个 $x$，$\{[x,x+1/n):n\ge1\}$ 是 $x$ 的可数邻域基。因为若 $x\in[a,b)$，取 $n$ 使 $1/n\le b-x$，则 $[x,x+1/n)\subseteq[a,b)$。
- **可分**：$\mathbb Q$ 稠密。任意非空基本开集 $[a,b)$（$a<b$）含有有理数：在 $[a,b)$ 中取有理数即可（$a<b$，区间非空且长度为正，由有理数稠密性存在）。
- **非第二可数**：反设 $\mathcal B_0=\{B_1,B_2,\dots\}$ 是可数基。对每个 $x\in\mathbb R$，$[x,x+1)$ 是含 $x$ 的开集，取编号最小的 $n$ 使 $x\in B_n\subseteq[x,x+1)$，记 $B_{n(x)}=B_x$（用最小编号选，不用选择公理）。由于 $B_x\subseteq[x,x+1)$ 且 $x\in B_x$，$x$ 是 $B_x$ 的最小元。若 $x\neq y$，则 $B_x$ 与 $B_y$ 的最小元不同，所以 $B_x\neq B_y$。于是 $x\mapsto B_x$ 是 $\mathbb R$ 到可数集 $\mathcal B_0$ 的单射，但 $\mathbb R$ 不可数（Cantor 定理），矛盾。所以 $\mathbb R_\ell$ 不是第二可数的。它因此也是“可分 + 第一可数但不第二可数”的标准例子。
- **非紧致**：开覆盖 $\{[n,n+1):n\in\mathbb Z\}$ 没有有限子覆盖。它覆盖 $\mathbb R$，因为每个 $x$ 落在 $[\,\lfloor x\rfloor,\lfloor x\rfloor+1)$ 中；但有限个 $[n_i,n_i+1)$ 的并包含在 $[\,\min n_i,\max n_i+1)$ 中，有上界，不能覆盖全体实数。
- **收敛判据**：在 $\mathbb R_\ell$ 中，
  $$
  \textcolor{green}{x_n\to x\quad\Longleftrightarrow\quad x_n\to x\text{（通常意义）且存在 }N,\ \forall n\ge N,\ x_n\ge x.}
  $$
  证明：若在 $\mathbb R_\ell$ 中收敛到 $x$，因为每个通常开集都是 $\mathbb R_\ell$ 开集，通常意义下也收敛；又 $[x,x+1)$ 是 $x$ 的邻域，所以从某项起 $x_n\in[x,x+1)$，即 $x_n\ge x$。反过来，若通常收敛且从某项起 $x_n\ge x$，任取基本邻域 $[a,b)$（$a\le x<b$），对 $\varepsilon=b-x>0$，通常收敛给出从某项起 $|x_n-x|<\varepsilon$，即 $x_n<b$；与 $x_n\ge x\ge a$ 合起来得 $x_n\in[a,b)$，所以 $x_n\to x$ 在 $\mathbb R_\ell$ 中成立。

  例子：$1/n\to0$（各项非负，通常收敛）；$-1/n$ 通常收敛到 $0$，但各项为负，邻域 $[0,1)$ 一个也不含，所以在 $\mathbb R_\ell$ 中不收敛到 $0$。

## 展柜五：Zariski 拓扑

前四个展柜的拓扑都靠“距离”或“区间”来规定；Zariski 拓扑换了一种完全不同的来源：**用多项式的零点来规定闭集**。它是代数几何的入口，也是“非 Hausdorff 但 $T_1$”的典型。

**定义 2.7.5（$\mathbb A^n_k$ 的 Zariski 拓扑）**  
设 $k$ 是域，$n\ge1$，仿射空间 $\textcolor{blue}{\mathbb A^n_k}=k^n$。对多项式集合 $S\subseteq k[x_1,\dots,x_n]$，定义
$$
\textcolor{blue}{V(S)=\{a=(a_1,\dots,a_n)\in k^n:\ f(a)=0\ \text{对一切 }f\in S\}}.
$$
规定 $\mathbb A^n_k$ 的**闭集**恰为全体 $V(S)$（$S$ 取遍 $k[x_1,\dots,x_n]$ 的子集），相应的开集族叫 $\textcolor{blue}{\text{Zariski 拓扑}}$。

它是拓扑，验证关键在三条：

1. $V(\{0\})=k^n$（零多项式处处为零），$V(\{1\})=\emptyset$（常数多项式 $1$ 处处取值为 $1\neq0$，因为 $k$ 是域）。所以空集与全集一开一闭对应。
2. 任意交：若 $\{S_\alpha\}$ 是一族多项式集合，则
   $$
   \bigcap_\alpha V(S_\alpha)=V\Bigl(\bigcup_\alpha S_\alpha\Bigr),
   $$
   因为点 $a$ 对每个 $\alpha$ 都使 $S_\alpha$ 中多项式为零，等价于它对并集中的每个多项式为零。
3. 有限并：两个闭集 $V(S),V(T)$ 的并仍闭。令 $ST=\{fg:f\in S,\ g\in T\}$，则
   $$
   V(S)\cup V(T)=V(ST).
   $$
   证明：若 $a\in V(S)$，则对任意 $f\in S,g\in T$ 有 $(fg)(a)=f(a)g(a)=0$；$a\in V(T)$ 同理，故左边 $\subseteq$ 右边。反过来，若 $a\notin V(S)$ 且 $a\notin V(T)$，则存在 $f\in S$ 使 $f(a)\neq0$、存在 $g\in T$ 使 $g(a)\neq0$；由于 $k$ 是域，没有零因子，$(fg)(a)=f(a)g(a)\neq0$，所以 $a\notin V(ST)$。因此右边 $\subseteq$ 左边。

闭集对任意交、有限并封闭，等价于开集对任意并、有限交封闭，所以这确实是拓扑。

**基本开集**：记
$$
\textcolor{blue}{D(f)=\mathbb A^n_k\setminus V(f)=\{a\in k^n:f(a)\neq0\}}\qquad(f\in k[x_1,\dots,x_n]).
$$
由 $k^n\setminus V(S)=\bigcup_{f\in S}D(f)$（点不在 $V(S)$ 里，即“并非所有 $f\in S$ 在 $a$ 处为零”，也就是存在 $f\in S$ 使 $f(a)\neq0$；这一步在 ZFC 中用排中律），全体 $D(f)$ 构成 Zariski 拓扑的基。并且
$$
D(f)\cap D(g)=D(fg),
$$
所以它们对有限交封闭。

下面设 $k$ 是**无限域**（例如 $\mathbb Q,\mathbb R,\mathbb C$），$n\ge1$。

- **$T_1$（从而 $T_0$），但非 $T_2$**。单点集 $\{a\}=V(x_1-a_1,\dots,x_n-a_n)$ 是闭集；于是有限子集是有限个闭集的并，闭；由命题 2.6.2 得 $T_1$，进而 $T_0$。非 Hausdorff：先注意一个引理：**无限域上的非零多项式不是零函数**。证明对变量个数归纳：$n=1$ 时非零多项式至多有 $\deg f$ 个根（因式定理），而 $k$ 无限，所以有取值非零的点；一般 $n$，把 $f$ 看成 $x_n$ 的多项式，系数在 $k[x_1,\dots,x_{n-1}]$ 中，取一个非零系数，由归纳假设在 $k^{n-1}$ 中取点使它非零，再对最后一个变量用 $n=1$ 情形。现在任取两个非空开集 $U=k^n\setminus V(S)$、$W=k^n\setminus V(T)$。由 $U\neq\emptyset$ 得 $V(S)\neq k^n$，故 $S$ 中有非零多项式 $f$；同理由 $W\neq\emptyset$ 得 $T$ 中有非零多项式 $g$。多项式环是整环，$fg\neq0$；由引理 $fg$ 不是零函数，即存在 $a$ 使 $(fg)(a)\neq0$，于是 $a\notin V(ST)=V(S)\cup V(T)$，即 $a\in U\cap W$。所以任意两个非空开集相交，不可能有不相交的非空开集分离两点，$\mathbb A^n_k$ 不是 Hausdorff 的，也不是 $T_3,T_4$。
- **连通（事实上不可约）**：若 $\mathbb A^n_k=V(S)\cup V(T)$ 且两个闭集都真含于 $k^n$，则上面一样可取非零 $f\in S$、非零 $g\in T$，由引理 $fg$ 有取值非零的点，所以 $V(S)\cup V(T)\subseteq V(fg)\neq k^n$，矛盾。因此 $\mathbb A^n_k$ 不能写成两个真闭集之并，更不能写成两个不交非空闭集之并，所以连通。
- **准紧致（按本书定义就是紧致）**：$\mathbb A^n_k$ 的任意开覆盖都有有限子覆盖。证明用 Hilbert 基定理：多项式环 $k[x_1,\dots,x_n]$ 是 Noether 环，从而 $\mathbb A^n_k$ 的闭集满足降链条件（开集满足升链条件），Noether 空间是准紧致的。这是代数几何的经典结论，这里只作地图式引用，不展开证明；在 ZFC 中成立：按从降链条件推出紧致性的标准论证，会用依赖选择 DC（由 AC 推出）不断挑出严格递降的闭集，这一步记入附录 B 账本。
- **$n=1$ 时就是余有限拓扑**：闭集为 $V(S)$；若 $S$ 含非零多项式 $f$，则 $V(S)\subseteq V(f)$ 是有限集（至多 $\deg f$ 个根）；若 $S$ 中只有零多项式（或 $S=\emptyset$），则 $V(S)=k$。反过来任意有限集 $\{c_1,\dots,c_m\}=V(\prod_{i=1}^m(x-c_i))$ 闭，空集 $=V(1)$ 闭。所以闭集恰为 $\emptyset$、有限集和 $k$，取补集可知开集恰为余有限集以及 $\emptyset$（其中 $k$ 也是余有限集，因为 $k\setminus k=\emptyset$ 有限），与展柜三一致。
- **有限域的情形**：若 $k$ 有限，则 $k^n$ 是有限集，单点集闭，有限个闭集之并闭，而 $k^n$ 的每个子集都是有限个单点集的并，所以每个子集都闭（也都开），Zariski 拓扑就是离散拓扑。

**预告：$\operatorname{Spec}R$ 的 Zariski 拓扑**  
把多项式环换成任意含 $1$ 的交换环 $R$，把“点”换成素理想。令
$$
\textcolor{blue}{\operatorname{Spec}R=\{\mathfrak p\subset R:\mathfrak p\text{ 是 }R\text{ 的真素理想}\}}.
$$
对理想 $I\subseteq R$，令 $V(I)=\{\mathfrak p\in\operatorname{Spec}R:I\subseteq\mathfrak p\}$；规定闭集为全体 $V(I)$。它满足：$V(0)=\operatorname{Spec}R$，$V(R)=\emptyset$；$\bigcap_\alpha V(I_\alpha)=V(\sum_\alpha I_\alpha)$；$V(I)\cup V(J)=V(IJ)$（用素理想的定义：$IJ\subseteq\mathfrak p$ 当且仅当 $I\subseteq\mathfrak p$ 或 $J\subseteq\mathfrak p$）。基本开集是
$$
D(f)=\{\mathfrak p\in\operatorname{Spec}R:f\notin\mathfrak p\}\qquad(f\in R).
$$
这和第 11.5 节的仿射概形是同一套公式：$\mathbb A^n_k$ 像是 $R=k[x_1,\dots,x_n]$ 的“闭点版”，而 $\operatorname{Spec}R$ 还会把非极大素理想也当作点。比如 $\operatorname{Spec}\mathbb Z=\{(0)\}\cup\{(p):p\text{ 为素数}\}$，它是一个典型的非 Hausdorff 但 $T_0$ 的空间（见本节练习）。

## 五个展柜对照总表

| 空间 | $T_0$ | $T_1$ | $T_2$ | $T_3$ | $T_4$ | 连通 | 紧致 | 一句话记忆 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 离散空间 $(X,\tau_{\mathrm{disc}})$ | 是 | 是 | 是 | 是 | 是 | $\lvert X\rvert\le1$ | $X$ 有限 | 所有子集都开 |
| 平凡空间 $(X,\tau_{\mathrm{ind}})$，$\lvert X\rvert\ge2$ | 否 | 否 | 否 | 否 | 否 | 是 | 是 | 只有 $\emptyset,X$ 开；正则、正规但非 $T_1$ |
| 余有限空间，$X$ 无限 | 是 | 是 | 否 | 否 | 否 | 是 | 是 | $T_1$ 非 Hausdorff；任意两个非空开集相交 |
| Sorgenfrey 直线 $\mathbb R_\ell$ | 是 | 是 | 是 | 是 | 是 | 否 | 否 | 半开区间基；可分、第一可数、非第二可数 |
| Zariski $\mathbb A^n_k$，$k$ 无限，$n\ge1$ | 是 | 是 | 否 | 否 | 否 | 是 | 是（准紧） | 闭集是多项式公共零点集；不可约 |

补充：离散、平凡、余有限、Sorgenfrey 直线的**可数性**见前面各展柜；Zariski 空间的可数性依赖域 $k$ 的大小（例如 $k$ 不可数时 $\mathbb A^n_k$ 不是第一可数的），这里不展开一般讨论。$k$ 有限时，$\mathbb A^n_k$ 是有限离散空间，因此反而是 $T_4$。

> [!NOTE] 逻辑账本（记入附录 B）
> - 离散、平凡、余有限、Sorgenfrey 直线的拓扑验证与分离性计算都不用选择公理；余有限空间“无限集可分”用了可数选择 $\mathrm{AC}_\omega$，“不可数时非第一可数”用了可数多个有限集的并至多可数（ZFC 中的 $\mathrm{AC}_\omega$）。
> - Sorgenfrey 直线正规性的证明用最小正整数 $n(a)$ 统一选取，不用选择公理；非第二可数用 Cantor 定理（$\mathbb R$ 不可数），不用选择公理。
> - Zariski 拓扑的有限并验证用“域没有零因子”；“非零多项式不是零函数”用归纳法；把开集写成 $\bigcup D(f)$ 时用了经典逻辑（从“不是所有 $f$ 都为零”到“存在 $f$ 不为零”，排中律）；$\operatorname{Spec}R$ 中 $V(I)\cup V(J)=V(IJ)$ 也用了素理想性质的经典反证与排中律。Zariski 部分的拓扑验证、$T_1$、非 Hausdorff、连通性等计算不用选择公理；准紧致性引用 Hilbert 基定理（其证明本身不用选择公理），但从闭集降链条件推出紧致性的标准论证会用依赖选择 DC（ZFC 中由 AC 推出），只作地图式记录，记入附录 B 账本。

## 动手试试

1. 证明：对离散空间 $(X,\tau_{\mathrm{disc}})$，(1) 它是 $T_4$；(2) 它紧致当且仅当 $X$ 有限；(3) 它第二可数当且仅当 $X$ 可数。
2. 设 $X$ 是无限集，赋予余有限拓扑。不引用正文结论，直接按定义证明：(1) 它是紧致空间；(2) 它是连通空间。
3. 在 Sorgenfrey 直线 $\mathbb R_\ell$ 中：
   (1) 证明 $\mathbb Q$ 稠密；
   (2) 证明 $1/n\to0$，而 $-1/n$ 不收敛到 $0$；
   (3) 说明 $\mathbb R_\ell$ 不紧致、不连通，并分别给出一个开覆盖（无有限子覆盖）和一个开集分割。
4. 设 $k$ 是域，$n\ge1$。
   (1) 设 $k$ 无限，证明 $\mathbb A^1_k$ 的 Zariski 拓扑就是 $k$ 上的余有限拓扑。
   (2) 设 $k$ 有限，证明 $\mathbb A^n_k$ 的 Zariski 拓扑是离散拓扑。
5. 在 $\operatorname{Spec}\mathbb Z$ 中（点集为 $\{(0)\}\cup\{(p):p\text{ 为素数}\}$，闭集为 $V(I)$）：
   (1) 写出 $\operatorname{Spec}\mathbb Z$ 的全体闭集；
   (2) 证明它是 $T_0$ 空间但不是 $T_1$ 空间。

> [!SUCCESS]- 答案与提示
> 1. (1) 离散空间中每个子集都既开又闭，所以单点集闭（$T_1$）；任意两个不交闭集 $A,B$ 都是开集，取 $U=A,V=B$ 即分离，故正规，合起来是 $T_4$。
>    (2) 若 $X$ 有限，任意开覆盖中每个点取一个成员（有限次选择），得到有限子覆盖。若 $X$ 紧致，考虑开覆盖 $\{\{x\}:x\in X\}$；它有有限子覆盖，即 $X$ 是有限个单点集的并，所以 $X$ 有限。
>    (3) 若 $\mathcal B$ 是可数基，对每个 $x$，存在 $\mathcal B$ 中元素 $B$ 使 $x\in B\subseteq\{x\}$，故 $B=\{x\}$，所以所有单点集都在 $\mathcal B$ 中，$X$ 可数。反过来 $X$ 可数时单点集全体 $\{\{x\}:x\in X\}$ 是可数基（每个子集是单点集的并，每个含 $x$ 的开集含 $\{x\}$）。
> 2. (1) 取任意开覆盖 $\{U_i\}_{i\in I}$。若 $X=\emptyset$ 已证；取一个非空 $U_{i_0}$。若 $U_{i_0}=X$，它单独就是有限子覆盖。否则 $X\setminus U_{i_0}=\{y_1,\dots,y_m\}$ 有限；对每个 $j$，由覆盖性取 $i_j\in I$ 使 $y_j\in U_{i_j}$（有限次选择）。则 $U_{i_0},U_{i_1},\dots,U_{i_m}$ 覆盖 $X$：$U_{i_0}$ 含其余所有点，每个 $y_j$ 被 $U_{i_j}$ 含。故紧致。
>    (2) 反设 $X=U\cup V$，$U,V$ 是不交非空开集。则 $X\setminus U$ 与 $X\setminus V$ 都有限，所以
>    $$
>    U\cap V=(X\setminus(X\setminus U))\cap(X\setminus(X\setminus V))=X\setminus\bigl((X\setminus U)\cup(X\setminus V)\bigr)
>    $$
>    的补集有限。但 $X$ 无限，所以 $U\cap V\neq\emptyset$，与不交矛盾。故 $X$ 连通。
> 3. (1) 任取非空基本开集 $[a,b)$（$a<b$），区间 $(a,b)$ 非空，由 $\mathbb Q$ 在 $\mathbb R$ 中的稠密性，存在 $q\in\mathbb Q\cap[a,b)$（若 $a$ 本身有理取 $a$；否则取 $(a,b)$ 中的有理数），故 $[a,b)\cap\mathbb Q\neq\emptyset$。基本开集都与 $\mathbb Q$ 相交，所以 $\mathbb Q$ 稠密。
>    (2) $1/n$ 通常收敛到 $0$ 且 $1/n\ge0$，由收敛判据 $1/n\to0$。$-1/n$ 通常收敛到 $0$ 但从不为非负，不满足“最终 $\ge0$”，由判据不收敛到 $0$；又对任意 $x\ne0$，$-1/n$ 在通常拓扑中不收敛到 $x$，而 $\mathbb R_\ell$ 中收敛蕴含通常收敛，所以它也不收敛到任何 $x\ne0$。因此 $-1/n$ 在 $\mathbb R_\ell$ 中不收敛到任何点。
>    (3) 不紧致：开覆盖 $\{[n,n+1):n\in\mathbb Z\}$ 覆盖 $\mathbb R$；任意有限子族 $[n_1,n_1+1),\dots,[n_k,n_k+1)$ 的并含于 $[\min n_i,\max n_i+1)$，取大于 $\max n_i+1$ 的实数就不被覆盖，故无有限子覆盖。不连通：$(-\infty,0)$ 是通常开集，故 $\mathbb R_\ell$ 开；$[0,\infty)=\bigcup_{n\ge0}[n,n+1)$ 是基元素的并，也开；两者不交非空，并为 $\mathbb R$。
> 4. (1) $k$ 无限时，$\mathbb A^1_k$ 的闭集是 $V(S)$。若 $S$ 含有非零多项式 $f$，则 $V(S)\subseteq V(f)$，而 $V(f)$ 是 $f$ 的根集，至多 $\deg f$ 个点，有限；若 $S$ 不含非零多项式（即 $S=\emptyset$ 或 $S\subseteq\{0\}$），则 $V(S)=k$。所以非空真闭集都是有限集，闭集只有 $\emptyset$、有限集、$k$。反过来，任意有限集 $\{c_1,\dots,c_m\}=V(\prod_{i=1}^m(x-c_i))$（$m=0$ 时取 $V(1)=\emptyset$）闭。于是开集是闭集 $\emptyset$ 的补 $k$、有限集的补（余有限集，包含 $k$ 自身），再加上闭集 $k$ 的补 $\emptyset$；这就是余有限拓扑。
>    (2) $k$ 有限时 $k^n$ 有限。单点集 $\{a\}=V(x_1-a_1,\dots,x_n-a_n)$ 闭，有限个单点集之并闭，而 $k^n$ 的每个子集都是有限个单点集的并，所以每个子集都闭，补集也闭即每个子集都开，拓扑是离散拓扑。
> 5. (1) $\operatorname{Spec}\mathbb Z$ 中的理想都是主理想 $(n)$（$n\ge0$）。$V((0))=\operatorname{Spec}\mathbb Z$；若 $n\ge1$，$\mathfrak p=(p)$ 或 $(0)$ 包含 $(n)$ 当且仅当 $p\mid n$（$(0)$ 不包含 $(n)$ 除非 $n=0$）；所以 $V((n))=\{(p):p\text{ 是 }n\text{ 的素因子}\}$，是有限集（$n=1$ 时为空集）。因此全体闭集为：$\emptyset$、全体 $\operatorname{Spec}\mathbb Z$，以及有限个“素数点” $\{(p):p\in F\}$ 组成的集合（$F$ 为有限素数集）。特别地，任何包含 $(0)$ 的闭集只能是 $\operatorname{Spec}\mathbb Z$。
>    (2) $T_0$：任取不同两点。若是 $(p)$ 与 $(q)$（$p\neq q$ 素数），开集 $D(p)=\{\mathfrak p:p\notin\mathfrak p\}$ 包含 $(q)$ 而不包含 $(p)$（因为 $p\in(p)$，而 $p\notin(q)$）。若是 $(0)$ 与 $(p)$，则 $D(p)$ 包含 $(0)$（$p\neq0$，所以 $p\notin(0)$）而不包含 $(p)$。所以 $T_0$ 成立。非 $T_1$：若 $\{(0)\}$ 闭，则它等于某个 $V(I)$；但 $(0)\in V(I)$ 意味着 $I\subseteq(0)$，即 $I=(0)$，于是 $V(I)=\operatorname{Spec}\mathbb Z$，不可能等于 $\{(0)\}$。所以 $\{(0)\}$ 不是闭集，由命题 2.6.2，$\operatorname{Spec}\mathbb Z$ 不是 $T_1$。
