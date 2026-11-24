# Assumptions

- Timestamps are UTC instants (verified); session time zone Europe/Lisbon is used only to assign tariff periods. All time arithmetic uses epoch seconds.
- The cumulative counter must be non-decreasing. Readings below the running maximum are excluded (55 rows, 5 per meter, all in the repeated hour of the DST change on 2025-10-26).
- Gaps are bridged by linear interpolation. 15-min intervals inside gaps > 60 min are flagged (6 system-wide outages, ≈2.35% of the year).
- Short off-schedule readings with implausible power (up to 28.8 kW) are treated as timing artefacts and not cleaned; interpolation preserves the total energy.
- Annual figures use a 365-day period.