<div align="center">

# Online Grocery Analysis

### Blinkit vs JioMart vs Swiggy Instamart: what 100,000 orders show

An exploratory analysis of delivery delays, refunds, ratings and order value across three quick-commerce platforms.

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20seaborn-3776AB?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?style=flat-square)
![Orders](https://img.shields.io/badge/orders-100%2C000-informational?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

<br>

<img src="demo.gif" width="720" alt="Charts from the analysis: orders by platform, order value, refunds against delays, and orders by category">

</div>

---

## Key findings

| # | Finding | Number |
|---|---|---|
| 1 | **Late deliveries are not common** | 13.7% of orders (13,672 of 100,000) |
| 2 | **Refunds are very common** | 45.8% of orders |
| 3 | **A delay does not change the refund rate** | 46.1% when delayed, 45.8% when on time |
| 4 | **The three platforms look almost the same** | About 33,100 to 33,400 orders each, average order value ₹589.5 to ₹592.9, delivery time about 29.5 minutes |
| 5 | **Orders are spread evenly over six categories, but basket sizes differ a lot** | 16,500 to 16,900 orders each. Average order value: Personal Care ₹1,052, Grocery ₹848, Beverages ₹550, Dairy ₹451, Fruits & Vegetables ₹376, Snacks ₹273 |
| 6 | **Ratings are split, not mostly happy** | 46.5% give 4 or 5 stars, 45.8% give 1 or 2 stars |

**What it means:** because refunds are the same with or without a delay, making deliveries faster alone would not bring refunds down here. A bigger lever would be what is being delivered and its quality.

## What I noticed about the data

- **Refunds match ratings exactly.** Every order rated 1 or 2 stars has a refund request, and no order rated 3, 4 or 5 does.
- **The three platforms are nearly identical** on orders, order value and delivery time.
- **The order date and time column is unusable** (hours go beyond 24), so I dropped it. That is why there is no peak-hour analysis.

**Data source:** a public dataset I found online. I did not record the original source, so I cannot confirm how it was collected. Real marketplace data is rarely this clean, so I treat this as a practice analysis of method, not as evidence about the real companies.

## Tech stack

| Part | Tools |
|---|---|
| Language | Python |
| Analysis | pandas, NumPy |
| Charts | seaborn, Matplotlib |
| Environment | Jupyter Notebook |

## Run it

```bash
git clone https://github.com/disha-jais/online-grocery-analysis.git
cd online-grocery-analysis
pip install -r requirements.txt
jupyter notebook EDA_Analysis.ipynb
```

The repo includes a **1,000-order sample** (`sample_data.csv`), and the notebook uses it automatically. The numbers above come from the full 100,000-order file. To reproduce them, place that file next to the notebook as `data.csv`.

## How the analysis was done

1. **Clean and check** the columns, and drop the unreliable date and time column.
2. **Explore** each variable on its own, then in pairs (platform, category, delay, refund, rating).
3. **Chart** the patterns with seaborn and Matplotlib.
4. **Compare platforms** and turn the patterns into plain recommendations.

## Roadmap

**Done**
- [x] Cleaning, exploration, charts and written findings
- [x] A small sample so anyone can run the notebook

**Ideas for next**
- [ ] Predict refunds (leave the rating out, because it already decides the refund here)
- [ ] Group customers with clustering
- [ ] Sentiment analysis on the customer feedback text
- [ ] An interactive Power BI or Tableau dashboard

## Project layout

| Path | What is inside |
|---|---|
| `EDA_Analysis.ipynb` | The analysis: code, charts and findings |
| `sample_data.csv` | 1,000-order sample of the data |
| `images/` | Charts used in this README |
| `Images.zip` | The same charts, zipped |
| `requirements.txt` | Python packages |

## Author

Disha Jaiswal, data analyst. [LinkedIn](https://www.linkedin.com/in/disha-jais/) · [GitHub](https://github.com/disha-jais)

[MIT license](LICENSE)
