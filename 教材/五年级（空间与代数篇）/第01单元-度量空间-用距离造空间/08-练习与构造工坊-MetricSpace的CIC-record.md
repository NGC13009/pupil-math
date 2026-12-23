# 1.8 练习与构造工坊：MetricSpace 的 CIC record

小朋友，第 1 单元走到这里，我们已经把“距离”这一件工具从公理一路用到了紧致性、函数空间和一堆怪例子。这一节做两件事：先把整单元的知识混在一起做综合练习，检查哪里还漏风；然后走进构造工坊，把 $(X,d)$ 的三件套——载体、距离函数、距离公理（拆成四条字段）——原原本本写成 CIC 里的 `MetricSpace` record，并说清楚哪些字段是拿来计算的、哪些是拿来证明的。

```mermaid
flowchart LR
  A["1.1 度量公理"] --> B["1.2 开球、开集、闭集"]
  B --> C["1.3 连续映射 ε-δ ⇔ 开集原像开"]
  C --> D["1.4 完备、柯西列、完备化、压缩映射"]
  D --> E["1.5 全有界、列紧、紧致、Heine–Borel"]
  E --> F["1.6 C(X,Y)、一致收敛、Hilbert 立方体"]
  A --> G["1.7 例子：Rⁿ、Cantor 集、离散、p 进"]
  G --> E
  E --> H["1.8 综合练习与 MetricSpace record"]
  style H fill:#dbeafe,stroke:#2563eb
```

## 第一站：全单元综合练习

### A. 判断对错并说明理由

1. 任意度量空间中的有界闭集都是紧致的。
2. 在 $\mathbb R^n$ 中，子集紧致当且仅当它闭且有界。
3. 紧致度量空间上的连续函数一定一致连续。
4. 一致收敛的连续函数列，其极限函数一定连续。
5. 连续函数列若逐点收敛到一个连续函数，则一定一致收敛。
6. 完备且全有界的度量空间一定紧致。
7. 列紧的度量空间一定完备。
8. 无限集配离散度量后，每个子集既开又闭，空间有界、完备，但不紧致。
9. $p$-进度量满足强三角不等式，所以 $(\mathbb Q,d_p)$ 是完备度量空间。

> [!SUCCESS]- 答案与提示
> 1. 错。反例一：无限集 $X$ 配离散度量，$X$ 本身闭、有界（直径 $1$）却不紧致（单点集开覆盖无有限子覆盖）。反例二（环境完备）：$\ell^\infty$ 中闭单位球闭且有界，但 $e^{(k)}$ 两两距离为 $1$，没有收敛子列。正确命题见定理 1.5.7：完备度量空间中紧致 $\Leftrightarrow$ 闭且全有界。
> 2. 对，这就是 Heine–Borel 定理（定理 1.5.6）：$\mathbb R^n$ 完备，有界子集可用有限网格验证全有界，所以闭且有界 $\Leftrightarrow$ 完备且全有界 $\Leftrightarrow$ 紧致。
> 3. 对，定理 1.5.9；证明中用紧致性从开覆盖取出有限子覆盖，使公共 $\delta$ 只依赖 $\varepsilon$。
> 4. 对，定理 1.6.4；证明用 $\varepsilon/3$ 把误差分成“远端 $f_N$、$f_N$ 的连续、近端 $f_N$”三段。
> 5. 错。$f_n(x)=n x(1-x)^n$ 在 $[0,1]$ 上每个 $f_n$ 连续，逐点极限是连续函数 $0$，但
>    $$
>    \|f_n\|_\infty=f_n\Bigl(\frac1{n+1}\Bigr)=\Bigl(\frac n{n+1}\Bigr)^{n+1}\longrightarrow e^{-1}\ne0,
>    $$
>    所以不一致收敛。
> 6. 对，定理 1.5.5 的 $(3)\Rightarrow(1)$。注意账本：一般证明要同时取每个 $k$ 的有限 $1/k$-网，用 AC$_\omega$；若这串网作为数据给定，则不需要选择。
> 7. 对，定理 1.5.5 的 $(2)\Rightarrow(3)$ 之完备性：柯西列取收敛子列，再用子列极限控制全列；不需要选择。
> 8. 对。$0<r\le1$ 时 $B(x,r)=\{x\}$，故每个子集开、其补集也开；直径 $\le1$ 有界；柯西列取 $\varepsilon=1$ 知最终常值，故完备；无限集时单点集开覆盖没有有限子覆盖，不紧致。这说明完备、有界、甚至“拓扑上很细”都不能代替全有界。
> 9. 错。强三角不等式只说明 $d_p$ 是超度量，和完备性是两件事。以 $p\equiv\pm1\pmod8$ 为例，$\sqrt2$ 可在 $\mathbb Q_p$ 中由有理数逼近，得到 $d_p$-柯西列但在 $\mathbb Q$ 中无极限；$(\mathbb Q,d_p)$ 的完备化是 $\mathbb Q_p$（第 6.8 节）。

