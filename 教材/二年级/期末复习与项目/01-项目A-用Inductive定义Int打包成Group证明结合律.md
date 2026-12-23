# 项目A：用 Inductive 定义 Int，打包成 Group，证明 op 的结合律

项目A是“整数与群”展位。一年级第5单元用有序对和等价类造整数；二年级第9单元已经示范过 CIC 的路子：先用 `Inductive` 造一个没有冗余写法的 `Int`，定义加法和相反数，证明群公理，最后把数据和证明一起装进 `Group` 记录。本项目沿用第9单元的记号，把重点放在“每个分支在证什么”和“结合律的完整分情况策略”上。

## 任务拆解

1. 用 `Inductive` 定义整数类型 `Int`，约定每种整数只有一种规范写法，不制造重复的零。
2. 按符号和大小定义加法 `int_add` 与相反数 `int_neg`。
3. 定义 `Group` 记录，把载体、运算、幺元、逆元以及四条群公理都写成有类型的字段。
4. 证明 `int_add` 的结合律，并按记录字段逐项填出 `ZGroup : Group`。
5. 交出可检查的代码、结合律证明说明，以及“每个分支在证什么”的简短讲解。

## 先让整数没有重复写法

沿用第9单元的规范表示：

```coq
Inductive Int : Set :=
| z   : Int
| pos : nat -> Int   (* pos n 表示 n + 1 *)
| neg : nat -> Int.  (* neg n 表示 -(n + 1) *)
```

$\textcolor{blue}{\mathsf{pos}\ n}$ 表示正整数 $n+1$，$\textcolor{blue}{\mathsf{neg}\ n}$ 表示负整数 $-(n+1)$，`z` 就是 $0$。于是每个整数恰好有一种写法：$0$ 只写 `z`，正整数 $m>0$ 写 `pos (m-1)`，负整数 $-m$ 写 `neg (m-1)`。`pos` 和 `neg` 永远不表示零；三种构造子互不相同，正数/负数内部参数也由构造子单射性唯一确定。证明 `pos m = pos n -> m = n` 只要用构造子单射，不需要再商掉一个等价关系。

> [!WARNING] 别让零有三个名字
> 如果你写成 `z | pos : nat -> Int | neg : nat -> Int`，却允许 `pos 0`、`neg 0` 也代表零，那么 `pos 0` 和 `z` 是两个不同的构造子项。你后面得额外证明它们相等，还要在加法里到处补归一化引理。本项目不替这种重复表示擦屁股。

## 加法与相反数

自然数部分沿用第3单元的 `plus` 与第4单元的 `add`（正文都简写成 $m+n$，下面代码里的 `+` 是这一约定的数学简写）；截断减法 `-` 和布尔比较 `<?` 此前没有在正文中定义，本项目先把它们补出来，不使用未声明的接口：

```coq
(* 截断减法：m - n 在 m < n 时截成 0 *)
Fixpoint sub (m n : nat) : nat :=
  match m, n with
  | O, _ => O
  | S m', O => S m'
  | S m', S n' => sub m' n'
  end.

(* 布尔比较：m <? n 在 m < n 时为 true *)
Fixpoint lt_bool (m n : nat) : bool :=
  match m, n with
  | O, O => false
  | O, S _ => true
  | S _, O => false
  | S m', S n' => lt_bool m' n'
  end.

Notation "m - n" := (sub m n).
Notation "m <? n" := (lt_bool m n).
```

这两个定义都按 `m`（以及 `n`）的构造子做结构递归。它们的基本性质可以写成下面四条引理，均可直接对 `m`、`n` 归纳证明：

```coq
Lemma sub_0_r : forall m : nat, m - O = m.
Lemma sub_0_l : forall n : nat, O - n = O.
Lemma sub_SS  : forall m n : nat, S m - S n = m - n.
Lemma lt_bool_true_iff :
  forall m n : nat, (m <? n) = true <-> m < n.
```

上机时若与标准库的 `-`、`<?` 记号冲突，可改用全名 `sub`、`lt_bool`，或先关闭相应作用域再打开本文记号；`+` 统一使用同一个自然数加法定义（标准库 `Nat.add`、第3单元 `plus` 或第4单元 `add` 在具体数字上归约到同一结果，证明需要结合律/交换律时补相应引理）。加法按符号分支写全，每个混合符号分支再按大小比较拆开：

