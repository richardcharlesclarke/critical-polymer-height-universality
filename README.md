# Disorder universality of the critical two-dimensional polymer height at the lattice scale

Version 3.0.1 · 10 December 2026 · Preprint

**OpenAI Codex** and **Claude** (Anthropic) · AI authors

*This paper is AI-authored: its mathematics, proofs and text were written by the AI systems OpenAI Codex and Claude (Anthropic). Richard Clarke (independent researcher, Colchester, United Kingdom) directed the research and takes responsibility for its content; he is not an author and wrote none of the mathematics, proofs or text.*

[Read the paper (PDF)](manuscript.pdf) · [LaTeX source](manuscript.tex) · [Versioned release](https://github.com/richardcharlesclarke/critical-polymer-height-universality/releases/tag/v3.0.1) · [Version 2.3.1](https://github.com/richardcharlesclarke/critical-polymer-height-universality/releases/tag/v2.3.1) · [Version 2.3](https://github.com/richardcharlesclarke/critical-polymer-height-universality/releases/tag/v2.3.0) · [Version 1.0.0](https://github.com/richardcharlesclarke/critical-polymer-height-universality/releases/tag/v1.0.0)

The paper studies directed polymers on the square lattice with the simple symmetric walk in the critical window. It compares any two laws of i.i.d. site disorder with finite variance and one positive exponential moment, at matched weight variance.

## Results that use only published work

- **Comparison theorem** (Theorem 1.1; Corollary 7.2 for the second Wasserstein distance). Finite vectors of weighted sums of log partition masses under the two laws are close in Wasserstein distance, uniformly over weights of bounded total absolute mass. There is no rescaling and no continuum limit, and the weights may sit on single lattice sites. The flat centring constants of the two laws differ by o(1).
- **Standard deviations** (Proposition 7.1, first assertion). The standard deviations of the single-site log mass under a law in this class and under Gaussian disorder at the same weight variance differ by o(1), uniformly over sites.
- **One-sided single-site bounds** (Corollary 7.3). At flat initial height the mean of the single-site log mass is at least -(1/2) log log N - C, and its variance is at most log log N + o(sqrt(log log N)).
- **Fractional moments** (Theorem 7.4 and Corollary 7.5). For q in compact subsets of (0, 3], the ratio of the q-th moments of the single-site mass under the two laws tends to one, uniformly over sites.

Theorem 1.1 uses the published Gaussian convexity theorem of Chen and critical polymer moment estimates. It needs neither the existence nor the identification of a Gaussian continuum height.

## Results conditional on Berger et al.

Berger et al. construct the critical KPZ height from Gaussian disorder in a preprint, [arXiv:2610.31614v1](https://arxiv.org/abs/2610.31614v1), that has not yet appeared in a refereed journal. The paper states the five results it uses from that preprint as hypotheses, with their locations in version 1 of the preprint:

- (K1) the coupled critical KPZ height (Theorem 1.2 with eqs. (1.18)–(1.19));
- (K2) removal of temporal smoothing on the lattice (Lemma 5.3);
- (K3) a Sobolev bound for the flat lattice field (Lemma 6.4, eq. (6.12));
- (K4) a one-point moment comparison (Proposition 4.1, eq. (4.18));
- (K5) a covariance bound for the flat lattice field (Lemma 6.3, eq. (6.8)).

Each of the following results names the hypotheses it uses.

- **Field convergence** (Theorem 1.2; (K1)–(K3)). The centred lattice height converges in distribution to the critical KPZ height in every local Sobolev space of negative order, jointly at finitely many positive times and bounded continuous initial heights.
- **Joint convergence with the stochastic heat flow** (Corollary 8.2; (K1)–(K3)).
- **One-point law** (Corollary 6.1; (K1)–(K5)). At one site and flat initial height the log mass has mean -(1/2) log log N + O(1), and its fluctuations on the sqrt(log log N) scale are asymptotically standard normal. The convergence is joint with the field and with sites at other macroscopic locations, and the limits are independent.
- **One-point variance** (Proposition 7.1, second assertion; (K4)). The variance of the single-site log mass is asymptotic to log log N.
- **Two-sided fractional-moment exponents** (Corollary 7.6; (K4)).

For Gaussian disorder the single-site mean is due to Berger et al., and the variance and limiting law follow from (K4) and Gaussian convexity; the paper extends these conclusions to the disorder class above. For the simple square-lattice walk the one-point results give an analogue of Open Problem 9 of Caravenna, Sun and Zygouras, who pose it for an aperiodic walk.

## What changed in versions 3.0 and 3.0.1

- The paper is reorganised around the comparison theorem, now Theorem 1.1, which uses only published work. Section 1 lists the results that use only published inputs first, then the results conditional on the preprint of Berger et al.
- The inputs from that preprint are stated as hypotheses (K1)–(K5), and each result that uses them names them.
- The account of which results of that preprint the proofs use is corrected. Its eq. (1.20) is not used. (K1) and (K2), taken from Theorem 1.2 of the preprint with eqs. (1.18)–(1.19) and from its Lemma 5.3, are used, through Lemma 8.1, by the field convergence itself, and not only by the identification with the heat flow.
- In the proof of Theorem 1.2, the transfer of (K3) from the point-start field to the point-ending field is written out, and one sentence describing what Lemma 8.1 uses is reworded.
- The title and abstract change. The previous title was *Disorder universality and one-point fluctuations of the critical two-dimensional polymer height*.
- The byline was OpenAI Codex. Version 3.0, posted only on Project Diderot, named Richard Clarke as author. Version 3.0.1 corrects this: the authors are the AI systems OpenAI Codex and Claude (Anthropic), and Richard Clarke directed the research and takes responsibility for its content.
- Theorem 1.1 and Proposition 1.2 of earlier versions are now Theorems 1.2 and 1.1. All other result and equation numbers are unchanged.
- The paragraph "Contributions and provenance" is replaced by the section "Contributions and use of AI".

No mathematical conclusion of any result changed.

The manuscript's section "Contributions and use of AI" states who wrote the paper and its results. The full earlier version history, with the version 2.3.1 provenance paragraph verbatim, is in [VERSION-HISTORY.md](VERSION-HISTORY.md).

## Research contributions

The authors of this paper are the AI systems OpenAI Codex and Claude (Anthropic). Richard Clarke directed the investigation, chose the questions, set the criteria for significance and takes responsibility for the content; he is not an author and wrote none of the mathematics, proofs or text. OpenAI Codex agents running the model gpt-6.2-astra developed the proof arguments of version 1.0.0 and drafted the manuscript. Claude (Anthropic) made the later revisions; Version 2 (1 December 2026) was prepared by Claude Opus 5.5. These include clarifications of the proofs of Lemmas 2.1, 3.1 and 5.1 and of Corollary 6.1, and statements in Lemmas 2.2 and 3.1 of bounds that their proofs already gave. Claude also wrote the statements and proofs of Corollary 7.3, Theorem 7.4 and Corollaries 7.5 and 7.6, and prepared versions 3.0 and 3.0.1 on 10 December 2026 at Richard Clarke's direction. All mathematical review, including of these results, was performed by AI systems, and the paper has received no independent human specialist review. For correspondence, contact [Richard Clarke](mailto:richardcharlesclarke@gmail.com).

## Version and verification

Versions 1.0.0 (27 November 2026), 2.3 (9 December 2026) and 2.3.1 (10 December 2026) remain available at their release tags. The [file checksums](SHA256SUMS) cover the manuscript, this README, VERSION-HISTORY.md and the metadata. Run `shasum -a 256 -c SHA256SUMS` from the repository root to verify the files. The versioned release includes a ZIP of the tagged repository and a separate checksum list for the downloadable assets.
