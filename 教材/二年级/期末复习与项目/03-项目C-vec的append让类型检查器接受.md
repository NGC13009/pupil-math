# 项目C：写一个 vec 的 append，让类型检查器接受 append v w : vec A (m + n)

项目C的验收员脾气很硬：它不看你的 `append` 跑出来像不像一串拼好的数，只看 $\textcolor{blue}{\mathsf{append}\ v\ w:\mathsf{vec}\ A\ (m+n)}$ 这个类型判断能不能通过。这里 `v : vec A m`、`w : vec A n`，长度写在类型下标里；类型检查器要亲眼看到两个分支的返回类型都对得上，少一个依赖匹配注解都不行。

## 先把类型和长度加法摆好

向量类型把长度放进下标，零写成构造子 `O`，后继写成 `S`：

```coq
Inductive vec (A : Type) : nat -> Type :=
| vnil  : vec A O
| vcons : forall n : nat, A -> vec A n -> vec A (S n).

Arguments vnil {A}.
Arguments vcons {A n}.
```

题面里的 $m+n$ 是长度加法。按第4单元的命名，代码里把它写成 `add`，并且它必须对第一个参数递归：

```coq
Fixpoint add (m n : nat) : nat :=
  match m with
  | O => n
  | S k => S (add k n)
  end.
```

这样 $\textcolor{red}{\mathsf{add}\ O\ n\equiv n}$，而 $\textcolor{red}{\mathsf{add}\ (S\,k)\ n\equiv S\,(\mathsf{add}\ k\ n)}$ 都是定义相等，不是需要另外证明的定理。这里要专门提醒：第3单元那个一般的 `plus` 约定对第二个参数递归，若把它直接搬来，`plus O n` 会卡在变量 `n` 上，空向量分支立刻对不上。题目要求“长度加法与 append 的递归方向匹配”，落到代码就是：`append` 沿第一个向量向下剥，长度加法也必须沿第一个参数向下剥。下面的 `add` 只负责长度记账，别名不同不要混用。

## append 的实现

对第一个向量 `v` 递归，第二个向量 `w` 保持不动。因为分支里 `v` 的长度下标会变化，必须用 `in ... return ...` 把分支的返回类型写出来：

```coq
Fixpoint append (A : Type) (m : nat) (v : vec A m) (n : nat) (w : vec A n)
  {struct v} : vec A (add m n) :=
  match v in vec _ k return vec A (add k n) with
  | vnil => w
  | vcons x xs => vcons x (append A _ xs n w)
  end.
```

看两个分支。`vnil` 分支里 $k=O$，要求返回 `vec A (add O n)`；因为 `add O n` 归约到 `n`，而 `w : vec A n`，类型正好对上。`vcons x xs` 分支里 $k=S\,m'$，其中 `xs : vec A m'`；返回类型变成 `vec A (add (S m') n)`，归约为 `vec A (S (add m' n))`。递归调用 `append A _ xs n w` 的类型是 `vec A (add m' n)`，外面套一个 `vcons x`，得到 `vec A (S (add m' n))`，又正好对上。

递归调用发生在 `xs` 上，而 `xs` 是 `v` 在 `vcons` 分支里的直接子项，所以通过结构递归的守卫检查。模式匹配直接返回 `vec`，不需要先把模式匹配结果包装成函数再应用到 `w`；`A`、`k`、`n` 这些参数在递归调用里要传对位置，尤其 `_` 那个位置是 `m'`，不是原来的 `m`。

```coq
Definition v2 : vec nat 2 := vcons 1 (vcons 2 vnil).
Definition v3 : vec nat 3 := vcons 3 (vcons 4 (vcons 5 vnil)).
Definition v5 : vec nat (add 2 3) := append nat 2 v2 3 v3.
```

这里的 `2`、`3` 是 `S (S O)` 这类数值的缩写。最后一行能通过检查，是因为 `append nat 2 v2 3 v3` 的类型就是 $\textcolor{green}{\mathsf{vec}\ \mathsf{nat}\ (\mathsf{add}\ 2\ 3)}$；又因为 `add 2 3` 归约到 $5$，`vec nat (add 2 3)` 与 `vec nat 5` 可转换，所以写成 `vec nat 5` 的目标也能收下同一个项。检查器核对的是符号归约，不是先把结果数出来再猜类型。

