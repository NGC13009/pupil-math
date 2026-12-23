# 4.6 Set 中的极限：积加等化子的配方

小朋友，前面我们东造一个积、西造一个等化子、再造一个拉回，好像每样都要单独动手。这一节给出一个统一配方：$\mathbf{Set}$ 里**任意小图**的极限与余极限都能显式写出来。极限用“乘积集合里挑出满足所有交换条件的元组”；余极限用“不交并后按所有交换条件粘起来”。

最要紧的是账本：$\textcolor{green}{\text{这一整套构造在 ZF 中完成，不用选择公理}}$。乘积集合可能出现为空，我们也不从等价类里挑代表元。

## 极限公式

设 $\mathcal J$ 是小范畴，$D:\mathcal J\to\mathbf{Set}$ 是小图。对每个对象 $j$，$D(j)$ 是集合；对每条箭头 $u:j\to k$，$D(u):D(j)\to D(k)$ 是函数。

定义乘积集合（指标集是 $\mathrm{Ob}(\mathcal J)$，是集合）
$$P=\prod_{j\in\mathrm{Ob}(\mathcal J)}D(j),$$
并在其中取出满足所有交换条件的元组：
$$\textcolor{blue}{L=\Bigl\{(x_j)_{j\in\mathrm{Ob}(\mathcal J)}\in P\ \Bigm|\ \forall u:j\to k\text{ in }\mathcal J,\ D(u)(x_j)=x_k\Bigr\}.}$$
这里 $(x_j)$ 更准确地说是函数 $x:\mathrm{Ob}(\mathcal J)\to\bigcup_{j}D(j)$ 且 $x(j)\in D(j)$；由分离公理，$L$ 是 $P$ 的子集，所以是集合。定义**投影**
$$\lambda_j:L\to D(j),\qquad \lambda_j\bigl((x_i)_{i\in\mathrm{Ob}(\mathcal J)}\bigr)=x_j\qquad(j\in\mathrm{Ob}(\mathcal J)).$$

**定理 4.6.1（$\mathbf{Set}$ 中小图的极限）**  
$(L,(\lambda_j))$ 是图 $D$ 的极限锥。

**证明。** 先验它是锥：对每条 $u:j\to k$ 与每个 $(x_i)\in L$，
$$\bigl(D(u)\circ\lambda_j\bigr)\bigl((x_i)\bigr)=D(u)(x_j)=x_k=\lambda_k\bigl((x_i)\bigr),$$
所以 $D(u)\circ\lambda_j=\lambda_k$。

再验泛性质。设 $(C,p)$ 是任意锥，即 $p_j:C\to D(j)$ 是一族函数，满足 $D(u)\circ p_j=p_k$ 对每条 $u:j\to k$ 成立。对每个 $c\in C$，定义 $h(c)\in P$ 为 $h(c)_j=p_j(c)$。要证 $h(c)\in L$：对每条 $u:j\to k$，
$$D(u)\bigl(h(c)_j\bigr)=D(u)(p_j(c))=p_k(c)=h(c)_k$$
（用了 $p$ 是锥），所以 $h(c)\in L$。于是 $h:C\to L$ 是函数，并且对每个 $j$ 与 $c$，
$$\lambda_j(h(c))=h(c)_j=p_j(c),$$
即 $\lambda_j\circ h=p_j$。

唯一性：若 $h':C\to L$ 也满足 $\lambda_j\circ h'=p_j$ 对所有 $j$ 成立，则对每个 $c\in C$ 与每个 $j$，$h'(c)_j=p_j(c)=h(c)_j$。由函数外延性（在指标集 $\mathrm{Ob}(\mathcal J)$ 上逐点相等），$h'(c)=h(c)$；再对 $c$ 用外延性得 $h'=h$。所以 $(L,\lambda)$ 是极限锥。$\square$

这个公式也可以写成“积加等化子”的标准形状。令
$$Q=\prod_{u\in\mathrm{Mor}(\mathcal J)}D(\mathrm{cod}\,u)$$
（对每条箭头 $u:j\to k$，取一个 $D(k)$ 的坐标；$\mathrm{Mor}(\mathcal J)$ 是集合，所以 $Q$ 是集合）。定义两个函数 $a,b:P\to Q$：
$$a\bigl((x_j)\bigr)_u=D(u)(x_{\mathrm{dom}\,u}),\qquad b\bigl((x_j)\bigr)_u=x_{\mathrm{cod}\,u}.$$

**命题 4.6.2（积加等化子的配方）**  
$\mathbf{Set}$ 中任意小图的极限，都可以写成某个乘积集合上两个函数 $a,b:P\to Q$ 的等化子。

