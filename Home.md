# Vault Wiki
Vault is an open-source implementation of parallel database as a service.  

Vault achieves very low Total-Cost-of-Ownership (TCO) by operating under the shared-process model.  Specifically, under Vault, tenants not only share the physical machines, but also the parallel database license and the same database process (instance).  Vault implements various techniques to achieve _soft isolation_ among tenants, so that tenants obtain query performance guarantees (i.e., performance level SLA) even under that low-level of sharing.  That is in contrast with the sole use of virtual machine to achieve _hard isolation_ among tenants, which has a higher degree of redundancies (e.g., copies of database installations) among tenants.

Vault is built on top of [OpenStack](https://www.openstack.org) and supports [Vertica](https://www.vertica.com).  

When operating, Vault has a _tenant activity monitor_ to collect tenant activities.  Periodically, Vault's _deployment advisor_ identifies tenants who workload patterns are complementary to each other (e.g., one is in US time zone, one is in Asia time zone) and arranges them to be the same _tenant group_ and output a _deployment plan_ that achieves minimal operating cost without violating the SLA.  Then the _deployment master_ executes the plan to assign the tenants onto different parallel database instances accordingly.  

Vault keeps multiple database instances for each group to maintain high availability.  When a tenant submits a query, Vault's _query router_ will forward the query to one corresponding parallel database instances for execution.  

More details about Vault's technology could be found here: [Parallel Analytics as a Service](http://dl.acm.org/citation.cfm?doid=2463676.2463714), SIGMOD 2013.


[//]: # (* [Introduction](https://github.com/vault-team/vault-website/wiki))
* Service provider:
    * [What services can you provide for tenants?](https://github.com/vault-team/vault-website/wiki/What-services-can-you-provide-for-tenants%3F)
    * [Quick installation guide](https://github.com/vault-team/vault-website/wiki/Quick-installation-guide)
    * [How a service provider manages Vault?](https://github.com/vault-team/vault-website/wiki/How-a-service-provider-manages-Vault%3F)
    * [How a tenant uses Vault?](https://github.com/vault-team/vault-website/wiki/How-a-tenant-uses-Vault%3F)
    
* Developer:
    * [System architecture](https://github.com/vault-team/vault-website/wiki/System-architecture)
    * [Vault's JDBC driver design](https://github.com/vault-team/vault-website/wiki/Vault's-JDBC-driver-design)
    * [Query routing rules](https://github.com/vault-team/vault-website/wiki/Query-routing-rules)
    * [Query rewrite rules] (https://github.com/vault-team/vault-website/wiki/Query-rewrite-rules)
    * [Job conflict management](https://github.com/vault-team/vault-website/wiki/Jobs-conflict-management)
    * [Vault API extensions](https://github.com/vault-team/vault-website/wiki/Vault-API-extensions)