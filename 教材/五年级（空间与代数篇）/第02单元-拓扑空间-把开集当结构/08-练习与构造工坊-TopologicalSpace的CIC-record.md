# 2.8 练习与构造工坊：TopologicalSpace 的 CIC record

小朋友，第 2 单元到这里已经逛完了：我们从开集公理出发，认识了基、连续、子空间、积、商、序列、网、滤子、分离公理，还参观了一整座例子馆。这一节做两件事：

1. **综合练习**：把整单元的概念、证明和反例混在一起练一遍；
2. **构造工坊**：把“拓扑空间”写成 CIC 里的 `Record`，并在它上面定义闭集、闭包、邻域和连续，最后清点宇宙、`Prop` 与排中律的注意事项。

> [!NOTE] 关于代码
> 下面的 Coq/CIC 片段是**教学伪代码**，用来把数学定义翻译成类型论语言，不声称在具体版本的 Coq 上逐字编译通过；真正上机时还要处理隐式参数、宇宙多态、记号与标准库。

## 小试牛刀 A：概念与反例体检

1. 判断对错，并说明理由：
   (1) 任意拓扑空间中，收敛序列的极限一定唯一；
   (2) 第一可数空间中的闭包一定可以由序列检测；
   (3) 正则空间一定是 Hausdorff 空间；
   (4) 无限集上的余有限拓扑是 $T_4$ 空间；
   (5) 每个度量空间都是 $T_4$ 空间；
   (6) Sorgenfrey 直线是可分的、第一可数的、第二可数的。
2. 填空或判断：
   (1) 在至少两点的平凡拓扑空间 $X$ 中，任意序列 $(x_n)$ 的极限集合是 $\underline{\qquad}$；在离散拓扑空间中，$x_n\to x$ 当且仅当 $\underline{\qquad}$。
   (2) 序列 $x_n=1/n$ 是否收敛到 $0$？分别在：$\mathbb R$ 的通常拓扑、$\mathbb R$ 的余有限拓扑、$\mathbb R$ 的余可数拓扑、Sorgenfrey 直线 $\mathbb R_\ell$ 中回答。
3. 给下面的性质各配一个例子（写出空间名称和一句理由）：$T_0$ 非 $T_1$；$T_1$ 非 $T_2$；$T_2$ 非 $T_3$；$T_3$ 非 $T_4$；正则非 $T_1$。
4. 下列空间中，哪些是 $T_4$？哪些不是？离散空间（$|X|\ge2$）、平凡空间（$|X|\ge2$）、余有限空间（$X$ 无限）、Sorgenfrey 直线、$\mathbb A^n_k$ 的 Zariski 拓扑（$k$ 无限，$n\ge1$）、Sierpiński 空间。

