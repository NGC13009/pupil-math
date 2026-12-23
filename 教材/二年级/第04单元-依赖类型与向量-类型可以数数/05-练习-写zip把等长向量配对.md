# 4.5 练习：写一个 zip，把两个长度相同的向量配成对

终于到了动手时间。这一节不学新招式，只练一件事：把两条长度相同的向量并排摆好，第一个配第一个，第二个配第二个，造出一条“对子向量”。这个函数通常叫 $\mathsf{zip}$，就像拉链把两排齿咬在一起。

先准备装对子的盒子。两个类型 $A$ 和 $B$ 的**积类型**记作 $A*B$：它的居民是一对对子 $(a,b)$，其中 $a:A$，$b:B$。Coq 标准库已经内置了这个归纳类型，它的构造子叫 `pair`，习惯上写成 `(a, b)`；结构大致是（只是教学重述，实际 Coq 里不用再定义一遍）：

```coq
Inductive prod (A B : Type) : Type :=
| pair : A -> B -> A * B.
```

不要把它和以后在 `Prop` 里见的合取 $\land$ 混了：`prod` 装的是可以拿来计算的数据对子，类型住在 `Type`（或更低的 `Set` 层，具体看宇宙安排）里；合取装的是两个证明，住在 `Prop` 里，第 5 单元会正式见面。

## zip 要什么类型

给定类型 $A,B$ 和长度 $n$，如果 $v:\mathsf{vec}\ A\ n$、$w:\mathsf{vec}\ B\ n$ 长度相同，就逐位配对，得到一条长度仍为 $n$ 的 $(A*B)$ 向量：

$$
\mathsf{zip} : \forall\ (A\ B:\mathsf{Type})\ (n:\mathsf{nat}),\ \textcolor{blue}{\mathsf{vec}\ A\ n} \to \textcolor{blue}{\mathsf{vec}\ B\ n} \to \textcolor{green}{\mathsf{vec}\ (A*B)\ n}.
$$

只要两个输入的长度索引是\textcolor{red}{同一个 $n$}，类型检查器就保证你永远不会出现“一条先到头、另一条还没完”的尴尬：两条向量同生共死，同时用完。

## 实现草稿模板

下面是一份草稿。`vnil` 分支留成了练习 1 的空格，其余部分已经按依赖匹配写好。你把它补完整，整个递归函数就能通过类型检查。

```coq
Fixpoint zip (A B : Type) (n : nat) (v : vec A n) (w : vec B n)
  {struct v} : vec (A * B) n :=
  match v in vec _ k return vec B k -> vec (A * B) k with
  | vnil => (* 练习 1 的空格：目标类型是 vec (A * B) O *)
  | vcons x xs => fun w' =>
      vcons (x, head w') (zip A B _ xs (tail w'))
  end w.
```

> [!IMPORTANT] 空格是草稿纸上的空格，不是能跑的 Coq 代码
> 把练习 1 填上之后，`vnil` 分支和 `vcons` 分支才组成完整的 `match`。别把带注释的草稿直接丢给类型检查器，它会生气。

草稿里最值得看的是 `vcons` 分支。匹配 $v$ 到一个 `vcons x xs`，说明 $v$ 的长度索引从 $k$ 被细化为 $S\ k'$（这里 $k'$ 是 `vcons` 的隐式长度参数，也就是尾巴的长度），而第二个向量 $w$ 的类型是 $\mathsf{vec}\ B\ k$；在 `vcons` 分支里，`fun w' =>` 收下的那个 $w'$ 类型就变成了 $\mathsf{vec}\ B\ (S\ k')$——它的长度索引明明白白带着一个 `S`。于是类型检查器自动知道 $w'$ 非空，`head w'` 和 `tail w'` 都能合法使用，根本不用再写一次 `vnil` 分支来吓唬自己。这正是第 4.2 节的胜利：长度写进类型以后，连“第二个向量一定非空”都免费得到了。

```mermaid
flowchart TD
    Z["zip v w：v 长度 n，w 长度 n"] --> K["依赖匹配 v 的长度索引 k"]
    K -->|"vnil：k 为 O"| B["练习 1：交出 vec (A * B) O"]
    K -->|"vcons x xs：k 为 S k'"| N["w 的类型细化为 vec B (S k')，一定非空"]
    N --> P["head w' 取 B 元素，tail w' 取长度 k' 的尾部"]
    P --> R["zip xs (tail w') : vec (A * B) k'"]
    R --> C["配对并套上 vcons：vec (A * B) (S k')"]
```

注意图中说的“`w'` 被细化为非空”，是依赖匹配给的知识，不是我们在运行时偷偷数了一遍。第二个向量不能随便写成 `vec B m`：如果 $m$ 和 $n$ 是两个互不相干的自然数，它们可能一个是 $2$，一个是 $1$，`zip` 走到第二步就发现一边没了；类型检查器应该在写代码时就拦住这种风险，所以两条输入必须共享同一个索引 $n$。

## 五道练习

1. **补全 `vnil` 分支。** 在草稿的 `vnil` 位置，填一个类型为 $\mathsf{vec}\ B\ O\to\mathsf{vec}\ (A*B)\ O$ 的项。提示：空向量配空向量，交出来的应该是什么构造子？
2. **预测 `zip` 返回类型。** 设 `v : vec nat (S (S O))`，`w : vec bool (S (S O))`。`zip nat bool (S (S O)) v w` 的类型是什么？如果把 `w` 改成 `vec bool (S O)`，还能通过吗？
3. **解释第二个向量的类型。** 为什么第二个参数不能写成 `vec B m`（其中 $m$ 与 $n$ 无关）？如果真要处理不等长向量，你会额外提供证据 $m=n$，还是换个返回长度？
4. **写 `unzip` 的类型签名。** 已知一条 $\mathsf{vec}\ (A*B)\ n$ 的对子向量，要拆回一条 $A$ 向量和一条 $B$ 向量，把结果打包成一个数据对子。请写出 `unzip` 的完整类型签名（只写类型，不要求实现）。
5. **找错题。** 下面是一段**故意写错**的尝试，别抄它：

