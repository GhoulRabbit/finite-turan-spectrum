# A computational characterization of Turán densities of finite families

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 29 December 2026

[Paper](https://ghoulrabbit.github.io/finite-turan-spectrum/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/finite-turan-spectrum/) · [Version 1.0](https://github.com/GhoulRabbit/finite-turan-spectrum/tree/v1.0)

Over all uniformities, single codegree Turán densities coincide with the reals in [0,1) admitting nondeterministic lower approximation in single exponential time. The same set occurs for finite families and all position restrictions.

## Which reals occur as Turán densities of finite forbidden families?

Which real numbers occur as Turán densities of finite families? Can one prescribe a polynomial-time computable codegree density for a single hypergraph?

Theorem 1.1 identifies three sets. Allow all finite forbidden families and all systems of position restrictions. Alternatively take just one forbidden hypergraph and minimum codegree, in every sufficiently large uniformity. Both give exactly the reals z in [0,1) for which the largest output of a nondeterministic machine on unary input m lies between z − 2^(−m) and z in time 2^O(m).

The quantitative inclusion covers all polynomial-time computable reals in [0,1) for single forbidden k-graphs at every k ≥ 3. Corollary 1.2 gives the same set equality as uniformity varies with any fixed positive codimension.

Theorem 1.3 proves that rationality and algebraicity are each Σ⁰₂-complete for a single codegree density at each fixed uniformity at least three. The reductions can be confined to any prescribed open interval inside (0,1).

## 有限禁图族图兰密度的计算刻画

哪些实数能作为有限禁图族的图兰密度？允许一致度变化和任意位置限制时，全部取值恰好是具有非确定性单指数时间下逼近的 [0,1) 内实数。每个值在充分大的一致度下都能精确实现为单个禁图的共度图兰密度。对每个固定的 k ≥ 3，所有多项式时间可计算实数均可在 [0,1) 内指定，有理性和代数性的判定均为 Σ⁰₂ 完全。

## Problem and related results

- [Gao, Pikhurko, Rong and Sun, rational codegree densities](https://arxiv.org/abs/2601.00758)
- [Gao et al., infinite triple families and strict nonattainment](https://arxiv.org/abs/2611.30861)
- [Xiao and Yang, prescribed number fields](https://arxiv.org/abs/2611.41011v2)
- [Li and Liu, Turing universality](https://arxiv.org/abs/2609.04295v3)
- [Li and Liu, spectra under general uniformity conditions](https://arxiv.org/abs/2610.07049v3)
- [Finite table upper bound](https://github.com/GhoulRabbit/computable-turan-densities/tree/v1.0)
- [Cyclic windows and single triple transfer](https://github.com/GhoulRabbit/differential-equations-codegree-turan/tree/v1.0)
- [Single codegree transfers](https://github.com/GhoulRabbit/algebraic-single-codegree-densities/tree/v2.0)

## Verification

The proofs are in the paper. Version 1.0 has no computational supplement or Lean formalization.

## Citation

Zirun Nie. A computational characterization of Turán densities of finite families. Preprint, version 1.0, 29 December 2026. https://github.com/GhoulRabbit/finite-turan-spectrum/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)
