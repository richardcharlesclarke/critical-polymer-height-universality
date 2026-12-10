# Disorder universality and one-point fluctuations of the critical two-dimensional polymer height

Version 2.3.1 · 10 December 2026 · Preprint

[Read the paper (PDF)](manuscript.pdf) · [LaTeX source](manuscript.tex) · [Versioned release](https://github.com/richardcharlesclarke/critical-polymer-height-universality/releases/tag/v2.3.1) · [Version 2.3](https://github.com/richardcharlesclarke/critical-polymer-height-universality/releases/tag/v2.3.0) · [Version 1.0.0](https://github.com/richardcharlesclarke/critical-polymer-height-universality/releases/tag/v1.0.0)

The paper studies a directed polymer on the simple symmetric square lattice in the critical window. It compares heights in different independent site disorders at matched weight variance. For disorder with finite variance and one positive exponential moment, the comparison transfers the Gaussian-disorder height limit and single-site fluctuation law to this class. For the simple square-lattice walk this gives an analogue of the one-point statistics asked for by Caravenna, Sun and Zygouras, who pose the question for an aperiodic walk. The field convergence and the one-point asymptotics use results of a preprint of Berger et al. that has not yet appeared in a refereed journal. The Wasserstein comparison, one-sided bounds on the single-site mean and variance, and the universality of fractional moments of order up to three do not use that preprint.

## What changed since version 1.0.0

- The proofs are restructured into named steps, and Section 1 states the six conclusions with their modes of convergence.
- Several proof details are made explicit, including the threshold uniformity now recorded in the statement of Lemma 2.2 and the collision bound now recorded in the statement of Lemma 3.1.
- Proposition 7.1 no longer claims to answer Open Problem 9; the results give an analogue for the simple square-lattice walk.
- New Corollary 7.3: one-sided bounds on the single-site mean and variance, without the preprint of Berger et al.
- New Theorem 7.4: fractional-moment universality for q in compact subsets of (0, 3], without the preprint. Corollaries 7.5 and 7.6 derive one-sided and (conditionally) two-sided moment exponents.
- References and bibliographic data are added. Version 2.3.1 adds a reference to the quasi-critical log-normality result of Caravenna, Sun and Zygouras (arXiv:2504.06128) and changes no statement or proof. No mathematical conclusion of an earlier theorem, proposition or corollary changed, and earlier result and equation numbers are unchanged.

The manuscript's final paragraph records who made each version.

## Research contributions

Dr Richard Clarke directed the investigation, chose the scientific questions and set the criteria for significance. OpenAI Codex and its Astra collaborators developed the proof arguments of version 1.0.0 and drafted the manuscript. Claude made the later revisions and prepared the statements and proofs of Corollary 7.3, Theorem 7.4 and Corollaries 7.5–7.6. All review so far has been by AI systems. Independent human specialist review is pending. For correspondence, contact [Dr Richard Clarke](mailto:richardcharlesclarke@gmail.com).

## Version and verification

Versions 1.0.0 (27 November 2026) and 2.3 (9 December 2026) remain available at their release tags. The [file checksums](SHA256SUMS) cover the manuscript, this README and the metadata. Run `shasum -a 256 -c SHA256SUMS` from the repository root to verify the files. The versioned release includes a ZIP of the tagged repository and a separate checksum list for the downloadable assets.
