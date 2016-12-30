# Tenant MPPDB driven design(TMDD)
Tenant MPPDB is a layer located between the tenant layer and parallel database instance layer. It allows each tenant to create multiple parallel database instances in response to the request of creating parallel database instances with different node quantity and flavor. The Tenant MPPDB driven design ensures that the Tenant MPPDB will be consolidated with a low active Tenant MPPDB ratio.

## Design overview
 * Tenant MPPDBs on the Tenant MPPDB layer are consolidated into different Tenant MPPDB groups according to their requested node quantity, flavor and Tenant MPPDB activity log. Each Tenant MPPDB group will be assigned to a cluster, the cluster is a group of parallel database instances.

 * OpenStack user is exposed to the tenant layer and parallel database instance layer but Tenant MPPDB layer is invisible to the OpenStack user. OpenStack user creates tenant and parallel database instance as if executing on the tenant layer and parallel database instance layer. From the developer's point of view, OpenStack user creates tenant and parallel database instance on the tenant layer and Tenant MPPDB layer respectively. Tenant creates parallel database instance with a new Tenant MPPDB where Tenant MPPDB manages the newly created parallel database instance, multiple parallel database instance can be created by this reason. Vault will carry out the periodic Tenant MPPDB consolidation on the Tenant MPPDB layer without the OpenStack user's knowledge of Tenant MPPDB layer.

 * The replication factor defined by the service provider which determines the total number of parallel database instances in the cluster. The replication of the parallel database instance ensures high availability and load balancing

## Query routing
 * Multiple parallel database instances in the same cluster are available for query routing, so the replication of the parallel database instance ensures load balancing
 * Query router routes the query to the parallel database instance(s) in which Tenant MPPDB is assigned to. To balance the workload of the parallel database instances in the cluster, query router routes the query to the parallel database instance with the lowest workload by counting the number of queries running in each of the parallel database instances in the cluster
 * The parallel database instances in the cluster should keep the data consistent, the result set select from any available parallel database instance in the same cluster should be the same. Therefore, the query router will route the SQL Select statement to one of the available parallel database instances in the cluster to obtain the result set
 * To remain the data consistency of the parallel database instances in the cluster, the SQL non-Select statement should be routed to all parallel database instances in the same cluster for modifying the database with the same course of actions. Therefore, the query router will identify the SQL statement category to decide the routing method

## SLA guarantee
 * TMDD ensures the performance SLA guarantee that the maximum number of concurrent active Tenant MPPDB should not exceed the replication factor all the time, it ensures that each active Tenant MPPDB in the same group can use the database exclusively in the majority of time
 * In each consolidation period, the vault-master executes the deployment plan to consolidate the Tenant MPPDB into Tenant MPPDB group including the consolidated Tenant MPPDB and the unconsolidated Tenant MPPDB, so the SLA guarantee of each Tenant MPPDB could also be met after consolidation
 * Before the next regular consolidation period, the vault-monitor will examine and re-consolidate the consolidated groups which violate the SLA guarantee, so the SLA guarantee of the Tenant MPPDBs in the group could be recovered

# High Level description
Vault is designed to provide a multi-tenant database within a Nova instance. Vault interacts with other OpenStack services though their REST API to avoid the reimplementation of the existing functionality.

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_architecture.png" width="436" height="415">

The OpenStack services interact with Vault are:
  * Keystone: provides the endpoints of the OpenStack services to allow Vault interacts with other existing OpenStack services. It also authenticates and authorises OpenStack user with 'vault' or 'admin' role to access the Vault API
  * Nova: supports the deployment and management of virtual machines in OpenStack environment which includes spawning, scheduling and terminating of machines on demand
  * Glance: manages the virtual machine disk image containing a operating system and the vertica database software which could deliver the service to Nova on demand during provisioning instances
  * Neutron: provides virtual network devices and services, such as router, firewall, DHCP server. Neutron mainly interacts with Nova to provide the networks and connectivity for the virtual machine
  * Cinder: provides additional volume attaching on virtual machines. The volume could be attached or detached from virtual machine on demand. Cinder manages the lifecycle of the volume from volume creation, volume attachment on virtual machines to release the volume from the virtual machine
  * Horizon: provides a web-based user interface to OpenStack services such as Nova, Cinder and so on
  * Trove: allows OpenStack user provision and manage multiple database instances as needed where database instance is the virtual machine containing the database. OpenStack user creates the database instance through Trove by specifying the attributes such as database type, database version and son on. Besides, Trove can manage and perform the operations on the database in the database instance

