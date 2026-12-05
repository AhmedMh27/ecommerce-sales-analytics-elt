# E-Commerce Sales Analytics ELT

A modern data-stack project for transforming e-commerce data with **dbt Core** and **DuckDB**, validating the resulting models, and making curated sales data available for reporting in Power BI through ODBC.

## What this project does

The pipeline loads raw customer, product, and order data, applies consistent business rules, and produces analytics-ready models:

- Filters staging orders to completed orders with positive sales amounts.
- Builds `fct_sales`, a sales fact table enriched with product category and unit price.
- Builds `dim_customers`, a customer dimension containing customer, city, and region attributes.
- Runs dbt data-quality tests for required fields and unique identifiers.
- Exports curated datasets for downstream dashboards.

## Project structure

```text
ecommerce_dbt_project/
└── ecommerce_analytics/
    ├── models/
    │   ├── stg_orders.sql
    │   └── marts/
    │       ├── dim_customers.sql
    │       ├── fct_sales.sql
    │       └── schema.yml
    ├── seeds/
    │   ├── raw_customers.csv
    │   ├── raw_orders.csv
    │   └── raw_products.csv
    ├── export_to_csv.py
    ├── dbt_project.yml
    └── *.duckdb
```

## Requirements

- Python 3.9 or newer
- dbt Core with the DuckDB adapter
- DuckDB
- Power BI Desktop, optional, for dashboarding

## Getting started

1. Clone the repository and move into the dbt project:

   ```bash
   git clone https://github.com/AhmedMh27/ecommerce-sales-analytics-elt.git
   cd ecommerce-sales-analytics-elt/ecommerce_dbt_project/ecommerce_analytics
   ```

2. Create a virtual environment and install dbt with the DuckDB adapter:

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\\Scripts\\activate
   pip install dbt-core dbt-duckdb
   ```

3. Configure a dbt profile named `ecommerce_analytics` for your local DuckDB database. This matches the profile name in `dbt_project.yml`.

4. Load the seed data, build the models, and run the tests:

   ```bash
   dbt seed
   dbt run
   dbt test
   ```

5. Export CSV outputs when needed:

   ```bash
   python export_to_csv.py
   ```

## Data quality

The project tests the core marts for:

- Non-null and unique `order_id` values in `fct_sales`
- Non-null `sales_amount` values in `fct_sales`
- Non-null and unique `customer_id` values in `dim_customers`

## Reporting

The curated DuckDB outputs can be connected to Power BI using the DuckDB ODBC driver. The exported CSV files can also be used for file-based reporting workflows.

## License

No license has been specified for this repository yet.
