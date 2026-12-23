# 3.1 Hom 函子：从每个对象发出和收到的箭头

小朋友，上一单元我们认识了“范畴之间的地图”——函子。现在请挑出范畴里的一个对象 $A$，把手电筒照在它身上。

从 $A$ 往外看：对每个对象 $X$，从 $A$ 到 $X$ 有哪些箭头？这些箭头组成集合 $\mathcal C(A,X)$。如果 $X$ 沿着一条箭头 $u:X\to Y$ 变成 $Y$，那么每条 $A\to X$ 都可以接上 $u$，变成一条 $A\to Y$。这一整套“到各处的箭头”随 $u$ 一起移动，就得到一个函子，记作 $h^A$。

反过来，往 $A$ 里看：从每个对象 $X$ 到 $A$ 有哪些箭头？得到集合 $\mathcal C(X,A)$。这次箭头掉头走：$u:X\to Y$ 会把 $Y\to A$ 拉回成 $X\to A$。这得到的不是 $\mathcal C$ 上的协变函子，而是对偶范畴 $\mathcal C^{\mathrm{op}}$ 上的协变函子，记作 $h_A$。

这两个 Hom 函子是本单元的全部主角。先把它们的定义、复合次序和协变/逆变分清，后面才不会被方向绊倒。

## 从 $A$ 发出的箭头：协变 Hom 函子 $h^A$

**定义 3.1.1（协变 Hom 函子 $h^A$）**  
设 $\mathcal C$ 是局部小范畴，$A\in\mathcal C$。定义 $\textcolor{blue}{h^A}=\mathrm{Hom}_{\mathcal C}(A,-):\mathcal C\to\mathbf{Set}$ 如下：

- 对对象 $X\in\mathcal C$，令
  $$h^A(X)=\mathcal C(A,X)=\{g\mid g:A\to X\};$$
- 对态射 $u:X\to Y$，令 $h^A(u):\mathcal C(A,X)\to\mathcal C(A,Y)$ 为
  $$h^A(u)(g)=u\circ g.$$

也就是说，$h^A$ 把一条从 $A$ 出来的箭头 $g:A\to X$ 沿着 $u$ 往后接，得到 $u\circ g:A\to Y$。这叫“后复合 $u$”。

**验证函子性。** 先看恒等：对 $X\in\mathcal C$ 与 $g\in\mathcal C(A,X)$，
$$h^A(1_X)(g)=1_X\circ g=g,$$
所以 $h^A(1_X)=1_{h^A(X)}$。

再看复合：设 $X\xrightarrow{u}Y\xrightarrow{v}Z$。对每个 $g\in\mathcal C(A,X)$，
$$h^A(v\circ u)(g)=(v\circ u)\circ g=v\circ(u\circ g)=h^A(v)\bigl(h^A(u)(g)\bigr),$$
第一步是定义，第二步是结合律，第三步是定义。因此
$$h^A(v\circ u)=h^A(v)\circ h^A(u).$$
复合次序与 $\mathcal C$ 中一致，所以 $h^A$ 是协变函子。

> [!TIP]
> 看 $h^A$ 的复合不要靠背：只要记住“$h^A(u)$ 就是把每条 $A\to X$ 的箭头后面接上 $u$”，等式 $h^A(v\circ u)=h^A(v)\circ h^A(u)$ 就是结合律的直接翻译。

## 进入 $A$ 的箭头：逆变 Hom 函子 $h_A$

**定义 3.1.2（逆变 Hom 函子 $h_A$）**  
设 $\mathcal C$ 是局部小范畴，$A\in\mathcal C$。定义 $\textcolor{blue}{h_A}=\mathrm{Hom}_{\mathcal C}(-,A):\mathcal C^{\mathrm{op}}\to\mathbf{Set}$ 如下：

- 对对象 $X\in\mathcal C$（也是 $\mathcal C^{\mathrm{op}}$ 的对象），令
  $$h_A(X)=\mathcal C(X,A)=\{g\mid g:X\to A\};$$
- 对 $\mathcal C$ 中的态射 $u:X\to Y$，它给出 $\mathcal C^{\mathrm{op}}$ 中的态射 $u^{\mathrm{op}}:Y\to X$。定义
  $$h_A(u^{\mathrm{op}}):\mathcal C(Y,A)\to\mathcal C(X,A),\qquad h_A(u^{\mathrm{op}})(g)=g\circ u.$$

