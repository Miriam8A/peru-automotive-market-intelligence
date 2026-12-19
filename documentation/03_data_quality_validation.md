# 03 — Data Quality Validation

## Objective

Validate the accuracy and completeness of transformed vehicle registration data against official SUNARP monthly totals.

## Queries Implemented

- `qa_resumen_fact`: Aggregates departmental records by month.
- `qa_totales_sunarp`: Extracts and normalizes official monthly totals.
- `qa_validacion_mensual`: Reconciles calculated and official totals using a Full Outer Join.

## Data Quality Checks

- Monthly registration count reconciliation.
- Missing monthly records detection.
- Departmental record count validation.
- Distinct department count validation.
- Duplicate department detection within monthly groups.

## Power Query M Functions Used

- Table.Group()
- List.Sum()
- Table.RowCount()
- List.Distinct()
- List.Count()
- Table.NestedJoin()
- Table.ExpandTableColumn()

## Validation Results

- 254 monthly periods.
- 6,096 departmental monthly records.
- 24 distinct departmental groupings per month.
- Zero discrepancies between calculated and official totals.

## Data Limitations

- Lima and Callao are consolidated in the original source.
- Data is available through February 2026.
- The official totals are filtered according to the published reporting period.

## Model Optimization

Loading is disabled for auxiliary quality assurance queries to keep the analytical model focused on relevant business data.