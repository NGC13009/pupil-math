# 1.4 基数比较与 Cantor–Bernstein 定理

小朋友，A、B 两队小朋友要比人数。如果 A 队每个人都能在 B 队找到一个不重复的搭档（单射），先记作 $|A|\le|B|$。可是两群无穷集合互相都能“塞进”对方时，它们真的一样多吗？有限时用鸽笼一挤就知道；无限时，Cantor、Bernstein 和 Schröder 告诉我们：$\textcolor{green}{\text{能互相单射，就一定能一一配对}}$。

## 基数比大小：用单射

**定义 1.4.1（基数比较）** 对集合 $A,B$，定义：

$$
|A|\le|B|\iff \text{存在单射 }A\to B.
$$

若同时有 $|A|\le|B|$ 与 $|B|\le|A|$，记 $|A|=|B|$ 吗？先别急，这就是下面定理要证的。若 $|A|\le|B|$ 但 $|A|\ne|B|$，记 $|A|<|B|$。

这个定义与代表选取无关：若 $A\sim A'$、$B\sim B'$，把双射接在单射两边就得到 $A'\to B'$ 的单射。它还有两条基本性质：恒等映射给出 $|A|\le|A|$；两个单射复合仍是单射，所以 $|A|\le|B|$ 且 $|B|\le|C|$ 推出 $|A|\le|C|$。若 $A\subseteq B$，包含映射 $a\mapsto a$ 是单射，因此 $|A|\le|B|$。

在 ZFC 中，$|A|\le|B|$ 也等价于存在满射 $B\to A$（$A\ne\varnothing$ 时）：单射 $f:A\to B$ 可补成满射，把 $f(A)$ 的原像送回本身，其余元素全送到一个固定的 $a_0\in A$；反过来，满射 $s:B\to A$ 用选择公理为每个 $a\in A$ 挑一个原像，得到单射 $A\to B$。

## Cantor–Bernstein–Schröder 定理

**定理 1.4.2（Cantor–Bernstein–Schröder）** 若存在单射 $f:A\to B$ 与单射 $g:B\to A$，则存在双射 $h:A\to B$。特别地，

$$
\textcolor{green}{|A|\le|B|\ \text{且}\ |B|\le|A|\iff |A|=|B|.}
$$

**证明（Knaster–Tarski 风格构造）。** 递归定义

$$
C_0:=A\setminus g(B),\qquad C_{n+1}:=g\bigl(f(C_n)\bigr)\quad(n\ge0),\qquad
\textcolor{blue}{C:=\bigcup_{n\ge0}C_n}=\bigcup_{n\ge0}(g\circ f)^n(A\setminus g(B)).
$$

可以把它看作单调算子 $X\mapsto(A\setminus g(B))\cup g(f(X))$ 从空集出发迭代得到的最小不动点。现在定义 $h:A\to B$：

$$
h(x)=
\begin{cases}
f(x),& x\in C,\\
g^{-1}(x),& x\notin C.
\end{cases}
$$

这里 $x\notin C$ 时 $x\notin C_0=A\setminus g(B)$，故 $x\in g(B)$；又 $g$ 单射，所以存在唯一的 $y\in B$ 使 $g(y)=x$，记这个 $y$ 为 $g^{-1}(x)$。因此 $h$ 定义良好。

**$h$ 是单射。** 设 $x,x'\in A$ 且 $h(x)=h(x')$。

- 若 $x,x'\in C$，则 $f(x)=f(x')$，由 $f$ 单射得 $x=x'$。
- 若 $x,x'\notin C$，则 $g^{-1}(x)=g^{-1}(x')$；两边用 $g$ 作用得 $x=x'$。
- 若 $x\in C$、$x'\notin C$，记共同值为 $y$。取 $n\ge0$ 使 $x\in C_n$。则
  $$
  x'=g(y)=g(f(x))\in g(f(C_n))=C_{n+1}\subseteq C,
  $$
  与 $x'\notin C$ 矛盾。$x\notin C$、$x'\in C$ 的情形对称。混合情形不可能出现，故 $h$ 单射。

