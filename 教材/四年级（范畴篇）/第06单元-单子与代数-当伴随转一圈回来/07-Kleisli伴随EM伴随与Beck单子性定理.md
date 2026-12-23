# 6.7 Kleisli 伴随、Eilenberg–Moore 伴随与 Beck 单子性定理（地图）

小朋友，6.1 节走了一半路：**每对伴随都给一个单子**（$T=GF$，$\eta$ 是单位，$\mu=G\varepsilon F$）。这一节把另一半路走完：**每个单子都至少来自两种标准的伴随**——Kleisli 伴随与 Eilenberg–Moore 伴随——而且两种伴随复合出来的单子都正是原来的 $T$。之后我们看一般的伴随 $F\dashv G$ 与它的单子 $T$ 之间的比较函子 $K:\mathcal D\to\mathcal C^T$，并用地图的方式请出 Beck 单子性定理：什么时候比较函子是等价？

## Kleisli 伴随

设 $(T,\eta,\mu)$ 是 $\mathcal C$ 上的单子，$\mathcal C_T$ 是 6.6 节的 Kleisli 范畴。定义两个函子：

- $F_T:\mathcal C\to\mathcal C_T$：对象 $F_T(A):=A$；对 $\mathcal C$ 中 $f:A\to B$，令
  $$F_T(f):=\eta_B\circ f:A\to TB\quad(\text{看作 }\mathcal C_T\text{ 中从 }A\text{ 到 }B\text{ 的态射}).$$
- $U_T:\mathcal C_T\to\mathcal C$：对象 $U_T(A):=TA$；对 Kleisli 态射 $f:A\to TB$，令
  $$U_T(f):=\mu_B\circ T(f):TA\to TB.$$

**定理 6.7.1（Kleisli 伴随）**  
设 $\mathcal C$ 局部小，$(T,\eta,\mu)$ 是 $\mathcal C$ 上的单子。则 $F_T$ 与 $U_T$ 都是函子，且 $F_T\dashv U_T$。这个伴随的单位是 $\eta$，余单位在 $B\in\mathcal C_T$ 处是 Kleisli 态射 $1_{TB}:TB\to B$；复合单子 $U_TF_T$ 就是 $(T,\eta,\mu)$。

**证明。** **$F_T$ 是函子**：$F_T(1_A)=\eta_A\circ1_A=\eta_A=1_A^{\mathcal C_T}$。对 $A\xrightarrow{f}B\xrightarrow{g}C$，

$$\begin{aligned}
F_T(g)\star F_T(f)
&=\mu_C\circ T(\eta_C\circ g)\circ\eta_B\circ f\\
&=\mu_C\circ T(\eta_C)\circ T(g)\circ\eta_B\circ f\\
&=\mu_C\circ T(\eta_C)\circ\eta_C\circ g\circ f &&(\eta\text{ 在 }g\text{ 处自然})\\
&=\eta_C\circ g\circ f=F_T(g\circ f) &&((\mathrm{M2})\text{ 在 }C\text{ 处}).
\end{aligned}$$

**$U_T$ 是函子**：$U_T(\eta_A)=\mu_A\circ T(\eta_A)=1_{TA}$ 由 $(\mathrm{M2})$。对 $f:A\to TB$、$g:B\to TC$，

$$\begin{aligned}
U_T(g\star f)
&=\mu_C\circ T(\mu_C\circ T(g)\circ f)
=\mu_C\circ T(\mu_C)\circ T^2(g)\circ T(f)\\
&=\mu_C\circ\mu_{TC}\circ T^2(g)\circ T(f) &&((\mathrm{M1})\text{ 在 }C\text{ 处})\\
&=\mu_C\circ T(g)\circ\mu_B\circ T(f) &&(\mu\text{ 在 }g:B\to TC\text{ 处自然})\\
&=U_T(g)\circ U_T(f).
\end{aligned}$$

**伴随**：对 $A\in\mathcal C$ 与 $B\in\mathcal C_T$，Hom 集是同一个集合：

$$\mathcal C_T(F_TA,B)=\mathcal C_T(A,B)=\mathcal C(A,TB)=\mathcal C(A,U_TB),$$

