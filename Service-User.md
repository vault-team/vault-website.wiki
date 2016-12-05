This guide documents OpenStack Kilo release.

# How can I use the Vault system?
## Service User Registration

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/register_ui.png" width="305" height="277">

Service user need to register their account before using the Vault service. 
 1. Host name or public IP address could be obtained from the cloud operator for accessing the dashboard. 
 2. Open a web browser 
 3. Enter the host name or IP address in the address bar to access the registration page.   `http://IP_ADDRESS/horizon/vault_register`
 4. Put your user name and password on the registration page and click Confirm.
  * Redirect you to the OpenStack dashboard page after registration.

## Log in to the dashboard
1. Host name or public IP address could be obtained from the cloud operator for accessing the dashboard. Your user name and password should be the credentials you given in registration page.
2. Open a web browser 
3. Enter the host name or IP address in the address bar to access the dashboard page.            
`http://IP_ADDRESS/horizon`
4. Put your user name and password on the login page and click Sign In
 * The visible tabs and functions in the dashboard depend on the access permission of the user you logged in.
    * If you are logged in as a service user, the Vault tab will be displayed.

# Services Usage
## Vault dashboard - Vault tab

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_dashboard.png" width="636" height="250">

From the Vault tab, you can view and manage the database within the Nova instances. From the Vault tab, you can access the following categories:
 * Parallel Database Application: View, create and delete Parallel databases
 * Users: View, create and delete users in Parallel database 

## Services
### Launch Parallel databases
Parallel database is a database running inside a cluster of instances. You can launch a parallel database using the trove images in the datastore.

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_mppdbs.png" width="345" height="308">

1. Log in to the dashboard.
2. Select the appropriate project from the drop down menu at the top left.
3. On the Vault tab, click the Parallel Database Application category.
The dashboard shows the Parallel Databases with its name, id, node quantity status and so on.
4. Click Request Parallel Database above the table.
5. In the Request Parallel Database dialog box, specify the following values:
   * Tenant Name
	Assign a name to the Tenant.
   * Node Quantity
	To launch a multiple node parallel database, enter a value to specify the node quantity. 
Flavor
	Specify the size of the parallel database to launch
6. Click Add. 
 * The parallel database starts to be created in the cloud.

### Manage Parallel Databases
1. Log in to the dashboard
2. Select the appropriate project from the drop down menu at the top left.
3. On the Vault tab, click Parallel Database Application category.
4. Select a parallel database
5. Click Delete Parallel Database button to delete the unnecessary parallel database in the cloud

### Create Database User

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_users.png" width="344" height="382">

1. Log in to the dashboard.
2. Select the appropriate project from the drop down menu at the top left.
3. On the Vault tab, click User category.
 * The dashboard shows the users with their id, name and tenant name.
4. Click Add User above the table.
5. In the Add User dialog box, specify the following values:
   * Tenant Name
	Decide the user to which of the tenant’s parallel databases 
   * User Name
	Assign a name to the user
   * Password
	Assign password to the user
   * Confirmed Password
	The Confirmed Password should be same as the password entered in the Password field.
6. Click Create User
    * The user is created in the specific parallel databases.

### Manage Database Users
1. Log in to the dashboard
2. Select the appropriate project from the drop down menu at the top left.
3. On the Vault tab, click Users category.
4. Select a user
5. Click Delete User button to delete the unnecessary user in the parallel database

# Query Routing
Every tenant group may has more than one parallel database in cluster. Query router routes the tenants’ query to the available MPPDB instance in order to balance the workload of the MPPDB instances.

## Query Execution
To decide which tables should the query executed in, users need to define the schema by setting search path.  
* Schema Usage
 * Default Schema:
If the user has no definition on setting search path, your query will be executed in the default schema by default which is a schema created accompanying  by the parallel database creation.

 * User-defined Schema:
You can create and set your own schema on search path by using `set search_path to SCHEMA`. The query will be executed under the schema you set from now on.

## JDBC Application Example

Vault provides JDBC Driver to open a database connection, execute SQL query and return the results from the JDBC Application.

According to the connection string provided in the JDBC application, Vault would route the request to the available MPPDB(s) for processing the query request.

Example 1: Use this template example when you need to create your own JDBC application interacting with Vault. 
 ```
import java.sql.*;
            
public class Example() {
  //JDBC driver name and database URL
  static final String JDBC_DRIVER = "vault.jdbc.driver.VaultDriver";
  static final String connectionString = "jdbc:vault://localhost:8080/db_srvr/1";
  				
  //Database credentials
  static final String USER = "username";
  static final String PASSWORD = "password";
			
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
 1. Registering JDBC Driver
The intalled driver must be registered with your program. One of the most commone method for registering driver is using forName() method. In our example, Class.forName() is used to register the Vault driver.

 2. Creating Connection Object

 <img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/connection_string.png" width="480" height="307">

 DriverManager.getConnection() method is used to create connection object, the connectionString can be found in  Dashboard (The Connection String section is located under Parallel Database Application in Vault Tab).


 3. Creating Statements                  
The statement object is used to implement simple SQL statements. The Connection object will be used to create a Statement object.


 4. Executing Queries                 
Several query execution method could be used from Statement object:
  * execute: returns true if the query return a ResultSet object. Statement.getResultSet is used to get the ResultSet objects returned from the query.
  * executeQuery: returns ResultSet object returned from the query.
  * executeUpdate: Returns an integer which is the records quantity affected by the query.