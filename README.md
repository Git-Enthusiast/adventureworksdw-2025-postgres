# AdventureWorksDW 2025 for Postgres

This is Microsoft's AdventureWorksDW 2025 sample **data warehouse**, converted from the SQL Server backup so you can use it in PostgreSQL. It has 30 tables (1,047,554 rows) in a star schema, along with the keys, indexes, views and functions. It works well for practising analytics SQL, dimensional modelling and Power BI.

Looking for the main transactional database? See [adventureworks-2025-postgres](https://github.com/Git-Enthusiast/adventureworks-2025-postgres).

The original database is in Microsoft's [sql-server-samples](https://github.com/microsoft/sql-server-samples) repository. This is an unofficial conversion and is not affiliated with Microsoft.

## The internet sales star

```mermaid
erDiagram
    DimDate ||--o{ FactInternetSales : "order, due, ship date"
    DimCustomer ||--o{ FactInternetSales : ""
    DimProduct ||--o{ FactInternetSales : ""
    DimPromotion ||--o{ FactInternetSales : ""
    DimCurrency ||--o{ FactInternetSales : ""
    DimSalesTerritory ||--o{ FactInternetSales : ""
    DimProductSubcategory ||--o{ DimProduct : ""
    DimProductCategory ||--o{ DimProductSubcategory : ""
    DimGeography ||--o{ DimCustomer : ""
```

Other fact tables cover reseller sales, finance, product inventory, currency rates, sales quotas, survey responses and the call centre.

## Getting started

First, make sure you have PostgreSQL installed. Type `psql --version` in a terminal to check.

### Mac

    brew install postgresql@16

### Windows

Download the installer from [postgresql.org](https://www.postgresql.org/download/windows/) and follow the steps. It includes pgAdmin.

## Load the database

Choose **one** of these options.

### Option 1: Run the script

Unzip `adventureworksdw2025_sql.zip`, open a terminal in that folder, and run these two lines:

    psql -U postgres -c "CREATE DATABASE adventureworksdw2025;"
    psql -U postgres -d adventureworksdw2025 -f adventureworksdw2025.sql

### Option 2: Use pgAdmin (PostgreSQL 16 or newer)

1. Create an empty database called `adventureworksdw2025`.
2. Right-click it and choose **Restore**.
3. Select `adventureworksdw2025.backup` and click **Restore**.

## Check that it worked

    SELECT count(*) FROM dbo.FactInternetSales;

You should get `60398`. You're all set!

## Try it

Sales by year and product category:

```sql
SELECT d.CalendarYear, c.EnglishProductCategoryName AS category,
       round(sum(f.SalesAmount), 2) AS sales
FROM dbo.FactInternetSales f
JOIN dbo.DimDate d ON d.DateKey = f.OrderDateKey
JOIN dbo.DimProduct p ON p.ProductKey = f.ProductKey
JOIN dbo.DimProductSubcategory s ON s.ProductSubcategoryKey = p.ProductSubcategoryKey
JOIN dbo.DimProductCategory c ON c.ProductCategoryKey = s.ProductCategoryKey
GROUP BY d.CalendarYear, c.EnglishProductCategoryName
ORDER BY d.CalendarYear, sales DESC;
```

## Good to know

- Sales run from December 2010 to January 2014. Microsoft kept these dates in the 2025 release.
- Tables are in the `dbo` schema. Run `SET search_path TO dbo;` to leave out the `dbo.` prefix.
- Names are lowercase, so `dbo.DimCustomer` works without quotes.
- Text searches are case-sensitive. Use `ILIKE` to ignore case.
- The `sysdiagrams` table was left out because it only holds SQL Server Management Studio diagrams.
- Tested on PostgreSQL 16.

## License

The original database is © Microsoft Corporation, released under the MIT License. See [LICENSE](LICENSE).
