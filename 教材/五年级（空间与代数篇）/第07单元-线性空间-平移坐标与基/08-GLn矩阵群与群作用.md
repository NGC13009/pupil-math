# 7.8 $GL_n(k)$、矩阵群与群作用

小朋友，第 7.6 节里我们看见：同一个线性算子在换基以后，矩阵会变成 $P^{-1}AP$。也就是说，可逆矩阵 $P$ 在“换坐标架”。这一节我们把这些可逆矩阵收集起来，发现它们自己组成一个**群** $GL_n(k)$；然后让这个群去“搬动”向量和基，引出**群作用**、**轨道**与**稳定化子**。

这套语言在数学里到处都在用：圆周上的旋转、正方形继续转还是正方形、方程 $x^2+y^2=1$ 的解集被旋转搬运……都是“群作用”的例子。我们先把定义说清楚，再算几个能算出数的例子（有限域上的 $GL_n$ 可以一个一个数出来）。

## 复习：群、子群与单位群

**定义 7.8.1（群，复习）**  
设 $G$ 是一个集合，$\cdot:G\times G\to G$ 是二元运算。若满足：
- （G1）结合律：$(gh)k=g(hk)$ 对一切 $g,h,k\in G$；
- （G2）单位元：存在 $e\in G$ 使 $eg=ge=g$ 对一切 $g\in G$；
- （G3）逆元：对每个 $g\in G$，存在 $g^{-1}\in G$ 使 $g^{-1}g=gg^{-1}=e$；

则称 $(G,\cdot,e)$ 为**群**，记作 $G$。若还有 $gh=hg$ 对一切 $g,h$ 成立，称 $G$ 为**阿贝尔群**（交换群）。

单位元与逆元都是唯一的：若 $e'$ 也是单位元，则 $e'=e'e=e$；若 $g'$ 与 $g''$ 都是 $g$ 的逆元，则
$$
g'=g'e=g'(gg'')=(g'g)g''=eg''=g''.
$$

**引理 7.8.2（子群判别）**  
设 $H\subseteq G$ 是群 $G$ 的非空子集。$H$ 在 $G$ 的运算下是群（称为**子群**，记 $H\le G$）当且仅当：
- $e\in H$；
- $g,h\in H\Rightarrow gh\in H$；
- $g\in H\Rightarrow g^{-1}\in H$。

**证明**  
若 $H$ 是群，它的单位元也是 $G$ 的单位元（单位元唯一），故 $e\in H$；群对乘法与取逆封闭，后两条成立。  
反之，设三条成立。结合律在 $G$ 中成立，限制在 $H$ 上当然成立；$e\in H$ 是 $H$ 的单位元；每个 $g\in H$ 的逆 $g^{-1}$ 也在 $H$ 中，乘法与取逆都封闭。所以 $H$ 是群。$\square$

**例 7.8.3（单位群，复习第 5.1 节）**  
在有单位元的环 $R$ 中，可逆元（有乘法逆的元素）的全体记作 $R^\times$。若 $u,v\in R^\times$，则 $uv$ 可逆，逆为 $v^{-1}u^{-1}$；$u^{-1}$ 可逆，逆为 $u$；$1$ 可逆。结合律来自环的乘法。所以 $R^\times$ 在环乘法下是一个群，称为 $R$ 的**单位群**。例如 $\mathbb Z^\times=\{\pm1\}$，域 $k$ 的 $k^\times=k\setminus\{0\}$ 在乘法下是群。

## 一般线性群 $GL_n(k)$

设 $k$ 是域。回忆 $M_n(k)$ 是 $n\times n$ 矩阵在加法、数乘、乘法下的环（第 5.3 节、推论 7.6.8）。

**定义 7.8.4（一般线性群）**  
令
$$
\textcolor{blue}{GL_n(k)=\{A\in M_n(k): A\ \text{可逆}\}=\{A\in M_n(k):\exists B\in M_n(k),\ AB=BA=I_n\}}.
$$
也就是说，$GL_n(k)=M_n(k)^\times$ 是矩阵环的单位群，称为域 $k$ 上的**一般线性群**。

因为已知道它是单位群，群公理自动成立；为了把道理看清，直接把验证写出来：

**定理 7.8.5**  
$GL_n(k)$ 在矩阵乘法下是群，单位元为 $I_n$。

**证明**  
- 乘法封闭：设 $A,B\in GL_n(k)$，AB 的逆可取 $B^{-1}A^{-1}$，因为
  $$
  (AB)(B^{-1}A^{-1})=A(BB^{-1})A^{-1}=AA^{-1}=I_n,\qquad
  (B^{-1}A^{-1})(AB)=B^{-1}(A^{-1}A)B=B^{-1}B=I_n.
  $$
  故 $AB\in GL_n(k)$。
- 结合律：矩阵乘法满足结合律（推论 7.6.8）。
- 单位元：$I_n$ 可逆（逆是自身），且 $I_nA=AI_n=A$。
- 逆元：若 $A\in GL_n(k)$，它的逆矩阵 $A^{-1}$ 满足 $A^{-1}A=AA^{-1}=I_n$，故 $A^{-1}$ 可逆（逆是 $A$），即 $A^{-1}\in GL_n(k)$。

由群的定义，$GL_n(k)$ 是群。$\square$

