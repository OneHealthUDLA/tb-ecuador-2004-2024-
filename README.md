# Tuberculosis in Ecuador, 2004–2024 — analysis dataset

De-identified, aggregated dataset supporting the manuscript:

> **Burden of tuberculosis in Ecuador, 2004–2024: a nationwide population-based analysis of severe cases and mortality.**
> Ortiz-Prado E, Dávila G, Vásconez-González J, Izquierdo-Condoy JS.

This repository contains the **aggregated, anonymized** data tables used to compute every rate, trend, table and figure in the manuscript. No individual-level records are distributed; the analysis was performed on public national microdata from the Ecuadorian National Institute of Statistics and Census (INEC).

## Data sources
- **TB deaths** — INEC *Registro Estadístico de Defunciones Generales* (vital statistics), TB coded ICD-10 **A15–A19**, by canton of residence.
- **TB hospital discharges** — INEC *Registro Estadístico de Camas y Egresos Hospitalarios*, TB coded ICD-10 **A15–A19**, by canton of residence.
- **Population denominators** — INEC canton × year × sex population projections.
- **Ethnicity denominators** — INEC 2022 Census (VIII Censo de Población y VII de Vivienda).
- **Altitude** — mean canton elevation (m a.s.l.) from a national cantonal altitude matrix.
- Original public microdata: https://www.ecuadorencifras.gob.ec

## Files (`/data`)
| File | Description |
|---|---|
| `tb_canton_year_sex.csv` | **Core dataset.** One row per canton × year × sex (2004–2024): TB deaths, TB hospital discharges, population, altitude and region. |
| `tb_canton_summary.csv` | Pooled 2004–2024 canton-level mortality and hospitalization rates per 100,000, with altitude category. |
| `tb_province_summary.csv` | Province-level deaths, discharges and average annual rates per 100,000, grouped by natural region. |
| `tb_annual_by_sex.csv` | National annual discharge rate and in-hospital case-fatality by sex. |
| `tb_determinants_case_fatality.csv` | Determinants of in-hospital death: case-fatality, crude and adjusted odds ratios (logistic regression). |
| `tb_yll_by_altitude.csv` | Years of life lost (YLL) and YLL per 100,000 by ISMM altitude category. |

See **`DATA_DICTIONARY.md`** for variable definitions.

## Important notes
- Rates are per **100,000 population**; ICD-10 A15–A19 throughout.
- **2005 hospital discharges** were recorded only at the national level (3,365), not by canton; therefore the `tb_hospital_discharges` column is 0 for 2005 in `tb_canton_year_sex.csv`, and canton/province-level hospitalization rates exclude 2005. The complete national discharge total 2004–2024 is **50,234**.
- Altitude categories: **ISMM** four-level (Low <1,500 m; Moderate 1,500–2,500 m; High 2,500–3,500 m; Very high ≥3,500 m) and a **dichotomous** threshold (<2,500 vs ≥2,500 m).
- Regions: Coast, Sierra (Highlands), Amazon, Galápagos.

## How to reproduce
All rates are reproducible from `tb_canton_year_sex.csv` (e.g., mortality rate = `tb_deaths` / `population` × 100,000, aggregated over the desired strata).

## Citation
If you use these data, please cite the manuscript above and INEC as the original data source.

## License
Released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license (see `LICENSE`).
