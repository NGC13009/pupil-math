# 9.5 练习：给 Group 写一个 identity 字段的类型，要求它同时装下左右单位律的证明

这一节先分清两件容易混在一起的事，再动手改 `Group` 的记录字段。读完你会发现，所谓“把两条单位律装进一个字段”，考的不是打字速度，而是你知不知道一对证据和“二选一”的区别。

## 先分清：有一个元素，和它是单位元

在 9.2 的 `Group` 里，`e : carrier` 只是一个数据字段：它说“我们挑了一个元素，名字叫 `e`”。它没有说这个 `e` 对别人做了什么。真正说“`e` 是单位元”的是两条命题：

$$
\textcolor{blue}{L}\ :=\ \forall x:\mathrm{carrier},\ \mathrm{op}\,e\,x=x,
\qquad
\textcolor{blue}{R}\ :=\ \forall x:\mathrm{carrier},\ \mathrm{op}\,x\,e=x.
$$

$L$ 叫左单位律，$R$ 叫右单位律。哪怕载体不是空集、`e` 也选好了，$L$ 和 $R$ 仍可能是假命题；所以它们必须以证明字段的身份出现，不能靠 `e : carrier` 混过去。也不能把“单位元存在”和“左右单位律”混为一谈：前者只是从载体里指出一个候选者（或者断言存在某个候选者），后者才是关于这个候选者和运算的规律。

## 主任务：把两条单位律装进一个 identity 字段

现在假设我们要把 9.2 的 `Group` 改写成只留一个 `identity` 字段来装这两条证明。先约定一个配对记号：对类型 $A,B$，写 $A * B$ 表示“把一份 $A$ 证据和一份 $B$ 证据配成一对”的类型；构造子是 `pair : A -> B -> A * B`，投影是 `fst : A * B -> A` 和 `snd : A * B -> B`。它只是把两份证据放进同一个盒子，不是析取，也不是算术乘法。若你更习惯第5单元的合取 `∧`，下面把 `*` 全换成 `∧`、把 `fst/snd` 换成对 `conj` 的左右拆包：作为“要求两份证明”的证明义务，二者相同；但 `*` 是数据层积类型，`∧` 是命题层合取，所在排序和抽取性质不同，这笔层级账正是第 4 题要算的。

于是 `identity` 字段的类型可以写成：

```coq
(* 约定：A * B 表示一对证据；fst 取左，snd 取右 *)
identity : (forall x : carrier, op e x = x)
         * (forall x : carrier, op x e = x)
```

用上面的缩写，就是 $\textcolor{red}{\mathrm{identity}:L*R}$。这个字段要求填进一对证明：左边一份证明证明 $L$，右边一份证明证明 $R$。给定任意一个记录值 `G : Group`，我们都能把两条单位律分别取出来：

```coq
Definition left_id_from_identity (G : Group) :
  forall x : carrier G, op G (e G) x = x :=
  fst (identity G).

Definition right_id_from_identity (G : Group) :
  forall x : carrier G, op G x (e G) = x :=
  snd (identity G).
```

$\textcolor{green}{\mathrm{fst}\,(\mathrm{identity}\,G)}$ 的类型就是 `forall x, op G (e G) x = x`；`snd (identity G)` 的类型是 `forall x, op G x (e G) = x`。从任意一对证据 `p : L * R` 出发，`fst p` 给出左单位律，`snd p` 给出右单位律；反过来说，只要你手里同时有 `hL : L` 和 `hR : R`，`pair hL hR` 就住进 `L * R`。所以这个字段类型“同时接受”两条证明：任何一对合法证明都能填进来，填进来以后两个方向都还在，谁也没有被丢掉。

> [!IMPORTANT] “同时接受”不是“只接受一个证明”
> 如果写成 $L\lor R$，一个居民要么是 `or_introl hL`，要么是 `or_intror hR`，你只能确定其中一边成立，拆不出另一边；如果写成 $L\to R$，那是一条推导而不是两份证据。要求两条单位律都成立，字段类型里就必须同时留着 $L$ 和 $R$ 的位置。

如果不想用 `*`，也可以把两条证明装进一个子记录：

```coq
Record IdentityLaws (A : Type) (op : A -> A -> A) (e : A) : Prop :=
  { left_identity : forall x : A, op e x = x
  ; right_identity : forall x : A, op x e = x }.
```

