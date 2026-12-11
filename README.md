# Bike Data Lakehouse

A complete data lakehouse built with Databricks on the Medallion Architecture.

Built as part of [Baraa's 2026 Databricks Bootcamp](https://academy.datawithbaraa.com/l/pdp/databricks-live-bootcamp-free1).

Includes:
- **Bronze Layer:** ingest CSV data from CRM and ERP sources into Databricks tables
- **Silver Layer:** cleanse and enrich each CRM and ERP dataset
- **Gold Layer:** model datasets into star schema data model, ready for data analytics
- **Lakeflow Job:** full Databricks data pipeline to extract, transform, load datasets in each layer
- **Databricks Bundle:** project encapsulated as an industry-standard Databricks bundle

## Gold layer data model

![Gold layer star schema](assets/gold_data_model.svg)

Source: [gold_data_model.dbml](assets/dbml/gold_data_model.dbml)

## Lakeflow job

```mermaid
graph LR
 B[bronze] --> CI[silver_crm_cust_info]
 B --> PI[silver_crm_prd_info]
 B --> SD[silver_crm_sales_details]
 B --> AZ[silver_erp_cust_az12]
 B --> LOC[silver_erp_loc_a101]
 B --> CAT[silver_erp_px_cat_g1v2]
 CI --> GC[gold_customers]
 AZ --> GC
 LOC --> GC
 PI --> GP[gold_products]
 CAT --> GP
 SD --> GS[gold_sales]
 GP --> GS
```

## Prerequisites

- [Databricks account](https://www.databricks.com/signup?dbx_source=www&itm_data=dbx-web-nav&l=en-EN&itm_source=www&itm_category=home&itm_page=home&itm_location=nav&itm_component=menu-area&itm_offer=signup) (Free tier is good enough)
- [Databricks CLI](https://docs.databricks.com/aws/en/dev-tools/cli/)
- [uv](https://docs.astral.sh/uv/) with [Python 3.12](https://www.python.org/downloads/release/python-3120/) (for local development)
- [Git LFS](https://git-lfs.com/) (to fetch the data model diagram)

## Get started

1. Authenticate to your Databricks workspace, if you have not done so already:

```bash
databricks configure
```

2. Edit [databricks.yml](databricks.yml) and set `targets.dev.workspace.host` to your workspace URL, `targets.dev.workspace.profile` to your CLI profile name.

3. Create catalog `baraa_databricks_bootcamp_2026` via the Databricks UI.

4. Deploy Databricks bundle:

```bash
databricks bundle deploy -t dev
```

5. Upload files via Databricks CLI:

```bash
V=dbfs:/Volumes/baraa_databricks_bootcamp_2026/bronze
databricks fs cp -r datasets/source_crm $V/source_systems/source_crm
databricks fs cp -r datasets/source_erp $V/source_systems/source_erp
databricks fs cp datasets/countries.csv $V/seed_data/countries.csv
```

6. Run Databricks Lakeflow job:

```bash
databricks bundle run -t dev full_data_pipeline
```

Expected result: a catalog with 3 schemas - `bronze`, `silver`, `gold` - each containing tables with their respective dataset/entities.

## Local development

```bash
uv sync --dev
```

## Repo organization

```
.
├── AGENTS.md
├── README.md
├── LICENSE
├── pyproject.toml
├── uv.lock
├── assets
│   └── dbml                            # Gold layer DBML model
├── databricks.yml                      # Databricks bundle definition
├── datasets
│   ├── countries.csv                   # Seed data
│   ├── source_crm                      # CRM source data
│   └── source_erp                      # ERP source data
├── resources
│   ├── full_data_pipeline.job.yml      # Lakeflow job
│   └── storage.yml                     # Databricks schema definitions
└── src
    ├── bronze.ipynb                    # Bronze layer notebook
    ├── silver                          # Silver layer notebooks
    └── gold                            # Gold layer notebooks
```

To view how the gold layer was modeled, check out [this notebook](src/gold/gold_layer_modeling.ipynb).

## Credits

- [Baraa's 2026 Databricks Bootcamp](https://academy.datawithbaraa.com/l/pdp/databricks-live-bootcamp-free1)

## License

This project is distributed under the [MIT license](LICENSE).