Vault project consists of three main components:
 1. Query Router: routes the tenants’ query to the available parallel database instance in order to balance the workload of the parallel database instances.
  * routes the query to the parallel database instance through the JDBC API
 2. Deployment Master: takes the responsibility for allocating the tenants to the parallel database instances. Consolidation will be executed periodically since some new tenants or some existing tenants who lead to SLA guarantee violation are also necessary to consolidate.
  * follows deployment plan to deploy the tenants onto the existing or newly created parallel database instances
  * sends parallel database instance creation or database user creation requests to Trove through trove-api
 3. Dashboard: Implementation of OpenStack's Dashboard which provides a web-based user interface to Vault services.
  * The Vault Dashboard is compatible with the components in Horizon, so the 'Vault' or 'Vault Admin' tab would be shown up on the left panel of the dashboard.

## Vault-api
The vault-api service provides a RESTful API that supports JSON to provision and manage the parallel database instance.
 * A RESTful component
 * Entry point - deployment-master/service_management_api
 * Uses Flask-RESTful for quickly building REST APIs
 * The API class wires the REST paths to the appropriate function
 * The URL is passed to the add_resource() method on the flask_restful.Api object
 * Flask-RESTful provides a Resource base class to define the routing for HTTP methods(User resource with get, post, delete methods)
 * Through vault-api, it sends requests to get records from Vault backend database or interact with Trove

## Vault-analyser
The vault-analyser service provides tenants' query status statistics to Vault-advisor for generating deployment plan. 
 * A service that collects query records from the Vault backend database and derive the query status of each tenant at each epoch
 * Entry point - deployment-master/deployment_master/tenant_activity_analyzer.py
 * The tenant_mppdb is analysed individually to produce tenant_mppdb_list which reflects the query status on each epoch. The query status can be defined as 0 to represents that the tenant_mppdb is inactive on this epoch. The query status is defined as 1 when the tenant_mppdb is active on this epoch.
 * In module common, common/db/db_analyzer.py - DatabaseAnalyzer.get_start_end_time() determines the analysis_start_time and analysis_end_time which decides the length of tenant_mppdb_list
 * The analyser uses the method check_service_level() to find the time percentage of the maximum number of active tenant mppdbs of that tenant_mppdb_group, so vault-advisor can decide which tenant_mppdb_group need to be consolidated

## Vault-advisor
 * A service that generate deployment plan based on the statistics provided by vault-analyser
 * Entry point - deployment-master/deployment_master/deployment_advisor.py
 * The consolidate() method would consolidate the tenant_mppdb into groups based on the statistics obtained from vault-analyser and a new_group_list is generated as the form [TenantMPPDB(tenant_mppdb_id, tenant_mppdb_group_id, request_node_quantity, flavor, tenant_id, tenant_mppdb_name, query_status_list, active_ratio, user_list),...]
 * The generate_deployment_plan() method identify the groups of tenant_mppdb in the new_group_list, so each group of tenant_mppdb could be decided to deploy on which parallel database instances. The deployment plan is formed as [TennatMPPDBGroup(tenant_mppdb_group_id, group_size, formation_time, node_quantity, flavor, tenant_mppdb_list),...]
 * The deployment plan is transferred to vault-master for the plan execution

## Vault-master
 * The master follows the deployment plan obtained from vault-advisor to start the parallel database instance and deploy the tenants onto them
 * Entry point - deployment-master.deployment_master.logic.DeploymentMaster as vault-master to execute the deployment plan
 * Comparing the current tenant_mppdb_group_list and tenant_mppdb_group_list devised from the deployment plan, the generate_migration_plan() method generate a series of migration actions (i.e. MPPDBCreation, MPPDBCopy and TenantMPPDBDataMovement) in order to deploy the tenants onto the parallel database instance following the deployment plan
 * The MPPDBCopy and TenantMPPDBDataMovement action are the migration actions for executing the deployment plan. The detect_copy_move_order_confliction() method is used to avoid the data inconsistency issue between these two actions
 * The execute_migration_plan() method executes the migration plan to create parallel database instances and appends the MPPDBCopy and TenantMPPDBDataMovement action to job queue for dm-jobqmanager to manage and execute

