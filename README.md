# E. coli Infection Alarm

**Detecting unusually high monthly E. coli bloodstream infection counts in English NHS hospitals, comparing simple statistical rules with unsupervised machine learning.**


## What is this project?

*Escherichia coli* (E. coli) is normally harmless in the gut, but when it enters the bloodstream (bacteremia) it can cause sepsis. Hospitals in England must report these cases, and the UK Health Security Agency (UKHSA) publishes monthly counts for each NHS acute trust.

This project asks one question:

> **Did any hospital have an unusually high number of E. coli bloodstream infections in a given month, compared with its own normal level?**

I compare five ways of answering it, two simple rules and three machine-learning models, and look at where they agree.

A flag means "worth a closer look". It does **not** prove an outbreak: spikes can also come from changes in testing, reporting or chance.

## Data

- **Source:** UKHSA, *Mandatory surveillance of E. coli bacteraemia, monthly counts by NHS acute trust*, October 2023 to October 2024.
- **Content:** One row per hospital trust, one column per month, total reported cases.
- **Link:** https://www.gov.uk/government/statistics/e-coli-bacteraemia-monthly-data-by-location-of-onset

## Methods

| Method | Type | Idea |
|---|---|---|
| Z-score | Statistical rule | Is this month far above the hospital's own average? |
| Rolling mean | Statistical rule | Is this month far above the previous 3 months? |
| Isolation Forest | Machine learning | Is this month easy to separate from the rest with random splits? |
| Local Outlier Factor | Machine learning | Is this month in a much emptier area than its neighbours? |
| One-Class SVM | Machine learning | Is this month outside the region learned as "normal"? |

No labelled outbreaks exist, so all machine-learning models are **unsupervised**. Only unusually **high** counts raise alarms. Where several methods flag the same hospital-month, the alarm is more trustworthy.


## Limitations

- Only about 12 to 13 months per hospital, so averages and seasonal effects are hard to estimate.
- No list of true outbreaks, so I cannot say which method is "best", only how they differ.
- Contamination and threshold values are my choices, not learned from data.
- The data counts all E. coli bloodstream infections, not antibiotic resistance.
- UKHSA states this data is not a basis for comparing trusts, so each hospital is compared only with **itself**.
