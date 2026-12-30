# Data Dictionary

Columns used in this project, in the order they appear in the pipeline: staging, then derived fields, then the benchmark output.

**Source:** HCAI (California Department of Health Care Access and Information), *Hospital Annual Financial Data, Selected Data File*, CY2025 file. Definitions below are paraphrased from HCAI's *Selected Data File Documentation* and Glossary ([CHHS Open Data Portal](https://data.chhs.ca.gov/dataset/hospital-annual-financial-data-selected-data-pivot-tables)). The source file has 246 columns; this project uses the ones listed here.

**Conventions**
- Dollar amounts are in whole US dollars.
- Raw numbers arrive as text with thousands separators (for example `14,530`) and are converted in the clean layer.
- Column names are lowercased in the staging layer.
- Reports follow each hospital's own fiscal year (see *Reporting periods* at the end).

---

## 1. Source columns (staging layer)

### Identity and report details

| Column | Description | Used for |
|---|---|---|
| `fac_no` | HCAI facility number, a nine-digit ID assigned for reporting. It is tied to a facility's license, not its physical site, so one number can appear on more than one report (for example after an ownership change). | Identifying hospitals; checking repeats |
| `fac_name` | Name the facility does business under. | Labels |
| `owner` | Owner or parent organization licensed to operate the hospital (for example `DIGNITY HEALTH`). | Identifying Dignity vs. peers |
| `beg_date`, `end_date` | First and last day of the report period. Loaded as `MM/DD/YYYY` text and converted to dates. | Reporting-period checks |
| `day_per` | Number of days covered by the report. Usually 365. A different number usually means the hospital opened, closed, or changed license, ownership or fiscal year during the cycle. | Full-year filter |
| `data_ind` | Data status: `Audited` (HCAI desk audit complete) or `In Process` (still being audited). Hospitals can revise reports after the audit. | Data-quality caveat |
| `county`, `city` | Location of the hospital. | Labels and filtering |

### Classification columns

| Column | Description | Used for |
|---|---|---|
| `type_cntrl` | Type of control (ownership): `Non-Profit`, `Investor`, `District`, `City/County`, `State`. | Peer segment |
| `type_care` | Main type of care provided: `General`, `Children`, `Psychiatric`, `Specialty`. | Peer filter (`General` only) |
| `type_hosp` | Whether HCAI considers the report comparable: `Comparable`, `Kaiser`, `PHF` (psychiatric health facility), `State`, `LTC Emphasis`, `Other Non-Comparable`. Non-comparable types report differently or have unusual operations. | Peer filter (`Comparable` only) |
| `teach_rurl` | HCAI designation as a teaching hospital or a small/rural hospital. Blank for most hospitals. | Peer segment (blank becomes `Other`) |

### Size and operating characteristics

| Column | Description | Used for |
|---|---|---|
| `bed_lic` | Licensed beds at the end of the period, excluding beds in suspense and nursery bassinets. | Bed-size band |
| `occ_lic` | Licensed-bed occupancy: patient days divided by (licensed beds × days in the period), expressed as a percentage per HCAI's formula. | Operating characteristic |
| `alos_exltc` | Average length of stay excluding long-term care: non-LTC patient days divided by non-LTC discharges (nursery excluded). | Operating characteristic |

### Financial columns

| Column | Description | Used for |
|---|---|---|
| `net_pt_rev` | Net patient revenue: gross patient revenue plus capitation premium revenue, minus deductions from revenue. Shows what the hospital actually receives for patient care. | Operating revenue |
| `oth_op_rev` | Other operating revenue from non-patient-care activities (for example non-patient food sales, refunds and rebates). Excludes interest income and capitation premium revenue. | Operating revenue |
| `tot_op_exp` | Total operating expenses across revenue-producing and support cost centers. Excludes non-operating expenses, income taxes and the provision for bad debts. | Reconciliation; expense per day |
| `net_frm_op` | Net from operations: total operating revenue minus total operating expenses, where operating revenue = net patient revenue + other operating revenue. HCAI notes some of its published tables adjust this for Medi-Cal DSH funds transferred to related entities. | Operating income (numerator of margin) |

### Medi-Cal and utilization columns

| Column | Description | Used for |
|---|---|---|
| `day_mcal_mc` | Patient (census) days for Medi-Cal **managed care** patients. Patient days exclude nursery days and purchased inpatient days. | Reliance (numerator) |
| `day_mcal_tr` | Patient days for Medi-Cal **traditional** (fee-for-service) patients. | Cross-check reliance measure |
| `day_tot` | Total patient days across all payer categories. | Reliance (denominator) |
| `netrv_mcal_mc` | Net patient revenue from Medi-Cal managed care patients. | Cross-check reliance measure |
| `disp_855` | Medi-Cal disproportionate share (DSH) payments under SB 855. Recorded as a **negative** number because it is a credit within deductions from revenue, and already included in Medi-Cal net patient revenue. Only some hospitals report it. | Optional DSH sensitivity |