**$h$ 是满射。** 任取 $y\in B$，考察 $x_0:=g(y)\in A$。

- 若 $x_0\notin C$，则 $h(x_0)=g^{-1}(x_0)=y$。
- 若 $x_0\in C$：因为 $x_0=g(y)\in g(B)$，它不在 $C_0=A\setminus g(B)$ 中；而它在 $C=\bigcup_{n\ge0}C_n$ 中，所以存在 $n\ge1$ 使 $x_0\in C_n$。由 $C_n=g(f(C_{n-1}))$，有 $z\in C_{n-1}\subseteq C$ 使 $x_0=g(f(z))$。比较 $g(y)=g(f(z))$ 并用 $g$ 单射，得 $y=f(z)=h(z)$。

所以每个 $y\in B$ 都被取到，$h$ 满射。既是单射又是满射，$h$ 是双射。$\square$

```mermaid
flowchart TD
    A["单射 f: A→B 与 g: B→A"] --> B["C0 = A 去掉 g(B)"]
    B --> C["Cn+1 = g(f(Cn))，C = 并集 Cn"]
    C --> D{"x 在 C 里吗？"}
    D -->|"在"| E["h(x) = f(x)"]
    D -->|"不在"| F["h(x) = g⁻¹(x)：x 在 g(B) 里，原像唯一"]
    E --> G["分情形验证 h 单射、满射"]
    F --> G
    G --> H["A 与 B 等势"]
```

这个证明没有用选择公理：$C$ 是明确写出的迭代并集，$h$ 是明确的分段规则。Cantor–Bernstein 定理在 ZF 中已经成立，这是它格外好用的原因。

## Cantor 定理：幂集总是更大

**定理 1.4.3（Cantor 定理）** 对每个集合 $A$，都有

$$
\textcolor{green}{|A|<|\mathcal P(A)|.}
$$