也就是说，$h_A$ 把一条进入 $A$ 的箭头 $g:Y\to A$ 沿着 $u:X\to Y$ 往前拉回，得到 $g\circ u:X\to A$。这叫“预复合 $u$”。

**验证函子性。** 恒等：对 $g\in\mathcal C(X,A)$，
$$h_A(1_X^{\mathrm{op}})(g)=g\circ1_X=g,$$
所以 $h_A(1_X^{\mathrm{op}})=1_{h_A(X)}$。

复合：设 $\mathcal C$ 中 $X\xrightarrow{u}Y\xrightarrow{v}Z$。在 $\mathcal C^{\mathrm{op}}$ 中，箭头方向反过来，先有 $v^{\mathrm{op}}:Z\to Y$，再有 $u^{\mathrm{op}}:Y\to X$，它们的复合是 $u^{\mathrm{op}}\circ v^{\mathrm{op}}=(v\circ u)^{\mathrm{op}}:Z\to X$。对每个 $g\in\mathcal C(Z,A)$，
$$h_A\bigl(u^{\mathrm{op}}\circ v^{\mathrm{op}}\bigr)(g)=g\circ(v\circ u)=(g\circ v)\circ u=h_A(u^{\mathrm{op}})\bigl(h_A(v^{\mathrm{op}})(g)\bigr),$$
第二步使用了结合律。因此
$$h_A\bigl(u^{\mathrm{op}}\circ v^{\mathrm{op}}\bigr)=h_A(u^{\mathrm{op}})\circ h_A(v^{\mathrm{op}}).$$
这正是 $\mathcal C^{\mathrm{op}}$ 中复合次序所要求的，所以 $h_A:\mathcal C^{\mathrm{op}}\to\mathbf{Set}$ 是协变函子；从 $\mathcal C$ 的角度看，它是逆变函子。

把两个 Hom 函子并排放：

| 项目 | $h^A$ | $h_A$ |
| --- | --- | --- |
| 定义域 | $\mathcal C$ | $\mathcal C^{\mathrm{op}}$ |
| 对象 $X$ 上取值 | $\mathcal C(A,X)$（从 $A$ 发出） | $\mathcal C(X,A)$（进入 $A$） |
| 对 $u:X\to Y$ 的作用 | $\mathcal C(A,X)\to\mathcal C(A,Y)$，$g\mapsto u\circ g$ | $\mathcal C(Y,A)\to\mathcal C(X,A)$，$g\mapsto g\circ u$ |
| 从 $\mathcal C$ 看 | 协变 | 逆变 |
| 名字 | 协变 Hom 函子 | 逆变 Hom 函子 |

> [!WARNING]
> $\textcolor{red}{\text{不要把 }h^A\text{ 与 }h_A\text{ 的上下标弄反。}}$ 全册固定：上标 $h^A=\mathcal C(A,-)$ 从 $A$ 发出，协变；下标 $h_A=\mathcal C(-,A)$ 进入 $A$，逆变（定义在 $\mathcal C^{\mathrm{op}}$ 上）。可以记成“上标像站在 $A$ 上往外看，下标像从外面看 $A$”。

## 两种一起看：Hom 双函子

$h^A$ 和 $h_A$ 其实是同一个“双变量 Hom”固定一个变量后的结果。为了把这句话说准确，先给积范畴一个定义。

**定义 3.1.3（积范畴）**  
设 $\mathcal C,\mathcal D$ 是范畴。积范畴 $\mathcal C\times\mathcal D$ 的对象是所有有序对 $(A,B)$，其中 $A\in\mathcal C$，$B\in\mathcal D$。从 $(A,B)$ 到 $(A',B')$ 的态射是所有有序对 $(f,g)$，其中 $f:A\to A'$ 在 $\mathcal C$ 中，$g:B\to B'$ 在 $\mathcal D$ 中。复合与恒等逐分量定义：
$$(f',g')\circ(f,g)=(f'\circ f,\ g'\circ g),\qquad 1_{(A,B)}=(1_A,1_B).$$
结合律与恒等律直接来自 $\mathcal C$ 与 $\mathcal D$ 的结合律与恒等律。

