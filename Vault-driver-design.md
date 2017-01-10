Two-phase JDBC connection is built in Query Router for SQL statements queried from the database user's JDBC application to the available parallel database instance(s). 

Vault driver (vault-driver) is one of the component in Query Router located at "query-router/jdbc-driver" which is a JDBC driver implementation to allow the interaction between the Query Router and the database user's JDBC application. 

After the entry-level JDBC connection is built by the Vault driver, the connection manager (vault-connmanager) in Query Router registers with the Vertica JDBC driver to allow the interaction with the Vertica database server in the parallel database instance. For the traditional purpose, the Vertica JDBC driver enables opening database connection and interacting with the parallel database by sending SQL statements and then receiving results.

# Vault driver structure
## Using the Vault driver manager class
 * Entry point - src/main/java/vault/jdbc/driver/VaultDriver.java
 * The method DriverManager.connect() establishes a database connection
 * The prefix of the connection string is checked, only the prefix "jdbc:vault://" of the connection string will be used for the further connection request
 * The method returns a Connection object which represents a connection connected to the Vertica database

## Using the Vault connection
 * Entry point - src/main/java/vault/jdbc/driver/VaultConnection.java
 * The method Connection.createStatement() returns a Statement object which is obtained from the Connection object 

## Using the Vault statement
 * Entry point - src/main/java/vault/jdbc/driver/VaultStatement.java
 * To execute a SQL statement and return the results as it produces using the Statement object
 * execute: returns true if the query return a ResultSet object. Statement.getResultSet is used to get the ResultSet objects returned from the query
 * executeQuery: returns ResultSet object returned from the query
 * executeUpdate: returns an integer which is the records quantity affected by the query

## Using the Vault resultset
 * Entry point - src/main/java/vault/jdbc/driver/VaultResultSet.java
 * ResultSet object can be created through the Statement object
 * A table of data representing a database result set
 * The value in each column could be retrieved using the getter method of the appropriate type, for example, retrieving the integer value in the column, the getInt method should be used to get the value
 
## Using the Vault resultset metadata
 * Entry point - src/main/java/vault/jdbc/driver/VaultResultSetMetaData.java
 * ResultSetMetaData object can be used to get information about the types and properties of the columns in a ResultSet object
 * The metadata of the ResultSet object could be retrieved using the getter method of the appropriate type, for example, retrieving the number of columns in the ResultSet object, the getColumnCount() method should be used to get the value of the number of columns

# Query execution workflow
 1. Registering JDBC driver  
The installed driver must be registered with the program. One of the most common method for registering driver is using forName() method. In our example, Class.forName("vault.jdbc.driver.VaultDriver") is used to register the Vault driver.

 2. Creating connection  
 DriverManager.getConnection(String connectionString, String user, String password) method is used to create Connection object. The JDBC connection string can be found in Dashboard where the connection string has a format "jdbc:vault://hostname:port/databaseName/tenantId" 

 3. Creating statements                  
The Statement object is used to implement simple SQL statements. The Connection object will be used to create a Statement object.

 4. Executing queries                 
Several query execution method could be used from Statement object:
  * execute: returns true if the query return a ResultSet object. Statement.getResultSet is used to get the ResultSet objects returned from the query.
  * executeQuery: returns ResultSet object returned from the query.
  * executeUpdate: returns an integer which is the records quantity affected by the query.