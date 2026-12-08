# Data Source

The actual 2025–2026 block and estate costs were supplied by Lambeth Council following the [Freedom of Information request](https://www.whatdotheyknow.com/request/actual_service_charge_costs_for_12). The two original CSVs are retained unchanged in `Original Data`.

`2025-2026.csv` contains **2,159 blocks and 191 estate/group identifiers**, using the standard 35-column Lambeth format. Estate charges repeat on the associated block rows. Names and IDs match the borough lookups; seven newly supplied block IDs have been added. The [borough README](../README.md) describes the fields and calculation methodology.

Where the council supplies several rows for an estate, the annual file uses the supplied row containing the most complete set of nonzero charges. This is an assumption about the intended estate total; it does not establish which individual properties receive each service. Missing charge values are zero. Existing street-property groupings retain `EX01`, estate RV 0 and zero estate charges.

All supplied 2025–2026 charge amounts have at most two decimal places. The repairs credit of **£72.02** for Knowles Walk 17–20 is retained. Coverage differs from earlier years; absence does not imply a zero charge.

The [analysis](Analysis/README.md) records the source-row decisions, RV changes and comparisons with earlier years. Estate totals must be counted once, not summed across repeated block rows.
