# Vault Wiki
Vault is an open-source implementation of parallel database as a service and adopts the shared-process approach for the purpose of sharing of database installation and process among tenants. It guarantees the performance SLA to ensure that all tenants can obtain the query results as if they are executing their queries on dedicated machines.

Shared-process multi-tenancy model (i.e. sharing the same database process among tenants) is adopted in Vault, so tenants are grouped to share the same database process. The formation of tenant groups depends on tenants' node size (i.e. requesting the same number of nodes), tenants with the same node size will be grouped into the same tenant group. The second consideration of tenant grouping is to ensure a low active tenant ration within each tenant group. the teantns' activities is analysed and put a tenant into a tenant group that minimise the increae in the maximum number of active tenants of that tenant group.

The over-active tenants, tenants in tenant-groups with de-registered tenants and new tenants will get re-consolidated in the next re-consolidation.

When it detects the RT-TTP of a tenant group has dropped below the performance SLA guarantee, consolidation will be performed to ensure tenants can meet their SLA. The consolidation process involves a series of migration actions.

[//]: # (* [Introduction](https://github.com/vault-team/vault-website/wiki))
* Service provider:
    * [What services can you provide for tenants?](https://github.com/vault-team/vault-website/wiki/What-services-can-you-provide-for-tenants%3F)
    * [Quick installation guide](https://github.com/vault-team/vault-website/wiki/Quick-installation-guide)
    * [How a service provider manages Vault?](https://github.com/vault-team/vault-website/wiki/How-a-service-provider-manages-Vault%3F)
    * [How a tenant uses Vault?](https://github.com/vault-team/vault-website/wiki/How-a-tenant-uses-Vault%3F)
    
* Developer:
    * [System architecture](https://github.com/vault-team/vault-website/wiki/System-architecture)
    * Deployment Master:
        * [Tenant-PDB-driven-design(TPDD)](https://github.com/vault-team/vault-website/wiki/Tenant-PDB-driven-design(TPDD))
        * [Vault migration model](https://github.com/vault-team/vault-website/wiki/Vault-migration-model)
        * [Vault API extensions](https://github.com/vault-team/vault-website/wiki/Vault-API-extensions)
    * Query Router:
        * [Vault driver design](https://github.com/vault-team/vault-website/wiki/Vault-driver-design)
        * [Routing rule model](https://github.com/vault-team/vault-website/wiki/Routing-rule-model)
        * [Rewrite rule model] (https://github.com/vault-team/vault-website/wiki/Rewrite-rule-model)