# 11.1 开集格是 Heyting 代数；点集空间与无点拓扑

小朋友，前面我们一直把开集当成“空间的结构”：一个集合 $X$ 挑出一族子集 $\tau$，叫开集，满足拓扑公理。今天换一副眼镜：把一个空间的所有开集放在一起，不问每个开集里有哪些点，只问这些开集之间怎样包含、怎样并、怎样交。你会看到，这一族开集自己变成了一个代数对象——一个 **Heyting 代数**。它既有“且”“或”，又有一种带直觉主义味道的“蕴含”和“否定”。

这一节做三件事：第一，把开集格里的任意并、任意交、内部写清楚；第二，定义 $U\Rightarrow V$ 并验证 Heyting 代数的伴随关系；第三，比较“先有底集上的点”的点集视角与“先有开集格”的无点视角。

## 开集格：并是并，交要取内部

设 $(X,\tau)$ 是拓扑空间。$\tau$ 按包含关系 $\subseteq$ 排成一个偏序集：$U\le V$ 就是 $U\subseteq V$。

**定义 11.1.1（开集格中的任意并与任意交）**  
设 $\mathcal S\subseteq\tau$ 是一族开集。规定
$$
\textcolor{blue}{\bigvee_{U\in\mathcal S}U}:=\bigcup_{U\in\mathcal S}U,\qquad
\textcolor{blue}{\bigwedge_{U\in\mathcal S}U}:=\mathrm{Int}\Big(\bigcap_{U\in\mathcal S}U\Big),
$$
其中 $\mathrm{Int}(S)$ 是 $S$ 的内部，即包含在 $S$ 中的最大开集：
$$
\mathrm{Int}(S):=\bigcup\{W\in\tau: W\subseteq S\}.
$$
约定空族的交 $\bigcap_{U\in\varnothing}U=X$，空族的并 $\bigcup_{U\in\varnothing}U=\varnothing$；于是 $\bigvee\varnothing=\varnothing$，$\bigwedge\varnothing=\mathrm{Int}(X)=X$。

先检查这些公式真的给出最小上界与最大下界。

- **任意并**：由拓扑公理，任意多个开集的并 $\bigcup_{U\in\mathcal S}U$ 仍是开集；每个 $U\in\mathcal S$ 都包含于它；若开集 $W$ 包含所有 $U\in\mathcal S$，则 $W$ 包含它们的并。所以并确实是 $\mathcal S$ 的最小上界。
- **任意交**：令 $W_0=\mathrm{Int}(\bigcap_{U\in\mathcal S}U)$。按定义 $W_0$ 是开集，且 $W_0\subseteq\bigcap_{U\in\mathcal S}U$，所以 $W_0\subseteq U$ 对每个 $U\in\mathcal S$ 成立。反过来，若开集 $W\subseteq U$ 对所有 $U\in\mathcal S$ 成立，则 $W\subseteq\bigcap_{U\in\mathcal S}U$；因为 $W$ 是包含在该交中的开集，而 $\mathrm{Int}$ 是最大的这种开集，所以 $W\subseteq W_0$。因此 $W_0$ 是最大下界。

为什么交要取内部？因为开集对任意交不一定封闭。在 $\mathbb R$ 的通常拓扑里，每个 $(-1/n,1/n)$ 都是开集（$n=1,2,\dots$），但
$$
\bigcap_{n\ge1}\Big(-\frac1n,\frac1n\Big)=\{0\}
$$
不是开集。它的内部是空集，所以这族开集在 $\tau$ 中的最大下界是 $\varnothing$。这一步只用到“并、交、内部”的集合论定义，不需要选择公理；内部定义里“所有包含在 $S$ 中的开集”是一个由分离公理得到的集合，取这族开集的并也不需要挑选代表。

所以 $(\tau,\subseteq)$ 是一个完备格：每个子集族都有最小上界与最大下界，最大元是 $X$，最小元是 $\varnothing$。

## 开集格里的蕴含与否定

