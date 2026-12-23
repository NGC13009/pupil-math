# 4.1 vec A n：长度为 n 的 A 列表，n 出现在类型里

先看一个熟悉的麻烦。用普通的 `list A` 装苹果，袋子里可以装 $0$ 个、$1$ 个、$100$ 个，类型统统写成 `list A`。要是函数想要“第一个苹果”，它只能先问袋子空不空；要是拼接两袋苹果，长度对不对，也得等程序跑起来才知道。

向量不这么办。它把长度直接塞进类型里。

**定义 4.1.1（向量 `vec` 的归纳定义）**  
设 $A$ 是任意类型。向量类型族 $\textcolor{blue}{\mathsf{vec}\ A}$ 由下面两个构造子归纳定义：

```coq
Inductive vec (A : Type) : nat -> Type :=
| vnil : vec A O
| vcons : forall n : nat, A -> vec A n -> vec A (S n).
```

读之前，先认清楚冒号两边谁在动。$A$ 写在 `vec` 的括号里，是一个**参数**：一队向量从头到尾装什么类型的元素，由 $A$ 说了算。`vec` 右边的 `: nat -> Type` 说明它还吃一个自然数索引 $n$：$\mathsf{vec}\ A\ n$ 就是“长度为 $n$ 的 $A$ 向量”。在 Coq 里，冒号左边括号里的参数在所有构造子中固定不变；冒号右边这一串索引则允许随构造子变化：`vnil` 的索引是 `O`，`vcons` 造出来的向量索引是 `S n`。

这里最容易走神的地方是：$n$ 不是向量里的一个字段。`vcons 3 (vcons 5 vnil)` 里面没有第三个格子偷偷躺着数字 `2`；它的长度是从构造子的层数读出来的，而且直接写在类型上：

```coq
Arguments vnil {A}.
Arguments vcons {A} {n} _ _.

Definition v0 : vec nat O := vnil.
Definition v1 : vec nat (S O) := vcons 3 vnil.
Definition v2 : vec nat (S (S O)) := vcons 3 (vcons 5 vnil).
```

`Arguments` 那两行只是告诉 Coq：能由类型推出来的参数不用每次手写。于是 `vcons 3 vnil` 省略了 `A := nat` 和 `n := O`，它就是“一个 `nat` 元素 `3` 加上空向量”。同理，`v2` 按通常的列表写法记作 $\textcolor{green}{[3,5]}$，它的类型是 $\mathsf{vec}\ \mathsf{nat}\ (S\ (S\ O))$。按约定，`2` 就是 `S (S O)` 的缩写，所以也可以把类型写成 $\mathsf{vec}\ \mathsf{nat}\ 2$，展开以后是同一个东西。

为什么 `vcons` 前面要写 `forall n : nat`？因为 `vcons` 的结果索引是 `S n`，而尾巴的索引是 `n`；造非空向量时，得先知道尾巴有多长，类型检查器才能把结果索引算成 `S n`。`vnil` 不需要这个参数，因为它的结果索引固定是 `O`。这就是索引归纳类型比普通归纳类型多出来的讲究：构造子不只造项，也同时规定结果类型里的索引怎么变。也正因为如此，`vec A` 不是一个孤零零的类型，而是一整族类型：每喂给它一个自然数 $n$，就得到一个独立的类型 $\mathsf{vec}\ A\ n$。

`vec A O` 是什么？长度为零的 $A$ 向量。它只有一个最基本的造法 `vnil`，里面什么也不装。准确说，$\mathsf{vec}\ A\ O$ 的居民只能由 `vnil` 造出来：`vcons` 的结果索引总是 $S\ n$，而 $O$ 与 $S\ n$ 对不上，所以 `vcons` 没有机会混进长度为零的向量里。`vec A (S O)` 是什么？长度正好为 $1$ 的向量，居民必须长成 `vcons x vnil`，其中 $x : A$。如果 $A$ 是空类型，$\mathsf{vec}\ A\ (S\ O)$ 也照样是一个合法的类型，只是它里面找不到居民；类型存在，不等于类型里一定有项。

这种“列清构造子，并且只允许这么造”的归纳定义，还自带拆项的规则：拿到一个向量，模式匹配只需要讨论 `vnil` 和 `vcons` 两种情形，别的野生形状不存在。后面写 `head`、`append`、`zip`，全靠这个保证。普通列表虽然也能写一个 `length : list A -> nat`，可长度和列表是两件分开的东西，类型里既不提长度，也不阻止你把元素漏掉；向量把长度请进了类型，才让“数一数”变成类型检查的一部分。

向量最狠的一招在检查的时候。假设你写：

```coq
Definition good : vec nat (S (S O)) := vcons 3 (vcons 5 vnil).
```

类型检查器会从里往外算：`vnil` 的索引是 `O`；内层 `vcons 5 vnil` 的索引是 `S O`；外层再套一个 `vcons 3`，索引成为 `S (S O)`，和标注一致，通过。要是你把类型写成 $\textcolor{red}{\mathsf{vec}\ \mathsf{nat}\ (S\ O)}$，或者把里面的 `3` 换成 `true`，类型检查器会当场拒绝，程序根本不用运行。长度和内容，在写下来的那一刻就一起检查完了。

```mermaid
flowchart LR
    N["vnil : vec nat O"] -->|"vcons 5"| V1["vcons 5 vnil : vec nat (S O)"]
    V1 -->|"vcons 3"| V2["vcons 3 (vcons 5 vnil) : vec nat (S (S O))"]
```

> [!IMPORTANT] 长度不是数出来的，是长在类型上的
> 每套一层 `vcons`，类型里的索引就多一个 `S`；想伪造长度，就得伪造构造子的层数。

## 小试牛刀

1. 写出 $\mathsf{vec}\ \mathsf{nat}\ (S\ (S\ (S\ O)))$ 的一个居民，并数一数它有几层 `vcons`。
2. `vcons true vnil` 的类型是什么？它能放进 `vec nat (S O)` 吗？
3. $\mathsf{vec}\ \mathsf{nat}\ O$ 一共有几个居民？为什么？

> [!SUCCESS]- 答案与提示
> 1. 例如 `vcons 1 (vcons 2 (vcons 3 vnil))`，它的类型是 $\mathsf{vec}\ \mathsf{nat}\ (S\ (S\ (S\ O)))$，一共有 $3$ 层 `vcons`（最里面是 `vnil : vec nat O`，每套一层 `vcons`，索引就多一个 $S$）。把元素换成别的自然数也可以。
> 2. 它的类型是 $\mathsf{vec}\ \mathsf{bool}\ (S\ O)$。不能放进 $\mathsf{vec}\ \mathsf{nat}\ (S\ O)$：元素 `true` 的类型是 `bool`，而这里要求 $A = \mathsf{nat}$，类型检查器核对元素类型时就拒绝了。
> 3. 恰好 $1$ 个居民：`vnil`。`vnil : vec nat O`；而 `vcons` 的结果索引总是 $S\ n$，与 $O$ 对不上，进不到 $\mathsf{vec}\ \mathsf{nat}\ O$ 里，归纳定义也没有别的构造子。
