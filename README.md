<p align="right">
  <kbd><strong>&nbsp;English&nbsp;</strong></kbd>&nbsp;
  <a href="README.zh-CN.md"><kbd>&nbsp;中文&nbsp;</kbd></a>
</p>

# The Ordinary Atiyah–Floer Comparison for Integral Homology Spheres

> *Dedicated to the memory of Dietmar Salamon*

**Project Euler — Bridge Program · Symplectic–Topology Bridge No. 07**  
Classical (ordinary) proof completed: **2026-10-30** · Public release: **2026-12-16** · Equivariant version (`[DF17, Conjecture 5.9]`, second assertion): in preparation

---

This repository archives the manuscript, LaTeX sources, citation notes, and review materials for an unconditional proof of the **classical (ordinary) Atiyah–Floer conjecture** for integral homology three-spheres. The **Chinese manuscript (`atiyah-floer-conjecture-zh`) is the original manuscript**; the English edition (`atiyah-floer-conjecture-zh-en`) is translated from the Chinese original. We believe the classical comparison was established unconditionally on **2026-10-30**; the equivariant refinement in the Fukaya program (the second assertion of `[DF17, Conjecture 5.9]`) is still being organized separately.

## Quick Access

| Document | Description | Path |
|---|---|---|
| **Chinese manuscript — Original (PDF)** | Original complete monograph (170 pp.) | [manuscript/atiyah-floer-conjecture-zh.pdf](manuscript/atiyah-floer-conjecture-zh.pdf) |
| **English manuscript — Translation (PDF)** | English translation from the Chinese original (177 pp.) | [manuscript/atiyah-floer-conjecture-zh-en.pdf](manuscript/atiyah-floer-conjecture-zh-en.pdf) |
| **Chinese LaTeX source (Original)** | Browsable `.tex` files & archive bundle | [atiyah-floer-conjecture-zh-source/](manuscript/atiyah-floer-conjecture-zh-source/) · [atiyah-floer-conjecture-zh-source.zip](manuscript/atiyah-floer-conjecture-zh-source.zip) |
| **English LaTeX source (Translation)** | Browsable `.tex` files & archive bundle | [atiyah-floer-conjecture-zh-en-source/](manuscript/atiyah-floer-conjecture-zh-en-source/) · [atiyah-floer-conjecture-zh-en-source.zip](manuscript/atiyah-floer-conjecture-zh-en-source.zip) |
| **Citation & review notes** | 51 indexed citations to Daemi–Fukaya et al. *(open locally for PDF page links)* | [manuscript/atiyah-floer-conjecture-citation-review.html](manuscript/atiyah-floer-conjecture-citation-review.html) |
| **Status & checksums** | Scope boundaries, SHA-256 hashes, and ongoing work | [STATUS.md](STATUS.md) |
| **Peer review & errata** | Guidelines for independent verification and reporting gaps | [CONTRIBUTING.md](CONTRIBUTING.md) |

## Main Result

Let $Z$ be a smooth, closed, connected, oriented integral homology three-sphere, equipped with a marked Heegaard splitting of genus $g \ge 2$ along a surface $\Sigma$, a complex structure and compatible metric on $\Sigma$, a strict symplectic-cut radius $0 < \theta < 1/2$, and a regular Hamiltonian displacement $H$. Let $J'$ be either the fixed integrable complex structure $J$ on the cut complement or a sufficiently small specified relative modification $`J_\eta`$.

> **Theorem 1.1** ([atiyah-floer-conjecture-zh.pdf](manuscript/atiyah-floer-conjecture-zh.pdf) / [atiyah-floer-conjecture-zh-en.pdf](manuscript/atiyah-floer-conjecture-zh-en.pdf), p. 3). *The signed count of rigid strips defines a chain complex, and there is an isomorphism of rational vector spaces preserving the relative $`\mathbb{Z}/8`$ grading:*
>
> ```math
> I_*(Z; \mathbb{Q}) \;\cong\; H_*\bigl(C_{\mathrm{symp}}(H, J'), \partial\bigr).
> ```
>
> *The isomorphism class on the right is independent of the marked Heegaard splitting and of all auxiliary choices. Such regular data exist for every $`Z`$, with $`H`$ arbitrarily close to zero.*

