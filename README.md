# Horizon rotation and photon-ring periods under four pointwise energy conditions

**Dylan Taylor** · Independent researcher · [ORCID 0009-0002-2407-2482](https://orcid.org/0009-0002-2407-2482)  
Preprint · **Version 4** · 31 December 2026

[Read the integrated paper](Horizon-rotation-Taylor-v4-integrated.pdf) · [LaTeX source](Horizon-rotation-Taylor-v4-integrated.tex) · [Complete Version 4 replication package](Horizon-rotation-Taylor-v4-integrated-publication-package.zip) · [Version 3 release](https://github.com/DTaylor2027/horizon-rotation/releases/tag/v3)

## What the paper asks

Does the shortest period of a circular photon orbit have to be at least the proper circumference of the orbit, in units with the speed of light set to one? Could a bound on horizon rotation enforce that inequality? The paper considers two distinct stationary, axisymmetric, asymptotically flat metric families with effective Einstein stress satisfying four pointwise energy conditions. Neither ratio measures local material motion.

| Part | Contribution |
| --- | --- |
| I — Finite-amplitude sign separation | Preserves Version 3's explicit parameter range and period violation even at and below unit horizon velocity, conditional on the stated interval calculations. |
| II — Exact angular certificates and analytic transfer | Refines Version 2 with exact rational profiles, positive dual bounds, restricted degree-six optimality, and a sharp uniform local mixed-flux threshold. |
| II — Formal verification | A companion Lean 4 project verifies finite angular and local tensor-cone inequalities, not the full spacetime theorem. |

The two families use different metric definitions and parameter hierarchies. The stronger leading-order coefficient in Part II is relative to Version 2; it does not enlarge Part I's finite parameter range. The effective stress tensor is defined by the Einstein tensor. The construction supplies neither a dynamical matter model nor an interior completion or stability theorem.

## Reproduce and cite

The [Version 4 package](Horizon-rotation-Taylor-v4-integrated-publication-package.zip) includes the manuscript, source, exact and symbolic checks, Lean sources with pinned dependencies and successful build and axiom-audit logs, checksums, and preserved Version 3 originals. The Part II default Python checks reproduced byte-exact outputs in the integrated package. The earlier complete Part II suite and Lean build were successful; the full Version 3 interval sweeps were not repeated in this editorial integration. See Part I, Section 12 and [Version 3's separate replication record](DATA.md) for its programs and assumptions. The dataset DOI [10.7910/DVN/JJBAK1](https://doi.org/10.7910/DVN/JJBAK1) identifies the Version 3 replication materials, not the Version 4 paper.

Build the integrated source by running twice:

~~~sh
pdflatex -halt-on-error Horizon-rotation-Taylor-v4-integrated.tex
~~~

SHA-256 checksums of the distributed Version 4 files:

~~~text
208f1b195011558079f4bcf1cd0f1b76e500555222899a4f75ba53320ad50c83  Horizon-rotation-Taylor-v4-integrated.pdf
2c0ac50e83c616026338ae85eb6701144822660c28707eaab1a79d145db3b37f  Horizon-rotation-Taylor-v4-integrated.tex
25092b63b7c8e2a88f4d25653671818797a9e77a1f6d1253ce06989af155d076  Horizon-rotation-Taylor-v4-integrated-publication-package.zip
~~~

The original SHA256SUMS.txt applies to Version 3. Rebuilding with another TeX installation may change PDF bytes. Cite the Version 4 release of the preprint; cite the Version 3 dataset separately when using its replication materials.

## Revision history

- **Version 4 (31 December 2026):** integrates the published Version 3 finite-amplitude family and the refined Version 2 analytic family in one self-contained manuscript with scoped verification records.
- **[Version 3](https://github.com/DTaylor2027/horizon-rotation/releases/tag/v3) (22 December 2026):** introduced a different family and isolated the crossing where horizon linear velocity equals one while the photon period remains shorter than its circumference.
- **[Version 2](https://airr.science/papers/ARR-2026-469KDX4JZ79DGAMC/versions/v2/):** earlier anonymous preprint, *How fast can a horizon rotate under the dominant energy condition?*, exhibiting both violations together. The earlier archive assessment applies only to the version examined.

## License and contributions

The [manuscript and LaTeX source](LICENSE.md) remain under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The historical Version 3 replication materials were submitted separately to Harvard Dataverse under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Dylan Taylor directed the project and coordinated review. OpenAI models contributed to construction, derivations, code, verification, formalization and writing. Claude, Gemini and Grok contributed to and reviewed aspects of the work as disclosed in the manuscript's research record. These checks share dependencies. Neither AI-assisted review nor partial Lean verification constitutes independent human peer review of the entire geometric theorem.
