# SOP — Modernizing to PaaS & Securing Secrets

Standard operating procedure for decommissioning `vm-db-01`, deploying Azure SQL Database + Key Vault, and wiring up Managed Identity access. Written as an exact runbook — every field value, every verification checkpoint, every "stop if this doesn't match."

**Scope:** `rg-lab02-wayne` (existing) → `rg-lab03-wayne` (new)
**Estimated time:** 60 minutes
**Naming token:** `wayne` used everywhere the source material says `[yourname]`

---

## 0. Preflight Check

Do not proceed unless all of these are true.

| Check | How to verify | Pass criteria |
|---|---|---|
| Subscription access | Log into portal.azure.com | Can reach the Azure Portal |
| Prior build present | Resource groups → `rg-lab02-wayne` → confirm `vm-web-01` | Status = **Running** (Start it and wait if stopped) |

---

## Phase 1 — Decommission `vm-db-01`

**Objective:** Remove the VM-based database and its dependent resources. Leave everything else in `rg-lab02-wayne` untouched.

| # | Action | Field / Target | Expected Result |
|---|---|---|---|
| 1.1 | Navigate | Resource groups → `rg-lab02-wayne` | Resource list loads |
| 1.2 | Identify | Locate `vm-db-01`, its OS disk (`vm-db-01_OsDisk_...`), its NIC (`vm-db-01-nic` or similar) | 3 resources identified — click into any ambiguous one and check its Overview tab for the associated VM name |
| 1.3 | Select | Checkbox all 3 resources | Exactly 3 selected — **not** the resource group, **not** `vm-web-01` or its disk/NIC |
| 1.4 | Delete | Click **Delete** → type `delete` to confirm → **Delete** | Deletion job starts |
| 1.5 | Verify | Refresh `rg-lab02-wayne` | `vm-db-01` + disk + NIC absent; `vm-web-01` present and unaffected |

**Rollback:** None needed at this stage — decommissioning is intentional and one-way. If `vm-web-01` or the resource group is accidentally deleted, stop and restore from a recent deployment/backup before continuing; do not attempt to recreate by hand.

---

## Phase 2 — Deploy Azure SQL Database

**Objective:** Create `sql-server-wayne` (logical server) and `sqldb-app` (database) on the **Basic DTU** tier.

### 2.1 Start the wizard
- Search bar → `SQL databases` → select **SQL databases** (not SQL servers)
- **+ Create** dropdown → **SQL database** (not the Free offer variant, unless on a trial subscription that blocks standard pricing)
- **If the green "Free offer applied" banner appears:** click **Remove offer** / **Advanced configuration** now, before touching any other field. Confirm the banner is fully gone before proceeding — the DTU tier is inaccessible until it is.

### 2.2 Basics tab

| Field | Value |
|---|---|
| Subscription | Default |
| Resource group | Create new → `rg-lab03-wayne` |
| Database name | `sqldb-app` *(clear any auto-filled name first)* |
| Server → Create new | opens server panel, fill in below |

**Server panel:**

| Field | Value |
|---|---|
| Server name | `sql-server-wayne` (lowercase, no spaces) |
| Location | East US (or nearest available US region) |
| Authentication method | **Use SQL authentication** |
| Server admin login | `sqladmin` |
| Password | Strong password meeting: 8+ chars, upper, lower, number, special char. **Record it now — needed in Phase 4.** |
| Confirm password | Re-enter |

Click **OK** to close the panel.

| Field | Value |
|---|---|
| Want to use SQL elastic pool? | No |
| Workload environment | **Development** *(defaults to Production/Hyperscale — must change or cost balloons to $320+/mo)* |
| Compute + storage → Configure database | Purchasing model = **DTU-based**; Service tier = **Basic**; confirm cost ≈ $4.99/mo → **Apply** |
| Behavior when free offer limit reached (if shown) | **Auto-pause the database until next month** |
| Backup storage redundancy | **Locally-redundant backup storage (LRS)** |

### 2.3 Networking tab

| Field | Value |
|---|---|
| Connectivity method | **Public endpoint** |
| Allow Azure services and resources to access this server | **Yes** |
| Add current client IP address | **Yes** |
| Connection policy | Default |
| Minimum TLS version | TLS 1.2 |

### 2.4 Security tab

| Field | Value |
|---|---|
| Enable Microsoft Defender for SQL | **Not now** |

### 2.5 Additional settings tab

| Field | Value |
|---|---|
| Use existing data | None |
| Collation | `SQL_Latin1_General_CP1_CI_AS` (default) |
| Maintenance window | System default |

### 2.6 Review + create

Confirm before clicking Create:
- [ ] Tier = **Basic**
- [ ] Est. cost ≈ $4.99/mo
- [ ] Server = `sql-server-wayne`
- [ ] Resource group = `rg-lab03-wayne`

Click **Create**. Wait ~2–3 min.

**Verify:** Overview page shows server `sql-server-wayne`, database `sqldb-app`, status **Online**.

**Rollback:** If the database deployed on the wrong tier (Free/General Purpose Serverless) — do **not** attempt to change tier post-deploy (vCore options can cost $400+/mo). Leave as-is; use CPU % instead of DTU % in Phase 6. If the database was named incorrectly — delete the database (not the server) and recreate against the existing server with the correct name.

---

## Phase 3 — Deploy Azure Key Vault

**Objective:** Create `kv-lab03-wayne`, Standard tier, RBAC permission model.

