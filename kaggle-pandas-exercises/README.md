# Pandas Exercises: Kaggle Learn

Solutions to the hands-on exercises of the free [Kaggle Learn: Pandas](https://www.kaggle.com/learn/pandas) course, collected in one notebook. It covers the core pandas workflow on real datasets: creating and reading data, selecting and filtering, summarizing, grouping, cleaning, and combining tables.

The exercise statements belong to Kaggle. The solutions are my own.

## What is covered

| # | Section | Main tools |
|---|---|---|
| 1 | Creating, Reading and Writing | `pd.DataFrame`, `pd.Series`, `pd.read_csv` |
| 2 | Indexing, Selecting and Assigning | `loc`, `iloc`, boolean masks, `isin` |
| 3 | Summary Functions and Maps | `median`, `unique`, `value_counts`, `idxmax`, `map`, `apply` |
| 4 | Grouping and Sorting | `groupby`, `agg`, `sort_values`, multi-level groupby |
| 5 | Data Types and Missing Values | `dtype`, `astype`, `isna`, `fillna` |
| 6 | Renaming and Combining | `rename`, `rename_axis`, `pd.concat`, `join` |

## Datasets

| Dataset | Used in |
|---|---|
| [Wine Reviews](https://www.kaggle.com/datasets/zynicide/wine-reviews) (150k and 130k v2 files) | Sections 1-6 |
| [Things on Reddit](https://www.kaggle.com/datasets/residentmario/things-on-reddit) | Section 6 |
| [Powerlifting Database](https://www.kaggle.com/datasets/open-powerlifting/powerlifting-database) | Section 6 |

The data is not stored in this repository. See [`data/README.md`](data/README.md) for where to put each file.

## Selected results

Computed on the Wine Reviews 130k (v2) dataset, 129,971 reviews in total:

- The median score is **88** points.
- Reviews cover **43 countries**. The US leads with 54,504 reviews, followed by France (22,093) and Italy (19,540).
- The most prolific reviewer is `@vossroger` with 25,514 reviews.
- "fruity" appears in 9,090 descriptions, "tropical" in 3,607.
- The best points-to-price bargain is *Bandit NV Merlot (California)*.
- The most common country and variety pair is US Pinot Noir (9,885 reviews).
- 8,996 reviews have no price, and 21,247 have no `region_1`.
- Anne Krebiehl MW gives the highest average score (about 90.6).

## Repository structure

```
kaggle-pandas-exercises/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md            # where to put the datasets
└── notebooks/
    └── 01_pandas_exercises.ipynb
```

## Getting started

```bash
git clone https://github.com/<your-username>/kaggle-pandas-exercises.git
cd kaggle-pandas-exercises

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab
```

Download the datasets as described in [`data/README.md`](data/README.md), then open `notebooks/01_pandas_exercises.ipynb` and run it top to bottom. Paths in the notebook are relative to the `notebooks/` folder.

The saved outputs were produced with a recent pandas 3.x release. With pandas 2.x the results are the same, but some displays differ slightly (for example `object` instead of `str` as a dtype).

## Credits

- Exercises: [Kaggle Learn, Pandas](https://www.kaggle.com/learn/pandas).
- Data: the Kaggle datasets listed above, each under its own license.
