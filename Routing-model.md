Two possible SQL statements can be received from the database user which are Select statement and Non-Select statement (i.e. Insert statement, Delete statement). These SQL statements bring different outcomes on the parallel database therefore different routing rule is necessary to handle the SQL statements in Query Router.

# Routing rule for Select statement
 * Select statement allows database user select data from the database with no database modification
 * For the reason of the data consistency of the parallel database instances within the cluster, the query could be routed to one of the parallel database instance within the cluster
 * From the Query log in the Vault backend database, connection manager (vault-connmanager) counts the query execution processing in each parallel database instances within the cluster, the fewer query execution processing in the parallel database instance, the lower workload of the parallel database
 * The query would be routed to one of the parallel database instances with the lowest workload

# Routing rule for Non-Select statement
 * Non-Select statement updates the table in the parallel database which induce the database modification
 * To maintain the data consistency of the parallel database instances within the cluster, the query should be routed to all parallel database instances within the same cluster
  * The connection manager detects the parallel database instances in the same cluster, so the query is routed to all parallel database instances through those connections built by connection manager