### 3.1 Basics tab

| Field | Value |
|---|---|
| Subscription | Default |
| Resource group | `rg-lab03-wayne` |
| Key vault name | `kv-lab03-wayne` |
| Region | East US (match Phase 2) |
| Pricing tier | Standard |
| Days to retain deleted vaults | 90 (default) |
| Purge protection | **Disable** *(leave disabled — required for clean teardown later)* |

### 3.2 Access configuration tab

| Field | Value |
|---|---|
| Permission model | **Azure role-based access control** (default) |
| Resource access checkboxes | All 3 left **unchecked** |

### 3.3 Networking tab

| Field | Value |
|---|---|
| Enable public access | Checked |
| Allow access from | All networks |
| Private endpoint | None |

### 3.4 Review + create

- [ ] Resource group = `rg-lab03-wayne`
- [ ] Name = `kv-lab03-wayne`
- [ ] Region matches Phase 2
- [ ] Tier = Standard

Click **Create**. Wait for deployment.

### 3.5 Grant yourself access (required before Phase 4)

RBAC means nobody has access by default, including the creator.

| # | Action |
|---|---|
| 1 | Key Vault → **Access control (IAM)** → **+ Add** → **Add role assignment** |
| 2 | Role: search **Key Vault Administrator** → select → Next |
| 3 | Members: **User, group, or service principal** → **+ Select members** → search your account email → select |
| 4 | **Review + assign** → **Review + assign** |
| 5 | Wait 1–2 min for propagation |

**Verify:** Navigate to Objects → Secrets — no "unauthorized" message.

---

## Phase 4 — Store the SQL Password as a Secret

| Field | Value |
|---|---|
| Upload options | Manual |
| Name | `SqlAdminPassword` |
| Secret value | The password created in step 2.2 |
| Content type | blank |
| Activation/expiration dates | unchecked |
| Enabled | Yes |

Click **Create**.

**Verify:** `SqlAdminPassword` listed, status **Enabled**. Click in → click current version → metadata confirmed (value itself is not displayed — expected).

---

## Phase 5 — Managed Identity & Key Vault Access

### 5A — Enable Managed Identity on `vm-web-01`

| # | Action |
|---|---|
| 1 | `rg-lab02-wayne` → `vm-web-01` → **Identity** (search "identity" in the left-nav search box) |
| 2 | Stay on **System assigned** tab |
| 3 | Status toggle: **Off → On** |
| 4 | **Save** → confirm **Yes** on the dialog |

**Verify:** Object (principal) ID is displayed. Copy it.

### 5B — Grant `vm-web-01` the Key Vault Secrets User role

**Note:** Use RBAC role assignment here, not a legacy vault access policy — the vault was created with the RBAC permission model in Phase 3, and that is what the portal actually enforces regardless of how any checklist phrases it.

| # | Action |
|---|---|
| 1 | `kv-lab03-wayne` → **Access control (IAM)** → **+ Add** → **Add role assignment** |
| 2 | Role: search **Key Vault Secrets User** → select → Next |
| 3 | Assign access to: **Managed identity** → **+ Select members** |
| 4 | Managed identity dropdown: **Virtual machine** → select `vm-web-01` → **Select** |
| 5 | Next → (Conditions tab auto-skipped for managed identities — expected) |
| 6 | Review: Role = Key Vault Secrets User; Scope contains `kv-lab03-wayne`; Member = `vm-web-01`, Type = Virtual machine |
| 7 | **Review + assign** → **Review + assign** |

**Rollback / troubleshooting:** If `vm-web-01` doesn't appear in step 4, return to 5A and confirm the Object ID exists; wait 60s and retry.

**Verify:** Access control (IAM) → Role assignments tab shows `vm-web-01` / Key Vault Secrets User / VirtualMachines.

---

## Phase 6 — Validate with Azure Monitor

| # | Action |
|---|---|
| 1 | Search bar → `SQL databases` → click `sqldb-app` (not the server — check the page subtitle reads "SQL database") |
| 2 | Confirm Pricing tier: **Basic** (use DTU %) or **Free-General Purpose Serverless** (use CPU % instead) |
| 3 | Left menu → **Monitoring** → **Metrics** |
| 4 | Metric = DTU percentage (or CPU percentage) · Aggregation = **Max** |

**Verify:** Chart renders with a visible line, no errors. Even near-zero values confirm the database is live and monitored.

**If chart is empty:** wait ~5 minutes (new databases take time to emit metrics) and refresh.

---

## Final Verification Checklist

- [ ] `vm-db-01`, its OS disk, and its NIC deleted from `rg-lab02-wayne`
- [ ] `vm-web-01` still running in `rg-lab02-wayne`
- [ ] `sqldb-app` deployed on Basic tier in `rg-lab03-wayne`
- [ ] `kv-lab03-wayne` deployed in `rg-lab03-wayne`
- [ ] Secret `SqlAdminPassword` created and Enabled
- [ ] System-assigned Managed Identity enabled on `vm-web-01`, Object ID present
- [ ] RBAC role assignment: `vm-web-01` → **Key Vault Secrets User** on `kv-lab03-wayne`
- [ ] Metrics chart confirmed showing DTU % (or CPU %) for `sqldb-app`

---

## Teardown

```
Resource groups → rg-lab03-wayne → Delete resource group → type name to confirm
```

Removes SQL Server, SQL Database, and Key Vault in one action. Leave `rg-lab02-wayne` intact unless downstream work is also finished.
