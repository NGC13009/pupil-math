# 4.1 大数直觉：指数塔与 Knuth 箭头

小朋友，如果一张纸只有 $0.1$ 毫米厚，对折一次变 $0.2$ 毫米，对折两次变 $0.4$ 毫米，对折 $100$ 次呢？答案早就冲出地球了。可这还只是 $2^{100}$ 级的“普通乘方”。今天我们往上再爬几层，看看什么叫“写都写不完的有限数”。

先打个预防针：这一节出现的每一个数都是**有限自然数**，不是无穷大。它们的值完全确定，只是十进制写法太长，地球上没有哪张纸装得下。

## 从指数塔开始

**定义 4.1.1（指数塔）**  
设 $a\ge2$，递归规定 $a\uparrow\uparrow 0=1$，$a\uparrow\uparrow(n+1)=a^{\,a\uparrow\uparrow n}$（$n\ge0$）。
这里 $\textcolor{blue}{a\uparrow\uparrow n}$ 读作“$a$ 的 $n$ 重指数塔”，意思是把 $n$ 个 $a$ 从右往左摞起来乘方：
$$
a\uparrow\uparrow n=\underbrace{a^{a^{\cdot^{\cdot^{\,a}}}}}_{n\text{ 个 }a}.
$$
例如 $a\uparrow\uparrow1=a$，$a\uparrow\uparrow2=a^a$，$a\uparrow\uparrow3=a^{a^a}$，$a\uparrow\uparrow4=a^{a^{a^a}}$。

注意塔是从**右上角**往下盖的：$a^{a^a}$ 先算最上面那个 $a^a$，不是从左下往右算的 $(a^a)^a=a^{a^2}$。这两个数差得很远。

小朋友可以这样记：$\uparrow\uparrow$ 每加 $1$，不是乘一个 $a$，而是把**整座塔的高度**再垫高一层。

## Knuth 上箭头

只摞 $a$，摞到 $100$ 层就累了。高德纳（Donald Knuth）想了个办法：用箭头个数记录“现在是哪一级运算”。

**定义 4.1.2（Knuth 上箭头）**  
设 $a\ge2$，$n\ge1$，$b\ge0$。记 $\textcolor{blue}{a\uparrow^n b}$ 为“$n$ 个上箭头”的运算（$n=1$ 时写 $a\uparrow b=a^b$）。递归规定：
$$
a\uparrow^1 b=a^b;
$$
对 $n\ge2$，
$$
\textcolor{red}{a\uparrow^n 0=1},\qquad
\textcolor{red}{a\uparrow^n(b+1)=a\uparrow^{n-1}\bigl(a\uparrow^n b\bigr)}.
$$
常见的短写法是 $a\uparrow\uparrow b=a\uparrow^2 b$，$a\uparrow\uparrow\uparrow b=a\uparrow^3 b$，$a\uparrow\uparrow\uparrow\uparrow b=a\uparrow^4 b$。

这条递归要慢慢读：算 $a\uparrow^n(b+1)$ 时，先算出“少一个 $b$”的 $a\uparrow^n b$，再拿它当上一层运算 $a\uparrow^{n-1}$ 的**右边输入**。所以：

- 指数运算 $\uparrow$ 重复 $b$ 次，就变成 $\uparrow\uparrow$；
- $\uparrow\uparrow$ 重复 $b$ 次，就变成 $\uparrow\uparrow\uparrow$；
- 每多一个箭头，就是跳到**上一级超运算**。

由定义还能直接算出一个常用边界：
$$
\textcolor{green}{a\uparrow^n 1=a\qquad(a\ge2,\ n\ge1)}.
$$
证明用归纳：$n=1$ 时 $a^1=a$；若对 $n-1$ 成立，则 $a\uparrow^n1=a\uparrow^{n-1}(a\uparrow^n0)=a\uparrow^{n-1}1=a$。于是对 $n\ge2$，
$$
a\uparrow^n2=a\uparrow^{n-1}(a\uparrow^n1)=a\uparrow^{n-1}a.
$$
这条小公式马上会制造一个大巧合。

## 算几个真正吓人的例子

先看小朋友最熟的：
$$
3\uparrow\uparrow2=3^3=27,\qquad
3\uparrow\uparrow3=3^{3^3}=3^{27}=7\,625\,597\,484\,987.
$$
七万多亿（约 $7.6\times10^{12}$），已经比全世界每人分一万颗糖还多。可它只是 $\uparrow\uparrow$ 的第 3 层。

再看三箭头：
$$
3\uparrow\uparrow\uparrow2=3\uparrow\uparrow3=3^{27}.
$$
这里出现了 $\textcolor{red}{3\uparrow\uparrow3=3\uparrow\uparrow\uparrow2}$：别以为箭头多的那个一定在任何位置都更大，右边写 $2$ 时，多一个箭头只是把前一级运算作用在 $3$ 上，结果正好和少一个箭头、右边写 $3$ 一样。

那右边写 $3$ 呢？
$$
3\uparrow\uparrow\uparrow3
=3\uparrow\uparrow(3\uparrow\uparrow\uparrow2)
=3\uparrow\uparrow(3\uparrow\uparrow3)
=3\uparrow\uparrow(3^{27}).
$$
所以 $3\uparrow\uparrow\uparrow3$ 是一座$\textcolor{blue}{\text{高度为 }3^{27}\text{ 的 }3\text{ 指数塔}}$。塔高不是 $3$，也不是 $27$，而是 $7\,625\,597\,484\,987$ 层。把全宇宙的原子拿来当纸，也写不下这座塔。

