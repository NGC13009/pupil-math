# 6.5 处处连续处处不可导：Weierstrass 与空间填充曲线

小朋友，如果一条曲线“笔尖一直不离开纸”，你觉得它上面会不会有切线？十九世纪的很多数学家也以为：连续函数就算有几处尖角，不可导的点总该是“少数”。1872 年，Weierstrass 拿出一位居民，它处处连续，却处处没有切线；后来 Peano 和 Hilbert 又拿出连续曲线，把整个正方形填得满满当当。这一节就去看这两位。

## Weierstrass 函数

设 $0<a<1$，$b$ 是正奇数，且 $ab>1$。定义

$$
\textcolor{blue}{W(x)}:=\sum_{n=0}^{\infty}a^n\cos\bigl(b^n\pi x\bigr),\qquad x\in\mathbb R.
$$

（$b$ 自动满足 $b\ge3$，因为 $b=1$ 时 $ab=a<1$。）最常见的玩具参数是 $a=\frac12$、$b=3$，此时

$$
W(x)=\cos(\pi x)+\frac12\cos(3\pi x)+\frac14\cos(9\pi x)+\frac18\cos(27\pi x)+\cdots .
$$

$W$ 是偶函数（$\cos$ 是偶函数），并且以 $2$ 为周期：$W(x+2)=W(x)$，因为 $b^n$ 是整数，$\cos(b^n\pi(x+2))=\cos(b^n\pi x+2\pi b^n)$。所以只要研究 $[0,1]$ 或 $[-1,1]$ 就够了。

## 连续：一致收敛的功劳

**定理 6.5.1**  $W$ 在 $\mathbb R$ 上处处连续。

**证明。** 第 $n$ 项满足 $|a^n\cos(b^n\pi x)|\le a^n$，而 $\sum_{n=0}^\infty a^n=\frac1{1-a}<\infty$。由 Weierstrass 判别法（M-test），级数在 $\mathbb R$ 上一致收敛。每个部分和 $W_N(x)=\sum_{n=0}^{N}a^n\cos(b^n\pi x)$ 连续。直接写 $\varepsilon$ 论证：任给 $\varepsilon>0$，取 $N$ 使 $\sum_{n>N}a^n<\varepsilon/3$；对固定的 $W_N$，在点 $x_0$ 连续，取 $\delta>0$ 使 $|x-x_0|<\delta$ 时 $|W_N(x)-W_N(x_0)|<\varepsilon/3$。于是 $|x-x_0|<\delta$ 时

$$
|W(x)-W(x_0)|\le |W(x)-W_N(x)|+|W_N(x)-W_N(x_0)|+|W_N(x_0)-W(x_0)|<\varepsilon.
$$

所以 $W$ 在每点连续。$\square$

## 处处不可导：差商里的主项与余项

**定理 6.5.2（Weierstrass–Hardy）**  设 $0<a<1$，$b$ 为正奇数，$ab>1$，则 $W$ 在 $\mathbb R$ 上处处不可导（有限导数处处不存在）。

这个定理的完整证明很长：Weierstrass 原来的证明要求更强的 $ab>1+\frac32\pi$，Hardy 1916 年才把条件放宽到 $ab\ge1$（甚至不要求 $b$ 为奇数）。下面把差商估计的骨架搭起来，看清“主项”怎样压过“余项”；在 $ab$ 足够大时，这套估计本身就是完整证明。

固定 $x_0\in\mathbb R$，取 $h\ne0$，记 $u:=b^n\pi h$，$\theta_j:=b^j\pi x_0$。把 $W(x_0+h)-W(x_0)$ 按 $j<n$、$j=n$、$j>n$ 分成三段：

$$
W(x_0+h)-W(x_0)=A_n+B_n+C_n,
$$

