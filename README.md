# Climate-policy-support-depends-as-much-on-beliefs-about-others-opinions-as-on-climate-concern

R code for the analyses in:

Bouman, T., Savin, I., Mlakar, Ž., Smith, E. K., et al. *Climate-policy support depends as much on beliefs about others' opinions as on climate concern.* Manuscript under review.

## Data

This repository contains **code only**. The survey data are from round 1 of the CAPABLE core survey, which covered 19,328 respondents in 13 EU countries in June–August 2024. They are not included here.

- **Data:** Zenodo, <https://doi.org/10.5281/zenodo.18218807>
- **Preregistration:** OSF, <https://osf.io/9dmvh/>
- **Survey description:** Smith, E. K. et al. Climate policy feasibility across Europe relies on the conditional middle. *Nature Climate Change* 16, 433–440 (2026). <https://doi.org/10.1038/s41558-026-02562-8>

## Contents

| File | Purpose |
|---|---|
| `analysis_jointpaper2_v9.Rmd` | Data preparation, regressions, exact Shapley decompositions and clustering. Reproduces every figure and table of the article and its Supplementary Information, and lists every number quoted in the text. |

## How to run

1. Download the survey data from Zenodo.
2. Set the two parameters in the YAML header of the `.Rmd`:
   - `data_dir`: the folder that contains the data file
   - `data_file`: the file name (`.sav` or `.csv`)
3. Knit the file in R, for example with `rmarkdown::render("analysis_jointpaper2_v9.Rmd")`. Missing packages are installed automatically via `pacman`.

Outputs are written to:

- `outputs/tables/` (Excel files, plus one combined workbook `All_tables.xlsx`)
- `outputs/figures/` (`.pdf` and `.png`)

The Shapley values are computed exactly over all subsets of the 16 predictors. On a standard laptop the full document knits in a few minutes.

## Contact

Ivan Savin (isavin@escp.eu) 
