# 7.2 Curry–Howard–Lambek 对应：类型、程序、证明、态射

小朋友，你有没有发现，三种完全不同的说法其实在讲同一件事？

- 逻辑学家说：从假设 $A$ 能推出 $A$（同一律）；从 $A$ 和 $B$ 能推出 $A\land B$（合取引入）；从 $A\Rightarrow B$ 和 $A$ 能推出 $B$（蕴含消去）。
- 学类型的人说：在上下文 $x:A$ 里有变量 $x:A$；有 $s:A,t:B$ 就能造出配对 $\langle s,t\rangle:A\times B$；有函数 $f:A\to B$ 和参数 $a:A$ 就能应用 $f\,a:B$。
- 学范畴的人说：对象 $A$ 到自己的恒等箭头 $1_A$；有箭头 $A\to B$ 与 $B\to C$ 就能复合；笛卡尔闭范畴有乘积与指数对象，$\lambda$ 抽象是柯里化 $\Lambda$，应用是求值 $\mathrm{ev}$。

这三张脸属于同一个结构，就叫 **Curry–Howard–Lambek 对应**（有时分开叫 Curry–Howard 对应与 Lambek 对应）。本节要做的，是把**简单类型 $\lambda$ 演算**与**笛卡尔闭范畴**的对应逐条写清楚，并说明哪些是本节真正核对了的、哪些只是地图。先打一针预防针：$\textcolor{red}{\text{这里只处理非依赖的简单类型片段，不是把二年级的全部 CIC 依赖类型都等同于 CCC}}$。

## 简单类型 $\lambda$ 演算：类型、上下文与项

**定义 7.2.1（简单类型，simple types）**  
固定一组**基本类型**（base types）$\mathcal B$（例如 $\mathsf{o}$、$\mathsf{nat}$ 等符号）。类型由以下语法生成：
$$A,B\ ::=\ \mathsf b\ \mid\ 1\ \mid\ A\times B\ \mid\ A\to B\qquad(\mathsf b\in\mathcal B).$$
分别读作：基本类型、单位类型、乘积类型、函数类型。这里的 $\times$ 与 $\to$ 只是形式符号，还没有赋予集合意义；它们将分别对应笛卡尔闭范畴的积与指数对象。

**定义 7.2.2（上下文与类型判断）**  
**上下文**（context）是一列形式为 $x_1:A_1,\ldots,x_n:A_n$ 的变量声明，其中变量 $x_1,\ldots,x_n$ 互不相同。记作 $\Gamma$；空上下文记作 $\cdot$。若在上下文 $\Gamma$ 中项 $t$ 的类型是 $A$，记作
$$\Gamma\vdash t:A.$$
项与类型由下面这些规则生成（共六类：变量、单位、配对、第一/第二投影、$\lambda$ 抽象、应用；省略弱化、交换等结构规则：实际使用时可以在上下文里增加不用的变量或重排变量，语义上分别是投影与重排同构）。下文按典范同构把空积单位对象 $1\times A$ 与 $A$（以及 $A\times1$ 与 $A$）识别，并省略由此产生的单位同构记号；严格实现时在相应位置补上投影及其逆即可。

$$\frac{}{\Gamma,x:A\ \vdash\ x:A}\qquad
\frac{}{\Gamma\ \vdash\ \star:1}$$

$$\frac{\Gamma\vdash s:A\qquad \Gamma\vdash t:B}
{\Gamma\vdash \langle s,t\rangle:A\times B}\qquad
\frac{\Gamma\vdash u:A\times B}{\Gamma\vdash \pi_1 u:A}\qquad
\frac{\Gamma\vdash u:A\times B}{\Gamma\vdash \pi_2 u:B}$$

$$\frac{\Gamma,x:A\vdash t:B}{\Gamma\vdash \lambda x.t:A\to B}\qquad
\frac{\Gamma\vdash s:A\to B\qquad \Gamma\vdash t:A}{\Gamma\vdash s\,t:B}.$$

