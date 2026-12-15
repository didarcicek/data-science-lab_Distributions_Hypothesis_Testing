# Data Science Lab: Probability Distributions, Hypothesis Testing and Confidence Intervals

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/didarcicek/data-science-lab_Distributions_Hypothesis_Testing/blob/main/Data_Science_Lab_Distributions_Hypothesis_Testing.ipynb)



**The question behind the whole lab:** *Is the difference I see real, or could it be just chance?*

## Contents

| Part | Topics |
| --- | --- |
| 1. Probability distributions | Random variables, population vs. sample, mean / variance / standard deviation, PMF / PDF / CDF, binomial, normal (Gaussian), z-scores, uniform |
| 2. Bridge | Standard error: why averages vary less than single values |
| 3. Hypothesis testing | Z test vs. T test, reading the Z and t tables, three worked examples |
| 4. Confidence intervals | Intervals for a mean and for a difference of means, link to hypothesis tests |

### Worked examples

- **Z test:** mechanical aptitude scores (one-sample, right-tailed, α = 0.01)
- **One-sample T test:** how long does an exam take? (two-tailed, α = 0.05)
- **Two-sample T test:** Method A vs. Method B (pooled, one-tailed, α = 0.05)

## How to run

**Easiest:** click the **Open in Colab** badge above. Nothing to install.

**Locally:**

    pip install numpy scipy matplotlib pandas jupyter
    jupyter notebook Data_Science_Lab_Distributions_Hypothesis_Testing.ipynb

## Requirements

Python 3, `numpy`, `scipy`, `matplotlib`, `pandas`
