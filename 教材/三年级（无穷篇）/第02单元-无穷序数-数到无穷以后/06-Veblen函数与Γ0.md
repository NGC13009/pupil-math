# 2.6 Veblen 函数与 Γ₀

小朋友，$\varepsilon_0$ 是方程 $\omega^\alpha=\alpha$ 的最小解。那如果继续问：函数 $\alpha\mapsto\varepsilon_\alpha$ 自己有没有不动点？它的不动点又能不能再排成一列、再取不动点？这样一层一层问下去，会不会永远问不完？

维布伦（Veblen）想出了一个整齐的办法：把“取不动点”本身做成一张层级表。这一节就沿着这张表，一直走到 $\textcolor{blue}{\Gamma_0}$。

## 不动点枚举与“公共不动点”

先回忆 2.5 节：正规函数 $f$ 严格增且连续；它的不动点 $f(\delta)=\delta$ 组成无界闭类，所以可以按从小到大顺序枚举成

$$
\delta_0<\delta_1<\delta_2<\cdots<\delta_\alpha<\cdots.
$$

这个枚举函数 $\alpha\mapsto\delta_\alpha$ 本身也是正规函数：严格增是排序给的；在极限指标 $\lambda$ 处，$\delta_\lambda=\sup_{\alpha<\lambda}\delta_\alpha$，这来自不动点类的闭性。

> [!WARNING] 不动点是 $\varphi(\delta)=\delta$
> 说“$\delta$ 是 $\varphi$ 的不动点”，永远是说**把 $\delta$ 代进函数后仍得 $\delta$**，即 $\varphi(\delta)=\delta$；不是说 $\varphi(0)=\delta$。下面 $\Gamma_0$ 的定义里会出现 $\varphi_{\Gamma_0}(0)=\Gamma_0$，那是另一个方程，别和“关于变量 $\beta$ 的不动点”混在一起。

## Veblen 层级

**定义 2.6.1（Veblen 函数，Veblen function）**  
按序数 $\alpha$ 递归定义一族正规函数 $\varphi_\alpha:\mathrm{Ord}\to\mathrm{Ord}$：

1. $\textcolor{blue}{\varphi_0(\beta)=\omega^\beta}$。
2. 若 $\alpha=\gamma+1$，令 $\varphi_\alpha$ 按从小到大枚举所有 $\varphi_\xi$（$\xi\le\gamma$）的**公共不动点**：
   $$
   \varphi_\xi(\delta)=\delta\quad\text{对所有 }\xi\le\gamma.
   $$
3. 若 $\alpha=\lambda$ 是极限序数，令 $\varphi_\lambda$ 按从小到大枚举所有 $\varphi_\xi$（$\xi<\lambda$）的公共不动点：
   $$
   \varphi_\xi(\delta)=\delta\quad\text{对所有 }\xi<\lambda.
   $$

一族正规函数的公共不动点仍然组成无界闭类。下面把这句话写成可验证的构造，设非空指标集 $I$ 由序数组成（后继层取 $I=\{\xi:\xi\le\gamma\}$，极限层取 $I=\{\xi:\xi<\lambda\}$），并令
$$
T(\beta):=\sup_{\xi\in I}\varphi_\xi(\beta),\qquad \beta\in\mathrm{Ord}.
$$
每个 $\varphi_\xi$ 都是正规函数，故 $\varphi_\xi(\beta)\ge\beta$（2.5 节已证），从而 $T(\beta)\ge\beta$。固定 $\beta_0$，递归令 $\beta_{n+1}=T(\beta_n)$，并令 $\beta_\omega=\sup_{n<\omega}\beta_n$。若某项 $\beta_n$ 已是所有 $\varphi_\xi$ 的公共不动点，就取 $\delta=\beta_n$；以下设没有有限项是公共不动点，则每项 $\beta_n$ 都不是公共不动点，故某项 $\varphi_\xi(\beta_n)>\beta_n$，从而 $\beta_{n+1}=T(\beta_n)>\beta_n$，序列严格增，$\beta_\omega$ 是极限序数。对任意 $\xi\in I$，由 $\{\beta_n\}$ 在 $\beta_\omega$ 中共尾及 $\varphi_\xi$ 的连续性，
$$
\varphi_\xi(\beta_\omega)=\sup_{n<\omega}\varphi_\xi(\beta_n)
\le\sup_{n<\omega}T(\beta_n)
=\sup_{n<\omega}\beta_{n+1}=\beta_\omega.
$$
另一方面正规函数满足 $\varphi_\xi(\beta_\omega)\ge\beta_\omega$，故 $\varphi_\xi(\beta_\omega)=\beta_\omega$ 对所有 $\xi\in I$ 成立，即 $\beta_\omega$ 是公共不动点。若 $\eta\ge\beta_0$ 是公共不动点，则 $T(\eta)=\eta$；因 $T$ 单调，由归纳得 $\beta_n\le\eta$ 对所有 $n$ 成立，故 $\delta=\beta_\omega\le\eta$。因此 $\delta$ 是大于等于 $\beta_0$ 的最小公共不动点；特别地，取 $\beta_0=\alpha+1$ 就得到严格大于 $\alpha$ 的公共不动点。公共不动点的类是闭的（对递增极限取上确界仍是公共不动点），故按大小枚举它的函数仍是正规函数。于是每一步的枚举都存在，而且 $\varphi_\alpha$ 本身仍是正规函数。

