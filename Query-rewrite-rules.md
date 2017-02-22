As Vault adopts the shared-process approach for the purpose of sharing of database installation and operation among tenants. PDB-Tenants who are assigned to the same group share the parallel database. Database schema (logically tables grouping in a database) isolates data storage logically on a per PDB-Tenant basis in the shared parallel database that protects from a PDB-Tenant's data accessed by other PDB-Tenants. Each PDB-Tenants has their own schema(s) which is denoted by the SchemaName. The SchemaName is composed of two parts, the id of PDB-Tenant and the name of the schema. The id of PDB-Tenant in the SchemaName is used to avoid the repetition of the schema name within the shared parallel database. The rewrite rules transform a SQL query in terms of the SchemaName to direct a query to the target table(s).

# Rewrite rules
A query undergoes several checks to determine whether it is a candidate for query rewrite. If the query fails any of the checks, then no rewrite rules will be applied to the query. If not, the rewrite rules transform the SQL statement containing the schema name by appending the id of PDB-Tenant to the head of the schema name in the SQL statement.

# SQL statement rewritten implementation
## Default schema
Each PDB-Tenant has a default schema obtained accompanying by the parallel database instance creation. The default schema is used to be the first priority for searching tables if no schema is specified by the database user.

## Self-defined schema
Tenants can also create schemas in parallel database if they need to group tables into several partitions logically. In case, a database user John with PDB-Tenant id 2897634876 and a database user Mary with PDB-Tenant id 9087656787 share the same parallel database. By applying the rewrite rules, the SQL statement ”Create Schema authorization” is transformed. For database user John, the SQL statement will be rewritten as ”Create Schema pt2897634876_ authorization”. For database user Mary, the SQL statement will be rewritten as ”Create Schema pt9087656787_ authorization”. Therefore, the id of PDB-Tenant in the SchemaName can avoid the repetition of the schema name within the parallel database.

With the assistance of the rewrite rules, different PDB-Tenants of tenants can have the feeling that their queries are really executed by a parallel database independently due to the data isolation.