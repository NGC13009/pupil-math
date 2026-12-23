# 7.3 线性映射、核、像、$\mathrm{Hom}_k(V,W)$；单射、满射、同构

小朋友，我们在第 1、2 单元换过几副眼镜：在度量空间之间看“保持距离”的映射，在拓扑空间之间看“保持开集”的连续映射。这一节轮到向量空间之间的“好映射”：它不必保持长度或开集，但要保持**加法与数乘**。这样的映射叫线性映射。

一旦有了线性映射，就有两个天然要问的问题：它会不会把不同的向量压到同一个点（单射）？它能不能铺满目标空间（满射）？用核与像就能把这两个问题翻译成“集合等不等于 $\{0\}$”或“等不等于整个空间”。最后，把两个空间之间的所有线性映射收成一个大集合 $\mathrm{Hom}_k(V,W)$，它自己又变成一个向量空间。

本节始终固定域 $k$，$V,W,U$ 都指 $k$-向量空间，“线性”都指 $k$-线性。

## 线性映射的定义与直接推论

**定义 7.3.1（线性映射）**  
映射 $T:V\to W$ 叫 $\textcolor{blue}{k\text{-线性映射}}$，如果对一切 $u,v\in V$、$a,b\in k$，有 $\textcolor{blue}{T(au+bv)=aT(u)+bT(v)}$。如果 $V=W$，线性映射 $T:V\to V$ 也叫 $V$ 上的**线性变换**或**自同态**。

**命题 7.3.2（等价的两条）**  
$T:V\to W$ 线性，当且仅当以下两条同时成立：$T(u+v)=T(u)+T(v)$（$\forall u,v\in V$）与 $T(av)=aT(v)$（$\forall a\in k,\ v\in V$）。

**证明**  
若 $T$ 线性，取 $a=b=1$ 得第一条。又代 $a=b=0$、$u=v=0_V$，用命题 7.2.2(3) 得 $T(0_V)=0_kT(0_V)+0_kT(0_V)=0_W+0_W=0_W$；再取 $b=0$、$v=0_V$，得 $T(au)=aT(u)+0_kT(0_V)=aT(u)$。反过来，若两条成立，则 $T(au+bv)=T(au)+T(bv)=aT(u)+bT(v)$。 $\square$

所以线性映射就是“保持加法、也保持数乘”的映射。立刻得到：

- $T(0_V)=0_W$（上面已证）；
- $T(-v)=-T(v)$：$T(v)+T(-v)=T(v+(-v))=T(0_V)=0_W$，由负向量唯一性得 $T(-v)=-T(v)$；
- $T(u-v)=T(u)-T(v)$：由 $T(u+(-v))=T(u)+T(-v)=T(u)-T(v)$；
- 对任意 $n\ge1$、$a_1,\dots,a_n\in k$、$v_1,\dots,v_n\in V$，用归纳法可得 $T(a_1v_1+\cdots+a_nv_n)=a_1T(v_1)+\cdots+a_nT(v_n)$。归纳步骤：$n=1$ 是数乘；设对 $n-1$ 成立，则 $T\bigl(\sum_{i=1}^{n-1}a_iv_i+a_nv_n\bigr)=T\bigl(\sum_{i=1}^{n-1}a_iv_i\bigr)+a_nT(v_n)=\sum_{i=1}^{n}a_iT(v_i)$。

## 第一批例子

