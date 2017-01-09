Two possible categories of the SQL statement can be received from the database user which are Select statement and non-Select statement (i.e. Insert statement, Delete statement). These SQL statements bring different outcomes on the parallel database and cause data inconsistency issue. Therefore, different routing rule is necessary to handle the SQL statements in Query Router.

# Routing rule for Select statement
 * Select statement allows database user selecting data from the database without database modification
 * For the reason of the data consistency of the parallel database instances within the same cluster, the query could be routed to one of the parallel database instance within the cluster
 * From the Query log in the Vault backend database, connection manager (vault-connmanager) counts the query execution processing in each parallel database instance within the cluster, the fewer query execution processing in the parallel database instance, the lower workload of the parallel database is
 * The query would be routed to one of the parallel database instances with the lowest workload

# Routing rule for non-Select statement
 * The non-Select statement updates the table in the parallel database which induce the database modification
 * To maintain the data consistency of the parallel database instances within the cluster, the non-Select statement of the query should be routed to all parallel database instances within the same cluster
  * The connection manager detects all parallel database instances in the same cluster, so the query is routed to these parallel database instances through the connections held by connection manager