在经典集合论里，$A\Rightarrow B$ 可以写成 $\neg A\vee B$，而 $\neg A$ 就是补集 $X\setminus A$。可是对于开集 $U$，补集 $X\setminus U$ 通常不是开集，不能直接住进 $\tau$。补救办法是：把“$U$ 不成立”解释为“与 $U$ 不相交的最大开区域”。

**定义 11.1.2（Heyting 蕴含与伪补）**  
对开集 $U,V\in\tau$，定义
$$
\textcolor{blue}{U\Rightarrow V}:=\mathrm{Int}\big((X\setminus U)\cup V\big),
$$
并定义 $U$ 的**伪补**（pseudo-complement）为
$$
\textcolor{blue}{\neg U}:=U\Rightarrow\varnothing=\mathrm{Int}(X\setminus U).
$$
这里 $X\setminus U$ 是集合补集，$\mathrm{Int}$ 把外面的式子拉回到开集世界里。

$U\Rightarrow V$ 是一个开集。它满足下面的伴随关系；这条关系就是 Heyting 代数里“蕴含”的全部含义。

**定理 11.1.3（蕴含的伴随关系）**  
对任意开集 $U,V,W\in\tau$，有
$$
\textcolor{green}{W\cap U\subseteq V\quad\Longleftrightarrow\quad W\subseteq (U\Rightarrow V)}.
$$

**证明。** 记 $S=(X\setminus U)\cup V$，于是 $U\Rightarrow V=\mathrm{Int}(S)$。

($\Rightarrow$) 设 $W\cap U\subseteq V$。要证 $W\subseteq\mathrm{Int}(S)$。任取 $x\in W$。这里要分两种情况：$x\in U$，或者 $x\notin U$。这是排中律的一次使用，记入附录 B 的账本。

- 若 $x\in U$，则由 $x\in W$ 得 $x\in W\cap U\subseteq V\subseteq S$；
- 若 $x\notin U$，则 $x\in X\setminus U\subseteq S$。

两种情况下都有 $x\in S$，所以 $W\subseteq S$。因为 $W$ 是开集，而 $\mathrm{Int}(S)$ 是包含在 $S$ 中的最大开集，所以 $W\subseteq\mathrm{Int}(S)=U\Rightarrow V$。

($\Leftarrow$) 设 $W\subseteq U\Rightarrow V$。任取 $x\in W\cap U$。由 $W\subseteq\mathrm{Int}(S)\subseteq S$ 得 $x\in S=(X\setminus U)\cup V$；又 $x\in U$，所以 $x\notin X\setminus U$。一个点属于并集而不属于前一部分，就只能属于后一部分，故 $x\in V$。于是 $W\cap U\subseteq V$。

注意反向的证明没有用排中律：它只用了“$x\in A\cup B$ 且 $x\notin A$ 推出 $x\in B$”，这是并集定义直接给的。$\square$

由伴随关系立刻可以得到 Heyting 代数的常用规律（每一条都可以用“取 $W$ 为左边”或伴随的传递性推出）：

1. **最大性**：$U\Rightarrow V$ 是满足 $W\cap U\subseteq V$ 的最大开集 $W$。因为任何这样的 $W$ 都满足 $W\subseteq U\Rightarrow V$，而 $U\Rightarrow V$ 自己满足 $(U\Rightarrow V)\cap U\subseteq V$（在伴随关系里取 $W=U\Rightarrow V$）。
2. **肯定前件**：$(U\Rightarrow V)\cap U\subseteq V$。
3. **自蕴含**：$U\Rightarrow U=X$。因为 $X\cap U=U\subseteq U$，由伴随关系（取 $W=X$）得 $X\subseteq U\Rightarrow U$，而 $U\Rightarrow U\subseteq X$，故相等。
4. **伪补是最大不交开集**：对任意开集 $W$，
   $$
   W\cap U=\varnothing\quad\Longleftrightarrow\quad W\subseteq\neg U.
   $$
   这是伴随关系取 $V=\varnothing$ 的情形。因此 $\neg U$ 是与 $U$ 不相交的最大开集，$U\cap\neg U=\varnothing$。
