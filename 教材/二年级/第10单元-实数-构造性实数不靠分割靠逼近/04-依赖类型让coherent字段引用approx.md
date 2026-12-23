# 10.4 依赖类型让 coherent 字段直接引用 approx，不需要额外公理

上一节的 `Real` 只有两个字段，看起来平平无奇。可它藏着一个很重要的类型论机关：第二个字段的类型里，出现了第一个字段的名字。再看一遍：

```coq
Record Real : Type := {
  approx : nat -> Q;
  coherent : forall n m : nat,
    absQ (approx n - approx m) <= eps n + eps m
}.
```

小朋友读到这里可能会问：“`coherent` 里的 `approx` 是谁？是全局的某个函数吗？”不是。它是**同一个记录结构里前面那个字段**。当你写下一个具体的 $x:\text{Real}$ 时，投影出来的是

```coq
x.(approx) : nat -> Q
x.(coherent) : forall n m : nat,
  absQ (x.(approx) n - x.(approx) m) <= eps n + eps m
```

用公式写出来更清楚：

$$
\textcolor{blue}{x:\mathrm{Real}}\ \longmapsto\
\textcolor{red}{\mathrm{coherent}_x}:\forall n,m:\mathbb{N},\
|\mathrm{approx}_x(n)-\mathrm{approx}_x(m)|\le \varepsilon(n)+\varepsilon(m),
$$

其中 $\textcolor{green}{\mathrm{approx}_x}$ 就是 $x$ 自己在前面那个字段里的函数项。

看到了吗？`x.(coherent)` 的类型里被填进了 `x.(approx)`。它不是一条和 `approx` 无关的、空中飘着的定理；它证明的正好是“这个 `approx` 是一致的”。这种“后面的字段类型依赖前面字段的值”的写法，就是依赖类型在结构定义里的用法。

拿见过的东西作比较。第 4 单元的 `vec A n` 里，长度 $n$ 是一个值，却出现在类型里：`vec A 3` 和 `vec A 4` 是不同的类型。第 9 单元的群：

```coq
Record Group := {
  carrier : Type;
  op : carrier -> carrier -> carrier;
  ...
}.
```

`op` 的返回类型是 `carrier`，而 `carrier` 也是这个记录的前一个字段。群运算不用另外写一条“封闭性公理”说“运算结果还在同一个集合里”，因为类型签名 `carrier -> carrier -> carrier` 已经把它写死了。`Real` 是同一个把戏：`coherent` 不能去谈别的函数，它只谈当前记录里的那个 `approx`。

如果不要依赖类型，会退化成什么样？你可能会写：

```coq
(* 反面教材：非依赖版本的写法 *)
Record Real_bad : Type := {
  approx_b : nat -> Q;
  coherent_b : Prop
}.
```

问题立刻来了：`coherent_b` 只是一张“某个命题成立”的纸，它的类型根本不知道 `approx_b` 是谁。你只好另外定义一个全局关系

```coq
Definition Coherent (f : nat -> Q) : Prop := ...
```

然后期待有人记得把 `Coherent approx_b` 填进 `coherent_b`。可类型检查器不知道这两者有关系，你得自己加一条假设、加一个引理、或者在构造记录后额外证明。这就像班级名册上写了名字，又在旁边放一张“该同学出勤良好”的纸条，却没有任何绳子把纸条拴到那个名字上。依赖记录把绳子直接系在类型里。

更准确地说，`Σ` 类型（子类型）和 record 版本是一回事：

```coq
Definition Real_alt : Type :=
  { f : nat -> Q | forall n m : nat,
      absQ (f n - f m) <= eps n + eps m }.
```

它的居民是“一个函数 `f` 加上一份关于 `f` 的证明”。打包成 record 只是给两个字段起了名字，用起来更清楚。CIC 里 record 本身可以看成只有一个构造子的归纳类型：构造 `Real` 的项时，必须同时交出 `approx` 和针对它的 `coherent`；想把它们拆开，就用投影 `x.(approx)` 和 `x.(coherent)`。构造与消去互相配套，不需要额外公理。

换一个角度看这件事：`Real` 的构造子 `Build_Real` 的类型大致是

