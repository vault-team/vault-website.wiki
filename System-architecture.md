# Vault architecture

Each OpenStack service has its own RESTful API. Vault interacts with OpenStack services through their RESTful API to avoid reimplementation of the existing functionality. The following sections introduce the components of Vault and explain how Vault interacts with [Trove](http://docs.openstack.org/developer/trove/) (provisioning and managing database instances in OpenStack cloud) and OpenStack.

Vault consists of seven main components:
 * Dashboard: is built on OpenStack's [Horizon](https://wiki.openstack.org/wiki/Horizon) (OpenStack default web-based dashboard). Service providers and tenants can monitor, provision and manage the parallel database instances through Vault's Dashboard.

 * Backend Database: stores information about tenants and parallel database instances including query history (tracks all SQL queries) of each tenant.

 * API Server: is an entry point of Vault which enables tenants and service providers to use the services of Vault. It authenticates the credentials of tenants and service providers against OpenStack's [Keystone](http://docs.openstack.org/developer/keystone) (authenticates the credentials to permit the use of the service of Vault, Trove and OpenStack) to permit access to Vault services.

 * Tenant Activity Monitor: collects the query history of tenants from Vault's backend database to tenant activities. Tenant activities indicate the query activities of tenants on the parallel database instance(s) in a particular time period. Information including tenant activities will be passed to Vault's Deployment Advisor for further processing.

 * Deployment Advisor: generates deployment plan which includes cluster design and tenant placement. 

Parallel database | PDB0 | PDB1 | PDB2 | PDB3 | PDB4 | PDB5 | ...                     
------------ | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | -------------   
Hosting | T1,T4 | T1,T4 | T1,T4 | T2,T3,T6 | T2,T3,T6 | T2,T3,T6 | ...

<p align="center">Figure 1: Tenant placement according to the deployment plan</p>

Figure 1 shows that the deployment plan assigns tenant1 and tenant4 to PDB0, PDB1 and PDB2, tenant2, tenant3 and tenant6 to PDB3, PDB4 and PDB5. The cluster design describes how the machine nodes in the cluster are arranged into groups. Tenant placement specifies which parallel database instance(s) a tenant should be deployed on. Based on tenant activities, a replication factor R (specified by service providers for high availability) and performance SLA guarantee P (specified by service providers which ensure all the tenants can still meet their SLA for a P% after consolidation), the deployment plan is generated and passed to Vault's Deployment Master. 

 * Deployment Master: executes consolidation according to the deployment plan devised by Vault's Deployment Advisor. Vault's Deployment Master creates parallel database instances and deployment jobs (also known as database migration/replication) for deploying tenants onto parallel database instances as indicated by the deployment plan (see section 3). Vault's Deployment Master checks the processing query jobs with Vault's Query Router before initiating the deployment job to avoid database inconsistency (see section 4).  

 * Query Router: determines to which parallel database instance(s) a query should be routed. Vault's Query Router routes queries based on the categories of the SQL query. SQL queries are divided into two major categories: SQL IUD query (see section 5a) and SQL Select query (see section 5b). 
  
The below sections are five workflow examples demonstrating the interactions between Vault, Trove and OpenStack when (1) a parallel database instance is created, (2) performance SLA guarantee of tenants is violated, (4) updates conflict with database replication/migration, (5) a database user's query request is sent.

## 1. When a parallel database instance is created

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create-parallel-database-instances.png" width="980" height="520" align="center"></p> 
<p align="center">Figure 2: Workflow of a parallel database instance creation</p>

 Step 1: Tenants and service providers provide authentication credentials to log in Vault's Dashboard.  

 Step 2: The credentials received from Vault's Dashboard will be validated against OpenStack's Keystone.
  
 Step 3: A tenant requests to create a parallel database instance through Vault's Dashboard.  

 Step 4: Vault's Dashboard invokes Vault's API server to create a parallel database instance.  

 Step 5: Vault's API server authenticates the credentials of the tenant against OpenStack's Keystone to permit access of the tenant to Vault services.   

 Step 6: Vault's API server requests Trove to create a parallel database instance. Specifically, Vault's API server invokes [Trove's API server](https://wiki.openstack.org/wiki/Trove#trove-api) (an entry point of Trove to receive the database operation requests) to create a cluster.   

 Step 7: Trove's API server authenticates the credentials of the tenant against OpenStack's Keystone to permit access of the tenant to Trove components.  

 Step 8: Trove's API server posts a message of cluster creation to Trove's message bus (communication mechanism among Trove's components).  

 Step 9: [Trove's Task Manager](https://wiki.openstack.org/wiki/Trove#trove-taskmanager) (listens to the message queue for database operations in the database instance) receives the message of cluster creation to start the cluster creation procedure.  

 Step 10: Trove's Task Manager makes API call to OpenStack's [Nova](http://docs.openstack.org/developer/nova/) (supports the deployment and management of virtual machines in OpenStack cloud) to create a cluster.  
 
 Step 11: OpenStack's Nova locates the virtual machine image in OpenStack's [Glance](http://docs.openstack.org/developer/glance/) (holds the virtual machine image which typically is a qcow2, ISO or img file) to create virtual machines. The virtual machine image contains an operating system, so OpenStack's Glance delivers the virtual machine image to OpenStack's Nova while creating virtual machines.  
 
 Step 12: OpenStack's Nova also requests OpenStack's [Neutron](http://docs.openstack.org/developer/neutron/) (provides a variety of networking options for OpenStack cloud like router, firewall and DHCP server) to attach virtual machines to network.   

 Step 13: Trove's Task Manager makes API call to OpenStack's [Cinder](http://docs.openstack.org/developer/cinder/) (provides persistent base storage or additional storage to virtual machines) to create a persistent base storage and mount the persistent base storage on virtual machines.  

 Step 14: Trove's Task Manager leaves a message to invoke [Trove's Guest Agent](https://wiki.openstack.org/wiki/Trove#trove-guestagent) (runs on the virtual machine which allows other Trove components performing database operations on the database) to create database in its virtual machine.   

 Step 15: Trove's Guest Agent receives the message to install and configure the database engine in virtual machine(s).  

 Step 16: The parallel database instance is created and Vault's API server updates the parallel database instance information in Vault's backend database.  
 
## 2. When applies replication on the tenant data
Vault maintains multiple replicas to serve tenants with high availability and load balancing, but it needs to keep the replicas synchronized. Vault's Deployment Master replicates tenants' data to form multiple data copies in the cluster which is so-called 'database replication'.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/consolidation.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 4: Workflow of database replication</p> 

 Step 1: Vault's Tenant Activity Monitor collects the query history of tenants from Vault's backend database. It derives tenant activities from the query history.  

 Step 2: The information will be transferred to Vault's Deployment Advisor including performance SLA guarantee, replication factor and tenant activities.  

 Step 3: Vault's Deployment Advisor generates deployment plan based on the information received in step 2 and transfers to Vault's Deployment Master for further execution. 
 
 Step 4: Vault's Deployment Master invokes Trove's API server to create a cluster.  

 Step 5 - Step 14: Same as step 7 to step 16 mentioned in 'Workflow of a parallel database instance creation'.
  
 Step 15: Vault's Deployment Master generates deployment jobs according to the deployment plan and submits the deployment jobs into the job queue to avoid job conflict (see section 4). 

 Step 16: Updates the status of a deployment job from 'Pending' to 'Processing' as recorded in the job queue.

 Step 17: Vault's Deployment Master obtains the deployment job (database replication) from the job queue

 Step 18: Vault's Deployment Master initiates PDB0 to execute database replication.

 Step 19: Replicates tenants' data from PDB0 to PDB1.

 Step 20: Goes through step 16 to 18 again, the continuous database replication of the cluster will be
executed to replicate tenants' data from PDB0 to PDB2. 

After that, database replication of the cluster has been completed since parallel databases (PDB0, PDB1, PDB2) are totally copied and mutually consistent. 

## 3. When performance SLA guarantee of tenants is violated
Vault's Deployment Master executes consolidation according to the deployment plan when the performance SLA guarantee of tenants is violated. During executing (re)-consolidation, Vault's Deployment Master ships tenants' data from the overloaded cluster (the maximum number of active tenants in the
cluster does not exceed R for less than P% of time) to the underloaded cluster which is so-called 'database migration'.

Given that 'VaultTeam' is an over-active tenant who leads to performance SLA guarantee violation in the group. It is assumed that Vault's Deployment Master has received the deployment plan (from step 1 to 3 in section 2) and submitted deployment jobs into the job queue (step 15 in section 2).

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/consolidation1.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 3: Workflow of VaultTeam's database migration</p>

 Step 1: Updates the status of a deployment job from 'Pending' to 'Processing' recorded in the job queue. 
 
 Step 2: Vault's Deployment Master obtains the deployment job (database migration) from the job queue.

 Step 3: Vault's Deployment Master initiates PDB0 to execute database migration.    

 Step 4: Moves the VaultTeam's data from PDB0 to PDB2. 

 Step 5: Goes through step 1 to 2 again, the continuous VaultTeam's database migration will be executed to move VaultTeam's data from PDB0 to PDB3. 

After that, VaultTeam's database migration has been completed since VaultTeam's data has been moved to all parallel databases (in PDB2 and PDB3) within cluster2. Through database migration, the over-active tenants can be moved out, so Vault ensures low active tenant ratio in each tenant group.

## 4. When updates conflict with database replication/migration
#### The cause of the conflict
A tenant's SQL IUD query may conflict with database replication/migration which induces data corruption in the cluster. Given that 'VaultTeam' is an over-active tenant who leads to performance SLA guarantee violation in the group. The below case demonstrates how data corruption may arise due to conflicting goal between VaultTeam's SQL IUD query (SQL Insert query) and VaultTeam's database migration. The VaultTeam's SQL IUD query modifies the VaultTeam's database and the VaultTeam's database migration moves VaultTeam's data from cluster1 to cluster2.

It is assumed that Vault's Deployment Master has received the deployment plan and Vault's Query Router has received the SQL Insert query.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/job_conflict1.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 5: Database updates conflict with database migration</p>
   
 Step 1: Vault's Deployment Master initiates PDB0 to execute database migration. 
 
 Step 2: Moves VaultTeam's data from PDB0 to PDB2.

 Step 3: Vault's Query Router routes the SQL Insert query to PDB0.

 Step 4: VaultTeam's SQL Insert query is executed in PDB0. 

 Step 5: Vault's Deployment Master initiates PDB0 to continue database migration execution.  

 Step 6: VaultTeam's database migration is executed continuously to move VaultTeam's data (including updates) from PDB0 to PDB3.

VaultTeam's data is changed (became 'dirty' data) by the SQL Insert query while VaultTeam's data has been already moved to PDB2 in step 2. Dirty data is generated by inaccuracies or inconsistencies within collection of data. VaultTeam's data on PDB2 and PDB3 in the same cluster is inconsistent due to data modification by the SQL Insert query. To ensure data integrity, it requires awareness and control of dirty data by moving VaultTeam's data to PDB2 again. In short, SQL Insert query conflicts with database migration and leads to data corruption.

#### The solution to the conflict
The above case illustrates that VaultTeam's database migration should be completed without interruption of VaultTeam's SQL IUD query. Therefore, Vault's Query Router and Vault's Deployment Master need to inspect the processing database migration/replication and SQL IUD query with each other before running their jobs. Job status is divided into two main categories, namely 'Pending' and 'Processing' to track the progress of database migration/replication and SQL IUD query in the job queue. 'Pending' mode indicates that a job is waiting for execution. 'Processing' mode indicates that a job is either under job conflict checking or being proceeded to execution. 

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/resolve_job_conflict.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 6: Workflow of resolving job conflict between VaultTeam's deployment job and query job</p>

Step 1. Vault's Deployment Master updates a deployment job's status to 'Processing'.

Step 2. Vault's Deployment Master obtains VaultTeam's database migration. 

Step 3. Vault's Deployment Master sends the deployment job (database migration) to PDB0.

Step 4. Moves VaultTeam's data from PDB0 to PDB2.

Step 5. Vault's Query Router updates a query job's status to 'Processing'.

Step 6. Vault's Query Router obtains VaultTeam's query job and checks the existence of the processing VaultTeam's deployment jobs in the job queue. If the processing VaultTeam's deployment jobs are not in the queue, VaultTeam's query job could then be executed. (skip step 7)

Step 7. If there are VaultTeam's processing deployment jobs, then VaultTeam's query job could not be executed. The deployment job's status will be restored to 'Pending' for next execution attempt. 

Step 8. Goes through steps 1 to 3, then moves VaultTeam's data from PDB0 to PDB3.

Step 9. Vault's Query Router goes through step 5 and 6 to check if the Insert query is available for execution. It routes VaultTeam's query job (SQL Insert query) to cluster2 for updates.

## 5. When a database user's query request is sent
### a. Query request with SQL IUD query

Vault provides replication transparency for handling the management of the replicas. Database users will not involve in the process of handling replicas or specifying what should be taken on multiple replicas to ensure the replicas are in a mutually consistent state. Protocols that follow eager update propagation are known as read-one/write-all (ROWA) protocols. The eager update propagation approaches apply the changes to all the replicas whereby Vault enforces strong mutual consistency criteria among the replicas. Strong mutual consistency ensures that all replicas of each of its data items have identical values when the update transaction terminates.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/insert_query.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 8: Workflow of processing a database user's SQL Insert query</p>

 Step 1: A database user establishes a connection to Vault's Query Router with Vault's JDBC Driver and sends a SQL Insert query to Vault's Query Router with the connection.               

 Step 2: The database updates should be performed when all replicas are in mutually consistent state (all the replicas of each of its data items have identical values). Vault's Query Router submits the SQL Insert query (query job) to the job queue in increasing timestamp order. Though timestamping, job executions are ordered based on timestamp.

 Step 3: The SQL Insert query is recorded within Vault's backend database to keep track of the query history of the tenant.
 
 Step 4: Updates the status of the SQL Insert query from 'Pending' to 'Processing' in the job queue to inhibit initiation of database migration or database replication within the cluster.

 Step 5: If no database migration job or database replication job is being executed by Vault's Deployment Master, then the SQL Insert query could be executed. Otherwise, the status of the SQL Insert query is restored to 'Pending' in the job queue for the next execution attempt.

 Step 6: The eager update propagation approaches apply the changes to all the replicas within the update transaction. Vault's Query Router starts the update transaction in the cluster. First, it sends the SQL Insert query to PDB0, then to PDB1 for continuous updates and finally to PDB2. The eager update propagation is completed since all replicas of each of its data items have identical values when the update transaction terminates.

### b. Query request with SQL Select query
The SQL IUD query is not considered committed until all parallel databases have committed the SQL IUD query. All parallel database in the cluster will return consistent results no matter which parallel database is queried with the SQL Select query.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/select_query.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 9: Workflow of processing a database user's SQL Select query</p>

 Step 1: A database user establishes a connection with Vault's JDBC Driver and sends a SQL Select query to Vault's Query Router. Vault's Query Router identifies the available parallel database by checking the amount of query executions on each parallel database in the cluster. The fewer query executions on the parallel database, the less workload there will be. The parallel database with the least workload in the cluster will be chosen for the database connection.

 Step 2: The SQL Select query is recorded in Vault's backend database to keep track of the query history of the tenant.

 Step 3: As Vault's Query Router finds that PDB0 has the least workload in step 1. Vault's Query Router connects to PDB0 and routes the SQL Select query to PDB0.