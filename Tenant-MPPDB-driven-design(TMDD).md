Tenant MPPDB is a layer located between the tenant layer and parallel database instance layer. It allows each tenant to create multiple parallel database instances in response to the request of creating parallel database instances with different node quantity and flavor. The Tenant MPPDB driven design ensures that the Tenant MPPDB will be consolidated with a low active Tenant MPPDB ratio.

# Design overview
 * OpenStack user is exposed to the Tenant layer and parallel database layer but Tenant MPPDB layer is invisible to the OpenStack user. Therefore, OpenStack user can create tenant and parallel database and then Vault will carry out the periodic Tenant MPPDB consolidation without the OpenStack user's knowledge of Tenant MPPDB layer.
 * Tenant MPPDBs on the Tenant MPPDB layer are consolidated into different Tenant MPPDB groups according to their requested node quantity, flavor and Tenant MPPDB activity log. Each Tenant MPPDB group will be assigned to a cluster, the cluster is a group of parallel database instances.

 * The replication factor defined by the service provider which determines the total number of parallel database instances in the cluster. The replication of the parallel database instance ensures high availability and load balancing

# Query routing
 * The replication of the tenant mppdb data ensures load balancing, so multiple parallel database instances in the same cluster are available for query routing
 * Query router routes the query to the parallel database instance(s) in which tenant mppdb is assigned to. To balance the workload of the parallel database instances in the cluster, query router routes the query to the parallel database instance with the lowest workload by counting the number of queries running in each of the parallel database instances in the cluster
 * The parallel database instances in the cluster should be data consistent, the result set select from any available parallel database instance in the same cluster should be the same. Therefore, the query router will route the SQL Select statement to any one of the available parallel database instances in the cluster to obtain the result set
 * To remain the data consistency of the parallel database instances in the cluster, the SQL non-Select statement should be routed to all of the parallel database instances in the same cluster for modifying the database with the same course of actions. Therefore, the query router will identify the SQL statement category to decide the routing method

# SLA guarantee
 * The TMDD ensures the performance SLA guarantee that the maximum number of concurrent active tenant mppdb should not exceed the replication factor all the time, it ensures that each active tenant mppdb in the same group can use the database exclusively in the majority of time
 * In each consolidation period, the vault-master executes the deployment plan to consolidate the tenant mppdb into tenant mppdb group including the consolidated tenant mppdb and the unconsolidated tenant mppdb, so the SLA guarantee of each tenant mppdb could also be met after consolidation
 * Before the next regular consolidation period, the vault-monitor will examine and re-consolidate the consolidated groups which violate the SLA guarantee, so the SLA guarantee of the tenant mppdbs in the group could be recovered