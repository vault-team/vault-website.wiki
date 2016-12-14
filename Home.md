# Vault Wiki
* Vault is an open-source implementation of parallel database as a service
* Vault adopts the shared-process approach for the purpose of sharing of database installation and process among tenants
* Vault guarantees the performance SLA to ensure that all tenants can obtain the query results as if they are executing their queries on dedicated machines


It achieves a lower total cost of ownership by consolidating thousands of MPPDB tenants on to a shared hardware infrastructure, with a performance SLA that guarantees the tenants can obtain the query results as if they are executing their queries on dedicated machines.
[//]: # (* [Introduction](https://github.com/vault-team/vault-website/wiki))
* Service Provider:
    * [Prerequisite](https://github.com/vault-team/vault-website/wiki/Service-Provider#prerequisite)
    * [Query Router Configuration](https://github.com/vault-team/vault-website/wiki/Service-Provider#query-router-configuration)
    * [Deployment Master Configuration](https://github.com/vault-team/vault-website/wiki/Service-Provider#deployment-master-configuration)
    * [Dashboard Configuration](https://github.com/vault-team/vault-website/wiki/Service-Provider#dashboard-configuration)
    * [Vault dashboard - Vault Admin tab](https://github.com/vault-team/vault-website/wiki/Service-Provider#vault-dashboard---vault-admin-tab)
    * [How can Tenant use Vault system?](https://github.com/vault-team/vault-website/wiki/Service-Provider#how-can-tenant-use-vault-system)
    * [Vault dashboard - Vault tab](https://github.com/vault-team/vault-website/wiki/Service-Provider#vault-dashboard---vault-tab)
    * [Query Execution](https://github.com/vault-team/vault-website/wiki/Service-Provider#query-execution)
    * [TroubleShooting](https://github.com/vault-team/vault-website/wiki/Service-Provider#troubleshooting)
* Developer:
    * [Introduction](https://github.com/vault-team/vault-website/wiki/Developer#introduction)
    * [Tenant MPPDB Driven Design](https://github.com/vault-team/vault-website/wiki/Developer#tenant-mppdb-driven-design)
    * [Vault Architecture](https://github.com/vault-team/vault-website/wiki/Developer#vault-architecture)
    * [Migration Model](https://github.com/vault-team/vault-website/wiki/Developer#migration-model)