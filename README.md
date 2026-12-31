# Data Analyst Jobs in India: Job Market Analysis

A portfolio project that collects real job postings from the Jooble API, cleans them with Python and pandas, stores them in SQLite, and uses SQL to find out who is hiring and which data roles are actually on offer.

The data is real and messy on purpose. Cleaning it was a large part of the work.

## Status

- Done: data collection, cleaning, SQLite database, SQL analysis, charts, dashboard

## Key findings

- **The search returned mostly loosely related jobs.** Of 205 postings found by searching "data analyst" in India, only 56 (27%) match a data role by title: 15 Data Analyst, 27 Data Engineer, 14 Data Scientist. The other 149 are other jobs that happened to match the search words.
- **A few companies dominate.** Mastercard has 83 postings (40.5%). The top 7 companies together have 138 (67.3%), so any "market" conclusion needs to be read with Mastercard in mind.
- **Top hiring companies:** Mastercard (83), DBS Bank (15), Gramian Consulting (11), Weekday (10), MUFG Bank (8), MoneyLion (6), Fresh Prints (5).
- **Very few postings say entry level.** Judging by the job title, only 4 of 205 postings (2%) are entry level, 93 (45%) are Senior or Lead / Manager, and 108 (53%) do not state a level. "Not stated" does not mean mid-level: some of those could be junior roles whose titles don't say so. Levels come from title keywords, and I checked the Entry and Lead / Manager groups by hand and fixed false matches such as "Data Entry", "Internal Audit" and "Lead Generation".
- **Mastercard shapes the picture.** Without Mastercard, data roles fall from 27% of postings (56 of 205) to 20% (25 of 122), because 37% of Mastercard's own postings are data roles (31 of 83).
- **All 4 entry-level postings are Mastercard's.** Among the other 122 postings, none says entry level in its title.

## Charts

![Role mix](images/role_mix.png)

![Top hiring companies](images/top_companies.png)

![Seniority levels](images/seniority.png)

## Dashboard

![Power BI dashboard](images/dashboard.png)

The Power BI file is in `dashboard/data-analyst-jobs.pbix`. The company filter lets you remove Mastercard and see how the other numbers change.

## Data problems found and how they were handled

| Problem | What I found | What I did |
|---|---|---|
| Wrong country | A second search for "Delhi" returned 67 postings from Michigan, USA (Jooble matched Delhi, Michigan) | Checked the location column and kept only rows with location India |
| Duplicates | Dropping rows with the same title, source and company removed 32 rows, but checking pairs showed they were different postings (different ids, text and dates) | Deduplicate on the unique Jooble id instead |
| Irrelevant roles | Titles with the word "analyst" include AML, KYC and compliance jobs; "data" matches Data Center jobs | Classified roles with a SQL CASE WHEN on the title |
| HTML junk in text | Snippets contained tags, `&nbsp;` and line breaks | Cleaned with regex into a new column, `snippet_clean` |
| API rate limit | HTTP 429 errors when sending too many requests | Added delays, a stop on 429, and a rule to save only when data exists |
| Empty city searches | Searches for Bengaluru, Pune, Mumbai and others returned 0 jobs with status 200 | Cause unknown; no city-level analysis is included |

## Data

- Source: [Jooble](https://jooble.org) job search API
- Search used for the analysed data: keyword `data analyst`, location `India`, pages 1 to 9
- Fields: id, title, location, snippet, salary, source, type, link, company, updated
- Posting dates: last updated between 1 July and 27 August 2026, so this is a snapshot and some listings may no longer be open
- Final table: `Data_Jobs` in `Data/jobs.db`, 205 rows

## Tech stack

Python (`requests`, `pandas`, `sqlite3`, `re`) · SQLite · SQL · Jupyter Notebook · Power BI  Matplotlib

## Project structure

```
data-analyst-jobs-india-analysis/
├── Data/
│   ├── jobs_raw.json            # raw API pull used for the analysis (205 jobs)
│   ├── jobs_raw_v2.json         # second pull: city searches (72 jobs, US postings, not used)
│   └── jobs.db                  # cleaned SQLite database, table Data_Jobs
├── notebooks/
│   ├── 01_fetch_data.ipynb      # API calls, pagination, saving raw JSON
│   ├── 02_clean_parse.ipynb     # merge, dedupe, filter, clean, SQLite, SQL analysis
|   └── 03_charts.ipynb          # charts for role_mix and Top Companies
├── requirements.txt
├── .gitignore
└── README.md
```

## How to run

1. Clone the repository and create a virtual environment.
2. Install the libraries: `pip install -r requirements.txt`
3. To re-fetch data (optional, the raw files are included): create a `.env` file containing `JOOBLE_API_KEY=your_key` and run `notebooks/01_fetch_data.ipynb`. The API limits how fast you can send requests, so do not run it repeatedly.
4. Run `notebooks/02_clean_parse.ipynb` from top to bottom. It rebuilds `Data/jobs.db` from the raw files.

## Limitations

- The snippet field is a truncated preview (about 300 characters), not the full job description. Because of this, no skill-demand analysis is included.
- Role labels come from keywords in the job title, so some jobs are labelled wrongly.
- The data is a snapshot from one source (postings updated 1 July to 27 August 2026) and does not cover the whole job market. It describes what was listed then, not who is hiring today.
- Mastercard makes up 40.5% of the data.
- The API returned nothing for most individual city searches, so there is no city-level analysis.
- Only 5 of 205 postings include a salary (in US dollars), so there is no salary analysis.