### B. 计算与构造

1. 在 $\mathbb R$ 中给出 $(0,1)$ 的一个开覆盖且无有限子覆盖；再说明 $\mathbb Q\cap[0,1]$ 在 $\mathbb Q$ 中不是紧致的（可用序列说明）。
2. 判断下列空间的紧致性、完备性、全有界性（简短写理由）：
   (a) $(0,1]$ 配通常度量；(b) $\mathbb Z$ 配通常度量；(c) Cantor 集 $C$；(d) $\mathbb Q$ 配通常度量；(e) $[0,1]$ 配离散度量。
3. 设 $(X,d)$ 全有界。对每个 $n\ge1$ 取有限 $1/n$-网 $F_n$（说明这一步用了什么选择原则），证明 $D=\bigcup_{n\ge1}F_n$ 是可数稠密子集；如果 $X$ 不可数，$D$ 与 $X$ 能等势吗？
4. 在 $C([0,1],\mathbb R)$ 配 $d_\infty$ 中，计算 $d_\infty(x,x^2)$；并判断 $f_n(x)=x^n/n$ 是否一致收敛到 $0$。

> [!SUCCESS]- 答案与提示
> 1. 取 $\mathcal U=\{(1/n,1):n\ge2\}$。对任意 $x\in(0,1)$，取 $n$ 使 $1/n<x$，则 $x\in(1/n,1)$，故覆盖 $(0,1)$。若取有限个 $(1/n_1,1),\dots,(1/n_m,1)$，令 $N=\max n_i$，它们的并是 $(1/N,1)$（较小下界 $1/N$ 的那个区间含其余区间），而 $1/(N+1)\in(0,1)$ 不在其中，故无有限子覆盖。  
>    $\mathbb Q\cap[0,1]$：取 $r_n=\lfloor 10^n\sqrt2/2\rfloor/10^n\in\mathbb Q\cap[0,1]$，则 $r_n\to\sqrt2/2$ 于 $\mathbb R$。若 $\mathbb Q\cap[0,1]$ 中有收敛子列收敛到 $q\in\mathbb Q$，在 $\mathbb R$ 中它仍收敛到 $\sqrt2/2$，极限唯一性迫使 $q=\sqrt2/2\notin\mathbb Q$，矛盾。因此它不列紧，由定理 1.5.5 不紧致。
> 2. (a) 不完备（$1/n$ 柯西、极限 $0\notin(0,1]$），全有界（是 $[0,1]$ 的子集），不紧致（不完备；或开覆盖 $\{(1/n,1]:n\ge2\}$ 无有限子覆盖）。  
>    (b) 完备（$\mathbb Z$ 在 $\mathbb R$ 中闭）；不全有界（取 $\varepsilon=1/2$，每个球只含一个整数，有限个盖不住 $\mathbb Z$）；不紧致（列 $\{n\}$ 无收敛子列）。  
>    (c) 紧致（$[0,1]$ 中闭且有界，Heine–Borel）；完备、全有界（紧致推出，定理 1.5.5）。  
>    (d) 不完备（有理数柯西列可趋于无理数）；不全有界（含有任意大的整数，全有界必有界）；不紧致（不列紧/不全有界）。  
>    (e) 完备（离散度量总完备）；不全有界（$[0,1]$ 无限，$\varepsilon=1/2$ 时每个球只含一个点）；不紧致（无限离散不紧致）。
> 3. 对每个 $n$ 选一个 $F_n$，这是同时对可数多个非空集合取点，用**可数选择 AC$_\omega$**；若这串 $F_n$ 连同每个 $F_n$ 的有限枚举都已作为数据给定，则不用选择。每个 $F_n$ 有限；若只给定有限集序列而未给枚举，为每个 $F_n$ 选一个编号也属于对可数多个非空集合取点，仍由 AC$_\omega$ 覆盖。有了枚举，可数多个有限集的并 $D$ 可数（可按“先按 $n$、再按 $F_n$ 的枚举编号”排序）。任给 $x\in X$ 和 $\varepsilon>0$，取 $n>1/\varepsilon$，由 $F_n$ 是 $1/n$-网，存在 $f\in F_n\subseteq D$ 使 $d(x,f)<1/n<\varepsilon$，所以 $D$ 在 $X$ 中稠密。若 $X$ 不可数，$D$ 不可能与 $X$ 等势（可数 $\ne$ 不可数），所以 $D\subsetneq X$ 是“可数的稠密骨架”。
> 4. $d_\infty(x,x^2)=\sup_{x\in[0,1]}(x-x^2)$。$x-x^2$ 在 $x=1/2$ 取最大值 $1/4$，所以距离为 $1/4$。对 $f_n(x)=x^n/n$，$\|f_n\|_\infty=\sup_{[0,1]}x^n/n=1/n\to0$，所以 $f_n$ 一致收敛到 $0$。