> [!SUCCESS]- 答案与提示
> 1. (1) 错。Hausdorff 是保证序列极限唯一的充分条件之一，但并非任意空间都有此性质；至少两点的平凡拓扑中任何序列都收敛到每个点，极限完全不唯一。注意非 Hausdorff 空间也可能序列极限唯一（如不可数集上的余可数拓扑，收敛序列最终常值，极限唯一，见 2.5 节）。
>    (2) 对。这是定理 2.5.5：第一可数空间中 $x\in\overline A$ 当且仅当存在 $A$ 中序列收敛到 $x$。
>    (3) 错。至少两点的平凡拓扑是正则的（不含 $x$ 的闭集只有 $\emptyset$），但它不是 $T_1$，也不是 Hausdorff。要加 $T_1$（得 $T_3$）才有正则 $\Rightarrow$ Hausdorff。
>    (4) 错。无限集上的余有限拓扑是 $T_1$ 但非 $T_2$，所以不是 $T_3$，更不是 $T_4$。
>    (5) 对。定理 2.6.13（用距离函数 $d(x,A),d(x,B)$ 构造分离开集）。
>    (6) 前两个对、第三个错：Sorgenfrey 直线可分（$\mathbb Q$ 稠密）、第一可数（$\{[x,x+1/n)\}$ 是邻域基），但不是第二可数（用最小元论证得到 $\mathbb R$ 到可数基的单射，矛盾）。
> 2. (1) 极限集合是全体 $X$（唯一的非空开集是 $X$，每个点只有邻域 $X$，任何序列都最终落在其中）；离散拓扑中 $x_n\to x$ 当且仅当存在 $N$ 使 $n\ge N$ 时 $x_n=x$（因为 $\{x\}$ 是邻域）。
>    (2) 通常拓扑：是（$|1/n-0|<\varepsilon$ 对 $n>1/\varepsilon$ 成立）。余有限拓扑：是，而且收敛到每个实数（每一项只出现一次，任意有限集只被访问有限次）。余可数拓扑：否（2.5 节：收敛序列最终常值，而 $1/n$ 各项互异，不最终恒等于任何常数，所以在余可数拓扑中不收敛到任何点）。Sorgenfrey 直线：是（$1/n\ge0$ 且通常收敛到 $0$，由 2.7 节收敛判据）。
> 3. $T_0$ 非 $T_1$：Sierpiński 空间 $\{0,1\}$（开集 $\emptyset,\{0\},X$），$\{0\}$ 能区分两点，但含 $1$ 的开集只有 $X$ 也含 $0$。$T_1$ 非 $T_2$：$\mathbb R$ 的余有限拓扑（或余可数拓扑），单点集闭但任意两个非空开集相交。$T_2$ 非 $T_3$：K-拓扑 $\mathbb R_K$，比通常拓扑细所以 Hausdorff，但闭集 $K=\{1/n\}$ 与点 $0$ 无法用不交开集分开。$T_3$ 非 $T_4$：Sorgenfrey 平面 $\mathbb R_\ell^2$（反对角线的基数论证）。正则非 $T_1$：至少两点的平凡拓扑（正则、正规，但非 $T_1$）。
> 4. 是 $T_4$ 的：离散空间（所有子集既开又闭，不交闭集用自身分离）、Sorgenfrey 直线（2.7 节用最小 $n(a)$ 证明正规，且 $T_1$）。不是 $T_4$ 的：平凡空间（非 $T_1$，虽正规但不是 $T_4$）；余有限空间（$T_1$ 非 $T_2$）；$\mathbb A^n_k$ 的 Zariski 拓扑（$T_1$ 非 $T_2$）；Sierpiński 空间（非 $T_1$）。

## 小试牛刀 B：证明工坊

1. 证明：每个度量空间 $(X,d)$ 都是第一可数空间。
2. 证明：
   (1) 第一可数空间的每个子空间也是第一可数的；
   (2) Hausdorff 空间的每个子空间也是 Hausdorff 的；
   (3) 若 $f:X\to Y$ 是单射连续映射，且 $Y$ 是 Hausdorff 空间，则 $X$ 是 Hausdorff 空间。
3. 证明：拓扑空间 $X$ 的子集 $A$ 是闭集，当且仅当每个在 $X$ 中收敛的 $A$ 中的网，其极限都属于 $A$。
4. 证明：第二可数空间一定是可分空间。并指出证明中在哪里用了可数选择（$\mathrm{AC}_\omega$），记入附录 B。

