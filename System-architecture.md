# Vault component-based architecture

Vault is designed to provide tenants with the multi-tenant parallel database instances. Vault interacts with other OpenStack services though their RESTful API to avoid the reimplementation of the existing functionality.

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/component_based_architecture.png" width="820" height="515">   

Vault interacts with OpenStack services are:
  * Keystone: provides the endpoints of OpenStack services to allow the interaction between Vault and other existing OpenStack services. It also authenticates and authorises OpenStack user with the 'vault' role or 'admin' role to access Vault API
  * Nova: supports the deployment and management of virtual machines in OpenStack cloud. Nova instance is a virtual machine that runs inside OpenStack cloud
  * Glance: manages the virtual machine image. Since the virtual machine image contains an operating system, Glance delivers the virtual machine image to Nova during provisioning Nova instances
  * Neutron: provides virtual network devices and services, such as router, firewall, DHCP server. Neutron mainly interacts with Nova to provide the networks and connectivities for the Nova instances
  * Cinder: provides additional volume attachment on Nova instances. The volume could be attached or detached from the Nova instance to adjust the disk space of the Nova instance. The virtual machine image could be written into the volume for Nova to utilize as a bootable, persistent root volume for the Nova instance
  * Horizon: provides a web-based user interface to different OpenStack services such as Nova, Cinder and so on
  * Trove: allows OpenStack users provisioning and managing database instances as needed. The database instance is a Nova instance running a database inside. An OpenStack user creates the database instance through Trove by providing some basic attributes like database type, database version and so on

Vault consists of eight main components:

## 1. Dashboard
Dashboard of Vault (vault-dashboard) is an implementation of OpenStack's Dashboard which provides a web-based user interface to Vault services. The Dashboard of Vault is compatible with Horizon, so the 'Vault' or 'Vault Admin' tab is shown up on the left panel of the Dashboard.
 * The Dashboard of Vault is a custom dashboard customising Horizon in OpenStack cloud
 * OpenStack users with the 'vault' or 'admin' role are able to access Vault services in Dashboard
 * Tenants send HTTP request through the Dashboard of Vault to the API server of Vault as the transition of 'a' shown in the above figure, the request result will be returned to the Dashboard of Vault to show the information of parallel database instances and tenants with the same transition of 'a'

## 2. API server
The API server (vault-api) provides a RESTful API that supports JSON to provision and manage the parallel database instance.
 * Horizon web interface interact with Vault via Vault API 
 * Vault API receives HTTP request from Dashboard
 * The API interface routes the request to Trove API for provisioning and managing parallel database instances with the transition of 'c'
 * After receiving the HTTP request to get the information of tenants and parallel database instances, Vault API get the information from the backend database of Vault with the transition of 'b' and return the request result to the Dashboard of Vault with the transition of 'a'

