# 6.8 练习：验证单子律，写出 Kleisli 复合

小朋友，这一节把第6单元的手艺全都过一遍：验证 List、Maybe、幂集的单子律，算 Kleisli 复合，判断 $T$-代数，识别 Reader/State 单子，再证几个小命题、拆几个反例。做题前把这张表放在手边：

- 单子律：$\mu\circ T\mu=\mu\circ\mu T$，$\mu\circ T\eta=1_T$，$\mu\circ\eta T=1_T$；
- Kleisli 复合：$f:A\to TB$，$g:B\to TC$，则 $g\star f=\mu_C\circ T(g)\circ f$；
- $T$-代数：$(A,a:TA\to A)$，$a\circ\eta_A=1_A$，$a\circ\mu_A=a\circ T(a)$；
- 代数同态：$h:(A,a)\to(B,b)$ 是 $h\circ a=b\circ T(h)$。

每道题的答案都折叠在紧邻的提示块里；做完一题再展开对照。

## 交卷前自查

写完任何一题的答案，回头用下面几条给自己验货：

1. 单子的数据写全了吗？$T$ 是自函子，$\eta:1\Rightarrow T$ 与 $\mu:T^2\Rightarrow T$ 都是自然变换。
2. $T\eta$ 与 $\eta T$ 的分量分清了吗？前者在 $X$ 处是 $T(\eta_X)$，后者是 $\eta_{TX}$。
3. 三条单子律都检查了吗？只验一条（例如只验结合律）不算验证单子。
4. Maybe 的两层失败 $f_1,f_2$ 分清了吗？$\bot$、空集 $\varnothing$、空列表 $[]$ 是三个不同的东西。
5. Kleisli 复合的方向对吗？$g\star f=\mu_C\circ T(g)\circ f$ 先 $f$ 后 $g$；$f:A\to TB$，$g:B\to TC$。
6. Kleisli 与 EM 的对象、态射、恒等、复合分别写对了吗？前者对象不变、态射 $A\to TB$；后者对象是 $T$-代数。
7. 关系复合方向对吗？$R_{g\star f}=R_g\circ R_f$，先 $R_f$ 后 $R_g$。
8. 代数同态方向对吗？$h\circ a=b\circ T(h):TA\to B$；代数律 $a\circ\eta_A=1_A$ 与 $a\circ\mu_A=a\circ T(a)$。
9. 说“同构”时给出了正反两个函子吗？有没有把“List 的 EM 是幺半群”错推广成“所有单子的 EM 都是幺半群”？

## 动手试试

1. **List 单子律。** 取 $X=\{a,b\}$，$\mathcal W=[[[a,b],[]],[[b]]]\in T^3X$。分别计算 $\mu_X(T\mu_X(\mathcal W))$ 与 $\mu_X(\mu_{T(X)}(\mathcal W))$；再取 $w=[b,a]$，计算 $\mu_X(T\eta_X(w))$ 与 $\mu_X(\eta_{T(X)}(w))$。

2. **Maybe 单子律。** 对一般集合 $X$，把 $T^3X$ 的元素分成 $x$、$f_1$、$f_2$、$f_3$ 四类（三层失败标记）。写出 $\mu_X\circ T(\mu_X)$ 与 $\mu_X\circ\mu_{TX}$ 在这四类元素上的值，并写出 $\mu_X\circ T(\eta_X)$ 与 $\mu_X\circ\eta_{TX}$ 在 $x,f_1$ 上的值。由此验证三条单子律。

3. **幂集单子律。** 对幂集单子 $T=\mathcal P_+$，取 $X=\{0,1\}$、$\mathcal T_1=\{\varnothing,\{0\}\}$、$\mathcal T_2=\{\{0\},\{1\}\}$，并令 $\mathfrak T=\{\mathcal T_1,\mathcal T_2\}\in T^3X$（注意 $\mathcal T_1,\mathcal T_2\in T^2X$）。先计算 $\mu_X(\mathcal T_1)$、$\mu_X(\mathcal T_2)$，然后计算 $(\mu\circ T\mu)_X(\mathfrak T)$ 与 $(\mu\circ\mu T)_X(\mathfrak T)$；最后对 $S=\{1\}\subseteq X$ 验证两条单位律。

