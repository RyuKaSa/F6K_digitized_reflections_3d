# Verification

Three separate levels. A higher level does not replace a lower level.

## Level 1: Lean kernel

- **Status:** passed, 2026-12-20.
- **Command:** `lean proof/Proof.lean` with Lean 4.29.0 (arm64 macOS), core library only. Wall time 54 s on an Apple Silicon Mac.
- **Output:** `classification`, `listed_is_own_inverse` and `bijective_1_4_5` depend only on `propext`, `Classical.choice` and `Quot.sound`, the three standard axioms of Lean. `not_injective_4_5_9` depends on no axioms: it is checked by computation only, independently of `classification`.
- **Search of the file:** no `sorry`, `admit`, `axiom`, `native_decide`, `implemented_by`, `extern` or `unsafe`. The file uses `decide` 336 times, for small numeric facts and the finite check for c < 64. `decide` is checked by the kernel, unlike `native_decide`.
- **Size:** 3822 lines, most of it polynomial certificates found by linear programming. Lean checks each one.

## Level 2: statement fidelity (Claude, AI review)

- **Status:** the definitions are faithful. The proved list is **not** the list of the conjecture. 2026-12-20.
- **Compared with:** S. Breuils, Y. Kenmochi, E. Andres, A. Sugimoto, *Conjecture on characterisation of bijective 3D digitized reflections and rotations*, DGMM 2022 ([HAL hal-03764839v1](https://hal.science/hal-03764839)), Definitions 1, 3 and 4, Propositions 2-5 and Conjecture 2.

### Definitions: match
- Reflection: Lean `reflect` computes p − 2 (m·p / m·m) m, which is U_m of Definition 1.
- Rounding: Lean `nearest p q = (2p + q) / (2q)` with Lean's floor division for q > 0. This is ⌊p/q + 1/2⌋, the digitization operator D of Definition 3. The `rfl` test `reflect ⟨1,2,3⟩ ⟨5,0,0⟩ = ⟨4,-1,-2⟩` (exact image (4.29, −1.43, −2.14)) confirms rounding of negative values.
- Digitized reflection: Lean `reflect m` is R_m = D ∘ U_m of Definition 4, on ℤ³.
- Bijective: Lean uses `Function.Injective ∧ Function.Surjective`.
- Normal vectors: Lean takes all nonzero integer vectors. A rational m gives the same map as an integer multiple (paper, after Definition 1). Irrational m is the separate Conjecture 1 of the paper and is not covered.

### The list: does not match Conjecture 2
Conjecture 2: R_m is bijective iff m is one of the vectors of Propositions 3, 4 and 5, or their images under the octahedral symmetry (signs and order of coordinates). Up to symmetry, sorted, the paper's list is:
- (0, k, k+1) and (0, 1, 2k+1) (Propositions 3, 4),
- (k, k+1, 2k+1) and (1, 2k+1, 2k+2) for k ≥ 1 (Proposition 5; its other two families are the same up to order).

The Lean list is (0, k, k+1), (0, 1, 2k+1), (1, k, k+1), (1, 1, 1), (2, 3, 5), (3, 4, 7).

Differences, with independent checks (Python, exact integer arithmetic, not using the Lean file). π3 is the plane z = x + y (paper, PDF p. 8), and Δ = {x ≥ 0, y ≥ 0, z ≥ x + y}.

- **Proposition 5 fails in both directions inside π3 ∩ Δ.**
  - *Listed but not bijective:* (k, k+1, 2k+1) for k ≥ 4. Example (4, 5, 9): the voxels (−2, 0, −1) and (−2, −1, −1) both go to (−1, 1, 2). The exact images are (−0.885, 1.393, 1.508) and (−0.557, 0.803, 2.246). (5, 6, 11) also has a collision. In this family only k = 1, 2, 3 ((1,2,3), (2,3,5), (3,4,7)) are bijective.
  - *Bijective but not listed:* the family (1, 2k, 2k+1) for all k ≥ 2: (1, 4, 5), (1, 6, 7), (1, 8, 9), … These vectors lie in π3 ∩ Δ. Proposition 5 lists only (1, 2k+1, 2k+2) (odd middle coordinate) and (1, 2, 3). Lean proves that every (1, k, k+1) is bijective. Numerically, (1, 4, 5) and (1, 6, 7) show no collision in the box [−12, 12]³, and the map is its own inverse there.
- **Boundary case:** read literally, Proposition 5 (k ∈ N*) does not list (1, 1, 2). Its families 2 and 4 give (1, 1, 2) at k = 0. No octahedral symmetry maps it to a vector of Propositions 3 or 4, because those vectors have a zero coordinate. Lean proves (1, 1, 2) bijective. This is probably a range slip.
- **Outside Δ:** (1, 1, 1) is bijective (Lean, and numerically as above). The paper's domain Δ is not a fundamental domain of the octahedral symmetry: no symmetric image of (1, 1, 1) lies in Δ. This explains why (1, 1, 1) is missing from the paper's list. It is the only vector of the Lean list that Δ explains.

### The proof of Proposition 5 and the 2D condition

- The proof of Proposition 5 (PDF p. 10) appears to reduce the 3D condition to the 2D condition I2 (eq. (9) with d = 2) by orthogonal projection of m = (a, b, a+b) onto (a, b). This reduction fails in both directions:
  - (4, 5) is bijective in 2D (Proposition 2: a = k, b = k+1), but (4, 5, 9) is not bijective in 3D (collision above; Lean `not_injective_4_5_9`).
  - (1, 4) is not bijective in 2D: (−4, −4) and (−4, −3) both go to (−2, 5). Checked with integer arithmetic: for m = (1, 4), m·m = 17, and the exact images are (−28/17, 92/17) ≈ (−1.647, 5.412) and (−36/17, 77/17) ≈ (−2.118, 4.529). But (1, 4, 5) is bijective in 3D (Lean `bijective_1_4_5`).
- The list of Proposition 5 is exactly the 2D list (k, k+1), (1, 2k+1) (and the same with the coordinates exchanged) lifted by (a, b) → (a, b, a+b).
- Propositions 3 and 4 agree with the Lean list: together they give (0, k, k+1) and (0, 1, 2k+1) up to symmetry.

**Conclusion of level 2:** the Lean theorem is a correct formalization of the question "which integer normal vectors give a bijective digitized reflection". Its answer shows that Conjecture 2 is false as stated, and that Proposition 5 of the paper fails in both directions inside π3 ∩ Δ. It is a disproof of the conjecture with a corrected classification, not a proof of the conjecture.

- **Limits of this review:** it was done by an AI model of the same family that wrote the proof. The counterexamples above can be checked by hand or with any computer algebra system. This review does not replace level 3.

## Level 3: human review (RyuKaSa)

- **Status:** passed, 2026-12-20.
- **Read:** the statement (`proof/Proof.lean` lines 14-48) and the final theorems.
- **Compared:** the definitions with Definitions 1, 3 and 4 of the paper.
- **Checked by hand:** the (4, 5, 9) collision.
- **Reviewer:** RyuKaSa. Background in machine learning, not in digital geometry.
- **Expert review:** not yet. S. Breuils was contacted on 2026-12-20.
