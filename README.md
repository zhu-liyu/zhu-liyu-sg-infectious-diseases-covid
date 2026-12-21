[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zhu-liyu/zhu-liyu-sg-infectious-diseases-covid/blob/main/analysis.ipynb)

# Which Infectious Diseases Fell During Singapore's COVID-19 Measures?

A small data analysis project using Singapore's weekly notifiable disease data, 2012–2022.

## Question

In 2020 and 2021, which notifiable infectious diseases had fewer reported cases than usual, which
stayed the same, and which went up?

## Data

- **Source:** Ministry of Health, *Weekly Infectious Disease Bulletin Cases*, published on data.gov.sg
- **Dataset id:** `d_ca168b2cb763640d72c4600a68f9909e`
- **Page:** https://data.gov.sg/datasets/d_ca168b2cb763640d72c4600a68f9909e/view
- **Downloaded:** 21 December 2026 (20,070 rows, 2012-W01 to 2022-W52)
- **Licence:** Singapore Open Data Licence

Details of the download, including the SHA-256 checksum, are in [`data/SOURCE.md`](data/SOURCE.md).

## What is in this folder

| Path | What it is |
|---|---|
| `analysis.ipynb` | The whole analysis, step by step (8 steps, each with a short explanation) |
| `data/raw/` | The raw data file, exactly as downloaded |
| `tables/` | CSV tables written by the notebook (every number in the report comes from one of these or from a notebook cell) |
| `figures/` | The four figures (PNG, 200 dpi) |
| `brief/` | A two-page report (`brief.pdf`) |

## How to run it on Google Colab

1. Click the **Open in Colab** badge at the top of this page. (Or go to https://colab.research.google.com,
   choose **File → Open notebook → GitHub** or **Upload**, and open `analysis.ipynb`.)
2. Choose **Runtime → Run all**.

That is all. The notebook only uses `pandas` and `matplotlib`, which Colab already has. If the data file
is not next to the notebook (for example when you open only the notebook from GitHub), cell `[0.2]`
downloads it again from data.gov.sg (about 20 seconds), and cell `[0.3]` checks whether it is the same
file as the one used here.

To run it on your own computer instead: install Python with `pandas` and `matplotlib`, open the notebook
in Jupyter from this folder, and run all cells.

## Main findings

1. Of the 18 diseases with enough cases to compare, **10 had fewer reported cases in 2020 than in any
   year from 2012 to 2019**, 6 stayed inside their usual range and 2 were higher.
2. **Invasive pneumococcal disease** fell from a 2015–2019 average of 137.6 cases a year to 44 in 2020
   (−68.0%) and 32 in 2021 (−76.7%). Measles and pertussis fell by more than 85% in 2020.
3. **Dengue went the other way:** 35,315 cases in 2020 (matching the number published by NEA), 279.4%
   above the 2015–2019 average. Campylobacter enteritis was the only other disease above its usual range.

## Limitations

1. **These are reported cases, not infections.** Fewer people visited doctors during the Circuit Breaker,
   so some of the fall may be fewer tests and reports, not fewer infections.
2. **Reporting rules change over time.** HFMD shows 0 cases every week from 2019 because it stopped being
   a notifiable disease, not because it disappeared. HFMD and Encephalitis (all zeros after 2016-W35)
   are left out of the comparisons.

## References

See the reference list in `brief/brief.pdf`.