**命题 3.1.4（Hom 双函子）**  
设 $\mathcal C$ 是局部小范畴。存在函子
$$\mathrm{Hom}_{\mathcal C}(-,-):\mathcal C^{\mathrm{op}}\times\mathcal C\to\mathbf{Set},$$
它把对象 $(X,A)$ 送到集合 $\mathcal C(X,A)$；把 $\mathcal C^{\mathrm{op}}\times\mathcal C$ 中的态射
$$(f^{\mathrm{op}},g):(X,A)\to(Y,B)$$
（这里 $f:Y\to X$ 与 $g:A\to B$ 是 $\mathcal C$ 中的态射）送到函数
$$\mathcal C(X,A)\to\mathcal C(Y,B),\qquad k\mapsto g\circ k\circ f.$$

**证明。** 恒等：态射 $(1_X^{\mathrm{op}},1_A)$ 把 $k\in\mathcal C(X,A)$ 送到 $1_A\circ k\circ1_X=k$，所以保持恒等。

复合：设有
$$(X,A)\xrightarrow{(f_1^{\mathrm{op}},g_1)}(Y,B)\xrightarrow{(f_2^{\mathrm{op}},g_2)}(Z,C),$$
其中 $f_1:Y\to X$、$f_2:Z\to Y$、$g_1:A\to B$、$g_2:B\to C$。在 $\mathcal C^{\mathrm{op}}\times\mathcal C$ 中，先走第一条再走第二条，复合是
$$(f_2^{\mathrm{op}},g_2)\circ(f_1^{\mathrm{op}},g_1)=\bigl((f_1\circ f_2)^{\mathrm{op}},\ g_2\circ g_1\bigr).$$
这里第一分量用了 $\mathcal C^{\mathrm{op}}$ 的复合次序：$f_2^{\mathrm{op}}\circ f_1^{\mathrm{op}}=(f_1\circ f_2)^{\mathrm{op}}$。对任意 $k\in\mathcal C(X,A)$，先作用 $(f_1^{\mathrm{op}},g_1)$ 得 $g_1\circ k\circ f_1\in\mathcal C(Y,B)$，再作用 $(f_2^{\mathrm{op}},g_2)$ 得
$$g_2\circ(g_1\circ k\circ f_1)\circ f_2=(g_2\circ g_1)\circ k\circ(f_1\circ f_2),$$
最后一步用了结合律。而复合态射 $((f_1\circ f_2)^{\mathrm{op}},g_2\circ g_1)$ 直接作用也是
$$(g_2\circ g_1)\circ k\circ(f_1\circ f_2).$$
两者相等，所以 $\mathrm{Hom}_{\mathcal C}(-,-)$ 保持复合。$\square$

固定第二个变量 $A$：从 $(X,A)$ 到 $(Y,A)$ 的态射是 $(f^{\mathrm{op}},1_A)$，它把 $k:X\to A$ 送到 $1_A\circ k\circ f=k\circ f$，正是 $h_A$ 在 $f^{\mathrm{op}}$ 上的作用。固定第一个变量 $A$：从 $(A,X)$ 到 $(A,Y)$ 的态射是 $(1_A^{\mathrm{op}},g)$，它把 $k:A\to X$ 送到 $g\circ k\circ1_A=g\circ k$（中间用 $\mathcal C$ 中的复合，$1_A$ 是复合恒等），正是 $h^A(g)$。所以 $h^A$ 与 $h_A$ 是同一个 Hom 双函子的两条“切片”。

## 用元素的语言说话

Hom 函子的值都是集合，因此可以使用元素语言，但要记住这里的“元素”是什么：

- $h^A(X)=\mathcal C(A,X)$ 的元素是态射 $g:A\to X$；
- $h_A(X)=\mathcal C(X,A)$ 的元素是态射 $g:X\to A$；
- 对 $u:X\to Y$，$h^A(u)$ 把 $g:A\to X$ 送到 $u\circ g$；$h_A(u^{\mathrm{op}})$ 把 $g:Y\to A$ 送到 $g\circ u$。

这些元素不是对象 $A$ 或 $X$ 的“内部元素”。在一般范畴里，对象不是集合，不能写“取 $a\in A$”；我们只能取 $\mathcal C(A,X)$ 这种 Hom 集里的箭头。这一点在米田引理里会反复用到。

**例 3.1.5（$\mathbf{Set}$ 中的 Hom 函子）**  
在 $\mathbf{Set}$ 中，$\mathcal C(A,X)$ 是从 $A$ 到 $X$ 的全部函数，常记作 $X^A$。于是
$$h^A(X)=X^A,\qquad h_A(X)=A^X.$$
它们一般不同：$X^A$ 是定义域为 $A$ 的函数，$A^X$ 是定义域为 $X$ 的函数。对函数 $u:X\to Y$，$h^A(u)$ 是后复合 $g\mapsto u\circ g$，$h_A(u^{\mathrm{op}})$ 是预复合 $g\mapsto g\circ u$。

