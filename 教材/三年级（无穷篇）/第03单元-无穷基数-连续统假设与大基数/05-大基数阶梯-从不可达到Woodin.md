# 3.5 大基数阶梯：从不可达到 Woodin

小朋友，前面我们用 ZFC 造出了 $\aleph_0,\aleph_1,\ldots$ 和 $\beth$ 层级，还造出了 $\aleph$ 不动点和 $\beth$ 不动点。它们一个比一个大，永远没有尽头。那还有没有“另一种大”？有，叫**大基数**（large cardinals）。它们不是“最大的无穷”——根本没有最大的基数——而是具有极强“反射”或“完备”性质的无穷基数，强到 ZFC 自己证明不了它们存在。

## 先记三条规矩

1. **没有最大的无穷。** 对任意基数 $\kappa$，$2^\kappa>\kappa$ 还在上面。大基数不是终点站。
2. **大基数存在不是 ZFC 定理。** 对下面每一个大基数性质，$\textcolor{green}{\text{若 ZFC 相容，则 ZFC 不能证明“存在这样的基数”}}$；若理论 ZFC$+$“存在一个这样的基数”相容，则其一致性强度严格强于 ZFC（它证明 $\mathrm{Con}(\mathrm{ZFC})$）；对 rank-into-rank 等相容性本身尚未知的公理，这句一致性强度比较按条件句理解。以不可达基数为例：若 $\kappa$ 强不可达，则 $V_\kappa\models\mathrm{ZFC}$；于是 ZFC$+$“存在不可达基数”能证明 Con(ZFC)，而由 Gödel 第二不完全性定理，若 ZFC 相容，它自己证不出 Con(ZFC)。（弱不可达也够：它在 $L$ 中成为强不可达，$L_\kappa\models\mathrm{ZFC}$。）
3. **每往上一级都是在“加公理”。** 大基数公理不改变 ZFC 的推理规则，而是在 ZFC 之外再加一条存在性假设；地基更厚，能证的定理更多，但相容性要靠假设来担保。

## 第一级：不可达基数

**定义 3.5.1（弱不可达、强不可达）**  
设 $\kappa$ 是不可数基数。

- $\kappa$ **弱不可达**（weakly inaccessible），若 $\kappa$ 正则且是极限基数；等价地，$\kappa$ 不可数、正则，且 $\textcolor{blue}{\kappa=\aleph_\kappa}$。
- $\kappa$ **强不可达**（strongly inaccessible，通常简称**不可达基数**），若 $\kappa$ 不可数、正则，且是**强极限**：

$$
\textcolor{red}{\forall\lambda<\kappa,\quad 2^\lambda<\kappa}.
$$

强不可达还可以写成：$\kappa$ 不可数、正则，且 $\kappa=\beth_\kappa$（即 $\kappa$ 是正则的 $\beth$ 不动点）。

> [!WARNING]
> 别把两个“等价”记混了：**正则 $+\,\kappa=\aleph_\kappa$** 只保证**弱**不可达（极限基数）；要得到强极限，得要求 **$\kappa=\beth_\kappa$**（或逐条要求 $2^\lambda<\kappa$）。强不可达一定是弱不可达（因为 $\aleph_\alpha\le\beth_\alpha$ 推出 $\aleph_\kappa\le\beth_\kappa=\kappa$，而 $\aleph_\kappa\ge\kappa$）；反过来不能由 ZFC 证明：若存在强不可达基数的理论相容，则力迫可造出弱不可达但非强不可达的基数（见下面习题；这里不能只靠 $\mathrm{Con}(\mathrm{ZFC})$）；在 GCH 下两者重合。

为什么正则 $+\,\kappa=\beth_\kappa$ 等价于“不可数正则强极限”？一边：若 $\kappa$ 正则强极限，对 $\alpha<\kappa$ 归纳，$\beth_0<\kappa$，后继用强极限，极限步用正则（少于 $\kappa$ 个小于 $\kappa$ 的序数之上确界仍小于 $\kappa$），得 $\beth_\alpha<\kappa$ 对一切 $\alpha<\kappa$，故 $\beth_\kappa\le\kappa$，又 $\beth_\kappa\ge\kappa$，所以相等。另一边：若 $\kappa$ 正则且 $\beth_\kappa=\kappa$，任取 $\lambda<\kappa$，取 $\alpha<\kappa$ 使 $\lambda<\beth_\alpha$，则 $2^\lambda\le 2^{\beth_\alpha}=\beth_{\alpha+1}<\beth_\kappa=\kappa$。