> [!SUCCESS]- 答案与提示
> 1. 对 $x\in X$，取 $\mathcal B_x=\{B(x,1/n):n\ge1\}$。任取 $x$ 的邻域 $U$，按邻域定义存在开集 $O$ 使 $x\in O\subseteq U$；按度量拓扑的定义（第 1 单元），存在 $r>0$ 使 $B(x,r)\subseteq O\subseteq U$。取 $n$ 使 $1/n<r$（阿基米德性质），则 $B(x,1/n)\subseteq B(x,r)\subseteq U$。所以 $\mathcal B_x$ 是可数邻域基，$X$ 第一可数。
> 2. (1) 设 $Y\subseteq X$ 取子空间拓扑，$y\in Y$。若 $\mathcal B_y$ 是 $y$ 在 $X$ 中的可数邻域基，令 $\mathcal C_y=\{B\cap Y:B\in\mathcal B_y\}$，它是 $Y$ 中的可数族邻域（每个 $B$ 含某个含 $y$ 的 $X$-开集，与 $Y$ 相交即知 $B\cap Y$ 是 $y$ 在 $Y$ 中的邻域）。任取 $y$ 在 $Y$ 中的邻域 $W$，存在 $X$ 中开集 $O$ 使 $y\in O\cap Y\subseteq W$；由 $\mathcal B_y$ 是邻域基，存在 $B\in\mathcal B_y$ 使 $B\subseteq O$，于是 $B\cap Y\subseteq O\cap Y\subseteq W$，所以 $\mathcal C_y$ 是 $y$ 在 $Y$ 中的可数邻域基。
>    (2) 设 $A\subseteq X$ 取子空间拓扑，$x,y\in A$ 且 $x\neq y$。在 $X$ 中取不交开集 $U,V$ 使 $x\in U,y\in V$；则 $U\cap A,V\cap A$ 是 $A$ 中的不交开集，分别包含 $x,y$。
>    (3) 设 $x,y\in X$ 且 $x\neq y$。因为 $f$ 单射，$f(x)\neq f(y)$；由 $Y$ Hausdorff，存在 $Y$ 中不交开集 $U,V$ 使 $f(x)\in U$、$f(y)\in V$。由 $f$ 连续，$f^{-1}(U),f^{-1}(V)$ 是 $X$ 中开集，它们不交（若 $z\in f^{-1}(U)\cap f^{-1}(V)$，则 $f(z)\in U\cap V=\emptyset$，矛盾），且分别包含 $x,y$。所以 $X$ 是 Hausdorff 的。
> 3. 若 $A$ 闭，设 $(x_d)_{d\in D}$ 是 $A$ 中的网且 $x_d\to x$。按网刻画闭包（定理 2.5.12），$x\in\overline A=A$。
>    反过来，设“每个在 $X$ 中收敛的 $A$ 中的网，其极限都在 $A$ 中”。任取 $x\in\overline A$。令 $D=\{(a,U):a\in A,\ U\text{ 是 }x\text{ 的开邻域},\ a\in U\}$，按 $(a,U)\le(b,V)\iff V\subseteq U$ 排序。由 $x\in\overline A$，$x$ 的每个开邻域与 $A$ 相交，故 $D$ 非空；对 $(a,U),(b,V)\in D$，取 $c\in A\cap U\cap V$，则 $(c,U\cap V)$ 是共同上界，所以 $D$ 是有向集。令网 $x_{(a,U)}=a$。对任意 $x$ 的开邻域 $W$，由 $x\in\overline A$ 取 $a_0\in A\cap W$，令 $d_0=(a_0,W)\in D$；若 $(a,U)\ge d_0$，则 $U\subseteq W$，故 $x_{(a,U)}=a\in U\subseteq W$。因为 $x$ 的每个邻域都包含一个开邻域，该网收敛到 $x$。由假设 $x\in A$。于是 $\overline A\subseteq A$，即 $A=\overline A$ 闭。
> 4. 设 $\mathcal B$ 是 $X$ 的可数基。对每个非空 $B\in\mathcal B$，取一个点 $d_B\in B$；因为非空基元素至多可数多个，这里用了可数选择 $\mathrm{AC}_\omega$（记入附录 B；若使用“每个集合可良序”的完整 AC，也可用良序取最小元）。令 $D=\{d_B:B\in\mathcal B,\ B\neq\emptyset\}$，它是可数集。验证稠密：任取非空开集 $U$，取 $x\in U$；由基的定义存在 $B\in\mathcal B$ 使 $x\in B\subseteq U$，这个 $B$ 非空，于是 $d_B\in B\cap D\subseteq U$，所以 $U\cap D\neq\emptyset$。因此 $D$ 是可数稠密子集，$X$ 可分。

## 构造工坊：从拓扑公理到 CIC record

回忆二年级的 record 写法：一个结构就是一个“带字段的包裹”，每个字段有名字和类型，数学公理就是要求字段里装着一个证明。拓扑空间的三条公理（空集、全集、有限交、任意并）正适合装进一个 `Record`。

**字段对照表**

| 字段 | 类型 | 数学含义 |
| --- | --- | --- |
| `carrier` | `Type` | 底集 $X$（在 CIC 里底集是一个类型） |
| `is_open` | `(carrier -> Prop) -> Prop` | 子集 $U$（用特征谓词 `carrier -> Prop` 表示）满足“$U$ 是开集” |
| `open_empty` | `is_open (fun _ => False)` | 空集是开集 |
| `open_full` | `is_open (fun _ => True)` | 全集是开集 |
| `open_binary_inter` | 两个开集之交开 | 有限交公理（二元版本） |
| `open_arbitrary_union` | 任意一族开集之并开 | 任意并公理 |

