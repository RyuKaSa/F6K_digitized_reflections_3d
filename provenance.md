# Provenance

- **Source of the problem:** S. Breuils, Y. Kenmochi, E. Andres, A. Sugimoto, *Conjecture on characterisation of bijective 3D digitized reflections and rotations*, DGMM 2022 workshop, Springer 2023 ([doi:10.1007/978-3-031-30923-6_4](https://link.springer.com/chapter/10.1007/978-3-031-30923-6_4), [HAL](https://hal.science/hal-03764839)), Conjecture 2.
- **Date of the attempt:** 20 December 2026.
- **Model:** Claude Opus 5.5 (Anthropic), cloud session, about 80 minutes. Tokens and cost were not recorded.
- **Directed and curated by:** RyuKaSa.
- **Tools:** C and Python (exhaustive search), scipy HiGHS (linear programming, to find the polynomial certificates), Lean 4.29 core, web search.
- **Use of web search:** only to look for earlier proofs before the attempt. The model could not read the full text of the source paper; it worked from the problem as described in the abstract and in other sources.
- **Contamination:** none known. Before solving, the model saw no proof of the full result, or of its key step, in another source.
- **Prediction before the attempt** (written 00:55-01:00 UTC, before the attempt): full proof on paper 0.60; full proof in Lean core 0.45; only the families, in Lean 0.85.