**例 3.1.6（空集给出的常值 Hom 函子）**  
在 $\mathbf{Set}$ 中取 $A=\varnothing$。对每个集合 $X$，从 $\varnothing$ 到 $X$ 恰有一个函数（空函数 $\varnothing$），所以 $h^\varnothing(X)=\{\varnothing\}$ 是单元集。对任意函数 $u:X\to Y$，$h^\varnothing(u)$ 是单元集之间的唯一函数。因此 $h^\varnothing$ 与常值函子 $\Delta_1$ 自然同构，其中 $1=\{\star\}$ 固定单元集（若取 $1=\{\varnothing\}$，二者逐点严格相等）。

而 $h_\varnothing(X)=\mathrm{Hom}_{\mathbf{Set}}(X,\varnothing)$ 在 $X=\varnothing$ 时是单元集，在 $X\ne\varnothing$ 时是空集；它不是常值函子。

**例 3.1.7（单对象范畴里的 Hom 函子）**  
把一个幺半群 $(M,\cdot,e)$ 看成单对象范畴 $BM$：唯一对象是 $\star$，$\mathcal C(\star,\star)=M$，态射 $m$ 与 $n$ 的复合规定为 $n\circ m=n\cdot m$，恒等态射是 $1_\star=e$。这时
$$h^\star(m)(g)=m\circ g=m\cdot g,\qquad h_\star(m^{\mathrm{op}})(g)=g\circ m=g\cdot m.$$
前者是“左乘 $m$”，后者是“右乘 $m$”。当 $M$ 是群时，这两个作用就是群论里的左、右正则表示。注意：这里说的是函子 $h^\star$（或 $h_\star$）作用在箭头 $m$ 上得到的函数；3.7 节练习 3 计算的是自然变换 $h^\star\Rightarrow h^\star$ 与 $h_\star\Rightarrow h_\star$ 的分量，在非交换幺半群中，与 $m$ 对应的自然变换分量分别是右乘 $m$ 与左乘 $m$，方向与这里的函子作用相反，不要混淆。

## 大小提醒

要让 $h^A$ 与 $h_A$ 取值在 $\mathbf{Set}$ 中，需要每个 $\mathcal C(A,X)$、$\mathcal C(X,A)$ 都是集合，即 $\mathcal C$ 是局部小范畴。$\mathcal C$ 本身不必是小范畴；例如 $\mathbf{Set}$、$\mathbf{Grp}$、$\mathbf{Mon}$ 都是大的局部小范畴，它们的 Hom 集确实是集合，所以 Hom 函子照样能定义、取值在 $\mathbf{Set}$ 中。

这里没有用选择公理，也没有假设宇宙存在。只有当我们想要把“所有函子”或“所有自然变换”收集成一个集合时，才需要 $\mathcal C$ 小，或者固定一个格罗滕迪克宇宙；这笔账留到 3.3 节和 3.5 节细算。

## 动手试试

1. 设 $X\xrightarrow{u}Y\xrightarrow{v}Z$ 是 $\mathcal C$ 中的态射。分别写出 $h^A$ 与 $h_A$ 的复合等式，并用任意 $g$ 逐项验证。哪一步用了结合律？
2. 在单对象范畴 $BM$ 中（复合规定为 $n\circ m=n\cdot m$），求 $h^\star(m)$ 与 $h_\star(m^{\mathrm{op}})$ 对 $g\in M$ 的公式，并说明哪个是左乘 $m$、哪个是右乘 $m$。
3. 在 $\mathbf{Set}$ 中，对任意函数 $u:X\to Y$，$h^\varnothing(u)$ 是什么？由此说明 $h^\varnothing$ 与常值函子 $\Delta_1$ 自然同构（若取 $1=\{\varnothing\}$ 则严格相等）。再求 $h_\varnothing(X)$：何时为单元集，何时为空集？
4. 取双函子 $\mathrm{Hom}_{\mathbf{Set}}(-,-)$，令 $X=\{0,1\}$，$Y=\{0\}$，$A=\{a,b\}$，$B=\{c\}$。设 $f:Y\to X$ 把 $0$ 送到 $0$，$g:A\to B$ 把 $a,b$ 都送到 $c$。写出四个函数 $k:X\to A$，并计算 $\mathrm{Hom}(f^{\mathrm{op}},g)(k)$。结果是什么？
5. 判断并说明理由：(a) $h^A$ 与 $h_A$ 是同一个函子吗？(b) 在一般范畴中，$h^A(X)$ 的元素是什么？(c) 如果 $\mathcal C$ 不是局部小范畴，$h^A$ 还能直接看作到 $\mathbf{Set}$ 的函子吗？