```coq
(* 教学伪代码：不声称逐字编译通过 *)
Record TopologicalSpace : Type := mkTopologicalSpace {
  carrier : Type;
  is_open : (carrier -> Prop) -> Prop;
  open_empty : is_open (fun _ => False);
  open_full : is_open (fun _ => True);
  open_binary_inter : forall U V : carrier -> Prop,
    is_open U -> is_open V ->
    is_open (fun x => U x /\ V x);
  open_arbitrary_union : forall (I : Type) (U : I -> carrier -> Prop),
    (forall i : I, is_open (U i)) ->
    is_open (fun x => exists i : I, U i x)
}.
```

逐条读：

- `carrier : Type`：底集不写成“集合”，而写成类型；点 $x\in X$ 就是项 `x : carrier X`。
- `is_open : (carrier -> Prop) -> Prop`：一个子集用谓词 `U : carrier -> Prop` 表示；`U x` 读作“$x\in U$”。`is_open U` 本身是一个**命题**（`Prop`），不是布尔值。
- `open_empty` 与 `open_full`：空集的特征谓词是 `fun _ => False`（每个点都不属于空集），全集是 `fun _ => True`；字段要求有这两个集合是开集的证明。
- `open_binary_inter`：给定子集 `U V` 及 `is_open U`、`is_open V` 的证明，返回 `fun x => U x /\ V x`（即 $U\cap V$）是开集的证明。配合 `open_full`，对 $n$ 归纳可得任意有限个开集之交开：$n=0$ 时为空交 $X$（`open_full`），$n+1$ 时把前 $n$ 个的交与第 $n+1$ 个用 `open_binary_inter` 相交。
- `open_arbitrary_union`：指标集写成类型 `I : Type`，一族开集写成 `U : I -> carrier -> Prop`；若对每个 `i : I` 有 `is_open (U i)`，则并集 `fun x => exists i : I, U i x` 开。取 `I` 为二元类型可得二元并（在逐点等价意义下），取 `I` 为空类型得到空并（同上，见下面的外延性注意）。

### 在 record 上定义闭集、邻域、闭包、连续

```coq
(* 教学伪代码：不声称逐字编译通过 *)
Section TopologyDefs.
Variable X : TopologicalSpace.

Definition is_closed (F : carrier X -> Prop) : Prop :=
  is_open X (fun x : carrier X => F x -> False).

Definition is_neighborhood (x : carrier X) (N : carrier X -> Prop) : Prop :=
  exists U : carrier X -> Prop,
    is_open X U /\ U x /\ (forall y : carrier X, U y -> N y).

Definition closure (A : carrier X -> Prop) : carrier X -> Prop :=
  fun x : carrier X =>
    forall F : carrier X -> Prop,
      is_closed F -> (forall y : carrier X, A y -> F y) -> F x.

Definition continuous (Y : TopologicalSpace)
    (f : carrier X -> carrier Y) : Prop :=
  forall V : carrier Y -> Prop,
    is_open Y V -> is_open X (fun x : carrier X => V (f x)).

End TopologyDefs.
```

- `is_closed F`：补集写成 `fun x => F x -> False`（“`F x` 推出假”即 $x\notin F$），补集开就是 $F$ 闭。这是定义层面的改写，不需要排中律。
- `is_neighborhood x N`：存在开集 `U` 含于 `N` 且含 `x`；这与 2.1–2.2 节的邻域定义一致。
- `closure A`：`x` 属于闭包，当且仅当对每个包含 `A` 的闭集 `F`，都有 `F x`。这直接把“闭包是包含 $A$ 的最小闭集”写成逐点谓词，不需要先构造一族闭集的交；也不需要选择公理。
- `continuous Y f`：每个开集 `V` 的原像 `fun x => V (f x)` 是开集；这正是 2.3 节的开集原像定义。

再写两个具体拓扑的 record，以及 $T_0,T_1,T_2$ 的 record 版定义。

