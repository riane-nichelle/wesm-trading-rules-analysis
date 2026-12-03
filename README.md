# Alternative Trading Rules Analysis
This repository contains R code for exploratory analysis, statistical comparison, and data visualization for the analysis on WESM Trading Rules, examining participant demographics, offer-to-clearing price alignment, price dispersion across trading rounds, non-parametric differences between treatment groups, and price trajectories over time.

## Key Analyses Included
* **Spot Market (`sm`) Analysis:**
  * Calculates offer-equals-clearing frequency (`v_4 == v_6`) across rounds 6–35 for spot treatments (`sm1` and `sm2`).
  * Computes offer-price standard deviations (`v_4`) across rounds 1–20 by treatment and participant.
  * Runs asymptotic Wilcoxon rank-sum tests (`coin::wilcox_test` and `rstatix::wilcox_test`) comparing clearing prices (`v_6`) across treatments.
  * Generates `ggplot2` quartile/range candlestick plots (25th–75th percentiles, min–max wicks, and median markers) for offer-price variability (`v_4`) and line plots for average clearing prices (`v_6`) across rounds.
* **Forward Market (`fm`) Analysis:**
  * Computes percentage differences between period-ahead (`v_13`) and real-time (`v_4`) offers across rounds 6–35 and treatment sub-groups (`fm0`, `fm1`, `fm2`).
  * Calculates clearing-price standard deviations (`v_6`) across rounds 6–35.
  * Performs Wilcoxon rank-sum tests comparing period-ahead clearing prices (`v_14`), real-time clearing prices (`v_6`), and `v_14` vs. `v_6` across treatments.
  * Evaluates offer-equals-clearing frequencies across rounds 6–35 for both period-ahead (`v_13 == v_14`) and real-time (`v_4 == v_6`), mean offers/clearing prices by round windows (`r1to10`, `r6to35`, `r31to40`), and candlestick/line plots (`v_4`, `v_13`, `v_14`, `v_6`).
* **Short-Sell Market (`fs`) Analysis:**
  * Summarizes average percentage capacity offered (`v_41`) across treatments (`fs0`, `fs1`, `fs2`) and player size subsets (`v_21`, `v_22`, `small`, `supersmall`).
  * Computes clearing-price standard deviations (`v_6` and `v_14`) by treatment group.
  * Runs Wilcoxon rank-sum tests comparing `fm` vs. `fs` clearing prices (`v_14`, `v_6`), `v_13` vs. `v_14`, `v_4` vs. `v_6`, and round earnings (`v_20`) for small and big players.
  * Reports average offer and clearing prices across period windows and generates candlestick and average clearing-price plots.

## Tools & R Packages
* **Language:** R
* **Packages:** `foreign`, `dplyr`, `coin`, `tidyverse`, `devtools`, `ggpubr`, `rstatix`, `ggplot2`
