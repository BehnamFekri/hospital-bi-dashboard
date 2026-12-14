# Hospital BI Dashboard

A reference project for designing hospital Business Intelligence with **synthetic healthcare data only**.

## Intended Outcomes

- Executive hospital overview.
- Operational and service-line monitoring.
- Clinical and financial KPI definitions.
- Time-based trends and department comparisons.
- Data-quality and reporting-governance concepts.

## Reference Architecture

`Source Systems → Staging → Data Warehouse → Semantic Model → BI Dashboard`

This is a target architecture, not a claim that every layer is already implemented.

## Current Repository Status

The repository is currently an early documentation scaffold. The committed structure contains:

- `docs/` — architecture and project documentation.
- `data-model/` — dimensional-model planning.
- `kpi/` — KPI definition planning.

SQL pipelines, datasets and dashboard implementation remain future work and should be added with their own validation and documentation.

## Data and Privacy Rules

- Use synthetic or public non-sensitive data only.
- Never commit real patient, employee, hospital, customer or production records.
- Do not include production connection strings, credentials or internal schema exports.
- Clearly label illustrative metrics and synthetic datasets.

## Planned Work

1. Define the dimensional model and source-to-target mapping.
2. Specify KPI formulas, ownership, grain and refresh expectations.
3. Add reproducible synthetic sample data.
4. Add SQL staging and warehouse examples.
5. Design dashboard pages and validation checks.

## Validation

No production system is connected by this repository. Any future SQL or dashboard examples must be tested against synthetic data before being described as verified.
