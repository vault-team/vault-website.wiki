# Prerequisite
## OpenStack Kilo
Before installing Vault, a OpenStack cluster should be prepared. Vault is based on OpenStack **Kilo**. The openstack cluster should be installed with neutron. For the details of OpenStack installation, you can refer to the OpenStack official document. 
[http://docs.openstack.org/kilo/install-guide/install/apt/content/](http://docs.openstack.org/kilo/install-guide/install/apt/content/)

## OpenStack Trove Kilo
Vault depends on OpenStack Trove to create parallel database instances. The following link shows you how to install Trove in the existing OpenStack environment.
[http://docs.openstack.org/developer/trove/dev/manual_install.html]
(http://docs.openstack.org/developer/trove/dev/manual_install.html)

The parallel database instances launched with Vault require a Trove Vertica Image, therefore you should prepare a Trove Vertica Image before the parallel database instances creation. For the details of Trove Image creation, you can refer to the OpenStack official document.
[http://docs.openstack.org/developer/trove/dev/building_guest_images.html](http://docs.openstack.org/developer/trove/dev/building_guest_images.html)

Please ensure you are able to create a parallel database instances before using the parallel database a service.

## MySQL
Install MySQL / MariaDB with version >= 5.6

Populating the Time Zone Tables, you can refer to the MySQL official document.               
[https://dev.mysql.com/doc/refman/5.5/en/time-zone-support.html]
(https://dev.mysql.com/doc/refman/5.5/en/time-zone-support.html)

After populating the time zone tables, you should login as the root of the database and set the time zone of the database as: `mysql> SET time_zone = GMT;`

# Steps
## Download Vault Binary Package
Vault package can be download:
[https://github.com/polyu-vault/vault-website/raw/master/vault_latest.zip](https://github.com/polyu-vault/vault-website/raw/master/vault_latest.zip)
## Unpack the Binary Package
Unzip the Zip file. It will be extracted into a directory "vault". Put the directory into a convenient location. The rest of the instructions in the Wiki will refer to this location as **$VAULT_HOME**

## Load Vault database schema 
1. Import the database schema
```bash
$ mysql -u DB_USER_NAME -p DB_PASSWORD < $VAULT_HOME/query_router/vault_db_schema.sql`
```

## Configurate Query Router
Modify configurations in `$VAULT_HOME/query_router/conf/vault_query_router.conf`                          
Parameter Name | Description                       
------------ | -------------                            
BACKEND_DB_HOST| The IP address of the host                   



## Configurate Deployment Master
1. Download deployment master from:                        
[https://bitbucket.org/polyuthrifty/thrifty-deploymentmaster/overview]
(https://bitbucket.org/polyuthrifty/thrifty-deploymentmaster/overview)
2. Modify configurations in `conf/deployment_master.conf`
3. Start deployment master by `$ bin/daemon.sh start`

## Install Dashboard
1. Download dashboard code from:                   
2. Unzip the source code
3. Move all the files to …..
4. Change the configuration variables in file….
5. Execute command “# service apache reload”

## Start Vault
4.  Start query router by `$ bin/daemon.sh start`

# TroubleShooting
## Log location
5.  (Optional) To ensure the query router run normally,  check log file in `log/qr.log` 