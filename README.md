# LAB 03: Modernize to PaaS & Secure Secrets

**Goal:** replace a self-managed database server with a managed Azure SQL database, and keep its password out of the code.

**Time:** 60 minutes | **Cost:** about $0.03 an hour | **Built with:** Azure portal, Azure SQL Database, Key Vault, managed identity, Azure Monitor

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
| Azure RBAC | Roles that decide what an identity can do | Limits the web server to reading secrets |
| Azure Monitor | Metrics and logs from Azure resources | Shows how busy the database is |

## Architecture

![The web server vm-web-01 uses its managed identity to ask Key Vault for the database password. Key Vault returns it, and the web server can then sign in to Azure SQL Database. Azure Monitor collects metrics from the database.](images/architecture.png)

**Security decisions**

- **No password in the code.** It is stored once, in Key Vault.
- **No password for the server.** It proves who it is with a managed identity, so there is nothing to leak.
- **Least privilege.** It can read secrets, but not change or delete them, even if someone broke into it.

*Dashed line: the sign-in this design allows. No application is installed in this lab.*

## Build it

1. **Create the database.** Azure SQL Database on the **Basic** tier, with SQL authentication.
   *Why: there is no server to patch or back up.*

2. **Create the vault.** Azure RBAC controls access, so I gave myself **Key Vault Administrator** first.
   *Why: nobody can read secrets by default, not even the vault's creator.*

3. **Store the password.** Add the database password to the vault.
   *Why: it is kept in one controlled place.*

4. **Give the web server access.** Turn on its managed identity, then give it **Key Vault Secrets User** on the vault.
   *Why: the identity says who the server is. The role says what it can do.*

5. **Check the monitoring.** Chart **DTU percentage** (Max) for the database.
   *Why: it shows how much of the database's capacity is in use.*

**What I built** (East US)

| Resource | Name |
| --- | --- |
| Resource group | `rg-lab03-jrugge` |
| SQL server | `sql-server-jrugge` |
| SQL database | `sqldb-app` |
| Key Vault | `kv-lab03-jrugge` |
| Web server, from [Lab 02](https://github.com/jrrugge/lab02-secure-2-tier-web-application) | `vm-web-01` |

## Prove it works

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
| A password in Key Vault | Sign in with the managed identity, so there is no password | Free |
| No threat detection | Microsoft Defender for SQL | $15 |
| Checking a chart by hand | Alerts when the database gets busy | Under $1 |
| Built by hand | Terraform and a pipeline with approvals | Free tools |
| **Total** | | **About $400** |

*Estimates in US dollars for East US, checked December 2026. They cover the database and vault only, before storage, traffic and extra backups. Check current prices in the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/).*

---

*Based on "Lab 03: Modernizing to PaaS & Securing Secrets".*
