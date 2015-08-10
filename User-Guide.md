All of the code necessary to run our program is located in the repository and can be easily run when pulled as a project and executed.

***
 
Step 1: You need to compile
       ColorTable.java
       PaystubLogin.java
       PaystubRetriever.java
       TimeCardLogin.java
       clockin.java
       Clockout.java
       login.java
       logs.java

***
Step2 :
The one small exception is that the program uses a local database which must be imported or created manually.  There is a sample database included in the file path:
 ICS491Project/src/clockinsystem/minions.sql
The easiest way to import this file on both Windows and Linux would be to have a database called “minions” on a local sql server, make sure the active directory is where the file is, then enter the following command:
mysql -u username -ppassword -h localhost minions < minions.sql
