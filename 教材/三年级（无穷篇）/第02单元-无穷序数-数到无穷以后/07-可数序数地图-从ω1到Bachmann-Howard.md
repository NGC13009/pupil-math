# 2.7 可数序数地图：从 Γ₀ 到 Bachmann–Howard（并及 ω₁）

小朋友，走到 $\Gamma_0$ 以后，路还没有完。有人会问：既然 $\Gamma_0$ 是“最小正不动点”，那再往上还有没有？有，而且多得很。这一节我们不再每层都停下来造，而是展开一张地图：从熟悉的 $\varepsilon_0,\Gamma_0$ 出发，一直标到几个更大的可数序数，再标出两个完全不同方向的路标——第一个不可数的 $\omega_1$，以及所有递归序数的上确界 $\omega_1^{\mathrm{CK}}$。

先打预防针：下面出现的 $\Omega$、$\vartheta$、$\psi$ 是**证明论记号系统**里的符号和塌缩函数。它们算出来的目标序数都是**可数序数**，不是 ZFC 里新造的大基数，也不需要假设任何大基数存在。

## 从 Γ₀ 继续向上

回顾：$\Gamma_0=\min\{\alpha>0:\varphi_\alpha(0)=\alpha\}$。它只是函数 $D(\alpha)=\varphi_\alpha(0)$ 的**第一个**正不动点。继续用同样的办法，可以枚举 $D$ 的全部不动点：$\Gamma_0,\Gamma_1,\Gamma_2,\ldots$；从 $\Gamma_1$ 还可以继续取不动点、取极限。沿着 Veblen 层级往更高指标、更多元的方向走，就依次遇到下面这些路标。

- **小 Veblen 序数（small Veblen ordinal）** 常用塌缩记号写成
  $$
  \textcolor{blue}{\vartheta(\Omega^\omega)}.
  $$
  在带形式大序数符号 $\Omega$ 的扩展 Veblen 记号中，它对应 $\varphi_{\Omega^\omega}(0)$ 的塌缩；这里的 $\Omega$ 是记号系统里的“大序数”符号，不是直接拿 ZFC 的 $\omega_1$ 代进去算出的不可数序数。粗略地说，把一元 Veblen 函数推广到有限多元，再让层数走到 $\omega$ 的极限，就到达这里。在证明论中，有限树上的 Kruskal 树定理（Kruskal's tree theorem）的证明论序数常用小 Veblen 序数来校准。
- **大 Veblen 序数（large Veblen ordinal）** 再往上，把 Veblen 层级的元数和层级继续放宽，会得到一个更大的可数序数，通常叫大 Veblen 序数；它仍在我们这张可数地图上，具体塌缩记号随文献约定而变，本册只留名字。
- **Bachmann–Howard 序数** 把形式大序数 $\Omega$ 放进塌缩结构，考虑 $\varepsilon_{\Omega+1}$ 的塌缩，常见写法是
  $$
  \textcolor{blue}{\psi(\varepsilon_{\Omega+1})}\quad\text{或}\quad
  \textcolor{blue}{\vartheta(\varepsilon_{\Omega+1})}.
  $$
  （不同文献的塌缩函数约定略有不同，本册只按这个常见名字定位。）它是理论 $ID_1$（一个归纳定义的理论）和 KP（Kripke–Platek 集合论）的证明论序数，是可数序数，也小于 $\omega_1$。

这些名字看起来吓人，其实各有分工：小 Veblen 序数量 Kruskal 树定理的强度，Bachmann–Howard 量一个归纳定义/KP 的强度；它们都是证明论给形式系统标出的“刻度”，不是“最大的序数”。

## 两张地图不要混：递归序数与非递归序数

上面这些证明论序数不仅可数，而且都有递归的记号系统，因而都是**递归序数**（recursive ordinal）。定义如下：

**定义 2.7.1（递归序数）**  
一个序数 $\alpha$ 叫递归序数，如果存在一个图灵可计算的良序 $<_R$，定义在 $\mathbb N$ 的某个可判定子集上，且 $<_R$ 的序型为 $\alpha$。

