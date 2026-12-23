# 8.2 流 Stream A：head 和 tail 是观察，不是构造步骤

先别把流想成一列已经排好的火车。把它想成一台只有两个按钮的机器：按 `hd`，它吐出一个头；按 `tl`，它吐出下一台同款机器。你每按一次，机器都还在那儿，不欠你一个终点。

## 定义与两次观察

沿用记录式写法：

```coq
CoInductive Stream (A : Type) : Type :=
  { hd : A
  ; tl : Stream A }.
```

读法：给定类型 $A:\mathrm{Type}$，$\textcolor{blue}{\mathrm{Stream}\,A}$ 是一个类型；它的记录构造子装着一个头 `hd : A` 和一个尾 `tl : Stream A`。构造一个流，要同时给出这两格：

```coq
{| hd := a ; tl := s |} : Stream A    (* 其中 a : A, s : Stream A *)
```

从流里取出东西，用的是字段投影：

```coq
hd : forall A : Type, Stream A -> A
tl : forall A : Type, Stream A -> Stream A
```

下面按惯例把类型参数 $A$ 写成可由上下文推断的隐式参数，所以写 `hd s`、`tl s`；需要强调类型时可以写 `@hd nat s`。请注意这两个函数的身份：它们不是“把流拆开以后各拿走一半”，而是两种观察。`hd s` 只看当前的头，`tl s` 只看下一时刻的流；这里没有“拿走头以后，剩下的长度少了一”这回事，因为 `Stream` 根本没有长度。

如果换成构造子式写法

```coq
CoInductive Stream' (A : Type) : Type :=
  Cons : A -> Stream' A -> Stream' A.
```

那么 `hd`、`tl` 就用模式匹配定义，观察行为一模一样。本单元统一使用记录式，不会两套写法混着用。

## 有限前缀：take

一条流不能被“全部取出来”，但可以取出任意指定的前 $n$ 个观察。沿用第4单元的向量 `vec A n`（构造子 `vnil` 与 `vcons`，其中 $A$ 为隐式参数）：

```coq
Fixpoint take (A : Type) (n : nat) (s : Stream A) : vec A n :=
  match n as n0 return vec A n0 with
  | O => vnil
  | S k => vcons (hd s) (take A k (tl s))
  end.
```

这里递归的是 `n`，不是 `s`：`n` 每走一步就少一层 `S`，所以普通的 `Fixpoint` 结构递减检查放行。`take O s` 是 `vnil`；`take (S O) s` 是只装一个 `hd s` 的向量；`take (S (S O)) s` 装的是 `hd s` 和 `hd (tl s)`。无论 $n$ 多大，`take n s` 都是一个有限的向量；它不会在类型里留下一个“还差无穷多个”的尾巴。

```mermaid
flowchart LR
    S["流 s"] -->|"hd"| H["一个 A 元素"]
    S -->|"tl"| T["下一条流 tl s"]
    T -->|"hd"| H2["第二个观察"]
    T -->|"tl"| T2["再下一条流"]
    S -->|"take n"| V["有限向量 vec A n"]
    T -->|"take k"| V2["有限向量 vec A k"]
```

## 观察等价：双模拟

两条流什么时候算“看起来一样”？不是问它们是不是同一个已经写完的列表，而是问观察起来能不能一直对上。把观察等价定义成下面这个余归纳谓词：

```coq
CoInductive bisim {A : Type} : Stream A -> Stream A -> Prop :=
| bisim_step : forall s t : Stream A,
    hd s = hd t ->
    bisim (tl s) (tl t) ->
    bisim s t.
```

读成大白话：要证 $\textcolor{blue}{\mathrm{bisim}\,s\,t}$，就给出两块证据——当前的头相等，$\textcolor{red}{\mathrm{hd}\,s=\mathrm{hd}\,t}$；以及下一条流仍然双模拟，$\textcolor{green}{\mathrm{bisim}\,(\mathrm{tl}\,s)\,(\mathrm{tl}\,t)}$。第二条证据可以继续用同样的办法往下给，所以它描述的是“每一次观察 head 都相等，并且 tail 仍双模拟”。这就是流上的**双模拟**（bisimulation），也叫观察等价。

