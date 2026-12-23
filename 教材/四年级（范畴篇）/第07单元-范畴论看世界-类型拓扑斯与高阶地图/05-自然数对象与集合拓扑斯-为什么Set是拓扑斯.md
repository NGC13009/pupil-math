# 7.5 自然数对象与集合拓扑斯：为什么 $\mathbf{Set}$ 是拓扑斯

小朋友，7.4 节把初等拓扑斯的公理摆上了桌：有限极限、指数对象、子对象分类子。现在轮到最熟悉的例子 $\mathbf{Set}$ 交卷：它满足这三条吗？答案是肯定的；而且 $\mathbf{Set}$ 还带有一个额外的**自然数对象**（它把一年级学过的“从 $0$ 出发不断加一”翻译成泛性质）。初等拓扑斯公理已经保证幂对象存在，在 7.4 节写成 $P(A)=\Omega^A$；在 $\mathbf{Set}$ 里，它的幂对象具体由幂集 $\mathcal P(A)$ 给出——这是具体计算，不是额外公理。注意此处的 $\mathcal P(A)$ 是集合的幂集，不是第 2、6 单元出现过的函子 $\mathcal P$ 或 $\mathcal P_+$。也正因为 $\mathbf{Set}$ 的子对象格就是幂集，它还是个**布尔拓扑斯**——内部逻辑满足排中律与双重否定消去。

不过交卷前要把账摊开：$\mathbf{Set}$ 是大范畴，它的三条公理是在外部 ZFC 中逐条验证的；特征函数、补集、布尔性用了排中律，但整套验证不需要选择公理。做完这一节，你就有了一个“货真价实的拓扑斯”可以对照 7.6 节的非布尔预层拓扑斯。

## 自然数对象

**定义 7.5.1（自然数对象，natural numbers object，NNO）**  
设范畴 $\mathcal C$ 有终止对象 $1$。一个**自然数对象**是一个三元组 $(N,0:1\to N,s:N\to N)$，其中 $0$ 与 $s$ 是箭头（$0$ 不是零对象，只是一个箭头名），满足：对任意对象 $A$ 与任意箭头 $a:1\to A$、$f:A\to A$，存在唯一箭头 $h:N\to A$ 使
$$\textcolor{blue}{h\circ0=a,\qquad h\circ s=f\circ h.}$$
这就是把“$N$ 由 $0$ 开始、每次作用 $s$ 唯一生成”写成泛性质；$h$ 叫由 $a,f$ 定义的**递归箭头**。

> [!NOTE] NNO 是额外结构
> 初等拓扑斯的三条公理不保证 NNO 存在。有限集范畴 $\mathbf{FinSet}$ 满足三条公理（见练习第 2 题），却不可能有自然数对象。因此“NNO”是加在拓扑斯上的又一层结构；在有 NNO 的拓扑斯里，才有一套内部自然数算术。

**命题 7.5.2（$\mathbf{Set}$ 中 $\mathbb N$ 是自然数对象）**  
令 $\mathbb N=\{0,1,2,\ldots\}$，令 $0:1\to\mathbb N$ 为 $0(*)=0$，后继 $s:\mathbb N\to\mathbb N$ 为 $s(n)=n+1$。则 $(\mathbb N,0,s)$ 是 $\mathbf{Set}$ 中的自然数对象。

