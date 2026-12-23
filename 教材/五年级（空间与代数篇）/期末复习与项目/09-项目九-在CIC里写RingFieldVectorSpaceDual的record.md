# 项目九 在 CIC 里写 Ring、Field、VectorSpace、Dual 的 record

小朋友，前面我们已经在 ZFC 里用过环、域、向量空间和对偶空间：先有一个“承载集合”，再给它配上加法、乘法、数乘，并要求它们满足一串公理。现在换到构造演算 CIC 的视角：同样是这些代数结构，但“承载集合”换成类型 `carrier : Type`，运算换成函数，公理换成 `Prop` 类型的字段；一个结构本身就是一个 **Record**。这一回的任务不是背定义，而是把这些结构写成“要交给类型检查器的字段清单”，并看清哪些字段是数据、哪些是证明、哪些证明在抽取时会被擦掉、哪些地方必须请经典原则出场。

> [!WARNING] 教学伪 Coq/CIC 声明
> 本项目里的代码片段全部是**教学伪 Coq/CIC**，用来训练字段类型与依赖关系，不声称在任何具体版本的 Coq 上原样通过编译。写 `Record Ring : Type` 时省略了宇宙标注；正文会说明 `carrier : Type@{i}` 时记录应住在更高一层。你可以在纸上逐字段检查类型，不要把“能看懂”当成“已经上机编译”。

## 项目目标

完成这个项目后，你要能独立做到五件事：

1. 用 `Record` 写出带单位元的（不一定交换的）`Ring`、交换的 `Field`、域 $k$ 上的 `VectorSpace`，以及线性映射 `LinearMap` 与对偶空间 `Dual` 的字段类型；
2. 分清 `Prop` 与 `Set`/`Type`：哪些字段是数据（要留在 Extract 后的程序里），哪些是命题证明（类型检查要交，抽取时擦除），并说清宇宙层级；
3. 说明有限维与无限维对偶的差别：有限维时 $V^*$ 与 $V$ 同维且 $\mathrm{ev}:V\to V^{**}$ 是同构；无限维时任意基的存在要用 Zorn 引理，$\mathrm{ev}$ 不满的显式反例也要用 Zorn 引理把子空间上的泛函延拓到整个对偶；
4. 在 $\mathbb Q^2$ 上完整检查一次向量空间公理，并写出对偶基 $dx,dy$，检验任意 $f\in(\mathbb Q^2)^*$ 都可唯一写成 $f=f(e_1)dx+f(e_2)dy$；
5. 说清排中律、选择公理/Zorn 引理、可判定相等、函数外延性与证明无关性（或其 setoid 替代）分别从哪些入口进入这些记录，并记进全册的逻辑账本。

## 任务与交付

- **形式**：个人完成；书面报告 4–6 页，7–8 分钟讲解与答辩；另交一张“数据字段 / 证明字段”双色字段卡和一张 $\mathbb Q^2$ 的检查表。
- **必做**：
  1. 写出 `Ring` 的记录签名，标明它不要求乘法交换；写出 `Field` 如何加上乘法交换、$0\ne1$ 与非零元可逆；
  2. 写出 `VectorSpace (K : Field)` 的运算与公理字段，并检查每条公理里出现的 `carrier` 都是同一个；
  3. 写出 `LinearMap` 与 `Dual` 的记录；说明 `Dual K V` 的居民是线性泛函，给出配对 $\langle f,v\rangle=f(v)$；说明怎样用逐点零元、负元、加法与数乘把 `Dual K V` 打包成另一个向量空间；
  4. 用表格解释 `Prop`、`Set`、`Type`、证明无关性与抽取擦除、宇宙层级；解释为什么不能写 `Type : Type`；
  5. 对比有限维与无限维：写清 $\mathrm{ev}$ 的有限维同构证明，以及无限维中在有限支撑序列空间上利用 Zorn 引理造出 $\Phi\in V^{**}$、证明 $\Phi$ 不在 $\mathrm{ev}_V$ 像中的反例；
     $$
     V=\mathbb Q^{(\mathbb N)},\qquad V^*\cong\mathbb Q^{\mathbb N},\qquad \Phi_0(u+c f_{\mathbf 1})=c;
     $$
     其中 $f_{\mathbf 1}$ 是全 $1$ 序列 $\mathbf 1=(1,1,1,\ldots)$ 在 $V^*\cong\mathbb Q^{\mathbb N}$ 下对应的泛函；并指出一般无限维基存在性与上述泛函延拓都用 Zorn 引理；
  6. 在 $\mathbb Q^2$ 上检验向量空间八条公理、写出 $dx,dy$ 的 record 及两条线性证明，验证它们构成对偶基。
- **进阶（加分）**：定义 `LinearMap` 的复合与转置 $T^\vee:W^*\to V^*$，写出 $T^\vee$ 的 record 签名并验证 $(ST)^\vee=T^\vee S^\vee$；或写出 `CommutativeRing` 记录并证明 `Field` 的底层 `Ring` 加上 `mul_comm` 后满足它。
- **硬规矩**：不许把 `Prop` 证明写成布尔值 `bool`；不许写 `inv : K -> K` 却要求 `forall x, mul (inv x) x = one` 对 $x=0$ 也成立；不许在未声明处使用排中律或选择公理；不许把函数外延性/证明无关性当作 CIC 基本规则（须按账本声明所用公理，或改用逐点相等/setoid）；不许声称这些片段能原样编译；每个公理字段都要写清量词和类型。
- **交付物**：4–6 页报告 + 数据/证明双色字段卡 + $\mathbb Q^2$ 对偶基检查表 + 7–8 分钟讲解（能回答“为什么证明字段能擦除却仍要写”“无限维为什么不能用同样的话糊弄”）。

## 从 ZFC 的“集合 + 运算”到 CIC 的 Record

在 ZFC 里，一个环是一个有序组 $(R,+,\cdot,0,1)$，其中 $R$ 是集合，运算和公理写成集合论公式。在 CIC 里，我们把“承载者”从集合改成类型 `carrier : Type`，把运算改成函数，把公理改成主要用 `=`、`forall`、`->` 写成的命题字段。一个 `Record` 的每一行就是“你必须交给我的一样东西”；字段之间的依赖顺序不能乱：后面的字段类型可以引用前面的字段，反过来不行。

```mermaid
flowchart LR
    R["Ring：carrier + 运算 + 环公理"] --> F["Field：Ring + 乘法交换 + 非零可逆"]
    F --> VS["VectorSpace K：vcarrier + 加法/数乘 + 向量空间公理"]
    VS --> LM["LinearMap K V W"]
    VS --> D["Dual K V：V → K 的线性泛函"]
    D --> P["配对 ⟨f,v⟩ = f(v)"]
    LM --> D
```

