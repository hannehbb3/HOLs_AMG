# AMG Hands-On Lab: Participant Guide

**Session:** Tue Dec 15, 2026, 1:00 to 3:00 PM ET, Stamford, CT
**What you need:** a laptop, a browser, your lab account login, and the 3 files in `data/`

You each have your own Snowflake account. Nothing you do affects anyone else, so experiment freely. All data is synthetic; affiliate, fund and advisor names are fictional.

---

## 1. Before you start (5 minutes)

1. Log in to your lab account with the URL and credentials you received. Your role is `ACCOUNTADMIN`.
2. In the left menu, open **Projects > Workspaces**.
3. Import the notebooks: in your workspace, choose **+ Add new > Upload files** (or drag and drop) and add every file in `notebooks/`.
4. Keep the `data/` folder handy on your laptop. You will upload three files from it in Modules 1 and 4 (plus `q4_pipeline_tracker.xlsx` if you try the Excel bonus).
5. **Connect the notebook to compute.** Open `00_setup.ipynb`, then click **Connect** in the notebook toolbar.
   - Choose **Create new service** (first time only).
   - **Service name:** `AMG_HOL_SERVICE`
   - **Compute pool:** the default CPU pool (`SYSTEM_COMPUTE_POOL_CPU`).
   - **Runtime:** leave the default (latest CPU runtime).
   - **Idle timeout:** pick **60 minutes** (the default is 24 hours).
   - Click **Create and connect**. The first start takes 1 to 3 minutes. Wait until the toolbar shows **Connected**.
   - For every other notebook (01 to 99), click **Connect** and pick `AMG_HOL_SERVICE`. Don't create a new one each time.
6. Click **Run all**. You don't need to pick a warehouse for this notebook: setup creates `AMG_HOL_WH` and switches to it for you.
7. Every later notebook (01 onward) starts with a `USE WAREHOUSE AMG_HOL_WH;` cell, so **Run all** uses the lab warehouse even if the toolbar shows a different one.

When the last cell shows **PASS** on every row, you are ready.

---

## 2. Run order

| # | Notebook | Time | What you do | Success criterion |
|---|---|---|---|---|
| 00 | `00_setup` | 5 min | Build the environment and synthetic SQL Server domain | Setup effort |
| 01 | `01_land_the_data` | 20 min | Upload a spreadsheet, infer its schema, load it | Ease of ingest |
| 02 | `02_gold_layer` | 20 min | Build bronze, silver, gold with Dynamic Tables; change a rule | Ease of use and admin |
| 03 | `03_day_in_the_life` | 20 min | Answer three business asks; fix a mapping end to end | Self-serve access |
| 04 | `04_third_party_data` | 20 min | Two providers, new column, bad-row approval, name matching | Ingestion, matching, validation |
| 05 | `05_access_ai_bi` | 15 min | Masking, row access, audit, semantic view, CoWork agent | Security, AI, BI |
| 06 | `06_your_own_asks` | 10 min+ | Exercises; then your own questions | Ease of use without help |
| | `06_answer_key` | | Answers to the exercises | |
| 07 | `07_bonus_excel` | 15 min, optional | **Bonus / take-home:** load a real multi-tab `.xlsx` (banner rows, TOTAL row) with one `CALL`, then reuse it on your own workbooks | Ease of ingest, no CSV conversion |
| 99 | `99_reset` | | Catch up if you fall behind, or start over | |

Every module ends with a **CHECKPOINT** cell. Every row should say **PASS**.

---

## 3. Uploading a file

1. Left menu **Catalog > Database Explorer > AMG_HOL > BRONZE > Stages > HOL_UPLOADS**.
2. **+ Files** (top right), drop the file, **Upload**.
3. Back in the notebook, run the next cell.

Each upload step also has an **optional fallback cell** that writes the same file into the stage with SQL. Use it only if the upload doesn't work.

---

## 4. If something goes wrong

| Symptom | Fix |
|---|---|
| A checkpoint says FAIL | Re-run that module with **Run all**. All modules are safe to rerun. |
| "Object does not exist" | An earlier module didn't finish. Open `99_reset` and run the catch-up for the previous module. |
| `AI functions reachable` = FAIL | Re-run the first cell of `00_setup` (cross-region inference), wait a minute, re-run the checkpoint. |
| Notebook won't run / "Not connected" | Toolbar **Connect**, choose `AMG_HOL_SERVICE` (or create it on the default CPU pool). |
| Service stuck starting | Wait 2 to 3 minutes; if still stuck, **Connected > Manage service**, suspend, then reconnect. |
| "No active warehouse" | Notebook toolbar: choose `AMG_HOL_WH`, or run `USE WAREHOUSE AMG_HOL_WH;`. |
| Upload button missing | Use the fallback cell under that step. |
| You want to start over | `99_reset`, **Full reset** cell, then `00_setup`. |

---

## 5. After the lab: try it with your own data

The lab is a pattern you can reuse. To point it at AMG data (public, non-sensitive only, per AMG's trial decision):

| Lab object | Replace with |
|---|---|
| `BRONZE.SRC_ADVISORS`, `SRC_PRODUCTS`, `SRC_FLOWS`, `SRC_AFFILIATES` | Extracts from one SQL Server reporting database (CSV export uploaded to a stage, or a connector such as Openflow) |
| `affiliate_targets.csv` | Any Excel file saved as CSV; Module 1 works unchanged |
| `provider_a_holdings.csv`, `provider_b_holdings_v2.csv` | Real provider files; edit the column mapping in `SILVER.PROVIDER_HOLDINGS_MAPPED` |
| `SILVER.CHANNEL_MAP`, `SILVER.EXCLUDED_FIRMS` | Your real business rules |
| `GOV.REGION_ENTITLEMENTS` | Your real role-to-region (or role-to-affiliate) entitlements |
| Semantic view YAML in Module 5 | Your metric definitions and synonyms |

**Connect Tableau or Power BI:**
- Server: `<account_identifier>.snowflakecomputing.com` (Snowsight: your user menu > **Account > View account details**)
- Warehouse `AMG_HOL_WH`, database `AMG_HOL`, schema `GOLD`, role `AMG_HOL_ANALYST` to see the governed view
- Masking and row access apply in BI exactly as in the notebooks

**Keep learning:** Snowflake free practitioner training at [learn.snowflake.com](https://learn.snowflake.com).

---

## 6. Cost

Everything runs on one X-Small warehouse that suspends after 60 seconds idle. The full lab uses a few credits at most. Notebooks also run on a small notebook service (compute pool), which bills separately while connected; it suspends after the idle timeout you chose (60 minutes), or suspend it yourself via **Connected > Suspend**. Check your usage under **Admin > Cost Management**. Module 6 has a **Check your credits** cell that queries warehouse credits for the last day. `ACCOUNT_USAGE` can lag by a few hours, so use the Cost Management page for live numbers.

*Prepared by Snowflake for AMG. Synthetic data only.*
