# Swiggy Restaurant Listings | Exploratory Data Analysis

**Pratap Singh — Data Analytics Portfolio** · [GitHub](https://github.com/Pratapsingh781) · [LinkedIn](https://www.linkedin.com/in/pratap-singh-8b6273291/)

Independent exploratory analysis of a historical restaurant-listing dataset across nine Indian cities using Python, Pandas, Matplotlib and Seaborn. This is a portfolio project, not employment with or commissioned work for Swiggy.

## Notebook

[Open the analysis notebook](Swiggy_EDA.ipynb) to view freshly executed tables and regenerated charts. The included matching public [swiggy.csv](data/swiggy.csv) was recovered from a public mirror of the [Swiggy Restaurants dataset by Abhijit Dahatonde](https://www.kaggle.com/datasets/abhijitdahatonde/swiggy-restuarant-dataset). Its 8,680 × 10 shape, preview, descriptive statistics and city-level aggregates match the original notebook outputs. All 24 code cells were freshly executed in a Python headless notebook-compatible runner against this copy. The original local CSV was unavailable, so byte-for-byte identity with it cannot be proven. See [data provenance](data/README.md).

## Dataset and verified results

| Metric | Verified result |
|---|---:|
| Listings | 8,680 |
| Columns | 10 |
| Cities | 9 |
| Median price | ₹300 |
| Mean price | ₹348.44 |
| Median rating | 3.9 |
| Mean rating | 3.66 |
| Median reported delivery time | 53 min |
| Mean reported delivery time | 53.97 min |
| Exact duplicate rows | 0 |
| Null cells | 0 |
| Unique IDs | 8,680 |
| Zero-price records | 5 |

Fields include ID, restaurant name, area, city, reported price, average rating, total ratings, food-type labels, address and reported delivery time. The grain is a listing with a unique source ID, not a confirmed unique restaurant business. Five zero-price listings are retained for investigation.

## City comparison (verified notebook output)

| City | Listings | Mean rating | Mean price (₹) | Mean reported delivery time (min) |
|---|---:|---:|---:|---:|
| Kolkata | 1,346 | 3.70 | 362.29 | 67.81 |
| Mumbai | 1,277 | 3.60 | 393.79 | 48.32 |
| Chennai | 1,106 | 3.78 | 356.25 | 58.97 |
| Pune | 1,090 | 3.55 | 353.76 | 55.85 |
| Hyderabad | 1,075 | 3.70 | 299.93 | 49.93 |
| Bangalore | 946 | 3.76 | 382.52 | 50.53 |
| Ahmedabad | 717 | 3.60 | 318.13 | 44.71 |
| Delhi | 611 | 3.53 | 333.30 | 50.73 |
| Surat | 512 | 3.58 | 270.17 | 48.48 |

## Insights and limitations

- Kolkata has the most sampled listings and highest mean reported delivery time; Chennai has the highest mean rating.
- The reported price median is ₹300, with a ₹200–₹400 interquartile range; zero values need investigation.
- The reported delivery-time interquartile range is 44–64 minutes, with a range of 20–109 minutes.
- The most common exact food-type string is Indian (389 listings). After splitting comma-separated tags and counting each tag once per listing, Chinese (2,588), North Indian (1,921) and Indian (1,772) are the most frequent separate tags. Multi-label listing counts are not orders, consumer demand or mutually exclusive categories; labels with ambiguous space-separated combinations are left intact.
- Price and rating have a weak positive Spearman rank correlation (0.101); reported delivery time and rating have a weak negative correlation (-0.132). These are sample associations, not causal effects. Rating clusters around 2.9 warrant investigation.
- No orders, revenue, current live listings or verified delivery performance are available.

## Reproduce locally

1. Download or clone the repository; the matching source CSV is in `data/swiggy.csv`.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Launch Jupyter: `jupyter notebook Swiggy_EDA.ipynb`.
4. Run the notebook from top to bottom, including quality, cuisine-tag and correlation analysis. Review the outputs; the notebook was independently executed against the included copy.

## Skills demonstrated

Data inspection, grouping, descriptive statistics, histograms, bar and scatter plots, geographical comparison and interpretation. Multi-label normalization and Spearman correlation with explicit data-quality checks are also demonstrated.
