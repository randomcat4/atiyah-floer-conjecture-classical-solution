# Mathematical Review & Errata / 数学审读与勘误指南

We warmly welcome independent mathematical scrutiny, verification notes, convention checks, and errata reports on the manuscript archived in this repository. Note that the **Chinese manuscript (`atiyah-floer-conjecture-zh`) is the original manuscript**, and `atiyah-floer-conjecture-zh-en` is its English translation.

## How to Report a Question, Gap, or Erratum

Please open a GitHub Issue and include:

1. **Exact location:** Edition (`atiyah-floer-conjecture-zh.pdf` or `atiyah-floer-conjecture-zh-en.pdf`), page number, section / theorem / lemma number, and—when possible—the `.tex` file and line range in `manuscript/atiyah-floer-conjecture-zh-source/` or `manuscript/atiyah-floer-conjecture-zh-en-source/`.
2. **Nature of the report:**
   - **Potential mathematical gap / counterexample:** State the exact step, hypothesis, analytic estimate, orientation/sign convention, or index computation at issue, and explain why the argument as written does not close.
   - **External citation / hypothesis mismatch:** Specify the cited paper, version or edition, theorem/equation number, and the exact hypothesis discrepancy.
   - **Typographical or expository erratum:** Quote the passage and suggested correction.
3. **Scope discipline:** Distinguish clearly between the ordinary comparison proved in Theorem 1.1 (`[DF17, Conjecture 5.9]`, first assertion) and the equivariant refinement (`[DF17, Conjecture 5.9]`, second assertion), which is not claimed in this manuscript.

## Non-Negotiable Mathematical Standards

- No revision may silently add, weaken, or reinterpret hypotheses of Theorem 1.1.
- Every external theorem invoked in the proof must match exact hypotheses (topology of $Z$, structure group $\mathrm{SU}(2)$ / $\mathrm{PU}(2)$, reducibles, compactification, transversality, orientation, and grading conventions) and implication direction.
- Substantive mathematical revisions and independent verification reports (noting whether the checked section passes or exhibits a critical gap) are recorded transparently in [STATUS.md](STATUS.md).

---

### 中文说明

非常欢迎数学同行对本仓库中的稿件进行独立核验、逐节审查或提交勘误。说明：**中文稿（`atiyah-floer-conjecture-zh`）为原稿**，英文稿（`atiyah-floer-conjecture-zh-en`）为英译版。提交 Issue 时请尽量注明：

- **精确定位**：中文原稿（`atiyah-floer-conjecture-zh.pdf`）或英文译稿（`atiyah-floer-conjecture-zh-en.pdf`）页码、章节/定理/引理编号，以及 `manuscript/atiyah-floer-conjecture-zh-source/` 或 `manuscript/atiyah-floer-conjecture-zh-en-source/` 中对应的 `.tex` 文件与行号；
- **问题类型**：潜在数学缺口/反例、外部引理条件或版本核对偏差、或排版/表述/翻译勘误；
- **具体说明**：请给出涉及的精确步骤、估计、符号/定向约定或文献定理编号。

任何修订均不得悄悄增删或弱化定理 1.1 的前提条件，所有实质修改均在 [STATUS.md](STATUS.md) 中透明记录。
