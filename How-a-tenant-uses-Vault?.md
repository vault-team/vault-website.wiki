# Tenant registration and login
A tenant is necessary to register a new account of Vault before using Vault services. With the host name or public IP address obtained from the service provider, the url `http://IP_ADDRESS/horizon/vault_register` allows tenants access the registration page to register a new account of Vault.

The url `http://IP_ADDRESS/horizon` allows tenants access the Dashboard by using the credentials given in the registration page.

# Vault Dashboard - Vault tab

From the Vault tab, tenants can view and manage the parallel database instances. Tenants can access the following categories:
 * Parallel Database Application: View, create and delete the parallel database instances
 * Users: View, create and delete the database users in the parallel database 

# Launch parallel database instances

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_mppdbs.png" width="585" height="366">

Tenants create parallel database instance by providing their tenant name, node quantity and flavor. Then, the parallel database instance will start to be created in the OpenStack cloud and the connection information will be returned.

# Manage parallel database instances

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_dashboard.png" width="605" height="316">

The basic attributes of the parallel database instance are shown in the table for tenants to manage them. With the information provided in the table, tenants are able to remove a specific parallel database instance from the OpenStack cloud.

# Create database user

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_users.png" width="626" height="382">

Tenants can create and assign database user to their parallel databases.

# Manage database users

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/user_list.png" width="656" height="342">

The basic attributes of the database users are shown in the table for tenants to manage them. With the information provided in the table, tenants are able to remove users from the parallel database.

# Query execution
## Setting search paths for parallel database
The search path is a list of schemas where Vertica looks for tables in schemas to which the database user has access privileges. For example, the search path is Schema1 and Schema2, Vertica first searches the Schema1 for the table. If it does not find the table in Schema1, then it searches Schema2. Database users can set search path to decide which schemas should be searched for the table for executing the query.

* Default schema:
Tenants create the parallel database instance accompanying the default schema for each tenant. If a database user has no definition on setting search path, their query will be executed in the default schema belonging to the database user.

* User-defined schema:
A database user can create and set their own schema on the search path by the `set search_path to SCHEMA` statement. The upcoming queries will be executed under the schema specified by the database user from now on.

## JDBC application

Vault provides a JDBC driver for database users to open a database connection, execute SQL query and return the results from the parallel database.

 ```
import java.sql.*;
            
public class Example() {
  //JDBC driver name and database URL
  static final String JDBC_DRIVER = "vault.jdbc.driver.VaultDriver";
  static final String connectionString = "jdbc:vault://127.0.0.1:8080/db_srvr/1";
  				
  //Database credentials
  static final String USER = "john";
  static final String PASSWORD = "john123";
			
  public static void main(String[] args){
  Connection conn = null;
  Statement stmt = null;
  try{
    //Register JDBC driver.
   	Class.forName(JDBC_DRIVER);
   	 					
   	//Open a connection
    System.out.println("Connecting to database...");
    conn = DriverManager.getConnection(connectionString, USER, PASSWORD);
      					
    //Execute a query
    System.out.println("Creating statement...");
    stmt = conn.createStatement();
    stmt.executeUpdate("CREATE TABLE Market(Date Date, Name varchar(64), PTID integer)");
    stmt.execute("COPY Market From LOCAL '/Users/Vault/sample.txt' DELIMITER '\t'");
    ResultSet rs = stmt.executeQuery("Select * FROM Market");
    stmt.executeUpdate("DROP TABLE Market");					
    } catch(SQLException se){
      //Handle errors for JDBC
      se.printStackTrace();
   	}catch(Exception e){
      //Handle errors for Class.forName
      e.printStackTrace();
   	}finally{
      //finally block used to close resources
      try{
        if(stmt!=null)
          stmt.close();
      	}catch(SQLException se2){
      	}// nothing we can do
      	try{
         if(conn!=null)
           conn.close();
      	}catch(SQLException se){
           se.printStackTrace();
      }//end finally try
    }//end try
  }//end main
}//end Example
 ```