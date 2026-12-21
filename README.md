# Corn Futures: Is Return Variance Higher During the Growing Season?

**Diego Ramirez · FA 541, Applied Statistics with Applications in Finance · Stevens Institute of Technology**

In my section of our team’s four-part study of corn futures, I compared the variance of daily open-to-close log returns across two seasons in each year from 2001 to 2025. The growing season covers May–October. The comparison period combines January–April and November–December of the same year. I also tested whether trading volume, USDA release days, or the 2012 drought explained the difference.

## What I found

| Sample                                        | Growing-season variance gap | 95% confidence interval |
| --------------------------------------------- | --------------------------: | ----------------------: |
| All trading days                              |                       +1.09 |            0.79 to 1.39 |
| Excluding tracked USDA release dates          |                       +0.92 |            0.62 to 1.22 |
| Excluding tracked USDA release dates and 2012 |                       +0.87 |            0.58 to 1.16 |

The gap is the average within-year difference in sample variance, calculated as growing season minus non-growing season and measured in squared percentage points. A separate volume-adjusted model also showed a higher growing-season variance. The gap narrowed when I excluded USDA release days, but it did not disappear. This is an association in a historical sample, not evidence that the growing season or any individual report caused the difference.

## Charts

![Growing-season log return variance was higher in 23 of 25 years from 2001 to 2025. The exceptions were 2020 and 2025.](figures/growing-season-gap-by-year.png)

![All five estimates of the variance gap and their 95% confidence intervals are above zero. The gap falls from 1.09 to 0.87 squared percentage points after excluding tracked USDA dates and 2012.](figures/growing-season-robustness.png)

## Read or reproduce the analysis

- [Analysis in R Markdown](wp2_seasonal_variance/wp2_seasonal_anova.Rmd)
- [USDA release calendar provenance](wp2_seasonal_variance/usda_release_dates.sources.md)

The analysis uses daily CBOT corn futures OHLCV (Yahoo Finance ticker `ZC=F`). The market data are **not** redistributed here. To rerun, place an authorized copy of the study's input at `data/raw/corn_futures_long.csv`. The parser skips three header rows and expects the columns Date, Close, High, Low, Open, Volume, in that order. Different data histories or continuous-contract construction can change the results.

From the repository root, with R, Pandoc, and the R packages `rmarkdown` and `knitr` installed:

```sh
Rscript -e 'rmarkdown::render("wp2_seasonal_variance/wp2_seasonal_anova.Rmd", output_format = "html_document")'
```

Thanks to my FA 541 teammates and Professor Florescu for the help.
