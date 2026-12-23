# 3.7 练习：把 $\mathrm{Nat}$ 算成集合里的元素

小朋友，这一节是练习场。前面几节我们学了米田引理、逆变版、可表函子和米田嵌入。千言万语，落到计算上就是一句话：

$$\textcolor{green}{\text{把自然变换的集合 }\mathrm{Nat}(\cdots)\text{ 翻译成某个集合或 Hom 集，然后数元素、写公式。}}$$

先把本单元的“米田计算器”摆在手边。以下公式中，$\mathcal C$ 是局部小范畴；大范畴逐点理解；小范畴或固定宇宙时是集合间双射。所有对应都是显式的，不用选择公理。

| 要算的 | 同构于 | 元素/箭头对应 |
| --- | --- | --- |
| $\mathrm{Nat}(h^A,F)$，$F:\mathcal C\to\mathbf{Set}$ | $F(A)$ | $\alpha\leftrightarrow\alpha_A(1_A)$；逆 $x\leftrightarrow\bigl(h\mapsto F(h)(x)\bigr)$ |
| $\mathrm{Nat}(h_A,F)$，$F:\mathcal C^{\mathrm{op}}\to\mathbf{Set}$ | $F(A)$ | $\alpha\leftrightarrow\alpha_A(1_A)$；逆 $x\leftrightarrow\bigl(g\mapsto F(g^{\mathrm{op}})(x)\bigr)$ |
| $\mathrm{Nat}(h^A,h^B)$ | $\mathcal C(B,A)$ | $f:B\to A$ 对应 $\alpha^f_X(h)=h\circ f$（$h:A\to X$） |
| $\mathrm{Nat}(h_A,h_B)$ | $\mathcal C(A,B)$ | $f:A\to B$ 对应 $\beta^f_X(g)=f\circ g$（$g:X\to A$） |
| $\mathrm{Nat}(h^A,\Delta_S)$ | $S$ | $s\in S$ 对应每个分量都取值 $s$ |
| $\mathrm{Nat}(h_A,\Delta_S)$ | $S$ | $s\in S$ 对应每个分量都取值 $s$ |

> [!CAUTION]
> 两条最容易犯的方向错误：$\textcolor{red}{\mathrm{Nat}(h^A,h^B)\cong\mathcal C(B,A)}$，而 $\textcolor{red}{\mathrm{Nat}(h_A,h_B)\cong\mathcal C(A,B)}$。另外，$\Delta_S$ 出现在 $\mathrm{Nat}(h,\Delta_S)$ 里时，要看清它是定义在 $\mathcal C$ 上还是 $\mathcal C^{\mathrm{op}}$ 上的常值函子，但这两种情形答案都是 $S$，因为常值函子的值不随方向改变。

## 答题提示

遇到“算 $\mathrm{Nat}$”的题目，按下面三步走：

1. **看源头。** 定义域是不是 $h^A$ 或 $h_A$？如果是，直接用米田计算器，把自然变换换成一个元素或一条箭头，不要硬写分量。
2. **看方向。** 源头是上标 $h^A$ 还是下标 $h_A$？上标配协变目标 $h^B$ 得 $\mathcal C(B,A)$；下标配 $h_B$ 得 $\mathcal C(A,B)$；常值函子在两种情形下答案都是 $S$。
3. **小范畴直接数元素。** 偏序范畴的 Hom 集非空即单元集；单对象范畴的 Hom 集就是幺半群本身。先由米田算出是哪个集合，再数它或写公式。

大范畴（$\mathbf{Set}$、$\mathbf{Grp}$、$\mathbf{Mon}$）按逐点双射理解；题目中没有用到选择公理。

## 动手试试

1. 设 $\mathcal C$ 局部小，$A\in\mathcal C$，$S$ 是集合。分别对协变函子 $h^A,\Delta_S:\mathcal C\to\mathbf{Set}$ 与逆变函子 $h_A,\Delta_S:\mathcal C^{\mathrm{op}}\to\mathbf{Set}$，求 $\mathrm{Nat}(h^A,\Delta_S)$ 与 $\mathrm{Nat}(h_A,\Delta_S)$。写出与 $s\in S$ 对应的自然变换在各 $X$ 上的分量公式；并求 $S=\varnothing,\{0\},\{0,1\}$ 时各有几个元素。
2. 把偏序集 $P=\{a,b,c\}$（$a\le c$，$b\le c$，除此之外只有恒等关系）看成小范畴：对象为 $a,b,c$，从 $x$ 到 $y$ 在 $x\le y$ 时恰有一条箭头，否则没有。求
   $$\mathrm{Nat}(h^c,h^a),\quad \mathrm{Nat}(h^a,h^c),\quad \mathrm{Nat}(h_c,h_a),\quad \mathrm{Nat}(h_a,h_c)$$
   各有多少个元素；对每个非空的，描述其中唯一的自然变换。
