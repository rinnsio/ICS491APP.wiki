All of the code necessary to run our program is located in the repository and can be easily run when pulled as a project and executed in IDE. You can also manually compile all the java file and run it in command line,
To run our program, please follow our steps:

***
 
**Step 1**: You need to compile
       ColorTable.java
       PaystubLogin.java
       PaystubRetriever.java
       TimeCardLogin.java
       clockin.java
       Clockout.java
       login.java
       logs.java

***
**Step 2**:
the program uses a local database which must be imported or created manually.  There is a sample database included in the file path:
 ICS491Project/src/clockinsystem/minions.sql
The easiest way to import this file on both Windows and Linux would be to have a database called “minions” on a local sql server, make sure the active directory is where the file is, then enter the following command:
mysql -u username -p password -h localhost minions < minions.sql

In our PaystubLogin.java
we use below login information to connect to the local database, 
you change it if your database port is different:

String database = "jdbc:mysql://localhost:3306/minions";
String databaseUsername = "root";
String databasePassword = "";

***
**Step 3** : 
The main entry is at the login.java class, 
so all you need to do is to run the login.class that compiled with login.java.
It will show up the GUI for user;


***
Enjoy using our Minions Clock-in System!