The migration model resolves the conflict between the migration actions or the conflict between the migration action from Deployment Master and database action from Query Router, therefore the model defines appropriate action execution order to ensure the data consistency.
 * The Vault backend database is used for the use of job queue
 * Two modes are introduced to define the progress of different action modes in the job queue. 'Pending' mode which is the action pend to wait for the regular checking for execution. 'Processing' mode which is the action initiated by jobqueue managers (dm-jobqmanager or qr-jobqmanager) for examining conflict. 
 * The SQL Select statement accesses and fetches the data from database with no database modification, so the SQL Select statement will not be inserted into the job queue
 * The SQL non-Select statement modify database which would cause data inconsistency issue, so the SQL non-Select statement will be inserted into the job queue and managed by job queue manager to avoid the conflict
 * The Move action move the database of the Tenant MPPDB from the current parallel database instance to another. No modification on the data of Tenant MPPDB during executing Move action. Therefore, the Move action will be inserted into the job queue.
 * The Copy action replicates the Tenant MPPDB data in the same group to the newly created parallel database instance. No modification of the Tenant MPPDB during the execution of the Copy action of that Tenant MPPDB. Therefore, the Copy action will be inserted into the job queue

# Database Migration
 * The Move and Copy action have the form MigrationJob(id, action, status, source_mppdb_id, dest_mppdb_id, tenant_mppdb_id, type, changes_id)
 * The database migration of a Tenant MPPDB is completed if all Move actions of that Tenant MPPDB is finished. 
 * The changes_id is a unique identifier which detects the completion of the database migration. If the changes_id of the finished Move action is detected to be the last remaining one, then the database migration of the Tenant MPPDB is completed
 * After the database migration of the Tenant MPPDB is completed, the tenant_mppdb_group_id of that Tenant MPPDB will be updated 

# Database Replication
 * The database replication of a Tenant MPPDB group is completed if all Copy actions of the Tenant MPPDBs in the same group are finished
 * The changes_id is used to detect the completion of the database replication. If the changes_id of the finished COPY action is detected to be the last remaining one, then the database replication of the Tenant MPPDB group is completed
 * After the database replication of the Tenant MPPDB group is completed, the tenant_mppdb_group_id of the newly created parallel database instance will be updated

# Conflict between database migration and database replication
 * If a Tenant MPPDB has both Copy and Move action in the deployment plan, it is possible to induce the data inconsistency issue
 * In order to minimise the frequency of action re-pending, the model design ensures the Copy action and Move action are not bound to the execution order dealing with the conflict between database migration and database replication
 * The conflicting Copy action will be simulated as a Move action and the source_mppdb_id will also be modified as other conflicting Move actions' source_mppdb_id, so the execution order of the Copy and Move action has no certain rule 

# Conflict between migration action and database action
 * A Tenant MPPDB's database action(i.e. SQL non-Select statement) conflict with the migration action to induce the data inconsistency issue
 * Hidden execution order is managed by the 'Pending' and 'Processing' modes
 * Migration action and database action of the same Tenant MPPDB cannot be executed at the same time. The action status will set to be 'Processing' for examining the existence of the action conflict, the action will be executed if the action conflict do not exist. The action will be set back to 'Pending' mode if the action conflict exists
 * The execution order {COPY-UPDATE-COPY} and {MOVE-UPDATE-MOVE} of the same Tenant MPPDB leads to data inconsistency issue. If Tenant MPPDB's database is migrated or replicated but not finished yet, the database of the source parallel database instance should not be modified for the continuous database migration or replication of that Tenant MPPDB
 * For executing the database action, jobQueue manager examines the existence of the migration action with 'Pending' or 'Processing' mode. If there is no existence of the migration with 'Pending' or 'Processing' mode, the database action will be executed 


# Connection Shift
 * The database migration or database replication is possible to induce the failure of selecting data from database, so JobQueue manager need to find a new connection to the available parallel database instance
 * The connection is already built to select data from tables, the database migration leads to the absence of the tables in the database. The JobQueue manager need to find the connection to the parallel database instance in the another cluster after the database migration
 * The database replication may lead to the absence of the tenant mppdb data in the newly created parallel database instance since the database of that tenant mppdb is planned to be migrated to the another cluster, the database of that tenant mppdb will not be replicated but the database of that tenant mppdb is still within the cluster before the database migration of that tenant mppdb. The JobQueue manager finds the parallel database instance containing that tenant mppdb data in the same group for the connection