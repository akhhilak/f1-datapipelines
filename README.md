# Formula 1 Data Pipeline on Azure Databricks

An end-to-end lakehouse that turns raw Formula 1 files (1950 to 2025) into driver and constructor standings. It uses PySpark, SQL, Delta Lake and Unity Catalog, with a bronze, silver and gold (medallion) design.

## Architecture

```mermaid
flowchart LR
    A[CSV and JSON files<br/>Azure Data Lake Storage] --> B[Landing<br/>external volume]
    B --> C[Bronze<br/>raw data + metadata]
    C --> D[Silver<br/>cleaned and standardised]
    D --> E[Gold<br/>dimensions and fact]
    E --> F[Analytics<br/>standings views]
```

A Lakeflow job, `job_f1_lakehouse_fullrefresh`, runs the pipeline as a full refresh.

## Tools

- **Azure Databricks** with notebooks and Lakeflow Jobs
- **PySpark and Spark SQL** for ingestion, transformation and analysis
- **Delta Lake** for every table
- **Unity Catalog** for the catalog, schemas, external location and volume
- **Azure Data Lake Storage Gen2** for the files
- **Git folders** to version the notebooks in GitHub

## Source data

| Data | Format | Files | Raw rows |
|---|---|---|---|
| Circuits | CSV | 1 | 82 |
| Races | CSV | 1 | 1,178 |
| Constructors | JSON, one object per line | 1 | 214 |
| Drivers | JSON with a nested name | 1 | 874 |
| Race results | JSON, one file per season | 76 | 25,907 |
| Sprint results | Multi-line JSON arrays | 5 | 500 |

The data files are not stored in this repo.

## What each layer does

### 1. Setup (`f1/01setup`)

Creates the external location, the `formula1` catalog, the `landing`, `bronze`, `silver` and `gold` schemas, and an external volume over the landing files.

### 2. Bronze (`f1/02-bronze`)

- Loads each source into its own Delta table with an explicit schema.
- Uses `FAILFAST` on the JSON sources, so a malformed record stops the load.
- Keeps the nested driver name as it arrives.
- Adds `ingestion_date` and `source_file` to every row.
- Shares settings through `01.environment-config` and a helper function through `02.bronze-helpers`.

### 3. Silver (`f1/03-silver`)

- Renames columns to snake_case and drops columns that are not needed.
- Removes circuits with no ID, and duplicate circuits and races.
- Builds one `driver_name` from the nested first and last names.
- Repairs missing `season` and `round` values: the season comes from the race date, and the round from other rows of the same race, using a window function.
- Removes duplicate results after the repair, because the incomplete rows are copies of complete ones.
- Stores points as decimals.

### 4. Gold (`f1/04-gold`)

| Table | Contents |
|---|---|
| `dim_races` | One row per race, with its circuit, locality and country. Stops if there are duplicate races or missing circuits |
| `dim_drivers` | One row per driver, with nationality and region |
| `dim_constructors` | One row per constructor, with nationality and region |
| `ref_nationality_region` | Lookup table of 41 nationalities and their regions |
| `fact_results` | Race and sprint results together, with a session type and flags for wins, podiums and points |

### 5. Analytics (`f1/05_analytics`)

Two SQL views, one for drivers and one for constructors. Each gives starts, points, wins, podiums and standing per season, using a CTE and `RANK()`.

## Data problems found and handled

| Problem | How it is handled |
|---|---|
| 2 circuits have no ID, and 2 more are listed twice | Filtered out and deduplicated in silver |
| 5 races are repeated in the file | Deduplicated on season and round |
| Some 1960 Italian GP results and one 2021 sprint have no season or round | Filled in from the race date and matching rows |
| Repeated rows in results and sprints | Deduplicated after the repair |
| Sprint files are multi-line JSON, unlike the other files | Read with the `multiline` option |
| 9 drivers have no nationality or date of birth | Kept, using a left join to the region table |

## Known issues

- The silver results key leaves out car number and position, so it drops 74 valid results from 1950 to 1964, when some drivers drove more than one car in a race.
- Wins, podiums and starts in the standings views include sprints. Official Grand Prix wins do not.
- The pipeline reloads everything on each run. Incremental loading is not built yet.

## How to run it

1. Create a storage container called `formula1` and a Unity Catalog storage credential.
2. Put your own storage account and credential names in the setup notebook, then run it.
3. Upload the source files to the `landing` folder, with `results` and `sprints` as subfolders.
4. Run the bronze notebooks, then silver.
5. In gold, run `build nationality region` first, then the dimensions, then the fact table.
6. Run the two analytics notebooks.

## Credit

Built while following the Udemy course *Azure Databricks & Spark for Data Engineers: Hands-on Project* by Ramesh Retnasamy.