依次称为变量规则、单位规则、配对规则、第一/第二投影规则、$\lambda$ 抽象规则、应用规则。$\lambda x.t$ 中的 $x$ 是绑定变量；$s\,t$ 表示把函数 $s$ 用在 $t$ 上。

**定义 7.2.3（$\beta$ 与 $\eta$ 等式）**  
记 $t[s/x]$ 为把 $t$ 中所有自由的 $x$ 替换成 $s$ 所得的项（替换时避开绑定变量，必要时给绑定变量改名；项按绑定变量换名的 $\alpha$-等价视为同一语法对象）。由以下等式生成的**同余关系**（对项构造取上下文闭合）记作 $\equiv$：

- **函数 $\beta$ 等式**：若 $\Gamma,x:A\vdash t:B$ 且 $\Gamma\vdash s:A$，则
  $$(\lambda x.t)\,s\ \equiv\ t[s/x].$$
- **函数 $\eta$ 等式**：若 $\Gamma\vdash t:A\to B$ 且 $x$ 不在 $\Gamma$ 的声明中、也不在 $t$ 中自由出现，则
  $$\lambda x.(t\,x)\ \equiv\ t.$$
- **乘积 $\beta$ 等式**：
  $$\pi_1\langle s,t\rangle\equiv s,\qquad \pi_2\langle s,t\rangle\equiv t.$$
- **乘积 $\eta$ 等式**：若 $\Gamma\vdash u:A\times B$，则
  $$\langle\pi_1 u,\pi_2 u\rangle\equiv u.$$
- **单位 $\eta$ 等式**：若 $\Gamma\vdash t:1$，则 $t\equiv\star$。注意上下文中的变量 $x:1$ 也是类型 $1$ 的项，它在语法上并不就是 $\star$；$x\equiv\star$ 正是这条带上下文的单位 $\eta$ 等式的一例。空上下文下单位规则只引入 $\star$，但一般上下文里还可能有类型为 $1$ 的变量或复合项。

## 翻译到笛卡尔闭范畴

现在设 $\mathcal C$ 是一个笛卡尔闭范畴（7.1 节），并给每个基本类型 $\mathsf b$ 指定一个对象 $\llbracket\mathsf b\rrbracket\in\mathcal C$。把类型递归翻译成对象：

$$\llbracket 1\rrbracket:=1,\qquad
\llbracket A\times B\rrbracket:=\llbracket A\rrbracket\times\llbracket B\rrbracket,\qquad
\llbracket A\to B\rrbracket:=\llbracket B\rrbracket^{\llbracket A\rrbracket}.$$

> [!WARNING] 箭头与指数的方向
> 函数类型 $A\to B$ 对应指数对象 $\llbracket B\rrbracket^{\llbracket A\rrbracket}$：$A$ 是定义域，放在指数位置；$B$ 是值域，放在底数位置。这和 7.1 节 $B^A$ 的约定完全一致，**不要写成 $\llbracket A\rrbracket^{\llbracket B\rrbracket}$**。

上下文按变量的顺序翻译成乘积对象：
$$\llbracket\cdot\rrbracket:=1,\qquad
\llbracket\Gamma,x:A\rrbracket:=\llbracket\Gamma\rrbracket\times\llbracket A\rrbracket.$$
对每个类型判断 $\Gamma\vdash t:A$，递归定义它所指的态射
$$\llbracket t\rrbracket_\Gamma:\llbracket\Gamma\rrbracket\longrightarrow\llbracket A\rrbracket$$
如下：