| 记号 | 展开后的意思 | 大小 |
| --- | --- | --- |
| $3\uparrow3$ | $3^3$ | $27$ |
| $3\uparrow\uparrow2$ | $3^3$ | $27$ |
| $3\uparrow\uparrow3$ | $3^{3^3}=3^{27}$ | $7\,625\,597\,484\,987$ |
| $3\uparrow\uparrow\uparrow2$ | $3\uparrow\uparrow3$ | 同上，恰好相等 |
| $3\uparrow\uparrow\uparrow3$ | 高度为 $3^{27}$ 的 $3$ 指数塔 | 无法写出十进制 |

再看四箭头的一点点：
$$
3\uparrow^4 2=3\uparrow^3 3=3\uparrow\uparrow\uparrow3,
$$
而 $3\uparrow^4 3=3\uparrow^3(3\uparrow^4 2)$，也就是把三箭头层级再作用在那个“高度 $3^{27}$ 的塔”上。四箭头刚露出一个角，已经不像人能算的东西了。

> [!NOTE] 箭头数不是越大就一定处处越大
> 对 $a\ge3$、$b\ge2$，固定 $a,b$ 时箭头越多值越大；但右边较小时会有巧合，例如 $3\uparrow\uparrow3=3\uparrow\uparrow\uparrow2$。比较大小时要回到定义，不能只数箭头个数。

## Graham 数：64 轮“把大数当箭头数”

现在可以请出大名鼎鼎的 Graham 数了。它不是一个新运算，而是把上箭头反复套了 $64$ 轮。

**定义 4.1.3（Graham 数，标准 Gardner 版本）**  
定义
$$
\textcolor{blue}{g_1}=3\uparrow^4 3=3\uparrow\uparrow\uparrow\uparrow3,
$$
并对 $n\ge1$ 递归定义
$$
\textcolor{blue}{g_{n+1}}=3\uparrow^{\,g_n}3.
$$
最后令
$$
\textcolor{green}{G=g_{64}}.
$$

```mermaid
flowchart LR
    A["g₁：4 个箭头"] --> B["g₂：g₁ 个箭头"]
    B --> C["g₃：g₂ 个箭头"]
    C --> D["…… 共 64 轮"]
    D --> E["g₆₄ = G：g₆₃ 个箭头"]
```

读法一定要抠准：

- $g_1$ 有 $4$ 个箭头；
- $g_2=3\uparrow^{g_1}3$，箭头个数是 $g_1$；
- $g_3$ 的箭头个数是 $g_2$；
- 依此类推，$\textcolor{red}{G=g_{64}\text{ 的箭头个数是 }g_{63}}$，不是 $64$，也不是 $g_{64}$。
- 数字 $64$ 表示“套了多少轮”，不是“有多少个箭头”。

为什么说这已经是“另一个世界”？$g_1$ 虽然已经是四箭头级，但还算能用上箭头写出来；到了 $g_2$，箭头个数本身变成了 $g_1$ 那么大。你想写“$3$ 上箭头 $g_1$ 次 $3$”，光把箭头数出来就要先数完 $g_1$ 个箭头，而 $g_1$ 连十进制都写不下。后面还有 $62$ 轮。它的定义只用了几行，值却是一个完全确定的有限自然数。

> [!WARNING] 关于 Graham 数的三句防错话
> 1. $G$ 是某个 Ramsey 问题的上界，$\textcolor{red}{\text{不是“最大的数”}}$；$G+1$ 就比它大。
> 2. 不要说“$G$ 有 $g_{63}$ 层箭头塔”之类的绕口令；准确说法是：$G=g_{64}$，而 $g_{64}=3\uparrow^{g_{63}}3$ 的箭头个数为 $g_{63}$。
> 3. 先记住 $G$ 在有限层级的很高处；第 4.6 节会看到，它仍然远小于 $\mathrm{TREE}(3)$。

## 动手试试

1. 算一算：$2\uparrow\uparrow4$ 和 $3\uparrow\uparrow2$ 各是多少？
2. 把 $3\uparrow\uparrow3$、$3\uparrow\uparrow\uparrow2$、$3\uparrow\uparrow\uparrow3$ 按从小到大排列，相等的要标明相等，并说明理由。
3. 填空：$g_1$ 有 $\underline{\qquad}$ 个箭头；$g_2$ 有 $\underline{\qquad}$ 个箭头；$G=g_{64}$ 有 $\underline{\qquad}$ 个箭头；$64$ 数的是 $\underline{\qquad}$。
4. 有人说：“$3\uparrow\uparrow\uparrow3$ 是一座高度为 $3$（或者 $27$）的指数塔。”这句话对不对？它的塔高到底是多少？

> [!SUCCESS]- 答案与提示
> 1. $2\uparrow\uparrow4=2^{2^{2^2}}=2^{16}=65\,536$；$3\uparrow\uparrow2=3^3=27$。
> 2. $3\uparrow\uparrow3=3^{27}$；$3\uparrow\uparrow\uparrow2=3\uparrow\uparrow3=3^{27}$，所以前两个相等；$3\uparrow\uparrow\uparrow3=3\uparrow\uparrow(3\uparrow\uparrow\uparrow2)=3\uparrow\uparrow(3^{27})$，远大于它们。故 $3\uparrow\uparrow3=3\uparrow\uparrow\uparrow2<3\uparrow\uparrow\uparrow3$。
> 3. $4$；$g_1$；$g_{63}$；递归套了多少轮（共 $64$ 轮）。
> 4. 不对。由递归 $3\uparrow\uparrow\uparrow3=3\uparrow\uparrow(3\uparrow\uparrow\uparrow2)$，而 $3\uparrow\uparrow\uparrow2=3\uparrow\uparrow3=3^{27}$；所以它是高度为 $3^{27}=7\,625\,597\,484\,987$ 的 $3$ 指数塔，不是高度 $3$ 或 $27$。