```coq
Build_Real : forall f : nat -> Q,
  (forall n m : nat, absQ (f n - f m) <= eps n + eps m) -> Real.
```

第一个参数是函数 `f`，第二个参数是一份用 `f` 写出来的证明。这个签名里没有“另外假设 `f` 一致”的位置，因为证明的类型已经明明白白把 `f` 代进去了。拿到一个 `x : Real`，你不需要问“它的证明是不是在说别的函数”；`x.(coherent)` 的类型里自始至终只有 `x.(approx)`。如果把 `Real` 展开成 `Σ` 类型，`Real` 的项就是一对 `⟨f, p⟩`，其中 `p` 的类型依赖 `f`；`Σ` 的第二个投影就是证明字段。这些说法是同一件事的三种外衣，不是三条不同公理。

宇宙层面也顺带说一句。`Q` 住在数据层（可以粗略看成 `Set` 或低层 `Type`），`nat -> Q` 也住在数据层；`coherent` 的类型以 `Prop` 为值，所以这个字段是命题层的证明。`Real` 因为有 `approx` 这样的数据字段，整体属于数据层，可以理解为 `Set`；`Set` 是 `Type` 的低层写法，别把 `Set` 当成另一种集合论。代码里写 `Record Real : Type` 是省略了宇宙标注的宽松写法；如果 `Q : Set`，把 sort 写成 `Set` 也可以。如果你以后把 `Q` 放到更高的宇宙，`Real` 就跟着抬高；这套构造不依赖“所有有理数组成一个集合”的幂集。

```mermaid
flowchart TD
    R["Real : Type"] --> A["approx : nat -> Q"]
    R --> C["coherent : ..."]
    A -->|"同一条记录里的前面字段，被代入后面字段的类型"| C
    C --> P["check: absQ (approx n - approx m) <= eps n + eps m"]
    B["Real_bad"] --> AB["approx_b : nat -> Q"]
    B --> CB["coherent_b : Prop，不知道 approx_b 是谁"]
    style A fill:#dbeafe,stroke:#2563eb
    style C fill:#fee2e2,stroke:#dc2626
    style P fill:#dcfce7,stroke:#16a34a
```

> [!NOTE] 为什么这很重要
> 以后写 `add_coherent : forall x y : Real, ...` 时，你不用先声明“设 $x$ 的 approx 为 $f$，$y$ 的 approx 为 $g$，并且假定 $f,g$ 各自 coherent”。`x : Real` 本身已经带着它的函数和证书；一投影，需要的全在手里。

## 小试牛刀

1. 写出 `x.(coherent) 0 1` 的类型（把其中的 `approx` 换成 `x.(approx)` 展开）。
2. 用 `Σ` 类型（`{ f : nat -> Q | ... }`）写出 `Real` 的一个等价版本，字段名可以省掉。
3. 判断：如果删掉 `coherent` 字段的类型里对 `approx` 的引用，改成 `coherent : forall n m, True`，原来的 `Real` 变成什么？为什么那就不是我们想要的实数了？

> [!SUCCESS]- 答案与提示
> 1. `x.(coherent) 0 1 : absQ (x.(approx) 0 - x.(approx) 1) <= eps 0 + eps 1`（即 $|approx_x(0)-approx_x(1)|\le 2^0+2^{-1}=3/2$）。
> 2. `Definition Real_alt : Type := { f : nat -> Q | forall n m : nat, absQ (f n - f m) <= eps n + eps m }.`（居民是 `⟨f, p⟩`，`f : nat -> Q`，`p` 是关于这个 `f` 的一致性证明；也可写成 `{ f : nat -> Q & ... }` 的 sigma 形式）。
> 3. 删掉引用后 `Real` 变成 `{ approx : nat -> Q; coherent : forall n m, True }`，本质上只是任意函数 `approx : nat -> Q` 加上一份无用的 `True` 证明；任何函数都自动成为居民，`approx n` 与 `approx m` 之间不再受任何约束（例如 `approx 0 = 0`、`approx 1 = 100` 也合法），不再保证“不同精度的结果彼此一致”，所以不是我们要的实数逼近结构。

下一节是练习：只写类型签名，不写证明。
