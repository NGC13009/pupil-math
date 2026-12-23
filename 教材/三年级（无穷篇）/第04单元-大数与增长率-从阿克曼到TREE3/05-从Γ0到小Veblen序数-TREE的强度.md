# 4.5 从 Γ₀ 到小 Veblen 序数：TREE 的强度

小朋友，上一节我们在 $\varepsilon_0$ 那里撞上了 PA 的天花板：PA 证不出“所有 Goodstein 序列都终止”。那如果把归纳法再放宽一点呢？把天花板抬高一层，就会来到 $\textcolor{blue}{\Gamma_0}$；再往上，就轮到这单元的主角之一：Kruskal 树定理与 $\textcolor{blue}{\mathrm{TREE}(3)}$。

这一节名词很多，但目标只有一个：知道 $\Gamma_0$、小 Veblen 序数、Kruskal 定理和 TREE 函数各自站在哪一层，不要把它们的位置说错。

## $\Gamma_0$：直谓数学的边界

第 2 单元已经介绍过 Veblen 函数 $\varphi_\alpha(\beta)$，并定义了
$$
\textcolor{blue}{\Gamma_0}
=\min\{\alpha>0:\varphi_\alpha(0)=\alpha\}
=\sup\{\gamma_0,\gamma_1,\gamma_2,\dots\},
$$
其中 $\gamma_0=1$，$\gamma_{n+1}=\varphi_{\gamma_n}(0)$。$\Gamma_0$ 叫 Feferman–Schütte 序数，是一个可数序数。

> [!IMPORTANT]
> 关于 $\varepsilon_0$ 以上的 FGH 记号
> 4.2 节的基本列与 FGH 只定义到 $\alpha\le\varepsilon_0$（$\varepsilon_0$ 用 $\varepsilon_0[n]=\tau_n$）。本节以及 4.6–4.7 节出现的 $F_\alpha$（$\varepsilon_0<\alpha<\vartheta(\Omega^\omega)$，包括 $F_{\Gamma_0}$）均按证明论中的标准超 $\varepsilon_0$ 基本列（Löb–Wainer 层级的标准延拓，参见 Buchholz–Wainer 的基本列体系）理解；本书不展开这些基本列的定义，只把关于它们的全性与支配关系作为引用文献的外部标准结论（地图），不当作本书已证明的定理。

它在证明论里的地位是：

- $\Gamma_0$ 是直谓（predicative）数学的边界；系统 $\mathrm{ATR}_0$ 的证明论序数是 $\Gamma_0$。
- $\mathrm{ATR}_0$ 证不出 $F_{\Gamma_0}$ 是处处有定义的全函数；$F_{\Gamma_0}$ 是直谓可证全函数的边界（粗略口径）。
- 越过直谓边界的更强系统（例如 ZFC）可以证明 $F_{\Gamma_0}$ 的全性；这里只需知道它在 $\mathrm{ATR}_0$ 之上。

这里只作地图，不证 $\mathrm{ATR}_0$ 与 $\Gamma_0$ 对应的大定理。只要记住：$\varepsilon_0$ 对应 PA，$\Gamma_0$ 对应 $\mathrm{ATR}_0$/直谓数学，两者都是可数序数。

## 小 Veblen 序数：Kruskal 的高度

把 Veblen 层级继续往更高的序数叠，允许有限多个变量（有限元 Veblen 函数）、有限次迭代，就到达**小 Veblen 序数**（small Veblen ordinal）。常见记号是
$$
\textcolor{blue}{\vartheta(\Omega^\omega)}.
$$
这里的 $\Omega$ 只是塌缩记号里的形式符号，不是说本单元要假设一个新的不可数基数或大基数存在。$\vartheta(\Omega^\omega)$ 表示塌缩后的可数序数（塌缩函数 $\vartheta$ 的正式定义不在此展开，本册只把这套标准记号当作小 Veblen 序数的名称）；并且
$$
\textcolor{red}{\Gamma_0<\vartheta(\Omega^\omega)}.
$$
Kruskal 树定理的证明论序数正是这个序数；因此它比 $\mathrm{ATR}_0$ 强，不能在 $\mathrm{ATR}_0$ 中证明。

## Kruskal 树定理

**定理 4.5.1（Kruskal 树定理，Kruskal's tree theorem）**  
设标签集是有限集，标签按相等关系比较（更一般地，标签集取任意良拟序也可以）。所有有限有根、顶点带标签的树，在保标签同胚嵌入（homeomorphic embedding）下构成良拟序（well-quasi-order）：任给无限序列 $T_1,T_2,\dots$，必存在 $i<j$，使得 $T_i$ 可以同胚嵌入到 $T_j$ 中。