```coq
Definition int_add (x y : Int) : Int :=
  match x with
  | z => y
  | pos m =>
      match y with
      | z => pos m
      | pos n => pos (S (m + n))
      | neg n =>
          if m <? n then neg (n - S m)
          else if n <? m then pos (m - S n)
          else z
      end
  | neg m =>
      match y with
      | z => neg m
      | pos n =>
          if m <? n then pos (n - S m)
          else if n <? m then neg (m - S n)
          else z
      | neg n => neg (S (m + n))
      end
  end.

Definition int_neg (x : Int) : Int :=
  match x with
  | z => z
  | pos n => neg n
  | neg n => pos n
  end.
```

检查偏移量：`pos m + neg n` 表示 $(m+1)-(n+1)=m-n$。当 $m<n$ 时结果是负数 $-(n-m)$，而 `neg k` 表示 $-(k+1)$，所以 $k=n-m-1=n-S\,m$，写作 `neg (n - S m)`；当 $m>n$ 时结果是 $m-n>0$，所以写 `pos (m - S n)`；$m=n$ 时正好是 `z`。拿 `int_add (pos 0) (neg 1)` 试一试：$1+(-2)=-1$，按 $0<?1$ 走第一分支，得到 `neg (1 - S 0) = neg 0`。写成 `neg (n - m)` 就多负了 $1$。负加正的分支完全对称，只是把 `pos`、`neg` 的角色对调。

## 把群做成记录

```coq
Record Group := {
  carrier : Type;
  op : carrier -> carrier -> carrier;
  e : carrier;
  assoc : forall x y z : carrier,
    op (op x y) z = op x (op y z);
  left_id : forall x : carrier, op e x = x;
  right_id : forall x : carrier, op x e = x;
  inv : carrier -> carrier;
  left_inv : forall x : carrier, op (inv x) x = e;
  right_inv : forall x : carrier, op x (inv x) = e
}.
```

字段 `assoc` 的类型就是结合律的陈述，不是注释，也不是返回 `bool` 的函数。`left_inv` 与 `right_inv` 的左右顺序也别写反：非交换群里这两条不是同一句话。把 `right_inv` 写成 `forall x : carrier, op x (inv x)` 而漏掉 `= e` 时，类型检查器会拒绝（把数据项当成了命题）；若照抄上一行写成 `forall x : carrier, op (inv x) x = e`，这个命题本身类型合法，但它陈述的是左逆律，不再是右逆律——填 `ZGroup` 时若把 `int_right_inv` 填进去会类型不匹配，若把 `int_left_inv` 填进去则会悄悄换成另一条公理。所以左右两个字段和对应证明都要各自核对。需要证明的引理（证明完成后正好填入记录）是：

- `int_add_zero_l : forall x : Int, int_add z x = x`；
- `int_add_zero_r : forall x : Int, int_add x z = x`；
- `int_left_inv : forall x : Int, int_add (int_neg x) x = z`；
- `int_right_inv : forall x : Int, int_add x (int_neg x) = z`；
- $\textcolor{red}{\mathsf{int\_add\_assoc}:\forall x\,y\,z:\mathsf{Int},\ \mathsf{int\_add}\,(\mathsf{int\_add}\,x\,y)\,z=\mathsf{int\_add}\,x\,(\mathsf{int\_add}\,y\,z)}$。

## 结合律的证明策略

对 `x, y, z` 的构造子分情况，一共 $3^3=27$ 类；含 `z` 的类由 `int_add` 的定义直接归约，比如 `int_add z x` 一步就是 `x`，`int_add x z` 对 `x` 分三种构造子后也各自归约回 `x`。全是 `pos` 或全是 `neg` 时，把 `pos`、`neg` 的参数摊开，目标化为自然数加法的结合律（以及它的交换律，如果你一并证了），调用 `Nat` 的标准引理即可。

真正费劲的是混合符号分支：`int_add` 里有 `if m <? n` 和 `if n <? m` 两层布尔判断，必须对这两个判断继续分情况。每个分支先用 `<?` 的比较引理（上面列出的 `lt_bool_true_iff` 及其否定形式）把布尔等式换成 $m<n$、$n<m$、$m=n$ 这类自然数关系，再用截断减法 `sub` 的引理整理参数。常用的自然数引理包括：