**例 7.8.6（$n=1$ 与交换性）**  
（1）$GL_1(k)=\{(a):a\in k,\ a\ne0\}$，对应 $a\mapsto(a)$ 是群同构 $k^\times\cong GL_1(k)$。  
（2）当 $n\ge2$ 时，$GL_n(k)$ 不是阿贝尔群。例如在任意域 $k$ 中取
$$
A=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad B=\begin{pmatrix}1&0\\1&1\end{pmatrix}.
$$
它们都可逆（$A^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}$，$B^{-1}=\begin{pmatrix}1&0\\-1&1\end{pmatrix}$），而
$$
AB=\begin{pmatrix}2&1\\1&1\end{pmatrix},\qquad BA=\begin{pmatrix}1&1\\1&2\end{pmatrix}.
$$
在 $k$ 中 $2\ne1$（若 $2=1$ 则 $1=0$，与域中 $1\ne0$ 矛盾），所以 $AB\ne BA$。把 $A,B$ 放在左上角、右下角补 $1$，就得到任意 $n\ge2$ 的反例。

**定理 7.8.7（$GL_n(\mathbb F_q)$ 的元素个数）**  
设 $\mathbb F_q$ 是 $q$ 个元素的有限域。则
$$
\textcolor{green}{|GL_n(\mathbb F_q)|=(q^n-1)(q^n-q)\cdots(q^n-q^{n-1})}.
$$

**证明**  
把 $A\in M_n(\mathbb F_q)$ 的 $n$ 个列向量记为 $a_1,\dots,a_n\in\mathbb F_q^n$。  
$A$ 可逆当且仅当 $a_1,\dots,a_n$ 是 $\mathbb F_q^n$ 的一组有序基：若 $A$ 可逆且 $\sum c_ja_j=0$，则 $A(c_1,\dots,c_n)^T=0$，两边乘 $A^{-1}$ 得 $c_1=\cdots=c_n=0$，故列线性无关；$n$ 个线性无关的向量在 $n$ 维空间中构成基（7.4 节）。反过来，若列是基，则它们线性无关，故 $A$ 的核为 $\{0\}$，由推论 7.6.13，$A$ 对应的线性映射是同构，$A$ 可逆。  
于是只需数有序基的个数。选第 $1$ 列：不能是零，有 $q^n-1$ 种选法。选好前 $j-1$ 列（它们线性无关）后，它们张成一个 $j-1$ 维子空间，共有 $q^{j-1}$ 个元素；第 $j$ 列只要不在这个子空间里就与前面线性无关，有 $q^n-q^{j-1}$ 种选法。由乘法原理，
$$
|GL_n(\mathbb F_q)|=\prod_{j=1}^{n}(q^n-q^{j-1})=(q^n-1)(q^n-q)\cdots(q^n-q^{n-1}).\qquad\square
$$

**例**：$|GL_2(\mathbb F_2)|=(4-1)(4-2)=6$；$|GL_2(\mathbb F_3)|=(9-1)(9-3)=48$；$|GL_3(\mathbb F_2)|=(8-1)(8-2)(8-4)=7\cdot6\cdot4=168$。

> [!NOTE] 范畴观点（四年级的眼镜）
> $GL_n(k)$ 正是 $k^n$ 这个向量空间的所有自同构（可逆线性映射）在复合下组成的群，即 $GL_n(k)=\operatorname{Aut}_{\mathbf{Vect}_k}(k^n)$。对任意 $n$ 维 $k$-向量空间 $V$，选一组基就得到同构 $\operatorname{Aut}_k(V)\cong GL_n(k)$；换一组基，这个同构相差一个内自同构 $A\mapsto P^{-1}AP$。

## 矩阵群 $SL_n(k)$ 与 $O_n(\mathbb R)$

$GL_n(k)$ 里有一些由“保持某个量”切出来的子群。先介绍行列式这个工具。

### 行列式的定义与基本性质

**定义（$n$ 阶行列式）**  
对 $n\ge1$ 与 $A=(a_{ij})\in M_n(k)$，令
$$
\det A:=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)\prod_{j=1}^{n}a_{\sigma(j),j},
$$
其中 $S_n$ 是 $n$ 元置换群（即 $\{1,\dots,n\}$ 到自身的全部双射在复合下组成的群），$\operatorname{sgn}(\sigma)=(-1)^{N(\sigma)}$，$N(\sigma)$ 为 $\sigma$ 的逆序数（等价地，$\operatorname{sgn}(\sigma)$ 是 $\sigma$ 写成换位乘积时换位个数的奇偶性）。

**命题（行列式的基本性质）**  
对任意 $A,B\in M_n(k)$：
1. $\det(AB)=\det(A)\det(B)$；
2. $\det(I_n)=1$；
3. $A$ 可逆 $\iff\det(A)\ne0$；
4. $\det(A^T)=\det(A)$。

**证明**  
把 $A$ 的列记为 $A_1,\dots,A_n$。由定义直接得到：
- **逐列线性**：固定其余各列，$\det(\dots,\alpha A_j+\beta A'_j,\dots)=\alpha\det(\dots,A_j,\dots)+\beta\det(\dots,A'_j,\dots)$，因为展开式中每个乘积恰从第 $j$ 列取一个元素。
- **交换两列变号，因而两列相同时行列式为 $0$**：交换第 $j,l$ 列相当于把每个置换 $\sigma$ 换成 $\sigma\circ(j\,l)$，符号反号而乘积不变；若两列相同，则按 $\sigma$ 与 $\sigma\circ(j\,l)$ 配对，两个乘积相同、符号相反，在任意特征的域中成对抵消。