```mermaid
flowchart TD
    A["φ₀(β) = ω^β"] --> B["φ₁：枚举 φ₀ 的不动点，即 ε 数"]
    B --> C["φ₂：枚举 φ₀、φ₁ 的公共不动点"]
    C --> D["φₙ：继续枚举更低各层的公共不动点"]
    D --> E["φ_ω：枚举所有有限层的公共不动点"]
    E --> F["…… 沿指标 α 一直向上"]
    F --> G["Γ₀：最小的正 α 使 φ_α(0) = α"]
```

### 后继层：公共不动点就是上一层的不动点

第 2 条为什么写成“所有 $\xi\le\gamma$ 的公共不动点”？因为固定上一层 $\varphi_\gamma$ 的不动点，自动就是更低各层的不动点。

**命题 2.6.2**  
若 $\gamma$ 是序数，则 $\varphi_{\gamma+1}$ 枚举的“所有 $\xi\le\gamma$ 的公共不动点”，恰好就是 $\varphi_\gamma$ 的不动点。

**证明。** 设 $\delta$ 是 $\varphi_\gamma$ 的不动点，即 $\delta=\varphi_\gamma(\delta)$。那么 $\delta$ 是 $\varphi_\gamma$ 的一个取值。按 $\varphi_\gamma$ 的定义，它的每个取值都是所有更低层 $\varphi_\xi$（$\xi<\gamma$）的公共不动点；于是 $\delta$ 也被所有 $\xi\le\gamma$ 固定。反过来，若 $\delta$ 被所有 $\xi\le\gamma$ 固定，当然被 $\varphi_\gamma$ 固定。$\square$

所以“$\varphi_1$ 枚举 $\varphi_0$ 的不动点；$\varphi_2$ 枚举 $\varphi_1$ 的不动点”这句话是对的；但更完整的说法是“$\varphi_2$ 枚举 $\varphi_0$ 和 $\varphi_1$ 的公共不动点”。只提 $\varphi_0$ 就漏掉了“还要固定 $\varphi_1$ 这一层”的要求。

## 最前面的几层长什么样

- **第 0 层：** $\varphi_0(\beta)=\omega^\beta$。
- **第 1 层：** $\varphi_1$ 枚举 $\varphi_0$ 的不动点，而 $\varphi_0$ 的不动点就是 $\varepsilon$ 数。因此
  $$
  \textcolor{blue}{\varphi_1(0)=\varepsilon_0,\qquad \varphi_1(\beta)=\varepsilon_\beta.}
  $$
- **第 2 层：** $\varphi_2(0)$ 是 $\varphi_0$ 与 $\varphi_1$ 的最小公共不动点，也就是最小的 $\delta$ 满足
  $$
  \textcolor{blue}{\varepsilon_\delta=\delta.}
  $$
  这个 $\delta$ 常记作 $\zeta_0$；它比 $\varepsilon_0,\varepsilon_1,\varepsilon_2,\ldots$ 都大，因为对每个有限 $n$ 都有 $n<\delta$，而 $\varepsilon$ 枚举严格增，故 $\varepsilon_n<\varepsilon_\delta=\delta$。
- **第 $\omega$ 层：** $\varphi_\omega$ 枚举所有有限层 $\varphi_n$（$n<\omega$）的公共不动点；$\varphi_\omega(0)$ 是第一个这样的公共不动点。

小朋友可以把每一层想成一次“升级”：上一层的不动点被下一层当作新起点，再取一次不动点；而极限层把所有更低层的公共不动点一网打尽。

## 对角函数与 Γ₀

现在把层数本身也放进去，定义

$$
D(\alpha):=\textcolor{blue}{\varphi_\alpha(0)}.
$$

这个函数 $D:\mathrm{Ord}\to\mathrm{Ord}$ 也是正规函数。

