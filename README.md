# Sales data warehouse in SQL Server

Six raw files from two systems, a CRM and an ERP, turned into one clean model that answers sales questions.

![Data architecture: CSV files are loaded into bronze, cleaned in silver and modelled as a star schema in gold](docs/data_architecture.png)

*Guided project: I built it by following [Data With Baraa's SQL data warehouse course](https://github.com/DataWithBaraa/sql-data-warehouse-project). The dataset, architecture and project brief come from the course.*

## Main results

60,398 sales lines, 27,659 orders and 18,484 customers, from December 2010 to January 2014. Total sales: **29.4 million**.

**A small group of customers matters most.** VIPs are 9% of customers but bring 37% of sales.

| Customer group | Rule | Customers | Share of customers | Share of sales |
|---|---|---|---|---|
| VIP | 12 months or more of orders, over 5,000 spent | 1,653 | 8.9% | **36.7%** |
| Regular | 12 months or more of orders, 5,000 or less spent | 2,200 | 11.9% | 25.6% |
| New | Less than 12 months of orders | 14,629 | **79.2%** | 37.8% |

**Sales depend on one category and two countries.** Bikes bring 96.5% of sales. The United States (31.2%) and Australia (30.9%) bring more than 60%.

## How it works

| Layer | What it does | Scripts |
|---|---|---|
| **Bronze** | Loads the six CSV files as they are | [scripts/bronze](scripts/bronze) |
| **Silver** | Cleans the data | [scripts/silver](scripts/silver) |
| **Gold** | Joins both systems into a star schema | [scripts/gold](scripts/gold) |

### Problems fixed in silver

| Data | Problem | Fix |
|---|---|---|
| Customers | Some customers appear more than once | Keep the most recent record |
| Customers | Codes such as `M`, `F` and `S`, extra spaces | Readable values, spaces removed |
| Sales | Some amounts are missing, negative or wrong | Recalculate as quantity × price |
| Sales | Some order dates are not valid | Replace them with an empty value |
| Countries | `DE`, `US` and `USA` mixed with full names | One name per country |

### The final model

![Star schema: the sales fact table linked to customers and products](docs/data_model.png)

- `gold.fact_sales`: one row per product sold in an order
- `gold.dim_customers`: who bought, with details from both systems
- `gold.dim_products`: what was sold, current products only

Every column is explained in the [data catalog](docs/data_catalog.md).

## Find your way around

| Folder | Content |
|---|---|
| [datasets](datasets) | The six source files |
| [scripts](scripts) | The code that builds the warehouse |
| [test](test) | Quality checks for silver and gold |
| [analytics](analytics) | SQL analysis: trends, rankings, customer groups. The customer report (12) is not finished. |
| [docs](docs) | Diagrams, data catalog and naming rules |

## Run it yourself

You need SQL Server 2022 or later and SQL Server Management Studio.

1. Run [init_database.sql](scripts/init_database.sql). **Read its warning first**, as it recreates the database.
2. Run the scripts in `bronze`, then `silver`, then `gold`. In each folder, start with the `ddl` file.
3. In the bronze procedure, change the file paths to match your computer.
4. Load the data with `EXEC bronze.load_bronze;` then `EXEC silver.load_silver;`.
5. Run the checks in [test](test).

---

Made by **Radja Kurniawan** · [LinkedIn](https://www.linkedin.com/in/radjakurniawan/) · [More projects](https://github.com/Radjathecreator)
