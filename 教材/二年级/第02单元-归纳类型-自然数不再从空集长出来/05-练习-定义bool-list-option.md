# 2.5 练习：用归纳类型定义 bool、list A、option A

现在轮到你当造物主。构造子的规矩已经学过了：列签名、交代参数类型、保证只有这些构造子能造出居民、别让构造子互相撞车。下面三个类型是编程里最常见的“小盒子”，先看参考设计，再自己动手。

## 参考设计

```coq
Inductive bool : Set :=
| true : bool
| false : bool.
```

`bool` 有两个零元构造子 `true` 和 `false`；它住在 `Set` 里，表示一个普通的数据类型：

$$
\textcolor{blue}{\texttt{true}:\texttt{bool}},\qquad
\textcolor{blue}{\texttt{false}:\texttt{bool}}.
$$

两个构造子互异，所以 `true` 和 `false` 不会混淆；除此之外没有别的 `bool` 居民。拿它做模式匹配时，两支分别处理 `true` 和 `false`，`if ... then ... else ...` 也就是这么来的。

```coq
Inductive list (A : Type) : Type :=
| nil : list A
| cons : A -> list A -> list A.
```

`list A` 是“装着 `A` 的有限表”。固定一个类型参数 `A : Type` 后，有两个构造子：

- `nil : list A`：空表；
- `cons : A -> list A -> list A`：给一个 `A` 和一张已有的 `list A`，在最前面加一个元素。

所以 `cons x nil` 是只有 `x` 的表，`cons x (cons y nil)` 是 `x` 在前、`y` 在后的表。写 `cons x cons y nil` 会解析错，括号不能省。把 `A` 取成 `nat`，`list nat` 就是自然数表；取成 `bool`，就是布尔表。固定参数 $A$ 后，两个构造子的签名是

$$
\textcolor{blue}{\texttt{nil}:\texttt{list }A},\qquad
\textcolor{red}{\texttt{cons}:A\to\texttt{list }A\to\texttt{list }A}.
$$

`nil` 与 `cons` 由构造子互异和单射规则管着，后面练习会让你亲口说清楚。

```coq
Inductive option (A : Type) : Type :=
| None : option A
| Some : A -> option A.
```

`option A` 是“可能有一个 `A`，也可能没有”。`None : option A` 表示没有；`Some : A -> option A` 表示有一个，把那个 `A` 包起来。它不是递归类型：`Some` 的参数是 `A`，不是 `option A`。要造 `option nat` 的居民，可以写 `None`，也可以写 `Some O`、`Some (S O)`；`Some` 后面必须跟一个 `nat`，不能空着。

这三个类型以后会一直出现：判断真假靠 `bool`，收集一串东西靠 `list`，表达“可能有、也可能没有结果”靠 `option`。它们都不是语言自带的魔法，而是用构造子两三条就写出来的归纳类型。你既能用现成的类型，也能自己规定一个类型允许怎么造居民，这就是当造物主的感觉。

$$
\textcolor{blue}{A:\texttt{Type}}\ \Longrightarrow\
\textcolor{green}{\texttt{list }A:\texttt{Type}},\quad
\textcolor{green}{\texttt{option }A:\texttt{Type}}.
$$

> [!NOTE] 宇宙别写错
> `list` 和 `option` 都写成参数 `A : Type`、结果 `Type`：`A` 可以是任意类型，若 `A : Type`，则 `list A : Type`、`option A : Type`。不要随手把结果写成 `Set` 而参数仍是 `A : Type`，那是在要求任意 `A` 造出的表都挤进更低的 `Set` 层，宇宙规则不答应。如果你只打算处理 `A : Set`，当然可以写 `list (A : Set) : Set`，但那是简化版，表示不了所有 `A : Type` 的情形。另外，这几个名字在 Coq 标准库里已经存在；上机练习时放进自己的模块或改名，别和标准库抢名字。

```mermaid
flowchart TD
    B["bool : Set"] --> T["true : bool"]
    B --> F["false : bool"]
    A["A : Type"] --> L["list A : Type"]
    L --> N["nil : list A"]
    L --> C["cons : A -> list A -> list A"]
    A --> O["option A : Type"]
    O --> NO["None : option A"]
    O --> SO["Some : A -> option A"]
```

## 五道练习

**练习 1（默写并标注宇宙）。** 合上正文，写出 `bool`、`list`、`option` 三个归纳定义。给每个构造子标出参数类型和结果类型；用一句话回答：为什么 `list` 要声明成 `(A : Type) : Type`，而不是把结果硬塞进 `Set`？