（4）由定义，
$$
\det(A^T)=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)\prod_{j=1}^n a_{j,\sigma(j)}
=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)\prod_{i=1}^n a_{\sigma^{-1}(i),i}=\det A,
$$
最后一步用了 $\operatorname{sgn}(\sigma^{-1})=\operatorname{sgn}(\sigma)$ 及置换的重新编号。

（2）在 $A=I_n$ 时 $a_{\sigma(j),j}=\delta_{\sigma(j),j}$，只有 $\sigma=\mathrm{id}$ 的项不为零，其值为 $1$，故 $\det I_n=1$。

（1）$AB$ 的第 $j$ 列是 $A$ 作用在 $B$ 的第 $j$ 列上：若 $B=(b_{ij})$，则
$$
(AB)_j=\sum_{l=1}^n b_{lj}A_l.
$$
由逐列线性，
$$
\det(AB)=\sum_{l_1,\dots,l_n=1}^n b_{l_1 1}\cdots b_{l_n n}\det(A_{l_1},\dots,A_{l_n}).
$$
若某个 $l_i=l_j$（$i\ne j$），右边行列式有两列相同，故为零；因此只需对 $(l_1,\dots,l_n)$ 为置换 $\tau$（即 $l_j=\tau(j)$）求和。由交换两列变号，
$$
\det(A_{\tau(1)},\dots,A_{\tau(n)})=\operatorname{sgn}(\tau)\det A.
$$
于是
$$
\det(AB)=\det A\sum_{\tau\in S_n}\operatorname{sgn}(\tau)b_{\tau(1),1}\cdots b_{\tau(n),n}=\det A\det B.
$$

（3）若 $A$ 可逆，由（1）（2），$1=\det I_n=\det(AA^{-1})=\det A\det(A^{-1})$，故 $\det A\ne0$。反之设 $\det A\ne0$。若列 $A_1,\dots,A_n$ 线性相关，则某一列是其余列的线性组合，例如 $A_j=\sum_{i\ne j}c_iA_i$；由逐列线性与两列相同行列式为零，
$$
\det A=\sum_{i\ne j}c_i\det(A_1,\dots,A_i,\dots,A_i,\dots,A_n)=0
$$
（第 $j$ 列被 $A_i$ 替代），矛盾。故列线性无关，于是线性映射 $T_A:k^n\to k^n$，$x\mapsto Ax$ 的核为零（因 $Ax=\sum_jx_jA_j$）。由推论 7.6.13，$T_A$ 是同构，因而有逆线性映射；由定理 7.6.5 与 7.6.7，存在矩阵 $B$ 使 $AB=BA=I_n$，即 $A$ 可逆。

由（1）（2）还可得到（当 $A$ 可逆时）$\det(A^{-1})=(\det A)^{-1}$：
$$
1=\det(I_n)=\det(AA^{-1})=\det(A)\det(A^{-1}).
$$

**定义 7.8.8（特殊线性群）**  
对域 $k$，令
$$
\textcolor{blue}{SL_n(k)=\{A\in M_n(k):\det A=1\}}.
$$
由性质 3，$\det A=1\ne0$ 的 $A$ 自动可逆，所以 $SL_n(k)\subseteq GL_n(k)$，称为**特殊线性群**。

**定理 7.8.9**  
$SL_n(k)$ 是 $GL_n(k)$ 的子群；事实上它是群同态
$$
\det:GL_n(k)\longrightarrow k^\times,\qquad A\longmapsto\det A
$$
的核。

**证明**  
$\det(I_n)=1$，故 $I_n\in SL_n(k)$。若 $A,B\in SL_n(k)$，则 $\det(AB)=\det A\det B=1\cdot1=1$，故 $AB\in SL_n(k)$。若 $A\in SL_n(k)$，则 $\det(A^{-1})=(\det A)^{-1}=1$，故 $A^{-1}\in SL_n(k)$。由引理 7.8.2，$SL_n(k)\le GL_n(k)$。  
又 $\det(AB)=\det A\det B$ 说明 $\det$ 保持乘法，$\det I_n=1$，且可逆矩阵的 det 非零，所以 $\det:GL_n(k)\to k^\times$ 是群同态，其核正是 $\{A\in GL_n(k):\det A=1\}=SL_n(k)$。$\square$

**定义 7.8.10（正交群）**  
在实数域上，令
$$
\textcolor{blue}{O_n(\mathbb R)=\{A\in M_n(\mathbb R):A^TA=I_n\}},
$$
其中 $A^T$ 是转置。称 $O_n(\mathbb R)$ 为 $n$ 阶**正交群**；再令 $SO_n(\mathbb R)=O_n(\mathbb R)\cap SL_n(\mathbb R)$，称为**特殊正交群**。

**定理 7.8.11**  
$O_n(\mathbb R)$ 是 $GL_n(\mathbb R)$ 的子群；$SO_n(\mathbb R)$ 是 $O_n(\mathbb R)$ 的子群。并且对 $A\in O_n(\mathbb R)$，$\det A=\pm1$。