```coq
(* 教学伪代码：不声称逐字编译通过 *)

(* 离散拓扑：每个子集都开；构造性定义，不用排中律 *)
Definition discrete_space (A : Type) : TopologicalSpace :=
  {| carrier := A;
     is_open := fun _ => True;
     open_empty := I;
     open_full := I;
     open_binary_inter := fun _ _ _ _ => I;
     open_arbitrary_union := fun _ _ _ => I |}.

Definition T0 (X : TopologicalSpace) : Prop :=
  forall x y : carrier X, (x = y -> False) ->
    exists U : carrier X -> Prop,
      is_open X U /\
      ((U x /\ (U y -> False)) \/ (U y /\ (U x -> False))).

Definition T1 (X : TopologicalSpace) : Prop :=
  forall x y : carrier X, (x = y -> False) ->
    exists U : carrier X -> Prop,
      is_open X U /\ U x /\ (U y -> False).

Definition T2 (X : TopologicalSpace) : Prop :=
  forall x y : carrier X, (x = y -> False) ->
    exists U V : carrier X -> Prop,
      is_open X U /\ is_open X V /\ U x /\ V y /\
      (forall z : carrier X, U z -> V z -> False).

Lemma T2_implies_T1 (X : TopologicalSpace) : T2 X -> T1 X.
Proof.
  intros H x y Hxy.
  destruct (H x y Hxy) as [U [V [HU [HV [Hx [Hy Hdisj]]]]]].
  exists U. split.
  - exact HU.
  - split.
    + exact Hx.
    + intro Huy. exact (Hdisj y Huy Hy).
Qed.
```

读最后一段：`Hxy : x = y -> False` 就是 $x\neq y$；在 `T2 X` 的假设下，对给定的 $x\neq y$ 取到不交开集 `U,V`，其中 `U x`、`V y`，且若 `U y` 则与 `V y` 及不交性矛盾，所以 `U y -> False`，于是 `U` 给出了 `T1` 要求的开集。整个过程只做函数应用和矛盾消去，没有对 `x = y` 做“是或否”的分情况讨论，因此这一步在 CIC 中不需要排中律。

> [!WARNING] 宇宙、`Prop` 与排中律：写 record 前必须知道的事
> 1. **宇宙**：`carrier : Type` 住在某一宇宙 `Type@{u}`。字段 `open_arbitrary_union` 里的 `I : Type` 也有自己的宇宙层级；在普通（单态）record 中二者需要放在兼容的层级上，否则会产生宇宙约束冲突。处理办法有：（a）把 `I` 限制在与 `carrier` 同一宇宙 `Type@{u}`（代价是任意并只对同层或更小的指标类型取；集合论拓扑中通常只需这种“小指标”并）；（b）把 `TopologicalSpace` 写成宇宙多态的 record，显式标出 `carrier` 与 `I` 的宇宙参数，在每次使用时按需实例化（但一个具体实例中 `I` 的宇宙仍被固定，不能字面覆盖所有宇宙的指标类型）。含有 `carrier : Type@{u}` 字段的 record 本身住在更高一层 `Type@{u+1}`，不能塞回 `Type@{u}`。上面的代码只表达数学结构，没有固定宇宙级别。
> 2. **`Prop` 不可判定**：`is_open U : Prop` 是命题，不是布尔值 `bool`。在纯 CIC 中没有“对任意子集 $U$，要么 `is_open U` 要么 `is_open U -> False`”的通用判定；`is_open U -> False` 只是“$U$ 不是开集”的否定说法。即使加上排中律 `forall P : Prop, P \/ ~P`，也不能自动得到一个返回 `bool` 的开集判定函数：把 `Prop` 的析取消去到 `Type` 的判定还需要额外选择/描述原则或可判定性假设。
> 3. **外延性**：两个子集 `U V : carrier -> Prop` 即使逐点等价（`forall x, U x <-> V x`），也不是定义相等的函数；要从不加区别地替换 `is_open U` 与 `is_open V`，通常需要函数外延性（`functional_extensionality`）与命题外延性（`propositional_extensionality`），或者在 record 里加一条 `open_ext : forall U V, (forall x, U x <-> V x) -> is_open U -> is_open V`。没有它时，`open_empty` 不能仅从 `open_arbitrary_union` 取空指标“定义相等”地推出：空指标类型的并是 `fun x => exists i : Empty_set, U i x`，它与 `fun _ => False` 只是逐点等价，不是同一个谓词。保留 `open_empty` 为独立字段正是为了避开这个麻烦。
> 4. **排中律与选择公理**：这个 `Record` 本身和 `discrete_space`、`is_closed`、`closure`、`continuous`、`T0/T1/T2` 的定义都不使用排中律或选择公理。但证明一些经典结论时要另加假设：例如“任意子集必为开或不开”要排中律；“$\overline A$ 的补集等于所有包含 $A$ 的闭集的补集之并”这类从“并非对所有闭集成立”转到“存在闭集不成立”的步骤要排中律（经典量词对偶，不用选择公理）；2.6 节的“Hausdorff 空间极限唯一”只要相等关系稳定（$\neg\neg(x=y)\to x=y$）即可，可判定相等或排中律是常用的更强充分假设。所有这类使用都记入附录 B 账本。

