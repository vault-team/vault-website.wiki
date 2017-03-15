# 2. What is job conflict?
Job conflict happens when a job submitted for processing is in conflict with the another active or queued job.  It leads to the data corruption issue that the tenant's data on the parallel database instances in the same cluster is inconsistent.

Tenant A's data get changed (become 'dirty' data) by the SQL Insert query while tenant A's data is already moved to PDB2 in step 2. The existence of the dirty data is due to inaccuracies or inconsistencies within a collection of data. Tenant A's data on PDB2 and PDB3 in the same cluster is inconsistent due to the data modification by the SQL Insert query. To ensure data integrity, it requires awareness and control of dirty data by moving tenant A's data to PDB2 again. Job conflict exists among the PDB MOVE operations and the SQL Insert query which leads to the data corruption issue.

# 3. How to avoid job conflict during executing consolidation?
Vault's Query Router and Vault's Deployment Master need to inspect the processing deployment jobs and query jobs (SQL IUD query) with each other before starting to run their jobs. Job status is divided into two major categories: 'Pending' and 'Processing' to track the progress and status of deployment jobs and query jobs in the job queue. 'Pending' mode defines a job waiting for execution. 'Processing' mode defines a job under job conflict checking or proceeding the job execution. 

Let's assume that Vault's Deployment Master has received the deployment plan and Vault's Query Router has received the SQL Insert query in the following figures.

## Job conflict between deployment job and query job

A tenant's query job may conflict with the deployment job to induce the data corruption issue in the cluster. There are two possibilities of job conflict occurrence between deployment job and query job:

