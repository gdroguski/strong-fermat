# The Strong Fermat Equation via Cyclic Heights and Two Jacobians

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25251517-007ec6)](https://doi.org/10.5281/zenodo.25251517) [![ORCID](https://img.shields.io/badge/ORCID-0009--0005--8544--3373-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-8544-3373) [![Palomar Registry](https://data.palomar-registry.org/badges/PALOMAR-2026-12-21-000053.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-21-000053&version=1)

**Author:** Grzegorz Roguski ([ORCID `0009-0005-8544-3373`](https://orcid.org/0009-0005-8544-3373) · `g.d.roguski@gmail.com`)\
**Paper:** [`paper/strong_fermat.pdf`](paper/strong_fermat.pdf) ([LaTeX source](paper/strong_fermat.tex)) · [Release v2.0.0](https://github.com/gdroguski/strong-fermat/releases/tag/v2.0.0) · [Zenodo PDF edition](https://doi.org/10.5281/zenodo.25479200)\
**Lean 4 proof** · [All primes $p > 3$](lean-complete/) · [Palomar Registry](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-21-000053&version=1) · [Verification report](https://github.com/gdroguski/strong-fermat/releases/download/v2.0.0/verification-v2.0.0.txt)

---

## Overview

**Version 2.0.0 includes a Lean proof for every prime $p>3$.** The [two formal statements](lean-complete/Challenge.lean) cover the homogeneous polynomial and the original cyclotomic ideal problem. Both are proved in [AllPrimes.lean](lean-complete/AllPrimes.lean). Neither takes a height inequality, a geometric result or a small-prime exclusion as a separate hypothesis.

Let $p>3$ be prime, let $u,v$ be coprime signed integers, let $z$ be an integer and let $e$ be any nonnegative integer. If

$$
\Phi_p(u,-v)=\sum_{i=0}^{p-1}u^i(-v)^{p-1-i}=p^e z^p,
$$

then $z=1$ and the possibilities are exactly the following.

| Exponent | Ordered pairs |
|---|---|
| $e=0$ | $(1,0),(-1,0),(0,1),(0,-1),(1,1),(-1,-1)$ |
| $e=1$ | $(1,-1),(-1,1)$ |

The sum also handles $u=-v$, where the quotient representation would have a zero denominator. If $\zeta$ is a primitive $p$th root of unity, the ideal identity

$$
(u+v\zeta)=(1-\zeta)^e\mathfrak a^p
$$

in the cyclotomic integer ring forces the same pairs and exponents for any integral ideal $\mathfrak a$. This is the formulation of [Gras and Quême, Conjecture 2.4](https://doi.org/10.5802/pmb.a-146). The [norm transfer](lean-complete/NormTransfer.lean) requires no principality assumption on $\mathfrak a$.

[Bartolomé and Mihăilescu](https://arxiv.org/abs/2108.08572v4) previously announced this conclusion. The proof here is independent of their splitting argument. The fifth case has earlier proofs by [Terjanian](https://doi.org/10.5802/aif.1096) and [Halberstadt and Kraus](https://doi.org/10.1112/S0024610703005106).

## Two proofs and their scope

| Primes | Written argument in §§2–7 | Lean proof in §8 |
|---|---|---|
| $p\ge 11$ | A sixth-root construction and the single-point interval estimate, with five congruence checks at eleven | [Proved spectral input and arithmetic](lean-complete/HeightResolved.lean), with finite certificates at eleven and thirteen |
| $p=7$ | Cyclotomic descent and a Jacobian rank argument | [Height below $2^{20}$ and three auxiliary primes](lean-complete/Seven.lean) |
| $p=5$ | Cyclotomic descent and a Jacobian rank argument | [Height below $2^{123}$ and three binary forms](lean-complete/FifthCertificate.md) |

The Lean proof uses the [spectral theorem](https://github.com/openai/math/blob/d8a83e95f2784780115951f4e26343f0de305676/lean/OAI/NumberTheory/Beal/SpectralBound/Inequality.lean) at all primes. It checks all 1,346 certificate rows at five using kernel reduction. The geometric proof in §§5–7 remains a separate written argument.

For coprime $0 \lt \lvert y\rvert \lt \lvert x\rvert$ and $n\ge11$, let $R_n$ be the product of primes occurring to orders one through five in $x^n-y^n$. The [formal prime-product bound](lean-complete/HeightResolved.lean) is

$$
\log R_n \ge \frac{98n}{625}\log\lvert x\rvert-\frac85\log2-3.4332 .
$$

Corollary 3.1 gives the sharper loss $1.14$ under the paper's cited interval inequality. The proof of the classification in Lean needs only the bound with $3.4332$.

## Verification of the complete proof

[Palomar entry PALOMAR-2026-12-21-000053](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-21-000053&version=1) records both the polynomial classification and the cyclotomic ideal implication at [commit `bf35934`](https://github.com/gdroguski/strong-fermat/tree/bf35934730311cd8d5367529856009d4c2e6b82d). In the [verification run](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50711145656), Comparator checked the two statements against their proofs. Lean, `con-ron` and `nanoda` accepted the solution. See also the [repository preflight](https://github.com/gdroguski/strong-fermat/actions/runs/50692677853).

## Reproduce the result

Use [Elan](https://github.com/leanprover/elan), Python 3.10 or later and Git.

~~~sh
cd lean-complete
lake exe cache get
bash verify.sh
~~~

For an overview start with [the proof guide](lean-complete/README.md), [the theorem types](lean-complete/statements.txt) and [the axiom reports](lean-complete/theorem-checks.txt). The proof modules depend only on `propext`, `Classical.choice` and `Quot.sound`. The two statement-only placeholders in the separate Comparator challenge are excluded from the proof imports.

## Earlier verification

- [lean-standalone](lean-standalone/) contains the original conditional reductions and the finite exclusion at eleven and thirteen. [Palomar entry 162, version 1](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000162&version=1) and [the corresponding verification run](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50036619285) cover those four statements.
- [lean-openai](lean-openai/) contains the earlier bridge from the formal spectral statement. The complete project imports a proof of that statement.
- [verification](verification/) reproduces the manuscript's original finite calculations. The new fifth-power certificates are in [lean-complete/certificates](lean-complete/certificates/).

## Citation and provenance

For v2.0.0, cite the [Zenodo PDF edition](https://doi.org/10.5281/zenodo.25479200) or the [original source archive](https://doi.org/10.5281/zenodo.25466239). The [concept DOI](https://doi.org/10.5281/zenodo.25251517) resolves to the latest version. The [v1.0.1 archive](https://doi.org/10.5281/zenodo.25251711) preserves the earlier conditional development.

The project is licensed under [Apache 2.0](LICENSE). The [upstream license](lean-complete/inputs/upstream/LICENSE), [source provenance](lean-complete/provenance.py) and [compatibility changes](lean-complete/compatibility.patch) accompany the OpenAI source modules. Grzegorz Roguski directed the project. OpenAI Codex and Google Gemini contributed substantially to mathematical exploration, writing and review. Codex developed the alternative small-prime proofs and additional formalization. See [formalization.yaml](lean-complete/formalization.yaml) for details. Independent specialist review is welcome.
