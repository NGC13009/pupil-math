# 1.4 例子工厂（一）：Set、Grp、Mon、Pos

小朋友，学骑车要先看别人骑，学范畴也要先有一批看得见、摸得着的例子。这一节走进“例子工厂”，一次造出四个大范畴：集合与函数 $\mathbf{Set}$、群与群同态 $\mathbf{Grp}$、幺半群与幺半群同态 $\mathbf{Mon}$、偏序集与单调映射 $\mathbf{Pos}$。

它们有一个共同套路：$\textcolor{blue}{\text{对象是“集合 + 某种结构”，态射是“保持这种结构的函数”}}$，复合就是函数复合，恒等就是恒等函数。真正的活是逐条验证公理，并且把大小账记清楚：这四个范畴的对象都太多，组不成集合。

**编码约定。** 1.1 节要求不同对象对的 Hom 互不重叠。为落实这一点，本节把每个函数、同态、单调映射都按“带源对象和目标对象标签的三元组 $(A,B,f)$”来编码（等价地，可把每个 Hom 取成按对象对区分的不交副本）。即使前册把函数等同于它的图像，这里也把同一图像配上不同目标对象的情形视为不同的带标签态射。于是当 $(A,B)\ne(C,D)$ 时 $\mathrm{Hom}(A,B)\cap\mathrm{Hom}(C,D)=\varnothing$；下面四个例子的复合与恒等也都按这些带标签态射进行。下文说某个 Hom 族是某函数集的子集或与它等势，均指忽略源靶标签后的对应集合；带标签 Hom 族与它等势，集合性判断不受影响。

## 集合与函数：$\mathbf{Set}$

**例 1.4.1（集合范畴 $\mathbf{Set}$）**  
对象：所有集合。态射：从 $A$ 到 $B$ 的所有函数 $f:A\to B$。复合：函数复合 $(g\circ f)(a)=g(f(a))$。恒等：恒等函数 $1_A(a)=a$。

验证公理：

- **复合有定义且唯一**：若 $f:A\to B$、$g:B\to C$ 是函数，则每个 $a\in A$ 唯一确定 $g(f(a))\in C$，所以 $g\circ f:A\to C$ 是函数。
- **结合律**：对每个 $a\in A$，
  $$((h\circ g)\circ f)(a)=(h\circ g)(f(a))=h(g(f(a)))=(h\circ(g\circ f))(a),$$
  由函数外延性得 $(h\circ g)\circ f=h\circ(g\circ f)$。
- **恒等律**：$(f\circ1_A)(a)=f(1_A(a))=f(a)$，$(1_B\circ f)(a)=1_B(f(a))=f(a)$，由函数外延性得 $f\circ1_A=f=1_B\circ f$。

**大小账**：对固定集合 $A,B$，全体函数 $A\to B$ 组成集合 $B^A$（由幂集与分离公理，$B^A\subseteq\mathcal P(A\times B)$；函数概念见一年级上册第 2 单元）；在带标签编码下，$\mathrm{Hom}_{\mathbf{Set}}(A,B)$ 是与 $B^A$ 等势的带标签副本，所以 $\mathbf{Set}$ 是局部小范畴。但对象类不是集合：若所有集合组成集合 $V$，用分离公理取 $R=\{x\in V:x\notin x\}$，则 $R\in V$ 推出 $R\in R\iff R\notin R$，矛盾。所以 $\mathbf{Set}$ 是大范畴。由 1.3 节，$\mathbf{Set}$ 中的同构恰好是双射。

## 幺半群与 $\mathbf{Mon}$

**定义 1.4.2（幺半群，monoid）**  
一个**幺半群**是一个三元组 $(M,\cdot,e)$，其中 $M$ 是集合，$\cdot:M\times M\to M$ 是二元运算，$e\in M$，满足：

1. **结合律**：$(x\cdot y)\cdot z=x\cdot(y\cdot z)$ 对所有 $x,y,z\in M$ 成立；
2. **幺元律**：$e\cdot x=x=x\cdot e$ 对所有 $x\in M$ 成立。

群就是“每个元素还有逆元”的幺半群。现在先把逆元这条要求拿掉，留下的就是幺半群。例如 $(\mathbb N,+,0)$ 与 $(\mathbb N,\times,1)$ 都是幺半群；$(\mathbb N,+,0)$ 不是群，因为 $1$ 没有加法逆元。