$$
\begin{aligned}
A_n&=\sum_{j=0}^{n-1}a^j\bigl[\cos(\theta_j+b^{j-n}u)-\cos\theta_j\bigr],\\
B_n&=a^n\bigl[\cos(\theta_n+u)-\cos\theta_n\bigr],\\
C_n&=\sum_{k=1}^{\infty}a^{n+k}\bigl[\cos(\theta_{n+k}+b^k u)-\cos\theta_{n+k}\bigr].
\end{aligned}
$$

**第一步：前面的项（$j<n$）被斜率控制。** 用 $|\cos(\alpha+\beta)-\cos\alpha|\le|\beta|$：

$$
|A_n|\le\sum_{j=0}^{n-1}a^j\cdot b^{j-n}|u|
=|u|b^{-n}\sum_{j=0}^{n-1}(ab)^j
\le \frac{|u|\,a^n}{ab-1}.
$$

**第二步：后面的项（$j>n$）一致小。** 每个余弦差不超过 $2$，所以

$$
|C_n|\le 2\sum_{k=1}^{\infty}a^{n+k}=\frac{2a^{n+1}}{1-a}.
$$

**第三步：挑 $u$，让第 $n$ 项变成大主项，而且尾巴和它同号。** 取整数 $M_n$，使 $|M_n-b^nx_0|\le1$ 且 $(-1)^{M_n}\cos\theta_n\le0$（先试最接近 $b^nx_0$ 的整数；若符号不对，就换成相邻的整数），并令

$$
u:=\pi(M_n-b^nx_0)\in[-\pi,\pi],\qquad h:=\frac{u}{b^n\pi}\ne0,\qquad 0<|h|\le b^{-n}.
$$

于是 $\theta_n+u=M_n\pi$，$B_n=a^n[(-1)^{M_n}-\cos\theta_n]$ 与 $(-1)^{M_n}$ 同号，且

$$
|B_n|=a^n\bigl(1-(-1)^{M_n}\cos\theta_n\bigr)\ge a^n.
$$

更妙的是尾巴。因为 $b$ 是奇数，$\theta_{n+k}+b^ku=b^k(\theta_n+u)=b^kM_n\pi$，所以 $\cos(\theta_{n+k}+b^ku)=(-1)^{M_n}$；而 $\cos\theta_{n+k}=\cos(b^kM_n\pi-b^ku)=(-1)^{M_n}\cos(b^ku)$。因此 $C_n$ 的每一项都是

$$
a^{n+k}(-1)^{M_n}\bigl(1-\cos(b^ku)\bigr),
$$

都与 $B_n$ 同号，不会抵消主项。把三个估计合起来：

$$
(-1)^{M_n}\bigl(W(x_0+h)-W(x_0)\bigr)\ge a^n-|A_n|\ge a^n\Bigl(1-\frac{|u|}{ab-1}\Bigr).
$$

**第四步：让 $n\to\infty$。** 如果参数满足 $ab-1>2\pi$（例如 $a=\frac1{10}$、$b=81$，$ab=8.1>1+2\pi$），则 $\frac{|u|}{ab-1}<\frac12$，于是

$$
\left|\frac{W(x_0+h)-W(x_0)}{h}\right|\ge\frac{\frac12a^n}{b^{-n}}=\frac12(ab)^n\longrightarrow+\infty\qquad(n\to\infty).
$$

注意 $h=h_n\to0$。差商沿这列 $h_n$ 无界，所以 $W$ 在 $x_0$ 不可导。$x_0$ 是任取的，故处处不可导。$\square$（在 $ab-1>2\pi$ 的情形）

> [!NOTE] 一般情形要补什么
> 对一般的 $0<a<1$、正奇数 $b$、$ab>1$（包括 $a=\frac12,b=3$），第二步的粗界 $\frac{2a^{n+1}}{1-a}$ 可能比主项 $a^n$ 还大，上面的四步估计不够用。这时要把后面的项按 $a^ku$ 的振荡更细致地分组求和（Hardy 1916 的技巧），结论仍然成立：$W$ 处处不可导。这个证明属于实分析课程的内容，本册不抄全，但你要知道上、下界里究竟在比什么。