所以双射 $\varphi_{A,B}$ 就取恒等映射（它自然）。单位是 $\varphi_{A,A}(1_A^{\mathcal C_T})=\eta_A:A\to U_TF_TA=TA$。余单位 $\varepsilon^{\mathrm{Kl}}_B:F_TU_TB\to B$ 在 $\mathcal C_T$ 中是 $U_TB=TB$ 到 $B$ 的态射，即 $\mathcal C$ 中 $TB\to TB$ 的态射，取 $\varepsilon^{\mathrm{Kl}}_B:=1_{TB}$。两条三角恒等式：

- $\varepsilon^{\mathrm{Kl}}_{F_TA}\star F_T(\eta_A)=\mu_A\circ T(1_{TA})\circ(\eta_{TA}\circ\eta_A)=\mu_A\circ\eta_{TA}\circ\eta_A=\eta_A=1_A^{\mathcal C_T}$（用了 $(\mathrm{M3})$）；
- $U_T(\varepsilon^{\mathrm{Kl}}_B)\circ\eta_{U_TB}=U_T(1_{TB})\circ\eta_{TB}=\mu_B\circ\eta_{TB}=1_{TB}$（用了 $(\mathrm{M3})$）。

所以 $F_T\dashv U_T$。复合单子：对象 $A\mapsto U_TF_TA=TA$；态射 $f:A\to B$ 被送到

$$U_T(F_T(f))=U_T(\eta_B\circ f)=\mu_B\circ T(\eta_B)\circ T(f)=T(f)\qquad((\mathrm{M2})\text{ 在 }B\text{ 处});$$

单位是 $\eta$；乘法在 $A$ 处是 $U_T(\varepsilon^{\mathrm{Kl}}_{F_TA})=U_T(1_{TA})=\mu_A\circ T(1_{TA})=\mu_A$。所以复合单子正是 $(T,\eta,\mu)$。$\square$

## Eilenberg–Moore 伴随

沿用 6.4 节的 $T$-代数与 EM 范畴 $\mathcal C^T$。定义：

- $F^T:\mathcal C\to\mathcal C^T$：对象 $F^T(A):=(TA,\mu_A)$（自由代数，命题 6.4.7）；对 $f:A\to B$，令 $F^T(f):=T(f):(TA,\mu_A)\to(TB,\mu_B)$。
- $U^T:\mathcal C^T\to\mathcal C$：对象 $U^T(A,a):=A$；同态 $h:(A,a)\to(B,b)$ 送到 $U^T(h):=h:A\to B$。

**定理 6.7.2（Eilenberg–Moore 伴随）**  
设 $\mathcal C$ 局部小，$(T,\eta,\mu)$ 是 $\mathcal C$ 上的单子。则 $F^T$ 与 $U^T$ 是函子，且 $F^T\dashv U^T$。单位是 $\eta:1_{\mathcal C}\Rightarrow U^TF^T$，余单位在 $(B,b)$ 处是结构映射 $b:F^TU^T(B,b)=(TB,\mu_B)\to(B,b)$；复合单子 $U^TF^T$ 就是 $(T,\eta,\mu)$。

**证明。** **函子性：** $T(f)$ 是代数同态，因为 $T(f)\circ\mu_A=\mu_B\circ T^2(f)$ 正是 $\mu$ 的自然性；$T(1_A)=1_{TA}$、$T(g\circ f)=T(g)\circ T(f)$。$U^T$ 把对象送到底层对象、把同态送到同一个函数，复合与恒等直接继承，所以是函子。

**伴随**：对 $A\in\mathcal C$ 与 $(B,b)\in\mathcal C^T$，定义

$$\Theta:\mathcal C^T\bigl(F^TA,(B,b)\bigr)\longrightarrow\mathcal C(A,B),\qquad \Theta(h):=h\circ\eta_A,$$
$$\Xi:\mathcal C(A,B)\longrightarrow\mathcal C^T\bigl(F^TA,(B,b)\bigr),\qquad \Xi(f):=b\circ T(f).$$

先看 $\Xi(f)$ 确实是代数同态：同态条件是 $(b\circ T(f))\circ\mu_A=b\circ T(b\circ T(f))$，左边 $=b\circ T(f)\circ\mu_A=b\circ\mu_B\circ T^2(f)=b\circ T(b)\circ T^2(f)$（用 $\mu$ 的自然性与 $(B,b)$ 的 $(\mathrm{A2})$），右边 $=b\circ T(b)\circ T^2(f)$，相等。再验互逆：

