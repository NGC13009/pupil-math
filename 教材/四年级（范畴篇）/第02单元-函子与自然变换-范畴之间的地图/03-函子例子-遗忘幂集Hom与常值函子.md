# 2.3 函子例子：遗忘、幂集、Hom 与常值函子

小朋友，上一节我们知道了函子要遵守哪两条规矩。这一节去“例子工厂”参观：把数学里最常见的几座范畴城 $\mathbf{Set}$、$\mathbf{Grp}$、$\mathbf{Mon}$、$\mathbf{Pos}$ 拿来，看看它们之间有哪些天然的地图。

请记住本节的约定：这些范畴都是**局部小的大范畴**，对象类是真类，但每个 Hom 是集合。我们只逐个例子验证函子公理，$\textcolor{red}{\text{不把需要小范畴的定理套到它们头上}}$。本节的例子后面会反复用到。

## 遗忘函子：只记得底层集合

**例 2.3.1（三种遗忘函子，forgetful functor）**

1. **群的遗忘函子** $U:\mathbf{Grp}\to\mathbf{Set}$：  
   对群 $(G,\cdot,e_G,{}^{-1})$，令 $U(G)$ 为其底层集合 $G$；对群同态 $\varphi:G\to H$，令 $U(\varphi)$ 为同一个映射 $\varphi:G\to H$。  
   验证：恒等同态 $1_G$ 的底层映射就是集合恒等 $1_G$，所以 $U(1_G)=1_{U(G)}$；两个群同态的复合作为映射就是底层函数的复合，所以 $U(\psi\circ\varphi)=U(\psi)\circ U(\varphi)$。故 $U$ 是函子。

2. **幺半群的遗忘函子** $U:\mathbf{Mon}\to\mathbf{Set}$：  
   幺半群是带乘法 $\cdot$ 与恒等元 $e_M$ 的集合，满足结合律与 $e_M\cdot m=m=m\cdot e_M$；幺半群同态保持乘法与恒等元。令 $U(M,\cdot,e_M)$ 为底层集合 $M$，$U(\varphi)$ 为同一个映射。恒等与复合的验证与上面逐字相同，故 $U$ 是函子。

3. **偏序集的遗忘函子** $U:\mathbf{Pos}\to\mathbf{Set}$：  
   偏序集是带偏序 $\le_P$ 的集合 $P$；态射是保序映射 $f:P\to Q$，即 $x\le_P y\Rightarrow f(x)\le_Q f(y)$。令 $U(P,\le_P)=P$，$U(f)$ 为同一个函数。恒等映射保序，保序映射的复合仍保序，所以 $U$ 是函子。

4. **只忘逆元**：$G\mapsto(G,\cdot,e_G)$ 给出函子 $\mathbf{Grp}\to\mathbf{Mon}$，它忘掉逆运算，只保留乘法与恒等元。它也可以看成包含函子 $\mathbf{Grp}\hookrightarrow\mathbf{Mon}$（因为两个群之间的幺半群同态自动保逆元：$\varphi(g^{-1})\varphi(g)=\varphi(g^{-1}g)=\varphi(e_G)=e_H$，两边右乘 $\varphi(g)^{-1}$ 得 $\varphi(g^{-1})=\varphi(g)^{-1}$）；名字不同，函子相同。

> [!WARNING] 遗忘函子会“忘结构”，但不一定反映同构
> 遗忘函子确实会丢掉信息。例如 $U:\mathbf{Grp}\to\mathbf{Set}$ 把乘法、恒等元、逆元全忘了，$U(G)$ 只是一个集合。  
> 但要注意：$\textcolor{red}{\text{遗忘函子保同构，却不一定反映同构}}$。$U:\mathbf{Grp}\to\mathbf{Set}$ 是反映同构的：若群同态 $\varphi:G\to H$ 的底层函数是双射，则逆函数 $\varphi^{-1}$ 自动保持乘法（因为 $\varphi^{-1}(h_1h_2)=\varphi^{-1}(\varphi(g_1)\varphi(g_2))=\varphi^{-1}(\varphi(g_1g_2))=g_1g_2=\varphi^{-1}(h_1)\varphi^{-1}(h_2)$，其中 $h_i=\varphi(g_i)$），所以 $\varphi$ 是同构。  
> 但 $U:\mathbf{Pos}\to\mathbf{Set}$ **不**反映同构：取 $A=\{a,b\}$ 带离散偏序（只有 $a\le a$、$b\le b$），$B=\{0,1\}$ 带链偏序 $0\le1$，定义 $f(a)=0$、$f(b)=1$。$f$ 保序（$A$ 中没有非平凡的可比对），且是双射，所以 $U(f)$ 是 $\mathbf{Set}$ 中的同构。但 $f$ 不是 $\mathbf{Pos}$ 中的同构：若 $g:B\to A$ 是它的逆且保序，由 $0\le1$ 得 $a=g(0)\le g(1)=b$，与 $A$ 的离散偏序矛盾。$\textcolor{green}{\text{所以 }U(f)\text{ 是同构不能推出 }f\text{ 是同构。}}$

