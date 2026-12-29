# Computing Turán densities under general uniformity conditions

> [!IMPORTANT]
> **This preprint has been superseded by [A computational characterization of Turán densities of finite families](https://ghoulrabbit.github.io/finite-turan-spectrum/), version 2.0.**
> [Read the consolidated PDF](https://ghoulrabbit.github.io/finite-turan-spectrum/paper.pdf) · [Cite version 2.0](https://github.com/GhoulRabbit/finite-turan-spectrum/tree/v2.0) · [Archived edition](https://github.com/GhoulRabbit/computable-turan-densities/tree/v1.0)
>
> The original paper, source, citation and version history remain available here.

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 29 December 2026

[Paper](https://ghoulrabbit.github.io/computable-turan-densities/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/computable-turan-densities/) · [Version 1.0](https://github.com/GhoulRabbit/computable-turan-densities/tree/v1.0)

Every minimum degree Turán density and every Turán density for a system of position restrictions is computable for finite forbidden families. The algorithm maximizes over finite tables of size polynomial in the reciprocal error at fixed uniformity.

## Finite approximation of minimum degree and uniform Turán densities

Are codegree and other minimum degree Turán densities computable? Can one approximate the Turán density for every system of uniformity tests?

Theorem 1.1 gives certified lower and upper approximations to minimum degree Turán densities, including codegree, at all uniformities. A table records how vertices with a common label separate. A joint limit construction preserves the forbidden patterns and the lower bound at every root.

Theorem 1.2 gives computability for every system of position restrictions in the sense of Reiher, Rödl and Schacht. For k-uniform hypergraphs Theorem 6.1 uses one auxiliary position for each of the 2^k − 1 nonempty subsets of the original positions.

Theorem 1.3 treats the worst conditional mean of a bounded payoff on an induced extension. At fixed input the algorithm takes at most doubly exponential time in the number of bits requested. Exact equality can still be undecidable.

## 一般均匀性条件下图兰密度的计算

给定有限禁图族，怎样计算其共度、最小度或一般均匀性条件下的图兰密度？各阶最小度与任意位置约束下的图兰密度都可计算。固定一致度时，能逐个检查禁图的有限表大小仅为误差倒数的多项式。一般位置约束可转化为一个关系的最小延拓比例。

## Problem and related results

- [Reiher, Rödl and Schacht, Definitions 2.1 and 2.2](https://arxiv.org/abs/1607.07068)
- [Lo and Markström, minimum degree Turán density](https://arxiv.org/abs/1210.5726)
- [Li and Liu, spectra under general uniformity conditions](https://arxiv.org/abs/2610.07049v3)
- [Li and Liu, threshold undecidability](https://github.com/xliu2022/xliu2022.github.io/blob/7fc3167288f33c784c549d5692d72160ad8cb27f/Unpolished_Manuscripts/Transcendence%20and%20undecidability%20for%20ell-degree%20Turan%20densities.pdf)
- [Li and Liu, Turing universality](https://arxiv.org/abs/2609.04295v3)
- [Lamaison, uniform density and palettes](https://arxiv.org/abs/2408.09643)
- [Uniform densities in higher uniformities](https://arxiv.org/abs/2605.15105v1)

## Verification

The proofs are in the paper. Version 1.0 has no computational supplement or Lean formalization.

## Citation

Zirun Nie. Computing Turán densities under general uniformity conditions. Preprint, version 1.0, 29 December 2026. https://github.com/GhoulRabbit/computable-turan-densities/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)
