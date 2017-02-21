The migration model resolves the conflict between the migration actions or the conflict between the migration action from Deployment Master and database action from Query Router, therefore the model defines appropriate action execution order to ensure the data consistency.
 * The Vault backend database stores the information of tenant and parallel database instance, it also acts as a job queue for managing the jobs of the migration action and database action
 * Two modes are introduced to define different action modes in the job queue. 'Pending' mode which is the action pend to wait for the regular checking for execution. 'Processing' mode which is the action initiated by job queue managers (dm-jobqmanager or qr-jobqmanager) for examining action conflict and starting the action execution after passing the conflict examination. 
 * The SQL Select statement accesses and fetches the data from parallel database with no database modification, so the SQL Select statement will not be inserted into the job queue
 * The SQL non-Select statement is a database action received from Query Router. It is used to modify database which is possible to cause the data inconsistency issue, so the SQL non-Select statement will be inserted into the job queue and managed by job queue manager to avoid the action conflict
 * The MOVE action is a migration action from Deployment Master which moves the data of the parallel database of the Tenant MPPDB from the current parallel database instance to another. The MOVE action will be inserted into the job queue to avoid the action conflict
 * The COPY action is a migration action from Deployment Master which replicates the data of the parallel database of the Tenant MPPDB within the same group to the newly created parallel database instance. The COPY action will be inserted into the job queue to avoid the action conflict

# Database transfer
 * Database transfer moves the data of the parallel database of the Tenant MPPDB from the current parallel database instance to another which involves the migration action - **MOVE** action
 * The MOVE action have the form MigrationJob(id, action, status, source_mppdb_id, dest_mppdb_id, tenant_mppdb_id, type, changes_id)
 * The database transfer of a Tenant MPPDB is completed if all MOVE actions of that Tenant MPPDB is finished
 * The changes_id is a unique identifier which detects the completion of the database transfer. If the changes_id of the finished MOVE action is detected to be the last remaining one, then the database transfer of the Tenant MPPDB is completed
 * After the database transfer of the Tenant MPPDB is completed, the tenant_mppdb_group_id of that Tenant MPPDB in the Vault backend database will be updated 

# Database replication
 * Database replication replicates the data of the parallel database of the Tenant MPPDB within the same group to the newly created parallel database instance which involves the migration action - **COPY** action
 * The COPY action have the form MigrationJob(id, action, status, source_mppdb_id, dest_mppdb_id, tenant_mppdb_id, type, changes_id)
 * The database replication of a Tenant MPPDB group is completed if all COPY actions of the Tenant MPPDB(s) in the same Tenant MPPDB group are finished
 * The changes_id is used to detect the completion of the database replication. If the changes_id of the finished COPY action is detected to be the last remaining one, then the database replication of the Tenant MPPDB group is completed
 * After the database replication of the Tenant MPPDB group is completed, the tenant_mppdb_group_id of the newly created parallel database instance in the Vault backend database will be updated

# Conflict between database transfer and database replication
 * If a Tenant MPPDB has both COPY and MOVE action in the deployment plan, it is possible to induce the data inconsistency issue
 * In order to minimising the frequency of action re-pending, the model design ensures the COPY action and MOVE action are not bound to the execution order when dealing with the conflict between database transfer and database replication
 * If a Tenant MPPDB has both COPY and MOVE action in the deployment plan, the action content of the COPY action in the job queue need to be modified for resolving the conflict between database transfer and database replication. First, the conflicting COPY action will be simulated as a MOVE action (replace the action attribute "action" from COPY to MOVE in the job queue). Next, the source_mppdb_id will also be modified as the source_mppdb_id of the conflicting MOVE action, so the action conflict is not existed and the execution order of the COPY and MOVE action has no certain rule 

# Conflict between migration action and database action
 * A database action of the Tenant MPPDB(i.e. SQL non-Select statement) conflicts with the migration action will induce the data inconsistency issue
 * Hidden execution order of the migration action and database action is managed by the job queue manager with the 'Pending' and 'Processing' action progress modes
 * Migration action and database action of the same Tenant MPPDB cannot be executed at the same time. The action status will set to be 'Processing' for examining the existence of the action conflict, the action will be executed if the action conflict do not exist. The action will be set back to 'Pending' mode if the action conflict exists
 * The execution order {migration action-database action-migration action} of the same Tenant MPPDB leads to data inconsistency issue such as {COPY action-INSERT SQL action-COPY action} and {MOVE action-DELETE SQL action-MOVE action}. If Tenant MPPDB's database is migrated or replicated but not finished yet, the source parallel database should not be modified in order to allow the continuous database migration or replication until completed as mentioned in the section of Database transfer and Database replication
 * For executing the database action, job queue manager examines the existence of the migration action with both of the action progress modes, 'Pending' or 'Processing' mode. If there is no existence of the migration action with 'Pending' or 'Processing' mode, the database action then could be executed 

# Connection shift
 * The database migration or database replication is possible to induce the failure of selecting data from database, so connection manager in Query Router need to find a new connection to the available parallel database instance
 * If the connection is already built for selecting data from tables, the database transfer would lead to the absence of the tables in the database. The connection manager need to find the new connection to the parallel database instance in the another cluster after the database transfer
 * The database replication may lead to the data inconsistency issue since the parallel database of that Tenant MPPDB is planned to be migrated to the another cluster, so the parallel database of that Tenant MPPDB will not be replicated to the newly created parallel database instance in the same cluster. Since the parallel database of that Tenant MPPDB is still within the cluster before the completion of the database transfer of that Tenant MPPDB.         The connection manager finds the parallel database instance containing the data of that Tenant MPPDB within the same cluster for the connection