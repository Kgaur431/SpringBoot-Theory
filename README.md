# <center><u> JDBC </u>:</center> 

**JDBC stands for *Java Database Connectivity* .**

As we know that to store the data we use any database and to interact with database we use any RDBMS to interact with data , So java application and java code can not interact directly with RDBMS  and database so we use JDBC because thw way of write the code in each are different so here we use a software "Driver" . And the job of this driver software is to actually mak sure that the java code is able to interact with RDBMS and RDBMS is able to interact with java , so here we are connecting java with database so this process is called "**Java Database Connectivity**" .

![JDBC.png](images/JDBC.png)

*  **In other words :**

   * JDBC (Java Database Connectivity) is a Java API (Application Programming Interface) that allows Java applications to connect and interact with databases.

   * It provides methods to query, insert, update, and delete data.

   * JDBC acts as a bridge between a Java program and a database (like MySQL, Oracle, PostgreSQL, etc.).

 ### **Why Do We Use JDBC?**

   * TO connect Java program with database (like MySQL, Oracle, PostgreSQL).

   * To run SQL commands from Java (insert, update, delete, select).

   * To get results back into Java.

   * Without JDBC, Java programs can’t communicate with databases.

###  Steps to connecting Java with MySQL using JDBC :

Before connecting java with mysql we need some prerequisite tools which are following, and we can download them and also connect java and mysql using these steps :

* step 1. First we must install these prerequisite Tools which are as follows:
    * MySQL Database :Needed to store data.
         Download link of MySQL Server : https://dev.mysql.com/downloads/mysql/

    * MySQL JDBC Driver (Connector/J): A file that helps Java talk with MySQL.
         Download link of MySQL Connector/J : https://dev.mysql.com/downloads/connector/j/
  
  

* step 2. Open MySQL Workbench or Command Line and create Database.


* step 3. Create Java Project and Add JDBC Driver

   * Open your IDE (Eclipse / IntelliJ).

   * Create a New Java Project.

     * Add the downloaded JDBC Connector JAR file to our project:
          
         Right click on Project → Build Path → Add External JARs → select mysql-connector-java.jar


* Step 4. Write Java Code to Connect with MySQL

   * To write this java code  we follow this steps :
      * 1: Load the driver.
      * 2: Establish connection to Database.
      * 3: Create a SQL Statement.
      * 4: Execute the SQL Statement.
      * 5: Process the Result.

**1. Load the driver:**
     Here the driver is a class and if we want to load any class explicitly then we have a class "Class" which have a method "forName()" and in this forName() we pass tha Package name which we want to pick,for example our package is *"com.mysql.cj.jdbc.Driver"* so we will this driver like this way :
   
   ```java
        Class.forName("com.mysql.cj.jdbc.Driver");
   ```
   This is a compulsory step not mandatory but for developers it is mandatory because if server is not loaded then application not start so developers never can't take risk so line of help to load .

**2. Establish Connection to Database:**
     To establish the connection we need a class is "DriverManager" and a method getConnection(), for the connection need some information which are *url ,username ,password* of the database and we pass the information is the method **getConnection(url,username,password)**.
     Before this if we not created any database then first we have to create database using MYSQL WorkBench/MYSQL Command Line. 
   ```java
    Connection con = DriverManager.getConnection(url,username,password);
   ```
  Here the "Connection" is reference type and the "con" is object , and the url is always be in this formate like "api:vendor://ip-address:port num/db_name" and here api will be JDBC and vendor will be mysql ,if we are using another system then  ip address will be our system ip address and if we are using  same system then we can use "localhost", port address will be our mysql port address like 3306 and after this we will put the database name as db_name.


**3.  ** Create a SQL Statement:**
       To store the sql queries and statements we create a memory type of interface "Statement" and use createStatement() method.
   ````java
   Statement statement = con.createStatement();
   ````

**4. Execute Query:**
      we execute the query with executeQuery() method and pass a query as argument and this return a result so we will store in ResultSet type of reference.
   
   ````java
   Result res= statement.executeQuery(/* query*/);
   ````
          
**5. Process the result:**
     For process we use next() method will check the next row is available in resultset or not if yes then it returns true otherwise false , and here we have different methods by which we can retrieve  the columns.
     and use loop to iterate this set of code to check the next row until this method not return false.
  
  ````java
    while(res.next())
    {
        System.out.println(res.getInt("id")+","+
        res.getString("name")+","+
        res.getString("email")+","+
        res.getString("dept")+","+
        res.getInt("salary"));
        }
  ````



