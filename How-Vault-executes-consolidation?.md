# 2. What is job conflict?
Job conflict happens when a job submitted for processing is in conflict with the another active or queued job.  It leads to the data corruption issue that the tenant's data on the parallel database instances in the same cluster is inconsistent.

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

### 2. The uncompleted database migration or replication process 

This job conflict is due to a conflicting dependency of the jobs. The job dependency exists if a job should start depends on the result of another job (job A must run before job B). In the case below, tenant A's query job (SQL Insert query) must be executed after the deployment jobs (PDB COPY operation) is completed.

<p align="center"><img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/job_conflict2.png" width="680" height="390" align="center"></p> 
<p align="center">Figure 3: The uncompleted tenant A's database migration or replication process</p>

 1. Vault's Deployment Master sends the deployment job (PDB COPY operation) to PDB0.  
 2. Replicates tenant A's data from PDB0 to PDB1.
 3. Vault's Query Router routes the SQL Insert query to PDB0.
 4. Tenant A's SQL Insert query is executed in the same parallel database (PDB0). 
 5. Vault's Deployment Master sends the deployment job (PDB COPY operation) to PDB0.  
 6. Replicates tenant A's data from PDB0 to another PDB2.

From the above example, if tenant A's database replication process is being processed but has not been finished yet, then tenant A's query job should not be executed. The whole process of database replication should be fully completed before executing tenant A's query job. 
