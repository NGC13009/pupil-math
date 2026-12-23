# 项目七 在 $L^2$ 上验证 Riesz 表示，或算 $C([0,1])'$ 的测度表示

小朋友，在有限维的 $\mathbb R^n$ 里，每个线性泛函都长成“和某个向量做点积”：$f(x)=x\cdot y$。到了无限维的 Hilbert 空间，这件事还成立吗？Riesz 表示定理给出的回答出人意料地好：只要 $f$ 是**连续**线性泛函，就一定有唯一的 $y$ 使 $f(x)=\langle x,y\rangle$。可是如果换成 $C([0,1])$ 配上确界范数，主角就不再是函数 $y$，而变成了**测度** $\mu$：$f\mapsto\int f\,d\mu$。这一回，我们先把 Riesz 表示定理在 Hilbert 空间（特别是 $L^2$）里完整证一遍，再看 $C([0,1])$ 的连续对偶怎样由 Riesz–Markov 定理变成测度。

（说明：按全册约定，连续对偶记 $V'$，代数对偶记 $V^*$。下文统一写 $C([0,1])'$，它与代数对偶 $C([0,1])^*$ 不是同一个空间，不要混淆。）

## 项目目标

完成这个项目后，你要能独立做到：

1. 写清全册的内积约定（对第一变量线性、对第二变量共轭线性），并验证对每个 $y\in H$，$\Lambda_y(x)=\langle x,y\rangle$ 是连续线性泛函且 $\|\Lambda_y\|=\|y\|$（复情形还要指出 $y\mapsto\Lambda_y$ 是共轭线性的）；
2. 写出并证明投影定理：Hilbert 空间中闭子空间 $M$ 都有正交分解 $H=M\oplus M^\perp$；
3. 证明 Riesz 表示定理：对 $f\in H'$，存在唯一 $y\in H$ 使 $f(x)=\langle x,y\rangle$，并且 $\|f\|=\|y\|$；说清实情形是线性等距同构、复情形是共轭线性等距同构；
4. 在 $L^2([0,1])$、$L^2(\mathbb R)$、$\ell^2$ 上把表示元具体算出来，并判断哪些常见泛函不连续或无定义（例如 $L^2$ 上的点值在几乎处处相等类上无良定义，限制在连续子空间上按 $L^2$ 范数不连续）；
5. 陈述 $C([0,1])$ 的 Riesz–Markov 定理，写出求值、积分、点质量组合等例子，算总变差范数，并说明导数泛函为什么不对应有限测度；
6. 写清账本：投影定理的极小化序列用了什么选择原则，$L^2$ 完备性、Riesz–Markov 又用了什么。

## 任务与交付

- **形式**：个人或双人完成；书面报告 4–6 页，8–10 分钟讲解，答辩；另交一张“$L^2$ 表示元 vs $C([0,1])$ 测度”对照表。
- **必做**：
  1. 写出内积约定与 Cauchy–Schwarz 不等式，验证 $\Lambda_y$ 连续且 $\|\Lambda_y\|=\|y\|$；
  2. 证明投影定理（存在性用极小化序列 + 平行四边形法则，正交性用二次函数，唯一性用 $M\cap M^\perp=\{0\}$）；
  3. 证明 Riesz 表示定理（核 $\ker f$ 闭且真，取 $z\in(\ker f)^\perp\setminus\{0\}$，构造 $y=\overline{f(z)}/\|z\|^2\,z$）；
  4. 在 $L^2([0,1])$ 上算至少三个表示元，并说明点值 $f\mapsto f(1/2)$ 在 $L^2([0,1])$ 的几乎处处相等类上没有良定义，且限制在连续函数子空间上按 $L^2$ 范数不连续（因而没有 Riesz 表示元）；
  5. 写出 $C([0,1])'$ 的 Riesz–Markov 陈述，算 $\delta_a$、$w(t)\,\mathrm dt$、$2\delta_0-\delta_{1/2}+3t\,\mathrm dt$ 三个例子的范数，并证明导数泛函 $f\mapsto f'(0)$ 在 $C^1([0,1])$ 上按 $C([0,1])$ 的上确界范数无界，因而不能延拓为 $C([0,1])$ 上的连续线性泛函；
  6. 写出账本：哪里用可数选择 $\mathrm{AC}_\omega$（说明这里不需要依赖选择 $\mathrm{DC}$）、哪里用完备性、哪里用 Hahn–Banach/AC。
- **进阶（加分）**：证明 $L^2([0,1])$ 中泛函 $\Lambda(f)=\int_0^1 f(t)\ln t\,\mathrm dt$ 的表示元是 $g(t)=\ln t$，并算 $\|\Lambda\|$（已知 $\int_0^1(\ln t)^2\mathrm dt=2$）；或者证明在实 $L^2([0,1])$ 中 $t^2$ 到闭子空间 $\operatorname{span}\{1,t\}$ 的正交投影是 $t-\frac16$，并算距离。（说明：第二项与工作坊任务 2 及其解答重复，选作加分时须更换被投影函数或闭子空间并独立重写证明，不能照抄；第一项是本项目新增拓展。）
- **硬规矩**：不许把内积公约写反；在复空间里不许写“$y\mapsto\Lambda_y$ 是复线性的”；不许把 Riesz 定理写成“$H$ 的代数对偶 $H^*\cong H$”；连续性的每一步估计都要写出来，不能一句“连续”带过；用到选择原则的地方要写明。
- **交付物**：4–6 页报告 + 对照表（至少比较：$L^2([0,1])$ 上的对偶、$C([0,1])$ 上的对偶、点值泛函在两边的命运、表示元是什么）+ 8–10 分钟讲解。

> [!NOTE] 关于项目七的两条路线
> 本项目把大纲里的两条路线都写全：Riesz 表示定理（路线 A）给出完整证明，Riesz–Markov（路线 B）给出准确的测度论陈述、例子、唯一性与证明地图。报告答辩时可以任选一条作为主线，另一条放进对照表；两边合起来看，“$L^2$ 的对偶还是 $L^2$，$C([0,1])$ 的对偶是测度”这件事会格外清楚。

## 数学内核：从投影定理到测度

### 约定与 Cauchy–Schwarz

本项目的 $\mathbb K$ 表示 $\mathbb R$ 或 $\mathbb C$。Hilbert 空间 $H$ 是 $\mathbb K$ 上的向量空间，配一个内积 $\langle\cdot,\cdot\rangle:H\times H\to\mathbb K$，满足：

- 对第一变量线性：$\langle\alpha x+\beta z,y\rangle=\alpha\langle x,y\rangle+\beta\langle z,y\rangle$；
- 对第二变量共轭线性：$\langle x,\alpha y+\beta w\rangle=\overline\alpha\langle x,y\rangle+\overline\beta\langle x,w\rangle$；
- 共轭对称：$\langle y,x\rangle=\overline{\langle x,y\rangle}$；
- 正定：$\langle x,x\rangle\ge0$，且 $\langle x,x\rangle=0\iff x=0$。