**定义 1.4.3（幺半群同态，monoid homomorphism）**  
设 $(M,\cdot,e_M)$ 与 $(N,\cdot,e_N)$ 是幺半群。函数 $\varphi:M\to N$ 称为**幺半群同态**，如果

$$
\varphi(x\cdot y)=\varphi(x)\cdot\varphi(y)\quad(\forall x,y\in M),
\qquad
\varphi(e_M)=e_N.
$$

第二条不能省：从单元素幺半群 $(\{e\},\cdot,e)$ 到 $(\{0,1\},\times,1)$ 的映射 $e\mapsto0$ 保持乘法（$0\times0=0$），却不把幺元送到幺元。恒等函数 $1_M$ 是幺半群同态。若 $\varphi:M\to N$、$\psi:N\to P$ 都是幺半群同态，则对任意 $x,y\in M$，
$$
(\psi\circ\varphi)(x\cdot y)=\psi(\varphi(x)\cdot\varphi(y))
=\psi(\varphi(x))\cdot\psi(\varphi(y)),
$$
并且 $(\psi\circ\varphi)(e_M)=\psi(e_N)=e_P$，所以复合 $\psi\circ\varphi$ 仍是幺半群同态。

**例 1.4.4（幺半群范畴 $\mathbf{Mon}$）**  
对象：所有幺半群。态射：幺半群同态。复合：函数复合。恒等：恒等函数。上面的计算给出了复合封闭性；结合律与恒等律直接继承自 $\mathbf{Set}$ 中函数复合的性质。因此 $\mathbf{Mon}$ 是范畴。

**大小账**：$\mathrm{Hom}_{\mathbf{Mon}}(M,N)$ 是 $N^M$ 的子集（用分离公理取出满足两条同态条件的函数），所以是集合，$\mathbf{Mon}$ 局部小。对象类是真类：对每个集合 $X$，幂集 $(\mathcal P(X),\cup,\varnothing)$ 是幺半群（并集结合、空集是幺元）。若 $\mathbf{Mon}$ 的对象组成集合，用替换公理把每个幺半群的底层集合取出，得到集合 $\mathcal B$；每个 $\mathcal P(X)$ 都是其中一员，而 $\bigcup\mathcal B$ 是集合且对每个集合 $X$ 都有 $X\in\mathcal P(X)\in\mathcal B$，故 $X\in\bigcup\mathcal B$，这给出了所有集合的集合，矛盾。所以 $\mathbf{Mon}$ 的对象类是真类。

## 群与 $\mathbf{Grp}$

一年级下册第 9 单元已经定义过群：一个幺半群 $(G,\cdot,e)$，若每个 $g\in G$ 都有 $h\in G$ 使 $g\cdot h=e=h\cdot g$，就是群。群的逆元唯一，所以把 $g$ 的逆元记作 $g^{-1}$。

**定义 1.4.5（群同态，group homomorphism）**  
设 $(G,\cdot,e_G)$ 与 $(H,\cdot,e_H)$ 是群。函数 $\varphi:G\to H$ 称为**群同态**，如果
$$\varphi(x\cdot y)=\varphi(x)\cdot\varphi(y)\qquad(\forall x,y\in G).$$

对群同态，不必另外要求“保幺元”或“保逆元”，它们会自动成立：

**引理 1.4.6（群同态自动保幺元与逆元）**  
设 $\varphi:G\to H$ 是群同态，则 $\varphi(e_G)=e_H$，且对每个 $x\in G$ 有 $\varphi(x^{-1})=\varphi(x)^{-1}$。

**证明。** 由 $e_G=e_G\cdot e_G$ 得
$$\varphi(e_G)=\varphi(e_G\cdot e_G)=\varphi(e_G)\cdot\varphi(e_G).$$
在群 $H$ 中两边左乘 $\varphi(e_G)^{-1}$，左边得 $e_H$，右边得 $\varphi(e_G)$，所以 $\varphi(e_G)=e_H$。再由 $x^{-1}\cdot x=e_G$ 得
$$\varphi(x^{-1})\cdot\varphi(x)=\varphi(x^{-1}\cdot x)=\varphi(e_G)=e_H,$$
同理 $\varphi(x)\cdot\varphi(x^{-1})=e_H$；由 $H$ 中逆元唯一，$\varphi(x^{-1})=\varphi(x)^{-1}$。$\square$

恒等函数是群同态；若 $\varphi:G\to H$、$\psi:H\to K$ 都是群同态，则
$$(\psi\circ\varphi)(x\cdot y)=\psi(\varphi(x)\cdot\varphi(y))=\psi(\varphi(x))\cdot\psi(\varphi(y)),$$
所以 $\psi\circ\varphi$ 是群同态。

