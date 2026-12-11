# MovieCo Rental Database: SQL Analysis

A relational database and set of analytical T-SQL queries for a movie rental business, built in SQL Server Management Studio (SSMS) as part of my M.S. in Business Analytics coursework at Suffolk University.

## Relational design and analysis
- **Schema design:** six normalized tables (`PRICE`, `MOVIE`, `VIDEO`, `MEMBERSHIP`, `RENTAL`, `DETAILRENTAL`) with primary keys, a composite key on `DETAILRENTAL`, and foreign keys enforcing every relationship.
- **Analytical queries:**
  1. Rental transactions above average in both video count and total fee (`GROUP BY` + `HAVING` with subqueries)
  2. Longest rental duration for returned videos (CTE + `DATEDIFF`)
  3. Members with above-average rental charges, including assessed late fees on returned items (`DATEDIFF`, `CASE`, CTE and `ISNULL`)
  4. Top genres by rental income, count and average fee (`TOP`, aggregation), to support pricing decisions

## Skills demonstrated
`JOIN`s across 5 tables, CTEs, subqueries, aggregation, `HAVING`, NULL handling, date arithmetic, DDL with constraints.

## Files
| File | Description |
|---|---|
| `schema.sql` | `CREATE TABLE` statements in dependency order |
| `sample_data.sql` | Invented sample data (8 members, 8 movies, 14 videos, 8 rentals) |
| `queries.sql` | The four analysis queries |

## Reproducibility

SQL Server / SSMS, using an isolated database. Execute `schema.sql`, `sample_data.sql` and `queries.sql` in dependency order.

## Expected analytical results (synthetic sample)
- **Query 1:** rentals 5001, 5003 and 5007
- **Query 2:** rental 5003 (8 days), all four videos
- **Query 3:** members 302 ($62.50) and 301 ($22.50), above the active-member average of $15.21
- **Query 4:** five genres returned (six exist, so `TOP 5` drops the lowest)

The rental-charge calculation multiplies the daily late-fee rate by the number of late days on returned videos. Outstanding late fees are excluded. These are assessed charges, not verified cash receipts. Sample outputs were independently reconciled against the committed synthetic data; native SQL Server execution has not been repeated.

## Tech
SQL Server (T-SQL), SSMS
