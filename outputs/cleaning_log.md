# Cleaning Log - Part 1: Business Data Cleaning, Validation & Excel Reporting

## 1. Issues Found in `raw_orders.xlsx`

| Issue | Detail |
|---|---|
| Inconsistent text casing/spacing | `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status` contained mixed case, leading/trailing spaces, and double spaces (e.g. `'  North '`, `'SMALL BUSINESS'`, `'Small  Business'`). |
| Mixed date formats | `order_date` / `ship_date` used three different formats: `DD Mon YYYY` (e.g. `21 Jul 2024`), `MM/DD/YYYY` (e.g. `08/31/2024`), and dash format which itself mixed `YYYY-MM-DD` and `DD-MM-YYYY` (e.g. `2024-05-24` vs `28-11-2024`). |
| Ship date earlier than order date | 21 records had a ship date before the order date. |
| Missing values | `region` missing in 26 raw rows (25 after dedup), `ship_mode` missing in 22 raw rows (21 after dedup), `discount` missing in 18 rows. |
| Invalid discounts | Discount stored as a percentage string in 8 rows (e.g. `'70%'`, `'85%'`), and as negative values in 15 rows. After parsing, 15 rows exceeded the allowed range (>50%) and 15 rows were negative. |
| Exact duplicate rows | 20 rows were fully identical duplicates of another row. |
| Duplicate order IDs with conflicting data | 12 distinct `order_id` values appeared more than once with differing field values (different sales amount, order_status, etc.) 24 rows in total. |
| Sales calculation mismatches | 54 rows where `quantity × unit_price × (1 - discount)` did not match the raw `sales` value (tolerance: ±1 currency unit). |

## 2. Cleaning Actions Performed

1. **Text fields** - trimmed leading/trailing whitespace, collapsed multiple internal spaces to one, applied consistent Title Case, and merged known near-duplicate labels (`'Small  Business'` - `'Small Business'`, `'Standard  Class'` → `'Standard Class'`, `'Office  Supplies'` - `'Office Supplies'`).
2. **Dates** - built a rule-based parser that detects the source format and converts to a single standard date type:
   - `DD Mon YYYY` - parsed directly.
   - `MM/DD/YYYY` (slash) - parsed as **month/day/year** (US convention confirmed by checking no first segment exceeds 12).
   - Dash format with a 4-digit first segment - parsed as `YYYY-MM-DD`.
   - Dash format with a 1-2 digit first segment - parsed as **day-month-year**, confirmed because many first segments exceed 12 (so they cannot be a month).
   - All 912 post-dedup rows parsed successfully under these rules; no unparseable dates remained.
3. **Shipping delay** - `shipping_delay_days = ship_date - order_date` computed; negative values flagged as `ship_before_order_flag`.
4. **Discounts** - stripped `%` signs and divided by 100 where the value was stored as a percentage string; classified each value as `ok`, `missing`, `negative_invalid`, or `above_range_invalid` (cap used: 50%).
5. **Duplicates** - exact duplicate rows removed (kept first occurrence only). Rows sharing an `order_id` but differing in other fields were **not deleted**; they were flagged (`duplicate_order_id_flag = True`) for manual review.
6. **Calculated columns** added to `cleaned_orders.xlsx`

## 3. Business Rules Applied

| Rule | Action Taken |
|---|---|
| Missing `region` | Filled with `'Unknown'`, flagged via `region_missing_flag`. |
| Missing `ship_mode` | Filled with `'Unknown'`, flagged via `ship_mode_missing_flag`. |
| Missing `discount` | Treated as `0` **only if** quantity, unit price, sales, and cost were all present and valid; otherwise left blank and the record is excluded from clean-discount calculations. |
| Negative discount | Flagged `negative_invalid`; excluded from `cleaned_discount` (treated as missing for calculation purposes) and excluded from the calculated sales/profit formulas. |
| Discount above 50% | Flagged `above_range_invalid`; same treatment as negative discount. |
| Cancelled orders | Excluded from the "completed sales" pivot summaries (Sales & Profit by Region/Category, Monthly Trend). |
| Failed payments | Excluded from the "completed sales" pivot summaries. |
| Refunded orders | Summarized separately in `Refund_Cancel_Fail_by_Region` (pivot_summary.xlsx) and `Payment_Status_Summary` (data_quality_report.xlsx). |
| Ship date before order date | Flagged as an invalid shipping record (`ship_before_order_flag`); contributes to the `invalid` data quality flag. |

## 4. Assumptions Made

- Slash-formatted dates (`MM/DD/YYYY`) follow the US convention since no first segment ever exceeded 12.
- Dash-formatted dates are disambiguated by the length of the first segment: 4 digits - year-first (`YYYY-MM-DD`); otherwise day-first (`DD-MM-YYYY`).
- A discount above 50% is treated as outside the plausible business range and flagged invalid rather than auto-corrected, since the true intended value cannot be inferred safely.
- For rows with conflicting duplicate `order_id`s, no row was assumed to be "more correct" than another both were retained and flagged for human review rather than silently resolved.
- A sales mismatch tolerance of ±1 currency unit was used to absorb floating-point rounding, not as evidence of a genuine error.

## 5. Records Removed

- **20 exact duplicate rows** removed (kept first occurrence). Raw row count 932 - 912 after dedup.

## 6. Records Flagged (not removed)

- 24 rows across 12 order_ids flagged for conflicting duplicate information.
- 51 rows flagged `invalid` (date/discount/shipping issues).
- 75 rows flagged `warning` (missing region/ship_mode or sales mismatch only).

## 7. Limitations of the Cleaning Process

- Where a `discount` value could not be classified with confidence (percentage string outside 0-100, or non-numeric text), the record was flagged rather than guessed at.
- The cleaning process does not attempt to resolve which version of a conflicting duplicate order is "correct" that requires business/source-system context not available in this dataset.
- Calculated columns in the output were generated as static values using Python/pandas rather than live Excel formulas; if the source data changes, the workbook would need to be regenerated rather than auto-recalculating.
