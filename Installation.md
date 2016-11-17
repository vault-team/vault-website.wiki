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

# Steps
## Download Vault Binary Package
Vault package can be download:
[https://github.com/polyu-vault/vault-website/raw/master/vault_latest.zip](https://github.com/polyu-vault/vault-website/raw/master/vault_latest.zip)
## Unpack the Binary Package
Unzip the Zip file. It will be extracted into a directory "vault". Put the directory into a convenient location. The rest of the instructions in the Wiki will refer to this location as **$VAULT_HOME**

## Load Vault database schema 
1. Create the Vault database
2. Create the user for Vault database
3. Import the database schema
```bash
$ mysql -u DB_USER_NAME -p DB_NAME < $VAULT_HOME/deployment_master/resources/vault_db_schema.sql
```

## Configurate Query Router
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


## Configurate Deployment Master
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

## Install Dashboard
1. Remove the openstack-dashboard-ubuntu-theme package (Optional):           
`sudo apt-get remove --auto-remove openstack-dashboard-ubuntu-theme`
2. Identify the directory of Openstack Horizon             
 * For official OpenStack installation in Ubuntu, the default path should be `/usr/share/openstack-dashboard`           
3. Link the Vault Dashboard code to Horizon. Execute commands
 ```bash
ln -s $VAULT_HOME/dashboard/_50_thrifty.py ${HORIZON_HOME}/openstack_dashboard/enabled/;
ln -s $VAULT_HOME/dashboard/_55_thrifty_admin.py ${HORIZON_HOME}/openstack_dashboard/enabled/;
ln -s $VAULT_HOME/dashboard/openstack_dashboard/dashboards/thrifty ${HORIZON_HOME}/openstack_dashboard/dashboards/;
ln -s $VAULT_HOME/dashboard/openstack_dashboard/dashboards/thrifty_admin ${HORIZON_HOME}/openstack_dashboard/dashboards/;
ln -snf $VAULT_HOME/dashboard/openstack_dashboard/urls.py ${HORIZON_HOME}/openstack_dashboard/;
ln -s $VAULT_HOME/dashboard/vault-theme/_styles.scss ${HORIZON_HOME}/openstack_dashboard/static/dashboard/css;
ln -s $VAULT_HOME/dashboard/vault-theme/vault.png ${HORIZON_HOME}/openstack_dashboard/static/dashboard/img;
ln -s $VAULT_HOME/dashboard/vault-theme/vault_logo.png ${HORIZON_HOME}/openstack_dashboard/static/dashboard/img;
 ```

4. Change the configuration variables in `$VAULT_HOME/dashboard/openstack_dashboard/dashboards/thrifty/conf.py`.

 Parameter Name | Description                       
 ------------ | ------------- 
 VAULT_DM_REST_URL | Specifies the Vault REST API URL
 OPENSTACK_USERNAME | The user name in OpenStack
 OPENSTACK_PASSWORD | The password of the user in OpenStack
 PROJECT_ID | The id of the project you choose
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

# TroubleShooting
## Log location
5.  (Optional) To ensure the query router run normally,  check log file in `log/qr.log` 