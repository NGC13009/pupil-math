# 4.2 head : vec A (S n) → A——空向量没有 head，类型本身排除了错误

上一节我们造了向量。现在来当一次“取第一个元素”的工人。

在普通列表上，写一个 `head : list A -> A` 是要出事的：空列表也是 `list A`，可它连第一个元素都没有，你让函数返回什么？很多人只好改成 `list A -> option A`，或者干脆在运行时抛一个错误。向量说：不用这么客气，空向量根本就不该被送进 `head`。

## 先把话说死：head 的类型

**定义 4.2.1（非空向量的头与尾）**

$$
\mathsf{head} : \forall\ (A : \mathsf{Type})\ (n : \mathsf{nat}),\ \textcolor{blue}{\mathsf{vec}\ A\ }(\textcolor{red}{S\ n}) \to \textcolor{green}{A}
$$

$$
\mathsf{tail} : \forall\ (A : \mathsf{Type})\ (n : \mathsf{nat}),\ \textcolor{blue}{\mathsf{vec}\ A\ }(\textcolor{red}{S\ n}) \to \textcolor{green}{\mathsf{vec}\ A\ n}
$$

注意红色位置没有写成 `vec A n`，而是写死了 $\textcolor{red}{S\ n}$：进来的向量长度必须至少是 $1$，也就是某个自然数的后继。长度是 $S\ n$ 的向量，头砍掉一层 `vcons` 就得到 $n$，这就是 `tail` 的返回类型。

那 `head` 能不能吃一个空向量？不能。空向量的类型是 $\mathsf{vec}\ A\ O$；`head` 张嘴等的是 $\mathsf{vec}\ A\ (S\ n)$。类型检查器要比一比 `O` 和 $\textcolor{red}{S\ n}$，可 `O` 是 `O`，`S n` 是 `S n`，两个不同构造子永远对不上，归纳类型没有哪条规则允许 `O` 等于 `S n`。于是 `head (vnil : vec A O)` 在检查阶段就被拦下，连“运行时”的门都摸不到。这不是异常处理做得好，这是压根没给它排进类型里。

这种把错误提前到类型里的写法，还有一个附带好处：`head` 是一个对**所有合法输入**都给出结果的函数。只要 $v$ 的类型真的是 $\mathsf{vec}\ A\ (S\ n)$，它必然是某个 `vcons x xs`，`head` 就肯定能交出 $x:A$，不会半路返回空、抛异常或者卡死在某个 `if` 上。普通列表的 `head` 得先担心里面有没有元素，向量的 `head` 不用：空向量的案子在门口就被类型检查器驳回了。

## 用依赖模式匹配把 head 写出来

如果你只写 `match v with vnil => tt | vcons x xs => x end`，Coq 会拒绝：`vnil` 分支里没有 $x:A$，它要求返回的 $A$ 你拿什么交差？`tt` 的类型也不是 $A$。所以 `match` 必须把索引 $k$ 也带上，写明“当索引是 $k$ 时，这个 `match` 要交出什么类型”。下面用 `unit` 给不可达的空分支垫一个位置；Coq 标准库内置的 `unit` 是只有一个构造子 `tt` 的类型，归纳定义就是

```coq
Inductive unit : Set :=
| tt : unit.
```

这里不需要它算什么，只要有个类型正确的项把不可达分支填上就行。于是 `head` 和 `tail` 可以写成：

```coq
Definition head (A : Type) (n : nat) (v : vec A (S n)) : A :=
  match v in vec _ k return
    (match k return Type with
     | O => unit
     | S _ => A
     end)
  with
  | vnil => tt
  | vcons x _ => x
  end.

Definition tail (A : Type) (n : nat) (v : vec A (S n)) : vec A n :=
  match v in vec _ k return
    (match k return Type with
     | O => unit
     | S k' => vec A k'
     end)
  with
  | vnil => tt
  | vcons _ xs => xs
  end.

Arguments head {A} {n} v.
Arguments tail {A} {n} v.
```