**直觉。** 用 ZFC 的五种造法都够不着它：后继太近（它是极限基数）；幂集被强极限挡住（$2^\lambda$ 都还小于它）；少于 $\kappa$ 步的并或上确界也被正则挡住。所以它是“ZFC 从下面怎么爬都到不了的第一道大门”。但注意：它并不是最大的基数，$2^\kappa>\kappa$ 依然成立。而且强极限使它比 $\mathfrak c$ 还大（$\mathfrak c=2^{\aleph_0}<\kappa$），也比 $\beth_\omega$ 和在 3.2 里从低于 $\kappa$ 的起点用可数次迭代造出的那些共尾 $\omega$ 的不动点大。

## 更高的阶梯

下面每一级都只给定义要点和直觉；所有“存在性”都是 ZFC 之外的额外假设。

- **Mahlo 基数**：$\kappa$ 是不可达基数，且比 $\kappa$ 小的不可达基数在 $\kappa$ 中**驻留**（stationary）：$\kappa$ 的每个闭无界子集都含有不可达基数。直觉：不可达基数在 $\kappa$ 下面不但在，而且“躲不开”。
- **弱紧基数**（weakly compact）：不可数基数 $\kappa$ 满足划分性质 $\kappa\to(\kappa)^2_2$——把 $\kappa$ 的二元子集任意染成两色，总有一个大小为 $\kappa$ 的齐次集；等价地，$\kappa$ 不可达且每棵 $\kappa$-树（高为 $\kappa$、每层大小小于 $\kappa$ 的树）都有共尾分支（树性质）。这样的 $\kappa$ 一定是不可达基数，而且比 Mahlo 更强。
- **可测基数**（measurable）：不可数基数 $\kappa$，在 $\kappa$ 上存在一个 **$\kappa$-完备非主超滤** $\mathcal U$。这里超滤是 $\mathcal P(\kappa)$ 的子集，含 $\kappa$、不含 $\varnothing$，对超集和有限交封闭，且对每个 $A\subseteq\kappa$，$A\in\mathcal U$ 与 $\kappa\setminus A\in\mathcal U$ 恰有一个成立；“$\kappa$-完备”指少于 $\kappa$ 个成员的交仍在 $\mathcal U$ 中；“非主”指每个单点集 $\{\alpha\}$ 都不在 $\mathcal U$ 中。等价地（用超幂），存在非平凡初等嵌入 $j:V\to M$，$M$ 是传递类，临界点 $\mathrm{crit}(j)=\kappa$（$j$ 最早移动的序数）。直觉：$\kappa$ 上有一把“对少于 $\kappa$ 次投票都可靠、又不偏向任何单点”的尺子。可测基数一定是不可达基数，并且是 Mahlo、弱紧，比它们都强。
- **强基数**（strong cardinal）：对每个序数 $\lambda$，存在初等嵌入 $j:V\to M$（$M$ 传递类），$\mathrm{crit}(j)=\kappa$，$j(\kappa)>\lambda$，且 $V_\lambda\subseteq M$。直觉：宇宙可以被折进一个包含任意指定高度 $V_\lambda$ 的模型里，而 $\kappa$ 是最早被移动的点。比可测基数强。
- **Woodin 基数**：不可数基数 $\delta$ 称为 Woodin 基数，若对每个函数 $f:\delta\to\delta$，都存在 $\kappa<\delta$ 满足 $f[\kappa]\subseteq\kappa$，并且存在初等嵌入 $j:V\to M$（$M$ 为传递类），$\mathrm{crit}(j)=\kappa$，$V_{j(f)(\kappa)}\subseteq M$。直觉：$\delta$ 是一个“反射高度”，无论怎么用 $f$ 在下面划线，总能在 $\delta$ 之下找到被 $f$ 封住的强嵌入。它来自描述集合论与决定性研究，在一致性强度上位于强基数与超紧基数之间（Woodin 基数本身未必是强基数或可测基数）。
- **强紧基数**（strongly compact）：设 $\kappa$ 是不可数基数。对每个基数 $\lambda\ge\kappa$，在 $\mathcal P_\kappa(\lambda)=\{x\subseteq\lambda:|x|<\kappa\}$ 上存在 $\kappa$-完备的细超滤（对每个 $\alpha<\lambda$，$\{x:\alpha\in x\}$ 都属于它）。直觉：可测基数的尺子只能量 $\kappa$，强紧基数的尺子能同时量任意大的 $\lambda$。
- **超紧基数**（supercompact）：对每个基数 $\lambda\ge\kappa$，存在初等嵌入 $j:V\to M$（$M$ 为传递类），$\mathrm{crit}(j)=\kappa$，$j(\kappa)>\lambda$，且 $M^\lambda\subseteq M$（$M$ 对 $\lambda$ 长的序列封闭）。直觉：目标模型把 $V$ 中所有 $\lambda$ 长的序列都装进去了，这是极强的完备性。超紧基数一定是强紧基数（性质上更强）；两者的一致性强度是否严格更高是公开问题，精细关系超出本册范围。
- **rank-into-rank**：本册所列阶梯的最上层。不是把 $V$ 折进某个内模型，而是让某一层 $V_\lambda$（或 $L(V_{\lambda+1})$）非平凡地折回自己。常见公理有 I3、I2、I1、I0：例如 I3 断言存在非平凡初等嵌入 $j:V_\lambda\to V_\lambda$（临界点小于 $\lambda$）；I2 断言存在非平凡初等嵌入 $j:V\to M$（$M$ 为传递类），使 $V_\lambda\subseteq M$ 且 $\lambda=\sup_{n<\omega}j^n(\kappa)$，其中 $\kappa=\mathrm{crit}(j)<\lambda$；I1 把 $V_\lambda$ 换成 $V_{\lambda+1}$；I0 涉及 $L(V_{\lambda+1})$ 到自身的嵌入。它们的一致性强度极高，远超本册其余大基数。