## 3. Tenant Activity Monitor
Tenant Activity Monitor (vault-tam) collects the query logs of the parallel database to derive the activities of Tenant MPPDB and monitor the SLA guarantee violation of the consolidated Tenant MPPDB group. The consolidated Tenant MPPDB group is composed of more than one [Tenant MPPDB] (https://github.com/vault-team/vault-website/wiki/Tenant-MPPDB-driven-design(TMDD)) which belong to the same group after executing consolidation. 

 * Tenant Activity Monitor collects the query logs of the parallel database from the backend database of Vault with the transition of 'i'. 

  * From the query logs of the parallel database, the statistics derive the activities of Tenant MPPDB and write them to the backend database of Vault with the transition of 'i'

  * From the query logs of the parallel database, the consolidated Tenant MPPDB groups that violate the SLA guarantee are obtained. If the SLA guarantee of the consolidated Tenant MPPDB group is violated, Tenant Activity Monitor executes re-consolidation on that group before the next consolidation period executed by Deployment Master. Tenant Activity Monitor re-condolidates the consolidated Tenant MPPDB group by sending command to Trove API with the transition of 'c'. The command is used to remove Tenant MPPDBs from the group until the SLA guarantee of the group is recovered. Trove API authenticates the request and sends the request onwards through message bus with the transition of 'd'. Trove Task Manager handles the parallel database creation operation with the API calls to Nova and Cinder with the transition of 'g' and 'f'. Nova locates the image in Glance to create the parallel database instance with the transition of 'h'

The information of the tenant and parallel database instances will be updated in the backend database of Vault with the transition of 'i' after executing re-consolidation

## 4. Deployment Advisor
Deployment Advisor (vault-da) generates deployment plan based on the statistics obtained from the backend database of Vault.
 * The statistics will be obtained from the backend database of Vault with the transition of 'k' including the activities of Tenant MPPDB, a replication factor and the performance SLA guarantee.
 * The query status of each Tenant MPPDB at each epoch is derived from the statistics. Tenant MPPDB is analysed individually to produce the list of Tenant MPPDB which reflects the query status of Tenant MPPDB on each epoch. The query status can be defined as 0 to represents that Tenant MPPDB is inactive on this epoch. The query status is defined as 1 when Tenant MPPDB is active on this epoch.
 * Deployment Advisor finds the time percentage of the maximum number of active Tenant MPPDB of that Tenant MPPDB group, so Deployment Advisor can decide which Tenant MPPDB group need to be consolidated
 * Consolidates Tenant MPPDBs into groups based on the statistics obtained from Tenant Activity Monitor and a new list of Tenant MPPDB group is generated
 * The deployment plan is generated from the statistics and it identifies how Tenant MPPDBs consolidates into groups. Each Tenant MPPDB group will be decided to deploy on which parallel database instances. 
 * The deployment plan is transferred to Deployment Master for the plan execution with the transition of 'l'

## 5. Deployment Master
Deployment Master (vault-dm) follows the deployment plan obtained from Deployment Advisor to start the parallel database instance and deploy tenants onto them. Deployment Master executes consolidation periodically since some new tenants or existing tenants who may lead to SLA guarantee violation.
 * Comparing the list of current Tenant MPPDB group and the list of Tenant MPPDB group devised from the deployment plan, it generates a series of migration actions (i.e. MPPDBCreation, MPPDBCopy and TenantMPPDBDataMovement) in order to deploy tenants onto the parallel database instances following the deployment plan
 * The MPPDBCopy and TenantMPPDBDataMovement action are the migration actions for executing the deployment plan which may induce the conflict between the actions of Query Router and Deployment Master, therefore they will be appended to the job queue with the transition of 'n' and will be executed and managed by Deployment Master Scheduler. 
 * Deployment Master executes the migration plan to create parallel database instances by sending the request of creating parallel database instance to Trove API with the transition of 'm'
 * Deployment Master follows deployment plan to deploy tenants onto the existing or newly created parallel database instances. It sends requests of creating database user to Trove through Trove API with the transition of 'm'

## 6. Deployment Master Scheduler
Deployment Master Scheduler (vault-dmscheduler) is used to manage the migration jobs in the job queue. The scheduler determines the available migration job that could be executed in order to avoid the conflict between the actions of Query Router and Deployment Master
 * Updates the migration job status located at the head of the job queue from 'Pending' to 'Processing' through the transition of 'p'. After examining the existence of the action conflict between Query Router and Deployment Master, if there is no conflict with the current migration action, the migration job will be executed with the transition of 'o'. If the action conflict exists, the status of the migration action will be set back to 'Pending' status for the next attempt

## 7. Query Router
Query Router (vault-queryrouter) routes tenants’ query to the available parallel database instance(s) and balance the workload parallel database instances in the cluster.
 * Vault Driver (vault-driver) is a JDBC driver implementation which enables a Java application to interact with the parallel database.
 * Vault Driver enables database user to establish the JDBC connection for opening database connection and interact with it by sending SQL statement as the transition of 'u'
 * After obtaining the connection, VaultStatement enables sending SQL statement and receiving data from the parallel database 
 * The SQL statement that reads data from the parallel database returns the result set of the query as the representation of VaultResultSet

Query Router finds and connects to the available parallel database instance in response to the connection request from the JDBC application. Besides, it can also disconnect the connection of the parallel database instance in response to the disconnection request from the JDBC application
 * Stores and manages the connection id of the connection created by different database users, therefore database users do not need to create the connection for each of their SQL statement query
 * To decide which parallel database instance should be connected, the number of query executing on the parallel database instance in the group is compared to find out the workload of each parallel database instance, the parallel database instance with the lowest workload will be chosen for connection

Query Router is responsible for receiving and managing the different types of SQL statements sent from the database user
 * After the connection is built up, Query Router is able to redirect the query to the available parallel database instance
 * The SQL Select statement will be executed directly with the transition of 's' and recorded the query history into the backend database of Vault with the transition of 't'
 * The SQL non-Select statement will be appended to the job queue with the transition of 't' and will be executed by Query Router Scheduler (vault-qrscheduler)
 * Query Router checks the execution status of the SQL statement from the backend database of Vault for polling the result set of the query back to the database user

## 8. Query Router Scheduler
Query Router Scheduler (vault-qrscheduler) is used to manage the database action of the SQL non-Select statement in the job queue in order to avoid the conflict between the actions of Query Router and Deployment Master
 * Query Router Scheduler updates the database action status of the SQL non-Select statement located at the head of the job queue from 'Pending' to 'Processing' with the transition of 'r'. After examining the existence of the action conflict between Query Router and Deployment Master, if there is no conflict with the current database action, the database action will be executed with the transition of 'q'. If the conflict exists, the status of the database action will be set back to 'Pending' status for the next attempt