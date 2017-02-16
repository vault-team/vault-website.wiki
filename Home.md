# Vault Wiki
Vault is an open-source implementation of parallel database as a service and adopts the shared-process approach for the purpose of sharing of database installation and process among tenants. It guarantees the performance SLA to ensure that all tenants can obtain the query results as if they are executing their queries on dedicated machines.

Vault adopts Tenant PDB (a tenant have already created a particular parallel database instances) driven design to devise a deployment plan that let each active Tenant PDB exclusively use parallel database instance.  Tenant PDB driven design consists of three parts that includes (1) a cluster design that carefully arranges the nodes in the cluster into groups and creates a parallel database instance for each group of nodes, (2) a Tenant PDB placement that assigns each Tenant PDB to several parallel database instances and (3) a query routing algorithm that routes a Tenant PDB's query to the proper parallel database instance containing that Tenant PDB's data at run-time.

Shared-process multi-tenancy model (i.e. sharing the same database process among tenants) is adopted in Vault. Tenants are divided up into different tenant groups, so tenants within the same tenant group share the same database process. The formation of tenant group involves two considerations. First, tenants who request the parallel database instance with the same number of nodes will be the potential candidates for grouping into the same tenant group. The second consideration of tenant grouping is to ensure a low active tenant ratio (time percentage of the maximum number of active tenants) within each tenant group. The details of these two considerations can refer to the paper "Parallel Analytics as a Service".

The execution of consolidation ensures the service level agreements (SLA) for the tenants are met. Consolidation process will be executed when the performance SLA guarantee of tenant groups is violated. Therefore, the over-active tenants, new tenants and tenants in tenant-groups with de-registered tenants will get (re)-consolidated in the (re)-consolidation cycle. 

A consolidation process is composed of a series of migration actions (consolidation-processing action), database replication and database transfer. Database replication replicates the parallel database instance into R (replication factor specified by the service provider for high availability) replicas in the cluster to ensure high availability and load balancing. Database transfer shifts a tenant's data to other parallel database instances to ensure the SLA for the tenant is met.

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