| 项的形式 | 态射的定义 |
| --- | --- |
| 变量 $x_i:A_i$（$\Gamma=x_1:A_1,\ldots,x_n:A_n$） | 第 $i$ 个投影 $\pi_i:\llbracket\Gamma\rrbracket\to\llbracket A_i\rrbracket$ |
| 单位 $\star:1$ | 到终止对象的唯一箭头 $!:\llbracket\Gamma\rrbracket\to1$ |
| 配对 $\langle s,t\rangle:A\times B$ | $\langle\llbracket s\rrbracket,\llbracket t\rrbracket\rangle:\llbracket\Gamma\rrbracket\to\llbracket A\rrbracket\times\llbracket B\rrbracket$ |
| 投影 $\pi_1 u:A$ | $p_1\circ\llbracket u\rrbracket$，其中 $p_1:\llbracket A\rrbracket\times\llbracket B\rrbracket\to\llbracket A\rrbracket$ |
| 投影 $\pi_2 u:B$ | $p_2\circ\llbracket u\rrbracket$ |
| 抽象 $\lambda x.t:A\to B$ | 令 $f=\llbracket t\rrbracket_{\Gamma,x:A}:\llbracket\Gamma\rrbracket\times\llbracket A\rrbracket\to\llbracket B\rrbracket$，定义 $\Lambda(f):\llbracket\Gamma\rrbracket\to\llbracket B\rrbracket^{\llbracket A\rrbracket}$ |
| 应用 $s\,t:B$ | $\mathrm{ev}_{\llbracket A\rrbracket,\llbracket B\rrbracket}\circ\langle\llbracket s\rrbracket,\llbracket t\rrbracket\rangle:\llbracket\Gamma\rrbracket\to\llbracket B\rrbracket$ |

这张表的每一行只用了前面已经证明过的泛性质：有限积（配对、投影、终止对象）与指数对象（$\Lambda$、求值）。没有用选择公理，也没有用排中律。

**定理 7.2.4（翻译相容性；关键情形核对）**  
按上表翻译后，每个可推导的类型判断 $\Gamma\vdash t:A$ 给出 CCC 中的态射 $\llbracket t\rrbracket_\Gamma:\llbracket\Gamma\rrbracket\to\llbracket A\rrbracket$；并且对下面列出的几类基本 $\beta\eta$ 等式，等式两边翻译成同一支态射。完整的结构归纳（包括替换引理的全部情形以及 $\equiv$ 作为同余关系在所有上下文中的闭合）本册不逐项展开，只把它作为翻译框架列出。

**核对关键情形。** 先列出**替换引理**：若 $\Gamma\vdash s:A$，$\Gamma,x:A\vdash t:B$，则
$$\llbracket t[s/x]\rrbracket_\Gamma=\llbracket t\rrbracket_{\Gamma,x:A}\circ\langle 1_{\llbracket\Gamma\rrbracket},\llbracket s\rrbracket_\Gamma\rangle.$$
它的证明是对 $t$ 的结构归纳：变量、单位、配对、投影、应用逐项由复合与泛性质得到，$\lambda$ 情形再用 $\Lambda$ 的唯一性；本册不逐项展开这个归纳（下面 $\beta$ 情形的核对以替换引理为前提，不把它冒充完整结构归纳证明）。下面核对几条核心等式：

- **函数 $\beta$**：令 $f=\llbracket t\rrbracket_{\Gamma,x:A}$。则
  $$\begin{aligned}
  \llbracket(\lambda x.t)\,s\rrbracket_\Gamma
  &=\mathrm{ev}\circ\bigl\langle\Lambda(f),\llbracket s\rrbracket_\Gamma\bigr\rangle\\
  &=\mathrm{ev}\circ(\Lambda(f)\times1_A)\circ\langle1_{\llbracket\Gamma\rrbracket},\llbracket s\rrbracket_\Gamma\rangle\\
  &=f\circ\langle1_{\llbracket\Gamma\rrbracket},\llbracket s\rrbracket_\Gamma\rangle
  =\llbracket t[s/x]\rrbracket_\Gamma.
  \end{aligned}$$
  第二个等号来自积的泛性质：$(h\times1_A)\circ\langle1,x\rangle=\langle h,x\rangle$；第三个等号是 7.1 节定义 7.1.1 的交换等式；最后一步是替换引理。