这里必须把两个“相等”分清楚。`hd s = hd t` 里的 `=` 是第6单元的归纳等式 `eq`，它的证明最后常落在 `eq_refl` 上；而 `bisim s t` 自己是余归纳的谓词，证它通常要用 `cofix` 一点点展开。不要把 `bisim` 当成 `=` 的别名：用 `eq_refl` 证不出的两条流，可能仍然双模拟；反过来，若能用 `eq` 改写证明 $s=t$，当然可以把这条等式沿用到观察上。至于“有限前缀全都一样”和 `bisim` 的关系，它是双模拟的有限观察刻画，以后做流的小项目时可以拿来当练习，这里先把定义站稳。

举个最小的完整余归纳证明：对任意流 $s$ 都有 $\mathrm{bisim}\,s\,s$。写成余递归定义就是：

```coq
CoFixpoint bisim_refl (A : Type) (s : Stream A) : bisim s s :=
  bisim_step s s (eq_refl (hd s)) (bisim_refl A (tl s)).
```

这里 `bisim_step` 的两个前提分别是 `hd s = hd s`（由 `eq_refl (hd s)` 给出）和 `bisim (tl s) (tl s)`（递归调用）。递归调用出现在构造子 `bisim_step` 的参数位置，被构造子保护，因此通过守卫条件；这就是 `cofix` 与 `bisim_step` 配合的最基本样式。

## 流不是“已经完成的无穷列表”

把这句话念三遍：$\textcolor{red}{\mathrm{Stream}\,A\ \text{不是一张已经写完的}\ \mathrm{list}\,A}$。列表有 `nil`，可以问“空不空”；列表有 `length`，可以问“多长”；列表可以模式匹配到末尾。`Stream A` 没有 `nil`，没有 `length`，也没有“最后一个元素”这个位置。你只能问 `hd s`、`tl s`，或者一次性看有限个 `take n s`。

> [!IMPORTANT] 流是接口，不是装满东西的箱子
> 把流想成“可以不断按 `tl` 的接口”比想成“无穷长的 list”准确。接口的规矩是 `hd` 和 `tl` 的类型；箱子才讨论里面到底装了多少东西。

## 小试牛刀

1. 设 $A=\mathrm{bool}$，写出 `hd` 和 `tl` 在 `Stream bool` 上的类型；再写出 `take (S (S O)) s` 展开后的向量（用 `hd`、`tl` 表示）。
2. 为什么 `take` 用 `Fixpoint` 定义是合法的，而定义 `ones` 时要用 `CoFixpoint`？看递归的参数是谁。
3. 有人把 `bisim s t` 写成 `s = t` 的同义词。请指出两者的证明方式有什么不同，并说明 `bisim_step` 需要给出哪两块证据。

> [!SUCCESS]- 答案与提示
> 1. 在 `Stream bool` 上：`hd : Stream bool -> bool`（即 `@hd bool`），`tl : Stream bool -> Stream bool`（即 `@tl bool`）；`take (S (S O)) s` 按定义展开为 `vcons (hd s) (vcons (hd (tl s)) vnil)`。
> 2. `take` 递归的参数是 `n : nat`，每步从 `S k` 变为 `k`，结构递减，所以用普通 `Fixpoint` 且有限步终止；`ones` 的 `tl` 字段又调用 `ones`，没有变小的递归参数，是要定义的余归纳值，所以用 `CoFixpoint` 并靠记录构造子守卫。
> 3. `s = t` 是归纳命题相等 `eq`，证明通常靠定义归约得到 `eq_refl`（或经 `eq_ind` 改写），要求两边化为同一项；`bisim s t` 是余归纳谓词，证明用 `cofix` 一层层给出观察一致的证据，不必是 `eq_refl`。`bisim_step` 需要两块证据：`hd s = hd t` 和 `bisim (tl s) (tl t)`。
