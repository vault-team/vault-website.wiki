The migration model resolves the conflict between the migration actions or the conflict between the migration action from Deployment Master and database action from Query Router, therefore the model defines appropriate action execution order to ensure the data consistency.
 * The Vault backend database stores the information of tenant and parallel database instance, it also acts as a job queue for managing the jobs of the migration action and database action
 * Two modes are introduced to define different action modes in the job queue. 'Pending' mode which is the action pend to wait for the regular checking for execution. 'Processing' mode which is the action initiated by job queue managers (dm-jobqmanager or qr-jobqmanager) for examining job conflict and starting the job execution after passing the conflict examination. 
 * The SQL Select statement accesses and fetches the data from parallel database with no database modification, so the SQL Select statement will not be inserted into the job queue
 * The SQL non-Select statement is a database action received from Query Router which modifies database which is possible to cause the data inconsistency issue, so the SQL non-Select statement will be inserted into the job queue and managed by job queue manager to avoid the job conflict
 * The Move action is a migration action from Deployment Master which moves the data of the parallel database of the Tenant MPPDB from the current parallel database instance to another. The Move action will be inserted into the job queue to avoid the job conflict
 * The Copy action is a migration action from Deployment Master which replicates the data of the parallel database of the Tenant MPPDB within the same group to the newly created parallel database instance. The Copy action will be inserted into the job queue to avoid the job conflict

# Database Migration
 * The Move action have the form MigrationJob(id, action, status, source_mppdb_id, dest_mppdb_id, tenant_mppdb_id, type, changes_id)
 * The database migration of a Tenant MPPDB is completed if all Move actions of that Tenant MPPDB is finished. 
 * The changes_id is a unique identifier which detects the completion of the database migration. If the changes_id of the finished Move action is detected to be the last remaining one, then the database migration of the Tenant MPPDB is completed
 * After the database migration of the Tenant MPPDB is completed, the tenant_mppdb_group_id of that Tenant MPPDB will be updated 

# Database Replication
 * The Copy action have the form MigrationJob(id, action, status, source_mppdb_id, dest_mppdb_id, tenant_mppdb_id, type, changes_id)
 * The database replication of a Tenant MPPDB group is completed if all Copy actions of the Tenant MPPDBs in the same group are finished
 * The changes_id is used to detect the completion of the database replication. If the changes_id of the finished COPY action is detected to be the last remaining one, then the database replication of the Tenant MPPDB group is completed
 * After the database replication of the Tenant MPPDB group is completed, the tenant_mppdb_group_id of the newly created parallel database instance will be updated

# Conflict between database migration and database replication
 * If a Tenant MPPDB has both Copy and Move action in the deployment plan, it is possible to induce the data inconsistency issue
 * In order to minimising the frequency of action re-pending, the model design ensures the Copy action and Move action are not bound to the execution order when dealing with the conflict between database migration and database replication
 * The conflicting Copy action will be simulated as a Move action(replace the job attribute "action" from Copy to Move in the job queue) and the source_mppdb_id will also be modified as the source_mppdb_id of the conflicting Move actions, so the job conflict is not existed and the execution order of the Copy and Move action has no certain rule 

# Conflict between migration action and database action
 * A Tenant MPPDB's database action(i.e. SQL non-Select statement) conflicts with the migration action to induce the data inconsistency issue
 * Hidden execution order is managed by the job queue manager with the 'Pending' and 'Processing' job progress modes
 * Migration action and database action of the same Tenant MPPDB cannot be executed at the same time. The action status will set to be 'Processing' for examining the existence of the action conflict, the action will be executed if the action conflict do not exist. The action will be set back to 'Pending' mode if the action conflict exists
 * The execution order {COPY-UPDATE-COPY} and {MOVE-UPDATE-MOVE} of the same Tenant MPPDB leads to data inconsistency issue. If Tenant MPPDB's database is migrated or replicated but not finished yet, the source parallel database should not be modified in order to allow the continuous database migration or replication of that Tenant MPPDB
 * For executing the database action, job queue manager examines the existence of the migration action with both of the job progress modes, 'Pending' or 'Processing' mode. If there is no existence of the migration with 'Pending' or 'Processing' mode, the database action could be executed 

# Connection Shift
 * The database migration or database replication is possible to induce the failure of selecting data from database, so job queue manager need to find a new connection to the available parallel database instance
 * The connection is already built to select data from tables, the database migration leads to the absence of the tables in the database. The job queue manager need to find the connection to the parallel database instance in the another cluster after the database migration
 * The database replication may lead to the absence of the tenant mppdb data in the newly created parallel database instance since the database of that tenant mppdb is planned to be migrated to the another cluster, the database of that tenant mppdb will not be replicated but the database of that tenant mppdb is still within the cluster before the database migration of that tenant mppdb. The job queue manager finds the parallel database instance containing that tenant mppdb data in the same group for the connection