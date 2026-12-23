# 4.3 append : vec A m → vec A n → vec A (m + n)

第三节，我们来干一件幼儿园小朋友最爱干的事：把两串东西接起来。

如果两串是普通列表，接起来就是 `append : list A -> list A -> list A`。这个类型只说了“进去两条列表，出来一条列表”，可没说出来的长度是多少。你偷偷丢掉一个元素，或者把第一条复制两遍，类型检查器都只会点头。它不管数数，它只认“这是一条列表”。

向量不一样。向量的类型里写着长度，所以“接起来以后长度是两段长度之和”这件事，可以直接写进函数的返回类型。问题是：类型里的加法得讲规矩。

## 先让加法朝正确的方向归约

这里要请出 `add`。第 3 单元的 `plus` 是对第二个参数递归的，适合做归纳证明；可 `append` 接下来要在第一个向量 `v` 的构造子上递归，类型里的加法必须跟着 `m` 的构造子一起 unfold，所以另写一个对第一个参数递归的 `add`。数学上它和 `plus` 是同一个加法（可用归纳法证明 `forall m n, add m n = plus m n`），但定义层的递归方向不同，类型检查器只认眼前这份 `Fixpoint` 的归约规则。

**定义 4.3.1（在第一个参数上递归的加法）**

```coq
Fixpoint add (m n : nat) : nat :=
  match m with
  | O => n
  | S m' => S (add m' n)
  end.
```

这个 `add` 只在第一个参数 $m$ 上递归：$m$ 是 `O`，整个 `add O n` 直接归约成 $n$；$m$ 是 `S m'`，`add (S m') n` 归约成 `S (add m' n)`。下面把 `add m n` 就当作 $m+n$ 来读。

为什么要专门交代递归方向？因为后面 `append` 是在向量的“头”上递归的。空向量的长度是 `O`，非空向量的长度是 `S m'`，这两个情形都要和 `add` 的两条归约规则严丝合缝地对上。

## 把 append 写出来

**定义 4.3.2（向量拼接）**

```coq
Fixpoint append (A : Type) (m : nat) (v : vec A m) (n : nat) (w : vec A n)
  {struct v} : vec A (add m n) :=
  match v in vec _ k return vec A (add k n) with
  | vnil => w
  | vcons x xs => vcons x (append A _ xs n w)
  end.
```

先看签名：它吃一个类型 $A$、两条类型为 $A$ 的向量 $v : \mathsf{vec}\ A\ m$ 和 $w : \mathsf{vec}\ A\ n$，吐出来的类型是 $\textcolor{green}{\mathsf{vec}\ A\ (\mathsf{add}\ m\ n)}$。逻辑上写成全称形式是

$$
\mathsf{append} : \forall\ (A : \mathsf{Type})\ (m\ n : \mathsf{nat}),\ \textcolor{blue}{\mathsf{vec}\ A\ m} \to \textcolor{blue}{\mathsf{vec}\ A\ n} \to \textcolor{green}{\mathsf{vec}\ A\ (m+n)}.
$$

代码里把 `n`、`w` 写在 `v` 后面，只是为了让 $w$ 的类型能提到 $n$，顺序不影响它干什么活；`{struct v}` 则是在向类型检查器声明：递归在 $v$ 上进行，每剥掉一层 `vcons`，递归的参数就短一截，所以这个函数不会自己转圈转到天荒地老。

现在让类型检查器加班。`match` 的返回类型写成 $\mathsf{vec}\ A\ (\mathsf{add}\ k\ n)$，其中 $k$ 是被匹配向量的长度索引：

