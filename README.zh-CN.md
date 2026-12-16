<p align="right">
  <a href="README.md"><kbd>&nbsp;English&nbsp;</kbd></a>&nbsp;
  <kbd><strong>&nbsp;中文&nbsp;</strong></kbd>
</p>

# Atiyah–Floer 猜想经典版的证明

> *谨以此纪念 Dietmar Salamon*

**欧拉项目 · 桥项目 · 辛几何–拓扑桥 07 号项目**  
经典（普通）版无条件证明完成：**2026-10-30** · 公开时间：**2026-12-16** · 等变版本（`[DF17, Conjecture 5.9]` 第二项断言）：整理中

---

本仓库归档 **Atiyah–Floer 猜想经典版（普通情形）** 的完整证明稿件、中英文 LaTeX 源码、文献引证审读笔记与核验记录。**中文稿（`atiyah-floer-conjecture-zh`）为原稿**，英文稿（`atiyah-floer-conjecture-zh-en`）为由中文原稿翻译而成的英译版。我们相信经典版已于 **2026-10-30** 获得无条件证明；深谷纲领中相应的等变版本（`[DF17, Conjecture 5.9]` 的第二项断言，即内部所称 5.92 版本）仍在进一步整理中。

## 核心文件直达

| 材料 | 说明 | 入口 |
|---|---|---|
| **中文原稿（PDF）** | 完整中文原稿（170 页） | [manuscript/atiyah-floer-conjecture-zh.pdf](manuscript/atiyah-floer-conjecture-zh.pdf) |
| **英文译稿（PDF）** | 由中文原稿译出的完整英文稿（177 页） | [manuscript/atiyah-floer-conjecture-zh-en.pdf](manuscript/atiyah-floer-conjecture-zh-en.pdf) |
| **中文原稿 LaTeX 源码** | 可在线浏览 `.tex` 与完整压缩包 | [atiyah-floer-conjecture-zh-source/](manuscript/atiyah-floer-conjecture-zh-source/) · [atiyah-floer-conjecture-zh-source.zip](manuscript/atiyah-floer-conjecture-zh-source.zip) |
| **英文译稿 LaTeX 源码** | 可在线浏览 `.tex` 与完整压缩包 | [atiyah-floer-conjecture-zh-en-source/](manuscript/atiyah-floer-conjecture-zh-en-source/) · [atiyah-floer-conjecture-zh-en-source.zip](manuscript/atiyah-floer-conjecture-zh-en-source.zip) |
| **文献引证与审读笔记** | 51 处 Daemi–Fukaya 等人引文逐条索引*（本地浏览器打开支持 PDF 跳页）* | [manuscript/atiyah-floer-conjecture-citation-review.html](manuscript/atiyah-floer-conjecture-citation-review.html) |
| **状态与文件指纹** | 精确范围、SHA-256 校验和与后续推进记录 | [STATUS.md](STATUS.md) |
| **审读与勘误指南** | 欢迎独立数学复核、指正缺口或提交勘误 | [CONTRIBUTING.md](CONTRIBUTING.md) |

## 主定理

设 $Z$ 为光滑、闭、连通、定向的整同调三维球面。任取亏格 $g \ge 2$ 的带标记 Heegaard 分解（分解曲面为 $\Sigma$），在 $\Sigma$ 上取定复结构及相容度量，取严格辛切割半径 $0 < \theta < 1/2$ 以及正则哈密顿位移 $H$。令 $J'$ 取为切割补空间上固定的可积复结构 $J$，或定理 4.14 针对该数据给出的充分小相对修改 $`J_\eta`$。

> **定理 1.1**（[atiyah-floer-conjecture-zh.pdf](manuscript/atiyah-floer-conjecture-zh.pdf) / [atiyah-floer-conjecture-zh-en.pdf](manuscript/atiyah-floer-conjecture-zh-en.pdf)，第 3 页）。带符号的条带计数定义了一个链复形，并且存在保持相对 $`\mathbb{Z}/8`$ 分次的有理向量空间同构：
>
> ```math
> I_*(Z; \mathbb{Q}) \;\cong\; H_*\bigl(C_{\mathrm{symp}}(H, J'), \partial\bigr).
> ```
>
> 右侧的同构类与带标记 Heegaard 分解以及上述所有辅助选择无关。对每个 $Z$ 均存在这样的正则数据，且正则位移 $H$ 可任意接近零。