5. **双重否定引入**：$U\subseteq\neg\neg U$。因为由 $U\cap\neg U=\varnothing$ 和上一条（把 $W$ 取为 $U$），得到 $U\subseteq\neg(\neg U)=\neg\neg U$。
6. **分配律的一个例子**：
   $$
   U\Rightarrow(V\cap W)=(U\Rightarrow V)\cap(U\Rightarrow W).
   $$
   验证如下：对任意开集 $T$，
   $$
   \begin{aligned}
   T\subseteq U\Rightarrow(V\cap W)
   &\iff T\cap U\subseteq V\cap W\\
   &\iff (T\cap U\subseteq V)\ \text{且}\ (T\cap U\subseteq W)\\
   &\iff (T\subseteq U\Rightarrow V)\ \text{且}\ (T\subseteq U\Rightarrow W)\\
   &\iff T\subseteq (U\Rightarrow V)\cap(U\Rightarrow W).
   \end{aligned}
   $$
   分别取 $T$ 为等式左边和右边，就由反对称性得到两边相等。

现在可以正式说：开集格 $(\tau,\cup,\cap,\Rightarrow,\varnothing,X)$ 是一个 **Heyting 代数**。这里“Heyting 代数”指一个有最大元、最小元、有限并、有限交的偏序集，并且对每个 $U$ 都有一个右伴随映射 $V\mapsto(U\Rightarrow V)$ 满足上面的伴随关系。开集格还是完备的：任意并、任意交都有。11.2 会看到，它的“有限交分配任意并”正是框架条件的来源。

## 补集的经典味道，与经典逻辑的失效

集合补集 $X\setminus U$ 当然存在；问题只是它不一定属于 $\tau$。在开集格内部，真正扮演“否定”角色的是伪补 $\neg U=\mathrm{Int}(X\setminus U)$，它一般比 $X\setminus U$ 小。例如在 $\mathbb R$ 的通常拓扑中：

- 取 $U=(-1,0)\cup(0,1)$。它是开集。补集是 $X\setminus U=(-\infty,-1]\cup\{0\}\cup[1,\infty)$，内部为
  $$
  \neg U=(-\infty,-1)\cup(1,\infty).
  $$
  而
  $$
  \neg\neg U=\mathrm{Int}\big(X\setminus \neg U\big)=\mathrm{Int}([-1,1])=(-1,1)\ne U.
  $$
  双重否定把中间那个洞 $\{0\}$ 填上了，却没有把端点 $-1,1$ 填进去，所以只得到 $U$ 的“正则化” $(-1,1)$。
- 对这个 $U$，
  $$
  U\cup\neg U=(-\infty,-1)\cup(-1,0)\cup(0,1)\cup(1,\infty)=\mathbb R\setminus\{-1,0,1\},
  $$
  并不等于全集 $\mathbb R$。这就是 Heyting 代数不满足排中律的具体样子：$U\vee\neg U\ne\top$。

> [!IMPORTANT] 这不是在推翻排中律
> 上面所有计算都是在外部经典 ZFC 里做的。结论是“开集格这个 Heyting 代数里的元素 $U$ 满足 $U\vee\neg U\ne X$”。这并不表示外部世界有某个命题既真又假；它只说明：当我们把“开集”当作命题的“真值”时，这些真值不只有 $0$ 和 $1$ 两个，而是一大片区域，所以经典的两值逻辑不再是内部逻辑。内部逻辑是直觉主义的，外部证明仍可以用排中律。

从构造性角度看，这里有两笔账要记：

- **排中律（LEM）**：定理 11.1.3 的 ($\Rightarrow$) 方向对 $x\in U$ 与否作了二选一；没有这一步，就不能从“$x\in W$ 且 $W\cap U\subseteq V$”直接推出“$x\in (X\setminus U)\cup V$”。
- **选择公理（AC）**：没有用到。任意并、任意交、内部都是集合论的直接定义，不需要从一族非空集合里挑元素。

在 CIC 构造工坊里，如果把一个 Heyting 代数作为“带 $\wedge,\vee,\Rightarrow,\bot,\top$ 运算并附公理的 record”给出，那么 Heyting 代数的代数等式可以在内部逐条验证；但从“底集 $X$、子集族 $\tau$、内部定义”出发去构造完备性和任意并，会涉及幂集和 $\mathrm{Prop}$ 的不可判定成员关系，不能把上面的经典证明原样搬进去。这也是为什么后面要单独把框架作为代数结构拿出来（11.2），并在 11.6 回到 Bishop 风格的度量构造。

