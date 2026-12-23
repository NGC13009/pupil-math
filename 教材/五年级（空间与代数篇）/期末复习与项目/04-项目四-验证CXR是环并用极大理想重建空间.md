# 项目四 验证 $C(X,\mathbb R)$ 是环；用极大理想重建空间

小朋友，给一个空间 $X$，把定义在它上面的所有连续实函数收集起来，规定“逐点相加、逐点相乘”，这些函数就长成了一个交换环：$C(X,\mathbb R)$。更神奇的是，当 $X$ 是紧致 Hausdorff 空间时，这个环里的极大理想竟然一个个对应着 $X$ 的点——想研究空间，可以改去研究函数环；想从环里找回空间，只要把极大理想都找出来，再给它们配上 Zariski 拓扑。这个项目要完成一整套“空间 $\leftrightarrow$ 函数环 $\leftrightarrow$ 极大理想”的验货，并且专门检查：如果把紧致性或 Hausdorff 性拿掉，哪一步会塌。

## 项目目标

完成这个项目后，你要能独立做到五件事：

1. 逐条验证 $C(X,\mathbb R)$ 在逐点加法、乘法下是含单位元的交换环，并证明单位判别法：
   $$
   f\in C(X,\mathbb R)^\times\iff \forall x\in X,\ f(x)\ne0;
   $$
2. 证明对非空紧致 Hausdorff 空间 $X$ 及每点 $x$，
   $$
   \textcolor{blue}{M_x:=\{f\in C(X,\mathbb R):f(x)=0\}}
   $$
   是极大理想；
3. 用**有限子覆盖**与**平方和**证明：$C(X,\mathbb R)$ 的每个极大理想都等于某个 $M_x$，并准确指出紧致性、Hausdorff 性分别用在哪里；
4. 给极大理想集合 $\operatorname{Max}(C(X,\mathbb R))$ 配上 Zariski 拓扑，证明
   $$
   \textcolor{green}{X\cong\operatorname{Max}(C(X,\mathbb R)),\qquad x\mapsto M_x}
   $$
   是同胚，从而可由环重新造出紧致 Hausdorff 空间；
5. 给出反例说明：去掉紧致性或 Hausdorff 性后，结论会怎样失效，并把 AC、Zorn 引理、DC、$\mathrm{AC}_\omega$、LEM 的账记清楚。

## 任务与交付

- **形式**：两人一组；一份 5–7 页报告，一张“环公理 + 极大理想 + 拓扑重建”的证明地图，8 分钟讲解并答辩。
- **必做**：
  1. 写出 $C(X,\mathbb R)$ 的运算，逐条验证环公理，证明单位判别法；
  2. 定义理想、极大理想、求值映射 $\mathrm{ev}_x$，证明 $M_x$ 是极大理想；
  3. 用开集族 $U_f=\{x\in X:f(x)\ne0\}$（$f\in\mathfrak m$）的有限子覆盖，配合 $g=\sum f_i^2$，证明每个极大理想都是某个 $M_x$；
  4. 证明 Zariski 拓扑的基本开集 $D(f)$ 构成拓扑基，证明 $D_X(f)=\{x:f(x)\ne0\}$ 在紧致 Hausdorff 空间中是拓扑基（使用 Urysohn 分离引理）；
  5. 证明 $x\mapsto M_x$ 是同胚，并写清紧致性、Hausdorff 性各自在哪一步使用；
  6. 给出无紧致性（$\mathbb R$ 上的紧支函数理想）和无 Hausdorff 性（两点密着空间）的反例；
  7. 填写逻辑账本。
- **进阶（加分）**：证明若 $X,Y$ 都紧致 Hausdorff 且 $C(X,\mathbb R)\cong C(Y,\mathbb R)$ 为环同构，则 $X\cong Y$；或讨论 $C(X,\mathbb R)$ 的整环条件（证明：对非空紧致 Hausdorff $X$，它是整环当且仅当 $X$ 是单点空间，并解释为什么“$X$ 连通”不够）。
- **硬规矩**：不许说“极大理想就是所有零点集”而不区分 $M_x$ 与一般 $I_F$；不许在 $D_X(f)$ 构成基的证明里偷偷假设 $X$ 是度量空间；不许把“$M_x$ 极大”和“每个极大理想都是 $M_x$”混成一个方向。
- **交付物**：报告 + 证明地图 + 讲解。反例部分必须写出具体函数或具体空间，不能只写“不成立”。

## 数学内核一：$C(X,\mathbb R)$ 是交换环

设 $X$ 是拓扑空间，定义

$$
C(X,\mathbb R):=\{f:X\to\mathbb R\mid f\text{ 连续}\}.
$$

在 $C(X,\mathbb R)$ 上逐点规定

$$
(f+g)(x):=f(x)+g(x),\qquad (fg)(x):=f(x)g(x),
$$
$$
(0)(x):=0,\qquad (1)(x):=1,\qquad (-f)(x):=-f(x).
$$

**引理 4.1（运算封闭）.** 若 $f,g\in C(X,\mathbb R)$，则 $f+g$、$fg$、$-f$ 都在 $C(X,\mathbb R)$ 中；常值函数 $0,1\in C(X,\mathbb R)$。

**证明.** 映射 $x\mapsto(f(x),g(x))$ 是 $X\to\mathbb R^2$ 的连续映射（两个分量连续，由积拓扑的泛性质）；$\mathbb R^2$ 上的加法 $+:\mathbb R^2\to\mathbb R$、乘法 $\cdot:\mathbb R^2\to\mathbb R$ 都是连续映射（对通常度量用 $\varepsilon\text{-}\delta$ 可直接验证）；复合连续映射连续，所以 $f+g$ 与 $fg$ 连续。$-f$ 是连续映射 $t\mapsto-t$ 与 $f$ 的复合；$0,1$ 是常值映射，常值映射连续。$\square$

**定理 4.2.** $C(X,\mathbb R)$ 在上述逐点运算下是含单位元的交换环。更具体地，对每个 $x\in X$，取值映射

$$
\mathrm{ev}_x:C(X,\mathbb R)\to\mathbb R,\qquad f\mapsto f(x)
$$