- **空向量分支。** $v = \mathsf{vnil}$ 时 $k$ 是 `O`，要求返回的类型是 $\mathsf{vec}\ A\ (\mathsf{add}\ O\ n)$。按 `add` 的第一条规则，它一步归约成 $\mathsf{vec}\ A\ n$，正好是 $w$ 的类型。于是空向量接上 $w$，就交回 $w$。
- **非空分支。** $v = \mathsf{vcons}\ x\ xs$ 时 $k$ 是 `S m'`，其中 $xs : \mathsf{vec}\ A\ m'$。递归调用 `append A _ xs n w` 的类型是 $\mathsf{vec}\ A\ (\mathsf{add}\ m'\ n)$。前面套一个 `vcons x`，得到 $\mathsf{vec}\ A\ (S\ (\mathsf{add}\ m'\ n))$。而要求我们交的类型是 $\mathsf{vec}\ A\ (\mathsf{add}\ (S\ m')\ n)$，按 `add` 的第二条规则，它也一步归约成 $\textcolor{red}{\mathsf{vec}\ A\ (S\ (\mathsf{add}\ m'\ n))}$。两边像齿轮一样咬上了。

> [!TIP] 递归方向不是小事
> 假如你把 `add` 写成在第二个参数上递归（`add m O = m`，`add m (S n') = S (add m n')`），那么空向量分支要求的是 $\mathsf{vec}\ A\ (\mathsf{add}\ O\ n)$。面对一个任意的 $n$，这个类型不会自动归约成 $\mathsf{vec}\ A\ n$，于是 `w` 送不进去，类型检查器会拒绝；非空分支也会卡在 $\mathsf{add}\ (S\ m')\ n$ 与 $S\ (\mathsf{add}\ m'\ n)$ 对不上。要救它就得额外证明两条归纳等式 `add O n = n` 与 `add (S m') n = S (add m' n)`（或统一证明 `add` 与 `plus` 相等）再沿等式改写类型；把递归方向选对，这些证明义务直接消失。

## 拿两个具体向量算一算

```coq
Definition v12 : vec nat (S (S O)) := vcons 1 (vcons 2 vnil).
Definition v34 : vec nat (S (S O)) := vcons 3 (vcons 4 vnil).

Definition v1234 : vec nat (add (S (S O)) (S (S O))) :=
  append nat (S (S O)) v12 (S (S O)) v34.
```

把 `append` 展开：它一路剥掉 `v12` 的两个 `vcons`，到 `vnil` 时把 `v34` 原样接上，得到

$$
\mathsf{vcons}\ 1\ (\mathsf{vcons}\ 2\ (\mathsf{vcons}\ 3\ (\mathsf{vcons}\ 4\ \mathsf{vnil}))) : \mathsf{vec}\ \mathsf{nat}\ (S\ (S\ (S\ (S\ O)))).
$$

类型里的加法也在算：$\mathsf{add}\ (S\ (S\ O))\ (S\ (S\ O))$ 归约成 $S\ (S\ (\mathsf{add}\ O\ (S\ (S\ O))))$，再变成 $S\ (S\ (S\ (S\ O)))$，就是 $4$。两个长度 $2$ 的向量接起来，类型检查器亲眼算出长度是 $4$。

```mermaid
flowchart TD
    Q["append v w：v 长度 m，w 长度 n"] --> M["看 v 的构造子"]
    M -->|"vnil：m 为 O"| B["返回 w：vec A n，因为 add O n 归约到 n"]
    M -->|"vcons x xs：m 为 S m'"| R["递归 append xs w：vec A (add m' n)"]
    R --> C["套上 vcons x：vec A (S (add m' n))"]
    C --> T["这正是 vec A (add (S m') n) 的归约结果"]
```

## 为什么普通列表不够用

有的小朋友会说：普通列表也能定义一个 `length` 函数，再写一条定理 `length (append xs ys) = length xs + length ys`，不也行吗？行，当然行。但那条定理是**另外写出来、另外证明**的，函数本身拿到的类型仍然是 `list A -> list A -> list A`；类型检查器在你写函数时并不检查元素有没有少，也不检查长度对不对。证明写错了，程序照样跑。

向量把这条定理直接变成函数类型的一部分。你在 `vcons` 分支少套一层、或者忘记把 `xs` 的递归结果接上，返回类型立刻对不上，编译不通过。这就是为什么我们肯花力气在类型里带上索引 $n$：让长度关系从“事后证明的附加条款”变成“写代码时就必须交的作业”。

> 顺便提醒一句：对变量 $m$ 来说，`add m O` 并不会自动归约成 $m$，它要跟着 $m$ 的形状走，得靠归纳才能证明相等。所以 `append v vnil` 的类型是 $\mathsf{vec}\ A\ (\mathsf{add}\ m\ O)$，别偷偷把它当成 $\mathsf{vec}\ A\ m$。

## 小试牛刀

1. 计算 `append bool (S O) (vcons true vnil) (S (S O)) (vcons false (vcons true vnil))` 的结果向量，以及它类型里的加法归约成什么。
2. 如果 `add` 改成在第二个参数上递归，`append` 的空向量分支会在哪里卡住？
3. 用一句小朋友能听懂的话，说明为什么 `list A -> list A -> list A` 没法在类型里保证“长度相加”。

> [!SUCCESS]- 答案与提示
> 1. 结果向量是 `vcons true (vcons false (vcons true vnil))`，即 $[\mathsf{true}, \mathsf{false}, \mathsf{true}]$。类型里的加法归约：$\mathsf{add}\ (S\ O)\ (S\ (S\ O)) \equiv S\ (\mathsf{add}\ O\ (S\ (S\ O))) \equiv S\ (S\ (S\ O))$，也就是 $3$。
> 2. 空向量分支 $v = \mathsf{vnil}$ 时 $k = O$，要求交出 $\mathsf{vec}\ A\ (\mathsf{add}\ O\ n)$；若 `add` 对第二个参数递归，面对变量 $n$，`add O n` 不会归约成 $n$，于是 `w : vec A n` 的类型对不上 $\mathsf{vec}\ A\ (\mathsf{add}\ O\ n)$，空向量分支就被拒绝。即使补上 `add O n = n`，非空分支还要求 `add (S m') n = S (add m' n)`；两条归纳等式都要证（或统一证明 `add` 与 `plus` 相等），只补第一条，非空分支仍对不上。
> 3. 普通列表的类型里根本没写长度，装几个都是 `list A`，长度要另外用 `length` 去数；类型检查器看不见“长度相加”这回事，所以没法在类型里保证它。
