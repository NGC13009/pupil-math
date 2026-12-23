# 7.3 Set 与 Prop 作为低层宇宙：nat : Set，True : Prop

小朋友，宇宙梯子搭好了，最底下住着两位性格完全不同的居民：$\textcolor{blue}{Prop}$ 和 $\textcolor{blue}{Set}$。它们的房子都在 $\textcolor{blue}{Type_0}$ 这一层，可它们一个管命题，一个管数据，脾气差得远。

先记住本教材的简化记账，别拿真实编译器的输出抬杠：

$$
\textcolor{blue}{Prop} : Type_0,\qquad
\textcolor{blue}{Set} : Type_0.
$$

在这个简化模型里，$\textcolor{blue}{Set}$ 是数据类型的家：$\textcolor{green}{nat} : Set$，$\textcolor{green}{bool} : Set$；$\textcolor{blue}{Prop}$ 是命题的家：$\textcolor{green}{True} : Prop$，$\textcolor{green}{False} : Prop$。真实 Coq 和 Lean 的落实细节各有各的讲究，`Set`、`Prop` 与宇宙代数的关系也更细；本单元只用这套简单记账来练习“往上看一层”的眼力。

## 数据住 Set：nat、bool、vec

自然数类型 `nat` 有两个构造子 $O$ 和 $S$，它是拿来算的，所以 $nat : Set$。布尔类型 `bool` 也住在 `Set`，它有 `true` 和 `false` 两个数据构造子，可以拿去写条件分支。

向量类型更显眼。假设

```coq
vec : Set -> nat -> Set
```

也就是说，`vec` 吃进去一个数据类型 $A : Set$ 和一个自然数 $n : nat$，吐出来一个数据类型 `vec A n : Set`。第 4 单元给 `vec` 写的是更一般的 `(A : Type) : nat -> Type`；本单元按简化记账，只记它在数据类型这一层的版本，于是写作 `vec : Set -> nat -> Set`，真实系统里靠宇宙多态把同一个构造器用在多个层级。于是

$$
\textcolor{green}{vec\ nat\ 3} : Set.
$$

这里 `nat` 是类型参数，$3$ 是长度参数；`vec nat 3` 这个类型里的居民，是长度为 $3$ 的自然数向量。注意 $3 : nat$ 本身是一个项，它出现在类型 `vec nat 3` 里，这正是依赖类型好看的地方；但不管长度写几，`vec nat 3` 的直接类型仍然是 `Set`，$\textcolor{red}{\text{不是 }Type_0}$。

那 $\textcolor{blue}{Set \to Set}$ 住哪一层？按简化记账，`Set` 自己是 $\textcolor{blue}{Type_0}$ 的居民，所以“吃一个低层类型、吐一个低层类型”的函数类型也留在 $\textcolor{blue}{Type_0}$ 这一层：

$$
\textcolor{green}{Set \to Set} : Type_0.
$$

比如 `fun X : Set => X` 的类型就是 `Set -> Set`；它是对“类型”做变换的程序，但并没有跑到 $Type_1$ 去。判断这类类型住哪层，口诀是：$\textcolor{red}{先看定义域和值域各自的直接类型，再决定函数类型要不要升高}$，不能看见 `Set` 两个字就把它当成“集合的集合”。

## 命题住 Prop：True、False 与蕴含

`True` 和 `False` 都是归纳定义的命题：

```coq
Inductive True : Prop :=
| I : True.

Inductive False : Prop := .
```

`True` 有一个构造子 `I`，所以 `I : True`，它是一个有居民的命题。`False` 一个构造子都没有，所以它没有基本证明；在一致的 CIC 里，也别想凭空写出一个封闭的 `p : False`。$\textcolor{red}{两个都是 Prop，跟“真命题”“假命题”不是两个不同的类型层}$；真假说的是命题有没有居民，不是它住在 `Prop` 还是 `Set`。

若 $P : Prop$ 且 $Q : Prop$，那么蕴含