**为什么“连续”和“处处不可导”不矛盾？** 连续只管 $\Delta W\to0$，可导要求 $\Delta W=O(h)$，即函数增量被 $|h|$ 压住。这里取 $h\sim b^{-n}$，第 $n$ 项能贡献 $\sim a^n$，而 $a^n=(ab)^n b^{-n}\gg b^{-n}$：增量比 $h$ 大得多，差商自然炸掉。事实上 Hardy 还证明了 $W(x+h)-W(x)=O(|h|^\alpha)$（$\alpha=\frac{\log(1/a)}{\log b}<1$）但做不到 $o(|h|^\alpha)$；用 6.2 的话说，$W$ 是粗糙的 Hölder 函数，指数小于 $1$。

## 空间填充曲线：把正方形塞满

**定理 6.5.3（Peano 1890；Hilbert 1891）**  存在连续满射

$$
\textcolor{blue}{\gamma:[0,1]\longrightarrow[0,1]^2}.
$$

也就是说，一条“连续曲线”的图像可以填满整个正方形。本册只讲构造思想和意义，不写具体映射公式（具体公式有不同版本，写错了反而误事）。

**构造思想（Hilbert 版）。** 第 $0$ 级是一条线段；第 $1$ 级把正方形分成 $4$ 个相等小正方形，把线段换成经过这 $4$ 个小正方形、首尾相接的折线；第 $2$ 级把每个小正方形再分成 $4$ 个更小的正方形，把上一级折线在每一小格里的那一段按同样方式“转一转、翻一翻”再走一遍。如此得到折线列 $\gamma_1,\gamma_2,\ldots$，$\gamma_n$ 经过全部 $4^n$ 个小正方形。每次细分，曲线在参数 $t$ 处的移动距离不超过 $C2^{-n}$，所以 $\gamma_n$ 一致收敛到连续曲线 $\gamma$。任取正方形中的点 $p$，每一级都有一个小正方形含 $p$；这些小正方形在构造中对应的参数区间是一层套一层的闭区间，有公共点 $t$，而 $\gamma_n(t)$ 就在含 $p$ 的那个第 $n$ 级小正方形里，所以 $\gamma(t)=\lim_n\gamma_n(t)=p$。这就是满射。

```mermaid
flowchart LR
    A["第 0 级：一条线段"] --> B["第 1 级：依次走过 4 个小格"]
    B --> C["第 2 级：每格再分 4 格，自相似重走"]
    C --> D["极限 γ：连续曲线填满正方形"]
```

**它不能是单射。** 若 $\gamma$ 是连续双射，则紧集 $[0,1]$ 到 Hausdorff 空间 $[0,1]^2$ 的连续双射是同胚。但去掉一个点：$[0,1]\setminus\{\frac12\}$ 是两个不连通的开段，而 $[0,1]^2\setminus\{\gamma(\frac12)\}$ 仍然道路连通，矛盾。所以 Peano 曲线必然“绕回来”：正方形中有的点会被经过不止一次，甚至无穷多次。这类曲线通常还处处不可导、长度无限；Hilbert 曲线是“无处可导的连续满射”的标准例子。

**意义。** 连续映射不必保住“一维”的直觉：线段的连续像可以是有内点的整个正方形。这里没有和基数打架（$|\mathbb R|=|\mathbb R^2|$），也没有和“连续单射是同胚”打架——恰恰是不单射让维数直觉逃走了。它和 Cantor 函数（连续满射、压平区间）、Weierstrass 函数（连续、无处可导）一起，逼着数学家把“连续”“可导”“曲线”“维数”这些词的定义磨得越来越准。

## 动手试试

