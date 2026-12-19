# Rakuten product classification

Predict a product's category from its title, description and image.

Step 1 (data exploration) is done: [report](reports/exploration_report.md).

![Products per category](reports/figures/01_category_distribution.png)

![Missing descriptions](reports/figures/02_missing_descriptions.png)

## Setup

Python 3.11 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Data

Download it from the [challenge page](https://challengedata.ens.fr/challenges/35), unzip the images and use this layout:

```
data/raw/
├── X_train_update.csv
├── X_test_update.csv
├── Y_train_CVw08PX.csv
└── images/image_train/
```

## Run

```bash
python -m src.visualization.visualize
jupyter notebook notebooks/1.0-exploration-dataviz.ipynb
```