```mermaid
flowchart TD
    A["不可达（弱 / 强）"] --> B["Mahlo"]
    B --> C["弱紧"]
    C --> D["可测（κ-完备非主超滤）"]
    D --> E["强"]
    E --> F["Woodin"]
    F --> G["强紧 / 超紧"]
    G --> H["rank-into-rank（I3, I2, I1, I0）"]
    A -.->|"每一级都只是额外假设"| Z["若 ZFC 相容，ZFC 证明不了其中任何一个存在"]
```

> [!NOTE]
> 这条阶梯是按通常的一致性强度**大致**排列的，越往下越强：一致性强度逐级上升；但“一致性强度更高”不等于在同一个 $V$ 里直接推出较弱基数存在——较弱级别通常以 $V_\delta$ 中的影子、内模型或更低层基数的形式出现（例如 Woodin 基数与强基数的关系就很微妙）。并非所有大基数性质都严格排成一条线，相邻级别的细微关系这里不展开。说“大基数”，永远要问：是哪一个性质？加在哪条公理上？

## 大基数与 CH，以及 $0^\sharp$

**大基数能决定 CH 吗？** 许多大基数假设本身不决定 CH：例如“存在可测基数”与 CH 有相对相容的模型，与 $\neg$CH 也有相对相容的模型（可在含可测基数的 GCH 模型里，用以 $\kappa$ 以下大小的力迫加入 $\aleph_2$ 个 Cohen 实数，既保持可测性又使 $\mathfrak c=\aleph_2$）。也有更强的原理会影响连续统的取值，但具体的独立性/相容性结果超出本册范围。请只记住：**不要写“大基数 $\Rightarrow$ CH”或“大基数 $\Rightarrow\neg$CH”**。

**顺带认识 $0^\sharp$。** $0^\sharp$（读作“零升号”）是一个实数（即 $\omega$ 的子集），编码了可构造宇宙 $L$ 中带不可辨认元的一阶理论；它存在等价于存在非平凡初等嵌入 $j:L\to L$。$0^\sharp$ 不是 ZFC 定理（若 ZFC 相容，ZFC 不能证明它存在），但可测基数的存在保证 $0^\sharp$ 存在。$0^\sharp$ 存在时 $V$ 比 $L$ 丰富得多：例如 $\aleph_1^V$ 在 $L$ 中是不可达基数。

## 动手试试

1. 判断正误并说明理由：(1) ZFC 能证明存在不可达基数；(2) 若 ZFC 相容，则 ZFC 不能证明存在可测基数；(3) 强不可达基数一定是 $\aleph$ 不动点，也是 $\beth$ 不动点，并且是强极限；(4) 弱不可达基数一定是强不可达基数；(5) 大基数就是“最大的基数”。
2. 把下列对象按通常的一致性强度从低到高排序，并指出哪些的存在性 ZFC 可证、哪些不可证（若 ZFC 相容）：$\aleph_1$、$\mathfrak c$、$\aleph_\omega$、$\beth_\omega$、第一个不可达基数、第一个可测基数、Woodin 基数、超紧基数。
3. 用自己的话回答：(1) 为什么“大基数”不是“最大的无穷”？(2) 为什么说每加一条大基数公理都是在“加钱”而不是“证明”？(3) “存在可测基数”能决定 CH 吗？(4) $0^\sharp$ 存在与可测基数存在，哪个一致性强度更高？

