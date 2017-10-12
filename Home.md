Welcome to the java wiki!

JDBC  
 
Psuedo Code 
 
Import the package ( java.sql.* ) 
Driver 
Load the Driver 
Which Driver should one choose – Depends on which SQL database 
Driver for mysql - com.mysql.jdbc.driver 
From where / which location should one download ?? 
Download the library (JAR file) from internet  
Mysql.connector would be the JAR file that needs to be downloaded and added 
NetBeans will have the above library inbuilt – so we just have to import this library in the Java Project 
Eclipse does not have this inbuild and hence we need to download this from internet and import it in the Java project 
Register the Driver 
Driver can be registered in the java code using a standard inbuilt method 
Standard method utilized for this is – forName() 
Syntax -  <className>.forName("com.mysql.jdbc.driver); 
Establish the connection 
Instantiate the interface/object called "Connection" 
Create the statement 
There are 3 types of SQL statement 
Statement 
Execute the query 
PreparedStatement 
Query whch is predefined 
CallableStatement 
Execute a PL/SQL like a Stored Procedure 
Execute the Query 
Process the results/response 
Close the connection 
Get the object of the statement and close the same 
Get the object of the connection and close the same  
 
 
Code -  
 
Import java.sql.*; 
 
main(); 
{ 
           // forName belongs to a method called "Class" 
Class.forName("com.mysql.jdbc.Driver"); 
 
// Create the connection 
// con - is the object name 
// Connection is a Interface. It cannot be instantiated directly. We need to utilize // a object/method(getConnection) contained in a Class(DriverManager) provided within Interface (Connection) 
Connection con = DriverManager.getConnection("URL","UserName","Password"); 
 
// Create Object of the statement 
// Statement is a interface.  
Statement st = con.createStatement(); 
 
//execute the query 
// ResultSet is a Interface which can be utilized to hold the output of the query 
ResultSet rs = St.executeQuery("SELECT * FROM student"); 
 
// Using ResultSet inbuilt method called next, getInt, getString Functions we can traverse and  
// navigate through the results  
while(rs.next())  
{ 
  System.Out.Println(rs.getInt(1) + " " + rs.getString(2)); 
} 
 
//Close the statement Object 
St.Close(); 
 
//Close the Connection Object 
con.Close(); 
} 