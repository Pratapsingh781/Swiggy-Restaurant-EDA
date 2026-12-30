# Data provenance

- Original dataset reference: [Swiggy Restaurants dataset — Abhijit Dahatonde, Kaggle](https://www.kaggle.com/datasets/abhijitdahatonde/swiggy-restuarant-dataset).
- Matching public CSV mirror: [Swiggy-Restaurant-Analytics-SQL / Dataset/swiggy.csv](https://github.com/VivekSingh-DataAnalytics/Swiggy-Restaurant-Analytics-SQL/blob/main/Dataset/swiggy.csv). The downloaded CSV is retained byte-for-byte.
- Git blob SHA-1: `d285cf4824c8b1d7d3279293b375ec8cb9479efb`.
- SHA-256: `4d827f4cfe5eab9ab4db3a6f46ebf5a383e984f42b54e5db30ccca9f8ec87122`.
- Dataset licensing: [independent source provenance documentation](https://github.com/rohit91jacob/food-delivery-databricks-lakehouse/blob/main/seed/README.md) identifies the original Kaggle dataset as CC0-1.0. The original Kaggle licensing panel was not directly readable during the audit, so this attribution is based on the documented secondary source rather than primary license verification. Consult the original dataset page before other forms of redistribution.

The recovered public copy matches the existing notebook's 8,680 × 10 shape, preview, descriptive statistics and every saved city-level count and mean. It is not presented as byte-identical to the unavailable original local CSV. All 24 notebook code cells were rerun against the matching copy. Five zero-price entries remain; no data was invented or removed.

The dataset is historical listing-level information. It does not supply order volumes, verified delivery durations, unique business entities, or a sampling frame for market-wide estimates.