**证明**  
$I_n^TI_n=I_n$，故 $I_n\in O_n(\mathbb R)$。若 $A^TA=I_n$，$B^TB=I_n$，则
$$
(AB)^T(AB)=B^TA^TAB=B^TB=I_n,
$$
故 $AB\in O_n(\mathbb R)$。  
若 $A^TA=I_n$，先证 $A$ 可逆：若 $Ax=0$，则 $x=I_nx=(A^TA)x=A^T(Ax)=0$，故 $x\mapsto Ax$ 的核为零，由推论 7.6.13，$A$ 可逆。于是 $A^{-1}=A^T$（在 $A^TA=I_n$ 两边右乘 $A^{-1}$ 得到 $A^T=A^{-1}$）。因此
$$
(A^{-1})^TA^{-1}=AA^T=A\cdot A^{-1}=I_n,
$$
故 $A^{-1}=A^T\in O_n(\mathbb R)$。由引理 7.8.2，$O_n(\mathbb R)\le GL_n(\mathbb R)$。  
两个子群的交集仍是子群：$SO_n(\mathbb R)=O_n(\mathbb R)\cap SL_n(\mathbb R)$ 含 $I_n$，对乘法与取逆都封闭。  
最后，若 $A\in O_n(\mathbb R)$，则
$$
1=\det(I_n)=\det(A^TA)=\det(A^T)\det(A)=(\det A)^2.
$$
在 $\mathbb R$ 中平方为 $1$ 的数只有 $\pm1$，故 $\det A=\pm1$。$\square$

**几何意义**：对 $x,y\in\mathbb R^n$，用标准内积 $x\cdot y=x^Ty$，
$$
(Ax)\cdot(Ay)=x^TA^TAy=x^Ty.
$$
所以正交矩阵对应的线性映射保持向量的长度与夹角：$\|Ax\|^2=(Ax)\cdot(Ax)=x\cdot x=\|x\|^2$。反过来，若对所有 $x,y$ 都有 $(Ax)\cdot(Ay)=x\cdot y$，取 $x=e_i,y=e_j$，得 $(A^TA)_{ij}=\delta_{ij}$，故 $A^TA=I_n$。所以
$$
O_n(\mathbb R)=\{\text{保持标准内积的线性映射的矩阵}\},\qquad
SO_n(\mathbb R)=\{\text{其中保持定向（}\det=1\text{）的那些}\}.
$$

**例 7.8.12（$n=2$ 的旋转与反射）**  
对 $\theta\in\mathbb R$，旋转矩阵
$$
R_\theta=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}
$$
满足 $R_\theta^TR_\theta=I_2$，$\det R_\theta=\cos^2\theta+\sin^2\theta=1$，故 $R_\theta\in SO_2(\mathbb R)$。反射
$$
S=\begin{pmatrix}1&0\\0&-1\end{pmatrix}
$$
满足 $S^TS=I_2$，$\det S=-1$，故 $S\in O_2(\mathbb R)\setminus SO_2(\mathbb R)$。反之，任意 $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}\in SO_2(\mathbb R)$ 的第一列 $(a,c)$ 是单位向量，可写成 $(\cos\theta,\sin\theta)$；由 $A^TA=I_2$ 与 $\det A=1$，第二列只能是 $(-\sin\theta,\cos\theta)$，所以 $A=R_\theta$。因此 $SO_2(\mathbb R)=\{R_\theta:\theta\in\mathbb R\}$。用三角加法公式可验证 $R_\alpha R_\beta=R_{\alpha+\beta}=R_{\beta+\alpha}=R_\beta R_\alpha$，所以 $SO_2(\mathbb R)$ 是阿贝尔群。  
但 $O_2(\mathbb R)$ 不是阿贝尔群：取 $R_{\pi/2}=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$，则
$$
R_{\pi/2}S=\begin{pmatrix}0&1\\1&0\end{pmatrix},\qquad
SR_{\pi/2}=\begin{pmatrix}0&-1\\-1&0\end{pmatrix},
$$
两者不相等。

**复数域上的版本**：对 $\mathbb C$，同样可定义 $SL_n(\mathbb C)$ 与
$$
O_n(\mathbb C)=\{A\in GL_n(\mathbb C):A^TA=I_n\}.
$$
上面的验证逐字照搬（没有用到“实数”的什么特殊性质），所以 $O_n(\mathbb C)$ 也是群；它保持的是复对称双线性型 $x^Ty=x_1y_1+\cdots+x_ny_n$，不是 Hermite 内积。保持 Hermite 内积 $\langle x,y\rangle=x^T\overline y$（第一变量线性、第二变量共轭线性）的是**酉群**
$$
U(n)=\{A\in GL_n(\mathbb C):A^T\overline A=I_n\}
$$
（条件 $A^T\overline A=I_n$ 与 $\overline A^TA=I_n$ 等价）。验证：$I_n^T\overline{I_n}=I_n$；若 $A,B\in U(n)$，则
$$
(AB)^T\overline{AB}=B^TA^T\overline A\,\overline B=B^T\overline B=I_n,
$$
故 $AB\in U(n)$。又由 $A^T\overline A=I_n$ 得 $\overline A=(A^T)^{-1}$，于是
$$
(A^{-1})^T\overline{A^{-1}}=(A^T)^{-1}(\overline A)^{-1}=(A^T)^{-1}A^T=I_n,
$$
故 $A^{-1}\in U(n)$。由引理 7.8.2，$U(n)\le GL_n(\mathbb C)$。这四个矩阵群的关系可以记成
$$
SL_n(k)\le GL_n(k),\qquad SO_n(\mathbb R)\le O_n(\mathbb R)\le GL_n(\mathbb R),\qquad U(n)\le GL_n(\mathbb C).
$$

