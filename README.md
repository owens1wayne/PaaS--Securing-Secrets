# Modernizing to PaaS & Securing Secrets

**Stack:** Azure · Azure SQL Database · Azure Key Vault · Managed Identity · RBAC
**Author:** Wayne Owens
**Status:** Complete ✅

## Why this exists

The previous build stood up a database the "old" way: a full VM (`vm-db-01`) with SQL Server installed on top of it. That works, but it means I own the patching, the backups, the disk, the uptime — everything below the database engine itself.

This project is the refactor: decommission that VM, replace it with a fully managed **Azure SQL Database** (PaaS), and — just as important — get the database password out of code entirely. The password now lives in **Azure Key Vault**, and the web server reaches it using a **system-assigned Managed Identity**, so no credential is ever typed into a script, a config file, or an environment variable on disk.

This is a real migration pattern, not a training-only exercise: "lift the workload off a VM you manage, onto a service the cloud provider manages" is exactly how teams reduce operational burden and shrink their attack surface at the same time.

## Architecture Overview

**Before:** `vm-web-01` and `vm-db-01` both live in `rg-lab02-wayne` as IaaS VMs. The web app connects to SQL Server on `vm-db-01` using a connection string with a plaintext password.

**After:**

| Resource | Type | Resource Group | Purpose |
|---|---|---|---|
| `vm-web-01` | VM (retained from prior build) | `rg-lab02-wayne` | Application host, now with a system-assigned Managed Identity |
| ~~`vm-db-01`~~ | VM | ~~`rg-lab02-wayne`~~ | **Deleted** — replaced by Azure SQL Database |
| `sql-server-wayne` | Azure SQL logical server | `rg-lab03-wayne` | Container for admin login + firewall rules |
| `sqldb-app` | Azure SQL Database (Basic DTU) | `rg-lab03-wayne` | The actual database |
| `kv-lab03-wayne` | Azure Key Vault (Standard, RBAC) | `rg-lab03-wayne` | Stores the `SqlAdminPassword` secret |

The database is no longer something I SSH into and patch — it's a service I configure and consume. The password is no longer something that lives in my code — it's a secret my VM asks for, proves its identity for, and receives at runtime.

## Prerequisites

- Active Azure subscription with access to the portal
- Prior build completed: `vm-web-01` running in `rg-lab02-wayne`
- Comfortable with core Azure concepts: resource groups, VMs, IAM/RBAC basics

## Step-by-Step Setup

Full click-by-click instructions with every field value live in **[SOP.md](SOP.md)**. Summary of the six phases:

1. **Decommission `vm-db-01`** — delete the VM, its OS disk, and its NIC (not the resource group, not `vm-web-01`). A stopped VM still bills for disk + reserved IP, so a good cleanup habit is: if it's really done, delete it, don't just stop it.
2. **Deploy Azure SQL Database** — create `sql-server-wayne` (the logical server) and `sqldb-app` (the database) inside it, on the **Basic DTU** tier. The free-tier "General Purpose Serverless" banner has to be fully removed before the DTU tier option even appears — this tripped me up the first time.
3. **Deploy Azure Key Vault** — `kv-lab03-wayne`, Standard tier, **Azure RBAC** permission model (not the older vault access policy model).
4. **Store the secret** — the SQL admin password goes into Key Vault as `SqlAdminPassword`, and nowhere else.
5. **Enable Managed Identity + grant access** — turn on a system-assigned identity for `vm-web-01`, then assign it the **Key Vault Secrets User** role, scoped to just this vault.
6. **Validate with Azure Monitor** — confirm the database is alive by watching DTU percentage on the Metrics blade, not just by eyeballing a green "Online" badge.

## Architecture Diagrams

### Final state

![Final-state architecture diagram](assets/architecture-final-state.png)

<details>
<summary>Mermaid source</summary>

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 40, "rankSpacing": 80, "curve": "linear"}}}%%
flowchart LR
    subgraph RG2["Resource Group: rg-lab02-wayne"]
        WEB["vm-web-01<br/>(Web Server VM)<br/>🪪 System-Assigned Managed Identity"]
        DB_OLD["vm-db-01<br/>❌ DELETED<br/>(VM + OS Disk + NIC removed)"]
    end

    subgraph RG3["Resource Group: rg-lab03-wayne"]
        KV["Azure Key Vault<br/>kv-lab03-wayne<br/>Secret: SqlAdminPassword"]
        SRV["SQL Server: sql-server-wayne"]
        SQL["Azure SQL Database<br/>sqldb-app (Basic, 5 DTU)"]
        SRV --> SQL
    end

    WEB -- "1: get token, request secret" --> KV
    WEB -- "2: connect using retrieved password" --> SQL

    style DB_OLD fill:#f8d7da,stroke:#c00,stroke-dasharray: 5 5,color:#900
    style KV fill:#e2f0ff,stroke:#0366d6
    style SQL fill:#e2f0ff,stroke:#0366d6
    style WEB fill:#dff5e1,stroke:#28a745
```
</details>

### Runtime authentication flow (how the password never touches code)

![Runtime authentication flow sequence diagram](assets/auth-flow-sequence.png)

<details>
<summary>Mermaid source</summary>

```mermaid
sequenceDiagram
    participant VM as vm-web-01<br/>(Managed Identity)
    participant Entra as Microsoft Entra ID
    participant KV as Key Vault<br/>(kv-lab03-wayne)
    participant SQL as Azure SQL Database<br/>(sqldb-app)

    VM->>Entra: Request access token (no credentials needed — identity is the VM itself)
    Entra-->>VM: Access token
    VM->>KV: GET secret "SqlAdminPassword" (token attached)
    KV->>Entra: Validate token + check RBAC role assignment
    Entra-->>KV: Confirmed: vm-web-01 has "Key Vault Secrets User"
    KV-->>VM: Secret value returned
    VM->>SQL: Connect using sqladmin + retrieved password
    SQL-->>VM: Connection established
