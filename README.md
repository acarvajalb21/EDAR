# Healthcare Access in Atlántico, Colombia: R Report and Shiny App

*[Versión en español](README.es.md)*

**Question:** among people who reported a health problem in the 30 days before the 2018 census, without hospitalization, which patterns appear in their route to care, and how far does the data support classifying them?

[![Read the report](https://img.shields.io/badge/Read%20the%20report-Bookdown-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://acarvajalb21.github.io/EDAR/)
[![Open the Shiny app](https://img.shields.io/badge/Open%20the%20app-Shiny-0b3a5c?style=for-the-badge&logo=rstudioide&logoColor=white)](https://shiny-salud-atlantico-409319239507.us-east1.run.app/)
[![Python version](https://img.shields.io/badge/Python%20version-EDAPYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/acarvajalb21/EDAPYTHON)

<table>
  <tr>
    <td width="50%"><a href="https://shiny-salud-atlantico-409319239507.us-east1.run.app/"><img src="assets/readme/shiny-app.png" alt="Shiny app home screen"></a></td>
    <td width="50%"><a href="https://acarvajalb21.github.io/EDAR/"><img src="figuras/09_mapa_acceso_municipal.png" alt="Map of formal healthcare access by municipality in Atlántico"></a></td>
  </tr>
  <tr>
    <td><sub>Shiny app (interface in Spanish). It starts on demand and may take about 10 seconds to open.</sub></td>
    <td><sub>Formal healthcare access by municipality, built with ggplot2.</sub></td>
  </tr>
</table>

## Key results

- **136,034 people** in the analytic cohort; **28,650 (21.06%)** fell outside the defined formal route to care.
- Of these, only 1,907 went to their insurer (EPS) and were not treated. The rest reported another main action or none, so the 21.06% is **not** a rate of denied care or unmet medical need.
- The model is retrospective and validated only within the 2018 census. It should not inform decisions about individuals.

## What is in this repository

| Path | Contents |
|---|---|
| `index.Rmd`, `01`–`09-*.Rmd` | Bookdown chapters |
| [`shiny_salud/`](shiny_salud/) | Shiny app in R, tests, Dockerfile, Cloud Run scripts |
| `data/`, `figures/` | Aggregated tables and charts |
| `scripts/` | Aggregate preparation and audit |
| `ml_salud/` | Copy of the Python model pipeline, maintained in EDAPYTHON |
| `docs/` | Published report |
| `dashboard/`, `EDA_acceso_salud_Atlantico_CNPV2018.Rmd` | Previous versions, kept for reference |

## Build the report

Install R, Pandoc, and the `bookdown`, `rmarkdown`, and `knitr` packages, then run from the repository root:

```bash
Rscript build_bookdown.R
```

Regenerating tables from scratch also requires Python and the four CNPV 2018 files for department 08 from [DANE](https://microdatos.dane.gov.co/catalog/643). Individual records are not stored in this repository.

## Authors

Joint academic project by Alejandro Carvajal and Mateo Chang, Universidad del Norte.

Data: [DANE, CNPV 2018](https://microdatos.dane.gov.co/catalog/643).