### C. 证明与论述

1. 证明：紧致度量空间 $X$ 上的连续函数 $f:X\to\mathbb R$ 有界，并且一致连续。
2. 写出“一致极限保持连续”（定理 1.6.4）的 $\varepsilon/3$ 证明，并举一个去掉“一致”后极限仍连续但收敛不一致的反例。
3. 逻辑账本填空：下面每条结论在本书当前证明路线下用到哪些逻辑/选择原则？（填：只用经典逻辑 LEM、可数依赖选择 DC、可数选择 AC$_\omega$、选择公理 AC、不需要选择）
   - (a) Heine–Borel：$\mathbb R^n$ 中闭且 $\Rightarrow$ 紧致（用显式网格）；
   - (b) 紧致 $\Rightarrow$ 列紧；
   - (c) 列紧 $\Rightarrow$ 全有界；
   - (d) 完备 + 全有界 $\Rightarrow$ 紧致（只知网存在，未给定）；
   - (e) Hilbert 立方体紧致（对角线 + 显式网格证明）；
   - (f) Hilbert 立方体紧致（改用 Tychonoff 定理）；
   - (g) $Y$ 完备时 $C_b(X,Y)$ 完备。

> [!SUCCESS]- 答案与提示
> 1. 有界：对每个 $m\ge1$，集合 $f^{-1}((-m,m))$ 是开集（$f$ 连续，$(-m,m)$ 开），它们覆盖 $X$；由 $X$ 紧致取有限个，例如 $m_1<\dots<m_k$，则对所有 $x$ 有 $|f(x)|<m_k$，所以 $f$ 有界。一致连续：由定理 1.5.9（紧致定义域上的连续函数一致连续）；那里用上确界 $\delta(x)$ 一次定出半径，只记经典逻辑与实数完备性，不必逐个选 $\delta_x$。
> 2. 证明见定理 1.6.4：任给 $x_0$ 和 $\varepsilon>0$，由一致收敛取 $N$ 使所有 $x$ 满足 $d_Y(f_N(x),f(x))<\varepsilon/3$；$f_N$ 在 $x_0$ 连续给出 $\delta>0$ 使 $d_X(x,x_0)<\delta$ 时 $d_Y(f_N(x),f_N(x_0))<\varepsilon/3$；于是
>    $$
>    d_Y(f(x),f(x_0))\le d_Y(f(x),f_N(x))+d_Y(f_N(x),f_N(x_0))+d_Y(f_N(x_0),f(x_0))<\varepsilon.
>    $$
>    反例：$f_n(x)=n x(1-x)^n$ 在 $[0,1]$ 上逐点收敛到连续函数 $0$，但 $\|f_n\|_\infty\to e^{-1}\ne0$，故不一致收敛。
> 3. (a) 显式网格 + Heine–Borel 的证明只需 LEM 和实数完备性（网格点可由界、$N$ 显式取）；若把它接到“完备 + 全有界 $\Rightarrow$ 紧致”的一般存在形式，则要 AC$_\omega$，但网格显式给出时不用选择。  
>    (b) 只用 LEM：反证、开覆盖取有限子覆盖、自然数取最小下标。  
>    (c) DC：递归地从非空集合 $X\setminus\bigcup_{i\le n}B(x_i,\varepsilon)$ 中取 $x_{n+1}$。  
>    (d) AC$_\omega$：对每个 $k$ 选有限 $1/k$-网 $F_k$（网已经作为一串数据给出时不需要）。  
>    (e) 只用 LEM（外加本册的实数完备性）：每一步“左半含无穷多项就取左，否则取右”“取最小下标”都是规范操作；全有界用显式网格，完备性逐坐标取极限，最后用定理 1.5.5 的 $(3)\Rightarrow(1)$ 时网已显式。  
>    (f) AC：Tychonoff 定理断言任意乘积紧致空间紧致，用选择公理（第 3.2 节）。  
>    (g) 不需要选择：固定 $x$ 的极限由 $Y$ 完备性存在且唯一，$\varepsilon/2$ 估计逐点进行；连续由定理 1.6.4。

