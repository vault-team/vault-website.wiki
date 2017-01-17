# Tenant MPPDB driven design(TMDD)
Tenant MPPDB driven design is adopted in Vault. Tenant MPPDB is a layer located between the tenant layer and parallel database instance layer. It allows each tenant to create multiple parallel database instances in response to the request of creating parallel database instances with different node quantity and flavor. Tenant MPPDB driven design ensures that Tenant MPPDB will be consolidated with a low active Tenant MPPDB ratio.

## Design overview
 * Tenant MPPDBs on Tenant MPPDB layer will be consolidated into different Tenant MPPDB groups according to their requested node quantity, flavor and Tenant MPPDB activity log. Each Tenant MPPDB group will be assigned to a cluster and a cluster is a group of parallel database instances.

 * From OpenStack user's point of view, OpenStack user is exposed to the tenant layer and parallel database instance layer but Tenant MPPDB layer is invisible to OpenStack user
  * OpenStack user creates tenant and parallel database instance as if executing on the tenant layer and parallel database instance layer
 * From OpenStack developer's point of view, OpenStack user creates tenant and parallel database instance on the tenant layer and Tenant MPPDB layer respectively
  * Tenants create a parallel database instance with a new Tenant MPPDB. Tenant MPPDB manages the newly created parallel database instance, so multiple parallel database instances can be created by each tenant. Vault carries out the periodic Tenant MPPDB consolidation on Tenant MPPDB layer without the OpenStack user's knowledge about Tenant MPPDB layer.

 * The replication factor defined by the service provider which determines the total number of parallel database instances in the cluster. The replication of the parallel database instance ensures high availability and load balancing

## Query routing
 * Multiple parallel database instances in the same cluster are available for query routing, so the replication of the parallel database instance ensures load balancing
 * Query Router routes the query to the parallel database instance(s) in which Tenant MPPDB is assigned to. To balance the workload of the parallel database instances in the cluster, Query Router routes the query to the parallel database instance with the lowest workload by counting the number of queries running in each of the parallel database instances in the cluster
 * The parallel database instances in the cluster should keep the data consistent, the result set select from any available parallel database instance in the same cluster should be the same. Therefore, the Query Router will route the SQL Select statement to one of the available parallel database instances in the cluster to obtain the result set
 * To remain the data consistency of the parallel database instances in the cluster, the SQL non-Select statement should be routed to all parallel database instances in the same cluster for modifying the database with the same course of actions. Therefore, the Query Router will identify the SQL statement category to decide the routing method

## SLA guarantee
 * TMDD ensures the performance SLA guarantee that the maximum number of concurrent active Tenant MPPDB should not exceed the replication factor all the time, it ensures that each active Tenant MPPDB in the same group can use the database exclusively in the majority of time
 * Before the next regular consolidation period, the vault-monitor will examine and re-consolidate the consolidated groups which violate the SLA guarantee, so the SLA guarantee of Tenant MPPDBs in the group could be recovered
 * In each consolidation period, the vault-master executes the deployment plan to consolidate Tenant MPPDB into Tenant MPPDB group including the consolidated Tenant MPPDB and the unconsolidated Tenant MPPDB, so the SLA guarantee of each Tenant MPPDB could also be met after consolidation