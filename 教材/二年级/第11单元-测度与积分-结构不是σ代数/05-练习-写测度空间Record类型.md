# 11.5 练习：用 Record 写一个“测度空间”的类型签名，只写字段类型，不写证明

这一节不动手证定理，只练签名。Record 声明的每一行都是“你要交给我的东西”；字段类型写对了，证明义务就排好队了。

我们先把前两节的东西合起来。一个测度空间，底下是可测空间的结构，上面是只对可测集定义的测度。把 `carrier`、`measurable`、公理和 `measure` 平铺在一个记录里，模板如下：

```coq
Record MeasureSpace : Type := {
  carrier : Type;
  measurable : (carrier -> Prop) -> Prop;

  measurable_empty :
    measurable (fun _ => False);
  measurable_complement :
    forall A : carrier -> Prop,
      measurable A -> measurable (fun x => ~ A x);
  measurable_union :
    forall A : nat -> carrier -> Prop,
      (forall n : nat, measurable (A n)) ->
      measurable (fun x => exists n : nat, A n x);
  measurable_intersection :
    forall A : nat -> carrier -> Prop,
      (forall n : nat, measurable (A n)) ->
      measurable (fun x => forall n : nat, A n x);
  measurable_iff :
    forall A B : carrier -> Prop,
      measurable A ->
      (forall x : carrier, A x <-> B x) ->
      measurable B;

  measure :
    forall A : carrier -> Prop, measurable A -> NNReal;
  measure_empty :
    eq_NN (measure (fun _ => False) measurable_empty) zero_NN;
  measure_ext :
    forall (A B : carrier -> Prop)
           (hA : measurable A) (hB : measurable B),
      (forall x : carrier, A x <-> B x) ->
      eq_NN (measure A hA) (measure B hB);
  measure_additive :
    forall (A : nat -> carrier -> Prop)
           (hA : forall n : nat, measurable (A n)),
      pairwise_disjoint A ->
      SumTo (fun n : nat => measure (A n) (hA n))
            (measure (fun x => exists n : nat, A n x)
                     (measurable_union A hA))
}.
```

这里用了几个缩写：`eq_NN` 是 `NNReal` 的命题相等，`zero_NN` 是零元，`SumTo u l` 是“部分和序列 `sum_fin n u` 收敛到 `l`”（即 `tendsto_NN (fun n => sum_fin n u) l`）。`measure_empty` 里那个 `measurable_empty` 是同一个记录里前面的字段，这种“后面字段引用前面字段”的依赖，在第 10 单元的 `coherent` 里已经见过。`measurable_iff` 与 `measure_ext` 是外延性字段：前者允许逻辑等价的可测谓词互相替换，后者要求逻辑等价的可测谓词测度相等；在 CIC 里谓词逻辑等价不自动等于函数相等，所以这两条不能省。

## 怎么读这个模板

模板里的字段可以分成三组。第一组只有一行 $\textcolor{blue}{\mathrm{carrier}:\mathrm{Type}}$，它是底下承载对象的类型，住在数据层。第二组从 `measurable` 到 `measurable_iff`，描述“哪些谓词可测”：$\textcolor{red}{\mathrm{measurable}:(\mathrm{carrier}\to\mathrm{Prop})\to\mathrm{Prop}}$ 本身是函数，下面五条是它必须满足的命题；空集、补集、可数并、可数交、等价谓词替换各占一行，每条都是“如果你交来可测的原料，我就还你可测的成品”的函数类型，但最外层以 `Prop` 收尾，所以它们是证明义务。第三组从 `measure` 到 `measure_additive`，描述测度：先是一个返回 `NNReal` 的依赖函数 $\textcolor{green}{\mathrm{measure}:\forall A,\ \mathrm{measurable}\ A\to\mathrm{NNReal}}$，再是空集测度为零、外延性（逻辑等价谓词同测度）和可数可加三条命题。

写这种 Record 时，顺序不能乱。`measurable` 必须在五条可测性公理前面，因为后者的类型要用它；`measure` 必须在 `measure_empty` 前面，因为后者要谈到 `measure`；`measure_additive` 又依赖前面的 `measurable_union` 作为并集可测的证明。你当然可以把独立的 `MeasurableSpace` 单独拆成一个记录，再让 `MeasureSpace` 把它作为字段或参数，效果一样，只是字段路径长一点。本题为了练习签名，把它们平铺在一起。

## 五道练习