是含单位元的环同态，并且是满射（因为对任意 $a\in\mathbb R$，常值函数 $a$ 的取值就是 $a$）。

**证明.** 环公理逐点在 $\mathbb R$ 中成立，再对每个 $x\in X$ 验证即可。列成表：

| 公理 | 逐点依据 |
| --- | --- |
| 加法结合律 $(f+g)+h=f+(g+h)$ | 对每个 $x$，$(f(x)+g(x))+h(x)=f(x)+(g(x)+h(x))$ |
| 加法交换律 $f+g=g+f$ | $\mathbb R$ 加法交换 |
| 加法零元 $f+0=f$ | $f(x)+0=f(x)$ |
| 加法逆元 $f+(-f)=0$ | $f(x)+(-f(x))=0$ |
| 乘法结合律 $(fg)h=f(gh)$ | $\mathbb R$ 乘法结合 |
| 乘法交换律 $fg=gf$ | $f(x)g(x)=g(x)f(x)$ |
| 乘法单位元 $1\cdot f=f$ | $1\cdot f(x)=f(x)$ |
| 分配律 $f(g+h)=fg+fh$ | $f(x)(g(x)+h(x))=f(x)g(x)+f(x)h(x)$ |

因为两个函数相等定义为在每一点取值相等，所以这些逐点等式正好给出函数等式。$\mathrm{ev}_x$ 保持加法、乘法和单位元：$\mathrm{ev}_x(f+g)=f(x)+g(x)$，$\mathrm{ev}_x(fg)=f(x)g(x)$，$\mathrm{ev}_x(1)=1$。常数函数给出满射性。$\square$

**例与提醒.** 以 $X=\{0,1\}$（离散拓扑）为例，$f=(1,0)$（即 $f(0)=1,f(1)=0$）与 $g=(0,1)$ 都非零，但 $fg=0$，它们是零因子，所以这个 $C(X,\mathbb R)$ 不是域。若 $X$ 是单点空间，$C(X,\mathbb R)\cong\mathbb R$ 是域；若 $X=\varnothing$，$C(X,\mathbb R)$ 只有一个空函数，且 $0=1$，是零环；以下谈到极大理想时约定 $X\ne\varnothing$，并约定极大理想是**真理想**。

**有界连续函数.** 记 $C_b(X,\mathbb R)$ 为有界连续实函数全体。加法和乘法仍逐点定义，上面的环公理验证一字不改，所以 $C_b(X,\mathbb R)$ 也是含单位元交换环。若 $X$ 紧致，连续函数 $f:X\to\mathbb R$ 的像 $f(X)$ 是 $\mathbb R$ 中的紧集，因而有界（Heine–Borel 定理），所以此时

$$
C(X,\mathbb R)=C_b(X,\mathbb R).
$$

本项目的极大理想定理只需要 $C(X,\mathbb R)$；注意环公理本身不需要 $X$ 紧致。

**命题 4.3（单位判别法）.** 对 $f\in C(X,\mathbb R)$，

$$
f\text{ 是 }C(X,\mathbb R)\text{ 中的可逆元}\iff \forall x\in X,\ f(x)\ne0.
$$

**证明.** 若 $f$ 可逆，存在 $g\in C(X,\mathbb R)$ 使 $fg=1$。对任意 $x$，$f(x)g(x)=1$，故 $f(x)\ne0$。反之，若 $f$ 处处不为 $0$，定义 $g(x):=1/f(x)$。函数 $t\mapsto1/t$ 在 $(0,\infty)$ 与 $(-\infty,0)$ 上都连续，而 $f$ 的像落在 $\mathbb R\setminus\{0\}$ 中；复合得 $g\in C(X,\mathbb R)$，且 $fg=1$。这里按经典实数序，$f(x)\ne0$ 使 $f(x)$ 落在 $(0,\infty)$ 或 $(-\infty,0)$（局部有 $|f(x)|>0$），这一步使用了 LEM，记入附录 B。这里不需要 $X$ 紧致，也不要求 $1/f$ 有界。$\square$

## 数学内核二：极大理想恰为 $M_x$

回忆：环 $R$ 的一个理想 $I$ 是加法子群，且对任意 $r\in R$、$a\in I$ 都有 $ra\in I$；若 $I\ne R$ 且没有严格包含它的真理想，则称 $I$ 为极大理想。

对每点 $x\in X$，记

$$
M_x:=\ker(\mathrm{ev}_x)=\{f\in C(X,\mathbb R):f(x)=0\}.
$$

**命题 4.4.** 设 $X\ne\varnothing$。对每个 $x\in X$，$M_x$ 是 $C(X,\mathbb R)$ 的极大理想；更具体地，

$$
C(X,\mathbb R)/M_x\cong\mathbb R.
$$

**证明.** 因为 $\mathrm{ev}_x$ 是满射环同态且 $M_x=\ker\mathrm{ev}_x$，$M_x$ 是理想。常值函数 $1$ 满足 $1(x)=1\ne0$，所以 $1\notin M_x$，$M_x$ 是真理想。由环同态基本定理，

$$
C(X,\mathbb R)/M_x\cong\operatorname{im}(\mathrm{ev}_x)=\mathbb R.
$$

商环是域，故 $M_x$ 是极大理想。

不引用商环定理也可以直接看：若理想 $I$ 严格包含 $M_x$，取 $f\in I\setminus M_x$，则 $f(x)\ne0$。令 $g:=1-f/f(x)$（这里 $f(x)$ 表示常值函数），则 $g(x)=0$，故 $g\in M_x\subseteq I$；而 $f/f(x)\in I$（理想对乘法封闭），所以

$$
1=g+\frac{f}{f(x)}\in I,
$$

于是 $I=C(X,\mathbb R)$，证明 $M_x$ 极大。$\square$

接下来是核心定理。它的证明只有四步，但每一步都要把依据写清。

**定理 4.5（极大理想的零点定理）.** 设 $X$ 是非空紧致 Hausdorff 空间，$\mathfrak m$ 是 $C(X,\mathbb R)$ 的极大理想。则存在 $x_0\in X$，使

$$
\mathfrak m=M_{x_0}.
$$

