# MLB Historical Sabermetrics & Franchise Analytics (`Power BI`)

A multi-fact **Star-Schema** Power BI semantic model and historical analytics dashboard built on **Sean Lahman’s Baseball Database** (1871–present). Designed to demonstrate enterprise-scale Power Query data engineering, composite key resolution, and custom sabermetric DAX measures.

---

## Architecture & Data Engineering Goals
* **Multi-Fact Star Schema:** Centralizes `Fact_Batting`, `Fact_Pitching`, and `Fact_Salaries` around conformed dimensions (`Dim_Players`, `Dim_Teams`, and `Dim_Season`) using single-direction `1:*` relationships.
* **Power Query ETL & Cleanup:**
  * Resolves multi-stint player-seasons (`stint > 1` mid-season trades) via Power Query grouping/aggregation logic.
  * Constructs composite surrogate keys (`yearID-teamID`) to link seasonal franchise records cleanly without many-to-many ambiguity.
  * Standardizes legacy 19th-century `NULL` values (`CS`, `IBB`, `SO`) and concatenates null-safe player full names.
* **Custom Sabermetric DAX:** Calculates dynamic rate stats (`AVG`, `OBP`, `SLG`, `OPS`, `ERA`, `WHIP`) using `DIVIDE()` and time-intelligence era comparisons (`TOTALYTD`, `SAMEPERIODLASTYEAR`, rolling multi-year windows).

---

## Repository Structure
* `MLB_Sabermetrics_Dashboard.pbix` — Power BI Desktop semantic model and report *(WIP)*.
* `data/` — Core relational tables from the Lahman Baseball Database (`Batting`, `Pitching`, `People`, `Teams`, `Salaries`).
* `dax/measures.dax` — Plain-text documentation of all custom DAX measures.
* `images/` — Model view and dashboard screenshots *(coming upon completion)*.

---

## Data Source & Domain Reference
* **Dataset:** [Sean Lahman’s Baseball Database](https://sabr.org/lahman-database/) (SABR open-source relational archive, 1871–present).
* **Schema & Data Dictionary Context:** Based on database creator Sean Lahman's [2024 SABR Analytics Database Architecture Session](http://www.youtube.com/watch?v=DyIn1mDxL-A), which outlines the relational structure, multi-stint records (`stint`), `IPouts` integer encoding, and 19th-century historical `NULL` conventions addressed in this semantic model.