4. **Kleisli 复合计算（List 与 Maybe）。**
   - List：$f:\{0,1,2\}\to\{0,1,2\}^*$ 为 $f(0)=[1,2]$，$f(1)=[2]$，$f(2)=[]$；$g:\{0,1,2\}\to\mathbb Z^*$ 为 $g(0)=[0]$，$g(1)=[1,-1]$，$g(2)=[2]$。求 $(g\star f)(0),(g\star f)(1),(g\star f)(2)$。
   - Maybe：$f:\{0,1,2\}\to\{a,b\}\sqcup\{\bot\}$ 为 $f(0)=b,f(1)=\bot,f(2)=a$；$g:\{a,b\}\to\{0,1\}\sqcup\{\bot\}$ 为 $g(a)=\bot,g(b)=1$。求 $(g\star f)(0),(g\star f)(1),(g\star f)(2)$。

5. **Kleisli 复合计算（幂集与关系）。** 取 $f:\{1,2\}\to\mathcal P(\{a,b,c\})$，$f(1)=\{a,c\}$，$f(2)=\{b\}$；$g:\{a,b,c\}\to\mathcal P(\{0,1\})$，$g(a)=\varnothing$，$g(b)=\{1\}$，$g(c)=\{0,1\}$。求 $(g\star f)(1)$、$(g\star f)(2)$；写出关系 $R_f,R_g$ 与 $R_g\circ R_f$，核对一致。

6. **判断哪些是 $T$-代数。** 说明理由：
   - (a) Maybe 单子，$A=\{0,1\}$，$a(0)=1,a(1)=0,a(\bot)=0$；
   - (b) Maybe 单子，$A=\{0,1\}$，$a(0)=0,a(1)=1,a(\bot)=1$；
   - (c) List 单子，$M=\mathbb N$，$m([])=1$，$m([n_1,\dots,n_k])=n_1+\cdots+n_k$；
   - (d) List 单子，$M=\mathbb N$，$m([])=0$，$m([n_1,\dots,n_k])=n_1+\cdots+n_k$；
   - (e) 幂集单子，$A=\{0,1\}$，$a(\varnothing)=1,a(\{0\})=0,a(\{1\})=1,a(\{0,1\})=1$。

7. **识别 Reader 与 State 单子的公式。**
   - Reader：$E=\{0,1\}$，把 $T(X)=X^E$ 的元素写成有序对 $(\varphi(0),\varphi(1))$。写出 $\eta_X(x)$ 与 $\mu_X(\Phi)$ 的对子公式；若 $\Phi(0)=(0,1)$、$\Phi(1)=(1,1)$（$X=\{0,1\}$），求 $\mu_X(\Phi)$。
   - State：$S=\{0,1\}$，$X=\{a,b\}$。在 $T^2X$ 中取 $\Sigma$ 满足 $\Sigma(0)=(1,\tau_0)$、$\Sigma(1)=(0,\tau_1)$，其中 $\tau_0(0)=(0,b)$、$\tau_0(1)=(1,a)$，$\tau_1(0)=(1,b)$、$\tau_1(1)=(0,a)$。求 $\mu_X(\Sigma)$ 在 $0,1$ 处的值；并说明 $\Sigma$ 作为 $T^2X$ 的元素、$\mu_X(\Sigma)$ 作为 $TX$ 的元素各表示什么计算。

8. **证明或反例。**
   - (a) 证明：对任意函数 $f:X\to Y$，$T(f):(TX,\mu_X)\to(TY,\mu_Y)$ 是 $T$-代数同态。
   - (b) 判断并说明：对任意单子 $(T,\eta,\mu)$，$\eta$ 都是自然同构。
   - (c) 判断并说明：对任意单子，Kleisli 范畴 $\mathcal C_T$ 与 EM 范畴 $\mathcal C^T$ 都等价。
   - (d) 用 6.5.6 的记号，设 $(M,m)$ 是自由群单子代数（空列表为 $[]$），由它按 6.5.6 读出的群为 $(M,\cdot,e,{}^{\dagger})$。定义 $m^{\flat}:F_{\mathrm{grp}}(M)\to M$ 为求值映射：$m^{\flat}([])=e$，$m^{\flat}([x_1^{s_1},\dots,x_k^{s_k}])=x_1^{s_1}\cdot\cdots\cdot x_k^{s_k}$（$x_i\in M$，$s_i=\pm1$，其中 $s_i=-1$ 时按读出群中的逆元计算）。用代数第二律的 $(\ast)$ 式对约化列表长度归纳证明 $m=m^{\flat}$，从而补全定理 6.5.6 中“读出群再取求值复原 $m$”的函子互逆验证。

