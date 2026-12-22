# Non-Noetherianity of the Grothendieck Ring of Non-Degenerate Evolution Algebras (`arXiv:2610.22248`, Question 6, Lean 4)

[![unsolved-science PR #5003](https://img.shields.io/badge/unsolved--science-PR%20%235003-purple)](https://github.com/Okidoki9903/unsolved-science/pull/5003) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542781.svg)](https://doi.org/10.5281/zenodo.25542781)
[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](GrothendieckRingNotNoetherian.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Machine-checked standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) negative resolution of the Noetherianity subquestion of **Question 6 (`q:groth`, The Grothendieck ring)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems*, `arXiv:2610.22248` (October 2026; catalog ID `FORM-20857`).

## Problem Statement (Verbatim from `arXiv:2610.22248`, Question 6)

> Find generators and relations, the Krull dimension and the nilradical of the Grothendieck ring of non-degenerate evolution $k$-algebras, **decide whether it is Noetherian**, and describe all its zero-divisors and its dependence on $k$.

## Main Result

**Answer to the Noetherianity subquestion: NO.**

Over **every** field $K$ (arbitrary characteristic, finite or infinite), the Grothendieck ring $`K_0(\mathsf{Evo}^{\mathrm{nd}}_K)`$ of finite-dimensional non-degenerate evolution $K$-algebras is **not Noetherian**:

1. **Failure of ACC (`grothendieck_ring_not_acc`):** The ideals $`I_k = ([P_3], [P_4], \dots, [P_{k+2}])`$ form an infinite strictly ascending chain $`I_0 \subsetneq I_1 \subsetneq I_2 \subsetneq \cdots`$ in $`K_0(\mathsf{Evo}^{\mathrm{nd}}_K)`$.
2. **Non-finitely-generated augmentation ideal (`kerEps_not_finitely_generated`):** The kernel $`\ker(\varepsilon)`$ of the augmentation homomorphism $`\varepsilon : K_0(\mathsf{Evo}^{\mathrm{nd}}_K) \to \mathbb{Z}`$ counting 1-dimensional direct summands is not finitely generated.
3. **Non-Noetherianity (`grothendieck_ring_not_noetherian`):** $`K_0(\mathsf{Evo}^{\mathrm{nd}}_K)`$ is not a Noetherian ring.

## Proof Overview

1. **Direct Summand Partition Theorem (`direct_summand_partition`):** Every finite-dimensional non-degenerate evolution $K$-algebra $E$ has trivial annihilator. Any algebra isomorphism $A \oplus B \simeq E$ partitions the natural basis of $E$ into two adjacency-closed subsets, yielding Krull–Schmidt invariance of connected-component multiplicities (`countComp_congr`, `countComp_directSum`).
2. **Obstruction Family $`P_d`$ ($d \ge 3$):** Define the $d$-dimensional non-degenerate evolution $K$-algebra $`P_d`$ with natural basis $`u_0, \dots, u_{d-1}`$ and multiplication

   $$
   u_0^2 = u_0 + u_1, \qquad u_k^2 = u_{k+1} \;\; (1 \le k < d - 1), \qquad u_{d-1}^2 = u_0.
   $$

   In $`P_d`$, $uv = 0$ forces $`u_j v_j = 0`$ for every coordinate $j$, so every algebra isomorphism $`A \simeq P_d`$ induces a digraph isomorphism (`algIso_algP_graph_iso`).
3. **Four-Case Digraph Obstruction (`tensorProd_no_algP`):** If $A, B$ are connected with $\dim A \ge 2$ and $\dim B \ge 2$, then no connected component of $A \otimes B$ is isomorphic to $`P_d`$ ($d \ge 3$). Any vertex $`(i_0, j_0)`$ mapping to $0$ in $`P_d`$ must carry self-loops in both $A$ and $B$ and have non-self neighbors $`i_1 \neq i_0`$ in $A$ and $`j_1 \neq j_0`$ in $B$. All four edge-direction combinations contradict the local neighborhood of $0$ in $`P_d`$.
4. **Point Derivations (`phi_mul`):** Lifting the multiplicity of the unit algebra $`I_1`$ gives a ring homomorphism $`\varepsilon : K_0(K) \to \mathbb{Z}`$, and lifting the multiplicity of $`P_d`$ gives an additive point derivation $`\varphi_d : K_0(K) \to \mathbb{Z}`$ at $\varepsilon$:

   $$
   \varphi_d(xy) = \varepsilon(x)\varphi_d(y) + \varphi_d(x)\varepsilon(y), \qquad \varepsilon([P_m]) = 0, \qquad \varphi_d([P_m]) = \delta_{d,m}.
   $$

   Moreover, every $`x \in K_0(K)`$ satisfies $`\varphi_d(x) = 0`$ for all sufficiently large $d$ (`phi_eventually_zero`), immediately yielding both the strictly ascending chain and the non-finite generation of $`\ker(\varepsilon)`$.

## Repository Contents

- [`GrothendieckRingNotNoetherian.lean`](GrothendieckRingNotNoetherian.lean) — Standalone `Init`-only Lean 4 formalization (`v4.36.0`, 4,869 lines, zero external imports, zero custom axioms, zero warnings).
- [`lean-toolchain`](lean-toolchain) — Pins Lean `v4.36.0`.
- [`verify_all.py`](verify_all.py) — Portable stdlib-only verification script (runs live Lean 4 compilation, checks `#print axioms`, audits hygiene, and runs independent combinatorial/finite-field checks).
- [`REPORT.md`](REPORT.md) — Full mathematical and formalization report including novelty audit.
- [`LICENSE`](LICENSE) — MIT License.

## Verification

```bash
lean GrothendieckRingNotNoetherian.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542781](https://doi.org/10.5281/zenodo.25542781)
- **Concept DOI (all versions):** [10.5281/zenodo.25542780](https://doi.org/10.5281/zenodo.25542780)
- **Zenodo Record:** https://zenodo.org/record/25542781
