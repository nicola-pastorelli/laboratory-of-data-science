# Building a data warehouse for road safety: the case of Chicago

The project involved designing and populating a data warehouse to analyze road accidents in Chicago. It includes data understanding and cleaning, the implementation of a star schema in SQL Server, ETL processes using Python and SQL Server Integration Services (SSIS), the creation of a data cube using SQL Server Analysis Services (SSAS) and its analysis through MDX queries, and the development of interactive dashboards using Power BI.

---

## Repository structure

```
root/
│
├── docs/
│   ├── part_1.pdf
│   ├── part_2.pdf
│   └── report.pdf
│
├── part_1/
│   ├── data/
│   │   ├── cleaned/
│   │   │   └── .gitkeep
│   │   ├── external/
│   │   │   └── .gitkeep
│   │   ├── raw/
│   │   │   └── .gitkeep
│   │   └── split/
│   │       └── .gitkeep
│   │
│   ├── database/
│   │   └── schema.sql
│   │
│   ├── python/
│   │   ├── assignments/
│   │   │   ├── __init__.py
│   │   │   ├── assignment_1.ipynb
│   │   │   ├── assignment_2.py
│   │   │   ├── assignment_3.py
│   │   │   ├── assignment_4.py
│   │   │   └── assignment_5.py
│   │   ├── modules/
│   │   │   ├── __init__.py
│   │   │   ├── data.py
│   │   │   ├── database.py
│   │   │   ├── reader.py
│   │   │   └── utils.py
│   │   └── main.py
│   │
│   └── ssis/
│       ├── Project.params
│       ├── SSIS.database
│       ├── SSIS.dtproj
│       ├── SSIS.dtproj.user
│       ├── SSIS.sln
│       ├── assignment_6.dtsx
│       ├── assignment_6b.dtsx
│       ├── assignment_7b.dtsx
│       ├── assignment_8b.dtsx
│       └── assignment_9b.dtsx
│
├── part_2/
│   ├── mdx/
│   │   ├── assignment_2.mdx
│   │   ├── assignment_4.mdx
│   │   ├── assignment_6.mdx
│   │   ├── assignment_7.mdx
│   │   └── assignment_8a.mdx
│   │
│   ├── powerbi/
│   │   └── dashboard.pbix
│   │
│   └── ssas/
│       ├── Crash.dim
│       ├── Damage Cube.cube
│       ├── Damage Cube.partitions
│       ├── Date.dim
│       ├── Group ID 20 DB.ds
│       ├── Group ID 20 DB.dsv
│       ├── Group_ID_20_Cube.database
│       ├── Group_ID_20_Cube.dwproj
│       ├── Group_ID_20_Cube.sln
│       ├── Injury.dim
│       ├── Location.dim
│       ├── Person.dim
│       └── Vehicle.dim
│
├── .gitignore
└── README.md
```

### `docs/`

- `part_1.pdf`: project assignments for data understanding, data cleaning, data warehouse design, data loading, and SSIS tasks.
- `part_2.pdf`: project assignments for data cube creation, MDX queries, and interactive dashboards.
- `report.pdf`: project report describing the implementation of both parts.

### `part_1/`

#### `data/`

- `raw/`: original datasets containing information about crashes, people, and vehicles.
- `external/`: additional datasets used to standardize and enrich geographic information.
- `cleaned/`: datasets produced by the cleaning process.
- `split/`: datasets prepared to populate the fact and dimension tables of the data warehouse.

Since CSV files are excluded from the repository, the data directories are preserved using `.gitkeep` files.

#### `database/`

- `schema.sql`: SQL script defining the star schema, consisting of the `damage` fact table and the six dimension tables (`crash`, `date`, `location`, `injury`, `person`, and `vehicle`).

#### `python/`

- `main.py`: Python script that runs data cleaning, database schema creation, star schema CSV file generation, and database population.

##### `assignments/`

- `assignment_1.ipynb`: exploratory analysis of the original datasets, including missing values, anomalies, distributions, and correlations.
- `assignment_2.py`: data cleaning, missing-value handling, and integration of external data.
- `assignment_3.py`: creation of the database schema in SQL Server.
- `assignment_4.py`: generation of CSV files corresponding to the fact and dimension tables.
- `assignment_5.py`: population of the data warehouse tables using the generated CSV files.

##### `modules/`

- `data.py`: classes and methods for processing and transforming data.
- `database.py`: database connection, query execution, and data insertion.
- `reader.py`: functions for reading and exporting CSV files.
- `utils.py`: utility functions for file paths, logging, and text cleaning.

#### `ssis/`

- `SSIS.sln`, `SSIS.dtproj`, `SSIS.dtproj.user`, `SSIS.database`, and `Project.params`: SSIS solution, project, and configuration files.
- `assignment_6.dtsx`: creation and population of duplicate data warehouse tables using a 10% sample of the data.
- `assignment_6b.dtsx`: analysis of participants ordered by damage costs for each vehicle type.
- `assignment_7b.dtsx`: comparison of monthly daytime and nighttime damage costs against the corresponding annual monthly average.
- `assignment_8b.dtsx`: calculation of total damage costs by vehicle type and weather condition.
- `assignment_9b.dtsx`: comparison of the number of vehicles involved in crashes during warm and cold seasons for each police beat.

### `part_2/`

#### `mdx/`

- `assignment_2.mdx`: monthly damage costs by location and corresponding grand totals.
- `assignment_4.mdx`: year-over-year percentage changes in damage costs by location.
- `assignment_6.mdx`: identification of the highest damage costs and related person information by vehicle type and year.
- `assignment_7.mdx`: calculation of the seasonal crash index (comparing warm and cold seasons) for each police beat.
- `assignment_8a.mdx`: analysis of the most frequent crash causes and their associated damage costs, with different weights for primary and secondary causes.

#### `powerbi/`

- `dashboard.pbix`: Power BI report with interactive dashboards analyzing the geographical distribution of damage costs, road and weather conditions, and people involved in crashes.

#### `ssas/`

- `Group_ID_20_Cube.sln`, `Group_ID_20_Cube.dwproj`, and `Group_ID_20_Cube.database`: SSAS solution, project, and database files.
- `Group ID 20 DB.ds` and `Group ID 20 DB.dsv`: data source and data source view definitions.
- `Crash.dim`, `Date.dim`, `Injury.dim`, `Location.dim`, `Person.dim`, and `Vehicle.dim`: cube dimensions, attributes, and hierarchies.
- `Damage Cube.cube`: data cube with measures for damage costs, vehicle units, and distinct crashes.
- `Damage Cube.partitions`: cube partition definitions.

### `.gitignore`

Excludes CSV files in `part_1/data/` and the database credentials file (`part_1/database/credentials.json`).

---

## Authors

- Arcangelo Franco  
- Nicola Pastorelli