# AI use and prompts

We used **Claude (Anthropic)** as a team member, as allowed by the assignment. All code was run, checked against the data and adapted by the group; every result in the report comes from the notebooks. Cells written or substantially written by the AI are marked with a comment in the notebooks.

## How the AI was used

| area | what we asked | how we used it |
|---|---|---|
| planning | a work plan for the project and the Spark concepts and documentation to study | phase plan (exploration → interpolation → tariffs → battery → report) and list of functions/docs |
| environment | setting up WSL, VS Code, a virtual environment, Git/GitHub | project setup |
| learning Spark | explanations of window functions (`lag`, `rowsBetween`, running max), `pivot`, `percentile_approx`, `applyInPandas`, lazy evaluation | understanding and writing our own code |
| exploration (01) | code for a chart comparing the two overlapping series on 2025-10-26 (cell marked "Claude AI" in notebook 01); how to clean a non-monotonic cumulative counter | time zone checks, DST plot, running-max cleaning rule |
| interpolation (02) | the approach for interpolating onto a 15-min grid (union of grid and readings + window with `last`/`first ignorenulls`); suggestion to validate with energy totals and an independent `numpy.interp` cross-check | interpolation design and validation |
| tariffs (03) | debugging aggregation and join code; the outage sensitivity check; the break-even reasoning between tariffs; cells for the segmentation (heatmap, clustering, PCA) | tariff analysis and segmentation |
| battery (04) | fixes (start full, payback guard, break-even formula, shared helper functions); the ponta-reserve rule; the daily occupancy check | battery simulation, scenarios, occupancy analysis |
| debugging | Spark errors (unresolved columns, crashed sessions, memory/heartbeat timeouts) | fixes and Spark configuration |
| **conclusions** | **rewriting our conclusions in a more formal and concise way** | markdown conclusions in each notebook and in the report |
| **checking conclusions** | **checking that our conclusions are supported by the data and tables** (e.g. that payback falls/rises as claimed, that the reserve rule never saves less than the other rules, that tariff groups match the energy shares) | corrections to statements that did not match the outputs |

## Example prompts (verbatim or close to it)

1. "give me a working plan for this project and materials/functions/concepts I'll need"
2. "can you give the code for a graph in the notebook to compare both series"
3. "so it basically checks if the next value is smaller or bigger than the previous? if smaller it is excluded from the series?"
4. "is it significant?" (difference between interpolated and raw totals)
5. "do the outages change our conclusions? how do I check that? do i check it with a new df without the flagged gap_over_1h intervals?" (outage sensitivity)
6. "write the conclusions in a more formal and concise way" / "check our conclusions against these tables"
7. "rewrite this code so that it gives 1 single image instead of 3"
8. "write the code for the mean, maximum and standard deviation of daily consumption, in Spark"

## What we verified ourselves

- every number quoted in the conclusions against the notebook outputs
- consistency checks built into the notebooks: 0 nulls and duplicates, 0 negative intervals, interpolated vs raw totals, `numpy.interp` cross-check, k = 0 gives no saving, battery state of charge within limits