这一结果在有理系数与经典普通计数框架下实现了 **Daemi 与 Fukaya `[DF17, Conjecture 5.9]` 的第一项断言**。

## 证明主链

证明不依赖绝热极限，而是将闭侧瞬子复形与辛侧条带复形同时汇入同一个中间对象——乘积 $[0,1] \times \Sigma$ 上边界条件已位移且**内部势为零**的开侧瞬子 Floer 复形：

```math
I_*(Z; \mathbb{Q})
\;\cong\;
H_*\bigl(C_{\mathrm{cl}}(h+q)\bigr)
\;\xrightarrow[\;\cong\;]{F_*}\;
H_*\bigl(C_{\mathrm{op}}(H, 0)\bigr)
\;\cong\;
H_*\bigl(C_{\mathrm{symp}}(H, J')\bigr).
```

全篇自右向左依次由四个核心板块闭合：

1. **严格辛切割、除子排除与普通条带计数（第 3–5 节；定理 3.4、4.14、5.9）。** 采用带有效圆周作用的严格切割半径 $0 < \theta < 1/2$。一个相对陈数控制整条极限链的总面积损失：任何正面积损失至少耗费 $8$ 个指标单位，从而在普通计数维数下排除切割除子，并将模去平移与同一个 $\mathrm{PU}(2)$ 旋转后的实际模空间逐类识别为 Daemi 与 Fukaya 的普通计数。
2. **固定乘积度量下的带符号对应（第 6 节；定理 6.22）。** 在内部势为零的 Kähler 乘积（条带 $\times \Sigma$）上，反自对偶联络对应于全纯丛。借助沿标记条带的有界全纯标架与沿不稳定线子丛的初等修改，排除指标低于 $8$ 时的不稳定限制丛，从而在固定乘积度量下建立开侧瞬子复形与刚性全纯条带复形之间的分次带符号链同构。
3. **柄体精确填充与三角配边映射（第 7–8 节；定理 7.3、8.15）。** 柄体内部的和乐势精确实现给定的位移边界迹。沿 Salamon–Wehrheim（源出 Donaldson 与 Schwarz 思想）的带柄体端配边构造，允许两个柄体端极限自由变化，得到从闭侧复形出发的带符号链映射 $F$；在传递基下其矩阵为对角元全为 $1$ 的三角矩阵，从而诱导出同调同构。
4. **闭侧普通瞬子同调群的识别（第 9 节；命题 9.3）。** 结合 Miller Eismeier `[ME25]` 与 Daemi–Miller Eismeier `[DME26]` 中的下降流与正则扰动框架，将闭侧复形同调 $`H_*(C_{\mathrm{cl}}(h+q))`$ 识别为 Floer 的普通不可约瞬子同调 $`I_*(Z; \mathbb{Q})`$。

## 适用范围与审读口径

- **本文涵盖范围：** 所有光滑闭连通定向整同调三维球面、有理系数 $\mathbb{Q}$、普通不可约 $\mathrm{SU}(2)$ 瞬子 Floer 同调、相对 $\mathbb{Z}/8$ 分次（`[DF17, Conjecture 5.9]` 第一项断言）。
- **暂不声称的范围：** 涉及稳定子作用与模结构的等变版本（`[DF17, Conjecture 5.9]` 第二项断言）仍在单独整理中，不自动由本稿推出。
- **版本说明：** 中文稿（`atiyah-floer-conjecture-zh`）为原稿；若中英表述存在细微出入，请以中文原稿为准。
- **独立复核与公开态度：** 本仓库公开的是我们已完成的内部成稿，并不替代学术界的独立同行评审。非常欢迎数学同行逐节审查、指出潜在缺口、核对约定或提交勘误（见 [CONTRIBUTING.md](CONTRIBUTING.md)）。

## 论文结构导读