- **函数 $\eta$**：对 $g=\llbracket t\rrbracket_\Gamma:\llbracket\Gamma\rrbracket\to\llbracket B\rrbracket^{\llbracket A\rrbracket}$，
  $$\llbracket\lambda x.(t\,x)\rrbracket_\Gamma
  =\Lambda\bigl(\mathrm{ev}\circ(g\times1_A)\bigr)=g=\llbracket t\rrbracket_\Gamma,$$
  这里 $\llbracket t\,x\rrbracket_{\Gamma,x:A}=\mathrm{ev}\circ(g\times1_A)$，最后一步是命题 7.1.2 的逆公式 $\Lambda^{-1}(g)=\mathrm{ev}\circ(g\times1_A)$。
- **乘积 $\beta$ 与 $\eta$**：$\llbracket\pi_1\langle s,t\rangle\rrbracket=p_1\circ\langle\llbracket s\rrbracket,\llbracket t\rrbracket\rangle=\llbracket s\rrbracket$，$\pi_2$ 同理；$\llbracket\langle\pi_1u,\pi_2u\rangle\rrbracket=\langle p_1\circ\llbracket u\rrbracket,p_2\circ\llbracket u\rrbracket\rangle=1_{\llbracket A\rrbracket\times\llbracket B\rrbracket}\circ\llbracket u\rrbracket=\llbracket u\rrbracket$，后一个等号是积泛性质中“两分量都是 $p_1\circ\llbracket u\rrbracket$、$p_2\circ\llbracket u\rrbracket$ 的箭头等于 $\llbracket u\rrbracket$”。单位情形：若 $\Gamma\vdash t:1$，则 $\llbracket t\rrbracket_\Gamma$ 与 $\llbracket\star\rrbracket_\Gamma$ 都是从 $\llbracket\Gamma\rrbracket$ 到终止对象 $1$ 的箭头，由终止对象箭头的唯一性相等；这也覆盖变量 $x:1$ 的情形。其余生成等式与结构归纳步骤本册不逐项展开。

> [!IMPORTANT] 本节证明了什么、没证明什么
> 上面核对的是**翻译框架与关键情形**：每个可推导的类型判断都按表给出 CCC 中的态射，函数 $\beta/\eta$、乘积 $\beta/\eta$ 与单位等几类基本等式两边翻译相同；完整的结构归纳与全部生成等式本册没有逐项展开（因此这里不声称已给出全套形式化的健全性证明）。反方向上，可以把类型当作对象、把上下文中的项模 $\beta\eta$ 当作态射，构造出“语法范畴”，并证明它是笛卡尔闭的、而且是带基本类型自由生成的笛卡尔闭范畴（这是 Lambek 对应的核心定理）。本册**不展开**这个语法范畴的完整构造、自由度证明与类型检查算法；我们只给可逐条核对的翻译表与上述关键等式。$\textcolor{red}{\text{不要把本节理解成“全部依赖类型论/CIC 已在此被严格等同于拓扑斯”}}$。

## 精确对照表