通俗地说，递归序数就是“有一台程序能判定任意两个位置的先后，而且这个序是良序”的可数序数；不要求程序能按序把元素一个个列出来。有限序数、$\omega$、$\varepsilon_0$、$\Gamma_0$、小 Veblen 序数、Bachmann–Howard 序数都在这张名单里。

> [!IMPORTANT] 不要把“递归”和“可数”混为一谈
> 每个递归序数都可数，但并非每个可数序数都递归。$\Gamma_0$ 是可以用 Veblen 记号递归表示的，不要写成“$\Gamma_0$ 不可递归表示”。

把所有递归序数放在一起取上确界，就得到丘奇–克林（Church–Kleene）序数：

$$
\textcolor{blue}{\omega_1^{\mathrm{CK}}}
:=\sup\{\operatorname{otp}(D,<_R):D\subseteq\mathbb N\text{ 可判定},\ <_R\text{ 是 }D\text{ 上的递归良序}\}.
$$

这里上标 $\mathrm{CK}$ 来自两位逻辑学家 Church 和 Kleene，不能丢掉。它有三个关键性质：

1. **可数。** 图灵机程序只有可数多个，所以递归良序只有可数多个；每个递归良序的序型是可数序数，而可数个可数序数的上确界仍然可数（这一步用 $\mathrm{AC}_\omega$，见 1.2 定理 1.2.5）。因此 $\omega_1^{\mathrm{CK}}<\omega_1$。
2. **非递归。** 若 $\omega_1^{\mathrm{CK}}$ 自身是递归序数，那么在它的递归良序后面添一个新最大元，就得到序型为 $\omega_1^{\mathrm{CK}}+1$ 的递归良序，比“所有递归序数的上确界”还大，矛盾。
3. **它是第一个非递归序数。** 若 $\alpha<\omega_1^{\mathrm{CK}}$，由上确界的定义存在递归序数 $\beta$ 使 $\alpha<\beta$；递归良序 $\beta$ 的相应初段给出 $\alpha$ 的递归良序，所以 $\alpha$ 递归。因此所有小于 $\omega_1^{\mathrm{CK}}$ 的序数都是递归的，而 $\omega_1^{\mathrm{CK}}$ 自己不是。

每一个具体的递归记号系统，其序型都是某个递归序数，因而严格小于 $\omega_1^{\mathrm{CK}}$；把**所有**递归良序放在一起取上确界，才第一次到达这个非递归的序数。

## ω₁：第一个不可数序数

与 $\omega_1^{\mathrm{CK}}$ 只差一个上标，含义却完全相反：

$$
\textcolor{blue}{\omega_1}:=\{\alpha:\alpha\text{ 是可数序数}\}.
$$

全体可数序数组成一个集合（这是第 3 单元哈托格斯（Hartogs）定理的内容），而且这个集合按 $\in$ 良序，本身就是一个序数。它的性质是：

- $\omega_1$ 是第一个**不可数**序数：每个 $\alpha<\omega_1$ 都可数，而 $\omega_1$ 自己不可数；
- 作为初始序数，它的基数是 $\aleph_1$，即 $|\omega_1|=\aleph_1$；
- 它比 $\omega_1^{\mathrm{CK}}$ 大得多：$\omega_1^{\mathrm{CK}}$ 仍可数，所以 $\textcolor{green}{\omega_1^{\mathrm{CK}}<\omega_1}$。

小朋友要记住：$\omega_1^{\mathrm{CK}}$ 和 $\omega_1$ 虽然都带 $\omega_1$，一个在“可数但非递归”这一边，一个在“不可数”这一边。

## 一张地图

```mermaid
flowchart TD
    A["ε₀（可数、递归）"] --> B["Γ₀（可数、递归）"]
    B --> C["更大的 φ_α(0)（可数、递归）"]
    C --> D["小 Veblen：ϑ(Ω^ω)（可数、递归）"]
    D --> E["大 Veblen（可数、递归）"]
    E --> F["Bachmann–Howard（可数、递归）"]
    F -.-> G["ω₁^CK（可数、非递归）"]
    G -.-> H["ω₁（不可数）"]
```

