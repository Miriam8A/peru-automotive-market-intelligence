# DAX Foundations and Filter Context

## Objective
Implement reusable DAX measures to analyze vehicle
registrations and understand filter context.

## Base Measures
- Total Inmatriculaciones
- Total Registros
- Max Inmatriculaciones
- Departamentos con Datos

## Filter Context Measures
- Total Lima
- Total Arequipa
- Total Nacional
- Total Historico Nacional
- Participacion Departamental %

## DAX Functions Used
- SUM
- COUNTROWS
- MAX
- DISTINCTCOUNT
- CALCULATE
- REMOVEFILTERS
- DIVIDE

## Validation
- 6,096 records without filters.
- 24 geographical categories.
- Department and year filters tested.
- National totals preserve temporal filters.
- Historical national totals ignore geographical
  and temporal dimension filters.
- Departmental participation calculated dynamically.

## Business Value
These measures support regional market analysis,
national comparisons and geographical market share.