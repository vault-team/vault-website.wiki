Tenant MPPDBs in the same Tenant MPDPB group are assigned to the same cluster, so the rewrite rule is necessary to allow tenants use the parallel database exclusively.

Tenant MPPDBs in the same Tenant MPPDB group share the same parallel database. The schema provides a way for logically tables grouping so Tenant MPPDB of the tenant can manage tables within their own schema to protect from their data accessed by other tenants in the same tenant group.

Each Tenant MPPDB has their own default schema which is denoted by their Tenant MPPDB id, the default schema will be tm1_default if the Tenant MPPDB id is 1. Tenants can create schema by themselves if necessary to locally group their own tables. 

By applying the rewrite rule, tenants can use the parallel database exclusively that they can create the same schema name on the same parallel database. With the Tenant MPPDB id given in the connection string from the database user's JDBC application, Vault rewrites the SQL statement containing the schema name by appending the Tenant MPPDB id to the head of the schema name. 

In case, database user John with Tenant MPPDB id 1 and database user Mary with Tenant MPPDB id 5 are in the same Tenant MPPDB group. An example of the SQL statement containing the schema name received from the JDBC application, ”Create Schema s1”. Since the connection string is "jdbc:vault://127.0.0.1:8080/db_srvr/1", the SQL statement will be rewritten as ”Create Schema tm1_s1”. The same SQL statement ”Create Schema s1” will be rewritten as ”Create Schema tm5_s1”. From the point of view, the schema name will be s1, the actual schema name is tm1_s1. 

With the assistance of the rewrite rule, different tenants can have the feeling that their queries are really executed by a parallel database independently due to the data isolation. by sending "set search_path to s1" the actual action is "set search_path to tm1_s1"