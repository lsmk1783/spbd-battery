# Assumptions

- Timestamps are UTC instants (verified); session time zone Europe/Lisbon is used only to assign tariff periods. All time arithmetic uses epoch seconds.
- The cumulative counter must be non-decreasing. Readings below the running maximum are excluded (55 rows, 5 per meter, all in the repeated hour of the DST change on 2025-10-26).
- Gaps are bridged by linear interpolation. 15-min intervals inside gaps > 60 min are flagged (6 system-wide outages, ≈2.35% of the year).
- Short off-schedule readings with implausible power (up to 28.8 kW) are treated as timing artefacts and not cleaned; interpolation preserves the total energy.
- Annual figures use a 365-day period.


## Interpolation (notebook 02)

- **15-min grid:** one boundary every 900 s per meter, aligned to epoch multiples of 900 (= :00, :15, :30, :45 in Lisbon time, since Lisbon is always a whole number of hours from UTC). The grid runs from the first boundary after each meter's first reading to the last boundary before its last reading (2025-10-15 01:15 -> 2026-10-16 00:45). No extrapolation.
- **Linear interpolation of the cumulative counter**, not of consumption: the counter value at each boundary is interpolated between the nearest reading before and after it. Energy per interval = difference of consecutive interpolated values, so totals are preserved exactly.
- **Intervals are labelled by their start time** (e.g. 07:45 = 07:45–08:00), since the tariff period is decided by when the interval begins.
- **Long gaps:** intervals where either endpoint was interpolated across a gap > 60 min are kept but flagged (`gap_over_1h`). Inside these gaps, interpolation spreads energy evenly, which can distort the split between tariff periods. ~ 818 intervals per meter ( around 2.33% of the year), all within the 6 system-wide outages.
- **Excluded edges:** the ~ 25 min before the first and after the last boundary are not part of the grid (≤ 0.34 kWh per meter, ≤ 0.02% of annual consumption).