## 群作用：定义与例子

**定义 7.8.13（群作用）**  
设 $G$ 是群，$X$ 是集合。$G$ 在 $X$ 上的一个**左作用**是一个映射
$$
G\times X\longrightarrow X,\qquad (g,x)\longmapsto g\cdot x,
$$
满足：
- （A1）$e\cdot x=x$ 对一切 $x\in X$；
- （A2）$(gh)\cdot x=g\cdot(h\cdot x)$ 对一切 $g,h\in G$，$x\in X$。

此时称 $X$ 为 $G$-集合。若 $X$ 还是向量空间而每个 $x\mapsto g\cdot x$ 都是线性的，则称它是**线性作用**（或 $G$ 在 $X$ 上的表示，后面会常常见到）。

**命题 7.8.14（作用就是到置换群的同态）**  
设 $S_X$ 是 $X$ 到自身的全部双射在复合下组成的群（对称群；复合满足结合律，恒等映射是单位元，双射的逆仍是双射，故 $S_X$ 是群）。给 $G$ 在 $X$ 上的一个作用，等价于给一个群同态
$$
\rho:G\longrightarrow S_X,\qquad \rho(g)(x)=g\cdot x.
$$

**证明**  
给定作用，对每个 $g$，映射 $\rho(g):x\mapsto g\cdot x$ 有逆映射 $\rho(g^{-1})$：因为 $\rho(g^{-1})(\rho(g)(x))=(g^{-1}g)\cdot x=e\cdot x=x$，同理 $\rho(g)(\rho(g^{-1})(x))=x$，故 $\rho(g)\in S_X$。由（A1）（A2），$\rho(e)=\mathrm{id}_X$，$\rho(gh)(x)=(gh)\cdot x=g\cdot(h\cdot x)=\rho(g)(\rho(h)(x))$，故 $\rho(gh)=\rho(g)\circ\rho(h)$，$\rho$ 是群同态。  
反过来，若 $\rho:G\to S_X$ 是群同态，定义 $g\cdot x=\rho(g)(x)$，则 $e\cdot x=\rho(e)(x)=\mathrm{id}_X(x)=x$，$(gh)\cdot x=\rho(gh)(x)=(\rho(g)\circ\rho(h))(x)=g\cdot(h\cdot x)$，得到作用。$\square$

**例 7.8.15（四个基本例子）**  
（1）**$GL_n(k)$ 在 $k^n$ 上**：$A\cdot x=Ax$。$I_nx=x$，$(AB)x=A(Bx)$，所以是左作用；每个 $A$ 可逆，对应的是 $k^n$ 的双射，且是线性的。  
（2）**$GL_n(k)$ 在有序基的集合上**：设 $\operatorname{Bases}(k^n)$ 是 $k^n$ 的全部有序基。定义
$$
A\cdot(b_1,\dots,b_n)=(Ab_1,\dots,Ab_n).
$$
因为 $A$ 是可逆线性映射，它把线性无关组送到线性无关组、把生成组送到生成组，所以 $(Ab_1,\dots,Ab_n)$ 仍是有序基，作用良好定义；（A1）（A2）来自 $I_nb_j=b_j$ 与 $(AB)b_j=A(Bb_j)$。  
（3）**对称群 $S_n$ 在 $\{1,\dots,n\}$ 上**：$\sigma\cdot i=\sigma(i)$。$S_n$ 是双射 $\{1,\dots,n\}\to\{1,\dots,n\}$ 在复合下的群，这是最朴素的群作用。  
（4）**$O_n(\mathbb R)$ 在单位球面 $S^{n-1}=\{x\in\mathbb R^n:\|x\|=1\}$ 上**：$A\cdot x=Ax$。因为正交矩阵保持长度，$x\in S^{n-1}\Rightarrow\|Ax\|=\|x\|=1$，所以确实作用在球面上。

## 轨道与稳定化子

**定义 7.8.16（轨道与稳定化子）**  
设 $G$ 作用在 $X$ 上，取 $x\in X$。  
- $x$ 的**轨道**是 $X$ 的子集 $\textcolor{blue}{G\cdot x=\{g\cdot x:g\in G\}}$。  
- $x$ 的**稳定化子**（也叫迷向子群）是 $G$ 的子集 $\textcolor{blue}{G_x=\{g\in G:g\cdot x=x\}}$。

注意：轨道住在 $X$ 里，稳定化子住在 $G$ 里，两个不能混。

**定理 7.8.17（稳定化子是子群，轨道是陪集空间）**  
（1）$G_x\le G$。  
（2）映射
$$
G/G_x\longrightarrow G\cdot x,\qquad gG_x\longmapsto g\cdot x
$$
是双射，其中 $G/G_x=\{gG_x:g\in G\}$ 是左陪集的集合。  
（3）若 $G$ 有限，则
$$
\textcolor{green}{|G\cdot x|=\frac{|G|}{|G_x|}},\qquad\text{即}\qquad |G|=|G\cdot x|\,|G_x|.
$$
（4）$X$ 是两个轨道不交的并：$X=\bigsqcup_{\text{轨道}}G\cdot x$。

