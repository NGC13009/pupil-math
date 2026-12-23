# 3.2 归纳原理：nat_ind 就是数学归纳法的类型化版本

一年级讲数学归纳法，像是推多米诺骨牌：第一张倒了，每一张倒了会撞倒下一张，于是整排全倒。到了 CIC，同一件事不再只是一条证明策略，它变成了一个**有类型的对象**，名字叫 `nat_ind`。你可以把它当成“归纳法机器”：输入地基和递推，吐出一个对所有自然数都成立的证明。

## nat_ind 长什么类型

对任意性质 $P:\texttt{nat}\to\texttt{Prop}$，`nat_ind` 的类型是（下面是类型签名的教学排版，不是一条直接执行的命令；实际可用 `Check nat_ind.` 查看）：

```coq
nat_ind
  : forall P : nat -> Prop,
      P O ->
      (forall n : nat, P n -> P (S n)) ->
      forall n : nat, P n.
```

用数学式子写：

$$
\textcolor{blue}{\texttt{nat\_ind}}:
\forall P:\texttt{nat}\to\texttt{Prop},\
\textcolor{green}{P\,O}\to
\textcolor{red}{(\forall n:\texttt{nat},\ P\,n\to P\,(S\,n))}\to
\forall n:\texttt{nat},\ P\,n.
$$

一样一样对：

- `P : nat -> Prop`：给每个自然数 $n$ 指定一个命题 $P(n)$，比如 $P(n)$ 可以是“$0+n=n$”；
- `P O`：地基，零满足 $P$ 的证明；
- `forall n, P n -> P (S n)`：递推，任取 $n:\texttt{nat}$，只要手里有 $P(n)$ 的证明（这叫**归纳假设**），就能交出 $P(S n)$ 的证明；
- `forall n, P n`：结论，一个函数，喂它任意自然数 $n$，吐出一个 $P(n)$ 的证明。

所以“用归纳法证明 $\forall n,P(n)$”在类型论里的准确意思是：构造一个项

$$
\texttt{nat\_ind}\;P\;h_0\;h_S : \forall n:\texttt{nat},\ P\,n,
$$

其中 $h_0:P\,O$，$h_S:\forall n,P\,n\to P(S\,n)$。用推理规则写就是：

$$
\frac{
\textcolor{blue}{P\,O}\qquad
\textcolor{red}{\forall n:\texttt{nat}\,(P\,n\to P\,(S\,n))}
}{
\textcolor{green}{\forall n:\texttt{nat}\,P\,n}
}
\qquad\text{（用 \texttt{nat\_ind}）}.
$$

## 它算起来是什么样

`nat_ind` 不是摆着好看的公理，它有自己的计算规则：

$$
\begin{aligned}
\texttt{nat\_ind}\;P\;h_0\;h_S\;O &\equiv h_0,\\
\texttt{nat\_ind}\;P\;h_0\;h_S\;(S\,n) &\equiv h_S\;n\;(\texttt{nat\_ind}\;P\;h_0\;h_S\;n).
\end{aligned}
$$

翻成大白话：机器碰到零，直接交还地基证明 $h_0$；碰到后继 $S n$，先把“$n$ 的证明”递归算出来，再交给递推步骤 $h_S$。这正好对应归纳证明里的两步：地基一步，递推一步。3.3 写证明脚本时，`induction n` 就是在调用这台机器。

## 数据版本和证明版本

`nat_ind` 是 `P : nat -> Prop` 的版本，产出的是证明。归纳类型还有**数据版**的消去子，常写作 `nat_rect`（同样是类型签名展示）：

```coq
nat_rect
  : forall P : nat -> Type,
      P O ->
      (forall n : nat, P n -> P (S n)) ->
      forall n : nat, P n.
```

它和 `nat_ind` 的形状一模一样，区别在 $P$ 的取值范围：`P : nat -> Type` 可以返回各种数据类型；如果限制到 `P : nat -> Set`，返回值住在 `Set` 层，就是通常的纯数据版本。比如 $P(n)$ 可以是一个“长度为 $n$ 的向量类型”（第 4 单元会见到），或者简单地是常数类型 `nat`；递归算出来的项能被继续计算、拿去做程序的一部分。`nat_ind` 只关心命题层面的证明：在 Coq 里，一般 `Prop` 命题的证明受大消去限制，不能消去到 `Set`/`Type` 当作可计算数据，只能消去到 `Prop`；能消去到 `Set`/`Type` 的只是空类型或单构造子等 singleton elimination 例外（例如 `False_rect`、`eq_rect`，第 5 单元细讲）。