因此
$$
\textcolor{green}{\operatorname{Max}(C(X,\mathbb R))=\{M_x:x\in X\}.}
$$

**证明.** 对每个 $f\in\mathfrak m$，令

$$
U_f:=\{x\in X:f(x)\ne0\}=Z(f)^c,
$$

其中 $Z(f)=\{x\in X:f(x)=0\}$。因为 $f$ 连续，$\mathbb R\setminus\{0\}$ 是开集，所以 $U_f=f^{-1}(\mathbb R\setminus\{0\})$ 是 $X$ 中的开集。

**第一步：证明 $\{U_f\}_{f\in\mathfrak m}$ 不可能覆盖 $X$。**  
反设它覆盖 $X$。由 $X$ 紧致，开覆盖 $\{U_f:f\in\mathfrak m\}$ 有有限子覆盖：存在 $f_1,\ldots,f_n\in\mathfrak m$，使

$$
X=\bigcup_{i=1}^nU_{f_i}.
$$

（若 $X\ne\varnothing$，这个有限子覆盖至少含一个集合，故 $n\ge1$。）

**第二步：作平方和。**  
令

$$
g:=f_1^2+f_2^2+\cdots+f_n^2.
$$

因为 $\mathfrak m$ 是理想，每个 $f_i\in\mathfrak m$ 推出 $f_i^2=f_i\cdot f_i\in\mathfrak m$（理想对乘以任意环元素封闭），再由加法封闭得 $g\in\mathfrak m$。

**第三步：$g$ 是单位，导出矛盾。**  
任取 $x\in X$。由有限子覆盖，存在 $i$ 使 $x\in U_{f_i}$，即 $f_i(x)\ne0$；于是 $f_i(x)^2>0$。其他各项 $f_j(x)^2\ge0$，所以

$$
g(x)=f_1(x)^2+\cdots+f_n(x)^2>0.
$$

这对所有 $x\in X$ 成立，因此 $g$ 处处不为 $0$。由命题 4.3，$g$ 是 $C(X,\mathbb R)$ 中的可逆元：存在 $h\in C(X,\mathbb R)$ 使 $gh=1$。因为 $g\in\mathfrak m$ 且 $\mathfrak m$ 是理想，$1=gh\in\mathfrak m$，这与 $\mathfrak m$ 是真理想矛盾。

所以反设不成立：存在 $x_0\in X$，使每个 $f\in\mathfrak m$ 都满足 $f(x_0)=0$；换回集合语言就是

$$
\mathfrak m\subseteq M_{x_0}.
$$

**第四步：极大性给出相等。**  
由命题 4.4，$M_{x_0}$ 是真理想。$\mathfrak m\subseteq M_{x_0}$，而 $\mathfrak m$ 是极大理想，所以必有 $\mathfrak m=M_{x_0}$。

反过来，命题 4.4 说明每个 $M_x$ 都是极大理想。因此极大理想全体恰好是 $\{M_x:x\in X\}$。$\square$

> [!IMPORTANT] 紧致性与 Hausdorff 性用在哪里
> - **紧致性**：定理 4.5 的证明中，把开覆盖 $\{U_f\}_{f\in\mathfrak m}$ 缩成有限子覆盖 $U_{f_1},\ldots,U_{f_n}$，才能作**有限**平方和 $g$ 并使用单位判别法，进而得到公共零点 $x_0$。没有紧致性，这一步会失败（见 $\mathbb R$ 上的紧支函数反例）。
> - **Hausdorff 性**：上面纯代数分类“每个极大理想都等于某个 $M_x$”这一步并没有用到 Hausdorff 性；但是要把 $X$ 的**点**和**极大理想**一一对应并重建拓扑，Hausdorff 性必不可少。它保证连续实函数能分开点和闭集（Urysohn 分离引理），从而 $x\mapsto M_x$ 是单射、非零集（余零集）$D_X(f)$ 足够多。没有 Hausdorff 性时，不同的点可能给出同一个 $M_x$（见两点密着空间反例），空间无法由极大理想忠实地重建。
> - 因而在“$X$ 紧致 Hausdorff 时，用极大理想重建 $X$”这个完整定理里，两个假设都不能删。定理 4.5 本身陈述时保留紧致 Hausdorff，是因为它紧接着服务于下一节的重建；不要把“分类步骤只用了紧致性”误解成 Hausdorff 性无关紧要。

> [!NOTE] 这一步用到的逻辑
> 证明从“$x_0$ 不存在”推出“每个 $x$ 都有某个 $f\in\mathfrak m$ 使 $f(x)\ne0$”，再得到开覆盖并反证；这里用了经典量词否定（排中律 LEM）。紧致性只给出有限子覆盖的存在，没有对 $x$ 或 $f$ 做无限选择，所以定理 4.5 不使用 AC。

## 数学内核三：用极大理想重建空间

定理 4.5 给出了集合层面的满射 $X\to\operatorname{Max}(C(X,\mathbb R))$，$x\mapsto M_x$。要重建**拓扑空间**，还要做两件事：证明它单射，并给极大理想集合配上与 $X$ 同胚的拓扑。

### 极大理想上的 Zariski 拓扑

记 $\operatorname{Max}(C(X,\mathbb R))$ 为 $C(X,\mathbb R)$ 的极大理想全体。对 $f\in C(X,\mathbb R)$，定义

$$
D(f):=\{\mathfrak m\in\operatorname{Max}(C(X,\mathbb R)):f\notin\mathfrak m\}.
$$

先说明极大理想是素理想：若 $fg\in\mathfrak m$ 而 $f\notin\mathfrak m$，则理想 $(\mathfrak m,f)=C(X,\mathbb R)$，所以存在 $a\in\mathfrak m$、$b\in C(X,\mathbb R)$ 使 $a+bf=1$；乘以 $g$ 得 $ag+bfg=g$，左边两项都在 $\mathfrak m$ 中，故 $g\in\mathfrak m$。因此若 $f,g\notin\mathfrak m$，则不可能 $fg\in\mathfrak m$，即 $fg\notin\mathfrak m$；反过来，若 $fg\notin\mathfrak m$，由理想对任意乘法封闭，不可能有 $f\in\mathfrak m$ 或 $g\in\mathfrak m$，所以 $f,g\notin\mathfrak m$。于是

