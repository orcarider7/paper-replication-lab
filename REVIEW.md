# December 2026 technical review

## All even periods, 14 December 2026

The [Riesz preprint, §§6.3–6.4](https://github.com/orcarider7/alternating-riesz-chains/blob/v0.5.0/finite-period-collapse.pdf#page=10) extends the earlier six-site calculation. For each even period $N\ge6$, there is an open interval of ratios with collapse and strict local minimality at equal spacing modulo translations. At the upper endpoint equal spacing is a saddle. The mechanisms and the scopes of the AI checks are recorded below. These checks include contributions to the proofs and do not constitute journal peer review.

- **Astra** (Codex) developed the phase-averaged second harmonic correction, derived the negative quartic factorization and checked it directly against periodized pair derivatives at several periods including eight. It also checked the separate cotangent construction and the nineteen rational cases.
- **Gemini** (Google, automatic model selection) examined an anonymized summary of both arguments. It questioned the eight-site resonance, the sign of the mixed term and which period determines the charge in the auxiliary grid. The follow-up distinguished the continuous phase average from a sublattice sum, checked the sign by integrating $\cos^2\psi\cos(2\psi)$ to obtain an average of $1/4$, and kept the charge tied to $N$ throughout. Gemini withdrew those objections. It did not execute the scripts or review the complete manuscript.
- **Terra** (Codex) computed the fourth coefficient from all unordered pairs of the periodized kernel at $N=8,10,12,16,20,44$ with high precision. It checked the finite blocks by rational arithmetic and verified that the deleted heavy and light sites have different weights after division by $m$.
- **Sol** (Codex) developed the construction using $R=N+8$ with eight deletions, checked the nineteen finite periods and independently verified the factors in the averaged pair expansion. A final reading checked the reduction without radicals and the distinction between an open subinterval and the full set of first-collapse ratios.

The [exact script](https://github.com/orcarider7/alternating-riesz-chains/blob/v0.5.0/check_all_periods.py) matches all 27 coefficients of the polynomial identity. The largest open energy among the nineteen rational blocks is $-95807/218700$. At the first large period, $N=44$, the deletion bound has margin $701/676$. The [independent floating-point script](https://github.com/orcarider7/alternating-riesz-chains/blob/v0.5.0/check_phase_average.py) evaluates every pair at five phases for six selected periods. The phase-averaged fourth coefficient at eight sites, divided by $2\pi^6$ at unit spacing, is approximately $-0.000140514317558$. The [literature comparison](https://github.com/orcarider7/alternating-riesz-chains/blob/v0.5.0/PRIOR-ART.md#all-even-periods-14-december-2026) explains the limits of the priority search.

## Six-site stability, 13 December 2026

The [revised Riesz preprint, §§6.1–6.2](https://github.com/orcarider7/alternating-riesz-chains/blob/v0.4.0/finite-period-collapse.pdf#page=9) adds two claims. Six is the smallest even cell population allowing collapse with a strictly locally minimizing equally spaced state, modulo translations. At the six-site Hessian threshold a nonzero third derivative makes equal spacing a saddle. The [earlier draft](https://github.com/orcarider7/alternating-riesz-chains/blob/75d98bf/finite-period-collapse.tex) already contained the underlying block and Hessian tests.

- **Astra** checked the five-site witness and the exclusions at smaller periods, then tested full coordinate Hessians at two, four, six and eight sites. At the critical ratio the six-site Hessian had three numerical zero modes including translation. Small displacements of opposite signs along the proposed direction gave opposite energy changes.
- **Gemini** (Google, automatic model selection) reviewed an anonymized mathematical summary, taking the earlier block and Hessian criteria as inputs. It checked the pair normalization, cubic calculation and sign estimate. It recommended stating monotonicity and the intersection of the two strict inequalities explicitly. It did not review the entire manuscript or run the code.
- **Terra** ran the exact checker, compared the packaged copy and checked both cyclic cubic sums on 30 rational test cases. It also checked monotonicity of the Hessian bound for even periods from 4 to 100 and flagged the old repository snapshot, which lacked the new script.
- **Sol** recomputed the Hessian normalization and cubic sums directly from the 15 unordered pairs and checked the two sides numerically. For displacements of magnitude $10^{-9}$ the energy differences divided by the absolute displacement cubed were approximately $+24.452899832$ and $-24.452899754$. Sol flagged a notation conflict and traced the potential to deformed Calogero–Moser–Sutherland operators.

The revision states the smallest-period quantifier explicitly, explains why the coexistence interval is open, and reserves $\mu_2$ for the six-site collapse ratio and $m_{\rm H}$ for its local threshold. The [pinned checker](https://github.com/orcarider7/alternating-riesz-chains/blob/a9385bce92ffab0798ab836f1983ef2ab28d41fa/check_six_site_endpoint.py) certifies the derivative signs in exact arithmetic. The [literature comparison](https://github.com/orcarider7/alternating-riesz-chains/blob/v0.4.0/PRIOR-ART.md#six-site-comparison-13-december-2026) credits the earlier potential and Gaussian stability examples.

These are AI-assisted technical checks of the six-site arguments. They do not establish literature priority or constitute journal peer review. The cubic calculation addresses the six-site threshold only.

## Second round, 13 December 2026

The second round changed the mathematical claims in three studies. The original numerical inputs stayed fixed. This record distinguishes derivations, objections and executable checks. None of these model reviews establishes historical priority or constitutes journal peer review.

### What changed

- **[Riesz chains](https://github.com/orcarider7/alternating-riesz-chains/blob/main/finite-period-collapse.pdf#page=5).** The earlier proof established a finite infimum at the threshold. The new §4.4 proves attainment. For six or more sites, the only collision with potentially bounded energy leaves one light particle outside a heavy-ended cluster. Opening a zero-energy block about its charge centroid lowers the energy below the best collision limit. Four sites require the separate midpoint argument.
- **[Tree diameter](https://github.com/orcarider7/tree-curvature-and-diameter#how-large-can-the-gap-be).** The earlier construction gave an unbounded gap. A leaf-count bound after pruning and two trees with a common degree-pair table now give the first two asymptotic terms of the maximum gap. The coefficient of the square-root term is four. The smaller-order remainder is still undetermined.
- **[L-tetrominoes](https://github.com/orcarider7/l-tetromino-chirality#counting-by-the-first-clear-seam).** Counting first blocks of widths 8, 16 and 24 improves the geometric factor in the upper bound from 1/109 to 1/250 after the first block. The right boundary guarantees a unique first cut. The proof uses a lower bound from the first three nonnegative terms of the full convolution.
- **Other clarifications.** The [Arndt note](https://github.com/orcarider7/arndt-compositions-tiling-proof/blob/main/problem-16.md) separates two adjacent partition identities from the question's printed walk sequences. The [voting note](https://github.com/orcarider7/distributed-voting-group-sizes) spells out the information and independence assumptions. The [bracelet example](https://github.com/orcarider7/finite-bracelet-sandpiles) shows why an exponentially small joint error can coexist with a deterministic conditional residue.

### What the models checked

**Sol** developed the critical-period argument and checked the arithmetic of the Fourier and charge certificates. It also examined the bracelet local limit and rare event, the tree bounds, the Arndt substitutions and the two tiling inductions.

**Astra** proposed the first-clear-seam bound, the two partition maps and an initial family of trees with a gap asymptotic to the order. It checked the subsequent two-term estimate, signed-moment inequality, endpoint argument, voting assumptions and bracelet example. The stronger tree proof uses the degree-two neighbors of leaves to control both trees.

**Terra** challenged positivity of the signed second moment and the inference from three block counts. For a strictly alternating heavy-ended block, assigning each negative-coordinate light to its left neighbor and each remaining light to its right neighbor is injective and strictly increases absolute distance. The tiling argument now exhibits the first-cut partition explicitly. Terra checked both resolutions, the final tree and tiling implementations, and the data checks below.

**Gemini** reviewed supplied arguments and constraints in automatic mode. It questioned pair normalization, cluster estimates, the pruning step and the direction of the truncated convolution. The recheck used ordered pairs including nonzero self-images, concavity at a fixed shape, the distinct outward neighbors, and the original length-one terminal edges. Its proposed objections to the pairing, tree estimate and convolution did not persist under these definitions. It recommended negative tests. It did not inspect the full source trees or execute code.

### Reproduction checks

The verification run covered all fourteen standalone studies and the separate retrieval pilot. It included the official IMO table, the 16 pinned telecom inputs, the ESOL archive, the MedHELM score table, the penguin data, and the frozen MiniLM run compared with the archived JSON. The independent bracelet program also ran. Tree construction checks cover every order from 16 to 512 and four larger examples. Tests of the six-site expansion supplement the analytic proof.

Seven scripts now check reported outcomes directly. In local negative tests, changing one expected result in an in-memory copy of each script triggered the corresponding error. The probes covered the penguin median, the fixed-SVR range, an IMO rank row, a MedHELM head-to-head count, the MMTEB crossover, a telecom omission count and BM25 hits. The data files were unchanged. These tests detect drift in the selected calculations. They cannot establish whether the original study design supports a broader inference.

## First round

The revision clarifies the research question, closest prior work and contribution of the 14 standalone studies and the keyword retrieval pilot. The mathematical statements and frozen numerical inputs were preserved. The Riesz and bracelet preprint PDFs were compiled from the revised sources. The [catalogue](README.md) links the current notes and their verification commands.

## Review and changes

- **Astra** checked literature attribution and claim scope. The bracelet text now states the density range for its joint bound and derives the empty-start occupancy limit directly, since the cited Ehrenfest limit assumes an interior starting proportion. Further edits clarify the Arndt half-weight convention, the ESOL model-selection inputs and the time variable in the lattice-resetting note.
- **Sol** checked the Riesz finite-block reduction, the bracelet joint estimate and local limit, the voting lottery, the resetting threshold and MMTEB's weighting path. The catalogue now identifies the hypotheses of the principal results and the exact below-capacity probability used in the bracelet correction.
- **Terra** checked the scope of claims based on public observations and benchmark data, the preservation of archived inputs, and the published file targets. The tiling note states its review status and the Riesz source and PDF are available together.
- **Gemini** examined public excerpts, selected source snippets and follow-up clarifications. It checked whether definitions and denominators let a reader distinguish the stated results from broader claims. Its suggestions led to clearer voting, ESOL, tree curvature and keyword-pilot methods and to naming the Riesz witness as an open block. Bibliographic identities were checked against publisher records. Gemini did not run the code.

These are AI technical checks. Formal journal peer review has not been completed for these studies. Each repository identifies its data, scope and verification commands. The keyword pilot was rerun against the archived scores, including its fixed MiniLM checkpoint.
