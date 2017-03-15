# Vault architecture

Each OpenStack service has its own RESTful API. Vault interacts with OpenStack services through their RESTful API to avoid the reimplementation of the existing functionality. The following sections introduce the components of Vault and then describe more about how Vault interacts with [Trove](http://docs.openstack.org/developer/trove/) (provisioning and managing database instances in OpenStack cloud) and OpenStack.

Vault consists of seven main components:
 * Dashboard: is built on OpenStack's [Horizon](https://wiki.openstack.org/wiki/Horizon) (OpenStack default web-based dashboard). Service providers and tenants can monitor, provision and manage the parallel database instances through Vault's Dashboard.

 * Backend Database: stores information about tenants and parallel database instances including query history (tracks all SQL queries) of each tenant.

 * API Server: is an entry point of Vault which enables tenants and service providers to use the services of Vault. It authenticates the credentials of tenants and service providers against OpenStack's [Keystone](http://docs.openstack.org/developer/keystone) (authenticates the credentials to permit the use of the service of Vault, Trove and OpenStack) to permit accessing Vault services.

 * Tenant Activity Monitor: collects the query history of tenants from Vault's backend database to derive the activities of each tenant. Tenant activities describe the query activities of each tenant on parallel database instance(s) in a particular time period. The information including tenant activities will be passed to Vault's Deployment Advisor for further processing.

 * Deployment Advisor: generates deployment plan which includes cluster design and tenant placement. The cluster design describes how the machine nodes in the cluster are arranged into groups. Tenant placement specifies which parallel database instance(s) a tenant should be deployed on. Based on tenant activities, a replication factor R (specified by service providers for high availability) and performance SLA guarantee P (specified by service providers which ensure all the tenants can still meet their SLA for a P% after consolidation), the deployment plan is generated and passed to Vault's Deployment Master. 

 * Deployment Master: executes consolidation following the deployment plan devised by Vault's Deployment Advisor. Vault's Deployment Master creates parallel database instances first and then creates deployment jobs for deploying tenants onto parallel database instances following the deployment plan. Vault's Deployment Master checks the processing query jobs (SQL IUD queries executing on the parallel database) with Vault's Query Router before executing the deployment job to avoid job conflict.  Please visit the following link for the details of managing the job conflict: [https://github.com/vault-team/vault-website/wiki/How-Vault-executes-consolidation%3F#how-to-avoid-job-conflict-during-executing-consolidation](https://github.com/vault-team/vault-website/wiki/How-Vault-executes-consolidation%3F#how-to-avoid-job-conflict-during-executing-consolidation)

 * Query Router: determines a query should be routed to which parallel database instance(s). SQL queries are divided into two major categories: SQL SELECT query and SQL IUD query. Vault's Query Router routes queries based on different categories of SQL query. 
   * For read-only query, Vault's Query Router computes the workload of each parallel database instance in the group by counting the number of processing queries in each parallel database instance. The fewer processing queries the parallel database instance has, the lower workload of the parallel database instance will be. The read-only query would be routed to the parallel database instance with the lowest workload in order to ensure load balancing. 
   * For update query, Vault's Query Router routes the update query to all database instances in the group. More specifically, Vault's Query Router checks the processing deployment jobs with Vault's Deployment Master before routing the query to all parallel database instances in the group. This can resolve job conflict between deployments jobs and query jobs to ensure the data consistency among the group.

Below are four workflow examples demonstrate the interaction between Vault, Trove and OpenStack which are (1) Create a parallel database instance, (2) When performance SLA guarantee of a tenant is violated, (3) When a database user sends query request.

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
 13. Trove's Task Manager makes API call to OpenStack's [Cinder](http://docs.openstack.org/developer/cinder/) (provides persistent base storage or additional storage to virtual machines) to create a persistent base storage and mounts the persistent base storage on virtual machines.
 14. Trove's Task Manager leaves a preparation message (invokes Trove's Guest Agent to install and configure the database engine in its virtual machine) to Trove's message bus. 
 15. Trove's Guest Agent(s) listen(s) to Trove's message bus. It receives the prepare message to install and configure the database engine in virtual machine(s).
 16. The parallel database instance is created and Vault's API server updates the parallel database instance information in Vault's backend database.

Other supplements：  
Trove's Conductor listens to Trove's message bus and receives the heartbeat message (information about the database instance including the status of the database instance) from Trove's Guest Agent. Trove's Conductor receives the heartbeat message and updates the status of the parallel database instance in Trove's backend database.
 
## 2. When performance SLA guarantee of tenants is violated
Vault's Deployment Master executes consolidation based on the deployment plan when the performance SLA guarantee of tenants is violated. The (re)-consolidation process involves two steps:
 * Database migration
   * Shipping a tenant's data from the source to the destination [parallel database instance]

 * Database replication
   * replicates tenants' data to maintain multiple data copies in the cluster.

### a. Meet the replication factor for high availability
<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/consolidation.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 2: Workflow of when performance SLA guarantee of a tenant is violated</p> 

 1. Vault's Tenant Activity Monitor collects the query history of tenants from Vault's backend database and derives tenant activities on their parallel database instance(s).
 2. The information will be transferred to Vault's Deployment Advisor including performance SLA guarantee, replication factor and tenant activities.
 3. Vault's Deployment Advisor generates deployment plan based on the information received from Vault's tenant Activity Monitor. The deployment plan identifies how the tenants deploy on parallel database instances. The generated deployment plan will be transferred to Vault's Deployment Master for further execution.
 4. Vault's Deployment Master invokes Trove's API server to create cluster.
 5. Trove's API server authenticates the credentials against OpenStack's Keystone to permit that tenant accessing Trove services.
 6. Trove's API server makes the create cluster API call onward into the Trove's message bus (coordinates the exchange of information among Trove's API server, Trove's Task Manager, and Trove's Guest Agent).
 7. Trove's Task Manager listens to Trove's message bus. It receives the create cluster API call which will be invoked to create cluster.  
 8. Trove's Task Manager makes API call to OpenStack's [Nova](http://docs.openstack.org/developer/nova/) (supports the deployment and management of virtual machines in OpenStack cloud) to create cluster.  
 9. OpenStack's Nova locates the virtual machine image in OpenStack's [Glance](http://docs.openstack.org/developer/glance/) (holds the virtual machine image which typically is a qcow2, ISO or img file) to create virtual machines. The virtual machine image contains an operating system, so OpenStack's Glance delivers the virtual machine image to OpenStack's Nova during creating virtual machines. 
 10. OpenStack's Nova also requests OpenStack's [Neutron](http://docs.openstack.org/developer/neutron/) (provides a variety of networking options for OpenStack cloud like router, firewall and DHCP server) to attach virtual machines to network. 
 11. Trove's Task Manager makes API call to OpenStack's [Cinder](http://docs.openstack.org/developer/cinder/) (provides persistent base storage or additional storage to virtual machines) to create a persistent base storage and mounts the persistent base storage on virtual machines.
 12. Trove's Task Manager leaves a preparation message (invokes Trove's Guest Agent to install and configure the database engine in its virtual machine) to Trove's message bus. 
 13. Trove's Guest Agent(s) listen(s) to Trove's message bus. It receives the prepare message to install and configure the database engine in virtual machine(s).
 14. The parallel database instance is created and Vault's Deployment Master updates the parallel database instance information in Vault's backend database.
 15. Vault's Deployment Master executes consolidation by generating a series of deployment jobs following the deployment plan. Vault's Query Router need to check the processing deployment jobs executed by Vault's Deployment Master before executing the query job to avoid job conflict. Therefore, Vault's Deployment Master submits the deployment jobs into the job queue for job conflict checking. 
 16. Updates the status of a deployment job from 'Pending' to 'Processing' recorded in the job queue for job conflict checking.
 17. Vault's Deployment Master checks the processing query jobs executed by Vault's Query Router before executing that deployment job. The deployment job could be executed if no job conflict is detected. In this case, Vault's Deployment Master obtains the deployment job (database replication) since the job is examined to be available for execution. If the job conflict exists, the status of the deployment job will be set back to 'Pending' status in the job queue for the next execution attempt
 18. Vault's Deployment Master initiates PDB0 to execute database replication.
 19. Replicates tenants' data from PDB0 to PDB1.
 20. Goes through step 16 to 17, the continuous database replication will be executed to replicate tenants' data from PDB0 to PDB2.

### b. Ensure a low active tenant ratio within each tenant group
Let's assume that Vault's Deployment Master has received the deployment plan in the following figures.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/consolidation1.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 1: Execution of tenant A's database migration</p>

 1. Updates the status of a deployment job from 'Pending' to 'Processing' recorded in the job queue. 
 2. Vault's Deployment Master obtains the deployment job (database migration).  
 3. Vault's Deployment Master initiates the PDB0 to execute database migration.   
 4. Moves the over-active tenant A's data from PDB0 to PDB2. 
 5. Goes through step 1 to 3, the continuous database migration will be executed to move tenant A's data from PDB0 to PDB3.

### c. Updates conflict with database replication/migration
#### The cause of the conflict
A tenant's update query (also known as query job in job queue) may conflict with database replication/migration (also known as deployment job in job queue) to induce the data corruption issue in the cluster. As the case below, tenant A's update query which modifies tenant A's database has a conflicting goal with tenant A's database migration that is moving tenant A's data to another parallel database instance.

Let's assume that Vault's Deployment Master has received the deployment plan and Vault's Query Router has received the SQL Insert query in the following figures.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/job_conflict1.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 2: Updates conflict with database migration</p>
   
 1. Vault's Deployment Master initiates PDB0 to execute database migration.  
 2. Moves tenant A's data from PDB0 to PDB2.
 3. Vault's Query Router routes the SQL Insert query to PDB0.
 4. Tenant A's SQL Insert query is executed in the same parallel database (PDB0). 
 5. Vault's Deployment Master initiates PDB0 to continue database migration execution.  
 6. Moves tenant A's data from PDB0 to PDB3.

Tenant A's data get changed (become 'dirty' data) by the SQL Insert query while tenant A's data is already moved to PDB2 in step 2. The existence of the dirty data is due to inaccuracies or inconsistencies within a collection of data. Tenant A's data on PDB2 and PDB3 in the same cluster is inconsistent due to the data modification by the SQL Insert query. To ensure data integrity, it requires awareness and control of dirty data by moving tenant A's data to PDB2 again. SQL Insert query conflicts with database migration which leads to the data corruption issue.

#### The solution to the conflict
Vault's Query Router and Vault's Deployment Master need to inspect the processing database migration/replication and update query with each other before starting to run their jobs. Job status is divided into two major categories: 'Pending' and 'Processing' to track the progress of database migration/replication and update query in the job queue. 'Pending' mode defines a job waiting for execution. 'Processing' mode defines a job under job conflict checking or proceeding the job execution. 

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/resolve_job_conflict.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 4: Resolving job conflict between tenant A's deployment job and query job</p>

1. Vault's Deployment Master updates a deployment job's status to 'Processing'.
2. Vault's Deployment Master obtains tenant A's database migration. 
3. Vault's Deployment Master sends the deployment job (database migration) to PDB0.
4. Moves tenant A's data from PDB0 to PDB2.
5. Vault's Query Router updates a query job's status to 'Processing' for checking the job conflict existence.
6. Vault's Query Router obtains tenant A's query job and checks the existence of tenant A's deployment jobs with either 'Pending' or 'Processing' job status in the job queue. If there is no existence of tenant A's deployment jobs with 'Pending' or 'Processing' job status, tenant A's query job then could be executed. (skip step 7)
7. If there are tenant A's deployment jobs with 'Pending' or 'Processing' job status, tenant A's query job then could not be executed. The deployment job's status will be updated to 'Pending' for next execution attempt. 
8. Goes through step 1 to step 3, then moves tenant A's data from PDB0 to PDB3.
9. Vault's Query Router goes through step 5 to step 6 to check the Insert query is available to execute. It routes tenant A's query job (SQL Insert query) to PDB0 for query execution.

## 3. When a database user sends query request
### a. Query request with read-only query
<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/select_query.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 3: Workflow of a database user sends a SQL SELECT query</p>

 1. With Vault's JDBC Driver, a database user establishes the database connection and sends a SQL SELECT query to Vault's Query Router. 
  * Vault's Query Router identifies the available parallel database by checking the amount of query executions on each parallel database in the cluster. The fewer query executions on the parallel database, the lower workload it will be. The parallel database with the lowest workload in the cluster will be chosen for the database connection.
 2. The SQL SELECT query is recorded in Vault's backend database to keep track of the query history of the tenant.
 3. Vault's Query Router routes the SQL SELECT query to the available parallel database instance chosen in the first step.

### b. Query request with update query

Vault provides replication transparency for handling the management of the replicas. Database users will not involve with handling replicas or specifying what should be taken on multiple replicas to ensure the replicas in a mutually consistent state. Protocols that follow eager update propagation are known as read-one/write-all (ROWA) protocols. The eager update propagation approaches apply the changes to all the replicas whereby Vault enforce strong mutual consistency criteria among the replicas. Strong mutual consistency ensures that all replicas have identical values when the update transaction terminates.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/insert_query.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 4: Workflow of a database user sends a SQL Insert query</p>

 1. With Vault's JDBC Driver, a database user establishes a connection to Vault's Query Router and sends a SQL Insert query to Vault's Query Router.               

 2. The database updates should be performed when all replicas are in mutually consistent state (all the replicas have identical values), so the execution of the SQL Insert query may need to be delayed. Vault's Query Router submits the SQL Insert query (query job) to the job queue in increasing timestamp order.  

 3. The SQL Insert query is recorded within Vault's backend database to keep track of the query history of the tenant.
 
 4. Updates the status of the SQL Insert query from 'Pending' to 'Processing' in the job queue to inhibit the start of the database migration job and database replication job.

 5. If no database migration job or database replication job is being executed by Vault's Deployment Master, all replicas are in mutually consistent state, then the SQL Insert query will be executed. Otherwise, the status of the SQL Insert query is reset as 'Pending' in the job queue for the next execution attempt.

 6. Vault's Query Router sends the SQL Insert query to one of the replicas for query execution. 