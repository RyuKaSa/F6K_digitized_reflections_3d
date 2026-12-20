# Digitized reflections of the voxel grid: the solution

_The text below was written by Claude Opus 5.5 and is copied without change from the original attempt._

## The idea of the proof

1. The position of a voxel p is important only through the integer t = m·p. A loss occurs when two integers t and s give the same image number.
2. For the vectors in the list, a direct calculation shows that the map is its own inverse.
3. For all other vectors (a ≤ b ≤ c, c ≥ 64), the proof gives two integers t and s that collide. There are four areas:
   c ≥ 3b (`far`), thin strips near (0,1,1) (`strip_odd`, `strip_even`, `strip_one`), c = b+1 (`one`), and the middle (`mid`, `near2`).
4. A half turn exchanges the vectors (a,b,b) and (2b,-a,-a). Thus the case b = c follows from the other cases (`half_turn`).
5. For c < 64, the Lean kernel checks all vectors (`rows`).

A computer search (linear programming) found the polynomial identities `..._k0`, `..._k1`, ... Lean checks each one.

## How to read the Lean file

You must read only the input and the output.

| Lines | Content |
|---|---|
| 14-49 | **Input:** `nearest`, `Voxel`, `reflect`, `Base` (the list), `Listed`, `Statement` |
| 50-54 | Three small tests of the definitions |
| 3806-3822 | **Output:** `classification` and `listed_is_own_inverse` |

To check it, run `lean Proof.lean` with Lean 4.29 (about 3 minutes). Lean must print only `propext`, `Classical.choice` and `Quot.sound`.

## Limits

- The theorem is about integer vectors m. Other directions are not in the Lean file.
- The theorem is about reflections. The list of all one-to-one digitized 3D rotations is a different question.