## Ring 与 Field 的 record

### 1. Ring：不必交换，可以有加法逆元

下面把加法群写成左单位、左逆元加交换律的形式，乘法只要求结合律和双侧单位元，分配律写双侧；没有写 `mul_comm`，所以这个 `Ring` 是**不一定交换**的环。

```coq
Record Ring : Type := {
  carrier : Type;
  zero one : carrier;
  add mul : carrier -> carrier -> carrier;
  neg : carrier -> carrier;

  add_assoc : forall x y z : carrier,
      add (add x y) z = add x (add y z);
  add_comm : forall x y : carrier, add x y = add y x;
  add_zero_l : forall x : carrier, add zero x = x;
  add_neg_l : forall x : carrier, add (neg x) x = zero;

  mul_assoc : forall x y z : carrier,
      mul (mul x y) z = mul x (mul y z);
  mul_one_l : forall x : carrier, mul one x = x;
  mul_one_r : forall x : carrier, mul x one = x;

  mul_add_l : forall x y z : carrier,
      mul x (add y z) = add (mul x y) (mul x z);
  mul_add_r : forall x y z : carrier,
      mul (add x y) z = add (mul x z) (mul y z)
}.
```

读法：`carrier`、`zero`、`one`、`add`、`mul`、`neg` 是**数据字段**，它们住在 `Type` 层；从 `add_assoc` 到 `mul_add_r`，每个字段都是以等式为结论、带全称量词的命题，而 CIC 的 `=` 形成 `Prop`，所以它们是**证明字段**。这里列了一组够用且便于直接读取的公理：加法部分只写了左零元与左逆元，配合加法交换律即可推出右零元与右逆元；乘法单位元同时写了左、右两条，便于直接使用。若为了书写方便再添加冗余公理，也必须在字段里写清楚，不能心里默认。

### 2. Field：在 Ring 上加交换与非零元可逆

```coq
Record Field : Type := {
  field_ring : Ring;
  mul_comm : forall x y : field_ring.(carrier),
      field_ring.(mul) x y = field_ring.(mul) y x;
  zero_neq_one : field_ring.(zero) <> field_ring.(one);
  inv : field_ring.(carrier) -> field_ring.(carrier);
  mul_inv_l : forall x : field_ring.(carrier),
      x <> field_ring.(zero) ->
      field_ring.(mul) (inv x) x = field_ring.(one)
}.
```

这里 `field_ring : Ring` 是数据字段；`mul_comm` 和 `zero_neq_one` 是命题字段（注意 `<>` 是 `=` 的否定，仍是 `Prop`）；`inv : carrier -> carrier` 是数据字段，它对所有元素都有定义；`mul_inv_l` 是证明字段，但只在**假设 `x <> zero`** 时要求 `inv x` 是左逆。把 `x <> zero` 展开，就是
$$
x\ne 0\quad\text{即}\quad (x=0)\to\text{False},
$$
它是一个否定命题，不是“能判定 $x$ 是否等于 $0$”的布尔值。

> [!IMPORTANT] 为什么逆元公理要带 `x <> zero`
> 若要求对一切 $x$（包括 $x=0$）都有 `mul (inv x) x = one`，取 $x=0$ 并由 `mul_comm` 得 $0\cdot\mathrm{inv}(0)=\mathrm{inv}(0)\cdot0=1$。由环的分配律和加法群可证 $0\cdot y=0$，于是 $0=1$，与 `zero_neq_one` 矛盾。所以非平凡域只能要求非零元可逆；`inv zero` 可以任意指定一个值（例如 $0$），但任何关于它是逆元的断言都必须带非零证明。

> [!NOTE] Constructive 旁注：`x <> 0` 还是 `x # 0`
> 本项目的 `Field` 采用经典风格的非零条件 `x <> 0`（否定等式）。在构造性代数里，面对一般域时常把非零换成更强的**正分离**（apartness）关系 `x # 0`，以便在没有排中律时做更多正信息推理；这部分只作地图，不展开。对 $\mathbb Q$ 这样的具体域，相等可判定，`x = 0` 与 `x <> 0` 都能算，所以两种写法在 $\mathbb Q$ 上都不需要排中律。

## VectorSpace 与 Dual 的 record

为了不让投影链太长，先约定几个从 `K : Field` 取数据的缩写：

```coq
Definition Kc (K : Field) : Type := K.(field_ring).(carrier).
Definition Kzero (K : Field) : Kc K := K.(field_ring).(zero).
Definition Kone (K : Field) : Kc K := K.(field_ring).(one).
Definition Kadd (K : Field) : Kc K -> Kc K -> Kc K :=
  K.(field_ring).(add).
Definition Kmul (K : Field) : Kc K -> Kc K -> Kc K :=
  K.(field_ring).(mul).
Definition Kneg (K : Field) : Kc K -> Kc K :=
  K.(field_ring).(neg).
```

### 1. VectorSpace

```coq
Record VectorSpace (K : Field) : Type := {
  vcarrier : Type;
  vzero : vcarrier;
  vadd : vcarrier -> vcarrier -> vcarrier;
  vneg : vcarrier -> vcarrier;
  vscale : Kc K -> vcarrier -> vcarrier;

  vadd_assoc : forall u v w : vcarrier,
      vadd (vadd u v) w = vadd u (vadd v w);
  vadd_comm : forall u v : vcarrier, vadd u v = vadd v u;
  vadd_zero_l : forall v : vcarrier, vadd vzero v = v;
  vadd_neg_l : forall v : vcarrier, vadd (vneg v) v = vzero;

  vscale_one : forall v : vcarrier, vscale (Kone K) v = v;
  vscale_mul : forall (a b : Kc K) (v : vcarrier),
      vscale (Kmul K a b) v = vscale a (vscale b v);
  vscale_add_l : forall (a b : Kc K) (v : vcarrier),
      vscale (Kadd K a b) v = vadd (vscale a v) (vscale b v);
  vscale_add_r : forall (a : Kc K) (u v : vcarrier),
      vscale a (vadd u v) = vadd (vscale a u) (vscale a v)
}.
```

这份记录里，`vcarrier` 是数据中的类型，`vzero`、`vadd`、`vneg`、`vscale` 是运算数据；八条公理都是 `Prop` 字段。注意 `vscale` 的第一个参数类型来自**同一个** `K : Field` 的 `Kc K`；如果把另一个域的标量乘进来，类型检查器会立刻拒绝。`vscale_one` 等公理里用到的 `Kone K`、`Kmul K`、`Kadd K` 也都来自同一个 `K`。

