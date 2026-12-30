# LAB 03: Modernize to PaaS & Secure Secrets

**Goal:** replace a self-managed database server with a managed Azure SQL database, and keep its password out of the code.

**Built with:** Azure portal, Azure SQL Database, Key Vault, managed identity and Azure Monitor

## Video walkthrough

Watch the video walkthrough [here](ADD-LOOM-LINK).

## Why it matters

- **Less time managing servers.** Running your own database server means patching it, backing it up and fixing it. With platform as a service (PaaS), Microsoft does that, so the team can focus on the data and the customer.
- **Less risk of a breach.** If an ecommerce site keeps its database password in the code and that code leaks, customer data is at risk. Here the password lives in a vault, and only approved identities can read it.

## Key services

| Service | What it is | Why I used it |
| --- | --- | --- |
| Azure SQL Database | A managed database (platform as a service) | Microsoft handles the hardware, updates and backups |
| Azure Key Vault | A secure store for passwords, keys and certificates | Keeps the password out of the code |
| Managed identity | An identity Azure gives to a resource | The web server proves who it is, with no password to leak |
| Azure RBAC | Roles that decide what an identity can do | The web server can read secrets and nothing else |
| Azure Monitor | Metrics and logs from Azure resources | Shows how busy the database is |

## What I built

| Resource | Name | Purpose |
| --- | --- | --- |
| Resource group | `rg-lab03-jrugge` | Holds the database and the vault |
| SQL server | `sql-server-jrugge` | Holds the admin login and firewall rules |
| SQL database | `sqldb-app` | The managed database, Basic tier |
| Key Vault | `kv-lab03-jrugge` | Stores the database password |
| Secret | `SqlAdminPassword` | The password itself |
| Managed identity | `vm-web-01` (system-assigned) | Identifies the web server to Key Vault |
| Role assignment | Key Vault Secrets User | Gives the web server read-only access to secrets |

The web server, `vm-web-01`, comes from [Lab 02](https://github.com/jrrugge/lab02-secure-2-tier-web-application). Its old database server, `vm-db-01`, is gone.

## Architecture

![The web server vm-web-01 uses its managed identity to ask Key Vault for the database password. Key Vault returns it, and the web server can then sign in to Azure SQL Database. Azure Monitor collects metrics from the database.](images/architecture.png)

**Key decision:** the web server has the **Key Vault Secrets User** role, not Administrator. If someone broke into it, they could not change or delete anything in the vault.

*The dashed line is the sign-in this design allows. The lab sets up the access, but no application is installed to use it.*

## Build it

1. **Create the database.** In `rg-lab03-jrugge` (East US), create `sqldb-app` on a new server, `sql-server-jrugge`, using SQL authentication and the **Basic** tier.
   *Why: there is no server to patch or back up.*

2. **Create the vault.** Create `kv-lab03-jrugge` with Azure RBAC as the permission model, then give yourself **Key Vault Administrator**.
   *Why: nobody can open the vault by default, including the person who created it.*

3. **Store the secret.** Add the database password as `SqlAdminPassword`.
   *Why: the password is kept in one controlled place.*

4. **Give the web server access.** Turn on the system-assigned identity for `vm-web-01`, then give it **Key Vault Secrets User** on the vault.
   *Why: the identity says who the server is. The role says what it can do.*

5. **Check the monitoring.** Open **Metrics** on `sqldb-app` and chart **DTU percentage** (Max).
   *Why: it shows how much of the database's capacity is in use.*

## Prove it works

**The password is stored in Key Vault:**

![Key Vault secrets list showing SqlAdminPassword with status Enabled](images/secret.png)

**The web server can read secrets and nothing else:**

![Key Vault role assignments showing vm-web-01 with the Key Vault Secrets User role](images/role.png)

**The database is live and reporting metrics:**

![Azure Monitor chart of DTU percentage for sqldb-app](images/metrics.png)

## Clean up

Delete `rg-lab03-jrugge` and `rg-lab02-jr2tierwebapp`. Left running, the lab costs about $20 a month. Key Vault keeps a deleted vault's name reserved for up to 90 days unless you purge it.

---

## In the real world

| In this lab | In production | Approx. cost a month |
| --- | --- | --- |
| Basic database | General Purpose database with 2 vCores | $370 |
| Database and vault on public endpoints | Private endpoints, with public access turned off | $15 |
| A password in Key Vault | Sign in with the managed identity, so there is no password. If one is needed, rotate it automatically | Free |
| No threat detection | Microsoft Defender for SQL | $15 |
| Checking a chart by hand | Alerts when the database gets busy | Under $1 |
| Built by hand | Terraform and a pipeline with approvals | Free tools |
| **Total** | | **About $400** |

*Estimates in US dollars for East US, checked December 2026. They cover the database and vault only, before storage, traffic and extra backups. Check current prices in the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/).*

---

*Based on "Lab 03: Modernizing to PaaS & Securing Secrets".*
