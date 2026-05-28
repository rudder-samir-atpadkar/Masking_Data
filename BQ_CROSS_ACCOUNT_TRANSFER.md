# BigQuery Cross-Account Transfer + Run SQL — Manual Pipeline

## TL;DR

For ~1–1.5 GB on-demand cross-project (or cross-account) transfer:
**`bq cp` for the copy + `bq query` for the SQL, wrapped in one script you run manually.**
Cross-project copies in the same region are metadata-only — practically instant and free. Cross-region needs BQ Data Transfer Service.

---

## Prerequisites (one-time setup)

1. Install **gcloud CLI** and the **bq** tool (comes with gcloud).
2. Create or pick a **service account** (recommended over a personal login for repeatable runs). Grant it:
   - On the **source** project: `roles/bigquery.dataViewer` + `roles/bigquery.jobUser`
   - On the **destination** project: `roles/bigquery.dataEditor` + `roles/bigquery.jobUser`
3. Authenticate locally:
   ```bash
   gcloud auth activate-service-account --key-file=path/to/key.json
   ```
4. Confirm the **region** of both datasets (`bq show source-project:source_dataset`). Same region = use Approach A. Different region = use Approach B.

### Cross-organization setup (client GCP ↔ your company GCP)

If the two projects live under **different Google Cloud organizations** (e.g. one is the client's account, one is yours), BigQuery still treats this the same way — what matters is that **one identity** holds both permissions above. The only difference is the IAM grant crosses orgs.

Pick one of these patterns:

- **Preferred — your SA reads from the client's project.**
  Client's admin adds `your-sa@your-company.iam.gserviceaccount.com` to the source dataset with `roles/bigquery.dataViewer` + `roles/bigquery.jobUser`. You authenticate as that SA locally and run everything from your side.

- **Alternative — client's SA writes into your project.**
  You add their SA to your destination dataset with `roles/bigquery.dataEditor` + `roles/bigquery.jobUser`. They trigger the copy from their side. Use only if they own the automation.

- **Fallback — GCS hand-off (if cross-org IAM is blocked).**
  Some orgs set the `iam.allowedPolicyMemberDomains` constraint, which blocks adding external identities. In that case:
  1. Source side exports the data to a GCS bucket as Parquet.
  2. Bucket grants read access to your SA (or makes objects available via signed URL).
  3. Your side loads from GCS into your destination dataset (`bq load`).

Things to know about cross-org:

- **Billing:** the project where the **job runs** pays for query/compute. `bq cp` is free in the same region. Destination **storage** is billed to whoever owns the destination project (usually you).
- **Same-region copy stays free.** Cross-region cross-org copies use the Data Transfer Service (Approach B) and incur network egress cost on the source side.
- **Org policy can block external principals.** If the client cannot add your SA directly, ask them to whitelist your domain on `iam.allowedPolicyMemberDomains`, or fall through to the GCS approach.

Once an identity with both permissions exists, **Approach A and Approach B below work unchanged**.

---

## Approach A — Same region (fastest, free, recommended)

### Step 1 — Copy table(s) cross-project

```bash
bq cp -f source-project:source_dataset.source_table \
         dest-project:dest_dataset.dest_table
```

- `-f` overwrites the destination if it exists.
- Same-region copy is metadata-only → seconds, **no query cost**.
- For multiple tables, loop over them, or use a **dataset copy** (Approach B Step 1) with same-region.

### Step 2 — Run your SQL scripts in destination

Save each script as a `.sql` file (e.g. `transform.sql`) and run:

```bash
bq query --project_id=dest-project --use_legacy_sql=false < transform.sql
```

### Step 3 — Wrap as a one-click manual pipeline

Create `transfer_and_run.ps1` (Windows) or `.sh` (Linux/Mac):

```powershell
$ErrorActionPreference = "Stop"

Write-Host "[1/3] Copying table..."
bq cp -f source-project:source_dataset.source_table dest-project:dest_dataset.dest_table

Write-Host "[2/3] Running SQL scripts..."
bq query --project_id=dest-project --use_legacy_sql=false < step1.sql
bq query --project_id=dest-project --use_legacy_sql=false < step2.sql

Write-Host "[3/3] Done."
```

Run `.\transfer_and_run.ps1` whenever you want the pipeline to fire.

---

## Approach B — Different regions, or whole-dataset copy

Use **BigQuery Data Transfer Service → Dataset Copy** (handles cross-region; manages parallel parts internally).

### Step 1 — Create an on-demand transfer (one-time)

In the **destination** project's BigQuery console:

1. **Data transfers → Create transfer**
2. **Source type:** `Dataset Copy`
3. **Schedule:** `On-demand` (so it never runs by itself)
4. **Source dataset:** `source-project:source_dataset`
5. **Destination dataset:** `dest_dataset`
6. Save → note the **Transfer Config ID** shown after creation.

### Step 2 — Trigger manually when you want it

CLI:

```bash
bq mk --transfer_run --run_time="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  projects/dest-project/locations/<region>/transferConfigs/<CONFIG_ID>
```

Or console: open the transfer → **More → Schedule backfill → Run now**.

### Step 3 — Run SQL after copy finishes

Same as Approach A Step 2. Wait for the transfer run to show `SUCCEEDED` (visible in the console or via `bq ls --transfer_run`), then run your `bq query` commands.

---

## Recommendation

| Situation | Use |
|---|---|
| Source & destination in the **same region** | **Approach A** — `bq cp` + script. Fastest, free, simplest. |
| **Cross-region**, or you want to copy an entire dataset | **Approach B** — BQ Data Transfer Service set to on-demand. |
| Many tables, same region | Approach A in a loop, or Approach B for one-shot dataset copy. |

## What was rejected and why

- **Export to GCS → load** — extra hop, slower than direct copy for ~1 GB.
- **`CREATE TABLE AS SELECT` across projects** — works, but scans bytes (costs query $); `bq cp` is free in same region.
- **Cloud Workflows / Composer / Dataflow** — overkill for a manual, single-trigger, small-data pipeline.