### 2. LinearMap 与 Dual

线性映射先写一般版本，再把值域换成 $K$ 本身得到对偶：

```coq
Record LinearMap (K : Field) (V W : VectorSpace K) : Type := {
  lm_fun : V.(vcarrier) -> W.(vcarrier);
  lm_add : forall u v : V.(vcarrier),
      lm_fun (V.(vadd) u v) = W.(vadd) (lm_fun u) (lm_fun v);
  lm_scale : forall (a : Kc K) (v : V.(vcarrier)),
      lm_fun (V.(vscale) a v) = W.(vscale) a (lm_fun v)
}.

Record Dual (K : Field) (V : VectorSpace K) : Type := {
  dual_fun : V.(vcarrier) -> Kc K;
  dual_add : forall u v : V.(vcarrier),
      dual_fun (V.(vadd) u v) = Kadd K (dual_fun u) (dual_fun v);
  dual_scale : forall (a : Kc K) (v : V.(vcarrier)),
      dual_fun (V.(vscale) a v) = Kmul K a (dual_fun v)
}.

Definition eval (K : Field) (V : VectorSpace K)
    (f : Dual K V) (v : V.(vcarrier)) : Kc K :=
  f.(dual_fun) v.
```

按全册约定，`Dual K V` 就是代数对偶 $V^*=\operatorname{Hom}_K(V,K)$；它的居民 $f$ 携带一个函数 `dual_fun : vcarrier -> Kc K` 和两条线性证明。配对写成
$$
\langle f,v\rangle:=\operatorname{eval}(f,v)=f.(dual\_fun)\,v.
$$
这里 `Dual K V` 本身还只是“线性泛函的类型”。要把它变成向量空间，需要**逐点**定义零元、负元、加法、数乘：零泛函 $v\mapsto 0$，负泛函 $v\mapsto -f(v)$，$(f+g)(v)=f(v)+g(v)$，$(a\cdot f)(v)=a\cdot f(v)$；然后对任意点逐项改写，证明八条向量空间公理，证明里会用到 `f.(dual_add)`、`g.(dual_add)`、域公理与函数外延性（函数外延性与证明无关性的公理/替代方案见下方“逻辑账本”）。把 `vcarrier` 设成 `Dual K V`、配上这些逐点运算与证明，就得到一个新的 `VectorSpace K`；习惯上把这个向量空间也记成 $V^*$ 或 `DualSpace K V`。这一步是打包，不是重新定义“对偶是什么”。

$T:V\to W$ 的代数转置/对偶映射按全册约定记 $T^\vee:W^*\to V^*$，不是 Hilbert 空间伴随算子 $T^*$；它的定义是 $(T^\vee f)(v)=f(Tv)$。这也是打包后的对偶空间之间的一个 `LinearMap K (DualSpace K W) (DualSpace K V)`（其中 `DualSpace K V` 指把 `Dual K V` 配上上述逐点运算得到的 `VectorSpace K`），线性证明由 $T$ 与 $f$ 的线性直接逐点展开。

## Prop、Set、Type 与证明擦除

CIC 里最容易被混为一谈的是三种“住的地方”：`Prop` 是命题的排序，`Set` 是可计算数据的排序，`Type` 是宇宙层级的统称（在 Coq 里 `Set` 是 `Type` 层级中的低层，`Prop` 与 `Set` 本身也都是 `Type` 层面的小对象）。几条基本事实：

- `nat : Set`、`True : Prop`、`Set : Type`、`Prop : Type`；`Type_i : Type_{i+1}`，没有 `Type : Type`。
- 一个 `Record` 自己是 `Type`；其中 `carrier : Type` 是“类型作为数据”，而 `add_assoc` 这类字段的最外层类型是 `Prop`。
- `=` 是归纳定义的命题相等，结果是 `Prop`；不是布尔函数 `bool`。要拿等式来分支计算，需要可判定相等 `{x = y} + {x <> y}`。

| 字段或对象 | 类型的最外层 | 数据/证明 | 抽取时 | 说明 |
| --- | --- | --- | --- | --- |
| `carrier` | `Type` | 数据（一个类型） | 保留类型 | 不是 ZFC 集合，是 CIC 类型 |
| `add` | `carrier -> carrier -> carrier` | 数据函数 | 保留 | 运算必须总定义 |
| `add_assoc` | 首尾都是 `carrier` 的等式，最外层 `Prop` | 证明 | 擦除 | 类型检查时仍必须交出证明项 |
| `inv` | `carrier -> carrier` | 数据函数 | 保留 | 返回数据，不能因为它叫“逆”就当成证明 |
| `mul_inv_l` | 蕴含式，末尾是 `=`，最外层 `Prop` | 证明 | 擦除 | 带假设 `x <> zero` |
| `dual_fun` | `vcarrier -> Kc K` | 数据函数 | 保留 | 线性泛函的可计算部分 |
| `dual_add` | 等式，最外层 `Prop` | 证明 | 擦除 | 线性性证明 |
| `Record Ring` | `Type` | 结构类型 | 类型本身保留 | 它的居民打包数据与证明 |

**证明无关与证明擦除。** CIC 的 `Prop` 按证明无关性理解：同一命题的任意两个证明在命题层面不区分（在 Coq/CIC 形式化中，若要用命题相等 $p=q$ 比较两个证明，需把 proof irrelevance 作为公理；本项目按下方账本显式采用它，或可改用 setoid/逐点相等）。Coq 的抽取把 `Prop` 中的证明字段擦除，所以提取出来的 `Dual` 只剩 `dual_fun`，提取出来的 `VectorSpace` 只剩载体与运算；但**源码类型检查时不能省掉证明字段**，因为没有它们 `Record` 不完整，类型检查器不会接受。擦除讲的是运行时不携带证明，不是“证明义务可以赖掉”。

**宇宙层级。** 如果 `carrier : Type@{i}`，那么 `carrier` 是宇宙 `Type@{i}` 里的一个类型，而 `Type@{i}` 本身住在 `Type@{i+1}`；包含字段 `carrier : Type@{i}` 的 `Ring` 至少住在 `Type@{i+1}`，不能硬塞回 `Type@{i}` 还声称“所有环都在同一层”。这就是 `carrier : Type` 要理解成**示意性的宇宙多态写法**的原因。若把载体限制为小数据类型 `carrier : Set`，记录可以住在 `Set` 之上的 `Type` 层；`nat`、`bool`、`Q` 都是 `Set` 层的可计算类型。`Set` 不是 ZFC 的集合，只是 CIC 中可计算数据的排序。

## 有限维与无限维：Dual 的不同命运

