# Vault Wiki
Vault is an open-source project which provides parallel database as a service and adopts the shared-process approach for the purpose of sharing of database installation and operation among tenants. It guarantees the performance SLA to ensure that all tenants can obtain the query results as if they are executing their queries on dedicated machines.

In Vault, a tenant may request more than one parallel database(PDB), each of the PDBs belongs to a specific Tenant PDB. Tenant PDB is a logical tenant that has the authority to hold a parallel database instance. A tenant can be divided to several tenant PDBs logically, so a tenant can actually owns several parallel database instances. One thing to note here is that a parallel database instance can be owned by different tenants, because this instance was assigned to different Tenant PDBs. Vault adopts Tenant PDB driven design to devise a deployment plan (determines how Tenant PDBs are deployed on machine nodes) that let each active Tenant PDB exclusively use a parallel database instance. Tenant PDB driven design consists of three core parts: (1) a cluster design that carefully arranges the nodes in the cluster into groups and creates a parallel database instance for each group of nodes; (2) a Tenant PDB placement that can assign each Tenant PDB to several replicated parallel database instances (for high availability service through replication); (3) a query routing algorithm that routes a query to the proper parallel database instance containing that Tenant PDB's data at run-time.

Tenant PDBs are divided up into different Tenant PDB groups, and the Tenant PDBs within the same Tenant PDB group share the same database operations. The formation of Tenant PDB group involves two considerations. First, Tenant PDBs' parallel database instances with the same number of nodes will be the potential candidates for grouping into the same Tenant PDB group. The second consideration of Tenant PDB grouping is to ensure a low active Tenant PDB ratio (time percentage of the maximum number of active Tenant PDBs) within each Tenant PDB group. The details of these two considerations can refer to the paper "Parallel Analytics as a Service".

The execution of consolidation ensures the service level agreements (SLA) for Tenant PDBs are met. Consolidation process will be executed when the performance SLA guarantee of Tenant PDB groups is violated. Therefore, the over-active Tenant PDBs, new Tenant PDBs and Tenant PDBs in Tenant PDB groups with de-registered Tenant PDBs will get (re)-consolidated in the (re)-consolidation cycle. A consolidation process is composed of a series of migration actions (consolidation-processing action), database replication and database transfer operations. Database replication replicates the parallel database instance into replicas in the cluster to ensure high availability and load balancing. Database transfer shifts a Tenant PDB's data to other parallel database instances to ensure the SLA guarantee for that Tenant PDB is met. One thing to note here is that, the order of the migration actions is dependent that may lead to action conflict and destroy the data consistency of parallel database instances.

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