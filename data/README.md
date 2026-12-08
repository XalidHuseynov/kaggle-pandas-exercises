# Data

The datasets are not committed to the repository (see `.gitignore`). Download them from Kaggle and place them as shown below.

```
data/
├── wine-reviews/
│   ├── winemag-data_first150k.csv
│   └── winemag-data-130k-v2.csv
├── things-on-reddit/
│   ├── gaming.csv
│   └── movies.csv
└── powerlifting_v1/            # created automatically by the notebook
    ├── meets.csv
    └── openpowerlifting.csv
```

## Wine Reviews

Dataset page: <https://www.kaggle.com/datasets/zynicide/wine-reviews>

Download it from the website and unzip the two CSV files into `data/wine-reviews/`, or from Python (run it from the repository root):

```python
import kagglehub
kagglehub.dataset_download("zynicide/wine-reviews", output_dir="data/wine-reviews")
```

## Things on Reddit

Dataset page: <https://www.kaggle.com/datasets/residentmario/things-on-reddit>

The archive stores one CSV per subreddit. Copy `gaming.csv` (from `top-things/reddits/g/`) and `movies.csv` (from `top-things/reddits/m/`) into `data/things-on-reddit/`.

## Powerlifting Database

Dataset page: <https://www.kaggle.com/datasets/open-powerlifting/powerlifting-database>

Nothing to do here. The notebook downloads it with `kagglehub` into `data/powerlifting_v1/` the first time you run the section.

## Kaggle access

`kagglehub` may ask you to log in to Kaggle on the first download. See the [kagglehub documentation](https://github.com/Kaggle/kagglehub) for authentication options.
