A service provider needs to make sure that they have fulfilled the preparations and requirements stated in **Prerequisite** section before the Vault system installation. Apart from the Prerequisite section, there are 6 Vault system installation steps that should be proceeded.

# 0. Prerequisite
## OpenStack Kilo
Before the Vault system installation, service provider should prepare a cluster with ubuntu server where Vault system is supported by Ubuntu 14.04 server, therefore the cluster should be installed with Ubuntu 14.04. Vault system needs to be installed on the OpenStack cluster where OpenStack cluster is prepared by setting up an OpenStack Kilo environment in the cluster. Vault is based on OpenStack **Kilo**, it is the 11th release of the open source software for building public, private cloud. 

There are 6 core services should be installed in the OpenStack cluster.
 * Keystone: provides the endpoints of the OpenStack services to allow Vault interacts with other existing OpenStack services. It also authenticates and authorises OpenStack user with 'vault' or 'admin' role to access the Vault API
 * Nova: supports the deployment and management of virtual machines in OpenStack environment which includes spawning, scheduling and terminating of machines on demand
 * Glance: manages the virtual machine disk image containing a operating system and the vertica database software which could deliver the service to Nova on demand during provisioning instances
 * Neutron: provides virtual network devices and services, such as router, firewall, DHCP server. Neutron mainly interacts with Nova to provide the networks and connectivity for the virtual machine
 * Cinder: provides additional volume attaching on virtual machines. The volume could be attached or detached from virtual machine on demand. Cinder manages the lifecycle of the volume from volume creation, volume attachment on virtual machines to release the volume from the virtual machine
 * Horizon: provides a web-based user interface to OpenStack services such as Nova, Cinder and so on

