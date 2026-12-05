# SDS 4030 Final Project (Fall 2026)

Regression analysis of `city.mpg` in the car data set. Due Wednesday, December 16 at 11:59 PM.

## Team-specific settings

| Part | Setting |
|------|---------|
| 1  | $H_0: 11\beta_{length} - 100\beta_{curb.weight} + 20\beta_{engine.size} = 5\beta_{compression.ratio} + 20\beta_{horsepower} = 1$ |
| 4  | IRLS variance weights as a function of `length` |
| 8  | Interactions between `drive.wheels` and all quantitative covariates |
| 12 | All pairwise comparisons across `make` |

## Work split

| Half | Contents | Data used |
|------|----------|-----------|
| First  | Data section, Parts 1-7 | Original variables |
| Second | Parts 8-15 | Transformed variables (`car.t`, created at the end of Part 7) |

Part 15 and the overall conclusions are written together.

Part 7 creates the hand-off objects for Parts 8-15:

- `car.t`: `car` plus three new columns: the response `gp100m = 100 / city.mpg` (gallons per 100 miles in the city), `log.engine.size` and `log.price`. The qualitative covariates are unchanged. Select columns with `car.t[, c(response.t, quant.t)]`.
- `response.t = "gp100m"` and `quant.t`: the 13 quantitative covariates of `car.t`.
- `fit.t`: the linear model of `gp100m` on all of `quant.t`.

`symboling` is treated as a quantitative covariate throughout.

## Layout

- `report.Rmd`: YAML, setup, data loading, bibliography; includes each part as a child document
- `report.pdf`: the knitted report (re-knit and commit it again after changing any part)
- `parts/partNN.Rmd`: one file per required question (they run in order and share one R session, so objects from earlier parts are available later)
- `data/car.txt`: the data set
- `references.bib`: bibliography (every consulted source goes here)
- `presentation/slides.pdf`: slides for the 10-minute presentation (17 slides plus 3 appendix slides of R output)
- `presentation/slides.pptx`: the same slides as an editable PowerPoint file (no animations)
- `R/packages.R`: installs required packages

## Usage

```bash
Rscript R/packages.R
Rscript -e 'rmarkdown::render("report.Rmd")'
```

Or open `SDS_4030_Fall2026.Rproj` in RStudio and knit `report.Rmd`.

Pull before you start working and edit only the part files you own to avoid merge conflicts.
