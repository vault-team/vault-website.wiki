# Abstract
Vault is an open-source system that provides MPPDB as a Service. It achieves a lower total cost of ownership by consolidating thousands of MPPDB tenants on to a shared hardware infrastructure, with a performance SLA that guarantees the tenants can obtain the query results as if they are executing their queries on dedicated machines. This guide shows Vault service user how to create and manage resources in OpenStack cloud using the Vault system.

# Vault Architecture
Vault project consists of three main components:
 1. Query Router: Every tenant group may has more than one parallel database in cluster. Query router routes the tenants’ query to the available MPPDB instance in order to balance the workload of the MPPDB instances.
 2. Deployment Master: The deployment master takes the responsibility for allocating the tenants to the MPPDB instances. Consolidation process will be executed periodically since some new tenants or some existing tenants who lead to SLA guarantee violation are also necessary to consolidate.
 3. Dashboard: Implementation of OpenStack's Dashboard which provides a web-based user interface to Vault services.

They interact with each other as illustrated in the following diagram:

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_architecture.png" width="436" height="415">

