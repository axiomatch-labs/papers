# Axiomatch Labs

Research papers by Axiomatch Labs on order book data structures.

## Papers

| Paper | Date | PDF | Source |
|---|---|---|---|
| Sublinear market order sweep in order book implies a plane tree structure | 31 Aug 2026 | [PDF](orderbook-plane-tree/orderbook-plane-tree.pdf) | [LaTeX](orderbook-plane-tree/) |
| Resolution of staleness in order book with sublinear market order sweep | 4 Sep 2026 | [PDF](resolution-of-staleness/resolution-of-staleness.pdf) | [LaTeX](resolution-of-staleness/) |
| Order book design under parallel execution with static state access | 2 Dec 2026 | [PDF](parallel-execution-order-book/parallel-execution-order-book.pdf) | [LaTeX](parallel-execution-order-book/) |

### Sublinear market order sweep in order book implies a plane tree structure

An order book supports limit order placement and market order sweep. We show that if the sweep is sublinear and the operation count of a sweep is minimized, the order book will necessarily support a plane tree structure.

### Resolution of staleness in order book with sublinear market order sweep

Builds on the paper above. We propose a resolution of staleness algorithm for order books supporting sublinear market order sweep and prove its correctness. The algorithm needs $N+1$ storage, where $N$ is the number of price ticks, and we prove this is optimal by showing that $N$ storage cannot resolve staleness.

### Order book design under parallel execution with static state access

Under parallel execution with static state access, a transaction declares the state it may access before it executes. We show that on such a chain, a market order on a large enough order book must cross ticks it never touches. The order book therefore carries staleness in the sense of the paper above, which is resolved by its local and global clocks.

## Building from source

Each paper is a standard LaTeX project using `biblatex` with `biber`. With TeX Live installed:

```bash
cd resolution-of-staleness
latexmk -pdf -jobname=resolution-of-staleness main.tex
```

## How to cite

```bibtex
@misc{axiomatch2026planetree,
  author = {{Axiomatch Labs}},
  title  = {Sublinear market order sweep in order book implies a plane tree structure},
  year   = {2026},
  month  = aug,
  url    = {https://github.com/axiomatch-labs/papers/tree/main/orderbook-plane-tree}
}

@misc{axiomatch2026staleness,
  author = {{Axiomatch Labs}},
  title  = {Resolution of staleness in order book with sublinear market order sweep},
  year   = {2026},
  month  = sep,
  url    = {https://github.com/axiomatch-labs/papers/tree/main/resolution-of-staleness}
}

@misc{axiomatch2026parallel,
  author = {{Axiomatch Labs}},
  title  = {Order book design under parallel execution with static state access},
  year   = {2026},
  month  = dec,
  url    = {https://github.com/axiomatch-labs/papers/tree/main/parallel-execution-order-book}
}
```

## License

The papers in this repository (text, figures, LaTeX sources and PDFs) are licensed under
[Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/).
You may share them unchanged, with attribution, for non-commercial purposes. See [LICENSE](LICENSE).

© 2026 Axiomatch Labs
