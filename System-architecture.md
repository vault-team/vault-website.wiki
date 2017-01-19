# Vault component-based architecture

Vault is designed to provide tenants with the multi-tenant parallel database instances. Vault interacts with other OpenStack services though their RESTful API to avoid the reimplementation of the existing functionality.

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/component_based_architecture.png" width="750" height="515">   

The OpenStack services interact with Vault are:
  * Keystone: provides the endpoints of the OpenStack services to allow the interaction between Vault and other existing OpenStack services. It also authenticates and authorises the OpenStack user with the 'vault' role or 'admin' role to access Vault API
  * Nova: supports the deployment and management of virtual machines in the OpenStack cloud. Nova instance is a virtual machine that runs inside the OpenStack cloud
  * Glance: manages the virtual machine image. Since the virtual machine image contains an operating system, Glance delivers the virtual machine image to Nova during provisioning Nova instances
  * Neutron: provides virtual network devices and services, such as router, firewall, DHCP server. Neutron mainly interacts with Nova to provide the networks and connectivities for the Nova instances
  * Cinder: provides additional volume attachment on Nova instances. The volume could be attached or detached from the Nova instance to adjust the disk space of the Nova instance. The virtual machine image could be written into the volume for Nova to utilize as a bootable, persistent root volume for the Nova instance
  * Horizon: provides a web-based user interface to different OpenStack services such as Nova, Cinder and so on
  * Trove: allows OpenStack users provisioning and managing database instances as needed. The database instance is a Nova instance running a database inside. An OpenStack user creates the database instance through Trove by providing some basic attributes like database type, database version and so on

