# 4.8 练习：在 Set、Pos、Grp 里算极限

小朋友，这一页是综合练兵。做每道题时按四步走：**写清对象与箭头；验交换；验“存在唯一中介箭头”；记账（空集、空偏序集、平凡群、有没有用 AC）**。不要只报一个答案，要把泛性质写出来。

本页共 8 题，覆盖 $\mathbf{Set}$、$\mathbf{Pos}$、$\mathbf{Grp}$ 中的积与余积、等化子与余等化子、拉回与推出、泛性质判断、空指标边界与反例。答案依然紧跟在折叠块里，做完再看。

## 动手试试

1. 在 $\mathbf{Set}$ 中取指标集 $J=\{1,2,3\}$，$X_1=\{0,1\}$，$X_2=\varnothing$，$X_3=\{0,1,2\}$。写出积 $\prod_{j\in J}X_j$ 与余积 $\coprod_{j\in J}X_j$ 连同全部投影 $\pi_j$ 与入射 $\iota_j$；并说明当某个因子为空时，积的泛性质为什么仍然成立。

2. 在 $\mathbf{Set}$ 中取 $A=\{0,1,2\}$、$B=\{0,1,2,3\}$，定义 $f:A\to B$ 为 $f(0)=0,f(1)=1,f(2)=2$，$g:A\to B$ 为 $g(0)=0,g(1)=1,g(2)=3$。求 $f,g$ 的等化子与余等化子（写出对象、箭头与商集）。

3. 在 $\mathbf{Pos}$ 中：
   - (a) 对 $P=\{0<1\}$ 与 $Q=\{a<b\}$（二元链），写出 $P\times Q$ 与 $P\sqcup Q$ 的全部元素与序关系；
   - (b) 对 $P=\{0<1\}$ 与 $Q=\{a,b\}$（$a,b$ 不可比的二元反链），写出 $P\times Q$ 与 $P\sqcup Q$ 的全部元素与序关系；
   - (c) 空指标集 $J=\varnothing$ 时，$\mathbf{Pos}$ 中的空积与空余积分别是什么？

4. 设 $P$ 是偏序集，$\mathcal C_P$ 是其薄范畴。
   - (a) 证明：$x,y\in P$ 的积若存在，就是 $x,y$ 的最大下界；余积若存在，就是最小上界。
   - (b) 在 $P=\{a<b,\ a<c\}$（$b,c$ 不可比）中求 $b$ 与 $c$ 的积，并判断 $b$ 与 $c$ 的余积是否存在。
   - (c) 在 $P=\{0<1<2\}$ 中求 $1\wedge2$、$0\vee1$、$0\wedge2$、$1\vee2$。

5. 在 $\mathbf{Grp}$ 中，把 $\mathbb Z/6\mathbb Z=\{0,1,2,3,4,5\}$ 看作加法群。令 $\varphi,\psi:\mathbb Z\to\mathbb Z/6\mathbb Z$ 为
   $$\varphi(n)=n\bmod6,\qquad \psi(n)=2n\bmod6.$$
   求 $\varphi,\psi$ 的等化子子群与余等化子商群，并写出包含映射与商映射。

6. 在 $\mathbf{Set}$ 中：
   - (a) 取 $A=B=\{0,1,2\}$、$C=\{0,1\}$，$f(0)=0,f(1)=1,f(2)=1$，$g(0)=0,g(1)=0,g(2)=1$。求拉回 $A\times_C B=\{(a,b):f(a)=g(b)\}$ 的全部元素与两个投影。
   - (b) 取 $C=\{0,1\}$、$A=\{0,1,2\}$、$B=\{0,1,3\}$，$f:C\to A$、$g:C\to B$ 都满足 $f(0)=0,f(1)=1$ 与 $g(0)=0,g(1)=1$。求推出 $A\sqcup_C B$ 的全部等价类与入射 $i:A\to Q$、$j:B\to Q$。

