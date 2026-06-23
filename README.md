# Fashion E-Commerce Inventory & Revenue Loss Analysis

## Project Overview

This project analyzes fashion e-commerce product data to identify stockout patterns and estimate potential revenue loss caused by unavailable sizes.

The analysis helps understand which brands and products are experiencing high stockouts and provides insights for inventory optimization.

---

## Problem Statement

Products with unavailable sizes can result in missed sales opportunities and revenue loss. This project estimates the impact of stockouts and identifies brands that require better inventory management.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Regex
- Jupyter Notebook

---

## Key Features

### Brand Extraction

- Extracted brand names from unstructured product descriptions using Python and Regular Expressions.
- Cleaned and standardized brand information.

### Stockout Analysis

Calculated:

- Stockout Count
- Stockout Rate

using size availability information.

### Revenue Loss Estimation

Estimated potential revenue loss:

```python
Lost_Revenue = Price × Stockout_Count
```

### Brand Strategy Analysis

Computed:

- Average Price
- Average Stockout Rate
- Total Lost Revenue

for each brand.

Visualized brand performance using bubble charts.

---

## Business Insights

- Identified brands with high stockout rates.
- Estimated phantom revenue loss due to unavailable sizes.
- Highlighted products requiring inventory replenishment.
- Supported inventory optimization and demand forecasting decisions.

---

## Sample Visualization

### Brand Strategy Analysis

![Brand Strategy Analysis](images/brand_strategy_analysis.png)

---

## Results

- Measured stockout behavior across brands.
- Identified products contributing most to lost revenue.
- Generated actionable insights for improving stock availability and maximizing sales.

---

## Author

Fathima Rifa
