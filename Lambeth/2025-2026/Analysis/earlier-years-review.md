# Review of earlier years against the 2025–2026 data

## Result

No older charge row or estate assignment can safely be added or changed solely on the new data. All earlier annual CSVs remain unchanged. The seven new block IDs have no separate code or exact normalised-name match in the earlier annual files or retained 2023–2024/2024–2025 block CSVs. The historical PDFs also do not list them as separate matching records. Matching ignores case, spaces and punctuation; it does not equate overlapping or combined address ranges.

All 2,438 supplied 2023–2024 block records and all 2,107 nonblank 2024–2025 block records are already represented in their annual files. The 2024–2025 source additionally contains 5,045 records with no block code/name; they are not missing identifiable blocks. The 2015–2016 through 2021–2022 annual files were also checked by code and normalised name; their user-supplied coverage does not establish additional charges for these addresses.

The 2025–2026 source does not supply a newly evidenced council code for any older annual block whose ID was absent from both retained earlier ID-bearing block files. Consequently it does not resolve any additional old code assignment. Existing shared block-to-estate links agree after applying the established EX01 mappings and the EA019SV/EA056SV aliases; no new real-estate membership change was identified.

## Historical property-group coverage

The new codes help explain two older combined groups, but do not justify splitting their historic amounts. The figures below are source RVs, not costs.

| Address | 2022–2023 PDF | 2023–2024 original CSV | 2024–2025 original CSV | 2025–2026 original CSV |
| --- | --- | --- | --- | --- |
| Effra Road | “Effra Road 15–17”, RV 1,366 | BD000932, “Effra Road 15–17”, RV 1,366 | BD000932, number 15, RV 683 | BD000932, number 15, RV 683; new BD003988, number 17, RV 683 |
| Pinfold Road | “Pinfold Road 16!28”, RV 1,084 | BD003231, “Pinfold Road 16!28”, RV 1,084 | BD003231, number 16, RV 552 | BD003231, number 16, RV 552; new BD004100, number 28, RV 532 |

The two current Effra RVs sum to the historical combined RV (683 + 683 = 1,366). The two current Pinfold RVs likewise sum to 1,084 (552 + 532). These are consistent with a change in grouping, but the sources do not give separate historic costs for numbers 17 or 28. Do not copy or allocate the old combined charges to the new codes. The source-backed older block IDs and supplied RVs remain valid as group records for those years.

Annual names use the stable lookup's current display name, so the older BD000932 and BD003231 rows display number 15 and number 16 respectively, even where their underlying source scope is the combined group. Historical comparisons must account for that coverage difference. A single display name in a cross-year lookup cannot itself establish an unchanged physical group.

## Bodley Manor Way

The new BD004049 is named “BODLEY MANOR WAY (17–23)”, RV 9,354. The same 2025–2026 file also supplies BD000671, “Bodley Manor Way 1–23 Odd (Except 21)”, RV 2,552. The latter code had RV 2,784 and the wider source label “1–23 Odd” in both 2022–2023 and 2023–2024.

The ranges overlap but these are distinct council block codes supplied together, with very different RVs. They must not be merged, substituted or inferred to represent a clean historic split. Council clarification would be needed to interpret the overlapping coverage. The older unused lookup BD000672 (“BODLEY MANOR WAY”) is also not a proven match for the new group.

## Other new blocks and estate information

Granville House 1–8, Snowe House, Dalmore Road 22 and Lambeth Road 148 Flats 5–6 have no separate matching earlier source records. Lambeth Road 148 Flats 1–4 is an existing different group, not a match for Flats 5–6. Other Effra Road and Pinfold Road house numbers are likewise separate properties.

Newly supplied 2025–2026 estate RVs cannot establish missing RVs in older years. The previously reviewed BR2/NL7 zeros for 2022–2023 and 2024–2025 are therefore left unchanged. The 2023–2024 positive figures were already corrected from that year's source. Minet Estate's newly populated RV is also not carried backwards.

## Sources and checks

- `Lambeth/2022-2023/Original Data/Block.pdf`, extracted with `pdftotext -layout`.
- `Lambeth/2023-2024/Original Data/23-24 Boroughwide Block Costs v2.csv`.
- `Lambeth/2024-2025/Original Data/Block Charges.csv`.
- Both new 2025–2026 CSVs, every earlier annual CSV, and the updated block lookup.

All seven new block codes were checked against the earlier source codes and normalised names. Earlier annual names were also checked against every 2025–2026 source name for differently coded matches; none was found. Related address candidates were reviewed separately above rather than accepted by fuzzy similarity. No older numeric amount, RV, ID or mapping was changed as part of this review.
