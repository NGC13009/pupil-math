# 项目B：定义一个“全 1 流”，证明它的 head 是 1

项目B是“无限与观察”展位。这里的“全 1 流”不是把一长串 $1$ 抄到纸的尽头，也不是先有一个无限长的列表再从中取数；它是一个余归纳类型里的项，你可以一直对它做 `hd` 和 `tl` 两种观察，每次看到的 `hd` 都是 $1$。展品要做的事很小：定义 `ones`，证明 `hd ones = 1`，再把“每个观察都是 $1$”和双模拟说清楚。

## 任务与流类型

沿用第8单元的记录式写法，流的字段就是两种观察：

```coq
CoInductive Stream (A : Type) : Type :=
  { hd : A
  ; tl : Stream A }.
```

这里没有 `nil`，也没有“最后一个元素”。一个 `Stream A` 的项永远可以继续观察下去。`{| hd := a; tl := s |}` 是流的记录构造子；`hd` 和 `tl` 是投影，不是“把流拆成两半拿走”，而是问它“现在吐什么”和“下一时刻是谁”。全 1 流用 `CoFixpoint` 定义：

```coq
CoFixpoint ones : Stream nat :=
  {| hd := 1
   ; tl := ones |}.
```

$\textcolor{blue}{\mathsf{ones}:\mathsf{Stream}\ \mathsf{nat}}$ 不是“已经写完的无限个 1”，而是一个按规则展开的对象：展开一层，`hd` 字段是 `1`，`tl` 字段又是 `ones`。递归调用 `ones` 出现在记录构造子的 `tl` 字段里，受构造子保护（guarded），所以 `CoFixpoint` 接受它。如果把定义写成 `CoFixpoint bad : Stream nat := tl bad`，递归调用没有被构造子包住，类型检查器会拒绝，因为观察一步还看不到构造子形状。

## 把等式证出来

证明 `hd ones = 1` 和可选的 `tl ones = ones` 靠的是归约，不是真去数前几项：

```coq
Lemma hd_ones : hd ones = 1.
Proof. reflexivity. Qed.

Lemma tl_ones : tl ones = ones.
Proof. reflexivity. Qed.
```

为什么 `reflexivity` 能行？把 `hd ones` 里的 `ones` 展开一层，得到记录构造子 `{| hd := 1; tl := ones |}`；对构造子做 `hd` 投影，直接返回 `1`。所以两边归约到同一个项，$\textcolor{red}{\mathsf{hd}\ \mathsf{ones}\equiv 1}$ 是定义相等，等式证明用 `eq_refl` 就够。`tl ones` 同理归约回 `ones`。这里小心：`tl ones = ones` 只对这条具体定义的流成立，不是“所有流都满足 `tl s = s`”；交替流的下一时刻就翻面了。

再把“任意有限次观察都看到 1”写成观察函数。第8单元用 `nth`，它递归的是观察次数 `n`，不是递归流：

```coq
Fixpoint nth (A : Type) (n : nat) (s : Stream A) : A :=
  match n with
  | O => hd s
  | S k => nth A k (tl s)
  end.
```

对 `nth` 证明：对任意 `n : nat`，`nth nat n ones = 1`。把这条结论记作 `nth_ones : forall n : nat, nth nat n ones = 1`，然后对 $n$ 归纳。地基 $n=O$：`nth nat O ones` 归约到 `hd ones`，由 `hd_ones` 等于 $1$。递推：任取 $k$ 并假设 `IH : nth nat k ones = 1`；`nth nat (S k) ones` 按定义归约为 `nth nat k (tl ones)`，把 `tl_ones` 改写进去得到 `nth nat k ones`，正好是归纳假设。结论是 $\textcolor{green}{\forall n:\mathsf{nat},\ \mathsf{nth}\ \mathsf{nat}\ n\ \mathsf{ones}=1}$。

> [!WARNING] 别用“我看了前十项”代替证明
> 手动展开十次，或者打印 `take 10 ones`，都只是在检查有限个观察。`nth_ones` 里的 $n$ 是任意自然数，归纳法一次覆盖所有有限观察；这和“把无限项全算完”是两件不同的事。

## 双模拟：观察等价怎么记

除了用 `nth` 逐点看，还可以把“两个流观察起来一样”写成余归纳关系：

```coq
CoInductive bisim {A : Type} : Stream A -> Stream A -> Prop :=
| bisim_step : forall s t : Stream A,
    hd s = hd t ->
    bisim (tl s) (tl t) ->
    bisim s t.
```

读法：要证 `bisim s t`，交出头相等的证明，再交出尾仍然双模拟的证明；这个要求可以无限继续。`bisim ones ones` 可由 `bisim_step` 余递归地造出来，因为头和尾都保持原样。它是“最大双模拟”，抓住的是观察行为。

要留神：`bisim` 住在 `Prop` 里，是余归纳命题，不是定义相等，也不是自动等于 `eq`。$\textcolor{red}{\forall s\,t,\ \mathsf{bisim}\ s\ t\to s=t}$ 是一条额外的流外延原则，不能白拿。本题的 `tl ones = ones` 之所以直接成立，是因为它由归约已经定义相等，和一般双模拟是两回事。`bisim` 关心的是“每次观察都对得上”；`eq` 关心的是“两个项在类型论里相等”，两者不能互相冒充。

```mermaid
flowchart LR
    O["ones : Stream nat"] -->|"hd 展开一次"| H["1 : nat"]
    O -->|"tl 展开一次"| O
    O -->|"nth n：有限次观察"| N["仍得到 1"]
    B["bisim 关系"] -->|"头相等"| H
    B -->|"尾仍双模拟"| B
```

## 交付清单与评分

- [ ] `Stream` 用 `CoInductive` 记录式声明，字段 `hd`、`tl` 的类型正确；
- [ ] `ones` 用 `CoFixpoint` 定义，递归调用确实受记录构造子保护；
- [ ] `hd_ones : hd ones = 1` 有完整证明，注明用的是归约而不是数值测试；
- [ ] `nth_ones` 对任意 $n$ 证明，步骤里写清 `tl_ones` 和归纳假设；
- [ ] 解释 `bisim` 的含义与边界，不声称它自动等于 `eq`；没有 `Admitted` 或未声明公理。

| 评分项 | 分值 | 达标样子 |
| --- | --- | --- |
| 流与 `ones` 定义 | 25 | `CoInductive`/`CoFixpoint` 用法正确，说明守卫条件 |
| `hd ones = 1` 证明 | 20 | 指出展开与归约链，证明项完整 |
| 全观察定理 `nth_ones` | 20 | 归纳清晰，递推步骤正确使用尾归约 |
| `tl_ones` 与双模拟 | 20 | 区分定义相等、双模拟与外延原则 |
| 规范与讲解 | 15 | 无未声明公理，能回答“为什么不是试几个” |

常见错误有这些：用 `Inductive` 定义流，结果每棵树都是有限的；`CoFixpoint` 里把递归调用放在不能被构造子保护的位置，被守卫检查拒绝；把 `tl ones = ones` 当成所有流的规律；或者把 `bisim` 当成免费的等式公理。

代码和证明按标准归约规则书写；本教材没有在机器上运行它们，不伪造“已通过”的输出。提交前请在老师指定的环境里实际检查你的文件。