This realizes the **first assertion of Daemi–Fukaya `[DF17, Conjecture 5.9]`** for the classical ordinary count over $\mathbb{Q}$.

## Proof Architecture

Rather than taking an adiabatic limit, the proof routes both sides through a single intermediate complex—the open instanton Floer complex on the product $[0,1] \times \Sigma$ with displaced Lagrangian boundary conditions and **zero interior potential**:

```math
I_*(Z; \mathbb{Q})
\;\cong\;
H_*\bigl(C_{\mathrm{cl}}(h+q)\bigr)
\;\xrightarrow[\;\cong\;]{F_*}\;
H_*\bigl(C_{\mathrm{op}}(H, 0)\bigr)
\;\cong\;
H_*\bigl(C_{\mathrm{symp}}(H, J')\bigr).
```

The comparison is established from right to left across four pillars:

1. **Strict symplectic cut, divisor exclusion, and ordinary strip counts (§3–§5, Theorems 3.4, 4.14, 5.9).** Using a strict cut radius $0 < \theta < 1/2$ with an effective circle action, a relative Chern number controls total area loss along limiting chains. Every positive area loss costs at least $8$ index units, excluding the cut divisor in the ordinary dimensions and identifying actual moduli spaces (after translation and a single common $\mathrm{PU}(2)$ rotation) with the ordinary count of Daemi and Fukaya.
2. **Signed product correspondence at the fixed metric (§6, Theorem 6.22).** On the Kähler product strip $\times \Sigma$ with zero interior potential, anti-self-dual connections determine holomorphic bundles. Bounded holomorphic framing along the marked strip and elementary modifications exclude unstable slice restrictions below index $8$, establishing a graded signed chain isomorphism between open product instantons and rigid holomorphic strips.
3. **Exact handlebody fillings and triangular cobordism map (§7–§8, Theorems 7.3, 8.15).** Handlebody holonomy potentials realize the prescribed displaced boundary traces exactly. Following Salamon–Wehrheim (with roots in Donaldson and Schwarz), a comparison cobordism with variable critical limits on the two handlebody ends yields a signed chain map $F$ whose matrix in transported bases is upper-triangular with unit diagonal, hence a chain isomorphism.
4. **Identification of the closed ordinary group (§9, Proposition 9.3).** Under the descending-flow and perturbation conventions of Miller Eismeier `[ME25]` and Daemi–Miller Eismeier `[DME26]`, the closed complex $`H_*(C_{\mathrm{cl}}(h+q))`$ is identified with Floer's ordinary irreducible instanton homology $`I_*(Z; \mathbb{Q})`$.

## Scope and Verification Policy

- **Covered here:** Unconditional ordinary (non-equivariant) comparison over $\mathbb{Q}$ with relative $\mathbb{Z}/8$ grading for all smooth closed oriented integral homology three-spheres (`[DF17, Conjecture 5.9]`, first assertion).
- **Not claimed here:** The equivariant Atiyah–Floer comparison involving stabilizer actions and module structures (`[DF17, Conjecture 5.9]`, second assertion) is still under separate preparation.
- **Edition note:** The Chinese manuscript (`atiyah-floer-conjecture-zh`) is the original manuscript; in case of any translational nuance, please refer to the Chinese original.
- **Peer review:** Archiving and public release represent our completed internal manuscript, not formal journal refereeing. Independent mathematical scrutiny, line-by-line checking, and bug/gap reports are explicitly invited (see [CONTRIBUTING.md](CONTRIBUTING.md)).

## Reading Guide

