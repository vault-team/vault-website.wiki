# Vault architecture

Each OpenStack service has its own RESTful API. Vault interacts with OpenStack services through their RESTful API to avoid reimplementation of the existing functionality. The following sections introduce the components of Vault and explain how Vault interacts with [Trove](http://docs.openstack.org/developer/trove/) (provisioning and managing database instances in OpenStack cloud) and OpenStack.

Vault consists of seven main components:
 * Dashboard: is built on OpenStack's [Horizon](https://wiki.openstack.org/wiki/Horizon) (OpenStack default web-based dashboard). Service providers and tenants can monitor, provision and manage the parallel database instances through Vault's Dashboard.

 * Backend Database: stores information about tenants and parallel database instances including query history (tracks all SQL queries) of each tenant.

 * API Server: is an entry point of Vault which enables tenants and service providers to use the services of Vault. It authenticates the credentials of tenants and service providers against OpenStack's [Keystone](http://docs.openstack.org/developer/keystone) (authenticates the credentials to permit the use of the service of Vault, Trove and OpenStack) to permit access to Vault services.

 * Tenant Activity Monitor: collects the query history of tenants from Vault's backend database to derive tenant activities. Tenant activities indicate the query activities of tenants on the parallel database instance(s) in a particular time period. Information including tenant activities will be passed to Vault's Deployment Advisor for further processing.

 * Deployment Advisor: generates deployment plan which includes cluster design and tenant placement. 

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/deployment_plan.png" width="850" height="120" align="center"></p>

<p align="center">Figure 1: Deployment plan</p>

A cluster is a collection of parallel database instances (with the same requested number of nodes) depending on the replication factor defined by the service provider. Each parallel database instance in the cluster holds identical tenants' data. The cluster design describes how parallel database instances are arranged into clusters. In figure 1, the replication factor is 3, so cluster hold 3 parallel database instances. Figure 1 shows that parallel database instance PDB0, parallel database instance PDB1, and parallel database instance PDB2 will be grouped into the same cluster and also parallel database instance PDB3, parallel database instance PDB4 and parallel database instance PDB5 are in the same cluster.

Tenant placement specifies which parallel database instance(s) a tenant should be deployed on. Figure 1 shows that the deployment plan assigns tenant T1, tenant T4, tenant T5 and tenant T6 to parallel database instance PDB0, parallel database instance PDB1 and parallel database instance PDB2.  

Based on tenant activities, a replication factor R (specified by service providers for high availability) and performance SLA guarantee P (specified by service providers which ensure all the tenants can still meet their SLA for a P% after consolidation), the deployment plan is generated and passed to Vault's Deployment Master. 

 * Deployment Master: executes consolidation according to the deployment plan devised by Vault's Deployment Advisor. Vault's Deployment Master creates parallel database instances and deploys tenants onto parallel database instances as indicated by the deployment plan.  

 * Query Router: determines to which parallel database instance(s) a query should be routed. Vault's Query Router routes queries based on the categories of the SQL query. SQL queries are divided into two major categories: SQL IUD query (see section 3a) and SQL Select query (see section 3b). 
  
The below sections are three workflow examples demonstrating the interactions between Vault, Trove and OpenStack when (1) a parallel database instance is created, (2) performance SLA guarantee of tenants is violated, (3) a database user's query request is sent.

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
 
## 2. When performance SLA guarantee of tenants is violated
Vault's Deployment Master executes consolidation according to the deployment plan when the performance SLA guarantee of tenants is violated. New tenants, over-active tenants and tenants in tenant-groups with de-registered tenants will get consolidated to ensure that the maximum number of active tenants in the cluster does not exceed R for P% of time.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/consolidation.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 3: Workflow of consolidation execution</p>

Step 1: Vault's Tenant Activity Monitor collects the query history of tenants from Vault's backend database. It derives tenant activities from the query history.  

 Step 2: The information will be transferred to Vault's Deployment Advisor including performance SLA guarantee, replication factor and tenant activities.  

 Step 3: Vault's Deployment Advisor generates deployment plan based on the information received in step 2. Figure 1 shows the deployment plan and it will be transferred to Vault's Deployment Master for further execution. 

 Step 4: Vault's Deployment Master consolidates tenant T1, tenant T4, tenant T5 and tenant T6 in the same cluster as the deployment plan shown in figure 1.    

## 3. When a database user's query request is sent
### a. Query request with SQL IUD query
SQL IUD query should apply the changes to all parallel database instances in the cluster whereby Vault enforces strong mutual consistency criteria among the cluster. With ROWA (read-one write-all) protocols, write queries are sent to all parallel database instances. ROWA protocols ensure that data items of each parallel database instance in the cluster have identical values when the update transaction terminates. 

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/insert_query.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 4: Workflow of processing a database user's SQL Insert query</p>

 Step 1: A database user establishes a connection to Vault's Query Router with Vault's JDBC Driver and sends a SQL Insert query to Vault's Query Router with the connection.               

 Step 2: The SQL Insert query is recorded within Vault's backend database to keep track of the query history of the tenant.

 Step 3-5: Applies the changes to all the parallel database instances in the cluster within the update transaction. Vault's Query Router starts the update transaction in the cluster. First, it sends the SQL Insert query to parallel database instance PDB0, then to parallel database instance PDB1 for continuous updates and finally to parallel database instance PDB2. Data items of each parallel database instance in the cluster have identical values when the update transaction terminates.

### b. Query request with SQL Select query
SQL Select query will return consistent results no matter which parallel database instance is queried since all parallel database instances in the cluster are mutually consistent. With ROWA protocols, a read query is sent to one of the parallel database instances to return results.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/select_query.png" width="980" height="420" align="center"></p> 
<p align="center">Figure 5: Workflow of processing a database user's SQL Select query</p>

 Step 1: A database user establishes a connection with Vault's JDBC Driver and sends a SQL Select query to Vault's Query Router. Vault's Query Router identifies the available parallel database instance by checking the amount of query executions on each parallel database instance in the cluster. The fewer query executions on the parallel database instance, the less workload there will be. The parallel database instance with the least workload in the cluster will be chosen for the database connection.

 Step 2: The SQL Select query is recorded in Vault's backend database to keep track of the query history of the tenant.

 Step 3: As Vault's Query Router finds that parallel database instance PDB0 has the least workload in step 1. Vault's Query Router connects to parallel database instance PDB0 and routes the SQL Select query to parallel database instance PDB0.