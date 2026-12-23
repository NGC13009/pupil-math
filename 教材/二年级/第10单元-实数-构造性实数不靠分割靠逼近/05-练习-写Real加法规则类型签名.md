# 10.5 练习：写一个 Real 的“加法律子”类型签名，不要求实现

这一节不写新定理，专门练一件事：**把“两个实数能相加”写成一条能过类型检查的签名。** 你不用把证明细节写出来，但必须把依赖关系写对。

先把手里的材料摆在桌上：

```coq
Record Real : Type := {
  approx : nat -> Q;
  coherent : forall n m : nat,
    absQ (approx n - approx m) <= eps n + eps m
}.
```

我们想把 $x,y:\text{Real}$ 加起来。最朴素的想法是逐项相加：

$$
\text{approx}_x(n)+\text{approx}_y(n).
$$

可是试一下 `coherent`：对 $n,m$，三角不等式给出

$$
|(x_n+y_n)-(x_m+y_m)|
\le |x_n-x_m|+|y_n-y_m|
\le 2(2^{-n}+2^{-m}).
$$

多了一个常数 $2$。这不是“差一点”，而是差一个因子；原样的 `coherent` 要求的是 $2^{-n}+2^{-m}$，你不能偷偷把它改成 $2(2^{-n}+2^{-m})$。怎么办？把精度下标往后挪一格。定义

```coq
Definition add_approx (x y : Real) : nat -> Q :=
  fun n : nat => approx x (S n) + approx y (S n).
```

现在对 $n,m$，两项各自的界是 $2^{-(n+1)}+2^{-(m+1)}=\frac12(2^{-n}+2^{-m})$，两个加起来正好回到 $2^{-n}+2^{-m}$。所以下标 `S n` 不是耍花招，是为了让 `coherent` 的常数保持原样；这是设计的一部分。

**任务模板。** 先声明逐项函数：

```coq
Definition add_approx (x y : Real) : nat -> Q :=
  fun n : nat => approx x (S n) + approx y (S n).
```

把要写的两个签名并排看：

$$
\textcolor{blue}{\mathrm{add\_coherent}}:\forall (x\,y:\mathrm{Real})(n\,m:\mathbb{N}),\ 
|\cdots|\le \textcolor{green}{2^{-n}+2^{-m}},
\qquad
\textcolor{red}{\mathrm{add}_R:\mathrm{Real}\to\mathrm{Real}\to\mathrm{Real}}.
$$

然后写出下面两个类型。第一个是证明义务：

```coq
Lemma add_coherent :
  forall (x y : Real) (n m : nat),
    absQ (add_approx x y n - add_approx x y m)
      <= eps n + eps m.
```

第二个是打包成 `Real` 的函数签名：

```coq
Definition add_R (x y : Real) : Real.
```

如果你愿意把打包的构造子写出来，它长这样：

```coq
Definition add_R (x y : Real) : Real := {|
  approx := add_approx x y;
  coherent := add_coherent x y
|}.
```

这就是“加法律子”：`add_R` 负责交出新的 `approx`，`add_coherent` 负责交出针对这个新 `approx` 的证书。两个字段的类型都写清楚了，证明先欠着。

把模板里的类型读开来看，`add_coherent` 的开头 `forall (x y : Real) (n m : nat)` 是在说：任意给两个实数、任意给两个自然数，后面那个不等式都得成立。它最外层是一个依赖函数类型，等你把 `x,y,n,m` 都喂进去，剩下的才是一个住在 `Prop` 里的不等式命题。`add_R` 呢，它的类型是 `Real -> Real -> Real`，但构造它的时候，交给 `approx` 的必须是 `nat -> Q`，交给 `coherent` 的必须恰好是关于这个 `nat -> Q` 的证明；两个字段不能各说各的。

注意 `add_coherent` 不是一个“对某个固定函数成立的定理”，它的类型里写着 `x y`。所以以后在 `add_R` 的 record 里写 `coherent := add_coherent x y` 时，类型检查器核对的是 `add_approx x y` 这个函数。要是只写 `coherent := add_coherent`，那就欠了参数，类型对不上。另外，`eps n` 是正有理数，不是自然数，也不是整数除法；写不等式时别把它写成“$2$ 减 $n$”，也别把 $2^{-n}$ 和 $1/2^n$ 的优先级搞混。

```mermaid
flowchart LR
    A["x y : Real"] --> B["add_approx：取 S n 后相加"]
    B --> C["add_coherent 义务"]
    C -->|"两个 eps n+1 的界相加"| D["eps n + eps m"]
    D --> E["add_R x y : Real"]
    style B fill:#dbeafe,stroke:#2563eb
    style C fill:#fee2e2,stroke:#dc2626
    style E fill:#dcfce7,stroke:#16a34a
```

## 四道题

