# Data Analyst Jobs — India Market Analysis

Analyzing real data analyst job postings in India to understand current hiring
patterns and skill demand, built as a portfolio project while job-hunting for a
data analyst internship.

## Goal

Pull live job posting data via API, clean it, load it into SQL, and find real
patterns in who's hiring and what roles look like right now — using messy,
real-world data instead of a pre-cleaned tutorial dataset.

## Status
In progress. Data pipeline (fetch → clean → SQLite) is complete. EDA and Power BI
dashboard are next.

## Key findings so far
- Collected 205 job postings for "data analyst" roles across India via the Jooble API.
- Found and removed 32 duplicate postings (deduplicated on title + source + company),
  leaving 173 clean rows.
- Top hiring companies: Mastercard (73), DBS Bank (14), MUFG Bank (8), Weekday (7),
  Gramian Consulting (7).
- Identified that the API's job description field is a truncated preview, not the
  full text — noted as a limitation affecting any skill-mention analysis on that field.

## Tech stack
Python (`requests`, `pandas`, `sqlite3`) · SQLite · Jupyter Notebook · Power BI 

## Project structure
```
data-analyst-jobs-india-analysis/
│
├── Data/
│   ├── jobs_raw.json               # raw API pull
│   └── jobs.db                      # cleaned SQLite database (table: data_jobs)
│
├── notebooks/
│   ├── 01_fetch_data.ipynb         # API fetch + pagination
│   └── 02_clean_parse.ipynb        # cleaning, dedup, SQLite load, SQL queries
│
├── venv/                           
├── .env                             
├── README.md
|                                   
├── requirements.txt
└── .gitignore
```


