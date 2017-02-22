Routing rules determine which parallel database instance(s) the query should be routed to. Two query categories can be received from database users which are Select SQL statement and non-Select SQL statement (i.e. Insert SQL statement, Delete SQL statement). Vault's Query Router apply different routing rules to different query categories. 

# Routing rule for Select SQL statement
 * Select SQL statement selects data from the database
 * Vault keeps multiple database instances for each group to maintain high availability, so the query can be routed to any database instance in the group
 * Vault's Query Router computes the workload of each parallel database instance in the group by counting the number of processing query in each parallel database instance. The fewer processing query in the parallel database instance, the lower workload of the parallel database instance is within the cluster
 * The query would be routed to the parallel database instance with the lowest workload in order to ensure load balancing.

# Routing rule for non-Select SQL statement
 * The non-Select SQL statement updates the parallel database
 * The non-Select SQL statement would be routed to all database instances in the group to ensure the data consistency among the group