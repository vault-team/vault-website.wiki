# Download 
# Prerequisite
## OpenStack Kilo
Before installing Vault, a OpenStack cluster should be prepared. Vault is based on OpenStack **Kilo**. The openstack cluster should be installed with neutron. For the details of OpenStack installation, you can refer to the OpenStack official document. 
[http://docs.openstack.org/kilo/install-guide/install/apt/content/](http://docs.openstack.org/kilo/install-guide/install/apt/content/)

## OpenStack Trove Kilo
Vault depends on OpenStack Trove to create parallel database instances. The parallel database instances launched with Vault require a Trove Vertica Image, therefore you should prepare a Trove Vertica Image before the parallel database instances creation. For the details of Trove Image creation, you can refer to the OpenStack official document.
[http://docs.openstack.org/developer/trove/dev/building_guest_images.html](http://docs.openstack.org/developer/trove/dev/building_guest_images.html)

Please ensure you are able to create a parallel database instances before using the parallel database a service.

## MySQL
Install MySQL / MariaDB with version >= 5.6

# Steps
## Download Vault Binary Package
Vault package can be download:
[https://github.com/polyu-vault/vault-website/raw/master/vault_latest.zip](https://github.com/polyu-vault/vault-website/raw/master/vault_latest.zip)
## Unpack the Binary Package
Unzip the Zip file. It will be extracted into a directory "vault". Put the directory into a convenient location. The rest of the instructions in the Wiki will refer to this location as **$VAULT_HOME**


## Load Vault database schema 
1. Create a user for the backend database and grant user permission for the database use
2. Upload the SQL schema file, the schema file can be download from:
3. Create the thrifty database
   `create database thrifty;`
4. Gra1. nt the database permission
5. Import the database schema
   `mysql -u USER_NAME -p DB_PASSWORD < SQL_SCHEMA_FILE`

## Install Query Router
1.  Download query router binary distribution:                                                            
[https://drive.google.com/open?id=0B4GMkoHWUAU8TEhQZXJsOHpkclk]
(https://drive.google.com/open?id=0B4GMkoHWUAU8TEhQZXJsOHpkclk)
2.  Unzip the source code
3.  Modify configurations in `conf/vault_query_router.conf`                          
Parameter Name | Description                       
------------ | -------------                            
BACKEND_DB_HOST| The IP address of the host                   

4.  Start query router by `bin/daemon.sh start`
5.  (Optional) To ensure the query router run normally,  check log file in `log/qr.log` 

## Install Deployment Master
1. Download deployment master from:                        
[https://bitbucket.org/polyuthrifty/thrifty-deploymentmaster/overview]
(https://bitbucket.org/polyuthrifty/thrifty-deploymentmaster/overview)
2. Modify configurations in `conf/deployment_master.conf`
3. Start deployment master by `bin/daemon.sh start`

## Install Dashboard
1. Download dashboard code from:                   
2. Unzip the source code
3. Move all the files to …..
4. Change the configuration variables in file….
5. Execute command “service apache reload”