## 工坊动手做

1. 写出 record 中 `open_empty`、`open_full`、`open_binary_inter`、`open_arbitrary_union` 各对应 2.1 节的哪条拓扑公理；并说明为什么有了 `open_full` 和 `open_binary_inter`，任意有限多个开集的交都是开集。
2. 不看上面的代码，自己写出 `T0`、`T1`、`T2` 的 CIC 定义，并证明 `T2 X -> T1 X`。回答：这一步需要排中律吗？为什么？
3. 解释：为什么 `open_empty` 不能只靠 `open_arbitrary_union` 取空指标“定义相等”地推出？`I : Type` 带来的宇宙问题有哪两种处理办法？
4. 挑战：给 `TopologicalSpace` 的 record 加一个字段 `open_ext`，写出它的类型；说明它对应什么样的集合外延性，以及它能让哪些转换变容易。

> [!SUCCESS]- 答案与提示
> 1. `open_empty` 对应空集是开集；`open_full` 对应全集是开集；`open_binary_inter` 对应“两个开集之交开”；`open_arbitrary_union` 对应“任意多个开集之并开”。有限交：$n=0$ 时，零个开集的交按约定是全集 $X$，由 `open_full` 给出；$n+1$ 时，设 $U_1,\dots,U_n,U_{n+1}$ 开，由归纳假设 $U_1\cap\cdots\cap U_n$ 开，再用 `open_binary_inter` 与 $U_{n+1}$ 相交，得到 $(U_1\cap\cdots\cap U_n)\cap U_{n+1}$ 开。
> 2. 定义见上文代码。证明：设 `H : T2 X`，取 `x y : carrier X` 和 `Hxy : x = y -> False`。由 `H x y Hxy` 得存在开集 `U,V` 使 `is_open X U`、`is_open X V`、`U x`、`V y` 且 `forall z, U z -> V z -> False`。取 `U`：它开且 `U x`；若 `U y`，则与 `V y` 一起违反不交性，故 `U y -> False`。所以 `U` 满足 `T1`。不需要排中律：`x = y -> False` 是题目给的前提，没有对 `x = y` 做析取分情况；`U y -> False` 是从“`U y` 推出矛盾”得到的否定命题，也不需要排中律。
> 3. 取空指标类型 `I = Empty_set`，任意族 `U : Empty_set -> carrier -> Prop` 满足前提，`open_arbitrary_union` 给出 `is_open X (fun x => exists i : Empty_set, U i x)`。这个谓词与 `fun _ : carrier X => False` 逐点等价（都不可能有 `i : Empty_set` 及相应证明），但 CIC 中它们不是定义相等的谓词；`is_open X` 是一个以谓词为输入的任意谓词，不会自动把逻辑等价的谓词视作相同。所以要么把 `open_empty` 保留为字段，要么加外延性（见第 4 题）。宇宙问题的两种处理：把 `TopologicalSpace` 写成宇宙多态的 record，给 `carrier` 与 `I` 分别带宇宙参数，并在每次使用/构造时选定合适的层级（一个具体实例中的 `I` 仍有固定宇宙，不能字面取遍所有宇宙类型）；或者把 `I` 限制在与 `carrier` 相同的宇宙 `Type@{u}` 里（代价是任意并只能对同层或更小的“小”指标类型取）。
> 4. 可加字段：
>    ```coq
>    open_ext : forall U V : carrier -> Prop,
>      (forall x : carrier, U x <-> V x) -> is_open U -> is_open V
>    ```
>    （写在 record 内部，`carrier` 指本 record 的底类型；若在 record 外作为关于 `X : TopologicalSpace` 的公理，则写成 `forall X U V, ...`。）它说的是：开集性质只依赖于子集的外延（逐点属于关系），逐点逻辑等价的谓词可以互相替换。它对应集合的外延性（在 CIC 中常由函数外延性加命题外延性推出）；有了它，空指标类型的并就可以换回 `fun _ => False`，从而从任意并公理推出 `open_empty`，也可以把用不同方式写出的同一个开集自由互换。
