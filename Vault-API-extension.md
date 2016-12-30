API extensions is the standard way of introducing new functionality to the Vault project, it allows plugins to determine if they wish to support the functionality or not.

# Query router templates
 1.  
 ### Method description
 HTTP methods | URN | Description                       
 ------------ | ------------- | -------------  
 GET | /v1.0/queryrouter_uri | Get Query Router URI

 ### Request
 Name | In | Type | Description                       
 ------------ | ------------- | ------------- | -------------  
 Nil | Nil | Nil | Nil

 ### Response parameters
 Name | In | Type | Description
 ------------ | ------------- | ------------- | -------------  
 QUERY_ROUTER_URI | body| string | The URI of the query router

# Deployment master templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/replication_factor | Get replication factor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  Nil | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  REPLICATON_FACTOR | body| int | The replication factor of the cluster
 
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
  SERVICE_LEVEL_AGREEMENT | body| int | The service level agreement of the cluster

# Flavor templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/flavor/<string:flavor_name> | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on
 
# User templates
 1.  
  ### Method description
  HTTP methods | URN | Description                       
  ------------ | ------------- | -------------  
  GET | /v1.0/tenants/<string:tenant_id>/users | Get the information of flavor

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
  GET | /v1.0/tenants/<string:tenant_id>/users | Get the information of flavor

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
  GET | /v1.0/users/<int:user_id> | Get the information of flavor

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
  DELETE | /v1.0/users/<int:user_id> | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on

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
  GET | /v1.0/tenants/<string:tenant_name> | Get the information of flavor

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
  GET | /v1.0/tenantmppdbs_in_same_group/<int:tenant_mppdb_group_id> | Get the information of flavor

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
  GET | /v1.0/tenantmppdbs/<int:tenant_mppdb_id> | Get the information of flavor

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
  GET | /v1.0/tenantmppdbs/<string:tenant_id>/mppdb | Get the information of flavor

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
  GET | /v1.0/mppdbs/<int:tenant_mppdb_group_id>/mppdb | Get the information of flavor

  ### Request
  Name | In | Type | Description                       
  ------------ | ------------- | ------------- | -------------  
  flavor_name | Nil | Nil | Nil

  ### Response parameters
  Name | In | Type | Description
  ------------ | ------------- | ------------- | -------------  
  flavor_obj | body| Flavor Object | The information of the flavor object including disk, ram, vcpus and so on
 