- **后继指标严格增：** 对 $\alpha$，有 $\varphi_{\alpha+1}(0)>\varphi_\alpha(0)$。因为 $\varphi_{\alpha+1}(0)$ 是最小公共不动点；任何固定 $\varphi_\alpha$ 的 $\delta$ 都满足 $\delta=\varphi_\alpha(\delta)\ge\varphi_\alpha(0)$，而 $\varphi_\alpha(0)$ 本身不是 $\varphi_\alpha$ 的不动点（$\varphi_\alpha(0)>0$ 且 $\varphi_\alpha$ 严格增），所以 $\varphi_{\alpha+1}(0)\ne\varphi_\alpha(0)$，只能更大。
- **连续性：** 对极限 $\lambda$，令
  $$
  \delta:=\sup_{\alpha<\lambda}\varphi_\alpha(0).
  $$
  由上面的后继情形逐步归纳，$\alpha\mapsto\varphi_\alpha(0)$ 在每个 $\alpha<\lambda$ 的后继链上严格增，所以 $\delta$ 是极限序数。任取 $\xi<\lambda$，取 $\alpha$ 使 $\xi<\alpha<\lambda$；则 $\varphi_\alpha(0)$ 是 $\varphi_\xi$ 的不动点，于是 $\varphi_\xi\bigl(\varphi_\alpha(0)\bigr)=\varphi_\alpha(0)$。令 $\alpha$ 沿着 $\lambda$ 向上取，由 $\varphi_\xi$ 的连续性得 $\varphi_\xi(\delta)=\delta$。因此 $\delta$ 被所有 $\varphi_\xi$（$\xi<\lambda$）固定，是公共不动点；反过来，任何被所有 $\xi<\lambda$ 固定的序数 $\eta$ 都满足 $\eta=\varphi_\alpha(\eta)\ge\varphi_\alpha(0)$ 对每个 $\alpha<\lambda$ 成立，故 $\eta\ge\delta$。所以 $\delta$ 是最小公共不动点，即 $\varphi_\lambda(0)=D(\lambda)=\sup_{\alpha<\lambda}D(\alpha)$。
- **严格增（一般情形）：** 若 $\beta=\alpha+1$，已证 $D(\beta)>D(\alpha)$。对 $\alpha<\beta$ 作超限归纳：若 $\beta=\gamma+1$ 而 $\alpha<\gamma$，由归纳假设 $D(\gamma)>D(\alpha)$，再由后继情形 $D(\beta)>D(\gamma)$ 得 $D(\beta)>D(\alpha)$；若 $\beta$ 是极限序数且 $\alpha<\beta$，则 $\alpha+1<\beta$，由连续性 $D(\beta)=\sup_{\xi<\beta}D(\xi)\ge D(\alpha+1)>D(\alpha)$。

现在可以正式定义本单元的主角：

$$
\textcolor{blue}{\Gamma_0}:=\min\{\textcolor{red}{\alpha>0}:\varphi_\alpha(0)=\alpha\}.
$$

换句话说，$\Gamma_0$ 是正规函数 $D(\alpha)=\varphi_\alpha(0)$ 的**最小正不动点**；“$\alpha>0$”和“最小”这两个条件要一起记住。只写 $\varphi_{\Gamma_0}(0)=\Gamma_0$ 不够，因为满足这个等式的序数不止一个，必须说明它是其中最小的正序数。

它还有一个极好用的“上确界写法”：

$$
\gamma_0=1,\qquad \gamma_{n+1}=\varphi_{\gamma_n}(0),\qquad
\textcolor{green}{\Gamma_0=\sup_{n<\omega}\gamma_n.}
$$

为什么？由 $D$ 的正规性，和 2.5 节造 $\varepsilon_0$ 的论证完全一样：

1. 令 $\delta=\sup_n\gamma_n$。因为 $D$ 连续，$D(\delta)=\sup_n D(\gamma_n)=\sup_n\gamma_{n+1}=\delta$，所以 $\delta$ 是正不动点。
2. 若 $\alpha>0$ 且 $D(\alpha)=\alpha$，则 $\alpha\ge1=\gamma_0$；归纳地，$\gamma_n\le\alpha\Rightarrow\gamma_{n+1}=D(\gamma_n)\le D(\alpha)=\alpha$。所以 $\delta=\sup_n\gamma_n\le\alpha$。故 $\delta$ 是最小正不动点，等于 $\Gamma_0$。

**$\Gamma_0$ 是可数序数。** 和 $\varepsilon_0$ 一样：$\gamma_0=1$ 可数；若 $\gamma_n$ 可数，则 $\gamma_{n+1}=\varphi_{\gamma_n}(0)$ 也可数（Veblen 函数在可数指标和可数参数处取值仍可数：后继层由可数次迭代取 $\sup$ 得到，极限层是可数个可数序数的上确界；每步可数并/上确界用 $\mathrm{AC}_\omega$，见 1.2 定理 1.2.5）。于是 $\Gamma_0=\sup_n\gamma_n$ 是可数个可数序数的上确界，仍然可数。

