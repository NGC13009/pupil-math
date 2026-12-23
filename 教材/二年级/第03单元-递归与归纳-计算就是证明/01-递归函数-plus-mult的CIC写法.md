# 3.1 递归函数：plus、mult 的 CIC 写法

小朋友，加法不是天上掉下来的一条真理，也不是你背熟的“一二得二”。在 CIC 里，加法得自己写：给它取个名字叫 `plus`，用上一节的模式匹配和结构递归，把“加上一个数”一层一层算出来。乘法也一样，只不过它是站在加法肩膀上写的。

## 先把递归位置说死

写递归函数最怕一边写一边换姿势。本册统一约定：

- `plus` 对**第二个参数**递归：先看加数是不是 `O`，是就收工，是 `S m'` 就剥掉一层，递归算完再补回一层 `S`；
- 这样 $n+0=n$ 是定义等式；至于 $0+n=n$，因为 `plus` 检查的是第二个参数，$n$ 是变量时停住了，得靠 3.3 的归纳。

选定一种递归位置，就要从定义、方程到后面的证明一路用到底；最怕前面按第二个参数写、后面又按第一个参数展开，那样任何归约都会对不上号。

```coq
Fixpoint plus (n m : nat) : nat :=
  match m with
  | O => n
  | S m' => S (plus n m')
  end.
```

写成数学式子，就是

$$
\textcolor{blue}{n+0}\equiv n,\qquad
\textcolor{red}{n+S\,m}\equiv S\,(n+m).
$$

这里 $\equiv$ 读作“定义相等”或“可归约到同一个项”：把 `plus` 展开，让 `match` 选中对应分支，两边就变成一样的东西。它不是需要你另外证明的定理，而是 `Fixpoint` 自带的计算规则。`plus` 的递归调用是 `plus n m'`，参数 `m'` 是输入 `S m'` 的直接子项，结构递减检查放行。

算两个例子，看展开怎么走：

$$
\begin{aligned}
\texttt{plus }(S\,O)\,(S\,O)
&\equiv S\,(\texttt{plus }(S\,O)\,O)\\
&\equiv S\,(S\,O).
\end{aligned}
$$

换成数学简写就是 $1+1\equiv 2$。每一步都不是“心算出来的”，而是展开 `plus`、选中 `S` 分支、再选中 `O` 分支得到的。再看 `plus n O`：第二个参数是 `O`，直接走第一分支，归约到 `n`；可 `plus O n` 里的 `n` 是变量，`match n` 不知道选哪支，于是停在那里，不会自动变成 `n`。

```mermaid
flowchart TD
    A["plus (S O) (S O)"] --> B["S (plus (S O) O)"]
    B --> C["S (S O)"]
    style A fill:#dbeafe,stroke:#2563eb
    style C fill:#dcfce7,stroke:#16a34a
```

## 乘法：用 plus 递归

乘法不另起炉灶，它的意思是“把 $m$ 加 $n$ 次”。本册让 `mult` 对**第一个参数** `n` 递归：

```coq
Fixpoint mult (n m : nat) : nat :=
  match n with
  | O => O
  | S n' => plus m (mult n' m)
  end.
```

方程是

$$
\textcolor{blue}{0\times m}\equiv 0,\qquad
\textcolor{red}{S\,n\times m}\equiv m+(n\times m).
$$

为什么这里的 `plus` 写成 `plus m (mult n' m)`，而不是 `plus n (...)`？因为第一个参数每剥掉一层 `S`，就多出一个 `m` 要加；`mult n' m` 已经算出了 $n'\times m$，再在前面加上一个 $m$，就是 $(n'+1)\times m$。递归调用 `mult n' m` 的参数 `n'` 是 `S n'` 的直接子项，照样通过结构递减检查。

这个递归方向配上前面对第二个参数递归的 `plus`，有个很舒服的结果：$1\times n$ 直接按定义算得出来：