范数定义为 $\|x\|:=\sqrt{\langle x,x\rangle}$。实空间里“共轭线性”就是普通线性。

> [!WARNING] 公约不能写反
> 全册统一取“**对第一变量线性、对第二变量共轭线性**”。因此对固定的 $y$，映射 $x\mapsto\langle x,y\rangle$ 是线性的；而 $y\mapsto\langle x,y\rangle$ 在复情形是共轭线性的。如果按某些教材取“对第二变量线性”，Riesz 定理就要写成 $f(x)=\langle y,x\rangle$。本项目的所有公式都按上面的公约写，例如 $L^2$ 内积是
> $$\langle f,g\rangle_{L^2}:=\int_X f\,\overline g\,\mathrm d\mu.$$

**引理 1（Cauchy–Schwarz）.** 对 $x,y\in H$，有 $|\langle x,y\rangle|\le\|x\|\,\|y\|$，等号成立当且仅当 $x,y$ 线性相关。

**证明.** 若 $y=0$，两边都是 $0$。设 $y\ne0$，令 $c:=\langle x,y\rangle/\|y\|^2$。由正定性，
$$
0\le\langle x-cy,x-cy\rangle
=\|x\|^2-\overline c\langle x,y\rangle-c\langle y,x\rangle+|c|^2\|y\|^2
=\|x\|^2-\frac{|\langle x,y\rangle|^2}{\|y\|^2}.
$$
这里用了 $\langle y,x\rangle=\overline{\langle x,y\rangle}$ 与 $c=\langle x,y\rangle/\|y\|^2$。整理即得 $|\langle x,y\rangle|^2\le\|x\|^2\|y\|^2$。等号成立当且仅当 $\langle x-cy,x-cy\rangle=0$，即 $x=cy$，也就是线性相关。$\square$