**证明。** 对 $x\in P$，$a(x)=b(x)$ 当且仅当对每条 $u:j\to k$ 有 $D(u)(x_j)=x_k$，即 $x\in L$。于是 $L=\{x\in P:a(x)=b(x)\}$ 连同包含映射正是 $a,b$ 的等化子（例 4.4.3）；结合定理 4.6.1，$(L,(\lambda_j))$ 就是 $D$ 的极限锥。$\square$

## 余极限公式

仍设 $\mathcal J$ 小、$D:\mathcal J\to\mathbf{Set}$。先取不交并
$$C_0=\coprod_{j\in\mathrm{Ob}(\mathcal J)}D(j)=\{(j,x):j\in\mathrm{Ob}(\mathcal J),\ x\in D(j)\},$$
入射 $\iota_j(x)=(j,x)$。在 $C_0$ 上考虑所有配对
$$\bigl(\iota_j(x),\ \iota_k(D(u)(x))\bigr)\qquad\bigl(u:j\to k,\ x\in D(j)\bigr),$$
也就是关系 $\iota_k(D(u)(x))\sim\iota_j(x)$。令 $\sim$ 是 $C_0$ 上**包含所有这些配对的最小等价关系**；存在性同例 4.4.4：考虑 $\mathcal P(C_0\times C_0)$ 中所有包含这些配对的等价关系，它们非空（$C_0\times C_0$ 在其中），取交即得 $\sim$。令
$$\textcolor{blue}{L'=C_0/{\sim}},\qquad q:C_0\to L',\quad q(s)=[s],$$
并定义
$$\kappa_j=q\circ\iota_j:D(j)\to L',\qquad \kappa_j(x)=[\iota_j(x)]=[(j,x)].$$

**定理 4.6.3（$\mathbf{Set}$ 中小图的余极限）**  
$(L',(\kappa_j))$ 是图 $D$ 的余极限锥。

**证明。** 先验它是余锥：对每条 $u:j\to k$ 与每个 $x\in D(j)$，由生成配对，
$$\bigl(\kappa_k\circ D(u)\bigr)(x)=\kappa_k(D(u)(x))=[\iota_k(D(u)(x))]=[\iota_j(x)]=\kappa_j(x),$$
所以 $\kappa_k\circ D(u)=\kappa_j$。

再验泛性质。设 $(C,q_j)$ 是任意余锥，即 $q_j:D(j)\to C$ 满足 $q_k\circ D(u)=q_j$ 对每条 $u:j\to k$ 成立。定义 $f:C_0\to C$ 为
$$f(j,x)=q_j(x).$$
对每个生成配对 $(\iota_j(x),\iota_k(D(u)(x)))$，
$$f\bigl(\iota_j(x)\bigr)=q_j(x)=q_k(D(u)(x))=f\bigl(\iota_k(D(u)(x))\bigr)$$
（用了余锥条件 $q_k\circ D(u)=q_j$）。所以
$$R_f=\{(s,t)\in C_0\times C_0:f(s)=f(t)\}$$
是包含所有生成配对的等价关系（等号给出自反、对称、传递），由 $\sim$ 的最小性，$\sim\subseteq R_f$。

定义 $h:L'\to C$ 为 $h([s])=f(s)$。若 $[s]=[t]$，则 $(s,t)\in{\sim}\subseteq R_f$，所以 $f(s)=f(t)$，故 $h$ 良定义。对每个 $j$ 与 $x\in D(j)$，
$$h\bigl(\kappa_j(x)\bigr)=h\bigl([\iota_j(x)]\bigr)=f\bigl(\iota_j(x)\bigr)=q_j(x),$$
所以 $h\circ\kappa_j=q_j$。

唯一性：若 $h':L'\to C$ 也满足 $h'\circ\kappa_j=q_j$ 对所有 $j$ 成立，则对任意 $s=(j,x)\in C_0$，有
$$h'([s])=h'\bigl([\iota_j(x)]\bigr)=h'\bigl(\kappa_j(x)\bigr)=q_j(x)=f(s)=h([s]).$$
$L'$ 的每个元素都形如 $[s]$（$s\in C_0$），所以 $h'=h$。因此 $(L',\kappa)$ 是余极限锥。$\square$

> [!IMPORTANT]
> 证明中定义 $h([s])=f(s)$ 看似“在等价类里取了一个代表 $s$”，但 $f$ 在等价类上取值相同已由 $\sim\subseteq R_f$ 证明，所以 $h$ 由公式唯一确定，**没有使用选择公理**，也没有真的去挑代表元。商集 $L'$ 是 $C_0$ 的等价类集合，是 $\mathcal P(C_0)$ 的子集。

## $\mathbf{Set}$ 完备且余完备

**定理 4.6.4（$\mathbf{Set}$ 的完备性与余完备性，ZF 中）**  
每个小图 $D:\mathcal J\to\mathbf{Set}$ 都有极限与余极限，分别由定理 4.6.1 与定理 4.6.3 的公式给出。按 4.7 节的定义，$\textcolor{green}{\mathbf{Set}\text{ 完备且余完备}}$。整个构造不用选择公理，也不用排中律做非平凡反证。

**证明。** 任取小图 $D:\mathcal J\to\mathbf{Set}$。定理 4.6.1 构造了极限锥 $(L,(\lambda_j))$，定理 4.6.3 构造了余极限锥 $(L',(\kappa_j))$；两者各自验证了泛性质，所以 $D$ 在 $\mathbf{Set}$ 中同时有极限与余极限。按 4.7 节定义 4.7.1，$\mathbf{Set}$ 完备且余完备。上述构造只用了幂集、分离、函数外延性与等号推理，不用选择公理，也不用排中律做非平凡反证。$\square$

几个边界情形值得单独记住：

- **$\mathcal J=\varnothing$**：$P=\prod_{\varnothing}D(j)=\{\varnothing\}$ 是单点集，条件真空成立，所以 $L=\{\varnothing\}$，是终止对象；$C_0=\varnothing$，没有等价类，$L'=\varnothing$，是初始对象。与命题 4.2.5 一致。
- **$\mathcal J$ 非空且某个 $D(j_0)=\varnothing$**：乘积 $P$ 为空（没有函数能在 $j_0$ 处取到值），所以 $L=\varnothing$；极限锥的腿全是空函数，泛性质照样成立。余极限那一边，空的 $D(j_0)$ 不贡献任何元素，也不贡献任何生成配对，等于把它略去。
- **$\mathcal J$ 是离散范畴**：公式给出积 $\prod_jD(j)$ 与余积 $\coprod_jD(j)$，与 4.3 节完全一致。
- **$\mathcal J$ 是平行箭头图**：公式给出等化子 $\{x:f(x)=g(x)\}$ 与商集，与 4.4 节完全一致。

## 大小与逻辑账本

- **小范畴假设**：$\mathrm{Ob}(\mathcal J)$ 与 $\mathrm{Mor}(\mathcal J)$ 是集合，乘积 $P$ 与 $Q$ 的指标集才是集合；$\sim$ 的定义中 $\mathcal P(C_0\times C_0)$ 也是集合，所以取交合法。若 $\mathcal J$ 是大范畴，不能在 ZFC 中对真类作这样的乘积。这是本节全程假设 $\mathcal J$ 小的原因。
- **选择公理**：没有使用。乘积集合 $\prod_jD(j)$ 由幂集与分离公理得到（它是 $(\bigcup_jD(j))^{\mathrm{Ob}(\mathcal J)}$ 的子集，严格说先取 $\mathcal P(\mathrm{Ob}(\mathcal J)\times\bigcup_jD(j))$ 再分离）；即使每个 $D(j)$ 都非空，我们也不声称这个集合非空——若为空，定理 4.6.1 的证明给出极限为空集，泛性质仍成立。选择公理管的是“一族非空集合的乘积非空”，本节只构造“所有可能元组的集合”，不做任何选择。
- **排中律**：定理的证明只用函数外延性、集合分离、等价关系与等号推理；边界情形“$\mathcal J=\varnothing$ 或非空”、“$D(j_0)=\varnothing$”的讨论在外部经典 ZFC 中进行，不用反证，也不涉及一般拓扑斯的内部逻辑。
- **商集与代表元**：$L'=C_0/{\sim}$ 是等价类的集合；$h([s])=f(s)$ 由公式定义并证明良定义，不选代表元，不用 AC。
- 不涉及格罗滕迪克宇宙或大基数假设；$\mathbf{Set}$ 是大范畴，但这里只对小图逐条构造，并明确验证极限与余极限的泛性质，没有套用“需要小范畴才能用的关于所有函子/自然变换的定理”。

## 动手试试

1. 取指标范畴 $\mathcal J$：对象 $0,1$ 与一支非恒等箭头 $u:0\to1$。图 $D:\mathcal J\to\mathbf{Set}$ 定义为 $D(0)=\varnothing$、$D(1)=\{a,b\}$、$D(u):\varnothing\to\{a,b\}$ 为空函数。用定理 4.6.1 与 4.6.3 的公式求极限与余极限，写出投影与入射，并与例 4.1.9 对照。
2. 取 $\mathcal J$ 为两对象 $0,1$ 与两支平行箭头 $f,g:0\rightrightarrows1$，图 $D$ 为集合 $A=\{0,1\}$、$B=\{0,1,2\}$ 及函数 $f(0)=0,f(1)=1$，$g(0)=1,g(1)=2$。用本节公式求 $L$ 与 $L'$，并列出 $L'$ 的等价类。
3. 用定理 4.6.1 与 4.6.3 的公式核对：(a) $\mathcal J=\varnothing$ 时极限是 $\{\varnothing\}$、余极限是 $\varnothing$；(b) $\mathcal J$ 只有一个对象 $\star$ 与恒等态射时，极限是 $D(\star)$（配上恒等映射），余极限同构于 $D(\star)$（由 $\kappa_\star$ 给出同构，不是字面相等）。
4. 有同学说：“乘积 $P=\prod_jD(j)$ 的元素 $(x_j)$ 就是从每个 $D(j)$ 里各选一个 $x_j$，所以定理 4.6.1 用了选择公理。”请指出这句话错在哪里，并说明当某个 $D(j)=\varnothing$ 时定理的证明为什么仍然成立。
5. 取 $\mathcal J$ 为只有一个对象 $\star$ 和一个非恒等元 $s:\star\to\star$ 且 $s\circ s=s$ 的范畴（即 $s$ 与自己复合仍为自己）。图 $D:\mathcal J\to\mathbf{Set}$ 就是集合 $X$ 与一个满足 $f\circ f=f$ 的函数 $f:X\to X$。用公式求极限与余极限，并说明它们的不动点/商集解释。

> [!SUCCESS]- 答案与提示
> 1. 极限：$P=\prod_{j\in\{0,1\}}D(j)=\varnothing\times\{a,b\}=\varnothing$，所以 $L=\varnothing$；投影 $\lambda_0:\varnothing\to\varnothing$、$\lambda_1:\varnothing\to\{a,b\}$ 都是空函数。检验 $D(u)\circ\lambda_0=\lambda_1$：两边都是从 $\varnothing$ 到 $\{a,b\}$ 的空函数，相等。这与例 4.1.9 的极限 $(D(0),1_{D(0)},D(u))=(\varnothing,1_\varnothing,D(u))$ 一致（这里 $D(0)=\varnothing$，空函数是恒等）。余极限：$C_0=\{(0,x):x\in\varnothing\}\cup\{(1,a),(1,b)\}=\{(1,a),(1,b)\}$；生成配对需要对 $x\in D(0)=\varnothing$，一个也没有，所以 $\sim$ 是相等关系；$L'$ 有两个类 $[(1,a)]$、$[(1,b)]$，$\kappa_0$ 是空函数，$\kappa_1(a)=[(1,a)]$、$\kappa_1(b)=[(1,b)]$。对任意余锥 $q_0,q_1$（$q_0$ 自动是空函数，余锥条件 $q_1\circ D(u)=q_0$ 是空函数之间的等式，自动成立），$h([(1,y)])=q_1(y)$ 给出唯一分解；这与例 4.1.9 的余极限 $(D(1),D(u),1_{D(1)})=(\{a,b\},D(u),1)$ 同构。
> 2. 极限：$P=A\times B$ 有 $2\cdot3=6$ 个元素 $(x_0,x_1)$，条件对 $f$ 与 $g$ 分别是 $f(x_0)=x_1$ 与 $g(x_0)=x_1$。$x_0=0$ 时要 $x_1=f(0)=0$ 且 $x_1=g(0)=1$，矛盾；$x_0=1$ 时要 $x_1=1$ 且 $x_1=2$，矛盾。所以 $L=\varnothing$，投影都是空函数。余极限：$C_0=\{(0,0),(0,1),(1,0),(1,1),(1,2)\}$（共 5 个元素）。生成配对：
>    - 由 $f$：$(0,0)\sim(1,0)$，$(0,1)\sim(1,1)$；
>    - 由 $g$：$(0,0)\sim(1,1)$，$(0,1)\sim(1,2)$。
>
>    于是 $(0,0)\sim(1,0)$、$(0,0)\sim(1,1)\sim(0,1)$、$(0,1)\sim(1,2)$，传递得五个元素全在同一个等价类中；$L'$ 是单点集，$\kappa_0,\kappa_1$ 都送到唯一的类。这与 4.4 节“$f,g$ 的余等化子是单点集”一致。
> 3. (a) $\mathcal J=\varnothing$：$P$ 是空指标集的乘积，即从 $\varnothing$ 到 $\varnothing$ 的函数集合 $\{\varnothing\}$（空函数），条件“对每条 $u$”真空成立，所以 $L=\{\varnothing\}$，投影为空族，正是单点集终止对象。$C_0=\varnothing$，$\mathcal P(\varnothing\times\varnothing)=\{\varnothing\}$，唯一的等价关系是空关系，商集 $L'=\varnothing$，正是空集初始对象。(b) $\mathcal J$ 只有一个对象 $\star$ 与 $1_\star$：$P=D(\star)$，条件对 $u=1_\star$ 是 $D(1_\star)(x)=x$，即 $1_{D(\star)}(x)=x$，自动成立，所以 $L=D(\star)$，投影 $\lambda_\star=1_{D(\star)}$。$C_0=\{(\star,x):x\in D(\star)\}$，生成配对只有 $(\iota_\star(x),\iota_\star(1_{D(\star)}(x)))=(\iota_\star(x),\iota_\star(x))$，相等关系已经包含它们，故 $\sim$ 是相等关系；$L'$ 的元素是等价类 $[(\star,x)]$，不是 $D(\star)$ 的元素本身，所以 $L'$ 与 $D(\star)$ 不是字面相等，而是由双射 $\kappa_\star:x\mapsto[(\star,x)]$ 给出同构 $L'\cong D(\star)$。
> 4. 错在把“构造所有可能元组的集合”与“断言这个集合非空”混为一谈。公理分离只从 $(\bigcup_jD(j))^{\mathrm{Ob}(\mathcal J)}$（更准确地从 $\mathcal P(\mathrm{Ob}(\mathcal J)\times\bigcup_jD(j))$）中取出满足“每个坐标属于 $D(j)$”的函数；这不需要从每个 $D(j)$ 中指定一个元素。只有当我们想断言“若每个 $D(j)$ 非空，则至少存在一个这样的元组”时才需要选择公理；本定理不假设乘积非空，也不使用非空性。若某个 $D(j_0)=\varnothing$，则不存在函数 $x$ 能满足 $x(j_0)\in\varnothing$，于是 $P=\varnothing$、$L=\varnothing$；此时从非空集合 $C$ 到 $L$ 没有函数，所以从非空 $C$ 出发的锥根本不存在（因为锥要求有 $p_{j_0}:C\to D(j_0)=\varnothing$），泛性质中的“对每个锥”条件真空成立；若 $C=\varnothing$，则每个 $j$ 上的腿 $p_j:\varnothing\to D(j)$ 只能是唯一的空函数，它们自动满足锥条件，因此以 $\varnothing$ 为顶点的锥只有一个；而 $h:\varnothing\to L=\varnothing$ 也只有唯一的空函数，它满足 $\lambda_j\circ h=p_j$ 对所有 $j$ 成立。证明不需要任何调整。
> 5. 极限：$P=X$（只有一个对象，元组就是一个 $x\in X$），条件对 $s$ 是 $f(x)=x$，所以 $L=\{x\in X:f(x)=x\}$ 配上包含映射 $\lambda_\star:L\hookrightarrow X$。对任意锥 $(C,p)$，即函数 $p:C\to X$ 满足 $f\circ p=p$，每个 $p(c)$ 都是 $f$ 的不动点，所以 $p$ 的值落在 $L$ 中，定义 $h(c)=p(c)$ 得到唯一函数 $h:C\to L$ 使包含 $\circ h=p$。余极限：按公式 $C_0=\{(\star,x):x\in X\}$，生成配对为 $(\iota_\star(f(x)),\iota_\star(x))$，所以 $\sim$ 是由 $f(x)\sim x$ 生成的最小等价关系；$L'=C_0/{\sim}=\{[(\star,x)]:x\in X\}$，$\kappa_\star(x)=[\iota_\star(x)]=[(\star,x)]$。$L'$ 不是字面上的 $D(\star)=X$（元素是等价类而不是 $x$ 本身）；由于 $f\circ f=f$，映射 $[(\star,x)]\mapsto f(x)$ 给出同构 $L'\cong\operatorname{Fix}(f)=\{x\in X:f(x)=x\}$，其逆把不动点 $z$ 送到 $[(\star,z)]$（一般情形 $L'$ 与 $D(\star)=X$ 不必同构，只有 $f=1_X$ 时 $\kappa_\star$ 才是同构 $L'\cong D(\star)$）。对任意余锥，即函数 $q:X\to C$ 满足 $q\circ f=q$，$q$ 在生成配对两端取值相同，所以 $R_q$ 包含 $\sim$，$h([(\star,x)])=q(x)$ 给出唯一分解。