### D. 基础回访（1.1–1.4）

1. 在 $X=\mathbb R^2$ 上定义 $d\bigl((x_1,x_2),(y_1,y_2)\bigr)=|x_1-y_1|$。验证它是伪度量；写出等价类 $[(x_1,x_2)]$ 与商度量 $\bar d$，并说明商空间等距于 $\mathbb R$。
2. 在 $\mathbb R$ 中，求 $A=(0,1]\cup\{2\}$ 的内部 $\mathring A$、闭包 $\overline A$ 与边界 $\partial A$，并判断 $A$ 是开集、闭集还是都不是。
3. 叙述 Banach 压缩映射定理的结论。取 $X=\mathbb R$、$f(x)=\frac{x}{2}+1$、$x_0=0$，求不动点 $x^*$ 与迭代 $x_{n+1}=f(x_n)$ 的通项，并核对误差估计 $|x_n-x^*|\le\frac{q^n}{1-q}|x_1-x_0|$（$q$ 为压缩常数）。

> [!SUCCESS]- 答案与提示
> 1. $d\ge0$；$d((x_1,x_2),(x_1,x_2))=0$；对称；三角不等式就是实数绝对值的三角不等式 $|x_1-z_1|\le|x_1-y_1|+|y_1-z_1|$。但当 $x_2\ne y_2$ 而 $x_1=y_1$ 时 $d=0$，所以它是伪度量而非度量。等价关系：$(x_1,x_2)\sim(y_1,y_2)\iff x_1=y_1$，等价类 $[(x_1,x_2)]=\{(x_1,t):t\in\mathbb R\}$ 是竖直线。商度量 $\bar d([(x_1,x_2)],[(y_1,y_2)])=d((x_1,x_2),(y_1,y_2))=|x_1-y_1|$ 不依赖代表元中第二坐标的选取；映射 $[(x_1,x_2)]\mapsto x_1$ 是到 $\mathbb R$ 的双射且
>    $$
>    |x_1-y_1|=\bar d([(x_1,x_2)],[(y_1,y_2)]),
>    $$
>    所以商空间与 $(\mathbb R,|\cdot|)$ 等距。
> 2. 内部 $\mathring A=(0,1)$：对 $x\in(0,1)$ 可取 $\min\{x,1-x\}$ 为半径的球含于 $A$；$0\notin A$；$1$ 的任何球 $(1-r,1+r)$ 含大于 $1$ 的点不在 $A$；$2$ 的任何球 $(2-r,2+r)$ 含 $2+r/2\notin A$，所以 $1,2$ 都不在内部。闭包 $\overline A=[0,1]\cup\{2\}$：$0$ 是 $A$ 中点 $1/n\to0$ 的极限；$[0,1]\setminus\{0,1\}$ 与 $2$ 本来就在 $A$；$1$ 也在 $A$，从而在闭包；而 $\overline A$ 之外的点（$x<0$、$1<x<2$ 或 $x>2$）有足够小的邻域与 $A$ 不交。边界 $\partial A=\overline A\setminus\mathring A=\{0,1,2\}$。$A$ 不是开集（$1$ 附近有球外点），也不是闭集（$0\in\overline A\setminus A$）。
> 3. Banach 压缩映射定理（定理 1.4.10）：非空完备度量空间 $(X,d)$ 上若 $f:X\to X$ 满足 $d(fx,fy)\le q\,d(x,y)$（$0\le q<1$），则 $f$ 有唯一不动点 $x^*$（$f(x^*)=x^*$），且对任意 $x_0\in X$，迭代 $x_{n+1}=f(x_n)$ 收敛到 $x^*$。这里 $f(x)=x/2+1$，压缩常数 $q=1/2$；解 $x=x/2+1$ 得 $x^*=2$。由 $x_{n+1}=\frac{x_n}{2}+1$、$x_0=0$ 归纳可得
>    $$
>    x_n=2\bigl(1-2^{-n}\bigr),
>    $$
>    验证：$n=0$ 时 $x_0=0$；若 $x_n=2(1-2^{-n})$，则 $x_{n+1}=1-2^{-n}+1=2-2^{-n}=2(1-2^{-(n+1)})$。误差 $|x_n-2|=2^{1-n}$；另一方面 $|x_1-x_0|=1$，$\frac{q^n}{1-q}|x_1-x_0|=\frac{2^{-n}}{1/2}=2^{1-n}$，正好取等号。