## 补集结构只在“开闭集”上才回来

什么时候 $U$ 的集合补集 $X\setminus U$ 也是开集？这正是 $U$ **既开又闭**（clopen）的时候。记 $U$ 是 clopen，则 $X\setminus U\in\tau$，而且 $U$ 与 $X\setminus U$ 不交、并为 $X$，所以 $X\setminus U$ 就是 Heyting 代数中的 $\neg U$。反过来，若 $\neg U$ 恰好是集合补集 $X\setminus U$，那 $\neg U$ 作为开集也就是 $X\setminus U$，于是 $U$ 是 clopen。

例如离散空间 $X$ 的每个子集都既是开集又是闭集，所以 $\tau=\mathcal P(X)$ 是一个布尔代数：$U\cup\neg U=X$、$\neg\neg U=U$ 对每个开集都成立。一般的拓扑空间里，clopen 集合只是开集的一部分；在连通空间 $\mathbb R$ 中，clopen 集合只有 $\varnothing$ 与 $\mathbb R$，远远不够给每个开集当补集。

反过来，若 $\tau$ 是布尔代数，即对每个开集 $U$ 都有 $U\cup\neg U=X$ 且 $U\cap\neg U=\varnothing$，那么 $\neg U$ 就恰好是集合补集 $X\setminus U$；而 $\neg U$ 是开集，所以 $U$ 是闭集。于是：

$$
\textcolor{green}{\tau\text{ 是布尔代数}\iff \text{每个开集都闭（即每个开集都是 clopen）}.}
$$

这条等价关系把“经典逻辑”与“拓扑空间的零散程度”连在了一起：越零散（越接近离散），开集格越布尔；越连通、越“黏”，Heyting 逻辑与经典逻辑的差别越明显。

## 点集视角与无点视角

到现在为止，我们都是从底集 $X$ 出发的：先有集合 $X$，再指定哪些子集是开集。这叫**点集视角**。但开集格本身已经携带了很多信息：一个点 $x\in X$ 可以用“它落在哪些开集里”来记录。对每个 $x\in X$，定义
$$
\textcolor{blue}{p_x}:\tau\longrightarrow\mathbf 2,\qquad
p_x(U)=
\begin{cases}
1,&x\in U,\\
0,&x\notin U,
\end{cases}
\qquad \mathbf 2=\{0<1\}.
$$
这个 $p_x$ 满足：

- $p_x(X)=1$，$p_x(\varnothing)=0$；
- $p_x(U\cap V)=1\iff x\in U\cap V\iff (p_x(U)=1\text{ 且 }p_x(V)=1)$，即在 $\mathbf 2$ 中 $p_x(U\cap V)=p_x(U)\wedge p_x(V)$；
- 对任意一族开集 $(U_i)$，$p_x(\bigcup_i U_i)=1\iff x\in\bigcup_i U_i\iff$ 存在 $i$ 使 $x\in U_i\iff \bigvee_i p_x(U_i)=1$。这里“存在 $i$”正是并集定义本身，**不需要选择公理**去挑出一个 $i$。

所以 $p_x$ 保持任意并与有限交，是框架同态（11.2 会给它正式名字）。反过来，一个保持任意并与有限交的映射 $p:\tau\to\mathbf 2$ 的“真值集合” $F=\{U\in\tau:p(U)=1\}$ 满足：$X\in F$，$\varnothing\notin F$，对有限交封闭，并且对任意并“若并属于 $F$，则至少有一个成员属于 $F$”。这就是一个**完全素滤子**。于是“点”可以被翻译成“开集格到 $\mathbf 2$ 的同态”，不先假设底集。

