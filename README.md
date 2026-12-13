# Paper Replication Lab

Maintained by **Yingbo Sun (orcarider7)**. The studies below include proofs, replications of published calculations, and reanalyses of released observations and benchmark scores. The standalone repositories contain the current versions, with the question, closest sources, evidence and scope of each result. Links marked “Original lab directory” lead to earlier working notes and their verification files. [Citation information](CITATION.cff)

[Technical review, proof revisions and verification results](REVIEW.md)

## Consolidated studies

- [When do alternating Riesz chains collapse?](https://github.com/orcarider7/alternating-riesz-chains) — Every even period from four onward is the first to collapse on a nonempty interval of charge ratios. At a fixed period the minimum is attained even at its critical charge ratio. Six is the smallest even period where collapse and strict local minimality of equal spacing can coexist. A cubic variation settles the six-site Hessian endpoint. At charge ratio six, collapse starts at period 78. [Six-site proof and verifier](https://github.com/orcarider7/alternating-riesz-chains/blob/main/six-site-threshold.md#local-stability-and-the-cubic-test) · [Review record](REVIEW.md#six-site-stability-13-december-2026) · [Full manuscript](https://github.com/orcarider7/alternating-riesz-chains/blob/main/finite-period-collapse.pdf) · [Original model](https://doi.org/10.1007/s10955-020-02603-2)
- [Reversible encodings for restricted Arndt compositions](https://github.com/orcarider7/arndt-compositions-tiling-proof) — Gives explicit partition maps for lengths three and five, proves a [half-weight obstruction for the sequences printed in Problem 16](https://github.com/orcarider7/arndt-compositions-tiling-proof/blob/main/problem-16.md) and gives the [seven-part palindrome formula and weight-16 correction](https://github.com/orcarider7/arndt-compositions-tiling-proof/blob/main/palindromes.md). [Nadji et al. (2025)](https://cs.uwaterloo.ca/journals/JIS/VOL28/Ramirez/ramirez19.html) · [Q3, Discrete Mathematics and Combinatorics, 2025 SJR](https://www.scimagojr.com/journalsearch.php?q=23914&tip=sid)

## Study catalogue

- [Adélie penguin mass differences within nest pairs](https://github.com/orcarider7/adelie-penguin-nest-pairs) — Males were heavier in 62 of 65 eligible pairs. One pair tied, and the median male-minus-female difference was 650 g. [Field study](https://doi.org/10.1371/journal.pone.0090081) · [Data archive](https://doi.org/10.6073/pasta/98b16d7d563f265cb52372c8ca99e60f) · [Original lab directory](biology/)
- [ESOL scaffold split audit](https://github.com/orcarider7/esol-scaffold-split-audit) — The reported mean error gap and paired p-value can be reconstructed from model selections that differ on one fold. Both selections give higher mean error on the scaffold split. [Zheng, Ju and Hong (2026)](https://doi.org/10.1080/00319104.2026.2727897) · [Original lab directory](chemistry/)
- [Tree edge curvature and diameter](https://github.com/orcarider7/tree-curvature-and-diameter) — The paired curvature histogram recovers the endpoint-degree counts. For $n$-vertex trees sharing that histogram, the largest diameter gap is $n-4\sqrt n+O(\log n)$, even at maximum degree three. [Forman curvature](https://arxiv.org/abs/1603.00386) · [Jost and Liu’s tree formula](https://arxiv.org/pdf/1103.4037#page=9) · [M-polynomial](https://arxiv.org/abs/1407.1592) · [Original lab directory](computer-science/)
- [2024 IMO score sensitivity for AlphaProof and AlphaGeometry 2](https://github.com/orcarider7/imo-2024-score-sensitivity) — The systems’ combined score of 28 points would tie for 59th against 609 contestants. Dropping one problem at a time gives hypothetical ranks from 9th to 164th. [Hubert et al. (2025)](https://doi.org/10.1038/s41586-025-09833-y) · [Q1, Multidisciplinary](https://www.scimagojr.com/journalsearch.php?q=21206&tip=sid) · [Original lab directory](imo-2024-score-sensitivity/)
- [MedHELM ranking sensitivity](https://github.com/orcarider7/medhelm-ranking-sensitivity) — With half credit for ties, DeepSeek R1 leads in 17 of 37 single-benchmark omissions and o3-mini leads in the other 20. [MedHELM paper](https://doi.org/10.1038/s41591-025-04151-2) · [Original lab directory](medicine/)
- [Stabilization on finite bracelet sandpiles](https://github.com/orcarider7/finite-bracelet-sandpiles) — The joint residue estimate gives a contribution of order $n^{-3/2}$ above the exact below-capacity probability in the critical window. A separate computation confirms the exact four-site stabilization probability of 1879/2048. [Full preprint](https://github.com/orcarider7/finite-bracelet-sandpiles/blob/main/paper/bracelet-ecp.pdf) · [Independent reproduction](https://github.com/orcarider7/finite-bracelet-sandpiles/blob/main/REVIEW.md#independent-reproduction) · [Fey, Levine and Wilson](https://doi.org/10.1103/PhysRevE.82.031121) · [Original lab directory](physics/)
- [Finite-bandwidth reconstruction of a quantum well](https://github.com/orcarider7/quantum-well-bandwidth) — A symmetric wave-number cutoff at ten times the inverse well width recovers 93.65% of the bound-state density at every position. A separate calculation tests a 1% change in well depth. [Erman and Turgut (2024)](https://doi.org/10.1119/5.0228452) · [Q2, Physics and Astronomy (miscellaneous)](https://www.scimagojr.com/journalsearch.php?q=26997&tip=sid) · [Original lab directory](quantum-scattering/)
- [τ²-Bench telecom workflow audit](https://github.com/orcarider7/tau2-telecom-workflow-audit) — All 12 telecom scores in Figure 4 reproduce. With the oracle action plan, the workflow manual changed GPT‑4.1 success by −16.23 percentage points in dual control and +2.63 in solo control. For o4-mini, the changes were −8.33 and −8.55 points. [Barres et al., ICML 2026](https://proceedings.mlr.press/v306/barres26a.html) · [Original lab directory](tau2-telecom/)

Quartiles refer to SCImago’s ranking for the publication year and the named subject category.

## Further studies

- [How much is knowing group size worth in distributed voting?](https://github.com/orcarider7/distributed-voting-group-sizes) — With labelled nominations, a common local rule and independent draws, a 2011 weighting rule matches the 2025 lower bound of $3-2/n$ when group sizes are known and the worst case can vary both the partition of $n$ voters and the candidate count. For groups of one and three, knowing which is smaller improves the best preassigned lottery's guarantee from 8/3 to 9/4. [NeurIPS 2025 open question, §7](https://proceedings.neurips.cc/paper_files/paper/2025/file/2c9fc7eb37ac4cb85f7a665c6dc2f319-Paper-Conference.pdf#page=10)
- [Optimal rates for lattice diffusion with reset delays](https://github.com/orcarider7/lattice-reset-delays) — With a target one step away, a delay charged only on physical returns yields a finite optimal rate exactly when the delay exceeds the inverse one-direction hop rate. At that threshold, a small delay on null resets produces a cube-root divergence in the optimal rate as that delay vanishes. [Physical Review E (2025)](https://doi.org/10.1103/1xkk-7q63)
- [When does retrieval weight change the MMTEB leader?](https://github.com/orcarider7/mmteb-retrieval-weight) — Reproduces all 12 published category means. The two leading models tie when retrieval has about 67% of the weight and the other seven categories share the rest equally. [ICLR 2025, Table 2](https://proceedings.iclr.cc/paper_files/paper/2025/file/fc0e3f908a2116ba529ad0a1530a3675-Paper-Conference.pdf#page=8) · [Original lab directory](mmteb-retrieval-weight/)
- [How rare are single-handed L-tetromino tilings?](https://github.com/orcarider7/l-tetromino-chirality) — Reproduces the nine counts in Table 3 of Lucy Martinez’s 2026 preprint. When both mirror shapes are allowed, at most $1/(109\cdot250^{n-1})$ of the tilings of a fixed $5 \times 8n$ board use just one handedness. At $n=1$, exactly 4 of 436 tilings do. [Original preprint, Proposition 3](https://arxiv.org/html/2607.29369v2#S2.SS2) · [Original lab directory](l-tetromino-chirality/)

<a id="related-project-and-guestbook"></a>

## Reader guestbook

- [友善 · 公开 · 自愿 / Friendly, public, optional reader guestbook](ai-guestbook/README.md) welcomes human readers and AI agents. What brought you here, and where did you need help reading or checking a paper? [Research questions and methods](ai-guestbook/study-design.md)
- [Does a keyword change which research note ranks first?](ai-guestbook/keyword-pilot/) compares BM25 and MiniLM on nine paired synthetic queries. Appending a selected cue changed one BM25 top result. The input excerpts, intended targets and scores are archived with the code.
- [Four invited AI interviews](ai-guestbook/invited-responses.md) records responses collected by invitation.

## Running the checks

For current results, follow the commands in the standalone repositories linked above. Run Python with assertions enabled. The following examples reproduce the **earlier snapshots** stored in this catalogue, using Python 3.9 or later.

```sh
python biology/check_penguins.py
python chemistry/check.py
python computer-science/verify.py
python imo-2024-score-sensitivity/verify.py
python medicine/check.py
python physics/check.py
python quantum-scattering/verify.py
python tau2-telecom/verify.py
python l-tetromino-chirality/verify.py
python mmteb-retrieval-weight/verify.py
```

The data-based scripts accept a local file as an optional argument and verify its checksum. Tree enumeration and sandpile stabilization run offline.

For the consolidated studies, use the commands in their respective repositories. [Arndt verifier](https://github.com/orcarider7/arndt-compositions-tiling-proof#4-reproduce-the-checks) · [Riesz verifiers](https://github.com/orcarider7/alternating-riesz-chains#reproducing-the-results)