For the details of OpenStack installation, you can refer to the OpenStack official document.   
[http://docs.openstack.org/kilo/install-guide/install/apt/content/](http://docs.openstack.org/kilo/install-guide/install/apt/content/)

During preparing the OpenStack cluster, the OpenStack user with 'admin' role should be created. Apart from the 'admin' role, service provider also needs to create a Vault project and a Vault role in the OpenStack environment for using the Vault system. Therefore, a Vault project named 'vault' and a Vault role named 'vault' should be created in the OpenStack environment, but the OpenStack user with 'vault' role is not necessary to be created by service provider. For the details of Vault project and Vault role creation, you can refer to the OpenStack official document.                       
[http://docs.openstack.org/kilo/install-guide/install/apt/content/keystone-users.html]
(http://docs.openstack.org/kilo/install-guide/install/apt/content/keystone-users.html)

## OpenStack Trove Kilo
Vault depends on OpenStack Trove Kilo to create parallel database instances. Trove Kilo is an open source project for providing a scalable and reliable cloud database as a service in the OpenStack Kilo environment. Trove Kilo should be installed on the controller node in the OpenStack cluster. The following link shows you how to install Trove in the existing OpenStack Kilo environment.
[http://docs.openstack.org/developer/trove/dev/manual_install.html]
(http://docs.openstack.org/developer/trove/dev/manual_install.html)

## Trove Vertica image
Service provider needs to prepare Trove Vertica image with the Vertica database license for launching the parallel database instances. When Trove receives the request of database instance creation, it will boot the database instance through Nova. Nova provides service to support the deployment and lifecycle management of the database instance, it will launch the database instance with the Trove Vertica image. For the details of Trove image creation, you can refer to the OpenStack official document.
[http://docs.openstack.org/developer/trove/dev/building_guest_images.html](http://docs.openstack.org/developer/trove/dev/building_guest_images.html)

In addition, the key-pair file provides secure shell(SSH) access to the parallel database instances. Therefore, service provider should create a key-pair file through Nova and inject the key-pair file into the Nova instance during creating the Nova instance. Then, the Nova instance with the injected key-pair file can be used for preparing Trove Vertica image. The service provider should reserve the key-pair file securely for use during installing Vault system (will be discussed in the section of Deployment Master Configuration). For the details of key-pair file injection, you can refer to the OpenStack official document.
[http://docs.openstack.org/user-guide/cli-nova-configure-access-security-for-instances.html]
(http://docs.openstack.org/user-guide/cli-nova-configure-access-security-for-instances.html)
 
# 1. Vault package download
Vault package can be downloaded in the link:
[https://github.com/vault-team/vault-website/raw/master/vault_latest.zip]      
(https://github.com/vault-team/vault-website/raw/master/vault_latest.zip)

Unzip the zip file `vault_latest.zip` and it will be extracted as a file folder "vault". Vault should be installed on the controller node in the OpenStack environment, so service provider should put the file folder into a convenient location on the controller node in the OpenStack cluster. The rest of the instructions in the Wiki will refer to this location as **$VAULT_HOME**. For example, the vault file folder is put under the directory of '/home/dbg', the $VAULT_HOME will be '/home/dbg/vault'.

# 2. Vault backend database creation
## Database system installation
Vault backend database is responsible for storing the information of the tenant and cluster. The MySQL database system should be installed when preparing the OpenStack cluster before, the service provider needs to ensure that they have installed MySQL with version >= 5.6 or MariaDb with version >= 5.5 in the OpenStack cluster. For the details of installation of MySQL in the OpenStack cluster for Ubuntu 14.04, you can refer to the Ubuntu official document.
[https://help.ubuntu.com/14.04/serverguide/mysql.html]
(https://help.ubuntu.com/14.04/serverguide/mysql.html)

## Load Vault database schema 
After the installation of the MySQL database system, the Vault database should be prepared to support the data storage during Vault system running. 
 1. Create the Vault database  
`mysql> CREATE DATABASE vault;`
 2. Create Vault user  
`mysql> CREATE USER 'vault'@'%' IDENTIFIED BY 'VAULT_DBPASS';`  
Replace VAULT_DBPASS with a suitable password.
 3. Grant privileges for accessing the Vault database as  
`mysql> GRANT ALL PRIVILEGES ON * . * TO 'vault'@'%';`
 4. Flush privilege  
`mysql> FLUSH PRIVILEGES;`
 5. The Vault database schema is already prepared in the Vault package for importing into the Vault database. To import the database schema, the following command can directly import the Vault database schema from the Vault package into the Vault database:  
```
$ mysql -u vault -p vault < $VAULT_HOME/deployment_master/resources/vault_db_schema.sql
```

# 3. Query Router configuration
In the previous section of "Vault packages download", the Query Router is not ready for use. A service provider needs to undergo the following step to prepare the Query Router. The configuration of the Query Router should be well configured before running the Vault system.

Service provider needs to undergo the following steps to prepare the Query Router. You need to modify the configurations in `$VAULT_HOME/query_router/conf/vault_query_router.conf` in the OpenStack cluster as you need. The configuration options started with * stated in the following table is necessary to be modified.
                        
Configuration option = Default value | Description                       
------------ | -------------   
LISTEN_HOST = 0.0.0.0 | (StrOpt) Specifies the ip address of the host where Query Router runs on
LISTEN_PORT = 8080 | (IntOpt) Specifies the port which Query Router listens on                         
BACKEND_DB_HOST = 127.0.0.1| (StrOpt) Specifies the ip address of the host which containing the backend database                  
BACKEND_DB_PORT = 3306 | (IntOpt) Specifies the port number of the host which containing the backend database
BACKEND_DB_SCHEMA = vault | (StrOpt) Specifies the schema of the backend database
BACKEND_DB_USERNAME = vault | (StrOpt) Specifies the user name of the backend database
__*BACKEND_DB_PASSWORD = vault__ | (StrOpt) Specifies the password of the backend database
# 4. Deployment Master prerequisite installation
Some python libraries are required for Deployment Master. Run: 
```
# pip install -r $VAULT_HOME/deployment_master/requirements.txt
```
# 5. Deployment Master configuration
In the previous section of "Vault packages download", the Deployment Master is not ready for use. Service provider needs to undergo the following steps to prepare the Deployment Master

1. The key-pair file **$KEY_FILE** is generated in the previous section of "Trove Vertica image". Service provider puts the key-pair file generated in the "Trove Vertica image" section into `$VAULT_HOME/deployment_master/common/util` in the OpenStack cluster

2. The configuration of the Deployment Master must be configured before running the Vault system. The default settings is ready for Deployment Master listening on the localhost in the OpenStack cluster. But, the configuration options started with * stated in the following table is necessary to be modified within `$VAULT_HOME/deployment_master/conf/deployment_master.conf` in the OpenStack cluster

Configuration option = Default value  | Description                       
---------------------------   | ------------------------------   
BACKEND_DB_HOST = 127.0.0.1 | (StrOpt) Specifies the ip address of the host which containing the backend database
BACKEND_DB_PORT = 3306   | (IntOpt) Specifies the port number of the host which containing the backend database
BACKEND_DB_SCHEMA = vault   | (StrOpt) Specifies the schema of the backend database
BACKEND_DB_USERNAME = vault  | (StrOpt) Specifies the user name of the backend database
__*BACKEND_DB_PASSWORD = vault__  | (StrOpt) Specifies the password of the backend database
OPENSTACK_USERNAME = 'admin'  | (StrOpt) The admin user name in OpenStack
OPENSTACK_PASSWORD = 'admin'  | (StrOpt) The admin password of the user in OpenStack
OPENSTACK_PROJECT_ID = 'admin'  | (StrOpt) The admin name of the project you choose
OPENSTACK_AUTH_URL = 'http://127.0.0.1:5000/v2.0'  | (StrOpt) The authentication URL of identity v2 API
OPENSTACK_CLUSTER_NAME = 'vertica-cluster'  | (StrOpt) The name of the cluster you will create
__*OPENSTACK_CLUSTER_DATASTORE =''__   | (StrOpt) The name of the datastore your trove image located at
__*OPENSTACK_CLUSTER_DATASTORE_VERSION = ''__ | (StrOpt) The version of the datastore your trove image located at
OPENSTACK_CLUSTER_VOLUME_SIZE_GB = 1   | (IntOpt) Specifies the volume size of the cluster you will create
OPENSTACK_CLUSTER_AVAILABILITY_ZONE = 'nova' | (StrOpt) Specifies the availability zone of the cluster you will create
__*DM_INSTANCE_KEY_FILE_PATH_GUEST ='common/util/$KEY_FILE'__ | (StrOpt) Specifies the path of the key-pair file used for SSH connection to the database guest machine from local

# 6. Dashboard configuration
In the previous section of "Vault packages download", the Dashboard is not ready for use. A service provider needs to undergo the following steps to prepare the Dashboard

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

4. The default settings is ready for Dashboard running in the OpenStack cluster. But, the configuration options started with * stated in the following table is necessary to be modified within `$VAULT_HOME/dashboard/openstack_dashboard/dashboards/vault/conf.py` in the OpenStack cluster.

 Configuration option = Default value | Description                       
  ------------ | ------------- 
  VAULT_DM_REST_URL = 'http://0.0.0.0:8788' | (StrOpt) Specifies the Vault REST API url
  OPENSTACK_USERNAME = 'admin' | (StrOpt) The admin user name in OpenStack
  OPENSTACK_PASSWORD = 'admin' | (StrOpt) The admin password of the user in OpenStack
  PROJECT_ID = 'admin' | (StrOpt) The admin name of the project you choose
  AUTH_URL = 'http://0.0.0.0:5000/v2.0' | (StrOpt) The authentication URL of identity v2 API
  __*VAULT_PROJECT_ID = ''__  | (StrOpt) The id of the Vault project
  __*VAULT_ROLE_ID__ = ''  | (StrOpt) The role id of the Vault role

5. Open the HTML template `/usr/share/openstack-dashboard/openstack_dashboard/templates/_stylesheets.html` in the OpenStack cluster and add the following line into the template:       
`<link href='{{ STATIC_URL }}dashboard/css/_styles.scss' type='text/scss' media='screen' rel='stylesheet' />`

# 7. Start Vault system

 1. The Deployment Master is started by the command:  
`# $VAULT_HOME/deployment_master/bin/daemon.sh start`
 2. The Query Router is started by the command:  
`# $VAULT_HOME/query_router/bin/daemon.sh start`  
(Optional) To ensure the Query Router run normally,  check log file in `log/qr.log`  
 3. The Dashboard is started by restarting the web server using the following command in the OpenStack cluster   
`# service apache2 restart`   