**证明**  
（1）$e\cdot x=x$，故 $e\in G_x$；若 $g,h\in G_x$，则 $(gh)\cdot x=g\cdot(h\cdot x)=g\cdot x=x$，故 $gh\in G_x$；若 $g\in G_x$，则 $g^{-1}\cdot x=g^{-1}\cdot(g\cdot x)=(g^{-1}g)\cdot x=e\cdot x=x$，故 $g^{-1}\in G_x$。由引理 7.8.2，$G_x\le G$。  
（2）良好定义：若 $g'=gh$（$h\in G_x$），则 $g'\cdot x=g\cdot(h\cdot x)=g\cdot x$。满射：轨道元素 $g\cdot x$ 就是 $gG_x$ 的像。单射：若 $g\cdot x=g'\cdot x$，则
$$
x=e\cdot x=(g^{-1}g)\cdot x=g^{-1}\cdot(g\cdot x)=g^{-1}\cdot(g'\cdot x)=(g^{-1}g')\cdot x,
$$
故 $g^{-1}g'\in G_x$，于是 $g'=g(g^{-1}g')\in gG_x$，两个左陪集相等（同一个元素属于两个陪集 $\Rightarrow$ 两陪集相同：若 $k\in gG_x\cap g'G_x$，则 $gG_x=kG_x=g'G_x$）。  
（3）每个左陪集 $gG_x$ 与 $G_x$ 一样大，因为 $h\mapsto gh$ 是 $G_x\to gG_x$ 的双射；不同左陪集不交（同（2）中的理由）。$G$ 是全部左陪集的不交并，故 $|G|=|G/G_x|\,|G_x|=|G\cdot x|\,|G_x|$。  
（4）在 $X$ 上定义关系 $x\sim y\iff\exists g\in G,\ y=g\cdot x$。自反：$x=e\cdot x$；对称：若 $y=g\cdot x$，则 $x=g^{-1}\cdot y$；传递：若 $y=g\cdot x$，$z=h\cdot y$，则 $z=(hg)\cdot x$。所以这是等价关系，等价类正是轨道，等价类彼此不交。$\square$

**例 7.8.18（用轨道–稳定化子数 $|S_n|$）**  
让 $S_n$ 作用在 $\{1,\dots,n\}$ 上。$1$ 的轨道是全体 $\{1,\dots,n\}$：对任意 $k$，$k\ne1$ 时取换位 $(1\,k)$ 就有 $(1\,k)\cdot1=k$，$k=1$ 时取恒等。  
$1$ 的稳定化子是固定 $1$ 的置换。把 $\sigma\in (S_n)_1$ 限制到 $\{2,\dots,n\}$ 上，得到 $S_{n-1}$ 的元素；反过来 $S_{n-1}$ 的元素补上 $\tau(1)=1$ 就得到固定 $1$ 的置换。这个对应保持复合，故 $(S_n)_1\cong S_{n-1}$。  
由定理 7.8.17（3），$|S_n|=n\cdot|S_{n-1}|$；又 $|S_1|=1$，归纳得 $\textcolor{green}{|S_n|=n!}$。

**例 7.8.19（$GL_n(k)$ 在 $k^n$ 上的轨道与稳定化子）**  
（1）轨道：$\{0\}$ 单独是一个轨道，因为 $A0=0$；全体非零向量 $k^n\setminus\{0\}$ 是另一个轨道。证明后者：任取 $v,w\ne0$。由基扩张引理（7.6 节引理 7.6.11，有限维），可把 $v$ 扩成基 $(v,w_2,\dots,w_n)$；定义线性映射 $A_v$ 使
$$
A_vv=e_1,\qquad A_vw_j=e_j\ (j=2,\dots,n).
$$
它把一组基送到一组基，故是 $k^n$ 的同构，$A_v\in GL_n(k)$。同理有 $A_w\in GL_n(k)$ 使 $A_ww=e_1$。于是 $A_w^{-1}A_v\in GL_n(k)$ 且 $A_w^{-1}A_v(v)=A_w^{-1}e_1=w$。所以 $GL_n(k)$ 在 $k^n\setminus\{0\}$ 上传递（对任意两点都有一个群元素把第一点送到第二点）。  
（2）$e_1$ 的稳定化子：$Ae_1=e_1$ 当且仅当 $A$ 的第一列是 $(1,0,\dots,0)^T$，即（$n\ge2$ 时）
$$
(GL_n(k))_{e_1}=\left\{\begin{pmatrix}1&w\\0&B\end{pmatrix}:B\in GL_{n-1}(k),\ w\in k^{1\times(n-1)}\right\}.
$$
验证：若 $A=\begin{pmatrix}1&w\\0&B\end{pmatrix}$ 且 $B$ 可逆，则
$$
\begin{pmatrix}1&w\\0&B\end{pmatrix}\begin{pmatrix}1&-wB^{-1}\\0&B^{-1}\end{pmatrix}
=\begin{pmatrix}1&-wB^{-1}\\0&B^{-1}\end{pmatrix}\begin{pmatrix}1&w\\0&B\end{pmatrix}=I_n,
$$
故 $A$ 可逆。反之若 $A$ 可逆而 $Bx=0$（$x\in k^{n-1}$），取列向量 $\binom{-wx}{x}$，则
$$
A\binom{-wx}{x}=\binom{-wx+wx}{Bx}=0,
$$
由 $A$ 可逆得 $\binom{-wx}{x}=0$，故 $x=0$；所以 $B$ 的核为零，$B$ 可逆。  
（3）有限域上的计数自检：在 $\mathbb F_q$ 上，稳定化子中 $w$ 有 $q^{n-1}$ 种选择，$B$ 有 $|GL_{n-1}(\mathbb F_q)|$ 种选择，故稳定化子大小为 $q^{n-1}|GL_{n-1}(\mathbb F_q)|$。而由定理 7.8.7，把每个因子 $q^n-q^j=q(q^{n-1}-q^{j-1})$（$j=1,\dots,n-1$）提出一个 $q$，得
$$
|GL_n(\mathbb F_q)|=(q^n-1)\,q^{n-1}\,|GL_{n-1}(\mathbb F_q)|.
$$
两边相除，轨道大小 $=\frac{|GL_n|}{q^{n-1}|GL_{n-1}|}=q^n-1=|\mathbb F_q^n\setminus\{0\}|$，与（1）的轨道描述完全一致。

**例 7.8.20（$GL_n(k)$ 在有序基上单传递）**  
在例 7.8.15（2）的作用中，任意两组有序基 $\mathcal B=(b_1,\dots,b_n)$ 与 $\mathcal B'=(b'_1,\dots,b'_n)$ 之间，存在唯一的线性映射 $T$ 使 $T(b_j)=b'_j$（在基上指定像，再线性延拓）。$T$ 把基送到基，所以是同构，对应一个 $A\in GL_n(k)$ 使 $A\cdot\mathcal B=\mathcal B'$。这说明只有**一个轨道**（传递性）。  
标准基 $\mathcal E=(e_1,\dots,e_n)$ 的稳定化子：$Ae_j=e_j$ 对每个 $j$ 成立，说明 $A$ 的每一列都是 $e_j$，即 $A=I_n$。所以稳定化子是平凡群 $\{I_n\}$（自由性）。传递且自由的作用称为**单传递**作用；由定理 7.8.17（2），此时
$$
\operatorname{Bases}(k^n)\cong GL_n(k)
$$
作为集合（选定标准基后，$A\leftrightarrow (Ae_1,\dots,Ae_n)$ 是双射）。在有限域上，这重新给出定理 7.8.7 的计数：$|GL_n(\mathbb F_q)|$ 就是有序基的个数。

> [!WARNING] 三个容易混的点
> 1. **轨道 $\ne$ 稳定化子**：轨道是 $X$ 的子集，稳定化子是 $G$ 的子群。  
> 2. **“$G$ 作用在 $X$ 上”不要求 $X$ 是群**：$X$ 可以是向量、基、球面、整数集合；只有需要线性作用时 $X$ 才是向量空间。  
> 3. **陪集 $G/G_x$ 不是群**（一般 $G_x$ 不是正规子群），它只是集合：定理 7.8.17（2）只把它与轨道建立**双射**，不要随便在 $G/G_x$ 上做群运算。

> [!NOTE] 逻辑账本
> 本节关于基与稳定化子的论证只在有限维向量空间上进行（群本身可以是无限的，如 $GL_n(\mathbb R)$）：例 7.8.19 用到的基扩张引理（引理 7.6.11）只需有限步，不用选择公理；$|GL_n(\mathbb F_q)|$ 的乘法原理也只做有限次选择。证明中的反证与“不是……就存在……”仍用到排中律（LEM），按全册约定记入附录 B；本节不涉及 Zorn 引理或 AC。

## 小试牛刀

1. （1）证明 $GL_1(k)\cong k^\times$；  
   （2）用矩阵 $A=\begin{pmatrix}1&1\\0&1\end{pmatrix}$，$B=\begin{pmatrix}1&0\\1&1\end{pmatrix}$ 验证 $n\ge2$ 时 $GL_n(k)$ 不是阿贝尔群；  
   （3）计算 $|GL_2(\mathbb F_3)|$ 与 $|GL_3(\mathbb F_2)|$。
2. 设 $G=GL_2(\mathbb R)$ 按 $A\cdot x=Ax$ 作用在 $\mathbb R^2$ 上。  
   （1）求 $0$ 与 $e_1$ 的轨道；  
   （2）求 $e_1$ 的稳定化子 $G_{e_1}$；  
   （3）说明为什么 $e_1$ 的轨道是全体非零向量。
3. （1）证明：对 $n\ge2$，$O_n(\mathbb R)$ 中 $e_1$ 的稳定化子是
   $$
   \{\operatorname{diag}(1,B):B\in O_{n-1}(\mathbb R)\}.
   $$
   特别地，$(O_2(\mathbb R))_{e_1}=\{I_2,\operatorname{diag}(1,-1)\}$。  
   （2）证明 $SO_2(\mathbb R)$ 是阿贝尔群，而 $O_2(\mathbb R)$ 不是阿贝尔群。
4. 判断对错并说明理由：  
   （1）群 $G$ 作用在集合 $X$ 上，每条轨道都是 $G$ 的子群；  
   （2）群 $G$ 作用在集合 $X$ 上，每个稳定化子 $G_x$ 都是 $G$ 的子群；  
   （3）$GL_n(k)$ 作用在有序基上，标准基的稳定化子是 $\{I_n\}$；  
   （4）$O_2(\mathbb R)$ 中每个矩阵的行列式都是 $1$。

> [!SUCCESS]- 答案与提示
> 1. （1）映射 $k^\times\to GL_1(k)$，$a\mapsto(a)$。乘法：$(a)(b)=(ab)$，故是同态；逆映射 $(a)\mapsto a$ 存在，故是双射，所以是同构。
>    （2）$A^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}$，$B^{-1}=\begin{pmatrix}1&0\\-1&1\end{pmatrix}$，故 $A,B\in GL_2(k)$；而 $AB=\begin{pmatrix}2&1\\1&1\end{pmatrix}\ne\begin{pmatrix}1&1\\1&2\end{pmatrix}=BA$，因为 $2\ne1$ 在域中成立。对 $n>2$，把 $A,B$ 放在左上角 $2\times2$ 块、右下角放 $I_{n-2}$（其余为 $0$）即可。
>    （3）$|GL_2(\mathbb F_3)|=(3^2-1)(3^2-3)=8\cdot6=48$；$|GL_3(\mathbb F_2)|=(8-1)(8-2)(8-4)=7\cdot6\cdot4=168$。
> 2. （1）$0$ 的轨道是 $\{0\}$：$A0=0$ 对一切 $A$。$e_1$ 的轨道是 $\mathbb R^2\setminus\{0\}$（见（3））。
>    （2）$A=\begin{pmatrix}a&b\\c&d\end{pmatrix}\in GL_2(\mathbb R)$ 满足 $Ae_1=e_1$ 当且仅当第一列是 $(1,0)^T$，即 $a=1,c=0$。此时 $d\ne0$（否则第二列是 $b$ 乘第一列，矩阵不可逆），且任意 $b\in\mathbb R,d\in\mathbb R^\times$ 都给出可逆矩阵（上三角，对角线 $1,d$ 都非零；或直接写逆 $\begin{pmatrix}1&-b/d\\0&1/d\end{pmatrix}$）。故
>    $$
>    G_{e_1}=\left\{\begin{pmatrix}1&b\\0&d\end{pmatrix}:b\in\mathbb R,\ d\in\mathbb R^\times\right\}.
>    $$
>    （3）任取 $v=(v_1,v_2)^T\ne0$。由基扩张引理（7.6 节引理 7.6.11），可把 $v$ 扩成 $\mathbb R^2$ 的一组基 $(v,w)$。定义线性映射 $A$ 使 $Ae_1=v$，$Ae_2=w$（即 $A$ 的列是 $v,w$）。$A$ 把标准基送到基，所以 $A\in GL_2(\mathbb R)$，于是 $A\cdot e_1=v$。所以每个非零向量都在 $e_1$ 的轨道里。
> 3. （1）设 $A\in O_n(\mathbb R)$ 且 $Ae_1=e_1$。第一列为 $(1,0,\dots,0)^T$。由 $A^TA=I_n$，第一行与第一列内积条件给出第一行也是 $(1,0,\dots,0)$（$i\ne1$ 时 $(A^TA)_{i1}=\sum_k A_{ki}A_{k1}=A_{1i}=0$，且 $A_{11}=1$）。故
>    $$
>    A=\begin{pmatrix}1&0\\0&B\end{pmatrix}.
>    $$
>    由 $A^TA=I_n$ 得 $B^TB=I_{n-1}$，即 $B\in O_{n-1}(\mathbb R)$；反之，若 $B\in O_{n-1}(\mathbb R)$，则
>    $$
>    \operatorname{diag}(1,B)^T\operatorname{diag}(1,B)=\operatorname{diag}(1,B^TB)=I_n,
>    $$
>    故这样的块矩阵属于 $O_n(\mathbb R)$ 且固定 $e_1$。  
>    当 $n=2$ 时，$B\in O_1(\mathbb R)$，即 $B=(1)$ 或 $(-1)$，对应 $I_2$ 与 $\operatorname{diag}(1,-1)$。
>    （2）$R_\alpha R_\beta=R_{\alpha+\beta}=R_{\beta+\alpha}=R_\beta R_\alpha$，故 $SO_2(\mathbb R)$ 阿贝尔。取 $R_{\pi/2}=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ 与 $S=\operatorname{diag}(1,-1)$，二者都在 $O_2(\mathbb R)$，且
>    $$
>    R_{\pi/2}S=\begin{pmatrix}0&1\\1&0\end{pmatrix}\ne\begin{pmatrix}0&-1\\-1&0\end{pmatrix}=SR_{\pi/2},
>    $$
>    故 $O_2(\mathbb R)$ 非阿贝尔。
> 4. （1）错。轨道是 $X$ 的子集，不是 $G$ 的子集（除非 $X=G$ 且作用特别）。例如 $GL_2(\mathbb R)$ 在 $\mathbb R^2$ 上作用，$e_1$ 的轨道是 $\mathbb R^2\setminus\{0\}$，它是向量集合，不是矩阵群 $GL_2(\mathbb R)$ 的子群。
>    （2）对。已证于定理 7.8.17（1）：含 $e$，对乘法与取逆封闭。
>    （3）对。若 $A\in GL_n(k)$ 固定标准基的每个向量，则 $A$ 的每一列就是 $e_j$，故 $A=I_n$；即稳定化子只有 $I_n$。
>    （4）错。$S=\operatorname{diag}(1,-1)\in O_2(\mathbb R)$，但 $\det S=-1$。正交矩阵的行列式只能是 $\pm1$；行列式为 $1$ 的那些组成 $SO_2(\mathbb R)$。
