# 🎮 Steam Market Analysis: Portfolio Project for Data Science Internship

This repository is a portfolio project that demonstrates an end-to-end data cleaning workflow for Steam game data. I am using a large Kaggle-derived dataset in `data/raw/games.csv` and building a clean version for exploratory analysis and visualization.

The goal is to show practical data engineering, feature creation, and business-focused analysis that would be useful for a data science internship application.

---

## 🎓 Learning Goals

* Build real Python and `pandas` skills by working with a large Kaggle dataset.
* Practice data cleaning, feature engineering, and dataset export for downstream analysis.
* Learn how to turn raw Steam data into a format suitable for visualization and reporting.
* Document the process clearly so this project can support a resume and portfolio review.

---

## 🎯 Project Overview

This project is structured around three phases:

1. **Data Cleaning & Feature Engineering:** Use Python and `pandas` to clean the Kaggle game dataset, normalize release dates, compute review metrics, and prepare the data for analysis.
2. **Analysis & Visualization:** Use the cleaned CSV with tools like Tableau or Python plotting to answer market questions about pricing, genres, and player interest.
3. **Presentation & Portfolio Polish:** Document the process, include visuals, and present business insights clearly.

---

## 🛠️ Tech Stack

* **Environment:** VS Code, Jupyter Notebooks, Python
* **Data Cleaning:** `pandas`, `numpy`
* **Visualization:** Tableau (planned) or Python visualization libraries
* **Version Control:** Git, GitHub

---

## 🚀 Current Progress

### Setup & Infrastructure
- [x] Create professional repository structure.
- [x] Configure Python virtual environment.
- [x] Add `.gitignore` to keep large raw data files out of Git.
- [x] Use a Kaggle-derived Steam dataset in `data/raw/games.csv` for development.

### Phase 1: Python & Pandas Cleaning
- [x] Load Kaggle CSV into Jupyter Notebook.
- [x] Inspect dataset shape, columns, and missing values.
- [x] Convert release date strings to datetime format.
- [x] Engineer a `Release year` feature.
- [x] Compute `Total reviews` from `Positive` and `Negative` counts.
- [x] Create `Review score ratio` to capture review sentiment.
- [x] Create `Is free` based on price values.
- [x] Compute `Platform counts` from Windows/Mac/Linux availability.
- [x] Export cleaned data to `data/clean/cleaned_games.csv`.

### Phase 2: Tableau Dashboards (planned)
- [ ] Connect Tableau to the clean CSV.
- [ ] Build a dashboard for pricing vs. popularity.
- [ ] Build a trend dashboard for genres and tags over time.
- [ ] Publish to Tableau Public.

### Phase 3: Final Polish
- [ ] Add dashboard screenshots or GIFs to this README.
- [ ] Write up key business insights from the analysis.
- [ ] Clean up notebook comments and narrative for portfolio review.

---

## 📁 Data Files

* `data/raw/games.csv` — Kaggle-derived Steam game dataset used for cleaning.
* `data/clean/cleaned_games.csv` — Cleaned output produced by the notebook.

---

## ✅ What I Learned

* How to load and inspect large CSV data with `pandas`.
* How to convert raw date strings into datetime values inside a notebook.
* How to create new features like `Release year`, `Total reviews`, `Review score ratio`, `Is free`, and `Platform counts`.
* How to export cleaned data for analysis and visualization.
* How to write a project as a portfolio story while learning practical data science skills.

---

## Notes

This repo is intended as a portfolio project, so the README and notebook are written to show the process and the skills used. The current dataset is a practical working version from Kaggle, not the original nested JSON source, because the raw data is very large and I am building the pipeline step by step.
