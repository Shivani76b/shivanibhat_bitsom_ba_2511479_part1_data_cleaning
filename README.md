# Part 1: Business Data Cleaning, Validation & Excel Reporting

## Problem Summary
A retail company exported order-level sales data from multiple internal systems. The raw export contains inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discounts, and order/payment status inconsistencies. This project cleans and validates the dataset, documents every issue and decision, and produces business-ready summary reports.

## Dataset Description
- **File:** `data/raw_orders.xlsx` (unchanged, original) and `data/cleaned_orders.xlsx` (cleaned, analysis-ready)
- **Rows:** 932 raw - 912 after removing 20 exact duplicates
- **Columns:** order, customer, product, geography, shipping, and financial fields (21 raw columns; 34 columns in the cleaned file after adding flags and calculated fields)

## Tools Used
- Python (pandas, openpyxl) for cleaning, validation, and Excel report generation chosen for reproducibility and to apply the same logic consistently across 912 rows
- Matplotlib for rendering table screenshots from the data

## Cleaning Steps Performed
1. Trimmed/standardized whitespace and casing across all text fields (`customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`) and merged near-duplicate labels.
2. Parsed three mixed date formats (`DD Mon YYYY`, `MM/DD/YYYY`, and dash format with both `YYYY-MM-DD` and `DD-MM-YYYY` variants) into a single consistent date type, and computed `shipping_delay_days`.
3. Parsed discount values (including `%`-string and negative entries), classifying each as `ok`, `missing`, `negative_invalid`, or `above_range_invalid`.
4. Removed 20 exact duplicate rows; flagged (not deleted) 24 rows across 12 `order_id`s with conflicting duplicate information.
5. Added calculated columns and a `data_quality_flag` (`clean` / `warning` / `invalid`) per record.

Full detail is in `outputs/cleaning_log.md`.

## Business Rules Applied
| Rule | Action |
|---|---|
| Missing region/ship_mode | Filled `'Unknown'`, flagged |
| Missing discount | Treated as 0 only if all other sales fields valid |
| Negative or out-of-range discount | Flagged invalid, excluded from clean calculations |
| Cancelled orders / Failed payments | Excluded from completed-sales pivot summaries |
| Refunded orders | Summarized separately |
| Ship date before order date | Flagged as invalid shipping record |

## Summary of Data Quality Issues Found
- 26 missing `region`, 22 missing `ship_mode`, 18 missing `discount` (raw counts)
- 8 percentage-string discounts, 15 negative discounts, 15 discounts above the 50% allowed range
- 20 exact duplicate rows; 12 order_ids with conflicting duplicate data (24 rows)
- 21 records where ship date preceded order date
- 54 records where recalculated sales did not match the raw `sales` value
- Final breakdown (912 rows): **786 clean, 75 warning, 51 invalid**

Full detail is in `outputs/data_quality_report.xlsx`.

## Summary of Final Pivot Reports
`outputs/pivot_summary.xlsx` contains:
- Sales & profit by region (sorted) South leads in total sales (~₹18.8L)
- Sales & profit by category/sub-category
- Order count by ship mode
- Average profit margin by customer segment
- Refunded/cancelled/returned/failed orders by region
- Monthly sales trend (completed orders only)

## Key Business Insights
1. **South region drives the most completed sales** (~₹18.8L) and also the highest order count, suggesting it should remain a priority region for inventory and staffing.
2. **Technology generates the highest total profit** (~₹7.79L) among the three categories, ahead of Furniture and Office Supplies worth protecting/expanding marketing spend here.
3. **Returned orders make up ~17.9%** of all order records, and refunded payments ~7.8% both warrant a closer root-cause review (product quality, sizing, expectations mismatch).
4. **Average shipping delay is ~3.8 days**; a meaningful number of orders (21) show ship dates recorded before the order date, indicating a likely data-entry/system sync issue rather than a true logistics anomaly flagged for IT/ops follow-up rather than corrected silently.

## Assumptions Made
- `MM/DD/YYYY` (slash) dates follow the US convention (validated: no first segment exceeds 12).
- Dash-format dates are disambiguated by whether the first segment has 4 digits (year-first) or 1-2 digits (day-first).
- Discounts above 50% are treated as implausible/invalid rather than auto-corrected.
- Missing discount is treated as 0% only when every other sales-related field is present and valid.

## Known Limitations
- Conflicting duplicate `order_id` records were flagged, not resolved resolving them requires source-system context not available in this dataset.
- Calculated values were computed in Python and written as static values into the Excel output rather than as live Excel formulas; the workbook would need to be regenerated if the source data changes.
- A ±1 currency-unit tolerance was used for sales-mismatch detection to absorb floating-point rounding noise.

## Screenshots
See `screenshots/`:
- `raw_data_preview.png` - raw dataset before cleaning
- `cleaned_data_preview.png` - cleaned dataset with calculated columns
- `pivot_summary_1.png` - Sales & Profit by Region pivot
- `pivot_summary_2.png` - Average Profit Margin by Segment pivot