`Dual K V` 的定义对任意维数都一样，但关于它和 $V$ 的关系，有限维与无限维差别很大。记
$$
\mathrm{ev}_V:V\to V^{**},\qquad \mathrm{ev}_V(v)(f)=f(v).
$$

| 项目 | 有限维 $\dim_K V=n<\infty$ | 无限维 |
| --- | --- | --- |
| 基与坐标 | 每个向量是有限个基向量的线性组合；坐标由基唯一确定 | 每个向量仍是有限线性组合，但没有有限个基能生成整个空间；一般基的存在用 Zorn 引理（AC 账本） |
| $V^*$ 的维数 | $\dim_K V^*=n=\dim_K V$；有对偶基 | 代数对偶通常非常巨大；包含大量不能由有限坐标描述的泛函 |
| $\mathrm{ev}_V$ | 对任意有限维 $V$，是自然同构：不依赖选基，单射且满射 | 单射（ZFC 中用基可证），但一般不满射；对无限维 $V$，在 ZFC 中 $\mathrm{ev}_V$ 都不是满射，下面反例的最后一步延拓用 Zorn 引理 |
| $V\cong V^*$ | 同维所以存在同构，但需要选基；不是自然的 | 一般不同构：无限维时在 ZFC 中 $\dim_K V^*>\dim_K V$（用基与基数计算，记 AC 账本）；更不存在自然同构 |
| 连续对偶 | 有限维实/复拓扑向量空间上 $V'=V^*$ | 连续对偶 $V'$ 只是代数对偶的一小部分；Hahn–Banach 延拓用 AC |
| 逻辑账本 | 具体 $\mathbb Q^2$ 的对偶基只需有限次代数验证，不用 AC/LEM | 无限维反例的分情形与反证用经典逻辑（LEM）；任意基存在、基扩张与把 $\Phi_0$ 延拓到整个 $V^*$ 用 Zorn/AC |

**有限维为什么 $\mathrm{ev}$ 是同构。** 取基 $e_1,\dots,e_n$，令对偶基 $\varepsilon^1,\dots,\varepsilon^n$ 满足 $\varepsilon^i(e_j)=\delta^i_j$。写 $v=\sum_i x_i e_i$，则 $\mathrm{ev}_V(v)(\varepsilon^i)=x_i$。若 $\mathrm{ev}_V(v)=0$，所有 $x_i=0$，故 $v=0$，所以 $\mathrm{ev}_V$ 单射。任取 $\Phi\in V^{**}$，令 $x_i=\Phi(\varepsilon^i)$ 并置 $v=\sum_i x_i e_i$；对任意 $f=\sum_i a_i\varepsilon^i$，
$$
\Phi(f)=\sum_i a_i\Phi(\varepsilon^i)=\sum_i a_i x_i=f(v)=\mathrm{ev}_V(v)(f),
$$
故 $\mathrm{ev}_V(v)=\Phi$，满射。整个定义没有选基（选基只用于证明）；它与任意线性映射的相容性即自然性，见项目六命题 7（或第 8.3 节）。**在给定一组基的前提下**，有限维的这些计算只用有限和与域公理，不需要 AC，也不需要排中律；但一般有限维空间“取基”的步骤按 7.4 节账本使用经典逻辑/LEM（在 CIC 中需把有限基作为额外数据），不可把它算作无 LEM 的构造。

**无限维反例：有限支撑序列空间。** 令
$$
V=\mathbb Q^{(\mathbb N)}
 =\{(x_n)_{n\in\mathbb N}: \text{只有有限多个 }x_n\ne0\},
$$
按分量加法、分量数乘构成 $\mathbb Q$-向量空间；令 $e_n$ 是第 $n$ 位为 $1$、其余为 $0$ 的序列。对任意 $f\in V^*$，记 $a_n=f(e_n)\in\mathbb Q$；由于每个 $x=(x_n)\in V$ 只有有限多个非零项，
$$
f(x)=\sum_{n\in\mathbb N}x_n f(e_n)=\sum_{n\in\mathbb N}a_n x_n
$$
是有限和。记 $f_a$ 为序列 $a=(a_n)$ 对应的这个泛函；反过来每个 $a\in\mathbb Q^{\mathbb N}$ 都给出 $f_a\in V^*$，所以 $V^*$ 与所有 $\mathbb Q$-序列组成的空间 $\mathbb Q^{\mathbb N}$ 一一对应。于是对 $v=(v_n)\in V$，
$$
\mathrm{ev}_V(v)(f_a)=\sum_{n\in\mathbb N}v_n a_n,
$$
它只读取 $a$ 的有限多个坐标（由 $v$ 的有限支撑决定）。

现在取 $U\subset V^*$ 为有限支撑序列对应的泛函（即 $a$ 只有有限多个非零项），再取全 $1$ 序列 $\mathbf 1=(1,1,1,\ldots)$ 对应的泛函 $f_{\mathbf 1}$。若 $f_{\mathbf 1}\in U$，则 $\mathbf 1$ 只有有限多个非零项，矛盾；所以 $f_{\mathbf 1}\notin U$，$W=U\oplus\mathbb Q\cdot f_{\mathbf 1}$ 是 $V^*$ 的子空间。在 $W$ 上定义
$$
\Phi_0(u+c f_{\mathbf 1})=c\qquad(u\in U,\ c\in\mathbb Q).
$$
这是良定义的线性泛函：若 $u+c f_{\mathbf 1}=0$，由 $f_{\mathbf 1}\notin U$ 得 $c=0$，继而 $u=0$；线性由 $U$ 是子空间直接逐项验证。下面用 Zorn 引理把 $\Phi_0$ 延拓成整个 $V^*$ 上的线性泛函 $\Phi$：取 $W$ 的一组基 $B_W$——这里可显式取 $B_W=\{\delta_n:n\in\mathbb N\}\cup\{f_{\mathbf 1}\}$，其中 $\delta_n(x)=x_n$ 是第 $n$ 个坐标泛函（对应有限支撑序列，故 $U$ 由 $\delta_n$ 线性张成；$f_{\mathbf 1}\notin U$，所以 $B_W$ 线性无关且生成 $W$）。令
$$
\mathcal P=\{L\subseteq V^*:L\text{ 线性无关且 }B_W\subseteq L\},
$$
按包含排序：任一链的并仍线性无关（线性关系只涉及有限多个向量），且包含 $B_W$，所以由 Zorn 引理（等价于选择公理）得极大元 $B$；与第 7.5 节定理 7.5.1 的极大性论证相同，$B$ 生成 $V^*$，因而是包含 $B_W$ 的一组基。在 $B_W$ 上按 $\Phi_0$ 取值、在 $B\setminus B_W$ 上取 $0$，再线性延拓，得到 $\Phi\in V^{**}= (V^*)^*$。这一步正是 AC/Zorn 账本上的开销，不能省掉不提。