```
</details>

### Least-privilege role assignments on the Key Vault

![Key Vault RBAC role assignments diagram](assets/rbac-roles.png)

<details>
<summary>Mermaid source</summary>

```mermaid
flowchart LR
    Me["👤 Wayne<br/>(human operator)"] -- "Key Vault Administrator<br/>(full mgmt: create/read/update/delete)" --> KV["kv-lab03-wayne"]
    VM["🪪 vm-web-01<br/>(Managed Identity)"] -- "Key Vault Secrets User<br/>(read-only, secrets only)" --> KV
```
</details>

## Security Considerations

- **No password ever touches code, a config file, or a screen share.** The only place `SqlAdminPassword` lives is inside Key Vault. This is the entire point of the build — it eliminates the most common way credentials leak: someone commits a config file or a screenshot with a plaintext secret in it.
- **Least privilege, applied twice.** I hold `Key Vault Administrator` on the vault (full control, because I set it up). The VM holds only `Key Vault Secrets User` (read-only, secrets only). If `vm-web-01` were ever compromised, the blast radius is "can read this one secret," not "can delete or rotate every secret in the vault."
- **RBAC over vault access policies.** I used Azure's RBAC permission model rather than the older Key Vault access-policy model. RBAC is auditable through the same `Access control (IAM)` blade used everywhere else in Azure, which matters when you're trying to answer "who can touch this secret" during an audit or an incident.
- **System-assigned, not user-assigned, Managed Identity.** The identity is scoped to exactly one VM and is destroyed automatically if that VM is deleted — no orphaned identity left holding permissions after the resource it belonged to is gone.
- **Public endpoint, deliberately scoped.** Both the SQL Server and Key Vault are reachable over the public internet in this build (kept simple on purpose), but access is still gated by firewall rules (SQL) and RBAC role assignments (Key Vault) — "public endpoint" doesn't mean "open to anyone." In production, I'd put both behind Private Endpoints and drop public network access entirely.
- **TLS 1.2 minimum, enforced on the SQL Server.** Left at the platform default rather than loosened.
- **Soft-delete on, purge protection off — on purpose, here.** Purge protection is what you want in production (it stops anyone, including you, from permanently destroying a vault during its retention window). I left it off specifically so teardown at the end isn't blocked for 90 days. That trade-off should flip to "on" the moment this is a real environment.

## Common Errors & Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| SQL Database creation fails | `sql-server-[name]` isn't globally unique | Append a number/year, e.g. `sql-server-wayne1990` |
| Only see "General Purpose Serverless," no DTU/Basic option | Free-tier offer banner wasn't fully removed before configuring | Click **Remove offer**, confirm the banner is gone, then reopen **Configure database** |
| Database landed on Free tier anyway | Same as above, caught after the fact | **Don't** try to change tier from Compute + storage post-deploy — the vCore options shown can run $400+/mo if applied by mistake. Use CPU % instead of DTU % in Monitor; the observability concept is identical |
| `vm-web-01` doesn't show up when assigning the Key Vault role | Managed Identity not saved, or not yet propagated | Confirm an Object (principal) ID exists on the VM's Identity blade; wait ~60s and retry |
| "You are unauthorized to view these contents" on Key Vault Secrets | RBAC model means *nobody* has access by default, including the creator | Assign yourself **Key Vault Administrator** on the vault via Access control (IAM); wait 1–2 min |
| Metrics chart is empty | New database hasn't emitted metrics yet | Wait ~5 minutes, refresh |
| Database was created with the wrong (server-matching) name | Name field wasn't cleared before typing `sqldb-app` | Azure doesn't support renaming databases — delete and recreate against the **existing** server |

## Cleanup / Teardown

```
Resource groups → rg-lab03-wayne → Delete resource group → type the name to confirm
```

Deleting `rg-lab03-wayne` takes the SQL Server, the SQL Database, and the Key Vault with it in one action. `vm-web-01` and `rg-lab02-wayne` are left alone unless a later build depends on them — check downstream prerequisites before tearing those down too.

## Lessons Learned

- **The source instructions and their own completion checklist disagreed** — the checklist says "Key Vault access policy created ... with Get and List secret permissions," but every actual step configures an **RBAC role assignment** (`Key Vault Secrets User`), because the vault was built with the RBAC permission model, not the legacy access-policy model. I went with what the portal actually enforced (RBAC) over what the checklist literally said, and verified it under Access control (IAM) → Role assignments. Worth calling out because catching a doc/reality mismatch and reasoning through which one is authoritative is a normal Tuesday in real infrastructure work.
- **"Delete, don't stop" is a cost discipline, not just a cleanup step.** A stopped VM still bills for its managed disk and reserved public IP. If a resource is genuinely done, it should be deleted — the instinct to just "turn it off for now" is exactly how cloud bills quietly creep up.
- **Tier defaults are a trap.** Both the SQL workload environment (defaults to Production/Hyperscale, ~$320+/mo) and the free-offer banner (blocks the Basic DTU tier until removed) default to the *expensive or wrong* option. Reading the defaults before clicking Next is cheaper than reading the bill afterward.
- **Least privilege is easiest to get right when you assign two different roles on purpose** — Administrator for the human doing setup, Secrets User for the service doing runtime reads. Same vault, two very different blast radii.