> 图中虚线表示“跨过了一个新门槛”，不是序数运算。每一个箭头两端的先后顺序是严格小于：$\varepsilon_0<\Gamma_0<\vartheta(\Omega^\omega)<\psi(\varepsilon_{\Omega+1})<\omega_1^{\mathrm{CK}}<\omega_1$（大 Veblen 在小 Veblen 与 Bachmann–Howard 之间）。

## 动手试试

1. 对下列每个序数，判断它是否可数、是否递归：$\varepsilon_0$，$\Gamma_0$，$\vartheta(\Omega^\omega)$，$\psi(\varepsilon_{\Omega+1})$，$\omega_1^{\mathrm{CK}}$，$\omega_1$。
2. 解释为什么 $\omega_1^{\mathrm{CK}}<\omega_1$，以及为什么 $\omega_1^{\mathrm{CK}}$ 不是递归序数。
3. 判断对错并说明理由：  
   (a) $\Gamma_0$ 不可递归表示；  
   (b) 所有小于 $\omega_1$ 的序数都是递归序数；  
   (c) 所有小于 $\omega_1^{\mathrm{CK}}$ 的序数都是递归序数；  
   (d) $\omega_1^{\mathrm{CK}}$ 是最大的可数序数。
4. 把下列序数按从小到大排列：$\omega_1$，$\varepsilon_0$，$\Gamma_0$，$\omega_1^{\mathrm{CK}}$，$\vartheta(\Omega^\omega)$，$\psi(\varepsilon_{\Omega+1})$。

> [!SUCCESS]- 答案与提示
> 1. $\varepsilon_0$、$\Gamma_0$、$\vartheta(\Omega^\omega)$、$\psi(\varepsilon_{\Omega+1})$ 都是可数且递归的序数（都有递归记号系统）；$\omega_1^{\mathrm{CK}}$ 可数但非递归；$\omega_1$ 不可数，因而也不属于“递归序数”（递归序数按定义都是可数的）。
> 2. 图灵机程序只有可数多个，每个递归良序的序型是可数序数，可数个可数序数的上确界仍可数（用 $\mathrm{AC}_\omega$，见 1.2 定理 1.2.5），所以 $\omega_1^{\mathrm{CK}}<\omega_1$（$\omega_1$ 是第一个不可数序数）。若 $\omega_1^{\mathrm{CK}}$ 是递归序数，则在对应的递归良序后添一个新最大元，得到序型 $\omega_1^{\mathrm{CK}}+1$ 的递归良序，它严格大于所有递归序数，与 $\omega_1^{\mathrm{CK}}$ 是所有递归序数上确界矛盾；故它非递归。
> 3. (a) 错：Veblen 记号系统给出 $\Gamma_0$ 的递归表示，$\Gamma_0$ 是递归序数。(b) 错：$\omega_1^{\mathrm{CK}}$ 小于 $\omega_1$，但它非递归；$\omega_1^{\mathrm{CK}}+1$ 也是小于 $\omega_1$ 的非递归序数（否则截去最大元就会给出 $\omega_1^{\mathrm{CK}}$ 的递归良序）。(c) 对：若 $\alpha<\omega_1^{\mathrm{CK}}$，由上确界定义存在递归序数 $\beta$ 使 $\alpha<\beta$；取 $\beta$ 的递归良序中序型为 $\alpha$ 的初段（其定义域是可判定的），就得到 $\alpha$ 的递归良序，故 $\alpha$ 递归。(d) 错：可数序数没有最大元，若 $\alpha$ 可数则 $\alpha+1$ 也可数且更大；具体地 $\omega_1^{\mathrm{CK}}+1$ 就是更大的可数序数。
> 4. $\varepsilon_0<\Gamma_0<\vartheta(\Omega^\omega)<\psi(\varepsilon_{\Omega+1})<\omega_1^{\mathrm{CK}}<\omega_1$（大 Veblen 若列入，则在 $\vartheta(\Omega^\omega)$ 与 $\psi(\varepsilon_{\Omega+1})$ 之间）。