9. **自由代数之间的同态。** 设 $\mathcal C$ 局部小，$(T,\eta,\mu)$ 是 $\mathcal C$ 上的单子，$A,B\in\mathcal C$。证明：映射
   $$f\longmapsto \mu_B\circ T(f)$$
   给出双射 $\mathcal C(A,TB)\cong\mathcal C^T\bigl((TA,\mu_A),(TB,\mu_B)\bigr)$，其逆把 $h$ 送到 $h\circ\eta_A:A\to TB$。

> [!SUCCESS]- 答案与提示
> 1. 记 $\mathcal W=[W_1,W_2]$，$W_1=[[a,b],[]]$，$W_2=[[b]]$，则 $\mu_X(W_1)=[a,b]$，$\mu_X(W_2)=[b]$。
>    - $T\mu_X(\mathcal W)=[\mu_X(W_1),\mu_X(W_2)]=[[a,b],[b]]$，再摊平得 $[a,b,b]$；
>    - $\mu_{T(X)}(\mathcal W)=W_1W_2=[[a,b],[],[b]]$，摊平得 $[a,b,b]$；两边相等。
>    - 对 $w=[b,a]$：$T\eta_X(w)=[\eta_X(b),\eta_X(a)]=[[b],[a]]$，摊平得 $[b,a]$；
>    - $\eta_{T(X)}(w)=[[b,a]]$，摊平得 $[b,a]$。两条单位律在这个元素上成立。
> 2. 按 6.3 节的记号，$TX=X\sqcup\{f_1\}$，$T^2X=X\sqcup\{f_1,f_2\}$，$T^3X=X\sqcup\{f_1,f_2,f_3\}$。
>    - $T(\mu_X)$：$x\mapsto x$，$f_1\mapsto f_1$，$f_2\mapsto f_1$，$f_3\mapsto f_2$；再经 $\mu_X$ 得 $x\mapsto x$，$f_1,f_2,f_3\mapsto f_1$。
>    - $\mu_{TX}$：$x\mapsto x$，$f_1\mapsto f_1$，$f_2\mapsto f_2$，$f_3\mapsto f_2$；再经 $\mu_X$ 也把 $x\mapsto x$、$f_1,f_2,f_3\mapsto f_1$。所以 $(\mathrm{M1})$ 成立。
>    - $T(\eta_X)$：$x\mapsto x$，$f_1\mapsto f_2$；经 $\mu_X$ 得 $x\mapsto x$、$f_1\mapsto f_1$，是 $1_{TX}$，$(\mathrm{M2})$ 成立。
>    - $\eta_{TX}$：$x\mapsto x$，$f_1\mapsto f_1$；经 $\mu_X$ 得 $x,f_1$ 各回自身，$(\mathrm{M3})$ 成立。
> 3. $\mathcal T_1,\mathcal T_2\in T^2X$，$\mathfrak T=\{\mathcal T_1,\mathcal T_2\}\in T^3X$。$\mu_X(\mathcal T_1)=\varnothing\cup\{0\}=\{0\}$，$\mu_X(\mathcal T_2)=\{0\}\cup\{1\}=\{0,1\}$。
>    - $(\mu\circ T\mu)_X(\mathfrak T)=\mu_X\bigl(T(\mu_X)(\mathfrak T)\bigr)=\mu_X\bigl(\{\mu_X(\mathcal T_1),\mu_X(\mathcal T_2)\}\bigr)=\mu_X(\{\{0\},\{0,1\}\})=\{0\}\cup\{0,1\}=\{0,1\}$。
>    - $(\mu\circ\mu T)_X(\mathfrak T)=\mu_X\bigl(\mu_{T(X)}(\mathfrak T)\bigr)=\mu_X(\mathcal T_1\cup\mathcal T_2)=\mu_X(\{\varnothing,\{0\},\{1\}\})=\{0\}\cup\{1\}=\{0,1\}$（先把 $\mathcal T_1,\mathcal T_2$ 并起来得 $\{\varnothing,\{0\},\{1\}\}$，再取并得 $\{0,1\}$）。两边相等。
>    - 对 $S=\{1\}$：$(\mu\circ T\eta)_X(S)=\mu_X(\{\{1\}\})=\{1\}=S$；$(\mu\circ\eta T)_X(S)=\mu_X(\{\{1\}\})=\{1\}=S$。
>    - 类型核对：$\mu_X(\mathcal T_i)\in TX$，$T(\mu_X)(\mathfrak T)\in T^2X$，$\mu_{T(X)}(\mathfrak T)\in T^2X$，最后 $\mu_X(\cdots)\in TX=\mathcal P(X)$。
> 4. List：
>    - $f(0)=[1,2]$，$T(g)(f(0))=[g(1),g(2)]=[[1,-1],[2]]$，摊平得 $(g\star f)(0)=[1,-1,2]$；
>    - $f(1)=[2]$，$T(g)(f(1))=[g(2)]=[[2]]$，摊平得 $(g\star f)(1)=[2]$；
>    - $f(2)=[]$，$T(g)([])=[]$，摊平得 $(g\star f)(2)=[]$。
>    Maybe：
>    - $f(0)=b$，$g(b)=1$，故 $(g\star f)(0)=1$；
>    - $f(1)=\bot$，故 $(g\star f)(1)=\bot$；
>    - $f(2)=a$，$g(a)=\bot$，故 $(g\star f)(2)=\bot$。
> 5. $(g\star f)(1)=\bigcup_{b_0\in\{a,c\}}g(b_0)=g(a)\cup g(c)=\varnothing\cup\{0,1\}=\{0,1\}$；$(g\star f)(2)=g(b)=\{1\}$。
>    - 关系 $R_f=\{(1,a),(1,c),(2,b)\}$；
>    - 关系 $R_g=\{(b,1),(c,0),(c,1)\}$；
>    - 复合 $R_g\circ R_f=\{(1,0),(1,1),(2,1)\}$，对应 $(g\star f)(1)=\{0,1\}$、$(g\star f)(2)=\{1\}$，一致。
> 6. (a) 不是；$(\mathrm{A1})$ 在 $0$ 处失败：$a(\eta_A(0))=a(0)=1\ne0$。
>    (b) 是；它对应带点集 $(A,1)$：$a(x)=x$，$a(\bot)=1$，6.4 节例 6.4.4 保证 $(\mathrm{A2})$ 自动成立。
>    (c) 不是；它对应 $e=m([])=1$、$x\cdot y=x+y$，$(\mathbb N,+,1)$ 不满足单位律：$1+x\ne x$。
>        直接检查：$W=[[],x]$ 时 $\mu(W)=[x]$，左边 $m([x])=x$，右边 $m([m([]),m([x])])=m([1,x])=1+x$，不相等。
>    (d) 是；对应幺半群 $(\mathbb N,+,0)$，由定理 6.5.1。
>    (e) 不是；$(\mathrm{P1})$ 成立（$a(\{0\})=0$，$a(\{1\})=1$），但取族 $S_1=\varnothing$、$S_2=\{0\}$：并集 $\{0\}$，左边 $a(\{0\})=0$，右边 $a(\{a(\varnothing),a(\{0\})\})=a(\{1,0\})=a(\{0,1\})=1$，不相等，故 $(\mathrm{A2})$ 失败。
> 7. Reader：
>    - $\eta_X(x)=(x,x)$；
>    - 若 $\Phi(0)=(x_{00},x_{01})$、$\Phi(1)=(x_{10},x_{11})$，则 $\mu_X(\Phi)=(\Phi(0)(0),\Phi(1)(1))=(x_{00},x_{11})$；
>    - 对给定 $\Phi$：$\mu_X(\Phi)=(0,1)$。
>    State：
>    - $\mu_X(\Sigma)(0)=\tau_0(1)=(1,a)$；$\mu_X(\Sigma)(1)=\tau_1(0)=(1,b)$。
>    - $\Sigma\in T^2X$ 表示“输出一个状态计算”的计算：从状态 $0$ 出发，先得新状态 $1$ 与内层计算 $\tau_0$；从状态 $1$ 出发，得新状态 $0$ 与内层计算 $\tau_1$。
>    - $\mu_X(\Sigma)\in TX$ 是把两层摊成的一步计算：从状态 $0$ 出发跑 $\Sigma$ 得状态 $1$ 与 $\tau_0$，再跑 $\tau_0$ 得 $(1,a)$；从状态 $1$ 出发同理得 $(1,b)$。
> 8. (a) 需要证 $T(f)\circ\mu_X=\mu_Y\circ T(T(f))=\mu_Y\circ T^2(f)$；这正是 $\mu:T^2\Rightarrow T$ 在 $f:X\to Y$ 处的自然性。
>    (b) 错；List 单子取 $X=\varnothing$：$\eta_\varnothing:\varnothing\to\{\,[]\,\}$ 不是满射；Maybe 取 $X=\varnothing$：$\eta_\varnothing:\varnothing\to\{\bot\}$ 不是满射；幂集取 $X=\{0,1\}$：$\eta_X$ 的像只有 $\{0\},\{1\}$，取不到 $\{0,1\}$。所以 $\eta$ 一般不是自然同构。
>    (c) 错；List 单子：$\mathbf{Set}^T\cong\mathbf{Mon}$，而 Kleisli 比较函子 $K_T$ 的像只含与自由幺半群 $X^*$ 同构的对象；二元素群 $\mathbb Z/2$ 是幺半群但不与任何自由幺半群同构（自由幺半群要么只有一个元素（$X=\varnothing$），要么无限），所以 $K_T$ 不是本质满的、不是等价。且两范畴确实不等价：Kleisli 范畴中每个对象 $A$ 的自同态集 $\mathbf{Set}(A,A^*)$ 在 $A=\varnothing$ 时只有一个元素，在 $A\ne\varnothing$ 时有无限多个（固定 $a_0\in A$，常值映射 $a\mapsto[a_0,\dots,a_0]$ 对任意长度不同）；而 $\mathbf{Mon}$ 中 $\mathbb Z/2$ 只有恒等与常值 $0$ 两个自同态。等价保持自同态集基数，故不等价。
>    (d) 对约化列表 $w=[x_1^{s_1},\dots,x_k^{s_k}]\in F_{\mathrm{grp}}(M)$ 按长度 $k$ 归纳证明 $m(w)=m^{\flat}(w)$。$k=0$ 时 $w=[]$，$m([])=e=m^{\flat}([])$。$k=1$ 时：若 $s_1=1$，则 $m([x_1])=x_1$（$(\mathrm{A1})$）$=m^{\flat}([x_1])$；若 $s_1=-1$，则 $m([x_1^{-1}])=x_1^{\dagger}$（定义）$=m^{\flat}([x_1^{-1}])$。设 $k\ge2$，写 $w'=[x_1^{s_1},\dots,x_{k-1}^{s_{k-1}}]$ 与 $a=[x_k^{s_k}]$，则 $w$ 是 $w',a$ 在 $F_{\mathrm{grp}}(M)$ 中相乘得到的约化列表。由 $(\ast)$ 取 $w_1=w'$、$w_2=a$：
>    $$m(w)=m(w'a)=m\bigl(\langle m(w'),m(a)\rangle\bigr).$$
>    由归纳假设与 $k=1$ 的情形，$m(w')=m^{\flat}(w')=x_1^{s_1}\cdot\cdots\cdot x_{k-1}^{s_{k-1}}$，$m(a)=m^{\flat}(a)=x_k^{s_k}$（$s_k=-1$ 时为 $x_k^{\dagger}$）。右边是二字列表 $\langle m(w'),m(a)\rangle$ 的 $m$ 值，按 6.5.6 中 $\cdot$ 的定义等于 $m(w')\cdot m(a)=x_1^{s_1}\cdot\cdots\cdot x_k^{s_k}=m^{\flat}(w)$。故 $m=m^{\flat}$，求值构造与读出群构造互逆。
> 9. 先看“送到哪里”：对 $f:A\to TB$，记 $K(f):=\mu_B\circ T(f):TA\to TB$。要证 $K(f)$ 是代数同态，需证 $K(f)\circ\mu_A=\mu_B\circ T(K(f))$：
>    $$K(f)\circ\mu_A=\mu_B\circ T(f)\circ\mu_A=\mu_B\circ\mu_{TB}\circ T^2(f)=\mu_B\circ T(\mu_B)\circ T^2(f)=\mu_B\circ T(K(f)),$$
>    其中依次用了 $\mu$ 在 $f$ 处的自然性、$(\mathrm{M1})$ 在 $B$ 处（$\mu_B\circ\mu_{TB}=\mu_B\circ T(\mu_B)$）与 $T$ 保复合。
>    再验互逆。对 $f:A\to TB$，先取 $K(f)$ 再沿逆映射取 $\eta_A$：
>    $$K(f)\circ\eta_A=\mu_B\circ T(f)\circ\eta_A=\mu_B\circ\eta_{TB}\circ f=1_{TB}\circ f=f,$$
>    用了 $\eta$ 在 $f$ 处的自然性与 $(\mathrm{M3})$ 在 $B$ 处。
>    反过来，对代数同态 $h:(TA,\mu_A)\to(TB,\mu_B)$，令 $f:=h\circ\eta_A:A\to TB$，则
>    $$K(f)=\mu_B\circ T(h\circ\eta_A)=\mu_B\circ T(h)\circ T(\eta_A)=h\circ\mu_A\circ T(\eta_A)=h,$$
>    用了 $h$ 的同态条件 $\mu_B\circ T(h)=h\circ\mu_A$ 与 $(\mathrm{M2})$ 在 $A$ 处。所以 $f\mapsto K(f)$ 是双射，逆为 $h\mapsto h\circ\eta_A$。
