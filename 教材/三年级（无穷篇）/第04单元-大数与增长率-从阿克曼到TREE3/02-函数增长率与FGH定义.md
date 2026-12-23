# 4.2 函数增长率与 FGH 定义

小朋友，假设有两台“做功机器”。甲机器每按一次按钮，多搬 $1$ 块糖；乙机器每按一次按钮，把现有的糖翻一倍。只按 $3$ 次时，两台机器差不了多少；可按 $100$ 次呢？乙机器早就把糖果堆到银河系外面去了。

比较两台机器，不能只看某一次谁搬得多，要看**当按钮次数 $n$ 越来越大时，谁一直领先**。这就是“最终支配”。

## 最终支配与函数迭代

**定义 4.2.1（最终支配，eventual domination）**  
设 $f,g:\mathbb N_{>0}\to\mathbb N_{>0}$。如果存在 $N\in\mathbb N_{>0}$，使得对一切 $n\ge N$ 都有
$$
\textcolor{red}{f(n)<g(n)},
$$
就称 $g$ **最终支配** $f$，记作 $\textcolor{blue}{f\prec g}$。

注意“最终”两个字：前头几项谁大谁小不算数，只要从某一项开始 $g$ 一直严格超过 $f$ 就行。例如 $f(n)=1000n$ 与 $g(n)=n^2$，在 $n<1000$ 时 $f$ 领先，但 $n>1000$ 后 $g$ 一直领先，所以 $f\prec g$。

最终支配不是全序：让 $f(n)$ 在奇数处取 $n$、偶数处取 $1$，$g(n)$ 反过来取，二者谁也最终支配不了谁。不过我们下面构造的 FGH 层级会排成整齐的阶梯。

**定义 4.2.2（迭代）**  
对函数 $f:\mathbb N_{>0}\to\mathbb N_{>0}$，定义
$$
\textcolor{blue}{f^0(n)=n},\qquad
\textcolor{blue}{f^{k+1}(n)=f\bigl(f^k(n)\bigr)}\quad(k\ge0).
$$
也就是把 $f$ 连续做 $k$ 次；注意这里 $\textcolor{red}{f^k\text{ 是迭代，不是 }k\text{ 次方}}$。

## 基本列：极限序数的“下楼梯”

FGH 的下标是序数。后继序数 $\alpha+1$ 好办：拿 $\alpha$ 层反复迭代。极限序数 $\lambda$ 自己不是任何序数的后继，我们就给它配一条通往下面的“楼梯”——基本列（fundamental sequence）。

**定义 4.2.3（$\varepsilon_0$ 以下的基本列）**  
对非零极限序数 $\lambda<\varepsilon_0$ 和 $n\ge1$，先把 $\lambda$ 写成 Cantor 正规形，并把最后一项留下、其余全部并入前缀 $\gamma$：即要么 $\lambda=\gamma+\omega^{\beta+1}$（$\gamma=0$ 或 $\gamma$ 的正规形中所有指数都 $\ge\beta+1$），要么 $\lambda=\gamma+\omega^\beta$（$\beta$ 为极限序数，$\gamma=0$ 或 $\gamma$ 的指数都 $\ge\beta$）；这样的 $\gamma$ 唯一。规定：

- $\omega[n]=n$；
- 若 $\lambda=\gamma+\omega^{\beta+1}$，则 $\lambda[n]=\gamma+\omega^\beta\cdot n$；
- 若 $\lambda=\gamma+\omega^\beta$ 且 $\beta$ 是极限序数，则 $\lambda[n]=\gamma+\omega^{\beta[n]}$。

第一条其实是第二条在 $\omega=\omega^{0+1}$ 时的特例，单独列出来方便记。因为每个非零极限序数的 Cantor 正规形最后一项总能写成这两种样子，所以每个 $\lambda$ 都有基本列，并且 $\lambda[n]<\lambda$。

最后约定 $\varepsilon_0$ 的基本列：
$$
\textcolor{blue}{\varepsilon_0[n]=\tau_n},\qquad
\tau_0=1,\quad \tau_{k+1}=\omega^{\tau_k}.
$$
也就是 $\tau_1=\omega,\ \tau_2=\omega^\omega,\ \tau_3=\omega^{\omega^\omega},\dots$。有的书把这个塔序列记作 $\omega_n$；本册不这样写，免得和第 2、3 单元的初始序数 $\omega_n$ 混起来。

例如：
$$
(\omega\cdot2)[n]=\omega+n,\qquad
(\omega^2)[n]=\omega\cdot n,\qquad
(\omega^\omega)[n]=\omega^n,\qquad
(\omega^{\omega^\omega})[n]=\omega^{\omega^n}.
$$

## FGH 的定义

现在可以正式定义快速增长的层级（fast-growing hierarchy，FGH）了。它最早由 Löb 与 Wainer 系统整理；有的书把 $F_\alpha$ 写成 $f_\alpha$，本册统一用大写 $F$。