$$
D(f)\cap D(g)=D(fg),\qquad D(1)=\operatorname{Max}(C(X,\mathbb R)),\qquad D(0)=\varnothing.
$$

这说明 $\{D(f):f\in C(X,\mathbb R)\}$ 是某个拓扑的基：对有限交封闭、覆盖全集（由 $D(1)$ 覆盖）。把这个基生成的拓扑称为 $\operatorname{Max}(C(X,\mathbb R))$ 上的 **Zariski 拓扑**。其闭集正是形如

$$
V(I):=\{\mathfrak m\in\operatorname{Max}(C(X,\mathbb R)):I\subseteq\mathfrak m\}
$$

的集合（$I$ 为理想）。

### Urysohn 分离引理

**引理 4.6（Urysohn 分离引理）.** 设 $X$ 是紧致 Hausdorff 空间，$A,B\subseteq X$ 是不交闭集。则存在连续函数 $f:X\to[0,1]$，使

$$
f(a)=0\quad(a\in A),\qquad f(b)=1\quad(b\in B).
$$

特别地，若 $F\subseteq X$ 闭且 $x\notin F$，则存在 $f\in C(X,\mathbb R)$ 使 $f(x)=1$、$f|_F=0$。

**证明思路.** 紧致 Hausdorff 空间是正规的：先用有限子覆盖证明一点与不交闭集可以被不交开集分开，再用有限子覆盖把两个不交闭集分开。正规性给出：若闭集 $F$ 含于开集 $U$，存在开集 $V$ 使

$$
F\subseteq V\subseteq\overline V\subseteq U.
$$

取 $U_1:=X\setminus B$，先选开集 $U_0$ 使 $A\subseteq U_0\subseteq\overline{U_0}\subseteq U_1$；再对二进有理数 $q=\frac{k}{2^n}\in[0,1]$ 逐层选取开集 $U_q$，使 $q<q'$ 时 $\overline{U_q}\subseteq U_{q'}$。定义

$$
f(x):=\inf\{q\in\mathbb Z[\tfrac12]\cap[0,1]:x\in U_q\}
$$

（若集合为空，取下确界为 $1$）。由嵌套关系可得 $|f(x)-f(y)|$ 受相邻二进层控制，从而 $f$ 连续；且 $A$ 上 $f=0$，$B$ 上 $f=1$。每一步的层数有限，但总共有可数多步，标准构造要逐层作可数次选取，记账依赖选择 DC（DC 蕴含 $\mathrm{AC}_\omega$；在 ZFC 中可用）。$\square$

> [!NOTE] 这里不能只写一句“连续”了事
> 引理 4.6 的完整证明属于一般拓扑的标准内容，核心是正规性与二进有理数构造；我们在正文把它作为已陈述的引理使用，并把证明中的可数次选取记入账本。对度量空间（如 $\mathbb R^n$ 中的闭集），也可以用距离函数 $d(x,A)/(d(x,A)+d(x,B))$ 直接造出 $f$，不需要选择；但一般紧致 Hausdorff 空间没有现成距离，必须用 Urysohn 引理。

### 重建定理

**定理 4.7（Gelfand–Kolmogorov 型重建定理）.** 设 $X$ 是非空紧致 Hausdorff 空间。令

$$
\Phi:X\to\operatorname{Max}(C(X,\mathbb R)),\qquad \Phi(x):=M_x,
$$

并给右边配 Zariski 拓扑。则 $\Phi$ 是同胚。

**证明.**

1. **满射。** 由定理 4.5，每个极大理想都是某个 $M_x$。
2. **单射。** 设 $x\ne y$。因为 $X$ 紧致 Hausdorff，单点集 $\{x\}$ 是闭集（Hausdorff 空间是 $T_1$），且 $y\notin\{x\}$。由引理 4.6，存在 $f\in C(X,\mathbb R)$ 使 $f(y)=1$、$f(x)=0$。于是 $f\in M_x$ 但 $f\notin M_y$，所以 $M_x\ne M_y$。
3. **基本开集的原像。** 对 $f\in C(X,\mathbb R)$，记
   $$
   D_X(f):=\{x\in X:f(x)\ne0\}.
   $$
   它是 $X$ 中的开集（连续函数把开集 $\mathbb R\setminus\{0\}$ 的原像拉回开集）。直接计算：
   $$
   \Phi^{-1}(D(f))
   =\{x\in X:M_x\in D(f)\}
   =\{x\in X:f\notin M_x\}
   =\{x\in X:f(x)\ne0\}
   =D_X(f).
   $$
4. **$D_X(f)$ 构成 $X$ 的拓扑基。** 任取 $x\in X$ 及开邻域 $U$。则 $F:=X\setminus U$ 是闭集且 $x\notin F$。由引理 4.6，存在 $f\in C(X,\mathbb R)$ 使 $f(x)=1$、$f|_F=0$。于是
   $$
   x\in D_X(f)\quad\text{且}\quad D_X(f)\subseteq X\setminus F=U.
   $$
   所以每个开集都是若干 $D_X(f)$ 的并，$\{D_X(f)\}$ 是 $X$ 的基。
5. **同胚。** 由第 3 步，Zariski 基元素 $D(f)$ 在 $\Phi$ 下的原像是 $X$ 的基元素 $D_X(f)$，所以 $\Phi$ 连续。又 $\Phi$ 是双射，且 $X$ 的每个基元素 $D_X(f)$ 在 $\Phi$ 下的像是 $D(f)$（由第 3 步取像即可），所以 $\Phi$ 把基元素送到基元素，从而是开映射。双射、连续、开映射即同胚。$\square$

**推论 4.8.** 若 $X,Y$ 都是非空紧致 Hausdorff 空间，且存在环同构 $C(X,\mathbb R)\cong C(Y,\mathbb R)$，则 $X\cong Y$。