**证明。** 给定集合 $A$、映射 $a:1\to A$ 与函数 $f:A\to A$。把 $a$ 对应的元素记作 $a_0:=a(*)\in A$。由一年级学过的皮亚诺公理与递归定理，存在唯一函数 $h:\mathbb N\to A$ 满足
$$h(0)=a_0,\qquad h(n+1)=f(h(n))\quad(n\in\mathbb N).$$
存在性就是原始递归定义；唯一性可直接用归纳法再证一遍：若 $h,h'$ 都满足，$h(0)=a_0=h'(0)$；若 $h(n)=h'(n)$，则
$$h(n+1)=f(h(n))=f(h'(n))=h'(n+1),$$
故对一切 $n$ 有 $h(n)=h'(n)$，由函数外延性 $h=h'$。把两条等式写成态射等式就是
$$(h\circ0)(*)=h(0)=a_0=a(*),\qquad (h\circ s)(n)=h(n+1)=f(h(n))=(f\circ h)(n).$$
所以 $h\circ0=a$ 且 $h\circ s=f\circ h$。存在唯一性都成立。这里只用自然数的递归与归纳，没有用选择公理；$\mathbb N$ 来自一年级，不是在本节临时“造”出来的。$\square$

这个泛性质就是**内部递归定理**的范畴版本：在任何对象 $A$ 上，由初值 $a$ 与一步变换 $f$ 给出的序列，都唯一地由 $N$ 递归得到。在带有幂对象的拓扑斯中，NNO 足以用来定义内部加法、乘法并推出归纳原理；本册只使用上述泛性质，不展开把这些构造形式化为完整的一阶皮亚诺算术，也不声称已完成其内部证明。

**命题 7.5.3（NNO 唯一到唯一同构）**  
若 $(N,0,s)$ 与 $(N',0',s')$ 都是自然数对象，则存在唯一同构 $\varphi:N\to N'$ 使
$$\varphi\circ0=0',\qquad \varphi\circ s=s'\circ\varphi.$$

**证明。** 把 $N$ 的递归性质用在 $N'$（取 $A=N'$、$a=0'$、$f=s'$）得唯一 $h:N\to N'$，满足 $h\circ0=0'$、$h\circ s=s'\circ h$。再把 $N'$ 的递归性质用在 $N$（取 $A=N$、$a=0$、$f=s$）得唯一 $k:N'\to N$，满足 $k\circ0'=0$、$k\circ s'=s\circ k$。于是 $k\circ h:N\to N$ 满足
$$(k\circ h)\circ0=k\circ0'=0,\qquad (k\circ h)\circ s=k\circ s'\circ h=s\circ(k\circ h).$$
而 $1_N:N\to N$ 也满足这两条（$1_N\circ0=0$、$1_N\circ s=s\circ1_N=s$）；由 $N$ 的递归性质（取 $A=N$、$a=0$、$f=s$）中解的唯一性，$k\circ h=1_N$。对称地用 $N'$ 的递归性质得 $h\circ k=1_{N'}$。所以 $h$ 是同构。若 $\varphi:N\to N'$ 也满足 $\varphi\circ0=0'$、$\varphi\circ s=s'\circ\varphi$，则 $\varphi$ 与 $h$ 都是 $N$ 的递归性质在 $A=N'$、$a=0'$、$f=s'$ 下的解，故 $\varphi=h$，唯一。$\square$

## 集合中的幂对象

现在验证幂集 $\mathcal P(A)$ 连同定理中的双射 $\Phi_{X,A}$ 确实是 7.4 节定义 7.4.2 意义下的幂对象（即给出自然双射 $\varphi_{X,A}$ 的具体形式）。直观上，映射 $f:X\to\mathcal P(A)$ 把每个 $x$ 变成一个子集 $f(x)\subseteq A$，于是 $x$ 与 $a$ 配成一对的条件就是 $a\in f(x)$；这样得到 $X\times A$ 的一个子集。

**定理 7.5.4（$\mathbf{Set}$ 中 $\mathcal P(A)$ 是幂对象）**  
对集合 $A$，令 $\mathcal P(A)$ 为 $A$ 的全部子集组成的集合。对每个集合 $X$，映射
$$\Phi_{X,A}:\mathrm{Hom}_{\mathbf{Set}}(X,\mathcal P(A))\longrightarrow\mathrm{Sub}_{\mathbf{Set}}(X\times A),\qquad
f\longmapsto\bigl[\{(x,a)\in X\times A:a\in f(x)\}\subseteq X\times A\bigr]$$
（右边把子集按例 7.3.2 看作子对象）是双射，并且对 $X$ 自然。其逆为：若子对象由子集 $R\subseteq X\times A$ 表示，则
$$\Psi_{X,A}(R):X\to\mathcal P(A),\qquad x\longmapsto\{a\in A:(x,a)\in R\}.$$

**证明。** 先证映射定义合理。给定 $f:X\to\mathcal P(A)$，集合 $R_f:=\{(x,a)\in X\times A:a\in f(x)\}$ 由分离公理得到；若换一个与 $R_f$ 同像的单态射代表，子对象类不变，所以 $\Phi_{X,A}$ 良定义。给定 $R\subseteq X\times A$，对每个 $x\in X$，$\{a\in A:(x,a)\in R\}$ 是 $A$ 的子集（分离公理），所以 $\Psi_{X,A}(R)$ 是函数 $X\to\mathcal P(A)$。

双向验证：对 $f:X\to\mathcal P(A)$，任取 $x\in X$，
$$\Psi_{X,A}(\Phi_{X,A}(f))(x)=\{a\in A:a\in f(x)\}=f(x)$$
（最后一个等号是集合外延性），故由函数外延性 $\Psi\Phi(f)=f$。反过来对 $R\subseteq X\times A$，任取 $(x,a)\in X\times A$，
$$(x,a)\in R_{\Psi(R)}\iff a\in\{b\in A:(x,b)\in R\}\iff(x,a)\in R,$$
由集合外延性 $R_{\Psi(R)}=R$，所以 $\Phi\Psi(R)=R$。故 $\Phi_{X,A}$ 与 $\Psi_{X,A}$ 互为逆，是双射。  
自然性：设 $u:X'\to X$ 是映射，$f:X\to\mathcal P(A)$。则
$$\Phi_{X',A}(f\circ u)=\{(x',a):a\in f(u(x'))\}=(u\times1_A)^{-1}\bigl(\Phi_{X,A}(f)\bigr),$$
正是将子对象沿 $u\times1_A:X'\times A\to X\times A$ 拉回。所以 $\Phi$ 对 $X$ 自然，$\mathcal P(A)$ 连同一族 $\Phi_{X,A}$ 是幂对象（对照定义 7.4.2，$\Phi_{X,A}$ 正是 $\varphi_{X,A}$ 在 $\mathbf{Set}$ 中的具体形式）。$\square$

$7.4$ 节说过，在拓扑斯中幂对象可写成 $P(A)=\Omega^A$。在 $\mathbf{Set}$ 中 $\Omega=\{0,1\}$，所以 $\Omega^A=\{0,1\}^A$ 是 $A$ 到 $\{0,1\}$ 的全体函数；映射
$$S\longmapsto\chi_S,\qquad \{0,1\}^A\ni g\longmapsto g^{-1}(\{1\})$$
（参见第 3 单元 3.6 节与 7.3 节）给出自然双射 $\mathcal P(A)\cong2^A$。它把“给每个元素指定在不在子集里”与“给每个元素指定真值”对应起来；把每个 $g(a)$ 分“等于 $1$ 还是不等于 $1$”写作 $0$，用的是 $\{0,1\}$ 只有两个元素与外部排中律。于是定理 7.5.4 与 $P(A)=\Omega^A$ 完全吻合。

## 为什么 $\mathbf{Set}$ 是拓扑斯

**定理 7.5.5（$\mathbf{Set}$ 是初等拓扑斯，并且有 NNO）**  
$\mathbf{Set}$ 满足定义 7.4.1 的三条公理：

1. **有限极限**：终止对象是任意单点集 $\{*\}$；二元积是笛卡尔积；拉回与等化子由分离公理构造（第 4 单元 4.6 节证明了 $\mathbf{Set}$ 中所有小图都有极限，构造只用幂集、分离与替换，不用选择公理）。
2. **指数对象**：由例 7.1.5，$B^A:=\mathrm{Hom}_{\mathbf{Set}}(A,B)$ 与 $\mathrm{ev}$、$\Lambda$ 构成指数对象。
3. **子对象分类子**：由定理 7.3.6，$\Omega=\{0,1\}$、$\mathrm{true}(*)=1$ 是子对象分类子。

此外，命题 7.5.2 给出额外的自然数对象 $\mathbb N$；定理 7.5.4 具体算出初等拓扑斯结构已经保证的幂对象由幂集 $\mathcal P(A)$ 给出（不是额外公理）。所以 $\mathbf{Set}$ 是一个有自然数对象的初等拓扑斯。以上验证都是在 ZFC 中逐条进行的，不需要选择公理；指数对象与幂对象中的集合由幂集与分离得到。

**定理 7.5.6（$\mathbf{Set}$ 是布尔拓扑斯）**  
$\mathbf{Set}$ 中每个子对象都有补，因此 $\mathbf{Set}$ 是布尔拓扑斯；其内部逻辑满足排中律与双重否定消去。

**证明。** 由例 7.3.2，$\mathrm{Sub}_{\mathbf{Set}}(X)\cong\mathcal P(X)$。对任意 $S\subseteq X$，补集 $X\setminus S:=\{x\in X:x\notin S\}$ 由分离公理存在。由排中律，对每个 $x\in X$ 有 $x\in S$ 或 $x\notin S$，于是
$$S\cap(X\setminus S)=\varnothing,\qquad S\cup(X\setminus S)=X.$$
所以 $X\setminus S$ 是 $S$ 的补对象；由定义 7.4.7，$\mathbf{Set}$ 是布尔拓扑斯。等价地，命题 7.4.8 与定理 7.4.6 给出 $\neg\neg S=S$ 与 $S\vee\neg S=X$。这一证明用了外部 ZFC 的排中律（用来断定 $x\in S$ 或 $x\notin S$），但没用选择公理。$\square$

## 大小与逻辑账

| 账目 | 在 $\mathbf{Set}$ 的验证里怎样出现 | 说明 |
| --- | --- | --- |
| 大范畴 | 对象类是全体集合组成的真类，不是小范畴 | $\mathbf{Set}$ 是局部小范畴：每对集合间函数集由幂集与分离得到。我们在 ZFC 中逐个对象/逐个结构验证三条拓扑斯公理，没有把全体集合收进一个集合，也没有把需要小范畴的结论无条件套上去 |
| 幂集公理 | 收集全部子集、函数集 $B^A$、幂对象 $\mathcal P(A)$ | 定义 $\mathcal P(X)$、$\mathcal P(A)$ 以及 Hom 集都用到；没有幂集就没有“所有子集/所有函数”的对象 |
| 排中律 LEM | 定义 $\chi_S$ 的分情况、证明 $S\cup(X\setminus S)=X$、$\neg\neg S=S$、双射 $2^A\cong\mathcal P(A)$ 中分 $g(a)=1$ 或 $0$ | 全是外部经典 ZFC 的推理；不用 AC。这同时说明 $\mathbf{Set}$ 的内部逻辑是布尔的 |
| 选择公理 AC | 上述三条公理、NNO、幂对象验证均不用 | 虽然 ZFC 含 AC，但这里的构造都是显式公式；不要因此说“Set 是拓扑斯依赖于 AC” |
| 宇宙假设 | 不用 | 不假设格罗滕迪克宇宙或大基数存在 |
| NNO 是额外结构 | 命题 7.5.2 验证 $\mathbb N$ 是 NNO | 初等拓扑斯三公理不推出 NNO；$\mathbf{FinSet}$ 是反例（练习第 2 题） |

> [!IMPORTANT] “$\mathbf{Set}$ 是布尔拓扑斯”怎么理解
> 这不是说 $\mathbf{Set}$ 的内部逻辑“证明了外部 ZFC”。而是：在外部 ZFC 中，我们验证了 $\mathbf{Set}$ 的子对象格是布尔代数——因为外部 ZFC 有幂集、分离与排中律，每个子集都有补集。内部逻辑是这套结构的代数性质的读法；布尔性来自外部经典元语言对 $\mathbf{Set}$ 的验证，而不是反过来给外部 ZFC 做证明。一般拓扑斯没有这条保证；7.6 节的预层例子就满足直觉主义但不布尔。

## 动手试试

1. 在 $\mathbf{Set}$ 中用自然数对象 $\mathbb N$ 做递归：取 $A=\{0,1,2\}$，$a:1\to A$ 送 $*$ 到 $1$，$f:A\to A$ 定义为 $f(0)=1$、$f(1)=2$、$f(2)=1$。求递归箭头 $h:\mathbb N\to A$ 在 $n=0,1,2,3,4,5$ 处的值，并检查 $h\circ s=f\circ h$。
2. 证明有限集范畴 $\mathbf{FinSet}$ 是初等拓扑斯但没有自然数对象。（提示：直和/积、函数集、$\{0,1\}$ 都是有限的；假设有 NNO，用有限鸽笼原理制造矛盾。）
3. 取 $A=\{0,1\}$、$X=\{x_1,x_2\}$，函数 $f:X\to\mathcal P(A)$ 由 $f(x_1)=\{0\}$、$f(x_2)=\varnothing$ 给出。写出 $R=\Phi_{X,A}(f)\subseteq X\times A$，再用 $\Psi_{X,A}(R)$ 还原 $f$；数一数 $\lvert\mathrm{Hom}(X,\mathcal P(A))\rvert$ 与 $\lvert\mathcal P(X\times A)\rvert$ 是否相等。
4. 证明定理 7.5.4 中的 $\Phi$ 对 $X$ 自然：对任意映射 $u:X'\to X$ 与 $f:X\to\mathcal P(A)$，验证 $\Phi_{X',A}(f\circ u)$ 是 $\Phi_{X,A}(f)$ 沿 $u\times1_A$ 的原像。指出这个双射在哪里用了分离公理与幂集公理。
5. 判断对错并说明理由：  
   (a) $\mathbf{Set}$ 是小范畴；  
   (b) $\mathbf{Set}$ 是初等拓扑斯的验证非用选择公理不可；  
   (c) 每个初等拓扑斯都自动有自然数对象；  
   (d) $\mathbf{Set}$ 是布尔拓扑斯，因为外部 ZFC 中每个子集都有补集；  
   (e) 在拓扑斯中幂对象可以取 $P(A)=\Omega^A$，在 $\mathbf{Set}$ 中它与 $\mathcal P(A)$ 自然同构。

> [!SUCCESS]- 答案与提示
> 1. $h(0)=a_0=1$；之后 $h(n+1)=f(h(n))$，所以 $h(1)=f(1)=2$，$h(2)=f(2)=1$，如此交替：$h(0)=1,h(1)=2,h(2)=1,h(3)=2,h(4)=1,h(5)=2$。验证：$h(s(n))=h(n+1)=f(h(n))$ 对模式 $1\to2\to1$ 成立。
> 2. $\mathbf{FinSet}$ 有有限极限：终止对象 $\{*\}$ 有限，二元积与拉回/等化子作为有限集的子集仍有限；指数对象 $B^A$ 是有限函数集；$\Omega=\{0,1\}$、$\mathrm{true}(*)=1$ 是子对象分类子（7.3 节的验证只涉及有限集也成立）。所以它是初等拓扑斯（还是布尔的）。假设它有 NNO $(N,0,s)$，设 $n=\lvert N\rvert$。取 $A=\{0,1,\ldots,n\}$（$n+1$ 个元素），$a(*)=0$，$f:A\to A$ 为 $f(k)=k+1$（$k<n$）与 $f(n)=n$。递归性质给出 $h:N\to A$ 使 $h(0)=0$、$h(s(k))=f(h(k))$。于是对 $k=0,1,\ldots,n$ 归纳得 $h(s^k(0))=k$（这里 $s^0(0)=0$）。但 $N$ 只有 $n$ 个元素，$n+1$ 个元素 $0,s(0),\ldots,s^n(0)$ 中必有两个相等（有限鸽笼原理）：存在 $0\le i<j\le n$ 使 $s^i(0)=s^j(0)$。两边用 $h$ 作用得 $i=h(s^i(0))=h(s^j(0))=j$，矛盾。所以 $\mathbf{FinSet}$ 没有 NNO。
> 3. $R=\{(x_1,0)\}$（$f(x_2)=\varnothing$ 不给任何 $a$；$0\in\{0\}$ 给 $(x_1,0)$）。还原：$\Psi(R)(x_1)=\{a\in\{0,1\}:(x_1,a)\in R\}=\{0\}=f(x_1)$，$\Psi(R)(x_2)=\{a:(x_2,a)\in\{(x_1,0)\}\}=\varnothing=f(x_2)$。计数：$\lvert\mathrm{Hom}(X,\mathcal P(A))\rvert=\lvert\mathcal P(A)\rvert^{\lvert X\rvert}=4^2=16$；$\lvert\mathcal P(X\times A)\rvert=2^{2\cdot2}=2^4=16$，相等。
> 4. 原像 $(u\times1_A)^{-1}(R_f)=\{(x',a)\in X'\times A:(u(x'),a)\in R_f\}=\{(x',a):a\in f(u(x'))\}=R_{f\circ u}$，这正是 $\Phi_{X',A}(f\circ u)$。分离公理用来从 $X\times A$ 中用公式 $a\in f(x)$ 分出 $R_f$；幂集公理用来保证 $\mathcal P(A)$ 与 $\mathcal P(X\times A)$（以及 Hom 集）是集合，使 $\Phi_{X,A}$ 有集合论目标。
> 5. (a) 错；全体集合组成真类，$\mathbf{Set}$ 是大范畴，但局部小（每个 Hom 是集合）。(b) 错；有限极限、指数对象、分类子、幂对象、NNO 的验证都是显式构造，不用 AC；用的是幂集、分离、替换，以及排中律来讨论子集与补集。(c) 错；三公理不含 NNO；练习第 2 题的 $\mathbf{FinSet}$ 就是反例。(d) 对；定理 7.5.6，补集由分离公理得到，$S\cup(X\setminus S)=X$ 等用外部排中律。(e) 对；命题 7.4.3 给 $P(A)=\Omega^A$，定理 7.5.4 给 $\mathcal P(A)$ 是幂对象，$2^A\cong\mathcal P(A)$ 经由特征函数（7.3 节与第 3 单元 3.6 节）自然给出。
