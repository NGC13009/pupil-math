# 6.3 单子例子：幂集、列表、Maybe、读者与状态

小朋友，单子的公理只有三条，但它的例子几乎遍布整个计算机科学与数学。这一节把五个最常用的单子摆上桌，全都在 $\mathbf{Set}$ 上，全部用显式公式给出 $T,\eta,\mu$，逐条验证。先把总表放在这里，后面逐个细验：

| 名字 | $T(X)$ | $\eta_X$ | $\mu_X$ |
| --- | --- | --- | --- |
| 幂集 $\mathcal P_+$ | $\mathcal P_+(X)=\mathcal P(X)$ | $x\mapsto\{x\}$ | $\mathcal S\mapsto\bigcup_{S\in\mathcal S}S$ |
| 列表 List | $X^*$（有限列表） | $x\mapsto[x]$ | 把列表的列表摊平连接 |
| Maybe | $X\sqcup\{\bot\}$ | $x\mapsto x$ | 两层失败压成唯一的 $\bot$ |
| 读者 Reader（固定 $E$） | $X^E$（函数 $E\to X$） | 常值函数 $e\mapsto x$ | $\Phi\mapsto(e\mapsto\Phi(e)(e))$ |
| 状态 State（固定 $S$） | $(S\times X)^S$ | $x\mapsto(s\mapsto(s,x))$ | $\Sigma\mapsto(s\mapsto\sigma(s'))$，其中 $\Sigma(s)=(s',\sigma)$ |

本节所有验证都在 ZFC 的 $\mathbf{Set}$ 中做元素追踪，只用幂集、并集、分离与函数，不需要选择公理；一般范畴里的分量写法在 6.2 节已经定了。

## 列表单子 List

$T(X)=X^*$：由 $X$ 中元素排成的全部有限列表，长度 $0$ 的列表记作 $[]$（这就是第2单元的有限词集合 $X^*$ 的列表写法：第2单元写词与空词，本单元写列表与空列表 $[]$，同一结构不同书写）。对函数 $f:X\to Y$，

$$T(f)([x_1,\dots,x_n])=[f(x_1),\dots,f(x_n)],\qquad T(f)([])=[].$$

这是 2.3 节的自由幺半群函子 $L$ 复合遗忘函子 $U$ 得到的 $T=U\circ L$，所以是函子。定义 $\eta_X(x)=[x]$，以及

$$\mu_X:T^2X=(X^*)^*\to X^*,\qquad \mu_X([w_1,\dots,w_m])=w_1\cdots w_m,\qquad \mu_X([])=[],$$

其中 $w_1\cdots w_m$ 表示把各个列表按顺序连接起来（摊平）。$\eta$ 的自然性已在 2.4 节例 2.4.4 验过；$\mu$ 的自然性：对 $f:X\to Y$ 与 $\mathcal W=[[x_{11},\dots,x_{1k_1}],\dots,[x_{m1},\dots,x_{mk_m}]]$，两边分别先把每个 $x_{ij}$ 送成 $f(x_{ij})$ 再摊平，结果都是 $[f(x_{11}),\dots,f(x_{mk_m})]$，所以 $\mu_Y\circ T^2(f)=T(f)\circ\mu_X$。**三条单子律。** 两条单位律是直接的：

$$\mu_X(T(\eta_X)([x_1,\dots,x_n]))=\mu_X([[x_1],\dots,[x_n]])=[x_1,\dots,x_n],\qquad \mu_X(T(\eta_X)([]))=\mu_X([])=[];$$
$$\mu_X(\eta_{X^*}([x_1,\dots,x_n]))=\mu_X([[x_1,\dots,x_n]])=[x_1,\dots,x_n],\qquad \mu_X(\eta_{X^*}([]))=\mu_X([[]])=[].$$

结合律 $(\mathrm{M1})$ 要比较 $T^3X=((X^*)^*)^*$ 上的两种摊法。先证一个小引理：**摊平与连接相容**。对任意两个列表的列表 $A,B\in (X^*)^*$（$A=[L_1,\dots,L_k]$，$B=[M_1,\dots,M_\ell]$），有 $\mu_X(AB)=\mu_X(A)\mu_X(B)$，其中 $AB$ 是列表的连接。证明对 $A$ 的长度 $k$ 归纳：$k=0$ 时 $A=[]$，两边都是 $\mu_X(B)$；若 $A=[L_1,\dots,L_k]$，则 $AB=[L_1,\dots,L_k,M_1,\dots,M_\ell]$，摊平是 $L_1\cdots L_kM_1\cdots M_\ell=\mu_X(A)\mu_X(B)$。$\square$

现在取 $\mathcal W=[W_1,\dots,W_m]\in T^3X$（每个 $W_i\in (X^*)^*$）。左边直接按定义算；右边先用 $\mu_{X^*}$ 把外层的 $[W_1,\dots,W_m]$ 连接成 $W_1\cdots W_m\in (X^*)^*$，再摊平：

$$\begin{aligned}
(\mu\circ T\mu)_X(\mathcal W)&=\mu_X([\mu_X(W_1),\dots,\mu_X(W_m)])=\mu_X(W_1)\cdots\mu_X(W_m),\\
(\mu\circ\mu T)_X(\mathcal W)&=\mu_X(W_1\cdots W_m)=\mu_X(W_1)\cdots\mu_X(W_m),
\end{aligned}$$

最后一步是对引理用 $m-1$ 次（$m=0$ 时两边都是 $[]$）。两边相等，结合律成立。$\square$

## Maybe 单子：两层失败压成一个

失败标记 $\bot$ 是“没有结果”的记号，不是空列表，也不是空集。为严格起见，每次使用 $T$ 都加入一个新的失败层：记

$$TX=X\sqcup\{f_1\},\qquad T^2X=TX\sqcup\{f_2\}=X\sqcup\{f_1,f_2\},\qquad T^3X=T^2X\sqcup\{f_3\}=X\sqcup\{f_1,f_2,f_3\},$$

其中约定：**$f_i$ 是第 $i$ 层的失败标记**（$i=1,2,3$）——$f_1$ 在第一层 $TX$，$f_2$ 在第二层 $T^2X$，$f_3$ 在第三层 $T^3X$；它们彼此不同，也不同于 $X$ 中元素。对函数 $f:X\to Y$，定义

$$T(f)(x)=f(x)\ (x\in X),\qquad T(f)(f_1)=f_1\quad(\text{送到 }TY=Y\sqcup\{f_1\}\text{ 的失败标记}).$$

（下面把 $T(f)$ 在旧的失败标记上的作用也记作 $f_1\mapsto f_1$，读者按层理解。）这是函子：$T(1_X)$ 在 $X$ 与 $f_1$ 上都是恒等；$T(g\circ f)$ 在 $x$ 上是 $g(f(x))$，在 $f_1$ 上是 $f_1$，等于 $T(g)\circ T(f)$。

定义 $\eta_X:X\to TX$，$\eta_X(x)=x$（放进 $X$ 那一份）；$\mu_X:T^2X\to TX$：

$$\mu_X(x)=x,\qquad \mu_X(f_1)=\mu_X(f_2)=f_1.$$

**自然性。** 对 $f:X\to Y$：$\eta$ 的自然性是 $T(f)(\eta_X(x))=f(x)=\eta_Y(f(x))$，在 $X$ 的每个元素上成立。$\mu$ 的自然性要在 $T^2X=X\sqcup\{f_1,f_2\}$ 的三类元素上检查：

- $x\in X$：两边都是 $f(x)\in TY\subset T^2Y$；
- $f_1$：$T(f)(\mu_X(f_1))=T(f)(f_1)=f_1$，而 $\mu_Y(T^2(f)(f_1))=\mu_Y(f_1)=f_1$；
- $f_2$：$T(f)(\mu_X(f_2))=T(f)(f_1)=f_1$，而 $\mu_Y(T^2(f)(f_2))=\mu_Y(f_2)=f_1$。

所以 $\mu$ 自然。**三条律。** $(\mathrm{M2})$：$T(\eta_X):TX\to T^2X$ 在 $x\in X$ 上给 $x$，在 $f_1$ 上给 $f_2$（因为 $f_1$ 不在 $\eta_X$ 的定义域 $X$ 里，按 $T$ 的定义送到外层的新失败标记）；再经 $\mu_X$ 得 $x\mapsto x$、$f_1\mapsto\mu_X(f_2)=f_1$，正是 $1_{TX}$。$(\mathrm{M3})$：$\eta_{TX}$ 把 $x\in X$ 送到内层的 $x$、把 $f_1$ 送到内层的 $f_1$；$\mu_X$ 把它们送回 $x,f_1$，也是 $1_{TX}$。

$(\mathrm{M1})$：直接算两张表。$T(\mu_X):T^3X\to T^2X$ 在四类元素上为

$$x\longmapsto x,\qquad f_1\longmapsto f_1,\qquad f_2\longmapsto f_1,\qquad f_3\longmapsto f_2,$$

其中最后一条是因为 $f_3$ 是 $T(T^2X)$ 的新失败标记，被送到 $T(TX)=T^2X$ 的失败标记 $f_2$。于是 $\mu_X\circ T(\mu_X)$ 把 $x$ 送到 $x$，把 $f_1,f_2,f_3$ 全送到 $f_1$。另一边，$\mu_{TX}:T^3X\to T^2X$（把“$\mu$”用在对象 $TX$ 上）在 $T^2X=TX\sqcup\{f_2\}$ 那份上为恒等，把新失败 $f_3$ 送到 $f_2$：

$$x\longmapsto x,\qquad f_1\longmapsto f_1,\qquad f_2\longmapsto f_2,\qquad f_3\longmapsto f_2.$$

再复合 $\mu_X$：$x\mapsto x$；$f_1\mapsto f_1$；$f_2\mapsto\mu_X(f_2)=f_1$；$f_3\mapsto\mu_X(f_2)=f_1$。两边一致，$(\mathrm{M1})$ 成立。$\square$

> [!WARNING] 三个“空”不是一回事
> 空列表 $[]$ 是 List 单子里长度为 $0$ 的列表，是**自由**列表代数 $(X^*,\mu_X)$ 的幺元（一般 List $T$-代数 $(M,m)$ 的幺元是 $e=m([])$）；空集 $\varnothing$ 是幂集单子里的一个子集，是**自由**幂集代数 $(\mathcal P(X),\bigcup)$ 的最小元（一般幂集 $T$-代数 $(A,a)$ 的最小元是 $a(\varnothing)$）；失败标记 $\bot$ 是 Maybe 单子里“无结果”的那一层。Maybe 单子里可以有 $X\sqcup\{\bot\}$ 的底层集合非空而普通结果一个也没有的情形；不要把 $\bot$ 和 $[]$ 或 $\varnothing$ 混写。

## 幂集单子

**幂集单子。** 取 $T=\mathcal P_+$，即 2.3 节的协变直像幂集函子：值层 $\mathcal P_+(X)=\mathcal P(X)$，对 $f:X\to Y$ 有 $\mathcal P_+(f)(S)=f(S)=\{f(x):x\in S\}$。定义

$$\eta_X:X\to\mathcal P(X),\ \eta_X(x)=\{x\};\qquad \mu_X:\mathcal P(\mathcal P(X))\to\mathcal P(X),\ \mu_X(\mathcal S)=\bigcup_{S\in\mathcal S}S.$$

自然性：$\eta$ 已在 2.4 节例 2.4.3 验过；$\mu$ 的自然性用直像保并（2.3 节命题 2.3.2）：对 $f:X\to Y$ 与 $\mathcal S\subseteq\mathcal P(X)$，

$$\mu_Y(T^2(f)(\mathcal S))=\bigcup_{S\in\mathcal S}f(S)=f\Bigl(\bigcup_{S\in\mathcal S}S\Bigr)=T(f)(\mu_X(\mathcal S)).$$

**三条律。** 对 $S\subseteq X$ 与 $\mathcal S\subseteq\mathcal P(X)$：

$$(\mu\circ T\eta)_X(S)=\mu_X(\{\{x\}:x\in S\})=\bigcup_{x\in S}\{x\}=S;$$
$$(\mu\circ\eta T)_X(\mathcal S)=\mu_X(\{\mathcal S\})=\bigcup\{\mathcal S\}=\mathcal S;$$

这里 $\{\mathcal S\}$ 是“以 $\mathcal S$ 为唯一元素的集合”，它的并就是 $\mathcal S$ 本身（注意 $\mathcal S$ 的元素是 $X$ 的子集）。结合律：对 $\mathcal T\subseteq\mathcal P(\mathcal P(X))$，把 $\mu_{\mathcal P(X)}$ 与 $\mu_X$ 写出来：

$$(\mu\circ T\mu)_X(\mathcal T)=\mu_X\bigl(\{\mu_X(\mathcal S):\mathcal S\in\mathcal T\}\bigr)=\bigcup_{\mathcal S\in\mathcal T}\bigcup_{S\in\mathcal S}S,$$
$$(\mu\circ\mu T)_X(\mathcal T)=\mu_X\Bigl(\bigcup_{\mathcal S\in\mathcal T}\mathcal S\Bigr)=\bigcup_{S\in\bigcup_{\mathcal S\in\mathcal T}\mathcal S}S.$$

两边都等于 $\{x\in X:\exists \mathcal S\in\mathcal T,\ \exists S\in\mathcal S,\ x\in S\}$（$\mathcal T=\varnothing$ 时两边都是 $\varnothing$），所以相等。这里只用了并集公理与分离（除已经用到的幂集公理外），不需要 AC。$\square$

## 读者单子 Reader 与状态单子 State

**读者单子（Reader）。** 固定集合 $E$（叫环境，environment）。定义 $T(X)=X^E$（从 $E$ 到 $X$ 的全部函数），对函数 $f:X\to Y$ 与 $\varphi:E\to X$ 令 $T(f)(\varphi)=f\circ\varphi$。

$T$ 是函子：$T(1_X)(\varphi)=1_X\circ\varphi=\varphi$；$T(g\circ f)(\varphi)=g\circ f\circ\varphi=T(g)(T(f)(\varphi))$。单位与乘法是

$$\eta_X(x):E\to X,\ e\mapsto x\quad(\text{常值函数});\qquad \mu_X:(X^E)^E\to X^E,\ \mu_X(\Phi)(e)=\Phi(e)(e).$$

自然性：$T(f)(\eta_X(x))(e)=f(\eta_X(x)(e))=f(x)=\eta_Y(f(x))(e)$；对 $\Phi\in(X^E)^E$，

$$T(f)(\mu_X(\Phi))(e)=f(\Phi(e)(e))=\mu_Y(T^2(f)(\Phi))(e),$$

因为 $T^2(f)(\Phi)=T(f)\circ\Phi$，在 $e$ 处取值为 $T(f)(\Phi(e))$，再取 $e$ 处即 $f(\Phi(e)(e))$。三条律逐点算：对 $\varphi\in X^E$、$x\in X$、$e\in E$、$\Psi\in((X^E)^E)^E$，

$$(\mu\circ T\eta)_X(\varphi)(e)=\mu_X(\eta_X\circ\varphi)(e)=(\eta_X\circ\varphi)(e)(e)=\varphi(e);$$
$$(\mu\circ\eta T)_X(\varphi)(e)=\mu_X(\eta_{X^E}(\varphi))(e)=\varphi(e);$$
$$(\mu\circ T\mu)_X(\Psi)(e)=\mu_X(\Psi(e))(e)=\Psi(e)(e)(e)=(\mu\circ\mu T)_X(\Psi)(e).$$

所以 Reader 满足三条单子律。它读的是同一个环境 $E$：每次计算都可以问 $E$ 要一个值，但环境本身不被修改。

**状态单子（State）。** 固定集合 $S$（叫状态，state）。定义

$$T(X)=(S\times X)^S\quad(\text{从 }S\text{ 到 }S\times X\text{ 的函数}),\qquad T(f)(\sigma)=(1_S\times f)\circ\sigma.$$

也就是 $T(f)(\sigma)(s)=(s',f(x))$ 当 $\sigma(s)=(s',x)$；$T$ 是函子（它是两个函子 $X\mapsto S\times X$ 与 $(-)^S$ 的复合）。单位与乘法：

$$\eta_X(x)(s)=(s,x),\qquad \mu_X(\Sigma)(s)=\sigma(s')\quad\text{当 }\Sigma(s)=(s',\sigma)\in S\times (S\times X)^S.$$

这里 $\Sigma\in T^2X$ 是“一个状态计算，输出另一个状态计算”；$\mu_X(\Sigma)$ 就是先从 $s$ 跑外层得到新状态 $s'$ 与内层计算 $\sigma$，再从 $s'$ 跑 $\sigma$。自然性：对 $f:X\to Y$、$x\in X$、$s\in S$，先验 $\eta$：
$$T(f)(\eta_X(x))(s)=(1_S\times f)(s,x)=(s,f(x))=\eta_Y(f(x))(s),$$
再验 $\mu$：

$$T(f)(\mu_X(\Sigma))(s)=(1_S\times f)(\sigma(s'))=\mu_Y(T^2(f)(\Sigma))(s),$$

因为 $T^2(f)=T(T(f))$，而 $T(f):TX\to TY$ 不能直接与 $\Sigma:S\to S\times TX$ 复合；正确的作用是 $T^2(f)(\Sigma)=T(T(f))(\Sigma)=(1_S\times T(f))\circ\Sigma$：它在 $s$ 处把 $\Sigma(s)=(s',\sigma)$ 送到 $(s',T(f)(\sigma))$，于是 $\mu_Y(T^2(f)(\Sigma))(s)=T(f)(\sigma)(s')=(1_S\times f)(\sigma(s'))$，正是左边的值。

三条律逐点验证。$(\mathrm{M2})$ 与 $(\mathrm{M3})$：任取 $\sigma\in TX$、$s\in S$，写 $\sigma(s)=(s',x)$。$(\mathrm{M2})$：$T(\eta_X)(\sigma)(s)=(s',\eta_X(x))$，再摊平得 $\eta_X(x)(s')=(s',x)=\sigma(s)$；$(\mathrm{M3})$：$\eta_{TX}(\sigma)(s)=(s,\sigma)$，再摊平得 $\sigma(s)=(s',x)$。

$(\mathrm{M1})$：任取 $\Xi\in T^3X$ 与 $s\in S$，写 $\Xi(s)=(s_1,\Sigma)$、$\Sigma(s_1)=(s_2,\tau)$、$\tau(s_2)=(s_3,x)$。则 $(\mu\circ T\mu)_X(\Xi)(s)$：$T(\mu_X)(\Xi)(s)=(s_1,\mu_X(\Sigma))$，再摊平得 $\mu_X(\Sigma)(s_1)=\tau(s_2)=(s_3,x)$；而 $(\mu\circ\mu T)_X(\Xi)(s)$：$\mu_{TX}(\Xi)(s)=\Sigma(s_1)=(s_2,\tau)$，再摊平得 $\tau(s_2)=(s_3,x)$。两边相等，所以 State 满足三条单子律。它先读状态、改状态，再把新状态传给下一段计算。

## 这些单子在 Kleisli 里读作什么（预告）

6.6 节把 $f:A\to TB$ 叫 Kleisli 态射，并用 $g\star f=\mu_C\circ T(g)\circ f$ 复合。现在先认识它们的语义：

| 单子 | $f:A\to TB$ 读作 |
| --- | --- |
| List | 每个输入给出一张有限的可能结果清单（非确定有限多值，计重数与次序） |
| Maybe | 偏函数：对某些输入无定义（返回 $\bot$） |
| 幂集 | 关系 $A\to B$：$f(a)$ 是与 $a$ 有关的全部 $B$ 中元素 |
| Reader | 依赖环境 $E$ 的计算：同一个输入在不同环境下给不同结果 |
| State | 带状态的计算：读入输入 $A$ 与当前状态，更新状态并输出一个 $B$ |

**大小账**：本节五个单子都在局部小的大范畴 $\mathbf{Set}$ 上，逐条验证只用显式公式；没有用 AC，没有假设宇宙；$\mathbf{Set}$ 作为大范畴只作具体例子，不套用只对小范畴证明的定理。

## 动手试试

1. 验证 Maybe 单子的 $(\mathrm{M1})$ 在 $X=\{0\}$ 时逐个元素成立：写出 $T^3X$ 的全部四个元素，以及 $T(\mu_X)$ 与 $\mu_{TX}$ 在这些元素上的值。
2. 对幂集单子 $T=\mathcal P_+$，取 $X=\{0,1\}$、$\mathcal T_1=\{\varnothing,\{1\}\}$、$\mathcal T_2=\{\{0\},\{0,1\}\}$，并令 $\mathfrak T=\{\mathcal T_1,\mathcal T_2\}\in T^3X$。注意 $\mathcal T_1,\mathcal T_2\in T^2X$ 而 $\mathfrak T\in T^3X$。先求 $\mu_X(\mathcal T_1)$ 与 $\mu_X(\mathcal T_2)$，再分别计算 $(\mu\circ T\mu)_X(\mathfrak T)$ 与 $(\mu\circ\mu T)_X(\mathfrak T)$，核对相等。
3. Reader 单子取 $E=\{0,1\}$、$X=\{a,b\}$，把 $X^E$ 写成有序对 $(\varphi(0),\varphi(1))$。若 $\Phi\in(X^E)^E$ 满足 $\Phi(0)=(a,b)$、$\Phi(1)=(b,a)$，求 $\mu_X(\Phi)$；再写出 $\eta_X(a)$ 与 $T(\eta_X)((a,b))$。
4. State 单子取 $S=\{0,1\}$、$X=\{a,b\}$，定义 $\sigma\in TX$：$\sigma(0)=(1,a)$，$\sigma(1)=(0,b)$。计算 $\eta_{TX}(\sigma)$（写出它在 $0,1$ 处的值，元素属于 $S\times TX$）与 $\mu_X(\eta_{TX}(\sigma))$；再说明为什么这就是 $(\mathrm{M3})$ 在 $\sigma$ 上的验证。
5. 计算并比较：List 单子中 $\mu_X([[],[]])$、$\mu_X([[], [a]])$、$\mu_X([[a],[]])$（$X=\{a\}$）；Maybe 单子中 $\mu_X(f_1)$ 与 $\mu_X(f_2)$；幂集单子中 $\mu_X(\varnothing)$ 与 $\mu_X(\{\varnothing\})$。哪些结果相同？为什么它们仍然是不同的结构？

> [!SUCCESS]- 答案与提示
> 1. $X=\{0\}$，$T^3X=\{0,f_1,f_2,f_3\}$。$T(\mu_X)$：$0\mapsto0$，$f_1\mapsto f_1$，$f_2\mapsto f_1$，$f_3\mapsto f_2$；再复合 $\mu_X$ 得 $0\mapsto0$，$f_1,f_2,f_3\mapsto f_1$。$\mu_{TX}$：$0\mapsto0$，$f_1\mapsto f_1$，$f_2\mapsto f_2$，$f_3\mapsto f_2$；再复合 $\mu_X$ 得 $0\mapsto0$，$f_1\mapsto f_1$，$f_2\mapsto f_1$，$f_3\mapsto f_1$。两边相同。
> 2. $\mathcal T_1,\mathcal T_2\in T^2X$，$\mathfrak T=\{\mathcal T_1,\mathcal T_2\}\in T^3X$。先算 $\mu_X(\mathcal T_1)=\varnothing\cup\{1\}=\{1\}$，$\mu_X(\mathcal T_2)=\{0\}\cup\{0,1\}=\{0,1\}$。
>    - $(\mu\circ T\mu)_X(\mathfrak T)=\mu_X\bigl(T(\mu_X)(\mathfrak T)\bigr)=\mu_X\bigl(\{\mu_X(\mathcal T_1),\mu_X(\mathcal T_2)\}\bigr)=\mu_X(\{\{1\},\{0,1\}\})=\{1\}\cup\{0,1\}=\{0,1\}$。
>    - $(\mu\circ\mu T)_X(\mathfrak T)=\mu_X\bigl(\mu_{T(X)}(\mathfrak T)\bigr)=\mu_X(\mathcal T_1\cup\mathcal T_2)=\mu_X(\{\varnothing,\{0\},\{1\},\{0,1\}\})=\{0\}\cup\{1\}=\{0,1\}$（$\mathcal T_1\cup\mathcal T_2$ 是 $X$ 的全部子集，它的并就是 $X$）。
>    - 两条路径都得到 $\{0,1\}$；每一步的类型正确：$\mu_X(\mathcal T_i)\in TX$，$T(\mu_X)(\mathfrak T)\in T^2X$，$\mu_{T(X)}(\mathfrak T)\in T^2X$，最终结果在 $TX=\mathcal P(X)$ 中。
> 3. $\mu_X(\Phi)(0)=\Phi(0)(0)=a$；$\mu_X(\Phi)(1)=\Phi(1)(1)=a$，所以 $\mu_X(\Phi)$ 是常值 $a$ 的函数，即 $(a,a)$。$\eta_X(a)=(a,a)$。$T(\eta_X)((a,b))=\eta_X\circ(a,b)$：在 $0$ 处为 $\eta_X(a)=(a,a)$，在 $1$ 处为 $\eta_X(b)=(b,b)$，所以作为 $(X^E)^E$ 的元素是 $((a,a),(b,b))$。
> 4. $\eta_{TX}(\sigma)$ 是常值函数 $s\mapsto\sigma$：在 $0$ 处为 $(0,\sigma)$，在 $1$ 处为 $(1,\sigma)$（这里 $\sigma$ 作为 $TX$ 的元素）。$\mu_X(\eta_{TX}(\sigma))(0)$：$\eta_{TX}(\sigma)(0)=(0,\sigma)$，故为 $\sigma(0)=(1,a)$；在 $1$ 处 $\eta_{TX}(\sigma)(1)=(1,\sigma)$，故为 $\sigma(1)=(0,b)$。因此 $\mu_X(\eta_{TX}(\sigma))=\sigma$，正是 $(\mathrm{M3})$：$\mu_X\circ\eta_{TX}=1_{TX}$。
> 5. List：$\mu_X([[],[]])=[]$，$\mu_X([[], [a]])=[a]$，$\mu_X([[a],[]])=[a]$。Maybe：$\mu_X(f_1)=f_1$，$\mu_X(f_2)=f_1$。幂集：$\mu_X(\varnothing)=\varnothing$，$\mu_X(\{\varnothing\})=\bigcup\{\varnothing\}=\varnothing$。有些结果碰巧相同（如 $[a]$ 与 $[a]$，$f_1$ 与 $f_1$，$\varnothing$ 与 $\varnothing$），但它们的类型、所在集合与代数结构完全不同：List 的代数用连接 $x\cdot y=m([x,y])$，一般代数的幺元是 $e=m([])$（自由代数 $(X^*,\mu_X)$ 上才是 $[]$）；Maybe 的代数没有二元乘法与幺半群单位元，取而代之的是基点 $p=a(\bot)$；幂集代数的并是 $a(S)=\bigvee S$，一般代数的最小元是 $a(\varnothing)$（自由代数 $(\mathcal P(X),\bigcup)$ 上才是 $\varnothing$）。判断相等前要先看是在哪个 $T^kX$ 里、按哪个运算比较。