证明 $\Phi$ 不在 $\mathrm{ev}_V$ 的像中：若 $v=0$，则 $\Phi(f_{\mathbf 1})=1\ne0=\mathrm{ev}_V(0)(f_{\mathbf 1})$；若 $v=(v_n)\ne0$ 是有限支撑序列，取 $m$ 使 $v_m\ne0$，则 $f_{e_m}\in U$ 给出
$$
\Phi(f_{e_m})=0,\qquad \mathrm{ev}_V(v)(f_{e_m})=v_m\ne0.
$$
所以对所有 $v\in V$ 都有 $\Phi\ne\mathrm{ev}_V(v)$，$\mathrm{ev}_V$ 不是满射。

反过来，**任意**无限维向量空间有基这一事实同样用 Zorn 引理证明：考虑所有线性无关子集，按包含排序；任一链的并仍线性无关，由 Zorn 引理得极大线性无关集，再用极大性证明它生成整个空间。这里必须记 AC/Zorn 账本。上面的 $\Phi$ 反例虽然把 $V$、$V^*$ 写得很具体，最后把子空间 $W$ 上的 $\Phi_0$ 延拓到整个 $V^*$ 仍用了 Zorn 引理；这也说明为什么无限维对偶的一般论证不能假装完全构造性。

## 小例子：$\mathbb Q$ 上 $\mathbb Q^2$ 的向量空间与对偶基

设 `Q : Field` 是已构造好的有理数域，先写几个缩写：`Qc := Kc Q`，`Qzero := Kzero Q`，`Qone := Kone Q`，`Qadd := Kadd Q`，`Qmul := Kmul Q`，`Qneg := Kneg Q`。这是具体域，相等可判定，不需要排中律。

### 1. 向量空间运算

取载体 $Q^2_c:=Q_c\times Q_c$，四个运算定义为

```coq
Definition Qc : Type := Kc Q.
Definition Qzero : Qc := Kzero Q.
Definition Qone : Qc := Kone Q.
Definition Qadd : Qc -> Qc -> Qc := Kadd Q.
Definition Qmul : Qc -> Qc -> Qc := Kmul Q.
Definition Qneg : Qc -> Qc := Kneg Q.

Definition Q2c : Type := Qc * Qc.

Definition Q2_zero : Q2c := (Qzero, Qzero).

Definition Q2_add (u v : Q2c) : Q2c :=
  (Qadd (fst u) (fst v), Qadd (snd u) (snd v)).

Definition Q2_neg (v : Q2c) : Q2c :=
  (Qneg (fst v), Qneg (snd v)).

Definition Q2_scale (a : Qc) (v : Q2c) : Q2c :=
  (Qmul a (fst v), Qmul a (snd v)).
```

把 `vcarrier := Q2c`、上述四个运算与下表八条证明打包，就得到 `Q2 : VectorSpace Q`。每条公理的证明都是“分量展开，然后调用 $\mathbb Q$ 的域公理”。

| 向量空间公理 | 展开到坐标 | 用到的 $\mathbb Q$ 公理 |
| --- | --- | --- |
| `vadd_assoc` | $((x,y)+(x',y'))+(x'',y'')=(x,y)+((x',y')+(x'',y''))$ | 加法结合律 |
| `vadd_comm` | $(x+x',y+y')=(x'+x,y'+y)$ | 加法交换律 |
| `vadd_zero_l` | $(0+x,0+y)=(x,y)$ | 加法零元 |
| `vadd_neg_l` | $((-x)+x,(-y)+y)=(0,0)$ | 加法负元 |
| `vscale_one` | $(1x,1y)=(x,y)$ | 乘法单位元 |
| `vscale_mul` | $((ab)x,(ab)y)=(a(bx),a(by))$ | 乘法结合律 |
| `vscale_add_l` | $((a+b)x,(a+b)y)=(ax+bx,ay+by)$ | 乘法对加法分配律 |
| `vscale_add_r` | $(a(x+x'),a(y+y'))=(ax+ax',ay+ay')$ | 乘法对加法分配律 |

### 2. 对偶基 $dx,dy$

定义两个线性泛函 $dx(x,y)=x$、$dy(x,y)=y$。用 `Dual` 的字段写出来：

```coq
Definition dx_fun (v : Q2c) : Qc := fst v.
Definition dy_fun (v : Q2c) : Qc := snd v.

Definition dx : Dual Q Q2 := {|
  dual_fun := dx_fun;
  dual_add := fun u v => eq_refl;
  dual_scale := fun a v => eq_refl
|}.

Definition dy : Dual Q Q2 := {|
  dual_fun := dy_fun;
  dual_add := fun u v => eq_refl;
  dual_scale := fun a v => eq_refl
|}.
```

这里两条证明能写成 `eq_refl`，是因为 `Q2_add`、`Q2_scale` 按分量定义，`fst (Q2_add u v)` 与 `Qadd (fst u) (fst v)` 定义相等，`snd` 同理；在纸上检查时就是展开定义。若把 `Q2` 的运算换成不按分量定义的其他表示，这两条证明就要真的写改写链。

令 $e_1=(1,0)$、$e_2=(0,1)$。直接计算得

| 配对 | $dx$ | $dy$ |
| --- | ---: | ---: |
| $e_1=(1,0)$ | $dx(e_1)=1$ | $dy(e_1)=0$ |
| $e_2=(0,1)$ | $dx(e_2)=0$ | $dy(e_2)=1$ |

所以 $dx,dy$ 是对偶基。验证如下：任取 $f\in(\mathbb Q^2)^*$（也就是 `Dual Q Q2` 的居民），令 $a=f(e_1)$、$b=f(e_2)$。对任意 $v=(x,y)$，在 $\mathbb Q^2$ 中
$$
(x,y)=x\cdot e_1+y\cdot e_2
$$
（展开右边即 $(x\cdot1+y\cdot0,x\cdot0+y\cdot1)=(x,y)$）。用 $f$ 的线性：
$$
f(x,y)=x f(e_1)+y f(e_2)=x a+y b=a\,dx(x,y)+b\,dy(x,y).
$$
因此 $f=a\,dx+b\,dy$；而若 $a\,dx+b\,dy=0$，分别作用在 $e_1,e_2$ 上得 $a=0,b=0$，所以表示唯一。于是 $dx,dy$ 张成且线性无关，确实是对偶基；$\dim_{\mathbb Q}(\mathbb Q^2)^*=2=\dim_{\mathbb Q}\mathbb Q^2$。这里只用了有限个向量和 $\mathbb Q$ 的域运算，没有 AC，也没有 LEM。

