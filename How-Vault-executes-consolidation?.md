# 1. How to consolidate tenants onto the clusters?
Vault's Deployment Master executes consolidation based on the deployment plan. The consolidation involves two steps:

## Database migration
 * Shipping the tenant's data from the source to the destination [parallel database instance]
 * As tenant's data move, the system directory must be updated to reflect the new location. The tenant information will be updated in Vault's backend database to maintain the reliability of the system.  

## Database replication
 * replicates tenant's data to maintain multiple data copies in the cluster.
 * As multiple data copies are replicated in the cluster, the tenant information will also be updated in Vault's backend database.

# 2. What is job conflict?
Job conflict happens when a job submitted for processing is in conflict with the another active or queued job.  It leads to the data corruption issue that the tenant's data on the parallel database instances in the same cluster is inconsistent.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/job_conflict1.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 1: Concurrent execution of tenant A's deployment job and query job</p>
   
 1. Vault's Deployment Master sends the deployment job (PDB MOVE operation) to PDB0.  
 2. Moves tenant A's data from PDB0 to PDB2.
 3. Vault's Query Router routes the SQL Insert query to PDB0.
 4. Tenant A's SQL Insert query is executed in the same parallel database (PDB0). 
 5. Vault's Deployment Master sends a deployment job (PDB MOVE operation) to PDB0.  
 6. Moves tenant A's data from PDB0 to PDB3.

Tenant A's data get changed (become 'dirty' data) by the SQL Insert query while tenant A's data is already moved to PDB2 in step 2. The existence of the dirty data is due to inaccuracies or inconsistencies within a collection of data. Tenant A's data on PDB2 and PDB3 in the same cluster is inconsistent due to the data modification by the SQL Insert query. To ensure data integrity, it requires awareness and control of dirty data by moving tenant A's data to PDB2 again. Job conflict exists among the PDB MOVE operations and the SQL Insert query which leads to the data corruption issue.

# 3. How to avoid job conflict during executing consolidation?
Vault's Query Router and Vault's Deployment Master need to inspect the processing deployment jobs and query jobs (SQL IUD query) with each other before starting to run their jobs. Job status is divided into two major categories: 'Pending' and 'Processing' to track the progress and status of deployment jobs and query jobs in the job queue. 'Pending' mode defines a job waiting for execution. 'Processing' mode defines a job under job conflict checking or proceeding the job execution. 

Let's assume that Vault's Deployment Master has received the deployment plan and Vault's Query Router has received the SQL Insert query in the following figures.

## Job conflict between deployment job and query job

A tenant's query job may conflict with the deployment job to induce the data corruption issue in the cluster. There are two possibilities of job conflict occurrence between deployment job and query job:

### Reasons for job conflict 
### 1. The concurrent execution of a tenant's deployment job and query job

This job conflict is due to a conflict in the nature of the job performed. As the case below, tenant A's query job (SQL Insert query) which modifies tenant A's database has a conflicting goal with tenant A's deployment job (PDB MOVE operation) that is moving tenant A's data to another parallel database instance.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/job_conflict.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 2: Concurrent execution of tenant A's deployment job and query job</p>
   
 1.  
   a.  Vault's Deployment Master sends the deployment job (PDB MOVE operation) to PDB0.  
   b. Vault's Query Router routes the SQL Insert query to PDB0.
 2.  
   a. Moves tenant A's data from PDB0 to PDB2.  
   b. At the same time, tenant A's SQL Insert query is executed in the same parallel database (PDB0).

### 2. The uncompleted database transfer or replication process 

This job conflict is due to a conflicting dependency of the jobs. The job dependency exists if a job should start depends on the result of another job (job A must run before job B). In the case below, tenant A's query job (SQL Insert query) must be executed after the deployment jobs (PDB COPY operation) is completed.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/job_conflict2.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 3: The uncompleted tenant A's database transfer or replication process</p>

 1. Vault's Deployment Master sends the deployment job (PDB COPY operation) to PDB0.  
 2. Replicates tenant A's data from PDB0 to PDB1.
 3. Vault's Query Router routes the SQL Insert query to PDB0.
 4. Tenant A's SQL Insert query is executed in the same parallel database (PDB0). 
 5. Vault's Deployment Master sends the deployment job (PDB COPY operation) to PDB0.  
 6. Replicates tenant A's data from PDB0 to another PDB2.

