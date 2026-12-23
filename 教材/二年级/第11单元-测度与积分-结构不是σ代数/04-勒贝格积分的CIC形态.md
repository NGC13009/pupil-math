# 11.4 勒贝格积分在 CIC 里的形态：不是“对集合族取上确界”，而是“对简单函数序列的极限结构”

一年级讲勒贝格积分，标准开场是

$$
\int_X f\,d\mu = \sup\left\{\int_X s\,d\mu \;\middle|\; s\ \text{简单},\ 0\le s\le f\right\}.
$$

这个定义在经典测度论里很漂亮。到了 CIC 里，我们得先问：右边那个集合族是什么？上确界凭什么存在？谁去把达到上确界的简单函数挑出来？

在经典集合论里，$\{s \mid s\ \text{简单}, 0\le s\le f\}$ 是一个集合，实数完备性保证上确界存在，很多定理里还顺手用了选择。CIC 里情况全变了。先把目标写成一句：

$$
\textcolor{blue}{\text{积分证书}} = \langle\ \text{简单函数列},\
\textcolor{red}{\text{单调与收敛证据}},\
\textcolor{green}{\text{极限值}}\ \rangle.
$$

CIC 里的麻烦有这些：

- 可测函数是函数 $f:X\to\text{NNReal}$，可测性用原像来写；“全部简单函数”不是幂集里的一个集合，而是类型 $X\to\text{NNReal}$ 里满足若干谓词的那些项。要从这个类型里取上确界，先得证明极限存在，这不能靠一句“实数完备”带过。
- 构造性实数 `Real` 是逼近结构，不是天生带有“每个有界非空集合都有最小上界”的完备有序域。要取上确界，必须给出上界和任意精度的逼近构造。
- 要从简单函数族里选一个逼近列 $s_n$，经典证明常依赖选择或可数选择；CIC 里没有这条免费公理。没有显式的函数 $n\mapsto s_n$，就不能声称得到了序列。

所以本单元换一种写法：**积分是一个带证书的极限结构。**

先写可测函数。本节把 `NNReal` 上的 Borel 谓词族当作一个显式接口参数（具体 Borel 生成展开属于后续测度论内容），并把逐点收敛定义成 `tendsto_NN` 的逐点使用，不留自由变量：

```coq
Parameter Borel : (NNReal -> Prop) -> Prop.

Definition PointwiseTends (u : nat -> NNReal) (l : NNReal) : Prop :=
  tendsto_NN u l.

Definition IsMeasurableFunction {X : MeasurableSpace}
  (f : X.(carrier) -> NNReal) : Prop :=
  forall B : NNReal -> Prop,
    Borel B -> X.(measurable) (fun x => B (f x)).
```

这里 `Borel : (NNReal -> Prop) -> Prop` 是显式声明的参数，不是未声明的黑箱；关键读法是“$B$ 的原像 $f^{-1}(B)$ 可测”。注意这比“对每个 $x$ 能算出 $f(x)$”弱：`f` 是函数，但可测性不要求值域里的每个命题可判定。

接着把“积分证书”写成一个记录。设 $X$ 是可测空间，$\mu$ 是有限测度数据，$f:X\to\text{NNReal}$：

```coq
Record Integral (X : MeasurableSpace) (mu : MeasureData X)
  (f : X.(carrier) -> NNReal) : Type := {
  approx : nat -> SimpleForm X;
  f_meas : IsMeasurableFunction f;
  below : forall (n : nat) (x : X.(carrier)),
    le_NN (eval_form (approx n) x) (f x);
  mono : forall (n : nat) (x : X.(carrier)),
    le_NN (eval_form (approx n) x) (eval_form (approx (S n)) x);
  tends_pt : forall x : X.(carrier),
    PointwiseTends (fun n : nat => eval_form (approx n) x) (f x);
  value : NNReal;
  tends_int :
    tendsto_NN (fun n : nat => integral_form mu (approx n)) value
}.
```

