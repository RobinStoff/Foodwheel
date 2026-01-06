# FoodWheel — Board Metrics (Portfolio)

This project analyzes FoodWheel datasets and produces clean charts and exportable tables for dashboards.

## Questions answered
- Cuisine variety and restaurant distribution
- Average order amount by month (mean + standard deviation)
- Customer spend over the past 6 months
- (Extra) Restaurant count by neighborhood

## Files
- `foodwheel_board_slides_portfolio_v2.ipynb` — notebook (analysis + visuals + exports)
- `foodwheel_analysis_v2.py` — script version (same logic)
- `export_*.csv` — outputs for Tableau / Power BI

## Run
### Notebook
1. Put `restaurants.csv` and `orders.csv` next to the notebook.
2. Run all cells.

### Script
```bash
pip install pandas matplotlib
python foodwheel_analysis_v2.py
```

## Tableau / Power BI
After running the notebook you will have:
- `export_cuisine_counts.csv`
- `export_neighborhood_counts.csv`
- `export_monthly_order_stats.csv`
- `export_customer_spend_6m.csv`

Use them directly in BI:
- Bar charts for cuisine/neighborhood counts
- Trend chart for monthly average order amount
- Histogram/binned bar chart for customer spend distribution

## Implementation notes
- Uses explicit type conversion (`date` to datetime, `price` to numeric) to prevent plotting/aggregation errors.
- Uses numeric bar positions + tick labels for compatibility with older Matplotlib versions.
- Uses helper functions to keep plots consistent and reduce boilerplate.
