# API guide
This section introduces a reference for the Vault API which describes common features available to OpenStack user with role 'vault' or 'admin' throughout all Vault APIs.

# General information
The Vault API is a RESTful web service that usually defines a uniform resource identifier (URI) to provide a set of HTTP methods. Service provider can use the existing resource or create a new resource to provide Vault services. There are 7 categories of those HTTP methods for supporting the Vault services.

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
  GET | /v1.0/tenants | Show the tenant list

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  username | body| string | The name of the OpenStack user
  enabled | body| boolean | The enabled status of the OpenStack user
  email | body| string | The email address of the OpenStack user
  name | body| string | The user name of the OpenStack user
  id | body| string | The id of the OpenStack user
 
 2.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenants/\<string:tenant_name\> | Get the information of a specific OpenStack user

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_name | path | string | The name of the OpenStack user

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  tenant_name | body| string | The name of the OpenStack user
  tenant_id | body| string | The id of the OpenStack user
  enabled | body| string | The enabled status of the OpenStack user
  email | body| string | The email of the OpenStack user
  name | body| string | The tenant name of the OpenStack user
 
# Tenant MPPDB templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs | Get the information of Tenant MPPDB

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  tenant_id | body| int | The id of the OpenStack user
  request_node_quantity | body| int | The node quantity requested by the OpenStack user
  tenant_mppdb_name | body| string | The name of the Tenant MPPDB
  tenant_mppdb_id | body| int | The id of the Tenant MPPDB
  flavor | body| string | The name of the flavor
  tenant_mppdb_group_id | body| int | The id of the Tenant MPPDB group
 2.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs_in_same_group/\<int:tenant_mppdb_group_id\> | Show Tenant MPPDB List in the same tenant mppdb group 

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_group_id | path | int | The id of the Tenant MPPDB group

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  tenant_id | body| int | The id of the OpenStack user
  request_node_quantity | body| int | The node quantity requested by the OpenStack user
  tenant_mppdb_name | body| string | The name of the Tenant MPPDB
  tenant_mppdb_id | body| int | The id of the Tenant MPPDB
  flavor | body| string | The name of the flavor
  tenant_mppdb_group_id | body| int | The id of the Tenant MPPDB group

 3.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs/\<int:tenant_mppdb_id\> | Get the information of a specific Tenant MPPDB

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_id | path | int | The id of the Tenant MPPDB

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  tenant_id | body| int | The id of the OpenStack user
 4.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbgroups | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  mppdb_list | body| list | The list of the parallel database instances belong to the Tenant MPPDB group
  group_size | body| int | The size of the Tenant MPPDB group
  formation_time | body| string | The formation time of the Tenant MPPDB group
  node_quantity | body| int | The node quantity of the parallel database instance
  flavor | body| string | The name of the flavor
  tenant_mppdb_members_list | body| list | The list of the Tenant MPPDB belong to the Tenant MPPDB group
  tenant_mppdb_group_id | body| int | The id of the Tenant MPPDB group

 5.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  DELETE | /v1.0/tenantmppdbs/<int:tenant_mppdb_id>/mppdb | Delete the specific Tenant MPPDB in all parallel database instances 

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_id | path | int | The id of the Tenant MPPDB

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil

 6.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs/<int:tenant_mppdb_id>/activities | Get the Tenant MPPDB Activity with the format

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_id | path | int | The id of the Tenant MPPDB

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_id | body | int | The id of the Tenant MPPDB
  value | body | float | The status of the Tenant MPPDB where 0 represents inactive and 1 represents active
  time | body | string | The timestamp of the activity

 7.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbgroups/<int:tenant_mppdb_group_id>/activities | Get the Tenant MPPDB Group Activity with the format

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_group_id | path | int | The id of the Tenant MPPDB group

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  time | body | int | The id of the Tenant MPPDB
  value | body | float | The status of the Tenant MPPDB where 0 represents inactive and 1 represents active
  tenant_mppdb_group_id | body | string | The timestamp of the activity

 8.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbgroups/<int:tenant_mppdb_group_id>/servicelevel | Get the Tenant MPPDB Group's Service Level 

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_group_id | path | int | The id of the Tenant MPPDB group

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  time | body | int | The id of the Tenant MPPDB
  value | body | float | The service level of the group
  tenant_mppdb_group_id | body | string | The timestamp of the activity

 9.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs/unconsolidated_tenantmppdb | Get the list of unconsolidated Tenant MPPDB

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  tenant_id | body | int | The id of the Tenant MPPDB
  requested_node_quantity | body | float | The service level of the group
  tenant_mppdb_name | body | string | The timestamp of the activity
  tenant_mppdb_id | body | string | The timestamp of the activity
  flavor | body | string | The timestamp of the activity
  tenant_mppdb_group_id | body | string | The timestamp of the activity

# MPPDB templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs/<string:tenant_id>/mppdb | Get Tenant MPPDB List

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_id | path | int | The id of the OpenStack user

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  tenant_id | body| int | The id of the OpenStack user
  request_node_quantity | body| int | The node quantity of the parallel database instance requested
  tenant_mppdb_name | body| int | The name of the Tenant MPPDB
  tenant_mppdb_id | body| int | The id of the Tenant MPPDB
  flavor | body| int | The name of the flavor
  tenant_mppdb_group_id | body| int | The id of the Tenant MPPDB group

 2.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  POST | /v1.0/mppdbs/\<int:tenant_mppdb_group_id\>/mppdb | Create parallel database instance

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  request_node_quantity | body| int | The node quantity requested by the OpenStack user
  tenant_mppdb_group_id | path| int | The id of the Tenant MPPDB group
  flavor | body| string | The name of the flavor
  tenant_mppdb_name | body| string | The name of the Tenant MPPDB

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil
  3.
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenantmppdbs/<int:tenant_mppdb_id> | Get the information of a specific Tenant MPPDB

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  tenant_mppdb_id | path | int | The id of the Tenant MPPDB

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  mppdb_ip | body | string | The ip address of the parallel database instance
  mppdb_password | body | string | The password of the parallel database instance
  mppdb_id | body | string | The id of the parallel database instance
  tenant_mppdb_group_id | body | int | The id of the Tenant MPPDB group