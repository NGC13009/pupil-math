# 11.6 对比时刻：一年级的测度论建立在 ZFC 的幂集上；二年级的测度论建立在类型上的谓词上，不需要幂集公理

把两本书并排放。一年级第 10、11 单元在 ZFC 里讲测度：先有一个集合 $X$，再由幂集公理得到 $\mathcal{P}(X)$，然后取子集族 $\mathcal{M}\subseteq\mathcal{P}(X)$，测度是 $\mu:\mathcal{M}\to[0,\infty]$。二年级在 CIC 里讲测度：有一个类型 `carrier : Type`，可测集是谓词 $A:\text{carrier}\to\text{Prop}$，可测性是命题 `measurable A`，可测空间和测度空间是记录。两边都用“可测”“测度”“积分”这些词，可它们住的地基不是同一套。

| 对比项 | 一年级：ZFC 集合论 | 二年级：CIC 类型论 |
| --- | --- | --- |
| 底层对象 | 集合 $X$，子集是集合 | 类型 `carrier : Type`，居民是项 |
| 全部子集的容器 | 幂集 $\mathcal{P}(X)$，由幂集公理保证存在 | 没有 $\mathcal{P}(X)$ 这个集合；谓词是函数 `carrier -> Prop` |
| 可测集的身份 | $\mathcal{M}$ 里的元素 $A$，$A\subseteq X$ | 谓词 $A:\text{carrier}\to\text{Prop}$，满足命题 `measurable A` |
| 可测集族 | $\mathcal{M}\subseteq\mathcal{P}(X)$，一个集合族 | 记录字段 `measurable` 加五条结构公理字段（含逻辑等价替换） |
| 逻辑基础 | 经典逻辑，排中律与选择可用 | 直觉主义逻辑，LEM 与选择不是默认公理 |
| 测度定义域 | $\mu:\mathcal{M}\to[0,\infty]$ | `measure : forall A, measurable A -> NNReal`，证明是参数 |
| 测度值 | 扩展非负实数，含 $\infty$ | 本单元选有限 `NNReal`（`Real` 加非负证明） |
| 积分入口 | 简单函数积分取上确界，经典极限定理 | 简单函数列的带证极限记录 `Integral`，收敛证据是数据 |
| 经典定理 | 单调收敛、控制收敛、Fubini 等按经典条件使用 | 需要额外条件或改述，不能原样默认 |

先看表格里“可测集的身份”这一行：**$\mathcal{M}\subseteq\mathcal{P}(X)$ 和 `measurable : (carrier -> Prop) -> Prop` 不是同一个东西换了名字。** 在 ZFC 里，幂集公理保证 $\mathcal{P}(X)$ 是一个集合，然后分离公理模式从它里面切出 $\mathcal{M}$；问“$A$ 可测吗”是问集合成员 $A\in\mathcal{M}$。在 CIC 里，我们没有“所有子集的集合”；`carrier -> Prop` 是一个函数类型，`A` 是函数，`measurable A` 是一个命题。`measurable` 本身是函数（数据），它的输出才是命题。于是“可测集族”不再是一个装子集的袋子，而是“哪些谓词满足 `measurable`”这个谓词上的谓词。记录把 `carrier`、`measurable` 和封闭性公理打包在一起：可测结构成了类型上的结构，证明成了记录字段。

那“不需要幂集公理”是不是说二年级更省事？不是，它换了债主。一年级问“$A\in\mathcal{M}$ 还是 $A\notin\mathcal{M}$”可以靠排中律二选一；二年级的 `A x` 是命题，一般不可判定。你没法看到 `A x` 就写 `if A x then 1 else 0`，所以简单函数的指示函数要额外的 `decA : forall x, {A x} + {~ A x}`，点质量测度要额外的 `dec`。还有外延性：两个谓词逐点逻辑等价，在 CIC 里并不因此定义相等；第11.1和第11.2把“逻辑等价的可测谓词可以互相替换”和“逻辑等价的可测谓词测度相等”分别写成 `closed_iff` 与 `measure_ext` 字段，而不是当作免费的外延性。一年级把这些当默认，二年级必须说清楚并显式交出来。

再看测度的定义域。一年级写 $\mu:\mathcal{M}\to[0,\infty]$，$\mu$ 只对 $\mathcal{M}$ 里的集合有定义，但“$\mu(A)$ 有定义”靠的是 $A$ 是 $\mathcal{M}$ 的元素。二年级写

$$
\textcolor{blue}{\text{measure}} : \forall A : \text{carrier}\to\text{Prop},\
\textcolor{red}{\text{measurable } A}\to \textcolor{green}{\text{NNReal}}.
$$

证明 `measurable A` 是函数的一个参数。少了它，`measure A` 根本通不过类型检查；类型检查器替你挡住了“对不可测集偷偷取测度”。写成子类型 `measurable_set X := { A | measurable A }` 也一样：每个居民 `⟨A, hA⟩` 自带证明。依赖函数类型不是装饰，它把数学上的“只对可测集才有定义”写成了机器检查的规则。