> [!SUCCESS]- 答案与提示
> 1. (1) 错。若 $\kappa$ 强不可达，则 $V_\kappa\models\mathrm{ZFC}$，所以 ZFC$+$“存在不可达基数”能证明 Con(ZFC)；由 Gödel 第二不完全性定理，若 ZFC 相容，ZFC 不能证明存在不可达基数。(2) 对。可测基数一定是不可达基数，所以“存在可测基数”推出“存在不可达基数”；若 ZFC 能证明前者，就能证明后者，与 (1) 矛盾。(3) 对。强不可达即不可数、正则、强极限。对 $\alpha<\kappa$ 归纳得 $\beth_\alpha<\kappa$（后继用强极限，极限用正则），且 $\beth_\alpha\ge\aleph_\alpha$；于是对 $\alpha\le\kappa$ 有 $\beth_\alpha\ge\aleph_\alpha\ge\alpha$，取 $\alpha=\kappa$ 得 $\aleph_\kappa,\beth_\kappa\ge\kappa$，结合上界得 $\aleph_\kappa=\beth_\kappa=\kappa$。(4) 错。弱不可达只要求不可数正则极限基数（等价于正则且 $\kappa=\aleph_\kappa$）；强不可达还要求强极限（等价于正则且 $\kappa=\beth_\kappa$）。在额外假设“存在含强不可达 $\kappa$ 的模型”下（这强于单独的 $\mathrm{Con}(\mathrm{ZFC})$），可用力迫说明 ZFC 不能证明弱推出强：从该模型出发，力迫加入 $\kappa$ 个 Cohen 实数可保持 $\kappa$ 正则且是极限基数，但使 $2^{\aleph_0}\ge\kappa$，$\kappa$ 成了弱不可达而非强极限；只有在 GCH 下两者才重合。(5) 错。不存在最大的基数，$2^\kappa>\kappa$；大基数是具有极强反射/完备性质、存在性不能由 ZFC 证明的基数，不是队尾的“最大者”。
> 2. ZFC 可证存在的是 $\aleph_1,\mathfrak c,\aleph_\omega,\beth_\omega$（以及任意 $\aleph_\alpha,\beth_\alpha$）。不可证（若 ZFC 相容）的是第一个不可达基数、第一个可测基数、Woodin 基数、超紧基数。它们的一致性强度由低到高大致是：不可达 $<$ 可测 $<$ Woodin $<$ 超紧（Mahlo、弱紧、强等插在不可达与 Woodin 之间）。注意“一致性强度更高”不等于在同一个 $V$ 中直接推出较低基数存在：例如 Woodin 基数 $\delta$ 之下可以有 $V_\delta$ 认为的真类多个强基数，但这不表示 $V$ 中有强基数；比较时要说清是哪种关系。
> 3. (1) 因为任意基数 $\kappa$ 之上还有 $2^\kappa>\kappa$，没有最大的基数；大基数的“大”指的是性质强（正则、强极限、带完备超滤、能反射宇宙等），不是排在无穷阶梯的终点。(2) 因为大基数存在性是 ZFC 之外的额外存在假设：每条都提高一致性强度；若 ZFC 能证明它，就会在 ZFC 内证明 Con(ZFC)，违反第二不完全性定理（在 ZFC 相容的前提下）。加公理能得到更多定理，但这是“假设了更强的存在”，不是从 ZFC 推出存在。(3) 不能。可测基数的存在与 CH、与 $\neg$CH 都有相对相容的模型：在含可测基数且满足 GCH 的模型里作小力迫（如加入 $\aleph_2$ 个 Cohen 实数）可保持可测性并让 $\mathfrak c=\aleph_2$；所以它本身不决定 CH。(4) 可测基数存在的一致性强度更高：可测基数 $\Rightarrow$ $0^\sharp$ 存在（标准定理）；反过来 $0^\sharp$ 存在推不出可测基数存在（$0^\sharp$ 只说明 $V$ 远离 $L$，远弱于可测基数）。