**练习 2（length 的类型与方程）。** 对任意 `A : Type` 和 `xs : list A`，`length A xs` 要算出表中元素个数。写出 `length` 的完整类型，并写出两条模式匹配方程：第一条处理 `nil`，第二条处理 `cons x xs`，并让第二条的右边出现 `length A xs`。

再用 `Fixpoint` 把 `length` 实现出来。检查你的递归调用是不是作用在 `cons` 的第二个参数这个更小的表上，而不是又拿整个 `cons x xs` 去递归。

**练习 3（构造子合法吗）。** 有人想在 `Inductive option (A : Type) : Type` 的声明里写下面四个构造子。逐个判断是否合法；不合法的，指出它违反了“构造子必须返回正在定义的类型”还是别的类型要求。

```text
(a) None : option A
(b) Some : A -> option A
(c) Some : option A -> Type
(d) None : option
```

**练习 4（nil 与 cons 为什么不混）。** 固定 `A : Type`、`x y : A`、`xs ys : list A`，目标结论写成公式是

$$
\textcolor{red}{\texttt{nil}\ne\texttt{cons }x\,xs},\qquad
\textcolor{red}{\texttt{cons }x\,xs=\texttt{cons }y\,ys\ \to\ x=y\land xs=ys}.
$$

用构造子互异和单射规则回答：

1. 为什么 `nil` 不可能等于 `cons x xs`？
2. 如果 `cons x xs = cons y ys`，能推出哪两件事？
3. 为什么这两个结论不需要额外假设“表是有限的”或者“元素可以比较相等”？

**练习 5（挑战：用 option 报告空表）。** 写一个函数

```text
head : forall A : Type, list A -> option A
```

它遇到空表返回 `None`，遇到 `cons x xs` 返回 `Some x`。写出 `head A nil` 和 `head A (cons x xs)` 两条方程，再用模式匹配实现。最后想一想：这里为什么返回 `option A` 比硬塞一个“默认元素”更诚实？

> [!SUCCESS]- 答案与提示
> 1. 默写如下（构造子签名已标在每行）：
>
>    ```coq
>    Inductive bool : Set :=
>    | true : bool
>    | false : bool.
>
>    Inductive list (A : Type) : Type :=
>    | nil : list A
>    | cons : A -> list A -> list A.
>
>    Inductive option (A : Type) : Type :=
>    | None : option A
>    | Some : A -> option A.
>    ```
>
>    `list` 要声明成 `(A : Type) : Type`，是因为 `A` 可以是任意类型；若 `A : Type` 而把结果硬写成 `Set`，就等于要求任意 `A` 造出的表都挤进更低的 `Set` 层，宇宙规则不答应。
> 2. `length : forall A : Type, list A -> nat`。两条方程：`length A nil = O`；`length A (cons x xs) = S (length A xs)`。实现：
>
>    ```coq
>    Fixpoint length (A : Type) (xs : list A) : nat :=
>      match xs with
>      | nil => O
>      | cons x rest => S (length A rest)
>      end.
>    ```
>
>    递归调用 `length A rest` 作用在 `rest` 上，它是 `cons x rest` 的第二个参数，也是输入 `xs` 的直接子项，严格更小，所以通过结构递减检查。
> 3. （a）合法：零元构造子，返回正在定义的 `option A`。（b）合法：吃一个 `A`，返回 `option A`。（c）不合法：`Some : option A -> Type` 返回的是 `Type`，不是正在定义的 `option A`，违反“构造子必须返回正在定义的类型”。（d）不合法：`option` 还缺类型参数 `A`，不是完整类型，返回的不是 `option A`。
> 4. （1）`nil` 和 `cons x xs` 由不同构造子造出，由构造子互异规则，`nil ≠ cons x xs`。（2）由 `cons` 的单射规则，剥掉外层 `cons` 得 `x = y` 且 `xs = ys`。（3）互异和单射是归纳类型声明自带的无混淆规则，对任意 `A : Type` 和任意项都成立；`cons` 的相等只按构造子标签和参数逐层比较，不比较元素的值，也不依赖表的长度，所以不需要“表有限”或“元素可比较”的额外假设。
> 5. 两条方程：`head A nil = None`；`head A (cons x xs) = Some x`。实现：
>
>    ```coq
>    Definition head : forall A : Type, list A -> option A :=
>      fun A xs =>
>        match xs with
>        | nil => None
>        | cons x _ => Some x
>        end.
>    ```
>
>    返回 `option A` 更诚实：空表确实没有第一个元素，`None` 把“没有”如实报告出来；若硬塞一个“默认元素”，对任意 `A` 未必有默认值可给，还会把空表伪装成有表头，调用方也无法从类型上区分“真的没有”和“恰好拿到默认值”。`Some x` 与 `None` 让调用方必须分两种情况处理。