## 逻辑账本与常见坑

> [!IMPORTANT] 哪一步请了经典原则
> 1. **不需要 AC/LEM 的部分（在给定基等显式数据后）**：`Ring`、`Field`、`VectorSpace`、`Dual` 的记录签名本身；$\mathbb Q^2$ 的八个向量空间公理检查；$dx,dy$ 的对偶基验证；有限支撑序列空间中 $V^*\cong\mathbb Q^{\mathbb N}$ 的对应与 $\Phi_0$ 在 $W$ 上的线性验证；有限维 $\mathrm{ev}$ 同构在**给定一组基后**的代数计算。把 $\Phi_0$ 延拓到整个 $V^*$ 才用到 AC/Zorn。
> 2. **排中律/可判定相等/经典逻辑的部分**：若要把 `inv` 写成“先判定 $x=0$ 再分支”的全函数，需要对每个 $x$ 有 `{x=0}+{x<>0}`；一般域没有可判定相等时，经典数学用 LEM 补上，构造性数学则保留假设 `x <> 0` 或改用正分离。本项目的 `Field` 记录没有在公理里偷偷用 LEM。另外，$\mathbb Q^2$ 等具体计算因 $\mathbb Q$ 相等可判定而不需要 LEM，但一般有限维空间“取基”按 7.4 节账本使用经典逻辑/LEM（在 CIC 中若要避免，需把有限基作为额外数据）；无限维反例中分 $v=0/v\ne0$、在基 $B$ 上按 $b=\beta$ 分段定义 $\varphi$ 以及最后的反证，也使用经典逻辑（LEM），因此该反例在 ZFC 中陈述。
> 3. **函数外延性与证明无关性（记录相等）**：把 `Dual K V` 逐点打包成 `VectorSpace K`、证明有限维 $\mathrm{ev}$ 同构的满射以及用记录相等书写向量空间公理时，需要函数外延性公理（CIC/Coq 中不是基本规则，见附录 B）与 `Prop` 字段的证明无关性（或改为在 `Dual K V` 上使用逐点相等/setoid 相等谓词）。本项目按教学伪 Coq 约定**显式采用函数外延性与 `Prop` 证明无关性公理**；若在纯 CIC 中形式化，应改用 setoid/逐点相等，不能把定义相等当作函数外延性。
> 4. **用 Zorn 引理/选择公理的部分**：任意（尤其无限维）向量空间存在基；任意线性无关集延拓成基（把含给定线性无关集的线性无关集族按包含排序用 Zorn 引理取极大元）；由此定义足够多的线性泛函并证明 ZFC 中 $\mathrm{ev}_V$ 单射；把有限支撑序列空间反例中的 $\Phi_0$ 从 $W$ 延拓到整个 $V^*$；无限维 $\mathrm{ev}_V$ 不满的一般论证、连续对偶的 Hahn–Banach 延拓。记入全册 AC/Zorn 账本（附录 B）。
> 5. **证明擦除**：`Prop` 证明在抽取时擦除，不代表写记录时可以省略证明字段，也不代表证明无关性能替代类型检查。抽取后的程序只保留 `carrier`、运算与 `dual_fun` 等数据。

常见坑：

- 把 `x <> 0` 当成 `bool` 或 `Prop` 的“可判定非零”；`x <> 0` 本身不给你算法去分支。
- 把逐点相等当成定义相等，或把记录相等当成免费：CIC 中需要函数外延性/证明无关性公理，或改用逐点相等/setoid。
- 把 `Dual K V` 直接当成已经打包好的 `VectorSpace K`；必须补逐点运算与八条证明，虽然这些证明是例行公事。
- 在 `VectorSpace` 里用另一个域 `K'` 的标量乘进 `vcarrier`；类型检查器会拒绝，因为 `Kc K'` 与 `Kc K` 不是同一个类型。
- 把 `Ring` 默认成交换环，或把 `Field` 的底层 `Ring` 忘记加乘法交换；本例的 `Ring` 不默认交换，交换性明确放在 `Field` 的 `mul_comm` 字段里。
- 把 `Set` 当成 ZFC 集合；在 CIC 里它是可计算数据的排序，`Q2c` 与 `Qc` 都住在数据层。
- 用 `Type : Type` 把所有结构一次性塞进一层；宇宙层级正是为了阻止这种自指循环。

## 动手实践：做一张双色字段卡

1. 取一张 A3 纸，中间竖分成两栏：左栏写“数据字段（Type/Set）”，右栏写“证明字段（Prop）”。把 `Ring`、`Field`、`VectorSpace`、`Dual` 的字段名分别贴/写到对应栏；标出每个字段引用了哪些前面的字段。
2. 用红笔沿着 `Dual K V -> K` 画出 `dual_fun`、`dual_add`、`dual_scale` 三条依赖；检查两条线性公理里用的是不是同一个 `V` 的 `vadd/vscale` 和同一个 `K` 的 `Kadd/Kmul`。
3. 在另一张纸上画 $\mathbb Q^2$ 的“坐标格”，写出 $e_1,e_2,dx,dy$ 的配对表；用箭头演示任意 $f$ 如何由 $a=f(e_1)$、$b=f(e_2)$ 决定。
4. 做一个“擦除实验”：把 `Ring` 记录里的所有 `Prop` 字段划掉，只留下数据字段，问自己“运行时还能做加法吗？还能保证加法结合吗？”——前一问能，后一问不能，但类型检查时必须有这些证明字段。
5. 在卡片底部写四行账本：哪一行用了 LEM/经典逻辑、哪一行用了函数外延性或证明无关性公理（或改用 setoid）、哪一行用了 AC/Zorn、哪一行是显式有限计算。

## 检查清单

- [ ] `Ring` 不假设乘法交换，`Field` 明确写出 `mul_comm`、`zero_neq_one`、`inv`、`mul_inv_l`。
- [ ] `VectorSpace` 的 `vscale` 与公理都引用同一个 `K : Field`，没有混用载体或运算。
- [ ] `Dual` 的 `dual_fun` 类型是 `V.(vcarrier) -> Kc K`，`dual_add` 与 `dual_scale` 的量词和方向正确。
- [ ] 能说出 `Prop`/`Set`/`Type` 的区别、证明擦除、证明无关性与宇宙层级；知道函数外延性/证明无关性需公理或 setoid，不写 `Type : Type`。
- [ ] 有限维 $\mathrm{ev}$ 同构证明写清基、对偶基、单射与满射，并注明“给定基”前提及取基的 LEM 账；无限维反例中 $V^*\cong\mathbb Q^{\mathbb N}$、$\Phi_0$ 的延拓、经典逻辑/LEM 与 AC/Zorn 账本分开。
- [ ] $\mathbb Q^2$ 八条公理有逐分量理由；$dx,dy$ 的 record 证明与对偶基唯一性都检查。
- [ ] 没有声称伪代码能直接编译；没有把 `Prop` 证明换成 `bool`。