**例 1.4.7（群范畴 $\mathbf{Grp}$）**  
对象：所有群。态射：群同态。复合：函数复合。恒等：恒等函数。由上面的封闭性、$\mathbf{Set}$ 的结合律与恒等律，$\mathbf{Grp}$ 是范畴。例如 $n\mapsto2n$ 是 $(\mathbb Z,+)\to(\mathbb Z,+)$ 的群同态（$2(m+n)=2m+2n$），而 $n\mapsto n+1$ 不是（$0\mapsto1\ne0$）。

**大小账**：$\mathrm{Hom}_{\mathbf{Grp}}(G,H)\subseteq H^G$ 是集合，故局部小。对象类是真类：对每个集合 $X$，幂集 $\mathcal P(X)$ 在对称差（symmetric difference）
$$A\triangle B=(A\setminus B)\cup(B\setminus A)$$
下成群，$\varnothing$ 是幺元，且 $A\triangle A=\varnothing$；结合律可用特征函数（characteristic function）$\chi_{A\triangle B}=\chi_A+\chi_B\pmod2$ 逐点验证（这里 $\chi_A:X\to\{0,1\}$ 在 $A$ 的元素上取 $1$，其余取 $0$；这一步按 $x\in A$ 与否分情况，使用了外部 ZFC 的排中律）。与 $\mathbf{Mon}$ 同样用替换公理：若 $\mathbf{Grp}$ 的对象组成集合，取出底层集合组成集合 $\mathcal B$，其中包含每个 $\mathcal P(X)$；于是 $\bigcup\mathcal B$ 是集合且包含每个集合 $X$（因为 $X\in\mathcal P(X)$），矛盾。所以 $\mathbf{Grp}$ 的对象类也是真类。

在 $\mathbf{Grp}$ 中，同构恰好是双射群同态：同构当然是双射；反过来若 $\varphi:G\to H$ 是双射群同态，令 $\psi=\varphi^{-1}$，对任意 $a,b\in H$，写 $a=\varphi(x),b=\varphi(y)$，则 $\psi(ab)=\psi(\varphi(xy))=xy=\psi(a)\psi(b)$，所以 $\psi$ 也是群同态。

## 偏序集与 $\mathbf{Pos}$

**定义 1.4.8（偏序集，poset）**  
**偏序集**是一个集合 $P$ 配上关系 $\le_P$，满足：自反性 $x\le_P x$；反对称性 $x\le_P y$ 且 $y\le_P x$ 推出 $x=y$；传递性 $x\le_P y$ 且 $y\le_P z$ 推出 $x\le_P z$。

**定义 1.4.9（单调映射，monotone map）**  
设 $(P,\le_P)$ 与 $(Q,\le_Q)$ 是偏序集。函数 $\varphi:P\to Q$ 称为**单调映射**（也叫保序映射），如果
$$x\le_P y\ \Longrightarrow\ \varphi(x)\le_Q\varphi(y)\qquad(\forall x,y\in P).$$
注意它不要求“反射”序：$\varphi(x)\le_Q\varphi(y)$ 不必推出 $x\le_P y$；也不要求不同点映到不同点。常值映射总是单调的。

若 $\varphi:P\to Q$、$\psi:Q\to R$ 单调，则对 $x\le_P y$ 有 $\varphi(x)\le_Q\varphi(y)$，进而 $\psi(\varphi(x))\le_R\psi(\varphi(y))$，所以 $\psi\circ\varphi$ 单调。恒等映射 $1_P$ 单调，因为 $x\le_P y$ 时 $1_P(x)=x\le_P y=1_P(y)$。

**例 1.4.10（偏序集范畴 $\mathbf{Pos}$）**  
对象：所有偏序集。态射：单调映射。复合：函数复合。恒等：恒等映射。上面的验证说明 $\mathbf{Pos}$ 是范畴。

**大小账**：$\mathrm{Hom}_{\mathbf{Pos}}(P,Q)\subseteq Q^P$ 是集合，故局部小。对象类是真类：每个集合 $X$ 配上相等关系 $x\le y\iff x=y$ 都是偏序集；若所有偏序集组成集合，用替换公理取出它们的底层集合组成集合 $\mathcal B$，则每个集合 $X$ 都满足 $X\subseteq\bigcup\mathcal B$。对任意集合 $Y$，取 $X=\{Y\}$ 便得 $Y\in\bigcup\mathcal B$，于是 $\bigcup\mathcal B$ 以元素方式包含所有集合，与“所有集合不构成集合”矛盾。