**证明.** 环同构 $\alpha:C(X,\mathbb R)\to C(Y,\mathbb R)$ 把极大理想双射到极大理想：$\mathfrak m\mapsto\alpha(\mathfrak m)$。并且 $f\notin\mathfrak m\iff\alpha(f)\notin\alpha(\mathfrak m)$，所以它把 Zariski 基本开集 $\mathcal D_X(f):=\{\mathfrak m\in\operatorname{Max}(C(X,\mathbb R)):f\notin\mathfrak m\}$ 送到 $\mathcal D_Y(\alpha(f)):=\{\mathfrak n\in\operatorname{Max}(C(Y,\mathbb R)):\alpha(f)\notin\mathfrak n\}$，从而是 $\operatorname{Max}(C(X,\mathbb R))$ 到 $\operatorname{Max}(C(Y,\mathbb R))$ 的同胚。与定理 4.7 的两个同胚复合，得 $X\cong Y$。$\square$

### 逻辑账本

| 步骤 | 用到的原则 | 记账 |
| --- | --- | --- |
| 环公理、单位判别法、$M_x$ 极大 | 逐点运算、连续复合、构造倒数 | 不用 AC；构造连续倒数 $1/f$ 时由 $f(x)\ne0$ 得局部 $\lvert f(x)\rvert>0$（以及倒数在 $\mathbb R\setminus\{0\}$ 上连续）使用经典实数序/LEM，记入附录 B |
| 定理 4.5 极大理想分类 | 开覆盖取有限子覆盖；平方和；反证与量词否定 | 不用 AC；使用 LEM，记入附录 B |
| 引理 4.6 Urysohn 分离与定理 4.7 重建 | 紧致 Hausdorff 的正规性；二进有理数逐层选取开集 | 用 DC（蕴含 $\mathrm{AC}_\omega$）；Urysohn 标准二进构造用 DC，记入附录 B |
| Zariski 拓扑与基本开集 | 极大理想是素理想；有限交、任意并 | 按经典逻辑（LEM 可用），不用 AC |
| 反例一：$C_c(\mathbb R)$ 延拓为极大理想 | Zorn 引理 | 等价于 AC，记入附录 B |
| 反例二：密着两点空间 | 连续函数取常值的直接证明 | 不用 AC |

## 假设不能丢：两个反例

### 反例一：没有紧致性，极大理想不必是 $M_x$

取 $X=\mathbb R$ 配通常拓扑。令

$$
C_c(\mathbb R):=\{f\in C(\mathbb R,\mathbb R):\overline{\{x:f(x)\ne0\}}\text{ 是紧集}\}
$$

为紧支连续函数全体。

- **它是理想。** $f,g$ 的支集都紧，则 $f+g$ 的支集包含于两者支集的并的闭包，仍紧；$h\in C(\mathbb R,\mathbb R)$ 与 $f\in C_c(\mathbb R)$ 的乘积支集包含于 $f$ 的支集，仍紧。所以 $C_c(\mathbb R)$ 对加法与乘任意连续函数封闭。
- **它是真理想。** 常值函数 $1$ 的支集是 $\overline{\mathbb R}=\mathbb R$，不紧，所以 $1\notin C_c(\mathbb R)$。
- **它没有公共零点。** 对任意 $x\in\mathbb R$，设
  $$
  f_x(t):=\max\{0,1-|t-x|\}.
  $$
  它连续，支集含于 $[x-1,x+1]$ 是紧集，且 $f_x(x)=1\ne0$，所以 $x\notin Z(C_c(\mathbb R))$。因此
  $$
  \bigcap_{f\in C_c(\mathbb R)}Z(f)=\varnothing.
  $$
- **用 Zorn 引理造极大理想。** 在含单位元的环中，每个真理想都包含于某个极大理想（标准证明用 Zorn 引理：按包含关系考虑所有包含 $C_c(\mathbb R)$ 的真理想，链的并仍是真理想，取极大元）。这里用到 **Zorn 引理**，它等价于选择公理 AC，记入附录 B。取极大理想 $\mathfrak m\supseteq C_c(\mathbb R)$。若 $\mathfrak m=M_x$ 对某 $x$ 成立，则 $C_c(\mathbb R)\subseteq M_x$，即所有紧支连续函数在 $x$ 都为零；但 $f_x\in C_c(\mathbb R)$ 且 $f_x(x)=1$，矛盾。因此 $\mathfrak m\ne M_x$ 对所有 $x$ 成立。

这说明：**没有紧致性，定理 4.5 的结论会失败。** 定理 4.5 证明中“有限子覆盖 + 有限平方和”这一步，正是紧致性发挥作用的地方。

### 反例二：没有 Hausdorff 性，点分不开，重建失败

取两点集 $X=\{p,q\}$，配密着拓扑（indiscrete topology）

$$
\tau=\{\varnothing,X\}.
$$

它是紧致的：$X$ 的任意开覆盖中必有一个成员是 $X$（因为非空开集只有 $X$），单个成员就是有限子覆盖。

先看 $C(X,\mathbb R)$。设 $f:X\to\mathbb R$ 连续。若 $f(p)\ne f(q)$，取一个含 $f(p)$ 但不含 $f(q)$ 的开区间 $V\subseteq\mathbb R$（例如以 $f(p)$ 为中心、半径小于 $|f(p)-f(q)|/2$ 的开球）。由连续性，$f^{-1}(V)$ 是 $X$ 的开集，它包含 $p$ 但不包含 $q$，这与 $X$ 的非空开集只有 $X$ 矛盾。因此 $f(p)=f(q)$，所有连续函数都是常值函数，$C(X,\mathbb R)\cong\mathbb R$。

$\mathbb R$ 是域，唯一的极大理想是零理想 $\{0\}$（这里指常值零函数）。而

$$
M_p=\{f:f(p)=0\}=\{0\}=M_q.
$$

并且 $M_p=M_q$ 确实就是这个环唯一的极大理想，所以此时定理 4.5 的集合等式“极大理想都等于某个 $M_x$”仍然成立（定理 4.5 的证明只用到紧致性，没有用到 Hausdorff 性）；但是映射

$$
\Phi:X\to\operatorname{Max}(C(X,\mathbb R)),\qquad p\mapsto M_p,\ q\mapsto M_q
$$

把 $p,q$ 都送到同一个极大理想，不是单射。更不用说恢复出蹲在 $X$ 里的两个不同点以及它们的拓扑了。

