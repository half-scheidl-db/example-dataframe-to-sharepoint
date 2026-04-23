# Export DataFrame to SharePoint via Unity Catalog HTTP Connection

Upload Spark DataFrames (as CSV) to a SharePoint document library using the
Microsoft Graph API, authenticated through a **Unity Catalog HTTP connection**.
The UC connection proxy handles OAuth token acquisition and refresh automatically —
no secrets are exposed in notebook code.

## How It Works

1. A Spark DataFrame is collected to the driver and serialised to CSV bytes in memory.
2. The CSV payload is uploaded to SharePoint via the Graph API.
3. All Graph requests flow through the Databricks UC connection proxy, which injects
   a valid OAuth token on every call.
4. For files **≤ 4 MB** a single `PUT` is used; for larger files a resumable
   chunked-upload session is created.

## Repository Contents

| File | Purpose |
|---|---|
| `Export DataFrame to SharePoint via UC HTTP Connection` | End-to-end notebook: generate/load data → upload to SharePoint |
| `README.md` | This file — setup guide and architecture overview |

## Prerequisites

| Requirement | Details |
|---|---|
| Databricks Runtime | **16.2 LTS** or later |
| Compute | Serverless or classic cluster with internet egress to `graph.microsoft.com` |
| Unity Catalog | Enabled on the workspace |
| Azure AD App Registration | With **Application** permission `Sites.ReadWrite.All` (admin-consented) |

## Configuration

### Step 1 — Register an Azure AD Application

1. In the **Azure Portal → App registrations**, create a new registration.
2. Under **API permissions → Microsoft Graph → Application permissions**, add
   `Sites.ReadWrite.All` and grant admin consent.
3. Under **Certificates & secrets**, create a client secret.
4. Note the **Application (client) ID**, **Directory (tenant) ID**, and the
   **client secret value**.

### Step 2 — Store the Client Secret in Databricks

Store the client secret in a Databricks secret scope so it never appears in
plaintext:

```bash
databricks secrets create-scope my_scope
databricks secrets put-secret my_scope graph_client_secret
```

### Step 3 — Create the UC HTTP Connection

```sql
CREATE CONNECTION msgraph_sharepoint TYPE HTTP
OPTIONS (
  host            'https://graph.microsoft.com',
  port            '443',
  base_path       '/',
  client_id       '<your-client-id>',
  client_secret   secret('<secret-scope>', '<secret-key>'),
  oauth_scope     'https://graph.microsoft.com/.default',
  token_endpoint  'https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token'
);
```

Alternatively, use **Catalog Explorer → Create connection → HTTP → OAuth M2M**.

### Step 4 — Grant Access

```sql
GRANT USE CONNECTION ON CONNECTION msgraph_sharepoint TO `data_team`;
```

### Step 5 — Update Notebook Variables

Open the notebook and set the values at the top of the **Configuration** cell:

| Variable | Example |
|---|---|
| `CONNECTION_NAME` | `msgraph_sharepoint` |
| `SITE_DOMAIN` | `contoso.sharepoint.com` |
| `SITE_PATH` | `/sites/finance-reports` |
| `FOLDER_PATH` | `Exports` |
| `FILE_NAME` | `monthly_report.csv` |

## Architecture

```
Notebook (driver)
  │
  │  CSV bytes in memory
  ▼
Databricks UC Connection Proxy
  │  ── injects OAuth token ──
  ▼
Microsoft Graph API
  │
  ▼
SharePoint Document Library
```

All traffic is logged under the `ucHttpConnection.ucHttpConnectionProxiedRequest`
audit event, giving full visibility into who uploaded what and when.

## Limitations

* The DataFrame is collected to the driver as a Pandas DataFrame, so it must fit
  in driver memory. For very large exports, consider writing to a Volume first
  and streaming the file in chunks.
* The simple upload path supports files up to **4 MB**; larger files use the
  chunked-upload session (handled in the notebook).
* The Graph API chunked upload requires chunk sizes that are multiples of
  **320 KiB**.

## References

* [Unity Catalog HTTP Connections](https://learn.microsoft.com/en-us/azure/databricks/query-federation/http/)
* [CREATE CONNECTION](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-connection/)
* [Microsoft Graph — Upload small files](https://learn.microsoft.com/en-us/graph/api/driveitem-put-content)
* [Microsoft Graph — Resumable upload](https://learn.microsoft.com/en-us/graph/api/driveitem-createuploadsession)
