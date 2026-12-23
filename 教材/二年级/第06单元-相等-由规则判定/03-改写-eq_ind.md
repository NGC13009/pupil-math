# 6.3 改写：eq_ind 就是“把相等用在证明里”的归纳原理

上一节我们知道，$t \equiv u$ 时，`eq_refl` 可以直接证明 $t = u$。可要是手里只有一个假设 $\textcolor{blue}{H : x = y}$，事情就不一样了：类型检查器不知道 $x$ 和 $y$ 能算成同一个项，它只看见一个叫 $H$ 的证明。

那 $H$ 能干什么？它能当一张“改名许可证”：如果某个性质对 $x$ 成立，那么沿着 $x = y$，同一个性质对 $y$ 也成立。把这件事写成正经的消去规则，就是 `eq` 的归纳原理。

## eq_ind 的类型

$\textcolor{blue}{eq\_ind}$ 是 Coq 为 `eq` 自动生成的归纳原理，它的类型是：

```coq
eq_ind
  : forall (A : Type) (x : A) (P : A -> Prop),
      P x -> forall y : A, x = y -> P y
```

用文字读：

> 给定类型 $A$、起点 $x : A$、性质 $P : A \to Prop$，再给定 $\textcolor{blue}{P\ x}$ 的一个证明，那么对任意 $y : A$，只要再给出 $\textcolor{red}{x = y}$ 的证明，就能得到 $\textcolor{green}{P\ y}$ 的证明。

把参数依次喂进去，得到的项

$$
\textcolor{green}{eq\_ind\ A\ x\ P\ p\ y\ H} : P\ y
$$

干的事情叫 **transport**（搬运）：把 $p : P\ x$ 沿着 $H : x = y$ 从 $x$ 搬到 $y$。为什么这算归纳原理？因为 `eq` 只有一个构造子 `eq_refl`，归纳时只有一种情形：$y$ 就是 $x$，$H$ 就是自反证明，此时需要交出的正是 $P\ x$。系统把这个唯一情形封装好，就得到了上面那条从 $x$ 到任意 $y$ 的规则。

还有两个细节值得盯一眼。第一，`eq_ind` 不是额外公理，而是 `eq` 的消去规则：就像 3.2 的 `nat_ind` 来自 `nat` 的构造子，`eq_ind` 来自 `eq` 唯一的构造子 `eq_refl`。第二，性质 $P$ 只依赖终点 $y$，不能偷看证明 $H$ 本身；它只允许你把已经到手的 $P\ x$ 沿 $x=y$ 搬过去，不提供“既然 $x=y$，那所有性质都自动成立”这种空手套白狼。

请注意它没有偷懒：要得到 $P\ y$，必须交出两样东西——$P\ x$ 的证明和 $x = y$ 的证明。$\textcolor{red}{空着手不能把性质乱搬}$。

## 从 eq_ind 到 rewrite

Coq 的 `rewrite` 策略，本质上就是替你调用 `eq_ind`。看一个类型正确的例子：

```coq
Theorem zero_add_congr : forall n m : nat,
    n = m -> 0 + n = 0 + m.
Proof.
  intros n m H.
  rewrite H.
  exact (eq_refl (0 + m)).
Qed.
```

目标原本是 $0+n = 0+m$，假设 $\textcolor{blue}{H : n = m}$。`rewrite H` 把目标里的 $n$ 换成 $m$，目标变成 $0+m = 0+m$，于是自反证明收工。

要是想把“策略”翻成“项”，同一个证明可以写成：

```coq
Definition zero_add_congr_term (n m : nat) (H : n = m)
    : 0 + n = 0 + m :=
  @eq_ind nat n (fun y => 0 + n = 0 + y)
          (eq_refl (0 + n)) m H.
```

这里性质取 $P(y) :\equiv (0+n = 0+y)$，$P(n)$ 的证明是 `eq_refl (0+n)`，终点是 $m$，许可证是 $H$，正好吐出 $P(m)$。两个版本做的是同一件事，只是一个让策略找参数，一个把参数一行行写全。

## 对称性与传递性

用 `eq_ind` 可以证明相等是等价关系。先证对称：

```coq
Definition eq_sym (A : Type) (x y : A) (H : x = y) : y = x :=
  @eq_ind A x (fun z => z = x) (eq_refl x) y H.
```

性质取 $P(z) :\equiv (z = x)$。在起点 $x$ 处，$P(x)$ 就是 $x=x$，由 `eq_refl x` 提供；沿 $H : x=y$ 搬到 $y$，得到 $y=x$。