等价地说：不存在一个无限“坏序列”，使得里面任意靠前的树都嵌不进任何靠后的树。

这里“同胚嵌入”可以想成把一棵小树“压”进另一棵树：把 $T_i$ 的顶点一个对一个地送进 $T_j$（不要求用完 $T_j$ 的所有顶点），标签按给定良拟序不降（有限标签集按相等关系比较时就是标签不变），祖先关系与任意两点的最近公共祖先（下确界）都保持，边可以拉成长度至少 $1$ 的路径。Kruskal 定理保证：树虽然千奇百怪，但只要排成无限长队，总会有前面的某棵嵌进后面的某棵。

## TREE 函数

现在把“最长的坏序列”变成一个函数。

**定义 4.5.2（TREE 函数，本册约定）**  
对正整数 $n$，$\textcolor{blue}{\mathrm{TREE}(n)}$ 是满足以下条件的最长有限序列 $T_1,\dots,T_m$ 的长度 $m$：

1. 每个 $T_i$ 是一棵非空有根有限树，每个顶点用 $n$ 种标签之一标号；
2. $T_i$ 至多有 $i$ 个顶点；
3. 对任意 $1\le i<j\le m$，$T_i$ 不能保标签同胚嵌入到 $T_j$ 中。

> [!NOTE] 关于嵌入约定的说明
> 这里采用常见约定：只要求保标签、保祖先关系与最近公共祖先，不额外要求小树的根必须映到大树的根。有些文献会额外加上“保根”或改变标号规则；这些细节会让前几个小值改变（例如 $\mathrm{TREE}(2)$ 就不再是 $3$）。本册按上面的定义得到 $\mathrm{TREE}(1)=1$、$\mathrm{TREE}(2)=3$。无论采用哪种常见约定，TREE 函数的爆炸级增长与“强度超过 $\Gamma_0$”的结论都不变。

**为什么 $\mathrm{TREE}(n)$ 是有限数？**  
Kruskal 定理说没有无限坏序列。另一方面，固定 $n$ 后，顶点数不超过 $i$、标签只有 $n$ 种的树只有有限多棵，所以按长度生长的“坏序列树”是一棵有限分支树。假如坏序列可以任意长，König 引理就能从中抽出一条无限坏序列，和 Kruskal 定理矛盾。因此坏序列长度有最大值，$\mathrm{TREE}(n)$ 是确定的有限整数。

## 两个小值：$\mathrm{TREE}(1)=1$，$\mathrm{TREE}(2)=3$

**$\mathrm{TREE}(1)=1$。** 只有一种标签。$T_1$ 至多 $1$ 个顶点，所以它只能是单个顶点的树。任何后面非空的 $T_2$ 都含有一个同标签顶点，把 $T_1$ 的唯一点送到那里，就得到嵌入。因此坏序列不能有第二项，最长长度是 $1$。

**$\mathrm{TREE}(2)=3$。** 标签记作 $1,2$。先给出一条长度 $3$ 的坏序列：

- $T_1$：单个顶点，标签 $1$；
- $T_2$：两个顶点的链（根和子节点），都标标签 $2$；
- $T_3$：单个顶点，标签 $2$。

检查：$T_1$ 嵌不进 $T_2,T_3$，因为后两棵没有标签 $1$ 的顶点；$T_2$ 有两个顶点，不能单射进只有一个顶点的 $T_3$。所以长度至少是 $3$。

再证明不可能有 $T_1,T_2,T_3,T_4$ 四个。把 $T_1$ 的标签记作 $1$。$T_2$ 里不能出现标签 $1$，否则 $T_1$ 嵌进去；所以 $T_2$ 全用标签 $2$。若 $T_2$ 只有单个顶点，那么 $T_3$ 既不能含标签 $1$，也不能含标签 $2$，非空树做不到；所以 $T_2$ 必是两个顶点的标签 $2$ 链。接着 $T_3$ 不能含标签 $1$，全用标签 $2$；而任何至少两个顶点的树都含一条父子边，也就是两个可比较的标签 $2$ 顶点，$T_2$ 就能嵌进去；所以 $T_3$ 只能是单个标签 $2$ 顶点。到了 $T_4$，它既不能含标签 $1$（否则 $T_1$ 嵌入），也不能含标签 $2$（否则 $T_3$ 嵌入），非空树又做不到。矛盾。因此最长长度正好是 $3$，即 $\mathrm{TREE}(2)=3$。