7. 判断下列说法的对错，并说明理由或给出反例：
   - (a) 在 $\mathbf{Set}$ 中，$A=B=\{0,1\}$，$P=A\times B=\{(0,0),(0,1),(1,0),(1,1)\}$，配上两个常值映射 $p_1,p_2:P\to A$（$p_1(x)=p_2(x)=0$），是 $A,B$ 的积；
   - (b) 在 $\mathbf{Grp}$ 中，空指标集的积与空余积都同构于平凡群，且二者之间的同构唯一；
   - (c) 在 $\mathbf{Pos}$ 中（按本册约定含空偏序集），空指标集的空余积是空偏序集；若把对象限制为只含非空偏序集，空余积仍然存在。

8. 判断下列说法的对错并说明理由：
   - (a) 若一个范畴有所有小积与所有小等化子，则它完备；
   - (b) 若 $(L,\lambda)$ 与 $(L',\lambda')$ 是同一图的两个极限锥，则从 $(L,\lambda)$ 到 $(L',\lambda')$ 恰有一支与腿相容的态射，且它是同构；反向同理；
   - (c) 若函子 $F:\mathcal C\to\mathcal D$ 保极限、函子 $G:\mathcal D\to\mathcal E$ 反映极限，则 $G\circ F$ 反映极限；
   - (d) 在 $\mathbf{Set}$ 中，$h^\varnothing=\mathrm{Hom}_{\mathbf{Set}}(\varnothing,-)$ 保余极限；
   - (e) 遗忘函子 $U:\mathbf{Grp}\to\mathbf{Set}$ 保极限但不保余极限。

