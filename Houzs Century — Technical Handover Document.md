  

> **Purpose.** This document hands over the three interconnected systems that make up Houzs Century's technical backbone. It is written for a competent engineer who is *new to these specific systems*. Read the **System Overview** first, then each system section, then the **Operational Runbook** and **Onboarding Checklist**.

>

> **How to read the callouts:**

> - `⚠️ VERIFY` — drafted from prior context; the current owner must confirm before relying on it.

> - `[FILL IN]` — only the current owner knows this; please complete before handing over.

> - `🔑` — a credential or secret. **Never** paste secret *values* into this document; record only *where* they live.

  

**Owner (outgoing):** ALNIJAM BIN MOHD ASARI | (+60)11-17481187

**Master account:** **Hello Houzs** Google account — every system below (Cloudflare, GitHub `hello-houzs`, Resend, Google Workspace / Apps Script, credential sheet) lives under it. Handover = transferring this one account.

**Date of handover:** 12/06/2026

**Document version:** v0.4 — Apps Script section (§4) filled in from the live script (files, functions, CONFIG, triggers, behaviours), with the bound spreadsheet URL and the legacy `NGROK_URL` config key (now holds the Cloudflare tunnel URL, not ngrok) confirmed. Only remaining Apps Script unknown: whether a time-driven pull trigger exists and its cadence.

  

---

  

## 1. System Overview

  

Three codebases work together. Data originates in **AutoCount** (the accounting system), is exposed over the internet by a **C# Web API** through a Cloudflare tunnel, and is then consumed by two downstream clients: a **Google Apps Script** automation layer and the **Houzs ERP** web application.

  

```mermaid

flowchart LR

    subgraph OnPrem["HQ server (on-prem)"]

        AC[(AutoCount DB\nSQL Server)]

        API[AutoCount Web API\nC# .NET]

        CFT[Cloudflare Tunnel\ncloudflared]

        AC --> API

        API --- CFT

    end

  

    CFT -->|HTTPS via tunnel\nit-houzs.dev + X-API-KEY| GAS[Sheet Automation\nGoogle Apps Script]

    CFT -->|HTTPS via tunnel\ncron + push-back| ERP

  

    subgraph CF["Cloudflare"]

        ERP[Houzs ERP\nWorker/Hono + Pages/React]

        D1[(D1\nautocount-sync)]

        R2[(R2\nhouzs-erp)]

        ERP --- D1

        ERP --- R2

    end

  

    GAS --> GS[(Google Sheets\nlegacy operational source)]

    ERP -.->|replaces| GS

```

  

> The ERP and the Sheets automation are **two independent consumers** of the same AutoCount API — the ERP does not read from Google Sheets. The ERP is the in-progress replacement for the Sheets/Apps Script workflow; both run in parallel during the migration.

  

| System | Language / Stack | Hosting | Role |

|---|---|---|---|

| AutoCount Web API Service (`MyAutocount`) | C# / **.NET Framework 4.7.2**, Nancy (self-hosted REST) + Topshelf (Windows service) | On-prem Windows machine, exposed via Cloudflare Tunnel at `https://it-houzs.dev/` | Wraps the AutoCount SDK + raw SQL and exposes CRUD endpoints over HTTP |

| Sheet Automation | Google Apps Script (V8) | Google Cloud (bound to Sheets) | Pulls sales orders from the AutoCount API into regional sheets; creates ASSR case sheets from Google Form submissions; bidirectional ASSR↔Delivery sync |

| Houzs ERP | Hono on **Cloudflare Workers** + React 18/Vite/TS on **Cloudflare Pages**, **D1** (SQLite) + **R2** | Cloudflare | Web app surfacing the data; Sales/Purchase Orders, Service Cases (ASSR), Logistics, Projects, etc. |

  

> **On-prem topology:** the **HQ server** hosts the AutoCount **SQL Server**, runs `MyAutocount.exe` (Windows service **`MyAutocountServer`**), and runs `cloudflared`. Everything AutoCount-side lives on this one box — it must stay powered on and on the network. (It reads `C:\ProgramData\AutoCount\Accounting 2\A2006.dmf` locally and loads the vendored AutoCount SDK.) It's the **single server in the HQ office — in the corner beside the printer**; its `serverName` / SQL connection details are in the [master credential sheet](https://docs.google.com/spreadsheets/d/1oN9N75bRkDsW8jTSftRK-a4hySOUV_iPZuHBhG4yH3E/edit?gid=0#gid=0).

  

---

  

## 2. Access & Credentials Inventory

  

> 🔑 Record **locations only**, never values. Transfer actual secrets through a password manager / secure channel, not this file.

>

> **Everything below is owned by the single Hello Houzs account.** There is no per-service personal ownership to untangle — whoever holds the Hello Houzs Google login (and the linked Cloudflare / GitHub / Resend logins under it) controls all of it. Handing over = handing over that account.

  

| What | Where it lives | Who controls it | Notes |

|---|---|---|---|