$$\Theta\Xi(f)=b\circ T(f)\circ\eta_A=b\circ\eta_B\circ f=f\qquad(\eta\text{ 自然},\ (\mathrm{A1}));$$
$$\Xi\Theta(h)=b\circ T(h\circ\eta_A)=b\circ T(h)\circ T(\eta_A)=h\circ\mu_A\circ T(\eta_A)=h\qquad(h\text{ 同态},\ (\mathrm{M2})).$$

所以 $\Theta$ 是双射。单位是 $\Theta(1_{(TA,\mu_A)})=\eta_A$；余单位是 $\Xi(1_B)=b\circ T(1_B)=b:(TB,\mu_B)\to(B,b)$，它确是同态因为 $b\circ\mu_B=b\circ T(b)$ 就是 $(\mathrm{A2})$。三角恒等式：$\varepsilon_{F^TA}\circ F^T(\eta_A)=\mu_A\circ T(\eta_A)=1_{TA}=1_{F^TA}$（$(\mathrm{M2})$）；$U^T(\varepsilon_{(B,b)})\circ\eta_{U^T(B,b)}=b\circ\eta_B=1_B$（$(\mathrm{A1})$）。所以 $F^T\dashv U^T$。复合单子：对象 $A\mapsto TA$，态射 $f\mapsto T(f)$；单位 $\eta$；乘法 $U^T(\varepsilon_{F^TA})=U^T(\mu_A)=\mu_A$。就是 $(T,\eta,\mu)$。$\square$

> [!TIP] 两个伴随的关系
> 由定理 6.7.1、6.7.2，同一个单子 $(T,\eta,\mu)$ 至少有两个伴随来产生它：Kleisli 伴随与 EM 伴随；6.1 节的定理反过来把伴随送成单子。这两个伴随以“Kleisli 范畴 $\mathcal C_T$ 经比较函子 $K_T$ 进入 $\mathcal C^T$ 的自由代数一侧”相连（见下）。

## 一般伴随的比较函子

现在设 $\mathcal C,\mathcal D$ 局部小，取任意伴随 $F\dashv G$，$F:\mathcal C\to\mathcal D$、$G:\mathcal D\to\mathcal C$，单位 $\eta$、余单位 $\varepsilon$，令 $T:=GF$（6.1 节的单子）。

**命题 6.7.3（比较函子）**  
定义函子 $K:\mathcal D\to\mathcal C^T$ 如下：

$$K(D)=\bigl(G(D),\,G(\varepsilon_D):GFGD\to GD\bigr)\qquad(D\in\mathcal D),\qquad K(k):=G(k)\quad(k:D\to D'\text{ 在 }\mathcal D\text{ 中}).$$

它满足 $U^T\circ K=G$ 与 $K\circ F=F^T$（都严格相等）。

**证明。** 先验 $K(D)$ 是 $T$-代数。$(\mathrm{A1})$：$G(\varepsilon_D)\circ\eta_{GD}=1_{GD}$ 是第二条三角恒等式。$(\mathrm{A2})$：要证 $G(\varepsilon_D)\circ\mu_{GD}=G(\varepsilon_D)\circ T(G(\varepsilon_D))$。写开：

$$\text{左边}=G(\varepsilon_D\circ\varepsilon_{FGD}),\qquad \text{右边}=G(\varepsilon_D\circ FG(\varepsilon_D)).$$

把 $\varepsilon:FG\Rightarrow1_{\mathcal D}$ 的自然性用在态射 $\varepsilon_D:FGD\to D$ 上（取 $X=FGD$、$Y=D$），正好得到 $\varepsilon_D\circ\varepsilon_{FGD}=\varepsilon_D\circ FG(\varepsilon_D)$，所以两边相等。再验同态：对 $k:D\to D'$，由 $\varepsilon$ 在 $k$ 处的自然性 $k\circ\varepsilon_D=\varepsilon_{D'}\circ FG(k)$，作用 $G$ 得