```mermaid
flowchart TD
    S["append v w : vec A (add m n)"] --> M["对第一个向量 v 匹配"]
    M -->|"vnil：k = O"| B["add O n 归约为 n，返回 w"]
    M -->|"vcons x xs：k = S m'"| C["add (S m') n 归约为 S (add m' n)"]
    C --> R["vcons x (append xs w)"]
    B --> K["类型检查通过"]
    R --> K
```

## 常见翻车现场

- **把 m + n 写成 n + m。** 签名一换，`vnil` 分支就要交 `vec A (add n O)`，而 `add n O` 对变量 `n` 不归约，`w : vec A n` 对不上。对具体数字 $2+3$ 和 $3+2$ 都归约到 $5$，不代表变量下标下相等；想改成交的长度，得额外证明加法交换律并做类型搬运，不能偷偷换。
- **对第二个向量递归。** 若对 `w` 匹配，`vnil` 分支要证 `vec A (add m O)` 与 `vec A m` 对上，可 `add m O` 卡在变量 `m` 上；步进分支也要额外引理。这不是“实现风格不同”，是签名与归约方向不匹配。
- **把第3单元的 `plus` 直接拿来当长度加法。** `plus O n` 对变量 `n` 不归约，`vnil` 分支返回 `w : vec A n` 时，目标类型 `vec A (plus O n)` 不会自动变成 `vec A n`。除非你补一条归纳证明再显式改写，否则类型检查器只会看到两个不同下标。
- **非结构化递归。** 写成 `append A m v n w` 递归调用自己、或对重新拼过的向量递归，`xs` 没有比 `v` 更小，守卫检查会拒绝。递归必须沿着 `vcons x xs` 里的 `xs` 走。
- **漏掉 `in ... return ...`。** 两个分支的返回类型会被固定成外部那个 `add m n`。在 `vnil` 分支，类型检查器不知道 $m=O$，`w : vec A n` 对不上 `vec A (add m n)`；报错通常长成“分支返回类型不一致”。`match` 的返回类型必须依赖下标 $k$，而不是一个固定类型。

> [!WARNING] 别用补丁换通过
> 为了躲类型错误，把 `append` 的类型改成 `vec A (add n m)`、加一个未证明的 `add_comm` 公理、或者用 `Admitted` 的搬运引理，都不是本项目要的东西。要么按上面的依赖匹配把见证写对，要么明确证明搬运所需等式并说明为什么需要它。

## 交付清单与评分

- [ ] `vec`、`add`、`append` 的定义完整，`add` 明确对第一个参数递归，并说明了它和第3单元 `plus` 的区别；
- [ ] `append` 对第一个向量递归，递归调用在 `xs` 上，`in ... return ...` 写全，递归参数传对；
- [ ] `vnil` 与 `vcons` 两个分支的返回类型分别说明，指出各自用了哪条归约；
- [ ] 用至少一个具体例子展示 `append nat 2 v2 3 v3 : vec nat (add 2 3)` 以及 `add 2 3` 归约到 $5$；
- [ ] 文件无 `Admitted`、`admit` 或未声明的搬运公理，提交前实际跑过类型检查。

| 评分项 | 分值 | 达标样子 |
| --- | --- | --- |
| 类型与加法方向 | 25 | `vec` 下标正确，长度加法对第一个参数递归，与 `vnil`/`vcons` 分支吻合 |
| `append` 实现 | 30 | 依赖匹配的返回注解正确，分支返回类型匹配，递归调用参数正确 |
| 递归合法性 | 15 | 结构递归沿第一个向量的子项，能解释为何不选第二个 |
| 类型检查说明 | 20 | 讲清 `add O n`、`add (S k) n`、`add 2 3` 的归约和可转换性 |
| 规范与排错 | 10 | 无未声明公理，能举出 `m+n` 写成 `n+m`、误用 `plus` 等反例 |

常见扣分点里，`m+n` 与 `n+m` 混用、误把第3单元的 `plus` 当长度加法、以及缺少依赖返回注解最频繁；它们分别让基例、归约方向和两个分支各说各话。把这三处盯住，`append` 的类型检查就顺了。
