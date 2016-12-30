API extensions is the standard way of introducing new functionality to the Vault project, it allows plugins to determine if they wish to support the functionality or not.

# Query router templates
 1.  
 ### Method description
 HTTP methods | URN | Description                       
 ------------ | ------------- | -------------  
 GET | /v1.0/queryrouter_uri | Show details for the query router in the OpenStack cluster

 ### Request
 Name | In | Type | Description                       
 ------------ | ------------- | ------------- | -------------  
 Nil | Nil | Nil | Nil

 ### Response parameters
 Name | In | Type | Description
 ------------ | ------------- | ------------- | -------------  
 Nil | body| string | The URI of the query router in the OpenStack cluster

# Deployment master templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/replication_factor | Show details for the deployment master in the OpenStack cluster

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  Nil | body| int | The replication factor of the cluster
 
 2.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/service_level_agreement | Get service level agreement

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  Nil | body| float | The service level agreement determined by the service provider

# Flavor templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/flavor/\<string:flavor_name\> | Get the information of flavor

  ### Request
  Name | In | Type | Description 
  ------------ | ------------- | ------------- | -------------                     
  flavor_name | path | string | The name of the flavor

  ### Response parameters
  Name | In | Type | Description 
  ------------ | ------------- | ------------- | -------------  
  vcpus | body | int | Show the number of virtual CPU
  disk | body | int | Show the volume of the disk
  ephemeral | body | int | Show the volume of the ephemeral disk
  ram | body | int | Show the volume of the ram
  swap | body | int | Show the volume of swap disk

# User templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenants/\<string:tenant_id\>/users | Get the information of users

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_id | path | int | The id of tenant

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_id | body| int | The Tenant MPPDB id of the database user
  user_id | body| int | The id of the database user in Vault
  user_name | body| string | The name of the database user in Vault

 
 2.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  POST | /v1.0/tenants/\<string:tenant_id\>/users | Create the database user in the specified parallel database instance

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_id | path | int | The tenant id of the database user
  tenant_mppdb_id | body | int | The Tenant MPPDB id of the database user
  user_name | body | string | The name of the database user
  password | body | string | The password of the database user

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  user_name | body| string | The name of the database user
  user_role | body| string | The role of the database user
  password | body| string | The password of the database user
  tenant_mppdb_id | body| int | The Tenant MPPDB id of the database user
 
 3.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/users/\<int:user_id\> | Get the information of user

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  user_id | path | string | The id of the database user

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_id | body| int | The Tenant MPPDB id of the database user
  user_id | body| int | The user id of the database user
  user_name | body| string | The name of the database user
 
 4.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  DELETE | /v1.0/users/\<int:user_id\> | Delete the database user from the specified parallel database

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  user_id | path | string | The id of the database user

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil

# Tenant templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenants | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on
 
 2.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenants/\<string:tenant_name\> | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on
 
# Tenant MPPDB templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on
 
 2.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs_in_same_group/\<int:tenant_mppdb_group_id\> | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on
 3.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs/\<int:tenant_mppdb_id\> | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on 
 4.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbgroups | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on

# MPPDB templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs/\<string:tenant_id\>/mppdb | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on
  2.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/mppdbs/\<int:tenant_mppdb_group_id\>/mppdb | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on
 