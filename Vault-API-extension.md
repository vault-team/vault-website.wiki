API extensions is the standard way of introducing new functionality to the Vault project, it allows plugins to determine if they wish to support the functionality or not.

# Query router templates
HTTP methods | URN | Description                       
------------ | ------------- | -------------  
GET | /v1.0/queryrouter_uri | Get Query Router URI

Normal response codes: 200

## Request
Name | In | Type | Description                       
------------ | ------------- | -------------  
Nil | Nil | Nil | Nil

## Response parameters
Name | In | Type | Description
------------ | ------------- | -------------
QUERY_ROUTER_URI | body| string | The URI of the query router