> [!SUCCESS]- 答案与提示
> 1. 对 $h^A$：$h^A(v\circ u)=h^A(v)\circ h^A(u)$。验证：对 $g:A\to X$，$h^A(v\circ u)(g)=(v\circ u)\circ g=v\circ(u\circ g)=h^A(v)(h^A(u)(g))$。对 $h_A$：在 $\mathcal C^{\mathrm{op}}$ 中复合是 $u^{\mathrm{op}}\circ v^{\mathrm{op}}=(v\circ u)^{\mathrm{op}}$，等式为 $h_A(u^{\mathrm{op}}\circ v^{\mathrm{op}})=h_A(u^{\mathrm{op}})\circ h_A(v^{\mathrm{op}})$。验证：对 $g:Z\to A$，$h_A((v\circ u)^{\mathrm{op}})(g)=g\circ(v\circ u)=(g\circ v)\circ u=h_A(u^{\mathrm{op}})(h_A(v^{\mathrm{op}})(g))$。两次验证都只在 $(v\circ u)\circ g=v\circ(u\circ g)$ 或 $g\circ(v\circ u)=(g\circ v)\circ u$ 这一步用了结合律。
> 2. $h^\star(m)(g)=m\circ g=m\cdot g$，是左乘 $m$；$h_\star(m^{\mathrm{op}})(g)=g\circ m=g\cdot m$，是右乘 $m$。注意 $h^\star$ 对 $m$ 的依赖来自“后复合”，$h_\star$ 来自“预复合”。
> 3. $h^\varnothing(X)=\mathrm{Hom}_{\mathbf{Set}}(\varnothing,X)=\{\varnothing\}$ 与 $h^\varnothing(Y)=\mathrm{Hom}_{\mathbf{Set}}(\varnothing,Y)=\{\varnothing\}$ 都是单元集（元素是空函数），而集合间的函数只有一个，所以 $h^\varnothing(u)$ 是单元集之间的唯一函数，即 $1_{\{\varnothing\}}$。因此 $h^\varnothing$ 把每个对象送到 $\{\varnothing\}$，每条态射送到其上的恒等函数；它与 $\Delta_1$（$1=\{\star\}$）自然同构，每个分量是两单元集间的唯一双射（若取 $1=\{\varnothing\}$ 则逐点严格相等）。$h_\varnothing(X)=\mathrm{Hom}_{\mathbf{Set}}(X,\varnothing)$：$X=\varnothing$ 时有唯一的空函数，是单元集；$X\ne\varnothing$ 时，任取 $x\in X$ 都无处可送，故为空集。
> 4. $X=\{0,1\}$ 到 $A=\{a,b\}$ 的四个函数为：$k_1(0)=a,k_1(1)=a$；$k_2(0)=a,k_2(1)=b$；$k_3(0)=b,k_3(1)=a$；$k_4(0)=b,k_4(1)=b$。按公式 $k\mapsto g\circ k\circ f$，$f$ 把 $Y=\{0\}$ 送到 $0$，$k$ 把 $0$ 送到 $a$ 或 $b$，$g$ 把二者都送到 $c$，所以四个 $k$ 的像都是 $Y\to B$ 的唯一函数（$0\mapsto c$）。这个例子说明双函子可以同时把定义域沿 $f$ 拉回、把值域沿 $g$ 推过去。
> 5. (a) 不是。定义域不同：$h^A$ 定义在 $\mathcal C$ 上，作用来自后复合；$h_A$ 定义在 $\mathcal C^{\mathrm{op}}$ 上，作用来自预复合。某些特殊范畴里两者可能碰巧同构或相同，但作为构造不是同一个函子。(b) 元素是态射 $g:A\to X$，即 $\mathcal C(A,X)$ 中的箭头，不是对象 $A$ 的内部元素。(c) 不能直接看作到 $\mathbf{Set}$ 的函子：若某个 $\mathcal C(A,X)$ 不是集合，$h^A(X)$ 就不是 $\mathbf{Set}$ 的对象。需要假设局部小（或用宇宙把“集合”换成“$\mathcal U$-小集合”，或把目标换成更大的范畴）。