| 类型论 / 逻辑 / 范畴论 | 类型论说法 | 逻辑读法 | 范畴论说法（CCC 中） |
| --- | --- | --- | --- |
| 类型 | $A$ | 命题 $A$ | 对象 $\llbracket A\rrbracket$ |
| 上下文 | $\Gamma=x_1:A_1,\ldots,x_n:A_n$ | 一组假设 | 乘积对象 $\llbracket\Gamma\rrbracket$ |
| 空上下文 | $\cdot$ | 不依赖假设 | 终止对象 $1$ |
| 判断 | $\Gamma\vdash t:A$ | 由 $\Gamma$ 推出 $A$ 的证明 | 态射 $\llbracket\Gamma\rrbracket\to\llbracket A\rrbracket$ |
| 单位类型 | $\star:1$ | 真 $\top$ | 终止对象 $1$ |
| 乘积类型 | $A\times B$；配对与投影 | 合取 $A\land B$；合取引入与消去 | 积对象；$\langle\cdot,\cdot\rangle$ 与投影 |
| 函数类型 | $A\to B$ | 蕴含 $A\Rightarrow B$ | 指数对象 $B^A$ |
| 抽象与应用 | $\lambda x.t$ 与 $s\,t$ | 蕴含引入与蕴含消去 | 柯里化 $\Lambda$ 与求值 $\mathrm{ev}$ |
| 变量 | $x:A$ | 使用假设 | 投影 |
| 代入 | $t[s/x]$ | 证明的拼接 / 切消 | 复合 |
| $\beta$ 等式 | $(\lambda x.t)s\equiv t[s/x]$ | 化简一步证明 | $\mathrm{ev}\circ(\Lambda(f)\times1_A)=f$ |
| $\eta$ 等式 | $\lambda x.(t\,x)\equiv t$ | 证明的外延唯一性 | $\Lambda(\mathrm{ev}\circ(g\times1_A))=g$ |

这张表也解释了为什么说**“证明即程序”“命题即类型”**：在类型论一侧，类型 $A$ 是命题，项 $t:A$ 是 $A$ 的证明；同时把类型看成数据规格，项 $t:A$ 又是从输入到类型 $A$ 数据的程序。在范畴论一侧，命题被对象替代，证明被从上下文对象到命题对象的箭头替代，证明的化简与拼接变成求值、$\beta\eta$ 与复合。三者说的是同一批结构，但用词和侧重点不同。注意：记录类型（record）在有名字的积之上加了字段，本质上就是积的展开写法；本节只写二元积，任意有限积由重复二元积得到。

## 边界：非依赖片段、CIC 与排中律

> [!WARNING] 这不是全部 CIC
> 二年级的 CIC（Calculus of Inductive Constructions，归纳构造演算）有：
>
> - **依赖类型**：类型可以依赖项，例如 $\Pi_{n:\mathbb N}\mathrm{Vec}(A,n)$ 或 $\Pi_{x:A}B(x)$；判断中的类型 $B$ 可以有自由变量 $x:A$。
> - **归纳类型**：自然数、列表、相等类型 $\mathrm{Id}_A(x,y)$ 等由构造子与归纳原理生成。
> - **宇宙与命题/类型区分**：$\mathrm{Type}_i$ 的宇宙层级，以及 $\mathrm{Prop}$、$\mathrm{Set}$ 等低层宇宙（sort）的区分等。
> - **依赖乘积、依赖和、相等消去**等规则。
>
> 本节的简单类型 $\lambda$ 演算只有 $1,\times,\to$，没有依赖类型、没有归纳类型、没有相等类型、没有宇宙。因此它只是 CIC 的**非依赖片段**。要把依赖类型也装进范畴论，需要局部笛卡尔闭范畴（locally cartesian closed category，地图名词：每个切片范畴 $\mathcal C/C$ 都是笛卡尔闭范畴；本册不展开其定义与证明）、依赖乘积/依赖和、类型族等更多结构；那已经超出本章范围。我们也**没有**形式化证明“每个 CCC 的态射都由项给出”（那需要自由 CCC 的语法构造）；在一般 CCC 中，有些态射可能不是任何语法项所能定义。上面核对到的只是：每个项都可以按表翻译，且几类关键 $\beta\eta$ 等式两边翻译相同；完整结构归纳未展开。