把 $P$ 选成常值族 $P(n):=A$（其中 $A:\texttt{Type}$），`nat_rect` 就变成普通的非依赖递归子：

$$
\texttt{nat\_rect}\;(\lambda \_:\texttt{nat}.\,A)
:\ A\to(\texttt{nat}\to A\to A)\to\texttt{nat}\to A.
$$

看这个类型像不像“初始值 + 每一步怎么由前一步算下一步 + 一个自然数，得到结果”？我们上一节的 `plus` 就能这样写出来：固定 $n$，把它看成第二个参数 $m$ 的函数，初始值是 $n$，每一步把上一个结果套一层 `S`：

$$
\texttt{plus}\;n\;m
\equiv
\texttt{nat\_rect}\;(\lambda \_:\texttt{nat}.\,\texttt{nat})\;
n\;(\lambda \_\,r.\,S\,r)\;m.
$$

所以递归函数和归纳证明不是两套相反的东西，它们是同一个 `nat` 消去规则的两个用法：返回数据就是递归计算，返回证明就是数学归纳法。

## 为什么不是额外公理

关键在最后一句：`nat_ind` 不是等你定义完 `nat` 再从外面搬来的一条新公理，它是 `nat` 这个归纳类型的**消去规则**。第 2 单元说过，归纳类型声明同时给出构造子、无混淆规则和消去规则；`nat_ind` 就是最后那项的命题版本。它和构造子规则是配套的：有了 `O`、`S` 和“只有构造子造得出”，才能有“对零成立、对后继保持，就对所有自然数成立”。

一年级的 P5 说：包含 $0$ 且对后继封闭的集合只能是全集。二年级没有先摆好一个集合 $\mathbb N$ 再谈子集，而是用类型论的方式把它写成：对任意谓词 $P:\texttt{nat}\to\texttt{Prop}$，给出 $P(O)$ 和 $\forall n\,(P n\to P(S n))$，就得到 $\forall n\,P n$。两边的证明论形状一样，地基不同：一年级靠最小归纳集，二年级靠归纳类型的消去规则。

```mermaid
flowchart TD
    P["选定性质 P : nat -> Prop"] --> B["地基：给出 P O 的证明"]
    P --> S["递推：给出 forall n, P n -> P (S n) 的证明"]
    B --> I["把两份证明交给 nat_ind"]
    S --> I
    I --> R["得到 forall n : nat, P n 的证明"]
    style R fill:#dcfce7,stroke:#16a34a
```

> [!NOTE] 两个版本别混用
> 证命题用 `nat_ind`（$P$ 返回 `Prop`），造数据用 `nat_rect`（$P$ 返回 `Type`/`Set`）。类型写成 `P : nat -> Prop` 时，返回的是证明，不是可以拿来算的数字；这不是“证明版本更强或更弱”，而是两个不同目标。

## 小试牛刀

1. 若想用 `nat_ind` 证明“对所有 $n$，$0+n=n$”，性质 $P$ 应该取什么？地基 $h_0$ 和递推 $h_S$ 的类型分别是什么？
2. 把 `nat_ind` 的类型抄一遍，然后回答：如果只给出 $P(O)$ 和 $\forall n\,(P n\to P(S n))$，交出的结论里有没有“$n$ 是某个固定数”的限制？
3. 用一句话向同学解释：为什么 `nat_ind` 不是额外公理，而是 `nat` 的消去规则？

> [!SUCCESS]- 答案与提示
> 1. 取 $P(n):=\texttt{plus }O\,n=n$（即 $0+n=n$）。地基 $h_0:P\,O$，即 `plus O O = O` 的证明；递推 $h_S:\forall n:\texttt{nat},\ P\,n\to P\,(S\,n)$，即 $\forall n:\texttt{nat},\ (\texttt{plus }O\,n=n)\to(\texttt{plus }O\,(S\,n)=S\,n)$。
> 2. `nat_ind : forall P : nat -> Prop, P O -> (forall n : nat, P n -> P (S n)) -> forall n : nat, P n`。没有限制：结论是 `forall n : nat, P n`，对每一个自然数 $n$ 都成立，不是只对某个固定数成立。
> 3. `nat_ind` 是归纳类型 `nat` 声明时自带的消去规则，和构造子规则配套，来自“只有 `O` 和 `S` 造得出”的最小性；它不是定义完 `nat` 后再从外面加的公理。它的计算规则也说明这一点：碰到 `O` 返回 $h_0$，碰到 `S n` 返回 $h_S\,n\,(\texttt{nat\_ind}\,P\,h_0\,h_S\,n)$。