## 第二站：构造工坊——`MetricSpace` 的 CIC record

一年级说“度量空间是一个集合 $X$ 加一个函数 $d:X\times X\to\mathbb R$，满足四条公理”。在 CIC 里，集合变成类型，函数变成数据字段，公理变成命题字段。假设我们已经有一个非负实数类型 `NNReal`（带常量 `zero`、`one`，加法 `add`、乘法 `mul`，关系 `le` 与 `lt`；它可以是构造性实数的非负部分，也可以是经典实数的子类型）。下面是教学伪代码，不声称在具体 Coq 版本上编译通过。

```coq
Record MetricSpace : Type := {
  carrier : Type;
  dist : carrier -> carrier -> NNReal;

  dist_self :
    forall x : carrier, dist x x = zero;
  dist_pos :
    forall x y : carrier, x <> y -> lt zero (dist x y);
  dist_sym :
    forall x y : carrier, dist x y = dist y x;
  dist_tri :
    forall x y z : carrier,
      le (dist x z) (add (dist x y) (dist y z))
}.
```

一行一行读：

- `carrier : Type` 是承载点的类型。它不是命题，而是数据；它的居民写成 `x : X.(carrier)`。
- `dist : carrier -> carrier -> NNReal` 是距离函数，输入两点，返回一个非负实数数据。**可计算性住在这里：** 如果 `NNReal` 取构造性实数（用柯西逼近程序表示），`dist` 可以逐点算出任意精度的近似值；如果 `NNReal` 取经典实数 `R`，`dist` 可能用排中律定义，能证明但未必可计算。公理里没有要求能判定 `dist x y = zero`。
- `dist_self`、`dist_pos`、`dist_sym`、`dist_tri` 的最外层都是 `Prop`，是证明字段。`x <> y` 是 `x = y -> False` 的缩写，仍是命题，不是布尔值，所以不需要可判定相等。四条公理合起来就是：自距离为零、不同点距离严格为正、对称、三角不等式。注意在经典逻辑下，`dist_pos` 与“`dist x y = zero -> x = y`”配合 `dist_self` 与非负性可以互推；但在 CIC 的直觉主义逻辑下，后者只能推出 `x <> y -> dist x y <> zero`，要得到严格不等式 `lt zero (dist x y)` 还需要 `NNReal` 的额外序性质（如 located 或可判定）；反过来从 `dist_pos` 只能得到 `dist x y = zero -> ¬¬(x = y)`，也不能直接消去双重否定。我们直接选 `dist_pos` 作为公理，因为更容易看出“不同点严格分开”，也避开了这些额外要求。

**为什么有些东西必须住 `Prop`，有些必须住 `Type`？**

- `carrier` 不能放在 `Prop`：`Prop` 里的证明是不区分证明的（proof irrelevance），而且一般命题（例如作为任意类型变元的命题）不能大消去到 `Type`/`Set` 去造数据（只有 `False`、等式等单构造子归纳有 singleton elimination 例外，如 `False_rect`、`eq_rect`）；把点类型放在 `Prop` 会把“有很多点的空间”压成最多一个点，更无法做 `dist` 返回数据。
- `dist` 不能返回 `Prop` 谓词：我们要的是距离的数值近似，是计算对象；若 `dist x y` 只是一个命题，就丢掉了“差多少”的数据。
- 四条公理放在 `Prop` 正好：证明只需被类型检查器核对，写程序提取（extraction）时会被擦除，不拖累计算；反过来，证明里也不能靠“检查公理是否成立”来分支算距离。
- 要得到可计算的存在（比如开球半径、连续性的 $\delta$），必须把存在写成 `Type` 里的 `sig`（`{ r : NNReal | ... }`），不能只写 `Prop` 里的 `exists r, ...`；从 `exists` 的证明不能一般地提取出 `r` 来算。

有了 record，开球、开集、连续、等距都可以像一年级定义集合那样直接写：

