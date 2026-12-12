# Assumptions

## Data and time (notebook 01)

- Timestamps are UTC instants (verified); the session time zone Europe/Lisbon is used only to assign tariff periods. All time arithmetic uses epoch seconds.
- The cumulative counter must be non-decreasing. Readings below the running maximum are excluded (55 rows, 5 per meter, all in the repeated hour of the DST change on 2025-10-26).
- The spring DST change (2026-03-29) leaves a ~70 min gap on all meters; it needs no extra cleaning and is bridged and flagged like any other gap > 60 min.
- Short off-schedule readings with implausible power (up to 28.8 kW) are treated as timing artefacts and not cleaned; interpolation preserves the total energy.

## Interpolation (notebook 02)

- **15-min grid:** one boundary every 900 s per meter, aligned to epoch multiples of 900 (= :00, :15, :30, :45 in Lisbon time, since Lisbon is always a whole number of hours from UTC). The grid runs from the first boundary after each meter's first reading to the last boundary before its last reading (2025-10-15 01:15 -> 2026-10-16 00:45). No extrapolation.
- **Linear interpolation of the cumulative counter**, not of consumption: the counter value at each boundary is interpolated between the nearest reading before and after it. Energy per interval = difference of consecutive interpolated values, so totals are preserved exactly.
- **Intervals are labelled by their start time** (e.g. 07:45 = 07:45–08:00), since the tariff period is decided by when the interval begins.
- **Long gaps:** intervals where either endpoint was interpolated across a gap > 60 min are kept but flagged (`gap_over_1h`). Inside these gaps, interpolation spreads energy evenly, which can distort the split between tariff periods. ~818 intervals per meter (≈2.33% of the year), all within the 6 system-wide outages.
- **Excluded edges:** the ~25 min before the first and after the last boundary are not part of the grid (≤ 0.34 kWh per meter, ≤ 0.02% of annual consumption).

## Tariffs (notebook 03)

- Annual figures use the 365 full days from 2025-10-16 00:00 to 2026-10-16 00:00 (Lisbon time); the partial first and last days are excluded. No scaling is needed.
- Prices are the energy prices given in the assignment, constant over the year and the same every day of the week; winter/summer period boundaries are ignored (as stated in the assignment). Fixed charges, contracted power, taxes and VAT are not included.
- Every tariff period boundary falls on a 15-min mark, so each interval belongs to exactly one period.
- Outage intervals (`gap_over_1h`) are kept in the results. Excluding them changes the comparison vs Tri-Horária by at most 0.93 pp and no customer's cheapest tariff changes.
- Segmentation uses five standardised features per customer (log annual kWh, vazio share, ponta share, peakiness, winter/summer ratio), Ward hierarchical clustering and PCA; the number of clusters is chosen from the dendrogram.

## Battery (notebook 04)

- Baseline: Tri-Horária without a battery (as required by the assignment), for all customers.
- 1 to 6 modules (5–30 kWh) are evaluated; the saving is flat from 10–15 kWh onwards for every customer, so larger batteries cannot improve the payback.
- Usable capacity 80% (4 kWh per module); 90% round-trip efficiency, applied once, when charging; power limit 8 kW = 2 kWh per 15-min interval.
- The battery charges only in vazio, never exports to the grid (discharge ≤ consumption) and never charges from the grid outside vazio.
- Three discharge rules: ponta only (base case), ponta + cheias, and ponta reserve. The reserve rule assumes the day's ponta consumption is known in advance (perfect foresight within the day), so it is an optimistic bound for a simple rule.
- Payback = capital cost / annual saving: no discounting, no degradation, no price changes, no replacement within the 10-year lifetime.
- Break-even module price = (10 × annual saving − inverter cost) / k: the highest price per module at which the battery would pay off in 10 years.

**The battery starts full.**
The simulation starts with the battery at its usable capacity (`soc = capacity`) instead of empty.

Starting empty, the first night pays to fill every module. Since no customer uses more than 4 kWh of ponta on a typical day, the extra modules (k ≥ 2) are filled once and never emptied, so that first fill is pure cost. It showed up as an artefact of ≈ −0.48 € per extra module (4 kWh / 0.9 × 0.1087 €/kWh) in the annual saving, making larger batteries look slightly worse than "no extra benefit".

Starting full removes that artefact. It gives the battery one free initial fill (at most ≈ 1 € per module, on the first day of 365), which has a negligible effect on the annual saving and on the payback.

## Occupancy (notebook 04, section 1b)

- A day below 30% of the customer's median daily consumption is "low"; runs of ≥ 3 consecutive low days are treated as candidate absences. 30% was chosen after comparing 20%, 30% and 40%.
- A holiday and a change of occupant both look like a run of low days; they are told apart only by whether consumption returns to its previous level and pattern afterwards. Meter data alone cannot confirm either case.