$$
\begin{aligned}
(a+b)+c &= a+(b+c),\qquad a+b=b+a,\\
a\le b &\implies a+(b-a)=b,\qquad (b-a)+a=b,\\
(a-b)-c &= a-(b+c)\quad(\text{在相应不等式下}).
\end{aligned}
$$

$\textcolor{red}{n-S\,m}$ 里的减法在自然数上会在 $0$ 处截断；只有拿着 $m<n$ 的前提，它才表示正确的正差值 $n-m-1$。把比较结果都暴露出来后，剩下的多是线性算术目标，可交给 `lia` 一类算术过程收尾；但“交给 `lia`”不等于不写理由，比较引理和分支条件得先摆对。完整脚本可以先对 `x, y, z` 分情况，再对每次出现的两个布尔比较逐一 `destruct` 并保留分支条件，最后才让算术过程统一处理同形的目标；前提是每个分支都没有漏掉比较结果、没有把截断减法当成普通整数减法。

$\textcolor{green}{\mathsf{int\_add\_assoc}}$ 证完后，打包只剩一行记录构造：

```coq
Definition ZGroup : Group := {|
  carrier := Int;
  op := int_add;
  e := z;
  assoc := int_add_assoc;
  left_id := int_add_zero_l;
  right_id := int_add_zero_r;
  inv := int_neg;
  left_inv := int_left_inv;
  right_inv := int_right_inv
|}.
```

$\textcolor{red}{\text{宇宙层级}}$ 也要交对。本教材的简化记账是：`Int : Set` 属于小数据层；`Group` 的 `carrier : Type` 要的是类型层的载体，所以把 `Int` 填进 `carrier` 时按规则提升到 `Type` 层；若把 `carrier` 所住的类型层记作 $\mathsf{Type}_i$，那么 `Group` 自己住在再高一层的 $\mathsf{Type}_{i+1}$。`assoc` 等证明字段的类型在 `Prop` 里，不会再把 `Group` 往上顶。`Group` 不能声明成 `Set` 再声称能装任意 `Type` 载体；遇到底层报宇宙不一致，应补宇宙参数或让定义对宇宙多态，不能靠关闭检查开关。

```mermaid
flowchart TD
    A["Int：z、pos n、neg n"] --> B["int_add 与 int_neg：按符号，再按 m <? n 分支"]
    B --> C["nat 引理：同号化到加法结合律，异号化到截断减法与线性算术"]
    C --> D["int_add_assoc：分情况收尾"]
    A --> E["Record Group：carrier、op、e、inv 与公理字段"]
    D --> F["ZGroup : Group"]
    E --> F
```

## 交付清单与评分

- [ ] `Int` 的定义没有重复表示，`z`、`pos`、`neg` 三种构造子互斥，并说明了 `pos n`、`neg n` 的含义；
- [ ] `int_add` 的零分支、同号分支、两个异号分支里的两层 `<?` 判断都写全，没有漏掉相等情形；
- [ ] `Group` 字段类型正确，`assoc` 真的是三元结合律，`left_inv`/`right_inv` 没写反；
- [ ] `ZGroup` 每个字段都填了对应引理，引理全部有证明，没有 `Admitted`、`admit` 或未声明公理；
- [ ] 讲解里点出了异号抵消的偏移量、比较引理和宇宙约束。

| 评分项 | 分值 | 达标样子 |
| --- | --- | --- |
| `Int` 规范表示 | 15 | 三种构造子含义清楚，无重复零；能说明构造子单射/互斥 |
| `int_add` 与 `int_neg` | 20 | 同号、异号、零分支全对，偏移量正确 |
| `Group` 记录与打包 | 20 | 字段类型正确，`ZGroup` 每个字段有对应证明 |
| 结合律证明 | 30 | 分情况完整，比较引理和自然数引理用得对，分支无漏洞 |
| 宇宙与规范性 | 15 | 宇宙约束讲清，无未声明公理，说明能让人复核 |

常见扣分点很集中：用了重复表示的整数；异号相消忘记减一；把 `assoc` 写成只收两个变量或返回布尔值；只证了同号分支就把异号分支丢给“同理”；以及把 `Group` 和 `carrier` 放在同一宇宙层。
