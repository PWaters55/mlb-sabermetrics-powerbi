# MLB Historical Sabermetrics & Franchise Analytics (`Power BI`)

An interactive **Power BI** multi-fact Star-Schema semantic model and sabermetrics analytics dashboard built on Sean Lahman's Baseball Database. Designed as an enterprise-scale **PL-300** portfolio capstone covering Power Query ETL, inactive-relationship DAX (`USERELATIONSHIP`), Row-Level Security (RLS), anomaly detection, bookmark chart toggles, and dynamic player career drill-through[cite: 3, 4].

📄 **[View Static Multi-Page PDF Report](./MLB_Sabermetrics_Report.pdf)** | 🧮 **[View DAX Measures (`dax/measures.dax`)](./dax/measures.dax)**

---

## Page 1 — League & Era Overview
![League and Era Overview](images/League%20and%20Era%20Overview.png)

* **Historical Era Trends:** Continuous `Dim_Season[Season Date]` timeline (formatted as `yyyy`) with **Trend line** and **Find anomalies** enabled to surface outlier offensive eras.
* **Decomposition Tree:** Interactive root-cause breakdown across League → Franchise → Player.
* **Leaderboard & Duplicate-Name Disambiguation:** Uses a custom `Player Display Name` field (appending debut year, e.g., `Jim Abbott (1989)`) so players with identical names never collide in slicers, rankings, or drill-through[cite: 3].

---

## Page 2 — Historical Performance & Payroll Efficiency
![Historical Performance and Payroll Efficiency](images/Historical%20Performance%20and%20Payroll%20Efficiency.png)

* **Franchise Efficiency Scatter:** Compares **`Team Payroll`** vs. **`Wins`** sized by **`Team Home Runs`**, separating small-market overachievers from high-spend franchises.
* **Bookmark Chart Toggle:** Selection Pane + Bookmark buttons toggle the right-hand ranking visual cleanly between **`Team Payroll`** and **`Cost Per Win`** while preserving active Year/League slicer selections.

---

## Page 3 — Player Profile (Dynamic Drill-Through)
![Player Profile](images/Player%20Profile.png)

* **Dynamic Header & Back Navigation:** Driven by `SELECTEDVALUE(People[Player Display Name])` with a hidden drill-through tab accessible from Page 1.
* **Two-Way Batting & Pitching Support:** Includes career rate cards (`AVG`, `OBP`, `SLG`, `OPS`, `ERA`, `WHIP`), a season-by-season **WHIP toggle chart**, and a stint-level breakdown table using `Batting[teamID]` to avoid cross-join duplication across inactive `Teams` relationships[cite: 3].

---

## Star-Schema Data Model & DAX Engineering
* **Architecture:** Conformed `Dim_Season` and `People` dimensions connected to `Batting`, `Pitching`, `Salaries`, and `Teams` via `1:*` relationships, with inactive dotted `Teams[Season_Team_Key]` links activated on demand via `USERELATIONSHIP`[cite: 3].
* **Row-Level Security (RLS):** Validated `AL_Manager` (`[lgID] = "AL"`) and `NL_Manager` (`[lgID] = "NL"`) roles on `Teams`.
* **Key Measures ([`dax/measures.dax`](dax/measures.dax)):**
  * **Batting Rates:** `Total Home Runs`, `Total Hits`, `Total At Bats`, `Total Bases`, `AVG`, `OBP`, `SLG`, `OPS`
  * **Pitching Rates:** `Innings Pitched`, `ERA`, `WHIP`
  * **Franchise (`USERELATIONSHIP`):** `Team Home Runs`, `Team Payroll`, `Cost Per Win`
  * **Filter Modifiers & Ranking:** `% of League Home Runs` (`REMOVEFILTERS`), `Career Home Runs` (`ALLEXCEPT`), `Player OPS Rank` (`RANKX`), `Player Profile Title` (`SELECTEDVALUE`)

---

## Repository Contents
* `MLB_Sabermetrics_Dashboard.pbix` — Complete Power BI Desktop file (semantic model, RLS, bookmarks, and 3-page report).
* `MLB_Sabermetrics_Report.pdf` — Static multi-page PDF export of all report pages.
* `dax/measures.dax` — Plain-text export of all measures from `Key Measures`.
* `data/` — Core Lahman CSV subset (`Batting.csv`, `Pitching.csv`, `People.csv`, `Teams.csv`, `Salaries.csv`).
* `images/` — Report page screenshots.

---

## Data Source & Domain Reference
* **Dataset:** [Sean Lahman’s Baseball Database](https://sabr.org/lahman-database/) (SABR open-source relational archive, 1871–present).
* **Schema & Data Dictionary Context:** Based on database creator Sean Lahman's [2024 SABR Analytics Database Architecture Session](http://www.youtube.com/watch?v=DyIn1mDxL-A), which outlines the relational structure, multi-stint records (`stint`), `IPouts` integer encoding, and 19th-century historical `NULL` conventions addressed in this semantic model.