---

## 2. Derived columns (clean and analysis layers)

### Row identifiers and flags

| Column | Definition |
|---|---|
| `report_id` | Surrogate key (row number), because `fac_no` is not unique. |
| `is_full_year` | `day_per = 365`. |
| `is_comparable` | `type_hosp = 'Comparable'`. |
| `is_audited` | `data_ind = 'Audited'`. |
| `is_dup_fac` | The facility number appears on more than one report. These are separate reports (split periods or ownership changes), not duplicate records. |
| `is_dignity` | `owner = 'DIGNITY HEALTH'`. |
| `meets_filters` | Full year, comparable, general acute care, positive operating revenue and patient days, and no missing margin or bed inputs. |
| `is_subject` | `meets_filters` and Dignity: the hospitals being benchmarked. |
| `is_peer` | `meets_filters` and not Dignity: the external peer pool. |

### Metrics

| Column | Formula | Notes |
|---|---|---|
| `total_op_revenue` | `net_pt_rev + oth_op_rev` | A blank `oth_op_rev` is treated as 0. |
| `operating_margin` | `net_frm_op / total_op_revenue` | The main outcome. A fraction (0.05 = 5%). |
| `mcal_mc_day_share` | `day_mcal_mc / day_tot` | **Primary reliance measure.** Share of patient days from Medi-Cal managed care. |
| `mcal_mc_rev_share` | `netrv_mcal_mc / net_pt_rev` | Cross-check using revenue. |
| `mcal_all_day_share` | `(day_mcal_mc + day_mcal_tr) / day_tot` | Cross-check including traditional Medi-Cal. |
| `expense_per_patient_day` | `tot_op_exp / day_tot` | Rough proxy only: expenses include outpatient care, while patient days count inpatients. |
| `recon_diff` | `total_op_revenue - tot_op_exp - net_frm_op` | Validation: should be about 0. |
| `bed_size_band` | `<100`, `100-199`, `200-299`, `300+` licensed beds | Peer segment. |
| `teach_rural_group` | `Teaching`, `Rural`, or `Other` (blank `teach_rurl`) | Peer segment. |
| `reliance_band` | `0%`, `1-10%`, `10-25%`, `25-40%`, `40%+` of `mcal_mc_day_share` | Used for summaries and charts. |

---

## 3. Benchmark output (`dignity_benchmark_2025`)

| Column | Definition |
|---|---|
| `segment_level` | Which peer group was used: 3 = ownership + bed band + teaching/rural; 2 = ownership + bed band; 1 = ownership only. The most specific level with at least 10 peers is used. |
| `peer_n` | Number of peers in the chosen segment. |
| `peer_p25`, `peer_median_margin`, `peer_p75` | 25th percentile, median and 75th percentile of peer operating margin in the segment. |
| `state_peer_median_margin` | Flat median margin across all peers, for reference. |
| `peer_median_reliance` | Median `mcal_mc_day_share` among the segment's peers. |
| `margin_gap_pts` | Hospital margin minus peer median margin (in margin points, so 0.02 = 2 points). |
| `margin_gap_dollars` | `margin_gap_pts × total_op_revenue`: the gap expressed in dollars of operating income. |
| `benchmark_status` | Below peer range (under 25th percentile), below median, at or above median, or above peer range (over 75th percentile). |
| `reliance_slope` | Estimated change in operating margin per unit of Medi-Cal managed care reliance, from a simple linear fit on peers (peers with margins beyond ±50% excluded from the fit). |
| `gap_assoc_with_reliance_pts` | The part of the gap associated with reliance: `reliance_slope × (own reliance − peer median reliance)`. |
| `gap_not_explained_by_reliance_pts` | `margin_gap_pts − gap_assoc_with_reliance_pts`. The remaining gap, which may reflect size, operations, mix of services or other factors not modeled. |
| `gap_not_explained_dollars` | The unexplained gap in dollars of operating income. |
| `review_priority_rank` | Rank by `gap_not_explained_dollars`, most negative first. A prompt for review, not a verdict. |
| `dsh_855_amount` | Absolute value of `disp_855`. |
| `margin_without_dsh_855` | Margin recalculated after removing the DSH amount from both operating income and revenue (a sensitivity check). |

---

## 4. Known quirks

- **Reporting periods.** Reports follow each hospital's fiscal year ending in 2025. All 22 Dignity hospitals report July 1, 2024 to June 30, 2025, while many peers report calendar 2025. Every report in the analysis covers a full 365 days.
- **Audit status.** Many reports are still `In Process` and may be revised.
- **Repeated facility numbers.** Three facility numbers appear twice because of ownership changes or split reporting periods. They are kept in the data and flagged. Partial-year reports are excluded from the analysis.
- **Zeros are meaningful.** A zero (for example, no Medi-Cal managed care days) often means none reported, not missing data.
- **Associations, not causes.** The gap decomposition describes patterns in one year of data and doesn't establish why a hospital differs from its peers.