```coq
(* 错误示范，不是可运行代码 *)
Fixpoint bad_zip (A B : Type) (n : nat) (v : vec A n) (w : vec B n)
  : vec (A * B) n :=
  match v with
  | vnil => w
  | vcons x xs => vcons x (bad_zip A B _ xs (tail w))
  end.
```

请至少找出三处类型错误，并说明每一处分别该用什么办法修。

> [!SUCCESS]- 答案与提示
> 1. `vnil` 分支要交出一个类型为 $\mathsf{vec}\ B\ O \to \mathsf{vec}\ (A*B)\ O$ 的函数，填 `fun _ => vnil`：第二个空向量里没有元素可配，直接交出空的对子向量。补好后这一支是 `| vnil => fun _ => vnil`。
> 2. 返回类型是 $\mathsf{vec}\ (\mathsf{nat} * \mathsf{bool})\ (S\ (S\ O))$，即长度为 $2$ 的“自然数–布尔值”对子向量。若把 `w` 改成 $\mathsf{vec}\ \mathsf{bool}\ (S\ O)$，不能通过：`zip` 要求 `w` 的索引也是 $S\ (S\ O)$，而 $S\ O$ 与 $S\ (S\ O)$ 对不上。
> 3. 若第二个参数写成 $\mathsf{vec}\ B\ m$ 而 $m$ 与 $n$ 无关，两条向量可能一条长一条短：递归剥掉 $v$ 的一层 `vcons` 后，需要 `w` 也非空才能用 `head`、`tail`，可类型里没有信息保证这一点，检查器无法排除“一边先到头”。真要处理不等长向量，可以保留 $\mathsf{vec}\ B\ m$ 并额外交出证据 $m = n$，用这条等式把 `w` 搬到长度 $n$；或者换返回类型，例如只配到较短的长度 $\min(n,m)$，并把结果长度写进类型（如返回 `option` 或带上剩余部分），让类型说清楚结果有多长。
> 4. $\mathsf{unzip} : \forall\ (A\ B : \mathsf{Type})\ (n : \mathsf{nat}),\ \mathsf{vec}\ (A*B)\ n \to \mathsf{vec}\ A\ n * \mathsf{vec}\ B\ n$。Coq 里可写成 `unzip : forall (A B : Type) (n : nat), vec (A * B) n -> (vec A n * vec B n)%type`。
> 5. 至少四处错误：
>    - `match v with` 没写依赖的 motive。返回类型一直写成 $\mathsf{vec}\ (A*B)\ n$，`vnil` 分支里 $n$ 没有细化为 $O$，`vcons` 分支里 `w` 也没细化为非空，`tail w` 不合法。修法：照草稿写成 `match v in vec _ k return vec B k -> vec (A*B) k with`，`vnil` 分支交出函数，`vcons` 分支写 `fun w' => ...`，让 $w' : \mathsf{vec}\ B\ (S\ k')$，最后把 `w` 喂给整个 `match`。
>    - `vnil => w`：`w : vec B n` 不是 $\mathsf{vec}\ (A*B)\ n$，元素类型不对（这里还该是函数）。修法：`| vnil => fun _ => vnil`。
>    - `vcons x (...)`：`x : A`，而对子向量的元素必须是 $A*B$。修法：把 `x` 和 `head w'` 配成对子，写成 `vcons (x, head w') (...)`。
>    - 递归实参 `tail w`：没有依赖匹配时 `w : vec B n` 不能保证非空，`tail` 要求索引是 $S\ \_$。修法：用 `fun w' =>` 收下细化后的 $w' : \mathsf{vec}\ B\ (S\ k')$，递归调用写成 `bad_zip A B _ xs (tail w')`，让长度参数由检查器从 `xs` 的类型推断（`k'` 只是说明里的长度变量，并未被模式 `vcons x xs` 直接命名；若要显式写它，需在模式里用 `@vcons _ k' x xs` 绑定）。

## 小试牛刀

1. 补完 `zip` 后，计算 `zip nat bool (S O) (vcons 7 vnil) (vcons true vnil)` 的结果。
2. 有同学把 `zip` 的第二个输入也写成 `vec B n`，但把递归调用写成 `zip A B _ xs w`。类型检查器会在哪一分支拒绝？为什么？

> [!SUCCESS]- 答案与提示
> 1. 结果是 `vcons (7, true) vnil`，类型为 $\mathsf{vec}\ (\mathsf{nat} * \mathsf{bool})\ (S\ O)$。计算过程：`zip` 在 `v` 的 `vcons 7 vnil` 上展开，`w' = vcons true vnil`，于是 `head w' = true`、`tail w' = vnil`，递归 `zip nat bool O vnil vnil` 在 `vnil` 分支交出 `vnil`，再套上 `vcons (7, true)`。
> 2. 在 `vcons x xs` 分支被拒绝。匹配 `v` 到 `vcons x xs` 后，长度索引细化为 $S\ k'$，所以 `xs : vec A k'`；递归调用 `zip A B _ xs w` 要求第二个参数的类型是 $\mathsf{vec}\ B\ k'$，而 `w`（即 `fun w' =>` 里的 $w'$）的类型是 $\mathsf{vec}\ B\ (S\ k')$，索引多了一层 $S$，对不上。必须先用 `tail w'` 把第二个向量的长度削掉一层，得到 $\mathsf{vec}\ B\ k'$，才能递归。