**定义 4.2.4（FGH，本册统一约定）**  
对 $n\in\mathbb N_{>0}$ 递归定义：
$$
\textcolor{blue}{F_0(n)=n+1},
$$
$$
\textcolor{blue}{F_{\alpha+1}(n)=F_\alpha^{\,n+1}(n)},
$$
$$
\textcolor{blue}{F_\lambda(n)=F_{\lambda[n]}(n)}\qquad(\lambda\text{ 为非零极限序数}).
$$
本节先在 $\alpha<\varepsilon_0$ 的范围内使用；第 4.4 节把下标继续推进，第 4.5 节再走到 $\Gamma_0$ 和小 Veblen 序数。

因为 $\lambda[n]<\lambda$，这是合法的超限递归：要定义第 $\alpha$ 层，只需要前面更低层的函数。后继步把上一层反复迭代，极限步沿基本列调用更低的层，所以下标越大，机器越厉害。

## 先算三层：$F_0,F_1,F_2$

**$F_0$：** 直接加一，
$$
F_0(n)=n+1.
$$

**$F_1$：** 把加一做 $n+1$ 次，
$$
F_1(n)=F_0^{\,n+1}(n)=n+(n+1)=\textcolor{green}{2n+1}.
$$

**$F_2$：** 把 $F_1$ 做 $n+1$ 次。先用归纳证明一个迭代公式：对 $k\ge0$，
$$
F_1^k(x)=2^k(x+1)-1.
$$
$k=0$ 时右边是 $x$；若对 $k$ 成立，则
$$
F_1(F_1^k(x))=2\bigl(2^k(x+1)-1\bigr)+1=2^{k+1}(x+1)-1.
$$
取 $k=n+1$、$x=n$，得到
$$
\textcolor{green}{F_2(n)=(n+1)2^{n+1}-1}.
$$
它不是纯的 $n2^n$，但只差一个因子 $2$ 和低阶项，增长级别是指数级。

| $n$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- |
| $F_0(n)=n+1$ | $2$ | $3$ | $4$ | $5$ |
| $F_1(n)=2n+1$ | $3$ | $5$ | $7$ | $9$ |
| $F_2(n)=(n+1)2^{n+1}-1$ | $7$ | $23$ | $63$ | $159$ |

## 为什么拿序数当索引

小朋友可能会问：下标用 $1,2,3,\dots$ 不就行了吗，为什么要搬出 $\omega$、$\omega^\omega$？

- **有限下标只数得清有限级超运算。** 每个固定的 $k$ 都只是“再加一层”，可要描述“层数本身随 $n$ 增长”的机器，就需要一条新的规则。
- **$\omega$ 正好表示“把所有有限层排成一队并取对角线”。** 规定 $\omega[n]=n$ 后，$F_\omega(n)=F_n(n)$：输入 $n$ 时，它调用第 $n$ 层。这一层就跳出了每个固定有限层 $F_k$。
- **后继与极限对应两种“变强”方式。** 后继 $\alpha+1$ 是“把第 $\alpha$ 层反复做 $n+1$ 次”；极限 $\lambda$ 是“沿基本列看第 $\lambda[n]$ 层”。所以序数下标记录的不是“数有多大”，而是“递归可以套多少层、每一层允许怎样调用下面”。

> [!IMPORTANT] 规范化不同，不要硬对等号
> 有的书把 $F_0$ 取成 $2n$，有的把后继定义里的迭代次数取 $n$ 次而不是 $n+1$ 次，有的把 $\omega[n]$ 取成 $n+1$。这些改动会让具体数值变化，还可能造成下标平移；但“后一层最终支配前一层”“极限层跨过所有下面各层”这样的$\textcolor{green}{\text{层级结构不变}}$。本册从头到尾使用定义 4.2.4；跟别的书比较前，先核对它的约定。

## 动手试试

1. 算一算：$F_1(5)$ 和 $F_2(3)$ 各是多少？
2. 不查表，直接用定义证明 $F_1(n)=2n+1$。
3. 计算 $F_\omega(2)$，并用定义把 $F_\omega(3)$ 写成有限层 $F_k$ 表达式（不必算出最终十进制）。
4. 判断并说明理由：“把 $\omega[n]=n$ 改成 $\omega[n]=n+1$，FGH 的层级就整体塌掉了。”

> [!SUCCESS]- 答案与提示
> 1. $F_1(5)=2\cdot5+1=11$；$F_2(3)=(3+1)2^{3+1}-1=4\cdot16-1=63$。
> 2. $F_0$ 每做一次把输入加 $1$，所以 $F_0^k(n)=n+k$。由定义 $F_1(n)=F_0^{n+1}(n)=n+(n+1)=2n+1$。
> 3. 因为 $\omega[2]=2$，所以 $F_\omega(2)=F_2(2)=23$；因为 $\omega[3]=3$，所以 $F_\omega(3)=F_3(3)=F_2^{\,4}(3)$（其中 $F_2(3)=63$）。
> 4. 错。改 $\omega[n]$ 只会改变具体数值和下标平移，$F_\omega(n)$ 仍然跨过所有固定有限层，层级的最终支配关系不变；这属于规范化差异，不是层级坍塌。