these all above code of jdbc steps will be like this type :

  ````java
   import java.sql.*;

  public class JDBCExample {

       public static Connection connection = null;
       public static Statement statement = null;
       public static ResultSet result = null;
      
       public static void main(String[] args) {
          String url = "jdbc:mysql://localhost:3306/yourDB"; //  DB
          String username = "root";
          String password = "root";

        

        try {
            // Load Driver
            Class.forName("com.mysql.cj.jdbc.Driver");

            // Create Connection
            connection = DriverManager.getConnection(url, username, password);

            // Create Statement
            statement = connection.createStatement();

            // Execute Query
            result = statement.executeQuery("SELECT * FROM employee");

            // Process ResultSet
            while (result.next()) {
                System.out.println(
                        result.getInt("id") + ", " +
                                result.getString("name") + ", " +
                                result.getString("email") + ", " +
                                result.getString("dept") + ", " +
                                result.getInt("salary")
                );
            }
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } finally {
            // Close resources in reverse order of opening
            try {
                if (result != null) result.close();
                if (statement != null) statement.close();
                if (connection != null) connection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
 ````
1.  **Why try block?**

     * In JDBC, most operations (loading driver, making connection, executing queries) are risky because they depend on external resources (MySQL server, network, database, etc.).

     * Java forces us to handle these risky situations with try-catch because they can throw checked exceptions (like SQLException, ClassNotFoundException).

     * The try block contains the code that might throw exceptions.

2.   **Why catch block?**

     * If something goes wrong in the try block, control is transferred to catch.

     * It catches the exception and allows us to handle it gracefully (e.g., show an error message instead of crashing the program).

     * Example: If the database is not running, you’ll get an exception — without catch, the program will crash.

3. **Why finally block?**

     * Some resources (database connections, statements, result sets) are not released automatically.

     * If you don’t close them, they can cause memory leaks or too many open connections.

     * The finally block always executes, whether there is an exception or not, so it’s the perfect place to close resources safely.


4.  **Types of Errors and Exceptions in JDBC**
 **Common Exceptions**

* ClassNotFoundException

    * When Class.forName("com.mysql.cj.jdbc.Driver") fails.

    * Example: MySQL JDBC driver JAR is missing in your classpath.

* SQLException (most common in JDBC)

    * Covers all SQL/database-related problems.

    * Examples:

      * Database server not running.

      * Wrong database URL (jdbc:mysql://...).

      * Invalid username/password.

      * Table or column doesn’t exist.

      * SQL syntax error in query (SELECT * FORM employee → typo).

      * Constraint violations (e.g., inserting duplicate primary key).

      * Connection timeout.

      * NullPointerException

If we try to use a ResultSet, Statement, or Connection that was never initialized (e.g., connection failed, but we still call con.createStatement()).



![sql method.png](images/sql%20method.png)

* **executeQuery(SQL)** :Used for SELECT statements.
  It retrieves data from the database and returns a ResultSet (like a table of results).

* **executeUpdate(SQL)** :  Used for INSERT, UPDATE, or DELETE statements.
  It changes the data in the database and returns the number of rows affected.



### Write programme  to  insert the data into database:

````java
   import java.sql.*;

  public class JDBCExample {
      
       public static Connection connection;
       public static Statement statement;
       public static ResultSet result ;
      
       public static void main(String[] args) {
          String url = "jdbc:mysql://localhost:3306/yourDB"; // DB
          String username = "root";
          String password = "root"
          String query = "Insert into `employee`"
                    + "(`id`,`name`,`email`,`dept`,`salary`) " "values " 
                    + (1,'badal','badal@gmail.com','computer',45000),
                    + (2, 'arpit', 'arpit@gmail.com', 'computer', 55000),
                    + (3, 'neha', 'neha@gmail.com', 'hr', 40000),
                    + (4, 'rahul', 'rahul@gmail.com', 'finance', 60000),
                    + (5, 'priya', 'priya@gmail.com', 'hr', 48000)";
                  
          try {
              Class.forName("com.mysql.cj.jdbc.Driver");
              connection = DriverManager.getConnection(url, username, password);
            
              statement = connection.createStatement();
            
              int i = statement.executeUpdate(query); 
              System.out.println(i);
              
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } 
          finally {
            
            try {
                if (result != null) result.close();
                if (statement != null) statement.close();
                if (connection != null) connection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
````
If we try to insert the same data then exception will occur related to duplicate data. 

### Write programme  to update the salary of the employee by 5000 who belongs to computer department.

````java
   import java.sql.*;

  public class JDBCExample {
      
       public static Connection connection;
       public static Statement statement;
       public static ResultSet result ;
      
       public static void main(String[] args) {
           String url = "jdbc:mysql://localhost:3306/yourDB"; // DB
           String username = "root";
           String password = "root"
           String query = "UPDATE `employee`" +
                   " SET `salary`=`salary`+5000" +
                   " Where `dept`='computer'";

           try {
               Class.forName("com.mysql.cj.jdbc.Driver");
               connection = DriverManager.getConnection(url, username, password);

               statement = connection.createStatement();

               int i = statement.executeUpdate(query);
               System.out.println(i);

           } catch (ClassNotFoundException e) {
               e.printStackTrace();
           } catch (SQLException e) {
               e.printStackTrace();
           } finally {

               try {
                   if (result != null) result.close();
                   if (statement != null) statement.close();
                   if (connection != null) connection.close();
               } catch (SQLException e) {
                   e.printStackTrace();
               }
           }
       }
````

### Write a program to delete a row of the employee who belongs to computer department.

````java
   import java.sql.*;

  public class JDBCExample {
      
       public static Connection connection;
       public static Statement statement;
       public static ResultSet result ;
      
       public static void main(String[] args) {
          String url = "jdbc:mysql://localhost:3306/yourDB"; // DB
          String username = "root";
          String password = "root"
          String query = DELETE from `employee` where  `dept`='computer';        
                  
          try {
              Class.forName("com.mysql.cj.jdbc.Driver");
              connection = DriverManager.getConnection(url, username, password);
            
              statement = connection.createStatement();
            
              int i = statement.executeUpdate(query); 
              System.out.println(i);
              
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } 
          finally {
            
            try {
                if (result != null) result.close();
                if (statement != null) statement.close();
                if (connection != null) connnection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
````

 
### Note : 
* Whenever we wrote complete query then we will call method "createStatement()".
* When it is incomplete then we will call method "prepareStatement()" and if it is incomplete we set  value using set methods  , and if the value is String type then we will use setString() method and if value is of integer type then use setInt() and different set methods  and pass the value as argument in these set methods.

### program to print any department details.

````java
import java.sql.*;
import java.util.Scanner;

public class JDBCExample {

    public static Connection connection;
    public static ResultSet result;
    public static prepareStatement pstmt;

    private final static Scanner scan = new Scanner(System.in);  //object for user input to set value.

    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB"; // DB
        String username = "root";
        String password = "root"
        String query = "SELECT * from `employee` where `dept`=?"; //  here ? is a placeholder.

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            connection = DriverManager.getConnection(url, username, password);

            pstmt = connection.prepareStatement(query);
            System.out.println("Enter the department: ")
            pstmt.setString(1, scan.next()); // first paremeter is placeholder number and secnd is value either run time like(scan.next()) and compiler time like ("computer").
            result = pstmt.executeQuery();
            
            while (result.next()) {
                System.out.println(
                        res.getInt("id") + ", " +
                                result.getString("name") + ", " +
                                result.getString("email") + ", " +
                                result.getString("dept") + ", " +
                                result.getInt("salary")
                );
            }

        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } finally {

            try {
                if (result != null) result.close();
                if (pstmt != null) pstmt.close();
                if (connection != null) connection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }
     
    output:  Enter the department : 
             computer
             1,'badal','badal@gmail.com','computer',45000
             2,'arpit','arpit@gmail.com','computer',55000
````



### program to update any department's employee salary ?


````java
import java.sql.*;
import java.util.Scanner;

public class JDBCExample {

    public static Connection connection;
    public static ResultSet result;
    public static prepareStatement pstmt;

    private final static Scanner scan = new Scanner(System.in);  //object for user input to set value.

    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB"; // DB
        String username = "root";
        String password = "root"
        String query = "UPDATE `employee` SET `salary` =`salary`+? where `dept`=?"; //  here ? is a placeholder.

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            connection = DriverManager.getConnection(url, username, password);

            System.out.println("----- BEFORE UPDATE -----");
            showTable();
            
            pstmt = connection.prepareStatement(query);
            
            System.out.println("Enter the department: ")
            String department =scan.next();

            System.out.println("Enter the hike value: ")
            int inc = scan.nextInt();        
            
            pstmt.setInt(1,inc);
            pstmt.setString(2,department);
            
            int i= pstmt.executeUpdate();
            system.out.print(i+"rows updated");

            System.out.println("----- AFTER UPDATE -----");
            showTable();

        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } finally {

            try {
                if (result != null) result.close();
                if (pstmt != null) pstmt.close();
                if (connection != null) connection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }


    public static void showTable() throws SQLException {
        String selectQuery = "SELECT * FROM employee";
        Statement statement = connection.createStatement();
        result = statement.executeQuery(selectQuery);

        while (result.next()) {
            System.out.println(
                    result.getInt("id") + ", " +
                            result.getString("name") + ", " +
                            result.getString("email") + ", " +
                            result.getString("dept") + ", " +
                            result.getInt("salary")
            );
        }
        statement.close();
    }
}    
    output: Enter the department: computer
            Enter the hike value: 5000

        ----- BEFORE UPDATE -----
        1, badal, badal@gmail.com, computer, 45000
        2, arpit, arpit@gmail.com, computer, 55000
        3, neha, neha@gmail.com, hr, 40000
        4, rahul, rahul@gmail.com, finance, 60000
        5, priya, priya@gmail.com, hr, 48000

        2 rows updated.

        ----- AFTER UPDATE -----
        1, badal, badal@gmail.com, computer, 50000
        2, arpit, arpit@gmail.com, computer, 60000
        3, neha, neha@gmail.com, hr, 40000
        4, rahul, rahul@gmail.com, finance, 60000
        5, priya, priya@gmail.com, hr, 48000 
````

### Write a program to insert any values in employee table all fields ?

````java
import java.sql.*;
import java.util.Scanner;

public class JDBCExample {

    public static Connection connection;
    public static ResultSet result;
    public static prepareStatement pstmt;

    private final static Scanner scan = new Scanner(System.in);  //object for user input to set value.

    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB"; // DB
        String username = "root";
        String password = "root"
        String query = "INSERT into `employee` (`id`,`name`,`email`,`dept`,`salary`) value(?,?,?,?,?)"; //  here ? is a placeholder.

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            connection = DriverManager.getConnection(url, username, password);

            System.out.println("----- BEFORE INSERT -----");
            showTable();
            
            pstmt = connection.prepareStatement(query);
            
            System.out.println("id:");
            pstmt.setInt(1,scan.nextInt())
                    
            System.out.println("name:");
            pstmt.setString(2,scan.next());
            
            System.out.println("email:");
            pstmt.setString(3,scan.nextS());
            
            System.out.println("department:");
            pstmt.setString(4,scan.next());

            System.out.println("salary:");
            pstmt.setInt(5,scan.nextInt());
            
            int i= pstmt.executeUpdate();
            Sytem.out.println(i+"rows are inserted")

            System.out.println("----- AFTER INSERT -----");
            showTable();

        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } finally {

            try {
                if (result != null) result.close();
                if (pstmt != null) pstmt.close();
                if (connection != null) connection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }


    public static void showTable() throws SQLException {
        String selectQuery = "SELECT * FROM employee";
        Statement statement = connection.createStatement();
        result = statement.executeQuery(selectQuery);

        while (result.next()) {
            System.out.println(
                    result.getInt("id") + ", " +
                            result.getString("name") + ", " +
                            result.getString("email") + ", " +
                            result.getString("dept") + ", " +
                            result.getInt("salary")
            );
        }
        statement.close();
    }
}    
    output:
        ----- BEFORE INSERT -----
        1, badal, badal@gmail.com, computer, 45000
        2, arpit, arpit@gmail.com, computer, 55000
        3, neha, neha@gmail.com, hr, 40000
        4, rahul, rahul@gmail.com, finance, 60000
        5, priya, priya@gmail.com, hr, 48000

          id:6
          name:suraj@gmail.com
          email:suraj
          department:hr
          salary:60000

          id:7
          name:riya
          email:riya@gmail.com
          department:computer
          salary:70000
        computer
            Enter the hike value: 5000

        
        2 rows are inserted.

        ----- AFTER INSERT -----
        1, badal, badal@gmail.com, computer, 45000
        2, arpit, arpit@gmail.com, computer, 55000
        3, neha, neha@gmail.com, hr, 40000
        4, rahul, rahul@gmail.com, finance, 60000
        5, priya, priya@gmail.com, hr, 48000
        6, suraj, suraj@gmail.com, hr, 60000
        7, riya, riya@gmail.com, computer, 70000
        
```` 


### Note:
If we are continuously one by one write queries and hit the database multiple times  it is not a good way to hit the database again and again, In place of this we can write all the queries(DML queries like insert,delete,update not select) in a file is call "Batch File" and to add queries in this file we use addBatch() method and to execute this file we use executeBatch() method, and while adding queries in this file we never hit database ,And once we're done the Batch file then we hit the database to execute this.
we do not need to create Batch file because it is already available , we just need to utilize it.

![Screenshot 2025-09-03 212234.png](images/Screenshot%202025-09-03%20212234.png)


````java
import java.sql.*;
import java.util.Scanner;

public class JDBCExample {

    public static Connection connection;
    public static ResultSet result;
    public static PreparedStatement pstmt;  // corrected type

    private final static Scanner scan = new Scanner(System.in);

    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB"; // DB
        String username = "root";
        String password = "root";
        String query = "INSERT INTO employee (id, name, email, dept, salary) VALUES (?, ?, ?, ?, ?)";

        try {
            // Load Driver
            Class.forName("com.mysql.cj.jdbc.Driver");
            connection = DriverManager.getConnection(url, username, password);

            System.out.println("----- BEFORE INSERT -----");
            showTable();

            pstmt = connection.prepareStatement(query);

            String choice;
            do {
                System.out.println("\nEnter employee details:");

                System.out.print("id: ");
                pstmt.setInt(1, scan.nextInt());

                System.out.print("name: ");
                pstmt.setString(2, scan.next());

                System.out.print("email: ");
                pstmt.setString(3, scan.next());

                System.out.print("department: ");
                pstmt.setString(4, scan.next());

                System.out.print("salary: ");
                pstmt.setInt(5, scan.nextInt());

                // add to batch
                pstmt.addBatch();

                System.out.print("Do you want to insert another record? (yes/no): ");
                choice = scan.next();
            } while (choice.equalsIgnoreCase("yes"));

            // execute batch
            int[] arr = pstmt.executeBatch();
            for(int i:arr)
            {
                System.out.println(i);
            }

            System.out.println("\n----- AFTER INSERT -----");
            showTable();

        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } finally {
            try {
                if (result != null) result.close();
                if (pstmt != null) pstmt.close();
                if (connection != null) connection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }

    public static void showTable() throws SQLException {
        String selectQuery = "SELECT * FROM employee";
        Statement statement = connection.createStatement();
        result = statement.executeQuery(selectQuery);

        while (result.next()) {
            System.out.println(
                    result.getInt("id") + ", " +
                            result.getString("name") + ", " +
                            result.getString("email") + ", " +
                            result.getString("dept") + ", " +
                            result.getInt("salary")
            );
        }
        statement.close();
    }
}

output :
        ----- BEFORE INSERT -----
        1, badal, badal@gmail.com, computer, 45000
        2, arpit, arpit@gmail.com, computer, 55000
        3, neha, neha@gmail.com, hr, 40000
        4, rahul, rahul@gmail.com, finance, 60000
        5, priya, priya@gmail.com, hr, 48000
        6, suraj, suraj@gmail.com, hr, 60000
        7, riya, riya@gmail.com, computer, 70000

Enter employee details:
id: 8
name: amit
email: amit@gmail.com
department: sales
salary: 50000
Do you want to insert another record? (yes/no): yes

Enter employee details:
id: 9
name: sonia
email: sonia@gmail.com
department: hr
salary: 55000
Do you want to insert another record? (yes/no): no

1 
1        

        ----- AFTER INSERT -----
        1, badal, badal@gmail.com, computer, 45000
        2, arpit, arpit@gmail.com, computer, 55000
        3, neha, neha@gmail.com, hr, 40000
        4, rahul, rahul@gmail.com, finance, 60000
        5, priya, priya@gmail.com, hr, 48000
        6, suraj, suraj@gmail.com, hr, 60000
        7, riya, riya@gmail.com, computer, 70000
        8, amit, amit@gmail.com, sales, 50000
        9, sonia, sonia@gmail.com, hr, 55000


```` 
## ACID properties:

**What are ACID Properties?**

In database systems, ACID ensures that transactions are processed reliably.

A transaction = a single logical unit of work (e.g., transferring money between accounts).

ACID stands for:

1. Atomicity

2. Consistency

3. Isolation

4. Durability


1️. Atomicity – “All or Nothing”

  * A transaction must complete fully or not at all.

  * If one part fails, the whole transaction is rolled back.

  * Example:

     Transfer ₹500 from Account A to Account B.

     Debit ₹500 from A

     Credit ₹500 to B

     If debit succeeds but credit fails → rollback → no money is deducted.

  * Ensures: No partial transactions.

2️. Consistency – “Valid State”

* A transaction must bring the database from one valid state to another valid state.

* All rules (constraints, data types, relationships) must be satisfied.

* Example:

  * If Account A has ₹1000 and Account B has ₹2000 → total ₹3000.
  
  * After transferring ₹500 from A to B → total should still be ₹3000.

  * If due to error, money disappears (₹2500 total) → ❌ breaks consistency.

* Ensures: No corruption of data.


3️. Isolation – “Transactions Don’t Interfere”

* Multiple transactions can run at the same time, but each one behaves as if it’s running alone.

* Example:

   * Transaction 1: Transfer ₹500 from A → B.

   * Transaction 2: Transfer ₹200 from A → C.

   * If both run together, the final balance of A should reflect both deductions (₹700).

   * Isolation prevents issues like dirty reads or lost updates.

* Ensures: Correct results in concurrent access.


4️. Durability – “Permanent Changes”

* Once a transaction is committed, the changes are permanent, even if system crashes.

* Example:

    * After transferring ₹500 and committing, the update is saved in the database.

    * Even if the power goes off right after, the new balances remain correct when the system restarts.

* Ensures: No loss of committed data.

![Screenshot 2025-09-04 093629.png](images/Screenshot%202025-09-04%20093629.png)

1. Start

  * Program execution begins.

  * A connection is established with the database.

  * Auto-commit is turned off:
    ```java
     mycon.setAutoCommit(false);
     ```
     Now, queries will not be saved automatically.

2. SQL Operations (SELECT / INSERT / UPDATE / DELETE)

   * The program executes SQL statements.

   * Example: INSERT, UPDATE, or DELETE.

   * But results are not final yet → they are waiting for commit.

3. Helper Method (Decision Point)

* A function checks: Did all queries execute successfully?

   *  If yes : mycon.commit(); means data is saved permanently into the DB.

   * If error : mycon.rollback(); means all changes are undone (database returns to its original state).
  
4. Final State (Database Updated or Rolled Back)

   * After commit → changes appear in the database table.

   * After rollback → database remains unchanged (like nothing happened)



**Why Use setAutoCommit(false)?**

 By default, JDBC auto-commits each SQL query immediately.
 But in transactions, we want all-or-nothing execution (Atomicity of ACID).
 So, we disable auto-commit and control it manually.
 

![Screenshot 2025-09-04 094932.png](images/Screenshot%202025-09-04%20094932.png)

```java
mport java.sql.*;
import java.util.Scanner;

public class JDBCExample {

    public static Connection connection;
    public static ResultSet result;
    public static PreparedStatement pstmt;

    private final static Scanner scan = new Scanner(System.in);

    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB"; // DB name
        String username = "root";
        String password = "root";

        try {
            // Load Driver
            Class.forName("com.mysql.cj.jdbc.Driver");
            connection = DriverManager.getConnection(url, username, password);

            // Disable auto-commit for transaction handling
            connection.setAutoCommit(false);

            transaction();   // perform transaction
            showTable();     // show final table

        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } finally {
            try {
                if (result != null) result.close();
                if (pstmt != null) pstmt.close();
                if (connection != null) connection.close();
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
    }

    // Transaction Method
    public static void transaction() throws SQLException {
        System.out.println("Enter sender:");
        String sender = scan.next();

        System.out.println("Enter receiver:");
        String receiver = scan.next();

        System.out.println("Enter amount:");
        int amount = scan.nextInt();

        // Debit sender and Credit receiver
        int x = updateBalance(sender, -amount);
        int y = updateBalance(receiver, amount);

        // Confirmation + check success
        if (isConfirm(x, y)) {
            connection.commit();
            System.out.println("✅ Transaction Successful!");
        } else {
            connection.rollback();
            System.out.println("❌ Transaction Cancelled or Failed! Rolled Back.");
        }
    }

    // Compact Confirmation Method
    private static boolean isConfirm(int x, int y) {
        System.out.println("Do you want this transaction? (yes/no)");
        return scan.next().equalsIgnoreCase("yes") && x == 1 && y == 1;
    }

    // Update balance for sender/receiver
    public static int updateBalance(String name, int amount) throws SQLException {
        String query = "UPDATE employee SET salary = salary + ? WHERE name = ?";
        pstmt = connection.prepareStatement(query);
        pstmt.setInt(1, amount);
        pstmt.setString(2, name);
        return pstmt.executeUpdate();
    }

    // Show Table Data
    public static void showTable() throws SQLException {
        String selectQuery = "SELECT * FROM employee";
        Statement statement = connection.createStatement();
        result = statement.executeQuery(selectQuery);

        System.out.println("\n--- Employee Table ---");
        while (result.next()) {
            System.out.println(
                    result.getInt("id") + ", " +
                            result.getString("name") + ", " +
                            result.getString("email") + ", " +
                            result.getString("dept") + ", " +
                            result.getInt("salary")
            );
        }
        statement.close();
    }
}

output:
Enter sender:
badal
Enter receiver:
arpit
Enter amount:
5000
Do you want this transaction? (yes/no): yes

Transaction Successful!

             --- Employee Table ---
        1, badal, badal@gmail.com, computer, 40000
        2, arpit, arpit@gmail.com, computer, 60000
```


## Stored Procedure :
* **What is a Stored Procedure?**

   A Stored Procedure is a precompiled collection of SQL statements stored in the database.
   Instead of writing SQL queries again and again in Java (or any program), you write them once in the DB as a procedure and just call it when needed.

* **Advantages of Stored Procedures**

   1. Reusability → Write once, call many times.

   2. Security → Users can be given access to execute procedures, not direct access to tables.

   3. Performance → Precompiled in DB, runs faster.

   4. Maintainability → If logic changes, update only procedure, not all programs.

   5. Transaction Handling → Can include multiple SQL queries with commit/rollback.

* **Basic Syntax**
```java
CREATE PROCEDURE procedure_name (parameters)
  BEGIN
  -- SQL statements
END
```
* Parameters in Procedures:

  * IN → Input only (like function arguments).

  * OUT → Output only (like return values).

  * INOUT → Can work as both input and output.

* **Example:**
Count number of employees of a specific department.
  ```java
   CREATE PROCEDURE count_emp(IN d varchar(10), OUT e_count int)
   BEGIN
      SELECT count(*) into e_count FROM `employee`
      WHERE `dept` = d;
   END 
  ```
  
```java
import java.sql.*;
import java.util.Scanner;

public class CountEmployeeByDept {
    
    final static Scanner scan = new Scanner(System.in);
    private static Connection connection;
    private static CallableStatement prepareCall;
    
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB"; // change DB name
        String username = "root";
        String password = "root";

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            
            connection = DriverManager.getConnection(url, username, password);
            
            prepareCall=connection.prepareCall("call count_emp(?,?)");
            prepareCall.setString(1,scan.next());
            prepareCall.registerOutParameter(2,Type.INTEGER);
            prepareCall.execute();
            
            int result=prepareCall.getInt(2);
            System.out.println(result);
            
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}

output:
Enter department name: computer
Number of employees = 3

Enter department name: hr
Number of employees = 3

```

example 2: Count number of employees having salary greater than a specific salary.

```java
CREATE PROCEDURE count_emp_salary(INOUT sal_count INT)
BEGIN
    SELECT COUNT(*) INTO sal_count FROM `employee`
    WHERE salary > sal_count;
END
```

```java
import java.sql.*;
import java.util.Scanner;

public class CountEmployeeByDept {
    
    final static Scanner scan = new Scanner(System.in);
    private static Connection connection;
    private static CallableStatement prepareCall;
    
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB"; // change DB name
        String username = "root";
        String password = "root";

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            
             connection = DriverManager.getConnection(url, username, password);
            
            prepareCall=connection.prepareCall("call count_emp_salary(?)");
            prepareCall.setInt(1,scan.nextInt());
            prepareCall.registerOutParameter(1,Type.INTERGER);
            prepareCall.execute();
            
            int result=prepareCall.getInt(1);
            System.out.println(result);
            
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}

output:
Number of employees with salary greater than 50000 = 4

Number of employees with salary greater than 60000 = 1
```




## DAO(Data Access Object) Design Pattern:
The Data Access Object (DAO) Pattern is a design pattern used to organize code that manages communication between an application and a database. It separates the database interaction logic (such as CRUD operations) from the rest of the application’s business logic. This keeps the codebase clean, easier to maintain, and allows changes to the database layer without affecting other parts of the program.

**Why do we use DAO?**

  * If we write JDBC code everywhere in our program, it becomes messy and hard to manage.

  * If the database changes (for example, MySQL → Oracle), we would have to change our code everywhere.

  * DAO helps by keeping all the database code in one place.

  * This makes the code clean, reusable, and easy to maintain.

**Structure of DAO Pattern**

1. Model / Entity Class → Represents your table (like Employee).

2. DAO Interface → Defines methods (like addEmployee, getEmployee, deleteEmployee).

3. DAO Implementation → Contains actual JDBC/SQL code.

4. Main Program / Service Layer → Uses DAO methods to interact with the database.


![Screenshot 2025-09-04 124657.png](images/Screenshot%202025-09-04%20124657.png)

**Example:**
1. User class
````java
public class User {
    private int userId;
    private String username;
    private String password;
    private String email;
    private String address;
    private String role;
    private String createDate;
    private String lastLoginDate;

    // Constructor
    public User(){
    }
    public User(int userId, String username, String password, String email,
                String address, String role, String createDate, String lastLoginDate) {
        super();
        this.userId = userId;
        this.username = username;
        this.password = password;
        this.email = email;
        this.address = address;
        this.role = role;
        this.createDate = createDate;
        this.lastLoginDate = lastLoginDate;
    }

    // Getters and Setters
    public int getUserId() { return userId; }
    public void setUserId(int userId) { this.userId = userId; }

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    public String getAddress() { return address; }
    public void setAddress(String address) { this.address = address; }

    public String getRole() { return role; }
    public void setRole(String role) { this.role = role; }

    public String getCreateDate() { return createDate; }
    public void setCreateDate(String createDate) { this.createDate = createDate; }

    public String getLastLoginDate() { return lastLoginDate; }
    public void setLastLoginDate(String lastLoginDate) { this.lastLoginDate = lastLoginDate; }
}
````

2. DAO Interface

```java
import java.util.List;

public interface UserDAO {
    void addUser(User user);
    User getUser(int userId);
    void updateUser(User user);
    void deleteUser(int userId);
    List<User> getAllUsers();
}
```

3. DAO Implementation

````java
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class UserDAOImpl implements UserDAO {
    private Connection conn;

    public UserDAOImpl(Connection conn) {
        this.conn = conn;
    }

    @Override
    public void addUser(User user) {
        try {
            String sql = "INSERT INTO user (userId, username, password, email, address, role, createDate, lastLoginDate) VALUES (?, ?, ?, ?, ?, ?, ?, ?)";
            PreparedStatement ps = conn.prepareStatement(sql);
            ps.setInt(1, user.getUserId());
            ps.setString(2, user.getUsername());
            ps.setString(3, user.getPassword());
            ps.setString(4, user.getEmail());
            ps.setString(5, user.getAddress());
            ps.setString(6, user.getRole());
            ps.setString(7, user.getCreateDate());
            ps.setString(8, user.getLastLoginDate());
            ps.executeUpdate();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public User getUser(int userId) {
        User user = null;
        try {
            String sql = "SELECT * FROM user WHERE userId=?";
            PreparedStatement ps = conn.prepareStatement(sql);
            ps.setInt(1, userId);
            ResultSet rs = ps.executeQuery();
            if (rs.next()) {
                user = new User(
                        rs.getInt("userId"),
                        rs.getString("username"),
                        rs.getString("password"),
                        rs.getString("email"),
                        rs.getString("address"),
                        rs.getString("role"),
                        rs.getString("createDate"),
                        rs.getString("lastLoginDate")
                );
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        return user;
    }

    @Override
    public void updateUser(User user) {
        try {
            String sql = "UPDATE user SET username=?, email=?, role=? WHERE userId=?";
            PreparedStatement ps = conn.prepareStatement(sql);
            ps.setString(1, user.getUsername());
            ps.setString(2, user.getEmail());
            ps.setString(3, user.getRole());
            ps.setInt(4, user.getUserId());
            ps.executeUpdate();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public void deleteUser(int userId) {
        try {
            String sql = "DELETE FROM user WHERE userId=?";
            PreparedStatement ps = conn.prepareStatement(sql);
            ps.setInt(1, userId);
            ps.executeUpdate();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public List<User> getAllUsers() {
        List<User> list = new ArrayList<>();
        try {
            String sql = "SELECT * FROM user";
            Statement stmt = conn.createStatement();
            ResultSet rs = stmt.executeQuery(sql);
            while (rs.next()) {
                User user = new User(
                        rs.getInt("userId"),
                        rs.getString("username"),
                        rs.getString("password"),
                        rs.getString("email"),
                        rs.getString("address"),
                        rs.getString("role"),
                        rs.getString("createDate"),
                        rs.getString("lastLoginDate")
                );
                list.add(user);
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        return list;
    }
}
4. Main Class (Test DAO)
java
Copy code
import java.sql.Connection;
import java.sql.DriverManager;

public class Main {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB";
        String username = "root";
        String password = "root";

        try {
            Connection conn = DriverManager.getConnection(url, username, password);
            UserDAO userDAO = new UserDAOImpl(conn);

            // Add a user
            User user1 = new User(1, "Badal", "12345", "badal@gmail.com", "Jaipur", "Admin", "2025-09-01", "2025-09-04");
            userDAO.addUser(user1);

            // Fetch a user
            User fetched = userDAO.getUser(1);
            System.out.println("Fetched User: " + fetched.getUsername());

            // Update a user
            fetched.setEmail("newemail@gmail.com");
            userDAO.updateUser(fetched);

            // Get all users
            for (User u : userDAO.getAllUsers()) {
                System.out.println(u.getUserId() + " - " + u.getUsername());
            }

            // Delete user
            userDAO.deleteUser(1);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
````




## BLOB and CLOB in Databases

When we store data in a database, most fields are normal types like INT, VARCHAR, or DATE.
But sometimes we need to store large data like images, audio, video, or very big text.
That’s where BLOB and CLOB come in.

1. **BLOB (Binary Large Object)**

  * Meaning: Used to store binary data.

  * Examples:

    * Images (JPG, PNG, GIF)

    * Videos (MP4, AVI)

    * Audio files (MP3, WAV)

    * PDF or Word documents
  * Types of BLOB in MySQL

| Type        | Storage Size (Max)         |
|-------------|-----------------------------|
| TINYBLOB    | 255 bytes                  |
| BLOB        | 65 KB (65,535 bytes)       |
| MEDIUMBLOB  | 16 MB (16,777,215 bytes)   |
| LONGBLOB    | 4 GB (4,294,967,295 bytes) |

* Type in Java: java.sql.Blob

* Size: Can store up to 4 GB (depends on DB).

* Use case: If we want to store a photo of an employee in the employee table, use a BLOB column.

![Screenshot 2025-09-04 150459.png](images/Screenshot%202025-09-04%20150459.png)
![Screenshot 2025-09-04 142509.png](images/Screenshot%202025-09-04%20142509.png)

````java
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.sql.*;
import java.util.Scanner;

public class JDBCExample {

    public static Connection connection;
    public static prepareStatement statement;
    public static ResultSet result;
    public static Scanner scan = new Scanner(System.in);

    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB"; // DB
        String username = "root";
        String password = "root"
        String query = "UPDATE `employee` SET `dp` where `id`=?";

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            connection = DriverManager.getConnection(url, username, password);

            statement = connection.prepareStatement(query);
            statement.setInt(2, scan.nextInt());

            fis = new FileInputStream("C:\\users\\badal\\OneDrive\\Pictures\\Screenshots 1\\Screenshot 2025-09-04 144648.png");
            statement.setBinaryStream(1,fis);
            
            int i = statement.executeUpdate();
            System.out.println(i);

        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } catch (FileNotFoundException e){
            e.printStackTrace();
        } 

````


2. **CLOB (Character Large Object)**

* Meaning: Used to store large text data (Character data).

* Examples:

    * Articles

    * E-books

    * XML/JSON documents

    * Log files

* Type in Java: java.sql.Clob

* Types of CLOB (TEXT) in MySQL

| Type         | Storage Size (Max)         |
|--------------|-----------------------------|
| TINYTEXT     | 255 characters             |
| TEXT         | 65 KB (65,535 characters)  |
| MEDIUMTEXT   | 16 MB (16,777,215 chars)   |
| LONGTEXT     | 4 GB (4,294,967,295 chars) |

* Size: Can also store huge text (up to GBs).

* Use case: If you want to store the description of a product with thousands of words, use a CLOB column.
![Screenshot 2025-09-04 150337.png](images/Screenshot%202025-09-04%20150337.png)
![Screenshot 2025-09-04 150212.png](images/Screenshot%202025-09-04%20150212.png)

````java
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.sql.*;
import java.util.Scanner;

public class JDBCExample {

    public static Connection connection;
    public static prepareStatement statement;
    public static ResultSet result;
    public static Scanner scan = new Scanner(System.in);

    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/yourDB"; // DB
        String username = "root";
        String password = "root"
        String query = "UPDATE `employee` SET `dp` where `id`=?";

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            connection = DriverManager.getConnection(url, username, password);

            statement = connection.prepareStatement(query);
            statement.setInt(2,scan.nextInt());
            
           FleReader fr = new fileReader("C:\\users\\badal\\OneDrive\\Pictures\\Screenshots 1\\Screenshot 2025-09-04 144648.txt");
           statement.setCharacterStream(1,fr);
           
           statement.executeUpdate();
           
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        } catch (SQLException e) {
            e.printStackTrace();
        } catch (FileNotFoundException e){
            e.printStackTrace();
        } 

````


![Screenshot 2025-09-04 153803.png](images/Screenshot%202025-09-04%20153803.png)

### Steps of JDBC (Right Side)**

1. Load the Driver → Class.forName("com.mysql.cj.jdbc.Driver")
   *  Tells Java which database driver to use.

2. Get Connection → DriverManager.getConnection(url, user, pass)
   *  Connects Java program to your database.

3. Create Statement → createStatement() / prepareStatement() / prepareCall()
   * Write SQL queries here.

4. Execute SQL → executeQuery() / executeUpdate()
   *  Runs the query in the database.

5. Process Result → ResultSet (loop with .next())
   * Reads the output of the query.



### Important Methods (Left Side)

* createStatement() → For simple SQL (not recommended for user input).

* prepareStatement(query) → For dynamic queries with parameters (?).

* prepareCall(call_query) → For stored procedures.

* setXXX() → Put values inside queries (e.g., setInt, setString).

* setBinaryStream() / setCharacterStream() → Insert images, files, text.

* executeQuery() → For SELECT (returns data).

* executeUpdate() → For INSERT, UPDATE, DELETE.

* execute() → Runs any query (returns true/false).

* Batch → Run multiple queries together (addBatch(), executeBatch()).

* registerOutParameter() → For stored procedure output values.

* getResultSet(), getXXX(), next() → Read data from query results.

* setAutoCommit(false) → Control transactions manually.

* commit() / rollback() → Save or undo changes.


### Statement Types (Bottom Diagram)

1. Statement → Simple SQL.

2. PreparedStatement → SQL with parameters (faster + safer).

3. CallableStatement → For stored procedures.

 These are interfaces which are extending each other.
 