**证明。** 先有单射 $A\to\mathcal P(A)$，$a\mapsto\{a\}$：若 $\{a\}=\{a'\}$ 则 $a=a'$。故 $|A|\le|\mathcal P(A)|$。

再证明不存在满射 $f:A\to\mathcal P(A)$。反设存在，定义对角线集合

$$
D:=\{x\in A:x\notin f(x)\}\in\mathcal P(A).
$$

由 $f$ 满射，存在 $a\in A$ 使 $D=f(a)$。于是

$$
a\in D\iff a\notin f(a)\iff a\notin D,
$$

矛盾。因此没有满射 $A\to\mathcal P(A)$，当然也没有双射。结合前面的单射，$|A|<|\mathcal P(A)|$。$\square$

注意 $A\to\mathcal P(A)$ 的这条单射和“没有满射”缺一不可：前者给“不大于”，后者排除“等于”。这个证明只用到经典逻辑（对“$a\in D$ 或 $a\notin D$”的排中），不需要 AC。又因为特征函数 $S\mapsto\chi_S$ 给出 $\mathcal P(A)\sim\{0,1\}^A$，所以

$$
|\mathcal P(A)|=|\{0,1\}^A|=2^{|A|},\qquad \textcolor{green}{2^{|A|}>|A|}.
$$

当 $A=\mathbb N$ 时，这再次给出 $\mathfrak c=2^{\aleph_0}>\aleph_0$；当 $A=\mathbb R$ 时，得到 $|\mathcal P(\mathbb R)|=2^{\mathfrak c}>\mathfrak c$。

## 没有最大基数；三分律用 AC

由 Cantor 定理，从任意集合 $A$ 出发，反复取幂集得到严格递增的一串基数：

$$
|A|<|\mathcal P(A)|<|\mathcal P(\mathcal P(A))|<\cdots.
$$

所以$\textcolor{red}{\text{不存在最大的基数}}$；基数一层一层往上，没有顶。也不存在包含所有基数的集合，基数构成真类（proper class，第 3 单元正式展开）。

**定理 1.4.4（基数三分律，用 AC）** 对任意集合 $A,B$，必有 $|A|\le|B|$ 或 $|B|\le|A|$。

**证明思路。** 由选择公理（等价于良序定理），可给 $A$ 与 $B$ 分别安上良序。良序比较定理说：两个良序集合中，必有一个与另一个的某个初段保序同构。这个同构就是单射，于是 $|A|\le|B|$ 或 $|B|\le|A|$。

> [!IMPORTANT] 账本
> Cantor–Bernstein 和 Cantor 定理不需要 AC；三分律这一步用了 AC（经良序定理）。反过来，配合 Hartogs 定理，三分律可以推出每个集合可良序，因此在 ZF 中三分律与 AC 等价。第 2、3 单元会补齐良序比较与 Hartogs 的细节。

有了自反、传递（定义直接给出）、反对称（Cantor–Bernstein 给出）和完全性（三分律给出），基数的大小关系 $\le$ 就像一条真正的全序线：任意两个基数都能比，且不会互相单射却又不相等。

## 动手试试

1. 构造 $(0,1)$ 到 $\mathbb R$ 的显式双射，并验证两个方向复合都是恒等映射。
2. 用“无穷旅馆挪房间”的想法，构造一个显式双射 $[0,1]\to(0,1)$：把 $0,1$ 和 $1/2,1/3,1/4,\ldots$ 挪一挪，其余点不动。
3. 在 $A=\{1,2\}$ 上，令 $f(1)=\{1\}$，$f(2)=\{1,2\}$。按 Cantor 定理证明里的定义算出 $D$，并直接看出 $f$ 不是满射。
4. 用 1.3 节的两条单射与本节定理，证明 $|\mathcal P(\mathbb N)|=|\mathbb R|$。

> [!SUCCESS]- 答案与提示
> 1. 令 $L(x)=\ln\frac{x}{1-x}$（$x\in(0,1)$）。因为 $\frac{x}{1-x}>0$，$L(x)\in\mathbb R$；令 $T(t)=\frac{e^t}{1+e^t}$，则 $0<T(t)<1$。计算得 $L(T(t))=\ln e^t=t$，且 $\frac{T(t)}{1-T(t)}=e^t$ 说明 $T(L(x))=x$。所以 $L$ 是双射。
> 2. 令 $s_n=\frac1{n+2}$（$n=0,1,2,\ldots$），即 $1/2,1/3,1/4,\ldots$。定义 $h(0)=s_0=1/2$，$h(1)=s_1=1/3$，对每个 $n\ge0$ 令 $h(s_n)=s_{n+2}$，其余 $x\in(0,1)\setminus\{s_n\}$ 令 $h(x)=x$。像集覆盖 $(0,1)$：$s_0,s_1$ 分别来自 $0,1$；$s_k$（$k\ge2$）来自 $s_{k-2}$；其余点来自自己。不同情形像不重叠，故为双射。
> 3. $D=\{x\in\{1,2\}:x\notin f(x)\}$。$1\in f(1)=\{1\}$，故 $1\notin D$；$2\in f(2)=\{1,2\}$，故 $2\notin D$。所以 $D=\varnothing$。而 $f$ 的像只有 $\{1\}$ 与 $\{1,2\}$，不含 $\varnothing$，确实不是满射。
> 4. 单射 $\mathcal P(\mathbb N)\to\mathbb R$：$A\mapsto\chi_A\in\{0,1\}^{\mathbb N}$，再经 1.3 节三进制映射 $\Phi$ 落入 $\mathcal C\subseteq[0,1]\subseteq\mathbb R$。单射 $\mathbb R\to\mathcal P(\mathbb N)$：$r\mapsto\{q\in\mathbb Q:q<r\}$，经双射 $\mathbb Q\to\mathbb N$ 搬成 $\mathbb N$ 的子集。由 Cantor–Bernstein 定理，两者等势。