然后用 `identity : IdentityLaws carrier op e`。给定 `identity G`，投影 `left_identity (identity G)` 和 `right_identity (identity G)` 同样能把两份证明取回；子记录放在 `Prop` 里时，它整体是一条命题而不是 `Type` 里的数据。这里也埋着一个层级提醒：在某些具体记法里，`*` 是数据层的积类型，而 `∧` 与 `Prop` 里的子记录留在命题层；本练习先按“一对证据”读，层级差别正好是第 4 题要算的账。

```mermaid
flowchart TD
    E["e : carrier：选好的元素"] --> L["L：左单位律 forall x, op e x = x"]
    E --> R["R：右单位律 forall x, op x e = x"]
    L --> P["identity : L * R"]
    R --> P
    P -->|"fst"| L2["取回左单位律"]
    P -->|"snd"| R2["取回右单位律"]
    X["L ∨ R：只知道一边"] --> Y["拆不出另一边：不合格"]
```

## 小试牛刀：四道练习

下面的练习会用到 9.2 补出的存在命题 `exists`（归纳族 `ex`，构造子 `ex_intro`）；`exists!` 按第 2 题答案展开为通常缩写。

1. **逆元字段的类型。** 假设记录里已经有 `inv : carrier -> carrier`。仿照上面的 `identity`，写一个 `inverse` 字段的类型，要求它同时包含左右逆律；再写出从任意记录 `G` 的 `inverse G` 中拆出两条逆律的函数或投影，标明它们的类型和定义。然后改写一个不用 `inv` 函数、只用两条存在命题的版本：对每个 `x`，分别要求 `exists y : carrier, op y x = e` 和 `exists y : carrier, op x y = e`，比较两者对“同一个逆元”的要求有什么不同。提示：`left_inv` 谈 `op (inv x) x = e`，`right_inv` 谈 `op x (inv x) = e`；用 `exists` 时，左右两条各自给出的 `y` 未必一开始就是同一个，需要额外说明它们为什么可以对上。
2. **`exists!` 能不能用类型表达？** 有同学提议：“不要 `e` 字段了，写一个字段 `identity_exists : exists! e : carrier, L(e) ∧ R(e)` 不就行了？”这里 $L(e)$、$R(e)$ 是把上面两条命题里的固定 `e` 换成量词变量。请回答：(a) 把 `exists!` 展开成只用 `exists`、`∧`、`=` 的公式；(b) 展开后的公式能不能作为类型/命题写出来？它住在 `Prop` 还是数据层？(c) 如果把它当 `Group` 的字段，`e` 还能不能作为可计算的数据字段被投影出来？和“先有 `e : carrier`，再要求 `identity` 对固定 `e` 成立”相比，各自保留了什么证据？提示：`exists` 是 9.2 给出的归纳命题族，`exists!` 不是新的类型构造子；若要让 witness 作为数据保留，通常会使用 Sigma 类型（依赖对），那会住在 `Type` 层（随载体而定，而不是 `Prop`）。
3. **封闭律为什么不需要字段？** 取 `carrier := nat`、`op := fun x y => x + y`、`e := 0`，逐字段说明为什么记录里没有 `closure` 字段，`op x y` 也不会“漏出载体”。再取“奇数集合”做载体、用普通自然数加法，指出在 CIC 里是哪个字段的类型检查会失败；若改用带证明的子类型，封闭性的证明义务去了哪里？提示：看 `op` 的返回类型；类型约束和证明义务不是一回事。
4. **把 Prop 字段改成 Set 字段会怎样？** 有同学想把 `assoc` 从 `Prop` 字段改成 `Set` 字段，好让程序能“算”结合律证据。请分三层回答：(a) 能不能把原来的类型 `forall x y z : carrier, op (op x y) z = op x (op y z)` 直接标成 `Set`？(b) 如果要让它的证据真的成为 `Set` 层的数据，需要换掉什么（例如换用 `Set` 值的等式/证据类型）？只把 `Prop` 证明包进记录或 `sig` 够不够？(c) 这样做以后，证据在模式匹配、计算、抽取和 `Group` 宇宙层级上分别会有什么变化？提示：排序是由字段的类型决定的，不是贴在字段名上的标签；第6单元的 `eq` 住在 `Prop`，`Group` 的宇宙主要由 `carrier : Type` 决定。