## Vault-monitor
 * The vault-monitor monitors the violation of the consolidated tenant mppdb group. If the SLA guarantee of the tenant mppdbs in the group is violated, vault-monitor performs re-consolidation on that group before the next consolidation period
 * Entry point - deployment-master/deployment_master/service_level_monitor.py
 * The find_unsatisfied_tenant_mppdb_groups() method finds out all of the consolidated tenant mppdb groups that the tenant mppdbs in that group violate the SLA guarantee
 * After obtaining the SLA guarantee-violated tenant mppdb group list, the fix_unsatisfied_tenant_mppdb_group() method removes tenant mppdbs from the group until the SLA guarantee of all tenant mppdbs in the group is recovered.

## Dm-jobqmanager
 * The dm-jobqmanager is used to manage the migration jobs in the job queue. The manager determines the available migration job that could be executed in order to avoid the conflict between the actions of query router and deployment master
 * Entry point - deployment-master.deployment_master.job_queue_manager.JobQueueManager as the dm-jobmanager
 * The get_migration_lock() method updates the status of the migration job to be 'Processing' at the head of the job queue. After examining the existence of the action conflict between query router and deployment master, if there is no conflict with the current migration action, the migration job will be executed. If the conflict exists, the status of the migration action will be set back to 'Pending' status for the next attempt

## Vault-driver
 * The vault-driver enables a Java application to interact with a database.
 * Entry point - thrifty-queryrouter/jdbc-driver
 * The VaultDriver enables database user to open database connection and interact with it by sending SQL statement
 * With the VaultDriver in src/main/java/vault/jdbc/driver/VaultDriver.java, the connect() method allows establishing the JDBC connection as VaultConnection
 * After obtaining the connection, the VaultStatement enables sending SQL statement and receiving data from database 
 * The SQL statement that read data from database return the result set of the query as the representation of VaultResultSet

## Vault-connmanager
 * The mission of vault-connmanager is to find and connect to the available parallel database instance in response to the connection request from the JDBC application. Besides, vault-connmanager can disconnect the connection of the parallel database instance in response to the disconnection request from the JDBC application
 * Entry point - query-router/query-router/src/main/java/vault/queryrouter/query/ConnectionManager.java
 * Store and manage the connectionId of the connection created by different database users, therefore users do not need to create the connection for each of their SQL statement query
 * To decide which parallel database instance should be connected, the number of query executing on the parallel database instance in the group is compared to find out the workload of each parallel database instance, the parallel database instance with the lowest workload will be chosen for connection

## Vault-querymanager
 * The vault-querymanager is responsible for receiving and managing the different types of SQL statement sent from the database user
 * Entry point - query-router/query-router/src/main/java/vault/queryrouter/query/QueryManager.java
 * After the connection is built up by the vault-connmanager, the vault-querymanager is able to redirect the query to the available parallel database instance
 * The SQL Select statement will be executed and recorded into the Vault backend database
 * The SQL non-Select statement will be appended to the job queue and will be executed by qr-jobqmanager
 * The checkFinishExecution() method checks the execution status of the SQL statement for polling the result set of the query

## Qr-jobqmanager
 * The qr-jobqmanager is used to manage the database action of the SQL non-Select statement in the job queue in order to avoid the conflict between the actions of query router and deployment master
 * Entry point - query-router/query-router/src/main/java/vault/queryrouter/query/JobQueueManager.java
 * The JobQueueDAO.getPendingQueryLock() methods update the status of the database action of SQL non-Select statement to be 'Processing' at the head of the job queue. After examining the existence of the action conflict between query router and deployment master, if there is no conflict with the current database action, the database action will be executed. If the conflict exists, the status of the database action will be set back to 'Pending' status for the next attempt

# Migration model