$$G(k)\circ G(\varepsilon_D)=G(k\circ\varepsilon_D)=G(\varepsilon_{D'}\circ FG(k))=G(\varepsilon_{D'})\circ GFG(k)=G(\varepsilon_{D'})\circ T(G(k)),$$

所以 $G(k)$ 是代数同态。函子性：$G$ 是函子，所以 $K$ 保恒等与复合。关系：$U^TK(D)=GD=G(D)$，$U^T(K(k))=G(k)$；$KF(A)=(GFA,G(\varepsilon_{FA}))=(TA,\mu_A)=F^TA$，$KF(f)=GF(f)=T(f)=F^T(f)$。$\square$

**定义 6.7.4（单子伴随，monadic adjunction）**  
若比较函子 $K:\mathcal D\to\mathcal C^T$ 是范畴等价，就称 $G$（或伴随 $F\dashv G$）是**单子的**（monadic）。

注意：$K$ 是“最好”的函子，它把每个 $D$ 送到它在 $\mathcal C$ 上的代数 $GD$；若它是等价，则 $\mathcal D$ 整个可以由单子 $T$ 在 $\mathcal C$ 上的代数范畴 $\mathcal C^T$ 还原出来。由上面的关系，EM 伴随 $F^T\dashv U^T$ 的比较函子是什么？对 $\mathcal C^T$ 中的 $(A,a)$，$U^T(\varepsilon^T_{(A,a)})=U^T(a)=a$，所以比较函子就是 $1_{\mathcal C^T}$ 本身——因此 $\textcolor{green}{\text{每个 EM 伴随都是单子的}}$。

同样，对单子 $(T,\eta,\mu)$ 的 Kleisli 伴随 $F_T\dashv U_T$，比较函子是

$$K_T:\mathcal C_T\to\mathcal C^T,\qquad K_T(A)=(TA,\mu_A),\quad K_T(f:A\to TB)=\mu_B\circ T(f).$$

在 Hom 集上，$K_T$ 就是把 $f:A\to TB$ 送到 $\mu_B\circ T(f):(TA,\mu_A)\to(TB,\mu_B)$，由定理 6.7.2 的双射 $\Xi$（取 $(B,b)=(TB,\mu_B)$）它是双射，所以 $K_T$ 全忠实；它的像落在自由代数上，一般不是本质满的（如 List 单子，像只含与自由幺半群同构的对象，不含 $\mathbb Z/2$）。

## Beck 单子性定理（地图，不证）

**定义 6.7.5（$G$-分裂对，$G$-split pair）**  
设 $F\dashv G$，$G:\mathcal D\to\mathcal C$。$\mathcal D$ 中一对平行态射 $u,v:X\rightrightarrows Y$ 称为 **$G$-分裂对**，如果存在 $Z\in\mathcal C$、态射 $h:GY\to Z$、$s:Z\to GY$、$t:GY\to GX$ 使

$$h\circ Gu=h\circ Gv,\qquad h\circ s=1_Z,\qquad Gu\circ t=1_{GY},\qquad Gv\circ t=s\circ h.$$

这时 $Gu\rightrightarrows GY\xrightarrow{h}Z$ 自动是 $\mathcal C$ 中的余等化子：若 $k:GY\to W$ 满足 $k\circ Gu=k\circ Gv$，取 $m:=k\circ s$，则 $m\circ h=k\circ s\circ h=k\circ Gv\circ t=k\circ Gu\circ t=k$；而若 $m'\circ h=k$，则 $m'=m'\circ h\circ s=k\circ s=m$。这就是“分裂”二字的用处：截面 $s$ 与抬升 $t$ 把余等化子显式地劈开了，不需要选择。

**定理 6.7.6（Beck 单子性定理，Beck monadicity theorem；只给陈述）**  
设 $\mathcal C,\mathcal D$ 局部小，$F\dashv G$，$G:\mathcal D\to\mathcal C$，$T=GF$，$K:\mathcal D\to\mathcal C^T$ 是比较函子。则 $K$ 是范畴等价（即 $G$ 是单子的），当且仅当

$$\textcolor{green}{G\text{ 创造 }G\text{-分裂对的余等化子（creates coequalizers of }G\text{-split pairs）}.}$$

等价地（常用形式）：$G$ 反映同构，并且 $\mathcal D$ 中每个 $G$-分裂对都有余等化子，而且 $G$ 保持这些余等化子。“创造”指：对每个 $G$-分裂对 $(u,v)$，在 $\mathcal D$ 中存在余等化子 $q:Y\to Q$，并且 $Gq$ 与给定的 $G$-分裂余等化子只差唯一同构；存在性与唯一性都由 $G$ 的像决定。

> [!IMPORTANT] 为什么条件里是余等化子
> 要从一个 $T$-代数 $(A,a:TA\to A)$ 造回 $\mathcal D$ 中的对象，自然考虑 $\mathcal D$ 中的平行对
> $$FGFA \underset{\varepsilon_{FA}}{\overset{F(a)}{\rightrightarrows}} FA,$$
> 若它有余等化子 $q:FA\to D$，就把 $D$ 当作 $(A,a)$ 对应的对象。把 $G$ 作用上去，得到 $\mathcal C$ 中的对
> $$T^2A=GFGFA \underset{\mu_A=G(\varepsilon_{FA})}{\overset{T(a)=GF(a)}{\rightrightarrows}} TA=GFA,$$
> 而 $a:TA\to A$ 正是它在 $\mathcal C$ 中的余等化子，并且是分裂的：$(\mathrm{A1})$ 给截面 $a\circ\eta_A=1_A$，三角恒等式给 $G\varepsilon_{FA}\circ\eta_{GFA}=1_{GFA}$，$\eta$ 的自然性给 $GF(a)\circ\eta_{GFA}=\eta_A\circ a$。所以“从代数造回对象”需要的正是把 $G$-分裂对的余等化子从 $\mathcal C$ 抬到 $\mathcal D$ 并由 $G$ 保持。Beck 定理的证明就是把这个构造做成函子并检查它与 $K$ 互逆；本册只画地图，不展开。
>
> **大小与逻辑**：余等化子是平行对的余极限，指标范畴很小（两个对象两条非恒等箭头），不需要大余极限；对局部小范畴陈述即可；若固定宇宙 $\mathcal U$，把“小”换成“$\mathcal U$-小”。在下面的具体例子里，商对象都由显式等价关系构造，不用 AC。$\textcolor{red}{\text{Beck 定理不是“每个伴随都是单子的”}}$。

**正例（来自 6.5 节）**：遗忘函子 $U:\mathbf{Mon}\to\mathbf{Set}$（自由幺半群 $L$ 为其左伴随，单子为 List）、$U:\mathbf{Set}_\bullet\to\mathbf{Set}$（自由带点集 $X\mapsto X\sqcup\{\bot\}$，单子为 Maybe）、$U:\mathbf{CSL}\to\mathbf{Set}$（自由完备并半格 $\mathcal P(X)$，单子为幂集单子 $\mathcal P_+$）、$U:\mathbf{Grp}\to\mathbf{Set}$（自由群 $F_{\mathrm{grp}}$，单子为自由群单子）都是单子的：它们各自伴随的比较函子正是 6.5 节定理 6.5.1、6.5.3、6.5.5、6.5.6 中的范畴同构（例如对 $U:\mathbf{Mon}\to\mathbf{Set}$，$K(M)=(UM,U(\varepsilon_M))$，其中 $\varepsilon_M$ 把词乘起来，这正是定理 6.5.1 的“代数 $\leftrightarrow$ 幺半群”）。

**反例（并非每个伴随都是单子的）**：取离散偏序函子 $D:\mathbf{Set}\to\mathbf{Pos}$（$D(X)$ 的偏序只有 $x\le x$）与遗忘函子 $U:\mathbf{Pos}\to\mathbf{Set}$。前面 6.1 节习题已验 $D\dashv U$；$U\circ D=1_{\mathbf{Set}}$，所以这个伴随造出的单子是恒等单子，EM 范畴 $\mathbf{Set}^1\cong\mathbf{Set}$，比较函子 $K:\mathbf{Pos}\to\mathbf{Set}$ 就是 $U$。$U$ 不是范畴等价：两元素离散偏序集到两元素链 $0<1$ 的恒等函数 $f$ 是单调双射，但它的逆 $f^{-1}$ 不单调（链中 $0<1$，而离散偏序中 $f^{-1}(0)=0\not\le1=f^{-1}(1)$），所以 $U$ 不反映同构；而且 $\mathbf{Pos}$ 中两元素链只有 $3$ 个单调自同态（恒等、常值 $0$、常值 $1$），而集合 $X$ 的自映射数是 $|X^X|$：若 $X$ 无限，则 $|X^X|$ 无限（至少 $|X|$，因为常值映射 $x\mapsto c$ 两两不同）；若 $|X|=n<\infty$，则为 $n^n$（$n=0,1,2,\ldots$ 时为 $1,1,4,27,\ldots$）；无论哪种情形都不是 $3$，所以 $\mathbf{Pos}$ 与 $\mathbf{Set}$ 也不等价。因此 $U$ 不是单子的，这个伴随不是单子伴随。

顺带一提：同一个 List 单子的 Kleisli 伴随也不是单子的（它的比较函子 $K_T$ 的像只落在自由幺半群上，不含 $\mathbb Z/2$），而它的 EM 伴随是单子的。可见同一个单子可以由不同的伴随产生，其中有的伴随是单子的，有的不是。

## 动手试试

1. 取 List 单子。令 $A=\{0,1\}$，$f:A\to A$ 是常值 $1$ 的函数。写出 $F_T(A)$、$F_T(f)$（Kleisli 态射的具体公式），以及 $U_T(F_T(f)):A^*\to A^*$。再取 Kleisli 态射 $h:A\to A^*$，$h(0)=[1,0]$，$h(1)=[]$，计算 $U_T(h)([0,1,0])$。
2. 对 List 单子与 $A=\{0,1\}$、$T$-代数 $(B,b)=(\mathbb N,+,0)$（其结构映射 $b:\mathbb N^*\to\mathbb N$ 为求和）：取 $f:A\to\mathbb N$，$f(0)=2,f(1)=3$。写出 $\Xi(f)=b\circ T(f):A^*\to\mathbb N$ 的公式，并计算 $\Xi(f)([0,1,0])$；再取同态 $h:(A^*,\mu_A)\to(\mathbb N,+,0)$ 定义为“把列表中每个 $0$ 记 $2$、每个 $1$ 记 $3$ 后求和”，计算 $\Theta(h)=h\circ\eta_A$，验证 $\Xi\Theta(h)=h$。
3. 对 Maybe 单子对应的自由–遗忘伴随 $F:\mathbf{Set}\to\mathbf{Set}_\bullet$，$F(X)=(X\sqcup\{\bot\},\bot)$，$U:\mathbf{Set}_\bullet\to\mathbf{Set}$ 遗忘基点：写出余单位 $\varepsilon_{(A,p)}:F(U(A,p))\to(A,p)$ 的公式，并计算比较函子 $K:\mathbf{Set}_\bullet\to\mathbf{Set}^T$ 在对象 $(A,p)$ 与态射 $h:(A,p)\to(B,q)$ 上的值。$K$ 与 6.5 节定理 6.5.3 中的 $\Psi$ 是什么关系？
4. 判断并说明理由：
   - (a) 任意单子的 EM 伴随都是单子的；
   - (b) 任意单子的 Kleisli 伴随都是单子的；
   - (c) 对任意单子，比较函子 $K_T:\mathcal C_T\to\mathcal C^T$ 是全忠实函子；
   - (d) 若 $F\dashv G$ 是单子伴随，则 $G$ 反映同构。

5. 在离散偏序伴随 $D\dashv U$（$D:\mathbf{Set}\to\mathbf{Pos}$，$U:\mathbf{Pos}\to\mathbf{Set}$）中：写出单位 $\eta$、余单位 $\varepsilon$、单子 $T=UD$；说明比较函子 $K:\mathbf{Pos}\to\mathbf{Set}^T$ 是什么；并写出一个具体的 $\mathbf{Pos}$ 中态射，它在 $U$ 下的像是 $\mathbf{Set}$ 中同构、自己却不是同构。

> [!SUCCESS]- 答案与提示
> 1. $F_T(A)=A=\{0,1\}$。$F_T(f)=\eta_A\circ f:A\to TA$（$TA=\{0,1\}^*$），由 $f(0)=f(1)=1$，得 $F_T(f)(0)=[1]$、$F_T(f)(1)=[1]$。$U_T(F_T(f)):A^*\to A^*$ 是逐字母作用 $T(f)$：$[x_1,\dots,x_n]\mapsto[f(x_1),\dots,f(x_n)]=[1,\dots,1]$，空列表到空列表。$U_T(h)([0,1,0])=\mu_A(T(h)([0,1,0]))=\mu_A([h(0),h(1),h(0)])=\mu_A([[1,0],[],[1,0]])=[1,0,1,0]$。
> 2. $\Xi(f)([x_1,\dots,x_n])=b([f(x_1),\dots,f(x_n)])=f(x_1)+\cdots+f(x_n)$；所以 $\Xi(f)([0,1,0])=2+3+2=7$。$h$ 正是 $\Xi(f)$ 本身（把每个 $0$ 记 $2$、每个 $1$ 记 $3$ 再求和）。$\Theta(h)=h\circ\eta_A:A\to\mathbb N$，$\Theta(h)(0)=h([0])=2$，$\Theta(h)(1)=h([1])=3$，即 $\Theta(h)=f$。于是 $\Xi\Theta(h)=\Xi(f)=h$。
> 3. 余单位 $\varepsilon_{(A,p)}:A\sqcup\{\bot\}\to(A,p)$ 是保基点映射 $\varepsilon_{(A,p)}(a)=a$（$a\in A$），$\varepsilon_{(A,p)}(\bot)=p$。所以 $K(A,p)=(U(A,p)=A,\ U(\varepsilon_{(A,p)}))$，其中 $U(\varepsilon_{(A,p)})=a_p:A\sqcup\{\bot\}\to A$，$a_p(x)=x$、$a_p(\bot)=p$；在同态 $h$（作为保基点函数）上，$K(h)=U(h)=h$。这正是定理 6.5.3 中把带点集送回代数的函子 $\Psi$。因此 $K$ 是范畴同构，不是仅仅等价。
> 4. (a) 对；EM 比较函子 $K(A,a)=(U^T(A,a),U^T(\varepsilon^T_{(A,a)}))=(A,a)$，是 $1_{\mathcal C^T}$，当然是等价。(b) 错；List 单子的 Kleisli 比较函子 $K_T$ 的像只落在自由幺半群上，而 $\mathbb Z/2$ 是 EM 范畴中的对象，不与任何自由幺半群同构，故 $K_T$ 不是本质满的，不是等价，该 Kleisli 伴随不是单子的。(c) 对；由定理 6.7.2 的双射 $\Xi$：$\mathcal C_T(A,B)=\mathcal C(A,TB)\cong\mathcal C^T((TA,\mu_A),(TB,\mu_B))$，正是 $f\mapsto\mu_B\circ T(f)$。(d) 对；若 $K$ 等价且 $G=U^TK$，$U^T$ 反映同构（同态的底层函数若可逆，逆函数也是代数同态），等价函子反映同构，故 $G$ 反映同构（这也是 Beck 定理的必要条件之一）。
> 5. 单位 $\eta_X:X\to UD(X)=X$ 是恒等函数；余单位 $\varepsilon_P:D(U(P))=P_{\text{离散}}\to P$ 是恒等函数（它单调因为离散偏序中只有平凡可比对）；$T=UD=1_{\mathbf{Set}}$，$\eta=1$，$\mu=1$，是恒等单子。EM 范畴 $\mathbf{Set}^1\cong\mathbf{Set}$，比较函子 $K:\mathbf{Pos}\to\mathbf{Set}$ 把 $(P,\le)$ 送到 $(U(P),U(\varepsilon_P))=(P,1_P)$，在态射上就是 $U$，即遗忘函子。具体反例：$X=\{0,1\}$，$X_{\text{离散}}$ 到 $X_{\text{链}}$（$0<1$）的恒等函数 $f$ 是单调双射，故 $U(f)$ 是 $\mathbf{Set}$ 中的同构；但 $f$ 不是 $\mathbf{Pos}$ 中的同构，因为逆函数 $f^{-1}=f$ 作为从链到离散偏序集的映射不单调（链中 $0<1$，但离散偏序中 $f^{-1}(0)=0\not\le1=f^{-1}(1)$）。