| Section | Topic | Key Result | ZH (Original) pp. | EN (Translation) pp. |
|---|---|---|---:|---:|
| **§1** | Introduction & statement of the comparison | Theorem 1.1 | 2–3 | 2–3 |
| **§2** | Conventions, indices, and proof of the main theorem | §2.4 (Proof of Thm. 1.1) | 4–8 | 4–9 |
| **§3** | The strict cut and its periods | Theorem 3.4 | 9–17 | 10–18 |
| **§4** | Hamiltonian transversality and exclusion of the divisor | Theorem 4.14 | 18–34 | 19–35 |
| **§5** | The ordinary strip complex & match with `[DF17, §5]` | Theorem 5.9 | 35–46 | 36–48 |
| **§6** | The signed comparison on the fixed product | Theorem 6.22 | 47–72 | 49–75 |
| **§7** | Exact fillings, comparison cobordism, and its index | Theorem 7.3 | 73–102 | 76–105 |
| **§8** | Finite perturbations, compactness, and triangular map | Theorem 8.15 | 103–127 | 106–131 |
| **§9** | Identification of the ordinary closed instanton group | Proposition 9.3 | 128–143 | 132–149 |
| **App. A** | Ordered stabilizations and inverse estimates | Linear analysis tools | 144–145 | 150–151 |
| **App. B** | Direct continuation of the strip count | Regular motion continuation | 146–156 | 152–163 |
| **App. C** | Examples and sharpness | Geometric & index sharpness | 157–159 | 164–166 |
| **App. D** | Conventions and scope of the comparison | Comparison with DF17/DF22/DME26 | 160–167 | 167–174 |

## Key References

- `[Ati88]` M. Atiyah, *New invariants of 3- and 4-dimensional manifolds*, Proc. Sympos. Pure Math. **48** (1988), 285–299.
- `[Flo88a]` A. Floer, *An instanton-invariant for 3-manifolds*, Comm. Math. Phys. **118** (1988), 215–240.
- `[Sal95]` D. A. Salamon, *Lagrangian intersections, 3-manifolds with boundary, and the Atiyah–Floer conjecture*, ICM 1994, Vol. 1, 526–536.
- `[SW08]` D. A. Salamon and K. Wehrheim, *Instanton Floer homology with Lagrangian boundary conditions*, Geom. Topol. **12** (2008), 747–918.
- `[DF17]` A. Daemi and K. Fukaya, *Atiyah–Floer conjecture: a formulation, a strategy of proof and generalizations*, Proc. Sympos. Pure Math. **99** (2018), 23–57 ([arXiv:1707.03924v1](https://arxiv.org/abs/1707.03924v1)).
- `[ME25]` M. Miller Eismeier, *Equivariant instanton homology*, [arXiv:1906.03190v4](https://arxiv.org/abs/1906.03190v4).
- `[DME26]` A. Daemi and M. Miller Eismeier, *Instantons and rational homology spheres*, [arXiv:2210.14071v2](https://arxiv.org/abs/2210.14071v2).

## Acknowledgements

We owe a particular debt to **Dietmar Salamon**, whose vision of approaching the Atiyah–Floer conjecture through instanton Floer theory on three-manifolds with boundary has guided this work. We are deeply indebted to Salamon and **Katrin Wehrheim** for the foundations they laid for instanton Floer homology with Lagrangian boundary conditions.

We gratefully acknowledge the work of **Mike Miller Eismeier** on instanton homology, including his joint work with **Aliakbar Daemi**, on which our identification of the ordinary instanton Floer group relies. We are also grateful to **Aliakbar Daemi** and **Kenji Fukaya** for their formulation of the Atiyah–Floer conjecture for integral homology spheres, which provides the starting point of this paper.

The construction of our comparison map owes much to the ideas of **Simon Donaldson** and **Matthias Schwarz**, as developed in the work of Salamon and Wehrheim.

We thank the **Euler AI agent**—built on models pretrained by **Qwen** and **DeepSeek** and partially post-trained by our team, together with our **harness**—for its substantial assistance in developing the proofs and writing the manuscript. We also thank **GPT** and **Gemini** for their assistance in critically reviewing the mathematical arguments and their presentation.

We take full responsibility for the contents of this repository and paper, including all mathematical claims, proofs, and any errors or omissions.