这段代码值得逐行看。`in vec _ k return ...` 里，$k$ 是长度索引，`return` 后面的东西就是随 $k$ 变的返回类型（叫 **motive**）。拿 `head` 来说，当 $k = O$ 时它要求 `unit`，当 $k = S\ \_$ 时它要求 $A$。我们送进来的 $v$ 类型是 $\mathsf{vec}\ A\ (S\ n)$，索引是 $S\ n$，所以整个 `match` 的类型一步归约成 $A$，正好对上定义右边的 $A$。

分情况看：`vcons x xs` 的索引是 $S\ n'$，返回类型是 $A$，交出 $x : A$；`vnil` 的索引是 $O$，返回类型是 `unit`，交出 `tt : unit`。慢着，`vnil` 明明能造出 $\mathsf{vec}\ A\ O$，为什么这个分支说它不可达？因为我们匹配的 $v$ 类型是 $\mathsf{vec}\ A\ (S\ n)$，不是任意向量；`vnil` 的索引 $O$ 和输入索引 $S\ n$ 对不上。`tt` 只是让类型检查器在检查这个不可能分支时闭嘴，不是给空向量准备了默认答案。

`tail` 同一个道理，只是当索引是 $S\ k'$ 时返回 $\mathsf{vec}\ A\ k'$，所以 `vcons _ xs` 分支交出 `xs`。算起来也顺手：`@head nat O (vcons 3 vnil)` 一步归约到 `3`，`@tail nat O (vcons 3 vnil)` 一步归约到 `vnil`。这两条归约规则不用额外证明，把函数定义展开、让 `match` 撞上 `vcons` 构造子，就算完了。

再补一句边界情况。这里的 $n$ 可以是 `O`，也可以是 `S n'` 或者更复杂的项；只要输入类型写着 `vec A (S n)`，函数就得交出一个 $A$ 和一个长度为 $n$ 的尾巴。哪怕 $A$ 本身一个居民都没有，`head` 的类型依然合法：从空的定义域到 $A$ 的函数当然存在，只是没人能递给它一条非空的 $A$ 向量。

```mermaid
flowchart LR
    V["v : vec A (S n)"] -->|"依赖匹配：索引 k 细化为 S n"| C["vcons x xs"]
    C -->|"head 返回"| H["x : A"]
    C -->|"tail 返回"| T["xs : vec A n"]
    E["vnil : vec A O"] -->|"与 vec A (S n) 对不上"| X["类型检查报错，不会等到运行时"]
```

> [!WARNING] 别把 `tt` 当成默认值
> 有些小朋友看到 `vnil => tt` 就以为空向量也有 head，只是返回 `tt`。看一眼类型：这里的 `tt` 住在 `unit` 里，而定义外面等着的是 `A`；它只活在不可达的 `O` 分支里。你真正把 `vnil` 喂给 `head` 试试，类型检查器会先翻脸。

## 小试牛刀

1. 算一算 `@head nat (S O) (vcons 7 (vcons 8 vnil))` 和 `@tail nat (S O) (vcons 7 (vcons 8 vnil))` 分别归约成什么。
2. 为什么 `head (vnil : vec nat O)` 通不过类型检查？请用“索引 `O` 和 `S n` 对不上”来解释。
3. 如果向量可能为空，`head` 该怎么改类型才能把“可能没有”也写进去？提示：第 2 单元见过 `option`。

> [!SUCCESS]- 答案与提示
> 1. `@head nat (S O) (vcons 7 (vcons 8 vnil))` 归约成 `7`；`@tail nat (S O) (vcons 7 (vcons 8 vnil))` 归约成 `vcons 8 vnil`，类型是 $\mathsf{vec}\ \mathsf{nat}\ (S\ O)$。
> 2. `head` 要求输入的类型是 $\mathsf{vec}\ A\ (S\ n)$，而 `vnil : vec nat O` 的长度索引是 $O$。类型检查器要比较 $O$ 和 $S\ n$，两个不同构造子永远对不上，也没有规则允许 $O = S\ n$，所以检查阶段就被拒绝。
> 3. 让 `head` 收下任意长度的向量，返回 `option`：$\mathsf{head} : \forall\ (A : \mathsf{Type})\ (n : \mathsf{nat}),\ \mathsf{vec}\ A\ n \to \mathsf{option}\ A$。遇到 `vnil` 返回 `None`，遇到 `vcons x xs` 返回 `Some x`，这样“可能没有”就写进了返回类型。