> [!WARNING] 两个“偏序”不要混
> 在 $\mathbf{Pos}$ 里，$\textcolor{red}{\text{对象是一个个完整的偏序集}}$，态射是偏序集之间的单调映射。1.5 节还会把一个偏序集的**元素**当作对象，造出“薄范畴”：那里两个对象之间至多一支箭头。一个是“偏序集的大范畴”，一个是“由单个偏序集变来的小范畴”，名字相近，角色完全不同。

## 四个大范畴的大小账

| 范畴 | 对象 | 态射 | 每个 Hom 是集合？ | 对象类是集合？ |
| --- | --- | --- | --- | --- |
| $\mathbf{Set}$ | 所有集合 | 所有函数 | 是，子集于 $B^A$ | 否，真类 |
| $\mathbf{Grp}$ | 所有群 | 群同态 | 是，子集于 $H^G$ | 否，真类 |
| $\mathbf{Mon}$ | 所有幺半群 | 幺半群同态 | 是，子集于 $N^M$ | 否，真类 |
| $\mathbf{Pos}$ | 所有偏序集 | 单调映射 | 是，子集于 $Q^P$ | 否，真类 |

本节的验证只用函数外延性、集合运算和自然数/实数的基础性质，不用选择公理；除上面用外部排中律分段定义 $\chi_A$ 外，也不用排中律做非平凡的反证。四个范畴都是局部小的大范畴，所以后面只对小范畴证明的定理（例如需要“所有自然变换组成集合”时）不能直接套到它们身上。

## 动手试试

1. 证明 $(\mathbb N,\times,1)$ 是幺半群，并判断它是不是群。
2. 判断 $\varphi:(\mathbb N,+,0)\to(\mathbb N,+,0)$，$\varphi(n)=n+1$ 是不是幺半群同态，写出两条理由。
3. 判断下列映射是不是偏序集之间的单调映射：(a) $f:\{0<1\}\to\{0<1<2\}$，$f(0)=0,f(1)=2$；(b) $g:\{0<1\}\to\{0<1\}$，$g(0)=1,g(1)=0$；(c) 从任意偏序集到单点偏序集的常值映射。
4. 证明 $\varphi:(\mathbb Z,+)\to(\mathbb Z,+)$，$\varphi(n)=2n$ 是群同态但不是同构；再说明 $\psi(n)=n+1$ 不是群同态。
5. 举一个单调但不单射也不满射的映射例子（在偏序集之间），并说明它为什么单调。

> [!SUCCESS]- 答案与提示
> 1. 乘法结合律与交换律来自一年级对自然数乘法的结论；$1\cdot n=n=n\cdot1$，所以是幺半群。它不是群：$0$ 没有乘法逆元，因为对任意 $n\in\mathbb N$ 都有 $0\cdot n=0\ne1$。
> 2. 不是。第一条原因：$\varphi(0)=1\ne0$，不保幺元；第二条原因：$\varphi(1+1)=\varphi(2)=3$，而 $\varphi(1)+\varphi(1)=2+2=4$，也不保加法（不保幺半群的运算）。
> 3. (a) 是：唯一需要检查的 $0\le1$ 有 $f(0)=0\le2=f(1)$。(b) 不是：$0\le1$ 但 $g(0)=1\not\le0=g(1)$。(c) 是：单点偏序集只有 $*\le*$，常值映射把任何 $x\le y$ 都送到 $*\le*$。
> 4. $\varphi(m+n)=2(m+n)=2m+2n=\varphi(m)+\varphi(n)$，所以是群同态。若 $\varphi$ 是同构，它作为函数必须是双射（1.3 节），但 $1$ 不在像中：不存在 $n\in\mathbb Z$ 使 $2n=1$，所以不是满射，从而不是同构。$\psi$ 不保幺元：$\psi(0)=1\ne0$；也不保加法：$\psi(1+1)=3\ne4=\psi(1)+\psi(1)$，所以不是群同态。
> 5. 例如 $c:\{0<1\}\to\{0<1\}$，$c(0)=c(1)=0$。单调：唯一要查的 $0\le1$ 满足 $c(0)=0\le0=c(1)$。不单射：$0\ne1$ 但 $c(0)=c(1)$；不满射：$1$ 不在像中。