| **Master credential sheet** | Google Sheet (Hello Houzs account): [credential sheet](https://docs.google.com/spreadsheets/d/1oN9N75bRkDsW8jTSftRK-a4hySOUV_iPZuHBhG4yH3E/edit?gid=0#gid=0) | Hello Houzs account | Holds `serverName`, `saPassword`, `dbUser`, `apiKey` for the C# API (per its README). **Start here.** |

| Cloudflare account | dash.cloudflare.com (Hello Houzs account) | Hello Houzs account | Owns Pages (`houzs-erp`), Worker (`autocount-sync-api`), D1 (`autocount-sync`, id `d0401549-…`), R2 (`houzs-erp`), DNS, and the Tunnel |

| Domain `it-houzs.dev` (+ `mail.it-houzs.dev`) | Cloudflare DNS | Hello Houzs account | `it-houzs.dev` = the AutoCount API tunnel hostname; `mail.it-houzs.dev` = Resend email-sending domain |

| GitHub org / repos (×2) | github.com/hello-houzs | Hello Houzs account | Source of truth for code. Repos: [AutoCount-Web-API-Service](https://github.com/hello-houzs/AutoCount-Web-API-Service) (`master`=prod, **manual deploy, no CI/CD**), [Houzs-ERP](https://github.com/hello-houzs/Houzs-ERP) (`main`=prod, **GitHub Actions CI/CD**) |

| GitHub Actions secrets/vars (ERP repo) | repo → Settings → Environments → `Production` | Hello Houzs account | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` (secrets) + `VITE_API_URL` (variable). Drive deploy.yml |

| AutoCount login / DB credentials | Master credential sheet (above) | Hello Houzs account | SQL Server `sa` connection used by the C# API. App logs into AutoCount itself with hardcoded `ADMIN`/`admin` (see §3.5) |

| Google Workspace / Apps Script project | [script.google.com project](https://script.google.com/u/0/home/projects/1vmmsM2WYFp7ulbuMUvIG2nTmuI9R5XqhXlHMlo961c2QSiHRR1d8FSWB/edit) | Hello Houzs account | Bound to the [operational workbook](https://docs.google.com/spreadsheets/d/17xW6rIXQTh_KUVmg2uipoaNQG0Ps9x-DeWWB3IcpNq4/edit?gid=0#gid=0). Project ID `1vmmsM2WYFp7ulbuMUvIG2nTmuI9R5XqhXlHMlo961c2QSiHRR1d8FSWB` |

| Resend (email API) | resend.com (Hello Houzs account) | Hello Houzs account | Transactional email from `no-reply@mail.it-houzs.dev`. ERP secret `RESEND_API_KEY` — **generate a fresh key** in the Resend dashboard, don't reuse old ones |

| Google Maps API key | Credential sheet (Hello Houzs); managed in Google Cloud console | Hello Houzs account | ERP secret `GOOGLE_MAPS_API_KEY` — route planner / geocoding |

| Cloudflare Tunnel token/cert | Cloudflare dash → Zero Trust → Networks → Tunnels (Hello Houzs account) + the **HQ server** | Hello Houzs account | Needed to re-establish the `it-houzs.dev` tunnel — find the tunnel name + token here |

| AutoCount C# app config (`settings.json`) | Next to `MyAutocount.exe` on the **HQ server** (gitignored) | Hello Houzs account | Holds DB connection + `apiKey`. Auto-generated on first run; see §3.5 |

  

**Handover action:** transfer the **Hello Houzs account** (and its linked Cloudflare / GitHub / Resend / Google Cloud logins) to the new owner, walk them through logging into each row *live*, then rotate any secrets that were shared informally — in particular the AutoCount `apiKey` and `saPassword` (both ship with defaults in the C# source) and the `X-API-KEY` shared with the ERP + Apps Script.

  

---

  

## 3. System 1 — AutoCount Web API Service (C#)

  

### 3.1 Purpose

A single C# console executable (`MyAutocount.exe`) that **self-hosts a REST API** over the **AutoCount Accounting** company database (SQL Server) and exposes CRUD endpoints for sales/purchase documents, stock, debtors/creditors, etc. so downstream systems (Google Sheets, the ERP) never touch AutoCount directly. It runs as a Windows service and is published to the internet through a **Cloudflare Tunnel** at `https://it-houzs.dev/` rather than an open port. **Windows-only** — needs AutoCount installed locally plus a SQL Server instance with an AutoCount company DB.

  

### 3.2 Tech stack

- Language: **C# / .NET Framework 4.7.2** (classic, non-SDK `.csproj`)

- HTTP: **Nancy 2.0** self-hosted (`Nancy.Hosting.Self`) — modules auto-discovered, no central route table

- Service host: **Topshelf 4.3** — installs/runs as a Windows service

- Logging: **log4net** + a custom `Utils.LogToFile` (daily files under `Logs/` next to the exe)

- AutoCount integration: **both patterns** — reads go through raw SQL against AutoCount *views*; writes go through the **AutoCount SDK** command objects (validation/recalc). See §3.8.

- Vendored DLLs (in `MyAutocount/_dll/`, committed to git, **not** NuGet-restored): the full **AutoCount SDK** (`AutoCount.*.dll`), **DevExpress v19.2**, `Newtonsoft.Json`

- Exposure: `cloudflared` (Cloudflare Tunnel)

  

> ⚠️ **Critical coupling.** The vendored AutoCount SDK + DevExpress v19.2 DLLs are tied to the *installed AutoCount version*. Upgrading AutoCount may require swapping these DLLs and rebuilding. This is the single most important fact for a successor.

  

### 3.3 Repository

- Repo URL: [github.com/hello-houzs/AutoCount-Web-API-Service](https://github.com/hello-houzs/AutoCount-Web-API-Service)

- Solution: `MyAutocount.sln` → single project `MyAutocount\MyAutocount.csproj`

- Layout: `Program.cs` (Topshelf entry), `MyService.cs` (boots `NancyHost`), `Auth.cs` (AutoCount DB session + API key), `Sql.cs` (parameterized read helpers → JSON), `MySettings.cs` / `DatabaseInfo.cs` (config), `Utils.cs` (logging), and `MyAutocount/Doctypes/` — **one `NancyModule` per business document** (`Sales/`, `Purchase/`, and stock at root). To add an endpoint group, just create a new `public class Foo : NancyModule` — Nancy auto-discovers it.

- **No test suite, no linter.** Modules expose a static `Test()` for ad-hoc manual runs only (not wired to any runner).

- Branch strategy: **`master` = production.**

- **No CI/CD** — builds and deploys are manual (build → copy → restart the Windows service, see §3.6). A GitHub Actions pipeline may be added later; until then there is no automated build/test gate, so test locally before promoting.

  

### 3.4 Local development setup

```cmd

:: Requires: Windows, .NET Framework 4.7.2, AutoCount installed, SQL Server with an AutoCount DB

dotnet clean

dotnet build                         :: -> MyAutocount\bin\Debug\MyAutocount.exe  (add -c Release for bin\Release\)

:: NuGet (Nancy, Topshelf, log4net) restores automatically; the AutoCount/DevExpress DLLs are vendored.

  

:: Run in foreground (Topshelf console mode — best for dev/debug):

MyAutocount\bin\Debug\MyAutocount.exe

  

:: First run auto-generates settings.json next to the exe (reads server/db name from A2006.dmf). Edit it, then:

:: Test (note the required header):  curl -H "X-API-KEY: <apiKey>" http://localhost:8888/SalesOrder/...

```

  

### 3.5 Configuration / secrets 🔑

Runtime config lives in **`settings.json`** in the exe's working directory (**gitignored**, not committed). On first run, if missing, `MySettings.WriteMySettings()` auto-generates it by parsing AutoCount's database-list file `C:\ProgramData\AutoCount\Accounting 2\A2006.dmf` (XML, in `DatabaseInfo.cs`) to discover the server/database name.

  

| Setting | Default in source | Notes |

|---|---|---|

| `ipAddress` | `localhost` | Bind address |

| `port` | `8888` | Local port the Cloudflare Tunnel maps to |

| `serverName` / `databaseName` | (auto-read from `A2006.dmf`) | SQL Server instance + AutoCount company DB |

| `dbUser` | `sa` | SQL Server login |

| `saPassword` | ships AutoCount's well-known default 🔑 | **Override per deployment** — value is in the master credential sheet |

| `apiKey` | ships a default 🔑 | Expected `X-API-KEY` header value for callers (ERP + Sheets). **Override + rotate** |

  

> 🔑 **Two layers of auth here:** (1) callers must send `X-API-KEY: <apiKey>`; (2) the app itself logs into AutoCount with **hardcoded `ADMIN`/`admin`** credentials (`Auth.Login`). The `serverName`, `saPassword`, `dbUser`, and `apiKey` live in the [master credential sheet](https://docs.google.com/spreadsheets/d/1oN9N75bRkDsW8jTSftRK-a4hySOUV_iPZuHBhG4yH3E/edit?gid=0#gid=0).

  

### 3.6 Deployment & hosting

- Runs on: the **HQ server** — the single server in the HQ office, **in the corner beside the printer**. The same machine hosts the AutoCount **SQL Server** and `MyAutocount.exe` (so the service talks to AutoCount locally), and `cloudflared` runs here too. The `serverName` / SQL connection details are in the master credential sheet (§2).

- Run mode: **Windows service via Topshelf** — service name `MyAutocountServer`, display name "MyAutocount API Server", runs as `LocalSystem`, startup **Automatic (Delayed)**. Install from the build-output folder in an **Administrator** cmd:

  ```cmd

  cd MyAutocount\bin\Debug

  MyAutocount.exe install --delayed start     :: then: start | stop | uninstall

  ```

  Verify in `services.msc` → "MyAutocount API Server" is *Running*. Auto-starts on reboot.

- Cloudflare Tunnel: `cloudflared` exposes `localhost:8888` as `https://it-houzs.dev/`. The tunnel (name, token, public-hostname → service mapping) is managed in the **Cloudflare dashboard under the Hello Houzs account** → Zero Trust → Networks → Tunnels. If it's a remotely-managed tunnel there's no local config file — the config lives in the dashboard; the on-prem box just runs `cloudflared` with the tunnel token.

- **Update process** (no CI/CD — manual): develop + build **locally**, then promote the build to the HQ server.

  1. Local: make changes and `dotnet build` (the `bin\Debug` output is what gets shipped).

  2. On the HQ server, **uninstall the running service first** (stop, then uninstall) — Administrator cmd, from the existing install folder:

     ```cmd

     MyAutocount.exe stop

     MyAutocount.exe uninstall

     ```

  3. **Copy the new `MyAutocount\bin\Debug` files** over to the server's install folder (overwrite the old ones). `settings.json` lives next to the exe and is **not** in the build output — don't overwrite/delete it.

  4. **Install + start the updated service** (Administrator cmd, from the install folder):

     ```cmd

     MyAutocount.exe install --delayed start

     ```

  5. Verify in `services.msc` ("MyAutocount API Server" *Running*) and hit a test endpoint (§7.1). During the stop→reinstall window the API is briefly down, so the ERP `*/5` sync and any Sheets pull will fail until it's back — do it outside peak hours.

  

> ⚠️ **Single point of failure.** The **HQ server** runs AutoCount's SQL Server, the C# API, and the tunnel. If it's off (or the tunnel is down), *both* the Sheet Automation and the ERP lose their AutoCount data feed (ERP cron syncs start writing `FAILED` rows to `execution_logs`). Keep it powered on and on the network; recovery steps are in the runbook (§7).

  

### 3.7 Key endpoints

Routes are `/{Doctype}/...` (e.g. `/SalesOrder/getSince`, `/PurchaseOrder/getAll`, `/StockItem/getSingle`). One `NancyModule` per doctype under `MyAutocount/Doctypes/`:

  

| Group | Modules (doctypes) | Consumed by |

|---|---|---|

| **Sales** | `SalesOrder`, `SalesInvoice`, `CashSale`, `Quotation`, `DeliveryOrder`, `DeliveryReturn`, `CreditNote`, `DebitNote`, `CancelSO`, `Debtor` | ERP (Orders, Delivery), Sheets |

| **Purchase** | `PurchaseOrder`, `Creditor` | ERP (PO, Creditors) |

| **Stock** | `StockItem`, `StockGroup`, `StockAdjustment`, `StockIssue`, `StockReceive`, `StockTake`, `StockUpdateCost`, `StockWriteOff` | ERP (stock items resolver), Sheets |

  

The ERP specifically calls: `SalesOrder/getSince`, `SalesOrder/getAll`, `SalesOrder/update`, `PurchaseOrder/getAll`, `PurchaseOrder/getOutstanding`, `PurchaseOrder/getDetail`, `Creditor/getAll`, `Creditor/getSingle`, `StockItem/getSingle` (see §5 / README). The Sheets pull primarily calls `SalesOrder/getSince` (see §4). A full per-endpoint reference isn't maintained here — read the `Run()` method of each module in `MyAutocount/Doctypes/` for its exact routes/verbs (each declares its `Get/Post/Put/Delete($"/{DoctypeName}/...")` routes there).

  

### 3.8 Known issues / gotchas

- **Reads vs writes use different mechanisms.** Reads = raw parameterized SQL against AutoCount *views* (fast, bypasses business logic). Writes = AutoCount SDK command objects (`SalesOrderCommand.Create(...).AddNew()/Edit()/Delete()`, `ItemDataAccess`) — **never** raw `INSERT`/`UPDATE` against base tables. (Exception: `Sql.UpdateSOFromSheet` deliberately writes UDF columns via SQL.)

- **Inconsistent auth.** Only the newer modules (`SalesOrder`, `PurchaseOrder`) install the `Before` hook enforcing `X-API-KEY`. Older modules (`StockItem`, `Database`, most stock doctypes) have **no auth check** — copy the `Before` block from `SalesOrder.cs` when securing them.

- **SDK calls can be slow** (e.g. `ItemDataAccess.NewItem()` is flagged "very slow" in code) and require a successful `Auth.Login` first — preserve the login guards.

- Much business logic lives in big SQL `WHERE` clauses in `Sql.cs` (status/`Remark` filtering, overdue/balance rules) — read those before changing query behaviour.

- AutoCount SDK / DevExpress version coupling (see §3.2) — the chief upgrade risk.

  

---

  

## 4. System 2 — Sheet Automation (Google Apps Script)

  

> 📌 Reconstructed from the project's development history. Function names, files, CONFIG keys and behaviours below are accurate to the code as last worked on. The bound spreadsheet and the `NGROK_URL` key value are now confirmed; the one remaining unknown — whether a time-driven pull trigger exists and at what cadence — is marked ⚠️ VERIFY and should be confirmed in the live editor.

  

### 4.1 Purpose

A V8 Google Apps Script bound to the operational Google Sheets workbook. It does **three jobs**:

  

1. **Sales-order pull** — incrementally fetches sales orders from the AutoCount API (`getSince` + checkpoint) and writes them into three **regional sheets** (West / East / SG), routed by address/location.

2. **ASSR case creation** — on Google Form submission, creates an individual **ASSR (After-Sales Service Report)** sheet from a template, looks up supplementary data from the AutoCount API, generates a sequential ASSR number, embeds the submitted photos print-safe, and appends a summary row to the master ASSR tracking sheet.

3. **ASSR ↔ Delivery sync** — bidirectional sync between the ASSR Case sheet and the regional Delivery sheets.

  

Google Sheets is still an operational source of truth, so this layer is business-critical. The Houzs ERP is the successor that is migrating these workflows into one web app, but the Sheets automation is still live and running in parallel.

  

### 4.2 Tech stack

- Google Apps Script (V8 runtime), bound to the operational spreadsheet

- Calls the AutoCount API via `UrlFetchApp` with an `X-API-KEY` header

- Triggers: installable **onFormSubmit** (ASSR creation), installable **onEdit** (ASSR↔Delivery sync), a custom **`onOpen`** menu ("Sync Data → Fetch from API") for the manual pull, and `[⚠️ VERIFY: a time-driven trigger for the pull, if one exists]`

- Checkpoint state persisted in **Script Properties** (`PropertiesService`)

  

### 4.3 Where the code lives

- The script is **bound to** the operational spreadsheet — open it from the sheet's **Extensions → Apps Script**, or directly: [script.google.com project](https://script.google.com/u/0/home/projects/1vmmsM2WYFp7ulbuMUvIG2nTmuI9R5XqhXlHMlo961c2QSiHRR1d8FSWB/edit) (project ID `1vmmsM2WYFp7ulbuMUvIG2nTmuI9R5XqhXlHMlo961c2QSiHRR1d8FSWB`).

- Bound spreadsheet: [operational workbook](https://docs.google.com/spreadsheets/d/17xW6rIXQTh_KUVmg2uipoaNQG0Ps9x-DeWWB3IcpNq4/edit?gid=0#gid=0) (id `17xW6rIXQTh_KUVmg2uipoaNQG0Ps9x-DeWWB3IcpNq4`).

- Version control: ⚠️ VERIFY — to date the code has been edited directly in the cloud Apps Script editor (no `clasp`/Git mirror confirmed). **If none exists, set up `clasp` + push to a `hello-houzs` repo as part of handover** — otherwise there is no real source control or backup for this business-critical layer.

  

### 4.4 Files & key functions

The project is split across these `.gs` files (function names are accurate to the last revision):

  

| File | Responsibility | Key functions |

|---|---|---|

| Sales-order pull `[⚠️ VERIFY filename — e.g. Pull.gs / Sync.gs / Code.gs]` | Incremental AutoCount → regional sheets | `runPullProcess` (getSince + checkpoint), `onOpen` (custom "Sync Data → Fetch from API" menu) |

| `ASSRCase.gs` | Form-driven ASSR sheet creation + photo embedding | `setupFormTrigger` (run once to register the trigger), `formSubmission` (onFormSubmit handler), `getNextAssrNumber`, `createIndividualASSRSheet` (clones template, populates header, embeds photos), `appendNewRowToASSR`, `atEditAlternativeSheet`, `extractFileId`, `fetchDriveImageBlob`, `embedPrintSafePhoto`, `clearPhotoCells` |

| `BackfillPhotos.gs` | Repair/backfill photos on existing ASSR sheets | full backfill, dry-run, and single-sheet repair (`backfillSingle`) |

| `ASSRDeliverySync.gs` | Bidirectional ASSR ↔ Delivery sync | `syncASSRToDelivery` (ASSR→Delivery, on status change in Col A), the Delivery→ASSR direction (on delivery date entry in Col Q), `isASSRLinkedRow` |

| `Helper.gs` | Shared utilities | `getTargetSs`, `getSheetConfig`, `getRealLastRow`, `Log` (`.info/.warn/.error/.api`), `recordExecutionLog` |

  

**Behaviour notes worth carrying over:**

- **Pull (`runPullProcess`)** uses a `getSince` checkpoint stored in Script Properties (`CONFIG.CHECKPOINT_PROP`, default first run `2026-01-01 00:00:00`). The checkpoint is deliberately **reset to `00:00:00` of the last-modified record's date** so a partial day never causes missed orders — do **not** "optimise" this to the exact max timestamp or you'll reintroduce dropped records. Each run **clears the target regional sheet entirely**, then rewrites headers + rows (see gotcha in §4.7).

- **Regional routing:** rows are sorted into the West / East / SG sheets by address/location fields in the API response.

- **Photo embedding** evolved `=IMAGE()` → `CellImage` → **`insertImage()` with a downscaled Drive blob** for reliable PDF export. `fetchDriveImageBlob` pulls a resized JPEG from Drive's thumbnail endpoint (`sz=s900`, `PHOTO_THUMB_MAX_DIM = 900`) to stay under `insertImage`'s 2 MB / 1 M-pixel limit. Display size resolves: explicit override → merged-range dimensions → defaults (`PHOTO_DEFAULT_WIDTH = 260`, `PHOTO_DEFAULT_HEIGHT = 230`). Embedding is idempotent (removes any prior over-grid image at the anchor first).

- **ASSR↔Delivery:** appends the order-type suffix (`PICKUP` / `SERVICE` / `INSPECTION`) to both the Doc. No. (Col B) and Ref No. (Col E) in the delivery sheet via a `refTag` (`refNo ? \`${refNo}-${orderType}\` : ""`).

- **Row targeting:** always use `getRealLastRow()` (Helper.gs), never `getLastRow()` — trailing validation dropdowns / blank-string artifacts inflate `getLastRow()` and caused rows to land on row 999 in the past.

  

### 4.5 Triggers

The script is bound to the spreadsheet under the Hello Houzs account, so there's no per-user trigger ownership to migrate. Confirm the live list in Apps Script editor → Triggers:

  

| Function | Type | Fires on |

|---|---|---|

| `formSubmission` | Installable `onFormSubmit` (registered via `setupFormTrigger`) | New Google Form submission → creates the ASSR sheet |

| `syncASSRToDelivery` (+ Delivery→ASSR handler) | Installable `onEdit` | Edit to ASSR Col A (status) or Delivery Col Q (delivery date) |

| `runPullProcess` | Manual via "Sync Data → Fetch from API" menu | On-demand sales-order pull |

| `runPullProcess` (time-driven) | Check the **Triggers** section in the Apps Script editor (clock icon → Triggers) to see if a time-driven trigger also runs the pull, and at what cadence | per the editor |

  

> If `setupFormTrigger` was ever re-run or the spreadsheet re-bound, confirm there's exactly **one** `formSubmission` trigger (the function deletes duplicates of its own handler before creating a new one, but double-check).

  

### 4.6 Configuration / secrets 🔑

Config lives in a **`CONFIG` object** in the script (plus photo constants and Script Properties for state):

  

| Key | Holds | Notes |

|---|---|---|

| `CONFIG.NGROK_URL` | AutoCount API base URL = `https://it-houzs.dev/` | **Legacy key name.** ngrok is no longer used — tunnelling moved to Cloudflare (`cloudflared`) — but the key was **deliberately left named `NGROK_URL`** to avoid touching the codebase. The value is the Cloudflare tunnel URL. May be renamed in future; if you do, update every reference in the script. |

| `CONFIG.API_KEY` 🔑 | `X-API-KEY` header value | Same shared `apiKey` as the C# API's `settings.json` (§3.5) and the master credential sheet. **Rotate all three together.** If hardcoded in the CONFIG literal, move to Script Properties during handover. |

| `CONFIG.CHECKPOINT_PROP` | Script Property key for the pull checkpoint timestamp | Default first run `2026-01-01 00:00:00` |

| `CONFIG.TEMPLATE_SS_ID` / `CONFIG.TEMPLATE_SHEET_NAME` | ASSR template spreadsheet + sheet to clone | |

| `CONFIG.ASSR_SHEET` | Master ASSR tracking sheet name | |

| `CONFIG.WEST_SHEET` / `CONFIG.EAST_SHEET` / `CONFIG.SG_SHEET` | Regional sales-order/delivery sheet names | |

| `PHOTO_THUMB_MAX_DIM` (900), `PHOTO_DEFAULT_WIDTH` (260), `PHOTO_DEFAULT_HEIGHT` (230) | Photo embedding constants | |

| `ASSR_DELIVERY_TRIGGERS`, `ASSR_LINK_PATTERN` | Sync column map + ASSR-linked-row pattern | In `ASSRDeliverySync.gs` |

  

Also: IMPORTRANGE authorizations between source/target sheets must stay granted (see §4.7).

  

### 4.7 Known issues / gotchas

- **Each pull wipes the regional sheets.** `runPullProcess` clears the entire West/East/SG sheet before rewriting — so those sheets are **read-only mirrors**; any manual annotation in them is lost on the next sync. Don't hand-edit them.

- **Checkpoint reset is intentional** (see §4.4) — leave the `00:00:00`-of-last-date logic alone.

- **`getRealLastRow()` vs `getLastRow()`** — always the former (see §4.4); reverting reintroduces the row-999 bug.

- **Photo limits** — keep the downscaled-thumbnail path; switching back to `DriveApp.getFileById(id).getBlob()` on the original file hits the 2 MB / 1 M-pixel `insertImage` limit on modern phone photos.

- **`NGROK_URL` is a misnomer, not a bug** — the key holds the Cloudflare tunnel URL (`https://it-houzs.dev/`), not an ngrok URL; ngrok is no longer used. Left named this way on purpose to avoid a code change (§4.6). Don't "fix" it without updating every reference.

- Apps Script execution quotas / `UrlFetchApp` daily limits.

- `IMPORTRANGE` breaks if a source sheet is renamed/moved or its permission is revoked.

- 6-minute per-execution runtime limit on large backfills (`BackfillPhotos.gs` is idempotent — just re-run if it times out).

  

---

  

## 5. System 3 — Houzs ERP (Cloudflare)

  

### 5.1 Purpose

The internal operations platform for Houzs Century — AutoCount sync, procurement tracking, delivery planning, fleet + driver dispatch, service cases (**ASSR**), projects, and cross-module P&L. It is the **replacement** for the legacy Google Sheets + Apps Script workflow, surfaced as a single web app. Single Worker (backend) + single SPA (frontend).

  

### 5.2 Tech stack

- **Backend:** Hono on a **Cloudflare Worker** (`backend/src/index.ts`) — Node compat enabled

- **Frontend:** React 18 + Vite + TypeScript + Tailwind SPA on **Cloudflare Pages** (`frontend/`)

- **Database:** Cloudflare **D1** (SQLite) — binding `DB`, db name `autocount-sync` ✅ (the Supabase/Postgres + Prisma era is **fully gone** — no Supabase/Prisma references remain in the code)

- **ORM:** **Drizzle** for new code (schema `backend/src/db/schema.ts`, client `getDb(env)`); raw `c.env.DB.prepare(...)` SQL still allowed in legacy paths, converted route-by-route. **Migrations are hand-written numbered `.sql` files** (`backend/src/db/migrations/`, 88 applied as of this writing, latest `088_project_status.sql`) — Drizzle-kit is for type-gen/diffing only, never the migration runner

- **Object storage:** Cloudflare **R2** — binding `POD_BUCKET`, bucket `houzs-erp` (proof-of-delivery photos, signatures, payment proofs)

- **Auth:** session-based Bearer token, server-issued, role/permission gated (`backend/src/middleware/auth.ts`)

- **Email:** **Resend** from `no-reply@mail.it-houzs.dev` (`backend/src/services/email.ts`) — silently no-ops if `RESEND_API_KEY` unset

- **Maps:** Google Maps JS API + Geocoding (`backend/src/services/maps.ts`)

- **Upstream:** the AutoCount middleware (§3) over HTTPS, called **only** from the Worker (`backend/src/services/autocount.ts`) so credentials never reach the browser

- **E2E tests:** Playwright (`e2e/`). No backend/frontend unit tests yet (Vitest is the planned pick)

  

### 5.3 Repository & structure

- Repo URL: [github.com/hello-houzs/Houzs-ERP](https://github.com/hello-houzs/Houzs-ERP)

- **Monorepo, split into `backend/` and `frontend/`**, each owning its own `package.json` / `tsconfig.json` / `wrangler.toml`. Root `package.json` is a thin forwarder (`npm --prefix`).

  - `backend/src/index.ts` — route mounts + `scheduled(cron)` handler

  - `backend/src/routes/*.ts` — one file per HTTP surface (orders, po, assr, …)

  - `backend/src/services/*.ts` — business logic + AutoCount client (`autocount.ts`, `sync.ts`, `po.ts`, `creditors.ts`, `stockItems.ts`, `email.ts`, `permissions.ts`, `logger.ts`, …)

  - `backend/src/db/` — `schema.ts` (Drizzle), `schema.sql` (baseline for `db:reset`), `migrations/0NN_*.sql`

  - `frontend/src/` — `pages/`, `components/`, `hooks/`, `auth/AuthContext.tsx` (`can("…")`), `api/client.ts`, `pwa.ts`

  - `e2e/` — Playwright specs; `docs/` — architecture PDFs + module guides; `reference/` — legacy Apps Script + brand assets

- `backend/wrangler.toml`: a **single environment** (not split prod/preview). Bindings below. There is also a companion **Obsidian wiki** under `Houzs ERP/` in the owner's vault (architecture, decisions, module guides) — the human-readable counterpart, kept current via the `/sync-wiki` command.

  

### 5.4 Local development setup

```bash

npm run install:all                  # npm install in backend/ + frontend/

  

# Backend secrets (one-time per env). Values: see "where to get it" in §5.5.

cd backend

wrangler secret put AUTOCOUNT_API_KEY     # required        — from the credential sheet

wrangler secret put DASHBOARD_API_KEY     # required        — from the credential sheet

wrangler secret put GOOGLE_MAPS_API_KEY   # route planner   — from the credential sheet

wrangler secret put RESEND_API_KEY        # optional        — generate fresh in the Resend dashboard

cd ..

  

npm run db:migrate                   # apply schema + migrations to remote D1 (idempotent)

npm run dev:backend                  # wrangler dev on :8787

npm run dev:frontend                 # vite on :5173

```

First owner account: bootstrap route or `wrangler d1 execute …` (see `backend/src/routes/auth.ts`); subsequent users are invited from `/team`.

  

### 5.5 Configuration / secrets 🔑

Non-secret vars live in `backend/wrangler.toml [vars]`; secrets are set with `wrangler secret put <NAME>` (never committed). Local secrets go in `backend/.dev.vars`.

  

| Setting | Type | Where to get the value | Notes |

|---|---|---|---|

| `AUTOCOUNT_API_URL` | var (`wrangler.toml`) | already set: `https://it-houzs.dev/` | The Cloudflare Tunnel to the C# API (§3) |

| `PUBLIC_APP_URL` | var | already set: `https://houzs-erp.pages.dev` | Builds email links — must match the Pages deployment |

| `EMAIL_FROM` | var | already set: `Houzs ERP <no-reply@mail.it-houzs.dev>` | Outbound from-address (align with Resend domain) |

| `AUTOCOUNT_API_KEY` | secret | **Credential sheet** (Hello Houzs) — same `apiKey` as the C# API's `settings.json` | Every AutoCount call; unset → syncs `FAILED` |

| `DASHBOARD_API_KEY` | secret | **Credential sheet** (Hello Houzs) | Internal-ops route gate; unset → 401 |

| `GOOGLE_MAPS_API_KEY` | secret | **Credential sheet** (Hello Houzs) | Planner geocoder; unset → no map render |

| `RESEND_API_KEY` | secret | **Generate a new key** in the [Resend dashboard](https://resend.com) (Hello Houzs account) → API Keys, then `wrangler secret put` | Email; unset → email silently no-ops (intentional) |

| D1 binding `DB` | `wrangler.toml` | already set: db `autocount-sync`, id `d0401549-c099-407b-ae95-57a5f85e5ad5` | |

| R2 binding `POD_BUCKET` | `wrangler.toml` | already set: bucket `houzs-erp` | POD photos / signatures / payment proofs |

| `VITE_API_URL` | frontend build var | `frontend/.env.production` (prod) / GitHub repo **variable** (CI) / `http://localhost:8787` (dev fallback) | Inlined into the client JS bundle at build time |

  

> 🔑 **Getting the secret values:** `AUTOCOUNT_API_KEY`, `DASHBOARD_API_KEY`, and `GOOGLE_MAPS_API_KEY` are recorded in the [master credential sheet](https://docs.google.com/spreadsheets/d/1oN9N75bRkDsW8jTSftRK-a4hySOUV_iPZuHBhG4yH3E/edit?gid=0#gid=0). For `RESEND_API_KEY`, don't reuse an old one — log into the Resend dashboard on the Hello Houzs account and **generate a fresh key**, then set it with `wrangler secret put RESEND_API_KEY`.

  

### 5.6 Deployment & CI/CD

- **CI** — `.github/workflows/ci.yml`, on PR + push to `main`: two jobs (`backend`, `frontend`), Node 22, `npm ci` → `npm run typecheck` → backend `npm test`, frontend `npm run build`.

- **Deploy** — `.github/workflows/deploy.yml`, on **push to `main`** (env `Production`): `backend` job redeploys the Worker via `cloudflare/wrangler-action@v3` (`command: deploy`); `frontend` job builds with `VITE_API_URL` then `pages deploy ./dist --project-name=houzs-erp`. Auth via repo secrets `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`.

- **Manual deploy:** `npm run deploy:all` (frontend build+deploy, then worker) / `deploy:backend` / `deploy:frontend`.

- **Migrations are NOT auto-applied by CI.** Run `npm run db:migrate` (against remote D1) **before** merging a migration's PR / deploying code that depends on it. Canonical order: `db:migrate` → `deploy:all`.

- **Rollback (bad deploy):** Cloudflare keeps every deployment.

  - **Worker:** Cloudflare dash → Workers & Pages → `autocount-sync-api` → **Deployments** → pick the last-good one → **Rollback** (or `wrangler rollback` / re-run deploy from the previous git commit).

  - **Frontend (Pages):** dash → Workers & Pages → `houzs-erp` → **Deployments** → previous build → **Rollback** (instant; no rebuild needed).

  - ⚠️ **Code rollback ≠ data rollback.** D1 schema changes are **forward-only** — rolling the Worker back does **not** undo a migration. If a migration broke data, write a *new* migration to fix it, or use D1 **Time Travel** (§7.4) to restore the database to a point before it ran. Never edit/re-run an applied migration.

  

### 5.7 Core features / modules

Each module is a route + permission + a top-level SPA page (tabs within). Full surface in the ERP README; highlights:

  

| Module | Route / perm | What it does |

|---|---|---|

| Overview | `/` | Daily briefing — inbox, KPI ribbon, cross-module P&L calendar, pipeline snapshot |

| Sales Orders | `/orders` · `sales_orders.read` | AutoCount sync target; editable delivery fields push back to AutoCount. Tabs: Orders, Balance, Overdue, Sales P&L |

| Delivery Orders | `/delivery-orders` · `delivery_orders.read` | Flat delivery-ready view with logistics fields; auto-hidden for dispatchers with the richer Trips Queue |

| Purchase Orders | `/po` · `purchase_orders.read` | Procurement surface. Tabs: PO Documents, Creditors (AutoCount mirror), PO Cost P&L. Amounts read-only (upstream authority) |

| Service Cases (**ASSR**) | `/assr` · `service_cases.read` | After-sales workflow — stage pipeline, SLA tracking, satisfaction survey. Creditor auto-resolves `item_code` → `stock_items.main_supplier` → `creditors`. **Shares the ASSR concept with the Sheets automation — keep in sync** |

| Projects | `/projects` · `projects.read` | Event-scoped (exhibitions), brand-scoped lifecycle. Tabs: List, Calendar, Analytics, Profitability, Finance ledger, Checklist, Trips. Payment proof in R2 |

| Logistics | `/logistics` · `trips.read.all`/`fleet.read` | Trips (Queue, Drafts, Live, Tracking, Events, History) + Fleet (Drivers, Helpers, Lorries, Compliance). Legacy `/trips`, `/fleet` redirect here. |

| Team / Settings / Profile | `/team`, `/settings`, `/profile` | Users + roles; Connection/Sync/Email/Activity-Log; password/session |

| Driver sub-app | `/driver` | Mobile shell for driver-only users (today's trip, stop-by-stop POD capture, clock-in/earnings) |

| Public surfaces | `/track`, `/portal/case/:token`, `/survey/:token` | Token-gated, no login — case status + post-close survey |

  

### 5.8 Known issues / gotchas / tech debt

- **Dual source of truth** during the migration: Google Sheets (legacy) vs ERP D1 — document which is authoritative per data type (see §6). AutoCount is system-of-record for finance/procurement; the ERP tables `sales_orders`, `purchase_orders`, `creditors`, `stock_items`, … are **mirrors** refreshed on cron.

- **Migrations are forward-only & hand-written.** SQLite can't `DROP COLUMN` referenced by an index/FK — `DROP INDEX` first or rebuild the table (see `036_drop_legacy_suppliers.sql`). Use `IF [NOT] EXISTS` for idempotency. Don't edit a migration after it's applied to prod.

- **Demo/seed data must NOT go in numbered migrations** (they run in prod) — use a one-shot `backend/scripts/seed-*.mjs`. Past mistake: migs 067/069 seeded fake `sales_reps`, mig 079 had to delete them.

- **No WebSockets** — polling is the realtime mechanism (see the wiki's *Polling Strategy*).

- **Row-level scope is 2-D** (PIC one-hop + brand allow-list, mig 049) via `getProjectScope(user)`; the SQL fragment is hand-copied across 3 callsites — centralising is on the roadmap.

- **Permissions are flat strings** (`projects.read`), catalogued in `backend/src/services/permissions.ts`; Owner role holds `*`.

- Standard D1 / Worker limits (request CPU time, D1 query size). All P&L rollups run live against SQLite views — no pre-computed aggregates.

- **Repo convention: no emoji anywhere** (commits, UI copy, comments).

  

---

  

## 6. End-to-End Data Flow

  

Describe the real lifecycle of the key entities so the new owner understands cause and effect.

  

1. **Origin:** Accounting/procurement data is created/edited in **AutoCount**. Operational fields (delivery logistics, ASSR cases, projects, trips) originate in the **ERP** (and historically in **Sheets**).

2. **AutoCount → API:** The C# service reads from AutoCount **on demand per request** (no caching layer of its own; reads hit AutoCount views directly).

3. **API → ERP:** the ERP Worker pulls on cron — Sales Orders every **5 min** (`/SalesOrder/getSince` + checkpoint), Purchase Orders every **30 min** (`/PurchaseOrder/getAll` + `/getOutstanding`), and a **daily 02:00** batch (creditors resync, stock-items refresh, overdue auto-extend, ASSR SLA, project reminders). The ERP can also push edits back: `SalesOrder/update` on delivery-field save.

4. **API → Sheets:** Apps Script `runPullProcess` pulls sales orders via `/SalesOrder/getSince` (checkpoint in Script Properties) and writes them into the **West / East / SG** regional sheets, routed by location. Run **manually** from the "Sync Data → Fetch from API" menu (⚠️ VERIFY whether a time-driven trigger also runs it). Separately, **ASSR case sheets** are created on **Google Form submit** (`formSubmission`), and **ASSR↔Delivery** rows sync **on edit** (`syncASSRToDelivery` + the reverse handler).

5. **Source of truth:**

  

| Data type | Authoritative source | Synced to |

|---|---|---|

| Accounting / procurement (sales orders, PO, invoices, stock, creditors, debtors) | **AutoCount** | API → ERP D1 mirrors (`sales_orders`, `purchase_orders`, `creditors`, `stock_items`, …); API → Sheets (West/East/SG) |

| Sales-order **delivery fields** (lorry, driver, dates) | ERP (edited there, pushed back via `SalesOrder/update`) | AutoCount |

| ASSR / Service Cases | **Not yet decided.** In practice the team **still runs on the Sheets ASSR workflow** (form-created sheets + master tracker) while the ERP also holds `assr_cases` → **two live sources of truth at once**. This is known bad practice (the boss is aware); pick one authoritative source and retire the other later | each other, ad-hoc, during migration |

| Deliveries / Trips / Fleet | ERP (`trips`, `trip_stops`, …); legacy regional Delivery sheets in Sheets | — |

| Projects | ERP (`projects`, brand/event-scoped) | — |

  

> ⚠️ This table is the heart of the handover. Mismatched assumptions about "which system is right" cause the worst production bugs.

  

---

  

## 7. Operational Runbook

  

### 7.1 Health checks (do these first when something's wrong)

1. Is the **HQ server** on, and is the **C# API** service running? `services.msc` → "MyAutocount API Server" should be *Running* (or `sc query MyAutocountServer`). Check the daily log under `Logs/` next to `MyAutocount.exe`.

2. Is the **Cloudflare Tunnel** up? (Cloudflare dash → Zero Trust → Tunnels, or `cloudflared` logs on the box.)

3. Can you hit the API directly? `curl -H "X-API-KEY: <apiKey>" https://it-houzs.dev/SalesOrder/getSince?...` (and locally `http://localhost:8888/...`).

4. Apps Script: any failed executions? (Apps Script editor → Executions log.) Check the `recordExecutionLog` output / the script's `Log` entries for the failing `rid`.

5. ERP: `npm --prefix backend exec wrangler tail` (Worker `autocount-sync-api`) and Cloudflare dash → Workers → Logs. Cron/sync history is in the `execution_logs` table → **Settings → Activity Log** in the app (failed syncs write a `FAILED` row).

  

### 7.2 Common incidents

| Symptom | Likely cause | Fix |

|---|---|---|

| ERP & Sheets both show stale/empty data | On-prem machine off / tunnel down | Power on machine, restart C# service, restart tunnel |

| Sheets not updating | `runPullProcess` not run / trigger failing / quota / IMPORTRANGE broken | Run "Sync Data → Fetch from API"; check Executions log; re-auth IMPORTRANGE |

| ASSR sheet not created after a form submit | `formSubmission` trigger missing / form field key changed / Drive sharing lag | Re-run `setupFormTrigger`; check the form's "Photo / Video" field key; check Executions log |

| ASSR photos missing in PDF | Original blob > 2 MB (thumbnail path bypassed) / Drive permission | Confirm `fetchDriveImageBlob` thumbnail path is intact; re-run `BackfillPhotos` repair |

| New Sheet rows land on row 999 | `getLastRow()` used instead of `getRealLastRow()` | Restore `getRealLastRow()` (Helper.gs) |

| ERP 500s | Worker error / D1 issue / expired secret | `wrangler tail`; check secrets; check D1 |

| Emails not sending | Resend key / DNS on `mail.it-houzs.dev` | Verify Resend + DNS records |

  

### 7.3 Scheduled jobs inventory

| Job | System | Schedule | What breaks if it stops |

|---|---|---|---|

| Sales-order incremental sync (`/SalesOrder/getSince`) | ERP Worker cron | `*/5 * * * *` | New/changed orders don't appear in the ERP |

| Purchase-order sync (`/PurchaseOrder/getAll` + `/getOutstanding`) | ERP Worker cron | `*/30 * * * *` | PO docs + outstanding lines go stale |

| Daily batch (overdue auto-extend, ASSR SLA escalation, project reminder emails, `/Creditor/getAll` resync, stock-items refresh, streak/leaderboard, monthly gifting reset) | ERP Worker cron | `0 2 * * *` | Reminders/escalations stop; creditor & stock mirrors drift |

| Sales-order pull into regional sheets (`runPullProcess`) | Apps Script | **Manual** via "Sync Data → Fetch from API" menu — ⚠️ VERIFY if a time-driven trigger also exists | West/East/SG sheets stop updating |

  

> ERP crons are defined in `backend/wrangler.toml → [triggers] crons` and dispatched by `backend/src/index.ts → scheduled(...)`. Each branch is wrapped so one failure doesn't kill the rest, and writes its own `execution_logs` row. The Apps Script **event-driven** triggers (`formSubmission` on form-submit, ASSR↔Delivery on-edit) are listed in §4.5, not here.

  

### 7.4 Backups

- **AutoCount DB:** **Not managed by Houzs.** The HQ server's SQL Server / AutoCount backups are set up by the **AutoCount team (vendor)** — you can liase with AutoCount Team

- **D1 (`autocount-sync`):** **Automatic — yes.** Cloudflare D1 **Time Travel** keeps a continuous ~30-day history; you can restore the database to any point in time (or a bookmark) from the Cloudflare dash / `wrangler d1 time-travel`. No manual job needed. *Caveat:* the window is ~30 days, so for anything you must keep longer, also take periodic exports: `wrangler d1 export autocount-sync --remote --output backup.sql`.

- **R2 (`houzs-erp`):** ⚠️ **No backup currently — known gap.** R2 has no built-in point-in-time restore, and bucket **object versioning has not been enabled**, nor is there any export/sync-out job. So today a deleted or overwritten **POD photo / signature / payment proof is gone for good** — unlike D1, there is no "restore to yesterday." **Recommended:** enable object versioning on `houzs-erp` (Cloudflare dash → R2 → bucket → Settings) and/or schedule a periodic copy to another bucket/store. Until then, treat R2 objects as un-recoverable once removed.

- **AutoCount API code:** in GitHub ([AutoCount-Web-API-Service](https://github.com/hello-houzs/AutoCount-Web-API-Service)); `settings.json` (with secrets) is **not** in git — back it up separately.

- **Apps Script code:** ⚠️ confirm a `clasp`/Git mirror exists; if not, set one up (see §4.3) — currently the only copy may be the cloud editor.

  

---

  

## 8. Onboarding Checklist (for the new owner)

  

- [ ] Took over the **Hello Houzs account** and logged into each §2 row live (Cloudflare, GitHub `hello-houzs`, Resend, Google Workspace, credential sheet).

- [ ] Cloned both repos ([AutoCount-Web-API-Service](https://github.com/hello-houzs/AutoCount-Web-API-Service), [Houzs-ERP](https://github.com/hello-houzs/Houzs-ERP)) and built each locally.

- [ ] Located the **HQ server** (hosts AutoCount SQL Server + C# API + tunnel); confirmed the C# service (`MyAutocountServer`) auto-starts and the tunnel reconnects on reboot.

- [ ] Reviewed the ERP stack — already confirmed: **D1** (not Supabase), Drizzle + legacy SQL, no Stripe/printing. Just sanity-check it still holds.

- [ ] Opened the Apps Script project; confirmed the trigger list (§4.5) and that all triggers run under the Hello Houzs account (already the case — no personal account to migrate off).

- [ ] Checked whether the sales-order pull also runs on a **time-driven trigger** (the only remaining Apps Script unknown — `CONFIG.NGROK_URL` already confirmed = `https://it-houzs.dev/`, see §4.6).

- [ ] Confirmed Apps Script is in version control (clasp/Git) — set up if not (see §4.3).

- [ ] Walked the end-to-end data flow (§6) and confirmed sources of truth (esp. ASSR).

- [ ] Did one full deploy of the ERP end-to-end (`npm run db:migrate` → `npm run deploy:all`).

- [ ] Reviewed the runbook (§7) and tested at least one recovery (e.g. restart the C# service / tunnel; run "Fetch from API").

- [ ] Rotated the shipped-default secrets (AutoCount `apiKey`, `saPassword`, shared `X-API-KEY` — which is also the Apps Script `CONFIG.API_KEY` and the ERP `AUTOCOUNT_API_KEY`) and any informally shared ones.

  

---

  

## 9. Glossary

  

| Term | Meaning |

|---|---|

| AutoCount | Accounting software; the upstream system-of-record (SQL Server backed) |

| `MyAutocount` | The C# .NET Framework service wrapping AutoCount as a REST API (repo: AutoCount-Web-API-Service). Windows service name `MyAutocountServer` |

| Nancy / Topshelf | Self-hosted REST framework / Windows-service host used by the C# API |

| ASSR | **After-Sales Service Report** — the after-sales service-case workflow; lives as Service Cases (`/assr`, `assr_cases`) in the ERP and as form-created ASSR sheets + a master tracker in the Sheets automation |

| getSince / checkpoint | Incremental-pull pattern: fetch only records modified since a stored timestamp; the checkpoint is reset to `00:00:00` of the last record's date to avoid missed rows |

| West / East / SG sheets | The three regional sales-order/delivery sheets the Apps Script pull routes rows into |

| Logistics | ERP delivery/dispatch module — Trips (Queue, Drafts, Live, Tracking, Events, History) + Fleet (Drivers, Helpers, Lorries, Compliance), plus the flat **Delivery Orders** view |

| Cloudflare Tunnel (`cloudflared`) | Exposes the on-prem C# API (`localhost:8888`) to the internet as `https://it-houzs.dev/` without opening ports |

| D1 / R2 / Workers / Pages | Cloudflare's SQLite DB (`autocount-sync`) / object storage (`houzs-erp`) / serverless compute (`autocount-sync-api`) / SPA hosting (`houzs-erp`) |

| Hono | Lightweight web framework running on the Worker |

| Drizzle | ORM used for new ERP backend code (migrations stay hand-written SQL) |

| Resend | Transactional email provider; sends from `no-reply@mail.it-houzs.dev` |

| POD | Proof of delivery (photos/signatures captured by drivers, stored in R2) |

  

---

  

## 10. Open Items / TODO before handover is "done"

  

**Resolved by reading the codebases (v0.2):** ERP database is confirmed **D1** (Supabase/Prisma fully gone); ORM is **Drizzle** + legacy raw SQL with hand-written numbered migrations; the C# API is **.NET Framework 4.7.2 + Nancy + Topshelf** using the vendored AutoCount SDK; tunnel hostname is `https://it-houzs.dev/`; CI/CD is two GitHub Actions workflows (`ci.yml`, `deploy.yml`); all services sit under the single **Hello Houzs account**.

  

**Resolved for the Apps Script (v0.3–v0.4):** files (`ASSRCase.gs`, `BackfillPhotos.gs`, `ASSRDeliverySync.gs`, `Helper.gs`, + the pull file), function inventory, `CONFIG` keys, triggers (`formSubmission` on-form-submit, ASSR↔Delivery on-edit, `runPullProcess` via menu), regional West/East/SG routing, the getSince checkpoint behaviour, and the print-safe photo pipeline are all documented in §4. ASSR = After-Sales Service Report. **Bound spreadsheet** = `17xW6rIXQTh…`; **`CONFIG.NGROK_URL`** is a legacy key name that now holds the Cloudflare tunnel `https://it-houzs.dev/` (ngrok retired, key left as-is to avoid a code change).

  

**Still open — needs a human:**

- [ ] Fill in the incoming **owner name** (top of doc). (HQ server location is settled — single server in HQ, corner beside the printer; `serverName` in the credential sheet.)

- [ ] Apps Script: check the editor's **Triggers** section (clock icon) for any time-driven trigger running `runPullProcess`, and note the **pull file's filename** (§4.4–4.5) — the only remaining Apps Script unknowns.

- [ ] Confirm a **`clasp`/Git mirror** of the Apps Script exists; create one if not (§4.3, §7.4).

- [ ] Confirm single-point-of-failure plan for the **HQ server**/tunnel — it runs AutoCount SQL Server + C# API + `cloudflared` (§3.6, §7).

- [ ] **Decide the single authoritative source for ASSR** and retire the other — currently both the Sheets workflow and the ERP `assr_cases` are live (dual source of truth, acknowledged bad practice) (§6).

- [ ] Note the `cloudflared` tunnel name from the Cloudflare dashboard (Hello Houzs account → Zero Trust → Tunnels) (§3.6).

- [ ] Backups (§7.4): D1 is covered (Time Travel, auto). Still to do — get the **AutoCount team's** backup/restore policy (vendor-owned), **enable R2 versioning** on `houzs-erp` (currently no backup at all — deleted objects are unrecoverable), and confirm an Apps Script `clasp`/Git mirror.

- [ ] **Rotate the shipped defaults:** AutoCount `apiKey` + `saPassword`, and the shared `X-API-KEY` (= Apps Script `CONFIG.API_KEY` = ERP `AUTOCOUNT_API_KEY`). Confirm any AutoCount SDK / DevExpress licensing or AutoCount contract renewals the new owner must know about.