## 幂集函子：直像与逆像，一个保并一个保交

2.1 节与 2.2 节已经定义了两个幂集函子：

- $\mathcal P_+:\mathbf{Set}\to\mathbf{Set}$（协变）：$A\mapsto\mathcal P(A)$，$f\mapsto(S\mapsto f(S))$；
- $\mathcal P:\mathbf{Set}^{\mathrm{op}}\to\mathbf{Set}$（逆变的逆像函子）：$A\mapsto\mathcal P(A)$，$f\mapsto(S\mapsto f^{-1}(S))$。

它们都来自“幂集”这个对象映射，但态射方向不同，因此对集合运算的脾气也不同。

**命题 2.3.2（直像保并，逆像保交）**  
设 $f:X\to Y$ 是函数。

1. 对任意一族子集 $(S_i)_{i\in I}$（$S_i\subseteq X$），有
   $$f\Bigl(\bigcup_{i\in I}S_i\Bigr)=\bigcup_{i\in I}f(S_i),\qquad f(\varnothing)=\varnothing.$$
2. 对任意 $S,T\subseteq X$，有
   $$f(S\cap T)\subseteq f(S)\cap f(T).$$
   反向包含一般不成立：取 $X=\{0,1\}$、$Y=\{*\}$、$f$ 为唯一常值函数、$S=\{0\}$、$T=\{1\}$，则
   $$f(S\cap T)=f(\varnothing)=\varnothing\ne\{*\}=\{*\}\cap\{*\}=f(S)\cap f(T).$$
   同样，$f$ 一般也不保补集：上例中 $f(X\setminus S)=f(\{1\})=\{*\}$，而 $Y\setminus f(S)=\{*\}\setminus\{*\}=\varnothing$。
3. 对任意 $U,V\subseteq Y$，逆像满足
   $$f^{-1}(U\cup V)=f^{-1}(U)\cup f^{-1}(V),\qquad f^{-1}(U\cap V)=f^{-1}(U)\cap f^{-1}(V),$$
   $$f^{-1}(Y\setminus U)=X\setminus f^{-1}(U).$$

**证明。** 1. 用元素追踪。$y\in f(\bigcup_i S_i)$ 当且仅当存在 $x\in\bigcup_i S_i$ 使 $f(x)=y$，当且仅当存在 $i\in I$ 与 $x\in S_i$ 使 $f(x)=y$，当且仅当 $y\in\bigcup_i f(S_i)$。而 $f(\varnothing)$ 不含任何元素，故 $f(\varnothing)=\varnothing$。

2. 若 $y\in f(S\cap T)$，则 $y=f(x)$ 且 $x\in S\cap T$，于是 $x\in S$、$x\in T$，所以 $y\in f(S)$ 且 $y\in f(T)$，即 $y\in f(S)\cap f(T)$。反例的计算已写在题目中，说明不能把 $\subseteq$ 换成 $=$。

3. 只证交集与补集，并集完全类似。对 $x\in X$：
   $$x\in f^{-1}(U\cap V)\iff f(x)\in U\cap V\iff f(x)\in U\text{ 且 }f(x)\in V\iff x\in f^{-1}(U)\cap f^{-1}(V);$$
   $$x\in f^{-1}(Y\setminus U)\iff f(x)\in Y\setminus U\iff f(x)\notin U\iff x\notin f^{-1}(U)\iff x\in X\setminus f^{-1}(U).$$
   由集合外延性得两条等式。$\square$

> [!TIP] 方向不同，保的东西也不同
> $\mathcal P_+$ 协变，保任意并（并起来再送 = 送完再并），却不保交；$\mathcal P$ 逆变，并、交、补全保（取逆像与集合运算交换）。第4单元会把“保并/保交”升级成“保余极限/保极限”的一般说法。