这说明：**Hausdorff 性（至少“连续实函数能区分点”这一性质）对于单射和拓扑重建是不可缺的。** 在紧致 Hausdorff 空间中，这一性质由 Urysohn 分离引理保证；在密着两点空间中，函数太少，两个点被“粘”成了同一个极大理想。

> [!WARNING] 不要把两个反例的作用混在一起
> - 无紧致性：连“极大理想都是某个 $M_x$”都可能错，因为有限子覆盖造不出来。
> - 无 Hausdorff 性：极大理想可能仍然是 $M_x$，但不同的 $x$ 给出同一个 $M_x$，点无法被连续函数分开，重建不出原空间。
> 所以 $\textcolor{red}{\text{紧致 + Hausdorff}}$ 在完整重建定理中各自负责不同的一步，不能只留一个。

## 常见错误：极大理想部分的坑

1. **把 $M_x$ 极大与每个极大理想是 $M_x$ 当成同一件事。** 前者只用求值映射满射；后者要用紧致性和有限子覆盖（定理 4.5）。只证前者就宣布“极大理想恰为 $M_x$”少了一半。
2. **把“$f$ 处处不为零”说成“$f$ 属于某个真理想”。** 恰恰相反：处处不为零的连续函数 $f$ 有连续倒数 $1/f$，所以是单位；任何包含它的理想都是全环。
3. **平方和写成一般和。** 必须是实函数的平方和；$f_1^2+\cdots+f_n^2=0$ 当且仅当每个 $f_i=0$，这正是需要实数的有序性。若写成 $\sum f_i$，各项可能抵消，就造不出处处为正的函数。$\textcolor{red}{\text{平方和这一步不能省成一般和}}$。
4. **忘记说明 $1/g$ 连续。** 由 $g$ 处处不为零且连续，$1/g$ 是连续函数 $t\mapsto1/t$ 与 $g$ 的复合；这一步若漏掉，单位判别法就不完整。
5. **把 $M_x$ 和 $I_F=\{f:f|_F=0\}$ 混淆。** $I_F$ 是理想，并且 $I_F=\bigcap_{x\in F}M_x$；当 $F$ 有两个不同点且 $X$ 紧致 Hausdorff 时，$I_F$ 严格包含于某个 $M_x$（用 Urysohn 取 $f$ 在 $F$ 一点为 $1$、在 $x$ 为 $0$），所以 $I_F$ 不是极大理想。$F=\varnothing$ 时 $I_F$ 是全环，也不是极大理想。
6. **在 Zariski 拓扑里用“$D(f)$ 任意交”而不验证。** 基只要求有限交：$D(f)\cap D(g)=D(fg)$；任意并自动得到开集。要证明 $D_X(f)$ 是 $X$ 的基，必须用 Urysohn 引理，不能只在度量空间里用距离函数冒充一般证明。
7. **说“$C(X,\mathbb R)$ 是整环/域”，或把“$X$ 连通”当成“没有零因子”。** $X=\{0,1\}$ 时 $(1,0)(0,1)=0$，有零因子；连通也不够：$X=[0,1]$ 上 $f(x)=\max\{0,\tfrac12-x\}$ 与 $g(x)=\max\{0,x-\tfrac12\}$ 都非零连续，但处处 $fg=0$。事实上对非空紧致 Hausdorff 空间 $X$，$C(X,\mathbb R)$ 是整环当且仅当 $X$ 是单点空间：若 $x\ne y$，取不交开邻域 $U\ni x$、$V\ni y$，由 Urysohn 引理可取非零连续函数 $f,g$ 分别支撑在 $U,V$ 中，则 $fg=0$。
8. **忘了 $X=\varnothing$ 的零环。** 空空间上 $C(\varnothing,\mathbb R)$ 只有一个函数，$0=1$，按照“极大理想是真理想”的约定它没有极大理想；所以定理 4.5、4.7 都先声明 $X\ne\varnothing$。

## 工作坊：三维验货

### 第一关：环公理与单位

每人选三条环公理写逐点验证；然后把 $C(X,\mathbb R)$ 的加法、乘法、零元、单位元、加法逆元各检查一次。小组互相抽查：$1/f$ 连续的理由写了吗？$X=\varnothing$ 时会发生什么？

### 第二关：极大理想侦探

给定一个极大理想 $\mathfrak m$，按下面四张卡片推理：

1. **开覆盖卡**：对每个 $f\in\mathfrak m$，写 $U_f=\{f\ne0\}$，它是开集；
2. **紧致卡**：若 $X$ 紧致且这些开集覆盖 $X$，抽有限个 $f_1,\ldots,f_n$；
3. **平方和卡**：$g=\sum f_i^2\in\mathfrak m$ 且处处 $>0$，所以 $1/g$ 连续，$1\in\mathfrak m$，矛盾；
4. **极大性卡**：所以存在 $x_0$ 使 $\mathfrak m\subseteq M_{x_0}$，极大性给出 $\mathfrak m=M_{x_0}$。

每一张卡片都要能回答“这一步用了哪个假设”。

### 第三关：把拓扑装回去

先画出 $\operatorname{Max}(C(X,\mathbb R))$ 的 Zariski 基 $D(f)$，再把 $D(f)$ 拉回到 $X$ 上得到 $D_X(f)=\{f\ne0\}$。用 Urysohn 引理证明：任意开集 $U$ 和 $x\in U$，都能找到一个 $D_X(f)$ 夹在中间。最后检查 $\Phi(x)=M_x$ 的满射、单射、连续、开映射四条。

### 第四关：压力测试

- 对 $X=\mathbb R$ 和 $C_c(\mathbb R)$，写出为什么它不是 $M_x$ 的证明，并说明 Zorn 引理用在哪里；
- 对两点密着空间 $\{p,q\}$，写出为什么 $C(X,\mathbb R)\cong\mathbb R$，并解释是哪一条重建性质失败了。

## 评分表

