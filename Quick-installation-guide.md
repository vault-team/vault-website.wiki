A service provider needs to make sure that the preparations and requirements stated in the **Prerequisite** section have been fulfilled before going through the installation steps of Vault. Apart from the Prerequisite section, the document outlines 6 installation steps for installing Vault.

# 0. Prerequisite
## OpenStack Kilo
Before going through the installation steps of Vault, the service provider should prepare a Linux cluster in which Ubuntu 14.04 server has been successfully tested for setting up a Linux cluster to support Vault services. The Linux environment can also be set up with other Linux server distributions like Red Hat Enterprise Linux and CentOS Linux to prepare a Linux cluster but the Linux cluster used in this guide is set up with Ubuntu 14.04 server. In addition, Vault is installed in the OpenStack cluster which is prepared by setting up an OpenStack Kilo environment in the Linux cluster. Vault is based on OpenStack **Kilo**, it is the 11th release of the open source software for building public, private cloud. To set up an OpenStack Kilo environment, there are 6 OpenStack core services should be installed in the Linux cluster.
 * Keystone: provides the endpoints of the OpenStack services to allow the interaction between Vault and other existing OpenStack services. It also authenticates and authorises the OpenStack user with the 'vault' role or 'admin' role to access Vault API
 * Nova: supports the deployment and management of virtual machines in the OpenStack cloud. Nova instance is a virtual machine that runs inside the OpenStack cloud
 * Glance: manages the virtual machine image. Since the virtual machine image contains an operating system, Glance delivers the virtual machine image to Nova during provisioning Nova instances
 * Neutron: provides virtual network devices and services, such as router, firewall, DHCP server. Neutron mainly interacts with Nova to provide the networks and connectivities for the Nova instances
 * Cinder: provides additional volume attachment on Nova instances. The volume could be attached or detached from the Nova instance to adjust the disk space of the Nova instance. The virtual machine image could be written into the volume for Nova to utilize as a bootable, persistent root volume for the Nova instances
 * Horizon: provides a web-based user interface to different OpenStack services such as Nova, Cinder and so on