From the above example, if tenant A's database replication process is being processed but has not been finished yet, then tenant A's query job should not be executed. The whole process of database replication should be fully completed before executing tenant A's query job. 

### Solution for job conflict

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/resolve_job_conflict.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 4: Resolving job conflict between tenant A's deployment job and query job</p>

1. Vault's Deployment Master updates a deployment job's status to 'Processing'.
2. Vault's Deployment Master obtains tenant A's deployment job 
3. Vault's Deployment Master sends the deployment job (PDB MOVE operation) to PDB0.
4. Moves tenant A's data from PDB0 to PDB2.
5. Vault's Query Router updates a query job's status to 'Processing' for checking the job conflict existence.
6. Vault's Query Router obtains tenant A's query job and checks the existence of tenant A's deployment jobs with either 'Pending' or 'Processing' job status in the job queue. If there is no existence of tenant A's deployment jobs with 'Pending' or 'Processing' job status, tenant A's query job then could be executed. (skip step 7)
7. If there are tenant A's deployment jobs with 'Pending' or 'Processing' job status, tenant A's query job then could not be executed. The deployment job's status will be updated to 'Pending' for next execution attempt. (go back to step 5)
8. Vault's Query Router routes tenant A's query job (SQL Insert query) to PDB0 for query execution.

## Job conflict between PDB MOVE operation and PDB COPY operation
The deployment jobs should have no job dependency in the job queue, therefore we do not need to define any execution order for the job execution.

### Reasons for job conflict

This job conflict is also due to a conflicting dependency of the jobs. In the case below, tenant A's deployment job (PDB MOVE operation) must be executed after tenant A's deployment job (PDB COPY operation) is completed.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/job_conflict3.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 5: Tenant A's PDB MOVE operation execution before PDB COPY operation</p>

1. Vault's Deployment Master sends the PDB MOVE operation to PDB0.
2. The PDB MOVE operation moves tenant A's data from PDB0 to PDB2.
3. Vault's Deployment Master sends the PDB COPY operation to PDB2.
4. The PDB COPY operation replicates tenant A's data (including the moved tenant A's data) from PDB2 to PDB3.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/job_conflict4.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 6: Tenant A's PDB COPY operation execution before PDB MOVE operation</p>

1. Vault's Deployment Master sends the PDB COPY operation to PDB2.
2. Tenant A's PDB COPY operation is failed to be completed since tenant A's data has not been moved to PDB2. 
3. Vault's Deployment Master sends the PDB MOVE operation to PDB0.
4. Tenant A's MOVE operation moves tenant A's data from PDB0 to PDB2. 

The job dependency exists in the job queue that tenant A's PDB MOVE operation must be executed before tenant A's PDB COPY operation. The wrong execution order brings job conflict and leads to data corruption issue in the cluster.

### Solution for job conflict

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/job_conflict5.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 7: Resolving job conflict between PDB MOVE operation and PDB COPY operation</p>

The solution is to modify the job content of the PDB COPY operation in the job queue for resolving the job conflict as shown in the above figure. 
 1. The conflicting tenant A's PDB COPY operations will be simulated as PDB MOVE operation (replace the job name from COPY to MOVE in the job queue). Next, the source parallel database instance will be modified as the source parallel database instance of the conflicting PDB MOVE operation.
 2. Vault's Deployment Master sends the simulated PDB MOVE operation (originally PDB COPY operation) to PDB0.
 3. Tenant A's simulated PDB MOVE operation moves tenant A's data from PDB0 to PDB3.
 4. Vault's Deployment Master sends the PDB MOVE operation to PDB0.
 5. Tenant A's PDB MOVE operation moves tenant A's data from PDB0 to PDB2.