```coq
Definition ball (X : MetricSpace) (x : X.(carrier)) (r : NNReal)
  : X.(carrier) -> Prop :=
  fun y => lt (X.(dist) x y) r.

Definition is_open (X : MetricSpace) (U : X.(carrier) -> Prop) : Prop :=
  forall x : X.(carrier), U x ->
    exists r : NNReal,
      lt zero r /\
      forall y : X.(carrier), ball X x r y -> U y.

Definition continuous (X Y : MetricSpace)
  (f : X.(carrier) -> Y.(carrier)) : Prop :=
  forall x : X.(carrier), forall eps : NNReal,
    lt zero eps ->
    exists delta : NNReal,
      lt zero delta /\
      forall y : X.(carrier),
        lt (X.(dist) x y) delta -> lt (Y.(dist) (f x) (f y)) eps.

Definition isometry (X Y : MetricSpace)
  (f : X.(carrier) -> Y.(carrier)) : Prop :=
  forall x y : X.(carrier),
    Y.(dist) (f x) (f y) = X.(dist) x y.
```

这里 `ball X x r` 的类型是 `X.(carrier) -> Prop`（它在 `Type` 里，因为是一个函数；但输出是命题）；`is_open`、`continuous` 的最外层是 `Prop`。注意 `is_open` 里的 `exists r` 是 `Prop` 里的存在：它保证有半径，但不提供一个可计算的选半径算法。若想算，就换成 `is_open_data`：

```coq
Definition is_open_data (X : MetricSpace) (U : X.(carrier) -> Prop) : Type :=
  forall x : X.(carrier), U x ->
    { r : NNReal | lt zero r /\ forall y, ball X x r y -> U y }.
```

`{ r : NNReal | ... }` 是 `sig` 类型，居民是“半径 + 它满足性质的证明”的一对数据，住在 `Type`/`Set`。这就是构造性分析与 Bishop 风格（第 11.6 节）的分水岭：同一句“存在半径”，写在 `Prop` 里是纯证明义务，写在 `sig` 里是可提取的算法数据。当然，`is_open_data` 更难构造，有时还要额外条件（例如在紧致空间上由有限子覆盖能造出统一模数）。

最后记宇宙层级：如果 `carrier : Type@{i}`，那么 `MetricSpace` 的完整类型要写在更高的 `Type@{i+1}`（或更高），因为它把“一个类型”作为字段收进来了。简化的教学写法只写 `Type`；若强行让 `MetricSpace` 与 `carrier` 住在同一个固定层 `Type@{i}`，就会要求 `Type@{i} : Type@{i}` 类型的自指，宇宙层级正是用来挡住这种循环的。

### 工坊练习

1. 不看正文，默写 `MetricSpace` record 的全部字段名与字段类型，并标出哪些字段住在 `Type`、哪些住在 `Prop`。
2. 错版诊断：
   (a) 把 `carrier` 写成 `carrier : Prop` 会丢什么？
   (b) 把 `dist` 写成 `dist : carrier -> carrier -> Prop` 会丢什么？
   (c) 删掉 `dist_self`，只保留 `dist_pos : forall x y, x <> y -> lt zero (dist x y)`，并保留 `dist_sym`、`dist_tri`，还能保证是度量吗？给出反例或证明。
3. 判断下列项/字段的最外层住在 `Prop` 还是 `Type`，并说明它是数据还是命题：`carrier`、`dist`、`dist_self`、`dist_pos`、`ball X x r`、`is_open X U`、`continuous X Y f`。
4. 写出 `is_open_data` 与“可计算连续性”的签名 `continuous_data`（要求把每个 `exists delta` 换成 `sig` 数据）；说明从 `continuous` 的证明能不能直接得到 `continuous_data`，以及要得到后者需要多交什么。
5. 写出 `uniformly_continuous` 和 `lipschitz` 两个定义的 CIC 类型签名（`Prop` 版），并在纸上证明：`lipschitz` $\Rightarrow$ `uniformly_continuous` $\Rightarrow$ `continuous`。注意量词顺序：一致连续的 $\delta$ 只依赖 $\varepsilon$。
6. 若 `carrier : Type@{i}`，`MetricSpace` 应写在哪一层？如果把 `MetricSpace` 硬写进 `Type@{i}`，宇宙规则会报什么矛盾？
7. 在 `bool` 上构造离散度量。假设 `eqb_dec : forall x y : bool, {x = y} + {x <> y}`，写出 `bool_dist : bool -> bool -> NNReal` 的 `match` 定义，并给出 `MetricSpace` 四个公理字段的证明思路。再说明：对任意类型 `A`，为什么不能直接写 `if x = y then zero else one` 作为 `dist`？
8. 逻辑账本与类型检查：为什么 `MetricSpace` 的 record 能“检查公理证明”，却不能替我们判断 `dist x y = zero` 是否成立？把本单元至少三处使用 LEM/DC/AC$_\omega$/AC 的定理列出来，并各写一句账本。