测度值的选择也带来一整串后果。一年级用 $[0,\infty]$，可以处理无限测度，取上确界也方便。二年级本单元选 `NNReal`：值是有限的非负实数，`Real` 是第 10 单元的逼近结构，`nonneg` 是证明字段。因此空集测度为 $0$、可数可加写成“部分和序列 `tendsto_NN` 到并集测度”，极限必须有收敛证据；不能把 $\sum_{n=0}^\infty\mu(A_n)$ 当成一个自动存在的对象。有限测度版本把计数测度在无限集上、$\mathbb{R}$ 上的 Lebesgue 测度排除在外；要处理它们，得另造带 $\infty$ 的扩展版本，并重写可数可加与积分的无穷规则。

还有经典定理的账要算。单调收敛定理在构造性设定里不是一句“逐点单调趋于 $f$ 就完事”，需要可积性、单调列，以及收敛到极限的额外数据；在我们的 `Integral` 记录里，`f_meas`、`value` 和 `tends_int` 就是这份证据。控制收敛定理还要一个可积的控制函数和受控收敛证明；Fubini–Tonelli 需要 $\sigma$-有限、乘积可测结构等条件；Carathéodory 扩张的经典证明常依赖可数选择等经典原则（例如同时选取可数多个覆盖；标准外测度—Carathéodory 判别法本身通常不用超限递归），构造性里要另起炉灶。一年级的 Vitali 不可测集用选择公理构造，在纯 CIC 里同样不能直接抄。把这些定理的原名原样搬过来，却不搬假设，是拿经典结论冒充构造性事实。

```mermaid
flowchart TD
    A["一年级 ZFC：集合 X 与幂集 P(X)"] --> B["可测集族 M 包含于 P(X)"]
    B --> C["mu : M -> 0 到无穷"]
    C --> D["上确界与经典极限定理"]
    E["二年级 CIC：carrier : Type"] --> F["谓词 A : carrier -> Prop"]
    F --> G["measurable A : Prop 与公理字段"]
    G --> H["measure A hA : NNReal"]
    H --> I["简单函数序列加极限证书"]
    style B fill:#fee2e2,stroke:#dc2626
    style G fill:#dbeafe,stroke:#2563eb
    style I fill:#dcfce7,stroke:#16a34a
```

所以，不是“把 σ 代数换了个名字”。一年级的可测集族是一个集合，二年级的可测结构是一个带 `carrier`、谓词和公理字段的记录；一年级的测度是集合族上的函数，二年级的测度是带证明参数的依赖函数；一年级的积分靠集合族的上确界和经典极限定理，二年级的积分靠简单函数列的极限记录和额外收敛证据。名字相同，住的地方不同。

## 小试牛刀

1. 用表格里的至少三项，向一个只学过一年级的同学解释：为什么二年级不能直接把 $\mathcal{M}\subseteq\mathcal{P}(X)$ 改写成 `measurable : (carrier -> Prop) -> Prop` 就宣布“还是同一个 σ 代数”。
2. 挑一个经典定理（例如单调收敛定理），写出它在 CIC 版本里至少需要补的两个条件。

> [!SUCCESS]- 答案与提示
> 1. 可以这样讲：（1）底层对象不同：一年级是集合 $X$，点是集合元素，子集是集合，$A\in\mathcal{M}$ 是集合成员关系；二年级是类型 `carrier`，点是项，没有“所有子集的集合” $\mathcal{P}(X)$（幂集公理不提供），可测集是谓词 `A : carrier -> Prop`，可测性是命题 `measurable A`，不是“$A$ 属于某个集合族”。（2）可测集族的身份不同：一年级的 $\mathcal{M}\subseteq\mathcal{P}(X)$ 是一个装子集的集合族；二年级的 `measurable : (carrier -> Prop) -> Prop` 是“谓词上的谓词”，可测空间的公理是记录字段，且构造性下可数交必须单独列出（De Morgan 只给双重否定版），逻辑等价的可测谓词替换还要单列 `closed_iff` 字段。（3）逻辑基础不同：一年级默认经典逻辑（排中律、选择），可以问 $A\in\mathcal{M}$ 二选一；二年级是构造性逻辑，`A x` 是命题不是布尔值，不能随手 `if`，指示函数和点质量测度要额外判定性 `decA`/`dec`，测度对逻辑等价谓词还要单列 `measure_ext` 外延性字段。（4）测度定义域和值不同：一年级 $\mu:\mathcal{M}\to[0,\infty]$ 是集合族上的函数且允许无穷；二年级 `measure : forall A, measurable A -> NNReal` 是带证明参数的依赖函数，只对可测谓词有定义且取有限非负实数，可数可加是带收敛证据的 `tendsto_NN`。
> 2. 以单调收敛定理为例：在 CIC 版本里除“逐点 $f_n\to f$”外，至少还要补：（1）单调性条件（如 $0\le f_0\le f_1\le\cdots$）以及各项和极限的可积性/积分证书（`Integral` 记录中的 `f_meas` 可测性证明，简单函数列 `approx` 满足 `below`、`mono`、`tends_pt`）；（2）收敛的额外数据，如逐点收敛的模或明确的极限上界；（3）积分值序列收敛到极限值的证据 `tends_int`（记录 `Integral` 的字段），不能把逐点收敛直接当成积分收敛。
