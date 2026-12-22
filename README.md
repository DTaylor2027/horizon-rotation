# Horizon rotation and photon-ring periods under four pointwise energy conditions

**Dylan Taylor** · Independent researcher · [ORCID 0009-0002-2407-2482](https://orcid.org/0009-0002-2407-2482)  
Preprint · Version 3 · 22 December 2026

[Read the paper](Horizon-rotation-Taylor-v3.pdf) · [LaTeX source](Horizon-rotation-Taylor-v3.tex) · [Replication data and code](DATA.md) · [BibTeX](CITATION.bib)

## What the paper asks

Does the shortest period of a circular photon orbit have to be at least the proper circumference of the orbit, in units with the speed of light set to one? Could a bound on horizon rotation enforce that inequality?

We construct a family in which the fastest equatorial photon ring has a shorter period, including cases in which the horizon linear velocity falls below one. The period uses the time coordinate normalized at infinity. Neither ratio measures local material motion.

| Result | Where to look |
| --- | --- |
| Statement and domain of the computer-assisted theorem | Sections 2–4 |
| Effective stress, frame choices and energy conditions | Sections 5–7 |
| Orbit localization, sign separation and examples | Sections 8–10 |
| Integer coefficients, replay assumptions and failure outside the range | Sections 11–12 |
| Unique equality parameter and determinant calculation | Appendices A and B |

The stress tensor is defined by the Einstein tensor. The result assumes the correctness of the specified interval calculations. The paper leaves a complete interior, a dynamical theory for the matter and spacetime stability open.

## Revision history

The previous version, [*How fast can a horizon rotate under the dominant energy condition?*](https://airr.science/papers/ARR-2026-469KDX4JZ79DGAMC/versions/v2/), appeared anonymously on AIRR. It exhibited both violations together. This revision uses a different metric family, gives an explicit finite parameter range and isolates the crossing where the horizon velocity equals one while the photon period remains shorter than the orbital circumference.

Version 3 identifies this preprint. The earlier archive assessment applies only to the version it examined.

## Reproduce and cite

Use [the data record](DATA.md) for code, reference outputs and platform assumptions. To build the paper in a working copy with a full TeX Live installation, run the following command twice.

~~~sh
pdflatex -halt-on-error Horizon-rotation-Taylor-v3.tex
~~~

The PDF checksum in SHA256SUMS.txt identifies the distributed bytes. Rebuilding with another TeX installation may change them. Cite this preprint using the release tag v3 and cite the dataset separately using its Dataverse citation. The dataset DOI identifies the replication materials only.

## License

The [manuscript and LaTeX source](LICENSE.md) are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The [replication materials](https://doi.org/10.7910/DVN/JJBAK1) were submitted separately to Harvard Dataverse under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

## Contributions

Dylan Taylor directed the project and coordinated review. OpenAI models contributed to the construction, derivations, code, verification and writing. Claude supplied the coefficients, an initial reduction and the basis of Program II. Claude, Gemini and Grok examined earlier drafts. These checks share dependencies. This is a preprint without independent human peer review.
