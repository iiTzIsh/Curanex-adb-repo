# CuraNex: Databricks Notebooks

PySpark and SQL notebooks for the CuraNex healthcare data platform. They move data through bronze, silver and gold Delta tables in Unity Catalog, and are called by Azure Data Factory.

> Pipelines and full project overview: [CuraNex_adf](https://github.com/YOUR_USERNAME/CuraNex_adf)

## Data flow

```mermaid
flowchart LR
  L[Landing files] -->|Landing_to_Bronze| B[(Bronze<br/>full history)]
  B -->|Bronze_to_Silver| S[(Silver<br/>current data)]
  S -->|Gold notebooks| G[(Gold<br/>report tables)]
```

## Notebooks

| Notebook | Purpose |
|---|---|
| `Landing_to_Bronze` | Reads Parquet or CSV, adds load columns and appends to bronze |
| `Bronze_to_Silver` | Loads the current batch to silver using full, append or merge |
| `Prepare calendar table` | Creates the calendar table (run once) |
| `Gold/` | Builds the three gold tables |

## Load types in silver

| Type | What it does |
|---|---|
| `FULL` | Replaces the table |
| `APPEND` | Adds new rows |
| `MERGE` | Updates existing rows by key and inserts new ones |

## Gold tables

| Table | One row per | Used for |
|---|---|---|
| `patient_360` | Patient | Patient, hospital, insurance and lab summary |
| `hospital_daily_summary` | Hospital per day | Test volume, abnormal rates and daily change |
| `lab_test_trends` | Test per month | Monthly trends in abnormal results |

## Key design points
- **One notebook for all tables.** Table name, load type and merge keys come from Data Factory parameters.
- **Bronze keeps full history**, so silver can be rebuilt.
- **Missing files are handled.** If no new file arrives, the notebook exits without an error.
- **Row counts go back to Data Factory** for the audit log.

## Screenshots

### Catalog
![Catalog](docs/images/catalog.png)

### Dashboard
![Dashboard](docs/images/d1.png)
![Dashboard](docs/images/d2.1.png)
![Dashboard](docs/images/d2.3.png)
![Dashboard](docs/images/d3.1.png)
![Dashboard](docs/images/d3.2.png)
![Dashboard](docs/images/d4.1.png)
![Dashboard](docs/images/d4.2.png)
