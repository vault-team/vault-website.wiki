Routing rules determine which parallel database instance(s) the query should be routed to. Two query categories can be received from database users which are Select SQL statement and non-Select SQL statement (i.e. Insert SQL statement, Delete SQL statement). Vault's Query Router apply different routing rules to different query categories. 

# Routing rule for Select SQL statement
 * Select SQL statement selects data from the database without database modification
 * Vault keeps multiple database instances for each group to maintain high availability, so the query can be routed to any database instance in the group
 * Vault's Query Router computes the workload of each parallel database instance by counting the query execution processing in each parallel database instance in the group. The fewer query executions process in the parallel database instance, the lower workload of the parallel database instance is within the cluster
 * The query would be routed to one of the parallel database instances with the lowest workload in order to ensure load balancing.

# Routing rule for non-Select SQL statement
 * The non-Select SQL statement updates the table in the parallel database which induce the database modification
 * To maintain the data consistency of the parallel database instances within the cluster, the non-Select SQL statement of the query should be routed to all parallel database instances within the same cluster
 * The connection manager detects all parallel database instances in the same cluster, so the query is routed to these parallel database instances through the connections held by connection manager