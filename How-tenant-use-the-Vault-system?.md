# Tenant registration and login
Tenant is necessary to register before using the Vault service. With the host name or public ip address obtained from service provider, the url `http://IP_ADDRESS/horizon/vault_register` allows tenant access the registration page.

Using the credentials given in registration page, the url `http://IP_ADDRESS/horizon` allows tenant access the dashboard.

# Vault dashboard - Vault tab

From the Vault tab, tenant can view and manage the parallel database instances. Tenant can access the following categories:
 * Parallel Database Application: View, create and delete parallel database instances
 * Users: View, create and delete users in parallel database 

# Launch parallel database instances

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_mppdbs.png" width="585" height="366">

Tenant can create parallel database instance by providing tenant name, node quantity and flavor. Then, the parallel database instance will start to be created in the cloud and the connection information will be returned.

# Manage parallel database instances

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_dashboard.png" width="605" height="316">

The basic attributes of the parallel database instances are shown in the table for tenant to manage them. With the information provided in the table, tenant is able to remove a specific parallel database instance from the cloud.

# Create database user

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_users.png" width="626" height="382">

Tenant can create and assign user to their parallel databases.

# Manage database users

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/user_list.png" width="656" height="342">

The basic attributes of the database users are shown in the table for tenant to manage them. With the information provided in the table, tenant is able to remove users from the parallel database.

# Query execution
## Schema usage
Database users have the option to define the schema by setting search path to decide which schema the query should be executed in.

* Default schema:
If the database user has no definition on setting search path, their query will be executed in the default schema by default. The default schema is created automatically accompanying by the parallel database instance creation.

* User-defined schema:
Database user can create and set their own schema on search path by the `set search_path to SCHEMA` statement. The upcoming queries will be executed under the schema specified by the database user from now on.

## JDBC application

Vault provides JDBC driver for database users to open a database connection, execute SQL query and return the results from the JDBC application.

 1. Registering JDBC driver
The installed driver must be registered with the program. One of the most commone method for registering driver is using forName() method. In our example, Class.forName() is used to register the Vault driver.

 2. Creating connection object

 <img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/connection_string.png" width="650" height="396">

 DriverManager.getConnection() method is used to create Connection object, the JDBC connection string can be found in dashboard as above.

 3. Creating statements                  
The statement object is used to implement simple SQL statements. The Connection object will be used to create a Statement object.

 4. Executing queries                 
Several query execution method could be used from Statement object:
  * execute: returns true if the query return a ResultSet object. Statement.getResultSet is used to get the ResultSet objects returned from the query.
  * executeQuery: returns ResultSet object returned from the query.
  * executeUpdate: returns an integer which is the records quantity affected by the query.