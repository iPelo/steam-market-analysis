# 🎮 Steam Market Analysis: From Messy Data to Business Insights

Welcome to my active workspace! 

I am currently building this project to showcase an end-to-end data pipeline. My goal is to step away from "pre-cleaned toy datasets" and tackle the messy reality of raw, nested JSON data. I am analyzing the **FronkonGames Steam Dataset** (over 85,000+ games) to uncover trends in the PC gaming market, optimal pricing strategies for indie developers, and genre popularity.

This README is currently acting as my personal development notebook and progress tracker. 

---

## 🎯 The Master Plan

This project is broken down into three core phases:

1. **The Dirty Work (Data Engineering & Cleaning):** Use Python and `pandas` to untangle nested JSON objects, split comma-separated tags, engineer new features (like review-score ratios), and handle missing values. 
2. **The Visual Story (Data Visualization):** Connect the cleaned dataset to Tableau to build interactive dashboards that answer real-world business questions.
3. **The Presentation:** Polish this repository so it serves as a clear, professional showcase of my data skills.

---

## 🛠️ Tech Stack

* **Environment:** VS Code, Jupyter Notebooks, Python Virtual Environment (`venv`)
* **Data Cleaning:** Python, `pandas`, `numpy`
* **Visualization:** Tableau
* **Version Control:** Git, GitHub

---

## 🚀 Progress Tracker

Here is a live look at where I am in the development process:

### Setup & Infrastructure
- [x] Create professional repository structure.
- [x] Configure Python virtual environment.
- [x] Set up strict `.gitignore` to prevent pushing 85k+ row raw data files.
- [x] Download and connect the FronkonGames raw JSON dataset.

### Phase 1: Python & Pandas Cleaning
- [ ] Load JSON data into Jupyter Notebook.
- [ ] Explode nested dictionaries and arrays (Genres, Tags, Categories).
- [ ] Clean pricing data (Handle "Free to Play" vs. missing values).
- [ ] Engineer a `Review_Score_Ratio` feature.
- [ ] Handle missing release dates and format them for time-series analysis.
- [ ] Export final `steam_cleaned_data.csv`.

### Phase 2: Tableau Dashboards
- [ ] Connect Tableau to the clean CSV.
- [ ] Build "Hit Maker" Dashboard (Price vs. Peak Concurrent Users).
- [ ] Build "Trend Analysis" Dashboard (Genre/Tag explosions over the last 5 years).
- [ ] Publish to Tableau Public.

### Phase 3: Final Polish
- [ ] Add Tableau Dashboard screenshots and GIFs to this README.
- [ ] Write up "Key Business Insights" discovered during the analysis.
- [ ] Ensure clean code comments in the Jupyter Notebook.

---

*Note: The raw datasets are ignored in this repository due to size and licensing. To replicate this environment, download the raw data from Kaggle and place it in `data/raw/`.*