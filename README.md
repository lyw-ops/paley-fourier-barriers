# Sparsity Barriers for Fourier Certificates of Localized Paley Graphs

**Yuwei Lyu** · Working draft · 22 December 2026 · revised 24 December 2026

[Read the paper](paper/main.pdf) · [LaTeX source](paper/main.tex) · [Provenance and review scope](PROVENANCE.md) · [How to cite](#how-to-cite) · [DOI 10.5281/zenodo.25588306](https://doi.org/10.5281/zenodo.25588306) · [License](#license)

**Revision of 24 December 2026.** The [paper](paper/main.pdf) in this repository is a revised draft. It adds a section on earlier work, relates the benchmark to the ratio bound of the companion draft on Hoffman strictness, and states the numerical range of the theorem. The theorems and their proofs are unchanged. The DOI and the citation below identify the version of 22 December 2026. A separate AI review checked the changes and found no mathematical error. Human review is pending.

How many pairs of multiplicative characters does it take to improve the elementary upper bound on the Lovász theta number of the complement of a Paley neighborhood? A fixed fractional saving requires **at least a constant times $\sqrt q$ character pairs**, even when the characters have arbitrary order and change with the field.

## What the theorem counts

Let $q\equiv1\pmod4$ be an odd prime power, $t=\sqrt q$, $Q=(\mathbb F_q^\times)^2$ and $n=(q-1)/2$. With $\chi$ the quadratic character, put $D_-=\{x\in Q:\chi(1-x)=-1\}$. A feasible row has the form

$$
f=\delta_1+t^{-1}\mathbf 1_{D_-}w,\qquad
\sum_{x\in Q} f(x)\eta(x)\ge0\quad(\eta\in\widehat Q).
$$

On $D_-$ the weight is real, satisfies $w(x)=w(x^{-1})$, and can have either sign. Its cost is the smallest number of terms in any representation

$$
w(x)=\sum_{j=1}^K a_j A_j(x)B_j(1-x)\qquad(x\in D_-).
$$

The coefficients may be complex. The characters $A_j,B_j$ are on $\mathbb F_q^\times$. We count terms before multiplication by the indicator and impose no conditions on the extension away from $D_-$.

## Results

Let $M_K$ denote the largest feasible mass $F(f)=\sum_{x\in Q}f(x)$ at cost at most $K$, and let $H=(t+1)/2$. Theorem 1 gives, for **integers $1\le K\le t/1000$**,

$$
H\le M_K\le H+12000\sqrt{t\min\{K,\sqrt K+K^2/t\}}.
$$

- **Corollary 2.** Every fixed fractional gain $F(f)\ge(1+\delta)H$ requires $\Omega_\delta(\sqrt q)$ pairs. The same order is necessary for a fixed fractional improvement in the positive-mass certificate $n/F(f)$ over the elementary bound $t-1$.
- **Proposition 3.** At square orders the unrestricted maximum is exactly $H$. A single constant weight attains it.
- **Corollary 8.** For weights depending only on $(\rho(x),\rho(1-x))$ with $\rho$ of even order $m$, any fixed fractional gain requires $m=\Omega_\delta(q^{1/4})$.

The proof uses [Katz's Theorem 9.6](https://web.math.princeton.edu/~nmk/Katz-GKM.pdf) for at most six distinct twists. All other estimates for the sparsity bound are derived in the paper. Whether order-$\sqrt q$ support suffices on nonsquare fields remains open here. The theorem leaves the unrestricted [localized theta conjecture](https://randomstrasse101.math.ethz.ch/posts/PaleyGraph/) unresolved.

## Build and check

The bibliography is included in the LaTeX source. The build runs offline with Make and pdfLaTeX. The supplied PDF was produced with TeX Live 2025, including the New PX fonts and microtype.

```sh
make clean
make check
```

`make check` compiles the source into `build/`, checks the final log for warnings, missing characters, unresolved references and overfull boxes, then compares the result byte for byte with the supplied PDF. Use the same TeX installation for a binary comparison. Different versions of TeX or the fonts can change the PDF bytes. Use `make pdf` to replace `paper/main.pdf` with a fresh build.

AI systems contributed to the mathematics, preliminary review and writing. Human review is pending. The [provenance note](PROVENANCE.md) describes what was checked.

## How to cite

Yuwei Lyu. *Sparsity Barriers for Fourier Certificates of Localized Paley Graphs*. [Working draft, 22 December 2026](https://github.com/lyw-ops/paley-fourier-barriers/blob/3f6c2d2a91e572b2c69e618ad76729ddccaae89e/paper/main.pdf). Zenodo. [doi:10.5281/zenodo.25588306](https://doi.org/10.5281/zenodo.25588306).

The DOI identifies the version of 22 December 2026. The Zenodo record holds the same PDF as [revision `3f6c2d2` of this repository](https://github.com/lyw-ops/paley-fourier-barriers/blob/3f6c2d2a91e572b2c69e618ad76729ddccaae89e/paper/main.pdf), byte for byte.

[BibTeX](CITATION.bib) · [Citation metadata](CITATION.cff)

```bibtex
@misc{lyu2026fourier,
  author = {Lyu, Yuwei},
  title = {Sparsity Barriers for {Fourier} Certificates of Localized {Paley} Graphs},
  year = {2026},
  month = dec,
  publisher = {Zenodo},
  note = {Preprint, working draft, 22 December 2026},
  doi = {10.5281/zenodo.25588306},
  url = {https://doi.org/10.5281/zenodo.25588306}
}
```

## License

© 2026 Yuwei Lyu. The [paper](paper/main.pdf) and its [LaTeX source](paper/main.tex) are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). The code, including the [Makefile](Makefile), is licensed under the [MIT License](LICENSE). Third-party material retains its own terms.

See [LICENSE](LICENSE) for the scope of each license.
