# Vault Wiki
Vault is an open-source implementation of parallel database as a service.  Its technology is based on a SIGMOD'13 paper [Parallel Analytics as a Service](http://dl.acm.org/citation.cfm?doid=2463676.2463714).

Vault achieves very low Total-Cost-of-Ownership (TCO) by operating under the shared-process model.  Specifically, under Vault, tenants not only share the physical machines, but also the parallel database license and the same database process (instance).  Vault implements various techniques to achieve _soft isolation_ among tenants, so that tenants obtain query performance guarantees even under that low-level of sharing.  That is in contrast with the sole use of virtual machine to achieve _hard isolation_ among tenants, which has a higher degree of redundancies (e.g., copies of database installations) among tenants.


In Vault, a tenant may request more than one parallel database(PDB), each of the PDBs belongs to a specific PDB-Tenant. PDB-Tenant is a logical tenant that has the authority to hold a parallel database instance. A tenant can be divided to several PDB-Tenants logically, so a tenant can actually own several parallel database instances. One thing to note here is that a parallel database instance can be owned by different PDB-Tenant. Vault adopts PDB-Tenant driven design to devise a deployment plan (determines how PDB-Tenants are deployed on machine nodes) that let each active PDB-Tenant exclusively use a parallel database instance. PDB-Tenant driven design consists of three core parts: (1) a cluster design that carefully arranges the nodes in the whole cluster into groups and creates a parallel database instance on each group of nodes firstly; (2) a PDB-Tenant placement that can assign each PDB-Tenant to several replicated parallel database instances (for high availability service through replication) within a cluster; (3) a query routing algorithm that routes a query to the proper parallel database instance containing that PDB-Tenant's data at run-time.

PDB-Tenants can be divided up into different PDB-Tenant groups, and the PDB-Tenants within the same PDB-Tenant group share the same database operations. The formation of PDB-Tenant group involves two considerations. First, PDB-Tenants' parallel database instances with the same number of nodes will be the potential candidates for grouping into the same PDB-Tenant group. The second consideration of PDB-Tenant grouping is to ensure a low active PDB-Tenant ratio (time percentage of the maximum number of active PDB-Tenants) within each PDB-Tenant group. The details of these two considerations can refer to the paper "Parallel Analytics as a Service".

The execution of consolidation ensures the service level agreements (SLA) for PDB-Tenants are met. Consolidation process will be executed when the performance SLA guarantee of PDB-Tenant groups is violated. Therefore, the over-active PDB-Tenants, new PDB-Tenants and de-registered PDB-Tenants will get (re)-consolidated in the (re)-consolidation cycle. A consolidation process is composed of a series of deployment actions, database replication actions and database transfer actions. Deployment action deploys the PDB-Tenants onto parallel database instances following the deployment plan. Database replication action replicates the parallel database instance into replicas in the cluster to ensure high availability and load balancing. Database transfer action shifts a PDB-Tenant's data to other parallel database instances to ensure the SLA guarantee for that PDB-Tenant is met.

[//]: # (* [Introduction](https://github.com/vault-team/vault-website/wiki))
* Service provider:
    * [What services can you provide for tenants?](https://github.com/vault-team/vault-website/wiki/What-services-can-you-provide-for-tenants%3F)
    * [Quick installation guide](https://github.com/vault-team/vault-website/wiki/Quick-installation-guide)
    * [How a service provider manages Vault?](https://github.com/vault-team/vault-website/wiki/How-a-service-provider-manages-Vault%3F)
    * [How a tenant uses Vault?](https://github.com/vault-team/vault-website/wiki/How-a-tenant-uses-Vault%3F)
    
* Developer:
    * [System architecture](https://github.com/vault-team/vault-website/wiki/System-architecture)
    * [Vault API extensions](https://github.com/vault-team/vault-website/wiki/Vault-API-extensions)
    * [Vault's JDBC driver design](https://github.com/vault-team/vault-website/wiki/Vault's-JDBC-driver-design)
    * [Job scheduling rule](https://github.com/vault-team/vault-website/wiki/Job-scheduling-rule)
    * [Query routing rule](https://github.com/vault-team/vault-website/wiki/Query-routing-rule)
    * [Query rewrite rule] (https://github.com/vault-team/vault-website/wiki/Query-rewrite-rule)