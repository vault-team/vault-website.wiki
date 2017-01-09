Tenants in the same tenant group are assigned to the same cluster, the rewrite rule is necessary to allow tenants use the parallel database exclusively.

Tenants in the same tenant group share the same parallel database. The schema provides a way for logically tables grouping so tenants can create tables within their own schema to protect from their data accessed by other tenants in the same tenant group.

Each tenant has their own default schema which is denoted by their Tenant MPPDB id, the default schema will be tm1_default if the Tenant MPPDB id is 1. Tenants can create schema by themselves if necessary to locally group their own tables. 

By applying the rewrite rule, tenants can use the parallel database exclusively that they can create the same schema name on the same parallel database. With the Tenant MPPDB id given in the connection string from the database user's JDBC application, Vault rewrites the SQL statement containing the schema name by appending the Tenant MPPDB id to the head of the schema name. An example of the SQL statement containing the schema name received from the JDBC application, ”Create Schema s1”. Since the connection string is "jdbc:vault://127.0.0.1:8080/db_srvr/1", the SQL statement will be rewritten as ”Create Schema tm1_s1”. The 



 With the assistance of the rewrite rule, different
tenants can have the feeling that the queries are really executed by a MPPDB independently due to the data isolation. by sending "set search_path to s1" the actual action is "set search_path to tm1_s1"