1. **默写 `MeasurableSpace` 的字段。** 不看上面的模板，写出一个独立 `MeasurableSpace` record 的字段名和字段类型：`carrier`、`measurable`、空集、补集、可数并、可数交、逻辑等价替换。只写类型，不写证明体。

2. **解释 `measure` 为什么依赖证明。** 如果把字段改成
   ```coq
   measure : (carrier -> Prop) -> NNReal
   ```
   会发生什么？请从“能不能测不可测集”和“类型检查器能不能拦住”两方面回答。再说明子类型写法 `measure : measurable_set X -> NNReal` 和现在写法的关系。

3. **判断住在 `Prop` 还是 `Type`。** 对下面的项目，分别回答“它是数据/函数，还是命题或证明”，以及最外层类型住在 `Prop` 还是 `Type`：
   - `carrier`
   - `measurable`
   - `measurable_empty`
   - `measurable_complement`
   - `measure`
   - `measure_ext`
   - `measure_additive`
   
   提示：`measurable : (carrier -> Prop) -> Prop` 是一个函数，它的输出才是命题；不要因为它叫 `measurable` 就把整个字段说成 `Prop`。

4. **检查宇宙层级。** 假设 `carrier : Type@{i}`。`MeasurableSpace` 和 `MeasureSpace` 的完整类型应该写在哪一层？为什么不能把所有可能的 `carrier` 都塞进同一个固定的 `Type` 里，还说 `MeasureSpace : Type`？用一两句话说明宇宙层级在这里挡住了什么。

5. **补 `PointMass` 离散测度的签名。** 给定可测空间 `X` 和点 `x0 : X.(carrier)`，想定义“点质量”测度：可测集 $A$ 的测度在 $x_0\in A$ 时是 $1$，否则是 $0$。只写依赖函数签名，不写实现和证明：
   ```coq
   (* 只写签名，不写定义体 *)
   point_mass :
     forall (X : MeasurableSpace) (x0 : X.(carrier)),
       (dec : forall A : X.(carrier) -> Prop,
                X.(measurable) A -> {A x0} + {~ A x0}) ->
       forall A : X.(carrier) -> Prop,
         X.(measurable) A -> NNReal.
   ```
   解释参数 `dec` 为什么不能省：`A x0` 是命题，不是布尔值，没有 `dec` 就不能在 `one_NN` 和 `zero_NN` 之间选择。这个限制与前面的指示函数是同一个构造性墙。

动笔前给几条不剧透的提示。第 1 题默写时，先写 `carrier` 和 `measurable`，再写五条可测性公理（空集、补集、可数并、可数交、逻辑等价替换）；每条公理都问自己：输入是什么谓词/谓词族？结论是哪个谓词可测？`~` 和 `exists`、`forall` 分别代表补集、可数并、可数交；最后一条是外延性替换。第 2 题可以想象一个不可测的谓词 `A`：如果 `measure` 不要求证明，`measure A` 就成了一个合法项，类型系统再也看不出它越界了。第 3 题不要只看名字，要看“最外层类型”；一个函数返回 `Prop`，函数本身仍然住在 `Type`。第 4 题把 `carrier` 的宇宙下标写出来，再数 Record 要比它高一层；如果你把 `MeasureSpace` 也放进同一层，就会得到“类型包含自身”的循环。第 5 题只要求写出 `point_mass` 的签名；如果你多写一行“它满足可数可加”，那也只是一条待证命题，不是靠“点质量当然可数可加”混过去的。

```mermaid
flowchart TD
    MS["MeasureSpace : Type"] --> C["carrier : Type（数据）"]
    MS --> M["measurable : 函数，输出 Prop"]
    M --> AX["空集 / 补 / 可数并 / 可数交 / 等价替换：Prop 字段"]
    MS --> Q["measure : forall A, measurable A -> NNReal（数据）"]
    Q --> QX["measure_empty / measure_ext / measure_additive：Prop 字段"]
    style C fill:#dbeafe,stroke:#2563eb
    style AX fill:#fee2e2,stroke:#dc2626
    style QX fill:#dcfce7,stroke:#16a34a
```

> [!TIP] 签名自查
> 每个字段问三句：它接受什么？它返回什么？它引用的证明是不是同一个 `carrier` 和同一个 `measurable` 的？能回答这三句，Record 就写稳了。

