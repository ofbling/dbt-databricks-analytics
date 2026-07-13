# PROJECT_PLAN — dbt Databricks Analytics

Production-grade dbt project (second portfolio project). Learning goal: close
interview gaps in dimensional modeling, sources, dev/prod environments, and
branch-based deployment.

---

## ▶️ RESUME HERE EVERY SESSION (copy this block)

Open PowerShell, then run:

```
cd ~\Documents\dbt-databricks-analytics
.venv\Scripts\Activate.ps1
cd my_warehouse
dbt --version
```

`(.venv)` should show at the prompt. `dbt --version` should list the `databricks` plugin.

**Only if running `dbt build --profiles-dir .` (the env-var / CI profile), also set:**

```
$env:DBT_HOST = "dbc-e94f519f-90c1.cloud.databricks.com"
$env:DBT_HTTP_PATH = "/sql/1.0/warehouses/0a91f38e8cbdcb02"
$env:DBT_TOKEN = "dapi..."     # paste real token; regenerate in Databricks if expired
```

Env vars are per-session — they vanish on shutdown/terminal close. Re-set each session.
Normal `dbt debug` / `dbt build` (no `--profiles-dir`) uses ~/.dbt/profiles.yml and does
NOT need these.

**If dbt debug/build times out:** the serverless SQL warehouse auto-stops when idle.
Start it in the Databricks UI (or the first query wakes it after a few seconds).

---

## Connection values (reuse — warehouse unchanged from first project)

- host: `dbc-e94f519f-90c1.cloud.databricks.com`  (no https://)
- http_path: `/sql/1.0/warehouses/0a91f38e8cbdcb02`
- token: regenerate in Databricks → Settings → Developer → Access tokens (do NOT commit)
- catalog: `analytics`
- schemas: `dev` and `prod`

---

## Environment

- Databricks Free Edition (serverless SQL warehouse, Unity Catalog)
- Windows / PowerShell / VS Code
- dbt-databricks adapter
- Source data: `samples.tpch` (confirmed present) — used as dbt SOURCES, not seeds

---

## Locked decisions (do not re-open)

- **Batch only. No streaming** — dbt is a batch tool; Free Edition can't stream.
  Incremental models are the "growing data" approach instead.
- **Real source = `samples.tpch` tables read as dbt sources** (not a seed). In dbt-databricks,
  `database:` means catalog, so source uses `database: samples`, `schema: tpch`.
- **Two dbt targets:** `dev` → `analytics.dev`, `prod` → `analytics.prod`.
- **Two git branches:** `dev` (development) and `main` (prod). Develop on `dev`, promote to `main`.
- **Credentials via `env_var()` + GitHub secrets.** Nothing secret in the repo.
- This is a personal learning/portfolio project — present it as a PROJECT, never as work
  experience.

---

## Foundation setup (do first, from memory — done at least once already)

- [ ] A. Databricks: create catalog `analytics` (schemas dev/prod auto-created by dbt)
- [ ] B. GitHub: new PUBLIC repo `dbt-databricks-analytics`, add a one-line README
- [ ] C. Clone locally:
      ```
      cd ~\Documents
      git clone https://github.com/<you>/dbt-databricks-analytics.git
      cd dbt-databricks-analytics
      ```
- [ ] D. Env + dbt:
      ```
      python -m venv .venv
      .venv\Scripts\Activate.ps1
      pip install dbt-databricks
      dbt init my_warehouse          # databricks; catalog=analytics; schema=dev; threads=4
      cd my_warehouse
      dbt debug                      # must be green before proceeding
      ```
- [ ] E. Env-var `my_warehouse\profiles.yml` with BOTH dev and prod targets (schema differs)
- [ ] F. Root `.gitignore` (.venv/, logs/, my_warehouse/target/, my_warehouse/dbt_packages/);
      materializations in dbt_project.yml (staging: view, marts: table); delete models/example/
- [ ] G. Create branches: `git checkout -b dev` then `git push -u origin dev`. Develop on `dev`.
- [ ] H. CI/CD + GitHub secrets: DEFERRED until models exist (later phase, env-aware).

**Foundation done =** cloned repo, active venv, `dbt init` project (`my_warehouse`),
`dbt debug` green against `analytics`, dev+prod profile, gitignore/materializations,
`main` + `dev` branches pushed, empty `dbt build` green.

---

## The plan (5 phases)

**Phase 1 — Replace seed with sources.**
Declare `samples.tpch` tables as dbt sources (`_tpch_sources.yml`, `database: samples`,
`schema: tpch`). Build one staging model per source table (stg_tpch__orders, __customer,
__lineitem, __part). Staging's real job here: rename cryptic source columns
(o_orderkey → order_key, etc.) to clean names. No seed.

**Phase 2 — Dimensional modeling (star schema).**
Marts: dimension tables (dim_customers, dim_parts) + fact table (fct_orders or
fct_line_items). Add tests incl. relationship tests (fact FK → dim PK). This is the
Power-BI-facing fact/dimension modeling.

**Phase 3 — Dev/prod environments.**
`dbt build --target dev` (→ analytics.dev) vs `--target prod` (→ analytics.prod).

**Phase 4 — Git dev/main branching + environment-aware CI/CD.**
Update GitHub Actions: push to `dev` builds to dev schema, merge to `main` builds to prod.
Promotion flow: feature → PR into dev (CI) → PR dev → main (deploy to prod).

**Phase 5 — Advanced (optional).**
Convert fact table to an incremental model. Generate + publish dbt docs (lineage).

---

## WHERE I AM NOW

<!-- Update this line each session, e.g. "Foundation done, dbt debug green, starting Phase 1" -->
Setting up the new repo / foundation.

---

## How I want help (paste into any new chat)

I'm a data engineer (4 yrs, Azure/Databricks/PySpark/Fabric). First project
(github.com/<me>/dbt-databricks-cicd, seed-based, CI/CD via GitHub Actions) is DONE.
This is a second, more production-grade project. Keep hand-holding lighter than a
total beginner — I write the SQL/models myself and come back when stuck. Push back on
my assumptions, flag mistakes directly, don't let me over-engineer or pass a personal
project off as work experience.

Reminder to self: this is my second project before applying. Highest-value move is
getting the finished repo onto my resume and applications OUT — build this in parallel
with applying, not instead of it.
