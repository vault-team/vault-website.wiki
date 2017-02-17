# Vault architecture

Each OpenStack service has its own RESTful API. Vault interacts with OpenStack services through their RESTful API to avoid the reimplementation of the existing functionality. The following sections introduce the components of Vault and then describe more about how Vault interacts with [Trove](http://docs.openstack.org/developer/trove/) (provisioning and managing database instances in OpenStack cloud) and OpenStack.

Vault consists of seven main components:
 * Dashboard: is built on OpenStack's [Horizon](https://wiki.openstack.org/wiki/Horizon) (OpenStack default web-based dashboard). Service providers and tenants can monitor, provision and manage the parallel database instances through Vault's Dashboard.

 * Backend Database: stores information about tenants and parallel database instances including query history (tracks all SQL statements) of Tenant PDBs.

 * API Server: is an entry point of Vault which enables tenants and service providers to use the services of Vault. It authenticates the credentials of tenants and service providers against OpenStack's [Keystone](http://docs.openstack.org/developer/keystone) (authenticates the credentials to permit the use of the service of Vault, Trove and OpenStack) to permit accessing Vault services.

 * Tenant Activity Monitor: collects the query history of Tenant PDBs from Vault's backend database to derive Tenant PDB activities. Tenant PDB activities describe the query activity of each Tenant PDB within parallel database instances in a particular time period. The information including Tenant PDB activities will be passed to Vault's Deployment Advisor for further processing.

 * Deployment Advisor: generates deployment plan which includes cluster design and Tenant PDB placement. The cluster design describes how the machine nodes in the cluster area arranged into groups. Tenant PDB placement specifies which parallel database instances a Tenant PDB should be deployed on. Based on Tenant PDB activities, a replication factor R (specified by service providers for high availability) and performance SLA guarantee P (specified by service providers which ensures Tenant PDBs can still meet their SLA for a P% after consolidation), the deployment plan is generated and passed to Vault's Deployment Master. 

 * Deployment Master: executes consolidation following the deployment plan received from Vault's Deployment Advisor. A consolidation process is composed of a series of migration actions (consolidation-processing action), database replication and database transfer. Database replication replicates the parallel database instance into replicas in the cluster to ensure high availability and load balancing. Database transfer shifts a Tenant PDB's data to other parallel database instances to ensure the SLA for that Tenant PDB is met. The order of the migration actions is dependent that may lead to action conflict and destroy the data consistency of parallel database instances. Vault's Deployment Master creates parallel database instances and then creates migration actions for deploying Tenant PDBs onto parallel database instances following the deployment plan. Therefore, Vault's Deployment Master records the migration actions into Vault's backend database and then examines an available migration action that could be executed without any action conflict periodically. 

 * Query Router: routes database users’ query to the available parallel database instance(s) and balance the workload of the parallel database instance(s) in the cluster. A database action (SQL queries executing in the parallel database that sent by database users excluding Select SQL queries) may cause the action conflict with other executing database actions or migration actions and lead to data inconsistency of parallel database instances. Vault's Query Router examines an available database action that could be executed without any action conflict periodically.

Four workflow examples demonstrate the interaction between Vault, Trove and OpenStack which are (1) Create a parallel database instance, (2) When performance SLA guarantee of Tenant PDBs is violated, (3a) When a database user sends query request - SQL Select query and (3b) When database user sends query request - SQL Insert query.

## 1. Create a parallel database instance

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create-parallel-database-instances.png" width="980" height="520" align="center"></p> 
<p align="center">Figure 1: Workflow of creating parallel database instances</p>

 1. Tenants and service providers provide authentication credentials to log in Vault's Dashboard. 
 2. The credentials received from Vault's Dashboard will be validated against OpenStack's Keystone. 
 3. A tenant requests to create a parallel database instance through Vault's Dashboard. 
 4. Vault's Dashboard invokes Vault's API server to create a parallel database instance
 5. Vault's API server authenticates the credentials of the request against OpenStack's Keystone to permit that tenant accessing Vault services. 
 6. Vault's API server sends the request of creating a parallel database instance to Trove. Specifically, Vault 's API server invokes Trove's API server to create cluster. 
 7. Trove's API server authenticates the credentials against OpenStack's Keystone to permit that tenant accessing Trove services.
 8. Trove's API server makes the create cluster API call onward into the Trove's message bus (coordinates the exchange of information among Trove's API server, Trove's Task Manager, and Trove's Guest Agent).
 9. Trove's Task Manager listens to Trove's message bus. It receives the create cluster API call to start the cluster creation procedure.  
 10. Trove's Task Manager makes API call to OpenStack's [Nova](http://docs.openstack.org/developer/nova/) (supports the deployment and management of virtual machines in OpenStack cloud) to create cluster. 
 11. OpenStack's Nova locates the virtual machine image in OpenStack's [Glance](http://docs.openstack.org/developer/glance/) (holds the virtual machine image which typically is a qcow2, ISO or img file) to create virtual machines. The virtual machine image contains an operating system, so OpenStack's Glance delivers the virtual machine image to OpenStack's Nova during creating virtual machines. 
 12. OpenStack's Nova also requests OpenStack's [Neutron](http://docs.openstack.org/developer/neutron/) (provides a variety of networking options for OpenStack cloud like router, firewall and DHCP server) to attach virtual machines to network. 
 13. Trove's Task Manager makes API call to OpenStack's [Cinder](http://docs.openstack.org/developer/cinder/) (provides persistent base storage or additional storage to virtual machines) to create a persistent base storage and mount the persistent base storage on virtual machines.
 14. Trove's Task Manager leaves a prepare message (invokes Trove's Guest Agent to install and configure the database engine in its virtual machine) to Trove's message bus. 
 15. Trove's Guest Agent(s) listen(s) to Trove's message bus. It receives the prepare message to install and configure the database engine in virtual machine(s).
 16. The parallel database instance is created and Vault's API server updates the parallel database instance information in Vault's backend database.

Other supplements：  
Trove's Conductor listens to Trove's message bus and receives the heartbeat message (information about the database instance including the status of the database instance) from Trove's Guest Agent. Trove's Conductor receives the heartbeat message and updates the status of the parallel database instance in Trove's backend database.
 
## 2. When performance SLA guarantee of Tenant PDBs is violated

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/consolidation.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 2: Workflow of when performance SLA guarantee of Tenant PDBs is violated</p> 

 1. Vault's Tenant Activity Monitor collects the query history of Tenant PDBs from Vault's backend database and derives Tenant PDB activities.
 2. The information will be transferred to Vault's Deployment Advisor including performance SLA guarantee, replication factor and Tenant PDB activities.
 3. Vault's Deployment Advisor generates deployment plan based on the information received from Vault's Tenant Activity Monitor. The deployment plan identifies how Tenant PDBs deploy on parallel database instances. The generated deployment plan will be transferred to Vault's Deployment Master for further execution.
 4. Vault's Deployment Master invokes Trove's API server to create cluster.
 5. Trove's API server authenticates the credentials against OpenStack's Keystone to permit that tenant accessing Trove services.
 6. Trove's API server makes the create cluster API call onward into the Trove's message bus (coordinates the exchange of information among Trove's API server, Trove's Task Manager, and Trove's Guest Agent).
 7. Trove's Task Manager listens to Trove's message bus. It receives the create cluster API call which will be invoked to create cluster.  
 8. Trove's Task Manager makes API call to OpenStack's [Nova](http://docs.openstack.org/developer/nova/) (supports the deployment and management of virtual machines in OpenStack cloud) to create cluster.  
 9. OpenStack's Nova locates the virtual machine image in OpenStack's [Glance](http://docs.openstack.org/developer/glance/) (holds the virtual machine image which typically is a qcow2, ISO or img file) to create virtual machines. The virtual machine image contains an operating system, so OpenStack's Glance delivers the virtual machine image to OpenStack's Nova during creating virtual machines. 
 10. OpenStack's Nova also requests OpenStack's [Neutron](http://docs.openstack.org/developer/neutron/) (provides a variety of networking options for OpenStack cloud like router, firewall and DHCP server) to attach virtual machines to network. 
 11. Trove's Task Manager makes API call to OpenStack's [Cinder](http://docs.openstack.org/developer/cinder/) (provides persistent base storage or additional storage to virtual machines) to create a persistent base storage and mount the persistent base storage on virtual machines.
 12. Trove's Task Manager leaves a prepare message (invokes Trove's Guest Agent to install and configure the database engine in its virtual machine) to Trove's message bus. 
 13. Trove's Guest Agent(s) listen(s) to Trove's message bus. It receives the prepare message to install and configure the database engine in virtual machine(s).
 14. The parallel database instance is created and Vault's Deployment Master updates the parallel database instance information in Vault's backend database.
 15. Vault's Deployment Master executes consolidation by generating a series of migration actions. The migration actions may induce action conflict, therefore those migration actions will be recorded into Vault's backend database. 
 16. Updates the status of a migration action from 'Pending' to 'Processing' in Vault's backend database.
 17. Vault's Deployment Master examines that migration action in order to avoid the action conflict. The migration action could be executed if no action conflict is detected. In this case, Vault's Deployment Master obtains the database replication since database replication is examined to be available for execution. If the action conflict exists, the status of the migration action will be set back to 'Pending' status in Vault's backend database for the next inspection attempt
 18. Vault's Deployment Master sends the migration action of database replication to the parallel database instances for execution. 

## 3. When a database user sends query request
### a. Query request with SQL Select query
<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/select_query.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 3: Workflow of a database user sends a SQL Select query</p>

 1. With Vault's JDBC Driver, a database user establishes the database connection and sends SQL Select statement to Vault's Query Router. Vault's Query Router identifies the database user's cluster and checks the amount of query executions on each parallel database instance in the same cluster. The fewer query executions on the parallel database instance, the lower workload it will be. The parallel database instance with the lowest workload in the cluster will be chosen for the database connection.
 2. Vault's backend database records the SQL Select statement to keep track of the query history of Tenant PDB.
 3. Vault's Query Router routes the SQL Select statement to the parallel database instance chosen in the first step.

### b. Query request with SQL non-Select query
<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/insert_query.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 4: Workflow of a database user sends a SQL Insert query</p>

 1. With Vault's JDBC Driver, a database user establishes the database connections and sends a SQL Insert statement to Vault's Query Router. Vault's Query Router identifies the database user's cluster and establishes the database connections for all parallel database instances in that cluster.

 2. Vault's Query Router appends the SQL Insert statement to Vault's backend database for recording the action information.

 3. Vault's backend database records the SQL Select statement to keep track of the query history of Tenant PDB.
 
 4. Updates the status of a database action from 'Pending' to 'Processing' in Vault's backend database.

 5. Vault's Query Router examines an available database action that could be executed in order to avoid the action conflict. The database action will be executed if no action conflict is detected. For example, the SQL Insert query is examined to be available for execution. Then Vault's Query Router sends the SQL Insert query to the relative cluster. If the action conflict exists, the status of the database action will be set back to 'Pending' status in Vault's backend database for the next inspection attempt. Please visit the following link for the details of handling the action conflict.  
[https://github.com/vault-team/vault-website/wiki/Vault-migration-model](https://github.com/vault-team/vault-website/wiki/Vault-migration-model)