这两个视角的差别，用一个只有两个点的空间就能看清。取 $X=\{a,b\}$，令拓扑为 $\tau=\{\varnothing,X\}$（平凡拓扑）。它有两个点 $a,b$，但
$$
p_a(\varnothing)=p_b(\varnothing)=0,\qquad p_a(X)=p_b(X)=1,
$$
所以 $p_a=p_b$。只看开集格 $\{\varnothing,X\}$，根本分不出 $a$ 和 $b$：开集格记住的是“拓扑”，不是底集的全部。若 $X$ 是 $T_0$ 空间，任意两个不同的点都能被某个开集分开，这时 $p_a\ne p_b$；但即便是 $T_0$ 空间，也不一定每个“开集格到 $\mathbf 2$ 的同态”都来自一个真实的点（这样的空间叫不 sober）。

| 视角 | 空间是什么 | 点是什么 | 逻辑背景 |
| --- | --- | --- | --- |
| 点集视角 | 集合 $X$ 加开集族 $\tau$ | 底集里的元素 $x\in X$ | 外部 ZFC，经典逻辑 |
| 无点视角 | 开集格 $\tau$（或抽象框架 $L$） | 保持并、有限交的映射 $L\to\mathbf 2$，或完全素滤子 | 内部直觉主义逻辑 |

> [!NOTE] “无点”不是“禁止有点”
> 无点拓扑（point-free topology）不是宣布点不存在，而是不把“底集上的点”当作空间定义的一部分。点是从框架出发的探针：每条探针就是一个框架同态 $L\to\mathbf 2$。有的框架探针很多（如离散空间），有的探针很少，有的框架甚至一支探针也没有（11.2 会给出例子）。好处是：开集之间的并、交、蕴含本身就是主要研究对象，很多结论可以在构造性逻辑里做；代价是：遇到“直观上的点”时，要重新检查它是不是框架的点、够不够用。

下一节，我们就正式把这一套“用开集格当空间”的说法提炼成框架与位域，并把点、开集和连续映射的对应算清楚。

## 动手试试

1. 在 $\mathbb R$ 的通常拓扑中，取 $U=(0,1)$、$V=(1,2)$。计算 $U\Rightarrow V$、$\neg U$、$\neg\neg U$、$U\cup\neg U$，并说明 $U\Rightarrow V$ 正好是满足“$W\cap U\subseteq V$”的最大开集 $W$。
2. 不看书上的推导，证明：对任意开集 $W,U$，
   $$
   W\subseteq\neg U\quad\Longleftrightarrow\quad W\cap U=\varnothing.
   $$
   由此说明 $U\subseteq\neg\neg U$，并举例说明 $\neg\neg U=U$ 不一定成立。
3. 判断对错并说明理由：
   (a) 任意拓扑空间的开集格都是 Heyting 代数，但不一定满足 $U\cup\neg U=X$ 对所有开集 $U$ 成立；
   (b) 若一个拓扑空间的开集格中 $\neg\neg U=U$ 对所有开集 $U$ 成立，那么每个开集都闭；
   (c) 定理 11.1.3 的正向证明用到了排中律，反向没用；
   (d) 在 $\mathbb R$ 的通常拓扑里，可以用开集 $U=(0,1)$ 说明 $U\cup\neg U=\mathbb R$。
4. 设 $S=\{0,1\}$ 配拓扑 $\tau=\{\varnothing,\{0\},S\}$（Sierpiński 空间）。
   (1) 写出点 $0$ 与点 $1$ 给出的函数 $p_0,p_1:\tau\to\mathbf 2$；
   (2) 验证 $p_0,p_1$ 都保持任意并与有限交；
   (3) 如果把底集换成 $\{a,b\}$ 配平凡拓扑 $\{\varnothing,\{a,b\}\}$，$p_a,p_b$ 还不同吗？这说明开集格能记住什么、记不住什么？

