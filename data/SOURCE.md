# Data source

| Item | Value |
|---|---|
| Dataset | Weekly Infectious Disease Bulletin Cases |
| Publisher | Ministry of Health (MOH), Singapore, via data.gov.sg |
| Dataset id | `d_ca168b2cb763640d72c4600a68f9909e` |
| Dataset page | https://data.gov.sg/datasets/d_ca168b2cb763640d72c4600a68f9909e/view |
| Coverage | 2012-W01 to 2022-W52 ("Data from Jan 2012 to Dec 2022" on the dataset page) |
| Dataset "last updated" (dataset page) | 06 Jun 2024 |
| Licence | Singapore Open Data Licence |
| Downloaded | 21 December 2026 (Singapore time) |
| Download URL | `https://data.gov.sg/api/action/datastore_search?resource_id=d_ca168b2cb763640d72c4600a68f9909e&limit=5000&offset=<n>` with `<n>` = 0, 5000, 10000, 15000, 20000; 3-second pause between requests |
| File | `data/raw/WeeklyInfectiousDiseaseBulletinCases.csv` |
| Rows | 20,070 data rows (plus 1 header row) |
| Columns | `epi_week`, `disease`, `no._of_cases` (as given by the API, in that order) |
| Line endings | LF (`\n`), UTF-8 |
| SHA-256 | `536e931979830a311c29de2891b9df7066fe8bdffa5af4987bdab27bbd151705` |

## How the file was made

The file was written by the download function in `analysis.ipynb` (cell `[0.2]`), which asks the
API for 5,000 rows at a time until all 20,070 rows are in, then saves the three columns with pandas.
A separate download made the same day with a different script gave exactly the same rows in the same
order (checked line by line).

If you run the notebook without this file (for example on a fresh Google Colab session), cell `[0.2]`
downloads the data again, and cell `[0.3]` compares the new file with the SHA-256 above. If they
differ, data.gov.sg has probably updated the dataset and some numbers may change.

## Suggested citation

Ministry of Health. *Weekly Infectious Disease Bulletin Cases* [Dataset]. data.gov.sg.
Dataset id d_ca168b2cb763640d72c4600a68f9909e. Last updated 6 June 2024. Retrieved 21 December 2026 from
https://data.gov.sg/datasets/d_ca168b2cb763640d72c4600a68f9909e/view
