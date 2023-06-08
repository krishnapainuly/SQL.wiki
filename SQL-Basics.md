## Q1. How would you find duplicate records in SQL?
1. GROUP BY function to group all rows by the column/ columns you want to check for duplicate values.
2. RANK function: It returns a unique rank number for every distinct row to a specified column value. It starts at 1 for the first row in every partition, with the same rank for duplicate values, leaving gaps between the ranks. You can check duplicate values wherever the gaps appear in the sequence. 
Example: To retrieve duplicate OrderID
`SELECT OrderID, COUNT(OrderID)`
`FROM Orders`
`GROUP BY OrderID`
`HAVING COUNT(OrderID) > 1`

To find duplicates in multiple column values, we can use the following query.
`SELECT OrderID, ProductID, COUNT(*)`
`FROM OrderDetails`
`GROUP BY OrderID, ProductID`
`HAVING COUNT(*) > 1`

## Q2. What are the various types of SQL Joins?
Joins in SQL are of the following types:
1. Right Join: It concatenates all rows from the right table and the matching left table rows.
1. Left Join: It concatenates all rows from the left table and the corresponding right table rows.
1. Inner Join: It selects and returns records with matching values in both tables.
1. Full Join: It returns all records of both tables if there is a matching record in either left or the right table.
1. Self Join: It is a regular join, and it simply joins a table to itself. The table is treated similarly to two different tables.
1. Cartesian Join: It is also called a cross join as it returns the rows in the first table by multiplying them with the second table rows. 

## Q3. What is a trigger in SQL?
A trigger in SQL is a type of stored procedure. It automatically runs as an event occurs in the database server. An SQL server has the following three types of triggers:
1. DML (Data Manipulation Language) triggers: It runs when you try to modify data through DML events such as Insert, Update, or Delete statements.
1. DDL (Data Definition Language) triggers: It runs in response to DDL events such as Create, Drop, Alter, Grant, Denay, and Revoke.  
1. Logon triggers: It runs in response to a LOGON event. It is fired after completing the authentication phase of logging in but before the user session gets established.

## Q4. What is the difference between BLOB and CLOB datatypes?
In SQL, both BLOB (Binary Large Object) and CLOB (Character Large Object) are datatypes used to store large amounts of data. The main difference between them lies in the type of data they are designed to handle:

1. BLOB (Binary Large Object):
* BLOB is used to store binary data, such as images, audio files, video files, or any other type of binary content.
* BLOB data is generally treated as a sequence of bytes without any specific character encoding.
* BLOBs can store a large amount of data, ranging from a few bytes to gigabytes, depending on the database system's limitations.
2. CLOB (Character Large Object):
* CLOB is used to store large text data, such as textual documents, articles, or any other character-based content.
* CLOB data is stored using a specific character encoding, such as UTF-8 or UTF-16, allowing it to handle multi-byte characters and different languages.
* CLOBs can store a large amount of text data, similar to BLOBs, and can range from a few bytes to gigabytes, depending on the database system's limitations.

## Q5. What are the five basic types of SQL commands?
The five basic types of SQL commands are Data Definition Language (DDL), Data Manipulation Language (DML), Data Control Language (DCL), Transaction Control Language (TCL), and Data Query Language (DQL). 

## Q6. SQL Query to find the second highest salary of Employee
`SELECT MAX(Salary) 
FROM Employee 
WHERE Salary NOT IN (select MAX(Salary) from Employee );`
## Q7. SQL Query to find Max Salary from each department.
`SELECT DeptID, MAX(Salary) `
`FROM Employee `
`GROUP BY DeptID. `
or 
`SELECT DeptName, MAX(Salary) `
`FROM Employee e RIGHT JOIN Department d `
`ON e.DeptId = d.DeptID `
`GROUP BY DeptName;`
## Q8. Difference between WHERE and HAVING clause in SQL
The main difference between the WHERE and HAVING clauses comes when used together with the GROUP BY clause. In that case, WHERE is used to filter rows before grouping, and HAVING is used to exclude records after grouping.
## Q9. What are aggregate functions?
Min, max, Avg, sum, count 
## 
## 
## 
## 
## 
