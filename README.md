# MetaSearch: A Metasearch Engine with Learning-to-Rank

A metasearch engine that aggregates results from multiple search engines and explores methods for improving result ranking using rank aggregation, feature-based scoring, and learning-to-rank techniques.

## Overview

Conventional search engines return independently ranked lists of results. MetaSearch combines results from multiple sources, identifies duplicate URLs, extracts ranking and content-related features, and experiments with alternative ranking strategies.

The project also includes a click-logging pipeline to collect user interaction data, which can be used to investigate how observed preferences can inform ranking models.

## Key Components

### 1. Metasearch and Result Aggregation
- Retrieve search results from multiple search engines through SerpApi.
- Merge result lists using canonicalized URLs to identify duplicates.
- Preserve individual search-engine rankings and associated result metadata.

### 2. Ranking Methods
The project implements and explores multiple approaches:

- **Preliminary Ranker:** Combines search-engine result lists through rank-based interleaving.
- **Reciprocal Rank Fusion (RRF):** Aggregates rankings using reciprocal rank scores.
- **RankSVM:** A learning-to-rank approach that uses extracted document features and learned weights to score and order results.

### 3. Feature Engineering
Features used for ranking include:
- Search-engine ranking positions and top-result indicators.
- TF-IDF cosine similarity between the query and document title or URL.
- URL and domain characteristics.
- URL canonicalization to handle tracking parameters and duplicate results.

### 4. Click Logging and Preference Data
- Flask-based click-logging server.
- SQLite storage of search queries, clicked URLs, displayed positions, and timestamps.
- Supporting notebooks and scripts for inspecting click data and experimenting with simulated interactions.

## Technology Stack

- **Languages:** Python
- **Interface:** Streamlit
- **Backend:** Flask
- **Data and numerical computing:** NumPy, Pandas
- **Machine Learning:** scikit-learn
- **Search retrieval:** SerpApi
- **Storage:** SQLite
- **Experiments:** Jupyter Notebooks

## Project Structure

| File | Description |
|---|---|
| `app.py` | Streamlit interface for querying and comparing ranking methods |
| `metasearch.py` | Search retrieval, result aggregation, and ranking algorithms |
| `features.py` | URL canonicalization and feature extraction |
| `click_server.py` | Flask server for handling click events |
| `click_logger.py` | Click-event storage |
| `click_sim.ipynb` | Experiments with simulated user interactions |
| `train.ipynb` | Ranking-model training experiments |
| `inspect_clicklog.ipynb` | Exploration of recorded click data |
| `feature_weights.csv` | Learned feature weights used by the RankSVM ranking pipeline |
| `dataset.json` | Search-result data |
| `preferences.csv` | Preference data for ranking experiments |
| `ground_truth.txt` | Ground-truth data for experiments |

## Setup and Usage

### 1. Clone the repository

```bash
git clone https://github.com/nidoborane/DA5453_Course_Project.git
cd DA5453_Course_Project
```

### 2. Install dependencies

```bash
pip install streamlit flask numpy scikit-learn serpapi
```

### 3. Configure SerpApi

Create a SerpApi account and obtain an API key.

Set it as an environment variable rather than hardcoding it in the source code.

For Git Bash:

```bash
export SERPAPI_KEY="your_api_key"
```

The application code should read this variable using `os.environ["SERPAPI_KEY"]`.

### 4. Run the application

Open two terminals in the project directory.

Terminal 1 — Start the click-logging server:

```bash
python click_server.py
```

Terminal 2 — Start the Streamlit interface:

```bash
streamlit run app.py
```

Open the local URL displayed by Streamlit in your browser.

## Scope

This project explores the intersection of information retrieval, feature engineering, rank aggregation, and learning-to-rank. It provides an experimental framework for studying how results from multiple search engines can be combined and how interaction data can be used to investigate ranking preferences.

---

**Course Project for DA5453 (Learning from Human Preferences)**