| 维度 | 分值 | 评分要点 |
| --- | --- | --- |
| 环公理与单位判别法 | 15 | 逐点运算、连续性、8 条环公理或完整表格；单位判别法双向写全 |
| $M_x$ 是极大理想 | 15 | 求值同态、核、满射、商环或直接理想论证 |
| 每个极大理想都是 $M_x$ | 25 | 开集 $U_f$ 构造正确；有限子覆盖；平方和 $g$；$g\in\mathfrak m$；$1/g$ 连续；矛盾；极大性得相等 |
| 拓扑重建 | 25 | Zariski 基；Urysohn 引理与 $D_X(f)$ 基；单射、满射、连续、开映射四条完整 |
| 假设与反例 | 10 | 无紧致、无 Hausdorff 两个反例都具体；能分清各自击坏哪一步 |
| 账本与表达 | 10 | 紧致/Hausdorff 使用位置准确；Zorn、DC（蕴含 $\mathrm{AC}_\omega$）、LEM 记账；证明地图清楚 |
| 合计 | 100 | 只证“$M_x$ 极大”而不证“每个极大理想是 $M_x$”少核心分；Urysohn 引理处凭空说“取连续函数”扣分 |

进阶部分最多加 $8$ 分（总分不超过 $100$）。

## 交付前检查清单

- [ ] $C(X,\mathbb R)$ 的加法、乘法、单位元、零元都逐点验证过；$X\ne\varnothing$ 的约定写在定理前。
- [ ] 单位判别法的反方向写出了 $1/f$ 为什么连续。
- [ ] 定理 4.5 中 $U_f$ 确实是开集；有限子覆盖不是从全空间开覆盖里凭空抽出来的，而是由紧致性保证。
- [ ] 平方和 $g$ 属于 $\mathfrak m$ 的理由是“理想对乘任意元素和加法封闭”。
- [ ] $g$ 处处 $>0$，因此 $1/g$ 存在且连续；于是 $1\in\mathfrak m$，与真理想矛盾。
- [ ] 得到 $\mathfrak m\subseteq M_{x_0}$ 后用了极大性，且知道 $M_{x_0}$ 是真理想。
- [ ] 重建部分单射用了 Hausdorff 性与 Urysohn 分离；$D_X(f)$ 构成基也用了 Urysohn，没有偷用度量。
- [ ] 两个反例都具体：$C_c(\mathbb R)$ 的公共零点为空；密着两点空间上的连续函数都是常数。
- [ ] 逻辑账本写明 Zorn 引理（AC）用在反例一，DC（蕴含 $\mathrm{AC}_\omega$）用在 Urysohn 构造，定理 4.5 的有限子覆盖不用 AC。

## 动手试试

1. 完整验证 $C(X,\mathbb R)$ 是交换环：逐条检查加法结合律、加法逆元、乘法结合律、乘法单位元、分配律；并说明 $X=\varnothing$ 时这个环是什么样。
2. 证明单位判别法，并具体分析 $X=\{0,1\}$（离散拓扑）：写出 $C(X,\mathbb R)$ 与 $\mathbb R\times\mathbb R$ 的环同构；列出所有极大理想、所有可逆元和一对零因子。
3. 设 $f_1,\ldots,f_n\in C(X,\mathbb R)$。证明
   $$
   \bigcap_{i=1}^n Z(f_i)=Z\left(\sum_{i=1}^n f_i^2\right).
   $$
   再用这个等式和“闭集有限交性质”给定理 4.5 写一个与正文不同（但等价）的证明。
4. 在 $X=\mathbb R$ 上，详细验证 $C_c(\mathbb R)$ 是真理想、没有公共零点；说明如何用 Zorn 引理得到极大理想 $\mathfrak m\supseteq C_c(\mathbb R)$，以及为什么 $\mathfrak m\ne M_x$ 对所有 $x$ 成立。Zorn 引理在逻辑账本中记为什么？
5. 对两点密着空间 $X=\{p,q\}$，证明每个连续函数 $f:X\to\mathbb R$ 都是常值函数；求出 $C(X,\mathbb R)$ 的唯一极大理想，并比较 $M_p$、$M_q$。在这个例子里，“极大理想都是某个 $M_x$”还成立吗？“$x\mapsto M_x$ 是单射”成立吗？这说明 Hausdorff 性在重建定理中负责什么？
6. 设 $X,Y$ 都是非空紧致 Hausdorff 空间。证明：若 $C(X,\mathbb R)\cong C(Y,\mathbb R)$ 为环同构，则 $X\cong Y$。请写清环同构如何作用于极大理想和 Zariski 基本开集。

