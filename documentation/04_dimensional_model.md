# Dimensional Modeling

## Objective
Implement a star schema to support geographical and temporal
analysis of vehicle registrations in Peru.

## Fact Table
- Table: fact_inmatriculaciones
- Granularity: Monthly registrations per department.
- Contains 6,096 records from January 2005 to February 2026.

## Dimension Tables

### dim_departamento
- Created by referencing the fact table.
- Contains 24 unique geographical categories.
- Primary key: Departamento.

### dim_fecha
- Dynamic daily calendar generated using Power Query M.
- Date range: January 2005 to December 2026.
- Contains 8,035 unique dates.
- Attributes: Date, Year, Month, Quarter and Month Name.
- Marked as a date table.
- Month names sorted by month number.

## Relationships
- dim_departamento (1) to fact_inmatriculaciones (*).
- dim_fecha (1) to fact_inmatriculaciones (*).
- Active relationships.
- Single-direction cross-filtering.

## Data Quality
- No duplicate dimension keys.
- No null values or errors in dimension keys.
- Staging and quality assurance queries excluded from model loading.

## Design Benefits
- Consistent filtering across visualizations.
- Support for DAX time intelligence calculations.
- Scalable calendar generation.
- Clear separation between facts and dimensions.
