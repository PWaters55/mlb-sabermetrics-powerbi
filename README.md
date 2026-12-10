# \# MLB Historical Sabermetrics \& Franchise Analytics (`Power BI`)

# 

# A multi-fact \*\*Star-Schema\*\* Power BI semantic model and historical analytics dashboard built on \*\*Sean Lahman’s Baseball Database\*\* (1871–present). Designed to demonstrate enterprise-scale Power Query data engineering, composite key resolution, and custom sabermetric DAX measures.

# 

# \---

# 

# \## Architecture \& Data Engineering Goals

# \* \*\*Multi-Fact Star Schema:\*\* Centralizes `Fact\_Batting`, `Fact\_Pitching`, and `Fact\_Salaries` around conformed dimensions (`Dim\_Players`, `Dim\_Teams`, and `Dim\_Season`) using single-direction `1:\*` relationships.

# \* \*\*Power Query ETL \& Cleanup:\*\*

# &#x20; \* Resolves multi-stint player-seasons (`stint > 1` mid-season trades) via Power Query grouping/aggregation logic.

# &#x20; \* Constructs composite surrogate keys (`yearID-teamID`) to link seasonal franchise records cleanly without many-to-many ambiguity.

# &#x20; \* Standardizes legacy 19th-century `NULL` values (`CS`, `IBB`, `SO`) and concatenates null-safe player full names.

# \* \*\*Custom Sabermetric DAX:\*\* Calculates dynamic rate stats (`AVG`, `OBP`, `SLG`, `OPS`, `ERA`, `WHIP`) using `DIVIDE()` and time-intelligence era comparisons (`TOTALYTD`, `SAMEPERIODLASTYEAR`, rolling multi-year windows).

# 

# \---

# 

# \## Repository Structure

# \* `MLB\_Sabermetrics\_Dashboard.pbix` — Power BI Desktop semantic model and report \*(WIP)\*.

# \* `data/` — Core relational tables from the Lahman Baseball Database (`Batting`, `Pitching`, `People`, `Teams`, `Salaries`).

# \* `dax/measures.dax` — Plain-text documentation of all custom DAX measures.

# \* `images/` — Model view and dashboard screenshots \*(coming upon completion)\*.

# 

# \---

# 

# \## Data Source

# \* \*\*Sean Lahman’s Baseball Database\*\* (SABR / Chadwick Bureau open-source archive).

