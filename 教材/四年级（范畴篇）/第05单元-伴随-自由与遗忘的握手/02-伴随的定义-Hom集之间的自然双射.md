# 5.2 伴随的定义：Hom 集之间的自然双射

小朋友，上一节我们看到：从自由幺半群 $L(X)$ 出发到任意幺半群 $M$ 的同态，与从字母表 $X$ 出发到 $M$ 的底层集合的函数，一一对应；自由群也一样。这个对应不是两个集合碰巧一样大，而是**对两边所有箭头都相容**：字母表换了，目标幺半群换了，对应仍然好好地跟着变。

把这两个条件抽出来，就得到整本册子最重要的概念之一：**伴随**（adjunction）。它说的是两个方向相反的函子 $F$ 与 $G$，虽然没有互逆，却在“箭头集合”的层面上互为最佳搭档：

$$\textcolor{green}{\mathcal D(F(A),B)\cong\mathcal C(A,G(B)).}$$

左边是从 $F(A)$ 出发到 $B$ 的箭头，右边是从 $A$ 出发到 $G(B)$ 的箭头。$\textcolor{blue}{F\text{ 在左，}G\text{ 在右}}$；这个“左、右”不是随便叫的，它精确记录了双射中哪一边带 $F$、哪一边带 $G$。

## 两个变量各自的自然性

设 $\mathcal C,\mathcal D$ 是局部小范畴，$F:\mathcal C\to\mathcal D$、$G:\mathcal D\to\mathcal C$ 是函子。对每对对象 $A\in\mathcal C$、$B\in\mathcal D$，先假设有一个双射
$$\varphi_{A,B}:\mathcal D(FA,B)\xrightarrow{\ \sim\ }\mathcal C(A,GB).$$

要让这族双射成为“伴随”，它必须与两边的态射相容。取 $\mathcal C$ 中的 $f:A'\to A$ 和 $\mathcal D$ 中的 $g:B\to B'$。那么 $F(f):FA'\to FA$，于是对 $u:FA\to B$，可以先沿着 $F(f)$ 拉回、再沿着 $g$ 推过去，得到
$$g\circ u\circ F(f):FA'\longrightarrow B'.$$
另一方面，$\varphi_{A,B}(u):A\to GB$，可以沿着 $f$ 拉回、再沿着 $G(g)$ 推过去，得到
$$G(g)\circ\varphi_{A,B}(u)\circ f:A'\longrightarrow GB'.$$
伴随要求这两条路在 $\varphi$ 下保持一致。

**定义 5.2.1（伴随，adjunction）**  
设 $F:\mathcal C\to\mathcal D$ 与 $G:\mathcal D\to\mathcal C$ 是局部小范畴之间的函子。若对每对 $A\in\mathcal C$、$B\in\mathcal D$ 都有双射
$$\varphi_{A,B}:\mathcal D(FA,B)\xrightarrow{\ \sim\ }\mathcal C(A,GB),$$
并且满足以下两条自然性等式：

