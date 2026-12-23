# 附录A CIC 速查

先声明一句：这里展示的是教学用的 CIC 风格写法，语法以 Coq 一系为主；不同证明助理（Coq、Lean、Agda）在关键字和宇宙标注上各有脾气。**类型关系按本教材的口径读，具体上机时再换方言。**

## 类型判断与函数

最基本的写法是

$$
\textcolor{blue}{t}:\textcolor{green}{A},
$$

读作“项 $t$ 的类型是 $A$”。在 CIC 里，项和类型用同一套语法；类型本身也可以有类型，例如

$$
\textcolor{blue}{\mathbb N}:\mathsf{Set},\qquad
\mathsf{Set}:\mathsf{Type}_0,\qquad
\mathsf{Type}_0:\mathsf{Type}_1.
$$

函数类型与项：

```coq
(* 类型：A -> B *)
fun x : A => t          (* 抽象：x : A 时 t : B *)
f a                     (* 应用：f : A -> B，a : A，得 f a : B *)
```

计算规则是 β-归约：

$$
(\lambda x:A.\,t)\,a\;\equiv\;t[x:=a].
$$

依赖函数类型的写法：

```coq
(x : A) -> B x          (* 返回类型 B x 可以依赖输入 x *)
forall x : A, B x       (* 同样的东西，读作“对所有 x : A，B x” *)
```

引入规则是 `fun x : A => t`，消去规则是应用 `f a`；若 `B` 不依赖 `x`，就退化成普通函数类型 $A\to B$。

## 归纳类型与模式匹配

```coq
Inductive nat : Set :=
| O : nat
| S : nat -> nat.
```

构造子只能按声明方式造项：`O`、`S O`、`S (S O)`……归纳类型的消去靠 `match`：

```coq
match n with
| O   => ...
| S k => ... k ...
end
```

递归函数用 `Fixpoint` 声明，递归调用必须落在更小的构造子参数上；否则类型检查器不认。第 3 单元的 `plus`：

```coq
Fixpoint plus (n m : nat) : nat :=
  match m with
  | O   => n
  | S m' => S (plus n m')
  end.
```

> 注：上面按第二个参数递归，于是 `plus n O ≡ n` 是定义相等的；至于 `0 + n = n` 即 `plus O n = n`，当 `n` 是变量时 `match n` 卡住了，得靠第 3 单元的归纳证明。**先看代码，再猜哪条等式是白送的。**

## 命题、证明与相等

```coq
Prop                    (* 命题的排序；p : P 表示 p 是 P 的证明 *)
True                    (* 有构造子 I : True *)
False                   (* 没有构造子 *)
A -> B                  (* 蕴含：就是函数类型 *)
A /\ B                  (* 合取：一对证明 *)
A \/ B                  (* 析取：必须选左或选右并给出证据 *)
~ A                     (* 记法，表示 A -> False *)
```

相等类型：

```coq
Inductive eq (A : Type) (x : A) : A -> Prop :=
| eq_refl : eq A x x.
```

记住三层：**定义相等** $t\equiv u$ 靠归约/类型检查器；**命题相等** $t=u$ 是一个类型，要拿证明项；**函数外延相等** “处处输出相等”不会自动变成定义相等，泛函外延性不是 CIC 的基本规则。

## 记录、余归纳、宇宙

```coq
Record Group := {
  carrier : Type;
  op : carrier -> carrier -> carrier;
  e : carrier;
  assoc : forall x y z : carrier, op (op x y) z = op x (op y z);
  left_id : forall x : carrier, op e x = x;
  right_id : forall x : carrier, op x e = x;
  inv : carrier -> carrier;
  left_inv : forall x : carrier, op (inv x) x = e;
  right_inv : forall x : carrier, op x (inv x) = e
}.
```

```coq
CoInductive Stream (A : Type) : Type :=
  { hd : A
  ; tl : Stream A }.
```

观察头尾用 `hd s`、`tl s`；构造流用记录项 `{| hd := a ; tl := s |}`。余递归函数用 `CoFixpoint`，调用必须被构造子“保护”，保证任何有限观察都能继续做。

宇宙按本教材的简化记账：

$$
\mathsf{Prop}:\mathsf{Type}_0,\qquad
\mathsf{Set}:\mathsf{Type}_0,\qquad
\mathsf{Type}_i:\mathsf{Type}_{i+1}.
$$

真实证明助理的 universe 记账更细，还会自动提升和多态；但底线不变：

$$
\textcolor{red}{\mathsf{Type}:\mathsf{Type}\ \text{不允许}}.
$$

最后用一张图收个尾：

```mermaid
flowchart TD
    A["类型 A : Type"] --> B["项 t : A"]
    B --> C["若 A 是命题：t 就是证明"]
    B --> D["若 A 是数据类型：t 就是数据"]
    A --> E["A 自己住在某个宇宙 Type_i"]
    C --> F["证明检查 = 类型检查"]
    D --> G["计算 = 归约"]
```

忘了哪条时，先问自己三句话：这个项是什么类型？这个类型是 `Prop` 还是数据？这一步是计算还是命题证明？