**排中律在一般 CCC / 拓扑斯中不自动成立。**  
在逻辑一侧，排中律的形式是 $A\lor\neg A$；在类型论一侧要写出它，至少还需要和类型 $A+B$ 与空类型 $0$，让 $\neg A$ 表示 $A\to0$，而简单类型 $\lambda$ 演算的核心语言里没有 $A+B$ 与 $0$。即使到了 7.4 节的**拓扑斯**，子对象格 $\mathrm{Sub}(X)$ 确实有并、蕴含与否定 $\neg A=A\Rightarrow\bot$，排中律 $A\lor\neg A=\top$ 也不是拓扑斯公理的推论；它等价于该拓扑斯是**布尔拓扑斯**。$\mathbf{Set}$ 满足排中律，是因为外部 ZFC 是经典逻辑，且 $\mathbf{Set}$ 的子对象就是幂集、每个子集都有补集；一般拓扑斯（如 7.6 的预层拓扑斯）可以不是布尔的。所以：$\textcolor{red}{\text{没有“每个 CCC 或每个拓扑斯内部自动有排中律”这回事}}$。

几个可以立刻核对的翻译小例子：

- 闭项 $\lambda x:A.x$ 的类型是 $A\to A$，按上面声明的单位同构识别，它翻译成 $\Lambda(1_A):1\to A^A$（严格地，把 $1_A$ 换成投影 $\mathrm{pr}_A:1\times A\to A$ 的转置 $\Lambda(\mathrm{pr}_A)$，两者在典范同构下对应）：单位类型的唯一元素 $\star$ 被送到“恒等函数的名字”。在 $\mathbf{Set}$ 中它就是把唯一元素送到恒等函数 $a\mapsto a$。
- 闭项 $\lambda x:A.\lambda y:B.x$ 的类型是 $A\to(B\to A)$，翻译成 $\Lambda(\Lambda(\pi_1)):1\to(A^B)^A$。在 $\mathbf{Set}$ 中它对应 $a\mapsto(b\mapsto a)$，即常值函数的常值函数。
- 表达式 $\langle\pi_1 u,\pi_2 u\rangle$ 与 $u$ 相等，正是乘积 $\eta$ 等式，也是积泛性质中“箭头的两个分量决定箭头”的范畴版。

## 动手试试

1. 写出闭项 $\lambda x:A.\lambda y:B.\langle x,y\rangle$ 的类型；按 7.1 节的 $\Lambda$ 与积的配对，写出它在任意笛卡尔闭范畴中的翻译（从终止对象 $1$ 出发）。在 $\mathbf{Set}$ 中它对应什么函数？
2. 在任意 CCC 中，设 $\Gamma\vdash s:A$、$\Gamma,x:A\vdash t:B$。写出函数 $\beta$ 等式两边所对应的态射，并用积的泛性质与 7.1 节的交换等式证明它们相等。
3. 设 $\Gamma\vdash u:A\times B$。证明乘积 $\eta$ 等式的两边在任意 CCC 中翻译成同一支态射 $\llbracket\Gamma\rrbracket\to\llbracket A\rrbracket\times\llbracket B\rrbracket$，并指出用了哪条泛性质。
4. 判断对错并说明理由：  
   (a) Curry–Howard–Lambek 对应说明所有依赖类型/CIC 都已经等同于笛卡尔闭范畴；  
   (b) 乘积类型对应合取，函数类型对应蕴含，单位类型对应真；  
   (c) 任意笛卡尔闭范畴的内部逻辑都自动满足排中律 $A\lor\neg A$；  
   (d) $\lambda$ 抽象对应指数对象的柯里化 $\Lambda$，应用对应求值；  
   (e) 若两个简单类型项 $\beta\eta$ 相等，那么它们在任意 CCC 的任意解释下给出同一支态射。
5. 在 $\mathbf{Set}$ 中，取 $A=\{0,1\}$、$B=\{0,1\}$。闭项 $\lambda x:A.x$ 所对应的 $1\to A^A$ 把 $*$ 送到哪个函数？闭项 $\lambda x:A.\lambda y:B.x$ 所对应的 $1\to(A^B)^A$ 把 $*$ 送到哪个函数 $A\to(B\to A)$？

