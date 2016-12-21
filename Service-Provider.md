# What services can you provide for tenant?
## Offer parallel database instances to your tenant

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_mppdbs.png" width="626" height="382">

Allow tenant to create parallel database instance easily with only three basic attributes, tenant name, node quantity and flavor. Based on different tenant needs, tenant is able to create parallel database instances with different node quantity and flavor.

## Allow tenant to query parallel database

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/connection_string.png" width="650" height="396">

The parallel database instance information is provided such as parallel database status, flavor and so forth. The JDBC connection string is provided for the tenant to query parallel database through the JDBC application.

# Quick Installation Guide
Service provider need to make sure that they have fulfilled the preparations and requirements stated in Prerequisite section before the Vault system installation. Apart from the Prerequisite section, there are 6 Vault system installation steps that should be proceeded.

## 0. Prerequisite
### OpenStack Kilo
Before the Vault system installation, service provider should prepare a cluster with ubuntu server where Vault system is supported by Ubuntu 14.04 server, therefore the cluster should be installed with Ubuntu 14.04. Vault system need to be installed on the OpenStack cluster where OpenStack cluster is prepared by setting up an OpenStack Kilo environment in the cluster. Vault is based on OpenStack **Kilo**, it is the 11th release of the open source software for building public, private cloud. In addition, the OpenStack cluster should be installed with Neutron to provide virtual network devices and services in the cloud such as router, firewall and so on. For the details of OpenStack installation, you can refer to the OpenStack official document.   
[http://docs.openstack.org/kilo/install-guide/install/apt/content/](http://docs.openstack.org/kilo/install-guide/install/apt/content/)

Service provider need to create a Vault project and a Vault role in the OpenStack environment for using the Vault system. Therefore, a Vault project named 'vault' and a Vault role named 'vault' should be created in the OpenStack environment, you can refer to the OpenStack official document.                       
[http://docs.openstack.org/kilo/install-guide/install/apt/content/keystone-users.html]
(http://docs.openstack.org/kilo/install-guide/install/apt/content/keystone-users.html)

### OpenStack Trove Kilo
Vault depends on OpenStack Trove Kilo to create parallel database instances. Trove Kilo is an open source project for providing a scalable and reliable cloud database as a service in the OpenStack Kilo environment. The following link shows you how to install Trove in the existing OpenStack Kilo environment.
[http://docs.openstack.org/developer/trove/dev/manual_install.html]
(http://docs.openstack.org/developer/trove/dev/manual_install.html)

### Trove Vertica Image
The service provider need to prepare Trove Vertica Image with the Vertica database license for launching the parallel database instances. When Trove receives the request of database instance creation, it will boot the database instance through Nova. Nova provides service to support the deployment and lifecycle management of the database instance, it will launch the database instance with the Trove Vertica Image. For the details of Trove Image creation, you can refer to the OpenStack official document.
[http://docs.openstack.org/developer/trove/dev/building_guest_images.html](http://docs.openstack.org/developer/trove/dev/building_guest_images.html)

In addition, the key-pair file provides SSH access to the parallel database instances. Therefore, service provider should create a key-pair file through Nova and inject the key-pair file into the Nova instance during launching the Nova instance. Then, the Nova instance with the injected key-pair file can be used for preparing Trove Vertica Image. Service provider should reserve the key-pair file securely for use during installing Vault system (will be discussed in the section of Deployment Master Configuration). For the details of key-pair file injection, you can refer to the OpenStack official document.
[http://docs.openstack.org/user-guide/cli-nova-configure-access-security-for-instances.html]
(http://docs.openstack.org/user-guide/cli-nova-configure-access-security-for-instances.html)
 
## 1. Vault packages download
Vault package can be downloaded in the link:
[https://github.com/vault-team/vault-website/raw/master/vault_latest.zip]      
(https://github.com/vault-team/vault-website/raw/master/vault_latest.zip)

Unzip the Zip file `vault_latest.zip` and it will be extracted as a file folder "vault". Put the file folder into a convenient location in the OpenStack cluster. The rest of the instructions in the Wiki will refer to this location as **$VAULT_HOME**. For example, the vault file folder is put under the directory of '/home/dbg', the $VAULT_HOME will be '/home/dbg/vault'.

## 2. Vault backend database Installation
### MySQL Installation
Vault backend database is responsible for storing the information of the tenant and cluster. Service provider need to install MySQL with version >= 5.6 in the OpenStack cluster. For the details of installation of MySQL in the OpenStack cluster for Ubuntu 14.04, you can refer to the Ubuntu official document.
[https://help.ubuntu.com/14.04/serverguide/mysql.html]
(https://help.ubuntu.com/14.04/serverguide/mysql.html)

### Load Vault database schema 
After the installation of the MySQL database system, the Vault database should be prepared to support the data storage during Vault system running. 
 1. Create the Vault database  
`mysql> CREATE DATABASE vault;`
 2. Create Vault user  
`mysql> CREATE USER 'vault'@'%' IDENTIFIED BY 'vault';`
 3. Grant privileges for accessing the Vault database as  
`mysql> GRANT ALL PRIVILEGES ON * . * TO 'vault'@'%';`
 4. Flush privilege  
`mysql> FLUSH PRIVILEGES;`
 5. The Vault database schema is already prepared in the Vault package for importing into the Vault database. To import the database schema, the following command can directly import the Vault database schema from the Vault package into the Vault database:  
```
$ mysql -u vault -p vault < $VAULT_HOME/deployment_master/resources/vault_db_schema.sql
```

## 3. Query Router Configuration
In the previous section of "Vault packages download", the query router may not ready for use. Service provider may need to undergo the following step to prepare the query router. The configuration of the query router should be well configured before running the Vault system.

It is **OPTIONAL** for modifying the configurations in query router since the default settings is ready for query router listening on the localhost in the OpenStack cluster. But you are still allow to modify the configurations in `$VAULT_HOME/query_router/conf/vault_query_router.conf` in the OpenStack cluster as you need. 
                        
Configuration option = Default value | Description                       
------------ | -------------   
LISTEN_HOST = 0.0.0.0 | (StrOpt) Specifies the ip address of the host where query router runs on
LISTEN_PORT = 8080 | (IntOpt) Specifies the port which query router listens on                         
BACKEND_DB_HOST = 127.0.0.1| (StrOpt) Specifies the ip address of the host which containing the back-end database                  
BACKEND_DB_PORT = 3306 | (IntOpt) Specifies the port number of the host which containing the back-end database
BACKEND_DB_SCHEMA = vault | (StrOpt) Specifies the schema of the back-end database
BACKEND_DB_USERNAME = vault | (StrOpt) Specifies the user name of the back-end database
BACKEND_DB_PASSWORD = vault | (StrOpt) Specifies the password of the back-end database

## 4. Deployment Master Configuration
In the previous section of "Vault packages download", the deployment master is not ready for use. Service provider need to undergo the following steps to prepare the deployment master

1. The key-pair file **$KEY_FILE** is generated in the previous section of "Trove Vertica Image". Service provider put the key-pair file generated in the "Trove Vertica Image" section into `$VAULT_HOME/deployment_master/common/util` in the OpenStack cluster

2. The configuration of the deployment master must be configured before running the Vault system. The default settings is ready for deployment master listening on the localhost in the OpenStack cluster. But, the configuration options started with * stated in the following table is necessary to be modified within `$VAULT_HOME/deployment_master/conf/deployment_master.conf` in the OpenStack cluster

Configuration option = Default value  | Description                       
---------------------------   | ------------------------------   
BACKEND_DB_HOST = 127.0.0.1 | (StrOpt) Specifies the ip address of the host which containing the back-end database
BACKEND_DB_PORT = 3306   | (IntOpt) Specifies the port number of the host which containing the back-end database
BACKEND_DB_SCHEMA = vault   | (StrOpt) Specifies the schema of the back-end database
BACKEND_DB_USERNAME = vault  | (StrOpt) Specifies the user name of the back-end database
BACKEND_DB_PASSWORD = vault  | (StrOpt) Specifies the password of the back-end database
OPENSTACK_USERNAME = 'admin'  | (StrOpt) The admin user name in OpenStack
OPENSTACK_PASSWORD = 'admin'  | (StrOpt) The admin password of the user in OpenStack
OPENSTACK_PROJECT_ID = 'admin'  | (StrOpt) The admin name of the project you choose
OPENSTACK_AUTH_URL = 'http://127.0.0.1:5000/v2.0'  | (StrOpt) The authentication URL of Identity v2 API
OPENSTACK_CLUSTER_NAME = 'vertica-cluster'  | (StrOpt) The name of the cluster you will create
__*OPENSTACK_CLUSTER_DATASTORE =''__   | (StrOpt) The name of the datastore your trove image located at
__*OPENSTACK_CLUSTER_DATASTORE_VERSION = ''__ | (StrOpt) The version of the datastore your trove image located at
OPENSTACK_CLUSTER_VOLUME_SIZE_GB = 1   | (IntOpt) Specifies the volume size of the cluster you will create
OPENSTACK_CLUSTER_AVAILABILITY_ZONE = 'nova' | (StrOpt) Specifies the availability zone of the cluster you will create
__*DM_INSTANCE_KEY_FILE_PATH_GUEST ='common/util/$KEY_FILE'__ | (StrOpt) Specifies the path of the key-pair file used for SSH connection to the database guest machine from local

## 5. Dashboard Configuration
In the previous section of "Vault packages download", the dashboard is not ready for use. Service provider need to undergo the following steps to prepare the dashboard

1. Remove the openstack-dashboard-ubuntu-theme package from the OpenStack cluster:           
`sudo apt-get remove --auto-remove openstack-dashboard-ubuntu-theme`
2. Identify the directory of Openstack Horizon (**$HORIZON_HOME**) in the OpenStack cluster            
 * For official OpenStack installation in Ubuntu, the default path of $HORIZON_HOME should be `/usr/share/openstack-dashboard`           
3. Link the Vault Dashboard code to Horizon. Execute **ALL** commands
 ```bash
ln -s $VAULT_HOME/dashboard/_50_vault.py $HORIZON_HOME/openstack_dashboard/enabled/;
ln -s $VAULT_HOME/dashboard/_55_vault_admin.py $HORIZON_HOME/openstack_dashboard/enabled/;
ln -s $VAULT_HOME/dashboard/openstack_dashboard/dashboards/vault $HORIZON_HOME/openstack_dashboard/dashboards/;
ln -s $VAULT_HOME/dashboard/openstack_dashboard/dashboards/vault_admin $HORIZON_HOME/openstack_dashboard/dashboards/;
ln -snf $VAULT_HOME/dashboard/openstack_dashboard/urls.py $HORIZON_HOME/openstack_dashboard/;
ln -s $VAULT_HOME/dashboard/vault_theme/_styles.scss $HORIZON_HOME/openstack_dashboard/static/dashboard/css;
ln -s $VAULT_HOME/dashboard/vault_theme/vault.png $HORIZON_HOME/openstack_dashboard/static/dashboard/img;
ln -s $VAULT_HOME/dashboard/vault_theme/vault_logo.png $HORIZON_HOME/openstack_dashboard/static/dashboard/img;
 ```

4. The default settings is ready for dashboard running in the OpenStack cluster. But, the configuration options started with * stated in the following table is necessary to be modified within `$VAULT_HOME/dashboard/openstack_dashboard/dashboards/vault/conf.py` in the OpenStack cluster.

 Configuration option = Default value | Description                       
  ------------ | ------------- 
  VAULT_DM_REST_URL = 'http://0.0.0.0:8788' | (StrOpt) Specifies the Vault REST API URL
  OPENSTACK_USERNAME = 'admin' | (StrOpt) The admin user name in OpenStack
  OPENSTACK_PASSWORD = 'admin' | (StrOpt) The admin password of the user in OpenStack
  PROJECT_ID = 'admin' | (StrOpt) The admin name of the project you choose
  AUTH_URL = 'http://0.0.0.0:5000/v2.0' | (StrOpt) The authentication URL of Identity v2 API
  __*VAULT_PROJECT_ID = ''__  | (StrOpt) The id of the Vault project
  __*VAULT_ROLE_ID__ = ''  | (StrOpt) The role id of the Vault role

5. Open the HTML template `/usr/share/openstack-dashboard/openstack_dashboard/templates/_stylesheets.html` in the OpenStack cluster and add the following line into the template:       
`<link href='{{ STATIC_URL }}dashboard/css/_styles.scss' type='text/scss' media='screen' rel='stylesheet' />`

6. Restart the web server by executing command in the OpenStack cluster  
`service apache2 restart` 

## 6. Start Vault System

 1. The deployment master is started by the command:  
`$VAULT_HOME/deployment_master/bin/daemon.sh start`
 2. The query router is started by the command:  
`$VAULT_HOME/query_router/bin/daemon.sh start`

(Optional) To ensure the query router run normally,  check log file in `log/qr.log`

# How Service Provider manage the Vault System?

## Log in to the dashboard
The OpenStack user with the admin user role could use the Vault system directly after the Vault system installation. Therefore, the service provider do not need to register for the Vault system.

1. Your admin user name and password should be the credentials you given in OpenStack.
2. Open a web browser 
3. Enter the host name or IP address in the address bar to access the dashboard page.            
`http://IP_ADDRESS/horizon`
4. Put your admin user name and password on the login page and click Sign In
 * The visible tabs and functions in the dashboard depend on the access permission of the user you logged in.
    * If you are logged in as a service provider, the Vault Admin tab will be displayed.

## Vault dashboard - Vault Admin tab

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_admin_dashboard.png" width="580" height="300">

From the Vault Admin tab, you can view the information related to tenant consolidation. From the Vault Admin tab, you can access the following categories:

1. Tenants: View the list of all Tenant details.
2. Tenant Status:
 * Tenant Activity: View the area charts which displays the tenant activity in a specific period.
3. Tenant Groups: View the list of all tenant groups details.
4. Tenant Group Status: 
 * Performance: View the performance of queries in Vault which reflects the finished execution times it should be when measured in an isolated environment.
 * SLA Guarantee: View the performance SLA guarantee which reflects the percentage of time the maximum number of active tenant of that tenant group smaller or equal to the number of parallel database instances in the cluster.

## Viewing Tenant
A list of tenant is displayed for tenant management. 
* ID: the tenant unique ID for identifying themselves.
* Name: the tenant name.
* Node Quantity: represents the number of nodes in parallel database instance that the tenant requested during parallel database instance creation.
* Tenant Group ID: the ID represents which group the tenant is allocated to. 

## Viewing Tenant Activity

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/tenant_status.png" width="635" height="290">

All tenant activities are displayed as area charts. Each tenant activity will be represented as above graph. 

The tenant activity will be displayed within a specific time period. Given that one of the tenant activity checking period is between 12:06:15 and 12:06:35, if Tenant 1 sent one query at 12:06:30, then the tenant activity is shown as 1 at 12:06:35.

## Viewing Tenant Group
A list of tenant group is displayed for tenant group management
* Group: represents the tenant group ID.
* Node Quantity: represents the number nodes in parallel database instance within the group.
* SLA: a tick if the SLA is reached. 
* Consolidation Effectiveness: the effectiveness of grouping after consolidation which implies how many nodes are saved after consolidation.
* Composition: represents which tenants are involved in the group.

## Viewing Tenant Group Activity

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/tenant_group_status.png" width="558" height="483">

All tenant group activities are displayed as area charts. Each tenant group will be represented as above graph.

* Performance area chart: reflects the finished execution times it should be when measured in an isolated environment. Given that one of the performance checking period is between 13:21:15 and 13:21:35, the value of performance is 2.0 at 13:21:35, it means a query has finished execution 2 time slower than it should be when measured in an isolated environment.

* SLA Guarantee area chart: reflects the percentage of time the maximum number of active tenant of that tenant group smaller than or equal to the number of parallel database instances in the cluster. For example, the value of RT-TTP is 100 which means the maximum number of active tenant of that tenant group do not exceed the number of parallel database instances in the tenant group so the SLA could be reached all the time.

* Tenants deployed: displays the list of tenants which belong to the same group.

* Unconsolidated tenants: displays the list of tenants which need to be consolidated.

# How Tenant use the Vault system?
## Tenant Registration and Login
Tenant is necessary to register before using the Vault service. With the host name or public IP address obtained from service provider, the url `http://IP_ADDRESS/horizon/vault_register` allows tenant access the registration page.

Using the credentials given in registration page, the url `http://IP_ADDRESS/horizon` allows tenant access the dashboard.

## Vault dashboard - Vault tab

From the Vault tab, tenant can view and manage the parallel database instances. Tenant can access the following categories:
 * Parallel Database Application: View, create and delete Parallel database instances
 * Users: View, create and delete users in Parallel database 

## Launch Parallel database instances

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_mppdbs.png" width="585" height="366">

Tenant can create parallel database instance by providing tenant name, node quantity and flavor. Then, the parallel database instance will start to be created in the cloud and the connection information will be returned.

## Manage Parallel Database instances

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_dashboard.png" width="605" height="316">

The basic attributes of the parallel database instances are shown in the table for tenant to manage them. With the information provided in the table, tenant is able to remove a specific parallel database instance from the cloud.

## Create Database User

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_users.png" width="626" height="382">

Tenant can create and assign user to their parallel databases.

## Manage Database Users

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/user_list.png" width="656" height="342">

The basic attributes of the database users are shown in the table for tenant to manage them. With the information provided in the table, tenant is able to remove users from the parallel database.

## Query Execution
### Schema Usage
Database users have the option to define the schema by setting search path to decide which schema the query should be executed in.

* Default Schema:
If the database user has no definition on setting search path, their query will be executed in the default schema by default. The default schema is created automatically accompanying by the parallel database instance creation.

* User-defined Schema:
Database user can create and set their own schema on search path by the `set search_path to SCHEMA` statement. The upcoming queries will be executed under the schema specified by the database user from now on.

### JDBC Application

Vault provides JDBC Driver for database users to open a database connection, execute SQL query and return the results from the JDBC Application.

 1. Registering JDBC Driver
The installed driver must be registered with the program. One of the most commone method for registering driver is using forName() method. In our example, Class.forName() is used to register the Vault driver.

 2. Creating Connection Object

 <img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/connection_string.png" width="650" height="396">

 DriverManager.getConnection() method is used to create connection object, the connectionString can be found in  Dashboard as above.


 3. Creating Statements                  
The statement object is used to implement simple SQL statements. The Connection object will be used to create a Statement object.


 4. Executing Queries                 
Several query execution method could be used from Statement object:
  * execute: returns true if the query return a ResultSet object. Statement.getResultSet is used to get the ResultSet objects returned from the query.
  * executeQuery: returns ResultSet object returned from the query.
  * executeUpdate: Returns an integer which is the records quantity affected by the query.