# Lambeth 2025–2026 analysis

## Coverage

The block source contains **2,159 rows and 2,159 unique block codes**. Every block is retained. The estate source contains **256 rows and 223 unique codes**. The annual file contains 191 estate/group IDs after applying the existing lookups, approved aliases and street-property mappings.

Compared with 2024–2025, 2,091 block codes are shared, 68 are newly present and 16 are absent. These are supplied-data coverage changes, not evidence of construction or demolition. Seven codes are new to the block lookup, which now contains 3,107 entries; all existing lookup records and estate assignments are unchanged.

## Estate row selection

The user instructed us to use the rows with the most complete sets of values. For each source estate code, select the row with the largest number of nonzero service amounts. If equally complete rows exist, their financial values must be identical; retain the earliest source record. No costs are added together and no combined charge row is invented.

There are 24 repeated estate codes, comprising 33 extra source rows. For 23 codes the rows differ financially; the remaining code, ENNO2, differs only by a blank versus zero electricity amount. For every code, the selected row contains every nonzero amount reported in any of its rows. There are no competing distinct nonzero amounts for a service, and the estate RV agrees across each code's repeated rows.

[estate-source-decisions.csv](estate-source-decisions.csv) records all 256 original rows, their nonzero counts, the selected record and the reason. Record numbers count the header as record 1. For example, EA027 uses record 8, EA046 uses record 76 and EA069 uses record 156. EA069 record 158 is labelled “No5 Non-Estate” but carries Leigham Court's code/RV and zero services; it is not selected. Original files are unchanged.

The council has not explained whether the zero-only/partial rows reflect service exemptions or incomplete reporting. Selecting the fullest estate row is the user's approved assumption; it does not prove that every service applies to every block or flat.

## IDs and joins

[block-source-mapping.csv](block-source-mapping.csv) traces every annual block to its original record, source estate code and selected estate record. Existing block IDs, names and estate memberships come from the lookups. The established aliases EA019SV → EA019 and EA056SV → EA056 are retained; no other suffix is stripped.

798 blocks retain the existing EX01 street-property grouping or join that grouping as a new street-property record. All available estate charges for those source non-estate groups are zero; the annual estate RV and charges remain zero under EX01. [new-blocks.csv](new-blocks.csv) lists seven additions; no synthetic block IDs were required.

34 source block records have no matching source estate row: 23 under ENCS2SV, 10 under ENCS4A and one labelled Non-Estate. These remain in the existing EX01 grouping with zero estate charges under the established missing-charge policy. See [missing-estate-source.csv](missing-estate-source.csv). This is not confirmation of a council-reported zero estate denominator.

Five supplied estate codes have no block record in this year's source: EB055 (Greenham Close), EB056 (Guernsey Grove), EB067 (Joseph Powell), EB070 (Knights Walk) and EB076 (Limetree Close). Their source estate rows remain available in the original file. No fictional block rows are introduced to carry their totals.

## Rateable values

[rateable-value-changes.csv](rateable-value-changes.csv) compares each current entity with its latest earlier annual observation:

| Type | ID | Name | Previous year | Previous RV | 2025–2026 RV |
| --- | --- | --- | --- | ---: | ---: |
| Block | BD002363 | Clapham Crescent 1–17 | 2024–2025 | 4,115 | 6,083 |
| Block | BD002403 | Loats Road 9–11 | 2024–2025 | 648 | 446 |
| Block | BD003030 | Brook Drive 60–66 Flats 1–9 | 2024–2025 | 2,307 | 1,274 |
| Block | BD003792 | Beverstone Road 10 | 2023–2024 | 207 | 405 |
| Estate/group | ENBR2 | BR2 Non-Estate | 2024–2025 | 0 | 53,176 |
| Estate/group | ENNL7 | NL7 Non-Estate | 2024–2025 | 0 | 107,430 |
| Estate | EA078 | Minet Estate | 2024–2025 | 0 | 23,498 |
| Estate | EB108 | St Gothard Road Estate | 2024–2025 | 10,412 | 9,912 |

The three estate/group changes from zero are newly populated source information, not evidence that the actual RV rose from zero. ENBR2 and ENNL7 match the positive RVs already supplied for 2023–2024. Beverstone Road has no 2024–2025 annual row. Historical values are not changed.

## Charges

[service-comparison.csv](service-comparison.csv) reports all 27 services. Estate amounts are counted once per estate, and block amounts once per block. Both full-file totals and totals for IDs present in both years are shown. Percentages use the previous common-entity total; an undefined percentage is blank. Earlier fractional-penny source amounts are retained in the comparison arithmetic, rather than silently rounding the historical annual files.

The largest changes in common-entity service totals include:

| Service | 2024–2025 | 2025–2026 | Change |
| --- | ---: | ---: | ---: |
| Block repairs and maintenance | £7,151,802.659963 | £6,055,298.76 | −15.33% |
| Estate grounds maintenance | £785,273.48 | £1,304,767.70 | +66.15% |
| Estate communal electricity | £271,185.31 | £687,036.08 | +153.35% |
| Block communal electricity | £2,346,059.87 | £1,980,736.47 | −15.57% |

Shared IDs do not establish identical service coverage or reporting completeness across years. In particular, previously missing values stored as zero and the choice of fullest estate records can affect these changes. These figures describe the supplied datasets; they do not establish price inflation, service changes or overcharging.

All new source amounts fit two decimal places. One negative amount is retained: BD000091, Knowles Walk 17–20, block repairs and maintenance −£72.02. The one blank estate electricity cell is treated as zero; the selected ENNO2 duplicate already explicitly supplies zero.

## Verification and files

Independent validation passed 58,293 charge-to-source or explicit zero-policy comparisons. The annual CSV retains all 2,159 original block codes exactly once, with the 35 canonical fields and no blank values. All 21 block service fields and six selected estate service fields are traced to the original records. Denominators are nonnegative whole integers. Estate values repeat consistently, every annual ID resolves to a lookup, and each charge has exactly two decimal places. Original source files and all older annual files are unchanged.

- [coverage-changes.csv](coverage-changes.csv): blocks added or absent versus 2024–2025.
- [summary.json](summary.json): counts and SHA-256 hashes of both original source files.

Analysis CSVs are supporting reports, not annual charge files. The annual file remains `../2025-2026.csv`.

## Earlier-year mapping review

[earlier-years-review.md](earlier-years-review.md) checks whether the seven new codes enable historical additions. No safe additions or remappings were identified. It records combined historic Effra/Pinfold groups and overlapping Bodley Manor Way ranges that affect cross-year interpretation. Older annual files are unchanged.