3. 把幺半群 $(\mathbb N,+)$ 看成单对象范畴 $B\mathbb N$：唯一对象 $\star$，$\mathcal C(\star,\star)=\mathbb N$，复合为加法 $n\circ m=n+m$，恒等箭头为 $0$。求 $\mathrm{Nat}(h^\star,h^\star)$ 与 $\mathrm{Nat}(h_\star,h_\star)$ 的基数；对 $m\in\mathbb N$，写出对应的自然变换的分量公式，并验证自然性。
4. 用米田引理证明唯一性：
   (a) 设 $\alpha,\beta:h^A\Rightarrow F$ 是自然变换。证明 $\alpha=\beta$ 当且仅当 $\alpha_A(1_A)=\beta_A(1_A)$。
   (b) 设 $(A,x)$ 与 $(B,y)$ 是同一协变函子 $F:\mathcal C\to\mathbf{Set}$ 的泛元素。证明存在唯一同构 $u:A\to B$ 使 $F(u)(x)=y$；并解释为什么不能由此断言 $A=B$。
5. 在 $\mathbf{Set}$ 中取 $A=\{1,2\}$，$B=\{x,y,z\}$。计算
   $$|\mathrm{Nat}(h^A,h^B)|\qquad\text{与}\qquad|\mathrm{Nat}(h_A,h_B)|.$$
   再取 $f:B\to A$ 满足 $f(x)=f(y)=1$、$f(z)=2$，以及 $g:A\to B$ 满足 $g(1)=x$、$g(2)=y$。分别写出对应于 $f$ 的自然变换 $\alpha:h^A\Rightarrow h^B$ 与对应于 $g$ 的自然变换 $\beta:h_A\Rightarrow h_B$ 的分量公式。
6. 判断下列函子是否可表。可表的写出表示对象与自然同构的分量公式；不可表的给出完整证明：
   (a) $\Delta_1:\mathbf{Set}\to\mathbf{Set}$（常值单元集）；
   (b) $\Delta_2:\mathbf{Set}\to\mathbf{Set}$（常值二元集）；
   (c) $\Delta_\varnothing:\mathbf{Set}\to\mathbf{Set}$（常值空集）；
   (d) 恒等函子 $1_{\mathbf{Set}}:\mathbf{Set}\to\mathbf{Set}$；
   (e) 逆变幂集 $\mathcal P:\mathbf{Set}^{\mathrm{op}}\to\mathbf{Set}$。
7. 用可表性计算：
   (a) 对群 $G$，$\mathrm{Hom}_{\mathbf{Grp}}(\mathbb Z,G)$ 与什么集合双射？若 $G$ 是有限群且 $|G|=n$，它有多少个元素？
   (b) 对幺半群 $G$，$\mathrm{Hom}_{\mathbf{Mon}}(\mathbb N,G)$ 与什么集合双射？若 $|G|=n$ 呢？
   (c) 写出所有群同态 $\mathbb Z\to\mathbb Z$ 的公式，并求 $\mathrm{Hom}_{\mathbf{Grp}}(\mathbb Z,\mathbb Z)$ 的基数。
8. 证明：协变常值函子 $\Delta_S:\mathbf{Set}\to\mathbf{Set}$ 可表当且仅当 $\lvert S\rvert=1$。证明中是否用到选择公理？是否用到排中律？