Please visit the following link for the details of OpenStack installation  
[http://docs.openstack.org/kilo/install-guide/install/apt/content/](http://docs.openstack.org/kilo/install-guide/install/apt/content/)

Apart from the 'admin' role created during setting up the OpenStack cluster, the service provider also needs to create a Vault project named 'vault' and a Vault role named 'vault' in the OpenStack cloud for supporting Vault services. Please visit the following link for the details of Vault project and Vault role creation.
[http://docs.openstack.org/kilo/install-guide/install/apt/content/keystone-users.html]
(http://docs.openstack.org/kilo/install-guide/install/apt/content/keystone-users.html)

## OpenStack Trove Kilo
Vault depends on OpenStack Trove Kilo to create parallel database instances. Trove Kilo is an open source project which aims to provide a scalable and reliable cloud database as a service in the OpenStack Kilo environment. Trove Kilo should be installed on the controller node in the OpenStack cluster. Please visit the following link for the details of Trove installation in the existing OpenStack Kilo environment.
[http://docs.openstack.org/developer/trove/dev/manual_install.html]
(http://docs.openstack.org/developer/trove/dev/manual_install.html)

## Trove Vertica image
A service provider needs to prepare a Trove Vertica image with the Vertica database license for creating the parallel database instances. When Trove receives the request of creating parallel database instance, it requests Nova for the service to support the deployment and lifecycle management of the parallel database instance. Nova creates the parallel database instance with the Trove Vertica image. Please visit the following link for the details of preparing a Trove image.
[http://docs.openstack.org/developer/trove/dev/building_guest_images.html](http://docs.openstack.org/developer/trove/dev/building_guest_images.html)

In addition, the key-pair file provides secure shell(SSH) access to the parallel database instances. The service provider should create a key-pair file through Nova and inject the key-pair file into the Nova instance during creating the Nova instance. Then, the Nova instance with the injected key-pair file can be used for preparing Trove Vertica image. The service provider should reserve the key-pair file securely for use in the coming Vault installation steps (will be discussed in the section of Deployment Master configuration). Please visit the following link for the details of key-pair file injection.
[http://docs.openstack.org/user-guide/cli-nova-configure-access-security-for-instances.html]
(http://docs.openstack.org/user-guide/cli-nova-configure-access-security-for-instances.html)
 
# 1. Vault package download
Vault package can be downloaded from the following link:
[https://github.com/vault-team/vault-website/raw/master/vault_latest.zip]      
(https://github.com/vault-team/vault-website/raw/master/vault_latest.zip)

After downloading Vault package, the service provider unzips the package `vault_latest.zip` and extracts the package as a file folder "vault". Vault should be installed on the controller node in the OpenStack cluster, so the service provider should put the file folder into a convenient location on the controller node in the OpenStack cluster. The rest of the installation guide in the Wiki calls this location as **$VAULT_HOME**. For example, if the service provider put the folder under the directory of '/home/dbg', thus $VAULT_HOME will become '/home/dbg/vault'.

# 2. Vault backend database creation
## Database management system installation
A cluster belongs to a tenant group which is composed of the parallel database instances and a tenant group is composed of tenants who belong to the same group to share the parallel database instances in the cluster. The backend database of Vault is responsible for storing the information about the tenant and cluster. 
The database management system should have been installed when setting up the OpenStack cluster, but the version of the database management system in the OpenStack cluster should be examined.   
The version of the database management system should be:   
`MySQL with version >= 5.6` or `MariaDB with version >= 5.5`
## Load Vault database schema 
After ensuring the database management system is ready, the backend database of Vault should be prepared to support the data storage during Vault running in the OpenStack cluster. 
 1. Create Vault backend database  
`mysql> CREATE DATABASE vault;`
 2. Create Vault user  
`mysql> CREATE USER 'vault'@'%' IDENTIFIED BY 'VAULT_DBPASS';`  
Replace VAULT_DBPASS with a suitable password.
 3. Grant privileges for accessing the backend database of Vault as  
`mysql> GRANT ALL PRIVILEGES ON * . * TO 'vault'@'%';`
 4. Flush privileges  
`mysql> FLUSH PRIVILEGES;`
 5. The following command can directly import the database schema of Vault from Vault package into the backend database of Vault:  
```
$ mysql -u vault -p vault < $VAULT_HOME/deployment_master/resources/vault_db_schema.sql
```

# 3. Query Router configuration
A service provider needs to do the following steps to prepare the Query Router. The Query Router routes the tenants’ query to the available parallel database instance according to the tenant placement and balances the workload of the parallel database instances in the cluster.

The configure script `$VAULT_HOME/query_router/conf/vault_query_router.conf` in the OpenStack cluster could be modified and the configuration options started with * as listed in the following table is necessary to be modified in the configure script.
                        
Configuration option = Default value | Description                       
------------ | -------------   
LISTEN_HOST = 0.0.0.0 | (StrOpt) The IP address of the host that runs the Query Router
LISTEN_PORT = 8080 | (IntOpt) The port on which the Query Router will listen                         
BACKEND_DB_HOST = 127.0.0.1| (StrOpt) The IP address of the host that runs the backend database of Vault                 
BACKEND_DB_PORT = 3306 | (IntOpt) The port on which the backend database of Vault will listen
BACKEND_DB_SCHEMA = vault | (StrOpt) The schema name of the backend database of Vault
BACKEND_DB_USERNAME = vault | (StrOpt) The user name of the backend database of Vault
__*BACKEND_DB_PASSWORD = vault__ | (StrOpt) The password of the backend database of Vault

# 4. Deployment Master installation prerequisite
Some python libraries are required for use with the Deployment Master. Run: 
```
# pip install -r $VAULT_HOME/deployment_master/requirements.txt
```

# 5. Deployment Master configuration
A service provider needs to do the following steps to prepare the Deployment Master. The Deployment Master allocates tenants onto the parallel database instances.

1. A service provider puts the key-pair file generated in the "Trove Vertica image" section into the directory `$VAULT_HOME/deployment_master/common/util` in the OpenStack cluster

2. The default settings are ready for the Deployment Master running on the localhost in the OpenStack cluster. 
The configure script `$VAULT_HOME/deployment_master/conf/deployment_master.conf` in the OpenStack cluster could be modified and the configuration options started with * as listed in the following table are necessary to be modified in the configure script.

Configuration option = Default value  | Description                       
---------------------------   | ------------------------------   
BACKEND_DB_HOST = 127.0.0.1 | (StrOpt) The IP address of the host that runs the backend database of Vault
BACKEND_DB_PORT = 3306   | (IntOpt) The port on which the backend database of Vault will listen
BACKEND_DB_SCHEMA = vault   | (StrOpt) The schema name of the backend database of Vault
BACKEND_DB_USERNAME = vault  | (StrOpt) The user name of the backend database of Vault
__*BACKEND_DB_PASSWORD = vault__  | (StrOpt) The password of the backend database of Vault
OPENSTACK_USERNAME = 'admin'  | (StrOpt) The admin name in the OpenStack cluster
OPENSTACK_PASSWORD = 'admin'  | (StrOpt) The admin password in the OpenStack cluster
OPENSTACK_PROJECT_ID = 'admin'  | (StrOpt) The admin name of the project
OPENSTACK_AUTH_URL = 'http://127.0.0.1:5000/v2.0'  | (StrOpt) An authentication URL for the Identity service v2.0
OPENSTACK_CLUSTER_NAME = 'vertica-cluster'  | (StrOpt) The name of the cluster to be created
__*OPENSTACK_CLUSTER_DATASTORE =''__   | (StrOpt) The name of the datastore your Trove Vertica image located in
__*OPENSTACK_CLUSTER_DATASTORE_VERSION = ''__ | (StrOpt) The version of the datastore your Trove Vertica image located in
OPENSTACK_CLUSTER_VOLUME_SIZE_GB = 1   | (IntOpt) The volume size of the cluster to be created
OPENSTACK_CLUSTER_AVAILABILITY_ZONE = 'nova' | (StrOpt) The availability zone of the cluster to be created
__*DM_INSTANCE_KEY_FILE_PATH_GUEST ='common/util/$KEY_FILE'__ | (StrOpt) The path of the key-pair file generated in the "Trove Vertica image" section

# 6. Dashboard configuration
A service provider needs to do the following steps to prepare the Dashboard (vault-dashboard). The Dashboard provides a web-based user interface for accessing Vault services. 

1. Remove the openstack-dashboard-ubuntu-theme package from the OpenStack cluster:           
`sudo apt-get remove --auto-remove openstack-dashboard-ubuntu-theme`
2. Identify the directory of OpenStack Horizon (**$HORIZON_HOME**) in the OpenStack cluster            
 * For official OpenStack installation in Ubuntu, the default path of $HORIZON_HOME should be `/usr/share/openstack-dashboard`           
3. Link the Dashboard code to Horizon by running **ALL** commands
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

4. The default settings are ready for the Dashboard running in the OpenStack cluster. The configure script `$VAULT_HOME/dashboard/openstack_dashboard/dashboards/vault/conf.py` in the OpenStack cluster could be modified and the configuration options started with * as listed in the following table are necessary to be modified in the configure script. 

 Configuration option = Default value | Description                       
  ------------ | ------------- 
  VAULT_DM_REST_URL = 'http://0.0.0.0:8788' | (StrOpt) The url of Vault REST API
  OPENSTACK_USERNAME = 'admin' | (StrOpt) The admin name in the OpenStack cluster
  OPENSTACK_PASSWORD = 'admin' | (StrOpt) The admin password in the OpenStack cluster
  PROJECT_ID = 'admin' | (StrOpt) The admin name of the project
  AUTH_URL = 'http://0.0.0.0:5000/v2.0' | (StrOpt) An authentication URL for the Identity service v2.0
  __*VAULT_PROJECT_ID = ''__  | (StrOpt) The project id of Vault project
  __*VAULT_ROLE_ID__ = ''  | (StrOpt) The role id of Vault role

5. Open the HTML template `/usr/share/openstack-dashboard/openstack_dashboard/templates/_stylesheets.html` in the OpenStack cluster and add the following line into the template:       
`<link href='{{ STATIC_URL }}dashboard/css/_styles.scss' type='text/scss' media='screen' rel='stylesheet' />`

# 7. Start Vault

 1. The Deployment Master is started by the command:  
`# $VAULT_HOME/deployment_master/bin/daemon.sh start`
 2. The Query Router is started by the command:  
`# $VAULT_HOME/query_router/bin/daemon.sh start`  
(Optional) Please check log file in `log/qr.log` to ensure that the Query Router runs normally  
 3. The Dashboard is started by restarting the web server   
`# service apache2 restart`   