## 证明论里的 Γ₀：一句地图

$\Gamma_0$ 通常叫**费弗曼–舒特（Feferman–Schütte）序数**。在证明论中，它是形式系统 $\mathrm{ATR}_0$（arithmetical transfinite recursion，算术超限递归）的证明论序数，也常被用作**直谓数学**（predicative mathematics）的边界刻度。

粗略地说，直谓主义希望“只按已经造好的东西定义新东西”，不允许绕回整体给自己下定义；Feferman–Schütte 分析把这种一步一步能走到的界线定位在 $\Gamma_0$。这里只把它当地图上的名字：$\Gamma_0$ 本身是 ZFC 里定义得出的可数序数，“边界”是元数学/证明论的解释，不是 ZFC 里又多了一个不可数的大集合。

## 动手试试

1. 把下列序数从小到大排列，并写出它们的定义：$\varphi_0(2)$，$\varphi_1(0)$，$\varphi_1(1)$，$\varphi_2(0)$。再算 $\varphi_1(\varphi_2(0))$。
2. 解释为什么“$\varphi_2$ 枚举 $\varphi_1$ 的不动点”和“$\varphi_2$ 枚举 $\varphi_0$ 与 $\varphi_1$ 的公共不动点”是同一件事；把 $\varphi_2$ 说成“只枚举 $\varphi_0$ 的不动点”错在哪里？
3. 写出 $\gamma_0,\gamma_1,\gamma_2$，并说明为什么 $\Gamma_0=\sup_n\gamma_n$、$\Gamma_0$ 可数、且 $\Gamma_0$ 不等于任何 $\gamma_n$。
4. 判断：只写“$\Gamma_0$ 是满足 $\varphi_{\Gamma_0}(0)=\Gamma_0$ 的序数”是否已经把 $\Gamma_0$ 说清楚？为什么？

> [!SUCCESS]- 答案与提示
> 1. $\varphi_0(2)=\omega^2$；$\varphi_1(0)=\varepsilon_0$；$\varphi_1(1)=\varepsilon_1$；$\varphi_2(0)$ 是最小 $\delta$ 满足 $\varepsilon_\delta=\delta$。由 $\omega^2<\varepsilon_0<\varepsilon_1<\varphi_2(0)$ 得排列 $\varphi_0(2)<\varphi_1(0)<\varphi_1(1)<\varphi_2(0)$。因为 $\varphi_2(0)$ 是 $\varphi_1$ 的不动点，$\varphi_1(\varphi_2(0))=\varphi_2(0)$。
> 2. 若 $\delta$ 是 $\varphi_1$ 的不动点，则 $\delta=\varphi_1(\delta)$ 是 $\varphi_1$ 的一个取值；而 $\varphi_1$ 的每个取值都是 $\varphi_0$ 的不动点（$\varepsilon$ 数），所以 $\delta$ 也被 $\varphi_0$ 固定。反过来，$\varphi_0$ 与 $\varphi_1$ 的公共不动点当然被 $\varphi_1$ 固定。故两个说法等价。只说“$\varphi_0$ 的不动点”得到的是全部 $\varepsilon$ 数，那由 $\varphi_1$ 枚举，不是 $\varphi_2$；$\varphi_2$ 还要再固定 $\varphi_1$。
> 3. $\gamma_0=1$，$\gamma_1=\varphi_1(0)=\varepsilon_0$，$\gamma_2=\varphi_{\varepsilon_0}(0)$。$D(\alpha)=\varphi_\alpha(0)$ 正规，令 $\delta=\sup_n\gamma_n$，则 $D(\delta)=\sup_nD(\gamma_n)=\sup_n\gamma_{n+1}=\delta$；任何正不动点 $\alpha$ 都满足 $\gamma_n\le\alpha$（归纳），故 $\delta\le\alpha$，所以 $\delta=\Gamma_0$。每个 $\gamma_n$ 可数且可数上确界可数，故 $\Gamma_0$ 可数。序列严格增，因 $D$ 严格增：$1<\varepsilon_0<\varphi_{\varepsilon_0}(0)<\cdots$，所以 $\Gamma_0=\sup_n\gamma_n$ 大于每一项 $\gamma_n$，不等于任何 $\gamma_n$。
> 4. 没有说清楚。满足 $\varphi_\alpha(0)=\alpha$ 的序数有很多；$\Gamma_0$ 是其中最小的正序数，必须把“最小正”这个条件补上。只给方程会把更大的正不动点也算进来。