> [!SUCCESS]- 答案与提示
> 1. 逐点验证：对任意 $x\in X$，$\mathbb R$ 满足 $(f(x)+g(x))+h(x)=f(x)+(g(x)+h(x))$、$f(x)+(-f(x))=0$、$(f(x)g(x))h(x)=f(x)(g(x)h(x))$、$1\cdot f(x)=f(x)$、$f(x)(g(x)+h(x))=f(x)g(x)+f(x)h(x)$，所以对应函数等式成立。连续性方面，$f+g$、$fg$ 是连续映射 $(f,g):X\to\mathbb R^2$ 与 $\mathbb R^2$ 上连续加法/乘法的复合，$-f$ 是 $f$ 与连续映射 $t\mapsto-t$ 的复合，常值 $0,1$ 连续。所以 $C(X,\mathbb R)$ 是含单位元交换环。若 $X=\varnothing$，只有一个空函数 $f=\varnothing$，所有运算仍是它，且 $0=1$，这是零环；它不是域，按真理想约定也没有极大理想。
> 2. 单位判别法：若 $fg=1$，则对每点 $x$，$f(x)g(x)=1$，故 $f(x)\ne0$；反过来若 $f$ 处处不为 $0$，$g(x)=1/f(x)$ 是连续函数 $t\mapsto1/t$ 与 $f$ 的复合（按经典实数序理解；构造连续倒数的 LEM 记账见正文与附录 B），满足 $fg=1$。对 $X=\{0,1\}$，映射
>    $$
>    \Theta:C(X,\mathbb R)\to\mathbb R\times\mathbb R,\qquad f\mapsto(f(0),f(1))
>    $$
>    是双射（任意一对实数都能定义函数 $0\mapsto a,1\mapsto b$，在离散空间上自动连续），并且保持逐点加法和乘法，所以是环同构。于是极大理想是 $\{(0,b):b\in\mathbb R\}=M_0$ 和 $\{(a,0):a\in\mathbb R\}=M_1$（对应 $\mathbb R\times\mathbb R$ 的两个坐标理想 $0\times\mathbb R$、$\mathbb R\times0$）。可逆元是 $a\ne0$ 且 $b\ne0$ 的函数；零因子例如 $(1,0)$ 与 $(0,1)$。
> 3. 对每个 $x\in X$，实数平方非负，$\sum f_i(x)^2=0\iff$ 每个 $f_i(x)=0$，所以 $x$ 属于左边当且仅当属于右边。FIP 版证明：设 $I$ 是 $C(X,\mathbb R)$ 的真理想。对任意有限个 $f_1,\ldots,f_n\in I$，$g=\sum f_i^2\in I$。若 $\bigcap_{i=1}^nZ(f_i)=\varnothing$，由上式 $Z(g)=\varnothing$，即 $g$ 处处不为零，于是 $1/g$ 连续且是 $g$ 的逆，$g$ 为单位；理想 $I$ 含单位 $g$，故 $1=gg^{-1}\in I$，与 $I$ 真矛盾。所以 $I$ 中任意有限个函数的零点集交非空，即闭集族 $\{Z(f):f\in I\}$ 有有限交性质。$X$ 紧致，故这族闭集的总交非空（若不交，则补集 $\{U_f:f\in I\}$ 构成开覆盖，有限子覆盖给出有限个 $Z(f)$ 交为空，矛盾）。取 $x_0\in\bigcap_{f\in I}Z(f)$，则 $I\subseteq M_{x_0}$；若 $I$ 极大，则 $I=M_{x_0}$。
> 4. 理想：若 $f,g\in C_c(\mathbb R)$，则 $\operatorname{supp}(f+g)\subseteq\overline{\operatorname{supp}(f)\cup\operatorname{supp}(g)}$ 紧；若 $h\in C(\mathbb R,\mathbb R)$，则 $\operatorname{supp}(hf)\subseteq\operatorname{supp}(f)$ 紧；所以 $C_c(\mathbb R)$ 对加法与乘任意连续函数封闭。它不含常值函数 $1$（支集为 $\mathbb R$ 不紧），所以是真理想。公共零点为空：对任意 $x\in\mathbb R$，$f_x(t)=\max\{0,1-|t-x|\}$ 连续、支集在 $[x-1,x+1]$ 内紧，且 $f_x(x)=1$。由含单位元环的极大理想定理（Zorn 引理：所有包含 $C_c$ 的真理想按包含关系构成偏序集，任意链的并仍是真理想，取极大元），得极大理想 $\mathfrak m\supseteq C_c(\mathbb R)$。若 $\mathfrak m=M_x$，则每个 $f\in C_c(\mathbb R)$ 都在 $x$ 为零，与 $f_x(x)=1$ 矛盾。所以在 $\mathbb R$ 上确实存在不等于任何 $M_x$ 的极大理想；这说明紧致性不能从定理 4.5 中删掉。Zorn 引理记入附录 B 的 AC 账本。
> 5. 连续函数常值：设 $f(p)\ne f(q)$。取 $\varepsilon=|f(p)-f(q)|/2>0$，令 $V=(f(p)-\varepsilon,f(p)+\varepsilon)$，它是 $\mathbb R$ 的开集，含 $f(p)$ 不含 $f(q)$。由连续性，$f^{-1}(V)$ 是 $X$ 的开集，含 $p$ 不含 $q$，既不是 $\varnothing$ 也不是 $X$，与密着拓扑只有 $\varnothing,X$ 两个开集矛盾。因此 $f(p)=f(q)$，$C(X,\mathbb R)$ 就是常值函数全体，环同构于 $\mathbb R$。唯一极大理想是 $\{0\}$。$M_p=\{f:f(p)=0\}=\{0\}$，$M_q=\{0\}$，所以 $M_p=M_q=\{0\}$。在这个例子里，“极大理想都等于某个 $M_x$”作为集合等式仍然成立（极大理想只有 $\{0\}$，它等于 $M_p$ 也等于 $M_q$），但 $p\mapsto M_p$、$q\mapsto M_q$ 不是单射：两个不同点落到同一个极大理想。因此不能从极大理想集合分辨出 $p,q$，也无法恢复原来的两点密着拓扑。Hausdorff 性在重建定理中负责让连续实函数能分开不同点（通过 Urysohn 分离引理），从而保证 $\Phi$ 单射以及 $D_X(f)$ 足够多、构成拓扑基；缺少它，重建就会把不同点粘在一起。
> 6. 设 $\alpha:C(X,\mathbb R)\to C(Y,\mathbb R)$ 是环同构。对 $X$ 的极大理想 $\mathfrak m$，$\alpha(\mathfrak m)$ 是 $Y$ 的极大理想：若 $\alpha(\mathfrak m)\subseteq J$ 为理想，则 $\mathfrak m\subseteq\alpha^{-1}(J)$，由极大性得 $\alpha^{-1}(J)=\mathfrak m$ 或全环，对应 $J=\alpha(\mathfrak m)$ 或全环；且 $\alpha(\mathfrak m)$ 是真理想。映射 $\mathfrak m\mapsto\alpha(\mathfrak m)$ 有逆 $\mathfrak n\mapsto\alpha^{-1}(\mathfrak n)$，故是双射。又
>    $$
>    f\notin\mathfrak m\iff\alpha(f)\notin\alpha(\mathfrak m),
>    $$
>    所以 $\mathcal D_X(f)$ 被送到 $\mathcal D_Y(\alpha(f))$。因此 $\alpha$ 诱导的双射把 Zariski 基本开集对应到基本开集，是同胚
>    $$
>    \operatorname{Max}(C(X,\mathbb R))\cong\operatorname{Max}(C(Y,\mathbb R)).
>    $$
>    由定理 4.7，$X\cong\operatorname{Max}(C(X,\mathbb R))\cong\operatorname{Max}(C(Y,\mathbb R))\cong Y$，故 $X\cong Y$。
