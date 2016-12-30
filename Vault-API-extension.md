API extensions is the standard way of introducing new functionality to the Vault project, it allows plugins to determine if they wish to support the functionality or not.

# Query router templates
 HTTP methods | URN | Description                       
 ------------ | ------------- | -------------  
 GET | /v1.0/queryrouter_uri | Get Query Router URI

## Request
 Name | In | Type | Description                       
 ------------ | ------------- | ------------- | -------------  
 Nil | Nil | Nil | Nil

## Response parameters
 Name | In | Type | Description
 ------------ | ------------- | ------------- | -------------  
 QUERY_ROUTER_URI | body| string | The URI of the query router

# Deployment master templates
 HTTP methods | URN | Description                       
 ------------ | ------------- | -------------  
 GET | /v1.0/replication_factor | Get replication factor

## Request
 Name | In | Type | Description                       
 ------------ | ------------- | ------------- | -------------  
 Nil | Nil | Nil | Nil

## Response parameters
 Name | In | Type | Description
 ------------ | ------------- | ------------- | -------------  
 REPLICATON_FACTOR | body| int | The replication factor of the cluster

HTTP methods | URN | Description                       
 ------------ | ------------- | -------------  
 GET | /v1.0/service_level_agreement | Get service level agreement

## Request
 Name | In | Type | Description                       
 ------------ | ------------- | ------------- | -------------  
 Nil | Nil | Nil | Nil

## Response parameters
 Name | In | Type | Description
 ------------ | ------------- | ------------- | -------------  
 SERVICE_LEVEL_AGREEMENT | body| int | The service level agreement of the cluster