> [!SUCCESS]- 答案与提示
> 1. 字段：
>    ```coq
>    carrier : Type;
>    dist : carrier -> carrier -> NNReal;
>    dist_self : forall x : carrier, dist x x = zero;
>    dist_pos : forall x y : carrier, x <> y -> lt zero (dist x y);
>    dist_sym : forall x y : carrier, dist x y = dist y x;
>    dist_tri : forall x y z : carrier,
>      le (dist x z) (add (dist x y) (dist y z)).
>    ```
>    `carrier : Type` 是类型（住在 `Type`）；`dist` 的类型以 `NNReal : Type` 收尾，是数据函数（最外层住在 `Type`）；`dist_self`、`dist_pos`、`dist_sym`、`dist_tri` 的类型都以 `Prop` 收尾，是命题/证明字段，住在 `Prop`。
> 2. (a) `carrier : Prop` 把点类型放进证明层：`Prop` 有 proof irrelevance，不能承载多个可区分的数据点；而且一般命题（这里是作为类型变元的 `carrier`）不能大消去到 `Type` 去造 `dist` 数据（仅 `False`、等式等单构造子有消去例外）；这样得到的“空间”失去承载对象，无法做计算。(b) `dist : carrier -> carrier -> Prop` 把数值变成命题，丢掉了距离的数值/逼近数据，开球里的 `lt ... r`、三角不等式里的加法都无从谈起，也不能计算距离。(c) 不行。反例：令所有 $x,y$ 的 `dist x y = one`（常数 $1$）。`dist_pos` 对 $x\ne y$ 成立（$0<1$），`dist_sym` 成立，`dist_tri` 也成立（$1\le1+1$），但没有 `dist_self` 时 $d(x,x)=1\ne0$，不是度量。所以 `dist_self` 不能省。
> 3. `carrier`：最外层 `Type`，数据（一个类型）；`dist`：最外层 `Type`，数据（函数）；`dist_self`、`dist_pos`：最外层 `Prop`，命题/证明；`ball X x r`：类型是 `X.(carrier) -> Prop`，它本身是函数，住在 `Type`，把它作用到 `y` 后得到的 `ball X x r y` 才是 `Prop`；`is_open X U`：最外层 `Prop`，命题；`continuous X Y f`：最外层 `Prop`，命题。
> 4. 一种写法：
>    ```coq
>    Definition is_open_data (X : MetricSpace) (U : X.(carrier) -> Prop) : Type :=
>      forall x : X.(carrier), U x ->
>        { r : NNReal | lt zero r /\ forall y, ball X x r y -> U y }.
>
>    Definition continuous_data (X Y : MetricSpace)
>      (f : X.(carrier) -> Y.(carrier)) : Type :=
>      forall x : X.(carrier), forall eps : NNReal,
>        lt zero eps ->
>        { delta : NNReal |
>          lt zero delta /\
>          forall y : X.(carrier),
>            lt (X.(dist) x y) delta -> lt (Y.(dist) (f x) (f y)) eps }.
>    ```
>    从 `continuous` 的 `Prop` 证明一般**不能**直接得到 `continuous_data`：`continuous` 里是 `exists delta`（`ex` 在 `Prop`），CIC 不允许把 `Prop` 的 `exists` 大消去到 `Type` 取出一个 `delta` 来计算（需要额外选择公理，或把数据作为假设）；要得到 `continuous_data`，必须真的给出选 `delta` 的规则（例如借助可判定/数值搜索）或把它作为额外数据交进来。这正是构造性分析里“证明存在”和“给出算法”的差别。
> 5. 签名：
>    ```coq
>    Definition uniformly_continuous (X Y : MetricSpace)
>      (f : X.(carrier) -> Y.(carrier)) : Prop :=
>      forall eps : NNReal, lt zero eps ->
>        exists delta : NNReal, lt zero delta /\
>          forall x y : X.(carrier),
>            lt (X.(dist) x y) delta ->
>            lt (Y.(dist) (f x) (f y)) eps.
>
>    Definition lipschitz (X Y : MetricSpace) (L : NNReal)
>      (f : X.(carrier) -> Y.(carrier)) : Prop :=
>      forall x y : X.(carrier),
>        le (Y.(dist) (f x) (f y)) (mul L (X.(dist) x y)).
>    ```
>    证明思路：设 `f` 是 $L$-Lipschitz。给定 $\varepsilon>0$，取 $\delta>0$ 使 $(L+1)\delta<\varepsilon$（例如在实数中取 $\delta=\varepsilon/(2(L+1))$ 即可）。若 $d_X(x,y)<\delta$，则
>    $$
>    d_Y(fx,fy)\le L\,d_X(x,y)\le(L+1)d_X(x,y)<(L+1)\delta<\varepsilon,
>    $$
>    第二步用了 $d_X(x,y)\ge0$ 与 $L\le L+1$。这个 $\delta$ 只依赖 $\varepsilon,L$，对所有 $x,y$ 通用，所以 `uniformly_continuous`。一致连续推出连续：给定 $x,\varepsilon$，取一致连续给出的 $\delta$，它对所有 $x,y$ 成立，当然对固定 $x$ 成立；所以 `continuous`。反方向一般不成立（例如 $x^2$ 在 $\mathbb R$ 上）。
> 6. `MetricSpace` 应写在 `Type@{i+1}`（至少比 `carrier : Type@{i}` 高一层），因为它把 `carrier` 这个类型作为字段。若硬写在 `Type@{i}`，就会和“`carrier : Type@{i}` 的类型住在 `Type@{i+1}`”冲突，相当于要求 `Type@{i}` 住在自己这一层（类型的类型包含自身），宇宙层级正是用来挡住这种循环、保持系统一致的。
> 7. 离散度量：
>    ```coq
>    Definition bool_dist (x y : bool) : NNReal :=
>      match eqb_dec x y with
>      | left  _ => zero
>      | right _ => one
>      end.
>    ```
>    这里沿用 `NNReal` 的 `one`，并假设 `lt zero one` 已知。公理证明思路：`dist_self`：对 $x=x$，`eqb_dec x x` 只能落在 `left`（若是 `right` 会给出 $x\ne x$，由 `right` 携带的 $x\ne x$ 得 `False`，用 `False` 消去），所以 `bool_dist x x` 归约到 `zero`（更规范地：对 `eqb_dec x x` 做 `match`，`right h` 分支由 `h eq_refl` 得 `False` 消去）。`dist_pos`：若 $x\ne y$，`eqb_dec x y` 不可能是 `left`（否则 $x=y$ 与假设矛盾），故在 `right` 分支得 `dist x y = one`，需要 `zero < one`。`dist_sym`：按 $x=y$ 与否分类；相等时两边都是 `zero`，不等时两边都是 `one`。`dist_tri`：若 $x=z$，左边 $0\le$ 右边（非负性）；若 $x\ne z$，则 $x\ne y$ 与 $y\ne z$ 至少一个成立，右边至少一项为 `one`，故右边 $\ge one=$ 左边。  
>    对任意类型 `A`，`x = y` 是 `Prop`（命题），不是布尔值；单独有 `x = y` 的证明时只能作等式消去（`eq_rect` 等单构造子消去例外），拿不到“不相等”分支的数据。CIC 里不能直接写 `if x = y then ... else ...` 来返回 `NNReal` 数据，因为这里缺少判断相等与否的判决数据（排中律/可判定相等不自动成立；`Prop` 的证明也不携带可计算信息）。要写这个 `if`，必须额外交来可判定相等的数据 `eq_dec : forall x y : A, {x = y} + {x <> y}`（`sumbool` 住在 `Type`），再用 `match` 分支。
> 8. `MetricSpace` 的 record 字段里，四条公理是 `Prop` 的证明项，类型检查器只能核对“你交来的证明项类型是否正确”；它不会也没法替你对任意 `dist x y` 做数值计算或判断是否等于 `zero`，因为 `dist x y = zero` 是命题而非可判定布尔值，且 `dist` 若用经典实数甚至未必可计算。要判定或求近似，需要另外提供可判定比较/逼近算法（如构造性实数的 `NNReal` 与 `lt` 的判定数据，或数值程序）。账本举例：  
>    - 定理 1.5.5（紧致 ⇔ 列紧 ⇔ 完备且全有界）：紧致⇒列紧只用 LEM；列紧⇒全有界用 DC；完备且全有界⇒紧致用 AC$_\omega$（网给定则免）。  
>    - 定理 1.6.7（Hilbert 立方体紧致）：对角线 + 显式网格只用 LEM；若走 Tychonoff 定理路线则记 AC（第 3.2 节）。  
>    - 定理 1.5.9（紧致定义域上连续⇒一致连续）：用上确界规范选 $\delta(x)$，只用 LEM 与实数上确界存在；若逐个点选 $\delta_x$ 则要记 AC。  
>    - 第 1.7 节 p-进度量：$(\mathbb Q,d_p)$ 不完备，完备性要到第 6.8 节用完备化构造 $\mathbb Q_p$，那里会再说选择账。
