# Provenance and review scope

This working draft was prepared on 22 December 2026 from research notes in the [Paley graph 1-localization project](https://github.com/lyw-ops/Paleygraph1). The source labels below refer to that project. Some working records are unpublished. The paper includes the proof and can be read and built independently of those records.

## Mathematical sources

| Project notes | Use in this manuscript |
| --- | --- |
| R199, `gpt-sparse-character-dual-199.md` and its preliminary review | Ordinary character extensions, Fourier normalization and the constant-weight example |
| R386, `gpt-joint-386.md` and `gpt-audit-386.md` | Joint cyclic labels, ratios of Gauss sums, coefficient extraction and the positive kernel |
| R387, `gpt-pairs-387.md` | Moving character pairs, the common set of sample frequencies, triangle counting and the explicit support bound |
| R387, `gpt-audit-387.md` and `round-387-acceptance.json` | Scope of the theorem, the elementary Gram matrix argument and qualifications on the finite range and on unobserved labels |
| R408, `gpt-katz-408.md` and `round-408-acceptance.json` | Normalization and scope of Katz's estimate and the elementary character identities |

The R387 proof and review used a transcription from R199. A later source comparison in R408 checked [N. M. Katz, *Gauss Sums, Kloosterman Sums, and Monodromy Groups*](https://web.math.princeton.edu/~nmk/Katz-GKM.pdf), §9.4, p. 159 and Theorem 9.6, p. 161. Section 4.1 of the paper follows that comparison. It counts allowed twists with multiplicity, assumes a nonempty sample and allows every nonzero integer exponent vector. The quadratic Gauss sum divided by $\sqrt q$ is a real sign in this setting. The argument permits either sign.

The main changes in presentation are to define cost by the shortest representation on the actual allowed set, to distinguish the input budget from the surviving quadratic orbits, and to state the finite range alongside both error estimates. The joint-label argument extends weights to any missing admissible cells. The benchmark uses a uniform spectral bound and need not optimize the constant row at an individual field.

## What was reviewed

AI systems contributed to the mathematical work, preliminary checks and preparation of the paper. The R387 report received a separate same-model review of the supplied argument. The R408 source check concerned the external estimate and related identities. It did not reprove the underlying sheaf-theoretic results. Neither review covered this edited manuscript as a whole. Human review is pending.

The earlier records cited below are identified by SHA-256 digests of the source bytes used during preparation. These digests identify versions only.

| Source in the original project's `research/` directory | SHA-256 |
| --- | --- |
| `gpt-pairs-387.md` | `bb29aabc6fba770ae5198d744ea391ece0c69d9322519fd1fa976ab8b199dd5d` |
| `gpt-audit-387.md` | `9e3c15ec2f2290923ecf2e7d344e0ce6a94f99391ca4b3cf5ad4fe3d1ffe4546` |
| `round-387-acceptance.json` | `e8e2401b7f13f8226b2ad6c01fbfc345c800080b0194adba886a04b43f00fc86` |
| `gpt-katz-408.md` | `48f913244fb70d727b6fdee478fe7f42b2a32be33fe6ff7a587b355c88ed0a71` |
| `round-408-acceptance.json` | `1c1efefce719536f3d88a1e895daa60acc62713b4536504979f7c6175ad85451` |

The build check described in the [README](README.md) tests LaTeX compilation and PDF reproducibility. It carries no mathematical certification. The paper makes no priority claim.
