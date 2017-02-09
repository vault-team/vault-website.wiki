# Vault architecture

Each OpenStack service has its own RESTful API. Vault interacts with OpenStack services through their RESTful API to avoid the reimplementation of the existing functionality. The following sections introduce the components of Vault and then describe more about how Vault interacts with Trove and OpenStack.

Vault consists of nine main components:
 * Dashboard: is built on OpenStack's [Horizon](https://wiki.openstack.org/wiki/Horizon) (provides default web-based dashboard). Service providers and tenants can monitor, provision and manage the parallel database instances through Vault's Dashboard.

 * Backend Database: stores information about tenants and parallel database instances including query history (tracks all SQL statements) of tenants. Vault's backend database also acts as a FIFO (First In, First Out) Vault's job queue to hold migration actions (actions for executing consolidation) and database actions (actions for updating the parallel database) for further processing.

 * API Server: is an entry point of Vault which enables tenants and service providers to use the services of Vault. It authenticates the credentials of tenants and service providers against OpenStack's [Keystone](http://docs.openstack.org/developer/keystone) (authenticates the credentials to permit the use of the service of Vault, Trove and OpenStack) to permit accessing Vault services.

 * Tenant Activity Monitor: collects the query history of tenants in Vault's backend database to derive the activities of [Tenant PDB](https://github.com/vault-team/vault-website/wiki/Tenant-PDB-driven-design(TPDD))s (Tenant PDB represents a tenant who owns a particular cluster). The activities of Tenant PDBs describes the query status of a tenant within a particular cluster in epochs. Specifically, the query status of a tenant in the k-th epoch is 1 if the tenant is active within the particular cluster in the k-th epoch. Otherwise, the query status is 0. The information including the activities of Tenant PDBs will be passed to Vault's Deployment Advisor for further processing.

 * Deployment Advisor: generates deployment plan (guides how to deploy Tenant PDBs onto parallel database instances) based on the activities of Tenant PDBs, a replication factor R (specified by service providers for high availability) and performance service level agreement(SLA) guarantee P (specified by service providers which ensures Tenant PDBs can still meet their SLA for a P% after consolidation). The deployment plan includes cluster (a group of parallel database instances) design and Tenant PDB placement. The cluster design describes how the machine nodes in the cluster area arranged into groups. The Tenant PDB placement specifies which parallel database instances a Tenant PDB should be deployed on.

 * Deployment Master: executes the deployment plan received from Vault's Deployment Advisor. It creates parallel database instances and deploys Tenant PDBs onto parallel database instances following the deployment plan. 

 * Deployment Master Scheduler: maintains Vault's job queue as the pool of migration actions available for it to run. A migration action may induce the conflict with another migration action or database action. Vault's Deployment Master Scheduler examines the available migration action that could be executed to avoid the action conflict. 

 * Query Router: routes database users’ query to the available parallel database instance(s) and balance the workload of the parallel database instance(s) in the cluster

 * Query Router Scheduler: maintains Vault's job queue as the pool of database actions available for it to run. A database action may induce the conflict with another database action or migration action. Vault's Query Router Scheduler examines the available database action that could be executed to avoid the action conflict.

Four workflow examples demonstrate the interaction between Vault, Trove and OpenStack which are (1) Create parallel database instances, (2) Consolidation, (3) Query Routing - SQL Select statement (4) Query Routing - SQL non-Select statement.