> [!SUCCESS]- 答案与提示
> 1. **积**：$P=\prod_{j\in\{1,2,3\}}X_j=\{(x_1,x_2,x_3):x_1\in\{0,1\},x_2\in\varnothing,x_3\in\{0,1,2\}\}=\varnothing$，因为第二坐标要求 $x_2\in\varnothing$，没有这样的三元组。
>    三个投影 $\pi_j:\varnothing\to X_j$ 都是空函数（$\pi_1:\varnothing\to\{0,1\}$、$\pi_2:\varnothing\to\varnothing$、$\pi_3:\varnothing\to\{0,1,2\}$）。
>    泛性质：给定集合 $C$ 与函数 $f_j:C\to X_j$，其中 $f_2:C\to\varnothing$ 的存在迫使 $C=\varnothing$（非空集合到空集没有函数）；此时 $f_1,f_2,f_3$ 全是空函数，而从 $\varnothing$ 到 $P=\varnothing$ 只有空函数 $h$，它满足 $\pi_j\circ h=f_j$ 对所有 $j$ 成立，且唯一。所以积的泛性质成立。
>    **余积**：$Q=\coprod_{j\in\{1,2,3\}}X_j=\{(1,0),(1,1)\}\cup\varnothing\cup\{(3,0),(3,1),(3,2)\}$，共 $2+0+3=5$ 个元素。入射为
>    $$\iota_1(0)=(1,0),\ \iota_1(1)=(1,1);\qquad \iota_2:\varnothing\to Q\text{ 为空函数};\qquad \iota_3(0)=(3,0),\ \iota_3(1)=(3,1),\ \iota_3(2)=(3,2).$$
>    泛性质：给定 $g_j:X_j\to C$，定义 $h:Q\to C$ 为 $h(1,x)=g_1(x)$、$h(3,x)=g_3(x)$（第二分量没有元素），则 $h\circ\iota_j=g_j$；唯一性因为 $Q$ 的每个元素都形如 $\iota_j(x)$，$h$ 在这些元素上的值被 $g_j$ 强迫决定。
>
> 2. **等化子**：$E=\{a\in A:f(a)=g(a)\}$。$f(0)=0=g(0)$、$f(1)=1=g(1)$，所以 $0,1\in E$；$f(2)=2\ne3=g(2)$，所以 $2\notin E$。因此 $E=\{0,1\}$，$e:E\hookrightarrow A$ 为包含映射。
>    泛性质：任何 $k:X\to A$ 满足 $f\circ k=g\circ k$ 时，每个 $k(x)\in E$，于是 $h(x)=k(x)$ 给出唯一分解 $e\circ h=k$。
>    **余等化子**：生成配对为 $(f(0),g(0))=(0,0)$、$(f(1),g(1))=(1,1)$、$(f(2),g(2))=(2,3)$。前两对是自反配对，任何等价关系都包含它们；非平凡要求只有 $2\sim3$。包含这些配对的最小等价关系 $\sim$ 的等价类是 $\{0\}$、$\{1\}$、$\{2,3\}$。所以
>    $$Q=B/{\sim}=\bigl\{\{0\},\{1\},\{2,3\}\bigr\}$$
>    有 3 个元素；$q:B\to Q$ 把 $0\mapsto\{0\}$、$1\mapsto\{1\}$、$2\mapsto\{2,3\}$、$3\mapsto\{2,3\}$。验证 $q\circ f=q\circ g$：在 $0,1,2$ 上都成立。
>    泛性质：若 $k:B\to X$ 满足 $k\circ f=k\circ g$，则 $k(2)=k(3)$，所以 $k$ 在等价类上取值恒定，$h(\{0\})=k(0)$、$h(\{1\})=k(1)$、$h(\{2,3\})=k(2)$ 给出唯一 $h:Q\to X$ 使 $h\circ q=k$。
>
> 3. (a) $P\times Q=\{(0,a),(0,b),(1,a),(1,b)\}$，序为逐坐标比较：
>    $$(0,a)<(0,b)<(1,b),\qquad (0,a)<(1,a)<(1,b),$$
>    而 $(0,b)$ 与 $(1,a)$ 不可比（第一坐标 $0<1$，第二坐标 $b\not\le a$）；$(0,a)$ 最小、$(1,b)$ 最大，是四元菱形偏序集。
>    $P\sqcup Q$ 有四个元素 $(1,0),(1,1),(2,a),(2,b)$，只有同分量的比较：$(1,0)<(1,1)$、$(2,a)<(2,b)$，不同分量之间没有比较；它是两条互不相连的二元链。
>    (b) $P\times Q=\{(0,a),(1,a),(0,b),(1,b)\}$，序为逐坐标比较；因为 $a,b$ 不可比，两个 $a$-坐标元素与 $b$-坐标元素之间没有比较（例如 $(1,a)$ 与 $(0,b)$：第一坐标 $1\not\le0$，第二坐标 $a\not\le b$），只有 $(0,a)<(1,a)$ 与 $(0,b)<(1,b)$；所以它是两条互不相连的二元链。
>    $P\sqcup Q$ 的元素为 $(1,0),(1,1),(2,a),(2,b)$，关系只有 $(1,0)<(1,1)$（$a,b$ 之间没有关系，不同分量之间也没有关系）；所以它是一条二元链加上两个孤立点（$a$ 与 $b$ 各自成一个分量）。
>    (c) 空积是单点偏序集 $\{\star\}$（$\mathbf{Pos}$ 的终止对象，4.2 节）；空余积是空偏序集 $\varnothing$（$\mathbf{Pos}$ 的初始对象，4.2 节的约定）。
>
> 4. (a) 在薄范畴 $\mathcal C_P$ 中，$x\to y$ 有箭头当且仅当 $x\le y$，且箭头至多一支、存在时唯一。离散两点图（对象 $x,y$，只有恒等态射）的锥是顶点 $z$ 配 $z\to x$、$z\to y$ 两支箭头，也就是 $z\le x$ 且 $z\le y$。
>    若 $m$ 是这个图的积，则对每个这样的 $z$ 存在唯一中介箭头 $z\to m$，即 $z\le m$；所以 $m$ 是所有下界中最大的，即最大下界 $x\wedge y$。反过来，若 $m$ 是最大下界，则每个下界 $z$ 到 $m$ 的箭头存在且唯一，泛性质成立。
>    把箭头掉头（或直接对偶论证：余锥是 $x\le z$ 且 $y\le z$），余积就是最小上界 $x\vee y$。
>    (b) $b,c$ 的下界：$z\le b$ 且 $z\le c$。$P=\{a,b,c\}$ 中满足的有 $a$（$a<b,a<c$）；$b,c$ 不可比，所以 $b\not\le c$、$c\not\le b$，$b,c$ 都不是公共下界。因此下界集合为 $\{a\}$，最大下界是 $a$，即 $b$ 与 $c$ 的积是 $a$。
>    上界：需要 $b\le z$ 且 $c\le z$；候选只有 $a,b,c$：$a$ 不满足 $b\le a$，$b$ 不满足 $c\le b$，$c$ 不满足 $b\le c$，所以没有上界，故最小上界不存在，$b$ 与 $c$ 的余积不存在。
>    (c) 在 $P=\{0<1<2\}$ 中：$1\wedge2$ 的下界为 $0,1$，最大是 $1$，故 $1\wedge2=1$；$0\vee1$ 的上界为 $1,2$，最小是 $1$，故 $0\vee1=1$；$0\wedge2$ 的下界只有 $0$，故 $0\wedge2=0$；$1\vee2$ 的上界只有 $2$，故 $1\vee2=2$。
>
> 5. **等化子**：$n\in E\iff n\equiv2n\pmod6\iff n\equiv0\pmod6$，所以 $E=6\mathbb Z=\{6k:k\in\mathbb Z\}$，包含映射 $e:6\mathbb Z\hookrightarrow\mathbb Z$ 为 $e(6k)=6k$。
>    它确实是子群：$0\in E$；$6k,6l\in E$ 时 $6k+6l=6(k+l)\in E$；$6k$ 的逆 $-6k=6(-k)\in E$。
>    **余等化子**：对每个 $n$，配对是 $\varphi(n)-\psi(n)=n-2n=-n\pmod6$；当 $n$ 取遍 $\mathbb Z$ 时，$-n\bmod6$ 取遍全部 6 个元素 $\{0,1,2,3,4,5\}$。所以正规闭包 $N$ 是整个 $\mathbb Z/6\mathbb Z$（正规闭包包含所有这些元素，而它们已经是整个群）。
>    商群 $(\mathbb Z/6\mathbb Z)/N$ 是平凡群 $\{0\}$（只有一个零元），商映射 $q:\mathbb Z/6\mathbb Z\to\{0\}$ 把所有元素送到 $0$。
>    验证泛性质：若 $\theta:\mathbb Z/6\mathbb Z\to K$ 是群同态且 $\theta\circ\varphi=\theta\circ\psi$，则对每个 $n$，令 $x=\theta(\varphi(n))=\theta(\psi(n))$。因为 $-n\bmod6=\varphi(n)-\psi(n)$ 在加法群 $\mathbb Z/6\mathbb Z$ 中成立，而 $\theta$ 把它送到乘法群 $K$，由群同态保逆元得
>    $$\theta(-n\bmod6)=\theta\bigl(\varphi(n)-\psi(n)\bigr)=\theta\bigl(\varphi(n)\bigr)\,\theta\bigl(\psi(n)\bigr)^{-1}=x\,x^{-1}=e_K.$$
>    因为 $-n\bmod6$ 取遍所有剩余类，$\theta$ 在每个元素上为 $e_K$，即 $\theta$ 是平凡同态，唯一地经过平凡群分解。
>
> 6. (a) $f$ 的取值：$f(0)=0$，$f(1)=1$，$f(2)=1$；$g$ 的取值：$g(0)=0$，$g(1)=0$，$g(2)=1$。因此 $f(a)=g(b)$ 的配对为：
>    - $f(a)=0$（$a=0$）配 $g(b)=0$（$b=0,1$）：$(0,0),(0,1)$；
>    - $f(a)=1$（$a=1,2$）配 $g(b)=1$（$b=2$）：$(1,2),(2,2)$。
>    所以 $P=\{(0,0),(0,1),(1,2),(2,2)\}$，投影 $p(a,b)=a$、$q(a,b)=b$。
>    (b) 记不交并的入射为 $\iota_A(x)=(A,x)$（$x\in A=\{0,1,2\}$）与 $\iota_B(y)=(B,y)$（$y\in B=\{0,1,3\}$），则 $A\sqcup B$ 有 6 个元素。生成配对为 $(f(0),g(0))=(\iota_A(0),\iota_B(0))$ 与 $(f(1),g(1))=(\iota_A(1),\iota_B(1))$。最小等价关系把它们各自粘起来，等价类为
>    $$[\iota_A(0)]=[\iota_B(0)]=\{\iota_A(0),\iota_B(0)\},\qquad [\iota_A(1)]=[\iota_B(1)]=\{\iota_A(1),\iota_B(1)\},$$
>    $$[\iota_A(2)]=\{\iota_A(2)\},\qquad [\iota_B(3)]=\{\iota_B(3)\};$$
>    共 4 个类。入射 $i:A\to Q$：$i(0)=[\iota_A(0)]$、$i(1)=[\iota_A(1)]$、$i(2)=[\iota_A(2)]$；$j:B\to Q$：$j(0)=[\iota_B(0)]=[\iota_A(0)]$、$j(1)=[\iota_B(1)]=[\iota_A(1)]$、$j(3)=[\iota_B(3)]$。
>    泛性质：若 $u:A\to X$、$v:B\to X$ 满足 $u\circ f=v\circ g$，即 $u(0)=v(0)$、$u(1)=v(1)$，则定义 $h([\iota_A(0)])=u(0)$、$h([\iota_A(1)])=u(1)$、$h([\iota_A(2)])=u(2)$、$h([\iota_B(3)])=v(3)$ 得到唯一分解 $h\circ i=u$、$h\circ j=v$。
>
> 7. (a) 错。$P$ 虽然就是 $A\times B=\{(0,0),(0,1),(1,0),(1,1)\}$（与积的底层集合相同），但候选投影不对。取 $C=\{*\}$，$f(*)=0\in A$、$g(*)=1\in B$。对任意 $h:C\to P$，$p_2\circ h$ 是常值 $0$（因为 $p_2$ 常值 $0$），而 $g(*)=1$，故 $p_2\circ h\ne g$；所以不存在同时满足 $p_1\circ h=f$、$p_2\circ h=g$ 的 $h$。泛性质失败，不是积。
>    (b) 对。空图的极限是终止对象，空图的余极限是初始对象（命题 4.2.5）；空指标集的积是终止对象，空余积是初始对象。$\mathbf{Grp}$ 的终止对象与初始对象都可由平凡群 $1$ 表示（例 4.2.7：平凡群是零对象），所以空积与空余积都同构于平凡群，且因平凡群是零对象，二者之间的同构唯一。
>    (c) 第一句对：空图的余极限是初始对象，而按本册约定 $\mathbf{Pos}$ 含空偏序集，空偏序集是初始对象（例 4.2.8），所以空余积是空偏序集。
>    第二句错：若只允许非空偏序集，则初始对象不存在——任取非空偏序集 $I$，到二元链 $\{0<1\}$ 至少有常值 $0$ 与常值 $1$ 两个不同的单调映射（$I$ 有元素，这两个映射不同），不满足“恰有一支”。由命题 4.2.5，没有初始对象就没有空图的余极限。
>
> 8. (a) 对。证明（只用泛性质，不取元素）：设 $\mathcal C$ 有所有小积与所有小等化子，$D:\mathcal J\to\mathcal C$ 是小图。取积 $P=\prod_{j\in\mathrm{Ob}(\mathcal J)}D(j)$（投影 $\pi_j$）与积 $Q=\prod_{u\in\mathrm{Mor}(\mathcal J)}D(\mathrm{cod}\,u)$（投影 $\rho_u$）。
>    定义平行箭头 $a,b:P\to Q$：由积的泛性质，$a$ 是唯一满足 $\rho_u\circ a=D(u)\circ\pi_{\mathrm{dom}\,u}$（对所有 $u:j\to k$）的箭头，$b$ 是唯一满足 $\rho_u\circ b=\pi_{\mathrm{cod}\,u}$（对所有 $u:j\to k$）的箭头。设 $e:L\to P$ 是 $a,b$ 的等化子，令 $\lambda_j=\pi_j\circ e:L\to D(j)$。这是锥：对 $u:j\to k$，
>    $$D(u)\circ\lambda_j=D(u)\circ\pi_j\circ e=\rho_u\circ a\circ e=\rho_u\circ b\circ e=\pi_k\circ e=\lambda_k.$$
>    泛性质：给定锥 $(C,p_j)$，由 $P$ 的积泛性质存在唯一 $g:C\to P$ 使 $\pi_j\circ g=p_j$。对每条 $u:j\to k$，$\rho_u\circ(a\circ g)=D(u)\circ\pi_j\circ g=D(u)\circ p_j=p_k=\pi_k\circ g=\rho_u\circ(b\circ g)$；由 $Q$ 的积唯一性 $a\circ g=b\circ g$。
>    由等化子泛性质存在唯一 $h:C\to L$ 使 $e\circ h=g$，于是 $\lambda_j\circ h=\pi_j\circ e\circ h=\pi_j\circ g=p_j$。若 $h'$ 也满足 $\lambda_j\circ h'=p_j$，则 $\pi_j\circ(e\circ h')=p_j=\pi_j\circ g$ 对所有 $j$ 成立，由积的唯一性 $e\circ h'=g$，再由等化子的唯一性 $h'=h$。所以 $(L,\lambda)$ 是 $D$ 的极限锥；由于 $D$ 任意，$\mathcal C$ 完备。（这只是把定理 4.6.1 的公式换成一般范畴中的箭头语言，仍不用 AC。）
>    (b) 对。定理 4.1.7：若 $(L,\lambda)$ 与 $(L',\lambda')$ 都是同一图的极限锥，则存在唯一 $u:L\to L'$ 使 $\lambda'_j\circ u=\lambda_j$，并且由反向极限锥给出唯一 $v:L'\to L$ 使 $\lambda_j\circ v=\lambda'_j$，往返复合由唯一性分别等于恒等，所以 $u$ 是同构。因此从 $(L,\lambda)$ 到 $(L',\lambda')$ 恰有一支与腿相容的态射，且它是同构；反向同理。
>    (c) 错。取终止范畴 $\mathbf 1$（一个对象 $\star$，只有 $1_\star$）。函子 $T:\mathbf{Set}\to\mathbf 1$ 保极限（$\mathbf 1$ 中每个图上的唯一锥都是极限锥），$G=1_{\mathbf 1}:\mathbf 1\to\mathbf 1$ 反映极限（恒等函子保且反映），但 $G\circ T=T$ 不反映极限：取 $\mathbf{Set}$ 中空图与以 $\varnothing$ 为顶点的锥，其像是 $\mathbf 1$ 中空图的极限锥，而 $\varnothing$ 在 $\mathbf{Set}$ 中不是终止对象，原锥不是极限锥。
>    (d) 错。对每个集合 $X$，$h^\varnothing(X)=\mathrm{Hom}_{\mathbf{Set}}(\varnothing,X)$ 是单点集（只有空函数）。空图的余极限是初始对象 $\varnothing$；$h^\varnothing(\varnothing)$ 是单点集，而 $\mathbf{Set}$ 的初始对象是 $\varnothing$，单点集不是初始对象（从单点集到 $\varnothing$ 没有函数）。所以 $h^\varnothing$ 不保空余积，从而不保余极限。（它保极限，见定理 4.7.5。）
>    (e) 对。由命题 4.7.7，$U$ 保所有小极限；由例 4.7.10，$U$ 把 $\mathbf{Grp}$ 的初始对象（平凡群）送到单点集，不是 $\mathbf{Set}$ 的初始对象 $\varnothing$，所以不保空余积，也就不保所有余极限。
