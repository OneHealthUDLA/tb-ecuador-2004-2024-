# Data dictionary

## tb_canton_year_sex.csv (core dataset; 9,240 rows)
| Variable | Type | Description |
|---|---|---|
| `canton_code` | integer | INEC DPA canton code (province×100 + canton; e.g., 101 = Cuenca) |
| `canton` | string | Canton name |
| `province` | string | Province name |
| `region` | string | Natural region: Coast, Sierra, Amazon, Galapagos |
| `altitude_mean_m` | numeric | Mean canton elevation (metres above sea level) |
| `altitude_median_m` | numeric | Median canton elevation (m a.s.l.) |
| `altitude_ismm` | string | ISMM altitude category (Low <1500 m; Moderate 1500–2500 m; High 2500–3500 m; Very high ≥3500 m) |
| `altitude_dich` | string | Dichotomous altitude (Low <2500 m; High ≥2500 m) |
| `year` | integer | Calendar year (2004–2024) |
| `sex` | string | Men / Women |
| `tb_deaths` | integer | Registered TB deaths (ICD-10 A15–A19), by canton of residence |
| `tb_hospital_discharges` | integer | TB hospital discharges (ICD-10 A15–A19), by canton of residence (0 for 2005; see README) |
| `population` | numeric | INEC population projection for that canton × year × sex |

## tb_canton_summary.csv (one row per canton)
Pooled 2004–2024 values: `tb_deaths`, `tb_discharges`, `person_years` (summed population), `mortality_rate_per100k`, `hospitalization_rate_per100k`, plus altitude fields. Hospitalization excludes 2005.

## tb_province_summary.csv (one row per province)
`region`, `province`, `tb_deaths`, `tb_discharges`, `mortality_rate_per100k`, `hospitalization_rate_per100k`. Hospitalization excludes 2005.

## tb_annual_by_sex.csv (one row per year)
`year`, discharge counts and in-hospital deaths by sex, discharge rate per 100,000 by sex, in-hospital case-fatality (%) by sex.

## tb_determinants_case_fatality.csv
`group` (covariate), `characteristic` (category), `discharges_n`, `in_hospital_deaths_n`, `case_fatality_pct`, `crude_OR_95CI`, `adjusted_OR_95CI`. Adjusted OR from multivariable logistic regression (age, sex, health sector, region, period); individual-level discharge records, N = 50,239.

## tb_yll_by_altitude.csv
`altitude_ismm`, `deaths`, `YLL`, `person_years`, `YLL_per_100k`, `YLL_per_death`. YLL = deaths × GBD 2019 reference life expectancy at age of death.

## Notes
- Rates per 100,000 population. ICD-10 A15–A19.
- Missing canton of residence excludes a small number of records from canton/province summaries.
