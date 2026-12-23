# 7.1 Type₀ : Type₁，Type₁ : Type₂，……

小朋友，接着玩上节的接龙。你说 $O : nat$，$nat : Set$，$Set : Type_0$，已经觉得自己很厉害了。老师偏要再问一句：

$$
\textcolor{blue}{Type_0}\ \text{的类型是什么？}
$$

别慌，答案不是“更大的集合”，也不是“所有类型的总集合”。答案是下一层：

$$
\textcolor{blue}{Type_0} : \textcolor{green}{Type_1}.
$$

再问下去，就是 $\textcolor{blue}{Type_1} : \textcolor{green}{Type_2}$，$\textcolor{blue}{Type_2} : \textcolor{green}{Type_3}$，一路向上，永远还有下一层。

## 梯子的正式写法

本教材把宇宙层级的记账规则写成三条：

1. 最低的两个排序：$\textcolor{blue}{Prop} : Type_0$，$\textcolor{blue}{Set} : Type_0$；
2. 对每个自然数下标 $i$，$\textcolor{red}{Type_i : Type_{i+1}}$；
3. 不允许任何 $\textcolor{red}{Type_i : Type_i}$，也不存在一个“所有类型的类型” $\textcolor{red}{Type : Type}$。

这里 $i$ 是写在教材里给我们数层用的下标，不是类型系统里的自然数项；$Type_0, Type_1, \dots$ 是语言里的宇宙常量。在这一层，$\textcolor{blue}{Type_i}$ 是一个宇宙（一个类型），它的居民是较低层的类型（作为项）；$Set$ 和 $Prop$ 住在 $Type_0$，$Type_0$ 住在 $Type_1$，$Type_1$ 住在 $Type_2$。注意普通数据项（如 $0:nat$）不是 $Type_0$ 的居民：它们的类型是 `nat`，不是宇宙。像 $nat$ 这样的数据类型，直接类型是 $Set$；问它“住哪”时，先答 $nat : Set$，再往上才轮到 $Set : Type_0$。$\textcolor{red}{\text{别把中间那层 }Set\text{ 跳过去}}$。

把宇宙想成一栋没封顶的楼：每层都有住户，每层自己也住在上一层。$\textcolor{blue}{Type_0}$ 的住户里有 $Prop$、$Set$ 这些最低层排序；$\textcolor{blue}{Type_1}$ 的住户里有 $Type_0$，还有更多在这一层构造出来的类型；再往上同理。像 $nat$ 这样的数据类型的直接类型是 $Set$，判断直接住处时先停在这一层，不跳过 $Set$ 去写 $Type_0$。宇宙不是把所有类型倒进一个大筐，而是给“能谈哪些类型”划出逐层扩大的范围。每一问都有下一站，却永远不会在某一站遇到“这一站自己也是自己的住户”。

```mermaid
flowchart TD
    N["nat : Set"] -->|"它的直接类型"| S["Set"]
    S -->|"Set : Type_0"| T0["Type_0"]
    T0 -->|"Type_0 : Type_1"| T1["Type_1"]
    T1 -->|"Type_1 : Type_2"| T2["Type_2"]
    T2 -->|"Type_2 : Type_3"| T3["Type_3"]
    style T0 fill:#dbeafe,stroke:#2563eb
    style T3 fill:#dcfce7,stroke:#16a34a
```

## 为什么非得往上爬

您可能会问：多写几个下标，不是给孩子添负担吗？直接来一个 $\textcolor{blue}{Type : Type}$，所有类型都住进去，多省事。

省事的代价很大。类型系统的职责之一，是检查“这个项属于这个类型”时不绕回自己。如果 $\textcolor{blue}{Type : Type}$ 被允许，那么 $Type$ 既是所有类型的类型，又是自己的居民；再配合 CIC 里任意类型都可以拿来量化、可以拿来构造归纳类型的能力，就能编码出 Girard 悖论。Hurkens 在 1995 年给出了更短的编码。完整构造超出了本单元的范围，这里只需要知道结论：$\textcolor{red}{允许 Type : Type 的系统会推出矛盾，不再可靠}$。所以下一节我们会专门讲，为什么这不是“换个大一点的筐”能解决的问题。

类型检查器在检查 $t : T$ 时，会同时跟踪这些宇宙层级：$T$ 住在哪个宇宙，$t$ 的类型会不会要求把某个 $\textcolor{blue}{Type_i}$ 硬塞进它自己那一层。工程上，证明助手通常不必让人把每个小类型的下标都手写出来，而是用层变量和约束在后台推断；只有碰到 `Type_i` 这种宇宙级的对象，下标才变得显眼。真实 Coq 里的宇宙代数要更细：有 `Type@{u}` 这样的层变量、大小约束、累积性，还有宇宙多态；本教材只保留了“$Type_i : Type_{i+1}$”这条主干。主干对了，往上数层的直觉就不会跑偏。

## 累积性：小房子也能当大房子用

真实系统里常有一条方便规则：低层类型可以向上兼容。如果 $A : Type_i$ 且 $i \le j$，那么 $A$ 也可以当作 $Type_j$ 里的类型来用；最低层的 $Set$、$Prop$ 也按同样的精神向上提升到 $Type_0$ 及更高层。这叫**累积性**（cumulativity）。您可以把它想成：住得下一楼的人，当然也装得进二楼的大厅，只是他的户口本原来写的是“一楼”。本教材在判断“直接住在哪一层”时，总是看声明或形成规则给出的那个最低的直接类型；累积性只负责向上兼容，$\textcolor{red}{\text{不会把 }Type_i\text{ 变成它自己的居民}}$。

## 小试牛刀

1. 写出 $\textcolor{blue}{Type_3}$ 的类型，以及 $\textcolor{blue}{Type_3}$ 的类型的类型（也就是再往上两层）。
2. 判断对错并说明理由：$Type_0 : Type_0$；$Type_2 : Type_3$；`nat : Set`。
3. 有同学说：“既然 $Type_0$ 住 $Type_1$，那 $Type_0$ 就包含 $Type_1$。”这句话把方向弄反了。请用“$t : T$ 读作 $t$ 的类型是 $T$”重说一遍，并指出 $Type_0$ 的居民和 $Type_1$ 的居民有什么不同。

> [!SUCCESS]- 答案与提示
> 1. $Type_3 : Type_4$；再往上一层，$Type_4 : Type_5$，所以 $Type_3$ 的类型的类型是 $Type_5$。
> 2. $Type_0 : Type_0$ 错：规则是 $Type_i : Type_{i+1}$，同下标不允许，$Type_0$ 住在 $Type_1$。$Type_2 : Type_3$ 对：下标 $2$ 加一得 $3$。`nat : Set` 对：`nat` 是数据类型，直接类型是 `Set`，再往上才是 $Set : Type_0$。
> 3. $Type_0 : Type_1$ 读作“$Type_0$ 的类型是 $Type_1$”，即 $Type_0$ 是 $Type_1$ 的居民，不是 $Type_1$ 住在 $Type_0$ 里，也不是 $Type_0$ 包含 $Type_1$。$Type_0$ 的居民是 $Prop$、$Set$ 这些最低层排序，$Type_1$ 的居民里有 $Type_0$ 以及在 $Type_1$ 这一层构造出来的类型；$Type_0$ 自己不住在 $Type_0$ 里，而住在 $Type_1$ 里。

下一节，我们把 $\textcolor{blue}{Type : Type}$ 这个禁区和 Girard 悖论、还有一年级的正则公理放在一起，看个明白。