## Hom 函子：从每个对象发出与进入的箭头

固定局部小范畴 $\mathcal C$ 与对象 $A$。2.2 节已经认过脸，这里正式把它当例子验一遍，并看看 $\mathcal C=\mathbf{Set}$ 时是什么。

**例 2.3.3（Hom 函子 $h^A$ 与 $h_A$）**  
定义

$$h^A=\mathrm{Hom}_{\mathcal C}(A,-)=\mathcal C(A,-):\mathcal C\to\mathbf{Set},$$
$$B\mapsto\mathcal C(A,B),\qquad (f:B\to B')\mapsto\bigl(h^A(f):u\mapsto f\circ u\bigr);$$

$$h_A=\mathrm{Hom}_{\mathcal C}(-,A)=\mathcal C(-,A):\mathcal C^{\mathrm{op}}\to\mathbf{Set},$$
$$B\mapsto\mathcal C(B,A),\qquad (f:B\to B')\mapsto\bigl(h_A(f^{\mathrm{op}}):u\mapsto u\circ f\bigr).$$
这里要求 $\mathcal C$ 局部小，这样每个 $\mathcal C(A,B)$、$\mathcal C(B,A)$ 才是集合，函子才能取值在 $\mathbf{Set}$ 中。

**验证函子性。** 对 $h^A$：恒等 $h^A(1_B)(u)=1_B\circ u=u$，故 $h^A(1_B)=1_{\mathcal C(A,B)}$；复合 $B\xrightarrow{f}B'\xrightarrow{g}B''$ 时，
$$h^A(g\circ f)(u)=(g\circ f)\circ u=g\circ(f\circ u)=h^A(g)\bigl(h^A(f)(u)\bigr),$$
故 $h^A(g\circ f)=h^A(g)\circ h^A(f)$。对 $h_A$：恒等 $h_A(1_B^{\mathrm{op}})(u)=u\circ1_B=u$；复合 $B\xrightarrow{f}B'\xrightarrow{g}B''$ 时
$$h_A\bigl((g\circ f)^{\mathrm{op}}\bigr)(u)=u\circ(g\circ f)=(u\circ g)\circ f=h_A(f^{\mathrm{op}})\bigl(h_A(g^{\mathrm{op}})(u)\bigr),$$
即 $h_A((g\circ f)^{\mathrm{op}})=h_A(f^{\mathrm{op}})\circ h_A(g^{\mathrm{op}})$，这是 $\mathcal C^{\mathrm{op}}$ 中的协变复合律（从 $\mathcal C$ 看是逆变）。所以 $h^A$ 协变、$h_A$ 逆变。

**在 $\mathbf{Set}$ 中算一算。** 取 $\mathcal C=\mathbf{Set}$。对集合 $X$，
$$h^A(X)=\mathbf{Set}(A,X)=X^A\quad(A\text{ 到 }X\text{ 的全部函数}),$$
$$h_A(X)=\mathbf{Set}(X,A)=A^X\quad(X\text{ 到 }A\text{ 的全部函数}).$$
例如取 $A=\{0,1\}$、$f:X\to Y$，则 $h^A(f):X^{\{0,1\}}\to Y^{\{0,1\}}$ 把一对函数值 $(u(0),u(1))$ 送到 $(f(u(0)),f(u(1)))$。特别地，取 $A=1=\{\star\}$ 为单元素集，则 $h^1(X)=\mathbf{Set}(1,X)$ 与 $X$ 有显式双射 $u\mapsto u(\star)$，而且这个双射与函数 $f:X\to Y$ 相容（把 $u$ 送到 $u(\star)$ 再作用 $f$，与先把 $f$ 后复合再取值一致）；等 2.4–2.5 节学了自然变换与自然同构，就会认出它给出 $h^1$ 与恒等函子 $1_{\mathbf{Set}}$ 之间的自然同构。$\textcolor{green}{\text{Hom 函子在第3单元会成为米田引理的主角，这里先把它收进例子仓库。}}$

## 常值函子：把整座城压成一个点

2.1 节已定义：固定 $\mathcal D$ 中的对象 $C$，常值函子 $\Delta_C:\mathcal C\to\mathcal D$ 把每个对象送到 $C$，把每条态射送到 $1_C$。按定义 $\Delta_C(1_A)=1_C=1_{\Delta_C(A)}$，且对可复合的 $f,g$，$\Delta_C(g\circ f)=1_C=1_C\circ1_C=\Delta_C(g)\circ\Delta_C(f)$，所以它满足（F1）（F2），是函子。它的作用是“把 $\mathcal C$ 的整张图压成 $\mathcal D$ 中对象 $C$ 上的一堆恒等箭头”，因此交换图在它下面全都变成由 $1_C$ 组成的、按恒等律交换的图。

常值函子虽然简单，后面却很重要：第4单元研究锥与极限、第5单元研究伴随时都会再见到它。现在只要记住：$\Delta_C$ 的记号里，$C$ 是目标范畴 $\mathcal D$ 中的对象，源范畴 $\mathcal C$ 可以任意。

## 自由幺半群函子：从字母表造出全部列表

**例 2.3.4（自由幺半群函子 $L:\mathbf{Set}\to\mathbf{Mon}$；自由函子预告）**  
对集合 $X$，记 $X^*$ 为由 $X$ 中元素排成的全部有限列表（也可写成字串连接，与列表记法同一结构；本册统一用列表记号）：

- 长度 $0$ 的列表只有一个，叫空列表，记作 $[]$；
- 长度 $n\ge1$ 的列表形如 $[x_1,\dots,x_n]$，其中每个 $x_i\in X$；
- 乘法是**连接**（concatenation，即把两张列表首尾接起来）：
  $$[x_1,\dots,x_m]\cdot[y_1,\dots,y_n]=[x_1,\dots,x_m,y_1,\dots,y_n],$$
  空列表满足 $[]\cdot w=w=w\cdot[]$（对任意列表 $w\in X^*$）。

连接的结合律由列表拼接直接得到，所以 $L(X):=(X^*,\text{连接},[])$ 是一个幺半群。对函数 $f:X\to Y$，定义
$$L(f):X^*\to Y^*,\qquad L(f)([x_1,\dots,x_n])=[f(x_1),\dots,f(x_n)],\qquad L(f)([])=[].$$
$L(f)$ 保持连接：$L(f)(u\cdot v)=L(f)(u)\cdot L(f)(v)$，也保持空列表，所以它是幺半群同态。再验证 $L$ 是函子：

- 恒等：$L(1_X)([x_1,\dots,x_n])=[x_1,\dots,x_n]$，$L(1_X)([])=[]$，故 $L(1_X)=1_{L(X)}$；
- 复合：对 $g:Y\to Z$，
  $$L(g\circ f)([x_1,\dots,x_n])=[(g\circ f)(x_1),\dots,(g\circ f)(x_n)]=L(g)\bigl([f(x_1),\dots,f(x_n)]\bigr)=L(g)\bigl(L(f)([x_1,\dots,x_n])\bigr),$$
  空列表两边都是 $[]$，故 $L(g\circ f)=L(g)\circ L(f)$。

所以 $L:\mathbf{Set}\to\mathbf{Mon}$ 是函子，称为**自由幺半群函子**（free monoid functor）。它“自由”在：给定任意幺半群 $M$ 和任意函数 $f:X\to U(M)$，存在唯一幺半群同态 $\widetilde f:L(X)\to M$ 使 $\widetilde f([])=e_M$、$\widetilde f([x])=f(x)$（对每个字母 $x\in X$）。具体地，存在性由公式
$$\widetilde f([x_1,\dots,x_n])=f(x_1)\cdot f(x_2)\cdot\ldots\cdot f(x_n)\qquad(n\ge1)$$
给出（右边是 $M$ 中的乘法）；由 $M$ 的结合律与恒等律可直接验证它保持列表连接与空列表，因而是幺半群同态。唯一性：任意非空列表 $[x_1,\dots,x_n]$ 都等于 $[x_1]\cdot[x_2]\cdot\ldots\cdot[x_n]$，而任何满足以上条件的幺半群同态都必须把 $[x_i]$ 送到 $f(x_i)$，所以 $\widetilde f$ 被 $f$ 唯一决定。这正是第5单元 5.1–5.2 节要正式表述的“$L$ 左伴随于遗忘函子 $U$”的泛性质；自由群的构造也留到第5单元。这里只把它当作一个已经验证好的函子例子。

## 函子保持交换图，再确认一次

定理 2.1.5 对以上所有例子都适用：$\textcolor{green}{\text{只要箭头映射满足（F1）（F2），任何交换图送过去仍交换}}$。

- 对遗忘函子 $U$：群同态方块交换 $g\circ f=k\circ h$，送到底层集合就是函数方块 $U(g)\circ U(f)=U(k)\circ U(h)$ 交换。
- 对 $\mathcal P_+$：若函数方块 $g\circ f=k\circ h$ 交换，则直像方块 $\mathcal P_+(g)\circ\mathcal P_+(f)=\mathcal P_+(k)\circ\mathcal P_+(h)$ 交换。
- 对 Hom 函子 $h^A$：若 $\mathcal C$ 中 $h=g\circ f$，则 $h^A(h)=h^A(g\circ f)=h^A(g)\circ h^A(f)$，所以“把每条箭头后接上去”的图仍交换；$h_A$ 则把复合次序反过来，但对应 $\mathcal C^{\mathrm{op}}$ 中的交换图仍交换。
- 对常值函子：任何交换图都压成 $1_C$ 组成的图，当然交换。

## 大小账

本节所有例子都在 $\mathbf{Set},\mathbf{Grp},\mathbf{Mon},\mathbf{Pos}$ 这些局部小的大范畴中进行，验证只用对象与 Hom 集，没有把“所有函子”或“所有自然变换”收集成集合；唯一的局部小要求出现在 Hom 函子取值于 $\mathbf{Set}$ 时。到 2.6 节构造函子范畴 $[\mathcal C,\mathcal D]$ 时，才会需要 $\mathcal C$ 小（或固定宇宙）来保证 $\mathrm{Nat}(F,G)$ 是集合；本节没有用 AC，也没有假设宇宙存在。

## 动手试试

1. 验证 $U:\mathbf{Mon}\to\mathbf{Set}$ 与 $U:\mathbf{Pos}\to\mathbf{Set}$ 是函子：写出它们在对象和态射上的作用，并逐条检查（F1）（F2）。

2. 设 $f:X\to Y$ 是函数，$S,T\subseteq X$，$U,V\subseteq Y$。证明：
   $$f(S\cup T)=f(S)\cup f(T),\qquad f^{-1}(U\cap V)=f^{-1}(U)\cap f^{-1}(V),\qquad f^{-1}(Y\setminus U)=X\setminus f^{-1}(U).$$
   再各举一个具体例子说明 $f(S\cap T)=f(S)\cap f(T)$ 与 $f(X\setminus S)=Y\setminus f(S)$ 一般不成立。

3. 取自由幺半群函子 $L:\mathbf{Set}\to\mathbf{Mon}$，$X=\{a,b\}$，$Y=\{0,1\}$，$f(a)=0$、$f(b)=1$。计算 $L(f)([a,b,b,a])$ 与 $L(f)([])$。再验证 $L(f)$ 保持列表连接与空列表，并证明 $L$ 是函子。

4. 证明遗忘函子 $U:\mathbf{Grp}\to\mathbf{Set}$ 反映同构：若群同态 $\varphi:G\to H$ 的底层函数是双射，则 $\varphi$ 是 $\mathbf{Grp}$ 中的同构。（本节开头已用 $U:\mathbf{Pos}\to\mathbf{Set}$ 说明并非每个遗忘函子都反映同构，请对比。）

5. 设 $\mathcal C$ 局部小，$A\in\mathcal C$。证明 Hom 函子 $h^A:\mathcal C\to\mathbf{Set}$ 与 $h_A:\mathcal C^{\mathrm{op}}\to\mathbf{Set}$ 都保同构：若 $f:B\to B'$ 是 $\mathcal C$ 中的同构，则 $h^A(f)$ 与 $h_A(f^{\mathrm{op}})$ 都是双射。再在 $\mathcal C=\mathbf{Set}$ 中取 $A=\{0,1\}$、$f:X\to Y$ 为 $X=\{0\}$、$Y=\{0,1\}$、$f(0)=0$，写出 $h^A(f)$ 把哪个函数送到哪个函数。

> [!SUCCESS]- 答案与提示
> 1. $U_{\mathbf{Mon}}$：对象 $(M,\cdot,e_M)\mapsto M$；态射（保持乘法与恒等元的同态）$\varphi\mapsto$ 同一个函数。恒等：$U(1_M)=1_M$；复合：$U(\psi\circ\varphi)=\psi\circ\varphi=U(\psi)\circ U(\varphi)$。$U_{\mathbf{Pos}}$：对象 $(P,\le_P)\mapsto P$；态射（保序映射）$f\mapsto$ 同一个函数。恒等映射保序，所以 $U(1_P)=1_P$；保序映射的复合保序且作为函数就是复合，所以 $U(g\circ f)=U(g)\circ U(f)$。两者都是函子。
> 2. 并：$y\in f(S\cup T)\iff \exists x\in S\cup T,\ f(x)=y\iff (\exists x\in S,\ f(x)=y)\text{ 或 }(\exists x\in T,\ f(x)=y)\iff y\in f(S)\cup f(T)$。交集：$x\in f^{-1}(U\cap V)\iff f(x)\in U\cap V\iff f(x)\in U\land f(x)\in V\iff x\in f^{-1}(U)\cap f^{-1}(V)$。补集：$x\in f^{-1}(Y\setminus U)\iff f(x)\in Y\setminus U\iff f(x)\notin U\iff x\notin f^{-1}(U)\iff x\in X\setminus f^{-1}(U)$。反例：$X=\{0,1\}$，$Y=\{*\}$，$f$ 为唯一常值函数，$S=\{0\}$，$T=\{1\}$。则 $f(S\cap T)=f(\varnothing)=\varnothing$，而 $f(S)\cap f(T)=\{*\}\cap\{*\}=\{*\}$；又 $f(X\setminus S)=f(\{1\})=\{*\}$，而 $Y\setminus f(S)=\{*\}\setminus\{*\}=\varnothing$。
> 3. $L(f)([a,b,b,a])=[f(a),f(b),f(b),f(a)]=[0,1,1,0]$；$L(f)([])=[]$。连接：对任意两个非空列表 $u=[y_1,\dots,y_n]$ 与 $v=[x_1,\dots,x_m]$（字母在 $X$ 中），$L(f)(u\cdot v)=L(f)([y_1,\dots,y_n,x_1,\dots,x_m])=[f(y_1),\dots,f(y_n),f(x_1),\dots,f(x_m)]=L(f)(u)\cdot L(f)(v)$；若 $u$ 或 $v$ 是空列表 $[]$，两边都等于另一个列表的像，也成立。所以 $L(f)$ 是幺半群同态。$L$ 的函子性见正文：$L(1_X)=1_{X^*}$，$L(g\circ f)=L(g)\circ L(f)$（逐项计算）。
> 4. 设 $\varphi:G\to H$ 是群同态且底层函数是双射，记其逆函数为 $\psi:H\to G$。需要证明 $\psi$ 是群同态。对任意 $h_1,h_2\in H$，写 $h_1=\varphi(g_1)$、$h_2=\varphi(g_2)$；则
>    $$\psi(h_1h_2)=\psi\bigl(\varphi(g_1)\varphi(g_2)\bigr)=\psi\bigl(\varphi(g_1g_2)\bigr)=g_1g_2=\psi(h_1)\psi(h_2),$$
>    所以 $\psi$ 保乘法；又 $\varphi(e_G)=e_H$，故 $\psi(e_H)=e_G$。逆元也自动保持，因此 $\psi$ 是群同态，且是 $\varphi$ 的逆，所以 $\varphi$ 是同构。
> 5. 由 2.1.4（协变）与 2.2.3（逆变）：同构 $f$ 的像是同构；$\mathbf{Set}$ 中的同构就是双射。具体地，$h^A(f)$ 的逆是 $h^A(f^{-1})$，$h_A(f^{\mathrm{op}})$ 的逆是 $h_A((f^{-1})^{\mathrm{op}})$。在 $\mathbf{Set}$ 例中，$h^A(X)=\mathbf{Set}(\{0,1\},\{0\})$ 只有一个元素：常值 $0$ 的函数 $u$；$h^A(f)(u)=f\circ u:\{0,1\}\to\{0,1\}$ 是把 $0,1$ 都送到 $0$ 的常值函数。所以 $h^A(f)$ 把唯一的 $u$ 送到 $\{0,1\}\to\{0,1\}$ 的常值 $0$ 函数。（这里 $f$ 不是同构，所以 $h^A(f)$ 当然不必是双射：$h^A(Y)$ 有 $4$ 个元素而 $h^A(X)$ 只有 $1$ 个元素。）
