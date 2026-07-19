# Alumni Data Cleaning & Analysis

Data cleaning and exploratory analysis of a university alumni dataset — decoding enrichment-service demographic codes, joining fields, and analyzing giving-capacity indicators by major and geography.

> **⚠️ Synthetic data notice:** This project was originally built as my MBA capstone at Louisiana Christian University, using real alumni records. That data is confidential and cannot be published publicly (it includes personal information covered by FERPA and third-party data licensing agreements). This repo uses a **randomly generated synthetic dataset** built to match the exact structure and coding format of the original — same column names, same encoded values, same data types. The cleaning logic, analysis approach, and code are identical to the original project. Only the underlying data values are fake, so the specific numbers and charts here do not represent real people or a real institution.

## The Problem

Universities receive alumni and prospect data from third-party enrichment services in a coded format — income, net worth, homeownership, and years-at-residence are represented as single letters rather than readable values. Before this data can be used for anything (fundraising segmentation, outreach targeting, reporting), it has to be decoded, cleaned, and joined with academic records (major, GPA, graduation year).

## Approach

1. Loaded the raw joined dataset (academic records + enrichment-service demographic codes).
2. Built lookup dictionaries to decode each coded field (age brackets, income brackets, net worth brackets, home value, years-at-residence, homeownership status, marital status).
3. Applied the decoding across the full dataset and exported a cleaned version.
4. Analyzed graduate counts by major.
5. Cross-referenced net worth against major and graduation year to identify which academic programs produce the highest concentration of high-net-worth alumni — useful for fundraising/development prioritization.
6. Aggregated alumni counts by state to understand geographic distribution.

## Results (synthetic data)

**Graduates by major** — shows program size distribution across the dataset:

![Graduates by Major](screenshots/graduates_by_major.png)

**High net-worth alumni ($1M+) by major and graduation year** — surfaces which programs have historically produced the highest concentration of high-net-worth graduates:

![High Net Worth by Major](screenshots/high_networth_by_major.png)

**Geographic distribution** — alumni counts by state of residence (top 15):

![Alumni by State](screenshots/alumni_by_state.png)

The original project also built this geographic view as an interactive Tableau dashboard; this repo includes the underlying `state_alumni_counts.csv` if you'd like to rebuild that in Tableau or another BI tool.

## Tools

- Python, pandas, matplotlib
- Excel (source format for the joined dataset)
- Tableau (original geographic dashboard)

## Run it yourself

```bash
pip install pandas matplotlib openpyxl
jupyter notebook AlumniDataAnalysis.ipynb
```

`joined_synthetic.xlsx` (the fake input dataset) is included in this repo.