## $\mathrm{TREE}(3)$ 有多强

$\mathrm{TREE}(3)$ 是 TREE 函数在 $n=3$ 处的值。它是一个确定的有限自然数，但大到没有任何办法用十进制写出来；这里也不给它编造“多少位”。

关键在于增长率。用 FGH 这把尺子量（按上面说明的超 $\varepsilon_0$ 标准延拓理解，这是引用文献的外部标准结论）：

$$
\textcolor{green}{\text{TREE 函数最终支配每个 }F_\alpha\quad(\alpha<\vartheta(\Omega^\omega)).}
$$

特别地，因为 $\Gamma_0<\vartheta(\Omega^\omega)$，TREE 函数最终支配 $F_{\Gamma_0}$，也支配 $F_{\Gamma_0+1},F_{\Gamma_0\cdot2}$ 等一大串。它并没有已知的逐点等式 $\mathrm{TREE}(n)=F_\alpha(n)$；不要写“$\mathrm{TREE}(3)=F_{\text{小 Veblen}}(3)$”之类未定的等式。能确定的是：它在增长率上远高于 $F_{\Gamma_0}$ 这一整层。“$\mathrm{TREE}(3)$ 巨大”不是说它不可计算；TREE 函数是可计算的，只是计算长到不可行，其全性依赖 Kruskal 定理。

```mermaid
flowchart TD
    A["PA：证明论序数 ε₀"] --> B["ATR₀ 与直谓边界：Γ₀"]
    B --> C["Kruskal 树定理：小 Veblen 序数 θ(Ω^ω)"]
    C --> D["TREE 函数：支配所有低于 θ(Ω^ω) 的 F_α"]
    D --> E["图子式方向：SSCG(3)、SCG(13) 更大"]
```

> [!TIP] 一句话地图：图版本
> Friedman 的图版本 SSCG（简单子三次图）与 SCG（子三次图）中，$\mathrm{SSCG}(3)$、$\mathrm{SCG}(13)$ 都比 $\mathrm{TREE}(3)$ 大得多，背后是图子式定理（graph minor theorem）的强度；这里只标位置，不写未定的精确值或 FGH 等号。

## 动手试试

1. 判断并改错：“TREE 函数不可计算，因为 $\mathrm{TREE}(3)$ 太大了。”并说明 TREE 函数为什么仍是一个合法的可计算函数。
2. 判断并改错：“Kruskal 树定理的证明论序数是 $\Gamma_0$，所以它和直谓数学的边界一样高。”
3. 用一句话说明：为什么 Kruskal 定理能保证 $\mathrm{TREE}(n)$ 对每个正整数 $n$ 都是有限数？
4. 判断并说明理由：“$\mathrm{TREE}(3)$ 是最大的数，而且它等于某个 $F_\alpha(3)$。”

> [!SUCCESS]- 答案与提示
> 1. 错。TREE 函数可计算：固定 $n$ 后，按序列长度逐步枚举“顶点数不超过 $i$、用 $n$ 种标签的树”，由 Kruskal 定理和 König 引理坏序列长度有上界，所以有限搜索会停下来并返回 $\mathrm{TREE}(n)$。数值太大、时间太长不等于不可计算；它的全性在 ZFC 中可证。
> 2. 错。Kruskal 树定理的证明论序数是小 Veblen 序数 $\vartheta(\Omega^\omega)$，它严格大于 $\Gamma_0$；$\Gamma_0$ 是 $\mathrm{ATR}_0$ 与直谓数学的边界，Kruskal 定理不能在 $\mathrm{ATR}_0$ 中证明。
> 3. Kruskal 定理说树在保标签同胚嵌入下是良拟序，没有无限坏序列；而每一步可选的树只有有限多棵，若坏序列能任意长，König 引理就会抽出一条无限坏序列，矛盾。所以最长坏序列有限，$\mathrm{TREE}(n)$ 有定义。
> 4. 两处都错。$\mathrm{TREE}(3)$ 不是最大的数，例如 $\mathrm{TREE}(3)+1$ 就更大，SSCG(3) 也远大于它；“等于某个 $F_\alpha(3)$”没有依据，主流结论只说到 TREE 函数最终支配所有 $\alpha<\vartheta(\Omega^\omega)$ 的 $F_\alpha$，不能写成精确等式。