1. **对 $B$ 协变**：对任意 $g:B\to B'$ 与 $u:FA\to B$，
   $$\varphi_{A,B'}(g\circ u)=G(g)\circ\varphi_{A,B}(u).$$
2. **对 $A$ 逆变**：对任意 $f:A'\to A$ 与 $u:FA\to B$，
   $$\varphi_{A',B}\bigl(u\circ F(f)\bigr)=\varphi_{A,B}(u)\circ f.$$

则称 $\varphi$ 给出了 $F$ 与 $G$ 之间的一个**伴随**（adjunction），记作
$$\textcolor{blue}{F\dashv G},$$
读作“$F$ 左伴随于 $G$”。此时称 $F$ 是 $G$ 的**左伴随**（left adjoint），$G$ 是 $F$ 的**右伴随**（right adjoint）。

把两条自然性等式合起来，就是下面这一条对任意 $f:A'\to A$、$g:B\to B'$、$u:FA\to B$ 都成立的公式：
$$\boxed{\ \varphi_{A',B'}\bigl(g\circ u\circ F(f)\bigr)
=G(g)\circ\varphi_{A,B}(u)\circ f.\ } \tag{5.2.1E}$$

带后缀 $\mathrm E$ 的编号只用于公式，以区别于同号的定义与定理。

> [!WARNING] 方向检查表
> - 左边 $\varphi$ 的源是 $FA'\to B'$，目标是 $A'\to GB'$。
> - $F(f)$ 接在 $u$ 的**右边**（先 $F(f)$ 后 $u$），而 $f$ 接在 $\varphi(u)$ 的**右边**（先 $f$ 后 $\varphi(u)$）。
> - $g$ 接在 $u$ 的**左边**（先 $u$ 后 $g$），而 $G(g)$ 接在 $\varphi(u)$ 的**左边**（先 $\varphi(u)$ 后 $G(g)$）。
> - 源、目标接不上就是写反了方向。一般范畴里不要用“取元素”来补救；先把类型对准。

> [!NOTE] 用两个函子看自然性
> 考虑两个从 $\mathcal C^{\mathrm{op}}\times\mathcal D$ 到 $\mathbf{Set}$ 的函子：
> $$H_1(A,B)=\mathcal D(FA,B),\qquad H_2(A,B)=\mathcal C(A,GB).$$
> 取 $\mathcal C$ 中 $f:A'\to A$（即 $\mathcal C^{\mathrm{op}}$ 中 $f^{\mathrm{op}}:A\to A'$）与 $\mathcal D$ 中 $g:B\to B'$，则在乘积范畴的态射 $(f^{\mathrm{op}},g):(A,B)\to(A',B')$ 上，$H_1$ 把 $u:FA\to B$ 送到 $g\circ u\circ F(f)$，$H_2$ 把 $v:A\to GB$ 送到 $G(g)\circ v\circ f$。于是 $\varphi:H_1\Rightarrow H_2$ 是一个自然同构：每对 $(A,B)$ 上都是双射，并且对所有 $(f,g)$ 都满足（5.2.1E）。所以“自然双射”就是对 $\mathcal C^{\mathrm{op}}\times\mathcal D$ 中所有箭头自然。

## 已经见过的伴随与预告

- **自由幺半群**：定理 5.1.1 的 $\Phi_{X,M}:\mathbf{Mon}(L(X),M)\cong\mathbf{Set}(X,U(M))$ 正是 $L\dashv U$ 的 Hom 双射；两条自然性等式就是定理中写的两条。
- **自由群**：定理 5.1.6 后的 $\Phi_{X,G}:\mathbf{Grp}(F_{\mathrm{grp}}(X),G)\cong\mathbf{Set}(X,U(G))$ 给出 $F_{\mathrm{grp}}\dashv U$。
- **柯里化**：5.4 节会证明，对固定集合 $A$，有 $(-)\times A\dashv(-)^A$；在 $\mathbf{Set}$ 中就是
  $$\mathbf{Set}(X\times A,Y)\cong\mathbf{Set}(X,Y^A).$$
- **量词**：5.4 节还会看到，对函数 $f:A\to B$，子集格之间有 $\exists_f\dashv f^{-1}\dashv\forall_f$。
- **极限**：第 4 单元中“常值函子与极限”的关系，也会在第 5.5 节与伴随的保极限性质接上。

这些例子的共同模式是：$\textcolor{blue}{\text{左边的 }F\text{ 负责“自由造结构”或“送进去”，右边的 }G\text{ 负责“遗忘结构”或“收回来”}}$。

## 伴随不是互逆

看到 $F\dashv G$ 和 $\mathcal D(FA,B)\cong\mathcal C(A,GB)$，最容易犯的错是把它读成“$F$ 与 $G$ 互为逆函子”。$\textcolor{red}{\text{伴随不是互逆。}}$

最直接的反例就是自由群与遗忘函子：$F_{\mathrm{grp}}:\mathbf{Set}\to\mathbf{Grp}$ 左伴随于 $U:\mathbf{Grp}\to\mathbf{Set}$。复合 $U\circ F_{\mathrm{grp}}:\mathbf{Set}\to\mathbf{Set}$ 把集合 $X$ 送到**约化列表组成的集合** $U(F_{\mathrm{grp}}(X))$。取 $X=\{a\}$ 为单元集，则 $U(F_{\mathrm{grp}}(X))$ 至少包含
$$[],\quad [a],\quad [a^{-1}],\quad [a,a],\quad [a^{-1},a^{-1}],\quad\ldots$$
这些约化列表互不相同，所以 $U(F_{\mathrm{grp}}(X))$ 不是单元集。于是不存在双射 $U(F_{\mathrm{grp}}(X))\cong X$，函子 $U\circ F_{\mathrm{grp}}$ 不同构于 $1_{\mathbf{Set}}$；同理 $F_{\mathrm{grp}}$ 与 $U$ 不是一对互逆函子。

> [!IMPORTANT] 伴随到底弱在哪里、强在哪里
> - 弱：它不要求 $GF\cong1_{\mathcal C}$、$FG\cong1_{\mathcal D}$。自由构造会把集合变大（$X$ 一个元素，自由群的底层集合却有无穷多个元素）。
> - 强：它要求 Hom 集之间的双射**自然**于两个变量，因而把所有目标结构中的同态都统一管住了。
> - 左右也不能随便交换：$F\dashv G$ 并不自动推出 $G\dashv F$。5.4 节的偏序例子会给出只有单向伴随的具体情形。
> - 第 5.3 节将说明，伴随的“偏差”由单位 $\eta:1_{\mathcal C}\Rightarrow GF$ 与余单位 $\varepsilon:FG\Rightarrow1_{\mathcal D}$ 精确记录；它们一般不是自然同构。

## 大小与逻辑账

本节的定义只需要 $\mathcal C,\mathcal D$ 局部小：每个 $\mathcal D(FA,B)$、$\mathcal C(A,GB)$ 都是集合，才能谈“双射”。$\mathbf{Set},\mathbf{Grp},\mathbf{Mon}$ 虽然是大范畴（对象类是真类），但都是局部小的；我们只逐对 Hom 验证，不把“所有自然变换”收集成集合。定义与自然性等式是箭头等式，不用选择公理，也不用排中律；反例只用集合元素的简单比较。若不固定宇宙，保持局部小即可，无需假设宇宙存在；若显式固定宇宙 $\mathcal U$，则把“局部小”换成“$\mathcal U$-局部小”。

## 动手试试

1. 设 $X=\{a\}$，$M=(\mathbb N,+,0)$。列出所有幺半群同态 $\psi:L(X)\to M$，并写出它们经 $\Phi_{X,M}$ 对应的函数 $X\to\mathbb N$。两边各有多少个元素？

2. 取自由幺半群 $L\dashv U$。设 $u:X'\to X$ 是函数，$k:M\to N$ 是幺半群同态，$\psi:L(X)\to M$ 是同态。直接按 $\Phi(\psi)=\psi\circ\eta_X$ 验证两条自然性等式：
   $$\Phi_{X',M}(\psi\circ L(u))=\Phi_{X,M}(\psi)\circ u,\qquad
   \Phi_{X,N}(k\circ\psi)=U(k)\circ\Phi_{X,M}(\psi).$$

3. 伴随定义里有两条自然性等式。证明它们合起来等价于公式（5.2.1E）：对任意 $f:A'\to A$、$g:B\to B'$、$u:FA\to B$，
   $$\varphi_{A',B'}(g\circ u\circ F(f))=G(g)\circ\varphi_{A,B}(u)\circ f.$$

4. 设 $X=\varnothing$。计算 $\mathbf{Grp}(F_{\mathrm{grp}}(\varnothing),G)$ 与 $\mathbf{Set}(\varnothing,U(G))$ 对任意群 $G$ 各有多少个元素，并说明这与 $F_{\mathrm{grp}}\dashv U$ 的双射相符。再指出 $U(F_{\mathrm{grp}}(\varnothing))$ 是什么集合。

5. 判断对错并说明理由：(a) 只要对每对 $A,B$ 都有双射 $\mathcal D(FA,B)\cong\mathcal C(A,GB)$，就可以写 $F\dashv G$；(b) 若 $F\dashv G$，则 $G\circ F$ 与 $1_{\mathcal C}$ 总是自然同构；(c) 若 $F\dashv G$，则 $F$ 与 $G$ 一定是范畴等价；(d) 自然性只需检查 $B$ 变量，$A$ 变量会自动成立。

> [!SUCCESS]- 答案与提示
> 1. $L(X)$ 中的列表由长度 $n\in\mathbb N$ 唯一决定：长度 $0$ 是 $[]$，长度 $n\ge1$ 是 $[a,\dots,a]$（$n$ 个 $a$）。同态 $\psi$ 由 $k=\psi([a])\in\mathbb N$ 唯一决定，且长度 $n$ 的列表被送到 $nk$；每个 $k\in\mathbb N$ 都给出一个同态，所以有可数无穷多个同态。经 $\Phi$ 对应到函数 $X\to\mathbb N$，就是 $a\mapsto k$，也由 $k\in\mathbb N$ 唯一决定，同样有可数无穷多个。双射把 $\psi_k$ 送到“$a\mapsto k$”。
> 2. 第一条：对任意 $x\in X'$，$\Phi_{X',M}(\psi\circ L(u))(x)=(\psi\circ L(u))(\eta_{X'}(x))=\psi(\eta_X(u(x)))=\Phi_{X,M}(\psi)(u(x))$，所以 $\Phi_{X',M}(\psi\circ L(u))=\Phi_{X,M}(\psi)\circ u$。第二条：对任意 $x\in X$，$\Phi_{X,N}(k\circ\psi)(x)=(k\circ\psi)(\eta_X(x))=k(\psi(\eta_X(x)))=U(k)(\Phi_{X,M}(\psi)(x))$，所以 $\Phi_{X,N}(k\circ\psi)=U(k)\circ\Phi_{X,M}(\psi)$。
> 3. 先只用 $B$ 变量的自然性：对任意 $g:B\to B'$ 与 $u:FA\to B$，有 $\varphi_{A,B'}(g\circ u)=G(g)\circ\varphi_{A,B}(u)$。再在目标为 $B'$ 的情形使用 $A$ 变量的自然性，把那里的 $u$ 取成 $g\circ u:FA\to B'$：
>    $$\varphi_{A',B'}\bigl((g\circ u)\circ F(f)\bigr)=\varphi_{A,B'}(g\circ u)\circ f=G(g)\circ\varphi_{A,B}(u)\circ f.$$
>    反向：在（5.2.1E）中取 $f=1_A$ 得第一条（因为 $F(1_A)=1_{FA}$）；取 $g=1_B$ 得第二条（因为 $G(1_B)=1_{GB}$）。
> 4. $F_{\mathrm{grp}}(\varnothing)$ 是由 $X=\varnothing$ 生成的自由群，只有空列表 $[]$，即平凡群。从平凡群到任意群 $G$ 恰有一个群同态（把 $[]$ 送到 $e_G$），故左边有 $1$ 个元素；从空集到 $U(G)$ 恰有一个空函数，故右边也有 $1$ 个元素，双射相符。$U(F_{\mathrm{grp}}(\varnothing))=\{[]\}$ 是单元集，不是空集；这也再次说明 $U\circ F_{\mathrm{grp}}$ 不与恒等函子同构（在 $\varnothing$ 处就不同构）。
> 5. (a) 错；还必须有两条自然性等式，随便挑双射不算伴随。(b) 错；自由群例子中 $(U\circ F_{\mathrm{grp}})(\{a\})$ 是无穷集合，而 $\{a\}$ 是单元集，二者不同构，所以 $U\circ F_{\mathrm{grp}}\not\cong1_{\mathbf{Set}}$。(c) 错；范畴等价需要存在拟逆与自然同构，单有伴随不够；自由群与遗忘函子就是反例（$U\circ F_{\mathrm{grp}}$ 在单元素集上变大）。(d) 错；定义明确要求 $A$ 逆变与 $B$ 协变两条自然性；只验 $B$ 不保证与源变量的复合相容，不能直接称为伴随。
