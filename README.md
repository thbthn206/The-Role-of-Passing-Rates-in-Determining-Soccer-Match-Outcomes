# Empirical Data Analysis: Passing Efficiency & Match Outcomes in the 1. Bundesliga

This repository contains the statistical analysis report investigating how team passing accuracy (`passing_quote`) relates to match outcomes (wins, losses, and draws) in Germany's premier football league, the **1. Bundesliga**.

## Overview
* **Objective:** Evaluate whether winning teams achieve significantly higher passing rates than losing teams, and test whether passing rate differentials vary between decided matches and draws.
* **Methodology:** Performed data cleaning (handling missing records such as `game_id` 139), exploratory data analysis (mean, standard deviation, range, box plots, histograms), and two-sample $t$-tests (`scipy.stats.ttest_ind`).
* **Key Findings:**
  * **Winners vs. Losers:** Winning teams recorded a significantly higher mean passing rate (**81.08%**, $SD = 8.06$) than losing teams (**79.26%**, $SD = 5.14$), confirmed by a two-sample $t$-test ($t = 2.03, p = 0.0437$).
  * **Decided Games vs. Draws:** No statistically significant difference was found in expected passing rate differentials between games with a winner and draws ($t = 0.44, p = 0.6587$), indicating that factors beyond possession efficiency drive draw outcomes.

## Repository Contents
* `The Role of Passing Rates in Determining Soccer Match Outcomes.pdf` – Full analytical report covering problem formulation, statistical methodology, hypothesis testing results, and strategic recommendations.

## Tech Stack
`Python` · `Pandas` · `SciPy` · `Matplotlib`