The migration model resolves the conflict between the migration actions or the conflict between the migration action from deployment master and database action from query router, therefore the model defines appropriate action execution order to ensure the data consistency.
 * Two modes are introduced to define the progress of different action modes in the job queue. 'Pending' mode which is the action pend to wait for the regular checking for execution. 'Processing' mode which is the action initiated by Jobqueue manager for examining conflict. 
 * The SQL Select statement accesses and fetches the data from database with no database modification. The SQL Select statement will not be inserted into the job queue
 * The SQL non-Select statement modify database which is possible to cause data inconsistency issue. The SQL non-Select statement will be inserted into job queue and managed by Job Queue manager to avoid the conflict
 * The Move action move the tenant mppdb database from the current parallel database instance to another. No modification on the tenant mppdb data during executing Move action. Therefore, the Move action will be inserted into the job queue.
 * The Copy action replicates the tenant mppdb data in the same group to the newly created parallel database instance. No modification of the tenant mppdb during the execution of the Copy action of that tenant mppdb. Therefore, the Copy action will be inserted into the job queue

## Database Migration
 * The Move and Copy action have the form MigrationJob(id, action, status, source_mppdb_id, dest_mppdb_id, tenant_mppdb_id, type, changes_id)
 * The database migration of a tenant mppdb is completed if all Move actions of that tenant mppdb is finished. 
 * The changes_id is a unique identifier which detects the completion of the database migration. If the changes_id of the finished Move action is detected to be the last remaining one, then the database migration of the tenant mppdb is completed
 * After the database migration of the tenant mppdb is completed, the tenant_mppdb_group_id of that tenant mppdb will be updated 

## Database Replication
 * The database replication of a tenant mppdb group is completed if all Copy actions of the tenant mppdbs in the same group are finished
 * The changes_id is used to detect the completion of the database replication. If the changes_id of the finished COPY action is detected to be the last remaining one, then the database replication of the tenant mppdb group is completed
 * After the database replication of the tenant mppdb group is completed, the tenant_mppdb_group_id of the newly created parallel database instance will be updated

## Conflict between database migration and database replication
 * If a tenant mppdb has both Copy and Move action in the deployment plan, it is possible to induce the data inconsistency issue
 * In order to minimise the frequency of action re-pending, the model design ensures the Copy action and Move action are not bound to the execution order dealing with the conflict between database migration and database replication
 * The conflicting Copy action will be simulated as a Move action and the source_mppdb_id will also be modified as other conflicting Move actions' source_mppdb_id, so the execution order of the Copy and Move action has no certain rule 

## Conflict between migration action and database action
 * A tenant mppdb's database action(i.e. SQL non-Select statement) conflict with the migration action to induce the data inconsistency issue
 * Hidden execution order is managed by the 'Pending' and 'Processing' modes
 * Migration action and database action of the same tenant mppdb cannot be executed at the same time. The action status will set to be 'Processing' for examining the existence of the action conflict, the action will be executed if the action conflict do not exist. The action will be set back to 'Pending' mode if the action conflict exists
 * The execution order {COPY-UPDATE-COPY} and {MOVE-UPDATE-MOVE} of the same tenant mppdb leads to data inconsistency issue. If tenant mppdb's database is migrated or replicated but not finished yet, the database of the source parallel database instance should not be modified for the continuous database migration or replication of that tenant mppdb
 * For executing the database action, JobQueue manager examines the existence of the migration action with 'Pending' or 'Processing' mode. If there is no existence of the migration with 'Pending' or 'Processing' mode, the database action will be executed 


## Connection Shift
 * The database migration or database replication is possible to induce the failure of selecting data from database, so JobQueue manager need to find a new connection to the available parallel database instance
 * The connection is already built to select data from tables, the database migration leads to the absence of the tables in the database. The JobQueue manager need to find the connection to the parallel database instance in the another cluster after the database migration
 * The database replication may lead to the absence of the tenant mppdb data in the newly created parallel database instance since the database of that tenant mppdb is planned to be migrated to the another cluster, the database of that tenant mppdb will not be replicated but the database of that tenant mppdb is still within the cluster before the database migration of that tenant mppdb. The JobQueue manager finds the parallel database instance containing that tenant mppdb data in the same group for the connection