再证传递：

```coq
Definition eq_trans (A : Type) (x y z : A)
    (Hxy : x = y) (Hyz : y = z) : x = z :=
  @eq_ind A y (fun w => x = w) Hxy z Hyz.
```

性质取 $P(w) :\equiv (x = w)$。起点 $y$ 处，$P(y)$ 是 $x=y$，正好是 $H_{xy}$；沿 $H_{yz} : y=z$ 搬到 $z$，得到 $x=z$。

顺便，自反性由 `eq_refl` 直接提供，对称性和传递性就是上面两个项；三者凑齐，说明命题相等在命题层面是个等价关系。但别把这件事和定义相等混在一起：`eq_sym x y H` 的结果类型是 $y=x$，要得到它得用 `eq_ind`，类型检查器不会因为“相等应该对称”，就自动把 $x=y$ 的证明当成 $y=x$ 的证明。

在 Coq 里也可以直接对 $H$ 做模式匹配，例如 `match H with eq_refl => ... end`，效果相同；写模式匹配时，返回类型依赖 $y$ 和 $H$，必要时得把 `in` 和 `return` 标注写清楚，否则类型检查器不知道你要证的是哪一个结论。初学阶段，记住 `eq_ind` 的类型比死背参数顺序可靠。

> [!WARNING] 参数顺序别硬背
> 不同 Coq 版本、不同隐式参数设置下，`Check eq_ind` 的打印形式可能略有差异。教学以类型
> `forall (A : Type) (x : A) (P : A -> Prop), P x -> forall y : A, x = y -> P y`
> 为准；写项时用 `@eq_ind` 把所有参数显式写出，或让 `rewrite` 替你调用。考试不会考“第四个参数叫什么”，但会考你有没有把 $P$ 和证明交对。

```mermaid
flowchart LR
    A["p : P x"] --> C["eq_ind A x P p y H"]
    B["H : x = y"] --> C
    C -->|"沿相等搬运"| D["P y"]
    E["rewrite H"] -->|"策略内部调用这类消去"| C
    style B fill:#dcfce7,stroke:#16a34a
    style C fill:#dbeafe,stroke:#2563eb
    style D fill:#fef3c7,stroke:#d97706
```

## 小试牛刀

1. 用 `eq_ind` 写出 `eq_congr_S : forall n m : nat, n = m -> S n = S m`，并说明你选的性质 $P$ 是什么。
2. 用 `rewrite` 证明：`forall n m : nat, n = m -> n + 0 = m + 0`。这里两边的 `+ 0` 位置相同，把假设代进去就能让两边变成同一个项，不需要先证明 `n + 0 = n`。
3. 为什么 `eq_ind` 必须先给 $P\ x$ 的证明，不能只给 $x=y$ 就直接得到 $P\ y$？用“空着手不能乱搬”这句话解释给同桌听。

> [!SUCCESS]- 答案与提示
> 1. 证明项：
>
>    ```coq
>    Definition eq_congr_S (n m : nat) (H : n = m) : S n = S m :=
>      @eq_ind nat n (fun y => S n = S y) (eq_refl (S n)) m H.
>    ```
>
>    取性质 $P(y) := (S\ n = S\ y)$。在起点 $n$ 处，$P(n)$ 就是 $S n = S n$，由 `eq_refl (S n)` 提供；沿 $H : n = m$ 搬到 $m$，得到 $P(m)$，即 $S n = S m$。
> 2. 证明：
>
>    ```coq
>    Theorem plus_zero_congr : forall n m : nat, n = m -> n + 0 = m + 0.
>    Proof.
>      intros n m H.
>      rewrite H.
>      exact (eq_refl (m + 0)).
>    Qed.
>    ```
>
>    `rewrite H` 把目标里的 $n$ 换成 $m$，目标变成 $m + 0 = m + 0$，再由 `eq_refl (m + 0)` 收工；不需要先证 $n+0=n$。
> 3. $x = y$ 只是一张“允许把性质从 $x$ 搬到 $y$”的许可证，它本身不包含任何关于 $P$ 的证明；`eq_ind` 的归纳情形只有 $y$ 就是 $x$、证明是 `eq_refl` 这一种，这时必须交出的正是 $P\ x$ 的证明。所以手里必须先有 $p : P\ x$，才能沿 $x = y$ 把它搬到 $P\ y$；空着手没有东西可搬。

下一节，我们拿 `eq_ind` 去碰一个更麻烦的问题：两个函数处处输出相等，能不能直接说它们相等？
