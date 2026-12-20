# Digitized reflections of the voxel grid: the problem

_The text below was written by Claude Opus 5.5 and is copied without change from the original attempt._

## The problem

Reflect each voxel of a 3D image in a plane through 0 with normal vector m, then round each coordinate to the nearest integer.
Usually, two voxels can go to the same place, and other places stay empty. The image loses data.
For which vectors m does each voxel get its own place?

S. Breuils, Y. Kenmochi, E. Andres and A. Sugimoto published a conjecture about this
([Springer, 2023](https://link.springer.com/chapter/10.1007/978-3-031-30923-6_4), [HAL](https://hal.science/hal-03764839)).

## The theorem

Let m be an integer vector, not zero. The rounded reflection is one-to-one and onto **if and only if** m is one of these vectors,
up to a common factor, the signs and the order of the coordinates:

| Family | k | Examples |
|---|---|---|
| (0, k, k+1) | 0, 1, 2, ... | (0,0,1), (0,1,2), (0,2,3) |
| (0, 1, 2k+1) | 0, 1, 2, ... | (0,1,1), (0,1,3), (0,1,5) |
| (1, k, k+1) | 0, 1, 2, ... | (1,1,2), (1,2,3), (1,3,4) |
| single vectors | | (1,1,1), (2,3,5), (3,4,7) |

For these vectors, the rounded reflection is its own inverse: apply it two times and you get the first image again.

Example: (1,1,3) is not in the list. The voxels (0,0,-1) and (0,0,-2) both go to (1,1,1).

> _Editor's note (not part of the original text): this list is **not** the list of Conjecture 2 of Breuils, Kenmochi, Andres and Sugimoto (DGMM 2022, Propositions 3-5). The paper's listed family (k, k+1, 2k+1) fails for k ≥ 4: for (4, 5, 9), the voxels (-2, 0, -1) and (-2, -1, -1) both go to (-1, 1, 2). The paper's list misses the bijective vectors (1, 1, 1), (1, 1, 2) and the family (1, 2k, 2k+1) for k ≥ 2. Thus the theorem disproves Conjecture 2 as stated and gives the correct list for integer normal vectors. See [verification.md](verification.md)._

## Why it is useful

- Two reflections from the list, one after the other, give a one-to-one map that is near a 3D rotation. No voxel is lost.
- The list is complete. A search for other integer vectors is not necessary.
- The choice is small. Only 1002 of the 8 973 166 vectors 0 ≤ a ≤ b ≤ c ≤ 400 without common factor are in the list.
