# A computational characterization of Turán densities of finite families

Zirun Nie · Qiuzhen College, Tsinghua University · Version 2.0, 29 December 2026

[Paper](https://ghoulrabbit.github.io/finite-turan-spectrum/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/finite-turan-spectrum/) · [Version 2.0](https://github.com/GhoulRabbit/finite-turan-spectrum/tree/v2.0) · [Version 1.0](https://github.com/GhoulRabbit/finite-turan-spectrum/tree/v1.0)

[VERSION.md](VERSION.md)

## The characterization

Which numbers are codegree Turán densities of one forbidden hypergraph? Theorem 1.1 characterizes the set as the uniformity varies. It is also the set obtained from finite forbidden families with general position restrictions.

For $c>0$, let $\mathcal L_c$ consist of the reals $x$ in $[0,1)$ for which a nondeterministic multitape Turing machine on input $1^m$ halts on every branch in $O(2^{cm})$ time. The largest dyadic output must lie in $[x-2^{-m},x]$. Let $\Gamma_k$ and $\Gamma_k^{\mathrm{fin}}$ denote the codegree spectra of single forbidden $k$-graphs and finite families, respectively. All forbidden graphs have an edge.

$$
\bigcup_{0<c<k-1}\mathcal L_c
\ \subseteq\ \Gamma_k\ \subseteq\ \Gamma_k^{\mathrm{fin}}
\ \subseteq\ \bigcup_{c>0}\mathcal L_c
\qquad(k\ge3).
$$

Every member of the right-hand class occurs for one forbidden graph in every sufficiently large uniformity. In particular, every polynomial-time computable real in $[0,1)$ occurs for a single forbidden triple system. The theorem gives a sufficient time exponent at fixed uniformity. Its optimal value remains open.

## Main results and proofs

- Theorems 1.3, 1.4 and 2.1 give certified approximation for each finite input using a finite table of rooted extension probabilities.
- Theorems 1.6 and 11.1 give a reciprocal sum operation on two finite-family densities, with precise conditions when a triple system occurs.
- Propositions 9.1 and 14.1 verify a computation on a weighted tree and read its last argument across a partition. Propositions 19.1 and 21.1 handle triple systems.
- Proposition 16.1 and Sections 17–19 treat regular polynomial boundary problems and an independent construction by integral tests.
- Corollary 1.2 and Theorem 22.1 concern minimum degree densities at fixed positive codimension.
- Theorem 1.5 and Proposition 23.1 give local algorithms and the arithmetic complexity of rationality, algebraicity and equality tests.

For context see [Gao, Pikhurko, Rong and Sun, Conjecture 1.2](https://arxiv.org/abs/2601.00758), [Li and Liu, Theorem 1.1 and Lemmas 2.1–2.2](https://github.com/xliu2022/xliu2022.github.io/blob/91db753d3f9892098a77ce6240cb3d05bba8e3d0/Unpolished_Manuscripts/From%20forbidden%20families%20to%20single%20forbidden%20hypergraphs%20V2.pdf) and [Xiao and Yang, Theorem 1.1](https://arxiv.org/abs/2611.41011v2). The paper treats prescription of individual values. Li and Liu's Question 7.4 asks for a simultaneous transfer in the original uniformity with functions independent of the input order bound.

## 有限禁图族图兰密度的计算刻画

哪些实数能成为单个禁超图的共度图兰密度？允许一致度变化时，答案恰为 [0,1) 中可在精度位数的指数时间内作非确定性下逼近的实数。有限禁图族加一般位置限制得到同一集合。对每个固定 k ≥ 3，只要时间指数 c 满足 0 &lt; c &lt; k − 1，就能用单个 k 一致禁图实现。特别地，所有多项式时间可计算的这类实数均可用单个三一致禁图实现。

## Earlier preprints

This revision incorporates and supersedes four earlier accounts. Each version and its original citation remain available.

- [A computational characterization of Turán densities of finite families, v1.0](https://github.com/GhoulRabbit/finite-turan-spectrum/tree/v1.0) · [Original citation](https://github.com/GhoulRabbit/finite-turan-spectrum/blob/b24e4014104a973947251d2653bd7d2f46241f40/CITATION.cff)
- [Prescribed algebraic codegree densities of single hypergraphs, v1.0](https://github.com/GhoulRabbit/algebraic-single-codegree-densities/tree/v1.0) · [Original citation](https://github.com/GhoulRabbit/algebraic-single-codegree-densities/blob/39f6ad2767a95fffb0e9bb5b18989882467a1e38/CITATION.cff)
- [Prescribed algebraic codegree densities of single hypergraphs, v2.0](https://github.com/GhoulRabbit/algebraic-single-codegree-densities/tree/v2.0) · [Original citation](https://github.com/GhoulRabbit/algebraic-single-codegree-densities/blob/d049945a330e89c0b732396a13cfe8ccd1a0edbc/CITATION.cff)
- [Differential equations and prescribed codegree Turán densities, v1.0](https://github.com/GhoulRabbit/differential-equations-codegree-turan/tree/v1.0) · [Original citation](https://github.com/GhoulRabbit/differential-equations-codegree-turan/blob/e351dd8d57e28faf9a5c5c60ac275158368e0309/CITATION.cff)
- [Computing Turán densities under general uniformity conditions, v1.0](https://github.com/GhoulRabbit/computable-turan-densities/tree/v1.0) · [Original citation](https://github.com/GhoulRabbit/computable-turan-densities/blob/90ff428009c7e812eb19f85832985fc8c6e9b21d/CITATION.cff)

## Citation

Zirun Nie. A computational characterization of Turán densities of finite families. Preprint, version 2.0, 29 December 2026. https://github.com/GhoulRabbit/finite-turan-spectrum/tree/v2.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@misc{Nie2026FiniteTuranSpectrum,
  author = {Nie, Zirun},
  title = {{A computational characterization of Turán densities of finite families}},
  year = {2026},
  note = {Preprint, version 2.0},
  url = {https://github.com/GhoulRabbit/finite-turan-spectrum/tree/v2.0}
}
```

## Building the paper

Run XeLaTeX on **paper.tex** three times with Times New Roman and TeX Gyre Termes Math installed. The bibliography is embedded in the source. No external figures, programs or bibliography files are needed. This revision provides mathematical proofs and makes no claim of formal verification.

Search terms include single forbidden hypergraph, codegree Turán density, minimum degree spectrum, uniform Turán density, nondeterministic approximation and computability.
