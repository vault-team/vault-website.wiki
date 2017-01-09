Tenants in the same tenant group are assigned to the same cluster, the rewrite rule is necessary to allow tenants use the parallel database exclusively.

Vault brings data isolation within the same tenant group. Tenants can create the schema or table with the
same name by applying the rewrite rule. With the tenant name provided in connection string, Vault rewrites
the SQL statement by adding the tenant id to the head of the table or schema name, for example, Vault rewrite the
original statement ”Create Schema s1” to ”Create Schema t1 s1”. With the assistance of the rewrite rule, different
tenants can have the feeling that the queries are really executed by a MPPDB independently due to the data isolation.