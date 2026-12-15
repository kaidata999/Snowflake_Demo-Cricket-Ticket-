# End-to-End Snowflake Project: Cricket Match Analytics
 
An end-to-end data engineering project built entirely in **Snowflake**. It loads **2,400+ nested JSON files** of ball-by-ball cricket match data, refines them through a **medallion-style layered architecture** (land → raw → clean → consumption), and models the result as a **star schema** ready for analytics.
 
> 📄 The full walkthrough, with all SQL scripts and notes, is in the Word document in this repository.
 
---
 
## Architecture
 
```mermaid
flowchart LR
    A[JSON files<br/>.json.gz] --> B[LAND<br/>internal stage + JSON file format]
    B -- "COPY INTO" --> C[RAW<br/>transient table<br/>OBJECT / VARIANT / ARRAY]
    C -- "LATERAL FLATTEN" --> D[CLEAN<br/>match / player / delivery tables]
    D -- "INSERT ... SELECT" --> E[CONSUMPTION<br/>star schema<br/>dimensions + facts]
```
 
| Schema | Purpose | Key objects |
|---|---|---|
| `cricket.land` | File landing zone | Internal stage `my_stg`, file format `my_json_format` |
| `cricket.raw` | Raw JSON with root elements extracted, plus file metadata for lineage | `match_raw_tbl` (transient) |
| `cricket.clean` | Flattened, typed and cleaned data | `match_detail_clean`, `player_clean_tbl`, `delivery_clean_tbl` |
| `cricket.consumption` | Analytics-ready star schema | `date_dim`, `team_dim`, `player_dim`, `venue_dim`, `referee_dim`, `match_type_dim`, `match_fact`, `delivery_fact` |
 
---
 
## Pipeline Walkthrough
 
### 1. Land: stage and file format
- An internal stage holds the compressed JSON files (`@my_stg/cricket/json/`).
- The JSON file format uses `STRIP_OUTER_ARRAY = TRUE` and `NULL_IF` handling.
- Files are previewed straight from the stage before loading, using `$1:<path>` notation.
 
### 2. Raw: load the JSON as-is
```sql
COPY INTO cricket.raw.match_raw_tbl FROM (
    SELECT t.$1:meta::object, t.$1:info::variant, t.$1:innings::array,
           metadata$filename, metadata$file_row_number,
           metadata$file_content_key, metadata$file_last_modified
    FROM @cricket.land.my_stg/cricket/json
         (file_format => 'cricket.land.my_json_format') t
) ON_ERROR = CONTINUE;
```
- Each JSON root element is stored in the semi-structured type that fits it:
  - `OBJECT` for `meta`, a single object
  - `VARIANT` for `info`, which is nested
  - `ARRAY` for `innings`
- File metadata (file name, row number, content hash key, last-modified time) is kept for **lineage and auditing**.
- The raw table is a **transient table**, which has no Fail-safe and limited Time Travel, to cut storage cost for data that can be reloaded.
 
### 3. Clean: flatten and type the nested JSON
- **Match details**: event, stage, date parts, match type, season, city, venue, teams, result, winner and toss, extracted with `:` path notation and `::` casts.
- **Players**: `LATERAL FLATTEN` over `info:players` gives one row per player per team.
- **Deliveries (ball-by-ball)**: multi-level flattening, `innings → overs → deliveries`. `OUTER => TRUE` on `extras` and `wickets` keeps balls that had no extra and no wicket.
- `NOT NULL` constraints are added to the clean tables afterwards.
 
```sql
FROM cricket.raw.match_raw_tbl m,
     LATERAL FLATTEN(input => m.innings)               i,
     LATERAL FLATTEN(input => i.value:overs)           o,
     LATERAL FLATTEN(input => o.value:deliveries)      d,
     LATERAL FLATTEN(input => d.value:extras,  outer => TRUE) e,
     LATERAL FLATTEN(input => d.value:wickets, outer => TRUE) w
```
 
### 4. Consumption: star schema
**Dimensions**: `date_dim`, `team_dim`, `player_dim`, `venue_dim`, `referee_dim`, `match_type_dim`. They use auto-increment surrogate keys, and `date_dim` is generated from a date range.
 
**Facts**
- `match_fact` (one row per match): overs, balls, extras, total score and wickets for each team, plus toss winner, toss decision, result and winner, with foreign keys to every dimension.
- `delivery_fact` (one row per ball): bowler, batter, non-striker, over, runs, extra runs and type, and dismissal details.
 
```mermaid
erDiagram
    match_fact }o--|| date_dim : date_id
    match_fact }o--|| team_dim : "team_a / team_b / winner"
    match_fact }o--|| venue_dim : venue_id
    match_fact }o--|| match_type_dim : match_type_id
    match_fact }o--|| referee_dim : referee_id
    delivery_fact }o--|| match_fact : match_id
    delivery_fact }o--|| player_dim : "bowler / batter / non-striker"
    delivery_fact }o--|| team_dim : team_id
```
 
---
 
## Key Concepts Demonstrated
 
| Concept | Where |
|---|---|
| Internal stages and file formats | Land |
| `COPY INTO` with transformation and `ON_ERROR` handling | Raw |
| Semi-structured types: `OBJECT`, `VARIANT`, `ARRAY` | Raw |
| File metadata columns for lineage | Raw |
| Transient tables for cost optimisation | Raw / Clean |
| `:` path notation, `::` casting, `LATERAL FLATTEN`, `OUTER => TRUE` | Clean |
| Dimensional modelling (star schema, surrogate keys, FK constraints) | Consumption |
 
### Production notes
- **Schema evolution**: Snowflake's `ENABLE_SCHEMA_EVOLUTION` with `MATCH_BY_COLUMN_NAME` handles newly added columns automatically, but not renamed or dropped ones. Storing the data as `VARIANT` upstream and mapping columns explicitly downstream is the more robust pattern.
- **CTAS vs `MERGE`**: `CREATE TABLE AS SELECT` rewrites the whole table on every run and can break downstream BI if the schema changes. In production, create the table first and load it incrementally with `MERGE INTO ... WHEN MATCHED UPDATE / WHEN NOT MATCHED INSERT`.
 
---
 
## Next Steps
- Automate incremental loads with **Streams + Tasks** (raw → clean → consumption)
- Build a **Snowsight dashboard** on the consumption layer
- Replace CTAS in the clean layer with `MERGE`-based incremental upserts
 
---
 
## Tech Stack
**Snowflake** (stages, file formats, `COPY INTO`, semi-structured data, `LATERAL FLATTEN`, transient tables) · **SQL** · **Dimensional modelling**
 