## 评分表

| 维度 | 分值 | 评分要点 |
| --- | ---: | --- |
| Ring 与 Field 签名 | 20 | 载体、运算、环公理、交换性、$0\ne1$、非零逆元条件准确；不把逆元误写到 0 |
| VectorSpace 与 Dual 签名 | 20 | 依赖类型一致；线性公理方向正确；配对与逐点向量空间结构说清 |
| Prop/Set/Type 与擦除 | 20 | 区分数据/证明、抽取擦除、证明无关、宇宙层级；能解释为什么证明字段仍要写；交代函数外延性/证明无关性公理或 setoid 替代 |
| 有限维/无限维对照与账本 | 15 | 有限维 $\mathrm{ev}$ 同构证明完整（注明给定基与取基的 LEM 账）；无限维反例与泛函延拓正确；AC/Zorn/LEM 记账准确 |
| $\mathbb Q^2$ 小例子 | 15 | 八条公理逐分量检验；$dx,dy$ 对偶基与唯一表示写清 |
| 表达与答辩 | 10 | 双色卡清楚；能现场判断一个字段住 `Prop` 还是 `Type`；诚实说明未上机编译 |

六项合计 $20+20+20+15+15+10=100$ 分；进阶部分最多加 $8$ 分（总分不超过 $100$）。把 `Field` 的逆元写成全元素可逆、漏掉 `x <> zero`，或把 `Dual` 当成不用验证线性的任意函数空间，相关核心分按错误处理。

## 小试牛刀

1. 对下列字段，分别回答“最外层住 `Prop` 还是 `Type`/`Set`”“是数据还是证明”：`carrier`、`add`、`add_assoc`、`inv`、`mul_inv_l`、`dual_fun`、`dual_add`。
2. 为什么 `Field` 的逆元公理必须带 `x <> zero`？如果坚持对所有 $x$ 都要求 `mul (inv x) x = one`，会推出什么矛盾？把 `x <> zero` 展开成否定等式，并说明若要写“先判断是否为零再分支”的 `inv` 需要什么额外原则。
3. 宇宙层级：如果 `carrier : Type@{i}`，`Ring` 至少应住在哪一层？为什么不能把 `Ring` 也放进 `Type@{i}` 却仍允许任意 `carrier`？如果把 `carrier` 限制为 `Set`，`Ring` 可以放在哪一层？
4. 对 `Dual K V` 写出逐点零元、逐点负元、逐点加法、逐点数乘的函数表达式；要证明它配上这些运算成为 `VectorSpace K`，至少列出四条需要检查的公理，并说明证明时用到哪些字段。
5. 在 $\mathbb Q^2$ 上，$f(x,y)=3x-2y$。求 $a=f(e_1)$、$b=f(e_2)$，把 $f$ 写成 $a\,dx+b\,dy$，并验证 $f(4,5)=a\,dx(4,5)+b\,dy(4,5)$。
6. 设 $V=\mathbb Q^{(\mathbb N)}$ 为有限支撑序列空间，用 $f_a(x)=\sum_n a_n x_n$ 把 $V^*$ 与所有 $\mathbb Q$-序列 $a=(a_n)$ 对应。
   (1) 判断：$F(x)=\sum_n x_n$ 是 $V^*$ 的居民还是 $V^{**}$ 的居民？为什么直接写“$F=\mathrm{ev}_V(v)$ 推出矛盾”是类型错误？
   (2) 在 $V^*$ 中取 $U=\mathbb Q^{(\mathbb N)}$ 与全 $1$ 序列 $\mathbf 1$ 对应的泛函 $f_{\mathbf 1}$，在 $W=U\oplus\mathbb Q f_{\mathbf 1}$ 上定义 $\Phi_0(u+c f_{\mathbf 1})=c$。说明怎样用 Zorn 引理得到 $\Phi\in V^{**}$ 且 $\Phi\notin\operatorname{im}\mathrm{ev}_V$。
   (3) 指出上述哪一步用了 AC，哪一部分只是显式计算；为什么有限维 $\mathbb Q^2$ 例子的对偶基验证不需要 AC。
7. 解释：`Prop` 证明字段抽取时擦除，为什么写 `Ring` 时还不能省略 `add_assoc`？证明无关性与抽取擦除各解决什么问题，不解决什么问题？

