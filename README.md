# Swiggy Restaurant Listings | Exploratory Data Analysis

**Pratap Singh — Data Analytics Portfolio** · [GitHub](https://github.com/Pratapsingh781) · [LinkedIn](https://www.linkedin.com/in/pratap-singh-8b6273291/)

Independent exploratory analysis of a historical restaurant-listing dataset across nine Indian cities using Python, Pandas, Matplotlib and Seaborn. This is a portfolio project, not employment with or commissioned work for Swiggy.

## Notebook

[Open the analysis notebook](Swiggy_EDA.ipynb) to view original saved tables and charts. The original source file, `swiggy.csv`, is currently missing from the repository and the exact source attribution has not been confirmed. Saved outputs are historical evidence, not a verified fresh rerun. No replacement dataset has been fabricated.

## Dataset and saved results

| Metric | Recorded result |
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
| Exact duplicate rows reported | 0 |
| Null cells reported | 0 |

Fields include ID, restaurant name, area, city, reported price, average rating, total ratings, food-type labels, address and reported delivery time. The grain is a listing, not a confirmed unique restaurant. ID uniqueness and zero-price rows require the original CSV for validation.

## City comparison (saved notebook output)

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
- The most common exact food-type string is Indian (389 listings). Multiple cuisine labels can coexist; complete-string counts cannot establish individual cuisine popularity or customer demand.
- Price and rating scatterplots are descriptive; no causal relationship is established. Rating clusters around 2.9 may require source-quality investigation.
- No orders, revenue, current live listings or verified delivery performance are available.

## Reproduce after adding the original CSV

1. Place the original `swiggy.csv` in the root or `data/` directory. Confirm it matches the saved 8,680 × 10 source shape and document the original source/license.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Launch Jupyter: `jupyter notebook Swiggy_EDA.ipynb`.
4. Run the notebook from top to bottom, including the optional quality, cuisine-tag and correlation cells. Compare fresh output to the saved historical results.

The optional follow-up is provided as code only; its output has not been generated without the data.

## Skills demonstrated

Data inspection, grouping, descriptive statistics, histograms, bar and scatter plots, geographical comparison and interpretation. Follow-up work uses multi-label normalization and correlation with explicit data-quality checks.
