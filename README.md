# Six non-supersymmetric AdS4 vacua of massive type IIA supergravity are perturbatively stable at every Kaluza-Klein level

**Arhan Canli** (Quantavane). Preprint, version 1.0, December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed.

Massive type IIA supergravity has solutions of the form AdS4 × S⁶ without supersymmetry. Each has infinitely many Kaluza-Klein modes, and a single mode with m²L² < −9/4 (the Breitenlohner-Freedman bound) would make the solution unstable. The levels 0 to 4 of the six vacua below had been checked numerically. All higher levels were an expectation.

**Theorem (computer-assisted).** Given the Kaluza-Klein mass formula of Malek and Samtleben, every scalar mode of the linearised ten-dimensional theory, at every Kaluza-Klein level, satisfies m²L² > −9/4 at each of the vacua (a) to (f) of Table I of [arXiv:2011.06600](https://arxiv.org/abs/2011.06600).

The idea: the masses at all levels are bounded by one matrix of differential operators on the sphere. A lemma reduces all high levels to the positivity of one 1540 × 1540 matrix. The few remaining levels are finite matrices.

## What was known
- Guarino, Malek and Samtleben ([arXiv:2011.06600](https://arxiv.org/abs/2011.06600)) proved stability at every level for the vacuum with G2 symmetry, with a closed formula. For the six vacua (a) to (f) they computed the levels 0 to 4 numerically and expected the rest to be stable. The mass formula is from Malek and Samtleben ([arXiv:2009.03347](https://arxiv.org/abs/2009.03347)).
- Bagshaw and Dibitetto ([arXiv:2512.24697](https://arxiv.org/abs/2512.24697), Table 3) list (a) and (b) as stable on the whole tower, with reference to 2011.06600.
- We have not found an earlier proof for these six vacua. The paper says where we searched.

## What is not claimed
- Only small, linear perturbations of the two-derivative theory are treated. Nothing is said about decay by tunnelling, bubbles or branes, or about higher-derivative and string corrections.
- For the related G2 vacuum a decay through a bubble has been proposed on the basis of numerical solutions ([arXiv:2110.08276](https://arxiv.org/abs/2110.08276)). The conjecture of Ooguri and Vafa ([arXiv:1610.01533](https://arxiv.org/abs/1610.01533)) that all such vacua are unstable is not contradicted.
- The two further vacua P23715872 and P355983403 of [arXiv:2011.08542](https://arxiv.org/abs/2011.08542) are not covered.
- The mass formula is taken from the literature and not proved again. That our six critical points are the printed vacua rests on the agreement of all printed digits.

## Programs
| Folder | What it does | Role |
|---|---|---|
| `programs/ball` | ball arithmetic (200 bits, python-flint) and exact integer matrices | main certificate |
| `programs/radii` | double and extended precision with error radii, Cholesky factorisation with Rump's criterion | second proof, assuming IEEE arithmetic and classical matrix routines |
| `programs/check` | evaluates the published mass formula term by term in double precision | numerical check, not a proof |
| `programs/tests` | gauge invariance at the six vacua; known spectra on the round S⁷ and at the N = 1 vacuum with G2 symmetry | tests of the formula |

**What "exact integer" means.** Each of the 24 matrices for a vacuum is rounded to an integer matrix with a checked error. Then the program writes it, minus a shift, as ΘΘᵀ + R with integer matrices Θ and R, and bounds R. Floating point only guesses Θ. A bad guess can make the program fail, but it cannot make it accept a matrix that is not positive.

**What the main program takes as input.** The formula for the operator (Proposition 3), the lemmas of the paper, and, written in as integers, the matrices of E7 on 56 dimensions and the embedding tensor. It checks in integers the linear and the quadratic constraint, the structure constants and the sign changes used for the block form.

**The run of 24 December 2026.** The folder `results` has the outputs. `ball_*.txt` belong to exactly this file:

    SHA-256 of programs/ball/ball.py     e3068be466db55bee61a9d035dd42971a27c65677eda01e5ab34991632c8d846
    SHA-256 of programs/ball/input.json  dbce13954ee594ee6dc084e4fc9fbb84246e35d20ee199fbb049204224664e81

It accepted (a) to (f) and the G2 vacuum, and refused the control, a vacuum with SO(7) symmetry that has a known tachyon. The outputs `radii_*.txt` and `check_*.txt` are from the same day. After them only comment lines in those programs changed, and the control vacuum was added to the lists in `radii/kk.py` and `radii/prepare.py`. All programs then ran again in the form printed here, in the three workflows of this repository, with the same results. `tests_*.txt` are the outputs of `programs/tests` from these workflows.

**Runs that did not work.** An earlier version of the numerical check did not confirm the result: for (a), (b) and G2 it stopped with an error, and for (c) to (f) it printed "not confirmed", because it applied the lemma before the products of two rotations were brought into a fixed order. The version here does this reordering and confirms all of them. An earlier version of the main program stopped at its first vacuum, because it took the square root of a ball that touches zero. A first version of the test at the N = 1 vacuum failed through an error in the projection to the physical modes. These faults were in the programs, not in the mass formula.

How to run everything: `programs/README.txt`. The three workflows do the same.

## Status
Not peer reviewed, and nobody outside the project has checked it. The proofs have not been formalized in a proof assistant. AI tools were used for assistance in all parts of this work: finding and writing the proof, the programs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