| 章节 | 内容概要 | 核心结论 | 中文原稿页码 | 英文译稿页码 |
|---|---|---|---:|---:|
| **§1** | 引言与主比较陈述 | 定理 1.1 | 2–3 | 2–3 |
| **§2** | 约定、指标公式与主定理证明 | §2.4（定理 1.1 证明） | 4–8 | 4–9 |
| **§3** | 严格切割及其周期 | 定理 3.4 | 9–17 | 10–18 |
| **§4** | 哈密顿横截性与除子的排除 | 定理 4.14 | 18–34 | 19–35 |
| **§5** | 普通条带复形与 `[DF17, §5]` 逐类识别 | 定理 5.9 | 35–46 | 36–48 |
| **§6** | 固定乘积上的带符号比较 | 定理 6.22 | 47–72 | 49–75 |
| **§7** | 精确填充、比较配边及其指标 | 定理 7.3 | 73–102 | 76–105 |
| **§8** | 有限扰动、紧致性与带符号三角映射 | 定理 8.15 | 103–127 | 106–131 |
| **§9** | 普通闭侧同调群的识别 | 命题 9.3 | 128–143 | 132–149 |
| **附录 A** | 有序稳定化与逆算子估计 | 线性分析工具 | 144–145 | 150–151 |
| **附录 B** | 条带计数的直接延拓 | 正则运动延拓定理 | 146–156 | 152–163 |
| **附录 C** | 例子与界的精确性 | 几何与指标例子 | 157–159 | 164–166 |
| **附录 D** | 比较的约定与适用范围 | 与 DF17/DF22/DME26 对照 | 160–167 | 167–174 |

## 核心参考文献

- `[Ati88]` M. Atiyah, *New invariants of 3- and 4-dimensional manifolds*, Proc. Sympos. Pure Math. **48** (1988), 285–299.
- `[Flo88a]` A. Floer, *An instanton-invariant for 3-manifolds*, Comm. Math. Phys. **118** (1988), 215–240.
- `[Sal95]` D. A. Salamon, *Lagrangian intersections, 3-manifolds with boundary, and the Atiyah–Floer conjecture*, ICM 1994, Vol. 1, 526–536.
- `[SW08]` D. A. Salamon and K. Wehrheim, *Instanton Floer homology with Lagrangian boundary conditions*, Geom. Topol. **12** (2008), 747–918.
- `[DF17]` A. Daemi and K. Fukaya, *Atiyah–Floer conjecture: a formulation, a strategy of proof and generalizations*, Proc. Sympos. Pure Math. **99** (2018), 23–57（[arXiv:1707.03924v1](https://arxiv.org/abs/1707.03924v1)）.
- `[ME25]` M. Miller Eismeier, *Equivariant instanton homology*（[arXiv:1906.03190v4](https://arxiv.org/abs/1906.03190v4)）.
- `[DME26]` A. Daemi and M. Miller Eismeier, *Instantons and rational homology spheres*（[arXiv:2210.14071v2](https://arxiv.org/abs/2210.14071v2)）.

## 致谢与责任声明

我们尤其感念 **Dietmar Salamon**。他主张从带边界三维流形上的瞬子 Floer 理论入手研究 Atiyah–Floer 猜想，这一远见始终指引着我们的工作。我们深深感谢 Salamon 与 **Katrin Wehrheim**，他们为带拉格朗日边界条件的瞬子 Floer 同调奠定了基础。

我们感谢 **Mike Miller Eismeier** 在瞬子同调方面的工作，其中包括他与 **Aliakbar Daemi** 合作的成果。本文对普通瞬子 Floer 同调群的识别有赖于这些工作。我们还要感谢 **Aliakbar Daemi** 与 **深谷贤治（Kenji Fukaya）**，他们对整同调球面情形的 Atiyah–Floer 猜想所作的表述，是本文的出发点。

我们比较映射的构造深受 **Simon Donaldson** 和 **Matthias Schwarz** 的思想启发，Salamon 与 Wehrheim 在他们的工作中进一步发展了这些思想。

我们感谢**欧拉智能体**——由**通义千问**和**深度求索**预训练，并部分由我们后训练的模型与配套 **harness**——在推敲证明和撰写论文方面给予的大量帮助，也感谢 **GPT** 和 **Gemini** 协助我们仔细审查数学论证及其表述。

我们对本仓库及本文的全部内容负完全责任，包括文中的所有数学论断、证明以及可能存在的错误与疏漏。