> [!SUCCESS]- 答案与提示
> 1. 由协变米田引理，$\mathrm{Nat}(h^A,\Delta_S)\cong\Delta_S(A)=S$；由逆变米田引理，$\mathrm{Nat}(h_A,\Delta_S)\cong\Delta_S(A)=S$。对 $s\in S$，协变情形的自然变换 $\alpha^s$ 满足 $\alpha^s_X(h)=s$（$h:A\to X$）；逆变情形 $\beta^s_X(g)=s$（$g:X\to A$）。若相应的 Hom 集为空，该分量就是空函数。当 $S=\varnothing,\{0\},\{0,1\}$ 时元素个数分别是 $0,1,2$。注意 $S=\varnothing$ 时在 $X=A$ 处，$\mathcal C(A,A)$ 含 $1_A$，不可能有函数映入空集，所以确实没有自然变换。
> 2. 由计算器，$\mathrm{Nat}(h^A,h^B)\cong\mathcal C(B,A)$，$\mathrm{Nat}(h_A,h_B)\cong\mathcal C(A,B)$。在偏序范畴中，$\mathcal C(a,c)$ 有 $1$ 个元素（箭头 $a\to c$），$\mathcal C(c,a)=\varnothing$。所以 $\mathrm{Nat}(h^c,h^a)\cong\mathcal C(a,c)$ 有 $1$ 个元素；$\mathrm{Nat}(h^a,h^c)\cong\mathcal C(c,a)$ 有 $0$ 个元素；$\mathrm{Nat}(h_c,h_a)\cong\mathcal C(c,a)$ 有 $0$ 个元素；$\mathrm{Nat}(h_a,h_c)\cong\mathcal C(a,c)$ 有 $1$ 个元素。非空的是：$\gamma:h^c\Rightarrow h^a$，对应 $f=(a\to c)$，分量 $\gamma_X(h)=h\circ f$：在 $X=c$ 时把 $1_c$ 送到 $f$，在 $X=a,b$ 时定义域为空，是空函数；$\beta:h_a\Rightarrow h_c$，分量 $\beta_X(g)=f\circ g$：在 $X=a$ 时把 $1_a$ 送到 $f$，在 $X=b,c$ 时定义域为空。注意 $\gamma$ 存在并不表示存在箭头 $c\to a$；它是两个 Hom 函子之间的自然变换。
> 3. 由计算器，$\mathrm{Nat}(h^\star,h^\star)\cong\mathcal C(\star,\star)=\mathbb N$，$\mathrm{Nat}(h_\star,h_\star)\cong\mathcal C(\star,\star)=\mathbb N$，二者基数都是可数无穷 $\aleph_0$。协变情形：$m\in\mathbb N$ 对应 $\alpha_m(n)=n+m$，因为 $\Phi(\alpha_m)$ 是 $\alpha_m$ 在唯一对象 $\star$ 处的分量作用到 $0$ 上，即 $\alpha_m(0)=m$；自然性验证：对 $u\in\mathbb N$，$h^\star(u)(\alpha_m(n))=u+(n+m)=(u+n)+m=\alpha_m(h^\star(u)(n))$。逆变情形：$m$ 对应 $\beta_m(n)=m+n$；自然性：$h_\star(u^{\mathrm{op}})(\beta_m(n))=(m+n)+u=m+(n+u)=\beta_m(h_\star(u^{\mathrm{op}})(n))$。由于加法交换，两个公式数值上一样；若换成非交换幺半群，协变情形自然变换 $\alpha_m$ 的分量是 $n\mapsto n\cdot m$（右乘 $m$），逆变情形 $\beta_m$ 的分量是 $n\mapsto m\cdot n$（左乘 $m$）。注意：这里说的是自然变换的分量，不是例 3.1.7 中函子作用 $h^\star(m)$ 的左右方向：$h^\star(m)$ 本身是左乘 $m$，与 $\alpha_m$ 的右乘相反，不要混淆。
> 4. (a) 若 $\alpha=\beta$，则两边在 $A$ 处的分量相同，作用到 $1_A$ 也得同一元素，即 $\alpha_A(1_A)=\beta_A(1_A)$。反过来设二者在 $1_A$ 处相等。对任意 $X$ 与 $h:A\to X$，由 3.2 节公式 $\alpha_X(h)=F(h)(\alpha_A(1_A))=F(h)(\beta_A(1_A))=\beta_X(h)$，所以所有分量相等。
>    (b) 由定理 3.4.4，$\alpha=\Psi_A(x):h^A\Rightarrow F$ 与 $\beta=\Psi_B(y):h^B\Rightarrow F$ 都是自然同构；令 $\gamma=\alpha^{-1}\circ\beta:h^B\Rightarrow h^A$，由例 3.2.3 存在唯一 $u:A\to B$ 使 $\gamma=h^u$（$h^u_X(h)=h\circ u$）。在 $B$ 处作用于 $1_B$：$\beta_B(1_B)=\alpha_B(u)$，即 $y=F(u)(x)$。唯一性：若 $F(u')(x)=y$，则 $\beta_X(h)=F(h)(y)=F(h\circ u')(x)=\alpha_X(h\circ u')$，故 $h^{u'}=\gamma=h^u$，由 $u\mapsto h^u$ 单射得 $u'=u$。同构性：交换 $A,B$ 得唯一 $v:B\to A$ 使 $F(v)(y)=x$，于是 $F(v\circ u)(x)=x=F(1_A)(x)$，由 $(A,x)$ 的泛性质得 $v\circ u=1_A$；同理 $u\circ v=1_B$。不能断言 $A=B$：定理只给唯一相容同构。例如 $\mathbf{Set}$ 中取 $a\ne\star$，恒等函子由 $1=\{\star\}$ 与 $\{a\}$ 表示，二者不同但唯一相容同构把 $\star$ 送到 $a$。
> 5. 由计算器，$|\mathrm{Nat}(h^A,h^B)|=|\mathcal C(B,A)|=|\mathrm{Hom}_{\mathbf{Set}}(B,A)|=2^3=8$；$|\mathrm{Nat}(h_A,h_B)|=|\mathcal C(A,B)|=|\mathrm{Hom}_{\mathbf{Set}}(A,B)|=3^2=9$。对应 $f:B\to A$ 的自然变换 $\alpha:h^A\Rightarrow h^B$ 的分量为 $\alpha_X(h)=h\circ f$（$h:A\to X$）；对应 $g:A\to B$ 的自然变换 $\beta:h_A\Rightarrow h_B$ 的分量为 $\beta_X(k)=g\circ k$（$k:X\to A$）。
> 6. (a) 可表，由 $\varnothing$ 表示：$\theta_X:\mathrm{Hom}(\varnothing,X)\to1$ 是单元集之间的唯一函数，自然性自动成立（对任意 $u:X\to Y$，两边都把空函数送到 $\star$）。
>    (b) 不可表：若由 $A$ 表示，则在 $X=\varnothing$ 处有双射 $\mathrm{Hom}(A,\varnothing)\to2$；但 $\mathrm{Hom}(A,\varnothing)$ 在 $A=\varnothing$ 时有 $1$ 个元素、在 $A\ne\varnothing$ 时有 $0$ 个元素，绝不等于 $2$，矛盾（这里对 $A=\varnothing$ 与否的分类使用外部经典 ZFC 的排中律，不用 AC）。
>    (c) 不可表：若由 $A$ 表示，在 $X=A$ 处有双射 $\mathrm{Hom}(A,A)\to\varnothing$，但 $1_A\in\mathrm{Hom}(A,A)$，矛盾。
>    (d) 可表，由任意单元集如 $1=\{\star\}$ 表示：$\theta_X:\mathrm{Hom}(1,X)\to X$，$\theta_X(h)=h(\star)$，逆为 $x\mapsto(\star\mapsto x)$；自然性：$u(h(\star))=(u\circ h)(\star)$。
>    (e) 可表，由 $2=\{0,1\}$ 表示：$\theta_X:\mathrm{Hom}(X,2)\to\mathcal P(X)$，$\theta_X(h)=h^{-1}(\{1\})$，逆为 $S\mapsto\chi_S$；自然性：$(h\circ f)^{-1}(\{1\})=f^{-1}(h^{-1}(\{1\}))$，见 3.6 节。
> 7. (a) $\theta_G:\mathrm{Hom}_{\mathbf{Grp}}(\mathbb Z,G)\to G$，$f\mapsto f(1)$ 是双射，逆为 $g\mapsto(n\mapsto g^n)$；所以若 $\lvert G\rvert=n$，则 $\lvert\mathrm{Hom}_{\mathbf{Grp}}(\mathbb Z,G)\rvert=n$。(b) 同样 $\mathrm{Hom}_{\mathbf{Mon}}(\mathbb N,G)\cong G$，$f\mapsto f(1)$，逆为 $g\mapsto(n\mapsto g^n)$（$g^0=e$）；若 $\lvert G\rvert=n$，元素个数也是 $n$。(c) 对每个 $k\in\mathbb Z$，$f_k(n)=kn$ 是群同态，且 $f_k(1)=k$；由定理 3.6.1 所有群同态都这样得到。不同的 $k$ 给出不同的 $f_k$，所以 $\mathrm{Hom}_{\mathbf{Grp}}(\mathbb Z,\mathbb Z)\cong\mathbb Z$，基数是可数无穷 $\aleph_0$。
> 8. 若 $S=\{s\}$，则 $\mathrm{Hom}(\varnothing,X)$ 与 $S$ 都是单元集，令 $\theta_X$ 把唯一的空函数送到 $s$；每个 $\theta_X$ 是双射，自然性自动成立，所以 $\Delta_S$ 由 $\varnothing$ 表示。反过来，设 $\alpha:h^A\Rightarrow\Delta_S$ 是自然同构。则 $\alpha_A:\mathrm{Hom}(A,A)\to S$ 是双射，故 $S$ 非空；令 $s=\alpha_A(1_A)$。对任意 $X$ 与 $h:A\to X$，自然性给出 $\alpha_X(h)=\alpha_X(h\circ1_A)=\alpha_X(h^A(h)(1_A))=\Delta_S(h)(\alpha_A(1_A))=1_S(s)=s$。于是每个 $\alpha_X$ 的值都是 $s$；由于 $\alpha_X$ 满射，$S$ 中每个元素都等于 $s$，所以 $S=\{s\}$。证明没有用选择公理，也没有对 $S$ 的元素做排中律分类；只用到了自然性、满射性与单元集的性质。（若改用特征函数来写别的证明，才会用到外部排中律。）
