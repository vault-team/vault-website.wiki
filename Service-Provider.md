# Prerequisite
## OpenStack Kilo
Before installing Vault, a OpenStack cluster should be prepared. Vault is based on OpenStack **Kilo**. The openstack cluster should be installed with neutron. For the details of OpenStack installation, you can refer to the OpenStack official document.   
[http://docs.openstack.org/kilo/install-guide/install/apt/content/](http://docs.openstack.org/kilo/install-guide/install/apt/content/)

The user with a role 'vault' or 'admin' can use Vault. So, you need to create a vault project and a role called 'vault' for using Vault.                         
[http://docs.openstack.org/kilo/install-guide/install/apt/content/keystone-users.html]
(http://docs.openstack.org/kilo/install-guide/install/apt/content/keystone-users.html) 

## OpenStack Trove Kilo
Vault depends on OpenStack Trove to create parallel database instances. The following link shows you how to install Trove in the existing OpenStack environment.
[http://docs.openstack.org/developer/trove/dev/manual_install.html]
(http://docs.openstack.org/developer/trove/dev/manual_install.html)

The parallel database instances launched with Vault require a Trove Vertica Image, therefore you should prepare a Trove Vertica Image before the parallel database instances creation. A key-pair file should also be prepared and inject into the instance, after that you should keep the key-pair file securely. For the details of Trove Image creation, you can refer to the OpenStack official document.
[http://docs.openstack.org/developer/trove/dev/building_guest_images.html](http://docs.openstack.org/developer/trove/dev/building_guest_images.html)

Please ensure that you are able to create the parallel database instance before using the parallel database a service.

## MySQL
Install MySQL / MariaDB with version >= 5.6

# Installation Steps
## Download Vault Binary Package
Vault package can be download:
[https://github.com/vault-team/vault-website/raw/master/vault_latest.zip]      
(https://github.com/vault-team/vault-website/raw/master/vault_latest.zip)
## Unpack the Binary Package
Unzip the Zip file. It will be extracted into a directory "vault". Put the directory into a convenient location. The rest of the instructions in the Wiki will refer to this location as **$VAULT_HOME**

## Load Vault database schema 
1. Create the Vault database
2. Create the user for Vault database
3. Import the database schema
```bash
$ mysql -u DB_USER_NAME -p DB_NAME < $VAULT_HOME/deployment_master/resources/vault_db_schema.sql
```

## Query Router Configuration
Modify configurations in `$VAULT_HOME/query_router/conf/vault_query_router.conf`  
                        
Parameter Name | Description                       
------------ | -------------   
LISTEN_HOST | Specifies the ip address of the host where query router runs on
LISTEN_PORT | Specifies the port which query router listens on                         
BACKEND_DB_HOST| Specifies the ip address of the host which containing the back-end database                  
BACKEND_DB_PORT | Specifies the port number of the host which containing the back-end database
BACKEND_DB_SCHEMA | Specifies the schema of the back-end database
BACKEND_DB_USERNAME | Specifies the user name of the back-end database
BACKEND_DB_PASSWORD | Specifies the password of the back-end database


## Deployment Master Configuration
1. Put the key-pair file into a convenient location

2. Modify configurations in `$VAULT_HOME/deployment_master/conf/deployment_master.conf`

Parameter Name | Description                       
------------ | -------------   
BACKEND_DB_HOST | Specifies the ip address of the host which containing the back-end database
BACKEND_DB_PORT | Specifies the port number of the host which containing the back-end database
BACKEND_DB_SCHEMA | Specifies the schema of the back-end database
BACKEND_DB_USERNAME | Specifies the user name of the back-end database
BACKEND_DB_PASSWORD | Specifies the password of the back-end database
OPENSTACK_USERNAME | The user name in OpenStack
OPENSTACK_PASSWORD | The password of the user in OpenStack
OPENSTACK_PROJECT_ID | The name of the project you choose
OPENSTACK_AUTH_URL | The authentication URL of Identity v2 API
OPENSTACK_CLUSTER_NAME | The name of the cluster you will create
OPENSTACK_CLUSTER_DATASTORE | The name of the datastore your trove image located at
OPENSTACK_CLUSTER_DATASTORE_VERSION | The version of the datastore your trove image located at
OPENSTACK_CLUSTER_VOLUME_SIZE_GB | Specifies the volume size of the cluster you will create
OPENSTACK_CLUSTER_AVAILABILITY_ZONE | Specifies the availability zone of the cluster you will create
DM_INSTANCE_KEY_FILE_PATH_GUEST | Specifies the path of the key-pair file used for SSH connection to the database guest machine from local

## Dashboard Configuration
1. Remove the openstack-dashboard-ubuntu-theme package:           
`sudo apt-get remove --auto-remove openstack-dashboard-ubuntu-theme`
2. Identify the directory of Openstack Horizon             
 * For official OpenStack installation in Ubuntu, the default path should be `/usr/share/openstack-dashboard`           
3. Link the Vault Dashboard code to Horizon. Execute commands
 ```bash
ln -s $VAULT_HOME/dashboard/_50_vault.py ${HORIZON_HOME}/openstack_dashboard/enabled/;
ln -s $VAULT_HOME/dashboard/_55_vault_admin.py ${HORIZON_HOME}/openstack_dashboard/enabled/;
ln -s $VAULT_HOME/dashboard/openstack_dashboard/dashboards/vault ${HORIZON_HOME}/openstack_dashboard/dashboards/;
ln -s $VAULT_HOME/dashboard/openstack_dashboard/dashboards/vault_admin ${HORIZON_HOME}/openstack_dashboard/dashboards/;
ln -snf $VAULT_HOME/dashboard/openstack_dashboard/urls.py ${HORIZON_HOME}/openstack_dashboard/;
ln -s $VAULT_HOME/dashboard/vault_theme/_styles.scss ${HORIZON_HOME}/openstack_dashboard/static/dashboard/css;
ln -s $VAULT_HOME/dashboard/vault_theme/vault.png ${HORIZON_HOME}/openstack_dashboard/static/dashboard/img;
ln -s $VAULT_HOME/dashboard/vault_theme/vault_logo.png ${HORIZON_HOME}/openstack_dashboard/static/dashboard/img;
 ```

4. Change the configuration variables in `$VAULT_HOME/dashboard/openstack_dashboard/dashboards/vault/conf.py`.

 Parameter Name | Description                       
 ------------ | ------------- 
 VAULT_DM_REST_URL | Specifies the Vault REST API URL
 OPENSTACK_USERNAME | The user name in OpenStack
 OPENSTACK_PASSWORD | The password of the user in OpenStack
 PROJECT_ID | The name of the project you choose
 AUTH_URL | The authentication URL of Identity v2 API
 VAULT_PROJECT_ID | The id of the Vault project
 VAULT_ROLE_ID | the role id of the Vault project

5. Open the HTML template `/usr/share/openstack-dashboard/openstack_dashboard/templates/_stylesheets.html` 
      
6. Add the following line into the template:         
`<link href='{{ STATIC_URL }}dashboard/css/_styles.scss' type='text/scss' media='screen' rel='stylesheet' />`

7. Reload the web server by executing command
```
service apache2 restart
```

## Start Vault
1.  Start deployment master by `$VAULT_HOME/deployment_master/bin/daemon.sh start`
2.  Start query router by `$VAULT_HOME/query_router/bin/daemon.sh start`

## Log in to the dashboard
The Openstack user with the admin user role could use the Vault system directly after the Vault system installation. Therefore, the service provider do not need to register for the Vault system.

1. Your user name and password should be the credentials you given in OpenStack.
2. Open a web browser 
3. Enter the host name or IP address in the address bar to access the dashboard page.            
`http://IP_ADDRESS/horizon`
4. Put your user name and password on the login page and click Sign In
 * The visible tabs and functions in the dashboard depend on the access permission of the user you logged in.
    * If you are logged in as a service provider, the Vault Admin tab will be displayed.

# Vault dashboard - Vault Admin tab

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_admin_dashboard.png" width="636" height="250">

From the Vault Admin tab, you can view the information related to tenant consolidation. From the Vault Admin tab, you can access the following categories:

1. Tenants: View the list of all Tenant details.
2. Tenant Status:
 * Tenant Activity: View the area charts which displays the tenant activity in a specific period.
3. Tenant Groups: View the list of all tenant groups details.
4. Tenant Group Status: 
 * Performance: View the performance of queries in Vault which reflects the finished execution times it should be when measured in an isolated environment.
 * SLA Guarantee: View the performance SLA guarantee which reflects the percentage of time the tenant can meet their SLA.

## Viewing Tenant
A list of tenant is displayed for tenant management. 
* ID: the tenant unique ID for identifying themselves.
* Name: the tenant name.
* Node Quantity: represents the number of nodes in parallel database that the tenant requested during parallel database creation.
* Tenant Group ID: the ID represents which group the tenant is allocated to. 

## Viewing Tenant Activity

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/tenant_status.png" width="635" height="290">

All tenant activities are displayed as area charts. Each tenant activity will be represented as above graph. 

The tenant activity will be displayed within a specific time period. Given that one of the tenant activity checking period is between 12:06:15 and 12:06:35, if Tenant 1 sent one query at 12:06:30, then the tenant activity is shown as 1 at 12:06:35.

## Viewing Tenant Group
A list of tenant Group is displayed for tenant Group management
* Group: represents the tenant group ID.
* Node Quantity: represents the number nodes in parallel database within the group.
* SLA: a tick if the SLA is reached. 
* Consolidation Effectiveness: the effectiveness of the grouping after consolidation which implies how many nodes are saved after consolidation.
* Composition: represents which tenants are involved in the group.

## Viewing Tenant Group Activity

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/tenant_group_status.png" width="558" height="483">

All tenant group activities are displayed as area charts. Each tenant group will be represented as above graph.

* Performance area chart: reflects the finished execution times it should be when measured in an isolated environment. Given that one of the performance checking period is between 13:21:15 and 13:21:35, if the value of performance is 2.0 at 13:21:35, it means a query has finished execution 2 time slower than it should be when measured in an isolated environment.

* SLA Guarantee area chart: reflects the percentage of time the tenant can meet their SLA. For example, if the value of RT-TTP is 100 which means the SLA could be reached all the time.

* Tenants deployed: displays the list of tenants which belong to the same group.

* Unconsolidated tenants: displays the list of tenants which need to be consolidated.

# How can Tenant use Vault system?
## Tenant Registration and Login
Tenant is necessary to register before using the Vault service. With the host name or public IP address obtained from service provider, the url `http://IP_ADDRESS/horizon/vault_register` allows tenant access the registration page.

Using the credentials given in registration page, the url `http://IP_ADDRESS/horizon` allows tenant access the dashboard.

# Vault dashboard - Vault tab
<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_dashboard.png" width="636" height="250">

From the Vault tab, tenant can view and manage the database within the Nova instances. Tenant can access the following categories:
 * Parallel Database Application: View, create and delete Parallel databases
 * Users: View, create and delete users in Parallel database 

## Launch Parallel databases
Parallel database is a database running inside a cluster of instances. You can launch a parallel database using the trove images in the datastore.

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_mppdbs.png" width="345" height="308">

1. Log in to the dashboard.
2. Select the appropriate project from the drop down menu at the top left.
3. On the Vault tab, click the Parallel Database Application category.
The dashboard shows the Parallel Databases with its name, id, node quantity status and so on.
4. Click Request Parallel Database above the table.
5. In the Request Parallel Database dialog box, specify the following values:
   * Tenant Name
	Assign a name to the Tenant.
   * Node Quantity
	To launch a multiple node parallel database, enter a value to specify the node quantity. 
Flavor
	Specify the size of the parallel database to launch
6. Click Add. 
 * The parallel database starts to be created in the cloud.

### Manage Parallel Databases
1. Log in to the dashboard
2. Select the appropriate project from the drop down menu at the top left.
3. On the Vault tab, click Parallel Database Application category.
4. Select a parallel database
5. Click Delete Parallel Database button to delete the unnecessary parallel database in the cloud

### Create Database User

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_users.png" width="344" height="382">

1. Log in to the dashboard.
2. Select the appropriate project from the drop down menu at the top left.
3. On the Vault tab, click User category.
 * The dashboard shows the users with their id, name and tenant name.
4. Click Add User above the table.
5. In the Add User dialog box, specify the following values:
   * Tenant Name
	Decide the user to which of the tenant’s parallel databases 
   * User Name
	Assign a name to the user
   * Password
	Assign password to the user
   * Confirmed Password
	The Confirmed Password should be same as the password entered in the Password field.
6. Click Create User
    * The user is created in the specific parallel databases.

### Manage Database Users
1. Log in to the dashboard
2. Select the appropriate project from the drop down menu at the top left.
3. On the Vault tab, click Users category.
4. Select a user
5. Click Delete User button to delete the unnecessary user in the parallel database

# Query Routing
Every tenant group may has more than one parallel database in cluster. Query router routes the tenants’ query to the available MPPDB instance in order to balance the workload of the MPPDB instances.

## Query Execution
To decide which tables should the query executed in, users need to define the schema by setting search path.  
* Schema Usage
 * Default Schema:
If the user has no definition on setting search path, your query will be executed in the default schema by default which is a schema created accompanying  by the parallel database creation.

 * User-defined Schema:
You can create and set your own schema on search path by using `set search_path to SCHEMA`. The query will be executed under the schema you set from now on.

## JDBC Application Example

Vault provides JDBC Driver to open a database connection, execute SQL query and return the results from the JDBC Application.

According to the connection string provided in the JDBC application, Vault would route the request to the available MPPDB(s) for processing the query request.

Example 1: Use this template example when you need to create your own JDBC application interacting with Vault. 
 ```
import java.sql.*;
            
public class Example() {
  //JDBC driver name and database URL
  static final String JDBC_DRIVER = "vault.jdbc.driver.VaultDriver";
  static final String connectionString = "jdbc:vault://localhost:8080/db_srvr/1";
  				
  //Database credentials
  static final String USER = "username";
  static final String PASSWORD = "password";
			
  public static void main(String[] args){
  Connection conn = null;
  Statement stmt = null;
  try{
    //Register JDBC driver.
   	Class.forName(JDBC_DRIVER);
   	 					
   	//Open a connection
    System.out.println("Connecting to database...");
    conn = DriverManager.getConnection(connectionString, USER, PASSWORD);
      					
    //Execute a query
    System.out.println("Creating statement...");
    stmt = conn.createStatement();
    stmt.executeUpdate("CREATE TABLE Market(Date Date, Name varchar(64), PTID integer)");
    stmt.execute("COPY Market From LOCAL '/Users/Vault/sample.txt' DELIMITER '\t'");
    ResultSet rs = stmt.executeQuery("Select * FROM Market");
    stmt.executeUpdate("DROP TABLE Market");					
    } catch(SQLException se){
      //Handle errors for JDBC
      se.printStackTrace();
   	}catch(Exception e){
      //Handle errors for Class.forName
      e.printStackTrace();
   	}finally{
      //finally block used to close resources
      try{
        if(stmt!=null)
          stmt.close();
      	}catch(SQLException se2){
      	}// nothing we can do
      	try{
         if(conn!=null)
           conn.close();
      	}catch(SQLException se){
           se.printStackTrace();
      }//end finally try
    }//end try
  }//end main
}//end Example
 ```
 1. Registering JDBC Driver
The intalled driver must be registered with your program. One of the most commone method for registering driver is using forName() method. In our example, Class.forName() is used to register the Vault driver.

 2. Creating Connection Object

 <img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/connection_string.png" width="480" height="307">

 DriverManager.getConnection() method is used to create connection object, the connectionString can be found in  Dashboard (The Connection String section is located under Parallel Database Application in Vault Tab).


 3. Creating Statements                  
The statement object is used to implement simple SQL statements. The Connection object will be used to create a Statement object.


 4. Executing Queries                 
Several query execution method could be used from Statement object:
  * execute: returns true if the query return a ResultSet object. Statement.getResultSet is used to get the ResultSet objects returned from the query.
  * executeQuery: returns ResultSet object returned from the query.
  * executeUpdate: Returns an integer which is the records quantity affected by the query.

# TroubleShooting
## Log location
(Optional) To ensure the query router run normally,  check log file in `log/qr.log` 