$$
\textcolor{green}{P \to Q} : Prop
$$

也住在 `Prop`。它的证明是一个函数：喂进去一个 $p : P$，吐出来一个 $q : Q$。这和 5.4 讲的“蕴含就是函数”是同一件事，只是现在顺便看清了它的宇宙户口：命题之间的函数类型仍归 `Prop` 管。像 `True -> True`、`False -> True`、`True -> False` 都是命题；前两个有居民，第三个没有。

## 同住 Type_0，分工不一样

`Prop` 和 `Set` 都是低层排序，但角色不同：

- **`Set` 管计算数据。** $nat$、$bool$、`vec nat 3` 的居民是数、布尔值、向量；模式匹配可以拆开它们，计算结果能继续参与类型检查。两个不同的数据项，比如 `O` 和 `S O`，不能随便混为一谈。
- **`Prop` 管命题与证明。** $P : Prop$ 的居民是证明；CIC 对 `Prop` 采取证明无关的视角（proof irrelevance）：同一个命题的不同证明不携带影响计算的信息。它说的是“证明之间不用于区分计算结果”，$\textcolor{red}{不是说所有命题都相等，也不是说 `Prop` 只有真和假两个居民}$。

所以，看到 `Prop : Type_0` 与 `Set : Type_0`，别误读成“真假住在同一层，所以命题就是布尔值”。`bool` 是 `Set` 里有两个数据构造子的类型；`Prop` 是命题的类型。`True` 是命题，`true` 是数据，它们连门牌号都不是同一个。

工程实现上，真实证明助手还会使用**宇宙多态**（universe polymorphism），让 `list`、`vec` 这类构造器在多个层级重复使用，不必每层复制一份代码。这是一句带过的实现技术；练习仍按本教材的固定层级记账。

```mermaid
flowchart TD
    T0["Type_0"] -->|"Type_0 : Type_1"| T1["Type_1"]
    P["Prop"] -->|"Prop : Type_0"| T0
    S["Set"] -->|"Set : Type_0"| T0
    N["nat、bool、vec nat 3"] -->|"直接类型是 Set"| S
    Q["True、False、P → Q"] -->|"直接类型是 Prop"| P
    style T0 fill:#dbeafe,stroke:#2563eb
    style P fill:#fef3c7,stroke:#d97706
    style S fill:#dcfce7,stroke:#16a34a
```

## 小试牛刀

1. 已知本单元简化记账下 `vec : Set -> nat -> Set`，写出 `vec bool 5` 与 `vec nat 3 -> vec nat 3` 的直接类型（后者的定义域和值域都在哪一层？）。
2. 判断对错并说明理由：`False : Prop` 表示“假命题住在 Prop 里”，所以 `False` 一定有一个证明。哪里错了？
3. 用一句话回答：在本教材的简化规则下，`Set` 自己的类型是 `Type_0`，那么 `Set : Set` 成立吗？为什么？

> [!SUCCESS]- 答案与提示
> 1. `vec bool 5 : Set`；`vec nat 3 -> vec nat 3 : Set`。后者的定义域 `vec nat 3` 和值域 `vec nat 3` 的直接类型都是 `Set`，按规则“若 $A : Set$ 且 $B : Set$，则 $A \to B : Set$”，整个函数类型仍直接住在 `Set`，不用升到 $Type_0$。
> 2. 错在把“住在 `Prop` 里”当成“有证明”。`False : Prop` 只是说 `False` 是一条命题；它的归纳定义没有构造子，所以没有任何基本证明，是一条假命题。`Prop` 是命题的排序，不是说它的每个居民都有居民。
> 3. 不成立。按简化记账，$Set : Type_0$，`Type_0` 才是 `Set` 的直接类型；没有任何规则给出 $Set : Set$，排序 `Set` 不把自己当自己的类型。

下一节做题，把 `nat`、`vec nat 3`、`Prop`、`Set`、`Type_0`、`Type_1` 和几个函数类型统统排排队，看谁住哪层。