Vault consists of eight main components:
 1. Query Router (vault-queryrouter): routes tenants’ query to the available parallel database instance(s) and balance the workload parallel database instances in the cluster.
 2. Query Router Scheduler (vault-qrscheduler): manages the database action of the SQL non-Select statement in the job queue in order to avoid the conflict between the actions of Query Router and Deployment Master
 3. API server (vault-api): provides a REST API that supports JSON to provision and manage parallel database instances.
 4. Tenant Activity Monitor (vault-tam): collects the query logs of the parallel database from the backend database of Vault to derive the activities of [Tenant MPPDB] (https://github.com/vault-team/vault-website/wiki/Tenant-MPPDB-driven-design(TMDD)).
 5. Deployment Advisor (vault-ta): takes the activities of Tenant MPPDB, the individual Tenant MPPDB information, a replication factor and the performance SLA guarantee to generate a deployment plan.
 6. Deployment Master (vault-dm): takes the responsibility for allocating tenants to parallel database instances according to the deployment plan. Deployment Master executes consolidation periodically since some new tenants or existing tenants who may lead to SLA guarantee violation.
  * follows deployment plan to deploy tenants onto the existing or newly created parallel database instances
  * sends requests of creating parallel database instance or creating database user to Trove through Trove API
 7. Deployment Master Scheduler (vault-dmscheduler): manages the migration jobs in the job queue. The scheduler determines the available migration job that could be executed in order to avoid the conflict between the actions of Query Router and Deployment Master
 8. Dashboard (vault-dashboard): is an implementation of OpenStack's Dashboard which provides a web-based user interface to Vault services.
  * The Dashboard of Vault is compatible with Horizon, so the 'Vault' or 'Vault Admin' tab is shown up on the left panel of the Dashboard.

## API server
### vault-api
Vault API (vault-api) provides a RESTful API that supports JSON to provision and manage the parallel database instance.

 * A RESTful component
 * Horizon web interface interact with Vault via the Vault API 
 * Vault API receives HTTP request from Dashboard
 * routes the request to Trove API

 * Entry point - deployment-master/service_management_api
 * Uses Flask-RESTful for quickly building REST APIs
 * The API class wires the REST paths to the appropriate function
 * The URL is passed to the add_resource() method on the flask_restful.Api object
 * Flask-RESTful provides a Resource base class to define the routing for HTTP methods (User resource with get, post, delete methods)
 * Through Vault API, tenants send requests to get information from the backend database of Vault or interact with Trove

## Tenant Activity Monitor
### vault-monitor
Vault monitor (vault-monitor) monitors the SLA guarantee violation of the consolidated Tenant MPPDB group. The consolidated Tenant MPPDB group is composed of more than one Tenant MPPDB which belong to the same group after executing consolidation. If the SLA guarantee of the consolidated Tenant MPPDB group is violated, Vault monitor executes re-consolidation on that group before the next consolidation period executed by Deployment Master
 * Entry point - deployment-master/deployment_master/service_level_monitor.py
 * The find_unsatisfied_tenant_mppdb_groups() method finds out all of the consolidated Tenant MPPDB groups that violate the SLA guarantee
 * The list of Tenant MPPDB group obtained in the fix_unsatisfied_tenant_mppdb_group() method reflects which groups violate SLA guarantee, then the method removes Tenant MPPDBs from the group until the SLA guarantee of the group is recovered.

## Deployment Advisor
### vault-analyser
Vault analyser (vault-analyser) provides tenants' query status statistics to Vault advisor for generating deployment plan. 
 * Vault analyser collects query records from the backend database of Vault and derive the query status of each Tenant MPPDB at each epoch
 * Entry point - deployment-master/deployment_master/tenant_activity_analyzer.py
 * Tenant MPPDB (tenant_mppdb) is analysed individually to produce the list of Tenant MPPDB (tenant_mppdb_list) which reflects the query status of Tenant MPPDB on each epoch. The query status can be defined as 0 to represents that Tenant MPPDB is inactive on this epoch. The query status is defined as 1 when Tenant MPPDB is active on this epoch.
 * In module common, common/db/db_analyzer.py - DatabaseAnalyzer.get_start_end_time() determines the analysis_start_time and analysis_end_time which decides the length of the list of Tenant MPPDB
 * Vault analyser uses the method check_service_level() to find the time percentage of the maximum number of active Tenant MPPDB of that Tenant MPPDB group (tenant_mppdb_group), so Vault advisor can decide which Tenant MPPDB group need to be consolidated

## vault-advisor
Vault advisor (vault-advisor) generates deployment plan based on the statistics provided by Vault analyser
 * Entry point - deployment-master/deployment_master/deployment_advisor.py
 * The consolidate() method consolidates Tenant MPPDBs into groups based on the statistics obtained from Vault analyser and a new_group_list is generated as the form [TenantMPPDB(tenant_mppdb_id, tenant_mppdb_group_id, request_node_quantity, flavor, tenant_id, tenant_mppdb_name, query_status_list, active_ratio, user_list),...]
 * The generate_deployment_plan() method identifies Tenant MPPDB groups in the new_group_list and each Tenant MPPDB group will be decided to deploy on which parallel database instances. The deployment plan is formed as [TennatMPPDBGroup(tenant_mppdb_group_id, group_size, formation_time, node_quantity, flavor, tenant_mppdb_list),...]
 * The deployment plan is transferred to the master for the plan execution

## Deployment Master
### vault-master
Vault master (vault-master) follows the deployment plan obtained from Vault advisor to start the parallel database instance and deploy tenants onto them
 * Entry point - deployment-master.deployment_master.logic.DeploymentMaster as Vault master to execute the deployment plan
 * Comparing the list of current Tenant MPPDB group (current_tenant_mppdb_group_list) and the list of Tenant MPPDB group devised from the deployment plan (new_tenant_mppdb_group_list), the generate_migration_plan() method generates a series of migration actions (i.e. MPPDBCreation, MPPDBCopy and TenantMPPDBDataMovement) in order to deploy tenants onto the parallel database instances following the deployment plan
 * The MPPDBCopy and TenantMPPDBDataMovement action are the migration actions for executing the deployment plan. The detect_copy_move_order_confliction() method is used to avoid the data inconsistency issue between these two actions
 * The execute_migration_plan() method executes the migration plan to create parallel database instances and appends the MPPDBCopy and TenantMPPDBDataMovement action to job queue for the job queue manager (dm-jobqmanager) to manage and execute

### dm-jobqmanager
The job queue manager (dm-jobqmanager) is used to manage the migration jobs in the job queue. The job queue manager determines the available migration job that could be executed in order to avoid the conflict between the actions of Query Router and Deployment Master
 * Entry point - deployment-master.deployment_master.job_queue_manager.JobQueueManager as the job queue manager
 * The get_migration_lock() method updates the migration job status located at the head of the job queue from 'Pending' to 'Processing'. After examining the existence of the action conflict between Query Router and Deployment Master, if there is no conflict with the current migration action, the migration job will be executed. If the action conflict exists, the status of the migration action will be set back to 'Pending' status for the next attempt

## Query Router
### vault-driver
Vault driver (vault-driver) enables a Java application to interact with the parallel database.
 * Entry point - query-router/jdbc-driver
 * Vault Driver enables database user to open database connection and interact with it by sending SQL statement
 * With Vault Driver in src/main/java/vault/jdbc/driver/VaultDriver.java, the connect() method allows establishing the JDBC connection as VaultConnection
 * After obtaining the connection, VaultStatement enables sending SQL statement and receiving data from the parallel database 
 * The SQL statement that reads data from the parallel database returns the result set of the query as the representation of VaultResultSet

### vault-connmanager
The mission of Vault connection manager (vault-connmanager) is to find and connect to the available parallel database instance in response to the connection request from the JDBC application. Besides, Vault connection manager can disconnect the connection of the parallel database instance in response to the disconnection request from the JDBC application
 * Entry point - query-router/query-router/src/main/java/vault/queryrouter/query/ConnectionManager.java
 * Stores and manages the connection id (connectionId) of the connection created by different database users, therefore database users do not need to create the connection for each of their SQL statement query
 * To decide which parallel database instance should be connected, the number of query executing on the parallel database instance in the group is compared to find out the workload of each parallel database instance, the parallel database instance with the lowest workload will be chosen for connection

### vault-querymanager
Vault query manager (vault-querymanager) is responsible for receiving and managing the different types of SQL statements sent from the database user
 * Entry point - query-router/query-router/src/main/java/vault/queryrouter/query/QueryManager.java
 * After the connection is built up by Vault connection manager, Vault query manager is able to redirect the query to the available parallel database instance
 * The SQL Select statement will be executed directly and recorded the query history into the backend database of Vault
 * The SQL non-Select statement will be appended to the job queue and will be executed by job queue manager (qr-jobqmanager)
 * The checkFinishExecution() method checks the execution status of the SQL statement for polling the result set of the query back to the database user

### qr-jobqmanager
The job queue manager (qr-jobqmanager) is used to manage the database action of the SQL non-Select statement in the job queue in order to avoid the conflict between the actions of Query Router and Deployment Master
 * Entry point - query-router/query-router/src/main/java/vault/queryrouter/query/JobQueueManager.java
 * The JobQueueDAO.getPendingQueryLock() method updates the database action status of the SQL non-Select statement located at the head of the job queue from 'Pending' to 'Processing'. After examining the existence of the action conflict between Query Router and Deployment Master, if there is no conflict with the current database action, the database action will be executed. If the conflict exists, the status of the database action will be set back to 'Pending' status for the next attempt

## Dashboard
### vault-dashboard
Vault dashboard (vault-dashboard) provides a web-based user interface to Vault services
 * Entry point - dashboard/openstack_dashboard/dashboards
 * The resources support the Vault services provided by Vault tab in Dashboard is stored in dashboard/openstack_dashboard/dashboards/vault, so the OpenStack user with the 'vault' role is able to access Vault tab services
 * The resources support the Vault services provided by Vault Admin tab in Dashboard is stored in dashboard/openstack_dashboard/dashboards/vault_admin, so the OpenStack user with the 'admin' role is able to access Vault Admin tab services