> [!SUCCESS]- 答案与提示
> 1. 独立的 `MeasurableSpace` 记录可写成：
> ```coq
> Record MeasurableSpace : Type := {
>   carrier : Type;
>   measurable : (carrier -> Prop) -> Prop;
>   contains_empty : measurable (fun _ => False);
>   closed_complement :
>     forall A : carrier -> Prop,
>       measurable A -> measurable (fun x => ~ A x);
>   closed_countable_union :
>     forall A : nat -> carrier -> Prop,
>       (forall n : nat, measurable (A n)) ->
>       measurable (fun x => exists n : nat, A n x);
>   closed_countable_intersection :
>     forall A : nat -> carrier -> Prop,
>       (forall n : nat, measurable (A n)) ->
>       measurable (fun x => forall n : nat, A n x);
>   closed_iff :
>     forall A B : carrier -> Prop,
>       measurable A ->
>       (forall x : carrier, A x <-> B x) ->
>       measurable B
> }.
> ```
> 2. 改成 `measure : (carrier -> Prop) -> NNReal` 后，`measure A` 对任意谓词 `A` 都是合法项，包括不可测的 `A`；类型检查器不再要求 `hA : measurable A`，无法拦住“对不可测集取测度”，测度就可能越界。子类型写法 `measure : measurable_set X -> NNReal`（`measurable_set X := { A : carrier -> Prop | measurable A }`）把 `A` 和证明 `hA` 一起放进 `⟨A, hA⟩`，调用 `measure ⟨A, hA⟩` 仍必须交出可测性证明，所以约束一样严格；它与柯里化写法通过 `measure ⟨A, hA⟩ = measure A hA` 和 `fun A hA => measure ⟨A, hA⟩` 互相转换。
> 3. `carrier`：是类型/数据字段，住在 `Type`（`carrier : Type`，不是命题）；`measurable`：是函数（数据），类型 `(carrier -> Prop) -> Prop` 住在 `Type`，它应用到具体谓词后的输出才是 `Prop`；`measurable_empty`：是命题（证明字段），类型 `measurable (fun _ => False)` 住在 `Prop`；`measurable_complement`：是命题（证明字段），类型 `forall A : carrier -> Prop, measurable A -> measurable (fun x => ~ A x)` 是以 `Prop` 收尾的依赖函数类型，整体住在 `Prop`（其居民是证明，可当函数使用）；`measure`：是依赖函数（数据），类型 `forall A : carrier -> Prop, measurable A -> NNReal` 住在 `Type`；`measure_ext`：是命题（证明字段），类型以 `Prop` 收尾，住在 `Prop`；`measure_additive`：是命题（证明字段），类型以 `Prop` 收尾，住在 `Prop`。
> 4. 若 `carrier : Type@{i}`，则 `carrier -> Prop` 住在 `Type@{i}` 附近，`MeasurableSpace` 和 `MeasureSpace` 的完整类型应写在更高的 `Type@{i+1}`（至少比 `carrier` 高一层）。因为它们都有字段 `carrier : Type@{i}`（类型本身作为字段），按宇宙规则 `Type_i : Type_{i+1}`，包含该字段的记录必须往上走一层。不能把所有可能的 `carrier` 都塞进同一个固定的 `Type` 还声称 `MeasureSpace : Type`（同一层），否则会要求 `Type_i : Type_i` 式的类型包含自身，宇宙层级正是用来挡住这种自指循环、避免宇宙不一致。
> 5. `point_mass` 的签名就是题中给出的依赖函数类型（`forall (X : MeasurableSpace) (x0 : X.(carrier)), (dec : forall A, X.(measurable) A -> {A x0} + {~ A x0}) -> forall A, X.(measurable) A -> NNReal`）；`dec` 不能省，因为 `A x0 : Prop` 是命题，不是布尔值，CIC 一般不允许对 `Prop` 直接分支去返回数据 `NNReal`（不能写 `if A x0 then one_NN else zero_NN`）。`dec` 住在数据层，给出 `{A x0} + {~ A x0}` 的判定证据；有了它才能对 `dec A hA` 做 `match`：`left _` 返回 `one_NN`，`right _` 返回 `zero_NN`，这与 11.3 的指示函数需要 `decA` 是同一道构造性墙。这里把 `dec` 放在 `A` 之前，表示先选定一个对 `x0` 处所有可测谓词统一的判定接口（加强版）；若允许每次对具体 `A` 再交判定证据，可把 `dec` 移到 `A`、`hA` 之后，但那是另一个更弱的接口。

做完这五题，再去看一眼一年级和二年级的地基对照。