**连续线性泛函与表示元.** 设 $y\in H$，定义
$$
\textcolor{blue}{\Lambda_y:H\to\mathbb K,\qquad \Lambda_y(x):=\langle x,y\rangle.}
$$
由对第一变量线性，$\Lambda_y\in H^*$（代数对偶）。再用 Cauchy–Schwarz：
$$
|\Lambda_y(x)|=|\langle x,y\rangle|\le\|y\|\,\|x\|,
$$
所以 $\Lambda_y$ 连续，且 $\|\Lambda_y\|_{H'}\le\|y\|$。若 $y\ne0$，取 $x=y/\|y\|$（单位向量），则 $\Lambda_y(x)=\langle y/\|y\|,y\rangle=\|y\|$，所以
$$
\textcolor{green}{\|\Lambda_y\|_{H'}=\|y\|.}
$$
（$y=0$ 时两边都是 $0$。）注意 $y\mapsto\Lambda_y$ 是**共轭线性**的：
$$
\Lambda_{\alpha y}(x)=\langle x,\alpha y\rangle=\overline\alpha\langle x,y\rangle=\overline\alpha\Lambda_y(x),
$$
在实空间里它就是线性的。Riesz 表示定理说：$H'$ 中的**每个**元素都唯一地长成 $\Lambda_y$ 的样子。

### 投影定理：闭子空间的正交分解

设 $M\subseteq H$ 是线性子空间。定义
$$
M^\perp:=\{z\in H:\langle z,m\rangle=0\ \text{对所有}\ m\in M\}.
$$
$M^\perp$ 是闭子空间：它是全体连续映射 $z\mapsto\langle z,m\rangle$（$m\in M$）的核的交。这里的 $\perp$ 是内积正交补，和第 8 单元对偶空间里的零化子 $U^\perp$ 是两套对象，不要混淆。

**定理 2（投影定理）.** 设 $H$ 是 Hilbert 空间，$M\subseteq H$ 是闭线性子空间，$x\in H$。则存在唯一的 $m_0\in M$，使 $x-m_0\in M^\perp$。于是
$$
\textcolor{green}{H=M\oplus M^\perp,\qquad x=m_0+(x-m_0),}
$$
而且 $\|x-m_0\|=\inf_{m\in M}\|x-m\|=:d$，即 $m_0$ 是 $M$ 中离 $x$ 最近的点。

**证明.** 分三步。

**第一步：存在极小化序列。** 集合 $\{\|x-m\|:m\in M\}$ 非空且下方有界 $0$，令 $d$ 为其下确界（实数完备性）。对每个正整数 $n$，存在 $m_n\in M$ 使
$$
d\le\|x-m_n\|<d+\frac1n.
$$
（这里对每个 $n$ 挑一个 $m_n$，把可数多个选择打包成一个序列，用到可数选择；在 ZFC 中这是允许的，记入账本。）于是 $\|x-m_n\|\to d$。

**第二步：极小化序列是柯西列，极限仍在 $M$ 中。** 对 $m_n,m_k\in M$，中点 $\frac{m_n+m_k}{2}\in M$，所以
$$
\Bigl\|x-\frac{m_n+m_k}{2}\Bigr\|\ge d.
$$
在 $H$ 中平行四边形法则成立：
$$
\|u+v\|^2+\|u-v\|^2=2\|u\|^2+2\|v\|^2.
$$
取 $u=x-m_n$、$v=x-m_k$，则 $u+v=2\bigl(x-\frac{m_n+m_k}{2}\bigr)$、$u-v=m_k-m_n$，于是
$$
4\Bigl\|x-\frac{m_n+m_k}{2}\Bigr\|^2+\|m_k-m_n\|^2=2\|x-m_n\|^2+2\|x-m_k\|^2.
$$
由第一项 $\ge4d^2$ 得
$$
\|m_k-m_n\|^2\le 2\|x-m_n\|^2+2\|x-m_k\|^2-4d^2\longrightarrow 2d^2+2d^2-4d^2=0.
$$
所以 $\{m_n\}$ 是柯西列。$H$ 完备，存在 $m_0\in H$ 使 $m_n\to m_0$；$M$ 闭，所以 $m_0\in M$。范数连续，故 $\|x-m_0\|=\lim_n\|x-m_n\|=d$。

**第三步：$x-m_0\perp M$。** 任取 $m\in M$ 与 $t\in\mathbb K$。因为 $m_0+tm\in M$，由 $m_0$ 极小性，
$$
d^2\le\|x-m_0-tm\|^2
=\|x-m_0\|^2-2\operatorname{Re}\bigl(\overline t\langle x-m_0,m\rangle\bigr)+|t|^2\|m\|^2
=d^2-2\operatorname{Re}\bigl(\overline t\langle x-m_0,m\rangle\bigr)+|t|^2\|m\|^2.
$$
若 $m\ne0$ 且 $\langle x-m_0,m\rangle\ne0$，取 $t=s\langle x-m_0,m\rangle$（$s\in\mathbb R$，$s>0$ 很小）。此时 $\overline t\langle x-m_0,m\rangle=s|\langle x-m_0,m\rangle|^2$，上面的不等式变成
$$
0\le -2s|\langle x-m_0,m\rangle|^2+s^2|\langle x-m_0,m\rangle|^2\|m\|^2,
$$
即 $2s|\langle x-m_0,m\rangle|^2\le s^2|\langle x-m_0,m\rangle|^2\|m\|^2$，约去 $s|\langle x-m_0,m\rangle|^2>0$ 得 $2\le s\|m\|^2$，与 $s$ 可以任意小矛盾。所以 $\langle x-m_0,m\rangle=0$ 对所有 $m\in M$ 成立（$m=0$ 时也成立），即 $x-m_0\in M^\perp$。

**唯一性.** 若还有 $m_1\in M$ 使 $x-m_1\in M^\perp$，则 $m_0-m_1=(x-m_1)-(x-m_0)\in M^\perp$，同时 $m_0-m_1\in M$；所以 $m_0-m_1\in M\cap M^\perp$。若 $z\in M\cap M^\perp$，则 $z\in M^\perp$ 给出 $\langle z,z\rangle=0$，由正定性得 $z=0$。故 $m_0=m_1$。$\square$

**推论 3.** 若 $M\subseteq H$ 是闭子空间且 $M\ne H$，则 $M^\perp\ne\{0\}$。事实上任取 $x\notin M$，由投影定理 $x=m_0+q$，$q\in M^\perp$；若 $q=0$ 则 $x=m_0\in M$，矛盾，所以 $q\ne0$。

> [!NOTE] 投影定理的账本
> 第一步取极小化序列 $(m_n)$ 时，对每个 $n$ 选一个 $m_n$，用到了可数选择 $\mathrm{AC}_\omega$（这里不需要依赖选择 $\mathrm{DC}$）；下确界 $d$ 的存在用到实数完备性，第三步“若内积非零，取充分小的 $s>0$ 得矛盾”的反证用到了实数的大小比较与排中律。后面的正交性验证与唯一性没有再用选择。构造性版本（第 11.6 节 Bishop 风格）要把“下确界”换成带逼近速率的 located 子空间，否则不能随便取序列。

### Riesz 表示定理

**定理 4（Riesz 表示定理）.** 设 $H$ 是 $\mathbb K$ 上的 Hilbert 空间，$f\in H'$（连续线性泛函）。则存在唯一的 $y\in H$，使
$$
\textcolor{green}{f(x)=\langle x,y\rangle\quad\text{对所有}\ x\in H,}
$$
并且 $\|f\|_{H'}=\|y\|$。

**证明.**

**唯一性.** 若 $y,y'$ 都满足，则对所有 $x$ 有 $\langle x,y-y'\rangle=\langle x,y\rangle-\langle x,y'\rangle=0$。取 $x=y-y'$ 得 $\langle y-y',y-y'\rangle=0$，由正定性 $y-y'=0$，即 $y=y'$。这一步不用选择。

**存在性.** 若 $f=0$，取 $y=0$ 即可。以下设 $f\ne0$。令
$$
M:=\ker f=\{x\in H:f(x)=0\}.
$$
$f$ 连续，$M=f^{-1}(\{0\})$ 是闭集原像，所以 $M$ 是闭线性子空间。又 $f\ne0$ 给出某个 $x_0\notin M$，所以 $M\ne H$。由推论 3，$M^\perp$ 中有非零向量；取一个 $z\in M^\perp$，$z\ne0$。

现在对任意 $x\in H$，考虑
$$
w:=f(x)z-f(z)x.
$$
由 $f$ 线性，
$$
f(w)=f(x)f(z)-f(z)f(x)=0,
$$
所以 $w\in M=\ker f$。而 $z\in M^\perp$ 与 $M$ 中每个向量正交，故 $\langle w,z\rangle=0$。把内积按第一变量线性展开（注意共轭只出现在第二变量）：
$$
0=\langle f(x)z-f(z)x,z\rangle=f(x)\langle z,z\rangle-f(z)\langle x,z\rangle.
$$
于是
$$
f(x)=\frac{f(z)}{\|z\|^2}\langle x,z\rangle=\Bigl\langle x,\frac{\overline{f(z)}}{\|z\|^2}z\Bigr\rangle
=\langle x,y\rangle,
$$
其中
$$
\textcolor{blue}{y:=\frac{\overline{f(z)}}{\|z\|^2}z\in H.}
$$
（最后一步用了内积对第二变量共轭线性：$\langle x,cz\rangle=\overline c\langle x,z\rangle$，取 $c=\overline{f(z)}/\|z\|^2$，则 $\overline c=f(z)/\|z\|^2$。在实空间里就是 $y=\frac{f(z)}{\|z\|^2}z$。）

**范数.** 由 Cauchy–Schwarz，$|f(x)|=|\langle x,y\rangle|\le\|y\|\|x\|$，所以 $\|f\|\le\|y\|$。若 $y\ne0$，取 $x=y/\|y\|$，则 $f(x)=\langle y/\|y\|,y\rangle=\|y\|$，故 $\|f\|\ge\|y\|$；若 $y=0$ 则 $f=0$，两边都是 $0$。所以 $\|f\|=\|y\|$。$\square$

**推论 5（$H'\cong H$）.** 映射
$$
R:H\to H',\qquad R(y):=\Lambda_y,\quad \Lambda_y(x)=\langle x,y\rangle
$$
是双射，并且是等距：$\|R(y)\|_{H'}=\|y\|$。在实空间里 $R$ 是线性等距同构；在复空间里 $R$ 是**共轭线性**等距双射（$R(\alpha y)=\overline\alpha R(y)$）。

> [!WARNING] 复情形不是复线性
> 复 Hilbert 空间中，$R(\mathrm i y)=\Lambda_{\mathrm i y}=-\mathrm i\,\Lambda_y$，不是 $\mathrm i\Lambda_y$。所以 $R$ 是“共轭线性”的等距双射：它保持加法与范数，但会把标量 $\alpha$ 变成 $\overline\alpha$。写报告时不要把共轭丢掉。另外，Riesz 说的是**连续对偶** $H'$，不是第 8 单元的代数对偶 $H^*$：无限维时 $H^*$ 比 $H$ 大得多（项目六的 $k^{(\mathbb N)}$ 就是例子），而 $H'$ 与 $H$ 等距对应。

### 在 $L^2$ 上把证明走一遍

取测度空间 $(X,\Sigma,\mu)$，$L^2(\mu)$ 是使 $\int_X|f|^2\,\mathrm d\mu<\infty$ 的可测函数按“几乎处处相等”组成的空间，内积
$$
\langle f,g\rangle_{L^2}=\int_X f\,\overline g\,\mathrm d\mu.
$$
它完备（Riesz–Fischer 定理，第 9.2 节定理 9.2.9；9.3 节也引用此结论），所以是 Hilbert 空间。对 $f\in L^2(\mu)$，$f=0$ 在 $L^2$ 中意味着 $f=0$ 几乎处处，所以内积正定。

把定理 4 的证明逐字搬过来：给定连续线性泛函 $\Lambda\in L^2(\mu)'$，$M=\ker\Lambda$ 是闭子空间，取 $z\in M^\perp\setminus\{0\}$，表示函数就是 $g=\overline{\Lambda(z)}/\|z\|^2\,z$，满足
$$
\textcolor{green}{\Lambda(f)=\int_X f\,\overline g\,\mathrm d\mu\quad(f\in L^2(\mu)),\qquad \|\Lambda\|=\|g\|_{L^2}.}
$$
（这里把 $y$ 写成 $g$，和函数记号更配。）

**例 1（$L^2([0,1])$，实或复）.** 一切连续线性泛函都唯一写成 $\Lambda(f)=\int_0^1 f(t)\overline{g(t)}\,\mathrm dt$，$g\in L^2([0,1])$。几个具体例子：

| 泛函 $\Lambda(f)$ | 表示元 $g(t)$ | 范数 $\Vert\Lambda\Vert=\Vert g\Vert_{L^2}$ |
| --- | --- | --- |
| $\int_0^1 f(t)\,t\,\mathrm dt$ | $t$ | $\bigl(\int_0^1 t^2\mathrm dt\bigr)^{1/2}=\frac{1}{\sqrt3}$ |
| $\int_0^1 f(t)(2t+\mathrm i)\,\mathrm dt$ | $2t-\mathrm i$ | $\bigl(\int_0^1(4t^2+1)\mathrm dt\bigr)^{1/2}=\sqrt{\frac73}$ |
| $\int_0^1 f(t)\mathrm e^{\mathrm it}\,\mathrm dt$ | $\mathrm e^{-\mathrm it}$ | $1$ |
| $\int_0^1 f(t)\,\mathrm dt$ | $1$ | $1$ |

第二行最容易出错：被积函数里的因子是 $(2t+\mathrm i)$，它在 $\overline{g(t)}$ 的位置，所以 $g(t)=2t-\mathrm i$，不是 $2t+\mathrm i$。验算：$\int f\overline{(2t-\mathrm i)}=\int f(2t+\mathrm i)$。

**例 2（$L^2(\mathbb R)$）.** 泛函 $\Lambda(f)=\int_{\mathbb R}f(t)\mathrm e^{-t^2/2}\,\mathrm dt$ 的表示元是 $g(t)=\mathrm e^{-t^2/2}$，因为它是实值的；$\|\Lambda\|^2=\int_{\mathbb R}\mathrm e^{-t^2}\,\mathrm dt=\sqrt\pi$，所以 $\|\Lambda\|=\pi^{1/4}$。

**例 3（$\ell^2$）.** $\ell^2$ 是内积 $\langle a,b\rangle=\sum_{n=0}^\infty a_n\overline{b_n}$ 的 Hilbert 空间。若 $b\in\ell^2$，$\Lambda_b(a)=\sum_n a_n\overline{b_n}$ 连续，范数 $\|b\|_{\ell^2}$。反过来给定 $\Lambda$，表示元就是 $b$。注意：若泛函写成 $\Lambda(a)=\sum_n a_n c_n$ 且 $\sum|c_n|^2<\infty$，则 $c_n=\overline{b_n}$，所以 $b_n=\overline{c_n}$。

**例 4（不连续的泛函：点值）.** 在 $L^2([0,1])$ 上，点值 $\mathrm{ev}_{1/2}(f)=f(1/2)$ 不是连续线性泛函（严格说，$L^2$ 的元素是几乎处处相等的类，点值本身没有良定义；即使只限制在连续函数上，它也不按 $L^2$ 范数连续）。对 $n\ge3$，取连续“帐篷”函数 $f_n$：在 $[1/2-1/n,1/2+1/n]$ 上为顶点在 $1/2$、高为 $1$ 的分段线性函数，区间外为 $0$。则 $f_n(1/2)=1$，而
$$
\|f_n\|_{L^2}^2\le 1^2\cdot\frac{2}{n}\to0.
$$
若 $\mathrm{ev}_{1/2}$ 在连续函数组成的子空间上按 $L^2$ 范数连续，由于连续函数在 $L^2([0,1])$ 中稠密，它唯一延拓为 $L^2([0,1])$ 上的连续线性泛函；由 Riesz 表示定理，存在 $g\in L^2$ 使 $f(1/2)=\langle f,g\rangle$ 对所有连续 $f$ 成立。于是 $1=|f_n(1/2)|=|\langle f_n,g\rangle|\le\|f_n\|_2\|g\|_2\to0$，矛盾。所以限制在连续函数子空间上的点值泛函没有 Riesz 表示元；若按 $L^2([0,1])$ 的几乎处处相等类看，点值本身根本没有良定义。这不是定理失效，而是点值不在 $(L^2([0,1]))'$ 里——限制在连续子空间上它也不连续。到了 $C([0,1])$ 配上确界范数，同样的点值公式却是范数为 $1$ 的连续泛函，由测度 $\delta_{1/2}$ 表示，下面就会看到。

### $C([0,1])'$：Riesz–Markov 测度表示

现在把空间换成 $C([0,1])$（实或复值连续函数），范数取上确界范数
$$
\|f\|_\infty:=\max_{t\in[0,1]}|f(t)|.
$$
它完备（第 1 单元：一致收敛的连续函数极限连续），是 Banach 空间，但不是 Hilbert 空间：例如 $f(t)=1$、$g(t)=t$ 时平行四边形法则两边不等（$4+1\ne2+2$），所以上确界范数不由内积产生。它的连续对偶 $C([0,1])'$ 由下面的定理刻画。

先约定测度用语。$[0,1]$ 上带 Borel $\sigma$-代数。一个有限符号测度可写成两个有限正测度之差 $\mu=\mu^+-\mu^-$（Jordan 分解），最大测度 $|\mu|=\mu^++\mu^-$ 叫总变差测度；复测度是 $\mu=\mu_1+\mathrm i\mu_2$（$\mu_1,\mu_2$ 为有限符号测度）。总变差范数为
$$
\|\mu\|:=|\mu|([0,1])=\sup\Bigl\{\sum_{k=1}^m|\mu(E_k)|:\ E_1,\ldots,E_m\ \text{两两不交的 Borel 集}\Bigr\}.
$$
对 $w\in L^1([0,1])$，测度 $\mu=w\,\mathrm dt$ 的总变差是 $\int_0^1|w(t)|\,\mathrm dt$；对互异点上的质点组合 $\sum_j c_j\delta_{a_j}$，总变差是 $\sum_j|c_j|$。在紧致度量空间 $[0,1]$ 上，每个有限 Borel 测度都自动正则（开集从外逼近、紧集从内逼近），所以下面不必再额外区分正则性条件。

**定理 6（Riesz–Markov，$[0,1]$ 版）.** 对每个 $\Lambda\in C([0,1])'$，存在唯一的有限符号（当 $\Lambda$ 实值）或复（当 $\Lambda$ 复值）Borel 测度 $\mu$，使
$$
\textcolor{green}{\Lambda(f)=\int_{[0,1]}f\,\mathrm d\mu\quad\text{对所有}\ f\in C([0,1]),\qquad \|\Lambda\|_{C([0,1])'}=|\mu|([0,1]).}
$$
反过来，每个有限 Borel 测度 $\mu$ 都按上式给出一个有界线性泛函，范数等于 $|\mu|([0,1])$。因此
$$
\textcolor{green}{C([0,1])'\ \cong\ M([0,1])}
$$
是等距同构，其中 $M([0,1])$ 是 $[0,1]$ 上有限符号/复 Borel 测度按总变差范数组成的 Banach 空间。（更一般地，对紧致 Hausdorff 空间 $K$，$C(K)'$ 等距同构于 $K$ 上正则有限符号/复 Borel 测度。）

**例 5（求值与积分）.**

1. **求值泛函.** 对 $a\in[0,1]$，$\mathrm{ev}_a(f)=f(a)=\int f\,\mathrm d\delta_a$，其中 $\delta_a$ 是点质量（Dirac 测度）：$\delta_a(E)=1$（若 $a\in E$），否则 $0$。$\|\mathrm{ev}_a\|=\|\delta_a\|=1$（取 $f\equiv1$ 得 $\ge1$，由 $|f(a)|\le\|f\|_\infty$ 得 $\le1$）。
2. **积分泛函.** 对 $w\in C([0,1])$（或更一般 $w\in L^1([0,1])$），$\Lambda_w(f)=\int_0^1 f(t)w(t)\,\mathrm dt=\int f\,\mathrm d\mu_w$，$\mu_w=w\,\mathrm dt$。范数 $\|\Lambda_w\|=\int_0^1|w(t)|\,\mathrm dt$：上界由 $|f|\le\|f\|_\infty$ 得；等号用连续函数 $f_n$（$\|f_n\|_\infty\le1$）逼近 $\overline{w}/|w|$（在 $w\ne0$ 处），控制收敛定理给出 $\int f_nw\to\int|w|$。特例 $w\equiv1$ 给 Riemann 积分 $\int_0^1f(t)\,\mathrm dt$，范数 $1$；$w(t)=t$ 给范数 $\frac12$；$w(t)=\mathrm e^{\mathrm it}$ 给范数 $1$。
3. **混合组合.** $\Lambda(f)=2f(0)-f(\tfrac12)+3\int_0^1t f(t)\,\mathrm dt$ 对应
   $$
   \mu=2\delta_0-\delta_{1/2}+3t\,\mathrm dt.
   $$
   把 $f\equiv1$ 代入得 $\Lambda(1)=2-1+\frac32=\frac52$，但这不是范数！范数是总变差
   $$
   \|\Lambda\|=|\mu|([0,1])=|2|+|-1|+\int_0^1 3t\,\mathrm dt=2+1+\frac32=\frac92.
   $$
   点质量与绝对连续的 $3t\,\mathrm dt$ 互不重叠地贡献总变差。

**例 6（不是测度的线性泛函：导数）.** 在 $C^1([0,1])$ 上，$\Lambda(f)=f'(0)$ 是线性的；但它对 $C([0,1])$ 的上确界范数无界。取 $f_n(t)=\mathrm e^{-nt}$，则 $\|f_n\|_\infty=1$，而 $f_n'(0)=-n$，所以 $\Lambda$ 不能延拓成 $C([0,1])$ 上的有界线性泛函，当然也就不可能由任何有限 Borel 测度表示。导数不属于 $C([0,1])'$，它是更广义的对象（分布）；Riesz–Markov 定理并没有“漏掉”它。

**例 7（同一个公式，换空间就换命运）.** 点值 $f\mapsto f(1/2)$：在 $C([0,1])$ 上范数 $1$、由 $\delta_{1/2}$ 表示；在 $L^2([0,1])$ 的几乎处处相等类上没有良定义，限制在连续函数子空间上按 $L^2$ 范数不连续、没有 Riesz 表示元（例 4）。所以“泛函连不连续”取决于所选的空间与范数，不是公式本身；对一个公式提问前先确认它定义在哪个空间上。

**证明思路与唯一性（地图）.** 完整证明是测度论内容，这里只把路线画清楚：

1. **正泛函.** 先设 $\Lambda$ 是正泛函（$f\ge0\Rightarrow\Lambda(f)\ge0$）。由 $-\|f\|_\infty\le f\le\|f\|_\infty$ 得 $|\Lambda(f)|\le\Lambda(1)\|f\|_\infty$，有界。在开集 $U\subseteq[0,1]$ 上令 $\mu(U):=\sup\{\Lambda(f):f\in C([0,1]),\ 0\le f\le1,\ \operatorname{supp}f\subseteq U\}$，再对 Borel 集用外正则定义 $\mu(E):=\inf_{U\supseteq E,\ U\text{ 开}}\mu(U)$。由紧致性与 Dini 定理（或单调收敛），$\mu$ 是正则 Borel 测度且 $\Lambda(f)=\int f\,\mathrm d\mu$。
2. **一般实泛函.** 把有界实泛函分解为两个正泛函之差 $\Lambda=\Lambda^+-\Lambda^-$（在 $C([0,1])$ 的格结构上取正部，或借助 Hahn–Banach 延拓后作分解），分别造测度再相减；测度符号化就是符号测度。复泛函拆成实部与虚部：$\Lambda=\operatorname{Re}\Lambda+\mathrm i\operatorname{Im}\Lambda$，得到复测度 $\mu=\mu_1+\mathrm i\mu_2$。
3. **唯一性.** 设有限符号/复测度 $\mu,\nu$ 满足 $\int f\,\mathrm d\mu=\int f\,\mathrm d\nu$ 对所有 $f\in C([0,1])$。令 $\sigma=\mu-\nu$，则 $\int f\,\mathrm d\sigma=0$。对任意闭集 $F\subseteq[0,1]$，令 $f_n(t)=\max(0,1-n\,\mathrm{dist}(t,F))$；每个 $f_n$ 连续，$0\le f_n\le1$，$f_n\downarrow\mathbf 1_F$ 点点成立。由有界收敛（$|\sigma|([0,1])<\infty$），$0=\lim_n\int f_n\,\mathrm d\sigma=\sigma(F)$。所以 $\sigma$ 在所有闭集上为 $0$；闭集族生成 Borel $\sigma$-代数且对有限交封闭，由测度唯一性定理（单调类定理），$\sigma=0$，即 $\mu=\nu$。
4. **范数等式.** $\Lambda(f)=\int f\,\mathrm d\mu$ 给 $|\Lambda(f)|\le\|f\|_\infty|\mu|([0,1])$；反之用 Radon–Nikodym 分解 $\mathrm d\mu=h\,\mathrm d|\mu|$（$|h|=1$），取连续函数逼近 $\overline h$ 得等号（也可由测度的正则性直接取上确界）。因此 $\|\Lambda\|=|\mu|([0,1])$。

> [!IMPORTANT] Riesz–Markov 的账本
> - **排中律与经典逻辑**：证明中的正则性、Dini/单调收敛、闭集逼近都要用经典推理。
> - **选择原则**：路线中把泛函分解/延拓到更大的函数空间，常见写法用 Hahn–Banach（在 ZFC 中由选择公理保证）；从 Borel 集上的集函数延拓到测度用 Carathéodory 延拓，可数可加性与单调收敛定理依赖可数选择（在 ZFC 中自动成立）。本项目的定理陈述在 ZFC 中进行，统一记入附录 B 的 Hahn–Banach / AC 与测度论条目；若采用绕开 Hahn–Banach 的格论路线，也应在具体论证处逐条核对所用的选择原则，不能默认 ZF 足够。
> - **$L^2$ 完备性（Riesz–Fischer）**同样属于测度论/实分析地基：它保证投影定理需要的完备性；构造性分析里要改建 Bishop 风格（第 11.6 节），那时“闭子空间”要换成 located 子空间。

## 工作坊：找表示元、验范数、做投影

**任务 1（在 $L^2([0,1])$ 上找表示元）.** 给定 $\Lambda(f)=\int_0^1 f(t)(t+\mathrm i)\,\mathrm dt$。把它写成 $\int f\overline g$：$\overline{g(t)}=t+\mathrm i$，所以
$$
g(t)=t-\mathrm i,\qquad \|\Lambda\|=\|g\|_{L^2}=\Bigl(\int_0^1(t^2+1)\,\mathrm dt\Bigr)^{1/2}=\Bigl(\frac13+1\Bigr)^{1/2}=\frac{2}{\sqrt3}.
$$
**验算：** 对 $f(t)=g(t)/\|g\|= \frac{\sqrt3}{2}(t-\mathrm i)$，$\|f\|_2=1$，且
$$
\Lambda(f)=\langle f,g\rangle=\frac{\sqrt3}{2}\langle g,g\rangle=\frac{\sqrt3}{2}\cdot\frac43=\frac{2}{\sqrt3}=\|g\|,
$$
达到范数，与 Cauchy–Schwarz 等号条件（$f$ 与 $g$ 成比例）一致。

**任务 2（验证投影定理的具体分解）.** 在实 $L^2([0,1])$ 中取闭子空间 $M=\operatorname{span}\{1,t\}$ 与 $x(t)=t^2$。猜测 $m_0(t)=t-\frac16$。检查它属于 $M$：是 $1,t$ 的线性组合。检查正交性：
$$
\Bigl\langle t^2-t+\frac16,\,1\Bigr\rangle=\frac13-\frac12+\frac16=0,\qquad
\Bigl\langle t^2-t+\frac16,\,t\Bigr\rangle=\frac14-\frac13+\frac1{12}=0.
$$
$M$ 由 $1,t$ 生成，所以 $t^2-m_0\in M^\perp$，于是 $t^2=(t-\frac16)+(t^2-t+\frac16)$ 正是定理 2 的正交分解，投影 $m_0=t-\frac16$，距离
$$
\|t^2-m_0\|_2^2=\int_0^1\Bigl(t^2-t+\frac16\Bigr)^2\mathrm dt=\frac15-\frac{7}{36}=\frac1{180},
$$
即距离是 $\frac{1}{6\sqrt5}$。

**任务 3（把测度的总变差算清）.** 对 $C([0,1])$ 上的泛函 $\Lambda(f)=f(0)-2f(1)+\int_0^1(1+t)f(t)\,\mathrm dt$，对应的测度是
$$
\mu=\delta_0-2\delta_1+(1+t)\,\mathrm dt,
$$
总变差 $\|\mu\|=|1|+|-2|+\int_0^1(1+t)\,\mathrm dt=1+2+\frac32=\frac92$，所以 $\|\Lambda\|=\frac92$。如果只算 $|\Lambda(1)|=|1-2+\frac32|=\frac12$，那只是泛函在常函数上的绝对值，不是范数；范数要取遍 $\|f\|_\infty\le1$ 的所有 $f$，所以要用总变差。

**任务 4（对照表）.** 把这张表填进报告：

| 比较项 | $L^2([0,1])$ 的连续对偶 | $C([0,1])$ 的连续对偶 |
| --- | --- | --- |
| 对偶空间是什么 | 还是 $L^2([0,1])$（Riesz，共轭线性等距） | 有限 Borel 测度空间 $M([0,1])$（Riesz–Markov，线性等距） |
| 泛函怎么写 | $\Lambda(f)=\int_0^1 f\overline g\,\mathrm dt$ | $\Lambda(f)=\int_{[0,1]}f\,\mathrm d\mu$ |
| 表示元是什么 | 函数 $g\in L^2([0,1])$ | 测度 $\mu$（可以是点质量、密度、二者混合） |
| 点值 $f\mapsto f(1/2)$ | 类上无良定义；限制在连续子空间上按 $L^2$ 范数不连续、无表示元 | 范数 $1$，由 $\delta_{1/2}$ 表示 |
| 范数怎么算 | $\Vert g\Vert_{L^2}$ | 总变差 $\lvert\mu\rvert([0,1])$ |
| 用到的地基 | 完备性、投影定理（可数选择 $\mathrm{AC}_\omega$，不用 DC）、$L^2$ 完备性 | 测度论、Hahn–Banach（AC）、单调类/收敛定理 |

## 评分表

| 维度 | 分值 | 评分要点 |
| --- | --- | --- |
| 内积约定与 $\Lambda_y$ | 15 | 共轭位置写对；Cauchy–Schwarz 证明完整；$\Vert\Lambda_y\Vert=\Vert y\Vert$；知道复情形 $y\mapsto\Lambda_y$ 共轭线性 |
| 投影定理 | 20 | 极小化序列存在；平行四边形法则推出柯西列；完备性与闭性；正交性二次函数论证；唯一性 |
| Riesz 表示定理 | 25 | 唯一性；$\ker f$ 闭且真；$z\in M^\perp\setminus\{0\}$ 存在；$y$ 的公式及共轭因子正确；范数等式；$H'\cong H$ 的准确表述 |
| $L^2$ 与例子 | 15 | 至少三个 $L^2$ 表示元算对（共轭方向正确）；点值在 $L^2$ 类上无良定义、限制在连续子空间上按 $L^2$ 范数不连续的帐篷函数论证；知道 $\ell^2$ 情形 |
| Riesz–Markov 与测度例 | 15 | 陈述完整（唯一、有限 Borel、等距）；求值/积分/组合例子的测度与总变差算对；导数反例（$C^1$ 上按 sup 范数无界） |
| 账本与答辩 | 10 | 说清可数选择 $\mathrm{AC}_\omega$（不用 DC）、完备性、Hahn–Banach/AC；不把 $H'$ 与 $H^*$ 混淆；能回答“为什么 $C([0,1])$ 不是 Hilbert 空间仍可对偶” |

六项合计 $15+20+25+15+15+10=100$ 分。进阶部分最多加 $8$ 分（总分不超过 $100$）。把内积共轭写反导致表示元算错、或把 Riesz 说成代数对偶同构，核心分扣除。

## 检查清单

交卷前逐条打勾：

- [ ] 我能写出内积的四条公理，并指出共轭出现在哪个变量。
- [ ] 我能完整证明投影定理，并说出哪一步用了可数选择 $\mathrm{AC}_\omega$（不用 DC）、哪一步用了完备性。
- [ ] 我能证明 Riesz 表示定理，并写出 $y=\frac{\overline{f(z)}}{\|z\|^2}z$；能说明复情形为什么共轭线性。
- [ ] 我会在 $L^2([0,1])$、$\ell^2$ 上求表示元，并检查 $\Lambda(f)=\int f\overline g$ 的共轭方向。
- [ ] 我能说明 $L^2([0,1])$ 的点值在几乎处处相等类上没有良定义，并用帐篷函数证明它在连续函数子空间上按 $L^2$ 范数不连续、无 Riesz 表示元。
- [ ] 我能陈述 Riesz–Markov 定理，算 $\delta_a$、$w\,\mathrm dt$ 与混合测度的总变差范数。
- [ ] 我能用 $f_n(t)=\mathrm e^{-nt}$ 说明 $f\mapsto f'(0)$ 在 $C^1([0,1])$ 上按 $C([0,1])$ 的上确界范数无界（因而不能延拓为 $C([0,1])$ 上的连续线性泛函）。
- [ ] 我的账本写清了哪些地方用 LEM、可数选择 $\mathrm{AC}_\omega$（不用 DC）、Hahn–Banach/AC。

## 动手试试

1. 在 $L^2([0,1])$ 上，求泛函 $\Lambda(f)=\int_0^1 f(t)(1+\mathrm it)\,\mathrm dt$ 的 Riesz 表示元 $g$ 与范数 $\|\Lambda\|$。
2. 在实 $\ell^2$ 上，求 $\Lambda(a)=\sum_{n=0}^\infty\dfrac{a_n}{2^{n+1}}$ 的表示元与范数；再把系数换成复数：$\Lambda(a)=\sum_{n=0}^\infty\dfrac{\mathrm i^n}{2^{n+1}}a_n$，求表示元。
3. 说明 $\mathrm{ev}_{1/2}(f)=f(1/2)$ 在 $L^2([0,1])$ 的几乎处处相等类上没有良定义；证明它在连续函数子空间上按 $L^2$ 范数不连续（因而没有 Riesz 表示元）。它在 $C([0,1])$ 上的范数是多少？由什么测度表示？
4. 在实 $L^2([0,1])$ 中，求 $x(t)=t^2$ 到 $M=\operatorname{span}\{1,t\}$ 的正交投影与距离，并写出正交分解。
5. 写出下列 $C([0,1])$ 上泛函对应的测度并算范数：
   (1) $\Lambda_1(f)=f(0)+2f(1)-\int_0^1 t f(t)\,\mathrm dt$；
   (2) $\Lambda_2(f)=\mathrm i f(0)+\int_0^1 f(t)\mathrm e^{2\pi\mathrm it}\,\mathrm dt$。
6. 判断对错并改正：
   (1) “复 Hilbert 空间中 $y\mapsto\Lambda_y$ 是复线性的。”
   (2) “Riesz 表示定理说无限维 Hilbert 空间的代数对偶 $H^*$ 与 $H$ 同构。”
   (3) “$f\mapsto f'(0)$ 在 $C([0,1])$ 上连续，所以由某个有限测度表示。”
   (4) “$f\mapsto f(1/2)$ 在 $L^2([0,1])$ 上连续，因为 $\delta_{1/2}$ 是有限测度。”
   (5) “$C([0,1])'$ 中每个泛函都能写成 $\int_0^1 f(t)w(t)\,\mathrm dt$，其中 $w\in L^1([0,1])$。”

> [!SUCCESS]- 答案与提示
> 1. 要写成 $\int f\overline g$，已知被积因子是 $(1+\mathrm it)$，所以 $\overline{g(t)}=1+\mathrm it$，即 $g(t)=1-\mathrm it$。范数
>    $$\|\Lambda\|=\|g\|_{L^2}=\Bigl(\int_0^1(1+t^2)\,\mathrm dt\Bigr)^{1/2}=\Bigl(1+\frac13\Bigr)^{1/2}=\frac{2}{\sqrt3}.$$
>    验算：$\int_0^1 f(t)\overline{(1-\mathrm it)}\,\mathrm dt=\int_0^1 f(t)(1+\mathrm it)\,\mathrm dt$。
> 2. 实情形：$\langle a,b\rangle=\sum a_nb_n$，要 $\sum a_n\overline{b_n}=\sum a_n/2^{n+1}$，取 $b_n=1/2^{n+1}$。$\|b\|^2=\sum_{n=0}^\infty4^{-(n+1)}=\frac{1/4}{1-1/4}=\frac13$，所以 $\|\Lambda\|=\frac{1}{\sqrt3}$。复情形：要 $\sum a_n\overline{b_n}=\sum a_n\frac{\mathrm i^n}{2^{n+1}}$，所以 $\overline{b_n}=\frac{\mathrm i^n}{2^{n+1}}$，即 $b_n=\frac{\overline{\mathrm i^n}}{2^{n+1}}=\frac{(-\mathrm i)^n}{2^{n+1}}$。范数仍是 $\bigl(\sum4^{-(n+1)}\bigr)^{1/2}=\frac{1}{\sqrt3}$，因为 $|(-\mathrm i)^n|=1$。
> 3. 点值在 $L^2([0,1])$ 的几乎处处相等类上没有良定义。限制在连续函数子空间上，令 $f_n$ 为在 $[1/2-1/n,1/2+1/n]$ 上顶点在 $(1/2,1)$ 的连续帐篷函数，区间外为 $0$（$n\ge3$，保证区间落在 $[0,1]$ 内）。则 $f_n(1/2)=1$，$0\le f_n\le1$，$\|f_n\|_{L^2}^2\le\int_{1/2-1/n}^{1/2+1/n}1\,\mathrm dt=\frac2n\to0$。若 $\mathrm{ev}_{1/2}$ 在连续函数子空间上按 $L^2$ 范数连续，由连续函数在 $L^2([0,1])$ 中稠密，它唯一延拓为 $L^2([0,1])$ 上的连续线性泛函；由 Riesz 定理存在 $g\in L^2$ 使该延拓等于 $\langle\cdot,g\rangle$，特别地对连续 $f$ 有 $f(1/2)=\langle f,g\rangle$；于是 $1=|f_n(1/2)|\le\|f_n\|_2\|g\|_2\to0$，矛盾。在 $C([0,1])$ 上，$|f(1/2)|\le\|f\|_\infty$，取 $f\equiv1$ 得等号，所以范数为 $1$，由点质量 $\delta_{1/2}$ 表示：$f(1/2)=\int f\,\mathrm d\delta_{1/2}$，总变差 $|\delta_{1/2}|([0,1])=1$。
> 4. 投影 $p(t)=t-\frac16$。理由：$p\in\operatorname{span}\{1,t\}$，且
>    $$\Bigl\langle t^2-p,1\Bigr\rangle=\frac13-\frac12+\frac16=0,\qquad \Bigl\langle t^2-p,t\Bigr\rangle=\frac14-\frac13+\frac1{12}=0,$$
>    所以 $t^2-p\perp M$。正交分解为
>    $$t^2=\Bigl(t-\frac16\Bigr)+\Bigl(t^2-t+\frac16\Bigr),\qquad t-\frac16\in M,\quad t^2-t+\frac16\in M^\perp.$$
>    距离平方 $\|t^2-p\|_2^2=\int_0^1(t^2-t+\frac16)^2\,\mathrm dt=\frac15-\langle p,t^2\rangle$；$\langle p,t^2\rangle=\langle t-\frac16,t^2\rangle=\frac14-\frac1{18}=\frac{7}{36}$，所以距离平方 $\frac15-\frac{7}{36}=\frac{36-35}{180}=\frac1{180}$，距离 $\frac{1}{\sqrt{180}}=\frac{1}{6\sqrt5}$。
> 5. (1) 对应 $\mu_1=\delta_0+2\delta_1-t\,\mathrm dt$。总变差 $\|\mu_1\|=1+2+\int_0^1t\,\mathrm dt=3+\frac12=\frac72$，所以 $\|\Lambda_1\|=\frac72$。验算：$\int f\,\mathrm d\mu_1=f(0)+2f(1)-\int_0^1tf(t)\,\mathrm dt$。(2) 对应复测度 $\mu_2=\mathrm i\delta_0+\mathrm e^{2\pi\mathrm it}\,\mathrm dt$：$f(0)$ 的系数是 $\mathrm i$，积分项的密度是 $\mathrm e^{2\pi\mathrm it}$。总变差 $|\mu_2|([0,1])=|\mathrm i|+\int_0^1|\mathrm e^{2\pi\mathrm it}|\,\mathrm dt=1+1=2$，所以 $\|\Lambda_2\|=2$。
> 6. (1) 错。$\Lambda_{\alpha y}(x)=\langle x,\alpha y\rangle=\overline\alpha\langle x,y\rangle=\overline\alpha\Lambda_y(x)$，所以 $y\mapsto\Lambda_y$ 是共轭线性的；例如 $\Lambda_{\mathrm iy}=-\mathrm i\Lambda_y$。实空间里共轭不起作用，才是线性的。(2) 错。Riesz 表示定理说的是**连续对偶** $H'$ 与 $H$ 等距对应（复情形还是共轭线性的对应）；代数对偶 $H^*$ 包含所有（不必连续的）线性泛函，无限维时比 $H$ 大得多。例如项目六的 $V=k^{(\mathbb N)}$ 有 $V^*\cong k^{\mathbb N}$ 远大于 $V$；对希尔伯特空间同样不能把 $H'$ 与 $H^*$ 混同。(3) 错。$f\mapsto f'(0)$ 只在子空间 $C^1([0,1])$ 上有定义；取 $f_n(t)=\mathrm e^{-nt}$，$\|f_n\|_\infty=1$ 但 $f_n'(0)=-n$，所以它在 $C^1([0,1])$ 上按 $C([0,1])$ 的上确界范数无界，不能延拓为 $C([0,1])$ 上的连续线性泛函，不在 $C([0,1])'$ 中，更不能由 $C([0,1])$ 上的有限测度表示。(4) 错。点值在 $L^2([0,1])$ 的几乎处处相等类上没有良定义，$\delta_{1/2}$ 也不是 $L^2$ 的 Riesz 表示元：Riesz 表示元必须是 $L^2([0,1])$ 中的函数 $g$，而限制在连续函数子空间上，帐篷函数序列表明点值不按 $L^2$ 范数连续、没有 Riesz 表示元，与 $\delta_{1/2}$ 是否为有限测度无关。点值在 $C([0,1])$ 上连续并由 $\delta_{1/2}$ 表示，在 $L^2([0,1])$ 上则无良定义，两者的定义域和对偶空间不同。(5) 错。由 $w\,\mathrm dt$ 给出的泛函只对应绝对连续（有 $L^1$ 密度）的测度；点质量 $\delta_a$ 是有限 Borel 测度，按 Riesz–Markov 对应 $C([0,1])'$ 中的求值泛函 $f\mapsto f(a)$，但它不能写成 $\int_0^1f(t)w(t)\,\mathrm dt$（$w\in L^1$）。理由：若 $f(a)=\int_0^1f(t)w(t)\,\mathrm dt$ 对所有连续 $f$ 成立，由 $w\in L^1$ 的绝对连续性，取 $\delta>0$ 使 $\int_{[a-\delta,a+\delta]\cap[0,1]}|w(t)|\,\mathrm dt<1$，再取连续 $f$ 满足 $|f|\le1$、$f(a)=1$ 且支集含于该小区间，则左边 $=1$，右边绝对值 $\le\int|w|<1$，矛盾。
