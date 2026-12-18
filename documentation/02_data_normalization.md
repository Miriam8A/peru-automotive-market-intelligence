# 02 — Data Normalization

## Transformations Implemented

- Converted monthly columns from wide to long format using Unpivot.
- Extracted month numbers using Text.AfterDelimiter() and Number.FromText().
- Created a monthly date column using #date().
- Assigned appropriate data types.
- Removed auxiliary columns.
- Preserved zero values without replacing missing observations.

## Expected Results

- 6,096 departmental monthly records.
- 5 columns.
- Coverage: January 2005 to February 2026.

## Pending Tasks

- Validate aggregated registration counts against official SUNARP totals.
- Build the dimensional data model.