$$
\texttt{mult }(S\,O)\,n
\equiv \texttt{plus }n\,(\texttt{mult }O\,n)
\equiv \texttt{plus }n\,O
\equiv n.
$$

三步全是展开定义，没有用任何还没证明的算术定律。注意别顺手说“乘法交换律所以 $n\times 0=0$ 也一样快”；`mult n O` 里的 `n` 是变量时，`match n` 同样会卡住，它要另外归纳证明，不是这一节白送的计算规则。换句话说，`mult` 现在只保证“按第一个参数一层层剥”时能算；它离“乘法什么交换律、结合律都自动成立”还差着几节证明的距离。

## 递归为什么一定停

两个函数都通过了 CIC 的结构递减检查：

- `plus` 每次递归，第二个参数从 `S m'` 变成 `m'`，少一层 `S`；
- `mult` 每次递归，第一个参数从 `S n'` 变成 `n'`，少一层 `S`。

自然数的每个具体项都只有有限层 `S`，剥一层少一层，所以你不可能永远递归下去。要是你写

```text
Fixpoint loop (n : nat) : nat :=
  match n with
  | O => O
  | S k => loop (S k)   (* 错误：S k 没有比输入更小 *)
  end.
```

类型检查器会拒绝，因为递归参数没有变小。这不是小气：如果允许这种原地打转的递归，程序就可能永远算不完，而 CIC 还要拿程序当证明；证明检查必须能给出确定答案。

> [!IMPORTANT] 定义等式不是定理
> `plus n O ≡ n`、`plus n (S m) ≡ S (plus n m)`、`mult (S n) m ≡ plus m (mult n m)` 是定义的副产品，靠展开和归约就能用。以后写证明时，`simpl` 就是替你按这些规则展开；别把定义等式和需要归纳证明的命题混为一谈。

## 小试牛刀

1. 一步步展开，算 `plus (S (S O)) (S O)` 归约到什么；每一步选了 `plus` 的哪个分支？
2. 用 `mult` 的方程展开 `mult (S (S O)) (S O)`，再用 `plus` 算到底。
3. `plus O n` 和 `plus n O` 哪一个对变量 `n` 能直接归约到 `n`？为什么另一个不行？这跟 3.3 要证的定理有什么关系？

> [!SUCCESS]- 答案与提示
> 1. `plus (S (S O)) (S O) ≡ S (plus (S (S O)) O)`（第二个参数是 `S O`，选 `S m'` 分支，`m' = O`）`≡ S (S (S O))`（`plus (S (S O)) O` 的第二个参数是 `O`，选 `O` 分支，返回第一个参数 `S (S O)`，外面再套上那层 `S`）。所以归约到 `S (S (S O))`，即 $3$。
> 2. `mult (S (S O)) (S O) ≡ plus (S O) (mult (S O) (S O))`（第一个参数是 `S n'`，`n' = S O`，选 `S n'` 分支）`≡ plus (S O) (plus (S O) (mult O (S O)))`（再选 `S n'` 分支，`n' = O`）`≡ plus (S O) (plus (S O) O)`（`mult O (S O)` 选 `O` 分支，归约到 `O`）`≡ plus (S O) (S O)`（内层 `plus (S O) O` 选 `O` 分支，归约到 `S O`）`≡ S (plus (S O) O) ≡ S (S O)`（选 `S` 分支再选 `O` 分支）。结果是 `S (S O)`，即 $2$。
> 3. `plus n O` 能直接归约到 `n`：第二个参数是 `O`，`plus` 对第二个参数递归，`match` 直接选 `O` 分支返回 `n`。`plus O n` 不行：`n` 是变量，`match n` 不知道它是 `O` 还是 `S k`，归约卡住，不会自动变成 `n`。3.3 要证的正是 `forall n : nat, plus O n = n`（即 $0+n=n$）：因为 `plus O n` 对变量不能直接归约，不能只用 `reflexivity`，必须用归纳法把 `n` 拆成 `O` 和 `S k` 两种情况来证。
