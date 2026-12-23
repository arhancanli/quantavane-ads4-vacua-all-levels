# Seven non-supersymmetric AdS4 vacua of massive type IIA supergravity are perturbatively stable at every Kaluza-Klein level

**Arhan Canli** (Quantavane). Preprint, version 1.1, December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed.

Massive type IIA supergravity has solutions of the form AdS4 × S⁶ without supersymmetry. Each has infinitely many Kaluza-Klein modes, and a single mode with m²L² < −9/4 (the Breitenlohner-Freedman bound) would make the solution unstable. For the six vacua (a) to (f) below, the levels 0 to 4 had been checked numerically and all higher levels were an expectation. For the seventh, P23715872, only level 0 was known.

**Theorem (computer-assisted).** Given the Kaluza-Klein mass formula of Malek and Samtleben, every scalar mode of the linearised ten-dimensional theory, at every Kaluza-Klein level, satisfies m²L² > −9/4 at each of the vacua (a) to (f) of Table I of [arXiv:2011.06600](https://arxiv.org/abs/2011.06600), and at the vacuum P23715872 of [arXiv:2011.08542](https://arxiv.org/abs/2011.08542), called (g) here.

**New in version 1.1:** the vacuum (g), which has the symmetry U(1). Its proof differs in one place: gauge directions lie inside the sector, so the critical point is located on a slice across them (Section 5.3 of the paper). The results and programs for (a) to (f) are those of version 1.0.

The idea: the masses at all levels are bounded by one matrix of differential operators on the sphere. For each vacuum a lemma reduces all high levels to the positivity of one 1540 × 1540 matrix. The few remaining levels are finite matrices.

## What was known
- Guarino, Malek and Samtleben ([arXiv:2011.06600](https://arxiv.org/abs/2011.06600)) proved stability at every level for the vacuum with G2 symmetry, with a closed formula. For the six vacua (a) to (f) they computed the levels 0 to 4 numerically and expected the rest to be stable. The mass formula is from Malek and Samtleben ([arXiv:2009.03347](https://arxiv.org/abs/2009.03347)).
- Bobev, Fischbacher, Gautason and Pilch ([arXiv:2011.08542](https://arxiv.org/abs/2011.08542)) found (g) and computed its masses at level 0. They name its Kaluza-Klein spectrum as an open question.
- Bagshaw and Dibitetto ([arXiv:2512.24697](https://arxiv.org/abs/2512.24697), Table 3) list (a) and (b) as stable on the whole tower, with reference to 2011.06600.
- We have not found an earlier proof for these seven vacua. The paper says where we searched.

## What is not claimed
- Only small, linear perturbations of the two-derivative theory are treated. Nothing is said about decay by tunnelling, bubbles or branes, or about higher-derivative and string corrections.
- For the related G2 vacuum a decay through a bubble has been proposed on the basis of numerical solutions ([arXiv:2110.08276](https://arxiv.org/abs/2110.08276)). The conjecture of Ooguri and Vafa ([arXiv:1610.01533](https://arxiv.org/abs/1610.01533)) that all such vacua are unstable is not contradicted.
- The vacuum P355983403 of [arXiv:2011.08542](https://arxiv.org/abs/2011.08542) is not covered.
- The mass formula is taken from the literature and not proved again. That our critical points are the printed vacua rests on the agreement of printed digits: coordinates, V and level 0 masses for (a) to (f), V and level 0 masses for (g).

## Programs
| Folder | What it does | Role |
|---|---|---|
| `programs/ball` | ball arithmetic (200 bits, python-flint) and exact integer matrices | main certificate for (a) to (f) |
| `programs/ball22` | the same for (g), in the sector with 22 scalars, with blocks of size up to 16260; also the numerical check for (g) | main certificate for (g) |
| `programs/radii` | double and extended precision with error radii, Cholesky factorisation with Rump's criterion | second proof, assuming IEEE arithmetic and classical matrix routines |
| `programs/check` | evaluates the published mass formula term by term in double precision | numerical check, not a proof |
| `programs/tests` | gauge invariance at the vacua (a) to (f); known spectra on the round S⁷ and at the N = 1 vacuum with G2 symmetry | tests of the formula |

**What "exact integer" means.** Each of the 24 matrices for a vacuum (12 for (g)) is rounded to an integer matrix with a checked error. Then the program writes it, minus a shift, as ΘΘᵀ + R with integer matrices Θ and R, and bounds R. Floating point only guesses Θ. A bad guess can make the program fail, but it cannot make it accept a matrix that is not positive. For the large matrices of (g) the products of integer matrices are computed in double precision, after a check that every partial sum stays below 2^53, so that no rounding occurs.

**What the main program takes as input.** The formula for the operator (Proposition 3), the lemmas of the paper, and, written in as integers, the matrices of E7 on 56 dimensions and the embedding tensor. It checks in integers the linear and the quadratic constraint, the structure constants and the sign changes used for the block form.

**The run for (a) to (f), 24 December 2026.** The folder `results` has the outputs. `ball_*.txt` belong to exactly this file:

    SHA-256 of programs/ball/ball.py     e3068be466db55bee61a9d035dd42971a27c65677eda01e5ab34991632c8d846
    SHA-256 of programs/ball/input.json  dbce13954ee594ee6dc084e4fc9fbb84246e35d20ee199fbb049204224664e81

It accepted (a) to (f) and the G2 vacuum, and refused the control, a vacuum with SO(7) symmetry that has a known tachyon. The outputs `radii_*.txt` and `check_*.txt` are from the same day. After them only comment lines in those programs changed, and the control vacuum was added to the lists in `radii/kk.py` and `radii/prepare.py`. All programs then ran again in the form printed here, in the three workflows of this repository, with the same results. `tests_*.txt` are the outputs of `programs/tests` from these workflows.

**The run for (g), night of 23 to 24 December 2026.** `ball22_*.txt` and `check_g.txt` belong to exactly the files in `programs/ball22`:

    SHA-256 of programs/ball22/ball22.py   e3ddfe73da174478053677f54e2c834c36256ba3974d7d32a8fb5aabe7de68ad
    SHA-256 of programs/ball22/input.json  50c4ebe938feacff97a22af9d0a8713843041e4fa974beacb952f5d1b3b7b9c0

It accepted (g) in 446 seconds, accepted the G2 vacuum, and refused the control. `radii_g.txt` is the output of `programs/radii/cert.py`. After it only comment lines and the lists of vacua in `radii/kk.py` and `radii/prepare.py` changed. These runs were made on public GitHub runners before the files were copied here. Later the same night the workflow `ball22.yml` ran all of them again in the form printed here, with the same results; (g) took 663 seconds there.

**Runs that did not work.** An earlier version of the numerical check did not confirm the result: for (a), (b) and G2 it stopped with an error, and for (c) to (f) it printed "not confirmed", because it applied the lemma before the products of two rotations were brought into a fixed order. For (g) it also printed "not confirmed", for the same reason. The version here does this reordering and confirms all of them. An earlier version of the main program stopped at its first vacuum, because it took the square root of a ball that touches zero. A first version of the test at the N = 1 vacuum failed through an error in the projection to the physical modes. These faults were in the programs, not in the mass formula.

How to run everything: `programs/README.txt`. The four workflows do the same.

## Status
Not peer reviewed, and nobody outside the project has checked it. The proofs have not been formalized in a proof assistant. AI tools were used for assistance in all parts of this work: finding and writing the proof, the programs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
