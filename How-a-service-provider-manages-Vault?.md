# Log in to the Dashboard
OpenStack user with the admin role could use Vault directly after going through the installation steps of Vault, so the service provider does not need to register for Vault.

1. Your name and password of the admin should be the credentials you gave during setting up OpenStack cluster.
2. Open a web browser 
3. Enter the host name or IP address in the address bar to access the Dashboard page.            
`http://IP_ADDRESS/horizon`
4. Put the name and password of the admin user on the login page and click "Sign In"
 * The visible tabs and functions in the Dashboard depend on the access permission of OpenStack user you logged in.
    * If you are logged in as a service provider, the Vault Admin tab will be displayed.

# Vault dashboard - Vault Admin tab

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_admin_dashboard.png" width="580" height="300">

By clicking on Vault Admin tab, you can view the details related to tenant consolidation and you can access the following categories:

1. Tenants: view the whole list of tenants.
2. Tenant Status:
 * Tenant Activity: view the area charts which displays the tenant activities in a specific period.
3. Tenant Groups: view a list of all tenant groups details.
4. Tenant Group Status: view the area charts which displays the performance or SLA (service level agreement) guarantee of the tenant group in a specific period.
 * Performance: reflects the ratio between finished execution time and the time it should be when measured in an isolated environment.
 * SLA guarantee: reflects the percentage of time when the maximum number of active tenants of that tenant group is smaller or equal to the number of parallel database instances in the cluster.

# Viewing tenant
A list of tenants is displayed for tenant management. 
* ID: represents the tenant unique id for identifying themselves.
* Name: represents the tenant name.
* Node Quantity: represents the number of nodes in the parallel database instance during creating parallel database instance.
* Tenant Group ID: represents which group the tenant is allocated to. 

# Viewing tenant activity

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/tenant_status.png" width="635" height="290">

All tenant activities are displayed as area charts. Each tenant activity will be represented as above graph. 

The tenant activity will be calculated regularly in a specific time period which is called tenant activity computation period. Looking into the example of the tenant activity computation period between 12:06:15 and 12:06:35, if Tenant 1 sent one query at 12:06:30, then the tenant activity is shown as 1 at 12:06:35.

# Viewing tenant group
A list of tenant group is displayed for tenant group management
* Group: represents the tenant group id.
* Node Quantity: represents the number nodes in parallel database instance within the tenant group.
* SLA: a tick if the service level agreement is reached. 
* Consolidation Effectiveness: the effectiveness of grouping after consolidation which implies how many nodes are saved after consolidation.
* Composition: represents which tenants are involved in the tenant group.

# Viewing tenant group activity

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/tenant_group_status.png" width="558" height="483">

All tenant group activities are displayed as area charts. Each tenant group will be represented as above graph.

* Area chart of performance: reflects the ratio between finished execution time and the time it should be when measured in an isolated environment. The performance will be calculated regularly within a specific time period which is called performance computation period. Looking into the example of the performance computation period between 13:21:15 and 13:21:35, the value of performance is 2.0 at 13:21:35 which means a query has finished execution 2 times slower than it should be when measured in an isolated environment.

* Area chart of SLA guarantee: reflects the percentage of time when the maximum number of active tenants of that tenant group is smaller or equal to the number of parallel database instances in the cluster. For example, the value of RT-TTP is 100 which means the maximum number of active tenants in that tenant group does not exceed the number of parallel database instances in the cluster, so the SLA guarantee can be reached all the time.

* Tenants deployed: displays the list of tenants which belong to the same group.

* Unconsolidated tenants: displays the list of tenants which need to be consolidated.