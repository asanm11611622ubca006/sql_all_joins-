# Visual Guide to All SQL Joins in PostgreSQL 🐘

An interactive, visual-first Jupyter Notebook ([`sql_joins_visual_guide.ipynb`](sql_joins_visual_guide.ipynb)) for mastering **every SQL `JOIN` type** in **PostgreSQL**—complete with custom Venn diagrams, row-by-row matching visuals, live PostgreSQL queries, common join traps, and hands-on challenges.

![SQL Joins Visual Cheat Sheet](images/10_cheatsheet.png)

---

## What You Will Learn

Each section pairs a **visual diagram** with **executable PostgreSQL queries** and **styled table outputs** (with `NULL` values highlighted):

| # | Topic | What It Covers |
|---|-------|----------------|
| 1 | **Sample Dataset (`joins_lab`)** | `employees`, `departments`, `projects`, `sizes`, `colors` with intentional `NULL`s and unmatched rows |
| 2 | **`INNER JOIN`** | Only rows with matching keys in both tables |
| 3 | **`LEFT JOIN` (`LEFT OUTER JOIN`)** | All rows from the left table + matching right rows (`NULL` if missing) |
| 4 | **`LEFT` Anti-Join** | Finding unmatched left rows (`WHERE d.dept_id IS NULL`) |
| 5 | **`RIGHT JOIN` (`RIGHT OUTER JOIN`)** | All rows from the right table + matching left rows |
| 6 | **`RIGHT` Anti-Join** | Finding unmatched right rows (`WHERE e.emp_id IS NULL`) |
| 7 | **`FULL OUTER JOIN`** | Everything from both tables, `NULL`-padded on either side |
| 8 | **`FULL` Anti-Join** | Symmetric difference: rows existing in only one table |
| 9 | **`CROSS JOIN`** | Cartesian product ($M \times N$ combinations) |
| 10 | **`SELF JOIN`** | Joining a table to itself (`employee → manager` hierarchy) |
| 11 | **`USING (col)` & `NATURAL JOIN`** | Shorthand syntax and why `NATURAL JOIN` is risky in production |
| 12 | **Multi-Table Joins & Traps** | 3-table joins, 1-to-many row multiplication, and `ON` vs `WHERE` in `LEFT JOIN` |
| 13 | **Visual Cheat Sheet & Challenges** | Summary poster + 5 practice challenges with collapsible solutions |

---

## Visual Learning Previews

### Practice Dataset (`joins_lab`)
![Sample Tables](images/00_sample_tables.png)

### Venn + Row-by-Row Matching Diagrams
![LEFT JOIN Diagram](images/02_left_join.png)
![SELF JOIN Diagram](images/09_self_join.png)

---

## Quick Start

### 1. Prerequisites
- **PostgreSQL** (tested on PostgreSQL 18, `localhost:5432`, `dbname=postgres`, `user=postgres`)
- **Python 3.10+** with:
  ```bash
  pip install pandas sqlalchemy psycopg2-binary jupyter
  ```

### 2. Run the Notebook
1. Clone this repository:
   ```bash
   git clone https://github.com/asanm11611622ubca006/sql_all_joins-.git
   cd sql_all_joins-
   ```
2. Open `sql_joins_visual_guide.ipynb` in **VS Code** or **JupyterLab / Jupyter Notebook**.
3. Run the first code cell and enter your PostgreSQL password when prompted (`getpass` is used so **no passwords or keys are stored** in the repo).
4. Run the remaining cells to create the `joins_lab` schema and explore all joins interactively.

---

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── sql_joins_visual_guide.ipynb   # Main interactive PostgreSQL notebook
└── images/                        # 11 custom visual join diagrams
    ├── 00_sample_tables.png
    ├── 01_inner_join.png
    ├── 02_left_join.png
    ├── 03_left_anti_join.png
    ├── 04_right_join.png
    ├── 05_right_anti_join.png
    ├── 06_full_outer_join.png
    ├── 07_full_anti_join.png
    ├── 08_cross_join.png
    ├── 09_self_join.png
    └── 10_cheatsheet.png
```
