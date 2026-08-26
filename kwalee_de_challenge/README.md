# Kwalee Data Engineer Challenge

**Author:** Aditi Rokade

---

## Quick note on environment

I went with Google Colab instead of Databricks Community Edition — mainly because I wanted something I could guarantee would work on interview day without any cluster startup delays or session timeouts. Colab has PySpark available via pip and the notebook handles the install automatically. It also runs locally if you have PySpark installed, and on Databricks too — the env is detected in the first cell.

---

## How to run

### Google Colab (recommended)

1. Open [colab.research.google.com](https://colab.research.google.com), go to **File → Upload notebook**, pick `kwalee_pipeline.ipynb`

2. Run the first cell (Section 0a) — it installs `pyspark==3.5.1`, takes about 30 seconds

3. Run the upload cell — a file picker opens. Upload your CSVs (3 files for day_0, 3 for day_1). You'll be asked which day each file belongs to and the notebook moves them into place

4. **First run — day_0 initial load:**
   - Make sure `DAYS_TO_PROCESS = [0]` in the config cell (Section 0b)
   - Runtime → Run all

5. **Second run — day_1 incremental:**
   - Change config to `DAYS_TO_PROCESS = [1]`
   - Runtime → Restart and run all
   - Bronze will detect day_0 partition already exists and skip it — only day_1 gets ingested
   - Silver and Gold get rebuilt from the full Bronze history

6. **Interview day — day_2:**
   - Upload the 3 day_2 files using the same upload cell
   - Change config to `DAYS_TO_PROCESS = [2]`
   - Runtime → Restart and run all

> One thing to be careful about: run each day separately, don't set `DAYS_TO_PROCESS = [0, 1]`. The whole point of the incremental design is that each day is a separate run — day_0 Bronze should never be touched again after the first run.

---

### Running locally

```bash
pip install pyspark==3.5.1 notebook
jupyter notebook kwalee_pipeline.ipynb
```

Put `day_0/` and `day_1/` in the same folder as the notebook. The path config auto-resolves to `os.getcwd()` for local runs.

### Databricks Community Edition

Upload the notebook via workspace import, put your CSV files on DBFS (`dbfs:/FileStore/kwalee/data/day_0/` etc.), update `DATA_ROOT` and `OUTPUT_ROOT` in Section 0b, attach a cluster and run all cells.

---

## What I built

A Medallion pipeline (Bronze → Silver → Gold) on PySpark. Each layer has a specific job:

```
Raw CSVs  (day_0/, day_1/, day_2/)
     │
     ▼
  BRONZE  — raw Parquet, partitioned by pipeline_day
            idempotent append — reruns won't duplicate data
     │
     ▼
  SILVER  — one row per conversion, with attribution attached
            last-click, 7-day window
            unattributed conversions kept (not dropped)
     │
     ▼
  GOLD    — ROAS aggregations
            campaign_roas, game_roas  (required)
            platform_roas, conversion_type_roas  (bonus)
```

---

## Attribution

The join chain is: `impressions → clicks → conversions`, linked by `impression_id` and then `device_id`.

Steps:
1. Join clicks to impressions (inner join on `impression_id`) to get `game_id`, `cost_usd`, `platform` onto each click
2. Left-join conversions to enriched clicks on `device_id`
3. Filter to pairs where `click_ts <= conv_ts <= click_ts + 7 days`
4. If a device had multiple qualifying clicks, keep the most recent one (last-click)
5. Conversions with no `device_id` or no matching click stay in the dataset with `is_attributed = False` — I didn't want to throw away that revenue data

---

## ROAS

```
ROAS% = (total_revenue_usd / total_cost_usd) * 100
```

If `total_cost_usd` is zero or null the result is set to null rather than infinity — there are some zero-cost campaigns in the data (camp_009).

---

## Incremental design

| Layer | Approach | Reason |
|-------|----------|--------|
| Bronze | Append, skip if partition exists | Raw data should only ever be written once per day |
| Silver | Full overwrite each run | A day_1 conversion can be attributed to a day_0 click, so you need the full click history every time |
| Gold | Full overwrite each run | It's derived from Silver and fast to recompute |

The key thing is Bronze is the only truly append-only layer. Silver and Gold are always rebuilt from scratch but that's fine at this scale — the whole pipeline runs in under a minute.

---

## Decisions I made and why

**Parquet not Delta Lake** — Delta needs `delta-spark` as an extra dependency and I didn't want an install step that could fail mid-interview. Plain Parquet with partition-based idempotency gives the same guarantees for this use case. In production I'd use Delta or Iceberg (I've used Delta Lake on EMR in my current role).

**Full overwrite for Silver and Gold** — simple and correct. The dataset is small. A Delta MERGE would be the right call at scale but adds complexity that isn't needed here. I've written about this trade-off in NOTES.md.

**Last-click attribution** — most common default in the mobile attribution world (AppsFlyer, Adjust both default to this). The spec didn't say which model to use so I went with the industry standard. ASSUMPTIONS.md A1 covers this in detail.

---

## Limitations worth knowing about

- The ROAS denominator only counts cost from impressions that ended up in an attributed conversion chain. It doesn't count all impressions for a campaign. This means ROAS can look higher than reality. I've written up the fix in NOTES.md — it's a straightforward Bronze rollup join but I ran out of time.
- Silver overwrites get slower as data accumulates. Delta MERGE partitioned by date is the fix.
- 7-day window is hardcoded — should be a config param.
- No data quality checks between Bronze and Silver. Would add Deequ or Great Expectations in production.

Full detail in ASSUMPTIONS.md and NOTES.md.
