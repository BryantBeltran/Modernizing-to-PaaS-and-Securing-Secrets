# Lab 03: Modernizing to PaaS and Securing Secrets
 
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat&logo=microsoftazure&)
![Model](https://img.shields.io/badge/Model-PaaS-purple)
 


[Here is a video walkthrough of the lab](https://www.loom.com/share/78c0d1bf6a5c4fb4bc235486091323c3)

I replaced the self managed database VM from [azure-two-tier-network](../azure-two-tier-network/README.md) with Azure SQL Database, a fully managed PaaS database. I stored the database credential in Azure Key Vault and gave the web server a managed identity, so it can fetch that credential at runtime without a password in code, in a config file, or on disk.
 
 
---
 
## Business Outcome
 
Running a database on a VM means the team owns OS patching, database patching, backups, and high availability. Moving to Azure SQL Database hands that work to Microsoft. Moving the credential into Key Vault removes the most common cause of breaches in small teams: passwords left in source code and config files. The result is less operational work and a smaller attack surface.
 
## Skills Demonstrated
 
| Skill | How it was applied |
|---|---|
| Cloud migration (IaaS to PaaS) | Decommissioned `vm-db-01` and replaced it with Azure SQL Database |
| Managed databases | Logical SQL server, Basic DTU tier, firewall rules, TLS 1.2 minimum |
| Secrets management | Azure Key Vault with the RBAC permission model and soft delete |
| Workload identity | System assigned managed identity on `vm-web-01` |
| Least privilege access | Read only `Key Vault Secrets User` role for the VM, separate admin role for the operator |
| Observability | Azure Monitor metrics on database utilization |
| Cost control | Removed the free offer trap, chose Basic tier and LRS backups |
 
---
 
## Architecture
 
### Before and after
 
```mermaid
flowchart LR
    subgraph before["Lab 02: IaaS"]
        w1["vm-web-01"] --> d1["vm-db-01<br/>Self managed VM<br/>You patch, back up, and scale"]
    end
 
    subgraph after["Lab 03: PaaS"]
        w2["vm-web-01<br/>+ Managed identity"] --> kv["Key Vault<br/>SqlAdminPassword"]
        w2 --> sql["Azure SQL Database<br/>Microsoft patches, backs up, and scales"]
    end
 
    before ==>|"Refactor"| after
```
 
### High level view
 
```mermaid
flowchart TB
    admin["Administrator<br/>Entra ID user"]
 
    subgraph entra["Microsoft Entra ID"]
        mi["System assigned identity<br/>vm-web-01"]
    end
 
    subgraph rg2["rg-lab02-name (from Lab 02)"]
        subgraph vnet["vnet-lab02"]
            subgraph snetweb["snet-web 10.0.1.0/24"]
                vm["vm-web-01<br/>Ubuntu, B1s"]
            end
        end
    end
 
    subgraph rg3["rg-lab03-name"]
        kv["Key Vault: kv-lab03-name<br/>Standard tier, RBAC model<br/>Secret: SqlAdminPassword"]
        subgraph sqlsrv["Logical server: sql-server-name.database.windows.net"]
            db[("sqldb-app<br/>Basic, 5 DTU, LRS backups")]
        end
        mon["Azure Monitor<br/>DTU percentage"]
    end
 
    vm -.->|"Identity"| mi
    vm -->|"1. Read secret (HTTPS 443)"| kv
    vm -->|"2. Connect (TDS 1433, TLS 1.2)"| db
    admin -->|"Key Vault Administrator"| kv
    admin -->|"Client IP firewall rule"| db
    db --> mon
```
 
### Secret retrieval flow
 
```mermaid
sequenceDiagram
    autonumber
    participant VM as vm-web-01
    participant IMDS as Instance Metadata Service<br/>169.254.169.254
    participant AAD as Microsoft Entra ID
    participant KV as Key Vault
    participant SQL as Azure SQL Database
 
    VM->>IMDS: Request token for vault.azure.net
    IMDS->>AAD: Authenticate as the VM's managed identity
    AAD-->>IMDS: Access token (short lived)
    IMDS-->>VM: Access token
    VM->>KV: GET /secrets/SqlAdminPassword + Bearer token
    KV->>KV: RBAC check: Key Vault Secrets User?
    KV-->>VM: Secret value (held in memory only)
    VM->>SQL: Connect with sqladmin and the retrieved password
    SQL-->>VM: Session established
    Note over VM,SQL: No password is stored in code, config files, or on disk.
```
 
### Role assignments (who, what, where)
 
```mermaid
flowchart LR
    you["You<br/>Entra ID user"] -->|"Key Vault Administrator"| kv["kv-lab03-name"]
    vmid["vm-web-01<br/>Managed identity"] -->|"Key Vault Secrets User<br/>Read secret values only"| kv
```
 
### Security controls and trust boundaries
 
```mermaid
flowchart LR
    subgraph internet["Public Internet"]
        attacker["Unauthenticated caller"]
        adminip["Admin client IP"]
    end
 
    subgraph azurenet["Azure network"]
        vm["vm-web-01"]
    end
 
    subgraph paas["PaaS services (public endpoints)"]
        kvfw["Key Vault<br/>Entra ID auth + RBAC"]
        sqlfw["SQL server firewall<br/>Admin IP + Azure services<br/>TLS 1.2 minimum"]
    end
 
    vm -->|"Token + RBAC: allowed"| kvfw
    vm -->|"Azure services rule: allowed"| sqlfw
    adminip -->|"Client IP rule: allowed"| sqlfw
    attacker -.->|"No token: 401"| kvfw
    attacker -.->|"Not in firewall: blocked"| sqlfw
```
 
**Legend:** solid arrows are allowed traffic, dotted arrows are denied traffic. See [finding 1](#security-review) for why the "Azure services" firewall rule is broader than it looks.
 
---
 
## Prerequisites
 
* An active Azure subscription with access to the [Azure Portal](https://portal.azure.com)
* Lab 02 complete, with `vm-web-01` **Running** in `rg-lab02-<yourname>`
* Optional for the CLI path: [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) 2.50 or later, or Azure Cloud Shell
 
**Check Lab 02 is ready:** Resource groups → `rg-lab02-<yourname>` → confirm `vm-web-01` shows **Running**. If it is stopped, open it and click **Start**.
 
## Naming Convention
 
| Resource | Name | Notes |
|---|---|---|
| Resource group | `rg-lab03-<yourname>` | For example `rg-lab03-beltran` |
| SQL logical server | `sql-server-<yourname>` | Globally unique, lowercase. Becomes `<name>.database.windows.net` |
| SQL database | `sqldb-app` | Exact name. Databases cannot be renamed later |
| Key Vault | `kv-lab03-<yourname>` | Globally unique, 3 to 24 characters. Becomes `<name>.vault.azure.net` |
| Secret | `SqlAdminPassword` | Letters, numbers, and hyphens only |
| Region | East US | Keep every lab resource in the same region |
 
> **Why global uniqueness?** SQL servers and Key Vaults get public DNS names, so no two resources in all of Azure can share a name.
 
---
 
## Deployment: Azure Portal
 
### Phase 1: Decommission the database VM
 
In a real migration you move the data, verify the new platform, then retire the old server. This phase simulates that final step.
 
1. Open `rg-lab02-<yourname>`.
2. Select these resources that belong to `vm-db-01`:
   * The VM `vm-db-01`
   * Its OS disk (`vm-db-01_OsDisk_...`)
   * Its network interface (`vm-db-01...nic...`)
   * Its NIC level NSG, if the portal created one (`vm-db-01-nsg`)
3. Click **Delete**, type `delete`, and confirm.
 
> **Warning:** Do not delete the resource group or anything belonging to `vm-web-01`. If you are unsure who owns a disk or NIC, open it and check the **Managed by** or **Attached to** field. Deleting a VM cannot be undone.
 
**Why delete instead of stop?** A stopped (deallocated) VM still bills for its managed disk and any public IP.
 
**Verify:** Refresh the resource group. Only `vm-web-01` and its resources remain.
 
### Phase 2: Deploy Azure SQL Database
 
> **Server vs. database:** In Azure, the SQL *server* is a logical container that holds the admin login, firewall rules, and region. The *database* lives inside it. One server can host many databases.
 
**Basics tab**
 
1. Search for **SQL databases** (not SQL servers). Click the **arrow** on **+ Create** and choose **SQL database**.
2. **Remove the free offer first.** If a green "Free offer applied" banner appears, click **Remove offer** (or **Advanced configuration**) and wait for the page to reload. The Basic DTU tier is hidden while the offer is applied.
3. **Resource group:** Create new → `rg-lab03-<yourname>`.
4. **Database name:** clear any generated value and enter `sqldb-app`.
5. **Server:** Create new:
   * Server name: `sql-server-<yourname>`
   * Location: (US) East US
   * Authentication method: **Use SQL authentication**
   * Server admin login: `sqladmin`
   * Password: generate a strong password (16+ characters) with a password manager. You will store it in Key Vault in Phase 4.
6. **SQL elastic pool:** No.
7. **Workload environment:** **Development**. The default, Production, can preselect a far more expensive tier.
8. **Compute + storage:** Configure database → purchasing model **DTU based** → **Basic** (5 DTUs) → confirm about $4.99 a month → **Apply**.
9. **Behavior when free offer limit reached** (if shown): Auto pause the database until next month.
10. **Backup storage redundancy:** Locally redundant backup storage (LRS).
 
**Networking tab**
 
| Setting | Value |
|---|---|
| Connectivity method | Public endpoint |
| Allow Azure services and resources to access this server | Yes (see [finding 1](#security-review)) |
| Add current client IP address | Yes |
| Connection policy | Default |
| Minimum TLS version | TLS 1.2 |
 
**Security tab:** Microsoft Defender for SQL → **Not now** (about $15 per server per month).
 
**Additional settings tab:** Use existing data → None. Leave collation and maintenance window at their defaults.
 
**Review + create:** confirm the tier shows **Basic**, the cost is about $4.99 a month, and the server and resource group names are correct. Click **Create** (2 to 3 minutes).
 
**Verify:** The `sqldb-app` overview shows status **Online**.
 
### Phase 3: Deploy Azure Key Vault
 
1. Search for **Key vaults** → **+ Create**.
2. **Basics:**
   * Resource group: `rg-lab03-<yourname>`
   * Key vault name: `kv-lab03-<yourname>`
   * Region: (US) East US
   * Pricing tier: **Standard** (Premium adds HSM backed keys, not needed here)
3. **Recovery options:**
 
   | Setting | Value | Why |
   |---|---|---|
   | Soft delete | Enabled (enforced) | Deleted vaults and secrets can be recovered |
   | Days to retain deleted vaults | 90 | Default |
   | Purge protection | **Disabled** | Enabling it would block permanent deletion during cleanup for 90 days. Enable it in production. |
 
4. **Access configuration:** Permission model → **Azure role based access control** (default). Leave all three resource access checkboxes unchecked.
5. **Networking:** Public access enabled, all networks, no private endpoint. Access is still gated by Entra ID authentication and RBAC.
6. **Review + create** → **Create**.
 
**Verify:** The overview shows the **Vault URI**, for example `https://kv-lab03-<yourname>.vault.azure.net/`.
 
**Grant yourself access.** With the RBAC model, nobody can read or write secrets by default, including the person who created the vault.
 
1. Key Vault → **Access control (IAM)** → **+ Add** → **Add role assignment**.
2. Role: **Key Vault Administrator** → Next.
3. Members: User, group, or service principal → select your own account.
4. **Review + assign** twice. Wait 1 to 2 minutes for the assignment to take effect.
 
### Phase 4: Store the SQL password as a secret
 
1. Key Vault → **Objects** → **Secrets** → **+ Generate/Import**.
2. Fill in:
 
   | Field | Value |
   |---|---|
   | Upload options | Manual |
   | Name | `SqlAdminPassword` |
   | Secret value | The SQL admin password from Phase 2 |
   | Activation and expiration dates | Unchecked (set an expiration in production to force rotation) |
   | Enabled | Yes |
 
3. Click **Create**.
 
**Verify:** `SqlAdminPassword` is listed as **Enabled**. Open its current version: you can see metadata, and the value stays hidden unless you explicitly click **Show Secret Value**.
 
> Once the secret is stored, delete the password from anywhere else you wrote it down. Key Vault is now the single source of truth.
 
### Phase 5: Enable managed identity and grant access
 
**Part A: turn on the identity**
 
1. Open `vm-web-01` → **Security** → **Identity**.
2. **System assigned** tab → Status **On** → **Save** → **Yes**.
3. Copy the **Object (principal) ID**. Its presence confirms the identity exists in Entra ID.
 
> A *system assigned* identity lives and dies with the VM. A *user assigned* identity is a standalone resource that can be shared across multiple services.
 
**Part B: grant read access to the vault**
 
1. Key Vault → **Access control (IAM)** → **+ Add** → **Add role assignment**.
2. Role: **Key Vault Secrets User** → Next.
3. Members: Assign access to **Managed identity** → **+ Select members** → Managed identity: **Virtual machine** → select `vm-web-01` → **Select**.
4. **Review + assign** twice.
 
**Verify:** On the **Role assignments** tab, `vm-web-01` shows role **Key Vault Secrets User** with type **Virtual machine**.
 
### Phase 6: Validate with Azure Monitor
 
1. Open the **database** `sqldb-app` (the page subtitle reads *SQL database*, not *SQL server*).
2. **Monitoring** → **Metrics**.
3. Metric: **DTU percentage**, Aggregation: **Max**. If the database ended up on the serverless free tier, use **CPU percentage** instead.
 
A visible line, even near zero, confirms the database is online and emitting telemetry. As a rule of thumb, sustained values above 80% signal it is time to scale up.
 
### Phase 7: Prove the VM can read the secret
 
The original lab sets up access but never uses it. This phase closes the loop from inside `vm-web-01`.
 
```bash
# From your laptop: SSH to the web server
ssh -i key-lab02.pem azureuser@<web-public-ip>
 
# On vm-web-01
sudo apt-get update && sudo apt-get install -y jq
 
KV_NAME="kv-lab03-<yourname>"
 
# 1. Get an access token for Key Vault from the Instance Metadata Service
TOKEN=$(curl -s -H "Metadata: true" \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://vault.azure.net" \
  | jq -r .access_token)
 
# 2. Read the secret into a variable (never echo it to the terminal)
SQL_PWD=$(curl -s -H "Authorization: Bearer $TOKEN" \
  "https://${KV_NAME}.vault.azure.net/secrets/SqlAdminPassword?api-version=7.4" \
  | jq -r .value)
 
# 3. Confirm retrieval without printing the value
[ -n "$SQL_PWD" ] && [ "$SQL_PWD" != "null" ] && echo "Secret retrieved: ${#SQL_PWD} characters"
 
# 4. Confirm the database endpoint is reachable
nc -vz sql-server-<yourname>.database.windows.net 1433
 
unset SQL_PWD TOKEN
```
 
Expected output: `Secret retrieved: NN characters` and `Connection to ... 1433 port [tcp/ms-sql-s] succeeded!`
 
---
 
## Deployment: Azure CLI
 
The full build as a repeatable script. It applies two improvements over the portal path: the operator gets the narrower **Key Vault Secrets Officer** role, and the VM's read access is scoped to the single secret instead of the whole vault. Run it from a machine signed in with `az login`.
 
```bash
#!/usr/bin/env bash
set -euo pipefail
 
NAME="<yourname>"
LOCATION="eastus"
RG2="rg-lab02-${NAME}"
RG3="rg-lab03-${NAME}"
SQL_SERVER="sql-server-${NAME}"
KV="kv-lab03-${NAME}"
MY_IP="$(curl -s https://api.ipify.org)"
 
# Phase 1: Decommission vm-db-01 (also removes its OS disk and NIC)
az vm update -g "$RG2" -n vm-db-01 \
  --set storageProfile.osDisk.deleteOption=Delete \
        networkProfile.networkInterfaces[0].deleteOption=Delete
az vm delete -g "$RG2" -n vm-db-01 --yes
 
# Phase 2: SQL server and Basic tier database
az group create -n "$RG3" -l "$LOCATION"
 
SQL_PWD="$(openssl rand -base64 24)Aa1!"   # random, meets complexity rules
 
az sql server create -g "$RG3" -n "$SQL_SERVER" -l "$LOCATION" \
  --admin-user sqladmin --admin-password "$SQL_PWD" \
  --minimal-tls-version 1.2 --output none
 
az sql db create -g "$RG3" -s "$SQL_SERVER" -n sqldb-app \
  --edition Basic --backup-storage-redundancy Local --output none
 
az sql server firewall-rule create -g "$RG3" -s "$SQL_SERVER" \
  -n AllowAdminIP --start-ip-address "$MY_IP" --end-ip-address "$MY_IP"
 
# Lab equivalent of "Allow Azure services" (see finding 1 for the hardened option)
az sql server firewall-rule create -g "$RG3" -s "$SQL_SERVER" \
  -n AllowAllWindowsAzureIps --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0
 
# Phase 3: Key Vault with RBAC
az keyvault create -g "$RG3" -n "$KV" -l "$LOCATION" \
  --sku standard --enable-rbac-authorization true --retention-days 90
 
KV_ID="$(az keyvault show -n "$KV" --query id -o tsv)"
ME="$(az ad signed-in-user show --query id -o tsv)"
 
az role assignment create --assignee-object-id "$ME" --assignee-principal-type User \
  --role "Key Vault Secrets Officer" --scope "$KV_ID" --output none
 
echo "Waiting for role assignment to propagate..."
sleep 90
 
# Phase 4: Store the password, then drop it from this shell
az keyvault secret set --vault-name "$KV" -n SqlAdminPassword \
  --value "$SQL_PWD" --output none
unset SQL_PWD
 
# Phase 5: Managed identity with read access to this one secret
VM_PRINCIPAL="$(az vm identity assign -g "$RG2" -n vm-web-01 \
  --query systemAssignedIdentity -o tsv)"
 
az role assignment create --assignee-object-id "$VM_PRINCIPAL" \
  --assignee-principal-type ServicePrincipal \
  --role "Key Vault Secrets User" \
  --scope "${KV_ID}/secrets/SqlAdminPassword" --output none
 
# Phase 6: Pull recent DTU metrics
DB_ID="$(az sql db show -g "$RG3" -s "$SQL_SERVER" -n sqldb-app --query id -o tsv)"
az monitor metrics list --resource "$DB_ID" \
  --metric dtu_consumption_percent --aggregation Maximum --interval PT5M -o table
```
 
> **Note:** The generated password never appears on screen and is removed from the shell after it is stored. If you ever need it, read it from Key Vault.
 
---
 
## Validation
 
| # | Test | How | Expected result |
|---|---|---|---|
| 1 | Old VM removed | Portal or `az vm list -g rg-lab02-<yourname> -o table` | Only `vm-web-01` listed |
| 2 | Database online | `sqldb-app` overview | Status **Online**, tier **Basic** |
| 3 | Secret stored | Key Vault → Secrets | `SqlAdminPassword` **Enabled** |
| 4 | Identity exists | `vm-web-01` → Identity | Object (principal) ID present |
| 5 | Least privilege role | Key Vault → IAM → Role assignments | `vm-web-01` has **Key Vault Secrets User** only |
| 6 | VM can read the secret | Phase 7 script | `Secret retrieved: NN characters` |
| 7 | VM can reach SQL | `nc -vz <server>.database.windows.net 1433` | `succeeded` |
| 8 | Unauthenticated access denied | `curl -s -o /dev/null -w "%{http_code}" "https://kv-lab03-<yourname>.vault.azure.net/secrets/SqlAdminPassword?api-version=7.4"` from your laptop | `401` |
| 9 | Monitoring live | Database → Metrics → DTU percentage | Chart renders with a line |
 
---
 
## Security Review
 
I reviewed the lab design as I would a production change request.
 
| # | Finding | Risk | Fix |
|---|---|---|---|
| 1 | "Allow Azure services and resources to access this server" is enabled | **High.** This rule (`0.0.0.0`) admits traffic from *any* Azure IP, including VMs in other customers' subscriptions. Only the password stands between them and the database. | Turn it off. Enable a `Microsoft.Sql` service endpoint on `snet-web` and add a VNet rule on the SQL server, or use a private endpoint. |
| 2 | The application authenticates as `sqladmin`, the server admin | **High.** A compromise of the web server yields full control of every database on the server. | Create a contained database user with only `db_datareader` and `db_datawriter` for the app. Keep the admin login for break glass use only. |
| 3 | SQL authentication still relies on a password | **Medium.** Key Vault protects the password at rest, but it still exists and can leak once it is retrieved. | Go passwordless: enable Microsoft Entra authentication and grant the VM's managed identity a database user directly (`CREATE USER [vm-web-01] FROM EXTERNAL PROVIDER`). Then remove the secret entirely. |
| 4 | Operator is granted Key Vault Administrator | **Low.** Broader than needed to manage secrets. | Use **Key Vault Secrets Officer** (applied in the CLI path). |
| 5 | VM role is scoped to the whole vault | **Low.** Any secret added later becomes readable by the VM. | Scope the role assignment to the individual secret (applied in the CLI path). |
| 6 | Key Vault and SQL accept traffic from all public networks | **Medium.** Endpoints are discoverable and exposed to credential stuffing. | Restrict to selected networks or private endpoints. |
| 7 | No audit logging | **Medium.** There is no record of who read the secret or who logged in to SQL. | Send Key Vault `AuditEvent` logs and SQL auditing to a Log Analytics workspace. |
| 8 | Secret has no expiration date; purge protection is disabled | **Low** for a lab. | In production, set expiration dates with a rotation process and enable purge protection. |
| 9 | Defender for SQL not enabled | **Low** for a lab. | Enable it in production for vulnerability assessment and threat detection. |
 
> **Errata in the original lab document:** the completion checklist says to create a "Key Vault access policy with Get and List permissions." This lab uses the **Azure RBAC** permission model, so access policies do not apply. The correct check is the **Key Vault Secrets User** role assignment from Phase 5.
 
---
 
## Troubleshooting
 
| Symptom | Cause | Fix |
|---|---|---|
| SQL server creation fails: name taken | Server names are globally unique | Add digits, for example `sql-server-jcharles1990` |
| Database deployed on Free, General Purpose, Serverless tier | Free offer was not removed before creation | Keep it and use **CPU percentage** in Phase 6. Do **not** switch to a vCore tier from Compute + storage; some options cost $400+ a month. |
| Database created with the wrong name | Name field not cleared | Databases cannot be renamed. Delete it and create `sqldb-app` on the **existing** server |
| "The operation is not allowed by RBAC" on the Secrets page | Your account has no data plane role | Assign yourself Key Vault Administrator (or Secrets Officer) and wait 1 to 2 minutes |
| `vm-web-01` missing from the managed identity picker | Identity not saved or not yet propagated | Confirm the Object ID exists on the VM's Identity page, wait 60 seconds, retry |
| Phase 7 returns `403 Forbidden` | VM role assignment missing or still propagating | Check IAM on the vault, wait a few minutes |
| Phase 7 token request hangs | Request is not reaching IMDS | IMDS only works from inside the VM; confirm you ran it over SSH on `vm-web-01` |
| `Client with IP address ... is not allowed to access the server` | Your public IP changed | SQL server → Networking → add your current client IP |
| `VaultAlreadyExists` when rerunning the lab | The deleted vault is still in soft delete | Purge it (see [Cleanup](#cleanup)) or choose a new name |
| Metrics chart is empty | New databases take a few minutes to emit metrics | Wait 5 minutes and refresh |
 
---
 
## Cleanup
 
**Delete the Lab 03 resource group** (SQL server, database, and Key Vault):
 
```bash
az group delete --name "rg-lab03-<yourname>" --yes
```
 
**Purge the soft deleted vault** so the name can be reused. This step is permanent and cannot be undone:
 
```bash
az keyvault purge --name "kv-lab03-<yourname>"
```
 
**Lab 02 resources:** `vm-web-01` keeps billing while it runs. If you are not continuing to Lab 04, delete `rg-lab02-<yourname>` too. Check the Lab 04 prerequisites first.
 
> **Warning:** Resource group deletion cannot be undone.
 
## Cost
 
| Resource | Estimated cost |
|---|---|
| Azure SQL Database, Basic (5 DTU) | About $4.99 a month, billed hourly (pennies for a lab session) |
| Key Vault, Standard | Per operation; a lab uses a few cents at most |
| Managed identity, RBAC, Azure Monitor platform metrics | No charge |
| `vm-web-01` (Lab 02) | Continues to bill while running |
| Avoided: Defender for SQL | About $15 per server per month |
| Avoided: Hyperscale (Production default) | $320+ a month |
 
---
 
## Key Concepts
 
| Term | Definition |
|---|---|
| IaaS | You manage the VM, OS, and everything installed on it |
| PaaS | The provider manages the platform; you manage data and configuration |
| Logical SQL server | A management container for admin login, firewall rules, and databases |
| DTU | Database Transaction Unit: a bundled measure of CPU, memory, and I/O |
| Key Vault | A managed store for secrets, keys, and certificates |
| Managed identity | An Entra ID identity attached to an Azure resource, with no credential to manage |
| IMDS | Instance Metadata Service at `169.254.169.254`, which issues tokens to a VM's managed identity |
| RBAC role assignment | A *who* (identity) + *what* (role) + *where* (scope) |
| Least privilege | Granting only the minimum access needed for the task |
| Soft delete / purge protection | Recovery window for deleted vaults, and a lock that prevents early permanent deletion |
 
## Lessons Learned
 
* **PaaS shifts responsibility, not accountability.** Microsoft patches and backs up the database, but firewall rules, identities, and roles are still mine to get right.
* **Moving a password into a vault is step one, not the finish line.** The strongest design removes the password entirely with managed identity authentication to SQL.
* **"Allow Azure services" is broader than its name suggests.** It trusts all of Azure, not just my subscription.
* **RBAC on Key Vault denies by default,** even to the person who created the vault. Separating the operator role from the workload role is least privilege in practice.
* **Configuring access is not the same as proving it works.** Phase 7 confirms the VM can actually retrieve the secret.
* **Portal defaults can be expensive.** The Production workload setting and the free offer banner both steer you toward tiers this lab does not need.
 
## Next Steps
 
* Switch the SQL server to Microsoft Entra only authentication and connect from the VM with its managed identity (no password)
* Replace the "Allow Azure services" rule with a service endpoint or private endpoint
* Send Key Vault and SQL audit logs to Log Analytics and write a KQL query for secret access events
* Add an Azure Monitor alert when DTU percentage stays above 80% for 10 minutes
* Rebuild Labs 02 and 03 in Terraform
 
---
 
## References
 
* [What is Azure SQL Database?](https://learn.microsoft.com/azure/azure-sql/database/sql-database-paas-overview)
* [Azure SQL network access controls](https://learn.microsoft.com/azure/azure-sql/database/network-access-controls-overview)
* [Azure Key Vault RBAC guide](https://learn.microsoft.com/azure/key-vault/general/rbac-guide)
* [Key Vault soft delete overview](https://learn.microsoft.com/azure/key-vault/general/soft-delete-overview)
* [Managed identities for Azure resources](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)
* [Use a VM managed identity to get an access token](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/how-to-use-vm-token)
* [Microsoft Entra authentication for Azure SQL](https://learn.microsoft.com/azure/azure-sql/database/authentication-aad-overview)
 