## 1. Create parallel database instances

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create-parallel-database-instances.png" width="980" height="560" align="center"></p> 
<p align="center">Figure 4: Workflow of creating parallel database instances</p>

 * Tenants and service providers need to provide authentication credentials to log in Vault's Dashboard. The credentials will be validated against OpenStack's Keystone. 

 * A tenant sends a request of creating a parallel database instance to Vault through Vault's Dashboard. More specifically, Vault's API server receives the request and authenticates the credentials against OpenStack's Keystone to permit the tenant accessing Vault services. Then, Vault's API server sends the request to [Trove] (http://docs.openstack.org/developer/trove/) (allows provisioning and managing database instances in OpenStack cloud, database instance is a database running inside a virtual machine). Specifically, Vault 's API server invokes Trove's API server to create cluster. 

 * Trove's API server authenticates the credentials against OpenStack's Keystone and makes the create cluster API call onward into the Trove's message bus (allows interaction between Trove's API server, Trove's Task Manager, and Trove's Guest Agent).

 * Trove's Task Manager which listens to Trove's message bus will be invoked to create cluster.  
  * Trove's Task Manager makes API call to OpenStack's [Nova](http://docs.openstack.org/developer/nova/) (supports the deployment and management of virtual machines in OpenStack cloud) to create cluster.
  * Trove's Task Manager also makes API call to OpenStack's [Cinder](http://docs.openstack.org/developer/cinder/) (provides persistent base storage or additional storage to virtual machines) to create a persistent base storage and mount the persistent base storage on virtual machines. 
  * OpenStack's Nova locates the virtual machine image in OpenStack's [Glance](http://docs.openstack.org/developer/glance/) (holds the virtual machine image which typically is a qcow2, ISO or img file) to create virtual machines. The virtual machine image contains an operating system, so OpenStack's Glance delivers the virtual machine image to OpenStack's Nova during creating virtual machines. OpenStack's Nova also requests OpenStack's [Neutron](http://docs.openstack.org/developer/neutron/) (provides a variety of networking options for OpenStack cloud like router, firewall and DHCP server) to attach virtual machines to network. 
 * Trove's Task Manager leaves a prepare message (invokes Trove's Guest Agent to install and configure the database engine in its virtual machine) to Trove's message bus. Trove's Guest Agent(s) listen(s) to the prepare message to install and configure the database engine in virtual machine(s). Therefore, the parallel database instance is created and Vault's API server updates the parallel database instance information in Vault's backend database.

 * Trove's Conductor listens to Trove's message bus and receives the heartbeat message (contains the information about the database instance including the status of the database instance) from Trove's Guest Agent. Trove's Conductor receives the heartbeat message and updates the status of the parallel database instance in Trove's backend database.
 
## 2. Consolidation

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/consolidation.png" width="820" height="430" align="center"></p> 
<p align="center">Figure 5: Workflow of consolidation</p> 

 * Vault's Tenant Activity Monitor collects the query history of tenants from Vault's backend database. The query history of tenants derives the activities of Tenant PDBs and it will be transferred to Vault's Deployment Advisor.

 * Vault's Deployment Advisor generates deployment plan based on the activities of Tenant PDBs, replication factor and the performance SLA guarantee. The deployment plan identifies how Tenant PDBs deploy on parallel database instances. The generated deployment plan will be transferred to Deployment Master for further execution.

 * Vault's Deployment Master executes consolidation following the deployment plan. It creates parallel database instances and deploys tenants onto the parallel database instances. Vault's Deployment Master executes consolidation periodically since some new tenants or existing tenants who may lead to SLA guarantee violation in their group.
   * Vault's Deployment Master invokes Trove's API server to create cluster as mentioned in the workflow of creating a parallel database instance
   * Vault's Deployment Master generates a series of [migration actions](https://github.com/vault-team/vault-website/wiki/Vault-migration-model) like parallel database instance creation, database replication and database transfer. The migration actions deploy tenants onto the parallel database instances following the deployment plan
   * The database replication action and the database transfer action are the migration actions for executing the deployment plan. Both migration actions may induce the action conflict. Therefore, those migration actions will be appended to Vault's job queue and will be scheduled and executed by Vault's Deployment Master Scheduler. 

 * Vault's Deployment Master Scheduler schedules the migration actions in Vault's job queue. The scheduler examines the available migration action that could be executed in order to avoid the action conflict. Please visit the following link for the details of handling the action conflict between migration actions and database actions.  
[https://github.com/vault-team/vault-website/wiki/Vault-migration-model](https://github.com/vault-team/vault-website/wiki/Vault-migration-model)
 * Vault's Deployment Master Scheduler examines a migration action located at the head of Vault's job queue and updates the status of the migration action from 'Pending' to 'Processing'. The migration action will be executed if no action conflict is detected. For example, the database replication is examined to be available for execution. Then Vault's Deployment Master Scheduler sends the database replication action to the relative cluster. If the action conflict exists, the status of the migration action will be set back to 'Pending' status in Vault's backend database for the next inspection attempt

## 3. Query Routing - SQL Select statement
<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/select_query.png" width="820" height="430" align="center"></p> 
<p align="center">Figure 6: Workflow of SQL Select query execution</p>

 * Vault's JDBC Driver enables database users to interact with parallel databases. With Vault's JDBC Driver, a database user establishes the database connection and sends SQL Select statement to Vault's Query Router.

 * Vault's Query Router checks the amount of query executions on each parallel database instance in the same cluster. The fewer query executions on the parallel database instance, the lower workload it will be. The parallel database instance with the lowest workload in the cluster will be chosen for the database connection.

 * Vault's Query Router routes the SQL Select statement to the parallel database instance with the lowest workload. It also records the query history of the tenant into Vault's backend database.

## 4. Query Routing - SQL non-Select statement
<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/insert_query.png" width="820" height="430" align="center"></p> 
<p align="center">Figure 6: Workflow of SQL Insert query execution</p>

 * With Vault's JDBC Driver, a database user establishes the database connection and sends a SQL Insert statement to Vault's Query Router. Vault's Query Router appends the SQL Insert statement to Vault's job queue for scheduling.

* Vault's Query Router Scheduler schedules the database action of the SQL non-Select statement in Vault's job queue. The scheduler examines the available database action that could be executed in order to avoid the action conflict.
 Please visit the following link for the details of handling the action conflict.  
[https://github.com/vault-team/vault-website/wiki/Vault-migration-model](https://github.com/vault-team/vault-website/wiki/Vault-migration-model)

 * Examines a database action located at the head of Vault's job queue and updates the status of the database action from 'Pending' to 'Processing'

 * The database action will be executed if no action conflict is detected. For example, the SQL Insert query is examined to be available for execution. Then Vault's Query Router Scheduler sends the SQL Insert query to the relative cluster. If the action conflict exists, the status of the database action will be set back to 'Pending' status in Vault's backend database for the next inspection attempt