> [!SUCCESS]- 答案与提示
> 1. 逆元字段写成 `inverse : (forall x : carrier, op (inv x) x = e) * (forall x : carrier, op x (inv x) = e)`。从 `G` 取回：`Definition left_inv_from_inverse (G : Group) : forall x : carrier G, op G (inv G x) x = e G := fst (inverse G).`，`Definition right_inv_from_inverse (G : Group) : forall x : carrier G, op G x (inv G x) = e G := snd (inverse G).`。若改用两条存在命题 `forall x, exists y, op y x = e` 与 `forall x, exists y, op x y = e`：每条各自给出见证 $y_L(x)$、$y_R(x)$，未必一开始是同一个；需额外证明左逆等于右逆，例如 $y_L = op\,y_L\,e = op\,y_L\,(op\,x\,y_R) = op\,(op\,y_L\,x)\,y_R = op\,e\,y_R = y_R$（用结合律与单位律），才能说明有同一个逆元；而且 `exists` 住在 `Prop` 里，不像 `inv : carrier -> carrier` 那样直接给出可计算的逆元函数。
> 2. （a）`exists! e : carrier, L(e) ∧ R(e)` 展开为 `exists e : carrier, (L(e) ∧ R(e)) ∧ forall e' : carrier, (L(e') ∧ R(e')) -> e' = e`，即存在一个满足条件的见证，且任意两个满足条件的见证相等。（b）能作为类型/命题写出：它只用 `exists`、`∧`、`=` 构造，住在 `Prop`（`exists!` 只是记号，不是新的类型构造子）。（c）若把它当 `Group` 的字段，`e` 只藏在 `Prop` 的存在证明里，CIC 一般不允许从 `Prop` 的存在证明消去到 `Type` 取出见证（`ex_intro` 带有来自 `A` 的见证参数，不是单构造子可大消去情形），所以 `e` 不能作为可计算的数据字段投影出来；若要让见证作为数据保留，通常用 Sigma 类型 `{ e : carrier | L(e) ∧ R(e) ∧ ... }`（住在 `Type` 层，而不是 `Prop`）。对比：“先有 `e : carrier`，再要求 `identity` 对固定 `e` 成立”保留 `e` 为可投影的数据字段以及针对这个 `e` 的 `L(e)`、`R(e)` 两份证明；`exists!` 版本保留存在性与唯一性证明，但把见证藏进了 `Prop`，没有指定可计算的数据字段 `e`。
> 3. 取 `carrier := nat`、`op := fun x y => x + y`、`e := 0`：`op` 的类型是 `nat -> nat -> nat`，即 `carrier -> carrier -> carrier`，所以对任意 `x y : carrier`，`op x y : carrier` 自动成立，结果不可能漏出载体，不需要 `closure` 字段。取奇数做载体、用普通自然数加法：`op` 字段要求 `Odd -> Odd -> Odd`，而普通加法是 `nat -> nat -> nat`，类型检查在 `op` 字段就失败；而且奇数加奇数是偶数，即使先把奇数做成带证明的子类型 `{ n : nat | Odd n }`，封闭性证明义务会转移到构造 `op x y` 时的证明分量上——需要证明 `Odd (x + y)`，对普通加法这是假的，所以仍需换运算或无法填充。
> 4. （a）不能：`forall x y z : carrier, op (op x y) z = op x (op y z)` 里的 `=` 是第 6 单元的命题相等 `eq`，结果在 `Prop`，全称量化后仍在 `Prop`；字段住在哪一层由字段的类型决定，不能直接把同一类型标成 `Set`。（b）要让 `assoc` 成为可计算的数据，必须换掉证据类型本身：例如改用 `Set`/`Type` 中的判定证据（布尔判定值加上相应的正确性说明），或自定义一个住在 `Set` 的证据归纳类型，再证明它与真正的结合律相符。仅仅把 `Prop` 证明 `p : x = y` 塞进一个 `Set` 记录或 `sig` 的字段并不够：该字段的类型仍是 `Prop`，抽取时仍会被擦除（`sig` 抽取后只保留 witness）。虽然 `eq` 本身是单构造子 `Prop`、可以通过 `eq_rect` 做单构造子消去，但 `assoc` 是一个全称量化命题，不能靠一次 `eq_rect` 或简单包装就变成 `Set` 中的可计算证据；要让 `assoc` 证据作为相关数据参与计算和抽取，仍须换掉证据类型本身。（c）只有真正换成 `Set`/`Type` 证据类型后，`assoc` 证据才能被模式匹配、参与计算，并在抽取程序时保留下来；`Group` 的宇宙层级主要由 `carrier : Type` 决定，证明字段本来就住在较低层，换成 `Set` 数据通常不会再把 `Group` 抬高，但字段性质已从可擦除的证明变成携带数据。