这里 `le_NN`、`tendsto_NN`、`sum_fin`、`add_NN`、`mul_NN` 都是 11.2 中已定义或显式假设的对象；`PointwiseTends` 刚在上面定义成逐点 `tendsto_NN`；`f_meas : IsMeasurableFunction f` 确保积分证书只对可测函数发出，不再把可测性漏在记录外。`eval_form (approx n) x` 是上一节 `SimpleForm` 的列表求值，`integral_form mu (approx n)` 是上一节 `SimpleForm` 的列表积分。`Borel` 与 11.2 的实数接口公理一样是明确声明的接口参数，不是暗中使用的公理。

这个记录说了什么？一个 `Integral X mu f` 的居民就是一份积分证书：`f_meas` 证明 $f$ 可测，一个简单函数列 `approx n`，每一阶都在 $f$ 下面（`below`），单调不降（`mono`），逐点收敛到 $f$（`tends_pt`），并且积分值序列收敛到记录里写着的 `value`（`tends_int`）。积分值不是从天上掉下来的上确界，而是与收敛证书一起打包的数据。在这个设计下，说“$f$ 可积”就是类型 `Integral X mu f` 有居民；若要断言积分值唯一，还得额外证明两条不同逼近列给出相等的 `value`，这同样不是记录声明自动附送的。

```mermaid
flowchart LR
    F["f : carrier -> NNReal，原像可测"] --> A["approx : nat -> SimpleForm"]
    A --> M["below / mono / tends_pt"]
    A --> I["integral (approx n) : NNReal"]
    I --> L["tends_int：收敛到 value 的证明"]
    L --> V["积分值 value：带极限证书"]
    style F fill:#dbeafe,stroke:#2563eb
    style M fill:#fee2e2,stroke:#dc2626
    style V fill:#dcfce7,stroke:#16a34a
```

这也解释了为什么经典定理不能原封不动搬进来。**单调收敛定理**在一年级说：若 $0\le f_0\le f_1\le\cdots$ 且逐点 $f_n\to f$，则 $\int f_n\to\int f$。在构造性框架里，这条定理需要额外数据：比如单调列、可积性、逐点收敛的模或明确的极限上界；在我们的记录里，`tends_int` 就是那份额外的收敛证据。**控制收敛定理**还要一个可积的控制函数和受控收敛的证明；**Fubini–Tonelli** 要 $\sigma$-有限性、乘积可测结构和可积性；**Carathéodory 扩张**的经典证明常依赖可数选择等经典原则（例如同时选取可数多个覆盖；标准外测度—Carathéodory 判别法本身通常不用超限递归），在构造性里需要别的构造或额外假设。把它们当“已经会了”直接写，和用排中律不声明一样，都是躲账。

> [!IMPORTANT] 这儿不是上确界
> 我们不从“所有简单函数”的集合族取 $\sup$；我们交出一个具体函数列 `approx`，再交出一个非负实数 `value` 和它收敛到 `value` 的证明。选哪条列是设计的一部分，值的唯一性是待证定理。

## 小试牛刀

1. 为什么记录 `Integral` 里要同时有 `value` 和 `tends_int`？如果只写 `value : NNReal`，少了什么？
2. 判断：只要每个 $x$ 都有 $f_n(x)\to f(x)$，就能自动得到 $\int f_n\to\int f$。用构造性积分的入口指出这句话缺了哪些条件。

> [!SUCCESS]- 答案与提示
> 1. 只写 `value : NNReal` 只是记录里放了一个非负实数，没有把它和逼近列 `approx` 联系起来；`tends_int` 是“`integral_form mu (approx n)` 收敛到 `value`”的证明，缺了它就不知道这个 `value` 为什么是积分值，任意数（比如 $0$）都能填进 `value` 而记录仍然构造得出来。`value` 提供积分值的数据，`tends_int` 提供它确为逼近列积分极限的收敛证书，二者缺一不可。
> 2. 不能自动得到。逐点收敛只说明每个 $x$ 上 $f_n(x)\to f(x)$，构造性积分入口还需要：每项 $f_n$（及极限 $f$）可积/有 `Integral` 证书（即由简单函数列 `approx` 满足 `below`、`mono`、`tends_pt` 等逼近），单调性（如 $0\le f_n\le f_{n+1}$），逐点收敛的模或明确的极限上界，以及积分值序列收敛到某 `value` 的证据 `tends_int`；这些在构造性设定里不能由逐点收敛免费推出，必须作为额外条件/数据给出。

下一节，轮到你了：写一个 `MeasureSpace` 记录类型。