> [!SUCCESS]- 答案与提示
> 1. 类型是 $A\to(B\to A\times B)$。以下按 $1\times A\cong A$ 的典范同构识别上下文。在上下文 $x:A,y:B$（乘积对象 $A\times B$）中，$x$ 的语义是 $\pi_1:A\times B\to A$，$y$ 的语义是 $\pi_2:A\times B\to B$，故 $\langle x,y\rangle$ 的语义是 $\langle\pi_1,\pi_2\rangle=1_{A\times B}:A\times B\to A\times B$。先对内层 $\lambda y.\langle x,y\rangle$ 得 $\Lambda(1_{A\times B}):A\to(A\times B)^B$；再对外层 $\lambda x$ 得 $\Lambda(\Lambda(1_{A\times B})):1\to((A\times B)^B)^A$。在 $\mathbf{Set}$ 中 $*$ 被送到函数 $a\mapsto(b\mapsto(a,b))$。
> 2. 左边：令 $f=\llbracket t\rrbracket_{\Gamma,x:A}:\llbracket\Gamma\rrbracket\times\llbracket A\rrbracket\to\llbracket B\rrbracket$，则 $\llbracket(\lambda x.t)s\rrbracket=\mathrm{ev}\circ\langle\Lambda(f),\llbracket s\rrbracket\rangle$。用积泛性质，$\langle\Lambda(f),\llbracket s\rrbracket\rangle=(\Lambda(f)\times1_A)\circ\langle1_\Gamma,\llbracket s\rrbracket\rangle$；于是
>    $$\mathrm{ev}\circ\langle\Lambda(f),\llbracket s\rrbracket\rangle
>    =\mathrm{ev}\circ(\Lambda(f)\times1_A)\circ\langle1_\Gamma,\llbracket s\rrbracket\rangle
>    =f\circ\langle1_\Gamma,\llbracket s\rrbracket\rangle.$$
>    右边是 $\llbracket t[s/x]\rrbracket$；最后一步用替换引理（对 $t$ 归纳，变量/单位/配对/投影/应用逐项验证，$\lambda$ 用 $\Lambda$ 唯一性）。两边相等。
> 3. 左边 $\llbracket\langle\pi_1u,\pi_2u\rangle\rrbracket=\langle p_1\circ\llbracket u\rrbracket,p_2\circ\llbracket u\rrbracket\rangle$。右边 $\llbracket u\rrbracket$ 也满足 $p_1\circ\llbracket u\rrbracket$、$p_2\circ\llbracket u\rrbracket$ 这两个分量。由积的配对箭头唯一性，$\langle p_1\circ\llbracket u\rrbracket,p_2\circ\llbracket u\rrbracket\rangle=\llbracket u\rrbracket$。
> 4. (a) 错；本节只对应含 $1,\times,\to$ 的简单类型非依赖片段，没有依赖类型、归纳类型、相等类型与宇宙；完整 CIC 需要更多范畴结构，且本节也没证明全套语法-语义定理。(b) 对；见对照表：$\times\leftrightarrow\land$、$\to\leftrightarrow\Rightarrow$、$1\leftrightarrow\top$。(c) 错；一般 CCC 甚至未必有和类型与空类型；在拓扑斯里排中律等价于布尔性，不是自动的；只有 $\mathbf{Set}$ 等布尔例子在外部经典逻辑下满足它。(d) 对；$\lambda$ 抽象规则正翻译成 $\Lambda$，应用规则正翻译成 $\mathrm{ev}\circ\langle\cdot,\cdot\rangle$。(e) 结论对（这是标准的翻译健全性定理）；但本册定理 7.2.4 只逐项核对列出的关键情形，完整结构归纳与全部生成等式未展开，不能仅凭本节已写证明直接引用。
> 5. $\lambda x:A.x$ 送到恒等函数 $1_A:A\to A$（$0\mapsto0,1\mapsto1$）。$\lambda x:A.\lambda y:B.x$ 送到函数 $a\mapsto(b\mapsto a)$：$0$ 送到常值 $0$ 的函数，$1$ 送到常值 $1$ 的函数。
