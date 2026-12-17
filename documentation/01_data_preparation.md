# 01 — Data Preparation and Staging

## Data Source

SUNARP — Vehicle registration statistics, Peru.

Coverage: January 2005 to February 2026.

## Data Quality Issues Identified

- Repeated annual headers.
- Empty rows and columns.
- Monthly and annual totals mixed with departmental records.
- Mixed data types.
- Missing values.
- Monthly data organized in a wide format.

## Transformations Implemented

- Removed automatically generated header and data type transformations.
- Selected relevant columns.
- Configured full-dataset data profiling.
- Extracted year identifiers using conditional M expressions.
- Propagated year values using Fill Down.
- Created a staging query and a dependent fact query.
- Disabled loading for the staging query.
- Validated departmental records using an explicit list of accepted values.
- Filtered non-departmental records.
- Removed auxiliary validation columns.

## Power Query M Functions Used

- Table.SelectColumns()
- Table.RenameColumns()
- Table.AddColumn()
- Text.StartsWith()
- Text.AfterDelimiter()
- Text.Trim()
- Table.FillDown()
- Table.TransformColumnTypes()
- List.Contains()
- Table.SelectRows()
- Table.RemoveColumns()

## Current Results

- 528 rows.
- 14 columns.
- 24 expected departmental groupings.
- 22 expected annual periods.

## Pending Tasks

- Unpivot monthly columns.
- Generate a proper date column.
- Validate data types.
- Verify registration counts against official totals.
- Parameterize the source file path.
- Build the analytical data model.