1. 对 $a=\frac12$、$b=3$ 写出 $W(x)$ 的前四项，并计算 $W(0)$、$W(1)$、$W(\frac12)$、$W(\frac13)$。
2. 证明 $W$ 是偶函数且以 $2$ 为周期；用 M-test 说明 $W$ 的级数在 $\mathbb R$ 上一致收敛，并解释为什么这推出 $W$ 连续。
3. 判断并说明理由：(a) “连续函数最多只有有限个（或可数个）不可导点。”(b) “处处连续处处不可导是自相矛盾的。”(c) “Peano 曲线是 $[0,1]$ 到 $[0,1]^2$ 的连续双射。”(d) “因为 $[0,1]$ 与 $[0,1]^2$ 等势，所以存在从 $[0,1]$ 到 $[0,1]^2$ 的连续双射。”
4. 证明：连续的满射 $\gamma:[0,1]\to[0,1]^2$ 不可能单射（可以引用“紧集到 Hausdorff 空间的连续双射是同胚”）。

> [!SUCCESS]- 答案与提示
> 1. $W(x)=\cos\pi x+\frac12\cos3\pi x+\frac14\cos9\pi x+\frac18\cos27\pi x+\cdots$。$W(0)=\sum_{n\ge0}2^{-n}=2$；$W(1)=\sum_{n\ge0}2^{-n}\cos(3^n\pi)=\sum_{n\ge0}2^{-n}(-1)=-2$；$W(\frac12)=\sum_{n\ge0}2^{-n}\cos(3^n\pi/2)=0$（$3^n$ 为奇数，$\cos$ 都是 $0$）；$W(\frac13)=\cos\frac\pi3+\sum_{n\ge1}2^{-n}\cos(3^{n-1}\pi)=\frac12+\sum_{n\ge1}2^{-n}(-1)=\frac12-1=-\frac12$。
> 2. $W(-x)=\sum a^n\cos(-b^n\pi x)=\sum a^n\cos(b^n\pi x)=W(x)$。$W(x+2)=\sum a^n\cos(b^n\pi x+2b^n\pi)=W(x)$，因为 $b^n\in\mathbb Z$。$|a^n\cos(b^n\pi x)|\le a^n$ 且 $\sum a^n=\frac1{1-a}<\infty$，由 Weierstrass 判别法一致收敛；一致收敛的连续函数列（部分和）的极限连续：给定 $\varepsilon$，取 $N$ 使 $|W-W_N|<\varepsilon/3$，再用 $W_N$ 的连续性取 $\delta$ 即可。
> 3. (a) 错。$W$ 处处连续而处处不可导，不可导点是不可数无穷多个（事实上是全体实数）。(b) 错。连续只说 $\Delta W\to0$，可导还要 $\Delta W/h$ 有有限极限；$W$ 的增量只被 $|h|^\alpha$（$\alpha<1$）控制，差商可以无界，两者不矛盾。(c) 错。Peano 曲线只是满射，不单射；连续双射 [0,1]→[0,1]^2 不存在（见第 4 题）。(d) 错。等势只保证存在双射，不保证双射连续；连续双射 [0,1]→[0,1]^2 若存在就是同胚，但 [0,1] 去掉内点不连通，正方形去掉一点仍道路连通，矛盾。
> 4. 设 $\gamma:[0,1]\to[0,1]^2$ 连续、满射且单射，即连续双射。紧集到 Hausdorff 空间的连续双射是同胚（标准拓扑结论：任取 $[0,1]$ 中的闭集 $C$，则 $C$ 紧，连续像 $\gamma(C)$ 紧；$[0,1]^2$ 是 Hausdorff 空间，故 $\gamma(C)$ 是闭集。而 $(\gamma^{-1})^{-1}(C)=\gamma(C)$，所以逆映射 $\gamma^{-1}$ 把闭集的原像映成闭集，因而连续）。于是删去点 $\gamma(\frac12)$：$[0,1]\setminus\{\frac12\}=[0,\frac12)\cup(\frac12,1]$ 不连通；但 $[0,1]^2\setminus\{\gamma(\frac12)\}$ 道路连通：任取两点，用折线绕开那一个点即可。同胚应保持连通性，矛盾。所以 $\gamma$ 不可能单射。
