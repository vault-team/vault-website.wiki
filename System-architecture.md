# Vault architecture

Each OpenStack service has its own RESTful API. Vault interacts with OpenStack services through their RESTful API to avoid the reimplementation of the existing functionality. The following sections describe more about how Vault interacts with the existing OpenStack services.

Vault consists of eight main components:
 * Dashboard: is built on OpenStack's Horizon to provide a web-based user interaface for service providers and tenants.
 * API Server: is a entry point of Vault which enables other OpenStack services to interact with  Vault.
 * Tenant Activty Monitor: collects the query logs of the parallel database to derive the activities of [Tenant PDB] (https://github.com/vault-team/vault-website/wiki/Tenant-PDB-driven-design(TPDD)). It also monitors the SLA guarantee violation of the consolidated Tenant PDB group. The consolidated Tenant PDB group is composed of more than one Tenant PDB which belong to the same group after executing consolidation
 * Deployment Advisor: generates deployment plan based on the activities of Tenant PDB, replication factor and the performance SLA guarantee obtained from Tenant Activity Monitor
 * Deployment Master: executes the deployment plan obtained from Deployment Advisor
 * Deployment Master Scheduler: manage the migration jobs in the job queue. The scheduler determines the available migration job that could be executed in order to avoid the action conflict between the actions of Query Router and Deployment Master.
 * Query Router: routes tenants’ query to the available parallel database instance(s) and balance the workload of the parallel database instance(s) in the cluster
 * Query Router Scheduler: manage the database action of the SQL non-Select statement stored in the job queue in order to avoid the action conflict between the actions of Query Router and Deployment Master

## 1. Dashboard
Vault Dashboard (vault-dashboard) is built on Horizon to provide a web-based user interface for Vault services. Horizon is a web-based OpenStack's Dashboard that provides an interface for service providers and tenants. The interface enables service providers configuring OpenStack environment settings like setting tenant quotas on CPU and memory usage. The interface also enables tenants provisioning and managing virtual machines.

<p align="center"><img src="https://github.com/vault-team/vault-website/blob/master/guide_img/vault_dashboard.png" width="600" height="300"></p>

<p align="center">Figure 1: Dashboard of Vault with Vault tab</p>

<p align="center"><img src="https://github.com/vault-team/vault-website/blob/master/guide_img/vault_admin_dashboard.png" width="600" height="300" align="center"></p>

<p align="center">Figure 2: Dashboard of Vault with Vault Admin tab</p>

 * Tenants are able to access Vault services through the Vault tab as shown in the Figure 1. Service providers are able to access Vault services through the Vault Admin tab as shown in the Figure 2. 

<p align="center"><img src="https://github.com/vault-team/vault-website/blob/master/guide_img/dashboard.png" width="900" height="530"></p>

<p align="center">Figure 3: Authentication process</p>

 * Tenants and service providers also need to provide credentials to login Horizon and the credentials will be validated with Keystone as shown in the Figure 3. Keystone authenticates the credentials of tenants or service providers before they access Vault and other OpenStack services.
 * From the Figure 3, a tenant sends a request of creating a parallel database instance with the authentication credentials to Vault. More specifically, the API server of Vault receives the request with credentials and then authenticates the credentials with Keystone to permit the tenant accessing Vault services. 
 * The information returned from the backend database of Vault will be displayed on Vault Dashboard to show the information about tenants and parallel database instances as shown in the Figure 1 and 2.

## 2. API server
The API server of Vault (vault-api) provides a RESTful API that enables other OpenStack services to interact with  Vault.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create-parallel-database-instances.png" width="900" height="530" align="center"></p> 

<p align="center">Figure 4: Workflow of creating parallel database instances</p>

 * The API server of Vault authenticates the request and routes the request received from Vault Dashboard to Trove. Trove allows tenants provisioning and managing database instances in OpenStack cloud and database instance is a database running inside a virtual machine. For example, Vertica database instance is a Vertica database running inside a virtual machine. Specifically, the API server of Vault invokes the API server of Trove (trove-api) to create cluster as shown in the Figure 4. 
 * The API server of Trove authenticates the credentials of the request with Keystone and makes the creating cluster API call onward into the message bus.
 * Trove Task Manager (trove-taskmanager) which listens to the message bus will be invoked to create cluster.  
  * Trove Task Manager makes API call to Nova to create cluster which is a group of virtual machines, Nova supports the deployment and management of virtual machines in OpenStack cloud.
  * Trove Task Manager also makes API call to Cinder to create a persistent base storage and mount the persistent base storage on virtual machines. Cinder provides persistent base storage or additional storage to virtual machines. 
 * Nova locates the virtual machine image in Glance to create virtual machines, Glance holds the virtual machine image which typically is a qcow2, ISO or img file. The virtual machine image contains an operating system, so Glance delivers the virtual machine image to Nova during creating virtual machines. Nova also requests Neutron to attach virtual machines to network, Neutron provides a variety of networking options for OpenStack cloud like router, firewall and DHCP server. For example, Neutron enables a tenant to assign a floating IP address to a virtual machine. 
 * Trove Task Manager leaves prepare message to message bus. Trove Guest Agent listens to the prepare message to install and configure the database engine in the cluster and the parallel database instance is created.

 * The API server of Vault is able to handle the request of obtaining the information of tenants and parallel database instances. The API server of Vault gets the information from the backend database of Vault and returns the request result to Vault Dashboard

## 3. Tenant Activity Monitor
Tenant Activity Monitor (vault-tam) collects the query logs of the parallel database to derive the activities of [Tenant PDB] (https://github.com/vault-team/vault-website/wiki/Tenant-PDB-driven-design(TPDD)). It also monitors the SLA guarantee violation of the consolidated Tenant PDB group. The consolidated Tenant PDB group is composed of more than one Tenant PDB which belong to the same group after executing consolidation. 

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/consolidation.png" width="820" height="430" align="center"></p> 

<p align="center">Figure 5: Workflow of consolidation</p>

 * Tenant Activity Monitor collects the query logs of the parallel database from the backend database of Vault
  * The query logs derive the activities of each Tenant PDB. The activities of each Tenant PDB is transferred to Deployment Advisor for generating deployment plan
  * From the query logs of parallel databases, the consolidated Tenant PDB groups which violate the SLA guarantee are obtained. Tenant Activity Monitor executes re-consolidation on those groups before the next consolidation period executed by Deployment Master. 
 * Tenant Activity Monitor re-consolidates the Tenant PDB group by invoking Trove API to create cluster as mentioned in the previous section of API server. It also appends the migration actions to the backend database of Vault to deploy tenants onto the newly created cluster. Therefore, the SLA guarantee of all consolidated Tenant PDB groups are met
 * The information of tenants and parallel database instances will be updated in the backend database of Vault after executing re-consolidation

## 4. Deployment Advisor
Deployment Advisor (vault-da) generates deployment plan based on the activities of Tenant PDB, replication factor and the performance SLA guarantee obtained from Tenant Activity Monitor.
 * The activities of Tenant PDB reflect the query status of each Tenant PDB at those epochs. The query status can be defined as 0 to represents that Tenant PDB is inactive in this epoch. The query status is defined as 1 when Tenant PDB is active in this epoch.
 * Deployment Advisor finds the time percentage of the maximum number of active Tenant PDB of each Tenant PDB group, so Deployment Advisor can decide which Tenant PDB group need to be consolidated
 * The deployment plan identifies how Tenant PDBs consolidates into groups. Each Tenant PDB group will be decided to deploy on which parallel database instances. 
 * The deployment plan is created and transferred to Deployment Master for execution

## 5. Deployment Master
Deployment Master (vault-dm) executes the deployment plan obtained from Deployment Advisor. It creates parallel database instances and deploys tenants onto the existing or newly created parallel database instances. Deployment Master executes consolidation periodically since some new tenants or existing tenants who may lead to SLA guarantee violation in their group.
 * According to the deployment plan, Deployment Master invokes the API server of Trove to create cluster as mentioned in the previous section of API server
 * According to the deployment plan, Deployment Master generates a series of migration actions like PDBCreation, PDBCopy and TenantPDBDataMovement (More details about migration actions will be discussed [here](https://github.com/vault-team/vault-website/wiki/Vault-migration-model)). The migration actions deploy tenants onto the parallel database instances following the deployment plan
 * The PDBCopy and TenantPDBDataMovement action are the migration actions for executing the deployment plan. Both migration actions may induce the conflict between the actions of Query Router and Deployment Master. Therefore they will be appended to the job queue and will be executed and managed by Deployment Master Scheduler. The backend database of Vault is used to act as a job queue for managing database actions and migration actions

## 6. Deployment Master Scheduler
Deployment Master Scheduler (vault-dmscheduler) is used to manage the migration jobs in the job queue. The scheduler determines the available migration job that could be executed in order to avoid the action conflict between the actions of Query Router and Deployment Master. Please visit the following link for the details of handling the action conflict between the actions of Query Router and Deployment Master.  
[https://github.com/vault-team/vault-website/wiki/Vault-migration-model](https://github.com/vault-team/vault-website/wiki/Vault-migration-model)
 * Updates the status of a migration job located at the head of the job queue from 'Pending' to 'Processing' as shown in the Figure 5
 *  After examining the existence of the action conflict between Query Router and Deployment Master, the migration job will be executed if no action conflict is detected. For example, the migration action of PDBCopy is examined to be available for execution. Then Deployment Master Scheduler sends the migration action of PDBCopy to the corresponding cluster. If the action conflict exists, the status of the migration action will be set back to 'Pending' status in the backend database of Vault for the next inspection attempt

## 7. Query Router
Query Router (vault-queryrouter) routes tenants’ query to the available parallel database instance(s) and balance the workload of the parallel database instance(s) in the cluster.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/query.png" width="820" height="430" align="center"></p> 

<p align="center">Figure 6: Workflow of query execution</p>

 * Vault Driver (vault-driver) is a JDBC driver implementation which enables database users' JDBC application to interact with the parallel database.
 * Vault Driver enables database users to establish database connection and interact with it by sending SQL statements

Query Router connects to the available parallel database instance(s) in response to the connection request sent from the JDBC application. Besides, it can also disconnect the connection from the parallel database instance(s) in response to the disconnection request sent from the JDBC application
 * Stores and manages the connection id of the connection created by different database users, therefore database users do not need to create the connection for each of their SQL statement query
 * To decide which parallel database instance should be connected, the number of query executing on each parallel database instance in the group is compared to find out the workload of each parallel database instance, the parallel database instance with the lowest workload will be chosen for connection

Query Router is responsible for handling different types of SQL statements sent from database users. Query Router is able to redirect the query to the available parallel database instance(s) as shown in the Figure 6
 * The SQL Select statement is sent to the parallel database instance directly for query execution and recorded the query history into the backend database of Vault
 * The SQL non-Select statement will be appended to the job queue and will be executed by Query Router Scheduler (vault-qrscheduler)

## 8. Query Router Scheduler
Query Router Scheduler (vault-qrscheduler) is used to manage the database action of the SQL non-Select statement stored in the job queue in order to avoid the action conflict between the actions of Query Router and Deployment Master. Please visit the following link for the details of handling the action conflict between the actions of Query Router and Deployment Master.  
[https://github.com/vault-team/vault-website/wiki/Vault-migration-model](https://github.com/vault-team/vault-website/wiki/Vault-migration-model)
 * Query Router Scheduler updates the status of a database action located at the head of the job queue from 'Pending' to 'Processing' as shown in the Figure 6
 * After examining the existence of the action conflict between Query Router and Deployment Master, the database action will be executed if no action conflict is detected. For example, the SQL Insert query is examined to be available for execution. Then Query Router Scheduler sends the SQL Insert query to the corresponding cluster. If the action conflict exists, the status of the database action will be set back to 'Pending' status in the backend database of Vault for the next inspection attempt