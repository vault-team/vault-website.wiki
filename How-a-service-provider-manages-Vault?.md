# Log in to the Dashboard
The OpenStack user with the admin role could use Vault directly after going through the installation steps of Vault, so the service provider does not need to register for Vault.

1. Your admin name and password should be the credentials you gave during setting up the OpenStack cluster.
2. Open a web browser 
3. Enter the host name or IP address in the address bar to access the Dashboard page.            
`http://IP_ADDRESS/horizon`
4. Put the name and password of the admin on the login page and click "Sign In"
 * The visible tabs and functions in the Dashboard depend on the access permission of the OpenStack user you logged in.
    * If you are logged in as a service provider, the Vault Admin tab will be displayed.

# Vault dashboard - Vault Admin tab

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_admin_dashboard.png" width="580" height="300">

From the Vault Admin tab, you can view the details related to tenant consolidation in which you can access the following categories:

1. Tenants: View a list of all tenants details.
2. Tenant Status:
 * Tenant Activity: View the area charts which displays the tenant activities in a specific period.
3. Tenant Groups: View a list of all tenant groups details.
4. Tenant Group Status: 
 * Performance: View the performance of queries in Vault which reflects the finished execution times it should be when measured in an isolated environment.
 * SLA Guarantee: View the performance SLA guarantee which reflects the percentage of time the maximum number of active tenant of that tenant group smaller or equal to the number of parallel database instances in the cluster.

# Viewing tenant
A list of tenants is displayed for tenant management. 
* ID: the tenant unique id for identifying themselves.
* Name: the tenant name.
* Node Quantity: represents the number of nodes in parallel database instance that the tenant requests during parallel database instance creation.
* Tenant Group ID: the id represents which group the tenant is allocated to. 

# Viewing tenant activity

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/tenant_status.png" width="635" height="290">

All tenant activities are displayed as area charts. Each tenant activity will be represented as above graph. 

The tenant activity will be displayed within a specific time period. Given that one of the tenant activity checking period is between 12:06:15 and 12:06:35, if Tenant 1 sent one query at 12:06:30, then the tenant activity is shown as 1 at 12:06:35.

# Viewing tenant group
A list of tenant group is displayed for tenant group management
* Group: represents the tenant group id.
* Node Quantity: represents the number nodes in parallel database instance within the group.
* SLA (Service level agreement): a tick if the service level agreement is reached. 
* Consolidation Effectiveness: the effectiveness of grouping after consolidation which implies how many nodes are saved after consolidation.
* Composition: represents which tenants are involved in the group.

# Viewing tenant group activity

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/tenant_group_status.png" width="558" height="483">

All tenant group activities are displayed as area charts. Each tenant group will be represented as above graph.

* Performance area chart: reflects the finished execution times it should be when measured in an isolated environment. Given that one of the performance checking period is between 13:21:15 and 13:21:35, the value of performance is 2.0 at 13:21:35, it means a query has finished execution 2 time slower than it should be when measured in an isolated environment.

* SLA Guarantee area chart: reflects the percentage of time the maximum number of active tenant of that tenant group smaller than or equal to the number of parallel database instances in the cluster. For example, the value of RT-TTP is 100 which means the maximum number of active tenant of that tenant group do not exceed the number of parallel database instances in the tenant group so the SLA guarantee could be reached all the time.

* Tenants deployed: displays the list of tenants which belong to the same group.

* Unconsolidated tenants: displays the list of tenants which need to be consolidated.