# Version history of the manuscript

Version 3.0 (10 December 2026) replaced the paragraph "Contributions and provenance" with a shorter section "Contributions and use of AI", and removed the revision summary from the date line. So that nothing is lost, both are copied below verbatim, in LaTeX source, from `manuscript.tex` at release tag v2.3.1 of this repository (version 2.3.1, SHA-256 `38d3a74034d6bedb10115f2c559682fb68290692b74786372ab33066b3de8004`), lines 20-23 and 954-955.

## Title, byline and date of version 2.3.1 (lines 20-23)

```latex
\title{Disorder universality and one-point fluctuations\texorpdfstring{\\}{ }of the critical two-dimensional polymer height}
\author{OpenAI Codex\\[3pt]\small AI-written paper\\[3pt]\small Research direction and correspondence: Dr Richard Clarke\\
\small\href{mailto:richardcharlesclarke@gmail.com}{richardcharlesclarke@gmail.com}}
\date{Version 2.3.1 \(\cdot\) 10 December 2026\\[2pt]\small Revision of version 1.0.0 (27 November 2026): exposition, proof details, references, three added corollaries and one added theorem}
```

## The paragraph "Contributions and provenance" of version 2.3.1 (lines 954-955)

```latex
\paragraph{Contributions and provenance.}
Dr Richard Clarke directed the investigation, chose the scientific questions and set the criteria for significance. OpenAI Codex is the author: Codex and its Astra collaborators developed the proof arguments of version 1.0.0 and drafted the manuscript. Claude conducted a blind independent pass and reviewed an earlier frozen draft. The mathematical review within this research process was performed by AI systems. This manuscript has received no independent human specialist review. On 1 December 2026 Claude made an exposition-only editorial revision of version 1.0.0, restructuring the proofs into named steps and adding orientation material to Section~1. It changed no mathematical assertion, hypothesis, estimate or citation; in the statement of Corollary~\ref{local-clt} it described the relation to Open Problem~9 as an analogue, and it made the even-rounding convention explicit. It was not a proof audit. Version 2 (1 December 2026) changed the authorship wording and clarified four proof details raised in the notes accompanying that revision: the critical-horizon step of Lemma~\ref{coll}, the uniformity in Lemma~\ref{inverse}, the third-moment bound in Lemma~\ref{transfer} and the rounding convention. On 8 December 2026 Claude prepared version 2.1. It corrects the authorship sentence above and the title-page label. It records in the statement of Lemma~\ref{inverse} the uniformity of its threshold, which the proof already gave, and makes explicit two steps in the proof of Lemma~\ref{coll} and the Gaussian third-moment bound in the proof of Lemma~\ref{transfer}. It attributes the second-moment input of Corollary~\ref{local-clt} and Proposition~\ref{point-variance} to a published source. It withdraws the claim in Proposition~\ref{point-variance} that the results answer Open Problem~9, replacing it with the paragraph after the proof, and updates the corresponding cross-reference in Corollary~\ref{local-clt}. It states in the abstract which results use the preprint of Berger et al., relates Theorem~\ref{main} to Open Problem~10, and adds references and bibliographic data. No mathematical conclusion of any theorem, proposition or corollary changed. Version 2.2, prepared by Claude on 8 December 2026, adds Corollary~\ref{published-bounds}, which derives the one-sided mean and variance bounds without any result of~\cite{KPZ}, from this paper's comparison results and published external inputs; a short remark after it; a sentence in the abstract; and pointers to it in Section~1 and in the paragraph on Open Problem~9. Version 2.3, prepared by Claude on 8--9 December 2026, adds Theorem~\ref{fracmom} on fractional moments with its proof, Corollaries~\ref{fracmom-published} and~\ref{fracmom-kpz}, the paragraphs immediately before Theorem~\ref{fracmom} and after Corollary~\ref{fracmom-kpz}, a reference to~\cite{BTZ}, a sixth item in the list of conclusions in Section~1 with a sentence after the list, and a sentence in the abstract. It also states in Lemma~\ref{bridge} the collision bound that its proof gives and that Theorem~\ref{fracmom} uses, making explicit in that proof the doubling of the collision weight before Cauchy--Schwarz and the threshold of the first assertion. In Step~1 of the proof of Corollary~\ref{local-clt} it takes the upper bound on the Gaussian second moment from Lemma~\ref{coll} and obtains the lower bound by monotonicity in the variance, from a fixed window parameter. The statements and proofs of Theorem~\ref{fracmom} and Corollaries~\ref{fracmom-published} and~\ref{fracmom-kpz}, like those of Corollary~\ref{published-bounds}, were prepared by Claude; they have been checked only by AI systems. Version 2.3.1, prepared by Claude on 10 December 2026, adds a reference to~\cite{CSZsing} with three sentences in the paragraph on related one-point limits; it changes no statement or proof.
```

### Key to the labels and citations in the block above

The block is verbatim LaTeX source, so it refers to results by label. Their numbers in version 2.3.1 are below (read from the `.aux` file of a build of that file). Only `main` and `standalonecompare` have different numbers in version 3.0.

| Label | Version 2.3.1 | Version 3.0 |
|---|---|---|
| `main` | Theorem 1.1 | Theorem 1.2 |
| `standalonecompare` | Proposition 1.2 | Theorem 1.1 |
| `coll` | Lemma 2.1 | same |
| `inverse` | Lemma 2.2 | same |
| `bridge` | Lemma 3.1 | same |
| `transfer` | Lemma 5.1 | same |
| `local-clt` | Corollary 6.1 | same |
| `point-variance` | Proposition 7.1 | same |
| `published-bounds` | Corollary 7.3 | same |
| `fracmom` | Theorem 7.4 | same |
| `fracmom-published` | Corollary 7.5 | same |
| `fracmom-kpz` | Corollary 7.6 | same |

Citations: `KPZ` is Berger et al., *The Critical 2D KPZ Process*, arXiv:2610.31614v1. `BTZ` is arXiv:2608.13359v1. `CSZsing` is arXiv:2504.06128v3. "Open Problem 9" and "Open Problem 10" are in Section 11.2 of the lecture notes of Caravenna, Sun and Zygouras (arXiv:2412.10311v3).

## Version 3.0

Prepared by Claude on 10 December 2026 at Richard Clarke's direction.
- It reorganises the presentation around the comparison theorem.
- It states the inputs from the preprint of Berger et al. (arXiv:2610.31614v1) as hypotheses (K1)-(K5), and names them in each result that uses them.
- It corrects the account of which results of that preprint the proofs use. The preprint's eq. (1.20) is not used. (K1) and (K2), taken from Theorem 1.2 of the preprint with eqs. (1.18)-(1.19) and from its Lemma 5.3, are used, through Lemma 8.1, by the field convergence itself, and not only by the identification with the heat flow.
- It rewords one sentence in the proof of Theorem 1.2 that describes what Lemma 8.1 uses.
- It writes out, in the same proof, the transfer of (K3) from the point-start field to the point-ending field.
- It changes the title, byline and abstract.
- Theorem 1.1 and Proposition 1.2 of earlier versions are now Theorems 1.2 and 1.1. All other result and equation numbers are unchanged.

No mathematical conclusion of any result changed. Version 3.0 was posted only on Project Diderot.

## Version 3.0.1

Prepared by Claude on 10 December 2026. It corrects the byline and the authorship statements of version 3.0, which named Richard Clarke as author. The authors are the AI systems OpenAI Codex and Claude (Anthropic). Richard Clarke directed the research and takes responsibility for its content; he is not an author and wrote none of the mathematics, proofs or text. Nothing else changed.