1. **恒等映射与零映射**：$\mathrm{id}_V:V\to V$，$v\mapsto v$；$0_{V,W}:V\to W$，$v\mapsto0_W$。两者都线性：$\mathrm{id}_V(au+bv)=au+bv$；$0(au+bv)=0=a0+b0$。
2. **数乘映射**：固定 $c\in k$，$M_c:V\to V$，$M_c(v)=cv$。线性：$M_c(au+bv)=c(au+bv)=c(au)+c(bv)=(ca)u+(cb)v=a(cu)+b(cv)$，这里用了 $k$ 的乘法交换律。几何上 $c=2$ 是把每支箭拉长两倍；$c=-1$ 是把每支箭反向。
3. **坐标投影**：$\pi_i:k^n\to k$，$(x_1,\dots,x_n)\mapsto x_i$；以及把前 $m$ 个坐标取出的映射 $k^n\to k^m$。逐分量验证线性。
4. **显式公式的映射**：$T:k^3\to k^2$，$T(x,y,z)=(x-y,\ 2y+z)$。对 $a,b\in k$、$u=(x,y,z)$、$v=(x',y',z')$，$T(au+bv)=\bigl(a(x-y)+b(x'-y'),\ a(2y+z)+b(2y'+z')\bigr)=aT(u)+bT(v)$。第 7.6 节会说明：$k^n\to k^m$ 的线性映射全部都能写成这样的坐标公式，也就是矩阵。
5. **求导**：$D:k[x]\to k[x]$，$D\bigl(\sum_{i=0}^n a_ix^i\bigr)=\sum_{i=1}^n i\,a_ix^{i-1}$，这里 $i$ 表示 $i\cdot1_k$。若 $f=\sum a_ix^i$、$g=\sum b_ix^i$、$c,d\in k$，则 $cf+dg$ 的 $x^{j+1}$ 系数是 $c\,a_{j+1}+d\,b_{j+1}$，求导后 $x^j$ 的系数是 $(j+1)(c\,a_{j+1}+d\,b_{j+1})=c(j+1)a_{j+1}+d(j+1)b_{j+1}$，正是 $cD(f)+dD(g)$ 的 $x^j$ 系数，故 $D$ 线性。注意在特征 $p$ 的域上 $D(x^p)=p\,x^{p-1}=0$，非零多项式也能被求导送到 $0$；这不破坏线性。
6. **求值**：对固定 $c\in k$，$\mathrm{ev}_c:k[x]\to k$，$f\mapsto f(c)$。由多项式的加法与数乘是逐系数的，代入 $c$ 后满足 $\mathrm{ev}_c(af+bg)=a\mathrm{ev}_c(f)+b\mathrm{ev}_c(g)$。
7. **定积分**：$I:C([0,1],\mathbb R)\to\mathbb R$，$I(f)=\int_0^1f(x)\,dx$。由积分的线性性质，$I(af+bg)=aI(f)+bI(g)$。
8. **移位**：在 $k^{\mathbb N}$ 上定义右移 $R(a_0,a_1,\dots)=(0,a_0,a_1,\dots)$、左移 $L(a_0,a_1,\dots)=(a_1,a_2,\dots)$，两者都只动分量、逐分量验证即得线性。在有限支集空间 $k^{(\mathbb N)}$ 上同样有这两个线性映射。

> [!WARNING] 两个常见的“不是线性”
> $F:\mathbb R\to\mathbb R$，$F(x)=x+1$ 不是线性：$F(0)=1\ne0$。$Q:\mathbb R^2\to\mathbb R$，$Q(x,y)=xy$ 也不是线性：$Q(1,1)=1$，但 $Q(1,0)+Q(0,1)=0$，不满足可加性。
> 另外，“线性”依赖标量域！$\mathbb C\to\mathbb C$，$z\mapsto\bar z$（共轭）是 $\mathbb R$-线性的，却不是 $\mathbb C$-线性的：$\overline{\mathrm i\cdot1}=-\mathrm i$，而 $\mathrm i\cdot\overline{1}=\mathrm i$，两者不等。同一个映射，换一个标量域就换了一个身份。

## 核与像

**定义 7.3.3（核与像）**  
设 $T:V\to W$ 线性。令 $\textcolor{blue}{\ker T}=\{v\in V:T(v)=0_W\}$、$\textcolor{blue}{\operatorname{im}T}=\{T(v):v\in V\}$，分别叫 $T$ 的**核**与**像**。

先检查它们对线性组合封闭（7.4 会正式把它们叫作子空间）：

- $0_V\in\ker T$，因为 $T(0_V)=0_W$；若 $u,v\in\ker T$，则 $T(au+bv)=aT(u)+bT(v)=0$，故 $au+bv\in\ker T$。
- $\operatorname{im}T$ 非空（含 $0_W=T(0_V)$）；若 $w_1=T(u)$、$w_2=T(v)$，则 $aw_1+bw_2=aT(u)+bT(v)=T(au+bv)\in\operatorname{im}T$。

$T$ 是满射，按定义就是每个 $w\in W$ 都是某个 $T(v)$，即 $\operatorname{im}T=W$。

**定理 7.3.4（单射的核判别）**  
$T:V\to W$ 是单射，当且仅当 $\textcolor{green}{\ker T=\{0_V\}}$。

**证明**  
（$\Rightarrow$）设 $v\in\ker T$，则 $T(v)=0_W$。又 $T(0_V)=0_W$。单射给出 $v=0_V$；所以 $\ker T\subseteq\{0_V\}$，而 $0_V\in\ker T$，故相等。

（$\Leftarrow$）设 $\ker T=\{0_V\}$，且 $T(u)=T(v)$。由 $T$ 线性，$T(u-v)=T(u)-T(v)=0_W$，故 $u-v\in\ker T=\{0_V\}$，即 $u-v=0_V$；两边加 $v$ 得 $u=v$。所以 $T$ 单射。 $\square$

核还告诉你方程 $T(v)=w$ 的全部解长什么样（这一句在第 7.7 节会用商空间重讲）：若 $T(v_0)=w$，则 $\{v\in V:T(v)=w\}=\{v_0+u:u\in\ker T\}$。确实，$T(v_0+u)=T(v_0)+T(u)=w+0=w$；反过来若 $T(v)=w$，则 $T(v-v_0)=0$，即 $v=v_0+(v-v_0)$ 且 $v-v_0\in\ker T$。所以线性方程的解集要么空，要么是核的一个“平移副本”。

## 同构

**定义 7.3.5（同构）**  
若线性映射 $T:V\to W$ 是双射（既单又满），则称 $T$ 是 $k$-向量空间的**同构**，记 $V\cong W$（确切写出 $T$ 时写 $T:V\xrightarrow{\sim}W$）。

**命题 7.3.6**  
1. 若线性 $T:V\to W$ 是双射，则逆映射 $T^{-1}:W\to V$ 也是线性的；因此 $T^{-1}$ 也是同构。
2. 两个线性映射的复合 $T\circ S$ 仍线性（约定 $T\circ S$ 表示先做 $S$ 再做 $T$）；复合满足结合律，$\mathrm{id}_V$ 是中性的。
3. 同构关系自反、对称、传递。

**证明**  
1. 任取 $w_1,w_2\in W$、$a,b\in k$，令 $v_1=T^{-1}(w_1)$、$v_2=T^{-1}(w_2)$，则 $T(v_1)=w_1$、$T(v_2)=w_2$。由 $T$ 线性，$T(av_1+bv_2)=aw_1+bw_2$。两边作用 $T^{-1}$ 得 $av_1+bv_2=T^{-1}(aw_1+bw_2)$，即 $T^{-1}(aw_1+bw_2)=aT^{-1}(w_1)+bT^{-1}(w_2)$。
2. 设 $S:U\to V$、$T:V\to W$ 线性，则
   $$
   (T\circ S)(au+bv)=T\bigl(S(au+bv)\bigr)=T\bigl(aS(u)+bS(v)\bigr)=aT(S(u))+bT(S(v)).
   $$
   结合律与恒等映射的中性直接来自映射复合的结合律和恒等映射的定义：对每个 $v$，两边取值相同。
3. 自反：$\mathrm{id}_V$ 线性双射，逆是自身。对称：由第 1 条。传递：若 $S:U\to V$、$T:V\to W$ 都是线性双射，则 $T\circ S$ 线性（第 2 条），且双射的复合是双射（逆为 $S^{-1}\circ T^{-1}$），故是同构。 $\square$

同构的两个空间，在只谈“加法、数乘和线性映射”的问题里一模一样。但要注意：同构不是“相等”，而且 7.4 会看到，有限维空间 $V$ 与 $k^n$ 的同构需要先选一组基，不同的基给出不同的同构。

## $\mathrm{Hom}_k(V,W)$ 自己也是向量空间

**定义 7.3.7**  
记
$$
\textcolor{blue}{\mathrm{Hom}_k(V,W)}=\{T:V\to W:T\text{ 是 }k\text{-线性映射}\}.
$$
它是集合（是函数集合 $W^V$ 的子集，用分离公理可以截出来）。在它上面规定**逐点**加法与数乘：
$$
(S+T)(v):=S(v)+T(v),\qquad (aS)(v):=a\,S(v)\qquad(v\in V).
$$

首先要确认：$S+T$ 与 $aS$ 仍是线性的，不能跑出 $\mathrm{Hom}_k(V,W)$。对 $u,v\in V$、$a,b\in k$：

$$
\begin{aligned}
(S+T)(au+bv)&=S(au+bv)+T(au+bv)\\
&=aS(u)+bS(v)+aT(u)+bT(v)\\
&=a\bigl(S(u)+T(u)\bigr)+b\bigl(S(v)+T(v)\bigr)=a(S+T)(u)+b(S+T)(v),
\end{aligned}
$$
倒数第二步交换了 $W$ 中加法的次序，并用分配律把 $a$、$b$ 提出来。类似地，
$$
(cS)(au+bv)=cS(au+bv)=c\bigl(aS(u)+bS(v)\bigr)=(ca)S(u)+(cb)S(v),
$$
而 $a(cS)(u)+b(cS)(v)=(ac)S(u)+(bc)S(v)$；因为 $k$ 的乘法交换，$ca=ac$、$cb=bc$，所以 $cS$ 线性。

**定理 7.3.8**  
按上述逐点运算，$\mathrm{Hom}_k(V,W)$ 是 $k$-向量空间。

**证明**  
零元素是零映射 $0:v\mapsto0_W$（已证线性）。八条公理全部在 $W$ 中逐点验证。例如对 $R,S,T\in\mathrm{Hom}_k(V,W)$ 与每个 $v\in V$，
$$
\bigl((R+S)+T\bigr)(v)=\bigl(R(v)+S(v)\bigr)+T(v)=R(v)+\bigl(S(v)+T(v)\bigr)=\bigl(R+(S+T)\bigr)(v),
$$
用 $W$ 的 (V1)，故函数相等。又 $\bigl(a(S+T)\bigr)(v)=a(S(v)+T(v))=aS(v)+aT(v)=(aS+aT)(v)$，用 $W$ 的 (V5)。其余 (V2)–(V4)、(V6)–(V8) 同法：
$$
(S+T)(v)=S(v)+T(v)=T(v)+S(v)=(T+S)(v),
$$
$$
(S+0)(v)=S(v)+0_W=S(v),\qquad \bigl(S+(-1)S\bigr)(v)=S(v)-S(v)=0_W,
$$
$$
\bigl((ab)S\bigr)(v)=(ab)S(v)=a\bigl(bS(v)\bigr)=\bigl(a(bS)\bigr)(v),\qquad (1S)(v)=S(v).
$$
所以八条全成立。 $\square$

两个重要特例先记下名字：

- $\textcolor{blue}{\mathrm{End}_k(V)}:=\mathrm{Hom}_k(V,V)$，叫 $V$ 的**自同态空间**；
- $\textcolor{blue}{V^*}:=\mathrm{Hom}_k(V,k)$，叫 $V$ 的**代数对偶空间**，它的元素叫线性泛函；这是第 8 单元的主角。

## 复合、加法与分配律

设 $S:U\to V$、$T:V\to W$、$R:W\to X$ 都线性。

- **复合线性**：已在命题 7.3.6(2) 证明。
- **结合律**：$(R\circ T)\circ S=R\circ(T\circ S)$，因为映射复合满足结合律。
- **复合对加法的分配律**：对 $S_1,S_2\in\mathrm{Hom}_k(U,V)$、$T,T_1,T_2\in\mathrm{Hom}_k(V,W)$，
  $$
  T\circ(S_1+S_2)=T\circ S_1+T\circ S_2,\qquad (T_1+T_2)\circ S=T_1\circ S+T_2\circ S.
  $$
  证明第一条：对每个 $u\in U$，
  $$
  \bigl(T\circ(S_1+S_2)\bigr)(u)=T\bigl(S_1(u)+S_2(u)\bigr)=T(S_1(u))+T(S_2(u))=(T\circ S_1+T\circ S_2)(u).
  $$
  第二条更直接：$(T_1+T_2)(S(u))=T_1(S(u))+T_2(S(u))$。
- **标量与复合**：对 $c\in k$，
  $$
  (cT)\circ S=c(T\circ S)=T\circ(cS).
  $$
  验证中间一步：$((cT)\circ S)(u)=(cT)(S(u))=c\,T(S(u))=(c(T\circ S))(u)$；右边一步：$(T\circ(cS))(u)=T(cS(u))=cT(S(u))$，这里用了 $T$ 线性。

**推论 7.3.9** $\mathrm{End}_k(V)$ 配上逐点加法和复合 $\circ$ 是一个有单位元的环（不一定是交换环），单位元是 $\mathrm{id}_V$，零元是零映射。

这正是第 5 单元“自同态环 $\mathrm{End}(G)$”的思想，现在群换成了向量空间、群同态换成了线性映射，并且还多了 $k$-数乘。注意复合一般不交换：在 $\mathbb R[x]$ 上，令 $D(p)=p'$、$M(p)=xp$，则
$$
(D\circ M)(1)=D(x)=1,\qquad (M\circ D)(1)=M(0)=0,
$$
所以 $D\circ M\ne M\circ D$。第 7.6 节会把这套复合翻译成矩阵乘法，第 7.8 节会把可逆的线性变换收集成群 $GL(V)$。

> [!NOTE] 逻辑账本
> 本节的一切验证都是“逐点代入公理”，只涉及有限条等式与函数相等。在 ZF 中可以直接写出证明；在纯 CIC 中，函数空间上的逐点相等还需显式加入函数外延性公理，或改用 setoid／逐点相等表述。没有用到选择公理；也没有用排中律做存在性的分岔。账本上本节无新增记号。

## 动手试试

1. 判断下列映射是否 $\mathbb R$-线性，并说明理由（不是线性的给出一个具体违反的例子）：
   (1) $T:\mathbb R^2\to\mathbb R^2$，$T(x,y)=(x+y,\,2x-y)$；
   (2) $F:\mathbb R\to\mathbb R$，$F(x)=x+1$；
   (3) $Q:\mathbb R^2\to\mathbb R$，$Q(x,y)=xy$；
   (4) $D:\mathbb R[x]\to\mathbb R[x]$，$D(f)=f'$；
   (5) 共轭 $z\mapsto\bar z$（问：$\mathbb R$-线性吗？$\mathbb C$-线性吗？）。
2. 设 $T:\mathbb R^3\to\mathbb R^2$，$T(x,y,z)=(x+y,\,y+z)$。求 $\ker T$ 与 $\operatorname{im}T$；$T$ 是单射、满射还是双射？
3. 设 $T:V\to W$ 线性。证明：
   (1) $T$ 单射 $\iff$ 每个方程 $T(v)=w$ 至多有一个解；
   (2) $T$ 满射 $\iff$ 每个方程 $T(v)=w$ 至少有一个解；
   (3) 因此 $T$ 是同构 $\iff$ 每个 $w\in W$ 都恰有一个原像。
4. 在 $\mathrm{Hom}_k(V,W)$ 中，直接用逐点定义：(1) 验证 $S+T$ 线性；(2) 验证向量空间公理 (V6)、(V7)、(V8) 对逐点运算成立。每一步注明用了 $W$ 的哪条公理或 $k$ 的哪条公理。
5. 在 $\mathbb R[x]$ 上令 $D(p)=p'$、$M(p)=xp$。求 $(D\circ M)(x^2)$ 与 $(M\circ D)(x^2)$；证明对所有 $p\in\mathbb R[x]$ 有 $D\circ M-M\circ D=\mathrm{id}$，并说明 $D\circ M$ 与 $M\circ D$ 都是 $\mathrm{End}_{\mathbb R}(\mathbb R[x])$ 的元素。

> [!SUCCESS]- 答案与提示
> 1. (1) 是。对 $a,b\in\mathbb R$、$u=(x,y)$、$v=(x',y')$，$T(au+bv)=(a(x+y)+b(x'+y'),\,2(ax+bx')-(ay+by'))=aT(u)+bT(v)$（逐分量）。
>    (2) 不是。$F(0)=1\ne0$，线性映射必须把 $0$ 送到 $0$；或 $F(1)+F(1)=4\ne3=F(2)$。
>    (3) 不是。$Q(1,1)=1$，而 $Q(1,0)+Q(0,1)=0+0=0$，不满足可加性；也可看 $Q(0,0)=0$ 但 $(x,y)\mapsto xy$ 不齐次。
>    (4) 是。求导的线性：$(af+bg)'=af'+bg'$（按系数逐项算，见正文例 5）。
>    (5) 作为 $\mathbb R$-线性：是，因为对 $a,b\in\mathbb R$，$\overline{az+bw}=\bar a\bar z+\bar b\bar w=a\bar z+b\bar w$。作为 $\mathbb C$-线性：不是，取 $z=1$、$a=\mathrm i$，左边 $\overline{\mathrm i\cdot1}=-\mathrm i$，右边 $\mathrm i\overline1=\mathrm i$，不等。
> 2. $\ker T=\{(x,y,z):x+y=0,\ y+z=0\}$。由 $x=-y$、$z=-y$ 得 $\ker T=\{(-t,t,-t):t\in\mathbb R\}$，含非零向量 $(-1,1,-1)$，故 $T$ 不单射。$\operatorname{im}T$：对任意 $(p,q)\in\mathbb R^2$，取 $(x,y,z)=(p,0,q)$ 得 $T(p,0,q)=(p,q)$，故 $\operatorname{im}T=\mathbb R^2$，$T$ 满射。它不单但满，所以不是双射（不是同构）。
> 3. (1) 若 $T$ 单射，$T(v)=T(v')=w$ 推出 $v=v'$，故每个 $w$ 至多一个原像。反过来若每个 $w$ 至多一个原像，取 $w=0_W$：$T(v)=0_W$ 至多一个解，而 $T(0_V)=0_W$ 已经是一个解，故 $\ker T=\{0_V\}$，由定理 7.3.4 得 $T$ 单射。
>    (2) 每个 $w$ 至少有一个原像，就是 $w\in\operatorname{im}T$ 对一切 $w$ 成立，即 $\operatorname{im}T=W$，正是满射的定义。
>    (3) 每个 $w$“恰有一个”＝“至少一个且至多一个”，由 (1)(2) 等价于 $T$ 单且满，即同构。
> 4. (1) 对 $u,v\in V$、$a,b\in k$：$(S+T)(au+bv)=S(au+bv)+T(au+bv)=aS(u)+bS(v)+aT(u)+bT(v)=a(S(u)+T(u))+b(S(v)+T(v))=a(S+T)(u)+b(S+T)(v)$，其中交换、结合用了 $W$ 的 (V1)(V2)，提取标量用了 $W$ 的 (V5)。
>    (2) 对每个 $v\in V$：$\bigl((a+b)S\bigr)(v)=(a+b)S(v)=aS(v)+bS(v)=(aS+bS)(v)$（用 $W$ 的 (V6)，以及 $k$ 中 $a+b$ 与 $W$ 中标量乘法的定义）；$\bigl((ab)S\bigr)(v)=(ab)S(v)=a(bS(v))=\bigl(a(bS)\bigr)(v)$（用 $W$ 的 (V7)）；$(1S)(v)=1S(v)=S(v)$（用 $W$ 的 (V8)）。函数逐点相等即相等，所以 (V6)–(V8) 成立。
> 5. $(D\circ M)(x^2)=D(x^3)=3x^2$；$(M\circ D)(x^2)=M(2x)=2x^2$。一般地，$D(M(p))=D(xp)=p+xp'$（$xp$ 的导数：乘积求导，或按系数验证），而 $M(D(p))=xp'$；相减得 $(D\circ M-M\circ D)(p)=p$，即 $D\circ M-M\circ D=\mathrm{id}$。因为 $D,M$ 都线性，命题 7.3.6(2) 说明 $D\circ M$、$M\circ D$ 线性；且它们是从 $\mathbb R[x]$ 到自身的线性映射，所以属于 $\mathrm{End}_{\mathbb R}(\mathbb R[x])$。特别在 $p=1$ 时 $(D\circ M)(1)=1\ne0=(M\circ D)(1)$，说明复合不交换。