1. **填空：** 把下面的 `?` 填完整，只写类型，不写证明。
   ```coq
   Lemma add_coherent :
     forall (x y : Real) (n m : nat),
       absQ (? ? ? - ? ? ?) <= ?.
   ```
2. **判断并说明：** 如果坚持用 `fun n => approx x n + approx y n` 作为 `add_R` 的 `approx`，要让它满足原 `coherent`，你能证明吗？如果证明不了，应该改 `approx` 的下标、改 `coherent` 的界，还是两个都改？改完还属于同一个 `Real` 类型吗？
3. **类型判断：** 下面每个表达式/类型的“最外层类型”是什么？是数据还是命题？
   - `add_R`
   - `add_R x y`
   - `add_coherent x y`
   - `forall n m : nat, absQ (add_approx x y n - add_approx x y m) <= eps n + eps m`
4. **照猫画虎：** 写出实数相反数 `neg_R : Real -> Real` 的 `approx` 设计，并写出对应的 `neg_coherent` 的类型（只写签名，不要求证明）。提示：取 `approx (neg_R x) n := - approx x n`，绝对值会把负号吃掉。

做题提示，不剧透答案：第 1 题先照抄 `add_approx` 的完整定义，再把 `add_approx x y n` 和 `add_approx x y m` 填到 `?` 的位置，别把 `n` 和 `m` 写反。第 2 题先老老实实算出直接相加时的上界，看看它和 $2^{-n}+2^{-m}$ 差几倍，再想“改下标”和“改界”分别会影响 `Real` 的哪些字段。第 3 题分清“函数类型 `A -> B`”和“命题”：`add_R` 是一个函数，`add_R x y` 是一个数据；`add_coherent x y` 的类型是一个依赖函数类型，但它的余域在 `Prop` 里，所以整个类型算命题，它的证明可以继续喂 `n,m` 得到具体的不等式。第 4 题把 `neg_R` 的 `approx` 写成关于 `n` 的函数，再问自己：这个新函数的 `coherent` 义务里，绝对值里面应该放哪两个式子？

> [!TIP] 检查签名的时候，只问三件事
> 传入的东西类型对不对？返回的东西类型对不对？`coherent` 里引用的是不是同一个记录里的 `approx`？三件事都过，签名就立住了。

> [!SUCCESS]- 答案与提示
> 1. `Lemma add_coherent : forall (x y : Real) (n m : nat), absQ (add_approx x y n - add_approx x y m) <= eps n + eps m.`
> 2. 不能由 `x,y : Real` 的 `coherent` 证明。直接用 `fun n => approx x n + approx y n` 时，三角不等式只给出 $|(x_n+y_n)-(x_m+y_m)|\le |x_n-x_m|+|y_n-y_m|\le 2(2^{-n}+2^{-m})$，比原界 $2^{-n}+2^{-m}$ 多一个因子 $2$。要保留原来的 `Real` 类型，应把 `approx` 的下标往后挪一格（用 `approx x (S n) + approx y (S n)`），这样每项界为 $2^{-(n+1)}+2^{-(m+1)}=\frac12(2^{-n}+2^{-m})$，两项相加正好回到 $2^{-n}+2^{-m}$；不必改 `coherent` 的界。若改 `coherent` 的界（放大为 $2(2^{-n}+2^{-m})$），那是修改 `Real` 记录的定义，得到的是另一个类型，不再是原来的 `Real` 类型。要说明“不能证明”还需补一个反例：取 `x = y` 的 `approx(n) = 2^{-n}`（它满足 `coherent`），逐项相加得 `2^{1-n}`；在 $n=0,m=2$ 时 $|2-1/2|=3/2>2^0+2^{-2}=5/4$，不满足原 `coherent`，所以直接相加确实不能对所有 `x,y` 通过原界。
> 3. `add_R : Real -> Real -> Real`，是函数/数据（住在 `Type`）；`add_R x y : Real`，是数据（一个实数记录）；`add_coherent x y : forall n m : nat, absQ (add_approx x y n - add_approx x y m) <= eps n + eps m`，最外层是依赖函数类型、余域在 `Prop`，整体算命题（证明义务，不是数据）；`forall n m : nat, absQ (add_approx x y n - add_approx x y m) <= eps n + eps m : Prop`，是命题。
> 4. 取 `neg_approx (x : Real) : nat -> Q := fun n : nat => - approx x n`（即 `approx (neg_R x) n := - approx x n`），则 `neg_R : Real -> Real` 的 `approx` 字段用 `neg_approx`；对应签名 `Lemma neg_coherent : forall (x : Real) (n m : nat), absQ (neg_approx x n - neg_approx x m) <= eps n + eps m.`（等价地写成 `absQ ((- approx x n) - (- approx x m)) <= eps n + eps m`）。绝对值把负号吃掉：$|(-a_n)-(-a_m)|=|a_n-a_m|$，所以可直接用 `x.(coherent) n m` 的证明。

做完这四题，下一节我们开家长会。