> [!SUCCESS]- 答案与提示
> 1. `carrier`：是类型数据，本身 `carrier : Type`，最外层住在 `Type`（其居民是数据，不是证明）；`add`：函数数据，类型 `carrier -> carrier -> carrier`，最外层 `Type`；`add_assoc`：等式命题，最外层 `Prop`，是证明字段；`inv`：函数数据 `carrier -> carrier`，最外层 `Type`；`mul_inv_l`：带假设的等式命题，最外层 `Prop`，是证明字段；`dual_fun`：函数数据 `vcarrier -> Kc K`，最外层 `Type`；`dual_add`：等式命题，最外层 `Prop`，是证明字段。判断口诀：先看最外层类型是不是以 `Prop` 收尾，不要被字段名里的“证明”或“运算”误导；返回数据类型的函数本身是数据。
> 2. 若对 $x=0$ 也要求 `mul (inv 0) 0 = one`，由环公理可证 $0\cdot y=0$：$0\cdot y=(0+0)\cdot y=0\cdot y+0\cdot y$，两边加 $-(0\cdot y)$ 得 $0\cdot y=0$。取 $y=\mathrm{inv}(0)$ 得 $0\cdot\mathrm{inv}(0)=0$；在 `Field` 中乘法交换，故 $(\mathrm{inv}\,0)\cdot0=0$，与 $(\mathrm{inv}\,0)\cdot0=1$ 一起推出 $0=1$，与 `zero_neq_one` 矛盾。故只能要求 $x\ne0$ 时 `mul (inv x) x = one`。展开为 `(x = zero) -> False`（在 CIC 中 `x <> zero` 就是 `x = zero -> False`）。若想定义全函数 `inv` 并在 $x=0$ 时返回 $0$、否则返回逆元，就需要对每个 $x$ 有判定 `{x = zero} + {x <> zero}`（可判定相等）或使用排中律/经典选择来做分支；对 $\mathbb Q$ 这个判定是构造性可给的，对一般域则不能假设。
> 3. `carrier : Type@{i}` 表示 `carrier` 是宇宙 `Type@{i}` 里的一个类型，而 `Type@{i}` 本身住在 `Type@{i+1}`；`Record Ring` 的字段中包含 `carrier : Type@{i}`，所以 `Ring` 至少住在 `Type@{i+1}`。若硬把 `Ring` 放在 `Type@{i}`，其构造子就要接受一个类型为 `Type@{i}` 的参数，但 `Type@{i}` 本身住在 `Type@{i+1}`，放进去需要 `Type@{i} : Type@{i}`，这正是 `Type : Type` 的自指循环，违背宇宙层级 `Type@{i} : Type@{i+1}`。若限制 `carrier : Set`，因为 `Set : Type`，`Ring` 可以放在 `Type` 层（高于 `Set` 的那一层），不必对每个小类型再单独升一级；这就是“小载体用 `Set`、一般情形用宇宙多态 `Type`”的常见取舍。
> 4. 逐点零元：`dual_zero := fun _ : V.(vcarrier) => Kzero K`；逐点负元：`dual_neg f := fun v => Kneg K (f.(dual_fun) v)`；逐点加法：`dual_plus f g := fun v => Kadd K (f.(dual_fun) v) (g.(dual_fun) v)`；逐点数乘：`dual_smul a f := fun v => Kmul K a (f.(dual_fun) v)`。打包成 `VectorSpace K` 时，`vcarrier := Dual K V`，还需要至少检查：加法结合律、加法交换律、零元律、负元律、数乘单位律、数乘结合律、数乘对向量加法分配、数乘对标量加法分配（任列四条即可）。证明方法：全部在点 $v$ 上展开，例如 $(f+g)(v+w)=f(v+w)+g(v+w)=f(v)+f(w)+g(v)+g(w)=(f+g)(v)+(f+g)(w)$，其中前两步用 `f.(dual_add)`、`g.(dual_add)`，最后一步用 $K$ 的加法交换/结合；标量分配用 `f.(dual_scale)`、`g.(dual_scale)` 与 $K$ 的乘法分配律。最后用函数外延性与 `Prop` 证明无关性（或按账本改用逐点相等/setoid）把逐点相等变成 `Dual K V` 中相等。
> 5. $e_1=(1,0)$，$e_2=(0,1)$，所以 $a=f(e_1)=3\cdot1-2\cdot0=3$，$b=f(e_2)=3\cdot0-2\cdot1=-2$。于是 $f(x,y)=3x-2y=3\,dx(x,y)-2\,dy(x,y)$，即 $f=3\,dx-2\,dy$。在 $(4,5)$ 处：$f(4,5)=3\cdot4-2\cdot5=12-10=2$；右边 $3\,dx(4,5)-2\,dy(4,5)=3\cdot4-2\cdot5=2$，一致。
> 6. (1) $F(x)=\sum_n x_n$ 的自变量 $x\in V$ 是有限支撑序列，所以 $F$ 是 $V$ 上的线性泛函，即 $F=f_{\mathbf 1}\in V^*$（对应全 $1$ 序列），不是 $V^{**}$ 的居民。$V^{**}$ 的居民必须以 $V^*$ 的元素（泛函）为自变量；因此直接比较 $F$ 与 $\mathrm{ev}_V(v)\in V^{**}$ 是类型错误——两者根本不在同一个空间中。
> (2) 如正文，对任意 $f_a\in V^*$ 有 $\mathrm{ev}_V(v)(f_a)=\sum_n v_n a_n$。全 $1$ 序列对应的 $f_{\mathbf 1}$ 不在 $U=\mathbb Q^{(\mathbb N)}$ 中（否则 $\mathbf 1$ 只有有限个非零项），故 $W=U\oplus\mathbb Q f_{\mathbf 1}$ 是 $V^*$ 的子空间，$\Phi_0(u+c f_{\mathbf 1})=c$ 是 $W$ 上良定义的线性泛函。用 Zorn 引理把 $W$ 的一组基延拓成 $V^*$ 的基，在新增基向量上规定 $\Phi$ 为 $0$，在 $W$ 的基向量上按 $\Phi_0$ 取值，再线性延拓得 $\Phi\in V^{**}$。若 $v=0$，则 $\Phi(f_{\mathbf 1})=1\ne0=\mathrm{ev}_V(0)(f_{\mathbf 1})$；若 $v=(v_n)\ne0$ 有限支撑，取 $m$ 使 $v_m\ne0$，则 $\Phi(f_{e_m})=0$（因为 $f_{e_m}\in U$）而 $\mathrm{ev}_V(v)(f_{e_m})=v_m\ne0$。所以对所有 $v\in V$ 都有 $\Phi\ne\mathrm{ev}_V(v)$，$\Phi\notin\operatorname{im}\mathrm{ev}_V$。
> (3) 用 AC 的确切步骤是最后的延拓：对含 $B_W$（取 $W$ 的一组显式基）的线性无关集族用 Zorn 引理取极大元，得到 $V^*$ 的一组基，从而把 $W$ 上的线性泛函 $\Phi_0$ 延拓到整个 $V^*$。$V=\mathbb Q^{(\mathbb N)}$ 有显式基 $e_n$、$V^*$ 与 $\mathbb Q^{\mathbb N}$ 的对应、以及 $\Phi_0$ 在 $W$ 上的线性，都是直接公式，不需要 AC；但“真子空间上的泛函一定能延拓到全空间”在无限维正是 Zorn/AC 的用场；反例证明中分 $v=0/v\ne0$、在基上按 $b=\beta$ 分段定义 $\varphi$ 与反证使用经典逻辑（LEM）。有限维 $\mathbb Q^2$ 只有有限个基向量和有限个系数，对偶基由 $dx(e_i)=\delta_{1i}$、$dy(e_i)=\delta_{2i}$ 直接验证，不需要选择公理或排中律。
> 7. 抽取擦除只发生在把程序从证明中提取出来时：`Prop` 证明不参与运行时计算，所以抽取后的代码只保留 `carrier`、`add` 等数据。但写 `Ring` 记录时类型检查器必须看到 `add_assoc` 的证明项，才能确认这个记录确实是环；缺了它，`Record` 的类型不完整，程序根本没有通过类型检查，也就无从抽取。证明无关性保证同一命题的不同证明在逻辑上不被区分、抽取时可安全擦除；它不提供你没写出来的证明，也不替你做类型检查，更不意味着公理可以口头默认。若想要可计算数据的相等判断，另外需要可判定相等，而不是拿证明无关性来当判定算法。
