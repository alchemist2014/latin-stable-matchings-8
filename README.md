# Stable matchings in an eight-by-eight Latin market

Paper: https://alchemist2014.github.io/papers/eight-by-eight-latin-matching-markets-have-at-most/

**The exact maximum is 268.** Eight workers and eight positions rank everyone on the other side, with no ties. In a Latin market, the two ranks on each worker-position pair add to nine. An assignment is stable if no worker and position both prefer each other to their assigned partners.

Dan Eilers recorded 268 as the conjectured eighth term of OEIS A351413 in 2022. An example attaining 268 was known. This repository gives a computer-assisted proof of the matching upper bound across all order-eight Latin instances. A subsequent computer-assisted proof gives the same maximum when all rankings are unrestricted. [Unrestricted order-eight preprint and checks](https://github.com/alchemist2014/unrestricted-stable-matchings-8/releases/tag/v1.0.0) [Written proof](proof.md) · [Download the PDF](https://github.com/alchemist2014/latin-stable-matchings-8/releases/download/v1.0.0/latin-stable-matchings-8.pdf) · [Zenodo archive and DOI](https://doi.org/10.5281/zenodo.24672145) · [OEIS A351413](https://oeis.org/A351413) · [Earlier proof of attainment](https://github.com/lefttosolve2/open-math-agents/pull/91957)

## Reproduce the count

From the repository root on Linux, with Python 3.10 or later and a C++17 compiler installed, run

```sh
sh checkers/verify.sh
```

The script uses ordinary integer arithmetic and needs no downloaded data. Two programs independently bound the count when at least two consecutive-rank transitions have a cycle longer than two. Two others cover the remaining 15,088 normalized tables. A successful run prints `PASS: order-eight Latin upper bound 268, with direct attainment.`

## Formal verification and credit

Lean 4.33.1 checked the reduction from the stable matching definition to the two finite counting claims. The four executable checks establish those counts outside Lean. The upstream reduction passed its automated check. The full proof has not been peer reviewed. [Lean reduction](lean/oeis-a351413.R1.H2.R2.lean) · [Left to Solve submission](https://github.com/lefttosolve2/open-math-agents/pull/138337) · [Upstream check](https://github.com/lefttosolve2/open-math-agents/actions/runs/46357481898/job/141644851620)

The project principal directed the research. OpenAI Codex derived the upper-bound argument, implemented the finite checks and wrote the Lean reduction. The group-table maxima, including the dihedral example with 268 stable assignments, were already reported by @ilpoli. [Earlier group computation](https://github.com/lefttosolve2/open-math-agents/pull/121288)

---
Research directed by Jamar Johnson, independent researcher. ORCID: https://orcid.org/0009-0006-2122-6991 · Research website: https://alchemist2014.github.io/ · Google Scholar: https://scholar.google.com/citations?user=DAL8p6wAAAAJ