> [!SUCCESS]- 答案与提示
> 1. $X\setminus U=(-\infty,0]\cup[1,\infty)$。与 $V=(1,2)$ 并起来得 $(-\infty,0]\cup(1,\infty)$，其内部是 $(-\infty,0)\cup(1,\infty)$，所以 $U\Rightarrow V=(-\infty,0)\cup(1,\infty)$。又 $X\setminus U=(-\infty,0]\cup[1,\infty)$，内部为 $(-\infty,0)\cup(1,\infty)$，所以 $\neg U=(-\infty,0)\cup(1,\infty)$（与 $U\Rightarrow V$ 相同，因为 $V$ 与 $U$ 不相交）。再取补集：$X\setminus\neg U=[0,1]$，内部为 $(0,1)$，所以 $\neg\neg U=(0,1)=U$。最后 $U\cup\neg U=(0,1)\cup(-\infty,0)\cup(1,\infty)=\mathbb R\setminus\{0,1\}\ne\mathbb R$。至于最大性：若 $W$ 开且 $W\cap(0,1)\subseteq(1,2)$，左边落在 $(0,1)$ 而右边与 $(0,1)$ 不交，所以 $W\cap(0,1)=\varnothing$；与 $(0,1)$ 不交的最大开集是 $\mathrm{Int}(\mathbb R\setminus(0,1))=(-\infty,0)\cup(1,\infty)$，正是 $U\Rightarrow V$。
> 2. 把定理 11.1.3 的 $V$ 取为 $\varnothing$：$W\cap U\subseteq\varnothing$ 等价于 $W\subseteq(U\Rightarrow\varnothing)=\neg U$；而 $W\cap U\subseteq\varnothing$ 就是 $W\cap U=\varnothing$，所以 $W\subseteq\neg U\iff W\cap U=\varnothing$。取 $W=U$ 得 $U\cap\neg U=\varnothing$；再把这条等价关系里的 $U$ 换成 $\neg U$、$W$ 取为 $U$，由 $U\cap\neg U=\varnothing$ 得 $U\subseteq\neg(\neg U)=\neg\neg U$。反例：在 $\mathbb R$ 中取 $U=(-1,0)\cup(0,1)$，前面算得 $\neg\neg U=(-1,1)\ne U$。
> 3. (a) 错。任意拓扑空间的开集格确实是 Heyting 代数，但 $U\cup\neg U=X$ 不一定成立，例如第1题的 $U=(0,1)$ 有 $U\cup\neg U=\mathbb R\setminus\{0,1\}$。(b) 对。若 $\neg\neg U=U$ 对所有开集 $U$ 成立，对任意开集 $U$，令 $W=U\cup\neg U$。它的伪补是 $\neg W=\neg U\cap\neg\neg U=\neg U\cap U=\varnothing$，所以 $\neg\neg W=\neg\varnothing=X$。由假设 $\neg\neg W=W$，故 $U\cup\neg U=X$。又 $U\cap\neg U=\varnothing$，所以 $\neg U$ 正是集合补集 $X\setminus U$，它是开集，故 $U$ 闭。(c) 对。正向对 $x\in W$ 分了 $x\in U$ 与 $x\notin U$ 两种情况，用了排中律；反向只用并集定义与内部的最大性，没有用排中律。(d) 错。$U=(0,1)$ 时 $\neg U=(-\infty,0)\cup(1,\infty)$，$U\cup\neg U=\mathbb R\setminus\{0,1\}$，少了两个端点。
> 4. (1) 记 $a=\{0\}$。$\tau=\{\varnothing,a,S\}$。点 $0$ 在 $\{0\}$ 里，所以 $p_0(\varnothing)=0,p_0(a)=1,p_0(S)=1$；点 $1$ 不在 $\{0\}$ 里，所以 $p_1(\varnothing)=0,p_1(a)=0,p_1(S)=1$。(2) 任意并：对 $p_0$，并含 $0$ 当且仅当某个成员含 $0$，故保持任意并；对 $p_1$，只有并等于 $S$ 时 $p_1$ 值为 $1$，此时并集必含 $1$，而开集族里含 $1$ 的只有 $S$ 本身，所以某个成员是 $S$，其 $p_1$ 值为 $1$。有限交：逐项检查 $\varnothing$ 与 $a$ 的交、$a$ 与 $S$ 的交即可，$p_0,p_1$ 都保持。(3) 平凡拓扑下 $p_a(\varnothing)=p_b(\varnothing)=0$、$p_a(X)=p_b(X)=1$，两者相同。开集格只记得“哪些开集存在”以及它们的包含关系；它记不住在每一个开集内部，被同样开集族包围的点之间的区别。
